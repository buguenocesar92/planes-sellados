# Plan u1-endurece-a11y — WCAG 2.2 AA de la campana y de las preferencias de notificaciones (parada con César del carril U1)

Worktree `~/ai-worktrees/hefesto-u1-notificaciones` · rama `feature/nucleo-notificaciones-inapp` · base `cc5a9170` (carril U1
aprobado por tres casas). Evidencia de la parada: `~/Dev/reports/personal/u1-parada/` (`resultados.json`, capturas
`perfil-preferencias-seccion-*` y `foco-campana-lista-escritorio-oscuro*`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
`P='bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh'` (Pest del carril U1, MariaDB propia; ya existe).
`E2E='bash .superpowers/minimax/u1-endurece-a11y/e2e.sh'` (Playwright contra un stack propio; ver «Preparación»).

Versiones leídas en `composer.lock` / `e2e/package-lock.json`: `filament/filament` v5.11.0, `livewire/livewire` v4.4.8,
`@playwright/test` 1.65.0, `@axe-core/playwright` 4.14. **Sin dependencias nuevas** (ni Composer ni npm).

Tres defectos rompen WCAG 2.2 AA (no negociable en el ecosistema, Decreto N.º 1/2015). El arreglo es **CSS plano en
`public/css/panel.css` + componentes de Filament en una vista**: nada de `->viteTheme()`, nada de build nuevo.

## Diagnóstico

1. **Preferencias sin estilo y casillas de 13×13 px.**
   - `resources/views/livewire/preferencias-de-notificaciones.blade.php:5,7,8,9,11,14,18,25,31,36,38,41` usa utilidades de
     Tailwind (`space-y-6`, `flex`, `size-6`, `text-gray-600`, `dark:text-white`…).
   - El panel no compila Tailwind de las vistas propias: `app/Providers/Filament/AdminPanelProvider.php` no llama a
     `->viteTheme()`; solo carga el CSS de Filament (`public/css/filament/filament/app.css`, con sus reglas `fi-*` en
     `@layer components`) y `css/panel.css` por el hook `STYLES_AFTER` (`AdminPanelProvider.php:184-187`). Esas utilidades solo
     existen en `public/build/assets/app-*.css`, que el panel no carga. Filament 5 lo documenta: sin tema propio, las clases de
     Tailwind de las vistas propias «simply not work» (context7, `/filamentphp/filament`, guía de actualización y «Styling»).
   - Medido en la parada: las 7 casillas `preferencia-*` miden 13×13 px en escritorio y móvil (WCAG 2.5.8 pide 24×24).
   - Filament trae los componentes que hacen falta: `<x-filament::input.checkbox>`
     (`vendor/filament/support/resources/views/components/input/checkbox.blade.php`, emite `<input type="checkbox" class="fi-checkbox-input …">`)
     y `<x-filament::fieldset>` (`vendor/filament/support/resources/views/components/fieldset.blade.php`, `<fieldset class="fi-fieldset"><legend>`).
     Pero `.fi-checkbox-input` mide 16 px (`width: calc(var(--spacing) * 4)`) y su borde sin marcar es `gray-950` al 10 % (claro)
     y blanco al 20 % (oscuro): **también incumple 1.4.11** (3:1 para el contorno de un control). Se corrige en `panel.css`
     con clases propias `ntf-*`.
   - `hefesto-laravel-ui` (`vendor/hefesto/laravel-ui/resources/views/components/checkbox.blade.php`) tiene `<x-hf…checkbox>`,
     pero sus estilos viven en el kit y no en el panel Filament; dentro del perfil de Filament manda `fi-*` (decisión de César:
     componentes de Filament en vez de Tailwind suelto). No se usa acá.
2. **Anillo de foco de la campana en oscuro: 2,32:1.**
   - `AdminPanelProvider.php:121`: `'primary' => Color::generateV3Palette('#44566c')`. Filament pinta el anillo de foco de
     `.fi-icon-btn` con `--primary-600` en claro y `--primary-500` en oscuro (`public/css/filament/filament/app.css`, regla
     `.fi-icon-btn…:where(.dark,.dark *):focus-visible{--tw-ring-color:var(--primary-500)}`); medido en vivo: `oklch(0.447 0.043 253.728)`
     sobre la barra oscura `#141a25` → 2,32:1 (< 3:1, WCAG 1.4.11 / 2.4.7). Lo mismo vale para `.fi-btn`, `.fi-link` y
     `.fi-checkbox-input:focus` en oscuro: es de **todo el panel**.
   - El tema de identidad ya define el color de foco correcto: `public/vendor/hefesto-ui/filament.css:71` (`--hf-focus: acero #44566c`
     en claro) y `:174` (`--hf-focus: cielo #91c5f3` en oscuro; 9,5:1 sobre `#141a25`).
   - Como las reglas de Filament están en `@layer components`, una regla **sin capa** en `panel.css` gana sin `!important`.
   - Arreglo acotado: solo el anillo y solo en oscuro → `--tw-ring-color: var(--hf-focus, #91c5f3)`. La marca en claro y los
     rellenos de botones no cambian (cambiar `--primary-500` en oscuro aclararía los botones primarios y rompería su texto blanco).
3. **Estado vacío de la campana: el foco cae en algo invisible.**
   - `vendor/filament/notifications/resources/views/database-notifications.blade.php:17-28`: la ventana lleva `autofocus` y
     `tabindex="-1"` a propósito (que un Enter no dispare «Marcar todas como leídas»).
   - `vendor/filament/support/resources/views/components/modal/index.blade.php:261-270`: la X lleva `tabindex="-1"` cuando Esc
     cierra (`:269`). En el estado vacío no hay ningún otro control: medido en vivo, el foco inicial queda en
     `.fi-modal-window` (sin contorno ni anillo) y con Tab pasa a `.fi-modal-window-ctn` (el contenedor a pantalla completa,
     `:202-209`, que lleva la trampa), también sin indicador. WCAG 2.4.7.
   - Arreglo: contorno interior de 3 px con `--hf-focus` en la ventana cuando ella **o su contenedor** tienen `:focus-visible`
     (verificado en vivo: ambos coinciden con `:focus-visible` al abrir con Enter y al tabular). No se copia ni se publica la
     vista de Filament, y no se toca la X (el orden de tabulación de Filament es deliberado).
4. **La medición de la parada tenía dos trampas** que los tests nuevos evitan (comprobadas por el arquitecto en el navegador):
   - El anillo entra con transición (75 ms): leído en el mismo cuadro del Tab, `box-shadow` todavía es transparente. Se espera
     a que el elemento no tenga animaciones corriendo.
   - Los colores de Filament 5 son `oklch`/`color-mix`. Una «sonda» en el DOM no sirve (la hoja del panel le pisa el color); el
     lienzo 2D de Chromium sí los convierte a sRGB (`oklch(0.447 0.043 253.728)` → `68,86,108`).

**Prototipo del arquitecto (30-nov):** con la vista de la Tarea 1 y el CSS de las Tareas 1–3 aplicados sobre una copia del
worktree fuera del repo, los tests de las tres tareas pasan en `e2e.sh` (ver «Comandos probados antes de sellar»). Sin los
cambios, los 12 tests nuevos fallan: casillas de 13 px y sin `fi-checkbox-input`, campana con indicador de 1:1 a 2,3:1 y
ventana vacía sin indicador.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Es una vista Blade con componentes del framework y reglas CSS; no hay familia de algoritmos, ni
integración externa, ni estado.

## Preparación (no se commitea salvo `e2e.sh`, que ya está escrito y versionado por el arquitecto)

- `vendor/`, `public/build/` y `node_modules/` ya están en el worktree (ignorados). Si falta `e2e/node_modules`:
  `~/bin/carga-segura u1a11y-npm -- npm ci --prefix e2e --no-audit --no-fund`.
- La MariaDB del carril (`u1-notif-mariadb-test`) la levanta `pest.sh`; si no está arriba, correr una vez cualquier Pest del carril.
- `.superpowers/minimax/u1-endurece-a11y/e2e.sh` (escrito por el arquitecto, **el constructor no lo edita**): crea la base
  `sistema_e2e` en esa MariaDB, corre `migrate:fresh --seed` en la imagen `hefesto-scaffold-app:release-20261122` con un
  `.env` vacío montado encima (nada del `.env` del worktree se filtra), levanta `php artisan serve` en `127.0.0.1:18631`
  (contenedor `u1-a11y-web`, que **siempre** se detiene al salir por `trap`), y corre `npx playwright test --reporter=line`
  en `e2e/` con `BASE_URL` apuntando ahí. `APP_ENV=testing`, `MFA_ENABLED=false`, `HEFESTO_ADMIN_VPN_ONLY=false`, como el job
  e2e del CI. La base sembrada **no** tiene notificaciones: la campana abre vacía.
- Los archivos `accesibilidad-notificaciones.ts.txt`, `panel-css-propuesto.css.txt` y `vista-propuesta.blade.php.txt` de esta
  carpeta son **el contenido exacto** que piden las tareas (el arquitecto los probó en el prototipo). Se copian tal cual; si
  algo no funciona, se corrige y se explica en el commit.

### Reglas del carril (sin excepción)

- Todo lo pesado (Pest, PHPStan, Playwright, `npm ci`) va por `~/bin/carga-segura <nombre> -- …`, **un trabajo a la vez y sin
  anidar**. **Prohibido** definir, exportar o anteponer `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, en
  un comando, script o entorno. El arquitecto busca `CARGA_MAX` en `verificacion.txt` y rechaza si aparece.
- Playwright: Chromium headless con `--disable-webgl --disable-3d-apis` (por `test.use` al principio de
  `accesibilidad.spec.ts`), `reducedMotion: 'reduce'` (lo pone `prepararModo`, `e2e/tests/accesibilidad.spec.ts:53-59`) y el
  navegador cerrado siempre (lo cierra el runner; `e2e.sh` detiene el servidor por `trap`). Nada de Playwright por MCP ni
  navegadores sueltos.
- PHPStan nivel 8 **completo** (`--memory-limit=2G`, configuración del repo, sin `ignoreErrors` ni `@phpstan-ignore` nuevos).
- Commits locales por tarea con `git commit --only -- <rutas>`, mensajes **en español** con el porqué, **sin `Co-Authored-By`
  ni ninguna atribución a IA**. Sin push.
- No se tocan la skill del arquitecto, `verificar.sh`, `pest.sh` ni `e2e.sh` para hacer pasar una verificación.

## Tarea 1 — Preferencias con componentes de Filament, casillas de 24×24 y contraste de control

Archivos: `resources/views/livewire/preferencias-de-notificaciones.blade.php`, `public/css/panel.css` (solo el bloque
«Preferencias de notificaciones»), `e2e/tests/accesibilidad.spec.ts`, `tests/Feature/Notificaciones/PanelCssAccesibleTest.php`.

1. Reemplazar la vista entera por el contenido de `.superpowers/minimax/u1-endurece-a11y/vista-propuesta.blade.php.txt`
   (solo `fi-*` vía `<x-filament::fieldset>` y `<x-filament::input.checkbox>`, más clases `ntf-*`). `app/Livewire/PreferenciasDeNotificaciones.php`
   **no cambia** (ni su contrato ni sus validaciones).
2. Agregar al final de `public/css/panel.css` el bloque «Preferencias de notificaciones (perfil)» de
   `panel-css-propuesto.css.txt` (desde su comentario hasta el final del archivo).
3. En `e2e/tests/accesibilidad.spec.ts`:
   - justo después de la línea 2 (`import { expect, test, type Page } …`), el bloque:
     ```ts

     /*
      * Chromium sin WebGL ni 3D en todo este archivo: ninguna pantalla medida acá los
      * necesita, y el 3D por software en un Chrome headless olvidado ahogó el CI
      * (29-nov). Va arriba del todo porque «launchOptions» fuerza un trabajador
      * nuevo y Playwright no lo acepta dentro de un «describe».
      */
     test.use({ launchOptions: { args: ['--disable-webgl', '--disable-3d-apis'] } });
     ```
   - al final del archivo, el contenido completo de `accesibilidad-notificaciones.ts.txt` (los tres grupos de tests de las
     tres tareas entran ahora; los de las Tareas 2 y 3 quedan en rojo hasta su tarea).
4. Test PHP `tests/Feature/Notificaciones/PanelCssAccesibleTest.php` (este archivo crece en las Tareas 2 y 3):

```php
<?php

use App\Livewire\PreferenciasDeNotificaciones;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

/** El CSS del panel sin comentarios ni espacios repetidos: las reglas se buscan sobre esto. */
function cssDelPanel(): string
{
    $css = (string) file_get_contents(public_path('css/panel.css'));
    $css = (string) preg_replace('#/\*.*?\*/#s', '', $css);

    return (string) preg_replace('/\s+/', ' ', $css);
}

/** @return list<string> */
function clasesDe(string $html): array
{
    preg_match_all('/\sclass="([^"]*)"/', $html, $m);

    return array_values(array_unique(array_merge(...array_map(
        fn (string $c): array => preg_split('/\s+/', trim($c), -1, PREG_SPLIT_NO_EMPTY) ?: [],
        $m[1],
    ))));
}

it('las preferencias usan solo componentes de Filament y clases propias del panel, sin Tailwind suelto', function () {
    $html = Livewire::actingAs(User::factory()->create())->test(PreferenciasDeNotificaciones::class)->html();

    $ajenas = array_values(array_filter(clasesDe($html), fn (string $c): bool => ! preg_match('/^(fi-|ntf-)/', $c)));

    expect($ajenas)->toBe([], 'Clases que el panel no compila (no hay ->viteTheme()): '.implode(', ', $ajenas));
});

it('cada casilla de preferencia es la casilla de Filament', function () {
    $html = Livewire::actingAs(User::factory()->create())->test(PreferenciasDeNotificaciones::class)->html();

    preg_match_all('/<input[^>]*type="checkbox"[^>]*>/', $html, $casillas);
    expect($casillas[0])->toHaveCount(7);
    foreach ($casillas[0] as $casilla) {
        expect($casilla)->toContain('fi-checkbox-input');
    }
});

it('toda clase ntf-* de la vista está definida en panel.css', function () {
    $html = Livewire::actingAs(User::factory()->create())->test(PreferenciasDeNotificaciones::class)->html();
    $css = cssDelPanel();

    $propias = array_values(array_filter(clasesDe($html), fn (string $c): bool => str_starts_with($c, 'ntf-')));
    expect($propias)->not->toBeEmpty();
    foreach ($propias as $clase) {
        expect($css)->toMatch('/\.'.preg_quote($clase, '/').'(?![\w-])/', "panel.css no define .{$clase}");
    }
});

it('panel.css lleva la casilla de preferencias a 24×24 y le da borde visible en los dos modos', function () {
    $css = cssDelPanel();

    expect($css)->toMatch('/\.ntf-pref \.fi-checkbox-input \{[^}]*width: 1\.5rem;[^}]*height: 1\.5rem;/')
        ->and($css)->toMatch('/\.ntf-pref \.fi-checkbox-input \{[^}]*--tw-ring-color: #71717a;/')
        ->and($css)->toMatch('/\.dark \.ntf-pref \.fi-checkbox-input \{[^}]*--tw-ring-color: #a1a1aa;/');
});
```

Notas:
- Los tests de `tests/Feature/Notificaciones/CampanaDelPanelTest.php` sobre las preferencias (`<fieldset`, `<legend`,
  `disabled`, `aria-live="polite"`, cada casilla con su `for=`) siguen valiendo y **no se tocan**: la vista nueva los cumple
  (`<x-filament::input.checkbox>` emite `type="checkbox"` antes que `id`, que es lo que busca su expresión regular).
- `:checked` / `:disabled` del componente con un booleano: el `ComponentAttributeBag` omite el atributo si es `false` y lo
  emite si es `true`. Comprobarlo en el HTML del test, no suponerlo.
- La casilla deshabilitada (crítica) no emite `change`; aun así el servidor rechaza silenciar lo crítico
  (`CampanaDelPanelTest` «una llamada manipulada no silencia lo crítico»), así que `wire:change` va en todas.

Verificación:
- `bash $S/verificar.sh u1-endurece-a11y 1 --rojo '~/bin/carga-segura u1a11y-t1 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/PanelCssAccesibleTest.php'`
- `bash $S/verificar.sh u1-endurece-a11y 1 --rojo '~/bin/carga-segura u1a11y-t1-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g "@notificaciones.*preferencias:" --retries=0'`
- `bash $S/verificar.sh u1-endurece-a11y 1 '~/bin/carga-segura u1a11y-t1 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/PanelCssAccesibleTest.php tests/Feature/Notificaciones/CampanaDelPanelTest.php'`
- `bash $S/verificar.sh u1-endurece-a11y 1 '~/bin/carga-segura u1a11y-t1-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g "@notificaciones.*preferencias:" --retries=0'`
- `bash $S/verificar.sh u1-endurece-a11y 1 'npm --prefix e2e run typecheck'`

## Tarea 2 — Anillo de foco ≥ 3:1 en modo oscuro, en todo el panel

Archivos: `public/css/panel.css` (bloque «Anillo de foco en modo oscuro»), `tests/Feature/Notificaciones/PanelCssAccesibleTest.php`.

1. Agregar a `public/css/panel.css` el bloque «Anillo de foco en modo oscuro (todo el panel)» de `panel-css-propuesto.css.txt`
   (primer bloque del archivo). **Va antes** del bloque de preferencias de la Tarea 1: las reglas
   `.ntf-pref .fi-checkbox-input:focus` tienen que quedar después (misma especificidad; gana la última).
2. Agregar a `PanelCssAccesibleTest.php`:

```php
it('en oscuro, el anillo de foco de los controles de Filament usa el color de foco del tema, no el primario', function () {
    $css = cssDelPanel();

    expect($css)->toMatch('/\.dark :is\(\.fi-icon-btn, \.fi-btn, \.fi-link, \.fi-dropdown-list-item\):focus-visible,[^{]*\{[^}]*--tw-ring-color: var\(--hf-focus, #91c5f3\);/')
        ->and($css)->toContain('.dark .fi-checkbox-input:focus')
        // La marca en claro no se toca: ninguna regla sin «.dark» cambia el anillo de los botones de Filament.
        ->and($css)->not->toMatch('/(?<!\.dark )(?<![\w-]):is\(\.fi-icon-btn[^{]*:focus-visible[^{]*\{[^}]*--tw-ring-color/');
});
```

Verificación:
- `bash $S/verificar.sh u1-endurece-a11y 2 --rojo '~/bin/carga-segura u1a11y-t2-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g "@notificaciones.*campana: anillo" --retries=0'`
- `bash $S/verificar.sh u1-endurece-a11y 2 '~/bin/carga-segura u1a11y-t2 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/PanelCssAccesibleTest.php'`
- `bash $S/verificar.sh u1-endurece-a11y 2 '~/bin/carga-segura u1a11y-t2-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g "@notificaciones.*(campana: anillo|preferencias:)" --retries=0'`

## Tarea 3 — Campana vacía: el foco cae en algo que se ve

Archivos: `public/css/panel.css` (bloque «Panel de notificaciones: el foco inicial se ve»), `tests/Feature/Notificaciones/PanelCssAccesibleTest.php`.

1. Agregar a `public/css/panel.css` el bloque «Panel de notificaciones: el foco inicial se ve» de `panel-css-propuesto.css.txt`
   (segundo bloque), entre el de la Tarea 2 y el de la Tarea 1. Al terminar, `panel.css` termina con los tres bloques en el
   mismo orden que `panel-css-propuesto.css.txt`.
2. Agregar a `PanelCssAccesibleTest.php`:

```php
it('la ventana de notificaciones dibuja un contorno cuando ella o su contenedor tienen el foco', function () {
    $css = cssDelPanel();

    expect($css)->toMatch('/#database-notifications \.fi-modal-window:focus-visible, #database-notifications \.fi-modal-window-ctn:focus-visible \.fi-modal-window \{[^}]*outline: 3px solid var\(--hf-focus, #44566c\);/')
        ->and($css)->toContain('.dark #database-notifications .fi-modal-window-ctn:focus-visible .fi-modal-window');
});
```

No se publica ni se copia la vista de Filament (`database-notifications.blade.php`), no se cambia el `tabindex` de la X y
`resources/views/filament/livewire/campana-del-panel.blade.php` no cambia.

Verificación:
- `bash $S/verificar.sh u1-endurece-a11y 3 --rojo '~/bin/carga-segura u1a11y-t3-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g "@notificaciones.*campana vacía" --retries=0'`
- `bash $S/verificar.sh u1-endurece-a11y 3 '~/bin/carga-segura u1a11y-t3 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/PanelCssAccesibleTest.php'`
- `bash $S/verificar.sh u1-endurece-a11y 3 '~/bin/carga-segura u1a11y-t3-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad -g @notificaciones --retries=0'`

## Verificación final

En este orden, cada uno con `bash $S/verificar.sh u1-endurece-a11y final '<cmd>'`:

1. `~/bin/carga-segura u1a11y-final-pest -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/DisenoConsistenteTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/SinCdnDeTercerosTest.php`
2. `~/bin/carga-segura u1a11y-final-phpstan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. `git diff --name-only --diff-filter=d cc5a9170 -- "*.php" | xargs -r vendor/bin/pint --test`
4. `npm --prefix e2e run typecheck`
5. `~/bin/carga-segura u1a11y-final-e2e -- bash .superpowers/minimax/u1-endurece-a11y/e2e.sh accesibilidad --retries=0`
   (el archivo de accesibilidad **entero**: lo nuevo y lo que ya había —pantallas del panel en los dos modos, recorrido
   guiado, teclado—; `test.use` sin WebGL afecta a todo el archivo y no puede romper lo anterior).
6. `red-team-fuzzer .`
7. `universal-pattern-detector --with-semgrep .`

Salida 1 de un escáner = hallazgo alto: se corrige y se vuelve a correr. No prueban ausencia de vulnerabilidades.

Después:
- `git status --short` limpio salvo lo commiteado (`vendor/`, `node_modules/`, `public/build/`, `e2e/test-results/` y `.env`
  no entran). La skill del arquitecto, `pest.sh` y `e2e.sh` no fueron tocados.
- `docker ps` no muestra `u1-a11y-web` (lo detiene el `trap` de `e2e.sh`).
- Nuevas capturas para la parada con César: las saca el arquitecto con el arnés de la parada; no son tarea del constructor.

## Fuera de alcance (anotado, no se toca)

- Enlaces de Filament de 20 px de alto dentro de la campana con notificaciones («Marcar todas como leídas», «Borrar», «Ver»):
  WCAG 2.5.8 admite la excepción por espaciado y agrandarlos por CSS cambia el diseño de Filament en todo el panel. Queda
  anotado para una tarea propia con su medición.
- Avatar cortado en la barra del panel en móvil (preexistente, no es de U1).
- La X del panel de notificaciones fuera del orden de tabulación: es decisión de Filament (`modal/index.blade.php:262`, Esc
  cierra); con el contorno de la Tarea 3 el foco siempre se ve.
- Tema de Filament con `->viteTheme()` / build de Tailwind para el panel.
- `composer.json`, `package.json`, `e2e/package.json`, `e2e/playwright.config.ts`, `.github/workflows/*`, `tests/Pest.php`,
  `phpstan.neon`, `app/Providers/Filament/AdminPanelProvider.php` (el primario de la marca no cambia), las vistas de Filament
  publicadas o copiadas, `public/vendor/hefesto-ui/*` y el kit `hefesto-laravel-ui`.
- La lógica de preferencias y de la campana (`app/Livewire/PreferenciasDeNotificaciones.php`, `app/Filament/Livewire/CampanaDelPanel.php`,
  `app/Notificaciones/**`).

## Comandos probados antes de sellar (arquitecto, 30-nov)

- `npm ci --prefix e2e` por `carga-segura` → instala `@playwright/test` 1.65.0 y `@axe-core/playwright`.
- `e2e.sh accesibilidad -g @notificaciones --retries=0` sobre el código actual (`cc5a9170`) → **12 fallidos** (los esperados):
  casillas de 13 px sin `fi-checkbox-input`, anillo de la campana sin indicador medible / bajo 3:1, ventana vacía sin indicador.
- El mismo comando sobre una copia del worktree fuera del repo (en el scratchpad de la sesión) con la vista, el CSS y el spec
  de este plan → **13 passed** (setup + 12). Contrastes medidos: campana 8,48:1 (claro) y 9,54:1 (oscuro); ventana vacía
  7,52:1 y 9,69:1; foco de la casilla 7,52:1 y 7,96:1. Capturas revisadas a ojo: secciones con `fi-fieldset`, casillas de
  24 px con borde visible y relleno marcado en los dos modos; contorno interior en la ventana vacía.
- `e2e.sh accesibilidad --retries=0` (archivo entero) en la misma copia → **29 passed**: lo existente sigue en verde con
  `test.use` sin WebGL.
- Las aserciones de `PanelCssAccesibleTest.php` se ejecutaron contra la vista renderizada y el `panel.css` del prototipo
  (todas cumplen) y contra el `panel.css` actual (todas fallan: rojo real). Pest no corre desde una copia fuera del
  worktree (los namespaces de `tests/Pest.php` salen de la ruta), así que el verde Pest lo da la Tarea 1 en el worktree.
- `npm --prefix e2e run typecheck` con el spec nuevo → sin errores (`tsc --noEmit` limpio).

PLAN_LISTO
