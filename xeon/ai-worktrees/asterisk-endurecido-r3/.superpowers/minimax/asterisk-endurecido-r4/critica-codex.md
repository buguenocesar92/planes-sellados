Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/asterisk-endurecido-r3
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23d2e-34f8-7d00-bda7-567f51fd1045
--------
user
Eres el crítico de un plan de implementación. Solo lectura: no edites nada, no hagas commits.

Repositorio: el directorio actual (worktree, rama ci/asterisk-endurecido-r2, HEAD 51046229).
Plan: .superpowers/minimax/asterisk-endurecido-r4/plan.md
Archivos relevantes: infra/asterisk/tests/ci-imagen.bats y .github/workflows/asterisk-imagen.yml.

Contexto: en un carril anterior tú (Codex) revisaste 4 rondas y objetaste la dureza de ci-imagen.bats (aserciones por literal en todo el archivo, comentarios que satisfacen criterios, comandos incompletos, env no exacto, WF_OVERRIDE). Este plan convierte esas objeciones en criterios exactos más una suite de mutaciones.

Critica el plan, no el código futuro:
1. ¿Los criterios de la Tarea 2 son exactos y verificables, y bastan para que las 19 mutaciones fallen como se espera, también sin actionlint?
2. ¿Alguna mutación está mal escrita (no aplica, aplica a otra línea, o fallaría por una razón distinta a la que nombra)?
3. ¿Queda alguna de tus objeciones previas sin cubrir, o algún hueco obvio que una mutación sencilla dejaría pasar?
4. ¿Las verificaciones del plan son ejecutables tal cual y detectarían un constructor que hiciera trampa?
No pidas cosas fuera de alcance (Docker, build real, el workflow mismo).

Termina con una sola línea final: VEREDICTO: OK  o  VEREDICTO: OBJECIONES, y antes de ella la lista numerada de objeciones con archivo:línea y la corrección exacta.
codex
Voy a revisar el plan completo y contrastar cada criterio/mutación con las líneas actuales de los dos archivos, sin modificar el worktree. También comprobaré si las verificaciones son ejecutables y si pueden ser burladas por una implementación literalista.
exec
/bin/bash -lc "sed -n '1,260p' .superpowers/minimax/asterisk-endurecido-r4/plan.md && printf '\\n--- ci-imagen.bats ---\\n' && nl -ba infra/asterisk/tests/ci-imagen.bats && printf '\\n--- workflow ---\\n' && nl -ba .github/workflows/asterisk-imagen.yml && printf '\\n--- status ---\\n' && git status --short --branch" in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 505ms:
# Plan: `asterisk-endurecido-r4`: endurecer `ci-imagen.bats` con criterios exactos

## Diagnóstico

- Worktree `~/ai-worktrees/asterisk-endurecido-r3`, rama `ci/asterisk-endurecido-r2`, base `51046229`. Las tareas de r3 (IP, workflow y hostname) ya están en los commits `8ce2cc14..51046229`. Este carril **no** las rehace.
- El carril r3 escaló tras 4 rondas de Codex, todas sobre la dureza de `infra/asterisk/tests/ci-imagen.bats`:
  1. criterios estructurales sin protección (permisos, job único, limpieza completa);
  2. nombre, `concurrency.group`, rama exclusiva y valores del entorno;
  3. pasos con comandos incompletos o buscados en todo el archivo, comentarios incluidos;
  4. `WF_OVERRIDE` y una evidencia `1..10` que no cubría la suite real.
  Esas rondas se revisaron contra un plan que reescribió el replan automático, no contra el sellado.
- Medí la suite actual (`51046229`) contra 18 mutaciones del workflow, aplicadas sobre una copia con `WF_OVERRIDE`. Estas **nueve siguen pasando** (huecos):
  - **m01:** `name:` cambiado y el correcto solo en un comentario. `ci-imagen.bats:69` usa `grep -qF` en todo el archivo.
  - **m02:** `timeout-minutes: 120` comentado. `:172`, literal en todo el archivo, comentarios incluidos.
  - **m03:** `cancel-in-progress: true` comentado (`:173`).
  - **m04:** `persist-credentials: false` comentado (`:174`). Hoy solo lo detecta `actionlint` porque el `with:` queda vacío. En el runner de GitHub no hay `actionlint`, `c10` hace `skip` y el hueco queda abierto.
  - **m05:** `python3-websocket` sacado del `apt-get install`. Sigue en el comentario de `asterisk-imagen.yml:38`, y `:175` lo encuentra ahí.
  - **m06:** `group:` cambiado y el correcto en un comentario (`:105`, `grep -qF`).
  - **m07:** `bats infra/asterisk/tests/ || true`. `:163` es un literal parcial.
  - **m08:** `docker build ... || true` (`:164`).
  - **m17:** `runs-on: windows-latest # runs-on: ubuntu-latest`. `:74` usa `grep -q` sin anclar.
- Las otras nueve (m09–m16, m18) ya fallan, y tienen que seguir fallando.
- El workflow `.github/workflows/asterisk-imagen.yml` está bien y **no se toca**.

## Patrones de diseño (Refactoring Guru)

Ninguno. Son aserciones de shell sobre un YAML: un patrón solo agregaría indirección.

## Reglas del constructor

- Constructor: sonnet headless (zona sensible, telefonía). **Sin Docker**: ninguna verificación lo necesita. Sin `carga-segura` ni `CARGA_MAX*`.
- Solo se tocan `infra/asterisk/tests/ci-imagen.bats` (modificar) e `infra/asterisk/tests/ci-imagen-mutaciones.bats` (crear). Nada más: ni el workflow, ni otro test, ni archivos fuera de `infra/asterisk/tests/`.
- `verificacion.txt` solo se anexa, y siempre mediante `verificar.sh`. Nunca se edita ni se trunca.
- Commits con `git commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a la IA. Sin push.
- No correr `claude-arquitecto.sh` (ni `revisar` ni `sellar`). No editar este plan.
- Si algo no se puede cumplir, escribir `bloqueo.md` en este directorio y detenerse.

## Tarea 1: Las mutaciones del workflow (rojo)

Crear `infra/asterisk/tests/ci-imagen-mutaciones.bats` **exactamente** con este contenido:

```bash
#!/usr/bin/env bats
# ci-imagen-mutaciones.bats: cada mutación del workflow tiene que romper ci-imagen.bats.
#
# ci-imagen.bats vigila el workflow solo-CI con aserciones estáticas. Acá se comprueba que esas
# aserciones detectan lo que dicen detectar: se copia el workflow, se le aplica una mutación
# concreta (el criterio escrito en un comentario, un `|| true`, un permiso de más) y la suite
# tiene que fallar contra la copia (WF_OVERRIDE). El workflow real no se toca nunca.

setup() {
  WF_REAL="$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml"
  SUITE="$BATS_TEST_DIRNAME/ci-imagen.bats"
  M="$BATS_TEST_TMPDIR/asterisk-imagen.yml"
  cp "$WF_REAL" "$M"
}

# Aplica la mutación y exige que haya cambiado algo (una expresión que no aplica no prueba nada).
_muta() {
  sed -i "$1" "$M"
  if cmp -s "$WF_REAL" "$M"; then
    echo "la mutación no cambió el workflow: $1" >&2
    return 1
  fi
}

# La suite tiene que fallar contra la copia mutada.
_rompe() {
  run env WF_OVERRIDE="$M" bats "$SUITE"
  [ "$status" -ne 0 ]
}

@test "m00: el workflow real, sin mutar, pasa la suite" {
  run env WF_OVERRIDE="$M" bats "$SUITE"
  [ "$status" -eq 0 ]
}

@test "m01: el nombre del workflow escrito solo en un comentario" {
  _muta '1s/.*/name: otra\n# name: Imagen Asterisk endurecida (solo CI)/'
  _rompe
}

@test "m02: timeout-minutes comentado" {
  _muta 's/^    timeout-minutes: 120$/    # timeout-minutes: 120/'
  _rompe
}

@test "m03: cancel-in-progress comentado" {
  _muta 's/^  cancel-in-progress: true$/  # cancel-in-progress: true/'
  _rompe
}

@test "m04: persist-credentials comentado" {
  _muta 's/^          persist-credentials: false$/          # persist-credentials: false/'
  _rompe
}

@test "m05: python3-websocket fuera de la instalación (queda solo en el comentario)" {
  _muta 's/install -y bats python3-websocket$/install -y bats/'
  _rompe
}

@test "m06: el grupo de concurrencia cambiado, el correcto en un comentario" {
  _muta 's/^  group: asterisk-imagen-\${{ github.ref }}$/  group: x\n  # group: asterisk-imagen-${{ github.ref }}/'
  _rompe
}

@test "m07: los bats con || true" {
  _muta 's/^          bats infra\/asterisk\/tests\/$/          bats infra\/asterisk\/tests\/ || true/'
  _rompe
}

@test "m08: el docker build con || true" {
  _muta 's/^          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk$/          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk || true/'
  _rompe
}

@test "m09: sin el paso de cdr_ y cel_" {
  _muta '/^      - name: Ningún módulo cdr_ ni cel_$/,/^$/d'
  _rompe
}

@test "m10: una variable del humo comentada" {
  _muta 's/^          ASTERISK_LAB_IP: 172.29.17.2$/          # ASTERISK_LAB_IP: 172.29.17.2/'
  _rompe
}

@test "m11: una segunda rama dispara el workflow" {
  _muta 's/^      - ci\/asterisk-endurecido-r2$/      - ci\/asterisk-endurecido-r2\n      - develop/'
  _rompe
}

@test "m12: disparo manual" {
  _muta 's/^  push:$/  workflow_dispatch:\n  push:/'
  _rompe
}

@test "m13: un permiso de escritura de paquetes" {
  _muta 's/^  contents: read$/  contents: read\n  packages: write/'
  _rompe
}

@test "m14: la limpieza solo si todo salió bien" {
  _muta 's/^        if: always()$/        if: success()/'
  _rompe
}

@test "m15: el humo con || true" {
  _muta 's/^          bash infra\/asterisk\/tests\/humo.sh$/          bash infra\/asterisk\/tests\/humo.sh || true/'
  _rompe
}

@test "m16: un paso sin set -euo pipefail" {
  _muta '/^          set -euo pipefail$/{x;s/^/x/;/^x\{5\}$/{x;d};x}'
  _rompe
}

@test "m17: otro runner, ubuntu-latest solo en un comentario" {
  _muta 's/^    runs-on: ubuntu-latest$/    runs-on: windows-latest # runs-on: ubuntu-latest/'
  _rompe
}

