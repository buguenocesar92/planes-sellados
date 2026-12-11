## Datos de cliente: no

Copia literal del plan sellado `portal-a11y-medias-r2` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: accesibilidad de la pantalla MFA, del formulario de contacto y de la navegación de la app del cliente (r2)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-a11y` · rama
`feature/portal-a11y-medias`, creada desde `origin/develop` (7d02937). Viene de los tres hallazgos MEDIOS de
accesibilidad de la auditoría del 1-dic (`~/Dev/reports/personal/auditoria-hefesto-hefesto-portal-20261201.md`,
A1, A2 y A3). A1 también cierra, para este repo, el ítem transversal «Pantalla de MFA sin error accesible»
(`auditoria-hefesto-medias-tablero-20261201.md:9`). El portal no usa el `otp-input` del kit: su arreglo va en
hefesto-laravel-ui y lo lleva otra sesión. Meta: WCAG 2.2 AA, con texto ≥ 4,5:1, componentes de interfaz ≥ 3:1,
foco visible y errores descritos en texto y asociados al campo.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests PHP corren con
  `~/.local/state/portal-a11y/pest.sh [args de pest]`.
- No cambies dependencias (`composer.json`, `package.json` ni sus lock).


## Ronda r2 (por qué existe)

r2 de `portal-a11y-medias`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/portal-a11y-medias-r2/verificacion.txt`: registra con `verificar.sh portal-a11y-medias-r2 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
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

Verificado en este worktree, sobre 7d02937.

- **A1: la pantalla del segundo factor (`/verificar-mfa`, `routes/web.php:85-92`) queda fuera del sistema accesible.**
  - `resources/views/livewire/verificar-mfa.blade.php:2-131`: un bloque `<style>` propio con colores fijos
    (`#38bdf8`, `#94a3b8`, `#f87171`, `rgba(...)`). Solo hay modo oscuro y no usa los tokens `--hs-*`.
  - `:45-61`: el input lleva `outline: none` y su foco es solo un cambio de borde más un `box-shadow` al 20 %. El
    propio archivo mide ese anillo en ~1,55:1 (`:105-107`).
  - `:134`: el título es `<h2>`. No hay ningún `<h1>` ni `<main>`.
  - `:172`: el input no tiene `aria-describedby` ni `aria-invalid`.
  - `:173-175`: el error es `<div class="error-message">`, sin `id`, sin `role` y sin el prefijo «Error:». Un
    lector de pantalla no lo anuncia ni lo asocia al campo (WCAG 1.3.1, 3.3.1 y 4.1.3).
  - `:178`: el botón «Verificar Código» usa `wire:loading.attr="disabled"`. Al enviar, el botón pierde el foco y
    este cae al `<body>`. El botón de reenvío (`:185-197`) ya evita ese problema con `aria-disabled`.
  - `:199-209`: el aviso de reenvío y el bloque del simulador también usan colores fijos.
  - `resources/views/layouts/app.blade.php:6`: `<title>` vale «Seguridad», un texto genérico (2.4.2). En `:7` carga
    `app.css` y no `sitio.css`. En `:8-20` el fondo es un degradado oscuro fijo que ignora
    `prefers-color-scheme`. Este layout solo lo usa `VerificarMfa::render()` (`app/Livewire/VerificarMfa.php:269`).
  - `resources/css/sitio.css:31-36`: la hoja usa `source(none)` y solo escanea `views/sitio`, `components/sitio`,
    `cuenta` y `components/cuenta`. Si la vista MFA pasa a clases de Tailwind, hay que agregarla como `@source`.
  - `resources/views/components/cuenta/campo.blade.php:5-29` ya resuelve el patrón accesible: ayuda y error con
    `id`, `aria-describedby`, `aria-invalid` y el prefijo «Error:». La vista MFA lo copia, adaptado a `wire:model`.
  - Restricciones que hay que conservar:
    - `tests/Feature/PoliticaDeContenidoTest.php:249-268` exige que la ruta se sirva con la política del panel y
      `assertOk()`. No se tocan los middlewares de la ruta.
    - El layout sigue siendo de Livewire, con `@livewireStyles` y `@livewireScripts`. Por eso **no** se monta en
      `x-cuenta.layout`: es un componente Blade sin los assets de Livewire, y la inyección automática no lleva el
      nonce de la CSP.
  - `tests/Feature/EstiloDeVerificarMfaTest.php` exige que la vista tenga un bloque `<style>` (`:26-29`). Con este
    arreglo el bloque desaparece, y la nueva prueba es más estricta: ningún `<style>`. Ese test se borra.
