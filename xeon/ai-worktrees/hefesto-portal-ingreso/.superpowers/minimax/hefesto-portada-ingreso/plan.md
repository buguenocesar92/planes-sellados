# Plan: el ingreso de Hefesto lleva su marca, el MFA habla en tuteo y el 429 tiene página propia

## Correcciones 11-dic

- El plan se partió en dos (crítica del 11-dic). Este archivo queda con la parte «ingreso, MFA y 429» (Tareas 5 y 6 del original, renumeradas 1 y 2). La parte «portada y 301» son los sub-planes `portada-marca-textos` → `portada-astro-tesis` → `portada-sitemap-canonical` → `portada-redirecciones-301` (este último, escrito el 11-dic a partir de la Tarea 4 original).
- Se quitó el apéndice «Correcciones de la ronda 6 (prevalecen…)»: las que tocan a esta parte (6 y 8) están escritas dentro de sus tareas; las demás viven en los sub-planes. Ya no hay texto viejo que contradiga al nuevo.
- Corrección 8 ajustada a lo que hay en el repo: `--hs-tinta` y `--hs-papel` YA existen en `resources/css/hefesto-identidad.css` con otro significado (texto y fondo del sitio, cambian con el tema), así que las variables del ingreso usan nombres nuevos (`--hs-ingreso-*`, `--hs-franja-1..3`).
- Se conserva el `data-hf-theme` que la #65 agregó al `<html>` del layout de cuenta.
- Dependencias a la vista: D8 (`/registro`, porque el layout también lo usa) y el orden con `hefesto-sso-oidc` (va después de este plan).
- Se quitó el bloqueo «no se sella hasta que César decida»: las objeciones de la ronda 6 que aplican aquí están dentro de las tareas; sellarlo es la decisión de César.
- Log propio del slug (`/tmp/hefesto-portada-ingreso.log`) en vez de `/tmp/pi.log`.

- Repo: `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`.
- Requisitos de César (2026-12-10): el ingreso lleva la marca Hefesto; Next-IA aparece solo como texto. Los textos de error genéricos del ingreso no cambian.
- Spec: `~/ai-worktrees/hefesto-express/docs/superpowers/specs/2026-12-10-hefesto-sso-fundadores-design.md` §1-§2 y §7.
- Regla del 15-nov: sitio público en Astro (`frontend-astro/`); ingreso en Laravel (Blade).

## Orden y dependencias

- Independiente de los sub-planes de la portada: no toca el Astro, ni la portada Blade, ni rutas comerciales. Puede construirse antes o después de ellos; si se construye después, el layout de cuenta parte del `develop` rebasado (Paso 0 de `portada-astro-tesis`).
- **`hefesto-sso-oidc` va DESPUÉS de este plan**: usa `<x-cuenta.layout>` con la franja y la prop `panel` que se crean aquí (su plan lo comprueba con `grep -q 'franja-marca'` y `grep -q 'panel'` antes de su Tarea 3). Si este plan cambia el nombre de la clase o de la prop, se rompe esa comprobación: no se cambian.
- **D8 (`/registro`), lo decide César.** El layout de cuenta también lo usan `cuenta/registro.blade.php`, `proximamente`, `recuperar-clave`, `restablecer-clave`, `revisa-correo` y `verificar-correo`. Con `panel` en `true` (el valor por defecto), todas muestran «Por ahora el ingreso está abierto solo para fundadores.».
  PENDIENTE DE CONFIRMAR: si `/registro` sigue abierto al publicar, esa frase es inexacta en la pantalla de registro. César decide D8 antes de publicar; si `/registro` sigue abierto, la frase se saca de `registro.blade.php` pasando `:panel="false"` en esa vista (cambio de una línea, sin tocar el layout).
- D7 (texto legal sobre la Ley 21.719): este plan no toca textos legales; solo enlaza a `/legal/privacidad` y `/legal/terminos`.

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia; CLAUDE.md del repo, línea 321). Ningún otro uso de Docker.

## Diagnóstico

