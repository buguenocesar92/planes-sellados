# Plan: accesibilidad del ingreso, de la recuperación y de la portada de dispositivos-graneros

Repo: `muni-graneros/dispositivos-graneros` (`/home/cesar/Dev/muni/dispositivos-graneros`), base `origin/develop` (`f5c8bd0`). Slug: `accesibilidad-ingreso`.

Borrador preparado el 2026-11-17. El código y los tests de este plan se aplicaron y corrieron en una copia de `origin/develop` fuera del repo (con un `vendor/` que coincide con el `composer.lock` de `develop`): los 10 tests nuevos van de rojo (9 fallan; el décimo es un candado que ya pasa) a verde, `PortadaTest` y `BrandingMunicipalTest` siguen pasando, y Pint y PHPStan nivel 8 quedan limpios sobre los archivos tocados. **Límite de esa comprobación:** el stack Docker del sistema estaba detenido, así que se corrieron sin `RefreshDatabase` y sin MariaDB (las cuatro pantallas no consultan la base); con `tools/dev/test-aislado.sh` no se han corrido todavía.

## Diagnóstico

Origen: verificación WCAG 2.2 AA en navegador real sobre `https://dispositivos.municipalidadgraneros.cl/admin/login`, `/admin/password-reset/request` y la portada pública (Filament 5.10.1).

