# Crítica del plan `contexto-presupuesto` (r2)

Contrasté el plan con `skills/minimax-con-arquitecto-claude/` en `f74ca1e`. Encontré 20 objeciones concretas. Las que bloquean son la 1, la 2, la 3, la 4, la 6 y la 13.

1. **La lista de archivos que cambian está incompleta y se contradice con `ii4`.**
   - `ii4` (línea 36) habla de «los 4» archivos existentes, pero la lista (líneas 40-46) tiene 5.
   - T1 (línea 59) exige documentar en `SKILL.md` una sección nueva «Contexto y presupuesto», y `SKILL.md` no figura en la lista.
   - La objeción 2 obliga además a tocar `tests/aislar.bash`.
   - Si se cumple T1, `ii4` falla. Si se cumple I1, T1 queda incompleta.
   - **Corrección:** listar `SKILL.md` y `tests/aislar.bash`, y decir «los 7» (o el número que resulte) en `ii4`.

2. **Las variables nuevas no se aíslan en los tests, y la suite deja de ser determinista.**
   - `tests/aislar.bash:16-24` desarma unas 60 variables, entre ellas `CADENA_FORZADA` y `MODELO_CLAUDE`. No desarma `ARQ_SEMAFORO`, `ARQ_SEMAFORO_FORZAR`, `SEMAFORO_DIRS` ni `SEMAFORO_LIMITE_UNIDADES`.
   - `claude-arquitecto.bats` no cambia `HOME`. Con el semáforo activo por defecto, los tests existentes leen los transcripts reales de `~/.claude/projects`.
   - Si César exporta `SEMAFORO_LIMITE_UNIDADES`, los tests con `ARQUITECTO_CADENA=claude` pierden opus según cuánto haya usado ese día.
   - Las dos corridas de la verificación final (líneas 213-214) son inválidas por lo mismo.
   - **Corrección:**
     - Agregar esas 4 variables al `unset` de `aislar.bash`.
     - Exportar `ARQ_SEMAFORO=0` por defecto en `aislar_entorno`.
     - En `contexto-semaforo.bats`, exportar `ARQ_SEMAFORO=1` y `SEMAFORO_DIRS="$BATS_TEST_TMPDIR/proj"` en `setup`.

3. **«`consultas.log` de esta corrida» no existe como concepto.**
   - `$STATE/consultas.log` se escribe solo con `>>`, y `sellar_plan` (`claude-arquitecto.sh:692-717`) no lo trunca. Es acumulativo por slug.
   - Un `semaforo-` de un sellado anterior haría que el mensaje del semáforo salga en un fallo que no tiene nada que ver.
   - **Corrección:** en `sellar` (`:1343`), guardar `n0=$(wc -l < "$STATE/consultas.log" 2>/dev/null || echo 0)` antes de `criticar_plan`. Después buscar con `tail -n +"$((n0+1))" "$STATE/consultas.log" | grep -m1 -o 'semaforo-[a-z]*'`.

4. **El formato de log de `_critico_opus` no coincide con el del plan.**
   - `_critico_registrar` (`criticos.sh:167-174`) escribe `fecha criticar <critico> <resultado>`. No existe una «clave `claude-<modelo>`» en ese log.
   - **Corrección:** fijar la línea exacta `_critico_registrar opus semaforo-<color>`. El test se6 debe comprobar `grep -qE ' criticar opus semaforo-amarillo$'`.

5. **Falta la línea de log para `claude-api)` y la forma exacta del filtro.**
   - El plan solo da la línea `claude-$modelo` (línea 150). En la rama `claude-api)` (`proveedores.sh:819-869`) la clave es `claude-api-$modelo`.
   - Tampoco dice qué pasa si el filtro vacía la lista (por ejemplo `CLAUDE_REVISOR_MODEL=opus`, o un nombre como `claude-opus-5-5`).
   - **Corrección:** por cada modelo descartado, escribir `echo "$(date -Iseconds) $tipo $clave semaforo-<color>" >> "$STATE/consultas.log"; continue`, con `$clave` de la rama.
   - Un descarte por semáforo **no** pone `hubo_error=1`. Así `consultar` termina en 6 (`:1036-1043`) y no en 1.
   - Agregar un test con `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus` en amarillo: `rc=6` y `claude` sin llamar.

