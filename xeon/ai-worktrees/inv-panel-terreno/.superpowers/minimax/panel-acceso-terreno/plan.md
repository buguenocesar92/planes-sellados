# panel-acceso-terreno: llegar a la app de terreno desde el panel

## Diagnóstico
Pedido de César (vía Cerebro): desde el panel Filament (`/admin`) no hay ningún enlace a la app de terreno (`/terreno`).
- Navegación del panel: `app/Providers/Filament/AdminPanelProvider.php`. Hoy no tiene `->navigationItems(...)`; los
  widgets del escritorio van en `->widgets([...])` (`:208-212`: `RequiereTuAtencion`, `EstadoDelSistema`,
  `MovimientoReciente`) y se descubren en `app/Filament/Widgets` (`:205`). El grupo de inventario existe:
  `ActivoResource::$navigationGroup = 'Inventario'` (`app/Filament/Resources/ActivoResource.php:59`, `navigationSort`
  10 en `:71`).
- El panel es SPA (`->spa()`, `AdminPanelProvider.php:89`). Hoy solo `mfa.metodos` y `mfa.ajustes` quedan fuera
  (`->spaUrlExceptions(...)`, `:111`; motivo en `:107-110`: una página con su propio layout y nonce, abierta con
  `wire:navigate`, queda bajo la CSP de la anterior y sus scripts se bloquean). `/terreno` es una página Inertia con
  vista raíz, bundle y nonce propios: sin excepción, el ítem de navegación y `<x-filament::button href>` (prop
  `spaMode`, `vendor/filament/support/resources/views/components/button/index.blade.php:20`) emitirían
  `wire:navigate`. Las excepciones se comparan con `str($url)->is(...)` (`vendor/filament/support/src/View/ViewManager.php:150`),
  así que admiten `*`.
- `/admin` exige `mfa` (`AdminPanelProvider.php:295`).
- Orden actual del escritorio (`$sort`): `RequiereTuAtencion` 0 (xl 4), `EstadoDelSistema` 1 (xl 2), `MovimientoReciente`
  2 (`full`), `ActividadReciente` 4 (xl 4), `ResumenDelInventario` 5. Con `$sort = 3` (xl 2) la tarjeta queda después
  de `EstadoDelSistema` y de `MovimientoReciente`, y completa con `ActividadReciente` (xl 4) una fila de 6, sin empatar
  con ningún widget (1 y 2 ya están ocupados).
- La app de terreno es `Route::prefix('terreno')` (`routes/terreno.php:197`). Su raíz `/terreno` exige `auth` + `mfa`.
  Las pantallas de inventario de terreno se autorizan con `ActivoPolicy::viewAny`, que deja pasar a super_admin,
  admin_inventario, auditor_terreno y encargado_direccion con dirección (`app/Policies/ActivoPolicy.php:54-57`: exige
  `AccesoInventario::direccionDeEncargado($usuario) !== null`; un encargado SIN dirección no pasa), igual que
  `ResumenDelInventario::canView` (`app/Filament/Widgets/ResumenDelInventario.php`: `Gate::allows('viewAny', Activo::class)`).
  **«Tiene acceso a terreno» = `Gate::allows('viewAny', Activo::class)`.**
- Al panel entran `administrator`, `admin_inventario` y `encargado_direccion` (`access_panel_admin`,
  `tests/Support/EscenarioInventario.php:20-30`). `administrator` entra al panel pero NO al inventario: no debe ver el
  enlace ni la tarjeta.
- La tarjeta es un lanzador sin datos: según `.ai/rules/widgets-del-panel.md` («Un widget decorativo no se gatea: se
  excluye en `config/filament-shield.php`»), va EXCLUIDA de Shield (`config/filament-shield.php:128-131`) y se gatea
  solo por `canView()` con la policy. Así no genera un permiso de Shield que haya que repartir en `RolesSeeder`.
- Íconos: el panel usa Heroicons (los mismos de muni-ui en Filament; `ActivoResource.php:57`). Se usa
  `heroicon-o-device-phone-mobile`.