- **A2: el contorno de los campos de contacto queda por debajo de 3:1.**
  - `resources/views/contacto/formulario.blade.php:18`: `$clase` usa `border border-borde`, y la usan los cuatro
    inputs (`:72`) y el textarea (`:83`). La casilla de privacidad lleva `border-borde` en `:100`.
  - `border-borde` → `--sitio-borde` → `--hs-linea` (`sitio.css:84` y `:111`; `hefesto-identidad.css:42` y `:91`).
  - Contraste calculado con la fórmula WCAG sobre los valores de `hefesto-identidad.css`:

    | Token | Claro, sobre fondo `#ffffff` | Claro, sobre panel `#f3f5f7` | Oscuro, sobre fondo `#101110` | Oscuro, sobre panel `#191b19` |
    |---|---|---|---|---|
    | `--hs-linea` | 1,33:1 | 1,21:1 | 1,55:1 | 1,42:1 |
    | `--hs-atenuado` | 6,29:1 | 5,75:1 | 7,77:1 | 7,11:1 |
    | `--hs-linea-control` | 3,73:1 | 3,42:1 | 4,55:1 | 4,16:1 |

    Los valores de `--hs-atenuado` son `#566170` en claro y `#a5a79e` en oscuro.
  - El fondo del campo (`bg-superficie`, el panel) contra el lienzo mide 1,08:1, así que el borde es lo único que
    delimita el control.
  - Se usa `border-atenuado`, el mismo de `x-cuenta.campo` (`campo.blade.php:24`) y del asistente
    (`components/sitio/asistente.blade.php:55`). Hay dos razones:
    - la clase ya se genera, porque esas vistas están en un `@source`;
    - las vistas de `contacto/` **no** están en ningún `@source` (hallazgo BAJO A4, fuera de alcance). Una clase
      que solo existiera en contacto no llegaría al CSS compilado.
- **A3: la app del cliente (Inertia) no mueve el foco ni anuncia el cambio de página.**
  - `resources/js/consola/app.tsx:52-92`: no hay `router.on('navigate')` ni nada equivalente.
  - Los dos marcos se vuelven a montar en cada página y traen `<main id="contenido" tabIndex={-1}>`:
    `components/app/MarcoDelCliente.tsx:220` y `components/ui/Marco.tsx:166`. Nadie los enfoca. El enlace pulsado
    desaparece y el foco cae al `<body>` (WCAG 2.4.3).
  - La región `aria-live` de `MarcoDelCliente.tsx:222` se monta y desmonta con el marco, así que no sirve para
    anunciar la página nueva. La región tiene que vivir fuera de la raíz de React.
  - Los sondeos (`lib/usePolling*.ts`, por ejemplo `usePollingDelProgreso.ts:22`, con
    `router.reload({ only: [...] })`) también son visitas de Inertia. Si el arreglo reaccionara a cada `navigate`,
    les robaría el foco a quienes están escribiendo. Solo hay que actuar cuando cambia la pantalla: otra ruta u
    otro componente.
  - `@inertiajs/core` 3.x tipa el evento `navigate` con `detail.page` (`url`, `component`).
  - Vitest con jsdom ya está configurado (`vitest.config.ts`, `package.json`, `"test:js": "vitest run"`) y hay
    pruebas en `resources/js/consola/lib/*.test.ts`.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: A1 y A2 son cambios de marcado y clases, y A3 solo se suscribe al evento `navigate` que Inertia ya publica.
- La lógica de A3 va en una función pura con la suscripción inyectada, para poder probarla sin Inertia. No hace
  falta ninguna jerarquía de clases.

## Tarea 1: pantalla MFA con los tokens del sitio, error asociado y anunciado (A1)

### Test de aceptación (archivo nuevo `tests/Feature/VerificarMfaAccesibleTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Livewire\VerificarMfa;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * A1 (auditoría 1-dic): la pantalla del segundo factor usa los tokens del sitio
 * (claro y oscuro), tiene título propio, un h1 y un main, y el error del código
 * queda asociado al campo y se anuncia.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', true);
    config()->set('mfa.show_code', false);

    $this->usuario = User::factory()->create();
    $this->usuario->forceFill([
        'two_factor_code' => '123456',
        'two_factor_expires_at' => now()->addMinutes(10),
    ])->save();

    RateLimiter::clear('mfa:'.$this->usuario->getAuthIdentifier());
    $this->actingAs($this->usuario);
});

