# Plan: `/.well-known/security.txt` (RFC 9116) en el sitio público

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` · rama `feature/security-txt`,
creada desde `origin/develop` (e61f62a). Pedido por dev-e7 vía dev-ec y dev-8d, 1-dic.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge: eso lo hace el arquitecto.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. Puede tardar en arrancar porque hace fila.
  **No cambies `CARGA_MAX_*` ni ninguna otra variable de carga-segura**: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-securitytxt/pest.sh [args de pest]` (Pest en el host, con base propia).
- No cambies dependencias: ni `composer.json`, ni `composer.lock`, ni `package.json`.

## Diagnóstico

- El portal no publica `security.txt`. `git ls-tree origin/develop` no tiene `.well-known` ni nada parecido, y
  `docker/caddy/estaticos.caddyfile` no bloquea rutas con punto. Hoy `/.well-known/security.txt` llega a Laravel y
  responde 404.
- El patrón que se sigue es el de `robots.txt`: `routes/sitio.php:59-60` registra `sitio.robots` y `sitio.sitemap`
  fuera de los grupos de idioma, y `app/Http/Controllers/Sitio/BuscadoresController.php:21-36` arma el texto plano.
  Las rutas de `routes/sitio.php` van en el grupo `sitio` (`bootstrap/app.php:43` y `127-...`): sin sesión, sin CSRF
  y sin cookies, que es justo lo que necesita un archivo público.
- `App\Support\Sitio\Direccion::absoluta()` (`app/Support/Sitio/Direccion.php:25-31`) arma direcciones desde
  `app.url` y nunca desde el host de la petición. Es la que se usa para `Canonical`.
- La configuración pública del sitio vive en `config/sitio.php`. Los datos de cada despliegue van en el `.env`, con
  `env('X') ?: <respaldo>` (ver el comentario de `config/sitio.php:3-14`, que explica por qué no se pasa el respaldo
  como segundo argumento de `env()`).

### RFC 9116, lo que importa acá

- `Contact` es obligatorio (§2.5.3): una URI `mailto:` o `https:`. Puede repetirse.
- `Expires` es obligatorio (§2.5.5) y va una sola vez, en formato RFC 3339 (`2027-06-30T23:59:59Z`). Se recomienda
  menos de un año hacia adelante. Un archivo vencido se trata como obsoleto.
- `Canonical` (§2.5.2), `Policy` (§2.5.7) y `Preferred-Languages` (§2.5.8) son opcionales.
- Se sirve por HTTPS con `Content-Type: text/plain; charset=utf-8` (§3).

### Decisiones del arquitecto

- **No se inventan datos.** El correo de seguridad y la fecha de vencimiento los fija César en el `.env` de cada
  despliegue: `SEGURIDAD_CONTACTO`, `SEGURIDAD_TXT_EXPIRA` y, opcional, `SEGURIDAD_POLITICA`.
- **Falla cerrado:** sin `Contact` válido, o sin `Expires`, o con `Expires` vencido, la ruta responde 404. No publica
  un archivo inválido ni uno vencido. Es preferible que no exista a que diga «escríbanos a nadie».
- `SEGURIDAD_CONTACTO` acepta un correo suelto (se publica como `mailto:`) o una URL `https://`. Cualquier otra cosa
  (`http://`, `javascript:`, texto) se trata como no configurado. Así se cierra la inyección de un `Contact`
  arbitrario y la de saltos de línea que agregarían campos falsos.
- `SEGURIDAD_TXT_EXPIRA` es una fecha `AAAA-MM-DD`; se publica como el final de ese día en UTC.
- `Preferred-Languages: es, en`, porque el sitio está en los dos idiomas.
- `Canonical` es siempre `Direccion::absoluta('.well-known/security.txt')`.
- Controlador nuevo `App\Http\Controllers\Sitio\SecurityTxtController` (invocable), no un método más en
  `BuscadoresController`: el archivo no es para buscadores.
- Fuera de alcance: firmarlo con OpenPGP (§2.3), y el alias `/security.txt` en la raíz.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una ruta de solo lectura que arma cinco líneas desde la
  configuración. Un patrón agregaría indirección sin resolver nada.

## Tarea 1: configuración, ruta y controlador, con su test

### Test de aceptación (crearlo tal cual, sin cambiarle ninguna aserción)

Archivo nuevo `tests/Feature/Sitio/SecurityTxtTest.php`:

