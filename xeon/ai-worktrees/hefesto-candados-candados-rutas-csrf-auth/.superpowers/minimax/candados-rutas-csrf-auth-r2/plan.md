# Plan candados-rutas-csrf-auth — toda ruta con sesión que modifica datos pasa por CSRF, y toda ruta no pública pide autenticación (CAN-W01)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-rutas-csrf-auth`, rama `feature/candados-rutas-csrf-auth` desde
`origin/develop` @ `641ef01`. Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`,
tabla fila 2, carril 1, Anexo C «CAN-W01».

Versión objetivo: candados 0.3.0 (la sube el release, no este carril). El candado nuevo **no entra en
`Candados::todos()`**: hasta medir la adopción, cada sistema lo registra a mano (mismo criterio que
`sinCdnDeFuentesNiIconos` y `ningunResourceSinAutorizacion`).

## Estado al re-sellar (r2, 2-dic)

Este plan es el de `candados-rutas-csrf-auth` (sellado sobre b58239d), re-sellado como `candados-rutas-csrf-auth-r2` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `feature/candados-rutas-csrf-auth-rb` (PR #22):
- 9ef9ac8 security(candados): candado RutasConCsrfYAutenticacion para CSRF y auth por ruta
- 3071b84 security(candados): fachada, adopción, README y CHANGELOG del candado de rutas
El rojo de cada tarea quedó registrado en `candados-rutas-csrf-auth/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Diagnóstico

- El paquete no tiene ningún candado sobre el middleware de las rutas. `grep -rn "PreventRequestForgery\|validateCsrfTokens\|AuthenticatesRequests" src/`
  no da resultados (`src/` en `641ef01`).
- Laravel 13 (vendor 13.45.0, verificado):
  - `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` es la clase base del CSRF;
    `VerifyCsrfToken` y `ValidateCsrfToken` (deprecada) la extienden sin cambios
    (`Foundation/Http/Middleware/VerifyCsrfToken.php:8`, `ValidateCsrfToken.php`).
  - **En tests el CSRF no se verifica**: `PreventRequestForgery::handle()` deja pasar todo si
    `runningUnitTests()` (`PreventRequestForgery.php:97-103`, `:130-133`). Por eso el candado **no puede** probar
    «POST sin token → 419» como proponía el informe: tiene que mirar el middleware resuelto de cada ruta.
  - Exclusiones: `PreventRequestForgery::except()` las guarda en el estático `$neverVerify` (`:261-266`) y
    `getExcludedPaths()` devuelve `$except` de la instancia + `$neverVerify` (`:291-297` aprox.). `allowSameSite()` y
    `useOriginOnly()` fijan estáticos protegidos `$allowSameSite` y `$originOnly` (`:64`, `:71`, `:274-288`).
    `flushState()` los limpia (`:315-320`). `Middleware::validateCsrfTokens(except:)` llama a
    `preventRequestForgery()` (`Foundation/Configuration/Middleware.php:665-688`).
  - `allowSameSite` acepta peticiones `Sec-Fetch-Site: same-site` sin token (`hasValidOrigin()`, `:144-160`): un
    subdominio hermano comprometido puede mutar datos. Es la palanca que hay que justificar.
  - `Router::gatherRouteMiddleware(Route $route)` (`Routing/Router.php:845-848`) devuelve el middleware ya resuelto
    (alias y grupos expandidos, `withoutMiddleware` aplicado), con parámetros tras `:` (p. ej. `SetUpPanel:admin`).
  - Autenticación: `Illuminate\Auth\Middleware\Authenticate` y `Filament\Http\Middleware\Authenticate` (la extiende,
    `vendor/filament/filament/src/Http/Middleware/Authenticate.php:10`) implementan
    `Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests`, igual que
    `Filament\Actions\Http\Middleware\AuthenticateDownload` (`vendor/filament/actions/src/Http/Middleware/AuthenticateDownload.php:13`).
