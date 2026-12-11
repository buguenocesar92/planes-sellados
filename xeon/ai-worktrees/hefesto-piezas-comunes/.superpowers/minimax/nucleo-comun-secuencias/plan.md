# Plan: secuencia correlativa general en `comun` (piezas comunes §1.0, extensión de `nucleo-comun`)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` (anexos B–G) y la respuesta a dev-6a (`~/ai-worktrees/_planes/piezas-comunes/respuesta-dev6a.md`, pedido #1 y hueco H4).
Entidad Hefesto. Rama `feature/nucleo-piezas-comunes-spec` (worktree `~/ai-worktrees/hefesto-piezas-comunes`).
**Depende de `nucleo-comun`**, que está sellado y en construcción: este plan **no** modifica su plan ni sus archivos; solo agrega archivos nuevos al módulo `presets/modulos/comun/`. Se construye cuando `nucleo-comun` tenga salida 0, y **antes** de `nucleo-articulos-documentos` y `nucleo-inventario`, que lo consumen.

## Diagnóstico

- **Dos numeradores distintos para lo mismo.**
  - `documentos` tenía su propia tabla `doc_secuencias` y su `Numerador` (`.superpowers/minimax/nucleo-articulos-documentos/plan.md:338,348-355` en la versión previa a esta corrección).
  - `inventario` numeraba las compras con `max()+1 … lockForUpdate` (`.superpowers/minimax/nucleo-inventario/plan.md:298` en la versión previa). Sobre un tenant sin compras, ese `SELECT … FOR UPDATE` toma un *gap lock* y lleva al deadlock 1213 que el mismo plan describe (`nucleo-inventario/plan.md:33`).
  - Mantenciones y soporte piden también un correlativo fuera de `documentos` (respuesta a dev-6a, pedido #1, `respuesta-dev6a.md:21`).
  - Decisión del arquitecto: una sola pieza, `Secuencias`, en `comun`, en un plan nuevo para no tocar `nucleo-comun` ya sellado.
- **Molde del módulo `comun`** (`.superpowers/minimax/nucleo-comun/plan.md`):
  - migraciones numeradas en `presets/modulos/comun/database/migrations/`: `0001_create_com_solicitudes_table.php` (`:337`), `0002_create_com_outbox_table.php` (`:409`) y `0003_create_com_transiciones_table.php` (`:510`). La siguiente libre es `0004`.
  - `tests/Generador/Modulos/Comun/Arranque.php` (`:76-80`) corre `migrate:fresh` con todas las migraciones del módulo y abre **una transacción por test**. Por eso la migración nueva entra sola en los tests, sin tocar el `Arranque`.
  - `ResolutorDeTenant::tenantActual(): ?string` y `TenantNoResuelto` (`:71`).
- **Patrón de bloqueo obligatorio** (`nucleo-inventario/plan.md:33`): `exists()` sin bloqueo → `insertOrIgnore` → `lockForUpdate()->first()`. Así nunca se hace `FOR UPDATE` sobre una fila inexistente.
- **Transacción del test y la regla «exige transacción».** Como el `Arranque` deja `DB::transactionLevel() === 1` durante todo el test, un test de «fuera de una transacción» tiene que salir antes de esa transacción. `Connection::rollBack()` no hace nada cuando el nivel ya es 0 (`vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php:273,282`), así que el test puede hacer `while (DB::transactionLevel() > 0) { DB::rollBack(); }` y el `rollBack` del `Arranque` al final queda inofensivo.
- **Test de concurrencia.** Es el que estaba en `nucleo-articulos-documentos/plan.md:427-448`; se mueve aquí y apunta a `com_secuencias`. En SQLite el bloqueo de fila no existe, así que sale *skipped* con un motivo explícito; lo corre el CI con MariaDB y Postgres.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un servicio con dos operaciones sobre una tabla; no hay variación de comportamiento ni jerarquía.

## Global

- Namespace `Hefesto\Modulos\Comun\Secuencias\`, carpeta `presets/modulos/comun/src/Secuencias/`.
- **No se tocan** `ComunServiceProvider`, el `Arranque` de comun ni ningún archivo creado por `nucleo-comun`. `Secuencias` es una clase concreta sin dependencias de constructor obligatorias: se resuelve con `app(Secuencias::class)` sin binding.
- Tests en `tests/Generador/Modulos/Comun/SecuenciasTest.php`, con el `Arranque` de comun.
- PHPStan nivel 8 completo, sin baseline ni `@phpstan-ignore`.
- Commits en español con `git commit --only -- <rutas>`, sin atribución a IA.
- Carga: todo lo pesado por `~/bin/carga-segura`, sin subir `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`. Nunca `pkill -f`. Sin docker en local.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de Pest local: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.

## Tarea 1 — `Secuencias::siguiente` y `fijarSiguiente`

**Archivos:**
- Migración `presets/modulos/comun/database/migrations/0004_create_com_secuencias_table.php`:
  - columnas `ulid id`, `string tenant_id 64`, `string clave 80`, `unsignedBigInteger siguiente`, timestamps;
  - `unique(['tenant_id','clave'])`.
- `src/Secuencias/Secuencias.php`:
  - **`siguiente(string $clave, int $inicio = 1): int`:**
    - exige `DB::transactionLevel() > 0`; si no, `\LogicException` («Secuencias::siguiente exige una transacción»). Así, si la transacción de quien llama se revierte, el número se devuelve y no queda hueco;
    - la clave debe calzar con `/\A[a-z][a-z0-9_.]*\z/` y medir a lo más 80; si no, `\InvalidArgumentException`. `$inicio < 1` también da `\InvalidArgumentException`;
    - el tenant sale de `ResolutorDeTenant`; si es null, `TenantNoResuelto`;
    - patrón del Diagnóstico: `exists()` sin bloqueo; si no existe, `insertOrIgnore` con `siguiente = $inicio` (id ULID nuevo y timestamps); luego `lockForUpdate()->first()`;
    - devuelve el `siguiente` leído y lo incrementa en 1 en la misma transacción;
    - `$inicio` solo cuenta al crear la fila; si ya existe, se ignora.
  - **`fijarSiguiente(string $clave, int $n): void`:**
    - abre su propia `DB::transaction` (se puede llamar fuera de una);
    - misma validación de clave y de tenant;
    - si `$n < 1`, o si la fila existe y `$n` es menor que su `siguiente`, lanza `\DomainException` («La secuencia no puede retroceder»). Igual al actual es válido y no cambia nada;
    - si la fila no existe, la crea con `siguiente = $n`; si existe, la actualiza bajo `lockForUpdate`, con el mismo patrón.
  - Prefijos y formatos (`COT-`, `TK-n`) **no** son de esta pieza: los pone quien llama.
- `presets/modulos/comun/README.md`: agregar una sección «Secuencias» con las dos operaciones, la convención de claves (`<modulo>.<cosa>`, p. ej. `doc.cotizacion`, `inv.compra`) y la regla de transacción. Es el único archivo existente de comun que se toca, y solo para agregar esa sección al final.

### Test de aceptación — `tests/Generador/Modulos/Comun/SecuenciasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Secuencias\Secuencias;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Comun\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $this->s = app(Secuencias::class);
});