it('sin error, el campo se describe con su ayuda y no se marca inválido', function () {
    $html = livewire(VerificarMfa::class)->html();

    expect($html)->toMatch('/<p id="code-ayuda"[^>]*>/')
        ->and($html)->toMatch('/<input[^>]*id="code"[^>]*aria-describedby="code-ayuda"/')
        ->and($html)->not->toContain('aria-invalid="true"')
        ->and($html)->not->toContain('id="code-error"');
});

it('un código equivocado queda asociado al campo, dicho en texto y anunciado', function () {
    $html = livewire(VerificarMfa::class)
        ->set('code', '000000')
        ->call('verificar')
        ->assertHasErrors('code')
        ->html();

    expect($html)->toMatch('/<input[^>]*id="code"[^>]*aria-describedby="code-ayuda code-error"/')
        ->and($html)->toMatch('/<input[^>]*id="code"[^>]*aria-invalid="true"/')
        ->and($html)->toMatch('/<p id="code-error" role="alert"[^>]*>\s*Error: El código ingresado es incorrecto o ha expirado\./u');
});

it('enviar el código no suelta el foco', function () {
    $html = livewire(VerificarMfa::class)->html();

    expect($html)->toMatch('/<button type="submit"[^>]*wire:loading\.attr="aria-disabled"/')
        ->and($html)->not->toContain('wire:loading.attr="disabled"');
});

it('la página tiene título propio, un único h1 y un main enfocable', function () {
    Role::findOrCreate('super_admin', 'web');
    $this->usuario->assignRole('super_admin');

    $html = (string) $this->get('/verificar-mfa')->assertOk()->getContent();

    expect($html)->toContain('<title>Verificación en dos pasos · '.e((string) config('sitio.nombre')).'</title>')
        ->and($html)->not->toContain('<title>Seguridad</title>')
        ->and($html)->toContain('<meta name="color-scheme" content="light dark">')
        ->and($html)->toMatch('/<main id="contenido" tabindex="-1"/')
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and($html)->toMatch('/<h1[^>]*>\s*Verificación en dos pasos\s*<\/h1>/u');
});

it('la pantalla y su layout no traen colores ni estilos propios: usan los tokens del sitio', function () {
    $vista = (string) file_get_contents(resource_path('views/livewire/verificar-mfa.blade.php'));
    $layout = (string) file_get_contents(resource_path('views/layouts/app.blade.php'));

    foreach (['vista' => $vista, 'layout' => $layout] as $nombre => $fuente) {
        expect($fuente)->not->toContain('<style', "{$nombre}: no lleva bloque <style>")
            ->and($fuente)->not->toMatch('/\sstyle="/', "{$nombre}: no lleva atributos style")
            ->and($fuente)->not->toMatch('/#[0-9a-fA-F]{3,8}\b/', "{$nombre}: no lleva colores hexadecimales")
            ->and($fuente)->not->toMatch('/\brgba?\(/', "{$nombre}: no lleva colores rgb()");
    }

    expect($layout)->toContain("@vite('resources/css/sitio.css')")
        ->and($layout)->toContain('@livewireStyles')
        ->and($layout)->toContain('@livewireScripts');

    foreach (['border-atenuado', 'text-peligro', 'focus-visible:outline-foco', 'bg-acento', 'text-sobre-acento', 'text-atenuado'] as $token) {
        expect($vista)->toContain($token);
    }
});

