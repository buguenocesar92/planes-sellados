# Plan sitios-cotizador-emitir: POST /api/sitios/cotizaciones (Turnstile, origen, límites, demo con 202, correo y aviso) y purga a 90 días

> **Parte 2 de 4 de `sitios-cotizador`** (partido el 11-dic por decisión de César tras la ronda 6 de crítica
> del plan entero; el original queda como referencia en `.superpowers/minimax/sitios-cotizador/cuerpo.md`, no se
> construye). Orden: `sitios-cotizador-motor` → `sitios-cotizador-emitir` → `sitios-cotizador-aceptar` →
> `sitios-cotizador-islas`. Las correcciones de la ronda 6 (`sitios-cotizador/objeciones-ronda6.md`) que tocan
> esta parte ya están en el texto de las tareas.

## Diagnóstico

- **Depende de `sitios-astro-scaffold`, `sitios-catalogo-y-paginas`, `sitios-contacto-seguro` y
  `sitios-cotizador-motor` construidos.** Antes de la Tarea 1, comprobar que existen
  `filament-admin/config/sitios.php`, `filament-admin/app/Sitios/Catalogo/Catalogo.php` (con `validezDias()` y
  `terminosVersion()`), `filament-admin/app/Sitios/Cotizador/{Cotizador,CodigoDeCotizacion,TokenDeAcceso,Montos}.php`,
  `filament-admin/app/Models/SitiosCotizacion{,Evento}.php`, `filament-admin/app/Antibots/TurnstileVerifier.php`,
  `filament-admin/app/Http/Middleware/OrigenSitios.php`,
  `filament-admin/app/Sitios/Contacto/{Huellas,IpCliente,ClavesFaltantes}.php`, `filament-admin/app/Avisos/Telegram.php`
  y `docs/CONTRATO-SITIOS.md`. Si falta uno, `bloqueo.md` con la lista y parar. Esta parte no toca `astro-sitios`.
- Contexto heredado del plan completo:
- APIs que este plan usa tal como las dejan esos planes: `Huellas` es inyectable con métodos de **instancia**
  `ip(string $clave)` y `correo(string $email)` y lanza `App\Sitios\Contacto\ClavesFaltantes`;
  `IpCliente::real($request)` (IP del visitante detrás de `cloudflared`, para Turnstile) e
  `IpCliente::clave($request)` (IPv6 agrupada por /64, para hashes y limitadores); `$request->ip()` **no** se usa
  (detrás del túnel sería la de `cloudflared` para todos). Los limitadores llevan una clave distinta por límite
  (`ThrottleRequests` suma un intento por cada `Limit` con la misma clave). `Catalogo::aprobado()` = JSON **y**
  `config('sitios.precios_aprobados')`. En `astro-sitios`: `precioAprobado()`, `aprobadoEnCatalogo()`,
  `marcaPrecio()`, `precioTexto()`, `plazoTexto()`, `clp()`, `servicioPorSlug()` (de `catalogo.ts`),
  `formularioDisponible()` y `MENSAJES` (de `formularioContacto.ts`), `<CanalesDirectos />`; `Base.astro` acepta
  `indexable?: boolean` (falso → `<meta name="robots" content="noindex">` y sin canónica), y `seo.dist.ts` exige
  que toda página indexable esté en `rutasPublicas()`: por eso `/cotizar/` y `/cotizacion/` salen con
  `indexable={false}` (no son contenido para buscadores; `robots.txt` ya excluye `/cotizacion`). Los tests que
  leen `dist/` se llaman `*.dist.ts` y corren con `npm run test:dist`. La CSP se genera en `dist/_headers` con
  `scripts/csp.mjs` (no hay `public/_headers`).
- `filament-admin` corre Larastan nivel 8 (`phpstan.neon`): `config()` devuelve `mixed`, así que todo acceso usa
  `config()->string(…)`, `config()->integer(…)` o `config()->array(…)`; prohibidos `@phpstan-ignore` e
  `ignoreErrors`.
- Hoy la API pública de `filament-admin` es `filament-admin/routes/api.php:17-25` (waitlist y FAQ), sin sesión
  ni CSRF; el único limitador es `waitlist` (`filament-admin/app/Providers/AppServiceProvider.php:41-48`, clave =
  hash de la IP). La API responde JSON en error porque `filament-admin/bootstrap/app.php` fuerza
  `shouldRenderJsonWhen(api/*)`. No hay `config/cors.php`: rigen los valores por omisión del framework
  (`paths: ['api/*']`, orígenes y cabeceras `*`, sin credenciales), así que la preflight de la cabecera
  `X-Cotizacion-Token` se contesta sola; la defensa CSRF es `OrigenSitios`.
- `filament-admin/tests/Pest.php:20-22` aplica `TestCase` y `RefreshDatabase` a `tests/Feature`; `phpunit.xml`
  usa SQLite `:memory:`, `QUEUE_CONNECTION=sync`, `MAIL_MAILER=array` y `CACHE_STORE=array`. **Pest carga todos
  los archivos en el mismo proceso: dos funciones globales con el mismo nombre rompen la suite**
  (`sitios-catalogo-y-paginas` define `catalogoTemporal()`; `sitios-contacto-seguro` define
  `datosContactoSitios()`, `enviarContactoSitios()` y `peticionSitios()`). Este plan usa nombres prefijados y
  distintos por archivo.
