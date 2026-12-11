## Datos de cliente: no

Copia literal del plan sellado `portal-subdominio` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: el portal sale en portal.hefesto-studio.cl (solo por VPN) sin reclamar ni afectar el apex

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-subdominio` · rama
`feature/portal-subdominio`, creada desde `origin/develop` (978df53).

## Objetivo

Decisión de César (1-dic-2026): el portal se lanza primero en **`https://portal.hefesto-studio.cl`**, alcanzable
**solo por la VPN**. El sitio estático actual de Studio se queda intacto en el apex `hefesto-studio.cl` (Cloudflare
Pages). El lanzamiento **no toca el apex ni `www`**. Abrir el portal al público por túnel y el cambio del apex
(una landing que cubra todo el contenido estático y un 301 por URL) son pasos aparte que decide César.

Este plan ajusta para `portal.hefesto-studio.cl` todo lo que depende del host y hace que el portal no pueda reclamar
ni afectar el apex. Incorpora las decisiones del arquitecto del 1-dic (`__Host-` obligatorio, candado de solo VPN en
la aplicación, nada de dominios escritos en el código) y las seis objeciones de la crítica de Copilot (candado antes
de CORS y después de `TrustProxies`, solapamiento de subredes, Domain realmente vacío, validación del Host con
excepciones para los chequeos de salud, rutas verificadas y compatibilidad con PHP).

1. **Tarea 1.** En producción la cookie de sesión es siempre `__Host-`, sin `Domain` (se rechaza cualquier valor,
   incluidos el host exacto y los espacios en blanco), con `Path=/` y `Secure`, haya o no `MAQUETAS_HOST`.
   `config/session.php` convierte un `SESSION_DOMAIN` en blanco en `null`, y un test comprueba que el `Set-Cookie`
   emitido no lleva `Domain`.
2. **Tarea 2.** Candado de solo VPN en la aplicación (`PORTAL_SOLO_VPN`, `PORTAL_VPN_CIDRS`). Va en la pila global
   **justo después de `TrustProxies`** y **antes** de todo middleware que pueda responder primero (CORS y origen del
   área de cliente, aislamiento del host de maquetas, `HandleCors`). En producción la bandera es obligatoria, y el
   arranque rechaza cualquier solapamiento entre las subredes de la VPN y `TRUSTED_PROXIES`.
3. **Tarea 3.** Validación del Host: solo el host de `APP_URL` (y `MAQUETAS_HOST`, si existe). La única excepción es
   `/up` con `Host` local desde la interfaz local (healthcheck del contenedor). El resto responde 404 y nunca llega a
   `route()` ni a `url()`.
4. **Tarea 4.** Mientras el host no esté en `DOMINIOS_INDEXABLES`, cada página pública lleva también
   `<meta name="robots" content="noindex, nofollow">`.
5. **Tarea 5.** `.env.example`, `config/area-cliente.php` y `README-despliegue.md` documentan los valores del
   lanzamiento.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-subdominio/pest.sh [args de pest]` (si el script no existe, es un bloqueo del entorno:
  repórtalo, no lo crees tú).
- No cambies dependencias. No toques Caddy, DNS, Cloudflare, `docker-compose*.yml`, `Dockerfile` ni workflows: son
  de los carriles de infraestructura (ver «Pasos de infraestructura»).
- No escribas `hefesto-studio.cl` ni `www.hefesto-studio.cl` en ningún valor activo de configuración (línea sin
  comentar) ni en código de `app/` o `config/`. Solo pueden aparecer en comentarios rotulados como ejemplo, en la
  documentación o en los tests.
- PHP del proyecto: `composer.json:15` exige `"php": "^8.4"`. Las constantes de clase tipadas (PHP ≥ 8.3) están
  permitidas.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- No prometas cumplimiento legal: ningún texto puede decir que el cliente «cumple» o «queda preparado para cumplir» la ley (choca con «no certifica ni garantiza»).
- El envoltorio de pruebas es `~/.local/state/portal-subdominio/pest.sh`.
- `pest.sh` es el motor fijo del arquitecto y la única excepción autorizada: no se abre, no se lee, no se copia ni se reproduce su contenido; solo se invoca con el comando literal de este plan.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Régimen del 2-dic: qué se verifica en local y qué en GitHub (manda sobre cualquier comando de abajo)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código.
La verificación pesada la hace el CI del PR en GitHub. Por eso:
- **En local** corres solo: los tests de **un archivo** (`pest.sh tests/.../Archivo.php`, con o sin `--filter`), el rojo y el
  verde de cada tarea, y `./vendor/bin/pint --test` (o `npm run check` en repos Node). Siempre por `carga-segura`.
- **No corres en local** (aunque el plan los liste más abajo): suites por carpeta, la suite completa, `phpstan`,
  `npm run build`, `npm ci`, Playwright ni E2E. Quedan retirados de las tareas y los cubre el CI del PR.
- Cada tarea necesita al menos su verde de archivo único registrado con `verificar.sh <slug> <N>`.
- La verificación final la registra el arquitecto, no tú: abre el PR borrador a `develop` y corre
  `verificar.sh <slug> final 'gh pr checks <N> --watch --interval 300 --fail-fast -R buguenocesar92/<repo>'`.
- Si un test de archivo único falla por algo ajeno al cambio, lo anotas en `bloqueo.md` y **sigues con la tarea
  siguiente**; no te detienes. El CI decide.

## Diagnóstico

Ajustes que dependen del host, revisados en `978df53`:

**APP_URL (la única fuente del host del portal)**
- `.env.example:6`: `APP_URL=http://localhost:8000`. Es la plantilla de desarrollo y está bien así. No documenta el
  host de producción.
- `config/app.php` no declara `url`, así que rige el valor por defecto del framework (`env('APP_URL', 'http://localhost')`).
  En producción, `ArranqueDeProduccion.php:57-62` ya rechaza un APP_URL sin https o con localhost.
- `docker-compose.prod.yml:13` y `README-despliegue.md:36`: APP_URL llega del `app.env` de la isla
  (`APP_URL=https://<dominio>`, rol `islas` de infra-contabo). `docker-compose.yml:40,102` es solo desarrollo.
  Los healthchecks del contenedor son `docker-compose.prod.yml:109` y `Dockerfile:304`
  (`curl -fsS http://localhost:8000/up`): llegan con `Host: localhost` desde `127.0.0.1`.
- `/internal/health` lo consulta el host por la VPN contra el **dominio del portal**
  (`docs/superpowers/specs/2026-10-13-portal-isla-design.md:28,91`: `https://<dominio>/internal/health` con
  `--resolve`), así que llega con el Host de `APP_URL` y no necesita excepción de Host.
- `app/Providers/AppServiceProvider.php:403-405`: `URL::forceScheme('https')` en producción. No se fuerza el host:
  `forceRootUrl` no se usa en ningún lado.
- En el código no hay ningún host de Hefesto escrito a mano. Solo aparecen ejemplos en comentarios:
  `config/area-cliente.php:15` y `.env.example:344,350` (`https://hefesto.cl`).

**Cookies**
- `config/session.php:160`: `'domain' => env('SESSION_DOMAIN')`. Un valor con solo espacios (`'   '`) pasa tal
  cual. Symfony lo emite como atributo, porque `vendor/symfony/http-foundation/Cookie.php:342-343` agrega
  `; domain=…` siempre que `getDomain()` sea verdadero, y un string con espacios lo es. Hay que normalizarlo
  (Tarea 1).
- `config/session.php:131-134`: nombre de la cookie sin `__Host-`. `:147` `path` es `/`. `:176` `secure` ya es
  obligatorio en producción (`ArranqueDeProduccion.php:47-49`).
- `app/Support/Seguridad/AislamientoDeCookiesDeMaquetas.php:33-35`: las guardas de dominio (`:40`) y `__Host-`
  (`:53`, `:73-95`) **solo corren con `MAQUETAS_HOST`**. Al lanzar, sin maquetas, no hay ninguna regla.
  `ArranqueDeProduccion.php:90` llama a `problemas(true)` y tiene que pasar a `problemas(false)` para no repetir
  mensajes. Los tests que llaman a `AislamientoDeCookiesDeMaquetas::problemas(true)` directamente
  (`CookiesFueraDelHostDeMaquetasTest.php:111-152`) siguen valiendo.
- Tests con una configuración de producción «sana» que espera `toBe([])` y que hay que completar:
  `tests/Feature/Seguridad/HerenciaDelScaffoldTest.php:90-104` (`configuracionDeProduccionSana()`),
  `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php:233` y `:255`, y
  `tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php:78`.

**Pila global de middleware (Laravel 13.42, verificado en `vendor/`)**
- `vendor/laravel/framework/src/Illuminate/Foundation/Configuration/Middleware.php:513-536`
  (`getGlobalMiddleware()`): primero van los `prepend`, luego los de fábrica en este orden: `ValidatePathEncoding`,
  `InvokeDeferredCallbacks`, `TrustHosts` (solo si se llamó `trustHosts()`), `TrustProxies`, `HandleCors`,
  `PreventRequestsDuringMaintenance`, … Al final van los `append`. Las sustituciones (`replace`) se aplanan en su
  lugar (`Arr::flatten`, `:527-529`).
- `:247-253` `insertAfter(string $search, array|string $middleware)`: reemplaza `$search` por
  `[$search, ...$middleware]`. **Es la forma de quedar justo después de `TrustProxies` y antes de `HandleCors`.**
- `bootstrap/app.php:80-93`: hoy `AsignarIdDePeticion`, `AislarHostDeMaquetas`, `CorsDelAreaCliente` y
  `OrigenDelAreaCliente` van con `prepend`, es decir **antes de `TrustProxies`**. Orden efectivo: `Origen`, `Cors`,
  `Aislar`, `AsignarId`. Tres de ellos pueden responder antes de llegar al router: preflight 204, 403 de origen y 404
  de maquetas. `AsignarIdDePeticion` nunca corta la petición (`app/Http/Middleware/AsignarIdDePeticion.php:31`) y se
  queda como está.
- `TrustProxies` es quien aplica `TRUSTED_PROXIES` a `$request->ip()`. `AppServiceProvider.php:349-350` solo hace
  `TrustProxies::at(...)` (`ProxiesDeConfianza.php:46-54`: confía en `X-Forwarded-For` y `-Proto`, no en `-Host`).
  Cualquier cosa anterior a `TrustProxies` ve la IP de la puerta de enlace de la isla.
- `tests/Feature/CandadosDelEcosistemaTest.php:167-172` exige que `bootstrap/app.php` no contenga `trustProxies`
  (con minúscula). Usar `TrustProxies::class` con `insertAfter` no lo rompe. Tampoco se llama a
  `$middleware->trustHosts()`: el `TrustHosts` de Laravel se desactiva en `local` y en los tests
  (`vendor/laravel/framework/src/Illuminate/Http/Middleware/TrustHosts.php:99-103`) y no se podría probar.

