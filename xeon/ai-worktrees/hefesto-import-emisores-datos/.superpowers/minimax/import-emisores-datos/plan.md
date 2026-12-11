# Plan: emisores PHP de datos de `scaffold import` (carril 4, `import-emisores-datos`)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import` (o el worktree propio del carril, creado desde la rama
`feature/scaffold-import` con el carril 1 terminado). Diseño (LEERLO): `docs/superpowers/specs/2026-11-26-scaffold-import-design.md`,
secciones 2 y 3. Este carril compila un `ModuloIr` **ya validado** a una lista de archivos en memoria
(`list<ArchivoEmitido>`, ruta relativa a `presets/modulos/<slug>/`). **Ningún emisor escribe a disco** (eso es el
carril 6) y ninguno toca Filament, policies ni tests emitidos (carril 5).

## Diagnóstico

- Entrada real (carril 1, commiteado): `generador/Importador/Ir/ModuloIr.php:15` guarda el IR completo en
  `private readonly array $ir`; expone `slug()`, `version()`, `nombre()`, `entidades()` y `aArray()`. Constructor
  privado: el único camino normal es `ModuloIr::desdeArchivo|desdeArray(…, ValidadorIr)`. Los tests de entrada hostil
  fuerzan un `ModuloIr` sin validar con `ReflectionClass::newInstanceWithoutConstructor()` + `ReflectionProperty::setValue`
  sobre `ir` (comprobado en PHP 8.4.28: inicializa la propiedad readonly no inicializada).
- `ValidadorIr` usa los patrones del esquema con modificador `D` (`generador/Importador/Ir/ValidadorIr.php:606`), así
  que un IR validado no trae saltos de línea finales en identificadores. Los emisores igual **re-validan** cada
  identificador (defensa en profundidad) en un solo punto: `Datos\Esquema::desdeModulo()`, con regex `…$/D`.
- El esquema **no** restringe el texto de `default` (string libre), `module.name` ni `source.file`. Regla del carril:
  el texto libre nunca entra al código emitido; `default` se emite solo con `var_export()` (literal PHP escapado).
- Versiones (`composer.lock`): `laravel/framework` v13.42.0, `pestphp/pest` v4.7.8, `laravel/pint` v1.30.5,
  `phpstan/phpstan` 2.3.1 + larastan, `hefesto/laravel-shared` v0.1.0. PHP 8.4.28 con `pdo_sqlite`.
- Cast de cifrado: `Hefesto\Shared\Casts\EncryptedSeguro` existe en `vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:36`;
  cifra con `Crypt::encryptString` (solo texto) ⇒ campos cifrados de tipo `json` o `boolean` no se pueden emitir
  (`ErrorDeEmision`).
- Estilo de casts: `app/Models/User.php:118` usa `protected function casts(): array` sin docblock (lo hereda). Se sigue.
- Relaciones con genéricos de larastan: `app/Models/OnboardingStep.php:33` (`/** @return BelongsTo<OnboardingTour, $this> */`).
- **Descubrimiento de policies (lo pidió el carril 5):** `vendor/laravel/framework/src/Illuminate/Auth/Access/Gate.php:724-744`
  (`guessPolicyName`, sin callback propio en la app: `grep guessPolicyNamesUsing app bootstrap config` vacío) genera,
  para `App\Modulos\X\Models\Y`, los candidatos `App\Modulos\X\Models\Policies\YPolicy`, `App\Modulos\X\Policies\YPolicy`,
  `App\Modulos\Policies\YPolicy`, `App\Policies\YPolicy` (en ese orden, el primero que exista). ⇒ **`App\Modulos\X\Policies\YPolicy`
  se descubre sola**, salvo que exista `App\Modulos\X\Models\Policies\YPolicy`. No hace falta `Gate::policy`.
  El autoload `"App\\": "app/"` (`composer.json:49`) resuelve `app/Modulos/**` sin tocar composer.
- `phpstan.neon:35-36` analiza `generador` y **todo** `presets/` a nivel 8: cuando el carril 6 escriba
  `presets/modulos/<slug>/app/**`, los modelos emitidos se analizan. Por eso los dorados de este plan se
  comprobaron con larastan nivel 8 (ver «Comprobado por el arquitecto»).
- Portabilidad: `tests/Feature/MigracionesPortablesTest.php:110-116` exige que toda migración con
  `DB::statement|unprepared` pregunte por el driver. Ese test mira `database/migrations` del proyecto; este carril
  replica la misma regex sobre lo emitido.
- `tests/Pest.php:16` liga `Tests\TestCase` (Laravel) a `tests/Generador`: los tests tienen `config()`, `DB`,
  `Auth`, `actingAs`. En el worktree **no hay `.env`** (avisos de dotenv en Pest, no fallan) y por lo tanto **no hay
  APP_KEY**: los tests que cifran fijan `app.key` y olvidan el `encrypter` antes de usarlo.
- `Schema::getTableListing()` en sqlite devuelve `main.<tabla>`: los tests usan `Schema::hasTable()`.
- **RLS con `FORCE` en PostgreSQL:** con la política `current_setting('app.tenant_id', true)` la app vería cero
  filas si nadie fija la variable. Este carril emite además `app/Modulos/<S>/Http/Middleware/FijarTenantEnPostgres.php`
  (Tarea 3): en pgsql hace `select set_config('app.tenant_id', ?, false)` con el tenant del usuario (o `''` sin
  usuario: cero filas, falla cerrada) y lo vuelve a `''` en `terminate()` para que una conexión reutilizada
  (Octane) no arrastre el tenant anterior; en otros motores no hace nada. Se emite con la misma condición que el
  scope (`multi_tenant_key` y al menos una entidad `rls_isolated`): usa `AlcanceDeTenant::tenantActual()` y, sin
  entidades aisladas, no hay políticas que alimentar. **Registrarlo** (después de `auth`) es del carril 6.
- **Desvío deliberado del encargo, por seguridad (aprobado por el coordinador):** el encargo decía «en `creating` asigna la clave del usuario si
  viene vacía». Eso deja crear filas en otro tenant mandando la clave explícita (IDOR). El scope emitido: asigna si
  viene vacía; si viene con otro tenant ⇒ `AuthorizationException`; sin usuario autenticado exige clave explícita
  (seeders/colas); en `updating` prohíbe cambiar la clave. Además la clave de tenant **no** va en `$fillable` de
  los modelos aislados.
- Campo de la máquina de estados: queda en `$fillable`, pero el modelo impone el grafo (`saving`): una fila nueva
  nace en `initial`; un cambio que no está en `TRANSICIONES` lanza. El step-up MFA sigue en la acción (carril 5,
  `Gate::allows('step-up-mfa')`); el modelo expone `transicionExigeMfa()`.

### Comprobado por el arquitecto (antes de sellar)

Los 12 archivos dorados de las Tareas 2-4 se escribieron a mano en
`/home/cesar/ai-worktrees/_planes/import/import-emisores-datos/scratch/{vet,aca}` y:
`php -l` limpio; `vendor/bin/pint --test` → `passed`; PHPStan nivel 8 + larastan → `[OK] No errors`; ejecución real
en sqlite en memoria (app del worktree arrancada): migraciones `up`/`down` (quedan 0 tablas), PII cifrada en la
columna, `tutor_rut_hash` = HMAC esperado, `dondeHash` encuentra 1, tenant B ve 0, sin usuario 0, transición
inválida bloqueada, `calcularCalculoDosisMg()` = 9.38, pivote `alumno_curso` con `attach`; el middleware no ejecuta nada en sqlite y, con una conexión pgsql simulada
(Mockery), llama `set_config` con `['t-a']` en `handle` y con `['']` en `terminate`. Las 17 variantes de IR
usadas por los tests (abajo) pasan `ValidadorIr` real.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí — Composite.**
- Casos concretos: cuatro emisores hoja con la misma interfaz `Emisor` (`MigracionPortableEmitter`,
  `ModeloEloquentEmitter`, `HashDeBusquedaEmitter`, `AlcanceDeTenantEmitter`) y un compuesto `EmisoresDeDatos`
  que también implementa `Emisor`, junta sus salidas, rechaza rutas duplicadas y ordena. El carril 6 (y el carril 5,
  que agregará los suyos) trata igual a un emisor suelto que al grupo.
- Regla de conveniencia (`claude-arquitecto.sh patron composite`): «Aplica Composite sólo si se cumple alguna de
  las 2 condiciones de aplicabilidad del sitio» — se cumple la segunda: «quieras que el código cliente trate
  elementos simples y complejos de la misma forma».
- Enlace: https://refactoring.guru/es/design-patterns/composite
- No se aplica ningún otro patrón: el resto son funciones puras de plantilla.

## Contratos compartidos con el carril 5 (contenido idéntico byte a byte)

Cuatro archivos: `ArchivoEmitido.php`, `Emisor.php`, `Nombres.php`, `ErrorDeEmision.php`. Las regex llevan `D`
(un `$` sin `D` acepta un salto de línea final).

`generador/Importador/Emisor/ArchivoEmitido.php`:

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

/** Archivo que un emisor produce, relativo a la raíz del módulo (presets/modulos/<slug>/). */
final class ArchivoEmitido
{
    public function __construct(
        public readonly string $ruta,
        public readonly string $contenido,
    ) {
        if ($ruta === '' || str_starts_with($ruta, '/') || str_contains($ruta, '..') || preg_match('#^[A-Za-z0-9_./-]+$#D', $ruta) !== 1) {
            throw new \InvalidArgumentException("Ruta emitida inválida: {$ruta}");
        }
    }
}
```

`generador/Importador/Emisor/Emisor.php`:

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

use Generador\Importador\Ir\ModuloIr;

interface Emisor
{
    /** @return list<ArchivoEmitido> */
    public function emitir(ModuloIr $ir): array;
}
```

`generador/Importador/Emisor/Nombres.php`:

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

/** Conversión de nombres del IR a nombres PHP del módulo emitido. */
final class Nombres
{
    /** veterinaria_pro → VeterinariaPro */
    public static function studly(string $snake): string
    {
        if (preg_match('/^[a-z][a-z0-9_]*$/D', $snake) !== 1) {
            throw new \InvalidArgumentException("Nombre snake inválido: {$snake}");
        }

        return str_replace(' ', '', ucwords(str_replace('_', ' ', $snake)));
    }

    /** AtencionClinica → atencion_clinica */
    public static function snake(string $studly): string
    {
        if (preg_match('/^[A-Z][A-Za-z0-9]*$/D', $studly) !== 1) {
            throw new \InvalidArgumentException("Nombre studly inválido: {$studly}");
        }

        return strtolower((string) preg_replace('/(?<!^)[A-Z]/', '_$0', $studly));
    }

    /** veterinaria → App\Modulos\Veterinaria */
    public static function espacioDeModulo(string $slug): string
    {
        return 'App\\Modulos\\'.self::studly($slug);
    }
}
```

`generador/Importador/Emisor/ErrorDeEmision.php`:

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

final class ErrorDeEmision extends \RuntimeException {}
```