- Reglas del motor: spec §6.2 (reglas 1–8, código `NS-AAMM-XXXXXX`), §6.3 (aceptación y retracto), §7 (modelo),
  §9 (vectores: manipulación de precio, IDOR, fuerza bruta), §10 (portafolio, Ley 19.496 art. 3 bis), §13 (copy).
  Catálogo: `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json` (`aprobado_por_cesar: false`,
  `validez_dias: 15`, `terminos_version: "sitios-v1"`; opciones `cantidad|si_no|lista`; `revision_si` mezcla
  expresiones `"<code> > <max>"` con banderas declarables como `"courier"`).
- Números de control (calculados con `round(total / 1.19)`, verificados contra la tabla de la spec §8.1):
  ticket de ejemplo Landing + 2 secciones adicionales + redacción = 79.990 + 29.980 + 19.990 = **129.960** =
  neto **109.210** + IVA **20.750**; MVP 490.000 en modo `mitad` → anticipo **245.000**.
- **Divergencias con la spec, decididas aquí:**
  - Nombres de tabla: el encargo pide `sitios_cotizaciones` y `sitios_cotizacion_eventos` (la spec §7 decía
    `sitios_quotes`/`sitios_quote_events`). Las columnas siguen la spec §7.
  - La demo (spec §6.7) es una cotización del servicio `demo` y la construye **este** plan (así lo deja
    `sitios-contacto-seguro`, cuyo formulario ya no acepta `tipo=demo`): `sin_pago`, sin precio ni anticipo, sin
    exigir portafolio ni aprobación de precios (no muestra montos), con la plantilla elegida y tope de 1 por
    correo (índice ciego) cada 30 días.
  - La URL pública del sitio para el enlace del correo es la constante `config('sitios.sitio_url')` =
    `https://sitios.next-ia.cl` (spec, encabezado), sin variable de entorno nueva: el `ConfiguracionTest` del
    scaffold cuenta las variables `SITIOS_*` y una URL pública no es un secreto ni cambia por entorno.
  - El texto legal de la exclusión del retracto es `[PENDIENTE CÉSAR: …]`; el servidor registra la constancia
    (casilla obligatoria, fecha y versión), no redacta texto legal.
  - El cobro (`/pagar`) y el estado `pago_pendiente` son de `sitios-pago-flow`. El recurso Filament para la
    revisión manual es un slug futuro: mientras tanto César recibe el aviso por Telegram.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el cotizador es una función pura sobre los datos del
  catálogo; las dos variantes de cálculo (`pagos_online` y `dominio`) son dos ramas explícitas y probadas, y un
  Strategy por servicio repartiría en 11 clases reglas que hoy caben en una y se leen juntas. La persistencia
  usa modelos Eloquent y trabajos en cola corrientes.

## Tarea 1: `POST /api/sitios/cotizaciones` (Turnstile, origen, throttle, demo, correo y aviso en cola)

**Archivos:**

- `filament-admin/config/sitios.php`: agregar **una** clave al final del arreglo, constante y sin variable de
  entorno: `'sitio_url' => 'https://sitios.next-ia.cl',`.
- `filament-admin/app/Http/Requests/Sitios/CotizacionRequest.php`: `authorize()` → `true`; `servicio`
  `required|string|max:40`; `opciones` `nullable|array`; `revision` `nullable|array|max:10`; `revision.*`
  `string|max:60`; `plantilla` `required_if:servicio,demo|nullable|string|regex:/^[a-z0-9-]{1,60}$/` (mensaje de `required_if`: «Elige una plantilla para tu demo.») más un cierre que falla («Esa
  plantilla no existe.») si el valor no está entre los `plantillas[].id` de `filament-admin/resources/catalog/plantillas.json` (solo se
  guarda si el servicio es `demo`); `nombre` `required|string|max:120`; `email` `required|email:rfc|max:190`; `telefono`
  `nullable|string|max:30|regex:/^[0-9 +()-]+$/`; `negocio` `nullable|string|max:120`; `acepta_privacidad`
  `accepted`; `acepta_portafolio` `boolean`; `sitio_web` (trampa) `nullable|string|max:500`;
  `cf-turnstile-response` `required|string|max:2048`. `messages()` devuelve exactamente estas claves con el copy
  de la spec §13: `nombre.required` → «Escribe tu nombre.»; `email.required` y `email.email` → «Ese correo no
  parece válido: revisa que tenga @ y un dominio.»; `acepta_privacidad.accepted` → «Marca la casilla de privacidad
  para continuar.»; `plantilla.required_if` → «Elige una plantilla para tu demo.». Cualquier otra clave del cuerpo (`total`, `lineas`, `precio`…) se ignora: el controlador usa
  solo `$request->validated()`.
- `filament-admin/resources/catalog/plantillas.json` (nuevo): copia **byte a byte** de
  `docs/superpowers/specs/assets-sitios/plantillas.json` (la misma fuente que copia `sitios-plantillas` al sitio);
  el servidor solo lee los `id`.
