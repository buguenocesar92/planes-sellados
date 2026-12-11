# Plan `rl-l0-1`: base limpia de `hefesto/laravel-shared` 1.0.0 (esqueleto, contratos de privacidad y bitácora)

Repositorio: este directorio, un repo Git **nuevo y sin historia** (un único commit vacío). Aquí se escribe desde cero
la versión 1.0.0 del paquete Composer `hefesto/laravel-shared` (namespace `Hefesto\Shared\`). Este plan es la base
sobre la que otros cuatro carriles (núcleo, auditoría/onboarding, consentimiento, derechos del titular) agregan sus
piezas en paralelo. Todo lo que necesitas está en este archivo: no busques otros repos ni otras copias del paquete,
no las hay a tu alcance y no debes usarlas.

Reglas para todo el plan:
- PHP 8.4 y Composer del host (no docker). Comando base de calidad, llamado **B** en adelante:
  `COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress --no-interaction && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest`
- En `src/`, `config/` y `database/` **no uses los helpers globales de la aplicación** (`config()`, `app()`, `auth()`,
  `now()`, `request()`): usa facades (`Illuminate\Support\Facades\Config`, `DB`, `Schema`), `Illuminate\Support\Carbon`
  o contratos inyectados (`Illuminate\Contracts\Auth\Factory`). `env()` solo en `config/`. En `tests/` sí puedes usarlos.
- Código, nombres y comentarios en inglés o español técnico, **sin** las palabras «muni», «municipal», «municipalidad»
  ni nombres de ciudades. Textos visibles en español.
- `declare(strict_types=1);` en todo archivo PHP de `src/`.
- Un commit por tarea con `git commit --only -- <rutas>`, mensaje en español que diga el porqué, sin atribución a IA.
- No crees archivos que el plan no nombra, salvo `composer.lock` y `vendor/` (ignorados).

## Diagnóstico

El repo está vacío. El contrato que debe cumplir sale de cómo lo usan hoy los sistemas que lo consumen (rutas de
esos repos, solo como evidencia; no están a tu alcance):

- Nombre Composer y proveedor auto-descubierto: todos los `composer.json` consumidores piden `hefesto/laravel-shared`;
  `hefesto-laravel-candados:src/Candados/GuardaDeCredencialesDePlantilla.php` falla si el sistema excluye
  `Hefesto\Shared\HefestoSharedServiceProvider` con `dont-discover`. Los Testbench de `hefesto-laravel-mfa:tests/TestCase.php:22`,
  `hefesto-laravel-ui:tests/TestCase.php:16` y `hefesto-laravel-arcop-panel:tests/TestCase.php:25` registran el proveedor
  explícitamente y arrancan **sin Filament ni Livewire**, con SQLite en memoria.
- Config `privacidad.*`: `calify-fit-api:config/privacidad.php:12-14` solo declara `sistema` y su docblock (`:5-11`) dice
  que el resto lo fusiona el paquete. `hefesto-laravel-ui:tests/PanelArcopTest.php:355-358` asume que
  `privacidad.disco_evidencia` existe y vale `null` sin variable de entorno. `hefesto-laravel-arcop-panel:tests/TestCase.php:39`
  usa `privacidad.plazo_respuesta_dias = 30`.
- Tabla `privacidad_bitacora`: los sistemas la leen con el query builder (`calify-fit-api:app/Http/Controllers/Api/V1/AccountController.php:136`,
  `hefesto-laravel-arcop-panel:src/Bitacora/LineaDeTiempo.php:42-57`), consultan `datos->solicitud_id` y le agregan
  después una columna generada `solicitud_ref` desde `$.solicitud_id` (`hefesto-laravel-arcop-panel:database/migrations/2026_09_03_000000_add_solicitud_ref_a_privacidad_bitacora.php`):
  por eso `datos` es JSON **sin cifrar** y las migraciones del paquete deben ir **antes de `2026_09_03`**.
  `hefesto-laravel-arcop-panel:tests/RecepcionSinEnumeracionTest.php:91` exige que `titular_id` sea texto (guarda un RUT).
  `hefesto-laravel-arcop-panel:tests/IndiceLineaDeTiempoTest.php:76-98` (SQLite) agrega una columna, la actualiza y la borra:
  la protección de la evidencia no puede impedir eso.
- `RegistroDeEvidencia`: `calify-fit-api:app/Support/Calify/HealthConsent.php:110-116`, `hefesto-laravel-arcop-panel:src/Http/Controllers/RecepcionController.php:86-111`
  la inyectan sin enlazarla; `calify-fit-api:tests/Feature/Calify/HealthConsentServiceTest.php:96-106` compara los `datos`
  leídos con `toBe([...])` (mismo orden de claves, int sigue int).
- `Bitacora::desvincular()`: `calify-fit-api:app/Http/Controllers/Api/V1/AccountController.php:35,171` y su test
  `ConsentAccountRightsTest.php:64-110`. `Bitacora::resolverDisco()`: `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:249-251`;
  `DiscoEvidenciaNoConfigurado` la instancia `SolicitudResource.php:254-267` con un mensaje y la espera
  `PanelArcopTest.php:353-366` con el texto `PRIVACIDAD_DISCO_EVIDENCIA`.
- `TitularDeDatos` la implementan `calify-fit-api:app/Models/Persona.php:35` (y sus copias en otros tres sistemas):
  **siete métodos exactos**, ni uno más. `BuscaTitulares` la implementan `app/Privacidad/BuscadorDePersonas.php:25`;
  `hefesto-laravel-ui:tests/SolicitudResourceTest.php:16-18` exige `comoSeBusca()`; `hefesto-laravel-arcop-panel:src/ArcopPanelServiceProvider.php:29-30`
  usa `bound(BuscaTitulares::class)` para avisar al adoptante, así que el paquete **no** la enlaza.
- Producción de los sistemas: PostgreSQL (calify) y MariaDB 11; los tests de los paquetes, SQLite. Las tres deben andar.

## Patrones de diseño (Refactoring Guru)

**No.** Son interfaces, un modelo, una implementación por defecto enlazada en el contenedor y una migración; el
contenedor de Laravel ya resuelve la inyección y no hay variación de comportamiento que amerite un patrón.

## Tarea 1: Esqueleto del paquete, calidad y CI en el Xeon

Archivos a crear: `.gitignore`, `composer.json`, `phpunit.xml`, `phpstan.neon`, `pint.json`, `LICENSE`, `README.md`,
`CHANGELOG.md`, `.github/workflows/ci.yml`, `config/privacidad.php`, `src/HefestoSharedServiceProvider.php`,
`tests/TestCase.php`, `tests/Pest.php`, `tests/Feature/PaqueteTest.php`.

`.gitignore`:
```
/vendor/
/.composer-home/
/composer.lock
/.phpunit.cache/
/.phpunit.result.cache
```

`composer.json` (exacto en estas claves; puedes agregar `description`/`keywords` en español):
```json
{
    "name": "hefesto/laravel-shared",
    "description": "Base compartida de los sistemas Laravel de Hefesto: privacidad (Ley 21.719), correo, cifrado, auditoría y candados de seguridad.",
    "type": "library",
    "license": "proprietary",
    "require": {
        "php": "^8.4",
        "illuminate/auth": "^12.0|^13.0",
        "illuminate/console": "^12.0|^13.0",
        "illuminate/contracts": "^12.0|^13.0",
        "illuminate/database": "^12.0|^13.0",
        "illuminate/filesystem": "^12.0|^13.0",
        "illuminate/http": "^12.0|^13.0",
        "illuminate/mail": "^12.0|^13.0",
        "illuminate/support": "^12.0|^13.0",
        "illuminate/validation": "^12.0|^13.0",
        "spatie/laravel-activitylog": "^4.12"
    },
    "require-dev": {
        "filament/filament": "^5.10.1",
        "larastan/larastan": "^3.11",
        "laravel/pint": "^1.18",
        "orchestra/testbench": "^10.0|^11.0",
        "pestphp/pest": "^4.0",
        "spatie/laravel-permission": "^7.0"
    },
    "suggest": {
        "filament/filament": "Para las páginas base de auditoría y onboarding del panel. Opcional: el módulo de privacidad funciona sin Filament.",
        "spatie/laravel-permission": "Para la política del recurso de roles del panel. Opcional."
    },
    "conflict": {
        "filament/filament": "<5.10.1"
    },
    "autoload": {
        "psr-4": { "Hefesto\\Shared\\": "src/" }
    },
    "autoload-dev": {
        "psr-4": { "Hefesto\\Shared\\Tests\\": "tests/" }
    },
    "extra": {
        "laravel": { "providers": ["Hefesto\\Shared\\HefestoSharedServiceProvider"] }
    },
    "scripts": { "test": "pest" },
    "minimum-stability": "stable",
    "prefer-stable": true,
    "config": {
        "sort-packages": true,
        "allow-plugins": { "pestphp/pest-plugin": true }
    }
}
```
Si `composer install` no resuelve dependencias con estas restricciones, **no las cambies por tu cuenta**: deja el
error en el informe de la tarea y detente.

`phpunit.xml`: suite `Paquete` con directorio `tests` (sufijo `Test.php`; así los carriles siguientes pueden usar `tests/Auditoria`, `tests/Privacidad`, etc.); `<source><include><directory>src</directory></include></source>`;
`<env name="APP_ENV" value="testing"/>`, `<env name="APP_KEY" value="base64:AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="/>`.

`phpstan.neon`:
```neon
includes:
    - vendor/larastan/larastan/extension.neon
parameters:
    level: 8
    paths:
        - src
        - config
        - database
```
(La Tarea 1 crea `database/migrations/.gitkeep` para que la ruta exista desde el principio; se borra cuando entre la
primera migración en la Tarea 3.)
Sin `baseline` ni `ignoreErrors`.

`pint.json`: `{ "preset": "laravel" }`.

`LICENSE`: `Copyright (c) 2026 Hefesto. Todos los derechos reservados.` y un párrafo que diga que el uso está
restringido a los sistemas de Hefesto.

`README.md` (español, breve): qué es; instalación con repositorio VCS
`{"type": "vcs", "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git"}` y `"hefesto/laravel-shared": "^1.0"`;
que el proveedor se descubre solo; tabla de claves `privacidad.*` (abajo); que `BuscaTitulares` la enlaza el sistema y
`RegistroDeEvidencia` viene enlazada; que la 1.0.0 es una reescritura desde cero y rompe con 0.x.

`CHANGELOG.md`: formato Keep a Changelog, sección `## [Sin publicar]` con «Reescritura desde cero de la base compartida (1.0.0).».

`.github/workflows/ci.yml` (exacto en `runs-on`; el resto como se indica):
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  calidad:
    # Con la variable RUNNER_CI=xeon corre en una VM efímera del Xeon.
    # Las PR desde forks nunca corren en hardware propio.
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: mbstring, intl, pdo_sqlite, sqlite3
          coverage: none
      - run: composer install --no-interaction --no-progress --prefer-dist
      - run: vendor/bin/pint --test
      - run: vendor/bin/phpstan analyse --memory-limit=2G --no-progress
      - run: vendor/bin/pest

  motores:
    # La misma suite contra los motores de producción.
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        motor: [mariadb, pgsql]
    services:
      mariadb:
        image: mariadb:11
        env:
          MARIADB_DATABASE: pruebas
          MARIADB_USER: pruebas
          MARIADB_PASSWORD: pruebas_ci
          MARIADB_ROOT_PASSWORD: raiz_ci
        ports: ['3306:3306']
        options: >-
          --health-cmd="healthcheck.sh --connect --innodb_initialized"
          --health-interval=10s --health-timeout=5s --health-retries=10
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_DB: pruebas
          POSTGRES_USER: pruebas
          POSTGRES_PASSWORD: pruebas_ci
        ports: ['5432:5432']
        options: >-
          --health-cmd="pg_isready -U pruebas"
          --health-interval=10s --health-timeout=5s --health-retries=10
    env:
      PRUEBAS_MOTOR: ${{ matrix.motor }}
      DB_HOST: 127.0.0.1
      DB_PORT: ${{ matrix.motor == 'mariadb' && '3306' || '5432' }}
      DB_DATABASE: pruebas
      DB_USERNAME: pruebas
      DB_PASSWORD: pruebas_ci
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: mbstring, intl, pdo_mysql, pdo_pgsql
          coverage: none
      - run: composer install --no-interaction --no-progress --prefer-dist
      - run: vendor/bin/pest
```

`config/privacidad.php`:
```php
<?php

return [
    // Identificador del sistema que adopta el módulo; aísla sus filas. Lo declara cada sistema.
    'sistema' => env('PRIVACIDAD_SISTEMA'),
    // Disco privado de la evidencia (documentos de acreditación). Sin valor por defecto a propósito.
    'disco_evidencia' => env('PRIVACIDAD_DISCO_EVIDENCIA'),
    // Plazo legal de respuesta a una solicitud del titular, en días corridos.
    'plazo_respuesta_dias' => (int) env('PRIVACIDAD_PLAZO_RESPUESTA_DIAS', 30),
];
```

`src/HefestoSharedServiceProvider.php`: `namespace Hefesto\Shared; final class HefestoSharedServiceProvider extends \Illuminate\Support\ServiceProvider`.
Estructura exacta (los métodos vacíos son los puntos donde cada carril agrega lo suyo sin pisar a los demás; déjalos
con su comentario de una línea y un cuerpo vacío):
```php
public function register(): void
{
    $this->mergeConfigFrom(__DIR__.'/../config/privacidad.php', 'privacidad');

    $this->registrarPrivacidad();
    $this->registrarNucleo();
    $this->registrarConsentimiento();
    $this->registrarDerechosDelTitular();
}

public function boot(): void
{
    $this->loadMigrationsFrom(__DIR__.'/../database/migrations');

    $this->arrancarNucleo();
    $this->arrancarDerechosDelTitular();
}

private function registrarPrivacidad(): void
{
    // Tarea 3 de este plan: enlaza RegistroDeEvidencia.
}

private function registrarNucleo(): void
{
    // Carril núcleo: correo, cifrado y candados.
}

private function arrancarNucleo(): void
{
    // Carril núcleo: comprobaciones de arranque.
}

private function registrarConsentimiento(): void
{
    // Carril consentimiento: textos, finalidades y consentimientos.
}

private function registrarDerechosDelTitular(): void
{
    // Carril derechos del titular: solicitudes, verificación y supresión.
}

private function arrancarDerechosDelTitular(): void
{
    // Carril derechos del titular.
}
```

`tests/TestCase.php`:
```php
<?php

namespace Hefesto\Shared\Tests;

use Hefesto\Shared\HefestoSharedServiceProvider;
use Hefesto\Shared\Tests\Fixtures\Usuario;
use Orchestra\Testbench\TestCase as Testbench;

abstract class TestCase extends Testbench
{
    protected function getPackageProviders($app): array
    {
        return [HefestoSharedServiceProvider::class];
    }

    protected function defineEnvironment($app): void
    {
        // SQLite en memoria por defecto; en CI, PRUEBAS_MOTOR=mariadb|pgsql usa las conexiones
        // estándar de Laravel, que leen DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME y DB_PASSWORD.
        $motor = getenv('PRUEBAS_MOTOR') ?: 'testing';
        $app['config']->set('database.default', $motor);
        $app['config']->set('privacidad.sistema', 'pruebas');
        $app['config']->set('auth.providers.users.model', Usuario::class);
    }

    protected function defineDatabaseMigrations(): void
    {
        $this->loadMigrationsFrom(__DIR__.'/Fixtures/migrations');
    }
}
```
(`Usuario` y las migraciones de prueba se crean en la Tarea 2; en esta tarea crea ya `tests/Fixtures/migrations/.gitkeep`
para que la ruta exista, y `tests/Fixtures/Usuario.php` tal como se define en la Tarea 2.)

`tests/Pest.php`:
```php
<?php

use Hefesto\Shared\Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->extend(TestCase::class)->use(RefreshDatabase::class)->in(__DIR__);
```

Test completo `tests/Feature/PaqueteTest.php`:
```php
<?php

use Hefesto\Shared\HefestoSharedServiceProvider;

it('se declara como paquete auto-descubrible con su namespace', function () {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, flags: JSON_THROW_ON_ERROR);

    expect($composer['name'])->toBe('hefesto/laravel-shared')
        ->and($composer['autoload']['psr-4'])->toBe(['Hefesto\\Shared\\' => 'src/'])
        ->and($composer['extra']['laravel']['providers'])->toBe([HefestoSharedServiceProvider::class])
        ->and($composer['require']['php'])->toBe('^8.4')
        ->and($composer['require'])->not->toHaveKey('filament/filament')
        ->and($composer['require'])->not->toHaveKey('spatie/laravel-permission')
        ->and($composer['suggest'])->toHaveKeys(['filament/filament', 'spatie/laravel-permission']);
});

