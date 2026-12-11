# Plan: CI/CD más rápido (Graneros-Municipalidad y Hefesto-spa), 9-dic-2026

## Medición (antes de cambiar nada)
- **Muestra:** 331 workflows y sus últimos 20 runs en verde, unos 40.400 minutos en total.
- **Ojo con la mediana por run:** las duraciones de 110, 88 y 76 min de sentinel, panel-base y centinela salen de `updatedAt`, que incluye re-runs y esperas. Los jobs del último run de esos repos tardan menos de 1 min de ejecución y 0 min en cola.
- **El cuello real que se midió:** `infra-contabo` «Tests (bats)», con unos **30 min** de ejecución por run.
- **El mayor consumo de minutos:** las matrices PHP 8.3, 8.4 y 8.5 más `prefer-lowest` en los paquetes `laravel-*`. Son 4 jobs completos por PR, cuando 1 alcanza para decidir el merge.
- **Lo que falta medir:** el tiempo de cola real, por job y por workflow.

## Principios
1. **Medir por job, no por run.** El script `scripts/ci-tiempos.sh`, de solo lectura, mide cola y ejecución por job con la mediana de los últimos 20 runs, y el ranking se repite cada semana.
2. **El PR corre lo mínimo que decide el merge y la noche corre lo exhaustivo.** Nunca se pierde cobertura: solo cambia el momento.
3. **No se relaja ningún control.** «CI listo» sigue siendo obligatorio, gitleaks y PHPStan nivel 8 siguen, y las acciones quedan fijadas por SHA y con `permissions:` mínimos.

## Cambios por impacto

| # | Cambio | Dónde | Ahorro esperado | Riesgo |
|---|---|---|---|---|
| 1 | **Matriz reducida en PR:** PHP 8.4 (la de producción) en PR; 8.3, 8.5 y `prefer-lowest` en `schedule` nocturno y en el PR de release a main | todos los `laravel-*` y los paquetes | unos 60-75% de minutos por PR | bajo: una incompatibilidad 8.3 u 8.5 se detecta en la noche o en la release |
| 2 | **Bats en paralelo:** `bats --jobs $(nproc)` y `--filter-tags`, con los tests lentos marcados `slow` (nocturnos) | infra-contabo, config-claude | de 30 min a unos 5-8 | medio: tests con estado compartido (se aíslan con `BATS_TEST_TMPDIR`) |
| 3 | **Pest en paralelo:** `pest --parallel`, más shards por matriz `shard: [1/3, 2/3, 3/3]` en las suites más grandes (seguridad, inventario, ferias) | apps | 2-3 veces menos tiempo de pared | medio: tests que comparten la BD necesitan `ParallelTesting` o una BD por proceso |
| 4 | **Caché de dependencias:** `actions/cache` de `~/.composer/cache` por `composer.lock` y de `node_modules` por lockfile; caché de PHPStan (`tmpDir` en caché) | todos | 1-3 min por job | bajo |
| 5 | **Imagen base de CI propia:** una imagen GHCR con PHP, extensiones, composer, node y bats preinstalados, en vez de `setup-php` en cada job | todos | 1-2 min por job | bajo: se reconstruye semanalmente, con la imagen fijada por digest |
| 6 | **Filtro por rutas:** extender `cambios-por-ruta.sh` (ya existe en inventario) a todas las apps. Docs, manuales y videos no corren E2E; un cambio solo en `tests/Unit` no corre Playwright | apps | de 5 a 15 min en PR de docs o tests | bajo, si el filtro falla abierto (ya lo hace) |
| 7 | **Concurrencia correcta:** `cancel-in-progress: ${{ github.ref != 'refs/heads/main' && github.ref != 'refs/heads/develop' }}`. Cancela PR obsoletos, nunca main ni develop | todos | menos runs inútiles, y ningún despliegue cancelado | ninguno |
| 8 | **Despliegue separado del CI:** el deploy corre con `workflow_run` cuando «CI listo» está en verde en main, sin repetir los tests | apps con CD | unos 10-15 min por release | bajo |
| 9 | **Cloud Scheduler en venta-puestos:** dar `roles/cloudscheduler.admin`; hoy cada deploy falla en ese paso y obliga a mirarlo a mano | venta-puestos | evita los re-runs y el rojo falso | ninguno |

## Orden de ejecución
1. **Semana 1:** el script `ci-tiempos.sh` y el ranking real; los cambios 7, 9 y 4.
2. **Semana 2:** el cambio 1 en los paquetes `laravel-*` y el cambio 2 en infra-contabo.
3. **Semana 3:** los cambios 3, 5 y 6 en las 3 apps más lentas según el ranking.
4. **Semana 4:** el cambio 8 y la propagación con `propagador`, repo por repo.

## Cómo se construye
- Un slug por cambio, con TDD sobre los workflows: actionlint y una prueba con `act`, o una rama de prueba.
- Lo construye MiniMax y revisa otra casa, porque `.github/workflows` es zona sensible.
- Se mide antes y después con `ci-tiempos.sh`; un cambio que no baje la mediana se revierte.

## Lo que NO se hace
- Volver a runners self-hosted en el Xeon (se va).
- Saltar tests en PR sin la corrida nocturna equivalente.
- `continue-on-error` en checks obligatorios.
- Acciones sin fijar por SHA.