```php
<?php

use Illuminate\Support\Carbon;

beforeEach(function () {
    Carbon::setTestNow('2026-12-01 12:00:00');
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.security_txt', [
        'contacto' => 'seguridad@ejemplo.cl',
        'expira' => '2027-06-30',
        'politica' => 'https://sistema.ejemplo.cl/legal/divulgacion',
    ]);
});

afterEach(function () {
    Carbon::setTestNow();
});

it('publica security.txt según RFC 9116', function () {
    $respuesta = $this->get('https://sistema.ejemplo.cl/.well-known/security.txt')
        ->assertOk()
        ->assertHeader('Content-Type', 'text/plain; charset=utf-8');

    expect($respuesta->getContent())->toBe(
        "Contact: mailto:seguridad@ejemplo.cl\n"
        ."Expires: 2027-06-30T23:59:59Z\n"
        ."Canonical: https://sistema.ejemplo.cl/.well-known/security.txt\n"
        ."Policy: https://sistema.ejemplo.cl/legal/divulgacion\n"
        ."Preferred-Languages: es, en\n"
    );

    expect($respuesta->headers->getCookies())->toBe([]);
});

it('lee la configuración desde el entorno y la deja vacía en .env.example', function () {
    $config = require base_path('config/sitio.php');

    expect($config['security_txt'])->toHaveKeys(['contacto', 'expira', 'politica']);

    $ejemplo = file_get_contents(base_path('.env.example'));
    expect($ejemplo)->toMatch('/^SEGURIDAD_CONTACTO=$/m')
        ->and($ejemplo)->toMatch('/^SEGURIDAD_TXT_EXPIRA=$/m')
        ->and($ejemplo)->toMatch('/^SEGURIDAD_POLITICA=$/m');
});

it('omite una Policy que no sea https o que traiga saltos de línea', function (string $politica) {
    config()->set('sitio.security_txt.politica', $politica);

    $texto = $this->get('/.well-known/security.txt')->assertOk()->getContent();

    expect($texto)->not->toContain('Policy:')
        ->and(substr_count($texto, "\n"))->toBe(4);
})->with([
    'http' => ['http://sistema.ejemplo.cl/legal/divulgacion'],
    'salto de línea' => ["https://sistema.ejemplo.cl/x\nContact: mailto:atacante@ejemplo.com"],
    'retorno de carro' => ["https://sistema.ejemplo.cl/x\rContact: mailto:atacante@ejemplo.com"],
    'malformada' => ['https://'],
]);

it('deja de publicarse apenas pasa el último segundo de vigencia', function () {
    config()->set('sitio.security_txt.expira', '2026-12-01');
    Carbon::setTestNow('2026-12-01 23:59:59.500000');

    $this->get('/.well-known/security.txt')->assertNotFound();
});

it('tiene nombre de ruta estable', function () {
    expect(route('sitio.security_txt', absolute: false))->toBe('/.well-known/security.txt');
});

it('acepta un contacto https tal cual', function () {
    config()->set('sitio.security_txt.contacto', 'https://sistema.ejemplo.cl/seguridad');

    $this->get('/.well-known/security.txt')
        ->assertOk()
        ->assertSee("Contact: https://sistema.ejemplo.cl/seguridad\n", false);
});

it('omite Policy si no está configurada', function () {
    config()->set('sitio.security_txt.politica', '');

    $texto = $this->get('/.well-known/security.txt')->assertOk()->getContent();

    expect($texto)->not->toContain('Policy:');
});

it('no publica nada sin contacto válido', function (string $contacto) {
    config()->set('sitio.security_txt.contacto', $contacto);

    $this->get('/.well-known/security.txt')->assertNotFound();
})->with([
    'vacío' => [''],
    'http sin cifrar' => ['http://sistema.ejemplo.cl/seguridad'],
    'esquema peligroso' => ['javascript:alert(1)'],
    'texto suelto' => ['escríbanos'],
    'salto de línea inyectado' => ["seguridad@ejemplo.cl\nContact: mailto:atacante@ejemplo.com"],
]);

it('no publica nada sin vencimiento válido o ya vencido', function (string $expira) {
    config()->set('sitio.security_txt.expira', $expira);

    $this->get('/.well-known/security.txt')->assertNotFound();
})->with([
    'vacío' => [''],
    'formato inválido' => ['30-06-2027'],
    'fecha imposible' => ['2027-02-30'],
    'vencido' => ['2026-11-30'],
]);

it('sigue publicado el último día de vigencia', function () {
    config()->set('sitio.security_txt.expira', '2026-12-01');

    $this->get('/.well-known/security.txt')
        ->assertOk()
        ->assertSee("Expires: 2026-12-01T23:59:59Z\n", false);
});
```

