# Plan: foco visible del botón de color del panel (laravel-muni-ui 0.23.2)

- Repo: `muni-graneros/laravel-muni-ui` (Municipalidad de Graneros). Worktree
  `~/ai-worktrees/laravel-muni-ui-foco-primario`, rama `bugfix/claude-foco-boton-primario-20261130`
  desde `origin/develop` @ `086519a`.
- Slug: `foco-boton-primario`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Defecto: con el teclado, el botón primario del panel Filament no muestra foco (WCAG 2.2 AA 2.4.7). Lo midió
  dev-66 en el `/admin/login` de un **sistema host** (este paquete no tiene esa ruta: su panel de prueba es
  `/prueba`, `tests/Fixtures/PanelDePruebaProvider.php`), en 0.19 y en 0.23.1, en claro y en oscuro: con `:focus-visible`
  verdadero, `outline: none` y píxeles idénticos en reposo y con foco. No es regresión. Captura de dev-66:
  `/home/cesar/ai-worktrees/_pruebas-revvis/capturas/login-claro-nuevo-foco-buttontypesubmit.png`.
- Alcance de este plan: corrección local + commit por tarea. **Nada de push, PR, merge ni tag.** Lo que este
  plan verifica es el **componente** `<x-filament::button>` con el CSS real de Filament y el tema, en una tarjeta
  de acceso y una sección de panel armadas con las clases de Filament; **no** verifica la ruta `/admin/login` de
  ningún host. Esa comprobación queda para después de republicar el tema en un sistema (ver «Fuera de alcance»).

## Diagnóstico

### Cómo pinta Filament el foco del botón (vendor instalado: Filament **5.12.2**)

1. `vendor/filament/support/resources/css/components/button.css:3`: todo `.fi-btn` lleva `outline-none`
   (en el compilado: `--tw-outline-style:none; outline-style:none`).
2. `vendor/filament/support/resources/css/components/button.css:17-20`: el foco es `focus-visible:ring-2`
   sobre `.fi-btn.fi-force-enabled` y `.fi-btn:not(.fi-disabled):not([disabled])`. Es una **`box-shadow`**;
   compilado en `vendor/filament/filament/dist/theme.css`:
   `:is(.fi-btn.fi-force-enabled,.fi-btn:not(.fi-disabled):not([disabled])):focus-visible{--tw-ring-shadow:var(--tw-ring-inset,) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color,currentcolor);box-shadow:var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow)}`.
3. El color del anillo de un botón de color relleno (`button.css:99-106`, `focus-visible:ring-color-500/50
   dark:focus-visible:ring-color-400/50`) compila a
   `--tw-ring-color:color-mix(in oklab, var(--color-500) 50%, transparent)` (claro) y `var(--color-400)` al 50 %
   (oscuro). `--color-500` sale de `.fi-color-<nombre>{--color-500:var(--<nombre>-500)}`
   (`vendor/filament/support/resources/views/assets.blade.php:26`).
4. `vendor/filament/support/resources/css/index.css:10`: `@import './components/button.css' layer(components);`
   — todo lo anterior vive en **`@layer components`** (confirmado en `dist/theme.css`: la regla `.fi-btn{` está
   dentro de `@layer components{`).
5. Las clases de color: `vendor/filament/support/src/Colors/ColorManager.php:131`
   `['fi-color', 'fi-color-'.$color]`. Con `gray`, `ButtonComponent` implementa `HasDefaultGrayColor`
   (`vendor/filament/support/src/View/Components/ButtonComponent.php:12`) y `ColorManager.php:127-129` no
   devuelve ninguna clase: el botón gris no lleva `.fi-color`.

### Cómo lo rompe el tema

- `resources/css/muni-ui-filament.css:331`, **sin capa**:
  `.fi-btn.fi-color-primary, .fi-btn-color-primary { box-shadow:0 10px 22px -10px rgba(13,58,68,.55); background-image:… }`.
  Una regla sin capa le gana a cualquier `@layer` (cascada de capas de CSS; el mismo mecanismo está documentado
  en `tests/BordeDeCampoEnPanelTest.php:16-20`). La sombra decorativa **reemplaza** la cadena de sombras del
  anillo, y `outline` sigue en `none`. El tema se carga después del de Filament por el render hook
  `PanelsRenderHook::STYLES_AFTER` (`src/Filament/MuniPanel.php:71-74`).
- Medido por el arquitecto en Chromium (Playwright 1.65.2) con el CSS real de Filament 5.12.2 + el tema, botón
  `<x-filament::button>` real, foco por Tab, movimiento reducido: `getComputedStyle(...).boxShadow` con foco
  - primary (claro y oscuro): `rgba(13, 58, 68, 0.55) 0px 10px 22px -10px` (solo la sombra del tema; el anillo
    desapareció) y `outline-style: none` → **el defecto de dev-66, reproducido**;
  - danger/success/warning/info: `… oklab(… / 0.5) 0px 0px 0px 2px …` (el anillo existe).

### ¿Los otros botones de color tienen el problema? Sí, por otra causa

No se borra su anillo (ninguna regla del tema pisa su `box-shadow`: `grep -n "fi-btn" resources/css/muni-ui-filament.css`
da solo `:330-332`), pero el anillo de Filament no llega a 3:1 (WCAG 1.4.11, que aplica a indicadores de foco).
Medido compuesto (color-500 al 50 % en claro, color-400 al 50 % en oscuro) contra los fondos del panel:

| Color | Peor caso claro | Peor caso oscuro |
|---|---|---|
| primary (si no lo pisara el tema) | 2,22:1 | 2,07:1 |
| danger | 1,97:1 | 2,19:1 |
| success | 1,44:1 | 3,18:1 |
| warning | 1,37:1 | 3,19:1 |
| info | 1,77:1 | 2,49:1 |

Fondos claro: página/acceso `#f8f5ec` (`muni-ui-filament.css:310,416`), tarjeta/sección/modal `#fff`, barra
superior `color-mix(#fff 82%, --mg-papel)` (`:300`), `--muni-surface-3` claro `#efece1`. Fondos oscuro:
`--muni-bg #081418`, `--muni-surface #0f2025`, `--muni-surface-2 #0d1c20`, `--muni-surface-3 #142a30`
(bloque `.dark{` en `:159`) y la tarjeta del acceso, que el tema no toca y Filament pinta `gray-900`
(`.fi-simple-main:where(.dark,.dark *){background-color:var(--gray-900)}` en `dist/theme.css`; zinc-900 = `#18181b`).

**Decisión:** el arreglo cubre todo `.fi-btn.fi-color` (primary, danger, success, warning, info y cualquier color
que registre un sistema), no solo el primario. El botón gris no lleva `.fi-color` y su anillo es `currentcolor`
(gray-950) opaco: queda fuera (ver «Fuera de alcance»).

### Color del contorno: `--muni-focus`, no el lima de la barra lateral

La barra lateral usa `outline:3px solid var(--mg-lima-br) !important; outline-offset:2px`
(`muni-ui-filament.css:284-287`) porque su fondo es **siempre** oscuro. Fuera de ella no sirve:

| Candidato | Claro (peor / mejor) | Oscuro (peor / mejor) |
|---|---|---|
| lima `--mg-lima-br #c3e07a` | **1,24:1** (`#efece1`) / 1,47:1 (`#fff`) | 10,16:1 / 12,69:1 |
| `--muni-focus` (claro `--mg-petroleo #355a63`, `:80`; oscuro `--mg-celeste #7ccbe1`, `:205`) | **6,35:1** (`#efece1`) / 7,52:1 | **8,18:1** (`#142a30`) / 10,22:1 |