it('sitio.css genera las clases de la pantalla MFA y de su layout', function () {
    $css = (string) file_get_contents(resource_path('css/sitio.css'));

    expect($css)->toContain("@source '../views/livewire/verificar-mfa.blade.php';")
        ->and($css)->toContain("@source '../views/layouts/app.blade.php';");
});
```

Rojo:
`bash $S/verificar.sh portal-a11y-medias 1 --rojo '~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/VerificarMfaAccesibleTest.php'`

### Cambio

1. `resources/views/layouts/app.blade.php`: reescribir el layout para que use la hoja del sitio y siga siendo un
   layout de Livewire.
   - `<html lang="es">`, `<meta name="color-scheme" content="light dark">` y
     `<meta name="robots" content="noindex, nofollow">`.
   - `<title>{{ $title ?? 'Verificación en dos pasos' }} · {{ config('sitio.nombre') }}</title>` y el favicon igual
     que en `x-cuenta.layout`.
   - `@vite('resources/css/sitio.css')` (ya no `app.css`), más `@livewireStyles` y `@livewireScripts`.
   - `<body class="min-h-full bg-lienzo font-sans text-tinta antialiased">` y
     `<main id="contenido" tabindex="-1" class="mx-auto max-w-md px-4 pb-12 pt-12">{{ $slot }}</main>`.
   - Sin `<style>`, sin degradado y sin colores fijos. No se agrega la cabecera del sitio: mientras falte el segundo
     factor, la pantalla no ofrece salidas.
2. `app/Livewire/VerificarMfa.php:269`: `->layout('layouts.app')->title('Verificación en dos pasos')`.
3. `resources/views/livewire/verificar-mfa.blade.php`: borrar el bloque `<style>` (`:2-131`) y todos los
   `style="..."` en línea. Rehacer el marcado con las clases del sitio:
   - Encabezado: `<h1 class="text-3xl font-semibold tracking-tight">Verificación en dos pasos</h1>`. Reemplaza al
     `<h2>`, y es el único h1 de la página.
   - La región `role="status"` y sus textos se conservan tal cual, con `class="mt-4 text-atenuado"` en los `<p>`.
   - Etiqueta: `<label for="code" class="mt-6 block font-medium">Código de verificación</label>`.
   - Ayuda: `<p id="code-ayuda" class="mt-1 text-sm text-atenuado">Son 6 dígitos y te los enviamos por correo.</p>`.
   - Input: se conservan `type`, `id`, `wire:model`, `maxlength`, `inputmode`, `autocomplete`, `required` y
     `x-on:mfa-reenviado.window`. Se agregan, en este orden y **después** de `id="code"` (el test lo exige):
     - `aria-describedby="code-ayuda"`, o `"code-ayuda code-error"` cuando hay error;
     - `aria-invalid="true"`, solo cuando hay error;
     - `class="mt-2 block min-h-11 w-full rounded-md border border-atenuado bg-superficie px-3 text-center text-xl tracking-[0.25em] text-tinta focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco"`.
     Sin `outline: none`.
   - Error: `@error('code') <p id="code-error" role="alert" class="mt-2 text-sm font-medium text-peligro">Error: {{ $message }}</p> @enderror`.
     El `role` va inmediatamente después del `id`, como pide el test.
   - Botón de envío:
     `<button type="submit" wire:loading.attr="aria-disabled" wire:target="verificar" class="mt-6 inline-flex min-h-11 w-full items-center justify-center rounded-md bg-acento px-5 font-medium text-sobre-acento hover:bg-acento-fuerte focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco aria-disabled:cursor-progress aria-disabled:opacity-70">Verificar código</button>`.
     El tope real está en el servidor, así que un doble envío no rompe nada: es la misma razón que ya está escrita
     para el botón de reenvío.
   - Botón de reenvío: misma lógica de hoy, con
     `class="mt-4 inline-flex min-h-11 w-full items-center justify-center rounded-md border border-atenuado px-5 font-medium text-tinta focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco aria-disabled:cursor-progress aria-disabled:opacity-70"`.
   - Aviso de reenvío: `<p role="alert" class="mt-2 text-sm font-medium text-peligro">Error: {{ $avisoDeReenvio }}</p>`.
   - Simulador (solo con `mfa.show_code`):
     `<div class="mt-8 rounded-md border border-borde-2 bg-superficie p-4 text-sm text-tinta">`, con el código en
     `<strong class="mt-1 block text-base tracking-widest">` y la nota en `text-atenuado`.
   - Los comentarios Blade que explican decisiones (`autocomplete`, `aria-disabled` y los demás) se conservan. El
     comentario de `:15-19` se borra junto con el `<style>`.
4. `resources/css/sitio.css`: agregar junto a los `@source` de `:33-36` estas dos líneas:
   `@source '../views/livewire/verificar-mfa.blade.php';` y `@source '../views/layouts/app.blade.php';`.
5. Borrar `tests/Feature/EstiloDeVerificarMfaTest.php`. Exigía el bloque `<style>` que esta tarea elimina, y la
   prueba nueva lo reemplaza con una exigencia más estricta.
6. No tocar `routes/web.php`, porque los middlewares y la CSP del panel se quedan igual. Tampoco tocar
   `SegundoFactorPorCorreo` ni las reglas de topes.

Verificación (cada una por `verificar.sh portal-a11y-medias 1 '<comando>'`):
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/VerificarMfaAccesibleTest.php` → 0.
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh --filter=Mfa tests/Feature` → 0.
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/PoliticaDeContenidoTest.php tests/Feature/PantallasAutenticadasSinCacheTest.php tests/Feature/Sitio/PaletaHefestoStudioTest.php` → 0.

## Tarea 2: borde de control de 3:1 en el formulario de contacto (A2)

### Test de aceptación (archivo nuevo `tests/Feature/Contacto/BordeDeLosCamposTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