it('aporta las claves de privacidad aunque el sistema solo declare la suya', function () {
    expect(config('privacidad.sistema'))->toBe('pruebas')
        ->and(config('privacidad.plazo_respuesta_dias'))->toBe(30)
        ->and(array_key_exists('disco_evidencia', config('privacidad')))->toBeTrue()
        ->and(config('privacidad.disco_evidencia'))->toBeNull();
});

it('arranca sin Filament ni Livewire registrados', function () {
    expect(app()->getProviders(HefestoSharedServiceProvider::class))->toHaveCount(1)
        ->and(collect(app()->getLoadedProviders())->keys()->filter(
            fn (string $p) => str_starts_with($p, 'Filament\\') || str_starts_with($p, 'Livewire\\')
        )->all())->toBe([]);
});

it('lleva sus migraciones antes de las que dependen de ellas', function () {
    $archivos = array_map('basename', glob(dirname(__DIR__, 2).'/database/migrations/*.php') ?: []);

    foreach ($archivos as $archivo) {
        expect($archivo)->toStartWith('2026_08_')
            ->and(strcmp($archivo, '2026_09_03_000000'))->toBeLessThan(0);
    }
});
```

Rojo (antes de crear nada): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l0-1 1 --rojo 'test -f src/HefestoSharedServiceProvider.php'` (sale 1).
Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l0-1 1 '<B>'` (sale 0; 4 tests pasan).

Criterios: B sale 0; `composer validate --no-check-publish --no-check-lock` sale 0; `ci.yml` contiene dos veces la
expresión `runs-on` exacta de arriba.

Commit: `git commit --only -- .gitignore composer.json phpunit.xml phpstan.neon pint.json LICENSE README.md CHANGELOG.md .github config src tests`.

## Tarea 2: Contratos de privacidad que implementan los sistemas

Archivos a crear: `src/Privacidad/Contratos/TitularDeDatos.php`, `src/Privacidad/Contratos/BuscaTitulares.php`,
`src/Privacidad/Contratos/RegistroDeEvidencia.php`, `tests/Fixtures/Usuario.php` (si no quedó en la Tarea 1),
`tests/Fixtures/Persona.php`, `tests/Fixtures/migrations/0001_01_01_000000_crear_tablas_de_prueba.php`,
`tests/Feature/ContratosTest.php`. Borra `tests/Fixtures/migrations/.gitkeep`.

Firmas exactas (con docblocks de tipo como se indican, nada más en cada interfaz):
```php
namespace Hefesto\Shared\Privacidad\Contratos;

