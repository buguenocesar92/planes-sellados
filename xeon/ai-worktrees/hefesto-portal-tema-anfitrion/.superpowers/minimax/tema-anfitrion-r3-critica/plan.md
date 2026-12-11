## Datos de cliente: no

Copia literal del plan sellado `tema-anfitrion-r3` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: el portal, anfitrión del kit, lee la cookie `hf-tema` y pone `data-hf-theme` en `<html>` (r2)

Objetivo: hefesto-portal es el ANFITRIÓN del kit de UI de Hefesto (`hefesto/laravel-ui`). El paquete no lee la
cookie de tema; el anfitrión sí. Este carril deja al portal cumpliendo el contrato que el kit ya publica
(`resources/views/components/selector-tema.blade.php:14-31` y `README.md:250` del kit): (1) una ruta POST con CSRF y
throttle que valida `hf-tema` en {sistema, claro, oscuro}, la guarda con `cookie()->forever()` (CIFRADA, como toda
cookie escrita por el servidor) y responde `noContent()` a JSON o `back()` al resto; (2) cada layout con `<html>`
renderiza `data-hf-theme` desde esa cookie con el mapa decidido por César: `oscuro`→`dark`, `claro`→`light`,
`sistema`→`system` y sin cookie o con valor inválido→`dark` (oscuro por omisión aunque el sistema operativo esté en
claro). `system` lo resuelve la hoja del kit con `prefers-color-scheme`: el anfitrión NO agrega JavaScript ni guion
en línea (sin nonce nuevo, sin parpadeo porque el valor llega resuelto del servidor). Las tareas 1 a 3 se construyen
ya; la Tarea 4 (instalar el kit) queda bloqueada hasta que `hefesto-laravel-ui` publique `v0.3.0`, la etiqueta
que saldrá de la rama `kit-linea-original` (confirmado).


## Ronda r3 (por qué existe)

r3 de `tema-anfitrion-r2`. Defecto del **plan**: el test de aceptación `en producción la cookie es Secure`
(`tests/Feature/Tema/GuardarTemaTest.php:90-96`) cambia el entorno a `production`; entonces
`PreventRequestForgery::runningUnitTests()` deja de ser verdadero y el `postJson` sin testigo ni `Sec-Fetch-Site` recibe 419
antes de llegar al controlador. En la r2 quedó un rojo en `tarea=3` con ese archivo, y por la regla de solo anexar sigue aquí.
- **Única construcción autorizada por el arquitecto:** en esa prueba, y solo ahí, la petición pasa a
  `$this->withHeader('Sec-Fetch-Site', 'same-origin')->postJson(...)`. Es la cabecera que manda el navegador en una petición del
  mismo origen, así que la prueba sigue ejercitando la protección real. Ninguna otra aserción cambia; el controlador no se toca.
- La Tarea 4 sigue **BLOQUEADA** hasta que `hefesto-laravel-ui` publique v0.3.0: no se toca en r3.
- Evidencia desde cero en `.superpowers/minimax/tema-anfitrion-r3/verificacion.txt` (cmd literales):
  - Tarea 1: `~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/TemaDelAnfitrionEnLasVistasTest.php` → 0
  - Tarea 2: `~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/TemaEnElSitioPublicoTest.php` → 0
  - Tarea 3: `~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/GuardarTemaTest.php` → 0
  - Final: `./vendor/bin/pint --test`, `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .` y
    `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .` → 0. El CI del PR lo registra el arquitecto.
- Integración: **merge normal** a `develop`, sin borrar la rama.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Ronda r2 (por qué existe)