/**
 * A2 (auditoría 1-dic): el contorno de los campos de contacto es lo único que
 * delimita el control (el fondo del campo contra el lienzo mide 1,08:1), así que
 * tiene que llegar a 3:1 (WCAG 1.4.11) en claro y en oscuro. Se calcula sobre
 * los valores reales de hefesto-identidad.css, no sobre una tabla anotada.
 */
it('los campos de contacto usan border-atenuado y ya no border-borde', function () {
    $vista = (string) file_get_contents(resource_path('views/contacto/formulario.blade.php'));

    preg_match('/\$clase = \'([^\']*)\'/', $vista, $clase);

    expect($clase[1] ?? null)->not->toBeNull('no encontré $clase en la vista')
        ->and($clase[1])->toMatch('/(^|\s)border-atenuado(\s|$)/')
        ->and($clase[1])->not->toMatch('/(^|\s)border-borde(\s|$)/');

    preg_match('/<input id="acepta_privacidad"[\s\S]*?class="([^"]*)"/', $vista, $casilla);

    expect($casilla[1] ?? null)->not->toBeNull('no encontré la casilla de privacidad')
        ->and($casilla[1])->toMatch('/(^|\s)border-atenuado(\s|$)/')
        ->and($casilla[1])->not->toMatch('/(^|\s)border-borde(\s|$)/');
});

it('border-atenuado resuelve a --hs-atenuado', function () {
    $sitio = (string) file_get_contents(resource_path('css/sitio.css'));

    expect($sitio)->toMatch('/--color-atenuado:\s*var\(--sitio-atenuado\);/')
        ->and($sitio)->toMatch('/--sitio-atenuado:\s*var\(--hs-atenuado\);/');
});

it('el borde de control llega a 3:1 contra el lienzo y contra el fondo del campo, en claro y en oscuro', function (string $marcador) {
    $css = (string) file_get_contents(resource_path('css/hefesto-identidad.css'));
    $inicio = strpos($css, "/* {$marcador} */");
    $fin = strpos($css, "/* FIN-{$marcador} */");
    expect($inicio)->not->toBeFalse()->and($fin)->not->toBeFalse();

    preg_match_all('/--hs-([a-z0-9-]+):\s*(#[0-9a-f]{6})/', substr($css, $inicio, $fin - $inicio), $m, PREG_SET_ORDER);
    $paleta = array_column($m, 2, 1);

    $luminancia = function (string $hex): float {
        $hex = ltrim($hex, '#');
        $canal = fn (float $v): float => $v <= 0.03928 ? $v / 12.92 : (($v + 0.055) / 1.055) ** 2.4;

        return 0.2126 * $canal(hexdec(substr($hex, 0, 2)) / 255)
            + 0.7152 * $canal(hexdec(substr($hex, 2, 2)) / 255)
            + 0.0722 * $canal(hexdec(substr($hex, 4, 2)) / 255);
    };
    $contraste = function (string $a, string $b) use ($luminancia): float {
        [$la, $lb] = [$luminancia($a), $luminancia($b)];

        return (max($la, $lb) + 0.05) / (min($la, $lb) + 0.05);
    };

    foreach (['fondo', 'panel'] as $fondo) {
        expect(round($contraste($paleta['atenuado'], $paleta[$fondo]), 2))->toBeGreaterThanOrEqual(3.0,
            "{$marcador}: --hs-atenuado sobre --hs-{$fondo} no llega a 3:1");
    }

    // El token viejo NO llegaba: si alguien lo «arregla» subiendo --hs-linea, este caso avisa que
    // cambió el supuesto del hallazgo (y entonces hay que revisar todo lo que usa border-borde).
    expect(round($contraste($paleta['linea'], $paleta['fondo']), 2))->toBeLessThan(3.0);
})->with(['IDENTIDAD-HEFESTO-CLARO', 'IDENTIDAD-HEFESTO-OSCURO']);
```

Rojo:
`bash $S/verificar.sh portal-a11y-medias 2 --rojo '~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/Contacto/BordeDeLosCamposTest.php'`

Hoy el rojo sale del primer caso. Los otros dos ya pasan: dejan fijado el supuesto del contraste, y eso es lo
esperado.

### Cambio

1. `resources/views/contacto/formulario.blade.php:18`: en `$clase`, cambiar `border-borde` por `border-atenuado`.
   El resto de la cadena no cambia.
2. Mismo archivo, `:100` (casilla de privacidad, `<input id="acepta_privacidad" ...>` en `:97`): cambiar
   `border-borde` por `border-atenuado`. El `class=` tiene que seguir siendo el primer `class=` después de
   `id="acepta_privacidad"`, como ya está. No reordenar atributos.
3. El borde del resumen de errores (`:33`, `role="alert"`) no es un control y se queda como está.
4. No tocar `sitio.css` ni `hefesto-identidad.css`.

Verificación (cada una por `verificar.sh portal-a11y-medias 2 '<comando>'`):
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/Contacto/BordeDeLosCamposTest.php` → 0.
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/Contacto` → 0.

## Tarea 3: la app del cliente enfoca el contenido y anuncia la pantalla nueva (A3)

### Test de aceptación (archivo nuevo `resources/js/consola/lib/anuncioDeNavegacion.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { anunciarCambiosDePagina, type PaginaVisitada } from '@/consola/lib/anuncioDeNavegacion';

