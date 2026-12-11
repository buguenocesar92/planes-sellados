Zona sensible: arnés de revisión y crítica de la skill (criticos.sh, proveedores.sh, comun.sh, claude-arquitecto.sh). Construye Codex (opción B), revisa Opus.

# ai-router: rotación de modelos y proveedores para críticos y revisores

Todas las rutas son relativas a la raíz del repo config-claude.
`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.
Esta es la versión 6. Integra las críticas de Gemini (rondas 1–3) y de Opus (rondas 4 y 5).

**Alcance reducido en la versión 6.** El comando `ai-architect-dispatch` sale de este plan y va a uno posterior (`ai-dispatch`). Es una vía nueva por la que el prompt sale a terceros, y antes necesita dos decisiones de César: un filtro de datos personales y la entidad muni-kit. Aquí queda solo el router dentro de la skill.

## Datos de cliente: no

## Diagnóstico

Decisiones de César del 4-dic, transmitidas por Brain y confirmadas por César en la parte de las cuentas:

- Rotar solo modelos y proveedores, sin segundas cuentas, porque eso viola los términos de Copilot y Google.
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

- Obtienen la lista con `lista="$(router_destinos "$(_router_entidad)")" || return $?` y la filtran en bash: `while IFS= read -r destino; do [[ "$destino" == agy:* ]] || continue; …; done <<<"$lista"`, sin `grep`.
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
- Si la guarda falla, omite los `copilot:*`, registra `copilot no-disponible` en `consultas.log` y no escribe en el router.
- Esta guarda no veta `muni-graneros`. Ese veto lo pone `router_destinos muni`.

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
- que **no se rotan segundas cuentas** del mismo proveedor (decisión de César del 4-dic, por los términos de uso);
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
- `bash $S/verificar.sh ai-router 3 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/scripts/router.sh skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`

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

## Verificación final

- `bash $S/verificar.sh ai-router final '~/bin/carga-segura ai-router-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh ai-router final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ai-router final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- **`ai-architect-dispatch`:** va a un plan posterior. Necesita una compuerta de datos personales, una decisión sobre la entidad muni-kit y un manejo único de los traps.
- **Segundas cuentas:** prohibidas por decisión de César.
- **Gemini CLI:** ya no sirve para cuentas individuales.
- **`/usr/local/bin/copilot-worker`:** pasa el prompt por argv (`:135`) y descarta el JSONL cuando falla. Cambiarlo requiere sudo, y lo hace César.
- **Sandbox del revisor Gemini.**
- **Instalación:** la hace el coordinador.
- **Otros scripts:** `deepseek.sh`, `comprobar-entrega.sh`, `verificar.sh` y las cadenas por sesión.
- **`CARGA_MAX_TRABAJOS`:** no se sube.
- **Docker:** no permitido.

PLAN_LISTO