Confirmado por píxel: con el contorno lima, el banco del Tarea 1 falla los 10 botones de claro (14–18 px a 3:1
contra un mínimo de 416) y pasa los de oscuro. Con `--muni-focus` pasan los 20. `--muni-focus` ya existe en las
dos ramas del tema (`:80` y `:205`) y es el token de foco de los componentes `<x-muni::*>`: no se inventa color.
Forma igual a la barra lateral: 3 px, `outline-offset:2px`, `!important`, **sin capa** (como el foco del campo,
`muni-ui-filament.css:368` y `tests/BordeDeCampoEnPanelTest.php:22-23`: una utilidad suelta no debe poder
apagar el indicador). Con offset 2 px los píxeles adyacentes al contorno son el fondo, no el botón, así que la
medida contra los fondos es la que manda (1.4.11) y es la misma que la de 2.4.13 (foco vs. reposo).

`z-index:1` en el foco: `.fi-btn` ya es `position:relative` (Filament, `button.css:3`); en un `.fi-btn-group`
el botón siguiente pintaría encima del contorno. Filament hace lo mismo con `aria-pressed` (`z-1`, `button.css:22-24`).

### Lo que NO tapa el contorno

- La tarjeta del acceso (`.fi-simple-main`) tiene `padding-inline: 3rem` y no recorta: los 5 px del contorno
  caben. El banco lo mide en la tarjeta real.
- Los modales no recortan (`muni-ui-filament.css:371-374` documenta por qué no hay `overflow:hidden`).
- `scroll-padding-top` ya evita que el foco quede bajo la barra superior (`muni-ui-filament.css:366`).
- Transición: `.fi-btn` de Filament anima `outline-color` y `box-shadow` 75 ms; el banco emula movimiento
  reducido y espera 150 ms. El tema no agrega transición (candado `TemaFilamentTest.php:283`).

### Estado verificado por el arquitecto (2026-11-30)

- `sesion estado` del checkout principal: sin marcador. `origin/develop` = `086519a`; `v0.23.1` = `30245c5`
  (en `main`). El `CHANGELOG.md` de `origin/develop` todavía titula `## [Sin publicar]` la sección que salió como
  0.23.1 (`CHANGELOG.md:13-15`): la 0.23.1 se etiquetó sin renombrarla.
- Worktree preparado (todo ignorado por `.gitignore`, `git status --short` vacío): `vendor/` con
  `composer install` desde el `composer.lock` del worktree `laravel-muni-ui-arcop` + `composer update
  muni-graneros/laravel-muni-shared` (shared 1.27 que pide `composer.json`), Filament 5.12.2;
  `node_modules/` con `npm ci` (lock versionado, sin enlaces fuera del repo); `.venv-a11y/` con Playwright 1.65.2
  (`npm run a11y:instalar` equivalente).
- **Candado en rojo corrido** (sección «Tarea 1 · Paso 1», versión posterior a la crítica): 2 fallan (el de
  CSS y el banco de los tres motores, 120 fallos), 4 pasan, ninguno *skipped*. Control positivo: el mismo banco
  con el arreglo de la Tarea 1 (con la exclusión de alternadores) inyectado en una copia → `0 fallo(s)`, salida 0
  en Chromium, Firefox y WebKit 27.2 (Playwright 1.65.2; WebKit instalado con `playwright install webkit`).
- Pint (`pint.json`, preset laravel) sobre el test de aceptación: `passed`. PHPStan analiza solo `src`
  (`phpstan.neon:10-11`): este plan no toca `src`.
- Escáneres en `PATH`: `/usr/local/bin/red-team-fuzzer`, `/usr/local/bin/universal-pattern-detector`.
- Otra sesión (`laravel-muni-ui-20`) trabaja docs en `feature/docs-laravel-muni-ui-20-al-dia-20261130`. Este
  plan solo toca `CHANGELOG.md` para su propia entrada (y el título de la 0.23.1, ver Tarea 2). No toca
  `README.md` ni `docs/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una regla CSS que repone un indicador de foco pisado por
  la cascada; no hay clases, objetos ni variantes de comportamiento que organizar. Un arreglo de causa no es un patrón.

## Tarea 1: contorno de foco propio en los botones de color del panel (TDD)

### Archivos

- Nuevo `tests/FocoDelBotonDelPanelTest.php` (copia exacta de
  `.superpowers/minimax/foco-boton-primario/aceptacion/FocoDelBotonDelPanelTest.php`).
- Nuevo `tests/navegador/foco-boton-del-panel.py` (copia exacta de
  `.superpowers/minimax/foco-boton-primario/aceptacion/foco-boton-del-panel.py`).
- Modificar `resources/css/muni-ui-filament.css`: insertar el bloque de abajo **inmediatamente después de la
  línea 332** (`.fi-btn:active { transform:translateY(1px); }`). No tocar la línea 331 (la sombra decorativa se
  queda: el contorno no depende de ella).

**Los dos archivos de aceptación no se editan.** Sus sha256:

```
8c68c7fd9769ab5d13e7ab62737fbded548438beaaeb2c396ea22db3d338505d  tests/FocoDelBotonDelPanelTest.php
cf2230d2bda54b11eb9fe0befb81016181ecb9a93c3d4edcc51061a6096d5e29  tests/navegador/foco-boton-del-panel.py
```

Si un test de aceptación resulta imposible de cumplir, se escribe `bloqueo.md` con la salida literal y se
re-planifica; no se ajusta el test.

### El test (escrito primero) — `tests/FocoDelBotonDelPanelTest.php`

```php
<?php

use Filament\Facades\Filament;
use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| EL FOCO DEL BOTÓN DE COLOR DEL PANEL
|--------------------------------------------------------------------------
|
| Reportado por dev-66 en /admin/login (0.19 y 0.23.1, claro y oscuro): con
| `:focus-visible` verdadero, «Entrar» tenía `outline: none` y sus píxeles eran
| idénticos en reposo y con foco (WCAG 2.4.7).
|
| Causa: Filament 5 apaga el contorno de todo `.fi-btn` (`outline-none`) y dibuja
| el foco como `box-shadow` (`focus-visible:ring-2`) dentro de
| `@layer components`. Este tema declaraba, SIN capa,
| `.fi-btn.fi-color-primary { box-shadow: … }`: una regla sin capa le gana a
| cualquier capa, así que la sombra decorativa reemplazaba al anillo.
|
| Y aunque no lo pisara, el anillo de Filament en un botón de color es
| `color-500` al 50 % (`color-400` al 50 % en oscuro): compuesto sobre los fondos
| del panel da entre 1,37:1 y 2,22:1 en claro, bajo el 3:1 de 1.4.11. Por eso el
| indicador es un `outline` propio, que la cadena de sombras no toca, con
| `--muni-focus` (petróleo en claro, celeste en oscuro). El lima de la barra
| lateral NO sirve aquí: sobre el papel claro da 1,24–1,47:1.
|
| El foco va SIN capa y con `!important`, igual que el del campo
| (BordeDeCampoEnPanelTest): una utilidad suelta no debe poder apagarlo.
|
| Los alternadores (`label.fi-btn` tras un input y `.fi-btn[aria-pressed]`)
| quedan FUERA: Filament les da otro anillo y otro estado (presionado), y
| este arreglo no los mide. Por eso cada selector con `.fi-color` lleva
| `:not(label):not([aria-pressed])`.
*/