/*
 * A3 (auditoría 1-dic): tras una visita de Inertia el marco se vuelve a montar,
 * el enlace pulsado desaparece y el foco caía al <body>. Ahora el foco va al
 * <main id="contenido"> de la pantalla nueva y una región viva PERSISTENTE
 * (fuera de la raíz de React) anuncia su título. Los sondeos (recargas parciales
 * de la misma pantalla) no tocan el foco.
 */

type RouterFalso = {
    suscribir: (avisar: (pagina: PaginaVisitada) => void) => () => void;
    navegar: (pagina: PaginaVisitada) => void;
    suscrito: () => boolean;
};

function routerFalso(): RouterFalso {
    let oyente: ((pagina: PaginaVisitada) => void) | null = null;

    return {
        suscribir: (avisar) => {
            oyente = avisar;

            return () => {
                oyente = null;
            };
        },
        navegar: (pagina) => oyente?.(pagina),
        suscrito: () => oyente !== null,
    };
}

const ahora = (tarea: () => void): void => tarea();

function pintarPantalla(titulo: string | null, conMain = true): void {
    const raiz = document.getElementById('app')!;
    const encabezado = titulo === null ? '' : `<h1>${titulo}</h1>`;
    raiz.innerHTML = conMain
        ? `<nav><a href="/app/marca" id="enlace">Marca</a></nav><main id="contenido" tabindex="-1">${encabezado}<input id="campo"></main>`
        : `<nav><a href="/app/marca" id="enlace">Marca</a></nav><div>${encabezado}</div>`;
}

function region(): HTMLElement | null {
    return document.getElementById('anuncio-de-pagina');
}

let desmontar: (() => void) | null = null;

beforeEach(() => {
    document.body.innerHTML = '<div id="app"></div>';
    window.history.replaceState({}, '', '/app/mi-sistema');
    document.title = 'Mi sistema · Hefesto';
    pintarPantalla('Mi sistema');
});

afterEach(() => {
    desmontar?.();
    desmontar = null;
    document.body.innerHTML = '';
});