1. **1.3.5 Identificar el propósito de la entrada (MEDIA) — hallazgo 3.** El HTML servido trae `<input autocomplete="on" autofocus="autofocus" id="form.email" required="required" type="email" wire:model="data.email" class="fi-input" />` en las dos pantallas.
   - `app/Filament/Pages/Auth/Ingresar.php:49` (`class Ingresar extends Login`) no redefine el campo: usa `vendor/filament/filament/src/Auth/Pages/Login.php:332-340`, que termina en `->autocomplete()` (`:338`).
   - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:70` (`extends RequestPasswordReset`) tampoco: usa `vendor/filament/filament/src/Auth/Pages/PasswordReset/RequestPasswordReset.php:149-157` (`->autocomplete()` en `:155`).
   - Firma real: `vendor/filament/forms/src/Components/Concerns/CanBeAutocompleted.php:12`, `public function autocomplete(bool | string | Closure | null $autocomplete = true): static`. Con `true` (el valor por omisión) el atributo sale `on`; con una cadena sale la cadena. Los dos métodos del padre son `protected function getEmailFormComponent(): Component` y devuelven un `TextInput`.

2. **3.2.4 Identificación coherente y 2.1.1 Teclado (MEDIA) — hallazgo 4.** El ingreso sirve dos enlaces al mismo destino (`/admin/password-reset/request`):
   - El de Filament, `vendor/filament/filament/src/Auth/Pages/Login.php:346`: `->hint(… '<x-filament::link :href="filament()->getRequestPasswordResetUrl()" tabindex="-1"> …')`. Sale como `<a href="…" wire:navigate class="fi-color fi-color-primary fi-text-color-500 dark:fi-text-color-300 fi-link fi-size-md" tabindex="-1">¿Ha olvidado su contraseña?</a>`: bien dibujado, inalcanzable con Tab.
   - El agregado por el sistema, `app/Providers/AppServiceProvider.php:291-299` (imports en `:18` y `:20`):

     ```php
     if (class_exists(FilamentView::class)) {
         FilamentView::registerRenderHook(
             PanelsRenderHook::AUTH_LOGIN_FORM_AFTER,
             fn (): string => '<div class="mt-3 text-center"><a href="'.route('filament.admin.auth.password-reset.request').'" class="text-sm font-medium text-primary-600 hover:underline dark:text-primary-400">¿Olvidaste tu contraseña?</a></div>',
         );
     }
     ```

     Sus clases son utilidades de Tailwind que no están en la hoja compilada del panel (`public/css/filament/filament/app.css` solo trae las que usa Filament), así que se ve como texto plano; y tutea («¿Olvidaste…?») en una pantalla que trata de usted («Entre a su cuenta», «¿Ha olvidado su contraseña?»).
   - `app/Providers/Filament/AdminPanelProvider.php:57-59` documenta ese enlace inyectado en un comentario.
   - `tests/Feature/UnaSolaPuertaDeAccesoTest.php:285-290` solo exige que el HTML del ingreso contenga la URL de recuperación: sigue pasando con un enlace.

3. **Tarjetas desalineadas en la portada — hallazgo 6.** `resources/views/sitio/portada.blade.php:31-37`: el `<h3 class="text-lg font-medium">` no tiene altura mínima; la lleva el enlace de dentro (`:33`, `inline-flex min-h-11 items-center`). La tarjeta sin `ruta` (`config/sitio.php`, «Actualizaciones verificadas») dibuja el título como texto suelto (`:35`), 8 px más bajo que el de sus vecinas, y su descripción queda desalineada.

4. **Cinturón fuera de `<header>` y anillo de foco cortado (BAJA) — hallazgo 7.**
   - `resources/views/components/sitio/layout.blade.php:24-26`: `<x-sitio.cinturon … />` va suelto en el `<body>` y el `<header>` lo abre después `resources/views/components/sitio/cabecera.blade.php:12` (cierra en `:24`). En `/instalar` ya va dentro (`resources/views/instalar/pagina.blade.php:45-47`).
   - `resources/views/components/sitio/cinturon.blade.php:22` y `:31`: los dos enlaces miden el alto entero de la barra (`min-h-11`, sin relleno vertical) y heredan el anillo de la base, `resources/css/sitio.css:162-165` (`outline: 2px solid …; outline-offset: 2px`). Separado hacia afuera, el anillo queda fuera de la ventana por arriba y debajo de `<x-muni::gob-stripe />` (`:36`) por abajo.
   - Candados existentes que el cambio tiene que respetar: `tests/Feature/Sitio/BrandingMunicipalTest.php:62` (exactamente **dos** `class="muni-gob-stripe"` por página: cinturón y pie) y `tests/Feature/Sitio/PortadaTest.php:155-163` (`<header`, `<nav aria-label="Principal"`, `<main id="contenido"`, `<footer`).

Decisión sobre el enlace duplicado: queda **el de Filament**, sin `tabindex="-1"`, y se retira el inyectado. Motivos: ya está en el lugar y con el estilo del panel (el componente `x-filament::link`, cuyas clases sí están en la hoja compilada), usa la traducción de Filament (de usted, como el resto de la pantalla) y no obliga a agregar CSS propio. Consecuencia que César debe conocer: el orden de tabulación pasa a ser correo → enlace de recuperación → contraseña → «Recordarme» → «Entrar» (el enlace está en el DOM entre la etiqueta y el campo de la contraseña, que es justo por lo que Filament lo sacaba del orden).

Qué tests llevan base de datos: **los dos archivos nuevos son Feature y piden páginas completas**, con `uses(RefreshDatabase::class)` como sus vecinos (`PortadaTest`, `UnaSolaPuertaDeAccesoTest`). Corren con `tools/dev/test-aislado.sh`, no con `php vendor/bin/pest` suelto: `phpunit.xml` fuerza `DB_DATABASE=sistema_test` y el host no alcanza a `db`. No hay tests «de texto» en este plan.

Sobre el nombre para `test-aislado.sh`: el script solo admite `[a-z0-9_]` (`tools/dev/test-aislado.sh:48`), así que el slug `accesibilidad-ingreso` con guion **se rechaza**. El nombre es `accesibilidad_ingreso` (base `sistema_def_accesibilidad_ingreso_test`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son correcciones de estilos y de marcado; no hay estructura de código que diseñar.

## Reglas para el constructor

- TDD por tarea: test rojo → cambio mínimo → verde → commit local con `git commit --only -- <rutas>`.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con `bash "$S/verificar.sh" accesibilidad-ingreso <N|final> [--rojo] '<comando>'`.
- **No correr `composer install` ni `composer update`** ni `npm install`.
- Prerrequisitos de `tools/dev/test-aislado.sh`, que hay que comprobar **antes** de la tarea 1 y reportar si faltan (no resolverlos por cuenta propia):
  - el stack del sistema arriba: `docker ps` debe listar `dispositivos-graneros-app-mariadb` y `dispositivos-graneros-app-redis` (el 2026-11-17 estaban detenidos; levantarlos es `make up` en el checkout principal y lo decide quien tenga la sesión del repo);
  - un `vendor/` que coincida con el `composer.lock` de `develop`: el del checkout principal estaba desfasado ese día (rama `bugfix/…`, sin `spatie/laravel-passkeys`) y `test-aislado.sh` no monta un `vendor/` ajeno si los `composer.lock` difieren.
- Hay otra sesión con marcador en este repo: `/home/cesar/Dev/scripts/sesion estado .` antes de tocar, trabajar en un worktree y nunca hacer `reset`/`checkout` en el checkout principal.
- Commits en español, Conventional Commits, **sin atribución a ninguna IA** (ni `Co-Authored-By` ni «Generated with»). César es el único autor.
- Tras editar PHP: `vendor/bin/pint --dirty --format agent` (regla del `CLAUDE.md` del repo).
- No tocar los tests existentes ni `vendor/`. No agregar JavaScript a la portada.

## Tarea 1

**El correo se anuncia como `username` en el ingreso y en la recuperación (hallazgo 3, WCAG 1.3.5).**

Archivos: `tests/Feature/AccesibilidadDelIngresoTest.php` (nuevo), `app/Filament/Pages/Auth/Ingresar.php`, `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.

### 1.1 Test (rojo)

Crear `tests/Feature/AccesibilidadDelIngresoTest.php` con este contenido exacto (incluye las dos funciones auxiliares; la segunda la usa la tarea 2):

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;

/*
 * La pantalla de ingreso y la de recuperación, medidas con WCAG 2.2 AA en
 * navegador real sobre producción:
 *
 * - 1.3.5 Identificar el propósito de la entrada: el campo de correo salía con
 *   `autocomplete="on"`, que no dice qué dato es. Filament lo pone así con
 *   `->autocomplete()` a secas. En un formulario de acceso el correo ES el
 *   nombre de usuario: `username`, que es además lo que un gestor de
 *   contraseñas empareja con `current-password`.
 * - 3.2.4 Identificación coherente y 2.1.1 Teclado: había DOS enlaces a la
 *   recuperación. El de Filament, bien dibujado pero con `tabindex="-1"`
 *   (inalcanzable con Tab), y otro inyectado por un render hook con clases de
 *   Tailwind que no existen en la hoja compilada del panel (se veía como texto
 *   plano) y que tuteaba («¿Olvidaste…?») en una pantalla que trata de usted.
 *   Queda uno solo: el de Filament, alcanzable.
 */

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('muni-mfa.enabled', false);
});

