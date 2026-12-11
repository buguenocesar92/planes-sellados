## Datos de cliente: no

# comun-tenant-update-masivo-r4: las escrituras masivas de un modelo con tenant no cruzan tenants

## Diagnóstico (léelo primero)

`PerteneceATenant` (`presets/modulos/comun/src/Tenancy/PerteneceATenant.php`) protege las escrituras **de instancia** que disparan eventos (`creating`, `updating` y `deleting`, con `TenantAjeno` desde #212/r9c). Las escrituras del query builder de Eloquent no disparan eventos, y además `withoutGlobalScopes()` quita el `TenantScope`. Hoy, con un modelo que usa el trait:

- `Modelo::withoutGlobalScopes()->update([...])`, `->delete()`, `->forceDelete()`, `->increment()`, `->decrement()`, `->incrementEach()`, `->decrementEach()` y `->touch()` escriben en **todas** las filas, de todos los tenants (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:1327-1450`, `1565-1584`). `forceDelete()` usa `$this->query` sin scopes aunque no se quiten.
- `Modelo::query()->update(['tenant_id' => 'B'])` mueve filas a otro tenant: el `TenantScope` filtra por el tenant actual, pero el valor nuevo no se revisa (el pedido original de dev-9c, 3-dic).
- `saveQuietly()` y `deleteQuietly()` de una fila traída sin scope saltan la guarda `TenantAjeno` (crítica de Codex de r9c).
- `insert`, `insertGetId`, `insertOrIgnore`, `insertOrIgnoreReturning`, `insertUsing` e `insertOrIgnoreUsing` van por `$passthru` (`Builder.php:110-144`) directo al query builder: aceptan cualquier `tenant_id`.
- `upsert` (`Builder.php:1340`) puede sobrescribir una fila de otro tenant que choque por clave única. `updateOrInsert`, `updateFrom` y `truncate` se reenvían por `__call` al query builder **sin scopes**.
- `caj_lotes_importacion`: la invariante «el lote no se borra» (r6c) solo cubre `delete()` de instancia; `LoteDeImportacion::query()->delete()`, `forceDelete()` y `deleteQuietly()` lo borran.
- `DB::table('<tabla de un modelo con tenant>')`, `->table(...)` sobre una conexión, `->toBase()`/`->getQuery()` seguidos de una escritura y el SQL crudo (`DB::update`, `DB::delete`, `DB::statement`…) saltan todo lo anterior. Hoy ningún `src/` de `presets/modulos` lo hace (`com_outbox`, `com_solicitudes` y `req_correlativos` no son tablas de modelos con el trait), y nada lo impide a futuro.
- Ojo: `Model::performInsert` (`Model.php:1632-1649`) y `insertAndSetId` (`Model.php:1724-1726`) escriben con `newModelQuery()`. Desde este carril todo `create`/`save` nuevo (no `saveOrIgnore`, que usa `toBase()`; lo cubre la Tarea 2 en `PerteneceATenant::performInsertOrIgnore`) de un modelo con el trait pasa por `TenantBuilder::insert` (ULID) o `TenantBuilder::insertGetId` (autoincremental: `LoteDeImportacion`). Por eso el verde de la Tarea 2 corre también comun y caja enteros.

**Por qué r4.** En r3 la Tarea 1 quedó commiteada (`7119fede`). La Tarea 2 se frenó en su verde: los dos casos de `saveOrIgnore` pasaban `filaNueva(...)` a `forceFill`, y `filaNueva` trae `monto`/`cantidad` como enteros. `DineroCast::set` (`presets/modulos/comun/src/Dinero/DineroCast.php:48-50`) rechaza un número suelto antes de llegar a `saveOrIgnore`. Es un error del plan, no del código. En r4 esos dos casos asignan solo `id`, `tenant_id` y `estado`, porque el rechazo ocurre antes del SQL y las demás columnas no se escriben. El trabajo de la T2 de r3 quedó apartado en `_planes/apartado-ctum-r3-t2/`.

**Por qué r3.** En r2, la Tarea 1 quedó en verde en Pest y Pint, pero el PHPStan del plan no podía salir con 0. Con rutas explícitas, PHPStan reporta como error los patrones de `ignoreErrors` que no se aplican a esas rutas («Ignored error pattern … was not matched»). Es un error del plan, no del código: en r3, PHPStan corre siempre completo. El constructor de r2 también encontró las anotaciones de tipos que PHPStan acepta, y r3 las fija (Tarea 1). El trabajo de r2 quedó apartado en `_planes/apartado-ctum-r2/`.

**Por qué r2.** En r1, la Tarea 1 se frenó en su verde (bloqueo del constructor, 12:54): `HasDeclarativeStateMachine::transition` (`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:63-76`) hace un UPDATE condicionado con `setKeysForSaveQuery($this->newModelQuery())` **antes** de `save()`. Con el `TenantBuilder` ese UPDATE queda acotado al tenant, devuelve 0 filas y `transition` lanza `TransitionDenied(invalid_from)` antes de que el `updating` lance `TenantAjeno`, así que `HistorialDeTransicionesTest > una transicion sobre una fila de otro tenant se rechaza y no deja historial` falla. La fila quedaba intacta, pero el error dejaba de decir «otro tenant». Error del plan, que no lo previó. r2 agrega a `PerteneceATenant` una guarda en `setKeysForSaveQuery` (punto 5 de la corrección). No toca el paquete `hefesto-php`. El trabajo de r1 quedó apartado en `_planes/apartado-ctum-t1/` y no se reutiliza.

**Corrección.** Un Builder propio, `TenantBuilder`, que el trait instala con `newEloquentBuilder` y que:
1. acota **toda** escritura de filas existentes al tenant resuelto, aunque se hayan quitado los scopes: `update`, `delete` (también el `onDelete` de `SoftDeletes`, que llama a `update`), `forceDelete`, `increment`, `decrement`, `incrementEach`, `decrementEach` y `touch`. Sin tenant resuelto lanza `TenantNoResuelto` y no toca nada. Como `Model::performUpdate` y `performDeleteOnModel` escriben con `newModelQuery()`, esto también cubre `saveQuietly` y `deleteQuietly`: una fila ajena queda intacta;
2. rechaza `tenant_id` con `TenantInmutable` en los valores de `update`, en la columna y los extras de `increment`, `decrement`, `incrementEach` y `decrementEach`, y en la columna de `touch`. La comparación normaliza el nombre: último segmento tras el punto, sin comillas ni acentos graves, en minúsculas (MariaDB no distingue mayúsculas en nombres de columna: `TENANT_ID` y `` `com_pruebas`.`tenant_id` `` también se rechazan);
3. en `insert`, `insertGetId`, `insertOrIgnore` e `insertOrIgnoreReturning`, completa el `tenant_id` que falta con el resuelto, lanza `TenantAjeno` si viene otro y `TenantNoResuelto` si no hay tenant;
4. no permite `upsert`, `updateOrInsert`, `updateFrom`, `truncate`, `insertUsing` ni `insertOrIgnoreUsing`: lanza `EscrituraMasivaNoPermitida` (nueva, subclase de `ViolacionDeTenant`). Ninguna se usa hoy sobre modelos con tenant en `presets/modulos/*/src`.

5. `PerteneceATenant` sobrescribe `setKeysForSaveQuery`, el método por el que pasa toda escritura **de instancia** sobre una fila existente: `performUpdate`, `performDeleteOnModel`, `SoftDeletes::runSoftDelete`/`forceDelete` de instancia, `increment`/`decrement`/`incrementEach` de instancia (`Model.php:1164`, `1346`, `1551`, `1887`; `SoftDeletes.php:124`) y el UPDATE de `transition`. Antes de acotar la consulta, aplica la misma guarda que `updating`: sin tenant resuelto, o con un `tenant_id` original vacío o distinto del resuelto, lanza `TenantAjeno`. Esta guarda no depende de los eventos, así que también cubre `saveQuietly` y `deleteQuietly`: sobre una fila ajena **lanzan** `TenantAjeno` en vez de no hacer nada en silencio. En la transición, la excepción salta dentro de la transacción de `transition`, que restaura el atributo y la relanza.

Además, `LoteDeImportacion` usa un `LoteDeImportacionBuilder` (subclase de `TenantBuilder`) cuyo `delete` y `forceDelete` lanzan la misma `LogicException` del `deleting`, y un candado de arquitectura prohíbe `DB::table` sobre las tablas de los modelos con el trait.

Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No uno nuevo: es el punto de extensión que Laravel ya ofrece (`newEloquentBuilder`), con una subclase. `LoteDeImportacionBuilder` especializa la misma clase.

## Reglas duras para el constructor (zona sensible: aislamiento por tenant. Construye **Codex** por la opción B: escribe solo código, en `workspace-write`; el script corre los `verificar.sh` y commitea. Revisa Opus, no Codex)

- Tocas solo las rutas de cada tarea.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>` (el script hace `git add` de las rutas de la tarea antes), en español y sin atribución a IA. El pre-commit del repo corre (Pint y PHPStan de los archivos staged). Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.
- El script exporta una `APP_KEY` nueva antes de cada comando. PHPStan corre con `env -u APP_KEY` a propósito.
- Tipos: PHPStan nivel 8 (el pre-commit lo corre sobre lo staged). No declares `?tipo` si el método nunca devuelve null (`return.unusedType` frena el commit). Todo parámetro `array` lleva docblock con su tipo de valores (`@param array<string, mixed> $values` para una fila o valores de update; `@param array<array-key, mixed> $values` con `@return list<array<string, mixed>>` en `filasDelTenant`). Las operaciones no permitidas declaran retorno `never`.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo-r4 2 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 7119fede HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: hecha en r3 (`7119fede`)

La Tarea 1 de r3 está commiteada (`7119fede`, verde en Pest, Pint y PHPStan completo). Este plan sigue desde la Tarea 2 sobre ese commit, con el mismo archivo de test que dejó la Tarea 1.

## Tarea 2: los insert completan o validan el tenant, y las escrituras que no se pueden acotar no se permiten

Rutas: `presets/modulos/comun/src/Tenancy/TenantBuilder.php`, `presets/modulos/comun/src/Tenancy/EscrituraMasivaNoPermitida.php` (nuevo), `presets/modulos/comun/src/Tenancy/PerteneceATenant.php`, `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php`.

**Tests (primero).** Agrega a los `use` de `TenantEscriturasMasivasTest.php` `use Hefesto\Modulos\Comun\Tenancy\EscrituraMasivaNoPermitida;` (`TenantAjeno` y `TenantNoResuelto` ya están desde la Tarea 1), y al final:

```php
function filaNueva(string $id, array $extra = []): array
{
    return $extra + ['id' => $id, 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0];
}

it('insert sin tenant_id usa el tenant resuelto', function () {
    Arranque::conTenant('A');
    ModeloDePrueba::query()->insert(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAA9'));
    ModeloDePrueba::query()->insert([filaNueva('01JAAAAAAAAAAAAAAAAAAAAAA7'), filaNueva('01JAAAAAAAAAAAAAAAAAAAAAA8')]);
    ModeloDePrueba::query()->insertOrIgnore(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAA6'));
    ModeloDePrueba::query()->insertGetId(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAA5'));
    $ids = ['01JAAAAAAAAAAAAAAAAAAAAAA5', '01JAAAAAAAAAAAAAAAAAAAAAA6', '01JAAAAAAAAAAAAAAAAAAAAAA7', '01JAAAAAAAAAAAAAAAAAAAAAA8', '01JAAAAAAAAAAAAAAAAAAAAAA9'];
    expect(DB::table('com_pruebas')->whereIn('id', $ids)->count())->toBe(5)
        ->and(DB::table('com_pruebas')->whereIn('id', $ids)->pluck('tenant_id')->unique()->values()->all())->toBe(['A']);
});

it('insert con un tenant_id distinto lanza TenantAjeno y no escribe', function () {
    Arranque::conTenant('A');
    expect(fn () => ModeloDePrueba::query()->insert(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC1', ['tenant_id' => 'B'])))->toThrow(TenantAjeno::class)
        ->and(fn () => ModeloDePrueba::query()->insert([filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC2'), filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC3', ['tenant_id' => 'B'])]))->toThrow(TenantAjeno::class)
        ->and(fn () => ModeloDePrueba::query()->insertOrIgnore(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC4', ['tenant_id' => 'B'])))->toThrow(TenantAjeno::class)
        ->and(fn () => ModeloDePrueba::query()->insertGetId(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC5', ['tenant_id' => 'B'])))->toThrow(TenantAjeno::class)
        ->and(fn () => ModeloDePrueba::query()->insertOrIgnoreReturning([filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC6', ['tenant_id' => 'B'])], ['id'], 'id'))->toThrow(TenantAjeno::class)
        ->and(fn () => ModeloDePrueba::withoutEvents(fn () => (new ModeloDePrueba)->forceFill(['id' => '01JAAAAAAAAAAAAAAAAAAAAAC7', 'tenant_id' => 'B', 'estado' => 'borrador'])->saveOrIgnore()))->toThrow(TenantAjeno::class);
    expect(DB::table('com_pruebas')->count())->toBe(3);
});

it('insert sin tenant resuelto lanza TenantNoResuelto', function () {
    Arranque::conTenant(null);
    expect(fn () => ModeloDePrueba::query()->insert(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAD1')))->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutEvents(fn () => (new ModeloDePrueba)->forceFill(['id' => '01JAAAAAAAAAAAAAAAAAAAAAD2', 'estado' => 'borrador'])->saveOrIgnore()))->toThrow(TenantNoResuelto::class);
    expect(DB::table('com_pruebas')->count())->toBe(3);
});

it('upsert, updateOrInsert, updateFrom, truncate e insertUsing no se permiten en un modelo con tenant', function () {
    Arranque::conTenant('A');
    expect(fn () => ModeloDePrueba::query()->upsert([filaNueva('01JAAAAAAAAAAAAAAAAAAAAAB1', ['tenant_id' => 'A', 'estado' => 'emitido'])], ['id'], ['estado']))->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::query()->updateOrInsert(['id' => '01JAAAAAAAAAAAAAAAAAAAAAB1'], ['estado' => 'emitido']))->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::query()->updateFrom(['estado' => 'emitido']))->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::query()->truncate())->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::truncate())->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::query()->insertUsing(['id'], DB::table('com_pruebas')->select('id')))->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(fn () => ModeloDePrueba::query()->insertOrIgnoreUsing(['id'], DB::table('com_pruebas')->select('id')))->toThrow(EscrituraMasivaNoPermitida::class)
        ->and(new EscrituraMasivaNoPermitida('x'))->toBeInstanceOf(\Hefesto\Modulos\Comun\Tenancy\ViolacionDeTenant::class);
    expect(DB::table('com_pruebas')->count())->toBe(3)
        ->and(DB::table('com_pruebas')->where('estado', 'emitido')->count())->toBe(0);
});
```

**Implementación.**
- `presets/modulos/comun/src/Tenancy/EscrituraMasivaNoPermitida.php`: `final class EscrituraMasivaNoPermitida extends ViolacionDeTenant {}`. Docblock: una escritura que el `TenantBuilder` no puede acotar a un tenant.
- En `TenantBuilder`:
  - `private function filaDelTenant(array $fila): array` (`@param array<string, mixed> $fila`, `@return array<string, mixed>`): sin tenant resuelto, lanza `new TenantNoResuelto('No se pudo resolver el tenant de la petición.')`. Si ninguna clave es columna de tenant (`esColumnaTenant`), le agrega `tenant_id` con el resuelto; si alguna lo es y su valor no es el resuelto, lanza `new TenantAjeno('El registro pertenece a otro tenant.')`. Devuelve **una fila** (no una lista).
  - `private function filasDelTenant(array $values): array` (`@param array<array-key, mixed> $values`, `@return list<array<string, mixed>>`): si `$values` está vacío, devuelve `[]`. Si la primera fila no es un array, trata `$values` como una sola fila. Aplica `filaDelTenant` a **todas** las filas antes de devolverlas: si una falla, no se escribe ninguna.
  - `insert(array $values): bool`, `insertOrIgnore(array $values): int` e `insertOrIgnoreReturning(array $values, array $returning = ['*'], array|string|null $uniqueBy = null): \Illuminate\Support\Collection`: llaman al método homónimo de `clone $this->query` con `filasDelTenant($values)`.
  - `insertGetId(array $values, $sequence = null): int|string`: llama a `insertGetId` de `clone $this->query` con `filaDelTenant($values)` (**una sola fila**, como espera `Query\Builder::insertGetId`; `Model::insertAndSetId` la usa en cada `create` de `LoteDeImportacion`).
  - `filaDelTenant` es **pública** (`public function filaDelTenant(array $fila): array`), porque la usa `PerteneceATenant`.
  - `PerteneceATenant`: sobrescribe `protected function performInsertOrIgnore(\Illuminate\Database\Eloquent\Builder $query, array|string|null $uniqueBy)` (mismo docblock que `Model.php:1670-1676`). `Model::saveOrIgnore` (`Model.php:1465`) escribe con `$query->toBase()->insertOrIgnoreReturning(...)` (`Model.php:1693`) y no pasa por el `TenantBuilder`; sin eventos, `creating` no valida el tenant. Antes de `return parent::performInsertOrIgnore($query, $uniqueBy);`, valida `tenant_id` igual que `filaDelTenant`: si `$query` es un `TenantBuilder`, `$this->setRawAttributes($query->filaDelTenant($this->getAttributes()))`; si no, lanza `LogicException('El modelo con tenant no usa el TenantBuilder.')`. Así, sin tenant lanza `TenantNoResuelto`, con otro tenant `TenantAjeno`, y sin `tenant_id` lo completa. Los tests prueban solo los rechazos, que no llegan a SQL: `insertOrIgnoreReturning` no está en todas las gramáticas (MariaDB), y el CI corre esta suite también allí.
  - `upsert(array $values, $uniqueBy, $update = null): never`, `updateOrInsert(array $attributes, array|callable $values = []): never`, `updateFrom(array $values): never`, `truncate(): never`, `insertUsing(array $columns, $query): never` e `insertOrIgnoreUsing(array $columns, $query): never`: lanzan `new EscrituraMasivaNoPermitida('La operación «<nombre>» no se permite en un modelo con tenant.')`, con el nombre de cada una. Docblock de una línea en cada una: por qué no se puede acotar (`upsert` sobrescribe por clave única sin mirar el tenant; las demás van al query builder sin scopes o desde una subconsulta).

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo-r4 2 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php --filter "insert sin tenant_id|insert con un tenant_id distinto|insert sin tenant resuelto|no se permiten en un modelo con tenant" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +4 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "NOT NULL constraint failed: com_pruebas.tenant_id" "$o.l" && grep -qE "TenantAjeno. not thrown[.]" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantEscriturasMasivasTest > it " "$o.l")" = 4 && ! grep -qE "(ParseError|Call to undefined|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r4 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r4 2 './vendor/bin/pint --test presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php'
bash $S/verificar.sh comun-tenant-update-masivo-r4 2 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Criterios de aceptación:
- **Rojo:** exactamente 4 fallos, de este archivo. El insert sin `tenant_id` hoy choca con la columna `NOT NULL` (`NOT NULL constraint failed: com_pruebas.tenant_id`: es el defecto, por eso este rojo no excluye `SQLSTATE`). El insert con otro tenant hoy no lanza («TenantAjeno" not thrown»).
- **Verde:** todo `TenantEscriturasMasivasTest.php`, más `TenantTest`, `HistorialDeTransicionesTest`, `IndiceDeBusquedaTest` y toda la suite de caja (donde `create` de `LoteDeImportacion` pasa por `insertGetId`), salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan completo:** salen con 0.

Commit: `fix(comun): los insert de un modelo con tenant completan o validan el tenant, y upsert, truncate y similares no se permiten`

## Tarea 3: el lote de importación tampoco se borra en masa ni con deleteQuietly

Rutas: `presets/modulos/caja/src/Models/LoteDeImportacion.php`, `presets/modulos/caja/src/Models/LoteDeImportacionBuilder.php` (nuevo), `tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php` (nuevo).

**Test (primero; no toques `presets/` todavía).** Crea `tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Models\LoteDeImportacion;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    DB::table('caj_lotes_importacion')->insert([
        'tenant_id' => 'A', 'origen' => 'csv', 'creado_por' => 'actor-1', 'created_at' => now(), 'updated_at' => now(),
    ]);
});

it('un lote no se borra en masa, ni con forceDelete ni con deleteQuietly', function () {
    $mensaje = 'Un lote de importación no se borra';
    expect(fn () => LoteDeImportacion::query()->delete())->toThrow(LogicException::class, $mensaje)
        ->and(fn () => LoteDeImportacion::query()->forceDelete())->toThrow(LogicException::class, $mensaje)
        ->and(fn () => LoteDeImportacion::query()->firstOrFail()->deleteQuietly())->toThrow(LogicException::class, $mensaje);
    expect(DB::table('caj_lotes_importacion')->count())->toBe(1);
});
```

**Implementación.**
- `presets/modulos/caja/src/Models/LoteDeImportacionBuilder.php`: `final class LoteDeImportacionBuilder extends TenantBuilder`, con `@extends TenantBuilder<LoteDeImportacion>`. `delete()` y `forceDelete()` lanzan `new \LogicException('Un lote de importación no se borra: es el causante de sus cobros')` (el mismo texto del `deleting` del modelo). Docblock: cierra la invariante para las escrituras del builder, que no disparan `deleting`; `deleteQuietly()` también pasa por aquí.
- `LoteDeImportacion`: agrega `public function newEloquentBuilder($query): LoteDeImportacionBuilder` que devuelve `new LoteDeImportacionBuilder($query)` (`@param \Illuminate\Database\Query\Builder $query`; si PHPStan pide el template, `@return LoteDeImportacionBuilder` basta porque la clase es final y fija `TModel`). El `deleting` existente se queda.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo-r4 3 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/caja/src/Models)" || { echo "Models de caja tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Caja.LoteNoSeBorraEnMasaTest > it un lote no se borra en masa" "$o.l" && grep -qE "LogicException. not thrown[.]" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r4 3 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r4 3 './vendor/bin/pint --test presets/modulos/caja/src/Models tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php'
bash $S/verificar.sh comun-tenant-update-masivo-r4 3 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Criterios de aceptación:
- **Rojo:** 1 fallo, por nombre: el `delete()` masivo hoy borra («LogicException" not thrown»).
- **Verde:** toda la suite de caja sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan completo:** salen con 0.

Commit: `fix(caja): el lote de importación tampoco se borra en masa ni con deleteQuietly`

## Tarea 4: candado de arquitectura contra las escrituras que saltan el TenantBuilder

Rutas: `tests/Generador/Modulos/Comun/TenantArquitecturaTest.php`.

Esta tarea solo agrega tests, así que el rojo es **en el sitio, después del commit**: se planta un infractor temporal y el candado tiene que fallar por él.

**Tests.** Agrega al final de `TenantArquitecturaTest.php`:

```php
/**
 * Tablas de los modelos de `presets/modulos/*\/src` que usan `PerteneceATenant`.
 *
 * @return list<string>
 */
function comunTablasConTenant(): array
{
    $tablas = [];
    foreach (Finder::create()->files()->name('*.php')->in(base_path('presets/modulos'))->path('/(^|\/)src\//') as $archivo) {
        $codigo = $archivo->getContents();
        if (str_contains($codigo, 'use PerteneceATenant;') && preg_match('/protected \$table = [\'"]([a-z0-9_]+)[\'"]/', $codigo, $m) === 1) {
            $tablas[] = $m[1];
        }
    }
    sort($tablas);

    return $tablas;
}

/**
 * Escrituras que saltan el `TenantScope` y el `TenantBuilder`: `DB::table` o
 * `->table` sobre una tabla con tenant, `toBase()`/`getQuery()` seguidos de una
 * escritura, y SQL crudo (`DB::update`, `DB::delete`, `DB::insert`,
 * `DB::statement`, `DB::affectingStatement`, `DB::unprepared`) que nombra una
 * tabla con tenant.
 *
 * @param  list<string>  $tablas
 */
function comunEscrituraSinTenantBuilder(string $codigo, array $tablas): bool
{
    preg_match_all('/(?:DB::|->)table\(\s*[\'"]([a-z0-9_]+)[\'"]/', $codigo, $m);
    if (array_intersect($m[1], $tablas) !== []) {
        return true;
    }
    if (preg_match('/->(?:toBase|getQuery)\(\)\s*->\s*(?:update|delete|insert\w*|increment\w*|decrement\w*|upsert|updateOrInsert|updateFrom|truncate)\b/', $codigo) === 1) {
        return true;
    }
    preg_match_all('/DB::(?:update|delete|insert|statement|affectingStatement|unprepared)\(\s*([\'"])(.*?)\1/s', $codigo, $crudo);
    foreach ($crudo[2] as $sql) {
        foreach ($tablas as $tabla) {
            if (preg_match('/\b'.preg_quote($tabla, '/').'\b/i', $sql) === 1) {
                return true;
            }
        }
    }

    return false;
}

it('hay tablas de modelos con tenant que vigilar', function () {
    expect(comunTablasConTenant())->toContain('com_transiciones', 'caj_cobros', 'caj_lotes_importacion');
});

it('ningun modulo escribe en la tabla de un modelo con tenant saltando el TenantBuilder', function () {
    $tablas = comunTablasConTenant();
    $archivos = Finder::create()->files()->name('*.php')->in(base_path('presets/modulos'))->path('/(^|\/)src\//');

    $infractores = [];
    foreach ($archivos as $archivo) {
        if (comunEscrituraSinTenantBuilder($archivo->getContents(), $tablas)) {
            $infractores[] = $archivo->getRelativePathname();
        }
    }

    expect($infractores)->toBe([], 'Escritura que salta el TenantBuilder en: '.implode(', ', $infractores)
        .'. DB::table, ->table, toBase()/getQuery() y el SQL crudo saltan el TenantScope y el TenantBuilder: usa el modelo.');
});

it('el candado detecta las escrituras que saltan el TenantBuilder y deja pasar las demas', function () {
    $t = ['caj_cobros'];
    expect(comunEscrituraSinTenantBuilder("DB::table('caj_cobros')->where('id', 1)->delete();", $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder('DB::table("caj_cobros")->get();', $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder("DB::connection('otra')->table('caj_cobros')->update([]);", $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder('Cobro::query()->withoutGlobalScopes()->toBase()->update([]);', $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder('$q->getQuery()->delete();', $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder("DB::update('update caj_cobros set tenant_id = ?', ['B']);", $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder("DB::statement('DELETE FROM CAJ_COBROS');", $t))->toBeTrue()
        ->and(comunEscrituraSinTenantBuilder("DB::table('com_outbox')->update([]);", $t))->toBeFalse()
        ->and(comunEscrituraSinTenantBuilder("DB::update('update com_outbox set intentos = 1');", $t))->toBeFalse()
        ->and(comunEscrituraSinTenantBuilder('Cobro::query()->update([]); $q->toBase()->get();', $t))->toBeFalse();
});
```

`com_outbox`, `com_solicitudes` y `req_correlativos` tienen `tenant_id` pero no son tablas de modelos con el trait: su código maneja el tenant de forma explícita y queda fuera del candado.

Verificación (el script commitea la tarea **antes** del rojo):

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo-r4 4 --rojo 'test -z "$(git status --porcelain --untracked-files=all)" || { echo "el árbol no está limpio: no se planta el infractor"; exit 0; }; F=presets/modulos/caja/src/InfractorTemporal.php; trap "rm -f $F" EXIT; echo "<?php DB::table(\"caj_cobros\")->get();" > $F; o=$(mktemp); COLUMNS=400 ~/bin/carga-segura ctum-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantArquitecturaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantArquitecturaTest > it ningun modulo escribe en la tabla de un modelo con tenant saltando el TenantBuilder" "$o.l" && grep -qF "caja/src/InfractorTemporal.php" "$o.l" && ! grep -qE "(ParseError|Call to undefined|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r4 4 'test ! -e presets/modulos/caja/src/InfractorTemporal.php && test -z "$(git status --porcelain --untracked-files=all)"'
bash $S/verificar.sh comun-tenant-update-masivo-r4 4 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r4 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh comun-tenant-update-masivo-r4 4 './vendor/bin/pint --test presets/modulos/comun/src presets/modulos/caja/src tests/Generador/Modulos/Comun tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo** (en el sitio, con la tarea ya commiteada): con el infractor temporal plantado, el candado falla exactamente 1 caso, por nombre, y nombra `caja/src/InfractorTemporal.php`. El `trap` borra el infractor al salir; el bloque siguiente comprueba que no quedó.
- **Verde:** la suite de comun (los archivos de r9c más `TenantEscriturasMasivasTest`) y toda la de caja, en un solo proceso, salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **PHPStan y pint:** salen con 0.

Commit: `test(comun): candado de arquitectura contra las escrituras que saltan el TenantBuilder`

## Verificación final

- `bash $S/verificar.sh comun-tenant-update-masivo-r4 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh comun-tenant-update-masivo-r4 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh comun-tenant-update-masivo-r4 final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/comun-tenant-update-masivo` y abrir su PR, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh comun-tenant-update-masivo-r4 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (aislamiento por tenant). Construye Codex por la opción B, así que no revisan Codex ni Copilot. Revisa Opus (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`; si el arnés elige otro modelo de Claude, el informe lo dice). Gemini queda fuera de la cadena (regla de Brain, 4-dic).

## Fuera de alcance

- Un trigger de base (MariaDB y Postgres) que impida cambiar `tenant_id`: el `TenantBuilder` cubre las escrituras que pasan por el builder de Eloquent, y el candado de la Tarea 4 cubre, en los módulos, las que lo saltan (`DB::table`, `->table`, `toBase()`/`getQuery()` seguidos de una escritura, SQL crudo con literal). Un candado por regex no prueba ausencia: SQL armado en variables queda fuera,. Un trigger exige migraciones por motor y va en su propio carril si Brain lo pide.
- `DB::table` y SQL crudo **fuera** de `presets/modulos/*/src` (la app generada, seeders, tests).
- Las tablas con `tenant_id` que no son de modelos con el trait (`com_outbox`, `com_solicitudes`, `req_correlativos`): su código maneja el tenant de forma explícita.
- **Deuda explícita:** `requerimientos` (`Requerimiento`, `RequerimientoClarificacion`, `RequerimientoEvento`, `RequerimientoTraza`, `RequerimientoVersion`) usa su propio `TenantScope`, no `PerteneceATenant`, y ya hay `withoutGlobalScopes()` sobre esos modelos (`VencerEmergencias.php:29-34`, `RequerimientoTransiciones.php:103,148`, `ProbanzaRequerimientoService.php:182`). Queda fuera del `TenantBuilder` y del candado. Va en su propio carril (migrar `requerimientos` a `PerteneceATenant` o darle un builder equivalente).
- Lecturas: siguen acotadas por el `TenantScope`. Este carril trata las escrituras.

## Crítica para sellar

Crítica de Opus en solo lectura, hecha sobre r2 (r3 y r4 solo cambian lo de abajo). Codex no tiene cuota hasta las 15:49 del 4-dic, y dev-8e autorizó que esta crítica valga para sellar. Cómo quedó cada objeción:
1. **PHPStan del trait.** PHPStan sobre `Tenancy` solo no analiza el trait. En las Tareas 1 y 2 se agregan los fixtures de comun y los modelos de caja.
2. **`touch` con una lista.** Se rechaza con `rechazarTenant(Arr::wrap($column ?? []))`, y el test cubre `touch(['estado', 'tenant_id'])`.
3. **`saveOrIgnore`.** Se salta el `TenantBuilder` porque usa `toBase()`. `PerteneceATenant::performInsertOrIgnore` valida con `filaDelTenant`, que ahora es pública. El test cubre otro tenant y la falta de tenant con `withoutEvents`, y el diagnóstico quedó corregido.
4. **`requerimientos`.** Su propio `TenantScope` y sus `withoutGlobalScopes` quedan como deuda explícita en «Fuera de alcance», con su propio carril.
5. **Sin tenant resuelto.** Las escrituras masivas lanzan `TenantNoResuelto` en vez de devolver 0, igual que los `insert`. El test y el docblock quedaron ajustados.

r3: el PHPStan de las Tareas 1 a 3 corre completo. Con rutas siempre reportaba un error («Ignored error pattern … not matched»).
r4: la Tarea 1 ya está hecha (`7119fede`). En los dos casos de `saveOrIgnore`, `forceFill` recibe solo `id`, `tenant_id` y `estado`, porque `DineroCast` rechazaba los enteros de `filaNueva` antes de llegar a la guarda.

## Anexo: veredicto literal de Opus (4-dic, Codex sin cuota)

Archivo `critica-opus.txt`, sha256 `e9f81d6bd4cd14a962ba2a82e11fcff16685b3d60497b4dce45bbbd418ef4c60`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
**Crítica del plan `comun-tenant-update-masivo-r2`**

Las citas del diagnóstico coinciden con el código: `Builder.php:110-144`, `1327-1450`, `1565-1584` y `2333-2365`; `Model.php:1164`, `1346`, `1551`, `1586-1597`, `1632-1649`, `1724-1726` y `1887`; `SoftDeletes.php:124`; y `HasDeclarativeStateMachine.php:63-76`.

También revisé los rojos y no encontré problemas:
- Los filtros seleccionan 8, 4 y 1 casos.
- Cada caso falla en HEAD por el defecto esperado: devuelve 3 filas en vez de 2, «X not thrown» o `NOT NULL constraint failed`.
- El rojo de la Tarea 4 deja exactamente 1 fallo, porque el candado antiguo no detecta el infractor.
- `com_pruebas` no usa `SoftDeletes`, tiene `timestamps()` y `tenant_id NOT NULL`, como suponen los tests.

Quedan estas objeciones:

**1. PHPStan sobre `Tenancy` no revisa el trait** (Tareas 1 y 2)
- **Qué:** `phpstan analyse … presets/modulos/comun/src/Tenancy` recibe solo esa ruta, donde ninguna clase usa `PerteneceATenant`. PHPStan analiza un trait solo dentro de las clases que lo usan.
- **Por qué importa:** el propio `phpstan.neon` agrega `tests/Generador/Modulos/Comun/Fixtures` para evitarlo: «sin ellos PHPStan no ve que `PerteneceATenant` lo usa nadie y marca el trait como no analizado». El comando falla por `trait.unused` o sale con 0 sin haber revisado `setKeysForSaveQuery` ni `newEloquentBuilder`. Esos son justo los genéricos que el plan pide verificar, y la salida de respaldo que propone nunca se activaría. El fallo aparecería recién en el PHPStan completo de la Tarea 4, con todo ya commiteado.
- **Corrección:** en las Tareas 1 y 2, usar `env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/Fixtures presets/modulos/caja/src/Models`.

**2. `touch()` con una lista de columnas puede saltarse el rechazo, y ningún test lo detecta** (Tarea 1)
- **Qué:** el padre acepta `array|string|null` y aplica `Arr::wrap($column)` (`Builder.php:1371-1374`). El plan solo dice «rechaza `$column` si es de tenant», y `esColumnaTenant(string)` recibe un string.
- **Por qué importa:** una implementación natural, como `is_string($column) && esColumnaTenant($column)`, deja pasar `touch(['tenant_id'])`, que escribe una fecha en `tenant_id` de todas las filas acotadas. El test solo prueba `touch('tenant_id')`.
- **Corrección:**
  - Especificar `rechazarTenant(Arr::wrap($column ?? []))`.
  - Agregar al test «rechazan tenant_id» `->and(fn () => ModeloDePrueba::query()->touch(['estado', 'tenant_id']))->toThrow(TenantInmutable::class)`.

**3. `saveOrIgnore` no pasa por el `TenantBuilder`** (falla del diagnóstico y hueco de alcance)
- **Qué:** el plan afirma que todo `create`/`save` nuevo pasa por `TenantBuilder::insert` o `insertGetId`. Es falso para `Model::saveOrIgnore` (`Model.php:1465`): `performInsertOrIgnore` escribe con `$query->toBase()->insertOrIgnoreReturning(...)` (`Model.php:1693`) y no llama al `insertOrIgnoreReturning` del builder.
- **Por qué importa:** con los eventos encendidos, `creating` valida el tenant. Con los eventos silenciados, `ModeloDePrueba::withoutEvents(fn () => (new ModeloDePrueba)->forceFill(['tenant_id' => 'B', …])->saveOrIgnore())` inserta la fila en el tenant B.
- **Corrección:** en `PerteneceATenant`, sobrescribir `performInsertOrIgnore(Builder $query, array|string|null $uniqueBy)`. Debe validar o completar `tenant_id` igual que `filaDelTenant`, antes de llamar a `parent::`. Agregar un test con `withoutEvents` y `saveOrIgnore` hacia otro tenant. Si no se arregla, al menos llevarlo a «Fuera de alcance» y corregir la frase del diagnóstico.

**4. «Fuera de alcance» no menciona las tablas de `requerimientos` que manejan tenant con su propio scope**
- **Qué:** `Requerimiento`, `RequerimientoClarificacion`, `RequerimientoEvento`, `RequerimientoTraza` y `RequerimientoVersion` usan `Hefesto\Modulos\Requerimientos\Tenancy\TenantScope` o el scope `'tenant'`, no `PerteneceATenant`.
- **Por qué importa:** quedan fuera del `TenantBuilder` y del candado de la Tarea 4, que solo detecta `use PerteneceATenant;`. Además, ya hay código con `withoutGlobalScopes()` sobre ellos (`requerimientos/src/Consola/VencerEmergencias.php:29-34`, `Transiciones/RequerimientoTransiciones.php:103,148`, `Probanza/ProbanzaRequerimientoService.php:182`). La lista de «tablas con `tenant_id` que no son de modelos con el trait» (`com_outbox`, `com_solicitudes`, `req_correlativos`) da a entender que no hay más.
- **Corrección:** listar `req_requerimientos` y sus tablas hijas en «Fuera de alcance» como deuda explícita, con su propio carril.

**5. Riesgo de datos aceptado en silencio: sin tenant resuelto, las escrituras masivas devuelven 0** (no bloquea)
- **Qué:** un comando o job futuro que corra sin `TenantFijo` no escribiría nada y no avisaría. Los `insert`, en cambio, lanzan `TenantNoResuelto`.
- **Corrección propuesta:** en `update`, `delete`, `forceDelete`, `increment*`, `decrement*` y `touch`, lanzar `TenantNoResuelto` en vez de aplicar `whereRaw('1 = 0')`. Así fallan igual que los `insert`. Si se mantiene el diseño actual, que el docblock lo diga, como el plan ya prevé. Esto cambiaría el test «sin tenant resuelto las escrituras masivas no tocan nada», que hoy espera 0.

CRITICA: OBJECIONES
````

PLAN_LISTO
