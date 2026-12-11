# Plan

Objetivo: que ningún tope o ventana de `laravel-muni-acceso` (intentos de contraseña por cuenta y por origen, códigos del
segundo factor por ventana) pueda quedar en 0, 1 o negativo por una variable de entorno vacía, booleana, decimal o
ilegible, ni por un `config/acceso.php` ya publicado en un sistema con los `(int) env()` viejos; que la duración máxima
de sesión conserve «0 = sin tope» sin inventar un tope de 1 hora con `true`; y que la subida temporal de Livewire no
pierda su `throttle` y tenga contador propio. Rama `bugfix/claude-topes-seguros-20261121`, slug `topes-seguros`.

**Es un PAQUETE (library), no una app.** Tests con Orchestra Testbench 11 + Pest 4 sobre SQLite en memoria
(`composer test` = `pest`; CI: `.github/workflows/ci.yml`, jobs Pint + PHPStan nivel 8 + Pest y Pest sobre MariaDB).
Ningún paquete privado `muni-graneros/*` en `require`/`require-dev`: `composer install` no necesita token.

**Preparación, una vez antes de la Tarea 1**, desde la raíz del worktree (`/tmp/ai-worktrees/laravel-muni-acceso-claude-topes-seguros`).
El host tiene PHP 8.4.27 y Composer; `vendor/` y `composer.lock` están en `.gitignore`. `post-install-cmd` no toca
`core.hooksPath` en un worktree (`.git` es archivo, no directorio):

```bash
composer install --no-progress --prefer-dist --no-interaction
./vendor/bin/pest   # línea base: 131 passed
```

Probado en un prototipo fuera del repo: con los cambios de este plan, la suite queda en 150 passed (431 assertions),
PHPStan nivel 8 sin errores y Pint en verde; cada test nuevo falla sin su arreglo por la razón que dice.

## Diagnóstico

1. **`(int) env()` en topes y ventanas** — `config/acceso.php:52` (`SEGURIDAD_INTENTOS_POR_CUENTA`, 5),
   `config/acceso.php:53` (`SEGURIDAD_INTENTOS_POR_ORIGEN`, 20), `config/acceso.php:167` (`SEGURIDAD_CODIGOS_POR_VENTANA`, 5),
   `config/acceso.php:168` (`SEGURIDAD_VENTANA_CODIGOS_MINUTOS`, 30). `X=` → `env()` devuelve `''` → `(int)` 0;
   `X=true` → `env()` devuelve `true` → 1; `X=2.5` → 2; `X=abc` → 0.
   - Consumidor del tope de contraseña: `src/Filament/Ingresar.php:162-163` hace `(int) config(...)` **sin piso**.
     `RateLimiter::tooManyAttempts($llave, 0)` (vendor `Illuminate/Cache/RateLimiter.php:128-139`: `attempts >= max`
     y existe `:timer`) deja pasar el primer fallo y después corta toda la ventana: con `por_origen` en 0 la municipalidad
     entera (una sola IP de salida) queda con **un intento por minuto**. Verificado: con tope 0 y 3 fallos, el contador
     queda en 1.
   - Consumidor de los códigos: `src/Livewire/VerificarMfa.php:256-257` pone `max(1, …)` y `max(60, … * 60)`: con 0 el
     tope pasa a **1 código por ventana** (quien no recibió el correo queda fuera 30 min) y la ventana a **1 minuto**
     (el tope de envíos contra el bombardeo de la casilla deja de existir en la práctica).
   - **Config publicado:** un sistema que ya publicó `config/acceso.php` conserva los `(int) env()` viejos; arreglar el
     config del paquete no lo alcanza. Por eso el código que usa el tope también tiene que rechazar `< 1`.
2. **`duracion_maxima_horas`** — `config/acceso.php:92`, `(int) env('SESION_DURACION_MAXIMA_HORAS', 0)`.
   **0 significa «sin tope»**: `src/Http/Middleware/AcotarVidaDeSesion.php:71` (`$horas > 0 && …`) y `:87`
   (`max(0, …)`); el comentario de `config/acceso.php:70-77` lo documenta y cinco de los ocho sistemas dependen de eso.
   Se respeta: no se usa `enteroPositivo`. El defecto es `SESION_DURACION_MAXIMA_HORAS=true` → 1 hora (corta todas las
   sesiones a la hora); con `entero()` cae al 0 de fábrica. Negativo sigue siendo «sin tope» (el `max(0, …)` del
   middleware, sin cambios).