/** La etiqueta `<input>` cuyo `id` es `$id`, tal como salió en el HTML. */
function adiCampo(string $html, string $id): string
{
    preg_match('#<input\b[^>]*\bid="'.preg_quote($id, '#').'"[^>]*>#', $html, $m);

    expect($m)->not->toBeEmpty("La pantalla no trae el campo «{$id}».");

    return $m[0];
}

/**
 * Las etiquetas `<a>` que llevan a la solicitud de recuperación del panel.
 *
 * @return list<string>
 */
function adiEnlacesDeRecuperacion(string $html): array
{
    $destino = preg_quote(route('filament.admin.auth.password-reset.request'), '#');

    preg_match_all('#<a\b[^>]*\bhref="'.$destino.'"[^>]*>#', $html, $m);

    return $m[0];
}

it('el correo del ingreso se anuncia como nombre de usuario', function () {
    $html = (string) $this->get('/admin/login')->assertOk()->getContent();

    $correo = adiCampo($html, 'form.email');

    expect($correo)->toContain('type="email"')
        ->and($correo)->toContain('autocomplete="username"')
        ->and($correo)->not->toContain('autocomplete="on"');

    // La contraseña ya venía bien de fábrica; que el arreglo no la toque.
    expect(adiCampo($html, 'form.password'))->toContain('autocomplete="current-password"');
});

it('el correo de la recuperación se anuncia como nombre de usuario', function () {
    $html = (string) $this->get(route('filament.admin.auth.password-reset.request'))->assertOk()->getContent();

    $correo = adiCampo($html, 'form.email');

    expect($correo)->toContain('type="email"')
        ->and($correo)->toContain('autocomplete="username"')
        ->and($correo)->not->toContain('autocomplete="on"');
});
```

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 1 --rojo 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/AccesibilidadDelIngresoTest.php' 
```

Rojo esperado: los dos tests fallan mostrando `autocomplete="on"`.

### 1.2 Implementación

`app/Filament/Pages/Auth/Ingresar.php`, imports (`:8-10`).

ANTES:

```php
use Filament\Auth\Pages\Login;
use Filament\Facades\Filament;
use Illuminate\Auth\SessionGuard;
```

DESPUÉS:

```php
use Filament\Auth\Pages\Login;
use Filament\Facades\Filament;
use Filament\Forms\Components\TextInput;
use Filament\Schemas\Components\Component;
use Illuminate\Auth\SessionGuard;
```

`app/Filament/Pages/Auth/Ingresar.php`, entre `mount()` (termina en `:76`) y `authenticate()` (`:78`).

ANTES:

```php
        $this->form->fill([
            'email' => $correo,
            'remember' => true,
        ]);
    }

    public function authenticate(): ?LoginResponse
    {
```

DESPUÉS:

```php
        $this->form->fill([
            'email' => $correo,
            'remember' => true,
        ]);
    }

    /**
     * El correo, anunciado como lo que es en un formulario de acceso: el nombre
     * de usuario (WCAG 1.3.5). El de fábrica sale con `autocomplete="on"`, que
     * no dice qué dato se pide; `username` es además lo que un gestor de
     * contraseñas empareja con el `current-password` del campo siguiente.
     */
    protected function getEmailFormComponent(): Component
    {
        $campo = parent::getEmailFormComponent();

        return $campo instanceof TextInput ? $campo->autocomplete('username') : $campo;
    }

    public function authenticate(): ?LoginResponse
    {
```

`app/Filament/Pages/Auth/SolicitarRecuperacion.php`, imports (`:13-14`).

ANTES:

```php
use Filament\Facades\Filament;
use Filament\Models\Contracts\FilamentUser;
```

DESPUÉS:

```php
use Filament\Facades\Filament;
use Filament\Forms\Components\TextInput;
use Filament\Models\Contracts\FilamentUser;
use Filament\Schemas\Components\Component;
```

`app/Filament/Pages/Auth/SolicitarRecuperacion.php`, entre las constantes (`:104`) y `request()` (`:106`).

ANTES:

```php
    public const FALLO_DE_ENVIO = 'recuperacion.fallo_de_envio';

    public function request(): void
    {
```

DESPUÉS:

```php
    public const FALLO_DE_ENVIO = 'recuperacion.fallo_de_envio';

    /**
     * El correo, anunciado como el nombre de usuario de la cuenta (WCAG 1.3.5):
     * el de fábrica sale con `autocomplete="on"`. Mismo valor que en el ingreso
     * (Ingresar::getEmailFormComponent), para que el navegador ofrezca la misma
     * casilla en las dos pantallas.
     */
    protected function getEmailFormComponent(): Component
    {
        $campo = parent::getEmailFormComponent();

        return $campo instanceof TextInput ? $campo->autocomplete('username') : $campo;
    }

    public function request(): void
    {
```