Ubicación (decidida): el PHP del módulo vive en `app/Modulos/<Studly>/{Models,Policies,Concerns,Scopes}/…` con
namespace `App\Modulos\<Studly>\…`. El trait de hash es `App\Modulos\<S>\Concerns\HashDeBusqueda` y el scope
`App\Modulos\<S>\Scopes\AlcanceDeTenant`.

## Tarea 1: contratos, `ErrorDeEmision` y lectura tipada del IR (`Datos\Esquema`)

Archivos:
- `generador/Importador/Emisor/ArchivoEmitido.php`, `Emisor.php`, `Nombres.php`, `ErrorDeEmision.php` — exactamente
  como en «Contratos compartidos» (el carril 5 crea los mismos cuatro, idénticos byte a byte; si al construir ya
  existen por el carril 5, comprobar con `diff` que son idénticos y no reescribirlos).
- `generador/Importador/Emisor/Datos/Guardia.php` — `final class Guardia`, métodos estáticos que devuelven el valor
  o lanzan `ErrorDeEmision` con mensaje `"{$que} inválido: ".json_encode($valor)`:
  - `slug(mixed $v): string` `/^[a-z][a-z0-9_]{1,39}$/D`
  - `entidad(mixed $v): string` `/^[A-Z][A-Za-z0-9]{0,63}$/D`
  - `identificador(mixed $v, string $que): string` `/^[a-z][a-z0-9_]{0,62}$/D` (tablas, campos, FK, pivotes, ids de regla)
  - `valorEnum(mixed $v): string` `/^[a-z0-9_]{1,63}$/D`
  - `enLista(mixed $v, list<string> $permitidos, string $que): string`
  - `booleano(mixed $v, string $que): bool`, `enteroOpcional(mixed $v, string $que): ?int`
  - `derivado(string $nombre): string` — valida `identificador` **y** `strlen ≤ 63` (límite de PostgreSQL;
    MariaDB 64). Se usa para todo nombre que genera el emisor o Laravel: `<campo>_hash`, `<campo>_lat`,
    `<campo>_lng`, `<tabla>_tenant`, `<tabla>_<col>_index`, `<tabla>_<col>_unique`, `<tabla>_<col>_foreign`,
    `<pivote>_<a>_<b>_primary`.
- `generador/Importador/Emisor/Datos/{Esquema,Entidad,Campo,Relacion,MaquinaDeEstado,ReglaDeNegocio}.php` —
  objetos `final` de solo lectura (propiedades `public readonly`, constructor privado o público sin lógica):
  - `Esquema`: `string $slug`, `?string $claveTenant`, `list<Entidad> $entidades`, `list<ReglaDeNegocio> $reglas`;
    `public static function desdeModulo(ModuloIr $ir): self`; `entidad(string $nombre): Entidad` (lanza si no
    existe); `espacio(): string` (= `Nombres::espacioDeModulo($this->slug)`); `tieneHashDeBusqueda(): bool`;
    `tieneTenantAislado(): bool` (= `claveTenant !== null` y alguna entidad `rlsIsolated`).
  - `Entidad`: `nombre`, `tabla`, `bool softDeletes`, `bool rlsIsolated`, `list<Campo> campos`,
    `list<Relacion> relaciones`, `?MaquinaDeEstado maquina`; `primaria(): Campo`; `campo(string): ?Campo`.
  - `Campo`: `nombre`, `tipo`, `bool nullable`, `bool primaria`, `bool unico`, `?int longitud`, `?int precision`,
    `?int escala`, `list<string> valores`, `bool tieneDefault`, `string|int|float|bool|null valorDefault`,
    `bool cifrado`, `bool hashBusqueda`, `bool arcopExportable`, `string arcopErasable`.
  - `Relacion`: `tipo` (`belongsTo|hasMany|belongsToMany`), `destino`, `claveForanea`, `?string pivote`,
    `string alBorrar` (`cascade|restrict|set_null`, por defecto `restrict`).
  - `MaquinaDeEstado`: `campo`, `inicial`, `list<array{desde: string, hacia: string, mfa: bool}> transiciones`.
  - `ReglaDeNegocio`: `id`, `entidad`, `list<string> entradas`, `string expresion`.

`Esquema::desdeModulo()` lee **solo** `$ir->aArray()`, comprueba tipos (todo valor que no es del tipo esperado ⇒
`ErrorDeEmision`) y aplica, en este orden:
1. Guardias de identificadores (arriba) en slug, `multi_tenant_key`, nombres/tablas de entidad, campos, FK,
   pivotes, `state_machine.field|initial|from|to`, `values`, ids/entradas de reglas; `type` ∈ los 15 tipos del IR;
   `on_delete`, `relation.type`, `arcop_erasable`, `storage` ∈ sus listas.
2. Coherencia que el emisor necesita: exactamente una primaria por entidad, de tipo `uuid|int|bigint|string`;
   destinos de relación y entidad de cada regla existen; entradas de regla son campos de su entidad; el campo de la
   máquina es `enum` y sus estados están en `values`.
3. Expresión de regla: ≤ 500 caracteres y tokenizable con `/\s*(?:(?<num>\d+(?:\.\d+)?)|(?<id>[a-z_][a-z0-9_]*)|(?<op>[-+*\/(),]))/A`
   consumiendo toda la cadena; todo identificador es una entrada o `round|min|max|abs` (la gramática completa la
   comprueba `CompiladorDeRegla` en la Tarea 4).
4. Restricciones de emisión (IR válido que no se puede emitir portable/seguro ⇒ `ErrorDeEmision`):
   - cifrado (`storage=encrypted_seguro`) con tipo `json` o `boolean`;
   - `default` presente y no null en un campo cifrado;
   - `default` en tipo `uuid|date|datetime|json|lat_lng`;
   - `default` de tipo PHP incompatible: `string|text|enum|rut_cl|phone_cl|email` exigen string;
     `int|bigint` exigen int; `decimal` int o float; `boolean` bool;
   - `default` de un `enum` que no está en `values`;
   - `unique` en `text|json|lat_lng` (MariaDB no indexa TEXT sin largo);
   - nombres derivados > 63 (vía `Guardia::derivado`): `<campo>_hash` si `searchable_hash`, `<campo>_lat|_lng`
     si `lat_lng` en claro, `<tabla>_tenant` si la entidad es aislada.

Archivos de test (la Tarea 1 crea el apoyo que usan las demás):

`tests/Generador/Importador/Emisores/ApoyoEmisores.php` (no termina en `Test.php`: Pest no lo corre; cada test lo
incluye con `require_once`):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Symfony\Component\Process\Process;

/** IR válido del corpus por nombre de archivo (minimo, veterinaria, multitenant_sin_rls). */
function emisoresIr(string $nombre): ModuloIr
{
    return ModuloIr::desdeArchivo(base_path("tests/Generador/fixtures/ir/validos/{$nombre}.json"), ValidadorIr::delScaffold(base_path()));
}

/** IR del corpus modificado ANTES de validar: pasa por el ValidadorIr real. */
function emisoresIrModificado(string $nombre, Closure $mutar): ModuloIr
{
    $ir = json_decode((string) file_get_contents(base_path("tests/Generador/fixtures/ir/validos/{$nombre}.json")), true, flags: JSON_THROW_ON_ERROR);

    return ModuloIr::desdeArray($mutar($ir), ValidadorIr::delScaffold(base_path()));
}

/** Fuerza un ModuloIr SIN validar (simula un IR manipulado después del validador). */
function emisoresIrManipulado(string $nombre, Closure $mutar): ModuloIr
{
    $valido = emisoresIr($nombre);
    $clase = new ReflectionClass(ModuloIr::class);
    $copia = $clase->newInstanceWithoutConstructor();
    $propiedad = $clase->getProperty('ir');
    $propiedad->setValue($copia, $mutar($propiedad->getValue($valido)));

    return $copia;
}

/** @param array<string, mixed> $ir */
function emisoresIrDe(array $ir): ModuloIr
{
    return ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path()));
}

/** @param list<array<string, mixed>> $entidades */
function emisoresIrBase(array $entidades): array
{
    return [
        'ir_version' => '1',
        'module' => ['slug' => 'pruebas', 'name' => 'Pruebas', 'version' => '1.0.0', 'source_stack' => 'sql', 'requires_presets' => [], 'multi_tenant_key' => null],
        'entities' => $entidades,
        'business_rules' => [],
    ];
}

function emisoresEntidad(string $nombre, string $tabla, array $campos, array $relaciones = []): array
{
    return ['name' => $nombre, 'table' => $tabla, 'soft_deletes' => false, 'auditable' => false, 'rls_isolated' => false, 'expose_headless' => false, 'fields' => $campos, 'relations' => $relaciones, 'state_machine' => null];
}

function emisoresCampo(string $nombre, string $tipo, array $extra = []): array
{
    return array_merge([
        'name' => $nombre, 'type' => $tipo, 'nullable' => false,
        'security' => ['classification' => 'public', 'storage' => 'plain', 'searchable_hash' => false, 'arcop_exportable' => false, 'arcop_erasable' => 'not_applicable'],
    ], $extra);
}

/**
 * @param  list<ArchivoEmitido>  $archivos
 * @return array<string, string>
 */
function emisoresMapa(array $archivos): array
{
    $mapa = [];
    foreach ($archivos as $archivo) {
        $mapa[$archivo->ruta] = $archivo->contenido;
    }
    ksort($mapa, SORT_STRING);

    return $mapa;
}

/** @return array<string, string> dorados de tests/Generador/fixtures/emisores/<modulo> cuya ruta empieza con $prefijo */
function emisoresDorado(string $modulo, string $prefijo = ''): array
{
    $raiz = base_path("tests/Generador/fixtures/emisores/{$modulo}");
    $mapa = [];
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS)) as $archivo) {
        $ruta = substr($archivo->getPathname(), strlen($raiz) + 1);
        if (str_starts_with($ruta, $prefijo)) {
            $mapa[$ruta] = (string) file_get_contents($archivo->getPathname());
        }
    }
    ksort($mapa, SORT_STRING);

    return $mapa;
}

function emisoresSintaxisValida(ArchivoEmitido $archivo): bool
{
    $tmp = (string) tempnam(sys_get_temp_dir(), 'emisor');
    file_put_contents($tmp, $archivo->contenido);
    $proceso = new Process([PHP_BINARY, '-l', $tmp]);
    $proceso->run();
    unlink($tmp);

    return $proceso->isSuccessful();
}
```

Test primero — `tests/Generador/Importador/Emisores/NombresYEsquemaTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\Nombres;

require_once __DIR__.'/ApoyoEmisores.php';

it('Nombres convierte entre snake y studly', function () {
    expect(Nombres::studly('veterinaria_pro'))->toBe('VeterinariaPro')
        ->and(Nombres::studly('veterinaria'))->toBe('Veterinaria')
        ->and(Nombres::snake('AtencionClinica'))->toBe('atencion_clinica')
        ->and(Nombres::snake('Paciente'))->toBe('paciente')
        ->and(Nombres::espacioDeModulo('veterinaria'))->toBe('App\\Modulos\\Veterinaria');
});

