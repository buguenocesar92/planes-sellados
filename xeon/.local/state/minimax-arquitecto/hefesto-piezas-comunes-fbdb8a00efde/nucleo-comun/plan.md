# Plan: módulo `comun` del núcleo (piezas comunes §1.0, plan 1 de 7)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` §3, §4, §5 (commit dff1aa31 de esta rama).
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/nucleo-piezas-comunes-spec`.

## Diagnóstico

- `presets/modulos/` no existe en develop. El molde es `presets/modulos/requerimientos/` de `origin/feature/req-nucleo`:
  - código en `src/`, migraciones en `database/migrations/000N_*`, provider con `mergeConfigFrom`, `singletonIf` y `bindIf`, sin `loadMigrationsFrom`;
  - los tests viven en `tests/Generador/Modulos/Requerimientos/` y arrancan con `Arranque::preparar()`, que hace `addPsr4` en runtime, registra el provider, corre `migrate:fresh --path=[database/migrations, <módulo>]` una vez y abre una transacción por test que se revierte en `beforeApplicationDestroyed`;
  - `src/Tenancy/{ResolutorDeTenant,TenantDesdeUsuario,TenantNoResuelto,TenantScope}`: si no hay tenant, `whereRaw('1 = 0')`.
- La app raíz **no** depende de `hefesto/php` a propósito: `phpstan.neon` raíz y `PaqueteDelNucleoNoViajaTest` lo dicen; `packages/` no viaja al proyecto generado.
  - `presets/**` sí lo analiza PHPStan nivel 8, pero no ve `Hefesto\Crypto|Chile|StateMachine` (`class.notFound`).
  - Este módulo usa esas clases, así que:
    - (a) en tests, `Arranque` registra en runtime el PSR-4 de `packages/hefesto-php/src/{Chile,Core,Crypto,StateMachine}`, igual que `packages/hefesto-php/composer.json:33-41`;
    - (b) en PHPStan raíz se agrega `scanDirectories` con **solo** `packages/hefesto-php/src/Chile`, `packages/hefesto-php/src/Core`, `packages/hefesto-php/src/Crypto` y `packages/hefesto-php/src/StateMachine`. **Nunca `src` entero:** incluir `src/Declarativo` deja sin coincidencias el `ignoreErrors` de `class.notFound` de `tools/motor-declarativo/runtime-php.php` (`phpstan.neon:99-102`), y con `reportUnmatchedIgnoredErrors` por omisión PHPStan falla (aviso de dev-30, 1-dic). Además, en el mismo bloque sólo-en-el-scaffold, `excludePaths` suma `presets/modulos/comun/config`, con el mismo comentario y criterio que `presets/rust-wasm/archivos/config` (`phpstan.neon:80-88`): larastan marca `env()` fuera del `config/` de esta app (`noEnvCallsOutsideOfConfig`), aunque en el proyecto generado ese archivo sí vive en `config/` **dentro del bloque marcado sólo-en-el-scaffold** de `phpstan.neon`, el mismo mecanismo que ya excluye `generador` y `presets` del proyecto generado;
    - (c) el README del módulo documenta que el proyecto que lo instale necesita `hefesto/php`, y el provider lanza `\LogicException('comun necesita hefesto/php')` si `class_exists(\Hefesto\Crypto\BlindIndex::class)` es falso.
- `Hefesto\StateMachine\StateTransitioned` (`packages/hefesto-php/src/StateMachine/StateTransitioned.php`, `final readonly`):
  - hoy lleva `machine, from, to, action, emitEvent, reason` y **no dice qué modelo cambió**, así que no se puede armar historial;
  - se despacha en un solo lugar, `HasDeclarativeStateMachine.php:84`;
  - ningún test lo construye a mano, lo que permite agregar propiedades con valor por omisión;
  - tests que lo leen: `tests/StateMachine/HasDeclarativeStateMachineTest.php:53,103-119`, `Filament/StateMachineActionsTest.php:287,297`, `DocumentacionTest.php:11` (exige que el README lo mencione; la tabla está en `README.md:40`).
  - `TransitionContext` es un contrato JSON cerrado (`KEYS`): **no se toca**.
- `Hefesto\Crypto\BlindIndex` (`computeWith` → `"v{n}:".hmac_sha256(context."\0".value)`, `candidates` por versión, `matches` con `hash_equals`) y `KeyRing::fromConfig(['current'=>int,'keys'=>[int=>base64 de 32 bytes]])` lanzan `NucleoMisconfigured` sin clave.
- `Hefesto\Chile\Rut::parse(string): self` y `->canonical()` = `"{cuerpo}-{dv}"` (`Rut.php:16,173`).
- **Base de datos de tests.** `phpunit.xml` fuerza `DB_DATABASE=sistema_test` y el CI corre MariaDB (`ci.yml:69-74`).
  - En local, por la pausa de carga (sin docker), los tests de este plan se verifican con SQLite en memoria: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`, que gana sobre el `DB_DATABASE` forzado (comprobado el 1-dic en el carril de Filament).
  - Por eso las migraciones deben ser portables: MariaDB, Postgres y SQLite.
- Auditoría: `spatie/laravel-activitylog` (`composer.json:28`), `activity()->log()`.
- Cifrado: `Hefesto\Shared\Casts\CifradoCast` de `hefesto/laravel-shared` (instalado en la raíz). Lanza ante texto manipulado; **no** usar `EncryptedSeguro`, que devuelve el crudo si no descifra.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: ningún caso llega al umbral de su regla de conveniencia (2 ramas en el tenant, eventos ya existentes de Laravel en el historial).
- **Strategy**, revisada con `claude-arquitecto.sh patron strategy`. La regla de conveniencia dice: «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas… Con 2 ramas no conviene: un if basta.» `ResolutorDeTenant` tiene 2 implementaciones (fija y membresía), así que no aplica. La interfaz existe porque el contrato de U7 (`ResolvesTenant`) y los tests necesitan inyectarla, no como patrón. El provider elige con un `match` de dos ramas.
- **Observer**, revisada con `claude-arquitecto.sh patron observer`. La regla de conveniencia dice: «Aplica Observer sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama condicional basta». El historial usa el sistema de eventos de Laravel que ya existe (`StateTransitioned` + `Event::listen`); no se introduce un mecanismo propio.
- `Dinero` y `Cantidad` son objetos de valor del dominio, y el outbox es el patrón transaccional de mensajería; ninguno está en el catálogo GoF ni agrega una jerarquía.

## Global

- Namespace `Hefesto\Modulos\Comun\`, carpeta `presets/modulos/comun/`. Tablas con prefijo `com_`; ULID como PK; `tenant_id string(64)` indexado.
- Tests en `tests/Generador/Modulos/Comun/` (namespace `Tests\Generador\Modulos\Comun`); fixtures en `.../Fixtures/` y `.../fixtures/`.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore` salvo el `scanDirectories` descrito.
- Commits en español, `git commit --only -- <rutas>`, sin atribución a IA.
- Carga: todo lo pesado (composer, pest, phpstan) por `~/bin/carga-segura`. No subir `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`. Nunca `pkill -f`. Nada de docker en local.
- Si falta `vendor/` en el worktree: `~/bin/carga-segura composer install --no-interaction --no-progress` antes de la Tarea 1 (no cuenta como tarea).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de los comandos de Pest locales: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.

## Tarea 1 — Esqueleto del módulo y tenancy

**Archivos:**
- `presets/modulos/comun/README.md`: qué trae; instalación manual (copiar migraciones, autoload PSR-4 `Hefesto\Modulos\Comun\` → `src/`, registrar el provider, requerir `hefesto/php`); variables `COMUN_TENANT_MODO`, `COMUN_TENANT_ID`, `COMUN_INDICE_VERSION`, `COMUN_INDICE_CLAVE_V1`.
- `presets/modulos/comun/config/comun.php`:
```php
return [
    'tenant' => [
        'modo' => env('COMUN_TENANT_MODO', 'fijo'),   // fijo | membresia
        'fijo' => env('COMUN_TENANT_ID'),
    ],
    'indice' => [
        'actual' => (int) env('COMUN_INDICE_VERSION', 1),
        'claves' => [1 => env('COMUN_INDICE_CLAVE_V1')], // base64 de 32 bytes; NUNCA APP_KEY
    ],
    'outbox' => ['intentos_max' => 5],
];
```
- `src/ComunServiceProvider.php`:
  - `mergeConfigFrom` de `config/comun.php` con la clave `comun`;
  - `singletonIf(ResolutorDeTenant::class, fn () => match (config('comun.tenant.modo')) { 'membresia' => new TenantDesdeUsuario, default => new TenantFijo })`;
  - el chequeo de `hefesto/php` de §Diagnóstico (c).
- `src/Tenancy/ResolutorDeTenant.php` (interface, `tenantActual(): ?string`), `TenantFijo.php` (lee `config('comun.tenant.fijo')`; string no vacío o null), `TenantDesdeUsuario.php` (como req-nucleo), `TenantNoResuelto.php` (`RuntimeException`), `TenantScope.php` (como req-nucleo).
- `src/Tenancy/PerteneceATenant.php`, trait de modelo:
  - `bootPerteneceATenant()` agrega `TenantScope`;
  - en `creating`, si `tenant_id` está vacío, lo toma del resolutor; si el resolutor da null, lanza `TenantNoResuelto`;
  - si viene un `tenant_id` explícito distinto del resuelto, lanza `TenantNoResuelto` («el tenant no sale de la petición»).
- `tests/Generador/Modulos/Comun/Arranque.php`, como el de req-nucleo:
  - `RUTA_MODULO='presets/modulos/comun'`;
  - `registrarAutoload()` registra `Hefesto\Modulos\Comun\` → módulo `src/` y los 4 prefijos de `packages/hefesto-php/src` (`Chile`, `Core`, `Crypto`, `StateMachine`);
  - `preparar()` registra el provider y corre `migrate:fresh` con `--path` = `database/migrations`, las migraciones del módulo y `tests/Generador/Modulos/Comun/fixtures/migrations`, solo si no existe `com_pruebas`; luego abre la transacción;
  - helper estático `conTenant(?string $tenant): void`, que hace `app()->instance(ResolutorDeTenant::class, …)` con una clase anónima.
- `tests/Generador/Modulos/Comun/fixtures/migrations/0001_01_01_000000_create_com_pruebas_table.php`: tabla `com_pruebas` con `ulid('id')->primary()`, `string('tenant_id',64)->index()`, `string('estado',32)->default('borrador')`, `text('rut')->nullable()`, `string('rut_hash',80)->nullable()->index()`, `text('correo')->nullable()`, `string('correo_hash',80)->nullable()->index()`, `bigInteger('monto')->default(0)`, `bigInteger('cantidad')->default(0)` y timestamps.
- `tests/Generador/Modulos/Comun/Fixtures/ModeloDePrueba.php`: `Model` con `HasUlids` y `PerteneceATenant`, tabla `com_pruebas`, `$guarded = []`. Las tareas siguientes le agregan casts y traits.
- `phpstan.neon` raíz: `scanDirectories` (§Diagnóstico b).
- `.env.example`: agregar, en una sección comentada «Módulo comun (solo si se instala)», las claves `COMUN_TENANT_MODO`, `COMUN_TENANT_ID`, `COMUN_INDICE_VERSION` y `COMUN_INDICE_CLAVE_V1`, esta última **vacía**, con el comentario «base64 de 32 bytes, distinta de APP_KEY». Lo exige `tests/Generador/LosConfigDeLosPresetsEstanEnLaPlantillaTest.php` (aviso de dev-30). Ese test entra en la verificación de la Tarea 1: `verificar.sh nucleo-comun 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura comun-t1-plantilla -- php -d memory_limit=1G vendor/bin/pest tests/Generador/LosConfigDeLosPresetsEstanEnLaPlantillaTest.php'`.

### Test de aceptación — `tests/Generador/Modulos/Comun/TenantTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Tenancy\ResolutorDeTenant;
use Hefesto\Modulos\Comun\Tenancy\TenantDesdeUsuario;
use Hefesto\Modulos\Comun\Tenancy\TenantFijo;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Comun\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

beforeEach(function () {
    Arranque::preparar();
    DB::table('com_pruebas')->insert([
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAA1', 'tenant_id' => 'A', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAA2', 'tenant_id' => 'A', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
        ['id' => '01JAAAAAAAAAAAAAAAAAAAAAB1', 'tenant_id' => 'B', 'estado' => 'borrador', 'monto' => 0, 'cantidad' => 0],
    ]);
});

it('sin tenant resuelto no ve ninguna fila (falla cerrado)', function () {
    Arranque::conTenant(null);
    expect(ModeloDePrueba::query()->count())->toBe(0);
});

it('con tenant solo ve sus filas y un id ajeno no se encuentra', function () {
    Arranque::conTenant('A');
    expect(ModeloDePrueba::query()->count())->toBe(2)
        ->and(ModeloDePrueba::query()->find('01JAAAAAAAAAAAAAAAAAAAAAB1'))->toBeNull();
});

it('al crear rellena el tenant desde el resolutor', function () {
    Arranque::conTenant('A');
    $m = ModeloDePrueba::create([]);
    expect($m->tenant_id)->toBe('A');
});

it('crear sin tenant resuelto lanza TenantNoResuelto', function () {
    Arranque::conTenant(null);
    ModeloDePrueba::create([]);
})->throws(TenantNoResuelto::class);

it('un tenant_id explícito distinto del resuelto se rechaza', function () {
    Arranque::conTenant('A');
    ModeloDePrueba::create(['tenant_id' => 'B']);
})->throws(TenantNoResuelto::class);

it('el modo fijo lee la configuración y el modo membresía lee el usuario', function () {
    config(['comun.tenant.fijo' => 'ISLA-1']);
    expect((new TenantFijo)->tenantActual())->toBe('ISLA-1');
    config(['comun.tenant.fijo' => '']);
    expect((new TenantFijo)->tenantActual())->toBeNull();

    $usuario = (new User)->forceFill(['id' => 7, 'tenant_id' => 'T-9']);
    auth()->setUser($usuario);
    expect((new TenantDesdeUsuario)->tenantActual())->toBe('T-9');
});

it('el provider elige la estrategia según comun.tenant.modo', function () {
    app()->forgetInstance(ResolutorDeTenant::class);
    app()->offsetUnset(ResolutorDeTenant::class);
    config(['comun.tenant.modo' => 'membresia']);
    (new \Hefesto\Modulos\Comun\ComunServiceProvider(app()))->register();
    expect(app(ResolutorDeTenant::class))->toBeInstanceOf(TenantDesdeUsuario::class);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh nucleo-comun 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php'`
2. Implementar los archivos de la tarea.
3. Verde: `bash $S/verificar.sh nucleo-comun 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php'`
4. PHPStan completo: `bash $S/verificar.sh nucleo-comun 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh nucleo-comun 1 './vendor/bin/pint --test presets/modulos/comun tests/Generador/Modulos/Comun'`
6. Commit: `feat(comun): esqueleto del módulo y tenant por isla o membresía, que falla cerrado`.

## Tarea 2 — `Dinero` y `Cantidad`

**Archivos:**
- `src/Dinero/Dinero.php`, `final readonly`, `public int $clp`:
  - `static clp(int): self`;
  - `sumar(self): self` y `restar(self): self`, que lanzan `\OverflowException` si el resultado pasa `PHP_INT_MAX`/`PHP_INT_MIN`;
  - `noNegativo(): self`, que lanza `DineroNegativo` (`\DomainException`) si `clp < 0`;
  - `esCero(): bool`;
  - `aArray(): array{cantidad:int, unidad:'clp'}`;
  - `static desdeArray(array): self`, que exige `unidad === 'clp'` y `cantidad` int, si no `\InvalidArgumentException`.
- `src/Dinero/Cantidad.php`, `final readonly`, `public int $milesimas`:
  - `static desdeTexto(string): self` acepta `5`, `5,25`, `0.125` y `-2`, coma o punto, a lo más 3 decimales; si no, `\InvalidArgumentException`. Usa aritmética de strings, sin float.
  - `aTexto(): string` usa coma decimal y sin ceros de cola (`5000` → `'5'`, `5250` → `'5,25'`, `125` → `'0,125'`, `-2000` → `'-2'`).
  - `static unidades(int): self` = ×1000.
- `src/Dinero/DineroCast.php` y `CantidadCast.php` (`CastsAttributes`): una columna bigint ↔ VO. `null` ↔ `null`. Guardar un int suelto lanza `\InvalidArgumentException`: solo se aceptan VO.
- `ModeloDePrueba`: casts `monto` → `DineroCast`, `cantidad` → `CantidadCast`.

### Test de aceptación — `tests/Generador/Modulos/Comun/DineroYCantidadTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Comun\Dinero\DineroNegativo;
use Tests\Generador\Modulos\Comun\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

it('suma y resta pesos enteros y detecta overflow', function () {
    expect(Dinero::clp(1000)->sumar(Dinero::clp(250))->clp)->toBe(1250)
        ->and(Dinero::clp(1000)->restar(Dinero::clp(1250))->clp)->toBe(-250);
    Dinero::clp(PHP_INT_MAX)->sumar(Dinero::clp(1));
})->throws(OverflowException::class);

it('noNegativo rechaza montos bajo cero', function () {
    Dinero::clp(-1)->noNegativo();
})->throws(DineroNegativo::class);

it('serializa como {cantidad, unidad} y rechaza otra unidad', function () {
    expect(Dinero::clp(1028160)->aArray())->toBe(['cantidad' => 1028160, 'unidad' => 'clp'])
        ->and(Dinero::desdeArray(['cantidad' => 5, 'unidad' => 'clp'])->clp)->toBe(5);
    Dinero::desdeArray(['cantidad' => 5, 'unidad' => 'uf']);
})->throws(InvalidArgumentException::class);

it('lee y escribe cantidades en milésimas sin float', function (string $texto, int $milesimas, string $vuelta) {
    $c = Cantidad::desdeTexto($texto);
    expect($c->milesimas)->toBe($milesimas)->and($c->aTexto())->toBe($vuelta);
})->with([
    ['5', 5000, '5'],
    ['5,25', 5250, '5,25'],
    ['0.125', 125, '0,125'],
    ['-2', -2000, '-2'],
    ['0,1', 100, '0,1'],
]);

it('rechaza más de tres decimales o texto no numérico', function (string $malo) {
    Cantidad::desdeTexto($malo);
})->with(['0,1255', 'abc', '', '1,2,3'])->throws(InvalidArgumentException::class);

it('los casts guardan bigint y devuelven el objeto de valor', function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    $m = ModeloDePrueba::create(['monto' => Dinero::clp(864000), 'cantidad' => Cantidad::desdeTexto('0,125')]);
    $fila = \Illuminate\Support\Facades\DB::table('com_pruebas')->where('id', $m->id)->first();
    expect((int) $fila->monto)->toBe(864000)->and((int) $fila->cantidad)->toBe(125);
    $leido = ModeloDePrueba::query()->findOrFail($m->id);
    expect($leido->monto)->toBeInstanceOf(Dinero::class)->and($leido->monto->clp)->toBe(864000)
        ->and($leido->cantidad->aTexto())->toBe('0,125');
});

it('el cast no acepta un int suelto', function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    ModeloDePrueba::create(['monto' => 5]);
})->throws(InvalidArgumentException::class);
```

### Pasos
Rojo, verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh nucleo-comun 2` sobre `tests/Generador/Modulos/Comun/DineroYCantidadTest.php`. Commit: `feat(comun): Dinero y Cantidad como objetos de valor en enteros, con sus casts`.

## Tarea 3 — Índice de búsqueda sobre PII

**Archivos:**
- `src/Busqueda/IndiceDeBusqueda.php`:
  - constructor `(\Hefesto\Crypto\BlindIndex $indice)`;
  - `hash(string $contexto, string $normalizador, string $valor): string` y `candidatos(string $contexto, string $normalizador, string $valor): list<string>`;
  - `static normalizar(string $normalizador, string $valor): string`:
    - `rut` → `\Hefesto\Chile\Rut::parse($valor)->canonical()`;
    - `correo` → `mb_strtolower(trim($valor))`;
    - `telefono` → solo dígitos; 9 dígitos que empiezan con 9 → `+56` + dígitos; 11 dígitos que empiezan con `56` → `+` + dígitos;
    - cualquier otro caso, o un normalizador desconocido → `\InvalidArgumentException`.
- El provider registra `singleton(IndiceDeBusqueda::class, …)` con `KeyRing::fromConfig(['current' => config('comun.indice.actual'), 'keys' => config('comun.indice.claves')])`. Se resuelve de forma perezosa: sin clave, `NucleoMisconfigured` al pedirlo, no al arrancar.
- `src/Busqueda/TieneCamposBuscables.php`, trait:
  - el modelo implementa `protected function camposBuscables(): array<string,string>` (`campo => normalizador`);
  - en `saving`, para cada campo: si el valor (ya descifrado por su cast) es null o `''`, pone `<campo>_hash` en null; si no, `hash("{$tabla}.{$campo}", …)`;
  - scope `scopeBuscarPor(Builder $q, string $campo, string $valor)` que hace `whereIn("{$campo}_hash", candidatos(...))`, y si el campo no está declarado lanza `\InvalidArgumentException`.
- `ModeloDePrueba`: usa el trait con `['rut' => 'rut', 'correo' => 'correo']`.

### Test de aceptación — `tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Core\NucleoMisconfigured;
use Hefesto\Modulos\Comun\Busqueda\IndiceDeBusqueda;
use Tests\Generador\Modulos\Comun\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

function claveDePrueba(string $byte): string
{
    return base64_encode(str_repeat($byte, 32));
}

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => claveDePrueba('k')]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
});

it('el mismo RUT en distintos formatos da el mismo hash, versionado', function () {
    $i = app(IndiceDeBusqueda::class);
    $a = $i->hash('com_pruebas.rut', 'rut', '11.111.111-1');
    expect($a)->toMatch('/\Av1:[0-9a-f]{64}\z/')
        ->and($i->hash('com_pruebas.rut', 'rut', '111111111'))->toBe($a)
        ->and($i->hash('otra.rut', 'rut', '11.111.111-1'))->not->toBe($a);
});

it('normaliza correo y teléfono chileno', function () {
    expect(IndiceDeBusqueda::normalizar('correo', '  Ana@Ejemplo.CL '))->toBe('ana@ejemplo.cl')
        ->and(IndiceDeBusqueda::normalizar('telefono', '9 8765 4321'))->toBe('+56987654321')
        ->and(IndiceDeBusqueda::normalizar('telefono', '+56 9 8765 4321'))->toBe('+56987654321');
});

it('rechaza RUT inválido, teléfono raro y normalizador desconocido', function (string $n, string $v) {
    IndiceDeBusqueda::normalizar($n, $v);
})->with([['rut', '11.111.111-2'], ['telefono', '123'], ['dni', 'x']])->throws(InvalidArgumentException::class);

it('mantiene los hashes al guardar y busca exacto', function () {
    $m = ModeloDePrueba::create(['rut' => '22.222.222-2', 'correo' => 'Pepa@Ejemplo.cl']);
    expect($m->rut_hash)->toMatch('/\Av1:/')
        ->and(ModeloDePrueba::query()->buscarPor('rut', '22222222-2')->pluck('id')->all())->toBe([$m->id])
        ->and(ModeloDePrueba::query()->buscarPor('correo', 'pepa@ejemplo.cl')->count())->toBe(1);
    $m->update(['correo' => null]);
    expect($m->fresh()->correo_hash)->toBeNull();
});

it('tras rotar la clave sigue encontrando hashes de la versión anterior', function () {
    $m = ModeloDePrueba::create(['rut' => '11.111.111-1']);
    config(['comun.indice.actual' => 2, 'comun.indice.claves' => [1 => claveDePrueba('k'), 2 => claveDePrueba('z')]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    expect(ModeloDePrueba::query()->buscarPor('rut', '11111111-1')->pluck('id')->all())->toBe([$m->id]);
});

it('sin clave configurada falla al resolver el índice', function () {
    config(['comun.indice.claves' => [1 => null]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    app(IndiceDeBusqueda::class);
})->throws(NucleoMisconfigured::class);
```

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-comun 3` sobre `IndiceDeBusquedaTest.php`. Commit: `feat(comun): índice de búsqueda exacta sobre PII cifrada con rotación de clave`.

## Tarea 4 — Idempotencia

**Archivos:**
- Migración `presets/modulos/comun/database/migrations/0001_create_com_solicitudes_table.php`: `ulid id`, `string tenant_id 64`, `string clave 191`, `char huella 64`, `json resultado`, timestamps, `unique(['tenant_id','clave'])`.
- `src/Idempotencia/Idempotencia.php`:
  - `ejecutar(string $clave, array $entrada, \Closure $operacion): array`;
  - la huella es el `sha256` del `json_encode` de `$entrada` con claves ordenadas recursivamente (`JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE`);
  - dentro de `DB::transaction`: busca por `(tenant, clave)` con `lockForUpdate`;
    - si existe con la misma huella, devuelve `resultado` sin llamar a la operación;
    - si existe con otra huella, lanza `ClaveIdempotenciaReutilizada` (`\DomainException`);
    - si no existe, ejecuta la operación, que debe devolver un array JSON, y guarda la fila;
  - si al insertar salta `UniqueConstraintViolationException` (carrera), relee y aplica la misma regla;
  - sin tenant, `TenantNoResuelto`; una clave vacía o de más de 191 caracteres lanza `\InvalidArgumentException`.

### Test de aceptación — `tests/Generador/Modulos/Comun/IdempotenciaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Idempotencia\ClaveIdempotenciaReutilizada;
use Hefesto\Modulos\Comun\Idempotencia\Idempotencia;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Tests\Generador\Modulos\Comun\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('la misma clave y entrada no repite el efecto y devuelve el mismo resultado', function () {
    $llamadas = 0;
    $op = function () use (&$llamadas) { $llamadas++; return ['cobro_id' => 'X', 'monto' => 3000]; };
    $i = app(Idempotencia::class);
    $r1 = $i->ejecutar('req-1', ['monto' => 3000, 'medio' => 'efectivo'], $op);
    $r2 = $i->ejecutar('req-1', ['medio' => 'efectivo', 'monto' => 3000], $op); // otro orden, misma huella
    expect($llamadas)->toBe(1)->and($r2)->toBe($r1);
});

it('la misma clave con otra entrada se rechaza', function () {
    $i = app(Idempotencia::class);
    $i->ejecutar('req-2', ['monto' => 1], fn () => ['ok' => true]);
    $i->ejecutar('req-2', ['monto' => 2], fn () => ['ok' => true]);
})->throws(ClaveIdempotenciaReutilizada::class);

it('la clave es por tenant', function () {
    $i = app(Idempotencia::class);
    $i->ejecutar('req-3', ['a' => 1], fn () => ['t' => 'A']);
    Arranque::conTenant('B');
    expect($i->ejecutar('req-3', ['a' => 1], fn () => ['t' => 'B']))->toBe(['t' => 'B']);
});

it('si la operación falla no queda registro y se puede reintentar', function () {
    $i = app(Idempotencia::class);
    try { $i->ejecutar('req-4', [], fn () => throw new RuntimeException('caída')); } catch (RuntimeException) {}
    expect($i->ejecutar('req-4', [], fn () => ['ok' => 1]))->toBe(['ok' => 1]);
});

it('sin tenant no ejecuta', function () {
    Arranque::conTenant(null);
    app(Idempotencia::class)->ejecutar('req-5', [], fn () => []);
})->throws(TenantNoResuelto::class);

it('rechaza claves vacías o demasiado largas', function (string $clave) {
    app(Idempotencia::class)->ejecutar($clave, [], fn () => []);
})->with(['', str_repeat('x', 192)])->throws(InvalidArgumentException::class);
```

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-comun 4` sobre `IdempotenciaTest.php`. Commit: `feat(comun): idempotencia por clave y tenant para operaciones de dinero y stock`.

## Tarea 5 — Outbox de negocio

**Archivos:**
- Migración `0002_create_com_outbox_table.php`: `ulid id`, `string tenant_id 64` indexado, `string tipo 120`, `unsignedSmallInteger version`, `json carga`, `unsignedTinyInteger intentos default 0`, `timestamp entregado_en nullable`, `timestamp fallido_en nullable`, `text ultimo_error nullable`, timestamps, `index(['entregado_en','fallido_en'])`.
- `src/Outbox/Outbox.php`:
  - `publicar(string $tipo, array $carga, int $version = 1): string` inserta la fila con el tenant del resolutor (sin tenant, `TenantNoResuelto`) y devuelve el id. Rechaza con `\InvalidArgumentException` un `tipo` que no cumpla `/\A[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+\z/`. Despacha `DespacharOutbox` con `->afterCommit()`.
  - `alRecibir(string $tipo, callable $handler): void` registra un handler en memoria (singleton).
  - `procesarPendientes(int $limite = 100): int`:
    - toma las filas sin `entregado_en` ni `fallido_en`, **sin TenantScope**, porque el despachador corre fuera de la petición;
    - llama a cada handler de su `tipo` con `MensajeOutbox` (`final readonly`: `id, tenantId, tipo, version, carga`);
    - si salen todos bien, marca `entregado_en`;
    - si alguno lanza, suma `intentos` y guarda `ultimo_error` (solo la clase y el mensaje, máx. 500 chars). Al llegar a `config('comun.outbox.intentos_max')` marca `fallido_en` y hace `report()`;
    - un tipo sin handlers se marca entregado;
    - devuelve cuántos procesó.
- `src/Outbox/DespacharOutbox.php`: job `ShouldQueue` que llama a `procesarPendientes()`.
- `src/Consola/ProcesarOutbox.php`: comando `comun:outbox` que llama a `procesarPendientes()` e imprime el conteo. El provider lo registra y lo programa cada minuto.
- `HeadlessRebuildOutbox` no se toca.

### Test de aceptación — `tests/Generador/Modulos/Comun/OutboxTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Outbox\DespacharOutbox;
use Hefesto\Modulos\Comun\Outbox\MensajeOutbox;
use Hefesto\Modulos\Comun\Outbox\Outbox;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Tests\Generador\Modulos\Comun\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('publicar guarda en la misma transacción y encola el despacho', function () {
    Queue::fake();
    $id = app(Outbox::class)->publicar('documento.emitido', ['documento_id' => 'D1', 'total' => ['cantidad' => 1190, 'unidad' => 'clp']]);
    $fila = DB::table('com_outbox')->where('id', $id)->first();
    expect($fila->tenant_id)->toBe('A')->and($fila->tipo)->toBe('documento.emitido')->and((int) $fila->version)->toBe(1);
    Queue::assertPushed(DespacharOutbox::class);
});

it('si la transacción se revierte no queda mensaje', function () {
    Queue::fake();
    try {
        DB::transaction(function () {
            app(Outbox::class)->publicar('documento.emitido', []);
            throw new RuntimeException('rollback');
        });
    } catch (RuntimeException) {}
    expect(DB::table('com_outbox')->count())->toBe(0);
});

it('entrega a los handlers del tipo y marca entregado', function () {
    $recibidos = [];
    $o = app(Outbox::class);
    $o->alRecibir('documento.emitido', function (MensajeOutbox $m) use (&$recibidos) { $recibidos[] = [$m->tenantId, $m->carga['documento_id']]; });
    Queue::fake();
    $id = $o->publicar('documento.emitido', ['documento_id' => 'D9']);
    expect($o->procesarPendientes())->toBe(1)
        ->and($recibidos)->toBe([['A', 'D9']])
        ->and(DB::table('com_outbox')->where('id', $id)->value('entregado_en'))->not->toBeNull();
    expect($o->procesarPendientes())->toBe(0);
});

it('un handler que falla reintenta y al tope queda fallido', function () {
    config(['comun.outbox.intentos_max' => 2]);
    $o = app(Outbox::class);
    $o->alRecibir('caja.cerrada', fn () => throw new RuntimeException('sin red'));
    Queue::fake();
    $id = $o->publicar('caja.cerrada', []);
    $o->procesarPendientes();
    $f = DB::table('com_outbox')->where('id', $id)->first();
    expect((int) $f->intentos)->toBe(1)->and($f->fallido_en)->toBeNull()->and($f->ultimo_error)->toContain('sin red');
    $o->procesarPendientes();
    expect(DB::table('com_outbox')->where('id', $id)->value('fallido_en'))->not->toBeNull();
});

it('rechaza tipos mal formados', function (string $tipo) {
    app(Outbox::class)->publicar($tipo, []);
})->with(['Documento', 'documento', 'documento.', 'doc emitido'])->throws(InvalidArgumentException::class);

it('el comando procesa los pendientes', function () {
    Queue::fake();
    app(Outbox::class)->publicar('stock.bajo', ['articulo_id' => 'P1']);
    $this->artisan('comun:outbox')->expectsOutputToContain('1')->assertExitCode(0);
});
```

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-comun 5` sobre `OutboxTest.php`. Commit: `feat(comun): outbox transaccional de eventos de negocio con reintentos`.

## Tarea 6 — Historial de transiciones (con `StateTransitioned` ampliado)

**Archivos del paquete `packages/hefesto-php`** (cambio aditivo):
- `src/StateMachine/StateTransitioned.php`: agregar al final `public ?string $modelType = null` y `public int|string|null $modelKey = null`.
- `src/StateMachine/HasDeclarativeStateMachine.php:84`: pasar `$this->getMorphClass()` y `$this->getKey()`.
- `README.md:40`: documentar los dos campos.
- `tests/StateMachine/HasDeclarativeStateMachineTest.php`: en el caso de `:103-119`, agregar la aserción de `modelType` (clase del fixture) y de `modelKey` (su id).

**Archivos del módulo:**
- Migración `0003_create_com_transiciones_table.php`:
  - columnas: `ulid id`, `string tenant_id 64` indexado, `string modelo_tipo`, `string modelo_id 64`, `string maquina 120`, `string accion 64`, `string desde 64`, `string hacia 64`, `text motivo nullable`, `string actor_id 64 nullable`, `string actor_rol 32 nullable`, `timestamp ocurrio_en`;
  - índice `(tenant_id, modelo_tipo, modelo_id)`.
- `src/Estados/Transicion.php`: modelo con `PerteneceATenant` y `HasUlids`, sin `updated_at`, con `motivo` → `CifradoCast`.
- `src/Estados/RegistrarTransicion.php`: listener de `StateTransitioned` que el provider registra con `Event::listen`.
  - Si el evento no trae `modelType`/`modelKey`, no registra y sale.
  - Si no hay tenant, hace `report(new TenantNoResuelto(...))` y no escribe.
  - Si no, crea la `Transicion`: `actor_id` = `auth()->id()` como string o null; `actor_rol` = `'usuario'` si hay usuario, si no `'sistema'`; `ocurrio_en` = `now()`.
  - Además escribe `activity()->withProperties(['maquina','accion','desde','hacia','modelo_tipo','modelo_id'])->log('transicion')`, **sin motivo**.
- `src/Estados/HistorialDeEstados.php`, trait de modelo: `historialDeEstados(): MorphMany` sobre `Transicion` (`modelo_tipo`/`modelo_id`).
- Fixtures:
  - `tests/Generador/Modulos/Comun/fixtures/statemachine/prueba.machine.json`, en formato `hefesto.statemachine/v1`: `machine` `Prueba`, `field` `estado`, `initial` `borrador`, `states` `[borrador, emitido, anulado]`, `final` `[anulado]`;
    - transición `emitir`: de `borrador` a `emitido`, sin guardas;
    - transición `anular`: de `borrador` o `emitido` a `anulado`, con `auditReasonRequired: true`.
  - El esquema exacto está en `schemas/statemachine/statemachine.schema.json`; los campos omitidos toman su valor por omisión.
  - `ModeloDePrueba` agrega `HasDeclarativeStateMachine` (con `stateMachinePath()` apuntando al fixture) y `HistorialDeEstados`.

### Test de aceptación del módulo — `tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\StateMachine\TransitionContext;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Comun\Arranque;
use Tests\Generador\Modulos\Comun\Fixtures\ModeloDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('cada transición queda en com_transiciones con modelo, acción y actor', function () {
    $m = ModeloDePrueba::create([]);
    $m->transition('emitir', new TransitionContext);
    $t = $m->historialDeEstados()->sole();
    expect($t->maquina)->toBe('Prueba')->and($t->accion)->toBe('emitir')
        ->and($t->desde)->toBe('borrador')->and($t->hacia)->toBe('emitido')
        ->and($t->modelo_id)->toBe((string) $m->id)->and($t->tenant_id)->toBe('A')
        ->and($t->actor_rol)->toBe('sistema');
});

it('el motivo se guarda cifrado y no llega a activity_log', function () {
    $m = ModeloDePrueba::create([]);
    $m->transition('anular', new TransitionContext(reason: 'Cliente Juan Pérez pidió anular'));
    $crudo = DB::table('com_transiciones')->value('motivo');
    expect($crudo)->not->toContain('Juan')
        ->and($m->historialDeEstados()->sole()->motivo)->toBe('Cliente Juan Pérez pidió anular');
    $props = DB::table('activity_log')->where('description', 'transicion')->latest('id')->value('properties');
    expect($props)->toContain('anular')->not->toContain('Juan');
});

it('con usuario autenticado registra su id y rol usuario', function () {
    $u = (new \Illuminate\Foundation\Auth\User)->forceFill(['id' => 42]);
    auth()->setUser($u);
    $m = ModeloDePrueba::create([]);
    $m->transition('emitir', new TransitionContext);
    expect($m->historialDeEstados()->sole()->only(['actor_id', 'actor_rol']))->toBe(['actor_id' => '42', 'actor_rol' => 'usuario']);
});

it('el historial de otro tenant no se ve', function () {
    $m = ModeloDePrueba::create([]);
    $m->transition('emitir', new TransitionContext);
    Arranque::conTenant('B');
    expect(\Hefesto\Modulos\Comun\Estados\Transicion::query()->count())->toBe(0);
});
```

### Pasos
1. Rojo del módulo: `bash $S/verificar.sh nucleo-comun 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php'`
2. Cambio en el paquete y su test. Verificación del paquete, con su vendor propio (solo por carga-segura):
   `bash $S/verificar.sh nucleo-comun 6 'cd packages/hefesto-php && ~/bin/carga-segura composer install --no-interaction --no-progress && ./vendor/bin/pest tests/StateMachine && ./vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=2G --no-progress'`
3. Implementar el listener, el modelo y el trait. Verde del módulo con el mismo comando del paso 1, sin `--rojo`.
4. PHPStan raíz completo y Pint, como en la Tarea 1.
5. Commit: `feat(comun): historial de transiciones de estado, con el modelo en StateTransitioned`.

## Verificación final

- `bash $S/verificar.sh nucleo-comun final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Comun'`
- `bash $S/verificar.sh nucleo-comun final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-comun final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun final 'universal-pattern-detector --with-semgrep .'`

La suite con MariaDB y Postgres la corre el CI del PR; en local no hay docker por la pausa de carga.

## Fuera de alcance

- `BuscaTitularesCompuesto` (ARCOP): va en el plan de `clientes`, que trae la primera fuente de titulares.
- El módulo `requerimientos` y su `Tenancy` propio, que migra a `comun` en otro carril.
- `module add`, el catálogo `schemas/catalogo-modulos/v1.json` (se declara cuando haya un módulo usable para un cliente, con `clientes`) y `TransitionContext`.
- Docker, navegador, subir el cupo de carga-segura, `pkill -f`.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO

## Enmienda del arquitecto (1-dic noche): `tenant_id` inmutable tras crear

Hallazgo de la revisión automática de seguridad sobre el commit del constructor: `PerteneceATenant` solo protege `creating`. Un `update(['tenant_id' => <otro>])` o una asignación directa seguida de `save()` mueve el registro a otro tenant. Es una fuga entre tenants (IDOR por escritura).

En `PerteneceATenant::bootPerteneceATenant`:
- registrar `static::updating`: si `$model->isDirty('tenant_id')`, lanzar `TenantNoResuelto` con el mensaje «El tenant de un registro no se puede cambiar».
- en `initializePerteneceATenant`, sacar `tenant_id` de la asignación masiva. Si el modelo usa `$fillable`, se quita de ahí; si usa `$guarded`, se agrega con `mergeGuarded(['tenant_id'])`.

Test obligatorio, en `tests/Feature/Comun/TenantInmutableTest.php` (SQLite), con el modelo de prueba que ya usan los tests de tenancy de la Tarea 1:
```php
it('impide cambiar el tenant_id de un registro existente', function () {
    $registro = /* modelo de prueba creado en el tenant A */;
    $registro->tenant_id = 'tenant-b';
    expect(fn () => $registro->save())->toThrow(TenantNoResuelto::class, 'El tenant de un registro no se puede cambiar');
    expect($registro->fresh()->tenant_id)->toBe('tenant-a');
});
it('ignora tenant_id en asignación masiva', function () {
    $registro = /* modelo de prueba creado en el tenant A */;
    $registro->fill(['tenant_id' => 'tenant-b']);
    expect($registro->isDirty('tenant_id'))->toBeFalse();
});
```
Verificación: `verificar.sh nucleo-comun 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura comun-tenant-inmutable -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Comun/TenantInmutableTest.php'`.
