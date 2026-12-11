# Plan sitios-cotizador-aceptar: ver y aceptar con token (404 uniforme, constancia, exclusión del retracto) tras una compuerta apagada

> **Parte 3 de 4 de `sitios-cotizador`** (partido el 11-dic por decisión de César tras la ronda 6 de crítica
> del plan entero; el original queda como referencia en `.superpowers/minimax/sitios-cotizador/cuerpo.md`, no se
> construye). Orden: `sitios-cotizador-motor` → `sitios-cotizador-emitir` → `sitios-cotizador-aceptar` →
> `sitios-cotizador-islas`. Las correcciones de la ronda 6 (`sitios-cotizador/objeciones-ronda6.md`) que tocan
> esta parte ya están en el texto de las tareas.

## Diagnóstico

- **Depende de `sitios-cotizador-emitir` construido** (y por transitividad de `sitios-cotizador-motor`,
  `sitios-contacto-seguro`, `sitios-catalogo-y-paginas` y `sitios-astro-scaffold`). Antes de la Tarea 1, comprobar
  que existen `filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php` (con `store` y los stubs
  `show`/`aceptar`), las rutas `api.sitios.cotizaciones.{store,show,aceptar}`, el limitador `sitios-cotizacion`,
  `filament-admin/app/Jobs/Sitios/{AvisarCotizacion,EnviarCotizacionPorCorreo}.php`,
  `filament-admin/app/Sitios/Cotizador/TokenDeAcceso.php` y `filament-admin/app/Sitios/Contacto/Huellas.php`. Si falta
  uno, `bloqueo.md` con la lista y parar.
- **Restricción legal (César, 11-dic):** el texto de la exclusión del retracto y la retención de las aceptadas no
  pagadas son `[PENDIENTE CÉSAR]`. El flujo de aceptación se construye completo y probado, pero queda **detrás de
  la compuerta `config('sitios.aceptacion_en_linea')`, apagada (`false`) en el archivo versionado**. Nadie
  redacta ni inventa esos textos en este plan.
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

## Tarea 1: ver y aceptar con token (404 uniforme, constancia y exclusión del retracto)

**Archivos:**

- `filament-admin/config/sitios.php`: agregar **una** clave al final del arreglo, constante y sin variable de
  entorno (el `ConfiguracionTest` del scaffold cuenta las `SITIOS_*`; y encenderla exige un commit que traiga los
  textos legales, no un cambio de `.env`):

```php
    // Aceptación en línea (constancia y renuncia al retracto). APAGADA hasta que César entregue el texto de la
    // exclusión del derecho a retracto y la retención de aceptadas no pagadas ([PENDIENTE CÉSAR]). Se enciende
    // en el mismo commit que reemplaza TEXTO_RETRACTO y ACEPTACION_EN_LINEA en astro-sitios/src/lib/cotizacion.ts.
    'aceptacion_en_linea' => false,
```

- `filament-admin/app/Sitios/Cotizador/Snapshot.php`: `public static function json(SitiosCotizacion $c): string` =
  `json_encode(['codigo' => code, 'servicio' => service_code, 'opciones' => options, 'lineas' => lines, 'neto' => net, 'iva' => vat, 'total' => total, 'cobro_ahora' => charge_now, 'modo_pago' => payment_mode, 'plazo' => ['min' => plazo_min, 'max' => plazo_max], 'valida_hasta' => valid_until->toDateString(), 'catalogo_version' => catalog_version, 'terminos_version' => terms_version], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)`
  (claves en ese orden fijo) y `hash(SitiosCotizacion $c): string` = `hash('sha256', self::json($c))`.
- `filament-admin/app/Sitios/Contacto/Huellas.php`: **agregar** el método de instancia
  `public function agente(string $ua): string` = `hash_hmac('sha256', $ua, <ip_hash_key>)` (misma clave y misma
  `ClavesFaltantes` que `ip()`). No se cambia nada más.
- `filament-admin/app/Http/Requests/Sitios/AceptarCotizacionRequest.php`: `authorize()` → `true`; `acepta_terminos`
  `accepted`; `terminos_version` `['required', 'string', Rule::in([app(Catalogo::class)->terminosVersion()])]` (nunca concatenado en un string de reglas);
  `acepta_exclusion_retracto` `accepted` (mensaje: «Para aceptar debes marcar la renuncia al derecho a
  retracto.»); `cf-turnstile-response` `required|string|max:2048`.
