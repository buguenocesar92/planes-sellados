## Datos de cliente: no

# comun-tenant-update-masivo-r3: las escrituras masivas de un modelo con tenant no cruzan tenants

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
bash $S/verificar.sh comun-tenant-update-masivo-r3 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 792762d3 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: las escrituras de filas existentes quedan acotadas al tenant y no cambian tenant_id

Rutas: `presets/modulos/comun/src/Tenancy/TenantBuilder.php` (nuevo), `presets/modulos/comun/src/Tenancy/PerteneceATenant.php`, `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php` (nuevo).

**Tests (primero; no toques `presets/` todavía).** Crea `tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Busqueda\IndiceDeBusqueda;
use Hefesto\Modulos\Comun\Tenancy\TenantAjeno;
use Hefesto\Modulos\Comun\Tenancy\TenantInmutable;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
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
        ->and(fn () => ModeloDePrueba::query()->touch(['estado', 'tenant_id']))->toThrow(TenantInmutable::class)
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

it('sin tenant resuelto las escrituras masivas lanzan TenantNoResuelto y no tocan nada', function () {
    Arranque::conTenant(null);
    expect(fn () => ModeloDePrueba::withoutGlobalScopes()->update(['estado' => 'emitido']))->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutGlobalScopes()->increment('monto'))->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutGlobalScopes()->touch())->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutGlobalScopes()->delete())->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutGlobalScopes()->forceDelete())->toThrow(TenantNoResuelto::class);
    expect(DB::table('com_pruebas')->count())->toBe(3)
        ->and(DB::table('com_pruebas')->where('estado', 'emitido')->count())->toBe(0);
});

it('saveQuietly y deleteQuietly de una fila ajena lanzan TenantAjeno y no la tocan', function () {
    Arranque::conTenant('A');
    $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
    expect(fn () => $ajena->forceFill(['estado' => 'emitido'])->saveQuietly())->toThrow(TenantAjeno::class)
        ->and(fn () => $ajena->deleteQuietly())->toThrow(TenantAjeno::class);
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
  - `private function acotar(\Illuminate\Database\Query\Builder $query): \Illuminate\Database\Query\Builder`: si no hay tenant, lanza `new TenantNoResuelto('No se pudo resolver el tenant de la petición.')` (falla cerrado y a la vista, igual que los `insert`; las lecturas siguen devolviendo vacío por el `TenantScope`); si hay, `where($this->model->qualifyColumn('tenant_id'), $tenant)`. Siempre sobre un **clon** (`clone $this->toBase()`, o `clone $this->query` en `forceDelete`), para no tocar el builder.
  - `private function esColumnaTenant(string $columna): bool`: toma el último segmento tras el último punto, le quita comillas dobles y acentos graves, lo pasa a minúsculas y lo compara con `'tenant_id'`.
  - `private function rechazarTenant(array $columnas): void` (`@param array<array-key, mixed> $columnas`: recibe claves de valores o nombres sueltos): si alguna es columna de tenant según `esColumnaTenant`, lanza `new TenantInmutable('El tenant de un registro existente no se cambia.')`.
  - Sobrescribe, con las firmas del Eloquent Builder padre: `update(array $values)` (rechaza las claves y luego `acotar(...)->update($this->addUpdatedAtColumn($values))`); `delete()` (si hay `onDelete`, lo llama como el padre; si no, `acotar(...)->delete()`); `forceDelete()`; `touch($column = null)` (rechaza con `rechazarTenant(Arr::wrap($column ?? []))`, porque el padre acepta `array|string|null`; misma lógica que el padre, pero escribiendo con `acotar`); `increment` y `decrement` (rechazan `$column` y las claves de `$extra`); `incrementEach` y `decrementEach` (rechazan las claves de `$columns` y de `$extra`). Todos escriben con `acotar`. Si el padre no declara tipo de retorno, documenta `@return int` (o `int|false` en `touch`, `mixed` en `delete`/`forceDelete`) como el padre.
  - Docblock de la clase: sin tenant resuelto, toda escritura lanza `TenantNoResuelto`; un comando que deba recorrer todos los tenants tiene que resolver cada tenant (por ejemplo con `TenantFijo`) antes de escribir.
- `PerteneceATenant`, guarda de instancia: extrae la comprobación que hoy repiten `updating` y `deleting` a `private static function exigirTenantPropio(Model $model): void` (mismo texto, `'El registro pertenece a otro tenant.'`), úsala en los dos eventos y agrega:
  ```php
  /**
   * Toda escritura de instancia sobre una fila existente (save, delete, sus variantes Quietly, increment de instancia y el UPDATE de una transición) pasa por aquí: una fila ajena lanza TenantAjeno, haya o no eventos.
   *
   * @param  \Illuminate\Database\Eloquent\Builder<static>  $query
   * @return \Illuminate\Database\Eloquent\Builder<static>
   */
  protected function setKeysForSaveQuery($query)
  {
      self::exigirTenantPropio($this);
      parent::setKeysForSaveQuery($query);

      return $query;
  }
  ```
  `parent::setKeysForSaveQuery` modifica `$query` y lo devuelve. Se devuelve `$query` y no el resultado del padre porque PHPStan tipa ese resultado como `Builder<Model>`. Si PHPStan rechaza algo más, escribe `bloqueo.md` con la salida.
- `PerteneceATenant`: agrega `public function newEloquentBuilder($query): TenantBuilder` con `@param \Illuminate\Database\Query\Builder $query` y `@return TenantBuilder<self>`. El cuerpo es `/** @var TenantBuilder<self> $builder */ $builder = new TenantBuilder($query); return $builder;`. Con `<static>`, PHPStan lo rechaza porque el template `TModel` es invariante. Agrega al docblock del trait dos viñetas: `setKeysForSaveQuery` aplica la guarda de `TenantAjeno` a toda escritura de instancia, también sin eventos; y las escrituras masivas pasan por `TenantBuilder`, que las acota al tenant resuelto aunque se quiten los scopes, y así `saveQuietly`/`deleteQuietly` de una fila ajena no la tocan.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh comun-tenant-update-masivo-r3 1 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php --filter "sin scope solo|rechazan tenant_id|lanzan TenantNoResuelto|de una fila ajena" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +8 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "Failed asserting that 3 is identical to 2." "$o.l" && grep -qE "TenantInmutable. not thrown[.]" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantEscriturasMasivasTest > it " "$o.l")" = 8 && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r3 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r3 1 './vendor/bin/pint --test presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php'
bash $S/verificar.sh comun-tenant-update-masivo-r3 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Criterios de aceptación:
- **Rojo** (tests escritos, `Tenancy` sin tocar ni archivos nuevos): exactamente 8 fallos, todos de este archivo. Entre ellos, el update masivo que hoy toca 3 filas («3 is identical to 2») y el rechazo de `tenant_id` («TenantInmutable" not thrown»). «las escrituras del tenant propio siguen funcionando» pasa ya en HEAD: es la guarda y no está en el filtro. No vale un fallo de sintaxis, de base de datos ni de `APP_KEY`.
- **Verde:** `TenantEscriturasMasivasTest`, `TenantTest`, `HistorialDeTransicionesTest` (incluido «una transicion sobre una fila de otro tenant se rechaza y no deja historial», que sigue esperando `TenantAjeno` y no se toca), `IndiceDeBusquedaTest` y la suite de caja salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan completo:** salen con 0.

Commit: `fix(comun): las escrituras masivas de un modelo con tenant quedan acotadas a su tenant y no cambian tenant_id`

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
        ->and(fn () => ModeloDePrueba::withoutEvents(fn () => (new ModeloDePrueba)->forceFill(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAC7', ['tenant_id' => 'B']))->saveOrIgnore()))->toThrow(TenantAjeno::class);
    expect(DB::table('com_pruebas')->count())->toBe(3);
});

it('insert sin tenant resuelto lanza TenantNoResuelto', function () {
    Arranque::conTenant(null);
    expect(fn () => ModeloDePrueba::query()->insert(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAD1')))->toThrow(TenantNoResuelto::class)
        ->and(fn () => ModeloDePrueba::withoutEvents(fn () => (new ModeloDePrueba)->forceFill(filaNueva('01JAAAAAAAAAAAAAAAAAAAAAD2'))->saveOrIgnore()))->toThrow(TenantNoResuelto::class);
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
bash $S/verificar.sh comun-tenant-update-masivo-r3 2 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php --filter "insert sin tenant_id|insert con un tenant_id distinto|insert sin tenant resuelto|no se permiten en un modelo con tenant" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +4 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "NOT NULL constraint failed: com_pruebas.tenant_id" "$o.l" && grep -qE "TenantAjeno. not thrown[.]" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantEscriturasMasivasTest > it " "$o.l")" = 4 && ! grep -qE "(ParseError|Call to undefined|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r3 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r3 2 './vendor/bin/pint --test presets/modulos/comun/src/Tenancy tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php'
bash $S/verificar.sh comun-tenant-update-masivo-r3 2 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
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
bash $S/verificar.sh comun-tenant-update-masivo-r3 3 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/caja/src/Models)" || { echo "Models de caja tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-rojo3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Caja.LoteNoSeBorraEnMasaTest > it un lote no se borra en masa" "$o.l" && grep -qE "LogicException. not thrown[.]" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r3 3 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-verde3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r3 3 './vendor/bin/pint --test presets/modulos/caja/src/Models tests/Generador/Modulos/Caja/LoteNoSeBorraEnMasaTest.php'
bash $S/verificar.sh comun-tenant-update-masivo-r3 3 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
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
bash $S/verificar.sh comun-tenant-update-masivo-r3 4 --rojo 'test -z "$(git status --porcelain --untracked-files=all)" || { echo "el árbol no está limpio: no se planta el infractor"; exit 0; }; F=presets/modulos/caja/src/InfractorTemporal.php; trap "rm -f $F" EXIT; echo "<?php DB::table(\"caj_cobros\")->get();" > $F; o=$(mktemp); COLUMNS=400 ~/bin/carga-segura ctum-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantArquitecturaTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantArquitecturaTest > it ningun modulo escribe en la tabla de un modelo con tenant saltando el TenantBuilder" "$o.l" && grep -qF "caja/src/InfractorTemporal.php" "$o.l" && ! grep -qE "(ParseError|Call to undefined|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh comun-tenant-update-masivo-r3 4 'test ! -e presets/modulos/caja/src/InfractorTemporal.php && test -z "$(git status --porcelain --untracked-files=all)"'
bash $S/verificar.sh comun-tenant-update-masivo-r3 4 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ctum-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/TenantEscriturasMasivasTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh comun-tenant-update-masivo-r3 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh comun-tenant-update-masivo-r3 4 './vendor/bin/pint --test presets/modulos/comun/src presets/modulos/caja/src tests/Generador/Modulos/Comun tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo** (en el sitio, con la tarea ya commiteada): con el infractor temporal plantado, el candado falla exactamente 1 caso, por nombre, y nombra `caja/src/InfractorTemporal.php`. El `trap` borra el infractor al salir; el bloque siguiente comprueba que no quedó.
- **Verde:** la suite de comun (los archivos de r9c más `TenantEscriturasMasivasTest`) y toda la de caja, en un solo proceso, salen con 0, sin `failed`, `skipped` ni `incomplete`.
- **PHPStan y pint:** salen con 0.

Commit: `test(comun): candado de arquitectura contra las escrituras que saltan el TenantBuilder`

## Verificación final

- `bash $S/verificar.sh comun-tenant-update-masivo-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh comun-tenant-update-masivo-r3 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh comun-tenant-update-masivo-r3 final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/comun-tenant-update-masivo` y abrir su PR, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh comun-tenant-update-masivo-r3 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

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

Crítica de Opus en solo lectura, hecha sobre r2 (r3 solo cambia lo de abajo). Codex no tiene cuota hasta las 15:49 del 4-dic, y dev-8e autorizó que esta crítica valga para sellar. Cómo quedó cada objeción:
1. **PHPStan del trait.** PHPStan sobre `Tenancy` solo no analiza el trait. En las Tareas 1 y 2 se agregan los fixtures de comun y los modelos de caja.
2. **`touch` con una lista.** Se rechaza con `rechazarTenant(Arr::wrap($column ?? []))`, y el test cubre `touch(['estado', 'tenant_id'])`.
3. **`saveOrIgnore`.** Se salta el `TenantBuilder` porque usa `toBase()`. `PerteneceATenant::performInsertOrIgnore` valida con `filaDelTenant`, que ahora es pública. El test cubre otro tenant y la falta de tenant con `withoutEvents`, y el diagnóstico quedó corregido.
4. **`requerimientos`.** Su propio `TenantScope` y sus `withoutGlobalScopes` quedan como deuda explícita en «Fuera de alcance», con su propio carril.
5. **Sin tenant resuelto.** Las escrituras masivas lanzan `TenantNoResuelto` en vez de devolver 0, igual que los `insert`. El test y el docblock quedaron ajustados.

r3: el PHPStan de las Tareas 1 a 3 corre completo. Con rutas, PHPStan siempre reporta un error («Ignored error pattern … not matched»): es un error del plan y lo diagnosticó el constructor de r2. Las anotaciones de `newEloquentBuilder` (`TenantBuilder<self>`) y de `setKeysForSaveQuery` (devuelve `$query`) son las que ya pasaron el PHPStan de r2, donde solo quedaba ese error.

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
