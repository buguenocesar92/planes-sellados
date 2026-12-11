## Datos de cliente: no

Copia literal del plan sellado `panel-oscuro-r2` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: el panel Filament del portal abre en modo oscuro por omisión, con el selector de tema intacto (r2)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-panel-oscuro` · rama
`feature/panel-oscuro`, creada desde `origin/develop` (978df53). Entidad: Hefesto.


## Ronda r2 (por qué existe)

r2 de `panel-oscuro`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/panel-oscuro-r2/verificacion.txt`: registra con `verificar.sh panel-oscuro-r2 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Objetivo

Decisión de César: el panel de administración (`/admin`, Filament) abre en **oscuro** por omisión. El usuario
conserva el selector de tema propio de Filament (claro / oscuro / sistema, en el menú de usuario) y su elección
manda sobre la omisión (Filament la guarda en `localStorage['filament:theme:mode']`). El cambio de código es una
línea: `->defaultThemeMode(ThemeMode::Light)` → `->defaultThemeMode(ThemeMode::Dark)` en
`app/Providers/Filament/AdminPanelProvider.php:103`, más los tests que lo fijan.

Es un cambio visible: antes de llegar a `main` hay parada con César (capturas y contraste, ver la sección
«Parada con César»).

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-panel-oscuro/pest.sh [args de pest]` (si el script no existe, es un bloqueo del entorno:
  repórtalo, no lo crees tú).
- No cambies dependencias. No agregues colores hexadecimales nuevos en ningún archivo.
- **No abras navegadores** (Playwright, Chrome, chrome-devtools): las capturas y la medición de contraste las hace
  el arquitecto en la parada, no tú.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- No prometas cumplimiento legal: ningún texto puede decir que el cliente «cumple» o «queda preparado para cumplir» la ley (choca con «no certifica ni garantiza»).

El envoltorio de tests es `~/.local/state/portal-panel-oscuro/pest.sh` (lo mantiene el arquitecto; se invoca tal
cual, no se lee ni se modifica).
- Excepción única: `~/.local/state/portal-panel-oscuro/pest.sh` es el motor de pruebas fijo del arquitecto (por dentro hace `docker exec` a la base de pruebas propia del portal). Se invoca tal cual; no lo abras, no leas sus variables ni reproduzcas sus comandos fuera del script.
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

Versión exacta: `composer.lock:1900-1901` → `filament/filament` **v5.12.2**. APIs verificadas en `vendor/`:

- `app/Providers/Filament/AdminPanelProvider.php:22` importa `Filament\Enums\ThemeMode`; `:103` fija
  `->defaultThemeMode(ThemeMode::Light)`. Es la única referencia al tema en `app/`, `tests/` y `resources/js/`
  (grep de `ThemeMode|theme-mode|filament:theme|darkMode|theme-switcher`): ningún test actual fija «Light», así que
  el cambio no rompe tests existentes.
- `vendor/filament/filament/src/Enums/ThemeMode.php`: `enum ThemeMode: string { System='system'; Light='light';
  Dark='dark' }`.
- `vendor/filament/filament/src/Panel/Concerns/HasTheme.php:78-88`: `defaultThemeMode(ThemeMode $mode)` y
  `getDefaultThemeMode(): ThemeMode`.
- `vendor/filament/filament/src/Panel/Concerns/HasDarkMode.php:9-13`: por omisión `$hasDarkMode = true`,
  `$isDarkModeForced = false`, `$hasThemeSwitcher = true`; getters `hasDarkMode()` (:30), `isDarkModeForced()` (:43;
  `hasDarkModeForced()` está deprecado, :35-41) y `hasThemeSwitcher()` (:48). El provider **no** llama a
  `->darkMode()` ni a `->themeSwitcher()`, así que el modo oscuro está habilitado, no forzado, y el selector se
  muestra. No hace falta añadir `->darkMode()`: quedaría redundante. El test lo fija igual.
- Cómo se dibuja la omisión, `vendor/filament/filament/resources/views/components/layout/base.blade.php`
  (layout que usa también el login: `layout/simple.blade.php:23` lo envuelve):
  - `:19-23` la clase `dark` en `<html>` solo sale del servidor si el modo oscuro está **forzado**; no es nuestro
    caso, así que el HTML del servidor no lleva `class="fi dark"` y el test no debe buscarla.
  - `:90` CSS en `:root`: `--default-theme-mode: {{ filament()->getDefaultThemeMode()->value }};` → con el cambio,
    `--default-theme-mode: dark;`.
  - `:102-133` como `hasDarkMode() && !isDarkModeForced()`, emite el guion `loadDarkMode` con
    `window.theme = localStorage.getItem('filament:theme:mode') ?? @js(filament()->getDefaultThemeMode()->value)`
    (`:114`); `@js` de un string sale entre comillas simples (`vendor/laravel/framework/src/Illuminate/Support/Js.php:92-94`),
    así que el HTML lleva `localStorage.getItem('filament:theme:mode') ?? 'dark'`. El guion añade la clase `dark` en
    el cliente; se vuelve a ejecutar en `livewire:navigated` (compatible con `->spa()`, `:81` del provider) y al
    final del cuerpo (`:166-170`).
  - Selector: `vendor/filament/filament/resources/views/components/user-menu.blade.php:122-124` dibuja
    `<x-filament-panels::theme-switcher />` (clase `fi-theme-switcher`,
    `components/theme-switcher/index.blade.php:16`) si `hasDarkMode() && !isDarkModeForced() && hasThemeSwitcher()`.