- Diseño, elección con evidencia: **marco de Filament + botón de muni-ui.**
  - El panel carga el tema de muni-ui con el plugin `MuniPanel` (`AdminPanelProvider.php:44,145`), y los tokens
    `--muni-*` están vivos en el panel (`public/css/panel.css:171-176` usa `--muni-muted`; `:522-543` lo corrige sobre
    `muni-ui-filament.css`). Los componentes `x-muni::*` se ven en el panel en el muestrario
    (`resources/views/filament/pages/componentes.blade.php:36-55`: `kpi`, `stat`, `ring`, `chart-bar`), que es solo de
    desarrollo (`app/Filament/Pages/Componentes.php:24-26`).
  - Ninguno de los cuatro widgets del escritorio usa muni-ui: todos van con `<x-filament-widgets::widget>` y
    `<x-filament::section>` (`requiere-tu-atencion.blade.php:12-78`, `estado-del-sistema.blade.php:10-31`). La crítica r1
    pidió Filament puro por esa razón.
  - Decisión: el marco (`widget` + `section`) sigue siendo Filament, igual que las tarjetas vecinas. El botón es
    `<x-muni::button>` (`vendor/muni-graneros/laravel-muni-ui/resources/views/components/button.blade.php:1-7`: con
    `href` se dibuja como `<a>`, `variant` primary, `size` lg, `icon` en HTML con `aria-hidden`). Es el componente de
    acción de la biblioteca municipal, y además emite un `<a href>` plano sin `wire:navigate` (no pasa por el `spaMode`
    de Filament), con foco visible propio (`button.blade.php:31-34`, `outline` con `--muni-focus`). Sus estilos en línea
    y su bloque `<style>` los admite la CSP del panel (`app/Support/Csp/PoliticaBase.php:33-36`, `'unsafe-inline'` en
    estilos). Su `lg` da `padding:11px 20px;font-size:15px;line-height:1` (`button.blade.php:14`), unos 39 px: el alto
    mínimo de 44 px lo pone `panel.css` (Tarea 1).
  - Es el primer `x-muni::button` del panel fuera del muestrario: el arquitecto lo comprueba en la captura (claro,
    oscuro, foco).
- El CSS compilado del panel NO trae utilidades sueltas de Tailwind: `text-sm text-gray-600 …` en una vista del panel
  «es letra muerta» (`public/css/panel.css:37-42`). Las tarjetas usan clases propias `pb-*` definidas en `panel.css`
  (`estado-del-sistema.blade.php:10-31`). `rgb(var(--gray-500))` es inválido en Filament 5 (`panel.css:194-197`).
- Tests: `phpunit.xml:23` fija `DB_DATABASE=sistema_test` para todo `./vendor/bin/pest`; el `CLAUDE.md` del repo
  (`:321-329`) exige `tools/dev/test-aislado.sh <nombre>` desde un worktree o con otra sesión activa (base propia
  `sistema_def_<nombre>_test`, `docker run --rm`). El nombre debe cumplir `^[a-z0-9_]{1,32}$`
  (`tools/dev/test-aislado.sh:49`): se usa `panel_acceso_terreno` (con guion bajo; `panel-acceso-terreno` lo rechaza).
- PHPStan analiza solo `app` y `tools` (`phpstan.neon:20-22`); `tests/` queda fuera a propósito.
- URL: siempre `url('/terreno')` (no un nombre de ruta: el nombre de la raíz va a cambiar con el plan
  `terreno-asistentes`).

## Datos de cliente: no
Solo un enlace y un texto fijo; no se leen ni muestran datos personales.

## Patrones de diseño (Refactoring Guru)
**No**: un ítem de navegación y un widget sin estado; no hay estructura que modelar.

## Docker permitido
Solo `tools/dev/test-aislado.sh panel_acceso_terreno …` (el script hace su propio `docker run --rm` con base aislada).
Ningún otro uso de Docker: ni `docker`/`docker compose` a mano, ni `make test`, ni otros nombres de base.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Providers/Filament/AdminPanelProvider.php`
  - `app/Filament/Widgets/AccesoATerreno.php` (nuevo)
  - `resources/views/filament/widgets/acceso-a-terreno.blade.php` (nuevo)
  - `config/filament-shield.php`
  - `public/css/panel.css` (solo agregar el bloque `.pb-lanzador` de la Tarea 1, al final del archivo)
  - `tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php` (nuevo)
- Prohibido: Docker fuera de lo que permite «## Docker permitido», `./vendor/bin/pest` directo (usa `sistema_test`
  compartida), `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Ningún test existente se edita. Si alguno queda rojo, anótalo en `.superpowers/minimax/panel-acceso-terreno/bloqueo.md`
  con comando y salida, y detente.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos,
  sin atribución a ninguna IA.

