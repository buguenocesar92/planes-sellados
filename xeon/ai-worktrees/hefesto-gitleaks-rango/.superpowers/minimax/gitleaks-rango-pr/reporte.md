# Reporte de construcción — gitleaks-rango-pr

Repo: `hefesto-scaffold` · Worktree: `/home/cesar/ai-worktrees/hefesto-gitleaks-rango` · Rama: `fix/gitleaks-rango-pr`
Plan: `.superpowers/minimax/gitleaks-rango-pr/plan.md` (3 tareas) — el archivo ya NO está versionado: lo retiró el
commit `43d9f41c` (T3), porque no es un entregable y ensuciaba el diff de la rama. Su copia sellada sigue en el estado
del arquitecto (`/home/cesar/.local/state/minimax-arquitecto/hefesto-gitleaks-rango-bf4034e656d6/gitleaks-rango-pr/plan.md`).
Commits: `586b847b` (T1) · `f0ba6459` (revierte la directiva SC2016, fuera de alcance) · `61c15ed` (T2) · `43d9f41c` (T3)

## Qué se implementó

**Tarea 1 — el rango del escaneo de historial.** El job `secretos` de `.github/workflows/ci.yml` corría
`gitleaks git .` sin `--log-opts`: gitleaks recorre entonces `git log --all`, y con `fetch-depth: 0` eso incluye
**todas las ramas remotas** que trajo el checkout. Un hallazgo en cualquiera de ellas rompía «Secretos (gitleaks)» en
todos los PR del repo, aunque el PR y su base estuvieran limpios.

Cambio (único del plan): `run: gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD`, más un
comentario de 4 líneas que explica por qué. `fetch-depth: 0`, el paso `gitleaks dir .`, `runs-on` y el resto del job
quedaron intactos.

Test de contrato: `tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` (el del plan, textual). Parsea
`.github/workflows/ci.yml` con `Symfony\Component\Yaml\Yaml::parseFile`, como `CiInstalaNodeParaGenerarConConsolaTest`.

**Tarea 2 — las huellas del fixture de obsidian-sync.** Los tres hallazgos `generic-api-key` que quedaban en las ramas
remotas `feature/obsidian-*` son el fixture FALSO del test de redacción de obsidian-sync (confirmado con `--redact`).
No hay nada que rotar: se registran sus huellas en `.gitleaksignore` (nuevo en la raíz) para que un escaneo con
`--all` —local o futuro— no los vuelva a marcar.

`.gitleaksignore` lleva una cabecera de comentario que dice qué es, que no son secretos reales y que se revisó el 1-dic,
y después exactamente las tres huellas, en el orden que fija el test:

```
b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289
73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289
6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282
```

Las tres huellas se sacaron del propio escaneo (`gitleaks git . -v`): coinciden carácter por carácter con las del plan.
Test de contrato: `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` (el del plan, textual) — fija la lista
exacta, así que una huella futura no se puede agregar en silencio: entra con su justificación escrita o rompe el test.

**Tarea 3 — sacar el plan versionado del diff.** El plan de planificación estaba versionado en la rama
(`.superpowers/minimax/gitleaks-rango-pr/plan.md`), pero no es un entregable: el diff autorizado son cuatro rutas y el
plan sumaba una quinta. Se lo eliminó del índice y del árbol por su ruta exacta (`git rm`), sin reescribir la historia:
ni `revert`, ni `rebase`, ni `reset`, ni `amend`. El commit `43d9f41c` contiene **solo** esa eliminación
(`1 file changed, 129 deletions(-)`, `delete mode 100644`).

El plan perdido era una copia del estado del arquitecto: la enmienda sellada sigue intacta en
`/home/cesar/.local/state/minimax-arquitecto/hefesto-gitleaks-rango-bf4034e656d6/gitleaks-rango-pr/plan.md` (idéntica,
byte a byte), así que no se perdió nada al retirarla del repositorio.

