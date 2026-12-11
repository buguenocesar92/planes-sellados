## Datos de cliente: no

# comun-tenant-update-masivo: las escrituras masivas de un modelo con tenant no cruzan tenants

## Diagnóstico (léelo primero)

`PerteneceATenant` (`presets/modulos/comun/src/Tenancy/PerteneceATenant.php`) protege las escrituras **de instancia** que disparan eventos (`creating`, `updating` y `deleting`, con `TenantAjeno` desde #212/r9c). Las escrituras del query builder de Eloquent no disparan eventos, y además `withoutGlobalScopes()` quita el `TenantScope`. Hoy, con un modelo que usa el trait:

- `Modelo::withoutGlobalScopes()->update([...])`, `->delete()`, `->forceDelete()`, `->increment()`, `->decrement()`, `->incrementEach()`, `->decrementEach()` y `->touch()` escriben en **todas** las filas, de todos los tenants (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:1327-1450`, `1565-1584`). `forceDelete()` usa `$this->query` sin scopes aunque no se quiten.
- `Modelo::query()->update(['tenant_id' => 'B'])` mueve filas a otro tenant: el `TenantScope` filtra por el tenant actual, pero el valor nuevo no se revisa (el pedido original de dev-9c, 3-dic).
- `saveQuietly()` y `deleteQuietly()` de una fila traída sin scope saltan la guarda `TenantAjeno` (crítica de Codex de r9c).
- `insert`, `insertGetId`, `insertOrIgnore`, `insertOrIgnoreReturning`, `insertUsing` e `insertOrIgnoreUsing` van por `$passthru` (`Builder.php:110-144`) directo al query builder: aceptan cualquier `tenant_id`.
- `upsert` (`Builder.php:1340`) puede sobrescribir una fila de otro tenant que choque por clave única. `updateOrInsert`, `updateFrom` y `truncate` se reenvían por `__call` al query builder **sin scopes**.
- `caj_lotes_importacion`: la invariante «el lote no se borra» (r6c) solo cubre `delete()` de instancia; `LoteDeImportacion::query()->delete()`, `forceDelete()` y `deleteQuietly()` lo borran.
- `DB::table('<tabla de un modelo con tenant>')`, `->table(...)` sobre una conexión, `->toBase()`/`->getQuery()` seguidos de una escritura y el SQL crudo (`DB::update`, `DB::delete`, `DB::statement`…) saltan todo lo anterior. Hoy ningún `src/` de `presets/modulos` lo hace (`com_outbox`, `com_solicitudes` y `req_correlativos` no son tablas de modelos con el trait), y nada lo impide a futuro.
- Ojo: `Model::performInsert` (`Model.php:1632-1649`) y `insertAndSetId` (`Model.php:1724-1726`) escriben con `newModelQuery()`. Desde este carril **todo `create`/`save` nuevo** de un modelo con el trait pasa por `TenantBuilder::insert` (ULID) o `TenantBuilder::insertGetId` (autoincremental: `LoteDeImportacion`). Por eso el verde de la Tarea 2 corre también comun y caja enteros.

**Corrección.** Un Builder propio, `TenantBuilder`, que el trait instala con `newEloquentBuilder` y que:
1. acota **toda** escritura de filas existentes al tenant resuelto, aunque se hayan quitado los scopes: `update`, `delete` (también el `onDelete` de `SoftDeletes`, que llama a `update`), `forceDelete`, `increment`, `decrement`, `incrementEach`, `decrementEach` y `touch`. Sin tenant resuelto no toca nada (`whereRaw('1 = 0')`, como `TenantScope`). Como `Model::performUpdate` y `performDeleteOnModel` escriben con `newModelQuery()`, esto también cubre `saveQuietly` y `deleteQuietly`: una fila ajena queda intacta;
2. rechaza `tenant_id` con `TenantInmutable` en los valores de `update`, en la columna y los extras de `increment`, `decrement`, `incrementEach` y `decrementEach`, y en la columna de `touch`. La comparación normaliza el nombre: último segmento tras el punto, sin comillas ni acentos graves, en minúsculas (MariaDB no distingue mayúsculas en nombres de columna: `TENANT_ID` y `` `com_pruebas`.`tenant_id` `` también se rechazan);
3. en `insert`, `insertGetId`, `insertOrIgnore` e `insertOrIgnoreReturning`, completa el `tenant_id` que falta con el resuelto, lanza `TenantAjeno` si viene otro y `TenantNoResuelto` si no hay tenant;
4. no permite `upsert`, `updateOrInsert`, `updateFrom`, `truncate`, `insertUsing` ni `insertOrIgnoreUsing`: lanza `EscrituraMasivaNoPermitida` (nueva, subclase de `ViolacionDeTenant`). Ninguna se usa hoy sobre modelos con tenant en `presets/modulos/*/src`.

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
bash $S/verificar.sh comun-tenant-update-masivo 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 792762d3 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: las escrituras de filas existentes quedan acotadas al tenant y no cambian tenant_id

Rutas: `presets/modulos/comun/src/Tenancy/TenantBuilder.php` (nuevo), `presets/modulos/comun/src/Tenancy/PerteneceATenant.php`, `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php` (nuevo).

**Tests (primero; no toques `presets/` todavía).** Crea `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Busqueda\IndiceDeBusqueda;
use Hefesto\Modulos\Comun\Tenancy\TenantInmutable;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Comun\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

beforeEach(function () {
    Arranque::preparar();
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('m', 32))]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    DB::table('com_pruebas')->insert([
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAA1', 'tenant_id' => 'A', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAA2', 'tenant_id' => 'A', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAB1', 'tenant_id' => 'B', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
    ]);
});

function filaB1(): ?stdClass
{
    return DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAB1')->first();
}

it('update masivo sin scope solo toca filas del tenant resuelto', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::withoutGlobalScopes()->update(['estado' => 'emitido']))->toBe(2)
        ->and(filaB1()->estado)->toBe('borrador');
});

it('delete masivo sin scope solo borra filas del tenant resuelto', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::withoutGlobalScopes()->delete())->toBe(2)
        ->and(filaB1())->not->toBeNull();
});

it('forceDelete sin scope solo borra filas del tenant resuelto', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::withoutGlobalScopes()->forceDelete())->toBe(2)
        ->and(filaB1())->not->toBeNull();
});

it('increment y decrement sin scope solo tocan filas del tenant resuelto', function () {
    Arranque::conTenant('A');
    ModeloDePrueba::withoutGlobalScopes()->increment('monto', 5);
    ModeloDePrueba::withoutGlobalScopes()->decrement('cantidad', 2);
    ModeloDePrueba::withoutGlobalScopes()->incrementEach(['monto' => 1]);
    ModeloDePrueba::withoutGlobalScopes()->decrementEach(['cantidad' => 1]);
    $a1 = DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAA1')->first();
    expect((int) filaB1()->monto)->toBe(0)
        ->and((int) filaB1()->cantidad)->toBe(0)
        ->and((int) $a1->monto)->toBe(6)
        ->and((int) $a1->cantidad)->toBe(-3);
});

it('touch sin scope solo toca filas del tenant resuelto', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::withoutGlobalScopes()->touch())->toBe(2)
        ->and(filaB1()->updated_at)->toBeNull();
});

it('update e increment rechazan tenant_id en los valores', function () {
    Arranque::conTenant('A');
    expect(fn () => ModeloDePrueba::query()->update(['tenant_id' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->update(['com_pruebas.tenant_id' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->update(['TENANT_ID' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->update(['`com_pruebas`.`Tenant_Id`' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->touch('tenant_id'))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->increment('tenant_id'))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->decrement('TENANT_ID'))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->incrementEach(['tenant_id' => 1]))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->increment('monto', 1, ['tenant_id' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->decrement('monto', 1, ['tenant_id' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->incrementEach(['monto' => 1], ['tenant_id' => 'B']))->toThrow(TenantInmutable::class)
        ->and(fn () => ModeloDePrueba::query()->decrementEach(['monto' => 1], ['tenant_id' => 'B']))->toThrow(TenantInmutable::class);
    expect(DB::table('com_pruebas')->where('tenant_id', 'A')->count())->toBe(2)
        ->and(DB::table('com_pruebas')->where('tenant_id', 'B')->count())->toBe(1);
});

it('sin tenant resuelto las escrituras masivas no tocan nada', function () {
    Arranque::conTenant(null);
    expect(ModeloDePrueba::withoutGlobalScopes()->update(['estado' => 'emitido']))->toBe(0)
        ->and(ModeloDePrueba::withoutGlobalScopes()->increment('monto'))->toBe(0)
        ->and(ModeloDePrueba::withoutGlobalScopes()->delete())->toBe(0)
        ->and(DB::table('com_pruebas')->count())->toBe(3)
        ->and(DB::table('com_pruebas')->where('estado', 'emitido')->count())->toBe(0);
});

it('saveQuietly y deleteQuietly de una fila ajena no la tocan', function () {
    Arranque::conTenant('A');
    $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
    $ajena->forceFill(['estado' => 'emitido'])->saveQuietly();
    $ajena->deleteQuietly();
    expect(filaB1())->not->toBeNull()
        ->and(filaB1()->estado)->toBe('borrador');
});

it('las escrituras del tenant propio siguen funcionando', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::query()->update(['estado' => 'emitido']))->toBe(2);
    $m = ModeloDePrueba::create(['correo' => 'n@ejemplo.cl']);
    $m->update(['correo' => 'o@ejemplo.cl']);
    expect($m->tenant_id)->toBe('A')
        ->and(ModeloDePrueba::query()->findOrFail($m->id)->correo)->toBe('o@ejemplo.cl');
    $m->delete();
    expect(ModeloDePrueba::query()->count())->toBe(2)
        ->and(filaB1()->estado)->toBe('borrador');
});
```

**Implementación.**
- `presets/modulos/comun/src/Tenancy/TenantBuilder.php`: `class TenantBuilder extends \Illuminate\Database\Eloquent\Builder` (no `final`: la Tarea 3 la extiende), con `@template TModel of Model` y `@extends Builder<TModel>`. Docblock: qué acota, qué rechaza y por qué (las escrituras del query builder no disparan eventos y `withoutGlobalScopes` quita el `TenantScope`).
  - `private function tenantActual(): ?string`: el del `ResolutorDeTenant`; `''` cuenta como `null`.
  - `private function acotar(\Illuminate\Database\Query\Builder $query): \Illuminate\Database\Query\Builder`: si no hay tenant, `whereRaw('1 = 0')`; si hay, `where($this->model->qualifyColumn('tenant_id'), $tenant)`. Siempre sobre un **clon** (`clone $this->toBase()`, o `clone $this->query` en `forceDelete`), para no tocar el builder.
  - `private function esColumnaTenant(string $columna): bool`: toma el último segmento tras el último punto, le quita comillas dobles y acentos graves, lo pasa a minúsculas y lo compara con `'tenant_id'`.
  - `private function rechazarTenant(array $columnas): void` (`@param array<array-key, mixed> $columnas`: recibe claves de valores o nombres sueltos): si alguna es columna de tenant según `esColumnaTenant`, lanza `new TenantInmutable('El tenant de un registro existente no se cambia.')`.
  - Sobrescribe, con las firmas del Eloquent Builder padre: `update(array $values)` (rechaza las claves y luego `acotar(...)->update($this->addUpdatedAtColumn($values))`); `delete()` (si hay `onDelete`, lo llama como el padre; si no, `acotar(...)->delete()`); `forceDelete()`; `touch($column = null)` (rechaza `$column` si es de tenant; misma lógica que el padre, pero escribiendo con `acotar`); `increment` y `decrement` (rechazan `$column` y las claves de `$extra`); `incrementEach` y `decrementEach` (rechazan las claves de `$columns` y de `$extra`). Todos escriben con `acotar`. Si el padre no declara tipo de retorno, documenta `@return int` (o `int|false` en `touch`, `mixed` en `delete`/`forceDelete`) como el padre.
  - Docblock de la clase: sin tenant resuelto, las escrituras masivas devuelven 0 sin avisar; un comando que deba recorrer todos los tenants tiene que resolver cada tenant (por ejemplo con `TenantFijo`) antes de escribir.
- `PerteneceATenant`: agrega `public function newEloquentBuilder($query): TenantBuilder` con `@param \Illuminate\Database\Query\Builder $query` y `@return TenantBuilder<static>`; el cuerpo es `/** @var TenantBuilder<static> $builder */ $builder = new TenantBuilder($query); return $builder;` (así PHPStan no tiene que inferir el template). Agrega al docblock del trait una viñeta: las escrituras masivas pasan por `TenantBuilder`, que las acota al tenant resuelto aunque se quiten los scopes, y así `saveQuietly`/`deleteQuietly` de una fila ajena no la tocan.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo 1 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php --filter "sin scope solo|rechazan tenant_id|no tocan nada|de una fila ajena" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +8 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "Failed asserting that 3 is identical to 2." "$o.l" && grep -qE "TenantInmutable. not thrown[.]" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantEscriturasMasivasTest > it " "$o.l")" = 8 && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo 1 './vendor/bin/pint --test presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php'
bash $S/verificar.sh comun-tenant-update-masivo 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G presets/modulos/comun/src/Tenancy'
```

Criterios de aceptación:
- **Rojo** (tests escritos, `Tenancy` sin tocar ni archivos nuevos): exactamente 8 fallos, todos de este archivo. Entre ellos, el update masivo que hoy toca 3 filas («3 is identical to 2») y el rechazo de `tenant_id` («TenantInmutable" not thrown»). «las escrituras del tenant propio siguen funcionando» pasa ya en HEAD: es la guarda y no está en el filtro. No vale un fallo de sintaxis, de base de datos ni de `APP_KEY`.
- **Verde:** `TenantEscriturasMasivasTest`, `TenantTest` e `HistorialDeTransicionesTest` salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan** (sobre `Tenancy`): salen con 0.

Commit: `fix(comun): las escrituras masivas de un modelo con tenant quedan acotadas a su tenant y no cambian tenant_id`

## Tarea 2: los insert completan o validan el tenant, y las escrituras que no se pueden acotar no se permiten

Rutas: `presets/modulos/comun/src/Tenancy/TenantBuilder.php`, `presets/modulos/comun/src/Tenancy/EscrituraMasivaNoPermitida.php` (nuevo), `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php`.

**Tests (primero).** Agrega a los `use` de `TenantEscriturasMasivasTest.php` `use Hefesto\Modulos\Comun\Tenancy\EscrituraMasivaNoPermitida;`, `use Hefesto\Modulos\Comun\Tenancy\TenantAjeno;` y `use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;`, y al final:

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
        ->and(fn () => ModeloDePrueba::query()->insertOrIgnoreReturning([filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC6', ['tenant_id' => 'B'])], ['id'], 'id'))->toThrow(TenantAjeno::class);
    expect(DB::table('com_pruebas')->count())->toBe(3);
});

it('insert sin tenant resuelto lanza TenantNoResuelto', function () {
    Arranque::conTenant(null);
    expect(fn () => ModeloDePrueba::query()->insert(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAD1')))->toThrow(TenantNoResuelto::class);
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
  - `upsert(array $values, $uniqueBy, $update = null): never`, `updateOrInsert(array $attributes, array|callable $values = []): never`, `updateFrom(array $values): never`, `truncate(): never`, `insertUsing(array $columns, $query): never` e `insertOrIgnoreUsing(array $columns, $query): never`: lanzan `new EscrituraMasivaNoPermitida('La operación «<nombre>» no se permite en un modelo con tenant.')`, con el nombre de cada una. Docblock de una línea en cada una: por qué no se puede acotar (`upsert` sobrescribe por clave única sin mirar el tenant; las demás van al query builder sin scopes o desde una subconsulta).

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo 2 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php --filter "insert sin tenant_id|insert con un tenant_id distinto|insert sin tenant resuelto|no se permiten en un modelo con tenant" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +4 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "NOT NULL constraint failed: com_pruebas.tenant_id" "$o.l" && grep -qE "TenantAjeno. not thrown[.]" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantEscriturasMasivasTest > it " "$o.l")" = 4 && ! grep -qE "(ParseError|Call to undefined|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo 2 './vendor/bin/pint --test presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php'
bash $S/verificar.sh comun-tenant-update-masivo 2 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G presets/modulos/comun/src/Tenancy'
```

Criterios de aceptación:
- **Rojo:** exactamente 4 fallos, de este archivo. El insert sin `tenant_id` hoy choca con la columna `NOT NULL` (`NOT NULL constraint failed: com_pruebas.tenant_id`: es el defecto, por eso este rojo no excluye `SQLSTATE`). El insert con otro tenant hoy no lanza («TenantAjeno" not thrown»).
- **Verde:** todo `TenantEscriturasMasivasTest.php`, más `TenantTest`, `HistorialDeTransicionesTest`, `IndiceDeBusquedaTest` y toda la suite de caja (donde `create` de `LoteDeImportacion` pasa por `insertGetId`), salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan** (sobre `Tenancy`): salen con 0.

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
bash $S/verificar.sh comun-tenant-update-masivo 3 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/caja/src/Models)" || { echo "Models de caja tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Caja.LoteNoSeBorraEnMasaTest > it un lote no se borra en masa" "$o.l" && grep -qE "LogicException. not thrown[.]" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo 3 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo 3 './vendor/bin/pint --test presets/modulos/caja/src/Models tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php'
bash $S/verificar.sh comun-tenant-update-masivo 3 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G presets/modulos/caja/src/Models'
```

Criterios de aceptación:
- **Rojo:** 1 fallo, por nombre: el `delete()` masivo hoy borra («LogicException" not thrown»).
- **Verde:** toda la suite de caja sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan** (sobre `caja/src/Models`): salen con 0.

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
bash $S/verificar.sh comun-tenant-update-masivo 4 --rojo 'test -z "$(git status --porcelain --untracked-files=all)" || { echo "el árbol no está limpio: no se planta el infractor"; exit 0; }; F=presets/modulos/caja/src/InfractorTemporal.php; trap "rm -f $F" EXIT; echo "<?php DB::table(\"caj_cobros\")->get();" > $F; o=$(mktemp); COLUMNS=400 ~/bin/carga-segura ctum-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantArquitecturaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantArquitecturaTest > it ningun modulo escribe en la tabla de un modelo con tenant saltando el TenantBuilder" "$o.l" && grep -qF "caja/src/InfractorTemporal.php" "$o.l" && ! grep -qE "(ParseError|Call to undefined|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo 4 'test ! -e presets/modulos/caja/src/InfractorTemporal.php && test -z "$(git status --porcelain --untracked-files=all)"'
bash $S/verificar.sh comun-tenant-update-masivo 4 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh comun-tenant-update-masivo 4 './vendor/bin/pint --test presets/modulos/comun/src presets/modulos/caja/src tests/Generador/Modulos/Comun tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo** (en el sitio, con la tarea ya commiteada): con el infractor temporal plantado, el candado falla exactamente 1 caso, por nombre, y nombra `caja/src/InfractorTemporal.php`. El `trap` borra el infractor al salir; el bloque siguiente comprueba que no quedó.
- **Verde:** la suite de comun (los archivos de r9c más `TenantEscriturasMasivasTest`) y toda la de caja, en un solo proceso, salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **PHPStan y pint:** salen con 0.

Commit: `test(comun): candado de arquitectura contra las escrituras que saltan el TenantBuilder`

## Verificación final

- `bash $S/verificar.sh comun-tenant-update-masivo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh comun-tenant-update-masivo final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh comun-tenant-update-masivo final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/comun-tenant-update-masivo` y abrir su PR, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh comun-tenant-update-masivo final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (aislamiento por tenant). Construye Codex por la opción B, así que no revisan Codex ni Copilot. Revisa Opus (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`; si el arnés elige otro modelo de Claude, el informe lo dice). Gemini queda fuera de la cadena (regla de Brain, 4-dic).

## Fuera de alcance

- Un trigger de base (MariaDB y Postgres) que impida cambiar `tenant_id`: el `TenantBuilder` cubre las escrituras que pasan por el builder de Eloquent, y el candado de la Tarea 4 cubre, en los módulos, las que lo saltan (`DB::table`, `->table`, `toBase()`/`getQuery()` seguidos de una escritura, SQL crudo con literal). Un candado por regex no prueba ausencia: SQL armado en variables queda fuera,. Un trigger exige migraciones por motor y va en su propio carril si Brain lo pide.
- `DB::table` y SQL crudo **fuera** de `presets/modulos/*/src` (la app generada, seeders, tests).
- Las tablas con `tenant_id` que no son de modelos con el trait (`com_outbox`, `com_solicitudes`, `req_correlativos`): su código maneja el tenant de forma explícita.
- Lecturas: siguen acotadas por el `TenantScope`. Este carril trata las escrituras.

## Crítica para sellar

Crítica de Opus en solo lectura (Codex sin cuota hasta las 15:49 del 4-dic; dev-8e autorizó que valga para sellar). Cómo quedó cada objeción:
1. `insertGetId` con lista: corregido. `filaDelTenant` devuelve una fila y `insertGetId` la usa; hay un caso de éxito de `insertGetId`; el verde de la Tarea 2 corre `TenantTest`, `HistorialDeTransicionesTest`, `IndiceDeBusquedaTest` y la suite de caja; el diagnóstico explica que todo `create` pasa por el `TenantBuilder`.
2. `insertOrIgnoreReturning` sin test: agregado el caso de rechazo (`TenantAjeno`).
3. Rechazo de `tenant_id` evadible: `esColumnaTenant` normaliza (último segmento, sin comillas ni acentos graves, en minúsculas) y se aplica también a la columna de `touch`, `increment` y `decrement`; el test cubre `TENANT_ID`, `` `com_pruebas`.`Tenant_Id` ``, `touch('tenant_id')`, `increment('tenant_id')`, `decrement('TENANT_ID')` e `incrementEach(['tenant_id' => 1])`.
4. Candado estrecho y afirmación falsa: el candado detecta `->table(...)`, `toBase()`/`getQuery()` seguidos de una escritura y SQL crudo con literal; corrida en seco sobre los 149 archivos de `src`: sin infractores. «Fuera de alcance» corregido.
5. PHPStan: docblocks y retornos escritos en el plan (`never` en las no permitidas; `@var` para el template de `newEloquentBuilder`), y PHPStan sobre las rutas de cada tarea en las Tareas 1 a 3.
Menores: `filaNueva` usa `$extra + $base`; `filaB1(): ?stdClass`; el docblock del `TenantBuilder` advierte que sin tenant devuelve 0 en silencio.

## Anexo: veredicto literal de Opus (4-dic, Codex sin cuota)

Archivo `critica-opus.txt`, sha256 `82d9cd3081b375fc3cd1309383e712da8b4ae656e1f741a26cee7d0aabdb36cc`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
No modifiqué ningún archivo. Encontré cinco objeciones; la primera rompe código que hoy funciona.

## Objeciones

**1. `insertGetId` deja de funcionar para todos los `create` de `LoteDeImportacion` (alta)**
- **Qué:** el plan (Tarea 2, «Implementación») manda a `insertGetId` por `filasDelTenant($values)`. Esa función convierte una fila suelta en una lista (`[[...]]`). `Query\Builder::insertGetId` (`vendor/.../Query/Builder.php:4316-4325`) espera una sola fila con claves, y `cleanBindings($values)` le pasaría un array como valor de enlace a PDO.
- **Por qué importa:** `Model::insertAndSetId` (`Model.php:1724-1726`) llama a `$query->insertGetId(...)` sobre `newModelQuery()`, que desde la Tarea 1 es un `TenantBuilder`. Por eso todo `save()` o `create` de un modelo con id autoincremental pasa por ahí. Hoy ese modelo es `LoteDeImportacion` (`caj_lotes_importacion` usa `$table->id()`), así que `Caja::crearLote` se rompería.
- **Por qué no se detecta a tiempo:** el único test de `insertGetId` prueba el caso que lanza excepción. El verde de la Tarea 2 corre solo `TenantEscriturasMasivasTest`, cuyo modelo usa ULID. El fallo recién saldría en el verde de la Tarea 3, con la Tarea 2 ya commiteada y la corrección fuera de las rutas de esa tarea.
- **Corrección:**
  - Separar la validación de una fila de la normalización a lista; `insertGetId` recibe y entrega una fila suelta.
  - Agregar un test de éxito: `insertGetId(filaNueva('…C9'))`, y luego comprobar que la fila tiene `tenant_id = 'A'`.
  - Que el verde de la Tarea 2 corra también `TenantTest`, `HistorialDeTransicionesTest` y `tests/Generador/Modulos/Caja`. Desde la Tarea 2, `Model::performInsert` (`Model.php:1632-1649`) hace pasar todos los `create` por el `TenantBuilder`, y el plan no lo menciona en el diagnóstico.

**2. `insertOrIgnoreReturning` se sobrescribe sin ningún test (media)**
- **Qué:** aparece en la implementación de la Tarea 2 pero en ningún test.
- **Por qué importa:** si el constructor lo omite o lo hace mal, `insertOrIgnoreReturning([... 'tenant_id' => 'B'])` sigue pasando por `$passthru` (`Builder.php:133`) y nada falla.
- **Corrección:** agregar un caso que lance `TenantAjeno`, y uno de éxito si SQLite lo soporta. Si no lo soporta, solo el de rechazo.

**3. El rechazo de `tenant_id` se puede saltar (media, zona sensible)**
- **Qué:** `rechazarTenantEnValores` compara de forma exacta (`tenant_id` o `*.tenant_id`).
- **Por qué importa:** en MariaDB los nombres de columna no distinguen mayúsculas. `Cobro::query()->update(['TENANT_ID' => 'B'])` movería las filas del tenant propio a B, que es justo el pedido original de dev-9c. Además:
  - `touch('tenant_id')` escribe la columna sin pasar por el rechazo, porque el plan hace que `touch` escriba directo con `acotar`.
  - `increment('tenant_id')` y `decrement('tenant_id')` solo se revisan en `$extra`, no en `$column`.
- **Corrección:** normalizar antes de comparar: el último segmento tras el punto, en minúsculas y sin comillas ni acentos graves. Aplicarlo también a `$column` de `touch`, `increment` y `decrement`. Agregar al test «rechazan tenant_id» los casos `['TENANT_ID' => 'B']`, `touch('tenant_id')` e `increment('tenant_id')`.

**4. Afirmación falsa en «Fuera de alcance» y candado demasiado estrecho (media)**
- **Qué:** el plan dice que «el `TenantBuilder` cubre todas las escrituras de Eloquent». No es así: `->withoutGlobalScopes()->toBase()->update(...)` y `->getQuery()->delete()` escriben con el `Query\Builder` sin pasar por el `TenantBuilder`.
- **Además:** el candado de la Tarea 4 solo reconoce `DB::table('literal'`. Se le escapan `DB::connection()->table(...)`, `$modelo->getConnection()->table(...)` y el SQL crudo con `DB::update`, `DB::delete` o `DB::statement` sobre esas tablas.
- **Hoy no hay infractores:** busqué en `presets/modulos/*/src` y no hay ningún `toBase()`, `getQuery()` ni `->table(` fuera de `DB::table` sobre tablas con tenant. Ampliar el candado no deja nada en rojo.
- **Corrección:**
  - Regex `(?:DB::|->)table\(\s*['"](tabla)`.
  - Un segundo patrón: `->(toBase|getQuery)\(\)\s*->\s*(update|delete|insert\w*|increment\w*|decrement\w*|upsert|truncate)`.
  - Un patrón para SQL crudo que nombre esas tablas.
  - Ajustar la frase de «Fuera de alcance».

**5. Riesgo de PHPStan nivel 8 en el pre-commit (media)**
- **Qué:** `phpstan.neon` analiza `presets` en nivel 8 y no ignora `missingType.iterableValue` ni `missingType.return`. El plan pide «las firmas de Laravel» (`update(array $values)`, `filasDelTenant(array $values): array`, `rechazarTenantEnValores(array $valores)`, y además `insert`, `insertGetId`, `truncate`, etc., que el Eloquent Builder padre no declara) sin dar el tipo de los valores del array ni el tipo de retorno.
- **Otro punto dudoso:** `new TenantBuilder($query)` devuelto como `TenantBuilder<static>` puede dar «Unable to resolve the template type TModel».
- **Por qué importa:** el pre-commit corre PHPStan sobre los archivos staged y frenaría el commit de la Tarea 1 o la 2 con un bloqueo. PHPStan solo se verifica explícitamente en la Tarea 4.
- **Corrección:**
  - Escribir en el plan los docblocks exactos: `@param array<string, mixed> $values`, `@param array<array-key, mixed> $values` con `@return list<array<string, mixed>>`, y retornos `int`, `bool`, `int|false`, `mixed`.
  - Agregar en las Tareas 1 a 3 un `verificar.sh` con `env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G <rutas de la tarea>`.

## Problemas menores

- **El upsert del test no prueba lo que dice:** `filaNueva()` une con `+`, que conserva las claves de la izquierda. En el test de `upsert`, `['estado' => 'emitido']` se descarta y queda `'borrador'`. La comprobación final `where('estado', 'emitido')->count() === 0` pasaría aunque el `upsert` hubiera escrito. Usar `array_merge($base, $extra)` o `$extra + $base`.
- **`filaB1()` nunca devuelve `null`:** declara `: stdClass` y el archivo usa `strict_types`. Si la fila no existe, lanza `TypeError` en vez de devolver `null`, así que los `->not->toBeNull()` no comprueban nada y el rojo del test `saveQuietly/deleteQuietly` falla por ese `TypeError`, no por la comprobación. Debería ser `?stdClass`.
- **Cambio de comportamiento silencioso:** sin tenant resuelto, una escritura masiva devuelve 0 sin ningún aviso. Eso afectaría a un comando de mantenimiento o de purga que recorra todos los tenants en un proyecto generado. Hoy ningún módulo con el trait lo hace (`VencerEmergencias` usa `Requerimiento`, que no lleva `PerteneceATenant`). Conviene dejarlo escrito en el docblock del `TenantBuilder`.

## Lo que verifiqué y está bien

- **Líneas citadas:** `Builder.php` 110-144, 1327-1450, 1340 y 1565-1584 coinciden con el código. `forceDelete` usa `$this->query` (sin scopes), y `updateOrInsert`, `updateFrom` y `truncate` llegan al query builder por `__call` sin scopes.
- **Cobertura de `saveQuietly`/`deleteQuietly`:** `performUpdate` y `performDeleteOnModel` usan `newModelQuery()` → `newEloquentBuilder` (`Model.php:1887`, `1917`, `1989`), así que el `TenantBuilder` sí los cubre.
- **Conteos de los rojos:** 8, 4, 1 y 1 fallos. Revisé el filtro de cada uno, la columna `tenant_id NOT NULL` en SQLite y el mensaje que Pest da cuando la clase de excepción no existe.
- **Tablas del candado:** la regex `protected $table` detecta las cinco tablas con el trait (incluidas `com_transiciones`, `caj_cobros` y `caj_lotes_importacion`). Los tests que ya tiene `TenantArquitecturaTest` no fallan por el infractor temporal.

CRITICA: OBJECIONES
````

PLAN_LISTO