- `CotizacionController::show(Request $r, string $codigo)` y
  `aceptar(AceptarCotizacionRequest $r, string $codigo, TurnstileVerifier $turnstile, Huellas $huellas, Catalogo $catalogo)`:
  - Localizar: `$c = preg_match('/^NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6}$/', $codigo) === 1 ? SitiosCotizacion::where('code', $codigo)->first() : null;`
    `$ok = TokenDeAcceso::coincide($c?->token_hash, (string) $r->header('X-Cotizacion-Token'))` (la comparación
    se ejecuta siempre); si `! $ok || $c === null` → `404 {"message":"Cotización no encontrada."}`. Mismo cuerpo y
    mismo código para token ausente, token malo, código inexistente y código mal formado.
  - `show` → `200 {"data": <presentación>}` con **exactamente** estas claves y en este orden: `codigo`, `estado`
    (`vencida` si `status = emitida` y `valid_until < today()`), `servicio` (`{code, nombre}`), `lineas`, `neto`,
    `iva`, `total`, `cobro_ahora`, `modo_pago`, `plazo` (`{min, max}`), `valida_hasta` (`Y-m-d`),
    `motivo_revision`, `terminos_version`, `aceptada_en` (ISO 8601 o null). Nunca nombre, correo, teléfono,
    negocio ni hashes.
  - `aceptar`, después de localizar (el 404 uniforme va primero, así la compuerta no revela nada): si
    `! config()->boolean('sitios.aceptacion_en_linea')` →
    `409 {"message":"La aceptación en línea todavía no está disponible. Escríbenos con tu código para aceptarla."}`,
    sin llamar a Turnstile, sin huellas y sin tocar la fila ni crear eventos (**restricción legal**: no se registra
    una renuncia al retracto sobre un texto que todavía es `[PENDIENTE CÉSAR]`). Con la compuerta encendida:
    Turnstile con `IpCliente::real($r)` y acción `aceptar` (422 como en `sitios-cotizador-emitir`); `payment_mode === 'sin_pago'` (la demo no se acepta ni lleva renuncia al retracto) →
    `409 {"message":"La cotización no se puede aceptar en su estado actual."}`; `! $catalogo->aprobado()` → 409
    «Precios en revisión.»; huellas
    `$huellas->ip(IpCliente::clave($r))` y `$huellas->agente((string) $r->userAgent())` **antes** de la
    transacción (`ClavesFaltantes` → `503 {"message":"El cotizador no está disponible."}`); en transacción, con
    `$fila = SitiosCotizacion::whereKey($c->id)->lockForUpdate()->firstOrFail()`: si `$fila->status !== 'emitida'`
    → `409 {"message":"La cotización no se puede aceptar en su estado actual."}`; si `$fila->valid_until < today()`
    → `409 {"message":"La cotización venció."}`; si no, actualiza `$fila`: `status = 'aceptada'`,
    `accepted_at = now()`, `accepted_ip_hash`, `accepted_ua_hash`, `accepted_terms_version`,
    `retracto_excluido_at = now()`, `snapshot_hash = Snapshot::hash($fila)` y `purge_after = null` (la constancia
    de una firma electrónica simple no se purga a los 90 días; la retención la fija `sitios-pago-flow`); crea el
    evento `aceptada` con `data = ['terminos_version' => $catalogo->terminosVersion(), 'snapshot_hash' => …, 'retracto_excluido' => true]`;
    tras el commit despacha `AvisarCotizacion($fila->code, $nombreServicio, 'aceptada', null, null)`, con
    `$nombreServicio = $catalogo->servicio($fila->service_code)['nombre']` si es `string`, si no `$fila->service_code`
    (nunca el nombre de la persona); `accepted_terms_version = $catalogo->terminosVersion()`; responde
    `200 {"data": <presentación>}`.