it('Nombres rechaza entradas que no son identificadores', function (Closure $llamada) {
    expect($llamada)->toThrow(InvalidArgumentException::class);
})->with([
    'snake con mayúscula' => [fn () => Nombres::studly('Vet')],
    'snake con punto y coma' => [fn () => Nombres::studly('vet;x')],
    'studly en minúscula' => [fn () => Nombres::snake('paciente')],
    'studly con barra' => [fn () => Nombres::snake('Pac\\iente')],
    'slug vacío' => [fn () => Nombres::espacioDeModulo('')],
    'snake con salto final' => [fn () => Nombres::studly("vet\n")],
    'studly con salto final' => [fn () => Nombres::snake("Paciente\n")],
]);

it('ArchivoEmitido rechaza rutas absolutas, con .. o con caracteres raros', function (string $ruta) {
    expect(fn () => new ArchivoEmitido($ruta, 'x'))->toThrow(InvalidArgumentException::class);
})->with(['', '/etc/passwd', '../x.php', 'a/../b.php', 'a b.php', "a\nb.php", "x.php\n"]);

it('Esquema lee veterinaria con tipos', function () {
    $e = Esquema::desdeModulo(emisoresIr('veterinaria'));

    expect($e->slug)->toBe('veterinaria')
        ->and($e->claveTenant)->toBe('tenant_id')
        ->and($e->espacio())->toBe('App\\Modulos\\Veterinaria')
        ->and(array_map(fn ($x) => $x->nombre, $e->entidades))->toBe(['Paciente', 'AtencionClinica'])
        ->and($e->entidad('Paciente')->primaria()->nombre)->toBe('id')
        ->and($e->entidad('Paciente')->campo('tutor_rut')?->hashBusqueda)->toBeTrue()
        ->and($e->entidad('Paciente')->campo('tutor_rut')?->cifrado)->toBeTrue()
        ->and($e->entidad('Paciente')->campo('especie')?->valores)->toBe(['canino', 'felino', 'exotico'])
        ->and($e->entidad('Paciente')->campo('especie')?->valorDefault)->toBe('canino')
        ->and($e->entidad('Paciente')->maquina?->transiciones)->toBe([
            ['desde' => 'activo', 'hacia' => 'hospitalizado', 'mfa' => false],
            ['desde' => 'hospitalizado', 'hacia' => 'alta', 'mfa' => true],
        ])
        ->and($e->entidad('AtencionClinica')->relaciones[0]->alBorrar)->toBe('restrict')
        ->and($e->entidad('Paciente')->relaciones[0]->alBorrar)->toBe('restrict')
        ->and($e->reglas[0]->entradas)->toBe(['peso_kg', 'dosis_mg_por_kg'])
        ->and($e->tieneHashDeBusqueda())->toBeTrue()
        ->and($e->tieneTenantAislado())->toBeTrue();
});

it('Esquema lee minimo y academia', function () {
    $minimo = Esquema::desdeModulo(emisoresIr('minimo'));
    $academia = Esquema::desdeModulo(emisoresIr('multitenant_sin_rls'));

    expect($minimo->tieneHashDeBusqueda())->toBeFalse()
        ->and($minimo->tieneTenantAislado())->toBeFalse()
        ->and($academia->claveTenant)->toBeNull()
        ->and($academia->entidad('Curso')->relaciones[0]->pivote)->toBe('alumno_curso')
        ->and($academia->entidad('Alumno')->campo('email')?->hashBusqueda)->toBeTrue();
});

it('Esquema re-valida cada identificador aunque el IR se haya manipulado después del validador', function (Closure $mutar) {
    expect(fn () => Esquema::desdeModulo(emisoresIrManipulado('veterinaria', $mutar)))->toThrow(ErrorDeEmision::class);
})->with([
    'tabla con SQL' => [function (array $ir) { $ir['entities'][0]['table'] = 'vet_pacientes"; DROP TABLE users; --'; return $ir; }],
    'entidad con código' => [function (array $ir) { $ir['entities'][0]['name'] = 'Paciente{}system("id");class X'; return $ir; }],
    'campo con comilla' => [function (array $ir) { $ir['entities'][0]['fields'][2]['name'] = "tutor_rut'); //"; return $ir; }],
    'campo con salto final' => [function (array $ir) { $ir['entities'][0]['fields'][2]['name'] = "tutor_rut\n"; return $ir; }],
    'slug con barra' => [function (array $ir) { $ir['module']['slug'] = 'vet\\x'; return $ir; }],
    'clave de tenant con cast' => [function (array $ir) { $ir['module']['multi_tenant_key'] = 'tenant_id::text'; return $ir; }],
    'valor enum con comilla' => [function (array $ir) { $ir['entities'][0]['fields'][4]['values'][0] = "canino'"; return $ir; }],
    'tipo desconocido' => [function (array $ir) { $ir['entities'][0]['fields'][1]['type'] = 'blob'; return $ir; }],
    'on_delete desconocido' => [function (array $ir) { $ir['entities'][1]['relations'][0]['on_delete'] = 'no action'; return $ir; }],
    'expresión con exec' => [function (array $ir) { $ir['business_rules'][0]['expression'] = 'exec(peso_kg)'; return $ir; }],
    'id de regla con código' => [function (array $ir) { $ir['business_rules'][0]['id'] = 'dosis(); system'; return $ir; }],
    'nullable que no es bool' => [function (array $ir) { $ir['entities'][0]['fields'][2]['nullable'] = 'no'; return $ir; }],
    'nombre derivado de más de 63' => [function (array $ir) { $ir['entities'][0]['fields'][2]['name'] = str_repeat('a', 60); return $ir; }],
]);

it('Esquema rechaza un IR válido que no se puede emitir de forma segura o portable', function (Closure $mutar) {
    expect(fn () => Esquema::desdeModulo(emisoresIrModificado('veterinaria', $mutar)))->toThrow(ErrorDeEmision::class);
})->with([
    'json cifrado' => [function (array $ir) { $ir['entities'][1]['fields'][5]['type'] = 'json'; return $ir; }],
    'boolean cifrado' => [function (array $ir) { $ir['entities'][1]['fields'][5]['type'] = 'boolean'; return $ir; }],
    'default en campo cifrado' => [function (array $ir) { $ir['entities'][1]['fields'][5]['default'] = 'sano'; return $ir; }],
    'default enum fuera de valores' => [function (array $ir) { $ir['entities'][0]['fields'][4]['default'] = 'dragon'; return $ir; }],
    'default de tipo incompatible' => [function (array $ir) { $ir['entities'][1]['fields'][3]['default'] = 'pesado'; return $ir; }],
    'default en fecha' => [function (array $ir) {
        $ir['entities'][1]['fields'][3]['type'] = 'date';
        unset($ir['entities'][1]['fields'][3]['precision'], $ir['entities'][1]['fields'][3]['scale']);
        $ir['entities'][1]['fields'][3]['default'] = '2026-01-01';

        return $ir;
    }],
    'unique en text' => [function (array $ir) {
        $ir['entities'][1]['fields'][3]['type'] = 'text';
        unset($ir['entities'][1]['fields'][3]['precision'], $ir['entities'][1]['fields'][3]['scale']);
        $ir['entities'][1]['fields'][3]['unique'] = true;

        return $ir;
    }],
    'primaria date' => [function (array $ir) { $ir['entities'][0]['fields'][0]['type'] = 'date'; return $ir; }],
]);
```

(Índices de `veterinaria.json`: `Paciente.fields` = id, tenant_id, tutor_rut, tutor_telefono, especie, estado;
`AtencionClinica.fields` = id, paciente_id, tenant_id, peso_kg, dosis_mg_por_kg, diagnostico.)

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/NombresYEsquemaTest.php` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.

Criterios: todo el texto que más adelante se interpola en código pasa por `Esquema` (ningún emisor lee
`$ir->aArray()` directamente; regla para las tareas siguientes).

## Tarea 2: `MigracionPortableEmitter` (+ orden topológico)

Archivos:
- `generador/Importador/Emisor/Datos/OrdenTopologico.php` — `final class OrdenTopologico`;
  `/** @return list<Entidad> */ public static function ordenar(Esquema $e): array`. Nodos: entidades. Arista
  E → T por cada restricción FK de E hacia T con E ≠ T (las autorreferencias no son arista). Kahn con desempate por
  el orden del IR (de los listos, primero el que aparece antes). Ciclo ⇒
  `ErrorDeEmision("Ciclo de claves foráneas entre: A, B")` (nombres en orden del IR).
- `generador/Importador/Emisor/MigracionPortableEmitter.php` — `final class MigracionPortableEmitter implements Emisor`.

Restricciones FK (se calculan una vez, las usan orden y columnas):
- `belongsTo` de E: columna `foreign_key` en E → primaria de `target`, `on_delete` de la relación.
- `hasMany` de S hacia T: columna `foreign_key` en T → primaria de S (mismo `on_delete`), **solo si** T no declara ya
  esa columna con `belongsTo` (gana el `belongsTo`). Dos destinos distintos para la misma columna ⇒ `ErrorDeEmision`.
- La columna FK debe ser `uuid` (⇒ `foreignUuid`) o `int|bigint` (⇒ `foreignId`), y compatible con la primaria del
  destino (uuid↔uuid, int/bigint↔int/bigint); si no ⇒ `ErrorDeEmision`. `set_null` exige columna `nullable` ⇒ si
  no, `ErrorDeEmision`.

Salida: una migración por entidad en orden topológico, `database/migrations/<NNNN>_create_<tabla>_table.php`
(`NNNN` = `sprintf('%04d', n)` desde 1), y luego una por tabla pivote (ordenadas por nombre de pivote, numeración
continua). Plantilla exacta (ver los dorados): cabecera `<?php`, línea en blanco, `declare(strict_types=1);`, línea
en blanco, `use` ordenados (`Migration`, `Blueprint`, `DB` **solo si hay bloque RLS**, `Schema`), docblock
`Tabla <tabla> del módulo <slug>.` + línea de «Generado por…», `return new class extends Migration` con `{` en la
línea siguiente, `up()` y `down()`. Indentación 4 espacios. Archivo termina en `};\n`.

Columnas, en el orden de los campos del IR; cada una una línea `$table->…;` con 12 espacios:
| Caso | Línea |
|---|---|
| primaria uuid | `$table->uuid('<n>')->primary();` |
| primaria int/bigint | `$table->id();` si `<n>`=`id`, si no `$table->id('<n>');` |
| primaria string | `$table->string('<n>', <length ?? 255>)->primary();` |
| columna FK | `$table->foreignUuid\|foreignId('<n>')` + `->nullable()` + `->unique()` (si aplican) + `->constrained('<tabla destino>')` (o `->constrained('<tabla>', '<pk>')` si la pk del destino no se llama `id`) + `->cascadeOnDelete()\|->restrictOnDelete()\|->nullOnDelete()` |
| cifrado (cualquier tipo) | `$table->text('<n>')` [+`->nullable()`]; si `searchable_hash`: otra línea `$table->char('<n>_hash', 64)` [+`->nullable()`] `->index();` |
| `lat_lng` en claro | dos líneas `$table->decimal('<n>_lat', 10, 7)` y `$table->decimal('<n>_lng', 10, 7)`, cada una con `->nullable()` si aplica |
| uuid | `uuid('<n>')` |
| string | `string('<n>', <length ?? 255>)` |
| text | `text('<n>')` |
| int / bigint | `integer('<n>')` / `bigInteger('<n>')` |
| decimal | `decimal('<n>', <precision>, <scale>)` |
| boolean / date / datetime / json | `boolean` / `date` / `dateTime` / `json` |
| enum | `string('<n>', <strlen máximo de values>)` |
| rut_cl / phone_cl / email | `string('<n>', 12)` / `string('<n>', 20)` / `string('<n>', 254)` |