**Acceso solo por VPN**
- `app/Http/Middleware/SoloPorWireGuard.php:24-35`: 404 fuera de `admin.allowed_cidrs` con `IpUtils::checkIp`.
  Protege solo el panel, Livewire, FilePond (`AppServiceProvider.php:364,386,391`) y `/internal/health`
  (`bootstrap/app.php:61-63`). El sitio, `/app`, `/consola` y las API responden a cualquier IP.
- Dos bloques CIDR o son disjuntos o uno contiene al otro. Por eso hay solapamiento **si y solo si** la dirección de
  uno cae dentro del otro, mirado **en los dos sentidos**. `IpUtils::checkIp` devuelve falso cuando las familias
  (v4 y v6) no coinciden.

**CSP, HSTS, CORS, Turnstile, indexación, correo y maquetas**
- CSP (`app/Support/Csp/PoliticaBase.php:32-42`, `PoliticaConTurnstile.php:15-22`, `PoliticaDeMaqueta.php:29,35`,
  `PoliticaDelPanel.php:43`): todo es `'self'` o se deriva de `APP_URL`, sin el apex. Sin cambios.
  HSTS `includeSubDomains` (`CabecerasDeEndurecimiento.php:47-49`) desde el portal no alcanza al apex.
- CORS pública `config/cors.php:13-27`: solo GET, sin credenciales. `routes/api-publica.php:30` (`POST /contacto`)
  no se puede usar desde otro origen. Área de cliente: `config/area-cliente.php:21-27`, `OrigenesPermitidos.php:56-63`
  y `OrigenDelAreaCliente.php` exigen un `Origin` de la lista en **toda** escritura. La app propia no usa
  `/api/v1/cliente`. El inventario externo `hefesto-studio-estatico-urls-20261201.md` (fuera del repositorio,
  `/home/cesar/Dev/reports/personal/`) confirma que el apex no llama a ninguna API del portal.
- Turnstile `app/Services/Antibots/HttpTurnstileVerifier.php:56-59`: exige que el `hostname` sea el de `APP_URL`.
- Indexación: `config/sitio.php:106-108` (`DOMINIOS_INDEXABLES`, vacío; la bandera ya existe),
  `app/Support/Indexacion.php:17-28`, `CabecerasDeEndurecimiento.php:28-30`, `BuscadoresController.php:21-40`.
  Canónica, `og:url` y JSON-LD salen de `APP_URL` (`seo.blade.php:20,31,40`, `Direccion.php:25-31`). **Falta** el
  `<meta name="robots">`: solo `resources/views/sitio/legal.blade.php:7-11` lo pone.
- Caché pública del sitio: `bootstrap/app.php:127-141` (`cache.headers:public;max_age=300;s_maxage=300`). Una
  respuesta con enlaces absolutos armados con un Host envenenado podría quedar en una caché compartida. Es uno de los
  motivos de la Tarea 3.
- Correos: las cuatro notificaciones de `app/Notifications/Auth/` son `ShouldQueue` y usan `APP_URL` en el worker.
- Maquetas: `MAQUETAS_HOST` está vacío. `README-despliegue.md:420-446` recomienda un dominio registrable aparte.
  `config/hefesto.php:21` (`HEFESTO_ZONA`, B6): si los tenants quedan bajo el mismo dominio, `__Host-` corta el
  cookie tossing.

**Rutas que usan los tests (verificadas)**
- `routes/sitio.php:40-45`: `/`, `/plataforma`, `/estudio`, `/precios`, `/legal/terminos` y `/legal/privacidad`.
  `:54-58`: `/en`, `/en/platform`, `/en/studio` y `/en/pricing`. `:61-62`: `/robots.txt` y `/sitemap.xml`.
- `routes/api-publica.php:21`: `/api/v1/publico/schema` (prefijo en `bootstrap/app.php`).
  `routes/api-cliente.php:45`: `POST /api/v1/cliente/sesion`.
- `/admin/login`: `AdminPanelProvider.php:47-48` (`path('admin')`, `login()`). `/up`: ruta de salud de Laravel
  (`bootstrap/app.php`, `health: '/up'`). `/internal/health`: `bootstrap/app.php:61-63`.
- Rutas que solo existen en los tests: `/__solo-vpn`, `/__url-absoluta` y `/__cookie-de-sesion`, declaradas dentro de
  cada test con `Route::get` (patrón de `HerenciaDelScaffoldTest.php:25` y `RevisionFinalR5Test.php:73`).

## Patrones de diseño (Refactoring Guru)

No amerita patrón: son guardas en una lista de comprobaciones (`ArranqueDeProduccion::problemas()`), dos middleware con condicionales, una etiqueta condicional en una vista y documentación; el código existente ya resuelve cada caso así y un patrón solo agregaría indirección.

## Tarea 1: en producción la cookie de sesión es siempre `__Host-`, sin Domain, con Path=/ y Secure

Archivos: `config/session.php`, `app/Support/Seguridad/CookieDeSesionDeHostExacto.php` (nuevo),
`app/Support/Seguridad/ArranqueDeProduccion.php`, el test nuevo `tests/Feature/Seguridad/CookieDeSesionDeHostExactoTest.php`
y ajustes en `HerenciaDelScaffoldTest.php` y `RespuestaDeN8nConfiableTest.php`.

### Test (escribir primero, tal cual)

`tests/Feature/Seguridad/CookieDeSesionDeHostExactoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\ArranqueDeProduccion;
use Illuminate\Support\Facades\Process;
use Illuminate\Support\Facades\Route;

/**
 * En producción la cookie de sesión del portal es de host exacto, haya o no
 * host de maquetas (decisión del arquitecto, 1-dic-2026).
 *
 * El portal se lanza en portal.hefesto-studio.cl y el apex hefesto-studio.cl es
 * OTRO sistema (Cloudflare Pages). Con SESSION_DOMAIN=.hefesto-studio.cl la
 * sesión, «recordarme» y el XSRF-TOKEN viajarían al apex, a www y a cada
 * subdominio; y sin el prefijo __Host- un subdominio hermano (el apex, www o un
 * tenant) puede plantar una cookie de sesión (cookie tossing). Una cookie
 * __Host- exige Secure, Path=/ y NINGÚN atributo Domain (tampoco el host exacto,
 * tampoco espacios: Symfony emite «domain=   » si el valor no es vacío).
 */

/** @return list<string> los problemas del arranque que hablan de la cookie de sesión */
function problemasDeLaCookieDeSesion(bool $enProduccion = true): array
{
    return array_values(array_filter(
        ArranqueDeProduccion::problemas($enProduccion),
        static fn (string $problema): bool => str_starts_with($problema, 'SESSION_COOKIE=')
            || str_starts_with($problema, 'SESSION_DOMAIN=')
            || str_starts_with($problema, 'SESSION_PATH='),
    ));
}

/** Producción sana con el host de lanzamiento: la base sobre la que cada caso rompe una sola cosa. */
function produccionSanaEnElSubdominioDelPortal(): void
{
    config()->set('app.url', 'https://portal.hefesto-studio.cl');
    config()->set('maquetas.host', '');
    config()->set('session.cookie', '__Host-hefesto_portal_session');
    config()->set('session.domain', null);
    config()->set('session.path', '/');
    config()->set('session.secure', true);
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);
    // La bandera de solo VPN entra en el contrato de producción en la Tarea 2;
    // fijarla desde ya deja este caso sano antes y después de esa tarea.
    config()->set('portal.solo_vpn', true);
    config()->set('portal.vpn_cidrs', ['10.77.0.0/24']);
    config()->set('proxies.confiables', []);
    config()->set('acciones.hosts_de_descarga', ['cuenta.r2.cloudflarestorage.com']);
    config()->set('n8n.url', 'https://n8n.hefesto.example');
    config()->set('n8n.respuesta_firmada_obligatoria', true);
    config()->set('database.connections.registry.sslmode', 'verify-full');
    config()->set('database.connections.registry.password', 'la-de-verdad');
}

beforeEach(function () {
    produccionSanaEnElSubdominioDelPortal();
});

it('la producción sana en portal.hefesto-studio.cl arranca: __Host-, sin dominio, Path=/ y Secure', function (?string $dominio) {
    config()->set('session.domain', $dominio);

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
})->with([
    'dominio nulo' => [null],
    'dominio vacío' => [''],
]);

it('en producción no arranca sin el prefijo __Host-, aunque no haya host de maquetas', function (string $nombre) {
    config()->set('session.cookie', $nombre);

    $problemas = problemasDeLaCookieDeSesion();

    expect($problemas)->toHaveCount(1)
        ->and($problemas[0])->toStartWith("SESSION_COOKIE={$nombre} ")
        ->and($problemas[0])->toContain('«__Host-»');
})->with([
    'nombre por omisión' => ['hefesto_portal_session'],
    'prefijo __Secure- no basta' => ['__Secure-hefesto_portal_session'],
    'prefijo en minúsculas' => ['__host-hefesto_portal_session'],
    'prefijo en medio' => ['sesion__Host-x'],
]);

it('con el prefijo __Host- no arranca con ningún SESSION_DOMAIN, ni el host exacto ni espacios', function (string $dominio) {
    config()->set('session.domain', $dominio);

    $problemas = problemasDeLaCookieDeSesion();

    expect($problemas)->toHaveCount(1)
        ->and($problemas[0])->toStartWith('SESSION_DOMAIN=')
        ->and($problemas[0])->toContain('no admite el atributo Domain');
})->with([
    'el host exacto de APP_URL (también se rechaza)' => ['portal.hefesto-studio.cl'],
    'el host exacto en mayúsculas' => ['PORTAL.Hefesto-Studio.cl'],
    'solo espacios (Symfony lo emitiría como Domain)' => ['   '],
    'apex con punto inicial (todos los subdominios)' => ['.hefesto-studio.cl'],
    'apex sin punto (el navegador lo trata igual)' => ['hefesto-studio.cl'],
    'www, hermano del portal' => ['www.hefesto-studio.cl'],
    'punto inicial sobre el propio host' => ['.portal.hefesto-studio.cl'],
    'otro dominio' => ['otro-dominio.cl'],
]);

it('en producción no arranca con SESSION_PATH distinto de /', function () {
    config()->set('session.path', '/app');

    $problemas = problemasDeLaCookieDeSesion();

    expect($problemas)->toHaveCount(1)
        ->and($problemas[0])->toStartWith('SESSION_PATH=/app ');
});

it('en producción no arranca sin Secure (la regla de siempre sigue en pie)', function () {
    config()->set('session.secure', false);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('SESSION_SECURE_COOKIE');
});

it('con host de maquetas la regla __Host- no se repite', function () {
    config()->set('maquetas.host', 'maquetas.hefesto.example');
    config()->set('session.cookie', 'hefesto_portal_session');

    $delPrefijo = array_values(array_filter(
        ArranqueDeProduccion::problemas(true),
        static fn (string $problema): bool => str_contains($problema, 'SESSION_COOKIE=') && str_contains($problema, '__Host-'),
    ));

    expect($delPrefijo)->toHaveCount(1);
});

it('fuera de producción no se exige nada (desarrollo local por http)', function () {
    config()->set('session.cookie', 'hefesto_portal_session');
    config()->set('session.domain', '.hefesto-studio.cl');
    config()->set('session.secure', false);

    expect(problemasDeLaCookieDeSesion(false))->toBe([])
        ->and(ArranqueDeProduccion::problemas(false))->toBe([]);
});

it('config/session.php convierte un SESSION_DOMAIN en blanco en null (sin Domain)', function (string $valor, string $esperado) {
    $php = 'require '.var_export(base_path('vendor/autoload.php'), true).'; '
        .'var_export((require '.var_export(config_path('session.php'), true).")['domain']);";

    $resultado = Process::env(['SESSION_DOMAIN' => $valor, 'APP_ENV' => 'production'])->run([PHP_BINARY, '-r', $php]);

    expect($resultado->successful())->toBeTrue()
        ->and(trim($resultado->output()))->toBe($esperado);
})->with([
    'solo espacios' => ['   ', 'NULL'],
    'vacío' => ['', 'NULL'],
    'la palabra null' => ['null', 'NULL'],
    'un valor de verdad se conserva sin espacios' => ['  portal.hefesto-studio.cl ', "'portal.hefesto-studio.cl'"],
]);

it('la cookie de sesión emitida no lleva atributo Domain y sí Secure y Path=/', function () {
    Route::middleware('web')->get('/__cookie-de-sesion', fn (): string => 'ok');

    $respuesta = $this->get('https://portal.hefesto-studio.cl/__cookie-de-sesion')->assertOk();

    $sesion = collect($respuesta->headers->getCookies())
        ->first(fn ($cookie): bool => $cookie->getName() === '__Host-hefesto_portal_session');

    expect($sesion)->not->toBeNull()
        ->and($sesion->getDomain())->toBeNull()
        ->and(stripos((string) $sesion, 'domain='))->toBeFalse()
        ->and($sesion->isSecure())->toBeTrue()
        ->and($sesion->getPath())->toBe('/');
});
```