- Rutas reales de la app de prueba (`tests/TestCase.php` + Filament 5.12.4 + Livewire 4), listadas con
  `Router::gatherRouteMiddleware()` el 2026-12-01 (nombre corto de la clase):

  | Métodos | URI | Nombre | ¿Sesión? | ¿Auth? |
  |---|---|---|---|---|
  | GET | `filament/exports/{export}/download` | `filament.exports.download` | sí | `AuthenticateDownload` |
  | GET | `filament/imports/{import}/failed-rows/download` | `filament.imports.failed-rows.download` | sí | `AuthenticateDownload` |
  | GET | `admin/login` | `filament.admin.auth.login` | sí | no (pública del marco) |
  | POST | `admin/logout` | `filament.admin.auth.logout` | sí | `Authenticate` |
  | GET | `admin` | `filament.admin.home` | sí | `Authenticate` |
  | POST | `livewire-<hash>/update` | `default-livewire.update` | sí | no (pública del marco) |
  | POST | `livewire-<hash>/upload-file` | `livewire.upload-file` | sí | no (pública del marco) |
  | GET | `livewire-<hash>/preview-file/{filename}` | `livewire.preview-file` | sí | no (pública del marco) |
  | GET | `livewire-<hash>/*.js`, `*.css`, mapas | sin nombre | **no** | — |
  | GET | `/` | sin nombre | sí | no (la portada) |
  | GET | `ingresar` | `ingresar` | sí | no (acceso fuera del panel) |
  | POST | `ingresar` | `ingresar.post` | sí | no (acceso fuera del panel) |

  Todas las rutas con sesión que mutan (`admin/logout`, `livewire update/upload`, `POST ingresar`) ya llevan
  `PreventRequestForgery` o `VerifyCsrfToken`. Es la línea base que el test «pasa con la app de prueba» fija.
- Los dos defectos reales que el candado tiene que atrapar:
  1. **CSRF quitado a mano** en una ruta del grupo `web`, típico de un webhook (`->withoutMiddleware(VerifyCsrfToken::class)`)
     o de una exclusión `validateCsrfTokens(except: [...])` sin justificar. El arreglo correcto del webhook es
     sacarlo del grupo `web` (sin sesión no hay CSRF que robar) o justificarlo.
  2. **Ruta privada sin `auth`**: una ruta de exportación o de reporte que se registró fuera del grupo autenticado
     (el patrón de IDOR por ruta olvidada).
- La fixture de texto `tests/Fixtures/Cumple/bootstrap/app.php:22` ya declara
  `validateCsrfTokens(except: ['csp-report'])`: es la exclusión real que el test de exclusiones usa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un candado nuevo con la misma forma que los once existentes
  (una clase `final` que extiende `Candado`, con `registrar()` y un método público por comprobación); no hay tres
  variantes intercambiables ni acoplamiento probado que justifique una abstracción nueva.

## Reglas para el constructor (obligatorias)