describe('anunciarCambiosDePagina', () => {
    it('crea una región viva persistente fuera de la raíz de React', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        const viva = region();
        expect(viva).not.toBeNull();
        expect(viva!.getAttribute('role')).toBe('status');
        expect(viva!.getAttribute('aria-live')).toBe('polite');
        expect(viva!.getAttribute('aria-atomic')).toBe('true');
        expect(viva!.classList.contains('sr-only')).toBe(true);
        expect(document.getElementById('app')!.contains(viva)).toBe(false);
        expect(router.suscrito()).toBe(true);
    });

    it('la carga inicial no mueve el foco ni anuncia nada', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        router.navegar({ url: '/app/mi-sistema', component: 'App/MiSistema' });

        expect(document.activeElement).toBe(document.body);
        expect(region()!.textContent).toBe('');
    });

    it('al cambiar de pantalla enfoca #contenido sin desplazar y anuncia el h1', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });
        const foco = vi.spyOn(HTMLElement.prototype, 'focus');

        (document.getElementById('enlace') as HTMLElement).focus();
        pintarPantalla('Marca');
        document.title = 'Marca · Hefesto';
        router.navegar({ url: '/app/marca', component: 'App/Marca' });

        expect(document.activeElement?.id).toBe('contenido');
        expect(foco).toHaveBeenLastCalledWith({ preventScroll: true });
        expect(region()!.textContent).toBe('Marca');
    });

    it('una recarga parcial de la misma pantalla (sondeo) no roba el foco ni anuncia', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        pintarPantalla('Marca');
        router.navegar({ url: '/app/marca', component: 'App/Marca' });
        const campo = document.getElementById('campo') as HTMLInputElement;
        campo.focus();
        region()!.textContent = 'sin cambios';

        router.navegar({ url: '/app/marca?pagina=2', component: 'App/Marca' });

        expect(document.activeElement).toBe(campo);
        expect(region()!.textContent).toBe('sin cambios');
    });

    it('otra pantalla en la misma ruta (otro componente) sí cuenta como cambio', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });
        router.navegar({ url: '/app/mi-sistema', component: 'App/MiSistema' }); // carga inicial

        pintarPantalla('Alta del sistema');
        router.navegar({ url: '/app/mi-sistema', component: 'App/Alta' });

        expect(document.activeElement?.id).toBe('contenido');
        expect(region()!.textContent).toBe('Alta del sistema');
    });

    it('sin h1 anuncia el título del documento', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        pintarPantalla(null);
        document.title = 'Eventos · Hefesto';
        router.navegar({ url: '/app/eventos', component: 'App/Eventos' });

        expect(region()!.textContent).toBe('Eventos · Hefesto');
    });

    it('sin #contenido no falla ni mueve el foco', () => {
        const router = routerFalso();
        desmontar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        pintarPantalla('Sin marco', false);
        const enlace = document.getElementById('enlace') as HTMLElement;
        enlace.focus();

        expect(() => router.navegar({ url: '/otra', component: 'Otra' })).not.toThrow();
        expect(document.activeElement).toBe(enlace);
    });

    it('instalarlo dos veces reutiliza la misma región', () => {
        const primero = anunciarCambiosDePagina(routerFalso().suscribir, { programar: ahora });
        desmontar = anunciarCambiosDePagina(routerFalso().suscribir, { programar: ahora });

        expect(document.querySelectorAll('#anuncio-de-pagina')).toHaveLength(1);
        primero();
    });

    it('la función devuelta se desuscribe y quita la región', () => {
        const router = routerFalso();
        const quitar = anunciarCambiosDePagina(router.suscribir, { programar: ahora });

        quitar();

        expect(router.suscrito()).toBe(false);
        expect(region()).toBeNull();
    });
});

describe('app.tsx', () => {
    it('instala el anuncio con el evento navigate del router de Inertia', () => {
        const fuente = readFileSync(resolve(import.meta.dirname, '../app.tsx'), 'utf8');

        expect(fuente).toMatch(/import \{[^}]*\brouter\b[^}]*\} from '@inertiajs\/react'/);
        expect(fuente).toMatch(/import \{ anunciarCambiosDePagina \} from '@\/consola\/lib\/anuncioDeNavegacion'/);
        expect(fuente).toMatch(/anunciarCambiosDePagina\(\(avisar\) => router\.on\('navigate', \(evento\) => avisar\(evento\.detail\.page\)\)\)/);
    });
});
```

Rojo:
`bash $S/verificar.sh portal-a11y-medias 3 --rojo '~/bin/carga-segura portal-a11y-vitest -- npx vitest run resources/js/consola/lib/anuncioDeNavegacion.test.ts'`

### Cambio

1. Archivo nuevo `resources/js/consola/lib/anuncioDeNavegacion.ts`:
   - Exporta `type PaginaVisitada = { url: string; component: string }`.
   - Exporta la función:
     ```ts
     anunciarCambiosDePagina(
         suscribir: (avisar: (pagina: PaginaVisitada) => void) => () => void,
         opciones?: { documento?: Document; programar?: (tarea: () => void) => void },
     ): () => void
     ```
     `documento` vale `document` por omisión. `programar` vale por omisión
     `(tarea) => window.requestAnimationFrame(() => tarea())`, para esperar a que React pinte la pantalla nueva.
   - **Región viva.** Busca `#anuncio-de-pagina` y, si no existe, la crea como `<div>` hijo directo de `body`, con
     `id="anuncio-de-pagina"`, `role="status"`, `aria-live="polite"`, `aria-atomic="true"` y la clase `sr-only`.
     - No se le pone un `style` en línea, porque la CSP lo bloquearía.
     - Si ya existía, la reutiliza.
     - Lleva un contador de instalaciones en la propia región (`data-instalaciones`). Solo el último desmontaje la
       quita.
   - **Clave de pantalla.** Es `pathname` más `component`. La de partida sale de `documento.location.pathname` y de
     un componente desconocido: la primera página recibida con la misma ruta solo se registra, sin enfocar ni
     anunciar.
   - **Al recibir una página:**
     - calcula el `pathname` con `new URL(pagina.url, documento.location.origin).pathname`;
     - si ni la ruta ni el componente cambiaron, no hace nada. Esto cubre los sondeos y los filtros por query;
     - en la primera página, si solo cambió el componente porque el de partida era desconocido y la ruta coincide,
       registra y no hace nada;
     - en cualquier otro caso actualiza la clave, vacía la región y, con `programar`:
       - busca `#contenido`; si existe, llama a `focus({ preventScroll: true })`;
       - pone en la región el texto del primer `h1` dentro de `#contenido`, sin espacios sobrantes;
       - si no hay `#contenido`, usa el primer `h1` del documento;
       - si tampoco hay h1, usa `documento.title`.
     - Sin `#contenido` no se mueve el foco y no se lanza nada.
   - Devuelve una función que se desuscribe y desmonta la región, según el contador.