interface TitularDeDatos
{
    public function titularNombre(): string;
    public function titularDocumento(): string;
    /** @return array<string, mixed> */
    public function exportarDatosPersonales(): array;
    public function purgarDatosSensibles(): void;
    public function anonimizar(): void;
    /** @return list<string> */
    public function camposRectificables(): array;
    /** null significa «edad no acreditada», nunca «adulto». */
    public function fechaNacimientoTitular(): ?\DateTimeInterface;
}

interface BuscaTitulares
{
    /** @return array<int|string, string> clave del titular => etiqueta visible */
    public function buscar(string $termino): array;
    public function encontrar(int|string $clave): (\Illuminate\Database\Eloquent\Model&TitularDeDatos)|null;
    /** Texto de ayuda, no vacío, que explica por qué dato se busca. */
    public function comoSeBusca(): string;
}

interface RegistroDeEvidencia
{
    /** @param array<string, mixed> $datos */
    public function registrar(string $evento, array $datos = [], ?\Illuminate\Database\Eloquent\Model $titular = null): void;
}
```
Cada interfaz con un docblock de clase de 1-2 líneas en español que diga quién la implementa.

`tests/Fixtures/Usuario.php`:
```php
<?php

namespace Hefesto\Shared\Tests\Fixtures;

use Illuminate\Foundation\Auth\User;