- Preparación del worktree (una vez, antes de la Tarea 1):
  `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `composer require`: este carril no cambia dependencias. No commitear `composer.lock`
  (no está versionado en develop).
- Los tests de aceptación de abajo se copian **literalmente**. No se cambian, no se renombran, no se borran casos.
  Si uno parece incorrecto (por ejemplo, una versión nueva de Filament o Livewire registra una ruta con sesión que la
  tabla del diagnóstico no tiene), escribir `.superpowers/minimax/candados-rutas-csrf-auth/bloqueo.md` con el motivo
  y la salida literal, y no editar el test.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` (debe fallar) → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` (verde) → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`, `docs(candados): …`), **sin `Co-Authored-By` ni
  atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  prohibido editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree
  (incluida la skill `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo de `src/` y `tests/`.
- No tocar `tests/TestCase.php`, `tests/TestCaseNoCumple.php` ni `tests/Pest.php` (los tocan otros carriles): el
  estado estático que el test cambia se limpia en el propio archivo de test con `afterEach`.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:160-164`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `RutasConCsrfYAutenticacion`

Archivos:
- `src/Candados/RutasConCsrfYAutenticacion.php` (nuevo)
- `tests/Candados/RutasConCsrfYAutenticacionTest.php` (nuevo, el de abajo, literal)

Fixture adicional `tests/Fixtures/App/Http/Middleware/CsrfConMismoSitio.php` (literal):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Candados\Tests\Fixtures\App\Http\Middleware;

use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;

/**
 * Caso real: un sistema extiende el middleware de CSRF y redeclara
 * $allowSameSite = true, con lo que acepta peticiones de un subdominio
 * hermano sin token sin llamar nunca a allowSameSite(). Además excluye una
 * ruta en su propio $except, que getExcludedPaths() devuelve.
 */
final class CsrfConMismoSitio extends PreventRequestForgery
{
    /** @var bool */
    protected static $allowSameSite = true;

    /** @var array<int, string> */
    protected $except = ['__prueba/pasarela'];
}
```

Contrato de la clase (`final class RutasConCsrfYAutenticacion extends Candado`, namespace `Hefesto\Candados\Candados`):

```php
/**
 * @param  array<string, string>  $publicas  patrón (URI o nombre de ruta, con comodín `*` de Str::is) => motivo escrito
 * @param  array<string, string>  $exentasDeCsrf  ruta excluida del CSRF, tal cual la devuelve getExcludedPaths() => motivo
 * @param  string|null  $motivoMismoSitio  por qué el sistema activa PreventRequestForgery::allowSameSite(); null = no se acepta
 */
public function __construct(
    private readonly array $publicas = [],
    private readonly array $exentasDeCsrf = [],
    private readonly ?string $motivoMismoSitio = null,
) {}

public function registrar(): void; // tres it(), uno por método público de abajo, con estos títulos exactos:
// 'toda ruta con sesión que modifica datos pasa por la protección CSRF'
// 'ninguna exclusión de CSRF ni allowSameSite() queda sin motivo escrito'
// 'toda ruta con sesión que no es pública pide autenticación'

public function todaRutaQueModificaDatosPasaPorCsrf(): void;
public function ningunaExclusionDeCsrfSinMotivo(): void;
public function todaRutaNoPublicaPideAutenticacion(): void;
```

Reglas exactas:
1. **Rutas en alcance:** las de `app('router')->getRoutes()->getRoutes()` cuyo middleware resuelto
   (`$router->gatherRouteMiddleware($ruta)`) contiene una cadena que, sin el sufijo `:parámetros`, es
   `Illuminate\Session\Middleware\StartSession` o una subclase (`is_a($clase, StartSession::class, true)`). Las rutas
   sin sesión (assets de Livewire, API con token) quedan fuera: sin cookie de sesión no hay CSRF ni sesión que
   secuestrar. Los elementos no-string del middleware (closures) se ignoran. **En todas las reglas** (1, 3, 4 y 5)
   cada cadena del middleware se compara por su clase, `explode(':', $cadena, 2)[0]`: `Authenticate:web`,
   `ValidateSignature:relative` o `SetUpPanel:admin` cuentan por la clase.
2. **Etiqueta de una ruta** en los mensajes: `«{MÉTODOS} /{uri}»` con `implode('|', $ruta->methods())` y
   `'/'.ltrim($ruta->uri(), '/')` (la portada queda `«GET|HEAD /»`), seguida de ` (ruta {nombre})` o
   ` (ruta sin nombre)`.
3. **CSRF:** una ruta en alcance cuyos métodos incluyen alguno de `POST`, `PUT`, `PATCH`, `DELETE` tiene que tener en
   su middleware resuelto una clase `is_a(..., PreventRequestForgery::class, true)`, **o** coincidir (misma
   comparación que la regla 5: URI o nombre con `Str::is`, patrón normalizado) con una ruta del marco sin CSRF
   (constante privada: `broadcasting/auth` y `broadcasting/user-auth`, motivo «Laravel las registra en `web` sin
   CSRF; el broadcaster autoriza por canal y una página de terceros no puede leer la respuesta») o con una clave de
   `$exentasDeCsrf` con motivo no vacío (así se declara un `withoutMiddleware` justificado). Si no, una línea de
   fallo con la etiqueta. Encabezado del fallo: `hay rutas con sesión que modifican datos sin protección CSRF:` y al final una
   línea que diga que el arreglo es devolverle el middleware o, si es un webhook, registrarlo fuera del grupo `web`
   (sin sesión).
4. **Exclusiones:** se juntan las clases de CSRF distintas que aparecen en las rutas en alcance, más
   `PreventRequestForgery::class`; para cada una, `app($clase)->getExcludedPaths()`; se unen sin repetir. Cada ruta
   excluida tiene que estar como clave exacta en `$exentasDeCsrf` con un motivo que, tras `trim()`, no esté vacío.
   Si no: línea `«{ruta}»: exclusión de CSRF sin motivo`. Además, si el estático protegido
   `$allowSameSite`, leído con `ReflectionProperty` en **cada** clase CSRF reunida (una subclase puede redeclararlo),
   es `true` y `$motivoMismoSitio` es `null`
   o vacío tras `trim()`: línea que contiene `allowSameSite()` y explica que acepta peticiones de un subdominio
   hermano sin token. Todas las líneas en un único `Assert::assertSame([], $fallos, …)`.
5. **Autenticación:** una ruta en alcance pasa si su middleware resuelto tiene una clase que implementa
   `Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests`, o una que es (o extiende)
   `Illuminate\Routing\Middleware\ValidateSignature` (una URL firmada es su propia credencial), o si coincide con
   una pública. Coincide con un patrón si `Str::is($patron, $ruta->uri())` o si tiene nombre y
   `Str::is($patron, $nombre)`. Las públicas son las del marco (constante privada, con el motivo de cada una) **más**
   `$publicas`. **Normalización del patrón:** antes de compararlo con el URI se le quita la barra inicial
   (`ltrim($patron, '/')`), salvo que sea exactamente `'/'`; así `'/ayuda/*'` y `'ayuda/*'` valen lo mismo.

   | Patrón | Motivo (texto libre en español) |
   |---|---|
   | `filament.*.auth.login` | pantalla de acceso del panel |
   | `filament.*.auth.password-reset.request` | pedir el enlace de recuperación |
   | `filament.*.auth.register` | registro, si el panel lo habilita |
   | `*livewire.update` | Livewire autoriza por componente; la ruta es la misma para todos |
   | `livewire.upload-file` | Livewire firma la subida temporal |
   | `livewire.preview-file` | Livewire firma la vista previa |
   | `broadcasting/auth`, `broadcasting/user-auth` | el broadcaster autoriza por canal dentro del controlador |
   | `sanctum.csrf-cookie` | solo entrega la cookie XSRF (nombre de la ruta de Sanctum; si el sistema no tiene Sanctum, no coincide con nada) |

   Una pública de `$publicas` con motivo vacío tras `trim()` es un fallo (`«{patrón}»: ruta pública sin motivo`),
   aunque la ruta coincida. Gramática de `$publicas`: una ruta exacta (URI o nombre, sin `*`) o un prefijo sin `*`
   seguido de `/*` o `.*` al final (`ayuda/*`, `portal.*`). Cualquier otro uso de `*` (`*`, `**`, `/*`, `*/*`,
   `*.login`, `a/*/b`) es un fallo `«{patrón}»: patrón público demasiado amplio` y no exime nada. (Las públicas del
   marco de la constante privada no pasan por esta gramática.) Encabezado del fallo de auth: `hay rutas con sesión que no piden autenticación ni están
   declaradas públicas:`, una línea por ruta con su etiqueta, y al final cómo arreglarlo (middleware `auth` o
   declararla en `publicas:` con su motivo).
6. Los textos fijos de los mensajes (encabezados y consejos) no nombran rutas concretas: ni `ingresar`, ni
   `livewire`, ni `filament.`. Los tests comprueban por subcadena que esas rutas NO aparecen cuando no fallan.
7. Docblock de la clase en español, como los vecinos: qué regla protege, por qué no se prueba con un POST sin token
   (el `runningUnitTests()` de Laravel), por qué solo las rutas con sesión, y el vector (CSRF por ruta olvidada,
   acceso sin sesión a una ruta privada). Debe decir también que los paneles de Horizon, Pulse o Telescope (que
   autorizan con un Gate y no con `AuthenticatesRequests`) se declaran en `publicas:` con su motivo (p. ej. «Gate
   viewHorizon»), y que las rutas `api` con Sanctum stateful quedan fuera (la sesión la abre
   `EnsureFrontendRequestsAreStateful` por dentro y no aparece `StartSession`). Y que el candado **registra** las
   excepciones con su motivo pero no prueba que sean seguras: un webhook exento de CSRF necesita en el sistema su
   propio test que rechace una firma ausente o inválida; una ruta `signed` se acepta como credencial sin exigir
   caducidad; y la autorización por recurso (IDOR) no la ve.

Test de aceptación (`tests/Candados/RutasConCsrfYAutenticacionTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\RutasConCsrfYAutenticacion;
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CsrfConMismoSitio;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Route;
use PHPUnit\Framework\AssertionFailedError;

/*
 * Corre sobre la app de prueba que CUMPLE (tests/TestCase.php): portada, acceso
 * fuera del panel, el panel «admin» de Filament y las rutas de Livewire. Las
 * rutas «__prueba/*» reproducen los dos defectos reales que el candado busca.
 */

afterEach(function (): void {
    // Estado estático del middleware: sin esto se arrastra a otras pruebas.
    PreventRequestForgery::flushState();
});

$publicasDeLaApp = [
    '/' => 'la portada pública',
    'ingresar' => 'el acceso fuera del panel (GET y POST)',
];

// --- La línea base ----------------------------------------------------------

it('pasa con la app de prueba cuando la portada y el acceso están declarados públicos', function () use ($publicasDeLaApp): void {
    $candado = new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp);

    $candado->todaRutaQueModificaDatosPasaPorCsrf();
    $candado->ningunaExclusionDeCsrfSinMotivo();
    $candado->todaRutaNoPublicaPideAutenticacion();
});

