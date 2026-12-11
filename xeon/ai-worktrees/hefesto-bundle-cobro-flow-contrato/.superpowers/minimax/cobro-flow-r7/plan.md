# Plan: cobro-flow-r7 (hefesto-bundle): integra origin/develop (060a4dd) en feature/cobro-flow-contrato

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** con secreto y **pagos** (Flow). Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, HEAD `887501b`.
Base de sellado `d5e5ced` (base histórica; la revisión cubre r3–r7). `origin/develop` = `060a4dd`, merge-base `78d2dd9`.

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en .superpowers/minimax/cobro-flow-r7/critica-codex-20261204.md.

## Respuesta a la crítica de Codex (4-dic)

Una sola pasada (veredicto `CRITICA: OBJECIONES`, 7 puntos):
1. Archivo de crítica ausente y respuesta pendiente: INCORPORADA (crítica literal guardada; esta sección).
2. Referencias de línea obsoletas en comentarios de `95_contrato_flow.bats`/`contrato_flow.bash` (verificado: «Aplicar
   pago» está en `:310`, no `:209`): RECHAZADA aquí; son comentarios sin efecto en el comportamiento y este plan es
   una integración. Queda anotada para un carril aparte.
3. Checkout del job `pruebas` (`ci.yml:16-17`, corre en `pull_request`) sin `persist-credentials: false`: INCORPORADA
   en la Tarea 1 (cambio de dos líneas y aserción para todo checkout de un workflow con `pull_request`).
4. `make test` (`Makefile:22-23`) excluye solo `tests/n8n` y corre `tests/n8n-pendientes` (docker): INCORPORADA en la
   Tarea 1 (mismo criterio que el CI, con aserción).
5. La final 2 no rechaza skips: RECHAZADA. Los skips son de herramientas del entorno (`sops` en `secretos.bats:50,62`,
   el archivo del host en `x-seguridad.bats:49`), no de esta rama; mismo criterio que r5 y r6. El CI remoto instala
   gitleaks y corre esos tests.
6. `-F <archivo temporal>` no ejecutable: INCORPORADA (comando literal con `mktemp`).
7. Asuntos y cuerpo de los commits sin verificar: INCORPORADA (alcance de cada tarea compara el asunto literal y una
   frase del cuerpo del merge).

## Datos de cliente: no

## Diagnóstico (verificado en HEAD 887501b)

- **PR #11 ya está MERGED** (`gh pr view 11`: `mergedAt 2026-12-04T04:02:48Z`, head `78d2dd9`, en develop como
  `eea1d92`). Los commits r3–r6 (`78d2dd9..887501b`) no están en develop y PR #11 ya no los puede recibir: hace falta un
  PR nuevo de `feature/cobro-flow-contrato` a `develop` (lo abre el coordinador/César, no este plan).
- `git merge-tree --write-tree HEAD origin/develop` (árbol `6911299`): único conflicto en `.github/workflows/ci.yml`,
  paso «Tests bats» del job `pruebas` (HEAD: `run: |` + `# shellcheck disable=SC2046,SC2010` + `ls -d tests/* | grep -vE`;
  develop: `shell: bash -O extglob -eo pipefail {0}` + `run: bats --recursive tests/!(n8n)` y nombre con `e2e-n8n.yml`).
- Fuera de ci.yml, el árbol fusionado difiere de HEAD solo en dos archivos nuevos de develop:
  `.github/workflows/e2e-n8n.yml` y `tests/estaticos/e2e-n8n-workflow.bats`. `tests/n8n/95_contrato_flow.bats`,
  `contrato_flow.bash` y `stub/stub.py` quedan con el blob de HEAD; `95_contrato_flow_hallazgos.bats` queda ausente
  (lo quitó `7c6cb34`). Nada de r3–r6 se pierde.
- Corrido `e2e-n8n-workflow.bats` de develop sobre el árbol de HEAD (copia en scratchpad): 12 ok y 3 `not ok`:
  `:138` (ningún `run` empieza con `bats `: el nuestro empieza con el comentario de shellcheck), `:186` (exige el run
  exacto `bats --recursive tests/!(n8n)`) y `:203` aislamiento: `fixture-registro.yml:fixture-registro-origen: push
  fuera de main {'branches': ['develop', 'main']}`.