### Rojo

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 1 --rojo '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/CookieDeSesionDeHostExactoTest.php'`

Tienen que fallar los casos del prefijo, del dominio, del path y el de normalización con espacios.

### Implementación mínima

1. `config/session.php:160`: reemplazar `'domain' => env('SESSION_DOMAIN'),` por

   ```php
       // En blanco = sin Domain (host exacto). Symfony emite «domain=…» con
       // cualquier valor no vacío, espacios incluidos, y una cookie __Host- con
       // Domain la descarta el navegador. En producción ArranqueDeProduccion
       // exige que quede vacío (CookieDeSesionDeHostExacto).
       'domain' => trim((string) env('SESSION_DOMAIN', '')) !== '' ? trim((string) env('SESSION_DOMAIN', '')) : null,
   ```

2. `app/Support/Seguridad/CookieDeSesionDeHostExacto.php` (nuevo):

   ```php
   <?php

   declare(strict_types=1);

   namespace App\Support\Seguridad;

   /**
    * La cookie de sesión del portal, en producción, es `__Host-` y de host exacto
    * SIEMPRE (no solo con MAQUETAS_HOST): el portal vive en un subdominio, el apex
    * es otro sistema y los tenants pueden ser subdominios hermanos (HEFESTO_ZONA).
    *
    * - Sin `__Host-`, un subdominio hermano puede plantar una cookie con el nombre
    *   de la de sesión (`Domain=.zona`) y fijar o cerrar la sesión del usuario.
    * - `__Host-` obliga al navegador a exigir Secure, `Path=/` y NINGÚN Domain;
    *   con Domain (aunque sea el host exacto) descarta la cookie.
    * - Un dominio padre, además, mandaría la sesión, «recordarme» y el XSRF-TOKEN
    *   al apex y a cada subdominio.
    *
    * Secure lo exige ArranqueDeProduccion por su cuenta (SESSION_SECURE_COOKIE);
    * acá no se repite. Lo usa solo ArranqueDeProduccion, en producción.
    */
   final class CookieDeSesionDeHostExacto
   {
       /** @return list<string> */
       public static function problemas(): array
       {
           $problemas = [];
           $nombre = (string) config('session.cookie', '');

           if (! str_starts_with($nombre, '__Host-')) {
               $problemas[] = "SESSION_COOKIE={$nombre} tiene que empezar con «__Host-» en producción (p. ej. __Host-hefesto_portal_session): sin el prefijo, un subdominio hermano del portal (el sitio raíz, www o un tenant) puede plantar una cookie de sesión (cookie tossing).";
           }

           // Sin trim a propósito: cualquier valor no nulo ni vacío, espacios
           // incluidos, terminaría como atributo Domain.
           $dominio = config('session.domain');

           if ($dominio !== null && $dominio !== '') {
               $mostrado = (string) $dominio;
               $problemas[] = "SESSION_DOMAIN={$mostrado} tiene que quedar vacío en producción: una cookie «__Host-» no admite el atributo Domain (el navegador la descarta), ni siquiera con el host exacto del portal; y un dominio padre mandaría la sesión al sitio raíz y a cada subdominio.";
           }

           $ruta = (string) config('session.path', '/');

           if ($ruta !== '/') {
               $problemas[] = "SESSION_PATH={$ruta} tiene que ser / en producción: una cookie «__Host-» exige Path=/ (el navegador la descartaría).";
           }

           return $problemas;
       }
   }
   ```

3. `app/Support/Seguridad/ArranqueDeProduccion.php:90`: reemplazar
   `return [...$problemas, ...AislamientoDeCookiesDeMaquetas::problemas(true)];` por
   `return [...$problemas, ...CookieDeSesionDeHostExacto::problemas(), ...AislamientoDeCookiesDeMaquetas::problemas(false)];`.
   En el docblock de la clase (`:21-24`), la viñeta pasa a decir: cookie `__Host-`, sin Domain y con `Path=/`, que se
   exige siempre en producción (decisión del 1-dic-2026); el dominio padre de maquetas sigue en
   `AislamientoDeCookiesDeMaquetas`. No cambies `AislamientoDeCookiesDeMaquetas`.

4. Completar las configuraciones de producción sana. Solo se agregan estas líneas:
   - `HerenciaDelScaffoldTest.php`, dentro de `configuracionDeProduccionSana()` (`:90-104`):
     `config()->set('session.cookie', '__Host-portal_session');`, `config()->set('session.domain', null);` y
     `config()->set('session.path', '/');`.
   - `RespuestaDeN8nConfiableTest.php`, al principio de los tests de `:233` y `:255`:
     `config()->set('session.cookie', '__Host-portal_session');`.

### Verificación (cada una con `verificar.sh portal-subdominio 1 '<comando>'`)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 1 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/CookieDeSesionDeHostExactoTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 1 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad tests/Feature/Arranque tests/Feature/Maquetas tests/Feature/N8n tests/Feature/Uploads tests/Feature/EnvExampleCompletoTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 1 '~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0.

Commit: `git commit --only -m "seguridad: en producción la cookie de sesión es siempre __Host- y sin dominio, para que el apex ni un subdominio hermano la alcancen ni la planten" -- config/session.php app/Support/Seguridad/CookieDeSesionDeHostExacto.php app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/Seguridad/CookieDeSesionDeHostExactoTest.php tests/Feature/Seguridad/HerenciaDelScaffoldTest.php tests/Feature/N8n/RespuestaDeN8nConfiableTest.php`

## Tarea 2: candado de solo VPN en la aplicación, justo después de `TrustProxies`

Archivos: `config/portal.php`, `app/Http/Middleware/SoloPorVpn.php` (nuevo), `bootstrap/app.php`,
`app/Support/Seguridad/ArranqueDeProduccion.php`, `.env.example` (solo comentarios), el test nuevo
`tests/Feature/Seguridad/PortalSoloPorVpnTest.php` y ajustes en `HerenciaDelScaffoldTest.php`,
`RespuestaDeN8nConfiableTest.php` y `CookiesFueraDelHostDeMaquetasTest.php`.

Reglas del candado:
- Con `PORTAL_SOLO_VPN` encendida, toda petición cuya `$request->ip()` quede fuera de `PORTAL_VPN_CIDRS` recibe
  **404** en texto plano, sin vista ni sesión.
- Excepciones, que no dependen de la lista:
  - `/up` pedido desde `127.0.0.1` o `::1` (healthcheck del contenedor);
  - `/internal/health`, que conserva su propia regla (`SoloPorWireGuard`, subredes del panel).
- Falla cerrado: encendida y sin subredes, todo responde 404 salvo las dos excepciones, y el arranque de producción lo
  marca como problema.
- En el código va **apagada** por defecto (desarrollo y tests). En producción la variable es **obligatoria**:
  sin ella, o con un valor no booleano, no arranca.
- **Posición en la pila global:** justo después de `TrustProxies` (para que `$request->ip()` sea el cliente real
  según `TRUSTED_PROXIES`) y **antes** de `OrigenDelAreaCliente`, `CorsDelAreaCliente`, `AislarHostDeMaquetas` y
  `HandleCors`, que pueden responder sin llegar al router. Esos tres middleware propios dejan de ir con `prepend` y
  pasan a ir detrás del candado, conservando su orden relativo, con `insertAfter(TrustProxies::class, [...])`
  (`Middleware.php:247-253`). `AsignarIdDePeticion` se queda con `prepend`: nunca responde por su cuenta.
- El arranque rechaza cualquier **solapamiento** entre `PORTAL_VPN_CIDRS` y `TRUSTED_PROXIES`, en los dos sentidos y
  en v4 y v6. Si se mezclan, todo lo que entra por el proxy tendría una IP «de la VPN» y pasaría el candado.

### Test (escribir primero, tal cual)

`tests/Feature/Seguridad/PortalSoloPorVpnTest.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\AislarHostDeMaquetas;
use App\Http\Middleware\AreaCliente\CorsDelAreaCliente;
use App\Http\Middleware\AreaCliente\OrigenDelAreaCliente;
use App\Http\Middleware\SoloPorVpn;
use App\Support\Seguridad\ArranqueDeProduccion;
use App\Support\Seguridad\ProxiesDeConfianza;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Http\Middleware\HandleCors;
use Illuminate\Http\Middleware\TrustProxies;
use Illuminate\Support\Facades\Route;

/**
 * Lanzamiento solo por VPN (decisión de César, 1-dic-2026), también dentro de la
 * aplicación: si el DNS o el vhost quedaran públicos por error, fuera de
 * PORTAL_VPN_CIDRS todo responde 404, incluso lo que hoy responde antes del
 * router (preflight CORS, 403 de origen). Va justo después de TrustProxies: la IP
 * es la del cliente solo si el proxy es de confianza. Excepciones: /up desde la
 * interfaz local y /internal/health con su propia regla. Encendido sin subredes
 * = cerrado. Abrir al público = PORTAL_SOLO_VPN=false, decisión de César.
 */
