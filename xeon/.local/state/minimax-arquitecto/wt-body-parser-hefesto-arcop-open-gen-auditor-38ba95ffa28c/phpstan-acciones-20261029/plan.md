# Plan phpstan-acciones-20261029

## Diagnóstico
`src/Http/Controllers/AccionesController.php:41` hace `$peticion->route()->defaults['accion']`. Con Laravel 13.39 (el repo no tiene composer.lock, así que CI resuelve la última versión) `Request::route()` está tipado `Route|null` y PHPStan nivel 8 falla con `property.nonObject`. El mismo código falla en main; el PR (solo npm) no lo causa.

## Tarea 1
En `AccionesController::formulario`, obtener la ruta con `$ruta = $peticion->route();`, abortar con `abort_if($ruta === null, 404);` y leer `(string) $ruta->defaults['accion']`. Sin @phpstan-ignore, sin assert, sin @var, sin baseline.
Aceptación: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` sin errores y `./vendor/bin/pest` en verde (comportamiento idéntico cuando hay ruta).

## Fuera de alcance
Cualquier otro archivo, dependencias, composer.json, phpstan.neon.

PLAN_LISTO