3. **Interruptores booleanos** — **NO existe en este repo.** `Acceso::interruptor()` (`src/Support/Acceso.php:47-58`)
   ya hace que vacío o inválido caiga al valor por omisión, y `config/acceso.php:48-51,93,151-152` lo usan; cubierto
   por `tests/Support/AccesoTest.php:7-28`. No se toca.
4. **`throttle` de la subida Livewire** — `src/MuniAccesoServiceProvider.php:96`:
   `(array) config('livewire.temporary_file_upload.middleware', ['throttle:60,1'])`. El config de fábrica de Livewire
   trae la clave con `null` (`vendor/livewire/livewire/config/livewire.php:135`), así que el valor por omisión del
   `config()` no aplica y `(array) null` es `[]`; Livewire solo pone `throttle:60,1` si la lista queda vacía
   (`vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadConfiguration.php:104`). Resultado verificado:
   `FileUploadConfiguration::middleware()` = `['auth', 'mfa']` → **la subida temporal queda sin tope**. Además un
   `throttle:N,M` sin prefijo comparte contador con toda otra ruta que use el mismo middleware sin prefijo
   (`ThrottleRequests::resolveRequestSignature()`, vendor `Illuminate/Routing/Middleware/ThrottleRequests.php:224-233`:
   la llave es la cuenta o dominio|IP, no la ruta). El paquete no declara ninguna otra ruta con `throttle`
   (`mfa.verify`, `src/MuniAccesoServiceProvider.php:134-136`, no lleva y sus topes son los de `RateLimiter` propios).
5. **Purgas o comandos de retención** — **NO existe en este repo**: no hay comandos Artisan ni purgas (`src/` no
   tiene `Console/`).
6. **`gatherMiddleware()` en tests** — `tests/CableadoTest.php:77`. No da falso verde hoy (los dos alias que mira están
   puestos directamente en la ruta), pero no expande `web` ni resuelve alias: no detectaría un alias `sesion.acotada`
   apuntando a otra clase ni la pérdida de la sesión. Se cambia a `app('router')->gatherRouteMiddleware($ruta)`
   (verificado: devuelve `StartSession`, `Authenticate`, `AcotarVidaDeSesion`, …).

**Consumidores del paquete:** ninguno. `grep` en `/home/cesar/Dev/muni/*/composer.json` (y `*/*/composer.json`,
`composer.lock`) no encuentra `muni-graneros/laravel-muni-acceso` fuera del propio repo. Versión publicada: tag
`v0.1.0` (local y `origin`). Sin sistemas que subir hoy.

**Decisión de diseño:** los helpers van en `Muni\Acceso\Support\Acceso` junto a `interruptor()` (no una clase
`VariableDeEntorno` nueva): es el patrón ya establecido del repo, los configs publicados de los sistemas ya importan
`Acceso`, y dividir los lectores de entorno en dos clases sin necesidad dejaría a `interruptor()` sola o rompería la
API pública si se moviera.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos funciones puras de lectura y validación junto a la ya
  existente `Acceso::interruptor()`, un ajuste de una lista de middleware y una aserción de test; cualquier patrón
  (Strategy, Value Object) agregaría indirección sin variación real que encapsular.

## Tarea 1

Agregar `Acceso::entero()` y `Acceso::enteroPositivo()` y usarlos en `config/acceso.php`.

Implementación (`src/Support/Acceso.php`, justo antes del docblock de `urlDeAcceso()`, con docblocks en español que
expliquen el porqué como el de `interruptor()`):

```php
public static function entero(mixed $valor, int $porOmision): int
{
    if (is_int($valor)) {
        return $valor;
    }

    if (! is_string($valor)) {
        return $porOmision;
    }

    return filter_var($valor, FILTER_VALIDATE_INT, FILTER_NULL_ON_FAILURE) ?? $porOmision;
}

public static function enteroPositivo(mixed $valor, int $porOmision): int
{
    $entero = self::entero($valor, $porOmision);

    return $entero >= 1 ? $entero : $porOmision;
}
```