- `filament-admin/app/Jobs/Sitios/AvisarCotizacion.php`: `final class … implements ShouldQueue` (`Dispatchable,
  InteractsWithQueue, Queueable`); constructor `(public readonly string $codigo, public readonly string $servicio, public readonly string $evento, public readonly ?int $total, public readonly ?string $motivo)`;
  `handle(\App\Avisos\Telegram $t)` (cliente único de `sitios-contacto-seguro`) envía exactamente una de estas plantillas (spec §6.5), sin datos personales:
  - `emitida`: `Nueva cotización {codigo}: {servicio} (emitida, {Montos::clp(total)})`
  - `revision`: `Revisión pedida {codigo}: {servicio} (motivo: {motivo})`
  - `aceptada`: `Cotización aceptada {codigo}: {servicio}`
  - `demo`: `Demo pedida {codigo}: plantilla {plantilla}` (el `template_id` no es dato personal; dice qué
    construir). El constructor gana un sexto parámetro opcional `public readonly ?string $plantilla = null`; la
    demo despacha `AvisarCotizacion($code, $res->nombreServicio, 'demo', null, null, $templateId)` (el segundo
    argumento es SIEMPRE el nombre del servicio, nunca el campo `nombre` de la persona: no va PII a Telegram).
- `filament-admin/app/Mail/Sitios/CotizacionEmitida.php`: `Mailable` con
  `public function __construct(public string $codigo, public string $servicio, public string $enlace)`; `envelope()`
  con asunto `Tu cotización {codigo} de Next-IA Sitios`; `content()` con la vista de texto
  `filament-admin/resources/views/mail/sitios/cotizacion.blade.php` (el enlace y la línea «Guarda este enlace: es
  la llave de tu cotización.»); `attachments()` → `[]`.
- `filament-admin/app/Jobs/Sitios/EnviarCotizacionPorCorreo.php`: `implements ShouldQueue, ShouldBeEncrypted` (el
  token viaja cifrado en la cola); `use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;`; constructor
  `(public readonly int $cotizacionId, public readonly string $token)`; `handle()`:
  `$c = SitiosCotizacion::find($this->cotizacionId)`; si es `null` o `contact_email === null` → `return`;
  `$s = app(Catalogo::class)->servicio($c->service_code); $nombre = is_string($s['nombre'] ?? null) ? $s['nombre'] : $c->service_code;`
  y `Mail::to($c->contact_email)->send(new CotizacionEmitida($c->code, $nombre, config()->string('sitios.sitio_url').'/cotizacion/#'.$c->code.'.'.$this->token))`.
- `filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php`, método
  `store(CotizacionRequest $r, TurnstileVerifier $turnstile, Huellas $huellas, Cotizador $cotizador, Catalogo $catalogo)`:
  1. `sitio_web` lleno → `202 {"data":{"recibido":true}}` sin guardar ni despachar.
  2. `$ipHash = $huellas->ip(IpCliente::clave($r))`, `$emailIndex = $huellas->correo($email)`; `ClavesFaltantes` →
     `503 {"message":"El cotizador no está disponible."}`.
  3. `$turnstile->verificar($token, IpCliente::real($r), 'cotizar')` falso → `422` en `cf-turnstile-response` con
     «No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.»
  3b. Límite global **después** de Turnstile (como `sitios-contacto-seguro`: en el middleware, cualquiera con
     `curl` lo agotaría con basura): si `RateLimiter::tooManyAttempts('sitios-cotizar:global', 200)` →
     `429 {"message":"Too Many Attempts."}` sin guardar; si no, `RateLimiter::hit('sitios-cotizar:global', 3600)`.
  4. `$res = $cotizador->calcular(servicio, opciones ?? [], revision ?? [], (bool) acepta_portafolio)`;
     `PreciosEnRevision` → `409 {"message":"Precios en revisión."}`; `EntradaInvalida` →
     `ValidationException::withMessages([$e->campo => $e->getMessage()])` (422).
  4b. Tope por correo (que nadie use el formulario para inundar un buzón ajeno), **después** de `calcular` (los 409
     y 422 no gastan cupo) y solo en servicios que no son la demo (la demo tiene su propio control, paso 5):
     `$correoPermitido = ! RateLimiter::tooManyAttempts('sitios-cotizar:correo:'.$emailIndex, 3)`; si es `true`,
     `RateLimiter::hit('sitios-cotizar:correo:'.$emailIndex, 3600)`. Con el tope superado la cotización **se guarda
     y se responde normal** (la URL vuelve a quien envía, no hay nada que ocultar); lo único que cambia es que no se
     despacha `EnviarCotizacionPorCorreo` (paso 7). El aviso a Telegram sí se despacha.
  5. Demo (`modoPago = sin_pago`) — **decisión de César (11-dic, ronda 6 obj. 2): la demo responde SIEMPRE
     `202 {"data":{"recibido":true}}`, sin `codigo` ni `url`**, en el pedido nuevo, en el repetido y cuando el lock
     no se obtiene. El enlace con el token viaja **solo por correo**, así quien envía el formulario no puede saber si
     ese correo ya pidió una demo (spec §6.7) ni ver el enlace de una demo pedida a nombre de un correo ajeno.
     Si existe una cotización del mismo `service_code` con el mismo `email_index` y
     `created_at >= now()->subDays(30)`: responde el `202` y **no** guarda, **no** manda correo y **no** avisa.
     La comprobación y la inserción de la demo (pasos 5 a 7) van dentro de
     `Cache::lock('sitios-demo:'.$emailIndex, 10)->block(3, fn () => …)`; si el lock no se obtiene
     (`LockTimeoutException`), responde el mismo `202` sin guardar (dos POST simultáneos no crean dos demos).
     Una demo nueva se guarda (paso 6), despacha el correo y el aviso (paso 7) y responde el `202`.
  6. En una transacción: `$codigo = app(CodigoDeCotizacion::class)->nuevo(now())`, `TokenDeAcceso::nuevo()` y la
     cotización con **exactamente** este mapeo de columnas:

     | columna | valor | columna | valor |
     |---|---|---|---|
     | `uuid` | `(string) Str::uuid()` | `code` / `token_hash` | `$codigo` / `hash` del token |
     | `service_code` | `$res->servicio` | `catalog_version` | `$res->versionCatalogo` |
     | `template_id` | `plantilla` solo si `modoPago = sin_pago`; si no `null` | `options` | `$res->opciones` |
     | `lines` | `$res->lineas` | `total` / `net` / `vat` | `$res->total` / `$res->neto` / `$res->iva` |
     | `charge_now` | `$res->cobroAhora` | `payment_mode` | `$res->modoPago` |
     | `status` | `$res->estado` | `review_reason` | `$res->motivo` |
     | `plazo_min` / `plazo_max` | `$res->plazoMin` / `$res->plazoMax` | `valid_until` | `today()->addDays($catalogo->validezDias())` |
     | `contact_name` | `nombre` | `contact_email` | `mb_strtolower(trim(email))` |
     | `contact_phone` | `telefono` | `business_name` | `negocio` |
     | `email_index` | `$emailIndex` | `ip_hash` | `$ipHash` |
     | `privacy_version` / `terms_version` | `$catalogo->terminosVersion()` | `portfolio_consent` | `(bool) acepta_portafolio` |
     | `portfolio_consent_at` | `now()` si autorizó; si no `null` | `purge_after` | `today()->addDays(90)` |

     y el evento `emitida` o `revision` con `data = ['estado' => …, 'motivo' => …, 'total' => …]`.
  7. Despacha `EnviarCotizacionPorCorreo($id, $token)` **solo si `$correoPermitido`** (en la demo, siempre) y
     `AvisarCotizacion($codigo, $res->nombreServicio, $res->estado, $res->total, $res->motivo)`; en la demo,
     `AvisarCotizacion($codigo, $res->nombreServicio, 'demo', null, null, $templateId)`. El segundo argumento es
     **siempre** `$res->nombreServicio` (nombre del servicio del catálogo), **nunca** el campo `nombre` de la
     petición: a Telegram no va ningún dato personal (ronda 6, obj. 1).
  8. Servicios que no son la demo: `201 {"data":{"codigo":…, "estado":"emitida|revision", "motivo":…|null, "url":"/cotizacion/#<codigo>.<token>"}}`.
     La demo: `202 {"data":{"recibido":true}}` (paso 5).
