# Plan sitios-contacto-seguro: Turnstile, contacto y alcance del Estudio, canales directos y asistente de FAQ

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


## Diagnóstico

- **Depende de `sitios-astro-scaffold` y `sitios-catalogo-y-paginas` construidos** (usa `config/sitios.php`,
  `App\Sitios\Catalogo\Catalogo`, `astro-sitios/src/data/catalogo.json`, `src/lib/politicaRed.ts` y su test,
  `vitest.dist.config.ts`, y los huecos `#formulario-alcance` de `/estudio/` y `#contacto` del inicio). Si
  faltan, `bloqueo.md` y parar. Re-sellar antes de construir.
- `filament-admin` no tiene Turnstile: `grep -ri turnstile filament-admin/app` vacío. La API pública actual
  (`filament-admin/routes/api.php:1-25`) es sin sesión ni CSRF, con limitador por hash de IP
  (`app/Providers/AppServiceProvider.php:41-48`, limitador `waitlist`).
- `filament-admin/bootstrap/app.php:15-17` no configura `trustProxies`. La API sale por Cloudflare Tunnel (spec
  §4), así que `$request->ip()` sería la IP de `cloudflared` para todos. Este plan **no toca** `bootstrap/app.php`
  (afectaría a la lista de espera de Next-IA): resuelve la IP del cliente con `IpCliente` (Tarea 2), que solo
  cree en `CF-Connecting-IP` si `REMOTE_ADDR` es un proxy declarado en `SITIOS_PROXIES_CONFIABLES`.
- `filament-admin/routes/console.php:1-8` no importa `Schedule`.
- `sitios-astro-scaffold` deja `HOSTS_PERMITIDOS` **sin** `challenges.cloudflare.com` y un test que lo exige
  (`politicaRed.test.ts`, «no abre hosts que este plan no usa»). Este plan agrega el host y ajusta ese `it`.
- Patrón probado a portar (leerlo, no copiarlo a ciegas): `~/Dev/personal/hefesto-portal/app/Services/Antibots/HttpTurnstileVerifier.php`
  (siteverify con fallo cerrado, timeout, sin redirecciones, verificación del `hostname`).
- Spec §6.1 (asistente), §6.5 (aviso por Telegram con plantilla fija, log sin token), §6.7 (contacto, WhatsApp y
  Telegram desde variables de build), §7 (`sitios_leads`, retención 12 meses), §9 (Turnstile, honeypot, throttle
  por `ip_hash` con IPv6 por /64 y global, `Origin` exacto, sin HTML crudo, CSP), §10 (base de licitud y
  consentimiento de portafolio separado), §13 (copy de campos, casillas y errores), §14 (accesibilidad).
- `filament-admin` no trae `EncryptedSeguro`: se usa el cast `encrypted` de Laravel con `APP_KEY` (spec §7).
- `sitios-catalogo-y-paginas` ya crea `astro-sitios/src/lib/contacto.ts` (`enlaceWhatsapp(numero, plantilla, servicio)`,
  `enlaceTelegram(usuario)`) con `PUBLIC_WHATSAPP_NUMERO` y `PUBLIC_TELEGRAM_USUARIO`, y dibuja los botones en el
  hero, en `#contacto` del inicio y en `#cta` de cada servicio. Este plan **no** crea otro módulo ni otro
  componente de canales: extiende `contacto.ts` (validación, `codigo`, `canalesVisibles`) y usa solo esas dos
  variables (spec §6.7).
- El `ConfiguracionTest` del scaffold fija `toHaveCount(22)` variables `SITIOS_*`; la Tarea 2 agrega una y lo
  sube a 23.
- `filament-admin` tiene Larastan (`composer.json:18`); `config()` devuelve `mixed`: todo acceso usa
  `config()->string(…)` o `config()->array(…)`. Prohibidos `@phpstan-ignore` e `ignoreErrors`.
- Astro hidrata las islas con `<script>` en línea; una CSP con `script-src 'self' https://challenges.cloudflare.com`
  sin hashes las rompe. Por eso la cabecera se **genera después del build** con el hash de cada script en línea
  (Tarea 6), y un test sobre `dist/` lo comprueba.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. El verificador de Turnstile es una interfaz con dos
  implementaciones (HTTP y falsa para tests): inyección de dependencias corriente, no un patrón del catálogo.

## Respuesta a la crítica

Ronda 1 (opus, 20 objeciones). Se aceptaron todas salvo dos matices:

- **Obj. 6 (demo):** aceptada en su primera variante: la demo sale de este plan. Es una cotización del servicio
  `demo` (spec §6.7) y la implementa `sitios-cotizador` (spec §15), con su tope de 1 por correo cada 30 días.
  Aquí `tipo` solo admite `contacto|estudio`. Corrección de la ronda 4: `sitios-catalogo-y-paginas` manda hoy el
  CTA de `/demo/` a `/#contacto` (y su `paginas.dist.ts` exige que no aparezca `/cotizar/?servicio=demo`); hasta
  que se construya `sitios-cotizador`, quien pide una demo entra por este formulario de contacto como lead
  «general». Cambiar ese CTA a `/cotizar/?servicio=demo` e invertir esas aserciones le corresponde a
  `sitios-cotizador`, que es quien crea `/cotizar/`. Con eso el `Cache::lock` de la obj. 20 deja de aplicar.
  (Confirmado por el coordinador el 10-dic: la demo la atiende `sitios-cotizador`.)
- **Obj. 17 (retención en configuración):** la retención de 12 meses es un requisito fijo de seguridad del
  encargo y de la spec §7; se deja como constante `SitiosLead::MESES_RETENCION = 12`, no configurable, para que
  nadie la alargue por `.env`. Sí se aceptan `addMonthsNoOverflow` y el texto de base de licitud con la
  contradicción §10 (90 días) vs §7 (12 meses) marcada `[PENDIENTE CÉSAR]`.
- **Obj. 9 (Astro container):** en lugar de `astro/container` (exige el plugin de Vite de Astro en Vitest, que el
  scaffold no configura), la lógica de los canales vive en la función pura `canalesVisibles()` de
  `src/lib/contacto.ts` con test positivo y negativo; los botones ya los dibuja `sitios-catalogo-y-paginas` y su
  `paginas.dist.ts` prueba que sin variables no aparece `wa.me/` ni `t.me/` (ver ronda 2, obj. 2).
- **Obj. 10 (tests de la isla):** no se agrega Testing Library ni jsdom (paquetes nuevos). La lógica accesible
  (ids de error, `aria-invalid`, `aria-describedby`, primer campo con error) vive en `src/lib/formularioContacto.ts`
  con tests unitarios, y el HTML que Astro pre-renderiza de la isla se prueba sobre `dist/`.

Ronda 2 (opus, 17 objeciones). Se aceptaron todas. Notas:

- **Obj. 2 (canales duplicados):** cierto; se elimina `canales.ts` y `CanalesDirectos.astro`. Se extiende
  `src/lib/contacto.ts` de `sitios-catalogo-y-paginas` manteniendo su firma y su test verde, y todos los builds
  hacen `env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO`.
- **Obj. 7 (CORS):** `filament-admin` no publica `config/cors.php`; el valor por omisión del framework cubre
  `api/*` con `allowed_origins => ['*']` y sin credenciales. Decisión (ronda 5): se asume abierto, sin crear
  `config/cors.php` (cambiarlo afectaría a la lista de espera de Next-IA). El control real es `OrigenSitios`
  (403 a cualquier `Origin` fuera de la lista) y la API no usa cookies. El test de preflight solo prueba que el
  navegador no queda bloqueado y que no se habilitan credenciales; `CONTRATO-SITIOS.md` lo documenta.
- **Obj. 16 (texto legal):** la cita «art. 13 letra b» es literal de la spec §10
  (`docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md:517`); no es inventada. Lo único que se cambia
  es el plazo, marcado `[PENDIENTE CÉSAR]`.

Ronda 3 (opus, 13 objeciones). Se aceptaron todas: `set:html` solo con `serializarJsonLd(` (de
`sitios-catalogo-y-paginas`); `react.dev` permitido (texto de errores minificados de React, no una petición);
`.env.example` del sitio solo crece; el test sobre `dist/` con Turnstile pasa a `*.dist.ts` y el comando de build
canónico queda en `docs/ESTADO.md`; el conteo de variables sube en 1 sobre lo que haya; `csp.mjs` lee el `.env`
con `loadEnv` de Vite y falla si hay formulario sin API `https`; el límite global se cuenta en el controlador
**después** de Turnstile; copy de éxito tomado del catálogo («en horario hábil»); `Asistente` con `client:idle`
(spec §11); purga con `whereDate`; `expired-callback` de Turnstile.

Ronda 4 (opus, 17 objeciones). Se aceptaron todas. Decisiones: la demo sigue fuera (ver obj. 6 de la ronda 1,
corregida); para no bloquear a `sitios-cotizador`, que usa `<CanalesDirectos />`, este plan crea ese componente
como envoltorio delgado de `canalesVisibles()` de `contacto.ts` (no duplica lógica ni variables) sin colocarlo en
páginas que ya tienen botones; el aviso por Telegram pasa a un cliente único `App\Avisos\Telegram` (spec §6.5)
que reutilizarán cotizador y pago; la clave del limitador usa HMAC con `app.key`; build canónico con el `dist/`
borrado antes y las cuatro variables neutralizadas; prerrequisito legal de despliegue documentado.

Ronda 5 (opus, 13 objeciones). Se aplicaron todas en el cuerpo (ver `## Sellado forzado`): formulario con
`method="post"` y botón deshabilitado hasta hidratar (nunca datos personales en la URL); errores fuera de
`CAMPOS` en un aviso general; `enlaceCotizar` manda la demo a `/#contacto`; worker de cola como prerrequisito;
`pint` solo sobre los archivos de este plan; tests con `namespace` propio; CORS asumido abierto (`*`, sin
credenciales) con `OrigenSitios` como control real; 422 simulado en la verificación en vivo; `IpCliente`
valida antes de `inet_pton`; test de normalización del índice ciego; `bail` en `service_code`; `csp.mjs` sin
importar `vite` (lector mínimo de `.env`); comentario de la purga con PostgreSQL.

## Tarea 1: verificador de Turnstile con fallo cerrado

**Archivos:**

- `filament-admin/app/Antibots/TurnstileVerifier.php`:
  `interface TurnstileVerifier { public function verificar(string $token, ?string $ip, ?string $accion = null): bool; }`
- `filament-admin/app/Antibots/HttpTurnstileVerifier.php`: `final class` que
  - devuelve `false` **sin hacer petición** si `config()->string('sitios.turnstile.secret') === ''` o `$token === ''` o
    `strlen($token) > 2048`;
  - hace `Http::asForm()->timeout(5)->withoutRedirecting()->post(self::URL, ['secret' => …, 'response' => $token, 'remoteip' => $ip])`
    con `private const URL = 'https://challenges.cloudflare.com/turnstile/v0/siteverify'` (nunca viene de la
    petición);
  - devuelve `true` solo si `success === true`, `hostname` ∈ `config()->array('sitios.turnstile.hosts')` (comparación
    estricta) y, si se pasó `$accion`, `action === $accion`;
  - captura cualquier `\Throwable` y devuelve `false`; no registra nada (ni token ni secreto).