(`is_bool` cae en `! is_string` antes de `filter_var`, que convertiría `true` en 1.)

`config/acceso.php` (reciben el valor crudo, sin segundo argumento de `env()`):

- `:52` → `'por_cuenta' => Acceso::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5),`
- `:53` → `'por_origen' => Acceso::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20),`
- `:92` → `'duracion_maxima_horas' => Acceso::entero(env('SESION_DURACION_MAXIMA_HORAS'), 0),` (0 = sin tope; **no** `enteroPositivo`)
- `:167` → `'codigos_por_ventana' => Acceso::enteroPositivo(env('SEGURIDAD_CODIGOS_POR_VENTANA'), 5),`
- `:168` → `'ventana_de_codigos_en_minutos' => Acceso::enteroPositivo(env('SEGURIDAD_VENTANA_CODIGOS_MINUTOS'), 30),`

Agregar al comentario de `intentos` (`config/acceso.php:42-45`) una frase: un tope vacío, booleano, en cero o ilegible
cae al de fábrica. Agregar en `CHANGELOG.md`, bajo `## [Sin publicar]`, una entrada `### Seguridad (topes)` con: los
cuatro topes rechazan valores no enteros y < 1; `SESION_DURACION_MAXIMA_HORAS=true` ya no corta a la hora; y la nota
«qué hacer al subir»: un sistema que publicó `config/acceso.php` debería reemplazar sus `(int) env()` por los helpers
(el código igual los protege desde la Tarea 2).

Test nuevo `tests/Support/TopesDelEntornoTest.php` (completo):