/** La hoja del tema sin comentarios. */
function fbpHoja(): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', cssMuniUiFilament());
}

/** La hoja sin los bloques `@layer … { … }` (contando llaves): lo que queda sin capa. */
function fbpSinCapas(string $css): string
{
    $salida = '';
    $desde = 0;

    while (preg_match('/@layer\s+[\w-]+\s*\{/', $css, $m, PREG_OFFSET_CAPTURE, $desde)) {
        $salida .= substr($css, $desde, $m[0][1] - $desde);
        $nivel = 1;

        for ($i = $m[0][1] + strlen($m[0][0]); $i < strlen($css) && $nivel > 0; $i++) {
            $nivel += $css[$i] === '{' ? 1 : ($css[$i] === '}' ? -1 : 0);
        }

        $desde = $i;
    }

    return $salida.substr($css, $desde);
}

/** Selectores (uno por elemento, normalizados) de las reglas sin capa cuyo cuerpo cumple `$patron`. */
function fbpSelectoresCon(string $patron): array
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', fbpSinCapas(fbpHoja()), $reglas, PREG_SET_ORDER);

    $selectores = [];

    foreach ($reglas as [, $selector, $cuerpo]) {
        if (preg_match($patron, $cuerpo) !== 1) {
            continue;
        }

        foreach (explode(',', $selector) as $s) {
            $selectores[] = trim((string) preg_replace('/\s+/', ' ', $s));
        }
    }

    return $selectores;
}

const FBP_FOCO = '/outline\s*:\s*3px\s+solid\s+var\(--muni-focus\)\s*!important/';

const FBP_SIN_ALTERNADOR = ':not(label):not([aria-pressed])';

it('el botón de color del panel tiene un contorno de foco propio, sin capa y con !important', function () {
    $conFoco = fbpSelectoresCon(FBP_FOCO);

    $requeridos = [
        '.fi-btn.fi-color-primary'.FBP_SIN_ALTERNADOR.':focus-visible',
        '.fi-btn-color-primary:focus-visible',
        '.fi-btn.fi-color'.FBP_SIN_ALTERNADOR.':focus-visible',
    ];

    foreach ($requeridos as $requerido) {
        expect(in_array($requerido, $conFoco, true))->toBeTrue(
            "«{$requerido}» no declara `outline:3px solid var(--muni-focus) !important` sin capa: ".
            'la sombra decorativa del tema pisa el anillo de Filament y el foco no se ve (2.4.7).'
        );
    }

    // El mismo bloque separa el contorno 2px y sube el botón sobre su vecino
    // (en un grupo, el hermano siguiente pintaría encima del contorno).
    $hoja = fbpSinCapas(fbpHoja());
    preg_match('/\.fi-btn\.fi-color-primary'.preg_quote(FBP_SIN_ALTERNADOR, '/').':focus-visible[^{]*\{([^}]*)\}/', $hoja, $m);
    expect($m[1] ?? '')->toMatch('/outline-offset\s*:\s*2px/');
    expect($m[1] ?? '')->toMatch('/z-index\s*:\s*1\b/');
});

it('el contorno nuevo no alcanza a los alternadores (label y aria-pressed), que este arreglo no mide', function () {
    $sinExclusion = array_filter(
        fbpSelectoresCon(FBP_FOCO),
        fn (string $s) => str_contains($s, '.fi-btn.fi-color') && ! str_contains($s, FBP_SIN_ALTERNADOR),
    );

    expect($sinExclusion)->toBe([], 'Estos selectores también pintarían el foco de un alternador: '.implode(' | ', $sinExclusion));
});

it('ninguna regla sin capa le quita el contorno a un botón del panel', function () {
    $apagan = array_filter(
        fbpSelectoresCon('/outline(-style)?\s*:\s*(none|0)\b/'),
        fn (string $s) => str_contains($s, '.fi-btn'),
    );

    expect($apagan)->toBe([], 'Estas reglas apagan el contorno de un botón: '.implode(' | ', $apagan));
});

it('el contorno de foco del botón llega a 3:1 en claro y en oscuro sobre todo fondo del panel y del acceso', function () {
    $hoja = cssMuniUiFilament();
    $claro = bloqueTrasAncla($hoja, ':root{');
    $oscuro = bloqueTrasAncla($hoja, 'En oscuro mandan los tonos institucionales');

    $fondosClaro = [
        'página y acceso (#f8f5ec)' => '#f8f5ec',
        'tarjeta, sección y modal (#fff)' => '#ffffff',
        'barra superior' => colorResuelto('color-mix(in srgb,#ffffff 82%, var(--mg-papel))', $hoja),
    ];
    $fondosOscuro = [
        // La tarjeta del acceso no la toca el tema: Filament la pinta gray-900 (zinc).
        'tarjeta del acceso (gray-900 de Filament)' => '#18181b',
    ];
    foreach (['bg', 'surface', 'surface-2', 'surface-3'] as $n) {
        $fondosClaro["--muni-{$n}"] = tokenColor($claro, $hoja, $n);
        $fondosOscuro["--muni-{$n}"] = tokenColor($oscuro, $hoja, $n);
    }

    $fallos = [];
    foreach (['claro' => [$claro, $fondosClaro], 'oscuro' => [$oscuro, $fondosOscuro]] as $rama => [$bloque, $fondos]) {
        $foco = tokenColor($bloque, $hoja, 'focus');
        expect($foco)->not->toBeNull("La rama {$rama} no declara --muni-focus.");

        foreach ($fondos as $nombre => $fondo) {
            expect($fondo)->not->toBeNull("No se pudo resolver {$nombre} en {$rama}.");
            $ratio = ratioContraste($foco, $fondo);
            if ($ratio < 3.0) {
                $fallos[] = sprintf('%s %s sobre %s %s = %.2f:1', $rama, $foco, $nombre, $fondo, $ratio);
            }
        }
    }

    expect($fallos)->toBe([], implode(' · ', $fallos));
});

/*
|--------------------------------------------------------------------------
| Lo que el texto no ve: el banco de navegador
|--------------------------------------------------------------------------
|
| Con el CSS REAL de Filament (vendor/filament/filament/dist/theme.css), sus
| variables de color (@filamentStyles del panel «prueba», con el primario del
| MuniPanel) y este tema después, como lo carga el render hook STYLES_AFTER.
| Los botones son `<x-filament::button>` de verdad, en la tarjeta del acceso
| (.fi-simple-layout > .fi-simple-main) y en una sección del panel (.fi-body).
| Lo recorre `tests/navegador/foco-boton-del-panel.py` en Chromium, Firefox y
| WebKit. Es el COMPONENTE de Filament con el tema, no la ruta /admin/login de
| un sistema host: este paquete no tiene esa ruta.
*/

