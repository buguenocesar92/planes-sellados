# inv-ci-rapido-r6: revisión consolidada de r4 + r5 del PR #18

## Por qué esta ronda
r4 (merge de develop) y r5 (mover «Instalar age y jq») se sellaron sobre el mismo worktree, una después de la otra. El
arnés revisa el diff desde la base de cada slug hasta HEAD, así que la revisión de r4 vio el movimiento de r5 y lo marcó
como fuera de alcance, y la de r5 vio los `verificacion.txt` que el arnés (no el constructor) escribe y los marcó como
archivos prohibidos. Ninguna de las dos objeciones es sobre el código. Esta ronda revisa el estado final de las dos juntas,
con base `a6b0826` (el commit del plan r4, antes del merge), sin código nuevo: el constructor no corre.

## Diagnóstico
Commits bajo revisión (`a6b0826..HEAD`):
- `c2bf014` merge de `graneros/develop` (r4, Tarea 1): `ci.yml` conserva «Instalar age y jq» y «Seleccionar tests
  impactados»; los 11 tests de `tests/Feature/Terreno/` toman el contenido de develop con `LazilyRefreshDatabase`.
- `89109f8`: `ci-listo` agrega `compose-produccion` a sus `needs` (el job que trajo develop), para que el veredicto
  único siga cubriendo todos los jobs.
- `c9b3d72` (r4, Tarea 2): los tests nuevos de develop pasan a `LazilyRefreshDatabase`, salvo los que hacen DDL, que
  quedan en `EXCEPCIONES` de `tests/Unit/BaseDeTestRapidaTest.php` con su motivo.
- `b795012` (r5): «Instalar age y jq» queda inmediatamente antes de «Arquitectura», el primer paso del job `tests` que
  corre `vendor/bin/pest`. Sin eso `tests/Unit/LimpiezaGhcrTest.php:534` falla en CI («14 is less than 11»).
- `e372cda`, `f444b18`, `a74ec51`: solo `.superpowers/` (planes y evidencia).

Evidencia ya registrada: rojo y verde de r4 en `.superpowers/minimax/inv-ci-rapido-r4/verificacion.txt` y de r5 en
`.superpowers/minimax/inv-ci-rapido-r5/verificacion.txt`. CI de GitHub en verde completo sobre `b795012` (incluye
«CI listo» y la suite completa).

`.superpowers/**` lo escriben el arquitecto y `verificar.sh`: no es parte del cambio y no se objeta.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: merge mecánico y un paso de YAML movido.

## Reglas del constructor
No hay constructor en esta ronda. El arquitecto solo re-ejecuta las verificaciones sobre el HEAD final.

## Tarea 1: merge de develop y conversión (r4)
Criterios: sin marcadores de conflicto; `BaseDeTestRapidaTest` y `FiltrosPorRutaDelCiTest` en verde; todo `tests/`
compila; pint limpio en `tests`; el PR no toca `app database config routes resources` respecto de develop.
Verificación:
`bash $S/verificar.sh inv-ci-rapido-r6 1 'bash -c "set -e; ! grep -rlE \"^(<<<<<<<|>>>>>>>|=======$)\" tests .github; ./vendor/bin/pest tests/Unit/BaseDeTestRapidaTest.php tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-skipped --fail-on-incomplete; find tests -name \"*.php\" -print0 | xargs -0 -n1 php -l > /dev/null; ./vendor/bin/pint --test tests; test -z \"$(git diff --stat graneros/develop...HEAD -- app database config routes resources)\""'`

## Tarea 2: age y jq antes del primer Pest (r5)
Verificación:
`bash $S/verificar.sh inv-ci-rapido-r6 2 './vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-incomplete'`

## Verificación final
Escáneres sobre el HEAD final: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, salida 0.
El arquitecto empuja y gatea con `ci-github.sh --repo Graneros-Municipalidad/inventario-graneros --sha <head>`.

## Fuera de alcance
Lógica del filtro, `ci-listo.sh`, tests impactados (aprobados en r2/r3); shared 1.27.2; purga/PropagaSupresion.

## Crítica
ARQ_CRITICA_PLAN=0: ronda de revisión consolidada sin código nuevo; DeepSeek vetado en muni y gemini/agy suspendidos.

PLAN_LISTO