1. Ingreso Blade:
   - `resources/views/components/cuenta/layout.blade.php:6-32` usa la cabecera y el pie del sitio (`<x-sitio.cabecera />` en `:22`, `<x-sitio.pie />` en `:30`) y no tiene panel de marca. Desde la #65, el `<html>` de `:8` lleva `data-hf-theme="{{ \App\Support\Tema\TemaDelAnfitrion::atributo(request()) }}"` (verificado en `develop` 92704f5).
   - Lo usan las vistas `resources/views/cuenta/{ingresar,proximamente,recuperar-clave,registro,restablecer-clave,revisa-correo,verificar-correo}.blade.php`.
   - Los textos genéricos se quedan: «Correo o contraseña incorrectos.» (`app/Http/Controllers/Cuenta/IngresoController.php:63`) y «Demasiados intentos. Espera un minuto y vuelve a intentarlo.» (:58).
   - Rutas: `ingresar` y `ingresar.intentar` (`routes/web.php:128-129`), `cuenta.recuperar` (`:137`).
2. MFA con voseo: `resources/views/livewire/verificar-mfa.blade.php:30` («Revisá… pedí») y `app/Livewire/VerificarMfa.php:200` («Esperá»). La pantalla del MFA usa `layouts/app.blade.php` (layout de Livewire, `VerificarMfa.php:270`), no `x-cuenta.layout`: la marca de la Tarea 1 no llega ahí, y este plan solo cambia esos dos textos.
3. No existe `resources/views/errors/` (ni `429.blade.php`).
4. Estilos: `resources/css/sitio.css` importa `./sitio/studio.css` (`:44`) y `./hefesto-identidad.css` (`:47`). En `hefesto-identidad.css`, `--hs-tinta` (`:40`, `:89`, `:141`) y `--hs-papel` (`:48`, `:97`, `:149`) ya existen y cambian con el tema; no se pueden reutilizar para el panel oscuro del ingreso. `--hs-ingreso-*` y `--hs-franja-*` no existen.
5. Imágenes: `public/imagenes/sitio/hefesto-logo.webp` y `hefesto-logo-128.webp` existen.
6. Verificación PHP:
   - En un worktree sin `.env`, Pest sale 0 con warnings, y `RefreshDatabase` en sqlite falla.
   - La vía es `tools/dev/test-aislado.sh <nombre> [args]`. Deduce la imagen de `<prefijo>-app-frankenphp` y necesita `<prefijo>-app-mariadb` corriendo; si no corren, sale 1 con «No pude deducir la imagen…» o «No corre …».
7. `config('sitio.nombre')` (título de `cuenta/layout.blade.php:14`) sale de `env('SITIO_NOMBRE') ?: env('APP_NAME', 'Sistema')` (`config/sitio.php:16`): depende del `.env` de producción, que este plan no toca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un layout Blade, dos textos y una vista de error; no hay variantes de comportamiento.

## Convenciones de verificación (todas las tareas)

- PHP:
  - Se corre con `tools/dev/test-aislado.sh portada-ingreso <rutas de test>`.
  - Requisito: el stack del checkout principal corriendo (`<prefijo>-app-frankenphp` y `<prefijo>-app-mariadb`). Antes de la primera verificación PHP se comprueba con `docker inspect`. Si no corre, el constructor NO levanta contenedores: puede fijar `TEST_AISLADO_IMAGEN` a la imagen de `docker-compose.yml` si ya existe localmente; si tampoco, anota `PENDIENTE: stack sin levantar` en `bloqueo.md` y lo informa. Eso es pendiente, nunca verde.
  - La salida no puede traer `failed` ni `warning`. Cada comando PHP termina en `2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/hefesto-portada-ingreso.log && grep -qE "[0-9]+ passed" /tmp/hefesto-portada-ingreso.log`.
  - Después de la última suite, `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió.
- **Rojo PHP:** un comando `--rojo` de PHP solo vale si el rojo viene de tests que fallan, no de un stack caído. Forma única: `tools/dev/test-aislado.sh portada-ingreso <tests> 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ failed" /tmp/hefesto-portada-ingreso.log` (sale 1 solo si hay `N failed`; con `--rojo`, eso es el rojo válido).
- Formato PHP: `vendor/bin/pint --format agent` sobre los PHP cambiados respecto de `origin/develop`, seguido de `git diff --exit-code -- '*.php'` (la regla del repo prohíbe `pint --test`). PHPStan nivel 8 corre en GitHub con `ci-github.sh` cuando el coordinador publique; no va en la verificación local.
- Commits por tarea con `git commit --only -- <rutas>`, en español, sin atribución a IA.
- Tests existentes: se cambian SOLO las aserciones listadas en cada tarea; ninguna se lista aquí, así que ningún test existente cambia. Si uno existente falla por el layout nuevo, va a `bloqueo.md`.