@test "m18: la limpieza no borra el .env" {
  _muta 's/^          rm -f infra\/asterisk\/.env$/          # rm -f infra\/asterisk\/.env/'
  _rompe
}
```

Verificación (la salida esperada es `1..19`: hoy fallan m01–m08 y m17):

```
bash $S/verificar.sh asterisk-endurecido-r4 1 --rojo 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
```

Commit: `git commit --only -- infra/asterisk/tests/ci-imagen-mutaciones.bats`.

## Tarea 2: Endurecer `ci-imagen.bats` (verde)

Modificar solo `infra/asterisk/tests/ci-imagen.bats`. Los criterios son exactos y se comparan **línea completa**, sangría incluida (`grep -Fx` o igualdad de cadenas). Nunca alcanza con encontrar un literal en todo el archivo, porque los comentarios no cuentan.

1. **c1:** `[ "$(head -n 1 "$WF")" = 'name: Imagen Asterisk endurecida (solo CI)' ]`.
2. **c2:** sobre las líneas que no son comentario (`grep -vE '^[[:space:]]*#'`):
   - existe exactamente una línea que contiene `runs-on:`;
   - esa línea es exactamente `    runs-on: ubuntu-latest`;
   - sigue la prohibición actual de `self-hosted|xeon|RUNNER_CI`.
3. **c4:** el grupo de concurrencia es la línea exacta `  group: asterisk-imagen-${{ github.ref }}` (`grep -Fxq`) y existe la línea exacta `  cancel-in-progress: true`.
4. **c11 (nuevo): claves del job en su lugar.**
   - Existe la línea exacta `    timeout-minutes: 120`.
   - El paso que contiene `uses: actions/checkout@` (extraído con `_paso`) contiene la línea exacta `          persist-credentials: false`.
   - Ese criterio tiene que fallar sin `actionlint`.
5. **c12 (nuevo): `run:` exacto en los diez pasos.** Para cada paso, `_run_del_paso "<ancla>"` es **idéntico** (comparación de cadena, no `grep`) al bloque esperado. Cada bloque es `set -euo pipefail` y luego el comando, una línea cada uno, sin sangría porque `_run_del_paso` ya la quita:
   - instalación (ancla `install -y bats`): `sudo apt-get update && sudo apt-get install -y bats python3-websocket`;
   - bats (ancla `bats infra/asterisk/tests/`): `bats infra/asterisk/tests/`;
   - build (ancla `docker build -t`): `docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk`;
   - las seis comprobaciones de imagen: los comandos `cmd_*` que ya están en `c8`, cada uno con su propio comando como ancla;
   - humo (ancla `bash infra/asterisk/tests/humo.sh`): `bash infra/asterisk/tests/humo.sh`.

   La limpieza (ancla `if: always()`) tiene tres líneas exactas:
   - `set -euo pipefail`
   - `docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true`
   - `rm -f infra/asterisk/.env`

   Esto vale como una sola comprobación de diez pasos más la limpieza. Además el conteo de líneas `^          set -euo pipefail$` del archivo tiene que ser exactamente 11.
6. Del bucle de literales de `c8` se quitan `timeout-minutes: 120`, `cancel-in-progress: true`, `persist-credentials: false` y `python3-websocket`, porque ahora los cubren c4, c11 y c12. Todo lo demás de c3–c10 queda igual.
7. Los criterios deben cumplirse **sin `actionlint`**: `c10` puede seguir haciendo `skip` si no está instalado, pero ninguna mutación puede depender de él.

Verificaciones:

```
bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'actionlint .github/workflows/asterisk-imagen.yml'
bash $S/verificar.sh asterisk-endurecido-r4 2 'git diff --quiet 51046229 -- .github/workflows/asterisk-imagen.yml'
bash $S/verificar.sh asterisk-endurecido-r4 2 'shellcheck -s bash -S error infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
```

Salidas esperadas:
- las dos corridas de mutaciones: `1..19`, todas `ok`;
- `ci-imagen.bats`: `1..12`, todas `ok`;
- el resto: código 0.

Commit: `git commit --only -- infra/asterisk/tests/ci-imagen.bats`.

## Final

```
bash $S/verificar.sh asterisk-endurecido-r4 final 'bats infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'
bash $S/verificar.sh asterisk-endurecido-r4 final 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 final 'test "$(git diff --name-only 51046229 HEAD | sort | tr "\n" " ")" = "infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/ci-imagen.bats "'
bash $S/verificar.sh asterisk-endurecido-r4 final '! git grep -lE "100.{1,2}88.{1,2}136.{1,2}51|tail.?86.?[4]b6d|xeon-x99.{1,2}tail"'
```

## Fuera de alcance

- El workflow, cualquier otro test, `infra/asterisk/` fuera de `tests/` y el runbook.
- El push. Lo hace el arquitecto después de la aprobación: primero un squash sobre el merge-base con `origin/develop` y los greps de historia; luego el push por SSH a `ci/asterisk-endurecido-r2`, sin PR y sin GHCR.
- El build y el humo con Docker: los prueba el run de Actions.

## Crítica del plan

Antigravity (`agy`) no tiene sesión. La crítica la hace Codex a mano y queda registrada en `critica-codex.md`, en este directorio. Se sella con `ARQ_CRITICA_PLAN=0` porque la cadena de críticos de la skill no incluye a Codex.

PLAN_LISTO

--- ci-imagen.bats ---
     1	#!/usr/bin/env bats
     2	# ci-imagen.bats: el workflow de la imagen endurecida es SOLO CI.
     3	#
     4	# Esta rama nunca se fusiona ni entrega nada: el workflow tiene que compilar y probar la imagen
     5	# en GitHub Actions sin escribir en el repositorio, sin credenciales, sin publicar la imagen y sin
     6	# correr en la VM propia del laboratorio. Un `grep` sobre el archivo es la forma más barata de
     7	# vigilarlo: si alguien agrega un permiso de escritura, un registro o un runner propio, el test
     8	# falla antes de que el workflow llegue a existir roto.
     9	#
    10	# `WF_OVERRIDE` apunta las pruebas a otra copia del workflow: así se puede comprobar que cada
    11	# aserción detecta la mutación que dice detectar, sin tocar el archivo de verdad.
    12	
    13	setup() {
    14	  WF="${WF_OVERRIDE:-$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml}"
    15	}
    16	
    17	# La línea donde arranca el paso que contiene un ancla.
    18	_inicio() { # <ancla> -> la línea del `- ` que abre el paso
    19	  local ancla="$1" linea
    20	  linea="$(grep -nF -- "$ancla" "$WF" | head -1 | cut -d: -f1)"
    21	  [ -n "$linea" ] || return 1
    22	  head -n "$linea" "$WF" | grep -nE '^      - ' | tail -1 | cut -d: -f1
    23	}
    24	
    25	# El bloque de un paso: desde la línea `- ` que lo abre hasta la siguiente.
    26	_paso() { # <ancla> -> el paso del workflow que la contiene
    27	  local desde fin
    28	  desde="$(_inicio "$1")" || return 1
    29	  fin="$(awk -v d="$desde" 'NR > d && /^      - / { print NR; exit }' "$WF")"
    30	  # Sin paso siguiente, el bloque llega hasta la última línea del archivo.
    31	  [ -n "$fin" ] || fin="$(( $(wc -l < "$WF") + 1 ))"
    32	  sed -n "${desde},$((fin - 1))p" "$WF"
    33	}
    34	
    35	# El contenido `run:` de un paso: solo los comandos, sin el `env:` ni el nombre del paso.
    36	_run_del_paso() {
    37	  _paso "$1" |
    38	    awk '
    39	      /^        run: \|$/ {capturando=1; next}
    40	      capturando && /^        [^ ]/ {exit}
    41	      capturando {print}
    42	    ' |
    43	    sed -E 's/^[[:space:]]+//'
    44	}
    45	
    46	# El mapa `env:` del paso de humo.
    47	_env_del_humo() {
    48	  _paso 'bash infra/asterisk/tests/humo.sh' |
    49	    awk '
    50	      /^        env:$/ {capturando=1; next}
    51	      capturando && /^        run:/ {exit}
    52	      capturando {print}
    53	    ' |
    54	    sed -E 's/^[[:space:]]+//'
    55	}
    56	
    57	# Exige que un paso contenga su comando completo y el modo estricto.
    58	_exige_comando_estricto() {
    59	  local ancla="$1"
    60	  local comando="$2"
    61	  local ejecucion
    62	  ejecucion="$(_run_del_paso "$ancla")"
    63	  grep -Fxq 'set -euo pipefail' <<< "$ejecucion"
    64	  grep -Fxq -- "$comando" <<< "$ejecucion"
    65	}
    66	
    67	@test "c1: el workflow existe y se llama como debe" {
    68	  [ -f "$WF" ]
    69	  grep -qF 'name: Imagen Asterisk endurecida (solo CI)' "$WF"
    70	}
    71	
    72	@test "c2: corre en ubuntu-latest, nunca en un runner propio" {
    73	  [ -f "$WF" ]
    74	  grep -q 'runs-on: ubuntu-latest' "$WF"
    75	  run grep -niE 'self-hosted|xeon|RUNNER_CI' "$WF"
    76	  [ "$status" -eq 1 ]
    77	  [ -z "$output" ]
    78	}
    79	
    80	@test "c3: sin permisos de escritura, sin credenciales y sin publicar la imagen" {
    81	  [ -f "$WF" ]
    82	  grep -q 'contents: read' "$WF"
    83	  # El bloque `permissions:` tiene una sola clave y es de lectura: ningún permiso más, ni de
    84	  # escritura ni de escritura de artefactos.
    85	  permisos="$(awk '/^permissions:/{f=1;next} f&&/^[^ #]/{f=0} f&&!/^ *#/ && NF {gsub(/^[ \t]+|[ \t]+$/,"");print}' "$WF")"
    86	  [ "$permisos" = "contents: read" ]
    87	  run grep -nE 'packages:|secrets\.|ghcr\.io|docker push|push: true|login-action|upload-artifact|docker/build-push-action|docker login' "$WF"
    88	  [ "$status" -eq 1 ]
    89	  [ -z "$output" ]
    90	}
    91	
    92	@test "c4: el disparador es solo el push a la rama de CI" {
    93	  [ -f "$WF" ]
    94	  # Las claves del bloque `on:` son exactamente `push`: ni un disparo manual, ni pull requests.
    95	  [ "$(awk '/^on:/{f=1;next} f&&/^[^ #]/{f=0} f&&/^  [a-z_]+:/{sub(/:.*/,"");gsub(/ /,"");print}' "$WF" | sort | tr '\n' ' ')" = "push " ]
    96	  # La rama va como elemento de lista, no en la forma `branches: [rama]`.
    97	  awk '/^on:/{f=1;next} f&&/^[^ #]/{f=0} f&&!/^ *#/' "$WF" | grep -qE '^ +- *ci/asterisk-endurecido-r2$'
    98	  # Y es la única rama que dispara: la lista tiene un solo elemento.
    99	  ramas="$(awk '/^on:/{f=1;next} f&&/^[^ #]/{f=0} f&&/^ *branches:/{b=1;next} f&&b&&/^ +- /{sub(/^[ ]*-[ ]*/,"");print;next} f&&b&&!/^ +- /{b=0}' "$WF")"
   100	  [ "$ramas" = "ci/asterisk-endurecido-r2" ]
   101	  run grep -niE 'pull_request|workflow_dispatch' "$WF"
   102	  [ "$status" -eq 1 ]
   103	  [ -z "$output" ]
   104	  # Una sola corrida por rama: la nueva empuja a la anterior.
   105	  grep -qF 'group: asterisk-imagen-${{ github.ref }}' "$WF"
   106	}
   107	
   108	@test "c5: toda acción va fijada por un SHA de 40 hexadecimales" {
   109	  [ -f "$WF" ]
   110	  total="$(grep -cE 'uses:' "$WF" || true)"
   111	  fijadas="$(grep -cE '^[[:space:]]*-[[:space:]]*uses:[[:space:]]*[^[:space:]]+@[0-9a-f]{40}([[:space:]]*#.*)?$' "$WF" || true)"
   112	  [ "$total" -gt 0 ]
   113	  [ "$total" -eq "$fijadas" ]
   114	}
   115	
   116	@test "c6: la limpieza va siempre y baja el laboratorio entero" {
   117	  [ -f "$WF" ]
   118	  grep -q 'if: always()' "$WF"
   119	  # `down -v` va en el mismo paso que la limpieza, no en otro paso suelto.
   120	  linea_if="$(grep -nF 'if: always()' "$WF" | head -1 | cut -d: -f1)"
   121	  linea_down="$(grep -nF 'down -v' "$WF" | head -1 | cut -d: -f1)"
   122	  [ "$linea_down" -gt "$linea_if" ]
   123	  [ "$linea_down" -le "$((linea_if + 5))" ]
   124	  # Y es el comando completo: el proyecto, el archivo y el volumen que se van.
   125	  limpieza="$(_paso 'if: always()')"
   126	  [[ "$limpieza" == *"docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans"* ]]
   127	}
   128	
   129	@test "c7: el paso de humo tiene exactamente el entorno requerido" {
   130	  [ -f "$WF" ]
   131	
   132	  esperado="$(printf '%s\n' \
   133	    'ASTERISK_IMAGEN: seguridad-graneros/asterisk-1511:endurecido' \
   134	    'ASTERISK_CONTENEDOR: asterisk-endurecido' \
   135	    'COMPOSE_PROJECT_NAME: asterisk-endurecido' \
   136	    'LAB_SUBNET: 172.29.17.0/24' \
   137	    'ASTERISK_LAB_IP: 172.29.17.2' \
   138	    'ASTERISK_PUERTO_SIP: 25060' \
   139	    'ASTERISK_PUERTO_RTP: 13000-13050' \
   140	    'ASTERISK_PUERTO_WSS: 28089' \
   141	    'LAB_CERT_DIR: ${{ runner.temp }}/asterisk-certs' \
   142	    'LAB_CERT_MONTADO: ${{ runner.temp }}/asterisk-certs/montado' \
   143	    'LAB_CERT_SIN_TAILSCALE: 1')"
   144	
   145	  [ "$(_env_del_humo)" = "$esperado" ]
   146	
   147	  humo="$(_paso 'bash infra/asterisk/tests/humo.sh')"
   148	  grep -Fxq '          bash infra/asterisk/tests/humo.sh' "$WF"
   149	  [[ "$humo" != *'ASTERISK_TAILNET'* ]]
   150	  [[ "$humo" != *'TRANSCRIBIR_LAB'* ]]
   151	
   152	  limpieza="$(_paso 'if: always()')"
   153	  grep -Fqx '          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true' \
   154	    <(printf '%s\n' "$limpieza")
   155	  grep -Fqx '          rm -f infra/asterisk/.env' \
   156	    <(printf '%s\n' "$limpieza")
   157	}
   158	
   159	@test "c8: las seis comprobaciones son comandos completos, estrictos y ordenados" {
   160	  [ -f "$WF" ]
   161	
   162	  for literal in \
   163	    'bats infra/asterisk/tests/' \
   164	    'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' \
   165	    'bash infra/asterisk/tests/humo.sh' \
   166	    "'^Asterisk 20\.22\.0'" \
   167	    '"100:101"' \
   168	    'Error loading shared library' \
   169	    '(cdr|cel)_' \
   170	    'test ! -e /usr/include' \
   171	    'rm -f infra/asterisk/.env' \
   172	    'timeout-minutes: 120' \
   173	    'cancel-in-progress: true' \
   174	    'persist-credentials: false' \
   175	    'python3-websocket' \
   176	    '-gt 50'; do
   177	    grep -qF -- "$literal" "$WF"
   178	  done
   179	
   180	  run grep -niE \
   181	    -- 'carga-segura|CARGA_MAX|MAKE_JOBS|--build-arg|ASTERISK_TAILNET|TRANSCRIBIR_LAB|docker/build-push-action|docker login' \
   182	    "$WF"
   183	  [ "$status" -eq 1 ]
   184	  [ -z "$output" ]
   185	
   186	  cmd_asterisk="$(cat <<'EOF'
   187	docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V | grep -q '^Asterisk 20\.22\.0'
   188	EOF
   189	)"
   190	  cmd_uid="$(cat <<'EOF'
   191	test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"
   192	EOF
   193	)"
   194	  cmd_modulos="$(cat <<'EOF'
   195	test "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/*.so | wc -l')" -gt 50
   196	EOF
   197	)"
   198	  cmd_ldd="$(cat <<'EOF'
   199	salida="$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'command -v ldd >/dev/null || { echo SIN_LDD; exit 0; }; for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd $f 2>&1 | grep -q "Error loading shared library" && echo $f; done; true')"; test -z "$salida"
   200	EOF
   201	)"
   202	  cmd_cdr="$(cat <<'EOF'
   203	! docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/ | grep -qE "^(cdr|cel)_"'
   204	EOF
   205	)"
   206	  cmd_headers="$(cat <<'EOF'
   207	docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'test ! -e /usr/include'
   208	EOF
   209	)"
   210	
   211	  comandos=("$cmd_asterisk" "$cmd_uid" "$cmd_modulos" "$cmd_ldd" "$cmd_cdr" "$cmd_headers")
   212	  build="$(grep -nF 'docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk' "$WF" | head -1 | cut -d: -f1)"
   213	  humo="$(grep -nF 'bash infra/asterisk/tests/humo.sh' "$WF" | head -1 | cut -d: -f1)"
   214	  [ -n "$build" ]
   215	  [ -n "$humo" ]
   216	
   217	  lineas=()
   218	  for comando in "${comandos[@]}"; do
   219	    _exige_comando_estricto "$comando" "$comando"
   220	    linea="$(_inicio "$comando")"
   221	    [ "$linea" -gt "$build" ]
   222	    [ "$linea" -lt "$humo" ]
   223	    lineas+=("$linea")
   224	  done
   225	
   226	  [ "${#lineas[@]}" -eq 6 ]
   227	  [ "$(printf '%s\n' "${lineas[@]}" | sort -n | uniq | wc -l)" -eq 6 ]
   228	}
   229	
   230	@test "c9: un único job, el de la imagen" {
   231	  [ -f "$WF" ]
   232	  jobs="$(awk '/^jobs:/{f=1;next} f&&/^[^ #]/{f=0} f&&/^  [a-zA-Z0-9_-]+:/{sub(/:.*/,"");gsub(/^ +| +$/,"");print}' "$WF")"
   233	  [ "$jobs" = "imagen" ]
   234	}
   235	
   236	@test "c10: actionlint no encuentra nada" {
   237	  [ -f "$WF" ]
   238	  if ! command -v actionlint >/dev/null 2>&1; then
   239	    skip "actionlint no está instalado en esta máquina"
   240	  fi
   241	  run actionlint "$WF"
   242	  [ "$status" -eq 0 ]
   243	}

--- workflow ---
     1	name: Imagen Asterisk endurecida (solo CI)
     2	
     3	# Compila la imagen endurecida de Asterisk y la prueba de humo, en GitHub Actions.
     4	#
     5	# Esta rama es SOLO de CI: nunca se fusiona y nunca entrega nada. La imagen se queda en el
     6	# runner (no se publica a ningún registro), el workflow no usa credenciales y no deja
     7	# artefactos: la prueba es de humo, no de entrega.
     8	#
     9	# Nada de esto corre en la VM propia del laboratorio (prohibido cargar ese servidor el
    10	# 2-dic-2026): acá se construye y se prueba, y nada más.
    11	
    12	on:
    13	  push:
    14	    branches:
    15	      - ci/asterisk-endurecido-r2
    16	
    17	# Menor privilegio: el workflow solo lee el código y construye una imagen local.
    18	permissions:
    19	  contents: read
    20	
    21	# Una corrida por rama: una nueva empuja a la anterior.
    22	concurrency:
    23	  group: asterisk-imagen-${{ github.ref }}
    24	  cancel-in-progress: true
    25	
    26	jobs:
    27	  imagen:
    28	    name: Compilar y probar la imagen
    29	    runs-on: ubuntu-latest
    30	    timeout-minutes: 120
    31	
    32	    steps:
    33	      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    34	        with:
    35	          # El token no queda en el disco: el workflow no necesita escribir en el repositorio.
    36	          persist-credentials: false
    37	
    38	      # `python3-websocket` lo necesita la prueba de humo (`scripts/llamada-wss-prueba.py`).
    39	      - name: Instalar bats y el cliente de WebSocket
    40	        run: |
    41	          set -euo pipefail
    42	          sudo apt-get update && sudo apt-get install -y bats python3-websocket
    43	
    44	      # Acá hay Docker: corren también los bats que construyen y levantan contenedores.
    45	      - name: Correr los bats
    46	        run: |
    47	          set -euo pipefail
    48	          bats infra/asterisk/tests/
    49	
    50	      # Sin argumentos de build: el `up --build` del humo usa los mismos (el compose no
    51	      # pasa `args:`), así el segundo build sale entero de la caché del mismo daemon.
    52	      - name: Construir la imagen
    53	        run: |
    54	          set -euo pipefail
    55	          docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk
    56	
    57	      - name: La imagen trae Asterisk 20.22.0
    58	        run: |
    59	          set -euo pipefail
    60	          docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V | grep -q '^Asterisk 20\.22\.0'
    61	
    62	      - name: El binario corre como asterisk (uid 100, gid 101)
    63	        run: |
    64	          set -euo pipefail
    65	          test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"
    66	
    67	      - name: La imagen trae los módulos de Asterisk
    68	        run: |
    69	          set -euo pipefail
    70	          test "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/*.so | wc -l')" -gt 50
    71	
    72	      # La salida se captura en una variable porque la asignación sí propaga el código de
    73	      # salida del `docker run`: si el contenedor no arranca, el paso falla en vez de
    74	      # creerse que la lista de bibliotecas faltantes salió vacía.
    75	      - name: Ninguna biblioteca falta (módulos y binario)
    76	        run: |
    77	          set -euo pipefail
    78	          salida="$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'command -v ldd >/dev/null || { echo SIN_LDD; exit 0; }; for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd $f 2>&1 | grep -q "Error loading shared library" && echo $f; done; true')"; test -z "$salida"
    79	
    80	      - name: Ningún módulo cdr_ ni cel_
    81	        run: |
    82	          set -euo pipefail
    83	          ! docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/ | grep -qE "^(cdr|cel)_"'
    84	
    85	      - name: Sin cabeceras de desarrollo
    86	        run: |
    87	          set -euo pipefail
    88	          docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'test ! -e /usr/include'
    89	
    90	      # Red y puertos del laboratorio, todos en el rango de pruebas: nada de lo que viva en la
    91	      # máquina real. El certificado va autofirmado (sin la tailnet) y vive en el runner.
    92	      - name: Prueba de humo
    93	        env:
    94	          ASTERISK_IMAGEN: seguridad-graneros/asterisk-1511:endurecido
    95	          ASTERISK_CONTENEDOR: asterisk-endurecido
    96	          COMPOSE_PROJECT_NAME: asterisk-endurecido
    97	          LAB_SUBNET: 172.29.17.0/24
    98	          ASTERISK_LAB_IP: 172.29.17.2
    99	          ASTERISK_PUERTO_SIP: 25060
   100	          ASTERISK_PUERTO_RTP: 13000-13050
   101	          ASTERISK_PUERTO_WSS: 28089
   102	          LAB_CERT_DIR: ${{ runner.temp }}/asterisk-certs
   103	          LAB_CERT_MONTADO: ${{ runner.temp }}/asterisk-certs/montado
   104	          LAB_CERT_SIN_TAILSCALE: 1
   105	        run: |
   106	          set -euo pipefail
   107	          bash infra/asterisk/tests/humo.sh
   108	
   109	      # Siempre, aunque el humo falle: el contenedor, el volumen y el .env no se quedan ahí.
   110	      - name: Limpiar el laboratorio
   111	        if: always()
   112	        run: |
   113	          set -euo pipefail
   114	          docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true
   115	          rm -f infra/asterisk/.env

--- status ---
## ci/asterisk-endurecido-r2...origin/develop [ahead 8]

codex
La suite actual confirma el contexto del plan: las mutaciones m01–m08 y m17 sí explotan huecos reales de búsquedas no ancladas. Ahora estoy comprobando dos cosas separadas: que cada `sed` mute exactamente la línea prevista, y que los criterios nuevos no permitan una implementación que pase por poner literales en una ubicación YAML irrelevante o aprovechar los helpers `_inicio`/`_paso`.
exec
/bin/bash -lc "nl -ba .superpowers/minimax/asterisk-endurecido-r4/plan.md | sed -n '1,280p'; printf '\\n--- helper/tool availability ---\\n'; command -v bats || true; command -v actionlint || true; command -v shellcheck || true; command -v yq || true" in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 0ms:
     1	# Plan: `asterisk-endurecido-r4`: endurecer `ci-imagen.bats` con criterios exactos
     2	
     3	## Diagnóstico
     4	
     5	- Worktree `~/ai-worktrees/asterisk-endurecido-r3`, rama `ci/asterisk-endurecido-r2`, base `51046229`. Las tareas de r3 (IP, workflow y hostname) ya están en los commits `8ce2cc14..51046229`. Este carril **no** las rehace.
     6	- El carril r3 escaló tras 4 rondas de Codex, todas sobre la dureza de `infra/asterisk/tests/ci-imagen.bats`:
     7	  1. criterios estructurales sin protección (permisos, job único, limpieza completa);
     8	  2. nombre, `concurrency.group`, rama exclusiva y valores del entorno;
     9	  3. pasos con comandos incompletos o buscados en todo el archivo, comentarios incluidos;
    10	  4. `WF_OVERRIDE` y una evidencia `1..10` que no cubría la suite real.
    11	  Esas rondas se revisaron contra un plan que reescribió el replan automático, no contra el sellado.
    12	- Medí la suite actual (`51046229`) contra 18 mutaciones del workflow, aplicadas sobre una copia con `WF_OVERRIDE`. Estas **nueve siguen pasando** (huecos):
    13	  - **m01:** `name:` cambiado y el correcto solo en un comentario. `ci-imagen.bats:69` usa `grep -qF` en todo el archivo.
    14	  - **m02:** `timeout-minutes: 120` comentado. `:172`, literal en todo el archivo, comentarios incluidos.
    15	  - **m03:** `cancel-in-progress: true` comentado (`:173`).
    16	  - **m04:** `persist-credentials: false` comentado (`:174`). Hoy solo lo detecta `actionlint` porque el `with:` queda vacío. En el runner de GitHub no hay `actionlint`, `c10` hace `skip` y el hueco queda abierto.
    17	  - **m05:** `python3-websocket` sacado del `apt-get install`. Sigue en el comentario de `asterisk-imagen.yml:38`, y `:175` lo encuentra ahí.
    18	  - **m06:** `group:` cambiado y el correcto en un comentario (`:105`, `grep -qF`).
    19	  - **m07:** `bats infra/asterisk/tests/ || true`. `:163` es un literal parcial.
    20	  - **m08:** `docker build ... || true` (`:164`).
    21	  - **m17:** `runs-on: windows-latest # runs-on: ubuntu-latest`. `:74` usa `grep -q` sin anclar.
    22	- Las otras nueve (m09–m16, m18) ya fallan, y tienen que seguir fallando.
    23	- El workflow `.github/workflows/asterisk-imagen.yml` está bien y **no se toca**.
    24	
    25	## Patrones de diseño (Refactoring Guru)
    26	
    27	Ninguno. Son aserciones de shell sobre un YAML: un patrón solo agregaría indirección.
    28	
    29	## Reglas del constructor
    30	
    31	- Constructor: sonnet headless (zona sensible, telefonía). **Sin Docker**: ninguna verificación lo necesita. Sin `carga-segura` ni `CARGA_MAX*`.
    32	- Solo se tocan `infra/asterisk/tests/ci-imagen.bats` (modificar) e `infra/asterisk/tests/ci-imagen-mutaciones.bats` (crear). Nada más: ni el workflow, ni otro test, ni archivos fuera de `infra/asterisk/tests/`.
    33	- `verificacion.txt` solo se anexa, y siempre mediante `verificar.sh`. Nunca se edita ni se trunca.
    34	- Commits con `git commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a la IA. Sin push.
    35	- No correr `claude-arquitecto.sh` (ni `revisar` ni `sellar`). No editar este plan.
    36	- Si algo no se puede cumplir, escribir `bloqueo.md` en este directorio y detenerse.
    37	
    38	## Tarea 1: Las mutaciones del workflow (rojo)
    39	
    40	Crear `infra/asterisk/tests/ci-imagen-mutaciones.bats` **exactamente** con este contenido:
    41	
    42	```bash
    43	#!/usr/bin/env bats
    44	# ci-imagen-mutaciones.bats: cada mutación del workflow tiene que romper ci-imagen.bats.
    45	#
    46	# ci-imagen.bats vigila el workflow solo-CI con aserciones estáticas. Acá se comprueba que esas
    47	# aserciones detectan lo que dicen detectar: se copia el workflow, se le aplica una mutación
    48	# concreta (el criterio escrito en un comentario, un `|| true`, un permiso de más) y la suite
    49	# tiene que fallar contra la copia (WF_OVERRIDE). El workflow real no se toca nunca.
    50	
    51	setup() {
    52	  WF_REAL="$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml"
    53	  SUITE="$BATS_TEST_DIRNAME/ci-imagen.bats"
    54	  M="$BATS_TEST_TMPDIR/asterisk-imagen.yml"
    55	  cp "$WF_REAL" "$M"
    56	}
    57	
    58	# Aplica la mutación y exige que haya cambiado algo (una expresión que no aplica no prueba nada).
    59	_muta() {
    60	  sed -i "$1" "$M"
    61	  if cmp -s "$WF_REAL" "$M"; then
    62	    echo "la mutación no cambió el workflow: $1" >&2
    63	    return 1
    64	  fi
    65	}
    66	
    67	# La suite tiene que fallar contra la copia mutada.
    68	_rompe() {
    69	  run env WF_OVERRIDE="$M" bats "$SUITE"
    70	  [ "$status" -ne 0 ]
    71	}
    72	
    73	@test "m00: el workflow real, sin mutar, pasa la suite" {
    74	  run env WF_OVERRIDE="$M" bats "$SUITE"
    75	  [ "$status" -eq 0 ]
    76	}
    77	
    78	@test "m01: el nombre del workflow escrito solo en un comentario" {
    79	  _muta '1s/.*/name: otra\n# name: Imagen Asterisk endurecida (solo CI)/'
    80	  _rompe
    81	}
    82	
    83	@test "m02: timeout-minutes comentado" {
    84	  _muta 's/^    timeout-minutes: 120$/    # timeout-minutes: 120/'
    85	  _rompe
    86	}
    87	
    88	@test "m03: cancel-in-progress comentado" {
    89	  _muta 's/^  cancel-in-progress: true$/  # cancel-in-progress: true/'
    90	  _rompe
    91	}
    92	
    93	@test "m04: persist-credentials comentado" {
    94	  _muta 's/^          persist-credentials: false$/          # persist-credentials: false/'
    95	  _rompe
    96	}
    97	
    98	@test "m05: python3-websocket fuera de la instalación (queda solo en el comentario)" {
    99	  _muta 's/install -y bats python3-websocket$/install -y bats/'
   100	  _rompe
   101	}
   102	
   103	@test "m06: el grupo de concurrencia cambiado, el correcto en un comentario" {
   104	  _muta 's/^  group: asterisk-imagen-\${{ github.ref }}$/  group: x\n  # group: asterisk-imagen-${{ github.ref }}/'
   105	  _rompe
   106	}
   107	
   108	@test "m07: los bats con || true" {
   109	  _muta 's/^          bats infra\/asterisk\/tests\/$/          bats infra\/asterisk\/tests\/ || true/'
   110	  _rompe
   111	}
   112	
   113	@test "m08: el docker build con || true" {
   114	  _muta 's/^          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk$/          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk || true/'
   115	  _rompe
   116	}
   117	
   118	@test "m09: sin el paso de cdr_ y cel_" {
   119	  _muta '/^      - name: Ningún módulo cdr_ ni cel_$/,/^$/d'
   120	  _rompe
   121	}
   122	
   123	@test "m10: una variable del humo comentada" {
   124	  _muta 's/^          ASTERISK_LAB_IP: 172.29.17.2$/          # ASTERISK_LAB_IP: 172.29.17.2/'
   125	  _rompe
   126	}
   127	
   128	@test "m11: una segunda rama dispara el workflow" {
   129	  _muta 's/^      - ci\/asterisk-endurecido-r2$/      - ci\/asterisk-endurecido-r2\n      - develop/'
   130	  _rompe
   131	}
   132	
   133	@test "m12: disparo manual" {
   134	  _muta 's/^  push:$/  workflow_dispatch:\n  push:/'
   135	  _rompe
   136	}
   137	
   138	@test "m13: un permiso de escritura de paquetes" {
   139	  _muta 's/^  contents: read$/  contents: read\n  packages: write/'
   140	  _rompe
   141	}
   142	
   143	@test "m14: la limpieza solo si todo salió bien" {
   144	  _muta 's/^        if: always()$/        if: success()/'
   145	  _rompe
   146	}
   147	
   148	@test "m15: el humo con || true" {
   149	  _muta 's/^          bash infra\/asterisk\/tests\/humo.sh$/          bash infra\/asterisk\/tests\/humo.sh || true/'
   150	  _rompe
   151	}
   152	
   153	@test "m16: un paso sin set -euo pipefail" {
   154	  _muta '/^          set -euo pipefail$/{x;s/^/x/;/^x\{5\}$/{x;d};x}'
   155	  _rompe
   156	}
   157	
   158	@test "m17: otro runner, ubuntu-latest solo en un comentario" {
   159	  _muta 's/^    runs-on: ubuntu-latest$/    runs-on: windows-latest # runs-on: ubuntu-latest/'
   160	  _rompe
   161	}
   162	
   163	@test "m18: la limpieza no borra el .env" {
   164	  _muta 's/^          rm -f infra\/asterisk\/.env$/          # rm -f infra\/asterisk\/.env/'
   165	  _rompe
   166	}
   167	```
   168	
   169	Verificación (la salida esperada es `1..19`: hoy fallan m01–m08 y m17):
   170	
   171	```
   172	bash $S/verificar.sh asterisk-endurecido-r4 1 --rojo 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
   173	```
   174	
   175	Commit: `git commit --only -- infra/asterisk/tests/ci-imagen-mutaciones.bats`.
   176	
   177	## Tarea 2: Endurecer `ci-imagen.bats` (verde)
   178	
   179	Modificar solo `infra/asterisk/tests/ci-imagen.bats`. Los criterios son exactos y se comparan **línea completa**, sangría incluida (`grep -Fx` o igualdad de cadenas). Nunca alcanza con encontrar un literal en todo el archivo, porque los comentarios no cuentan.
   180	
   181	1. **c1:** `[ "$(head -n 1 "$WF")" = 'name: Imagen Asterisk endurecida (solo CI)' ]`.
   182	2. **c2:** sobre las líneas que no son comentario (`grep -vE '^[[:space:]]*#'`):
   183	   - existe exactamente una línea que contiene `runs-on:`;
   184	   - esa línea es exactamente `    runs-on: ubuntu-latest`;
   185	   - sigue la prohibición actual de `self-hosted|xeon|RUNNER_CI`.
   186	3. **c4:** el grupo de concurrencia es la línea exacta `  group: asterisk-imagen-${{ github.ref }}` (`grep -Fxq`) y existe la línea exacta `  cancel-in-progress: true`.
   187	4. **c11 (nuevo): claves del job en su lugar.**
   188	   - Existe la línea exacta `    timeout-minutes: 120`.
   189	   - El paso que contiene `uses: actions/checkout@` (extraído con `_paso`) contiene la línea exacta `          persist-credentials: false`.
   190	   - Ese criterio tiene que fallar sin `actionlint`.
   191	5. **c12 (nuevo): `run:` exacto en los diez pasos.** Para cada paso, `_run_del_paso "<ancla>"` es **idéntico** (comparación de cadena, no `grep`) al bloque esperado. Cada bloque es `set -euo pipefail` y luego el comando, una línea cada uno, sin sangría porque `_run_del_paso` ya la quita:
   192	   - instalación (ancla `install -y bats`): `sudo apt-get update && sudo apt-get install -y bats python3-websocket`;
   193	   - bats (ancla `bats infra/asterisk/tests/`): `bats infra/asterisk/tests/`;
   194	   - build (ancla `docker build -t`): `docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk`;
   195	   - las seis comprobaciones de imagen: los comandos `cmd_*` que ya están en `c8`, cada uno con su propio comando como ancla;
   196	   - humo (ancla `bash infra/asterisk/tests/humo.sh`): `bash infra/asterisk/tests/humo.sh`.
   197	
   198	   La limpieza (ancla `if: always()`) tiene tres líneas exactas:
   199	   - `set -euo pipefail`
   200	   - `docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true`
   201	   - `rm -f infra/asterisk/.env`
   202	
   203	   Esto vale como una sola comprobación de diez pasos más la limpieza. Además el conteo de líneas `^          set -euo pipefail$` del archivo tiene que ser exactamente 11.
   204	6. Del bucle de literales de `c8` se quitan `timeout-minutes: 120`, `cancel-in-progress: true`, `persist-credentials: false` y `python3-websocket`, porque ahora los cubren c4, c11 y c12. Todo lo demás de c3–c10 queda igual.
   205	7. Los criterios deben cumplirse **sin `actionlint`**: `c10` puede seguir haciendo `skip` si no está instalado, pero ninguna mutación puede depender de él.
   206	
   207	Verificaciones:
   208	
   209	```
   210	bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
   211	bash $S/verificar.sh asterisk-endurecido-r4 2 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
   212	bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen.bats'
   213	bash $S/verificar.sh asterisk-endurecido-r4 2 'actionlint .github/workflows/asterisk-imagen.yml'
   214	bash $S/verificar.sh asterisk-endurecido-r4 2 'git diff --quiet 51046229 -- .github/workflows/asterisk-imagen.yml'
   215	bash $S/verificar.sh asterisk-endurecido-r4 2 'shellcheck -s bash -S error infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
   216	```
   217	
   218	Salidas esperadas:
   219	- las dos corridas de mutaciones: `1..19`, todas `ok`;
   220	- `ci-imagen.bats`: `1..12`, todas `ok`;
   221	- el resto: código 0.
   222	
   223	Commit: `git commit --only -- infra/asterisk/tests/ci-imagen.bats`.
   224	
   225	## Final
   226	
   227	```
   228	bash $S/verificar.sh asterisk-endurecido-r4 final 'bats infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'
   229	bash $S/verificar.sh asterisk-endurecido-r4 final 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
   230	bash $S/verificar.sh asterisk-endurecido-r4 final 'test "$(git diff --name-only 51046229 HEAD | sort | tr "\n" " ")" = "infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/ci-imagen.bats "'
   231	bash $S/verificar.sh asterisk-endurecido-r4 final '! git grep -lE "100.{1,2}88.{1,2}136.{1,2}51|tail.?86.?[4]b6d|xeon-x99.{1,2}tail"'
   232	```
   233	
   234	## Fuera de alcance
   235	
   236	- El workflow, cualquier otro test, `infra/asterisk/` fuera de `tests/` y el runbook.
   237	- El push. Lo hace el arquitecto después de la aprobación: primero un squash sobre el merge-base con `origin/develop` y los greps de historia; luego el push por SSH a `ci/asterisk-endurecido-r2`, sin PR y sin GHCR.
   238	- El build y el humo con Docker: los prueba el run de Actions.
   239	
   240	## Crítica del plan
   241	
   242	Antigravity (`agy`) no tiene sesión. La crítica la hace Codex a mano y queda registrada en `critica-codex.md`, en este directorio. Se sella con `ARQ_CRITICA_PLAN=0` porque la cadena de críticos de la skill no incluye a Codex.
   243	
   244	PLAN_LISTO

--- helper/tool availability ---
/usr/bin/bats
/home/cesar/.local/bin/actionlint
/usr/bin/shellcheck
/home/cesar/.local/bin/yq

2026-12-03T18:34:11.905678Z ERROR codex_core::tools::router: error=exec_command failed: CreateProcess { message: "Rejected(\"`/bin/bash -lc 'set -e\\nTMP_DIR=$(mktemp -d /tmp/asterisk-plan-XXXXXX)\\ncp .github/workflows/asterisk-imagen.yml \\\"$TMP_DIR/original.yml\\\"\\nenv WF_OVERRIDE=\\\"$TMP_DIR/original.yml\\\" bats infra/asterisk/tests/ci-imagen.bats\\nprintf '\\\"'\\\\\\\\nset-euo count: '\\ngrep -c '\\\"'^          set -euo pipefail$'\\\"' \\\\\\\"\\\"'$TMP_DIR/original.yml\\\"\\ncp \\\"$TMP_DIR/original…171 chars truncated…16.yml\\\"\\nprintf '\\\"'m16 set-euo count: '\\ngrep -c '\\\"'^          set -euo pipefail$'\\\"' \\\\\\\"\\\"'$TMP_DIR/m16.yml\\\"\\nprintf '\\\"'m16 diff: '\\nif cmp -s \\\\\\\"\\\"'$TMP_DIR/original.yml\\\" \\\"$TMP_DIR/m16.yml\\\"; then echo unchanged; else echo changed; fi\\nnl -ba \\\"$TMP_DIR/m16.yml\\\" | sed -n '\\\"'55,90p'\\nrm -rf \\\\\\\"\\\"'$TMP_DIR\\\"'` rejected: rm -f style commands are not permitted. Use a safer approach\")" }
exec
/bin/bash -lc 'TMP_DIR=$(mktemp -d /tmp/asterisk-plan-XXXXXX)
cp .github/workflows/asterisk-imagen.yml "$TMP_DIR/original.yml"
env WF_OVERRIDE="$TMP_DIR/original.yml" bats infra/asterisk/tests/ci-imagen.bats
printf '"'\\nset-euo count: '
grep -c '"'^          set -euo pipefail$'"' \""'$TMP_DIR/original.yml"
cp "$TMP_DIR/original.yml" "$TMP_DIR/m16.yml"
sed -i '"'/"'^          set -euo pipefail$/{x;s/''^/x/;/''^x'"\\{5\\}"'$/{x;d};x}'"' \""'$TMP_DIR/m16.yml"
printf '"'m16 set-euo count: '
grep -c '"'^          set -euo pipefail$'"' \""'$TMP_DIR/m16.yml"
printf '"'m16 diff: '
if cmp -s \""'$TMP_DIR/original.yml" "$TMP_DIR/m16.yml"; then echo unchanged; else echo changed; fi
nl -ba "$TMP_DIR/m16.yml" | sed -n '"'55,90p'
printf 'temp: %s\\n' \""'$TMP_DIR"' in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 17ms:
mktemp: Read-only file system (os error 30) at path "/tmp/asterisk-plan-IXUQIe"
cp: cannot create regular file '/original.yml': Read-only file system