## Tarea 1: ítem «App de terreno» y tarjeta «Escanear en terreno»
Implementación:
1. `AdminPanelProvider` (imports a agregar; hoy están `EstadoDelSistema`, `MovimientoReciente` y `RequiereTuAtencion`
   en `:12-14`:
   `use App\Filament\Widgets\AccesoATerreno; use App\Models\Activo; use Filament\Navigation\NavigationItem;
   use Illuminate\Support\Facades\Gate;`):
   - `->navigationItems([ NavigationItem::make('App de terreno')->url(fn (): string => url('/terreno'))
     ->icon('heroicon-o-device-phone-mobile')->group('Inventario')->sort(1000)
     ->visible(fn (): bool => Gate::allows('viewAny', Activo::class)) ])`. No abre pestaña nueva (sin
     `openUrlInNewTab`).
   - Ampliar la excepción SPA existente (`:111`) a
     `->spaUrlExceptions(fn (): array => [route('mfa.metodos'), route('mfa.ajustes'), url('/terreno'), url('/terreno/*')])`,
     y agregar al comentario de `:107-110` una línea: «/terreno es una página Inertia con su propio layout y nonce: se
     carga entera por el mismo motivo».
2. `App\Filament\Widgets\AccesoATerreno` (`final`, extiende `Filament\Widgets\Widget`, NO `WidgetDePanel` ni
   `HasWidgetShield`). Cabecera: `declare(strict_types=1);` (como `ResumenDelInventario.php:3`), `use App\Models\Activo;
   use Filament\Widgets\Widget; use Illuminate\Support\Facades\Gate;`, y un docblock corto con el porqué (lanzador
   sin datos, gateado por la policy de inventario, excluido de Shield), como `ResumenDelInventario.php:17-26`:
   - `protected static bool $isLazy = false;`
   - `protected string $view = 'filament.widgets.acceso-a-terreno';`
   - `protected int|string|array $columnSpan = ['default' => 1, 'md' => 2, 'xl' => 2];` (la grilla del escritorio es
     `['default' => 1, 'md' => 2, 'xl' => 6]`, `app/Filament/Pages/Escritorio.php:27`; sus vecinos ocupan todo el ancho
     en `md` —`MovimientoReciente.php:31`, `ActividadReciente.php:36`—, así que con `md => 1` la tarjeta quedaría sola a
     media fila; `EstadoDelSistema.php:30` usa el mismo valor).
   - `protected static ?int $sort = 3;` (ver Diagnóstico: 1 y 2 ya están ocupados).
   - `public static function canView(): bool { return Gate::allows('viewAny', Activo::class); }`
   - Registrado en `->widgets([...])` del provider, después de `MovimientoReciente::class`.
   - Excluido en `config/filament-shield.php` → `widgets.exclude` (`:128-131`), agregando `use App\Filament\Widgets\AccesoATerreno;` al bloque de imports (`:5-13`), con un comentario de una línea:
     lanzador sin datos, se gatea por la policy de inventario.
3. Vista `resources/views/filament/widgets/acceso-a-terreno.blade.php`, con esta estructura exacta:
   ```blade
   <x-filament-widgets::widget>
       <x-filament::section heading="Escanear en terreno" icon="heroicon-o-device-phone-mobile">
           <div class="pb-lanzador">
               <p>Verifica y da de alta activos desde el celular, con la cámara.</p>
               <x-muni::button :href="url('/terreno')" variant="primary" size="lg"
                   :icon="svg('heroicon-o-device-phone-mobile')->toHtml()">
                   Abrir la app de terreno
               </x-muni::button>
               <p class="pb-lanzador-ayuda">
                   Instálala en tu celular: ábrela en el navegador del teléfono y elige «Agregar a la pantalla de inicio».
               </p>
           </div>
       </x-filament::section>
   </x-filament-widgets::widget>
   ```
   El título va por `heading` (la jerarquía la da Filament), sin `<h2>`/`<h3>` a mano. `svg()` es el helper de
   blade-icons (`vendor/blade-ui-kit/blade-icons/src/helpers.php:9`). Sin `style=`, sin hex, sin utilidades de Tailwind
   y sin tokens `--muni-*` nuevos.