class Usuario extends User
{
    protected $table = 'usuarios_prueba';

    protected $guarded = [];
}
```

`tests/Fixtures/Persona.php`: `class Persona extends Model implements TitularDeDatos`, `$table = 'personas_prueba'`,
`$guarded = []`, `casts(): ['fecha_nacimiento' => 'date']`. Métodos: `titularNombre()` → `nombre`; `titularDocumento()`
→ `rut`; `exportarDatosPersonales()` → `['nombre' => …, 'rut' => …]`; `purgarDatosSensibles()` pone
`fecha_nacimiento = null` y guarda; `anonimizar()` pone `nombre = 'Titular anonimizado'`, `rut = ''` y guarda;
`camposRectificables()` → `['nombre']`; `fechaNacimientoTitular()` → `$this->fecha_nacimiento`.

`tests/Fixtures/migrations/0001_01_01_000000_crear_tablas_de_prueba.php`: crea `usuarios_prueba` (`id`, `name`,
`email` único, `timestamps`) y `personas_prueba` (`id`, `nombre`, `rut`, `fecha_nacimiento` date nullable, `timestamps`).

Test completo `tests/Feature/ContratosTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\Contratos\BuscaTitulares;
use Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Tests\Fixtures\Persona;
use Illuminate\Database\Eloquent\Model;

function metodosDe(string $interfaz): array
{
    $nombres = array_map(fn (ReflectionMethod $m) => $m->getName(), (new ReflectionClass($interfaz))->getMethods());
    sort($nombres);

    return $nombres;
}

it('TitularDeDatos pide exactamente los siete métodos que implementan los sistemas', function () {
    expect((new ReflectionClass(TitularDeDatos::class))->isInterface())->toBeTrue()
        ->and(metodosDe(TitularDeDatos::class))->toBe([
            'anonimizar',
            'camposRectificables',
            'exportarDatosPersonales',
            'fechaNacimientoTitular',
            'purgarDatosSensibles',
            'titularDocumento',
            'titularNombre',
        ]);
});

it('BuscaTitulares pide buscar, encontrar y explicar cómo se busca', function () {
    expect(metodosDe(BuscaTitulares::class))->toBe(['buscar', 'comoSeBusca', 'encontrar']);

    $tipo = (new ReflectionMethod(BuscaTitulares::class, 'encontrar'))->getReturnType();
    expect($tipo)->toBeInstanceOf(ReflectionUnionType::class)
        ->and($tipo->allowsNull())->toBeTrue();

    $interseccion = collect($tipo->getTypes())->first(fn ($t) => $t instanceof ReflectionIntersectionType);
    expect($interseccion)->not->toBeNull();

    $nombres = array_map(fn (ReflectionNamedType $t) => $t->getName(), $interseccion->getTypes());
    sort($nombres);
    expect($nombres)->toBe([Model::class, TitularDeDatos::class]);

    $clave = (new ReflectionMethod(BuscaTitulares::class, 'encontrar'))->getParameters()[0]->getType();
    expect((string) $clave)->toBe('string|int');
});

it('RegistroDeEvidencia pide solo registrar, con datos y titular opcionales', function () {
    expect(metodosDe(RegistroDeEvidencia::class))->toBe(['registrar']);

    [$evento, $datos, $titular] = (new ReflectionMethod(RegistroDeEvidencia::class, 'registrar'))->getParameters();
    expect($evento->getName())->toBe('evento')
        ->and($datos->getName())->toBe('datos')
        ->and($datos->getDefaultValue())->toBe([])
        ->and($titular->getName())->toBe('titular')
        ->and($titular->allowsNull())->toBeTrue()
        ->and($titular->getDefaultValue())->toBeNull();
});