El `instanceof TextInput` no es defensivo de más: el padre declara que devuelve `Component`, que no tiene `autocomplete()`, y sin él PHPStan nivel 8 falla.

### 1.3 Verde

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 1 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/AccesibilidadDelIngresoTest.php'
bash "$S/verificar.sh" accesibilidad-ingreso 1 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/RecordarElCorreoNoLaSesionTest.php tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php' 
```

### 1.4 Commit

```bash
git commit --only -m "fix(acceso): el correo del ingreso y de la recuperación se anuncia como username

Filament lo deja en autocomplete=on, que no dice qué dato se pide
(WCAG 1.3.5). En un formulario de acceso el correo es el nombre de
usuario, y es lo que un gestor de contraseñas empareja con
current-password." -- tests/Feature/AccesibilidadDelIngresoTest.php app/Filament/Pages/Auth/Ingresar.php app/Filament/Pages/Auth/SolicitarRecuperacion.php
```

## Tarea 2

**Un solo enlace a la recuperación, alcanzable con el teclado (hallazgo 4, WCAG 3.2.4 y 2.1.1).**

Archivos: `tests/Feature/AccesibilidadDelIngresoTest.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Providers/AppServiceProvider.php`, `app/Providers/Filament/AdminPanelProvider.php`.

### 2.1 Test (rojo)

Agregar al final de `tests/Feature/AccesibilidadDelIngresoTest.php`, tras una línea en blanco:

```php
it('el ingreso tiene un solo enlace a la recuperación', function () {
    $html = (string) $this->get('/admin/login')->assertOk()->getContent();

    $enlaces = adiEnlacesDeRecuperacion($html);

    expect($enlaces)->toHaveCount(1,
        'El ingreso tiene '.count($enlaces).' enlaces a la recuperación: uno solo, o el mismo destino se anuncia dos veces con dos textos.');
});

it('el enlace a la recuperación se alcanza con el teclado', function () {
    $html = (string) $this->get('/admin/login')->assertOk()->getContent();

    foreach (adiEnlacesDeRecuperacion($html) as $enlace) {
        expect(preg_match('/\btabindex="-\d+"/', $enlace))->toBe(0,
            "El enlace a la recuperación está fuera del orden de tabulación: {$enlace}");
    }

    expect(adiEnlacesDeRecuperacion($html))->not->toBeEmpty();
});

it('el enlace a la recuperación es el del panel y trata de usted, como el resto de la pantalla', function () {
    $html = (string) $this->get('/admin/login')->assertOk()->getContent();

    // El de Filament: lleva las clases del componente de enlace, que sí están
    // en la hoja compilada del panel. El inyectado usaba utilidades que no.
    foreach (adiEnlacesDeRecuperacion($html) as $enlace) {
        expect($enlace)->toContain('fi-link')
            ->and($enlace)->not->toContain('text-primary-600');
    }

    expect($html)->toContain(__('filament-panels::auth/pages/login.actions.request_password_reset.label'))
        ->and($html)->not->toContain('¿Olvidaste tu contraseña?');
});
```

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 2 --rojo 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/AccesibilidadDelIngresoTest.php' 
```

Rojo esperado: fallan los tres («tiene 2 enlaces a la recuperación», el `tabindex="-1"` del de Filament y el enlace con `text-primary-600`).

### 2.2 Implementación

`app/Filament/Pages/Auth/Ingresar.php`, imports.

ANTES:

```php
use Illuminate\Auth\SessionGuard;
use Illuminate\Support\Facades\Cookie;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Validation\ValidationException;
```

DESPUÉS:

```php
use Illuminate\Auth\SessionGuard;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\Cookie;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\HtmlString;
use Illuminate\Validation\ValidationException;
```

`app/Filament/Pages/Auth/Ingresar.php`, a continuación de `getEmailFormComponent()` (tarea 1).

ANTES:

```php
        return $campo instanceof TextInput ? $campo->autocomplete('username') : $campo;
    }

    public function authenticate(): ?LoginResponse
    {
```

DESPUÉS:

```php
        return $campo instanceof TextInput ? $campo->autocomplete('username') : $campo;
    }

    /**
     * El enlace a la recuperación, alcanzable con el teclado.
     *
     * El de fábrica lleva `tabindex="-1"`: se ve y se puede pulsar con el
     * mouse, pero Tab lo salta (WCAG 2.1.1). Es el ÚNICO enlace a la
     * recuperación de esta pantalla —el que inyectaba AppServiceProvider se
     * retiró—, así que tiene que estar en el orden de tabulación. Mismo
     * componente y mismo texto que el de Filament, sin el atributo.
     */
    protected function getPasswordFormComponent(): Component
    {
        $campo = parent::getPasswordFormComponent();

        if (! $campo instanceof TextInput || ! filament()->hasPasswordReset()) {
            return $campo;
        }

        return $campo->hint(new HtmlString(Blade::render(
            '<x-filament::link :href="$direccion">{{ $texto }}</x-filament::link>',
            [
                'direccion' => filament()->getRequestPasswordResetUrl(),
                'texto' => __('filament-panels::auth/pages/login.actions.request_password_reset.label'),
            ],
        )));
    }

    public function authenticate(): ?LoginResponse
    {
```