it('sin declararlas, detecta la portada y el acceso como rutas sin autenticación', function (): void {
    try {
        (new RutasConCsrfYAutenticacion)->todaRutaNoPublicaPideAutenticacion();
        test()->fail('el candado no detectó las rutas públicas sin declarar');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«GET|HEAD /»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«GET|HEAD /ingresar» (ruta ingresar)'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«POST /ingresar» (ruta ingresar.post)'))->toBeTrue($mensaje);
        // Las del marco y las autenticadas no aparecen: sin falsos positivos.
        expect(str_contains($mensaje, 'filament.admin.auth.login'))->toBeFalse($mensaje);
        expect(str_contains($mensaje, 'filament.admin.home'))->toBeFalse($mensaje);
        expect(str_contains($mensaje, 'filament.exports.download'))->toBeFalse($mensaje);
        expect(str_contains($mensaje, 'livewire'))->toBeFalse($mensaje);
    }
});

// --- Defecto real 1: CSRF quitado a mano -----------------------------------

it('detecta una ruta con sesión que modifica datos y a la que le quitaron el CSRF', function () use ($publicasDeLaApp): void {
    // El webhook de pagos metido en el grupo web con el CSRF quitado: así llega
    // al código un POST que cualquier página de terceros puede disparar con la
    // sesión de quien lo visite.
    Route::middleware('web')
        ->post('/__prueba/webhook-pagos', fn (): string => 'ok')
        ->withoutMiddleware(VerifyCsrfToken::class)
        ->withoutMiddleware(PreventRequestForgery::class)
        ->name('prueba.webhook');

    try {
        (new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp + [
            '__prueba/webhook-pagos' => 'lo llama la pasarela de pagos',
        ]))->todaRutaQueModificaDatosPasaPorCsrf();
        test()->fail('el candado no detectó la ruta sin CSRF');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«POST /__prueba/webhook-pagos» (ruta prueba.webhook)'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'CSRF'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'ingresar'))->toBeFalse($mensaje);
    }
});