- `filament-admin/app/Providers/AppServiceProvider.php`: método privado `limitarCotizacionesSitios()` llamado desde
  `boot()` (solo límites por IP; el global va en el controlador, paso 3b):

```php
RateLimiter::for('sitios-cotizar', function (Request $request): array {
    $h = hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key'));

    return [
        Limit::perMinute(5)->by('sitios-cotizar:min:'.$h),
        Limit::perHour(20)->by('sitios-cotizar:hora:'.$h),
    ];
});
RateLimiter::for('sitios-cotizacion', function (Request $request): Limit {
    return Limit::perMinute(30)->by('sitios-cotizacion:min:'.hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key')));
});
```

- `filament-admin/routes/api.php`: **agregar al final** (sin tocar los bloques existentes):

```php
Route::prefix('sitios/cotizaciones')->middleware(\App\Http\Middleware\OrigenSitios::class)->group(function (): void {
    Route::post('/', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'store'])
        ->middleware('throttle:sitios-cotizar')->name('api.sitios.cotizaciones.store');
    Route::get('/{codigo}', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'show'])
        ->middleware('throttle:sitios-cotizacion')->name('api.sitios.cotizaciones.show');
    Route::post('/{codigo}/aceptar', [\App\Http\Controllers\Api\Sitios\CotizacionController::class, 'aceptar'])
        ->middleware('throttle:sitios-cotizacion')->name('api.sitios.cotizaciones.aceptar');
});
```

  (`show` y `aceptar` se implementan en `sitios-cotizador-aceptar`. En esta parte son stubs que existen en el
  controlador con estas firmas exactas y devuelven el 404 uniforme, para que la ruta no dé 500 por método
  inexistente: `public function show(string $codigo): JsonResponse` y `public function aceptar(string $codigo): JsonResponse`,
  ambos `return response()->json(['message' => 'Cotización no encontrada.'], 404);`.)
- `docs/CONTRATO-SITIOS.md`: agregar la sección `POST /api/sitios/cotizaciones` (cuerpo, `201` para los servicios
  con precio, `202 {"data":{"recibido":true}}` para la demo y para la trampa, `403`, `409`, `422`, `429`, `503`) con
  la nota de que el token solo viaja en el fragmento de la URL y, en la demo, solo en el correo.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CrearCotizacionTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CrearCotizacionTest;

use App\Antibots\TurnstileVerifier;
use App\Jobs\Sitios\AvisarCotizacion;
use App\Jobs\Sitios\EnviarCotizacionPorCorreo;
use App\Mail\Sitios\CotizacionEmitida;
use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Catalogo\Catalogo;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Http\Client\Request as PeticionHttp;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\RateLimiter;