4. `public/css/panel.css`: agregar al final este bloque, con un comentario de una línea (lanzador a terreno del
   escritorio; clases propias porque el panel no compila utilidades sueltas):
   ```css
   .pb-lanzador { display: flex; flex-direction: column; align-items: flex-start; gap: .75rem; }
   .pb-lanzador-ayuda { font-size: .875rem; color: var(--muni-muted); }
   .pb-lanzador .muni-btn { min-height: 44px; }
   ```
   `--muni-muted` está medido por encima de 4,5:1 en los dos temas (`panel.css:171-176`, y el ajuste del oscuro en
   `:542`). La regla de 44 px apunta a `.muni-btn` (clase del botón de muni-ui, `button.blade.php:25`), no a
   `.fi-btn`, porque el botón es de muni-ui.

Test `tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php` (`uses(LazilyRefreshDatabase::class)`;
imports: `App\Filament\Widgets\AccesoATerreno`, `App\Models\Direccion`, `App\Support\Roles`,
`BezhanSalleh\FilamentShield\Facades\FilamentShield`, `Filament\Facades\Filament`,
`Illuminate\Foundation\Testing\LazilyRefreshDatabase`, `Tests\Support\EscenarioInventario` y
`use function Pest\Livewire\livewire;`; `beforeEach`: `EscenarioInventario::prepararRoles(); EscenarioInventario::panel();
conSegundoFactorSuperado();`, helper de `tests/Pest.php:69`, como `ResumenDelInventarioTest.php:31`). Prohibido apagar
`muni-mfa.enabled` (el patrón de `tests/Feature/EscritorioTest.php:20` no se usa acá). Usuarios con
`EscenarioInventario::usuario(string $rol, ?int $direccionId = null)` (`tests/Support/EscenarioInventario.php:34`):
- Positivos (dataset): `admin_inventario` → `EscenarioInventario::usuario(Roles::ADMIN_INVENTARIO)`; encargado con
  dirección → `EscenarioInventario::usuario(Roles::ENCARGADO_DIRECCION, Direccion::factory()->create()->id)` (el
  usuario se crea dentro del `it`, el dataset solo lleva el rol y si lleva dirección). `actingAs` + `GET /admin` →
  `assertOk()`, `assertSee('App de terreno')`, `assertSee('Escanear en terreno')`, `assertSee('Abrir la app de terreno')`,
  `assertSee('Agregar a la pantalla de inicio')` y `assertSeeLivewire(AccesoATerreno::class)` (patrón de
  `EscritorioTest.php:37`).
- Anclas (mismo caso positivo, sobre `$html = $respuesta->getContent()`):
  `preg_match_all('/<a\b[^>]*href="'.preg_quote(url('/terreno'), '/').'"[^>]*>/', $html, $m)`; exigir `count($m[0]) >= 2`
  (el ítem del menú y la tarjeta) y que ninguna coincidencia contenga `wire:navigate` ni `target="_blank"`.
- Negativos: `administrator` (`Roles::ADMINISTRADOR`) y encargado SIN dirección
  (`EscenarioInventario::usuario(Roles::ENCARGADO_DIRECCION)`): `GET /admin` → `assertOk()`,
  `assertDontSee('App de terreno')`, `assertDontSee('Escanear en terreno')`, `assertDontSee('Abrir la app de terreno')` y
  `assertDontSee('href="'.url('/terreno').'"', false)` y `assertDontSeeLivewire(AccesoATerreno::class)`.
- `AccesoATerreno::canView()` es `false` con `actingAs` de `administrator` y de encargado sin dirección, y `true` con
  `admin_inventario`.
- Componente: con `actingAs` de `admin_inventario`, `livewire(AccesoATerreno::class)->assertOk()
  ->assertSeeHtml('href="'.url('/terreno').'"')->assertSee('Abrir la app de terreno')->assertSee('Agregar a la pantalla de inicio')`
  (patrón de `ResumenDelInventarioTest.php:103`).
- Excepciones SPA: `expect(Filament::getPanel('admin')->getSpaUrlExceptions())->toContain(route('mfa.metodos'),
  route('mfa.ajustes'), url('/terreno'), url('/terreno/*'))` (`getSpaUrlExceptions()` evalúa la closure,
  `vendor/filament/filament/src/Panel/Concerns/HasSpaMode.php:49-52`). Así reemplazar el arreglo en vez de ampliarlo
  rompe el test: las dos de MFA (`AdminPanelProvider.php:107-111`) siguen siendo obligatorias.
