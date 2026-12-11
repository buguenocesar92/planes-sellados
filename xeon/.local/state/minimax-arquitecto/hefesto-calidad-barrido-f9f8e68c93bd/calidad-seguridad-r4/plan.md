# Plan calidad-seguridad-r4: el candado de workflows clasifica `headless-pgsql` (PR #189 en rojo)

## Datos de cliente: no

Rama `feature/calidad-barrido-20261201` (PR #189 a `develop`, Hefesto-spa/hefesto-scaffold), worktree
`/home/cesar/ai-worktrees/hefesto-calidad-barrido`. El arquitecto ya fusionó `origin/develop` en la rama (merge sin
conflictos, HEAD `2896e88a`): la rama queda al día y este plan parte de ahí.

## Diagnóstico

Medido hoy (10-dic):
- CI del PR #189, run 47675986238, job «Pint + Pest»: `Tests: 1 failed, 1 risky, 7 skipped, 3832 passed`. Único fallo:
  `Tests\Generador\CiDelNucleoTest > it ningún workflow de la raíz queda fuera del candado ni usa ubuntu-latest`,
  mensaje `workflow sin clasificar: agregarlo a WORKFLOWS_HOSPEDADOS o a los de la isla`, diferencia
  `+ 0 => 'headless-pgsql'` (`tests/Generador/CiDelNucleoTest.php:74-75`).
- Reproducido en local tras fusionar develop: `php -d memory_limit=1G vendor/bin/pest tests/Generador/CiDelNucleoTest.php`
  → `Tests: 1 failed` en `CiDelNucleoTest.php:75`.
- Causa: el commit `72e1ea49` («ci: la suite headless sobre PostgreSQL va en su propio workflow») creó
  `.github/workflows/headless-pgsql.yml` pero no lo agregó a la constante `WORKFLOWS_HOSPEDADOS`
  (`tests/Generador/CiDelNucleoTest.php:13`). El workflow es hospedado: su único job `tests-pgsql` declara
  `runs-on: ubuntu-24.04` (`.github/workflows/headless-pgsql.yml:37`) y no contiene `ubuntu-latest`, así que cumple el
  test parametrizado `todo job hospedado corre en ubuntu-24.04` (`CiDelNucleoTest.php:62-66`) en cuanto entre a la lista.
- No hay otros usos de `WORKFLOWS_HOSPEDADOS` fuera de ese archivo (`grep -rn WORKFLOWS_HOSPEDADOS tests` → solo `CiDelNucleoTest.php`).
- Rondas anteriores: el plan `calidad-seguridad-r3` quedó verificado en verde; el rojo apareció en la CI de GitHub, no en
  local, porque `headless-pgsql.yml` llegó en un commit posterior. No hay revisión CAMBIOS pendiente que citar.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es agregar un nombre a una lista de un test; no hay variantes ni acoplamiento.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando con `env -C /home/cesar/ai-worktrees/hefesto-calidad-barrido` o `git -C` a esa ruta.
- TDD: primero `verificar.sh calidad-seguridad-r4 1 --rojo '<cmd>'` (el test de hoy falla), luego el cambio, luego el verde.
- Commit por tarea con `git commit --only -- <rutas>` y el mensaje literal de abajo; sin atribución a IA, sin `--no-verify`,
  sin `*_OMITIR`, sin `core.hooksPath`. Sin Docker. Sin subir `CARGA_MAX`. Sin push ni PR.
- No editar `verificacion.txt` a mano: solo `verificar.sh`.
- Si un test es contradictorio o el diagnóstico no coincide con el código: parar, escribir `bloqueo.md` y reportar.

## Tarea 1: `headless-pgsql` entra al candado de workflows hospedados

**Pasos**
1. Rojo de hoy, antes de tocar nada:
   `bash $S/verificar.sh calidad-seguridad-r4 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/CiDelNucleoTest.php'` → sale 0 (Pest falla con `1 failed`).
2. En `tests/Generador/CiDelNucleoTest.php:13`, en la constante `WORKFLOWS_HOSPEDADOS`, agregar `'headless-pgsql'` entre
   `'generador'` y `'integracion-nucleo'` (orden alfabético). La línea queda exactamente:
   `const WORKFLOWS_HOSPEDADOS = ['base-images', 'ci', 'contratos-node', 'core-rs', 'core-wasm', 'data-py', 'esquemas-ui', 'gateway-go', 'gateway-imagen', 'generador', 'headless-pgsql', 'integracion-nucleo', 'motor-declarativo', 'preview', 'supply-chain'];`
   No se toca ninguna otra línea del test ni ningún workflow.

**Tests de aceptación** (existentes, no se escriben nuevos)
- `it ningún workflow de la raíz queda fuera del candado ni usa ubuntu-latest`: entrada = todos los `.github/workflows/*.yml`;
  aserción `array_diff(nombres, isla, WORKFLOWS_HOSPEDADOS) === []`. **Rojo hoy**, verde tras el paso 2.
- `it todo job hospedado corre en ubuntu-24.04` con el dato nuevo `headless-pgsql`: aserción `runs-on === 'ubuntu-24.04'`
  para el job `tests-pgsql`. Nuevo caso del dataset, verde.
- `it ci corre la suite y el PHPStan del paquete hefesto/php…` (`CiDelNucleoTest.php:350-353`): recorre
  `WORKFLOWS_HOSPEDADOS`, así que desde este cambio también exige, para `headless-pgsql.yml`,
  `substr_count(contenido, '--test-directory=packages/hefesto-php/tests') === 0`. Hoy se cumple
  (`headless-pgsql.yml:101` no lo contiene): caso nuevo afectado por el cambio, verde.
- Resto de `CiDelNucleoTest.php`: regresión, verde.

**Verificación**
`bash $S/verificar.sh calidad-seguridad-r4 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/CiDelNucleoTest.php'` → el criterio es el código de salida 0 que registra `verificar.sh`.
`bash $S/verificar.sh calidad-seguridad-r4 1 'vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php'` → sale 0.

**Commit**
`git -C /home/cesar/ai-worktrees/hefesto-calidad-barrido commit --only -m "pruebas: el candado de workflows clasifica headless-pgsql como hospedado, para que la CI del PR vuelva a verde" -- tests/Generador/CiDelNucleoTest.php`

## Tarea final

- `bash $S/verificar.sh calidad-seguridad-r4 final 'php -d memory_limit=1G vendor/bin/pest tests/Generador'` → sale 0.
  Flakes conocidos de esa carpeta: `ComandoNewTest` (edgesOut de npm/arborist), `UsarPaqueteCompartidoOrdenaImportsTest`
  (glob en `/tmp`) y `ObsidianSyncRestosTest` (hex que calza con el regex de teléfono). Si falla solo uno de esos tres,
  repetir el MISMO comando con `verificar.sh` en serie (el último bloque verde es el que cuenta). Bloquear solo si falla
  dos veces seguidas o si falla cualquier otro test.
- `bash $S/verificar.sh calidad-seguridad-r4 final 'red-team-fuzzer .'` → sale 0. Si sale 1: antes de crear nada, si `/home/cesar/ai-worktrees/.r4-base` ya existe, no tocarlo y escribir `bloqueo.md`.
  Si no existe, correr literal:
  `git -C /home/cesar/ai-worktrees/hefesto-calidad-barrido worktree add --detach /home/cesar/ai-worktrees/.r4-base 2896e88a`,
  `env -C /home/cesar/ai-worktrees/.r4-base red-team-fuzzer .` y
  `git -C /home/cesar/ai-worktrees/hefesto-calidad-barrido worktree remove /home/cesar/ai-worktrees/.r4-base`.
  Si los hallazgos son los mismos (preexistentes), anotarlos en
  `.superpowers/minimax/calidad-seguridad-r4/reporte.md` y no bloquear; si hay hallazgos nuevos, corregirlos.
- `bash $S/verificar.sh calidad-seguridad-r4 final 'universal-pattern-detector --with-semgrep .'` → sale 0. Se registra
  porque el flujo lo exige; este escáner excluye `tests/` y el diff solo toca un test, así que no aporta señal sobre el cambio.
- PHPStan nivel 8 y la suite completa corren en la CI de GitHub del PR #189 (las corre el arquitecto con `ci-github.sh` tras el push).

## Fuera de alcance

- No tocar `.github/workflows/*` ni ningún otro test o código de la app.
- No tocar el merge de develop ya hecho por el arquitecto. No push, no PR, no `gh`.

PLAN_LISTO