it('no mira las rutas sin sesión: un webhook fuera del grupo web es el arreglo correcto', function () use ($publicasDeLaApp): void {
    Route::post('/__prueba/api/webhook-pagos', fn (): string => 'ok');

    $candado = new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp);

    $candado->todaRutaQueModificaDatosPasaPorCsrf();
    $candado->todaRutaNoPublicaPideAutenticacion();
});

// --- Defecto real 2: ruta privada sin auth ---------------------------------

it('detecta una ruta privada registrada fuera del grupo autenticado', function () use ($publicasDeLaApp): void {
    Route::middleware('web')
        ->get('/__prueba/reportes/exportar', fn (): string => 'csv con datos de vecinos')
        ->name('prueba.reportes.exportar');

    try {
        (new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp))->todaRutaNoPublicaPideAutenticacion();
        test()->fail('el candado no detectó la ruta privada sin autenticación');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«GET|HEAD /__prueba/reportes/exportar» (ruta prueba.reportes.exportar)'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'publicas:'))->toBeTrue($mensaje);
    }
});

it('pasa con una ruta privada que pide auth y con una URL firmada', function () use ($publicasDeLaApp): void {
    Route::middleware(['web', 'auth'])->get('/__prueba/mis-datos', fn (): string => 'ok');
    Route::middleware(['web', 'auth:web'])->get('/__prueba/mis-datos-con-guard', fn (): string => 'ok');
    Route::middleware(['web', 'signed'])->get('/__prueba/descarga-firmada', fn (): string => 'ok');
    Route::middleware(['web', 'signed:relative'])->get('/__prueba/descarga-firmada-relativa', fn (): string => 'ok');

    (new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp))->todaRutaNoPublicaPideAutenticacion();
});