it('un modelo del sistema puede ser titular y la edad sin fecha queda sin acreditar', function () {
    $persona = Persona::query()->create(['nombre' => 'Ana Pérez', 'rut' => '11111111-1']);

    expect($persona)->toBeInstanceOf(TitularDeDatos::class)
        ->and($persona->titularDocumento())->toBe('11111111-1')
        ->and($persona->fechaNacimientoTitular())->toBeNull();
});
```
Nota: PHP imprime `int|string` como `string|int`; si tu versión de PHP lo imprime distinto, **no cambies el test**:
anótalo en el informe.

Rojo: `verificar.sh rl-l0-1 2 --rojo 'vendor/bin/pest tests/Feature/ContratosTest.php'` (falla: no existen las interfaces).
Verificación: `verificar.sh rl-l0-1 2 '<B>'`.
Criterios: B sale 0; cada interfaz tiene exactamente los métodos del test.
Commit: `git commit --only -- src/Privacidad/Contratos tests`.

## Tarea 3: Tabla `privacidad_bitacora`, modelo y registro de evidencia enlazado

Archivos a crear: `database/migrations/2026_08_01_000001_crear_privacidad_bitacora.php`,
`src/Privacidad/Modelos/EntradaBitacora.php`, `src/Privacidad/RegistroEnBitacora.php`,
`tests/Feature/RegistroDeEvidenciaTest.php`. Modificar: `src/HefestoSharedServiceProvider.php` (solo el cuerpo de
`registrarPrivacidad()`).

Migración (anónima, `return new class extends Migration`), idempotente:
```php
public function up(): void
{
    if (Schema::hasTable('privacidad_bitacora')) {
        return;
    }

    Schema::create('privacidad_bitacora', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('sistema', 100)->nullable();
        $tabla->string('evento', 100);
        $tabla->json('datos');
        $tabla->string('titular_type')->nullable();
        $tabla->string('titular_id', 191)->nullable();
        $tabla->unsignedBigInteger('user_id')->nullable()->index();
        $tabla->dateTime('ocurrido_en');
        $tabla->index(['titular_type', 'titular_id']);
        $tabla->index(['sistema', 'ocurrido_en']);
    });
}
```
`down()`: `Schema::dropIfExists('privacidad_bitacora')`.

`EntradaBitacora`: `namespace Hefesto\Shared\Privacidad\Modelos; class EntradaBitacora extends Model` (no `final`),
`$table = 'privacidad_bitacora'`, `public $timestamps = false`, `$fillable = ['sistema', 'evento', 'datos', 'titular_type', 'titular_id', 'user_id', 'ocurrido_en']`,
`casts(): ['datos' => 'array', 'ocurrido_en' => 'datetime', 'titular_id' => 'string']`, relación
`titular(): MorphTo` (`morphTo('titular')`). En `booted()`: `static::updating(...)` y `static::deleting(...)` lanzan
`\LogicException('La bitácora de privacidad no se modifica ni se borra.')`.

`RegistroEnBitacora`: `final class RegistroEnBitacora implements RegistroDeEvidencia`, constructor
`public function __construct(private readonly \Illuminate\Contracts\Auth\Factory $auth) {}`. `registrar()` crea una
sola `EntradaBitacora` con: `sistema` = `Config::get('privacidad.sistema')`, `evento`, `datos` tal cual (el cast
`array` conserva el orden de claves), `titular_type` = `$titular?->getMorphClass()`, `titular_id` = `(string) $titular->getKey()`
o `null`, `user_id` = `$this->auth->guard()->id()`, `ocurrido_en` = `Carbon::now()`. Escribe en el momento, en la
conexión por defecto (así se revierte con la transacción del que llama). No agrega nada a `datos`.

En el proveedor: `registrarPrivacidad()` hace `$this->app->bind(RegistroDeEvidencia::class, RegistroEnBitacora::class);`
y cambia su comentario a «Enlaza el registro de evidencia; BuscaTitulares la enlaza cada sistema.».

Test completo `tests/Feature/RegistroDeEvidenciaTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\Contratos\BuscaTitulares;
use Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Tests\Fixtures\Persona;
use Hefesto\Shared\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

function personaDePrueba(string $nombre = 'Ana Pérez'): Persona
{
    return Persona::query()->create(['nombre' => $nombre, 'rut' => '11111111-1']);
}

function funcionariaDePrueba(): Usuario
{
    return Usuario::query()->create(['name' => 'Funcionaria', 'email' => 'funcionaria@example.test']);
}

it('viene enlazado y deja al sistema declarar cómo busca titulares', function () {
    expect(app(RegistroDeEvidencia::class))->toBeInstanceOf(RegistroDeEvidencia::class)
        ->and(app()->bound(BuscaTitulares::class))->toBeFalse();
});

it('crea la tabla con las columnas que leen los sistemas', function () {
    expect(Schema::hasColumns('privacidad_bitacora', [
        'id', 'sistema', 'evento', 'datos', 'titular_type', 'titular_id', 'user_id', 'ocurrido_en',
    ]))->toBeTrue();
});

it('deja una fila con el evento, los datos tal cual, el titular, quien actuó y el sistema', function () {
    $funcionaria = funcionariaDePrueba();
    $titular = personaDePrueba();
    $this->actingAs($funcionaria);

    app(RegistroDeEvidencia::class)->registrar('x.y', ['a' => 1, 'b' => 'z'], $titular);

    $fila = DB::table('privacidad_bitacora')->sole();
    expect($fila->evento)->toBe('x.y')
        ->and(json_decode($fila->datos, true))->toBe(['a' => 1, 'b' => 'z'])
        ->and($fila->titular_type)->toBe($titular->getMorphClass())
        ->and((string) $fila->titular_id)->toBe((string) $titular->getKey())
        ->and((int) $fila->user_id)->toBe($funcionaria->getKey())
        ->and($fila->sistema)->toBe('pruebas')
        ->and($fila->ocurrido_en)->not->toBeNull();
});

it('sin titular ni sesión deja el titular y el usuario vacíos', function () {
    app(RegistroDeEvidencia::class)->registrar('x', []);

    $fila = DB::table('privacidad_bitacora')->sole();
    expect($fila->titular_type)->toBeNull()
        ->and($fila->titular_id)->toBeNull()
        ->and($fila->user_id)->toBeNull()
        ->and(json_decode($fila->datos, true))->toBe([]);
});

it('guarda la clave del titular como texto aunque sea entera', function () {
    $titular = personaDePrueba();
    app(RegistroDeEvidencia::class)->registrar('e', [], $titular);

    $entrada = EntradaBitacora::query()->sole();
    expect($entrada->titular_id)->toBeString()->toBe((string) $titular->getKey())
        ->and($entrada->titular_id)->toEqual($titular->getKey())
        ->and($entrada->titular)->toBeInstanceOf(Persona::class);
});

it('se puede buscar por un dato de la entrada', function () {
    app(RegistroDeEvidencia::class)->registrar('e', ['solicitud_id' => 5]);
    app(RegistroDeEvidencia::class)->registrar('otro', ['solicitud_id' => 6]);

    $entrada = EntradaBitacora::query()->where('datos->solicitud_id', 5)->sole();
    expect($entrada->evento)->toBe('e')
        ->and($entrada->datos)->toBe(['solicitud_id' => 5]);
});

