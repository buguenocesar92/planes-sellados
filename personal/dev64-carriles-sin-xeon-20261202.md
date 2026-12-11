# dev64: carriles frente a la regla «en el Xeon solo test puntual» (2026-12-02)

Solo lectura. Se revisaron los 12 planes sellados y los workflows de cada worktree. Para saber si CI corre en GitHub
se consultó `gh variable list` (solo lectura).

Hallazgo transversal sobre el CI:
- `hefesto-laravel-shared` y `arcop-open-gen-auditor-sistema-completo` tienen `RUNNER_CI=github` (puesto hoy 05:31).
- `hefesto-scaffold` y `recordatorios-mvp` no tienen la variable. El `runs-on` condicional cae a `ubuntu-24.04`.
- `hefesto-registro` usa `ubuntu-latest` fijo. Su única variable es `DESPLIEGUE_ISLA`.
- Ningún CI de estos repos depende del Xeon. Solo `desplegar.yml` usa `[self-hosted, isla-*]`, y es despliegue, no CI.
  Por eso no hay veredicto CI-XEON.

| # | Plan | (a) Verificación local que necesita docker, BD en contenedor, suite completa o build pesado | (b) CI del repo | Veredicto |
|---|------|------|------|------|
| 1 | registro / auditoria-rls | Sí. Cada tarea corre `./tests/correr.sh`, que levanta `postgres:17-alpine` con docker (plan.md:441, 451, 638, 644). Además la suite completa en 645 y 746, y `make test-isla` en 748. | `ci.yml:14` `ubuntu-latest`. `ci.yml:25` `make lint` y `:32` `./tests/correr.sh` con docker propio (`:28-29`). No corre `test-isla`. | REPLAN |
| 2 | registro / mora-calendario | Sí. Mismo patrón de docker + postgres vía `correr.sh` en T1-T5 (plan.md:427-429, 619-620, 1169-1170, 1444-1445, 1732-1733) y suite completa en 1791. | Igual que el 1 (`ci.yml:14, 25, 32`). | REPLAN |
| 3 | registro / panel-reader | Sí. T1 usa docker + postgres (plan.md:462, 470) y la suite completa (471, 793). T3 es arranque real con docker y subredes (719). T2 usa `make test-isla` (657), que invoca `docker compose config`. | Igual que el 1. CI no ejecuta `tests/isla/*` (`Makefile` define `test-isla` y `test-isla-arranque`, pero `ci.yml` solo llama `make lint` y `correr.sh`). | REPLAN |
| 4 | registro / registro-tls | Sí, en parte. T4 es arranque real con docker (plan.md:820). T1-T3 usan bats estático con `docker compose config` (238-244, 430-437, 506-508) y repiten `make test-isla`. | Igual que el 1. CI no cubre `tests/isla/*`. Los tests de este carril no corren en CI hoy. | REPLAN |
| 5 | shared / auditoria-borrado-rutas | Tareas 1-5: Pest puntual con SQLite, aceptable (plan.md:502-503, 769-770, 988-989, 1191-1192, 1333). Excepciones: T5 corre `tests/Privacidad` completo (1334). El final pide la suite completa (1403), PHPStan y Pint, y `tools/pest-mariadb.sh` (MariaDB desechable en docker, 1409-1411). | `ci.yml:15` `ubuntu-latest`. Jobs Pest SQLite (`:28`), MariaDB 11 con `services:` (`:45-48`, `:70`) y PostgreSQL 17 con `services:` (`:106-109`, `:132`). Cubre todo en hospedado. | REPLAN (menor) |
| 6 | shared / acreditacion-procedencia | Igual que el 5. T2-T4 corren `tests/Privacidad` completo (plan.md:720, 929, 1121). Final con `pest-mariadb.sh` en 1375-1376. | Igual que el 5. | REPLAN (menor) |
| 7 | shared / auditoria-rut-bitacora | T1 es puntual (plan.md:149-150). Final: suite completa en SQLite (540) y `rb-mariadb` con `pest-mariadb.sh` (541-542). PostgreSQL ya queda para CI (548). | Igual que el 5. | REPLAN (menor) |
| 8 | scaffold / auditoria-frontera-rls | Sí. Pest vía `tools/dev/test-aislado.sh`, que hace `docker inspect/run/exec` (plan.md:517-519, 660-662, 955; detalle en 1019-1022). T3 usa `pest-con-postgres.sh` con postgres en docker (953-954). Final: Pest completo (966), el PG con docker (968) y PHPStan completo (970). | `ci.yml:27` `runs-on` condicional. Sin `RUNNER_CI` cae a `ubuntu-24.04`, y la variable no existe en el repo. Hay `services:` MariaDB/Postgres/Redis (`:36-61`). | REPLAN |
| 9 | scaffold / pu-contratos (`hefesto-pu-contratos`) | No. `node --test` puntual en `schemas/`, Pest puntual de `EntitlementsTest.php` y PHPStan del paquete `hefesto-php` (plan.md:315, 1111, 1584-1585). El final repite lo mismo. Los escáneres son estáticos. Hay `npm ci` y `composer install` de preparación (29-31), sin docker. | `esquemas-ui.yml:30` y `ci.yml:27`, 199-209: `runs-on` condicional, `ubuntu-24.04` sin la variable. Corre `npm ci --prefix schemas`, `node --test` y el Pest/PHPStan de `packages/hefesto-php`. | LIVIANO |
| 10 | recordatorios-mvp / auditoria-telegram | Sí. `db-reset-local.sh` levanta el stack con docker (plan.md:350, 646), `test-db.sh` (pgTAP, 352, 356, 647), `gen-types.sh` (361, 648) y `test-functions.sh` con Deno (450, 649). También `npm test` completo (650) y `npm ci` más supabase CLI (17-18). Tareas 3-4 (549-552, 609-612) son Vitest puntual. | `ci.yml:22, 47, 69` `ubuntu-24.04` fijo. El job `integracion` (`:67-102`) corre db-reset, pgTAP, gen-types, funciones Deno y restauración, todo con docker propio. No usa `RUNNER_CI` ni Xeon. | REPLAN |
| 11 | arcop gen-auditor / auditoria-modales-contraste | Sí, en parte. Descarga e instala Chromium de Playwright (plan.md:235). `node scripts/dialog-check.mjs` y `ui-check.mjs` abren un navegador real (483, 755, 917-918). `npm run build` (484, 754, 916) y `npm test` completo (915). Sin docker. | `ci.yml:10` `ubuntu-latest`, pero este worktree solo tiene el CI PHP heredado (Pint, PHPStan, Pest). No ejecuta nada del Node/Vite de gen-auditor, ni los scripts de navegador. `RUNNER_CI=github` en el repo. | REPLAN |
| 12 | arcop / retirar-copia-php | No docker. Sí `npm ci` y `npm run check` (que incluye build Vite) en `apps/gen-auditor`, y `npm ci && npm test` en `packages/arcop-open` (plan.md:374-375, 420-421, 718-721). Escáneres vía `carga-segura` (722-723). Es un build moderado, no una suite pesada. | El plan reescribe `ci.yml` con `runs-on` condicional (plan.md:156), que cae a `ubuntu-24.04`. La variable es `github`, así que corre hospedado. Pero el CHANGELOG redactado en el plan dice «en el Xeon con `RUNNER_CI=xeon`» (plan.md:582-583), y eso queda falso. | REPLAN (menor) |

