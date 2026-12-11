# Bloqueo req-nucleo — Tarea 1

## Qué falla

`bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/MigracionesDelModuloTest.php`
→ `1 failed, 3 warnings` (registrado en `verificacion.txt`, tarea 1). Falla el caso
`las migraciones del módulo corren y se revierten en el motor with ('MariaDB')`, en la
aserción `expect($quedan)->toBe([])` (línea 86 del test): quedan las seis `req_*`.
PostgreSQL pasa. Los otros dos tests pasan.

## Causa exacta (no es de las migraciones)

1. En Laravel 13, `Schema\Builder::getTableListing($schema = null)` con `$schema` nulo
   llama a `MySqlGrammar::compileTables(null)`, que lista `information_schema.tables` de
   **todas** las bases no-sistema del servidor (`vendor/laravel/framework/src/Illuminate/Database/Schema/Grammars/MySqlGrammar.php:95-105`),
   no solo la base de la conexión. El test quita el prefijo `schema.` y compara por nombre.
2. El usuario `sistema` tiene `GRANT ALL ON *.*` (lo da `pest.sh`), así que ve también
   `sistema_test`, la base de la suite.
3. El primer test del mismo archivo (`Arranque::preparar()`) crea las seis `req_*` en
   `sistema_test`, y la transacción que revierte al final no deshace DDL: las tablas
   quedan ahí entre corridas.
4. Resultado: después del `migrate:reset` del módulo sobre `sistema_portabilidad_test`,
   el listado sigue mostrando las seis `req_*` de `sistema_test`.

Evidencia, tras la corrida:

```
$ docker exec req-nucleo-mariadb-test mariadb -uroot -p… -N -e "select table_schema, count(*) from information_schema.tables where table_name like 'req\_%' group by table_schema"
sistema_test	6
```

En `sistema_portabilidad_test` no queda ninguna: la depuración (`migrate:reset --path
presets/modulos/requerimientos/database/migrations`) muestra `0006…0001 … DONE` para las
seis migraciones del módulo. Las migraciones están bien.

Efecto colateral del mismo defecto: en MariaDB, `expect($tablas)->toContain($tabla)`
pasa aunque `migrate:fresh` no creara nada en la base de portabilidad (lo encuentra en
`sistema_test`). Esa mitad del test no prueba lo que dice.

`tests/Feature/MigracionesPortablesTest.php::tablasDe()` tiene el mismo patrón latente;
pasó al sellar porque esa corrida no había poblado `sistema_test`.

## Por qué no lo corrijo

El plan exige copiar los tests «tal cual» y prohíbe tocar `pest.sh`. Cualquier arreglo
toca uno de los dos. No improviso.

## Arreglo propuesto (para que el arquitecto lo selle)

Acotar el listado a la base/esquema de la conexión en `MigracionesDelModuloTest.php`
(las dos llamadas a `getTableListing()`):

```php
$esquema = DB::connection($conexion)->getDriverName() === 'pgsql'
    ? 'public'
    : DB::connection($conexion)->getDatabaseName();
... ->getSchemaBuilder()->getTableListing($esquema) ...
```

o, más simple, comprobar tabla por tabla con
`Schema::connection($conexion)->hasTable($tabla)` (que sí se acota a la base de la conexión).

## Estado del trabajo

Tarea 1 escrita y sin commitear (no está en verde): `presets/modulos/requerimientos/`
(README, config, provider, 6 migraciones) y `tests/Generador/Modulos/Requerimientos/`
(`Arranque.php`, `MigracionesDelModuloTest.php`). Tareas 2 a 6 no iniciadas: el plan
pide detenerse ante un test que no puede pasar.

Nota aparte: los 3 *warnings* son de `file_get_contents(<worktree>/.env)` (el worktree no
tiene `.env`); no afectan el resultado.