- `docs/CONTRATO-SITIOS.md`: agregar `GET /api/sitios/cotizaciones/{codigo}` y
  `POST /api/sitios/cotizaciones/{codigo}/aceptar`: cabecera `X-Cotizacion-Token` (nunca en la URL), cuerpo del
  aceptar, `200` con las claves de la presentación, el `404` uniforme, los `409` (incluido el de la aceptación en
  línea apagada), `422`, `429` y `503`. Además, una sección `## Prerrequisitos de despliegue` (si ya existe, se
  agregan las viñetas) con, textualmente:
  - «La aceptación en línea está apagada (`config/sitios.php` `aceptacion_en_linea` = false y
    `ACEPTACION_EN_LINEA` en `astro-sitios`) hasta que César entregue el texto de exclusión del derecho a retracto
    (`TEXTO_RETRACTO`) y la retención de las aceptadas no pagadas.»
  - «No publicar `/cotizar/` ni `/cotizacion/` mientras `TEXTO_RETRACTO`, `/legal/terminos/` o
    `/legal/privacidad/` contengan `[PENDIENTE CÉSAR`.»

**Test (primero):** `filament-admin/tests/Feature/Sitios/AccesoACotizacionTest.php`

```php
<?php

namespace Tests\Feature\Sitios\AccesoACotizacionTest;

use App\Antibots\TurnstileVerifier;
use App\Jobs\Sitios\AvisarCotizacion;
use App\Jobs\Sitios\EnviarCotizacionPorCorreo;
use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Catalogo\Catalogo;
use Illuminate\Support\Facades\Queue;

/** @param array<string, mixed> $cambios @return array{0: string, 1: string} [codigo, token] */
function emitirParaAcceso(array $cambios = []): array
{
    $r = test()->postJson('/api/sitios/cotizaciones', array_merge([
        'servicio' => 'landing', 'opciones' => ['seccion_extra' => 2, 'redaccion' => true], 'nombre' => 'Ana Demo',
        'email' => 'ana.demo@example.test', 'acepta_privacidad' => true, 'acepta_portafolio' => true,
        'cf-turnstile-response' => 'token-valido',
    ], $cambios), ['Origin' => 'https://sitios.next-ia.cl'])->assertStatus(201);
    $codigo = (string) $r->json('data.codigo');

    return [$codigo, substr((string) $r->json('data.url'), strlen("/cotizacion/#{$codigo}."))];
}

/** La demo responde 202 sin enlace (decisión de César): el token se toma del correo que quedó en la cola. @return array{0: string, 1: string} */
function emitirDemoParaAcceso(): array
{
    test()->postJson('/api/sitios/cotizaciones', [
        'servicio' => 'demo', 'opciones' => [], 'plantilla' => 'cafeteria', 'nombre' => 'Ana Demo',
        'email' => 'ana.demo@example.test', 'acepta_privacidad' => true, 'acepta_portafolio' => false,
        'cf-turnstile-response' => 'token-valido',
    ], ['Origin' => 'https://sitios.next-ia.cl'])->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    $token = '';
    Queue::assertPushed(EnviarCotizacionPorCorreo::class, function (EnviarCotizacionPorCorreo $j) use (&$token): bool {
        $token = $j->token;

        return true;
    });
    $c = SitiosCotizacion::where('service_code', 'demo')->latest('id')->firstOrFail();

    return [$c->code, $token];
}

function verCotizacionHttp(string $codigo, ?string $token): \Illuminate\Testing\TestResponse
{
    $h = ['Origin' => 'https://sitios.next-ia.cl'];
    if ($token !== null) {
        $h['X-Cotizacion-Token'] = $token;
    }

    return test()->getJson('/api/sitios/cotizaciones/'.rawurlencode($codigo), $h);
}

/** @param array<string, mixed> $cambios */
function aceptarCotizacionHttp(string $codigo, string $token, array $cambios = []): \Illuminate\Testing\TestResponse
{
    return test()->postJson("/api/sitios/cotizaciones/{$codigo}/aceptar", array_merge([
        'acepta_terminos' => true, 'terminos_version' => 'sitios-v1', 'acepta_exclusion_retracto' => true,
        'cf-turnstile-response' => 'token-valido',
    ], $cambios), ['Origin' => 'https://sitios.next-ia.cl', 'X-Cotizacion-Token' => $token, 'User-Agent' => 'Navegador/1.0']);
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'],
        'sitios.api.proxies_confiables' => [],
        'sitios.privacidad.ip_hash_key' => 'clave-ip-prueba',
        'sitios.privacidad.blind_index_key' => 'clave-indice-prueba',
        'sitios.precios_aprobados' => true,
        'sitios.aceptacion_en_linea' => true, // los casos de aceptación prueban el flujo encendido; la compuerta tiene los suyos
    ]);
    $datos = json_decode((string) file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = true;
    $ruta = (string) tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    app()->instance(Catalogo::class, Catalogo::desdeArchivo($ruta));
    @unlink($ruta);
    $this->espia = new class implements TurnstileVerifier {
        /** @var list<?string> */
        public array $acciones = [];

        public function verificar(string $token, ?string $ip, ?string $accion = null): bool
        {
            $this->acciones[] = $accion;

            return $token === 'token-valido';
        }
    };
    app()->instance(TurnstileVerifier::class, $this->espia);
    Queue::fake();
});

it('muestra la cotización con su token, solo con los campos públicos', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $r = verCotizacionHttp($codigo, $token)->assertOk()
        ->assertJsonPath('data.codigo', $codigo)->assertJsonPath('data.estado', 'emitida')
        ->assertJsonPath('data.total', 129960)->assertJsonPath('data.neto', 109210)->assertJsonPath('data.iva', 20750)
        ->assertJsonPath('data.cobro_ahora', 129960)->assertJsonPath('data.modo_pago', 'total')
        ->assertJsonPath('data.plazo', ['min' => 3, 'max' => 5])->assertJsonPath('data.terminos_version', 'sitios-v1')
        ->assertJsonPath('data.valida_hasta', today()->addDays(15)->toDateString())
        ->assertJsonPath('data.servicio', ['code' => 'landing', 'nombre' => 'Landing'])
        ->assertJsonCount(3, 'data.lineas');
    expect(array_keys((array) $r->json('data')))->toBe(['codigo', 'estado', 'servicio', 'lineas', 'neto', 'iva', 'total',
        'cobro_ahora', 'modo_pago', 'plazo', 'valida_hasta', 'motivo_revision', 'terminos_version', 'aceptada_en']);
    expect((string) $r->getContent())->not->toContain('ana.demo')->not->toContain('Ana Demo')->not->toContain($token)
        ->not->toContain(hash('sha256', $token));
});

it('responde el mismo 404 sin revelar si el código existe', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $otro = str_repeat('a', 64);
    $respuestas = [
        verCotizacionHttp($codigo, $otro), verCotizacionHttp($codigo, null), verCotizacionHttp('NS-2612-ZZZZZZ', $token),
        verCotizacionHttp("x' OR '1'='1", $token), verCotizacionHttp('NS-2612-IIIIII', $token),
        verCotizacionHttp($codigo, strtoupper($token)), aceptarCotizacionHttp($codigo, $otro),
    ];
    foreach ($respuestas as $r) {
        $r->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
    }
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('limita las lecturas a 30 por minuto por dirección', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    foreach (range(1, 30) as $_) {
        verCotizacionHttp($codigo, str_repeat('b', 64))->assertStatus(404);
    }
    verCotizacionHttp($codigo, $token)->assertStatus(429);
});

it('acepta con constancia de términos, huella y exclusión del retracto', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'aceptada');
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    $esperado = hash('sha256', (string) json_encode([
        'codigo' => $codigo, 'servicio' => 'landing', 'opciones' => $c->options, 'lineas' => $c->lines, 'neto' => 109210,
        'iva' => 20750, 'total' => 129960, 'cobro_ahora' => 129960, 'modo_pago' => 'total', 'plazo' => ['min' => 3, 'max' => 5],
        'valida_hasta' => today()->addDays(15)->toDateString(), 'catalogo_version' => $c->catalog_version,
        'terminos_version' => 'sitios-v1',
    ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
    expect($c->accepted_at)->not->toBeNull()
        ->and($c->retracto_excluido_at)->not->toBeNull()
        ->and($c->purge_after)->toBeNull()
        ->and($c->accepted_terms_version)->toBe('sitios-v1')
        ->and($c->accepted_ip_hash)->toBe(hash_hmac('sha256', '127.0.0.1', 'clave-ip-prueba'))
        ->and($c->accepted_ua_hash)->toBe(hash_hmac('sha256', 'Navegador/1.0', 'clave-ip-prueba'))
        ->and($c->snapshot_hash)->toBe($esperado);
    $evento = SitiosCotizacionEvento::where('cotizacion_id', $c->id)->where('type', 'aceptada')->firstOrFail();
    expect($evento->data)->toBe(['terminos_version' => 'sitios-v1', 'snapshot_hash' => $esperado, 'retracto_excluido' => true]);
    expect($this->espia->acciones)->toBe(['cotizar', 'aceptar']);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'aceptada' && $j->servicio === 'Landing');
});

it('exige aceptar los términos vigentes y la exclusión del retracto', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token, ['acepta_exclusion_retracto' => false])->assertStatus(422)->assertJsonValidationErrors('acepta_exclusion_retracto');
    aceptarCotizacionHttp($codigo, $token, ['terminos_version' => 'sitios-v0'])->assertStatus(422)->assertJsonValidationErrors('terminos_version');
    aceptarCotizacionHttp($codigo, $token, ['acepta_terminos' => false])->assertStatus(422)->assertJsonValidationErrors('acepta_terminos');
    aceptarCotizacionHttp($codigo, $token, ['cf-turnstile-response' => 'otro'])->assertStatus(422)->assertJsonValidationErrors('cf-turnstile-response');
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('no acepta dos veces ni una cotización en revisión', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    aceptarCotizacionHttp($codigo, $token)->assertOk();
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409);
    [$codigoR, $tokenR] = emitirParaAcceso(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]);
    aceptarCotizacionHttp($codigoR, $tokenR)->assertStatus(409);
    expect(SitiosCotizacionEvento::where('type', 'aceptada')->count())->toBe(1);
});

it('muestra el motivo de una cotización en revisión', function (): void {
    [$codigo, $token] = emitirParaAcceso(['servicio' => 'tienda_online', 'opciones' => [], 'revision' => ['courier']]);
    verCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'revision')
        ->assertJsonPath('data.motivo_revision', 'courier')->assertJsonPath('data.total', null);
});

it('la demo no se acepta ni registra renuncia al retracto', function (): void {
    [$codigo, $token] = emitirDemoParaAcceso();
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409)
        ->assertExactJson(['message' => 'La cotización no se puede aceptar en su estado actual.']);
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    expect($c->status)->toBe('emitida')->and($c->retracto_excluido_at)->toBeNull();
});

it('una cotización vencida se ve vencida y no se acepta', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    $this->travel(16)->days();
    verCotizacionHttp($codigo, $token)->assertOk()->assertJsonPath('data.estado', 'vencida');
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409)->assertExactJson(['message' => 'La cotización venció.']);
});

it('sin claves de privacidad no acepta y responde 503', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    config(['sitios.privacidad.ip_hash_key' => '']);
    aceptarCotizacionHttp($codigo, $token)->assertStatus(503)->assertExactJson(['message' => 'El cotizador no está disponible.']);
    expect(SitiosCotizacion::firstOrFail()->status)->toBe('emitida');
});

it('contesta la preflight de la cabecera del token', function (): void {
    $this->call('OPTIONS', '/api/sitios/cotizaciones/NS-2612-AAAAAA', [], [], [], [
        'HTTP_ORIGIN' => 'https://sitios.next-ia.cl',
        'HTTP_ACCESS_CONTROL_REQUEST_METHOD' => 'GET',
        'HTTP_ACCESS_CONTROL_REQUEST_HEADERS' => 'x-cotizacion-token',
    ])->assertSuccessful()->assertHeader('Access-Control-Allow-Origin');
});

it('con la aceptación en línea apagada responde 409 y no registra nada', function (): void {
    [$codigo, $token] = emitirParaAcceso();
    config(['sitios.aceptacion_en_linea' => false]);
    aceptarCotizacionHttp($codigo, $token)->assertStatus(409)->assertExactJson([
        'message' => 'La aceptación en línea todavía no está disponible. Escríbenos con tu código para aceptarla.',
    ]);
    $c = SitiosCotizacion::where('code', $codigo)->firstOrFail();
    expect($c->status)->toBe('emitida')->and($c->accepted_at)->toBeNull()->and($c->retracto_excluido_at)->toBeNull()
        ->and(SitiosCotizacionEvento::where('type', 'aceptada')->count())->toBe(0)
        ->and($this->espia->acciones)->toBe(['cotizar']);
    aceptarCotizacionHttp($codigo, str_repeat('a', 64))->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
});

it('la aceptación en línea viene apagada en la configuración versionada', function (): void {
    /** @var array<string, mixed> $sitios */
    $sitios = require base_path('config/sitios.php');
    expect($sitios['aceptacion_en_linea'] ?? null)->toBeFalse();
});

it('el contrato documenta los endpoints y la compuerta legal', function (): void {
    $contrato = (string) file_get_contents(base_path('../docs/CONTRATO-SITIOS.md'));
    foreach (['POST /api/sitios/cotizaciones', 'GET /api/sitios/cotizaciones/{codigo}', 'X-Cotizacion-Token',
        '/cotizar/', 'TEXTO_RETRACTO', '[PENDIENTE CÉSAR', 'aceptacion_en_linea'] as $frase) {
        expect($contrato)->toContain($frase);
    }
});

```