Modificadores (columnas no FK, no primaria), en este orden: `->nullable()`, `->default(<literal>)`, `->unique()`.
Literal: string ⇒ `var_export($v, true)`; int ⇒ dígitos; float ⇒ `var_export($v, true)`; bool ⇒ `true|false`.
Tras los campos: `$table->timestamps();`, `$table->softDeletes();` si `soft_deletes`, `$table->index('<clave>');` si
`multi_tenant_key` no es null y es campo de la entidad (y no es primaria ni `unique`).

Bloque RLS (solo si la entidad es `rls_isolated` y hay `multi_tenant_key`), en `up()` tras `Schema::create` y en
`down()` antes de `dropIfExists`, siempre dentro de `if (DB::connection()->getDriverName() === 'pgsql') {`:
identificadores entre comillas dobles; política `"<tabla>_tenant"`; texto exacto en los dorados.

Pivotes (`belongsToMany`): una tabla por `pivot_table` distinto (las dos entidades pueden declararla). Columnas:
`foreign_key` de la relación (→ entidad declarante) y `snake(<target>)_id` (→ destino), en el orden de la primera
declaración del IR; cada una `foreignUuid|foreignId(...)->constrained('<tabla>')->cascadeOnDelete();` según la
primaria de su lado, y luego `$table->primary(['<a>', '<b>']);`. Sin timestamps. Una segunda declaración del mismo
pivote con otro par de columnas, un pivote con el mismo nombre que una tabla de entidad, o `<a>` = `<b>` ⇒
`ErrorDeEmision`.

Dorados (créalos EXACTAMENTE así; son el contrato):

`tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Tabla vet_pacientes del módulo veterinaria.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('vet_pacientes', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->uuid('tenant_id');
            $table->text('tutor_rut');
            $table->char('tutor_rut_hash', 64)->index();
            $table->text('tutor_telefono')->nullable();
            $table->char('tutor_telefono_hash', 64)->nullable()->index();
            $table->string('especie', 7)->default('canino');
            $table->string('estado', 13)->default('activo');
            $table->timestamps();
            $table->softDeletes();
            $table->index('tenant_id');
        });

        if (DB::connection()->getDriverName() === 'pgsql') {
            DB::statement('ALTER TABLE "vet_pacientes" ENABLE ROW LEVEL SECURITY');
            DB::statement('ALTER TABLE "vet_pacientes" FORCE ROW LEVEL SECURITY');
            DB::statement('CREATE POLICY "vet_pacientes_tenant" ON "vet_pacientes" USING ("tenant_id"::text = current_setting(\'app.tenant_id\', true))');
        }
    }

    public function down(): void
    {
        if (DB::connection()->getDriverName() === 'pgsql') {
            DB::statement('DROP POLICY IF EXISTS "vet_pacientes_tenant" ON "vet_pacientes"');
            DB::statement('ALTER TABLE "vet_pacientes" NO FORCE ROW LEVEL SECURITY');
            DB::statement('ALTER TABLE "vet_pacientes" DISABLE ROW LEVEL SECURITY');
        }

        Schema::dropIfExists('vet_pacientes');
    }
};
```

`tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Tabla vet_atenciones del módulo veterinaria.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('vet_atenciones', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->foreignUuid('paciente_id')->constrained('vet_pacientes')->restrictOnDelete();
            $table->uuid('tenant_id');
            $table->decimal('peso_kg', 6, 2);
            $table->decimal('dosis_mg_por_kg', 8, 3);
            $table->text('diagnostico')->nullable();
            $table->timestamps();
            $table->softDeletes();
            $table->index('tenant_id');
        });

        if (DB::connection()->getDriverName() === 'pgsql') {
            DB::statement('ALTER TABLE "vet_atenciones" ENABLE ROW LEVEL SECURITY');
            DB::statement('ALTER TABLE "vet_atenciones" FORCE ROW LEVEL SECURITY');
            DB::statement('CREATE POLICY "vet_atenciones_tenant" ON "vet_atenciones" USING ("tenant_id"::text = current_setting(\'app.tenant_id\', true))');
        }
    }

    public function down(): void
    {
        if (DB::connection()->getDriverName() === 'pgsql') {
            DB::statement('DROP POLICY IF EXISTS "vet_atenciones_tenant" ON "vet_atenciones"');
            DB::statement('ALTER TABLE "vet_atenciones" NO FORCE ROW LEVEL SECURITY');
            DB::statement('ALTER TABLE "vet_atenciones" DISABLE ROW LEVEL SECURITY');
        }

        Schema::dropIfExists('vet_atenciones');
    }
};
```

`tests/Generador/fixtures/emisores/academia/database/migrations/0001_create_cursos_table.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Tabla cursos del módulo academia.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('cursos', function (Blueprint $table) {
            $table->id();
            $table->string('nombre', 120)->unique();
            $table->integer('cupo')->nullable()->default(30);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('cursos');
    }
};
```

`tests/Generador/fixtures/emisores/academia/database/migrations/0002_create_alumnos_table.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Tabla alumnos del módulo academia.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('alumnos', function (Blueprint $table) {
            $table->id();
            $table->text('email');
            $table->char('email_hash', 64)->index();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('alumnos');
    }
};
```

`tests/Generador/fixtures/emisores/academia/database/migrations/0003_create_alumno_curso_table.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Tabla alumno_curso del módulo academia.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('alumno_curso', function (Blueprint $table) {
            $table->foreignId('curso_id')->constrained('cursos')->cascadeOnDelete();
            $table->foreignId('alumno_id')->constrained('alumnos')->cascadeOnDelete();
            $table->primary(['curso_id', 'alumno_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('alumno_curso');
    }
};
```

