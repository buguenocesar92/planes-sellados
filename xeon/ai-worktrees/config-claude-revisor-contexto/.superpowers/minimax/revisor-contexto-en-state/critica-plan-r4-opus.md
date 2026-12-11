Contrasté el plan con el código y sus referencias son correctas: `claude-arquitecto.sh:632`, `:629-631`, `:652`, `:686`, `:1130-1135`, `:1241`; `proveedores.sh:79/117/528`; `criticos.sh:311`; `SKILL.md:45`; `minimax-construye.sh:17`; `prompt-brief.sh:24-25`. El razonamiento de ra4 (mismo tamaño → git compara contenido y ejecuta el filtro `clean`) también está bien. Aun así, hay objeciones que bloquean el cierre.

1. **La compuerta de entrega va a rechazar siempre la Tarea 1 (bloqueante).** `comprobar-entrega.sh:152-167` (regla 4) exige un bloque `rojo=0` con `exit=0` para cada `## Tarea N`. La compuerta corre por defecto en producción (`claude-arquitecto.sh:1151`, `ARQ_COMPUERTA_ENTREGA:-1`). El plan registra la Tarea 1 solo con `--rojo` (líneas 76-77), y toda la verificación verde va como tarea `2` o `final`. `revisar` devolverá «Tarea 1 sin verificación en verde» en cada ronda (salida 2). Los tests no lo detectan porque `aislar.bash:29` apaga la compuerta.
   **Corrección:** en la verificación de la Tarea 2, después del paso (e), agregar `bash $S/verificar.sh revisor-contexto-en-state 1 'bats --filter "^ra[1234]:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats && bats --filter "^ra1b:" skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`, con salida esperada `ok` en los cinco tests y código 0.

2. **Si el humo con la CLI real falla, el carril queda bloqueado sin salida.** Hoy no hay cuota en las cuentas MiniMax (`minimax-cuenta-principal` y `cuenta2`). Si el humo falla por cuota, pasan dos cosas:
   - Queda un bloque `final` en rojo. La regla 3 (`comprobar-entrega.sh:143-150`) lo rechaza.
   - El plan manda escribir `bloqueo.md`, y `revisar` aborta con salida 1 (`claude-arquitecto.sh:1122-1125`) por un problema de cuota, no del plan.

   **Corrección:** separar las dos verificaciones.
   - (a) Una verificación sin cuota que sí bloquea: `claude --help 2>&1 | grep -qE -- '--tools <tools'`.
   - (b) El humo real solo si hay cuota. Si la salida trae el patrón de cuota, no se escribe `bloqueo.md`: se reporta como pendiente.
   - Además, cambiar `grep -q OK` por `grep -qx OK`. Hoy, un error con código 0 que contenga «TOKEN» también pasaría.

3. **`proveedores.sh` se modifica (paso 2b) pero no entra a shellcheck.** **Corrección:** agregar `skills/minimax-con-arquitecto-claude/scripts/proveedores.sh` al comando de shellcheck de la Tarea 2.

4. **El cambio en `proveedores.sh:117` (`claude_api`) no tiene test.** ra1 cubre `claude_nativo` y ra1b cubre `minimax_lectura`. Un error en la línea 117 (falta `--tools` o va mal escrito) pasaría verde. **Corrección:** agregar un `ra1c` al final de `respaldo.bats`:
   - Preparación: copiar la del test existente del eslabón `claude-api`, con `ARQUITECTO_CADENA=claude-api` y `ARQ_API_KEY_FILE` en un archivo 0600.
   - Aserciones: `[ "$(arg_tras claude 1 --tools)" = "Read,Glob" ]` y el mismo recorrido de las 24 entradas sobre `--disallowedTools`.
   - Sumarlo al filtro rojo/verde: `"^ra1[bc]:"`.

5. **ra1b prueba `planificar`, pero el incidente del diagnóstico fue en `revisar`.** Comparten `minimax_lectura` (`proveedores.sh:497-529`), así que la cobertura técnica existe. Falta comprobar el texto nuevo que recibe el revisor MiniMax. **Corrección:** en ra1b, agregar `args claude-switch 1 | grep -q 'No pidas comandos'`, o un ra3b que corra `revisar` con `ARQUITECTO_CADENA=minimax` y verifique `--tools`, `SendMessage` en `--disallowedTools` y `status.txt` en el prompt.

6. **(Seguridad, no bloqueante.)** El nuevo `git status`, igual que los `git diff` de `:1130-1135`, entra en los submódulos para ver si están sucios. `git_seguro` solo anula los filtros de la config local del repo principal (`:646-651`), no los de `.git/modules/*/config`, y esa config la puede escribir el constructor. **Corrección:** usar `git_seguro --no-optional-locks status --porcelain=v1 --untracked-files=all --ignore-submodules=dirty > "$STATE/status.txt"`, y declarar en «Fuera de alcance» que los `diff` previos tienen la misma exposición.

7. **(Menor.)** «Fuera de alcance» nombra a Codex y Gemini, pero no a Copilot ni a DeepSeek. Copilot es el primer revisor de la cadena en la sesión Claude. **Corrección:** agregar una línea que diga que Copilot y DeepSeek no tienen `SendMessage` ni `ListAgents` hacia sesiones de Claude, o el archivo:línea donde se confina a Copilot.

CRITICA: OBJECIONES