- Navegación: `collect(Filament::getPanel('admin')->getNavigationItems())->first(fn ($i) => $i->getLabel() === 'App de terreno')?->getGroup()`
  es `'Inventario'`.
- Estructura: `expect(AccesoATerreno::isLazy())->toBeFalse()` (como `ResumenDelInventarioTest.php:109`);
  `config('filament-shield.widgets.exclude')` contiene `AccesoATerreno::class`; y
  `expect(array_keys(FilamentShield::getWidgets() ?? []))->not->toContain(AccesoATerreno::class)` (efecto real de la
  exclusión; `FilamentShield::getWidgets()` ya se usa en `ResumenDelInventarioTest.php:33`).
- Vista y CSS (sobre el archivo, no sobre el HTML: el `style=` que emite `x-muni::button` es del componente y no cuenta):
  `$v = file_get_contents(resource_path('views/filament/widgets/acceso-a-terreno.blade.php'));`
  `expect($v)->not->toContain('style=')->not->toMatch('/#[0-9a-fA-F]{3,8}\b/')->not->toMatch('/\btext-gray-\d/')->toContain('pb-lanzador')->toContain('<x-muni::button');`
  y `$css = file_get_contents(public_path('css/panel.css'));`
  `expect($css)->toContain('.pb-lanzador')->toContain('.pb-lanzador .muni-btn { min-height: 44px; }');`

Antes de verificar en verde, formatear: `tools/dev/test-aislado.sh panel_acceso_terreno --pint` (Pint sobre los
archivos sucios, `tools/dev/test-aislado.sh:5,131`; cae dentro de «## Docker permitido»). El `--test` queda solo en el
comando de verificación.

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; tools/dev/test-aislado.sh panel_acceso_terreno tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php tests/Feature/EscritorioTest.php tests/Feature/PermisosPorWidgetTest.php tests/Feature/Inventario/Panel/ConvencionDelPanelDeInventarioTest.php tests/Feature/ConvencionPermisosPanelTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers/Filament/AdminPanelProvider.php app/Filament/Widgets/AccesoATerreno.php config/filament-shield.php tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers/Filament/AdminPanelProvider.php app/Filament/Widgets/AccesoATerreno.php'`
(PHPStan no recibe el test: el proyecto no analiza `tests/`, `phpstan.neon:20-22`. Pint no formatea `.blade.php`.)
Pint `--test` y PHPStan corren en el host a propósito; la objeción de que fallarían «en un worktree sin `vendor/`» no
aplica a este worktree: tiene `vendor/` propio (`vendor/bin/pint` y `vendor/bin/phpstan` existen, comprobado el
6-dic), y el PHP del host (8.4.28) cumple `"php": "^8.4"` (`composer.json:30`) y el chequeo de plataforma
(`vendor/composer/platform_check.php:7`, `>= 80401`). Lo único que necesita aislamiento es la base de datos de Pest
(`phpunit.xml:23`), y eso ya va por `test-aislado.sh`. El paso de formateo previo usa `test-aislado.sh --pint` porque
detecta solo los archivos sucios (`tools/dev/test-aislado.sh:132-156`), no por falta de `vendor/`. Precondición: si
`vendor/bin/pint` o `vendor/bin/phpstan` no existieran en el worktree, detenerse y reportar (no `composer install`, no
otro `docker run`).

Commit propio de la tarea: `git add --` de los tres archivos nuevos (widget, vista y test; sin `add` previo,
`git commit --only` falla con «pathspec did not match») y luego `commit --only` de las seis rutas.

## Verificación final
- `bash $S/verificar.sh panel-acceso-terreno final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh panel-acceso-terreno final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto: captura en vivo (escritorio 1440 y móvil 390, claro y oscuro, foco por teclado). Es el ÚNICO control
  de contraste de la vista (ningún test lo mide) y confirma en vivo el alto de 44 px del botón de muni-ui. Luego push, PR a develop y
  `ci-github.sh` sobre la cabeza.

## Fuera de alcance
- La app de terreno en sí (asistentes, dirección de trabajo): otros planes.
- Botón de instalación programático (`beforeinstallprompt`): la tarjeta solo explica cómo instalar.
- auditor_terreno no tiene `access_panel_admin`: no entra al panel y no verá el enlace; no se cambia.

PLAN_LISTO