6. **El test se5 pasa aunque falte el filtro de `claude-api`.**
   - Si `ARQ_API_KEY_FILE` no existe, la rama ya sale con `sin-clave` sin llamar a nada (`proveedores.sh:821-826`). El test daría verde con el código mal.
   - Mockear `codex` es caro: `codex_lectura` usa bwrap y valida `auth.json` con python (`:343-355`).
   - **Corrección:**
     - Crear `ARQ_API_KEY_FILE="$BATS_TEST_TMPDIR/k.key"` con `chmod 600` y contenido falso.
     - Usar `ARQUITECTO_CADENA=claude,claude-api,copilot` con el mock de `copilot-worker` de `criticos.bats:19-34`.
     - Comprobar que el mock `claude` no tiene ninguna invocación y que `consultas.log` contiene `claude-api-sonnet semaforo-rojo`.

7. **El test se4 dice «mock de `claude_nativo`», pero `claude_nativo` es una función.**
   - El patrón del repo es mockear el binario `claude` en el PATH (`criticos.bats`, `claude-arquitecto.bats:11-43`).
   - **Corrección:** con el mock binario `claude`, comprobar que la única invocación lleva `--model sonnet`. Para el log, usar el regex `^[0-9T:+-]+ revision claude-opus semaforo-amarillo$`.

8. **`ARQ_SEMAFORO_FORZAR` «funciona solo en los tests» es ambiguo y no se puede verificar.**
   - Además, la línea 145 lo condiciona a `ARQ_SEMAFORO=0`, que justamente apaga el semáforo.
   - **Corrección:** definir la precedencia.
     - `ARQ_SEMAFORO=0` da verde siempre e ignora `FORZAR`.
     - Si no, `ARQ_SEMAFORO_FORZAR` ∈ {verde, amarillo, rojo} manda.
     - Si no, el color se calcula.
   - Quitar «solo en los tests».

9. **No se dice dónde vive la función envoltorio `semaforo_color` ni cómo se resuelve su ruta.**
   - `proveedores.sh` se carga con `source` desde `claude-arquitecto.sh:33-47` usando `$SCRIPT_DIR`.
   - **Corrección:** crear `scripts/contexto/semaforo-lib.sh` con `semaforo_color()` y cargarlo desde `proveedores.sh` con `source "$SCRIPT_DIR/contexto/semaforo-lib.sh"`.
   - `semaforo.sh` debe hacer `source` de `comun.sh` para obtener `ARQ_GLOBAL` (`comun.sh:33`), o definirlo con el mismo valor por defecto.

10. **Con el límite vacío, el semáforo no hace nada y además ensucia stderr en cada consulta.**
    - Sin `SEMAFORO_LIMITE_UNIDADES` sale VERDE y avisa por stderr cada vez. Eso ensucia la salida de todas las llamadas a `consultar` y puede romper tests que comparan la salida exacta.
    - Con la configuración por defecto, el objetivo de ahorro no se cumple.
    - **Corrección:** con el límite vacío, que `semaforo_color` devuelva verde sin invocar python y sin escribir nada. El aviso se imprime solo en `semaforo.sh estado`.
    - Documentar en `SKILL.md` que el ahorro exige que César fije el límite en su entorno, y no en `~/.bashrc` (I5).

11. **Los datos del test se1 son ambiguos y dependen de la fecha.**
    - **Corrección:** fijar `usage={"input_tokens":1000}` (resto en 0) en las 20 entradas.
    - Las entradas de «hoy» llevan `timestamp=$(date -u +%FT%TZ)`.
    - La entrada excluida lleva `"$(TZ=America/Santiago date +%F)T02:30:00Z"`.
    - Agregar un caso con `cache_read_input_tokens=1000` que sume exactamente 100 (para comprobar el factor 0,1).

12. **T2 puede dejar un brief obsoleto sellado.**
    - Si `BRIEF.md` desaparece entre dos sellados, `$STATE/brief.md` del sellado anterior sigue ahí y `minimax-construye` lo usa.
    - **Corrección:** agregar `"$STATE/brief.md"` al `rm -f` de `sellar_plan` (`:700-704`) antes de copiar.
    - La comprobación de 35 líneas va **antes** de `criticar_plan` (`:1343`), para no gastar un crítico.
    - Usar `die` (salida 1) en lugar de la salida 3. El 3 ya significa «rondas agotadas» (`SKILL.md:233-243`, `claude-arquitecto.sh:1104`).

