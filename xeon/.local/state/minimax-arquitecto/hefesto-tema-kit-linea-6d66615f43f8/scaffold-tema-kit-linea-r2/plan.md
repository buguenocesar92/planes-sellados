# Plan sellado — scaffold-tema-kit-linea-r2 (hefesto-scaffold, Hefesto)

## Por qué existe r2
- `scaffold-tema-kit-linea` quedó construido (sonnet, 2-dic 03:50): T1 `72ddadd7`, T2 `c69089b9`, T3 `693bc444`,
  T4 `99f86d50`. Dos comandos de verificación del plan sellado estaban rotos y dejaron en su `verificacion.txt` pares
  (tarea, cmd) cuyo último rojo=0 salió distinto de 0, algo que la compuerta rechaza para siempre:
  (a) en T3, `grep -q throttle` sobre `route:list` no casa, porque imprime `ThrottleRequests`; se corrige a `grep -qi throttle`;
  (b) en el final, `! grep -n 'CARGA_MAX' verificacion.txt` se encuentra a sí mismo en las líneas de inicio y fin que
  escribe verificar.sh; se corrige a `! grep -v '^### VERIFICAR' <W>/verificacion.txt | grep -n CARGA_MAX`.
- El `verificacion.txt` viejo no se edita. El plan es el mismo; solo cambian esos dos comandos y el slug de los
  `verificar.sh`.
- **Base declarada:** `43214143` (el commit del plan original, inicio del trabajo por revisar). Se selló con
  `checkout --detach 43214143` y luego se volvió a la rama. El diff que se revisa es `43214143..HEAD`.

Worktree: `~/ai-worktrees/hefesto-tema-kit-linea`, rama `feature/tema-kit-linea` desde `origin/develop` (a62d497a).
Objetivo: el tema elegido (`hf-tema`) se aplica en el sitio público cacheado y en las páginas privadas Blade, con el
contrato fijado por dev-2c, sin romper la caché compartida, el ETag ni la CSP estricta.

## Contrato (dev-2c vía dev-8a, 1-dic noche; manda sobre el borrador `~/ai-worktrees/_planes/scaffold-tema-kit-linea/plan-borrador.md`)
- UNA cookie `hf-tema` en todo el sitio: legible por JS (no HttpOnly), sin cifrar (excluida de `EncryptCookies`),
  `SameSite=Lax`, `Secure`, `Path=/`. Sin cookie espejo. Es una preferencia visual sin datos personales.
- Valores `sistema|claro|oscuro`; el host acepta también `system|light|dark` y normaliza. Lista blanca en el servidor
  y en el script. Mapeo al atributo: oscuro/dark → `data-hf-theme="dark"`, claro/light → `"light"`,
  sistema/system → `"system"`. Sin cookie o valor fuera de lista: SIN atributo.
- Páginas con caché compartida (portada, `s-maxage=300`): `<html>` sin atributo; un script inline del host con el
  nonce lee la cookie antes del primer pintado y aplica el mapeo. Nunca interpola el valor de la cookie: solo escribe
  literales del mapeo. Sin `Vary: Cookie`. HTML y ETag idénticos con y sin cookie.
- Páginas NO cacheadas fuera de Filament: el servidor escribe el atributo en `<html>`.
- Filament no se toca (ni `defaultThemeMode`, ni su conmutador, ni sus layouts).

## Diagnóstico (contra origin/develop a62d497a; kit `hefesto/laravel-ui` v0.1.0 en composer.lock)
- `resources/views/components/sitio/layout.blade.php:8`: `<html lang="es">` sin tema; el comentario de :1-5 dice «sin
  JavaScript». Hoy el único `<script>` es el JSON-LD (`components/sitio/seo.blade.php:49`, con `@cspNonce`).