function catalogoParaCrearCotizacion(bool $aprobado): void
{
    $datos = json_decode((string) file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = $aprobado;
    $ruta = (string) tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    config(['sitios.precios_aprobados' => $aprobado]);
    app()->instance(Catalogo::class, Catalogo::desdeArchivo($ruta));
    @unlink($ruta);
}

/** @param array<string, mixed> $cambios @return array<string, mixed> */
function pedidoDeCotizacion(array $cambios = []): array
{
    return array_merge([
        'servicio' => 'landing', 'opciones' => ['seccion_extra' => 2, 'redaccion' => true],
        'nombre' => 'Ana Demo', 'email' => 'ana.demo@example.test', 'telefono' => '+56 9 0000 0000',
        'acepta_privacidad' => true, 'acepta_portafolio' => true, 'cf-turnstile-response' => 'token-valido',
    ], $cambios);
}

/** @param array<string, mixed> $datos */
function postCotizacion(array $datos, string $origen = 'https://sitios.next-ia.cl'): \Illuminate\Testing\TestResponse
{
    return test()->postJson('/api/sitios/cotizaciones', $datos, ['Origin' => $origen]);
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'],
        'sitios.api.proxies_confiables' => [],
        'sitios.privacidad.ip_hash_key' => 'clave-ip-prueba',
        'sitios.privacidad.blind_index_key' => 'clave-indice-prueba',
    ]);
    $this->espia = new class implements TurnstileVerifier {
        /** @var list<array{0: ?string, 1: ?string}> */
        public array $llamadas = [];

        public function verificar(string $token, ?string $ip, ?string $accion = null): bool
        {
            $this->llamadas[] = [$accion, $ip];

            return $token === 'token-valido';
        }
    };
    app()->instance(TurnstileVerifier::class, $this->espia);
    catalogoParaCrearCotizacion(true);
    Queue::fake();
});

it('emite la cotización del ticket de ejemplo con código y token en el fragmento', function (): void {
    $r = postCotizacion(pedidoDeCotizacion())->assertStatus(201)->assertJsonPath('data.estado', 'emitida');
    $codigo = (string) $r->json('data.codigo');
    expect($codigo)->toMatch('/^NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}$/');
    expect($r->json('data.url'))->toMatch('/^\/cotizacion\/#NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}\.[0-9a-f]{64}$/');
    $token = substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."));
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    expect($c->token_hash)->toBe(hash('sha256', $token))
        ->and([$c->total, $c->net, $c->vat, $c->charge_now])->toBe([129960, 109210, 20750, 129960])
        ->and($c->valid_until->toDateString())->toBe(today()->addDays(15)->toDateString())
        ->and($c->purge_after->toDateString())->toBe(today()->addDays(90)->toDateString())
        ->and($c->ip_hash)->toBe(hash_hmac('sha256', '127.0.0.1', 'clave-ip-prueba'))
        ->and($c->email_index)->toBe(hash_hmac('sha256', 'ana.demo@example.test', 'clave-indice-prueba'));
    $crudo = (string) json_encode(DB::table('sitios_cotizaciones')->get());
    expect($crudo)->not->toContain($token)->not->toContain('ana.demo')->not->toContain('127.0.0.1');
    expect(SitiosCotizacionEvento::where('cotizacion_id', $c->id)->pluck('type')->all())->toBe(['emitida']);
    expect($this->espia->llamadas)->toBe([['cotizar', '127.0.0.1']]);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, fn ($j): bool => $j instanceof ShouldBeEncrypted);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'emitida' && $j->total === 129960 && $j->servicio === 'Landing');
});

it('ignora los precios que mande el cliente', function (): void {
    postCotizacion(pedidoDeCotizacion(['total' => 1, 'precio' => 1, 'lineas' => [['concepto' => 'x', 'subtotal' => 1]]]))
        ->assertStatus(201);
    expect(SitiosCotizacion::firstOrFail()->total)->toBe(129960);
});

it('deja en revisión sin precio y lo dice', function (): void {
    postCotizacion(pedidoDeCotizacion(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]))
        ->assertStatus(201)->assertJsonPath('data.estado', 'revision')->assertJsonPath('data.motivo', 'courier');
    expect(SitiosCotizacion::firstOrFail()->total)->toBeNull()
        ->and(SitiosCotizacion::firstOrFail()->review_reason)->toBe('courier');
});