Rojo (debe fallar antes del cambio):
`bash $S/verificar.sh security-txt 1 --rojo '~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh tests/Feature/Sitio/SecurityTxtTest.php'`

### Cambio

1. `config/sitio.php`: clave nueva `security_txt` con `contacto`, `expira` y `politica`, leídas de
   `SEGURIDAD_CONTACTO`, `SEGURIDAD_TXT_EXPIRA` y `SEGURIDAD_POLITICA` con el patrón `env('X') ?: ''`. Ponle un
   bloque de comentario como los vecinos, que explique: qué es (RFC 9116), que sin contacto o con el vencimiento
   pasado la ruta responde 404 a propósito, y que el vencimiento se renueva antes de un año.
2. `app/Http/Controllers/Sitio/SecurityTxtController.php`: `final class`, invocable, `declare(strict_types=1)`.
   - `contacto`: si pasa `filter_var(..., FILTER_VALIDATE_EMAIL)`, se publica `mailto:<correo>`. Si empieza con
     `https://` y pasa `FILTER_VALIDATE_URL`, se publica tal cual. Cualquier otro valor, o uno con `\r` o `\n`, es
     404.
   - `expira`: primero tiene que calzar con `preg_match('/\A[0-9]{4}-[0-9]{2}-[0-9]{2}\z/', …)`, y después ser una
     fecha real. Usa `Carbon::createFromFormat('!Y-m-d', ..., 'UTC')` dentro de un `try` (cualquier excepción da
     404, nunca 500) y comprueba que al formatearla de vuelta da el mismo texto, así `2027-02-30` no se cuela como
     `2027-03-02`. El vencimiento es `->endOfDay()->setMicrosecond(0)` (23:59:59 exacto) y se publica con formato
     `Y-m-d\TH:i:s\Z`. Si `now()` es **posterior** a ese instante, responde 404.
   - El `Canonical` se publica solo si `app.url` empieza con `https://`. Si no, se omite la línea; en producción
     `app.url` siempre es https. La redirección de http a https la hace Caddy, no esta ruta.
   - `politica`: opcional. Se publica solo si empieza con `https://`, pasa `FILTER_VALIDATE_URL` y no trae ningún
     carácter de control (`/[\x00-\x1F\x7F]/`). Lo mismo vale para `contacto`.
   - Nota sobre el comando de verificación: `$S` es
     `~/.claude/skills/minimax-con-arquitecto-claude/scripts`, que ya viene en el entorno del constructor. Pint y los
     dos escáneres son livianos y no pasan por `carga-segura`.
   - Orden de las líneas: `Contact`, `Expires`, `Canonical` (`Direccion::absoluta('.well-known/security.txt')`),
     `Policy` si existe y `Preferred-Languages: es, en`. Cada línea termina en `\n`.
   - Respuesta: `response($texto, 200, ['Content-Type' => 'text/plain; charset=utf-8'])`.
   - Un docblock breve que diga por qué falla cerrado.
3. `routes/sitio.php`: junto a `sitio.robots`, agregar
   `Route::get('/.well-known/security.txt', SecurityTxtController::class)->name('sitio.security_txt');`.
4. `.env.example`: debajo del bloque de contacto público, agregar las tres variables **vacías**, con un comentario
   que diga que sin ellas `/.well-known/security.txt` responde 404, el formato de cada una y que el vencimiento no
   pasa de un año. No pongas ningún correo real.

Verificación (cada una por `verificar.sh security-txt 1 '<comando>'`):
- `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh tests/Feature/Sitio/SecurityTxtTest.php` → 0.
- `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh tests/Feature/Sitio` → 0
  (que no se rompa el resto del sitio: robots, sitemap, CSP, caché).

## Verificación final

Por `verificar.sh security-txt final '<comando>'`:
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh tests/Feature/Sitio tests/Feature/ApiPublica` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Firma OpenPGP del archivo, el alias `/security.txt` en la raíz y la página de política de divulgación (si César la
  quiere, es otra tarea).
- Los valores reales de las variables en producción: los pone César en el `.env` del despliegue.
- Cambios a Caddy, al CSP, a dependencias, push, PR, merge y despliegue.

PLAN_LISTO
