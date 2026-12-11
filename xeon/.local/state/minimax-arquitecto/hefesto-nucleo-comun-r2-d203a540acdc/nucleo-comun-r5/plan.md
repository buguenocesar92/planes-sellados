# nucleo-comun-r5: los tests de comun corren de verdad en SQLite (sin saltos ocultos)

## Por qué existe este r5 (léelo primero)

- La auditoría del arquitecto (3-dic) encontró un falso verde en la evidencia local de r2:
  - desde la Tarea 3 de r2, `Arranque::preparar()` migra el esquema raíz completo;
  - en SQLite esa migración falla por `REGEXP_REPLACE` (`database/migrations/2026_08_18_120000_create_personas_table.php:85-89`, columna `telefono_norm` *stored*), así que todos los tests con base se saltan;
  - en el worktree sin `.env`, phpdotenv emite un warning (`vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73`) que Pest muestra en lugar de «skipped». Las corridas verdes de r2 (Tareas 3 y 4) dicen «14 warnings (0 assertions)» y salen con 0.
- El arquitecto ya comprobó, fuera del repo, que registrando `REGEXP_REPLACE` como función PHP determinista en la conexión SQLite el esquema raíz completo migra entero (incluida `personas`).
- Este r5 hace eso en el `Arranque` y vuelve a correr toda la suite de comun con `--fail-on-skipped`, para que la evidencia local sea real. El plan sellado de r2 no se toca.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- `tests/Generador/Modulos/Comun/Arranque.php:56-93`: `preparar()` llama a `migrate:fresh` con `rutasDeMigracion()` (`:102-105`), y si falla en SQLite por `REGEXP_REPLACE` salta el test (`:111-116`).
- La variante MariaDB de la columna es `NULLIF(REGEXP_REPLACE(telefono,'[^0-9]',''),'')`, y reemplaza **todas** las coincidencias. La función SQLite tiene que hacer lo mismo: `preg_replace` sin límite.
- PHP 8.4. Laravel puede entregar un `PDO` simple o un `Pdo\Sqlite`: con `Pdo\Sqlite` se usa `createFunction(..., Pdo\Sqlite::DETERMINISTIC)` y con `PDO` simple `sqliteCreateFunction(..., PDO::SQLITE_DETERMINISTIC)`. SQLite exige que la función sea determinista para usarla en una columna generada.
- Pest acepta `--fail-on-skipped`. El arquitecto lo comprobó: sobre HEAD, `TenantTest.php` sale con 1.

## Patrones de diseño (Refactoring Guru)

No aplica: es un ajuste del arranque de tests.

## Reglas duras para el constructor

- Sin Docker, sin suite completa del repo y sin PHPStan completo. Los comandos de verificación van por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` solo se anexa. Commits con `git commit --only -- <rutas>`, mensajes en español y sin atribución a IA. Sin push y sin PR. Los `plan.md` no se commitean.
- No crees ni leas `.env`. El warning de `.env` no es parte de este r5.
- Solo puedes tocar `tests/Generador/Modulos/Comun/Arranque.php` y el test nuevo de la Tarea 1. Si en la Tarea 2 un test de comun falla de verdad (ahora que corre), **no corrijas `presets/` ni el test**: escribe bloqueo.md con la salida completa y PARA. El arquitecto decide.

## Tarea 1: `REGEXP_REPLACE` en SQLite y el esquema completo sin saltos

**Archivos:**
- `tests/Generador/Modulos/Comun/Arranque.php`:
  - nuevo método `public static function registrarFuncionesSqlite(): void`. Si el driver de la conexión por omisión no es `sqlite`, no hace nada. Si lo es, registra en el PDO de esa conexión `REGEXP_REPLACE` con 3 argumentos y bandera determinista: `null` si el texto es `null`; si no, `preg_replace` del patrón (delimitado con un carácter que el patrón escape, con la bandera `u`) por el reemplazo, en todas las coincidencias.
  - `preparar()` lo llama justo antes de `migrate:fresh` y también cuando la tabla ya existe (cada test abre una aplicación nueva con su conexión, y la columna generada necesita la función en cada inserción de `personas`).
  - El salto por `REGEXP_REPLACE` (`saltarSiSqliteSinRegexpReplace`) se mantiene como red de seguridad, sin cambios.
  - El docblock de `rutasDeMigracion()` y el de `registrarFuncionesSqlite()` explican que en SQLite la función se registra para que el esquema completo migre sin saltos.
- Test nuevo: `tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php`.

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Comun\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

it('el esquema raíz completo migra con el módulo, sin saltarse', function () {
    expect(Schema::hasTable('personas'))->toBeTrue()
        ->and(Schema::hasTable('com_pruebas'))->toBeTrue();
});

it('REGEXP_REPLACE quita todas las coincidencias, igual que en MariaDB', function () {
    $sql = DB::connection()->getDriverName() === 'pgsql'
        ? "select REGEXP_REPLACE(?, '[^0-9]', '', 'g') as r"
        : "select REGEXP_REPLACE(?, '[^0-9]', '') as r";
    expect(DB::selectOne($sql, ['+56 9 1111 2222'])->r)->toBe('56911112222');
});

it('la columna generada telefono_norm de personas se calcula con la función', function () {
    $id = DB::table('personas')->insertGetId([
        'nombre_completo' => 'Persona de Prueba', 'telefono' => '+56 9 1111 2222',
        'created_at' => now(), 'updated_at' => now(),
    ]);
    expect(DB::table('personas')->where('id', $id)->value('telefono_norm'))->toBe('56911112222');
});
```

