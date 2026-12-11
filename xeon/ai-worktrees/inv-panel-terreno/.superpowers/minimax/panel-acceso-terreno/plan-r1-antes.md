# panel-acceso-terreno: llegar a la app de terreno desde el panel

## Diagnóstico
Pedido de César (vía Cerebro): desde el panel Filament (`/admin`) no hay ningún enlace a la app de terreno (`/terreno`).
- Navegación del panel: `app/Providers/Filament/AdminPanelProvider.php`. Hoy no tiene `->navigationItems(...)`; los
  widgets del escritorio van en `->widgets([...])` (`:208-212`) y se descubren en `app/Filament/Widgets`.
- La app de terreno es `Route::prefix('terreno')` (`routes/terreno.php:197`). Su raíz `/terreno` exige `auth` + `mfa`.
  Las pantallas de inventario de terreno se autorizan con `ActivoPolicy::viewAny`, que deja pasar a super_admin,
  admin_inventario, auditor_terreno y encargado_direccion con dirección (`app/Policies/ActivoPolicy.php:16`), igual que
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
- Diseño: componentes de muni-ui (`vendor/muni-graneros/laravel-muni-ui/resources/views/components/`), siguiendo el
  patrón de las vistas existentes en `resources/views/filament/widgets/` (leer `requiere-tu-atencion.blade.php` y
  copiar su forma de envolver: `x-filament-widgets::widget` y los componentes muni que use). Tokens `--muni-*`, sin hex.
- URL: siempre `url('/terreno')` (no un nombre de ruta: el nombre de la raíz va a cambiar con el plan
  `terreno-asistentes`).

## Datos de cliente: no
Solo un enlace y un texto fijo; no se leen ni muestran datos personales.

## Patrones de diseño (Refactoring Guru)
**No**: un ítem de navegación y un widget sin estado; no hay estructura que modelar.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Providers/Filament/AdminPanelProvider.php`
  - `app/Filament/Widgets/AccesoATerreno.php` (nuevo)
  - `resources/views/filament/widgets/acceso-a-terreno.blade.php` (nuevo)
  - `config/filament-shield.php`
  - `tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php` (nuevo)
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Ningún test existente se edita. Si alguno queda rojo, anótalo en `.superpowers/minimax/panel-acceso-terreno/bloqueo.md`
  con comando y salida, y detente.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos,
  sin atribución a ninguna IA.

## Tarea 1: ítem «App de terreno» y tarjeta «Escanear en terreno»
Implementación:
1. `AdminPanelProvider`: `->navigationItems([ NavigationItem::make('App de terreno') ->url(fn (): string => url('/terreno'))
   ->icon('heroicon-o-device-phone-mobile') ->visible(fn (): bool => Gate::allows('viewAny', Activo::class)) ->sort(<al
   final de su grupo>) ])`. Si el panel tiene un grupo de navegación de inventario (el de `ActivoResource`), va en ese
   grupo; si no, sin grupo. No abre pestaña nueva.
2. `App\Filament\Widgets\AccesoATerreno` (`final`, extiende `Filament\Widgets\Widget`, NO `WidgetDePanel` ni
   `HasWidgetShield`):
   - `protected static bool $isLazy = false;`
   - `protected string $view = 'filament.widgets.acceso-a-terreno';`
   - `protected int|string|array $columnSpan = ['default' => 1, 'md' => 1, 'xl' => 2];`
   - `$sort` justo después de `RequiereTuAtencion` (que usa 0): `1`.
   - `public static function canView(): bool { return Gate::allows('viewAny', Activo::class); }`
   - Registrado en `->widgets([...])` del provider, después de `RequiereTuAtencion::class`.
   - Excluido en `config/filament-shield.php` → `widgets.exclude`, con un comentario de una línea: lanzador sin datos,
     se gatea por la policy de inventario.
3. Vista `acceso-a-terreno.blade.php` con componentes muni-ui:
   - Título (h2/h3 según la jerarquía de las otras tarjetas) **«Escanear en terreno»**.
   - Texto: «Verifica y da de alta activos desde el celular, con la cámara.»
   - Un enlace con aspecto de botón primario (componente `button` de muni-ui si admite `href`; si no, `<a>` con sus
     clases/tokens), texto **«Abrir la app de terreno»**, `href="{{ url('/terreno') }}"`, ícono
     `heroicon-o-device-phone-mobile` con `aria-hidden="true"`, alto mínimo 44 px, foco visible.
   - Una línea secundaria: **«Instálala en tu celular: ábrela en el navegador del teléfono y elige «Agregar a la
     pantalla de inicio».»**
   - Contraste AA en claro y oscuro (solo tokens `--muni-*`).

Test `tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php` (`uses(LazilyRefreshDatabase::class)`;
`beforeEach`: `EscenarioInventario::prepararRoles(); EscenarioInventario::panel();`). Si el `GET /admin` exige MFA,
seguir el patrón que usan los tests existentes de `GET` al panel (buscar uno en `tests/Feature/Inventario/Panel/` o
`tests/Feature/EscritorioTest.php` y copiar cómo autentican y pasan el segundo factor):
- dataset `[admin_inventario sin dirección, encargado_direccion con una Direccion creada]`: `actingAs` + `GET /admin` →
  `assertOk()`, `assertSee('App de terreno')`, `assertSee('Escanear en terreno')`, `assertSee('Abrir la app de terreno')`,
  `assertSee('Agregar a la pantalla de inicio')` y `assertSee('href="'.url('/terreno').'"', false)`.
- `administrator`: `GET /admin` → `assertOk()`, `assertDontSee('App de terreno')`, `assertDontSee('Escanear en terreno')`.
- `AccesoATerreno::canView()` es `false` con `actingAs` de `administrator` y `true` con `admin_inventario`.
- Estructura: `config('filament-shield.widgets.exclude')` contiene `AccesoATerreno::class`, y
  `(new ReflectionClass(AccesoATerreno::class))->getProperty('isLazy')->getDefaultValue() === false`.

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php tests/Feature/EscritorioTest.php tests/Feature/PermisosPorWidgetTest.php tests/Feature/Inventario/Panel/ConvencionDelPanelDeInventarioTest.php tests/Feature/ConvencionPermisosPanelTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Providers/Filament/AdminPanelProvider.php app/Filament/Widgets/AccesoATerreno.php config/filament-shield.php tests/Feature/Inventario/Panel/AccesoATerrenoDesdeElPanelTest.php; ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers/Filament/AdminPanelProvider.php app/Filament/Widgets/AccesoATerreno.php'`

## Verificación final
- `bash $S/verificar.sh panel-acceso-terreno final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh panel-acceso-terreno final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto: captura en vivo (escritorio 1440 y móvil 390, claro y oscuro, foco por teclado), push, PR a develop
  y `ci-github.sh` sobre la cabeza.

## Fuera de alcance
- La app de terreno en sí (asistentes, dirección de trabajo): otros planes.
- Botón de instalación programático (`beforeinstallprompt`): la tarjeta solo explica cómo instalar.
- auditor_terreno no tiene `access_panel_admin`: no entra al panel y no verá el enlace; no se cambia.

PLAN_LISTO