it('responde 409 mientras los precios no estén aprobados', function (): void {
    catalogoParaCrearCotizacion(false);
    postCotizacion(pedidoDeCotizacion())->assertStatus(409)->assertExactJson(['message' => 'Precios en revisión.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('responde 422 ante una opción desconocida', function (): void {
    postCotizacion(pedidoDeCotizacion(['opciones' => ['hackeo' => 1]]))->assertStatus(422)->assertJsonValidationErrors('opciones.hackeo');
    expect(SitiosCotizacion::count())->toBe(0);
});

it('exige Turnstile, privacidad y origen', function (): void {
    postCotizacion(pedidoDeCotizacion(['cf-turnstile-response' => 'otro']))->assertStatus(422)->assertJsonValidationErrors('cf-turnstile-response');
    postCotizacion(pedidoDeCotizacion(['acepta_privacidad' => false]))->assertStatus(422)
        ->assertJsonValidationErrors(['acepta_privacidad' => 'Marca la casilla de privacidad para continuar.']);
    postCotizacion(pedidoDeCotizacion(), 'https://malicioso.test')->assertStatus(403);
    expect(SitiosCotizacion::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('descarta en silencio lo que llena la trampa', function (): void {
    postCotizacion(pedidoDeCotizacion(['sitio_web' => 'http://spam.test']))->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    expect(SitiosCotizacion::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('no abre el cotizador sin claves de privacidad', function (): void {
    config(['sitios.privacidad.ip_hash_key' => '']);
    postCotizacion(pedidoDeCotizacion())->assertStatus(503)->assertExactJson(['message' => 'El cotizador no está disponible.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('limita a 5 cotizaciones por minuto por dirección', function (): void {
    foreach (range(1, 5) as $i) {
        postCotizacion(pedidoDeCotizacion(['email' => "p{$i}@example.test"]))->assertStatus(201);
    }
    postCotizacion(pedidoDeCotizacion(['email' => 'p6@example.test']))->assertStatus(429);
});

it('define los límites por dirección con claves distintas', function (): void {
    $limiter = RateLimiter::limiter('sitios-cotizar');
    expect($limiter)->not->toBeNull();
    $peticion = Request::create('/api/sitios/cotizaciones', 'POST', [], [], [], ['REMOTE_ADDR' => '203.0.113.5']);
    $h = hash_hmac('sha256', '203.0.113.5', config()->string('app.key'));
    /** @var list<Limit> $limites */
    $limites = $limiter($peticion);
    expect(array_map(fn (Limit $l): array => [$l->key, $l->maxAttempts, $l->decaySeconds], $limites))->toBe([
        ['sitios-cotizar:min:'.$h, 5, 60], ['sitios-cotizar:hora:'.$h, 20, 3600],
    ]);
    $lectura = RateLimiter::limiter('sitios-cotizacion');
    expect($lectura)->not->toBeNull();
    $l = $lectura($peticion);
    expect([$l->key, $l->maxAttempts, $l->decaySeconds])->toBe(['sitios-cotizacion:min:'.$h, 30, 60]);
});

it('manda como máximo 3 correos de cotización por hora al mismo correo, pero guarda todas', function (): void {
    foreach (range(1, 4) as $_) {
        postCotizacion(pedidoDeCotizacion())->assertStatus(201)->assertJsonPath('data.estado', 'emitida');
    }
    expect(SitiosCotizacion::count())->toBe(4);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, 3);
    Queue::assertPushed(AvisarCotizacion::class, 4);
});

it('los pedidos rechazados por el motor no gastan el cupo de correos', function (): void {
    foreach (range(1, 3) as $_) {
        postCotizacion(pedidoDeCotizacion(['opciones' => ['hackeo' => 1]]))->assertStatus(422);
    }
    postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, 1);
});

it('una demo sin plantilla responde 422 en plantilla', function (): void {
    catalogoParaCrearCotizacion(false);
    postCotizacion(pedidoDeCotizacion(['servicio' => 'demo', 'opciones' => [], 'acepta_portafolio' => false]))
        ->assertStatus(422)->assertJsonValidationErrors(['plantilla' => 'Elige una plantilla para tu demo.']);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('las peticiones con Turnstile inválido no cuentan para el límite global', function (): void {
    foreach (range(1, 3) as $i) {
        postCotizacion(pedidoDeCotizacion(['cf-turnstile-response' => 'otro', 'email' => "x{$i}@example.test"]))->assertStatus(422);
    }
    expect(RateLimiter::attempts('sitios-cotizar:global'))->toBe(0);
    postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    expect(RateLimiter::attempts('sitios-cotizar:global'))->toBe(1);
});

it('con el contador global lleno responde 429 a una petición válida', function (): void {
    foreach (range(1, 200) as $_) {
        RateLimiter::hit('sitios-cotizar:global', 3600);
    }
    postCotizacion(pedidoDeCotizacion())->assertStatus(429);
    expect(SitiosCotizacion::count())->toBe(0);
});

it('la demo responde siempre 202 sin código ni enlace y acepta una sola por correo cada 30 días', function (): void {
    catalogoParaCrearCotizacion(false); // la demo no depende de la aprobación de precios
    $demo = ['servicio' => 'demo', 'opciones' => [], 'acepta_portafolio' => false, 'plantilla' => 'cafeteria'];
    postCotizacion(pedidoDeCotizacion($demo))->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    $c = SitiosCotizacion::firstOrFail();
    expect([$c->total, $c->charge_now, $c->payment_mode, $c->template_id])->toBe([0, null, 'sin_pago', 'cafeteria']);
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, 1);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'demo'
        && $j->servicio === 'Demo gratis' && $j->plantilla === 'cafeteria');
    Queue::fake();
    postCotizacion(pedidoDeCotizacion($demo + ['email' => 'ANA.Demo@Example.test']))
        ->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    expect(SitiosCotizacion::count())->toBe(1);
    Queue::assertNothingPushed();
    expect(file_get_contents(resource_path('catalog/plantillas.json')))
        ->toBe(file_get_contents(base_path('../docs/superpowers/specs/assets-sitios/plantillas.json')));
    postCotizacion(pedidoDeCotizacion(['plantilla' => 'no-existe', 'email' => 'otra@example.test'] + $demo))
        ->assertStatus(422)->assertJsonValidationErrors('plantilla');
    $this->travel(31)->days();
    postCotizacion(pedidoDeCotizacion($demo))->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    expect(SitiosCotizacion::where('service_code', 'demo')->count())->toBe(2);
});

it('ver una cotización todavía responde el 404 uniforme', function (): void {
    $this->getJson('/api/sitios/cotizaciones/NS-2612-AAAAAA', ['Origin' => 'https://sitios.next-ia.cl'])
        ->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
});

it('manda el enlace con el token solo por correo', function (): void {
    $r = postCotizacion(pedidoDeCotizacion())->assertStatus(201);
    $codigo = (string) $r->json('data.codigo');
    $token = substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."));
    Mail::fake();
    (new EnviarCotizacionPorCorreo(SitiosCotizacion::firstOrFail()->id, $token))->handle();
    Mail::assertSent(CotizacionEmitida::class, function (CotizacionEmitida $m) use ($codigo, $token): bool {
        $m->assertSeeInText("https://sitios.next-ia.cl/cotizacion/#{$codigo}.{$token}");
        $m->assertSeeInText('Guarda este enlace: es la llave de tu cotización.');

        return $m->hasTo('ana.demo@example.test') && $m->attachments() === [];
    });
});

it('avisa a César con las plantillas, sin datos personales', function (): void {
    config(['sitios.avisos.telegram_bot_token' => 'TOKEN-PRUEBA', 'sitios.avisos.telegram_chat_id' => '42']);
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => true])]);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'emitida', 129960, null), 'handle']);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Tienda online', 'revision', null, 'courier'), 'handle']);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'aceptada', null, null), 'handle']);
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Nueva cotización NS-2612-7KQ4PZ: Landing (emitida, $129.960)');
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Revisión pedida NS-2612-7KQ4PZ: Tienda online (motivo: courier)');
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Demo gratis', 'demo', null, null, 'cafeteria'), 'handle']);
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Cotización aceptada NS-2612-7KQ4PZ: Landing');
    Http::assertSent(fn (PeticionHttp $p): bool => $p['text'] === 'Demo pedida NS-2612-7KQ4PZ: plantilla cafeteria');
    Http::assertSentCount(4);
});

```

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador-emitir 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CrearCotizacionTest.php"'
bash $S/verificar.sh sitios-cotizador-emitir 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/ConfiguracionTest.php"'
```

Rojo: la ruta no existe. Verde: `19 passed` más todos los de `ConfiguracionTest` sin fallos (este plan
no agrega variables `SITIOS_*`).

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador-emitir 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): emitir cotizaciones con token, demo, correo y aviso" -- filament-admin/config/sitios.php filament-admin/resources/catalog/plantillas.json filament-admin/app/Http/Requests/Sitios/CotizacionRequest.php filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php filament-admin/app/Jobs/Sitios/AvisarCotizacion.php filament-admin/app/Jobs/Sitios/EnviarCotizacionPorCorreo.php filament-admin/app/Mail/Sitios filament-admin/resources/views/mail/sitios filament-admin/app/Providers/AppServiceProvider.php filament-admin/routes/api.php docs/CONTRATO-SITIOS.md filament-admin/tests/Feature/Sitios/CrearCotizacionTest.php`.