- `app/Support/Csp/PoliticaDelSitio.php` `guiones()`: `script-src 'self'` + nonce. **Riesgo encontrado al planificar:**
  `PortadaController.php:58-61` calcula el ETag SIN el nonce, y desde U3 la portada se revalida (304). En un 304 el
  navegador conserva el cuerpo viejo (nonce viejo) y toma la cabecera CSP nueva (nonce nuevo): un script que dependa
  solo del nonce quedaría bloqueado. Por eso el script del tema lleva el nonce (contrato) **y además** su hash
  `sha256` en `script-src` de la política del sitio: CSP3 permite el script si casa cualquiera de los dos, y el hash
  no cambia entre peticiones. Sin `'unsafe-inline'`.
- `app/Http/Middleware/SinCacheCompartidaConCookies.php`: actúa solo si la RESPUESTA lleva `Set-Cookie`; una cookie
  de tema que llega en la PETICIÓN no la activa. El tema no debe depender de ese middleware.
- `bootstrap/app.php`: no hay `encryptCookies(except: ...)`; Laravel 13 lo expone en
  `Illuminate\Foundation\Configuration\Middleware::encryptCookies(array $except = [])` (estático en `EncryptCookies`,
  así que cubre también el `EncryptCookies` del panel en `AdminPanelProvider.php:217`).
- `resources/views/layouts/app.blade.php:2`: cáscara privada de `/verificar-mfa` (grupo web, no cacheable), sin tema.
- El kit (`selector-tema.blade.php`, contrato del anfitrión) pide una ruta POST con CSRF y throttle que valide y
  guarde la cookie y responda `noContent()` a JSON o vuelva atrás. No existe en el host: sin ella nadie escribe la
  cookie con los atributos del contrato. `back()` usa el `Referer` sin validar host (redirección abierta): se vuelve
  atrás solo si el `Referer` es del propio `app.url`; si no, a `sitio.portada` (existe: `routes/sitio.php:30`).
- `tests/Feature/Sitio/PortadaTest.php:41-54` exige que el único `<script>` sea JSON-LD: se actualiza para admitir
  exactamente el script del tema (y nada más).
- Dependencia visual: «sin atributo = oscuro» lo da la paleta `kit-linea-original` (no publicada). Con el kit v0.1.0
  sin atributo sigue al sistema operativo. Los tests no dependen de colores; las capturas quedan para la parada de
  pantallas con César. No se agrega selector visual en este slug, así que nada cambia a la vista hasta que un sistema
  ponga `<x-hefesto::selector-tema>`.
- Choque previsto con U3 (`feature/u3-primer-uso`): toca `bootstrap/app.php:103` (cache.headers) y el docblock de
  `PortadaController`. Este plan no cambia esa línea; se resuelve al integrar.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: una función pura de lista blanca y una constante con el script. Un Strategy o un Value Object para
tres valores sería sobreingeniería (regla de conveniencia: patrón solo si hay variación real de comportamiento).