## Tarea 1: pantallas de ingreso con la marca Hefesto

Archivos:
- `resources/views/components/cuenta/layout.blade.php`.
- `resources/css/hefesto-identidad.css`: variables nuevas, declaradas una vez en el bloque base (no en los de tema, porque el panel es siempre oscuro): `--hs-ingreso-fondo: #1b252b`, `--hs-ingreso-texto: #e9e1db`, `--hs-ingreso-texto-2: #c4bbb3`, `--hs-franja-1: #dd7f4b`, `--hs-franja-2: #44566c`, `--hs-franja-3: #eab02c`. No se tocan `--hs-tinta` ni `--hs-papel`.
- `resources/css/sitio/studio.css` (la importa `resources/css/sitio.css:44`, que carga el layout con `@vite`): las clases del ingreso (`.franja-marca`, el panel, la banda móvil y el pie mínimo), solo con esas variables. Ningún hex en el Blade.
- Test nuevo `tests/Feature/Auth/MarcaDelIngresoTest.php`.

Contrato. El layout de cuenta deja de usar `<x-sitio.cabecera />` y `<x-sitio.pie />` y pasa a tener:
- **Franja de marca.** `<div aria-hidden="true" class="franja-marca">` de 5 px, en tres bandas con `--hs-franja-1`, `--hs-franja-2` y `--hs-franja-3`. `aria-hidden` va antes de `class`.
- **Escritorio (≥ 1024 px).**
  - Panel izquierdo de 460 px, fondo `--hs-ingreso-fondo` y texto `--hs-ingreso-texto`.
  - Contiene `<a href="{{ \App\Support\Sitio\Idioma::ruta('portada') }}">` con `<img src="/imagenes/sitio/hefesto-logo.webp" alt="Hefesto" width="232" height="232">`.
  - Debajo, «Software con oficio.» y «Tu cuenta para entrar a Next-IA y a Next-IA Sitios.» en `--hs-ingreso-texto-2`.
  - Al pie del panel, «Por ahora el ingreso está abierto solo para fundadores.» (ver D8 en «Orden y dependencias»).
  - Columna derecha con el contenido, de 400 px de ancho máximo y centrada.
- **Móvil.** Banda con fondo `--hs-ingreso-fondo` y un enlace a la portada que contiene `<img src="/imagenes/sitio/hefesto-logo-128.webp" alt="Hefesto" width="56" height="56">`, «Hefesto» y «Software con oficio.».
- **Pie mínimo** bajo el formulario: «Privacidad» (`/legal/privacidad`) y «Términos» (`/legal/terminos`).
- **Prop `panel`** (por defecto `true`): `@props(['titulo', 'panel' => true])`. Con `false` se pintan la franja, el logo enlazado y el pie mínimo, sin «Tu cuenta para entrar…» ni «…solo para fundadores». La usa la Tarea 2 y, después, `hefesto-sso-oidc`.
- **Se conservan** «Saltar al contenido», `<main id="contenido" tabindex="-1">`, el `<h1>` con `$titulo`, el `role="status"` de `session('estado')`, `noindex`, el `data-hf-theme` del `<html>` (#65) y la ausencia de JavaScript.
- Next-IA aparece solo como texto, sin logo ni color propio.
- Campos y botón principal de al menos 48 px de alto.
- Los textos de error no cambian.

Test (primero), `tests/Feature/Auth/MarcaDelIngresoTest.php` (incluye la corrección 6 de la ronda 6 y la 8 ajustada):

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    config()->set('seguridad.ingreso_duracion_minima_us', 0);
});

it('el ingreso lleva la marca Hefesto con el logo real', function (string $ruta) {
    $html = $this->get(route($ruta))->assertOk()->getContent();

    expect($html)
        ->toContain('src="/imagenes/sitio/hefesto-logo.webp"')
        ->toContain('src="/imagenes/sitio/hefesto-logo-128.webp"')
        ->toContain('alt="Hefesto"')
        ->toContain('Software con oficio.')
        ->toContain('Saltar al contenido')
        ->toContain('id="contenido"')
        ->toContain('href="/legal/privacidad"')
        ->toContain('data-hf-theme=');
})->with(['ingresar', 'cuenta.recuperar']);