- CSP: los guiones de Filament salen sin nonce, y `app/Support/Csp/PoliticaDelPanel.php:50` permite
  `'unsafe-inline'` en script-src del panel justamente por eso (docblock :20-30). El guion de la omisión corre hoy y
  seguirá corriendo; este plan no toca la CSP.
- Acceso: `app/Http/Middleware/SoloPorWireGuard.php:27-31` responde 404 fuera de `config('admin.allowed_cidrs')`
  (`config/admin.php:23`). `phpunit.xml:47` ya fija `ADMIN_ALLOWED_CIDRS=10.77.0.0/24,127.0.0.1/32`, pero los tests
  nuevos fijan la config y la IP explícitamente, igual que `tests/Feature/Admin/SoloPorWireGuardTest.php:18,32`.

Colores y CSS propios del panel (revisados para el modo oscuro):

- `AdminPanelProvider.php:104-110`: `->colors()` con `Color::generateV3Palette` sobre `#3c4d5c` (primary),
  `#0f7a5a`, `#c47a10`, `#b03030`. El comentario `:105` dice «Acento de KraftDo»: no es la paleta Hefesto
  (coral `#ff744b` sobre `#101110` en oscuro, `#aa3717` en claro), que llegará con los tokens de
  `hefesto-laravel-ui` v0.3.0. **No se cambia en este carril.** No hay `->viteTheme()` ni `->theme()`
  (grep en `app/`): el panel usa el tema compilado de Filament más `public/css/panel.css` por el hook
  `STYLES_AFTER` (`:132-135`).
- `generateV3Palette` (`vendor/filament/support/src/Colors/Color.php:610-646`): 500 = el color base; 400 = 30 % hacia
  blanco. Primary-500 = `#3c4d5c`, primary-400 ≈ `#77828d` (cálculo del arquitecto con esa fórmula).
- **Riesgo de contraste en oscuro (a medir en la parada):** el anillo de foco de los campos es
  `dark:focus-within:ring-primary-500` (`vendor/filament/support/resources/css/components/input/wrapper.css:5`).
  `#3c4d5c` sobre la tarjeta oscura del login y de las secciones (`dark:bg-gray-900`,
  `vendor/filament/filament/resources/css/components/layout.css:181`,
  `vendor/filament/support/resources/css/components/section.css:22`) da ≈ 2,0:1 por cálculo, bajo el 3:1 de
  componentes de UI. En claro (`ring-primary-600` sobre blanco) pasa holgado. El texto de botones y enlaces usa
  `--text`/`--dark-text` que Filament 5 calcula por color (`components/button.css:68,101`, `components/link.css:80`),
  y primary-400 sobre gray-900 da ≈ 4,5:1 por cálculo: también se mide, por estar al límite.
- `public/css/panel.css`: casi todo tiene variante `.dark` explícita (migas `:28-32`, `.pb-titulo` `:73`,
  `.pb-vacio` `:105`, `.pb-error` `:108,110`, filas `:258`, barras `:325,330`, ejes del gráfico `:343-346`,
  `--muni-muted` `:476-478`). Observaciones, ninguna bloquea este carril:
  - `:68,78,88-112` usan `rgb(var(--gray-…))` / `rgb(var(--success-…))`; el propio archivo (`:8-10`, `:163-166`)
    advierte que en Filament 5 esas variables son oklch, así que esas declaraciones son inválidas y el navegador las
    descarta: en ambos modos los puntos de estado quedan sin color y `.pb-error` sin fondo; el texto hereda el
    color del cuerpo (blanco en oscuro), así que **no** produce falta de contraste. Arreglo de fondo: tokens del kit.
  - `:173-176` el segundo selector (`.fi-breadcrumbs-item-label[data-current]`) no lleva `.dark`; en claro lo pisa
    `:19` por especificidad, así que no afecta hoy. Código muerto, fuera de alcance.
  - `:369` `.cmp-intro` usa `var(--muni-text, #20302f)` sin variante oscura (≈ 1,4:1 sobre fondo oscuro), pero
    ninguna vista usa `cmp-*` (grep en `resources/views`): CSS muerto, no se ve.
  - `:316,325` barras del gráfico: `#355a63` / `#5eead4` (no son paleta Hefesto; existentes, no se tocan).