2. `resources/js/consola/app.tsx`:
   - Importar `router` junto a `createInertiaApp` desde `@inertiajs/react`, y
     `import { anunciarCambiosDePagina } from '@/consola/lib/anuncioDeNavegacion';`.
   - En `setup`, después de `createRoot(el).render(...)`, agregar la línea literal:
     `anunciarCambiosDePagina((avisar) => router.on('navigate', (evento) => avisar(evento.detail.page)));`
   - Un comentario breve explica el porqué (A3 y WCAG 2.4.3) y por qué la región vive fuera de React.
3. No tocar `MarcoDelCliente.tsx` ni `Marco.tsx`, porque los dos ya traen `<main id="contenido" tabIndex={-1}>`.
4. `sr-only` ya se genera en `consola.css`, que tiene `@source '../js/consola'` y otras vistas que usan esa clase.
   No hace falta CSS nuevo.

Verificación (cada una por `verificar.sh portal-a11y-medias 3 '<comando>'`):
- `~/bin/carga-segura portal-a11y-vitest -- npx vitest run resources/js/consola/lib/anuncioDeNavegacion.test.ts` → 0.
- `~/bin/carga-segura portal-a11y-vitest -- npx vitest run` → 0.
- `~/bin/carga-segura portal-a11y-tsc -- npx tsc --noEmit` → 0.

## Verificación final

Por `verificar.sh portal-a11y-medias final '<comando>'`:
- `~/bin/carga-segura portal-a11y-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh tests/Feature/VerificarMfaAccesibleTest.php tests/Feature/Contacto tests/Feature/Sitio tests/Feature/PoliticaDeContenidoTest.php tests/Feature/PantallasAutenticadasSinCacheTest.php` → 0.
- `~/bin/carga-segura portal-a11y-pest -- ~/.local/state/portal-a11y/pest.sh --filter=Mfa tests/Feature` → 0.
- `~/bin/carga-segura portal-a11y-vitest -- npx vitest run` → 0.
- `~/bin/carga-segura portal-a11y-tsc -- npx tsc --noEmit` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

Antes de cerrar la rama, el arquitecto hace un pase en navegador real con `revisor-a11y`, porque estos tests leen
el marcado y no los píxeles: `/verificar-mfa` y `/contacto` en claro y oscuro, escritorio y móvil, foco por
teclado; y en `/app` el foco y el anuncio tras navegar por el menú lateral.

## Fuera de alcance

- A4 (las clases de `contacto/*` no se generan en `sitio.css`), A5 y A6: son hallazgos BAJOS y van por su lado.
  Este plan elige `border-atenuado` justo porque esa clase ya se genera, aunque A4 siga abierto.
- El `otp-input` de hefesto-laravel-ui (A4 de ese repo) y A11Y-3 de hefesto-scaffold: los lleva dev-77 en el kit.
- Honrar el tema elegido a mano (`data-tema`) en `/verificar-mfa`: la pantalla sigue a `prefers-color-scheme`,
  igual que las pantallas de cuenta, que tampoco cargan `sitio-tema.js`.
- S1 y S2 (código MFA en claro, bloqueo por terceros) y cualquier cambio de la lógica de topes en
  `SegundoFactorPorCorreo`.
- Las rutas, los middlewares y la CSP de `/verificar-mfa`.
- La prueba E2E de Playwright para A3: el test de Vitest cubre la lógica, y el pase en navegador lo hace el
  arquitecto.

## Crítica externa del plan

Sellado con `ARQ_CRITICA_PLAN=0`. La skill solo critica planes con DeepSeek, que no tiene saldo (402). Gemini (agy)
todavía no está integrado como crítico de planes, solo como revisor: lo agrega dev-86 (tooling). Decisión de dev-8a,
1-dic. La segunda opinión de otra casa llega en `revisar`, con la cadena `codex,gemini,copilot,claude`.

PLAN_LISTO