`nombre_completo` es la única columna obligatoria sin valor por omisión (`create_personas_table.php:64`). Si la inserción exige otra, agrégala con un valor mínimo válido y dilo en el commit; no cambies las aserciones.

Verificación (el rojo es sobre HEAD sin tu cambio en `Arranque.php`: los casos se saltan y `--fail-on-skipped` sale con 1):

```bash
bash $S/verificar.sh nucleo-comun-r5 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc5-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r5 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc5-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r5 1 './vendor/bin/pint --test tests/Generador/Modulos/Comun'
```

Criterios de aceptación:
- El rojo sale distinto de 0 porque los casos se saltan (la salida lo muestra), no por un error de sintaxis. Para el rojo, `registrarFuncionesSqlite()` todavía no existe y `Arranque.php` está como en HEAD: escribe primero el test y corre el rojo antes de tocar `Arranque.php`.
- El verde sale con 0, con 3 casos pasados y un número de aserciones mayor que 0.

Commit: `test(comun): REGEXP_REPLACE en SQLite para que el módulo se pruebe contra el esquema completo sin saltarse`.

## Tarea 2: evidencia real de toda la suite de comun

Sin cambios de código. Solo corre la suite del módulo con las banderas que impiden el falso verde:

```bash
bash $S/verificar.sh nucleo-comun-r5 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc5-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun --fail-on-skipped --fail-on-incomplete'
```

Criterios de aceptación:
- Sale con 0. Ningún caso queda saltado, salvo el caso de registro de `ThrowsResuelveClasesDelModuloTest` («reproduce el registro de Pest…»), que se salta a propósito (r4).
  - Si ese salto hace salir con 1 a `--fail-on-skipped`, corre el mismo comando excluyendo solo ese archivo (`--exclude-filter` o listando los demás archivos) y, aparte, `ThrowsResuelveClasesDelModuloTest.php` sin `--fail-on-skipped`. Registra ambas corridas.
- Si un test falla de verdad: bloqueo.md con la salida y PARA (ver reglas duras).

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r5 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r5 final 'universal-pattern-detector --with-semgrep .'`
- La evidencia remota la registra el carril cuando vuelva Actions (PR borrador #212, comando que falla cerrado).

## Revisión

Zona sensible (arranque de los tests de tenancy). Queda PROVISIONAL hasta la confirmación de Opus. Crítica del plan omitida (ARQ_CRITICA_PLAN=0): el arquitecto ya probó la técnica fuera del repo.

## Fuera de alcance

- Crear o leer `.env` en el worktree, y el warning de phpdotenv.
- Los `Arranque.php` de otros módulos: caja lo adopta en su plan, y la coordinación avisa al resto.
- Cambios en `presets/` o en `database/migrations/`.

PLAN_LISTO
