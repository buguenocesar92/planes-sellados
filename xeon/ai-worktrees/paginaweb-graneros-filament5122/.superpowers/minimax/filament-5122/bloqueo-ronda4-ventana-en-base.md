# Bloqueo — Tarea 1, verificación 8 (humo con fillForm)

Comando: literal de la verificación 8 (`sin-fallos-en-base.sh suite-base.log <11 tests> && suite.sh ...`). Salió 2.

Salida: `ya fallaba en BASE: VentanaDeServiciosTest` (2 tests: «en la portada el acceso…» y «la ventana descarta un…»).
`sin-fallos-en-base.sh` falla cerrado, así que la suite del humo ni corrió (`comparar.sh: falta el log final pw5122-fill.log`).

Esperaba el plan: que ninguno de los 11 archivos fallara en BASE. `tests/Feature/VentanaDeServiciosTest.php` está en la lista
de la verificación 8 (fillForm con arreglo, `popup_botones`/`documento`) pero ya falla en `suite-base.log` (probablemente herramientas
ausentes de la imagen o entorno de la suite), por lo que no puede servir de humo.

Estado: cumplidas y en verde las verificaciones 1, 1b, 2, 3, 4, 5, 6, 7 y 9 de la Tarea 1. `composer.json` (piso `^5.12.2`)
y `composer.lock` (12 cambios: 11 filament/* a v5.12.3 y league/csv 9.30.1) modificados, SIN commit. `vendor/` en el lock nuevo.
No se reintentó. Decisión del arquitecto: quitar `VentanaDeServiciosTest.php` de la verificación 8 (cubrirlo en la suite final
por comparación con BASE) o aceptar la excepción.