## Reglas del carril
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`; cada verificación con
  `bash $S/verificar.sh scaffold-tema-kit-linea-r2 <N|final> [--rojo] '<comando>'`.
- Lee `anexo-reglas-20261202.md` de esta carpeta: manda sobre todo comando con carga. El constructor NO corre docker,
  ni tests con base de datos (`tests/Feature/**` usa RefreshDatabase sobre MariaDB), ni la suite, ni PHPStan completo.
  Corre solo los tests de `tests/Unit` que nombra cada tarea y `php -l` de cada PHP tocado, siempre con
  `~/bin/carga-segura <nombre> -- <cmd>`. Los tests Feature los verifica el CI del PR (los corre el arquitecto).
- Los tests de aceptación de abajo se copian LITERALES; no se editan para que pasen. Si uno es imposible por la API
  real, `bloqueo.md` con el error literal y se sigue con lo independiente.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Commit por tarea: `git -c core.fsmonitor=false commit --only -- <rutas>`, español, sin atribución a IA. Sin push,
  PR ni merge. Nunca `git stash`. No leer `.env`. No tocar composer.*, package*.json, phpstan.neon, pint.json,
  `.githooks`, vendor, Filament. Prohibido `CARGA_MAX_*`, nice/ionice, docker, inspeccionar procesos ajenos.

## Tarea 1 — Lista blanca del tema y script del sitio (HECHA: `72ddadd7`)
Archivos nuevos: `app/Support/Tema/Tema.php`, `app/Support/Tema/ScriptDelTema.php`, `tests/Unit/TemaTest.php`,
`tests/Unit/ScriptDelTemaTest.php`.

`Tema` (final, `declare(strict_types=1)`):
- `public const COOKIE = 'hf-tema';`
- `public static function atributo(mixed $valor): ?string` → `'dark'|'light'|'system'|null`: solo si `$valor` es
  string; `strtolower(trim($valor))`; mapa `oscuro|dark→dark`, `claro|light→light`, `sistema|system→system`; todo lo
  demás `null`. Nunca devuelve el valor recibido.
- `public static function guardable(mixed $valor): ?string` → `'oscuro'|'claro'|'sistema'|null`, misma lista blanca,
  forma canónica en español.

`ScriptDelTema` (final): `public const CODIGO` con nowdoc EXACTO (una línea, sin salto final):
```
(function(){var m=document.cookie.match(/(?:^|;\s*)hf-tema=([^;]*)/),v=m?m[1].trim().toLowerCase():'',t={sistema:'system',system:'system',claro:'light',light:'light',oscuro:'dark',dark:'dark'};if(Object.prototype.hasOwnProperty.call(t,v)){document.documentElement.setAttribute('data-hf-theme',t[v]);}})();
```
y `public static function hashCsp(): string` → `'sha256-'.base64_encode(hash('sha256', self::CODIGO, true))`.

Test `tests/Unit/TemaTest.php` (literal):
```php
<?php

declare(strict_types=1);

use App\Support\Tema\Tema;

it('mapea los tres valores en español y en inglés al atributo del kit', function (string $entrada, string $esperado) {
    expect(Tema::atributo($entrada))->toBe($esperado);
})->with([
    ['oscuro', 'dark'], ['dark', 'dark'], ['claro', 'light'], ['light', 'light'],
    ['sistema', 'system'], ['system', 'system'], [' Oscuro ', 'dark'], ['CLARO', 'light'],
]);

it('cualquier otro valor queda sin atributo y nunca se refleja', function (mixed $entrada) {
    expect(Tema::atributo($entrada))->toBeNull();
})->with([
    [null], [''], ['"><script>alert(1)</script>'], ['oscuro;x'], ['__proto__'], ['toString'], [['oscuro']], [1],
]);

it('guarda siempre la forma canónica en español', function (string $entrada, ?string $esperado) {
    expect(Tema::guardable($entrada))->toBe($esperado);
})->with([
    ['dark', 'oscuro'], ['light', 'claro'], ['system', 'sistema'], ['oscuro', 'oscuro'], ['otro', null], ['"><b>', null],
]);

it('la cookie se llama hf-tema', function () {
    expect(Tema::COOKIE)->toBe('hf-tema');
});
```

Test `tests/Unit/ScriptDelTemaTest.php` (literal; usa node, que el CI instala):
```php
<?php

declare(strict_types=1);

use App\Support\Tema\ScriptDelTema;
use Symfony\Component\Process\Process;

function aplicarScriptDelTema(string $cookie): mixed
{
    $arnes = 'let a=null;const document={cookie:process.argv[2],documentElement:{setAttribute:(n,v)=>{a=[n,v]}}};'
        .'new Function("document",process.argv[1])(document);process.stdout.write(JSON.stringify(a));';
    $proceso = new Process(['node', '-e', $arnes, ScriptDelTema::CODIGO, $cookie]);
    $proceso->mustRun();

    return json_decode($proceso->getOutput(), true);
}

it('aplica el mapeo de la lista blanca', function (string $cookie, string $esperado) {
    expect(aplicarScriptDelTema($cookie))->toBe(['data-hf-theme', $esperado]);
})->with([
    ['hf-tema=oscuro', 'dark'], ['hf-tema=dark', 'dark'], ['otra=1; hf-tema=Claro', 'light'],
    ['hf-tema=light', 'light'], ['hf-tema=sistema', 'system'], ['hf-tema=system', 'system'],
]);

it('sin cookie o con un valor fuera de lista no toca el html', function (string $cookie) {
    expect(aplicarScriptDelTema($cookie))->toBeNull();
})->with([
    [''], ['otra=1'], ['hf-tema='], ['hf-tema=%22%3E%3Cscript%3E'], ['hf-tema=__proto__'], ['hf-tema=toString'],
    ['xhf-tema=oscuro'],
]);

it('el script nunca escribe en el DOM un valor que no sea un literal del mapeo', function () {
    $codigo = ScriptDelTema::CODIGO;

    expect($codigo)->not->toContain('innerHTML')
        ->and($codigo)->not->toContain('document.write')
        ->and($codigo)->not->toContain('eval(')
        ->and(substr_count($codigo, 'setAttribute('))->toBe(1)
        ->and($codigo)->toContain("setAttribute('data-hf-theme',t[v])")
        ->and($codigo)->toContain('hasOwnProperty.call(t,v)');
});

it('el hash para la CSP es el sha256 del código exacto', function () {
    expect(ScriptDelTema::hashCsp())
        ->toBe('sha256-'.base64_encode(hash('sha256', ScriptDelTema::CODIGO, true)))
        ->and(ScriptDelTema::CODIGO)->not->toContain("\n");
});
```

Rojo: ya registrado en el slug viejo (`scaffold-tema-kit-linea/verificacion.txt`); en r2 no se repite.
Verde: `bash $S/verificar.sh scaffold-tema-kit-linea-r2 1 '~/bin/carga-segura tkl-t1 -- ./vendor/bin/pest tests/Unit/TemaTest.php tests/Unit/ScriptDelTemaTest.php'` → `0 failed`. Commit.

## Tarea 2 — Sitio público: script con nonce + hash en la CSP, HTML y ETag iguales con cualquier cookie (HECHA: `c69089b9`)
Archivos: `resources/views/components/sitio/layout.blade.php`, `app/Support/Csp/PoliticaDelSitio.php`,
`bootstrap/app.php`, `app/Http/Controllers/Sitio/PortadaController.php` (solo docblock/comentario),
`app/Http/Middleware/SinCacheCompartidaConCookies.php` (solo docblock), `tests/Feature/Sitio/PortadaTest.php`
(solo el test de :41-54), `tests/Feature/Sitio/TemaEnLaPortadaTest.php` (nuevo).

Cambios:
- Layout: `<html lang="es">` queda SIN atributo de tema. Justo después de `<meta charset="utf-8">`, una línea:
  `<script @cspNonce>{!! \App\Support\Tema\ScriptDelTema::CODIGO !!}</script>` (sin espacios ni saltos dentro de la
  etiqueta: el hash se calcula sobre el contenido exacto). Ajusta el comentario de :1-5: el único JavaScript es ese
  script de tema, mínimo, sin dependencias, por qué va antes del CSS (evitar el parpadeo) y que no lee nada del
  servidor.
- `PoliticaDelSitio::guiones()`: además de `SELF` y el nonce, `->add(Directive::SCRIPT, ScriptDelTema::hashCsp())`,
  con un comentario del porqué (304 con cuerpo viejo y nonce nuevo; el hash no cambia entre peticiones).
- `bootstrap/app.php`, dentro de `withMiddleware`, junto al `web(prepend: ...)`:
  `$middleware->encryptCookies(except: [Tema::COOKIE]);` con `use App\Support\Tema\Tema;` y un comentario (la lee el
  script del navegador; sin datos personales; el servidor la valida por lista blanca). No toques la línea de
  `cache.headers`.
- Docblock de `PortadaController` (comentario de :50-53 sobre «la portada no tiene scripts ejecutables»): ahora tiene
  uno, el del tema, permitido por hash, por eso un nonce viejo en un 304 sigue siendo inocuo. Sin cambiar código.
- Docblock de `SinCacheCompartidaConCookies`: una línea: la cookie `hf-tema` llega en la petición y no la activa; el
  tema nunca se escribe en el HTML cacheable.
- `PortadaTest.php` test «no lleva Livewire, Alpine ni ningún script ejecutable»: renombrar a «no lleva Livewire ni
  Alpine; el único script ejecutable es el del tema» y reemplazar el bucle por: cada `<script ...>` es JSON-LD, o su
  contenido es exactamente `ScriptDelTema::CODIGO`; y hay exactamente uno de estos últimos. Mantener las tres
  aserciones `not->toContain` de arriba.

Test nuevo `tests/Feature/Sitio/TemaEnLaPortadaTest.php` (literal):
```php
<?php

use App\Support\Tema\ScriptDelTema;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * La portada se cachea en proxies: el tema no puede viajar en su HTML. Lo
 * aplica en el navegador el script del tema, permitido por nonce y por hash.
 */
