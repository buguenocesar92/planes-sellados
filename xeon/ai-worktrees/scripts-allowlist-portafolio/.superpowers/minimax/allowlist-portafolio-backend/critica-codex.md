Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/scripts-allowlist-portafolio
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23fa7-fee7-7201-81b8-d2aa244877ba
--------
user
Eres crítico de planes de implementación, en SOLO LECTURA: no edites archivos, no hagas commits ni push, no leas .env, auth.json, allowlists de strix-guard ni credenciales, y no reveles valores de secretos.

Lee el plan en .superpowers/minimax/allowlist-portafolio-backend/plan.md y los archivos que cita (archivo:línea) en este repo. Busca: tests de aceptación que no prueban lo que dicen o que pasarían sin el cambio; archivo:línea que no coinciden con el código; tareas sin comando de verificación o con un comando que da 0 aunque falle; dependencias rotas entre tareas; huecos que dejan al constructor cumplir la letra y no la intención; riesgos de seguridad sin cubrir. No objetes estilo.

Responde en español con objeciones numeradas (concretas, con la corrección esperada) o 'Sin objeciones'. La ÚLTIMA línea debe ser exactamente 'CRITICA: OK' o 'CRITICA: OBJECIONES'.
codex
Haré una revisión estrictamente de solo lectura: primero leeré el plan, luego verificaré cada referencia `archivo:línea` contra el código y revisaré las pruebas/comandos y dependencias. Evitaré `.env`, `auth.json`, allowlists de strix-guard y cualquier credencial.
exec
/bin/bash -lc "sed -n '1,260p' .superpowers/minimax/allowlist-portafolio-backend/plan.md" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
# Plan: excepción acotada de strix-guard para portafolio-backend (2 valores exactos) y su test de tope

Repo `scripts` (personal, `buguenocesar92/scripts`). Worktree `~/ai-worktrees/scripts-allowlist-portafolio`, rama
`bugfix/claude-allowlist-portafolio-backend`, desde `5d9961e` (la versión de strix-guard instalada en
`~/Dev/scripts`, rama `feature/mavis-gate-wrapper-v2-2026-10-20`). **Zona sensible (gate de secretos): construye
Codex (`codex exec -s workspace-write`; sonnet solo si Codex no tiene cuota, declarado en el informe), nunca MiniMax.**

## Datos de cliente: no

Dos valores ficticios o públicos del portafolio propio de César; ningún dato de clientes ni de Graneros.

## Autorización

César la aprobó el 2026-12-03 en respuesta directa al arquitecto: excepción acotada, sin desactivar el gate ni
ampliar el patrón, más un test que falle si la excepción cubre más.

## Diagnóstico

- El primer push de `portafolio-backend` revisa todos los commits que el remoto no tiene. El remoto está vacío, así
  que revisa la historia completa (`.githooks/pre-push`, rango `<sha> --not --remotes=origin`; `strix-guard`,
  `cmd_secreto`, líneas 1149-1240). Gitleaks marca 3 lugares con `generic-api-key`, y ninguno es un secreto:
  1. `.claude/skills/laravel-best-practices/rules/config.md:35` y `.agents/skills/laravel-best-practices/rules/config.md:35`:
     el ejemplo ficticio de la documentación de Laravel Boost (`STRIPE_SECRET=` con un valor de ejemplo).
  2. `tests/Feature/EscaladaDeRolesTest.php:120`: la contraseña de fixture heredada de `hefesto-scaffold`, que ya es
     pública en ese repo. Se corrige en el test (carril aparte), pero sigue en la historia.
- `cmd_secreto` carga `allowlist/<basename del toplevel>.toml` si existe. El push se hace desde el checkout principal
  `~/Dev/personal/portafolio-backend`, así que el nombre es `portafolio-backend.toml`.
- Convención del directorio (`allowlist/README.md` y `tests/preflight-allowlist.bats`, casos f, g y j): solo por
  VALOR EXACTO anclado. `paths` silencia la ruta entera, y `condition = "AND"` es un no-op medido.

## Evidencia de que los 2 valores son de ejemplo (condición del coordinador, 3-dic)

Medido por el arquitecto en `~/Dev/personal/portafolio-backend` con `git log --all -S'<valor>' --name-only` y
`git grep -F` sobre las 19 ramas locales (se citan solo rutas y commits, nunca el valor):

- **Valor 1 (ejemplo de Boost).** Un solo commit: `6ea8958` (2026-11-29, importación inicial). Rutas:
  `.claude/skills/laravel-best-practices/rules/config.md` y `.agents/skills/laravel-best-practices/rules/config.md`.
  No está bajo `tests/`: es documentación de terceros, copia literal de
  `vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md`, donde aparece como ejemplo de lo
  que NO se debe hacer («A plaintext .env file committed to the repository»). Tiene 14 caracteres: no tiene la
  longitud ni la forma de una clave real de Stripe, y nunca se usó en `.env`, config ni código de la aplicación.
- **Valor 2 (fixture del scaffold).** Un solo commit: `6ea8958`. Ruta única: `tests/Feature/EscaladaDeRolesTest.php`.
  Es la misma contraseña de prueba de `hefesto-scaffold/tests/Feature/EscaladaDeRolesTest.php` (pública en ese
  repo); no es la clave de ninguna cuenta.

Medido también: las copias difieren del archivo de vendor solo en 2 líneas en blanco que agrega `boost:install`
(alrededor del ejemplo); sin líneas en blanco, el contenido es idéntico. El coordinador aceptó la excepción con la
condición de que (k) lo verifique.

El valor 1 queda fuera de la letra de la condición («solo bajo tests/ o database/factories»), pero cumple su
propósito: no es una credencial de ningún servicio, viene de un paquete de terceros y no se puede editar sin que
`boost:install` lo reponga. El arquitecto se lo declaró al coordinador antes de sellar. Si el coordinador o César
no lo aceptan, este carril se detiene y el valor 1 no se exceptúa.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es un archivo de configuración y un test.

## Tarea 1 — El test de tope (rojo primero)

Agrega al final de `strix-guard/tests/preflight-allowlist.bats`, tal cual:

```bash
@test "preflight (k): la allowlist instalada para portafolio-backend tiene exactamente sus 2 valores y ningun atajo" {
  real="$ALLOWLIST_OPERADOR/portafolio-backend.toml"
  # Unico salto declarado: sin allowlist de operador Y sin pedirla explicitamente (CI de GitHub).
  # En el Xeon se corre con STRIX_GUARD_ALLOWLIST_DIR_REAL y ahi la falta es un fallo.
  if [ ! -f "$real" ] && [ -z "${STRIX_GUARD_ALLOWLIST_DIR_REAL:-}" ]; then
    skip "sin allowlist de operador instalada (CI)"
  fi
  [ -f "$real" ] || { echo "falta la allowlist aprobada: $real" >&2; return 1; }
  # Permisos de operador: nadie mas la lee.
  [ "$(stat -c %a "$real")" = "600" ]
  # Ningun atajo que amplie el alcance: paths con contenido, reglas propias,
  # allowlists adicionales, stopwords, condition ni regexTarget.
  if grep -qE '^[[:space:]]*paths[[:space:]]*=[[:space:]]*\[[^]]' "$real"; then
    echo "usa paths: silencia la ruta entera" >&2; return 1
  fi
  if grep -qE '^\[\[(rules|allowlists)\]\]|stopwords|condition|regexTarget|useDefault[[:space:]]*=[[:space:]]*false' "$real"; then
    echo "amplia el alcance mas alla de 2 valores exactos" >&2; return 1
  fi
  # Exactamente 2 entradas, ancladas ^...$, y son las aprobadas (huella, sin escribir los valores aqui).
  valores="$(grep -oE "'''\^[^']+\\\$'''" "$real" | sed -E "s/^'''//; s/'''\$//")"
  [ "$(printf '%s\n' "$valores" | grep -c .)" -eq 2 ]
  huella="$(printf '%s\n' "$valores" | LC_ALL=C sort | sha256sum | cut -c1-64)"
  [ "$huella" = "c48a0a95fae6d842a9dcf7a0f3c60d5c9eb6848415b262acaca117eb0cc7310b" ]
  # El valor de Boost solo se exceptua mientras las copias sean el ejemplo upstream:
  # mismo contenido que vendor/laravel/boost (boost:install solo agrega lineas en blanco).
  B="${PORTAFOLIO_BACKEND_DIR:-/home/cesar/Dev/personal/portafolio-backend}"
  ref="$B/vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md"
  [ -f "$ref" ] || { echo "falta la referencia upstream: $ref" >&2; return 1; }
  norm() { grep -v '^[[:space:]]*$' "$1" | sha256sum | cut -c1-64; }
  for c in .claude .agents; do
    copia="$B/$c/skills/laravel-best-practices/rules/config.md"
    [ "$(norm "$copia")" = "$(norm "$ref")" ] || { echo "la copia $c ya no es el ejemplo de Boost" >&2; return 1; }
  done
  # Y no-regresion: con esta allowlist, una clave con forma de token SIGUE bloqueando.
  cp "$real" "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-k.toml"
  d="$(repo_con_clave repo-nr-k 'tests/Feature/AccesoTest.php')"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
}
```

(`repo_con_clave` y `ALLOWLIST_OPERADOR` ya existen en el archivo. La huella es la de las dos líneas `^valor$`
ordenadas; la calculó el arquitecto.)

Rojo, con `verificar.sh allowlist-portafolio-backend 1 --rojo '<comando>'`, antes de la Tarea 2:
```
~/bin/carga-segura sg-k-rojo -- env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f 'preflight \(k\)' strix-guard/tests/preflight-allowlist.bats
```
→ falla (la allowlist no existe todavía).

Commit: `git -c core.fsmonitor=false commit --only -- strix-guard/tests/preflight-allowlist.bats`, mensaje
`security(strix-guard): test de tope para la allowlist de portafolio-backend`.

## Tarea 2 — La allowlist del operador

Crea `/home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml` (el directorio REAL del gate instalado,
fuera de este worktree; está en `.gitignore` y no se versiona) con `install -m 600 /dev/null <ruta>` y después este
contenido exacto:

```toml
# Allowlist del OPERADOR (no la del repo escaneado) para portafolio-backend (Hefesto).
# Aprobada por César el 2026-12-03, en respuesta directa al arquitecto: excepción acotada,
# sin desactivar el gate ni ampliar el patrón.
#
# Solo se exonera por VALOR EXACTO (anclado ^valor$): un `paths` silenciaría la ruta entera
# (tests/preflight-allowlist.bats, casos f y g). Ninguno es un secreto real:
#   1) El ejemplo ficticio de la documentación de Laravel Boost, en
#      .claude/skills/laravel-best-practices/rules/config.md:35 y .agents/skills/…/config.md:35, copias de
#      vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md (laravel/boost v2.7.0,
#      b19e98a8637c en composer.lock), donde es el ejemplo de lo que NO se hace. Solo vale mientras las
#      copias sean ese ejemplo: el caso (k) compara su contenido con vendor.
#   2) La contraseña de fixture heredada de hefesto-scaffold, en tests/Feature/EscaladaDeRolesTest.php:120
#      (ya pública en ese repo). Sigue en la historia aunque el test se corrija.
# Exactamente 2 valores: el caso (k) de tests/preflight-allowlist.bats falla si hay más.
#
# ESTE FICHERO CONTIENE VALORES DE EJEMPLO: no se versiona (allowlist/ está en .gitignore).
title = "allowlist del operador - portafolio-backend"
description = "Valores exactos verificados por el operador: ejemplo de Boost y fixture del scaffold."

[extend]
useDefault = true

[allowlist]
description = "Valores exactos verificados por el operador."
paths = []
regexes = [
  '''^sk_live_abc123$''',
  '''^una-contrasena-larga-42$''',
]
```

Verificación (con `verificar.sh allowlist-portafolio-backend 2 '<comando>'`, uno a la vez, cada uno solo y en primer
plano):
```
~/bin/carga-segura sg-k -- bash -c 'o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f "preflight \(k\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(k\)" && ! printf "%s\n" "$o" | command grep -q "# skip"'
~/bin/carga-segura sg-preflight -- env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats strix-guard/tests/preflight-allowlist.bats
```
Los dos con salida 0. El primero, además, exige que (k) no se haya saltado. El segundo es el archivo completo: ningún caso existente se
rompe.

**Salto declarado, por nombre:** el caso `preflight (k)` se salta solo si no hay allowlist de operador instalada Y no
se definió `STRIX_GUARD_ALLOWLIST_DIR_REAL`, o sea en el CI de GitHub, que no tiene el directorio del operador (no
versionado: contiene valores). En el Xeon, `verificacion.txt` debe mostrar literalmente `ok N preflight (k) …` sin
`# skip`: el primer comando exige esa línea con `grep -E '^ok [0-9]+ preflight \(k\)'` y falla si aparece `# skip`.
Sin esa línea no hay verde.

## Verificación final

La registra el arquitecto con `verificar.sh allowlist-portafolio-backend final '<comando>'`, uno a la vez:
```
git status --porcelain -- strix-guard; test -z "$(git status --porcelain -- strix-guard)"
~/bin/carga-segura sg-pb-todo -- bash -c 'cd /home/cesar/Dev/personal/portafolio-backend && /home/cesar/Dev/scripts/strix-guard/strix-guard secreto --all .'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 5d9961e .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Todos con salida 0. El segundo es el gate real sobre todas las ramas locales del backend: con las 2 excepciones, la
historia completa queda limpia.

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- No toques ninguna otra allowlist, el script `strix-guard`, los hooks, `.githooks/` de ningún repo, la variable
  `STRIX_GUARD_HOOK_ACTIVADO` ni el pin `strix-guard.sha256`. Agregar valores distintos de los dos de arriba está
  prohibido: si el gate sigue bloqueando, escribe `bloqueo.md` con la ruta, la línea y la regla (nunca el valor) y PARA.
- No leas ni imprimas valores de otras allowlists. No uses `gitleaks` sin `--redact`.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`. Prohibido `--no-verify`, `-c core.hooksPath=…`,
  `SKIP=…` y `HUMAN_OVERRIDE`.
- Ningún `docker`, `podman` ni `nsenter`. Sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge. No toques el
  checkout `~/Dev/scripts` salvo el archivo de la Tarea 2 (tiene cambios de otra sesión).
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a `reporte.md`.

## Crítica del plan

Zona sensible. Crítica con `ARQ_CRITICOS=copilot,deepseek` mientras Gemini esté en enfriamiento. Construye Codex, así que revisa
Gemini (Copilot comparte proveedor con Codex); Claude solo confirma si ninguna otra casa puede.

## Fuera de alcance

- Corregir la contraseña del test en `portafolio-backend` (carril aparte en ese repo).
- El push del backend (lo hace el arquitecto después de este carril, desde el checkout principal).

PLAN_LISTO

exec
/bin/bash -lc "pwd; rg --files -g '"'!**/.env*'"' -g '"'!**/auth.json'"' -g '"'!**/allowlist/**'"' | sed -n '1,240p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
/home/cesar/ai-worktrees/scripts-allowlist-portafolio
cf-redirect-muni-graneros.sh
podar-salida-hook.sh
zips-a-github/limpiar.sh
zips-a-github/preparar.sh
zips-a-github/publicar.sh
inventario-tls-municipal.sh
zips-a-github/tests/limpiar.bats
zips-a-github/tests/ayudante.bash
zips-a-github/tests/preparar.bats
produccion-2026-10-13.sh
zips-a-github/tests/publicar.bats
quitar-vhost-kraftdo.sh
produccion-2026-10-14.sh
claude-switch
confirmar-tls-viejo.sh
test-podar-salida.sh
setup-ai-gitflow.sh
avisar-telegram.sh
verificar-host-viejo.sh
definir-tailscale-ip
cf-ciphers-modern.sh
cf-diagnostico.sh
cf-min-tls.sh
verificar-tls-muni.sh
gate-8a51.sh
cf-crear-taller-hefesto.sh
origen-solo-cloudflare.sh
merge-4a.sh
verificar-ciphers.sh
sesion
revision-semanal/revision-semanal.sh
tests/claude-switch.bats
tests/setup-ai-gitflow-hook-slot.bats
tests/setup-ai-gitflow.bats
cf-proxy-muni-graneros.sh
strix-guard/lib/gitleaks-defaults.toml
strix-guard/lib/parse-sarif.py
strix-guard/lib/sanitize-strix-artifacts.py
strix-guard/strix-guard
strix-guard/config/strix-minimax.json.bak-php2shell-20261022T025132Z
strix-guard/config/strix-minimax.json
strix-guard/README.md
strix-guard/repos.txt
strix-guard/sandbox/Dockerfile.php2shell
strix-guard/sandbox/construir.sh
strix-guard/sandbox/99-php2shell-mitigation.ini
strix-guard/tests/pendiente-cierre-7956/pre-push-wrapseguro.bats
strix-guard/tests/test_parse_classes.py
strix-guard/tests/pendiente-cierre-7956/LEEME.md
strix-guard/tests/preflight-allowlist.bats
strix-guard/tests/test_parse_sarif.py
strix-guard/tests/strix-guard.bats
strix-guard/tests/test_sanitize_deleted_pages.py
strix-guard/tests/secreto-gate.bats
strix-guard/tests/salud-hooks.bats
strix-guard/tests/test_sanitize_strix_artifacts.py
strix-guard/tests/pre-push-wrapseguro.bats
strix-guard/tests/hooks-regression.bats
strix-guard/tests/gate-regression.bats
strix-guard/instrucciones-strix.md
strix-guard/hooks/post-commit
strix-guard/verificacion/post-rotacion.sh
strix-guard/verificacion/pre-vuelo.sh
strix-guard/verificacion/salud-hooks.sh
strix-guard/verificacion/SHA256.txt
minimax-nocturno/repos.txt
strix-guard/systemd/strix-guard.timer
strix-guard/systemd/strix-guard.service
strix-guard/systemd/strix-guard-salud-hooks.service
strix-guard/systemd/strix-guard-salud-hooks.timer
minimax-nocturno/prompt-auditoria.md
minimax-nocturno/systemd/minimax-nocturno.timer
minimax-nocturno/systemd/minimax-nocturno.service
minimax-nocturno/README.md
minimax-nocturno/minimax-nocturno
minimax-nocturno/tests/minimax-nocturno.bats