r2 de `tema-anfitrion`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/tema-anfitrion-r2/verificacion.txt`: registra con `verificar.sh tema-anfitrion-r2 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh` (envoltorio `~/.local/state/portal-tema/pest.sh`). No hay alternativas. El envoltorio y `~/bin/carga-segura` son el arnés fijo del arquitecto en este host (base de pruebas propia y un trabajo pesado a la vez); el CI corre los mismos archivos Pest con el flujo del repo (`.github/workflows/ci.yml:248-249`, `./vendor/bin/pest`).
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- No prometas cumplimiento legal: ningún texto puede decir que el cliente «cumple» o «queda preparado para cumplir» la ley (choca con «no certifica ni garantiza»).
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

Base: `origin/develop` 978df53, rama `feature/tema-anfitrion`. Laravel `v13.42.0` (`composer.lock:3223`), Filament
`^5.12.2`, Inertia `^3.3`, Pest `^4.7` (`composer.json:19-21,45`).

**El kit todavía no está instalado en el portal.** `composer.json` no requiere `hefesto/laravel-ui` ni declara
`repositories`; ninguna vista usa `x-hefesto::`. Los consumidores existentes lo traen por VCS
(`/home/cesar/Dev/personal/hefesto-cotizador/composer.json:98-108`, repos `hefesto-shared` y `hefesto-ui`). El kit
exige `hefesto/laravel-shared ^0.2` (`hefesto-laravel-ui/composer.json`). Última etiqueta local del kit: `v0.2.1`. La
rama `kit-linea-original` no existe todavía en el checkout local del kit (ni local ni en `git branch -a`).

**Contrato del kit (vinculante, no se inventa otro).**
- `hefesto-laravel-ui/resources/views/components/selector-tema.blade.php:1-9`: props `action` (POST del anfitrión),
  `value` (sistema|claro|oscuro, acepta system|light|dark), `name` = `hf-tema` (campo y cookie).
- `:21-28`: ruta POST con CSRF y throttle, valida `hf-tema` en {sistema, claro, oscuro}, `cookie()->forever(...)`,
  `noContent()` si pide JSON, `back()` si no. El paquete no consulta `request()`, Auth ni Gate.
- `:42-46` y `README.md:250`: **prohibido dentro de paneles Filament** (el panel trae su propio conmutador vía `.dark`).
- `:105-111`: hoy el Alpine del selector hace `sistema` → `removeAttribute('data-hf-theme')`. Diverge de la decisión
  de César (`sistema` → `system`); dev-2c lo corrige en `kit-linea-original`.
- `hefesto-laravel-ui/resources/css/hefesto-ui.css:12-16,167-168`: hoy la jerarquía es «light por defecto → dark
  por `prefers-color-scheme` salvo `data-hf-theme="light"`». **No existe un bloque `[data-hf-theme="system"]`.** Es
  dependencia de la versión del kit, no trabajo del anfitrión (la Tarea 4 lo cobra).

**Layouts con `<html>` del portal (todos sin `data-hf-theme`).**
- Sitio público: `resources/views/components/sitio/layout.blade.php:22` (`<html lang="{{ $idioma }}">`); ya usa el
  patrón `@php $idioma = \App\Support\Sitio\Idioma::actual(); @endphp` en `:18-20`. Lo usan las páginas de
  `routes/sitio.php` (grupo `sitio`) y también `/contacto` (`routes/web.php:202-214`, grupo `web`).
- Cuenta: `resources/views/components/cuenta/layout.blade.php:8` (`/ingresar`, `routes/web.php:120`, grupo `web`).
- Raíz Inertia: `resources/views/consola.blade.php:54` (`<html lang="es" class="h-full" data-tema="auto">`). Es la
  vista raíz de `/consola` y de `/app` (`app/Http/Middleware/HandleInertiaRequests.php:36`, `routes/consola.php:160-171`,
  `routes/app.php:58-69`). `HandleInertiaRequests::share()` (`:59`) no necesita cambios: el atributo lo pone la vista
  raíz en la carga completa.
- Livewire (segundo factor): `resources/views/layouts/app.blade.php:2`, usado por `app/Livewire/VerificarMfa.php:269`.
- Fuera: `resources/views/maquetas/estilo.blade.php` (vista previa aislada de maquetas del cliente, otro host) y los
  correos (`resources/views/emails/**`).
- Panel Filament: no usa el kit (estilos propios, `app/Providers/Filament/AdminPanelProvider.php:132-135`;
  `->defaultThemeMode(ThemeMode::Light)` en `:103`). Por contrato del kit no lleva el selector; queda fuera.

**Tema que ya existe (dos sistemas por localStorage, distintos del contrato).**
- Sitio: `resources/js/sitio-tema.js:16-18` lee `localStorage['hefesto-tema']` y pone `data-tema`; conmutador
  Claro/Oscuro/Sistema en `resources/views/components/sitio/cabecera.blade.php:56-60,72-76` manejado por
  `resources/js/sitio.js:55-99`. `resources/css/sitio.css:21-23` y `resources/css/hefesto-identidad.css:17` leen
  `html[data-tema]`. Sin elección manda el sistema operativo.
- Consola: `resources/js/consola/lib/tema.ts:16-20` (`consola.tema`, valores auto|claro|oscuro) y el guion en línea
  con nonce de `resources/views/consola.blade.php:61-63`; lo cobra `tests/Feature/Consola/TemaInicialDeLaConsolaTest.php`.
- Ningún CSS del portal lee `data-hf-theme` (grep sin resultados): agregar el atributo **no cambia nada visible**
  hasta que una vista cargue la hoja del kit. Este carril NO toca `data-tema`, localStorage ni los conmutadores.

**Cookies y grupos de middleware.**
- `bootstrap/app.php:127-135`: el grupo `sitio` NO tiene `EncryptCookies` (ni sesión ni CSRF). Ahí
  `$request->cookie('hf-tema')` devolvería el valor cifrado crudo y la lectura caería siempre a `dark`. Hay que
  agregar `Illuminate\Cookie\Middleware\EncryptCookies` al grupo, justo después de `IgnorarCookieDeRecordar` (mismo
  orden que `web`, donde `IgnorarCookieDeRecordar` va `prepend` en `:76-78`). `IgnorarCookieDeRecordar` mira
  `cookies->has()` (no el valor), así que el descifrado no cambia su comportamiento.
- No hay `$middleware->encryptCookies(except: ...)` en el proyecto; `hf-tema` NO se agrega a ninguna excepción (la
  escribe el servidor y va cifrada).
- El `s-maxage=300` del grupo `sitio` sale de `'cache.headers:public;max_age=300;s_maxage=300;etag'` en
  `bootstrap/app.php:134` (lo cobra `tests/Feature/Sitio/CacheDeLaPortadaTest.php:37-46`). `SetCacheHeaders::handle()`
  llama a `$response->setCache($options)` y Symfony ordena las directivas con `ksort`
  (`vendor/symfony/http-foundation/HeaderBag.php:258-260`; `setSharedMaxAge()` agrega `public`, `Response.php:841-847`):
  el valor literal que hoy llega es `max-age=300, public, s-maxage=300`.
- **`Vary: Cookie` no alcanza.** Si el HTML depende de la cookie, una caché compartida serviría el tema de un visitante
  a otro, y no está confirmado si Cloudflare hace de proxy ni si respeta `Vary: Cookie` (en general lo ignora para
  cachear). Diseño: cuando la petición trae una cookie `hf-tema` VÁLIDA (`TemaDelAnfitrion::preferencia() !== null`,
  el HTML depende de una preferencia), la respuesta pasa a `Cache-Control: private, max-age=300` (sin `public` ni
  `s-maxage`) y conserva `Vary: Cookie` como defensa en profundidad. Sin cookie válida (ausente, inválida o sin cifrar)
  el HTML es el de omisión (`dark`), idéntico para todos, y queda la caché pública actual.
- Orden: en el camino de vuelta corre primero el middleware más interno. El nuevo middleware va entre
  `EncryptCookies` (para leer la cookie ya descifrada) y `cache.headers`, así reescribe el `Cache-Control` que
  `cache.headers` acaba de poner; `SinCacheCompartidaConCookies` (`:128`, el más externo) sigue teniendo la última
  palabra y fuerza `no-store` si hay `Set-Cookie`. Con cookie de tema no hay `Set-Cookie` (la escribe solo la ruta
  POST), así que `SinCacheCompartidaConCookies` (`app/Http/Middleware/SinCacheCompartidaConCookies.php:33`) no se
  activa y la portada sin cookie sigue pública (`tests/Feature/Sitio/PortadaTest.php:64-68`).
- El ETag del sitio ya es independiente del nonce: `App\Support\Sitio\RespuestaPublica` lo calcula del HTML sin el
  nonce (`app/Support/Sitio/RespuestaPublica.php:32`), así que dos temas dan ETags distintos sin tocar nada. El plan no
  agrega pruebas de ETag: lo que aísla a los visitantes es el `Cache-Control` privado, y eso es lo que se cobra.
- CSRF en Laravel 13: `PreventRequestForgery::handle()` acepta `Sec-Fetch-Site: same-origin` sin testigo y en
  pruebas se salta solo por `runningUnitTests()` (vendor `Illuminate/Foundation/Http/Middleware/PreventRequestForgery.php:95-111,143-160`).
  Consecuencia útil: la portada cacheada, que no tiene sesión ni testigo, puede guardar el tema desde un navegador
  actual. Las pruebas de 419 reemplazan el middleware por una subclase que no se salta.
- `CookieJar::forever()` = 576000 minutos (400 días, el tope de los navegadores) (vendor `Illuminate/Cookie/CookieJar.php:86-89`).
  `config/session.php:206` deja `same_site` en `lax` por omisión y `:176` `secure` por env: el controlador fija
  `sameSite: 'lax'` y `secure: true` en producción de forma explícita.
- Limitadores con llave por conexión: `app/Providers/AppServiceProvider.php:507-508` (`contacto`, con
  `App\Support\Seguridad\LlaveDeConexion::de()`).

**CSP.** Nonce por petición (`app/Http/Middleware/NoncePorPeticion.php`, grupo `web` en `bootstrap/app.php:100-104`
y grupo `sitio`). Este carril no agrega ningún `<script>`: `system` lo resuelve CSS del kit.

**Prueba existente que cambia.** `tests/Feature/Consola/TemaInicialDeLaConsolaTest.php:55` compara la etiqueta
`<html …>` literal; al agregar el atributo deja de calzar. Es la ÚNICA aserción existente que se autoriza a cambiar
(Tarea 1), y solo para tolerar el atributo nuevo.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es la lectura de una cookie con un mapa fijo de tres valores, un middleware de caché y un controlador de una acción; Strategy o Adapter serían ceremonia.

## Tarea 1: `TemaDelAnfitrion` y `data-hf-theme` en los cuatro layouts

### Test de aceptación (archivo nuevo `tests/Feature/Tema/TemaDelAnfitrionEnLasVistasTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Tema\TemaDelAnfitrion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/*
 * El portal es el anfitrión del kit hefesto/laravel-ui: el kit no lee la cookie de tema, el anfitrión sí.
 * Contrato del kit (selector-tema.blade.php:14-31): cookie `hf-tema` con sistema|claro|oscuro. Mapa decidido
 * por César: oscuro→dark, claro→light, sistema→system; sin cookie o inválida→dark (oscuro por omisión).
 */
