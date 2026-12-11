Los tres ítems de la ronda 1 están corregidos en el diff, pero `verificacion.txt` no tiene ninguna verificación posterior a los cambios. Por eso pido CAMBIOS.

**Ítems de la ronda 1**
- **Ítem 1 (credenciales de otros proveedores):** el código está en `aislar-constructor.sh:222-225`, `:246-265` y `:267-281`.
  - Hay tmpfs para `~/.codex`, `~/.config/anthropic`, `~/.config/deepseek`, `~/.config/github-copilot` y `~/.gemini`.
  - Los directorios de `ARQ_API_KEY_FILE` y `ARQ_DEEPSEEK_KEY_FILE` se tapan con salvaguardas contra rutas de sistema y ancestros.
  - `~/.claude.json`, `~/.npmrc` y los archivos de key van con `/dev/null`.
  - El test con centinelas y el control positivo `ok` están en `aislar-constructor.bats:99-107`.
- **Ítem 2 (config efímera de Claude):** el diff añade dos tests.
  - Uno cubre `settings.json` sin `hooks` ni `mcpServers`, con el control positivo `model`, `CLAUDE_CONFIG_DIR` apuntando a `.tmp/claude-config` y la copia borrada al terminar.
  - El otro cubre el symlink restaurado de `~/.claude/skills`.
- **Ítem 3 (`docker=si`):** `minimax-construye.sh` ahora exige `AISLADO` y `ARQ_CONSTRUCTOR_DOCKER=1`, y hay un test con las tres combinaciones.

**CAMBIOS**

1. `verificacion.txt` (final del archivo). **No hay verificación posterior a los commits `0520def`, `459ec42` y `8f2e8a6`.**
   - La última corrida de `aislar-constructor.bats` registrada (tarea=4) dice `1..21`. Con los cuatro tests nuevos tendría que decir `1..25`.
   - La suite completa registrada dice `1..350`, así que tampoco incluye los tests nuevos.
   - Las dos pruebas de humo reales (`claude-switch minimax` y `pest`/`node`/`php`) y shellcheck también son anteriores a estos cambios.
   - Esas pruebas de humo importan ahora. `~/.claude.json` y `~/.npmrc` pasaron a ser `/dev/null` dentro del sandbox. Hay que comprobar que `claude-switch minimax` y `npm` siguen arrancando con esos archivos vacíos.
   - **Corrección:** correr con `verificar.sh` y dejar registrado el resultado real de cada comando:
     - `bats skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats`, esperando `1..25` y todo `ok`.
     - La suite completa de `tests/`, esperando 354 `ok`.
     - `shellcheck` de `aislar-constructor.sh` y `minimax-construye.sh`.
     - La prueba de humo de `claude-switch minimax` con `ok.txt`.
     - La de `pest`/`node`/`php` en el repo Laravel de humo.
     - Los dos escáneres estáticos sobre el diff final.
   - Si algún test nuevo falla bajo bwrap real, corregirlo antes de volver a pedir revisión.

VEREDICTO: CAMBIOS