Test primero — `tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\MigracionPortableEmitter;

require_once __DIR__.'/ApoyoEmisores.php';

function emisoresMigraciones(array $ir): array
{
    return emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIrDe($ir)));
}

it('emite las migraciones doradas', function (string $modulo, string $ir) {
    expect(emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIr($ir))))->toBe(emisoresDorado($modulo, 'database/migrations/'));
})->with([['veterinaria', 'veterinaria'], ['academia', 'multitenant_sin_rls']]);

it('minimo emite una sola migración sin SQL crudo', function () {
    $mapa = emisoresMapa((new MigracionPortableEmitter)->emitir(emisoresIr('minimo')));
    $codigo = $mapa['database/migrations/0001_create_notas_table.php'] ?? '';

    expect(array_keys($mapa))->toBe(['database/migrations/0001_create_notas_table.php'])
        ->and($codigo)->toContain("\$table->uuid('id')->primary();")
        ->and($codigo)->toContain("\$table->text('texto');")
        ->and($codigo)->not->toContain('DB::');
});

it('mapea cada tipo del IR a una columna portable y escapa los defaults', function () {
    $mapa = emisoresMigraciones(emisoresIrBase([emisoresEntidad('Ficha', 'fichas', [
        emisoresCampo('id', 'uuid', ['primary' => true]),
        emisoresCampo('ubicacion', 'lat_lng', ['nullable' => true]),
        emisoresCampo('color', 'enum', ['values' => ['rojo', 'amarillo'], 'default' => 'rojo']),
        emisoresCampo('cantidad', 'int', ['default' => 3]),
        emisoresCampo('activo', 'boolean', ['default' => true]),
        emisoresCampo('monto', 'decimal', ['precision' => 12, 'scale' => 2, 'default' => 1.5]),
        emisoresCampo('codigo', 'string', ['length' => 20, 'unique' => true]),
        emisoresCampo('rut_interno', 'rut_cl', ['security' => ['classification' => 'internal', 'storage' => 'plain', 'searchable_hash' => false, 'arcop_exportable' => false, 'arcop_erasable' => 'not_applicable']]),
        emisoresCampo('correo', 'email'),
        emisoresCampo('fono', 'phone_cl'),
        emisoresCampo('nacimiento', 'date'),
        emisoresCampo('visto_en', 'datetime'),
        emisoresCampo('extra', 'json', ['nullable' => true]),
        emisoresCampo('contador', 'bigint'),
        emisoresCampo('apodo', 'string', ['nullable' => true, 'default' => "x'); system('id'); //"]),
    ])]));
    $codigo = $mapa['database/migrations/0001_create_fichas_table.php'];

    foreach ([
        "\$table->decimal('ubicacion_lat', 10, 7)->nullable();",
        "\$table->decimal('ubicacion_lng', 10, 7)->nullable();",
        "\$table->string('color', 8)->default('rojo');",
        "\$table->integer('cantidad')->default(3);",
        "\$table->boolean('activo')->default(true);",
        "\$table->decimal('monto', 12, 2)->default(1.5);",
        "\$table->string('codigo', 20)->unique();",
        "\$table->string('rut_interno', 12);",
        "\$table->string('correo', 254);",
        "\$table->string('fono', 20);",
        "\$table->date('nacimiento');",
        "\$table->dateTime('visto_en');",
        "\$table->json('extra')->nullable();",
        "\$table->bigInteger('contador');",
        "\$table->string('apodo', 255)->nullable()->default('x\\'); system(\\'id\\'); //');",
        "\$table->timestamps();",
    ] as $linea) {
        expect(str_contains($codigo, "            {$linea}\n"))->toBeTrue("Falta la línea: {$linea}");
    }
    expect($codigo)->not->toContain('softDeletes')
        ->and(emisoresSintaxisValida(new Generador\Importador\Emisor\ArchivoEmitido('x.php', $codigo)))->toBeTrue();
});

it('ordena por claves foráneas, respeta pk con otro nombre y set_null', function () {
    $mapa = emisoresMigraciones(emisoresIrBase([
        emisoresEntidad('Linea', 'lineas', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('pedido_id', 'uuid')],
            [['type' => 'belongsTo', 'target' => 'Pedido', 'foreign_key' => 'pedido_id', 'on_delete' => 'cascade']]),
        emisoresEntidad('Pedido', 'pedidos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('cliente_codigo', 'bigint', ['nullable' => true])],
            [['type' => 'belongsTo', 'target' => 'Cliente', 'foreign_key' => 'cliente_codigo', 'on_delete' => 'set_null']]),
        emisoresEntidad('Cliente', 'clientes', [emisoresCampo('codigo', 'bigint', ['primary' => true])]),
    ]));

    expect(array_keys($mapa))->toBe([
        'database/migrations/0001_create_clientes_table.php',
        'database/migrations/0002_create_pedidos_table.php',
        'database/migrations/0003_create_lineas_table.php',
    ])
        ->and($mapa['database/migrations/0001_create_clientes_table.php'])->toContain("\$table->id('codigo');")
        ->and($mapa['database/migrations/0002_create_pedidos_table.php'])->toContain("\$table->foreignId('cliente_codigo')->nullable()->constrained('clientes', 'codigo')->nullOnDelete();")
        ->and($mapa['database/migrations/0003_create_lineas_table.php'])->toContain("\$table->foreignUuid('pedido_id')->constrained('pedidos')->cascadeOnDelete();");
});

it('una autorreferencia no es ciclo', function () {
    $mapa = emisoresMigraciones(emisoresIrBase([emisoresEntidad('Categoria', 'categorias',
        [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('padre_id', 'uuid', ['nullable' => true])],
        [['type' => 'belongsTo', 'target' => 'Categoria', 'foreign_key' => 'padre_id', 'on_delete' => 'set_null']])]));

    expect($mapa['database/migrations/0001_create_categorias_table.php'])->toContain("\$table->foreignUuid('padre_id')->nullable()->constrained('categorias')->nullOnDelete();");
});

it('rechaza ciclos, set_null sin nullable y FK de tipo incompatible', function (array $ir, string $mensaje) {
    expect(fn () => emisoresMigraciones($ir))->toThrow(ErrorDeEmision::class, $mensaje);
})->with([
    'ciclo' => [emisoresIrBase([
        emisoresEntidad('Uno', 'unos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('dos_id', 'uuid', ['nullable' => true])], [['type' => 'belongsTo', 'target' => 'Dos', 'foreign_key' => 'dos_id']]),
        emisoresEntidad('Dos', 'dos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('uno_id', 'uuid', ['nullable' => true])], [['type' => 'belongsTo', 'target' => 'Uno', 'foreign_key' => 'uno_id']]),
    ]), 'Ciclo de claves foráneas entre: Uno, Dos'],
    'set_null sin nullable' => [emisoresIrBase([
        emisoresEntidad('Hijo', 'hijos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('padre_id', 'uuid')], [['type' => 'belongsTo', 'target' => 'Padre', 'foreign_key' => 'padre_id', 'on_delete' => 'set_null']]),
        emisoresEntidad('Padre', 'padres', [emisoresCampo('id', 'uuid', ['primary' => true])]),
    ]), 'set_null'],
    'fk incompatible' => [emisoresIrBase([
        emisoresEntidad('Hijo', 'hijos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('padre_id', 'uuid')], [['type' => 'belongsTo', 'target' => 'Padre', 'foreign_key' => 'padre_id']]),
        emisoresEntidad('Padre', 'padres', [emisoresCampo('id', 'bigint', ['primary' => true])]),
    ]), 'padre_id'],
]);

it('toda migración emitida con SQL crudo pregunta por el motor (regla de MigracionesPortablesTest)', function (string $ir) {
    foreach ((new MigracionPortableEmitter)->emitir(emisoresIr($ir)) as $archivo) {
        $crudo = preg_match('/DB::(statement|unprepared)\s*\(/', $archivo->contenido) === 1;
        $preguntaMotor = preg_match('/getDriverName\s*\(|driver\s*===|in_array\(\s*\$driver/', $archivo->contenido) === 1;

        expect(! $crudo || $preguntaMotor)->toBeTrue("{$archivo->ruta} usa SQL crudo sin preguntar por el motor");
    }
})->with(['minimo', 'veterinaria', 'multitenant_sin_rls']);
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.

Criterios: dorados idénticos byte a byte; el mensaje de ciclo nombra las entidades en orden del IR.

## Tarea 3: `HashDeBusquedaEmitter` y `AlcanceDeTenantEmitter` (scope + middleware de PostgreSQL)

Archivos:
- `generador/Importador/Emisor/HashDeBusquedaEmitter.php` — `final class … implements Emisor`. Si
  `Esquema::tieneHashDeBusqueda()`: un archivo `app/Modulos/<S>/Concerns/HashDeBusqueda.php` = el dorado con el
  namespace del módulo (la plantilla es idéntica salvo `Veterinaria`→`<S>`); si no, `[]`.
- `generador/Importador/Emisor/AlcanceDeTenantEmitter.php` — si `Esquema::tieneTenantAislado()`: un archivo
  `app/Modulos/<S>/Scopes/AlcanceDeTenant.php` = el dorado con namespace `<S>` y `CLAVE = '<multi_tenant_key>'`
  (y la clave en el docblock «Aísla las filas por <clave>…», «…un usuario sin <clave>…»); si no, `[]`. Con
  `multi_tenant_key` pero sin ninguna entidad `rls_isolated` no se emite (sería código muerto).
  Con la misma condición emite también `app/Modulos/<S>/Http/Middleware/FijarTenantEnPostgres.php` = el dorado con
  namespace `<S>` (la SQL es constante; el valor va como binding, nada se interpola). Salida ordenada por ruta.
- La aplicación del scope y del trait en los modelos es de la Tarea 4.

Normalización del hash (decisión del diseño, tabla §2): `rut_cl` ⇒ `strtoupper` sin `.` ni `-` (tras `trim`);
`email` ⇒ `mb_strtolower(trim())`; `phone_cl` ⇒ solo dígitos; resto ⇒ `trim`. Clave =
`hash_hmac('sha256', 'hefesto-modulos-busqueda-v1', config('app.key'))` (hex), APP_KEY vacía ⇒ `RuntimeException`
(falla cerrada). `hashDeBusqueda()` de un campo no declarado lanza: por eso `scopeDondeHash` no puede interpolar una
columna arbitraria.

Dorados:

`tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Concerns/HashDeBusqueda.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Concerns;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use InvalidArgumentException;
use RuntimeException;

/**
 * Hash de búsqueda de los campos cifrados: buscar por igualdad sin descifrar la columna.
 *
 * <campo>_hash = HMAC-SHA256(valor normalizado, clave), clave = HMAC-SHA256('hefesto-modulos-busqueda-v1', APP_KEY):
 * APP_KEY nunca se usa directa. El modelo declara `public const HASH_DE_BUSQUEDA = ['<campo>' => '<tipo IR>']`.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
trait HashDeBusqueda
{
    public static function bootHashDeBusqueda(): void
    {
        static::saving(function (Model $modelo): void {
            foreach (static::HASH_DE_BUSQUEDA as $campo => $tipo) {
                $valor = $modelo->getAttribute($campo);
                $modelo->setAttribute($campo.'_hash', static::hashDeBusqueda($campo, is_scalar($valor) ? (string) $valor : null));
            }
        });
    }

    public static function hashDeBusqueda(string $campo, ?string $valor): ?string
    {
        $tipo = static::HASH_DE_BUSQUEDA[$campo] ?? throw new InvalidArgumentException("El campo {$campo} no tiene hash de búsqueda.");

        if ($valor === null) {
            return null;
        }

        $normalizado = match ($tipo) {
            'rut_cl' => strtoupper(str_replace(['.', '-'], '', trim($valor))),
            'email' => mb_strtolower(trim($valor)),
            'phone_cl' => (string) preg_replace('/\D+/', '', $valor),
            default => trim($valor),
        };

        $llave = config('app.key');
        if (! is_string($llave) || $llave === '') {
            throw new RuntimeException('APP_KEY vacía: no se calcula el hash de búsqueda.');
        }

        return hash_hmac('sha256', $normalizado, hash_hmac('sha256', 'hefesto-modulos-busqueda-v1', $llave));
    }

    /**
     * @param  Builder<static>  $consulta
     */
    public function scopeDondeHash(Builder $consulta, string $campo, string $valor): void
    {
        $consulta->where($campo.'_hash', static::hashDeBusqueda($campo, $valor));
    }
}
```

`tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Concerns/HashDeBusqueda.php`: idéntico al
anterior cambiando solo `namespace App\Modulos\Veterinaria\Concerns;` por `namespace App\Modulos\Academia\Concerns;`.

`tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Scopes;

use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;
use Illuminate\Support\Facades\Auth;

/**
 * Aísla las filas por tenant_id: cada consulta ve solo las del tenant del usuario autenticado.
 *
 * Sin usuario, o con un usuario sin tenant_id, no ve ninguna fila (falla cerrada). Al crear asigna el
 * tenant del usuario; nunca deja escribir en otro tenant ni mover una fila de tenant.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 *
 * @implements Scope<Model>
 */
final class AlcanceDeTenant implements Scope
{
    public const CLAVE = 'tenant_id';

    /**
     * @param  Builder<covariant Model>  $builder
     */
    public function apply(Builder $builder, Model $model): void
    {
        $tenant = self::tenantActual();

        if ($tenant === null) {
            $builder->whereRaw('1 = 0');

            return;
        }

        $builder->where($model->qualifyColumn(self::CLAVE), $tenant);
    }

    public static function alCrear(Model $modelo): void
    {
        $tenant = self::tenantActual();
        $valor = $modelo->getAttribute(self::CLAVE);
        $vacio = $valor === null || $valor === '';

        if ($tenant === null) {
            if ($vacio) {
                throw new AuthorizationException('No hay tenant para la fila nueva.');
            }

            return;
        }

        if ($vacio) {
            $modelo->setAttribute(self::CLAVE, $tenant);

            return;
        }

        if (! is_scalar($valor) || (string) $valor !== $tenant) {
            throw new AuthorizationException('No se puede crear una fila en otro tenant.');
        }
    }

    public static function alActualizar(Model $modelo): void
    {
        if ($modelo->isDirty(self::CLAVE)) {
            throw new AuthorizationException('No se puede mover una fila a otro tenant.');
        }
    }

    public static function tenantActual(): ?string
    {
        $usuario = Auth::user();
        if (! $usuario instanceof Model) {
            return null;
        }

        $valor = $usuario->getAttribute(self::CLAVE);

        return is_scalar($valor) && (string) $valor !== '' ? (string) $valor : null;
    }
}
```

`tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Http\Middleware;

use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Symfony\Component\HttpFoundation\Response;