it('entrega números consecutivos desde el inicio', function () {
    $r = DB::transaction(fn () => [
        $this->s->siguiente('doc.cotizacion', 1001),
        $this->s->siguiente('doc.cotizacion', 1001),
        $this->s->siguiente('doc.cotizacion'),
    ]);
    expect($r)->toBe([1001, 1002, 1003]);
});

it('cada clave y cada tenant llevan su propia secuencia', function () {
    DB::transaction(fn () => [$this->s->siguiente('inv.compra'), $this->s->siguiente('inv.compra')]);
    expect(DB::transaction(fn () => $this->s->siguiente('doc.boleta')))->toBe(1);
    Arranque::conTenant('B');
    expect(DB::transaction(fn () => $this->s->siguiente('inv.compra')))->toBe(1);
});

it('fuera de una transacción es un error de programación', function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack(); // sale de la transacción que abre el Arranque
    }
    $this->s->siguiente('doc.cotizacion');
})->throws(LogicException::class);

it('si la transacción de quien llama se revierte, el número se devuelve', function () {
    try {
        DB::transaction(function () {
            $this->s->siguiente('inv.compra');
            throw new RuntimeException('falla la vertical');
        });
    } catch (RuntimeException) {
    }
    expect(DB::transaction(fn () => $this->s->siguiente('inv.compra')))->toBe(1);
});