uses(RefreshDatabase::class);

function sinNonce(string $html, string $csp): string
{
    preg_match("/'nonce-([^']+)'/", $csp, $m);

    return str_replace($m[1], '', $html);
}

it('el html y el etag son los mismos con cualquier cookie de tema', function () {
    $base = $this->get('/');
    $htmlBase = sinNonce($base->getContent(), (string) $base->headers->get('Content-Security-Policy'));
    expect((string) $base->headers->get('ETag'))->not->toBe('');

    foreach (['oscuro', 'claro', 'sistema', 'dark', '', '"><script>alert(1)</script>', 'oscuro;x'] as $valor) {
        $r = $this->withUnencryptedCookie('hf-tema', $valor)->get('/');

        expect(sinNonce($r->getContent(), (string) $r->headers->get('Content-Security-Policy')))->toBe($htmlBase)
            ->and($r->headers->get('ETag'))->toBe($base->headers->get('ETag'))
            ->and($r->getContent())->not->toContain('<script>alert(1)')
            ->and($r->getContent())->not->toContain('data-hf-theme=');
    }
});

it('sigue siendo cacheable en proxies y no varía por cookie', function () {
    $r = $this->withUnencryptedCookie('hf-tema', 'claro')->get('/');

    expect((string) $r->headers->get('Cache-Control'))->toContain('public')
        ->and((string) $r->headers->get('Cache-Control'))->toContain('s-maxage=300')
        ->and(strtolower((string) $r->headers->get('Vary')))->not->toContain('cookie')
        ->and($r->headers->get('set-cookie'))->toBeNull();
});