beforeEach(function () {
    config()->set('portal.solo_vpn', true);
    config()->set('portal.vpn_cidrs', ['10.77.0.0/24']);
    config()->set('admin.allowed_cidrs', ['10.88.0.0/24']);
    config()->set('area-cliente.origenes', ['https://hefesto-studio.cl']);
    config()->set('cors.allowed_origins', ['https://hefesto-studio.cl']);
    Route::get('/__solo-vpn', fn (): string => 'adentro');
});

afterEach(function () {
    // TrustProxies guarda la lista en estado estático: no dejarla a la prueba siguiente.
    ProxiesDeConfianza::aplicar([]);
});

/** @return list<string> los problemas del arranque que hablan del candado de VPN */
function problemasDelCandadoDeVpn(): array
{
    return array_values(array_filter(
        ArranqueDeProduccion::problemas(true),
        static fn (string $problema): bool => str_starts_with($problema, 'PORTAL_SOLO_VPN') || str_starts_with($problema, 'PORTAL_VPN_CIDRS'),
    ));
}

it('en la pila global el candado va justo después de TrustProxies y antes de todo lo que responde temprano', function () {
    $pila = app(Kernel::class)->getGlobalMiddleware();
    $posicion = fn (string $clase): int|false => array_search($clase, $pila, true);

    // Después de TrustProxies (la Tarea 3 pone la validación del Host entre ambos) y antes de lo demás.
    expect($posicion(SoloPorVpn::class))->toBeGreaterThan($posicion(TrustProxies::class))
        ->and($posicion(SoloPorVpn::class))->toBeLessThanOrEqual($posicion(TrustProxies::class) + 2)
        ->and($posicion(SoloPorVpn::class))->toBeLessThan($posicion(OrigenDelAreaCliente::class))
        ->and($posicion(SoloPorVpn::class))->toBeLessThan($posicion(CorsDelAreaCliente::class))
        ->and($posicion(SoloPorVpn::class))->toBeLessThan($posicion(AislarHostDeMaquetas::class))
        ->and($posicion(SoloPorVpn::class))->toBeLessThan($posicion(HandleCors::class))
        ->and($posicion(OrigenDelAreaCliente::class))->toBeLessThan($posicion(CorsDelAreaCliente::class))
        ->and($posicion(CorsDelAreaCliente::class))->toBeLessThan($posicion(AislarHostDeMaquetas::class));
});

it('desde una IP de la VPN responde normalmente', function (string $ip) {
    $this->withServerVariables(['REMOTE_ADDR' => $ip])->get('/__solo-vpn')->assertOk()->assertSee('adentro');
})->with(['primera de la subred' => ['10.77.0.1'], 'otra de la subred' => ['10.77.0.200']]);

it('fuera de la VPN todo responde 404, también la portada, el panel y la API', function (string $ruta) {
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get($ruta)->assertNotFound();
})->with(['/__solo-vpn', '/', '/robots.txt', '/admin/login', '/api/v1/publico/schema']);

it('fuera de la VPN, una IPv6 ajena también recibe 404', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '2001:db8::1'])->get('/__solo-vpn')->assertNotFound();
});

it('un preflight CORS desde fuera de la VPN recibe 404, en las dos API', function (string $ruta) {
    $respuesta = $this->call('OPTIONS', $ruta, [], [], [], [
        'REMOTE_ADDR' => '203.0.113.9',
        'HTTP_ORIGIN' => 'https://hefesto-studio.cl',
        'HTTP_ACCESS_CONTROL_REQUEST_METHOD' => 'POST',
        'HTTP_ACCESS_CONTROL_REQUEST_HEADERS' => 'content-type,x-csrf-token',
    ]);

    $respuesta->assertNotFound();
    expect($respuesta->headers->has('Access-Control-Allow-Origin'))->toBeFalse();
})->with(['área de cliente' => ['/api/v1/cliente/sesion'], 'API pública' => ['/api/v1/publico/schema']]);

it('una escritura al área de cliente sin Origin desde fuera de la VPN recibe 404, no el 403 de origen', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])
        ->postJson('/api/v1/cliente/sesion', ['email' => 'x@example.com', 'password' => 'y'])
        ->assertNotFound();
});

it('un X-Forwarded-For falso de un cliente que no es proxy de confianza no abre el candado', function () {
    ProxiesDeConfianza::aplicar(['172.31.251.1']);

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])
        ->withHeaders(['X-Forwarded-For' => '10.77.0.5'])
        ->get('/__solo-vpn')
        ->assertNotFound();
});

it('el X-Forwarded-For del proxy de confianza sí cuenta: el candado ve al cliente real', function () {
    ProxiesDeConfianza::aplicar(['172.31.251.1']);

    $this->withServerVariables(['REMOTE_ADDR' => '172.31.251.1'])
        ->withHeaders(['X-Forwarded-For' => '10.77.0.5'])
        ->get('/__solo-vpn')
        ->assertOk();

    $this->withServerVariables(['REMOTE_ADDR' => '172.31.251.1'])
        ->withHeaders(['X-Forwarded-For' => '203.0.113.9'])
        ->get('/__solo-vpn')
        ->assertNotFound();
});

it('/up responde al healthcheck del contenedor desde la interfaz local', function (string $ip) {
    $this->withServerVariables(['REMOTE_ADDR' => $ip])->get('/up')->assertOk();
})->with(['IPv4 local' => ['127.0.0.1'], 'IPv6 local' => ['::1']]);

it('/up desde fuera de la VPN recibe 404', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get('/up')->assertNotFound();
});

it('la interfaz local no abre nada más que /up', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '127.0.0.1'])->get('/__solo-vpn')->assertNotFound();
});

it('/internal/health conserva su propia regla (subredes del panel), no la del candado', function () {
    $desdeElPanel = $this->withServerVariables(['REMOTE_ADDR' => '10.88.0.5'])->get('/internal/health');

    expect($desdeElPanel->status())->not->toBe(404);

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get('/internal/health')->assertNotFound();
});

it('con la bandera apagada el candado no hace nada', function (mixed $valor) {
    config()->set('portal.solo_vpn', $valor);

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get('/__solo-vpn')->assertOk();
})->with(['false' => [false], 'sin definir (desarrollo y tests)' => [null]]);

it('encendida y sin subredes falla cerrado: nadie entra, ni desde una IP que antes era de la VPN', function () {
    config()->set('portal.vpn_cidrs', []);

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.1'])->get('/__solo-vpn')->assertNotFound();
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get('/up')->assertNotFound();
});

it('en producción la bandera es obligatoria: sin ella o con basura no arranca', function (mixed $valor) {
    config()->set('portal.solo_vpn', $valor);

    $problemas = problemasDelCandadoDeVpn();

    expect($problemas)->toHaveCount(1)
        ->and($problemas[0])->toStartWith('PORTAL_SOLO_VPN');
})->with(['sin definir' => [null], 'vacía' => [''], 'basura' => ['quizas']]);

it('en producción, encendida sin subredes o con una subred /0, no arranca', function (array $subredes) {
    config()->set('portal.vpn_cidrs', $subredes);

    expect(problemasDelCandadoDeVpn())->not->toBe([]);
})->with([
    'sin subredes' => [[]],
    'todo IPv4' => [['0.0.0.0/0']],
    'todo IPv6' => [['10.77.0.0/24', '::/0']],
]);

it('en producción no arranca si las subredes de la VPN se solapan con TRUSTED_PROXIES, en cualquier sentido', function (array $vpn, array $proxies) {
    config()->set('portal.vpn_cidrs', $vpn);
    config()->set('proxies.confiables', $proxies);

    $problemas = problemasDelCandadoDeVpn();

    expect($problemas)->toHaveCount(1)
        ->and($problemas[0])->toContain('TRUSTED_PROXIES');
})->with([
    'un proxy (IP suelta) dentro de la VPN' => [['10.77.0.0/24'], ['10.77.0.1']],
    'una red de proxies dentro de la VPN' => [['10.77.0.0/16'], ['10.77.5.0/24']],
    'la VPN dentro de una red de proxies cuya base queda fuera de la VPN' => [['10.77.5.0/24'], ['10.77.0.0/16']],
    'IPv6: la VPN dentro de la red del proxy' => [['fd00:77:0:5::/64'], ['fd00:77::/48']],
    'IPv6: el proxy dentro de la VPN' => [['fd00:77::/48'], ['fd00:77:0:5::1']],
]);

it('en producción, subredes que no se solapan con el proxy no son un problema (familias distintas tampoco)', function (array $vpn, array $proxies) {
    config()->set('portal.vpn_cidrs', $vpn);
    config()->set('proxies.confiables', $proxies);

    expect(problemasDelCandadoDeVpn())->toBe([]);
})->with([
    'v4 disjuntas' => [['10.77.0.0/24'], ['172.31.251.0/24']],
    'v4 contra v6' => [['10.77.0.0/24'], ['fd00:77::/48']],
    'v6 disjuntas' => [['fd00:77::/64'], ['fd00:78::/64']],
]);

it('en producción, la bandera decidida explícitamente no es un problema', function (mixed $valor) {
    config()->set('portal.solo_vpn', $valor);
    config()->set('proxies.confiables', ['172.31.251.0/24']);

    expect(problemasDelCandadoDeVpn())->toBe([]);
})->with(['encendida con subred' => [true], 'apagada (portal abierto por César)' => [false]]);
```

### Rojo

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 2 --rojo '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/PortalSoloPorVpnTest.php'`

Tienen que fallar los casos de posición en la pila, los 404 desde fuera de la VPN, el preflight, la escritura sin
`Origin`, el `X-Forwarded-For` falso, el de fallar cerrado y los del arranque.

### Implementación mínima

1. `config/portal.php`: agregar

   ```php
       // Candado de solo VPN (App\Http\Middleware\SoloPorVpn). SIN valor por
       // defecto a propósito: en desarrollo y tests queda apagado (null), y en
       // producción ArranqueDeProduccion exige que esté definido.
       'solo_vpn' => env('PORTAL_SOLO_VPN'),
       // Subredes (WireGuard) desde las que se alcanza el portal con el candado
       // encendido. Vacío + encendido = nadie entra (falla cerrado).
       'vpn_cidrs' => array_values(array_filter(array_map(
           'trim',
           explode(',', (string) env('PORTAL_VPN_CIDRS', '')),
       ))),
   ```