Test de aceptación: bloque de shell del plan que compara `git diff --name-only origin/develop...HEAD` con las cuatro
rutas autorizadas. En rojo salía con 1 y una quinta ruta; en verde, con 0 y `OK: diff limitado a los cuatro archivos
autorizados. No se agregó ningún archivo de test: otro test versionado habría ampliado el diff que precisamente debía
quedar limitado a cuatro rutas.

## Patrón de diseño

Ninguno, según la evaluación del arquitecto: es un flag en un paso de workflow y dos tests que siguen el estilo
existente. No se introdujo ninguna abstracción.

## La ronda del SC2016 (qué pasó y por qué el commit `f0ba6459`)

La ronda anterior añadió en el job `tests` de `ci.yml` una directiva `# shellcheck disable=SC2016` para que
`actionlint .github/workflows/ci.yml` (sin exclusiones) saliera con 0. La revisión lo marcó como **fuera de alcance**
—el plan limita el cambio al job `secretos`— y pidió restaurarlo. Así que la directiva se revirtió (`f0ba6459`) y el
plan se amplió (1-dic) para sanctionar la exclusión **solo en la verificación**:

```
actionlint -ignore 'SC2016' .github/workflows/ci.yml
```

El SC2016 es **preexistente** y lo arregla el PR #152 (`fix/ci-actionlint-sc2016`): el paso «Crear la base de
portabilidad en MariaDB» corre `php -r '…'` y shellcheck marca `$pdo` como «no se expande en comillas simples», cuando es
código PHP, no shell. Ese job no se tocó en esta rama.

## Evidencia (`.superpowers/minimax/gitleaks-rango-pr/verificacion.txt`)

| Tarea | Comando | Exit |
|---|---|---|
| 1 | `./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` (rojo, sin el flag) | 1 |
| 1 | `./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` | 0 |
| 1 | `actionlint -ignore 'SC2016' .github/workflows/ci.yml` (comando del plan tras la ampliación) | 0 |
| 1 | `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD` | 0 |
| 1 | `./vendor/bin/pint --test tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php` | 0 |
| 2 | `./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` (rojo, sin el archivo) | 1 |
| 2 | `./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` | 0 |
| 2 | `gitleaks git . --no-banner --redact --config .gitleaks.toml` (**todas** las refs, sin `--log-opts`) | 0 |
| 2 | `./vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` | 0 |
| 3 | bloque de aceptación del diff (`git diff --name-only origin/develop...HEAD` vs. las cuatro rutas), **rojo** | 1 |
| 3 | el mismo bloque, en verde | 0 |
| 3 | `git rm -- .superpowers/minimax/gitleaks-rango-pr/plan.md` + `git commit --only` (solo la eliminación) | 0 |
| 3 | `git ls-tree -r --name-only HEAD -- .superpowers/minimax/gitleaks-rango-pr/plan.md` (salida vacía: no versionado) | 0 |
| 3 | `git ls-files -- .superpowers/minimax/gitleaks-rango-pr/plan.md` (salida vacía: no versionado) | 0 |
| 3 | `test ! -e …` — **retirada** por la enmienda del arquitecto (2-dic); su código real era 1 | — |
| final | `./vendor/bin/pest …GitleaksEscaneaSoloDesdeHeadTest… …GitleaksIgnoraSoloElFixtureDeObsidianTest… …CiInstalaNodeParaGenerarConConsolaTest…` | 0 |
| final | `actionlint -ignore 'SC2016' .github/workflows/ci.yml` | 0 |
| final | `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD` | 0 |
| final | `gitleaks git . --no-banner --redact --config .gitleaks.toml` (**todas** las refs) | 0 |
| final | `./vendor/bin/pint --test` (los dos tests PHP del plan) | 0 |
| final | `git status --porcelain` (árbol limpio) | 0 |
| final | `git diff origin/develop...HEAD -- <las cuatro rutas> | wc -c` → 6203 bytes | 0 |
| final | `red-team-fuzzer .` | 0 |
| final | `universal-pattern-detector --with-semgrep .` (+ los dos tests PHP uno a uno) | 0 |
| final | no-regresión: los 6 archivos de test que leen `ci.yml` (Feature + Generador) + el nuevo | 0 |
| final | `red-team-fuzzer .` | 0 |
| final | `universal-pattern-detector --with-semgrep .` (+ los dos tests PHP uno a uno) | 0 |

Comprobaciones reales con el binario, no solo con el test:

- `gitleaks git .` **sin** `--log-opts` (1436 commits, todas las refs): **0 hallazgos** con `.gitleaksignore`; sin el
  archivo eran 3 (los mismos que el plan, con las huellas idénticas).
- `gitleaks git . --log-opts=HEAD` (509 commits): **0 hallazgos**.
- `gitleaks dir .` (árbol de trabajo): los 20 hallazgos son **todos** de `vendor/` (dependencias de terceros, que en el
  CI no existen: el job `secretos` no instala composer). `.gitleaksignore` **no** se marca a sí mismo.