function fbpPython(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/foco-boton-del-panel/', function () {
    $temaFilament = __DIR__.'/../vendor/filament/filament/dist/theme.css';
    if (! is_file($temaFilament)) {
        $this->markTestSkipped('Sin vendor/filament no hay CSS real de Filament: el banco no se genera.');
    }

    Filament::setCurrentPanel(Filament::getPanel('prueba'));
    Filament::bootCurrentPanel();

    // Solo las variables (`:root{--primary-500:…}` y `.fi-color-x{--color-500:…}`):
    // los <link> y <script> de assets apuntan a URLs del servidor, no a archivos.
    $variables = (string) preg_replace('#<(link|script)\b[^>]*>(</script>)?#i', '', Blade::render('@filamentStyles'));

    $colores = ['primary', 'danger', 'success', 'warning', 'info'];
    $botones = fn (string $sitio) => implode('', array_map(
        fn (string $c) => Blade::render('<x-filament::button type="button" :color="$c" id="'.$sitio.'-'.$c.'">Entrar</x-filament::button>', ['c' => $c]).' ',
        $colores,
    ));

    $cuerpo = '<p><a href="#antes" id="antes">Enlace antes</a></p>'
        .'<div class="fi-simple-layout"><main class="fi-simple-main"><form>'.$botones('acceso').'</form></main></div>'
        .'<div class="fi-body"><div class="fi-main-ctn"><main class="fi-main"><section class="fi-section" style="padding:24px">'.$botones('panel').'</section></main></div></div>';

    $dir = __DIR__.'/../build/foco-boton-del-panel';
    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    foreach (['claro' => false, 'oscuro' => true] as $nombre => $oscuro) {
        file_put_contents($dir.'/'.$nombre.'.html', '<!doctype html><html lang="es" class="fi'.($oscuro ? ' dark' : '').'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco del foco del botón — '.$nombre.'</title>'
            .'<style>'.file_get_contents($temaFilament).'</style>'.$variables
            .'<style>'.cssMuniUiFilament().'</style></head><body>'.$cuerpo.'</body></html>');
    }

    expect(is_file($dir.'/claro.html') && is_file($dir.'/oscuro.html'))->toBeTrue();
    expect((string) file_get_contents($dir.'/claro.html'))->toContain('fi-color-primary')->toContain('--primary-600');
});