## Tarea 2: purga de datos personales de las cotizaciones no aceptadas (Ley 21.719, minimización)

**Archivos:**

- `filament-admin/app/Console/Commands/Sitios/PurgarCotizaciones.php`: firma `sitios:purgar-cotizaciones`. Solo
  cotizaciones con `status IN ('emitida', 'revision', 'anulada')` y `->whereDate('purge_after', '<', today()->toDateString())` (no `where`: con la fecha guardada como texto en SQLite y MariaDB se compararía contra `Y-m-d 00:00:00`; mismo criterio que `PurgarLeads`) (spec §7: «no
  aceptadas»; `vencida` es un estado calculado de una `emitida`): pone en `null` `contact_name`, `contact_email`,
  `contact_phone`, `business_name`, `email_index` y `purge_after`, y crea el evento `datos_purgados` con
  `data = []`. Imprime `Cotizaciones purgadas: N`. No borra filas (los montos y la constancia quedan).
- `filament-admin/routes/console.php`: agregar al final `Schedule::command('sitios:purgar-cotizaciones')->dailyAt('03:40');`
  (el `use Illuminate\Support\Facades\Schedule;` ya lo agrega `sitios-contacto-seguro`; si no está, agregarlo).

**Test (primero):** `filament-admin/tests/Feature/Sitios/PurgaCotizacionesTest.php`