- `filament-admin/tests/Fakes/FakeTurnstileVerifier.php` (namespace `Tests\Fakes`, autoload-dev): `final class`
  que implementa `TurnstileVerifier`, acepta solo el token `token-valido` y guarda lo que recibió en
  `public ?string $ultimaIp = null;` y `public ?string $ultimaAccion = null;`. **Nunca** en `app/`.
- `filament-admin/app/Providers/AppServiceProvider.php`: en `register()`,
  `$this->app->bind(TurnstileVerifier::class, HttpTurnstileVerifier::class);`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/TurnstileTest.php`

```php
<?php

use App\Antibots\HttpTurnstileVerifier;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

beforeEach(function (): void {
    config(['sitios.turnstile.secret' => 'secreto-de-prueba', 'sitios.turnstile.hosts' => ['sitios.next-ia.cl']]);
});

it('acepta un token válido del host propio', function (): void {
    Http::fake(['challenges.cloudflare.com/*' => Http::response(['success' => true, 'hostname' => 'sitios.next-ia.cl', 'action' => 'contacto'])]);
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', '203.0.113.5', 'contacto'))->toBeTrue();
    Http::assertSent(fn (Request $r) => $r->url() === 'https://challenges.cloudflare.com/turnstile/v0/siteverify'
        && $r['secret'] === 'secreto-de-prueba' && $r['response'] === 'tok' && $r['remoteip'] === '203.0.113.5');
});

it('rechaza un token resuelto en otro host', function (): void {
    Http::fake(['*' => Http::response(['success' => true, 'hostname' => 'otro.test'])]);
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', null))->toBeFalse();
});

it('rechaza si la acción no coincide', function (): void {
    Http::fake(['*' => Http::response(['success' => true, 'hostname' => 'sitios.next-ia.cl', 'action' => 'otra'])]);
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', null, 'contacto'))->toBeFalse();
});

it('rechaza cuando Cloudflare dice que no', function (): void {
    Http::fake(['*' => Http::response(['success' => false, 'error-codes' => ['invalid-input-response']])]);
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', null))->toBeFalse();
});

it('falla cerrado ante un error de red', function (): void {
    Http::fake(fn () => throw new ConnectionException('caída'));
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', null))->toBeFalse();
});

it('no llama a Cloudflare sin secreto o sin token', function (): void {
    Http::fake();
    config(['sitios.turnstile.secret' => '']);
    expect(app(HttpTurnstileVerifier::class)->verificar('tok', null))->toBeFalse();
    config(['sitios.turnstile.secret' => 'x']);
    expect(app(HttpTurnstileVerifier::class)->verificar('', null))->toBeFalse()
        ->and(app(HttpTurnstileVerifier::class)->verificar(str_repeat('a', 2049), null))->toBeFalse();
    Http::assertNothingSent();
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-contacto-seguro 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/TurnstileTest.php"'
bash $S/verificar.sh sitios-contacto-seguro 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/TurnstileTest.php"'
```

Rojo: la clase no existe. Verde: `6 passed`.

**Commit:** `git add -- filament-admin/app/Antibots filament-admin/tests/Fakes filament-admin/tests/Feature/Sitios/TurnstileTest.php` y
`git commit --only -- filament-admin/app/Antibots filament-admin/tests/Fakes filament-admin/app/Providers/AppServiceProvider.php filament-admin/tests/Feature/Sitios/TurnstileTest.php`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero; igual en cada tarea).

## Tarea 2: IP del cliente detrás de Cloudflare y limitador `sitios-contacto`

**Archivos:**

- `filament-admin/config/sitios.php`: dentro de `'api'`, agregar
  `'proxies_confiables' => array_values(array_filter(array_map('trim', explode(',', (string) env('SITIOS_PROXIES_CONFIABLES', ''))))),`
  (mismo patrón que `origenes`; vacío por omisión = no se confía en ninguna cabecera).
- `filament-admin/.env.example`: agregar **al final** dos líneas:
  `# IPs de cloudflared, separadas por coma. OBLIGATORIO en producción detrás de cloudflared: vacío = todos comparten el límite.` y
  `SITIOS_PROXIES_CONFIABLES=`.
- `.env.example` de la **raíz** (índice de variables donde el scaffold copió el bloque `SITIOS_*`): las mismas dos
  líneas al final.
- `filament-admin/tests/Feature/Sitios/ConfiguracionTest.php` (del scaffold): el número de
  `expect(nombresSitios())->toHaveCount(N)` sube en **exactamente 1** sobre el que tenga el árbol actual (22 si
  ningún otro plan de Sitios agregó variables antes); se agrega
  `expect(nombresSitios())->toContain('SITIOS_PROXIES_CONFIABLES');` en ese mismo `it`; y, en el `it` que evalúa los valores por omisión con `configSitios()`, se agrega
  `->and($c['api']['proxies_confiables'])->toBe([])` (con `$c` el arreglo que ese `it` ya usa; si el `it` no
  tiene esa variable, un `it` nuevo: `expect(configSitios()['api']['proxies_confiables'])->toBe([]);`).
- `filament-admin/app/Sitios/Contacto/IpCliente.php`: `final class` con
  - `public static function real(Request $request): string`: `$remota = (string) $request->server('REMOTE_ADDR', '')`;
    si `in_array($remota, config()->array('sitios.api.proxies_confiables'), true)` y la cabecera `CF-Connecting-IP` pasa
    `filter_var(…, FILTER_VALIDATE_IP)`, devuelve la cabecera; si no, devuelve `$remota`.
  - `public static function clave(Request $request): string`: la de `real()`; si
    `filter_var($ip, FILTER_VALIDATE_IP) === false` (vacía o inválida: CLI, Octane, proxy mal configurado)
    devuelve `'desconocida'` sin llamar a `inet_pton`; si es IPv6 (`inet_pton` de 16
    bytes): si es una IPv4 mapeada (`substr($bin, 0, 12) === str_repeat("\0", 10)."\xff\xff"`) devuelve
    `inet_ntop(substr($bin, 12))`; si no, la reduce a su /64:
    `inet_ntop(substr($bin, 0, 8) . str_repeat("\0", 8)) . '/64'` (`2001:db8:1:2::5` → `2001:db8:1:2::/64`).
    IPv4 queda igual.
- `filament-admin/app/Providers/AppServiceProvider.php`: método privado `limitarContactoSitios()` llamado desde
  `boot()` junto a `limitarPostulantes()`:

```php
RateLimiter::for('sitios-contacto', function (Request $request): array {
    $h = hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key'));

    return [
        Limit::perMinute(5)->by('sitios-contacto:min:'.$h),
        Limit::perHour(20)->by('sitios-contacto:hora:'.$h),
    ];
});
```

  HMAC con `app.key` (no `sha256` pelado: una IPv4 se revierte enumerando 2³² valores, y la caché guardaría en
  la práctica la IP; no se usa `Huellas`, que lanza sin clave y rompería el middleware). Claves distintas por límite: dos límites con el mismo `by` comparten contador y el 429 llegaría antes. El
  límite **global** (200 por hora, spec §9) no va aquí: el middleware corre antes de Turnstile y cualquiera con
  `curl` lo agotaría con basura; lo cuenta el controlador después de verificar Turnstile (Tarea 3).

**Test (primero):** `filament-admin/tests/Feature/Sitios/IpClienteTest.php`

```php
<?php

namespace Tests\Feature\Sitios\IpClienteTest;

use App\Sitios\Contacto\IpCliente;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

function peticionSitios(string $remota, ?string $cf = null): Request
{
    $server = ['REMOTE_ADDR' => $remota];
    if ($cf !== null) {
        $server['HTTP_CF_CONNECTING_IP'] = $cf;
    }

    return Request::create('/api/sitios/contacto', 'POST', [], [], [], $server);
}

it('ignora CF-Connecting-IP si no viene de un proxy confiable', function (): void {
    config(['sitios.api.proxies_confiables' => []]);
    expect(IpCliente::real(peticionSitios('198.51.100.7', '203.0.113.9')))->toBe('198.51.100.7');
});

it('usa CF-Connecting-IP desde un proxy confiable', function (): void {
    config(['sitios.api.proxies_confiables' => ['10.0.0.2']]);
    expect(IpCliente::real(peticionSitios('10.0.0.2', '203.0.113.9')))->toBe('203.0.113.9');
});

it('descarta una CF-Connecting-IP inválida', function (): void {
    config(['sitios.api.proxies_confiables' => ['10.0.0.2']]);
    expect(IpCliente::real(peticionSitios('10.0.0.2', 'no-es-ip')))->toBe('10.0.0.2');
});

it('agrupa las IPv6 por su /64', function (): void {
    config(['sitios.api.proxies_confiables' => []]);
    expect(IpCliente::clave(peticionSitios('2001:db8:1:2::5')))->toBe('2001:db8:1:2::/64')
        ->and(IpCliente::clave(peticionSitios('2001:db8:1:2:ffff::1')))->toBe('2001:db8:1:2::/64')
        ->and(IpCliente::clave(peticionSitios('203.0.113.5')))->toBe('203.0.113.5')
        ->and(IpCliente::clave(peticionSitios('::ffff:203.0.113.5')))->toBe('203.0.113.5')
        ->and(IpCliente::clave(peticionSitios('')))->toBe('desconocida');
});

it('define dos límites por dirección con claves distintas', function (): void {
    config(['sitios.api.proxies_confiables' => []]);
    $limiter = RateLimiter::limiter('sitios-contacto');
    expect($limiter)->not->toBeNull();
    /** @var list<Limit> $limites */
    $limites = $limiter(peticionSitios('203.0.113.5'));
    $h = hash_hmac('sha256', '203.0.113.5', config()->string('app.key'));
    expect(array_map(fn (Limit $l): array => [$l->key, $l->maxAttempts, $l->decaySeconds], $limites))->toBe([
        ['sitios-contacto:min:'.$h, 5, 60],
        ['sitios-contacto:hora:'.$h, 20, 3600],
    ]);
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-contacto-seguro 2 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/IpClienteTest.php"'
bash $S/verificar.sh sitios-contacto-seguro 2 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/IpClienteTest.php tests/Feature/Sitios/ConfiguracionTest.php"'
bash $S/verificar.sh sitios-contacto-seguro 2 'grep -q "^SITIOS_PROXIES_CONFIABLES=$" .env.example && grep -q "^SITIOS_PROXIES_CONFIABLES=$" filament-admin/.env.example'
```

Rojo: `IpCliente` no existe. Verde: `5 passed` de este archivo más todos los de `ConfiguracionTest` (con el
conteo subido en 1) sin fallos.

**Commit:** `git commit --only -- filament-admin/config/sitios.php filament-admin/.env.example filament-admin/app/Sitios/Contacto/IpCliente.php filament-admin/app/Providers/AppServiceProvider.php filament-admin/tests/Feature/Sitios/IpClienteTest.php filament-admin/tests/Feature/Sitios/ConfiguracionTest.php .env.example` (con el `add` acotado previo de los nuevos).

## Tarea 3: `POST /api/sitios/contacto` con leads cifrados

**Archivos:**

- `filament-admin/database/migrations/2026_12_11_000001_create_sitios_leads_table.php`: `id`, `uuid` único,
  `tipo` string(20) (`contacto|estudio`), `service_code` string(40) nullable, `contact_name` text,
  `contact_email` text, `contact_phone` text nullable, `message` text nullable (los cuatro con cast `encrypted`),
  `budget_range` string(10) nullable, `email_index` char(64) indexado, `ip_hash` char(64), `privacy_version`
  string(20), `portfolio_consent` boolean, `purge_after` date indexado, timestamps.
- `filament-admin/app/Models/SitiosLead.php`: `$table = 'sitios_leads'`; `public const MESES_RETENCION = 12;`;
  casts `encrypted` en `contact_name`, `contact_email`, `contact_phone`, `message`; `purge_after` → `date`;
  `portfolio_consent` → `boolean`; `$fillable` explícito con todas las columnas salvo `id` y timestamps.
- `filament-admin/app/Sitios/Contacto/Huellas.php`: `final class` con `ip(string $clave): string` y
  `correo(string $email): string` = `hash_hmac('sha256', <valor>, <clave>)` con `sitios.privacidad.ip_hash_key`
  y `sitios.privacidad.blind_index_key` (leídas con `config()->string(…)`); el correo se normaliza con `mb_strtolower(trim())`. Lanza
  `App\Sitios\Contacto\ClavesFaltantes` (extiende `\RuntimeException`) si una clave está vacía.
- `filament-admin/app/Http/Middleware/OrigenSitios.php`: `$origen = $request->headers->get('Origin');` si no es
  `string` o `! in_array($origen, config()->array('sitios.api.origenes'), true)` (incluye `Origin: null`), responde `403`
  JSON `{"message":"Origen no permitido."}`.
- `filament-admin/app/Http/Requests/Sitios/ContactoRequest.php`: `authorize()` → `true`; reglas:
  `tipo` `required|in:contacto,estudio`; `service_code` `['bail', 'nullable', 'string', 'max:40', <cierre>]` con el cierre
  `if (! is_string($valor) || app(Catalogo::class)->servicio($valor) === null) { $fail('Ese servicio no existe.'); }`
  (`app(Catalogo::class)` es el singleton que registra `sitios-catalogo-y-paginas`; `bail` evita que un arreglo
  llegue al cierre y dé un 500); `nombre` `required|string|max:120`;
  `email` `required|email:rfc|max:190`; `telefono` `nullable|string|max:30|regex:/^[0-9 +()-]+$/`;
  `mensaje` `nullable|required_if:tipo,estudio|string|max:2000`; `presupuesto`
  `nullable|prohibited_unless:tipo,estudio|in:<1m,1-5m,5-15m,>15m,ns`; `acepta_privacidad` `accepted`;
  `acepta_portafolio` `boolean`; `sitio_web` (trampa) `nullable|string|max:500`; `cf-turnstile-response`
  `required|string|max:2048`. `messages()` con el copy de la spec §13: `nombre.required` → «Escribe tu nombre.»;
  `email.required` y `email.email` → «Ese correo no parece válido: revisa que tenga @ y un dominio.»;
  `acepta_privacidad.accepted` → «Marca la casilla de privacidad para continuar.»;
  `mensaje.required_if` → «Escribe tu mensaje.».
- `filament-admin/app/Http/Controllers/Api/Sitios/ContactoController.php` (`__invoke(ContactoRequest $request, TurnstileVerifier $turnstile, Huellas $huellas)`):
  1. si `sitio_web` viene lleno → `202 {"data":{"recibido":true}}` sin guardar ni despachar nada;
  2. calcula `$ipHash = $huellas->ip(IpCliente::clave($request))` y `$emailIndex = $huellas->correo($email)`;
     si lanza `ClavesFaltantes` → `503 {"message":"El formulario no está disponible."}`;
  3. si `$turnstile->verificar($token, IpCliente::real($request), 'contacto')` es `false` → `422` con error en
     `cf-turnstile-response`: «No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.»
     (`ValidationException::withMessages`);
  4. límite global después de Turnstile: si `RateLimiter::tooManyAttempts('sitios-contacto:global', 200)` →
     `429 {"message":"Too Many Attempts."}` sin guardar; si no, `RateLimiter::hit('sitios-contacto:global', 3600)`;
  5. guarda el lead con `uuid = (string) Str::uuid()`, `budget_range = presupuesto`,
     `purge_after = now()->addMonthsNoOverflow(SitiosLead::MESES_RETENCION)->toDateString()`,
     `privacy_version = 'sitios-v1'`, `portfolio_consent = (bool) acepta_portafolio`;
  6. `AvisarNuevoLead::dispatch($lead->tipo, $lead->service_code)` (Tarea 4) y responde `202 {"data":{"recibido":true}}`.
  La respuesta es idéntica en 1 y 6. Nada de la petición se escribe en el log.
- `filament-admin/routes/api.php`: **agregar al final** (sin tocar las rutas existentes):

```php
Route::prefix('sitios')->middleware(\App\Http\Middleware\OrigenSitios::class)->group(function (): void {
    Route::post('/contacto', \App\Http\Controllers\Api\Sitios\ContactoController::class)
        ->middleware('throttle:sitios-contacto')
        ->name('api.sitios.contacto');
});
```

- `docs/CONTRATO-SITIOS.md` (nuevo, con el formato de `docs/CONTRATO-WAITLIST.md`): sección `POST /api/sitios/contacto` con cabecera `Origin` exigida, cuerpo JSON (los campos y reglas de
  arriba), respuestas `202`, `403`, `422`, `429`, `503` con su cuerpo, y la nota de que la respuesta 202 es la
  misma aunque el envío se descarte. Dos notas operativas: (a) en producción detrás de `cloudflared`,
  `SITIOS_PROXIES_CONFIABLES` es obligatorio (vacío = todos los visitantes comparten el límite de 5 por
  minuto); (b) en local con las claves de prueba de Turnstile, `SITIOS_TURNSTILE_HOSTS` debe incluir el
  `hostname` que devuelve siteverify para esas claves (verlo en la respuesta), o el verificador rechaza siempre.
  Sección «Prerrequisitos de despliegue»: «No publicar el formulario mientras `/legal/privacidad/` siga en
  `[PENDIENTE CÉSAR]` y el plazo de retención (90 días en §10 vs 12 meses en §7) no esté resuelto (Ley 21.719,
  deber de información)», «worker de cola (`php artisan queue:work` o Horizon) obligatorio: sin él no sale ningún
  aviso a Telegram» y «`php artisan schedule:work` (o `schedule:run` por cron) para la purga», más las dos notas
  operativas anteriores. Sección «CORS»: abierto (`*`) sin credenciales por el valor por omisión del framework;
  el control de origen lo hace `OrigenSitios`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/ContactoTest.php`

```php
<?php

namespace Tests\Feature\Sitios\ContactoTest;

use App\Antibots\TurnstileVerifier;
use App\Jobs\Sitios\AvisarNuevoLead;
use App\Models\SitiosLead;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\RateLimiter;
use Tests\Fakes\FakeTurnstileVerifier;

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'],
        'sitios.api.proxies_confiables' => [],
        'sitios.privacidad.ip_hash_key' => 'clave-ip-prueba',
        'sitios.privacidad.blind_index_key' => 'clave-indice-prueba',
    ]);
    app()->instance(TurnstileVerifier::class, new FakeTurnstileVerifier());
    Queue::fake();
});