## Qué cambiar en cada REPLAN

Regla común: en el Xeon solo el test puntual de cada tarea, sin docker. La evidencia final es `gh pr checks <N>` con todos
los checks en pass, sin `cancelled` ni `skipping` inesperados. Los comandos de las tareas que hoy no se pueden correr
sin contenedor se reemplazan por `bash -n`, `shellcheck` y `grep` puntuales, más el CI.

- **1, 2 (registro RLS y mora).**
  - Hacer las pruebas bats contra Postgres solo en CI. Quitar de plan.md las líneas `carga-segura ... ./tests/correr.sh`
    de T1-T5 y las de suite completa (1: 441, 451, 638, 644, 645, 746, 748; 2: 427-429, 619-620, 1169-1170, 1444-1445,
    1732-1733, 1791).
  - Localmente solo `make lint` (shellcheck), más `bash -n` y `grep` sobre el SQL y los archivos nuevos.
  - Los rojos TDD no se pueden registrar con `--rojo` sin motor. Ese carril sigue con el test escrito primero y la
    prueba real en CI.
  - Aviso: sin motor local, la migración SQL no tiene verificación hasta el primer push. Conviene empujar la rama
    temprano y mirar `gh pr checks` tras cada tarea.
- **3, 4 (panel-reader, registro-tls).**
  - Igual que 1 y 2, y además `make test-isla` y `20_arranque.bats` salen del local. `docker compose config` también es
    docker, y la nueva regla es sin docker.
  - Lo importante: `ci.yml` del registro no corre `tests/isla/*`. Para estos dos carriles la evidencia final sería solo
    `make lint` y `correr.sh`, que no prueban nada de TLS ni de panel.
  - Hay que añadir al plan una tarea o paso que agregue a `ci.yml` los pasos `make test-isla` y `make test-isla-arranque`.
    Si no se agregan, `gh pr checks` en verde no probaría nada de lo que cambia el carril.
