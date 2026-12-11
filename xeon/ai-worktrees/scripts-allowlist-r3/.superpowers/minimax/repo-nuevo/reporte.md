# `repo-nuevo` — repo privado listo para el CI del Xeon

Rama `feature/repo-nuevo` (worktree `~/ai-worktrees/scripts-repo-nuevo`, desde `origin/main`).

## Qué quedó

| Archivo | Qué hace |
|---|---|
| `repo-nuevo` (raíz, 755) | Crea un repo **privado** en la cuenta indicada, con `develop` como rama por defecto, `RUNNER_CI=xeon` y la allowlist del operador vacía. No borra nada, no empuja a ninguna rama, no llama a `git` ni a `gh auth switch`. `--dry-run` imprime los 8 pasos sin tocar GitHub. |
| `tests/repo-nuevo.bats` | 50 tests: contrato de argumentos, variables, plantilla, allowlist, dry-run, los 8 pasos y cada modo de fallo. |
| `tests/repo-nuevo-ayudante.bash` | Stubs de `gh`, `sleep` y `git` (sin red ni GitHub real) + helpers. |
| `.superpowers/minimax/repo-nuevo/linea-base-rojos.txt` | Los 3 rojos preexistentes de la suite del repo, medidos antes de tocar nada. |

Códigos de salida: `0` listo · `1` fallo · `2` uso o dato inválido · `3` el repo ya existe ·
`4` GitHub no registró los workflows a tiempo · `5` ya existe la allowlist del operador.

## Verificación (todo con `verificar.sh`, códigos reales en `verificacion.txt`)

| Tarea | Rojo | Verde |
|---|---|---|
| 1 · esqueleto, validación y dry-run | exit≠0 (el script no existía) | exit 0 |
| 2 · token por cuenta, repo privado, develop por defecto | exit≠0 | exit 0 |
| 3 · RUNNER_CI=xeon y allowlist del operador | exit≠0 | exit 0 |
| 4 · plantilla a develop y registro de workflows | exit≠0 | exit 0 |
| final · suite completa + shellcheck + escáneres | — | exit 0 |

La suite completa del repo (`bats tests/`) deja **exactamente** los 3 rojos de la línea base (el
`diff` contra `linea-base-rojos.txt` sale limpio), `shellcheck -x` no dice nada, `red-team-fuzzer .`
da 0 hallazgos sobre los 8 archivos del diff y `universal-pattern-detector --with-semgrep .` da 0
(eso solo analiza `.php/.ts/.js/.jsx/.tsx/.py/.go/.rs`: los `.sh` no entran en su alcance).

## Desviación del plan (documentada)

Tres tests del plan comparaban `$output` **después** de un `run !` de bats. Bats sobrescribe `$output`
en cada `run`, así que esas comprobaciones veían la salida del `grep` y no la del script: tal como
estaban escritas no podían pasar con ninguna implementación. Se guardó la salida del script antes de
los `run !` (el patrón de `tests/drive-reporter.bats`): `allowlist vacía…`, `sin plantilla…` y
`con plantilla: sube cada workflow…`.

## Fuera de alcance (no se hizo, por diseño)

No se ejecutó nada contra GitHub real · no se tocó `CI_REPOS` (el script solo avisa por stdout) · no se
tocó `strix-guard/repos.txt` ni se inventó una plantilla de workflows · no se instaló el script en el
PATH · no se corrigieron los 3 rojos preexistentes ni el README de la allowlist · `muni-kit` no es una
entidad admitida.

## Pendiente para César (a mano, por diseño del script)

Agregar el repo nuevo a `CI_REPOS` en `~/Dev/scripts/ci-xeon/config.sh` (municipal) o
`~/Dev/scripts/ci-xeon-personal/config.sh` (personal). Sin eso sus jobs quedan en cola para siempre.
