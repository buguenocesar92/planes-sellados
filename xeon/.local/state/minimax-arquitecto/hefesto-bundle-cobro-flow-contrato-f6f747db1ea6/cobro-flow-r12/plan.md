# Plan: cobro-flow-r12 (hefesto-bundle): las negaciones de los bats del PR #16 hacen fallar el test

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** (tests de los workflows con token y del arnés de pagos
Flow). Rama `feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`,
HEAD y base de sellado `b1c00c3fa717202b6931a3b4d124a6a96059c792` (PR #16 a develop).

## Crítica del plan: primero Opus (`sellar`, 4 objeciones, incorporadas); después Codex por la directiva de César del 4-dic (crítica y revisión rotan Codex → agy → Copilot → Claude). Su veredicto literal queda en `.superpowers/minimax/cobro-flow-r12/critica-codex-20261204.md`. Se sella con ARQ_CRITICA_PLAN=0 por la excepción vigente: crítica registrada y objeciones incorporadas.

## Respuesta a la crítica de Codex (6 puntos)

1. Falso positivo: `sed -nE "s/^\+([^+])/\1/p"` reemplaza solo el prefijo `+X` por `X` y conserva el resto de la línea, así que compara la línea completa. Se mantiene.
2. Incorporada: el Rojo exige que el archivo exista y que la salida tenga exactamente `not ok 1 los bats del PR #16 no usan negaciones mudas`.
3. Incorporada en parte: el Verde de la Tarea 1 ya rechaza `# skip` en los 5 archivos tocados. Los skips de la suite completa (`n8n-nodos.bats:90,92`, `x-seguridad.bats:49,55`, `n8n-dominio-quitar.bats:150`) son previos al PR y dependen del entorno; quedan fuera de alcance, y la final 2 deja su número a la vista.
4. Incorporada: el Alcance compara el sha256 del test nuevo con el del contenido canónico de este plan.
5. Fuera de alcance: ampliar la guarda de credenciales de `ci-n8n.bats` (`secrets[...]`, `github.token`, `GITHUB_TOKEN`, `GH_TOKEN`, permisos `write`) es otra mejora, anotada para un slug propio. Este plan solo hace que las guardas existentes fallen.
6. Incorporada: el veredicto queda en `critica-codex-20261204.md`.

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

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido: zona sensible, y el lanzador de entorno mínimo todavía no existe (corrección de César del 4-dic). Revisa Opus.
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

Rojo, antes de tocar las 18 líneas (el comando interno sale 1 solo si el archivo existe y el test esperado cae):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 --rojo 'test -f tests/estaticos/sin-negacion-muda.bats || exit 0; o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats)"; printf "%s\n" "$o"; ! printf "%s\n" "$o" | grep -qx "not ok 1 los bats del PR #16 no usan negaciones mudas"'`

Implementación: en cada una de las 18 líneas del diagnóstico, `<sangría>! X` queda como
`<sangría>if X; then false; fi`. Por ejemplo, `  ! grep -qF '| tee' <<<"$r"` queda
`  if grep -qF '| tee' <<<"$r"; then false; fi`.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = "$(printf "%s\n" "$o" | sed -n "s/^1\.\.//p")"'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/sin-negacion-muda.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "test: las negaciones de los bats del PR fallan de verdad bajo set -e" "Bajo el set -e de bats, una línea ! cmd que no es la última del test nunca falla, así que 16 aserciones del PR (entre ellas las guardas del token en los workflows y del secreto en el log del arnés) eran mudas; las 2 que cierran su test se uniforman con la misma forma. Ahora las 18 niegan con if cmd; then false; fi, y un test estático impide que vuelvan." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/estaticos/sin-negacion-muda.bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'test "$(git rev-list --count b1c00c3..HEAD)" = 1 && test "$(sha256sum tests/estaticos/sin-negacion-muda.bats | cut -d" " -f1)" = 07e7644b8ee8874f4288aef39ea4e61028007e428ddca2bb1d3f7ca8b3165752 && test "$(git log -1 --format=%s)" = "test: las negaciones de los bats del PR fallan de verdad bajo set -e" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/sin-negacion-muda.bats " && d="$(git diff -U0 HEAD~1 HEAD -- tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)" && test "$(printf "%s\n" "$d" | grep -cE "^-[^-]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[^+]")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^-[[:space:]]*! ")" = 18 && test "$(printf "%s\n" "$d" | grep -cE "^\+[[:space:]]*if .*; then false; fi$")" = 18 && test "$(printf "%s\n" "$d" | sed -nE "s/^-([[:space:]]*)! (.*)$/\1if \2; then false; fi/p")" = "$(printf "%s\n" "$d" | sed -nE "s/^\+([^+])/\1/p")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Cada `<cmd>` va envuelto en `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r12 final '<cmd>'`, de a uno y en orden; la salida esperada es 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r12-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok" && printf "skips: %s\n" "$(printf "%s\n" "$o" | grep -c "# skip")"`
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
- Ampliar la guarda de credenciales de `ci-n8n.bats` (crítica de Codex, punto 5) y los skips previos de la suite.
- Cualquier otro cambio.

PLAN_LISTO