uses(RefreshDatabase::class);

dataset('temasDelAnfitrionEsperados', [
    'oscuro' => ['oscuro', 'dark'],
    'claro' => ['claro', 'light'],
    'sistema' => ['sistema', 'system'],
    'sin cookie' => [null, 'dark'],
    'valor desconocido' => ['azul', 'dark'],
]);

/** El valor de data-hf-theme de la ÚNICA etiqueta <html> del documento, o null. */
function atributoDeTemaEn(string $html): ?string
{
    if (preg_match_all('/<html\b[^>]*>/i', $html, $etiquetas) !== 1) {
        return null;
    }

    return preg_match('/\sdata-hf-theme="([^"]*)"/', $etiquetas[0][0], $valor) === 1 ? $valor[1] : null;
}

function consolaConCookieDeTema(?string $valor): string
{
    $rol = Role::findOrCreate('consola_tema_anfitrion', 'web');
    $rol->givePermissionTo(Permission::findOrCreate('access_panel_admin', 'web'));

    $funcionaria = User::factory()->create();
    $funcionaria->assignRole($rol);

    $prueba = test()->withSession(sesionConSegundoFactor())->actingAs($funcionaria);

    if ($valor !== null) {
        $prueba = $prueba->withCookie(TemaDelAnfitrion::COOKIE, $valor);
    }

    return (string) $prueba->get('/consola')->assertOk()->getContent();
}

it('el contrato con el kit: cookie hf-tema, tres valores en castellano y oscuro por omisión', function () {
    expect(TemaDelAnfitrion::COOKIE)->toBe('hf-tema')
        ->and(TemaDelAnfitrion::PREFERENCIAS)->toBe(['sistema', 'claro', 'oscuro'])
        ->and(TemaDelAnfitrion::POR_OMISION)->toBe('dark');
});

it('traduce cada preferencia válida al valor del atributo', function (string $cookie, string $atributo) {
    $peticion = Request::create('/', 'GET', cookies: [TemaDelAnfitrion::COOKIE => $cookie]);

    expect(TemaDelAnfitrion::preferencia($peticion))->toBe($cookie)
        ->and(TemaDelAnfitrion::atributo($peticion))->toBe($atributo);
})->with([
    'oscuro' => ['oscuro', 'dark'],
    'claro' => ['claro', 'light'],
    'sistema' => ['sistema', 'system'],
]);

it('sin cookie o con cualquier otro valor no hay preferencia y queda en oscuro', function (mixed $cookie) {
    $cookies = $cookie === null ? [] : [TemaDelAnfitrion::COOKIE => $cookie];
    $peticion = Request::create('/', 'GET', cookies: $cookies);

    expect(TemaDelAnfitrion::preferencia($peticion))->toBeNull()
        ->and(TemaDelAnfitrion::atributo($peticion))->toBe('dark');
})->with([
    'sin cookie' => [null],
    'dark en inglés' => ['dark'],
    'light en inglés' => ['light'],
    'system en inglés' => ['system'],
    'auto' => ['auto'],
    'vacío' => [''],
    'mayúsculas' => ['CLARO'],
    'con espacios' => [' claro '],
    'intento de inyección' => ['claro" onload="x'],
    'arreglo' => [['claro']],
]);

it('la pantalla de ingreso (layout de cuenta) lleva data-hf-theme según la cookie', function (?string $cookie, string $esperado) {
    $prueba = $cookie === null ? $this : $this->withCookie(TemaDelAnfitrion::COOKIE, $cookie);

    expect(atributoDeTemaEn((string) $prueba->get('/ingresar')->assertOk()->getContent()))->toBe($esperado);
})->with('temasDelAnfitrionEsperados');

it('el contacto (layout del sitio en el grupo web) lleva data-hf-theme según la cookie', function (?string $cookie, string $esperado) {
    $prueba = $cookie === null ? $this : $this->withCookie(TemaDelAnfitrion::COOKIE, $cookie);

    expect(atributoDeTemaEn((string) $prueba->get('/contacto')->assertOk()->getContent()))->toBe($esperado);
})->with('temasDelAnfitrionEsperados');

it('una cookie escrita a mano sin cifrar no cuenta: queda en oscuro', function () {
    $html = (string) $this->withUnencryptedCookie(TemaDelAnfitrion::COOKIE, 'claro')->get('/ingresar')->assertOk()->getContent();

    expect(atributoDeTemaEn($html))->toBe('dark');
});

it('la vista raíz de Inertia (consola y app) lleva data-hf-theme según la cookie', function (?string $cookie, string $esperado) {
    expect(atributoDeTemaEn(consolaConCookieDeTema($cookie)))->toBe($esperado);
})->with('temasDelAnfitrionEsperados');

it('la consola conserva su data-tema y no gana ningún guion en línea nuevo', function () {
    $html = consolaConCookieDeTema('claro');

    expect($html)->toMatch('/<html\b[^>]*\sdata-tema="auto"[^>]*>/')
        ->and(substr_count($html, '<script nonce='))->toBe(1);
});

it('el layout de la verificación del segundo factor también lo lleva', function () {
    app()->instance('request', Request::create('/verificar-mfa', 'GET', cookies: [TemaDelAnfitrion::COOKIE => 'claro']));

    expect(atributoDeTemaEn(view('layouts.app', ['slot' => ''])->render()))->toBe('light');
});