```php
<?php

namespace Tests\Feature\Sitios\PurgaCotizacionesTest;

use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;

function cotizacionParaPurga(string $codigo, string $estado, string $purgar): SitiosCotizacion
{
    return SitiosCotizacion::create([
        'uuid' => (string) str()->uuid(), 'code' => $codigo, 'token_hash' => hash('sha256', $codigo),
        'service_code' => 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [], 'lines' => [],
        'payment_mode' => 'total', 'status' => $estado, 'valid_until' => '2026-12-25', 'plazo_min' => 3, 'plazo_max' => 5,
        'contact_name' => 'Ana Demo', 'contact_email' => 'ana.demo@example.test', 'email_index' => str_repeat('c', 64),
        'contact_phone' => '+56 9 0000 0000', 'business_name' => 'Café Demo',
        'privacy_version' => 'sitios-v1', 'terms_version' => 'sitios-v1', 'portfolio_consent' => true,
        'ip_hash' => str_repeat('b', 64), 'purge_after' => $purgar,
    ]);
}

it('borra los datos personales de las no aceptadas vencidas y conserva el resto', function (): void {
    $ayer = now()->subDay()->toDateString();
    $vencida = cotizacionParaPurga('NS-2612-AAAAAA', 'emitida', $ayer);
    $revision = cotizacionParaPurga('NS-2612-DDDDDD', 'revision', $ayer);
    $anulada = cotizacionParaPurga('NS-2612-FFFFFF', 'anulada', $ayer);
    $aceptada = cotizacionParaPurga('NS-2612-EEEEEE', 'aceptada', $ayer);
    $pagada = cotizacionParaPurga('NS-2612-BBBBBB', 'pagada', $ayer);
    $vigente = cotizacionParaPurga('NS-2612-CCCCCC', 'emitida', now()->addDay()->toDateString());
    $hoy = cotizacionParaPurga('NS-2612-GGGGGG', 'emitida', today()->toDateString());
    $this->artisan('sitios:purgar-cotizaciones')->expectsOutput('Cotizaciones purgadas: 3')->assertSuccessful();
    expect($vencida->fresh()?->contact_email)->toBeNull()
        ->and($vencida->fresh()?->contact_name)->toBeNull()
        ->and($vencida->fresh()?->email_index)->toBeNull()
        ->and($vencida->fresh()?->contact_phone)->toBeNull()
        ->and($vencida->fresh()?->business_name)->toBeNull()
        ->and($anulada->fresh()?->contact_email)->toBeNull()
        ->and($vencida->fresh()?->code)->toBe('NS-2612-AAAAAA')
        ->and($revision->fresh()?->contact_email)->toBeNull()
        ->and($aceptada->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($pagada->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($vigente->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and($hoy->fresh()?->contact_email)->toBe('ana.demo@example.test')
        ->and(SitiosCotizacionEvento::where('type', 'datos_purgados')->count())->toBe(3);
});

it('está programada a diario', function (): void {
    $this->artisan('schedule:list')->expectsOutputToContain('sitios:purgar-cotizaciones')->assertSuccessful();
});
```

**Verificación:** rojo y verde con `bash $S/verificar.sh sitios-cotizador-emitir 2 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/PurgaCotizacionesTest.php"'`
→ verde `2 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador-emitir 2 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado y
`git commit --only -m "feat(sitios): purga a 90 días de cotizaciones no aceptadas" -- filament-admin/app/Console/Commands/Sitios/PurgarCotizaciones.php filament-admin/routes/console.php filament-admin/tests/Feature/Sitios/PurgaCotizacionesTest.php`.

## Verificación final

```
bash $S/verificar.sh sitios-cotizador-emitir final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-cotizador-emitir final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-cotizador-emitir final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Http/Requests/Sitios/CotizacionRequest.php app/Http/Controllers/Api/Sitios/CotizacionController.php app/Jobs/Sitios/AvisarCotizacion.php app/Jobs/Sitios/EnviarCotizacionPorCorreo.php app/Mail/Sitios app/Console/Commands/Sitios/PurgarCotizaciones.php app/Providers/AppServiceProvider.php config/sitios.php routes/api.php routes/console.php tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/PurgaCotizacionesTest.php"'
bash $S/verificar.sh sitios-cotizador-emitir final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-emitir/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-cotizador-emitir final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-emitir/base.txt)" .'
bash $S/verificar.sh sitios-cotizador-emitir final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-emitir/base.txt)" .'
```

Criterio heredado: si un `bloqueo.md` de un plan anterior (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`,
`sitios-contacto-seguro`) lista fallos previos de la suite de `filament-admin`, se acepta que fallen exactamente
esos y ningún otro; el constructor copia la lista y la salida a `bloqueo.md` de este plan. Sin esa lista, la suite
debe terminar en 0.

## Respuesta a la crítica

Esta parte es la Tarea 3 y la Tarea 5 del plan `sitios-cotizador` (6 rondas de crítica, opus). Correcciones de la
ronda 6 aplicadas aquí:

- **Obj. 1 (sin PII a Telegram):** el segundo argumento de `AvisarCotizacion` es siempre `$res->nombreServicio`;
  aserciones `$j->servicio === 'Landing'` en el primer caso y `'Demo gratis'` con la plantilla en el de la demo.
- **Obj. 2 (demo sin enumeración de correos), DECISIÓN DE CÉSAR (11-dic):** la demo responde siempre
  `202 {"data":{"recibido":true}}`, sin `codigo` ni `url`, en el pedido nuevo, en el repetido y si el lock no se
  obtiene; el enlace viaja solo por correo. Revierte la decisión anterior del `201` indistinguible.
- **Obj. 6:** claves de `messages()` nombradas; `show` y `aceptar` son stubs con el `404` uniforme hasta
  `sitios-cotizador-aceptar` (con un caso que lo prueba sobre `show`).

## Fuera de alcance

- Ver y aceptar con token (`show`/`aceptar` reales): `sitios-cotizador-aceptar`. Islas: `sitios-cotizador-islas`.
- El cobro y la retención de aceptadas o pagadas: `sitios-pago-flow` (`[PENDIENTE CÉSAR: retención de aceptadas no pagadas]`).
- Recurso Filament de cotizaciones (slug futuro); PDF de la cotización (`sitios-cotizacion-pdf`).
- Credenciales reales (Turnstile, Telegram, correo): viven en `.env` y las pone César; los tests usan fakes.
- Cualquier archivo de `astro-front/`; push, PR y merge.

PLAN_LISTO