/**
 * Fija app.tenant_id en la sesión de PostgreSQL para que las políticas RLS del módulo filtren por tenant.
 *
 * Sin usuario o sin tenant fija '' (cero filas: falla cerrada) y al terminar la petición lo vuelve a '' para que
 * una conexión reutilizada (Octane, pool) no arrastre el tenant anterior. En otros motores no hace nada.
 * Va después del middleware de autenticación.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
final class FijarTenantEnPostgres
{
    /**
     * @param  Closure(Request): Response  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        self::fijar(AlcanceDeTenant::tenantActual() ?? '');

        return $next($request);
    }

    public function terminate(Request $request, Response $response): void
    {
        self::fijar('');
    }

    private static function fijar(string $tenant): void
    {
        $conexion = DB::connection();

        if ($conexion->getDriverName() === 'pgsql') {
            $conexion->select("select set_config('app.tenant_id', ?, false)", [$tenant]);
        }
    }
}
```

Test primero — `tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\AlcanceDeTenantEmitter;
use Generador\Importador\Emisor\HashDeBusquedaEmitter;

require_once __DIR__.'/ApoyoEmisores.php';

it('emite el trait de hash dorado', function (string $modulo, string $ir) {
    expect(emisoresMapa((new HashDeBusquedaEmitter)->emitir(emisoresIr($ir))))->toBe(emisoresDorado($modulo, 'app/Modulos/'.ucfirst($modulo).'/Concerns/'));
})->with([['veterinaria', 'veterinaria'], ['academia', 'multitenant_sin_rls']]);

it('emite el scope y el middleware de tenant dorados solo cuando hay entidades aisladas', function () {
    expect(emisoresMapa((new AlcanceDeTenantEmitter)->emitir(emisoresIr('veterinaria'))))->toBe(emisoresDorado('veterinaria', 'app/Modulos/Veterinaria/Http/') + emisoresDorado('veterinaria', 'app/Modulos/Veterinaria/Scopes/'))
        ->and((new AlcanceDeTenantEmitter)->emitir(emisoresIr('multitenant_sin_rls')))->toBe([])
        ->and((new AlcanceDeTenantEmitter)->emitir(emisoresIrModificado('veterinaria', function (array $ir) {
            $ir['entities'][0]['rls_isolated'] = false;
            $ir['entities'][1]['rls_isolated'] = false;

            return $ir;
        })))->toBe([]);
});

it('minimo no emite trait, scope ni middleware', function () {
    expect((new HashDeBusquedaEmitter)->emitir(emisoresIr('minimo')))->toBe([])
        ->and((new AlcanceDeTenantEmitter)->emitir(emisoresIr('minimo')))->toBe([]);
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.

## Tarea 4: `ModeloEloquentEmitter` (+ `CompiladorDeRegla`)

Archivos:
- `generador/Importador/Emisor/Datos/CompiladorDeRegla.php` — `final class CompiladorDeRegla`;
  `/** @param list<string> $entradas */ public function compilar(string $expresion, array $entradas): string`.
  Tokeniza con la regex de la Tarea 1 y parsea por descenso recursivo:
  `expr := term (('+'|'-') term)*`, `term := factor (('*'|'/') factor)*`,
  `factor := '-' factor | num | id | func '(' expr (',' expr)* ')' | '(' expr ')'`. Salida canónica: binario
  `" <op> "`, coma `", "`, menos unario `-` pegado, paréntesis como en el origen, número tal cual, identificador ⇒
  `(float) $this->getAttribute('<id>')`, función con su nombre. Aridad: `round` 1-2, `abs` 1, `min|max` ≥ 2. Token
  sobrante, identificador fuera de `$entradas`, función sin `(`, paréntesis desbalanceados, cadena vacía ⇒
  `ErrorDeEmision`. (El texto original de la expresión nunca se copia al archivo emitido.)
- `generador/Importador/Emisor/ModeloEloquentEmitter.php` — `final class … implements Emisor`, un archivo
  `app/Modulos/<S>/Models/<Entidad>.php` por entidad (orden del IR).

Plantilla del modelo (los dorados son la referencia exacta; reglas para casos que los dorados no cubren):
- `use` ordenados con `strcasecmp`; solo los que se usan (`HashDeBusqueda`, `AlcanceDeTenant`, `EncryptedSeguro`,
  `HasUuids`, `Model`, `BelongsTo|HasMany|BelongsToMany`, `SoftDeletes`, `InvalidArgumentException`).
- Docblock de clase fijo; `class <Entidad> extends Model` (no `final`).
- Traits, uno por línea, ordenados con `strcasecmp`: `HashDeBusqueda` (si algún campo con hash), `HasUuids` (si la
  primaria es uuid), `SoftDeletes` (si `soft_deletes`).
- Constantes en este orden: `ARCOP` (siempre; campos con `arcop_exportable` o `arcop_erasable ≠ not_applicable`;
  vacía ⇒ `public const ARCOP = [];`), `HASH_DE_BUSQUEDA` (`campo => tipo IR`), `VALORES` (campos `enum`), y si hay
  máquina: `CAMPO_DE_ESTADO`, `ESTADO_INICIAL`, `ESTADOS` (= `values` del campo), `TRANSICIONES` (agrupadas por
  origen en orden de primera aparición; `destino => bool mfa`).
- `protected $table`; `protected $primaryKey = '<pk>';` si la pk no se llama `id`; `$fillable` (todos los campos en
  orden del IR excepto la primaria, la clave de tenant en entidades aisladas, y `lat_lng` en claro como
  `<n>_lat`, `<n>_lng`); `$hidden` con las columnas `<n>_hash` (si hay).
- `casts()` si hay alguno, en orden del IR: cifrado ⇒ `EncryptedSeguro::class`; `decimal` ⇒ `'decimal:<scale>'`;
  `boolean`, `date`, `datetime`; `json` ⇒ `'array'`; `int|bigint` no primaria ⇒ `'integer'`; `lat_lng` en claro ⇒
  `<n>_lat`/`<n>_lng` ⇒ `'decimal:7'`.
- `booted()` si hay tenant aislado, enums o máquina: `addGlobalScope` + `creating` + `updating` (tenant), y un
  `saving` con `$modelo->validarValores();` (si `VALORES`) y `$modelo->validarEstado();` (si máquina).
- Relaciones en orden del IR, con docblock genérico `@return BelongsTo<T, $this>` / `HasMany<T, $this>` /
  `BelongsToMany<T, $this>`. Nombre del método: `belongsTo` ⇒ camel de la FK sin `_id` (sin sufijo `_id` ⇒
  `lcfirst(<target>)`); `hasMany` y `belongsToMany` ⇒ camel de la tabla destino. camel = `lcfirst(Nombres::studly())`.
  Cuerpo: `belongsTo(T::class, '<fk>')`, `hasMany(T::class, '<fk>')`,
  `belongsToMany(T::class, '<pivote>', '<fk>', '<snake(target)>_id')`. Nombre repetido, que exista en
  `Illuminate\Database\Eloquent\Model` (`method_exists`) o que choque con un método emitido (`validarValores`,
  `puedeTransicionar`, `transicionExigeMfa`, `validarEstado`, `calcular*`, `casts`, `booted`) ⇒ `ErrorDeEmision`.
- `validarValores()` si hay `VALORES`; `puedeTransicionar()`, `transicionExigeMfa()`, `validarEstado()` si hay
  máquina (cuerpos exactos como en el dorado de `Paciente`; solo usan las constantes, no cambian entre entidades).
- Por cada regla de la entidad (orden del IR): docblock `/** Regla de negocio <id> (fórmula determinista del IR). */`
  y `public function calcular<Studly(id)>(): float { return <CompiladorDeRegla>; }`.

Dorados:

`tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/Paciente.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Models;

use App\Modulos\Veterinaria\Concerns\HashDeBusqueda;
use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;
use InvalidArgumentException;

/**
 * Entidad Paciente (tabla vet_pacientes) del módulo veterinaria.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
class Paciente extends Model
{
    use HashDeBusqueda;
    use HasUuids;
    use SoftDeletes;

    /** Mapa ARCOP (Ley 21.719): si el campo se exporta y qué se hace con él ante una supresión. */
    public const ARCOP = [
        'tutor_rut' => ['exportable' => true, 'erasable' => 'anonymize'],
        'tutor_telefono' => ['exportable' => true, 'erasable' => 'purge'],
    ];

    /** Campos cifrados con hash de búsqueda y el tipo IR que fija su normalización. */
    public const HASH_DE_BUSQUEDA = [
        'tutor_rut' => 'rut_cl',
        'tutor_telefono' => 'phone_cl',
    ];

    /** Valores admitidos por cada campo enum (la columna es un string portable). */
    public const VALORES = [
        'especie' => ['canino', 'felino', 'exotico'],
        'estado' => ['activo', 'hospitalizado', 'alta'],
    ];

    public const CAMPO_DE_ESTADO = 'estado';

    public const ESTADO_INICIAL = 'activo';

    public const ESTADOS = ['activo', 'hospitalizado', 'alta'];

    /** Transiciones permitidas: origen => [destino => exige step-up MFA]. */
    public const TRANSICIONES = [
        'activo' => ['hospitalizado' => false],
        'hospitalizado' => ['alta' => true],
    ];

    protected $table = 'vet_pacientes';

    protected $fillable = [
        'tutor_rut',
        'tutor_telefono',
        'especie',
        'estado',
    ];

    protected $hidden = [
        'tutor_rut_hash',
        'tutor_telefono_hash',
    ];

    protected function casts(): array
    {
        return [
            'tutor_rut' => EncryptedSeguro::class,
            'tutor_telefono' => EncryptedSeguro::class,
        ];
    }

    protected static function booted(): void
    {
        static::addGlobalScope(new AlcanceDeTenant);
        static::creating(function (self $modelo): void {
            AlcanceDeTenant::alCrear($modelo);
        });
        static::updating(function (self $modelo): void {
            AlcanceDeTenant::alActualizar($modelo);
        });
        static::saving(function (self $modelo): void {
            $modelo->validarValores();
            $modelo->validarEstado();
        });
    }

    /** @return HasMany<AtencionClinica, $this> */
    public function vetAtenciones(): HasMany
    {
        return $this->hasMany(AtencionClinica::class, 'paciente_id');
    }

    public function validarValores(): void
    {
        foreach (self::VALORES as $campo => $admitidos) {
            $valor = $this->getAttribute($campo);
            if ($valor !== null && ! in_array($valor, $admitidos, true)) {
                throw new InvalidArgumentException("Valor no admitido en {$campo}.");
            }
        }
    }

    /** ¿Se puede pasar del estado guardado a $a? */
    public function puedeTransicionar(string $a): bool
    {
        $desde = $this->getRawOriginal(self::CAMPO_DE_ESTADO);

        return is_string($desde) && isset(self::TRANSICIONES[$desde][$a]);
    }

    /** ¿Pasar del estado guardado a $a exige step-up MFA? */
    public function transicionExigeMfa(string $a): bool
    {
        $desde = $this->getRawOriginal(self::CAMPO_DE_ESTADO);

        return is_string($desde) && (self::TRANSICIONES[$desde][$a] ?? false);
    }

    public function validarEstado(): void
    {
        $nuevo = $this->getAttribute(self::CAMPO_DE_ESTADO);

        if (! $this->exists) {
            if ($nuevo === null) {
                $this->setAttribute(self::CAMPO_DE_ESTADO, self::ESTADO_INICIAL);
            } elseif ($nuevo !== self::ESTADO_INICIAL) {
                throw new InvalidArgumentException('Una fila nueva nace en el estado inicial.');
            }

            return;
        }

        if ($this->isDirty(self::CAMPO_DE_ESTADO) && (! is_string($nuevo) || ! $this->puedeTransicionar($nuevo))) {
            throw new InvalidArgumentException('Transición de estado no permitida.');
        }
    }
}
```

`tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Models;

use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\SoftDeletes;