```php
<?php

use Muni\Acceso\Support\Acceso;

/**
 * Los topes numéricos leídos del entorno.
 *
 * `(int) env('X', 5)` convierte `X=` en 0 y `X=true` en 1: un tope de
 * intentos en 0 deja pasar UNO por ventana y, como toda la municipalidad
 * sale por la misma dirección, el tope por origen la deja sin panel. Lo que
 * no es un entero cae al valor por omisión, igual que en `interruptor()`.
 */

/**
 * Evalúa config/acceso.php con estas variables de entorno, como en un arranque.
 *
 * @param  array<string, string>  $entorno
 * @return array<string, mixed>
 */
function configDeAccesoConEntorno(array $entorno): array
{
    foreach ($entorno as $nombre => $valor) {
        $_SERVER[$nombre] = $valor;
        $_ENV[$nombre] = $valor;
        putenv("{$nombre}={$valor}");
    }

    try {
        return require __DIR__.'/../../config/acceso.php';
    } finally {
        foreach (array_keys($entorno) as $nombre) {
            unset($_SERVER[$nombre], $_ENV[$nombre]);
            putenv($nombre);
        }
    }
}

describe('el entero leído del entorno', function () {
    it('respeta un entero, venga como número o como texto', function () {
        expect(Acceso::entero(7, 5))->toBe(7)
            ->and(Acceso::entero('7', 5))->toBe(7)
            ->and(Acceso::entero('0', 5))->toBe(0)
            ->and(Acceso::entero('-3', 5))->toBe(-3);
    });

    it('lo que no es un entero cae al valor por omisión', function () {
        // `true` es lo que env() devuelve para «X=true»: con `(int)` era un 1.
        expect(Acceso::entero(true, 5))->toBe(5)
            ->and(Acceso::entero(false, 5))->toBe(5)
            ->and(Acceso::entero('', 5))->toBe(5)
            ->and(Acceso::entero(null, 5))->toBe(5)
            ->and(Acceso::entero('2.5', 5))->toBe(5)
            ->and(Acceso::entero(2.5, 5))->toBe(5)
            ->and(Acceso::entero('cinco', 5))->toBe(5)
            ->and(Acceso::entero('8h', 5))->toBe(5);
    });

    it('un tope o una ventana menor que 1 también cae al valor por omisión', function () {
        expect(Acceso::enteroPositivo('3', 5))->toBe(3)
            ->and(Acceso::enteroPositivo(1, 5))->toBe(1)
            ->and(Acceso::enteroPositivo(0, 5))->toBe(5)
            ->and(Acceso::enteroPositivo('0', 5))->toBe(5)
            ->and(Acceso::enteroPositivo('-1', 5))->toBe(5)
            ->and(Acceso::enteroPositivo(true, 5))->toBe(5)
            ->and(Acceso::enteroPositivo('', 5))->toBe(5);
    });
});

describe('los topes de config/acceso.php', function () {
    it('un tope vacío, booleano, en cero o ilegible no estrangula a nadie: queda el de fábrica', function (string $valor) {
        $config = configDeAccesoConEntorno([
            'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
            'SEGURIDAD_CODIGOS_POR_VENTANA' => $valor,
            'SEGURIDAD_VENTANA_CODIGOS_MINUTOS' => $valor,
        ]);

        expect($config['intentos']['por_cuenta'])->toBe(5)
            ->and($config['intentos']['por_origen'])->toBe(20)
            ->and($config['mfa']['codigos_por_ventana'])->toBe(5)
            ->and($config['mfa']['ventana_de_codigos_en_minutos'])->toBe(30);
    })->with(['vacío' => '', 'true' => 'true', 'false' => 'false', 'cero' => '0', 'negativo' => '-2', 'texto' => 'abc', 'decimal' => '2.5']);

    it('un tope válido se respeta tal cual', function () {
        $config = configDeAccesoConEntorno([
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '8',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => '40',
            'SEGURIDAD_CODIGOS_POR_VENTANA' => '3',
            'SEGURIDAD_VENTANA_CODIGOS_MINUTOS' => '15',
        ]);

        expect($config['intentos']['por_cuenta'])->toBe(8)
            ->and($config['intentos']['por_origen'])->toBe(40)
            ->and($config['mfa']['codigos_por_ventana'])->toBe(3)
            ->and($config['mfa']['ventana_de_codigos_en_minutos'])->toBe(15);
    });

    it('la duración máxima de sesión: 0 es «sin tope» y un valor ilegible no inventa uno de una hora', function () {
        // `(int) true` cortaba todas las sesiones a la hora; el de fábrica es 0.
        expect(configDeAccesoConEntorno(['SESION_DURACION_MAXIMA_HORAS' => 'true'])['sesion']['duracion_maxima_horas'])->toBe(0)
            ->and(configDeAccesoConEntorno(['SESION_DURACION_MAXIMA_HORAS' => ''])['sesion']['duracion_maxima_horas'])->toBe(0)
            ->and(configDeAccesoConEntorno(['SESION_DURACION_MAXIMA_HORAS' => '0'])['sesion']['duracion_maxima_horas'])->toBe(0)
            ->and(configDeAccesoConEntorno(['SESION_DURACION_MAXIMA_HORAS' => '8'])['sesion']['duracion_maxima_horas'])->toBe(8);
    });
});
```