it('fijarSiguiente adelanta la secuencia y nunca la retrocede', function () {
    $this->s->fijarSiguiente('doc.boleta', 500);
    expect(DB::transaction(fn () => $this->s->siguiente('doc.boleta')))->toBe(500);
    $this->s->fijarSiguiente('doc.boleta', 501); // igual al siguiente: válido
    expect(fn () => $this->s->fijarSiguiente('doc.boleta', 100))->toThrow(DomainException::class, 'La secuencia no puede retroceder')
        ->and(fn () => $this->s->fijarSiguiente('doc.otra', 0))->toThrow(DomainException::class, 'La secuencia no puede retroceder');
    expect(DB::transaction(fn () => $this->s->siguiente('doc.boleta')))->toBe(501);
});

it('rechaza claves mal formadas y un inicio menor que 1', function (string $clave, int $inicio) {
    DB::transaction(fn () => $this->s->siguiente($clave, $inicio));
})->with([
    ['', 1],
    ['Doc.x', 1],
    ['1doc', 1],
    ['doc-x', 1],
    [str_repeat('a', 81), 1],
    ['doc.x', 0],
])->throws(InvalidArgumentException::class);

it('sin tenant no numera', function () {
    Arranque::conTenant(null);
    DB::transaction(fn () => $this->s->siguiente('doc.x'));
})->throws(TenantNoResuelto::class);

it('dos conexiones no obtienen el mismo número (bloqueo de fila)', function () {
    $driver = DB::connection()->getDriverName();
    if (! in_array($driver, ['mysql', 'mariadb', 'pgsql'], true)) {
        $this->markTestSkipped('Requiere bloqueo de fila real: corre en el CI con MariaDB y Postgres, no en SQLite.');
    }
    while (DB::transactionLevel() > 0) {
        DB::rollBack();
    }
    Arranque::conTenant('CONC');
    config(['database.connections.segunda' => config('database.connections.'.config('database.default'))]);
    DB::transaction(fn () => $this->s->siguiente('prueba.conc')); // crea la fila
    DB::beginTransaction();
    $a = $this->s->siguiente('prueba.conc');
    $segunda = DB::connection('segunda');
    $driver === 'pgsql' ? $segunda->statement("SET lock_timeout = '1s'") : $segunda->statement('SET SESSION innodb_lock_wait_timeout = 1');
    $segunda->beginTransaction();
    try {
        expect(fn () => $segunda->table('com_secuencias')->where('tenant_id', 'CONC')->where('clave', 'prueba.conc')->lockForUpdate()->first())
            ->toThrow(\Illuminate\Database\QueryException::class);
    } finally {
        $segunda->rollBack();
        DB::commit();
    }
    expect(DB::transaction(fn () => $this->s->siguiente('prueba.conc')))->toBe($a + 1);
    DB::table('com_secuencias')->where('tenant_id', 'CONC')->delete();
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-comun-secuencias 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun/SecuenciasTest.php'`
2. Implementar.
3. Verde: el mismo comando, sin `--rojo`. El caso de concurrencia sale *skipped* en SQLite; el constructor no lo cuenta como verde y lo anota en `reporte.md` como «cubierto por el CI».
4. `bash $S/verificar.sh nucleo-comun-secuencias 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun'` (la suite de comun sigue verde con la migración nueva).
5. `bash $S/verificar.sh nucleo-comun-secuencias 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
6. `bash $S/verificar.sh nucleo-comun-secuencias 1 './vendor/bin/pint --test presets/modulos/comun/src/Secuencias presets/modulos/comun/database/migrations/0004_create_com_secuencias_table.php tests/Generador/Modulos/Comun/SecuenciasTest.php'`
7. Commit: `feat(comun): secuencias correlativas por tenant y clave, sin huecos y con bloqueo de fila`.

## Verificación final

- `bash $S/verificar.sh nucleo-comun-secuencias final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun'`
- `bash $S/verificar.sh nucleo-comun-secuencias final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-comun-secuencias final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-secuencias final 'universal-pattern-detector --with-semgrep .'`

El bloqueo real entre dos conexiones lo corre el CI del PR con MariaDB y Postgres.

## Fuera de alcance

- Cambiar `nucleo-comun` (plan, provider o `Arranque`): está sellado.
- Prefijos, formatos y relleno con ceros: los pone cada consumidor (`documentos`, `inventario`, verticales).
- Migrar a `Secuencias` los numeradores de `documentos` e `inventario`: lo hacen sus propios planes (`nucleo-articulos-documentos` Tarea 4, `nucleo-inventario` Tarea 3).
- Calendario hábil (pedido #2): queda en soporte.
- Docker, navegador, subir el cupo de carga-segura, `pkill -f`.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