it('el script del tema lleva el nonce de la petición y su hash está en la CSP', function () {
    $r = $this->get('/');
    $csp = (string) $r->headers->get('Content-Security-Policy');
    preg_match("/'nonce-([^']+)'/", $csp, $m);

    expect($r->getContent())->toContain('<script nonce="'.$m[1].'">'.ScriptDelTema::CODIGO.'</script>')
        ->and($csp)->toContain("'".ScriptDelTema::hashCsp()."'");

    preg_match('/(?:^|;)\s*script-src([^;]*)/', $csp, $directiva);
    expect($directiva[1] ?? '')->not->toBe('')
        ->and($directiva[1])->toContain("'".ScriptDelTema::hashCsp()."'")
        ->and($directiva[1])->not->toContain("'unsafe-inline'")
        ->and($directiva[1])->not->toContain("'unsafe-eval'");
});

it('en un 304 el cuerpo guardado sigue autorizado por el hash aunque cambie el nonce', function () {
    $primera = $this->get('/');
    preg_match("/'nonce-([^']+)'/", (string) $primera->headers->get('Content-Security-Policy'), $viejo);

    $revalida = $this->get('/', ['If-None-Match' => (string) $primera->headers->get('ETag')]);
    $csp = (string) $revalida->headers->get('Content-Security-Policy');
    preg_match("/'nonce-([^']+)'/", $csp, $nuevo);

    $revalida->assertStatus(304);
    expect($nuevo[1])->not->toBe($viejo[1])
        ->and($csp)->toContain("'".ScriptDelTema::hashCsp()."'")
        ->and($primera->getContent())->toContain('>'.ScriptDelTema::CODIGO.'</script>');
});