- **5, 6, 7 (shared).**
  - Dejar solo los Pest puntuales por tarea, que ya existen y corren con SQLite.
  - T5 del plan 5 y T2-T4 del plan 6 pasan de `tests/Privacidad` completo a los archivos nuevos y los afectados.
  - Quitar del bloque final: la suite completa de Pest, `pest-mariadb.sh` (5: 1409-1411; 6: 1375-1376; 7: 541-542) y la
    exigencia de aprobar sin ella. Los jobs de MariaDB y PostgreSQL del CI ya los cubren. El texto de «la entrega no se
    aprueba hasta que quede en verde» pasa a depender de `gh pr checks`.
  - PHPStan y Pint completos son relativamente livianos. Pueden quedar solo si se corren por `carga-segura`; si no, pasan
    al CI (`ci.yml` ya los corre).
- **8 (scaffold frontera-rls).**
  - Quitar `tools/dev/test-aislado.sh` y `pest-con-postgres.sh` del local (plan.md:517-519, 660-662, 953-955, 966-968).
    Los tests que necesitan MariaDB o Postgres solo corren en CI.
  - Dejar `php -l` y Pint por archivo, y un Pest puntual solo si el archivo corre con SQLite sin motor. Revisar uno a uno.
  - Quitar PHPStan completo local (970).
  - Evidencia: `gh pr checks`.
- **10 (recordatorios telegram).**
  - Quitar `db-reset-local`, `test-db`, `gen-types`, `test-functions.sh` y el `npm test` completo local (plan.md:350-361,
    450-452, 646-651).
  - Local: solo los Vitest puntuales de T3 y T4, ya listados (549-552, 609-612), más `typecheck` y `lint` de ese
    workspace.
  - El job `integracion` de `ci.yml` es la verificación de pgTAP y de las funciones Deno.
  - Los rojos de T1 y T2 (SQL y Deno) tampoco tienen motor local: igual que en 1 y 2.
- **11 (modales/contraste).**
  - Los scripts de Playwright y el Chromium (plan.md:235, 483, 755, 917-918) y `npm test` completo (915) salen del local.
  - Dejar `node --test` puntual de cada tarea y, si hace falta, `npm run build` de la app, que es Vite pequeño.
  - Falta CI: este worktree no corre nada del Node de gen-auditor. Hay que depender de que el carril 12 (retirar-php)
    entre antes, o añadir un paso Node al CI de este carril. Hoy `gh pr checks` no probaría nada de sus tests.
- **12 (retirar-copia-php).**
  - Cambiar el texto del CHANGELOG (plan.md:582-583): quitar «en el Xeon con `RUNNER_CI=xeon`». El CI corre en GitHub
    hospedado.
  - Verificación local: `node --test tests/*.test.mjs`. `npm ci && npm run check` y `npm ci && npm test` se pueden
    mantener, porque son build y tests medios sin docker, o pasarse a CI.
  - Los escáneres `red-team-fuzzer` y `universal-pattern-detector` ya son estáticos, sin problema.

## Riesgos a avisar al coordinador

1. No hay planes CI-XEON. Todos los CI de los repos tocados corren hospedados hoy (por variable o por defecto).
2. Cobertura de CI insuficiente como evidencia en cuatro carriles. Si el criterio es «`gh pr checks` en verde basta»:
   - 3 y 4 (`tests/isla/*` no corre en CI).
   - 11 (el worktree solo tiene el CI PHP heredado).
   - 8 y 10 dependen de que sus jobs con `services:` o docker cubran los tests nuevos. Hay que confirmarlo con
     `gh pr checks` tras el primer push.
3. En los carriles registro (1-4), sin motor local no se pueden registrar rojos TDD. La compuerta `revisar` puede
   rechazarlos por falta de `--rojo`. Hay que avisar a los revisores, o aceptar «rojo registrado en CI».
4. El plan 12 conserva el texto «Xeon / `RUNNER_CI=xeon`» en el CHANGELOG, contrario a la configuración real.
5. `gh variable list` no pudo leer `arcop-sistema-completo` (404). El repo real es `arcop-open-gen-auditor-sistema-completo`
   y ahí `RUNNER_CI=github`.
6. Los planes 8 y 10 usan docker local vía `carga-segura`. La nueva regla de César los invalida tal como están selladas.
7. Aún no verificado: si `hefesto-scaffold` (carriles 8 y 9) tiene `RUNNER_CI` a nivel de organización o entorno. La
   variable de repo no existe. Si apareciera en `xeon`, esos CI pasarían a self-hosted.