- `resources/views/filament/pages/respaldos.blade.php:8-23` trae colores propios con variante `.dark` para cada uno.
  Los widgets (`resources/views/filament/widgets/*.blade.php`) no traen hex ni clases claras sin `dark:`.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un cambio de configuración de una línea; no hay estructura nueva que justifique un patrón.

## Tarea 1: el panel abre en oscuro por omisión y el selector sigue disponible

Archivos:
- Crear `tests/Feature/Admin/PanelOscuroPorOmisionTest.php` (contenido exacto abajo).
- Modificar `app/Providers/Filament/AdminPanelProvider.php:103`: `ThemeMode::Light` → `ThemeMode::Dark`. Añadir sobre
  esa línea un comentario corto en español: oscuro por omisión por decisión de César (1-dic-2026); el selector de
  Filament queda activo y la elección del usuario (guardada en `localStorage`) manda; no forzar con
  `->darkMode(isForced: true)` porque eso quita el selector. No tocar `->colors()` ni ninguna otra línea.

Test (contenido completo):

```php
<?php

use App\Filament\Pages\Escritorio;
use App\Models\User;
use Filament\Enums\ThemeMode;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;

/**
 * El panel abre en oscuro por omisión (decisión de César, 1-dic-2026), sin quitarle
 * a nadie el selector de tema de Filament: quien elige claro, se queda en claro.
 *
 * Filament no pinta la clase «dark» desde el servidor salvo que el modo esté
 * forzado; la omisión viaja en el HTML como variable CSS y como el valor por
 * defecto del guion que lee localStorage. Eso es lo que se comprueba acá.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    // /admin solo existe dentro de WireGuard (SoloPorWireGuard): se fija la
    // subred y la IP de la petición para no depender del phpunit.xml.
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);
    config()->set('mfa.enabled', false);
});

it('el modo por omisión del panel es oscuro', function () {
    expect(Filament::getPanel('admin')->getDefaultThemeMode())->toBe(ThemeMode::Dark);
});

it('el modo oscuro sigue siendo opcional: habilitado, sin forzar y con selector', function () {
    $panel = Filament::getPanel('admin');

    expect($panel->hasDarkMode())->toBeTrue()
        ->and($panel->isDarkModeForced())->toBeFalse('forzar el oscuro quita el selector de tema')
        ->and($panel->hasThemeSwitcher())->toBeTrue();
});

it('el login del panel lleva la omisión oscura en el HTML', function () {
    $html = (string) $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])
        ->get('/admin/login')
        ->assertOk()
        ->getContent();

    expect($html)
        ->toContain('--default-theme-mode: dark;')
        ->toContain("localStorage.getItem('filament:theme:mode') ?? 'dark'")
        ->not->toContain('--default-theme-mode: light;')
        ->not->toContain("localStorage.getItem('filament:theme:mode') ?? 'light'");
});

it('el login no fuerza el oscuro desde el servidor: la elección del usuario manda', function () {
    $html = (string) $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])
        ->get('/admin/login')
        ->assertOk()
        ->getContent();

    // Con el modo forzado Filament escribiría localStorage a «dark» en cada
    // carga y pisaría la elección de quien prefiere claro.
    expect($html)->not->toContain("localStorage.setItem('filament:theme:mode', 'dark')");
});

it('quien entra al panel ve el selector de tema en su menú', function () {
    Role::findOrCreate('super_admin', 'web');
    $jefe = User::factory()->create();
    $jefe->assignRole('super_admin');

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])
        ->actingAs($jefe)
        ->get(Escritorio::getUrl())
        ->assertOk()
        ->assertSee('fi-theme-switcher', escape: false);
});
```

Notas para quien construye:
- Rojo esperado antes del cambio: fallan «el modo por omisión del panel es oscuro» y «el login del panel lleva la
  omisión oscura en el HTML». Los otros tres pasan antes y después: son guardias de regresión (que nadie fuerce el
  oscuro ni apague el selector). Es correcto.
- Si «quien entra al panel ve el selector» da 403/redirección por algo ajeno al tema (permisos de Shield, sesión
  acotada), copia el `beforeEach` de `tests/Feature/PanelComoUnaSolaAplicacionTest.php:14-21`, que ya entra al
  escritorio con ese rol. No debilites la aserción de `fi-theme-switcher`.
- No cambies las cadenas esperadas: salen literal de `base.blade.php:90,114` y `Js.php:92-94` de la v5.12.2.

Verificación (en este orden, desde la raíz del worktree):