it('el script del tema va en el head antes de la hoja de estilos', function () {
    $html = $this->get('/')->getContent();

    expect(strpos($html, ScriptDelTema::CODIGO))->toBeLessThan(strpos($html, 'stylesheet'))
        ->and(strpos($html, ScriptDelTema::CODIGO))->toBeLessThan(strpos($html, '</head>'));
});
```

Verificación del constructor: `bash $S/verificar.sh scaffold-tema-kit-linea-r2 2 '~/bin/carga-segura tkl-t2 -- bash -c "for f in resources/views/components/sitio/layout.blade.php; do grep -q ScriptDelTema::CODIGO \$f || exit 1; done; for f in app/Support/Csp/PoliticaDelSitio.php bootstrap/app.php app/Http/Controllers/Sitio/PortadaController.php app/Http/Middleware/SinCacheCompartidaConCookies.php tests/Feature/Sitio/PortadaTest.php tests/Feature/Sitio/TemaEnLaPortadaTest.php; do php -l \$f || exit 1; done"'` → 0. Commit.
[ARQUITECTO] Los Feature `tests/Feature/Sitio` corren en el CI del PR.

## Tarea 3 — Guardar la cookie (ruta del anfitrión) y tema en la cáscara privada (HECHA: `693bc444`)
Archivos: `app/Http/Controllers/GuardarTemaController.php` (nuevo, invocable), `routes/web.php`,
`resources/views/layouts/app.blade.php`, `tests/Feature/TemaGuardadoTest.php` (nuevo).

- Ruta en `routes/web.php` (grupo web: sesión + CSRF): `Route::post('/tema', GuardarTemaController::class)
  ->middleware('throttle:30,1')->name('tema.guardar');`.
- Controlador: valida `hf-tema` con `Tema::guardable()`; si es `null`, `abort(422)` (sin reflejar el valor). Con un
  valor válido adjunta `cookie()->forever(Tema::COOKIE, $canonico, '/', null, true, false, false, 'lax')`
  (path `/`, secure, NO httpOnly, sin raw, SameSite lax). Respuesta: `noContent()` si `$request->expectsJson()`;
  si no, redirige al `Referer` solo cuando empieza por `rtrim(config('app.url'), '/').'/'` o es igual a
  `config('app.url')`; en cualquier otro caso a `route('sitio.portada')`.
- `layouts/app.blade.php:2`: `<html lang="es"@if ($tema = \App\Support\Tema\Tema::atributo(request()->cookie(\App\Support\Tema\Tema::COOKIE))) data-hf-theme="{{ $tema }}"@endif>`.

Test `tests/Feature/TemaGuardadoTest.php` (literal):
```php
<?php

use App\Support\Tema\Tema;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Symfony\Component\HttpFoundation\Cookie;

uses(RefreshDatabase::class);

function cookieDelTema($respuesta): ?Cookie
{
    foreach ($respuesta->headers->getCookies() as $cookie) {
        if ($cookie->getName() === 'hf-tema') {
            return $cookie;
        }
    }

    return null;
}

it('guarda la forma canónica con los atributos del contrato y sin cifrar', function (string $enviado, string $guardado) {
    $r = $this->postJson(route('tema.guardar'), ['hf-tema' => $enviado])->assertNoContent();
    $c = cookieDelTema($r);

    expect($c)->not->toBeNull()
        ->and($c->getValue())->toBe($guardado)
        ->and($c->getPath())->toBe('/')
        ->and($c->isSecure())->toBeTrue()
        ->and($c->isHttpOnly())->toBeFalse()
        ->and($c->getSameSite())->toBe('lax')
        ->and($c->getExpiresTime())->toBeGreaterThan(time() + 365 * 24 * 3600);
})->with([['oscuro', 'oscuro'], ['claro', 'claro'], ['sistema', 'sistema'], ['dark', 'oscuro'], ['light', 'claro'], ['system', 'sistema']]);