it('cada layout con <html> toma el atributo de TemaDelAnfitrion y ninguno lo escribe a mano', function (string $vista) {
    $fuente = (string) file_get_contents(resource_path('views/'.$vista));

    expect($fuente)->toContain('data-hf-theme="{{ \App\Support\Tema\TemaDelAnfitrion::atributo(request()) }}"')
        ->not->toMatch('/data-hf-theme="(dark|light|system)"/');
})->with([
    'sitio' => ['components/sitio/layout.blade.php'],
    'cuenta' => ['components/cuenta/layout.blade.php'],
    'raíz Inertia' => ['consola.blade.php'],
    'segundo factor' => ['layouts/app.blade.php'],
]);
```

### Cambio mínimo

1. Archivo nuevo `app/Support/Tema/TemaDelAnfitrion.php` (`declare(strict_types=1)`, `final class`, docblock que
   cite el contrato del kit y la decisión de César):
   - `public const COOKIE = 'hf-tema';`
   - `/** @var list<string> */ public const PREFERENCIAS = ['sistema', 'claro', 'oscuro'];`
   - `public const POR_OMISION = 'dark';`
   - `private const ATRIBUTOS = ['sistema' => 'system', 'claro' => 'light', 'oscuro' => 'dark'];`
   - `public static function preferencia(Request $peticion): ?string`: `$valor = $peticion->cookie(self::COOKIE);`
     devuelve `$valor` solo si `is_string($valor) && in_array($valor, self::PREFERENCIAS, true)`; si no, `null`
     (sin `trim`, sin `strtolower`: lo que no es exacto no cuenta).
   - `public static function atributo(Request $peticion): string`: `ATRIBUTOS[preferencia]` o `POR_OMISION`.
2. En la etiqueta `<html>` de los cuatro layouts, agregar AL FINAL de los atributos existentes, literal:
   `data-hf-theme="{{ \App\Support\Tema\TemaDelAnfitrion::atributo(request()) }}"`
   - `resources/views/components/sitio/layout.blade.php:22`
   - `resources/views/components/cuenta/layout.blade.php:8`
   - `resources/views/consola.blade.php:54` (queda `… data-tema="auto" data-hf-theme="…">`; no tocar el guion de
     `:61-63` ni `data-tema`). Agregar dos líneas al comentario de `:33-51` explicando que `data-hf-theme` es el
     activador del kit, que lo pone el servidor desde la cookie `hf-tema` y que no necesita guion.
   - `resources/views/layouts/app.blade.php:2`
3. `tests/Feature/Consola/TemaInicialDeLaConsolaTest.php:55` (única aserción existente autorizada): reemplazar
   `->toContain('<html lang="es" class="h-full" data-tema="auto">')` por
   `->toMatch('/<html lang="es" class="h-full" data-tema="auto"[^>]*>/')`. Nada más en ese archivo.
4. No tocar `bootstrap/app.php` en esta tarea (el grupo `sitio` es la Tarea 2), ni JS, ni CSS, ni `data-tema`.

### Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 1 --rojo '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/TemaDelAnfitrionEnLasVistasTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 1 '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/TemaDelAnfitrionEnLasVistasTest.php tests/Feature/Consola/TemaInicialDeLaConsolaTest.php tests/Feature/Consola/PoliticaDeContenidoDeLaConsolaTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 1 './vendor/bin/pint --test'
```

Commit: `git commit --only -m "…" -- app/Support/Tema/TemaDelAnfitrion.php resources/views/components/sitio/layout.blade.php resources/views/components/cuenta/layout.blade.php resources/views/consola.blade.php resources/views/layouts/app.blade.php tests/Feature/Tema/TemaDelAnfitrionEnLasVistasTest.php tests/Feature/Consola/TemaInicialDeLaConsolaTest.php`

## Tarea 2: el sitio público descifra la cookie y, con preferencia de tema, deja de ser cacheable en compartido

### Test de aceptación (archivo nuevo `tests/Feature/Tema/TemaEnElSitioPublicoTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\CachePrivadaConTema;
use App\Http\Middleware\IgnorarCookieDeRecordar;
use App\Registry\FakeRegistryReader;
use App\Registry\RegistryReader;
use App\Support\Tema\TemaDelAnfitrion;
use Illuminate\Cookie\Middleware\EncryptCookies;
use Illuminate\Foundation\Testing\RefreshDatabase;

/*
 * El grupo «sitio» no tenía EncryptCookies: la cookie `hf-tema` (cifrada, la escribe el servidor) llegaba cruda y
 * el tema caía siempre a oscuro. Y como la portada se cachea en público (s-maxage=300), un HTML que depende de la
 * cookie no puede quedar en una caché compartida: `Vary: Cookie` solo no alcanza (Cloudflare, por ejemplo, lo
 * ignora para cachear). Con una preferencia válida la respuesta es privada; sin ella, el HTML es el de omisión
 * (oscuro), igual para todos, y sigue público.
 */
uses(RefreshDatabase::class);

// Mismo motivo que tests/Feature/Sitio/CacheDeLaPortadaTest.php:15-35: sin el registro de pruebas la portada y los
// precios salen por la rama degradada (no-store) y las aserciones de caché medirían otra cosa.
beforeEach(function (): void {
    $this->app->instance(RegistryReader::class, new FakeRegistryReader(planes: [[
        'plan_uuid' => '7a000000-0000-4000-8000-000000000001',
        'code' => 'basico',
        'name' => 'Básico',
        'tier' => 'standard',
        'price_monthly' => 29990,
        'currency' => 'CLP',
        'trial_days' => 0,
        'features' => [],
    ]]));
});

/** El valor de data-hf-theme de la única etiqueta <html>, o null. */
function temaDeLaEtiquetaHtml(string $html): ?string
{
    if (preg_match_all('/<html\b[^>]*>/i', $html, $etiquetas) !== 1) {
        return null;
    }

    return preg_match('/\sdata-hf-theme="([^"]*)"/', $etiquetas[0][0], $valor) === 1 ? $valor[1] : null;
}

it('las páginas públicas pintan data-hf-theme según la cookie cifrada', function (string $ruta, ?string $cookie, string $esperado) {
    $prueba = $cookie === null ? $this : $this->withCookie(TemaDelAnfitrion::COOKIE, $cookie);

    expect(temaDeLaEtiquetaHtml((string) $prueba->get($ruta)->assertOk()->getContent()))->toBe($esperado);
})->with([
    'portada' => ['/'],
    'precios' => ['/precios'],
])->with([
    'oscuro' => ['oscuro', 'dark'],
    'claro' => ['claro', 'light'],
    'sistema' => ['sistema', 'system'],
    'sin cookie' => [null, 'dark'],
    'valor desconocido' => ['azul', 'dark'],
]);