`tests/CableadoTest.php:23-29` (valores de fábrica 5, 20, 0) debe seguir verde sin cambios.

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo './vendor/bin/pest tests/Support/TopesDelEntornoTest.php'
bash "$S/verificar.sh" topes-seguros 1 './vendor/bin/pest tests/Support/TopesDelEntornoTest.php tests/CableadoTest.php tests/Support/AccesoTest.php'
```

Commit: `fix(config): los topes de intentos y códigos no caen a 0 o 1 por una variable vacía o booleana`

## Tarea 2

El código que usa los topes tampoco le cree a un número < 1 (protege a los sistemas con `config/acceso.php` publicado
con los `(int) env()` viejos).

- `src/Filament/Ingresar.php`: agregar `use Muni\Acceso\Support\Acceso;` y en `puedeSeguirIntentando()` (`:161-164`)
  reemplazar por:
  ```php
  // Un config publicado antes de Acceso::enteroPositivo() todavía
  // puede traer un 0 de `(int) env()`: el tope tampoco se cree acá.
  $llaveCuenta => Acceso::enteroPositivo(config('acceso.intentos.por_cuenta'), 5),
  $llaveOrigen => Acceso::enteroPositivo(config('acceso.intentos.por_origen'), 20),
  ```
- `src/Livewire/VerificarMfa.php:256-257` (ya importa `Acceso`):
  ```php
  // Un 0 de un config publicado con `(int) env()` no es «uno por ventana»
  // ni «una ventana de un minuto»: es una variable vacía. Vale el de fábrica.
  $tope = Acceso::enteroPositivo(config('acceso.mfa.codigos_por_ventana'), 5);
  $ventana = Acceso::enteroPositivo(config('acceso.mfa.ventana_de_codigos_en_minutos'), 30) * 60;
  ```
- **No** tocar `src/Candados/CandadosDeAcceso.php` (lo vigila `tests/Candados/SinSolapamientoConCandadosTest.php`) ni
  los demás `max(1, …)` de `VerificarMfa` (`intentos_de_codigo`, `intentos_por_dia`, `fallos_por_codigo`,
  `minutos_de_vigencia`: no vienen del entorno).

Test nuevo `tests/Filament/TopesDeConfigPublicadaTest.php` (completo; el directorio `tests/Filament/` es nuevo y queda
cubierto por `uses(TestCase::class)->in(__DIR__)` de `tests/Pest.php`):

```php
<?php

use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Livewire\Livewire;
use Muni\Acceso\Candados\CandadosDeAcceso;
use Muni\Acceso\Filament\Ingresar;
use Muni\Acceso\Livewire\VerificarMfa;
use Muni\Acceso\Notificaciones\CodigoDeAcceso;
use Muni\Acceso\Support\Acceso;
use Muni\Acceso\Tests\Fixtures\Usuario;
use Spatie\Permission\Models\Role;

/**
 * Los topes tal como llegan de un config/acceso.php ya PUBLICADO.
 *
 * Un sistema que publicó el config antes de este arreglo conserva sus
 * `(int) env(...)`: con la variable vacía o en «true», al código le llega un
 * 0 o un 1. Arreglar config/acceso.php del paquete no lo alcanza, así que el
 * código que usa el tope tampoco puede creerle a un número menor que 1.
 */
function cuentaDeTopesPublicados(): Usuario
{
    Role::findOrCreate(Acceso::rolAdministrador(), 'web');
    $usuario = Usuario::factory()->create();
    $usuario->assignRole(Acceso::rolAdministrador());

    return $usuario;
}

beforeEach(function () {
    config()->set('acceso.intentos.limitar', true);
    RateLimiter::clear(Ingresar::llaveDelOrigen());
});

