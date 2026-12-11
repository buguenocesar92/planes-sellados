# Plan sonda-ritmo-r2: la vigilancia ve las líneas de error sin prefijo y el respaldo Claude corre con entorno en lista blanca

Worktree: `/home/cesar/ai-worktrees/config-claude-sonda-ritmo`, rama `feature/sonda-ritmo`, HEAD `f4573a3`.
Continúa el slug `sonda-ritmo` (plan y criterios vigentes por referencia en `.superpowers/minimax/sonda-ritmo/plan.md`).
Este slug corrige SOLO los dos ítems de `sonda-ritmo/revision-6.md`.

## Datos de cliente: no

## Diagnóstico

Medido el 10-dic (`sed -n` sobre la rama):

- **Ítem 1 de revision-6:** «`minimax-construye.sh:150-171`: la vigilancia solo corta si la línea empieza con
  `API Error`/`Error` o contiene HTTP 429/402. Ignora una línea aislada con `(2056)`, `usage limit reached`, `(1008)` o
  `insufficient balance` […] añadir tests con líneas sin prefijo.»
  - `skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh`, función `lanzar_minimax` (`:148-191`): la línea
    `local re_api='^[[:space:]]*(api[ _-]?error|error)[: ]|(^|[^0-9])(429|402)([^0-9]|$)'` (`:150`), la línea
    `[[ "$bajo" =~ $re_api ]] || continue` (`:167`) y el `case "$bajo" in` que clasifica (`:168-172`). El comentario
    que la explica está en `:140-147`.
  - El filtro existe a propósito (commit 5c4bed5): el texto del modelo que cita «(2056)» no debe cortar
    (test `vigilancia: el resumen del modelo que menciona (2056) y (1008) no corta ni enfría`,
    `tests/minimax-cuentas.bats:575-591`).
  - **Decisión del arquitecto:** se amplía la detección a las formas *estructurales* de un error de la API sin prefijo
    —una línea que **empieza** por el mensaje de error, una línea JSON con `status_code` 2056/1008, o una línea que es
    solo `(2056)`/`(1008)`—; la prosa que **menciona** esos textos a mitad de línea sigue sin cortar. Así se cumple la
    revisión sin romper el criterio de 5c4bed5.