/** @param array<string, mixed> $cambios @return array<string, mixed> */
function datosContactoSitios(array $cambios = []): array
{
    return array_merge([
        'tipo' => 'contacto', 'service_code' => 'landing', 'nombre' => 'Ana Demo',
        'email' => 'ana.demo@example.test', 'mensaje' => 'Quiero una landing para mi panadería.',
        'acepta_privacidad' => true, 'acepta_portafolio' => false, 'cf-turnstile-response' => 'token-valido',
    ], $cambios);
}

/** @param array<string, mixed> $datos @param array<string, string> $cabeceras */
function enviarContactoSitios(array $datos, ?string $origen = 'https://sitios.next-ia.cl', array $cabeceras = []): \Illuminate\Testing\TestResponse
{
    if ($origen !== null) {
        $cabeceras['Origin'] = $origen;
    }

    // Cabeceras por petición: withHeaders() las dejaría pegadas para la siguiente.
    return test()->postJson('/api/sitios/contacto', $datos, $cabeceras);
}

it('recibe un contacto válido y lo guarda cifrado', function (): void {
    enviarContactoSitios(datosContactoSitios())->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    $fila = DB::table('sitios_leads')->first();
    expect(Crypt::decryptString($fila->contact_name))->toBe('Ana Demo')
        ->and($fila->contact_email)->not->toContain('ana.demo')
        ->and($fila->message)->not->toContain('panadería')
        ->and($fila->email_index)->toBe(hash_hmac('sha256', 'ana.demo@example.test', 'clave-indice-prueba'))
        ->and($fila->ip_hash)->toBe(hash_hmac('sha256', '127.0.0.1', 'clave-ip-prueba'))
        ->and(SitiosLead::first()->contact_email)->toBe('ana.demo@example.test')
        ->and(SitiosLead::first()->portfolio_consent)->toBeFalse()
        ->and(SitiosLead::first()->purge_after->toDateString())->toBe(now()->addMonthsNoOverflow(12)->toDateString());
    expect(json_encode(DB::table('sitios_leads')->get()))->not->toContain('127.0.0.1');
    Queue::assertPushed(AvisarNuevoLead::class, fn (AvisarNuevoLead $j): bool => $j->tipo === 'contacto' && $j->serviceCode === 'landing');
});

it('normaliza el correo antes del índice ciego', function (): void {
    enviarContactoSitios(datosContactoSitios(['email' => '  Ana.Demo@Example.TEST ']))->assertStatus(202);
    expect(DB::table('sitios_leads')->value('email_index'))
        ->toBe(hash_hmac('sha256', 'ana.demo@example.test', 'clave-indice-prueba'));
});