**Verificación:** rojo y verde de `tests/Feature/Sitios/AccesoACotizacionTest.php` con
`bash $S/verificar.sh sitios-cotizador-aceptar 1 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/AccesoACotizacionTest.php"'`
→ verde `14 passed`. Si la preflight falla con la configuración CORS por omisión, se aplica lo que dejó resuelto
`sitios-contacto-seguro` (su test de preflight es el mismo); si ese plan publicó `config/cors.php`, no se toca.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador-aceptar 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): ver y aceptar cotizaciones con token y constancia" -- filament-admin/config/sitios.php filament-admin/app/Sitios/Cotizador/Snapshot.php filament-admin/app/Sitios/Contacto/Huellas.php filament-admin/app/Http/Requests/Sitios/AceptarCotizacionRequest.php filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php docs/CONTRATO-SITIOS.md filament-admin/tests/Feature/Sitios/AccesoACotizacionTest.php`.

## Verificación final

```
bash $S/verificar.sh sitios-cotizador-aceptar final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-cotizador-aceptar final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-cotizador-aceptar final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Sitios/Cotizador/Snapshot.php app/Sitios/Contacto/Huellas.php app/Http/Requests/Sitios/AceptarCotizacionRequest.php app/Http/Controllers/Api/Sitios/CotizacionController.php config/sitios.php tests/Feature/Sitios/AccesoACotizacionTest.php"'
bash $S/verificar.sh sitios-cotizador-aceptar final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-aceptar/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-cotizador-aceptar final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-aceptar/base.txt)" .'
bash $S/verificar.sh sitios-cotizador-aceptar final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-aceptar/base.txt)" .'
```