it('una cookie sin cifrar escrita a mano no cuenta en el sitio público', function () {
    $html = (string) $this->withUnencryptedCookie(TemaDelAnfitrion::COOKIE, 'claro')->get('/')->assertOk()->getContent();

    expect(temaDeLaEtiquetaHtml($html))->toBe('dark');
});

it('sin preferencia válida la portada conserva literalmente su caché pública, avisa Vary: Cookie y no emite Set-Cookie', function (?string $cookie, bool $cifrada) {
    $prueba = match (true) {
        $cookie === null => $this,
        $cifrada => $this->withCookie(TemaDelAnfitrion::COOKIE, $cookie),
        default => $this->withUnencryptedCookie(TemaDelAnfitrion::COOKIE, $cookie),
    };
    $respuesta = $prueba->get('/')->assertOk();

    // Valor que hoy escribe 'cache.headers:public;max_age=300;s_maxage=300;etag' (bootstrap/app.php:134),
    // con las directivas ordenadas por Symfony (HeaderBag::getCacheControlHeader, ksort).
    expect((string) $respuesta->headers->get('Cache-Control'))->toBe('max-age=300, public, s-maxage=300')
        ->and((string) $respuesta->headers->get('Vary'))->toContain('Cookie')
        ->and($respuesta->headers->get('set-cookie'))->toBeNull();
})->with([
    'sin cookie' => [null, true],
    'valor desconocido' => ['azul', true],
    'cookie sin cifrar escrita a mano' => ['claro', false],
]);

it('con una preferencia de tema válida la respuesta es privada: sin public ni s-maxage, con Vary: Cookie', function (string $ruta, string $preferencia) {
    $respuesta = $this->withCookie(TemaDelAnfitrion::COOKIE, $preferencia)->get($ruta)->assertOk();
    $control = (string) $respuesta->headers->get('Cache-Control');

    expect($control)->toContain('private')
        ->not->toContain('public')
        ->not->toContain('s-maxage')
        ->and((string) $respuesta->headers->get('Vary'))->toContain('Cookie')
        ->and($respuesta->headers->get('set-cookie'))->toBeNull();
})->with([
    'portada' => ['/'],
    'precios' => ['/precios'],
])->with(['sistema', 'claro', 'oscuro']);

it('el grupo sitio descifra cookies después de retirar la de Recordarme y decide la caché por tema antes de cache.headers', function () {
    $grupo = app('router')->getMiddlewareGroups()['sitio'];
    $cacheHeaders = array_search('cache.headers:public;max_age=300;s_maxage=300;etag', $grupo, true);

    expect($grupo)->toContain(EncryptCookies::class)
        ->toContain(CachePrivadaConTema::class)
        ->and($cacheHeaders)->not->toBeFalse()
        ->and(array_search(IgnorarCookieDeRecordar::class, $grupo, true))
        ->toBeLessThan(array_search(EncryptCookies::class, $grupo, true))
        ->and(array_search(EncryptCookies::class, $grupo, true))
        ->toBeLessThan(array_search(CachePrivadaConTema::class, $grupo, true))
        ->and(array_search(CachePrivadaConTema::class, $grupo, true))
        ->toBeLessThan($cacheHeaders);
});
```

### Cambio mínimo

1. Archivo nuevo `app/Http/Middleware/CachePrivadaConTema.php` (`declare(strict_types=1)`, `final class`):
   ```php
   public function handle(Request $request, Closure $next): Response
   {
       $respuesta = $next($request);
       $respuesta->setVary('Cookie', false); // agrega, no reemplaza

       if (TemaDelAnfitrion::preferencia($request) !== null) {
           $respuesta->headers->set('Cache-Control', 'private, max-age=300');
       }

       return $respuesta;
   }
   ```
   (`Symfony\Component\HttpFoundation\Response`, `Illuminate\Http\Request`, `Closure`). Docblock: el HTML del sitio
   depende de `hf-tema`; `Vary: Cookie` es solo defensa en profundidad porque una caché compartida (Cloudflare) puede
   ignorarlo; por eso con preferencia válida la respuesta es privada; sin ella el HTML es el de omisión y sigue
   público. Explicar que va dentro de `EncryptCookies` y fuera de `cache.headers` (corre después que él al volver).
2. `bootstrap/app.php:127-135`, grupo `sitio`, nuevo orden (solo se agregan dos entradas):
   `SinCacheCompartidaConCookies`, `IgnorarCookieDeRecordar`, `EncryptCookies::class`, `NoncePorPeticion`,
   `AddCspHeaders`, `CabecerasDeEndurecimiento`, `AddQueuedCookiesToResponse`, `CachePrivadaConTema::class`,
   `'cache.headers:public;max_age=300;s_maxage=300;etag'` (sin cambiar sus parámetros).
   `use Illuminate\Cookie\Middleware\EncryptCookies;` y `use App\Http\Middleware\CachePrivadaConTema;`. Ampliar el
   comentario de `:106-126` con dos frases: por qué el grupo descifra cookies (la de tema) y por qué una preferencia
   válida vuelve privada la respuesta (con `Vary: Cookie` solo como defensa en profundidad).
3. NO agregar `hf-tema` a ninguna excepción de `EncryptCookies`. No tocar el grupo `web` ni `api.publica`, ni
   `SinCacheCompartidaConCookies`, ni `tests/Feature/Sitio/CacheDeLaPortadaTest.php`.

### Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 2 --rojo '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/TemaEnElSitioPublicoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 2 '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema tests/Feature/Sitio tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/SinCabecerasArtesanalesTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 2 './vendor/bin/pint --test'
```

Commit: `git commit --only -m "…" -- app/Http/Middleware/CachePrivadaConTema.php bootstrap/app.php tests/Feature/Tema/TemaEnElSitioPublicoTest.php`

## Tarea 3: la ruta POST que guarda la preferencia (contrato del kit)

### Test de aceptación (archivo nuevo `tests/Feature/Tema/GuardarTemaTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Support\Tema\TemaDelAnfitrion;
use Illuminate\Cookie\Middleware\EncryptCookies;
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Session\Middleware\StartSession;
use Illuminate\Testing\TestResponse;
use Symfony\Component\HttpFoundation\Cookie;

/*
 * Contrato del kit (selector-tema.blade.php:21-28): POST con CSRF y throttle, valida `hf-tema` en
 * {sistema, claro, oscuro}, guarda la cookie con cookie()->forever() —cifrada, la escribe el servidor— y responde
 * noContent() a JSON o back() al resto. La cookie no lleva datos personales: solo una de tres palabras.
 */

function cookieDeTemaEn(TestResponse $respuesta): ?Cookie
{
    foreach ($respuesta->headers->getCookies() as $cookie) {
        if ($cookie->getName() === TemaDelAnfitrion::COOKIE) {
            return $cookie;
        }
    }

    return null;
}