it('se revierte con la transacción que la contiene', function () {
    try {
        DB::transaction(function () {
            app(RegistroDeEvidencia::class)->registrar('e');
            throw new RuntimeException('falla después de registrar');
        });
    } catch (RuntimeException) {
    }

    expect(DB::table('privacidad_bitacora')->count())->toBe(0);
});

it('el modelo no deja editar una entrada', function () {
    app(RegistroDeEvidencia::class)->registrar('e');

    expect(fn () => EntradaBitacora::query()->sole()->update(['evento' => 'cambiado']))
        ->toThrow(LogicException::class);
});

it('el modelo no deja borrar una entrada', function () {
    app(RegistroDeEvidencia::class)->registrar('e');

    expect(fn () => EntradaBitacora::query()->sole()->delete())->toThrow(LogicException::class);
});
```

Rojo: `verificar.sh rl-l0-1 3 --rojo 'vendor/bin/pest tests/Feature/RegistroDeEvidenciaTest.php'`.
Verificación: `verificar.sh rl-l0-1 3 '<B>'`.
Criterios: B sale 0; la migración no crea la tabla si ya existe.
Commit: `git commit --only -- database src tests`.

## Tarea 4: La base protege la evidencia

Archivos a crear: `database/migrations/2026_08_01_000002_proteger_privacidad_bitacora.php`,
`tests/Feature/InmutabilidadDeLaBitacoraTest.php`.

Regla: en un UPDATE de `privacidad_bitacora` la base rechaza la fila si cambia `id`, `evento`, `datos`,
`ocurrido_en` o `sistema`, o si `titular_type`, `titular_id` o `user_id` pasan a un valor **no nulo** distinto del
anterior. Pasar esas tres a NULL está permitido (anonimización), igual que cambiar cualquier otra columna que otro
paquete agregue después. DELETE no se bloquea en la base (lo bloquea el modelo).

Migración (anónima), según `DB::getDriverName()`; en `up()` primero borra el trigger si existe (idempotente) y lo crea;
en `down()` lo borra. Nombre del trigger: `privacidad_bitacora_inmutable`.

- `sqlite`:
```sql
CREATE TRIGGER privacidad_bitacora_inmutable BEFORE UPDATE ON privacidad_bitacora
WHEN NEW.id IS NOT OLD.id
  OR NEW.evento IS NOT OLD.evento
  OR NEW.datos IS NOT OLD.datos
  OR NEW.ocurrido_en IS NOT OLD.ocurrido_en
  OR NEW.sistema IS NOT OLD.sistema
  OR (NEW.titular_type IS NOT NULL AND NEW.titular_type IS NOT OLD.titular_type)
  OR (NEW.titular_id IS NOT NULL AND NEW.titular_id IS NOT OLD.titular_id)
  OR (NEW.user_id IS NOT NULL AND NEW.user_id IS NOT OLD.user_id)
BEGIN
  SELECT RAISE(ABORT, 'privacidad_bitacora: la evidencia no se modifica');
END
```
- `mysql` y `mariadb` (un solo `DB::unprepared`, sin `DELIMITER`):
```sql
CREATE TRIGGER privacidad_bitacora_inmutable BEFORE UPDATE ON privacidad_bitacora FOR EACH ROW
BEGIN
  IF NOT (NEW.id <=> OLD.id) OR NOT (NEW.evento <=> OLD.evento) OR NOT (NEW.datos <=> OLD.datos)
     OR NOT (NEW.ocurrido_en <=> OLD.ocurrido_en) OR NOT (NEW.sistema <=> OLD.sistema)
     OR (NEW.titular_type IS NOT NULL AND NOT (NEW.titular_type <=> OLD.titular_type))
     OR (NEW.titular_id IS NOT NULL AND NOT (NEW.titular_id <=> OLD.titular_id))
     OR (NEW.user_id IS NOT NULL AND NOT (NEW.user_id <=> OLD.user_id)) THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'privacidad_bitacora: la evidencia no se modifica';
  END IF;
END
```
- `pgsql`: función `privacidad_bitacora_inmutable()` en plpgsql con la misma condición usando `IS DISTINCT FROM`
  (`NEW.datos::text IS DISTINCT FROM OLD.datos::text` para el JSON) que hace `RAISE EXCEPTION 'privacidad_bitacora: la evidencia no se modifica';`
  y si no, `RETURN NEW;`; trigger `BEFORE UPDATE ... FOR EACH ROW EXECUTE FUNCTION privacidad_bitacora_inmutable()`.
  `down()` borra trigger y función.
- Otro motor: no hace nada.

Test completo `tests/Feature/InmutabilidadDeLaBitacoraTest.php` (cada test termina en la sentencia que falla, porque en
PostgreSQL una transacción abortada no admite más consultas):
```php
<?php

use Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia;
use Hefesto\Shared\Tests\Fixtures\Persona;
use Illuminate\Database\QueryException;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

beforeEach(function () {
    $titular = Persona::query()->create(['nombre' => 'Ana', 'rut' => '11111111-1']);
    app(RegistroDeEvidencia::class)->registrar('solicitud.registrada', ['solicitud_id' => 1], $titular);
    $this->idEntrada = DB::table('privacidad_bitacora')->value('id');
});

it('la base rechaza cambiar lo que la entrada prueba', function (string $columna, mixed $valor) {
    expect(fn () => DB::table('privacidad_bitacora')->where('id', $this->idEntrada)->update([$columna => $valor]))
        ->toThrow(QueryException::class);
})->with([
    'evento' => ['evento', 'otro.evento'],
    'datos' => ['datos', '{"solicitud_id":2}'],
    'fecha' => ['ocurrido_en', '2020-01-01 00:00:00'],
    'sistema' => ['sistema', 'otro-sistema'],
]);

it('la base rechaza mover la entrada a otro titular o atribuirla a otro usuario', function (string $columna, mixed $valor) {
    expect(fn () => DB::table('privacidad_bitacora')->where('id', $this->idEntrada)->update([$columna => $valor]))
        ->toThrow(QueryException::class);
})->with([
    'titular' => ['titular_id', '999'],
    'tipo de titular' => ['titular_type', 'Otra\\Clase'],
    'usuario' => ['user_id', 999],
]);