`hint()` es `public function hint(string | Htmlable | Closure | null $hint): static` (`vendor/filament/forms/src/Components/Concerns/HasHint.php`): llamarlo de nuevo reemplaza el del padre. El `Blade::render` es el mismo del vendor (`Login.php:346`) sin `tabindex="-1"` y con la URL y el texto pasados como datos.

`app/Providers/AppServiceProvider.php:289-301`.

ANTES:

```php
        Model::preventLazyLoading(! $this->app->isProduction());

        // Inyección del enlace "¿Olvidaste tu contraseña?" debajo del login de
        // Filament. Apunta a la recuperación DEL PANEL (->passwordReset() en
        // AdminPanelProvider): la del andamio se retiró y su ruta ya no existe.
        if (class_exists(FilamentView::class)) {
            FilamentView::registerRenderHook(
                PanelsRenderHook::AUTH_LOGIN_FORM_AFTER,
                fn (): string => '<div class="mt-3 text-center"><a href="'.route('filament.admin.auth.password-reset.request').'" class="text-sm font-medium text-primary-600 hover:underline dark:text-primary-400">¿Olvidaste tu contraseña?</a></div>',
            );
        }

        $this->limitesDelCatalogo();
```

DESPUÉS:

```php
        Model::preventLazyLoading(! $this->app->isProduction());

        $this->limitesDelCatalogo();
```

Y en los imports del mismo archivo, borrar estas dos líneas (`:18` y `:20`), que quedan sin uso:

```php
use Filament\Support\Facades\FilamentView;
use Filament\View\PanelsRenderHook;
```

`app/Providers/Filament/AdminPanelProvider.php:57-59` (solo el comentario).

ANTES:

```php
            // encenderla no queda NINGUNA forma de recuperar una contraseña, y el
            // enlace «¿Olvidaste tu contraseña?» que AppServiceProvider dibuja
            // debajo del formulario se cae con «Route not defined».
```

DESPUÉS:

```php
            // encenderla no queda NINGUNA forma de recuperar una contraseña, y el
            // enlace a la recuperación que la pantalla de ingreso dibuja junto a
            // la contraseña (Ingresar::getPasswordFormComponent) no aparece.
```

### 2.3 Verde

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 2 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/AccesibilidadDelIngresoTest.php'
bash "$S/verificar.sh" accesibilidad-ingreso 2 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/VidaDeSesionTest.php tests/Feature/GateBeforeUnicoTest.php tests/Feature/CabecerasSeguridadPanelTest.php' 
```

(`VidaDeSesionTest` y `GateBeforeUnicoTest` leen el texto de `AppServiceProvider.php`; `UnaSolaPuertaDeAccesoTest:285` exige que el ingreso siga enlazando a la recuperación.)

### 2.4 Commit

```bash
git commit --only -m "fix(acceso): un solo enlace a la recuperación, alcanzable con el teclado

El ingreso tenía dos: el de Filament, con tabindex=-1, y uno inyectado
por un render hook con clases que no están en la hoja del panel y que
tuteaba (WCAG 3.2.4 y 2.1.1). Queda el de Filament, en el orden de
tabulación." -- tests/Feature/AccesibilidadDelIngresoTest.php app/Filament/Pages/Auth/Ingresar.php app/Providers/AppServiceProvider.php app/Providers/Filament/AdminPanelProvider.php
```

## Tarea 3

**Los tres títulos de las tarjetas de la portada comparten la altura mínima (hallazgo 6).**

Archivos: `tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php` (nuevo), `resources/views/sitio/portada.blade.php`.

### 3.1 Test (rojo)

Crear `tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php` con este contenido exacto (incluye `eapCabecera()`, que usa la tarea 4):

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;

/*
 * Tres defectos de marcado de las páginas públicas, hallados en la misma
 * verificación WCAG 2.2 AA que la del ingreso:
 *
 * - Las tarjetas de «Qué se puede hacer»: el título con enlace mide 44 px (el
 *   enlace lleva `min-h-11`) y el título sin enlace no, así que la tarjeta sin
 *   enlace quedaba 8 px más arriba que sus vecinas. La altura mínima va en el
 *   `<h3>`, igual en las tres.
 * - El cinturón institucional iba suelto en el `<body>`, fuera de `<header>`:
 *   un lector de pantalla no lo encontraba en la región de cabecera (1.3.1).
 *   /instalar ya lo llevaba dentro.
 * - El anillo de foco de los dos enlaces del cinturón se cortaba: miden el alto
 *   entero de la barra y el anillo, separado 2 px hacia afuera, quedaba fuera
 *   de la ventana por arriba y bajo la franja de colores por abajo (2.4.7).
 *   Va hacia adentro.
 */

uses(RefreshDatabase::class);

beforeEach(function () {
    // Mismo motivo que en PortadaTest: el flag estático de Livewire.
    Livewire::flushState();
});

/** Lo que hay entre `<header` y `</header>` (la primera cabecera de la página). */
function eapCabecera(string $html): string
{
    preg_match('#<header\b.*?</header>#s', $html, $m);

    expect($m)->not->toBeEmpty('La página no tiene <header>.');

    return $m[0];
}

it('los tres títulos de las tarjetas comparten la altura mínima, tengan enlace o no', function () {
    config()->set('sitio.portada.servicios', [
        ['titulo' => 'Con enlace', 'descripcion' => 'Uno.', 'ruta' => 'filament.admin.auth.login'],
        ['titulo' => 'Sin enlace', 'descripcion' => 'Dos.', 'ruta' => null],
        ['titulo' => 'Otro con enlace', 'descripcion' => 'Tres.', 'ruta' => 'instalar.formulario'],
    ]);

    $html = (string) $this->get('/')->assertOk()->getContent();

    preg_match('#<section id="servicios".*?</section>#s', $html, $seccion);
    expect($seccion)->not->toBeEmpty();

    preg_match_all('#<h3 class="([^"]*)"#', $seccion[0], $titulos);

    expect($titulos[1])->toHaveCount(3);

    foreach ($titulos[1] as $clases) {
        expect(preg_split('/\s+/', $clases))->toContain('min-h-11');
    }

    // Las tres iguales: si la altura depende de que haya enlace, se desalinean.
    expect(array_values(array_unique($titulos[1])))->toHaveCount(1);

    // Sin enlace sigue sin haber un <a> vacío.
    expect(substr_count($seccion[0], '<a '))->toBe(2);
});
```

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 3 --rojo 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php' 
```

Rojo esperado: «Failed asserting that an array contains 'min-h-11'».

### 3.2 Implementación

`resources/views/sitio/portada.blade.php:30-31`.

ANTES:

```blade
                <li class="rounded-lg border border-borde bg-superficie p-5">
                    <h3 class="text-lg font-medium">
