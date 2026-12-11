# Crítica de cobro-flow-r12: Codex, 4-dic (veredicto literal)

Voy a leer el plan completo, resolver cada referencia `archivo:línea` contra el estado actual del repositorio y revisar coherencia de verificaciones, dependencias y seguridad. No modificaré archivos, no ejecutaré tests ni haré llamadas de red.
exec
/bin/bash -lc "sed -n '1,240p' .superpowers/minimax/cobro-flow-r12/plan.md" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
# Plan: cobro-flow-r12 (hefesto-bundle): las negaciones de los bats del PR #16 hacen fallar el test

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** (tests de los workflows con token y del arnés de pagos
Flow). Rama `feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`,
HEAD y base de sellado `b1c00c3fa717202b6931a3b4d124a6a96059c792` (PR #16 a develop).

## Crítica del plan: primero Opus (`sellar`, 4 objeciones, incorporadas); después Codex por la directiva de César del 4-dic (crítica y revisión rotan Codex → agy → Copilot → Claude). Su veredicto literal queda en `.superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md`. Se sella con ARQ_CRITICA_PLAN=0 por la excepción vigente: crítica registrada y objeciones incorporadas.

## Datos de cliente: no

## Diagnóstico

- bats corre cada test con `set -e`, y bash no aplica `errexit` a un comando negado con `!`. Por eso una línea
  `! cmd` que no es la última del test nunca lo hace fallar. Lo probé con bats 1.13.0: `! true` seguido de `true` da
  `ok`, mientras que `if true; then false; fi` seguido de `true` da `not ok`.
- El PR #16 (`060a4dd..b1c00c3`) agrega 18 de esas líneas. Entre ellas están las guardas de seguridad de los workflows
  (`pull_request_target`, `HEFESTO_READ_TOKEN`, `secrets.`, `token:`) y la del secreto en el log del arnés
  (`secreto-abc123`). 16 de ellas son aserciones mudas; las 2 que cierran su test (`harness-esperar.bats:57` y
  `harness-pki-permisos.bats:29`) sí deciden el resultado y se uniforman con la misma forma. Las 18:
  - `tests/estaticos/ci-n8n.bats:31,32,41,42,45,46,47,101,134,135`
  - `tests/estaticos/harness-creds-n8n.bats:11`
  - `tests/estaticos/harness-esperar.bats:19,34,54,56,57`
  - `tests/estaticos/harness-pki-permisos.bats:28,29`
- La crítica de `cobro-flow-final` (objeción 7) señaló el problema, y también la de r11 (objeción 1). Las líneas
  previas al PR (`tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`) existen desde antes de `060a4dd` y
  quedan fuera de alcance.
- Arreglo mecánico: cada `! X` pasa a `if X; then false; fi`, con la misma indentación y el mismo `X` literal.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un cambio mecánico de 18 líneas de tests.

## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)

- Constructor: **MiniMax** (`minimax-construye.sh`, con entorno mínimo), por la directiva de César del 4-dic: MiniMax construye todo, también lo sensible. Revisa Codex y confirma agy.
- Sin Docker (este plan no tiene `## Docker permitido`). Prohibido cualquier `*_OMITIR`.
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
- Solo se tocan las 18 líneas listadas en el diagnóstico y el archivo nuevo `tests/estaticos/sin-negacion-muda.bats`.
  No se cambia ningún `X`, ni otra línea, ni el código bajo prueba.
- **Si la línea base (antes del Rojo) falla**, es un fallo de entorno: escribir
  `.superpowers/minimax/cobro-flow-r12/bloqueo.md` con la salida, no convertir nada, y terminar.
- **Si la línea base pasó y, al convertir, algún test pasa a `not ok`**, eso revela un defecto real que el `!` mudo
  escondía. En ese caso, no tocar la aserción ni el código: escribir `.superpowers/minimax/cobro-flow-r12/bloqueo.md` con el nombre del test y su
  salida, no commitear, y terminar.
- Los bats corren con `env LC_ALL=C`. Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
  `verificacion.txt` solo lo anexa `verificar.sh`. Todo comando con
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: las negaciones de los bats del PR fallan de verdad

Archivos: `tests/estaticos/sin-negacion-muda.bats` (nuevo), `tests/estaticos/ci-n8n.bats`,
`tests/estaticos/harness-creds-n8n.bats`, `tests/estaticos/harness-esperar.bats`,
`tests/estaticos/harness-pki-permisos.bats`.

Primero el test, `tests/estaticos/sin-negacion-muda.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# Bajo el set -e de bats, una línea `! cmd` que no es la última del test nunca falla: la aserción queda muda.
# Los bats del PR #16 niegan con `if cmd; then false; fi` (bats 1.13.0: `! true` seguido de otra línea da ok).

@test "los bats del PR #16 no usan negaciones mudas" {
  cd "$BATS_TEST_DIRNAME/../.."
  run grep -nE '^[[:space:]]*! ' tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats
  [ "$status" = 1 ]
  [ -z "$output" ]
}
```

Línea base, antes de todo (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`

Rojo, antes de tocar las 18 líneas (código distinto de 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 --rojo 'env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats'`

Implementación: en cada una de las 18 líneas del diagnóstico, `<sangría>! X` queda como
`<sangría>if X; then false; fi`. Por ejemplo, `  ! grep -qF '| tee' <<<"$r"` queda
`  if grep -qF '| tee' <<<"$r"; then false; fi`.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = "$(printf "%s\n" "$o" | sed -n "s/^1\.\.//p")"'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/sin-negacion-muda.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "test: las negaciones de los bats del PR fallan de verdad bajo set -e" "Bajo el set -e de bats, una línea ! cmd que no es la última del test nunca falla, así que 16 aserciones del PR (entre ellas las guardas del token en los workflows y del secreto en el log del arnés) eran mudas; las 2 que cierran su test se uniforman con la misma forma. Ahora las 18 niegan con if cmd; then false; fi, y un test estático impide que vuelvan." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'test "$(git rev-list --count b1c00c3..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "test: las negaciones de los bats del PR fallan de verdad bajo set -e" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/sin-negacion-muda.bats " && d="$(git diff -U0 HEAD~1 HEAD -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)" && test "$(printf "%s\n" "$d" | grep -cE "^-[^-]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[^+]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^-[[:space:]]*! ")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[[:space:]]*if .*; then false; fi$")" = 18 && test "$(printf "%s\n" "$d" | sed -nE "s/^-([[:space:]]*)! (.*)$/\1if \2; then false; fi/p")" = "$(printf "%s\n" "$d" | sed -nE "s/^\+([^+])/\1/p")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Cada `<cmd>` va envuelto en `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final '<cmd>'`, de a uno y en orden; la salida esperada es 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r12-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r12-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint`
7. `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" && gitleaks git --redact --log-opts="b1c00c3..HEAD" . && test -z "$(git status --porcelain)" && test "$(git log --format=%B b1c00c3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto (lo registra el ARQUITECTO tras el push de la rama del PR #16; `GH_TOKEN` se obtiene dentro del comando y nunca
se imprime). Salida esperada 0, con los dos jobs de `ci.yml` en `pass`:
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Las negaciones previas al PR: `tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`.
- Cualquier otro cambio.

PLAN_LISTO

codex
El plan ya deja claro el alcance declarado: 18 conversiones, un test estático nuevo y verificaciones con varios supuestos de entorno. Ahora estoy comprobando cada línea citada y, además, las expresiones exactas de los comandos contra sus herramientas y archivos reales, sin ejecutarlos.
exec
/bin/bash -lc "git status --short && printf '%s\\n' '--- archivos ---' && rg --files tests/estaticos .superpowers/minimax/cobro-flow-r12 | sort && printf '%s\\n' '--- referencias de negación ---' && rg -n '"'^'"\\s*"'! '"' tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/n8n.bats tests/estaticos/n8n-nodos.bats" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
--- archivos ---
.superpowers/minimax/cobro-flow-r12/critica-plan.md
.superpowers/minimax/cobro-flow-r12/plan.md
tests/estaticos/break-glass.bats
tests/estaticos/ci-n8n.bats
tests/estaticos/claves.bats
tests/estaticos/contrato-flow-clave-token.bats
tests/estaticos/contrato-flow-pago.bats
tests/estaticos/dedicado-guardas.bats
tests/estaticos/dedicado.bats
tests/estaticos/e2e-n8n-workflow.bats
tests/estaticos/errores.bats
tests/estaticos/esqueleto.bats
tests/estaticos/fixture-registro.bats
tests/estaticos/guia-2fa.bats
tests/estaticos/harness-creds-n8n.bats
tests/estaticos/harness-esperar.bats
tests/estaticos/harness-pki-permisos.bats
tests/estaticos/lease-y-eventos.bats
tests/estaticos/makefile.bats
tests/estaticos/n8n-auditoria.bats
tests/estaticos/n8n-dominio-quitar.bats
tests/estaticos/n8n-mantenimiento.bats
tests/estaticos/n8n-nodos.bats
tests/estaticos/n8n.bats
tests/estaticos/odoo-cli.bats
tests/estaticos/postgres-roles.bats
tests/estaticos/ruteo.bats
tests/estaticos/secretos.bats
tests/estaticos/seguridad.bats
tests/estaticos/sin-redirecciones.bats
tests/estaticos/verificar-tap.bats
tests/estaticos/wp-cli.bats
tests/estaticos/x-seguridad.bats
--- referencias de negación ---
tests/estaticos/n8n-nodos.bats:78:  ! grep -Eq '^(NODE_FUNCTION_ALLOW_BUILTIN|NODE_FUNCTION_ALLOW_EXTERNAL|N8N_RUNNERS_ENABLED)=' "$ENV_PROD" "$HARNESS"
tests/estaticos/harness-esperar.bats:19:  ! grep -q 'salida-1\|error-1' <<<"$output"
tests/estaticos/harness-esperar.bats:34:  ! grep -qx '\[harness\]   | 30' <<<"$output"
tests/estaticos/harness-esperar.bats:54:  ! grep -q 'otro-hf-x-host\|hfAx-host' <<<"$output"
tests/estaticos/harness-esperar.bats:56:  ! grep -q 'hf-x-pg |' <<<"$output"
tests/estaticos/harness-esperar.bats:57:  ! grep -q 'secreto-abc123' <<<"$output"
tests/estaticos/harness-creds-n8n.bats:11:  ! grep -qF 'docker cp "$R/creds.json"' "$H"
tests/estaticos/n8n.bats:28:  ! grep -Eq '^n8n-nodes-base\.(code|function|functionItem|executeCommand|ssh(-?shell)?|readWriteFile|localFileTrigger|git)$' <<<"$output"
tests/estaticos/n8n.bats:34:  ! grep -Ev "$permitidos" <<<"$output"
tests/estaticos/n8n.bats:54:  ! grep -Ev '^(flow/__FLOW_SEGMENTO__/(confirmacion|suscripcion) false|puente/:provider/:tenant true|interno/[a-z-]+ true)$' <<<"$output"
tests/estaticos/n8n.bats:514:  ! grep -q "ORDER BY p.updated_at" <<<"$r"
tests/estaticos/ci-n8n.bats:31:  ! grep -qF '= 18' <<<"$r"
tests/estaticos/ci-n8n.bats:32:  ! grep -qF '| tee' <<<"$r"
tests/estaticos/ci-n8n.bats:41:    ! grep -qF 'pull_request_target' "$f"
tests/estaticos/ci-n8n.bats:42:    ! grep -qF 'HEFESTO_READ_TOKEN' "$f"
tests/estaticos/ci-n8n.bats:45:      ! grep -qF 'secrets.' "$f"
tests/estaticos/ci-n8n.bats:46:      ! grep -qF 'repository:' "$f"
tests/estaticos/ci-n8n.bats:47:      ! grep -qF 'token:' "$f"
tests/estaticos/ci-n8n.bats:101:  ! grep -qF 'ls -d tests' "$CI"
tests/estaticos/ci-n8n.bats:134:  ! grep -qF '| sudo tar' <<<"$r"
tests/estaticos/ci-n8n.bats:135:  ! grep -qF '| tar' <<<"$r"
tests/estaticos/harness-pki-permisos.bats:28:  ! grep -qF 'ca.key" "$R/pki-servidor' "$H"
tests/estaticos/harness-pki-permisos.bats:29:  ! grep -qF 'ca.key" "$R/pki-ded-servidor' "$H"

exec
/bin/bash -lc 'for f in tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/n8n.bats tests/estaticos/n8n-nodos.bats; do echo "===== $f ====="; nl -ba "$f"; done' in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
===== tests/estaticos/ci-n8n.bats =====
     1	#!/usr/bin/env bats
     2	# El contrato de Flow y la regresión de 01-flow-procesar corren en un job obligatorio con Docker en GitHub Actions
     3	# (nunca en el Xeon). Los hallazgos sin arreglo corren solo en un workflow manual, fuera de los checks del PR.
     4	
     5	setup() {
     6	  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
     7	  CI="$RAIZ/.github/workflows/ci.yml"
     8	  PEND="$RAIZ/.github/workflows/n8n-pendientes.yml"
     9	  FIX="$RAIZ/.github/workflows/fixture-registro.yml"
    10	}
    11	
    12	yq_py() { python3 -c 'import json,sys,yaml; d=yaml.safe_load(open(sys.argv[1])); d["on"]=d.pop(True, d.get("on")); print(json.dumps(d))' "$1"; }
    13	
    14	@test "ci n8n: job obligatorio con nombre estable, ubuntu-latest, con tope de tiempo y sin continue-on-error" {
    15	  j="$(yq_py "$CI")"
    16	  [ "$(jq -r '.jobs["n8n-contrato-flow"].name' <<<"$j")" = "n8n contrato Flow (contenedores)" ]
    17	  [ "$(jq -r '.jobs["n8n-contrato-flow"]["runs-on"]' <<<"$j")" = ubuntu-latest ]
    18	  [ "$(jq -r '.jobs["n8n-contrato-flow"]["timeout-minutes"]' <<<"$j")" -le 60 ]
    19	  [ "$(jq -r '.jobs["n8n-contrato-flow"]["continue-on-error"] // "no"' <<<"$j")" = no ]
    20	}
    21	
    22	@test "ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh con el filtro del contrato y la regresión" {
    23	  j="$(yq_py "$CI")"
    24	  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]' <<<"$j")" = false ]
    25	  jq -e '[.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("sha256sum --quiet -c SHA256SUMS"))] | length == 1' <<<"$j" >/dev/null
    26	  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_FILTRO' <<<"$j")" = '^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)' ]
    27	  r="$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .run' <<<"$j")"
    28	  grep -qF 'tests/n8n/correr.sh >"$RUNNER_TEMP/n8n.tap" || rc=$?' <<<"$r"
    29	  grep -qF 'test "$rc" = 0' <<<"$r"
    30	  grep -qF 'tests/n8n/verificar_tap.sh "$RUNNER_TEMP/n8n.tap"' <<<"$r"
    31	  ! grep -qF '= 18' <<<"$r"
    32	  ! grep -qF '| tee' <<<"$r"
    33	  [ "$(jq -r '.jobs["n8n-contrato-flow"] | tostring | contains("secrets.")' <<<"$j")" = false ]
    34	}
    35	
    36	@test "ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos" {
    37	  local f files=()
    38	  shopt -s nullglob
    39	  files=("$RAIZ"/.github/workflows/*.yml "$RAIZ"/.github/workflows/*.yaml)
    40	  for f in "${files[@]}"; do
    41	    ! grep -qF 'pull_request_target' "$f"
    42	    ! grep -qF 'HEFESTO_READ_TOKEN' "$f"
    43	    j="$(yq_py "$f")"
    44	    if jq -e '.on | type == "object" and has("pull_request")' <<<"$j" >/dev/null; then
    45	      ! grep -qF 'secrets.' "$f"
    46	      ! grep -qF 'repository:' "$f"
    47	      ! grep -qF 'token:' "$f"
    48	      jq -e 'all(.jobs[].steps[]? | select((.uses // "") | startswith("actions/checkout@")); .with["persist-credentials"] == false)' <<<"$j" >/dev/null
    49	    fi
    50	  done
    51	  j="$(yq_py "$CI")"
    52	  [ "$(jq -r '.jobs | has("fixture-registro-origen")' <<<"$j")" = false ]
    53	}
    54	
    55	@test "ci n8n: la fixture se compara con el origen solo a mano o en push a main, bajo el environment e2e-n8n" {
    56	  local o
    57	  j="$(yq_py "$FIX")"
    58	  o="$(cut -d@ -f2 "$RAIZ/tests/n8n/fixtures/hefesto-registro/ORIGEN")"
    59	  [ "$o" = 8b69ea366c4180949f081d03fa8b0baf9db38d31 ]
    60	  [ "$(jq -r '.on | keys | join(",")' <<<"$j")" = push,workflow_dispatch ]
    61	  [ "$(jq -c '.on.push' <<<"$j")" = '{"branches":["main"]}' ]
    62	  [ "$(jq '.jobs | length' <<<"$j")" = 1 ]
    63	  [ "$(jq -r '.jobs[].name' <<<"$j")" = "Fixture hefesto-registro igual al origen" ]
    64	  [ "$(jq -r '.jobs[]."runs-on"' <<<"$j")" = ubuntu-latest ]
    65	  [ "$(jq -r '.jobs[]."timeout-minutes"' <<<"$j")" -le 15 ]
    66	  [ "$(jq -r '.jobs[].environment' <<<"$j")" = e2e-n8n ]
    67	  [ "$(jq -c '.permissions' <<<"$j")" = '{"contents":"read"}' ]
    68	  [ "$(jq -c '.jobs[] | .permissions' <<<"$j")" = '{"contents":"read"}' ]
    69	  [ "$(jq -r '.jobs[]."continue-on-error" // "no"' <<<"$j")" = no ]
    70	  [ "$(jq -c '[.jobs[].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]] | unique' <<<"$j")" = '[false]' ]
    71	  [ "$(grep -o 'secrets\.[A-Za-z0-9_]*' "$FIX" | LC_ALL=C sort | uniq -c | awk '{print $1, $2}')" = '1 secrets.REGISTRO_READ_TOKEN' ]
    72	  [ "$(jq -r '[.jobs[] | ((.env // {}) | tostring), (.steps[] | ((.env // {}) | tostring))] | any(contains("secrets."))' <<<"$j")" = false ]
    73	  r="$(jq -c '.jobs[].steps[] | select(.with.repository != null) | .with' <<<"$j")"
    74	  [ "$(jq -r .repository <<<"$r")" = Hefesto-spa/hefesto-registro ]
    75	  [ "$(jq -r .ref <<<"$r")" = "$o" ]
    76	  [ "$(jq -r .token <<<"$r")" = '${{ secrets.REGISTRO_READ_TOKEN }}' ]
    77	  [ "$(jq -r '.["ssh-key"] // "ninguna"' <<<"$r")" = ninguna ]
    78	  [ "$(jq -r .path <<<"$r")" = .origen/hefesto-registro ]
    79	  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .env.HEFESTO_REGISTRO' <<<"$j")" = '${{ github.workspace }}/.origen/hefesto-registro' ]
    80	  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .run' <<<"$j")" = 'tests/n8n/fixture_registro.sh' ]
    81	}
    82	
    83	@test "ci n8n: toda acción de los workflows está fijada por SHA de 40 hex" {
    84	  local f
    85	  for f in "$CI" "$PEND" "$FIX"; do
    86	    [ "$(grep -cE '^[[:space:]]*(- )?uses:' "$f")" -ge 1 ]
    87	    [ "$(grep -E '^[[:space:]]*(- )?uses:' "$f" | grep -cvE 'uses: [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@[0-9a-f]{40} # v[0-9.]+$')" = 0 ] || { grep -nE 'uses:' "$f"; return 1; }
    88	  done
    89	  [ "$(grep -cF 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$CI")" = 2 ]
    90	  [ "$(grep -cF 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$FIX")" = 2 ]
    91	  [ "$(grep -cF 'actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0' "$CI")" = 1 ]
    92	}
    93	
    94	@test "ci n8n: el job sin servicios externos sigue excluyendo los bats con Docker (tests/n8n y tests/n8n-pendientes)" {
    95	  j="$(yq_py "$CI")"
    96	  s="$(jq -c '[.jobs.pruebas.steps[] | select((.run // "") | startswith("bats "))]' <<<"$j")"
    97	  [ "$(jq length <<<"$s")" = 1 ]
    98	  [ "$(jq -r '.[0].run | rtrimstr("\n")' <<<"$s")" = 'bats --recursive tests/!(n8n|n8n-pendientes)' ]
    99	  [ "$(jq -r '.[0].shell' <<<"$s")" = 'bash -O extglob -eo pipefail {0}' ]
   100	  [[ "$(jq -r '.[0].name' <<<"$s")" == *e2e-n8n.yml* ]]
   101	  ! grep -qF 'ls -d tests' "$CI"
   102	  run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n|n8n-pendientes)' _ "$RAIZ"
   103	  [ "$status" -eq 0 ]
   104	  [[ "$output" == *tests/estaticos* ]]
   105	  [[ "$output" != *tests/n8n* ]]
   106	  grep -qF 'bats --recursive $(filter-out tests/n8n tests/n8n-pendientes,$(wildcard tests/*))' "$RAIZ/Makefile"
   107	}
   108	
   109	@test "ci n8n: los pendientes corren solo a mano (workflow_dispatch) en un job con nombre propio" {
   110	  j="$(yq_py "$PEND")"
   111	  [ "$(jq -r '.on | if type == "object" then keys | join(",") else . end' <<<"$j")" = workflow_dispatch ]
   112	  [ "$(jq -r '.jobs[].name' <<<"$j")" = "n8n hallazgos pendientes Flow (no obligatorio)" ]
   113	  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_RUTA' <<<"$j")" = tests/n8n-pendientes ]
   114	  [ "$(grep -c 'secrets\.' "$PEND")" = 0 ]
   115	}
   116	
   117	@test "ci n8n: correr.sh acepta BATS_RUTA relativa a la raíz y por omisión corre tests/n8n" {
   118	  grep -qF '"$RAIZ/${BATS_RUTA:-tests/n8n}"' "$RAIZ/tests/n8n/correr.sh"
   119	}
   120	
   121	@test "ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir" {
   122	  local r sha tar a rutas
   123	  j="$(yq_py "$CI")"
   124	  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.VERSION' <<<"$j")" = 8.30.1 ]
   125	  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.SHA256' <<<"$j")" = 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb ]
   126	
   127	  r="$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .run' <<<"$j")"
   128	  grep -qF 'curl -fsSL -o' <<<"$r"
   129	  grep -qF 'sha256sum -c -' <<<"$r"
   130	  grep -qF 'tar -xzf' <<<"$r"
   131	  sha="$(grep -nF 'sha256sum -c -' <<<"$r" | cut -d: -f1)"
   132	  tar="$(grep -nF 'tar -xzf' <<<"$r" | cut -d: -f1)"
   133	  [ "$sha" -lt "$tar" ]
   134	  ! grep -qF '| sudo tar' <<<"$r"
   135	  ! grep -qF '| tar' <<<"$r"
   136	
   137	  a='gitleaks_${VERSION}_linux_x64.tar.gz'
   138	  [ "$(grep -oF 'a="gitleaks_${VERSION}_linux_x64.tar.gz"' <<<"$r" | wc -l)" = 1 ]
   139	  grep -qF '/v${VERSION}/$a"' <<<"$r"
   140	  [ "$(grep -oF '"$RUNNER_TEMP/$a"' <<<"$r" | wc -l)" = 3 ]
   141	  rutas="$(grep -oE '\$RUNNER_TEMP/[^[:space:]\"]+' <<<"$r" | LC_ALL=C sort -u)"
   142	  [ "$rutas" = '$RUNNER_TEMP/$a' ]
   143	}
===== tests/estaticos/harness-creds-n8n.bats =====
     1	#!/usr/bin/env bats
     2	# harness.sh: las credenciales de prueba entran a n8n por stdin (docker exec -i), como hace scripts/n8n-importar.sh.
     3	# Con docker cp, el archivo conserva el uid del runner y el modo 600 (umask 077), y n8n, que corre con su propio
     4	# usuario, no puede leerlo: el job de contenedores caía en import:credentials (PR #16, corrida 47314947751).
     5	
     6	setup() {
     7	  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
     8	}
     9	
    10	@test "harness: las credenciales de prueba entran a n8n por stdin, no con docker cp" {
    11	  ! grep -qF 'docker cp "$R/creds.json"' "$H"
    12	  e="$(grep -nxF "  docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json' <\"\$R/creds.json\" # por stdin, como n8n-importar.sh: el archivo nace del usuario de n8n (docker cp conserva el uid del runner)" "$H" | cut -d: -f1)"
    13	  g="$(grep -nF ']'"'"' >"$R/creds.json"' "$H" | cut -d: -f1)"
    14	  i="$(grep -nF 'n8n import:credentials --input=/tmp/creds.json' "$H" | cut -d: -f1)"
    15	  [ "$(printf '%s\n' "$e" | grep -c .)" = 1 ]
    16	  [ "$(printf '%s\n' "$g" | grep -c .)" = 1 ]
    17	  [ "$(printf '%s\n' "$i" | grep -c .)" = 1 ]
    18	  [ "$g" -lt "$e" ]
    19	  [ "$e" -lt "$i" ]
    20	}
    21	
    22	@test "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n" {
    23	  B="$BATS_TEST_TMPDIR"
    24	  mkdir -p "$B/bin" "$B/dest" "$B/r"
    25	  cat >"$B/bin/docker" <<'EOF'
    26	#!/bin/sh
    27	printf '%s\n' "$*" >>"$DEST/llamadas"
    28	[ "$1 $2 $3 $4 $5" = "exec -i hf-x-n8n sh -c" ] || exit 9
    29	exec sh -c "$(printf '%s' "$6" | sed "s#/tmp/#$DEST/#g")"
    30	EOF
    31	  chmod +x "$B/bin/docker"
    32	  printf '{"secreto":"valor-de-prueba"}\n' >"$B/r/creds.json"
    33	  linea="$(grep -F "docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json'" "$H" || true)"
    34	  [ -n "$linea" ]
    35	  ( export DEST="$B/dest" PATH="$B/bin:$PATH"; R="$B/r"; N8N=hf-x-n8n; eval "$linea" )
    36	  cmp "$B/r/creds.json" "$B/dest/creds.json"
    37	  [ "$(stat -c %a "$B/dest/creds.json")" = 600 ]
    38	  [ "$(wc -l <"$B/dest/llamadas")" = 1 ]
    39	}
===== tests/estaticos/harness-esperar.bats =====
     1	#!/usr/bin/env bats
     2	# harness.sh: si `esperar` agota el tiempo, deja en el log la salida del último intento y el estado de los contenedores
     3	# de la corrida, con los secretos de la corrida tapados. Sin eso, el CI solo dice «tiempo agotado» y no hay forma de
     4	# saber por qué no levantó el servicio (PR #16, corrida 47304886389).
     5	
     6	setup() {
     7	  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
     8	  eval "$(sed -n -e '/^log() {/p' -e '/^esperar() {/,/^}/p' "$RAIZ/tests/n8n/harness.sh")"
     9	  unset P
    10	  for v in $(compgen -v S_); do unset "$v"; done
    11	}
    12	
    13	@test "harness: esperar agotado muestra stdout y stderr del último intento, no de los anteriores" {
    14	  run esperar prueba 2 sh -c 'n=$(cat "$1" 2>/dev/null || echo 0); n=$((n+1)); echo "$n" >"$1"; echo "salida-$n"; echo "error-$n" >&2; exit 7' _ "$BATS_TEST_TMPDIR/contador"
    15	  [ "$status" -eq 1 ]
    16	  [[ "$output" == *"tiempo agotado esperando prueba"* ]]
    17	  grep -qx '\[harness\]   | salida-2' <<<"$output"
    18	  grep -qx '\[harness\]   | error-2' <<<"$output"
    19	  ! grep -q 'salida-1\|error-1' <<<"$output"
    20	}
    21	
    22	@test "harness: esperar con éxito no imprime nada" {
    23	  run esperar prueba 2 sh -c 'echo ruido; echo mas-ruido >&2; exit 0'
    24	  [ "$status" -eq 0 ]
    25	  [ -z "$output" ]
    26	}
    27	
    28	@test "harness: esperar recorta la salida del último intento a sus 20 líneas finales" {
    29	  run esperar prueba 1 sh -c 'seq 1 50 >&2; exit 1'
    30	  [ "$status" -eq 1 ]
    31	  [ "$(grep -c '^\[harness\]   | ' <<<"$output")" = 20 ]
    32	  grep -qx '\[harness\]   | 50' <<<"$output"
    33	  grep -qx '\[harness\]   | 31' <<<"$output"
    34	  ! grep -qx '\[harness\]   | 30' <<<"$output"
    35	}
    36	
    37	@test "harness: esperar agotado muestra solo los contenedores del prefijo y los logs del despachador, con los secretos tapados" {
    38	  mkdir -p "$BATS_TEST_TMPDIR/bin"
    39	  cat >"$BATS_TEST_TMPDIR/bin/docker" <<'EOF'
    40	#!/bin/sh
    41	case "$1" in
    42	  ps) printf '%s\n' 'hf-x-host Exited (1) 2 seconds ago' 'hf-x-pg Up 1 minute' 'otro-hf-x-host Up 1 hour' 'hfAx-host Up 1 hour' ;;
    43	  logs) for a; do c="$a"; done; echo "arranque fallido en $c con secreto-abc123" ;;
    44	esac
    45	EOF
    46	  chmod +x "$BATS_TEST_TMPDIR/bin/docker"
    47	  P=hf-x
    48	  S_PRUEBA=secreto-abc123
    49	  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run esperar despachador 1 sh -c 'echo "curl: fallo con secreto-abc123" >&2; exit 35'
    50	  [ "$status" -eq 1 ]
    51	  grep -qx '\[harness\]   | curl: fallo con \[secreto\]' <<<"$output"
    52	  grep -qx '\[harness\]   ps | hf-x-host Exited (1) 2 seconds ago' <<<"$output"
    53	  grep -qx '\[harness\]   ps | hf-x-pg Up 1 minute' <<<"$output"
    54	  ! grep -q 'otro-hf-x-host\|hfAx-host' <<<"$output"
    55	  grep -qx '\[harness\]   hf-x-host | arranque fallido en hf-x-host con \[secreto\]' <<<"$output"
    56	  ! grep -q 'hf-x-pg |' <<<"$output"
    57	  ! grep -q 'secreto-abc123' <<<"$output"
    58	}
===== tests/estaticos/harness-pki-permisos.bats =====
     1	#!/usr/bin/env bats
     2	# harness.sh: el despachador corre como hefesto-ops (otro uid) y lee su PKI en /etc/hefesto-dispatcher. La PKI nace con
     3	# umask 077: si el directorio y los .pem no se abren antes del docker cp, en los runners de GitHub el despachador muere
     4	# con PermissionError en load_cert_chain (PR #16, corrida 47310447269).
     5	
     6	setup() {
     7	  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
     8	}
     9	
    10	# abrir <dir>: la línea exacta que deja legible la copia de la PKI de un despachador (solo los tres archivos, sin comodín).
    11	abrir() {
    12	  printf '  chmod 755 "$R/%s" && chmod 644 "$R/%s/ca.pem" "$R/%s/server.pem" "$R/%s/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI' "$1" "$1" "$1" "$1"
    13	}
    14	
    15	@test "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp" {
    16	  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
    17	    d="${par%%:*}" o="${par#*:}"
    18	    m="$(grep -nxF "  mkdir \"\$R/$d\" && cp \"\$R/$o/ca.pem\" \"\$R/$o/server.pem\" \"\$R/$o/server.key\" \"\$R/$d/\"" "$H" | cut -d: -f1)"
    19	    a="$(grep -nxF "$(abrir "$d")" "$H" | cut -d: -f1)"
    20	    c="$(grep -nF "docker cp \"\$R/$d/.\"" "$H" | cut -d: -f1)"
    21	    [ "$(printf '%s\n' "$m" | grep -c .)" = 1 ]
    22	    [ "$(printf '%s\n' "$a" | grep -c .)" = 1 ]
    23	    [ "$(printf '%s\n' "$c" | grep -c .)" = 1 ]
    24	    [ "$m" -lt "$a" ]
    25	    [ "$a" -lt "$c" ]
    26	    [ "$(grep -cF "\"\$R/$d" "$H")" = 3 ]
    27	  done
    28	  ! grep -qF 'ca.key" "$R/pki-servidor' "$H"
    29	  ! grep -qF 'ca.key" "$R/pki-ded-servidor' "$H"
    30	}
    31	
    32	@test "harness: con umask 077, las líneas reales de copia y apertura dejan cada directorio en 755, sus tres archivos en 644 y la llave de la CA fuera" {
    33	  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
    34	    d="${par%%:*}" o="${par#*:}"
    35	    R="$BATS_TEST_TMPDIR/r-$d"
    36	    copia="$(grep -F "  mkdir \"\$R/$d\" && cp " "$H")"
    37	    apertura="$(grep -F "  chmod 755 \"\$R/$d\"" "$H" || true)"
    38	    [ -n "$copia" ]
    39	    ( umask 077
    40	      mkdir -p "$R/$o" && touch "$R/$o/ca.pem" "$R/$o/server.pem" "$R/$o/server.key" "$R/$o/ca.key"
    41	      eval "$copia"
    42	      eval "$apertura" )
    43	    [ "$(stat -c %a "$R/$d")" = 755 ]
    44	    [ "$(cd "$R/$d" && ls | LC_ALL=C sort | tr '\n' ' ')" = "ca.pem server.key server.pem " ]
    45	    for f in ca.pem server.pem server.key; do [ "$(stat -c %a "$R/$d/$f")" = 644 ]; done
    46	    [ "$(stat -c %a "$R/$o/ca.key")" = 600 ]
    47	  done
    48	}
===== tests/estaticos/n8n.bats =====
     1	#!/usr/bin/env bats
     2	# Workflows de n8n versionados (n8n/workflows): reglas que se comprueban sin docker (corren en `make test`).
     3	# Las pruebas de punta a punta, con n8n de verdad, están en tests/n8n (make test-n8n).
     4	
     5	load ../lib/comun
     6	
     7	WF="$RAIZ/n8n/workflows"
     8	
     9	# ninguna <grep…>: falla si el grep encuentra algo (un `! grep` a mitad de un @test de bats no falla nunca).
    10	ninguna() { if "$@" >/dev/null; then echo "coincidencia inesperada: $*" >&2; return 1; fi; }
    11	
    12	@test "n8n: hay workflows, todos son JSON válido, con id único y el archivo nombrado por su prefijo" {
    13	  local n ids f
    14	  n="$(find "$WF" -name '*.json' | wc -l)"
    15	  [ "$n" -ge 10 ]
    16	  ids="$(for f in "$WF"/*.json; do jq -er .id "$f"; done | sort)"
    17	  [ "$(sort -u <<<"$ids" | wc -l)" = "$n" ]
    18	  for f in "$WF"/*.json; do
    19	    [[ "$(jq -r '.name | split(" ")[0]' "$f").json" == "$(basename "$f")" ]] || { echo "nombre: $f"; return 1; }
    20	    # n8n guarda el nombre en un varchar(128): uno más largo hace fallar `n8n import:workflow` entero
    21	    jq -e '.name | length <= 128' "$f" >/dev/null || { echo "nombre de más de 128 caracteres: $f"; return 1; }
    22	  done
    23	}
    24	
    25	@test "n8n: CERO nodos de IA y CERO Code/Function nodes (regla del prompt 4)" {
    26	  run jq -r '.nodes[].type' "$WF"/*.json
    27	  ninguna grep -Eiq 'langchain|openai|anthropic|lmchat|gemini|mistral|ollama|agent|aitransform|vectorstore|embedding' <<<"$output"
    28	  ! grep -Eq '^n8n-nodes-base\.(code|function|functionItem|executeCommand|ssh(-?shell)?|readWriteFile|localFileTrigger|git)$' <<<"$output"
    29	}
    30	
    31	@test "n8n: solo tipos de nodo de una lista corta y auditada (sin nodos comunitarios)" {
    32	  run jq -r '.nodes[].type' "$WF"/*.json
    33	  local permitidos='^n8n-nodes-base\.(webhook|respondToWebhook|postgres|if|switch|set|httpRequest|crypto|executeWorkflow|executeWorkflowTrigger|extractFromFile|wait|noOp|stopAndError|scheduleTrigger|errorTrigger)$'
    34	  ! grep -Ev "$permitidos" <<<"$output"
    35	}
    36	
    37	@test "n8n: credenciales referidas solo por nombre (id null) y solo las documentadas en n8n/README.md" {
    38	  run "$RAIZ/scripts/n8n-verificar-secretos.sh" "$WF"
    39	  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
    40	  local c
    41	  for c in $(jq -r '.nodes[] | select(.credentials) | .credentials[].name' "$WF"/*.json | sort -u); do
    42	    grep -q "\`$c\`" "$RAIZ/n8n/README.md" || { echo "credencial sin documentar: $c"; return 1; }
    43	  done
    44	}
    45	
    46	@test "n8n: webhooks públicos solo las dos rutas de Flow (con marcador de segmento) y el buzón del puente (P); el resto bajo interno/ con cuerpo crudo" {
    47	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.webhook") | "\(.parameters.path) \(.parameters.options.rawBody // false)"' "$WF"/*.json
    48	  echo "$output"
    49	  [ "$(grep -c '^flow/' <<<"$output")" = 2 ]
    50	  grep -qx 'flow/__FLOW_SEGMENTO__/confirmacion false' <<<"$output"
    51	  grep -qx 'flow/__FLOW_SEGMENTO__/suscripcion false' <<<"$output"
    52	  [ "$(grep -c '^puente/' <<<"$output")" = 1 ]
    53	  grep -qx 'puente/:provider/:tenant true' <<<"$output"
    54	  ! grep -Ev '^(flow/__FLOW_SEGMENTO__/(confirmacion|suscripcion) false|puente/:provider/:tenant true|interno/[a-z-]+ true)$' <<<"$output"
    55	}
    56	
    57	@test "n8n: cada webhook interno pasa por zz-hmac antes de tocar el registro" {
    58	  local f
    59	  for f in "$WF"/*.json; do
    60	    jq -e '[.nodes[] | select(.type == "n8n-nodes-base.webhook" and (.parameters.path | startswith("interno/")))] | length == 0' "$f" >/dev/null && continue
    61	    jq -e '[.nodes[] | select(.type == "n8n-nodes-base.executeWorkflow" and .parameters.workflowId.value == "hfWfZzHmac000001")] | length >= 1' "$f" >/dev/null \
    62	      || { echo "sin zz-hmac: $f"; return 1; }
    63	  done
    64	}
    65	
    66	@test "n8n: los de entrada y zz-ejecutor (corre suelto, sin esperar) usan 99-errores; los demás zz-* no (los maneja quien llama)" {
    67	  local f
    68	  for f in "$WF"/*.json; do
    69	    case "$(basename "$f")" in
    70	      zz-ejecutor.json) jq -e '.settings.errorWorkflow == "hfWf99Errores001"' "$f" >/dev/null || { echo "$f"; return 1; } ;;
    71	      zz-*|99-*) jq -e '.settings.errorWorkflow == null' "$f" >/dev/null || { echo "$f"; return 1; } ;;
    72	      *) jq -e '.settings.errorWorkflow == "hfWf99Errores001"' "$f" >/dev/null || { echo "$f"; return 1; } ;;
    73	    esac
    74	  done
    75	}
    76	
    77	@test "n8n: los workflows que manejan valores secretos (zz-secretos, zz-flow, P, d1) no guardan historial" {
    78	  local f
    79	  for f in "$WF/zz-secretos.json" "$WF/zz-flow.json" "$WF/p-puente-buzon.json" "$WF/d1-export-link.json"; do
    80	    jq -e '.settings.saveDataSuccessExecution == "none" and .settings.saveDataErrorExecution == "none"' "$f" >/dev/null
    81	  done
    82	  # las credenciales del escrow (TLS mutuo) solo aparecen en los dos workflows que tocan el escrow
    83	  run jq -r 'select(.nodes[] | .credentials.httpSslAuth?.name == "secret-escrow-mtls") | .name' "$WF"/*.json
    84	  [ "$(sort -u <<<"$output" | wc -l)" = 2 ]   # zz-ejecutor (delete: sin valores) y zz-secretos (list/put)
    85	}
    86	
    87	# ── Hallazgo 1: el nodo SSH de n8n no verifica la llave del servidor y no se puede fijar (node-ssh sin hostVerifier;
    88	# la credencial sshPrivateKey no tiene campo de huella). Se reemplazó por HTTPS con TLS mutuo y CA fijada.
    89	@test "n8n: ningún workflow usa el nodo SSH ni una credencial SSH (no admiten fijar la llave del host)" {
    90	  run jq -r '[.nodes[] | select(.type | test("ssh"; "i"))] | length' "$WF"/*.json
    91	  ninguna grep -vx 0 <<<"$output"
    92	  run jq -r '.nodes[] | select(.credentials) | .credentials | keys[] | select(test("ssh"; "i"))' "$WF"/*.json
    93	  [ -z "$output" ]
    94	  # y la instancia no puede cargarlo aunque alguien lo agregue a mano
    95	  grep -q 'n8n-nodes-base.ssh' "$RAIZ/tests/n8n/harness.sh"
    96	}
    97	
    98	@test "n8n: toda llamada al despachador (ops/escrow) lleva su credencial de TLS mutuo con CA fijada y no relaja la verificación" {
    99	  run jq -s '[.[].nodes[] | select(.type == "n8n-nodes-base.httpRequest" and ((.parameters.url // "") | test("/v1/(ops|escrow)/")))]
   100	    | length >= 10 and all(.parameters.provideSslCertificates == true and .parameters.method == "POST" and .parameters.authentication == "none" and
   101	        (((.parameters.url | test("^=\\{\\{ .+\\.ops_dispatch_url \\+ .{1}/v1/ops/")) and .credentials.httpSslAuth.name == "ops-dispatch-mtls") or
   102	         ((.parameters.url | test("^=\\{\\{ .+\\.escrow_url \\+ .{1}/v1/escrow/")) and .credentials.httpSslAuth.name == "secret-escrow-mtls")))' "$WF"/*.json
   103	  [ "$output" = true ] || { echo "algún nodo del despachador sin mTLS/CA fijada"; return 1; }
   104	  # ningún nodo de ningún workflow acepta certificados inválidos
   105	  run jq -r '.. | objects | select(has("allowUnauthorizedCerts") or has("ignoreSSLIssues")) | "hay opción que relaja TLS"' "$WF"/*.json
   106	  [ -z "$output" ]
   107	}
   108	
   109	# ── Hallazgo 2: nada de `cd …` ni cadenas armadas a mano: solo <verbo> y argumentos, uno por uno (JSON).
   110	@test "n8n: los nodos del despachador envían solo {args:[…]} (más stdin en put); sin 'cd', cwd ni líneas de comando concatenadas" {
   111	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.httpRequest" and ((.parameters.url // "") | test("/v1/(ops|escrow)/"))) | .parameters.jsonBody' "$WF"/*.json
   112	  [ -n "$output" ]
   113	  ninguna grep -Ev '^=\{\{ JSON\.stringify\(\{ args: \[(String\(.*\))?(, .(reubicacion|entrega).)?\](, stdin: String\(.*\))? \}\) \}\}$' <<<"$output"
   114	  ninguna grep -Ei "'cd |cwd|;" <<<"$output"
   115	  run jq -r '.. | objects | select(has("cwd")) | "cwd"' "$WF"/*.json
   116	  [ -z "$output" ]
   117	}
   118	
   119	# ── Hallazgo 3: el valor secreto viaja por stdin (cuerpo HTTPS), nunca en la línea de comandos ni en la URL.
   120	@test "n8n: el valor secreto del escrow va solo en 'stdin'; los 'put' llevan exactamente [id, CLAVE] como argumentos" {
   121	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.httpRequest" and (.parameters.url // "" | test("/v1/escrow/. \\+ .put"))) | .parameters.jsonBody' "$WF"/*.json
   122	  # 3 contraseñas de BD (secrets.create), la key SMTP (mail.key), contraseña y token de Chatwoot (chatwoot.user) y las
   123	  # credenciales del bootstrap (admin de WordPress, admin de Odoo y API key de Odoo): el depósito real no tiene
   124	  # create/env, así que n8n genera cada valor y lo deposita así, uno por uno.
   125	  [ "$(wc -l <<<"$output")" = 9 ]
   126	  ninguna grep -Ev "^=\\{\\{ JSON\\.stringify\\(\\{ args: \\[String\\(\\\$\\('Entrada'\\)\\.first\\(\\)\\.json\\.client_id\\), String\\('(WP_DB_PASSWORD|WP_DB_ROOT_PASSWORD|ODOO_DB_PASSWORD|RESEND_SMTP_KEY|CHATWOOT_INTEGRACION_PASSWORD|CHATWOOT_INTEGRACION_TOKEN|WP_ADMIN_PASSWORD|ODOO_ADMIN_PASSWORD|ODOO_API_KEY)'\\)\\], stdin: String\\(\\\$\\('[^']+'\\)\\.first\\(\\)\\.json\\.[A-Za-z_.]+( \\+ 'Aa1\\.')?\\) \\}\\) \\}\\}\$" <<<"$output"
   127	  # y solo zz-secretos deposita valores (sin historial)
   128	  run jq -r 'select([.nodes[] | select((.parameters.url // "") | test("/v1/escrow/. \\+ .put"))] | length > 0) | .id' "$WF"/*.json
   129	  [ "$output" = hfWfZzSecretos01 ]
   130	  # ningún otro nodo del despachador lleva stdin (salvo bootstrap, brand-apply y coolify env: pruebas de abajo)
   131	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.httpRequest" and ((.parameters.url // "") | test("/v1/(ops|escrow)/")) and ((.parameters.url // "") | test("/v1/escrow/. \\+ .put|/v1/ops/. \\+ .(bootstrap|brand-apply)") | not)) | .parameters.jsonBody | select(test("String\\(.env.\\)") | not)' "$WF"/*.json
   132	  [ -n "$output" ]
   133	  ninguna grep -q stdin <<<"$output"
   134	  # y ningún valor de respuesta de Resend/Chatwoot entra en una URL
   135	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.httpRequest" and ((.parameters.url // "") | test("/v1/(ops|escrow)/"))) | .parameters.url' "$WF"/*.json
   136	  ninguna grep -Eq 'body\.(token|access_token)' <<<"$output"
   137	}
   138	
   139	@test "n8n: bootstrap y brand-apply mandan su entrada por stdin; bootstrap solo desde zz-secretos (sin historial), brand-apply sin secretos" {
   140	  # bootstrap: solo zz-secretos lo llama, con [client_id, wp|odoo] y el stdin que arma «bundle.bootstrap: plan»
   141	  run jq -r 'select(.id != "hfWfZzSecretos01") | .nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .bootstrap")) | .name' "$WF"/*.json
   142	  [ -z "$output" ]
   143	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .bootstrap")) | .parameters.jsonBody' "$WF/zz-secretos.json"
   144	  [ "$(wc -l <<<"$output")" = 2 ]
   145	  grep -qF "String('wp')], stdin: String(\$('bundle.bootstrap: plan').first().json.stdin_wp)" <<<"$output"
   146	  grep -qF "String('odoo')], stdin: String(\$('bundle.bootstrap: plan').first().json.stdin_odoo)" <<<"$output"
   147	  # el ejecutor manda bundle.bootstrap a zz-secretos (y no tiene ya nodos propios del paso)
   148	  run jq -r '.nodes[] | select(.name | startswith("bundle.bootstrap")) | .name' "$WF/zz-ejecutor.json"
   149	  [ -z "$output" ]
   150	  jq -e '(.nodes[] | select(.name == "Paso") | .parameters.output | test("\"bundle\\.bootstrap\": 11")) and
   151	         (.connections.Paso.main[11][0].node == "Pasos con secretos (zz-secretos)")' "$WF/zz-ejecutor.json"
   152	  # brand-apply: un solo argumento y la marca del registro como stdin (nada del depósito ni de zz-secretos)
   153	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .brand-apply")) | .parameters.jsonBody' "$WF"/*.json
   154	  [ "$(wc -l <<<"$output")" = 1 ]
   155	  [[ "$output" == *"args: [String(\$('Reclamar paso').first().json.client_id)], stdin: String(JSON.stringify("* ]]
   156	  ninguna grep -Eiq 'password|api_key|token|Generar' <<<"$output"
   157	  # Coolify y el depósito reciben las credenciales del bootstrap solo si el host aceptó ESA entrada (iniciada u ok)
   158	  run jq -r '.nodes[] | select(.name | test("^bundle.bootstrap: ¿(wp|odoo) aceptada\\?$")) | .parameters.conditions.conditions[0].leftValue' "$WF/zz-secretos.json"
   159	  [ "$(grep -c "iniciada" <<<"$output")" = 2 ]
   160	  # y bundle.bootstrap tiene más intentos en la run de alta (bootstrap_en_curso los gasta mientras instala)
   161	  jq -r '.nodes[] | select(.name == "Crear run de alta") | .parameters.query' "$WF/a-alta.json" | grep -q "'bundle.bootstrap' THEN 8"
   162	}
   163	
   164	@test "n8n: el buzón de Flow inserta con ON CONFLICT sin objetivo (cubre el UNIQUE parcial provider+token_hash de la migración 0003)" {
   165	  run jq -r '.nodes[] | select(.name == "Guardar evento") | .parameters.query' "$WF/00-flow-buzon.json"
   166	  [ -n "$output" ]
   167	  grep -q 'ON CONFLICT DO NOTHING' <<<"$output"
   168	  ninguna grep -q 'ON CONFLICT *(' <<<"$output"
   169	  # solo 00 escribe token_hash: los demás inserts de webhook_events (token_hash NULL) quedan fuera del UNIQUE parcial
   170	  run jq -r '.nodes[] | select((.parameters.query // "") | test("INSERT INTO webhook_events[^;]*token_hash")) | .name' $(ls "$WF"/*.json | grep -v 00-flow-buzon)
   171	  [ -z "$output" ]
   172	}
   173	
   174	@test "n8n: gitleaks no encuentra nada en n8n/" {
   175	  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
   176	  run gitleaks detect --no-git --source "$RAIZ/n8n" --config "$RAIZ/.gitleaks.toml" --redact --no-banner
   177	  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
   178	}
   179	
   180	@test "n8n: el stub de ops-dispatch exige perfil ops|escrow y rechaza todo lo que no está en su lista blanca (126)" {
   181	  local s="$RAIZ/tests/n8n/stub/ops-dispatch"
   182	  export STUB_DIR="$BATS_TEST_TMPDIR"
   183	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s"
   184	  [ "$status" -eq 126 ]
   185	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s" root
   186	  [ "$status" -eq 126 ]
   187	  SSH_ORIGINAL_COMMAND='cd / ; tenant-host c1234567 basico' run sh "$s" ops
   188	  [ "$status" -eq 126 ]
   189	  SSH_ORIGINAL_COMMAND='tenant-host C1234567 basico' run sh "$s" ops
   190	  [ "$status" -eq 126 ]
   191	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 platino' run sh "$s" ops
   192	  [ "$status" -eq 126 ]
   193	  SSH_ORIGINAL_COMMAND='rm -rf /' run sh "$s" ops
   194	  [ "$status" -eq 126 ]
   195	  # los verbos del escrow no existen en el perfil ops, ni los de ops en el perfil escrow
   196	  SSH_ORIGINAL_COMMAND='put c1234567 WP_DB_PASSWORD' run sh "$s" ops
   197	  [ "$status" -eq 126 ]
   198	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s" escrow
   199	  [ "$status" -eq 126 ]
   200	  # el depósito real no tiene lectura: create y env ya no existen
   201	  SSH_ORIGINAL_COMMAND='env c1234567' run sh "$s" escrow
   202	  [ "$status" -eq 126 ]
   203	  SSH_ORIGINAL_COMMAND='create c1234567 basico' run sh "$s" escrow
   204	  [ "$status" -eq 126 ]
   205	  # render: exactamente 4 argumentos (contrato real); extra fuera de rango; export-link con '/' (el despachador no la deja pasar)
   206	  SSH_ORIGINAL_COMMAND='render c1234567 tienda basico none v1.2.3' run sh "$s" ops
   207	  [ "$status" -eq 126 ]
   208	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico 99' run sh "$s" ops
   209	  [ "$status" -eq 126 ]
   210	  SSH_ORIGINAL_COMMAND='export-link c1234567 exports/c1234567/x' run sh "$s" ops
   211	  [ "$status" -eq 126 ]
   212	  # coolify: como el real, solo operaciones cerradas; nada de uuids, rutas de la API ni compose
   213	  local c
   214	  for c in 'coolify' 'coolify api GET /services' 'coolify deploy c1234567' 'coolify proyecto' 'coolify proyecto C1234567' \
   215	    'coolify estado c1234567 s123' 'coolify inventario c1234567' 'coolify servicio c1234567 tienda basico' \
   216	    'coolify servicio c1234567 tienda platino none' 'coolify dominio c1234567 tienda' 'coolify env c1234567 WP_DB_PASSWORD'; do
   217	    SSH_ORIGINAL_COMMAND="$c" run sh "$s" ops
   218	    [ "$status" -eq 126 ] || { echo "aceptó [$c]"; return 1; }
   219	  done  # y sin el token del HOST (n8n nunca lo tiene) no llama a ningún Coolify
   220	  SSH_ORIGINAL_COMMAND='coolify proyecto c1234567' STUB_COOLIFY_URL='' STUB_COOLIFY_TOKEN='' run sh "$s" ops
   221	  [ "$status" -eq 1 ]
   222	  [ "$output" = '{"ok":false,"error":"sin_token_coolify"}' ]
   223	}
   224	
   225	@test "n8n: el stub de ops-dispatch rechaza 'cd …' y los metacaracteres de shell aunque el verbo sea válido (hallazgo 2)" {
   226	  local s="$RAIZ/tests/n8n/stub/ops-dispatch" c
   227	  export STUB_DIR="$BATS_TEST_TMPDIR"
   228	  for c in 'cd /srv' 'cd' 'cd /srv ; tenant-host c1234567 basico' 'tenant-host c1234567 basico; id' 'tenant-host c1234567 $(id)' \
   229	           'tenant-host c1234567 basico | cat' 'tenant-host c1234567 basico & id' 'tenant-host `id` basico' 'tenant-host c1234567 basico > x' \
   230	           $'tenant-host c1234567 basico\nid' 'tenant-host c1234567 *' 'tenant-host  c1234567 basico'; do
   231	    SSH_ORIGINAL_COMMAND="$c" run sh "$s" ops
   232	    [ "$status" -eq 126 ] || { echo "no rechazó: $c"; return 1; }
   233	  done
   234	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s" ops
   235	  [ "$status" -eq 0 ]
   236	  # salida con la forma del host real: sin restic (los respaldos son de otro rol)
   237	  jq -e '.ok and .host_tenant == "c1234567" and .plan == "basico" and .extra == 0 and (.disco_gib > 0) and (has("restic_repo") | not)' <<<"$output"
   238	  # almacenamiento extra en UNIDADES (tercer argumento); nunca achica
   239	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico 2' run sh "$s" ops
   240	  [ "$status" -eq 0 ]
   241	  jq -e '.extra == 2 and .accion == "crecido"' <<<"$output"
   242	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s" ops
   243	  [ "$status" -eq 1 ]
   244	  jq -e '.error == "reducir_no_soportado"' <<<"$output"
   245	  SSH_ORIGINAL_COMMAND='cuotas' run sh "$s" ops
   246	  jq -e '.tenants[0].id == "c1234567" and .tenants[0].montado' <<<"$output"
   247	}
   248	
   249	@test "n8n: el stub del depósito (perfil escrow) rechaza un valor en la línea de comandos, lo recibe solo por stdin y nunca lo devuelve (hallazgo 3)" {
   250	  local s="$RAIZ/tests/n8n/stub/ops-dispatch" valor="Sup3rSecretoDePrueba123"
   251	  export STUB_DIR="$BATS_TEST_TMPDIR" ESCROW_DIR="$BATS_TEST_TMPDIR/escrow" ESCROW_BIN="$RAIZ/tests/n8n/stub/hefesto-secret-escrow"
   252	  : >"$STUB_DIR/escrow.log"; : >"$STUB_DIR/ops.log"
   253	  # valor en la línea de comandos (como hacía SSH_ORIGINAL_COMMAND): 126, no se guarda y no queda en ningún registro
   254	  SSH_ORIGINAL_COMMAND="put c1234567 RESEND_SMTP_KEY $valor" run sh "$s" escrow </dev/null
   255	  [ "$status" -eq 126 ]
   256	  SSH_ORIGINAL_COMMAND="put c1234567 RESEND_SMTP_KEY $valor" run sh "$s" escrow <<<"$valor"
   257	  [ "$status" -eq 126 ]
   258	  [ ! -e "$ESCROW_DIR/c1234567" ]
   259	  # sin stdin, con dos líneas o de más de 4096 bytes: no se guarda
   260	  SSH_ORIGINAL_COMMAND='put c1234567 RESEND_SMTP_KEY' run sh "$s" escrow </dev/null
   261	  [ "$status" -ne 0 ]
   262	  SSH_ORIGINAL_COMMAND='put c1234567 RESEND_SMTP_KEY' run sh "$s" escrow <<<$'una\notra'
   263	  [ "$status" -ne 0 ]
   264	  SSH_ORIGINAL_COMMAND='put c1234567 RESEND_SMTP_KEY' run sh "$s" escrow < <(head -c 5000 /dev/zero | tr '\0' a)
   265	  [ "$status" -ne 0 ]
   266	  [ ! -e "$ESCROW_DIR/c1234567/RESEND_SMTP_KEY.age" ]
   267	  # por stdin: se guarda; una segunda vez no sobrescribe
   268	  SSH_ORIGINAL_COMMAND='put c1234567 RESEND_SMTP_KEY' run sh "$s" escrow <<<"$valor"
   269	  [ "$status" -eq 0 ] && jq -e '.stored == true' <<<"$output"
   270	  SSH_ORIGINAL_COMMAND='put c1234567 RESEND_SMTP_KEY' run sh "$s" escrow <<<"OtroValorDistinto99"
   271	  jq -e '.stored == false and .reason == "exists"' <<<"$output"
   272	  [ "$(cat "$ESCROW_DIR/c1234567/RESEND_SMTP_KEY.age")" = "$valor" ]
   273	  # list da solo nombres
   274	  SSH_ORIGINAL_COMMAND='list c1234567' run sh "$s" escrow
   275	  [ "$output" = '{"names":["RESEND_SMTP_KEY"]}' ]
   276	  # delete se niega mientras el tenant tenga disco en el host
   277	  SSH_ORIGINAL_COMMAND='tenant-host c1234567 basico' run sh "$s" ops
   278	  SSH_ORIGINAL_COMMAND='delete c1234567' run sh "$s" escrow
   279	  [ "$status" -eq 1 ] && jq -e '.error == "tenant_activo"' <<<"$output"
   280	  ninguna grep -rqF "$valor" "$STUB_DIR/escrow.log" "$STUB_DIR/ops.log"
   281	}
   282	
   283	@test "n8n: el stub de ops-dispatch: bootstrap y brand-apply leen su entrada por stdin, primero en curso y después ok" {
   284	  local s="$RAIZ/tests/n8n/stub/ops-dispatch"
   285	  export STUB_DIR="$BATS_TEST_TMPDIR"
   286	  : >"$STUB_DIR/ops.log"
   287	  local clave="ClaveDelStub$(printf 'x%.0s' {1..8})77"
   288	  SSH_ORIGINAL_COMMAND='bootstrap c1234567 wp' run sh "$s" ops <<<"$(jq -cn --arg c "$clave" '{slug: "tienda", admin_email: "a@b.example", site_title: "T", admin_password: $c}')"
   289	  [ "$status" -eq 1 ] && jq -e '.error == "bootstrap_en_curso" and .accion == "iniciada" and .app == "wp"' <<<"$output"
   290	  SSH_ORIGINAL_COMMAND='bootstrap c1234567 wp' run sh "$s" ops <<<'{"slug":"tienda","admin_email":"a@b.example","site_title":"T"}'
   291	  [ "$status" -eq 0 ] && jq -e '.ok and .app == "wp" and (.acciones | length > 0)' <<<"$output"
   292	  # odoo sin la base hecha y sin credenciales: requiere_entrada (no inventa una contraseña)
   293	  SSH_ORIGINAL_COMMAND='bootstrap c7654321 odoo' run sh "$s" ops <<<'{}'
   294	  [ "$status" -eq 1 ] && jq -e '.error == "requiere_entrada"' <<<"$output"
   295	  # brand-apply: solo <id>; la versión viene en el JSON
   296	  SSH_ORIGINAL_COMMAND='brand-apply c1234567 3' run sh "$s" ops <<<'{}'
   297	  [ "$status" -eq 126 ]
   298	  SSH_ORIGINAL_COMMAND='brand-apply c1234567' run sh "$s" ops <<<'{"version":3,"display_name":"T","primary_color":"#112233"}'
   299	  [ "$status" -eq 1 ] && jq -e '.error == "marca_en_curso"' <<<"$output"
   300	  SSH_ORIGINAL_COMMAND='brand-apply c1234567' run sh "$s" ops <<<'{"version":3,"display_name":"T","primary_color":"#112233"}'
   301	  [ "$status" -eq 0 ] && jq -e '.ok and .version == 3' <<<"$output"
   302	  ninguna grep -rqF "$clave" "$STUB_DIR/ops.log"
   303	}
   304	
   305	# Despachador HTTPS (stub): se prueba aquí con openssl y curl, sin docker. Es lo que fija la CA, exige certificado de
   306	# cliente, separa ops de escrow por CN y no deja pasar metacaracteres.
   307	preparar_despachador() {
   308	  local d="$BATS_TEST_TMPDIR/pki" i
   309	  mkdir -p "$d" "$BATS_TEST_TMPDIR/stubdir" "$BATS_TEST_TMPDIR/escrowdir"
   310	  openssl ecparam -name prime256v1 -genkey -noout -out "$d/ca.key"
   311	  openssl req -x509 -new -key "$d/ca.key" -sha256 -days 2 -subj /CN=test-ca -out "$d/ca.pem" \
   312	    -addext basicConstraints=critical,CA:TRUE -addext keyUsage=critical,keyCertSign
   313	  emitir() { # emitir <nombre> <CN> <usoClave> <san>
   314	    openssl ecparam -name prime256v1 -genkey -noout -out "$d/$1.key"
   315	    openssl req -new -key "$d/$1.key" -subj "/CN=$2" -out "$d/$1.csr"
   316	    printf 'basicConstraints=CA:FALSE\nextendedKeyUsage=%s\n%s\n' "$3" "$4" >"$d/$1.ext"
   317	    openssl x509 -req -in "$d/$1.csr" -CA "$d/ca.pem" -CAkey "$d/ca.key" -CAcreateserial -days 2 -sha256 -extfile "$d/$1.ext" -out "$d/$1.pem" 2>/dev/null
   318	  }
   319	  emitir server localhost serverAuth 'subjectAltName=DNS:localhost'
   320	  emitir ops n8n-ops clientAuth 'subjectAltName=DNS:ops'
   321	  emitir escrow n8n-escrow clientAuth 'subjectAltName=DNS:escrow'
   322	  # un cliente con certificado de OTRA CA
   323	  openssl ecparam -name prime256v1 -genkey -noout -out "$d/ajena.key"
   324	  openssl req -x509 -new -key "$d/ajena.key" -sha256 -days 2 -subj /CN=n8n-ops -out "$d/ajena.pem"
   325	  PUERTO=$((20000 + RANDOM % 20000))
   326	  DISPATCHER_DIR="$d" DISPATCHER_PORT="$PUERTO" DISPATCHER_LOG="$BATS_TEST_TMPDIR/dispatcher.log" \
   327	  DISPATCHER_OPS="$RAIZ/tests/n8n/stub/ops-dispatch" ESCROW_BIN="$RAIZ/tests/n8n/stub/hefesto-secret-escrow" \
   328	  STUB_DIR="$BATS_TEST_TMPDIR/stubdir" ESCROW_DIR="$BATS_TEST_TMPDIR/escrowdir" python3 "$RAIZ/tests/n8n/stub/dispatcher.py" 2>/dev/null &
   329	  DESPACHADOR_PID=$!
   330	  for i in $(seq 1 50); do ss -ltn 2>/dev/null | grep -q ":$PUERTO " && break; sleep 0.1; done
   331	  PKI="$d"
   332	}
   333	llamar() { # llamar <cert> <ruta> <json>
   334	  curl -sS --max-time 10 --cacert "$PKI/ca.pem" ${1:+--cert "$PKI/$1.pem" --key "$PKI/$1.key"} -X POST \
   335	    -H 'Content-Type: application/json' --data-binary "$3" -w '\n%{http_code}' "https://localhost:$PUERTO$2"
   336	}
   337	parar_despachador() { kill "$DESPACHADOR_PID" 2>/dev/null || true; wait "$DESPACHADOR_PID" 2>/dev/null || true; }
   338	
   339	@test "n8n: el despachador exige certificado de cliente de la CA fijada y reparte por CN (ops vs escrow)" {
   340	  preparar_despachador
   341	  # sin certificado de cliente: el handshake falla
   342	  run llamar "" /v1/ops/tenant-host '{"args":["c1234567","basico"]}'
   343	  [ "$status" -ne 0 ]
   344	  # certificado de otra CA: falla
   345	  run curl -sS --max-time 10 --cacert "$PKI/ca.pem" --cert "$PKI/ajena.pem" --key "$PKI/ajena.key" -X POST --data '{"args":[]}' "https://localhost:$PUERTO/v1/ops/tenant-host"
   346	  [ "$status" -ne 0 ]
   347	  # cliente de ops en la ruta del escrow (y al revés): 403
   348	  run llamar ops /v1/escrow/env '{"args":["c1234567"]}'
   349	  [[ "${lines[-1]}" == 403 ]]
   350	  run llamar escrow /v1/ops/tenant-host '{"args":["c1234567","basico"]}'
   351	  [[ "${lines[-1]}" == 403 ]]
   352	  # el cliente correcto llega al comando forzado
   353	  run llamar ops /v1/ops/tenant-host '{"args":["c1234567","basico"]}'
   354	  [[ "${lines[-1]}" == 200 ]]
   355	  jq -e '.code == 0 and (.stdout | fromjson | .host_tenant == "c1234567")' <<<"${lines[0]}"
   356	  # metacaracteres en un argumento: 400 y no llega al script
   357	  run llamar ops /v1/ops/tenant-host '{"args":["c1234567","basico; id"]}'
   358	  [[ "${lines[-1]}" == 400 ]]
   359	  run llamar ops /v1/ops/tenant-host '{"args":["c1234567 basico"],"stdin":""}'
   360	  [[ "${lines[-1]}" == 400 ]]
   361	  # stdin solo en el escrow y en ops/bootstrap y ops/brand-apply (como el despachador real), y nunca más de 4096 bytes
   362	  run llamar ops /v1/ops/tenant-host '{"args":["c1234567","basico"],"stdin":"x"}'
   363	  [[ "${lines[-1]}" == 400 ]]
   364	  run llamar ops /v1/ops/bootstrap "$(jq -cn '{args: ["c1234567", "wp"], stdin: ({slug: "tienda", admin_email: "a@b.example", site_title: "T", admin_password: "ClaveBootstrapDePrueba1"} | tojson)}')"
   365	  [[ "${lines[-1]}" == 200 ]]
   366	  jq -e '.code == 1 and (.stdout | fromjson | .accion == "iniciada")' <<<"${lines[0]}"
   367	  run llamar escrow /v1/escrow/put "$(jq -cn --arg v "$(head -c 4097 /dev/zero | tr '\0' a)" '{args: ["c1234567", "RESEND_SMTP_KEY"], stdin: $v}')"
   368	  [[ "${lines[-1]}" == 400 || "${lines[-1]}" == 413 ]]
   369	  # 'cd' como verbo pasa el filtro del despachador (alfabeto válido) y lo rechaza el comando forzado: 126
   370	  run llamar ops /v1/ops/cd '{"args":["srv"]}'
   371	  [[ "${lines[-1]}" == 200 ]]
   372	  jq -e '.code == 126' <<<"${lines[0]}"
   373	  # el secreto va por stdin y no queda en ningún registro; un valor como argumento no pasa
   374	  run llamar escrow /v1/escrow/put '{"args":["c1234567","RESEND_SMTP_KEY"],"stdin":"ValorSecretoDeLaPrueba99"}'
   375	  jq -e '.code == 0 and (.stdout | fromjson | .stored == true)' <<<"${lines[0]}"
   376	  run llamar escrow /v1/escrow/put '{"args":["c1234567","CHATWOOT_INTEGRACION_TOKEN","OtroValorEnLinea12345"]}'
   377	  jq -e '.code == 126' <<<"${lines[0]}"
   378	  # (bootstrap-*.json es lo que "aplicó" el stub del host, para comparar con Coolify en make test-n8n: no es un registro)
   379	  ninguna grep -rq --exclude='bootstrap-*.json' -e ValorSecretoDeLaPrueba99 -e OtroValorEnLinea12345 -e ClaveBootstrapDePrueba1 \
   380	    "$BATS_TEST_TMPDIR/dispatcher.log" "$BATS_TEST_TMPDIR/stubdir"
   381	  parar_despachador
   382	}
   383	
   384	
   385	
   386	@test "n8n: el stub de APIs no repite flowOrder tras /_control/reset y DELETE /_control/fail limpia solo las fallas" {
   387	  # 01 deduplica por payment:<flowOrder>:status:<n>; Flow nunca repite un flowOrder, así que un reset del stub
   388	  # a mitad de la suite tampoco puede hacerlo (el registro conserva los eventos: el alta siguiente quedaría ignored_duplicate).
   389	  python3 - "$RAIZ/tests/n8n/stub" <<'PY'
   390	import json, os, sys, threading, urllib.request
   391	from http.server import ThreadingHTTPServer
   392	from urllib.parse import urlencode
   393	os.environ.update(STUB_FLOW_API_KEY="k", STUB_FLOW_SECRET="s", STUB_CF_TOKEN="cf")
   394	sys.path.insert(0, sys.argv[1]); import stub  # noqa: E402
   395	srv = ThreadingHTTPServer(("127.0.0.1", 0), stub.Handler)
   396	threading.Thread(target=srv.serve_forever, daemon=True).start()
   397	base = f"http://127.0.0.1:{srv.server_address[1]}"
   398	def pedir(metodo, ruta, cuerpo=None, ctype="application/json", cab=None):
   399	    data = None
   400	    if cuerpo is not None:
   401	        data = (json.dumps(cuerpo) if ctype == "application/json" else urlencode(cuerpo)).encode()
   402	    req = urllib.request.Request(base + ruta, data=data, method=metodo, headers={"Content-Type": ctype, **(cab or {})})
   403	    try:
   404	        with urllib.request.urlopen(req) as r: return r.status, json.loads(r.read() or b"{}")
   405	    except urllib.error.HTTPError as e: return e.code, json.loads(e.read() or b"{}")
   406	def pago(orden):
   407	    p = {"apiKey": "k", "commerceOrder": orden, "amount": "1", "currency": "CLP", "subject": "x"}
   408	    p["s"] = stub.firma_flow(p)
   409	    st, r = pedir("POST", "/flow/payment/create", p, "application/x-www-form-urlencoded")
   410	    assert st == 200, (st, r); return r["flowOrder"]
   411	a = pago("o1"); b = pago("o2")
   412	assert b == a + 1, (a, b)
   413	assert pedir("POST", "/_control/reset")[0] == 200
   414	c = pago("o1")  # la orden vuelve a estar libre (estado nuevo) pero el id es nuevo
   415	assert c > b, f"flowOrder repetido tras reset: {c} (antes {a}, {b})"
   416	# DELETE /_control/fail quita las fallas inyectadas y nada más
   417	assert pedir("POST", "/_control/fail", {"service": "cloudflare", "method": "GET", "count": 5, "status": 500})[0] == 200
   418	cf = {"Authorization": "Bearer cf"}
   419	assert pedir("GET", "/cf/client/v4/zones/z/dns_records", cab=cf)[0] == 500
   420	assert pedir("DELETE", "/_control/fail")[0] == 200
   421	assert pedir("GET", "/cf/client/v4/zones/z/dns_records", cab=cf)[0] == 200
   422	d = pago("o3")
   423	assert d == c + 1, (c, d)
   424	PY
   425	}
   426	
   427	@test "n8n: el stub de APIs simula «Flow creó la orden y la respuesta se perdió» (despues) y demoras por ruta" {
   428	  python3 - "$RAIZ/tests/n8n/stub" <<'PY'
   429	import json, os, sys, threading, time, urllib.request
   430	from http.server import ThreadingHTTPServer
   431	from urllib.parse import urlencode
   432	os.environ.update(STUB_FLOW_API_KEY="k", STUB_FLOW_SECRET="s")
   433	sys.path.insert(0, sys.argv[1]); import stub  # noqa: E402
   434	srv = ThreadingHTTPServer(("127.0.0.1", 0), stub.Handler)
   435	threading.Thread(target=srv.serve_forever, daemon=True).start()
   436	base = f"http://127.0.0.1:{srv.server_address[1]}"
   437	def pedir(metodo, ruta, cuerpo=None, ctype="application/json"):
   438	    data = None
   439	    if cuerpo is not None:
   440	        data = (json.dumps(cuerpo) if ctype == "application/json" else urlencode(cuerpo)).encode()
   441	    req = urllib.request.Request(base + ruta, data=data, method=metodo, headers={"Content-Type": ctype})
   442	    try:
   443	        with urllib.request.urlopen(req) as r: return r.status, json.loads(r.read() or b"{}")
   444	    except urllib.error.HTTPError as e: return e.code, json.loads(e.read() or b"{}")
   445	def firmado(p):
   446	    p = dict(p, apiKey="k"); p["s"] = stub.firma_flow(p); return p
   447	def crear(orden):
   448	    return pedir("POST", "/flow/payment/create", firmado({"commerceOrder": orden, "amount": "1", "currency": "CLP", "subject": "x"}),
   449	                 "application/x-www-form-urlencoded")
   450	# despues: Flow procesa (la orden existe) pero n8n recibe el error
   451	assert pedir("POST", "/_control/fail", {"service": "flow", "path": "^/payment/create$", "count": 1, "status": 502, "despues": True})[0] == 200
   452	assert crear("o1")[0] == 502
   453	st, r = pedir("GET", "/flow/payment/getStatusByCommerceId?" + urlencode(firmado({"commerceOrder": "o1"})))
   454	assert st == 200 and r["status"] == 1, (st, r)
   455	# sin despues: la falla es antes (la orden no existe)
   456	assert pedir("POST", "/_control/fail", {"service": "flow", "path": "^/payment/create$", "count": 1, "status": 500})[0] == 200
   457	assert crear("o2")[0] == 500
   458	assert pedir("GET", "/flow/payment/getStatusByCommerceId?" + urlencode(firmado({"commerceOrder": "o2"})))[0] == 400
   459	# demora: la próxima llamada a esa ruta tarda; las demás no esperan detrás (la demora no toma el candado)
   460	assert pedir("POST", "/_control/delay", {"service": "flow", "path": "^/payment/create$", "count": 1, "seconds": 1.5})[0] == 200
   461	t = time.time(); assert crear("o3")[0] == 200; assert time.time() - t >= 1.4
   462	t = time.time(); assert crear("o4")[0] == 200; assert time.time() - t < 1
   463	assert pedir("DELETE", "/_control/fail")[0] == 200
   464	PY
   465	}
   466	
   467	# ── Catálogo completo de workflows.md (R, b, c, e, f, g, h, i, j, k, P) + d.5 ──────────────────────────────────────
   468	q() { jq -r '[.nodes[] | select(.type == "n8n-nodes-base.postgres") | .parameters.query] | join("\n;;\n")' "$WF/$1"; }
   469	
   470	@test "catálogo: cada workflow de workflows.md existe con su disparador (cron, webhook firmado, público o subworkflow)" {
   471	  disparadores() { jq -r '.nodes[] | select(.type | test("Trigger$|webhook$")) | "\(.type | sub("n8n-nodes-base."; "")) \(.parameters.path // "")"' "$WF/$1" | sort | paste -sd'|'; }
   472	  [ "$(disparadores r-reconciliacion-flow.json)" = "scheduleTrigger |webhook interno/reconciliar" ]
   473	  [ "$(disparadores b-cobranza.json)" = "executeWorkflowTrigger " ]
   474	  [ "$(disparadores c-trial.json)" = "executeWorkflowTrigger |scheduleTrigger |webhook interno/despertar|webhook interno/ultimo-login" ]
   475	  [ "$(disparadores e-referidos.json)" = "executeWorkflowTrigger " ]
   476	  [ "$(disparadores f-plantilla.json)" = "executeWorkflowTrigger " ]
   477	  [ "$(disparadores g-cambio-plan.json)" = "executeWorkflowTrigger |webhook interno/cambiar-plan" ]
   478	  [ "$(disparadores h-complementos.json)" = "executeWorkflowTrigger |webhook interno/complemento" ]
   479	  [ "$(disparadores i-cobros-unicos.json)" = "executeWorkflowTrigger |webhook interno/cobro-unico" ]
   480	  [ "$(disparadores i1-estudio-cobro.json)" = "webhook interno/estudio-cobro" ]
   481	  [ "$(disparadores i2-estudio-reembolso.json)" = "webhook interno/estudio-reembolso" ]
   482	  [ "$(disparadores j-control-diario.json)" = "executeWorkflowTrigger |scheduleTrigger |scheduleTrigger |webhook interno/control" ]
   483	  [ "$(disparadores k-ubicacion.json)" = "executeWorkflowTrigger " ]
   484	  [ "$(disparadores p-puente-buzon.json)" = "webhook puente/:provider/:tenant" ]
   485	  [ "$(disparadores d1-export-link.json)" = "webhook interno/export-link" ]
   486	  [ "$(disparadores m-marca.json)" = "webhook interno/marca" ]
   487	  # 02 delega las acciones programadas a sus dueños y 01 despacha los cobros a e, h, i
   488	  for id in hfWfBCobranza001 hfWfCTrial000001 hfWfGCambioPlan1 hfWfFPlantilla01; do
   489	    jq -e --arg id "$id" '[.nodes[] | select(.parameters.workflowId.value? == $id)] | length >= 1' "$WF/02-planificador.json" >/dev/null || { echo "02 no llama a $id"; return 1; }
   490	  done
   491	  for id in hfWfEReferidos01 hfWfHComplement1 hfWfICobroUnico1 hfWfAAlta0000001; do
   492	    jq -e --arg id "$id" '[.nodes[] | select(.parameters.workflowId.value? == $id)] | length == 1' "$WF/01-flow-procesar.json" >/dev/null || { echo "01 no despacha a $id"; return 1; }
   493	  done
   494	  # R inyecta en 01 un estado ya verificado con una llamada firmada (nunca el cuerpo de una notificación)
   495	  jq -e '[.nodes[] | select(.parameters.workflowId.value? == "hfWf01FlowProc01")] | length == 1' "$WF/r-reconciliacion-flow.json" >/dev/null
   496	  grep -q "flow_body" <<<"$(jq -r '.nodes[] | select(.name == "Estado de Flow") | .parameters.jsonOutput' "$WF/01-flow-procesar.json")"
   497	}
   498	
   499	@test "idempotencia: cada run nueva tiene su clave del diseño y ON CONFLICT sin objetivo (también absorbe «una run viva por tenant»)" {
   500	  local f n
   501	  grep -q "'suspend:' || x.client_id || ':' || x.inv" <<<"$(q b-cobranza.json)"
   502	  grep -q "'reactivate:' || x.client_id || ':' || \$1" <<<"$(q b-cobranza.json)"
   503	  grep -q "'hibernate:' || d.client_id || ':' || extract(epoch FROM d.trial_ends_at)" <<<"$(q c-trial.json)"
   504	  grep -q "'wake:' || x.client_id || ':' || extract(epoch FROM x.hibernated_at)" <<<"$(q c-trial.json)"
   505	  grep -q "'template_update:' || tg.client_id || ':' || tg.template_version" <<<"$(q f-plantilla.json)"
   506	  grep -q "'plan_change:' || x.client_id || ':' || x.plan_code || ':'" <<<"$(q g-cambio-plan.json)"
   507	  grep -q "'addon:' || x.uuid || ':activate'" <<<"$(q h-complementos.json)"
   508	  grep -q "ON CONFLICT (tenant_id, reason, source_ref) DO NOTHING" <<<"$(q e-referidos.json)"
   509	  grep -q "'reconcile:' || \$1 || ':' || \$2" <<<"$(q r-reconciliacion-flow.json)"
   510	  # pagos pendientes: rotan por última consulta (migración 0013), sin updated_at; la consulta se marca solo si sigue pending
   511	  local r; r="$(q r-reconciliacion-flow.json)"
   512	  grep -q "ORDER BY p.last_checked_at NULLS FIRST, p.id LIMIT 20" <<<"$r"
   513	  grep -q "FOR UPDATE OF p SKIP LOCKED" <<<"$r"
   514	  ! grep -q "ORDER BY p.updated_at" <<<"$r"
   515	  grep -q "check_count = check_count + " <<<"$r"
   516	  grep -q "SET last_checked_at = now()" <<<"$r"
   517	  grep -q "check_count >= " <<<"$r"
   518	  grep -q "reconciliar_max_consultas" <<<"$r"
   519	  # toda inserción de runs en los workflows nuevos: ON CONFLICT DO NOTHING (sin objetivo)
   520	  for f in b-cobranza c-trial f-plantilla g-cambio-plan h-complementos m-marca; do
   521	    n="$(q "$f.json" | grep -c 'INSERT INTO provisioning_runs')"
   522	    [ "$n" -ge 1 ]
   523	    [ "$(q "$f.json" | grep -A4 'INSERT INTO provisioning_runs' | grep -c 'ON CONFLICT DO NOTHING')" = "$n" ] || { echo "$f"; return 1; }
   524	  done
   525	  # los webhooks internos que crean algo guardan la X-Idempotency-Key en webhook_events(provider='portal')
   526	  for f in c-trial g-cambio-plan h-complementos i-cobros-unicos i1-estudio-cobro m-marca; do
   527	    grep -q "'portal', \$1" <<<"$(q "$f.json")" || { echo "$f"; return 1; }
   528	  done
   529	  # P deduplica por <client_id>:<woo|chatwoot>:<entidad>:<id>:<delivery id>
   530	  jq -r '.nodes[] | select(.name == "Encolar") | .parameters.options.queryReplacement' "$WF/p-puente-buzon.json" | grep -q "'woo' : 'chatwoot'"
   531	  grep -q "ON CONFLICT DO NOTHING" <<<"$(q p-puente-buzon.json)"
   532	  # 02: las acciones delegadas se toman con una lease (run_at + 10 min), no se marcan hechas antes de procesarlas
   533	  grep -q "SET run_at = now() + interval '10 minutes'" <<<"$(q 02-planificador.json)"
   534	}
   535	
   536	@test "precios sin decidir: ningún monto literal; los montos salen de plans, addons y one_time_charges del registro" {
   537	  local f
   538	  for f in b-cobranza c-trial e-referidos f-plantilla g-cambio-plan h-complementos i-cobros-unicos i1-estudio-cobro j-control-diario k-ubicacion r-reconciliacion-flow p-puente-buzon d1-export-link; do
   539	    ninguna grep -Eiq "(amount|price|precio|monto|price_monthly)[\"' ]*[:=][ ]*[0-9]" <<<"$(jq -r '.. | strings' "$WF/$f.json")" || { echo "$f"; return 1; }
   540	  done
   541	  # payment/create toma el monto de la fila de payments recién creada (que lo copió del registro)
   542	  for f in h-complementos i-cobros-unicos i1-estudio-cobro; do
   543	    jq -r '.nodes[] | select(.name == "payment/create") | .parameters.jsonOutput' "$WF/$f.json" | grep -q 'amount: \$json.amount'
   544	  done
   545	  grep -q "ins.price \* ins.quantity" <<<"$(q h-complementos.json)"
   546	  grep -q "WHEN (SELECT price FROM ad) <= 0 THEN 'complemento_sin_precio'" <<<"$(q h-complementos.json)"
   547	  grep -q "CASE f.kind WHEN 'deposit' THEN c.deposit_amount ELSE c.total_amount - c.deposit_amount END" <<<"$(q i-cobros-unicos.json)"
   548	  # sin planId de Flow (precio sin decidir) no se cambia el plan de una suscripción que Flow cobra
   549	  grep -q "plan_sin_precio_en_flow" <<<"$(q g-cambio-plan.json)"
   550	}
   551	
   552	@test "datos personales: los workflows nuevos no escriben correo, RUT ni razón social en auditoría o eventos, y P nunca guarda el cuerpo" {
   553	  local f
   554	  for f in b-cobranza c-trial e-referidos f-plantilla g-cambio-plan h-complementos i-cobros-unicos i1-estudio-cobro j-control-diario k-ubicacion r-reconciliacion-flow p-puente-buzon d1-export-link m-marca; do
   555	    # cada INSERT hasta su RETURNING / ON CONFLICT (no el resto de la consulta)
   556	    ninguna grep -Eq "contact_email|rut|legal_name|display_name|description" \
   557	      <<<"$(q "$f.json" | tr '\n' ' ' | grep -oE 'INSERT INTO (audit_log|webhook_events)([^RO]|R[^E]|O[^N])*')" || { echo "$f"; return 1; }
   558	  done
   559	  # P: payload solo con ids (entidad, id, evento); ni raw_body ni body llegan al registro
   560	  ninguna grep -Eq 'raw_body|\.body' <<<"$(jq -r '.nodes[] | select(.type == "n8n-nodes-base.postgres") | .parameters.options.queryReplacement' "$WF/p-puente-buzon.json")"
   561	  grep -q "jsonb_strip_nulls(jsonb_build_object('entidad', \$5::text, 'id', \$6::text, 'evento', nullif(\$7::text, '')))" <<<"$(q p-puente-buzon.json)"
   562	  # el enlace de exportación no se guarda: solo la fecha en la auditoría
   563	  ninguna grep -Eq 'url|stdout' <<<"$(jq -r '.nodes[] | select(.name == "Auditar") | .parameters | .query + .options.queryReplacement' "$WF/d1-export-link.json")"
   564	}
   565	
   566	@test "P: el secreto por tenant se deriva de la credencial puente-hmac-master (nunca un valor en el nodo) y se compara por hash" {
   567	  jq -e '[.nodes[] | select(.name == "Secreto del tenant") | select(.typeVersion == 2 and .credentials.crypto.name == "puente-hmac-master"
   568	          and (.parameters.value | test(":v1")))] | length == 1' "$WF/p-puente-buzon.json"
   569	  jq -e '[.nodes[] | select(.type == "n8n-nodes-base.crypto" and .typeVersion == 1)] | length == 2 and all(.parameters.secret == "={{ $json.secreto }}")' "$WF/p-puente-buzon.json"
   570	  jq -e '[.nodes[] | select(.name == "¿Firma válida?") | .parameters.conditions.conditions[0].leftValue] == ["={{ $json.h1 === $json.h2 }}"]' "$WF/p-puente-buzon.json"
   571	  # Chatwoot: ventana de ±5 min sobre X-Chatwoot-Timestamp
   572	  jq -r '.nodes[] | select(.name == "Entrada") | .parameters.jsonOutput' "$WF/p-puente-buzon.json" | grep -q '<= 300'
   573	}
   574	
   575	@test "host real: los workflows solo usan verbos de ops-dispatch del contrato (y odoo-info, pendiente en el host, documentado)" {
   576	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/")) | .parameters.url | capture("/v1/ops/. \\+ .(?<v>[a-z-]+).") | .v' "$WF"/*.json
   577	  ninguna grep -Evx 'tenant-host|tenant-host-remove|cuotas|bootstrap|brand-apply|verify-first-backup|export-tenant|export-link|backups-purge|host-metrics|odoo-info|coolify' <<<"$output"
   578	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/escrow/")) | .parameters.url | capture("/v1/escrow/. \\+ .(?<v>[a-z-]+).") | .v' "$WF"/*.json
   579	  ninguna grep -Evx 'put|list|delete' <<<"$output"
   580	  grep -q 'odoo-info' "$RAIZ/n8n/README.md"
   581	  # render ya no lo pide n8n (§6 opción a: el compose no sale del host); servicio/actualizar llevan los 4 del render
   582	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .render")) | .name' "$WF"/*.json
   583	  [ -z "$output" ]
   584	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .coolify")) | .parameters.jsonBody | select(test("String\\(.(servicio|actualizar).\\)")) | [scan("String\\(")] | length' "$WF"/*.json
   585	  [ "$(wc -l <<<"$output")" = 2 ]
   586	  ninguna grep -vx 5 <<<"$output"
   587	}
   588	
   589	# ── §6 opción a: el token de Coolify vive SOLO en el host; n8n pide operaciones cerradas por ops-dispatch.
   590	@test "§6: ningún workflow habla con la API de Coolify ni tiene una credencial de Coolify (ni URL, ni servidor, ni compose)" {
   591	  run jq -r '.nodes[] | select(.credentials) | .credentials[].name' "$WF"/*.json
   592	  ninguna grep -qi coolify <<<"$output"
   593	  run jq -r '.nodes[] | select(.type == "n8n-nodes-base.httpRequest") | .parameters.url // ""' "$WF"/*.json
   594	  # la única URL con «coolify» es la de la acción del despachador (Chatwoot también usa /api/v1: no sirve como señal)
   595	  ninguna grep -qi 'coolify' <<<"$(grep -v "/v1/ops/' + 'coolify'" <<<"$output")"
   596	  ninguna grep -Eq "hefesto\\.coolify_(url|environment)|coolify_server_uuid|docker_compose_raw|envs/bulk|coolify-api" "$WF"/*.json
   597	  # ni el harness ni la documentación de las credenciales de n8n la crean
   598	  ninguna grep -q 'coolify-api' "$RAIZ/tests/n8n/harness.sh"
   599	  ninguna grep -Eq '^\| `coolify-api' "$RAIZ/n8n/README.md"
   600	  # el ruteo por servidor no exige una URL de Coolify del dedicado (su Coolify lo usa su host)
   601	  ninguna grep -Eq "coolify-api|coolify_url" "$RAIZ/scripts/lib/ruta_servidor.py"
   602	}
   603	
   604	@test "n8n: cada conexión va a un nodo que existe y ningún nodo (salvo disparadores) queda sin entrada" {
   605	  run jq -r '.nodes as $n | [$n[].name] as $nombres
   606	    | ([.connections | to_entries[] | .key as $k | .value.main[]?[]? | select(.node as $x | $nombres | index($x) | not) | "\($k) -> \(.node)"]
   607	       + [.connections | keys[] | select(. as $x | $nombres | index($x) | not) | "desde " + .]
   608	       + ([.connections[].main[]?[]?.node] as $in | [$n[] | select((.type | test("Trigger|webhook")) | not)
   609	          | select(.name as $x | $in | index($x) | not) | "sin entrada: " + .name])) | .[] | input_filename + ": " + .' "$WF"/*.json
   610	  [ -z "$output" ] || { echo "$output"; return 1; }
   611	}
   612	
   613	@test "§6: las llamadas a la acción coolify usan solo operaciones cerradas, con el client_id del registro y nada de uuids" {
   614	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .coolify")) | .parameters.jsonBody' "$WF"/*.json
   615	  [ "$(wc -l <<<"$output")" -ge 10 ]
   616	  # primer argumento: una operación literal de la lista (o el ternario de borrado), segundo: el client_id
   617	  ninguna grep -Ev "^=\\{\\{ JSON\\.stringify\\(\\{ args: \\[String\\(('(proyecto|servicio|actualizar|iniciar|estado|detener|dominio|dominio-quitar|env|env-nombres|inventario)'|\\\$\\('Reclamar paso'\\)\\.first\\(\\)\\.json\\.step === 'coolify\\.service_delete' \\? 'borrar-servicio' : 'borrar-proyecto')\\)(, String\\(\\\$\\('(Reclamar paso|Entrada)'\\)\\.first\\(\\)\\.json\\.client_id\\))?" <<<"$output"
   618	  ninguna grep -Eq 'coolify_service|coolify_project|res\\.|uuid' <<<"$output"
   619	  # env lleva los valores por stdin y solo desde zz-secretos (sin historial)
   620	  run jq -r 'select(.id != "hfWfZzSecretos01") | .nodes[] | select((.parameters.jsonBody // "") | test("String\\(.env.\\)")) | .name' "$WF"/*.json
   621	  [ -z "$output" ]
   622	  run jq -r '.nodes[] | select((.parameters.jsonBody // "") | test("String\\(.env.\\)")) | .parameters.jsonBody' "$WF/zz-secretos.json"
   623	  [ "$(wc -l <<<"$output")" = 4 ]
   624	  ninguna grep -v 'stdin: String(JSON.stringify(' <<<"$output"
   625	}
   626	
   627	@test "export-tenant: toda llamada de los workflows lleva el propósito explícito; la exportación al cliente es 'entrega' (la 'reubicacion' exige dumps y falla con un tenant detenido)" {
   628	  run jq -r '.nodes[] | select((.parameters.url // "") | test("/v1/ops/. \\+ .export-tenant")) | .parameters.jsonBody' "$WF"/*.json
   629	  [ "${#lines[@]}" -ge 1 ]
   630	  ninguna grep -vF "args: [String(\$('Reclamar paso').first().json.client_id), 'entrega']" <<<"$output"
   631	  # ningún otro lugar del repo invoca export-tenant sin propósito (los scripts de reubicación lo pasan siempre)
   632	  run grep -rhE '(ops|dispatch) +export-tenant ' "$RAIZ/scripts"
   633	  [ "$status" -eq 0 ]
   634	  ninguna grep -vE 'export-tenant +"?\$[{a-z_]+}?"? +(reubicacion|entrega)' <<<"$output"
   635	}
   636	
   637	@test "k: la ubicación se serializa con un candado de transacción y cuenta la RAM ya comprometida; f nunca aprueba un rollout solo" {
   638	  # candado de FILA sobre los servidores candidatos (FOR UPDATE exige UPDATE sobre servers: solo n8n_writer y
   639	  # registry_admin pueden tomarlo); nunca un advisory lock, que cualquier rol del clúster puede tomar y congelar las altas
   640	  grep -qF "DO \$\$ BEGIN PERFORM 1 FROM servers WHERE role = 'tenants' ORDER BY id FOR UPDATE; END \$\$;" <<<"$(q k-ubicacion.json)"
   641	  ninguna grep -q "pg_advisory" "$WF"/*.json
   642	  grep -q "comprometida" <<<"$(q k-ubicacion.json)"
   643	  grep -q "<= 0.7 \* c.ram_total_mb" <<<"$(q k-ubicacion.json)"
   644	  ninguna grep -Eq "approved_(at|by) *=" <<<"$(q f-plantilla.json)"
   645	  grep -q "r.status = 'awaiting_approval' AND r.approved_at IS NOT NULL" <<<"$(q f-plantilla.json)"
   646	}
   647	
   648	# Claves de endurecimiento: producción (n8n/produccion.env.example) y el harness deben llevar el mismo valor.
   649	CLAVES_ENDURECIMIENTO="EXECUTIONS_DATA_PRUNE EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL EXECUTIONS_DATA_MAX_AGE \
   650	N8N_COMMUNITY_PACKAGES_ENABLED N8N_COMMUNITY_PACKAGES_PREVENT_LOADING N8N_UNVERIFIED_PACKAGES_ENABLED \
   651	N8N_VERIFIED_PACKAGES_ENABLED N8N_DIAGNOSTICS_ENABLED N8N_VERSION_NOTIFICATIONS_ENABLED N8N_TEMPLATES_ENABLED \
   652	N8N_PERSONALIZATION_ENABLED N8N_AI_ENABLED N8N_BLOCK_ENV_ACCESS_IN_NODE N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS \
   653	NODES_EXCLUDE GENERIC_TIMEZONE TZ"
   654	
   655	valor_env() { grep -E "^$2=" "$1" | tail -n1 | cut -d= -f2-; }
   656	
   657	@test "n8n producción: la poda de ejecuciones está activa (PRUNE=true, borrado cada 1 min, 14 días)" {
   658	  local e="$RAIZ/n8n/produccion.env.example"
   659	  [ "$(valor_env "$e" EXECUTIONS_DATA_PRUNE)" = true ]
   660	  [ "$(valor_env "$e" EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL)" = 1 ]
   661	  [ "$(valor_env "$e" EXECUTIONS_DATA_MAX_AGE)" = 336 ]
   662	}
   663	
   664	@test "n8n producción: produccion.env.example y el harness llevan los mismos valores de endurecimiento" {
   665	  local k a b
   666	  for k in $CLAVES_ENDURECIMIENTO; do
   667	    a="$(valor_env "$RAIZ/n8n/produccion.env.example" "$k")"
   668	    b="$(valor_env "$RAIZ/tests/n8n/harness.sh" "$k")"
   669	    [ -n "$a" ] || { echo "falta $k en produccion.env.example"; return 1; }
   670	    [ "$a" = "$b" ] || { echo "$k difiere: producción '$a' vs harness '$b'"; return 1; }
   671	  done
   672	}
   673	
   674	@test "n8n producción: produccion.env.example no lleva secretos (ninguna clave de contraseña, llave o token con valor)" {
   675	  run grep -Eiq '^[A-Z_]*(PASSWORD|ENCRYPTION_KEY|SECRET|TOKEN)[A-Z_]*=.+' "$RAIZ/n8n/produccion.env.example"
   676	  [ "$status" -ne 0 ]
   677	}
   678	
   679	# ── Idempotencia frente a Flow (a0, a1, h, a2): el éxito se registra solo cuando Flow respondió bien ─────────────────
   680	# Antes, la clave/evento quedaba 'processed' ANTES de llamar a Flow: si Flow fallaba, el reintento del portal con la
   681	# misma clave volvía «repetido» sin checkout_url. Ahora el evento nace 'processing' con una lease, pasa a 'processed'
   682	# solo junto con la URL, y un fallo de Flow lo deja 'failed' (reclamable por la misma clave).
   683	# de_a <wf> <nodo>: quién llega al nodo. A una respuesta se llega por «<nodo> (cuerpo)» → zz-firmar-respuesta: se mira quién
   684	# llega a «(cuerpo)».
   685	de_a() {
   686	  local n="$2"
   687	  jq -e --arg n "$n (cuerpo)" 'any(.nodes[]; .name == $n)' "$WF/$1" >/dev/null && n="$n (cuerpo)"
   688	  jq -r --arg n "$n" '[.connections | to_entries[] | select([.value.main[][]?.node] | index($n)) | .key] | sort | join(",")' "$WF/$1"
   689	}
   690	# cuerpo_resp <archivo completo> <filtro jq de los nodos respuesta>: el cuerpo que arma «<respuesta> (cuerpo)» (lo que se firma y responde)
   691	cuerpo_resp() { jq -r ". as \$d | .nodes[] | select(.type == \"n8n-nodes-base.respondToWebhook\") | select($2) | .name as \$r | \$d.nodes[] | select(.name == (\$r + \" (cuerpo)\")) | .parameters.jsonOutput" "$1"; }
   692	query_de() { jq -r --arg n "$2" '.nodes[] | select(.name == $n) | .parameters.query' "$WF/$1"; }
   693	
   694	@test "idempotencia Flow: a0, h y a2 abren la clave en 'processing' con lease y la cierran 'processed' solo con la URL" {
   695	  local f n
   696	  for f in a0-registro a2-cambiar-tarjeta h-complementos i1-estudio-cobro; do
   697	    n="$(q "$f.json" | tr '\n' ' ' | grep -oE "INSERT INTO webhook_events[^;]*'portal', (\\\$1|inp\.idem)[^;]*" | head -1)"
   698	    [ -n "$n" ] || { echo "$f: sin INSERT de la clave"; return 1; }
   699	    grep -q "'processing'" <<<"$n" || { echo "$f: la clave no nace processing"; return 1; }
   700	    grep -q "lease_until" <<<"$n" || { echo "$f: sin lease"; return 1; }
   701	    # la URL y 'processed' se escriben juntas, y solo si nadie la escribió antes (gana el primero)
   702	    n="$(query_de "$f.json" 'Guardar URL de checkout')"
   703	    grep -q "status = 'processed'" <<<"$n" && grep -q "checkout_url" <<<"$n" && grep -q "payload->>'checkout_url' IS NULL" <<<"$n" \
   704	      || { echo "$f: Guardar URL de checkout no cierra la clave"; return 1; }
   705	  done
   706	  # a0 ya no la marca 'processed' al reservar
   707	  ninguna grep -q "'portal.registro', 'processed'" <<<"$(q a0-registro.json)"
   708	}
   709	
   710	@test "idempotencia Flow: todo camino al 502 pasa por un nodo que deja la clave 'failed' (reclamable)" {
   711	  [ "$(de_a a0-registro.json 502)" = "Liberar clave" ]
   712	  [ "$(de_a a2-cambiar-tarjeta.json 502)" = "Liberar clave" ]
   713	  [ "$(de_a h-complementos.json 502)" = "Anular contratación" ]
   714	  [ "$(de_a i1-estudio-cobro.json 502)" = "Anular cobro" ]
   715	  [ "$(de_a a1-registro-tarjeta.json 502)" = "Evento y tenant,Liberar evento" ]
   716	  for n in "a0-registro.json|Liberar clave" "a2-cambiar-tarjeta.json|Liberar clave" "h-complementos.json|Anular contratación" "a1-registro-tarjeta.json|Liberar evento" "i1-estudio-cobro.json|Anular cobro"; do
   717	    query_de "${n%%|*}" "${n#*|}" | grep -q "status = 'failed'" || { echo "$n no deja failed"; return 1; }
   718	    # solo suelta SU intento (no el de otra ejecución que reclamó la clave después)
   719	    query_de "${n%%|*}" "${n#*|}" | grep -q "payload->>'intento'" || { echo "$n sin intento"; return 1; }
   720	  done
   721	  # el error de las llamadas a Flow va a soltar la clave
   722	  for n in "a0-registro.json|Flow payment/create" "a0-registro.json|Flow customer/register" "a0-registro.json|Flow customer/create" \
   723	           "a0-registro.json|Flow getStatusByCommerceId" "h-complementos.json|Flow payment/create" "a1-registro-tarjeta.json|Flow getRegisterStatus" \
   724	           "i1-estudio-cobro.json|Flow payment/create"; do
   725	    jq -e --arg n "${n#*|}" '.connections[$n].main[1][0].node | test("^(Liberar clave|Liberar evento|Anular contratación|Anular cobro)$")' "$WF/${n%%|*}" >/dev/null \
   726	      || { echo "$n: el error no suelta la clave"; return 1; }
   727	  done
   728	}
   729	
   730	@test "idempotencia Flow: la misma clave reclama un intento fallido o vencido; uno en curso responde 503 (el portal reintenta)" {
   731	  local f
   732	  for f in a0-registro a1-registro-tarjeta a2-cambiar-tarjeta h-complementos i1-estudio-cobro; do
   733	    grep -q "status = 'failed'" <<<"$(q "$f.json")" || { echo "$f"; return 1; }
   734	    grep -Eq "payload->>'lease_until'\)::timestamptz, '-infinity'\) < now\(\)" <<<"$(q "$f.json")" || { echo "$f: sin lease vencida"; return 1; }
   735	  done
   736	  for f in a0-registro a2-cambiar-tarjeta h-complementos i1-estudio-cobro; do
   737	    jq -e '[.nodes[] | select(.type == "n8n-nodes-base.respondToWebhook" and .parameters.options.responseCode == 503)] | length == 1' "$WF/$f.json" >/dev/null \
   738	      || { echo "$f sin 503 en curso"; return 1; }
   739	  done
   740	  # 409 en a0 sigue siendo SOLO el subdominio ocupado (el portal vuelve al paso del subdominio con un 409)
   741	  cuerpo_resp "$WF/a0-registro.json" '.name == "409"' | grep -q subdominio_ocupado
   742	}
   743	
   744	@test "idempotencia Flow: a0 adopta el pago pendiente y pregunta a Flow por esa orden antes de crear otra; con prueba no repite customer/create" {
   745	  # getStatusByCommerceId firmado con el commerce_order que ya estaba en payments
   746	  jq -r '.nodes[] | select(.name == "getStatusByCommerceId") | .parameters.jsonOutput' "$WF/a0-registro.json" | grep -q "path: '/payment/getStatusByCommerceId'"
   747	  jq -r '.nodes[] | select(.name == "getStatusByCommerceId") | .parameters.jsonOutput' "$WF/a0-registro.json" | grep -q "pending_commerce_order"
   748	  # orden desconocida en Flow (4xx) → payment/create con LA MISMA orden; conocida → se anula la fila local y se abre otra
   749	  jq -e '.connections["¿Qué hacer con la orden previa?"].main | (.[0][0].node == "Reusar orden") and (.[1][0].node == "Anular orden previa") and (.[2][0].node == "Marcar pagado")' "$WF/a0-registro.json"
   750	  grep -q "SET status = 'cancelled'" <<<"$(query_de a0-registro.json 'Anular orden previa')"
   751	  # con prueba: si la suscripción ya tiene flow_customer_id va directo a customer/register
   752	  jq -e '.connections["¿Cliente ya en Flow?"].main | (.[0][0].node == "customer/register") and (.[1][0].node == "customer/create")' "$WF/a0-registro.json"
   753	}
   754	
   755	@test "cambiar tarjeta (a2): webhooks firmados, customer/register y vuelta verificada con getRegisterStatus del MISMO cliente" {
   756	  local f="$WF/a2-cambiar-tarjeta.json"
   757	  [ "$(jq -r '.nodes[] | select(.type == "n8n-nodes-base.webhook") | .parameters.path' "$f" | sort | paste -sd,)" = "interno/cambiar-tarjeta,interno/confirmar-tarjeta" ]
   758	  # las dos rutas pasan por zz-hmac
   759	  [ "$(jq '[.nodes[] | select(.type == "n8n-nodes-base.executeWorkflow" and .parameters.workflowId.value == "hfWfZzHmac000001")] | length' "$f")" = 2 ]
   760	  jq -r '.nodes[] | select(.name == "customer/register") | .parameters.jsonOutput' "$f" | grep -q "path: '/customer/register'"
   761	  jq -r '.nodes[] | select(.name == "getRegisterStatus") | .parameters.jsonOutput' "$f" | grep -q "path: '/customer/getRegisterStatus'"
   762	  # la vuelta no se cree: estado 1 Y el mismo customerId de la suscripción del registro
   763	  jq -r '.nodes[] | select(.name == "¿Tarjeta registrada y del mismo cliente?") | .parameters.conditions.conditions[0].leftValue' "$f" \
   764	    | grep -qF "String(\$json.body?.status) === '1' && \$json.body?.customerId === \$('Evento y tenant').first().json.flow_customer_id"
   765	  # nunca guarda datos de la tarjeta (últimos dígitos, tipo) ni del cliente en eventos o auditoría
   766	  ninguna grep -Eiq "last4|creditCard|contact_email|legal_name|rut" <<<"$(q a2-cambiar-tarjeta.json | tr '\n' ' ' | grep -oE 'INSERT INTO (audit_log|webhook_events)([^RO]|R[^E]|O[^N])*')"
   767	  # sin cliente en Flow (alta que terminó sin URL): customer/create con externalId = client_id y se guarda
   768	  jq -r '.nodes[] | select(.name == "customer/create") | .parameters.jsonOutput' "$f" | grep -q "externalId: \$('Reclamar').first().json.client_id"
   769	  # usa 99-errores, como los demás de entrada
   770	  jq -e '.settings.errorWorkflow == "hfWf99Errores001"' "$f"
   771	  grep -q 'a2-cambiar-tarjeta.json' "$RAIZ/n8n/README.md"
   772	}
   773	
   774	# ── Estudio (spec del portal §5.3): estudio-cobro abre el anticipo creando el prospecto y el cobro; reembolso pendiente ──
   775	# Campos que el workflow lee de su nodo «Entrada»: lo mismo que extrae ContratoConN8nTest del portal (camposQueLee).
   776	campos_entrada() { grep -oE "\\('Entrada'\\)\\.first\\(\\)\\.json\\.body\\??\\.[a-z_]+" "$WF/$1" | sed -E 's/.*\.//' | sort -u | paste -sd,; }
   777	
   778	@test "estudio-cobro (i1): lee exactamente el cuerpo del portal y responde charge_uuid, prospect_uuid, order_ref y checkout_url" {
   779	  local f="$WF/i1-estudio-cobro.json"
   780	  [ "$(campos_entrada i1-estudio-cobro.json)" = "currency,deposit_amount,description,kind,owner,studio_request_uuid,total_amount" ]
   781	  # cabeceras del contrato del portal (las lee «Entrada» y las valida zz-hmac)
   782	  for h in x-hefesto-timestamp x-hefesto-signature x-idempotency-key hfWfZzHmac000001; do grep -q "$h" "$f" || { echo "falta $h"; return 1; }; done
   783	  local ok; ok="$(cuerpo_resp "$f" '.parameters.options.responseCode == 201')"
   784	  for k in charge_uuid prospect_uuid order_ref checkout_url; do grep -q "$k" <<<"$ok" || { echo "201 sin $k"; return 1; }; done
   785	  # todo código que responde lo sabe clasificar el job del portal (2xx-5xx); 4xx de negocio y 5xx reintentables
   786	  [ "$(jq -r '[.nodes[] | select(.type == "n8n-nodes-base.respondToWebhook") | .parameters.options.responseCode] | sort | unique | map(tostring) | join(",")' "$f")" = "200,201,400,401,404,409,422,500,502,503" ]
   787	  jq -e '.settings.errorWorkflow == "hfWf99Errores001"' "$f"
   788	}
   789	
   790	@test "estudio-cobro (i1): el monto viene del cuerpo firmado del portal, el anticipo es el 50 % y se cobra desde la fila del registro" {
   791	  # el anticipo tiene que ser round(total / 2) (GestionarPedido::anticipo del portal): ni un peso menos ni más
   792	  grep -q "round(\$7::numeric / 2)" <<<"$(q i1-estudio-cobro.json)"
   793	  grep -q "'anticipo_invalido'" <<<"$(q i1-estudio-cobro.json)"
   794	  # la moneda solo CLP y el tipo solo los dos del Estudio
   795	  grep -q "'moneda_invalida'" <<<"$(q i1-estudio-cobro.json)"
   796	  grep -q "NOT IN ('studio_project', 'customization_package')" <<<"$(q i1-estudio-cobro.json)"
   797	  # el pago del anticipo copia deposit_amount de la fila one_time_charges recién creada
   798	  grep -q "ch.deposit_amount" <<<"$(q i1-estudio-cobro.json)"
   799	  grep -q "'-deposit-'" <<<"$(q i1-estudio-cobro.json)"
   800	}
   801	
   802	@test "estudio-cobro (i1): crea o reutiliza el prospecto del registro por el portal_uuid, sin guardar su correo en eventos ni auditoría" {
   803	  local qq; qq="$(q i1-estudio-cobro.json)"
   804	  grep -q "INSERT INTO prospects" <<<"$qq"
   805	  grep -q "payload->>'portal_uuid'" <<<"$qq"
   806	  # el correo va a prospects (dueño del commerce_order) y a Flow, nunca a webhook_events ni a audit_log (lo cubre
   807	  # «datos personales»); el portal_uuid y los uuids sí, para volver a encontrar al mismo prospecto
   808	  grep -q "'portal_uuid'" <<<"$(tr '\n' ' ' <<<"$qq" | grep -oE "INSERT INTO webhook_events([^RO]|R[^E]|O[^N])*")"
   809	  # una clave de idempotencia usada para otro pedido no devuelve el cobro ajeno
   810	  grep -q "'clave_reutilizada'" <<<"$qq"
   811	}
   812	
   813	@test "estudio-reembolso (i2): webhook firmado que responde 501 sin tocar el registro ni Flow hasta capturar refund/create (Q5)" {
   814	  local f="$WF/i2-estudio-reembolso.json"
   815	  [ "$(jq '[.nodes[] | select(.type == "n8n-nodes-base.executeWorkflow" and .parameters.workflowId.value == "hfWfZzHmac000001")] | length' "$f")" = 1 ]
   816	  [ "$(jq '[.nodes[] | select(.type == "n8n-nodes-base.postgres" or (.type == "n8n-nodes-base.executeWorkflow" and (.parameters.workflowId.value | IN("hfWfZzHmac000001", "hfWfZzFirmaResp1") | not)))] | length' "$f")" = 0 ]
   817	  [ "$(jq -r '[.nodes[] | select(.type == "n8n-nodes-base.respondToWebhook") | .parameters.options.responseCode] | sort | map(tostring) | join(",")' "$f")" = "400,401,501" ]
   818	  cuerpo_resp "$f" '.parameters.options.responseCode == 501' | grep -q no_implementado
   819	}
   820	
   821	@test "README: documenta estudio-cobro y estudio-reembolso en la tabla y en el contrato del portal" {
   822	  grep -q 'i1-estudio-cobro.json' "$RAIZ/n8n/README.md"
   823	  grep -q 'i2-estudio-reembolso.json' "$RAIZ/n8n/README.md"
   824	  grep -q 'interno/estudio-cobro' "$RAIZ/n8n/README.md"
   825	  grep -q 'ContratoConN8nTest' "$RAIZ/n8n/README.md"
   826	}
   827	
   828	# ── Marca (spec del portal §5.3, M51): interno/marca sube tenant_brand.version y lanza la run brand_update ───────────
   829	@test "marca (m): webhook firmado que lee exactamente el cuerpo del portal y responde los códigos documentados" {
   830	  local f="$WF/m-marca.json"
   831	  [ -f "$f" ]
   832	  [ "$(jq -r '[.nodes[] | select(.type == "n8n-nodes-base.webhook") | .parameters.path] | join(",")' "$f")" = "interno/marca" ]
   833	  # lo mismo que extrae ContratoConN8nTest del portal (camposQueLee): el cuerpo de AplicarMarca, ni un campo más
   834	  [ "$(campos_entrada m-marca.json)" = "display_name,favicon_object_key,logo_object_key,primary_color,secondary_color,sender_name,tenant_uuid" ]
   835	  for h in x-hefesto-timestamp x-hefesto-signature x-idempotency-key hfWfZzHmac000001; do grep -q "$h" "$f" || { echo "falta $h"; return 1; }; done
   836	  [ "$(jq -r '[.nodes[] | select(.type == "n8n-nodes-base.respondToWebhook") | .parameters.options.responseCode] | sort | unique | map(tostring) | join(",")' "$f")" = "200,202,400,401,404,409,422,500,503" ]
   837	  # la respuesta de éxito trae la versión (spec §5.3: `{version}`) y la run
   838	  local ok; ok="$(cuerpo_resp "$f" '.parameters.options.responseCode == 202')"
   839	  for k in version run_uuid logo_pendiente; do grep -q "$k" <<<"$ok" || { echo "202 sin $k"; return 1; }; done
   840	  jq -e '.settings.errorWorkflow == "hfWf99Errores001"' "$f"
   841	  # la run la ejecuta zz-ejecutor (que ya tiene la guarda y el paso brand.apply), sin esperar
   842	  jq -e '[.nodes[] | select(.type == "n8n-nodes-base.executeWorkflow" and .parameters.workflowId.value == "hfWfZzEjecutor01" and .parameters.options.waitForSubWorkflow == false)] | length == 1' "$f"
   843	}
   844	
   845	@test "marca (m): validación estricta; el client_id sale del registro por el tenant y las claves quedan bajo brand/<client_id>/ (regla C5)" {
   846	  local f="$WF/m-marca.json" datos qq
   847	  datos="$(jq -r '.nodes[] | select(.name == "Datos") | .parameters.jsonOutput' "$f")"
   848	  # lista cerrada de campos y colores #rrggbb en minúscula (CHECK de tenant_brand)
   849	  grep -qF "'campo_desconocido'" <<<"$datos"
   850	  grep -qF '/^#[0-9a-f]{6}$/' <<<"$datos"
   851	  for e in cuerpo_invalido tenant_invalido nombre_invalido color_invalido remitente_invalido clave_invalida; do
   852	    grep -qF "'$e'" <<<"$datos$(q m-marca.json)" || { echo "sin $e"; return 1; }
   853	  done
   854	  # ningún nodo lee un client_id del cuerpo: el prefijo se arma con el client_id del registro, como el trigger C5
   855	  ninguna grep -q 'json\.body\??\.client_id' "$f"
   856	  qq="$(q m-marca.json)"
   857	  grep -qF "'brand/' || t.client_id || '/'" <<<"$qq"
   858	  grep -qF "!~ '^[A-Za-z0-9._/-]+\$'" <<<"$qq"
   859	  grep -qF "~ '(^|/)\\.\\.?(/|\$)'" <<<"$qq"
   860	  # solo un tenant activo recibe la marca
   861	  grep -qF "status = 'active'" <<<"$qq"
   862	}
   863	
   864	@test "marca (m): clave con lease (processing → processed junto con la run), reclamable si falló o venció; tomada → 503" {
   865	  local qq n
   866	  qq="$(q m-marca.json)"
   867	  n="$(tr '\n' ' ' <<<"$qq" | grep -oE "INSERT INTO webhook_events[^;]*'portal', \\\$1[^;]*" | head -1)"
   868	  grep -q "'processing'" <<<"$n" && grep -q "lease_until" <<<"$n" && grep -q "huella" <<<"$n"
   869	  grep -Eq "payload->>'lease_until'\)::timestamptz, '-infinity'\) < now\(\)" <<<"$qq"
   870	  # la marca, la run, su paso y el cierre de la clave van en UNA consulta, solo si la clave sigue siendo de este intento
   871	  n="$(query_de m-marca.json 'Aplicar marca')"
   872	  for p in "INSERT INTO provisioning_runs" "INSERT INTO tenant_brand" "INSERT INTO provisioning_steps" "status = 'processed'" "payload->>'intento'"; do
   873	    grep -qF "$p" <<<"$n" || { echo "Aplicar marca sin: $p"; return 1; }
   874	  done
   875	  grep -qF "'brand_update', 'brand_update:' || tt.client_id || ':' || \$1" <<<"$n"
   876	  grep -A4 'INSERT INTO provisioning_runs' <<<"$n" | grep -q 'ON CONFLICT DO NOTHING'
   877	  # la versión sube solo si nació la run (una run viva del tenant no deja una marca sin aplicar)
   878	  grep -qF "version = tenant_brand.version + 1" <<<"$n"
   879	  grep -A3 'INSERT INTO tenant_brand' <<<"$n" | grep -q 'FROM run'
   880	  # brand.apply con los mismos 8 intentos que en el alta (marca_en_curso gasta uno mientras el host aplica)
   881	  grep -qF "'brand.apply', 1, 8" <<<"$n"
   882	  # todo camino al 503/409/500 tras reclamar pasa por «Liberar clave», que deja failed solo SU intento
   883	  n="$(query_de m-marca.json 'Liberar clave')"
   884	  grep -q "status = 'failed'" <<<"$n" && grep -q "payload->>'intento'" <<<"$n"
   885	  jq -e '.connections["Aplicar marca"].main[1][0].node == "Liberar clave"' "$WF/m-marca.json"
   886	  # una clave usada con otro cuerpo (huella distinta) no devuelve la marca ajena
   887	  grep -qF "'clave_reutilizada'" <<<"$qq"
   888	  [ "$(jq '[.nodes[] | select(.type == "n8n-nodes-base.respondToWebhook" and .parameters.options.responseCode == 503)] | length' "$WF/m-marca.json")" = 1 ]
   889	}
   890	
   891	@test "marca (m): sin datos personales en auditoría ni eventos; el logo pendiente avisa al admin y queda en el paso" {
   892	  ninguna grep -Eq "contact_email|rut|legal_name|display_name|sender_name" \
   893	    <<<"$(q m-marca.json | tr '\n' ' ' | grep -oE 'INSERT INTO (audit_log|webhook_events)([^RO]|R[^E]|O[^N])*')"
   894	  # el aviso del logo va al admin (el host no tiene credencial de R2: logo y favicon quedan sin aplicar)
   895	  jq -r '.nodes[] | select(.name == "Aviso: logo pendiente") | .parameters.jsonOutput' "$WF/m-marca.json" | grep -q "to_kind: 'admin'"
   896	  jq -r '.nodes[] | select(.name == "Aviso: logo pendiente") | .parameters.jsonOutput' "$WF/m-marca.json" | grep -q "'alert:brand_logo:'"
   897	  # el ejecutor guarda en el paso lo que el host omitió (y no manda claves de R2 al host)
   898	  query_de zz-ejecutor.json 'brand.apply: registrar' | grep -qF "'omitido'"
   899	  ninguna grep -q 'object_key' <<<"$(jq -r '.nodes[] | select(.name == "brand.apply: ops-dispatch") | .parameters.jsonBody' "$WF/zz-ejecutor.json")"
   900	}
   901	
   902	@test "README: documenta m-marca, interno/marca y el límite del logo" {
   903	  grep -q 'm-marca.json' "$RAIZ/n8n/README.md"
   904	  grep -q 'interno/marca' "$RAIZ/n8n/README.md"
   905	  grep -q 'logo_pendiente' "$RAIZ/n8n/README.md"
   906	}
   907	
   908	@test "b: pago tardío (tenant cancelado o borrado) → auditoría 'dunning.paid_late' una sola vez y alerta al admin por zz-email, sin reactivar" {
   909	  local c a
   910	  c="$(jq -r '.nodes[] | select(.name == "Factura pagada") | .parameters.query' "$WF/b-cobranza.json")"
   911	  # quién es tardío: cancelado (cancelled_at) o borrado
   912	  grep -qF "tarde AS (SELECT x.id, x.client_id, x.status FROM x WHERE x.cancelled_at IS NOT NULL OR x.status IN ('deleting', 'deleted'))" <<<"$c"
   913	  # la fila propia nace solo en la transición pending → paid (EXISTS p): un segundo aviso del mismo pago no la repite
   914	  grep -qF "'dunning.paid_late', 'payment', pp.id" <<<"$c"
   915	  grep -qF "FROM pp, tarde WHERE EXISTS (SELECT 1 FROM p) RETURNING 1" <<<"$c"
   916	  grep -qF "EXISTS (SELECT 1 FROM tarde) AND EXISTS (SELECT 1 FROM p) AS tardio" <<<"$c"
   917	  # el resto de la consulta no se toca: marcar solo si estaba pending, anular las acciones de la factura, reactivar la suscripción
   918	  grep -qF "FROM pp WHERE x.id = pp.id AND x.status = 'pending' RETURNING x.id)" <<<"$c"
   919	  grep -qF "WHERE a.tenant_id = pp.tenant_id AND a.reason_ref = 'invoice:' || \$1 AND a.status = 'scheduled' RETURNING a.id)" <<<"$c"
   920	  grep -qF "WHERE s.id = pp.subscription_id AND s.status IN ('past_due', 'suspended') AND otras.n = 0 RETURNING s.id)" <<<"$c"
   921	  jq -e '.nodes[] | select(.name == "Factura pagada") | .parameters.options.queryReplacement == "={{ [ String($json.invoice_id), $execution.id ] }}"' "$WF/b-cobranza.json" >/dev/null
   922	  # la factura se sigue marcando pagada como antes y un cancelado nunca se reactiva (condición de la run intacta)
   923	  grep -qF "'dunning.paid', 'payment', pp.id" <<<"$c"
   924	  grep -qF "FROM x, otras WHERE x.status = 'suspended' AND x.cancelled_at IS NULL AND x.motivo = 'dunning' AND otras.n = 0" <<<"$c"
   925	  # grafo: «Factura pagada» → «¿Pago tardío?» (además de la reactivación) → «Alerta pago tardío» → «Enviar (zz-email)»
   926	  jq -e '.connections["Factura pagada"].main[0] | map(.node) | (index("¿Run de reactivación nueva?") != null) and (index("¿Pago tardío?") != null)' "$WF/b-cobranza.json" >/dev/null
   927	  jq -e '.nodes[] | select(.name == "¿Pago tardío?") | .type == "n8n-nodes-base.if" and .parameters.conditions.conditions[0].leftValue == "={{ $json.tardio === true }}"' "$WF/b-cobranza.json" >/dev/null
   928	  jq -e '.connections["¿Pago tardío?"].main | length == 1 and .[0][0].node == "Alerta pago tardío"' "$WF/b-cobranza.json" >/dev/null
   929	  jq -e '.connections["Alerta pago tardío"].main[0][0].node == "Enviar (zz-email)"' "$WF/b-cobranza.json" >/dev/null
   930	  # el aviso: al admin, clave por factura (zz-email no lo manda dos veces), sin datos personales
   931	  a="$(jq -r '.nodes[] | select(.name == "Alerta pago tardío") | .parameters.jsonOutput' "$WF/b-cobranza.json")"
   932	  grep -qF "idempotency_key: 'alert:late_payment:' + \$json.invoice_id" <<<"$a"
   933	  grep -qF "template: 'alert_late_payment'" <<<"$a"
   934	  grep -qF "to_kind: 'admin'" <<<"$a"
   935	  grep -qF "tenant_id: \$json.tenant_id" <<<"$a"
   936	  ninguna grep -Eq "contact_email|rut|legal_name|display_name" <<<"$a"
   937	  # documentado
   938	  grep -qF 'alert:late_payment:<invoiceId>' "$RAIZ/n8n/README.md"
   939	  grep -qF 'dunning.paid_late' "$RAIZ/n8n/README.md"
   940	}
   941	
   942	@test "b: la gracia por omisión es de 10 días; el recordatorio va a la mitad y la suspensión al final (proporcional a la gracia)" {
   943	  local c
   944	  c="$(jq -r '.nodes[] | select(.name == "Registrar factura vencida") | .parameters.query' "$WF/b-cobranza.json")"
   945	  grep -qF "coalesce(nullif(current_setting('hefesto.dunning_dias_gracia', true), ''), '10')::int AS dias" <<<"$c"
   946	  grep -qF "grace_until = coalesce(x.grace_until, now() + make_interval(days => cfg.dias))" <<<"$c"
   947	  # el reparto no lleva días fijos: mitad de la gracia y fin de la gracia
   948	  grep -qF "('dunning_reminder', now() + (g.grace_until - now()) / 2)," <<<"$c"
   949	  grep -qF "('suspend_after_grace', g.grace_until)) AS a(action, run_at)" <<<"$c"
   950	  ninguna grep -qF "5 días" <<<"$c"
   951	  # documentación y pruebas al día
   952	  grep -qF '| `dunning_dias_gracia` | `10` |' "$RAIZ/n8n/README.md"
   953	  grep -qF 'gracia `dunning_dias_gracia` (10' "$RAIZ/n8n/README.md"
   954	  [ -d "$RAIZ/docs" ] && [ -f "$RAIZ/README.md" ]
   955	  ninguna grep -rqF "gracia de 5 días" "$RAIZ/n8n" "$RAIZ/tests/n8n" "$RAIZ/README.md" "$RAIZ/docs"
   956	}
===== tests/estaticos/n8n-nodos.bats =====
     1	#!/usr/bin/env bats
     2	# Lista blanca de tipos de nodo de n8n (NODES_INCLUDE). La isla de producción (hefesto-registro,
     3	# isla-control/docker-compose.prod.yml) carga SOLO los tipos que usan estos workflows; si las pruebas del bundle
     4	# corrieran con más nodos que producción, un workflow podría pasar `make test-n8n` y no cargar en producción.
     5	# La lista vive en DOS sitios y debe ser idéntica: n8n/produccion.env.example (+ harness) y la isla de control.
     6	
     7	load ../lib/comun
     8	load ../lib/n8n-nodos
     9	
    10	ENV_PROD="$RAIZ/n8n/produccion.env.example"
    11	HARNESS="$RAIZ/tests/n8n/harness.sh"
    12	
    13	valor_env() { grep -E "^$2=" "$1" | tail -n1 | cut -d= -f2-; }
    14	
    15	incluidos() { valor_env "$ENV_PROD" NODES_INCLUDE | jq -r '.[]' | sort -u; }
    16	usados() { jq -r '.nodes[]?.type' "$RAIZ"/n8n/workflows/*.json "$RAIZ"/n8n/plantillas/*.json | sort -u; }
    17	
    18	@test "nodos: NODES_INCLUDE existe en produccion.env.example, es un arreglo JSON no vacío y sin repetidos" {
    19	  local v; v="$(valor_env "$ENV_PROD" NODES_INCLUDE)"
    20	  [ -n "$v" ] || { echo "falta NODES_INCLUDE en n8n/produccion.env.example"; return 1; }
    21	  jq -e 'type == "array" and length > 0 and (all(.[]; type == "string")) and (length == (unique | length))' <<<"$v" >/dev/null
    22	}
    23	
    24	@test "nodos: todos los tipos que usan los workflows y plantillas están en NODES_INCLUDE" {
    25	  local faltan
    26	  faltan="$(comm -13 <(incluidos) <(usados))"
    27	  [ -z "$faltan" ] || {
    28	    echo "Tipos de nodo usados por n8n/workflows o n8n/plantillas y ausentes de NODES_INCLUDE:"
    29	    echo "$faltan"
    30	    echo "Qué hacer: agrégalos a NODES_INCLUDE en n8n/produccion.env.example y en tests/n8n/harness.sh, y ADEMÁS en"
    31	    echo "hefesto-registro/isla-control/docker-compose.prod.yml (misma lista, mismo orden alfabético); sin eso el"
    32	    echo "workflow no carga en producción («Unrecognized node type»). Revisa antes que el tipo no sea peligroso."
    33	    return 1
    34	  }
    35	}
    36	
    37	@test "nodos: NODES_INCLUDE no trae tipos que ningún workflow usa (la lista es exactamente lo usado)" {
    38	  local sobran
    39	  sobran="$(comm -23 <(incluidos) <(usados))"
    40	  [ -z "$sobran" ] || {
    41	    echo "Tipos en NODES_INCLUDE que ningún workflow usa (superficie de más): $sobran"
    42	    echo "Quítalos de produccion.env.example, del harness y de hefesto-registro/isla-control/docker-compose.prod.yml."
    43	    return 1
    44	  }
    45	}
    46	
    47	@test "nodos: NODES_INCLUDE no contiene ningún tipo peligroso (código, disco, comandos, formularios, MCP, IA)" {
    48	  local malos
    49	  malos="$(incluidos | grep -Ei "$PELIGROSOS_REGEX" || true)"
    50	  [ -z "$malos" ] || { echo "tipos peligrosos en NODES_INCLUDE: $malos"; return 1; }
    51	  malos="$(incluidos | grep -E '^@n8n/n8n-nodes-langchain\.' || true)"
    52	  [ -z "$malos" ] || { echo "nodos de LangChain en NODES_INCLUDE: $malos"; return 1; }
    53	  # solo nodos base, con el prefijo completo (nada de paquetes comunitarios)
    54	  malos="$(incluidos | grep -Ev '^n8n-nodes-base\.[A-Za-z0-9]+$' || true)"
    55	  [ -z "$malos" ] || { echo "tipos fuera de n8n-nodes-base: $malos"; return 1; }
    56	}
    57	
    58	@test "nodos: la lista negra detecta de verdad (contraprueba con tipos peligrosos conocidos)" {
    59	  local t
    60	  for t in n8n-nodes-base.code n8n-nodes-base.function n8n-nodes-base.functionItem n8n-nodes-base.executeCommand \
    61	           n8n-nodes-base.readWriteFile n8n-nodes-base.readBinaryFiles n8n-nodes-base.writeBinaryFile \
    62	           n8n-nodes-base.formTrigger n8n-nodes-base.form @n8n/n8n-nodes-langchain.code \
    63	           @n8n/n8n-nodes-langchain.toolCode @n8n/n8n-nodes-langchain.mcpTrigger n8n-nodes-base.aiTransform; do
    64	    grep -Eqi "$PELIGROSOS_REGEX" <<<"$t" || { echo "la lista negra no detecta $t"; return 1; }
    65	  done
    66	}
    67	
    68	@test "nodos: los candados de proceso de producción están en produccion.env.example y en el harness con el mismo valor" {
    69	  local kv k v a b
    70	  for kv in N8N_RESTRICT_FILE_ACCESS_TO=/home/node/.n8n-files N8N_BLOCK_FILE_ACCESS_TO_N8N_FILES=true \
    71	            N8N_RUNNERS_MODE=internal N8N_RUNNERS_INSECURE_MODE=false N8N_PYTHON_ENABLED=false N8N_SECURE_COOKIE=true; do
    72	    k="${kv%%=*}"; v="${kv#*=}"
    73	    a="$(valor_env "$ENV_PROD" "$k")"; b="$(valor_env "$HARNESS" "$k")"
    74	    [ "$a" = "$v" ] || { echo "$k en produccion.env.example: '$a' (esperado '$v')"; return 1; }
    75	    [ "$b" = "$v" ] || { echo "$k en el harness: '$b' (esperado '$v')"; return 1; }
    76	  done
    77	  # sin módulos de node para código ni la variable obsoleta de 1.x
    78	  ! grep -Eq '^(NODE_FUNCTION_ALLOW_BUILTIN|NODE_FUNCTION_ALLOW_EXTERNAL|N8N_RUNNERS_ENABLED)=' "$ENV_PROD" "$HARNESS"
    79	}
    80	
    81	@test "nodos: produccion.env.example y el harness llevan EXACTAMENTE la misma NODES_INCLUDE" {
    82	  local a b
    83	  a="$(valor_env "$ENV_PROD" NODES_INCLUDE)"; b="$(valor_env "$HARNESS" NODES_INCLUDE)"
    84	  [ -n "$a" ] && [ -n "$b" ] || { echo "falta NODES_INCLUDE (prod='$a' harness='$b')"; return 1; }
    85	  [ "$a" = "$b" ] || { echo "NODES_INCLUDE difiere: producción '$a' vs harness '$b'"; return 1; }
    86	}
    87	
    88	@test "nodos: si está hefesto-registro al lado, su NODES_INCLUDE de la isla es idéntico (misma lista, mismo orden)" {
    89	  local isla="${HEFESTO_REGISTRO:-$RAIZ/../hefesto-registro}/isla-control/docker-compose.prod.yml"
    90	  [ -f "$isla" ] || skip "no está hefesto-registro al lado (HEFESTO_REGISTRO)"
    91	  local c; c="$(grep -E '^ *NODES_INCLUDE:' "$isla" | head -1 | sed -E "s/^ *NODES_INCLUDE: *'(.*)' *$/\1/")"
    92	  [ -n "$c" ] || skip "la isla de esa rama de hefesto-registro todavía no define NODES_INCLUDE"
    93	  [ "$c" = "$(valor_env "$ENV_PROD" NODES_INCLUDE)" ] || {
    94	    echo "NODES_INCLUDE difiere entre el bundle y la isla de control: súbelos juntos (README, «NODES_INCLUDE»)."
    95	    echo "isla:   $c"; echo "bundle: $(valor_env "$ENV_PROD" NODES_INCLUDE)"; return 1; }
    96	}
    97	
    98	@test "nodos: la lista negra de tipos peligrosos es UNA (tests/lib/n8n-nodos.bash) y la usan este archivo y el e2e" {
    99	  [ -f "$RAIZ/tests/lib/n8n-nodos.bash" ]
   100	  # nadie la redefine: ni este archivo ni tests/n8n/00_nodos_incluidos.bats
   101	  [ "$(grep -lE '^PELIGROSOS_REGEX=' "$RAIZ"/tests/estaticos/*.bats "$RAIZ"/tests/n8n/*.bats | wc -l)" -eq 0 ]
   102	  grep -q 'tests/lib/n8n-nodos.bash\|lib/n8n-nodos' "$RAIZ/tests/n8n/00_nodos_incluidos.bats"
   103	  # source en un subshell: el valor efectivo trae los de n8n 2.x (pythonCode, codeTool)
   104	  run bash -c "source '$RAIZ/tests/lib/n8n-nodos.bash'; for t in n8n-nodes-base.pythonCode @n8n/n8n-nodes-langchain.codeTool n8n-nodes-base.code; do grep -Eq \"\$PELIGROSOS_REGEX\" <<<\"\$t\" || echo \"no detecta \$t\"; done"
   105	  [ "$status" -eq 0 ] && [ -z "$output" ] || { echo "$output"; return 1; }
   106	}
   107	
   108	@test "nodos: la regex de variantes *Tool escapa los puntos (n8n-nodes-base.if no deja pasar n8n-nodes-baseXifTool)" {
   109	  run bash -c "source '$RAIZ/tests/lib/n8n-nodos.bash'; printf '%s\n' n8n-nodes-base.if n8n-nodes-base.httpRequest | regex_variantes_tool"
   110	  [ "$status" -eq 0 ]
   111	  local re="$output"
   112	  grep -Eq "$re" <<<'n8n-nodes-base.ifTool'
   113	  grep -Eq "$re" <<<'n8n-nodes-base.httpRequestTool'
   114	  run grep -Eq "$re" <<<'n8n-nodes-baseXifTool'
   115	  [ "$status" -ne 0 ] || { echo "la regex deja pasar n8n-nodes-baseXifTool"; return 1; }
   116	  run grep -Eq "$re" <<<'n8n-nodes-base.if'
   117	  [ "$status" -ne 0 ] || { echo "la regex deja pasar n8n-nodes-base.if"; return 1; }
   118	  run grep -Eq "$re" <<<'xn8n-nodes-base.ifTool'
   119	  [ "$status" -ne 0 ] || { echo "la regex deja pasar xn8n-nodes-base.ifTool"; return 1; }
   120	}

exec
/bin/bash -lc "printf '%s\\n' '===== workflows ====='; for f in .github/workflows/*.yml .github/workflows/*.yaml; do [ -f \""'$f" ] || continue; echo "--- $f"; nl -ba "$f"; done; printf '"'%s\\n' '===== harness cited areas ====='; nl -ba tests/n8n/harness.sh | sed -n '1,260p'; printf '%s\\n' '===== Makefile / runners ====='; nl -ba Makefile | sed -n '1,220p'; nl -ba tests/n8n/correr.sh | sed -n '1,220p'; nl -ba tests/n8n/verificar_tap.sh | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
===== workflows =====
--- .github/workflows/ci.yml
     1	name: CI
     2	
     3	on:
     4	  push:
     5	    branches: [main]
     6	  pull_request:
     7	
     8	permissions:
     9	  contents: read
    10	
    11	jobs:
    12	  pruebas:
    13	    name: Pruebas y lint (sin servicios externos)
    14	    runs-on: ubuntu-latest
    15	    steps:
    16	      - name: Clonar el repositorio
    17	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    18	        with:
    19	          persist-credentials: false
    20	
    21	      - name: Instalar Node
    22	        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
    23	        with:
    24	          node-version: '22'
    25	
    26	      - name: Instalar bats, shellcheck, yamllint y envsubst
    27	        run: |
    28	          sudo apt-get update
    29	          sudo apt-get install -y --no-install-recommends bats shellcheck yamllint jq python3-yaml gettext-base
    30	
    31	      # Binario oficial (como en hefesto-portal): `make secretos` y varios bats
    32	      # exigen gitleaks y no está en apt.
    33	      - name: Instalar gitleaks
    34	        env:
    35	          VERSION: 8.30.1
    36	          SHA256: 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb
    37	        run: |
    38	          set -euo pipefail
    39	          a="gitleaks_${VERSION}_linux_x64.tar.gz"
    40	          curl -fsSL -o "$RUNNER_TEMP/$a" "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/$a"
    41	          printf '%s  %s\n' "$SHA256" "$RUNNER_TEMP/$a" | sha256sum -c -
    42	          sudo tar -xzf "$RUNNER_TEMP/$a" -C /usr/local/bin gitleaks
    43	          gitleaks version
    44	
    45	      - name: Validar los packs
    46	        run: make validar-packs
    47	
    48	      - name: Tests bats (todo tests/ menos tests/n8n y tests/n8n-pendientes, que usan docker y corren en e2e-n8n.yml y n8n-pendientes.yml)
    49	        # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8 (unknown test name).
    50	        env:
    51	          LANG: C
    52	          LC_ALL: C
    53	        # extglob: tests/!(n8n|n8n-pendientes) es todo tests/ menos los dos directorios con docker, sin `ls | grep` (SC2010/SC2046 en actionlint).
    54	        shell: bash -O extglob -eo pipefail {0}
    55	        run: bats --recursive tests/!(n8n|n8n-pendientes)
    56	
    57	      - name: Tests de JS (node --check y node --test)
    58	        run: make test-js
    59	
    60	      - name: Lint (shellcheck, node --check, yamllint, gitleaks y clave age en modo estricto)
    61	        # shellcheck (Haskell) revienta al citar «→» si el runner no tiene locale UTF-8.
    62	        env:
    63	          LANG: C.UTF-8
    64	          LC_ALL: C.UTF-8
    65	        run: make lint ESTRICTO=1
    66	
    67	  n8n-contrato-flow:
    68	    name: n8n contrato Flow (contenedores)
    69	    runs-on: ubuntu-latest
    70	    timeout-minutes: 45
    71	    steps:
    72	      - name: Clonar el repositorio
    73	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    74	        with:
    75	          persist-credentials: false
    76	
    77	      - name: Instalar bats y jq
    78	        run: |
    79	          sudo apt-get update
    80	          sudo apt-get install -y --no-install-recommends bats jq
    81	
    82	      - name: Comprobar la fixture de hefesto-registro (sin checkout de otro repo ni credenciales)
    83	        run: cd tests/n8n/fixtures/hefesto-registro && sha256sum --quiet -c SHA256SUMS
    84	
    85	      # Postgres 17, n8n y el stub de Flow en una red docker --internal; todo se destruye al final (correr.sh).
    86	      # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8: locale C, como en el job de pruebas.
    87	      - name: Contrato de Flow y regresión de 01-flow-procesar (n8n, Postgres y stub de Flow en contenedores)
    88	        env:
    89	          LANG: C
    90	          LC_ALL: C
    91	          HF_N8N_PREFIJO: hf-n8n-ci
    92	          BATS_FILTRO: '^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)'
    93	        run: |
    94	          set -uo pipefail
    95	          rc=0
    96	          tests/n8n/correr.sh >"$RUNNER_TEMP/n8n.tap" || rc=$?
    97	          cat "$RUNNER_TEMP/n8n.tap"
    98	          test "$rc" = 0
    99	          tests/n8n/verificar_tap.sh "$RUNNER_TEMP/n8n.tap"
--- .github/workflows/e2e-n8n.yml
     1	name: E2E n8n
     2	
     3	# make test-n8n (n8n real + Postgres del registro + stubs) con el docker del runner. Usa el token de solo lectura
     4	# de hefesto-registro, así que NUNCA corre en eventos de pull request (un PR puede editar este archivo y
     5	# usar el secret): solo a mano (develop o main) y en push a main (release), bajo el environment e2e-n8n, que entrega
     6	# REGISTRO_READ_TOKEN solo a develop y main. No corre en cada merge a develop: gasta minutos de Actions.
     7	on:
     8	  workflow_dispatch:
     9	    inputs:
    10	      bats_filtro:
    11	        description: "Regex de nombres de test (BATS_FILTRO); vacío = todos. Cobranza: ^b:"
    12	        type: string
    13	        required: false
    14	        default: ""
    15	      registro_ref:
    16	        description: "Rama o tag de hefesto-registro (migraciones del registro)"
    17	        type: string
    18	        required: false
    19	        default: main
    20	  push:
    21	    branches: [main]
    22	
    23	permissions:
    24	  contents: read
    25	
    26	concurrency:
    27	  group: e2e-n8n-${{ github.ref }}
    28	  cancel-in-progress: true
    29	
    30	jobs:
    31	  e2e:
    32	    name: E2E de n8n (docker del runner)
    33	    runs-on: ubuntu-latest
    34	    # REGISTRO_READ_TOKEN es secret del environment e2e-n8n (ramas develop y main), no del repositorio.
    35	    environment: e2e-n8n
    36	    timeout-minutes: 60
    37	    steps:
    38	      - name: Clonar el bundle
    39	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    40	        with:
    41	          path: hefesto-bundle
    42	          persist-credentials: false
    43	
    44	      # hefesto-registro es privado: el GITHUB_TOKEN de este repo no lo lee. Token de solo lectura
    45	      # (contents:read sobre hefesto-registro y nada más) en el secret REGISTRO_READ_TOKEN del environment e2e-n8n.
    46	      - name: Comprobar el secret del registro
    47	        env:
    48	          REGISTRO_READ_TOKEN: ${{ secrets.REGISTRO_READ_TOKEN }}
    49	        run: |
    50	          test -n "$REGISTRO_READ_TOKEN" || {
    51	            echo "::error::falta el secret REGISTRO_READ_TOKEN (token de solo lectura de Hefesto-spa/hefesto-registro)"
    52	            exit 1
    53	          }
    54	
    55	      - name: Clonar hefesto-registro (migraciones)
    56	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    57	        with:
    58	          repository: Hefesto-spa/hefesto-registro
    59	          ref: ${{ inputs.registro_ref || 'main' }}
    60	          token: ${{ secrets.REGISTRO_READ_TOKEN }}
    61	          path: hefesto-registro
    62	          persist-credentials: false
    63	
    64	      - name: Instalar bats y jq
    65	        run: |
    66	          sudo apt-get update
    67	          sudo apt-get install -y --no-install-recommends bats jq
    68	
    69	      - name: make test-n8n
    70	        working-directory: hefesto-bundle
    71	        shell: bash
    72	        # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8 (unknown test name).
    73	        env:
    74	          LANG: C
    75	          LC_ALL: C
    76	          HEFESTO_REGISTRO: ${{ github.workspace }}/hefesto-registro
    77	          BATS_FILTRO: ${{ inputs.bats_filtro }}
    78	        # set -o pipefail explícito: sin él, el `| tee` devolvería 0 aunque make falle.
    79	        run: |
    80	          set -o pipefail
    81	          make test-n8n 2>&1 | tee "$RUNNER_TEMP/e2e-n8n.log"
    82	
    83	      # Las credenciales del harness son aleatorias de la corrida y se destruyen al terminar; el log no lleva
    84	      # el token del registro (persist-credentials: false y nunca se imprime).
    85	      - name: Subir el log si falla
    86	        if: failure()
    87	        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
    88	        with:
    89	          name: e2e-n8n-log
    90	          path: ${{ runner.temp }}/e2e-n8n.log
    91	          retention-days: 7
--- .github/workflows/fixture-registro.yml
     1	name: Fixture hefesto-registro igual al origen
     2	
     3	# No corre en pull_request: un PR puede modificar este workflow y usar el secreto del environment.
     4	on:
     5	  push:
     6	    branches: [main]
     7	  workflow_dispatch:
     8	
     9	permissions:
    10	  contents: read
    11	
    12	jobs:
    13	  fixture-registro-origen:
    14	    name: Fixture hefesto-registro igual al origen
    15	    runs-on: ubuntu-latest
    16	    timeout-minutes: 10
    17	    environment: e2e-n8n
    18	    permissions:
    19	      contents: read
    20	    steps:
    21	      - name: Clonar el repositorio
    22	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    23	        with:
    24	          persist-credentials: false
    25	
    26	      - name: Clonar hefesto-registro en el commit de ORIGEN (solo lectura)
    27	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    28	        with:
    29	          repository: Hefesto-spa/hefesto-registro
    30	          ref: 8b69ea366c4180949f081d03fa8b0baf9db38d31
    31	          token: ${{ secrets.REGISTRO_READ_TOKEN }}
    32	          path: .origen/hefesto-registro
    33	          persist-credentials: false
    34	
    35	      - name: Comparar la fixture con el origen
    36	        env:
    37	          HEFESTO_REGISTRO: ${{ github.workspace }}/.origen/hefesto-registro
    38	        run: tests/n8n/fixture_registro.sh
--- .github/workflows/n8n-pendientes.yml
     1	name: n8n pendientes (manual)
     2	
     3	on:
     4	  workflow_dispatch:
     5	
     6	permissions:
     7	  contents: read
     8	
     9	# Hallazgo e) de «Clave canónica»: conocido en rojo, requiere una migración en hefesto-registro y no es obligatorio.
    10	# Se lanza a mano; no corre en pull_request para no romper los checks del PR.
    11	jobs:
    12	  n8n-pendientes:
    13	    name: n8n hallazgos pendientes Flow (no obligatorio)
    14	    runs-on: ubuntu-latest
    15	    timeout-minutes: 45
    16	    steps:
    17	      - name: Clonar el repositorio
    18	        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    19	        with:
    20	          persist-credentials: false
    21	
    22	      - name: Instalar bats y jq
    23	        run: |
    24	          sudo apt-get update
    25	          sudo apt-get install -y --no-install-recommends bats jq
    26	
    27	      - name: Comprobar la fixture de hefesto-registro
    28	        run: cd tests/n8n/fixtures/hefesto-registro && sha256sum --quiet -c SHA256SUMS
    29	
    30	      - name: Hallazgos pendientes de contrato Flow (n8n, Postgres y stub de Flow en contenedores)
    31	        env:
    32	          LANG: C
    33	          LC_ALL: C
    34	          HF_N8N_PREFIJO: hf-n8n-pend
    35	          BATS_RUTA: tests/n8n-pendientes
    36	        run: tests/n8n/correr.sh
===== harness cited areas =====
     1	#!/usr/bin/env bash
     2	# Entorno DESECHABLE para probar los workflows de n8n de punta a punta, sin tocar ningún servicio real.
     3	#
     4	#   tests/n8n/harness.sh arriba   levanta todo y escribe $HF_N8N_RUN/env (lo carga tests/n8n/helpers.bash)
     5	#   tests/n8n/harness.sh abajo    borra contenedores, red, imagen local y el directorio de la corrida
     6	#
     7	# Piezas (todas en una red docker --internal: sin salida a Internet y sin ningún puerto publicado en el host):
     8	#   <p>-pg    Postgres 17 (digest fijado, el mismo de hefesto-registro) con dos bases: hefesto_registry
     9	#             (migraciones de la fixture versionada de hefesto-registro o HEFESTO_REGISTRO=<ruta> + catálogo de
    10	#             tests/golden/planes.sql) y n8n (la de la app).
    11	#   <p>-stub  tests/n8n/stub/stub.py: Flow, Cloudflare, Coolify, Chatwoot, Resend y healthchecks falsos.
    12	#   <p>-host  "host de tenants": despachador HTTPS con TLS mutuo (dispatcher.py) y los STUBS de ops-dispatch y
    13	#             hefesto-secret-escrow como comandos forzados (n8n no usa SSH: ver n8n/README.md, hallazgos 1 a 3). El token
    14	#             de Coolify lo tiene SOLO este host (§6 opción a: acción coolify); n8n no tiene credencial de Coolify.
    15	#   <p>-cli   cliente curl dentro de la red (los tests disparan los webhooks desde aquí).
    16	#   <p>-stub-ded / <p>-host-ded   el servidor DEDICADO 'ded-ruteo' del ruteo por servidor: otro stub (su Coolify, con su
    17	#             token, que solo tiene su host) y otro host (su despachador, con SU CA y sus certificados). Las copias de ruteo de ese servidor
    18	#             (scripts/n8n-ruta-servidor.sh) llevan sus credenciales; tests/n8n/97_ruteo_servidor.bats.
    19	#   <p>-n8n   n8nio/n8n fijado por digest, nodos comunitarios desactivados, sin telemetría, Code node excluido.
    20	# Todas las credenciales son valores aleatorios de esta corrida (openssl rand), viajan por variables de
    21	# entorno o archivos 0600 del directorio temporal y se borran con `abajo`. Nunca se escriben en el repo.
    22	set -euo pipefail
    23	
    24	RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
    25	P="${HF_N8N_PREFIJO:-hf-n8n-test}"
    26	RED="$P-net" PG="$P-pg" STUB="$P-stub" HOSTC="$P-host" CLI="$P-cli" N8N="$P-n8n" IMG_HOST="$P-host:local"
    27	STUBD="$P-stub-ded" HOSTD="$P-host-ded" DEDICADO=ded-ruteo
    28	# n8n "stable" al 2026-10-01: 2.41.5 (docker pull n8nio/n8n:stable y :2.41.5 dan el mismo digest).
    29	IMG_N8N="n8nio/n8n:2.41.5@sha256:6f532d3b819cfe66c6a13c5375228f312c53df1abaa11a377eb8c3d3f105c363"
    30	IMG_PG="postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24"
    31	IMG_PY="python:3.13-alpine@sha256:79e7a9b9ff1cbceff819f856fb374477792a5967759d94df266de7b7b4120e6f"
    32	REGISTRO="${HEFESTO_REGISTRO:-$RAIZ/tests/n8n/fixtures/hefesto-registro}"
    33	DOMINIO=hefesto.test
    34	# Slugs que los tests pueden usar (helpers.bash: slug_libre): cada uno tiene alias de red <slug> y erp-<slug>
    35	# hacia el stub, para que el healthcheck del alta llegue a algo. Docker no resuelve comodines.
    36	SLUGS="$(seq -f 'tienda-%02g' 1 80 | tr '\n' ' ')"
    37	
    38	log() { printf '[harness] %s\n' "$*" >&2; }
    39	
    40	contenedores_abajo() {
    41	  local c
    42	  for c in "$N8N" "$CLI" "$HOSTC" "$HOSTD" "$P-rogue" "$STUB" "$STUBD" "$PG"; do docker rm -f "$c" >/dev/null 2>&1 || true; done
    43	  docker network rm "$RED" >/dev/null 2>&1 || true
    44	}
    45	
    46	abajo() {
    47	  contenedores_abajo
    48	  docker image rm -f "$IMG_HOST" >/dev/null 2>&1 || true
    49	  if [[ -n "${HF_N8N_RUN:-}" && -d "$HF_N8N_RUN" && "$(basename "$HF_N8N_RUN")" == hf-n8n.* ]]; then rm -rf "$HF_N8N_RUN"; fi
    50	}
    51	
    52	esperar() { # esperar <descripción> <segundos> <comando…>; si se agota, deja la salida del último intento y el estado de los contenedores
    53	  local que="$1" max="$2" salida="" tapar="" estado="" v c; shift 2
    54	  for _ in $(seq 1 "$max"); do salida="$("$@" 2>&1)" && return 0; sleep 1; done
    55	  # Los secretos de la corrida (S_*, hex) nunca llegan al log: se tapan antes de imprimir.
    56	  for v in $(compgen -v S_ || true); do
    57	    if [[ -n "${!v}" ]]; then tapar+="s/${!v}/[secreto]/g;"; fi
    58	  done
    59	  log "tiempo agotado esperando $que; salida del último intento:"
    60	  printf '%s\n' "$salida" | tail -n 20 | sed "${tapar}s/^/[harness]   | /" >&2
    61	  if [[ -n "${P:-}" ]] && command -v docker >/dev/null 2>&1; then
    62	    estado="$(docker ps -a --format '{{.Names}} {{.Status}}' 2>&1 | awk -v p="$P-" 'index($1, p) == 1' || true)"
    63	    printf '%s\n' "$estado" | sed "${tapar}s/^/[harness]   ps | /" >&2
    64	    for c in "$P-host" "$P-host-ded"; do
    65	      awk -v c="$c" '$1 == c { f = 1 } END { exit !f }' <<<"$estado" || continue
    66	      docker logs --tail 20 "$c" 2>&1 | sed "${tapar}s/^/[harness]   $c | /" >&2 || true
    67	    done
    68	  fi
    69	  return 1
    70	}
    71	
    72	psql_super() { docker exec -i -e PGOPTIONS='-c client_min_messages=warning' "$PG" psql -X -q -v ON_ERROR_STOP=1 -U postgres "$@"; }
    73	
    74	# pki_generar <dir> [san]: CA desechable + certificado del servidor (SAN ops-host, u otro) + un certificado de cliente
    75	# por llave (CN n8n-ops y n8n-escrow). Todo ECDSA P-256, validez de 2 días, solo para esta corrida.
    76	pki_generar() {
    77	  local d="$1" san="${2:-ops-host}" n
    78	  mkdir -p "$d"
    79	  openssl ecparam -name prime256v1 -genkey -noout -out "$d/ca.key"
    80	  openssl req -x509 -new -key "$d/ca.key" -sha256 -days 2 -subj /CN=hefesto-test-ca -out "$d/ca.pem" \
    81	    -addext basicConstraints=critical,CA:TRUE -addext keyUsage=critical,keyCertSign
    82	  # emitir <nombre> <CN> <extendedKeyUsage> <subjectAltName>
    83	  emitir() {
    84	    openssl ecparam -name prime256v1 -genkey -noout -out "$d/$1.key"
    85	    openssl req -new -key "$d/$1.key" -subj "/CN=$2" -out "$d/$1.csr"
    86	    printf 'basicConstraints=CA:FALSE\nextendedKeyUsage=%s\nsubjectAltName=%s\n' "$3" "$4" >"$d/$1.ext"
    87	    openssl x509 -req -in "$d/$1.csr" -CA "$d/ca.pem" -CAkey "$d/ca.key" -CAcreateserial -days 2 -sha256 \
    88	      -extfile "$d/$1.ext" -out "$d/$1.pem" 2>/dev/null
    89	  }
    90	  emitir server "$san" serverAuth "DNS:$san"
    91	  emitir ops n8n-ops clientAuth DNS:n8n-ops
    92	  emitir escrow n8n-escrow clientAuth DNS:n8n-escrow
    93	  for n in server ops escrow; do rm -f "$d/$n.csr" "$d/$n.ext"; done
    94	}
    95	
    96	arriba() {
    97	  [[ -x "$REGISTRO/bin/migrar" ]] || { log "falta $REGISTRO/bin/migrar (HEFESTO_REGISTRO apunta al repo hefesto-registro)"; exit 1; }
    98	  if [[ -f "$REGISTRO/SHA256SUMS" ]]; then
    99	    ( cd "$REGISTRO" && sha256sum --quiet -c SHA256SUMS ) || {
   100	      log "la fixture de hefesto-registro no cuadra con su SHA256SUMS"
   101	      exit 1
   102	    }
   103	  fi
   104	  contenedores_abajo
   105	  # correr.sh crea el directorio y lo pasa (así `abajo` lo borra aunque `arriba` falle a mitad).
   106	  HF_N8N_RUN="${HF_N8N_RUN:-$(mktemp -d "${TMPDIR:-/tmp}/hf-n8n.XXXXXX")}"
   107	  export HF_N8N_RUN
   108	  chmod 700 "$HF_N8N_RUN"
   109	  local R="$HF_N8N_RUN" s
   110	  umask 077
   111	  # shellcheck disable=SC2154 # S_* se definen con printf -v
   112	  # ── secretos de esta corrida ──
   113	  for s in PG_SUPER N8N_APP N8N_WRITER ENC HMAC FLOW_KEY FLOW_SECRET CF COOLIFY CW RESEND_ADMIN RESEND_SEND PUENTE COOLIFY_DED OTRO_DED SEEDER; do
   114	    printf -v "S_$s" '%s' "$(openssl rand -hex 24)"
   115	  done
   116	  local SEG; SEG="seg$(openssl rand -hex 10)"
   117	  # PKI de esta corrida (la CA solo firma estos tres certificados): el servidor del despachador (SAN ops-host) y un
   118	  # certificado de cliente por llave, como las dos llaves SSH de antes (ops y escrow). El CN decide a qué ruta llega.
   119	  pki_generar "$R/pki"
   120	  # El dedicado tiene su propia CA: ni el certificado de cliente del compartido entra a su despachador, ni el suyo al
   121	  # compartido (n8n/README.md, «Ruteo por servidor»: una credencial por servidor).
   122	  pki_generar "$R/pki-ded" ops-ded
   123	
   124	  log "red interna $RED"
   125	  # Subred explícita: con muchas redes compose en el host, los pools por defecto de Docker se agotan.
   126	  SUBRED="${HF_N8N_SUBRED:-10.241.73.0/28}"
   127	  # IP literal del stub del dedicado: el CHECK de coolify_url del registro (0012) solo admite http:// hacia una IP privada
   128	  # literal (host + 9 dentro de la /28; la subred es 10/8, privada), nunca un nombre.
   129	  IPD="${SUBRED%/*}"; IPD="${IPD%.*}.$(( ${IPD##*.} + 9 ))"
   130	  docker network create --internal --subnet "$SUBRED" "$RED" >/dev/null
   131	
   132	  log "postgres (registro + base de n8n)"
   133	  POSTGRES_PASSWORD="$S_PG_SUPER" docker run -d --name "$PG" --network "$RED" -e POSTGRES_PASSWORD \
   134	    -e POSTGRES_DB=hefesto_registry "$IMG_PG" >/dev/null
   135	  esperar postgres 60 docker exec "$PG" psql -X -q -h 127.0.0.1 -U postgres -d hefesto_registry -c 'SELECT 1'
   136	  sleep 1
   137	  esperar postgres 30 docker exec "$PG" psql -X -q -h 127.0.0.1 -U postgres -d hefesto_registry -c 'SELECT 1'
   138	  PSQL="docker exec -i $PG psql -U postgres -d hefesto_registry" "$REGISTRO/bin/migrar" aplicar >/dev/null
   139	  # `sembrar` ya no corre con el administrador: exige PSQL_SEMBRAR conectado como registry_seeder (login sin
   140	  # privilegios que crea la migración de hefesto-registro; su contraseña se fija aparte). Aquí la contraseña es
   141	  # aleatoria de esta corrida: se fija por stdin y viaja a psql por PGPASSWORD (docker exec -e PGPASSWORD toma el
   142	  # valor del entorno), nunca en argv ni en un archivo. -h 127.0.0.1 fuerza autenticación por contraseña.
   143	  psql_super -d hefesto_registry <<SQL
   144	ALTER ROLE registry_seeder PASSWORD '$S_SEEDER';
   145	SQL
   146	  PGPASSWORD="$S_SEEDER" PSQL_SEMBRAR="docker exec -i -e PGPASSWORD $PG psql -h 127.0.0.1 -U registry_seeder -d hefesto_registry" \
   147	    "$REGISTRO/bin/migrar" sembrar "$RAIZ/tests/golden/planes.sql" >/dev/null
   148	  # Contraseñas por stdin (no aparecen en argv). Configuración NO secreta de los workflows como GUC del rol.
   149	  psql_super -d postgres <<SQL
   150	CREATE ROLE n8n_app LOGIN PASSWORD '$S_N8N_APP';
   151	CREATE DATABASE n8n OWNER n8n_app;
   152	ALTER ROLE n8n_writer PASSWORD '$S_N8N_WRITER';
   153	SQL
   154	  {
   155	    echo "ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.flow_api_key = '$S_FLOW_KEY';"
   156	    local k v
   157	    while read -r k v; do
   158	      echo "ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.$k = '$v';"
   159	    done <<CFG
   160	flow_api_base http://stub/flow
   161	flow_url_confirmacion https://hooks.$DOMINIO/webhook/flow/$SEG/confirmacion
   162	flow_url_retorno https://portal.$DOMINIO/retorno
   163	cf_api_base http://stub/cf/client/v4
   164	cf_zone_id zonatest0123
   165	dominio_base $DOMINIO
   166	dns_destino vps-test.$DOMINIO
   167	coolify_poll_seconds 1
   168	coolify_poll_max 5
   169	chatwoot_url http://stub/chatwoot
   170	resend_api_base http://stub/resend
   171	resend_domain_id dom_test_avisos
   172	mail_from Hefesto <avisos@$DOMINIO>
   173	admin_email admin@$DOMINIO
   174	health_scheme http
   175	health_tries 3
   176	health_wait_seconds 1
   177	backoff_unidad 1 second
   178	ops_dispatch_url https://ops-host:8443
   179	escrow_url https://ops-host:8443
   180	portal_url https://portal.$DOMINIO
   181	flow_cupon_referido cupon-referido-test
   182	cola_reintento 2 seconds
   183	reconciliar_pendiente 1 second
   184	zonas_propias kraftdo.test
   185	flow_tokens_desconocidos_umbral 5
   186	CFG
   187	    # Datos de prueba: catálogo a la venta (el golden lo siembra inactivo y a precio 0), basico sin prueba
   188	    # (camino de pago inmediato) e intermedio con prueba de 30 días (registro de tarjeta, C2), y un servidor.
   189	    cat <<'SQL'
   190	SET ROLE registry_owner;
   191	SET search_path = registry;
   192	UPDATE plans SET is_active = true, price_monthly = CASE code WHEN 'basico' THEN 29990 WHEN 'intermedio' THEN 49990 ELSE 89990 END,
   193	                 trial_days = CASE code WHEN 'basico' THEN 0 ELSE 30 END;
   194	-- requires_dedicated (Premium en VPS aparte, DECISIÓN 11-1) ya viene sembrado desde planes.yml por el golden
   195	RESET ROLE;
   196	SET search_path = registry;
   197	INSERT INTO servers (name, role, status, accepts_new_tenants, coolify_server_uuid, ram_total_mb)
   198	VALUES ('vps-control', 'control', 'active', false, 'srv-control', 47000),
   199	       ('vps-test', 'tenants', 'active', true, 'srv-test-uuid', 470000);
   200	INSERT INTO server_metrics (server_id, ram_used_mb, ram_used_pct)
   201	SELECT id, 10000, 2.13 FROM servers WHERE name = 'vps-test';
   202	SQL
   203	  } | psql_super -d hefesto_registry
   204	
   205	  log "stub de APIs"
   206	  local alias=(--network-alias stub) sl
   207	  for sl in $SLUGS; do alias+=(--network-alias "$sl.$DOMINIO" --network-alias "erp-$sl.$DOMINIO"); done
   208	  STUB_FLOW_API_KEY="$S_FLOW_KEY" STUB_FLOW_SECRET="$S_FLOW_SECRET" STUB_CF_TOKEN="$S_CF" \
   209	  STUB_COOLIFY_TOKEN="$S_COOLIFY" STUB_CHATWOOT_TOKEN="$S_CW" STUB_RESEND_ADMIN="$S_RESEND_ADMIN" \
   210	  STUB_RESEND_SEND="$S_RESEND_SEND" docker run -d --name "$STUB" --network "$RED" "${alias[@]}" \
   211	    -e STUB_FLOW_API_KEY -e STUB_FLOW_SECRET -e STUB_CF_TOKEN -e STUB_COOLIFY_TOKEN -e STUB_CHATWOOT_TOKEN \
   212	    -e STUB_RESEND_ADMIN -e STUB_RESEND_SEND -e STUB_TENANT_DOMAIN="$DOMINIO" \
   213	    -v "$RAIZ/tests/n8n/stub/stub.py:/stub.py:ro" "$IMG_PY" python3 -u /stub.py >/dev/null
   214	
   215	  log "stub del servidor dedicado $DEDICADO (su Coolify, con su token)"
   216	  STUB_FLOW_API_KEY="$S_OTRO_DED" STUB_FLOW_SECRET="$S_OTRO_DED" STUB_CF_TOKEN="$S_OTRO_DED" \
   217	  STUB_COOLIFY_TOKEN="$S_COOLIFY_DED" STUB_CHATWOOT_TOKEN="$S_OTRO_DED" STUB_RESEND_ADMIN="$S_OTRO_DED" \
   218	  STUB_RESEND_SEND="$S_OTRO_DED" docker run -d --name "$STUBD" --network "$RED" --ip "$IPD" --network-alias stub-ded \
   219	    -e STUB_FLOW_API_KEY -e STUB_FLOW_SECRET -e STUB_CF_TOKEN -e STUB_COOLIFY_TOKEN -e STUB_CHATWOOT_TOKEN \
   220	    -e STUB_RESEND_ADMIN -e STUB_RESEND_SEND -e STUB_TENANT_DOMAIN="$DOMINIO" \
   221	    -v "$RAIZ/tests/n8n/stub/stub.py:/stub.py:ro" "$IMG_PY" python3 -u /stub.py >/dev/null
   222	
   223	  log "host de tenants (despachador HTTPS con TLS mutuo + stubs de ops-dispatch y escrow) + cliente curl"
   224	  docker build -q -t "$IMG_HOST" -f "$RAIZ/tests/n8n/stub/Dockerfile.host" "$RAIZ/tests/n8n/stub" >/dev/null
   225	  # El servidor recibe su certificado, su llave y la CA de los clientes antes de arrancar (docker create + cp + start).
   226	  # El token de Coolify va SOLO al host (como el archivo de token de root 0600 del real), con la URL, el servidor y el dominio
   227	  # base del host: n8n nunca los elige.
   228	  STUB_COOLIFY_TOKEN="$S_COOLIFY" docker create --name "$HOSTC" --network "$RED" --network-alias ops-host --user hefesto-ops \
   229	    -e STUB_SERVER_NAME=vps-test -e STUB_COOLIFY_URL=http://stub/coolify -e STUB_COOLIFY_TOKEN \
   230	    -e STUB_COOLIFY_SERVIDOR=srv-test-uuid -e STUB_DOMINIO_BASE="$DOMINIO" "$IMG_HOST" >/dev/null
   231	  mkdir "$R/pki-servidor" && cp "$R/pki/ca.pem" "$R/pki/server.pem" "$R/pki/server.key" "$R/pki-servidor/"
   232	  chmod 755 "$R/pki-servidor" && chmod 644 "$R/pki-servidor/ca.pem" "$R/pki-servidor/server.pem" "$R/pki-servidor/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI
   233	  docker cp "$R/pki-servidor/." "$HOSTC:/etc/hefesto-dispatcher/" >/dev/null
   234	  docker start "$HOSTC" >/dev/null
   235	  # El host del dedicado: el mismo stub, con SU certificado de servidor (SAN ops-ded) y SU CA de clientes.
   236	  STUB_COOLIFY_TOKEN="$S_COOLIFY_DED" docker create --name "$HOSTD" --network "$RED" --network-alias ops-ded --user hefesto-ops \
   237	    -e STUB_SERVER_NAME="$DEDICADO" -e STUB_COOLIFY_URL="http://$IPD/coolify" -e STUB_COOLIFY_TOKEN \
   238	    -e STUB_COOLIFY_SERVIDOR=srv-ded-uuid -e STUB_DOMINIO_BASE="$DOMINIO" "$IMG_HOST" >/dev/null
   239	  mkdir "$R/pki-ded-servidor" && cp "$R/pki-ded/ca.pem" "$R/pki-ded/server.pem" "$R/pki-ded/server.key" "$R/pki-ded-servidor/"
   240	  chmod 755 "$R/pki-ded-servidor" && chmod 644 "$R/pki-ded-servidor/ca.pem" "$R/pki-ded-servidor/server.pem" "$R/pki-ded-servidor/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI
   241	  docker cp "$R/pki-ded-servidor/." "$HOSTD:/etc/hefesto-dispatcher/" >/dev/null
   242	  docker start "$HOSTD" >/dev/null
   243	  # El cliente de pruebas lleva la CA y los dos certificados de cliente (para probar el despachador con curl).
   244	  docker run -d --name "$CLI" --network "$RED" --entrypoint sleep "$IMG_HOST" infinity >/dev/null
   245	  docker exec "$CLI" mkdir /pki
   246	  docker cp "$R/pki/." "$CLI:/pki/" >/dev/null
   247	  esperar despachador 30 docker exec "$CLI" curl -sS --cacert /pki/ca.pem --cert /pki/ops.pem --key /pki/ops.key \
   248	    -X POST --data '{"args":[]}' https://ops-host:8443/v1/ops/cuotas
   249	  docker exec "$CLI" mkdir /pki-ded
   250	  docker cp "$R/pki-ded/." "$CLI:/pki-ded/" >/dev/null
   251	  esperar "despachador del dedicado" 30 docker exec "$CLI" curl -sS --cacert /pki-ded/ca.pem --cert /pki-ded/ops.pem \
   252	    --key /pki-ded/ops.key -X POST --data '{"args":[]}' https://ops-ded:8443/v1/ops/cuotas
   253	  esperar "stub del dedicado" 30 docker exec "$CLI" curl -fsS http://stub-ded/_control/requests
   254	  # las sondas de arriba dejan llamadas en los registros: los tests parten de registros vacíos
   255	  docker exec "$HOSTC" sh -c ': >/var/lib/stub/ops.log; : >/var/lib/stub/dispatcher.log'
   256	  docker exec "$HOSTD" sh -c ': >/var/lib/stub/ops.log; : >/var/lib/stub/dispatcher.log'
   257	
   258	  log "n8n $IMG_N8N"
   259	  cat >"$R/n8n.env" <<ENV
   260	DB_TYPE=postgresdb
===== Makefile / runners =====
     1	# Nada de esto toca la red ni un servidor: todo corre en local.
     2	SHELL := /bin/bash
     3	.DEFAULT_GOAL := help
     4	
     5	SCRIPTS_SH := $(wildcard scripts/*.sh scripts/lib/*.sh scripts/ciclo/*.sh scripts/ciclo/lib/*.sh scripts/branding/*.sh scripts/packs/*.sh scripts/bootstrap/*.sh scripts/bootstrap/lib/*.sh scripts/reubicar/*.sh tests/n8n/*.sh tests/vivo/*.sh) \
     6	              tests/n8n/stub/ops-dispatch tests/n8n/stub/hefesto-secret-escrow tests/reubicar/stubs/curl tests/reubicar/stubs/age tests/reubicar/stubs/ssh .githooks/pre-commit
     7	SALIDA_DIR ?= $(CURDIR)/salida
     8	GOLDEN_DIR ?= $(CURDIR)/tests/golden
     9	# Entradas fijas de los golden files de render (tests/render/golden.bats usa las mismas).
    10	GOLDEN_ID := c7k2m9x
    11	GOLDEN_SLUG := ferreteria-sur
    12	GOLDEN_DOMINIO := hefesto.example
    13	export SALIDA_DIR
    14	
    15	JS_FILES := $(wildcard n8n/lib/*.js n8n/test/*.js)
    16	
    17	.PHONY: help test test-js test-n8n n8n-secretos lint secretos hooks validar validar-packs render ejemplo golden limpiar
    18	
    19	help: ## Lista los objetivos
    20		@grep -E '^[a-z-]+:.*## ' $(MAKEFILE_LIST) | awk -F':.*## ' '{printf "  %-10s %s\n", $$1, $$2}'
    21	
    22	test: validar-packs ## Valida los packs, corre los tests bats sin docker (todo tests/ menos tests/n8n y tests/n8n-pendientes) y los de JS
    23		bats --recursive $(filter-out tests/n8n tests/n8n-pendientes,$(wildcard tests/*))
    24		$(MAKE) test-js
    25	
    26	test-js: ## Tests de la librería n8n (node:test, sin dependencias) y node --check
    27		@for f in $(JS_FILES); do node --check "$$f" || exit 1; done
    28		node --test n8n/test/*.test.js
    29	
    30	test-n8n: ## Workflows de n8n de punta a punta en contenedores desechables (docker; ver n8n/README.md)
    31		tests/n8n/correr.sh
    32	
    33	n8n-secretos: ## Verifica que n8n/workflows no traiga nada con forma de secreto
    34		scripts/n8n-verificar-secretos.sh
    35	
    36	lint: secretos ## shellcheck, yamllint, gitleaks y clave age (ESTRICTO=1: el marcador de .sops.yaml es error)
    37		shellcheck -x $(SCRIPTS_SH)
    38		@for f in $(JS_FILES); do node --check "$$f" || exit 1; done
    39		@if command -v yamllint >/dev/null 2>&1; then \
    40		  yamllint -c .yamllint planes plantilla packs; \
    41		else \
    42		  echo "aviso: yamllint no está instalado, se omite"; \
    43		fi
    44		scripts/verificar-sops.sh $(if $(ESTRICTO),--estricto)
    45	
    46	secretos: ## gitleaks sobre el historial (8.18: detect); falla si no está instalado
    47		@command -v gitleaks >/dev/null 2>&1 || { echo "error: falta gitleaks (make secretos no puede saltarse)" >&2; exit 1; }
    48		gitleaks detect --source . --config .gitleaks.toml --redact --no-banner
    49	
    50	hooks: ## Activa .githooks/ (pre-commit con gitleaks) en este clon
    51		git config core.hooksPath .githooks
    52	
    53	validar: ## Valida el esquema de planes.yml y complementos.yml
    54		scripts/validar-planes.sh
    55	
    56	validar-packs: ## Valida el esquema, placeholders y topes de plan de cada pack en packs/
    57		scripts/validar-pack.sh
    58	
    59	render: ## make render ID=<id> SLUG=<slug> PLAN=<plan> DOMINIO=<dominio>
    60		@test -n "$(ID)" -a -n "$(SLUG)" -a -n "$(PLAN)" -a -n "$(DOMINIO)" || \
    61		  { echo "uso: make render ID=<id> SLUG=<slug> PLAN=<plan> DOMINIO=<dominio>" >&2; exit 2; }
    62		scripts/render.sh "$(ID)" "$(SLUG)" "$(PLAN)" "$(DOMINIO)"
    63	
    64	ejemplo: ## Render de ejemplo: demointerno en premium bajo hefesto.example
    65		scripts/render.sh demointerno demointerno premium hefesto.example
    66	
    67	golden: ## Regenera tests/golden/ a propósito (revisar el diff de git antes de commitear)
    68		@mkdir -p "$(GOLDEN_DIR)"
    69		@tmp="$$(mktemp -d)"; trap 'rm -rf "$$tmp"' EXIT; \
    70		for plan in basico intermedio premium; do \
    71		  SALIDA_DIR="$$tmp" scripts/render.sh $(GOLDEN_ID) $(GOLDEN_SLUG) $$plan $(GOLDEN_DOMINIO) >/dev/null && \
    72		  cp "$$tmp/$(GOLDEN_ID)/compose.yml" "$(GOLDEN_DIR)/$$plan.yml" || exit 1; \
    73		done; \
    74		SALIDA_DIR="$$tmp" scripts/render.sh $(GOLDEN_ID) $(GOLDEN_SLUG) premium $(GOLDEN_DOMINIO) \
    75		  --perfil dedicado --ram-mb 16384 --cpus 6 >/dev/null && \
    76		cp "$$tmp/$(GOLDEN_ID)/compose.yml" "$(GOLDEN_DIR)/dedicado.yml" || exit 1
    77		scripts/planes-a-sql.sh >"$(GOLDEN_DIR)/planes.sql"
    78		@echo "golden regenerado en $(GOLDEN_DIR): revisa 'git diff tests/golden'"
    79	
    80	limpiar: ## Borra los composes renderizados en salida/
    81		rm -rf salida
     1	#!/usr/bin/env bash
     2	# make test-n8n: levanta el entorno desechable con la fixture versionada de hefesto-registro (o
     3	# HEFESTO_REGISTRO=<ruta>), corre tests/n8n/*.bats y lo destruye SIEMPRE (trap), y al
     4	# final comprueba con `docker ps -a` y `docker network ls` que no quedó nada con el prefijo de la corrida.
     5	# BATS_FILTRO=<regex> corre solo los tests cuyo nombre calce; BATS_RUTA=<ruta relativa a la raíz>
     6	# selecciona otro directorio de tests. Requiere docker, bats, jq, openssl
     7	# y usa la fixture versionada de hefesto-registro por defecto (o HEFESTO_REGISTRO=<ruta>).
     8	set -euo pipefail
     9	RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
    10	H="$RAIZ/tests/n8n/harness.sh"
    11	P="${HF_N8N_PREFIJO:-hf-n8n-test}"
    12	
    13	HF_N8N_RUN="$(mktemp -d "${TMPDIR:-/tmp}/hf-n8n.XXXXXX")"
    14	export HF_N8N_RUN
    15	
    16	limpiar() {
    17	  local r=$?
    18	  "$H" abajo || true
    19	  local quedan
    20	  quedan="$(docker ps -a --filter "name=^$P-" --format '{{.Names}}'; docker network ls --filter "name=^$P-" --format '{{.Name}}')"
    21	  if [[ -n "$quedan" ]]; then
    22	    echo "ERROR: quedaron recursos docker de la corrida:" >&2; echo "$quedan" >&2; r=1
    23	  else
    24	    echo "limpieza: docker ps -a y docker network ls sin recursos $P-*" >&2
    25	  fi
    26	  exit "$r"
    27	}
    28	trap limpiar EXIT INT TERM
    29	
    30	"$H" arriba >/dev/null
    31	bats ${BATS_FILTRO:+--filter "$BATS_FILTRO"} "$RAIZ/${BATS_RUTA:-tests/n8n}"
     1	#!/usr/bin/env bash
     2	set -euo pipefail
     3	export LC_ALL=C
     4	
     5	fallo() {
     6	  echo "verificar_tap: $*" >&2
     7	  exit 1
     8	}
     9	
    10	if [[ -z "${BATS_FILTRO:-}" ]]; then
    11	  echo "verificar_tap: falta BATS_FILTRO" >&2
    12	  exit 2
    13	fi
    14	
    15	if [[ $# -ne 1 ]]; then
    16	  echo "uso: $0 <tap>" >&2
    17	  exit 2
    18	fi
    19	
    20	tap=$1
    21	[[ -r "$tap" ]] || fallo "no se puede leer $tap"
    22	
    23	raiz="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
    24	if ! esperados="$(
    25	  sed -n 's/^@test "\(.*\)" {$/\1/p' "$raiz"/tests/n8n/*.bats |
    26	    sed 's/\\"/"/g' |
    27	    grep -E "$BATS_FILTRO" |
    28	    LC_ALL=C sort
    29	)"; then
    30	  fallo "no se pudieron obtener los nombres esperados"
    31	fi
    32	
    33	nombres_esperados=0
    34	if [[ -n "$esperados" ]]; then
    35	  nombres_esperados="$(printf '%s\n' "$esperados" | wc -l)"
    36	fi
    37	
    38	plan_count="$(grep -c '^1\.\.' "$tap" || true)"
    39	[[ "$plan_count" = 1 ]] || fallo "debe haber exactamente una línea de plan"
    40	plan="$(sed -n '/^1\.\./p' "$tap")"
    41	[[ "$plan" = "1..$nombres_esperados" ]] || fallo "plan incorrecto: se esperaba 1..$nombres_esperados"
    42	
    43	if grep -q '^not ok' "$tap"; then
    44	  fallo "la suite contiene un not ok"
    45	fi
    46	if grep -qiF '# skip' "$tap"; then
    47	  fallo "la suite contiene un skip"
    48	fi
    49	
    50	ok_count="$(awk '/^ok([[:space:]]|$)/ { count++ } END { print count + 0 }' "$tap")"
    51	[[ "$ok_count" = "$nombres_esperados" ]] || fallo "cantidad de líneas ok incorrecta"
    52	
    53	indices="$(sed -n 's/^ok \([0-9][0-9]*\) .*/\1/p' "$tap")"
    54	indices_esperados=""
    55	for ((i = 1; i <= nombres_esperados; i++)); do
    56	  indices_esperados+="$i"
    57	  if ((i < nombres_esperados)); then
    58	    indices_esperados+=$'\n'
    59	  fi
    60	done
    61	[[ "$indices" = "$indices_esperados" ]] || fallo "los índices ok no están en orden"
    62	
    63	actuales="$(sed -n 's/^ok [0-9][0-9]* //p' "$tap" | LC_ALL=C sort)"
    64	[[ "$actuales" = "$esperados" ]] || fallo "los nombres de test no coinciden"

exec
/bin/bash -lc "printf '%s\\n' '===== critica-plan ====='; nl -ba .superpowers/minimax/cobro-flow-r12/critica-plan.md; printf '%s\\n' '===== repository metadata ====='; git log --oneline --decorate -8; printf '%s\\n' '===== plan-referenced paths ====='; for p in .superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md .superpowers/minimax/cobro-flow-r12/bloqueo.md tests/estaticos/sin-negacion-muda.bats; do if [ -e \""'$p" ]; then echo "present $p"; else echo "missing $p"; fi; done; printf '"'%s\\n' '===== relevant helper files ====='; rg -n \"verificar.sh|carga-segura|red-team-fuzzer|universal-pattern-detector|gitleaks|sin-negacion|negacion muda|pull_request_target|HEFESTO_READ_TOKEN|secreto-abc123|ca.key\" . --glob '"'!n8n/workflows/*.json'"' --glob '"'!tests/n8n/fixtures/**'"' --glob '"'!node_modules/**'"'" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
===== critica-plan =====
     1	Hay 4 objeciones al plan `cobro-flow-r12`. El núcleo está bien: las 18 líneas existen donde dice el diagnóstico, el test de guarda falla antes del cambio y pasa después, y la comprobación de alcance compara cada línea quitada con su reemplazo. Lo que falla es la verificación final, una referencia a otro plan, un dato del mensaje de commit y una línea base que falta.
     2	
     3	**Lo comprobado contra el código real:**
     4	- **Líneas del diagnóstico:** `ci-n8n.bats:31,32,41,42,45,46,47,101,134,135`, `harness-creds-n8n.bats:11`, `harness-esperar.bats:19,34,54,56,57` y `harness-pki-permisos.bats:28,29` son todas `! …`. Suman 18.
     5	- **Workflows:** ningún workflow con `pull_request` contiene las cadenas vigiladas (`ci.yml:1-99`, `e2e-n8n.yml:7-21`). Por eso no espero que la conversión cause bloqueos.
     6	- **Comprobación de alcance:** `test -z "$(git status --porcelain)"` es viable, porque `.superpowers/` está en `.gitignore:23` y `verificar.sh` escribe ahí (`verificar.sh:109`).
     7	- **Comillas:** ningún comando del plan contiene comillas simples, así que pasan bien por `verificar.sh` (`bash -c`, `verificar.sh:175`).
     8	
     9	## Objeciones
    10	
    11	1. **A la verificación final le faltan los escáneres obligatorios y las precondiciones.** La sección de verificación final (`plan.md:83-89`) corre solo bats, lint y gitleaks. El paso 4 del flujo único (CLAUDE.md global) exige `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Ninguno de los dos aparece, y el plan anterior sí los tenía (`cobro-flow-r11/plan.md:112-119`). Tampoco están la precondición de herramientas, `actionlint` ni la guarda `git ls-files .superpowers`.
    12	   **Corrección:** antes del ítem 1, agregar la precondición:
    13	   `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`.
    14	   Después de `make lint`, agregar tres ítems:
    15	   - `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
    16	   - `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
    17	   - `actionlint`
    18	
    19	   En el ítem 3, agregar `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" &&` al comienzo.
    20	
    21	2. **El paso remoto depende de otro plan.** El ítem 4 (`plan.md:89`) dice "el mismo comando remoto de `cobro-flow-r11` con el slug `cobro-flow-r12`". El plan sellado debe valerse solo. Ese comando además usa `GH_TOKEN` y un `--watch`, y está en zona sensible (CI).
    22	   **Corrección:** copiar aquí, literal, el bloque de `cobro-flow-r11/plan.md:125` cambiando solo `cobro-flow-r11` por `cobro-flow-r12`.
    23	
    24	3. **Dos de las 18 negaciones no eran mudas.** Son `harness-pki-permisos.bats:29` y `harness-esperar.bats:57`: cada una es la última línea de su test, así que su código de salida sí decide el resultado. El propio plan lo reconoce en `plan.md:13-14` ("que no es la última del test"). Aun así, el diagnóstico (`plan.md:16-18`) y el mensaje de commit (`plan.md:78`) dicen "18 aserciones … eran mudas", y eso quedaría como dato falso en el historial.
    25	   **Corrección:** en el diagnóstico y en el cuerpo del commit, decir "16 aserciones del PR (…) eran mudas; las 2 que cierran su test se uniforman con la misma forma". La comprobación de alcance no cambia: sigue contando 18 líneas.
    26	
    27	4. **Falta una línea base antes de convertir.** La regla de `plan.md:40-42` dice que un `not ok` después de convertir "revela un defecto real". Pero si un test ya fallaba antes por el entorno (falta `python3-yaml` o `jq`, que `ci-n8n.bats:12` necesita), el constructor lo reportaría como defecto real sin serlo.
    28	   **Corrección:** antes del Rojo, agregar este paso con código esperado 0:
    29	   `S=…/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
    30	   Y en `plan.md:40` precisar: "si la línea base falla, escribir `bloqueo.md` como fallo de entorno y terminar sin convertir; si la línea base pasó y tras convertir un test cae, es defecto real".
    31	
    32	CRITICA: OBJECIONES
===== repository metadata =====
b1c00c3 (HEAD -> feature/cobro-flow-contrato, origin/feature/cobro-flow-contrato) test(pagos): la respuesta inválida de Flow conserva la clave del buzón en el contrato
4789fc1 fix(n8n): las credenciales de prueba entran a n8n por stdin y su usuario puede leerlas
7b18e6c fix(n8n): el despachador de pruebas puede leer su PKI aunque corra con otro uid
c54c19f test(n8n): si el harness agota la espera de un servicio, deja en el log la salida del último intento y el estado de los contenedores
b716dff merge: integra origin/develop (060a4dd) en feature/cobro-flow-contrato
983d8fd ci: bats sin docker excluye tests/n8n y tests/n8n-pendientes, el checkout de PR no guarda credenciales y la fixture del registro corre solo a mano o en push a main
887501b test(ci): el guardián del locale reconoce el paso de bats aunque empiece con una directiva de shellcheck
a6e9a88 ci: la fixture de hefesto-registro se compara fuera de pull_request, bajo el environment e2e-n8n y con el token de solo hefesto-registro
===== plan-referenced paths =====
missing .superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md
missing .superpowers/minimax/cobro-flow-r12/bloqueo.md
missing tests/estaticos/sin-negacion-muda.bats
===== relevant helper files =====
./tests/estaticos/dedicado.bats:70:           'reubicacion-age.<CLIENT_ID>.pub' 'sops-dedicado.sh' '--perfil dedicado' 'restaurar.sh' 'verificar.sh' 'misma key SMTP'; do
./scripts/reubicar/restaurar.sh:107:  5. borrar el directorio de trabajo; después: scripts/reubicar/verificar.sh antes de arrancar los servicios
./scripts/reubicar/restaurar.sh:222:echo "Restaurado $id desde $objeto. Siguiente: scripts/reubicar/verificar.sh (origen vs destino) antes de arrancar."
./scripts/n8n-verificar-secretos.sh:6:# Complementa a gitleaks (make secretos), que mira el historial con sus reglas genéricas.
./README.md:29:├── .gitleaks.toml            # extiende las reglas por defecto + clave secreta de age
./README.md:30:├── .githooks/pre-commit      # gitleaks sobre lo staged + sin .env en claro + secretos.sops.env cifrado (make hooks)
./README.md:255:make secretos    # gitleaks detect sobre el historial (8.18.x); falla si gitleaks no está
./README.md:330:   convierte en error y es lo que debe correr cualquier verificación previa a un despliegue. gitleaks 8.18.4:
./README.md:331:   `detect` para el historial, `protect --staged` en el hook. `make secretos` no se salta si falta gitleaks.
./tests/estaticos/harness-esperar.bats:43:  logs) for a; do c="$a"; done; echo "arranque fallido en $c con secreto-abc123" ;;
./tests/estaticos/harness-esperar.bats:48:  S_PRUEBA=secreto-abc123
./tests/estaticos/harness-esperar.bats:49:  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run esperar despachador 1 sh -c 'echo "curl: fallo con secreto-abc123" >&2; exit 35'
./tests/estaticos/harness-esperar.bats:57:  ! grep -q 'secreto-abc123' <<<"$output"
./tests/estaticos/break-glass.bats:28:  command -v gitleaks >/dev/null || skip "gitleaks no instalado"
./tests/estaticos/break-glass.bats:29:  run gitleaks detect --no-git --source "$DOC" --config "$RAIZ/.gitleaks.toml" --redact --no-banner
./tests/estaticos/ci-n8n.bats:41:    ! grep -qF 'pull_request_target' "$f"
./tests/estaticos/ci-n8n.bats:42:    ! grep -qF 'HEFESTO_READ_TOKEN' "$f"
./tests/estaticos/ci-n8n.bats:121:@test "ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir" {
./tests/estaticos/ci-n8n.bats:124:  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.VERSION' <<<"$j")" = 8.30.1 ]
./tests/estaticos/ci-n8n.bats:125:  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.SHA256' <<<"$j")" = 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb ]
./tests/estaticos/ci-n8n.bats:127:  r="$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .run' <<<"$j")"
./tests/estaticos/ci-n8n.bats:137:  a='gitleaks_${VERSION}_linux_x64.tar.gz'
./tests/estaticos/ci-n8n.bats:138:  [ "$(grep -oF 'a="gitleaks_${VERSION}_linux_x64.tar.gz"' <<<"$r" | wc -l)" = 1 ]
./tests/estaticos/harness-pki-permisos.bats:28:  ! grep -qF 'ca.key" "$R/pki-servidor' "$H"
./tests/estaticos/harness-pki-permisos.bats:29:  ! grep -qF 'ca.key" "$R/pki-ded-servidor' "$H"
./tests/estaticos/harness-pki-permisos.bats:40:      mkdir -p "$R/$o" && touch "$R/$o/ca.pem" "$R/$o/server.pem" "$R/$o/server.key" "$R/$o/ca.key"
./tests/estaticos/harness-pki-permisos.bats:46:    [ "$(stat -c %a "$R/$o/ca.key")" = 600 ]
./tests/estaticos/secretos.bats:2:# Cifrado de secretos (SOPS + age) y detección de fugas (gitleaks). Aquí solo puede vivir la copia CIFRADA.
./tests/estaticos/secretos.bats:15:  cp "$RAIZ/.gitleaks.toml" "$d/"
./tests/estaticos/secretos.bats:106:# ── gitleaks ─────────────────────────────────────────────────────────────────
./tests/estaticos/secretos.bats:108:@test ".gitleaks.toml extiende las reglas por defecto" {
./tests/estaticos/secretos.bats:109:  grep -q 'useDefault *= *true' "$RAIZ/.gitleaks.toml"
./tests/estaticos/secretos.bats:112:@test "gitleaks detecta una clave secreta de age" {
./tests/estaticos/secretos.bats:113:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:116:  run gitleaks detect --no-git --no-banner --redact -c "$RAIZ/.gitleaks.toml" -s "$BATS_TEST_TMPDIR/s"
./tests/estaticos/secretos.bats:120:@test "gitleaks no se queja de la clave pública ni de las variables \${VAR} del compose" {
./tests/estaticos/secretos.bats:121:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:124:  run gitleaks detect --no-git --no-banner --redact -c "$RAIZ/.gitleaks.toml" -s "$BATS_TEST_TMPDIR/s"
./tests/estaticos/secretos.bats:129:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:136:  [[ "$output" == *"gitleaks"* ]]
./tests/estaticos/secretos.bats:155:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:165:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:174:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/secretos.bats:184:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
./tests/estaticos/n8n.bats:174:@test "n8n: gitleaks no encuentra nada en n8n/" {
./tests/estaticos/n8n.bats:175:  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
./tests/estaticos/n8n.bats:176:  run gitleaks detect --no-git --source "$RAIZ/n8n" --config "$RAIZ/.gitleaks.toml" --redact --no-banner
./tests/estaticos/n8n.bats:310:  openssl ecparam -name prime256v1 -genkey -noout -out "$d/ca.key"
./tests/estaticos/n8n.bats:311:  openssl req -x509 -new -key "$d/ca.key" -sha256 -days 2 -subj /CN=test-ca -out "$d/ca.pem" \
./tests/estaticos/n8n.bats:317:    openssl x509 -req -in "$d/$1.csr" -CA "$d/ca.pem" -CAkey "$d/ca.key" -CAcreateserial -days 2 -sha256 -extfile "$d/$1.ext" -out "$d/$1.pem" 2>/dev/null
./docs/runbook-servidor-dedicado.md:77:`scripts/reubicar/verificar.sh manifiesto --id <CLIENT_ID> > origen.manifest` en el compartido y lo mismo en el dedicado
./docs/runbook-servidor-dedicado.md:78:(antes de arrancar WordPress y Odoo), luego `verificar.sh comparar origen.manifest destino.manifest`: conteo por tabla,
./docs/runbook-servidor-dedicado.md:233:`scripts/reubicar/verificar.sh` lee como `odoo_app`; para el ORIGEN de una reubicación todavía sin migrar,
./docs/runbook-servidor-dedicado.md:256:`verificar.sh` corre como root sobre el disco del tenant: resuelve con `realpath` la carpeta del tenant y cada carpeta que
./tests/estaticos/e2e-n8n-workflow.bats:111:assert "github.token" not in txt and "pull_request_target" not in txt
./scripts/reubicar/verificar.sh:7:#   verificar.sh manifiesto --id <CLIENT_ID>           → manifiesto por stdout (guardarlo en un archivo 0600)
./scripts/reubicar/verificar.sh:8:#   verificar.sh comparar <origen.manifest> <destino.manifest>
./Makefile:36:lint: secretos ## shellcheck, yamllint, gitleaks y clave age (ESTRICTO=1: el marcador de .sops.yaml es error)
./Makefile:46:secretos: ## gitleaks sobre el historial (8.18: detect); falla si no está instalado
./Makefile:47:	@command -v gitleaks >/dev/null 2>&1 || { echo "error: falta gitleaks (make secretos no puede saltarse)" >&2; exit 1; }
./Makefile:48:	gitleaks detect --source . --config .gitleaks.toml --redact --no-banner
./Makefile:50:hooks: ## Activa .githooks/ (pre-commit con gitleaks) en este clon
./tests/reubicar/verificar.bats:2:# scripts/reubicar/verificar.sh (prompt 16, T7): antes de cortar, origen y destino tienen que coincidir. Cada lado genera
./tests/reubicar/verificar.bats:29:    "$RAIZ/scripts/reubicar/verificar.sh" manifiesto --id "$ID" >"$BATS_TEST_TMPDIR/$1.manifest"
./tests/reubicar/verificar.bats:31:comparar() { manifiesto origen && manifiesto destino && run "$RAIZ/scripts/reubicar/verificar.sh" comparar "$BATS_TEST_TMPDIR/origen.manifest" "$BATS_TEST_TMPDIR/destino.manifest"; }
./tests/reubicar/verificar.bats:50:  run "$RAIZ/scripts/reubicar/verificar.sh" manifiesto --id "../x"
./tests/reubicar/verificar.bats:97:    "$RAIZ/scripts/reubicar/verificar.sh" manifiesto --id "$ID"
./tests/reubicar/verificar.bats:143:    "$RAIZ/scripts/reubicar/verificar.sh" manifiesto --id "$ID"
./tests/reubicar/verificar.bats:148:# ── Revisión 2026-10-05 (hallazgo 7): verificar.sh corre como root sobre el disco del tenant, que controla el cliente ──
./tests/reubicar/verificar.bats:186:  local f="$RAIZ/scripts/reubicar/verificar.sh"
./tests/reubicar/stubs/docker:8:        hay $STUB_FIX, responde las consultas fijas de scripts/reubicar/verificar.sh desde los TSV del fixture:
./tests/reubicar/stubs/docker:67:    # verificar.sh pasa la consulta como ÚLTIMO argumento (mariadb vía sh -c '… -e "$1"' _ <sql>; psql -c <sql>)
./n8n/README.md:712:  `zz-hmac`, workflow de errores asignado, subworkflows con secretos sin historial, gitleaks. Del catálogo: disparadores de
./tests/n8n/70_exportacion.bats:25:@test "lo exportado pasa la verificación de secretos y gitleaks; el segmento real de Flow no sale" {
./tests/n8n/70_exportacion.bats:31:  if command -v gitleaks >/dev/null 2>&1; then
./tests/n8n/70_exportacion.bats:32:    run gitleaks detect --no-git --source "$dir" --config "$RAIZ/.gitleaks.toml" --redact --no-banner
./tests/n8n/harness.sh:79:  openssl ecparam -name prime256v1 -genkey -noout -out "$d/ca.key"
./tests/n8n/harness.sh:80:  openssl req -x509 -new -key "$d/ca.key" -sha256 -days 2 -subj /CN=hefesto-test-ca -out "$d/ca.pem" \
./tests/n8n/harness.sh:87:    openssl x509 -req -in "$d/$1.csr" -CA "$d/ca.pem" -CAkey "$d/ca.key" -CAcreateserial -days 2 -sha256 \

exec
/bin/bash -lc "printf '%s\\n' '===== PR #16 relevant history ====='; git log --oneline --decorate --all -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats | head -30; printf '%s\\n' '===== current vs base cited by plan ====='; git diff --stat 060a4dd..b1c00c3 -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats; git diff -U0 060a4dd..b1c00c3 -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats; printf '%s\\n' '===== ignore rules ====='; nl -ba .gitignore | sed -n '1,80p'; printf '%s\\n' '===== available project command references ====='; rg -n \"red-team-fuzzer|universal-pattern-detector|carga-segura|actionlint|verificar.sh.*cobro-flow\" .github .superpowers README.md CLAUDE.md 2>/dev/null || true" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 61ms:
===== PR #16 relevant history =====
4789fc1 fix(n8n): las credenciales de prueba entran a n8n por stdin y su usuario puede leerlas
7b18e6c fix(n8n): el despachador de pruebas puede leer su PKI aunque corra con otro uid
c54c19f test(n8n): si el harness agota la espera de un servicio, deja en el log la salida del último intento y el estado de los contenedores
983d8fd ci: bats sin docker excluye tests/n8n y tests/n8n-pendientes, el checkout de PR no guarda credenciales y la fixture del registro corre solo a mano o en push a main
a6e9a88 ci: la fixture de hefesto-registro se compara fuera de pull_request, bajo el environment e2e-n8n y con el token de solo hefesto-registro
fa22523 ci: gitleaks se verifica con el checksum oficial del release antes de instalarlo
1c67bf2 ci: el job de contenedores exige el plan TAP, los nombres exactos de la suite y el código de salida de bats
e4469e4 test(ci): la fixture de hefesto-registro se clona con el token de lectura de la org
4634508 ci: contrato de Flow con contenedores, fixture anclada a hefesto-registro y acciones fijadas por SHA; los pendientes, solo a mano
===== current vs base cited by plan =====
 tests/estaticos/ci-n8n.bats               | 143 ++++++++++++++++++++++++++++++
 tests/estaticos/harness-creds-n8n.bats    |  39 ++++++++
 tests/estaticos/harness-esperar.bats      |  58 ++++++++++++
 tests/estaticos/harness-pki-permisos.bats |  48 ++++++++++
 4 files changed, 288 insertions(+)
diff --git a/tests/estaticos/ci-n8n.bats b/tests/estaticos/ci-n8n.bats
new file mode 100644
index 0000000..6ad9750
--- /dev/null
+++ b/tests/estaticos/ci-n8n.bats
@@ -0,0 +1,143 @@
+#!/usr/bin/env bats
+# El contrato de Flow y la regresión de 01-flow-procesar corren en un job obligatorio con Docker en GitHub Actions
+# (nunca en el Xeon). Los hallazgos sin arreglo corren solo en un workflow manual, fuera de los checks del PR.
+
+setup() {
+  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
+  CI="$RAIZ/.github/workflows/ci.yml"
+  PEND="$RAIZ/.github/workflows/n8n-pendientes.yml"
+  FIX="$RAIZ/.github/workflows/fixture-registro.yml"
+}
+
+yq_py() { python3 -c 'import json,sys,yaml; d=yaml.safe_load(open(sys.argv[1])); d["on"]=d.pop(True, d.get("on")); print(json.dumps(d))' "$1"; }
+
+@test "ci n8n: job obligatorio con nombre estable, ubuntu-latest, con tope de tiempo y sin continue-on-error" {
+  j="$(yq_py "$CI")"
+  [ "$(jq -r '.jobs["n8n-contrato-flow"].name' <<<"$j")" = "n8n contrato Flow (contenedores)" ]
+  [ "$(jq -r '.jobs["n8n-contrato-flow"]["runs-on"]' <<<"$j")" = ubuntu-latest ]
+  [ "$(jq -r '.jobs["n8n-contrato-flow"]["timeout-minutes"]' <<<"$j")" -le 60 ]
+  [ "$(jq -r '.jobs["n8n-contrato-flow"]["continue-on-error"] // "no"' <<<"$j")" = no ]
+}
+
+@test "ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh con el filtro del contrato y la regresión" {
+  j="$(yq_py "$CI")"
+  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]' <<<"$j")" = false ]
+  jq -e '[.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("sha256sum --quiet -c SHA256SUMS"))] | length == 1' <<<"$j" >/dev/null
+  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_FILTRO' <<<"$j")" = '^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)' ]
+  r="$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .run' <<<"$j")"
+  grep -qF 'tests/n8n/correr.sh >"$RUNNER_TEMP/n8n.tap" || rc=$?' <<<"$r"
+  grep -qF 'test "$rc" = 0' <<<"$r"
+  grep -qF 'tests/n8n/verificar_tap.sh "$RUNNER_TEMP/n8n.tap"' <<<"$r"
+  ! grep -qF '= 18' <<<"$r"
+  ! grep -qF '| tee' <<<"$r"
+  [ "$(jq -r '.jobs["n8n-contrato-flow"] | tostring | contains("secrets.")' <<<"$j")" = false ]
+}
+
+@test "ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos" {
+  local f files=()
+  shopt -s nullglob
+  files=("$RAIZ"/.github/workflows/*.yml "$RAIZ"/.github/workflows/*.yaml)
+  for f in "${files[@]}"; do
+    ! grep -qF 'pull_request_target' "$f"
+    ! grep -qF 'HEFESTO_READ_TOKEN' "$f"
+    j="$(yq_py "$f")"
+    if jq -e '.on | type == "object" and has("pull_request")' <<<"$j" >/dev/null; then
+      ! grep -qF 'secrets.' "$f"
+      ! grep -qF 'repository:' "$f"
+      ! grep -qF 'token:' "$f"
+      jq -e 'all(.jobs[].steps[]? | select((.uses // "") | startswith("actions/checkout@")); .with["persist-credentials"] == false)' <<<"$j" >/dev/null
+    fi
+  done
+  j="$(yq_py "$CI")"
+  [ "$(jq -r '.jobs | has("fixture-registro-origen")' <<<"$j")" = false ]
+}
+
+@test "ci n8n: la fixture se compara con el origen solo a mano o en push a main, bajo el environment e2e-n8n" {
+  local o
+  j="$(yq_py "$FIX")"
+  o="$(cut -d@ -f2 "$RAIZ/tests/n8n/fixtures/hefesto-registro/ORIGEN")"
+  [ "$o" = 8b69ea366c4180949f081d03fa8b0baf9db38d31 ]
+  [ "$(jq -r '.on | keys | join(",")' <<<"$j")" = push,workflow_dispatch ]
+  [ "$(jq -c '.on.push' <<<"$j")" = '{"branches":["main"]}' ]
+  [ "$(jq '.jobs | length' <<<"$j")" = 1 ]
+  [ "$(jq -r '.jobs[].name' <<<"$j")" = "Fixture hefesto-registro igual al origen" ]
+  [ "$(jq -r '.jobs[]."runs-on"' <<<"$j")" = ubuntu-latest ]
+  [ "$(jq -r '.jobs[]."timeout-minutes"' <<<"$j")" -le 15 ]
+  [ "$(jq -r '.jobs[].environment' <<<"$j")" = e2e-n8n ]
+  [ "$(jq -c '.permissions' <<<"$j")" = '{"contents":"read"}' ]
+  [ "$(jq -c '.jobs[] | .permissions' <<<"$j")" = '{"contents":"read"}' ]
+  [ "$(jq -r '.jobs[]."continue-on-error" // "no"' <<<"$j")" = no ]
+  [ "$(jq -c '[.jobs[].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]] | unique' <<<"$j")" = '[false]' ]
+  [ "$(grep -o 'secrets\.[A-Za-z0-9_]*' "$FIX" | LC_ALL=C sort | uniq -c | awk '{print $1, $2}')" = '1 secrets.REGISTRO_READ_TOKEN' ]
+  [ "$(jq -r '[.jobs[] | ((.env // {}) | tostring), (.steps[] | ((.env // {}) | tostring))] | any(contains("secrets."))' <<<"$j")" = false ]
+  r="$(jq -c '.jobs[].steps[] | select(.with.repository != null) | .with' <<<"$j")"
+  [ "$(jq -r .repository <<<"$r")" = Hefesto-spa/hefesto-registro ]
+  [ "$(jq -r .ref <<<"$r")" = "$o" ]
+  [ "$(jq -r .token <<<"$r")" = '${{ secrets.REGISTRO_READ_TOKEN }}' ]
+  [ "$(jq -r '.["ssh-key"] // "ninguna"' <<<"$r")" = ninguna ]
+  [ "$(jq -r .path <<<"$r")" = .origen/hefesto-registro ]
+  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .env.HEFESTO_REGISTRO' <<<"$j")" = '${{ github.workspace }}/.origen/hefesto-registro' ]
+  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .run' <<<"$j")" = 'tests/n8n/fixture_registro.sh' ]
+}
+
+@test "ci n8n: toda acción de los workflows está fijada por SHA de 40 hex" {
+  local f
+  for f in "$CI" "$PEND" "$FIX"; do
+    [ "$(grep -cE '^[[:space:]]*(- )?uses:' "$f")" -ge 1 ]
+    [ "$(grep -E '^[[:space:]]*(- )?uses:' "$f" | grep -cvE 'uses: [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@[0-9a-f]{40} # v[0-9.]+$')" = 0 ] || { grep -nE 'uses:' "$f"; return 1; }
+  done
+  [ "$(grep -cF 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$CI")" = 2 ]
+  [ "$(grep -cF 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$FIX")" = 2 ]
+  [ "$(grep -cF 'actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0' "$CI")" = 1 ]
+}
+
+@test "ci n8n: el job sin servicios externos sigue excluyendo los bats con Docker (tests/n8n y tests/n8n-pendientes)" {
+  j="$(yq_py "$CI")"
+  s="$(jq -c '[.jobs.pruebas.steps[] | select((.run // "") | startswith("bats "))]' <<<"$j")"
+  [ "$(jq length <<<"$s")" = 1 ]
+  [ "$(jq -r '.[0].run | rtrimstr("\n")' <<<"$s")" = 'bats --recursive tests/!(n8n|n8n-pendientes)' ]
+  [ "$(jq -r '.[0].shell' <<<"$s")" = 'bash -O extglob -eo pipefail {0}' ]
+  [[ "$(jq -r '.[0].name' <<<"$s")" == *e2e-n8n.yml* ]]
+  ! grep -qF 'ls -d tests' "$CI"
+  run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n|n8n-pendientes)' _ "$RAIZ"
+  [ "$status" -eq 0 ]
+  [[ "$output" == *tests/estaticos* ]]
+  [[ "$output" != *tests/n8n* ]]
+  grep -qF 'bats --recursive $(filter-out tests/n8n tests/n8n-pendientes,$(wildcard tests/*))' "$RAIZ/Makefile"
+}
+
+@test "ci n8n: los pendientes corren solo a mano (workflow_dispatch) en un job con nombre propio" {
+  j="$(yq_py "$PEND")"
+  [ "$(jq -r '.on | if type == "object" then keys | join(",") else . end' <<<"$j")" = workflow_dispatch ]
+  [ "$(jq -r '.jobs[].name' <<<"$j")" = "n8n hallazgos pendientes Flow (no obligatorio)" ]
+  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_RUTA' <<<"$j")" = tests/n8n-pendientes ]
+  [ "$(grep -c 'secrets\.' "$PEND")" = 0 ]
+}
+
+@test "ci n8n: correr.sh acepta BATS_RUTA relativa a la raíz y por omisión corre tests/n8n" {
+  grep -qF '"$RAIZ/${BATS_RUTA:-tests/n8n}"' "$RAIZ/tests/n8n/correr.sh"
+}
+
+@test "ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir" {
+  local r sha tar a rutas
+  j="$(yq_py "$CI")"
+  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.VERSION' <<<"$j")" = 8.30.1 ]
+  [ "$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .env.SHA256' <<<"$j")" = 551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb ]
+
+  r="$(jq -r '.jobs.pruebas.steps[] | select(.name == "Instalar gitleaks") | .run' <<<"$j")"
+  grep -qF 'curl -fsSL -o' <<<"$r"
+  grep -qF 'sha256sum -c -' <<<"$r"
+  grep -qF 'tar -xzf' <<<"$r"
+  sha="$(grep -nF 'sha256sum -c -' <<<"$r" | cut -d: -f1)"
+  tar="$(grep -nF 'tar -xzf' <<<"$r" | cut -d: -f1)"
+  [ "$sha" -lt "$tar" ]
+  ! grep -qF '| sudo tar' <<<"$r"
+  ! grep -qF '| tar' <<<"$r"
+
+  a='gitleaks_${VERSION}_linux_x64.tar.gz'
+  [ "$(grep -oF 'a="gitleaks_${VERSION}_linux_x64.tar.gz"' <<<"$r" | wc -l)" = 1 ]
+  grep -qF '/v${VERSION}/$a"' <<<"$r"
+  [ "$(grep -oF '"$RUNNER_TEMP/$a"' <<<"$r" | wc -l)" = 3 ]
+  rutas="$(grep -oE '\$RUNNER_TEMP/[^[:space:]\"]+' <<<"$r" | LC_ALL=C sort -u)"
+  [ "$rutas" = '$RUNNER_TEMP/$a' ]
+}
diff --git a/tests/estaticos/harness-creds-n8n.bats b/tests/estaticos/harness-creds-n8n.bats
new file mode 100644
index 0000000..5419c9e
--- /dev/null
+++ b/tests/estaticos/harness-creds-n8n.bats
@@ -0,0 +1,39 @@
+#!/usr/bin/env bats
+# harness.sh: las credenciales de prueba entran a n8n por stdin (docker exec -i), como hace scripts/n8n-importar.sh.
+# Con docker cp, el archivo conserva el uid del runner y el modo 600 (umask 077), y n8n, que corre con su propio
+# usuario, no puede leerlo: el job de contenedores caía en import:credentials (PR #16, corrida 47314947751).
+
+setup() {
+  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
+}
+
+@test "harness: las credenciales de prueba entran a n8n por stdin, no con docker cp" {
+  ! grep -qF 'docker cp "$R/creds.json"' "$H"
+  e="$(grep -nxF "  docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json' <\"\$R/creds.json\" # por stdin, como n8n-importar.sh: el archivo nace del usuario de n8n (docker cp conserva el uid del runner)" "$H" | cut -d: -f1)"
+  g="$(grep -nF ']'"'"' >"$R/creds.json"' "$H" | cut -d: -f1)"
+  i="$(grep -nF 'n8n import:credentials --input=/tmp/creds.json' "$H" | cut -d: -f1)"
+  [ "$(printf '%s\n' "$e" | grep -c .)" = 1 ]
+  [ "$(printf '%s\n' "$g" | grep -c .)" = 1 ]
+  [ "$(printf '%s\n' "$i" | grep -c .)" = 1 ]
+  [ "$g" -lt "$e" ]
+  [ "$e" -lt "$i" ]
+}
+
+@test "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n" {
+  B="$BATS_TEST_TMPDIR"
+  mkdir -p "$B/bin" "$B/dest" "$B/r"
+  cat >"$B/bin/docker" <<'EOF'
+#!/bin/sh
+printf '%s\n' "$*" >>"$DEST/llamadas"
+[ "$1 $2 $3 $4 $5" = "exec -i hf-x-n8n sh -c" ] || exit 9
+exec sh -c "$(printf '%s' "$6" | sed "s#/tmp/#$DEST/#g")"
+EOF
+  chmod +x "$B/bin/docker"
+  printf '{"secreto":"valor-de-prueba"}\n' >"$B/r/creds.json"
+  linea="$(grep -F "docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json'" "$H" || true)"
+  [ -n "$linea" ]
+  ( export DEST="$B/dest" PATH="$B/bin:$PATH"; R="$B/r"; N8N=hf-x-n8n; eval "$linea" )
+  cmp "$B/r/creds.json" "$B/dest/creds.json"
+  [ "$(stat -c %a "$B/dest/creds.json")" = 600 ]
+  [ "$(wc -l <"$B/dest/llamadas")" = 1 ]
+}
diff --git a/tests/estaticos/harness-esperar.bats b/tests/estaticos/harness-esperar.bats
new file mode 100644
index 0000000..263b2a9
--- /dev/null
+++ b/tests/estaticos/harness-esperar.bats
@@ -0,0 +1,58 @@
+#!/usr/bin/env bats
+# harness.sh: si `esperar` agota el tiempo, deja en el log la salida del último intento y el estado de los contenedores
+# de la corrida, con los secretos de la corrida tapados. Sin eso, el CI solo dice «tiempo agotado» y no hay forma de
+# saber por qué no levantó el servicio (PR #16, corrida 47304886389).
+
+setup() {
+  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
+  eval "$(sed -n -e '/^log() {/p' -e '/^esperar() {/,/^}/p' "$RAIZ/tests/n8n/harness.sh")"
+  unset P
+  for v in $(compgen -v S_); do unset "$v"; done
+}
+
+@test "harness: esperar agotado muestra stdout y stderr del último intento, no de los anteriores" {
+  run esperar prueba 2 sh -c 'n=$(cat "$1" 2>/dev/null || echo 0); n=$((n+1)); echo "$n" >"$1"; echo "salida-$n"; echo "error-$n" >&2; exit 7' _ "$BATS_TEST_TMPDIR/contador"
+  [ "$status" -eq 1 ]
+  [[ "$output" == *"tiempo agotado esperando prueba"* ]]
+  grep -qx '\[harness\]   | salida-2' <<<"$output"
+  grep -qx '\[harness\]   | error-2' <<<"$output"
+  ! grep -q 'salida-1\|error-1' <<<"$output"
+}
+
+@test "harness: esperar con éxito no imprime nada" {
+  run esperar prueba 2 sh -c 'echo ruido; echo mas-ruido >&2; exit 0'
+  [ "$status" -eq 0 ]
+  [ -z "$output" ]
+}
+
+@test "harness: esperar recorta la salida del último intento a sus 20 líneas finales" {
+  run esperar prueba 1 sh -c 'seq 1 50 >&2; exit 1'
+  [ "$status" -eq 1 ]
+  [ "$(grep -c '^\[harness\]   | ' <<<"$output")" = 20 ]
+  grep -qx '\[harness\]   | 50' <<<"$output"
+  grep -qx '\[harness\]   | 31' <<<"$output"
+  ! grep -qx '\[harness\]   | 30' <<<"$output"
+}
+
+@test "harness: esperar agotado muestra solo los contenedores del prefijo y los logs del despachador, con los secretos tapados" {
+  mkdir -p "$BATS_TEST_TMPDIR/bin"
+  cat >"$BATS_TEST_TMPDIR/bin/docker" <<'EOF'
+#!/bin/sh
+case "$1" in
+  ps) printf '%s\n' 'hf-x-host Exited (1) 2 seconds ago' 'hf-x-pg Up 1 minute' 'otro-hf-x-host Up 1 hour' 'hfAx-host Up 1 hour' ;;
+  logs) for a; do c="$a"; done; echo "arranque fallido en $c con secreto-abc123" ;;
+esac
+EOF
+  chmod +x "$BATS_TEST_TMPDIR/bin/docker"
+  P=hf-x
+  S_PRUEBA=secreto-abc123
+  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run esperar despachador 1 sh -c 'echo "curl: fallo con secreto-abc123" >&2; exit 35'
+  [ "$status" -eq 1 ]
+  grep -qx '\[harness\]   | curl: fallo con \[secreto\]' <<<"$output"
+  grep -qx '\[harness\]   ps | hf-x-host Exited (1) 2 seconds ago' <<<"$output"
+  grep -qx '\[harness\]   ps | hf-x-pg Up 1 minute' <<<"$output"
+  ! grep -q 'otro-hf-x-host\|hfAx-host' <<<"$output"
+  grep -qx '\[harness\]   hf-x-host | arranque fallido en hf-x-host con \[secreto\]' <<<"$output"
+  ! grep -q 'hf-x-pg |' <<<"$output"
+  ! grep -q 'secreto-abc123' <<<"$output"
+}
diff --git a/tests/estaticos/harness-pki-permisos.bats b/tests/estaticos/harness-pki-permisos.bats
new file mode 100644
index 0000000..9e3a51b
--- /dev/null
+++ b/tests/estaticos/harness-pki-permisos.bats
@@ -0,0 +1,48 @@
+#!/usr/bin/env bats
+# harness.sh: el despachador corre como hefesto-ops (otro uid) y lee su PKI en /etc/hefesto-dispatcher. La PKI nace con
+# umask 077: si el directorio y los .pem no se abren antes del docker cp, en los runners de GitHub el despachador muere
+# con PermissionError en load_cert_chain (PR #16, corrida 47310447269).
+
+setup() {
+  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
+}
+
+# abrir <dir>: la línea exacta que deja legible la copia de la PKI de un despachador (solo los tres archivos, sin comodín).
+abrir() {
+  printf '  chmod 755 "$R/%s" && chmod 644 "$R/%s/ca.pem" "$R/%s/server.pem" "$R/%s/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI' "$1" "$1" "$1" "$1"
+}
+
+@test "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp" {
+  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
+    d="${par%%:*}" o="${par#*:}"
+    m="$(grep -nxF "  mkdir \"\$R/$d\" && cp \"\$R/$o/ca.pem\" \"\$R/$o/server.pem\" \"\$R/$o/server.key\" \"\$R/$d/\"" "$H" | cut -d: -f1)"
+    a="$(grep -nxF "$(abrir "$d")" "$H" | cut -d: -f1)"
+    c="$(grep -nF "docker cp \"\$R/$d/.\"" "$H" | cut -d: -f1)"
+    [ "$(printf '%s\n' "$m" | grep -c .)" = 1 ]
+    [ "$(printf '%s\n' "$a" | grep -c .)" = 1 ]
+    [ "$(printf '%s\n' "$c" | grep -c .)" = 1 ]
+    [ "$m" -lt "$a" ]
+    [ "$a" -lt "$c" ]
+    [ "$(grep -cF "\"\$R/$d" "$H")" = 3 ]
+  done
+  ! grep -qF 'ca.key" "$R/pki-servidor' "$H"
+  ! grep -qF 'ca.key" "$R/pki-ded-servidor' "$H"
+}
+
+@test "harness: con umask 077, las líneas reales de copia y apertura dejan cada directorio en 755, sus tres archivos en 644 y la llave de la CA fuera" {
+  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
+    d="${par%%:*}" o="${par#*:}"
+    R="$BATS_TEST_TMPDIR/r-$d"
+    copia="$(grep -F "  mkdir \"\$R/$d\" && cp " "$H")"
+    apertura="$(grep -F "  chmod 755 \"\$R/$d\"" "$H" || true)"
+    [ -n "$copia" ]
+    ( umask 077
+      mkdir -p "$R/$o" && touch "$R/$o/ca.pem" "$R/$o/server.pem" "$R/$o/server.key" "$R/$o/ca.key"
+      eval "$copia"
+      eval "$apertura" )
+    [ "$(stat -c %a "$R/$d")" = 755 ]
+    [ "$(cd "$R/$d" && ls | LC_ALL=C sort | tr '\n' ' ')" = "ca.pem server.key server.pem " ]
+    for f in ca.pem server.pem server.key; do [ "$(stat -c %a "$R/$d/$f")" = 644 ]; done
+    [ "$(stat -c %a "$R/$o/ca.key")" = 600 ]
+  done
+}
===== ignore rules =====
     1	# Composes renderizados en pruebas locales: se regeneran, nunca se versionan.
     2	/salida/
     3	
     4	# Secretos: en este repo solo puede vivir la copia CIFRADA (tenants/<id>/secretos.sops.env).
     5	.env
     6	.env.*
     7	*.env
     8	!*.sops.env
     9	*.key
    10	*.pem
    11	age.txt
    12	keys.txt
    13	*.agekey
    14	
    15	# Editores y sistema
    16	.idea/
    17	.vscode/
    18	*.swp
    19	.DS_Store
    20	__pycache__/
    21	
    22	# Planes y estado del arquitecto: quedan locales, nunca en el repo.
    23	.superpowers/
===== available project command references =====
.github/workflows/ci.yml:53:        # extglob: tests/!(n8n|n8n-pendientes) es todo tests/ menos los dos directorios con docker, sin `ls | grep` (SC2010/SC2046 en actionlint).
.superpowers/minimax/cobro-flow-r7/plan.md:65:  `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`, `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint`, y editar
.superpowers/minimax/cobro-flow-r7/plan.md:97:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: el job sin servicios externos sigue excluyendo los bats con Docker (tests/n8n y tests/n8n-pendientes)|ci n8n: la fixture se compara con el origen solo a mano o en push a main, bajo el environment e2e-n8n|ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos|"'`
.superpowers/minimax/cobro-flow-r7/plan.md:107:          # extglob: tests/!(n8n|n8n-pendientes) es todo tests/ menos los dos directorios con docker, sin `ls | grep` (SC2010/SC2046 en actionlint).
.superpowers/minimax/cobro-flow-r7/plan.md:118:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && printf "%s\n" "$o" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint'`
.superpowers/minimax/cobro-flow-r7/plan.md:119:2. Tras el commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 'test "$(git rev-list --count 887501b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: bats sin docker excluye tests/n8n y tests/n8n-pendientes, el checkout de PR no guarda credenciales y la fixture del registro corre solo a mano o en push a main" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/fixture-registro.yml Makefile tests/estaticos/ci-n8n.bats " && test "$(git diff --numstat HEAD~1 HEAD -- .github/workflows/fixture-registro.yml | cut -f1,2)" = "$(printf "1\t1")" && test "$(git diff --numstat HEAD~1 HEAD -- Makefile | cut -f1,2)" = "$(printf "2\t2")" && test "$(git diff --numstat HEAD~1 HEAD -- .github/workflows/ci.yml | cut -f1,2)" = "$(printf "6\t4")" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+          persist-credentials: false" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+        run: bats --recursive tests/!(n8n|n8n-pendientes)" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+        shell: bash -O extglob -eo pipefail {0}" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r7/plan.md:134:Rojo (con el merge en curso, antes de tocar el test): `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 --rojo 'test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" || exit 0; o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)|"'`
.superpowers/minimax/cobro-flow-r7/plan.md:143:Verde, con el merge en curso: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 'test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" && o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && actionlint'`
.superpowers/minimax/cobro-flow-r7/plan.md:148:Alcance, tras el commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 'test "$(git log -1 --format=%s)" = "merge: integra origin/develop (060a4dd) en feature/cobro-flow-contrato" && git log -1 --format=%b | grep -qF "el test de develop suma n8n-pendientes al patrón sin quitar exigencias" && test "$(git rev-parse HEAD^2)" = "$(git rev-parse 060a4dd)" && test "$(git rev-list --count 887501b..HEAD^1)" = 1 && test "$(git diff --name-only HEAD^1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/e2e-n8n.yml tests/estaticos/e2e-n8n-workflow.bats " && git diff --quiet HEAD^2 HEAD -- .github/workflows/e2e-n8n.yml && test "$(git diff --numstat HEAD^2 HEAD -- tests/estaticos/e2e-n8n-workflow.bats | cut -f1,2)" = "$(printf "2\t2")" && test "$(git diff -U0 HEAD^2 HEAD -- tests/estaticos/e2e-n8n-workflow.bats | grep -c "^+.*tests/!(n8n|n8n-pendientes)")" = 2 && git diff --quiet 887501b HEAD -- . ":!.github/workflows/ci.yml" ":!.github/workflows/fixture-registro.yml" ":!Makefile" ":!tests/estaticos/ci-n8n.bats" ":!.github/workflows/e2e-n8n.yml" ":!tests/estaticos/e2e-n8n-workflow.bats" && ! git cat-file -e HEAD:tests/n8n/95_contrato_flow_hallazgos.bats 2>/dev/null && ! git grep -nE "^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)" HEAD -- .github tests && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r7/plan.md:154:Las registra el **ARQUITECTO** desde un shell de fondo SIN tope de tiempo (las de `carga-segura` esperan cupo; no se
.superpowers/minimax/cobro-flow-r7/plan.md:156:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r7/plan.md:157:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r7/plan.md:158:2. `o="$(~/bin/carga-segura r7-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r7/plan.md:159:3. `~/bin/carga-segura r7-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r7/plan.md:160:4. `~/bin/carga-segura r7-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r7/plan.md:161:5. `~/bin/carga-segura r7-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r7/plan.md:162:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r7/plan.md:173:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && gh pr checks "$n" -R $R --watch --interval 300 && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r4/plan.md:12:- Su verificación final 1 quedó con un bloque abierto (carga-segura sin cupo y el shell del orquestador la cortó;
.superpowers/minimax/cobro-flow-r4/plan.md:56:`bash $S/verificar.sh cobro-flow-r4 1 'git merge-base --is-ancestor 4634508 HEAD && test "$(git rev-parse HEAD)" = "$(git rev-parse 4634508)" && test -z "$(git status --porcelain)"'` → código 0.
.superpowers/minimax/cobro-flow-r4/plan.md:83:   `bash $S/verificar.sh cobro-flow-r4 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; n="$(printf "%s\n" "$o" | grep -c "^not ok")"; k="$(printf "%s\n" "$o" | grep -c "^ok ")"; f="$(printf "%s\n" "$o" | grep "^not ok" | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | tr "\n" "|")"; if [ "$n" = 2 ] && [ "$k" = 6 ] && [ "$f" = "ci n8n: el único secreto de ci.yml es el token de lectura de la org, solo en el job de la fixture|ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN, con el token de lectura y sin persistirlo|" ]; then exit 1; else exit 0; fi'`
.superpowers/minimax/cobro-flow-r4/plan.md:87:   `bash $S/verificar.sh cobro-flow-r4 1 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/ci-n8n.bats && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "8\t5")" && test "$(grep -c "^@test" tests/estaticos/ci-n8n.bats)" = 8 && test "$(git diff -U0 HEAD~1 HEAD | grep -E "^-[^-]" | grep -cE "clave de solo lectura|HEFESTO_REGISTRO_LECTURA|token:.*= 0")" = 5'` → código 0.
.superpowers/minimax/cobro-flow-r4/plan.md:107:1. `bash $S/verificar.sh cobro-flow-r4 2 'env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats'`
.superpowers/minimax/cobro-flow-r4/plan.md:109:2. `bash $S/verificar.sh cobro-flow-r4 2 'test "$(git diff --name-only HEAD~1 HEAD)" = ".github/workflows/ci.yml" && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "3\t3")"'`
.superpowers/minimax/cobro-flow-r4/plan.md:111:3. `bash $S/verificar.sh cobro-flow-r4 2 'actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml'` → código 0.
.superpowers/minimax/cobro-flow-r4/plan.md:118:Locales, cada una con `bash $S/verificar.sh cobro-flow-r4 final '<cmd>'`. Las que usan `carga-segura` (1, 2 y 3) no
.superpowers/minimax/cobro-flow-r4/plan.md:121:1. `~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats` → código 0, ningún `not ok`.
.superpowers/minimax/cobro-flow-r4/plan.md:122:2. `test -x /usr/local/bin/red-team-fuzzer && ~/bin/carga-segura r4-rtf -- red-team-fuzzer .` → código 0.
.superpowers/minimax/cobro-flow-r4/plan.md:123:3. `test -x /usr/local/bin/universal-pattern-detector && ~/bin/carga-segura r4-upd -- universal-pattern-detector --with-semgrep .` → código 0.
.superpowers/minimax/cobro-flow-r4/plan.md:132:bash $S/verificar.sh cobro-flow-r4 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)" "Fixture hefesto-registro igual al origen"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
.superpowers/minimax/cobro-flow-r4/plan.md:139:3. `$S` y carga-segura en el sandbox: INCORPORADA (S absoluto en el mismo shell; finales 1–3 las registra el arquitecto).
.superpowers/minimax/cobro-flow-r4/plan.md:147:7. Semántica real del workflow: INCORPORADA (actionlint en la Tarea 2; yamllint no se agrega porque el repo no
.superpowers/minimax/cobro-flow-r4/bloqueo.md:8:La final 1 (`~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats ...`) estuvo ~20 min en la cola de carga-segura
.superpowers/minimax/cobro-flow-r4/bloqueo.md:9:sin arrancar nunca. Log de carga-segura, cada minuto:
.superpowers/minimax/cobro-flow-r4/bloqueo.md:13:El shell del orquestador tiene un tope de 10 min en segundo plano. A las 02:18:30 maté solo el proceso carga-segura
.superpowers/minimax/cobro-flow-r4/bloqueo.md:19:    verificar.sh: bloque abierto en verificacion.txt (línea 57: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
.superpowers/minimax/cobro-flow-r4/bloqueo.md:25:  y con el Xeon con holgura de memoria (la carga-segura espera holgura de sesión, no CPU).
.superpowers/minimax/cobro-flow-r4/bloqueo.md:26:- Lección: no lanzar finales con carga-segura desde un shell con tope de tiempo cuando la cola está llena; matar a
.superpowers/minimax/cobro-flow-r4/bloqueo.md:27:  carga-segura no cierra el bloque si deja un `sleep` hijo con el pipe abierto.
.superpowers/minimax/cobro-flow-r9/plan.md:51:  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
.superpowers/minimax/cobro-flow-r9/plan.md:114:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-pki-permisos.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp|harness: con umask 077, las líneas reales de copia y apertura dejan cada directorio en 755, sus tres archivos en 644 y la llave de la CA fuera|"'`
.superpowers/minimax/cobro-flow-r9/plan.md:123:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 6 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`
.superpowers/minimax/cobro-flow-r9/plan.md:129:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 'test "$(git rev-list --count c54c19f..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "fix(n8n): el despachador de pruebas puede leer su PKI aunque corra con otro uid" && git log -1 --format=%b | grep -qF "PermissionError en load_cert_chain" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-pki-permisos.bats tests/n8n/harness.sh " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/harness.sh | cut -f1,2)" = "$(printf "2\t2")" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r9/plan.md:134:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r9/plan.md:135:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r9/plan.md:136:2. `o="$(~/bin/carga-segura r9-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r9/plan.md:137:3. `~/bin/carga-segura r9-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r9/plan.md:138:4. `~/bin/carga-segura r9-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r9/plan.md:139:5. `~/bin/carga-segura r9-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r9/plan.md:140:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r9/plan.md:147:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r9/critica-codex-20261204.md:16:   **Corrección:** añadir al alcance de la tarea una orden de `carga-segura` para el E2E filtrado y definir quién hace el push y qué salida exacta habilita la verificación remota.
.superpowers/minimax/cobro-flow-r8/plan.md:56:  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
.superpowers/minimax/cobro-flow-r8/plan.md:129:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-esperar.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: esperar agotado muestra solo los contenedores del prefijo y los logs del despachador, con los secretos tapados|harness: esperar agotado muestra stdout y stderr del último intento, no de los anteriores|harness: esperar recorta la salida del último intento a sus 20 líneas finales|"'`
.superpowers/minimax/cobro-flow-r8/plan.md:155:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 4 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`
.superpowers/minimax/cobro-flow-r8/plan.md:161:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 'test "$(git rev-list --count b716dff..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "test(n8n): si el harness agota la espera de un servicio, deja en el log la salida del último intento y el estado de los contenedores" && git log -1 --format=%b | grep -qF "tiempo agotado esperando despachador" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-esperar.bats tests/n8n/harness.sh " && test "$(git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -cE "^@@")" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qF "+      docker logs --tail 20 " && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qF "+  for _ in \$(seq 1 \"\$max\"); do salida=" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r8/plan.md:166:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r8/plan.md:167:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r8/plan.md:168:2. `o="$(~/bin/carga-segura r8-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r8/plan.md:169:3. `~/bin/carga-segura r8-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r8/plan.md:170:4. `~/bin/carga-segura r8-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r8/plan.md:171:5. `~/bin/carga-segura r8-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r8/plan.md:172:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r4/critica-codex-20261204.md:15:   Los comandos usan `$S` sin exportarlo en la propia línea. Además, r3 documenta que `~/bin/carga-segura` no funciona dentro del sandbox de Codex, pero r4 no reasigna esa verificación.  
.superpowers/minimax/cobro-flow-r4/critica-codex-20261204.md:16:   Corrección: usar la ruta absoluta de `verificar.sh` y declarar que la suite con `carga-segura` la ejecuta el arquitecto fuera del sandbox, con evidencia esperada.
.superpowers/minimax/cobro-flow-r4/critica-codex-20261204.md:36:   Corrección: añadir `actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml` y `yamllint`, ambos con salida esperada código 0.
.superpowers/minimax/cobro-flow-r4/verificacion.txt:37:### VERIFICAR inicio tarea=2 rojo=0 cmd=actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml
.superpowers/minimax/cobro-flow-r4/verificacion.txt:57:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r4-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats
.superpowers/minimax/cobro-flow-r12/plan.md:39:  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
.superpowers/minimax/cobro-flow-r12/plan.md:72:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
.superpowers/minimax/cobro-flow-r12/plan.md:75:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 --rojo 'env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats'`
.superpowers/minimax/cobro-flow-r12/plan.md:82:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = "$(printf "%s\n" "$o" | sed -n "s/^1\.\.//p")"'`
.superpowers/minimax/cobro-flow-r12/plan.md:88:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'test "$(git rev-list --count b1c00c3..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "test: las negaciones de los bats del PR fallan de verdad bajo set -e" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/sin-negacion-muda.bats " && d="$(git diff -U0 HEAD~1 HEAD -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)" && test "$(printf "%s\n" "$d" | grep -cE "^-[^-]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[^+]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^-[[:space:]]*! ")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[[:space:]]*if .*; then false; fi$")" = 18 && test "$(printf "%s\n" "$d" | sed -nE "s/^-([[:space:]]*)! (.*)$/\1if \2; then false; fi/p")" = "$(printf "%s\n" "$d" | sed -nE "s/^\+([^+])/\1/p")" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r12/plan.md:92:Cada `<cmd>` va envuelto en `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final '<cmd>'`, de a uno y en orden; la salida esperada es 0:
.superpowers/minimax/cobro-flow-r12/plan.md:93:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r12/plan.md:94:2. `o="$(~/bin/carga-segura r12-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r12/plan.md:95:3. `~/bin/carga-segura r12-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r12/plan.md:96:4. `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r12/plan.md:97:5. `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r12/plan.md:98:6. `actionlint`
.superpowers/minimax/cobro-flow-r12/plan.md:104:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r12/critica-plan.md:11:1. **A la verificación final le faltan los escáneres obligatorios y las precondiciones.** La sección de verificación final (`plan.md:83-89`) corre solo bats, lint y gitleaks. El paso 4 del flujo único (CLAUDE.md global) exige `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Ninguno de los dos aparece, y el plan anterior sí los tenía (`cobro-flow-r11/plan.md:112-119`). Tampoco están la precondición de herramientas, `actionlint` ni la guarda `git ls-files .superpowers`.
.superpowers/minimax/cobro-flow-r12/critica-plan.md:13:   `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`.
.superpowers/minimax/cobro-flow-r12/critica-plan.md:15:   - `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r12/critica-plan.md:16:   - `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r12/critica-plan.md:17:   - `actionlint`
.superpowers/minimax/cobro-flow-r12/critica-plan.md:29:   `S=…/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
.superpowers/minimax/cobro-flow-contrato/enmienda-1.md:15:4. El motor de pruebas queda fijo: `tests/n8n/correr.sh` lanzado por `/home/cesar/bin/carga-segura`, con los comandos
.superpowers/minimax/cobro-flow-r3/plan.md:95:  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cobro-flow-r3 <N|final> [--rojo] '<cmd>'`
.superpowers/minimax/cobro-flow-r3/plan.md:96:  y lo pesado del comando va por `~/bin/carga-segura <nombre> -- <comando>`. Uno a la vez; nunca dos `verificar.sh`
.superpowers/minimax/cobro-flow-r3/plan.md:118:con `verificar.sh cobro-flow-r3 1 '<cmd>'` → código 0. Si sale distinto de 0: NO hagas merge; escribe `bloqueo.md`
.superpowers/minimax/cobro-flow-r3/plan.md:130:con `verificar.sh cobro-flow-r3 2 '<cmd>'` → código 0. Si sale distinto de 0: NO toques el índice; escribe
.superpowers/minimax/cobro-flow-r3/plan.md:218:Verificación (cada una con `verificar.sh cobro-flow-r3 3 …`):
.superpowers/minimax/cobro-flow-r3/plan.md:220:   `verificar.sh cobro-flow-r3 3 --rojo 'env LC_ALL=C bats tests/estaticos/fixture-registro.bats'`.
.superpowers/minimax/cobro-flow-r3/plan.md:433:### 4.4 Verificación (cada una con `verificar.sh cobro-flow-r3 4 …`)
.superpowers/minimax/cobro-flow-r3/plan.md:436:   `verificar.sh cobro-flow-r3 4 --rojo 'env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats'`.
.superpowers/minimax/cobro-flow-r3/plan.md:625:### 5.3 Verificación (cada una con `verificar.sh cobro-flow-r3 5 …`)
.superpowers/minimax/cobro-flow-r3/plan.md:627:1. Rojo, con el test escrito y antes de 5.2: `verificar.sh cobro-flow-r3 5 --rojo 'env LC_ALL=C bats tests/estaticos/ci-n8n.bats'`.
.superpowers/minimax/cobro-flow-r3/plan.md:630:3. `actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && yamllint -d relaxed .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && shellcheck -x tests/n8n/correr.sh` → código 0.
.superpowers/minimax/cobro-flow-r3/plan.md:640:Locales, cada una con `verificar.sh cobro-flow-r3 final '<cmd>'`, de a una. La 4 la registra el constructor. Las 1 a
.superpowers/minimax/cobro-flow-r3/plan.md:641:3 van por `carga-segura`, que no funciona dentro del sandbox de Codex (sin bus de systemd del usuario): las registra
.superpowers/minimax/cobro-flow-r3/plan.md:644:1. `~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats` → código 0, ningún `not ok` (sin `makefile.bats`, que llama a `make lint`).
.superpowers/minimax/cobro-flow-r3/plan.md:645:2. `test -x /usr/local/bin/red-team-fuzzer && ~/bin/carga-segura r3-rtf -- red-team-fuzzer .` → código 0.
.superpowers/minimax/cobro-flow-r3/plan.md:646:3. `test -x /usr/local/bin/universal-pattern-detector && ~/bin/carga-segura r3-upd -- universal-pattern-detector --with-semgrep .` → código 0.
.superpowers/minimax/cobro-flow-r3/plan.md:660:bash $S/verificar.sh cobro-flow-r3 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)" "Fixture hefesto-registro igual al origen"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
.superpowers/minimax/cobro-flow-r3/plan.md:686:2. Tarea 2 sin `verificar.sh`: ACEPTADA. Tareas 1 y 2 registran su verde con `verificar.sh cobro-flow-r3 1|2`; sin rojo porque no hay cambio.
.superpowers/minimax/cobro-flow-cierre/verificacion.txt:7:### VERIFICAR inicio tarea=final rojo=0 cmd=test -x /usr/local/bin/red-team-fuzzer && red-team-fuzzer .
.superpowers/minimax/cobro-flow-cierre/verificacion.txt:8:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-cierre/verificacion.txt:15:### VERIFICAR inicio tarea=final rojo=0 cmd=test -x /usr/local/bin/universal-pattern-detector && universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-cierre/verificacion.txt:16:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-cierre/verificacion.txt:18:Alcance:  diff contra 08045b9541e7 · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r11/verificacion.txt:23:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r11/verificacion.txt:24:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r11/verificacion.txt:25:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r11/verificacion.txt:26:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r11/verificacion.txt:30:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r11-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r11/verificacion.txt:299:ok 268 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r11/verificacion.txt:779:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r11-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r11/verificacion.txt:787:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r11-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r11/verificacion.txt:788:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r11/verificacion.txt:795:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r11-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r11/verificacion.txt:796:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r11/verificacion.txt:798:Alcance:  diff contra 060a4dd14ebf · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r11/verificacion.txt:803:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-r11/plan.md:51:  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
.superpowers/minimax/cobro-flow-r11/plan.md:92:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-clave-token.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato Flow: la respuesta inválida exige la clave del buzón, no un external_event_id nulo|"'`
.superpowers/minimax/cobro-flow-r11/plan.md:100:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-clave-token.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 10 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/contrato_flow.bash && bash -n tests/n8n/contrato_flow.bash'`
.superpowers/minimax/cobro-flow-r11/plan.md:106:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 'git merge-base --is-ancestor 4789fc1 HEAD && test "$(git rev-list --count 4789fc1..HEAD)" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | grep -qxF -e "-  [ \"\$(sql \"SELECT count(*) FROM webhook_events WHERE id = \$ev AND external_event_id IS NULL\")\" = 1 ]" && git diff -U0 HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | grep -qE "^[+]  \[ .*WHERE id = .ev AND external_event_id = .token:. [|][|] token_hash.\). = 1 \]\$" && test "$(git log -1 --format=%s)" = "test(pagos): la respuesta inválida de Flow conserva la clave del buzón en el contrato" && git log -1 --format=%b | grep -qF "nunca podía cumplirse" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/contrato-flow-clave-token.bats tests/n8n/contrato_flow.bash " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | cut -f1,2)" = "$(printf "1\t1")" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r11/plan.md:111:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r11/plan.md:112:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r11/plan.md:113:2. `o="$(~/bin/carga-segura r11-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r11/plan.md:114:3. `~/bin/carga-segura r11-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r11/plan.md:115:4. `~/bin/carga-segura r11-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r11/plan.md:116:5. `~/bin/carga-segura r11-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r11/plan.md:117:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r11/plan.md:125:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r3/critica-codex-20261204.md:7:2. Tarea 2 no indica registrar sus verificaciones con `verificar.sh`, pese a la regla global de `.superpowers/minimax/cobro-flow-r3/plan.md:75-78`. Corrección: añadir comandos rojo/verde registrados o eliminar la tarea ya completada.
.superpowers/minimax/cobro-flow-r3/critica-codex-20261204.md:17:7. La verificación de Tarea 5 contradice sus propias restricciones: `.superpowers/minimax/cobro-flow-r3/plan.md:72-74` prohíbe `make lint` completo, pero `:418` y `:430` ejecutan `tests/estaticos/makefile.bats`, cuyo test `tests/estaticos/makefile.bats:11-13` llama `make lint`; `Makefile:36-44` ejecuta lint amplio. Corrección: quitar ese bats de esas verificaciones o declararlo explícitamente pesado y enviarlo por `carga-segura`.
.superpowers/minimax/cobro-flow-r7/verificacion.txt:19:### VERIFICAR inicio tarea=1 rojo=0 cmd=o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && printf "%s\n" "$o" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint
.superpowers/minimax/cobro-flow-r7/verificacion.txt:42:### VERIFICAR inicio tarea=2 rojo=1 cmd=test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" || exit 0; o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)|"
.superpowers/minimax/cobro-flow-r7/verificacion.txt:56:not ok 13 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r7/verificacion.txt:67:### VERIFICAR inicio tarea=2 rojo=0 cmd=test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" && o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && actionlint
.superpowers/minimax/cobro-flow-r7/verificacion.txt:81:ok 13 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r7/verificacion.txt:103:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r7/verificacion.txt:104:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r7/verificacion.txt:105:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r7/verificacion.txt:106:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r7/verificacion.txt:110:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r7-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r7/verificacion.txt:377:ok 266 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r7/verificacion.txt:849:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r7-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r7/verificacion.txt:857:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r7-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r7/verificacion.txt:858:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r7/verificacion.txt:865:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r7-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r7/verificacion.txt:866:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r7/verificacion.txt:868:Alcance:  diff contra 060a4dd14ebf · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r7/verificacion.txt:873:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-r3/bloqueo.md:8:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats
.superpowers/minimax/cobro-flow-r3/bloqueo.md:11:Causa: `carga-segura` no le dio cupo en 10 min. El Bash del orquestador tiene un tope de 10 min y mató el proceso antes de que corriera. Última línea de ~/.local/state/carga-segura.log:
.superpowers/minimax/cobro-flow-r3/bloqueo.md:19:Pendiente: decidir cómo cerrar el bloque abierto y volver a registrar las verificaciones finales 1, 2 y 3 (vía carga-segura) cuando haya cupo. Luego, el remoto (requiere el secreto HEFESTO_REGISTRO_LECTURA).
.superpowers/minimax/cobro-flow-r3/bloqueo.md:20:2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
.superpowers/minimax/cobro-flow-r3/bloqueo.md:21:2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
.superpowers/minimax/cobro-flow-r3/bloqueo.md:22:2026-12-04T01:51:39-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
.superpowers/minimax/cobro-flow-r3/bloqueo.md:23:2026-12-04T01:55:57-03:00 verificar.sh: bloque abierto en verificacion.txt (línea 222: ### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
.superpowers/minimax/cobro-flow-r9/verificacion.txt:21:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r9/verificacion.txt:22:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r9/verificacion.txt:23:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r9/verificacion.txt:24:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r9/verificacion.txt:28:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r9-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r9/verificacion.txt:295:ok 266 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r9/verificacion.txt:773:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r9-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r9/verificacion.txt:781:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r9-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r9/verificacion.txt:782:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r9/verificacion.txt:789:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r9-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r9/verificacion.txt:790:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r9/verificacion.txt:792:Alcance:  diff contra 060a4dd14ebf · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r9/verificacion.txt:797:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-cierre/plan.md:59:Verificación [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 1 '<cmd>'`:
.superpowers/minimax/cobro-flow-cierre/plan.md:70:Verificación liviana sin docker [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 2 '<cmd>'`:
.superpowers/minimax/cobro-flow-cierre/plan.md:82:Verificación liviana sin docker [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 3 '<cmd>'`:
.superpowers/minimax/cobro-flow-cierre/plan.md:98:Registrar con `verificar.sh cobro-flow-cierre final '<cmd>'`, cada uno por separado:
.superpowers/minimax/cobro-flow-cierre/plan.md:100:Los comandos se registran con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cobro-flow-cierre <N|final> '<cmd>'`,
.superpowers/minimax/cobro-flow-cierre/plan.md:103:1. `test -x /usr/local/bin/red-team-fuzzer && red-team-fuzzer .` → código 0 (escáner estático del flujo, `/usr/local/bin/red-team-fuzzer`; la compuerta de
.superpowers/minimax/cobro-flow-cierre/plan.md:105:2. `test -x /usr/local/bin/universal-pattern-detector && universal-pattern-detector --with-semgrep .` → código 0 (ídem, `/usr/local/bin/universal-pattern-detector`).
.superpowers/minimax/cobro-flow-r5/plan.md:36:- Herramientas locales presentes (verificado): `/usr/local/bin/red-team-fuzzer`, `/usr/local/bin/universal-pattern-detector`,
.superpowers/minimax/cobro-flow-r5/plan.md:37:  `actionlint`, `gitleaks`, `shellcheck`, `yamllint`, `node` 22, `~/bin/carga-segura`.
.superpowers/minimax/cobro-flow-r5/plan.md:100:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato flow pago: los hallazgos corregidos están en la suite obligatoria y la carrera queda aparte, sin sleep|contrato flow pago: respuesta inválida → rechazo con motivo propio, auditoría y alerta, sin pasar por «Clave canónica»|contrato flow pago: «¿Respuesta de Flow válida?» exige flowOrder entero exacto, status presente y commerceOrder|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:112:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'jq empty n8n/workflows/01-flow-procesar.json && python3 -I -m py_compile tests/n8n/stub/stub.py && bash -n tests/n8n/contrato_flow.bash && shellcheck -x tests/n8n/contrato_flow.bash'`
.superpowers/minimax/cobro-flow-r5/plan.md:113:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/n8n.bats tests/estaticos/lease-y-eventos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
.superpowers/minimax/cobro-flow-r5/plan.md:114:3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "n8n/workflows/01-flow-procesar.json tests/estaticos/contrato-flow-pago.bats tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash tests/n8n/stub/stub.py " && test "$(grep -c "^@test \"contrato flow: " tests/n8n/95_contrato_flow.bats)" = 23'` (después del commit).
.superpowers/minimax/cobro-flow-r5/plan.md:138:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/verificar-tap.bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh con el filtro del contrato y la regresión|verificar tap: la suite filtrada completa con su plan da 0|verificar tap: sin BATS_FILTRO da 2|verificar tap: sin línea de plan o con dos planes da 1|verificar tap: solo los 23 del contrato con plan 1..23 da 1|verificar tap: un nombre cambiado o repetido en lugar de otro da 1|verificar tap: un not ok o un skip da 1|verificar tap: índices fuera de orden o repetidos da 1|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:148:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 'o="$(env LC_ALL=C bats tests/estaticos/verificar-tap.bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/verificar_tap.sh && actionlint .github/workflows/ci.yml'`
.superpowers/minimax/cobro-flow-r5/plan.md:149:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/estaticos/ci-n8n.bats tests/estaticos/verificar-tap.bats tests/n8n/verificar_tap.sh " && test "$(git ls-tree HEAD tests/n8n/verificar_tap.sh | cut -c1-6)" = 100755'`
.superpowers/minimax/cobro-flow-r5/plan.md:171:Rojo por mutación (sin dejar cambios): `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 --rojo 'git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh || exit 0; t="$(mktemp)"; cp -p tests/n8n/harness.sh "$t"; sed -i 84,89d tests/n8n/harness.sh; env LC_ALL=C bats -f "aborta por SHA256SUMS" tests/estaticos/fixture-registro.bats; r=$?; cp -p "$t" tests/n8n/harness.sh; rm -f "$t"; git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh && test -x tests/n8n/harness.sh || exit 0; exit $r'`
.superpowers/minimax/cobro-flow-r5/plan.md:175:Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh'`
.superpowers/minimax/cobro-flow-r5/plan.md:176:y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/fixture-registro.bats'`.
.superpowers/minimax/cobro-flow-r5/plan.md:190:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "fixture registro: el script de comparación da 1 si el modo de un archivo difiere del origen|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:196:Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/fixture_registro.sh'`
.superpowers/minimax/cobro-flow-r5/plan.md:197:y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/fixture-registro.bats tests/n8n/fixture_registro.sh "'`.
.superpowers/minimax/cobro-flow-r5/plan.md:216:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato flow pago: esperar_n8n_quieto vuelve al llegar a 0, no toma un error de psql como 0 y falla al agotar el tope|contrato flow pago: la suite obligatoria no duerme a ciegas: sondea hasta que n8n no tenga ejecuciones abiertas|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:224:Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/contrato_flow.bash'`
.superpowers/minimax/cobro-flow-r5/plan.md:225:y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/contrato-flow-pago.bats tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash "'`.
.superpowers/minimax/cobro-flow-r5/plan.md:241:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:247:Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint .github/workflows/ci.yml'`
.superpowers/minimax/cobro-flow-r5/plan.md:248:y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/estaticos/ci-n8n.bats "'`.
.superpowers/minimax/cobro-flow-r5/plan.md:275:Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: la fixture se compara con el origen solo a mano o en push a develop o main, bajo el environment e2e-n8n|ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos|ci n8n: toda acción de los workflows está fijada por SHA de 40 hex|"'`.
.superpowers/minimax/cobro-flow-r5/plan.md:284:Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint'`
.superpowers/minimax/cobro-flow-r5/plan.md:285:y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/fixture-registro.yml tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats "'`.
.superpowers/minimax/cobro-flow-r5/plan.md:291:Las registra el **ARQUITECTO**, no el constructor, desde un shell de fondo SIN tope de tiempo (las de `carga-segura`
.superpowers/minimax/cobro-flow-r5/plan.md:293:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r5/plan.md:294:1. Precondición (si falla, es **bloqueo**, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r5/plan.md:295:2. `o="$(~/bin/carga-segura r5-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r5/plan.md:296:3. `~/bin/carga-segura r5-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r5/plan.md:297:4. `~/bin/carga-segura r5-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r5/plan.md:298:5. `~/bin/carga-segura r5-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r5/plan.md:299:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r5/plan.md:311:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r5/plan.md:336:6. `.yaml`: incorporada (recorre `*.yml` y `*.yaml`; `actionlint` sin argumentos).
.superpowers/minimax/cobro-flow-contrato/reporte.md:59:- Docker: desde la enmienda, solo el arnés (`tests/n8n/correr.sh` por `carga-segura`) y los helpers sobre los
.superpowers/minimax/cobro-flow-contrato/plan.md:106:Verificación (registrar con `verificar.sh cobro-flow-contrato 1 '<cmd>'`):
.superpowers/minimax/cobro-flow-contrato/plan.md:321:Verificación (registrar con `verificar.sh cobro-flow-contrato 2 '<cmd>'`), desde la raíz del worktree:
.superpowers/minimax/cobro-flow-contrato/plan.md:324:/home/cesar/bin/carga-segura cfc-t2 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow:' tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-contrato/plan.md:418:Verificación (registrar con `verificar.sh cobro-flow-contrato 3 --rojo '<cmd>'`):
.superpowers/minimax/cobro-flow-contrato/plan.md:421:/home/cesar/bin/carga-segura cfc-t3 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow hallazgo:' tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-contrato/plan.md:429:Registrar con `verificar.sh cobro-flow-contrato final '<cmd>'`, cada uno por separado:
.superpowers/minimax/cobro-flow-contrato/plan.md:435:   `/home/cesar/bin/carga-segura cfc-reg -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)' tests/n8n/correr.sh` → código 0, sin `not ok`.
.superpowers/minimax/cobro-flow-contrato/plan.md:436:5. `red-team-fuzzer .` → código 0.
.superpowers/minimax/cobro-flow-contrato/plan.md:437:6. `universal-pattern-detector --with-semgrep .` → código 0.
.superpowers/minimax/cobro-flow-contrato/plan.md:443:- Todo lo pesado (cualquier `tests/n8n/correr.sh`) va por `/home/cesar/bin/carga-segura`. **Prohibido** exportar o
.superpowers/minimax/cobro-flow-r5/critica-codex-20261204.md:8:2. **Las verificaciones de herramientas opcionales fallan si no están instaladas.** `test -x ... && carga-segura ...` (`plan.md:49-50`) exige código 0, pero no hay instalación, versión ni precondición verificable.  
.superpowers/minimax/cobro-flow-final/plan.md:26:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final 1 'test "$(git rev-parse HEAD)" = b1c00c3fa717202b6931a3b4d124a6a96059c792 && test "$(git merge-base HEAD origin/develop)" = 060a4dd14ebf0f3e9d9f6d34859587a14d9ae9ad && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-final/plan.md:31:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-final/plan.md:32:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-final/plan.md:33:2. `o="$(~/bin/carga-segura final-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-final/plan.md:34:3. `~/bin/carga-segura final-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-final/plan.md:35:4. `~/bin/carga-segura final-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-final/plan.md:36:5. `~/bin/carga-segura final-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-final/plan.md:37:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-final/plan.md:45:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r10/plan.md:52:  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
.superpowers/minimax/cobro-flow-r10/plan.md:106:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-creds-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n|harness: las credenciales de prueba entran a n8n por stdin, no con docker cp|"'`
.superpowers/minimax/cobro-flow-r10/plan.md:113:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 8 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`
.superpowers/minimax/cobro-flow-r10/plan.md:119:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 'git merge-base --is-ancestor 7b18e6c HEAD && test "$(git rev-list --count 7b18e6c..HEAD)" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qxF -e "-  docker cp \"\$R/creds.json\" \"\$N8N:/tmp/creds.json\" >/dev/null" && test "$(git log -1 --format=%s)" = "fix(n8n): las credenciales de prueba entran a n8n por stdin y su usuario puede leerlas" && git log -1 --format=%b | grep -qF "caía en import:credentials" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-creds-n8n.bats tests/n8n/harness.sh " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/harness.sh | cut -f1,2)" = "$(printf "1\t1")" && test -z "$(git status --porcelain)"'`
.superpowers/minimax/cobro-flow-r10/plan.md:124:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r10/plan.md:125:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
.superpowers/minimax/cobro-flow-r10/plan.md:126:2. `o="$(~/bin/carga-segura r10-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r10/plan.md:127:3. `~/bin/carga-segura r10-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r10/plan.md:128:4. `~/bin/carga-segura r10-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r10/plan.md:129:5. `~/bin/carga-segura r10-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r10/plan.md:130:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r10/plan.md:137:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-r6/plan.md:41:  `run: bats --recursive …` a un bloque cuya primera línea es `# shellcheck disable=SC2046,SC2010` (para actionlint). El
.superpowers/minimax/cobro-flow-r6/plan.md:58:- No corras `carga-segura`, `make lint`, Docker, red, push, PR, merge ni tags. Prohibido `gh pr merge`, ni merge/push a
.superpowers/minimax/cobro-flow-r6/plan.md:83:1. Rojo, antes de editar: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 --rojo 'o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)"; r=$?; printf "%s\n" "$o"; if [ $r = 1 ] && [ "$(printf "%s\n" "$o" | grep -c "^not ok 1 CI: lint corre en C.UTF-8 y bats en C")" = 1 ] && printf "%s\n" "$o" | grep -q "se esperaba un único paso de bats"; then exit 1; else exit 0; fi'` → código 1 SOLO si bats sale 1 con ese único `not ok` y el motivo exacto (un fallo de infraestructura da 0 y el `--rojo` no se cumple).
.superpowers/minimax/cobro-flow-r6/plan.md:84:2. Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'` → código 0.
.superpowers/minimax/cobro-flow-r6/plan.md:90:   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'd="$(mktemp -d)"; mkdir -p "$d/.github/workflows" "$d/tests/estaticos" "$d/tests/lib"; cp tests/estaticos/makefile.bats "$d/tests/estaticos/"; cp tests/lib/comun.bash "$d/tests/lib/"; sed "/name: Tests bats/,/run:/{/LC_ALL: C/d}" .github/workflows/ci.yml > "$d/.github/workflows/ci.yml"; test "$(diff .github/workflows/ci.yml "$d/.github/workflows/ci.yml" | grep -c "^< ")" = 1 && grep -q "# shellcheck disable" "$d/.github/workflows/ci.yml" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" "$d/tests/estaticos/makefile.bats")"; r=$?; printf "%s\n" "$o"; rm -rf "$d"; test $r -ne 0 && printf "%s\n" "$o" | grep -q "falta env LANG/LC_ALL=C en el paso de bats"'` → código 0.
.superpowers/minimax/cobro-flow-r6/plan.md:91:4. Alcance, después del commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/makefile.bats && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "7\t1")" && test "$(git rev-list --count a6e9a88..HEAD)" = 1 && test -z "$(git status --porcelain)" && d="$(git diff -U0 HEAD~1 HEAD | grep -E "^[-+][^-+]")" && test "$(printf "%s\n" "$d" | grep -c "^-")" = 1 && printf "%s\n" "$d" | grep -qxF -e "-bats = unico(lambda r: r.startswith(\"bats \"), \"bats\")" && printf "%s\n" "$d" | grep -qxF "+bats = unico(lambda r: primera(r).startswith(\"bats \"), \"bats\")" && printf "%s\n" "$d" | grep -qxF "+def primera(r):" && printf "%s\n" "$d" | grep -qF "if l and not l.startswith(\"#\"):"'` → código 0
.superpowers/minimax/cobro-flow-r6/plan.md:99:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 final '<cmd>'` → código 0:
.superpowers/minimax/cobro-flow-r6/plan.md:100:1. `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"` (si falla, es bloqueo, nunca verde).
.superpowers/minimax/cobro-flow-r6/plan.md:101:2. `o="$(~/bin/carga-segura r6-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r6/plan.md:102:3. `~/bin/carga-segura r6-lint -- make lint ESTRICTO=1`
.superpowers/minimax/cobro-flow-r6/plan.md:103:4. `~/bin/carga-segura r6-rtf -- red-team-fuzzer .`
.superpowers/minimax/cobro-flow-r6/plan.md:104:5. `~/bin/carga-segura r6-upd -- universal-pattern-detector --with-semgrep .`
.superpowers/minimax/cobro-flow-r6/plan.md:105:6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
.superpowers/minimax/cobro-flow-r6/plan.md:114:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 final 'git merge-base --is-ancestor 060a4dd HEAD && gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
.superpowers/minimax/cobro-flow-contrato/verificacion.txt:1:### VERIFICAR inicio tarea=1 rojo=1 cmd=/home/cesar/bin/carga-segura cfc-t1-rojo -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow:' tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-contrato/verificacion.txt:40:### VERIFICAR inicio tarea=2 rojo=0 cmd=/home/cesar/bin/carga-segura cfc-t2 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow:' tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-contrato/verificacion.txt:1426:### VERIFICAR inicio tarea=3 rojo=1 cmd=/home/cesar/bin/carga-segura cfc-t3 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow hallazgo:' tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-r8/verificacion.txt:23:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r8/verificacion.txt:24:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r8/verificacion.txt:25:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r8/verificacion.txt:26:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r8/verificacion.txt:30:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r8-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r8/verificacion.txt:297:ok 266 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r8/verificacion.txt:773:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r8-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r8/verificacion.txt:781:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r8-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r8/verificacion.txt:782:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r8/verificacion.txt:789:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r8-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r8/verificacion.txt:790:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r8/verificacion.txt:792:Alcance:  diff contra 060a4dd14ebf · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r8/verificacion.txt:797:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-r10/verificacion.txt:23:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r10/verificacion.txt:24:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r10/verificacion.txt:25:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r10/verificacion.txt:26:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r10/verificacion.txt:30:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r10-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r10/verificacion.txt:297:ok 266 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
.superpowers/minimax/cobro-flow-r10/verificacion.txt:777:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r10-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r10/verificacion.txt:785:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r10-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r10/verificacion.txt:786:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r10/verificacion.txt:793:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r10-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r10/verificacion.txt:794:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r10/verificacion.txt:796:Alcance:  diff contra 060a4dd14ebf · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r10/verificacion.txt:801:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-r5/critica-codex-20261204-r2.md:13:6. La revisión de workflows solo recorre `*.yml` (`plan.md:247-249,273`), aunque GitHub también carga `.yaml`. Un constructor podría añadir un workflow `.yaml` con `pull_request` y secreto sin que el test lo detecte. Corrección: recorrer `*.yml` y `*.yaml`, y pasar ambas extensiones a `actionlint`.
.superpowers/minimax/cobro-flow-r3/verificacion.txt:194:### VERIFICAR inicio tarea=5 rojo=0 cmd=actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && yamllint -d relaxed .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && shellcheck -x tests/n8n/correr.sh
.superpowers/minimax/cobro-flow-r3/verificacion.txt:222:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats
.superpowers/minimax/cobro-flow-r6/verificacion.txt:21:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r6/verificacion.txt:22:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r6/verificacion.txt:23:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r6/verificacion.txt:24:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r6/verificacion.txt:28:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r6-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r6/verificacion.txt:752:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r6-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r6/verificacion.txt:760:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r6-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r6/verificacion.txt:761:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r6/verificacion.txt:768:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r6-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r6/verificacion.txt:769:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r6/verificacion.txt:771:Alcance:  diff contra 78d2dd963df1 · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r6/verificacion.txt:776:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json
.superpowers/minimax/cobro-flow-r5/verificacion.txt:164:### VERIFICAR inicio tarea=2 rojo=0 cmd=o="$(env LC_ALL=C bats tests/estaticos/verificar-tap.bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/verificar_tap.sh && actionlint .github/workflows/ci.yml
.superpowers/minimax/cobro-flow-r5/verificacion.txt:278:### VERIFICAR inicio tarea=6 rojo=0 cmd=o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint .github/workflows/ci.yml
.superpowers/minimax/cobro-flow-r5/verificacion.txt:317:### VERIFICAR inicio tarea=7 rojo=0 cmd=o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint
.superpowers/minimax/cobro-flow-r5/verificacion.txt:338:### VERIFICAR inicio tarea=final rojo=0 cmd=command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"
.superpowers/minimax/cobro-flow-r5/verificacion.txt:339:/usr/local/bin/red-team-fuzzer
.superpowers/minimax/cobro-flow-r5/verificacion.txt:340:/usr/local/bin/universal-pattern-detector
.superpowers/minimax/cobro-flow-r5/verificacion.txt:341:/home/cesar/.local/bin/actionlint
.superpowers/minimax/cobro-flow-r5/verificacion.txt:345:### VERIFICAR inicio tarea=final rojo=0 cmd=o="$(~/bin/carga-segura r5-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1072:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r5-lint -- make lint ESTRICTO=1
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1080:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r5-rtf -- red-team-fuzzer .
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1081:red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1088:### VERIFICAR inicio tarea=final rojo=0 cmd=~/bin/carga-segura r5-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1089:universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1091:Alcance:  diff contra 78d2dd963df1 · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1096:### VERIFICAR inicio tarea=final rojo=0 cmd=actionlint && jq empty n8n/workflows/01-flow-procesar.json

exec
/bin/bash -lc "nl -ba .superpowers/minimax/cobro-flow-r12/plan.md | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
     1	# Plan: cobro-flow-r12 (hefesto-bundle): las negaciones de los bats del PR #16 hacen fallar el test
     2	
     3	Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** (tests de los workflows con token y del arnés de pagos
     4	Flow). Rama `feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`,
     5	HEAD y base de sellado `b1c00c3fa717202b6931a3b4d124a6a96059c792` (PR #16 a develop).
     6	
     7	## Crítica del plan: primero Opus (`sellar`, 4 objeciones, incorporadas); después Codex por la directiva de César del 4-dic (crítica y revisión rotan Codex → agy → Copilot → Claude). Su veredicto literal queda en `.superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md`. Se sella con ARQ_CRITICA_PLAN=0 por la excepción vigente: crítica registrada y objeciones incorporadas.
     8	
     9	## Datos de cliente: no
    10	
    11	## Diagnóstico
    12	
    13	- bats corre cada test con `set -e`, y bash no aplica `errexit` a un comando negado con `!`. Por eso una línea
    14	  `! cmd` que no es la última del test nunca lo hace fallar. Lo probé con bats 1.13.0: `! true` seguido de `true` da
    15	  `ok`, mientras que `if true; then false; fi` seguido de `true` da `not ok`.
    16	- El PR #16 (`060a4dd..b1c00c3`) agrega 18 de esas líneas. Entre ellas están las guardas de seguridad de los workflows
    17	  (`pull_request_target`, `HEFESTO_READ_TOKEN`, `secrets.`, `token:`) y la del secreto en el log del arnés
    18	  (`secreto-abc123`). 16 de ellas son aserciones mudas; las 2 que cierran su test (`harness-esperar.bats:57` y
    19	  `harness-pki-permisos.bats:29`) sí deciden el resultado y se uniforman con la misma forma. Las 18:
    20	  - `tests/estaticos/ci-n8n.bats:31,32,41,42,45,46,47,101,134,135`
    21	  - `tests/estaticos/harness-creds-n8n.bats:11`
    22	  - `tests/estaticos/harness-esperar.bats:19,34,54,56,57`
    23	  - `tests/estaticos/harness-pki-permisos.bats:28,29`
    24	- La crítica de `cobro-flow-final` (objeción 7) señaló el problema, y también la de r11 (objeción 1). Las líneas
    25	  previas al PR (`tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`) existen desde antes de `060a4dd` y
    26	  quedan fuera de alcance.
    27	- Arreglo mecánico: cada `! X` pasa a `if X; then false; fi`, con la misma indentación y el mismo `X` literal.
    28	
    29	## Patrones de diseño (Refactoring Guru)
    30	
    31	- ¿Amerita un patrón? **No**: es un cambio mecánico de 18 líneas de tests.
    32	
    33	## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)
    34	
    35	- Constructor: **MiniMax** (`minimax-construye.sh`, con entorno mínimo), por la directiva de César del 4-dic: MiniMax construye todo, también lo sensible. Revisa Codex y confirma agy.
    36	- Sin Docker (este plan no tiene `## Docker permitido`). Prohibido cualquier `*_OMITIR`.
    37	- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
    38	  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
    39	  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
    40	- Solo se tocan las 18 líneas listadas en el diagnóstico y el archivo nuevo `tests/estaticos/sin-negacion-muda.bats`.
    41	  No se cambia ningún `X`, ni otra línea, ni el código bajo prueba.
    42	- **Si la línea base (antes del Rojo) falla**, es un fallo de entorno: escribir
    43	  `.superpowers/minimax/cobro-flow-r12/bloqueo.md` con la salida, no convertir nada, y terminar.
    44	- **Si la línea base pasó y, al convertir, algún test pasa a `not ok`**, eso revela un defecto real que el `!` mudo
    45	  escondía. En ese caso, no tocar la aserción ni el código: escribir `.superpowers/minimax/cobro-flow-r12/bloqueo.md` con el nombre del test y su
    46	  salida, no commitear, y terminar.
    47	- Los bats corren con `env LC_ALL=C`. Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
    48	  `verificacion.txt` solo lo anexa `verificar.sh`. Todo comando con
    49	  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
    50	
    51	## Tarea 1: las negaciones de los bats del PR fallan de verdad
    52	
    53	Archivos: `tests/estaticos/sin-negacion-muda.bats` (nuevo), `tests/estaticos/ci-n8n.bats`,
    54	`tests/estaticos/harness-creds-n8n.bats`, `tests/estaticos/harness-esperar.bats`,
    55	`tests/estaticos/harness-pki-permisos.bats`.
    56	
    57	Primero el test, `tests/estaticos/sin-negacion-muda.bats`, con exactamente este contenido:
    58	```bash
    59	#!/usr/bin/env bats
    60	# Bajo el set -e de bats, una línea `! cmd` que no es la última del test nunca falla: la aserción queda muda.
    61	# Los bats del PR #16 niegan con `if cmd; then false; fi` (bats 1.13.0: `! true` seguido de otra línea da ok).
    62	
    63	@test "los bats del PR #16 no usan negaciones mudas" {
    64	  cd "$BATS_TEST_DIRNAME/../.."
    65	  run grep -nE '^[[:space:]]*! ' tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats
    66	  [ "$status" = 1 ]
    67	  [ -z "$output" ]
    68	}
    69	```
    70	
    71	Línea base, antes de todo (código 0):
    72	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
    73	
    74	Rojo, antes de tocar las 18 líneas (código distinto de 0):
    75	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 --rojo 'env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats'`
    76	
    77	Implementación: en cada una de las 18 líneas del diagnóstico, `<sangría>! X` queda como
    78	`<sangría>if X; then false; fi`. Por ejemplo, `  ! grep -qF '| tee' <<<"$r"` queda
    79	`  if grep -qF '| tee' <<<"$r"; then false; fi`.
    80	
    81	Verde (código 0):
    82	1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = "$(printf "%s\n" "$o" | sed -n "s/^1\.\.//p")"'`
    83	
    84	Commit, en una sola invocación de shell, literal:
    85	`git add -- tests/estaticos/sin-negacion-muda.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "test: las negaciones de los bats del PR fallan de verdad bajo set -e" "Bajo el set -e de bats, una línea ! cmd que no es la última del test nunca falla, así que 16 aserciones del PR (entre ellas las guardas del token en los workflows y del secreto en el log del arnés) eran mudas; las 2 que cierran su test se uniforman con la misma forma. Ahora las 18 niegan con if cmd; then false; fi, y un test estático impide que vuelvan." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats; r=$?; rm -f "$m"; exit $r`
    86	
    87	Alcance, tras el commit (código 0):
    88	2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'test "$(git rev-list --count b1c00c3..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "test: las negaciones de los bats del PR fallan de verdad bajo set -e" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/sin-negacion-muda.bats " && d="$(git diff -U0 HEAD~1 HEAD -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)" && test "$(printf "%s\n" "$d" | grep -cE "^-[^-]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[^+]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^-[[:space:]]*! ")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[[:space:]]*if .*; then false; fi$")" = 18 && test "$(printf "%s\n" "$d" | sed -nE "s/^-([[:space:]]*)! (.*)$/\1if \2; then false; fi/p")" = "$(printf "%s\n" "$d" | sed -nE "s/^\+([^+])/\1/p")" && test -z "$(git status --porcelain)"'`
    89	
    90	## Verificación final (la corre el ARQUITECTO, no el constructor)
    91	
    92	Cada `<cmd>` va envuelto en `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final '<cmd>'`, de a uno y en orden; la salida esperada es 0:
    93	1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
    94	2. `o="$(~/bin/carga-segura r12-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
    95	3. `~/bin/carga-segura r12-lint -- make lint ESTRICTO=1`
    96	4. `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
    97	5. `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
    98	6. `actionlint`
    99	7. `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" && gitleaks git --redact --log-opts="b1c00c3..HEAD" . && test -z "$(git status --porcelain)" && test "$(git log --format=%B b1c00c3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
   100	
   101	Remoto (lo registra el ARQUITECTO tras el push de la rama del PR #16; `GH_TOKEN` se obtiene dentro del comando y nunca
   102	se imprime). Salida esperada 0, con los dos jobs de `ci.yml` en `pass`:
   103	```
   104	S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
   105	```
   106	
   107	## Fuera de alcance
   108	
   109	- Las negaciones previas al PR: `tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`.
   110	- Cualquier otro cambio.
   111	
   112	PLAN_LISTO

exec
/bin/bash -lc "printf '%s\\n' '===== skips in selected/final suite ====='; rg -n '"'^'"\\s*(skip|.*\\bskip\\b)' tests/estaticos --glob '*.bats'; printf '%s\\n' '===== bats setup/load dependencies ====='; nl -ba tests/lib/comun.bash | sed -n '1,160p'; printf '%s\\n' '===== exact static test inventory ====='; find tests/estaticos -maxdepth 1 -type f -name '*.bats' -printf '%f\\n' | LC_ALL=C sort; printf '%s\\n' '===== shell command shape checks (read-only text) ====='; rg -n \"\\bgh pr checks|gitleaks git|bats --recursive tests/"'!|grep -q '"\\\"\\"'^not ok'"\\\"|# skip\" .superpowers/minimax/cobro-flow-r12/plan.md .superpowers/minimax/cobro-flow-r12/critica-plan.md" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
===== skips in selected/final suite =====
tests/estaticos/verificar-tap.bats:113:@test "verificar tap: un not ok o un skip da 1" {
tests/estaticos/verificar-tap.bats:120:  sed -i '2s/$/ # skip/' "$BATS_TEST_TMPDIR/suite.tap"
tests/estaticos/x-seguridad.bats:49:  [ -f "$HOST" ] || skip "no existe $HOST: no se puede comprobar la deriva (el test corre solo en el checkout de Cesar)"
tests/estaticos/x-seguridad.bats:55:  [ -f "$HOST" ] || skip "no existe $HOST"
tests/estaticos/n8n.bats:175:  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
tests/estaticos/contrato-flow-pago.bats:54:  [ "$(grep -cE '^[[:space:]]*skip([[:space:]]|$)' "$c" "$p" | awk -F: '{s+=$2} END {print s}')" = 0 ]
tests/estaticos/break-glass.bats:28:  command -v gitleaks >/dev/null || skip "gitleaks no instalado"
tests/estaticos/wp-cli.bats:3:# que arma Python) lleva --skip-plugins y --skip-themes: sin ellas WP-CLI carga los plugins activos y el tema del tenant
tests/estaticos/wp-cli.bats:6:# lista, --skip-plugins=<todos los activos menos ese> / --skip-themes=<todos menos ese>, que sigue cumpliendo esto.
tests/estaticos/wp-cli.bats:28:@test "toda invocación de WP-CLI desde el host lleva --skip-plugins y --skip-themes" {
tests/estaticos/wp-cli.bats:30:  malas="$(invocaciones | grep -vE -e '--skip-plugins' || true)"
tests/estaticos/wp-cli.bats:31:  malas+="$(invocaciones | grep -vE -e '--skip-themes' || true)"
tests/estaticos/wp-cli.bats:32:  [ -z "$malas" ] || { echo "sin --skip-plugins/--skip-themes:"; echo "$malas"; return 1; }
tests/estaticos/n8n-nodos.bats:90:  [ -f "$isla" ] || skip "no está hefesto-registro al lado (HEFESTO_REGISTRO)"
tests/estaticos/n8n-nodos.bats:92:  [ -n "$c" ] || skip "la isla de esa rama de hefesto-registro todavía no define NODES_INCLUDE"
tests/estaticos/secretos.bats:50:  command -v sops >/dev/null || skip "sops no está instalado"
tests/estaticos/secretos.bats:62:  command -v sops >/dev/null || skip "sops no está instalado"
tests/estaticos/secretos.bats:113:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:121:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:129:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:155:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:165:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:174:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:184:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/n8n-dominio-quitar.bats:150:  [ -f "$a" ] && [ -f "$d" ] || skip "sin la acción coolify del host en $infra (HEFESTO_INFRA=<checkout de infra-contabo con roles/tenants_host>)"
===== bats setup/load dependencies =====
     1	# Utilidades compartidas por los tests bats.
     2	RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/../.." && pwd)"
     3	export RAIZ
     4	export LC_ALL=C
===== exact static test inventory =====
break-glass.bats
ci-n8n.bats
claves.bats
contrato-flow-clave-token.bats
contrato-flow-pago.bats
dedicado-guardas.bats
dedicado.bats
e2e-n8n-workflow.bats
errores.bats
esqueleto.bats
fixture-registro.bats
guia-2fa.bats
harness-creds-n8n.bats
harness-esperar.bats
harness-pki-permisos.bats
lease-y-eventos.bats
makefile.bats
n8n-auditoria.bats
n8n-dominio-quitar.bats
n8n-mantenimiento.bats
n8n-nodos.bats
n8n.bats
odoo-cli.bats
postgres-roles.bats
ruteo.bats
secretos.bats
seguridad.bats
sin-redirecciones.bats
verificar-tap.bats
wp-cli.bats
x-seguridad.bats
===== shell command shape checks (read-only text) =====
.superpowers/minimax/cobro-flow-r12/critica-plan.md:29:   `S=…/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
.superpowers/minimax/cobro-flow-r12/plan.md:72:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
.superpowers/minimax/cobro-flow-r12/plan.md:82:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = "$(printf "%s\n" "$o" | sed -n "s/^1\.\.//p")"'`
.superpowers/minimax/cobro-flow-r12/plan.md:94:2. `o="$(~/bin/carga-segura r12-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
.superpowers/minimax/cobro-flow-r12/plan.md:99:7. `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" && gitleaks git --redact --log-opts="b1c00c3..HEAD" . && test -z "$(git status --porcelain)" && test "$(git log --format=%B b1c00c3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
.superpowers/minimax/cobro-flow-r12/plan.md:104:S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'

exec
/bin/bash -lc "rg -n \"gitleaks git|--log-opts\" .superpowers --glob 'plan.md' --glob 'verificacion.txt' | head -80; rg -n \"function.*verificar|verificar.sh\" /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts 2>/dev/null | head -40 || true; if [ -r /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ]; then nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh | sed -n '1,230p'; fi" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
.superpowers/minimax/cobro-flow-r12/plan.md:99:7. `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" && gitleaks git --redact --log-opts="b1c00c3..HEAD" . && test -z "$(git status --porcelain)" && test "$(git log --format=%B b1c00c3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
.superpowers/minimax/cobro-flow-r10/verificacion.txt:803:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r10/plan.md:131:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r7/verificacion.txt:875:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r7/plan.md:163:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r8/verificacion.txt:799:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r4/verificacion.txt:41:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-final/plan.md:38:7. `gitleaks git --redact --log-opts="060a4dd..HEAD" .`
.superpowers/minimax/cobro-flow-r4/plan.md:124:4. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .` → código 0.
.superpowers/minimax/cobro-flow-r11/verificacion.txt:805:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r9/plan.md:141:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r8/plan.md:173:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r6/plan.md:106:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r9/verificacion.txt:799:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r5/plan.md:300:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r5/verificacion.txt:1098:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
.superpowers/minimax/cobro-flow-r11/plan.md:118:7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
.superpowers/minimax/cobro-flow-r6/verificacion.txt:778:### VERIFICAR inicio tarea=final rojo=0 cmd=gitleaks git --redact --log-opts="d5e5ced..HEAD" .
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt:28:# La skill del arquitecto (compuerta, verificar.sh, revisores) juzga la evidencia de todos: zona sensible (2-dic).
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:2:# verificar.sh: registra una verificación con su CÓDIGO DE SALIDA real.
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:9:# Uso: bash verificar.sh <slug> <tarea|final> [--rojo] '<comando>'
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:23:# verificacion.txt que escribió verificar.sh de uno editado, recortado o renombrado a mano.
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:35:error() { printf 'verificar.sh: %s\n' "$*" >&2; }
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:85:  error "uso: verificar.sh <slug> <tarea|final> [--rojo] '<comando>'"
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:151:  printf '%s verificar.sh: %s\n' "$(date -Iseconds)" "$mensaje" >> "$(dirname "$verificacion")/bloqueo.md" \
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:13:#   verificacion.txt  la evidencia del constructor (lo que escribe verificar.sh)
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:18:# verificacion.espejo), la copia que verificar.sh dejó fuera del repo. Si viene y existe,
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:33:#   1. sin ninguna marca '### VERIFICAR fin' → un solo motivo: pide verificar.sh
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:39:#   7. toda línea que parezca una marca tiene que ser una de las que emite verificar.sh
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:71:# --- Regla 1: sin el protocolo de verificar.sh no hay evidencia que contrastar ---------------
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:73:  printf "No hay verificaciones registradas con verificar.sh: corre cada comando del plan con verificar.sh <slug> <tarea> '<comando>'.\n"
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:195:# --- Regla 7: las marcas tienen que ser las que emite verificar.sh ---------------------------
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:197:# ser EXACTAMENTE una de las dos formas que escribe verificar.sh. Otra forma —un
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:199:# verificar.sh: la escribió o la editó alguien. Las líneas que el propio verificar.sh prefija
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:205:    printf "Marca no emitida por verificar.sh (línea %d): %s\n", NR, substr($0, 1, 120)
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:216:# verificar.sh.
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:226:# --- Regla 9: la evidencia tiene que coincidir con el registro de verificar.sh -----------------
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:227:# El espejo es la copia que verificar.sh dejó FUERA del repo. Si el verificacion.txt del repo no
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:234:      agregar "verificacion.txt no coincide con el registro de verificar.sh (editado, recortado, reemplazado o anexado a mano): rehaz con un slug r2 y evidencia desde cero."
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:237:    agregar "Falta el registro de verificar.sh fuera del repo: rehaz con un slug r2 y evidencia desde cero."
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:242:    error "sin espejo en $ESPEJO: la evidencia no se puede contrastar con el registro de verificar.sh (falta porque el carril empezó antes del espejo o porque alguien lo borró; ARQ_ESPEJO_OBLIGATORIO=1 lo vuelve motivo)"
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh:66:Registra cada verificación con: bash $SCRIPT_DIR/verificar.sh $slug <N|final> '<comando>'; para el test que debe fallar antes del código, añade --rojo tras la tarea. Escribe en $WORK/verificacion.txt con el código de salida real. Al cerrar cada tarea corre su verificación y no pases a la siguiente hasta verla en verde. Antes de terminar, con tarea final, corre red-team-fuzzer . y universal-pattern-detector --with-semgrep . si cambió algo que no sea documentación, y deja todo commiteado. Revisar rechaza sin llamar a ningún modelo si falta algo de esto.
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
/bin/bash -lc "git rev-parse HEAD b1c00c3 060a4dd && printf '%s\\n' '===== current branch refs =====' && git branch --show-current && git rev-parse --verify origin/feature/cobro-flow-contrato 2>/dev/null || true && printf '%s\\n' '===== relevant plan/commit files existence =====' && for p in .superpowers/minimax/cobro-flow-final/plan.md .superpowers/minimax/cobro-flow-r11/plan.md; do [ -f \""'$p" ] && echo "present $p" || echo "missing $p"; done' in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
b1c00c3fa717202b6931a3b4d124a6a96059c792
b1c00c3fa717202b6931a3b4d124a6a96059c792
060a4dd14ebf0f3e9d9f6d34859587a14d9ae9ad
===== current branch refs =====
feature/cobro-flow-contrato
b1c00c3fa717202b6931a3b4d124a6a96059c792
===== relevant plan/commit files existence =====
present .superpowers/minimax/cobro-flow-final/plan.md
present .superpowers/minimax/cobro-flow-r11/plan.md

exec
/bin/bash -lc "rg -n \"\\bdocker\\b|docker-compose|HEFESTO_REGISTRO|HEFESTO_INFRA|command -v (sops|gitleaks)\" tests/estaticos --glob '*.bats'" in /home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato
 succeeded in 0ms:
tests/estaticos/seguridad.bats:49:  esperar_ninguno "not any('docker.sock' in v for v in s.get('volumes', []))"
tests/estaticos/claves.bats:3:# a SU acción (event_type) y a SU cuerpo (huella sha256 del cuerpo crudo), como m-marca e i1. Reglas sin docker; el
tests/estaticos/dedicado.bats:2:# Prompt 16 (servidor dedicado): reglas de los workflows que se comprueban sin docker (corren en `make test`).
tests/estaticos/fixture-registro.bats:5:# HEFESTO_REGISTRO=<checkout> tests/n8n/fixture_registro.sh [ref].
tests/estaticos/fixture-registro.bats:31:@test "fixture registro: el arnés la usa por defecto y aborta por SHA256SUMS antes de llamar a docker o a migrar" {
tests/estaticos/fixture-registro.bats:32:  grep -qF 'REGISTRO="${HEFESTO_REGISTRO:-$RAIZ/tests/n8n/fixtures/hefesto-registro}"' "$RAIZ/tests/n8n/harness.sh"
tests/estaticos/fixture-registro.bats:36:  for c in docker openssl; do printf '#!/bin/sh\necho "%s $*" >>"%s"\n' "$c" "$log" >"$b/$c"; chmod +x "$b/$c"; done
tests/estaticos/fixture-registro.bats:37:  run timeout 300 env PATH="$b:$PATH" HEFESTO_REGISTRO="$f" HF_N8N_RUN="$BATS_TEST_TMPDIR/run" HF_N8N_PREFIJO=hf-n8n-orden "$RAIZ/tests/n8n/harness.sh" arriba
tests/estaticos/fixture-registro.bats:44:@test "fixture registro: el script de comparación existe, es ejecutable y exige HEFESTO_REGISTRO" {
tests/estaticos/fixture-registro.bats:46:  run env -u HEFESTO_REGISTRO "$RAIZ/tests/n8n/fixture_registro.sh"
tests/estaticos/fixture-registro.bats:57:  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
tests/estaticos/fixture-registro.bats:61:  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
tests/estaticos/fixture-registro.bats:74:  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
tests/estaticos/fixture-registro.bats:84:  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
tests/estaticos/errores.bats:4:# mensajes (Key (col)=(valor), «tipo: "valor"»). Se evalúa la expresión real del nodo «ctx» con node, sin docker.
tests/estaticos/n8n-dominio-quitar.bats:146:@test "contrato con el host real (infra-contabo al lado, HEFESTO_INFRA): toda operación coolify de los workflows está en su lista blanca" {
tests/estaticos/n8n-dominio-quitar.bats:147:  local infra="${HEFESTO_INFRA:-$RAIZ/../infra-contabo}" a d op
tests/estaticos/n8n-dominio-quitar.bats:150:  [ -f "$a" ] && [ -f "$d" ] || skip "sin la acción coolify del host en $infra (HEFESTO_INFRA=<checkout de infra-contabo con roles/tenants_host>)"
tests/estaticos/harness-pki-permisos.bats:3:# umask 077: si el directorio y los .pem no se abren antes del docker cp, en los runners de GitHub el despachador muere
tests/estaticos/harness-pki-permisos.bats:15:@test "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp" {
tests/estaticos/harness-pki-permisos.bats:20:    c="$(grep -nF "docker cp \"\$R/$d/.\"" "$H" | cut -d: -f1)"
tests/estaticos/harness-creds-n8n.bats:2:# harness.sh: las credenciales de prueba entran a n8n por stdin (docker exec -i), como hace scripts/n8n-importar.sh.
tests/estaticos/harness-creds-n8n.bats:3:# Con docker cp, el archivo conserva el uid del runner y el modo 600 (umask 077), y n8n, que corre con su propio
tests/estaticos/harness-creds-n8n.bats:10:@test "harness: las credenciales de prueba entran a n8n por stdin, no con docker cp" {
tests/estaticos/harness-creds-n8n.bats:11:  ! grep -qF 'docker cp "$R/creds.json"' "$H"
tests/estaticos/harness-creds-n8n.bats:12:  e="$(grep -nxF "  docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json' <\"\$R/creds.json\" # por stdin, como n8n-importar.sh: el archivo nace del usuario de n8n (docker cp conserva el uid del runner)" "$H" | cut -d: -f1)"
tests/estaticos/harness-creds-n8n.bats:22:@test "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n" {
tests/estaticos/harness-creds-n8n.bats:25:  cat >"$B/bin/docker" <<'EOF'
tests/estaticos/harness-creds-n8n.bats:31:  chmod +x "$B/bin/docker"
tests/estaticos/harness-creds-n8n.bats:33:  linea="$(grep -F "docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json'" "$H" || true)"
tests/estaticos/lease-y-eventos.bats:2:# Lease del ejecutor y eventos de Flow abandonados, sin docker (corren en `make test`). Las mismas consultas se ejecutan
tests/estaticos/ruteo.bats:5:# j muestrea la RAM del dedicado con su copia de métricas. Reglas sin docker; de punta a punta: tests/n8n/97_ruteo_servidor.bats.
tests/estaticos/n8n-nodos.bats:3:# isla-control/docker-compose.prod.yml) carga SOLO los tipos que usan estos workflows; si las pruebas del bundle
tests/estaticos/n8n-nodos.bats:31:    echo "hefesto-registro/isla-control/docker-compose.prod.yml (misma lista, mismo orden alfabético); sin eso el"
tests/estaticos/n8n-nodos.bats:42:    echo "Quítalos de produccion.env.example, del harness y de hefesto-registro/isla-control/docker-compose.prod.yml."
tests/estaticos/n8n-nodos.bats:89:  local isla="${HEFESTO_REGISTRO:-$RAIZ/../hefesto-registro}/isla-control/docker-compose.prod.yml"
tests/estaticos/n8n-nodos.bats:90:  [ -f "$isla" ] || skip "no está hefesto-registro al lado (HEFESTO_REGISTRO)"
tests/estaticos/contrato-flow-pago.bats:170:    'printf "%s\n" "$respuesta"' >"$bin/docker"
tests/estaticos/contrato-flow-pago.bats:171:  chmod +x "$bin/docker"
tests/estaticos/n8n-auditoria.bats:2:# Reglas de la auditoría de seguridad de los workflows de n8n (2026-10-04) que se comprueban sin docker.
tests/estaticos/dedicado-guardas.bats:6:# Corre en `make test` (sin docker); las pruebas de punta a punta están en tests/n8n/95_dedicado_guardas.bats.
tests/estaticos/harness-esperar.bats:39:  cat >"$BATS_TEST_TMPDIR/bin/docker" <<'EOF'
tests/estaticos/harness-esperar.bats:46:  chmod +x "$BATS_TEST_TMPDIR/bin/docker"
tests/estaticos/n8n-mantenimiento.bats:3:# Reglas que se comprueban sin docker; las de punta a punta están en tests/n8n/98_mantenimiento_n.bats.
tests/estaticos/wp-cli.bats:2:# Toda invocación de WP-CLI que se lanza desde el host (docker exec al sidecar wp-cli, el envoltorio WP_CLI_BIN o el argv
tests/estaticos/wp-cli.bats:7:# Los stubs de docker/wp de tests/bootstrap, tests/branding y tests/packs además rechazan una llamada sin los dos.
tests/estaticos/ci-n8n.bats:79:  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .env.HEFESTO_REGISTRO' <<<"$j")" = '${{ github.workspace }}/.origen/hefesto-registro' ]
tests/estaticos/secretos.bats:50:  command -v sops >/dev/null || skip "sops no está instalado"
tests/estaticos/secretos.bats:62:  command -v sops >/dev/null || skip "sops no está instalado"
tests/estaticos/secretos.bats:113:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:121:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:129:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:155:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:165:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:174:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/secretos.bats:184:  command -v gitleaks >/dev/null || skip "gitleaks no está instalado"
tests/estaticos/e2e-n8n-workflow.bats:2:# Workflow de GitHub Actions que corre los e2e de n8n (make test-n8n) con el docker del runner.
tests/estaticos/e2e-n8n-workflow.bats:83:assert e.get("HEFESTO_REGISTRO") == "${{ github.workspace }}/hefesto-registro", e
tests/estaticos/e2e-n8n-workflow.bats:138:@test "CI: el paso de bats sin docker dice que tests/n8n corre en e2e-n8n.yml" {
tests/estaticos/e2e-n8n-workflow.bats:181:  # Lo que corre de verdad: bats con el mismo --filter que tests/n8n/correr.sh:29 (cuenta sin ejecutar ni docker).
tests/estaticos/break-glass.bats:28:  command -v gitleaks >/dev/null || skip "gitleaks no instalado"
tests/estaticos/n8n.bats:2:# Workflows de n8n versionados (n8n/workflows): reglas que se comprueban sin docker (corren en `make test`).
tests/estaticos/n8n.bats:175:  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
tests/estaticos/n8n.bats:305:# Despachador HTTPS (stub): se prueba aquí con openssl y curl, sin docker. Es lo que fija la CA, exige certificado de

codex
No edité archivos ni ejecuté tests ni red.

1. **La verificación de alcance falla siempre.** En `plan.md:88`, el `sed` de las líneas añadidas usa `s/^\+([^+])/\1/`, que conserva solo el primer carácter después de `+`; no compara la línea completa con la transformación esperada.  
   **Corrección:** filtrar líneas `^\+[^+]` y usar `sed 's/^+//'`.

2. **El Rojo acepta errores ajenos como prueba válida.** `plan.md:74-75` considera suficiente cualquier código distinto de cero. Un archivo ausente, error de sintaxis o dependencia faltante también haría pasar `--rojo`.  
   **Corrección:** comprobar `test -f tests/estaticos/sin-negacion-muda.bats` y exigir que la salida contenga exactamente el test esperado como `not ok`.

3. **La verificación final permite skips.** `plan.md:94` solo rechaza `^not ok`; existen skips reales en `tests/estaticos/n8n-nodos.bats:90,92`, `tests/estaticos/x-seguridad.bats:49,55` y `tests/estaticos/n8n-dominio-quitar.bats:150`. Así pueden omitirse controles de seguridad y obtener código 0.  
   **Corrección:** rechazar también `# skip`, como ya hace `plan.md:82`, o declarar y verificar explícitamente esas dependencias.

4. **El contenido exacto del nuevo test no queda protegido.** `plan.md:57-68` exige contenido exacto, pero `plan.md:88` solo verifica el nombre del archivo y las 18 sustituciones. El constructor podría dejar un `sin-negacion-muda.bats` vacuo.  
   **Corrección:** añadir una comprobación `cmp`/hash del archivo nuevo contra el contenido canónico.

5. **La guarda de CI no cubre todas las formas de secreto/token.** `tests/estaticos/ci-n8n.bats:36-49` solo busca literales como `secrets.`, `token:` y `HEFESTO_READ_TOKEN`; no detecta, por ejemplo, `secrets[...]`, `github.token`, `GITHUB_TOKEN`, `GH_TOKEN` ni permisos `write`.  
   **Corrección:** añadir casos adversariales y validar referencias de credenciales y permisos semánticamente para todo workflow con `pull_request`.

6. **El plan cita un artefacto inexistente.** `plan.md:7` afirma que existe `.superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md`, pero ese archivo no está presente.  
   **Corrección:** incluirlo en el estado revisable o eliminar esa afirmación y no usarla como evidencia de sellado.

CRITICA: OBJECIONES
