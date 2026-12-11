La verificación de MiniMax es consistente con el diff, y el diff cumple casi todo el plan. Hay dos cambios que pedir.

**Lo que está bien:**
- **Orden de montajes:** `aislar-constructor.sh:213-340` sigue el orden del plan y deja las máscaras al final.
- **Entorno y refs:** el entorno va con `env -i` y lista blanca (`:347-359`). El control de refs devuelve 90 (`:362-385`).
- **Ruta por defecto:** en `minimax-construye.sh:124-141` los argumentos sin `ARQ_CONSTRUCTOR_AISLADO` son los de antes. El `tee` queda fuera del sandbox.
- **Verificación:** `verificacion.txt` tiene la suite completa en 350/350 en verde, shellcheck y los dos escáneres sin hallazgos altos. Los 27 hallazgos BAJO son de `skills/logo-design`, ajenos al cambio. También están las dos pruebas de humo reales: `claude-switch minimax` creó `ok.txt` y `pest`, `node` y `php` corrieron dentro.

**CAMBIOS:**

1. `aislar-constructor.sh:222-223` y `:334`. **Las credenciales de Codex y de la API de Anthropic quedan legibles dentro del sandbox.** La raíz y `$HOME` entran en solo lectura. Solo se tapan las máscaras de `_mascaras_secretos` (`proveedores.sh:147-154`), que no incluyen `~/.codex` ni `~/.config/anthropic`. El propio `gemini_lectura` (`proveedores.sh:332-334`) los tapa con tmpfs aparte, y el constructor con `bypassPermissions` es el caso más expuesto. El plan promete que el constructor no lee credenciales de la máquina, y un `cat ~/.codex/auth.json` o `cat ~/.config/anthropic/*` por Bash lo rompe.
   - **Corrección:** en el bucle del paso 2, añadir `--tmpfs` para `~/.codex`, `~/.config/anthropic`, `~/.gemini` y `~/.config/github-copilot`. Además hay que cubrir los directorios de `ARQ_API_KEY_FILE` y `ARQ_DEEPSEEK_KEY_FILE` si están definidos y existen. Después hay que añadir en `aislar-constructor.bats` un test con centinela aleatorio por cada directorio y el control positivo `ok`.
   - **A verificar:** el directorio `~/.claude.json` suelto del `HOME` (con `oauth` y `mcpServers`). Hay que comprobar si existe en esta máquina y, si existe, enmascararlo con `--ro-bind /dev/null`.

2. `aislar-constructor.bats`, sin línea. **La propiedad clave del paso 6 del plan no tiene test.** Nada comprueba que el `settings.json` efímero salga sin `hooks` ni `mcpServers`, ni que `CLAUDE_CONFIG_DIR` apunte a la copia. Tampoco se prueba el symlink de `~/.claude/skills` restaurado (`:237-243`) ni que la copia se borre al terminar (`:380`). El test 6 solo prueba que `~/.claude` real no se modifica.
   - **Corrección:** añadir al menos un test. Debe poner en el `settings.json` del `HOME` de prueba un `hooks` y un `mcpServers` con centinela, correr `ejecutar_constructor_aislado "$R" -- bash -c 'cat "$CLAUDE_CONFIG_DIR/settings.json"; echo $CLAUDE_CONFIG_DIR'` y exigir que no aparezcan los centinelas. Debe tener control positivo con una clave que sí se conserva, por ejemplo `"model"`. Y debe comprobar que `$R/.tmp/claude-config` no existe después de la corrida.

3. `minimax-construye.sh:100` y `:105`. **Nit:** el log dice `docker=si` aunque `AISLADO=0`, y entonces `ARQ_CONSTRUCTOR_DOCKER` no tiene efecto.
   - **Corrección:** `docker_log=no; if (( AISLADO )) && [[ "${ARQ_CONSTRUCTOR_DOCKER:-0}" == 1 ]]; then docker_log=si; fi`.

VEREDICTO: CAMBIOS