2. `app/Http/Middleware/SoloPorVpn.php` (nuevo). El docblock explica: lanzamiento solo por VPN, las dos excepciones,
   que falla cerrado y su lugar justo después de `TrustProxies`.

   ```php
   final class SoloPorVpn
   {
       private const array INTERFAZ_LOCAL = ['127.0.0.1', '::1'];

       public function handle(Request $request, Closure $next): Response
       {
           if (filter_var(config('portal.solo_vpn'), FILTER_VALIDATE_BOOL) !== true) {
               return $next($request);
           }

           // Su propia regla: SoloPorWireGuard con las subredes del panel.
           if ($request->is('internal/health')) {
               return $next($request);
           }

           $ip = $request->ip();

           // Healthcheck del contenedor (Dockerfile, docker-compose.prod.yml).
           if ($request->is('up') && in_array($ip, self::INTERFAZ_LOCAL, true)) {
               return $next($request);
           }

           /** @var list<string> $subredes */
           $subredes = (array) config('portal.vpn_cidrs', []);

           if ($subredes === [] || $ip === null || ! IpUtils::checkIp($ip, $subredes)) {
               return new Response('Not Found', 404, ['Content-Type' => 'text/plain; charset=UTF-8']);
           }

           return $next($request);
       }
   }
   ```

   Usa `Symfony\Component\HttpFoundation\Response` e `IpUtils`, como `SoloPorWireGuard`.

3. `bootstrap/app.php`, dentro de `withMiddleware` (`:80-93`):
   - Quitar `$middleware->prepend(AislarHostDeMaquetas::class);`, `$middleware->prepend(CorsDelAreaCliente::class);` y
     `$middleware->prepend(OrigenDelAreaCliente::class);`. Sus comentarios se conservan, junto a la línea nueva.
     `$middleware->prepend(AsignarIdDePeticion::class);` se queda como está.
   - Agregar, con `use Illuminate\Http\Middleware\TrustProxies;` y `use App\Http\Middleware\SoloPorVpn;`:

     ```php
             // Justo después de TrustProxies (la IP ya es la del cliente según
             // TRUSTED_PROXIES) y antes de HandleCors: primero el candado de solo
             // VPN y después lo que puede responder sin llegar al router (control
             // de origen y CORS del área de cliente, aislamiento del host de
             // maquetas), en el mismo orden relativo que tenían con prepend. Con
             // prepend corrían ANTES de TrustProxies y le contestaban a cualquiera.
             $middleware->insertAfter(TrustProxies::class, [
                 SoloPorVpn::class,
                 OrigenDelAreaCliente::class,
                 CorsDelAreaCliente::class,
                 AislarHostDeMaquetas::class,
             ]);
     ```

   No uses `trustProxies(` ni `trustHosts(` (los vigila `CandadosDelEcosistemaTest.php:167-172`).

4. `app/Support/Seguridad/ArranqueDeProduccion.php`, en `problemas()` antes del `return`:

   ```php
           // Candado de solo VPN (SoloPorVpn): en producción se decide a propósito.
           $soloVpn = config('portal.solo_vpn');
           $decidido = ($soloVpn === null || $soloVpn === '')
               ? null
               : filter_var($soloVpn, FILTER_VALIDATE_BOOL, FILTER_NULL_ON_FAILURE);

           if ($decidido === null) {
               $problemas[] = 'PORTAL_SOLO_VPN tiene que estar definida en producción (true o false): true mientras el portal sea solo por VPN; false solo cuando César decida abrirlo al público.';
           } elseif ($decidido) {
               $problemas = [...$problemas, ...self::problemasDeLaVpn()];
           }
   ```

   Y los métodos privados:

   ```php
       /** @return list<string> */
       private static function problemasDeLaVpn(): array
       {
           /** @var list<string> $subredes */
           $subredes = (array) config('portal.vpn_cidrs', []);

           if ($subredes === []) {
               return ['PORTAL_VPN_CIDRS está vacía con PORTAL_SOLO_VPN=true: todo el portal respondería 404 (falla cerrado). Pon la subred de WireGuard, la misma de ADMIN_ALLOWED_CIDRS.'];
           }

           $problemas = [];

           foreach ($subredes as $subred) {
               if (preg_match('#/0$#', trim($subred)) === 1) {
                   $problemas[] = "PORTAL_VPN_CIDRS trae {$subred}: abriría el portal a todo Internet.";
               }
           }

           foreach ((array) config('proxies.confiables', []) as $proxy) {
               foreach ($subredes as $subred) {
                   if (self::seSolapan((string) $proxy, $subred)) {
                       $problemas[] = 'PORTAL_VPN_CIDRS se solapa con TRUSTED_PROXIES: todo lo que entra por ese proxy tendría una IP de la VPN y pasaría el candado. La VPN y la red del proxy no se mezclan.';

                       break 2;
                   }
               }
           }

           return $problemas;
       }

       /**
        * Dos bloques CIDR (o IP sueltas) se solapan si la dirección de uno cae en
        * el otro, mirado en los dos sentidos: los bloques CIDR o son disjuntos o
        * uno contiene al otro. Familias distintas (v4 contra v6) nunca se solapan.
        */
       private static function seSolapan(string $a, string $b): bool
       {
           $direccionDe = static fn (string $bloque): string => explode('/', trim($bloque), 2)[0];

           return IpUtils::checkIp($direccionDe($a), trim($b)) || IpUtils::checkIp($direccionDe($b), trim($a));
       }
   ```

   (`use Symfony\Component\HttpFoundation\IpUtils;`). Agregar al docblock de la clase la viñeta del candado y la del
   solapamiento.

5. `.env.example`, debajo del bloque de `ADMIN_ALLOWED_CIDRS` (`:46-49`), **solo comentarios**.
   `tests/Feature/EnvExampleCompletoTest.php` exige que esté nombrada toda clave que lea `config/`.

   ```
   # Candado de solo VPN de TODO el portal (config/portal.php, App\Http\Middleware\SoloPorVpn).
   # Encendido, fuera de PORTAL_VPN_CIDRS todo responde 404 (también los preflight CORS), salvo
   # /up desde 127.0.0.1/::1 (healthcheck) y /internal/health, que tiene su propia regla.
   # Encendido y sin subredes = nadie entra. En el código va apagado; en producción
   # PORTAL_SOLO_VPN es OBLIGATORIA (sin ella no arranca). Lanzamiento en portal.hefesto-studio.cl:
   #   PORTAL_SOLO_VPN=true
   #   PORTAL_VPN_CIDRS=<subred de WireGuard, la misma de ADMIN_ALLOWED_CIDRS>
   # La IP es la del cliente solo si el proxy está en TRUSTED_PROXIES. PORTAL_VPN_CIDRS no puede
   # solaparse con TRUSTED_PROXIES (ISLA_SUBRED): el arranque lo rechaza. false solo cuando
   # César decida abrir el portal al público.
   ```

6. Completar las configuraciones de producción sana. Solo se agregan estas dos líneas:
   `config()->set('portal.solo_vpn', true);` y `config()->set('portal.vpn_cidrs', ['10.77.0.0/24']);`
   - en `HerenciaDelScaffoldTest.php`, `configuracionDeProduccionSana()`;
   - en `RespuestaDeN8nConfiableTest.php`, los tests de `:233` y `:255`;
   - en `CookiesFueraDelHostDeMaquetasTest.php`, el test de `:78`.

### Verificación (cada una con `verificar.sh portal-subdominio 2 '<comando>'`)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 2 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/PortalSoloPorVpnTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 2 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad tests/Feature/Arranque tests/Feature/Maquetas tests/Feature/N8n tests/Feature/Uploads tests/Feature/Observabilidad tests/Feature/AreaCliente tests/Feature/ApiPublica tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 2 '~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0.

Commit: `git commit --only -m "seguridad: candado de solo VPN después de TrustProxies y antes de CORS, obligatorio de decidir en producción y sin solaparse con el proxy" -- config/portal.php app/Http/Middleware/SoloPorVpn.php bootstrap/app.php app/Support/Seguridad/ArranqueDeProduccion.php .env.example tests/Feature/Seguridad/PortalSoloPorVpnTest.php tests/Feature/Seguridad/HerenciaDelScaffoldTest.php tests/Feature/N8n/RespuestaDeN8nConfiableTest.php tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php`

## Tarea 3: validación del Host (solo el de APP_URL, con la excepción del healthcheck)

Cambia la decisión anterior de no validar el Host. Motivo: hoy el portal responde a cualquier `Host`, y durante una
petición `route()`/`url()` arman las URL absolutas con ese valor. El sitio se sirve con
`cache.headers:public;s_maxage=300` (`bootstrap/app.php:127-141`), así que una respuesta con enlaces envenenados
podría quedar en una caché compartida. Basta que alguien agregue un vhost comodín o que se llegue a la IP de la isla
con otro `Host`. Que Caddy tenga un único vhost sigue siendo la primera barrera, y esta es la segunda. Las excepciones
para los chequeos de salud resuelven la objeción original:
- el healthcheck del contenedor llega con `Host: localhost` desde `127.0.0.1`, y se exceptúa solo `/up`, solo con
  Host local y solo desde la interfaz local;
- `/internal/health` se consulta con el dominio del portal, que ya es un host válido.

No se usa el `TrustHosts` de Laravel: se apaga solo en `local` y en los tests (`TrustHosts.php:99-103`) y
`CandadosDelEcosistemaTest` vigila `bootstrap/app.php`. Se usa un middleware propio, encendido siempre en producción
con el patrón de `App\Support\Seguridad\InterruptorDeSeguridad::encendido()` (fuera de `local`/`testing` siempre vale
true y no se puede apagar). En `local` y `testing` va apagado por defecto, así los tests existentes con hosts de
ejemplo no cambian, y los tests nuevos lo encienden por configuración.

Respuesta a un Host no admitido: **404** en texto plano. Es el mismo código que da el candado de VPN y no confirma que
el servicio exista.

### Test (escribir primero, tal cual)