/**
 * Entidad AtencionClinica (tabla vet_atenciones) del módulo veterinaria.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
class AtencionClinica extends Model
{
    use HasUuids;
    use SoftDeletes;

    /** Mapa ARCOP (Ley 21.719): si el campo se exporta y qué se hace con él ante una supresión. */
    public const ARCOP = [
        'diagnostico' => ['exportable' => true, 'erasable' => 'retain_legal'],
    ];

    protected $table = 'vet_atenciones';

    protected $fillable = [
        'paciente_id',
        'peso_kg',
        'dosis_mg_por_kg',
        'diagnostico',
    ];

    protected function casts(): array
    {
        return [
            'peso_kg' => 'decimal:2',
            'dosis_mg_por_kg' => 'decimal:3',
            'diagnostico' => EncryptedSeguro::class,
        ];
    }

    protected static function booted(): void
    {
        static::addGlobalScope(new AlcanceDeTenant);
        static::creating(function (self $modelo): void {
            AlcanceDeTenant::alCrear($modelo);
        });
        static::updating(function (self $modelo): void {
            AlcanceDeTenant::alActualizar($modelo);
        });
    }

    /** @return BelongsTo<Paciente, $this> */
    public function paciente(): BelongsTo
    {
        return $this->belongsTo(Paciente::class, 'paciente_id');
    }

    /** Regla de negocio calculo_dosis_mg (fórmula determinista del IR). */
    public function calcularCalculoDosisMg(): float
    {
        return round((float) $this->getAttribute('peso_kg') * (float) $this->getAttribute('dosis_mg_por_kg'), 2);
    }
}
```

`tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Curso.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Academia\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

/**
 * Entidad Curso (tabla cursos) del módulo academia.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
class Curso extends Model
{
    /** Mapa ARCOP (Ley 21.719): si el campo se exporta y qué se hace con él ante una supresión. */
    public const ARCOP = [];

    protected $table = 'cursos';

    protected $fillable = [
        'nombre',
        'cupo',
    ];

    protected function casts(): array
    {
        return [
            'cupo' => 'integer',
        ];
    }

    /** @return BelongsToMany<Alumno, $this> */
    public function alumnos(): BelongsToMany
    {
        return $this->belongsToMany(Alumno::class, 'alumno_curso', 'curso_id', 'alumno_id');
    }
}
```

`tests/Generador/fixtures/emisores/academia/app/Modulos/Academia/Models/Alumno.php`:

```php
<?php

declare(strict_types=1);

namespace App\Modulos\Academia\Models;

use App\Modulos\Academia\Concerns\HashDeBusqueda;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

/**
 * Entidad Alumno (tabla alumnos) del módulo academia.
 *
 * Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
 */
class Alumno extends Model
{
    use HashDeBusqueda;

    /** Mapa ARCOP (Ley 21.719): si el campo se exporta y qué se hace con él ante una supresión. */
    public const ARCOP = [
        'email' => ['exportable' => true, 'erasable' => 'purge'],
    ];

    /** Campos cifrados con hash de búsqueda y el tipo IR que fija su normalización. */
    public const HASH_DE_BUSQUEDA = [
        'email' => 'email',
    ];

    protected $table = 'alumnos';

    protected $fillable = [
        'email',
    ];

    protected $hidden = [
        'email_hash',
    ];

    protected function casts(): array
    {
        return [
            'email' => EncryptedSeguro::class,
        ];
    }

    /** @return BelongsToMany<Curso, $this> */
    public function cursos(): BelongsToMany
    {
        return $this->belongsToMany(Curso::class, 'alumno_curso', 'alumno_id', 'curso_id');
    }
}
```

Además: `tests/Generador/fixtures/emisores/phpstan.neon` (los dorados deben pasar el mismo nivel que `presets/`):

```neon
includes:
    - ../../../../vendor/larastan/larastan/extension.neon

parameters:
    level: 8
    paths:
        - veterinaria/app
        - academia/app
```

Test primero — `tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\Datos\CompiladorDeRegla;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\ModeloEloquentEmitter;

require_once __DIR__.'/ApoyoEmisores.php';

it('emite los modelos dorados', function (string $modulo, string $ir) {
    expect(emisoresMapa((new ModeloEloquentEmitter)->emitir(emisoresIr($ir))))->toBe(emisoresDorado($modulo, 'app/Modulos/'.ucfirst($modulo).'/Models/'));
})->with([['veterinaria', 'veterinaria'], ['academia', 'multitenant_sin_rls']]);

it('compila la fórmula a PHP canónico', function (string $expresion, string $php) {
    expect((new CompiladorDeRegla)->compilar($expresion, ['a', 'b']))->toBe($php);
})->with([
    ['round(a * b, 2)', "round((float) \$this->getAttribute('a') * (float) \$this->getAttribute('b'), 2)"],
    ['(a+b)/2', "((float) \$this->getAttribute('a') + (float) \$this->getAttribute('b')) / 2"],
    ['-a + abs(b)', "-(float) \$this->getAttribute('a') + abs((float) \$this->getAttribute('b'))"],
    ['max(a, b, 1.5)', "max((float) \$this->getAttribute('a'), (float) \$this->getAttribute('b'), 1.5)"],
    ['a - -b', "(float) \$this->getAttribute('a') - -(float) \$this->getAttribute('b')"],
]);

it('rechaza fórmulas mal formadas o con aridad incorrecta', function (string $expresion) {
    expect(fn () => (new CompiladorDeRegla)->compilar($expresion, ['a', 'b']))->toThrow(ErrorDeEmision::class);
})->with(['exec(a)', 'a */ b', 'round(a, 2, 3)', 'abs(a, b)', 'min(a)', 'a +', '(a', 'a)', 'c * 2', 'round', 'a b', '1..2', '']);

it('pk con otro nombre: $primaryKey, sin HasUuids y sin ARCOP', function () {
    $mapa = emisoresMapa((new ModeloEloquentEmitter)->emitir(emisoresIrDe(emisoresIrBase([emisoresEntidad('Cliente', 'clientes', [
        emisoresCampo('codigo', 'bigint', ['primary' => true]),
        emisoresCampo('ubicacion', 'lat_lng', ['nullable' => true]),
    ])]))));
    $codigo = $mapa['app/Modulos/Pruebas/Models/Cliente.php'];

    expect($codigo)->toContain("protected \$primaryKey = 'codigo';")
        ->and($codigo)->toContain('public const ARCOP = [];')
        ->and($codigo)->toContain("'ubicacion_lat' => 'decimal:7',")
        ->and($codigo)->toContain("        'ubicacion_lng',\n")
        ->and($codigo)->not->toContain('HasUuids')
        ->and(emisoresSintaxisValida(new Generador\Importador\Emisor\ArchivoEmitido('x.php', $codigo)))->toBeTrue();
});