it('acepta un patrón con comodín en publicas, por URI o por nombre', function (): void {
    Route::middleware('web')->get('/__prueba/ayuda/preguntas', fn (): string => 'ok');
    Route::middleware('web')->get('/__prueba/ayuda/contacto', fn (): string => 'ok')->name('ayuda.contacto');

    (new RutasConCsrfYAutenticacion(publicas: [
        '/' => 'la portada pública',
        'ingresar' => 'el acceso fuera del panel',
        '/__prueba/ayuda/preguntas' => 'página informativa, escrita con barra inicial',
        'ayuda.*' => 'formularios públicos de ayuda',
    ]))->todaRutaNoPublicaPideAutenticacion();
});

it('rechaza un patrón público que abarca todas las rutas', function () use ($publicasDeLaApp): void {
    Route::middleware('web')->get('/__prueba/reportes/exportar', fn (): string => 'ok');

    expect(fn () => (new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp + [
        '*' => 'todo es público',
    ]))->todaRutaNoPublicaPideAutenticacion())
        ->toThrow(AssertionFailedError::class, '«*»: patrón público demasiado amplio');

    expect(fn () => (new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp + [
        '*/*' => 'todo lo anidado es público',
    ]))->todaRutaNoPublicaPideAutenticacion())
        ->toThrow(AssertionFailedError::class, '«*/*»: patrón público demasiado amplio');
});

it('rechaza una ruta pública declarada sin motivo', function (): void {
    expect(fn () => (new RutasConCsrfYAutenticacion(publicas: [
        '/' => '   ',
        'ingresar' => 'el acceso fuera del panel',
    ]))->todaRutaNoPublicaPideAutenticacion())
        ->toThrow(AssertionFailedError::class, '«/»: ruta pública sin motivo');
});

it('acepta las rutas de broadcasting que Laravel registra en web sin CSRF', function () use ($publicasDeLaApp): void {
    Broadcast::routes();
    Broadcast::userRoutes();

    $candado = new RutasConCsrfYAutenticacion(publicas: $publicasDeLaApp);

    $candado->todaRutaQueModificaDatosPasaPorCsrf();
    $candado->todaRutaNoPublicaPideAutenticacion();
});

it('acepta un withoutMiddleware justificado en exentasDeCsrf', function () use ($publicasDeLaApp): void {
    Route::middleware('web')
        ->post('/__prueba/webhook-pagos', fn (): string => 'ok')
        ->withoutMiddleware(PreventRequestForgery::class)
        ->name('prueba.webhook');

    (new RutasConCsrfYAutenticacion(
        publicas: $publicasDeLaApp + ['__prueba/webhook-pagos' => 'lo llama la pasarela de pagos'],
        exentasDeCsrf: ['prueba.webhook' => 'la pasarela firma el cuerpo con HMAC y se verifica en el controlador'],
    ))->todaRutaQueModificaDatosPasaPorCsrf();
});

// --- Exclusiones y allowSameSite -------------------------------------------

it('detecta una exclusión de CSRF sin motivo, la de csp-report del bootstrap real', function (): void {
    // Simula la exclusión de tests/Fixtures/Cumple/bootstrap/app.php (validateCsrfTokens(except: ['csp-report'])):
    // ese bootstrap no lo arranca Testbench, por eso se fija con except().
    PreventRequestForgery::except(['csp-report']);

    expect(fn () => (new RutasConCsrfYAutenticacion)->ningunaExclusionDeCsrfSinMotivo())
        ->toThrow(AssertionFailedError::class, '«csp-report»: exclusión de CSRF sin motivo');
});

it('pasa cuando la exclusión de CSRF trae su motivo', function (): void {
    PreventRequestForgery::except(['csp-report']);

    (new RutasConCsrfYAutenticacion(exentasDeCsrf: [
        'csp-report' => 'el navegador envía los informes de CSP sin token',
    ]))->ningunaExclusionDeCsrfSinMotivo();
});

it('rechaza una exclusión de CSRF con motivo vacío', function (): void {
    PreventRequestForgery::except(['csp-report']);

    expect(fn () => (new RutasConCsrfYAutenticacion(exentasDeCsrf: ['csp-report' => '']))->ningunaExclusionDeCsrfSinMotivo())
        ->toThrow(AssertionFailedError::class, '«csp-report»: exclusión de CSRF sin motivo');
});

