Zona sensible: credenciales y cuentas de Copilot (`bin/copilot-worker`, cadena del arnés). Construye sonnet (pedido de Brain, 6-dic). Revisa Opus.

# copilot-cuota-por-cuenta: la cuota de Copilot va por cuenta y un 402 agota la cuenta hasta el mes siguiente

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`, `W=bin/copilot-worker`. Base: f74ca1e (main de config-claude, ya con las máscaras 72a9889/a37730b, `/run` en tmpfs ccce550 y gemini-vetado). Las citas `archivo:línea` son sobre f74ca1e.

## Datos de cliente: no

## Diagnóstico

Brain pide (6-dic) que el enfriamiento y el estado de cuota de Copilot vayan **por cuenta**. Hoy la cuenta 1 (`buguenocesar92`) está en HTTP 402 por cuota mensual, y la cuenta 2 (`cbuguenom3lla`, con su propia configuración de gh en `~/.config/gh-student2`) responde. El código actual tiene tres problemas:

1. **La clave de cuota no tiene cuenta.** `proveedores.sh:999` y `criticos.sh:341` usan `clave="copilot-<modelo>"`. Si una cuenta se agota, el enfriamiento cubre a todas.
2. **La cuenta 2 no existe para el arnés ni para el worker.**
   - `_copilot_cuenta` (`proveedores.sh:732-748`) devuelve una sola cuenta, `muni-graneros` o `buguenocesar92`.
   - `$W:25-26` y `$W:76-78` solo aceptan esas dos cuentas.
   - El token se pide con `gh auth token --user "$CUENTA"` (`$W:109`) sobre la configuración de gh por defecto, donde no está `cbuguenom3lla`.

   `grep -rn 'cbuguenom3lla\|gh-student2' ~/.config-claude` no da nada.
3. **Un 402 se trata como enfriamiento de 30 minutos.** Ante cualquier fallo de `gh copilot`, el worker sale 3 (`$W:160-166`). El arnés lo marca con `marcar_agotado` (`proveedores.sh:1024-1028`, `criticos.sh:377-382`), que vence en `ARQ_ENFRIAMIENTO_MIN`. La memoria del 4-dic registra que el 402 trae el texto «exceeded your monthly quota» y que se vio en la salida del CLI; **no se capturó** el `type` del evento JSON ni una línea literal. Por eso la detección se apoya en el stderr (donde el mock `402` de cw3 lo escribe) y en los eventos JSON que no son `assistant.*`, `tool.*` ni `user.*`. Si la CLI lo publicara solo como un evento `assistant.*`, no se detectaría como 402: el worker sale 3 (enfriamiento de 30 min, el comportamiento de hoy), que es el fallo seguro. La cuota no vuelve hasta el reinicio mensual, así que reintentar cada 30 minutos es inútil.

4. **Un fallo de entidad cuenta como cuota** (pedido de dev-8e vía Brain, 6-dic).
   - `_copilot_cuenta` (`proveedores.sh:732-748`) solo mira la ruta real. Un worktree bajo `~/ai-worktrees` queda «fuera de una entidad conocida» (rc 3) aunque su repo principal viva en `~/Dev/personal`. El worker sí lo resuelve por `git-common-dir` (`$W:57-69`).
   - El worker sale 3 también cuando niega por entidad (`$W:72`, `:78`, `:81`, `:84`, `:91`), y el arnés trata cualquier rc 3 como cuota (`proveedores.sh:1024-1028`). Así, un problema de ruta deja enfriamiento de 30 min y oculta a Copilot.

**Riesgo legal pendiente de César (compuerta):** la cuenta 2 (`cbuguenom3lla`, configuración `gh-student2`) parece tener un plan de Copilot de estudiante. Por ella pasaría código de Hefesto, una empresa. No está verificado si ese plan permite uso comercial, ni si los términos de GitHub permiten usar una segunda cuenta cuando se agota la cuota de la primera. César decidió (6-dic, vía Brain: «Sí, encender en Hefesto») encenderla por defecto en Hefesto y personal; en muni queda apagada hasta el router (el veto por entidad ya la excluye: cpc5, cpc12, cpc13). En el código la compuerta sigue cerrada si falta la variable (falla cerrado): la cuenta 2 solo entra si `COPILOT_CUENTA2_HABILITADA=1`. El encendido por defecto lo hace la instalación (ver «Despliegue»), no el código. Las dos condiciones legales siguen sin verificar y se le recuerdan a César en el reporte.

**Cuentas por entidad** (decisión de César del 4-dic: Copilot 1 y Copilot 2 trabajan; solo viaja código):

- **Repo personal (incluye Hefesto, que vive bajo `~/Dev/personal`):** primero `buguenocesar92` y después `cbuguenom3lla`.
- **Repo municipal:** solo `muni-graneros`. César autorizó la cuenta 2 también en muni, en el orden `muni-graneros` → `cbuguenom3lla` (relayado por Brain el 6-dic). Aun así, queda fuera de este slug y va con el router, porque exige levantar dos vetos de entidad (worker y crítico) con su propio test y su propia revisión. El veto municipal del crítico (`criticos.sh:316-330`) no cambia.

**Otros consumidores del worker** (`grep -rn copilot-worker ~/.config-claude ~/Dev/scripts ~/.local/bin`, 6-dic): `proveedores.sh` y `criticos.sh` (este slug); `~/Dev/scripts/copilot-review:205-211` usa su propia copia hermana `~/Dev/scripts/copilot-worker` y trata cualquier rc ≠ 0 como `no_disponible` (rc 4 y 5 incluidos); `~/Dev/scripts/cve-watcher:115` lo llama con `|| true`. Ninguno compara `== 3` de forma que un 4 o un 5 se vuelva error duro.

**Copia divergente:** `~/Dev/scripts/copilot-worker` (con `tests/copilot-worker.bats`) es otra copia distinta del worker. La instalada en `/usr/local/bin/copilot-worker` es idéntica a `$W` de config-claude (comprobado con `diff -q` el 6-dic). Este slug cambia solo `$W`; la copia de `~/Dev/scripts` queda fuera de alcance.

**Reinicio mensual:** la cuota premium de Copilot se reinicia el día 1 de cada mes. El arnés lo modela por mes UTC: una cuenta agotada el mes `AAAA-MM` (UTC) vuelve a estar disponible cuando cambia el mes UTC.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el cambio itera una lista de cuentas dentro de la cadena (Chain of Responsibility) que ya existe y agrega un estado de cuota nuevo.

## Tarea 1: el worker acepta la cuenta 2 y distingue el 402

En `$W`, únicos cambios:

- **La cuenta nueva:** después de la línea 26 (`CUENTA_PERSONAL="buguenocesar92"`) se agregan `CUENTA_PERSONAL2="cbuguenom3lla"` y `GH_CONFIG_PERSONAL2="/home/cesar/.config/gh-student2"`. La ruta es fija y no se puede sobreescribir, igual que `MUNI_REAL`.
- **Validación de `COPILOT_CUENTA`** (líneas 76-85). El `case` acepta `"$CUENTA_MUNI"|"$CUENTA_PERSONAL"|"$CUENTA_PERSONAL2"`, y el mensaje de cuenta desconocida pasa a `(solo $CUENTA_MUNI, $CUENTA_PERSONAL o $CUENTA_PERSONAL2)`. La regla de entidad personal (líneas 83-85) se niega solo si la cuenta no es ni `$CUENTA_PERSONAL` ni `$CUENTA_PERSONAL2`. La regla municipal (líneas 80-82) no cambia: en muni, cualquier cuenta distinta de `muni-graneros` se niega.
- **`GH_CONFIG_DIR` heredado no se usa nunca.** Para las cuentas distintas de `$CUENTA_PERSONAL2`, el token se pide con `env -u GH_CONFIG_DIR timeout 20 gh auth token --user "$CUENTA"` (`$W:109`); en el subshell de `gh copilot` (`$W:133`), `unset GITHUB_TOKEN GH_CONFIG_DIR`. Test **cw12**: repo personal, `export GH_CONFIG_DIR="$BATS_TEST_TMPDIR/ajeno"`, `COPILOT_CUENTA=buguenocesar92 run "$WORKER" "x" </dev/null`; aserciones: `grep -q 'gh auth token --user buguenocesar92 | GH_CONFIG_DIR= ' "$BATS_TEST_TMPDIR/gh.log"` y `grep -q '^gh copilot .*GH_CONFIG_DIR= GH_TOKEN=tok-buguenocesar92$' "$BATS_TEST_TMPDIR/gh.log"`, además de `[ "$status" -eq 0 ]`. cw12 va en la lista de `@test` de la Tarea 1, después de cw11.
- **Compuerta de la cuenta 2 también en el worker.** Si `"${COPILOT_CUENTA:-}" == "$CUENTA_PERSONAL2"` y `"${COPILOT_CUENTA2_HABILITADA:-}" != 1` (se compara `COPILOT_CUENTA`, no `CUENTA`, que antes de `$W:86` no existe y bajo `set -u`, `$W:18`, abortaría), `sin_entidad "cuenta 2 deshabilitada (COPILOT_CUENTA2_HABILITADA)"` (sale 5) después de la regla personal (`$W:83-85`) y antes de `CUENTA="$COPILOT_CUENTA"` (`$W:86`), así las negaciones por entidad se evalúan siempre primero (cw2 sigue viendo `negado`).
- **Token** (línea 109). Si `CUENTA` es `$CUENTA_PERSONAL2`, el token se pide con `GH_CONFIG_DIR="$GH_CONFIG_PERSONAL2" timeout 20 gh auth token --user "$CUENTA"`; si no, `env -u GH_CONFIG_DIR timeout 20 gh auth token --user "$CUENTA"` (la regla de `GH_CONFIG_DIR` heredado y cw12). `GH_CONFIG_DIR` solo va en el entorno de esa llamada y nunca se exporta.
- **402** (bloque `if (( rc != 0 ))`, líneas 160-167). Antes del `if [[ "$CUENTA" == "$CUENTA_MUNI" ]]` se agrega:

  ```
  diag="$( { cat "$WORKDIR/stderr"; jq -rR '. as $l | (try fromjson catch null) as $j | if ($j|type) != "object" then (if $j == null then $l else empty end) elif ((($j.type // "")|tostring)|test("^(assistant|tool|user)\\.")) then empty elif ((($j.type // "")|tostring)|test("error";"i")) or ($j.data.statusCode? != null) or ($j.data.status? != null) then ($j|tostring) else empty end' "$WORKDIR/salida.jsonl"; } 2>/dev/null || true )"
  if grep -qiE '402.*monthly quota|monthly quota.*402|exceeded your monthly quota' <<<"$diag"; then
    error "cuota mensual agotada para $CUENTA (HTTP 402): no se reintenta hasta el reinicio mensual"
    exit 4
  fi
  ```

  Primero se captura y después se busca: una tubería directa a `grep -q` puede salir 141 por SIGPIPE bajo `set -euo pipefail` (`$W:18`; la misma trampa que evita `comun.sh:82-89`). `(.type // "" | tostring)` evita que un `type` no textual rompa `jq`. Las líneas de stdout que no son JSON se inspeccionan tal cual (con `--output-format json` el texto del modelo siempre viaja dentro de un evento JSON, así que una línea cruda no es contenido del modelo). De los eventos JSON se excluyen siempre `assistant.*`, `tool.*` y `user.*` (aunque traigan `error` o `status`), y de los demás solo se inspeccionan los de error (`type` que contiene `error`, o con `.data.statusCode`/`.data.status`); así un evento que repita el prompt (que puede hablar de «HTTP 402») no marca la cuenta un mes. Solo se busca en el stderr, en esas líneas crudas y en los eventos JSON que no son `assistant.*`, `tool.*` ni `user.*`. Así, el código que Copilot leyó o lo que respondió el modelo (que puede contener «402» o «monthly quota») nunca agota una cuenta por un mes. Además se exigen las dos señales juntas (`402` y `monthly quota` en la misma línea, o el texto `exceeded your monthly quota`): un `HTTP 402` suelto, por ejemplo dentro de un error de otro tipo que repite parte del prompt, no basta.

- **Entidad por las dos rutas, municipal gana.** El bloque `$W:51-69` se reemplaza por este, literal (todas las asignaciones con `git` van dentro de un `if`, así que fuera de un repo git el worker no aborta con 128 bajo `set -euo pipefail`):

  ```
  ENT_RUTA=""; ENT_PRINC=""
  if bajo "$RUTA" "$MUNI_REAL" || bajo "$RUTA" "$RAIZ_DEV/muni"; then ENT_RUTA=muni
  elif bajo "$RUTA" "$RAIZ_DEV/personal"; then ENT_RUTA=personal; fi
  if COMUN="$(git -c core.fsmonitor= rev-parse --path-format=absolute --git-common-dir 2>/dev/null)"; then
    PRINC="$(realpath -m "$(dirname "$COMUN")")"
    if bajo "$PRINC" "$MUNI_REAL" || bajo "$PRINC" "$RAIZ_DEV/muni"; then ENT_PRINC=muni
    elif bajo "$PRINC" "$RAIZ_DEV/personal"; then ENT_PRINC=personal; fi
  fi
  if [[ $ENT_RUTA == muni || $ENT_PRINC == muni ]]; then ENTIDAD=muni
  elif [[ $ENT_RUTA == personal || $ENT_PRINC == personal ]]; then ENTIDAD=personal; fi
  ```

  Así un worktree bajo `~/Dev/personal` de un repo de `~/Dev/muni` queda municipal.
- **Entidad negada sale 5, no 3.** Nueva función `sin_entidad() { error "$*"; exit 5; }` junto a `no_disponible`. Las cinco negaciones por entidad o cuenta pasan de `no_disponible` a `sin_entidad`, con el mismo mensaje: `$W:72`, `:78`, `:81`, `:84` y `:91`. El resto de `no_disponible` (sin token, timeout, Copilot falló, contexto inválido) sigue saliendo 3.

  En el comentario de cabecera, la línea `# Salida:` (12) pasa a `# Salida: 0 ok · 1 uso incorrecto · 3 no disponible (sin token, Copilot falló) · 4 cuota mensual agotada (HTTP 402) · 5 sin entidad o cuenta negada`. La línea 9 pasa a `cualquier otra ruta -> exit 5 (no se adivina)`. La línea 8 agrega `(o cbuguenom3lla con COPILOT_CUENTA, con su gh en ~/.config/gh-student2)` después de `bajo ~/Dev/personal -> buguenocesar92`.

**Tests nuevos:** archivo `$K/tests/copilot-worker-cuentas.bats`. El worker se prueba en `"$BATS_TEST_DIRNAME/../../../bin/copilot-worker"`. El `setup`:

- `export COPILOT_DEV_RAIZ="$BATS_TEST_TMPDIR/Dev"`;
- un repo personal en `$COPILOT_DEV_RAIZ/personal/p` y uno municipal en `$COPILOT_DEV_RAIZ/muni/m`, cada uno con `git init -q <repo>` y `git -C <repo> -c user.name=t -c user.email=t@t commit -q --allow-empty -m x`;
- `unset COPILOT_CUENTA GH_TOKEN GITHUB_TOKEN COPILOT_GITHUB_TOKEN GH_CONFIG_DIR COPILOT_MODEL COPILOT_TIMEOUT COPILOT_CONTEXT_DIR COPILOT_CONTEXT_MAX_KB COPILOT_DEV_RAIZ` (antes del `export COPILOT_DEV_RAIZ`);
- un `gh` simulado en `$BATS_TEST_TMPDIR/bin`, puesto primero en `PATH`. El mock:
  - anota en `$BATS_TEST_TMPDIR/gh.log` la línea `gh $* | GH_CONFIG_DIR=${GH_CONFIG_DIR:-} GH_TOKEN=${GH_TOKEN:-}`;
  - con `auth token --user <u>` imprime `tok-<u>`;
  - con `copilot --`, según `MOCK_GH_MODO`:
    - `ok` (defecto): imprime `{"type":"assistant.message","data":{"phase":"final_answer","content":"OK"}}`;
    - `402`: escribe en stderr `Error: Request failed with status 402: You have exceeded your monthly quota` y sale 1;
    - `falla`: escribe en stderr `Error: no Copilot access (403)` y sale 1;
    - `eco`: imprime en stdout, **cada evento en su propia línea (JSONL)**, `{"type":"tool.execution_complete","data":{"result":"línea 402: exceeded your monthly quota"}}` `{"type":"assistant.message","data":{"content":"status 402: exceeded your monthly quota"}}` y `{"type":"tool.execution_error","data":{"statusCode":402,"error":"exceeded your monthly quota"}}`, escribe en stderr `Error: network` y sale 1.
    - `402json`: imprime en stdout `{"type":"session.error","data":{"message":"Request failed with status 402: You have exceeded your monthly quota"}}` seguido de 50 líneas `{"type":"session.info"}`, deja stderr vacío y sale 1.
    - `400json`: ver cw7.
    - `402txt`: imprime en stdout `Error: Request failed with status 402: You have exceeded your monthly quota`, deja stderr vacío y sale 1.
- El mock se escribe con un heredoc **sin comillas** (`cat > "$BATS_TEST_TMPDIR/bin/gh" <<EOF`), así la ruta de `gh.log` queda expandida y fija al crearlo; las variables que el mock evalúa al correr (`$*`, `${GH_CONFIG_DIR:-}`, `${GH_TOKEN:-}`, `${MOCK_GH_MODO:-ok}`) se escapan con `\$`. Cada test que cambia de modo hace `export MOCK_GH_MODO=<modo>` antes de `run`.

El `setup` hace `unset COPILOT_CUENTA2_HABILITADA` y `: > "$BATS_TEST_TMPDIR/gh.log"` (así los `grep` de cw2, cw6, cw10 y cw11 nunca miran un archivo inexistente). Cada `@test` empieza con su ID. **Toda** llamada al worker en cw1 a cw12 lleva `</dev/null` (`run "$WORKER" "x" </dev/null`), porque el worker lee stdin cuando no es una TTY (`$W:97-98`).

- **cw1: cuenta 2 en repo personal.** `cd` al repo personal; `export COPILOT_CUENTA2_HABILITADA=1`; `COPILOT_CUENTA=cbuguenom3lla run "$WORKER" "x" </dev/null`. Aserciones:
  - `[ "$status" -eq 0 ]`;
  - `grep -q 'gh auth token --user cbuguenom3lla | GH_CONFIG_DIR=/home/cesar/.config/gh-student2 ' "$BATS_TEST_TMPDIR/gh.log"`;
  - `grep -q '^gh copilot .*GH_CONFIG_DIR= GH_TOKEN=tok-cbuguenom3lla$' "$BATS_TEST_TMPDIR/gh.log"`, que confirma que `GH_CONFIG_DIR` no se exportó a la llamada de Copilot.
- **cw2: cuenta 2 en repo municipal se niega.** `cd` al repo municipal; `export COPILOT_CUENTA2_HABILITADA=1` (la configuración real de despliegue); `COPILOT_CUENTA=cbuguenom3lla run "$WORKER" "x" </dev/null`. Aserciones: `[ "$status" -eq 5 ]`, `[[ "$output" == *negado* ]]` y `if grep -q 'auth token' "$BATS_TEST_TMPDIR/gh.log"; then false; fi`.
- **cw3: 402 sale 4.** Repo personal, `MOCK_GH_MODO=402`, sin `COPILOT_CUENTA`. Aserciones: `[ "$status" -eq 4 ]`, `[[ "$output" == *"cuota mensual agotada para buguenocesar92"* ]]`, `[[ "$output" != *tok-* ]]` y `grep -q 'gh auth token --user buguenocesar92 | GH_CONFIG_DIR= ' "$BATS_TEST_TMPDIR/gh.log"` (la cuenta 1 usa la configuración de gh por defecto).
- **cw8: un 402 que llega solo como evento JSON también agota la cuenta.** Repo personal, `export MOCK_GH_MODO=402json`. Aserciones: `[ "$status" -eq 4 ]` y `[[ "$output" == *"cuota mensual agotada para buguenocesar92"* ]]`.
- **cw9: un 402 en una línea cruda de stdout también agota la cuenta.** Repo personal, `export MOCK_GH_MODO=402txt`. Aserciones: `[ "$status" -eq 4 ]` y `[[ "$output" == *"cuota mensual agotada para buguenocesar92"* ]]`.
- **cw10: municipal gana sobre personal en el worker.** `git -C "$COPILOT_DEV_RAIZ/muni/m" worktree add -q "$COPILOT_DEV_RAIZ/personal/wt"` y `cd "$COPILOT_DEV_RAIZ/personal/wt"`, con `COPILOT_CUENTA=buguenocesar92`. Aserciones: `[ "$status" -eq 5 ]` y `if grep -q 'auth token' "$BATS_TEST_TMPDIR/gh.log"; then false; fi`.
- **cw11: sin la compuerta, la cuenta 2 se niega.** Repo personal, `unset COPILOT_CUENTA2_HABILITADA`, `COPILOT_CUENTA=cbuguenom3lla`. Aserciones: `[ "$status" -eq 5 ]`, `[[ "$output" == *"cuenta 2 deshabilitada"* ]]` y `if grep -q 'auth token' "$BATS_TEST_TMPDIR/gh.log"; then false; fi`.
- **cw7: un «402» en el código leído o en la respuesta no agota la cuenta.** Repo personal, `export MOCK_GH_MODO=eco`. Aserciones: `[ "$status" -eq 3 ]` y `[[ "$output" != *"cuota mensual"* ]]`. Segunda parte, `export MOCK_GH_MODO=400json` (el mock imprime en stdout `{"type":"session.error","data":{"message":"Request failed with status 400: prompt too large (cita: HTTP 402)"}}`, deja stderr vacío y sale 1): `[ "$status" -eq 3 ]` y `[[ "$output" != *"cuota mensual"* ]]`.
- **cw4: otro fallo sigue saliendo 3.** Repo personal, `MOCK_GH_MODO=falla`. Aserciones: `[ "$status" -eq 3 ]` y `[[ "$output" != *"cuota mensual"* ]]`.
- **cw6: ruta sin entidad sale 5.** Un repo en `$BATS_TEST_TMPDIR/otro` (fuera de `$COPILOT_DEV_RAIZ`), con `COPILOT_CUENTA=buguenocesar92`. Aserciones: `[ "$status" -eq 5 ]` y `if grep -q 'auth token' "$BATS_TEST_TMPDIR/gh.log"; then false; fi`. Segunda parte: `mkdir "$BATS_TEST_TMPDIR/nogit"`, `cd` ahí (no es repo git), `COPILOT_CUENTA=buguenocesar92 run "$WORKER" "x" </dev/null`: `[ "$status" -eq 5 ]` (no 128).
- **cw5: cuenta desconocida.** Repo personal, `COPILOT_CUENTA=otra`. Aserciones: `[ "$status" -eq 5 ]` y `[[ "$output" == *cbuguenom3lla* ]]` (el mensaje lista las tres cuentas).

**Verificación** (la registra el coordinador):

- Rojo, con los tests escritos y antes de tocar `$W`: `bash $S/verificar.sh copilot-cuota-por-cuenta 1 --rojo 'bats --filter "^cw[138]:" skills/minimax-con-arquitecto-claude/tests/copilot-worker-cuentas.bats'`.
- `bash $S/verificar.sh copilot-cuota-por-cuenta 1 'bats skills/minimax-con-arquitecto-claude/tests/copilot-worker-cuentas.bats'`
- `bash $S/verificar.sh copilot-cuota-por-cuenta 1 'shellcheck -x bin/copilot-worker'`
- Regresión de los tests propios del worker (negaciones por entidad en worktrees y timeout). `test-copilot-worker-entidad.sh:18` compara solo el mensaje (`grep -q -- "$4"`), no el código de salida, así que el cambio de 3 a 5 no lo rompe; el constructor **no** modifica `bin/tests/`: `bash $S/verificar.sh copilot-cuota-por-cuenta 1 'bash bin/tests/test-copilot-worker-entidad.sh && bash bin/tests/test-copilot-worker-timeout.sh'`

## Tarea 2: el arnés recorre las cuentas y guarda la cuota por cuenta

**`$K/scripts/comun.sh`:**

- Nueva función, después de `limpiar_agotado`:

  ```
  # marcar_agotado_mes <clave>: la clave queda sin cuota hasta que cambie el mes UTC (HTTP 402 de
  # Copilot: cuota mensual). No vence con ARQ_ENFRIAMIENTO_MIN.
  marcar_agotado_mes() {
    local clave="$1"
    mkdir -p "$ARQ_GLOBAL/cuota"
    printf 'mes:%s\n' "$(date -u +%Y-%m)" > "$ARQ_GLOBAL/cuota/$clave"
  }
  ```

- En `en_enfriamiento`, justo después de leer `epoch`, se agrega:

  ```
  if [[ "$epoch" =~ ^mes:([0-9]{4}-[0-9]{2})$ ]]; then
    [[ "${BASH_REMATCH[1]}" == "$(date -u +%Y-%m)" ]]
    return
  fi
  ```

  La validación de epoch que sigue no cambia. El comentario de `comun.sh:39` pasa a «0 desactiva el enfriamiento por minutos; no afecta a las marcas `mes:`».

**`$K/scripts/proveedores.sh`:**

- **`_copilot_cuentas`** (nueva, antes de `_copilot_cuenta`) imprime las cuentas en orden, una por línea, o sale 1:
  - **Siempre** se calculan las dos clasificaciones, la de la ruta real y la del padre del `git-common-dir` (ver abajo). Si **alguna** es municipal, la entidad es municipal (municipal gana sobre personal: un worktree bajo `~/Dev/personal` de un repo de `~/Dev/muni` es municipal). Si ninguna es municipal y alguna es personal, es personal. Si ninguna cae, no hay entidad. Si la entidad es municipal y `COPILOT_CUENTA` está puesta y no es `muni-graneros`, o es personal y `COPILOT_CUENTA` no es `buguenocesar92` ni `cbuguenom3lla`, sale 1. Sin entidad determinable y con `COPILOT_CUENTA`, conserva el comportamiento de hoy (devuelve la lista según la cuenta; el worker niega).
  - **Compuerta de la cuenta 2:** si `COPILOT_CUENTA2_HABILITADA` no es exactamente `1`, `cbuguenom3lla` se quita de cualquier lista de abajo; y si `COPILOT_CUENTA` es `cbuguenom3lla` sin la variable, `_copilot_cuentas` sale 1 **de inmediato**, antes de armar la lista (no cae en silencio a la cuenta 1: cpc19, tercera parte). El worker tiene su propia compuerta con la misma variable (Tarea 1), así que ningún otro llamador puede usar la cuenta 2 sin ella.
  - Con `COPILOT_CUENTA` (y la entidad compatible):
    - `muni-graneros` → `muni-graneros`;
    - `buguenocesar92` → `buguenocesar92` y `cbuguenom3lla`;
    - `cbuguenom3lla` → `cbuguenom3lla` y `buguenocesar92`;
    - cualquier otra → sale 1.
  - Sin `COPILOT_CUENTA`, por la ruta real (la misma lógica de hoy): bajo `~/Dev/muni` → `muni-graneros`; bajo `~/Dev/personal` → `buguenocesar92` y `cbuguenom3lla`.
  - La clasificación del padre del repo principal se calcula **siempre**, no solo como respaldo: `dirname` de `git -C "$REPO" -c core.fsmonitor= rev-parse --path-format=absolute --git-common-dir`, resuelto con `realpath -m`, siempre dentro de `if comun="$(git -C "$REPO" -c core.fsmonitor= rev-parse --path-format=absolute --git-common-dir 2>/dev/null)"; then … fi` (un directorio sin git no aborta a un llamador con `set -e`). En los dos caminos (ruta real y `git-common-dir`) la comparación es contra `"$(realpath -m "$HOME/Dev/personal")/"` y `"$(realpath -m "$HOME/Dev/muni")/"`, nunca contra `$HOME` sin resolver (hoy `proveedores.sh:740-743` compara una ruta resuelta con `$HOME` crudo). Se aplica la regla de arriba: si alguna de las dos es municipal, es municipal. Es la misma lógica de `$W:57-69`, y con ella un worktree en `~/ai-worktrees` cuyo repo principal está en `~/Dev/personal` queda como personal. Si tampoco cae, sale 1.
- **Máscaras de credenciales: ya instaladas en main (config-claude 72a9889, Brain, 6-dic).** `_mascaras_secretos` cubre `"$HOME"/.config/gh-*` y `denegar-sensibles.json` niega `Read` en `~/.config/gh-*/**`. Este plan **no** cambia `proveedores.sh:_mascaras_secretos` ni `denegar-sensibles.json`. La rama ya parte de f74ca1e (el `$STATE/base.txt` del sellado apunta ahí). Solo queda un test de regresión del glob, **cpc25** (en `criticos.bats`): `mkdir -p "$HOME/.config/gh-student2"`; `run bash -c 'SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; _mascaras_secretos; printf "%s\n" "${MASCARAS[@]}"' _ "$BATS_TEST_DIRNAME/../scripts"`; aserción: `printf '%s\n' "$output" | grep -qxF "$HOME/.config/gh-student2"`. Este test pasa ya con la base (es regresión, no rojo).
- **`_copilot_cuenta`** pasa a ser, literal: `_copilot_cuenta() { local l; l="$(_copilot_cuentas)" || return 1; printf '%s\n' "${l%%$'\n'*}"; }`. No usa una tubería con `head`, que bajo `pipefail` puede salir 141. El veto de `criticos.sh:327` no cambia.
- **`copilot_lectura`** llama al worker con `</dev/null` (hoy `proveedores.sh:764-765` no redirige stdin). Acepta un tercer argumento opcional `cuenta`. Si viene, se usa en lugar de `_copilot_cuenta`, y solo si es una de las que imprime `_copilot_cuentas`; si no, sale **5** con `copilot: cuenta fuera de la entidad`. Código literal de la validación: `l="$(_copilot_cuentas)" || { echo "copilot: cuenta fuera de la entidad" >&2; return 5; }; [[ "$3" =~ ^[a-z0-9-]+$ && $'\n'"$l"$'\n' == *$'\n'"$3"$'\n'* ]] || { echo "copilot: cuenta fuera de la entidad" >&2; return 5; }` (sin tubería a `grep -q`, por SIGPIPE bajo `pipefail`). `l` se agrega a la línea `local` de `copilot_lectura` (`proveedores.sh:753`: `local sistema="$1" prompt="$2" worker contexto cuenta l`). La cuenta se valida **antes** de `copilot_context`, antes de escribir `copilot-envios.log` y antes de llamar al worker. La salida 5 es que el arnés registra como `sin-entidad`, sin marca de cuota. Si `_copilot_cuenta` falla porque no hay entidad, `copilot_lectura` también sale 5 (hoy sale 3, `proveedores.sh:756`).
- **Rama `copilot)` de `consultar`** (líneas 979-1014). `modelo="${COPILOT_ARQUITECTO_MODEL:-${COPILOT_REVIEW_MODEL:-gpt-6.1-sol}}"`; si `_copilot_cuentas` falla, se registra `"$(date -Iseconds) $tipo copilot sin-entidad"` en `consultas.log`, **sin** `marcar_agotado`, y se pasa al siguiente proveedor. En `consultar` se agregan `cuenta c l` a la línea `local` de `proveedores.sh:778` y `local -a cuentas`. El recorrido es literal (único): `l="$(_copilot_cuentas)" || {…sin-entidad…; continue; }; mapfile -t cuentas <<<"$l"; local i; for ((i=0; i<${#cuentas[@]}; i++)); do cuenta="${cuentas[i]}"; …` (el índice `i` lo usa la rama de timeout). Queda prohibido `while read … < <(_copilot_cuentas)`: el worker lee stdin cuando no es una TTY (`$W:97-98`) y se comería la cuenta 2. Para cada `cuenta` (cada iteración empieza con `rc=0; respuesta=""`), con las ramas **evaluadas en este orden exacto**; cada una termina con `continue`, `break` o `return`. `es_error_cuota` solo se consulta cuando rc no es 0, 4 ni 5, y la condición de hoy `[[ $rc -eq 3 ]] || es_error_cuota` (`proveedores.sh:1024`) baja a la penúltima rama:
  - `clave="copilot-$cuenta-$modelo"`; si `en_enfriamiento "$clave"`, se registra `enfriamiento` y se sigue con la próxima cuenta;
  - se llama `copilot_lectura "$sistema" "$prompt" "$cuenta"`;
  - El comentario de `proveedores.sh:1022-1023` (rc=3 para cuenta sin saldo) se actualiza: 3 = no disponible o timeout, 4 = cuota mensual (402), 5 = entidad o cuenta negada.
  - **rc 0:** `limpiar_agotado "$clave"`, `PROVEEDOR=copilot`, `MODELO_USADO="copilot-$modelo"` (mismo formato que hoy), stderr `ARQUITECTO: copilot ($modelo)` (texto de hoy, `proveedores.sh:1017`, sin cambios) seguido de una línea aparte `ARQUITECTO: copilot cuenta=$cuenta`, log `"$fecha $tipo $clave ok"`, respuesta a `respuesta.tmp`, `return 0`;
  - **rc 4:** `marcar_agotado_mes "$clave"`, stderr `SIN CUOTA MENSUAL: $clave (hasta el cambio de mes UTC)`, log `"$fecha $tipo $clave cuota-mes"`, y se sigue con la próxima cuenta;
  - **rc 5 (sin entidad o cuenta negada):** log `"$fecha $tipo $clave sin-entidad"`, **sin** marca de cuota, y se sigue con la próxima cuenta;
  - **Timeout del worker (`$W:139-141`), condición literal `[[ $rc -eq 3 ]] && grep -q 'no respondió en' "$STATE/error.tmp"`:** literal `for c in "${cuentas[@]:i}"; do [[ "$(cat "$ARQ_GLOBAL/cuota/copilot-$c-$modelo" 2>/dev/null)" == "mes:$(date -u +%Y-%m)" ]] || marcar_agotado "copilot-$c-$modelo"; done` (la cuenta actual y las no probadas; las ya probadas conservan su resultado; un timeout nunca degrada una marca mensual a 30 min), log `"$fecha $tipo $clave timeout"`, y se **salta el resto de las cuentas** (siguiente proveedor): un cuelgue no depende de la cuenta y no debe duplicar la espera;
  - **rc 3 o texto de cuota:** igual que hoy (`marcar_agotado`, log `cuota`) y se sigue con la próxima cuenta;
  - **otro rc:** igual que hoy (log `error`, `hubo_error=1`) y se sigue con la próxima cuenta.

**`$K/scripts/criticos.sh`, `_critico_copilot`:**

- Los pasos 1 a 3 (veto, cuenta no municipal, worker) no cambian.
- Después del paso 3, literal: `local l="" c="" modelo="${COPILOT_ARQUITECTO_MODEL:-${COPILOT_REVIEW_MODEL:-gpt-6.1-sol}}"; local -a cuentas=(); l="$(_copilot_cuentas)" || { _critico_registrar copilot sin-entidad; return 6; }; mapfile -t cuentas <<<"$l"`, y el recorrido literal `local i; for ((i=0; i<${#cuentas[@]}; i++)); do cuenta="${cuentas[i]}"; …`; `while read` prohibido. Todas las variables nuevas son `local` (por alcance dinámico, un `c` global pisaría la variable del bucle de `criticar_plan`, `criticos.sh:720`).
- `modelo` se declara solo en la línea literal de abajo. Queda prohibido derivar el modelo de la clave (`${clave#copilot-}`, hoy en `criticos.sh:373`): con la clave nueva daría `<cuenta>-<modelo>`.
- El paso 4 de hoy (`en_enfriamiento` → `return 6`, `criticos.sh:342-345`) **no** se copia: dentro del bucle pasa a ser la primera rama, `if en_enfriamiento "$clave"; then _critico_registrar copilot enfriamiento; continue; fi`. Si todas las cuentas están en enfriamiento, se aplica la regla final (1 si hubo error, si no 6).
- En cada iteración, antes de clasificar el resultado, se hace el paso 7 (`criticos.sh:366-368`: agregar `$sub/copilot-envios.log` a `$STATE/copilot-envios.log`), para no perder la trazabilidad de lo enviado por cada cuenta (Ley 21.719). Cada rama hace `rm -rf -- "$sub"` antes de su `continue`, `break` o `return` (hoy `:374`, `:377`, `:381`).
- Los pasos 5 a 8 se repiten para cada `cuenta` de `_copilot_cuentas`; cada iteración empieza con `rc=0; respuesta=""` (hoy `rc=0` se fija una sola vez en `criticos.sh:313` y la llamada usa `|| rc=$?` en `:362-363`, así que la cuenta 2 heredaría el rc de la 1), con `clave="copilot-$cuenta-$modelo"`, el mismo `modelo` y `copilot_lectura … "$cuenta"`. Cada intento tiene su propio `sub` limpio.
- **Resultado de cada cuenta**, evaluado en este orden exacto (cada rama termina con `continue`, `break` o `return`; `es_error_cuota` solo se consulta cuando rc no es 0, 4 ni 5, y la condición de hoy de `criticos.sh:377` baja a la penúltima rama):
  - con rc 0, devuelve lo de `_critico_resultado copilot "$modelo" …`;
  - con rc 4, `marcar_agotado_mes`, `_critico_registrar copilot cuota-mes` y sigue con la próxima cuenta;
  - con rc 5, `_critico_registrar copilot sin-entidad` (sin marca de cuota) y sigue con la próxima cuenta;
  - con la condición literal `[[ $rc -eq 3 ]] && grep -q 'no respondió en' "$sub/error.tmp"` (evaluada antes de cualquier `rm -rf -- "$sub"`), literal `for c in "${cuentas[@]:i}"; do [[ "$(cat "$ARQ_GLOBAL/cuota/copilot-$c-$modelo" 2>/dev/null)" == "mes:$(date -u +%Y-%m)" ]] || marcar_agotado "copilot-$c-$modelo"; done` (la cuenta actual y las no probadas; las ya probadas conservan su resultado; un timeout nunca degrada una marca mensual a 30 min), `_critico_registrar copilot timeout` y **no** prueba las cuentas restantes (sale del bucle con el resultado de «agotadas»);
  - con rc 3 o texto de cuota, `marcar_agotado`, `_critico_registrar copilot cuota` y sigue con la próxima cuenta;
  - con otro rc, `_critico_registrar copilot error` y sigue con la próxima cuenta, recordando el error.
- **Al agotarse las cuentas:** devuelve 1 si alguna dio error y 6 si no.
- `cuota-mes`, `timeout` y `sin-entidad` (si falta) se agregan a la lista de resultados documentada en `SKILL.md:60`, entre `cuota` y `ocupado`. En la misma sección se agrega una línea: «Cuenta 2 de Copilot (`cbuguenom3lla`): entra solo con `COPILOT_CUENTA2_HABILITADA=1`, que la instalación deja exportada en Hefesto y personal (decisión de César, 6-dic); nunca en muni (veto por entidad). Worker: 4 = cuota mensual agotada (402), 5 = entidad o cuenta negada. Una marca `mes:` en `$ARQ_GLOBAL/cuota/<clave>` se reactiva con `rm`. Hasta instalar el `bin/copilot-worker` nuevo en `/usr/local/bin`, las salidas 4 y 5 no existen y `COPILOT_CUENTA2_HABILITADA=1` no tiene efecto: no activarla antes». Son los únicos cambios en `SKILL.md`.

**Visibilidad del agotamiento mensual:**

- **`claude-arquitecto.sh`, `_accion_estado` (líneas 914-915).** Hoy solo muestra contenidos `^[0-9]{1,12}$`. Se agrega como `elif` del `if` de la línea 915: si el contenido es `mes:AAAA-MM` y coincide con el mes UTC actual, imprime `<clave>: sin cuota mensual (hasta el cambio de mes UTC; marcado AAAA-MM; para reactivar: rm "$ARQ_GLOBAL/cuota/<clave>")`, con `$ARQ_GLOBAL` y `<clave>` expandidos.
- **`$K/hooks/arquitecto-sesion.sh` (líneas 36-49).** Entre la línea 42 (`epoch="$(cat …)"`) y la línea 43 (`[[ "$epoch" =~ ^[0-9]{1,12}$ ]] || continue`, que no cambia) se inserta una sola rama, literal: `if [[ "$epoch" =~ ^mes:([0-9]{4}-[0-9]{2})$ ]]; then if [[ "${BASH_REMATCH[1]}" == "$(date -u +%Y-%m)" ]]; then texto="$texto"$'\n'"$clave sin cuota mensual (hasta el cambio de mes UTC; para reactivar: rm $archivo)."; fi; continue; fi`, donde `$clave` y `$archivo` son las variables que el bucle ya usa para el nombre y la ruta de la marca (si se llaman distinto en el hook, se usan esas, mismo texto). Una marca de otro mes no se muestra. La regex de clave del hook pasa a `^[a-zA-Z0-9][a-zA-Z0-9._-]{0,60}$`, para aceptar el `.` de los modelos.
- **Test del hook:** en el archivo de tests de hooks del skill (`$K/tests/hooks.bats`), se agrega **cpc10** (modelo de invocación: los helpers `sesion` y `contexto` de `hooks.bats:22-27`, entrada JSON `SessionStart` con `cwd`). Literal: `mkdir -p "$G/cuota"; printf 'mes:%s\n' "$(date -u +%Y-%m)" > "$G/cuota/copilot-buguenocesar92-gpt-6.1-sol"; run sesion; [ "$status" -eq 0 ]; [[ "$(contexto)" == *"copilot-buguenocesar92-gpt-6.1-sol sin cuota mensual"* ]]; [[ "$(contexto)" == *"para reactivar: rm "* ]]` (`G="$XDG_STATE_HOME/minimax-arquitecto"`, `hooks.bats:12-17`, es el `ARQ_GLOBAL` que lee el hook). Segundo caso del mismo test: `printf 'mes:2000-01\n' > "$G/cuota/copilot-buguenocesar92-gpt-6.1-sol"; run sesion; [[ "$(contexto)" != *"sin cuota mensual"* ]]`.

**`$K/tests/calidad.bats`:** la línea 21 pasa a `grep -Fq 'MODELO_USADO="copilot-$modelo"' <<<"$bloque"`. La rama de rc 0 dentro del bucle de `consultar` conserva `PROVEEDOR=copilot` en su propia línea y las dos directivas `# shellcheck disable=SC2034  # los consume claude-arquitecto.sh al volver de consultar.` con ese texto exacto, justo antes de cada asignación (`calidad.bats:17-21` toma ese bloque). Es el único cambio en `calidad.bats`.

**`$K/tests/aislar.bash`:** se agrega `COPILOT_CUENTA2_HABILITADA` a la lista del `unset` de `aislar_entorno` (línea 18), para que los tests no dependan de si quien los corre la tiene exportada. Es el único cambio en ese archivo.

**Tests nuevos en `$K/tests/criticos.bats`** (al final; usan los helpers del archivo). Exportan literal `export COPILOT_CUENTA2_HABILITADA=1`: cpc1, cpc2, cpc4, cpc5, cpc7, cpc11, cpc12, cpc13, cpc14, cpc15, cpc17, cpc18, cpc20, cpc22, cpc23, cpc24 y la segunda parte de cpc19. Hacen literal `unset COPILOT_CUENTA2_HABILITADA`: cpc3, cpc6, cpc8, cpc9, cpc16, cpc21 y la primera y tercera parte de cpc19. En cpc12 y cpc13 la compuerta va encendida a propósito: así el `status 1` y la ausencia de la cuenta 2 vienen del veto por entidad, no de la compuerta. Hoy el mock `copilot-worker` responde igual a cualquier cuenta. En los tests nuevos se reemplaza por uno propio, creado dentro del test. Ese mock:

- anota `$COPILOT_CUENTA` en `$HOME/mockout/copilot-cuentas`;
- con `COPILOT_CUENTA=buguenocesar92` escribe en stderr `cuota mensual agotada (HTTP 402)` y sale 4;
- con `cbuguenom3lla` imprime `$OK_TXT` y sale 0.

Construcción del mock (la siguen cpc1 y todos los que instalan su mock, incluidos cpc20 y cpc24): antes de crearlo, el test escribe `printf '%s\n' "$OK_TXT" > "$HOME/mockout/ok.txt"`, y el mock imprime con `cat "$HOME/mockout/ok.txt"`. El mock se crea con `cat > "$MOCKDIR/copilot-worker" <<EOF` sin comillas, escapando con `\$` todo lo que se evalúa al correr (`\$HOME`, `\$COPILOT_CUENTA`). Además de anotar la cuenta, incrementa `$HOME/mockout/copilot-worker.n` y agrega `copilot-worker` a `$HOME/mockout/orden`, con las mismas dos líneas que usa `crear_mock` (`criticos.bats:23-24`), para que `llamadas` y `orden` lo cuenten. Los mocks de cpc6, cpc11 y cpc14-cpc17 siguen la misma construcción.

Cada `@test` empieza con su ID:

- **cpc1: agotada la 1, la 2 sigue disponible (crítico).** `export ARQ_CRITICOS=copilot`, `COPILOT_CUENTA=buguenocesar92`; `run bash "$ARQ" criticar demo`. Aserciones:
  - `[ "$status" -eq 0 ]`;
  - `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92 cbuguenom3lla" ]`;
  - `grep -qx 'mes:[0-9]\{4\}-[0-9]\{2\}' "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`;
  - `[ ! -e "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-cbuguenom3lla-gpt-6.1-sol" ]`;
  - `[ "$(grep -c '^# .*cuenta=' "$(estado)/copilot-envios.log")" -eq 2 ]` (encabezado `# <fecha> cuenta=… modelo=…`, `proveedores.sh:762`; uno por cuenta);
  - `[ "$(cat "$(estado)/critico-plan.txt")" = "copilot gpt-6.1-sol" ]` (formato `<critico> <modelo>`, `criticos.sh:747`).

  `ARQ_GLOBAL` es `$XDG_STATE_HOME/minimax-arquitecto` (`comun.sh:33`).
- **cpc2: el agotamiento mensual persiste y la cuenta 1 no se vuelve a llamar.** La preparación y el primer `run` de cpc1. Antes de la segunda llamada: `: > "$HOME/mockout/copilot-cuentas"`; luego `ARQ_ENFRIAMIENTO_MIN=0 run bash "$ARQ" criticar demo`. Aserciones: `[ "$status" -eq 0 ]` y `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "cbuguenom3lla" ]`.
- **cpc3: un mes distinto ya no cuenta.** Con `mkdir -p "$XDG_STATE_HOME/minimax-arquitecto/cuota"` antes, se escribe `mes:2000-01` en la clave de cuota de `buguenocesar92`; `run bash -c 'source "$1/comun.sh"; en_enfriamiento copilot-buguenocesar92-gpt-6.1-sol' _ "$BATS_TEST_DIRNAME/../scripts"`; `[ "$status" -eq 1 ]`. Con `mes:` y el mes UTC actual: `[ "$status" -eq 0 ]`.
- **cpc4: la cadena de revisión (`consultar`) también recorre las cuentas.** Con el mismo mock de cpc1, dentro del repo del test, con `ARQUITECTO_CADENA=copilot` y `COPILOT_CUENTA=buguenocesar92`: `run bash -c 'set -eo pipefail; SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; iniciar demo; consultar revisar "sis" "p"' _ "$BATS_TEST_DIRNAME/../scripts"`. `SCRIPT_DIR` se fija porque `proveedores.sh:26` lo lee y lo define `claude-arquitecto.sh`, no `comun.sh`; sin `-u`, porque los scripts no se cargan con `set -u`. Aserciones: `[ "$status" -eq 0 ]`, `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92 cbuguenom3lla" ]`, `grep -q 'revisar copilot-cbuguenom3lla-gpt-6.1-sol ok' "$(estado)/consultas.log"`, y además (rama rc 4 de `consultar`; el texto del mock no calza con `_ARQ_PATRON_CUOTA_DEFECTO`, así que sin esa rama caería en «error»): `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`, `grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol cuota-mes' "$(estado)/consultas.log"` y `! grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol error' "$(estado)/consultas.log"`.
- Cláusula común para cpc4, cpc8 y cpc14-cpc18: si `comun.sh` y `proveedores.sh` necesitan otras variables para cargarse fuera de `claude-arquitecto.sh` (por ejemplo `REGLA_SECRETOS`), se exportan las mínimas, conservando la intención y **sin** definir funciones falsas de `proveedores.sh`.
- **cpc8: una cuenta inválida para `copilot_lectura` sale 5 y no marca cuota.** Instala el mismo mock de cpc1 (el que anota en `$HOME/mockout/copilot-cuentas`). Con `COPILOT_CUENTA=buguenocesar92`: `run bash -c 'set -eo pipefail; SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; iniciar demo; copilot_lectura s p otra' _ "$BATS_TEST_DIRNAME/../scripts"`. Aserciones: `[ "$status" -eq 5 ]`, `[[ "$output" == *"cuenta fuera de la entidad"* ]]`, `[ ! -s "$HOME/mockout/copilot-cuentas" ]` y `[ "$(llamadas copilot-worker)" -eq 0 ]` (el worker no se llamó) y que no exista `copilot-envios.log` en ningún estado (`[ -z "$(find "$XDG_STATE_HOME" -name copilot-envios.log 2>/dev/null)" ]`).
- **cpc9: `estado` muestra la cuota mensual.** `mkdir -p "$XDG_STATE_HOME/minimax-arquitecto/cuota"`; se escribe `mes:` con el mes UTC actual en `cuota/copilot-buguenocesar92-gpt-6.1-sol`; `run bash "$ARQ" estado`; `[[ "$output" == *"copilot-buguenocesar92-gpt-6.1-sol: sin cuota mensual"* ]]` y `[[ "$output" == *"para reactivar: rm "*"/cuota/copilot-buguenocesar92-gpt-6.1-sol"* ]]`. Segundo caso: con `mes:2000-01`, `[[ "$output" != *"sin cuota mensual"* ]]`.
- **cpc6: un fallo de entidad no deja enfriamiento.** El mock `copilot-worker` sale 5 con `negado: sin entidad` para cualquier cuenta. `export ARQ_CRITICOS=copilot,opus COPILOT_CUENTA=buguenocesar92`, con `responder claude default "$OK_TXT"`; `run bash "$ARQ" criticar demo`. Aserciones:
  - `[ "$status" -eq 0 ]`, porque responde opus;
  - `[ -z "$(find "$XDG_STATE_HOME/minimax-arquitecto/cuota" -name 'copilot-*' 2>/dev/null)" ]`;
  - `grep -q 'criticar copilot sin-entidad' "$(estado)/consultas.log"`.
- **cpc7: un worktree fuera de `~/Dev` se clasifica por su repo principal.** El `setup` exporta `COPILOT_CUENTA=buguenocesar92` (`criticos.bats:106`): el test hace literal `unset COPILOT_CUENTA` antes del `run`. En los tests `HOME` es temporal. Se prepara con `git init -q "$HOME/Dev/personal/pr"`, luego `git -C "$HOME/Dev/personal/pr" -c user.name=t -c user.email=t@t commit -q --allow-empty -m x` y luego `git -C "$HOME/Dev/personal/pr" worktree add -q "$BATS_TEST_TMPDIR/wt"`. Luego `run bash -c 'SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; REPO="$2"; _copilot_cuentas' _ "$BATS_TEST_DIRNAME/../scripts" "$BATS_TEST_TMPDIR/wt"`. Aserciones: `[ "$status" -eq 0 ]` y `[ "$output" = $'buguenocesar92\ncbuguenom3lla' ]`. Control negativo en el mismo test: un repo en `$BATS_TEST_TMPDIR/otro` (con commit) y un worktree suyo en `$BATS_TEST_TMPDIR/wt2`; el mismo `run` sobre `wt2` da `[ "$status" -eq 1 ]`. Si los scripts necesitan otras variables para cargarse, se exportan las mínimas, conservando la intención.
- **cpc19: sin `COPILOT_CUENTA2_HABILITADA`, la cuenta 2 no aparece.** Repite literalmente la preparación de cpc7 (`git init`, commit vacío, `worktree add` en `$BATS_TEST_TMPDIR/wt`), corre `_copilot_cuentas` con `REPO=$BATS_TEST_TMPDIR/wt`, y `unset COPILOT_CUENTA COPILOT_CUENTA2_HABILITADA`: `_copilot_cuentas` da `[ "$output" = "buguenocesar92" ]`. Con `COPILOT_CUENTA2_HABILITADA=1`: `[ "$output" = $'buguenocesar92\ncbuguenom3lla' ]`. Con `COPILOT_CUENTA=cbuguenom3lla` y sin la variable: `[ "$status" -eq 1 ]`.
- **cpc12: en un repo municipal, `_copilot_cuentas` nunca lista la cuenta 2.** `nuevo_repo "$HOME/Dev/muni/m"`, con `unset COPILOT_CUENTA` literal antes del `run`, y el mismo `run bash -c '…; _copilot_cuentas'` de cpc7 con `REPO` en ese repo (agregando `SCRIPT_DIR="$1"`). `[ "$status" -eq 0 ]` y `[ "$output" = "muni-graneros" ]`. Se repite con `COPILOT_CUENTA=muni-graneros`, con la misma aserción.
- **cpc13: una cuenta personal en un repo municipal no pasa por `_copilot_cuentas`.** En `nuevo_repo "$HOME/Dev/muni/m"`, el `run` de cpc12 con `COPILOT_CUENTA=cbuguenom3lla` da `[ "$status" -eq 1 ]`; con `COPILOT_CUENTA=buguenocesar92`, también `[ "$status" -eq 1 ]`.
- **cpc11: un timeout no se repite con la cuenta 2.** Mock propio: anota `$COPILOT_CUENTA` como los demás, escribe en stderr `copilot: no respondió en 1s` y sale 3 para cualquier cuenta. `export ARQ_CRITICOS=copilot COPILOT_CUENTA=buguenocesar92`; `run bash "$ARQ" criticar demo`. Aserciones: `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92" ]` y `grep -q 'criticar copilot timeout' "$(estado)/consultas.log"`. Además existen las dos claves de cuota (`copilot-buguenocesar92-gpt-6.1-sol` y `copilot-cbuguenom3lla-gpt-6.1-sol`), y una segunda llamada inmediata (tras `: > "$HOME/mockout/copilot-cuentas"`) deja `copilot-cuentas` vacío.
- **cpc14: en `consultar`, un timeout corta el bucle.** El mock sale 3 con `copilot: no respondió en 1s` en stderr para cualquier cuenta. `ARQUITECTO_CADENA=copilot`, `COPILOT_CUENTA=buguenocesar92`, el mismo `run bash -c '…consultar revisar "sis" "p"'` de cpc4. Aserciones: `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92" ]`, `grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol timeout' "$(estado)/consultas.log"`, existen las dos claves de cuota, y `[ "$status" -eq 6 ]` (nadie con cuota, `proveedores.sh:771` y `:1024`).
- **cpc15: en `consultar`, rc 5 no deja marca.** El mock sale 5 para cualquier cuenta; mismo `run` de cpc4. Aserciones: `[ "$(grep -c 'revisar copilot-.*sin-entidad' "$(estado)/consultas.log")" -eq 2 ]` y `[ -z "$(find "$XDG_STATE_HOME/minimax-arquitecto/cuota" -name 'copilot-*' 2>/dev/null)" ]`.
- **cpc16: en `consultar`, sin entidad y sin cuenta no se llama al worker.** `unset COPILOT_CUENTA` literal, en `$T/repo` (sin entidad); mismo `run` de cpc4. Aserciones: `grep -q 'revisar copilot sin-entidad' "$(estado)/consultas.log"`, `[ ! -s "$HOME/mockout/copilot-cuentas" ]` y sin marca de cuota (mismo `find` de cpc15).
- **cpc17: en `consultar`, el éxito de la cuenta 1 corta el bucle.** El mock imprime el texto de `ok.txt` y sale 0 para `buguenocesar92`; mismo `run` de cpc4. Aserciones: `[ "$status" -eq 0 ]` y `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92" ]`.
- **cpc18: el worker recibe stdin cerrado y no hay `while read` sobre las cuentas.** Mock que agrega `readlink /proc/self/fd/0 >> "$HOME/mockout/stdin"` (con `>>`) y responde como el de cpc1, con `COPILOT_CUENTA2_HABILITADA=1`; `run bash "$ARQ" criticar demo`. Aserciones: `[ "$(wc -l < "$HOME/mockout/stdin")" -eq 2 ]` y `[ "$(grep -cvx /dev/null "$HOME/mockout/stdin")" -eq 0 ]`. Después, `run grep -nE '(done < <\(_copilot_cuentas|_copilot_cuentas[^|]*\|[[:space:]]*while)' "$BATS_TEST_DIRNAME/../scripts/proveedores.sh" "$BATS_TEST_DIRNAME/../scripts/criticos.sh"` y `[ "$status" -eq 1 ]`.
- **cpc20: un timeout no pisa la marca mensual de otra cuenta.** Mock: rc 4 (402) para `buguenocesar92`; para `cbuguenom3lla`, stderr `copilot: no respondió en 1s` y rc 3. `run bash "$ARQ" criticar demo`. Aserción: `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`, y la clave de `cbuguenom3lla` existe y es un epoch (`grep -qxE '[0-9]+'`).
- **cpc21: municipal gana sobre personal.** `nuevo_repo "$HOME/Dev/muni/m"` y `git -C "$HOME/Dev/muni/m" worktree add -q "$HOME/Dev/personal/wt"`; `unset COPILOT_CUENTA`; el `run … _copilot_cuentas` de cpc7 sobre `$HOME/Dev/personal/wt`. Aserciones: `[ "$status" -eq 0 ]` y `[ "$output" = "muni-graneros" ]`.
- **cpc5: un repo municipal nunca prueba una cuenta personal (crítico).** `nuevo_repo "$HOME/Dev/muni/m"`, `export ARQ_CRITICOS=copilot`, `export COPILOT_CUENTA2_HABILITADA=1`, y tres corridas de `run bash "$ARQ" criticar demo`: con `unset COPILOT_CUENTA`, con `COPILOT_CUENTA=cbuguenom3lla` y con `COPILOT_CUENTA=buguenocesar92`. Las tres caen en el veto del paso 1 (`criticos.sh:319-322`), con la compuerta encendida (así el 6 viene del veto por entidad y no de la compuerta). En cada una: `[ "$status" -eq 6 ]` y `[ "$(llamadas copilot-worker)" -eq 0 ]`; al final, `[ "$(grep -c 'criticar copilot sin-entidad' "$(estado)/consultas.log")" -eq 3 ]`.

- **cpc22: contrato real worker↔arnés (402).** `COPILOT_WORKER_BIN="$BATS_TEST_DIRNAME/../../../bin/copilot-worker"`, `COPILOT_DEV_RAIZ="$HOME/Dev"`, repo en `$HOME/Dev/personal/r` (con `nuevo_repo`), `export COPILOT_CUENTA2_HABILITADA=1 ARQ_CRITICOS=copilot`, y un `gh` simulado en `$MOCKDIR/gh` (ya primero en `PATH`, `criticos.bats:103`): para `auth token --user <u>` imprime `tok-<u>`; para `copilot …`, si `${GH_TOKEN:-}` es `tok-buguenocesar92` se comporta como el modo `402` de `copilot-worker-cuentas.bats` (stderr `Error: Request failed with status 402: You have exceeded your monthly quota`, sale 1); si es `tok-cbuguenom3lla`, imprime en stdout la línea literal `{"type":"assistant.message","data":{"phase":"final_answer","content":"Revisado.\n\nCRITICA: SIN_OBJECIONES"}}` y sale 0 (el `OK` del modo `ok` no es un veredicto válido para `_critico_resultado`, `deepseek.sh:124`, `criticos.sh:217`); con otro valor sale 1. El test hace `export COPILOT_DEV_RAIZ="$HOME/Dev" COPILOT_WORKER_BIN="$BATS_TEST_DIRNAME/../../../bin/copilot-worker"` **después** del `setup` (que exporta su propio `COPILOT_WORKER_BIN`, `criticos.bats:106`). `run bash "$ARQ" criticar demo`. Aserciones: `[ "$status" -eq 0 ]`, `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`, `grep -q 'criticar copilot cuota-mes' "$(estado)/consultas.log"` y `grep -q 'criticar copilot ok' "$(estado)/consultas.log"`.
- **cpc23: contrato real worker↔arnés (timeout).** Misma preparación de cpc22, pero el `gh copilot` simulado hace `sleep 5` para todo `GH_TOKEN`, con `export COPILOT_TIMEOUT=1`. `run bash "$ARQ" criticar demo`. Aserción: `grep -q 'criticar copilot timeout' "$(estado)/consultas.log"`.

- **cpc24: un timeout no degrada la marca mensual de una cuenta aún no probada.** `export COPILOT_CUENTA2_HABILITADA=1`; `mkdir -p "$XDG_STATE_HOME/minimax-arquitecto/cuota"`; `printf 'mes:%s\n' "$(date -u +%Y-%m)" > "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-cbuguenom3lla-gpt-6.1-sol"`; mock que con `buguenocesar92` escribe en stderr `copilot: no respondió en 1s` y sale 3. `run bash "$ARQ" criticar demo`; `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-cbuguenom3lla-gpt-6.1-sol"`, `grep -q 'criticar copilot timeout' "$(estado)/consultas.log"` y `grep -qE '^[0-9]+$' "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"` (la parte 1 sí corrió el timeout). Segunda parte (`consultar`), con la preparación literal: `rm -f "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-buguenocesar92-gpt-6.1-sol"`; `: > "$HOME/mockout/copilot-cuentas"`; `export ARQUITECTO_CADENA=copilot COPILOT_CUENTA=buguenocesar92` (el mismo mock de timeout sigue en `PATH`); `run bash -c 'set -eo pipefail; SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; iniciar demo; consultar revisar "sis" "p"' _ "$BATS_TEST_DIRNAME/../scripts"`. Aserciones: `[ "$(paste -sd' ' "$HOME/mockout/copilot-cuentas")" = "buguenocesar92" ]`, `grep -q 'revisar copilot-buguenocesar92-gpt-6.1-sol timeout' "$(estado)/consultas.log"` y `grep -qx "mes:$(date -u +%Y-%m)" "$XDG_STATE_HOME/minimax-arquitecto/cuota/copilot-cbuguenom3lla-gpt-6.1-sol"`.

**Tests existentes:** las claves pasan de `copilot-<modelo>` a `copilot-<cuenta>-<modelo>`. Cualquier aserción que nombre `copilot-<modelo>` como clave de cuota o de `consultas.log` se adapta a la clave con cuenta, sin cambiar su intención. Las aserciones de `orden` existentes de `criticos.bats` **no cambian**: el `setup` no exporta `COPILOT_CUENTA2_HABILITADA`, así que la lista tiene una sola cuenta y el worker simulado se sigue llamando una vez. Si alguna aserción existente de `orden` o de cantidad de llamadas falla, el constructor no la ajusta: la reporta en `bloqueo.md` y se detiene.

Ninguna aserción de `"$status" -eq 3` sobre `copilot_lectura` existe en `respaldo.bats`, `copilot-contexto.bats` ni `hooks.bats` (revisado con grep el 6-dic), así que el cambio de 3 a 5 de `proveedores.sh:756` no toca otros tests. El arquitecto corrió el 6-dic `grep -ln copilot tests/*.bats`: mencionan copilot solo `calidad.bats`, `claude-arquitecto-patron.bats`, `copilot-contexto.bats`, `criticos.bats`, `patron-codex.bats` y `respaldo.bats`; `claude-arquitecto.bats` y `comun.bats` no lo mencionan.

**Único cambio de intención permitido en tests existentes:** un test existente que espere `cuota` o una marca `copilot-*` en un repo fuera de `~/Dev/{personal,muni}` (y no worktree de uno de ellos) sin `COPILOT_CUENTA` pasa a esperar `copilot sin-entidad` en `consultas.log` y ninguna marca de cuota. Cualquier otro cambio de intención va a `bloqueo.md`.

**Verificación** (la registra el coordinador):

- Rojo, con los tests escritos y antes de tocar `comun.sh`, `proveedores.sh` y `criticos.sh`: `bash $S/verificar.sh copilot-cuota-por-cuenta 2 --rojo 'bats --filter "^cpc1:" skills/minimax-con-arquitecto-claude/tests/criticos.bats'` y `bash $S/verificar.sh copilot-cuota-por-cuenta 2 --rojo 'bats --filter "^cpc4:" skills/minimax-con-arquitecto-claude/tests/criticos.bats'`.
- `bash $S/verificar.sh copilot-cuota-por-cuenta 2 'bats skills/minimax-con-arquitecto-claude/tests/'` (la suite completa del skill, que incluye `claude-arquitecto.bats` y `comun.bats`)
- `bash $S/verificar.sh copilot-cuota-por-cuenta 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/comun.sh skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/hooks/arquitecto-sesion.sh'`

## Verificación final

- `bash $S/verificar.sh copilot-cuota-por-cuenta final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP ~/bin/carga-segura copilot-cuentas-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh copilot-cuota-por-cuenta final 'bash bin/tests/test-copilot-worker-entidad.sh && bash bin/tests/test-copilot-worker-timeout.sh'`
- `bash $S/verificar.sh copilot-cuota-por-cuenta final 'red-team-fuzzer .'`
- `bash $S/verificar.sh copilot-cuota-por-cuenta final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones fuera del constructor. El constructor no corre `verificar.sh` ni `carga-segura`; solo corre los `bats`, `shellcheck` y los dos `bin/tests/test-copilot-worker-*.sh` de cada tarea hasta verde.

## Despliegue (lo hace Brain al instalar; no es tarea del constructor)

- Instalar juntos `bin/copilot-worker` (en `/usr/local/bin`) y el arnés.
- Después, y solo después, dejar `COPILOT_CUENTA2_HABILITADA=1` exportada por defecto para las sesiones de Hefesto y personal (bloque `env` de la configuración de Claude Code que instala config-claude). En muni no hace falta apagarla: el veto por entidad del arnés (paso 1 de `_copilot_cuentas`) y del worker la excluye siempre.
- Con un 402 en cuenta 1 y la variable encendida, la crítica y la revisión pasan solas a la cuenta 2.

## Fuera de alcance

- La copia `~/Dev/scripts/copilot-worker` y sus tests.
- La instalación en `/usr/local/bin` (la hace Brain). Hasta instalar el `bin/copilot-worker` nuevo, el arnés nuevo llama al worker viejo: el 402 sigue saliendo 3 (30 min de enfriamiento, no marca mensual), la negación por entidad sale 3, y `COPILOT_CUENTA2_HABILITADA=1` no tiene efecto. No activarla antes de instalar el worker; instalar worker y arnés juntos.
- La cuenta 2 en repos municipales y el router de cuentas: van en el slug del router.
- Cualquier otro script o suite fuera de los nombrados. En `tests/aislar.bash` solo cambia la lista del `unset`; en `tests/calidad.bats`, solo la línea 21. En `claude-arquitecto.sh` solo cambia `_accion_estado`; en el hook, solo la rama de cuota y su regex.
- Copilot para config-claude mismo: su repo principal vive en `~/.config-claude`, fuera de `~/Dev/personal`. Sin `COPILOT_CUENTA`, `_copilot_cuentas` sale 1 (`sin-entidad`); con `COPILOT_CUENTA`, devuelve la lista según la cuenta y el worker niega cada una con 5 (`sin-entidad`, sin enfriamiento). Este slug no habilita Copilot ahí.

## Crítica de otra casa y sellado sin crítica del arnés

Regla temporal de César (6-dic, vía Brain, «Sí, aplica a todos»): con Copilot 1 y 2 sin cuota mensual, se sella sin la cadena del arnés adjuntando la crítica de otra casa sobre la versión vigente. `critica-otra-casa.md`: agy directo (Google, `gemini-4-neon-high`), 2026-12-07 01:07, plan sha256 `2ecaa9b463dcacb3`, HEAD f74ca1e, veredicto **CRITICA: OK**. Después de esa crítica solo se aplicaron sus tres notas de forma (JSONL en `eco`, cpc20/cpc24 en la construcción del mock, `export COPILOT_TIMEOUT=1` en cpc23). Rondas anteriores en `critica-otra-casa-v*.md`.

PLAN_LISTO