exec
/bin/bash -lc "nl -ba strix-guard/tests/preflight-allowlist.bats | sed -n '1,360p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 10ms:
     1	#!/usr/bin/env bats
     2	# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
     3	#
     4	# strix-guard: preflight de secretos · SEMANTICA de la allowlist del operador.
     5	#
     6	# Por que estos tests usan el gitleaks REAL y no un stub: lo que se fija aqui
     7	# es la semantica del escaner (que es justo lo que se quiere blindar), no el
     8	# comportamiento del gate. MEDIDO el 2026-10-22 con gitleaks 8.18.4:
     9	#
    10	#   1. DENTRO de un bloque [allowlist], gitleaks UNIONA los criterios (OR):
    11	#      un `paths` basta para silenciar TODO lo que cuelgue de esa ruta, con
    12	#      independencia de la regla y del valor. Es la trampa.
    13	#   2. `condition = "AND"` NO existe en 8.18.4: se ignora en silencio.
    14	#   3. `regexTarget` solo es efectivo en la allowlist DE UNA REGLA
    15	#      ([rules.allowlist]); en la allowlist global no hace nada.
    16	#   4. No hay forma de acoplar ruta+regla: una regla local no sustituye a la
    17	#      regla por defecto, asi que el hallazgo de la regla por defecto sigue
    18	#      saltando.
    19	#   5. El falso positivo medido: una asignacion VACIA (`N8N_PASSWORD=`) hace
    20	#      que la regex `generic-api-key` se coma el NOMBRE de la variable
    21	#      siguiente (`N8N_ENCRYPTION_KEY=`). No es una credencial.
    22	#
    23	# Fixtures 100% sinteticas: la clave se construye por concatenacion en tiempo
    24	# de ejecucion y nunca se imprime (ni en logs, ni en informes, ni en la salida).
    25	bats_require_minimum_version 1.5.0
    26	
    27	RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
    28	SCRIPT="$RAIZ/strix-guard"
    29	
    30	# --- helpers -----------------------------------------------------------------
    31	
    32	# Clave con formato AWS construida por concatenacion: el literal nunca aparece
    33	# completo en el codigo ni en la salida del test.
    34	clave_aws() { printf 'AKIA%s' 'Q7X3MPL2NV8KD4RT'; }
    35	
    36	# Repositorio git real dentro de STRIX_GUARD_DEV (asi la rotacion lo ve igual).
    37	repo_dev() {
    38	  local nombre="$1"
    39	  local d="$HOME/Dev/$nombre"
    40	  mkdir -p "$d"
    41	  git -C "$d" init -q -b main
    42	  git -C "$d" config user.email "prueba@example.com"
    43	  git -C "$d" config user.name "Prueba"
    44	  printf 'v0\n' > "$d/base.txt"
    45	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
    46	  echo "$d"
    47	}
    48	
    49	# Criterio POR VALOR del falso positivo de la asignacion vacia.
    50	criterio_valor() {
    51	  printf "[extend]\n"
    52	  printf "useDefault = true\n"
    53	  printf "[allowlist]\n"
    54	  printf "description = \"criterio por valor: nombre de variable en mayusculas + '='\"\n"
    55	  printf "paths = []\n"
    56	  printf "regexes = [\n"
    57	  printf "  '''^[A-Z][A-Z0-9]*(_[A-Z0-9]+)+=\$''',\n"
    58	  printf "]\n"
    59	}
    60	
    61	setup() {
    62	  export HOME="$BATS_TEST_TMPDIR/home"
    63	  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"
    64	  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
    65	  mkdir -p "$HOME/Dev" "$HOME/.config/minimax"
    66	  printf 'clave-de-prueba-no-real\n' > "$HOME/.config/minimax/api-key"
    67	
    68	  CONFIG_TEST="$BATS_TEST_TMPDIR/strix-minimax.json"
    69	  printf '{"model":"openai/MiniMax-M3.1-Flash","provider":"litellm"}\n' > "$CONFIG_TEST"
    70	
    71	  export STRIX_GUARD_REPOS="$BATS_TEST_TMPDIR/repos.txt"
    72	  : > "$STRIX_GUARD_REPOS"
    73	  export STRIX_GUARD_DEV="$HOME/Dev"
    74	  export STRIX_GUARD_WORK="$BATS_TEST_TMPDIR/work"
    75	  export STRIX_GUARD_API_KEY_FILE="$HOME/.config/minimax/api-key"
    76	  export STRIX_GUARD_CONFIG="$CONFIG_TEST"
    77	  export STRIX_GUARD_INSTRUCCIONES="$RAIZ/instrucciones-strix.md"
    78	  export STRIX_GUARD_AVISAR_BIN="$BATS_TEST_TMPDIR/no-avisar"
    79	  export STRIX_GUARD_N=1
    80	  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/allowlist"
    81	  mkdir -p "$STRIX_GUARD_ALLOWLIST_DIR"
    82	  unset STRIX_GUARD_FALLO_ABIERTO STRIX_GUARD_NO_RSYNC
    83	
    84	  INF="$HOME/Dev/informes/strix-guard/$(date +%F)"
    85	
    86	  # Allowlist del OPERADOR REAL (la instalada en el gate vivo). Por defecto es
    87	  # la del propio repo; se puede apuntar a otra con
    88	  # STRIX_GUARD_ALLOWLIST_DIR_REAL. El test solo LEE de ahi: la copia que usa
    89	  # va a un dir temporal.
    90	  ALLOWLIST_OPERADOR="${STRIX_GUARD_ALLOWLIST_DIR_REAL:-$RAIZ/allowlist}"
    91	
    92	  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
    93	  # Stub de strix: el gate lo necesita para poder "escanear". No produce
    94	  # hallazgos: lo que se prueba aqui es el PREFLIGHT, que va antes.
    95	  cat > "$B/strix" <<'STUBEOF'
    96	#!/usr/bin/env bash
    97	printf 'strix %s\n' "$*" >> "$STUB_LOG"
    98	mkdir -p strix_runs/prueba
    99	cat > strix_runs/prueba/findings.sarif <<'JSON'
   100	{"version":"2.1.0","runs":[{"tool":{"driver":{"name":"Strix"}},"results":[]}]}
   101	JSON
   102	printf '{"status":"completed"}\n' > strix_runs/prueba/run.json
   103	exit 0
   104	STUBEOF
   105	  chmod +x "$B/strix"
   106	  export STRIX_GUARD_STRIX_BIN="$B/strix"
   107	
   108	  # El gitleaks real es imprescindible: un stub no puede fijar la semantica.
   109	  if ! command -v gitleaks >/dev/null 2>&1; then
   110	    skip "gitleaks no disponible: los tests de semantica no se pueden ejecutar"
   111	  fi
   112	}
   113	
   114	# Repo con el falso positivo medido: asignacion vacia + nombre de variable.
   115	repo_con_falso_positivo() {
   116	  local nombre="$1" d
   117	  d="$(repo_dev "$nombre")"
   118	  mkdir -p "$d"
   119	  {
   120	    printf '# ejemplo de entorno\n'
   121	    printf 'N8N_USER=admin\n'
   122	    printf 'N8N_PASSWORD=\n'
   123	    printf 'N8N_ENCRYPTION_KEY=\n'
   124	    printf 'N8N_HOST=localhost\n'
   125	  } > "$d/.env.example"
   126	  git -C "$d" add -A; git -C "$d" commit -qm "env de ejemplo"
   127	  echo "$d"
   128	}
   129	
   130	# Repo con una clave de prueba en una ruta dada.
   131	repo_con_clave() {
   132	  local nombre="$1" ruta="$2" d
   133	  d="$(repo_dev "$nombre")"
   134	  mkdir -p "$d/$(dirname "$ruta")"
   135	  printf 'AWS_ACCESS_KEY_ID = "%s"\n' "$(clave_aws)" > "$d/$ruta"
   136	  git -C "$d" add -A; git -C "$d" commit -qm "clave de prueba"
   137	  echo "$d"
   138	}
   139	
   140	# --- tests -------------------------------------------------------------------
   141	
   142	@test "preflight (a): el falso positivo de la asignacion vacia NO bloquea con el criterio por valor" {
   143	  d="$(repo_con_falso_positivo repo-fp-a)"
   144	  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-fp-a.toml"
   145	  run --separate-stderr "$SCRIPT" repo "$d"
   146	  [ "$status" -ne 3 ]
   147	}
   148	
   149	@test "preflight (b): SIN el criterio, ese mismo falso positivo SI bloquea (el criterio es lo que desbloquea)" {
   150	  d="$(repo_con_falso_positivo repo-fp-b)"
   151	  run --separate-stderr "$SCRIPT" repo "$d"
   152	  [ "$status" -eq 3 ]
   153	  pre="$INF/.repo-fp-b-secretos-preflight.txt"
   154	  [ -f "$pre" ]
   155	  grep -qF -- 'FUGA en' "$pre"
   156	}
   157	
   158	@test "preflight (c): NO-REGRESION · una clave con forma de token en tests/ SIGUE bloqueando" {
   159	  d="$(repo_con_clave repo-nr-c 'tests/Feature/AccesoTest.php')"
   160	  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-c.toml"
   161	  run --separate-stderr "$SCRIPT" repo "$d"
   162	  [ "$status" -eq 3 ]
   163	  pre="$INF/.repo-nr-c-secretos-preflight.txt"
   164	  [ -f "$pre" ]
   165	  grep -qF -- 'tests/Feature/AccesoTest.php' "$pre"
   166	}
   167	
   168	@test "preflight (d): NO-REGRESION · una clave con forma de token en docs/ SIGUE bloqueando" {
   169	  d="$(repo_con_clave repo-nr-d 'docs/plan.md')"
   170	  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-d.toml"
   171	  run --separate-stderr "$SCRIPT" repo "$d"
   172	  [ "$status" -eq 3 ]
   173	  pre="$INF/.repo-nr-d-secretos-preflight.txt"
   174	  [ -f "$pre" ]
   175	  grep -qF -- 'docs/plan.md' "$pre"
   176	}
   177	
   178	@test "preflight (e): NO-REGRESION · una clave con forma de token en .env.example SIGUE bloqueando" {
   179	  d="$(repo_con_clave repo-nr-e '.env.example')"
   180	  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-e.toml"
   181	  run --separate-stderr "$SCRIPT" repo "$d"
   182	  [ "$status" -eq 3 ]
   183	  pre="$INF/.repo-nr-e-secretos-preflight.txt"
   184	  [ -f "$pre" ]
   185	  grep -qF -- '.env.example' "$pre"
   186	}
   187	
   188	@test "preflight (f): un `paths` en la allowlist silencia la ruta ENTERA (por eso el criterio es por valor)" {
   189	  d="$(repo_con_clave repo-trampa-f 'tests/Feature/AccesoTest.php')"
   190	  {
   191	    printf '[extend]\n'
   192	    printf 'useDefault = true\n'
   193	    printf '[allowlist]\n'
   194	    printf 'paths = ["tests/"]\n'
   195	    printf 'regexes = []\n'
   196	  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-trampa-f.toml"
   197	  run --separate-stderr "$SCRIPT" repo "$d"
   198	  # Con `paths` la clave de tests/ deja de detectarse: por eso `paths` es
   199	  # PROHIBIDO como criterio de la allowlist del operador.
   200	  [ "$status" -ne 3 ]
   201	  pre="$INF/.repo-trampa-f-secretos-preflight.txt"
   202	  [ -f "$pre" ]
   203	  if grep -qF -- 'tests/Feature/AccesoTest.php' "$pre"; then
   204	    echo "la clave de tests/ seguio saltando: el criterio paths no se comportaria como la trampa" >&2
   205	    return 1
   206	  fi
   207	}
   208	
   209	@test "preflight (g): condition = \"AND\" es un NO-OP: con el y sin el el resultado es el mismo" {
   210	  d="$(repo_con_clave repo-cond-g 'tests/Feature/AccesoTest.php')"
   211	  {
   212	    printf '[extend]\n'
   213	    printf 'useDefault = true\n'
   214	    printf '[allowlist]\n'
   215	    printf 'paths = ["tests/"]\n'
   216	    printf 'regexes = []\n'
   217	  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-cond-g.toml"
   218	  run --separate-stderr "$SCRIPT" repo "$d"
   219	  status_sin="$status"
   220	  {
   221	    printf '[extend]\n'
   222	    printf 'useDefault = true\n'
   223	    printf '[allowlist]\n'
   224	    printf 'condition = "AND"\n'
   225	    printf 'paths = ["tests/"]\n'
   226	    printf 'regexes = []\n'
   227	  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-cond-g.toml"
   228	  run --separate-stderr "$SCRIPT" repo "$d"
   229	  [ "$status" -eq "$status_sin" ]
   230	}
   231	
   232	@test "preflight (h): un artefacto de build NO versionado no se copia (no bloquea el escaneo)" {
   233	  # Los 4 dirs de artefactos que el gate excluye. MEDIDO 2026-10-22:
   234	  # build/ (laravel-muni-ui), .next/ y .sites-runtime/ (hefesto-pos),
   235	  # dist/ (hefesto-pos).
   236	  local artefacto
   237	  for artefacto in build .next .sites-runtime dist; do
   238	    d="$(repo_dev "repo-build-h-$artefacto")"
   239	    mkdir -p "$d/$artefacto/asistente"
   240	    # SIN versionar (no se hace git add): es estado local de compilacion, no
   241	    # codigo del repo. Se escribe DESPUES del commit a proposito.
   242	    printf 'AWS_ACCESS_KEY_ID = "%s"\n' "$(clave_aws)" > "$d/$artefacto/asistente/errores.html"
   243	    run --separate-stderr "$SCRIPT" repo "$d"
   244	    [ "$status" -ne 3 ]
   245	    [ ! -e "$STRIX_GUARD_WORK/repo-build-h-$artefacto/$artefacto/asistente/errores.html" ]
   246	  done
   247	}
   248	
   249	@test "preflight (i): un artefacto de build VERSIONADO si se copia y si bloquea (fail closed)" {
   250	  d="$(repo_dev repo-build-i)"
   251	  mkdir -p "$d/build/asistente"
   252	  printf 'AWS_ACCESS_KEY_ID = "%s"\n' "$(clave_aws)" > "$d/build/asistente/errores.html"
   253	  git -C "$d" add -A; git -C "$d" commit -qm "build versionado"
   254	  run --separate-stderr "$SCRIPT" repo "$d"
   255	  [ "$status" -eq 3 ]
   256	  pre="$INF/.repo-build-i-secretos-preflight.txt"
   257	  [ -f "$pre" ]
   258	  grep -qF -- 'build/asistente/errores.html' "$pre"
   259	}
   260	
   261	@test "preflight (j): la allowlist del operador instalada para plataforma-graneros usa el criterio por valor" {
   262	  real="$ALLOWLIST_OPERADOR/plataforma-graneros.toml"
   263	  if [ ! -f "$real" ]; then
   264	    skip "no hay allowlist instalada para plataforma-graneros en $ALLOWLIST_OPERADOR"
   265	  fi
   266	  # Copia: el test NUNCA escribe en el directorio real del operador.
   267	  cp "$real" "$STRIX_GUARD_ALLOWLIST_DIR/plataforma-graneros.toml"
   268	  d="$(repo_con_falso_positivo plataforma-graneros)"
   269	  run --separate-stderr "$SCRIPT" repo "$d"
   270	  [ "$status" -ne 3 ]
   271	  # Y el criterio no puede ser por ruta: `paths` silenciaria el repo entero.
   272	  if grep -qE '^[[:space:]]*paths[[:space:]]*=[[:space:]]*\[[^]]' "$real"; then
   273	    echo "la allowlist instalada usa paths: es la trampa (silencia la ruta entera)" >&2
   274	    return 1
   275	  fi
   276	}

exec
/bin/bash -lc "nl -ba strix-guard/strix-guard | sed -n '1080,1285p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
exec
/bin/bash -lc "rg -n \"ALLOWLIST|allowlist|regexTarget|useDefault|paths|condition|stopwords|repo_con_clave|secreto\" strix-guard/tests/preflight-allowlist.bats strix-guard/strix-guard strix-guard/README.md --glob '"'!**/allowlist/**'"'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 4ms:
strix-guard/README.md:51:- `config/strix-minimax.json` es una **plantilla sin secretos**: solo ajustes de
strix-guard/README.md:125:| Cron «CVEs y dependencias» | viernes 12:00 | CVEs, paquetes abandonados y secretos en el historial |
strix-guard/README.md:130:secreto ni un dato personal.
strix-guard/strix-guard:12:#     3 escaneo incompleto (o bloqueado por el preflight de secretos) · 4 otra
strix-guard/strix-guard:45:#   STRIX_GUARD_CONFIG         config de Strix sin secretos (por defecto config/strix-minimax.json)
strix-guard/strix-guard:49:#   STRIX_GUARD_ALLOWLIST_DIR  dir con las allowlist del OPERADOR
strix-guard/strix-guard:52:#                             silenciar sus propios secretos.
strix-guard/strix-guard:88:# Motivo del último preflight de secretos (roto/ausente/falla con fugas).
strix-guard/strix-guard:120:# Las operaciones baratas (gate de secretos, instalación de hooks) no lo toman:
strix-guard/strix-guard:192:# Un config de Strix debe ser SIEMPRE sin secretos: la key viaja por el entorno
strix-guard/strix-guard:197:    error "$CONFIG contiene algo con forma de credencial: no se usa un config con secretos"; exit 1
strix-guard/strix-guard:200:    error "$CONFIG contiene la API key: no se usa un config con secretos"; exit 1
strix-guard/strix-guard:210:# excepción; el preflight de secretos es quien lo detiene antes del LLM).
strix-guard/strix-guard:283:  # bin/panel.env hacia que el preflight viera "secretos" y bloqueara el
strix-guard/strix-guard:285:  # preflight de secretos tiene que poder verlo (fail closed).
strix-guard/strix-guard:524:# --- preflight de secretos (sin LLM, antes de cualquier llamada) --------------
strix-guard/strix-guard:532:ALLOWLIST_DIR="${STRIX_GUARD_ALLOWLIST_DIR:-$DIR/allowlist}"
strix-guard/strix-guard:533:preflight_secretos() {
strix-guard/strix-guard:534:  # nombre: el de SALIDA (workdir, informe). nombre_allowlist: el del repo
strix-guard/strix-guard:535:  # (basename), con el que se indexan las allowlists del operador.
strix-guard/strix-guard:536:  local nombre="$1" nombre_allowlist="$2"; shift 2
strix-guard/strix-guard:537:  local destino="$SALIDA/.$nombre-secretos-preflight.txt"
strix-guard/strix-guard:546:    printf 'preflight de secretos: ABORTADO — gitleaks no disponible (no se declara limpio)\n' > "$destino"
strix-guard/strix-guard:553:    printf 'preflight de secretos: ABORTADO — %s no es ejecutable (no se declara limpio)\n' "$bin" > "$destino"
strix-guard/strix-guard:563:  local allowlist_cfg="" allowlist_origen="(ninguna)"
strix-guard/strix-guard:567:    printf 'preflight de secretos · copia %s · %s\n' "$nombre" "${version:-gitleaks}"
strix-guard/strix-guard:573:    local allowlist_path="$ALLOWLIST_DIR/${nombre_allowlist}.toml"
strix-guard/strix-guard:574:    if [[ -e "$allowlist_path" ]]; then
strix-guard/strix-guard:575:      if [[ ! -f "$allowlist_path" || ! -r "$allowlist_path" ]]; then
strix-guard/strix-guard:576:        printf 'preflight de secretos: ABORTADO - allowlist del operador no legible: %s\n' \
strix-guard/strix-guard:577:          "$allowlist_path" > "$destino"
strix-guard/strix-guard:579:        PREFLIGHT_MOTIVO="allowlist del operador ilegible: $allowlist_path (fail closed)"
strix-guard/strix-guard:583:      allowlist_cfg="$allowlist_path"
strix-guard/strix-guard:584:      allowlist_origen="$allowlist_path"
strix-guard/strix-guard:586:      allowlist_cfg="$DEFAULTS_CFG"
strix-guard/strix-guard:587:      allowlist_origen="(ninguna; defaults internos)"
strix-guard/strix-guard:589:    if [[ ! -r "$allowlist_cfg" ]]; then
strix-guard/strix-guard:590:      PREFLIGHT_MOTIVO="no se puede cargar la allowlist: $allowlist_cfg (fail closed)"
strix-guard/strix-guard:594:    if [[ -n "$allowlist_cfg" && "$allowlist_cfg" != "$DEFAULTS_CFG" ]]; then
strix-guard/strix-guard:595:      # La allowlist del operador TIENE que ser cargable por gitleaks.
strix-guard/strix-guard:596:      # Si esta corrupta, abortamos con un motivo explicito: una allowlist
strix-guard/strix-guard:597:      # rota no puede degenerar en "no hay secretos" (fail closed).
strix-guard/strix-guard:602:           --config "$allowlist_cfg" --report-format json --report-path "$probe_json" \
strix-guard/strix-guard:604:        printf 'preflight de secretos: ABORTADO - allowlist del operador no cargable: %s\n' \
strix-guard/strix-guard:605:          "$allowlist_cfg" > "$destino"
strix-guard/strix-guard:607:        PREFLIGHT_MOTIVO="allowlist del operador no cargable: $allowlist_cfg (fail closed)"
strix-guard/strix-guard:617:      --config "$allowlist_cfg" >/dev/null 2>&1 || rc=$?
strix-guard/strix-guard:643:      PREFLIGHT_MOTIVO="secretos detectados en la copia: no se envió nada al LLM"
strix-guard/strix-guard:644:      error "$nombre: secretos detectados en la copia (no se envía nada al LLM). Detalle en $destino"
strix-guard/strix-guard:657:  printf 'allowlist aplicada: %s\n' "$allowlist_origen" >> "$destino"
strix-guard/strix-guard:658:  printf 'sin secretos detectados\n' >> "$destino"
strix-guard/strix-guard:665:# Uso: escanear <ruta-repo> <nombre-salida> [base-de-diff] [nombre-allowlist]
strix-guard/strix-guard:666:# El nombre-allowlist es el BASENAME del repo: es como se indexan las
strix-guard/strix-guard:667:# allowlists del operador (secretos-graneros.toml). Si no se pasa, se usa el
strix-guard/strix-guard:691:  local nombre_allowlist="${4:-$nombre}"
strix-guard/strix-guard:767:  # Preflight de secretos ANTES de tocar la API key o el modelo. Cubre la copia
strix-guard/strix-guard:768:  # del working tree y, en modo diff, también el árbol de la base: un secreto
strix-guard/strix-guard:773:  if ! preflight_secretos "$nombre" "$nombre_allowlist" "${a_examinar[@]}"; then
strix-guard/strix-guard:775:    MOTIVO="${PREFLIGHT_MOTIVO:-el preflight de secretos bloqueó el escaneo}"
strix-guard/strix-guard:1030:  # índice sin bloquear los escaneos sueltos ni el gate de secretos.
strix-guard/strix-guard:1141:# --- gate rápido de secretos (sin LLM, segundos) -----------------------------
strix-guard/strix-guard:1142:# Uso: strix-guard secreto [rango-git] [repo]
strix-guard/strix-guard:1145:# Con rango: revisa el DIFF de ese rango (semántica de push: solo los secretos
strix-guard/strix-guard:1148:# el gate falla cerrado (1). Exit: 0 limpio · 2 secretos · 1 setup/indisponible.
strix-guard/strix-guard:1149:cmd_secreto() {
strix-guard/strix-guard:1158:  #      HEAD~1..HEAD, que es solo el DIFF del último commit: un secreto
strix-guard/strix-guard:1161:  #      repo con secretos: falso negativo de seguridad. Sin --log-opts,
strix-guard/strix-guard:1166:  #      históricos que no son secretos nuevos.
strix-guard/strix-guard:1170:  #      publicados sin volver a bloquear por secretos YA PUBLICADOS (por
strix-guard/strix-guard:1199:  local informe="$SALIDA/$nombre-secretos.txt"
strix-guard/strix-guard:1207:  # autocargarse: con una allowlist permisiva en el repo, gitleaks no detecta
strix-guard/strix-guard:1209:  # repo con secretos. --config tiene precedencia sobre el .gitleaks.toml del
strix-guard/strix-guard:1211:  # y el fichero de defaults extiende las reglas internas ([extend] useDefault).
strix-guard/strix-guard:1215:  local allowlist_repo="$ALLOWLIST_DIR/${nombre}.toml"
strix-guard/strix-guard:1217:  local allowlist_origen="(ninguna; defaults internos)"
strix-guard/strix-guard:1218:  if [[ -e "$allowlist_repo" ]]; then
strix-guard/strix-guard:1219:    if [[ ! -r "$allowlist_repo" ]]; then
strix-guard/strix-guard:1220:      error "allowlist del operador no legible: $allowlist_repo (fail closed; no se declara limpio)"
strix-guard/strix-guard:1224:    cfg_operador="$allowlist_repo"
strix-guard/strix-guard:1225:    allowlist_origen="$allowlist_repo"
strix-guard/strix-guard:1239:    echo "gitleaks $("$bin" version 2>/dev/null | head -1 || true) · $alcance · repo $nombre · config: $allowlist_origen"
strix-guard/strix-guard:1268:    error "secretos detectados ($alcance) en el repo $nombre. Detalle en $informe"
strix-guard/strix-guard:1282:  log "$nombre: sin secretos en $alcance"
strix-guard/strix-guard:1325:    # pre-push: gate rapido de secretos, bloqueante y sin LLM.
strix-guard/strix-guard:1336:# escanearia solo HEAD y dejaria pasar un push con secretos (evasion
strix-guard/strix-guard:1422:# refs con el secreto en la segunda no puede evadir el gate.
strix-guard/strix-guard:1433:  if ! "$GUARD" secreto "$rango" "$repo"; then
strix-guard/strix-guard:1490:  secreto)      shift; cmd_secreto "$@" ;;
strix-guard/strix-guard:1492:  *) echo "uso: strix-guard {repo <ruta> | diff <ruta> [base] | rotacion | secreto [rango] [repo] | limpiar-work <nombre> | instalar-hook [repo...]}" >&2; exit 1 ;;
strix-guard/tests/preflight-allowlist.bats:4:# strix-guard: preflight de secretos · SEMANTICA de la allowlist del operador.
strix-guard/tests/preflight-allowlist.bats:10:#   1. DENTRO de un bloque [allowlist], gitleaks UNIONA los criterios (OR):
strix-guard/tests/preflight-allowlist.bats:11:#      un `paths` basta para silenciar TODO lo que cuelgue de esa ruta, con
strix-guard/tests/preflight-allowlist.bats:13:#   2. `condition = "AND"` NO existe en 8.18.4: se ignora en silencio.
strix-guard/tests/preflight-allowlist.bats:14:#   3. `regexTarget` solo es efectivo en la allowlist DE UNA REGLA
strix-guard/tests/preflight-allowlist.bats:15:#      ([rules.allowlist]); en la allowlist global no hace nada.
strix-guard/tests/preflight-allowlist.bats:52:  printf "useDefault = true\n"
strix-guard/tests/preflight-allowlist.bats:53:  printf "[allowlist]\n"
strix-guard/tests/preflight-allowlist.bats:55:  printf "paths = []\n"
strix-guard/tests/preflight-allowlist.bats:80:  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/allowlist"
strix-guard/tests/preflight-allowlist.bats:81:  mkdir -p "$STRIX_GUARD_ALLOWLIST_DIR"
strix-guard/tests/preflight-allowlist.bats:88:  # STRIX_GUARD_ALLOWLIST_DIR_REAL. El test solo LEE de ahi: la copia que usa
strix-guard/tests/preflight-allowlist.bats:90:  ALLOWLIST_OPERADOR="${STRIX_GUARD_ALLOWLIST_DIR_REAL:-$RAIZ/allowlist}"
strix-guard/tests/preflight-allowlist.bats:131:repo_con_clave() {
strix-guard/tests/preflight-allowlist.bats:144:  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-fp-a.toml"
strix-guard/tests/preflight-allowlist.bats:153:  pre="$INF/.repo-fp-b-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:159:  d="$(repo_con_clave repo-nr-c 'tests/Feature/AccesoTest.php')"
strix-guard/tests/preflight-allowlist.bats:160:  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-c.toml"
strix-guard/tests/preflight-allowlist.bats:163:  pre="$INF/.repo-nr-c-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:169:  d="$(repo_con_clave repo-nr-d 'docs/plan.md')"
strix-guard/tests/preflight-allowlist.bats:170:  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-d.toml"
strix-guard/tests/preflight-allowlist.bats:173:  pre="$INF/.repo-nr-d-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:179:  d="$(repo_con_clave repo-nr-e '.env.example')"
strix-guard/tests/preflight-allowlist.bats:180:  criterio_valor > "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-e.toml"
strix-guard/tests/preflight-allowlist.bats:183:  pre="$INF/.repo-nr-e-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:188:@test "preflight (f): un `paths` en la allowlist silencia la ruta ENTERA (por eso el criterio es por valor)" {
strix-guard/tests/preflight-allowlist.bats:189:  d="$(repo_con_clave repo-trampa-f 'tests/Feature/AccesoTest.php')"
strix-guard/tests/preflight-allowlist.bats:192:    printf 'useDefault = true\n'
strix-guard/tests/preflight-allowlist.bats:193:    printf '[allowlist]\n'
strix-guard/tests/preflight-allowlist.bats:194:    printf 'paths = ["tests/"]\n'
strix-guard/tests/preflight-allowlist.bats:196:  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-trampa-f.toml"
strix-guard/tests/preflight-allowlist.bats:198:  # Con `paths` la clave de tests/ deja de detectarse: por eso `paths` es
strix-guard/tests/preflight-allowlist.bats:199:  # PROHIBIDO como criterio de la allowlist del operador.
strix-guard/tests/preflight-allowlist.bats:201:  pre="$INF/.repo-trampa-f-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:204:    echo "la clave de tests/ seguio saltando: el criterio paths no se comportaria como la trampa" >&2
strix-guard/tests/preflight-allowlist.bats:209:@test "preflight (g): condition = \"AND\" es un NO-OP: con el y sin el el resultado es el mismo" {
strix-guard/tests/preflight-allowlist.bats:210:  d="$(repo_con_clave repo-cond-g 'tests/Feature/AccesoTest.php')"
strix-guard/tests/preflight-allowlist.bats:213:    printf 'useDefault = true\n'
strix-guard/tests/preflight-allowlist.bats:214:    printf '[allowlist]\n'
strix-guard/tests/preflight-allowlist.bats:215:    printf 'paths = ["tests/"]\n'
strix-guard/tests/preflight-allowlist.bats:217:  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-cond-g.toml"
strix-guard/tests/preflight-allowlist.bats:222:    printf 'useDefault = true\n'
strix-guard/tests/preflight-allowlist.bats:223:    printf '[allowlist]\n'
strix-guard/tests/preflight-allowlist.bats:224:    printf 'condition = "AND"\n'
strix-guard/tests/preflight-allowlist.bats:225:    printf 'paths = ["tests/"]\n'
strix-guard/tests/preflight-allowlist.bats:227:  } > "$STRIX_GUARD_ALLOWLIST_DIR/repo-cond-g.toml"
strix-guard/tests/preflight-allowlist.bats:256:  pre="$INF/.repo-build-i-secretos-preflight.txt"
strix-guard/tests/preflight-allowlist.bats:261:@test "preflight (j): la allowlist del operador instalada para plataforma-graneros usa el criterio por valor" {
strix-guard/tests/preflight-allowlist.bats:262:  real="$ALLOWLIST_OPERADOR/plataforma-graneros.toml"
strix-guard/tests/preflight-allowlist.bats:264:    skip "no hay allowlist instalada para plataforma-graneros en $ALLOWLIST_OPERADOR"
strix-guard/tests/preflight-allowlist.bats:267:  cp "$real" "$STRIX_GUARD_ALLOWLIST_DIR/plataforma-graneros.toml"
strix-guard/tests/preflight-allowlist.bats:271:  # Y el criterio no puede ser por ruta: `paths` silenciaria el repo entero.
strix-guard/tests/preflight-allowlist.bats:272:  if grep -qE '^[[:space:]]*paths[[:space:]]*=[[:space:]]*\[[^]]' "$real"; then
strix-guard/tests/preflight-allowlist.bats:273:    echo "la allowlist instalada usa paths: es la trampa (silencia la ruta entera)" >&2

 succeeded in 11ms:
  1080	      4) local n=0
  1081	         if [[ -r "$cont_f" ]]; then read -r n < "$cont_f" || n=0; fi
  1082	         [[ "$n" =~ ^[0-9]+$ ]] || n=0
  1083	         n=$(( n + 1 ))
  1084	         if (( n >= MAX_POSPUESTOS )); then
  1085	           # Un repo que da 429 todas las noches no puede congelar el indice para siempre.
  1086	           FALLIDOS+=("$repo (pospuesto $n veces seguidas)")
  1087	         else
  1088	           local ctmp; ctmp="$(mktemp "$ESTADO/pospuestos/.cont.XXXXXX")"
  1089	           echo "$n" > "$ctmp" && chmod 600 "$ctmp" && mv -f "$ctmp" "$cont_f"
  1090	           POSPUESTOS+=("$repo (${MOTIVO}; reintento la proxima rotacion)")
  1091	           if [[ -z "$pos_primer_pospuesto" ]]; then pos_primer_pospuesto=$(( (pos - 1 + L) % L )); fi
  1092	         fi ;;
  1093	      *) FALLIDOS+=("$repo (error $rc)") ;;
  1094	    esac
  1095	    # Todo desenlace distinto de "pospuesto" (o el tope alcanzado) reinicia la racha del repo.
  1096	    if [[ "$rc" != 4 ]] || (( n >= MAX_POSPUESTOS )); then rm -f "$cont_f"; fi
  1097	  done
  1098	
  1099	  local tmp; tmp="$(mktemp "$ESTADO/indice.XXXXXX")"
  1100	  echo "${pos_primer_pospuesto:-$pos}" > "$tmp" && chmod 600 "$tmp" && mv -f "$tmp" "$ESTADO/indice"
  1101	
  1102	  local MSG
  1103	  MSG="Strix guard $HOY ($(uname -n))
  1104	OK ${#OK[@]}${OK[*]:+: ${OK[*]}}
  1105	bloqueados ${#BLOQUEADOS[@]}${BLOQUEADOS[*]:+: ${BLOQUEADOS[*]}}
  1106	incompletos ${#INCOMPLETOS[@]}${INCOMPLETOS[*]:+: ${INCOMPLETOS[*]}}
  1107	pospuestos por cuota ${#POSPUESTOS[@]}${POSPUESTOS[*]:+: ${POSPUESTOS[*]}}
  1108	fallidos ${#FALLIDOS[@]}
  1109	descartados ${#DESCARTADOS[@]}"
  1110	  local f
  1111	  for f in "${FALLIDOS[@]}"; do MSG+="
  1112	- $f"; done
  1113	  for f in "${POSPUESTOS[@]}"; do MSG+="
  1114	- $f"; done
  1115	  for f in "${DESCARTADOS[@]}"; do MSG+="
  1116	- $f"; done
  1117	  MSG+="
  1118	Informes: ~/Dev/informes/strix-guard/$HOY/"
  1119	  local DETALLE_TXT="" r
  1120	  for r in "${!DETALLE[@]}"; do
  1121	    DETALLE_TXT+="
  1122	Detalle (ultimas lineas del log) $r:
  1123	${DETALLE[$r]}"
  1124	  done
  1125	  escribir_resumen "$MSG" "$DETALLE_TXT"
  1126	
  1127	  if [[ "$AVISAR" != 0 ]]; then
  1128	    if [[ -x "$AVISAR_BIN" ]]; then
  1129	      "$AVISAR_BIN" "$MSG" >/dev/null || log "advertencia: no se pudo avisar por Telegram"
  1130	    else
  1131	      log "advertencia: no está $AVISAR_BIN, se omite el aviso"
  1132	    fi
  1133	  fi
  1134	
  1135	  exec {rotfd}>&-
  1136	  (( ${#BLOQUEADOS[@]} == 0 )) || exit 2
  1137	  (( ${#FALLIDOS[@]} == 0 )) || exit 1
  1138	  (( ${#POSPUESTOS[@]} == 0 )) || exit 5
  1139	}
  1140	
  1141	# --- gate rápido de secretos (sin LLM, segundos) -----------------------------
  1142	# Uso: strix-guard secreto [rango-git] [repo]
  1143	# Sin rango: revisa el HISTORIAL COMPLETO del repo, el mismo alcance que ve el
  1144	# oráculo "gitleaks detect --source .".
  1145	# Con rango: revisa el DIFF de ese rango (semántica de push: solo los secretos
  1146	# NUEVOS que introduce). Es lo que usa el hook pre-push.
  1147	# gitleaks es obligatorio: sin él no se puede afirmar que el repo está limpio y
  1148	# el gate falla cerrado (1). Exit: 0 limpio · 2 secretos · 1 setup/indisponible.
  1149	cmd_secreto() {
  1150	  local rango="${1:-}" repo="${2:-.}"
  1151	  cd "$repo" || { error "no se puede entrar a $repo"; return 1; }
  1152	  git_limpio rev-parse --git-dir >/dev/null 2>&1 || { error "$repo no es un repo git"; return 1; }
  1153	
  1154	  # ALCANCE DEL ESCANEO. Tres modos, clasificados de forma EXPLICITA con git
  1155	  # (no por el formato del argumento: se pregunta a git si el argumento resuelve
  1156	  # a UN commit, con "$rango^{commit}").
  1157	  #   1) SIN rango -> historial COMPLETO del repo. Antes se limitaba a
  1158	  #      HEAD~1..HEAD, que es solo el DIFF del último commit: un secreto
  1159	  #      introducido en un commit ANTERIOR seguía en el repo (y en lo que se
  1160	  #      empuja) pero no aparecía en ese diff, y el gate declaraba limpio un
  1161	  #      repo con secretos: falso negativo de seguridad. Sin --log-opts,
  1162	  #      gitleaks recorre todo el historial, igual que el oráculo.
  1163	  #   2) RANGO A..B -> semántica de push: solo el diff de ese rango. Es lo que
  1164	  #      usa el hook pre-push cuando el remoto ya tiene la rama. NO se cambia:
  1165	  #      los repos con fixtures de test y .env.example tienen hallazgos
  1166	  #      históricos que no son secretos nuevos.
  1167	  #   3) UNA REVISIÓN suelta (sha suelto) -> se acota a ESE commit con
  1168	  #      --no-walk. El hook pre-push ya NO usa este modo cuando la rama es
  1169	  #      nueva: usa "<sha> --not --remotes" para revisar todos sus commits no
  1170	  #      publicados sin volver a bloquear por secretos YA PUBLICADOS (por
  1171	  #      ejemplo, .env.example de valores vacíos).
  1172	  local alcance
  1173	  local -a opts_log=()
  1174	  if [[ -z "$rango" ]]; then
  1175	    git_limpio rev-parse --verify HEAD >/dev/null 2>&1 || { error "el repo no tiene commits"; return 1; }
  1176	    alcance="historial completo del repo"
  1177	  elif git_limpio rev-parse --verify --quiet "$rango^{commit}" >/dev/null 2>&1; then
  1178	    alcance="commit $rango"
  1179	    opts_log=(--log-opts "$rango --no-walk")
  1180	  else
  1181	    alcance="rango $rango"
  1182	    opts_log=(--log-opts "$rango")
  1183	  fi
  1184	
  1185	  local bin
  1186	  if [[ -n "$GITLEAKS_BIN" ]]; then
  1187	    bin="$GITLEAKS_BIN"
  1188	  elif command -v gitleaks >/dev/null 2>&1; then
  1189	    bin="$(command -v gitleaks)"
  1190	  else
  1191	    bin=""
  1192	  fi
  1193	  if [[ -z "$bin" || ! -x "$bin" ]]; then
  1194	    error "gitleaks no está disponible: no se puede declarar limpio (gate cerrado)"
  1195	    return 1
  1196	  fi
  1197	
  1198	  local nombre; nombre="$(basename "$(git_limpio rev-parse --show-toplevel)")"
  1199	  local informe="$SALIDA/$nombre-secretos.txt"
  1200	  local rc=0
  1201	  local sarif; sarif="$(mktemp)"; chmod 600 "$sarif"
  1202	
  1203	  local -a opts_gitleaks=(--redact --report-format sarif --no-banner --exit-code 2 -r "$sarif")
  1204	  if [[ ${#opts_log[@]} -gt 0 ]]; then opts_gitleaks=("${opts_log[@]}" "${opts_gitleaks[@]}"); fi
  1205	
  1206	  # CONFIG DE ESCANEO DEL OPERADOR. El .gitleaks.toml DEL REPO no debe
  1207	  # autocargarse: con una allowlist permisiva en el repo, gitleaks no detecta
  1208	  # NADA (medido: 0 fugas con regexes=['.*']) y el gate declararia limpio un
  1209	  # repo con secretos. --config tiene precedencia sobre el .gitleaks.toml del
  1210	  # repo (orden de gitleaks: --config > GITLEAKS_CONFIG > <source>/.gitleaks.toml)
  1211	  # y el fichero de defaults extiende las reglas internas ([extend] useDefault).
  1212	  # Sin --no-config (gitleaks < 8.19) esta es la unica forma de neutralizar la
  1213	  # auto-carga: el flag no soportado salia con codigo 126 y el gate confundia
  1214	  # ese 126 con "no se declara limpio", bloqueando TODOS los pushes.
  1215	  local allowlist_repo="$ALLOWLIST_DIR/${nombre}.toml"
  1216	  local cfg_operador="$DEFAULTS_CFG"
  1217	  local allowlist_origen="(ninguna; defaults internos)"
  1218	  if [[ -e "$allowlist_repo" ]]; then
  1219	    if [[ ! -r "$allowlist_repo" ]]; then
  1220	      error "allowlist del operador no legible: $allowlist_repo (fail closed; no se declara limpio)"
  1221	      rm -f -- "$sarif"
  1222	      return 1
  1223	    fi
  1224	    cfg_operador="$allowlist_repo"
  1225	    allowlist_origen="$allowlist_repo"
  1226	  fi
  1227	  if [[ ! -r "$cfg_operador" ]]; then
  1228	    error "no se puede cargar la config de escaneo del operador: $cfg_operador (fail closed; no se declara limpio)"
  1229	    rm -f -- "$sarif"
  1230	    return 1
  1231	  fi
  1232	  opts_gitleaks+=(--config "$cfg_operador")
  1233	
  1234	  # stderr del escaner: sin esto, un fallo llega como "no se declara limpio"
  1235	  # sin el motivo (fue el 126 de --no-config, cuatro horas sin diagnostico).
  1236	  local err_gitleaks; err_gitleaks="$(mktemp)"; chmod 600 "$err_gitleaks"
  1237	  "$bin" detect "${opts_gitleaks[@]}" >/dev/null 2>"$err_gitleaks" || rc=$?
  1238	  {
  1239	    echo "gitleaks $("$bin" version 2>/dev/null | head -1 || true) · $alcance · repo $nombre · config: $allowlist_origen"
  1240	    if (( rc != 2 )) && [[ -s "$err_gitleaks" ]]; then
  1241	      echo "--- diagnostico del escaner (codigo $rc) ---"
  1242	      sed -n '1,25p' "$err_gitleaks"
  1243	    fi
  1244	    if [[ -s "$sarif" ]]; then
  1245	      python3 - "$sarif" <<'PY'
  1246	import json, sys
  1247	try:
  1248	    with open(sys.argv[1], encoding="utf-8") as fh:
  1249	        doc = json.load(fh)
  1250	except Exception:
  1251	    doc = {}
  1252	for run in doc.get("runs", []):
  1253	    for res in run.get("results", []):
  1254	        loc = (res.get("locations") or [{}])[0]
  1255	        phys = loc.get("physicalLocation") or {}
  1256	        uri = (phys.get("artifactLocation") or {}).get("uri", "?")
  1257	        linea = (phys.get("region") or {}).get("startLine", "")
  1258	        regla = res.get("ruleId", "")
  1259	        print(f"  [{regla}] {uri}:{linea} — valor redactado")
  1260	PY
  1261	    fi
  1262	  } > "$informe"
  1263	  chmod 600 "$informe"
  1264	  rm -f -- "$sarif"
  1265	
  1266	  if (( rc == 2 )); then
  1267	    rm -f -- "$err_gitleaks"
  1268	    error "secretos detectados ($alcance) en el repo $nombre. Detalle en $informe"
  1269	    sed -n '2,25p' "$informe" >&2
  1270	    return 2
  1271	  fi
  1272	  if (( rc != 0 )); then
  1273	    error "gitleaks no pudo revisar $alcance (código $rc); no se declara limpio"
  1274	    if [[ -s "$err_gitleaks" ]]; then
  1275	      error "diagnóstico del escáner:"
  1276	      sed -n '1,12p' "$err_gitleaks" >&2
  1277	    fi
  1278	    rm -f -- "$err_gitleaks"
  1279	    return 1
  1280	  fi
  1281	  rm -f -- "$err_gitleaks"
  1282	  log "$nombre: sin secretos en $alcance"
  1283	  return 0
  1284	}
  1285	

exec
/bin/bash -lc "nl -ba strix-guard/strix-guard | sed -n '500,665p;1300,1450p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
exec
/bin/bash -lc "git status --short; git log -1 --oneline; test -e .githooks/pre-push && nl -ba .githooks/pre-push | sed -n '1140,1260p' || true; test -e allowlist/README.md && nl -ba allowlist/README.md | sed -n '1,240p' || true" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
exec
/bin/bash -lc "nl -ba strix-guard/tests/secreto-gate.bats | sed -n '1,300p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 11ms:
   500	  fi
   501	}
   502	
   503	# Materializa el árbol de $base_sha del repo original en un directorio temporal
   504	# (sin tocar el repo original ni copiar su .git) y le aplica las mismas
   505	# exclusiones que a la copia del sandbox.
   506	materializar_base() {
   507	  local src="$1" base_sha="$2" destino="$3"
   508	  local indice="$destino.indice"
   509	  mkdir -p "$destino"; chmod 700 "$destino"
   510	  rm -f -- "$indice"
   511	  if ! env -u GIT_DIR GIT_INDEX_FILE="$indice" \
   512	       git -C "$src" read-tree "$base_sha" 2>/dev/null; then
   513	    return 1
   514	  fi
   515	  if ! env -u GIT_DIR GIT_INDEX_FILE="$indice" GIT_WORK_TREE="$destino" \
   516	       git -C "$src" checkout-index -a -f -- 2>/dev/null; then
   517	    rm -f -- "$indice"
   518	    return 1
   519	  fi
   520	  rm -f -- "$indice"
   521	  podar_excluidos "$destino"
   522	}
   523	
   524	# --- preflight de secretos (sin LLM, antes de cualquier llamada) --------------
   525	# gitleaks con --redact sobre la COPIA AISLADA (y sobre el árbol de la base en
   526	# modo diff). Falla cerrado: sin gitleaks, con error o con fugas, no se envía
   527	# nada al modelo. La salida cruda de gitleaks se descarta: un valor detectado
   528	# nunca llega a un log ni a un informe.
   529	# Config NEUTRA: se pasa SIEMPRE a gitleaks para que no auto-descubra
   530	# el .gitleaks.toml del repo escaneado (auto-exclusion prohibida).
   531	DEFAULTS_CFG="$DIR/lib/gitleaks-defaults.toml"
   532	ALLOWLIST_DIR="${STRIX_GUARD_ALLOWLIST_DIR:-$DIR/allowlist}"
   533	preflight_secretos() {
   534	  # nombre: el de SALIDA (workdir, informe). nombre_allowlist: el del repo
   535	  # (basename), con el que se indexan las allowlists del operador.
   536	  local nombre="$1" nombre_allowlist="$2"; shift 2
   537	  local destino="$SALIDA/.$nombre-secretos-preflight.txt"
   538	  local bin
   539	
   540	  PREFLIGHT_MOTIVO=""
   541	  if [[ -n "$GITLEAKS_BIN" ]]; then
   542	    bin="$GITLEAKS_BIN"
   543	  elif command -v gitleaks >/dev/null 2>&1; then
   544	    bin="$(command -v gitleaks)"
   545	  else
   546	    printf 'preflight de secretos: ABORTADO — gitleaks no disponible (no se declara limpio)\n' > "$destino"
   547	    chmod 600 "$destino"
   548	    PREFLIGHT_MOTIVO="gitleaks no disponible: no se puede declarar la copia limpia"
   549	    error "$PREFLIGHT_MOTIVO; no se escanea"
   550	    return 1
   551	  fi
   552	  if [[ ! -x "$bin" ]]; then
   553	    printf 'preflight de secretos: ABORTADO — %s no es ejecutable (no se declara limpio)\n' "$bin" > "$destino"
   554	    chmod 600 "$destino"
   555	    PREFLIGHT_MOTIVO="gitleaks no disponible ($bin): no se puede declarar la copia limpia"
   556	    error "$PREFLIGHT_MOTIVO; no se escanea"
   557	    return 1
   558	  fi
   559	
   560	  local sarif rc=0 obj version
   561	  # Las dos se declaran aqui (nivel de funcion): la cabecera las usa y el bucle
   562	  # las resuelve. Con `set -u`, usarlas antes de definirlas abortaba el script.
   563	  local allowlist_cfg="" allowlist_origen="(ninguna)"
   564	  sarif="$(mktemp)"; chmod 600 "$sarif"
   565	  version="$("$bin" version 2>/dev/null | head -1 || true)"
   566	  {
   567	    printf 'preflight de secretos · copia %s · %s\n' "$nombre" "${version:-gitleaks}"
   568	    printf 'binario: %s · modo: --no-git --redact (el valor nunca se imprime)\n' "$bin"
   569	  } > "$destino"
   570	
   571	  for obj in "$@"; do
   572	    [[ -d "$obj" ]] || continue
   573	    local allowlist_path="$ALLOWLIST_DIR/${nombre_allowlist}.toml"
   574	    if [[ -e "$allowlist_path" ]]; then
   575	      if [[ ! -f "$allowlist_path" || ! -r "$allowlist_path" ]]; then
   576	        printf 'preflight de secretos: ABORTADO - allowlist del operador no legible: %s\n' \
   577	          "$allowlist_path" > "$destino"
   578	        chmod 600 "$destino"
   579	        PREFLIGHT_MOTIVO="allowlist del operador ilegible: $allowlist_path (fail closed)"
   580	        error "$PREFLIGHT_MOTIVO; no se escanea"
   581	        return 1
   582	      fi
   583	      allowlist_cfg="$allowlist_path"
   584	      allowlist_origen="$allowlist_path"
   585	    else
   586	      allowlist_cfg="$DEFAULTS_CFG"
   587	      allowlist_origen="(ninguna; defaults internos)"
   588	    fi
   589	    if [[ ! -r "$allowlist_cfg" ]]; then
   590	      PREFLIGHT_MOTIVO="no se puede cargar la allowlist: $allowlist_cfg (fail closed)"
   591	      error "$PREFLIGHT_MOTIVO; no se escanea"
   592	      return 1
   593	    fi
   594	    if [[ -n "$allowlist_cfg" && "$allowlist_cfg" != "$DEFAULTS_CFG" ]]; then
   595	      # La allowlist del operador TIENE que ser cargable por gitleaks.
   596	      # Si esta corrupta, abortamos con un motivo explicito: una allowlist
   597	      # rota no puede degenerar en "no hay secretos" (fail closed).
   598	      local probe probe_json
   599	      probe="$(mktemp)"; chmod 600 "$probe"
   600	      probe_json="$probe.json"
   601	      if ! "$bin" detect --no-git --source "$probe" --redact --no-banner -l error \
   602	           --config "$allowlist_cfg" --report-format json --report-path "$probe_json" \
   603	           >/dev/null 2>&1; then
   604	        printf 'preflight de secretos: ABORTADO - allowlist del operador no cargable: %s\n' \
   605	          "$allowlist_cfg" > "$destino"
   606	        chmod 600 "$destino"
   607	        PREFLIGHT_MOTIVO="allowlist del operador no cargable: $allowlist_cfg (fail closed)"
   608	        error "$PREFLIGHT_MOTIVO; no se escanea"
   609	        rm -f -- "$probe" "$probe_json"
   610	        return 1
   611	      fi
   612	      rm -f -- "$probe" "$probe_json"
   613	    fi
   614	    rc=0
   615	    "$bin" detect --no-git --source "$obj" --redact --no-banner -l error \
   616	      --report-format sarif --report-path "$sarif" --exit-code 2 \
   617	      --config "$allowlist_cfg" >/dev/null 2>&1 || rc=$?
   618	    if (( rc == 2 )); then
   619	      {
   620	        printf 'FUGA en %s\n' "$obj"
   621	        if [[ -s "$sarif" ]]; then
   622	          python3 - "$sarif" <<'PY'
   623	import json, sys
   624	try:
   625	    with open(sys.argv[1], encoding="utf-8") as fh:
   626	        doc = json.load(fh)
   627	except Exception:
   628	    doc = {}
   629	for run in doc.get("runs", []):
   630	    for res in run.get("results", []):
   631	        loc = (res.get("locations") or [{}])[0]
   632	        phys = loc.get("physicalLocation") or {}
   633	        uri = (phys.get("artifactLocation") or {}).get("uri", "?")
   634	        linea = (phys.get("region") or {}).get("startLine", "")
   635	        regla = res.get("ruleId", "")
   636	        print(f"  [{regla}] {uri}:{linea}")
   637	PY
   638	        fi
   639	        printf 'sin valores: el informe de gitleaks va redactado\n'
   640	      } >> "$destino"
   641	      rm -f -- "$sarif"
   642	      chmod 600 "$destino"
   643	      PREFLIGHT_MOTIVO="secretos detectados en la copia: no se envió nada al LLM"
   644	      error "$nombre: secretos detectados en la copia (no se envía nada al LLM). Detalle en $destino"
   645	      return 1
   646	    fi
   647	    if (( rc != 0 )); then
   648	      printf 'preflight incompleto: gitleaks devolvió %s sobre %s\n' "$rc" "$obj" >> "$destino"
   649	      rm -f -- "$sarif"
   650	      chmod 600 "$destino"
   651	      PREFLIGHT_MOTIVO="gitleaks falló (código $rc): no se puede declarar limpio"
   652	      error "$nombre: gitleaks falló (código $rc); no se puede declarar limpio, no se escanea"
   653	      return 1
   654	    fi
   655	  done
   656	
   657	  printf 'allowlist aplicada: %s\n' "$allowlist_origen" >> "$destino"
   658	  printf 'sin secretos detectados\n' >> "$destino"
   659	  rm -f -- "$sarif"
   660	  chmod 600 "$destino"
   661	  return 0
   662	}
   663	
   664	# --- escaneo de un repo ------------------------------------------------------
   665	# Uso: escanear <ruta-repo> <nombre-salida> [base-de-diff] [nombre-allowlist]
  1300	  fi
  1301	
  1302	  local repo dir_hooks
  1303	  for repo in "${repos[@]}"; do
  1304	    [[ -e "$repo/.git" ]] || { log "advertencia: $repo no es un repo git, se salta"; continue; }
  1305	    dir_hooks="$(git_limpio -C "$repo" rev-parse --git-path hooks)"
  1306	    [[ "$dir_hooks" != /* ]] && dir_hooks="$repo/$dir_hooks"
  1307	    mkdir -p "$dir_hooks"
  1308	
  1309	    # post-commit: escaneo del diff con Strix, NO bloqueante.
  1310	    local post="$dir_hooks/post-commit"
  1311	    if [[ ! -f "$post" ]] || ! grep -q 'STRIX_GUARD_HOOK_V1' "$post"; then
  1312	      if [[ -f "$post" ]]; then
  1313	        cp -a "$post" "$post.xeon-strix-original"
  1314	      fi
  1315	      cp -a "$DIR/hooks/post-commit" "$post"
  1316	      chmod +x "$post"
  1317	      echo "  post-commit -> $post"
  1318	    elif ! cmp -s "$DIR/hooks/post-commit" "$post"; then
  1319	      # ya es nuestro pero el template cambió: se actualiza en sitio
  1320	      cp -a "$DIR/hooks/post-commit" "$post"
  1321	      chmod +x "$post"
  1322	      echo "  post-commit (actualizado) -> $post"
  1323	    fi
  1324	
  1325	    # pre-push: gate rapido de secretos, bloqueante y sin LLM.
  1326	    local push="$dir_hooks/pre-push"
  1327	    local push_tpl
  1328	    push_tpl="$(cat <<'HOOK'
  1329	#!/usr/bin/env bash
  1330	# STRIX_GUARD_HOOK_V2
  1331	set -uo pipefail
  1332	
  1333	# --- 1) refs que se van a empujar -------------------------------------------
  1334	# git pasa por stdin una linea por ref: <local_ref> <local_sha> <remote_ref>
  1335	# <remote_sha>. La lectura NO puede perder refs: si se pierde, el gate
  1336	# escanearia solo HEAD y dejaria pasar un push con secretos (evasion
  1337	# silenciosa). Sin refs legibles NO se puede declarar limpio: se bloquea.
  1338	updates=""
  1339	if [[ ! -t 0 ]]; then
  1340	  updates="$(cat || true)"
  1341	fi
  1342	if [[ -z "${updates//[[:space:]]/}" ]]; then
  1343	  echo "strix-guard: no se pudo leer la lista de refs del push; no se declara limpio" >&2
  1344	  exit 1
  1345	fi
  1346	
  1347	# --- 2) hook previo del repo -------------------------------------------------
  1348	original="${BASH_SOURCE[0]}.xeon-strix-original"
  1349	if [[ -e "$original" ]]; then
  1350	  if [[ ! -x "$original" ]]; then
  1351	    echo "strix-guard: el hook previo existe pero no es ejecutable: $original; no se declara limpio" >&2
  1352	    exit 1
  1353	  fi
  1354	  printf '%s
  1355	' "$updates" | "$original" "$@"
  1356	  rc=$?
  1357	  if [[ $rc -ne 0 ]]; then
  1358	    exit $rc
  1359	  fi
  1360	fi
  1361	
  1362	# --- 3) activacion: opt-out explicito y auditado -----------------------------
  1363	# Por defecto el gate esta ACTIVO. Desactivarlo exige las DOS variables (modo
  1364	# + motivo) y deja rastro en stderr. Un valor invalido (typo) NO desactiva en
  1365	# silencio: bloquea.
  1366	activado="${STRIX_GUARD_HOOK_ACTIVADO:-1}"
  1367	case "$activado" in
  1368	  1|true|TRUE|on|ON|yes|YES)
  1369	    ;;
  1370	  0|false|FALSE|off|OFF|no|NO)
  1371	    if [[ -z "${STRIX_GUARD_MOTIVO:-}" ]]; then
  1372	      echo "strix-guard: STRIX_GUARD_HOOK_ACTIVADO=$activado sin STRIX_GUARD_MOTIVO; el gate no se desactiva asi" >&2
  1373	      exit 1
  1374	    fi
  1375	    echo "strix-guard: gate DESACTIVADO a proposito (motivo: ${STRIX_GUARD_MOTIVO})" >&2
  1376	    exit 0
  1377	    ;;
  1378	  *)
  1379	    echo "strix-guard: STRIX_GUARD_HOOK_ACTIVADO=$activado no es valido (usa 1 o 0); no se declara limpio" >&2
  1380	    exit 1
  1381	    ;;
  1382	esac
  1383	
  1384	# --- 4) el escaner debe existir y ser ejecutable -----------------------------
  1385	GUARD="${STRIX_GUARD_BIN:-$HOME/Dev/scripts/strix-guard/strix-guard}"
  1386	if [[ ! -x "$GUARD" ]]; then
  1387	  echo "strix-guard: el escaner no esta disponible o no es ejecutable: $GUARD; no se declara limpio" >&2
  1388	  exit 1
  1389	fi
  1390	
  1391	# --- 5) pin del escaner ------------------------------------------------------
  1392	# El hook es versionado en el repo, pero el escaner vive FUERA (ruta mutable).
  1393	# El pin (sha256, versionado junto al hook) ata el binario externo al commit
  1394	# revisado: si el escaner cambia, hay que actualizar el pin en el repo.
  1395	repo_raiz="$(env -u GIT_DIR -u GIT_WORK_TREE git rev-parse --show-toplevel 2>/dev/null || true)"
  1396	PIN="${STRIX_GUARD_PIN:-}"
  1397	if [[ -z "$PIN" ]]; then
  1398	  # El pin se escribe junto al hook (el instalador lo pone en el directorio
  1399	  # REAL de hooks) y ahi es donde el repo lo versiona. Buscarlo solo en
  1400	  # .githooks/ hacia que el pin no se encontrara en ningun repo SIN
  1401	  # core.hooksPath (94 de 133) y que TODO push se bloqueara.
  1402	  dir_hook="${BASH_SOURCE[0]%/*}"
  1403	  if [[ -r "$dir_hook/strix-guard.sha256" ]]; then
  1404	    PIN="$dir_hook/strix-guard.sha256"
  1405	  elif [[ -n "$repo_raiz" && -r "$repo_raiz/.githooks/strix-guard.sha256" ]]; then
  1406	    PIN="$repo_raiz/.githooks/strix-guard.sha256"
  1407	  fi
  1408	fi
  1409	if [[ -z "$PIN" || ! -r "$PIN" ]]; then
  1410	  echo "strix-guard: falta el pin del escaner (${PIN:-<sin ruta>}); no se declara limpio" >&2
  1411	  exit 1
  1412	fi
  1413	esperado="$(tr -d '[:space:]' < "$PIN" | head -1)"
  1414	real="$(sha256sum "$GUARD" 2>/dev/null | cut -d' ' -f1)"
  1415	if [[ -z "$real" || "$esperado" != "$real" ]]; then
  1416	  echo "strix-guard: el escaner no coincide con el pin ($PIN): esperado ${esperado:-<vacio>}, real ${real:-<sin hash>}; no se declara limpio" >&2
  1417	  exit 1
  1418	fi
  1419	
  1420	# --- 6) escaneo de TODAS las refs ---------------------------------------------
  1421	# Se escanea CADA ref que se empuja, no solo la primera: un push de varias
  1422	# refs con el secreto en la segunda no puede evadir el gate.
  1423	repo="${repo_raiz:-.}"
  1424	fallo=0
  1425	while read -r local_ref local_sha remote_ref remote_sha; do
  1426	  [[ -z "${local_sha:-}" ]] && continue
  1427	  if [[ "$local_sha" == "0000000000000000000000000000000000000000" ]]; then continue; fi
  1428	  if [[ -n "${remote_sha:-}" && "$remote_sha" != "0000000000000000000000000000000000000000" ]]; then
  1429	    rango="$remote_sha..$local_sha"
  1430	  else
  1431	    rango="$local_sha --not --remotes"
  1432	  fi
  1433	  if ! "$GUARD" secreto "$rango" "$repo"; then
  1434	    fallo=1
  1435	  fi
  1436	done <<< "$updates"
  1437	exit $fallo
  1438	HOOK
  1439	)"
  1440	    if [[ ! -f "$push" ]] || ! grep -qE 'STRIX_GUARD_HOOK_V[0-9]+' "$push"; then
  1441	      if [[ -f "$push" ]]; then
  1442	        cp -a "$push" "$push.xeon-strix-original"
  1443	      fi
  1444	      printf '%s\n' "$push_tpl" > "$push"
  1445	      chmod +x "$push"
  1446	      echo "  pre-push   -> $push"
  1447	    elif ! cmp -s <(printf '%s\n' "$push_tpl") "$push"; then
  1448	      printf '%s\n' "$push_tpl" > "$push"
  1449	      chmod +x "$push"
  1450	      echo "  pre-push (actualizado) -> $push"

 succeeded in 13ms:
     1	#!/usr/bin/env bats
     2	# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
     3	#
     4	# Gate de secretos de strix-guard: ALCANCE real del escaneo con gitleaks.
     5	#
     6	# Regresion de seguridad (falso negativo): `strix-guard secreto` sin rango
     7	# declaraba limpio un repo con secretos detectables. La causa era el ALCANCE:
     8	# se escaneaba solo el DIFF de un rango (HEAD~1..HEAD = el ultimo commit), de
     9	# modo que un secreto introducido en un commit ANTERIOR seguia en el repo (y en
    10	# lo que se empuja) pero no aparecia en ese diff. El oraculo
    11	# `gitleaks detect --source .` si lo ve: recorre el historial completo.
    12	#
    13	# Alcances que fija esta suite (tres modos, NO tres formatos):
    14	#   1) SIN rango  -> historial COMPLETO (mismo alcance que el oraculo).
    15	#   2) RANGO A..B -> semantica de push: solo el diff de ese rango.
    16	#   3) UNA REVISION suelta (sha suelto) -> solo ESE commit (--no-walk).
    17	#      El hook pre-push usa (3) cuando la rama es nueva: sin acotar, `git log
    18	#      <sha>` recorre todo el ancestraje y encuentra secretos YA PUBLICADOS
    19	#      (falso positivo bloqueante: .env.example de valores vacios).
    20	#
    21	# Fixtures 100% sinteticas: los "secretos" se construyen por concatenacion en
    22	# tiempo de ejecucion y nunca se imprime su valor (ni en logs, ni en informes,
    23	# ni en la salida de las pruebas). gitleaks los ve; el gate los redacta.
    24	bats_require_minimum_version 1.5.0
    25	
    26	RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
    27	SCRIPT="$RAIZ/strix-guard"
    28	
    29	# --- helpers -----------------------------------------------------------------
    30	
    31	# Aserciones negativas que SI fallan el test en cualquier posicion del cuerpo.
    32	no_contiene() { grep -q -- "$2" "$1" && return 1; return 0; }
    33	
    34	# Los 3 patrones son SINTETICOS y se arman por concatenacion: en este fichero
    35	# no aparece nunca un patron completo que gitleaks pueda marcar.
    36	patron_aws()   { printf 'AKIA%s' 'Q7X3M9PL2N4R8T5'; }
    37	patron_slack() { printf '%s%s' 'xox' 'b-2345678901-2345678901-abcdefghijklmnopqrstuvwx'; }
    38	
    39	escribir_patrones() {
    40	  local d="$1"
    41	  mkdir -p "$d/cfg"
    42	  {
    43	    printf 'AWS_ACCESS_KEY_ID=%s\n' "$(patron_aws)"
    44	    printf 'SLACK=%s\n' "$(patron_slack)"
    45	    printf -- '%s %s\n%s\n%s\n%s\n' '-----BEGIN RSA' 'PRIVATE KEY-----' \
    46	      'MIIBOgIBAAJBAKj34GkxFhD90vcNLYLInFEX6Ppy1tPf9Cnzj4p4WGeKLs1Pt8Qu' \
    47	      'KUpRKfFLfRYC9AIKjbJTWit+CqvjWYzvQwECAwEAAQ==' \
    48	      '-----END RSA PRIVATE KEY-----'
    49	  } > "$d/cfg/credenciales.txt"
    50	}
    51	
    52	# Repositorio git real, sin remoto. El patron entra en el commit c1 y el TIP
    53	# (c2) es limpio: es justo el caso que el gate no veía.
    54	repo_patron_fuera_del_tip() {
    55	  local d="$BATS_TEST_TMPDIR/repo-$1"
    56	  mkdir -p "$d"
    57	  git -C "$d" init -q -b main
    58	  git -C "$d" config user.email "prueba@example.com"
    59	  git -C "$d" config user.name "Prueba"
    60	  printf 'v0\n' > "$d/base.txt"
    61	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
    62	  escribir_patrones "$d"
    63	  git -C "$d" add -A; git -C "$d" commit -qm "c1: configuracion"
    64	  printf 'documentacion\n' > "$d/README.md"
    65	  git -C "$d" add -A; git -C "$d" commit -qm "c2: documentacion"
    66	  echo "$d"
    67	}
    68	
    69	# Rama NUEVA: lo publicado queda en refs/remotes/origin/main y la rama local
    70	# tiene 3 commits encima, con el patron en el INTERMEDIO (no en el tip).
    71	# Es el caso que el rango viejo (solo el sha, con --no-walk) NO veia: el
    72	# patron se colaba en el push porque solo miraba el commit tip.
    73	repo_rama_nueva_patron_intermedio() {
    74	  local d="$BATS_TEST_TMPDIR/repo-$1"
    75	  mkdir -p "$d"
    76	  git -C "$d" init -q -b main
    77	  git -C "$d" config user.email "prueba@example.com"
    78	  git -C "$d" config user.name "Prueba"
    79	  printf 'v0\n' > "$d/base.txt"
    80	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
    81	  # lo que ya esta publicado en el remoto
    82	  git -C "$d" update-ref refs/remotes/origin/main "$(git -C "$d" rev-parse HEAD)"
    83	  git -C "$d" checkout -q -b feature
    84	  printf 'v1\n' > "$d/cambio1.txt"
    85	  git -C "$d" add -A; git -C "$d" commit -qm "c1"
    86	  escribir_patrones "$d"
    87	  git -C "$d" add -A; git -C "$d" commit -qm "c2: configuracion"
    88	  printf 'documentacion\n' > "$d/README.md"
    89	  git -C "$d" add -A; git -C "$d" commit -qm "c3: documentacion"
    90	  echo "$d"
    91	}
    92	
    93	# Repositorio git real, sin remoto, sin ningun patron detectable.
    94	repo_limpio() {
    95	  local d="$BATS_TEST_TMPDIR/repo-$1"
    96	  mkdir -p "$d"
    97	  git -C "$d" init -q -b main
    98	  git -C "$d" config user.email "prueba@example.com"
    99	  git -C "$d" config user.name "Prueba"
   100	  printf 'sin secretos aqui\n' > "$d/app.php"
   101	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
   102	  printf 'otra cosa\n' > "$d/otro.txt"
   103	  git -C "$d" add -A; git -C "$d" commit -qm "c1"
   104	  echo "$d"
   105	}
   106	
   107	# .env.example con VALORES VACIOS: es lo que gitleaks marca como generic-api-key
   108	# y lo que bloqueo (en falso positivo) el push de plataforma-graneros. El
   109	# hallazgo es PREEXISTENTE (commit c1) y el commit que se empuja esta limpio.
   110	repo_env_example_vacio() {
   111	  local d="$BATS_TEST_TMPDIR/repo-$1"
   112	  mkdir -p "$d"
   113	  git -C "$d" init -q -b main
   114	  git -C "$d" config user.email "prueba@example.com"
   115	  git -C "$d" config user.name "Prueba"
   116	  printf 'v0\n' > "$d/base.txt"
   117	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
   118	  printf 'N8N_PASSWORD=\nN8N_ENCRYPTION_KEY=\n' > "$d/.env.example"
   119	  git -C "$d" add -A; git -C "$d" commit -qm "c1: env example"
   120	  printf 'documentacion\n' > "$d/README.md"
   121	  git -C "$d" add -A; git -C "$d" commit -qm "c2: documentacion"
   122	  echo "$d"
   123	}
   124	
   125	# Igual que el anterior, pero el commit que se empuja (el TIP) trae un secreto
   126	# NUEVO: ese si se tiene que bloquear.
   127	repo_env_example_vacio_con_secreto_nuevo() {
   128	  local d="$BATS_TEST_TMPDIR/repo-$1"
   129	  mkdir -p "$d"
   130	  git -C "$d" init -q -b main
   131	  git -C "$d" config user.email "prueba@example.com"
   132	  git -C "$d" config user.name "Prueba"
   133	  printf 'v0\n' > "$d/base.txt"
   134	  git -C "$d" add -A; git -C "$d" commit -qm "c0"
   135	  printf 'N8N_PASSWORD=\nN8N_ENCRYPTION_KEY=\n' > "$d/.env.example"
   136	  git -C "$d" add -A; git -C "$d" commit -qm "c1: env example"
   137	  escribir_patrones "$d"
   138	  git -C "$d" add -A; git -C "$d" commit -qm "c2: configuracion"
   139	  echo "$d"
   140	}
   141	
   142	# Cuenta los hallazgos de un informe JSON de gitleaks (solo el numero).
   143	hallazgos_json() {
   144	  python3 - "$1" <<'PY'
   145	import json, sys
   146	try:
   147	    with open(sys.argv[1], encoding="utf-8") as fh:
   148	        doc = json.load(fh)
   149	except Exception:
   150	    print(0); raise SystemExit(0)
   151	if isinstance(doc, list):
   152	    print(len(doc))
   153	else:
   154	    print(sum(len(r.get("results", [])) for r in doc.get("runs", [])))
   155	PY
   156	}
   157	
   158	# Informe que escribe el gate para un repo (solo cuenta hallazgos: nunca el valor).
   159	informe_del_gate() {
   160	  local nombre; nombre="$(basename "$1")"
   161	  find "$STRIX_GUARD_DEV/informes/strix-guard" -maxdepth 2 -type f \
   162	       -name "$nombre-secretos.txt" 2>/dev/null | sort | tail -1
   163	}
   164	
   165	hallazgos_informe() {
   166	  local f="$1"
   167	  [[ -f "$f" ]] || { printf '0\n'; return 0; }
   168	  grep -c '^  \[' "$f" 2>/dev/null || printf '0\n'
   169	}
   170	
   171	setup() {
   172	  export HOME="$BATS_TEST_TMPDIR/home"
   173	  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"
   174	  mkdir -p "$HOME/Dev" "$HOME/.config/minimax"
   175	  printf 'clave-de-prueba-no-real\n' > "$HOME/.config/minimax/api-key"
   176	
   177	  export STRIX_GUARD_DEV="$HOME/Dev"
   178	  export STRIX_GUARD_WORK="$BATS_TEST_TMPDIR/work"
   179	  export STRIX_GUARD_API_KEY_FILE="$HOME/.config/minimax/api-key"
   180	  export STRIX_GUARD_CONFIG="$RAIZ/config/strix-minimax.json"
   181	  export STRIX_GUARD_INSTRUCCIONES="$RAIZ/instrucciones-strix.md"
   182	  export STRIX_GUARD_REPOS="$BATS_TEST_TMPDIR/repos.txt"
   183	  printf '%s\n' '# repos vacio' > "$STRIX_GUARD_REPOS"
   184	  unset STRIX_GUARD_GITLEAKS_BIN STRIX_GUARD_FALLO_ABIERTO
   185	
   186	  # El gate valida al arrancar que el binario de strix existe: aqui solo hace
   187	  # falta que sea ejecutable (este comando no llama al LLM).
   188	  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
   189	  printf '#!/usr/bin/env bash\nexit 0\n' > "$B/strix"
   190	  chmod +x "$B/strix"
   191	  export STRIX_GUARD_STRIX_BIN="$B/strix"
   192	}
   193	
   194	# --- 1) SIN RANGO: historial completo (falso negativo cerrado) ----------------
   195	
   196	@test "secreto: sin rango bloquea un patron que no esta en el ultimo commit" {
   197	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   198	  d="$(repo_patron_fuera_del_tip fuera-del-tip)"
   199	  run --separate-stderr "$SCRIPT" secreto "" "$d"
   200	  [ "$status" -eq 2 ]
   201	  [[ "$stderr" == *"secretos detectados"* ]]
   202	}
   203	
   204	@test "secreto: sin rango ve los 3 patrones del commit ANTERIOR" {
   205	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   206	  d="$(repo_patron_fuera_del_tip los-tres)"
   207	  run --separate-stderr "$SCRIPT" secreto "" "$d"
   208	  [ "$status" -eq 2 ]
   209	  [ "$(hallazgos_informe "$(informe_del_gate "$d")")" -eq 3 ]
   210	}
   211	
   212	@test "secreto: sin rango tiene el MISMO alcance que el oraculo de gitleaks" {
   213	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   214	  d="$(repo_patron_fuera_del_tip paridad)"
   215	  rep="$BATS_TEST_TMPDIR/oraculo.json"
   216	
   217	  # ORACULO: gitleaks sobre el repo, sin narrowing.
   218	  ( cd "$d" && gitleaks detect --source . --no-banner --redact \
   219	      --report-format json --report-path "$rep" ) >/dev/null 2>&1 || true
   220	  n_oraculo="$(hallazgos_json "$rep")"
   221	  [ "$n_oraculo" -gt 0 ]
   222	
   223	  # El gate, sin rango, tiene que ver lo mismo.
   224	  run --separate-stderr "$SCRIPT" secreto "" "$d"
   225	  [ "$status" -eq 2 ]
   226	  [ "$(hallazgos_informe "$(informe_del_gate "$d")")" -eq "$n_oraculo" ]
   227	}
   228	
   229	@test "secreto: el valor detectado nunca sale en la salida ni en el informe" {
   230	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   231	  d="$(repo_patron_fuera_del_tip sin-valor)"
   232	  run --separate-stderr "$SCRIPT" secreto "" "$d"
   233	  [ "$status" -eq 2 ]
   234	  no_contiene "$output" "$(patron_aws)"
   235	  no_contiene "$output" "$(patron_slack)"
   236	  no_contiene "$output" "BEGIN RSA PRIVATE KEY"
   237	  informe="$(informe_del_gate "$d")"
   238	  [[ -f "$informe" ]] || return 1
   239	  no_contiene "$(cat "$informe")" "$(patron_aws)"
   240	  no_contiene "$(cat "$informe")" "$(patron_slack)"
   241	}
   242	
   243	# --- 2) un repo limpio tiene que pasar siempre --------------------------------
   244	
   245	@test "secreto: un repo limpio sin rango devuelve 0 (no bloquea en falso positivo)" {
   246	  d="$(repo_limpio limpio)"
   247	  run --separate-stderr "$SCRIPT" secreto "" "$d"
   248	  [ "$status" -eq 0 ]
   249	}
   250	
   251	@test "secreto: un repo limpio con rango explicito devuelve 0" {
   252	  d="$(repo_limpio limpio-rango)"
   253	  run --separate-stderr "$SCRIPT" secreto "HEAD~1..HEAD" "$d"
   254	  [ "$status" -eq 0 ]
   255	}
   256	
   257	# --- 3) RANGO explicito: semantica de push (la usa el hook pre-push) ----------
   258	
   259	@test "secreto: con rango explicito solo mira el diff de ese rango" {
   260	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   261	  d="$(repo_patron_fuera_del_tip rango)"
   262	  # El patron esta en c1 y el tip (c2) es limpio: el diff HEAD~1..HEAD no lo
   263	  # contiene. Es la semantica de push que usa el hook pre-push: los secretos
   264	  # ya publicados no bloquean un push nuevo (los bloquea la rotacion).
   265	  run --separate-stderr "$SCRIPT" secreto "HEAD~1..HEAD" "$d"
   266	  [ "$status" -eq 0 ]
   267	}
   268	
   269	@test "secreto: con rango explicito que SI contiene el patron bloquea" {
   270	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   271	  d="$(repo_patron_fuera_del_tip rango-dentro)"
   272	  run --separate-stderr "$SCRIPT" secreto "HEAD~2..HEAD" "$d"
   273	  [ "$status" -eq 2 ]
   274	  [[ "$stderr" == *"secretos detectados"* ]]
   275	}
   276	
   277	# --- 4) SHA SUELTO: rama nueva sin remoto (falso positivo cerrado) -----------
   278	
   279	@test "secreto: sha suelto NO bloquea por un .env.example preexistente de valores vacios" {
   280	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   281	  d="$(repo_env_example_vacio env-vacio)"
   282	  sha="$(git -C "$d" rev-parse HEAD)"
   283	  # El hallazgo (generic-api-key en .env.example) es PREEXISTENTE: esta en c1,
   284	  # que ya es ancestro del commit que se empuja. El push es limpio.
   285	  run --separate-stderr "$SCRIPT" secreto "$sha" "$d"
   286	  [ "$status" -eq 0 ]
   287	}
   288	
   289	@test "secreto: sha suelto SI bloquea un secreto nuevo en el commit que se empuja" {
   290	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   291	  d="$(repo_env_example_vacio_con_secreto_nuevo env-vacio-nuevo)"
   292	  sha="$(git -C "$d" rev-parse HEAD)"
   293	  run --separate-stderr "$SCRIPT" secreto "$sha" "$d"
   294	  [ "$status" -eq 2 ]
   295	  [[ "$stderr" == *"secretos detectados"* ]]
   296	}
   297	
   298	# REGRESION DE SEGURIDAD: con la rama nueva, el rango del hook pre-push es
   299	# "<sha> --not --remotes" (todos los commits NO publicados). Con el rango
   300	# viejo (solo el sha -> --no-walk) el gate miraba UN commit (el tip) y un

 succeeded in 19ms:
?? .superpowers/minimax/allowlist-portafolio-backend/
5d9961e fix(gate): excluye artefactos de build, pospone por cuota y cubre los commits no publicados

exec
/bin/bash -lc "nl -ba strix-guard/strix-guard | sed -n '650,820p;1450,1510p'; rg -n \"return 3|exit 3|PREFLIGHT_MOTIVO|preflight_secretos\" strix-guard/strix-guard" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
   650	      chmod 600 "$destino"
   651	      PREFLIGHT_MOTIVO="gitleaks falló (código $rc): no se puede declarar limpio"
   652	      error "$nombre: gitleaks falló (código $rc); no se puede declarar limpio, no se escanea"
   653	      return 1
   654	    fi
   655	  done
   656	
   657	  printf 'allowlist aplicada: %s\n' "$allowlist_origen" >> "$destino"
   658	  printf 'sin secretos detectados\n' >> "$destino"
   659	  rm -f -- "$sarif"
   660	  chmod 600 "$destino"
   661	  return 0
   662	}
   663	
   664	# --- escaneo de un repo ------------------------------------------------------
   665	# Uso: escanear <ruta-repo> <nombre-salida> [base-de-diff] [nombre-allowlist]
   666	# El nombre-allowlist es el BASENAME del repo: es como se indexan las
   667	# allowlists del operador (secretos-graneros.toml). Si no se pasa, se usa el
   668	# nombre de salida.
   669	# Imprime por stdout la ruta del informe. Exit: 0 sin hallazgos · 2 bloqueante ·
   670	# 1 setup · 3 incompleto.
   671	# Cuota del LLM: el log del escaneo NO es de confianza (puede citar el repo
   672	# o la salida del agente). Solo vale el panel del propio cliente LLM de Strix,
   673	# que es lo primero que imprime el proceso: dentro de las 12 primeras lineas no
   674	# vacias, anclado al borde del panel.
   675	es_cuota_llm() {
   676	  local log="$1" cab=0 l
   677	  while IFS= read -r l; do
   678	    if (( cab == 0 )); then
   679	      [[ "$l" =~ ^(│|\|)[[:space:]]+LLM\ CONNECTION\ FAILED[[:space:]]*(│|\|)?[[:space:]]*$ ]] && cab=1
   680	    elif [[ "$l" =~ ^(│|\|)[[:space:]]+(Error:\ )?.*(Error\ code:\ (429|402)|rate_limit_error|usage\ limit|insufficient_quota) ]]; then
   681	      return 0
   682	    fi
   683	  done < <(grep -v '^[[:space:]]*$' "$log" 2>/dev/null | head -n 12)
   684	  return 1
   685	}
   686	
   687	escanear() {
   688	  local src="$1" nombre="$2" base="${3:-}"
   689	  # En un `local` aparte: en el mismo, el default no ve el valor recien
   690	  # declarado (shellcheck SC2318).
   691	  local nombre_allowlist="${4:-$nombre}"
   692	  local work="${WORK%/}/$nombre"
   693	  local log_f="$SALIDA/.$nombre.log"
   694	  local informe="$SALIDA/$nombre.md"
   695	  local json_f="$SALIDA/$nombre.json"
   696	  local rc=0 base_sha=""
   697	
   698	  MOTIVO=""
   699	  COLA_LOG=""
   700	  if [[ ! -e "$src" ]]; then error "$src no existe"; MOTIVO="el repo no existe"; return 1; fi
   701	
   702	  # Un escaneo por vez: el LLM es caro y dos escaneos solapados no aportan nada.
   703	  local fd
   704	  exec {fd}>"$LOCK"
   705	  if ! flock -n "$fd"; then
   706	    exec {fd}>&-
   707	    error "$nombre: ya hay otro escaneo de strix-guard corriendo"
   708	    MOTIVO="ya hay otro escaneo corriendo"
   709	    return 3
   710	  fi
   711	
   712	  # El alcance diff se resuelve ANTES de copiar nada: si la base no existe en el
   713	  # repo original no hay diff honesto que calcular, y no se degrada en silencio a
   714	  # un escaneo completo (eso sería auditar otra cosa y decirlo como si fuera la
   715	  # que se pidió).
   716	  if [[ -n "$base" ]]; then
   717	    if ! git_limpio -C "$src" rev-parse --git-dir >/dev/null 2>&1; then
   718	      error "$nombre: el modo diff necesita un repo git y '$src' no lo es; no se degrada a escaneo completo"
   719	      MOTIVO="el modo diff necesita un repo git"
   720	      exec {fd}>&-
   721	      return 3
   722	    fi
   723	    base_sha="$(git_limpio -C "$src" rev-parse --verify --quiet "${base}^{commit}" 2>/dev/null || true)"
   724	    if [[ -z "$base_sha" ]]; then
   725	      error "$nombre: no se pudo resolver la base '$base' en $src; no se degrada a escaneo completo"
   726	      MOTIVO="la base '$base' no existe en el repo"
   727	      exec {fd}>&-
   728	      return 3
   729	    fi
   730	  fi
   731	
   732	  if ! preparar_workdir "$work"; then
   733	    MOTIVO="el workdir está ocupado o no es seguro reutilizarlo"
   734	    exec {fd}>&-
   735	    return 3
   736	  fi
   737	
   738	  if ! copiar_aislado "$src" "$work"; then
   739	    error "$nombre: no se pudo copiar el repo de forma completa; no se escanea"
   740	    MOTIVO="no se pudo copiar el repo de forma completa"
   741	    exec {fd}>&-
   742	    return 3
   743	  fi
   744	
   745	  local -a extra=(--scope-mode full)
   746	  if [[ -n "$base" ]]; then
   747	    local base_tmp base_local
   748	    base_tmp="$(mktemp -d)"; chmod 700 "$base_tmp"
   749	    base_local=""
   750	    if ! materializar_base "$src" "$base_sha" "$base_tmp"; then
   751	      error "$nombre: no se pudo reconstruir el árbol de la base '$base'; no se escanea"
   752	      rm -rf -- "${base_tmp:?}"
   753	      MOTIVO="no se pudo reconstruir el árbol de la base"
   754	      exec {fd}>&-
   755	      return 3
   756	    fi
   757	    if ! base_local="$(construir_repo_minimo "$work" "$src" "$base_tmp")"; then
   758	      error "$nombre: no se pudo preparar el repo mínimo para el diff; no se escanea"
   759	      rm -rf -- "${base_tmp:?}"
   760	      MOTIVO="no se pudo preparar el repo mínimo del diff"
   761	      exec {fd}>&-
   762	      return 3
   763	    fi
   764	    extra=(--scope-mode diff --diff-base "$base_local")
   765	  fi
   766	
   767	  # Preflight de secretos ANTES de tocar la API key o el modelo. Cubre la copia
   768	  # del working tree y, en modo diff, también el árbol de la base: un secreto
   769	  # que ya se borró del working tree pero sigue en la base también está en el
   770	  # sandbox que verá el modelo.
   771	  local -a a_examinar=("$work")
   772	  [[ -n "$base" ]] && a_examinar+=("$base_tmp")
   773	  if ! preflight_secretos "$nombre" "$nombre_allowlist" "${a_examinar[@]}"; then
   774	    [[ -n "$base" ]] && rm -rf -- "${base_tmp:?}"
   775	    MOTIVO="${PREFLIGHT_MOTIVO:-el preflight de secretos bloqueó el escaneo}"
   776	    exec {fd}>&-
   777	    return 3
   778	  fi
   779	  [[ -n "$base" ]] && rm -rf -- "${base_tmp:?}"
   780	
   781	  log "escaneando $nombre (modo $MODO, turnos máx $TURNOS, timeout $TIEMPO)"
   782	  preparar_config
   783	  # El escaneo corre con un HOME AISLADO: el agente no debe poder leer los
   784	  # almacenes de credenciales del usuario (~/.config/gh, ~/.config/composer,
   785	  # ~/.aws, ~/.ssh...). La clave del modelo ya viaja por el ENTORNO
   786	  # (STRIX_LLM/LLM_API_BASE/LLM_API_KEY), asi que no necesita el HOME real.
   787	  local home_aislado="$work/.home"
   788	  mkdir -p "$home_aislado"; chmod 700 "$home_aislado"
   789	  # El escaneo NO hereda GIT_DIR/GIT_WORK_TREE/GIT_INDEX_FILE: dentro de un
   790	  # hook apuntan al repo original, y el agente (o el git que usa) acabaria
   791	  # operando sobre el repo ajeno en vez del repo minimo del sandbox.
   792	  (cd "$work" && \
   793	    env -u GIT_DIR -u GIT_WORK_TREE -u GIT_INDEX_FILE \
   794	    HOME="$home_aislado" \
   795	    XDG_CONFIG_HOME="$home_aislado/.config" \
   796	    XDG_DATA_HOME="$home_aislado/.local/share" \
   797	    XDG_CACHE_HOME="$home_aislado/.cache" \
   798	    XDG_STATE_HOME="$home_aislado/.local/state" \
   799	    timeout --kill-after=2m "$TIEMPO" "$STRIX_BIN" \
   800	      -n -t . -m "$MODO" "${extra[@]}" \
   801	      --config "$CFG_TMP" \
   802	      --instruction-file "$INSTRUCCIONES" \
   803	      --max-budget "$PRESUPUESTO" \
   804	      --max-turns "$TURNOS") >"$log_f" 2>&1 || rc=$?
   805	  limpiar_config
   806	  chmod 600 "$log_f" 2>/dev/null || true
   807	
   808	  local run="" candidato
   809	  for candidato in "$work"/strix_runs/*/; do
   810	    if [[ -d "$candidato" && ( -z "$run" || "$candidato" -nt "$run" ) ]]; then
   811	      run="$candidato"
   812	    fi
   813	  done
   814	  if [[ -z "$run" ]]; then
   815	    if [[ -r "$log_f" ]] && es_cuota_llm "$log_f"; then
   816	      error "$nombre: pospuesto por cuota (LLM sin saldo); reintentar cuando haya saldo (código $rc)"
   817	      MOTIVO="pospuesto por cuota (LLM sin saldo)"
   818	      exec {fd}>&-
   819	      return 4
   820	    fi
  1450	      echo "  pre-push (actualizado) -> $push"
  1451	    fi
  1452	
  1453	    # PIN DEL ESCANER (sha256). El wrapper versionado lo lee y exige que el
  1454	    # binario externo siga siendo el reviewed: cambiar el escaner obliga a
  1455	    # actualizar el pin en el repo, en un commit revisable. Sin este bloque el
  1456	    # wrapper V2 bloquearia todos los pushes (no encuentra pin).
  1457	    local pin_file="$dir_hooks/strix-guard.sha256"
  1458	    if [[ -x "$DIR/strix-guard" ]]; then
  1459	      sha256sum "$DIR/strix-guard" | cut -d' ' -f1 > "$pin_file"
  1460	      chmod 644 "$pin_file"
  1461	      echo "  pin        -> $pin_file"
  1462	    fi
  1463	
  1464	
  1465	    # Ocultar los ficheros no versionados para no ensuciar `git status`.
  1466	    # Solo aplica si el directorio de hooks está DENTRO del working tree
  1467	    # (core.hooksPath relativo): en .git/hooks nada está versionado nunca.
  1468	    local archivo_exclude
  1469	    archivo_exclude="$(git_limpio -C "$repo" rev-parse --git-path info/exclude)"
  1470	    [[ "$archivo_exclude" != /* ]] && archivo_exclude="$repo/$archivo_exclude"
  1471	    if [[ "$dir_hooks" == "$repo/"* && "$dir_hooks" != "$repo/.git/"* ]]; then
  1472	      local rel_hooks="${dir_hooks#"$repo"/}"
  1473	      mkdir -p "$(dirname "$archivo_exclude")"
  1474	      touch "$archivo_exclude"
  1475	      # los patrones se anclan al root del repo: /<dir-hooks>/post-commit
  1476	      for patron in "/$rel_hooks/post-commit" "/$rel_hooks/pre-push.xeon-strix-original" '*.xeon-strix-original'; do
  1477	        grep -qxF "$patron" "$archivo_exclude" || printf '%s\n' "$patron" >> "$archivo_exclude"
  1478	      done
  1479	    fi
  1480	  done
  1481	}
  1482	
  1483	verificar_llm
  1484	
  1485	case "${1:-}" in
  1486	  repo)         shift; cmd_repo "$@" ;;
  1487	  diff)         shift; cmd_diff "$@" ;;
  1488	  limpiar-work) shift; cmd_limpiar_work "$@" ;;
  1489	  rotacion)     shift; cmd_rotacion ;;
  1490	  secreto)      shift; cmd_secreto "$@" ;;
  1491	  instalar-hook) shift; cmd_instalar_hook "$@" ;;
  1492	  *) echo "uso: strix-guard {repo <ruta> | diff <ruta> [base] | rotacion | secreto [rango] [repo] | limpiar-work <nombre> | instalar-hook [repo...]}" >&2; exit 1 ;;
  1493	esac
89:PREFLIGHT_MOTIVO=""
219:  # exit 3 ("artefactos de un scan de origen desconocido"): el gate NO podia
266:  # preflight (exit 3, 0 repos escaneados) por el bundle compilado de
284:  # escaneo del repo entero (exit 3). Si el .env esta VERSIONADO se copia: el
533:preflight_secretos() {
540:  PREFLIGHT_MOTIVO=""
548:    PREFLIGHT_MOTIVO="gitleaks no disponible: no se puede declarar la copia limpia"
549:    error "$PREFLIGHT_MOTIVO; no se escanea"
555:    PREFLIGHT_MOTIVO="gitleaks no disponible ($bin): no se puede declarar la copia limpia"
556:    error "$PREFLIGHT_MOTIVO; no se escanea"
579:        PREFLIGHT_MOTIVO="allowlist del operador ilegible: $allowlist_path (fail closed)"
580:        error "$PREFLIGHT_MOTIVO; no se escanea"
590:      PREFLIGHT_MOTIVO="no se puede cargar la allowlist: $allowlist_cfg (fail closed)"
591:      error "$PREFLIGHT_MOTIVO; no se escanea"
607:        PREFLIGHT_MOTIVO="allowlist del operador no cargable: $allowlist_cfg (fail closed)"
608:        error "$PREFLIGHT_MOTIVO; no se escanea"
643:      PREFLIGHT_MOTIVO="secretos detectados en la copia: no se envió nada al LLM"
651:      PREFLIGHT_MOTIVO="gitleaks falló (código $rc): no se puede declarar limpio"
709:    return 3
721:      return 3
728:      return 3
735:    return 3
742:    return 3
755:      return 3
762:      return 3
773:  if ! preflight_secretos "$nombre" "$nombre_allowlist" "${a_examinar[@]}"; then
775:    MOTIVO="${PREFLIGHT_MOTIVO:-el preflight de secretos bloqueó el escaneo}"
777:    return 3
826:    return 3
837:    return 3
874:        return 3
884:    return 3
943:    return 3
947:    return 3
958:      return 3
967:    [[ "$intento" -lt 60 ]] || { error "no se pudo elegir un nombre de cuarentena"; return 3; }
971:    return 3

exec
/bin/bash -lc "git ls-files | rg '("'^|/)('"\\.githooks/pre-push|allowlist/README\\.md|tests/preflight-allowlist\\.bats)"'$|'"\\.claude/skills/laravel-best-practices/rules/config\\.md|\\.agents/skills/laravel-best-practices/rules/config\\.md|tests/Feature/EscaladaDeRolesTest\\.php|composer\\.lock"'$'"' || true; for p in .githooks/pre-push allowlist/README.md .claude/skills/laravel-best-practices/rules/config.md .agents/skills/laravel-best-practices/rules/config.md tests/Feature/EscaladaDeRolesTest.php composer.lock; do if [ -e \""'$p" ]; then printf '"'%s exists\\n' \""'$p"; else printf '"'%s missing\\n' \""'$p"; fi; done' in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
exec
/bin/bash -lc "command -v gitleaks || true; if command -v gitleaks >/dev/null 2>&1; then gitleaks version; fi; nl -ba strix-guard/lib/gitleaks-defaults.toml | sed -n '1,220p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
exec
/bin/bash -lc "rg -n \"preflight-allowlist|verificar.sh|allowlist-portafolio|STRIX_GUARD_ALLOWLIST_DIR_REAL|git status --porcelain -- strix-guard|red-team-fuzzer|universal-pattern-detector\" -g '"'!**/.env*'"' -g '"'!**/auth.json'"' -g '"'!**/allowlist/**'"' ." in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 11ms:
strix-guard/allowlist/README.md
strix-guard/tests/preflight-allowlist.bats
.githooks/pre-push missing
allowlist/README.md missing
.claude/skills/laravel-best-practices/rules/config.md missing
.agents/skills/laravel-best-practices/rules/config.md missing
tests/Feature/EscaladaDeRolesTest.php missing
composer.lock missing

 succeeded in 21ms:
./strix-guard/tests/preflight-allowlist.bats:88:  # STRIX_GUARD_ALLOWLIST_DIR_REAL. El test solo LEE de ahi: la copia que usa
./strix-guard/tests/preflight-allowlist.bats:90:  ALLOWLIST_OPERADOR="${STRIX_GUARD_ALLOWLIST_DIR_REAL:-$RAIZ/allowlist}"
./strix-guard/verificacion/pre-vuelo.sh:18:#        - tests/preflight-allowlist.bats
./strix-guard/verificacion/pre-vuelo.sh:240:             "$STRIX_DIR/tests/preflight-allowlist.bats"; do

 succeeded in 488ms:
/home/cesar/.local/bin/gitleaks
8.30.1
     1	# Config de gitleaks "neutra" que hace que el gate SIEMPRE pase --config.
     2	# Sin este fichero, gitleaks auto-cargaría el .gitleaks.toml del repo
     3	# escaneado o del cwd (auto-exclusion prohibida). Con este fichero:
     4	#   1. El gate pasa --config y la auto-carga queda neutralizada.
     5	#   2. [extend] useDefault = true hace que se usen las reglas internas
     6	#      de gitleaks (mismas que sin --config).
     7	#
     8	# Los operadores pueden crear ALLOWLIST_DIR/<nombre-del-repo>.toml para
     9	# añadir reglas locales; ese fichero (si existe) toma precedencia.
    10	[extend]
    11	useDefault = true

exec
/bin/bash -lc "nl -ba strix-guard/allowlist/README.md | sed -n '1,280p'; nl -ba strix-guard/verificacion/pre-vuelo.sh | sed -n '200,270p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
     1	# Allowlists de secretos (operador)
     2	
     3	Este directorio contiene **allowlists de gitleaks que la decisión sobre
     4	excepciones la toma el operador**, fuera del repo. El preflight de secretos
     5	de `strix-guard` las lee desde aquí, NUNCA desde el `.gitleaks.toml` del repo
     6	escaneado ni del cwd (auto-exclusion prohibida: un repo no puede silenciar
     7	sus propios secretos).
     8	
     9	## Convención
    10	
    11	* Fichero: `<nombre>.toml`, donde `<nombre>` es el basename del repo que el
    12	  gate usa para nombrar los informes. Para `strix-guard repo <ruta>` es el
    13	  `basename` de `<ruta>`. Para la rotación `strix-guard rotacion` es
    14	  `<repos.txt entry>` con `/` reemplazado por `_` (ej.
    15	  `muni/web-graneros` → `muni_web-graneros.toml`).
    16	* Si el fichero existe: el gate invoca gitleaks con `--config <ese fichero>`.
    17	  Una allowlist rota o inválida hace que el preflight ABORTE (fail closed);
    18	  una allowlist rota nunca degenera en "sin secretos".
    19	* Si NO existe: el gate invoca gitleaks con `--no-config` y se aplican solo
    20	  las reglas internas de gitleaks, lo que también impide que se auto-cargue
    21	  el `.gitleaks.toml` del repo o del cwd.
    22	
    23	## Estructura del TOML
    24	
    25	El contenido es un fichero de configuración estándar de gitleaks v8. Lo más
    26	seguro es extender las reglas por defecto y declarar una allowlist que filtra
    27	solo los patrones que interesan:
    28	
    29	```toml
    30	title = "allowlist de prueba para el gate"
    31	
    32	[extend]
    33	useDefault = true           # mantén las reglas internas de gitleaks
    34	
    35	# Reglas locales del operador (recomendado: solo con alcance acotado).
    36	[[rules]]
    37	id          = "fixture-auth-json"
    38	description = "valor de prueba en auth.json de tests"
    39	regex       = '''\"github-oauth\"[^}]*token\":\s*\"fixture[^\"]*\"'''
    40	
    41	[allowlist]
    42	description = "ignora fixtures de test"
    43	regexTarget = "match"
    44	regexes = [
    45	  '''\"github-oauth\"[^}]*token\":\s*\"fixture[^\"]*\"''',
    46	]
    47	```
    48	
    49	`regexTarget` puede ser `"match"` (texto del hallazgo) o `"line"` (línea
    50	completa). Conviene usar `"match"` para minimizar el riesgo de sobredescartar.
    51	
    52	> **CORRECCIÓN (2026-10-22, medido con gitleaks 8.18.4): lo de arriba es
    53	> FALSO en la allowlist global.** `regexTarget` NO tiene efecto en el bloque
    54	> `[allowlist]` global: MEDIDO, con `regexTarget = "line"` y con
    55	> `regexTarget = "match"` el resultado es idéntico a no ponerlo. En 8.18.4
    56	> solo funciona en la allowlist **de una regla** (`[rules.allowlist]`, que es
    57	> como lo usa el propio config por defecto de gitleaks). Un `regexTarget`
    58	> puesto en la allowlist global se **ignora en silencio**: no da error, no
    59	> avisa y no hace lo que el operador cree.
    60	>
    61	> **Por tanto, en la allowlist global hay un solo criterio que funciona:
    62	> `regexes`, que se compara contra el VALOR EXACTO del hallazgo.** Y hay una
    63	> trampa que no es evidente (ver "La trampa de la UNIÓN" más abajo).
    64	
    65	## La trampa de la UNIÓN (`paths` + `regexes` en el mismo bloque)
    66	
    67	MEDIDO el 2026-10-22 con gitleaks 8.18.4: **dentro de un mismo bloque
    68	`[allowlist]`, gitleaks une los criterios con OR, no con AND.** Es decir, un
    69	`paths` basta para silenciar **todo** lo que cuelgue de esa ruta, con
    70	independencia de la regla y del valor:
    71	
    72	```toml
    73	[allowlist]
    74	paths   = ["tests/"]                        # <-- esto ya silencia tests/ ENTERO
    75	regexes = ['^un-valor-exacto$']             # <-- y el regex no protege nada
    76	```
    77	
    78	Prueba (con la clave de AWS de prueba plantada en `tests/`): con ese bloque,
    79	la clave **deja de detectarse**. Por eso:
    80	
    81	* **En la allowlist del operador, `paths = []` siempre.** El criterio es
    82	  siempre por **valor exacto**, anclado (`^valor$`).
    83	* Si alguna vez hay que exceptuar por ruta, no se hace con `paths`: se hace
    84	  con un criterio por valor.
    85	
    86	Dos trampas más, medidas el mismo día:
    87	
    88	* **`condition = "AND"` NO existe en gitleaks 8.18.4.** Se ignora en
    89	  silencio: el mismo bloque con y sin `condition` da el mismo resultado. Un
    90	  operador que lo escriba creyendo que acopla ruta y valor sigue con la
    91	  unión, y no se entera.
    92	* **No hay forma de acoplar ruta+regla.** Una `[[rules]]` local no sustituye
    93	  a la regla por defecto: la regla por defecto sigue disparando el hallazgo.
    94	  MEDIDO: la regla local y la de defecto saltan las dos.
    95	
    96	## Falsos positivos de la regla `generic-api-key` (asignación vacía)
    97	
    98	MEDIDO el 2026-10-22 en `muni/plataforma-graneros`: la regla `generic-api-key`
    99	de gitleaks 8.18.4 marca como secreto el **nombre de la variable siguiente**
   100	cuando una asignación está **vacía**:
   101	
   102	```
   103	N8N_PASSWORD=          <- valor VACIO: la regex empareja "PASSWORD=" y sigue
   104	N8N_ENCRYPTION_KEY=    <- se queda con esto (19 caracteres) y lo llama secreto
   105	```
   106	
   107	El valor capturado es `N8N_ENCRYPTION_KEY=`: el **nombre** de la variable, no
   108	una credencial. La clave de cifrado de n8n **no** está publicada (en
   109	`.env.example` su valor está vacío, en `docker-compose.n8n.yml` se interpola
   110	desde el `.env` local y `docs/N8N.md` dice "nunca en git").
   111	
   112	Criterio por valor que lo resuelve sin abrir un agujero:
   113	
   114	```toml
   115	[allowlist]
   116	paths = []
   117	regexes = [
   118	  '''^[A-Z][A-Z0-9]*(_[A-Z0-9]+)+=$''',   # nombre de variable en mayúsculas + '='
   119	]
   120	```
   121	
   122	Por qué ese patrón no puede tapar una credencial: exige que el valor sea
   123	**entero** un nombre de variable en mayúsculas con guion bajo y un `=` al
   124	final. Un secreto base64 no puede tener esa forma (el `=` de relleno solo
   125	aparece al final y el alfabeto base64 no tiene `_`), y un token de proveedor
   126	(AWS, GitHub, Square…) no es un nombre de variable. MEDIDO sobre copias
   127	aisladas: con este criterio se suprime **exactamente 1** hallazgo (el falso
   128	positivo) en `plataforma-graneros`, y **0** en `rrhh-graneros` y
   129	`seguridad-graneros`.
   130	
   131	> Contraste con lo que hacen los repos: su `.gitleaks.toml` propio (que el
   132	> gate **ignora** a propósito, porque un repo no puede silenciar sus propios
   133	> secretos) exceptúa por **ruta** (`tests/`, `docs/`, `.env.example`). Con
   134	> ese criterio, una clave real depositada en `tests/` no se vería. El gate no
   135	> lo aplica por eso.
   136	
   137	## Mantenimiento
   138	
   139	* Cualquier cambio entra por revisión (incluido el operador).
   140	* Los valores reales NUNCA se imprimen en logs ni en informes. El informe de
   141	  preflight (`~/.local/state/strix-guard/...` o
   142	  `~/Dev/informes/strix-guard/<fecha>/.<nombre>-secretos-preflight.txt`) solo
   143	  contiene la ruta del fichero aplicado y las reglas que se dispararon.
   144	* Si una allowlist empieza a bloquear envíos legítimos al LLM, se prefiere
   145	  refinar la regla a relajar la allowlist.
   146	
   147	
   148	---
   149	
   150	## Convencion REAL (medida el 2026-10-22)
   151	
   152	El codigo del gate (`strix-guard`, `preflight_secretos`/`escanear`) separa dos
   153	nombres:
   154	
   155	* **nombre de SALIDA** (`workdir`, nombre del informe): puede llevar la ruta
   156	  sustituida para desambiguar (`muni_rrhh-graneros`, `web-graneros-diff`).
   157	* **nombre de ALLOWLIST**: el **BASENAME del repo** (`rrhh-graneros`).
   158	
   159	La allowlist del operador se indexa **por basename**: `<basename>.toml`.
   160	Ejemplos: `web-graneros.toml`, `rrhh-graneros.toml`, `hefesto-portal.toml`.
   161	
   162	> Este parrafo CORRIGE lo que decia antes esta misma README (que la rotacion
   163	> usaba `muni_web-graneros.toml`). Era incorrecto: asi la rotacion no encontraba
   164	> ninguna allowlist y el gate bloqueaba repos que la allowlist deberia permitir.
   165	> Corregido en el commit `a83952a` con el test TDD "allowlist (f)".
   166	
   167	### Symlinks de compatibilidad
   168	
   169	Hay ademas symlinks `<prefijo>_<repo>.toml -> <repo>.toml` (13 en total).
   170	Son **inertes** con el codigo actual (que busca por basename) y se han dejado
   171	como red de seguridad por si el gate volviera a una version anterior. No
   172	contienen valores propios: apuntan al fichero con los valores. Si se borran, no
   173	se pierde nada.
   174	
   175	### Inventario (2026-10-22)
   176	
   177	| Fichero | Entradas | Procedencia |
   178	|---|---|---|
   179	| `control-acceso-graneros.toml` | 2 | verificadas por el operador |
   180	| `credenciales-graneros.toml` | 1 | verificadas por el operador |
   181	| `discapacidad-graneros.toml` | 4 | verificadas por el operador |
   182	| `dispositivos-graneros.toml` | 6 | verificadas por el operador |
   183	| `hefesto-portal.toml` | 9 | verificadas por el operador |
   184	| `laravel-muni-acceso.toml` | 1 | verificadas por el operador |
   185	| `licencias-graneros.toml` | 3 | verificadas por el operador |
   186	| `secretos-graneros.toml` | 2 | verificadas por el operador |
   187	| `seguridad-graneros.toml` | 6 | verificadas por el operador |
   188	| `web-graneros.toml` | 3 | verificadas por el operador |
   189	| `rrhh-graneros.toml` | 5 | 4 heredadas de allowlists ya verificadas + 1 fixture compartido del scaffold (**pendiente de revision**) |
   190	| `feria-graneros.toml` | 3 | heredadas de allowlists ya verificadas |
   191	| `plataforma-graneros.toml` | 1 | **CORREGIDO el 2026-10-22**: no estaba "vacia a proposito" por una credencial publicada, sino por un **falso positivo** de `generic-api-key` (asignacion vacia + nombre de la variable siguiente). La clave de n8n NO esta publicada. Criterio por valor: un nombre de variable en mayusculas + `=` |
   192	| `atencionvecino.toml` | 3 | valores de fixture que aparecen SOLO en `tests/` y `docs/` (verificado: ninguno aparece en codigo de runtime) |
   193	| `laravel-muni-ui.toml` | 1 | valor de un `wire:key` de Livewire en `demo/catalogo.html` (no es una credencial) |
   194	| `hefesto-pos.toml` | 2 | valores de fixture en `tests/odoo/` |
   195	
   196	### Por que `plataforma-graneros` estaba bloqueada (y por que NO era una credencial)
   197	
   198	La version anterior de esta allowlist decia que su unico candidato estaba
   199	"publicado" en `.env.example` y que allowlistearlo "silenciaria un
   200	CRITICO". **Era una lectura equivocada del hallazgo.** MEDIDO el 2026-10-22:
   201	
   202	* El hallazgo era `generic-api-key` en `.env.example` (lineas 56-58), con un
   203	  "secreto" de 19 caracteres cuyo sha256[:12] es `52cb945a6f58`.
   204	* Ese valor es literalmente `N8N_ENCRYPTION_KEY=`: el **nombre** de la
   205	  variable de la linea siguiente, capturado porque el valor de `N8N_PASSWORD=`
   206	  (linea 56) esta **vacio** y la regex de la regla cruza el salto de linea.
   207	* En `.env.example`, `N8N_ENCRYPTION_KEY=` esta **vacio** (placeholder). En
   208	  `docker-compose.n8n.yml` la clave se interpola desde el `.env` local
   209	  (`${N8N_ENCRYPTION_KEY}`) y `docs/N8N.md` dice explicitamente "nunca en
   210	  git". El `.env` local no versionado no se copia al sandbox.
   211	
   212	Consecuencia: la allowlist vacia no protegia nada; solo dejaba el repo
   213	bloqueado para siempre, y el repo se quedaba sin escanear.
   214	
   215	### Candidatas a borrado (medidas con la semantica real de gitleaks)
   216	
   217	Una entrada "tiene efecto" si su patron casa con el `Secret` de algun hallazgo
   218	de gitleaks (`re.search(patron, hallazgo.Secret)`), que es lo que hace gitleaks
   219	al aplicar la allowlist. Medido el 2026-10-22, entrada por entrada:
   220	
   221	| allowlist | sha12 (patron CRUDO) | len | suprime | veredicto |
   222	|---|---|---|---|---|
   223	| `dispositivos-graneros.toml` | `9c64bb743ad3` | 18 | 0 | **redundante** |
   224	| `dispositivos-graneros.toml` | `6b1ddf120c83` | 46 | 0 | **redundante** |
   225	| `hefesto-portal.toml` | `64d0ccc56b50` | 44 | 0 | **redundante** |
   226	
   227	Las demas entradas de esos dos ficheros si suprimen: en `dispositivos-graneros`
   228	las otras 4 cubren los 7 hallazgos del arbol (**0 hallazgos sin cubrir**), y en
   229	`hefesto-portal` las otras 8 cubren 14 de 16 del arbol y 14 de 15 del historial.
   230	Borrar estas 3 **no deja ningun hallazgo sin cobertura que antes estuviera
   231	cubierto**.
   232	
   233	> **Convencion de hash.** El `sha12` de una entrada es
   234	> `sha256(entrada_lITERAL)[:12]`, es decir de la entrada **cruda, con sus
   235	> anclajes `^` y `$`**. El hash del "cuerpo" (sin anclajes) es otro valor: por
   236	> ejemplo `64d0ccc56b50` (crudo, len 44) tiene cuerpo `26b7f9b54687` (len 42).
   237	> Comparar un hash con el otro produce falsos "no esta en el fichero".
   238	
   239	> **Aviso sobre `dispositivos-graneros`.** El modo HISTORIAL de ese repo **no
   240	> se puede medir**: gitleaks aborta con `fatal: bad object refs/remotes/origin/main`.
   241	> Su "0 efecto en historial" es vacio de hecho, no medido. Antes de dar por buena
   242	> la cobertura de historial de ese repo hay que arreglar la referencia rota
   243	> (`git update-ref -d refs/remotes/origin/main` y `git fetch --prune`).
   244	
   245	No se han borrado: el README de este directorio exige que "cualquier cambio
   246	entra por revision (incluido el operador)". El comando para hacerlo:
   247	
   248	```bash
   249	# tras la revision del operador, en el fichero correspondiente:
   250	#   eliminar la linea de la entrada y dejar el resto intacto
   251	```
   252	
   253	### Hallazgos que NINGUNA entrada cubre (2026-10-22)
   254	
   255	Medidos con la allowlist cargada, en `hefesto-portal`: 3 hallazgos del repo NO
   256	los cubre ninguna entrada. No son candidatos a borrado: son **huecos de
   257	cobertura**, y son los que bloquean un push de verdad.
   258	
   259	| modo | regla | fichero | linea | versionado | ignorado | valor |
   260	|---|---|---|---|---|---|---|
   261	| arbol | `generic-api-key` | `.superpowers/minimax/portal-sub-plan-b-isla-contabo/verificacion.txt` | 390 | no | si | len 14, sha12 `0bc7c24e460c` |
   262	| arbol | `square-access-token` | `storage/logs/laravel.log` | 43531 | no | si | len 37, sha12 `fe6c2f229bc2` |
   263	| historial | `generic-api-key` | `tests/Feature/Pagos/PaymentTest.php` | 98 | no | no | len 15, sha12 `e1c4c9dba4d5` (commit `07b03e15977e`) |
   264	
   265	Los dos del arbol estan en ficheros **no versionados y gitignorados**: el gate
   266	no los copia a su sandbox y no bloquean un push. El del historial **si esta en
   267	un commit** (`07b03e15977e`) y es el que puede saltar en un escaneo de
   268	historial o en un push de un rango que lo contenga.
   269	
   270	El `square-access-token` del log local merece atencion aparte: es un token de
   271	pago (Square) en texto plano dentro de `storage/logs/laravel.log`. No sale del
   272	disco, pero el log no lo redacta: rotarlo y vaciar ese log es decision del
   273	operador.
   274	
   275	### Cobertura del modo HISTORIAL (hook pre-push)
   276	
   277	Medido el 2026-10-22 con `gitleaks detect` **sin** `--no-git` (lo que usa el
   278	hook `pre-push`): 86 hallazgos sin allowlist -> 15 con allowlist -> **71
   279	suprimidos**. Las allowlists son necesarias en el historial tambien, no solo en
   280	el arbol de trabajo.
   200	  # fallo del gate).
   201	  BATS_BIN="$(command -v bats || true)"
   202	
   203	  correr_bats() {
   204	    local f="$1"
   205	    if [[ -z "$BATS_BIN" ]]; then
   206	      echo "    (bats no instalado -- suite saltada: $f)"
   207	      return 0
   208	    fi
   209	    # Aislamiento: las bats crean HOME temporal y usan stubs. Aun asi
   210	    # forzamos HOME a un directorio vacio para no leer API key real.
   211	    # Cada suite se aisla SOLA en su setup(): sustituye HOME, XDG_STATE_HOME,
   212	    # la API key (por una ficticia), el work y los stubs (strix, gitleaks,
   213	    # telegram). Forzar un HOME extra desde aqui solo rompia cosas:
   214	    #   - bats hace cd al directorio de los tests SEGUN el HOME, con la ruta
   215	    #     RELATIVA de la suite: con un HOME temporal vacio la suite ni
   216	    #     arrancaba ("cd: .../Dev/scripts/strix-guard/tests: No existe");
   217	    #   - STRIX_GUARD_API_KEY_FILE quedaba apuntando a un HOME que este
   218	    #     script borra al final, y el gate leia una clave inexistente:
   219	    #     salia con 1 en vez de con 2 y el test 29 midia el fallo equivocado.
   220	    # Aislar lo que la suite ya aísla no aporta nada y rompe el entorno.
   221	    "$BATS_BIN" "$f"
   222	    local rc=$?
   223	    return $rc
   224	  }
   225	  correr_py() {
   226	    local f="$1"
   227	    # -I (aislado) NO anade el cwd a sys.path, asi que importar por nombre de
   228	    # modulo falla con ModuleNotFoundError. discover con -s si lo anade, y -I
   229	    # se mantiene para el aislamiento.
   230	    (
   231	      cd "$STRIX_DIR/tests" && \
   232	        python3 -I -m unittest discover -s . -p "$(basename "$f")" -v
   233	    )
   234	  }
   235	
   236	  if [[ "$ALVO" != "minimax" ]]; then
   237	    for f in "$STRIX_DIR/tests/strix-guard.bats" \
   238	             "$STRIX_DIR/tests/gate-regression.bats" \
   239	             "$STRIX_DIR/tests/hooks-regression.bats" \
   240	             "$STRIX_DIR/tests/preflight-allowlist.bats"; do
   241	      if [[ -f "$f" ]]; then
   242	        printf -- '--- bats %s ---\n' "$(basename "$f")"
   243	        if correr_bats "$f" >"/tmp/pre-vuelo.$(basename "$f").out" 2>&1; then
   244	          ok "$(basename "$f") -- PASA"
   245	        else
   246	          no "$(basename "$f")" "fallo; ver /tmp/pre-vuelo.$(basename "$f").out"
   247	        fi
   248	      fi
   249	    done
   250	    for f in test_parse_sarif.py test_parse_classes.py \
   251	             test_sanitize_strix_artifacts.py test_sanitize_deleted_pages.py; do
   252	      p="$STRIX_DIR/tests/$f"
   253	      if [[ -f "$p" ]]; then
   254	        printf -- '--- python %s ---\n' "$f"
   255	        if correr_py "$p" >/tmp/pre-vuelo.py.out 2>&1; then
   256	          ok "$f -- PASA"
   257	        else
   258	          no "$f" "fallo; ver /tmp/pre-vuelo.py.out"
   259	        fi
   260	      fi
   261	    done
   262	  fi
   263	  if [[ "$ALVO" == "todo" || "$ALVO" == "minimax" ]]; then
   264	    f="$MINI_DIR/tests/minimax-nocturno.bats"
   265	    if [[ -f "$f" ]]; then
   266	      printf -- '--- bats %s ---\n' "$(basename "$f")"
   267	      if correr_bats "$f" >"/tmp/pre-vuelo.$(basename "$f").out" 2>&1; then
   268	        ok "$(basename "$f") -- PASA"
   269	      else
   270	        no "$(basename "$f")" "fallo; ver /tmp/pre-vuelo.$(basename "$f").out"

exec
/bin/bash -lc 'v=$(printf '"'%s\\n' \""'^sk_live_abc123$" "''^una-contrasena-larga-42$" | LC_ALL=C sort | sha256sum | cut -c1-64); test "$v" = c48a0a95fae6d842a9dcf7a0f3c60d5c9eb6848415b262acaca117eb0cc7310b; printf '"'hash-match=%s\\n' \""'$?"' in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
hash-match=0

exec
/bin/bash -lc "rg --files -g '"'!**/.env*'"' -g '"'!**/auth.json'"' | rg '("'^|/)verificar'"\\.sh"'$|carga-segura|red-team-fuzzer|universal-pattern-detector'"' || true; for p in verificar.sh /home/cesar/bin/verificar.sh /home/cesar/bin/carga-segura; do if [ -e \""'$p" ]; then printf '"'%s exists\\n' \""'$p"; else printf '"'%s missing\\n' \""'$p"; fi; done; git ls-files strix-guard/tests/preflight-allowlist.bats strix-guard/allowlist/README.md strix-guard/strix-guard' in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
verificar.sh missing
/home/cesar/bin/verificar.sh missing
/home/cesar/bin/carga-segura exists
strix-guard/allowlist/README.md
strix-guard/strix-guard
strix-guard/tests/preflight-allowlist.bats

exec
/bin/bash -lc "nl -ba /home/cesar/bin/carga-segura | sed -n '1,260p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
     1	#!/usr/bin/env bash
     2	# carga-segura <nombre> -- <comando...>
     3	# Corre un trabajo pesado (carriles, suites, builds) sin poder colgar el Xeon:
     4	#  1. Espera a que el equipo esté tranquilo antes de arrancar (RAM, presión de disco y memoria, carga, cupo).
     5	#  2. Lo corre en su propio scope de systemd con tope de memoria y prioridad de CPU baja (las terminales mandan).
     6	#  3. Mientras corre, si el disco o la memoria se saturan, CONGELA el trabajo y lo descongela al calmarse.
     7	# Origen: cuelgue del 28-nov 07:57-08:40 (nvme a 3,2 GB/s de lectura, ~250 procesos bloqueados, iowait 60 %,
     8	# carga 290) con 6 VMs de CI + carriles + suites a la vez. El io controller no está delegado al usuario, así que el
     9	# freno de disco es por presión (PSI) + congelado, no por ancho de banda.
    10	# 29-nov: un constructor exportó CARGA_MAX_TRABAJOS=9 y CARGA_MAX_HOLGADO=9 y se saltó el cupo global (carga 34,7).
    11	# Desde entonces el entorno del que llama solo puede ENDURECER los frenos, nunca aflojarlos: cada intento de
    12	# aflojar se ignora y queda en el log fijo. Límite honesto: quien llama es el mismo usuario y podría editar este
    13	# archivo; lo que se cierra aquí es el atajo por variables de entorno, HOME, log desviado, scope propio y prefijo prestado.
    14	set -uo pipefail
    15	# Las decisiones usan solo binarios del sistema; el PATH del que llama vale para su trabajo (env PATH=... abajo).
    16	PATH_LLAMADOR="$PATH"; export PATH=/usr/bin:/bin
    17	uso() {
    18	  echo "uso: carga-segura <nombre> -- <comando> [args...]" >&2
    19	  echo "Corre un trabajo pesado con cupo, tope de memoria y freno por presión de disco/memoria. Ver el encabezado del script." >&2
    20	}
    21	# Validar antes de usar nada: sin comando, `env` imprimiría el entorno entero de la sesión (tokens incluidos).
    22	if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then uso; exit 0; fi
    23	nombre="${1:-}"
    24	if [[ ! "$nombre" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,59}$ ]]; then uso; exit 64; fi
    25	shift; [[ "${1:-}" == "--" ]] && shift
    26	if (( $# == 0 )) || [[ "$1" == -* || "$1" =~ ^[A-Za-z_][A-Za-z0-9_]*= ]]; then uso; exit 64; fi
    27	
    28	TECHO_TRABAJOS=8        # el cupo nunca pasa de aquí, diga lo que diga el archivo o el entorno
    29	UNA_VEZ=0
    30	# El hogar sale de la base de usuarios, no de $HOME: un HOME falso no cambia el cupo.
    31	HOGAR="$(getent passwd "$(id -u)" | cut -d: -f6)"
    32	PROC=/proc
    33	SLICE="/sys/fs/cgroup/user.slice/user-$(id -u).slice"
    34	SYSTEMCTL=/usr/bin/systemctl
    35	SYSTEMD_RUN=/usr/bin/systemd-run
    36	REPO_SEGURIDAD="$HOGAR/Dev/muni/seguridad-graneros/.git"
    37	if [[ -z "$HOGAR" ]]; then echo "carga-segura: no se pudo resolver el hogar del usuario" >&2; exit 1; fi
    38	
    39	CONFIG="$HOGAR/.config/carga-segura.max"
    40	LOG="$HOGAR/.local/state/carga-segura.log"; mkdir -p "$(dirname "$LOG")"
    41	ACTIVOS="$HOGAR/.local/state/carga-segura/activos"; mkdir -p "$ACTIVOS"
    42	
    43	aviso() { echo "$(date '+%F %T') $nombre $*" >> "$LOG"; }
    44	# Valor seguro para el log: 40 caracteres como máximo y nada fuera de [A-Za-z0-9._-] (un salto de línea no inventa líneas).
    45	sanear() { local LC_ALL=C s="${1:0:40}"; printf '%s' "${s//[^A-Za-z0-9._-]/?}"; }
    46	# Entero sin ceros a la izquierda y acotado (evita octales y desbordes).
    47	entero() { local v="$1"; while [[ "$v" == 0?* ]]; do v="${v#0}"; done; if (( ${#v} > 9 )); then echo 999999999; else echo "$v"; fi; }
    48	
    49	# solo_endurecer VAR defecto sentido [techo]: lee CARGA_x del entorno y deja el valor efectivo en x.
    50	# sentido=bajar: el estricto es el menor; sentido=subir: el estricto es el mayor (con techo opcional).
    51	solo_endurecer() {
    52	  local LC_ALL=C var="$1" def="$2" sentido="$3" techo="${4:-}" val num dest="${1#CARGA_}"
    53	  val="${!var-}"
    54	  if [[ -z "$val" ]]; then printf -v "$dest" '%s' "$def"; return 0; fi
    55	  if [[ ! "$val" =~ ^[0-9]+$ ]]; then
    56	    aviso "AVISO valor inválido: $var=$(sanear "$val") ignorado"
    57	    printf -v "$dest" '%s' "$def"; return 0
    58	  fi
    59	  num=$(entero "$val")
    60	  if [[ "$sentido" == bajar ]]; then
    61	    if (( num <= def )); then printf -v "$dest" '%s' "$num"; return 0; fi
    62	  else
    63	    if [[ -n "$techo" ]] && (( num > techo )); then
    64	      aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $techo)"
    65	      printf -v "$dest" '%s' "$techo"; return 0
    66	    fi
    67	    if (( num >= def )); then printf -v "$dest" '%s' "$num"; return 0; fi
    68	  fi
    69	  aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $def)"
    70	  printf -v "$dest" '%s' "$def"
    71	}
    72	mib() { local n="${1%[MG]}"; if [[ "${1: -1}" == G ]]; then echo $(( 10#$n * 1024 )); else echo $(( 10#$n )); fi; }
    73	# solo_memoria VAR defecto: memoria del scope (NNM o NNG); gana el menor.
    74	solo_memoria() {
    75	  local LC_ALL=C var="$1" def="$2" val dest="${1#CARGA_}"
    76	  val="${!var-}"
    77	  if [[ -z "$val" ]]; then printf -v "$dest" '%s' "$def"; return 0; fi
    78	  if [[ ! "$val" =~ ^[0-9]+[MG]$ ]] || (( ${#val} > 7 )); then
    79	    aviso "AVISO valor inválido: $var=$(sanear "$val") ignorado"
    80	    printf -v "$dest" '%s' "$def"; return 0
    81	  fi
    82	  if (( $(mib "$val") <= $(mib "$def") )); then printf -v "$dest" '%s' "$val"; return 0; fi
    83	  aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $def)"
    84	  printf -v "$dest" '%s' "$def"
    85	}
    86	
    87	# Cupo base: el archivo (3 si falta o no es un entero >= 1), recortado al techo. El log es fijo: CARGA_LOG no se lee.
    88	if [[ -n "${CARGA_LOG+x}" ]]; then aviso "AVISO aflojar: CARGA_LOG ignorado"; fi
    89	base=$(head -c 32 "$CONFIG" 2>/dev/null)
    90	base="${base#"${base%%[![:space:]]*}"}"; base="${base%"${base##*[![:space:]]}"}"   # solo espacios de los bordes: "1 2" no es 12
    91	if [[ "$base" =~ ^[0-9]+$ ]] && (( $(entero "$base") >= 1 )); then base=$(entero "$base"); else base=3; fi
    92	if (( base > TECHO_TRABAJOS )); then
    93	  aviso "AVISO aflojar: carga-segura.max=$(sanear "$base") recortado al techo $TECHO_TRABAJOS"
    94	  base=$TECHO_TRABAJOS
    95	fi
    96	solo_endurecer CARGA_MAX_TRABAJOS "$base" bajar                 # simultáneos (archivo ~/.config/carga-segura.max)
    97	solo_endurecer CARGA_MAX_HOLGADO "$TECHO_TRABAJOS" bajar
    98	solo_endurecer CARGA_MIN_RAM_GB 16 subir                        # MemAvailable mínimo para arrancar
    99	solo_endurecer CARGA_MAX_IO_PSI 15 bajar                        # % "some" avg60 de presión de disco para arrancar
   100	solo_endurecer CARGA_MAX_MEM_PSI 5 bajar
   101	solo_endurecer CARGA_MAX_LOAD 48 bajar                          # de 72 CPUs
   102	solo_endurecer CARGA_LOAD_HOLGADA 36 bajar
   103	solo_endurecer CARGA_RAM_HOLGADA_GB 24 subir
   104	solo_endurecer CARGA_MIN_HOLGURA_GB 10 subir
   105	solo_endurecer CARGA_CONGELAR_IO 40 bajar                       # % avg10 que congela el trabajo en curso
   106	solo_endurecer CARGA_MAX_CONGELADO_S 600 subir 3600
   107	solo_endurecer CARGA_MIN_RAM_PRIORITARIO_GB 8 subir
   108	solo_memoria CARGA_MEM_HIGH 12G; solo_memoria CARGA_MEM_MAX 16G
   109	
   110	# Si ya corremos dentro de un scope de carga-segura (llamada anidada), no se vuelve a hacer fila: el cupo ya lo
   111	# tiene el trabajo de afuera. Sin esto el de adentro se contaba a sí mismo y quedaba esperando para siempre.
   112	# Solo cuenta un scope cz-* que el script de afuera registró: un scope creado a mano no exime, ni los formatos viejos.
   113	scope_propio=$(grep -oE '/cz-[^/]+\.scope$' "$PROC/self/cgroup" 2>/dev/null | head -n 1)
   114	if [[ -n "$scope_propio" ]]; then
   115	  scope_propio="${scope_propio#/}"; scope_propio="${scope_propio%.scope}"
   116	  if [[ -e "$ACTIVOS/$scope_propio" ]]; then exec env -- PATH="$PATH_LLAMADOR" "$@"; fi
   117	  aviso "anidada no registrada: $scope_propio"
   118	fi
   119	unidad="cz-${nombre//[^A-Za-z0-9_-]/-}-$$"
   120	
   121	psi() { awk -v k="$2" -v f="$3" '$1==k{for(i=2;i<=NF;i++){split($i,a,"=");if(a[1]==f){print int(a[2]);exit}}}' "$PROC/pressure/$1"; }
   122	ram_gb() { awk '/MemAvailable/{print int($2/1048576)}' "$PROC/meminfo"; }
   123	carga1() { awk '{print int($1)}' "$PROC/loadavg"; }
   124	en_curso() { "$SYSTEMCTL" --user list-units --type=scope --state=running --no-legend 'carga-*' 'cs-*' 'cz-*' 2>/dev/null | grep -c .; }
   125	
   126	# Directorio de trabajo del comando: el que sigue a un -C (env -C dir ..., git -C dir ...) o, si no hay, el cwd.
   127	dir_del_trabajo() {
   128	  local a prev=""
   129	  for a in "$@"; do
   130	    if [[ "$prev" == "-C" ]]; then echo "$a"; return; fi
   131	    prev="$a"
   132	  done
   133	  pwd
   134	}
   135	# Seguridad-graneros se reconoce por el nombre Y por el repo: el git-common-dir del directorio de trabajo tiene que
   136	# ser el de seguridad-graneros. Sin entorno heredado (GIT_DIR) ni fsmonitor/hooks de un repo ajeno.
   137	en_seguridad_graneros() {
   138	  local dir gc; dir=$(dir_del_trabajo "$@")
   139	  gc=$(env -i HOME="$HOGAR" PATH=/usr/bin:/bin /usr/bin/git -c core.fsmonitor=false -c core.hooksPath=/dev/null \
   140	    -C "$dir" rev-parse --path-format=absolute --git-common-dir 2>/dev/null) || return 1
   141	  local a b; a=$(realpath "$gc" 2>/dev/null); b=$(realpath "$REPO_SEGURIDAD" 2>/dev/null)
   142	  [[ -n "$a" && -n "$b" && "$a" == "$b" ]]
   143	}
   144	# seguridad-graneros: un cupo extra (prioridad 1 de César). Se decide una sola vez, antes de la fila.
   145	PRIORITARIO=0
   146	if [[ "$nombre" =~ ^(seg|push-seg|seguridad|r8|r9) ]]; then
   147	  if en_seguridad_graneros "$@"; then PRIORITARIO=1; else aviso "prioridad negada: no corre en seguridad-graneros"; fi
   148	fi
   149	prioritario() { [[ "$PRIORITARIO" == 1 ]]; }
   150	# Holgura real de la sesión: tope del slice del usuario menos su memoria anónima (la caché de disco también se
   151	# cobra al slice y siempre lo llena, así que no sirve mirar memory.current). Cuelgue del 29-nov 11:52-12:24: con
   152	# 16-25 GB libres en el equipo, el slice estaba en su tope de 30 G, expulsaba el código de los programas y lo
   153	# releía del disco en bucle (425 MB/s, carga 170) mientras MemAvailable decía que sobraba memoria.
   154	holgura_gb() {
   155	  local alto anon; alto=$(cat "$SLICE/memory.high" 2>/dev/null)
   156	  [[ "$alto" =~ ^[0-9]+$ ]] || { echo 99; return; }
   157	  anon=$(awk '$1=="anon"{print $2}' "$SLICE/memory.stat" 2>/dev/null)
   158	  echo $(( (alto - ${anon:-0}) / 1073741824 ))
   159	}
   160	psi_slice() { awk '$1=="some"{split($3,a,"=");print int(a[2])}' "$SLICE/memory.pressure" 2>/dev/null || echo 0; }
   161	tranquilo() {
   162	  local r i m l n tope h; r=$(ram_gb); i=$(psi io some avg60); m=$(psi memory some avg60); l=$(carga1); n=$(en_curso)
   163	  h=$(holgura_gb)
   164	  if [[ $h -lt $MIN_HOLGURA_GB || $(psi_slice) -gt 10 ]]; then
   165	    echo "$(date '+%F %T') $nombre espera: sesión sin holgura de memoria (${h}G bajo el tope, presión $(psi_slice)%)" >> "$LOG"
   166	    return 1
   167	  fi
   168	  # Cupo dinámico (28-nov): muchos trabajos de la fila son constructores que pasan el tiempo esperando la API.
   169	  # Con el equipo holgado se abre hasta MAX_HOLGADO (topado en 8); si se aprieta, vuelve al tope del archivo.
   170	  # disco-guardian sigue pausando lo que sature el disco.
   171	  tope=$MAX_TRABAJOS
   172	  if [[ $r -ge $RAM_HOLGADA_GB && $i -le 5 && $m -le 1 && $l -le $LOAD_HOLGADA ]]; then
   173	    tope=$MAX_HOLGADO
   174	  fi
   175	  # Seguridad-graneros (seg-, push-seg, seguridad, r8, r9, y que corra en su repo) NO cuenta contra el tope: pasa al
   176	  # frente siempre que haya RAM mínima y el disco no esté saturado (disco-guardian sigue frenando).
   177	  if prioritario && [[ $r -ge $MIN_RAM_PRIORITARIO_GB && $i -le $MAX_IO_PSI ]]; then return 0; fi
   178	  [[ $r -ge $MIN_RAM_GB && $i -le $MAX_IO_PSI && $m -le $MAX_MEM_PSI && $l -le $MAX_LOAD && $n -lt $tope ]] && return 0
   179	  echo "$(date '+%F %T') $nombre espera: ram=${r}G io=${i}% mem=${m}% carga=$l trabajos=$n" >> "$LOG"; return 1
   180	}
   181	
   182	until tranquilo; do
   183	  [[ "$UNA_VEZ" == 1 ]] && exit 75
   184	  sleep 60
   185	done
   186	echo "$(date '+%F %T') $nombre arranca ($unidad)" >> "$LOG"
   187	
   188	# Se registra el scope antes de crearlo: solo un scope registrado salta la fila en una llamada anidada.
   189	trap 'rm -f "$ACTIVOS/$unidad"' EXIT
   190	trap 'exit 130' INT
   191	trap 'exit 143' TERM
   192	: > "$ACTIVOS/$unidad"
   193	
   194	"$SYSTEMD_RUN" --user --scope --quiet --unit="$unidad" -p MemoryHigh="$MEM_HIGH" -p MemoryMax="$MEM_MAX" \
   195	  -p MemorySwapMax=2G -p CPUWeight=20 -p IOWeight=20 -p TasksMax=4096 nice -n 15 env -- PATH="$PATH_LLAMADOR" "$@" &
   196	hijo=$!
   197	
   198	# Vigía: congela el scope si el disco o la memoria se saturan; lo descongela al bajar.
   199	# Un trabajo congelado sigue ocupando su memoria y su cupo: el 29-nov tres quedaron congelados 30 min porque la
   200	# condición de calma no llegaba nunca. Tras CARGA_MAX_CONGELADO_S se descongela igual y no se recongela en 5 min.
   201	( congelado=0; desde=0; tregua=0
   202	  while kill -0 "$hijo" 2>/dev/null; do
   203	    i=$(psi io some avg10); m=$(psi memory full avg10); r=$(ram_gb); t=$(date +%s)
   204	    if [[ $congelado -eq 0 && $t -ge $tregua && ( $i -ge $CONGELAR_IO || $m -ge 10 || $r -lt 6 ) ]]; then
   205	      "$SYSTEMCTL" --user freeze "$unidad.scope" 2>/dev/null && congelado=1 && desde=$t &&
   206	        echo "$(date '+%F %T') $nombre CONGELADO: io=${i}% memfull=${m}% ram=${r}G" >> "$LOG"
   207	    elif [[ $congelado -eq 1 && $(psi io some avg60) -le $MAX_IO_PSI && $r -ge $MIN_RAM_GB ]]; then
   208	      "$SYSTEMCTL" --user thaw "$unidad.scope" 2>/dev/null && congelado=0 &&
   209	        echo "$(date '+%F %T') $nombre descongelado" >> "$LOG"
   210	    elif [[ $congelado -eq 1 && $(( t - desde )) -ge $MAX_CONGELADO_S ]]; then
   211	      "$SYSTEMCTL" --user thaw "$unidad.scope" 2>/dev/null && congelado=0 && tregua=$(( t + 300 )) &&
   212	        echo "$(date '+%F %T') $nombre descongelado por tope de congelado" >> "$LOG"
   213	    fi
   214	    sleep 10
   215	  done ) &
   216	vigia=$!
   217	
   218	wait "$hijo"; rc=$?
   219	kill "$vigia" 2>/dev/null
   220	echo "$(date '+%F %T') $nombre termina rc=$rc" >> "$LOG"
   221	exit $rc

exec
/bin/bash -lc "command -v bats || true; bats --version 2>/dev/null || true; bash -n strix-guard/strix-guard strix-guard/tests/preflight-allowlist.bats; printf 'syntax=0\\n'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
/usr/bin/bats
syntax=0

exec
/bin/bash -lc "s=\"'''\\"'^[''^'"']+\\\\\\"'$'"'''\"; printf '%s\\n' \""'$s" | od -An -tx1c; printf '"'%s\\n' \""'$s"' in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
  27  27  27  5c  5e  5b  5e  27  5d  2b  5c  24  27  27  27  0a
   '   '   '   \   ^   [   ^   '   ]   +   \   $   '   '   '  \n
'''\^[^']+\$'''

exec
/bin/bash -lc "nl -ba .superpowers/minimax/allowlist-portafolio-backend/plan.md | sed -n '1,260p'" in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
     1	# Plan: excepción acotada de strix-guard para portafolio-backend (2 valores exactos) y su test de tope
     2	
     3	Repo `scripts` (personal, `buguenocesar92/scripts`). Worktree `~/ai-worktrees/scripts-allowlist-portafolio`, rama
     4	`bugfix/claude-allowlist-portafolio-backend`, desde `5d9961e` (la versión de strix-guard instalada en
     5	`~/Dev/scripts`, rama `feature/mavis-gate-wrapper-v2-2026-10-20`). **Zona sensible (gate de secretos): construye
     6	Codex (`codex exec -s workspace-write`; sonnet solo si Codex no tiene cuota, declarado en el informe), nunca MiniMax.**
     7	
     8	## Datos de cliente: no
     9	
    10	Dos valores ficticios o públicos del portafolio propio de César; ningún dato de clientes ni de Graneros.
    11	
    12	## Autorización
    13	
    14	César la aprobó el 2026-12-03 en respuesta directa al arquitecto: excepción acotada, sin desactivar el gate ni
    15	ampliar el patrón, más un test que falle si la excepción cubre más.
    16	
    17	## Diagnóstico
    18	
    19	- El primer push de `portafolio-backend` revisa todos los commits que el remoto no tiene. El remoto está vacío, así
    20	  que revisa la historia completa (`.githooks/pre-push`, rango `<sha> --not --remotes=origin`; `strix-guard`,
    21	  `cmd_secreto`, líneas 1149-1240). Gitleaks marca 3 lugares con `generic-api-key`, y ninguno es un secreto:
    22	  1. `.claude/skills/laravel-best-practices/rules/config.md:35` y `.agents/skills/laravel-best-practices/rules/config.md:35`:
    23	     el ejemplo ficticio de la documentación de Laravel Boost (`STRIPE_SECRET=` con un valor de ejemplo).
    24	  2. `tests/Feature/EscaladaDeRolesTest.php:120`: la contraseña de fixture heredada de `hefesto-scaffold`, que ya es
    25	     pública en ese repo. Se corrige en el test (carril aparte), pero sigue en la historia.
    26	- `cmd_secreto` carga `allowlist/<basename del toplevel>.toml` si existe. El push se hace desde el checkout principal
    27	  `~/Dev/personal/portafolio-backend`, así que el nombre es `portafolio-backend.toml`.
    28	- Convención del directorio (`allowlist/README.md` y `tests/preflight-allowlist.bats`, casos f, g y j): solo por
    29	  VALOR EXACTO anclado. `paths` silencia la ruta entera, y `condition = "AND"` es un no-op medido.
    30	
    31	## Evidencia de que los 2 valores son de ejemplo (condición del coordinador, 3-dic)
    32	
    33	Medido por el arquitecto en `~/Dev/personal/portafolio-backend` con `git log --all -S'<valor>' --name-only` y
    34	`git grep -F` sobre las 19 ramas locales (se citan solo rutas y commits, nunca el valor):
    35	
    36	- **Valor 1 (ejemplo de Boost).** Un solo commit: `6ea8958` (2026-11-29, importación inicial). Rutas:
    37	  `.claude/skills/laravel-best-practices/rules/config.md` y `.agents/skills/laravel-best-practices/rules/config.md`.
    38	  No está bajo `tests/`: es documentación de terceros, copia literal de
    39	  `vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md`, donde aparece como ejemplo de lo
    40	  que NO se debe hacer («A plaintext .env file committed to the repository»). Tiene 14 caracteres: no tiene la
    41	  longitud ni la forma de una clave real de Stripe, y nunca se usó en `.env`, config ni código de la aplicación.
    42	- **Valor 2 (fixture del scaffold).** Un solo commit: `6ea8958`. Ruta única: `tests/Feature/EscaladaDeRolesTest.php`.
    43	  Es la misma contraseña de prueba de `hefesto-scaffold/tests/Feature/EscaladaDeRolesTest.php` (pública en ese
    44	  repo); no es la clave de ninguna cuenta.
    45	
    46	Medido también: las copias difieren del archivo de vendor solo en 2 líneas en blanco que agrega `boost:install`
    47	(alrededor del ejemplo); sin líneas en blanco, el contenido es idéntico. El coordinador aceptó la excepción con la
    48	condición de que (k) lo verifique.
    49	
    50	El valor 1 queda fuera de la letra de la condición («solo bajo tests/ o database/factories»), pero cumple su
    51	propósito: no es una credencial de ningún servicio, viene de un paquete de terceros y no se puede editar sin que
    52	`boost:install` lo reponga. El arquitecto se lo declaró al coordinador antes de sellar. Si el coordinador o César
    53	no lo aceptan, este carril se detiene y el valor 1 no se exceptúa.
    54	
    55	## Patrones de diseño (Refactoring Guru)
    56	
    57	No. No amerita ningún patrón: es un archivo de configuración y un test.
    58	
    59	## Tarea 1 — El test de tope (rojo primero)
    60	
    61	Agrega al final de `strix-guard/tests/preflight-allowlist.bats`, tal cual:
    62	
    63	```bash
    64	@test "preflight (k): la allowlist instalada para portafolio-backend tiene exactamente sus 2 valores y ningun atajo" {
    65	  real="$ALLOWLIST_OPERADOR/portafolio-backend.toml"
    66	  # Unico salto declarado: sin allowlist de operador Y sin pedirla explicitamente (CI de GitHub).
    67	  # En el Xeon se corre con STRIX_GUARD_ALLOWLIST_DIR_REAL y ahi la falta es un fallo.
    68	  if [ ! -f "$real" ] && [ -z "${STRIX_GUARD_ALLOWLIST_DIR_REAL:-}" ]; then
    69	    skip "sin allowlist de operador instalada (CI)"
    70	  fi
    71	  [ -f "$real" ] || { echo "falta la allowlist aprobada: $real" >&2; return 1; }
    72	  # Permisos de operador: nadie mas la lee.
    73	  [ "$(stat -c %a "$real")" = "600" ]
    74	  # Ningun atajo que amplie el alcance: paths con contenido, reglas propias,
    75	  # allowlists adicionales, stopwords, condition ni regexTarget.
    76	  if grep -qE '^[[:space:]]*paths[[:space:]]*=[[:space:]]*\[[^]]' "$real"; then
    77	    echo "usa paths: silencia la ruta entera" >&2; return 1
    78	  fi
    79	  if grep -qE '^\[\[(rules|allowlists)\]\]|stopwords|condition|regexTarget|useDefault[[:space:]]*=[[:space:]]*false' "$real"; then
    80	    echo "amplia el alcance mas alla de 2 valores exactos" >&2; return 1
    81	  fi
    82	  # Exactamente 2 entradas, ancladas ^...$, y son las aprobadas (huella, sin escribir los valores aqui).
    83	  valores="$(grep -oE "'''\^[^']+\\\$'''" "$real" | sed -E "s/^'''//; s/'''\$//")"
    84	  [ "$(printf '%s\n' "$valores" | grep -c .)" -eq 2 ]
    85	  huella="$(printf '%s\n' "$valores" | LC_ALL=C sort | sha256sum | cut -c1-64)"
    86	  [ "$huella" = "c48a0a95fae6d842a9dcf7a0f3c60d5c9eb6848415b262acaca117eb0cc7310b" ]
    87	  # El valor de Boost solo se exceptua mientras las copias sean el ejemplo upstream:
    88	  # mismo contenido que vendor/laravel/boost (boost:install solo agrega lineas en blanco).
    89	  B="${PORTAFOLIO_BACKEND_DIR:-/home/cesar/Dev/personal/portafolio-backend}"
    90	  ref="$B/vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md"
    91	  [ -f "$ref" ] || { echo "falta la referencia upstream: $ref" >&2; return 1; }
    92	  norm() { grep -v '^[[:space:]]*$' "$1" | sha256sum | cut -c1-64; }
    93	  for c in .claude .agents; do
    94	    copia="$B/$c/skills/laravel-best-practices/rules/config.md"
    95	    [ "$(norm "$copia")" = "$(norm "$ref")" ] || { echo "la copia $c ya no es el ejemplo de Boost" >&2; return 1; }
    96	  done
    97	  # Y no-regresion: con esta allowlist, una clave con forma de token SIGUE bloqueando.
    98	  cp "$real" "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-k.toml"
    99	  d="$(repo_con_clave repo-nr-k 'tests/Feature/AccesoTest.php')"
   100	  run --separate-stderr "$SCRIPT" repo "$d"
   101	  [ "$status" -eq 3 ]
   102	}
   103	```
   104	
   105	(`repo_con_clave` y `ALLOWLIST_OPERADOR` ya existen en el archivo. La huella es la de las dos líneas `^valor$`
   106	ordenadas; la calculó el arquitecto.)
   107	
   108	Rojo, con `verificar.sh allowlist-portafolio-backend 1 --rojo '<comando>'`, antes de la Tarea 2:
   109	```
   110	~/bin/carga-segura sg-k-rojo -- env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f 'preflight \(k\)' strix-guard/tests/preflight-allowlist.bats
   111	```
   112	→ falla (la allowlist no existe todavía).
   113	
   114	Commit: `git -c core.fsmonitor=false commit --only -- strix-guard/tests/preflight-allowlist.bats`, mensaje
   115	`security(strix-guard): test de tope para la allowlist de portafolio-backend`.
   116	
   117	## Tarea 2 — La allowlist del operador
   118	
   119	Crea `/home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml` (el directorio REAL del gate instalado,
   120	fuera de este worktree; está en `.gitignore` y no se versiona) con `install -m 600 /dev/null <ruta>` y después este
   121	contenido exacto:
   122	
   123	```toml
   124	# Allowlist del OPERADOR (no la del repo escaneado) para portafolio-backend (Hefesto).
   125	# Aprobada por César el 2026-12-03, en respuesta directa al arquitecto: excepción acotada,
   126	# sin desactivar el gate ni ampliar el patrón.
   127	#
   128	# Solo se exonera por VALOR EXACTO (anclado ^valor$): un `paths` silenciaría la ruta entera
   129	# (tests/preflight-allowlist.bats, casos f y g). Ninguno es un secreto real:
   130	#   1) El ejemplo ficticio de la documentación de Laravel Boost, en
   131	#      .claude/skills/laravel-best-practices/rules/config.md:35 y .agents/skills/…/config.md:35, copias de
   132	#      vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md (laravel/boost v2.7.0,
   133	#      b19e98a8637c en composer.lock), donde es el ejemplo de lo que NO se hace. Solo vale mientras las
   134	#      copias sean ese ejemplo: el caso (k) compara su contenido con vendor.
   135	#   2) La contraseña de fixture heredada de hefesto-scaffold, en tests/Feature/EscaladaDeRolesTest.php:120
   136	#      (ya pública en ese repo). Sigue en la historia aunque el test se corrija.
   137	# Exactamente 2 valores: el caso (k) de tests/preflight-allowlist.bats falla si hay más.
   138	#
   139	# ESTE FICHERO CONTIENE VALORES DE EJEMPLO: no se versiona (allowlist/ está en .gitignore).
   140	title = "allowlist del operador - portafolio-backend"
   141	description = "Valores exactos verificados por el operador: ejemplo de Boost y fixture del scaffold."
   142	
   143	[extend]
   144	useDefault = true
   145	
   146	[allowlist]
   147	description = "Valores exactos verificados por el operador."
   148	paths = []
   149	regexes = [
   150	  '''^sk_live_abc123$''',
   151	  '''^una-contrasena-larga-42$''',
   152	]
   153	```
   154	
   155	Verificación (con `verificar.sh allowlist-portafolio-backend 2 '<comando>'`, uno a la vez, cada uno solo y en primer
   156	plano):
   157	```
   158	~/bin/carga-segura sg-k -- bash -c 'o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f "preflight \(k\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(k\)" && ! printf "%s\n" "$o" | command grep -q "# skip"'
   159	~/bin/carga-segura sg-preflight -- env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats strix-guard/tests/preflight-allowlist.bats
   160	```
   161	Los dos con salida 0. El primero, además, exige que (k) no se haya saltado. El segundo es el archivo completo: ningún caso existente se
   162	rompe.
   163	
   164	**Salto declarado, por nombre:** el caso `preflight (k)` se salta solo si no hay allowlist de operador instalada Y no
   165	se definió `STRIX_GUARD_ALLOWLIST_DIR_REAL`, o sea en el CI de GitHub, que no tiene el directorio del operador (no
   166	versionado: contiene valores). En el Xeon, `verificacion.txt` debe mostrar literalmente `ok N preflight (k) …` sin
   167	`# skip`: el primer comando exige esa línea con `grep -E '^ok [0-9]+ preflight \(k\)'` y falla si aparece `# skip`.
   168	Sin esa línea no hay verde.
   169	
   170	## Verificación final
   171	
   172	La registra el arquitecto con `verificar.sh allowlist-portafolio-backend final '<comando>'`, uno a la vez:
   173	```
   174	git status --porcelain -- strix-guard; test -z "$(git status --porcelain -- strix-guard)"
   175	~/bin/carga-segura sg-pb-todo -- bash -c 'cd /home/cesar/Dev/personal/portafolio-backend && /home/cesar/Dev/scripts/strix-guard/strix-guard secreto --all .'
   176	~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 5d9961e .
   177	~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
   178	```
   179	Todos con salida 0. El segundo es el gate real sobre todas las ramas locales del backend: con las 2 excepciones, la
   180	historia completa queda limpia.
   181	
   182	## Prohibiciones del constructor
   183	
   184	- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
   185	- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
   186	- No toques ninguna otra allowlist, el script `strix-guard`, los hooks, `.githooks/` de ningún repo, la variable
   187	  `STRIX_GUARD_HOOK_ACTIVADO` ni el pin `strix-guard.sha256`. Agregar valores distintos de los dos de arriba está
   188	  prohibido: si el gate sigue bloqueando, escribe `bloqueo.md` con la ruta, la línea y la regla (nunca el valor) y PARA.
   189	- No leas ni imprimas valores de otras allowlists. No uses `gitleaks` sin `--redact`.
   190	- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`. Prohibido `--no-verify`, `-c core.hooksPath=…`,
   191	  `SKIP=…` y `HUMAN_OVERRIDE`.
   192	- Ningún `docker`, `podman` ni `nsenter`. Sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge. No toques el
   193	  checkout `~/Dev/scripts` salvo el archivo de la Tarea 2 (tiene cambios de otra sesión).
   194	- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a `reporte.md`.
   195	
   196	## Crítica del plan
   197	
   198	Zona sensible. Crítica con `ARQ_CRITICOS=copilot,deepseek` mientras Gemini esté en enfriamiento. Construye Codex, así que revisa
   199	Gemini (Copilot comparte proveedor con Codex); Claude solo confirma si ninguna otra casa puede.
   200	
   201	## Fuera de alcance
   202	
   203	- Corregir la contraseña del test en `portafolio-backend` (carril aparte en ese repo).
   204	- El push del backend (lo hace el arquitecto después de este carril, desde el checkout principal).
   205	
   206	PLAN_LISTO

exec
/bin/bash -lc "printf 'preflight-tests='; rg -c '"'^@test '"' strix-guard/tests/preflight-allowlist.bats; printf 'cited-backend-files-present='; n=0; for p in .githooks/pre-push .claude/skills/laravel-best-practices/rules/config.md .agents/skills/laravel-best-practices/rules/config.md tests/Feature/EscaladaDeRolesTest.php composer.lock; do [ -e \""'$p" ] && n=$((n+1)); done; printf '"'%s\\n' \""'$n"' in /home/cesar/ai-worktrees/scripts-allowlist-portafolio
 succeeded in 0ms:
preflight-tests=10
cited-backend-files-present=0

codex
1. La aceptación completa puede dar 0 con todos los tests omitidos: `setup()` hace `skip` si falta gitleaks ([preflight-allowlist.bats:108-111](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:108)), pero Tarea 2 no comprueba `# skip`. Corrección: exigir versión/binario disponible, cero skips y el número esperado de tests.

2. El “rojo primero” depende de que la allowlist externa no exista ([plan.md:108-112](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:108)). Si ya existe, la prueba puede pasar antes de Tarea 2. Corrección: verificar explícitamente ausencia o usar un directorio temporal vacío para demostrar el rojo.

3. El test de tope no garantiza realmente que solo existan dos reglas. Su `grep` cuenta únicamente entradas con una sintaxis concreta ([plan.md:74-86](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:74)); puede aceptar reglas adicionales en otra representación TOML, bloques multilinea o claves no prohibidas. Corrección: parsear TOML y exigir exactamente las tablas, claves y dos elementos permitidos, además de pruebas negativas para reglas/rutas adicionales.

4. La comprobación “upstream” es tautológica: compara las copias contra el `vendor` actual ([plan.md:87-96](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:87)), pero no verifica que ese `vendor` corresponda al commit/versiones declarados. Si se alteran conjuntamente `vendor` y las copias, pasa. Corrección: fijar y comprobar el hash o referencia upstream esperada y el paquete de `composer.lock`.

5. Las pruebas usan el `strix-guard` de este worktree (`SCRIPT="$RAIZ/strix-guard"`), pero la verificación final ejecuta otro binario en `/home/cesar/Dev/scripts` ([plan.md:155-180](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:155)). No se comprueba que ambos sean la misma revisión/hash. Corrección: verificar identidad exacta o ejecutar todas las pruebas contra el binario instalado que realmente usará el push.

6. La suite completa con `STRIX_GUARD_ALLOWLIST_DIR_REAL` ejecuta el caso `j`, que lee y copia otra allowlist ([preflight-allowlist.bats:261-267](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:261)), contradiciendo la prohibición explícita de leer valores de otras allowlists ([plan.md:186-189](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:186)). Corrección: aislar la suite en un directorio temporal que contenga solo la allowlist objetivo, y reservar la comprobación del path real para el test específico.

7. La semántica central fue medida con gitleaks 8.18.4 ([preflight-allowlist.bats:6-15](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:6)), mientras el entorno disponible es 8.30.1. El plan no fija ni valida la versión. Corrección: fijar la versión soportada o hacer que la verificación falle si la semántica no está validada para la versión instalada.

8. Las referencias al backend (`.githooks/pre-push`, los dos `config.md`, `EscaladaDeRolesTest.php` y `composer.lock`) no existen en este worktree; solo está el código generador del hook en [`strix-guard:1325-1437`](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/strix-guard:1325). Por tanto, las afirmaciones de líneas del diagnóstico no son reproducibles aquí. Corrección: incluir una comprobación explícita del checkout externo y de la revisión exacta antes de aceptar esas referencias.

CRITICA: OBJECIONES
tokens used
85.285
1. La aceptación completa puede dar 0 con todos los tests omitidos: `setup()` hace `skip` si falta gitleaks ([preflight-allowlist.bats:108-111](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:108)), pero Tarea 2 no comprueba `# skip`. Corrección: exigir versión/binario disponible, cero skips y el número esperado de tests.

2. El “rojo primero” depende de que la allowlist externa no exista ([plan.md:108-112](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:108)). Si ya existe, la prueba puede pasar antes de Tarea 2. Corrección: verificar explícitamente ausencia o usar un directorio temporal vacío para demostrar el rojo.

3. El test de tope no garantiza realmente que solo existan dos reglas. Su `grep` cuenta únicamente entradas con una sintaxis concreta ([plan.md:74-86](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:74)); puede aceptar reglas adicionales en otra representación TOML, bloques multilinea o claves no prohibidas. Corrección: parsear TOML y exigir exactamente las tablas, claves y dos elementos permitidos, además de pruebas negativas para reglas/rutas adicionales.

4. La comprobación “upstream” es tautológica: compara las copias contra el `vendor` actual ([plan.md:87-96](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:87)), pero no verifica que ese `vendor` corresponda al commit/versiones declarados. Si se alteran conjuntamente `vendor` y las copias, pasa. Corrección: fijar y comprobar el hash o referencia upstream esperada y el paquete de `composer.lock`.

5. Las pruebas usan el `strix-guard` de este worktree (`SCRIPT="$RAIZ/strix-guard"`), pero la verificación final ejecuta otro binario en `/home/cesar/Dev/scripts` ([plan.md:155-180](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:155)). No se comprueba que ambos sean la misma revisión/hash. Corrección: verificar identidad exacta o ejecutar todas las pruebas contra el binario instalado que realmente usará el push.

6. La suite completa con `STRIX_GUARD_ALLOWLIST_DIR_REAL` ejecuta el caso `j`, que lee y copia otra allowlist ([preflight-allowlist.bats:261-267](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:261)), contradiciendo la prohibición explícita de leer valores de otras allowlists ([plan.md:186-189](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/.superpowers/minimax/allowlist-portafolio-backend/plan.md:186)). Corrección: aislar la suite en un directorio temporal que contenga solo la allowlist objetivo, y reservar la comprobación del path real para el test específico.

7. La semántica central fue medida con gitleaks 8.18.4 ([preflight-allowlist.bats:6-15](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/tests/preflight-allowlist.bats:6)), mientras el entorno disponible es 8.30.1. El plan no fija ni valida la versión. Corrección: fijar la versión soportada o hacer que la verificación falle si la semántica no está validada para la versión instalada.

8. Las referencias al backend (`.githooks/pre-push`, los dos `config.md`, `EscaladaDeRolesTest.php` y `composer.lock`) no existen en este worktree; solo está el código generador del hook en [`strix-guard:1325-1437`](/home/cesar/ai-worktrees/scripts-allowlist-portafolio/strix-guard/strix-guard:1325). Por tanto, las afirmaciones de líneas del diagnóstico no son reproducibles aquí. Corrección: incluir una comprobación explícita del checkout externo y de la revisión exacta antes de aceptar esas referencias.

CRITICA: OBJECIONES
