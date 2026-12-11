1. `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:487` ([criticos.sh](file:///home/cesar/ai-worktrees/config-claude-gemini-copia/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L487)): cuando vence `flock -w "$espera" "$fd_candado"`, el mensaje de aviso se imprime en **stdout** en lugar de **stderr**. El criterio 6 de la Tarea 1 exige explícitamente enviarlo a **stderr** (`Si vence: se cierra el descriptor, stderr gemini: otra crítica de Gemini en curso (candado ocupado <espera> s); se pasa al siguiente crítico`), igual que el resto de avisos de `criticos.sh`; `gc6` no lo detectó porque `run` de Bats junta stdout y stderr en `$output`.
   - **Corrección exacta:** agregar `>&2` al final de la línea 487:
     ```bash
     echo "gemini: otra crítica de Gemini en curso (candado ocupado ${espera} s); se pasa al siguiente crítico" >&2
     ```

2. `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:69,72,82` ([criticos.sh](file:///home/cesar/ai-worktrees/config-claude-gemini-copia/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L66-L86)): las comillas dobles externas en `"${CRITICO_TEMPORALES[@]+${CRITICO_TEMPORALES[@]}}"` (líneas 69 y 82) y `"${restantes[@]+${restantes[@]}}"` (línea 72) hacen que un arreglo vacío se expanda a **un elemento vacío `""`** en vez de cero elementos. Al sacar el último temporal con `_critico_temporal_quitar`, `CRITICO_TEMPORALES` queda con `("")` (longitud 1) en lugar de vacío (incumpliendo el criterio 4: "se sacan del arreglo"), y `_critico_limpiar_temporales` itera sobre `""` ejecutando `rm -rf -- ""` al salir.
   - **Corrección exacta:** usar la expansión segura sin comillas externas y con comillas internas (el mismo patrón ya usado en las líneas 575 y 633 de `criticos.sh`):
     - Línea 69: `for temporal in ${CRITICO_TEMPORALES[@]+"${CRITICO_TEMPORALES[@]}"}; do`
     - Línea 72: `CRITICO_TEMPORALES=(${restantes[@]+"${restantes[@]}"})`
     - Línea 82: `for temporal in ${CRITICO_TEMPORALES[@]+"${CRITICO_TEMPORALES[@]}"}; do`

VEREDICTO: CAMBIOS
