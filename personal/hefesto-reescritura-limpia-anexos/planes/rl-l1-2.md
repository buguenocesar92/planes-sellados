# Plan `rl-l1-2`: candados de arranque, segundo factor y destino de errores (núcleo de hefesto/laravel-shared 1.0)

Repositorio: reescritura limpia de `hefesto/laravel-shared` (namespace `Hefesto\Shared\`, PSR-4 en `src/`, tests en
`tests/`). Plan AUTOCONTENIDO: no busques ni consultes otro código fuera de este repo, ni en disco ni en la red.
Prohibidas en código, comentarios y textos las palabras «muni», «municipal» y «Graneros».

## Diagnóstico

**Reglas de L0 que valen aquí:** todo archivo de `src/` empieza con `<?php` + línea en blanco + `declare(strict_types=1);`. En `src/` y `config/` NO uses los helpers globales `config()`, `app()`, `now()`, `request()`: usa `Illuminate\Support\Facades\Config::get(...)`, `Illuminate\Support\Facades\App::environment(...)`, `Crypt`, `Mail`, `Carbon\CarbonImmutable` (en los tests sí puedes usarlos). El proveedor de L0 tiene los métodos privados vacíos `registrarNucleo()` (lo llama `register()`) y `arrancarNucleo()` (lo llama `boot()`): lo de este carril va SOLO dentro de esos dos métodos. `tests/Pest.php` ya aplica `TestCase` + `RefreshDatabase` a todo `tests/` y `phpunit.xml` ya fija `APP_KEY`: los tests no llevan `uses(...)`.


L0 dejó el esqueleto: proveedor `src/HefestoSharedServiceProvider.php` (auto-descubierto, con `register()` y `boot()`),
`tests/TestCase.php` (Testbench, registra el proveedor), `tests/Pest.php` que aplica el TestCase a todo `tests/`,
PHPStan nivel 8 y Pint. Este plan agrega lo que los sistemas de Hefesto esperan del paquete para no arrancar inseguros:

- `Seguridad\CredencialesDePlantilla::comprobar()`: la ejercitan `tests/Feature/CandadoDeCredencialesDePlantillaTest.php:22,31,40`
  y `tests/Feature/HigieneDeDespliegueTest.php:106,116,142,150,188` de hefesto-scaffold, hefesto-cotizador, cas-graneros y
  calify-fit-api. Ninguna app la llama: la ejecuta el `boot()` del proveedor (`app/Providers/AppServiceProvider.php:128-132`
  del scaffold lo documenta). El candado `hefesto-laravel-candados:src/Candados/GuardaDeCredencialesDePlantilla.php`
  exige que el proveedor siga auto-descubierto.
- `Seguridad\SegundoFactorEnProduccion::problemas(enProduccion: bool)`: `app/Support/Seguridad/ArranqueDeProduccion.php:7,50`
  de las cuatro apps y `hefesto-laravel-mfa:tests/Feature/SegundoFactorEnProduccionTest.php:23-24,37`. Las apps guardan
  la configuración en `mfa.*`; el paquete mfa en `hefesto-mfa.*`.
- `Testing\AssertSegundoFactorNoSeRegala` y `Testing\AssertPermisosNoSeQuedanPegados`: traits de PHPUnit puro que usan
  `tests/Feature/CandadosDeMuniSharedTest.php:9-31` de las cuatro apps (nombre heredado del archivo del consumidor) y
  `hefesto-laravel-mfa:tests/Feature/SegundoFactorEnProduccionTest.php:14-30`.
- `Errores\ReporteDeErrores::vaADestinoPropio()`: `bootstrap/app.php` de las cuatro apps
  (`if (ReporteDeErrores::vaADestinoPropio()) { Integration::handles($exceptions); }`) y el candado
  `hefesto-laravel-candados:src/Candados/ErroresNoSalenDelPais.php`, que exige un `bool` estricto. Mandar trazas con
  datos personales a un servicio extranjero es transferencia internacional (Ley 21.719), así que ante la duda: `false`.

## Patrones de diseño (Refactoring Guru)

**No.** Son comprobaciones estáticas sin estado y dos traits de aserción; no hay variación de comportamiento que
justifique un patrón.

## Tarea 1: `CredencialesDePlantilla` y su enganche en el arranque

Archivos: crear `src/Seguridad/CredencialesDePlantilla.php`, `tests/Nucleo/CredencialesDePlantillaTest.php`;
modificar `src/HefestoSharedServiceProvider.php`.

Firma: `final class CredencialesDePlantilla { public static function comprobar(): void; }`

Comportamiento, en este orden:
1. Si `! App::environment('production')` → return (funciona tanto con `app()['env'] = 'production'` como con
   `app()->detectEnvironment(fn () => 'production')`, porque ambos fijan `app()['env']`).
2. Si `Config::get('app.key')` está vacío (`null` o `''`) → return (arranque de `composer install`/`package:discover`).
3. `$conexion = Config::get('database.default')`; si `Config::get("database.connections.$conexion.password") === 'sistema_pass'`
   → `throw new RuntimeException('La contraseña de la base de datos (DB_PASSWORD) sigue siendo la del ejemplo del .env.example. Cámbiala antes de arrancar en producción.');`
4. Si `Config::get('backup.backup.password')` es (comparación estricta) `'cambiame-por-algo-seguro-en-produccion'` o
   `'cambiame-por-algo-seguro-en-producción'` →
   `throw new RuntimeException('La contraseña de los respaldos (BACKUP_ARCHIVE_PASSWORD) sigue siendo la del ejemplo del .env.example. Cámbiala antes de arrancar en producción.');`
5. Comparación EXACTA: una contraseña que solo contiene `sistema_pass` no se rechaza. Vacío o `null` no se rechaza.
   El mensaje nunca incluye el valor de la contraseña.

Proveedor: agrega `use Hefesto\Shared\Seguridad\CredencialesDePlantilla;` y, como PRIMERA sentencia dentro del método
privado `arrancarNucleo()`, la línea `CredencialesDePlantilla::comprobar();`. No cambies nada más del proveedor.

Test completo `tests/Nucleo/CredencialesDePlantillaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\HefestoSharedServiceProvider;
use Hefesto\Shared\Seguridad\CredencialesDePlantilla;

beforeEach(function (): void {
    config([
        'app.key' => 'base64:'.base64_encode(str_repeat('c', 32)),
        'database.connections.'.config('database.default').'.password' => null,
        'backup.backup.password' => null,
    ]);
});

function enProduccion(): void
{
    app()['env'] = 'production';
}

it('no actúa fuera de producción', function (): void {
    config(['database.connections.'.config('database.default').'.password' => 'sistema_pass']);
    config(['backup.backup.password' => 'cambiame-por-algo-seguro-en-produccion']);
    app()['env'] = 'local';

    expect(fn () => CredencialesDePlantilla::comprobar())->not->toThrow(RuntimeException::class);
});

it('no actúa sin APP_KEY aunque el entorno caiga en producción', function (): void {
    enProduccion();
    config(['app.key' => '', 'database.connections.'.config('database.default').'.password' => 'sistema_pass']);

    expect(fn () => CredencialesDePlantilla::comprobar())->not->toThrow(RuntimeException::class);
});

it('rechaza la contraseña de base de datos del ejemplo', function (): void {
    enProduccion();
    config(['database.connections.'.config('database.default').'.password' => 'sistema_pass']);

    expect(fn () => CredencialesDePlantilla::comprobar())
        ->toThrow(RuntimeException::class, 'sigue siendo la del ejemplo');
});

it('también detecta producción fijada con detectEnvironment', function (): void {
    app()->detectEnvironment(fn () => 'production');
    config(['database.connections.'.config('database.default').'.password' => 'sistema_pass']);

    expect(fn () => CredencialesDePlantilla::comprobar())->toThrow(RuntimeException::class, 'DB_PASSWORD');
});

it('mira la conexión por defecto aunque no sea la de pruebas', function (): void {
    enProduccion();
    config([
        'database.default' => 'mariadb',
        'database.connections.mariadb' => ['driver' => 'mariadb', 'password' => 'sistema_pass'],
    ]);

    expect(fn () => CredencialesDePlantilla::comprobar())->toThrow(RuntimeException::class);
});

it('rechaza la contraseña de respaldos del ejemplo, con y sin tilde', function (string $clave): void {
    enProduccion();
    config(['backup.backup.password' => $clave]);

    expect(fn () => CredencialesDePlantilla::comprobar())
        ->toThrow(RuntimeException::class, 'BACKUP_ARCHIVE_PASSWORD');
})->with(['cambiame-por-algo-seguro-en-produccion', 'cambiame-por-algo-seguro-en-producción']);

it('no tumba el arranque con contraseñas vacías ni con otras que solo se parecen', function (): void {
    enProduccion();
    config(['database.connections.'.config('database.default').'.password' => '']);
    expect(fn () => CredencialesDePlantilla::comprobar())->not->toThrow(RuntimeException::class);

    config(['database.connections.'.config('database.default').'.password' => 'xsistema_passx']);
    expect(fn () => CredencialesDePlantilla::comprobar())->not->toThrow(RuntimeException::class);
});

it('el mensaje no revela la contraseña', function (): void {
    enProduccion();
    config(['backup.backup.password' => 'cambiame-por-algo-seguro-en-produccion']);

    try {
        CredencialesDePlantilla::comprobar();
        $this->fail('Debió lanzar.');
    } catch (RuntimeException $e) {
        expect($e->getMessage())->not->toContain('cambiame-por-algo-seguro');
    }
});

it('corre sola desde el arranque del proveedor', function (): void {
    enProduccion();
    config(['database.connections.'.config('database.default').'.password' => 'sistema_pass']);

    expect(fn () => app()->getProvider(HefestoSharedServiceProvider::class)?->boot())
        ->toThrow(RuntimeException::class, 'sigue siendo la del ejemplo');
});
```


Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 1 --rojo 'vendor/bin/pest tests/Nucleo/CredencialesDePlantillaTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 1 'vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
(la suite COMPLETA: el arranque en `testing` no debe romper ningún test existente).
Commit: `git commit --only -- src/Seguridad/CredencialesDePlantilla.php src/HefestoSharedServiceProvider.php tests/Nucleo/CredencialesDePlantillaTest.php -m "Impedir arrancar en producción con las contraseñas del ejemplo"`.

## Tarea 2: `SegundoFactorEnProduccion` y el trait `AssertSegundoFactorNoSeRegala`

Archivos: crear `src/Seguridad/SegundoFactorEnProduccion.php`, `src/Testing/AssertSegundoFactorNoSeRegala.php`,
`tests/Nucleo/SegundoFactorEnProduccionTest.php`.

Firmas:

```php
namespace Hefesto\Shared\Seguridad;

final class SegundoFactorEnProduccion
{
    /** @return list<string> */
    public static function problemas(bool $enProduccion): array; // el parámetro se llama EXACTAMENTE $enProduccion
}
```

```php
namespace Hefesto\Shared\Testing;

trait AssertSegundoFactorNoSeRegala
{
    public static function assertSegundoFactorNoSeRegala(bool $enProduccion = true): void;
}
```

Comportamiento de `problemas`:
- `$enProduccion === false` → `[]` siempre.
- Recorre los prefijos `['mfa', 'hefesto-mfa']`, en ese orden. Para cada `$p`:
  - si `Config::get("$p.enabled") === false` (estrictamente `false`; `''`, `null`, `'0'` y `0` NO cuentan) → agrega
    `"El segundo factor está apagado en producción ($p.enabled = false)."`;
  - si `Config::get("$p.show_code") === true` (estricto) → agrega
    `"El código del segundo factor se muestra en pantalla en producción ($p.show_code = true)."`.
- Devuelve la lista sin duplicados (`array_values(array_unique(...))`).

Comportamiento del trait (PHPUnit puro, sin Pest, sin escribir configuración):
`$problemas = SegundoFactorEnProduccion::problemas($enProduccion);` y luego
`\PHPUnit\Framework\Assert::assertSame([], $problemas, "El segundo factor se regala en producción:\n- ".implode("\n- ", $problemas));`
(`assertSame` cuenta como aserción, así Pest no marca la prueba como «risky»).

Test completo `tests/Nucleo/SegundoFactorEnProduccionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Seguridad\SegundoFactorEnProduccion;
use Hefesto\Shared\Testing\AssertSegundoFactorNoSeRegala;
use PHPUnit\Framework\AssertionFailedError;

it('fuera de producción no objeta nada', function (): void {
    config(['mfa' => ['enabled' => false, 'show_code' => true], 'hefesto-mfa' => ['enabled' => false, 'show_code' => true]]);

    expect(SegundoFactorEnProduccion::problemas(enProduccion: false))->toBe([]);
});

it('con la configuración sana no objeta nada', function (): void {
    config(['mfa' => ['enabled' => true, 'show_code' => false], 'hefesto-mfa' => ['enabled' => true, 'show_code' => false]]);

    expect(SegundoFactorEnProduccion::problemas(enProduccion: true))->toBe([]);
});

it('objeta una sola vez el segundo factor apagado en la configuración de la app', function (): void {
    config(['mfa' => ['enabled' => false, 'show_code' => false]]);

    $problemas = SegundoFactorEnProduccion::problemas(enProduccion: true);

    expect($problemas)->toHaveCount(1)->and($problemas[0])->toContain('mfa.enabled');
});

it('objeta el código visible en la configuración de la app', function (): void {
    config(['mfa' => ['enabled' => true, 'show_code' => true]]);

    expect(implode(' ', SegundoFactorEnProduccion::problemas(enProduccion: true)))->toContain('mfa.show_code');
});

it('no objeta interruptores vacíos o no booleanos', function (mixed $valor): void {
    config(['mfa' => ['enabled' => $valor, 'show_code' => false]]);

    expect(SegundoFactorEnProduccion::problemas(enProduccion: true))->toBe([]);
})->with([[''], [null], ['0'], [0]]);

it('sigue mordiendo cuando la configuración vive en hefesto-mfa', function (): void {
    config(['hefesto-mfa' => ['enabled' => false, 'show_code' => false]]);

    $problemas = SegundoFactorEnProduccion::problemas(enProduccion: true);

    expect($problemas)->toHaveCount(1)->and($problemas[0])->toContain('hefesto-mfa.enabled');
});

it('informa por separado cada problema de hefesto-mfa', function (): void {
    config(['hefesto-mfa' => ['enabled' => false, 'show_code' => true]]);

    $problemas = SegundoFactorEnProduccion::problemas(enProduccion: true);

    expect($problemas)->toHaveCount(2)
        ->and(implode(' ', $problemas))->toContain('hefesto-mfa.enabled')->toContain('hefesto-mfa.show_code');
});

it('nombra la clave de cada prefijo cuando existen los dos', function (): void {
    config(['mfa' => ['enabled' => false], 'hefesto-mfa' => ['enabled' => false]]);

    $problemas = SegundoFactorEnProduccion::problemas(enProduccion: true);

    expect($problemas)->toHaveCount(2)
        ->and($problemas[0])->toContain('(mfa.enabled')
        ->and($problemas[1])->toContain('(hefesto-mfa.enabled');
});

it('el trait pasa con la configuración sana', function (): void {
    config(['mfa' => ['enabled' => true, 'show_code' => false]]);
    $probador = new class
    {
        use AssertSegundoFactorNoSeRegala;
    };

    $probador::assertSegundoFactorNoSeRegala(enProduccion: true);
    expect(true)->toBeTrue();
});

it('el trait falla nombrando la clave culpable', function (): void {
    config(['hefesto-mfa' => ['enabled' => true, 'show_code' => true]]);
    $probador = new class
    {
        use AssertSegundoFactorNoSeRegala;
    };

    expect(fn () => $probador::assertSegundoFactorNoSeRegala(enProduccion: true))
        ->toThrow(AssertionFailedError::class, 'hefesto-mfa.show_code');
});

it('el trait no falla fuera de producción ni escribe configuración', function (): void {
    config(['mfa' => ['enabled' => false, 'show_code' => true]]);
    $probador = new class
    {
        use AssertSegundoFactorNoSeRegala;
    };

    $probador::assertSegundoFactorNoSeRegala(enProduccion: false);

    expect(config('mfa.enabled'))->toBeFalse()->and(config('mfa.show_code'))->toBeTrue();
});
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 2 --rojo 'vendor/bin/pest tests/Nucleo/SegundoFactorEnProduccionTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 2 'vendor/bin/pest tests/Nucleo/SegundoFactorEnProduccionTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Si PHPStan no encuentra `PHPUnit\Framework\Assert`, es porque `phpunit/phpunit` llega solo como dependencia de Pest en
`require-dev`; eso basta para analizar. No lo agregues a `require`. En TODO caso agrega en `composer.json` → `suggest`
`"phpunit/phpunit": "Para los traits de Hefesto\\Shared\\Testing."` (va en el commit de esta tarea).
Commit: `git commit --only -- composer.json src/Seguridad/SegundoFactorEnProduccion.php src/Testing/AssertSegundoFactorNoSeRegala.php tests/Nucleo/SegundoFactorEnProduccionTest.php -m "Avisar cuando el segundo factor se regala en producción"`.

## Tarea 3: trait `AssertPermisosNoSeQuedanPegados`

Archivos: crear `src/Testing/AssertPermisosNoSeQuedanPegados.php`, `tests/Nucleo/AssertPermisosNoSeQuedanPegadosTest.php`.

Firma: `trait AssertPermisosNoSeQuedanPegados { public static function assertPermisosNoSeQuedanPegados(): void; }`

Comportamiento: `\PHPUnit\Framework\Assert::assertTrue(Config::get('permission.register_octane_reset_listener') === true, $mensaje)`
con `$mensaje = 'Activa permission.register_octane_reset_listener en config/permission.php: sin él, bajo Octane los permisos de una petición quedan pegados en la siguiente.'`.
Falla también si la clave no existe.

Test completo `tests/Nucleo/AssertPermisosNoSeQuedanPegadosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Testing\AssertPermisosNoSeQuedanPegados;
use PHPUnit\Framework\AssertionFailedError;

function probadorDePermisos(): object
{
    return new class
    {
        use AssertPermisosNoSeQuedanPegados;
    };
}

it('pasa cuando el reinicio por petición está activo', function (): void {
    config(['permission.register_octane_reset_listener' => true]);

    probadorDePermisos()::assertPermisosNoSeQuedanPegados();
    expect(true)->toBeTrue();
});

it('falla cuando está apagado o no existe', function (mixed $valor): void {
    config(['permission.register_octane_reset_listener' => $valor]);

    expect(fn () => probadorDePermisos()::assertPermisosNoSeQuedanPegados())
        ->toThrow(AssertionFailedError::class, 'register_octane_reset_listener');
})->with([[false], [null], ['true'], [1]]);
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 3 --rojo 'vendor/bin/pest tests/Nucleo/AssertPermisosNoSeQuedanPegadosTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 3 'vendor/bin/pest tests/Nucleo/AssertPermisosNoSeQuedanPegadosTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- src/Testing/AssertPermisosNoSeQuedanPegados.php tests/Nucleo/AssertPermisosNoSeQuedanPegadosTest.php -m "Agregar el candado de permisos pegados bajo Octane"`.

## Tarea 4: `ReporteDeErrores::vaADestinoPropio`

Archivos: crear `src/Errores/ReporteDeErrores.php`, `tests/Nucleo/ReporteDeErroresTest.php`.

Firma: `final class ReporteDeErrores { public const array HOSTS_EXTRANJEROS = [...]; public static function vaADestinoPropio(): bool; }`
(el nombre corto de la clase y del método NO pueden cambiar: un candado busca el texto `ReporteDeErrores::vaADestinoPropio()`).

`HOSTS_EXTRANJEROS = ['sentry.io', 'glitchtip.com', 'bugsnag.com', 'rollbar.com', 'honeybadger.io', 'raygun.com', 'raygun.io', 'datadoghq.com', 'datadoghq.eu', 'newrelic.com', 'appsignal.com']`.

Algoritmo (nunca lanza; siempre devuelve `bool`):
1. `$dsn = Config::get('sentry.dsn')`; si no es string o `trim($dsn) === ''` → `false`.
2. `$partes = parse_url(trim($dsn))`; si es `false`, o `scheme` no es `http`/`https` (sin distinguir mayúsculas), o
   `host` falta o es vacío → `false`.
3. `$host = rtrim(strtolower($partes['host']), '.')`.
4. Para cada `$d` de `HOSTS_EXTRANJEROS`: si `$host === $d` o `str_ends_with($host, '.'.$d)` → `false`.
5. En otro caso → `true` (destino propio: GlitchTip autoalojado, IP o nombre interno).

Test completo `tests/Nucleo/ReporteDeErroresTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Errores\ReporteDeErrores;

it('no reporta sin DSN o con uno que no se entiende', function (mixed $dsn): void {
    config(['sentry.dsn' => $dsn]);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse();
})->with([[null], [''], ['   '], ['esto-no-es-una-url'], ['https://'], ['ftp://clave@errores.example.com/1'], [['x']]]);

it('no reporta a servicios extranjeros ni a sus subdominios', function (string $dsn): void {
    config(['sentry.dsn' => $dsn]);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse();
})->with([
    'https://clave@o123456.ingest.sentry.io/4501',
    'https://clave@o123456.ingest.us.sentry.io/4501',
    'https://clave@o123456.ingest.de.sentry.io/4501',
    'https://clave@sentry.io/4501',
    'https://clave@errores.sentry.io/4501',
    'https://clave@SENTRY.IO/1',
    'https://clave@sentry.io./1',
    'https://clave@app.glitchtip.com/1',
    'https://clave@sessions.bugsnag.com/1',
]);

it('reporta a destinos propios', function (string $dsn): void {
    config(['sentry.dsn' => $dsn]);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeTrue();
})->with([
    'https://clave@errores.example.com/1',
    'https://clave@127.0.0.1:8400/1',
    'http://clave@glitchtip-web:8000/1',
    'https://clave@sentry.io.ejemplo.cl/1',
    'https://clave@notsentry.io/1',
]);

it('siempre devuelve un bool', function (): void {
    config(['sentry.dsn' => 12345]);

    expect(ReporteDeErrores::vaADestinoPropio())->toBeBool();
});
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 4 --rojo 'vendor/bin/pest tests/Nucleo/ReporteDeErroresTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 4 'vendor/bin/pest tests/Nucleo/ReporteDeErroresTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- src/Errores/ReporteDeErrores.php tests/Nucleo/ReporteDeErroresTest.php -m "Reportar errores solo a destinos propios, nunca a servicios extranjeros"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-2 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|municipal|graneros" src tests && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Salida 0, sin hallazgos ALTO.

## Fuera de alcance

- RUT, coordenadas, cifrado (plan `rl-l1-1`); correo (plan `rl-l1-3`); auditoría, onboarding y privacidad (otros carriles).
- Cualquier otro cambio al proveedor que no sea la línea de la Tarea 1.
- Leer la configuración `seguridad.*`, `mfa.*` o `permission.*` para ESCRIBIRLA: el paquete solo la lee.
- Buscar implementaciones de referencia en internet, otros repos o `vendor/`. Push, PR y etiquetas.

PLAN_LISTO