it('lee allowSameSite en una subclase CSRF propia que lo redeclara', function (): void {
    Route::middleware(['web', CsrfConMismoSitio::class])->post('/__prueba/formulario-propio', fn (): string => 'ok');

    expect(fn () => (new RutasConCsrfYAutenticacion)->ningunaExclusionDeCsrfSinMotivo())
        ->toThrow(AssertionFailedError::class, 'allowSameSite()');

    expect(fn () => (new RutasConCsrfYAutenticacion)->ningunaExclusionDeCsrfSinMotivo())
        ->toThrow(AssertionFailedError::class, '«__prueba/pasarela»: exclusión de CSRF sin motivo');

    (new RutasConCsrfYAutenticacion(
        exentasDeCsrf: ['__prueba/pasarela' => 'la pasarela firma el cuerpo'],
        motivoMismoSitio: 'portal y panel propios en subdominios hermanos',
    ))->ningunaExclusionDeCsrfSinMotivo();
});

it('detecta allowSameSite() sin motivo y lo acepta con motivo', function (): void {
    PreventRequestForgery::allowSameSite();

    expect(fn () => (new RutasConCsrfYAutenticacion)->ningunaExclusionDeCsrfSinMotivo())
        ->toThrow(AssertionFailedError::class, 'allowSameSite()');

    (new RutasConCsrfYAutenticacion(motivoMismoSitio: 'el portal y el panel comparten dominio y ambos son propios'))
        ->ningunaExclusionDeCsrfSinMotivo();
});
```

Verificación:
- Rojo (test escrito, sin la clase):
  `bash $S/verificar.sh candados-rutas-csrf-auth-r2 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/RutasConCsrfYAutenticacionTest.php'`
- Verde: `bash $S/verificar.sh candados-rutas-csrf-auth-r2 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/RutasConCsrfYAutenticacionTest.php'`
  → 16 passed.

Criterios de aceptación: el archivo pasa entero; el webhook sin CSRF, la exportación sin auth, la exclusión
`csp-report` sin motivo, la pública sin motivo y `allowSameSite()` sin motivo quedan en rojo; la app de prueba con sus
dos públicas declaradas, la ruta con `auth`, la firmada, la ruta sin sesión y los comodines quedan en verde.

## Tarea 2 — Fachada, adopción, README y CHANGELOG

Archivos:
- `src/Candados.php` (modificar: método nuevo, **fuera** de `todos()`)
- `tests/Adopcion/RutasConCsrfYAutenticacionTest.php` (nuevo, literal)
- `README.md` (una fila en «Qué vigila cada candado»)
- `CHANGELOG.md` (`## [Sin publicar]` → `### Seguridad`, una viñeta)

Método en la fachada, con docblock como el de `sinCdnDeFuentesNiIconos` (incluido el párrafo «**No está en `todos()`
todavía, a propósito.**» con el motivo: no hay medición de cuántos sistemas declaran hoy sus rutas públicas):

```php
/**
 * @param  array<string, string>  $publicas
 * @param  array<string, string>  $exentasDeCsrf
 */
public static function rutasConCsrfYAutenticacion(
    array $publicas = [],
    array $exentasDeCsrf = [],
    ?string $motivoMismoSitio = null,
): void {
    (new RutasConCsrfYAutenticacion($publicas, $exentasDeCsrf, $motivoMismoSitio))->registrar();
}
```