it('la base deja soltar al titular y al usuario', function () {
    DB::table('privacidad_bitacora')->where('id', $this->idEntrada)->update(['titular_id' => null, 'user_id' => null]);

    expect(DB::table('privacidad_bitacora')->where('id', $this->idEntrada)->value('titular_id'))->toBeNull();
});

it('una columna que otro paquete agrega después se puede llenar y quitar', function () {
    if (in_array(DB::getDriverName(), ['mysql', 'mariadb'], true)) {
        $this->markTestSkipped('En MariaDB el DDL cierra la transacción del test; se cubre en SQLite y PostgreSQL.');
    }

    Schema::table('privacidad_bitacora', fn (Blueprint $tabla) => $tabla->string('solicitud_ref', 191)->nullable());
    DB::table('privacidad_bitacora')->update(['solicitud_ref' => '1']);
    expect(DB::table('privacidad_bitacora')->value('solicitud_ref'))->toBe('1');

    Schema::table('privacidad_bitacora', fn (Blueprint $tabla) => $tabla->dropColumn('solicitud_ref'));
    expect(Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBeFalse();
});
```

Rojo: `verificar.sh rl-l0-1 4 --rojo 'vendor/bin/pest tests/Feature/InmutabilidadDeLaBitacoraTest.php'` (fallan los
tests de rechazo).
Verificación: `verificar.sh rl-l0-1 4 '<B>'`.
Criterios: B sale 0 (en SQLite); las tres variantes SQL están en la migración tal como arriba.
Commit: `git commit --only -- database tests`.

## Tarea 5: Servicio `Bitacora`: desvincular a una persona y resolver el disco de evidencia

Archivos a crear: `src/Privacidad/Bitacora.php`, `src/Privacidad/DiscoEvidenciaNoConfigurado.php`,
`tests/Fixtures/migrations/2099_01_01_000000_crear_consentimientos_minimos_si_faltan.php`, `tests/Feature/BitacoraTest.php`.

`DiscoEvidenciaNoConfigurado`: `namespace Hefesto\Shared\Privacidad; class DiscoEvidenciaNoConfigurado extends \RuntimeException {}`
(sin constructor propio: `new DiscoEvidenciaNoConfigurado('mensaje')` debe funcionar).

`Bitacora` (`class Bitacora`, no `final`, resoluble por autowiring; constructor con `Illuminate\Contracts\Auth\Factory $auth`):

- `public static function resolverDisco(): string` — lee `Config::get('privacidad.disco_evidencia')`, le hace `trim`;
  si queda vacío lanza `DiscoEvidenciaNoConfigurado` con un mensaje que contiene `PRIVACIDAD_DISCO_EVIDENCIA` y dice
  que debe apuntar a un disco privado; si no existe `filesystems.disks.<nombre>` lanza la misma excepción con un
  mensaje que nombra el disco y contiene `PRIVACIDAD_DISCO_EVIDENCIA`. Nunca cae a un disco por defecto. Devuelve el
  nombre recortado.
- `public function desvincular(Model $titular): void` — dentro de `DB::transaction`:
  1. `$tipo = $titular->getMorphClass()`, `$clave = (string) $titular->getKey()`,
     `$esUsuario = $titular instanceof \Illuminate\Contracts\Auth\Authenticatable`.
  2. En `privacidad_bitacora`, filas con `titular_type = $tipo` y `titular_id = $clave`: `titular_id` y `user_id` a NULL
     (conserva `titular_type`, `evento`, `datos`, `ocurrido_en`). Si `$esUsuario`, además las filas con
     `user_id = $titular->getKey()`: solo `user_id` a NULL (no toca su titular).
  3. Si existe la tabla `privacidad_consentimientos` (`Schema::hasTable`): filas del titular (mismo `titular_type`/`titular_id`):
     `titular_id`, `user_id`, `ip_hash` y `vigente_clave` a NULL (conserva todo lo demás). Si `$esUsuario`, además las
     filas con `user_id = $titular->getKey()`: solo `user_id` a NULL.
  4. Suma las filas afectadas. Si la suma es 0 no escribe nada. Si es mayor que 0 crea **una** `EntradaBitacora` con
     `sistema` = `Config::get('privacidad.sistema')`, `evento = 'bitacora.desvinculada'`,
     `datos = ['entradas' => <n bitácora>, 'consentimientos' => <n consentimientos>]`, sin titular, `ocurrido_en = Carbon::now()`
     y `user_id` = id del usuario en sesión, **salvo** que la sesión sea la de la propia persona desvinculada
     (`$esUsuario` y mismo id), en cuyo caso NULL.
  Usa `DB::table(...)` para los UPDATE (el modelo prohíbe editar).

Migración de prueba `2099_01_01_000000_crear_consentimientos_minimos_si_faltan.php` (corre después de las del paquete):
si **no** existe `privacidad_consentimientos`, la crea con `id`, `titular_type` nullable, `titular_id` string(191)
nullable, `user_id` unsignedBigInteger nullable, `ip_hash` string(64) nullable, `vigente_clave` string(191) nullable
único, `texto_id` unsignedBigInteger nullable, `otorgado_en` dateTime nullable. Si ya existe (otro carril trae la tabla
real), no hace nada. `down()`: nada.

Test completo `tests/Feature/BitacoraTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\Bitacora;
use Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia;
use Hefesto\Shared\Privacidad\DiscoEvidenciaNoConfigurado;
use Hefesto\Shared\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

function usuaria(string $nombre): Usuario
{
    return Usuario::query()->create(['name' => $nombre, 'email' => strtolower($nombre).'@example.test']);
}

function cerrarSesion(): void
{
    app('auth')->guard()->forgetUser();
}

beforeEach(function () {
    $this->ana = usuaria('Ana');
    $this->beto = usuaria('Beto');
    $registro = app(RegistroDeEvidencia::class);

    $this->actingAs($this->ana);
    $registro->registrar('cuenta.creada', ['n' => 1], $this->ana);
    $registro->registrar('revision.hecha', ['n' => 3], $this->beto);

    $this->actingAs($this->beto);
    $registro->registrar('cuenta.creada', ['n' => 2], $this->beto);

    cerrarSesion();
});

it('suelta a la persona de sus entradas y de las que hizo, sin tocar a los demás', function () {
    app(Bitacora::class)->desvincular($this->ana);

    $bitacora = DB::table('privacidad_bitacora');
    expect((clone $bitacora)->where('titular_id', (string) $this->ana->id)->count())->toBe(0)
        ->and((clone $bitacora)->where('user_id', $this->ana->id)->count())->toBe(0)
        ->and((clone $bitacora)->where('titular_id', (string) $this->beto->id)->count())->toBe(2)
        ->and((clone $bitacora)->where('titular_id', (string) $this->beto->id)->where('user_id', $this->beto->id)->count())->toBe(1)
        ->and(json_decode((clone $bitacora)->where('evento', 'cuenta.creada')->orderBy('id')->value('datos'), true))->toBe(['n' => 1]);
});

it('deja una sola constancia que no identifica a la persona', function () {
    app(Bitacora::class)->desvincular($this->ana);

    $constancias = DB::table('privacidad_bitacora')->where('evento', 'bitacora.desvinculada')->get();
    expect($constancias)->toHaveCount(1)
        ->and($constancias[0]->titular_id)->toBeNull()
        ->and($constancias[0]->user_id)->toBeNull()
        ->and($constancias[0]->datos)->not->toContain('ana@example.test');
});

it('si la propia persona tiene la sesión abierta, la constancia no la nombra', function () {
    $this->actingAs($this->ana);

    app(Bitacora::class)->desvincular($this->ana);

    expect(DB::table('privacidad_bitacora')->where('evento', 'bitacora.desvinculada')->value('user_id'))->toBeNull();
});

it('no deja constancia si no había nada que soltar', function () {
    app(Bitacora::class)->desvincular(usuaria('Carla'));

    expect(DB::table('privacidad_bitacora')->where('evento', 'bitacora.desvinculada')->count())->toBe(0);
});

it('suelta también sus consentimientos y conserva el hecho', function () {
    if (Schema::hasColumn('privacidad_consentimientos', 'finalidad_id')) {
        $this->markTestSkipped('Con la tabla real de consentimientos lo prueba el carril de consentimiento.');
    }

    $tipo = $this->ana->getMorphClass();
    $idAna = DB::table('privacidad_consentimientos')->insertGetId([
        'titular_type' => $tipo, 'titular_id' => (string) $this->ana->id, 'user_id' => $this->ana->id,
        'ip_hash' => 'h-ana', 'vigente_clave' => 'k-ana', 'texto_id' => 3, 'otorgado_en' => '2026-08-01 10:00:00',
    ]);
    DB::table('privacidad_consentimientos')->insert([
        'titular_type' => $tipo, 'titular_id' => (string) $this->beto->id, 'user_id' => $this->beto->id,
        'ip_hash' => 'h-beto', 'vigente_clave' => 'k-beto', 'texto_id' => 3, 'otorgado_en' => '2026-08-01 11:00:00',
    ]);

    app(Bitacora::class)->desvincular($this->ana);

    $ana = DB::table('privacidad_consentimientos')->where('id', $idAna)->first();
    $beto = DB::table('privacidad_consentimientos')->where('titular_id', (string) $this->beto->id)->first();
    expect($ana->titular_id)->toBeNull()
        ->and($ana->user_id)->toBeNull()
        ->and($ana->ip_hash)->toBeNull()
        ->and($ana->vigente_clave)->toBeNull()
        ->and((int) $ana->texto_id)->toBe(3)
        ->and($ana->otorgado_en)->toStartWith('2026-08-01 10:00:00')
        ->and($beto->ip_hash)->toBe('h-beto')
        ->and($beto->vigente_clave)->toBe('k-beto')
        ->and((int) $beto->user_id)->toBe($this->beto->id);
});

it('exige el disco de evidencia configurado', function (?string $valor) {
    config(['privacidad.disco_evidencia' => $valor]);

    expect(fn () => Bitacora::resolverDisco())->toThrow(DiscoEvidenciaNoConfigurado::class, 'PRIVACIDAD_DISCO_EVIDENCIA');
})->with(['nulo' => [null], 'en blanco' => ['   ']]);

it('rechaza un disco que no existe', function () {
    config(['privacidad.disco_evidencia' => 'no-existe']);

    expect(fn () => Bitacora::resolverDisco())->toThrow(DiscoEvidenciaNoConfigurado::class, 'PRIVACIDAD_DISCO_EVIDENCIA');
});

it('devuelve el disco configurado', function () {
    config(['privacidad.disco_evidencia' => ' local ']);

    expect(Bitacora::resolverDisco())->toBe('local');
});

it('la excepción acepta el mensaje del sistema que la lanza', function () {
    $error = new DiscoEvidenciaNoConfigurado('m');

    expect($error->getMessage())->toBe('m')
        ->and($error)->toBeInstanceOf(RuntimeException::class);
});
```

Rojo: `verificar.sh rl-l0-1 5 --rojo 'vendor/bin/pest tests/Feature/BitacoraTest.php'`.
Verificación: `verificar.sh rl-l0-1 5 '<B>'`.
Criterios: B sale 0; `desvincular` no usa el modelo para editar; ningún método nuevo público fuera de los dos descritos.
Commit: `git commit --only -- src/Privacidad tests`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l0-1 final '<B> && composer validate --no-check-publish --no-check-lock && ! git grep -n -i -E "(^|[^[:alpha:]])muni|graneros" -- . ":!.superpowers" && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Sale 0, sin hallazgos ALTO. Informe corto en el mensaje del último commit no hace falta; basta la verificación.

## Fuera de alcance

- Todo lo de los otros carriles: `RutHelper`, `RutValido`, `Coordenadas`, `Casts\EncryptedSeguro`, correo, errores,
  `Seguridad\*`, `Testing\*` (núcleo); `Auditoria\*`, `Onboarding\*`; `Textos`, `Consentimientos`, `Finalidad`,
  `TextoInformativo`, `Consentimiento`, enums de base de licitud/categoría/medio y la tabla real
  `privacidad_consentimientos`; solicitudes, verificación, supresión, rectificación, `Ciclo\*` y `privacidad_solicitudes`.
  No crees esas clases ni sus tablas, ni siquiera vacías.
- Cambiar los nombres o el cuerpo vacío de los métodos `registrarNucleo`, `arrancarNucleo`, `registrarConsentimiento`,
  `registrarDerechosDelTitular` y `arrancarDerechosDelTitular` del proveedor.
- Comandos artisan, vistas, rutas, traducciones, publicación de archivos.
- Push, remotos, etiquetas y PR (los hace el arquitecto).

PLAN_LISTO
