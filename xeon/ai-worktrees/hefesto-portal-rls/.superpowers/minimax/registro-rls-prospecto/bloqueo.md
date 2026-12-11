# Bloqueo (Tarea 1, rojo)

El motor fijo `~/.local/state/portal-rls/pest.sh` corre `php ./vendor/bin/pest` en el host (/usr/bin/php 8.4,
`/etc/php/8.4/cli`), y ese PHP no tiene la extensión `pdo_pgsql` (`php -m` solo lista PDO, pdo_mysql, pdo_sqlite).

Error literal en la verificación 1 --rojo (exit=2):
  could not find driver (Connection: registry, Host: 127.0.0.1, Port: 8233, Database: hefesto_registry,
  SQL: select pg_get_viewdef('v_portal_prospect_payments'::regclass) as d)
  y `RegistroNoDisponible: El registro no respondió.` en PgRegistryReader.php:231

Los 12 casos fallan por el driver, no por el mecanismo que el plan quiere probar; el rojo no es válido y el verde
nunca podrá darse con este entorno. Arreglarlo exige instalar php-pgsql en el host o cambiar el motor (fuera de
las reglas: «el motor de pruebas está fijado, no hay alternativas»). Me detengo.

Estado: solo existe el test de la Tarea 1 sin commitear (tests/Feature/Registry/AislamientoPorTransaccionTest.php).
No se escribió código de producción. verificacion.txt tiene la entrada tarea=1 rojo=1 exit=2 (inválida por el driver).