1. Rojo (test creado, provider sin cambiar):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-oscuro 1 --rojo '~/bin/carga-segura portal-panel-oscuro-pest -- ~/.local/state/portal-panel-oscuro/pest.sh tests/Feature/Admin/PanelOscuroPorOmisionTest.php'`
2. Verde (tras el cambio de `:103`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-oscuro 1 '~/bin/carga-segura portal-panel-oscuro-pest -- ~/.local/state/portal-panel-oscuro/pest.sh tests/Feature/Admin/PanelOscuroPorOmisionTest.php'` → 0.
3. Suites relacionadas del panel:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-oscuro 1 '~/bin/carga-segura portal-panel-oscuro-pest -- ~/.local/state/portal-panel-oscuro/pest.sh tests/Feature/Admin tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/NoncePorPeticionTest.php tests/Feature/SinCdnDeTercerosTest.php'` → 0.

Commit: `git commit --only -m "<mensaje en español con el porqué>" -- tests/Feature/Admin/PanelOscuroPorOmisionTest.php app/Providers/Filament/AdminPanelProvider.php`.

## Verificación final

Por `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-oscuro final '<comando>'`:
- `~/bin/carga-segura portal-panel-oscuro-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo
  (sin rutas parciales ni baseline nueva).
- `~/bin/carga-segura portal-panel-oscuro-pest -- ~/.local/state/portal-panel-oscuro/pest.sh tests/Feature/Admin tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/NoncePorPeticionTest.php tests/Feature/SinCdnDeTercerosTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Parada con César (antes de main)

La hace **el arquitecto**, no quien construye (quien construye no abre navegadores). Tras la aprobación de
`revisar` y antes de cualquier merge hacia `main`:

1. Levantar el portal del worktree según el runbook del repo (no es tarea de este plan) y abrir con Playwright
   `/admin/login` y una página del panel ya autenticado (el escritorio, `Escritorio::getUrl()`), con
   `prefers-reduced-motion: reduce` emulado y bloqueadas las peticiones de three.js y de la forja 3D
   (memoria «Playwright: cerrar y sin WebGL»). `browser_close` al terminar.
2. Capturas: cada página en **oscuro** (sin `localStorage`, es decir la omisión) y en **claro** (eligiendo «claro» en
   el selector del menú de usuario; en el login, `localStorage['filament:theme:mode']='light'` y recarga), a
   **1440 px** y **390 px** de ancho. Ocho capturas. Comprobar además que el selector funciona: elegir claro,
   recargar, sigue en claro.
3. Contraste WCAG 2.2 AA en ambos modos: texto ≥ 4,5:1, componentes de UI y foco ≥ 3:1. Medir en particular:
   enlaces y texto primario (primary-400 ≈ 4,5:1 por cálculo, al límite), anillo de foco de los campos del login
   (riesgo identificado: primary-500 `#3c4d5c` sobre gray-900 ≈ 2,0:1), migas, `.pb-*` del escritorio y ejes del
   gráfico.
4. Si el anillo de foco falla en oscuro, el arreglo mínimo, sin hex nuevo y dentro del CSS propio del panel, es
   añadir en `public/css/panel.css`:
   `html.dark .fi-input-wrp:focus-within { --tw-ring-color: var(--color-primary-400); }`
   (`--color-primary-400` lo define Filament en `vendor/filament/support/resources/css/index.css:93`). Se hace como
   tarea nueva con su test y su `verificar.sh` (re-plan), no como retoque suelto. Si fallan enlaces o texto
   primario, no se parchea acá: se lleva a César con la medición, porque la corrección de fondo es la paleta
   Hefesto de `hefesto-laravel-ui` v0.3.0.
5. Mostrar a César las ocho capturas y la tabla de contraste. Sin su visto bueno no se fusiona hacia `main`.

## Fuera de alcance

- Tokens del kit `hefesto-laravel-ui` v0.3.0 y la paleta Hefesto (coral `#ff744b` sobre `#101110`, crema con
  `#aa3717`): el `->colors()` actual (`AdminPanelProvider.php:104-110`) se queda como está.
- Cookie `hf-tema` y cualquier sincronización con el tema del sitio: el panel conserva su propio selector de
  Filament y su `localStorage`.
- Selectores de tema del sitio público y de la consola (`/consola`).
- Arreglar `rgb(var(--…))` inválidos, el selector sin `.dark` de `panel.css:173-176` y el CSS muerto `cmp-*`.
- La CSP del panel (`'unsafe-inline'` en script-src) y los guiones sin nonce de Filament.

## Crítica externa del plan

No es zona sensible (tema visual del panel). Sellado con ARQ_CRITICA_PLAN=0: DeepSeek sin saldo; Gemini aún no integrado como crítico.

PLAN_LISTO