Criterio heredado: si un `bloqueo.md` de un plan anterior (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`,
`sitios-contacto-seguro`) lista fallos previos de la suite de `filament-admin`, se acepta que fallen exactamente
esos y ningún otro; el constructor copia la lista y la salida a `bloqueo.md` de este plan. Sin esa lista, la suite
debe terminar en 0.

## Respuesta a la crítica

Esta parte es la Tarea 4 del plan `sitios-cotizador` (6 rondas de crítica, opus). Correcciones de la ronda 6
aplicadas aquí:

- **Obj. 1:** `AvisarCotizacion` de la aceptación lleva el nombre del servicio (aserción `'Landing'`).
- **Obj. 2:** la demo responde 202 sin enlace; el caso de la demo toma el token desde `EnviarCotizacionPorCorreo`
  en la cola (`emitirDemoParaAcceso`).
- **Obj. 4 (d):** `accepted_terms_version = $catalogo->terminosVersion()`.
- **Obj. 5 (renuncia al retracto sobre un texto marcador):** además del prerrequisito de despliegue en
  `CONTRATO-SITIOS.md` (con su test), César decidió (11-dic) que la aceptación quede tras una compuerta apagada
  hasta que entregue los textos: `aceptacion_en_linea = false` en `config/sitios.php`, 409 sin efectos con la
  compuerta apagada y un test que exige que el archivo versionado la traiga en `false`.

## Fuera de alcance

- Redactar el texto de la exclusión del retracto, términos o privacidad, o fijar la retención de aceptadas no
  pagadas: `[PENDIENTE CÉSAR]` (César y abogado). Encender `aceptacion_en_linea`.
- Islas `/cotizar/` y `/cotizacion/`: `sitios-cotizador-islas`. Cobro: `sitios-pago-flow`.
- Cualquier archivo de `astro-front/`; push, PR y merge.

PLAN_LISTO