/** En pruebas PreventRequestForgery se salta solo (runningUnitTests()); esta subclase lo deja actuar como en producción. */
function conCsrfDeVerdad(): void
{
    app()->instance(PreventRequestForgery::class, new class(app(), app('encrypter')) extends PreventRequestForgery
    {
        protected function runningUnitTests(): bool
        {
            return false;
        }
    });
}

it('la ruta existe con su nombre, solo por POST, en el grupo web y con su limitador', function () {
    $ruta = app('router')->getRoutes()->getByName('tema.guardar');

    expect($ruta)->not->toBeNull()
        ->and($ruta->methods())->toBe(['POST'])
        ->and($ruta->uri())->toBe('preferencias/tema')
        // Lo declarado en la acción de la ruta (Route::middleware() sin argumentos), sin expandir grupos.
        ->and($ruta->middleware())->toContain('web')->toContain('throttle:tema');

    // Y lo que de verdad corre: el grupo web expandido a clases (Router::gatherRouteMiddleware). bootstrap/app.php
    // no reemplaza la clase de CSRF, así que es la del grupo web por omisión de Laravel 13
    // (vendor/laravel/framework/src/Illuminate/Foundation/Configuration/Middleware.php:547-555).
    expect(app('router')->gatherRouteMiddleware($ruta))
        ->toContain(EncryptCookies::class)
        ->toContain(StartSession::class)
        ->toContain(PreventRequestForgery::class);
});

it('guarda cada preferencia válida y responde 204 a quien pide JSON', function (string $valor) {
    $this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => $valor])
        ->assertNoContent()
        ->assertCookie(TemaDelAnfitrion::COOKIE, $valor);
})->with(['sistema', 'claro', 'oscuro']);

it('sin JSON guarda y vuelve a la página de donde vino', function () {
    $this->from('/precios')
        ->post(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])
        ->assertRedirect('/precios')
        ->assertCookie(TemaDelAnfitrion::COOKIE, 'claro');
});

it('la cookie va cifrada: el valor crudo no deja leer la preferencia', function () {
    $cookie = cookieDeTemaEn($this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'oscuro'])->assertNoContent());

    expect($cookie)->not->toBeNull()
        ->and($cookie?->getValue())->not->toBe('oscuro')
        ->and((string) $cookie?->getValue())->not->toContain('oscuro');
});

it('atributos de la cookie: Lax, ruta raíz, solo HTTP y de larga vida', function () {
    $cookie = cookieDeTemaEn($this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])->assertNoContent());

    expect($cookie)->not->toBeNull()
        ->and($cookie?->getSameSite())->toBe('lax')
        ->and($cookie?->getPath())->toBe('/')
        ->and($cookie?->isHttpOnly())->toBeTrue()
        ->and($cookie?->getExpiresTime())->toBeGreaterThan(now()->addDays(364)->getTimestamp());
});

it('en producción la cookie es Secure', function () {
    app()->detectEnvironment(fn (): string => 'production');

    $cookie = cookieDeTemaEn($this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])->assertNoContent());

    expect($cookie?->isSecure())->toBeTrue();
});

it('rechaza todo lo que no sea sistema, claro u oscuro y no escribe la cookie', function (mixed $valor) {
    $respuesta = $this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => $valor])
        ->assertUnprocessable()
        ->assertJsonValidationErrors([TemaDelAnfitrion::COOKIE]);

    expect(cookieDeTemaEn($respuesta))->toBeNull();
})->with([
    'dark en inglés' => ['dark'],
    'light en inglés' => ['light'],
    'system en inglés' => ['system'],
    'auto' => ['auto'],
    'mayúsculas' => ['CLARO'],
    'vacío' => [''],
    'intento de inyección' => ['claro" onload="x'],
    'arreglo' => [['claro']],
    'número' => [1],
]);

it('sin el campo también se rechaza', function () {
    $respuesta = $this->postJson(route('tema.guardar'), [])->assertUnprocessable()->assertJsonValidationErrors([TemaDelAnfitrion::COOKIE]);

    expect(cookieDeTemaEn($respuesta))->toBeNull();
});

it('sin JSON un valor inválido vuelve atrás con el error y sin cookie', function () {
    $respuesta = $this->from('/precios')
        ->post(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'azul'])
        ->assertRedirect('/precios')
        ->assertSessionHasErrors(TemaDelAnfitrion::COOKIE);

    expect(cookieDeTemaEn($respuesta))->toBeNull();
});

it('sin testigo CSRF ni origen propio responde 419 y no escribe nada', function () {
    conCsrfDeVerdad();

    $respuesta = $this->post(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])->assertStatus(419);

    expect(cookieDeTemaEn($respuesta))->toBeNull();
});

it('un formulario de otro sitio (Sec-Fetch-Site: cross-site) sin testigo también recibe 419', function () {
    conCsrfDeVerdad();

    $respuesta = $this->withHeader('Sec-Fetch-Site', 'cross-site')
        ->post(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])
        ->assertStatus(419);

    expect(cookieDeTemaEn($respuesta))->toBeNull();
});

it('con el testigo de la sesión pasa', function () {
    conCsrfDeVerdad();

    $this->withSession(['_token' => 'testigo-de-prueba'])
        ->postJson(route('tema.guardar'), ['_token' => 'testigo-de-prueba', TemaDelAnfitrion::COOKIE => 'claro'])
        ->assertNoContent()
        ->assertCookie(TemaDelAnfitrion::COOKIE, 'claro');
});

it('desde el mismo origen (Sec-Fetch-Site: same-origin) pasa sin testigo: así guarda la portada cacheada, que no tiene sesión', function () {
    conCsrfDeVerdad();

    $this->withHeader('Sec-Fetch-Site', 'same-origin')
        ->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'oscuro'])
        ->assertNoContent()
        ->assertCookie(TemaDelAnfitrion::COOKIE, 'oscuro');
});

