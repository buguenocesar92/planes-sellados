# Plan: cobro-flow-r6 (hefesto-bundle): el guardián del locale reconoce el paso de bats con directiva de shellcheck

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** del PR #11 (pagos Flow). Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`. Base de sellado
`d5e5ced` (base histórica del PR, origin/develop cuando se abrió; hoy `origin/develop` = `060a4dd`): la revisión
cubre todo el PR, contra los planes r3, r4, r5 y este. La integración con `060a4dd` va después (ver final remoto).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en `.superpowers/minimax/cobro-flow-r6/critica-codex-20261204.md`.

## Respuesta a la crítica de Codex (4-dic)

1. Mutación fallaba por helper ausente: INCORPORADA (copia `tests/lib/comun.bash` y exige el motivo exacto).
2. `safe_dump` borraba el comentario: INCORPORADA (mutación textual con awk; se comprueba que el comentario sigue y
   que el diff quita una sola línea).
3. Base de integración: INCORPORADA. La base de SELLADO sigue siendo `d5e5ced` (es contra la que se revisa todo el PR);
   el final remoto exige además `git merge-base --is-ancestor 060a4dd HEAD`, tras el merge de `origin/develop`.
4. Ejecución real de `fixture-registro.yml` en develop: RECHAZADA como evidencia previa al merge, porque ese workflow
   solo corre en push a develop/main (decisión del coordinador). Antes del merge la reemplaza la final 9; la corrida en
   develop y el alcance de `REGISTRO_READ_TOKEN` quedan para el coordinador/César después del merge (Fuera de alcance).
5. Referencia sin ruta: INCORPORADA (ruta exacta arriba).

Segunda pasada (la primera quedó en `critica-codex-20261204-pasada1.md`; esta en `critica-codex-20261204.md`):
1. `\$` en awk: no aplica (dentro de comillas dobles bash lo convierte en `$` antes de awk), pero se reemplazó por
   `sed "/name: Tests bats/,/run:/{/LC_ALL: C/d}"`, sin anclas, para quitar la ambigüedad.
2. Rojo por fallo de infraestructura: INCORPORADA (exige bats=1, el único `not ok` y el motivo exacto).
3. Verde con `# skip`: INCORPORADA.
4. Casos sintéticos de `primera`: RECHAZADA por desproporcionada; la mutación (3) y el control exacto del parche (4)
   prueban el comportamiento y que el predicado es exactamente el especificado.
5. Alcance dentro del test: INCORPORADA (líneas exactas del parche en la verificación 4).
6. Rótulo de la base: INCORPORADA (cabecera).
7 y 8. Corrida en develop y alcance de `REGISTRO_READ_TOKEN`: RECHAZADAS como en la primera pasada (solo existen
   después del merge o son provisión de César; quedan para el coordinador/César).

## Datos de cliente: no

## Diagnóstico

- La final 2 de r5 (todos los bats estáticos) dio un solo fallo, `not ok 286` de `tests/estaticos/makefile.bats:55-73`:
  «se esperaba un único paso de bats». Las otras 9 finales de r5 dieron 0.
- Causa: en r3 (`4634508`) el paso «Tests bats» del job `pruebas` de `.github/workflows/ci.yml:46-53` pasó de
  `run: bats --recursive …` a un bloque cuya primera línea es `# shellcheck disable=SC2046,SC2010` (para actionlint). El
  predicado del guardián (`makefile.bats:69`, `r.startswith("bats ")`) mira el texto crudo del `run` y ya no lo encuentra.
  r3 había sacado `makefile.bats` de sus verificaciones porque llama a `make lint`; por eso no se vio.
- El comportamiento que el guardián protege (lint en C.UTF-8, bats en C, un único paso de cada uno) sigue igual: el
  defecto está en el predicado, que confunde una directiva de shellcheck con el comando.
- Corrección: el predicado del paso de bats mira la primera línea del `run` que no esté vacía ni sea comentario. Se
  conserva todo lo demás del test (un único paso, env por paso, LANG/LC_ALL). No se toca `ci.yml`.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un predicado de un test.

## Restricciones del constructor (obligatorias)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Edita SOLO `tests/estaticos/makefile.bats`, y dentro de él SOLO el test «CI: lint corre en C.UTF-8 y bats en C (bats
  no halla tests con nombres no ASCII bajo UTF-8)».
- No corras `carga-segura`, `make lint`, Docker, red, push, PR, merge ni tags. Prohibido `gh pr merge`, ni merge/push a
  develop o main. Prohibido `git stash`, `reset`, `rebase`, `commit --amend`, `pkill`, `CARGA_MAX_*`,
  `SKIP_PREPUSH_TESTS`, saltar hooks o cambiar `core.hooksPath`.
- Commit con `git -c core.fsmonitor=false commit --only -- tests/estaticos/makefile.bats`, en español, sin atribución a IA.
- `verificacion.txt` solo lo anexa `verificar.sh`. Todo comando con
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: el predicado del paso de bats ignora comentarios y líneas vacías

Archivo: `tests/estaticos/makefile.bats`, test de `:55`. Cambio exacto dentro del script de Python:

- Agregar, antes de `def unico`, la función:
  ```python
  def primera(r):
      for l in r.splitlines():
          l = l.strip()
          if l and not l.startswith("#"):
              return l
      return ""
  ```