it('el panel de /ingresar dice para quién es la cuenta', function () {
    expect($this->get(route('ingresar'))->assertOk()->getContent())
        ->toContain('Por ahora el ingreso está abierto solo para fundadores.')
        ->toContain('Tu cuenta para entrar a Next-IA y a Next-IA Sitios.');
});

it('Next-IA aparece solo como texto, nunca como logo', function () {
    $html = $this->get(route('ingresar'))->getContent();

    expect($html)->not->toMatch('/<img[^>]+next-ia/i')
        ->and($html)->not->toMatch('/<svg[^>]*aria-label="[^"]*Next-IA/i');
});

it('la franja de marca es decorativa', function () {
    expect($this->get(route('ingresar'))->getContent())->toMatch('/<div[^>]+aria-hidden="true"[^>]*class="[^"]*franja-marca/i');
});

it('el layout no escribe colores a mano', function () {
    $html = (string) $this->get(route('ingresar'))->getContent();
    $cuerpo = Str::before(Str::after($html, '<body'), '</body>');

    expect($cuerpo)->not->toMatch('/#[0-9a-f]{6}\b/i')
        ->and($cuerpo)->not->toMatch('/\sstyle="/i');
});

it('el error de credenciales sigue siendo genérico', function () {
    $this->post(route('ingresar.intentar'), ['email' => 'nadie@ejemplo.cl', 'password' => 'equivocada-123456'])
        ->assertSessionHasErrors(['email' => 'Correo o contraseña incorrectos.']);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 1 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth/MarcaDelIngresoTest.php 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ failed" /tmp/hefesto-portada-ingreso.log'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 1 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/hefesto-portada-ingreso.log && grep -qE "[0-9]+ passed" /tmp/hefesto-portada-ingreso.log'`
- Sin las variables que ya existen: `bash $S/verificar.sh hefesto-portada-ingreso 1 'git diff origin/develop -- resources/css/hefesto-identidad.css | grep -E "^[-+][[:space:]]*--hs-(tinta|papel)[a-z0-9-]*:" ; test $? -eq 1'` (ninguna línea agregada o quitada redefine `--hs-tinta*` ni `--hs-papel*`).
- `bash $S/verificar.sh hefesto-portada-ingreso 1 'npm run build'`

## Tarea 2: MFA en tuteo y página 429 propia

Archivos:
- `resources/views/livewire/verificar-mfa.blade.php:30` y `app/Livewire/VerificarMfa.php:200`.
- Nuevo `resources/views/errors/429.blade.php`.
- Test nuevo `tests/Feature/Auth/TextosDelIngresoTest.php`.

Contrato:
- MFA:
  - `:30` queda «así que no generamos uno nuevo. Revisa ese correo o pide otro con el botón de abajo.»
  - `:200` queda `"Demasiados intentos. Espera {$resultado->segundosDeEspera} segundos antes de volver a probar."`
  - Ningún otro texto del MFA cambia.
- Página 429. Sirve a todos los `throttle`, no solo al ingreso:
  - Usa `<x-cuenta.layout titulo="Demasiados intentos" :panel="false">` (la prop la creó la Tarea 1).
  - Con `role="status"`, dice «Hubo demasiados intentos seguidos. Espera un momento y vuelve a intentarlo.».
  - Si existe `$exception->getHeaders()['Retry-After']`, agrega «Podrás intentarlo de nuevo en N segundos.», con N igual a ese valor pasado por `(int)`.
  - Trae un enlace «Volver al inicio» a `Idioma::ruta('portada')`.
  - No menciona cuentas, correos ni el ingreso.

Test (primero), `tests/Feature/Auth/TextosDelIngresoTest.php`:

```php
<?php

use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Route;

it('el MFA no usa voseo', function () {
    $vista = File::get(resource_path('views/livewire/verificar-mfa.blade.php'));
    $componente = File::get(app_path('Livewire/VerificarMfa.php'));

    expect($vista.$componente)->not->toMatch('/(?<!\p{L})(Revisá|pedí|Esperá|probá|ingresá)(?!\p{L})/u')
        ->and($vista)->toContain('Revisa ese correo o pide otro con el botón de abajo.')
        ->and($componente)->toContain('Demasiados intentos. Espera {$resultado->segundosDeEspera} segundos antes de volver a probar.');
});

it('el 429 tiene página propia, genérica, en español y con la espera', function () {
    Route::middleware(['web', 'throttle:1,1'])->get('/_prueba-429', fn () => 'ok');

    $this->get('/_prueba-429')->assertOk();
    $respuesta = $this->get('/_prueba-429');

    $respuesta->assertStatus(429)
        ->assertSee('Demasiados intentos')
        ->assertSee('Hubo demasiados intentos seguidos. Espera un momento y vuelve a intentarlo.')
        ->assertSee('Volver al inicio')
        ->assertDontSee('Too Many Requests')
        ->assertDontSee('Tu cuenta')
        ->assertDontSee('fundadores')
        ->assertDontSee('contraseña');
    expect($respuesta->getContent())->toMatch('/Podrás intentarlo de nuevo en \d+ segundos\./u');
});
```

Antes de cambiar el código, comprobar que el primer test queda en **rojo** contra el código actual.

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 2 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth/TextosDelIngresoTest.php 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ failed" /tmp/hefesto-portada-ingreso.log'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 2 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth tests/Feature/CodigoDeRescateTest.php tests/Feature/CampoDelSegundoFactorTest.php 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/hefesto-portada-ingreso.log && grep -qE "[0-9]+ passed" /tmp/hefesto-portada-ingreso.log'`

## Verificación de interfaz (Tareas 1 y 2)

- Blade (`/ingresar`, `/recuperar-clave`): se agregan esas rutas a la lista de páginas de `e2e/tests/accesibilidad.spec.ts` (axe) y una prueba de capturas de `/ingresar` en 1440×900 y 390×844, clara y oscura, en `e2e/tests/`. El stack del checkout principal monta el checkout PRINCIPAL, no este worktree, así que esa corrida no prueba este código: el constructor escribe las pruebas, NO las cuenta como verde desde el worktree y anota `PENDIENTE: e2e Blade en CI tras publicar` en `bloqueo.md`. Se verifican en GitHub con `ci-github.sh` cuando el coordinador publique.
- La 429 se cubre con su test Pest (Tarea 2); no va en e2e.

## Tarea final

- `bash $S/verificar.sh hefesto-portada-ingreso final 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/hefesto-portada-ingreso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/hefesto-portada-ingreso.log && grep -qE "[0-9]+ passed" /tmp/hefesto-portada-ingreso.log'` (suite PHP completa: el layout de cuenta lo usan siete vistas).
- `bash $S/verificar.sh hefesto-portada-ingreso final 'vendor/bin/pint --format agent $(git diff --name-only --diff-filter=AM origin/develop -- "*.php") && git diff --exit-code -- "*.php"'`
- PHPStan nivel 8 y las suites en GitHub los corre el coordinador con `ci-github.sh` después de publicar, no el constructor.
- `bash $S/verificar.sh hefesto-portada-ingreso final 'red-team-fuzzer .'`
- `bash $S/verificar.sh hefesto-portada-ingreso final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Fuera de alcance

- La portada, la marca del sitio, el sitemap y los 301: sub-planes `portada-marca-textos`, `portada-astro-tesis`, `portada-sitemap-canonical` y `portada-redirecciones-301`.
- OIDC/SSO, rol fundador, consentimiento, selector y cierre de sesión único: plan `hefesto-sso-oidc` (va después de este).
- Cambiar los textos de error del ingreso, la recuperación o el MFA, salvo los dos del voseo.
- Llevar la marca a la pantalla del MFA (usa el layout de Livewire `layouts/app.blade.php`).
- Cerrar `/registro` (D8 de la spec) y el texto legal definitivo sobre la Ley 21.719 (D7): los decide César.
- Hashear `two_factor_code` (R7 de la spec).
- Push, PR, merge y despliegue.
- **Parada antes de desplegar (marca del `.env`).** César confirma que `SITIO_NOMBRE` (o `APP_NAME`) de producción produce «Hefesto» (sale en el `<title>` del ingreso). Ningún agente lee el `.env`.

PLAN_LISTO