it('el limitador corta la ráfaga: 30 por minuto por conexión, la 31 recibe 429', function () {
    foreach (range(1, 30) as $intento) {
        $this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])->assertNoContent();
    }

    $this->postJson(route('tema.guardar'), [TemaDelAnfitrion::COOKIE => 'claro'])->assertStatus(429);
});
```

### Cambio mínimo

1. Archivo nuevo `app/Http/Controllers/Preferencias/GuardarTemaController.php` (`declare(strict_types=1)`,
   `final class`, invocable, docblock con el contrato del kit):
   ```php
   public function __invoke(Request $peticion): Response|RedirectResponse
   {
       $datos = $peticion->validate([
           TemaDelAnfitrion::COOKIE => ['required', 'string', Rule::in(TemaDelAnfitrion::PREFERENCIAS)],
       ]);

       $cookie = Cookie::forever(
           TemaDelAnfitrion::COOKIE,
           (string) $datos[TemaDelAnfitrion::COOKIE],
           path: '/',
           secure: app()->isProduction() ? true : null,
           httpOnly: true,
           sameSite: 'lax',
       );

       return $peticion->expectsJson()
           ? response()->noContent()->withCookie($cookie)
           : back()->withCookie($cookie);
   }
   ```
   (`Illuminate\Support\Facades\Cookie`, `Illuminate\Validation\Rule`, `Illuminate\Http\Response`,
   `Illuminate\Http\RedirectResponse`). Nada de `encryptCookies(except:)`: la cookie sale cifrada por el `web`.
2. `routes/web.php`: importar el controlador junto a los `use` de `:3-18` y, fuera del grupo `guest` de `:109`, con
   un bloque de comentario corto al estilo del archivo (qué guarda, por qué POST+CSRF+throttle, que la portada sin
   sesión guarda por `Sec-Fetch-Site: same-origin`):
   `Route::post('/preferencias/tema', GuardarTemaController::class)->middleware('throttle:tema')->name('tema.guardar');`
3. `app/Providers/AppServiceProvider.php`, junto al limitador `contacto` (`:507-508`), con comentario de una línea:
   `RateLimiter::for('tema', fn (Request $request): Limit => Limit::perMinute(30)->by('tema:'.LlaveDeConexion::de($request->ip())));`

### Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 3 --rojo '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/GuardarTemaTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 3 '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 3 './vendor/bin/pint --test'
```

Commit: `git commit --only -m "…" -- app/Http/Controllers/Preferencias/GuardarTemaController.php routes/web.php app/Providers/AppServiceProvider.php tests/Feature/Tema/GuardarTemaTest.php`

## Tarea 4: instalar el kit (BLOQUEADA hasta que hefesto-laravel-ui publique v0.3.0)

**Condición de arranque:** solo cuando `hefesto-laravel-ui` publique la etiqueta `v0.3.0` (confirmado: sale de
`kit-linea-original`) y esa versión traiga (a) el mapa `sistema`→`data-hf-theme="system"` en el selector, (b) oscuro
como tokens de `:root` (omisión) y de `[data-hf-theme="dark"]`, y (c) un bloque `@media (prefers-color-scheme: light)`
donde `[data-hf-theme="system"]` toma los tokens claros (crema) de `[data-hf-theme="light"]`. Si al construir la etiqueta no existe, composer no la resuelve o pide credenciales, NO se
busca rodeo: se escribe `bloqueo.md` con la salida exacta de composer y la tarea queda pendiente (las tareas 1 a 3
siguen válidas sin el kit).

### Test de aceptación (archivo nuevo `tests/Feature/Tema/KitDelTemaInstaladoTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Support\Tema\TemaDelAnfitrion;

/*
 * Lo que el anfitrión espera de hefesto/laravel-ui v0.3.0 (rama kit-linea-original): el selector con el contrato
 * `hf-tema`, «sistema» aplicado como data-hf-theme="system" (decisión de César), oscuro por omisión y la hoja que
 * resuelve «system» con prefers-color-scheme. Si la versión instalada no lo trae, el kit no está listo y esta tarea
 * no se cierra. Las pruebas de la hoja son estáticas sobre el CSS instalado en vendor: comparan tokens concretos
 * (--hf-bg y --hf-accent) entre bloques, no solo que un selector exista.
 */

/** La hoja del kit instalada, sin comentarios (un comentario puede traer llaves). */
function cssDelKitInstalado(): string
{
    $css = (string) file_get_contents(base_path('vendor/hefesto/laravel-ui/resources/css/hefesto-ui.css'));

    return (string) preg_replace('#/\*.*?\*/#s', '', $css);
}

/** Lo que hay entre la llave que abre en $abre y la que la cierra. */
function cuerpoEntreLlaves(string $css, int $abre): string
{
    $nivel = 0;

    for ($i = $abre, $largo = strlen($css); $i < $largo; $i++) {
        if ($css[$i] === '{') {
            $nivel++;
        } elseif ($css[$i] === '}' && --$nivel === 0) {
            return substr($css, $abre + 1, $i - $abre - 1);
        }
    }

    return '';
}

/** @return list<array{0: string, 1: string}> Reglas de primer nivel: [preludio, cuerpo]. */
function reglasCssDePrimerNivel(string $css): array
{
    $reglas = [];
    $desde = 0;

    while (($abre = strpos($css, '{', $desde)) !== false) {
        $preludio = trim((string) preg_replace('/^.*;/s', '', substr($css, $desde, $abre - $desde)));
        $cuerpo = cuerpoEntreLlaves($css, $abre);
        $reglas[] = [$preludio, $cuerpo];
        $desde = $abre + strlen($cuerpo) + 2;
    }

    return $reglas;
}

/** @param list<array{0: string, 1: string}> $reglas */
function cuerpoDelMediaClaro(array $reglas): string
{
    foreach ($reglas as [$preludio, $cuerpo]) {
        if (preg_match('/^@media\b.*prefers-color-scheme:\s*light/s', $preludio) === 1) {
            return $cuerpo;
        }
    }

    return '';
}

/**
 * Tokens --hf-* de las reglas cuya lista de selectores incluye el de ese tema (null = la raíz sola).
 *
 * @param  list<array{0: string, 1: string}>  $reglas
 * @return array<string, string>
 */
function tokensHfDe(array $reglas, ?string $tema): array
{
    $patron = $tema === null
        ? '/^(?::root|html)$/'
        : '/^(?::root|html)?\[data-hf-theme="?'.$tema.'"?\]$/';
    $tokens = [];

    foreach ($reglas as [$preludio, $cuerpo]) {
        $selectores = array_map('trim', explode(',', $preludio));

        if (preg_grep($patron, $selectores) === []) {
            continue;
        }

        preg_match_all('/(--hf-[a-z0-9-]+)\s*:\s*([^;]+);/i', $cuerpo, $declaraciones, PREG_SET_ORDER);

        foreach ($declaraciones as $declaracion) {
            $tokens[$declaracion[1]] = strtolower(trim($declaracion[2]));
        }
    }

    return $tokens;
}

it('el kit instalado trae el selector con el campo hf-tema y apunta a la ruta del anfitrión', function () {
    $html = (string) $this->blade(
        '<x-hefesto::selector-tema :action="$accion" value="oscuro" />',
        ['accion' => route('tema.guardar')],
    );

    expect($html)->toContain('name="'.TemaDelAnfitrion::COOKIE.'"')
        ->toContain('value="oscuro"')
        ->toContain('action="'.route('tema.guardar').'"');
});

it('el selector del kit aplica «sistema» como data-hf-theme="system" y no quita el atributo', function () {
    $fuente = (string) file_get_contents(base_path('vendor/hefesto/laravel-ui/resources/views/components/selector-tema.blade.php'));

    expect($fuente)->toContain("setAttribute('data-hf-theme', 'system')")
        ->not->toContain("removeAttribute('data-hf-theme')");
});