`tests/Feature/Seguridad/HostDelPortalTest.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\SoloHostDelPortal;
use App\Http\Middleware\SoloPorVpn;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Http\Middleware\TrustProxies;
use Illuminate\Support\Facades\Route;

/**
 * El portal solo responde con el Host de APP_URL (y el de MAQUETAS_HOST, si lo
 * hay). Cualquier otro Host recibe 404 antes de llegar a route()/url(), así que
 * ninguna URL absoluta sale con un host ajeno (ni a una caché compartida). La
 * única excepción es el healthcheck del contenedor: /up con Host local desde la
 * interfaz local. /internal/health se pide con el dominio del portal.
 */
beforeEach(function () {
    config()->set('portal.validar_host', true);
    config()->set('app.url', 'https://portal.hefesto-studio.cl');
    config()->set('maquetas.host', '');
    Route::get('/__url-absoluta', fn (): string => url('/destino').' '.route('sitio.estudio'));
});

it('en la pila global va justo después de TrustProxies, antes del candado de VPN', function () {
    $pila = app(Kernel::class)->getGlobalMiddleware();

    expect(array_search(SoloHostDelPortal::class, $pila, true))->toBe(array_search(TrustProxies::class, $pila, true) + 1)
        ->and(array_search(SoloPorVpn::class, $pila, true))->toBe(array_search(TrustProxies::class, $pila, true) + 2);
});

it('con el Host de APP_URL responde y las URL absolutas salen con ese host', function () {
    $html = (string) $this->get('https://portal.hefesto-studio.cl/__url-absoluta')->assertOk()->getContent();

    expect($html)->toBe('https://portal.hefesto-studio.cl/destino https://portal.hefesto-studio.cl/estudio');
});

it('con cualquier otro Host responde 404 y no emite URL con ese host', function (string $url) {
    $respuesta = $this->get($url);

    $respuesta->assertNotFound();
    expect((string) $respuesta->getContent())->not->toContain('malo.example')
        ->and((string) $respuesta->getContent())->not->toContain('hefesto-studio.cl/destino');
})->with([
    'host ajeno' => ['https://malo.example/__url-absoluta'],
    'el apex' => ['https://hefesto-studio.cl/__url-absoluta'],
    'www' => ['https://www.hefesto-studio.cl/__url-absoluta'],
    'un subdominio del portal' => ['https://x.portal.hefesto-studio.cl/__url-absoluta'],
]);

it('el host de maquetas, si está configurado, también se admite', function () {
    config()->set('maquetas.host', 'maquetas.hefesto.example');
    Route::get('/v/00000000-0000-4000-8000-000000000000/prueba-de-host', fn (): string => 'vista');

    $this->get('https://maquetas.hefesto.example/v/00000000-0000-4000-8000-000000000000/prueba-de-host')->assertOk();
});

it('el healthcheck del contenedor (Host local desde la interfaz local) responde en /up', function (string $url, string $ip) {
    $this->withServerVariables(['REMOTE_ADDR' => $ip])->get($url)->assertOk();
})->with([
    'localhost desde 127.0.0.1' => ['http://localhost/up', '127.0.0.1'],
    '127.0.0.1 desde 127.0.0.1' => ['http://127.0.0.1/up', '127.0.0.1'],
    '[::1] desde ::1' => ['http://[::1]/up', '::1'],
]);

it('el Host local no abre nada fuera de /up, ni /up desde otra IP', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '127.0.0.1'])->get('http://localhost/__url-absoluta')->assertNotFound();
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])->get('http://localhost/up')->assertNotFound();
});

it('/internal/health con el dominio del portal pasa la validación (su regla de IP sigue aparte)', function () {
    config()->set('admin.allowed_cidrs', ['10.88.0.0/24']);

    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => '10.88.0.5'])->get('https://portal.hefesto-studio.cl/internal/health');

    expect($respuesta->status())->not->toBe(404);
});

it('apagada (desarrollo y tests) no valida nada', function () {
    config()->set('portal.validar_host', false);

    $this->get('https://malo.example/__url-absoluta')->assertOk();
});

it('en producción no se puede apagar', function () {
    $php = 'require '.var_export(base_path('vendor/autoload.php'), true).'; '
        .'var_export((require '.var_export(config_path('portal.php'), true).")['validar_host']);";

    $resultado = \Illuminate\Support\Facades\Process::env(['APP_ENV' => 'production', 'PORTAL_VALIDAR_HOST' => 'false'])
        ->run([PHP_BINARY, '-r', $php]);

    expect(trim($resultado->output()))->toBe('true');
});
```

### Rojo

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 3 --rojo '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/HostDelPortalTest.php'`

### Implementación mínima

1. `config/portal.php`: agregar (con `use App\Support\Seguridad\InterruptorDeSeguridad;` al principio)

   ```php
       // Validación del Host (App\Http\Middleware\SoloHostDelPortal). En
       // producción siempre encendida (InterruptorDeSeguridad: fuera de local y
       // testing no se puede apagar); en local y testing, apagada salvo
       // PORTAL_VALIDAR_HOST=true.
       'validar_host' => InterruptorDeSeguridad::encendido(env('PORTAL_VALIDAR_HOST'), (string) env('APP_ENV', 'production'), false),
   ```

2. `app/Http/Middleware/SoloHostDelPortal.php` (nuevo), con un docblock que explique el porqué (Host envenenado en
   URL absolutas y en la caché pública, segunda barrera detrás del único vhost de Caddy, excepción del healthcheck):

   ```php
   final class SoloHostDelPortal
   {
       private const array HOSTS_LOCALES = ['localhost', '127.0.0.1', '::1', '[::1]'];

       private const array INTERFAZ_LOCAL = ['127.0.0.1', '::1'];

       public function handle(Request $request, Closure $next): Response
       {
           if (config('portal.validar_host') !== true) {
               return $next($request);
           }

           $host = strtolower($request->getHost());
           $admitidos = array_values(array_filter([
               strtolower((string) parse_url((string) config('app.url'), PHP_URL_HOST)),
               strtolower(trim((string) config('maquetas.host', ''))),
           ]));

           if (in_array($host, $admitidos, true)) {
               return $next($request);
           }

           // Healthcheck del contenedor: curl http://localhost:8000/up desde adentro.
           if ($request->is('up') && in_array($host, self::HOSTS_LOCALES, true) && in_array($request->ip(), self::INTERFAZ_LOCAL, true)) {
               return $next($request);
           }

           return new Response('Not Found', 404, ['Content-Type' => 'text/plain; charset=UTF-8']);
       }
   }
   ```

3. `bootstrap/app.php`: en el `insertAfter(TrustProxies::class, [...])` de la Tarea 2, agregar
   `SoloHostDelPortal::class` como **primer** elemento (antes de `SoloPorVpn::class`), con su `use`, y una línea en
   el comentario: primero el Host y después la IP.

4. `.env.example`, junto al bloque del candado de la Tarea 2, solo comentarios:

   ```
   # Validación del Host (App\Http\Middleware\SoloHostDelPortal): solo el host de APP_URL (y
   # MAQUETAS_HOST si lo hay); /up con Host local desde 127.0.0.1/::1 (healthcheck). Otro Host
   # = 404. En producción siempre encendida; en local y testing apagada salvo
   #   PORTAL_VALIDAR_HOST=true
   ```

### Verificación (cada una con `verificar.sh portal-subdominio 3 '<comando>'`)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 3 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/HostDelPortalTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 3 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad tests/Feature/Maquetas tests/Feature/Observabilidad tests/Feature/Sitio tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/HigieneDeDespliegueTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 3 '~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0.

Commit: `git commit --only -m "seguridad: el portal solo responde con el Host de APP_URL, para que ninguna URL absoluta salga con un host ajeno" -- config/portal.php app/Http/Middleware/SoloHostDelPortal.php bootstrap/app.php .env.example tests/Feature/Seguridad/HostDelPortalTest.php`

## Tarea 4: mientras el portal no es indexable, cada página pública lo dice también en el HTML

Archivos: `resources/views/components/sitio/seo.blade.php`, `resources/views/sitio/legal.blade.php` y el test nuevo
`tests/Feature/Sitio/PortalSinIndexarAlLanzarTest.php`.

Por qué: hoy el noindex va solo en la cabecera `X-Robots-Tag`. Si una capa (proxy, caché o copia del HTML) la pierde,
la página queda indexable y compite con el apex. La etiqueta `<meta>` viaja con el documento. La regla sigue saliendo
de `App\Support\Indexacion`. Los middleware de las Tareas 2 y 3 vienen apagados en los tests y no interfieren. Todas
las rutas del test existen (ver «Rutas que usan los tests»).

### Test (escribir primero, tal cual)

`tests/Feature/Sitio/PortalSinIndexarAlLanzarTest.php`:

```php
<?php

declare(strict_types=1);

use App\Registry\FakeRegistryReader;
use App\Registry\RegistryReader;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Lanzamiento en portal.hefesto-studio.cl, solo por VPN (decisión de César,
 * 1-dic-2026). Mientras DOMINIOS_INDEXABLES no declare el host del portal, el
 * portal no compite con el apex en los buscadores: cada página pública lleva
 * noindex en la cabecera Y en el HTML, robots.txt cierra todo y no hay sitemap.
 * Declarar el apex o www como indexables no cambia nada: Indexacion exige que
 * el host sea exactamente el de APP_URL.
 */
uses(RefreshDatabase::class);

const META_NOINDEX_DEL_PORTAL = '<meta name="robots" content="noindex, nofollow">';

beforeEach(function () {
    $this->app->instance(RegistryReader::class, new FakeRegistryReader);
    config()->set('app.url', 'https://portal.hefesto-studio.cl');
    config()->set('sitio.dominios_indexables', []);
});

it('sin dominio indexable, cada página pública lleva noindex en la cabecera y una sola vez en el HTML', function (string $ruta) {
    $respuesta = $this->get('https://portal.hefesto-studio.cl'.$ruta)->assertOk();

    expect($respuesta->headers->get('X-Robots-Tag'))->toBe('noindex, nofollow')
        ->and(substr_count((string) $respuesta->getContent(), META_NOINDEX_DEL_PORTAL))->toBe(1);
})->with(['/', '/plataforma', '/estudio', '/en', '/en/studio', '/legal/terminos', '/legal/privacidad']);

it('sin dominio indexable, robots.txt cierra todo y el sitemap no existe', function () {
    $robots = (string) $this->get('https://portal.hefesto-studio.cl/robots.txt')->assertOk()->getContent();

    expect($robots)->toBe("User-agent: *\nDisallow: /\n");

    $this->get('https://portal.hefesto-studio.cl/sitemap.xml')->assertNotFound();
});

it('declarar el apex o www como indexables no vuelve indexable al portal', function () {
    config()->set('sitio.dominios_indexables', ['hefesto-studio.cl', 'www.hefesto-studio.cl']);

    $portada = $this->get('https://portal.hefesto-studio.cl/')->assertOk();

    expect($portada->headers->get('X-Robots-Tag'))->toBe('noindex, nofollow')
        ->and((string) $portada->getContent())->toContain(META_NOINDEX_DEL_PORTAL);

    $robots = (string) $this->get('https://portal.hefesto-studio.cl/robots.txt')->getContent();

    expect($robots)->toContain("Disallow: /\n")
        ->and($robots)->not->toContain('Sitemap:');

    $this->get('https://portal.hefesto-studio.cl/sitemap.xml')->assertNotFound();
});

it('una petición que llega con el host del apex no se indexa y la canónica sigue en el portal', function () {
    config()->set('sitio.dominios_indexables', ['portal.hefesto-studio.cl']);

    $respuesta = $this->get('https://hefesto-studio.cl/estudio')->assertOk();
    $html = (string) $respuesta->getContent();

    expect($respuesta->headers->get('X-Robots-Tag'))->toBe('noindex, nofollow')
        ->and($html)->toContain(META_NOINDEX_DEL_PORTAL)
        ->and($html)->toContain('<link rel="canonical" href="https://portal.hefesto-studio.cl/estudio">');
});