13. **Falta el test central de T2: que el constructor lee el brief de `$STATE` y no el de `$WORK`.**
    - **Corrección:** agregar br6 en `tests/contexto-brief.bats` usando el mock `claude-switch` de `minimax-construye.bats:15-22`.
    - Con `$WORK/BRIEF.md` = «X-WORK» y `$STATE/brief.md` = «X-STATE», `switch.args` debe contener `<brief-sellado>`, «X-STATE» y la línea de precedencia, y **no** «X-WORK».

14. **«La variable es `brief_slug`» es ambiguo.**
    - No dice si es una ruta o un contenido, ni para qué sirve.
    - **Corrección:** `local brief_sellado="$STATE/brief.md"; prompt="$(_armar_prompt_brief "$prompt" "$brief_sellado")"`.
    - `_armar_prompt_brief` escribe con `printf '%s'`. br4 compara con `cmp` contra un archivo, no con `$(...)`, que borra los saltos de línea finales.

15. **El arnés de br5 está mal referido.**
    - `criticos.bats` usa críticos falsos con `ARQ_CRITICA_PLAN=1`. `claude-arquitecto.bats` sella sin críticos (`aislar.bash:31`).
    - **Corrección:** br5 usa `ARQ_CRITICA_PLAN=0` y el helper `plan()` de `criticos.bats`, que incluye `## Datos de cliente: no` y la sección de patrones exigida por `comprobar-patrones.sh`.
    - se6 usa `ARQ_CRITICA_PLAN=1 ARQ_CRITICOS=opus ARQ_SEMAFORO_FORZAR=amarillo`.

16. **El formato del recorte de T5 no está definido, y rc1 es inverificable.**
    - Los bloques reales van de `### VERIFICAR inicio tarea=… rojo=… cmd=…` hasta `### VERIFICAR fin tarea=… rojo=… exit=N` (`verificar.sh:165,179`).
    - **Corrección:** cada bloque recortado queda así, con exactamente `n+3` líneas:
      - la línea `inicio`;
      - las primeras 5 líneas del cuerpo;
      - `[… K líneas omitidas: ver verificacion.txt completo]`;
      - las últimas `n-5` líneas del cuerpo;
      - la línea `fin`.
    - Un bloque abierto (sin `fin`) se recorta igual y se marca `[bloque sin fin]`. Las líneas fuera de bloques se copian tal cual.
    - rc1 comprueba exactamente 38 líneas y `K=165`.

17. **Los tests sy3 e ig3 pasan aunque el código esté mal.**
    - sy3 («299 o menos») pasa con salida vacía. **Corrección:** comprobar exactamente 299 líneas.
    - ig3 depende del entorno. **Corrección:** hacer `unset GIT_CONFIG_GLOBAL XDG_CONFIG_HOME GIT_CONFIG_NOSYSTEM` y exportar `GIT_CONFIG_NOSYSTEM=1` en el setup.

18. **`ii4` como `@test` permanente rompe la suite después del merge.**
    - Compara contra `f74ca1e`, así que cualquier commit futuro que toque otro archivo hará fallar la suite para siempre.
    - Además, en bats el directorio de trabajo es el repo temporal (`cd "$REPO"`), no el repo real.
    - **Corrección:** sacar `ii4` de los `@test` y llevarlo a la verificación final: `git diff --name-only --diff-filter=M f74ca1e` filtrado contra la lista exacta.
    - En `ii2`, excluir comentarios (`grep -v '^\s*#'`): `identidad-git.sh` probablemente nombrará `hooksPath` en un comentario o en un chequeo, como dice la línea 196.

19. **`simbolos.sh` podría escribir a través de un symlink.**
    - Igual que en T1, debe salir 4 si `<repo>/.superpowers/simbolos.map` o `<repo>/.superpowers` es un enlace simbólico.
    - Debe crear el directorio con `mkdir -p`.
    - Agregar el test sy8.

20. **La regla de confirmación en zona sensible está mal planteada.**
    - El plan dice «Revisa otra casa: Codex desde el 10-dic» (línea 14). La cadena de la sesión Claude empieza en Copilot.
    - Según CLAUDE.md, si Copilot aprueba en zona sensible, la confirmación **nunca** la da Codex (mismo proveedor GPT).
    - **Corrección:** «Si revisa Copilot, confirma Claude (`confirmar`, cadena `claude,claude-api`) o agy directo; Codex solo si Copilot no participó».

CRITICA: OBJECIONES