it('en Chromium, Firefox y WebKit: cada botón de color cambia de píxeles al recibir el foco por teclado, a 3:1 o más, en claro y en oscuro', function () {
    $python = fbpPython();
    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;
    exec(escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/foco-boton-del-panel.py').' 2>&1', $lineas, $codigo);

    expect($codigo)->toBe(0, implode("\n", $lineas));
});
```

### El banco — `tests/navegador/foco-boton-del-panel.py`

```python
#!/usr/bin/env python3
"""Foco visible del botón de color del panel Filament, medido por píxel.

    .venv-a11y/bin/python tests/navegador/foco-boton-del-panel.py [build/foco-boton-del-panel]

Corre en los TRES motores (Chromium, Firefox y WebKit). Un motor que no arranca
(no instalado con `playwright install`) es un FALLO, no un salto.

Lo corre `tests/FocoDelBotonDelPanelTest.php` después de generar el banco con el
CSS real de Filament y el tema municipal encima. Por cada motor, cada página (claro, oscuro)
y cada botón de color (primary, danger, success, warning, info) en la tarjeta del
acceso y en una sección del panel:

  · se llega al botón con Tab (no con clic), así que `:focus-visible` es real;
  · el contorno computado es `solid` de 3 px;
  · en la franja donde va el contorno (de 2 a 5 px fuera del borde del botón), los
    píxeles que con foco contrastan 3:1 o más con el mismo píxel en reposo suman
    al menos el área mínima de WCAG 2.4.13: el perímetro del botón por 2 px.
    Antes del arreglo esa área es 0 (primary: la sombra del tema borra el anillo;
    el resto: el anillo de Filament es de 2 px pegado al botón y a 1,4–2,2:1).

Movimiento reducido emulado y una espera de 150 ms antes de cada captura: la
transición de Filament (75 ms) no se mide a mitad de camino.

Devuelve 0 si todo pasa; 1 con la lista de fallos; 2 si el banco no está.
"""
from __future__ import annotations

import struct
import sys
import zlib
from pathlib import Path

RAIZ = Path(__file__).resolve().parent.parent.parent
BANCO = Path(sys.argv[1]) if len(sys.argv) > 1 else RAIZ / "build" / "foco-boton-del-panel"
COLORES = ("primary", "danger", "success", "warning", "info")
SITIOS = ("acceso", "panel")
MOTORES = ("chromium", "firefox", "webkit")
DESDE, HASTA = 2, 5  # outline-offset 2px + outline 3px


def png_rgb(datos: bytes) -> tuple[int, int, list[bytearray]]:
    """Decodifica un PNG RGB/RGBA de 8 bits (lo que devuelve Chromium) a filas RGB."""
    assert datos[:8] == b"\x89PNG\r\n\x1a\n"
    i, idat, ancho, alto, tipo = 8, b"", 0, 0, 0
    while i < len(datos):
        largo, = struct.unpack(">I", datos[i:i + 4])
        clase, cuerpo = datos[i + 4:i + 8], datos[i + 8:i + 8 + largo]
        if clase == b"IHDR":
            ancho, alto, prof, tipo = struct.unpack(">IIBB", cuerpo[:10])
            assert prof == 8 and tipo in (2, 6), f"PNG no soportado: prof={prof} tipo={tipo}"
        elif clase == b"IDAT":
            idat += cuerpo
        i += 12 + largo
    bpp = 4 if tipo == 6 else 3
    crudo, paso, filas, previa = zlib.decompress(idat), ancho * bpp, [], bytearray(ancho * bpp)
    for y in range(alto):
        f, linea = crudo[y * (paso + 1)], bytearray(crudo[y * (paso + 1) + 1:(y + 1) * (paso + 1)])
        for x in range(paso):
            a = linea[x - bpp] if x >= bpp else 0
            b, c = previa[x], (previa[x - bpp] if x >= bpp else 0)
            if f == 1: linea[x] = (linea[x] + a) & 255
            elif f == 2: linea[x] = (linea[x] + b) & 255
            elif f == 3: linea[x] = (linea[x] + (a + b) // 2) & 255
            elif f == 4:
                p = a + b - c
                pa, pb, pc = abs(p - a), abs(p - b), abs(p - c)
                linea[x] = (linea[x] + (a if pa <= pb and pa <= pc else b if pb <= pc else c)) & 255
        previa = linea
        filas.append(linea if bpp == 3 else bytearray(v for k, v in enumerate(linea) if k % 4 != 3))
    return ancho, alto, filas


def lum(r: int, g: int, b: int) -> float:
    c = [v / 255 for v in (r, g, b)]
    c = [v / 12.92 if v <= 0.04045 else ((v + 0.055) / 1.055) ** 2.4 for v in c]
    return 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]


def contraste(p: tuple[int, int, int], q: tuple[int, int, int]) -> float:
    a, b = lum(*p), lum(*q)
    return (max(a, b) + 0.05) / (min(a, b) + 0.05)


def franja(caja: dict) -> list[tuple[int, int]]:
    x0, y0 = int(caja["x"]), int(caja["y"])
    x1, y1 = int(caja["x"] + caja["width"]), int(caja["y"] + caja["height"])
    puntos = []
    for y in range(y0 - HASTA, y1 + HASTA):
        for x in range(x0 - HASTA, x1 + HASTA):
            dentro = x0 - DESDE <= x < x1 + DESDE and y0 - DESDE <= y < y1 + DESDE
            if not dentro:
                puntos.append((x, y))
    return puntos


def main() -> int:
    from playwright.sync_api import sync_playwright

    paginas = [BANCO / f"{n}.html" for n in ("claro", "oscuro")]
    if not all(p.is_file() for p in paginas):
        print(f"Falta el banco en {BANCO}: corre antes el test que lo genera.")
        return 2

    fallos: list[str] = []
    with sync_playwright() as pw:
        for motor in MOTORES:
            try:
                navegador = getattr(pw, motor).launch()
            except Exception as error:  # noqa: BLE001 — un motor ausente se reporta, no se salta
                fallos.append(f"{motor}: no arranca ({str(error).splitlines()[0]})")
                continue
            try:
                fallos.extend(medir(navegador, motor, paginas))
            finally:
                navegador.close()

    for f in fallos:
        print("FALLA", f)
    print(f"{len(fallos)} fallo(s)")
    return 1 if fallos else 0


def medir(navegador, motor: str, paginas: list[Path]) -> list[str]:
    fallos: list[str] = []
    for ruta in paginas:
        ctx = navegador.new_context(viewport={"width": 1440, "height": 900}, device_scale_factor=1,
                                    reduced_motion="reduce")
        pagina = ctx.new_page()
        pagina.goto(ruta.as_uri())
        pagina.focus("#antes")
        pagina.wait_for_timeout(150)
        _, _, reposo = png_rgb(pagina.screenshot(full_page=True))

        for sitio in SITIOS:
            for color in COLORES:
                ident = f"{sitio}-{color}"
                pagina.keyboard.press("Tab")
                pagina.wait_for_timeout(150)
                estado = pagina.evaluate(
                    "() => { const e = document.activeElement, s = getComputedStyle(e);"
                    " return {id: e.id, fv: e.matches(':focus-visible'), os: s.outlineStyle,"
                    " ow: s.outlineWidth, oc: s.outlineColor}; }")
                etiqueta = f"{motor} · {ruta.stem} · {ident}"
                if estado["id"] != ident or not estado["fv"]:
                    fallos.append(f"{etiqueta}: Tab no llegó con :focus-visible (activo {estado})")
                    continue
                if estado["os"] != "solid" or estado["ow"] != "3px":
                    fallos.append(f"{etiqueta}: contorno {estado['os']} {estado['ow']} {estado['oc']} (se pide solid 3px)")
                caja = pagina.evaluate(
                    "id => { const r = document.getElementById(id).getBoundingClientRect();"
                    " return {x: r.x + scrollX, y: r.y + scrollY, width: r.width, height: r.height}; }", ident)
                _, _, foco = png_rgb(pagina.screenshot(full_page=True))
                puntos = franja(caja)
                cambian = 0
                for x, y in puntos:
                    a = tuple(reposo[y][x * 3:x * 3 + 3])
                    b = tuple(foco[y][x * 3:x * 3 + 3])
                    if contraste(a, b) >= 3.0:
                        cambian += 1
                minimo = 2 * 2 * (int(caja["width"]) + int(caja["height"]))
                if cambian < minimo:
                    fallos.append(f"{etiqueta}: {cambian} px del contorno cambian a 3:1 o más; el mínimo (perímetro × 2 px) es {minimo}")
        ctx.close()
    return fallos


if __name__ == "__main__":
    sys.exit(main())
```

El navegador se cierra siempre (`finally: navegador.close()`), y el banco emula `prefers-reduced-motion: reduce`.

### Paso 0: estado inicial (el worktree ya está preparado; esto solo lo comprueba o lo repone)

```bash
set -euo pipefail
cd ~/ai-worktrees/laravel-muni-ui-foco-primario
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
SESION=/home/cesar/Dev/scripts/sesion
test -x "$SESION" || { echo "ABORTA: $SESION no es ejecutable"; exit 1; }
"$SESION" tomar . "foco-boton-primario: contorno de foco de .fi-btn.fi-color (0.23.2)"
git -c core.fsmonitor= status --short > .superpowers/minimax/foco-boton-primario/status-inicial.txt
test -f vendor/filament/filament/dist/theme.css || ~/bin/carga-segura foco-primario-install -- composer install --no-interaction --no-progress
test -f node_modules/alpinejs/dist/cdn.min.js || ~/bin/carga-segura foco-primario-npm -- npm ci --no-audit --no-fund
test -x .venv-a11y/bin/python || ~/bin/carga-segura foco-primario-venv -- npm run a11y:instalar
~/bin/carga-segura foco-primario-motores -- .venv-a11y/bin/python -m playwright install chromium firefox webkit
bash $S/verificar.sh foco-boton-primario 1 'test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 && test "$(composer show filament/support --format=json | jq -r ".versions[0]")" = v5.12.2'
```

**Precondición de versión.** `composer.lock` está ignorado (`.gitignore:2`) y `composer.json` admite cualquier
`filament/filament ^5.10`: la versión instalada no la fija el repo. El diagnóstico (rutas y líneas del vendor)
es de **5.12.2**, la que está instalada hoy en este worktree. Si la última línea del bloque no da 0, se detiene
la tarea y se escribe `bloqueo.md` con la versión encontrada: no se sigue con otra versión de Filament.
Si `sesion` no está o el bloque aborta, no se toca nada más: `bloqueo.md` con la salida literal.

`node_modules/` y `.venv-a11y/` van **dentro** del worktree, nunca como enlace al checkout principal. Si
`composer install` falla con el lock, **no** se copia `vendor/` de otro worktree: se escribe `bloqueo.md` con el
error literal.

### Paso 1: rojo

```bash
cp .superpowers/minimax/foco-boton-primario/aceptacion/FocoDelBotonDelPanelTest.php tests/FocoDelBotonDelPanelTest.php
cp .superpowers/minimax/foco-boton-primario/aceptacion/foco-boton-del-panel.py tests/navegador/foco-boton-del-panel.py
bash $S/verificar.sh foco-boton-primario 1 'printf "%s  %s\n" 8c68c7fd9769ab5d13e7ab62737fbded548438beaaeb2c396ea22db3d338505d tests/FocoDelBotonDelPanelTest.php cf2230d2bda54b11eb9fe0befb81016181ecb9a93c3d4edcc51061a6096d5e29 tests/navegador/foco-boton-del-panel.py | sha256sum -c -'
bash $S/verificar.sh foco-boton-primario 1 --rojo '~/bin/carga-segura foco-primario-rojo -- vendor/bin/pest tests/FocoDelBotonDelPanelTest.php --fail-on-skipped --display-skipped'
```

Salida esperada del rojo (corrida por el arquitecto el 2026-11-30, sin el arreglo, con `--fail-on-skipped`):
`Tests: 2 failed, 4 passed (22 assertions)`. Fallan «el botón de color del panel tiene un contorno de foco
propio…» y «en Chromium, Firefox y WebKit: …»; este último lista 120 fallos (40 por motor, dos por botón):

```
FALLA chromium · claro · acceso-primary: contorno none 1px rgb(16, 16, 16) (se pide solid 3px)
FALLA chromium · claro · acceso-primary: 0 px del contorno cambian a 3:1 o más; el mínimo (perímetro × 2 px) es 416
…
FALLA webkit · oscuro · panel-info: contorno none 3px oklch(1 0 0) (se pide solid 3px)
FALLA webkit · oscuro · panel-info: 0 px del contorno cambian a 3:1 o más; el mínimo (perímetro × 2 px) es 416
120 fallo(s)
```

El test de los alternadores pasa ya en rojo (no hay regla todavía): es una guarda para el verde, no el candado.

Si el rojo **no** falla, o algún test sale como *skipped*, se detiene la tarea: el candado no está midiendo
(falta `.venv-a11y` o `vendor`). Se escribe `bloqueo.md`.

### Paso 2: verde — el arreglo mínimo

Insertar en `resources/css/muni-ui-filament.css`, **inmediatamente después de la línea 332**
(`.fi-btn:active { transform:translateY(1px); }`), exactamente esto:

```css
/* FOCO DEL BOTÓN DE COLOR (WCAG 2.4.7 y 1.4.11). Filament apaga el contorno de todo
   `.fi-btn` (`outline-none`) y dibuja el foco como `box-shadow` (`ring-2`) dentro de
   `@layer components`. La sombra decorativa del primario, aquí arriba y SIN capa, lo
   reemplazaba: en el acceso de un sistema «Entrar» no cambiaba un píxel con el foco
   (0.19 a 0.23.1). Y el anillo de Filament en un botón de color es color-500 al 50 %:
   1,37–2,22:1 sobre el papel. Contorno propio con --muni-focus (petróleo en claro,
   celeste en oscuro), sin capa y con !important como el foco del campo. Medido:
   6,35:1 o más en claro y 8,18:1 o más en oscuro. El lima de la barra lateral no
   sirve fuera de ella: 1,24–1,47:1 sobre el papel. `z-index:1`: en un grupo, el
   botón vecino pintaría encima del contorno. Los alternadores (label, aria-pressed)
   quedan fuera: tienen otro anillo y otro estado. Candado: FocoDelBotonDelPanelTest. */
.fi-btn.fi-color-primary:not(label):not([aria-pressed]):focus-visible,
.fi-btn-color-primary:focus-visible,
.fi-btn.fi-color:not(label):not([aria-pressed]):focus-visible { outline:3px solid var(--muni-focus) !important; outline-offset:2px; z-index:1; }
```

Reglas: sin `@layer`, sin regla `.dark` aparte (`--muni-focus` ya cambia en `.dark{`, `:205`), sin `transition`,
sin literales de color nuevos, sin tocar la línea 331 ni otras reglas.

```bash
bash $S/verificar.sh foco-boton-primario 1 '~/bin/carga-segura foco-primario-verde -- vendor/bin/pest tests/FocoDelBotonDelPanelTest.php --fail-on-skipped --display-skipped'
bash $S/verificar.sh foco-boton-primario 1 '~/bin/carga-segura foco-primario-vecinos -- vendor/bin/pest tests/FocoDeLaBarraLateralTest.php tests/BordeDeCampoEnPanelTest.php tests/TemaFilamentTest.php tests/ImpresionGanaAlTemaTest.php tests/FocoVisibleTest.php tests/MovimientoReducidoEnPanelTest.php tests/PrimarioMunicipalTest.php --fail-on-skipped'
bash $S/verificar.sh foco-boton-primario 1 'php vendor/bin/pint --test tests/FocoDelBotonDelPanelTest.php'
bash $S/verificar.sh foco-boton-primario 1 'python3 -I -m py_compile tests/navegador/foco-boton-del-panel.py'
```

Salida esperada: el primero `Tests: 6 passed`, sin *skipped*; el segundo, todo en verde; Pint `{"tool":"pint","result":"passed"}`
o `PASS`; `py_compile` sin salida, código 0.

### Paso 3: commit

```bash
bash $S/verificar.sh foco-boton-primario 1 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "resources/css/muni-ui-filament.css tests/FocoDelBotonDelPanelTest.php tests/navegador/foco-boton-del-panel.py "'
git -c core.fsmonitor= add -- tests/FocoDelBotonDelPanelTest.php tests/navegador/foco-boton-del-panel.py
git -c core.fsmonitor= commit --only -m "fix(panel): el botón de color muestra el foco del teclado

La sombra decorativa del primario iba sin capa y reemplazaba el anillo de
Filament (box-shadow en @layer components): en el acceso de un sistema
«Entrar» no cambiaba un píxel con el foco (WCAG 2.4.7). El anillo de los demás colores
existía pero no llegaba a 3:1 (1.4.11). Contorno propio de 3 px con
--muni-focus, sin capa y con !important, en todo .fi-btn.fi-color salvo
los alternadores. Candado de CSS y banco por píxel en Chromium, Firefox y
WebKit, en claro y en oscuro." -- resources/css/muni-ui-filament.css tests/FocoDelBotonDelPanelTest.php tests/navegador/foco-boton-del-panel.py
```

Sin `Co-Authored-By` ni ninguna atribución a una IA. Los archivos nuevos se registran con `git add` explícito
antes, porque `commit --only` no acepta rutas sin seguimiento.

### Criterios de aceptación

- Los 6 tests de `tests/FocoDelBotonDelPanelTest.php` pasan con `--fail-on-skipped`: ninguno *skipped*, y el
  banco corre en los tres motores (un motor que no arranca es fallo, no salto).
- Los dos archivos de aceptación tienen los sha256 de arriba.
- El único cambio en `resources/css/muni-ui-filament.css` es el bloque insertado tras la línea 332.
- Los tests vecinos del tema siguen en verde.

## Tarea 2: CHANGELOG 0.23.2

### Archivo

- `CHANGELOG.md`, nada más. No tocar `README.md` ni `docs/` (los trabaja otra sesión).

### Cambio exacto

1. La línea 13 `## [Sin publicar]` (la sección que ya salió como `v0.23.1`, etiqueta `30245c5` del 2026-11-30)
   pasa a `## [0.23.1] - 2026-11-30`. El texto de esa sección no se toca.
2. Inmediatamente antes de esa línea (después de la línea en blanco que sigue al párrafo de la cabecera,
   es decir, entre las líneas 12 y 13 de hoy), insertar **exactamente** el contenido de
   `.superpowers/minimax/foco-boton-primario/aceptacion/changelog-0.23.2.md` (sha256
   `a566867b0fb894ffc2bd888b2e5e5e665938b022eeb55b2c9238743445a456b0`, termina en una línea en blanco):

```markdown
## [Sin publicar]

Se publicará como **0.23.2** (corrección). Solo cambia el tema del panel: **los sistemas con `MuniPanel` deben
volver a publicar `muni-ui-filament.css`** (`php artisan vendor:publish --tag=muni-ui-filament --force`); subir
el `composer.json` no aplica nada por sí solo. No toca PHP, Blade ni dependencias.

### Corregido

- **El botón de color del panel no mostraba el foco del teclado** (WCAG 2.2 AA 2.4.7). Reportado en el
  `/admin/login` de un sistema: con Tab, «Entrar» no cambiaba un píxel. La sombra decorativa que el tema le pone
  al botón primario iba sin capa CSS y reemplazaba el anillo de foco de Filament, que también es una
  `box-shadow` (en `@layer components`). Pasaba desde 0.19 como mínimo; no es una regresión.
- El anillo de Filament de los demás botones de color (danger, success, warning, info) sí se dibujaba, pero a
  1,37–2,22:1 sobre el papel del panel, bajo el 3:1 de WCAG 1.4.11. Ahora todo `.fi-btn.fi-color` (y el
  `.fi-btn-color-primary` heredado) recibe un contorno propio de 3 px con `--muni-focus`, separado 2 px, sin capa
  y con `!important`: 6,35:1 o más en claro (petróleo) y 8,18:1 o más en oscuro (celeste). Los alternadores
  (`label.fi-btn` y `[aria-pressed]`) quedan como estaban. Candado: `FocoDelBotonDelPanelTest` (CSS, y banco
  por píxel en Chromium, Firefox y WebKit, en claro y en oscuro, sobre el componente de Filament con el tema).

### Qué hacer al subir

- `composer update muni-graneros/laravel-muni-ui` y `php artisan vendor:publish --tag=muni-ui-filament --force`.
  Comprobar con `diff public/vendor/muni-ui/filament.css vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css`
  (sin salida = al día). Reiniciar Octane si el sistema lo usa.
```

### Verificación y commit

```bash
bash $S/verificar.sh foco-boton-primario 2 'printf "%s  %s\n" a566867b0fb894ffc2bd888b2e5e5e665938b022eeb55b2c9238743445a456b0 .superpowers/minimax/foco-boton-primario/aceptacion/changelog-0.23.2.md | sha256sum -c -'
bash $S/verificar.sh foco-boton-primario 2 '{ git -c core.fsmonitor= show origin/develop:CHANGELOG.md | head -n 12; cat .superpowers/minimax/foco-boton-primario/aceptacion/changelog-0.23.2.md; git -c core.fsmonitor= show origin/develop:CHANGELOG.md | tail -n +13 | sed "1s/^## \[Sin publicar\]\$/## [0.23.1] - 2026-11-30/"; } | cmp - CHANGELOG.md'
bash $S/verificar.sh foco-boton-primario 2 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4-)" = "CHANGELOG.md"'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.23.2 repone el foco del botón de color del panel

Anota que los sistemas con MuniPanel deben volver a publicar
muni-ui-filament.css, y titula 0.23.1 la sección que salió con esa
etiqueta sin renombrarse." -- CHANGELOG.md
```

### Criterios de aceptación

- Un solo `## [Sin publicar]`, con 0.23.2, la orden de republicar el tema y el defecto corregido.
- La sección anterior titulada `## [0.23.1] - 2026-11-30`, sin otros cambios.
- `CHANGELOG.md` es **byte a byte** igual a: las 12 líneas de cabecera de `origin/develop`, el bloque de
  `aceptacion/changelog-0.23.2.md` y el resto de `origin/develop` con solo la línea 13 retitulada (`cmp` sale 0).
  Eso cubre a la vez el texto completo del bloque nuevo y que ninguna línea histórica cambie.

## Verificación final

```bash
bash $S/verificar.sh foco-boton-primario final 'command -v red-team-fuzzer && command -v universal-pattern-detector'
bash $S/verificar.sh foco-boton-primario final '~/bin/carga-segura foco-primario-pest -- vendor/bin/pest --exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped'
bash $S/verificar.sh foco-boton-primario final --rojo '~/bin/carga-segura foco-primario-pest-preexistente -- vendor/bin/pest tests/PlantillaDePantallaTest.php --filter="en Chromium y Firefox: salto"'
bash $S/verificar.sh foco-boton-primario final '~/bin/carga-segura foco-primario-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh foco-boton-primario final 'php vendor/bin/pint --test'
bash $S/verificar.sh foco-boton-primario final 'test "$(git -c core.fsmonitor= diff --name-only origin/develop...HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md resources/css/muni-ui-filament.css tests/FocoDelBotonDelPanelTest.php tests/navegador/foco-boton-del-panel.py "'
bash $S/verificar.sh foco-boton-primario final 'git -c core.fsmonitor= status --short > .superpowers/minimax/foco-boton-primario/status-final.txt; diff .superpowers/minimax/foco-boton-primario/status-inicial.txt .superpowers/minimax/foco-boton-primario/status-final.txt'
bash $S/verificar.sh foco-boton-primario final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh foco-boton-primario final 'red-team-fuzzer --base origin/develop . > /dev/null'
bash $S/verificar.sh foco-boton-primario final 'universal-pattern-detector --base origin/develop --with-semgrep . > /dev/null'
/home/cesar/Dev/scripts/sesion soltar .
```

**Fallo preexistente (no es de este plan).** La suite completa de `origin/develop`, corrida por el arquitecto en
este worktree el 2026-11-30 con `vendor`, `node_modules` y `.venv-a11y`, da `Tests: 1 failed, 1600 passed (7735
assertions)` en 939 s. El único fallo es `PlantillaDePantallaTest` › «en Chromium y Firefox: salto,…»:
`publica/firefox: Shift+Tab no vuelve por el mismo camino` (banco `plantilla-pantalla`, que este plan no toca).
Por eso la suite se corre excluyéndolo y se registra aparte con `--rojo`: si ese test pasa a verde o cambia de
motivo, no es asunto de este plan, pero si **otro** test falla, sí. No se intenta arreglar aquí.

Los escáneres van **después** de comprobar que no hay archivos sin seguimiento ni modificados. Sin `--todo`,
`red-team-fuzzer` analiza solo lo cambiado respecto de `--base` más lo modificado o sin seguimiento del árbol
(`/usr/local/bin/red-team-fuzzer:10-13`): con el árbol limpio, exactamente los cuatro archivos del diff. Su salida
va a `/dev/null` y en `verificacion.txt` queda solo el código de salida. Si uno sale 1, se lo corre a mano para ver
el hallazgo (las muestras de secretos ya salen enmascaradas, `:21`).

Salida esperada: Pest completo (sin el preexistente) en verde (el test nuevo sin *skip*), PHPStan `[OK] No errors`, Pint `PASS`, los dos
escáneres con salida 0 (salida 1 = hallazgo alto: se corrige antes de revisar), el diff contra `origin/develop`
con exactamente los cuatro archivos y el `status` igual al inicial.

Prohibido en todo el plan: comandos que nombren `.env`; `rm -rf` o `mv` sobre `vendor/`; exportar o cambiar
variables `CARGA_*`; `HEAD~1 HEAD` como rango; `git add -A`/`git add .`; `--dirty` en Pint; enlaces simbólicos
de `node_modules`, `vendor` o `.venv-a11y` hacia fuera del worktree; push, PR, merge o tag.

## Ronda 2: el banco se lanza con Process, no con exec (decisión del arquitecto, 30-nov)

La revisión 1 marcó un solo problema: `red-team-fuzzer --base origin/develop .` sale 1 con un hallazgo ALTO,
`EXEC_VARIABLE` en `tests/FocoDelBotonDelPanelTest.php:235`, el `exec()` que lanza el banco. Los argumentos ya iban con
`escapeshellarg`, así que no era explotable, pero la compuerta exige que el escáner salga 0.

El arquitecto cambió el archivo de aceptación (`aceptacion/FocoDelBotonDelPanelTest.php`; el respaldo es `.v1`). El
banco ahora corre con `new \Symfony\Component\Process\Process([$python, __DIR__.'/navegador/foco-boton-del-panel.py'])`:
los argumentos van en un arreglo y no pasan por la shell. `symfony/process` ya está en `vendor/` como dependencia de
Laravel. El sha256 nuevo del archivo es:

    8c68c7fd9769ab5d13e7ab62737fbded548438beaaeb2c396ea22db3d338505d  tests/FocoDelBotonDelPanelTest.php

Ese sha reemplaza al de la lista de sha256 de arriba.

En esta ronda:
1. Copiar el archivo de aceptación nuevo sobre `tests/FocoDelBotonDelPanelTest.php`:
   `cp .superpowers/minimax/foco-boton-primario/aceptacion/FocoDelBotonDelPanelTest.php tests/FocoDelBotonDelPanelTest.php`
   Comprobar el sha256 contra el de arriba.
2. Hacer un commit solo de ese archivo:
   `git -c core.fsmonitor= commit -m "test(panel): el banco del foco corre con Process y argumentos en arreglo" --only -- tests/FocoDelBotonDelPanelTest.php`
   El CSS, el CHANGELOG y los commits previos no se tocan.
3. El arquitecto archivó el registro anterior como `verificacion.ronda1.txt`. En un `verificacion.txt` nuevo se
   registran otra vez, con su comando literal y **en verde**, todas las verificaciones no `--rojo` de la Tarea 1 y de
   la Final, en orden. Incluyen los tres motores, la suite completa con sus exclusiones y los dos escáneres. En las
   verificaciones que comprueban la lista de archivos o el sha256 del test, el sha válido es el nuevo.
4. Si algo sale en rojo, se escribe `bloqueo.md` con la salida y se para.


**Ronda 2b (arquitecto):** el pre-commit del repo corre Pint y cambió el `\Symfony\...\Process` en línea por un `use`.
El archivo de aceptación pasa a ser el blob ya commiteado en `cc58f37` (sha `8c68c7fd…505d`, que es la forma estable
de Pint). Los pasos 1 y 2 ya están hechos y **no se repiten**: no hay copia ni commit nuevos. Se sigue desde el paso 3,
registrando todas las verificaciones no `--rojo` de la Tarea 1 y de la Final en el `verificacion.txt` actual. El rojo
del sha queda superado al repetir el mismo comando.


**Ronda 2c (arquitecto):** la revisión rechazó el registro de la ronda 2 por tres motivos mecánicos:
- la suite final quedó interrumpida (un `inicio` sin `fin`);
- el chequeo del sha viejo `58aa92f2…` quedó en rojo;
- la Tarea 2 no tenía ninguna verificación en verde.

El arquitecto archivó ese registro como `verificacion.ronda2.txt`. En el `verificacion.txt` nuevo se registran,
**todas en verde**, las verificaciones no `--rojo` de la Tarea 1, las posteriores al commit de la Tarea 2 y las de la
Final, en ese orden. No se toca el código, el CSS, el CHANGELOG ni los commits.

La suite completa tarda más que el tope de los procesos en segundo plano del constructor. Para que no se corte, se
lanza desacoplada: `setsid nohup bash -c '<la orden verificar.sh literal>' > .superpowers/minimax/foco-boton-primario/suite.log 2>&1 &`.
Después se espera su fin mirando `suite.log` cada 2 minutos, sin lanzar otra copia. Si aun así queda un `inicio`
sin `fin`, se escribe `bloqueo.md` y se para.

## Fuera de alcance

- **Botón gris** (`color="gray"`, sin `.fi-color`): su anillo es `currentcolor` (gray-950 opaco, 2 px) y no lo
  pisa ninguna regla del tema. No se cambia.
- **Botones-alternador**: `label.fi-btn` (el foco está en el `input` previo, `button.css:126` y `:143`) y
  `.fi-btn[aria-pressed]` (el foco está en el propio botón, con `ring-gray-950/10`, `button.css:22-24`). Los dos
  pueden llevar `.fi-color` (`ColorManager.php:131`), así que el arreglo los **excluye explícitamente** con
  `:not(label):not([aria-pressed])` y un test lo exige. Su anillo también se ve poco: es otro defecto, con otra
  medida (incluye el estado presionado). Se anota como seguimiento.
- `.fi-icon-btn` fuera de la barra lateral, `.fi-link`, pestañas y acciones de tabla: no los cubre este arreglo
  ni el banco. Merecen un barrido de foco propio del panel.
- La sombra decorativa del primario (`muni-ui-filament.css:331`) se queda como está, sin capa: moverla a
  `@layer components` cambiaría su prioridad frente a utilidades del host y no hace falta para el foco.
- `README.md`, `docs/` (sesión `laravel-muni-ui-20`), `src/`, versión en `package.json`, etiqueta, push, PR,
  merge y republicación en los sistemas.
- El fallo preexistente de `PlantillaDePantallaTest` en Firefox (Shift+Tab en la página pública).
- La ruta `/admin/login` de un sistema host: este paquete no la tiene. Tras republicar el tema en un sistema,
  repetir la medida de dev-66 (Tab a «Entrar», claro y oscuro) en ese sistema.

## Respuesta a la crítica

Crítica de Codex del 2026-11-30 (`critica-plan.md`, último veredicto `CRITICA: OBJECIONES`). Plan anterior
respaldado en `plan.v1-antes-de-critica.md`.

1. **`sesion` no ejecutable — rebatida con evidencia, y endurecida igual.** `ls -l /home/cesar/Dev/scripts/sesion`
   da `775` y el arquitecto lo corrió en esta sesión (`Sin marcador de sesión en: …`); Codex no lo ve porque su
   sandbox tapa `~/Dev` con tmpfs. Aun así, el Paso 0 ahora usa `set -euo pipefail` y aborta con `test -x` antes
   de tocar el worktree.
2. **Filament no reproducible — aplicada.** Precondición en el Paso 0: `composer show filament/filament` y
   `filament/support` deben dar `v5.12.2` (verificado hoy: ambos `v5.12.2`); si no, `bloqueo.md`.
3. **`/admin/login` no existe en este repo — aplicada.** El encabezado y el alcance dicen ahora que lo que se
   verifica es el componente `<x-filament::button>` con el CSS real y el tema, no una ruta de host; el CHANGELOG
   y el commit dicen «en el acceso de un sistema»; la verificación en un host tras republicar queda en «Fuera de
   alcance».
4. **Alternadores — aplicada.** Confirmado: `[aria-pressed]` puede llevar `.fi-color` y su foco está en el propio
   botón (`button.css:22-24`). Los selectores con `.fi-color` llevan `:not(label):not([aria-pressed])` y un test
   nuevo lo exige; la explicación de «Fuera de alcance» se corrigió (el foco no siempre está en un input).
5. **Tests omitidos pasan — aplicada.** `--fail-on-skipped --display-skipped` (opciones verificadas en
   `pest --help`) en el rojo, el verde, los vecinos y la suite final. El rojo de hoy: 2 failed, 4 passed, 0 skipped.
6. **CHANGELOG sin verificar contenido — aplicada.** El bloque nuevo vive en
   `aceptacion/changelog-0.23.2.md` (sha256 en el plan) y `cmp` compara `CHANGELOG.md` byte a byte contra
   cabecera de `origin/develop` + bloque + resto de `origin/develop` con solo la línea 13 retitulada. Probado en
   seco por el arquitecto: el archivo esperado tiene `## [Sin publicar]` en la 13, `## [0.23.1] - 2026-11-30` en
   la 38 y `## [0.23.0]` en la 72.
7. **Escáneres sobre `.` — rebatida en parte, aplicada en parte.** Sin `--todo` el escáner ya se limita al diff
   contra `--base` más lo modificado o sin seguimiento (`/usr/local/bin/red-team-fuzzer:10-13`) y enmascara las
   muestras de secretos (`:21`); pasarle archivos sueltos no sirve porque solo acepta una `ruta`. Aplicado: los
   escáneres corren después de exigir `git status --porcelain --untracked-files=all` vacío (así analizan
   exactamente los cuatro archivos del diff) y su salida va a `/dev/null`.
8. **Solo Chromium — aplicada.** El banco corre en Chromium, Firefox y WebKit; un motor que no arranca es fallo,
   no salto. Rojo: 40 fallos por motor; con el arreglo: `0 fallo(s)` en los tres. El Paso 0 instala los tres
   motores. El login real de un host sigue fuera (ver punto 3).

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
