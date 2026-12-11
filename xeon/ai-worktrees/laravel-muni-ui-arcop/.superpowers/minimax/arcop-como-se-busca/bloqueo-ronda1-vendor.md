# Bloqueo — Tarea 2, pata de compatibilidad con shared 1.26

El permiso para ejecutar el bloque de la pata 1.26 fue DENEGADO por el entorno. El bloque mueve y reemplaza
`vendor/muni-graneros/laravel-muni-shared` con `mv` y `rm -rf`. No se ejecutó ningún comando del bloque: `vendor/`
sigue con shared 1.27.0 (comprobado: existe `DescribeComoSeBusca.php` y no existe `.arcop-shared-127`).

## Hecho y verde en la Tarea 2 (sin commitear)
- Fixtures, tests, implementación en `SolicitudResource`, baseline borrado y `phpstan.neon` limpio.
- Rojo: confirmado, con los motivos esperados.
- Verde: `PanelArcopTest.php` 28 passed, 12 casos nuevos passed, PHPStan nivel 8 sin errores y sin baseline, Pint OK.
- Mutaciones: las 4 dan rojo, y el recurso queda restaurado.

## Pendiente
- Pata de compatibilidad con shared 1.26, el chequeo `diff -r` posterior y el Pest final.
- Comprobación de árbol limpio y commit de la Tarea 2.
- Tarea 3 (CHANGELOG, README, INVENTORY) y la verificación final.

Se necesita que César autorice ese reemplazo temporal de `vendor/`, o que lo haga a mano.
