# Plan sitios-pago-flow: cobro con Flow firmado, confirmación que re-consulta getStatus, idempotencia y retorno

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


## Precisión a la cabecera común: qué significa y por qué el plan igual es zona sensible

La cabecera de datos de cliente con valor `no` (heredada de `_comun.md`) es el marcador que lee
`~/.claude/skills/minimax-con-arquitecto-claude/scripts/criticos.sh:190-202` (`_plan_externos_permitidos`): dice que
**el texto del plan** no trae datos reales de clientes y por eso puede ir a críticos externos. Es cierto: aquí solo
hay datos de prueba (`ana.demo@example.test`). No clasifica el **código**: la zona sensible la deciden las rutas del
diff contra `zonas-sensibles.txt`, y este plan toca `database/migrations/`, `routes/` y `.env.example`, así que su
aprobación de Copilot queda provisional y la confirma otra casa (nunca Codex), **a mano y con evidencia**: según el
`CLAUDE.md` del repo (§5), en zona sensible no aplica la confirmación automática. Además, por
contenido, **el código es zona sensible**: cobro (billing) y datos personales (descifra `contact_email` y lo envía a
Flow). Base de licitud del envío del correo a Flow: ejecución del contrato que el cliente aceptó (Ley 21.719); se
envía solo el correo, nada más del contacto (el test de la Tarea 1 lo exige).
`[PENDIENTE CÉSAR: mencionar a Flow como encargado del tratamiento en la política de privacidad]`.
`plan.md` se arma con `armar.sh` y no se edita a mano, por eso la precisión vive aquí y no en la cabecera.

## Diagnóstico

- **Depende de `sitios-cotizador` construido** (modelo `SitiosCotizacion` con `charge_now`, `payment_mode`,
  `status`; `TokenDeAcceso`; `CotizacionController`; `AvisarCotizacion`; `astro-sitios/src/lib/cotizacion.ts` y
  `VerCotizacion.tsx`) y, por transitividad, de `sitios-contacto-seguro` (`OrigenSitios`, `Huellas`) y
  `sitios-astro-scaffold` (`config/sitios.php` con `flow.api_key`, `flow.secret_key`, `flow.sandbox`, y
  `astro-sitios/src/lib/politicaRed.ts`). Si falta alguno: `bloqueo.md` y parar; re-sellar con esa base.
- APIs heredadas que este plan usa tal cual: `App\Sitios\Contacto\IpCliente::clave($request)` (IP real detrás
  de `cloudflared`, IPv6 por /64; `$request->ip()` no se usa); limitadores con una clave distinta por `Limit`
  (`ThrottleRequests` suma un intento por cada límite con la misma clave); `config()->string()/array()` (Larastan
  nivel 8, sin `@phpstan-ignore`); `AvisarCotizacion` con propiedades `public readonly` (`$evento`…);
  `config('sitios.sitio_url')` constante de `sitios-cotizador`; en `astro-sitios`, la CSP la genera
  `astro-sitios/scripts/csp.mjs` en `dist/_headers` tras el build (`postbuild`, de `sitios-contacto-seguro`; no
  hay `public/_headers`) y los tests sobre `dist/` se llaman `*.dist.ts` y corren con `npm run test:dist`
  (`sitios-astro-scaffold`). El `ConfiguracionTest` del scaffold cuenta las variables `SITIOS_*` con
  `nombresSitios()`, una regex sobre `filament-admin/config/sitios.php`, y aparte exige que cada una tenga su línea
  `^VAR=` en `filament-admin/.env.example`: este plan agrega `SITIOS_API_URL` en **los dos** archivos y el conteo
  sube en exactamente 1.
- Hoy no hay ningún cliente de pagos en `filament-admin` (`filament-admin/app` solo trae `Chatbot`, `Waitlist`,
  `Filament`, `Http`, `Models`, `Permissions`, `Policies`, `Providers`, `Rules`). Las rutas públicas existentes
  (`filament-admin/routes/api.php:17-25`) no se tocan.