- Cambiar `bats = unico(lambda r: r.startswith("bats "), "bats")` por
  `bats = unico(lambda r: primera(r).startswith("bats "), "bats")`.
- Nada más cambia (el predicado de lint `"make lint" in r` queda igual).

Verificación (en orden):
1. Rojo, antes de editar: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 --rojo 'o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)"; r=$?; printf "%s\n" "$o"; if [ $r = 1 ] && [ "$(printf "%s\n" "$o" | grep -c "^not ok 1 CI: lint corre en C.UTF-8 y bats en C")" = 1 ] && printf "%s\n" "$o" | grep -q "se esperaba un único paso de bats"; then exit 1; else exit 0; fi'` → código 1 SOLO si bats sale 1 con ese único `not ok` y el motivo exacto (un fallo de infraestructura da 0 y el `--rojo` no se cumple).
2. Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" tests/estaticos/makefile.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 1 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'` → código 0.
3. El guardián sigue detectando lo que debe (mutación en copia temporal, sin tocar el repo): con un `ci.yml` copiado
   donde el paso de bats pierde `LC_ALL: C`, el test falla:
   La mutación es TEXTUAL (conserva el comentario inicial del `run` y las líneas vacías) y quita solo la primera
   línea `LC_ALL: C` que sigue al paso «Tests bats»; copia también el helper `tests/lib/comun.bash` que el test carga,
   y exige el motivo exacto del fallo:
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'd="$(mktemp -d)"; mkdir -p "$d/.github/workflows" "$d/tests/estaticos" "$d/tests/lib"; cp tests/estaticos/makefile.bats "$d/tests/estaticos/"; cp tests/lib/comun.bash "$d/tests/lib/"; sed "/name: Tests bats/,/run:/{/LC_ALL: C/d}" .github/workflows/ci.yml > "$d/.github/workflows/ci.yml"; test "$(diff .github/workflows/ci.yml "$d/.github/workflows/ci.yml" | grep -c "^< ")" = 1 && grep -q "# shellcheck disable" "$d/.github/workflows/ci.yml" && o="$(env LC_ALL=C bats -f "CI: lint corre en C.UTF-8 y bats en C" "$d/tests/estaticos/makefile.bats")"; r=$?; printf "%s\n" "$o"; rm -rf "$d"; test $r -ne 0 && printf "%s\n" "$o" | grep -q "falta env LANG/LC_ALL=C en el paso de bats"'` → código 0.
4. Alcance, después del commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 1 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/makefile.bats && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "7\t1")" && test "$(git rev-list --count a6e9a88..HEAD)" = 1 && test -z "$(git status --porcelain)" && d="$(git diff -U0 HEAD~1 HEAD | grep -E "^[-+][^-+]")" && test "$(printf "%s\n" "$d" | grep -c "^-")" = 1 && printf "%s\n" "$d" | grep -qxF -e "-bats = unico(lambda r: r.startswith(\"bats \"), \"bats\")" && printf "%s\n" "$d" | grep -qxF "+bats = unico(lambda r: primera(r).startswith(\"bats \"), \"bats\")" && printf "%s\n" "$d" | grep -qxF "+def primera(r):" && printf "%s\n" "$d" | grep -qF "if l and not l.startswith(\"#\"):"'` → código 0
   (el parche es exactamente la función `primera` y el predicado nuevo; la única línea quitada es el predicado viejo).

Commit: `test(ci): el guardián del locale reconoce el paso de bats aunque empiece con una directiva de shellcheck`, con el porqué.

## Verificación final

Las registra el **ARQUITECTO** desde un shell de fondo SIN tope de tiempo, de a una, cada una
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 final '<cmd>'` → código 0:
1. `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"` (si falla, es bloqueo, nunca verde).
2. `o="$(~/bin/carga-segura r6-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r6-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r6-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r6-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
9. `d="$(mktemp -d)"; GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo clone Hefesto-spa/hefesto-registro "$d/r" -- -q && HEFESTO_REGISTRO="$d/r" tests/n8n/fixture_registro.sh; r=$?; rm -rf "$d"; exit $r`
10. `export GH_TOKEN="$(gh auth token --user buguenocesar92)"; e=repos/Hefesto-spa/hefesto-bundle/environments/e2e-n8n; test "$(gh api $e -q .deployment_branch_policy.custom_branch_policies)" = true && test "$(gh api $e/deployment-branch-policies -q ".branch_policies[].name" | LC_ALL=C sort | tr "\n" " ")" = "develop main " && test "$(gh api $e/secrets -q ".secrets[].name" | grep -cx REGISTRO_READ_TOKEN)" = 1`

Remoto (lo registra el ARQUITECTO tras integrar `origin/develop` con merge sin rebase y hacer push), con `GH_TOKEN` en línea:

```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r6 final 'git merge-base --is-ancestor 060a4dd HEAD && gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Todo lo demás de r3, r4 y r5 (ya construido; sus riesgos y decisiones escaladas siguen igual).
- La integración con `origin/develop` (`060a4dd`): la hace el arquitecto con merge sin rebase antes del push.
- La corrida de `fixture-registro.yml` en develop tras el merge y el alcance real de `REGISTRO_READ_TOKEN`: los
  comprueba el coordinador/César después del merge.

PLAN_LISTO