- **Ítem 2 de revision-6:** «`minimax-construye.sh:124-132`: el respaldo Claude hereda variables como
  `ANTHROPIC_CUSTOM_HEADERS`, `CLAUDE_CODE_MODEL` y posibles variables sensibles `MINIMAX_*` […] ejecutar el respaldo con
  un entorno explícitamente permitido […] y añadir un test que verifique que no llegan al proceso.»
  - Hoy `respaldo_claude` (`:108-138`) lanza con `env -u ANTHROPIC_BASE_URL … ARQUITECTO_ESTRICTO=0` (`:125-128`,
    lista negra de 8 variables): todo lo demás pasa. El comentario `# Sin variables de MiniMax/Anthropic heredadas…`
    está en `:124`; la línea `anotar "respaldo Claude $modelo por $causa …"` (`:123`) se conserva tal cual (la
    verifican los tests).
  - **Decisión:** `env -i` con lista blanca fija (la primera vía que ofrece la revisión).
  - `universal-pattern-detector --help` (10-dic) muestra `--todo  analizar el repo completo, no solo el diff`.
  - El mock `claude` de `tests/minimax-cuentas.bats:63-68` escribe en `"$T/claude.args"` y usa `$T` del entorno: con
    `env -i` esa variable ya no le llega. El mock pasa a derivar `T` de su propia ruta (`$MOCKDIR` = `$T/bin`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa (una expresión regular y una lista
  blanca de entorno) en un script; no hay variación de comportamiento que encapsular.

## Reglas para el constructor

- Solo este worktree; solo cambian `skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh` y
  `skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats`.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `env -C /home/cesar/ai-worktrees/config-claude-sonda-ritmo bash $S/verificar.sh sonda-ritmo-r2 <N|final> [--rojo] '<comando exacto>'`.
- TDD por tarea: tests primero, rojo registrado con `--rojo`, después el código, verde, commit con
  `git commit --only -m '<mensaje literal>' -- <rutas>` (sin atribución a IA, sin `--no-verify`).
- Prohibido: `claude-arquitecto.sh revisar|confirmar|sellar|criticar`; `gh`; push; `git reset`/`checkout`/`stash`;
  editar `verificacion.txt` a mano o con `tee`/`>>`; Docker; subir `CARGA_MAX_*`; `pkill -f`; `.env`; keys reales; red
  real; tocar `~/.config-claude` (instalación viva); variables `*_OMITIR`; modificar tests existentes salvo lo que este
  plan pide.
- Ningún test imprime valores del entorno (solo nombres): la salida de un test en rojo queda en `verificacion.txt`
  y viaja al revisor.
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin`, NO lo toques: escribe `bloqueo.md` con la línea
  y PARA. Si un test es contradictorio o un rojo no falla por la razón esperada, parar y reportar en `bloqueo.md`.

## Tarea 1: la vigilancia corta ante líneas de error de la API sin prefijo

**Pasos:**
1. En `tests/minimax-cuentas.bats`, después del test de la línea 539 (`vigilancia: insufficient balance (1008) …`),
   agregar estos once tests (usan `stub_cuelga`,
   `key` y `marca` ya definidos, más un helper nuevo `stub_cuelga_corto`, igual a `stub_cuelga` pero con
   `exec sleep 30`, para que el rojo no espere 300 s ni deje procesos largos):

   ```bash
   # stub_cuelga_corto <línea>: como stub_cuelga, pero duerme 30 s (los tests sin prefijo usan timeout 20).
   stub_cuelga_corto() {
     printf '%s\n' "$1" > "$T/linea"
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   echo $$ > "$T/stub.pid"
   echo x >> "$T/usadas"
   cat "$T/linea"
   exec sleep 30 3>&-
   EOF
     chmod +x "$MOCKDIR/claude-switch"
   }

   @test "vigilancia: una línea sin prefijo 'Token Plan usage limit reached (2056)' corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto 'Token Plan usage limit reached (2056)'
     inicio=$SECONDS
     run timeout 20 bash "$SCRIPT" demo
     (( SECONDS - inicio < 20 ))
     [ "$status" -eq 8 ]
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
   }

   @test "vigilancia: una línea que es solo '(2056)' corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto '  (2056)  '
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 8 ]
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
   }

   @test "vigilancia: una línea sin prefijo 'Token Plan limit reached (2056)' (forma de la API) corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto 'Token Plan limit reached (2056)'
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 8 ]
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
   }

   @test "vigilancia: una línea JSON con status_code 1008 sin prefijo corta y rota de cuenta" {
     key "$MINIMAX_KEY_FILE" KEY-A; key "$MINIMAX_CUENTAS_DIR/dos.key" KEY-B
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   key="$(cat "$MINIMAX_KEY_FILE")"; echo "$key" >> "$T/usadas"
   if [[ "$key" == KEY-A ]]; then echo $$ > "$T/stub.pid"; echo '{"type":"error","base_resp":{"status_code": 1008,"status_msg":"saldo"}}'; exec sleep 30 3>&-; fi
   echo construido
   EOF
     chmod +x "$MOCKDIR/claude-switch"
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     [ "$(paste -sd, "$T/usadas")" = KEY-A,KEY-B ]
     [ -n "$(marca principal)" ]
     grep -q 'sin_saldo (1008) detectado en la salida' "$WORK/construccion-1.log"
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
   }

   @test "vigilancia: JSON con status_code 1008 y un 2056 en el mensaje se clasifica sin_saldo por el código" {
     key "$MINIMAX_KEY_FILE" KEY-A; key "$MINIMAX_CUENTAS_DIR/dos.key" KEY-B
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   key="$(cat "$MINIMAX_KEY_FILE")"; echo "$key" >> "$T/usadas"
   if [[ "$key" == KEY-A ]]; then echo $$ > "$T/stub.pid"; echo '{"base_resp":{"status_code": 1008,"status_msg":"Token Plan usage limit reached (2056)"}}'; exec sleep 30 3>&-; fi
   echo construido
   EOF
     chmod +x "$MOCKDIR/claude-switch"
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     [ "$(paste -sd, "$T/usadas")" = KEY-A,KEY-B ]
     grep -q 'sin_saldo (1008) detectado en la salida' "$WORK/construccion-1.log"
     if grep -q 'limite_plan (2056) detectado' "$WORK/construccion-1.log"; then echo "mal clasificado"; return 1; fi
   }

   @test "vigilancia: una línea sin prefijo 'insufficient balance' corta y rota de cuenta" {
     key "$MINIMAX_KEY_FILE" KEY-A; key "$MINIMAX_CUENTAS_DIR/dos.key" KEY-B
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   key="$(cat "$MINIMAX_KEY_FILE")"; echo "$key" >> "$T/usadas"
   if [[ "$key" == KEY-A ]]; then echo $$ > "$T/stub.pid"; echo 'Insufficient balance'; exec sleep 30 3>&-; fi
   echo construido
   EOF
     chmod +x "$MOCKDIR/claude-switch"
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     [ "$(paste -sd, "$T/usadas")" = KEY-A,KEY-B ]
     [ -n "$(marca principal)" ]
     grep -q 'sin_saldo (1008) detectado en la salida' "$WORK/construccion-1.log"
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
   }

   @test "vigilancia: una línea JSON de error con (2056) en el mensaje y sin status_code corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto '{"type":"error","error":{"type":"rate_limit_error","message":"Token Plan limit reached (2056)"}}'
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 8 ]
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
   }

   @test "vigilancia: una línea JSON con status_code 2056 sin (2056) en el mensaje corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto '{"base_resp":{"status_code": 2056,"status_msg":"limit"}}'
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 8 ]
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
   }

   @test "vigilancia: una línea que es solo '(1008)' corta y rota de cuenta" {
     key "$MINIMAX_KEY_FILE" KEY-A; key "$MINIMAX_CUENTAS_DIR/dos.key" KEY-B
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   key="$(cat "$MINIMAX_KEY_FILE")"; echo "$key" >> "$T/usadas"
   if [[ "$key" == KEY-A ]]; then echo $$ > "$T/stub.pid"; echo '(1008)'; exec sleep 30 3>&-; fi
   echo construido
   EOF
     chmod +x "$MOCKDIR/claude-switch"
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     [ "$(paste -sd, "$T/usadas")" = KEY-A,KEY-B ]
     [ -n "$(marca principal)" ]
     grep -q 'sin_saldo (1008) detectado en la salida' "$WORK/construccion-1.log"
   }

   @test "vigilancia: una línea sin prefijo 'Usage limit reached' sin código corta con 8" {
     key "$MINIMAX_KEY_FILE" KEY-A
     stub_cuelga_corto 'Usage limit reached'
     run timeout 20 bash "$SCRIPT" demo
     [ "$status" -eq 8 ]
     grep -q 'limite_plan (2056) detectado en la salida' "$WORK/construccion-1.log"
     if kill -0 "$(cat "$T/stub.pid")" 2>/dev/null; then echo "stub vivo"; return 1; fi
   }

   @test "vigilancia: prosa que empieza por 'Insufficient balance' o 'Usage limit reached' no corta" {
     key "$MINIMAX_KEY_FILE" KEY-A
     export MINIMAX_RESPALDO_CLAUDE=1
     cat > "$MOCKDIR/claude-switch" <<'EOF'
   #!/usr/bin/env bash
   echo 'Insufficient balance ahora rota de cuenta'
   echo 'Usage limit reached (2056) ya corta'
   exit 0
   EOF
     chmod +x "$MOCKDIR/claude-switch"
     run timeout 60 bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     grep -q 'minimax-construye: fin rc=0 motivo=construccion terminada cuenta=principal' "$WORK/construccion-1.log"
     [ -z "$(marca_plan principal)" ]
     [ -z "$(marca principal)" ]
     [ ! -e "$T/claude.args" ]
   }
   ```
   (El JSON del test `sin status_code` es la forma real de la API: fixture `PLANRL`, `tests/minimax-cuentas.bats:47`.
   El de `prosa que empieza por …` es regresión: pasa hoy y debe seguir pasando con las alternativas ancladas al final
   de línea. Todos los demás son de corte y fallan hoy.)
   (Dentro de los heredocs `<<'EOF'` el `EOF` de cierre y el cuerpo del stub van en la columna 0 del archivo `.bats`,
   como en los tests existentes; la sangría de arriba es solo de este plan. Ubicación única: `stub_cuelga_corto` se
   define inmediatamente después de la función `stub_cuelga` (que termina en `tests/minimax-cuentas.bats:513`); los
   tests van después del test que termina en `:553`. Edita el `.bats` con la herramienta de edición, no con heredoc
   por Bash.)
2. Registrar el rojo. Fallan hoy los diez nuevos de corte (el undécimo, de prosa, es regresión y pasa hoy). Razón esperada del rojo: **no hay corte** (el tiempo llega a 20 s o el
   estado es 124, según qué aserción se evalúe primero); el `sleep 30` huérfano muere solo y `3>&-` evita que bats lo
   espere. Hasta ~3 min en total.
3. En `scripts/minimax-construye.sh`, función `lanzar_minimax` (`:148-191`):
   - Junto a `re_api` (`:150`), declarar:
     `local re_aislada='^[[:space:]]*((token plan )?(usage )?limit (reached|exceeded)([[:space:]]*\((2056|1008)\))?[.]?[[:space:]]*$|insufficient balance([[:space:]]*\(1008\))?[.]?[[:space:]]*$|\{.*"status_code"[[:space:]]*:[[:space:]]*(2056|1008)([^0-9]|$)|\{.*"type"[[:space:]]*:[[:space:]]*"error".*\((2056|1008)\)|\((2056|1008)\)[[:space:]]*$)'`
     Las dos primeras alternativas van ancladas al final (`$`): una línea que *es* el mensaje de error corta; la prosa
     que solo *empieza* por esas palabras («Insufficient balance ahora rota de cuenta») no. La cuarta cubre la forma
     JSON real sin `status_code` (`{"type":"error",…"message":"… (2056)"}`); el `case` existente la clasifica por
     `*"(2056)"*` → `limite_plan` o `*"(1008)"*` → `sin_saldo`.
   - Reemplazar la línea `[[ "$bajo" =~ $re_api ]] || continue` (`:167`; NO la `bajo="${linea,,}"` de `:166`) por
     `[[ "$bajo" =~ $re_api || "$bajo" =~ $re_aislada ]] || continue`.
   - Inmediatamente después de esa línea y antes del `case "$bajo" in` (`:168`), clasificar primero el caso JSON por
     el código, con expresión regular y no con glob:
     ```bash
     if [[ "$bajo" =~ \"status_code\"[[:space:]]*:[[:space:]]*1008([^0-9]|$) ]]; then
       corte=sin_saldo
     elif [[ "$bajo" =~ \"status_code\"[[:space:]]*:[[:space:]]*2056([^0-9]|$) ]]; then
       corte=limite_plan
     else
       case "$bajo" in   # el case existente, sin cambios en sus ramas
         …
       esac
     fi
     ```
     Es decir: el `case` existente (`:168-172`) queda tal cual dentro del `else`; su rama `*) continue ;;` sigue
     saltando a la línea siguiente sin corte.
   - Actualizar el comentario de `:140-147` en una frase: además de las líneas con forma de error con prefijo, cortan
     las que *empiezan* por el mensaje de error, las JSON con `status_code` 2056/1008 y las que son solo `(2056)`/`(1008)`;
     la prosa que los menciona a mitad de línea no corta.
4. Registrar el verde y commitear.

**Tests de aceptación:**
- Los diez nuevos de corte: rojos hoy, verdes tras el paso 3 (el de `status_code 2056` sin `(2056)` en el texto
  prueba la rama `elif` del código; sin ella cae en `*) continue` y no corta). El de prosa (`no corta`): verde hoy y después. Comprobado a mano por la crítica: `Token Plan rate limit
  reached (2062)` no casa con `re_aislada` (la palabra `rate` va antes de `limit`), así que el ritmo sigue sin cortar.
- Regresión (verdes hoy y después): `vigilancia: el resumen del modelo que menciona (2056) y (1008) no corta ni
  enfría` (`:575`), `vigilancia: un 2062 en la salida NO corta` (`:555`), `vigilancia: un corte que llega cuando el
  constructor ya terminó con 0 se ignora` (`:593`), el nuevo `prosa que empieza por …` y los demás `vigilancia:`.

**Verificación:**
- Rojo: `bash $S/verificar.sh sonda-ritmo-r2 1 --rojo 'bats -f "sin prefijo|es solo|sin código|status_code 1008|status_code 2056|sin status_code" skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'` → fallan los diez nuevos de corte (`exit` ≠ 0 registrado; `verificar.sh` sale 0).
- Verde: `bash $S/verificar.sh sonda-ritmo-r2 1 'bats -f "vigilancia" skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'` → todos `ok`, `exit=0`.

**Commit:** `git commit --only -m 'MiniMax: la vigilancia corta también ante líneas de error de la API sin prefijo' -- skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats`

## Tarea 2: el respaldo Claude corre con `env -i` y lista blanca

**Pasos:**
0. `grep -n MOCK_CLAUDE_EXIT skills/minimax-con-arquitecto-claude/tests/*.bats` debe dar una sola coincidencia
   (`minimax-cuentas.bats:67`, el propio mock; medido el 10-dic). Si aparece otra, `bloqueo.md` y PARAR.
   Además `grep -nE 'MINIMAX_RESPALDO_CLAUDE' skills/minimax-con-arquitecto-claude/tests/*.bats`: medido el 10-dic, solo
   `minimax-cuentas.bats` (y `respaldo.bats`, que prueba `claude-arquitecto.sh`, no `minimax-construye.sh`). Si aparece
   otra suite que lleve `minimax-construye.sh` hasta `respaldo_claude` con un mock `claude` que lea variables del
   entorno distintas de `HOME`/`PATH`, `bloqueo.md` y PARAR.
   Medido el 10-dic por el arquitecto: `respaldo_claude` (`:108-138`) no llama a `carga-segura`, y `carga-segura` solo
   usa `CARGA_MAX_*` del entorno para **endurecer** (`solo_endurecer`, `carga-segura:96-106`): con `env -i` corre con
   sus topes por omisión, nunca más holgados. `$DENEGAR_SENSIBLES` se expande antes de `env -i` (va como argumento).
1. En `tests/minimax-cuentas.bats`, mock `claude` del `setup` (`:63-68`): reemplazar su cuerpo por

   ```bash
   #!/usr/bin/env bash
   T="$(dirname "$(dirname "$0")")"
   printf '%s\n' "$@" >> "$T/claude.args"
   compgen -e | sort > "$T/claude.env.nombres"
   printf 'HOME=%s\nCLAUDE_CONFIG_DIR=%s\nARQUITECTO_ESTRICTO=%s\n' "$HOME" "${CLAUDE_CONFIG_DIR-}" "${ARQUITECTO_ESTRICTO-}" > "$T/claude.env"
   echo "construido por claude"
   exit 0
   ```
   (`$MOCKDIR` es `$T/bin`, así que el abuelo del script es `$T`; `MOCK_CLAUDE_EXIT` no lo usa ningún test.
   El mock guarda solo **nombres** de variables más tres valores no secretos: nunca vuelca valores del entorno, que
   en el rojo incluirían secretos reales heredados y acabarían en `verificacion.txt`.)
2. Agregar después del test `respaldo: rc 8 cae a Claude sonnet headless y sale 0` (empieza en `:411`):

   ```bash
   @test "respaldo: Claude corre con entorno en lista blanca (nada de ANTHROPIC_*, CLAUDE_CODE_*, MINIMAX_*, GH_TOKEN)" {
     key "$MINIMAX_KEY_FILE" KEY-AGOTADA
     export MINIMAX_RESPALDO_CLAUDE=1
     export ANTHROPIC_CUSTOM_HEADERS='x-a: b' ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic ANTHROPIC_AUTH_TOKEN=tok-falso
     export CLAUDE_CODE_MODEL=otro CLAUDE_CODE_SUBAGENT_MODEL=otro MINIMAX_API_KEY=mm-falsa GH_TOKEN=gh-falso GITHUB_TOKEN=gh-falso2
     export VARIABLE_AJENA_PRUEBA=canario CLAUDE_CONFIG_DIR="$T/cfg"
     run bash "$SCRIPT" demo
     [ "$status" -eq 0 ]
     N="$T/claude.env.nombres"
     if grep -qE '^(ANTHROPIC_|CLAUDE_CODE_|MINIMAX_)|^GH_TOKEN$|^GITHUB_TOKEN$' "$N"; then echo "fuga de entorno (solo nombres):"; grep -E '^(ANTHROPIC_|CLAUDE_CODE_|MINIMAX_)|^GH_TOKEN$|^GITHUB_TOKEN$' "$N"; return 1; fi
     if grep -qx 'VARIABLE_AJENA_PRUEBA' "$N"; then echo "no es lista blanca"; return 1; fi
     grep -qx 'PATH' "$N"
     grep -qx 'GIT_AUTHOR_NAME' "$N"
     grep -qxF "CLAUDE_CONFIG_DIR=$T/cfg" "$T/claude.env"
     grep -qxF "HOME=$HOME" "$T/claude.env"
     grep -qx 'ARQUITECTO_ESTRICTO=0' "$T/claude.env"
     [ "$(grep -A1 -x -- '--model' "$T/claude.args" | tail -1)" = sonnet ]
   }
   ```
3. Registrar el rojo (hoy `env -u` deja pasar `ANTHROPIC_CUSTOM_HEADERS`, `CLAUDE_CODE_MODEL`, `MINIMAX_*`, `GH_TOKEN` y
   el canario: el `if grep … return 1` falla).
4. En `scripts/minimax-construye.sh`, función `respaldo_claude` (`:108-138`), reemplazar el `env -u … ARQUITECTO_ESTRICTO=0`
   de `:125-128` por una lista blanca:
   - Antes del lanzamiento, construir un arreglo local `blanco=()` recorriendo exactamente estas variables y agregando
     `NOMBRE=valor` solo si están definidas (`[[ -n "${!v+x}" ]]`): `HOME PATH USER LOGNAME SHELL TERM LANG LC_ALL
     LC_CTYPE TMPDIR XDG_RUNTIME_DIR XDG_CONFIG_HOME XDG_STATE_HOME XDG_CACHE_HOME HTTPS_PROXY HTTP_PROXY NO_PROXY
     https_proxy http_proxy no_proxy SSL_CERT_FILE SSL_CERT_DIR NODE_EXTRA_CA_CERTS GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL
     GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL BASH_DEFAULT_TIMEOUT_MS BASH_MAX_TIMEOUT_MS COLORTERM CLAUDE_CONFIG_DIR`.
     `CLAUDE_CONFIG_DIR` es la única de prefijo `CLAUDE_` que pasa (dice dónde está la sesión de la CLI; no es secreta).
     `SSH_AUTH_SOCK`, `GNUPGHOME` y `GPG_TTY` quedan fuera a propósito (ver Fuera de alcance).
   - Lanzar con `env -i "${blanco[@]}" ARQUITECTO_ESTRICTO=0 claude -p …` (el resto de argumentos, el `tee -a "$LOG"` y
     el `PIPESTATUS` quedan igual).
   - Reemplazar el comentario `# Sin variables de MiniMax/Anthropic heredadas…` (`:124`; NO la línea `anotar` de `:123`) por: «Entorno en lista blanca (`env -i`): nada de ANTHROPIC_*, CLAUDE_CODE_*,
     MINIMAX_* ni tokens de GitHub llega al respaldo; en una sesión `claude-switch minimax` apuntarían a MiniMax o
     cambiarían destino y modelo.»
5. Registrar el verde y commitear.

**Tests de aceptación:**
- Nuevo `respaldo: Claude corre con entorno en lista blanca …`: rojo hoy; verde tras el paso 4.
- Regresión: todos los `respaldo:` y `vigilancia: 2056 con MINIMAX_RESPALDO_CLAUDE=1 cae a sonnet` siguen verdes con
  el mock nuevo.

**Verificación:**
- Rojo: `bash $S/verificar.sh sonda-ritmo-r2 2 --rojo 'bats -f "lista blanca" skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'` → falla el test nuevo.
- Verde: `bash $S/verificar.sh sonda-ritmo-r2 2 'bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'` → todos `ok`, `exit=0`.

**Commit:** `git commit --only -m 'MiniMax: el respaldo Claude corre con entorno en lista blanca y no hereda variables de Anthropic, Claude Code, MiniMax ni GitHub' -- skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats`

## Tarea final

En este orden, con `bash $S/verificar.sh sonda-ritmo-r2 final '<cmd>'`:
1. `env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura sonda-ritmo-r2 -- bats skills/minimax-con-arquitecto-claude/tests/` → sin `not ok`, `exit=0`.
   Si sale un `not ok` fuera de `minimax-cuentas.bats` atribuible a `env -i` (el mock no recibe una variable):
   `bloqueo.md` con el test y la salida; no se edita esa suite.
2. `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh` → `exit=0`.
3. `red-team-fuzzer .` → `0 ALTO`, `exit=0`.
4. `universal-pattern-detector --with-semgrep --todo .` → `N archivos analizados` con N > 0, `0 ALTO`, `exit=0` (el
   detector no lee bash: sobre el diff analizaría 0 archivos; `--todo .` analiza el repo completo).
5. `test -z "$(git diff --name-only f4573a3..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/minimax-construye\.sh|tests/minimax-cuentas\.bats)")" && test -z "$(git status --porcelain --untracked-files=no)"` → `exit=0`.

PHPStan, tsc y ruff no aplican (bash).

## Fuera de alcance

- Cambiar la sonda (`minimax-cuentas.sh`) o la cadena (`proveedores.sh`).
- Rebasar la rama sobre `main` (106 commits detrás) o instalarla en `~/.config-claude`: lo decide César (merge local).
- Cortar por prosa del modelo que menciona los códigos a mitad de línea (decisión de 5c4bed5, se conserva).
- Probar la CLI real con la lista blanca. Queda para el coordinador, a mano y sin el constructor: comprobar que
  `env -i <lista blanca> claude -p 'di ok' --model haiku` responde con la sesión real (sin `XDG_DATA_HOME`,
  `DBUS_SESSION_BUS_ADDRESS` ni `CLAUDE_CODE_OAUTH_TOKEN`); si la autenticación depende de una variable `CLAUDE_CODE_*`,
  avisar a César **antes de dar por aprobada la revisión** (no solo antes del merge local). En la misma comprobación, `env -i <lista blanca> claude mcp list`: si un MCP
  necesario para construir no arranca porque lee una variable del entorno, avisar a César (se agrega por nombre a la
  lista blanca o se decide `MINIMAX_SIN_MCP=1` para el respaldo). No se agregan variables con secretos sin su decisión.
- `SSH_AUTH_SOCK`, `GNUPGHOME` y `GPG_TTY` no llegan al respaldo Claude: no empuja ni firma; si un repo exige
  `commit.gpgsign`, el respaldo no podrá commitear y lo reporta (decisión consciente: sin agente SSH/GPG en el constructor).

## Crítica opus ronda 3 (10-dic): resolución

1. Forma JSON real sin `status_code`: alternativa nueva en `re_aislada` y test nuevo (`sin status_code`), en el filtro del rojo.
2. Alternativas de frase ancladas al final de línea; test de regresión de prosa que empieza por esas frases.
3. MCP del respaldo con `env -i`: comprobación manual del coordinador con `claude mcp list`; decide César.
4. Paso 0 de la Tarea 2 ampliado y regla de `bloqueo.md` para `not ok` en otras suites.
5. Rango `:148-191` unificado.

## Crítica opus ronda 4 (10-dic): resolución

1. `GIT_AUTHOR_NAME` en el test de lista blanca: **falso positivo**. `minimax-construye.sh:82` hace
   `export GIT_AUTHOR_NAME="$ident_nombre"` a partir de `git config user.name`, que `setup` fija
   (`minimax-cuentas.bats:76`); el script aborta en `:78-81` si falta. La variable siempre existe al llegar a
   `respaldo_claude` y no depende del shell de quien corre el test.
2. Noveno test (`status_code 2056` sin `(2056)` en el texto) para la rama `elif`; filtro del rojo ampliado y conteo a ocho.
3. La regla de `not ok` fuera de `minimax-cuentas.bats` se movió al paso 1 de la Tarea final (el que corre bats).

## Crítica opus ronda 5 (10-dic): resolución

1. Nota de los tests corregida (el JSON real es el test `sin status_code`; el de prosa es la regresión).
2. Fuga de secretos en la evidencia: el mock guarda solo nombres (`compgen -e`) y tres valores no secretos; el test
   busca nombres con `grep -q`; regla nueva «ningún test imprime valores del entorno».
3. Sin volcado completo del entorno en el mock (choca con `guard-bash.sh`); el `.bats` se edita con la herramienta de
   edición.
4. Dos tests más: `(1008)` aislado y `Usage limit reached` sin código; filtro y conteos a diez.
5. Ubicación única del helper (tras `stub_cuelga`, `:513`) y de los tests (tras `:553`).
6. `carga-segura` y `comun.sh` con `env -i`: medido y escrito en el paso 0 de la Tarea 2; la comprobación con la CLI
   real va antes de aprobar la revisión.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las seis objeciones de la ronda 5 se aplicaron arriba con correcciones concretas; queda
solo que el revisor las compruebe en el código:

- (2) era de seguridad (valores del entorno en la evidencia) y queda **cerrada en el plan**: el mock ya no puede
  volcar valores y el test solo imprime nombres.
- (6) parcial: las variables de `comun.sh` (`ARQ_GLOBAL`, `ARQ_ZONAS_FILE`, `REGLA_SECRETOS`) no pasan al respaldo.
  Es menor: `respaldo_claude` las usa antes de `env -i` (argumentos ya expandidos) y la CLI hija no las necesita para
  construir; si algún hook vivo las leyera, lo detecta la comprobación manual con la CLI real que el coordinador hace
  antes de aprobar, y decide César.
- (1), (3), (4) y (5): redacción, cobertura y ubicación, todas aplicadas.

PLAN_LISTO