it('un nombre de relación que pisa un método de Eloquent no se emite', function () {
    $ir = emisoresIrDe(emisoresIrBase([
        emisoresEntidad('Nota', 'notas', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('query_id', 'uuid')], [['type' => 'belongsTo', 'target' => 'Otra', 'foreign_key' => 'query_id']]),
        emisoresEntidad('Otra', 'otras', [emisoresCampo('id', 'uuid', ['primary' => true])]),
    ]));

    expect(fn () => (new ModeloEloquentEmitter)->emitir($ir))->toThrow(ErrorDeEmision::class, 'query');
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.
3. `./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon --memory-limit=2G` → `[OK] No errors`
   (el arquitecto lo corrió con un neon equivalente sobre estos mismos dorados: OK).

## Tarea 5: `EmisoresDeDatos` (Composite) y ejecución real en sqlite

Archivos:
- `generador/Importador/Emisor/EmisoresDeDatos.php` — `final class EmisoresDeDatos implements Emisor`;
  `public function __construct(Emisor ...$emisores)`; `public static function predeterminados(): self` =
  `new self(new MigracionPortableEmitter, new ModeloEloquentEmitter, new HashDeBusquedaEmitter, new AlcanceDeTenantEmitter)`;
  `emitir()`: concatena, ruta repetida ⇒ `ErrorDeEmision("Ruta emitida dos veces: <ruta>")`, ordena por ruta con
  `strcmp` y devuelve `list<ArchivoEmitido>`.

Test primero — `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Modulos\Veterinaria\Http\Middleware\FijarTenantEnPostgres;
use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\Emisor;
use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Ir\ErrorDeIr;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Connection;
use Illuminate\Foundation\Auth\User;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

require_once __DIR__.'/ApoyoEmisores.php';

/**
 * Emite el módulo a un directorio temporal (una vez por proceso: las clases no se pueden declarar dos veces),
 * carga trait, scope y modelos, y devuelve instancias frescas de sus migraciones en orden.
 *
 * @return list<object>
 */
function emisoresInstalar(string $nombre): array
{
    static $directorios = [];
    if (! isset($directorios[$nombre])) {
        $dir = sys_get_temp_dir().'/emisores-datos-'.bin2hex(random_bytes(6));
        foreach (EmisoresDeDatos::predeterminados()->emitir(emisoresIr($nombre)) as $archivo) {
            $destino = "{$dir}/{$archivo->ruta}";
            is_dir(dirname($destino)) || mkdir(dirname($destino), 0755, true);
            file_put_contents($destino, $archivo->contenido);
        }
        foreach (['Concerns', 'Scopes', 'Http/Middleware', 'Models'] as $carpeta) {
            foreach (glob("{$dir}/app/Modulos/*/{$carpeta}/*.php") ?: [] as $php) {
                require_once $php;
            }
        }
        $directorios[$nombre] = $dir;
    }
    $migraciones = glob("{$directorios[$nombre]}/database/migrations/*.php") ?: [];
    sort($migraciones);

    return array_map(fn (string $m) => require $m, $migraciones);
}

function emisoresUsuario(string $tenant): User
{
    return (new class extends User
    {
        protected $guarded = [];
    })->forceFill(['id' => crc32($tenant), 'tenant_id' => $tenant]);
}

beforeEach(function () {
    config(['app.key' => 'base64:'.base64_encode(str_repeat('k', 32))]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
});

afterEach(function () {
    Auth::forgetUser();
    DB::purge('emisores_sqlite');
});

it('emite el árbol dorado completo, ordenado y estable', function (string $modulo, string $ir) {
    $una = EmisoresDeDatos::predeterminados()->emitir(emisoresIr($ir));
    $otra = EmisoresDeDatos::predeterminados()->emitir(emisoresIr($ir));
    $pares = fn (array $archivos) => array_map(fn (ArchivoEmitido $a) => [$a->ruta, $a->contenido], $archivos);

    expect(emisoresMapa($una))->toBe(emisoresDorado($modulo))
        ->and(array_map(fn (ArchivoEmitido $a) => $a->ruta, $una))->toBe(array_keys(emisoresDorado($modulo)))
        ->and($pares($una))->toBe($pares($otra));
})->with([['veterinaria', 'veterinaria'], ['academia', 'multitenant_sin_rls']]);

it('todo archivo emitido es PHP válido', function (string $ir) {
    foreach (EmisoresDeDatos::predeterminados()->emitir(emisoresIr($ir)) as $archivo) {
        expect(emisoresSintaxisValida($archivo))->toBeTrue("php -l falla en {$archivo->ruta}");
    }
})->with(['minimo', 'veterinaria', 'multitenant_sin_rls']);

it('rechaza dos emisores que producen la misma ruta', function () {
    $repetido = new class implements Emisor
    {
        public function emitir(ModuloIr $ir): array
        {
            return [new ArchivoEmitido('a.php', '<?php')];
        }
    };

    expect(fn () => (new EmisoresDeDatos($repetido, $repetido))->emitir(emisoresIr('minimo')))->toThrow(ErrorDeEmision::class, 'a.php');
});

it('las migraciones emitidas corren y se revierten en sqlite', function (string $nombre, array $tablas) {
    $migraciones = emisoresInstalar($nombre);
    foreach ($migraciones as $migracion) {
        $migracion->up();
    }
    foreach ($tablas as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue("falta {$tabla}");
    }
    foreach (array_reverse($migraciones) as $migracion) {
        $migracion->down();
    }
    foreach ($tablas as $tabla) {
        expect(Schema::hasTable($tabla))->toBeFalse("quedó {$tabla}");
    }
})->with([
    ['veterinaria', ['vet_pacientes', 'vet_atenciones']],
    ['multitenant_sin_rls', ['cursos', 'alumnos', 'alumno_curso']],
    ['minimo', ['notas']],
]);

it('la PII queda cifrada en la columna y el hash es el HMAC con clave derivada', function () {
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
    $this->actingAs(emisoresUsuario('t-a'));
    $paciente = Paciente::create(['tutor_rut' => '12.345.678-5', 'tutor_telefono' => '+56 9 1234 5678', 'especie' => 'felino']);

    $crudo = (string) DB::table('vet_pacientes')->value('tutor_rut');
    $llave = hash_hmac('sha256', 'hefesto-modulos-busqueda-v1', (string) config('app.key'));

    expect($crudo)->not->toContain('12.345')
        ->and($crudo)->not->toContain('12345678')
        ->and(DB::table('vet_pacientes')->value('tutor_rut_hash'))->toBe(hash_hmac('sha256', '123456785', $llave))
        ->and(DB::table('vet_pacientes')->value('tutor_telefono_hash'))->toBe(hash_hmac('sha256', '56912345678', $llave))
        ->and(DB::table('vet_pacientes')->value('tenant_id'))->toBe('t-a')
        ->and($paciente->fresh()?->getAttribute('tutor_rut'))->toBe('12.345.678-5')
        ->and($paciente->fresh()?->getAttribute('estado'))->toBe('activo')
        ->and(Paciente::query()->dondeHash('tutor_rut', '12345678-5')->count())->toBe(1);
});

it('cada tenant ve solo sus filas, sin usuario no ve nada y no se escribe en otro tenant', function () {
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
    $this->actingAs(emisoresUsuario('t-a'));
    $deA = Paciente::create(['tutor_rut' => '11.111.111-1', 'especie' => 'canino']);
    $this->actingAs(emisoresUsuario('t-b'));
    $deB = Paciente::create(['tutor_rut' => '22.222.222-2', 'especie' => 'felino']);

    expect(Paciente::count())->toBe(1)
        ->and(Paciente::find($deA->getKey()))->toBeNull()
        ->and(fn () => (new Paciente)->forceFill(['tutor_rut' => '3', 'especie' => 'canino', 'tenant_id' => 't-a'])->save())->toThrow(AuthorizationException::class)
        ->and(fn () => $deB->forceFill(['tenant_id' => 't-a'])->save())->toThrow(AuthorizationException::class);

    Auth::forgetUser();
    expect(Paciente::count())->toBe(0)
        ->and(DB::table('vet_pacientes')->count())->toBe(2)
        ->and(fn () => Paciente::create(['tutor_rut' => '4', 'especie' => 'canino']))->toThrow(AuthorizationException::class);
});

it('la máquina de estados, los valores enum y la regla de negocio funcionan sobre filas reales', function () {
    foreach (emisoresInstalar('veterinaria') as $migracion) {
        $migracion->up();
    }
    $this->actingAs(emisoresUsuario('t-a'));
    $paciente = Paciente::create(['tutor_rut' => '12.345.678-5', 'especie' => 'canino']);

    expect(fn () => Paciente::create(['tutor_rut' => '5', 'especie' => 'dragon']))->toThrow(InvalidArgumentException::class)
        ->and(fn () => $paciente->forceFill(['estado' => 'alta'])->save())->toThrow(InvalidArgumentException::class);

    $paciente->refresh();
    $paciente->forceFill(['estado' => 'hospitalizado'])->save();

    expect($paciente->transicionExigeMfa('alta'))->toBeTrue()
        ->and($paciente->puedeTransicionar('activo'))->toBeFalse();

    $atencion = AtencionClinica::create(['paciente_id' => $paciente->getKey(), 'peso_kg' => 12.5, 'dosis_mg_por_kg' => 0.75, 'diagnostico' => 'otitis']);

    expect(AtencionClinica::query()->findOrFail($atencion->getKey())->calcularCalculoDosisMg())->toBe(9.38)
        ->and((string) DB::table('vet_atenciones')->value('diagnostico'))->not->toContain('otitis');
});

it('el middleware no toca la base fuera de PostgreSQL', function () {
    emisoresInstalar('veterinaria');
    $middleware = new FijarTenantEnPostgres;
    DB::enableQueryLog();

    $respuesta = $middleware->handle(Request::create('/'), fn () => new Response('ok'));
    $middleware->terminate(Request::create('/'), $respuesta);

    expect($respuesta->getContent())->toBe('ok')
        ->and(DB::getQueryLog())->toBe([]);
});

it('en PostgreSQL el middleware fija el tenant del usuario (o vacío) y lo limpia al terminar', function (?string $tenant, array $esperados) {
    emisoresInstalar('veterinaria');
    $conexion = Mockery::mock(Connection::class);
    $conexion->shouldReceive('getDriverName')->andReturn('pgsql');
    foreach ($esperados as $valor) {
        $conexion->shouldReceive('select')->once()->with("select set_config('app.tenant_id', ?, false)", [$valor])->andReturn([]);
    }
    DB::shouldReceive('connection')->andReturn($conexion);
    DB::shouldReceive('purge')->zeroOrMoreTimes();
    if ($tenant !== null) {
        $this->actingAs(emisoresUsuario($tenant));
    }
    $middleware = new FijarTenantEnPostgres;

    $respuesta = $middleware->handle(Request::create('/'), fn () => new Response('ok'));
    $middleware->terminate(Request::create('/'), $respuesta);

    expect($respuesta->getContent())->toBe('ok');
})->with([
    'con usuario' => ['t-a', ['t-a', '']],
    'sin usuario' => [null, ['', '']],
]);

it('un IR con inyección no pasa el validador', function () {
    $ir = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json')), true, flags: JSON_THROW_ON_ERROR);
    $ir['entities'][0]['table'] = 'vet"; DROP TABLE users; --';

    expect(fn () => ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path())))->toThrow(ErrorDeIr::class);
});

it('forzado por Reflection, ningún emisor llega a emitir', function (Closure $mutar) {
    expect(fn () => EmisoresDeDatos::predeterminados()->emitir(emisoresIrManipulado('veterinaria', $mutar)))->toThrow(ErrorDeEmision::class);
})->with([
    'tabla' => [function (array $ir) { $ir['entities'][0]['table'] = 'vet"; DROP TABLE users; --'; return $ir; }],
    'entidad' => [function (array $ir) { $ir['entities'][1]['name'] = 'X{}eval($_GET[0]);class Y'; return $ir; }],
    'regla' => [function (array $ir) { $ir['business_rules'][0]['expression'] = 'peso_kg) . system(\'id\') . (1'; return $ir; }],
    'clave de tenant' => [function (array $ir) { $ir['module']['multi_tenant_key'] = "tenant_id = tenant_id OR 1=1 --"; return $ir; }],
]);

it('el texto libre del IR nunca llega al código y los defaults se escapan', function () {
    $ir = emisoresIrModificado('veterinaria', function (array $ir) {
        $ir['module']['name'] = "*/ system('id'); /*";
        $ir['entities'][0]['source']['file'] = "*/ system('id'); /*";
        $ir['entities'][0]['fields'][] = emisoresCampo('apodo', 'string', ['nullable' => true, 'default' => "x'); system('id'); //"]);

        return $ir;
    });
    $archivos = EmisoresDeDatos::predeterminados()->emitir($ir);
    $todo = implode("\n", array_map(fn (ArchivoEmitido $a) => $a->contenido, $archivos));

    expect($todo)->not->toContain("system('id')")
        ->and($todo)->toContain("->default('x\\'); system(\\'id\\'); //')");
    foreach ($archivos as $archivo) {
        expect(emisoresSintaxisValida($archivo))->toBeTrue("php -l falla en {$archivo->ruta}");
    }
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde (incluye los tests del carril 1).
2. `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → verde (nada existente se rompe).
3. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
4. `./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon --memory-limit=2G` → `[OK] No errors`.
5. `./vendor/bin/pint --test generador/Importador tests/Generador/Importador` → sin cambios pendientes
   (los dorados de `tests/Generador/fixtures/emisores` ya están en estilo Pint; el arquitecto lo comprobó).

Criterios: (a) dorado + determinismo, (b) `php -l`, (c) sqlite real con PII cifrada, HMAC y `down()`, (d) aislamiento
con dos usuarios y middleware de PostgreSQL, (e) regla calculada, (f) entrada hostil — todos en verde.

## Tarea 6: escáneres y cierre

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-datos final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-datos final 'universal-pattern-detector --with-semgrep .'`
- Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril. Los dorados contienen
  `DB::statement` y `whereRaw('1 = 0')` a propósito (constantes, sin interpolación de entrada): si un escáner los
  marca, documentar el falso positivo en el informe, no cambiar el contrato.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-datos <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Antes de la verificación con `pint --test`, formatear los tests nuevos con `./vendor/bin/pint tests/Generador/Importador/Emisores generador/Importador` (los datasets del plan van compactos; Pint solo cambia el formato). **Nunca** pasar Pint por `tests/Generador/fixtures/emisores`.
- No agregar dependencias composer. No tocar `presets/esquema.json` ni nada fuera de los archivos listados.
- Los dorados de `tests/Generador/fixtures/emisores/**` se copian **tal cual** del plan; si el emisor no los
  reproduce, se corrige el emisor, no el dorado. Ningún emisor escribe a disco ni lee `$ir->aArray()` fuera de
  `Datos\Esquema`.

## Fuera de alcance

- Filament, policies, tests emitidos, FastAPI, `manifest.json` (carril 5 / carril 6).
- Escribir a disco, `module add`, `scaffold import`, comandos de consola (carril 6).
- Registrar `FijarTenantEnPostgres` en el pipeline HTTP (después de `auth`) al instalar el módulo (carril 6).
- Emisión Rust de `business_rules` (`php_and_rust` se emite solo en PHP).

PLAN_LISTO