set-euo count: Error: BATS_TMPDIR (/tmp) is not writablegrep: /original.yml: No such file or directory
cp: cannot stat '/original.yml': No such file or directory
sed: can't read /m16.yml: No such file or directory
m16 set-euo count: grep: /m16.yml: No such file or directory
m16 diff: changed
nl: /m16.yml: No such file or directory
temp: 

exec
/bin/bash -lc "rg --files -g 'verificar.sh' -g '*verific*' -g 'claude-arquitecto.sh' -g '*.md' | sed -n '1,120p'; rg -n --hidden --glob '"'!*.git*'"' 'verificar\\.sh|--rojo|ARQ_CRITICA_PLAN' .superpowers 2>/dev/null | sed -n '1,220p'" in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 0ms:
tools/carga-reverb/README.md
tools/e2e-android/verificar-r8.sh
tools/e2e-android/verificar-release-limpio.sh
deploy/vision-remoto/README.md
tools/banco-mapa/README.md
CHANGELOG.md
README.md
CLAUDE.md
tools/demo/verificar-calidad.sh
infra/asterisk/CUTOVER_GTD.md
infra/asterisk/build/nota-constructor.md
infra/asterisk/build/verificar-fuente.sh
infra/asterisk/README.md
tools/carga/tiempo-real/README.md
tools/carga/README.md
docs/TRASPASO.md
docs/DESPLIEGUE.md
docs/RESPALDOS.md
docs/escenarios-de-terreno.md
docs/PENDIENTE.md
docs/PENDIENTE-2026-09-29.md
docs/DESPLIEGUE-POST-MAIN.md
docs/ALERTAS-TECNICAS.md
docs/runbooks/rescate-de-segundo-factor.md
docs/VIDEO-TUTORIAL.md
docs/privacidad/decisiones-del-municipio.md
docs/seguridad/strix-20261024.md
docs/seguridad/2026-10-27-enlace-temporal-y-permisos.md
docs/seguridad/limites-de-intentos.md
docs/superpowers/INDICE-DE-PLANES.md
docs/PRUEBA-DE-CARGA.md
docs/CI-RUNNERS-XEON.md
docs/PENDIENTES-TUTORIAL-Y-DEFECTOS.md
docs/POSTMORTEM-DESPLIEGUE.md
docs/PR-FASE3-BORRADOR.md
docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md
docs/manual/patrulleros-app-terreno.md
docs/manual/jefatura-y-supervision.md
docs/superpowers/handoff/2026-09-23-pendientes.md
docs/manual/guia-del-vecino-pwa.md
docs/manual/MANUAL_USUARIO.md
docs/manual/que-mas-mostrar-en-el-tutorial.md
docs/manual/guion-tutorial.md
docs/manual/operadores-cambios-fase4.md
docs/manual/funcional/defectos-encontrados.md
docs/manual/funcional/catalogo-tareas.md
docs/manual/funcional/mapa-funcional.md
docs/superpowers/plans/2026-07-30-operacion-turnos.md
docs/superpowers/plans/2026-08-27-avisos-multicanal.md
docs/superpowers/plans/2026-09-21-fase4-1-desatascar-embudo.md
docs/superpowers/plans/2026-09-22-fase4-7-terreno-ronda-3.md
docs/superpowers/plans/2026-10-03-denuncia-responsiva-pwa.md
docs/superpowers/plans/2026-09-20-terreno-en-react.md
docs/superpowers/plans/2026-08-24-paridad-panel-seguridad.md
docs/superpowers/plans/2026-09-24-pwa-del-vecino-v1.md
docs/superpowers/plans/2026-09-15-nivelar-con-scaffold-fase1.md
docs/superpowers/plans/2026-09-29-pendientes-auditoria-nube.md
docs/superpowers/plans/2026-09-06-observabilidad.md
docs/superpowers/plans/2026-09-23-sala-mejoras.md
docs/superpowers/plans/2026-10-01-catalogo-de-apps.md
docs/superpowers/plans/2026-09-22-fase4-4-y-4-6-complemento-al-vecino.md
docs/superpowers/plans/2026-09-29-correcciones-auditoria-security-audit.md
docs/superpowers/plans/2026-09-22-consola-tiempo-real-entrega-1.md
docs/superpowers/plans/2026-09-21-grabacion-y-transcripcion-terreno.md
docs/superpowers/plans/2026-08-23-despliegue-vps-tunel.md
docs/superpowers/plans/2026-09-22-fase4-3-direccion.md
docs/superpowers/plans/2026-09-22-fase4-5-terreno-ronda-2.md
docs/superpowers/plans/2026-09-22-vision-y-eventos-de-camaras.md
docs/superpowers/plans/2026-09-30-modo-demostracion.md
docs/superpowers/plans/2026-09-30-vista-de-demostracion.md
docs/superpowers/plans/2026-09-17-denuncia-en-react.md
docs/superpowers/plans/2026-09-22-fase4-8-retiro-filament-operativo.md
docs/superpowers/plans/2026-09-10-csp-con-spatie.md
docs/superpowers/plans/2026-07-29-seguridad-graneros-fase-1.md
docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md
docs/superpowers/analisis/2026-09-21-estandar-microservicio-transcriptor.md
docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md
docs/manual/img/roles/supervisor/01-verificacion-en-dos-pasos.webp
docs/manual/img/roles/operador/02-verificacion-en-dos-pasos.webp
docs/superpowers/specs/2026-10-02-demo-guiada-completa-design.md
docs/superpowers/specs/2026-09-23-mapa-de-la-sala-paridad-con-filament-design.md
docs/superpowers/specs/2026-10-14-app-terreno-ui-completa-design.md
docs/superpowers/specs/2026-09-16-denuncia-en-react-design.md
docs/superpowers/specs/2026-09-27-gestion-de-flota-design.md
docs/superpowers/specs/2026-11-19-iconos-de-vehiculos-design.md
docs/superpowers/specs/2026-09-27-modo-noche-sala-design.md
docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md
docs/superpowers/specs/2026-09-27-patrulla-sin-senal-design.md
docs/superpowers/specs/2026-09-06-observabilidad-design.md
docs/superpowers/specs/2026-09-27-preguntas-frecuentes-design.md
docs/superpowers/specs/2026-09-30-modo-demostracion-design.md
docs/superpowers/specs/2026-09-21-grabacion-y-transcripcion-terreno-design.md
docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md
docs/superpowers/specs/2026-11-30-registrar-incidente-en-sala-design.md
docs/superpowers/specs/2026-11-24-aviso-por-proximidad-design.md
docs/superpowers/specs/2026-09-22-fase4-5-terreno-ronda-2-design.md
docs/superpowers/specs/2026-09-27-carga-reverb-design.md
docs/superpowers/specs/2026-09-27-aviso-cruce-limite-comunal-design.md
docs/superpowers/specs/2026-09-22-vision-y-eventos-de-camaras-design.md
docs/superpowers/specs/2026-10-29-apk-solo-inscritos-design.md
docs/superpowers/specs/2026-08-27-avisos-multicanal-design.md
docs/superpowers/specs/2026-09-29-demo-en-vivo-design.md
docs/superpowers/specs/2026-09-27-checklist-de-salida-design.md
docs/superpowers/specs/2026-09-22-fase4-7-terreno-ronda-3-design.md
docs/superpowers/specs/2026-09-30-consola-marca-municipal-design.md
docs/superpowers/specs/2026-09-22-fase4-3-direccion-design.md
docs/superpowers/specs/2026-09-27-plantillas-sala-design.md
docs/superpowers/specs/2026-10-03-denuncia-responsiva-pwa-design.md
docs/superpowers/specs/2026-09-27-vista-muro-design.md
docs/superpowers/specs/2026-11-21-triangulacion-de-avisos-design.md
docs/superpowers/specs/2026-09-27-asignar-con-un-clic-design.md
docs/superpowers/specs/2026-11-18-tablero-de-gestion-ampliado-design.md
docs/superpowers/specs/2026-08-24-paridad-panel-seguridad-design.md
docs/superpowers/specs/2026-09-27-sla-y-protocolo-por-tipo-design.md
docs/superpowers/specs/2026-09-29-correcciones-auditoria-security-audit-design.md
docs/superpowers/specs/2026-09-26-sala-contingencia-y-alertas-design.md
docs/superpowers/specs/2026-09-16-terreno-en-react-design.md
docs/superpowers/specs/2026-07-30-operacion-turnos-design.md
docs/superpowers/specs/2026-11-23-denuncia-rapida-ubicacion-design.md
docs/superpowers/specs/2026-09-27-patrulla-detenida-design.md
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:34:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r7 1 [--rojo] '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala resources/js/consola/components/ui resources/js/consola/pages/Sala.test.tsx'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:35:- `verificar.sh seg-registrar-incidente-r7 1 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:38:- `verificar.sh seg-registrar-incidente-r7 1 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente <archivo>'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:44:- `verificar.sh seg-registrar-incidente-r7 final '<el Vitest de la Tarea 1>'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:45:- `verificar.sh seg-registrar-incidente-r7 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:46:- `verificar.sh seg-registrar-incidente-r7 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:48:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-registrar-incidente-r7/plan.md:56:Ajuste visual acotado por decisión de César; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-faker-estables/plan.md:52:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-faker-estables 1 --rojo '~/bin/carga-segura seg-faker-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-faker-estables tests/Feature/DenunciaSinCoordenadasEnElCadTest.php'` con el test nuevo escrito y las aserciones viejas todavía (rojo: «Palomino» contiene «min»).
.superpowers/minimax/seg-faker-estables/plan.md:53:- Después del cambio de las aserciones, el mismo comando sin `--rojo` (verde).
.superpowers/minimax/seg-faker-estables/plan.md:63:Verificación: `verificar.sh seg-faker-estables 2 '~/bin/carga-segura seg-faker-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-faker-estables tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php'`.
.superpowers/minimax/seg-faker-estables/plan.md:68:`verificar.sh seg-faker-estables final` con: los dos archivos de test juntos (mismo comando con las dos rutas), `~/bin/carga-segura seg-faker-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/DenunciaSinCoordenadasEnElCadTest.php tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php`, `./vendor/bin/pint --test tests/Feature/DenunciaSinCoordenadasEnElCadTest.php tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. Si no hay vendor: `~/bin/carga-segura seg-faker-install -- composer install --no-interaction` antes.
.superpowers/minimax/seg-faker-estables/plan.md:76:Plan mecánico de dos tests; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-filament-512-snapshot/plan.md:39:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-snapshot 1 --rojo '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`. (s1) debe fallar con 500.
.superpowers/minimax/seg-filament-512-snapshot/plan.md:58:- `verificar.sh seg-filament-512-snapshot 1 '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/GateMfaBroadcastingTest.php'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:59:- `verificar.sh seg-filament-512-snapshot 1 'git diff --exit-code c06504d0 -- vendor composer.json composer.lock'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:67:Verificación: `verificar.sh seg-filament-512-snapshot 2 '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:73:- `verificar.sh seg-filament-512-snapshot final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:74:- `verificar.sh seg-filament-512-snapshot final '~/bin/carga-segura seg-f512snap-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:75:- `verificar.sh seg-filament-512-snapshot final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-filament-512-snapshot/plan.md:85:Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:26:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r3 1 --rojo '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:35:- `verificar.sh seg-registrar-incidente-r3 1 '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala/ModalDeRegistro.test.tsx'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:41:- `verificar.sh seg-registrar-incidente-r3 final '<el Pest de la Tarea 1 con tests/Feature/Consola>'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:42:- `verificar.sh seg-registrar-incidente-r3 final '~/bin/carga-segura seg-regin-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:43:- `verificar.sh seg-registrar-incidente-r3 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:44:- `verificar.sh seg-registrar-incidente-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:46:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-registrar-incidente-r3/plan.md:54:Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-filament-512-lazy/plan.md:33:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-lazy 1 --rojo '~/bin/carga-segura seg-f512lazy-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`
.superpowers/minimax/seg-filament-512-lazy/plan.md:47:- `verificar.sh seg-filament-512-lazy final '<el Pest de arriba>'`
.superpowers/minimax/seg-filament-512-lazy/plan.md:48:- `verificar.sh seg-filament-512-lazy final '~/bin/carga-segura seg-f512lazy-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-filament-512-lazy/plan.md:49:- `verificar.sh seg-filament-512-lazy final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-filament-512-lazy/plan.md:50:- `verificar.sh seg-filament-512-lazy final 'git diff --exit-code c06504d0 -- vendor composer.json composer.lock'`
.superpowers/minimax/seg-filament-512-lazy/plan.md:60:Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:36:Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r8 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/Interruptores tests/Feature/DocumentacionAlDiaTest.php'`. Si los tests de Interruptores viven en otra carpeta, buscarla con `grep -rln InterruptoresDelSistema tests`.
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:44:Verificación: `verificar.sh seg-consulta-codigo-r8 2 '! grep -rn "CONSULTA_CANJE_CORTE" config .env.example docs CHANGELOG.md app'`.
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:50:- `verificar.sh seg-consulta-codigo-r8 final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:51:- `verificar.sh seg-consulta-codigo-r8 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:52:- `verificar.sh seg-consulta-codigo-r8 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:54:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-consulta-codigo-r8/plan.md:62:Ajuste acotado pedido por César; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-ubic-manual-r3/plan.md:33:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual-r3 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php'`
.superpowers/minimax/seg-ubic-manual-r3/plan.md:37:Verificación (verde): el mismo Pest sin `--rojo`.
.superpowers/minimax/seg-ubic-manual-r3/plan.md:47:Verificación: el Pest de la Tarea 1 más `tests/Feature/DocumentacionAlDiaTest.php`, en un solo comando, con `verificar.sh seg-ubic-manual-r3 2 '…'`.
.superpowers/minimax/seg-ubic-manual-r3/plan.md:53:- `verificar.sh seg-ubic-manual-r3 final '<el Pest de la Tarea 2>'`
.superpowers/minimax/seg-ubic-manual-r3/plan.md:54:- `verificar.sh seg-ubic-manual-r3 final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-ubic-manual-r3/plan.md:55:- `verificar.sh seg-ubic-manual-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-ubic-manual-r3/plan.md:65:Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-ci-timeout-pest/plan.md:47:- ANTES del cambio del workflow (rojo): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-timeout-pest 1 --rojo '~/bin/carga-segura seg-timeout-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-timeout tests/Feature/TopeDelJobDePestEnElCiTest.php'`
.superpowers/minimax/seg-ci-timeout-pest/plan.md:48:- Después de la Tarea 2, el mismo comando sin `--rojo` (verde), registrado como tarea 1.
.superpowers/minimax/seg-ci-timeout-pest/plan.md:55:- `verificar.sh seg-ci-timeout-pest 2 '~/bin/carga-segura seg-timeout-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-timeout tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php'`
.superpowers/minimax/seg-ci-timeout-pest/plan.md:56:- `verificar.sh seg-ci-timeout-pest 2 'python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'`
.superpowers/minimax/seg-ci-timeout-pest/plan.md:62:`verificar.sh seg-ci-timeout-pest final` con: el comando de la Tarea 2 (los dos tests de CI), `~/bin/carga-segura seg-timeout-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/TopeDelJobDePestEnElCiTest.php`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. No hace falta la suite completa: el cambio no toca código de la app.
.superpowers/minimax/seg-ci-timeout-pest/plan.md:70:Plan mecánico (un número del workflow y un test); se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-ghcr-org-r2/plan.md:54:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ghcr-org-r2 1 [--rojo] '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`
.superpowers/minimax/seg-ghcr-org-r2/plan.md:55:- `verificar.sh seg-ghcr-org-r2 1 'actionlint .github/workflows/imagen.yml .github/workflows/limpieza-ghcr.yml'`, solo si `command -v actionlint` existe. Si no existe, anotarlo en `reporte.md`.
.superpowers/minimax/seg-ghcr-org-r2/plan.md:81:- `verificar.sh seg-ghcr-org-r2 final '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`.
.superpowers/minimax/seg-ghcr-org-r2/plan.md:82:- `verificar.sh seg-ghcr-org-r2 final 'red-team-fuzzer .'`
.superpowers/minimax/seg-ghcr-org-r2/plan.md:83:- `verificar.sh seg-ghcr-org-r2 final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-doc-token/plan.md:22:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-doc-token 1 '~/bin/carga-segura seg-doctoken-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-doc-token tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-doc-token/plan.md:23:- `verificar.sh seg-doc-token 1 'test "$(grep -c "token de terreno sin cifrar" docs/PENDIENTE.md)" = 0'`
.superpowers/minimax/seg-doc-token/plan.md:29:`verificar.sh seg-doc-token final` con el comando de `DocumentacionAlDiaTest` de arriba, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Si no hay vendor: `~/bin/carga-segura seg-doctoken-install -- composer install --no-interaction` antes.
.superpowers/minimax/seg-doc-token/plan.md:37:Plan mecánico de documentación; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-juana/plan.md:25:     - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-juana 1 --rojo '<Pest de ExportarHistoricoTest.php>'` con el test original modificado para usar `fake()->seed(N)` al inicio, de modo que falle **de forma determinista**. Registrar esa corrida como rojo.
.superpowers/minimax/seg-juana/plan.md:40:- `verificar.sh seg-juana 1 '~/bin/carga-segura seg-juana-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-juana tests/Feature/ExportarHistoricoTest.php'`
.superpowers/minimax/seg-juana/plan.md:41:- `verificar.sh seg-juana 1 'git diff --exit-code 4186de02 -- app database'`
.superpowers/minimax/seg-juana/plan.md:47:- `verificar.sh seg-juana final '<el Pest del archivo>'`
.superpowers/minimax/seg-juana/plan.md:48:- `verificar.sh seg-juana final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-juana/plan.md:58:Arreglo de un test intermitente; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:23:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r4 1 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ComprobanteConCodigoTest.php'`
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:30:Verificación (verde): el mismo Pest sin `--rojo`, más `tests/Feature/Publico` y `tests/Feature/EmergenciaCiudadanaTest.php` (o el test de emergencia que exista), en un solo comando con `verificar.sh seg-consulta-codigo-r4 1 '…'`.
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:36:- `verificar.sh seg-consulta-codigo-r4 final '<el Pest verde de la Tarea 1>'`
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:37:- `verificar.sh seg-consulta-codigo-r4 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:38:- `verificar.sh seg-consulta-codigo-r4 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:40:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-consulta-codigo-r4/plan.md:48:Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-token-keystore/plan.md:8:- TDD por tarea: primero el test (rojo, registrado con `--rojo`), luego lo mínimo para verde. Leer el código real citado
.superpowers/minimax/seg-token-keystore/plan.md:18:  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore <N|final> [--rojo] '<comando>'`
.superpowers/minimax/seg-token-keystore/plan.md:508:  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore 1 --rojo '<GRADLE_JVM>'`
.superpowers/minimax/seg-token-keystore/plan.md:509:- verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore 1 '<GRADLE_JVM>'`
.superpowers/minimax/seg-token-keystore/plan.md:766:- rojo: `bash .../verificar.sh seg-token-keystore 2 --rojo '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts"'`
.superpowers/minimax/seg-token-keystore/plan.md:767:- verde: `bash .../verificar.sh seg-token-keystore 2 '<GRADLE_JVM>'` → 0 (compila `TokenSeguroTest` y pasan los JVM) y
.superpowers/minimax/seg-token-keystore/plan.md:768:  `bash .../verificar.sh seg-token-keystore 2 '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts resources/app-terreno/huella-nativa-candado.test.ts"'` → 0.
.superpowers/minimax/seg-token-keystore/plan.md:1077:- rojo: `bash .../verificar.sh seg-token-keystore 3 --rojo '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/api-almacen-del-token.test.ts resources/app-terreno/token-seguro.test.ts resources/app-terreno/token-seguro-candado.test.ts"'`
.superpowers/minimax/seg-token-keystore/plan.md:1079:  `bash .../verificar.sh seg-token-keystore 3 '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/api-almacen-del-token.test.ts resources/app-terreno/token-seguro.test.ts resources/app-terreno/token-seguro-candado.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/rastro-nativo-candado.test.ts"'` → 0
.superpowers/minimax/seg-token-keystore/plan.md:1080:  y `bash .../verificar.sh seg-token-keystore 3 '~/bin/carga-segura seg-token-tsc -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx tsc --noEmit"'` → 0.
.superpowers/minimax/seg-token-keystore/plan.md:1095:Verificación final (todas con `verificar.sh seg-token-keystore final`):
.superpowers/minimax/seg-indices/plan.md:288:bash $S/verificar.sh seg-indices 1 --rojo "$PEST tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php"
.superpowers/minimax/seg-indices/plan.md:292:`verificar.sh --rojo` sale 0.
.superpowers/minimax/seg-indices/plan.md:335:bash $S/verificar.sh seg-indices 1 "$PEST tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php tests/Unit/MigracionesAditivasTest.php tests/Unit/MigracionesNoTocanRedisTest.php"
.superpowers/minimax/seg-indices/plan.md:442:bash $S/verificar.sh seg-indices 2 "$PEST tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php"
.superpowers/minimax/seg-indices/plan.md:443:bash $S/verificar.sh seg-indices 2 "grep -c 'add index' docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt && grep -n '2026_11_27_163000_indices_de_rutas_avisos_y_bitacora' docs/DESPLIEGUE.md CHANGELOG.md docs/migraciones/2026-11-27-indices-de-rutas-avisos-y-bitacora.sql.txt"
.superpowers/minimax/seg-indices/plan.md:457:con el mismo comando docker), se vuelve a correr el test de la Tarea 1 con `verificar.sh seg-indices 3` y se commitea
.superpowers/minimax/seg-indices/plan.md:463:bash $S/verificar.sh seg-indices 3 "$DOCKER_PHP ./vendor/bin/pint --test database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php tests/Feature/IndicesDeRutasAvisosYBitacoraTest.php"
.superpowers/minimax/seg-indices/plan.md:464:bash $S/verificar.sh seg-indices 3 "$DOCKER_PHP ./vendor/bin/phpstan analyse --memory-limit=2G database/migrations/2026_11_27_163000_indices_de_rutas_avisos_y_bitacora.php"
.superpowers/minimax/seg-indices/plan.md:465:bash $S/verificar.sh seg-indices final 'red-team-fuzzer .'
.superpowers/minimax/seg-indices/plan.md:466:bash $S/verificar.sh seg-indices final 'universal-pattern-detector --with-semgrep .'
.superpowers/minimax/seg-indices/plan.md:478:- Los dos escáneres registrados con `verificar.sh … final`.
.superpowers/minimax/seg-indices/plan.md:486:- Toda verificación se registra con `bash $S/verificar.sh seg-indices <N|final> [--rojo] '<comando>'`, no con `tee`.
.superpowers/minimax/seg-consultar/plan.md:39:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consultar 1 --rojo '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php'`
.superpowers/minimax/seg-consultar/plan.md:59:- El mismo Pest sin `--rojo`, más los tests existentes de la consulta pública (`grep -rln "consulta.folio\|/consultar" tests`). Pásalos todos en un solo comando: `… seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php <los demás>`.
.superpowers/minimax/seg-consultar/plan.md:60:- `verificar.sh seg-consultar 1 'git diff --exit-code 4186de02 -- routes app/Support app/Models'`
.superpowers/minimax/seg-consultar/plan.md:68:Verificación: `verificar.sh seg-consultar 2 '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-consultar/plan.md:74:- `verificar.sh seg-consultar final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-consultar/plan.md:75:- `verificar.sh seg-consultar final '~/bin/carga-segura seg-consultar-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-consultar/plan.md:76:- `verificar.sh seg-consultar final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consultar/plan.md:86:Hotfix de producción acotado; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-geocerca-precision/plan.md:353:  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 --rojo '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'`
.superpowers/minimax/seg-geocerca-precision/plan.md:356:  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php tests/Feature/Geocerca/BaseDeLaGeocercaTest.php tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-geocerca-precision/plan.md:357:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 1 './vendor/bin/pint --test app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php app/Support/Seguridad/LimiteDeIntentos.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Controllers/Api/HuellaIngresoController.php config/despacho.php tests/Pest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'`
.superpowers/minimax/seg-geocerca-precision/plan.md:375:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 2 '~/bin/carga-segura seg-geoprec-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-geocerca-precision tests/Feature/DocumentacionAlDiaTest.php tests/Feature/SinVoseoEnLaApiDeTerrenoTest.php'`
.superpowers/minimax/seg-geocerca-precision/plan.md:376:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision 2 '~/bin/carga-segura seg-geoprec-vitest -- npx vitest run resources/app-terreno/api-geocerca.test.ts'`
.superpowers/minimax/seg-geocerca-precision/plan.md:382:Todo con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-geocerca-precision final '<comando>'`:
.superpowers/minimax/seg-ubic-manual/plan.md:33:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php'`. Deben fallar u1, u2 y u5.
.superpowers/minimax/seg-ubic-manual/plan.md:45:Verificación (verde), en un solo comando: el Pest de arriba más `tests/Feature/Privacidad`, sin `--rojo`.
.superpowers/minimax/seg-ubic-manual/plan.md:54:Verificación: `verificar.sh seg-ubic-manual 2 '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-ubic-manual/plan.md:60:- `verificar.sh seg-ubic-manual final '<el Pest de la Tarea 1 con tests/Feature/Privacidad>'`
.superpowers/minimax/seg-ubic-manual/plan.md:61:- `verificar.sh seg-ubic-manual final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-ubic-manual/plan.md:62:- `verificar.sh seg-ubic-manual final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-ubic-manual/plan.md:72:Brecha de privacidad acotada, con decisión del arquitecto documentada; se sella con ARQ_CRITICA_PLAN=0 y la revisión pasa por dos casas.
.superpowers/minimax/seg-consulta-codigo-r7/plan.md:28:Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r7 1 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/ConsultaDeFolioTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/Sitio'`
.superpowers/minimax/seg-consulta-codigo-r7/plan.md:34:- `verificar.sh seg-consulta-codigo-r7 final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-consulta-codigo-r7/plan.md:35:- `verificar.sh seg-consulta-codigo-r7 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consulta-codigo-r7/plan.md:45:Adaptación de un test por la fusión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-hc-prefork-ci/plan.md:18:   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-hc-prefork-ci 1 --rojo '~/bin/carga-segura seg-hcci-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/QueuePreforkSinArgvAjenoTest.php'`
.superpowers/minimax/seg-hc-prefork-ci/plan.md:25:- `verificar.sh seg-hc-prefork-ci 1 '~/bin/carga-segura seg-hcci-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/QueuePreforkSinArgvAjenoTest.php tests/Unit/HealthcheckDeHorizonConPreforkTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'`
.superpowers/minimax/seg-hc-prefork-ci/plan.md:26:- `verificar.sh seg-hc-prefork-ci 1 '! grep -q cmdline tests/Unit/HealthcheckDeHorizonConPreforkTest.php && git diff --exit-code HEAD -- tests/Unit/QueuePreforkSinArgvAjenoTest.php docker-compose.yml docker-compose.prod.yml'`
.superpowers/minimax/seg-hc-prefork-ci/plan.md:32:- `verificar.sh seg-hc-prefork-ci final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-hc-prefork-ci/plan.md:33:- `verificar.sh seg-hc-prefork-ci final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-hc-prefork-ci/plan.md:43:Cambio de dos comentarios; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:18:- Registrar cada verificación con `bash $S/verificar.sh seg-a11y-mapa-despacho <N|final> [--rojo] '<comando>'`
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:277:bash $S/verificar.sh seg-a11y-mapa-despacho 1 --rojo "bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php'"
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:280:Esperado: Pest falla (los 7 tests fallan por aserción, ninguno por error de sintaxis ni por 403/500); `verificar.sh`
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:281:sale 0 por el `--rojo`.
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:367:bash $S/verificar.sh seg-a11y-mapa-despacho 1 "bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php tests/Feature/AccesibilidadDelPanelTest.php tests/Feature/TableroDespachoTest.php tests/Feature/UbicarDesdeLaBandejaTest.php tests/Feature/MapaOperativoTest.php tests/Feature/Mapa'"
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:403:bash $S/verificar.sh seg-a11y-mapa-despacho 2 "bash -c 'set -e; grep -c \"AccesibilidadDelMapaYElDespachoTest\" CHANGELOG.md | grep -qx 1; . /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php'"
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:417:Cada comando registrado con `bash $S/verificar.sh seg-a11y-mapa-despacho final '<comando>'`, todos con salida 0:
.superpowers/minimax/seg-a11y-mapa-despacho/plan.md:429:Los comandos que llevan comillas simples por dentro (2 y 3) se pasan a `verificar.sh` entre comillas dobles, como en
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:33:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r6 1 [--rojo] '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/sala resources/js/consola/pages/Sala.test.tsx resources/js/consola/components/sala/ModalDeRegistro.test.tsx resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx'`
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:34:- `verificar.sh seg-registrar-incidente-r6 1 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:40:- `verificar.sh seg-registrar-incidente-r6 final '<el Vitest de la Tarea 1>'`
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:41:- `verificar.sh seg-registrar-incidente-r6 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:42:- `verificar.sh seg-registrar-incidente-r6 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:44:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-registrar-incidente-r6/plan.md:52:Ronda mínima por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:33:Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r3 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CanjeDeCodigoTest.php'`. Primero el rojo y después el verde.
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:46:Verificación: `verificar.sh seg-consulta-codigo-r3 2 [--rojo] '<Pest del test del comprobante y tests/Feature/Publico>'`.
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:56:Verificación: `verificar.sh seg-consulta-codigo-r3 3 '<Pest de esos tres archivos>'`.
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:62:- `verificar.sh seg-consulta-codigo-r3 final '<Pest de tests/Feature/Publico, tests/Feature/ConsultaDeFolioTest.php y el test del comprobante>'`
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:63:- `verificar.sh seg-consulta-codigo-r3 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:64:- `verificar.sh seg-consulta-codigo-r3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:66:No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.
.superpowers/minimax/seg-consulta-codigo-r3/plan.md:74:Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-ghcr-org-r3/plan.md:60:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ghcr-org-r3 1 [--rojo] '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`
.superpowers/minimax/seg-ghcr-org-r3/plan.md:87:- `verificar.sh seg-ghcr-org-r3 final '~/bin/carga-segura seg-ghcr-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ghcr-org tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueTrasElCiTest.php'`.
.superpowers/minimax/seg-ghcr-org-r3/plan.md:88:- `verificar.sh seg-ghcr-org-r3 final 'red-team-fuzzer .'`
.superpowers/minimax/seg-ghcr-org-r3/plan.md:89:- `verificar.sh seg-ghcr-org-r3 final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consultar-v2/plan.md:28:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consultar-v2 1 --rojo '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php'`. Deben fallar c1, c5 (c1) y c6.
.superpowers/minimax/seg-consultar-v2/plan.md:38:- El Pest de arriba sin `--rojo`, junto con los tests existentes de consulta y código: `… seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/Publico/ConsultaConCredencialSucioTest.php <archivos que devuelve grep -rln "consulta.folio\|buscarConCodigo\|consulta.dato" tests>`.
.superpowers/minimax/seg-consultar-v2/plan.md:39:- `verificar.sh seg-consultar-v2 1 'git diff --exit-code d802c71f -- routes app/Support bootstrap resources/views'`
.superpowers/minimax/seg-consultar-v2/plan.md:47:Verificación: `verificar.sh seg-consultar-v2 2 '~/bin/carga-segura seg-consultar-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consultar tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-consultar-v2/plan.md:53:- `verificar.sh seg-consultar-v2 final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-consultar-v2/plan.md:54:- `verificar.sh seg-consultar-v2 final '~/bin/carga-segura seg-consultar-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-consultar-v2/plan.md:55:- `verificar.sh seg-consultar-v2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-consultar-v2/plan.md:65:Hotfix acotado con evidencia de la ronda anterior; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-telefono/plan.md:40:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-telefono 1 --rojo '~/bin/carga-segura seg-telefono-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefono tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php tests/Feature/Sitio/PortadaTest.php tests/Feature/Sitio/PreguntasFrecuentesTest.php tests/Feature/Publico/DisenoDeLaConsultaTest.php'`
.superpowers/minimax/seg-telefono/plan.md:48:Verificación (verde): el mismo Pest sin `--rojo`.
.superpowers/minimax/seg-telefono/plan.md:59:- `verificar.sh seg-telefono 2 'test "$(grep -rnw 1402 --exclude-dir={vendor,node_modules,.git,build,storage} -I . | grep -v "^./CHANGELOG.md:" | grep -v "defectos-encontrados.md\|PENDIENTE.md" | wc -l)" = 0'`. Las dos excepciones son solo las líneas históricas anotadas; si quedan otras, que sean las justificadas en `reporte.md`, y en ese caso ajustar el comando para excluirlas por archivo.
.superpowers/minimax/seg-telefono/plan.md:60:- `verificar.sh seg-telefono 2 '~/bin/carga-segura seg-telefono-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefono tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-telefono/plan.md:66:- `verificar.sh seg-telefono final '<el Pest de la Tarea 1>'`
.superpowers/minimax/seg-telefono/plan.md:67:- `verificar.sh seg-telefono final '~/bin/carga-segura seg-telefono-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-telefono/plan.md:68:- `verificar.sh seg-telefono final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-telefono/plan.md:78:Cambio acotado con decisión ya tomada; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-deps-menores/plan.md:30:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-deps-menores 1 '~/bin/carga-segura seg-deps-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-deps-20261129'` (suite completa verde)
.superpowers/minimax/seg-deps-menores/plan.md:31:- `verificar.sh seg-deps-menores 1 '~/bin/carga-segura seg-deps-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-deps-menores/plan.md:32:- `verificar.sh seg-deps-menores 1 'composer audit --locked'`
.superpowers/minimax/seg-deps-menores/plan.md:42:- `verificar.sh seg-deps-menores 2 'npm ci && npm run build'`
.superpowers/minimax/seg-deps-menores/plan.md:43:- `verificar.sh seg-deps-menores 2 'npx vitest run resources/app-terreno && npx tsc --noEmit'`
.superpowers/minimax/seg-deps-menores/plan.md:44:- `verificar.sh seg-deps-menores 2 'npm audit --package-lock-only'`
.superpowers/minimax/seg-deps-menores/plan.md:49:`verificar.sh seg-deps-menores final` con: la suite Pest completa (como en la Tarea 1), PHPStan, `npm run build`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.
.superpowers/minimax/seg-deps-menores/plan.md:60:Plan mecánico (actualización de lockfiles dentro de restricciones); se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-ubic-manual-r2/plan.md:26:   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ubic-manual-r2 1 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/PersonaTitularDeDatosTest.php'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:30:Verificación (verde): el mismo Pest sin `--rojo`.
.superpowers/minimax/seg-ubic-manual-r2/plan.md:45:   Rojo: `verificar.sh seg-ubic-manual-r2 2 --rojo '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/AnonimizarDenunciantesTest.php'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:62:Verificación: `verificar.sh seg-ubic-manual-r2 3 '~/bin/carga-segura seg-ubicman-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ubic-manual tests/Feature/DocumentacionAlDiaTest.php'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:68:- `verificar.sh seg-ubic-manual-r2 final '<el Pest verde de la Tarea 2>'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:69:- `verificar.sh seg-ubic-manual-r2 final '~/bin/carga-segura seg-ubicman-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:70:- `verificar.sh seg-ubic-manual-r2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/seg-ubic-manual-r2/plan.md:80:Ronda acotada por hallazgos de revisión, con una decisión de retención del arquitecto documentada; se sella con ARQ_CRITICA_PLAN=0.
.superpowers/minimax/seg-terreno-autorizar/plan.md:16:  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-terreno-autorizar <N|final> [--rojo] '<comando>'`
.superpowers/minimax/seg-terreno-autorizar/plan.md:66:`verificar.sh seg-terreno-autorizar 1 --rojo '<PEST> tests/Feature/AudioDeTerrenoAlcanceDelIncidenteTest.php'`
.superpowers/minimax/seg-terreno-autorizar/plan.md:91:Verificación (todas con `verificar.sh seg-terreno-autorizar 1 '<comando>'`, salida esperada 0):
.superpowers/minimax/seg-terreno-autorizar/plan.md:114:`verificar.sh seg-terreno-autorizar 2 --rojo '<PEST> tests/Feature/TerrenoAutorizaAntesDeValidarTest.php'`
.superpowers/minimax/seg-terreno-autorizar/plan.md:167:Verificación (todas con `verificar.sh seg-terreno-autorizar 2 '<comando>'`, salida esperada 0):
.superpowers/minimax/seg-terreno-autorizar/plan.md:200:Verificación (con `verificar.sh seg-terreno-autorizar 3 '<comando>'`, salida esperada 0):
.superpowers/minimax/seg-terreno-autorizar/plan.md:207:Con `verificar.sh seg-terreno-autorizar final '<comando>'`, salida esperada 0 en cada uno:
.superpowers/minimax/seg-e2e-apk-r1/plan.md:47:**Rojo primero:** escribir el 17 y el 18 y registrar el rojo con `--rojo` (el 17 falla hoy). Después, el cambio y el verde con el comando idéntico.
.superpowers/minimax/seg-e2e-apk-r1/plan.md:50:- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-apk-r1 1 [--rojo] '~/bin/carga-segura seg-apk-vitest -- npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'`
.superpowers/minimax/seg-e2e-apk-r1/plan.md:51:- `verificar.sh seg-e2e-apk-r1 1 '~/bin/carga-segura seg-apk-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-apk tests/Feature/RastroSinDuplicadosTest.php'`
.superpowers/minimax/seg-e2e-apk-r1/plan.md:57:- `verificar.sh seg-e2e-apk-r1 final '~/bin/carga-segura seg-apk-vitest -- npx vitest run e2e/tests'`
.superpowers/minimax/seg-e2e-apk-r1/plan.md:58:- `verificar.sh seg-e2e-apk-r1 final 'red-team-fuzzer .'`
.superpowers/minimax/seg-e2e-apk-r1/plan.md:59:- `verificar.sh seg-e2e-apk-r1 final 'universal-pattern-detector --with-semgrep .'`
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:16:- Registrar cada verificación con `bash $S/verificar.sh reconocer-calles-anonimizados <N|final> [--rojo] '<comando>'`
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:145:bash $S/verificar.sh reconocer-calles-anonimizados 1 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php --filter="anonimizado a pedido"'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:147:bash $S/verificar.sh reconocer-calles-anonimizados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php tests/Feature/AnonimizarDenunciantesTest.php'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:148:bash $S/verificar.sh reconocer-calles-anonimizados 1 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Console/Commands/ReconocerCallesDeIncidentes.php'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:149:bash $S/verificar.sh reconocer-calles-anonimizados 1 './vendor/bin/pint --test app/Console/Commands/ReconocerCallesDeIncidentes.php tests/Feature/Calles/IncidenteConCalleTest.php'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:184:bash $S/verificar.sh reconocer-calles-anonimizados 2 '! grep -rn "PROHIBIDO.*reconocer-calles" docs app && grep -q "reconocer-calles" CHANGELOG.md && grep -q "IncidenteConCalleTest" docs/DESPLIEGUE.md'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:185:bash $S/verificar.sh reconocer-calles-anonimizados 2 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:197:bash $S/verificar.sh reconocer-calles-anonimizados final 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Calles/IncidenteConCalleTest.php tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/DocumentacionAlDiaTest.php'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:198:bash $S/verificar.sh reconocer-calles-anonimizados final 'red-team-fuzzer .'
.superpowers/minimax/reconocer-calles-anonimizados/plan.md:199:bash $S/verificar.sh reconocer-calles-anonimizados final 'universal-pattern-detector --with-semgrep .'
.superpowers/minimax/anonimizar-papelera/plan.md:47:Verificación (cada una con `bash $S/verificar.sh anonimizar-papelera 1 '<comando>'`):
.superpowers/minimax/anonimizar-papelera/plan.md:69:Verificación: `bash $S/verificar.sh anonimizar-papelera 2 '$PEST tests/Feature/DocumentacionAlDiaTest.php'` → verde.
.superpowers/minimax/anonimizar-papelera/plan.md:73:Con `bash $S/verificar.sh anonimizar-papelera final '<comando>'`: `red-team-fuzzer .` y
.superpowers/minimax/seg-e2e-develop-r1b/plan.md:51:Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-develop-r1b 1 [--rojo] '~/bin/carga-segura seg-e2e-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php'` (o la ruta del test de contrato que corresponda; si cambia, anótalo en reporte.md).
.superpowers/minimax/seg-e2e-develop-r1b/plan.md:62:- `verificar.sh seg-e2e-develop-r1b 2 [--rojo] '<comando exacto de Playwright que corre los 5 specs, igual al del CI>'`. El rojo se registra antes de corregir.
.superpowers/minimax/seg-e2e-develop-r1b/plan.md:63:- `verificar.sh seg-e2e-develop-r1b 2 '~/bin/carga-segura seg-e2e-vitest -- npx vitest run'`
.superpowers/minimax/seg-e2e-develop-r1b/plan.md:69:- `verificar.sh seg-e2e-develop-r1b final '~/bin/carga-segura seg-e2e-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature tests/Unit'`

exec
/bin/bash -lc "nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh | sed -n '1,240p'" in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 0ms:
     1	#!/usr/bin/env bash
     2	# verificar.sh: registra una verificación con su CÓDIGO DE SALIDA real.
     3	#
     4	# El constructor (minimax-construye.sh) deja con este script la evidencia de cada comando del
     5	# plan en <repo>/.superpowers/minimax/<slug>/verificacion.txt: la salida Y el código de salida.
     6	# Con `tee` el código se pierde (la tubería devuelve el del tee), y un verificacion.txt sin
     7	# código no distingue un test en verde de uno en rojo.
     8	#
     9	# Uso: bash verificar.sh <slug> <tarea|final> [--rojo] '<comando>'
    10	#
    11	#   <slug>    identificador de la tarea (^[a-z0-9][a-z0-9._-]*$)
    12	#   <tarea>   número de tarea del plan, o 'final' para la verificación de cierre
    13	#   --rojo    el comando TIENE que fallar (el test rojo del TDD): sale 0 si falló y 1 si pasó
    14	#   <comando> una sola cadena; se corre con `bash -c` en la raíz del repo
    15	#
    16	# Lo que queda escrito en verificacion.txt:
    17	#   ### VERIFICAR inicio tarea=<t> rojo=<0|1> cmd=<comando>
    18	#   <salida del comando>          (las líneas que empiezan con '### VERIFICAR' van con '| ' arriba)
    19	#   ### VERIFICAR fin tarea=<t> rojo=<0|1> exit=<código real del comando>
    20	#
    21	# Y lo MISMO, byte a byte, en el espejo: <estado>/minimax-arquitecto/<id>/<slug>/verificacion.espejo.
    22	# El espejo vive fuera del repo: es lo que permite a la compuerta de entrega distinguir un
    23	# verificacion.txt que escribió verificar.sh de uno editado, recortado o renombrado a mano.
    24	#
    25	# Salidas: el código del comando (sin --rojo); 0 si el comando falló y 1 si pasó (con --rojo);
    26	# 64 si el slug, la tarea o el comando no valen; 75 si hay otra verificación del mismo slug en
    27	# curso; 65 si verificacion.txt tiene un bloque abierto (la verificación anterior se cortó).
    28	#
    29	# El comando se evalúa con `bash -c` a propósito: es el comando de verificación del plan, con
    30	# la misma confianza que el código que verifica (lo corre el constructor, que ya ejecuta
    31	# comandos del plan con permisos abiertos). No es entrada de un usuario externo: aceptar el
    32	# comando como una sola cadena es lo que permite tuberías y `set -o pipefail` en la verificación.
    33	set -uo pipefail
    34	
    35	error() { printf 'verificar.sh: %s\n' "$*" >&2; }
    36	
    37	# La última marca de verificacion.txt (línea y texto): los deja _hay_bloque_abierto.
    38	MARCA_NUM=""
    39	MARCA_LINEA=""
    40	
    41	# _con_prefijo: pasa la salida del comando tal cual, pero con '| ' delante de las líneas que
    42	# empiezan por '### VERIFICAR': un comando no puede falsificar una marca del protocolo.
    43	_con_prefijo() {
    44	  local linea
    45	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    46	    if [[ "$linea" == '### VERIFICAR'* ]]; then
    47	      printf '| %s\n' "$linea"
    48	    else
    49	      printf '%s\n' "$linea"
    50	    fi
    51	  done
    52	}
    53	
    54	# _anexar: anexa una línea a verificacion.txt Y al espejo, con los mismos bytes y en el mismo
    55	# orden. Si el espejo no se puede escribir, avisa y sigue: el espejo nunca cambia el resultado
    56	# de una verificación.
    57	_anexar() {
    58	  printf '%s\n' "$1" >> "$verificacion" || { error "no se pudo escribir en $verificacion"; exit 1; }
    59	  if [[ -n "$ESPEJO" ]]; then
    60	    printf '%s\n' "$1" >> "$ESPEJO" 2>/dev/null || error "no se pudo escribir el espejo $ESPEJO"
    61	  fi
    62	}
    63	
    64	# _hay_bloque_abierto <verificacion.txt>: verdadero si la última marca del archivo es un 'inicio'
    65	# sin su 'fin' (la verificación anterior se cortó: el constructor murió, lo mataron o se terminó
    66	# la cuota). Deja el número de línea y el texto de esa marca en MARCA_NUM y MARCA_LINEA.
    67	_hay_bloque_abierto() {
    68	  local archivo="$1" n=0 linea
    69	  MARCA_NUM=""
    70	  MARCA_LINEA=""
    71	  [[ -f "$archivo" ]] || return 1
    72	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    73	    n=$((n + 1))
    74	    # Solo cuentan las marcas del protocolo: las líneas '| ### VERIFICAR ...' son salida del
    75	    # comando, no marcas.
    76	    if [[ "$linea" == '### VERIFICAR '* ]]; then
    77	      MARCA_NUM="$n"
    78	      MARCA_LINEA="$linea"
    79	    fi
    80	  done < "$archivo"
    81	  [[ "$MARCA_LINEA" == '### VERIFICAR inicio '* ]]
    82	}
    83	
    84	if (( $# < 3 )); then
    85	  error "uso: verificar.sh <slug> <tarea|final> [--rojo] '<comando>'"
    86	  exit 64
    87	fi
    88	slug="$1"
    89	tarea="$2"
    90	shift 2
    91	rojo=0
    92	if [[ "${1:-}" == "--rojo" ]]; then
    93	  rojo=1
    94	  shift
    95	fi
    96	if (( $# < 1 )) || [[ -z "${1:-}" ]]; then
    97	  error "falta el comando a verificar"
    98	  exit 64
    99	fi
   100	comando="$1"
   101	
   102	[[ "$slug" =~ ^[a-z0-9][a-z0-9._-]*$ ]] || { error "slug inválido: '$slug'"; exit 64; }
   103	[[ "$tarea" =~ ^[0-9]+$ || "$tarea" == "final" ]] || { error "tarea inválida: '$tarea'"; exit 64; }
   104	
   105	raiz="$(git rev-parse --show-toplevel 2>/dev/null)" || {
   106	  error "no se está dentro de un repo git"
   107	  exit 64
   108	}
   109	verificacion="$raiz/.superpowers/minimax/$slug/verificacion.txt"
   110	mkdir -p "$(dirname "$verificacion")" || { error "no se pudo crear $(dirname "$verificacion")"; exit 1; }
   111	# El comando se corre en la raíz del repo, no en el subdirectorio desde el que se invocó.
   112	cd "$raiz" || { error "no se pudo entrar en la raíz del repo ($raiz)"; exit 1; }
   113	
   114	# El espejo: la misma evidencia, byte a byte, pero FUERA del repo. La ruta es la del estado del
   115	# slug, la misma que calcula comun.sh:iniciar (id = basename de la raíz + sha256 de su realpath).
   116	# Si no se puede escribir, se avisa y se sigue: el espejo nunca cambia el resultado de la
   117	# verificación, solo deja la evidencia sin contraste.
   118	id="$(basename "$raiz")-$(printf '%s' "$(realpath "$raiz")" | sha256sum | cut -c1-12)"
   119	ruta_espejo="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id/$slug/verificacion.espejo"
   120	espejo_dir="$(dirname "$ruta_espejo")"
   121	ESPEJO=""
   122	
   123	# El candado: una sola verificación por slug a la vez. Vive en el estado del slug (fuera del repo);
   124	# si ese directorio no se pudo crear, al lado de verificacion.txt, con un nombre que no casa con
   125	# 'verificacion*' (la compuerta de entrega rechaza la evidencia hermana).
   126	lock_fd=""
   127	candidatos=()
   128	mkdir -p "$espejo_dir" 2>/dev/null && candidatos+=("$espejo_dir/verificar.lock")
   129	candidatos+=("$(dirname "$verificacion")/.verificar.lock")
   130	for cand in "${candidatos[@]}"; do
   131	  ( : >> "$cand" ) 2>/dev/null || continue
   132	  exec {lock_fd}>>"$cand" || continue
   133	  break
   134	done
   135	if [[ -z "$lock_fd" ]]; then
   136	  error "no se pudo crear el candado de verificación"
   137	  exit 1
   138	fi
   139	# El candado vive hasta que el script termina. Si no se obtiene, hay otra verificación del mismo
   140	# slug en curso: esta no anexa nada y no es un bloque cortado.
   141	if ! flock -n "$lock_fd"; then
   142	  error "otra verificación en curso para $slug; espera a que termine."
   143	  exit 75
   144	fi
   145	
   146	# Un bloque abierto: la última marca de verificacion.txt es un 'inicio' sin su 'fin'. Anexar
   147	# encima lo deja peor (la compuerta lo rechaza tarde); la única salida es rehacer con un slug r2.
   148	if _hay_bloque_abierto "$verificacion"; then
   149	  mensaje="bloque abierto en verificacion.txt (línea $MARCA_NUM: $MARCA_LINEA): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero."
   150	  error "$mensaje"
   151	  printf '%s verificar.sh: %s\n' "$(date -Iseconds)" "$mensaje" >> "$(dirname "$verificacion")/bloqueo.md" \
   152	    || error "no se pudo escribir el bloqueo en $(dirname "$verificacion")/bloqueo.md"
   153	  exit 65
   154	fi
   155	
   156	# El espejo se abre recién después de las guardas: mientras no se verificó nada, no se escribe.
   157	if : >> "$ruta_espejo" 2>/dev/null; then
   158	  ESPEJO="$ruta_espejo"
   159	else
   160	  error "no se pudo escribir el espejo $ruta_espejo"
   161	fi
   162	
   163	# El comando va en una sola línea: un salto de línea en el medio rompería el protocolo.
   164	cmd_linea="$(printf '%s' "$comando" | tr '\n' ' ')"
   165	_anexar "$(printf '### VERIFICAR inicio tarea=%s rojo=%d cmd=%s' "$tarea" "$rojo" "$cmd_linea")"
   166	
   167	# El código de salida real del comando (no el de la tubería): lo escribe el propio comando.
   168	finc="$(mktemp "${TMPDIR:-/tmp}/verificar.XXXXXX")" || { error "no se pudo crear el temporal"; exit 1; }
   169	trap 'rm -f "$finc"' EXIT
   170	# Los destinos del tee: el archivo del repo y el espejo. Los dos reciben los mismos bytes.
   171	destinos=(-a "$verificacion")
   172	if [[ -n "$ESPEJO" ]]; then
   173	  destinos+=(-a "$ESPEJO")
   174	fi
   175	{ bash -c "$comando" 2>&1; printf '%s' "$?" > "$finc"; } | _con_prefijo | tee "${destinos[@]}"
   176	rc="$(cat "$finc" 2>/dev/null || echo 1)"
   177	[[ "$rc" =~ ^[0-9]+$ ]] || rc=1
   178	
   179	_anexar "$(printf '### VERIFICAR fin tarea=%s rojo=%d exit=%s' "$tarea" "$rojo" "$rc")"
   180	
   181	if (( rojo == 1 )); then
   182	  # El test rojo del TDD: si el comando pasó, la prueba no probó nada.
   183	  (( rc != 0 )) && exit 0
   184	  exit 1
   185	fi
   186	exit "$rc"

exec
/bin/bash -lc 'if [ -n "${S:-}" ]; then printf '"'S=%s\\n' \""'$S"; else echo '"'S no está definido en este entorno'; fi; test -x /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh && echo verifier-executable" in /home/cesar/ai-worktrees/asterisk-endurecido-r3
 succeeded in 0ms:
S no está definido en este entorno
verifier-executable

codex
Las mutaciones m01–m18 están bien escritas y aplican a las líneas actuales; m00 es el control positivo. En realidad son 18 mutaciones negativas + 1 prueba base.

1. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:182-190` — c2, c4 y c11 exigen literales exactos, pero no su ubicación YAML. Un constructor puede poner `runs-on`, `timeout-minutes`, `group` o `cancel-in-progress` en otro bloque. Corrección: extraer explícitamente `jobs.imagen`, `concurrency` y el paso activo de checkout; exigir allí las líneas exactas y cardinalidad única.

2. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:191-203` — c12 no rechaza pasos adicionales. Un paso nuevo con `run: true` y sin `set -euo pipefail` conserva el conteo 11 y pasa todos los criterios. Corrección: exigir la secuencia exacta de los 12 pasos permitidos, o al menos exactamente 11 bloques `run:` activos y ningún paso adicional; añadir esa mutación.

3. `infra/asterisk/tests/ci-imagen.bats:18-43` y `.superpowers/minimax/asterisk-endurecido-r4/plan.md:191-196` — `_inicio` busca anclas en todo el archivo y toma la primera coincidencia, incluidos comentarios o bloques irrelevantes. Corrección: resolver anclas únicamente dentro de bloques `run:` activos y exigir una coincidencia única; añadir una mutación de colisión de ancla.

4. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:169-173` — la prueba roja de Tarea 1 no elimina `actionlint`; m04 puede aparecer como detectada solo por c10 cuando `actionlint` está instalado. Corrección exacta: usar `env PATH=/usr/bin:/bin bats ...` también en la verificación roja.

5. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:205,213,221` — se afirma que no hace falta `actionlint`, pero se ejecuta incondicionalmente y se espera código 0; sin instalarlo devuelve 127. Corrección: quitar esa verificación obligatoria o envolverla en `if command -v actionlint; then ...; else ...; fi`.

VEREDICTO: OBJECIONES
tokens used
71.104
Las mutaciones m01–m18 están bien escritas y aplican a las líneas actuales; m00 es el control positivo. En realidad son 18 mutaciones negativas + 1 prueba base.

1. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:182-190` — c2, c4 y c11 exigen literales exactos, pero no su ubicación YAML. Un constructor puede poner `runs-on`, `timeout-minutes`, `group` o `cancel-in-progress` en otro bloque. Corrección: extraer explícitamente `jobs.imagen`, `concurrency` y el paso activo de checkout; exigir allí las líneas exactas y cardinalidad única.

2. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:191-203` — c12 no rechaza pasos adicionales. Un paso nuevo con `run: true` y sin `set -euo pipefail` conserva el conteo 11 y pasa todos los criterios. Corrección: exigir la secuencia exacta de los 12 pasos permitidos, o al menos exactamente 11 bloques `run:` activos y ningún paso adicional; añadir esa mutación.

3. `infra/asterisk/tests/ci-imagen.bats:18-43` y `.superpowers/minimax/asterisk-endurecido-r4/plan.md:191-196` — `_inicio` busca anclas en todo el archivo y toma la primera coincidencia, incluidos comentarios o bloques irrelevantes. Corrección: resolver anclas únicamente dentro de bloques `run:` activos y exigir una coincidencia única; añadir una mutación de colisión de ancla.

4. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:169-173` — la prueba roja de Tarea 1 no elimina `actionlint`; m04 puede aparecer como detectada solo por c10 cuando `actionlint` está instalado. Corrección exacta: usar `env PATH=/usr/bin:/bin bats ...` también en la verificación roja.

5. `.superpowers/minimax/asterisk-endurecido-r4/plan.md:205,213,221` — se afirma que no hace falta `actionlint`, pero se ejecuta incondicionalmente y se espera código 0; sin instalarlo devuelve 127. Corrección: quitar esa verificación obligatoria o envolverla en `if command -v actionlint; then ...; else ...; fi`.

VEREDICTO: OBJECIONES