- `tests/estaticos/ci-n8n.bats:54-60` fija `push` a `develop,main` y `:93-95` el patrón `ls | grep`.
- `tests/!(n8n)` de develop incluiría `tests/n8n-pendientes` (docker): hay que excluir ambos. Verificado:
  `bash -O extglob -c 'printf "%s\n" tests/!(n8n|n8n-pendientes)'` da los 11 directorios sin docker y shellcheck 0.11
  acepta la sintaxis (sale 0). `makefile.bats` (r6, `primera(r)`) sigue reconociendo un run de una línea `bats …`.
- `Makefile:22-23` (`make test`, «sin docker») excluye solo `tests/n8n` e incluye `tests/n8n-pendientes`; el checkout
  del job `pruebas` (`ci.yml:16-17`, corre en `pull_request`) no declara `persist-credentials: false` (crítica de Codex).
- Decisión: nuestros archivos y tests se alinean a la política de develop (fixture solo a mano y en push a main, como
  `e2e-n8n.yml` tras #15). El único cambio a un test de develop es sumar `n8n-pendientes` al patrón (2 líneas), sin
  quitar ninguna exigencia.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es configuración de CI y una integración de ramas.

## Restricciones del constructor (obligatorias)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Sin red: nada de `git fetch`/`pull`; se fusiona el SHA local `060a4dd`. Sin push, PR, tags, `gh pr merge`, ni
  merge/push a develop o main. Prohibido `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`,
  `merge --abort` salvo que la Tarea 2 falle antes del commit (entonces se reporta y se para), `pkill`,
  `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`, `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint`, y editar
  la skill o sus scripts.
- Solo se tocan los archivos listados en cada tarea. Los bats corren con `env LC_ALL=C`. Los nombres de test del plan
  son literales.
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: bats sin docker excluye tests/n8n y tests/n8n-pendientes (CI con extglob y make test); checkout de PR sin credenciales; fixture solo a mano o en push a main

Archivos: `tests/estaticos/ci-n8n.bats`, `.github/workflows/ci.yml`, `.github/workflows/fixture-registro.yml`, `Makefile`.

Tests primero (`ci-n8n.bats`):
0. Test de `:36` (mismo nombre): dentro del `if` de `:44-48`, después de `:47`, una línea:
   `      jq -e 'all(.jobs[].steps[]? | select((.uses // "") | startswith("actions/checkout@")); .with["persist-credentials"] == false)' <<<"$j" >/dev/null`
1. Test de `:54`: renombrar a `ci n8n: la fixture se compara con el origen solo a mano o en push a main, bajo el environment e2e-n8n`
   y cambiar `:60` por `  [ "$(jq -c '.on.push' <<<"$j")" = '{"branches":["main"]}' ]`. Nada más del test cambia.
2. Test de `:93` (mismo nombre): el cuerpo pasa a ser exactamente:
   ```bash
     j="$(yq_py "$CI")"
     s="$(jq -c '[.jobs.pruebas.steps[] | select((.run // "") | startswith("bats "))]' <<<"$j")"
     [ "$(jq length <<<"$s")" = 1 ]
     [ "$(jq -r '.[0].run | rtrimstr("\n")' <<<"$s")" = 'bats --recursive tests/!(n8n|n8n-pendientes)' ]
     [ "$(jq -r '.[0].shell' <<<"$s")" = 'bash -O extglob -eo pipefail {0}' ]
     [[ "$(jq -r '.[0].name' <<<"$s")" == *e2e-n8n.yml* ]]
     ! grep -qF 'ls -d tests' "$CI"
     run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n|n8n-pendientes)' _ "$RAIZ"
     [ "$status" -eq 0 ]
     [[ "$output" == *tests/estaticos* ]]
     [[ "$output" != *tests/n8n* ]]
     grep -qF 'bats --recursive $(filter-out tests/n8n tests/n8n-pendientes,$(wildcard tests/*))' "$RAIZ/Makefile"
   ```

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: el job sin servicios externos sigue excluyendo los bats con Docker (tests/n8n y tests/n8n-pendientes)|ci n8n: la fixture se compara con el origen solo a mano o en push a main, bajo el environment e2e-n8n|ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos|"'`

Implementación:
- `ci.yml`, paso del job `pruebas` (`:46-53`), queda exactamente (el comentario del locale y el `env` no cambian):
  ```yaml
        - name: Tests bats (todo tests/ menos tests/n8n y tests/n8n-pendientes, que usan docker y corren en e2e-n8n.yml y n8n-pendientes.yml)
          # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8 (unknown test name).
          env:
            LANG: C
            LC_ALL: C
          # extglob: tests/!(n8n|n8n-pendientes) es todo tests/ menos los dos directorios con docker, sin `ls | grep` (SC2010/SC2046 en actionlint).
          shell: bash -O extglob -eo pipefail {0}
          run: bats --recursive tests/!(n8n|n8n-pendientes)
  ```
- `ci.yml`, paso «Clonar el repositorio» del job `pruebas` (`:16-17`): agregar debajo de `uses:` las dos líneas
  `        with:` y `          persist-credentials: false`. Nada más en ese paso.
- `fixture-registro.yml:6`: `branches: [develop, main]` → `branches: [main]`. Nada más.
- `Makefile:22-23`: `(todo tests/ menos tests/n8n)` → `(todo tests/ menos tests/n8n y tests/n8n-pendientes)` y
  `$(filter-out tests/n8n,$(wildcard tests/*))` → `$(filter-out tests/n8n tests/n8n-pendientes,$(wildcard tests/*))`.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && printf "%s\n" "$o" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint'`
2. Tras el commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 1 'test "$(git rev-list --count 887501b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: bats sin docker excluye tests/n8n y tests/n8n-pendientes, el checkout de PR no guarda credenciales y la fixture del registro corre solo a mano o en push a main" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/fixture-registro.yml Makefile tests/estaticos/ci-n8n.bats " && test "$(git diff --numstat HEAD~1 HEAD -- .github/workflows/fixture-registro.yml | cut -f1,2)" = "$(printf "1\t1")" && test "$(git diff --numstat HEAD~1 HEAD -- Makefile | cut -f1,2)" = "$(printf "2\t2")" && test "$(git diff --numstat HEAD~1 HEAD -- .github/workflows/ci.yml | cut -f1,2)" = "$(printf "6\t4")" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+          persist-credentials: false" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+        run: bats --recursive tests/!(n8n|n8n-pendientes)" && git diff -U0 HEAD~1 HEAD -- .github/workflows/ci.yml | grep -qxF "+        shell: bash -O extglob -eo pipefail {0}" && test -z "$(git status --porcelain)"'`

Commit (`git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml .github/workflows/fixture-registro.yml Makefile tests/estaticos/ci-n8n.bats`), asunto literal:
`ci: bats sin docker excluye tests/n8n y tests/n8n-pendientes, el checkout de PR no guarda credenciales y la fixture del registro corre solo a mano o en push a main`, con el porqué en el cuerpo (alinear con la política de develop: #15 y `e2e-n8n-workflow.bats`).

## Tarea 2: merge sin rebase de origin/develop (060a4dd)

Archivos: merge de `060a4dd`; `.github/workflows/ci.yml` (conflicto, se queda la versión de la Tarea 1);
`tests/estaticos/e2e-n8n-workflow.bats` (de develop, solo `:193` y `:197`).

Pasos:
1. `git -c core.fsmonitor=false merge --no-ff --no-commit 060a4dd` (sale ≠0 por el conflicto: esperado).
2. `git checkout --ours -- .github/workflows/ci.yml && git add -- .github/workflows/ci.yml` (la versión de la Tarea 1
   ya trae extglob con ambos directorios y el nombre con `e2e-n8n.yml`). `git ls-files -u` debe quedar vacío.

Rojo (con el merge en curso, antes de tocar el test): `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 --rojo 'test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" || exit 0; o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)|"'`

Implementación: en `tests/estaticos/e2e-n8n-workflow.bats`, solo estas dos líneas (nombre del test igual):
- `:193` `assert s["run"].strip() == "bats --recursive tests/!(n8n)", s["run"]` →
  `assert s["run"].strip() == "bats --recursive tests/!(n8n|n8n-pendientes)", s["run"]`
- `:197` `run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n)' _ "$RAIZ"` →
  `run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n|n8n-pendientes)' _ "$RAIZ"`
