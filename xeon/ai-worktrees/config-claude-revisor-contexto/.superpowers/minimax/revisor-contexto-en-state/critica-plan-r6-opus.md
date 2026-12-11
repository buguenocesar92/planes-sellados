No le doy el visto bueno al plan v6: dos objeciones bloquean y hay dos menores. Lo demás lo contrasté con el código y cuadra: las líneas citadas (`claude-arquitecto.sh:28-29`, `:632`, `:652`, `:686`, `:1130-1135`, `:1241`; `proveedores.sh:79`, `:117`, `:528`; `criticos.sh:311` usa `claude_nativo`; `SKILL.md:45`; `minimax-construye.sh:17`), los helpers de los tests, el rojo de ra4 y la mecánica de `--rojo` en `verificar.sh:181-185`.

1. **`status.txt` no le llega a Copilot, que es el primer revisor de la cadena de la sesión Claude.** `copilot_context` solo envía los archivos de una lista fija: `plan.md`, `diff.patch`, `diff-incremental.patch`, `log.txt`, `archivos.txt`, `cambiados.txt`, `verificacion.txt` y las revisiones (`proveedores.sh:718-720`). Copilot solo ve `.architect-state/` (`:779`). El texto nuevo de `ROL_REVISOR` le dice que «todo lo que necesitas está en … status.txt …», y para Copilot eso es falso. Si se agrega a la lista hay que hacerlo con cuidado: `status.txt` trae nombres de archivos sin rastrear, que pueden contener RUT o correos (es el caso de `datos_vecinos.json` que motivó `:560-563`, Ley 21.719).
   **Corrección:** agregar una Tarea 2, paso 2c:
   - Sumar `"$STATE/status.txt"` a `origenes` en `proveedores.sh:718-719`.
   - Sumar `status.txt` al `case` que redacta en `:736`: `plan.md|verificacion.txt|log.txt|archivos.txt|cambiados.txt|status.txt|revision-*.md)`.
   - Agregar un test ra2b en la suite de Copilot. Prepara un archivo sin rastrear llamado `rut_12.345.678-5.csv`, corre `revisar` con `ARQUITECTO_CADENA=copilot` y un worker simulado, y comprueba:
     - existe `.architect-state/status.txt`;
     - contiene `[RUT]`;
     - no contiene `12.345.678-5`;
     - el manifiesto trae una línea `ENVIADO` para `status.txt`.
   - Dejar escrito que un `status.txt` de más de `COPILOT_MAX_ESTADO_BYTES` hace fallar cerrado todo el contexto de Copilot (`:726-729`). Es aceptable, pero tiene que quedar dicho.
   - En el texto de `ROL_REVISOR`, cambiar «en el estado (…) y en verificacion.txt del directorio de trabajo» por «en los archivos de estado que te indica el prompt».

2. **La prueba de humo «Claude nativo» no reproduce `proveedores.sh:69-80`.** El constructor corre dentro de `claude-switch minimax`, con `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_MODEL`, etc. apuntando a MiniMax (lo mismo que simula `claude-arquitecto.bats:34-38`). La línea del plan llama a `claude -p … --model sonnet` sin limpiar ese entorno. Entonces la consulta va a MiniMax, no a Claude: no prueba `--tools` en la CLI nativa, y el error por `sonnet` desconocido terminaría como un `bloqueo.md` falso.
   **Corrección:** anteponer el mismo `env -u` de `proveedores.sh:69-73`: `env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN -u ANTHROPIC_API_KEY -u ANTHROPIC_CUSTOM_HEADERS -u CLAUDE_CODE_MODEL -u ANTHROPIC_MODEL -u ANTHROPIC_DEFAULT_OPUS_MODEL -u ANTHROPIC_DEFAULT_SONNET_MODEL -u ANTHROPIC_DEFAULT_HAIKU_MODEL -u CLAUDE_CODE_SUBAGENT_MODEL -u CLAUDE_CODE_MAX_CONTEXT_TOKENS -u CLAUDE_CODE_MAX_OUTPUT_TOKENS claude -p …`.

3. **(Menor) La lista «de todas las herramientas que no piden permiso» no está completa.** Este mismo entorno expone `McpTaskCheck` y `ReportFindings`, que no están en `PROHIBIDO`. Además existen `TaskCreate`, `TaskGet`, `TaskList`, `TaskUpdate`, `TaskOutput` y `TodoWrite`: no las veo en este entorno, así que conviene comprobarlas con `claude --help` o con la prueba de humo. La defensa de raíz sigue siendo `--tools "Read,Glob"`.
   **Corrección:** en el Diagnóstico, cambiar «lista completa» por «lista conocida; la lista blanca `--tools` cubre las demás». Opcionalmente, sumar a `PROHIBIDO` los nombres que la prueba de humo confirme que la CLI acepta. No sumar nombres sin verificar.

4. **(Menor) Falta indicar qué hacer si otro test compara la lista exacta.** El plan solo verificó que `claude-arquitecto.bats:78` compara por pertenencia. Si otro archivo de `tests/` compara `--disallowedTools` o la lista de argumentos completa, la suite final fallará y el constructor no sabrá qué hacer. No pude confirmarlo: en esta sesión no hay grep.
   **Corrección:** agregar a la Tarea 2: «si un test existente compara `--disallowedTools` o la lista de argumentos por igualdad exacta, se actualiza al nuevo valor en el mismo commit y se nombra en el informe; no se quita ninguna entrada de `PROHIBIDO` para que pase».

CRITICA: OBJECIONES