La no-regresión cubre `PoliticaDeAuditoriaDeDependenciasTest`, `PuertaDeAccesibilidadCiTest`,
`CiInstalaNodeParaGenerarConConsolaTest`, `GitleaksEscaneaSoloDesdeHeadTest`,
`GitleaksIgnoraSoloElFixtureDeObsidianTest`, `Generador/CiDelNucleoTest` y `Generador/Nucleo/ExclusionesTest`:
527 assertions, 0 fallos (1 «risky» preexistente: un test sin assertions).

El rojo de la Tarea 1 es el del plan: fallaba el primer caso («falta --log-opts=HEAD») y pasaban los otros dos
(9 assertions). En verde: 12 assertions. El rojo de la Tarea 2 es «falta .gitleaksignore» (1 assertion); en verde,
4 assertions. La verificación final del plan: 25 assertions.

## Notas del entorno

- Los tests de `tests/Feature` avisan de `file_get_contents(.env): Failed to open stream`: el worktree no tiene `.env`.
  Es ruido del entorno, idéntico al del test de contrato que ya existía (`CiInstalaNodeParaGenerarConConsolaTest`),
  no del cambio.
- `universal-pattern-detector` sobre `.` informa «0 archivos analizados»: excluye `tests/` y no lee YAML. Por eso se le
  pasaron los dos tests PHP uno a uno.
- No se tocó `.gitleaks.toml`, las ramas `feature/obsidian-*`, `.githooks/pre-commit`, `runs-on`, `RUNNER_CI`, otros jobs
  ni las plantillas del generador: todo eso está en «Fuera de alcance».

## Ronda de corrección (revision-4)

La revisión 4 pidió dos cosas de la Tarea 3 y ninguna tocó el código: el código ya estaba commiteado.

**1. Registrar los dos chequeos de inexistencia, con salida vacía y código 0.** La enmienda del arquitecto (2-dic)
reescribió el paso 8: el criterio no es «el archivo no está en el disco» sino «**`plan.md` no está versionado**», que se
comprueba con dos comandos, ambos con salida vacía y código 0:

```
git ls-tree -r --name-only HEAD -- .superpowers/minimax/gitleaks-rango-pr/plan.md   → vacío, 0
git ls-files -- .superpowers/minimax/gitleaks-rango-pr/plan.md                        → vacío, 0
```

La copia local de `.superpowers/minimax/gitleaks-rango-pr/plan.md` **se queda**: está ignorada por `.gitignore` y la usa
el coordinador. Por eso el chequeo literal `test ! -e` —que sale con 1 por diseño— quedó **retirado** (marcador
`VERIFICAR-RETIRADO` en `verificacion.txt`, con su motivo) y se sustituyó por los dos comandos de arriba.

**2. Reconciliar las 189 eliminaciones esperadas con las 129 reales.** El plan v1 pedía 189 porque el plan versionado
tenía esa línea; el plan v2 (el que está sellado) ya lo corrigió a **129**, que es lo que el plan versionado tenía en
`8f8c925f`. El commit `43d9f41c` informa exactamente lo que el plan v2 espera:

```
.superpowers/minimax/gitleaks-rango-pr/plan.md | 129 -------------------------
1 file changed, 129 deletions(-)
```

(`delete mode 100644`). No se reescribió la historia: ni `revert`, ni `rebase`, ni `reset`, ni `amend`, ni `squash`.

Estado tras la ronda: el diff contra `origin/develop` sigue siendo de cuatro rutas y mide 6203 bytes; el árbol está
limpio; la regresión final (5 tests, 25 assertions), `actionlint`, los dos escaneos de gitleaks, `pint`, `red-team-fuzzer`
y `universal-pattern-detector --with-semgrep` salen con 0.

## Estado

Trabajo commiteado en local (`586b847b` + `f0ba6459` + `61c15ed` + `43d9f41c`), con la evidencia completa en
`verificacion.txt`; no queda nada sin commitear y el árbol de trabajo está limpio. El diff contra `origin/develop`
contiene exactamente las cuatro rutas autorizadas y mide 6203 bytes. **No se hizo push ni PR**: el plan no los pide y el
diff toca `.github/workflows/`, que es zona sensible (la aprobación queda provisional y necesita `confirmar`).