```

DESPUÉS:

```blade
                <li class="rounded-lg border border-borde bg-superficie p-5">
                    {{-- La altura mínima va en el <h3>, tenga enlace o no: si solo la
                         lleva el enlace, la tarjeta sin enlace queda 8 px más arriba. --}}
                    <h3 class="flex min-h-11 items-center text-lg font-medium">
```

El enlace de `:33` conserva sus clases (`inline-flex min-h-11 items-center …`): dentro de un `<h3>` de 44 px sigue midiendo 44 px. No se toca nada más de la vista.

### 3.3 Verde

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 3 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php'
bash "$S/verificar.sh" accesibilidad-ingreso 3 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio/PortadaTest.php' 
```

### 3.4 Commit

```bash
git commit --only -m "fix(portada): los títulos de las tarjetas comparten la altura mínima

La llevaba solo el enlace, así que la tarjeta sin enlace quedaba 8 px
más arriba que sus vecinas. Ahora va en el h3." -- tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php resources/views/sitio/portada.blade.php
```

## Tarea 4

**El cinturón institucional dentro de `<header>` y su anillo de foco hacia adentro (hallazgo 7, WCAG 1.3.1 y 2.4.7).**

Archivos: `tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php`, `resources/views/components/sitio/layout.blade.php`, `resources/views/components/sitio/cabecera.blade.php`, `resources/views/components/sitio/cinturon.blade.php`.

### 4.1 Test (rojo)

Agregar al final de `tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php`, tras una línea en blanco:

```php
it('el cinturón institucional va dentro de la cabecera de la portada', function () {
    $html = (string) $this->get('/')->assertOk()->getContent();

    // Una sola cabecera de página: el cinturón y la barra del sistema juntos.
    expect(substr_count($html, '<header'))->toBe(1);

    $cabecera = eapCabecera($html);

    expect($cabecera)->toContain('bg-gob-petroleo-oscuro')
        ->and($cabecera)->toContain('Municipalidad de Graneros')
        ->and($cabecera)->toContain('class="muni-gob-stripe"')
        ->and($cabecera)->toContain('<nav aria-label="Principal"');

    // La cabecera va antes del contenido, y las franjas siguen siendo dos
    // (cinturón y pie): BrandingMunicipalTest lo exige.
    expect(strpos($html, '</header>'))->toBeLessThan(strpos($html, '<main id="contenido"'))
        ->and(substr_count($html, 'class="muni-gob-stripe"'))->toBe(2);
});

it('el cinturón institucional va dentro de la cabecera de /instalar', function () {
    $html = (string) $this->get('/instalar')->assertOk()->getContent();

    expect(substr_count($html, '<header'))->toBe(1)
        ->and(eapCabecera($html))->toContain('bg-gob-petroleo-oscuro')
        ->and(eapCabecera($html))->toContain('class="muni-gob-stripe"');
});

it('el anillo de foco de los enlaces del cinturón va hacia adentro', function (string $ruta) {
    $cabecera = eapCabecera((string) $this->get($ruta)->assertOk()->getContent());

    preg_match_all('#<a\b[^>]*href="https://www\.municipalidadgraneros\.cl/"[^>]*>#', $cabecera, $enlaces);

    expect($enlaces[0])->toHaveCount(2);

    foreach ($enlaces[0] as $enlace) {
        expect($enlace)->toContain('focus-visible:-outline-offset-2');
    }
})->with(['/', '/instalar']);
```

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 4 --rojo 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php' 
```

Rojo esperado: fallan «el cinturón institucional va dentro de la cabecera de la portada» y los dos casos de «el anillo de foco de los enlaces del cinturón va hacia adentro». «…dentro de la cabecera de /instalar» ya pasa: es un candado de lo que `/instalar` hace bien, no un test rojo.

### 4.2 Implementación

`resources/views/components/sitio/layout.blade.php:24-27`.

ANTES:

```blade
    {{-- Identidad de la Municipalidad de Graneros arriba de todo (x-sitio.cinturon). --}}
    <x-sitio.cinturon :sistema="config('sitio.nombre')" />
    <x-sitio.cabecera />
    <main id="contenido" tabindex="-1">