it('el día que el host del portal se declare indexable, no lleva noindex ni en cabecera ni en HTML', function () {
    config()->set('sitio.dominios_indexables', ['portal.hefesto-studio.cl']);

    $respuesta = $this->get('https://portal.hefesto-studio.cl/')->assertOk();

    expect($respuesta->headers->has('X-Robots-Tag'))->toBeFalse()
        ->and((string) $respuesta->getContent())->not->toContain('<meta name="robots"');
});
```

### Rojo

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 4 --rojo '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Sitio/PortalSinIndexarAlLanzarTest.php'`

### Implementación mínima

1. `resources/views/components/sitio/seo.blade.php`: justo después de `<meta name="description" …>` (`:39`):

   ```blade
   @unless (\App\Support\Indexacion::permitida(request()))
   <meta name="robots" content="noindex, nofollow">
   @endunless
   ```

   Va con FQCN, como el resto del componente (`:16-17`). Agregar una línea al comentario de cabecera.
2. `resources/views/sitio/legal.blade.php:7-11`: cambiar la condición a
   `@if (($borrador || $documento === null) && \App\Support\Indexacion::permitida(request()))`, para no repetir la
   etiqueta en un host no indexable. `tests/Feature/Legal/TextosLegalesTest.php:192` sigue pasando en los dos casos.

No toques `Indexacion`, `CabecerasDeEndurecimiento` ni `BuscadoresController`.

### Verificación (cada una con `verificar.sh portal-subdominio 4 '<comando>'`)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 4 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Sitio/PortalSinIndexarAlLanzarTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 4 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Sitio tests/Feature/Legal tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/PoliticaDeContenidoTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 4 '~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0.

Commit: `git commit --only -m "sitio: noindex también en el HTML mientras el portal no sea indexable, para no competir con el apex" -- resources/views/components/sitio/seo.blade.php resources/views/sitio/legal.blade.php tests/Feature/Sitio/PortalSinIndexarAlLanzarTest.php`

## Tarea 5: la plantilla y el runbook documentan el lanzamiento en el subdominio

Archivos: `.env.example`, `config/area-cliente.php` (solo el docblock), `README-despliegue.md` y el test nuevo
`tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php`.

Restricción: **ninguna línea activa (sin `#`) de `.env.example` cambia de valor.** Todo lo nuevo va en comentarios.

### Test (escribir primero, tal cual)

`tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php`:

```php
<?php

declare(strict_types=1);

/**
 * La plantilla de entorno y el runbook dicen cómo se lanza el portal: en
 * portal.hefesto-studio.cl, solo por VPN, sin tocar el apex hefesto-studio.cl ni
 * www (decisión de César, 1-dic-2026). Lo que se fija acá:
 *  - ninguna línea propone una cookie de sesión con dominio;
 *  - las líneas activas siguen siendo las de desarrollo (no se cuela un host de
 *    producción, un origen CORS ni el candado de VPN encendido);
 *  - los valores del subdominio aparecen documentados, y los orígenes del apex
 *    solo como ejemplo rotulado;
 *  - el runbook nombra cada variable del lanzamiento (no depende de rutas de
 *    ninguna máquina).
 */
function plantillaDelPortal(): string
{
    return (string) file_get_contents(base_path('.env.example'));
}

it('ninguna línea de la plantilla propone una cookie de sesión con dominio', function () {
    $plantilla = plantillaDelPortal();

    expect($plantilla)->toMatch('/^SESSION_DOMAIN=(null)?$/m')
        ->and($plantilla)->not->toMatch('/SESSION_DOMAIN=\s*\./')
        ->and($plantilla)->not->toMatch('/SESSION_DOMAIN=\S*hefesto/');
});

it('las líneas activas siguen siendo las de desarrollo, sin host de producción, orígenes ni candado', function () {
    $plantilla = plantillaDelPortal();

    expect($plantilla)->toMatch('#^APP_URL=http://localhost:8000$#m')
        ->and($plantilla)->toMatch('/^DOMINIOS_INDEXABLES=$/m')
        ->and($plantilla)->toMatch('/^API_PUBLICA_ORIGENES=$/m')
        ->and($plantilla)->toMatch('/^AREA_CLIENTE_ORIGENES=$/m')
        ->and($plantilla)->toMatch('/^MAQUETAS_HOST=$/m')
        ->and($plantilla)->not->toMatch('/^PORTAL_SOLO_VPN=/m')
        ->and($plantilla)->not->toMatch('/^PORTAL_VPN_CIDRS=/m')
        ->and($plantilla)->not->toMatch('/^PORTAL_VALIDAR_HOST=/m')
        // Solo hosts web: MAIL_FROM_ADDRESS y CONTACTO_DESTINO son buzones @hefesto-studio.cl y se quedan.
        ->and($plantilla)->not->toMatch('#^[A-Z0-9_]+=.*https?://([a-z0-9-]+\.)*hefesto-studio\.cl#m');
});

it('la plantilla documenta el host de lanzamiento, la cookie __Host-, el candado y que el apex es otro sistema', function () {
    $plantilla = plantillaDelPortal();

    expect($plantilla)->toContain('#   APP_URL=https://portal.hefesto-studio.cl')
        ->and($plantilla)->toContain('#   SESSION_COOKIE=__Host-hefesto_portal_session')
        ->and($plantilla)->toContain('#   PORTAL_SOLO_VPN=true')
        ->and($plantilla)->toContain('nunca van en APP_URL')
        ->and($plantilla)->toContain('robots.txt responde «Disallow: /»')
        ->and($plantilla)->toContain('el widget de Cloudflare tiene que listar portal.hefesto-studio.cl');
});

it('los orígenes CORS del apex y del portal aparecen solo como ejemplos rotulados', function () {
    $plantilla = plantillaDelPortal();

    expect($plantilla)->toContain('#   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl')
        ->and($plantilla)->toContain('#   Ejemplo (no es un valor decidido): AREA_CLIENTE_ORIGENES=https://portal.hefesto-studio.cl')
        ->and($plantilla)->toContain('#   Ejemplo (no es un valor decidido): AREA_CLIENTE_ORIGENES=https://hefesto-studio.cl')
        ->and($plantilla)->not->toContain('https://hefesto.cl')
        ->and((string) file_get_contents(base_path('config/area-cliente.php')))->not->toContain('https://hefesto.cl');
});

it('el runbook tiene la sección del lanzamiento y nombra cada variable en su tabla', function () {
    $runbook = (string) file_get_contents(base_path('README-despliegue.md'));
    $inicio = strpos($runbook, '## Lanzamiento en portal.hefesto-studio.cl (solo VPN)');

    expect($inicio)->not->toBeFalse();

    $resto = substr($runbook, (int) $inicio + 3);
    $fin = strpos($resto, "\n## ");
    $seccion = $fin === false ? $resto : substr($resto, 0, $fin);

    foreach ([
        'APP_URL', 'SESSION_DOMAIN', 'SESSION_COOKIE', 'SESSION_SECURE_COOKIE', 'PORTAL_SOLO_VPN',
        'PORTAL_VPN_CIDRS', 'PORTAL_VALIDAR_HOST', 'DOMINIOS_INDEXABLES', 'API_PUBLICA_ORIGENES',
        'AREA_CLIENTE_ORIGENES', 'MAQUETAS_HOST',
    ] as $variable) {
        expect($seccion)->toContain("| `{$variable}` |");
    }
});
```

### Rojo

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 5 --rojo '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php'`

Tienen que fallar los tres últimos casos.

### Implementación mínima (textos exactos)

1. `.env.example`, después de `APP_URL=http://localhost:8000` (`:6`), insertar:

   ```
   # Producción (lanzamiento 1-dic-2026): el portal vive en
   #   APP_URL=https://portal.hefesto-studio.cl
   # y solo se alcanza por la VPN. Lo escribe el app.env de la isla (infra-contabo),
   # no este archivo. El sitio raíz hefesto-studio.cl y www.hefesto-studio.cl son
   # OTRO sistema (Cloudflare Pages): nunca van en APP_URL ni en ninguna variable de
   # host de este portal mientras César no decida el cambio del apex.
   ```

2. `.env.example`, en el bloque de `DOMINIOS_INDEXABLES` (`:26-28`), antes de la línea activa:

   ```
   # Mientras el portal solo se alcanza por la VPN va VACÍO: robots.txt responde «Disallow: /»,
   # no hay sitemap y cada página lleva noindex (cabecera X-Robots-Tag y <meta>). Abrirlo a
   # los buscadores es decisión de César, junto con la salida pública por túnel.
   ```

3. `.env.example`, después de `SESSION_DOMAIN=null` (`:89`):

   ```
   # SESSION_DOMAIN va SIEMPRE vacío (cookie de host exacto; en blanco cuenta como vacío). En
   # producción el arranque rechaza cualquier valor, también el host exacto: la cookie es
   # __Host- y ese prefijo no admite el atributo Domain. Un dominio padre, además, mandaría la
   # sesión, «recordarme» y el XSRF-TOKEN al sitio raíz y a cada subdominio.
   # Producción (obligatorio; App\Support\Seguridad\CookieDeSesionDeHostExacto):
   #   SESSION_COOKIE=__Host-hefesto_portal_session
   #   SESSION_SECURE_COOKIE=true y SESSION_PATH=/
   # (con __Host- un subdominio hermano no puede plantar la cookie; en local por http no
   # se puede usar).
   ```

4. `.env.example`, bloque de Turnstile (`:248-253`), después de `# claves, el registro queda cerrado (fallo cerrado).`:

   ```
   # El token se valida contra el host de APP_URL (App\Services\Antibots\HttpTurnstileVerifier):
   # el widget de Cloudflare tiene que listar portal.hefesto-studio.cl. Un widget o un token
   # del sitio raíz no sirven acá.
   ```

5. `.env.example`, bloque de maquetas, después de `# Solo el hostname. Vacío = sin vista previa. Ver README-despliegue.` (`:331`):

   ```
   # Al lanzar en portal.hefesto-studio.cl va VACÍO (sin vista previa). Si se habilita, mejor
   # un dominio registrable aparte (README-despliegue). Si es un subdominio, que sea hermano
   # del portal: nunca uno bajo portal.hefesto-studio.cl, ni el sitio raíz, ni www.
   ```

6. `.env.example`, bloque de la API pública (`:343-345`): cambiar `(https://hefesto.cl)` por
   `(https://hefesto-studio.cl)` y, antes de `API_PUBLICA_ORIGENES=`:

   ```
   # Mientras el portal solo se alcanza por la VPN va VACÍO: el sitio raíz es público y sus
   # visitantes no llegarían a esta API. El día que se abra:
   #   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl
   # Ojo: esta CORS solo admite GET (config/cors.php) y Turnstile exige el host de APP_URL:
   # el formulario de contacto del sitio raíz NO puede usar POST /api/v1/publico/contacto
   # sin un cambio aparte (decisión de César).
   ```

