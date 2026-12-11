# Bloqueo: la suite Unit necesita base de datos

Paso 6 de la Tarea 1 exige `pest --testsuite=Unit` con salida 0 "sin base de datos". Salida real: exit=2,
`Tests: 26 failed, 168 passed (1375 assertions)`. Los 26 fallos son todos `PDOException`
(`SQLSTATE[HY000] [1045] Access denied for user 'graneros'@'172.17.0.1'`) en GeocoderTest, ModelsTest y
PersonaResolverTest (`tests/TestCase.php:19` abre la BD). No es regresión de las subidas: el plan supone que Unit no
toca BD y no es así; sin Docker ni BD de pruebas no puedo darle una.

Hecho (sin commit): composer install, composer update de los 7 paquetes, `sin-shield-ni-ui.sh` exit 0,
`composer audit --locked --no-dev` exit 0 (sin avisos). Cambios sin commitear: composer.lock y assets de public/
(incluye public/vendor/muni-ui/filament.css, republicado por filament:upgrade aunque muni-ui no cambió de versión).
Se creó `.env` (ignorado por git) desde .env.example con BACKUP_NOTIFICATION_EMAIL rellenado.

Decisión que necesito: aceptar Unit-sin-BD (p. ej. `--exclude-group` o dejar la suite al CI), o proveer BD de pruebas.
Salida completa en verificacion.txt (bloque tarea=1, exit=2).