Luego `git add -- tests/estaticos/e2e-n8n-workflow.bats`.

Verde, con el merge en curso: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 'test "$(git rev-parse -q --verify MERGE_HEAD)" = "$(git rev-parse 060a4dd)" && test -z "$(git ls-files -u)" && o="$(env LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)" && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && actionlint'`

Commit del merge (hooks normales), en una sola invocación de shell, literal:
`m="$(mktemp)"; printf '%s\n\n%s\n' "merge: integra origin/develop (060a4dd) en feature/cobro-flow-contrato" "El conflicto de ci.yml se resuelve con extglob excluyendo tests/n8n y tests/n8n-pendientes; el test de develop suma n8n-pendientes al patrón sin quitar exigencias." >"$m"; git -c core.fsmonitor=false commit -F "$m"; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 2 'test "$(git log -1 --format=%s)" = "merge: integra origin/develop (060a4dd) en feature/cobro-flow-contrato" && git log -1 --format=%b | grep -qF "el test de develop suma n8n-pendientes al patrón sin quitar exigencias" && test "$(git rev-parse HEAD^2)" = "$(git rev-parse 060a4dd)" && test "$(git rev-list --count 887501b..HEAD^1)" = 1 && test "$(git diff --name-only HEAD^1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/e2e-n8n.yml tests/estaticos/e2e-n8n-workflow.bats " && git diff --quiet HEAD^2 HEAD -- .github/workflows/e2e-n8n.yml && test "$(git diff --numstat HEAD^2 HEAD -- tests/estaticos/e2e-n8n-workflow.bats | cut -f1,2)" = "$(printf "2\t2")" && test "$(git diff -U0 HEAD^2 HEAD -- tests/estaticos/e2e-n8n-workflow.bats | grep -c "^+.*tests/!(n8n|n8n-pendientes)")" = 2 && git diff --quiet 887501b HEAD -- . ":!.github/workflows/ci.yml" ":!.github/workflows/fixture-registro.yml" ":!Makefile" ":!tests/estaticos/ci-n8n.bats" ":!.github/workflows/e2e-n8n.yml" ":!tests/estaticos/e2e-n8n-workflow.bats" && ! git cat-file -e HEAD:tests/n8n/95_contrato_flow_hallazgos.bats 2>/dev/null && ! git grep -nE "^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)" HEAD -- .github tests && test -z "$(git status --porcelain)"'`
(merge de dos padres exactos; respecto de la Tarea 1 solo entran los dos archivos nuevos de develop; `e2e-n8n.yml` es
el de develop; el test de develop cambia solo las dos líneas; todo lo demás de r3–r6 queda idéntico a `887501b`).

## Verificación final

Las registra el **ARQUITECTO** desde un shell de fondo SIN tope de tiempo (las de `carga-segura` esperan cupo; no se
cortan), de a una y en orden, cada una
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r7-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r7-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r7-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r7-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
9. `d="$(mktemp -d)"; GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo clone Hefesto-spa/hefesto-registro "$d/r" -- -q && HEFESTO_REGISTRO="$d/r" tests/n8n/fixture_registro.sh; r=$?; rm -rf "$d"; exit $r`
10. `export GH_TOKEN="$(gh auth token --user buguenocesar92)"; e=repos/Hefesto-spa/hefesto-bundle/environments/e2e-n8n; test "$(gh api $e -q .deployment_branch_policy.custom_branch_policies)" = true && test "$(gh api $e/deployment-branch-policies -q ".branch_policies[].name" | LC_ALL=C sort | tr "\n" " ")" = "develop main " && test "$(gh api $e/secrets -q ".secrets[].name" | grep -cx REGISTRO_READ_TOKEN)" = 1`

Remoto (lo registra el ARQUITECTO después de que el coordinador haga push y abra el PR nuevo a develop; PR #11 está
fusionado y no sirve). El PR se resuelve por rama y debe ser exactamente uno abierto, con base develop; nombres de jobs
de `ci.yml` sin cambios en develop:

```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r7 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && gh pr checks "$n" -R $R --watch --interval 300 && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Abrir el PR nuevo (PR #11 ya fusionado en `78d2dd9`), push y merge: coordinador/César.
- La política de ramas del environment `e2e-n8n` (develop y main): no se cambia. No choca con «solo push a main»:
  develop sigue permitido para `workflow_dispatch` a mano. Anotado para César: la fixture deja de compararse sola en
  cada push a develop; solo en push a main o a mano.
- Todo lo demás de r3–r6, Dependabot, la carrera de `tests/n8n-pendientes` y el alcance real de `REGISTRO_READ_TOKEN`.
- El resto de `e2e-n8n.yml` y `e2e-n8n-workflow.bats` (vienen revisados en #13/#15).
- Las referencias de línea obsoletas en comentarios de `tests/n8n/95_contrato_flow.bats` y `contrato_flow.bash`
  (crítica 2): carril aparte.

PLAN_LISTO