- **Contrato de Flow verificado hoy (10-dic) contra la documentación oficial**, no de memoria:
  - Firma: «Se deben firmar todos los parámetros menos el parámetro **s**»; parámetros ordenados alfabéticamente
    ascendente por nombre, concatenados `nombre` + `valor` sin separador, HMAC-SHA256 con la `secretKey`, hex.
    Ejemplo oficial de cadena: `amount5000apiKeyXXXX-XXXX-XXXXcurrencyCLP`. Fuente: https://developers.flow.cl/api
    (sección «Cómo firmar»).
  - Bases: producción `https://www.flow.cl/api`, sandbox `https://sandbox.flow.cl/api` (misma fuente).
  - `POST /payment/create` (form-urlencoded): obligatorios `apiKey`, `commerceOrder`, `subject`, `amount`,
    `email`, `urlConfirmation`, `urlReturn`, `s`; opcional `currency`. Respuesta 200: `url`, `token`,
    `flowOrder`; el pagador va a `url + "?token=" + token` (misma fuente).
  - `GET /payment/getStatus`: `apiKey`, `token`, `s`. Respuesta `PaymentStatus` con `flowOrder` (integer),
    `commerceOrder` (string), `status` (integer: **1 pendiente de pago, 2 pagada, 3 rechazada, 4 anulada**),
    `currency`, `amount` (number float). Fuente: esquema `PaymentStatus` de
    https://developers.flow.cl/es-openApiFlow.yaml (consultado vía context7, `/openapi/developers_flow_cl_es-openapiflow_yaml`).
  - `urlConfirmation`: «Flow enviará vía POST una llamada a la página del comercio, pasando como parámetro un
    **token**» que se usa en `getStatus` (https://developers.flow.cl/api). Para `urlReturn` la documentación solo
    dice «url de retorno del comercio donde Flow redirigirá al pagador»: no fija método ni parámetros. Por eso
    `/flow/volver` acepta GET y POST, y el `token` es opcional.
  - El vector de firma del test (Tarea 1) se calculó fuera del código con Python `hmac`/`hashlib` sobre la cadena
    `amount5000apiKeyXXXX-XXXX-XXXXcommerceOrderNS-2612-7KQ4PZ-1currencyCLP` y la clave `secreto-de-prueba`:
    `35fba0167882135bbf11d60a7acdb75b223a6bc09387361df520772b8f41456a`.
- Spec §6.4 (pago), §7 (`sitios_payment_attempts`), §9 (confirmación falsa, redirección abierta), §10 (SII manual).
  **Divergencias decididas aquí:** la tabla se llama `sitios_pagos` (encargo); el adaptador vive en
  `App\Sitios\Pagos` (aislamiento del prefijo `Sitios`) y no en `App\Pagos`; el retorno del cliente es un 303 a
  `/cotizacion/?retorno=flow` (encargo) en vez de `/pago/listo`, y la isla recupera el código y el token de
  `sessionStorage`. La CSP **no cambia** (spec §9: Flow no entra en la CSP): la isla navega a Flow con
  `location.assign(urlDePagoFlow(url, token))`, que arma la URL con `URL`/`searchParams` (sin concatenar a mano y
  conservando la query que traiga `url`); una navegación de nivel superior no la restringe ninguna directiva de la
  CSP, y así tampoco aplica `form-action` a las redirecciones de Flow.
- Montos: la cotización ya trae `charge_now` (total, o anticipo `ceil(total/2)` en modo `mitad`: MVP 490.000 →
  245.000). Este plan cobra exactamente `charge_now`; el saldo de `mitad` lo cobra César a mano (spec §6.2 regla 8).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**. Patrón: **Adapter**
  (https://refactoring.guru/es/design-patterns/adapter). Regla de conveniencia: se aplica porque el dominio
  (cotización, monto, orden) necesita hablar con una API externa de forma propia (firma HMAC, nombres
  `commerceOrder`/`flowOrder`, códigos numéricos de estado) y la spec §3 ya prevé cambiar Flow por Flow-vía-n8n
  u otra pasarela sin tocar controladores ni trabajos: `PasarelaDePago` es la interfaz del dominio y
  `FlowPasarela` el adaptador. No se aplica a más: un solo adaptador, sin fábricas ni registros.

## Tarea 1: firma y adaptador `FlowPasarela` (hosts fijos, sin secretos en logs)

**Archivos (nuevos salvo config):**

- `filament-admin/config/sitios.php`: agregar al final la clave
  `'api_url' => rtrim((string) env('SITIOS_API_URL', 'https://api.sitios.next-ia.cl'), '/'),` y en
  `filament-admin/.env.example` la línea `SITIOS_API_URL=https://api.sitios.next-ia.cl` como **última línea del
  bloque `# ── Next-IA Sitios ──`** (hoy el final del archivo; ninguna otra línea cambia), y la misma línea como **última línea del bloque
  `# ── Next-IA Sitios (panel) ──`** del `.env.example` de la raíz (el índice de todas las `SITIOS_*` que mantiene el
  scaffold); ninguna otra línea de ese archivo cambia
  (es la URL pública a la
  que Flow llama de vuelta; cambia entre local con túnel, sandbox y producción, por eso es variable y no
  constante). `urlConfirmation` y `urlReturn` se arman solo con esta configuración, nunca con datos del pedido.
- `filament-admin/tests/Feature/Sitios/ConfiguracionTest.php` (del scaffold): `toHaveCount(N)` de
  `nombresSitios()` sube en **exactamente 1** sobre el valor del árbol actual, y en ese `it` se agrega
  `expect(nombresSitios())->toContain('SITIOS_API_URL');`, y además
  `expect(configSitios()['api_url'])->toBe('https://api.sitios.next-ia.cl')->and(configSitios(['SITIOS_API_URL' => 'https://x.test/'])['api_url'])->toBe('https://x.test');`
  (`configSitios()` es el helper del mismo archivo; prueba el valor por omisión y el `rtrim`).
- `filament-admin/app/Sitios/Pagos/FirmaFlow.php`:
  `final class FirmaFlow { /** @param array<string, string|int> $p */ public static function firmar(array $p, string $secreto): string; }`
  — quita `s`, `ksort($p, SORT_STRING)`, concatena `$k.(string) $v`, devuelve `hash_hmac('sha256', $cadena, $secreto)`.
- `filament-admin/app/Sitios/Pagos/CobroCreado.php`: `final readonly class CobroCreado { public function __construct(public string $url, public string $token, public int $flowOrder) {} }`.
- `filament-admin/app/Sitios/Pagos/EstadoDePago.php`: `final readonly class EstadoDePago { public function __construct(public string $commerceOrder, public int $status, public int $amount, public string $currency, public int $flowOrder) {} }`
  más las constantes `PENDIENTE = 1`, `PAGADA = 2`, `RECHAZADA = 3`, `ANULADA = 4` (fuente citada en el diagnóstico).
- `filament-admin/app/Sitios/Pagos/PasarelaNoDisponible.php`: `final class PasarelaNoDisponible extends \RuntimeException`.
- `filament-admin/app/Sitios/Pagos/PasarelaDePago.php`:

```php
interface PasarelaDePago
{
    /** @throws PasarelaNoDisponible */
    public function crearCobro(string $ordenComercio, int $monto, string $asunto, string $email): CobroCreado;

    /** null ante cualquier error de red, de forma o de estado desconocido: nunca se asume «pagado». */
    public function consultar(string $token): ?EstadoDePago;
}
```

- `filament-admin/app/Sitios/Pagos/FlowPasarela.php` (`final class … implements PasarelaDePago`):
  - constantes privadas `BASES = ['sandbox' => 'https://sandbox.flow.cl/api', 'produccion' => 'https://www.flow.cl/api']`
    y `HOSTS_PAGO = ['sandbox' => 'sandbox.flow.cl', 'produccion' => 'www.flow.cl']`; el modo sale **solo** de
    `config()->boolean('sitios.flow.sandbox')`. Ninguna URL ni host viene de la petición. Las claves se leen con
    `config()->string(…)`.
  - si `sitios.flow.api_key` o `sitios.flow.secret_key` están vacíos: `crearCobro` lanza `PasarelaNoDisponible` y
    `consultar` devuelve `null`, **sin** petición.
  - `crearCobro`: si `parse_url(config()->string('sitios.api_url'), PHP_URL_SCHEME) !== 'https'` lanza
    `PasarelaNoDisponible` **sin** petición (Flow nunca notifica en claro). Parámetros `apiKey`, `amount` (entero), `commerceOrder`, `currency = 'CLP'`, `email`, `subject`,
    `urlConfirmation = config()->string('sitios.api_url').'/api/sitios/flow/confirmacion'`,
    `urlReturn = config()->string('sitios.api_url').'/api/sitios/flow/volver'` y `s`;
    `Http::asForm()->acceptJson()->timeout(10)->withoutRedirecting()->post(<base>.'/payment/create', $p)`. Exige
    200, `url` string con `parse_url` → `scheme === 'https'`, `host === HOSTS_PAGO[modo]`, sin `user`/`pass`/`port`;
    `token` string con `^[A-Za-z0-9_-]{8,128}$`; `flowOrder` entero. Todo el cuerpo (la llamada HTTP y la lectura de la respuesta) va dentro de
    `try { … } catch (\Throwable) { … }` (se captura `\Throwable`, no solo `ConnectionException`). Si algo falla (incluida una excepción), registra
    `Log::warning('sitios.flow.fallo', ['operacion' => 'create', 'status' => <código HTTP o 0>])` y lanza
    `PasarelaNoDisponible`.
  - `consultar`: `Http::acceptJson()->timeout(10)->withoutRedirecting()->get(<base>.'/payment/getStatus', ['apiKey' => …, 'token' => $token, 's' => …])`.
    Exige 200, `status` entero en 1..4, `commerceOrder` string, `amount` con `is_int($a) || is_float($a)` (un string se rechaza → `null`; se convierte con
    `(int) round((float) $amount)` solo si `fmod((float) $amount, 1.0) === 0.0`; si trae decimales, `null`),
    `currency` string, `flowOrder` entero. Cualquier otra cosa (incluida cualquier `\Throwable`, capturado igual que en `crearCobro`) → `Log::warning('sitios.flow.fallo', ['operacion' => 'getStatus', 'status' => …])` y `null`.
  - **Nunca** se registra `apiKey`, `secretKey`, `s`, `token`, `email`, la URL ni el cuerpo.
- `filament-admin/app/Providers/AppServiceProvider.php`: `$this->app->bind(PasarelaDePago::class, FlowPasarela::class);`
  agregado al final de `register()`, sin tocar lo existente (planes previos pueden haber agregado bindings).

**Test (primero):** `filament-admin/tests/Feature/Sitios/FlowPasarelaTest.php`

```php
<?php

namespace Tests\Feature\Sitios\FlowPasarelaTest;

use App\Sitios\Pagos\EstadoDePago;
use App\Sitios\Pagos\FirmaFlow;
use App\Sitios\Pagos\FlowPasarela;
use App\Sitios\Pagos\PasarelaNoDisponible;
use Illuminate\Http\Client\Request as PeticionFlow;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;

beforeEach(function (): void {
    config([
        'sitios.flow.api_key' => 'api-prueba', 'sitios.flow.secret_key' => 'secreto-de-prueba',
        'sitios.flow.sandbox' => true, 'sitios.api_url' => 'https://api.sitios.next-ia.cl',
    ]);
    Http::preventStrayRequests(); // ninguna petición real a Flow si el código apunta a otra URL
});

function cobroDePruebaFlow(): \App\Sitios\Pagos\CobroCreado
{
    return app(FlowPasarela::class)->crearCobro('NS-2612-7KQ4PZ-1', 129960, 'Landing NS-2612-7KQ4PZ', 'ana@example.test');
}

it('firma con el vector fijo, sin importar el orden ni el parámetro s', function (): void {
    $vector = '35fba0167882135bbf11d60a7acdb75b223a6bc09387361df520772b8f41456a';
    expect(FirmaFlow::firmar(['amount' => '5000', 'apiKey' => 'XXXX-XXXX-XXXX', 'currency' => 'CLP', 'commerceOrder' => 'NS-2612-7KQ4PZ-1'], 'secreto-de-prueba'))->toBe($vector)
        ->and(FirmaFlow::firmar(['currency' => 'CLP', 'commerceOrder' => 'NS-2612-7KQ4PZ-1', 's' => 'basura', 'apiKey' => 'XXXX-XXXX-XXXX', 'amount' => 5000], 'secreto-de-prueba'))->toBe($vector)
        ->and(FirmaFlow::firmar(['amount' => '5000', 'apiKey' => 'XXXX-XXXX-XXXX', 'currency' => 'CLP', 'commerceOrder' => 'NS-2612-7KQ4PZ-1'], 'otra'))->not->toBe($vector);
});

it('crea el cobro en el sandbox con todos los parámetros firmados', function (): void {
    Http::fake(['sandbox.flow.cl/api/payment/create' => Http::response(['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'tokflow12345', 'flowOrder' => 99])]);
    $cobro = cobroDePruebaFlow();
    expect([$cobro->url, $cobro->token, $cobro->flowOrder])->toBe(['https://sandbox.flow.cl/app/web/pay.php', 'tokflow12345', 99]);
    Http::assertSent(function (PeticionFlow $p): bool {
        $datos = $p->data();
        $claves = array_keys($datos);
        sort($claves);
        if ($claves !== ['amount', 'apiKey', 'commerceOrder', 'currency', 'email', 's', 'subject', 'urlConfirmation', 'urlReturn']) {
            return false; // minimización (Ley 21.719): a Flow solo va el correo, ningún otro dato del contacto
        }
        $esperados = ['apiKey' => 'api-prueba', 'amount' => '129960', 'commerceOrder' => 'NS-2612-7KQ4PZ-1', 'currency' => 'CLP',
            'email' => 'ana@example.test', 'subject' => 'Landing NS-2612-7KQ4PZ',
            'urlConfirmation' => 'https://api.sitios.next-ia.cl/api/sitios/flow/confirmacion',
            'urlReturn' => 'https://api.sitios.next-ia.cl/api/sitios/flow/volver'];
        foreach ($esperados as $k => $v) {
            if ((string) ($datos[$k] ?? '') !== $v) { return false; }
        }

        return $p->method() === 'POST' && $p->url() === 'https://sandbox.flow.cl/api/payment/create'
            && $datos['s'] === FirmaFlow::firmar(array_diff_key($datos, ['s' => true]), 'secreto-de-prueba');
    });
});

it('en producción usa solo el host de producción', function (): void {
    config(['sitios.flow.sandbox' => false]);
    Http::fake(['www.flow.cl/api/payment/create' => Http::response(['url' => 'https://www.flow.cl/app/web/pay.php', 'token' => 'tokflow12345', 'flowOrder' => 1])]);
    cobroDePruebaFlow();
    Http::assertSent(fn (PeticionFlow $p) => $p->url() === 'https://www.flow.cl/api/payment/create');
});

it('rechaza una URL de pago fuera de la lista fija', function (string $url): void {
    Http::fake(['*' => Http::response(['url' => $url, 'token' => 'tokflow12345', 'flowOrder' => 1])]);
    cobroDePruebaFlow();
})->with([
    'otro host' => 'https://evil.test/pay',
    'sin https' => 'http://sandbox.flow.cl/app/web/pay.php',
    'producción estando en sandbox' => 'https://www.flow.cl/app/web/pay.php',
    'usuario en la URL' => 'https://sandbox.flow.cl@evil.test/pay',
    'host que solo empieza igual' => 'https://sandbox.flow.cl.evil.test/pay',
])->throws(PasarelaNoDisponible::class);

it('sin SITIOS_API_URL https no crea el cobro', function (): void {
    config(['sitios.api_url' => 'http://api.test']);
    Http::fake();
    expect(fn () => cobroDePruebaFlow())->toThrow(PasarelaNoDisponible::class);
    Http::assertNothingSent();
});

it('rechaza una respuesta inválida de payment/create', function (\Closure $respuesta): void {
    Http::fake(['sandbox.flow.cl/api/payment/create' => $respuesta()]);
    cobroDePruebaFlow();
})->with([
    'token con caracteres raros' => fn () => fn () => Http::response(['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'tok&x=1#', 'flowOrder' => 1]),
    'token corto' => fn () => fn () => Http::response(['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'abc', 'flowOrder' => 1]),
    'flowOrder como texto' => fn () => fn () => Http::response(['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'tokflow12345', 'flowOrder' => '99']),
    'HTTP 500' => fn () => fn () => Http::response([], 500),
])->throws(PasarelaNoDisponible::class);

it('sin una de las credenciales no llama a Flow', function (string $clave): void {
    config([$clave => '']);
    Http::fake();
    expect(app(FlowPasarela::class)->consultar('tokflow12345'))->toBeNull();
    expect(fn () => cobroDePruebaFlow())->toThrow(PasarelaNoDisponible::class);
    Http::assertNothingSent();
})->with(['sitios.flow.api_key', 'sitios.flow.secret_key']);

it('consulta getStatus firmado y entiende un pago', function (): void {
    Http::fake(['sandbox.flow.cl/api/payment/getStatus*' => Http::response([
        'flowOrder' => 99, 'commerceOrder' => 'NS-2612-7KQ4PZ-1', 'status' => 2, 'amount' => 129960.0, 'currency' => 'CLP',
    ])]);
    $e = app(FlowPasarela::class)->consultar('tokflow12345');
    expect($e)->toEqual(new EstadoDePago('NS-2612-7KQ4PZ-1', EstadoDePago::PAGADA, 129960, 'CLP', 99));
    Http::assertSent(function (PeticionFlow $p): bool {
        parse_str((string) parse_url($p->url(), PHP_URL_QUERY), $q);

        return $p->method() === 'GET' && str_starts_with($p->url(), 'https://sandbox.flow.cl/api/payment/getStatus?')
            && $q['apiKey'] === 'api-prueba' && $q['token'] === 'tokflow12345'
            && $q['s'] === FirmaFlow::firmar(['apiKey' => 'api-prueba', 'token' => 'tokflow12345'], 'secreto-de-prueba');
    });
});

it('ante una respuesta rara de getStatus devuelve null', function (mixed $respuesta): void {
    Http::fake(['*' => $respuesta]);
    expect(app(FlowPasarela::class)->consultar('tokflow12345'))->toBeNull();
})->with([
    'error 500' => fn () => Http::response(['code' => 500], 500),
    'estado desconocido' => fn () => Http::response(['flowOrder' => 1, 'commerceOrder' => 'x', 'status' => 7, 'amount' => 1, 'currency' => 'CLP']),
    'monto con decimales' => fn () => Http::response(['flowOrder' => 1, 'commerceOrder' => 'x', 'status' => 2, 'amount' => 10.5, 'currency' => 'CLP']),
    'sin commerceOrder' => fn () => Http::response(['flowOrder' => 1, 'status' => 2, 'amount' => 1, 'currency' => 'CLP']),
    'no es JSON' => fn () => Http::response('<html>', 200),
    'responde 302' => fn () => Http::response('', 302, ['Location' => 'https://evil.test']), // solo prueba que un 302 no es 200; `withoutRedirecting()` no se prueba con Http::fake
]);

it('ante una caída de red devuelve null', function (): void {
    Http::fake(['*' => Http::failedConnection()]); // Laravel 13: lanza ConnectionException dentro del cliente
    expect(app(FlowPasarela::class)->consultar('tokflow12345'))->toBeNull();
});

it('no deja secretos, token ni correo en los logs', function (): void {
    $registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$registros): void {
        $registros[] = $m->message.' '.json_encode($m->context);
    });
    Http::fake(['*' => Http::response(['code' => 500, 'message' => 'error'], 500)]);
    try { cobroDePruebaFlow(); } catch (PasarelaNoDisponible) {}
    app(FlowPasarela::class)->consultar('tokflow12345');
    $todo = implode("\n", $registros);
    expect($registros)->not->toBeEmpty()
        ->and($todo)->not->toContain('secreto-de-prueba')->not->toContain('api-prueba')
        ->not->toContain('tokflow12345')->not->toContain('ana@example.test')->not->toContain('flow.cl');
});
```

Cuenta: 1 + 1 + 1 + 5 + 1 + 4 + 2 + 1 + 6 + 1 + 1 = **24 casos**.

**Verificación:**

```
bash $S/verificar.sh sitios-pago-flow 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/FlowPasarelaTest.php"'
bash $S/verificar.sh sitios-pago-flow 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/FlowPasarelaTest.php"'
```

Además, en verde: `bash $S/verificar.sh sitios-pago-flow 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConfiguracionTest.php"'`.

Rojo: falla porque `FirmaFlow` no existe. Verde: `25 passed` y `ConfiguracionTest` sin fallos.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-pago-flow 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add -- filament-admin/app/Sitios/Pagos filament-admin/tests/Feature/Sitios/FlowPasarelaTest.php` y
`git commit --only -m "feat(sitios): adaptador de Flow con firma HMAC y hosts fijos" -- filament-admin/app/Sitios/Pagos filament-admin/app/Providers/AppServiceProvider.php filament-admin/config/sitios.php filament-admin/.env.example .env.example filament-admin/tests/Feature/Sitios/ConfiguracionTest.php filament-admin/tests/Feature/Sitios/FlowPasarelaTest.php`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero; igual en cada tarea).

## Tarea 2: tabla `sitios_pagos` y `POST /api/sitios/cotizaciones/{codigo}/pagar`

**Archivos:**

- `filament-admin/database/migrations/2026_12_11_000201_create_sitios_pagos_table.php`: `id`; `cotizacion_id`
  `foreignId()->constrained('sitios_cotizaciones')->restrictOnDelete()`; `commerce_order` string(40) único;
  `amount` unsignedInteger; `gateway` string(10) default `flow`; `gateway_token_hash` char(64) nullable indexado (no único: Flow podría repetir un token entre intentos y el vínculo se comprueba junto con `commerce_order`);
  `flow_order` unsignedBigInteger nullable; `status` string(12) default `creado` (`creado|pagado|rechazado|anulado`);
  `confirmed_at` timestamp nullable; timestamps.
- `filament-admin/app/Models/SitiosPago.php`: `$table = 'sitios_pagos'`, `$fillable` explícito, casts enteros y
  `confirmed_at` → `datetime`, `cotizacion(): BelongsTo`. `SitiosCotizacion` gana `pagos(): HasMany` (única
  línea agregada a ese modelo).
- `filament-admin/app/Sitios/Cotizador/LocalizadorDeCotizacion.php`:
  `public static function conToken(string $codigo, ?string $token): ?SitiosCotizacion` con la lógica de
  localización de la Tarea 4 de `sitios-cotizador` (formato del código, `TokenDeAcceso::coincide` siempre).
  `CotizacionController::show` y `aceptar` pasan a usarla (refactor sin cambio de comportamiento:
  `AccesoACotizacionTest.php` sigue verde).
- `filament-admin/app/Http/Controllers/Api/Sitios/PagoController.php`, `pagar(Request $r, string $codigo)`:
  1. `LocalizadorDeCotizacion::conToken` nulo → `404 {"message":"Cotización no encontrada."}`.
  2. `status` fuera de `aceptada|pago_pendiente`, o `charge_now` nulo o 0 → `409 {"message":"La cotización no se puede pagar en su estado actual."}`.
  3. `contact_email` nulo (purgado) → `409 {"message":"Los datos de contacto ya no están: pide una nueva cotización."}`.
  4. 5 intentos ya creados → `409 {"message":"Demasiados intentos de pago: escríbenos con tu código."}`. Cuentan
     **todas** las filas de `sitios_pagos` de la cotización, también las `anulado` por caída de Flow: es el tope
     antiabuso (cada intento es una llamada firmada a Flow); tras cinco caídas el cliente escribe con su código.
  5. Crea el intento `creado` con `commerce_order = "{code}-{n}"` (n = intentos previos + 1) y `amount = charge_now`.
     **Los pasos 2 a 5 van en una sola `DB::transaction`**: dentro,
     `$c = SitiosCotizacion::whereKey($c->id)->lockForUpdate()->firstOrFail()` y, sobre esa fila bloqueada, se
     revisan estado, correo y conteo y se inserta el intento (dos POST simultáneos no calculan el mismo `n`: ni 500
     por el índice único ni tope saltado). La llamada de red (paso 6) va **fuera** de esa transacción.
  6. `PasarelaDePago::crearCobro($commerceOrder, $amount, "{$nombre} {$code}", $contact_email)`, con
     `$s = app(Catalogo::class)->servicio($c->service_code); $nombre = is_string($s['nombre'] ?? null) ? $s['nombre'] : $c->service_code;`
     (igual que `EnviarCotizacionPorCorreo`).
     `PasarelaNoDisponible` → intento `anulado` y `503 {"message":"No pudimos iniciar el pago. Intenta de nuevo en unos minutos."}`.
  7. Éxito: guarda `gateway_token_hash = hash('sha256', token)` y `flow_order`; el paso a `pago_pendiente` es un
     update condicional y atómico, `SitiosCotizacion::whereKey($c->id)->where('status', 'aceptada')->update(['status' => 'pago_pendiente'])`
     (no pisa una `pagada` que entró en paralelo, no dispara `updating` ni toca columnas congeladas); evento `pago_iniciado` con `['commerce_order' => …, 'amount' => …]`;
     `200 {"data":{"url": <url de Flow>, "token": <token de Flow>}}`.
- `filament-admin/routes/api.php`: **agregar al final**:

```php
Route::post('/sitios/cotizaciones/{codigo}/pagar', [\App\Http\Controllers\Api\Sitios\PagoController::class, 'pagar'])
    ->middleware([\App\Http\Middleware\OrigenSitios::class, 'throttle:sitios-cotizacion'])
    ->name('api.sitios.cotizaciones.pagar');
```

**Test (primero):** `filament-admin/tests/Feature/Sitios/IniciarPagoTest.php`

```php
<?php

namespace Tests\Feature\Sitios\IniciarPagoTest;

use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Models\SitiosPago;
use Illuminate\Http\Client\Request as PeticionFlow;
use Illuminate\Support\Facades\Http;

const TOKEN_COTIZACION_PAGO = 'a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2';

function cotizacionAceptadaParaPagar(array $cambios = []): SitiosCotizacion
{
    return SitiosCotizacion::create(array_merge([
        'uuid' => (string) str()->uuid(), 'code' => 'NS-2612-AAAAAA', 'token_hash' => hash('sha256', TOKEN_COTIZACION_PAGO),
        'service_code' => 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [], 'payment_mode' => 'total',
        'lines' => [['concepto' => 'Landing', 'cantidad' => 1, 'unitario' => 129960, 'subtotal' => 129960]],
        'total' => 129960, 'net' => 109210, 'vat' => 20750, 'charge_now' => 129960, 'status' => 'aceptada',
        'valid_until' => now()->addDays(10)->toDateString(), 'plazo_min' => 3, 'plazo_max' => 5,
        'contact_name' => 'Ana Demo', 'contact_email' => 'ana.demo@example.test', 'email_index' => str_repeat('c', 64),
        'privacy_version' => 'sitios-v1', 'terms_version' => 'sitios-v1', 'portfolio_consent' => true,
        'ip_hash' => str_repeat('b', 64), 'purge_after' => now()->addDays(90)->toDateString(),
    ], $cambios));
}

function pagarHttp(string $codigo = 'NS-2612-AAAAAA', ?string $token = TOKEN_COTIZACION_PAGO, string $origen = 'https://sitios.next-ia.cl')
{
    $h = ['Origin' => $origen];
    if ($token !== null) { $h['X-Cotizacion-Token'] = $token; }

    return test()->withHeaders($h)->postJson("/api/sitios/cotizaciones/{$codigo}/pagar");
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'], 'sitios.flow.api_key' => 'api-prueba',
        'sitios.flow.secret_key' => 'secreto-de-prueba', 'sitios.flow.sandbox' => true,
        'sitios.api_url' => 'https://api.sitios.next-ia.cl', 'sitios.api.proxies_confiables' => [],
    ]);
    Http::preventStrayRequests();
});