it('rechaza un valor fuera de lista sin reflejarlo ni escribir cookie', function (mixed $valor) {
    $r = $this->postJson(route('tema.guardar'), ['hf-tema' => $valor]);

    $r->assertStatus(422);
    expect(cookieDelTema($r))->toBeNull();
    if (is_string($valor) && $valor !== '') {
        expect($r->getContent())->not->toContain($valor)
            ->and($r->getContent())->not->toContain(e($valor))
            ->and($r->getContent())->not->toContain(json_encode($valor));
    }
})->with([['"><script>alert(1)</script>'], ['oscuro;x'], [''], [['oscuro']], [null], [1]]);

it('el middleware resuelto de la ruta incluye la verificación CSRF', function () {
    // En los tests Laravel salta la comprobación CSRF (runningUnitTests): se fija
    // el middleware RESUELTO de la ruta, que es el que corre en producción.
    $ruta = collect(app('router')->getRoutes())->first(fn ($r) => $r->getName() === 'tema.guardar');
    $resuelto = app('router')->gatherRouteMiddleware($ruta);

    // Laravel 13 arma el grupo «web» con PreventRequestForgery (Configuration\Middleware.php:11);
    // ValidateCsrfToken/VerifyCsrfToken quedan como alias. Se acepta la clase o una subclase.
    $tieneCsrf = collect($resuelto)->contains(fn ($m) => is_string($m)
        && is_a(explode(':', $m)[0], \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class, true));

    expect($tieneCsrf)->toBeTrue()
        ->and($ruta->methods())->toBe(['POST']);
});

it('sin JS vuelve a la página del propio sitio y nunca a un host ajeno', function () {
    $this->post(route('tema.guardar'), ['hf-tema' => 'claro'], ['Referer' => config('app.url').'/precios'])
        ->assertRedirect(config('app.url').'/precios');
    $this->post(route('tema.guardar'), ['hf-tema' => 'claro'], ['Referer' => 'https://malo.example/x'])
        ->assertRedirect(route('sitio.portada'));
    $this->post(route('tema.guardar'), ['hf-tema' => 'claro'], ['Referer' => config('app.url').'.malo.example/x'])
        ->assertRedirect(route('sitio.portada'));
});

it('la petición 31 del mismo minuto responde 429', function () {
    for ($i = 0; $i < 30; $i++) {
        $this->postJson(route('tema.guardar'), ['hf-tema' => 'claro'])->assertNoContent();
    }

    $this->postJson(route('tema.guardar'), ['hf-tema' => 'claro'])->assertStatus(429);
});