it('un tope de intentos en 0 no deja pasar uno solo y bloquear a la municipalidad: vale el de fábrica', function () {
    config()->set('acceso.intentos.por_cuenta', 0);
    config()->set('acceso.intentos.por_origen', 0);
    cuentaDeTopesPublicados()->forceFill(['email' => 'ana@graneros.cl'])->save();

    CandadosDeAcceso::fallarVeces(3, 'ana@graneros.cl');

    // Con tope 0, tras el primer fallo el limitador corta y no cuenta más:
    // los contadores quedarían en 1. Con el de fábrica (5 y 20) siguen contando.
    expect(RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@graneros.cl')))->toBe(3)
        ->and(RateLimiter::attempts(Ingresar::llaveDelOrigen()))->toBe(3);
});

it('un tope de intentos negativo tampoco: vale el de fábrica y sigue bloqueando a la cuenta atacada', function () {
    config()->set('acceso.intentos.por_cuenta', -1);
    cuentaDeTopesPublicados()->forceFill(['email' => 'ana@graneros.cl'])->save();

    CandadosDeAcceso::fallarVeces(7, 'ana@graneros.cl');

    // Cinco fallos cuentan; del sexto en adelante el limitador ya cortó.
    expect(RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@graneros.cl')))->toBe(5);
});

it('un tope de códigos en 0 no deja una sola entrega por ventana: vale el de fábrica', function () {
    Notification::fake();
    config()->set('acceso.mfa.activa', true);
    config()->set('acceso.mfa.mostrar_codigo', false);
    config()->set('acceso.mfa.codigos_por_ventana', 0);
    $usuario = cuentaDeTopesPublicados();
    $this->actingAs($usuario);

    foreach ([1, 2, 3] as $pedido) {
        Livewire::test(VerificarMfa::class)->assertHasNoErrors();
        $this->travel(VerificarMfa::minutosDeVigencia() + 1)->minutes();
    }

    Notification::assertSentToTimes($usuario, CodigoDeAcceso::class, 3);
});

it('una ventana de códigos en 0 no la achica a un minuto: vale la de fábrica', function () {
    Notification::fake();
    config()->set('acceso.mfa.activa', true);
    config()->set('acceso.mfa.mostrar_codigo', false);
    config()->set('acceso.mfa.codigos_por_ventana', 1);
    config()->set('acceso.mfa.ventana_de_codigos_en_minutos', 0);
    $usuario = cuentaDeTopesPublicados();
    $this->actingAs($usuario);

    Livewire::test(VerificarMfa::class)->assertHasNoErrors();

    // El código dura 10 minutos: pasado ese plazo se pide otro. Con la
    // ventana en 0 —un minuto— el tope ya se habría liberado; con la de
    // fábrica (30) sigue cerrado.
    $this->travel(VerificarMfa::minutosDeVigencia() + 1)->minutes();

    Livewire::test(VerificarMfa::class)->assertHasErrors(['code']);

    Notification::assertSentToTimes($usuario, CodigoDeAcceso::class, 1);
});
```

Rojo esperado sin el arreglo (comprobado): «1 is identical to 3», «1 is identical to 5» y dos «false is true».

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo './vendor/bin/pest tests/Filament/TopesDeConfigPublicadaTest.php'
bash "$S/verificar.sh" topes-seguros 2 './vendor/bin/pest tests/Filament/TopesDeConfigPublicadaTest.php tests/Livewire tests/Candados'
```

Commit: `fix(acceso): el limitador y el tope de códigos no le creen a un 0 de un config publicado`

## Tarea 3

La subida temporal de Livewire conserva su `throttle` y con contador propio; `CableadoTest` resuelve el middleware
como el router.

- `src/MuniAccesoServiceProvider.php:96`, en `protegerLivewire()`, reemplazar la línea de `$subida` por (con un
  comentario que explique el `null` de fábrica y el contador compartido):
  ```php
  $subida = array_map(
      fn (mixed $middleware): mixed => is_string($middleware) && preg_match('/^throttle:\d+,\d+$/', $middleware) === 1
          ? $middleware.',subida-livewire'
          : $middleware,
      (array) (config('livewire.temporary_file_upload.middleware') ?: 'throttle:60,1'),
  );
  ```
  El resto (`config()->set(... [...$subida, 'auth', 'mfa'] ...)` y `FilePreviewController::$middleware`) sin cambios.
  Mismos números; solo se agrega el tercer parámetro (prefijo) a un `throttle:N,M` que no lo trae. Un `throttle` con
  prefijo o con limitador con nombre (`throttle:subidas`) no se toca.
- `tests/CableadoTest.php:73-82`: cambiar `$ruta?->gatherMiddleware()` por el middleware resuelto, con
  `use Illuminate\Auth\Middleware\Authenticate;` y `use Illuminate\Session\Middleware\StartSession;`:
  ```php
  $ruta = Route::getRoutes()->getByName('mfa.verify');

  // Resuelto por el router, como en una petición: `gatherMiddleware()` deja
  // los alias y los grupos sin expandir, así que no vería que «web» trae la
  // sesión ni que «sesion.acotada» apunta de verdad al middleware del paquete.
  $middleware = $ruta === null ? [] : app('router')->gatherRouteMiddleware($ruta);

  expect($ruta?->uri())->toBe('verificar-mfa')
      ->and($middleware)->toContain(StartSession::class)
      ->and($middleware)->toContain(Authenticate::class)
      ->and($middleware)->toContain(AcotarVidaDeSesion::class);
  ```

Test nuevo `tests/Http/SubidaLivewireTest.php` (completo):

```php
<?php

use Livewire\Features\SupportFileUploads\FileUploadConfiguration;
use Muni\Acceso\MuniAccesoServiceProvider;

/**
 * El tope de la subida temporal de archivos de Livewire.
 *
 * El config de fábrica de Livewire trae `middleware => null` y Livewire pone
 * `throttle:60,1` solo si la lista queda vacía. Al agregarle «auth» y «mfa»
 * a un null, la lista dejaba de estar vacía y la subida se quedaba SIN tope.
 * Y un `throttle:N,M` sin prefijo comparte contador con cualquier otra ruta
 * del sistema que use el mismo middleware sin prefijo: la llave es solo la
 * cuenta (o la IP), no la ruta.
 */
function volverACablearLivewire(): void
{
    $proveedor = app()->getProvider(MuniAccesoServiceProvider::class);

    (fn () => $this->protegerLivewire())->call($proveedor);
}

it('con el config de fábrica de Livewire (null), la subida conserva su tope y con un contador propio', function () {
    expect(FileUploadConfiguration::middleware())
        ->toContain('throttle:60,1,subida-livewire')
        ->toContain('auth')
        ->toContain('mfa');
});

it('el tope que declare el sistema se respeta, pero con un contador propio', function () {
    config()->set('livewire.temporary_file_upload.middleware', ['throttle:5,1']);

    volverACablearLivewire();

    expect(FileUploadConfiguration::middleware())
        ->toContain('throttle:5,1,subida-livewire')
        ->not->toContain('throttle:5,1');
});

it('un tope que ya trae prefijo o un limitador con nombre no se toca', function () {
    config()->set('livewire.temporary_file_upload.middleware', ['throttle:5,1,mi-prefijo', 'throttle:subidas']);

    volverACablearLivewire();

    expect(FileUploadConfiguration::middleware())
        ->toContain('throttle:5,1,mi-prefijo')
        ->toContain('throttle:subidas');
});
```

Rojo esperado sin el arreglo (comprobado): los dos primeros casos («array contains 'throttle:60,1,subida-livewire'» y
«… 'throttle:5,1,subida-livewire'»). Agregar a la entrada de `CHANGELOG.md` de la Tarea 1 una línea: la subida
temporal de Livewire vuelve a tener tope (`throttle:60,1,subida-livewire` si el sistema no declara otro).

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 3 --rojo './vendor/bin/pest tests/Http/SubidaLivewireTest.php'
bash "$S/verificar.sh" topes-seguros 3 './vendor/bin/pest tests/Http/SubidaLivewireTest.php tests/CableadoTest.php'
```

Commit: `fix(livewire): la subida temporal recupera su throttle y con contador propio`

## Tarea final

```bash
bash "$S/verificar.sh" topes-seguros final './vendor/bin/pest'
bash "$S/verificar.sh" topes-seguros final './vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash "$S/verificar.sh" topes-seguros final './vendor/bin/pint --test'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

Esperado: Pest 150 passed (131 de línea base + 19 nuevos), PHPStan nivel 8 sin errores, Pint en verde.
`composer test:mariadb` (Docker) no es obligatorio en esta rama (no hay migraciones nuevas), pero sí antes de publicar.

## Fuera de alcance

- **Publicar una versión nueva** del paquete (tag `v0.1.1`/`v0.2.0`, push, release) y **subirla en los sistemas que
  lo usan**. Hoy no hay consumidores: ningún `/home/cesar/Dev/muni/*/composer.json` requiere
  `muni-graneros/laravel-muni-acceso`; la última versión es `v0.1.0`. Cuando un sistema lo adopte, tendrá que traer
  esta versión o una posterior.
- Reescribir los `config/acceso.php` ya publicados en sistemas (no hay ninguno hoy).
- `Acceso::interruptor()` y los interruptores booleanos (ya correctos).
- Los demás topes de `VerificarMfa` que no vienen del entorno (`intentos_de_codigo`, `intentos_por_dia`,
  `fallos_por_codigo`, `minutos_de_vigencia`) y `ventana_segundos` de `intentos` (fijo en 60).
- `src/Candados/CandadosDeAcceso.php` y `FilePreviewController::$middleware`.
- Purgas/comandos de retención (no existen en este repo).
- Push, PR, merge y despliegue.

PLAN_LISTO
