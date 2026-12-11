Zona sensible: arnés de revisión y crítica de la skill (criticos.sh, proveedores.sh, comun.sh, claude-arquitecto.sh). Construye Codex (sonnet si Codex no tiene cuota), regla de César del 3-dic para zona sensible; revisa Opus por orden de Brain del 4-dic.

# ai-router: rotación de modelos y proveedores para críticos y revisores

Todas las rutas son relativas a la raíz del repo config-claude.
`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.
Esta es la versión 6. Integra las críticas de Gemini (rondas 1–3) y de Opus (rondas 4 y 5).

**Alcance reducido en la versión 6.** El comando `ai-architect-dispatch` sale de este plan y va a uno posterior (`ai-dispatch`). Es una vía nueva por la que el prompt sale a terceros, y antes necesita dos decisiones de César: un filtro de datos personales y la entidad muni-kit. Aquí queda solo el router dentro de la skill.

## Datos de cliente: no

## Diagnóstico

Decisiones de César del 4-dic, transmitidas por Brain y confirmadas por César en la parte de las cuentas:

- Rotar modelos y proveedores; la segunda cuenta de Copilot solo en repos personales no comerciales de una lista explícita (decisión final de César del 4-dic; ver «Segunda cuenta de Copilot», que manda).
- Copilot nunca se usa en muni. Esto es intencional. La cuenta `muni-graneros` no tiene Copilot: el 29-nov `copilot-worker` respondía rc=1.

Problemas:

1. **Enfriamiento único de 30 min.**
   - `comun.sh:45-70` (`marcar_agotado`, `en_enfriamiento`, `limpiar_agotado`) aplica `ARQ_ENFRIAMIENTO_MIN` a cualquier cuota.
   - Un 402 o una cuota mensual queda como 30 min.
   - Se marca en cuatro lugares:
     - el crítico de Gemini, en `criticos.sh:674-678`;
     - el crítico de Copilot, en `criticos.sh:~373`;
     - el revisor de Gemini, en `proveedores.sh:927-931`;
     - el revisor de Copilot, en `proveedores.sh:~1006-1010`.
2. **El prompt de agy viaja en argv**, visible en `ps`. Está en `criticos.sh:650-653` y `proveedores.sh:456-459`. Lo mismo pasa con `copilot_lectura` → worker (`proveedores.sh:745-746`).

**Limitación conocida de Copilot.**

- Con rc≠0, el worker solo deja en stderr las últimas 5 líneas del stderr de `gh copilot` (`copilot-worker:160-166`). Lo que va por el JSONL de stdout se descarta.
- No consta por qué canal llegó el 402 del 4-dic. Si llegó por el JSONL, el router no lo ve, y el fallo cae en el comportamiento actual: rc 3 → `cuota` de 30 min.
- Este plan detecta el agotado de Copilot **solo si el texto llega por stderr**, y SKILL.md lo dice así.

Comprobado el 4-dic:

- **agy lee el prompt por stdin** con `--input-format stream-json --output-format stream-json --model <m> --mode plan -p=`.
  - Entrada: una línea `{"event":"user","message":{"role":"user","content":"…"}}`.
  - Salida: NDJSON con una línea `"event":"result"` que trae `.result.status`, `.result.response` y `.result.error`.
- **Modelos:** `gemini-4-neon-*`, `gemini-4-carbon-*` y `gemini-4-hydrogen-*`, de mayor a menor.
- **Gemini CLI** ya no sirve para cuentas individuales.

## Patrones de diseño (Refactoring Guru)

**No.** Es una lista ordenada con un estado de pausas. Basta un `case`.

## Tarea 1: `$K/scripts/router.sh`

La biblioteca se carga al final de `comun.sh` con:

```
# shellcheck source=router.sh disable=SC1091
source "$(dirname "${BASH_SOURCE[0]}")/router.sh"
```

Funciona bajo `set -euo pipefail`, no usa `eval` y depende de `jq`.

La única constante que fija la biblioteca es `ROUTER_GEMINI_MODELOS_DEFECTO='gemini-4-neon-high,gemini-4-carbon-high,gemini-4-hydrogen-high'`. La ruta del estado y el reloj se resuelven en cada uso.

- **Modelos por defecto.** Se eliminan `CRITICO_GEMINI_MODELOS_DEFECTO` (`criticos.sh:42`) y el defecto de `proveedores.sh:895`. Crítico y revisor usan la lista de `router_destinos`, así que el revisor también rota a hydrogen.
- **Ruta del estado:**
  ```
  _router_estado() { printf '%s\n' "${AI_ROUTER_STATE:-${XDG_CACHE_HOME:-$HOME/.cache}/ai-router/cooldowns.json}"; }
  ```
- **Formato del estado:** `{"<destino>":{"tipo":"cuota|agotado","hasta":<epoch>,"motivo":"<texto>"}}`.
  - Si el archivo no es un objeto JSON, se trata como vacío y se avisa por stderr.
  - Un `hasta` que no casa con `^[0-9]{1,12}$` cuenta como sin pausa.
- **Escritura en jq.** Todo valor (destino, tipo, motivo, hasta) entra a jq solo con `--arg` o `--argjson`. Nunca se interpola en el filtro.
- **Reloj.** `ahora=$(date +%s)`. `ROUTER_AHORA` se usa solo si `BATS_TEST_TMPDIR` está definida y casa con `^[0-9]{1,12}$`.
- **Enfriamiento.** `ARQ_ENFRIAMIENTO_MIN` debe casar con `^[0-9]{1,3}$`. Si no, vale 30.
- **Escrituras** (`router_registrar`, `router_pausar`, `router_limpiar`): ocurren en un subshell con `umask 077`.
  - Se intenta `mkdir`. Solo si lo creó, se le aplica `chmod 700`.
  - Si el directorio ya existía, debe ser del uid actual (`-O`), no ser un enlace (`! -L`) y no tener escritura para grupo ni para otros. Si no cumple, la función sale 1 sin escribir.
  - Antes de usar el lock se comprueba `[[ ! -L "$estado.lock" ]]`. Luego `exec 9>>"$estado.lock"; flock -w 10 9`, `mktemp` en el mismo directorio, `chmod 600` y `mv`.
  - `router_limpiar` no crea nada si el archivo no existe.
- **Lecturas** (`router_en_pausa`, `router_proxima_liberacion`, `router_destinos`, `estado`): nunca crean directorio, lock ni archivo.
- **Clasificación.** `router_registrar <destino> <archivo>` lee el archivo una vez, imprime la clase y sale 0 si registró una pausa, o 1 si la clase es `error`.
  - **agotado:** casa, sin distinguir mayúsculas, con `ROUTER_PATRON_AGOTADO`. El patrón por defecto es `(http[/0-9. ]*|(status|code|error)"?[ :=]+)402([^0-9]|$)|402[[:space:]]+payment required|payment required|monthly (quota|limit)|quota.{0,20}month`.
  - **cuota:** no es agotado y casa con `ARQ_PATRON_CUOTA` (`comun.sh:77`) o con `too many requests|resource[ _-]?exhausted|at capacity|capacity exceeded|(rate|quota|usage)[ _-]?limit exceeded`.
  - **error:** cualquier otro caso. No escribe nada.
- **Valor de `hasta`.**
  - Si la clase es cuota: `ahora + ARQ_ENFRIAMIENTO_MIN*60`.
  - Si es agotado: la fecha de reinicio del texto.
    - Se busca con `sed -nE` línea por línea: `resets? (on|at)[: ]+([^."})]+)` o `reset (date|time)[: ]+([^."})]+)`. No se usa `\n` dentro de una clase.
    - Se quitan los espacios y comas finales y se pasa a `date -d`.
  - En agotado se usa el día 1 del mes siguiente (`date -d "$(date -d "@$ahora" +%Y-%m-01) +1 month" +%s`) si no hay fecha, si `date -d` falla, si la fecha es menor o igual a `ahora`, o si supera `ahora + 40*86400`.
- **`motivo`:** la clase más un máximo de 80 caracteres de la línea que casó, sin saltos. Se redacta con `sed -E 's/(gh[opsur]_|github_pat_|sk-|AIza)[A-Za-z0-9_-]+/[REDACTADO]/g'`.

**Funciones públicas:**

- `router_en_pausa <destino>`: sale 0 si `hasta > ahora`.
- `router_limpiar <destino>`.
- `router_registrar <destino> <archivo>`: descrita en «Clasificación».
- `router_pausar <destino> <cuota|agotado> [motivo]`: con agotado, toma la fecha de `motivo` con las mismas reglas. Un tipo inválido sale 64 sin escribir.
- `router_destinos <entidad>`, donde la entidad es `muni`, `hefesto` o `personal`; otra sale 64.
  - Valida las listas efectivas `${GEMINI_ARQUITECTO_MODELOS:-$ROUTER_GEMINI_MODELOS_DEFECTO}` y `${COPILOT_ARQUITECTO_MODELOS:-${COPILOT_ARQUITECTO_MODEL:-${COPILOT_REVIEW_MODEL:-gpt-6.1-sol}}}` con `^[A-Za-z0-9._:][A-Za-z0-9._:-]{0,63}(,[A-Za-z0-9._:][A-Za-z0-9._:-]{0,63})*$`. Si no casan, sale 64.
  - Imprime primero `agy:<m>` y luego `copilot:<m>`.
  - Con `muni` nunca imprime `copilot:*`, y solo imprime `agy:*` si `ARQ_GEMINI_MUNI=1`.
  - Termina con `return 0`.
- `router_proxima_liberacion <destino>...`: imprime `<destino> <date -d @hasta -Iseconds>` del menor `hasta` vigente. Si no hay ninguno, sale 1 sin imprimir.

**Aislamiento de los tests.**

- `tests/aislar.bash` agrega al `unset`: `AI_ROUTER_STATE ROUTER_AHORA ROUTER_ENTIDAD ROUTER_PATRON_AGOTADO COPILOT_ARQUITECTO_MODELOS COPILOT_ARQUITECTO_MODEL COPILOT_REVIEW_MODEL XDG_CACHE_HOME`.
- El `setup()` de `criticos.bats`, `respaldo.bats` y `critico-gemini-copia.bats` exporta `AI_ROUTER_STATE="$BATS_TEST_TMPDIR/router/cooldowns.json"`.

### Tests: `$K/tests/router.bats`

`setup()` hace, en orden:

1. `load aislar` y `aislar_entorno`;
2. `export HOME="$BATS_TEST_TMPDIR/home"; mkdir -p "$HOME"`;
3. `export AI_ROUTER_STATE="$BATS_TEST_TMPDIR/router/cooldowns.json"`;
4. `source comun.sh`.

Se usa `T0=$(date -d '2026-06-15 12:00:00' +%s)`.

1. Con `ROUTER_AHORA=$T0`, el texto `HTTP 429 Too Many Requests` registra `cuota`. `router_en_pausa` sale 0 con `ROUTER_AHORA=$((T0+1799))` y sale 1 con `$((T0+1801))`.
2. Con `ARQ_ENFRIAMIENTO_MIN=abc` y `ROUTER_AHORA=$T0`, la pausa dura 30 min.
3. Con `ROUTER_AHORA=$T0`, el texto `402 Payment Required ... resets on 2026-07-10` registra `agotado` con `hasta == $(date -d 2026-07-10 +%s)`.
4. Con `ROUTER_AHORA=$T0`, el texto `monthly quota exceeded` da `hasta == $(date -d '2026-07-01 00:00' +%s)`.
5. `segmentation fault` imprime `error`, sale 1 y no crea el archivo.
6. `router_limpiar` borra la entrada.
7. `router_destinos personal` imprime los 3 `agy:` y luego `copilot:gpt-6.1-sol`.
8. `router_destinos muni`:
   - sin variables, sale 0 con salida vacía;
   - con `ARQ_GEMINI_MUNI=1`, imprime solo `agy:`;
   - con `COPILOT_ARQUITECTO_MODELOS=x`, no imprime `copilot:`.
9. `router_destinos otra` sale 64.
10. `router_proxima_liberacion` con dos pausas imprime la de menor `hasta`.
11. Con un JSON inválido, `router_en_pausa` sale 1 y avisa por stderr. Después, `router_registrar` deja un JSON válido.
12. Permisos: el directorio que crea queda en 700 y el archivo en 600. El `umask` del test no cambia.
13. Sin `AI_ROUTER_STATE` y con `XDG_CACHE_HOME="$BATS_TEST_TMPDIR/xdg"`, crea `$XDG_CACHE_HOME/ai-router/cooldowns.json` con modo 600.
14. Sin `AI_ROUTER_STATE` ni `XDG_CACHE_HOME`, crea `$HOME/.cache/ai-router/cooldowns.json`.
15. `max_tokens exceeded` da `error`. `line 402` también da `error`.
16. Con el estado inexistente, `router_en_pausa` no crea su directorio.
17. Con `ROUTER_AHORA` igual a la época del 2026-12-04, `402 Payment Required; resets on Jan 1, 2027` da `hasta == $(date -d "Jan 1, 2027" +%s)`.
18. `GEMINI_ARQUITECTO_MODELOS='-x'` sale 64. `COPILOT_ARQUITECTO_MODELOS='a,,b'` sale 64.
19. `{"code":402,"message":"x"}` da `agotado`.
20. `router_pausar`:
    - `cuota` dura 30 min;
    - `agotado` sin fecha llega al día 1 del mes siguiente;
    - un tipo inválido sale 64 sin crear el archivo.
21. Con `ROUTER_AHORA=$T0`, `resets on 2099-01-01` da `hasta == $(date -d '2026-07-01 00:00' +%s)`.
22. `ghp_ABCDEF123` en el texto aparece como `[REDACTADO]` en `motivo`.
23. Con `AI_ROUTER_STATE="$HOME/c.json"` y `$HOME` en modo 755, `router_registrar` no cambia el modo de `$HOME`.
24. Un destino `a"}b` registrado queda como una clave literal y el JSON sigue siendo válido.
25. Sin `BATS_TEST_TMPDIR` (`env -u BATS_TEST_TMPDIR bash -c '…'`), `ROUTER_AHORA` se ignora.

Verificación:

- `bash $S/verificar.sh ai-router 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/router.bats'`
- `bash $S/verificar.sh ai-router 1 'bats skills/minimax-con-arquitecto-claude/tests/router.bats'`
- `bash $S/verificar.sh ai-router 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/router.sh skills/minimax-con-arquitecto-claude/scripts/comun.sh'`

## Tarea 2: el prompt de `agy` por stdin, nunca en argv

Aplica en los dos lanzadores, `_critico_gemini` (`criticos.sh:650-653`) y `gemini_lectura` (`proveedores.sh:434-461`):

- **Entrada.**
  - El texto se escribe en un archivo 600.
  - `jq -cn --rawfile t <archivo> '{event:"user",message:{role:"user",content:$t}}'` genera la entrada en otro archivo 600.
  - Ese archivo es el stdin del proceso, en lugar de `</dev/null`.
- **Flags:** `--input-format stream-json --output-format stream-json --model "$modelo" --mode plan --sandbox -p=`. El revisor agrega `--add-dir "$STATE"`.
- **Respuesta.** Se lee con `jq -nrR '[inputs | fromjson? | select(type=="object" and .event=="result")] | last'`.
  - Es **éxito** solo si `rc==0` y `.result.status=="SUCCESS"`. La respuesta es `.result.response`.
  - En cualquier otro caso, rc 1.
    - El error va a **stderr**: `.result.error` (con `tojson` si es un objeto) más el stderr real.
    - `.result.response` nunca va al error.
    - Sin línea `result`, también es rc 1.
- **Temporales.**
  - `gemini_lectura` captura `|| rc=$?` y borra sus temporales antes de volver, igual que `codex_lectura` (`proveedores.sh:323-351`).
  - En `criticos.sh` se registran con `_critico_temporal_agregar` y se borran con `_critico_borrar_temporal`.
- Bwrap, `env -i`, la copia mínima, el candado y los traps no cambian.

**Mocks** (en `crear_mock` de `criticos.bats:19-34` y `respaldo.bats:16-32`, solo para `agy`):

- Guarda el stdin en `mockout/agy.stdin.N`.
- Si existe `<r>.status`, emite la línea `{"event":"result","result":{"status":<status>,"response"|"error":<salida>}}` con `jq -cn` y sale con `<r>.exit` (0 por defecto), sin escribir en stderr.
  - Con status `SUCCESS` el campo es `response`.
  - Con `ERROR` el campo es `error`.
- Si no existe `.status`:
  - con exit distinto de 0, escribe la salida en stderr y sale con ese código;
  - con exit 0, emite `SUCCESS` con la salida.
- Helpers: `responder_agy_error <n|default> <texto>` (status `ERROR`) y `responder_agy_status <n|default> <status> <texto> [exit]`.

**Otros mocks.** El mock propio de agy de `critico-gemini-copia.bats:48-56` y los helpers `mock_salida` y `sin_cuota` de `respaldo.bats` (usados en `:1091`, `:1101`, `:1158` y `:1188`) emiten stream-json con `jq -cn` y consumen el stdin. Los que respondían con error de CLI mantienen ese error en stderr y su exit.

**Tests existentes que se ajustan, sin relajar la seguridad:**

- `respaldo.bats:943` busca `$NOTA_MASCARA` en `agy.stdin.1`.
- La sonda de `respaldo.bats:971-989` emite stream-json.

### Tests (`criticos.bats`, `respaldo.bats`)

1. **Crítico.**
   - `agy.args.1` no contiene el plan.
   - `agy.stdin.1` tiene 1 línea, es JSON válido, `.event=="user"`, y el plan está en `.message.content`.
   - Los args contienen `--input-format stream-json` y `-p=`.
2. **Revisor.** Lo mismo, y conserva `--add-dir`.
3. Con `responder_agy_error 1 'HTTP 429 rate limit'`, se prueba el segundo modelo y el rc del primer lanzamiento es 1. Por ahora, la pausa se comprueba en `$ARQ_GLOBAL/cuota/gemini-*`; en la Tarea 3 pasa al router.
4. Con `responder_agy_status 1 SUCCESS '402 Payment Required monthly quota' 1`, el texto no aparece en el `error.tmp` del revisor.
5. `criticos.bats`, `critico-gemini-copia.bats` y `respaldo.bats` quedan enteros en verde, con las aserciones de bwrap, `env -i`, copia y candado intactas.

Verificación:

- `bash $S/verificar.sh ai-router 2 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`
- `bash $S/verificar.sh ai-router 2 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats'`

## Tarea 3: críticos y revisores rotan con el router, y SKILL.md

**`_router_entidad`** se define en `proveedores.sh`.

- Ejecuta `( ARQ_GEMINI_MUNI=0 _gemini_permitido )`. Si falla, devuelve `muni`.
- Si no falla:
  - devuelve `ROUTER_ENTIDAD` si vale `muni`, `hefesto` o `personal`;
  - si `ROUTER_ENTIDAD` tiene otro valor, devuelve `muni` (falla cerrado);
  - si no existe, devuelve `personal`.

**Consumidores:** `_critico_gemini`, `_critico_copilot`, y los casos `gemini` y `copilot` de `consultar`.

- Obtienen la lista con `lista="$(router_destinos "$(_router_entidad)")"` (un rc≠0 se trata según la crítica 6 #8, no se propaga) y la filtran en bash: `while IFS= read -r destino; do [[ "$destino" == agy:* ]] || continue; …; done <<<"$lista"`, sin `grep`.
- Por cada destino:
  - si está en pausa, registran `enfriamiento` y siguen;
  - si responde bien, `router_limpiar`;
  - si falla, escriben en un archivo **solo el stderr del lanzador** y llaman `clase="$(router_registrar "$destino" "$archivo")" || rc_reg=$?`.
- Si la clase es `error`, `hubo_error=1`.
- En Copilot, rc 3 con clase `error` se trata con `router_pausar "$destino" cuota`, como hoy.

**Copilot.**

- Cada `copilot:<m>` llama `COPILOT_ARQUITECTO_MODEL="$m" copilot_lectura …`.
- `copilot_lectura` pasa el texto al worker por stdin, sin argumentos.

**`_critico_copilot`.**

- Las guardas previas (`criticos.sh:313-334`) quedan fuera del bucle, con sus `return`.
- Dentro del bucle: `local hubo_error=0`. En cada iteración, `rc=0` y se recrea `$sub`. Los `return` internos pasan a `rm -rf -- "$sub"; continue`.
- Al salir, devuelve 1 o 6, igual que `_critico_gemini`.

**Caso `copilot` de `consultar`.** Antes de iterar, aplica la guarda de `criticos.sh:323-334`:

- comprueba `[[ -x "${COPILOT_WORKER_BIN:-/usr/local/bin/copilot-worker}" ]]`;
- calcula `cuenta="$(_copilot_cuenta 2>/dev/null || true)"`, que no debe quedar vacía.
- Si el worker no existe, omite los `copilot*`, registra `copilot no-disponible` en `consultas.log` y no escribe en el router.
- Si la cuenta está vacía o es `muni-graneros`, se omite y se registra `copilot sin-entidad` (crítica 6 #13).

**Otros.**

- El modelo desconocido de agy (`proveedores.sh:920`) se detecta antes de clasificar y no pausa.
- `consultas.log`, `MODELO_USADO` y los mensajes conservan las claves `gemini-<m>` y `copilot-<m>`. Las claves `gemini-*` y `copilot-*` de `$ARQ_GLOBAL/cuota` ya no se escriben ni se consultan.

**`_validar_entorno`** (`claude-arquitecto.sh:81-86`) valida las dos listas efectivas con la regex del router y usa `ROUTER_GEMINI_MODELOS_DEFECTO`.

**`estado`** (`_accion_estado`):

- lista las pausas vigentes del router: `router <destino>: <tipo> hasta <ISO>`;
- con JSON corrupto, muestra `router: estado ilegible` y no aborta;
- las marcas viejas `gemini-*` y `copilot-*` de `$ARQ_GLOBAL/cuota` se muestran con el sufijo `(legado, no se consulta)`.

**SKILL.md.** Nueva sección `## Rotación de modelos (router)`, de 10 a 15 líneas, con:

- el orden de los destinos;
- las reglas de entidad (Copilot nunca en muni; Gemini en muni solo con `ARQ_GEMINI_MUNI=1`);
- la diferencia entre cuota (30 min) y agotado (hasta la fecha de reinicio, con tope de 40 días; sin fecha, el día 1 del mes siguiente);
- la ruta de `cooldowns.json`;
- la segunda cuenta de Copilot, según la sección «Segunda cuenta de Copilot» (manda sobre esta viñeta);
- que el agotado de Copilot se detecta solo si llega por el stderr del worker;
- la frase «Copilot sigue exponiendo el prompt en argv hasta corregir copilot-worker»;
- que `estado` muestra las pausas.

**Tests existentes que se ajustan:**

- `criticos.bats:111-120` y `:556-567`, y `respaldo.bats:1099-1105` y `:1153-1165`: fijan `GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high`.
- `criticos.bats:411` y `respaldo.bats:810`: pasan a `jq` sobre `$AI_ROUTER_STATE`.
- `respaldo.bats:1193`: pasa a `[ ! -e "$AI_ROUTER_STATE" ] || ! jq -e 'has("agy:gemini-4-neon-high")' "$AI_ROUTER_STATE"`.
- El mock de `criticos.bats:154-168` lee el stdin.

### Tests (`criticos.bats`, `respaldo.bats`)

1. **Crítico:** con `agy:gemini-4-neon-high` en pausa, el primer `--model` es carbon. **Revisor:** lo mismo.
2. **Revisor Copilot.** Con `ROUTER_AHORA=$(date -d '2026-06-15 12:00' +%s)` y el worker escribiendo `HTTP 402 Payment Required` en stderr con rc 3:
   - `copilot:<m>` queda `agotado` con `hasta == $(date -d '2026-07-01 00:00' +%s)`;
   - una segunda `consultar` no llama al worker.
3. En un repo bajo `$HOME/Dev/muni/x`, con `ARQUITECTO_CADENA=copilot`, `COPILOT_CUENTA=buguenocesar92` y `ROUTER_ENTIDAD=personal`, `consultar` hace 0 llamadas al worker.
4. `_router_entidad`:
   - `ROUTER_ENTIDAD=personal` en un repo muni da `muni`;
   - `ROUTER_ENTIDAD=invalida` en un repo personal da `muni`.
5. Con `COPILOT_ARQUITECTO_MODELOS=a,b` y `copilot:a` en pausa, el worker recibe `COPILOT_MODEL=b`.
6. El worker recibe el prompt por stdin: su `args.1` no contiene el texto del sistema y su stdin sí.
7. Con `responder_agy_status 1 SUCCESS '402 Payment Required monthly quota' 1` y sin stderr, no queda ninguna entrada `agotado`.
8. En un repo sin cuenta de Copilot, tras `consultar`: `[ ! -e "$AI_ROUTER_STATE" ] || ! jq -e '[keys[]|select(startswith("copilot:"))]|length>0' "$AI_ROUTER_STATE"`.
9. `estado` lista una entrada del router y marca un archivo viejo `cuota/gemini-x` como `(legado, no se consulta)`.
10. SKILL.md tiene la sección, y esta contiene `cooldowns.json`, `segundas cuentas` y `copilot-worker`.

Verificación:

- `bash $S/verificar.sh ai-router 3 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`
- `bash $S/verificar.sh ai-router 3 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats skills/minimax-con-arquitecto-claude/tests/router.bats skills/minimax-con-arquitecto-claude/tests/comun.bats'`
- `bash $S/verificar.sh ai-router 3 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/scripts/router.sh skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/scripts/comun.sh'`

## Ajustes de la crítica 6 (Opus; mandan sobre lo anterior)

1. **Test 4 de la Tarea 2.**
   - Usa un solo modelo: `GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high` y `responder_agy_status 1 SUCCESS '402 Payment Required monthly quota' 1`.
   - Afirma:
     - `! grep -q 'Payment Required' "$(estado)/error.tmp"`;
     - que el stderr de `run` no contiene el texto;
     - que `consultas.log` tiene `gemini-gemini-4-neon-high error`.
2. **Test 3 de la Tarea 2.** En lugar de «rc 1», afirma que `consultas.log` contiene `gemini-gemini-4-neon-high cuota` y que `arg_tras agy 2 --model` es `gemini-4-carbon-high`.
3. **Mocks de `copilot-worker`.**
   - En la Tarea 3, `crear_mock` (`criticos.bats` y `respaldo.bats`) guarda también el stdin de `copilot-worker` en `mockout/copilot-worker.stdin.N`.
   - El mock propio de `criticos.bats:154-161` lee el prompt de stdin, no de `"$1"`. La aserción de `:168` se mantiene.
4. **Copilot por stdin.** El cambio solo saca el prompt del argv del **worker**. `gh copilot` lo sigue recibiendo por argv (`copilot-worker:135`). El comentario junto a `copilot_lectura` debe citar esa línea.
5. **Aislamiento.**
   - `aislar_entorno`, después del `unset`, hace `export AI_ROUTER_STATE="${BATS_TEST_TMPDIR:?}/router/cooldowns.json"`. Esto vale para todas las suites.
   - Los tests 13 y 14 de `router.bats` hacen `unset AI_ROUTER_STATE` de forma explícita.
6. **Códigos de `router_registrar`.**
   - 0: pausa registrada. 1: clase `error`. 2: no se pudo escribir; imprime igual la clase y avisa por stderr.
   - Con 2, el consumidor sigue con el destino siguiente sin `hubo_error` cuando la clase impresa es `cuota` o `agotado`.
   - **Test 26 de `router.bats`:** con el directorio del estado en modo 777, `rc == 2`, la salida es la clase y no se crea el archivo.
7. **Orden dentro del lock.**
   - Todo ocurre en el mismo subshell con el fd 9 abierto: `flock` → leer y normalizar el estado → `jq` → `mktemp` → `chmod 600` → `mv`.
   - **Test 27:** dos `router_registrar` en paralelo (`&` + `wait`) con destinos distintos dejan las dos claves.
8. **Un rc 64 de `router_destinos` en un consumidor** no se propaga.
   - El consumidor registra `<proveedor> config-invalida` en `consultas.log`, pone `hubo_error=1` y sigue.
   - **Test (Tarea 3):** con `COPILOT_ARQUITECTO_MODELOS='a,,b'` exportado al llamar a `consultar` directamente, el rc es 1.
9. **Tests que faltaban (Tarea 3).**
   - `_validar_entorno` termina con error si `COPILOT_ARQUITECTO_MODELOS` es inválido.
   - `estado` con un JSON corrupto muestra `router: estado ilegible` y sale 0.
10. **`router_proxima_liberacion` tiene consumidor.**
    - Cuando todos los destinos de un tipo están en pausa, `consultar` y el crítico escriben en stderr `SIN CUOTA: próximo <destino> <ISO>`.
    - Hay un test de esa línea en el revisor.
11. **Verificación.**
    - El comando verde de la Tarea 3 incluye `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`.
    - La Tarea 2 suma `bash $S/verificar.sh ai-router 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`.
12. **Temporales de agy.**
    - Se crean con `umask 077` en `mktemp "$STATE/agy-in.XXXXXX"` y `mktemp "$STATE/agy-texto.XXXXXX"`.
    - En `criticos.sh` se registran con `_critico_temporal_agregar` antes de escribir en ellos.
    - **Test:** después de una crítica y de una revisión no queda ningún `agy-in.*` ni `agy-texto.*` en `$STATE`.
13. **Guarda de Copilot en `consultar`.**
    - Es igual a `criticos.sh:323-327`: si la cuenta está vacía o es `muni-graneros`, se omite y se registra `copilot sin-entidad`.
    - **Test:** un repo personal con `COPILOT_CUENTA=muni-graneros` hace 0 llamadas al worker.
14. **Cómo se clasifica.** Se lee con `texto="$(cat -- "$archivo")"` y luego `grep -qiE "$patron" <<<"$texto"`, igual que `es_error_cuota`.
15. **Test 25 de `router.bats`, completo:**
    ```
    run env -u BATS_TEST_TMPDIR ROUTER_AHORA=1 AI_ROUTER_STATE="$AI_ROUTER_STATE" bash -c 'source "$1"; router_pausar d cuota; jq -e ".d.hasta > 1000000000" "$AI_ROUTER_STATE"' _ "$BATS_TEST_DIRNAME/../scripts/comun.sh"
    ```
    Afirma `[ "$status" -eq 0 ]`.

**Sellado sin una séptima crítica (`ARQ_CRITICA_PLAN=0`).**

- El plan pasó seis rondas: Gemini en las rondas 1 a 3 y Opus en las 4 a 6.
- Cada ronda encontró defectos más finos, y los de la sexta ya son de detalle de tests y de códigos de salida. Todos están incorporados arriba.
- Una séptima ronda gasta Claude con rendimiento decreciente. La revisión de Opus sobre el código construido (`revisar`) sigue siendo obligatoria y cubre lo que quede.

## Segunda cuenta de Copilot (decisión final de César del 4-dic; manda sobre todo lo anterior)

**Decisión.** César la tomó en tres pasos el 4-dic:

1. Primero eligió «solo modelos».
2. Después incluyó las segundas cuentas para Hefesto y personal, asumiendo el riesgo de los términos de uso.
3. Al final, ante el riesgo de que sean **licencias de estudiante, que suelen prohibir el uso comercial**, las limitó a **lo personal**: nunca Hefesto, que es una empresa, ni muni.

Hefesto también vive en `~/Dev/personal`, así que la ruta no sirve para distinguirlo. Por eso se habilita **solo con una lista explícita** que mantiene César.

**Alcance de este plan:** solo Copilot 2 (`cbuguenom3lla`, con `GH_CONFIG_DIR=$HOME/.config/gh-student2`). **agy 2 queda fuera** y va a un carril propio (`agy-sesion`). Brain comprobó el 4-dic que `XDG_CONFIG_HOME` no separa las cuentas: agy guarda el token en `$HOME/.gemini/antigravity-cli`, y cada login pisaba el de la otra cuenta. Ahora la cuenta 2 vive en `HOME=~/.agy-cuenta2` (`~/.local/bin/agy2`). Ese carril incluye devolver el token renovado y validado desde la copia efímera (`criticos.sh:467-470`).

### Lista de repos habilitados

- **Archivo:** `$HOME/.config/ai-router/segundas-cuentas.repos`. Lo escribe César a mano; la skill nunca lo crea ni lo modifica.
  - Lleva una ruta absoluta por línea: el `git-common-dir` del repo (por ejemplo `/home/cesar/.config-claude/.git`).
  - Las líneas vacías y las que empiezan con `#` se ignoran.
  - Debe ser un archivo regular del usuario, sin enlace simbólico y sin permiso de escritura para el grupo ni para otros. Si no cumple, se trata como vacío y el router avisa una vez por stderr: `segundas-cuentas.repos ignorado: permisos`.
- **Función `_router_segunda_habilitada`**, en `router.sh` (Tarea 1). Sale 0 solo si se cumplen todas estas condiciones:
  - `REPO` está definido;
  - `c="$(git -C "$REPO" -c core.fsmonitor=false rev-parse --path-format=absolute --git-common-dir)"` funciona;
  - `realpath -e -- "$c"` funciona;
  - el resultado es **igual** a `realpath -e` de alguna línea de la lista.

  En cualquier otro caso sale 1. Para muni no hay excepción, porque un repo muni nunca debe estar en la lista. Aun así, `router_destinos muni` no emite `copilot2:` aunque el repo esté en la lista.
- **Variables:**
  - `ROUTER_SEGUNDAS_LISTA` cambia la ruta del archivo. Solo la usan los tests.
  - `ROUTER_SEGUNDAS=0` apaga la segunda cuenta.
  - Ambas se agregan al `unset` de `tests/aislar.bash`.

### Tarea 1 (añadido): destino `copilot2:`

- `ROUTER_COPILOT2_CUENTA=cbuguenom3lla` se asigna en `router.sh` de forma simple, sin `${…:-}` ni `readonly`. Se pisa siempre al cargar el archivo.
- `router_destinos personal|hefesto`: por cada modelo de Copilot imprime `copilot:<m>` y, justo después, `copilot2:<m>`. El segundo solo aparece si se cumplen las tres condiciones:
  - `ROUTER_SEGUNDAS` no es `0`;
  - existe el directorio `$HOME/.config/gh-student2`;
  - `_router_segunda_habilitada` sale 0.
- La entidad `hefesto` no bloquea por sí misma; manda la lista. Un repo de Hefesto no se pone en la lista: esa es la regla de César, y SKILL.md la escribe.
- `router_destinos` nunca emite `agy2:`.

**Tests nuevos en `router.bats`.** Cada test hace `export REPO=<repo de prueba>` y `ROUTER_SEGUNDAS_LISTA=$BATS_TEST_TMPDIR/lista` (en modo 600).

- **28.** El repo está en la lista, existe `.config/gh-student2` y `COPILOT_ARQUITECTO_MODELOS=c,d`. La salida de `router_destinos personal` termina exactamente en `copilot:c copilot2:c copilot:d copilot2:d`, una por línea.
- **29.** La lista está vacía: no sale `copilot2:`.
- **30.** No existe `.config/gh-student2`: no sale `copilot2:`.
- **31.** `ROUTER_SEGUNDAS=0`: no sale `copilot2:`.
- **32.** Sin `REPO`: no sale `copilot2:`.
- **33.** La lista tiene modo 666: no sale `copilot2:`, y stderr contiene `ignorado: permisos`.
- **34.** Hay un worktree en `$BATS_TEST_TMPDIR/wt` de un repo que está en la lista, y `REPO` apunta al worktree: sale `copilot2:c`.
- **35.** `ROUTER_COPILOT2_CUENTA=x` está exportado antes de cargar `comun.sh`: la variable vale `cbuguenom3lla`.
- **36.** Es una comprobación de forma, no de comportamiento: `grep -c -- '-c core.fsmonitor=false rev-parse' scripts/router.sh` es 1 o más.
- **37.** Con el repo en la lista y `ROUTER_ENTIDAD` cualquiera, `router_destinos muni` no imprime `copilot2:`.

### Tarea 3 (añadido): consumidores de `copilot2:`

- **Filtro.** Es `case "$destino" in copilot:*|copilot2:*) ;; *) continue ;; esac`. El filtro de Gemini queda `agy:*`.
- **Guardas de Copilot por destino.** Esto corrige la crítica 10 #1 y reemplaza a la línea «guardas previas … quedan fuera del bucle».
  - Fuera del bucle de `_critico_copilot` quedan solo el veto por entidad (`criticos.sh:313-320`) y la guarda del worker (`:329-334`). Lo mismo vale para el caso `copilot` de `consultar`.
  - La guarda de cuenta (`:322-327`) entra al bucle:
    - `copilot:` exige que `_copilot_cuenta` no sea vacía ni `muni-graneros`. Si falla, registra `copilot sin-entidad` y sigue con el siguiente destino.
    - `copilot2:` exige `_router_segunda_habilitada`.
- **Llamada.** Cada `copilot2:<m>` llama `COPILOT_CUENTA="$ROUTER_COPILOT2_CUENTA" COPILOT_ARQUITECTO_MODEL="$m" copilot_lectura …`.
  - `copilot_lectura` y `_copilot_cuenta` (`proveedores.sh:713-747`) aceptan `COPILOT_CUENTA=cbuguenom3lla` **solo si** `_router_segunda_habilitada` sale 0. Así `copilot-envios.log` registra `cuenta=cbuguenom3lla`.
- **Claves.** `PROVEEDOR=copilot`. Solo `MODELO_USADO` y la clave de `consultas.log` llevan el sufijo: `copilot2-<m>`. De ese modo `encolar`, `_cadena_confirmar_minimax` y `revisor-$ronda.txt` no cambian.
- **Worker sin el parche.** Si el stderr del worker contiene `COPILOT_CUENTA desconocida`, el worker instalado todavía no tiene la Tarea 4. Entonces el destino se omite **sin escribir en el router**, se registra `copilot2 worker-sin-parche` y se sigue.

**Tests nuevos.** En todos, el repo está en la lista, existe `.config/gh-student2` y `copilot:<m>` está en pausa.

- **B.** En `consultar`, el worker falso registra `env` y recibe `COPILOT_CUENTA=cbuguenom3lla`. Si el worker sale 3 con `COPILOT_CUENTA desconocida`, `consultas.log` contiene `copilot2 worker-sin-parche` y `$AI_ROUTER_STATE` no tiene la clave `copilot2:<m>`.
- **B2.** Lo mismo con `bash "$ARQ" sellar demo` (el crítico), en el worktree `$BATS_TEST_TMPDIR/wt` y sin `COPILOT_CUENTA` exportada: el worker recibe `COPILOT_CUENTA=cbuguenom3lla`.
- **B3.** Un `revisar` con zona sensible tocada, respondido por `copilot2:`, sale 4 y deja `copilot` en `pendientes.tsv`.
- **B4.** Un repo que **no** está en la lista, con `COPILOT_CUENTA=cbuguenom3lla` exportado, hace que `_copilot_cuenta` salga 1.
- **Máscaras.** `_mascaras_secretos` (`proveedores.sh:147-151`) tapa también `$HOME/.config/gh-student2`, `$HOME/.antigravity-student2`, `$HOME/.agy-cuenta2` y `$HOME/.config/ai-router`, con `--tmpfs` si existen.
  - **Test (`respaldo.bats`):** con los cuatro directorios presentes, los argumentos de bwrap de `codex_lectura` y de `gemini_lectura` contienen los cuatro `--tmpfs`.

### Clase `sesion` (Tarea 1 y Tarea 3)

- Se evalúa **antes** que agotado y cuota, y casa, sin distinguir mayúsculas, con `ROUTER_PATRON_SESION`. El valor por defecto es:

  ```
  authentication timed out|not (logged in|authenticated)|(please |re-?)(log ?in|authenticate)|login required|unauthenticated|session expired
  ```

- Pausa con `tipo:"sesion"` durante `ARQ_ENFRIAMIENTO_MIN`, con la misma validación. `router_registrar` sale 0. `router_pausar` acepta `sesion`.
- **Aviso único.** Si antes de registrar no había una entrada `sesion` vigente para ese destino, se escribe una sola vez en stderr. El texto depende del destino:
  - `agy:*`: `SIN SESIÓN: <destino> (volver a iniciar sesión en agy)`;
  - `copilot:*`: `SIN SESIÓN: <destino> (gh auth login de la cuenta)`;
  - `copilot2:*`: `SIN SESIÓN: <destino> (gh auth login con GH_CONFIG_DIR=~/.config/gh-student2)`.
- `estado` muestra `router <destino>: sesion hasta <ISO>`. `ROUTER_PATRON_SESION` se agrega al `unset` de `aislar.bash`.
- **Tests de `router.bats`:**
  - **38.** Con `ROUTER_AHORA=$T0`, el texto `Error: authentication timed out` registra `sesion`. La pausa sigue vigente en `T0+1799` y ya no en `T0+1801`. El stderr contiene `SIN SESIÓN: agy:a`.
  - **39.** Un segundo registro en `T0+10` no escribe `SIN SESIÓN` (`run --separate-stderr`).
  - **40.** `authentication timed out ... 429 Too Many Requests` se clasifica como `sesion`.
- **Test D (`respaldo.bats`):** el mock de agy sale 1 con `authentication timed out` en stderr. Tras `consultar`, `.tipo` de `agy:gemini-4-neon-high` es `sesion`.

### Precisiones de la crítica 10

1. **`ARQ_ENFRIAMIENTO_MIN=0`** desactiva `cuota` y `sesion`, pero no `agotado`. Con 0, el aviso de `sesion` se repite en cada llamada. Lo dicen SKILL.md y el comentario de `comun.sh:39`.
   - **Tests:** con 0, `cuota` no pausa y `agotado` sí pausa.
2. **Directorio del estado.** Se crea así, dentro del subshell con `umask 077`:

   ```
   if [[ ! -e "$dir" ]]; then mkdir -p -- "$dir" && chmod 700 -- "$dir"; fi
   ```

   Después vienen las comprobaciones `-O`, `! -L` y sin escritura para el grupo ni para otros. Si `$dir` existe y no es un directorio, sale 2.
3. **Éxito de agy.**
   - Exige `rc==0`, `status=="SUCCESS"` y `(.result.response|type)=="string"` no vacía. Si no se cumple, sale 1 con `respuesta vacía de agy`.
   - **Test:** con `response:null` y exit 0, `consultar` registra `error`.
4. **Salidas de `gemini_lectura`.**
   - El stdout de agy se captura en `mktemp "$STATE/agy-out.XXXXXX"` (modo 600) y se borra junto con `agy-in.*` y `agy-texto.*`. El test de temporales incluye `agy-out.*`.
   - Si agy falla, `gemini_lectura` no escribe nada en stdout y solo deja `.result.error` en stderr. En `consultar` se clasifica el stderr del lanzador, no `$respuesta`. En `_critico_gemini` se anexa `.result.error` a `error.tmp` y nunca `.result.response`.
   - **Test:** un resultado `SUCCESS`, con `429 Too Many Requests` dentro de `response` y exit 1, no registra `cuota`.
5. **`SIN CUOTA: próximo <destino> <ISO>`.**
   - Se emite al terminar el bucle de un proveedor (`gemini` o `copilot`), tanto en `consultar` como en cada crítico, y solo si todos sus destinos se saltaron por pausa. Se calcula con `router_proxima_liberacion` sobre la lista de ese proveedor.
   - Hay test en el revisor y en el crítico Gemini.
6. **Test 22 de `router.bats`.** La entrada es `HTTP 429 Too Many Requests token=ghp_ABCDEF123`. `.motivo` contiene `[REDACTADO]` y no contiene `ghp_`. El orden es redactar y después truncar a 80.
7. **Test 3 de la Tarea 2** (crítica 6 #2).
   - La aserción sobre `consultas.log` va solo en `respaldo.bats`.
   - En `criticos.bats` se afirma `gemini cuota` de `_critico_registrar` y `arg_tras agy 2 --model == gemini-4-carbon-high`.
8. **`aislar_entorno`.**
   - Usa `export AI_ROUTER_STATE="${BATS_TEST_TMPDIR:-${BATS_FILE_TMPDIR:?}}/router/cooldowns.json"`.
   - El constructor anota en el commit de la Tarea 1 la salida de `grep -n setup_file skills/minimax-con-arquitecto-claude/tests/*.bats`.

### SKILL.md (sección «Rotación de modelos (router)»)

La viñeta de las segundas cuentas queda así:

> Copilot 2 (`cbuguenom3lla`, `~/.config/gh-student2`) rota **solo en repos personales no comerciales** listados por César en `~/.config/ai-router/segundas-cuentas.repos` (un git-common-dir por línea); nunca Hefesto ni muni (César, 4-dic: posible licencia de estudiante y términos de uso). `ROUTER_SEGUNDAS=0` la apaga. agy 2 aún no rota (carril `agy-sesion`).

Además:

- se agrega la línea de `sesion`: «agy/gh pidió autenticarse; pausa 30 min, avisa una vez; se resuelve iniciando sesión, no esperando cuota»;
- se agrega la precisión de `ARQ_ENFRIAMIENTO_MIN=0`.

El test 10 exige que la sección contenga `cooldowns.json`, `segundas-cuentas.repos`, `SIN SESIÓN` y `copilot-worker`.

## Tarea 4: `bin/copilot-worker` acepta `cbuguenom3lla` solo en repos de la lista

El `bin/copilot-worker` del repo es idéntico al instalado en `/usr/local/bin` (comprobado con `diff -q` el 4-dic). El cambio se hace en el repo, con su test. **César lo instala con sudo**: el constructor no ejecuta `sudo` ni `bin/instalar.sh`.

**Constantes nuevas**, junto a la línea 26, con overrides que solo usa el test, igual que `COPILOT_DEV_RAIZ` (línea 24):

- `CUENTA_PERSONAL2="cbuguenom3lla"`;
- `GH2_DIR="${COPILOT_GH2_DIR_TEST:-/home/cesar/.config/gh-student2}"`;
- `LISTA2="${COPILOT_LISTA2_TEST:-/home/cesar/.config/ai-router/segundas-cuentas.repos}"`.

**Cambios en el control de la cuenta:**

- El `case` de las líneas 75-78 acepta también `$CUENTA_PERSONAL2`. El mensaje sigue empezando con `COPILOT_CUENTA desconocida`.
- Si `COPILOT_CUENTA` es `$CUENTA_PERSONAL2`, el worker exige tres cosas:
  - `ENTIDAD=personal`;
  - que `LISTA2` sea un archivo regular, sin enlace simbólico y sin escritura para el grupo ni para otros;
  - que el `realpath -e` del `git-common-dir` (el mismo `COMUN` de la línea 62) sea igual al `realpath -e` de alguna línea de la lista.

  Si algo falla, sale con `no_disponible "negado: COPILOT_CUENTA=$COPILOT_CUENTA solo en repos de $LISTA2 ($RUTA)"`.
- La regla de la línea 83 acepta `$CUENTA_PERSONAL` o `$CUENTA_PERSONAL2`.
- **Token.** Solo cuando `CUENTA == CUENTA_PERSONAL2`, el paso 3 usa `GH_CONFIG_DIR="$GH2_DIR" timeout 20 gh auth token --user "$CUENTA"`. El valor de `GH_CONFIG_DIR` que trae el entorno se ignora para esa cuenta.

**Test:** `bin/tests/test-copilot-worker-entidad.sh`.

- **Preparación.**
  - El stub de `gh` agrega a `$T/gh.log` la línea `GH_CONFIG_DIR=${GH_CONFIG_DIR:-} $*` antes de su `exit 1`.
  - `caso` exporta `COPILOT_GH2_DIR_TEST=$T/gh2` y `COPILOT_LISTA2_TEST=$T/lista`. `$T/lista` (modo 600) contiene el `git-common-dir` de `$T/dev/personal/r`.
- **Casos nuevos:**
  1. «wt personal + cbuguenom3lla usa su gh»: espera `sin token de gh para la cuenta cbuguenom3lla`.
  2. «wt muni + cbuguenom3lla se niega»: espera `negado: COPILOT_CUENTA=cbuguenom3lla`.
  3. «personal fuera de la lista + cbuguenom3lla se niega»: un segundo repo, `$T/dev/personal/r2`, que no está en la lista. Espera `negado: COPILOT_CUENTA=cbuguenom3lla solo en repos de`.
  4. **Rojo de la ruta fija.** Es una invocación propia con `env GH_CONFIG_DIR=/x COPILOT_CUENTA=cbuguenom3lla …` en `$T/wt/personal`. `gh.log` contiene `GH_CONFIG_DIR=$T/gh2 auth token --user cbuguenom3lla` y no contiene `GH_CONFIG_DIR=/x auth token --user cbuguenom3lla`.
  5. «cuenta inventada se niega», como regresión.
- Todos los `grep` sobre `gh.log` van **antes** del `rm -rf "$T"`. Los 6 casos existentes siguen pasando.

**Verificación:**

- `bash $S/verificar.sh ai-router 4 --rojo 'bash bin/tests/test-copilot-worker-entidad.sh'`
- `bash $S/verificar.sh ai-router 4 'bash bin/tests/test-copilot-worker-entidad.sh'`
- `bash $S/verificar.sh ai-router 4 'bash bin/tests/test-copilot-worker-timeout.sh'`
- `bash $S/verificar.sh ai-router 4 'shellcheck -x bin/copilot-worker'`

**Alcance agregado:** solo `bin/copilot-worker` y `bin/tests/test-copilot-worker-entidad.sh`. Nada más de `bin/` cambia.

**Quién construye.** En zona sensible construye Codex, o sonnet si Codex no tiene cuota. Es la regla de César del 3-dic, en la memoria `feedback-minimax-fuera-de-zona-sensible`. Revisa Opus, por orden de Brain del 4-dic, porque Copilot personal no tiene cuota mensual. La aprobación de Opus es final.

## Verificación final

- `bash $S/verificar.sh ai-router final '~/bin/carga-segura ai-router-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh ai-router final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ai-router final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- **`ai-architect-dispatch`:** va a un plan posterior. Necesita una compuerta de datos personales, una decisión sobre la entidad muni-kit y un manejo único de los traps.
- **Segundas cuentas en muni y Hefesto:** prohibidas. **agy 2:** carril `agy-sesion`. **Instalar** `bin/copilot-worker` en `/usr/local/bin` (sudo, lo hace César). **Crear `segundas-cuentas.repos`:** lo hace César.
- **Gemini CLI:** ya no sirve para cuentas individuales.
- **`bin/copilot-worker` fuera de la Tarea 4:** sigue pasando el prompt por argv a `gh copilot` (`:135`) y descartando el JSONL cuando falla; eso no se toca. Instalarlo en `/usr/local/bin` requiere sudo y lo hace César.
- **Sandbox del revisor Gemini.**
- **Instalación:** la hace el coordinador.
- **Otros scripts:** `deepseek.sh`, `comprobar-entrega.sh`, `verificar.sh` y las cadenas por sesión.
- **`CARGA_MAX_TRABAJOS`:** no se sube.
- **Docker:** no permitido.

PLAN_LISTO