it('la cáscara privada aplica el tema de la cookie', function (string $cookie, ?string $atributo) {
    \Illuminate\Support\Facades\Route::middleware('web')->get('/__tema-cascara-prueba', fn () => view('layouts.app', ['slot' => '']));

    $html = $this->withUnencryptedCookie(Tema::COOKIE, $cookie)->get('/__tema-cascara-prueba')->getContent();

    if ($atributo === null) {
        expect($html)->not->toContain('data-hf-theme=');
    } else {
        expect($html)->toContain('<html lang="es" data-hf-theme="'.$atributo.'">');
    }
    expect($html)->not->toContain('<script>alert(1)');
})->with([
    ['oscuro', 'dark'], ['claro', 'light'], ['sistema', 'system'], ['light', 'light'],
    ['"><script>alert(1)</script>', null], ['oscuro;x', null], ['', null],
]);
```

Verificación del constructor: `bash $S/verificar.sh scaffold-tema-kit-linea-r2 3 '~/bin/carga-segura tkl-t3 -- bash -c "for f in app/Http/Controllers/GuardarTemaController.php routes/web.php tests/Feature/TemaGuardadoTest.php; do php -l \$f || exit 1; done && php artisan route:list --name=tema.guardar --json | grep -qi throttle"'` → 0. Commit.
[ARQUITECTO] `tests/Feature/TemaGuardadoTest.php` corre en el CI del PR.

## Tarea 4 — Regla escrita (HECHA: `99f86d50`)
Archivos: `.ai/rules/sitio-publico.md`.
Agrega una sección «Tema» de 5 a 8 líneas: la cookie `hf-tema` (atributos y lista blanca), «el tema nunca en HTML
cacheable», el script con nonce + hash y por qué, el mapeo, y que el panel Filament usa su conmutador propio.

Verificación: `bash $S/verificar.sh scaffold-tema-kit-linea-r2 4 'grep -q "hf-tema" .ai/rules/sitio-publico.md && grep -qi "nunca en HTML cacheable" .ai/rules/sitio-publico.md'` → 0. Commit.

## Verificación final
`bash $S/verificar.sh scaffold-tema-kit-linea-r2 final '<cmd>'`, cada uno por separado:
1. `~/bin/carga-segura tkl-unit -- ./vendor/bin/pest tests/Unit/TemaTest.php tests/Unit/ScriptDelTemaTest.php` → 0 failed.
2. `~/bin/carga-segura tkl-fuzzer -- red-team-fuzzer .` → 0.
3. `~/bin/carga-segura tkl-upd -- universal-pattern-detector --with-semgrep .` → 0.
4. `! grep -v '^### VERIFICAR' .superpowers/minimax/scaffold-tema-kit-linea-r2/verificacion.txt | grep -n CARGA_MAX` → 0.
5. [ARQUITECTO] tras push único y PR P a develop, con `GH_TOKEN="$(gh auth token --user buguenocesar92)"` en línea
   delante de `bash`: `bash $S/verificar.sh scaffold-tema-kit-linea-r2 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   (Pest con MariaDB, PHPStan nivel 8, Pint). Nunca `gh pr checks` a secas.
Deja `reporte.md` en esta carpeta (qué se hizo por tarea, commits).

## Crítica del plan
- Ronda 1 (Copilot, 2-dic): OBJECIONES. Corregido: (1) POST con array/null/entero → 422 sin cookie; (2) test del 304
  con nonce nuevo y hash estable; (3) `script-src` se analiza aparte y no admite `'unsafe-inline'` ni `'unsafe-eval'`;
  (4) CSRF por middleware resuelto (`gatherRouteMiddleware`) y throttle probado con la petición 31 → 429;
  (5) `Vary` sin distinguir mayúsculas y `sitio.portada` verificado en `routes/sitio.php:30`.
- Ronda 2 (Copilot): OBJECIONES. Corregido: el hash se exige DENTRO de `script-src`; el ETag tiene que existir antes de
  comparar; POST `system` → cookie `sistema` y cookie persistente (más de un año); el rechazo no refleja el valor ni
  crudo, ni escapado HTML, ni en JSON. CSRF: Laravel 13 usa `PreventRequestForgery` en «web»
  (`ValidateCsrfToken extends PreventRequestForgery`), y el test acepta la clase o una subclase.
- Ronda 3 (Copilot): CRITICA: SIN_OBJECIONES. Se sella con ARQ_CRITICA_PLAN=0 porque la crítica de zona sensible
  ya la hizo Copilot.
- r2: `ARQ_CRITICA_PLAN=0`. Respecto del plan que ya pasó la crítica de Copilot solo cambian comandos de verificación
  (`grep -qi throttle` y el grep de CARGA_MAX que no se encuentra a sí mismo) y el slug. No cambian el diseño, el
  alcance ni los tests.

## Fuera de alcance
- Panel Filament: `defaultThemeMode`, su conmutador, sus layouts y su CSS.
- Selector visual en alguna página (lo pone cada sistema con `<x-hefesto::selector-tema>`), paleta y tipografía
  (`kit-linea-original` en hefesto-laravel-ui), purga de CDN.
- `bootstrap/app.php` línea de `cache.headers` (la cambia U3), composer.*, el kit.
- Merge a main: pantallas con parada de César.

PLAN_LISTO