it('con el sistema operativo en claro, data-hf-theme="system" toma los tokens claros (crema) del kit', function () {
    $reglas = reglasCssDePrimerNivel(cssDelKitInstalado());
    $claro = tokensHfDe($reglas, 'light');
    $sistemaEnClaro = tokensHfDe(reglasCssDePrimerNivel(cuerpoDelMediaClaro($reglas)), 'system');

    foreach (['--hf-bg', '--hf-accent'] as $token) {
        expect($claro)->toHaveKey($token)
            ->and($sistemaEnClaro)->toHaveKey($token)
            ->and($sistemaEnClaro[$token])->toBe($claro[$token]);
    }
});

it('oscuro es el tema por omisión y el de data-hf-theme="dark", y no es el claro', function () {
    $reglas = reglasCssDePrimerNivel(cssDelKitInstalado());
    $omision = tokensHfDe($reglas, null);
    $oscuro = array_merge($omision, tokensHfDe($reglas, 'dark'));
    $claro = tokensHfDe($reglas, 'light');

    foreach (['--hf-bg', '--hf-accent'] as $token) {
        expect($omision)->toHaveKey($token)
            ->and($claro)->toHaveKey($token)
            ->and($oscuro[$token])->toBe($omision[$token])
            ->and($omision[$token])->not->toBe($claro[$token]);
    }
});

it('el sistema operativo en claro no cambia la raíz ni el oscuro explícito: solo afecta a «system»', function () {
    $dentroDelMediaClaro = reglasCssDePrimerNivel(cuerpoDelMediaClaro(reglasCssDePrimerNivel(cssDelKitInstalado())));

    expect(tokensHfDe($dentroDelMediaClaro, null))->not->toHaveKey('--hf-bg')
        ->and(tokensHfDe($dentroDelMediaClaro, 'dark'))->not->toHaveKey('--hf-bg');
});
```

### Cambio mínimo

1. `composer.json`: agregar `repositories` con `hefesto-shared` y `hefesto-ui` copiados del patrón de
   `/home/cesar/Dev/personal/hefesto-cotizador/composer.json:98-108` (tipo `vcs`, `no-api: true`; sin
   `hefesto-candados`).
2. `~/bin/carga-segura portal-tema-composer -- composer require "hefesto/laravel-ui:^0.3.0" --no-interaction`
   (actualiza `composer.json` y `composer.lock`; no correr `composer update` general). Sin leer ni exportar tokens:
   si falta autenticación, `bloqueo.md`.
3. No cargar la hoja del kit en ninguna vista ni poner `<x-hefesto::selector-tema>` en ninguna pantalla: eso cambia
   lo que se ve y es el carril siguiente, con parada ante César.

### Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 4 --rojo '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema/KitDelTemaInstaladoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 4 '~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion 4 '~/bin/carga-segura portal-tema-composer -- composer validate --no-check-publish'
```

Commit: `git commit --only -m "…" -- composer.json composer.lock tests/Feature/Tema/KitDelTemaInstaladoTest.php`

## Verificación final

Por `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tema-anfitrion final '<comando>'`:
- `~/bin/carga-segura portal-tema-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-tema-pest -- ~/.local/state/portal-tema/pest.sh tests/Feature/Tema tests/Feature/Sitio tests/Feature/Consola tests/Feature/Contacto tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/SinCabecerasArtesanalesTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.
- Sin cambios de JS/TS en este carril: no aplica `tsc --noEmit`. Si la Tarea 4 sigue bloqueada, la verificación
  final se corre igual sobre las tareas 1 a 3 y `bloqueo.md` deja constancia de la 4.

## Pasos que dependen de César

- Este carril no agrega ningún control visible ni cambia lo que se ve: `data-hf-theme` no lo lee ningún CSS del
  portal todavía y los conmutadores actuales (sitio y consola, por localStorage y `data-tema`) siguen igual. No hay
  parada visual dentro de este carril.
- Parada obligatoria antes de `main` en el carril siguiente: cargar la hoja del kit en el sitio/consola, poner
  `<x-hefesto::selector-tema>` en una pantalla pública o reconectar los conmutadores existentes a la cookie. Eso sí
  cambia lo que se ve (el visitante sin elección pasa de «sigue al sistema» a oscuro) y requiere mostrárselo a César.
- Decidir qué conmutador sobrevive en el sitio público: el actual (Claro/Oscuro/Sistema por localStorage, sin
  Alpine) o el del kit (cookie, con Alpine; sin Alpine es un formulario con «Guardar»). Dos verdades en la misma
  página se pisan.

## Fuera de alcance

- Cargar `hefesto-ui.css` en cualquier vista, retirar `data-tema`, `sitio-tema.js`, `consola/lib/tema.ts` o el guion
  con nonce de `consola.blade.php:61-63`, y migrar los conmutadores existentes a la cookie.
- Panel Filament: no usa el kit y por contrato del kit no lleva el selector; su `->defaultThemeMode(ThemeMode::Light)`
  (`AdminPanelProvider.php:103`) y sus colores hex (`:104-110`) quedan como están (si César quiere el panel en oscuro
  por omisión, es otra decisión).
- Colores hex ya escritos en `resources/views/layouts/app.blade.php:12-13`: deuda previa, no la introduce este carril.
- Props de Inertia con el tema y conmutador React: la consola y la app reciben el atributo desde la vista raíz.
- Vista previa de maquetas (`resources/views/maquetas/**`, host aislado) y correos.
- Que una caché del navegador muestre hasta 300 s el tema anterior tras guardar sin JavaScript (redirect a una página
  ya cacheada por `max_age=300`): el camino con Alpine del kit aplica al instante; se acepta y se revisa en el carril
  visual.
- Cualquier cambio en `hefesto-laravel-ui` (el mapa `sistema`→`system` y el bloque CSS los hace dev-2c).
- Prueba en navegador de que `system` sigue a `prefers-color-scheme` (emulando claro y oscuro): las pruebas de la
  Tarea 4 son estáticas sobre el CSS instalado. Queda como comprobación del carril visual, con César.
- Garantías de una CDN concreta (Cloudflare u otra): el diseño no depende de que respete `Vary: Cookie`; lo que
  aísla es el `Cache-Control: private` con preferencia válida.

## Crítica externa del plan

Criticado por Copilot (copilot-worker, cuenta personal) el 1-dic: 5 objeciones, incorporadas (caché privada con cookie de tema en vez de confiar en Vary: Cookie; aserciones de middleware concretas; sin ETag; CSS con tokens; versión ^0.3.0). Sellado con ARQ_CRITICA_PLAN=0: la crítica de la skill (DeepSeek) no tiene saldo.

PLAN_LISTO