/** Un solo Http::fake por test: el primer stub registrado gana, así que no se registra en beforeEach. */
function flowCreaBien(): void
{
    Http::fake(['sandbox.flow.cl/api/payment/create' => Http::response(['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'tokflow12345', 'flowOrder' => 99])]);
}

it('crea el intento, cobra charge_now y deja la cotización pendiente de pago', function (): void {
    flowCreaBien();
    $c = cotizacionAceptadaParaPagar();
    pagarHttp()->assertOk()->assertExactJson(['data' => ['url' => 'https://sandbox.flow.cl/app/web/pay.php', 'token' => 'tokflow12345']]);
    $p = SitiosPago::sole();
    expect([$p->commerce_order, $p->amount, $p->status, $p->flow_order])->toBe(['NS-2612-AAAAAA-1', 129960, 'creado', 99])
        ->and($p->gateway_token_hash)->toBe(hash('sha256', 'tokflow12345'))
        ->and($c->fresh()->status)->toBe('pago_pendiente')
        ->and(SitiosCotizacionEvento::where('type', 'pago_iniciado')->value('data'))->toBe(['commerce_order' => 'NS-2612-AAAAAA-1', 'amount' => 129960]);
    Http::assertSent(fn (PeticionFlow $r) => (string) $r['amount'] === '129960' && $r['email'] === 'ana.demo@example.test'
        && $r['subject'] === 'Landing NS-2612-AAAAAA');
});

it('en modo mitad cobra solo el anticipo', function (): void {
    flowCreaBien();
    cotizacionAceptadaParaPagar(['service_code' => 'mvp', 'payment_mode' => 'mitad', 'total' => 490000, 'net' => 411765, 'vat' => 78235, 'charge_now' => 245000]);
    pagarHttp()->assertOk();
    expect(SitiosPago::sole()->amount)->toBe(245000);
    Http::assertSent(fn (PeticionFlow $r) => (string) $r['amount'] === '245000' && $r['subject'] === 'MVP con Supabase NS-2612-AAAAAA');
});

it('responde 404 uniforme sin token válido', function (): void {
    flowCreaBien();
    cotizacionAceptadaParaPagar();
    pagarHttp(token: null)->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
    pagarHttp(token: str_repeat('f', 64))->assertStatus(404)->assertExactJson(['message' => 'Cotización no encontrada.']);
    expect(SitiosPago::count())->toBe(0);
    Http::assertNothingSent();
});

it('no cobra una cotización emitida, pagada o purgada', function (): void {
    flowCreaBien();
    $c = cotizacionAceptadaParaPagar(['status' => 'emitida']);
    pagarHttp()->assertStatus(409);
    $c->update(['status' => 'pagada']);
    pagarHttp()->assertStatus(409);
    cotizacionAceptadaParaPagar(['code' => 'NS-2612-BBBBBB', 'contact_email' => null]);
    pagarHttp('NS-2612-BBBBBB')->assertStatus(409)->assertJsonPath('message', 'Los datos de contacto ya no están: pide una nueva cotización.');
    cotizacionAceptadaParaPagar(['code' => 'NS-2612-CCCCCC', 'service_code' => 'demo', 'payment_mode' => 'sin_pago', 'charge_now' => null, 'total' => 0]);
    pagarHttp('NS-2612-CCCCCC')->assertStatus(409);
    Http::assertNothingSent();
});

it('numera los intentos y corta en el quinto', function (): void {
    flowCreaBien();
    cotizacionAceptadaParaPagar();
    foreach (range(1, 5) as $_) {
        pagarHttp()->assertOk();
    }
    expect(SitiosPago::orderBy('id')->pluck('commerce_order')->last())->toBe('NS-2612-AAAAAA-5');
    pagarHttp()->assertStatus(409)->assertJsonPath('message', 'Demasiados intentos de pago: escríbenos con tu código.');
});

it('dos pagos seguidos crean los intentos 1 y 2 sin error', function (): void {
    flowCreaBien();
    cotizacionAceptadaParaPagar();
    pagarHttp()->assertOk();
    pagarHttp()->assertOk();
    expect(SitiosPago::orderBy('id')->pluck('commerce_order')->all())->toBe(['NS-2612-AAAAAA-1', 'NS-2612-AAAAAA-2']);
});

it('los intentos anulados por caída de Flow cuentan para el tope', function (): void {
    Http::fake(['*' => Http::response(['code' => 500], 500)]);
    cotizacionAceptadaParaPagar();
    foreach (range(1, 5) as $_) {
        pagarHttp()->assertStatus(503);
    }
    pagarHttp()->assertStatus(409)->assertJsonPath('message', 'Demasiados intentos de pago: escríbenos con tu código.');
    expect(SitiosPago::where('status', 'anulado')->count())->toBe(5);
});

it('si Flow no responde, anula el intento y no cambia la cotización', function (): void {
    Http::fake(['*' => Http::response(['code' => 500], 500)]);
    $c = cotizacionAceptadaParaPagar();
    pagarHttp()->assertStatus(503);
    expect(SitiosPago::sole()->status)->toBe('anulado')->and($c->fresh()->status)->toBe('aceptada');
});

it('exige el origen del sitio', function (): void {
    flowCreaBien();
    cotizacionAceptadaParaPagar();
    pagarHttp(origen: 'https://malicioso.test')->assertStatus(403);
    expect(SitiosPago::count())->toBe(0);
});
```

**Verificación:** rojo y verde de `IniciarPagoTest.php` y, en verde, también `AccesoACotizacionTest.php`
(refactor del localizador):
`bash $S/verificar.sh sitios-pago-flow 2 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/IniciarPagoTest.php tests/Feature/Sitios/AccesoACotizacionTest.php tests/Feature/Sitios/CotizacionModeloTest.php"'`
→ verde `31 passed` (9 + 11 + 11; `CotizacionModeloTest` porque la tarea agrega `pagos()` a `SitiosCotizacion`).

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-pago-flow 2 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): iniciar el cobro de una cotización aceptada con Flow" -- filament-admin/database/migrations/2026_12_11_000201_create_sitios_pagos_table.php filament-admin/app/Models/SitiosPago.php filament-admin/app/Models/SitiosCotizacion.php filament-admin/app/Sitios/Cotizador/LocalizadorDeCotizacion.php filament-admin/app/Http/Controllers/Api/Sitios/CotizacionController.php filament-admin/app/Http/Controllers/Api/Sitios/PagoController.php filament-admin/routes/api.php filament-admin/tests/Feature/Sitios/IniciarPagoTest.php`.

## Tarea 3: confirmación por webhook (re-consulta siempre), idempotencia y retorno 303

**Archivos:**

- `filament-admin/app/Jobs/Sitios/VerificarPagoFlow.php`: `implements ShouldQueue, ShouldBeEncrypted, ShouldBeUniqueUntilProcessing`
  (`uniqueId(): string` = `hash('sha256', $this->token)`, `public int $uniqueFor = 1800;`: quien tenga un token
  válido no puede tener más de una verificación **en cola** a la vez ni gastar la cuota de Flow con nuestra
  `apiKey`; el lock se suelta al **empezar** `handle`, así una notificación que llega mientras otra verificación
  corre sí se encola y no se pierde; la idempotencia la dan los `lockForUpdate` y el corte por `pagado`);
  `use Dispatchable, InteractsWithQueue, Queueable;`; `public int $tries = 6;`; constructor
  `(public readonly string $token)`; `handle(PasarelaDePago $pasarela)`:
  1. `$e = $pasarela->consultar($this->token)`; `null` (Flow o la red caídos) → `$this->release(300)` y termina:
     reintenta hasta 6 veces en ~30 min, así una caída justo al llegar la notificación no pierde la confirmación.
     Si se agotan: `public function failed(?\Throwable $e): void { Log::warning('sitios.flow.verificacion_agotada', ['token_sha256' => hash('sha256', $this->token)]); }`
     (nunca el token en claro; el trabajo queda en `failed_jobs`).
  2. `$p = SitiosPago::where('commerce_order', $e->commerceOrder)->first()`; nulo → termina.
  3. `hash_equals((string) $p->gateway_token_hash, hash('sha256', $this->token))` falso → termina (el token debe ser
     el de **ese** intento).
  4. `DB::transaction` que bloquea **en este orden** (el mismo que `pagar`, sin riesgo de deadlock): primero
     `SitiosCotizacion::whereKey($p->cotizacion_id)->lockForUpdate()->firstOrFail()`, después
     `SitiosPago::whereKey($p->id)->lockForUpdate()->firstOrFail()`. Si el intento ya está `pagado` → termina
     (idempotencia: es lo único que corta). Un intento `rechazado` o `anulado` **sigue**: si Flow informa después
     un 2 con el mismo token, el dinero entró y se confirma.
  5. `status` 1 → termina sin cambios. 3 y 4 solo cambian un intento `creado`: 3 → `rechazado` + evento
     `pago_rechazado`; 4 → `anulado` + evento `pago_anulado`; sobre un intento ya `rechazado`/`anulado` no hacen nada.
  6. `status` 2: exige `$e->amount === $p->amount` y `$e->currency === 'CLP'`; si no,
     `Log::warning('sitios.flow.monto_distinto', ['pago_id' => $p->id])` y, dentro de la transacción, si NO existe ya
     un evento `pago_revisar` con ese `commerce_order` en esa cotización: crea el evento `pago_revisar` con
     `['commerce_order' => …, 'amount' => $e->amount, 'currency' => $e->currency, 'flow_order' => …]` y devuelve
     `AvisarCotizacion($code, $nombre, 'pago_revisar', null, null)` en la lista de trabajos (Flow dice que el dinero
     entró y no cuadra: César concilia a mano); si ya existe, no avisa de nuevo. Termina. Si coincide, **siempre**
     (el dinero entró): intento `pagado`, `confirmed_at = now()`, `flow_order`. Luego, según la cotización:
     - `aceptada` o `pago_pendiente`: evento `pago_confirmado` con `['commerce_order', 'amount', 'flow_order']`;
       pasa a `anticipo_pagado` (modo `mitad`) o `pagada` (modo `total`), `purge_after = today()->addYears(6)`
       (respaldo tributario, spec §7); se despachan `AvisarCotizacion($code, $nombre, 'pago', null, null)` y
       `EnviarConfirmacionDePago($id)`.
     - **cualquier otro estado** (`pagada`, `anticipo_pagado`, `anulada`, `vencida`…): evento `pago_duplicado` con
       los mismos datos, se despacha `AvisarCotizacion($code, $nombre, 'pago_duplicado', null, null)`, **no** se
       encola `EnviarConfirmacionDePago` y la cotización no cambia de estado.
     Cómo se despacha «tras el commit», textualmente: el closure de `DB::transaction(...)` **devuelve** la lista de
     trabajos a despachar y se despachan **después** de que `DB::transaction` vuelve (ni `DB::afterCommit` ni
     `->afterCommit()`).
     `$nombre` sale de `$s = app(Catalogo::class)->servicio($c->service_code); $nombre = is_string($s['nombre'] ?? null) ? $s['nombre'] : $c->service_code;`.
- `filament-admin/app/Jobs/Sitios/AvisarCotizacion.php`: **agregar** tres plantillas:
  `pago` → `Pago confirmado {codigo}: {servicio}` (spec §6.5) y
  `pago_duplicado` → `Pago duplicado {codigo}: {servicio} (revisar devolución)` y
  `pago_revisar` → `Pago a revisar {codigo}: {servicio} (monto o moneda no coinciden)` (tres plantillas en total).
- `filament-admin/app/Mail/Sitios/PagoRecibido.php`: `public function __construct(public string $codigo, public string $servicio, public string $monto, public int $plazoMin, public int $plazoMax)`
  (`$monto` ya viene formateado con `Montos::clp(...)`); asunto `Recibimos tu pago: {codigo}`; `attachments()`
  devuelve `[]`; vista de texto `resources/views/mail/sitios/pago.blade.php` con el servicio, el monto pagado, el
  plazo «{min} a {max} días hábiles» (o «{min} días hábiles» si son iguales) y la línea
  `[PENDIENTE CÉSAR: qué material enviar y a quién]`) y `filament-admin/app/Jobs/Sitios/EnviarConfirmacionDePago.php`
  (`ShouldQueue`, `use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;`, constructor
  `(public readonly int $cotizacionId)`; `handle()`: `$c = SitiosCotizacion::find(…)`, nada si es `null` o
  `contact_email === null`; si `$c->pagos()->where('status', 'pagado')->latest('id')->first()` es `null`, `return`
  sin correo; el monto pagado es el `amount` de ese último intento `pagado`, formateado con
  `Montos::clp`; el nombre del servicio sale de `app(Catalogo::class)->servicio($c->service_code)['nombre']` con
  respaldo a `service_code`, igual que `EnviarCotizacionPorCorreo`).
- `PagoController::confirmacion(Request $r)`: si `token` es string con `^[A-Za-z0-9_-]{8,128}$` **y**
  `SitiosPago::where('gateway_token_hash', hash('sha256', $token))->whereIn('status', ['creado', 'rechazado', 'anulado'])->exists()`
  (un intento `pagado` ya no necesita nada), despacha **textualmente** `VerificarPagoFlow::dispatch($token);` (la
  unicidad se toma en `PendingDispatch`: prohibido `Bus::dispatch()`, `Queue::push()` o `dispatch_sync()`;
  un token desconocido no provoca ninguna llamada firmada a Flow ni ocupa la cola. **Siempre** `200` con cuerpo `OK` (sin oráculo: el mismo para token desconocido o mal
  formado). No lee ningún otro campo del cuerpo.
- `PagoController::volver(Request $r)`: el mismo despacho condicionado (formato **y** intento `creado|rechazado|anulado` con ese hash) y `redirect()->away(config()->string('sitios.sitio_url').'/cotizacion/?retorno=flow', 303)`
  (destino fijo: ningún parámetro de la petición entra en la URL, sin redirección abierta).
  No muestra estado (la vuelta no está firmada).
- `docs/CONTRATO-SITIOS.md` (de `sitios-cotizador`): agregar `POST /api/sitios/cotizaciones/{codigo}/pagar`
  (cabecera `X-Cotizacion-Token`; 200 `{"data":{"url","token"}}`, 404, 409 ×3 con sus mensajes exactos, 403 de
  origen, 429, 503) y `/api/sitios/flow/confirmacion` (POST, siempre `200 OK`) y `/api/sitios/flow/volver` (GET y
  POST, siempre `303` a `/cotizacion/?retorno=flow`). Nota del contrato: la isla no muestra el botón de pago al volver de Flow
  (`?retorno=flow`); aun así, con un intento todavía vivo, un segundo `pagar` (desde una carga normal) crea otro intento; si el cliente paga los dos, el segundo se registra como `pago_duplicado` (aviso a
  César) y la devolución es manual en el panel de Flow.
- `docs/ESTADO.md`: una viñeta «Pagos con Flow» con los prerrequisitos de despliegue: `SITIOS_API_URL` pública por
  el túnel, credenciales de Flow en `.env`, worker de cola activo (sin él no se confirma ningún pago), prueba manual
  contra el sandbox de Flow, en producción `SITIOS_FLOW_SANDBOX=false` (literal; por omisión vale `true` y los pagos
  irían al sandbox) y `SITIOS_API_URL` https al host público del túnel, y revisar `failed_jobs` (una verificación
  que agota sus reintentos queda ahí y en el log `sitios.flow.verificacion_agotada`); el riesgo Ley 21.719: las cotizaciones `pago_pendiente` cuyo pago nunca se confirma
  conservan el correo sin plazo de purga `[PENDIENTE CÉSAR: plazo de retención de aceptadas no pagadas]`; y el
  riesgo de doble cobro (dos intentos pagados): se detecta como `pago_duplicado` y se devuelve a mano en Flow; y que
  la purga de las cotizaciones pagadas al cumplirse su `purge_after` (6 años) **no existe todavía**:
  `[PENDIENTE CÉSAR: purga de cotizaciones pagadas a los 6 años]`; y que `/api/sitios/flow/volver` acepta GET con
  `?token=` (la documentación de Flow no fija el método de `urlReturn`): los registros de acceso de `cloudflared` y
  del proxy para esa ruta deben omitir la query string.
- `filament-admin/app/Providers/AppServiceProvider.php`: método privado `limitarFlowSitios()`, llamado como última línea
  de `boot()`, siguiendo el patrón de `limitarCotizacionesSitios()` (sin depender de números de línea), con
  `RateLimiter::for('sitios-flow', fn (Request $r): Limit => Limit::perMinute(120)->by('sitios-flow:min:'.hash_hmac('sha256', IpCliente::clave($r), config()->string('app.key'))))`
  (un solo límite; las llamadas de Flow vienen de pocas IPs y no pueden perderse por un límite bajo).
- `filament-admin/routes/api.php`: **agregar al final** (sin `OrigenSitios`: la llamada es servidor a servidor y la
  vuelta es una navegación desde Flow):

```php
Route::prefix('sitios/flow')->middleware('throttle:sitios-flow')->group(function (): void {
    Route::post('/confirmacion', [\App\Http\Controllers\Api\Sitios\PagoController::class, 'confirmacion'])->name('api.sitios.flow.confirmacion');
    Route::match(['get', 'post'], '/volver', [\App\Http\Controllers\Api\Sitios\PagoController::class, 'volver'])->name('api.sitios.flow.volver');
});
```

**Test (primero):** `filament-admin/tests/Feature/Sitios/ConfirmacionFlowTest.php`

```php
<?php

namespace Tests\Feature\Sitios\ConfirmacionFlowTest;

use App\Jobs\Sitios\AvisarCotizacion;
use App\Jobs\Sitios\EnviarConfirmacionDePago;
use App\Jobs\Sitios\VerificarPagoFlow;
use App\Mail\Sitios\PagoRecibido;
use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Models\SitiosPago;
use App\Sitios\Pagos\FirmaFlow;
use App\Sitios\Pagos\PasarelaDePago;
use Illuminate\Http\Client\Request as PeticionFlow;
use Illuminate\Http\Request;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\RateLimiter;

function cotizacionConIntentoFlow(string $modo = 'total', int $cobro = 129960, string $estado = 'pago_pendiente'): SitiosPago
{
    $c = SitiosCotizacion::create([
        'uuid' => (string) str()->uuid(), 'code' => 'NS-2612-AAAAAA', 'token_hash' => str_repeat('d', 64),
        'service_code' => $modo === 'mitad' ? 'mvp' : 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [],
        'lines' => [], 'payment_mode' => $modo, 'total' => $modo === 'mitad' ? 490000 : $cobro, 'net' => 1, 'vat' => 1,
        'charge_now' => $cobro, 'status' => $estado, 'valid_until' => now()->addDays(10)->toDateString(),
        'plazo_min' => 3, 'plazo_max' => 5, 'contact_name' => 'Ana Demo', 'contact_email' => 'ana.demo@example.test',
        'email_index' => str_repeat('c', 64), 'privacy_version' => 'sitios-v1', 'terms_version' => 'sitios-v1',
        'portfolio_consent' => true, 'ip_hash' => str_repeat('b', 64), 'purge_after' => now()->addDays(90)->toDateString(),
    ]);

    return SitiosPago::create(['cotizacion_id' => $c->id, 'commerce_order' => 'NS-2612-AAAAAA-1', 'amount' => $cobro,
        'gateway' => 'flow', 'gateway_token_hash' => hash('sha256', 'tokflow12345'), 'flow_order' => 99, 'status' => 'creado']);
}

function estadoFlowFalso(int $status, int|float $monto = 129960, string $orden = 'NS-2612-AAAAAA-1', string $moneda = 'CLP'): void
{
    Http::fake(['sandbox.flow.cl/api/payment/getStatus*' => Http::response([
        'flowOrder' => 99, 'commerceOrder' => $orden, 'status' => $status, 'amount' => $monto, 'currency' => $moneda,
    ])]);
}

beforeEach(function (): void {
    config([
        'sitios.flow.api_key' => 'api-prueba', 'sitios.flow.secret_key' => 'secreto-de-prueba', 'sitios.flow.sandbox' => true,
        'sitios.sitio_url' => 'https://sitios.next-ia.cl', 'sitios.api.proxies_confiables' => [],
    ]);
    Http::preventStrayRequests();
    Queue::fake([AvisarCotizacion::class, EnviarConfirmacionDePago::class]); // VerificarPagoFlow corre en sync
});

it('confirma un pago solo después de consultar getStatus firmado', function (): void {
    $p = cotizacionConIntentoFlow();
    estadoFlowFalso(2);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk()->assertSeeText('OK');
    $c = $p->cotizacion->fresh();
    expect($p->fresh()->status)->toBe('pagado')
        ->and($p->fresh()->confirmed_at)->not->toBeNull()
        ->and($c->status)->toBe('pagada')
        ->and($c->purge_after->toDateString())->toBe(today()->addYears(6)->toDateString())
        ->and(SitiosCotizacionEvento::where('type', 'pago_confirmado')->value('data'))
            ->toBe(['commerce_order' => 'NS-2612-AAAAAA-1', 'amount' => 129960, 'flow_order' => 99]);
    Http::assertSent(function (PeticionFlow $r): bool {
        parse_str((string) parse_url($r->url(), PHP_URL_QUERY), $q);

        return $q['token'] === 'tokflow12345' && $q['s'] === FirmaFlow::firmar(['apiKey' => 'api-prueba', 'token' => 'tokflow12345'], 'secreto-de-prueba');
    });
    Queue::assertPushed(AvisarCotizacion::class, 1);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'pago' && $j->codigo === 'NS-2612-AAAAAA');
    Queue::assertPushed(EnviarConfirmacionDePago::class, fn (EnviarConfirmacionDePago $j): bool => $j->cotizacionId === $p->cotizacion_id);
    expect(new VerificarPagoFlow('x'))->toBeInstanceOf(\Illuminate\Contracts\Queue\ShouldBeEncrypted::class)
        ->toBeInstanceOf(\Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing::class);
});

it('ignora lo que diga el cuerpo de la notificación', function (): void {
    $p = cotizacionConIntentoFlow();
    estadoFlowFalso(1);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345', 'status' => 2, 'amount' => 129960, 'commerceOrder' => 'NS-2612-AAAAAA-1'])->assertOk();
    expect($p->fresh()->status)->toBe('creado')->and($p->cotizacion->fresh()->status)->toBe('pago_pendiente');
    Queue::assertNothingPushed();
});

it('no confirma con monto distinto, moneda distinta, orden desconocida ni token de otro intento', function (int|float $monto, string $orden, string $token, string $moneda, bool $revisar): void {
    $p = cotizacionConIntentoFlow();
    SitiosPago::create(['cotizacion_id' => $p->cotizacion_id, 'commerce_order' => 'NS-2612-AAAAAA-2', 'amount' => 129960,
        'gateway' => 'flow', 'gateway_token_hash' => hash('sha256', 'tokotro12345'), 'status' => 'creado']);
    estadoFlowFalso(2, $monto, $orden, $moneda);
    $this->post('/api/sitios/flow/confirmacion', ['token' => $token])->assertOk();
    expect($p->fresh()->status)->toBe('creado')->and($p->cotizacion->fresh()->status)->toBe('pago_pendiente');
    Queue::assertNotPushed(EnviarConfirmacionDePago::class);
    if ($revisar) {
        Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j): bool => $j->evento === 'pago_revisar');
    } else {
        Queue::assertNothingPushed();
    }
})->with([
    'monto distinto' => [1000, 'NS-2612-AAAAAA-1', 'tokflow12345', 'CLP', true],
    'moneda distinta' => [129960, 'NS-2612-AAAAAA-1', 'tokflow12345', 'USD', true],
    'orden desconocida' => [129960, 'NS-2612-ZZZZZZ-1', 'tokflow12345', 'CLP', false],
    'token de otro intento' => [129960, 'NS-2612-AAAAAA-1', 'tokotro12345', 'CLP', false],
]);

it('es idempotente ante notificaciones repetidas', function (): void {
    cotizacionConIntentoFlow();
    estadoFlowFalso(2);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    expect(SitiosCotizacionEvento::where('type', 'pago_confirmado')->count())->toBe(1);
    Queue::assertPushed(AvisarCotizacion::class, 1);
});

it('no encola dos verificaciones a la vez para el mismo token', function (): void {
    Queue::fake();
    cotizacionConIntentoFlow();
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    Queue::assertPushed(VerificarPagoFlow::class, 1);
});

it('un rechazo tardío no deshace un intento pagado', function (): void {
    $p = cotizacionConIntentoFlow();
    $p->update(['status' => 'pagado']);
    estadoFlowFalso(3);
    app()->call([new VerificarPagoFlow('tokflow12345'), 'handle']);
    expect($p->fresh()->status)->toBe('pagado')
        ->and(SitiosCotizacionEvento::where('type', 'pago_rechazado')->count())->toBe(0);
});

it('al agotar los reintentos deja rastro sin el token en claro', function (): void {
    $registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$registros): void {
        $registros[] = $m->message.' '.json_encode($m->context);
    });
    (new VerificarPagoFlow('tokflow12345'))->failed(null);
    $todo = implode("\n", $registros);
    expect($todo)->toContain('sitios.flow.verificacion_agotada')
        ->toContain(hash('sha256', 'tokflow12345'))
        ->not->toContain('tokflow12345'); // el hash es hexadecimal: no puede contener el token en claro
});

it('el trabajo es idempotente aunque se ejecute dos veces', function (): void {
    cotizacionConIntentoFlow();
    estadoFlowFalso(2);
    app()->call([new VerificarPagoFlow('tokflow12345'), 'handle']);
    app()->call([new VerificarPagoFlow('tokflow12345'), 'handle']);
    expect(SitiosCotizacionEvento::where('type', 'pago_confirmado')->count())->toBe(1);
    Queue::assertPushed(AvisarCotizacion::class, 1);
});

it('confirma un pago que entra después de un rechazo con el mismo token', function (): void {
    $p = cotizacionConIntentoFlow();
    $p->update(['status' => 'rechazado']);
    estadoFlowFalso(2);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    expect($p->fresh()->status)->toBe('pagado')->and($p->cotizacion->fresh()->status)->toBe('pagada');
});

it('si Flow no responde, el trabajo se reintenta más tarde', function (): void {
    cotizacionConIntentoFlow();
    Http::fake(['*' => Http::response(['code' => 500], 500)]);
    $job = (new VerificarPagoFlow('tokflow12345'))->withFakeQueueInteractions();
    $job->handle(app(PasarelaDePago::class));
    $job->assertReleased(delay: 300);
});

it('en modo mitad deja el anticipo pagado', function (): void {
    $p = cotizacionConIntentoFlow('mitad', 245000);
    estadoFlowFalso(2, 245000);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    expect($p->cotizacion->fresh()->status)->toBe('anticipo_pagado');
});

it('registra rechazos y anulaciones sin tocar la cotización', function (int $status, string $intento, string $evento): void {
    $p = cotizacionConIntentoFlow();
    estadoFlowFalso($status);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    expect($p->fresh()->status)->toBe($intento)
        ->and($p->cotizacion->fresh()->status)->toBe('pago_pendiente')
        ->and(SitiosCotizacionEvento::where('type', $evento)->count())->toBe(1);
})->with([[3, 'rechazado', 'pago_rechazado'], [4, 'anulado', 'pago_anulado']]);

it('ante una caída de Flow responde 200 y no cambia nada', function (): void {
    $p = cotizacionConIntentoFlow();
    Http::fake(['*' => Http::response(['code' => 500], 500)]);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk()->assertSeeText('OK');
    expect($p->fresh()->status)->toBe('creado');
});

it('responde igual a un token mal formado sin llamar a Flow', function (): void {
    Http::fake();
    $this->post('/api/sitios/flow/confirmacion', ['token' => '<script>'])->assertOk()->assertSeeText('OK');
    $this->post('/api/sitios/flow/confirmacion', [])->assertOk()->assertSeeText('OK');
    Http::assertNothingSent();
});

it('avisa un pago duplicado sin cambiar el estado', function (): void {
    $p = cotizacionConIntentoFlow(estado: 'pagada');
    estadoFlowFalso(2);
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokflow12345'])->assertOk();
    expect($p->cotizacion->fresh()->status)->toBe('pagada')
        ->and($p->fresh()->status)->toBe('pagado')
        ->and(SitiosCotizacionEvento::where('type', 'pago_duplicado')->count())->toBe(1);
    Queue::assertPushed(AvisarCotizacion::class, fn (AvisarCotizacion $j) => $j->evento === 'pago_duplicado');
    Queue::assertNotPushed(EnviarConfirmacionDePago::class);
});

it('un token bien formado pero desconocido no llama a Flow ni encola nada', function (): void {
    Queue::fake();
    Http::fake();
    cotizacionConIntentoFlow();
    $this->post('/api/sitios/flow/confirmacion', ['token' => 'tokdesconocido1'])->assertOk()->assertSeeText('OK');
    $this->get('/api/sitios/flow/volver?token=tokdesconocido1')->assertStatus(303);
    Http::assertNothingSent();
    Queue::assertNothingPushed();
});

it('avisa a César del pago y del pago duplicado con su plantilla', function (): void {
    config(['sitios.avisos.telegram_bot_token' => 'TOKEN-PRUEBA', 'sitios.avisos.telegram_chat_id' => '42']);
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => true])]);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'pago', null, null), 'handle']);
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'pago_duplicado', null, null), 'handle']);
    Http::assertSent(fn (PeticionFlow $p): bool => $p['text'] === 'Pago confirmado NS-2612-7KQ4PZ: Landing');
    Http::assertSent(fn (PeticionFlow $p): bool => $p['text'] === 'Pago duplicado NS-2612-7KQ4PZ: Landing (revisar devolución)');
    app()->call([new AvisarCotizacion('NS-2612-7KQ4PZ', 'Landing', 'pago_revisar', null, null), 'handle']);
    Http::assertSent(fn (PeticionFlow $p): bool => $p['text'] === 'Pago a revisar NS-2612-7KQ4PZ: Landing (monto o moneda no coinciden)');
    Http::assertSentCount(3);
});

it('define el límite de Flow por dirección', function (): void {
    $limiter = RateLimiter::limiter('sitios-flow');
    expect($limiter)->not->toBeNull();
    $peticion = Request::create('/api/sitios/flow/confirmacion', 'POST', [], [], [], ['REMOTE_ADDR' => '203.0.113.5']);
    $h = hash_hmac('sha256', '203.0.113.5', config()->string('app.key'));
    $l = $limiter($peticion);
    expect([$l->key, $l->maxAttempts, $l->decaySeconds])->toBe(['sitios-flow:min:'.$h, 120, 60]);
});

it('la vuelta del cliente verifica y responde 303 a la cotización', function (string $metodo): void {
    $p = cotizacionConIntentoFlow();
    estadoFlowFalso(2);
    $this->call($metodo, '/api/sitios/flow/volver', ['token' => 'tokflow12345'])
        ->assertStatus(303)->assertHeader('Location', 'https://sitios.next-ia.cl/cotizacion/?retorno=flow');
    expect($p->cotizacion->fresh()->status)->toBe('pagada');
})->with(['GET', 'POST']);

it('no manda correo sin un intento pagado', function (): void {
    $p = cotizacionConIntentoFlow();
    Mail::fake();
    (new EnviarConfirmacionDePago($p->cotizacion_id))->handle();
    Mail::assertNothingSent();
});

it('manda el correo de pago recibido sin adjuntos', function (): void {
    $p = cotizacionConIntentoFlow();
    $p->update(['status' => 'pagado', 'confirmed_at' => now()]);
    Mail::fake();
    (new EnviarConfirmacionDePago($p->cotizacion_id))->handle();
    Mail::assertSent(PagoRecibido::class, function (PagoRecibido $m): bool {
        $m->assertSeeInText('$129.960');

        return $m->hasTo('ana.demo@example.test') && $m->envelope()->subject === 'Recibimos tu pago: NS-2612-AAAAAA'
            && $m->attachments() === [];
    });
});
```

Cuenta: 1 + 1 + 4 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 2 + 1 + 1 + 1 + 1 + 1 + 1 + 2 + 1 + 1 = **26 casos**.

**Verificación:** rojo con
`bash $S/verificar.sh sitios-pago-flow 3 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConfirmacionFlowTest.php"'`
y verde, incluyendo `CrearCotizacionTest.php` porque esta tarea modifica `AvisarCotizacion.php`:
`bash $S/verificar.sh sitios-pago-flow 3 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConfirmacionFlowTest.php tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/IniciarPagoTest.php tests/Feature/Sitios/FlowPasarelaTest.php"'`
→ verde `79 passed` (27 de `ConfirmacionFlowTest` + 18 de `CrearCotizacionTest` + 9 de `IniciarPagoTest` + 25 de `FlowPasarelaTest`; su caso «avisa a César» con `assertSentCount(4)` no cambia).

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-pago-flow 3 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): confirmar pagos de Flow re-consultando getStatus" -- filament-admin/app/Jobs/Sitios/VerificarPagoFlow.php filament-admin/app/Jobs/Sitios/AvisarCotizacion.php filament-admin/app/Jobs/Sitios/EnviarConfirmacionDePago.php filament-admin/app/Mail/Sitios/PagoRecibido.php filament-admin/resources/views/mail/sitios/pago.blade.php filament-admin/app/Http/Controllers/Api/Sitios/PagoController.php filament-admin/app/Providers/AppServiceProvider.php filament-admin/routes/api.php filament-admin/tests/Feature/Sitios/ConfirmacionFlowTest.php docs/CONTRATO-SITIOS.md docs/ESTADO.md`.

## Tarea 4: botón de pago y retorno en `astro-sitios`

**Archivos:**

- `astro-sitios/src/lib/cotizacion.ts`: no cambia (`sitios-cotizador` ya exporta
  `interpretarRespuesta<T>(r: Response): Promise<Resultado<T>>`, `leerFragmento` y el tipo `Cotizacion`).
- `astro-sitios/src/lib/pago.ts` (nuevo):

```ts
export const HOSTS_FLOW: ReadonlySet<string> = new Set(["www.flow.cl", "sandbox.flow.cl"]);
export const CLAVE_RETORNO = "ns-cotizacion";
export function urlDeFlowPermitida(url: string): boolean;           // https, host en HOSTS_FLOW, sin usuario ni puerto
export function textoBotonPago(c: Cotizacion): string | null;        // estado aceptada|pago_pendiente y cobro_ahora > 0
export async function iniciarPago(codigo: string, token: string, base: string, f?: typeof fetch):
  Promise<Resultado<{ url: string; token: string }>>;                // POST …/pagar, credentials "omit", Accept JSON, X-Cotizacion-Token; usa interpretarRespuesta
export function urlDePagoFlow(url: string, token: string): string | null; // null si !urlDeFlowPermitida(url); si no, new URL(url) con searchParams.set("token", token) → href
export function mostrarBotonPago(c: Cotizacion, search: string): boolean; // textoBotonPago(c) !== null && !new URLSearchParams(search).has("retorno")
export function textoRetorno(estado: EstadoCotizacion | null, consultasHechas: number): string; // pagada|anticipo_pagado → TEXTO_PAGO_CONFIRMADO; si no, TEXTO_CONFIRMANDO
export const TEXTO_CONFIRMANDO = "Estamos confirmando tu pago con Flow. Te llega un correo apenas esté listo, normalmente en minutos. Si pagaste y no te llega en una hora, escríbenos con tu código.";
export const TEXTO_PAGO_CONFIRMADO = "Pago confirmado. Te enviamos un correo con los próximos pasos.";
export function debeSeguirConsultando(estado: EstadoCotizacion | null, consultasHechas: number): boolean; // false si estado es pagada o anticipo_pagado, o si consultasHechas >= 12
export function guardarParaRetorno(codigo: string, token: string, almacen: Pick<Storage, "setItem">): void;
export function recuperarRetorno(almacen: Pick<Storage, "getItem" | "removeItem">): { codigo: string; token: string } | null;
  // lee CLAVE_RETORNO, la borra siempre con removeItem (el token no queda guardado) y valida textualmente con leerFragmento("#" + valor)
```

  `textoBotonPago`: `modo_pago === "mitad"` → `Pagar anticipo de ${clp(cobro_ahora)} con Flow`; si no,
  `Pagar ${clp(cobro_ahora)} con Flow` (copy de la spec §13). `iniciarPago` devuelve `servicio` si la URL
  recibida no pasa `urlDeFlowPermitida`.
- `astro-sitios/src/components/VerCotizacion.tsx`: si `mostrarBotonPago(c, location.search)`, muestra el botón con
  el texto `textoBotonPago(c)`; al
  pulsarlo, mientras la petición está en curso, lleva `aria-disabled="true"` y `aria-busy="true"` y su manejador
  ignora clics (**no** se usa el atributo `disabled`, que saca el foco: WCAG 2.4.3); llama `iniciarPago`, guarda `codigo.token` con
  `guardarParaRetorno(…, sessionStorage)` y navega con `location.assign(urlDePagoFlow(url, token))` (si devuelve
  `null`, se trata como `servicio`). Si `iniciarPago` falla: `conflicto` → el `mensaje` del servidor en un
  `<p role="alert">`; `servicio`, `limite`, `origen` y `red` → su texto en `MENSAJES` de `formularioContacto.ts`,
  en el mismo `<p role="alert">`; `no_encontrada` → «No encontramos esta cotización. Revisa el enlace del correo.»
  (el mismo texto de `VerCotizacion`); `validacion` → `MENSAJES.servicio`; en todos los casos el botón vuelve a
  `aria-disabled="false"` con el foco en él, y el error se anuncia en el `<p role="alert">`. Si la página abre sin fragmento y con `?retorno=flow`, usa `recuperarRetorno(sessionStorage)`,
  restaura el fragmento con, textualmente, `history.replaceState(null, "", "/cotizacion/?retorno=flow#" + codigo + "." + token)`
  (la URL conserva `?retorno=flow`, así una recarga sigue sin botón), muestra «Estamos confirmando tu pago con Flow. Te llega un
  correo apenas esté listo, normalmente en minutos. Si pagaste y no te llega en una hora, escríbenos con tu
  código.» en un `role="status"` y consulta la cotización cada 5 s mientras `debeSeguirConsultando(estado, consultasHechas)` sea `true`
  (como máximo 12 veces o hasta ver `pagada` o `anticipo_pagado`); el `role="status"` muestra
  `textoRetorno(estado, consultasHechas)`. Tras 12 consultas sin confirmación se mantiene `TEXTO_CONFIRMANDO` (que ya
  dice «escríbenos con tu código») y el botón de pago se muestra solo si `mostrarBotonPago(c, location.search)` (la
  isla no tiene otra condición): **con `?retorno=flow` en `location.search` nunca se muestra, haya o no fragmento**
  (con fragmento válido se consulta igual), y así quien ya pagó no paga dos veces mientras el webhook tarda; el
  botón solo aparece en una carga normal del enlace. Sin datos en `sessionStorage` muestra el mismo texto sin consultar.
- `astro-sitios/scripts/csp.mjs`: **no cambia** (ver diagnóstico).
- `astro-sitios/src/lib/politicaRed.ts`: **no cambia** (una navegación de nivel superior no es carga de recursos;
  ampliar `HOSTS_PERMITIDOS` dejaría pasar un `<script src="https://www.flow.cl/…">` futuro). En `pago.ts` los
  hosts se escriben sin esquema, como en `HOSTS_FLOW`.

**Test (primero):** `astro-sitios/tests/pago.test.ts`

```ts
import { describe, expect, it, vi } from "vitest";
import type { Cotizacion } from "../src/lib/cotizacion";
import { CLAVE_RETORNO, debeSeguirConsultando, mostrarBotonPago, TEXTO_CONFIRMANDO, TEXTO_PAGO_CONFIRMADO, textoRetorno, guardarParaRetorno, iniciarPago, recuperarRetorno, textoBotonPago, urlDeFlowPermitida, urlDePagoFlow } from "../src/lib/pago";

const TOKEN = "b".repeat(64);
const cot: Cotizacion = {
  codigo: "NS-2612-7KQ4PZ", estado: "aceptada", servicio: { code: "landing", nombre: "Landing" }, lineas: [],
  neto: 109210, iva: 20750, total: 129960, cobro_ahora: 129960, modo_pago: "total", plazo: { min: 3, max: 5 },
  valida_hasta: "2026-12-25", motivo_revision: null, terminos_version: "sitios-v1", aceptada_en: "2026-12-10T18:42:00-03:00",
};
const respuesta = (status: number, cuerpo: unknown = {}) =>
  vi.fn(async () => new Response(JSON.stringify(cuerpo), { status, headers: { "Content-Type": "application/json" } }));

class AlmacenFalso {
  datos = new Map<string, string>();
  getItem(k: string): string | null { return this.datos.get(k) ?? null; }
  setItem(k: string, v: string): void { this.datos.set(k, v); }
  removeItem(k: string): void { this.datos.delete(k); }
}

describe("pago con Flow", () => {
  it("solo navega a los hosts de Flow por https", () => {
    expect(urlDeFlowPermitida("https://www.flow.cl/app/web/pay.php")).toBe(true);
    expect(urlDeFlowPermitida("https://sandbox.flow.cl/app/web/pay.php")).toBe(true);
    expect(urlDeFlowPermitida("http://www.flow.cl/app/web/pay.php")).toBe(false);
    expect(urlDeFlowPermitida("https://www.flow.cl.evil.test/pay")).toBe(false);
    expect(urlDeFlowPermitida("https://www.flow.cl@evil.test/pay")).toBe(false);
    expect(urlDeFlowPermitida("https://www.flow.cl:8443/pay")).toBe(false);
    expect(urlDeFlowPermitida("no es url")).toBe(false);
  });
  it("arma el texto del botón según el modo", () => {
    expect(textoBotonPago(cot)).toBe("Pagar $129.960 con Flow");
    expect(textoBotonPago({ ...cot, modo_pago: "mitad", total: 490000, cobro_ahora: 245000 })).toBe("Pagar anticipo de $245.000 con Flow");
    expect(textoBotonPago({ ...cot, estado: "emitida" })).toBeNull();
    expect(textoBotonPago({ ...cot, estado: "pagada" })).toBeNull();
    expect(textoBotonPago({ ...cot, estado: "pago_pendiente" })).toBe("Pagar $129.960 con Flow");
    expect(textoBotonPago({ ...cot, cobro_ahora: null })).toBeNull();
    expect(textoBotonPago({ ...cot, cobro_ahora: 0 })).toBeNull();
  });
  it("inicia el pago con el token en la cabecera y rechaza una URL ajena", async () => {
    const f = respuesta(200, { data: { url: "https://sandbox.flow.cl/app/web/pay.php", token: "tokflow12345" } });
    expect(await iniciarPago("NS-2612-7KQ4PZ", TOKEN, "https://api.test", f as unknown as typeof fetch))
      .toEqual({ ok: true, datos: { url: "https://sandbox.flow.cl/app/web/pay.php", token: "tokflow12345" } });
    const llamada = f.mock.calls[0] as unknown as [string, RequestInit] | undefined;
    if (!llamada) throw new Error("no hubo llamada");
    const [url, init] = llamada;
    expect(url).toBe("https://api.test/api/sitios/cotizaciones/NS-2612-7KQ4PZ/pagar");
    expect(url).not.toContain(TOKEN);
    expect(init.method).toBe("POST");
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["X-Cotizacion-Token"]).toBe(TOKEN);
    const mala = respuesta(200, { data: { url: "https://evil.test/pay", token: "x" } });
    expect(await iniciarPago("NS-2612-7KQ4PZ", TOKEN, "https://api.test", mala as unknown as typeof fetch)).toEqual({ ok: false, tipo: "servicio" });
  });
  it("recupera la cotización al volver de Flow solo si el dato es válido", () => {
    const a = new AlmacenFalso();
    guardarParaRetorno("NS-2612-7KQ4PZ", TOKEN, a);
    expect(recuperarRetorno(a)).toEqual({ codigo: "NS-2612-7KQ4PZ", token: TOKEN });
    expect(a.getItem(CLAVE_RETORNO)).toBeNull();
    a.setItem(CLAVE_RETORNO, "NS-2612-7KQ4PZ.corto");
    expect(recuperarRetorno(a)).toBeNull();
    expect(a.getItem(CLAVE_RETORNO)).toBeNull();
    expect(recuperarRetorno(new AlmacenFalso())).toBeNull();
  });
  it("no ofrece pagar al volver de Flow", () => {
    expect(mostrarBotonPago(cot, "")).toBe(true);
    expect(mostrarBotonPago(cot, "?retorno=flow")).toBe(false);
    expect(mostrarBotonPago({ ...cot, estado: "pagada" }, "")).toBe(false);
  });
  it("arma la URL de Flow sin concatenar y conservando la query", () => {
    expect(urlDePagoFlow("https://sandbox.flow.cl/app/web/pay.php", "tok flow&x")).toBe("https://sandbox.flow.cl/app/web/pay.php?token=tok+flow%26x");
    expect(urlDePagoFlow("https://www.flow.cl/app/web/pay.php?a=1", "tokflow12345")).toBe("https://www.flow.cl/app/web/pay.php?a=1&token=tokflow12345");
    expect(urlDePagoFlow("https://evil.test/pay", "tokflow12345")).toBeNull();
  });
  it("deja de consultar al ver el pago o tras 12 consultas", () => {
    expect(debeSeguirConsultando(null, 0)).toBe(true);
    expect(debeSeguirConsultando("pago_pendiente", 11)).toBe(true);
    expect(debeSeguirConsultando("pago_pendiente", 12)).toBe(false);
    expect(debeSeguirConsultando("pagada", 1)).toBe(false);
    expect(debeSeguirConsultando("anticipo_pagado", 1)).toBe(false);
  });
  it("dice si el pago ya se confirmó al volver de Flow", () => {
    expect(textoRetorno("pagada", 3)).toBe(TEXTO_PAGO_CONFIRMADO);
    expect(textoRetorno("anticipo_pagado", 3)).toBe(TEXTO_PAGO_CONFIRMADO);
    expect(textoRetorno("pago_pendiente", 12)).toBe(TEXTO_CONFIRMANDO);
    expect(textoRetorno(null, 0)).toBe(TEXTO_CONFIRMANDO);
  });
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-pago-flow 4 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- pago'
bash $S/verificar.sh sitios-pago-flow 4 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-pago-flow 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-pago-flow 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-pago-flow 4 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: `src/lib/pago.ts` no existe. Verde: build en 0, toda la suite de Vitest en verde (`pago.test.ts` aporta 8
casos; `cotizacion.test.ts` y `politicaRed.test.ts` siguen verdes), `test:dist` en verde (la CSP no cambia:
`publicadoContacto.dist.ts` sigue verde tal cual) y typecheck sin errores.

**Revisión en vivo (UI, después del verde):** con ese build,
`~/bin/carga-segura astro-preview -- npm --prefix astro-sitios run preview -- --port 4329`; captura **obligatoria**
solo de `/cotizacion/?retorno=flow` (sin datos en `sessionStorage` muestra `TEXTO_CONFIRMANDO` sin consultar) en
1280×800 y 390×844, claro y oscuro, en `.superpowers/minimax/sitios-pago-flow/capturas/` (no se commitean), con el
mensaje recorrido por teclado. En `capturas/notas.md` se anota que **el botón de pago queda sin verificar en vivo**
por falta de API con una cotización real (lo cubren `pago.test.ts` y la prueba manual contra el sandbox de
`docs/ESTADO.md`). Sin navegador en el entorno: anotarlo en `bloqueo.md` y seguir.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): botón de pago con Flow y retorno" -- astro-sitios/src/lib/pago.ts astro-sitios/src/components/VerCotizacion.tsx astro-sitios/tests/pago.test.ts`.

## Verificación final

```
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Sitios app/Models/SitiosPago.php app/Models/SitiosCotizacion.php app/Http/Controllers/Api/Sitios app/Jobs/Sitios app/Mail/Sitios app/Providers/AppServiceProvider.php config/sitios.php routes/api.php database/migrations/2026_12_11_000201_create_sitios_pagos_table.php tests/Feature/Sitios/FlowPasarelaTest.php tests/Feature/Sitios/IniciarPagoTest.php tests/Feature/Sitios/ConfirmacionFlowTest.php tests/Feature/Sitios/ConfiguracionTest.php"'
bash $S/verificar.sh sitios-pago-flow final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-pago-flow final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-pago-flow final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-pago-flow/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-pago-flow final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-pago-flow/base.txt)" .'
bash $S/verificar.sh sitios-pago-flow final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-pago-flow/base.txt)" .'
```

## Respuesta a la crítica

**Histórico: las cifras vigentes (casos y `passed`) son las de cada `## Tarea`; las de esta sección pueden estar
superadas por rondas posteriores.**

Ronda 1 (opus, 18 objeciones). Se aceptaron todas:
- 1 y 9: pasos 2-5 de `pagar` en una transacción con `lockForUpdate` sobre la cotización; el tope cuenta todas las
  filas, también las `anulado`; casos nuevos «dos pagos seguidos» y «cinco caídas y luego 409» (`IniciarPagoTest` 9).
- 2: el webhook y la vuelta solo encolan si existe un intento `creado` con ese hash; caso nuevo con token desconocido.
- 3: un `status 2` con monto correcto siempre deja el intento `pagado`; fuera de `aceptada|pago_pendiente` es
  `pago_duplicado`, sin correo de confirmación ni cambio de estado; el test lo comprueba.
- 4 y 11: casos nuevos para las dos plantillas de Telegram y para el limitador `sitios-flow`
  (`ConfirmacionFlowTest` sube a 18).
- 5: sin cambio de CSP: navegación con `location.assign(urlDePagoFlow(...))`; se quitan `csp.mjs` y `pago.dist.ts`.
- 6 y 7: `recuperarRetorno` usa `leerFragmento("#" + valor)` y borra la entrada; errores de `iniciarPago` con su
  texto; `debeSeguirConsultando` puro con test (`pago.test.ts` sube a 6).
- 8: nombre del servicio desde `Catalogo::servicio` con respaldo a `service_code`.
- 10: la verificación de la Tarea 3 corre también `CrearCotizacionTest` (36 passed).
- 12 y 13: escáneres con `--base` y Pint con la lista de archivos propios.
- 14 y 15: `SITIOS_API_URL` en el `.env.example` de la raíz; `CONTRATO-SITIOS.md` y `ESTADO.md` actualizados.
- 16: sección «Precisión a la cabecera común»: datos de cliente sí, zona sensible, base de licitud y pendiente de
  privacidad (`_comun.md` es compartido y no se edita).
- 17: el riesgo de retención queda en `ESTADO.md` con el `[PENDIENTE CÉSAR]`.
- 18: el adaptador captura `\Throwable`; el test usa `Http::failedConnection()` (documentado en Laravel 13.x, verificado vía context7).

Ronda 2 (opus, 16 objeciones). Se aceptaron todas:
- 1: el despacho y el trabajo aceptan intentos `creado|rechazado|anulado`; solo `pagado` corta; caso nuevo
  «pago después de un rechazo».
- 2: `$tries = 6` y `release(300)` ante `null`; caso con `withFakeQueueInteractions()`/`assertReleased`
  (Laravel 13.x, verificado vía context7).
- 3: caso que ejecuta el trabajo dos veces directamente.
- 4: el test exige exactamente las 9 claves enviadas a Flow.
- 5: orden de bloqueo fijo: cotización y luego intento, igual que `pagar`.
- 6: paso a `pago_pendiente` con update condicional atómico.
- 7: doble cobro documentado en `CONTRATO-SITIOS.md` y `ESTADO.md`.
- 8 y 9: traits del trabajo, prueba de `ShouldBeEncrypted`, despacho después de `DB::transaction` y aserciones sobre
  `evento`, `codigo` y `cotizacionId`.
- 10: la demo (`charge_now` nulo) da 409.
- 11: el caso `302` se renombra y no se presenta como prueba de `withoutRedirecting()`.
- 12: `politicaRed.ts` no cambia.
- 13: `textoRetorno` puro con test (en la ronda 4 se quitó que el botón vuelva tras 12 consultas).
- 14: la captura obligatoria es solo `/cotizacion/?retorno=flow`; el botón queda anotado como no verificado en vivo.
- 15: línea exacta en el bloque `# ── Next-IA Sitios (panel) ──`.
- 16: `crearCobro` exige `SITIOS_API_URL` https (`FlowPasarelaTest` sube a 19).

Ronda 3 (opus, 10 objeciones):
- 1: **no se acepta tal cual** (falso positivo de lectura): la cabecera heredada es el marcador de `criticos.sh`
  sobre el **texto** del plan (sin datos reales de clientes), no sobre el código; `plan.md` no se edita a mano.
  La sección «Precisión a la cabecera común» lo explica y declara el código como zona sensible; la provisionalidad
  de Copilot la fuerzan las rutas del diff (`database/migrations/`, `routes/`, `.env.example`).
- 2: la purga de pagadas a los 6 años queda como `[PENDIENTE CÉSAR]` en Fuera de alcance y `ESTADO.md`.
- 3: `failed()` con log sin token en claro y caso nuevo.
- 4: textos para `no_encontrada` y `validacion`.
- 5: constructor de `PagoRecibido` fijado.
- 6: diagnóstico de `ConfiguracionTest` corregido.
- 7: `SITIOS_FLOW_SANDBOX=false` y `SITIOS_API_URL` https en `ESTADO.md`.
- 8: la Tarea 2 corre también `CotizacionModeloTest` (31 passed).
- 9: fila de moneda distinta y caso de rechazo tardío sobre un intento pagado.
- 10: aviso de cifras históricas.

Ronda 4 (opus, 12 objeciones). Se aceptaron todas:
- 1: confirmación de la zona sensible a mano y con evidencia (CLAUDE.md del repo §5).
- 2 y 10: `Http::preventStrayRequests()` y `proxies_confiables => []` en los `beforeEach`.
- 3: `textoBotonPago` probado con `pago_pendiente`, `cobro_ahora` nulo y 0.
- 4: al volver de Flow no reaparece el botón; contrato ajustado.
- 5: `VerificarPagoFlow` único por hash del token; caso nuevo (en la ronda 5 pasa a `ShouldBeUniqueUntilProcessing`).
- 6 y 7: respuestas inválidas de `create` y dataset de credenciales (`FlowPasarelaTest` 24).
- 8: `ConfiguracionTest` prueba el valor por omisión y el `rtrim`.
- 9: `bind` en `register()` y `limitarFlowSitios()` desde `boot()`.
- 11: `aria-disabled`/`aria-busy` en vez de `disabled`.
- 12: GET se mantiene (Flow no fija el método de `urlReturn`) y `ESTADO.md` exige omitir la query string en los
  registros de acceso.

Ronda 5 (opus, 6 objeciones y una recomendación). Se aplicaron todas en el cuerpo:
- 1: `ShouldBeUniqueUntilProcessing` (no se pierde una notificación que llega mientras otra verificación corre).
- 2: despacho textual con `VerificarPagoFlow::dispatch($token)`.
- 3 y 4: `replaceState` conserva `?retorno=flow`; `mostrarBotonPago` puro con test (`pago.test.ts` 8).
- 5: posición exacta de la línea en `filament-admin/.env.example`.
- 6: sin intento pagado no hay correo; caso nuevo (`ConfirmacionFlowTest` 26, Tarea 3 `44 passed`).
- 7: plantilla `pago_revisar` y aviso a César cuando Flow dice pagado y no cuadra.

## Correcciones de la ronda 6 (prevalecen sobre el resto del plan)

Ronda 6 (opus, 7 objeciones). Todas aplicadas; las cifras de esta sección mandan sobre las de las tareas.

1. `AvisarCotizacion`: **tres** plantillas (`pago`, `pago_duplicado`, `pago_revisar`). Corregido en la Tarea 3.
2. **Isla verificada (Tarea 4).** `pago.test.ts` suma un noveno caso que lee
   `astro-sitios/src/components/VerCotizacion.tsx` con `readFileSync` y exige que contenga
   `mostrarBotonPago(c, location.search)`, `location.assign(`, `urlDePagoFlow(`, `guardarParaRetorno(`,
   `recuperarRetorno(sessionStorage)`, `history.replaceState(null, "", "/cotizacion/?retorno=flow#" + `,
   `aria-busy`, `aria-disabled` y `role="status"`, y que NO contenga `dangerouslySetInnerHTML`.
   `pago.test.ts` pasa a **9** casos.
3. **`pago_revisar` con traza y sin avisos repetidos (Tarea 3, paso 6).** Corregido en el paso 6. En el dataset
   «no confirma…» se agrega `expect(SitiosCotizacionEvento::where('type', 'pago_revisar')->count())->toBe($revisar ? 1 : 0)`.
   Caso nuevo en `ConfirmacionFlowTest`: la notificación con monto distinto llega dos veces y
   `Queue::assertPushed(AvisarCotizacion::class, 1)`. `ConfirmacionFlowTest` pasa a **27** casos.
4. **La Tarea 3 re-corre lo que puede romper.** Su verde corre `ConfirmacionFlowTest`, `CrearCotizacionTest`,
   `IniciarPagoTest` y `FlowPasarelaTest`: `79 passed` (27 + 18 + 9 + 25). Corregido en la Tarea 3.
5. **`amount` estricto en `consultar`.** `is_int($a) || is_float($a)`; un string → `null`. Fila nueva en el dataset
   «respuesta rara de getStatus»:
   `'monto como texto' => fn () => Http::response(['flowOrder' => 1, 'commerceOrder' => 'x', 'status' => 2, 'amount' => '1', 'currency' => 'CLP'])`.
   `FlowPasarelaTest` pasa a **25** casos (`25 passed` en la Tarea 1).
6. **Vector HMAC reproducible (Tarea 1, antes del rojo).** El arquitecto lo recalculó el 10-dic con
   `python3 -I` y da `35fba0167882135bbf11d60a7acdb75b223a6bc09387361df520772b8f41456a`. El constructor corre antes del rojo:
   `bash $S/verificar.sh sitios-pago-flow 1 'test "$(python3 -I -c "import hmac,hashlib;print(hmac.new(b\"secreto-de-prueba\",b\"amount5000apiKeyXXXX-XXXX-XXXXcommerceOrderNS-2612-7KQ4PZ-1currencyCLP\",hashlib.sha256).hexdigest())")" = 35fba0167882135bbf11d60a7acdb75b223a6bc09387361df520772b8f41456a'`.
   Si sale distinto de 0, `bloqueo.md` y para.
7. **Sin números de línea en `AppServiceProvider`.** `bind` al final de `register()` sin tocar lo existente;
   `limitarFlowSitios()` como última línea de `boot()`. Corregido en las Tareas 1 y 3.

## Fuera de alcance

- Cobro del saldo del modo `mitad` (enlace manual de César), devoluciones, boleta o factura del SII
  (`sitios-boleta-sii`), Webpay y Stripe (`sitios-pagos-webpay-stripe`), cobro vía n8n.
- Credenciales reales de Flow (César, en `.env`) y la prueba contra el sandbox real de Flow (necesita red y
  cuenta; se hace a mano antes de producción); la URL pública real de la API (`SITIOS_API_URL`).
- Retención de las cotizaciones aceptadas que nunca se pagan (`purge_after = null` desde `sitios-cotizador`):
  `[PENDIENTE CÉSAR: plazo de retención de aceptadas no pagadas]`.
- La purga de cotizaciones pagadas: la Tarea 3 solo **fija** `purge_after = hoy + 6 años`; `PurgarCotizaciones`
  (de `sitios-cotizador`) no purga `pagada` ni `anticipo_pagado`, así que nadie aplica todavía ese plazo:
  `[PENDIENTE CÉSAR: purga de cotizaciones pagadas a los 6 años]` (anotado en `docs/ESTADO.md`).
- Recurso Filament de pagos; cualquier archivo de `astro-front/`; push, PR y merge.

## Ronda 6 autorizada (César, 10-dic)

## Sellado forzado (César, 10-dic)

Ronda 6 (crítico opus, `critica-plan.md`, copiada en `objeciones-ronda6.md`): 7 objeciones, todas de precisión y
con corrección literal dada por el crítico. Todas quedaron aplicadas en `## Correcciones de la ronda 6`; no queda
ninguna objeción sin resolver. Se clasifican como menores: ninguna cambia el diseño, el contrato con Flow ni la
zona sensible (la obj. 3 agrega un evento de traza y deduplica un aviso; la 2, 4, 5 y 6 endurecen la verificación;
la 1 y la 7 son de redacción). El vector HMAC de la obj. 6 lo recalculó el arquitecto y coincide. Se sella con
`ARQ_CRITICA_PLAN=0` por la autorización de César de la ronda 6 (no hay ronda 7). Las correcciones aplicadas en
esta ronda no tuvieron una crítica posterior: la revisión de código debe contrastarlas.


PLAN_LISTO