7. `.env.example`, bloque del área de cliente (`:349-354`): cambiar `(https://hefesto.cl)` por
   `(https://hefesto-studio.cl)` y, antes de `AREA_CLIENTE_ORIGENES=`:

   ```
   # Toda escritura exige un Origin de esta lista, también la del mismo origen. Hoy la app
   # propia (/app, /consola) no usa esta API: al lanzar va VACÍO. Si el sitio nuevo se sirve
   # desde el propio portal:
   #   Ejemplo (no es un valor decidido): AREA_CLIENTE_ORIGENES=https://portal.hefesto-studio.cl
   # Si se sirve desde el sitio raíz (cambio del apex, decisión de César):
   #   Ejemplo (no es un valor decidido): AREA_CLIENTE_ORIGENES=https://hefesto-studio.cl
   # Eso le da escrituras con la sesión del portal a ese sitio: no se agrega antes del cambio.
   ```

8. `config/area-cliente.php:15`: en el docblock, `https://hefesto.cl` → `https://hefesto-studio.cl`. Nada más.

9. `README-despliegue.md`: sección nueva justo antes de `## Portal de Hefesto: lo que hay que tener antes de abrir (R1–R5)`.
   El inventario se cita por nombre, como insumo externo (no vive en este repositorio):

   ```markdown
   ## Lanzamiento en portal.hefesto-studio.cl (solo VPN)

   Decisión de César (1-dic-2026): el portal sale primero en `https://portal.hefesto-studio.cl` y solo se
   alcanza por la VPN. No se toca el apex `hefesto-studio.cl` ni `www.hefesto-studio.cl`: siguen siendo el
   sitio estático de Studio en Cloudflare Pages.

   Valores del `app.env` de la isla para este lanzamiento. Los obligatorios impiden el arranque si faltan o
   están mal (a propósito):

   | Variable | Valor | Por qué |
   |---|---|---|
   | `APP_URL` | `https://portal.hefesto-studio.cl` | canónicas, sitemap, enlaces de correo, Turnstile, `frame-ancestors` de maquetas y el único Host admitido salen de acá |
   | `SESSION_DOMAIN` | vacío | obligatorio: la cookie `__Host-` no admite Domain |
   | `SESSION_COOKIE` | `__Host-hefesto_portal_session` | obligatorio: un subdominio hermano no puede plantar la sesión |
   | `SESSION_SECURE_COOKIE` | `true` | obligatorio |
   | `PORTAL_SOLO_VPN` | `true` | obligatorio de definir: fuera de la VPN todo responde 404 |
   | `PORTAL_VPN_CIDRS` | subred de WireGuard (la misma de `ADMIN_ALLOWED_CIDRS`) | obligatorio con el candado; no puede solaparse con `TRUSTED_PROXIES` (`ISLA_SUBRED`) |
   | `PORTAL_VALIDAR_HOST` | sin definir | en producción siempre encendida: otro Host que no sea el de `APP_URL` recibe 404 (salvo el healthcheck en `/up`) |
   | `DOMINIOS_INDEXABLES` | vacío | `robots.txt` con `Disallow: /`, sin sitemap y noindex en cada página |
   | `API_PUBLICA_ORIGENES` | vacío | el sitio raíz no llama a la API del portal (inventario de URLs) |
   | `AREA_CLIENTE_ORIGENES` | vacío | la app propia no usa esa API |
   | `MAQUETAS_HOST` | vacío | sin vista previa hasta decidir el host (ver «Vista previa de maquetas») |

   Lo que no hace este repositorio (carriles de infraestructura): DNS, certificado, vhost de Caddy y acceso por
   VPN en la red. Abrir el portal al público (`PORTAL_SOLO_VPN=false`, túnel) y el cambio del apex con un 301
   por URL son pasos aparte que decide César. El insumo para el segundo es el inventario externo
   `hefesto-studio-estatico-urls-20261201.md` (informes de Hefesto, fuera de este repositorio).
   ```

### Verificación (cada una con `verificar.sh portal-subdominio 5 '<comando>'`)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 5 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 5 '~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh tests/Feature/EnvExampleCompletoTest.php tests/Feature/CandadosDeConfiguracionTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/MfaCodigoEnPantallaTest.php tests/Feature/CandadoDeCredencialesDePlantillaTest.php tests/Feature/EstructuraDelReadmeTest.php tests/Feature/Seguridad'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio 5 '~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0.

Commit: `git commit --only -m "docs: valores de lanzamiento en portal.hefesto-studio.cl y orígenes del apex solo como ejemplo" -- .env.example config/area-cliente.php README-despliegue.md tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php`

## Verificación final

Por `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-subdominio final '<comando>'`:
- `~/bin/carga-segura portal-subdominio-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-subdominio-pest -- ~/.local/state/portal-subdominio/pest.sh` → 0 (suite completa, una
  sola vez, sin carpetas como argumento).
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Pasos de despliegue

Prerrequisitos del `app.env` de la isla (`/srv/islas/portal/config/app.env`, lo escribe el rol `islas` desde sops)
**antes** de desplegar esta rama. Si falta alguno, el contenedor **no arranca, a propósito**
(`ArranqueDeProduccion`):

- `SESSION_DOMAIN` vacío (sin la línea o sin valor).
- `SESSION_COOKIE=__Host-hefesto_portal_session` (con `SESSION_SECURE_COOKIE=true`; `SESSION_PATH` sin definir o `/`).
- `PORTAL_SOLO_VPN=true`.
- `PORTAL_VPN_CIDRS=<subred de WireGuard>`, la misma de `ADMIN_ALLOWED_CIDRS`. No puede solaparse con
  `TRUSTED_PROXIES` (`ISLA_SUBRED`).
- `APP_URL=https://portal.hefesto-studio.cl` (lo pone el rol con `ISLA_DOMINIO=portal.hefesto-studio.cl`). Con la
  validación del Host, **cualquier otro nombre con el que se llegue al portal recibe 404**. El chequeo de salud del
  host (`/internal/health`) tiene que usar ese mismo dominio (con `--resolve`), como dice la spec de la isla.
- El resto de la tabla «Lanzamiento en portal.hefesto-studio.cl» de `README-despliegue.md`.

El cambio de nombre de la cookie cierra una vez las sesiones abiertas. El portal todavía no está en producción, así que
no afecta a nadie.

## Pasos de infraestructura (no los hace el constructor)

Van en los carriles de `infra-contabo` o los hace César. Este repositorio no cambia Caddy, DNS ni Cloudflare.

1. **No tocar el apex ni `www`.** En este lanzamiento no cambia ningún registro DNS, regla de Cloudflare, Page Rule,
   redirección, Worker ni certificado de `hefesto-studio.cl` o `www.hefesto-studio.cl`. El proyecto de Cloudflare
   Pages sigue igual.
2. **DNS de `portal.hefesto-studio.cl` resoluble solo para la VPN.** Lo preferible es DNS dividido (split DNS) en el
   resolvedor de WireGuard, con un registro A/AAAA hacia la IP interna del borde (vps-ingress) y **sin registro
   público**. La alternativa es un registro público hacia una IP alcanzable solo por WireGuard. En este paso no se
   publica el host por túnel.
3. **Certificado TLS** para `portal.hefesto-studio.cl`. Sin registro público, el desafío ACME HTTP-01 no sirve.
   Hay dos caminos y los decide el carril de infraestructura: DNS-01 contra Cloudflare con un token limitado a la
   zona y al permiso de editar el TXT `_acme-challenge.portal`, o una CA interna en la que confíen los equipos de la
   VPN.
4. **Vhost de Caddy** en vps-ingress para `portal.hefesto-studio.cl` → `172.31.251.1:<ISLA_PUERTO>`, por el rol
   `islas` con `ISLA_DOMINIO=portal.hefesto-studio.cl`. Escucha solo en la interfaz de WireGuard o filtra por las
   subredes de la VPN (`remote_ip`) y responde 403/404 al resto. Sin `www.` ni redirecciones desde el apex. Debe ser
   el único vhost hacia la isla, y debe reenviar el Host original (que `reverse_proxy` conserva por omisión). La
   aplicación valida el Host y aplica el candado de VPN como segunda barrera.
5. **`app.env` de la isla** con los valores de «Pasos de despliegue».
6. **Turnstile:** agregar `portal.hefesto-studio.cl` a la lista de hostnames del widget. La isla necesita salida a
   `challenges.cloudflare.com` para `siteverify`.
7. **`ADMIN_ALLOWED_CIDRS` y `PORTAL_VPN_CIDRS`** con las subredes exactas de WireGuard. `TRUSTED_PROXIES` sigue
   siendo `ISLA_SUBRED` y no se solapa con ellas.

## Pasos que decide César

- **Abrir el portal al público:** `PORTAL_SOLO_VPN=false` en el `app.env` de la isla, más el túnel o el registro
  público (Cloudflare Tunnel u otro, con Access o sin él). Si se quiere indexar,
  `DOMINIOS_INDEXABLES=portal.hefesto-studio.cl`. Si el apex va a consumir la API, `API_PUBLICA_ORIGENES`. Antes, el
  bloque «Portal de Hefesto: lo que hay que tener antes de abrir (R1–R5)» del runbook.
- **Cambio del apex:** una landing que cubra todo el contenido estático y un 301 por cada URL del inventario
  `/home/cesar/Dev/reports/personal/hefesto-studio-estatico-urls-20261201.md` (215 páginas HTML más activos). En ese
  paso se decide:
  - si `APP_URL` pasa al apex o si el portal queda en el subdominio con el apex redirigiendo. Ojo: la validación del
    Host admite un solo host, el de `APP_URL`;
  - si `AREA_CLIENTE_ORIGENES` incluye el apex;
  - si el contacto del apex usa `POST /api/v1/publico/contacto`, que hoy necesitaría CORS con POST y otro hostname de
    Turnstile.

## Fuera de alcance

- Caddy, DNS, Cloudflare (Pages, Tunnel, Access, Turnstile), `infra-contabo`, `docker-compose*.yml`, `Dockerfile` y
  workflows.
- Cualquier cambio en el apex o en `www`, y el sitio estático de Studio.
- **Una guarda de arranque que rechace APP_URL igual al apex o a `www` (decisión: no).** Obligaría a escribir el
  dominio en el código. El cambio del apex lo decide César y la configuración lo refleja.
- `AsignarIdDePeticion` sigue antepuesto (antes de `TrustProxies`): solo agrega el identificador de la petición y
  nunca responde por su cuenta.
- Habilitar `POST` en la CORS de la API pública o aceptar tokens de Turnstile de otro hostname.
- Cambiar CSP, HSTS o `Indexacion`: la revisión no encontró orígenes del apex ni dependencias de él.
- El sitio Astro (`frontend-astro`, PR #31) y su despliegue.

## Crítica externa del plan

Criticado por Copilot (copilot-worker, cuenta personal) el 1-dic: 6 objeciones, incorporadas (candado antes de CORS y después de TrustProxies, solapamiento CIDR, Domain vacío real, validación de Host con excepciones de salud, rutas verificadas, compatibilidad PHP). Sellado con ARQ_CRITICA_PLAN=0: DeepSeek sin saldo.

PLAN_LISTO