```

DESPUÉS:

```blade
    {{-- Una sola cabecera de página: la identidad de la Municipalidad de
         Graneros arriba de todo (x-sitio.cinturon) y la barra del sistema. El
         cinturón iba suelto en el <body>, fuera de la región de cabecera. --}}
    <header>
        <x-sitio.cinturon :sistema="config('sitio.nombre')" />
        <x-sitio.cabecera />
    </header>
    <main id="contenido" tabindex="-1">
```

`resources/views/components/sitio/cabecera.blade.php`: la raíz deja de ser `<header>` (HTML no admite un `<header>` dentro de otro) y pasa a `<div>`. Tres cambios.

ANTES (`:1-2`):

```blade
{{--
    Cabecera del sitio público. Sin menú desplegable: los enlaces son pocos y
```

DESPUÉS:

```blade
{{--
    Barra del sistema en la cabecera del sitio público. El <header> lo pone el
    layout, que envuelve el cinturón institucional y esta barra. Sin menú desplegable: los enlaces son pocos y
```

ANTES (`:12`):

```blade
<header class="bg-acento-profundo text-barra-texto">
```

DESPUÉS:

```blade
<div class="bg-acento-profundo text-barra-texto">
```

ANTES (`:22-24`):

```blade
        </nav>
    </div>
</header>
```

DESPUÉS:

```blade
        </nav>
    </div>
</div>
```

`resources/views/components/sitio/cinturon.blade.php`. Tres cambios.

ANTES (`:15-16`, comentario):

```blade
    El anillo de foco dentro de la barra es el realce claro: el acento sobre el
    petróleo profundo desaparece. Enlaces de 44 px de alto: /instalar se usa en
```

DESPUÉS:

```blade
    El anillo de foco dentro de la barra es el realce claro: el acento sobre el
    petróleo profundo desaparece. Va hacia ADENTRO (`-outline-offset-2`): los
    enlaces miden el alto entero de la barra y un anillo separado hacia afuera
    quedaba fuera de la ventana por arriba y bajo la franja por abajo. Enlaces de 44 px de alto: /instalar se usa en
```

ANTES (`:22`):

```blade
        <a href="https://www.municipalidadgraneros.cl/" class="inline-flex min-h-11 items-center gap-2 hover:underline focus-visible:outline-(--marca-realce-claro)">
```

DESPUÉS:

```blade
        <a href="https://www.municipalidadgraneros.cl/" class="inline-flex min-h-11 items-center gap-2 hover:underline focus-visible:outline-(--marca-realce-claro) focus-visible:-outline-offset-2">
```

ANTES (`:31`):

```blade
        <a href="https://www.municipalidadgraneros.cl/" class="hidden min-h-11 items-center text-xs text-barra-texto-suave hover:text-barra-texto hover:underline focus-visible:outline-(--marca-realce-claro) min-[480px]:inline-flex">
```

DESPUÉS:

```blade
        <a href="https://www.municipalidadgraneros.cl/" class="hidden min-h-11 items-center text-xs text-barra-texto-suave hover:text-barra-texto hover:underline focus-visible:outline-(--marca-realce-claro) focus-visible:-outline-offset-2 min-[480px]:inline-flex">
```

`focus-visible:-outline-offset-2` es una utilidad de Tailwind 4 (el repo tiene 4.3.3): compila a `.focus-visible\:-outline-offset-2:focus-visible { outline-offset: calc(2px * -1); }`. `resources/css/sitio.css` ya lee esta carpeta (`@source '../views/components/sitio'`, `:24`), así que no hay que tocar la hoja. `/instalar` no cambia de marcado: ya envuelve el cinturón en `<header>` y recibe el anillo corregido por el componente. No se agrega una tercera franja `muni-gob-stripe`: sigue habiendo dos por página.

### 4.3 Verde

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 4 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php'
bash "$S/verificar.sh" accesibilidad-ingreso 4 'tools/dev/test-aislado.sh accesibilidad_ingreso tests/Feature/Sitio' 
```

### 4.4 Commit

```bash
git commit --only -m "fix(sitio): el cinturón institucional va dentro de header y su foco no se corta

Iba suelto en el body, fuera de la región de cabecera (WCAG 1.3.1), y
el anillo de foco de sus dos enlaces quedaba fuera de la ventana y bajo
la franja de colores (2.4.7). Una sola cabecera por página y el anillo
hacia adentro." -- tests/Feature/Sitio/EstructuraAccesibleDeLaPortadaTest.php resources/views/components/sitio/layout.blade.php resources/views/components/sitio/cabecera.blade.php resources/views/components/sitio/cinturon.blade.php
```

## Tarea 5

**Historial.**

Archivo: `CHANGELOG.md`, al final de la sección `### Accesibilidad y rendimiento` de `## Sin publicar` (`CHANGELOG.md:200-206`). Ningún test del repo valida el historial ni `VERSION`; no se toca `VERSION`.

ANTES:

```markdown
- **Medido**: LCP 668 ms en el escritorio, CLS 0,000.
```

DESPUÉS:

```markdown
- **Medido**: LCP 668 ms en el escritorio, CLS 0,000.
- **El ingreso y la portada, tras una verificación WCAG 2.2 AA en navegador real**: el correo
  del ingreso y de la recuperación se anuncia como `autocomplete="username"` (salía `on`); queda
  un solo enlace a la recuperación y se alcanza con Tab (había dos: el de Filament, fuera del
  orden de tabulación, y uno inyectado sin estilos que tuteaba); los tres títulos de las
  tarjetas de la portada comparten la altura mínima; y el cinturón institucional va dentro de
  `<header>`, con el anillo de foco de sus enlaces hacia adentro para que no se corte.
```

```bash
bash "$S/verificar.sh" accesibilidad-ingreso 5 'grep -q "autocomplete=\"username\"" CHANGELOG.md'
git commit --only -m "docs(historial): accesibilidad del ingreso y de la portada" -- CHANGELOG.md
```

## Verificación final

El `Makefile` del repo no tiene `check`; el cierre es lo que corre `.github/workflows/ci.yml` (Pint, PHPStan nivel 8 sin baseline, Pest) más los dos escáneres.

```bash
bash "$S/verificar.sh" accesibilidad-ingreso final './vendor/bin/pint --test'
bash "$S/verificar.sh" accesibilidad-ingreso final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" accesibilidad-ingreso final 'tools/dev/test-aislado.sh accesibilidad_ingreso'
bash "$S/verificar.sh" accesibilidad-ingreso final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" accesibilidad-ingreso final 'universal-pattern-detector --with-semgrep --base origin/develop .' 
```

Si el stack con los assets compilados está disponible, además (no bloquea si no lo está; se reporta como no corrido):

```bash
bash "$S/verificar.sh" accesibilidad-ingreso final 'cd e2e && npx playwright test accesibilidad sitio --reporter=line' 
```

## Criterios de aceptación

1. `/admin/login` y `/admin/password-reset/request` sirven el correo con `autocomplete="username"`; la contraseña conserva `autocomplete="current-password"`.
2. El HTML de `/admin/login` tiene **exactamente un** `<a>` hacia `route('filament.admin.auth.password-reset.request')`, sin `tabindex` negativo, con la clase `fi-link` y el texto de la traducción de Filament; no aparece «¿Olvidaste tu contraseña?» ni el render hook `AUTH_LOGIN_FORM_AFTER` en `AppServiceProvider`.
3. En la portada, los tres `<h3>` de `#servicios` tienen la misma lista de clases y esa lista incluye `min-h-11`; la tarjeta sin `ruta` sigue sin `<a>`.
4. `/` e `/instalar` tienen un solo `<header>`, y dentro van el cinturón (`bg-gob-petroleo-oscuro`), su franja y, en `/`, el `<nav aria-label="Principal">`; cada página sigue teniendo exactamente dos `class="muni-gob-stripe"`.
5. Los dos enlaces del cinturón llevan `focus-visible:-outline-offset-2`.
6. Los 10 tests nuevos pasan; `tests/Feature/Sitio/*`, `UnaSolaPuertaDeAccesoTest`, `VidaDeSesionTest`, `GateBeforeUnicoTest` y el resto de la suite siguen en verde.
7. Pint y PHPStan nivel 8 limpios; los dos escáneres sin hallazgos altos.
8. Cinco commits locales, uno por tarea, en español y sin atribución a ninguna IA. Sin push.
9. Queda pendiente para quien revise con navegador (no lo hace el constructor): en `/admin/login`, Tab recorre correo → enlace de recuperación → contraseña → «Recordarme» → «Entrar»; en `/`, el anillo de los dos enlaces del cinturón se ve entero (`outline-offset: -2px`) en claro y oscuro, escritorio y 390 px, y las tres tarjetas quedan alineadas.

## Fuera de alcance

- **Hallazgos 1, 2 y 5** (foco del botón «Entrar», borde de campos y casilla, objetivos táctiles): son del tema, van en el plan `foco-y-bordes` del paquete `laravel-muni-ui` y llegan a este sistema solo cuando suba de `^0.19` y republique `public/vendor/muni-ui/filament.css`. Esa subida exige `composer` y no entra acá. No parchearlos en `public/css/panel.css`.
- `public/vendor/muni-ui/filament.css`, `composer.json`, `composer.lock` y `vendor/`.
- El texto «¿Ha olvidado su contraseña?» (es la traducción de Filament) y cualquier otro texto de las pantallas de acceso.
- La pantalla de restablecer (`/admin/password-reset/reset`), el segundo factor y la lógica de `Ingresar` y `SolicitarRecuperacion` (limitadores, cookie del correo, tope por cuenta).
- `resources/views/instalar/pagina.blade.php` y `resources/css/sitio.css`.
- Los specs de Playwright (`e2e/tests/*`): no se agregan ni se cambian.
- Levantar el stack Docker o instalar dependencias: si faltan, se reporta el bloqueo.
- Publicar: sin push, sin PR, sin despliegue.

PLAN_LISTO
