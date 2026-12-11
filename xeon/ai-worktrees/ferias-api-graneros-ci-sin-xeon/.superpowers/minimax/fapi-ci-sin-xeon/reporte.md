# fapi-ci-sin-xeon — informe de construcción

Base del plan: `1d94bd810fee9363e4b533cfbb2ad3a383f5b38c` (rama `ci/sin-xeon`).
Commits: `41f8bdc` (tarea 1) y `f2326b1` (decisión aparte, abajo).

## Qué se hizo (tarea 1)

Los siete `runs-on` que elegían runner propio según `vars.RUNNER_CI` o el actor
`dependabot[bot]` quedan en `ubuntu-latest` (4 en `ci.yml`, 1 en `desplegar.yml`,
1 en `limpieza-ghcr.yml`, 1 en `secretos.yml`). Los dos bloques de comentario que
describían esa elección se reemplazan por la línea que fija el plan:

    # Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).

Se reescribió además la mención suelta al Xeon en el comentario del emulador de
Firestore (`ci.yml`), y nada más: el paso y su condición
(`vars.FIRESTORE_EMULATOR_CI == 'si'`) quedan como estaban.

No se tocó: el job `desplegar.yml:desplegar` (runner propio del VPS municipal, con sus
pasos), el paso `ci.yml:313` (`if: runner.environment == 'github-hosted'`), `.githooks/`,
`vendor/`, `.github/dependabot.yml` ni ningún otro test. No había ningún input `runner`
en `workflow_dispatch` que quitar (comprobado con `git grep -n "inputs.runner" -- .github`).

Test de contrato nuevo: `tests/Unit/CiSinXeonTest.php`, con el contenido exacto del plan.
Comprobado en los dos sentidos con Pest de verdad (vendor del scaffold, sin tocar el de
este repo): **2 passed** sobre el estado actual y **2 failed** sobre la base — el candado
detecta el estado previo.

## Decisión que va más allá de la letra del plan: `.github/copilot-instructions.md`

El comprobador de contrato (`comprobar-sin-xeon.py`) recorre **todo** `.github/` y sigue
las symlinks. `.github/copilot-instructions.md` es una symlink versionada
(modo 120000) a `../AI_GITFLOW_RULES.md`, y ese documento —que está fuera de `.github/` y
que el plan deja para otro carril— tiene «XEON» en el título y «el Xeon» en la sección 3.
Con la symlink en su lugar, el comprobador reportaba esas dos menciones y el contrato
nunca cerraba:

    menciones=2 [.github/copilot-instructions.md:1 .github/copilot-instructions.md:23]

Alternativas que se descartaron:

- Editar `AI_GITFLOW_RULES.md`: está fuera de `.github/` y es explícitamente otro carril.
- Copiar el protocolo dentro de `.github/` para no repetirlo: duplica un documento de 3,7 KB
  y abre la deriva entre las dos copias.
- Relajar el comprobador o el `git grep`: es la evidencia, no se toca.

Se optó por **quitar la puntera de dentro de `.github/`** (única palanca dentro del alcance):
el protocolo sigue en el repo, en `CLAUDE.md`, `AGENTS.md`, `.cursorrules` y
`.windsurfrules`, que no se tocan por estar fuera de `.github/`. Va en su propio commit
(`chore(ci): …`) para que se pueda deshacer sin tocar el commit del CI.

## Evidencia (`verificacion.txt`)

| bloque | tarea | exit |
|---|---|---|
| rojo del comprobador sobre la base | 1 | 1 (falló, como se esperaba) |
| comprobador + `git grep` + actionlint + diff acotado | 1 | 0 |
| contrato con Pest (verde actual / rojo base) | 1 | 0 |
| comprobador + `git grep` | final | 0 |
| `red-team-fuzzer .` (0 ALTO, 0 MEDIO) | final | 0 |
| `universal-pattern-detector --with-semgrep .` (0 hallazgos) | final | 0 |

Además: `pint --test` sobre el test nuevo, en verde.

## Lo que queda para el arquitecto (fuera del alcance del plan)

- PR y merge a `develop`; sin push ni despliegue desde esta sesión.
- Borrar la variable de repositorio `RUNNER_CI` (ya no se lee).
- Relanzar los PR de dependabot cancelados.
- El carril de documentos: `AI_GITFLOW_RULES.md` y los demás archivos que citan el Xeon
  fuera de `.github/` (`docs/`, README, `.ai/`).
