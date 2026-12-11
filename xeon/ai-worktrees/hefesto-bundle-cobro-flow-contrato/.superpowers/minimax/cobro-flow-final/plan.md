# Plan: cobro-flow-final (hefesto-bundle): revisión completa del PR #16, solo evidencia

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** con contenedores y pagos Flow. Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`. Cabeza a revisar
`0572aba9245cfe8ac43a77d044ee6a4f73df390f` (r12). El arquitecto la deja en la rama antes de verificar. Base de sellado
`060a4dd14ebf0f3e9d9f6d34859587a14d9ae9ad` (la merge-base del PR con develop). Se sella con HEAD desprendido en la base
y luego se vuelve a la rama.

## Crítica del plan: Opus (`sellar`, 4-dic), 8 objeciones incorporadas abajo. Veredicto literal en `critica-plan.md`.

## Datos de cliente: no

## Diagnóstico

- Las rondas r3–r12 se revisaron por tramos. El coordinador pide una revisión que cubra el PR entero,
  `060a4dd..0572aba`: 20 commits y 47 archivos. Es la lección del PR #11.
- Este slug **no construye nada** ni agrega commits. El revisor revisa el diff completo `060a4dd..HEAD` en busca de:
  - defectos de corrección;
  - problemas de seguridad: que el token no llegue al código del PR ni a logs, que no haya `pull_request_target`, que
    los permisos sean mínimos, que los `uses:` estén fijados por SHA y que los checkouts no guarden credenciales;
  - tests que no prueban lo que dicen;
  - problemas de alcance.
- **Cobertura por casas** (decisión de César del 4-dic: lo sensible lo construye Codex y lo revisa Opus):
  - Los tramos r4–r10 y r12 los construyó Codex. El constructor de r3 es desconocido, así que se trata como MiniMax.
    Esta revisión completa de **Opus** cubre todos esos tramos.
  - El único commit construido por la casa de Opus es `b1c00c3` (r11, sonnet), y ya lo aprobó **Codex** en
    `cobro-flow-r11/revision-1.md`.
  - Así, cada commit queda revisado por una casa distinta de la suya.

## Respuesta a la crítica de Opus (8 puntos)

1. El HEAD estaba desprendido por el sellado. Ahora todo comando de verificación exige `HEAD = 0572aba…`.
2. Se agrega la comprobación de `rev-list --count = 20` y de 47 archivos (final 7).
3. El revisor es Opus, con la cobertura por casas del diagnóstico. Copilot no tiene cuota mensual (402) y agy está con
   429 o sin sesión.
4. Se retira la cifra de 61 tests: la prueba es que los dos jobs estén en `pass`.
5. Los nombres de los jobs quedan anclados al código (final 6).
6. Se agregan aserciones mecánicas (final 6):
   - no hay `pull_request_target`;
   - los `uses:` están fijados por SHA de 40 caracteres (9 de 9);
   - hay un `persist-credentials: false` por cada checkout.

   Los `secrets.` en jobs alcanzables por `pull_request` quedan a juicio del revisor.
7. Las 18 negaciones nuevas del PR se corrigieron en r12 (`0572aba`, con el test
   `tests/estaticos/sin-negacion-muda.bats`). Las de `tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`
   ya existían en `060a4dd` (comprobado con `git show`): son previas al PR.
8. La Tarea 1 hace `git fetch` y compara la rama remota con la cabeza.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: no hay cambio de código, es solo evidencia de revisión.

## Tarea 1: sin cambios; la cabeza local y la remota son la revisada y el árbol está limpio

No hay constructor ni commits. Verificación (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final 1 'git fetch -q origin develop feature/cobro-flow-contrato && test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && test "$(git rev-parse origin/feature/cobro-flow-contrato)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && test "$(git merge-base HEAD origin/develop)" = 060a4dd14ebf0f3e9d9f6d34859587a14d9ae9ad && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO)

Cada `<cmd>` va envuelto en `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final final '<cmd>'`, de a uno y en orden; la salida esperada es 0:
1. `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && o="$(~/bin/carga-segura final-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok" && test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && printf "skips: %s\n" "$(printf "%s\n" "$o" | grep -c "# skip")"`
3. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && ~/bin/carga-segura final-lint -- make lint ESTRICTO=1`
4. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && ~/bin/carga-segura final-rtf -- red-team-fuzzer .`
5. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && ~/bin/carga-segura final-upd -- universal-pattern-detector --with-semgrep .`
6. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && actionlint && jq empty n8n/workflows/01-flow-procesar.json && git grep -qF "name: n8n contrato Flow (contenedores)" HEAD -- .github/workflows/ci.yml && git grep -qF "name: Fixture hefesto-registro igual al origen" HEAD -- .github/workflows/fixture-registro.yml && ! git grep -q pull_request_target HEAD -- .github/workflows && test "$(git grep -hE "uses:" HEAD -- .github/workflows | wc -l)" = "$(git grep -hE "uses: [^@ ]+@[0-9a-f]{40}" HEAD -- .github/workflows | wc -l)" && for f in .github/workflows/*.yml; do test "$(grep -c "persist-credentials: false" "$f")" -ge "$(grep -c "actions/checkout" "$f")" || exit 1; done`
7. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && test "$(git rev-list --count 060a4dd..HEAD)" = 20 && test "$(git diff --name-only 060a4dd..HEAD | wc -l)" = 47 && gitleaks git --redact --log-opts="060a4dd..HEAD" .`
8. `test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 060a4dd..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto (con `GH_TOKEN` obtenido dentro del comando, nunca impreso). Salida esperada 0, con los dos jobs de `ci.yml` en `pass` y sin el check de la fixture:
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-final final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(git rev-parse HEAD)" = 0572aba9245cfe8ac43a77d044ee6a4f73df390f && test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Cualquier cambio de código. Si el revisor pide cambios, van a un slug nuevo con base en `0572aba`.
- Las negaciones previas al PR, la ampliación de la guarda de credenciales de `ci-n8n.bats` y los skips previos de la suite.

PLAN_LISTO