Test de adopción (`tests/Adopcion/RutasConCsrfYAutenticacionTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;

/*
 * La adopción tal cual la escribe un sistema: una llamada con sus rutas
 * públicas. Sobre la app que CUMPLE, los tres tests que registra quedan verdes.
 */
Candados::rutasConCsrfYAutenticacion(publicas: [
    '/' => 'la portada pública',
    'ingresar' => 'el acceso fuera del panel (GET y POST)',
]);
```

README: fila `| \`rutasConCsrfYAutenticacion\` | Toda ruta con sesión que modifica datos pasa por CSRF; toda ruta con sesión pide \`auth\` (o URL firmada) salvo las públicas declaradas con motivo; ninguna exclusión de CSRF ni \`allowSameSite()\` sin motivo. Fuera de \`todos()\`. |`

CHANGELOG: viñeta que diga qué detecta, que no entra en `todos()` y que mira el middleware resuelto porque Laravel no
verifica el CSRF en tests.

Verificación:
- `bash $S/verificar.sh candados-rutas-csrf-auth-r2 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion'`
  → todo verde (incluye `TodosTest`, que no cambia).

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y «Pest + PHPStan + Pint + audit (8.5)»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #22 en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh candados-rutas-csrf-auth-r2 final 'gh pr checks 22 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 22 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 22 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos):
```bash
bash $S/verificar.sh candados-rutas-csrf-auth-r2 final './vendor/bin/pint --test'
bash $S/verificar.sh candados-rutas-csrf-auth-r2 final 'composer audit'
bash $S/verificar.sh candados-rutas-csrf-auth-r2 final '~/bin/carga-segura candados-rutas-csrf-auth-r2-rtf -- red-team-fuzzer .'
bash $S/verificar.sh candados-rutas-csrf-auth-r2 final '~/bin/carga-segura candados-rutas-csrf-auth-r2-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Dependencias y choques con otros carriles

- **Sin dependencia de código** con `candados-h01-h03` ni `candados-h04-h08`: no toca ninguno de sus archivos
  (`NingunResourceSinAutorizacion`, `SeedersSinCredencialesEnProduccion`, `NadieEmiteCookieDeRecordar`,
  `ProxiesDeConfianza`, `ErroresNoSalenDelPais`, `HigieneDeLaEtapaDeAssets`, `PwaSinRestosDelScaffold`,
  `CookieDeRecordarInerte`).
- Archivos compartidos con todos los carriles de candados: `src/Candados.php`, `README.md`, `CHANGELOG.md`. Choques
  solo textuales (métodos y viñetas añadidas): se resuelven con rebase sobre develop conservando ambas partes.
- `candados-throttle-config-prod` (CAN-W02, después de H-04) reutilizará el recorrido de rutas de este candado:
  conviene que se fusione después de este.

## Crítica del plan (registro)

- 2026-12-01, Opus en subagente de solo lectura (antes de que Copilot fuera el crítico designado; vale según dev-8a):
  6 objeciones, todas incorporadas: middleware con parámetros (`auth:web`, `signed:relative`) comparado por clase;
  rutas de broadcasting del marco sin CSRF (constante + test); `withoutMiddleware` justificable en `exentasDeCsrf`
  (test); `sanctum.csrf-cookie` en las públicas del marco y Horizon/Pulse/Telescope documentados; patrón con barra
  inicial normalizado (test 7 cambiado); `allowSameSite` leído en cada clase CSRF; Sanctum stateful fuera de alcance.
- 2026-12-01, Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1: 6 objeciones. Incorporadas: patrón público
  global rechazado (test), subclase CSRF con `$allowSameSite` redeclarado (fixture y test), comentario del test de
  `csp-report` aclarado. Rechazadas con motivo, y documentadas en el docblock: exigir caducidad a `signed` y probar el
  HMAC del webhook (el candado registra decisiones escritas, no audita su implementación; eso es del test del
  sistema); IDOR ya estaba fuera de alcance.
- Ronda 2 de Copilot: 4 objeciones. Incorporadas: gramática cerrada de `$publicas` (test con `*/*`) y `$except` de una
  subclase CSRF (fixture y test). Rechazadas: aserciones sobre el registro de las rutas de broadcasting (es código de
  Laravel; si dejan de existir, el candado no tiene nada que eximir y sigue correcto) y definir `$S` (skill).
- Sellado con `ARQ_CRITICA_PLAN=0`: la crítica automática de la skill (DeepSeek) se omite porque la crítica de zona
  sensible ya la hicieron Opus y Copilot (dos rondas), registradas arriba, según la regla de dev-8a.

## Fuera de alcance

- Throttle en rutas públicas y de autenticación (CAN-W02, carril 6, después de H-04).
- `useOriginOnly()`: es el modo que Laravel recomienda; no se exige ni se prohíbe.
- Rutas sin sesión (API con token, Sanctum stateless) y rutas `api` con Sanctum stateful (la sesión la abre
  `EnsureFrontendRequestsAreStateful` por dentro): su autenticación es otra regla.
- Verificar por comportamiento que la policy de cada ruta autoriza (IDOR dentro de una ruta autenticada).
- Meter el candado en `Candados::todos()` (decisión de adopción, CAN-W19, la toma César).
- El gemelo municipal `laravel-muni-candados` (otra entidad: no se toca desde aquí).
- Subir versión, tag y release (los tags son de César).

PLAN_LISTO
