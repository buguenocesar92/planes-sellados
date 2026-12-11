# ca-ci-sin-xeon — informe de construcción

Rama `ci/sin-xeon` · base `1a9a300` · commit `75823e2` (local, sin push).

## Qué se hizo (tarea 1 del plan)

El CI de este repo corre siempre en runners hospedados por GitHub. Se quitó la rama de
configuración que elegía runner propio:

- `runs-on` con expresión `RUNNER_CI` → `ubuntu-latest` en los 7 jobs de prueba y construcción
  (`ci.yml:tests`, `ci.yml:seguridad`, `ci.yml:e2e`, `imagen.yml:construir`,
  `imagen.yml:verificar_configuracion`, `limpieza-ghcr.yml:limpiar`, `secretos.yml:secretos`).
- Los dos bloques de comentario que describían esa elección (y citaban `docs/CI-RUNNERS-XEON.md`)
  quedaron en una línea: `# Los jobs de prueba y de construcción corren en runners hospedados por
  GitHub (ubuntu-latest).`
- `tests/Unit/ImagenCorreEnElXeonTest.php` **se borró**: exigía justo lo contrario (todo job de
  `imagen.yml` atado a la expresión del Xeon). Lo reemplaza `tests/Unit/CiSinXeonTest.php`, con el
  contenido exacto del plan, que fija el contrato: ningún workflow menciona `RUNNER_CI` ni el
  Xeon, y el único job con runner propio es `imagen.yml:desplegar`.

**Intactos, como pedía el plan:** `imagen.yml:desplegar` (`runs-on: [self-hosted, municipal]` y
todos sus pasos), los `if:` que impiden desplegar desde Dependabot, `.githooks/`,
`.github/dependabot.yml`, `vendor/` y el resto de los tests.

No hubo input `runner` que quitar: `git grep -n "inputs.runner" -- .github` no devuelve nada (el
único input de `workflow_dispatch` es `simular`, en `limpieza-ghcr.yml`, que no tiene que ver con
el runner). No hubo pasos que existieran solo para el runner efímero: ningún `if:` pregunta por
`runner.labels` ni por `RUNNER_CI`.

## Evidencia (`.superpowers/minimax/ca-ci-sin-xeon/verificacion.txt`)

| Verificación | Resultado |
|---|---|
| Rojo de la tarea 1 (comprobador de contrato) | `SIN_XEON_FALLA`, exit 1 (con `--rojo`) |
| Verde de la tarea 1 (comprobador + `git grep` + actionlint + diff acotado) | exit 0 |
| Final: comprobador de contrato | `SIN_XEON_OK`, exit 0 |
| Final: `red-team-fuzzer .` | 0 ALTO, 0 MEDIO, exit 0 |
| Final: `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO, exit 0 |
| Final: test de contrato con Pest de verdad (verde actual / rojo base) | `CONTRATO_OK`, exit 0 |

El plan decía que el test PHP correría solo en el CI del PR porque este worktree no tiene
`vendor/`. Se pudo correr igual: `bash /home/cesar/.local/share/sin-xeon/pest-ci-sin-xeon.sh .`
monta el repo con el vendor del scaffold y lo corre en los dos sentidos — **2 passed** contra el
estado actual y **2 failed** contra la base `1a9a300`—, o sea que el candado detecta de verdad.
El script quedó fuera del repo, junto al comprobador que el propio plan usa.

`comprobar-entrega.sh` (la compuerta que usa el revisor) pasa con exit 0: cada tarea del plan tiene
bloque verde, los dos escáneres exited con 0 y no queda nada sin commitear.

## Lo que no se tocó (fuera de alcance, según el plan)

- Documentos que citan `RUNNER_CI` o el Xeon fuera de `.github/` (`docs/`, README, `.ai/`): otro carril.
- El valor de la variable `RUNNER_CI` del repo y de la organización: deja de leerse; lo deja de
  leer el arquitecto.
- Relanzar los PR de dependabot cancelados y el PR/merge a `develop`: a cargo del arquitecto.

## Sin push

El plan dice «Commits locales … Sin push» y deja el PR y el merge a cargo del arquitecto, así que el
commit `75823e2` queda local en la rama `ci/sin-xeon`.