it('rechaza sin verificación anti-bots', function (): void {
    enviarContactoSitios(datosContactoSitios(['cf-turnstile-response' => 'otro']))->assertStatus(422)
        ->assertJsonValidationErrors(['cf-turnstile-response' => 'No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.']);
    expect(SitiosLead::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('descarta en silencio lo que llena la trampa', function (): void {
    enviarContactoSitios(datosContactoSitios(['sitio_web' => 'http://spam.test']))->assertStatus(202)->assertExactJson(['data' => ['recibido' => true]]);
    expect(SitiosLead::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('rechaza otro origen u origen null', function (): void {
    enviarContactoSitios(datosContactoSitios(), 'https://malicioso.test')->assertStatus(403);
    enviarContactoSitios(datosContactoSitios(), 'null')->assertStatus(403);
    expect(SitiosLead::count())->toBe(0);
});

it('rechaza una petición sin Origin', function (): void {
    enviarContactoSitios(datosContactoSitios(), null)->assertStatus(403);
    expect(SitiosLead::count())->toBe(0);
});

it('el preflight no bloquea a la landing (CORS abierto sin credenciales; el control real es OrigenSitios)', function (): void {
    $this->call('OPTIONS', '/api/sitios/contacto', [], [], [], [
        'HTTP_ORIGIN' => 'https://sitios.next-ia.cl',
        'HTTP_ACCESS_CONTROL_REQUEST_METHOD' => 'POST',
        'HTTP_ACCESS_CONTROL_REQUEST_HEADERS' => 'content-type',
    ])->assertSuccessful()->assertHeader('Access-Control-Allow-Origin')
        ->assertHeaderMissing('Access-Control-Allow-Credentials');
});

it('exige aceptar la privacidad con el texto de la spec', function (): void {
    enviarContactoSitios(datosContactoSitios(['acepta_privacidad' => false]))->assertStatus(422)
        ->assertJsonValidationErrors(['acepta_privacidad' => 'Marca la casilla de privacidad para continuar.']);
});

it('exige el mensaje en el alcance del Estudio, limita su largo y guarda el presupuesto', function (): void {
    enviarContactoSitios(datosContactoSitios(['tipo' => 'estudio', 'mensaje' => null]))->assertStatus(422)->assertJsonValidationErrors('mensaje');
    enviarContactoSitios(datosContactoSitios(['mensaje' => str_repeat('a', 2001)]))->assertStatus(422)->assertJsonValidationErrors('mensaje');
    enviarContactoSitios(datosContactoSitios(['presupuesto' => '1-5m']))->assertStatus(422)->assertJsonValidationErrors('presupuesto');
    enviarContactoSitios(datosContactoSitios(['tipo' => 'estudio', 'service_code' => null, 'presupuesto' => '1-5m']))->assertStatus(202);
    expect(SitiosLead::first()->budget_range)->toBe('1-5m')
        ->and(SitiosLead::first()->tipo)->toBe('estudio');
});

it('rechaza un servicio que no está en el catálogo', function (): void {
    enviarContactoSitios(datosContactoSitios(['service_code' => 'hackeo']))->assertStatus(422)->assertJsonValidationErrors('service_code');
    enviarContactoSitios(datosContactoSitios(['service_code' => ['x']]))->assertStatus(422)->assertJsonValidationErrors('service_code');
});

it('no recibe demos: son cotizaciones de sitios-cotizador', function (): void {
    enviarContactoSitios(datosContactoSitios(['tipo' => 'demo']))->assertStatus(422)->assertJsonValidationErrors('tipo');
});

it('limita a 5 envíos por minuto por dirección', function (): void {
    foreach (range(1, 5) as $i) {
        enviarContactoSitios(datosContactoSitios(['email' => "p{$i}@example.test"]))->assertStatus(202);
    }
    enviarContactoSitios(datosContactoSitios(['email' => 'p6@example.test']))->assertStatus(429);
});

it('separa los contadores por la IP real que entrega un proxy confiable', function (): void {
    config(['sitios.api.proxies_confiables' => ['10.0.0.2']]);
    $falso = new FakeTurnstileVerifier();
    app()->instance(TurnstileVerifier::class, $falso);
    test()->withServerVariables(['REMOTE_ADDR' => '10.0.0.2']);
    foreach (range(1, 5) as $i) {
        enviarContactoSitios(datosContactoSitios(['email' => "a{$i}@example.test"]), cabeceras: ['CF-Connecting-IP' => '198.51.100.1'])->assertStatus(202);
    }
    enviarContactoSitios(datosContactoSitios(), cabeceras: ['CF-Connecting-IP' => '198.51.100.1'])->assertStatus(429);
    enviarContactoSitios(datosContactoSitios(), cabeceras: ['CF-Connecting-IP' => '198.51.100.2'])->assertStatus(202);
    expect($falso->ultimaIp)->toBe('198.51.100.2')->and($falso->ultimaAccion)->toBe('contacto');
});

it('ignora CF-Connecting-IP de un origen no confiable', function (): void {
    test()->withServerVariables(['REMOTE_ADDR' => '10.0.0.3']);
    foreach (range(1, 5) as $i) {
        enviarContactoSitios(datosContactoSitios(['email' => "b{$i}@example.test"]), cabeceras: ['CF-Connecting-IP' => "198.51.100.{$i}"])->assertStatus(202);
    }
    enviarContactoSitios(datosContactoSitios(), cabeceras: ['CF-Connecting-IP' => '198.51.100.99'])->assertStatus(429);
});

it('cuenta las IPv6 del mismo /64 como una sola dirección', function (): void {
    foreach (range(1, 5) as $i) {
        test()->withServerVariables(['REMOTE_ADDR' => "2001:db8:1:2::{$i}"]);
        enviarContactoSitios(datosContactoSitios(['email' => "c{$i}@example.test"]))->assertStatus(202);
    }
    test()->withServerVariables(['REMOTE_ADDR' => '2001:db8:1:2:abcd::9']);
    enviarContactoSitios(datosContactoSitios())->assertStatus(429);
});

it('los envíos que Turnstile rechaza no gastan el cupo global', function (): void {
    foreach (range(1, 3) as $i) {
        enviarContactoSitios(datosContactoSitios(['cf-turnstile-response' => 'basura']))->assertStatus(422);
    }
    expect(RateLimiter::attempts('sitios-contacto:global'))->toBe(0);
    enviarContactoSitios(datosContactoSitios())->assertStatus(202);
    expect(RateLimiter::attempts('sitios-contacto:global'))->toBe(1);
});

it('cierra el formulario cuando se agota el cupo global', function (): void {
    foreach (range(1, 200) as $i) {
        RateLimiter::hit('sitios-contacto:global', 3600);
    }
    enviarContactoSitios(datosContactoSitios())->assertStatus(429);
    expect(SitiosLead::count())->toBe(0);
    Queue::assertNothingPushed();
});

it('no abre el formulario sin claves de privacidad', function (): void {
    config(['sitios.privacidad.ip_hash_key' => '']);
    enviarContactoSitios(datosContactoSitios())->assertStatus(503);
    expect(SitiosLead::count())->toBe(0);
});

it('no toca la lista de espera de Next-IA', function (): void {
    enviarContactoSitios(datosContactoSitios())->assertStatus(202);
    expect(DB::table('waitlist_leads')->count())->toBe(0);
});

it('documenta el contrato de la ruta', function (): void {
    $contrato = (string) file_get_contents(base_path('../docs/CONTRATO-SITIOS.md'));
    expect($contrato)->toContain('POST /api/sitios/contacto')->toContain('Prerrequisitos de despliegue')->toContain('queue:work');
    foreach (['202', '403', '422', '429', '503'] as $codigo) {
        expect($contrato)->toContain($codigo);
    }
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-contacto-seguro 3 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ContactoTest.php"'
bash $S/verificar.sh sitios-contacto-seguro 3 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ContactoTest.php"'
```

Rojo: la ruta no existe (404) y `AvisarNuevoLead` no existe. Para que el verde compile, esta tarea crea
`AvisarNuevoLead` con el constructor de la Tarea 4 (`public function __construct(public readonly string $tipo, public readonly ?string $serviceCode)`)
y un `handle()` vacío; la Tarea 4 lo completa. Verde: `20 passed`.

**Commit:** `git commit --only -- filament-admin/database/migrations/2026_12_11_000001_create_sitios_leads_table.php filament-admin/app/Models/SitiosLead.php filament-admin/app/Sitios/Contacto filament-admin/app/Http/Middleware/OrigenSitios.php filament-admin/app/Http/Requests/Sitios filament-admin/app/Http/Controllers/Api/Sitios filament-admin/app/Jobs/Sitios filament-admin/routes/api.php docs/CONTRATO-SITIOS.md filament-admin/tests/Feature/Sitios/ContactoTest.php`.

## Tarea 4: aviso a César por Telegram (en cola, sin datos personales ni token en logs) y purga

**Archivos:**

- `filament-admin/app/Jobs/Sitios/AvisarNuevoLead.php`: `final class … implements ShouldQueue` (con
  `Dispatchable, InteractsWithQueue, Queueable`); constructor
  `(public readonly string $tipo, public readonly ?string $serviceCode)`: no recibe nombre, correo, teléfono,
  mensaje ni uuid. `handle(Telegram $telegram): void` solo arma el texto y llama `$telegram->enviar($texto)`:
  - etiqueta: `Estudio` si `tipo === 'estudio'`; si no, con `$servicio = app(Catalogo::class)->servicio($serviceCode)`
    cuando hay `serviceCode`, `$nombre = $servicio['nombre'] ?? null; $etiqueta = is_string($nombre) ? $nombre : 'general';`;
    sin servicio, `general`. Texto exacto (plantilla de la spec §6.5): `"Contacto nuevo: {$etiqueta}"`.
- `filament-admin/app/Avisos/Telegram.php` (cliente único de la spec §6.5; lo reutilizan cotizador y pago):
  `final class Telegram` con `public function enviar(string $texto): void`:
  - lee `config()->string('sitios.avisos.telegram_bot_token')` y `config()->string('sitios.avisos.telegram_chat_id')`;
    si alguno está vacío, no hace nada;
  - todo dentro de `try { … } catch (\Throwable $e) { Log::warning('sitios.telegram.fallo', ['motivo' => class_basename($e)]); return; }`
    con `Http::timeout(5)->withoutRedirecting()->asForm()->post('https://api.telegram.org/bot'.$token.'/sendMessage', ['chat_id' => $chat, 'text' => $texto])`;
    si la respuesta no es exitosa, `Log::warning('sitios.telegram.fallo', ['status' => $respuesta->status()])`.
    **Nunca** se registra el mensaje de la excepción ni la URL (llevan el token). Como el fallo se captura, el
    trabajo no reintenta ni queda en `failed_jobs` con la URL: falla en silencio hacia el usuario (spec §6.5).
- `filament-admin/app/Console/Commands/Sitios/PurgarLeads.php`: firma `sitios:purgar`;
  `SitiosLead::whereDate('purge_after', '<', today()->toDateString())->delete()` (no `where`: en SQLite y
  PostgreSQL la fecha guardada como texto se compararía con `Y-m-d 00:00:00` y borraría el lead que vence hoy) y
  muestra «Leads purgados: N».
- `filament-admin/routes/console.php`: agregar `use Illuminate\Support\Facades\Schedule;` junto a los otros `use`
  y, al final, `Schedule::command('sitios:purgar')->dailyAt('03:30');`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/AvisoYPurgaTest.php`

```php
<?php

use App\Avisos\Telegram;
use App\Jobs\Sitios\AvisarNuevoLead;
use App\Models\SitiosLead;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

beforeEach(function (): void {
    config(['sitios.avisos.telegram_bot_token' => 'TOKEN-PRUEBA', 'sitios.avisos.telegram_chat_id' => '42']);
});

it('avisa por Telegram con la plantilla y el nombre del servicio', function (): void {
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => true])]);
    (new AvisarNuevoLead('contacto', 'landing'))->handle(app(Telegram::class));
    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://api.telegram.org/botTOKEN-PRUEBA/sendMessage'
        && $r['chat_id'] === '42' && $r['text'] === 'Contacto nuevo: Landing');
});

it('usa Estudio o general cuando no hay servicio', function (): void {
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => true])]);
    (new AvisarNuevoLead('estudio', null))->handle(app(Telegram::class));
    (new AvisarNuevoLead('contacto', null))->handle(app(Telegram::class));
    Http::assertSent(fn (Request $r): bool => $r['text'] === 'Contacto nuevo: Estudio');
    Http::assertSent(fn (Request $r): bool => $r['text'] === 'Contacto nuevo: general');
});

it('no llama a Telegram sin configuración', function (): void {
    config(['sitios.avisos.telegram_bot_token' => '']);
    Http::fake();
    (new AvisarNuevoLead('contacto', 'landing'))->handle(app(Telegram::class));
    Http::assertNothingSent();
});

it('es un trabajo en cola que solo recibe tipo y servicio', function (): void {
    expect(new AvisarNuevoLead('contacto', null))->toBeInstanceOf(\Illuminate\Contracts\Queue\ShouldQueue::class);
    $constructor = (new ReflectionClass(AvisarNuevoLead::class))->getConstructor();
    expect($constructor)->not->toBeNull();
    expect(array_map(fn (ReflectionParameter $p): string => $p->getName(), $constructor->getParameters()))
        ->toBe(['tipo', 'serviceCode']);
});

it('ante un error de red no lanza ni deja el token en el log', function (): void {
    Http::fake(fn () => throw new ConnectionException('cURL error 7 for https://api.telegram.org/botTOKEN-PRUEBA/sendMessage'));
    Log::spy();
    (new AvisarNuevoLead('contacto', 'landing'))->handle(app(Telegram::class));
    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (string $mensaje, array $contexto = []): bool => ! str_contains($mensaje.json_encode($contexto), 'TOKEN-PRUEBA')
    );
});

it('registra solo el código cuando Telegram responde con error', function (): void {
    Http::fake(['api.telegram.org/*' => Http::response(['ok' => false], 500)]);
    Log::spy();
    (new AvisarNuevoLead('contacto', 'landing'))->handle(app(Telegram::class));
    Log::shouldHaveReceived('warning')->once()->with('sitios.telegram.fallo', ['status' => 500]);
});

it('purga los leads vencidos y conserva los vigentes', function (): void {
    $base = ['tipo' => 'contacto', 'contact_name' => 'A', 'contact_email' => 'a@example.test', 'email_index' => str_repeat('a', 64),
        'ip_hash' => str_repeat('b', 64), 'privacy_version' => 'sitios-v1', 'portfolio_consent' => false];
    SitiosLead::create($base + ['uuid' => (string) str()->uuid(), 'purge_after' => now()->subDay()]);
    SitiosLead::create($base + ['uuid' => (string) str()->uuid(), 'purge_after' => now()->addDay()]);
    SitiosLead::create($base + ['uuid' => (string) str()->uuid(), 'purge_after' => today()->toDateString()]);
    $this->artisan('sitios:purgar')->expectsOutput('Leads purgados: 1')->assertSuccessful();
    expect(SitiosLead::count())->toBe(2);
});

it('programa la purga diaria', function (): void {
    $this->artisan('schedule:list')->expectsOutputToContain('sitios:purgar')->assertSuccessful();
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-contacto-seguro 4 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/AvisoYPurgaTest.php"'
bash $S/verificar.sh sitios-contacto-seguro 4 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/AvisoYPurgaTest.php tests/Feature/Sitios/ContactoTest.php"'
```

Rojo: `handle()` vacío y sin comando. Verde: `8 passed` más los 20 de `ContactoTest`.
**Nota para el informe (prerrequisitos de despliegue):** `.env.example` trae `QUEUE_CONNECTION=database`, así que
el aviso necesita un worker de cola (`php artisan queue:work` o Horizon); la purga necesita
`php artisan schedule:work` (o `schedule:run` por cron); `SITIOS_PROXIES_CONFIABLES` con las IPs de `cloudflared` es obligatorio; en local,
`SITIOS_TURNSTILE_HOSTS` con el host de las claves de prueba.

**Commit:** `git commit --only -- filament-admin/app/Avisos filament-admin/app/Jobs/Sitios filament-admin/app/Console/Commands/Sitios filament-admin/routes/console.php filament-admin/tests/Feature/Sitios/AvisoYPurgaTest.php`.

## Tarea 5: lógica pura del lado del sitio (cliente, canales, asistente, formulario, política de red)

**Archivos:**

- `astro-sitios/src/lib/politicaRed.ts`: agregar a `HOSTS_PERMITIDOS` `challenges.cloudflare.com`,
  `api.sitios.next-ia.cl` (valor por omisión documentado de la API; queda en el JS publicado) y `react.dev` con el
  comentario `// URL dentro de los mensajes de error minificados de react-dom; no se pide nada`. Si después
  del build de la Tarea 6 `test:dist` encuentra **otro** host en el JS (por ejemplo de `radix-ui`), se escribe
  `bloqueo.md` con el host y el archivo; **no** se agrega por cuenta propia.
- `astro-sitios/tests/politicaRed.test.ts`: **solo** el `it("no abre hosts que este plan no usa")` cambia a
  `it("abre Turnstile y la API de Sitios, nada más de terceros")` con
  `expect(HOSTS_PERMITIDOS.has("challenges.cloudflare.com")).toBe(true); expect(HOSTS_PERMITIDOS.has("api.sitios.next-ia.cl")).toBe(true); expect(HOSTS_PERMITIDOS.has("react.dev")).toBe(true); expect(HOSTS_PERMITIDOS.has("www.google.com")).toBe(false);`.
  El resto del archivo no se toca.
- `astro-sitios/src/lib/sitiosApi.ts`:

```ts
export type ResultadoEnvio = { ok: true } | { ok: false; tipo: "validacion"; errores: Record<string, string[]> }
  | { ok: false; tipo: "limite" | "origen" | "servicio" | "red" };
export async function enviarContacto(datos: Record<string, unknown>, base: string, f: typeof fetch = fetch): Promise<ResultadoEnvio>;
```

  `POST ${base}/api/sitios/contacto` con `body: JSON.stringify(datos)`, cabeceras `Content-Type: application/json`
  y `Accept: application/json`, y `credentials: "omit"`; 202 → `{ok:true}`; 422 → `validacion` con `errors`
  (objeto vacío si no viene); 429 → `limite`; 403 → `origen`; **cualquier otro código** → `servicio`;
  excepción → `red`.
- `astro-sitios/src/lib/contacto.ts` (de `sitios-catalogo-y-paginas`; **se extiende, no se reemplaza**; la firma
  existente se mantiene y `catalogo.test.ts` sigue verde):
  - `enlaceWhatsapp(numero: string | undefined, plantilla: string, servicio: string, codigo?: string): string | null`:
    ahora además devuelve `null` si `numero` no es solo dígitos de 8 a 15; `{codigo}` se reemplaza por
    `" Código: <codigo>"` si viene, si no por `""` (spec §6.7).
  - `enlaceTelegram(usuario: string | undefined): string | null`: ahora además `null` si no cumple
    `^[A-Za-z0-9_]{5,32}$`.
  - nueva `canalesVisibles(numero: string | undefined, usuario: string | undefined, plantilla: string, servicio: string): { etiqueta: "WhatsApp" | "Telegram"; href: string }[]`:
    solo los canales cuyo enlace no es `null`, en ese orden.
- `astro-sitios/src/lib/asistente.ts`:
  - `export type Respuesta = { p: string; r: string; slug?: string };`
  - `export function faqsDelCatalogo(): Respuesta[]`: primero `landing.faq` (sin `slug`), luego cada
    `servicios[i].faq` con el `slug` del servicio, en el orden del catálogo (`src/data/catalogo.json`).
  - `export function buscarRespuestas(pregunta: string, fuente: Respuesta[] = faqsDelCatalogo()): Respuesta[]`,
    determinista: normaliza (minúsculas, `normalize("NFD")` sin diacríticos, solo `[a-z0-9]`), toma las
    palabras de 4+ letras, puntúa cada respuesta por palabras distintas compartidas con su `p`; descarta las de
    puntaje < 2; ordena por puntaje descendente y, a igualdad, por el orden de `fuente` (orden estable);
    devuelve las 3 primeras.
  - `export const NO_LO_ENCUENTRO = "No lo encuentro. Escríbenos y te responde una persona";` (spec §6.1).
  - `export function enlaceCotizar(slug?: string): string`: `"demo"` → `/#contacto` (hasta que
    `sitios-cotizador` cambie ese destino); sin `slug` → `/cotizar/`; otro → `/cotizar/?servicio=<slug>`.
  Las 10 preguntas comerciales fijas de la spec §6.1 **no** entran (no existen en el catálogo; ver Fuera de
  alcance).
- `astro-sitios/src/lib/formularioContacto.ts`:
  - `formularioDisponible(siteKey: string | undefined, apiUrl: string | undefined): boolean` → ambos no vacíos y
    `apiUrl` empieza con `https://`.
  - `CAMPOS` (orden de foco): `nombre` «Nombre», `email` «Correo», `telefono` «Teléfono (opcional, para
    WhatsApp)», `mensaje` «Mensaje», `presupuesto` «Presupuesto aproximado» (solo `estudio`),
    `acepta_privacidad`, `cf-turnstile-response`.
  - `idError(campo: string): string` → `error-${campo}`.
  - `atributosError(campo: string, errores: Record<string, string[]>): { "aria-invalid": boolean; "aria-describedby"?: string }`.
  - `primerCampoConError(errores: Record<string, string[]>): string | null` según el orden de `CAMPOS`.
  - `hayErroresFueraDeCampos(errores: Record<string, string[]>): boolean` → `true` si alguna clave no está en
    `CAMPOS` (por ejemplo `tipo`, `service_code`, `sitio_web`).
  - `MENSAJES`: `validacionGeneral` «Revisa el formulario e inténtalo otra vez.», `exito` «Recibimos tu mensaje. Te respondemos en horario hábil.» (catálogo, `landing.contacto.texto`), `limite` «Hiciste
    muchas solicitudes seguidas. Espera un minuto.» (spec §13), `origen`/`servicio`/`red` «No pudimos enviar tu
    mensaje. Escríbenos por WhatsApp o Telegram.», `noDisponible` «El formulario no está disponible por ahora.
    Escríbenos por WhatsApp o Telegram.».
  - `TEXTO_BASE_LICITUD` = «Usamos tus datos para responder tu solicitud y, si aceptas, para ejecutar el contrato
    (art. 13 letra b). [PENDIENTE CÉSAR: plazo de retención de contactos; la spec dice 90 días en §10 y 12 meses
    en §7, y el sistema los purga a los 12 meses]» (primera frase literal de la spec §10, línea 517).
  - `TEXTO_PORTAFOLIO` = «Autorizo mostrar el trabajo terminado (diseño y textos públicos, sin datos de mis
    clientes) como caso de Next-IA Sitios» (spec §10).
  - `PRESUPUESTOS`: valores `<1m`, `1-5m`, `5-15m`, `>15m`, `ns` con etiquetas «Menos de $1.000.000»,
    «$1.000.000 a $5.000.000», «$5.000.000 a $15.000.000», «Más de $15.000.000», «No lo sé todavía», y la nota
    visible `[PENDIENTE CÉSAR: confirmar tramos de presupuesto]` junto al campo.

**Test (primero):** `astro-sitios/tests/libContacto.test.ts`

```ts
import { describe, expect, it, vi } from "vitest";
import { enviarContacto } from "../src/lib/sitiosApi";
import { canalesVisibles, enlaceTelegram, enlaceWhatsapp } from "../src/lib/contacto";
import { buscarRespuestas, enlaceCotizar, faqsDelCatalogo, type Respuesta } from "../src/lib/asistente";
import { atributosError, formularioDisponible, hayErroresFueraDeCampos, primerCampoConError } from "../src/lib/formularioContacto";

const PLANTILLA = "Hola Next-IA Sitios, quiero cotizar {servicio}.{codigo}";
const respuesta = (status: number, cuerpo: unknown = {}) =>
  vi.fn(async () => new Response(JSON.stringify(cuerpo), { status, headers: { "Content-Type": "application/json" } }));
const comoFetch = (f: unknown) => f as typeof fetch;

describe("cliente de contacto", () => {
  it("envía JSON a la ruta de Sitios sin credenciales y entiende 202", async () => {
    const f = respuesta(202, { data: { recibido: true } });
    expect(await enviarContacto({ tipo: "contacto" }, "https://api.test", comoFetch(f))).toEqual({ ok: true });
    const llamada = f.mock.calls[0] as unknown as [string, RequestInit] | undefined;
    expect(llamada).toBeDefined();
    const [url, init] = llamada!;
    const cabeceras = init.headers as Record<string, string>;
    expect(url).toBe("https://api.test/api/sitios/contacto");
    expect(init.method).toBe("POST");
    expect(init.credentials).toBe("omit");
    expect(init.body).toBe(JSON.stringify({ tipo: "contacto" }));
    expect(cabeceras["Content-Type"]).toBe("application/json");
    expect(cabeceras["Accept"]).toBe("application/json");
  });
  it("traduce cada error", async () => {
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(422, { errors: { email: ["mal"] } }))))
      .toEqual({ ok: false, tipo: "validacion", errores: { email: ["mal"] } });
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(429)))).toEqual({ ok: false, tipo: "limite" });
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(403)))).toEqual({ ok: false, tipo: "origen" });
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(503)))).toEqual({ ok: false, tipo: "servicio" });
    const caida = vi.fn(async () => { throw new TypeError("red"); });
    expect(await enviarContacto({}, "https://api.test", comoFetch(caida))).toEqual({ ok: false, tipo: "red" });
  });
  it("trata cualquier otro código como servicio caído", async () => {
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(500)))).toEqual({ ok: false, tipo: "servicio" });
    expect(await enviarContacto({}, "https://api.test", comoFetch(respuesta(200)))).toEqual({ ok: false, tipo: "servicio" });
  });
});

describe("canales directos", () => {
  it("valida el número de WhatsApp y agrega el código si viene", () => {
    expect(enlaceWhatsapp("56912345678", PLANTILLA, "Landing"))
      .toBe("https://wa.me/56912345678?text=" + encodeURIComponent("Hola Next-IA Sitios, quiero cotizar Landing."));
    expect(enlaceWhatsapp("56912345678", PLANTILLA, "Landing", "NS-2612-7KQ4PZ"))
      .toBe("https://wa.me/56912345678?text=" + encodeURIComponent("Hola Next-IA Sitios, quiero cotizar Landing. Código: NS-2612-7KQ4PZ"));
    expect(enlaceWhatsapp("+56 9 1234 5678", PLANTILLA, "Landing")).toBeNull();
    expect(enlaceWhatsapp("123", PLANTILLA, "Landing")).toBeNull();
  });
  it("valida el usuario de Telegram", () => {
    expect(enlaceTelegram("nextia_sitios")).toBe("https://t.me/nextia_sitios");
    expect(enlaceTelegram("a b")).toBeNull();
    expect(enlaceTelegram("abc")).toBeNull();
  });
  it("muestra solo los canales configurados", () => {
    expect(canalesVisibles(undefined, "", PLANTILLA, "un sitio")).toEqual([]);
    expect(canalesVisibles("56912345678", undefined, PLANTILLA, "un sitio"))
      .toEqual([{ etiqueta: "WhatsApp", href: enlaceWhatsapp("56912345678", PLANTILLA, "un sitio") }]);
    expect(canalesVisibles("", "nextia_sitios", PLANTILLA, "un sitio")).toEqual([{ etiqueta: "Telegram", href: "https://t.me/nextia_sitios" }]);
  });
});

describe("asistente determinista", () => {
  const fuente: Respuesta[] = [
    { p: "precios plazo alfa", r: "1" }, { p: "precios plazo beta", r: "2", slug: "x" },
    { p: "precios plazo gama", r: "3" }, { p: "precios plazo delta", r: "4" }, { p: "otra cosa", r: "5" },
  ];
  it("lee primero las FAQ de la landing", () => {
    expect(faqsDelCatalogo()[0]?.p).toBe("¿Los precios incluyen IVA?");
    expect(buscarRespuestas("¿los precios incluyen el IVA?")[0]?.p).toBe("¿Los precios incluyen IVA?");
  });
  it("ante empate devuelve exactamente las 3 primeras en el orden de la fuente", () => {
    expect(buscarRespuestas("precios plazo", fuente).map((x) => x.r)).toEqual(["1", "2", "3"]);
  });
  it("un puntaje mayor gana al orden de la fuente", () => {
    expect(buscarRespuestas("precios plazo delta", fuente)[0]?.r).toBe("4");
  });
  it("arma el enlace de cotizar y manda la demo al contacto", () => {
    expect(enlaceCotizar("demo")).toBe("/#contacto");
    expect(enlaceCotizar()).toBe("/cotizar/");
    expect(enlaceCotizar("landing")).toBe("/cotizar/?servicio=landing");
  });
  it("no responde cuando no hay coincidencia suficiente", () => {
    expect(buscarRespuestas("receta de empanadas de pino")).toEqual([]);
    expect(buscarRespuestas("precios", fuente)).toEqual([]);
  });
});

describe("formulario accesible", () => {
  it("solo se dibuja con site key y API https", () => {
    expect(formularioDisponible("1x00000000000000000000AA", "https://api.test")).toBe(true);
    expect(formularioDisponible("", "https://api.test")).toBe(false);
    expect(formularioDisponible("k", "")).toBe(false);
    expect(formularioDisponible("k", "http://api.test")).toBe(false);
    expect(formularioDisponible(undefined, undefined)).toBe(false);
  });
  it("marca el campo con error y lo describe", () => {
    expect(atributosError("email", { email: ["mal"] })).toEqual({ "aria-invalid": true, "aria-describedby": "error-email" });
    expect(atributosError("nombre", { email: ["mal"] })).toEqual({ "aria-invalid": false });
  });
  it("lleva el foco al primer campo con error en el orden del formulario", () => {
    expect(primerCampoConError({ acepta_privacidad: ["x"], email: ["y"] })).toBe("email");
    expect(primerCampoConError({})).toBeNull();
  });
  it("detecta errores de claves que no son campos visibles", () => {
    expect(primerCampoConError({ tipo: ["x"] })).toBeNull();
    expect(hayErroresFueraDeCampos({ tipo: ["x"] })).toBe(true);
    expect(hayErroresFueraDeCampos({ email: ["x"] })).toBe(false);
  });
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-contacto-seguro 5 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- libContacto'
bash $S/verificar.sh sitios-contacto-seguro 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- libContacto politicaRed catalogo'
bash $S/verificar.sh sitios-contacto-seguro 5 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: los módulos nuevos no existen. Verde: `15 passed` en `libContacto.test.ts`; `politicaRed.test.ts` y
`catalogo.test.ts` sin fallos.

**Commit:** `git commit --only -- astro-sitios/src/lib/politicaRed.ts astro-sitios/tests/politicaRed.test.ts astro-sitios/src/lib/sitiosApi.ts astro-sitios/src/lib/contacto.ts astro-sitios/src/lib/asistente.ts astro-sitios/src/lib/formularioContacto.ts astro-sitios/tests/libContacto.test.ts` (con el `add` acotado previo de los nuevos).

## Tarea 6: islas, ubicación en las páginas, CSP generada sobre `dist/` y estado

**Archivos:**

- `astro-sitios/.env.example` (ya existe, de `sitios-catalogo-y-paginas`): **agregar al final, sin tocar lo
  existente**, `PUBLIC_SITIOS_API_URL=` y `PUBLIC_SITIOS_TURNSTILE_SITE_KEY=` (públicos; los completa César).
  Quedan seis variables: `PUBLIC_SITE_URL`, `PUBLIC_PRECIOS_APROBADOS`, `PUBLIC_WHATSAPP_NUMERO`, `PUBLIC_TELEGRAM_USUARIO`,
  `PUBLIC_SITIOS_API_URL`, `PUBLIC_SITIOS_TURNSTILE_SITE_KEY` (lo comprueba `cspScript.test.ts`).
- `astro-sitios/src/lib/turnstile.d.ts` (nuevo, tipos sin paquete):

```ts
declare global {
  interface Window {
    turnstile?: {
      render(el: HTMLElement, o: { sitekey: string; action: string; callback: (t: string) => void; "error-callback"?: () => void; "expired-callback"?: () => void }): string;
      reset(id: string): void;
    };
  }
}
export {};
```

- `astro-sitios/src/components/FormularioContacto.tsx` (isla `client:visible`), props `tipo: "contacto" | "estudio"`:
  - lee `import.meta.env.PUBLIC_SITIOS_TURNSTILE_SITE_KEY` y `PUBLIC_SITIOS_API_URL`; si
    `!formularioDisponible(siteKey, apiUrl)`, dibuja solo `<p>{MENSAJES.noDisponible}</p>` (los botones de
    WhatsApp y Telegram ya los dibuja la página);
  - cada control lleva `id={`campo-${campo}`}` y su `<Label htmlFor={`campo-${campo}`}>` (también las casillas
    `acepta_privacidad` y `acepta_portafolio`);
  - `<form method="post" noValidate onSubmit={…}>` (con `preventDefault`); el `<button type="submit">` se
    renderiza con `disabled` hasta que `useEffect(() => setHidratado(true), [])` corre, y debajo un
    `<noscript>` con `MENSAJES.noDisponible`. Así, antes de hidratar o sin JS, el navegador nunca hace un GET con
    nombre, correo, teléfono y mensaje en la URL (Ley 21.719, minimización);
  - errores de claves fuera de `CAMPOS` (`hayErroresFueraDeCampos`) muestran `MENSAJES.validacionGeneral` en un
    `<p role="alert">`; Turnstile vive en `<div id="campo-cf-turnstile-response" tabIndex={-1}>` con su
    `<p id="error-cf-turnstile-response">`, para que el foco y `aria-describedby` funcionen también ahí;
  - campos según `CAMPOS` con las primitivas `ui/input`, `ui/label`, `ui/textarea`, `ui/select`, `ui/button`
    (presupuesto solo si `tipo === "estudio"`, con su nota `[PENDIENTE CÉSAR…]`);
  - las dos casillas son `<input type="checkbox">` **nativos** con su `<label>` (no hay primitiva de casilla y
    no se crea): `acepta_privacidad` «Acepto la política de privacidad (versión sitios-v1)» con enlace a
    `/legal/privacidad/`, obligatoria; `acepta_portafolio` con `TEXTO_PORTAFOLIO`, **desmarcada por omisión** y
    opcional. Encima de las casillas, `TEXTO_BASE_LICITUD`;
  - si `tipo === "estudio"`, el aviso «No escribas datos personales de terceros ni información sensible»;
  - trampa `sitio_web`: `<div aria-hidden="true" style={{ position: "absolute", left: "-10000px" }}>` con
    `<input name="sitio_web" tabIndex={-1} autoComplete="off">`;
  - Turnstile: en `useEffect`, carga una sola vez `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit`
    (un `<script async defer>` agregado al `head` con `src` fijo), y al cargar
    `window.turnstile?.render(contenedor, { sitekey, action: "contacto", callback: setToken, "expired-callback": () => { setToken(""); window.turnstile?.reset(widgetId); } })`,
    guardando el `widgetId` (el token vence a los 300 s);
    después de cualquier respuesta que no sea `ok`, `window.turnstile?.reset(widgetId)`;
  - envío con `enviarContacto(datos, apiUrl)` y `datos` exactamente
    `{ tipo, service_code: null, nombre, email, telefono: telefono || null, mensaje: mensaje || null, presupuesto: tipo === "estudio" ? (presupuesto || null) : null, acepta_privacidad, acepta_portafolio, sitio_web, "cf-turnstile-response": token }`
    (las casillas como `boolean`; `presupuesto` en `null` fuera del Estudio por `prohibited_unless`); errores en texto en `<p id={idError(campo)}>` junto a cada
    campo, `atributosError` en cada control y foco al `primerCampoConError`; `limite`/`origen`/`servicio`/`red`
    muestran su `MENSAJES`; éxito en `<p role="status">` con `MENSAJES.exito`. Ningún `dangerouslySetInnerHTML`.
- `astro-sitios/src/components/Asistente.tsx` (isla `client:idle`): botón «Preguntar al asistente» que abre
  `ui/dialog` (atrapa el foco, cierra con Esc y devuelve el foco al botón); input con label «Tu pregunta»;
  muestra hasta 3 resultados de `buscarRespuestas` (pregunta, respuesta como texto, y enlaces «Ver el servicio»
  → `/<slug>/` si hay `slug`, y «Cotizar» → `enlaceCotizar(slug)`); sin resultados,
  `NO_LO_ENCUENTRO` y los enlaces de `canalesVisibles(import.meta.env.PUBLIC_WHATSAPP_NUMERO, import.meta.env.PUBLIC_TELEGRAM_USUARIO, landing().contacto.mensaje_whatsapp, "un sitio")`
  (`landing` importado de `../lib/catalogo`).
  Nunca llama a un LLM ni a la red.
- Ubicación: `src/pages/index.astro` en `#contacto`, después de los botones existentes:
  `<FormularioContacto client:visible tipo="contacto" />`; en `#faq`, después de los `<details>`:
  `<Asistente client:idle />` (spec §11). `src/pages/estudio.astro` en `#formulario-alcance`:
  `<FormularioContacto client:visible tipo="estudio" />`. `src/pages/[servicio].astro` en `#faq`:
  `<Asistente client:idle />`. No se agregan botones de canales (ya existen). `/demo/` no lleva formulario.
- `astro-sitios/src/components/CanalesDirectos.astro` (nuevo; lo usa `sitios-cotizador` como `<CanalesDirectos />`):
  prop opcional `servicio = "un sitio"`; dibuja un enlace por cada elemento de
  `canalesVisibles(import.meta.env.PUBLIC_WHATSAPP_NUMERO, import.meta.env.PUBLIC_TELEGRAM_USUARIO, landing().contacto.mensaje_whatsapp, servicio)`
  y nada si la lista está vacía. Sin lógica propia ni variables nuevas. Este plan **no** lo coloca en páginas que
  ya tienen los botones de `sitios-catalogo-y-paginas`.
- `astro-sitios/scripts/csp.mjs` (nuevo, Node puro sin dependencias): recorre `dist/**/*.html`, extrae cada
  `<script>` **sin** `src` cuyo `type` no sea `application/ld+json`, calcula
  `'sha256-' + base64(sha256(contenido exacto))`, y escribe `dist/_headers`:

```
/*
  Content-Security-Policy: default-src 'self'; script-src 'self' https://challenges.cloudflare.com <hashes>; frame-src https://challenges.cloudflare.com; connect-src 'self' <origen de PUBLIC_SITIOS_API_URL si es https>; img-src 'self' data:; style-src 'self' 'unsafe-inline'; form-action 'self'; frame-ancestors 'none'; base-uri 'self'; object-src 'none'
  Referrer-Policy: strict-origin-when-cross-origin
  X-Content-Type-Options: nosniff
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

  Uso: `node scripts/csp.mjs [dirDist]` (por omisión `dist`, relativo a `process.cwd()`). **No importa `vite`**
  (es dependencia transitiva, no declarada): un lector mínimo propio lee `.env` y luego `.env.production` de
  `process.cwd()` si existen, toma solo las líneas `^PUBLIC_[A-Z0-9_]+=(.*)$` (sin comillas envolventes) y
  `process.env` prevalece sobre ambos, para que un `astro-sitios/.env` de despliegue también cuente. El origen de la API es `new URL(PUBLIC_SITIOS_API_URL).origin` solo si empieza con `https://`; si
  falta, `connect-src 'self'`. **Si algún HTML trae la isla `FormularioContacto` con un `<form` dentro y no hay
  origen `https`, el script imprime `csp: formulario sin PUBLIC_SITIOS_API_URL https` y sale con código 1**
  (así un build de producción mal configurado no publica un formulario que el navegador bloquearía). No se
  crea `public/_headers`. Si alguna línea de `_headers` supera 2.000 caracteres (límite por línea de Cloudflare
  Pages; confirmarlo en su documentación vigente y, si difiere, usar el valor documentado y anotarlo en el
  informe), imprime `csp: cabecera demasiado larga` y sale con código 1.
- `astro-sitios/package.json`: agregar el script `"postbuild": "node scripts/csp.mjs"` (npm lo corre solo tras
  `npm run build`). No se agregan dependencias.
- `docs/ESTADO.md`: agregar al final de la sección «Next-IA Sitios» estas dos viñetas:
  «- `POST /api/sitios/contacto` con Turnstile, leads cifrados y purga a 12 meses; formulario, alcance del
  Estudio y asistente de FAQ en `astro-sitios` (la CSP solo rige en un hosting que lea `_headers`).» y
  «- Build canónico de verificación de `astro-sitios` (lo usan todos los planes siguientes): `rm -rf astro-sitios/dist && env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build` y luego `npm test` y `npm run test:dist`.».

**Test (primero):** `astro-sitios/tests/publicadoContacto.dist.ts` (lee `dist/`; lo corre `npm run test:dist`, no `npm test`, porque exige el build con las variables de Turnstile; el typecheck lo revisa por caer en `tests/**/*.ts`)

```ts
import { describe, expect, it } from "vitest";
import { createHash } from "node:crypto";
import { readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";

const raiz = new URL("..", import.meta.url).pathname;
const dist = join(raiz, "dist");
const html = (ruta: string) => readFileSync(join(dist, ruta), "utf8");
function archivos(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? archivos(p) : [p];
  });
}
function seccion(pagina: string, id: string): string {
  const inicio = pagina.indexOf(`id="${id}"`);
  expect(inicio, id).toBeGreaterThan(-1);
  const fin = pagina.indexOf("</section>", inicio);
  return pagina.slice(inicio, fin === -1 ? undefined : fin);
}

describe("formularios publicados", () => {
  it("el inicio trae el formulario de contacto pre-renderizado y accesible", () => {
    const c = seccion(html("index.html"), "contacto");
    expect(c).toMatch(/<astro-island[^>]*component-url="[^"]*FormularioContacto/);
    for (const etiqueta of ["Nombre", "Correo", "Teléfono (opcional, para WhatsApp)", "Mensaje"]) {
      expect(c).toContain(`>${etiqueta}<`);
    }
    for (const campo of ["nombre", "email", "telefono", "mensaje", "acepta_privacidad", "acepta_portafolio"]) {
      expect(c).toMatch(new RegExp(`<label[^>]*for="campo-${campo}"`));
      expect(c).toMatch(new RegExp(`id="campo-${campo}"`));
    }
    expect(c).toMatch(/<div aria-hidden="true"[^>]*>\s*<input[^>]*name="sitio_web"[^>]*tabindex="-1"/);
    const portafolio = c.match(/<input[^>]*name="acepta_portafolio"[^>]*>/)?.[0] ?? "";
    expect(portafolio).toContain('type="checkbox"');
    expect(portafolio).not.toMatch(/\bchecked\b/);
    expect(c).toContain('href="/legal/privacidad/"');
    expect(c).toMatch(/<form[^>]*method="post"/);
    const enviar = c.match(/<button[^>]*type="submit"[^>]*>/)?.[0] ?? "";
    expect(enviar).toMatch(/\bdisabled\b/);
    expect(c).toContain("[PENDIENTE CÉSAR: plazo de retención de contactos");
  });
  it("el Estudio trae el formulario de alcance con presupuesto y aviso", () => {
    const c = seccion(html("estudio/index.html"), "formulario-alcance");
    expect(c).toMatch(/<astro-island[^>]*component-url="[^"]*FormularioContacto/);
    expect(c).toContain("Presupuesto aproximado");
    expect(c).toContain("No escribas datos personales de terceros ni información sensible");
  });
  it("el asistente está en el inicio", () => {
    expect(seccion(html("index.html"), "faq")).toMatch(/<astro-island[^>]*component-url="[^"]*Asistente/);
  });
});

describe("CSP generada", () => {
  it("permite cada script en línea por su hash y nada inseguro", () => {
    const cabeceras = readFileSync(join(dist, "_headers"), "utf8");
    const scriptSrc = cabeceras.match(/script-src ([^;]+);/)?.[1] ?? "";
    let enLinea = 0;
    for (const f of archivos(dist).filter((x) => x.endsWith(".html"))) {
      for (const m of readFileSync(f, "utf8").matchAll(/<script(?![^>]*\bsrc=)([^>]*)>([\s\S]*?)<\/script>/g)) {
        if (/application\/ld\+json/.test(m[1] ?? "")) continue;
        enLinea += 1;
        const hash = createHash("sha256").update(m[2] ?? "", "utf8").digest("base64");
        expect(scriptSrc, f).toContain(`'sha256-${hash}'`);
      }
    }
    expect(enLinea).toBeGreaterThan(0);
    expect(scriptSrc).toMatch(/^'self' https:\/\/challenges\.cloudflare\.com /);
    expect(cabeceras).not.toMatch(/unsafe-eval/);
    expect(scriptSrc).not.toContain("unsafe-inline");
    expect(cabeceras).toContain("frame-src https://challenges.cloudflare.com;");
    expect(cabeceras).toContain("connect-src 'self' https://api.sitios.next-ia.cl;");
    expect(cabeceras).toContain("frame-ancestors 'none'");
    for (const l of cabeceras.split("\n")) expect(l.length).toBeLessThanOrEqual(2000);
  });
});

describe("sin HTML crudo", () => {
  it("ningún componente usa dangerouslySetInnerHTML ni set:html fuera de serializarJsonLd", () => {
    for (const f of archivos(join(raiz, "src")).filter((x) => /\.(astro|tsx|ts)$/.test(x))) {
      for (const l of readFileSync(f, "utf8").split("\n")) {
        expect(l, f).not.toContain("dangerouslySetInnerHTML");
        if (l.includes("set:html")) expect(l, f).toMatch(/set:html=\{serializarJsonLd\(/);
      }
    }
  });
});
```

Y `astro-sitios/tests/cspScript.test.ts` (corre en `npm test`; no depende de `dist/`):

```ts
import { describe, expect, it } from "vitest";
import { spawnSync } from "node:child_process";
import { mkdirSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";

const raiz = new URL("..", import.meta.url).pathname;
const script = join(raiz, "scripts", "csp.mjs");
const isla = '<html><body><astro-island component-url="/_astro/FormularioContacto.abc.js"><form></form></astro-island><script type="module">x()</script></body></html>';

const sinFormulario = '<html><body><p>hola</p><script type="module">y()</script></body></html>';

function correr(entorno: Record<string, string>, pagina: string = isla, archivoEnv?: string): { status: number | null; cabeceras: string; error: string } {
  const dir = mkdtempSync(join(tmpdir(), "csp-"));
  try {
    mkdirSync(join(dir, "dist"));
    writeFileSync(join(dir, "dist", "index.html"), pagina);
    if (archivoEnv !== undefined) writeFileSync(join(dir, ".env"), archivoEnv);
    const r = spawnSync(process.execPath, [script, "dist"], { cwd: dir, env: { PATH: process.env.PATH ?? "", ...entorno } });
    let cabeceras = "";
    try { cabeceras = readFileSync(join(dir, "dist", "_headers"), "utf8"); } catch { cabeceras = ""; }
    return { status: r.status, cabeceras, error: r.stderr.toString() + r.stdout.toString() };
  } finally {
    rmSync(dir, { recursive: true, force: true });
  }
}

describe("generador de la CSP", () => {
  it("falla con su mensaje si hay formulario y no hay API https", () => {
    for (const entorno of [{}, { PUBLIC_SITIOS_API_URL: "http://api.test" }]) {
      const r = correr(entorno);
      expect(r.status).toBe(1);
      expect(r.error).toContain("csp: formulario sin PUBLIC_SITIOS_API_URL https");
    }
  });
  it("sin formulario ni API publica connect-src solo propio", () => {
    const r = correr({}, sinFormulario);
    expect(r.status).toBe(0);
    expect(r.cabeceras).toContain("connect-src 'self';");
  });
  it("con API https escribe la cabecera con connect-src y el hash del script en línea", () => {
    const r = correr({ PUBLIC_SITIOS_API_URL: "https://api.test/base" });
    expect(r.status).toBe(0);
    expect(r.cabeceras).toContain("connect-src 'self' https://api.test;");
    expect(r.cabeceras).toMatch(/script-src 'self' https:\/\/challenges\.cloudflare\.com 'sha256-[A-Za-z0-9+/=]+'/);
  });
  it("lee la URL de la API desde el .env del directorio", () => {
    const r = correr({}, isla, "OTRA=1\nPUBLIC_SITIOS_API_URL=https://api.test\n");
    expect(r.status).toBe(0);
    expect(r.cabeceras).toContain("connect-src 'self' https://api.test;");
  });
  it("documenta las seis variables públicas del build", () => {
    const ejemplo = readFileSync(join(raiz, ".env.example"), "utf8");
    for (const v of ["PUBLIC_SITE_URL", "PUBLIC_PRECIOS_APROBADOS", "PUBLIC_WHATSAPP_NUMERO", "PUBLIC_TELEGRAM_USUARIO", "PUBLIC_SITIOS_API_URL", "PUBLIC_SITIOS_TURNSTILE_SITE_KEY"]) {
      expect(ejemplo).toMatch(new RegExp(`^${v}=`, "m"));
    }
  });
});
```

El test «sin variables de contacto no dibuja botones» de `paginas.dist.ts` (de `sitios-catalogo-y-paginas`)
sigue cubriendo los canales con el mismo build.

**Verificación** (build con la clave de prueba **pública** de Turnstile `1x00000000000000000000AA`, documentada
por Cloudflare para pruebas, la URL por omisión de la API, y sin número ni usuario; el `find` asegura que ningún
`.env*` local cuele valores):

```
bash $S/verificar.sh sitios-contacto-seguro 6 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- cspScript'
bash $S/verificar.sh sitios-contacto-seguro 6 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-contacto-seguro 6 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-contacto-seguro 6 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-contacto-seguro 6 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: `scripts/csp.mjs` no existe. Verde: el build termina en 0 (incluye `astro check` y el `postbuild`);
`npm test` sin fallos, con `5 passed` en `cspScript.test.ts` (incluidos `catalogo.test.ts`, `politicaRed.test.ts` y
`libContacto.test.ts`); `test:dist` sin fallos, con `5 passed` en `publicadoContacto.dist.ts` más
`redPublicada.dist.ts` y `paginas.dist.ts`; typecheck en 0.

**Verificación en vivo de la UI** (`CLAUDE.md` §2, captura → corregir → captura): con el build hecho,
`~/bin/carga-segura astro -- npm --prefix astro-sitios run preview` y, si el constructor tiene navegador (MCP
`playwright` o `chrome-devtools`), capturas de `/#contacto`, `/estudio/#formulario-alcance` y el diálogo del
asistente abierto, a 360 px y a 1280 px, guardadas en `.superpowers/minimax/sitios-contacto-seguro/capturas/`
(no se commitean). Recorrido con teclado: el formulario completo con Tab (foco visible en cada control y en
las casillas); el botón de envío está deshabilitado en el HTML y se habilita al hidratar; con Playwright,
`page.route('https://api.sitios.next-ia.cl/api/sitios/contacto', r => r.fulfill({ status: 422, contentType: 'application/json', body: '{"errors":{"email":["Ese correo no parece válido: revisa que tenga @ y un dominio."]}}' }))`,
enviar el formulario (Turnstile de prueba resuelto) y comprobar que `document.activeElement.id === 'campo-email'`
y que el texto del error se ve junto al campo; el diálogo del asistente abre con Enter,
atrapa el foco, cierra con Esc y el foco vuelve al botón. Si no tiene navegador, lo escribe en `bloqueo.md`
como «verificación en vivo pendiente para el arquitecto»; nunca se da por cubierta en silencio. Detener el
`preview` por su PID al terminar (nunca `pkill -f`).

**Commit:** `git commit --only -- astro-sitios/.env.example astro-sitios/src/lib/turnstile.d.ts astro-sitios/src/components/FormularioContacto.tsx astro-sitios/src/components/Asistente.tsx astro-sitios/src/components/CanalesDirectos.astro astro-sitios/src/pages/index.astro astro-sitios/src/pages/estudio.astro "astro-sitios/src/pages/[servicio].astro" astro-sitios/scripts/csp.mjs astro-sitios/package.json astro-sitios/tests/publicadoContacto.dist.ts astro-sitios/tests/cspScript.test.ts docs/ESTADO.md` (con el `add` acotado previo de los nuevos).

## Verificación final

```
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Antibots app/Avisos app/Sitios/Contacto app/Http/Middleware/OrigenSitios.php app/Http/Requests/Sitios app/Http/Controllers/Api/Sitios app/Jobs/Sitios app/Console/Commands/Sitios app/Models/SitiosLead.php app/Providers/AppServiceProvider.php config/sitios.php routes/api.php routes/console.php database/migrations/2026_12_11_000001_create_sitios_leads_table.php tests/Feature/Sitios/TurnstileTest.php tests/Feature/Sitios/IpClienteTest.php tests/Feature/Sitios/ContactoTest.php tests/Feature/Sitios/AvisoYPurgaTest.php tests/Feature/Sitios/ConfiguracionTest.php tests/Fakes"'
bash $S/verificar.sh sitios-contacto-seguro final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-contacto-seguro final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-contacto-seguro final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-contacto-seguro/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-contacto-seguro final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-contacto-seguro/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD | grep -vE "^(astro-sitios/|filament-admin/(app/|config/sitios\.php$|config/cors\.php$|database/migrations/2026_12_11_|resources/catalog/|routes/(api|console)\.php$|tests/|\.env\.example$)|\.env\.example$|docs/(CONTRATO-SITIOS|ESTADO)\.md$|\.superpowers/)")"'
bash $S/verificar.sh sitios-contacto-seguro final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-contacto-seguro/base.txt)" .'
bash $S/verificar.sh sitios-contacto-seguro final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-contacto-seguro/base.txt)" .'
```

Nota: la comprobación de alcance del diff compara contra la base sellada de **este** plan; si los planes de los
que depende se construyeron en la misma rama después de esa base, sus archivos ya caen dentro de los prefijos
permitidos (`astro-sitios/`, `filament-admin/app/`, `filament-admin/config/sitios.php`,
`filament-admin/resources/catalog/`, `filament-admin/tests/`, `filament-admin/.env.example`, `.env.example` de la
raíz y `docs/ESTADO.md`).
`config/cors.php` solo aparece si el test de preflight obligó a crearlo (Tarea 3).

## Fuera de alcance

- La demo gratis: es una cotización del servicio `demo` con su tope de 1 por correo cada 30 días; la hace
  `sitios-cotizador` (spec §6.7 y §15).
- Las 10 preguntas comerciales fijas del asistente (spec §6.1): no existen en el catálogo. `[PENDIENTE CÉSAR:
  redactar las 10 preguntas comerciales]`; cuando existan, se agregan al catálogo y `buscarRespuestas` las toma
  sin cambiar su forma.
- Panel Filament de leads (siguiente iteración), correo de confirmación al cliente, LLM en el asistente.
- Claves reales de Turnstile, Telegram, IPs de `cloudflared` y WhatsApp (César, en `.env`); cualquier cambio en
  `bootstrap/app.php`, `config/nextia.php`, en las rutas o tablas de Next-IA; `astro-front/`.
- **Riesgo de hosting (spec §17.10):** `dist/_headers` solo lo aplican Cloudflare Pages (o Netlify). Si César
  elige Coolify, la misma CSP debe configurarse en el servidor que sirva el estático (pendiente de César); este
  plan no lo hace.
- Programar `schedule:work` en producción (despliegue).
- Cambiar el CTA de `/demo/` a `/cotizar/?servicio=demo` y sus aserciones en `paginas.dist.ts`: lo hace
  `sitios-cotizador`, que crea `/cotizar/`. Hasta entonces la demo entra por el contacto como lead «general».
- Publicar el formulario en producción antes de cerrar `/legal/privacidad/` y el plazo de retención (ver
  «Prerrequisitos de despliegue» en `docs/CONTRATO-SITIOS.md`).

## Sellado forzado (César, 10-dic)

Se agotaron las 5 rondas de crítica (las hizo opus en todas; en la ronda 5 `deepseek` se omitió por falta de saldo).
Las 13 objeciones de la ronda 5 se aplicaron completas en este cuerpo y no quedan objeciones mayores abiertas.
Se sella con `ARQ_CRITICA_PLAN=0` porque una sexta ronda excede el tope. Lo que queda sin una crítica externa
que lo confirme, todo menor:

- Las correcciones de la ronda 5 no pasaron por otra crítica; el revisor de la construcción debe mirarlas en
  particular: formulario sin JS (`method="post"`, botón deshabilitado, `<noscript>`), lector de `.env` de
  `csp.mjs` y `enlaceCotizar`.
- El límite de 2.000 caracteres por línea de `_headers` es de memoria del crítico; el constructor lo confirma en
  la documentación de Cloudflare Pages y ajusta el valor si difiere (ya indicado en la Tarea 6).
- El `hostname` que devuelven las claves de prueba de Turnstile no se verificó; queda documentado como paso
  local en `CONTRATO-SITIOS.md`.
- CORS queda abierto (`*`, sin credenciales) por decisión explícita; restringirlo exigiría tocar la
  configuración que comparte la lista de espera de Next-IA.

PLAN_LISTO
