# kit-animaciones-a — tokens de movimiento, «entrada» y «revelado» (BORRADOR, sin sellar)

Plan A de la spec `spec-kit-animaciones-base.md` (destino en el repo:
`docs/superpowers/specs/2026-12-01-kit-animaciones-base-design.md`). Primera entrega del movimiento del kit:
tokens nuevos, hoja `hefesto-ui-movimiento.css` de adhesión voluntaria, módulo `hf-revelar.js` y dos componentes
Blade finos. Nada de micro-interacciones, decoración infinita, 3D ni transiciones de vista.

- Repo `hefesto-laravel-ui` (Hefesto, cuenta personal). Rama `feature/claude-kit-animaciones-a` en un worktree propio
  bajo `~/ai-worktrees/` (nunca `/tmp`), creado desde `origin/develop` **después** de que entre `kit-linea-original`
  [decisión d8, aprobada 1-dic].
- Convenciones: `DESIGN.md` §1, §6, §7, §8, §10 y la skill `blade-livewire-design`. Lecciones: `LECCIONES.md` 1–14.
- Slug del arquitecto: `kit-animaciones-a`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Decisiones d1–d8 aprobadas por César el 1-dic; además, el sitio hefesto-studio.cl hoy oculta contenido sin JS (autoAlpha de GSAP): el kit no reproduce eso.

**Decisiones.** Cada lugar donde el plan usa una decisión de la spec §7 lleva la marca `[decisión dN, aprobada 1-dic]`:

| Decisión | Valor aprobado |
|---|---|
| d1 | Transiciones de *estado* pueden animar `color`/`background-color`/`border-color`/`stroke-dashoffset` (lista cerrada); entrada y revelado, solo `transform`/`opacity`. En este plan la lista cerrada se exige solo a los archivos nuevos. |
| d2 | El kit publica `resources/js/hf-revelar.js` (≤ 45 líneas útiles, sin dependencias, módulo ES que importa el Vite del anfitrión, `IntersectionObserver`, sin Alpine). Sin JS todo se ve. |
| d3 | El hero entra sin fundido (solo `transform`). El fundido existe solo como `data-hf-entrada="suave"`. |
| d4 | Entrada 600 ms, distancia 18 px, escalón 90 ms, curva `--hf-ease`. Revelado: 600 ms y 24 px (valores de la spec §3.2; d4 no los fija). |
| d5 | Decoración infinita fuera. |
| d6 | 3D fuera del kit base. |
| d7 | Con `prefers-reduced-motion: reduce` no se anima nada: contenido directo, sin fundido corto. |
| d8 | Va después de `kit-linea-original`: `--hf-dur`, `--hf-dur-slow` y `--hf-ease` siguen existiendo; los tokens nuevos se declaran en las dos hojas de tokens. |

## Diagnóstico

Leído en el worktree de solo lectura `~/ai-worktrees/_lectura-hefesto-laravel-ui` (origin/develop). No se ejecutó
ninguna prueba, build ni navegador. Ese worktree no tiene `vendor/`: lo de Livewire se comprobó en el checkout
principal `~/Dev/personal/hefesto-laravel-ui` (Livewire v4.4.8).

**Tokens de movimiento hoy**
- `resources/css/hefesto-ui.css:132-139`: `--hf-ease: cubic-bezier(0.22, 1, 0.36, 1)`, `--hf-dur: 160ms`,
  `--hf-dur-slow: 600ms`, dentro del `:root` de base que abre en `:42`. **La spec §3.2 se equivoca**: dice que
  `--hf-ease` vale `cubic-bezier(.2,.7,.2,1)`. En realidad ya es la curva de la portada (S1), así que no hace falta un
  `--hf-ease-entrada` [decisión d4, aprobada 1-dic].
- `resources/css/hefesto-ui.css:354-356`: bloque `@media (prefers-reduced-motion: reduce) { :root { --hf-dur: 0ms;
  --hf-dur-slow: 0ms; } }`.
- `resources/css/hefesto-ui-filament.css:106-111`: los mismos tres tokens, en el `:root` que abre en `:7`.
  `:135-137` trae el mismo bloque reducido, colocado después del `:root` para ganar la cascada.
- `resources/css/hefesto-ui-filament.css:330,337-339`: **el panel ya anima**. `@keyframes hf-fall` (solo
  `transform`) se aplica a `.fi-wi, .fi-section, .fi-ta`, y una guardia propia lo quita con movimiento reducido.
  Consecuencia: la prueba g de la spec («`getAnimations()` vacío en el panel») es falsa tal como está escrita. El
  banco de este plan filtra por nombre (`hf-entrada*`) en vez de exigir cero animaciones.

**Pruebas que cuentan o vigilan tokens** (las nombra la decisión d8; todas deben seguir en verde):
- `tests/MovimientoReducidoEnPanelTest.php:27-46`. `mrpTokensReducidos()` solo reconoce el bloque reducido si es
  exactamente `@media (…reduce) { :root { … } }`, con un único `:root` y sin otra regla dentro.
  - `:72-81` exige que **las dos hojas apaguen exactamente el mismo conjunto** de tokens. Un token nuevo apagado en
    una sola hoja la pone en rojo.
  - `:83-94` exige que el bloque reducido vaya después del `:root` base.
  - `:96-105` prohíbe que `.dark` rearme `--hf-dur`.
- `tests/AnilloDeAvanceTest.php:232-268`: localiza el `:root` base por `--hf-dur: Nms` y exige `--hf-dur-slow` ahí,
  bajado a 0 en el bloque reducido y ausente de `.dark` y `[data-hf-theme="light"]`.
- `tests/FocoVisibleTest.php:208-234`: todo `var(--hf-*)` que lee un componente debe estar definido en **las dos**
  hojas.
- `tests/TemaFilamentTest.php`:
  - `:148-179`: todo `var(--hf-*)` de los componentes debe estar en el `:root` del tema.
  - `:196-210`: `hf-fall` no puede arrancar en `opacity:0` (LCP).
  - `:283-307`: ninguna transición del tema anima `all`, `outline` ni `box-shadow`.
- `tests/VitrinaNavegableTest.php:118`: la hoja de la vitrina no declara `--hf-*`.
- Las pruebas `AgendaDeHorasTest:495`, `AjustesDeCuentaTest:444`, `AyudaBreveTest:548`, `BuscadorEnListaLargaTest:527`
  y `CampoDeClaveTest:356` exigen `var(--hf-dur)` en las transiciones de sus componentes. No cambian, pero confirman
  que `--hf-dur` no se puede renombrar.

**Distribución y Filament**
- `src/HefestoUiServiceProvider.php:35-49`: `hefesto-ui-css` publica solo `hefesto-ui.css`, y `hefesto-ui-filament`
  publica `filament.css`, `filepond-video.js` y `nombre-accesible-select.js` a `public/vendor/hefesto-ui/`.
- `src/Filament/HefestoPanel.php:80-103`: los render hooks inyectan solo esos tres archivos. La hoja de movimiento y
  el módulo **no** se publican ni se inyectan: el anfitrión los importa desde `vendor/` en su Vite, como `echo.js`
  (`resources/js/README.md`, sección «Uso») y como `hefesto-ui.css` (`README.md:60-74`).
- `DESIGN.md:174-177` (§7): el panel carga solo `filament.css`. Si la hoja de movimiento quedara fuera del panel, el
  contenido sigue visible igual, porque ningún selector reconoce los atributos. Ese es el comportamiento buscado
  (spec §3.6).

**Pruebas transversales que un archivo nuevo dispara**
- `tests/TodosRendericanTest.php:38-65` y `tests/VitrinaNavegableTest.php:86-107` recorren el directorio: los dos
  componentes nuevos quedan cubiertos solos. Los dos deben renderizar no vacío con solo un slot, sin props
  obligatorias.
- `tests/NonceCspEnLineaTest.php:59-63`, `tests/SinRastrosDeDepuracionTest.php:22-25`,
  `tests/PlantillasCompilanTest.php:17` y `tests/FocoVisibleTest.php:29` también barren componentes. Los nuevos no
  emiten `<style>` ni `<script>`.
- `tests/ArchivosDePruebaIndependientesTest.php:17-25` y `tests/Pest.php:22-24`: una función usada por dos archivos
  de prueba va en `tests/Helpers/`. Los helpers de este plan viven en `tests/Helpers/HojaDeMovimiento.php`, con
  prefijo `mov`. No se llama a `mrpTokensReducidos()`, `anilloBloque()` ni a ningún helper de otro `*Test.php`.

**Banco de navegador**
- `tests/BotonEstadosNavegadorTest.php:24-117` y `tests/navegador/boton-estados.py:1-36` son el patrón: banco en
  `build/` (ignorado, `.gitignore`), cuatro páginas (dos hojas × dos temas), Python de `.venv-a11y`, salto con
  motivo sin el entorno.
- Ese banco mete la hoja en `<style>` en línea, incompatible con una CSP estricta. El banco de movimiento enlaza
  hojas y script como archivos, y los sirve con cabecera CSP desde `page.route`.
- `.venv-a11y` **no existe** ni en el worktree de lectura ni en el checkout principal. Chromium y Firefox de
  Playwright sí están en `~/.cache/ms-playwright`.

**JS y dependencias**
- `package.json`: `devDependencies` son solo `alpinejs`, `@alpinejs/focus` y `axe-core`. **No hay runner de JS.** El
  módulo se prueba por su texto (Pest) y por su comportamiento en el banco (Tarea 5). No se agrega ninguna
  dependencia npm.
- La directiva `intersect` viaja en `vendor/livewire/livewire/dist/livewire.js` y `livewire.csp.js` (comprobado).
  Este plan **no la usa** [decisión d2, aprobada 1-dic]: un `IntersectionObserver` plano no depende de Alpine, sirve igual en el
  plan B (React/Astro) y no tiene expresión que la build CSP pueda rechazar. Se aparta de la spec §3.4
  (`x-data="hfRevelar"` + `x-intersect`); la spec se corrige al sellar.
- Comentarios que harían fallar una búsqueda ingenua: `resources/js/mapa-personas.js:2` («CDN (unpkg)») y
  `resources/views/components/tooltip.blade.php:80` («`will-change`»). Toda prueba de cadenas prohibidas quita antes
  los comentarios.

**Transiciones de estado fuera de la lista cerrada de d1** (hoy; **fuera de alcance**, ola 2) [decisión d1, aprobada 1-dic]
- `stepper.blade.php:180` usa `transition:all`.
- `chart-bar.blade.php:58` anima `height`.
- `nav-grupo.blade.php:117,119` anima `grid-template-rows`.
- `asistente.blade.php:506` anima `width`.
- `chart-donut.blade.php:50` anima `stroke-dasharray`.
- Animan `box-shadow`: `card.blade.php:12`, `otp-input.blade.php:49`, `input.blade.php:122`, `textarea.blade.php:168`
  y `record-list.blade.php:126`.
- Unas 40 transiciones usan el atajo `background` en vez de `background-color`.

Por eso la prueba de la lista cerrada se aplica solo a los archivos nuevos. Llevarla a todo el kit pondría la suite en
rojo con componentes que este plan no puede tocar.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.**
  - La hoja es CSS declarativo.
  - Los dos componentes son plantillas finas que traducen props a atributos.
  - El módulo usa el `IntersectionObserver` de la plataforma, que ya es un Observer: no se implementa ninguno propio.
- Una Strategy o una Factory para la etiqueta o el paso sería estructura sin variación que ordenar: hay una sola
  regla (lista de etiquetas permitidas, entero 1–4).
- Lo único compartido son los helpers de prueba, y van en `tests/Helpers/` por la regla del repo, no por un patrón.

## Tarea 1 — Tokens de movimiento en las dos hojas de tokens

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`,
`tests/Helpers/HojaDeMovimiento.php` (nuevo), `tests/MovimientoBaseTest.php` (nuevo).

**Contrato:**
- En el `:root` de base de cada hoja (el que declara `--hf-dur: 160ms`), justo después de `--hf-dur-slow`, se agregan
  [decisión d4, aprobada 1-dic] [decisión d8, aprobada 1-dic]:
  `--hf-dur-entrada: 600ms; --hf-dur-revelar: 600ms; --hf-dist-entrada: 18px; --hf-dist-revelar: 24px;
  --hf-paso: 90ms;`
  Llevan un comentario corto que remite a la hoja de movimiento y a DESIGN §6.
- En el bloque reducido de **cada** hoja, el mismo `:root` único recibe [decisión d7, aprobada 1-dic]:
  `--hf-dur-entrada: 0ms; --hf-dur-revelar: 0ms; --hf-dist-entrada: 0px; --hf-dist-revelar: 0px; --hf-paso: 0ms;`
  - El bloque sigue siendo una sola regla `:root`, que es lo que exige `mrpTokensReducidos()`.
  - Mismo conjunto en las dos hojas (`MovimientoReducidoEnPanelTest:72`).
- Ningún bloque de tema (`.dark`, `[data-hf-theme=…]`, el de impresión) declara estos tokens. Cada token aparece
  exactamente dos veces por hoja: base y reducido.
- `--hf-dur`, `--hf-dur-slow` y `--hf-ease` no cambian.

**Test (escribirlo primero).** `tests/Helpers/HojaDeMovimiento.php`:

```php
<?php

/*
|--------------------------------------------------------------------------
| Lectura de la hoja de movimiento y de sus tokens (plan kit-animaciones-a)
|--------------------------------------------------------------------------
|
| La usan tests/MovimientoBaseTest.php y tests/MovimientoNavegadorTest.php. Vive
| acá por la regla de ArchivosDePruebaIndependientesTest: una función de dos
| archivos de prueba no puede declararse dentro de uno de ellos. Prefijo `mov`.
*/

/** Tokens nuevos de movimiento, nombre => valor de base. [decisión d4, aprobada 1-dic] */
function movTokensNuevos(): array
{
    return [
        '--hf-dur-entrada' => '600ms',
        '--hf-dur-revelar' => '600ms',
        '--hf-dist-entrada' => '18px',
        '--hf-dist-revelar' => '24px',
        '--hf-paso' => '90ms',
    ];
}

/** Valor de cada token nuevo con prefers-reduced-motion: reduce. [decisión d7, aprobada 1-dic] */
function movTokensNuevosReducidos(): array
{
    return [
        '--hf-dur-entrada' => '0ms',
        '--hf-dur-revelar' => '0ms',
        '--hf-dist-entrada' => '0px',
        '--hf-dist-revelar' => '0px',
        '--hf-paso' => '0ms',
    ];
}

/** Los únicos atributos data-hf-* del contrato de movimiento (el plan B los repite en React y Astro). */
function movAtributosDelContrato(): array
{
    return ['data-hf-entrada', 'data-hf-revelar', 'data-hf-paso', 'data-hf-armado', 'data-hf-visto'];
}

function movRutaHoja(): string
{
    return __DIR__.'/../../resources/css/hefesto-ui-movimiento.css';
}

function movRutaJs(): string
{
    return __DIR__.'/../../resources/js/hf-revelar.js';
}

/** La hoja de movimiento, o '' si todavía no existe (el rojo dice qué falta en vez de reventar). */
function cssMovimiento(): string
{
    return is_file(movRutaHoja()) ? (string) file_get_contents(movRutaHoja()) : '';
}

function movSinComentariosCss(string $css): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', $css);
}

/** JS sin comentarios de bloque ni de línea. No corta el `//` de una URL (`https://`). */
function movSinComentariosJs(string $js): string
{
    $js = (string) preg_replace('#/\*.*?\*/#s', '', $js);

    return (string) preg_replace('#(^|[^:\'"\\\\])//.*$#m', '$1', $js);
}

/** Blade sin comentarios de Blade ni de CSS. */
function movSinComentariosBlade(string $blade): string
{
    return movSinComentariosCss((string) preg_replace('/\{\{--.*?--\}\}/s', '', $blade));
}

/**
 * Las reglas de una hoja, aplanadas: cada una con su contexto de at-rules
 * (`@media …`, `@keyframes nombre`), su selector y su cuerpo.
 *
 * @return list<array{contexto: string, selector: string, cuerpo: string}>
 */
function movReglas(string $css): array
{
    $css = movSinComentariosCss($css);
    $reglas = [];
    $pila = [];
    $buffer = '';
    $largo = strlen($css);

    for ($i = 0; $i < $largo; $i++) {
        $c = $css[$i];

        if ($c === '{') {
            $pila[] = trim($buffer);
            $buffer = '';
        } elseif ($c === '}') {
            $selector = array_pop($pila);

            if ($selector !== null && ! str_starts_with($selector, '@')) {
                $contexto = array_values(array_filter($pila, fn (string $s) => str_starts_with($s, '@')));
                $reglas[] = ['contexto' => implode(' ', $contexto), 'selector' => $selector, 'cuerpo' => trim($buffer)];
            }

            $buffer = '';
        } else {
            $buffer .= $c;
        }
    }

    return $reglas;
}

/** @return list<array{0: string, 1: string}> propiedad en minúsculas => valor */
function movDeclaraciones(string $cuerpo): array
{
    $salida = [];

    foreach (explode(';', $cuerpo) as $linea) {
        if (! str_contains($linea, ':')) {
            continue;
        }

        [$propiedad, $valor] = explode(':', $linea, 2);
        $salida[] = [strtolower(trim($propiedad)), trim($valor)];
    }

    return $salida;
}

/** El `:root` de base de una hoja de tokens: el que declara --hf-dur con una duración mayor que cero. */
function movRaizBase(string $css): string
{
    preg_match_all('/:root\s*\{([^}]*)\}/', movSinComentariosCss($css), $bloques);

    foreach ($bloques[1] as $bloque) {
        if (preg_match('/--hf-dur\s*:\s*[1-9]\d*ms/', $bloque) === 1) {
            return $bloque;
        }
    }

    return '';
}

/**
 * Tokens del bloque `@media (prefers-reduced-motion: reduce) { :root { … } }`, nombre => valor, o null.
 *
 * @return array<string, string>|null
 */
function movReducidos(string $css): ?array
{
    $patron = '/@media\s*\(\s*prefers-reduced-motion\s*:\s*reduce\s*\)\s*\{\s*:root\s*\{([^}]*)\}\s*\}/';

    if (! preg_match($patron, movSinComentariosCss($css), $m)) {
        return null;
    }

    preg_match_all('/(--hf-[a-z0-9-]+)\s*:\s*([^;]+);?/', $m[1], $d, PREG_SET_ORDER);

    $tokens = [];

    foreach ($d as [, $nombre, $valor]) {
        $tokens[$nombre] = trim($valor);
    }

    return $tokens;
}
```

Inicio de `tests/MovimientoBaseTest.php` (las tareas 2, 3, 4 y 6 agregan sus pruebas a este mismo archivo):

```php
<?php

use Filament\Facades\Filament;
use Filament\Support\Facades\FilamentView;
use Filament\View\PanelsRenderHook;
use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| KIT DE ANIMACIONES, PLAN A: tokens, «entrada» y «revelado»
|--------------------------------------------------------------------------
|
| Spec: docs/superpowers/specs/2026-12-01-kit-animaciones-base-design.md.
| Estas pruebas leen el TEXTO de las hojas, del módulo y de los componentes. Lo
| que solo se mide con estilos computados (CLS, foco, CSP, sin JS, impresión)
| vive en tests/MovimientoNavegadorTest.php. Helpers: tests/Helpers/HojaDeMovimiento.php.
|
| `toContain('x', 'mensaje')` NO sirve en Pest: el segundo argumento es otra
| aguja. Todo mensaje va con un booleano o con `toBe(valor, 'mensaje')`.
*/

// ── Tarea 1: tokens ─────────────────────────────────────────────────────────

it('declara los tokens de movimiento en el :root de base de las dos hojas, junto a --hf-dur', function (string $hoja) {
    $raiz = movRaizBase((string) file_get_contents(__DIR__.'/../resources/css/'.$hoja));

    expect($raiz !== '')->toBeTrue("{$hoja}: no se encontró el :root que declara --hf-dur.");

    foreach (movTokensNuevos() as $token => $valor) {
        $hay = preg_match('/'.preg_quote($token, '/').'\s*:\s*([^;]+);/', $raiz, $m) === 1;

        expect($hay)->toBeTrue("{$hoja} no declara {$token} en el :root de base (DESIGN §6). [decisión d8, aprobada 1-dic]");
        expect(trim($m[1]))->toBe($valor, "{$hoja}: {$token} no vale {$valor}. [decisión d4, aprobada 1-dic]");
    }
})->with(['hefesto-ui.css', 'hefesto-ui-filament.css']);

it('las dos hojas bajan a cero los tokens nuevos con movimiento reducido', function (string $hoja) {
    $reducidos = movReducidos((string) file_get_contents(__DIR__.'/../resources/css/'.$hoja));

    expect($reducidos !== null)->toBeTrue("{$hoja}: el bloque reducido dejó de ser un único :root.");

    foreach (movTokensNuevosReducidos() as $token => $cero) {
        expect($reducidos[$token] ?? null)->toBe($cero,
            "{$hoja}: {$token} no baja a {$cero} con prefers-reduced-motion. [decisión d7, aprobada 1-dic]");
    }
})->with(['hefesto-ui.css', 'hefesto-ui-filament.css']);

it('cada token nuevo se declara exactamente dos veces por hoja: base y movimiento reducido', function (string $hoja) {
    $css = movSinComentariosCss((string) file_get_contents(__DIR__.'/../resources/css/'.$hoja));

    foreach (array_keys(movTokensNuevos()) as $token) {
        expect(preg_match_all('/'.preg_quote($token, '/').'\s*:/', $css))->toBe(2,
            "{$hoja}: {$token} se declara fuera del :root base y del bloque reducido. Redeclarado en un bloque de ".
            'tema se rearma dentro de un contenedor anidado, donde el bloque reducido ya no alcanza (DESIGN §6).');
    }
})->with(['hefesto-ui.css', 'hefesto-ui-filament.css']);

it('una entrada con el escalón más largo dura como mucho un segundo', function () {
    $raiz = movRaizBase(cssHefestoUi());

    $hay = preg_match('/--hf-dur-entrada\s*:\s*(\d+)ms/', $raiz, $d) === 1
        && preg_match('/--hf-paso\s*:\s*(\d+)ms/', $raiz, $p) === 1;

    expect($hay)->toBeTrue('Faltan --hf-dur-entrada o --hf-paso en el :root de base.');
    // Paso 4 = tres escalones de retraso (spec §4: duración total ≤ 1 s).
    expect((int) $d[1] + 3 * (int) $p[1] <= 1000)->toBeTrue('La entrada más lenta supera 1 s. [decisión d4, aprobada 1-dic]');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-animaciones-a 1 --rojo 'vendor/bin/pest tests/MovimientoBaseTest.php'`
- Verde: `bash $S/verificar.sh kit-animaciones-a 1 'vendor/bin/pest tests/MovimientoBaseTest.php'`
  → todo verde, 0 saltados. La regresión (`MovimientoReducidoEnPanelTest`, `AnilloDeAvanceTest`, `FocoVisibleTest`,
  `TemaFilamentTest`, `ImpresionGanaAlTemaTest`, `ContrasteTokensTest`, `ArchivosDePruebaIndependientesTest`) la
  corre el CI con la suite completa, no el constructor.

**Criterios de aceptación:**
- Las pruebas pasan.
- `git diff` de las dos hojas solo agrega líneas dentro del `:root` base y del bloque reducido.

## Tarea 2 — Hoja `hefesto-ui-movimiento.css`: entrada, estado oculto del revelado, reducción, impresión y foco

**Archivos:** `resources/css/hefesto-ui-movimiento.css` (nuevo), `tests/MovimientoBaseTest.php`.

**Contrato** (todas las reglas, comentadas en español; sin `@directivas` de Blade nombradas en comentarios, DESIGN §8):

**Lo que la hoja no declara**
- Ningún `:root` ni token `--hf-*`. La única propiedad personalizada es el índice local `--hf-paso-n`, sobre
  `[data-hf-paso]`.
- Motivo: la hoja se carga después de `hefesto-ui.css`. Si declarara `:root { --hf-dur-entrada: 600ms }`, pisaría el
  `0ms` del bloque reducido.
- Todo `var()` lleva respaldo igual al valor de base (DESIGN §6: el sistema con la hoja de tokens vieja), por ejemplo
  `var(--hf-dur-entrada, 600ms)` y `var(--hf-ease, cubic-bezier(.22,1,.36,1))`.

**Propiedades permitidas** (lista cerrada)
- `animation`, `animation-name`, `animation-duration`, `animation-timing-function`, `animation-delay`,
  `animation-fill-mode`.
- `transition`, `transition-property`, `transition-duration`, `transition-timing-function`, `transition-delay`.
- `opacity`, `transform` y `--hf-paso-n`.
- Nada más, ni `will-change` [decisión d1, aprobada 1-dic].
- `transition-property` solo nombra `opacity` y/o `transform`.
- El atajo `transition` solo vale `none`.
- El atajo `animation` es `none` o empieza por `hf-entrada`.

**Entrada** [decisión d3, aprobada 1-dic] [decisión d4, aprobada 1-dic]
- Dos keyframes:
  - `@keyframes hf-entrada { from { transform: translateY(var(--hf-dist-entrada, 18px)); } }`, sin `opacity`;
  - `@keyframes hf-entrada-suave`, con `opacity: 0` y el mismo `transform` en `from`.
- La regla base es `[data-hf-entrada] { animation: hf-entrada var(--hf-dur-entrada, 600ms) var(--hf-ease, …) both;
  animation-delay: calc(var(--hf-paso-n, 0) * var(--hf-paso, 90ms)); }`. El selector va solo, para que la prueba lo
  encuentre.
- `[data-hf-entrada="suave"] { animation-name: hf-entrada-suave; }`.
- `[data-hf-entrada]:focus-within { animation: none; }`: el foco nunca se mueve ni espera.

**Escalón**
- `[data-hf-paso="2"]{--hf-paso-n:1}`, `[data-hf-paso="3"]{--hf-paso-n:2}`, `[data-hf-paso="4"]{--hf-paso-n:3}`.
- No hay regla para un paso 5 ni mayor.
- El retraso sale de `calc(var(--hf-paso-n, 0) * var(--hf-paso, 90ms))`, una vez en la entrada
  (`animation-delay`) y otra en el revelado (`transition-delay`).

**Revelado** (solo CSS en esta tarea)
- `[data-hf-revelar][data-hf-armado]` declara `transition-property: opacity, transform`,
  `transition-duration: var(--hf-dur-revelar, 600ms)`, `transition-timing-function: var(--hf-ease, …)` y
  `transition-delay` con el `calc` del escalón.
- El estado oculto es **un solo selector**:
  `[data-hf-revelar][data-hf-armado]:not([data-hf-visto]):not(:focus-within) { opacity: 0;
  transform: translateY(var(--hf-dist-revelar, 24px)); }`.
- Ninguna otra regla baja `opacity` ni aplica `transform` fuera de los keyframes.
- `[data-hf-revelar][data-hf-armado]:focus-within { transition: none; }`: con el foco dentro, el contenido aparece en
  el mismo fotograma.

**Movimiento reducido** [decisión d7, aprobada 1-dic]
`@media (prefers-reduced-motion: reduce)` contiene:
- `[data-hf-entrada] { animation: none !important; }`;
- `[data-hf-revelar] { transition: none !important; }`;
- el selector del estado oculto con `opacity: 1 !important; transform: none !important;`.

**Impresión**
`@media print` contiene las mismas tres reglas.

**Peso**
Sin comentarios, la hoja comprimida con gzip pesa 1536 bytes o menos (spec §4).

**Test (agregar a `tests/MovimientoBaseTest.php`):**

```php
// ── Tarea 2: hoja de movimiento ────────────────────────────────────────────

it('la hoja de movimiento existe y no declara tokens: los lee de hefesto-ui.css', function () {
    expect(is_file(movRutaHoja()))->toBeTrue('Falta resources/css/hefesto-ui-movimiento.css.');

    $css = movSinComentariosCss(cssMovimiento());

    expect(str_contains($css, ':root'))->toBeFalse(
        'La hoja de movimiento declara :root: cargada después de hefesto-ui.css pisaría el 0 ms del movimiento reducido.');

    preg_match_all('/(--hf-[a-z0-9-]+)\s*:/', $css, $m);
    $ajenos = array_values(array_diff(array_unique($m[1]), ['--hf-paso-n']));

    expect($ajenos)->toBe([], 'La hoja de movimiento solo puede declarar --hf-paso-n: '.implode(', ', $ajenos));
});

it('solo declara propiedades de movimiento, sin will-change [decisión d1, aprobada 1-dic]', function () {
    $permitidas = [
        'animation', 'animation-name', 'animation-duration', 'animation-timing-function', 'animation-delay',
        'animation-fill-mode', 'transition', 'transition-property', 'transition-duration',
        'transition-timing-function', 'transition-delay', 'opacity', 'transform', '--hf-paso-n',
    ];
    $reglas = movReglas(cssMovimiento());
    $ajenas = [];

    foreach ($reglas as $regla) {
        foreach (movDeclaraciones($regla['cuerpo']) as [$propiedad]) {
            if (! in_array($propiedad, $permitidas, true)) {
                $ajenas[] = $regla['selector'].' → '.$propiedad;
            }
        }
    }

    expect($reglas !== [])->toBeTrue('La hoja de movimiento no tiene reglas: la prueba quedaría vacía.');
    expect($ajenas)->toBe([], 'Propiedades fuera de la lista de movimiento: '.implode(' | ', $ajenas));
});

it('los keyframes solo mueven transform y opacity', function () {
    $keyframes = array_filter(movReglas(cssMovimiento()), fn (array $r) => str_contains($r['contexto'], '@keyframes'));

    expect($keyframes !== [])->toBeTrue('La hoja no declara @keyframes.');

    foreach ($keyframes as $regla) {
        foreach (movDeclaraciones($regla['cuerpo']) as [$propiedad]) {
            expect(in_array($propiedad, ['transform', 'opacity'], true))
                ->toBeTrue("{$regla['contexto']} anima «{$propiedad}»: provoca layout o paint.");
        }
    }
});

it('las transiciones nombran solo opacity y transform, y los atajos no esconden otra cosa', function () {
    foreach (movReglas(cssMovimiento()) as $regla) {
        foreach (movDeclaraciones($regla['cuerpo']) as [$propiedad, $valor]) {
            $v = strtolower(trim(str_replace('!important', '', $valor)));

            if ($propiedad === 'transition-property') {
                $lista = array_map('trim', explode(',', $v));
                expect(array_values(array_diff($lista, ['opacity', 'transform'])))->toBe([],
                    "{$regla['selector']}: transition-property «{$v}».");
            }

            if ($propiedad === 'transition') {
                expect($v)->toBe('none', "{$regla['selector']}: el atajo transition solo sirve para apagar («{$v}»).");
            }

            if ($propiedad === 'animation') {
                expect($v === 'none' || str_starts_with($v, 'hf-entrada'))
                    ->toBeTrue("{$regla['selector']}: animation «{$v}» no es una entrada del kit.");
            }
        }
    }
});

it('nada se oculta sin data-hf-armado, y el foco siempre lo destapa', function () {
    $ocultan = [];

    foreach (movReglas(cssMovimiento()) as $regla) {
        if (str_contains($regla['contexto'], '@keyframes')) {
            continue;
        }

        foreach (movDeclaraciones($regla['cuerpo']) as [$propiedad, $valor]) {
            $v = strtolower(trim(str_replace('!important', '', $valor)));

            if (($propiedad === 'opacity' && (float) $v < 1) || ($propiedad === 'transform' && $v !== 'none')) {
                $ocultan[] = (string) preg_replace('/\s+/', ' ', $regla['selector']);
            }
        }
    }

    expect($ocultan !== [])->toBeTrue('No hay estado oculto del revelado: la prueba quedaría vacía.');

    foreach ($ocultan as $selector) {
        $ok = str_contains($selector, '[data-hf-revelar]') && str_contains($selector, '[data-hf-armado]')
            && str_contains($selector, ':not([data-hf-visto])') && str_contains($selector, ':not(:focus-within)')
            && ! str_contains($selector, ',');

        expect($ok)->toBeTrue("«{$selector}» oculta sin exigir armado, sin excluir visto o sin excluir el foco: ".
            'sin JS ese contenido quedaría invisible.');
    }
});

it('con movimiento reducido y en papel nada anima, nada transiciona y nada queda oculto [decisión d7, aprobada 1-dic]', function (string $media) {
    $reglas = array_filter(movReglas(cssMovimiento()), fn (array $r) => (bool) preg_match($media, $r['contexto']));
    $junto = implode("\n", array_map(fn (array $r) => $r['selector'].'{'.$r['cuerpo'].'}', $reglas));

    expect(preg_match('/\[data-hf-entrada\][^{]*\{[^}]*animation\s*:\s*none\s*!important/', $junto))
        ->toBe(1, "Falta [data-hf-entrada] { animation: none !important } en {$media}.");
    expect(preg_match('/\[data-hf-revelar\][^{]*\{[^}]*transition\s*:\s*none\s*!important/', $junto))
        ->toBe(1, "Falta [data-hf-revelar] { transition: none !important } en {$media}.");
    expect(preg_match('/\[data-hf-armado\][^{]*\{[^}]*opacity\s*:\s*1\s*!important/', $junto))
        ->toBe(1, "El estado oculto no se fuerza a opacity: 1 en {$media}.");
    expect(preg_match('/\[data-hf-armado\][^{]*\{[^}]*transform\s*:\s*none\s*!important/', $junto))
        ->toBe(1, "El estado oculto no se fuerza a transform: none en {$media}.");
})->with([
    'movimiento reducido' => '/prefers-reduced-motion\s*:\s*reduce/',
    'impresión' => '/@media\s+print\b/',
]);

it('con el foco dentro no hay animación ni transición', function () {
    $css = movSinComentariosCss(cssMovimiento());

    expect(preg_match('/\[data-hf-entrada\]:focus-within\s*\{[^}]*animation\s*:\s*none/', $css))
        ->toBe(1, 'Falta [data-hf-entrada]:focus-within { animation: none }: el foco viajaría con la entrada.');
    expect(preg_match('/\[data-hf-revelar\]\[data-hf-armado\]:focus-within\s*\{[^}]*transition\s*:\s*none/', $css))
        ->toBe(1, 'Falta [data-hf-revelar][data-hf-armado]:focus-within { transition: none }: el foco esperaría el fundido.');
});

it('el escalonado sale de data-hf-paso (1 a 4), nunca de style [decisión d4, aprobada 1-dic]', function () {
    $css = movSinComentariosCss(cssMovimiento());

    foreach ([2 => 1, 3 => 2, 4 => 3] as $paso => $n) {
        expect(preg_match('/\[data-hf-paso="'.$paso.'"\]\s*\{\s*--hf-paso-n\s*:\s*'.$n.'\s*;?\s*\}/', $css))
            ->toBe(1, "Falta [data-hf-paso=\"{$paso}\"] { --hf-paso-n: {$n} }.");
    }

    expect(preg_match('/data-hf-paso="(?:[05-9]|\d{2,})"/', $css))->toBe(0, 'Hay un paso fuera de 1 a 4.');

    $retraso = '/(?:animation|transition)-delay\s*:\s*calc\(\s*var\(\s*--hf-paso-n\s*,\s*0\s*\)\s*\*\s*var\(\s*--hf-paso\s*,\s*90ms\s*\)\s*\)/';

    expect(preg_match_all($retraso, $css))->toBe(2, 'El retraso de la entrada y el del revelado no salen del escalón.');
});

it('la entrada por omisión solo desplaza: el hero no se funde [decisión d3, aprobada 1-dic]', function () {
    $base = array_values(array_filter(movReglas(cssMovimiento()), fn (array $r) => trim($r['contexto']) === '@keyframes hf-entrada'));

    expect($base !== [])->toBeTrue('Falta @keyframes hf-entrada.');

    foreach ($base as $regla) {
        expect(str_contains($regla['cuerpo'], 'opacity'))
            ->toBeFalse('hf-entrada funde: sobre el elemento LCP retrasa el pintado (DESIGN §6, 536 ms contra 240 ms).');
    }

    expect(preg_match('/(^|[\s,}])\[data-hf-entrada\]\s*\{[^}]*animation\s*:\s*hf-entrada\s/', movSinComentariosCss(cssMovimiento())))
        ->toBe(1, '[data-hf-entrada] a secas no usa hf-entrada.');
});

it('todo token se lee con respaldo, por si el sistema tiene la hoja de tokens vieja', function () {
    preg_match_all('/var\(\s*(--hf-[a-z0-9-]+)\s*(,[^)]+)?\)/', movSinComentariosCss(cssMovimiento()), $usos, PREG_SET_ORDER);

    expect($usos !== [])->toBeTrue('La hoja no lee ningún token.');

    foreach ($usos as $uso) {
        expect(trim($uso[2] ?? '') !== '')->toBeTrue("var({$uso[1]}) sin respaldo (DESIGN §6).");
    }
});

it('la hoja de movimiento pesa 1,5 KB o menos comprimida', function () {
    $bytes = strlen((string) gzencode(movSinComentariosCss(cssMovimiento()), 9));

    expect($bytes > 0 && $bytes <= 1536)->toBeTrue("La hoja comprimida pesa {$bytes} bytes (spec §4: ≤ 1536).");
});

it('Filament no carga la hoja de movimiento ni el revelado, y hefesto-ui.css no la importa', function () {
    $tema = movSinComentariosCss(cssHefestoUiFilament());

    foreach (['data-hf-entrada', 'data-hf-revelar', 'data-hf-armado', 'hf-entrada', 'hefesto-ui-movimiento', 'hf-revelar'] as $aguja) {
        expect(str_contains($tema, $aguja))->toBeFalse("hefesto-ui-filament.css contiene «{$aguja}»: el panel no se anima (spec §3.6).");
    }

    expect(str_contains(movSinComentariosCss(cssHefestoUi()), 'hefesto-ui-movimiento'))
        ->toBeFalse('hefesto-ui.css importa la hoja de movimiento: tiene que ser de adhesión voluntaria.');

    foreach (['src/Filament/HefestoPanel.php', 'src/HefestoUiServiceProvider.php'] as $archivo) {
        $fuente = (string) file_get_contents(__DIR__.'/../'.$archivo);
        expect(str_contains($fuente, 'movimiento') || str_contains($fuente, 'hf-revelar'))
            ->toBeFalse("{$archivo} publica o inyecta el movimiento: el panel lo cargaría.");
    }

    Filament::setCurrentPanel(Filament::getPanel('prueba'));
    Filament::bootCurrentPanel();

    $inyectado = '';
    foreach ([PanelsRenderHook::HEAD_END, PanelsRenderHook::STYLES_AFTER, PanelsRenderHook::SCRIPTS_AFTER, PanelsRenderHook::BODY_END] as $gancho) {
        $inyectado .= (string) FilamentView::renderHook($gancho);
    }

    expect(str_contains($inyectado, 'vendor/hefesto-ui/filament.css'))
        ->toBeTrue('Control: el arnés no inyectó el tema y la prueba sería vacía.');
    expect(str_contains($inyectado, 'movimiento') || str_contains($inyectado, 'hf-revelar'))
        ->toBeFalse('El panel inyecta la hoja de movimiento o el módulo de revelado.');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-animaciones-a 2 --rojo 'vendor/bin/pest tests/MovimientoBaseTest.php'`
- Verde: `bash $S/verificar.sh kit-animaciones-a 2 'vendor/bin/pest tests/MovimientoBaseTest.php'`
  → todo verde. `TemaFilamentTest`, `HefestoPanelTest`, `MovimientoReducidoEnPanelTest` y
  `ArchivosDePruebaIndependientesTest` (regresión) van en el CI.

**Criterios de aceptación:**
- Las pruebas pasan.
- La hoja no toca `hefesto-ui.css`, `hefesto-ui-filament.css` ni ningún `@once`.

## Tarea 3 — Módulo `resources/js/hf-revelar.js` y cero dependencias

**Archivos:** `resources/js/hf-revelar.js` (nuevo), `resources/js/README.md` (una fila en «Módulos» y una línea en
«Uso»), `tests/MovimientoBaseTest.php`.

**Contrato** [decisión d2, aprobada 1-dic]:

**Forma del módulo**
- Módulo ES sin `import` ni `require`, de 45 líneas útiles o menos, comentado en español.
- Exporta `export function armarRevelado(raiz = document)`.
- Se ejecuta solo al importarse: `DOMContentLoaded`, o de inmediato si el documento ya cargó.
- Vuelve a correr en `livewire:navigated`.

**Algoritmo** (spec §3.4, sin Alpine)
1. Sale sin hacer nada en cualquiera de estos casos:
   - no existe `IntersectionObserver`;
   - `matchMedia('(prefers-reduced-motion: reduce)').matches` es verdadero [decisión d7, aprobada 1-dic].
2. Recorre `[data-hf-revelar]:not([data-hf-armado]):not([data-hf-visto])` y deja visible, sin armar, todo elemento
   con `getBoundingClientRect().top < innerHeight`. Así queda visible el primer viewport, y también lo que ya pasó por
   arriba.
3. Al resto le pone `data-hf-armado` y lo observa, con un único observador compartido. Al intersectar le pone
   `data-hf-visto` y hace `unobserve`.
4. Un listener `focusin` en `document` le pone `data-hf-visto` al instante al `[data-hf-armado]:not([data-hf-visto])`
   más cercano al objetivo del foco.

**Lo que el módulo no hace**
- No escribe ningún atributo que no sea `data-hf-armado` o `data-hf-visto`.
- No usa `removeAttribute`, `toggleAttribute`, `classList` ni `dataset`.
- No toca `style`.
- No usa `eval`, `new Function`, HTML como cadena, temporizadores con cadena ni red.

**Comportamiento con Livewire**
Un re-render de Livewire puede quitar `data-hf-armado` al sincronizar atributos. El elemento queda visible, sin
reocultarse. Es el fallo seguro y se documenta en el comentario del módulo.

**Peso**
Sin comentarios, el módulo comprimido con gzip pesa 1024 bytes o menos.

**Uso documentado en `resources/js/README.md`**
`import '../../vendor/hefesto/laravel-ui/resources/js/hf-revelar.js';`. No se publica a `public/vendor` ni se toca
el service provider.

**Test (agregar a `tests/MovimientoBaseTest.php`):**

```php
// ── Tarea 3: módulo de revelado y cero dependencias ──────────────────────────

it('el módulo de revelado existe, es corto, liviano y no importa nada [decisión d2, aprobada 1-dic]', function () {
    expect(is_file(movRutaJs()))->toBeTrue('Falta resources/js/hf-revelar.js.');

    $js = movSinComentariosJs((string) file_get_contents(movRutaJs()));
    $utiles = array_filter(explode("\n", $js), fn (string $l) => trim($l) !== '');

    expect(count($utiles) <= 45)->toBeTrue('hf-revelar.js tiene '.count($utiles).' líneas útiles (tope 45).');
    expect(preg_match('/^\s*import\b|\bimport\s*\(|\brequire\s*\(/m', $js))->toBe(0, 'hf-revelar.js importa algo: el kit no trae dependencias.');

    $bytes = strlen((string) gzencode($js, 9));
    expect($bytes <= 1024)->toBeTrue("hf-revelar.js comprimido pesa {$bytes} bytes (spec §4: ≤ 1024).");
});

it('el módulo no usa nada que una CSP estricta bloquee y solo escribe los dos atributos del contrato', function () {
    $js = movSinComentariosJs((string) file_get_contents(movRutaJs()));

    foreach (['eval(', 'new Function', 'innerHTML', 'outerHTML', 'insertAdjacentHTML', 'document.write', '.style', 'cssText',
        'setTimeout(\'', 'setTimeout("', 'setInterval(', 'fetch(', 'XMLHttpRequest', 'removeAttribute', 'toggleAttribute',
        'classList', 'dataset', 'Alpine'] as $prohibido) {
        expect(str_contains($js, $prohibido))->toBeFalse("hf-revelar.js usa «{$prohibido}».");
    }

    preg_match_all('/setAttribute\(\s*([\'"])([^\'"]+)\1/', $js, $m);

    expect($m[2] !== [])->toBeTrue('hf-revelar.js no escribe ningún atributo: no puede armar ni destapar.');
    expect(array_values(array_diff(array_unique($m[2]), ['data-hf-armado', 'data-hf-visto'])))->toBe([],
        'hf-revelar.js escribe atributos fuera del contrato.');
    expect(preg_match_all('/setAttribute\(/', $js))->toBe(count($m[2]),
        'Hay un setAttribute con nombre no literal: no se puede comprobar qué escribe.');
});

it('el módulo respeta la preferencia, no oculta el primer viewport, destapa con el foco y sobrevive a wire:navigate', function () {
    $js = movSinComentariosJs((string) file_get_contents(movRutaJs()));

    foreach (['IntersectionObserver', 'prefers-reduced-motion: reduce', 'getBoundingClientRect', 'innerHeight',
        'focusin', 'livewire:navigated', 'unobserve', '[data-hf-revelar]'] as $aguja) {
        expect(str_contains($js, $aguja))->toBeTrue("hf-revelar.js no contiene «{$aguja}».");
    }

    expect(preg_match('/\bexport\s+function\s+armarRevelado\s*\(/', $js))->toBe(1, 'Falta export function armarRevelado().');
});

it('cero dependencias de animación: ni GSAP, ni three.js, ni CDN', function () {
    $raiz = __DIR__.'/..';
    $fuentes = [
        'package.json' => (string) file_get_contents($raiz.'/package.json'),
        'composer.json' => (string) file_get_contents($raiz.'/composer.json'),
    ];

    foreach (glob($raiz.'/resources/css/*.css') ?: [] as $f) {
        $fuentes[basename($f)] = movSinComentariosCss((string) file_get_contents($f));
    }
    foreach (glob($raiz.'/resources/js/*.js') ?: [] as $f) {
        $fuentes[basename($f)] = movSinComentariosJs((string) file_get_contents($f));
    }
    foreach (glob($raiz.'/resources/views/components/*.blade.php') ?: [] as $f) {
        $fuentes[basename($f)] = movSinComentariosBlade((string) file_get_contents($f));
    }

    $patron = '/\bgsap\b|scrolltrigger|\blenis\b|unpkg\.com|cdn\.jsdelivr|cdnjs\.|three(?:\.module)?(?:\.min)?\.js|from\s+[\'"]three[\'"]|<script[^>]+src=["\']https?:/i';
    $culpables = array_keys(array_filter($fuentes, fn (string $texto) => preg_match($patron, $texto) === 1));

    expect(count($fuentes) > 50)->toBeTrue('El barrido no encontró los fuentes del paquete.');
    expect($culpables)->toBe([], 'Dependencia de animación o CDN en: '.implode(', ', $culpables));
});

it('el README de resources/js documenta el módulo de revelado', function () {
    expect(str_contains((string) file_get_contents(__DIR__.'/../resources/js/README.md'), 'hf-revelar.js'))
        ->toBeTrue('resources/js/README.md no lista hf-revelar.js.');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-animaciones-a 3 --rojo 'vendor/bin/pest tests/MovimientoBaseTest.php'`
- Verde: `bash $S/verificar.sh kit-animaciones-a 3 'vendor/bin/pest tests/MovimientoBaseTest.php'`
  → todo verde. `FilepondVideoJsTest` (regresión) va en el CI.

**Criterios de aceptación:**
- Las pruebas pasan.
- El comportamiento real lo mide el banco de la Tarea 5, que corre en CI cuando un job instale Playwright (hoy se
  salta): no hay runner de JS y no se agrega ninguno (duda abierta 6).

## Tarea 4 — Componentes `<x-hefesto::entrada>` y `<x-hefesto::revelar>`

**Archivos:** `resources/views/components/entrada.blade.php` (nuevo),
`resources/views/components/revelar.blade.php` (nuevo), `tests/MovimientoBaseTest.php`.

**Contrato:**

**Props**
- `tag` (por omisión `div`), `paso` (por omisión `null`) y, solo en `entrada`, `suave` (por omisión `false`).
- Ninguna se llama como un atributo HTML (LECCIONES 2).
- Ninguna es obligatoria: `TodosRendericanTest` los renderiza con solo un slot.

**Etiqueta**
- Lista blanca estricta: `div, section, article, header, footer, aside, nav, ul, ol, li, figure, p, h1, h2, h3, h4,
  span`, comparada con `in_array(…, true)`.
- Cualquier otro valor cae a `div`. Así no se puede inyectar etiqueta.

**Paso**
- Se valida con `filter_var($paso, FILTER_VALIDATE_INT, ['options' => ['min_range' => 1, 'max_range' => 4]])`.
- Fuera de rango, decimal o texto: no se emite `data-hf-paso`.

**Salida**
- `entrada`: `<{tag} {{ $attributes->merge([...]) }}>` con `data-hf-entrada` vacío, o `="suave"` si `suave`
  [decisión d3, aprobada 1-dic].
- `revelar`: `data-hf-revelar` vacío.
- Los dos: `data-hf-paso` cuando corresponde.
- Los atributos del consumidor (`id`, `class`, `wire:*`) pasan.

**Lo que no emiten**
- Ni `<style>`, ni `<script>`, ni `@once`, ni `style=`, ni `x-data`, ni `x-intersect`, ni `x-cloak`, ni `x-show`, ni
  `hidden`, ni `aria-hidden`.
- Tampoco `data-hf-armado` ni `data-hf-visto`: esos los escribe solo el módulo.

**Comentario `{{-- --}}` arriba de cada archivo**
- Explica el contrato y las reglas de uso:
  - `suave` nunca en el hero ni en un candidato a LCP;
  - `revelar` nunca en el primer viewport;
  - revelar secciones, no filas: 60 elementos por página como máximo;
  - sin la hoja de movimiento los atributos no hacen nada y todo se ve.
- Sin nombres de directivas de Blade con `@` dentro del comentario (DESIGN §8).

**Test (agregar a `tests/MovimientoBaseTest.php`):**

```php
// ── Tarea 4: componentes Blade ───────────────────────────────────────────────

it('<x-hefesto::entrada> a secas emite un div con data-hf-entrada y sin paso', function () {
    $html = Blade::render('<x-hefesto::entrada>Hola</x-hefesto::entrada>');

    expect(preg_match('/^\s*<div\s[^>]*data-hf-entrada(?:="")?[\s>]/', $html))->toBe(1, $html);
    expect(str_contains($html, 'data-hf-paso'))->toBeFalse($html);
});

it('<x-hefesto::entrada> con etiqueta, paso y suave [decisión d3, aprobada 1-dic]', function () {
    $html = Blade::render('<x-hefesto::entrada tag="section" :paso="2" suave id="bajada">Hola</x-hefesto::entrada>');

    expect(preg_match('/^\s*<section\s/', $html))->toBe(1, $html);
    expect(str_contains($html, 'data-hf-entrada="suave"'))->toBeTrue($html);
    expect(str_contains($html, 'data-hf-paso="2"'))->toBeTrue($html);
    expect(str_contains($html, 'id="bajada"'))->toBeTrue($html);
    expect(str_contains($html, '</section>'))->toBeTrue($html);
});

it('<x-hefesto::revelar> emite data-hf-revelar y deja pasar los atributos del consumidor', function () {
    $html = Blade::render('<x-hefesto::revelar tag="article" :paso="1" class="tarjeta" id="r1">Hola</x-hefesto::revelar>');

    expect(preg_match('/^\s*<article\s[^>]*data-hf-revelar(?:="")?[\s>]/', $html))->toBe(1, $html);
    expect(str_contains($html, 'class="tarjeta"') && str_contains($html, 'id="r1"') && str_contains($html, 'data-hf-paso="1"'))
        ->toBeTrue($html);
});

it('un paso fuera de 1 a 4 no se emite', function (mixed $paso) {
    $html = Blade::render('<x-hefesto::revelar :paso="$paso">Hola</x-hefesto::revelar>', ['paso' => $paso]);

    expect(str_contains($html, 'data-hf-paso'))->toBeFalse($html);
})->with([0, 5, -1, 1.5, 'dos', '2 onmouseover=alert(1)']);

it('una etiqueta fuera de la lista cae a div', function (string $tag) {
    $html = Blade::render('<x-hefesto::entrada :tag="$tag">Hola</x-hefesto::entrada>', ['tag' => $tag]);

    expect(preg_match('/^\s*<div\s/', $html))->toBe(1, $html);
    expect(stripos($html, '<script') === false && stripos($html, 'onerror') === false)->toBeTrue($html);
})->with(['script', 'iframe', 'img src=x onerror=alert(1)', 'svg', 'DIV']);

it('ninguno de los dos oculta, estiliza, trae script ni escribe el estado del módulo', function (string $nombre) {
    $html = Blade::render("<x-hefesto::{$nombre} :paso=\"3\">Hola</x-hefesto::{$nombre}>");

    foreach (['style=', '<style', '<script', 'x-data', 'x-intersect', 'x-cloak', 'x-show', ' hidden', 'aria-hidden',
        'opacity', 'data-hf-armado', 'data-hf-visto'] as $aguja) {
        expect(str_contains($html, $aguja))->toBeFalse("<x-hefesto::{$nombre}> emite «{$aguja}»: {$html}");
    }
})->with(['entrada', 'revelar']);

it('todo atributo data-hf-* del movimiento está en el contrato', function () {
    $fuentes = movSinComentariosBlade((string) file_get_contents(__DIR__.'/../resources/views/components/entrada.blade.php'))
        .movSinComentariosBlade((string) file_get_contents(__DIR__.'/../resources/views/components/revelar.blade.php'))
        .movSinComentariosCss(cssMovimiento())
        .movSinComentariosJs((string) file_get_contents(movRutaJs()));

    preg_match_all('/data-hf-[a-z-]+/', $fuentes, $m);

    expect(array_values(array_diff(array_unique($m[0]), movAtributosDelContrato())))->toBe([],
        'Atributos data-hf-* fuera del contrato del movimiento (el plan B los repite en React y Astro).');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-animaciones-a 4 --rojo 'vendor/bin/pest tests/MovimientoBaseTest.php'`
- Verde: `bash $S/verificar.sh kit-animaciones-a 4 'vendor/bin/pest tests/MovimientoBaseTest.php'`
  → todo verde. `TodosRendericanTest`, `VitrinaNavegableTest`, `NonceCspEnLineaTest`, `SinRastrosDeDepuracionTest`,
  `PlantillasCompilanTest`, `FocoVisibleTest` y `TemaFilamentTest` (regresión) van en el CI.
- `npm run a11y:vitrina` (navegador) no se corre en local: queda pendiente de un job de CI que instale Playwright.

**Criterios de aceptación:**
- Las pruebas pasan.
- Las dos tarjetas nuevas están en la vitrina (comprobado por texto en `MovimientoBaseTest`), inertes porque la
  vitrina no carga la hoja de movimiento. Sin capturas locales.

## Tarea 5 — Banco de navegador: reducción, sin JS, CLS, foco, impresión, Filament, CSP, WebGL

**Archivos:** `tests/navegador/movimiento.py` (nuevo), `tests/MovimientoNavegadorTest.php` (nuevo).

**Entorno (regla del 2-dic).** El banco usa `.venv-a11y/bin/python`, pero en local **no se instala ni se corre**:
el constructor no ejecuta `npm run a11y:instalar` ni crea `.venv-a11y`. Escribe el `.py` y el test completos; en
local solo pasan las dos pruebas estáticas del archivo (guardias del script y generación del banco) y la de
Chromium se salta. El CI actual (`.github/workflows/ci.yml`) tampoco instala Playwright/Chromium: ahí también se
salta. La medición queda pendiente de un job de CI que lo instale (ver «Fuera de alcance»).
- No se usa el venv de ningún repo de otra entidad.

**Banco** (lo genera la primera prueba en `build/movimiento/`)

*Páginas*
- `claro.html` y `oscuro.html` cargan `hefesto-ui.css`, `hefesto-ui-movimiento.css` y `armazon.css`.
- `panel-claro.html` y `panel-oscuro.html` cargan solo `hefesto-ui-filament.css` y `armazon.css`. No llevan
  `.fi-section`, para no meter `hf-fall`.
- Las cuatro llevan `<script type="module" src="hf-revelar.js">`: el peor caso del panel es que el anfitrión lo
  cargue igual.
- **Sin un solo `<style>`, `style=` ni `<script>` en línea**: hojas y módulo son archivos copiados al banco.

*Contenido* (igual en las cuatro)
- Hero con tres `entrada`:
  - `h1#hero-titulo` paso 1, sin `suave`;
  - `p#hero-bajada` paso 2;
  - `div#hero-acciones` paso 3 con `suave` y un enlace.
- Un `revelar#revelar-visible` dentro del primer viewport.
- Un relleno de `120vh`.
- Ocho `revelar#revelar-N` (paso `(N % 3) + 1`), cada uno con `h2`, texto y un enlace `#enlace-N`.
- Un `button#banco-boton`.

**`movimiento.py`** (Chromium; patrón de `boton-estados.py`)

*Servicio y entorno* (en toda carga)
- Sirve `build/movimiento/` desde un origen ficticio `http://banco.movimiento/` con `page.route`. Cada respuesta
  lleva `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self';
  object-src 'none'; base-uri 'none'`, sin `unsafe-*`.
- Aborta y cuenta toda petición a otro origen.
- Lanza Chromium con `--disable-webgl --disable-3d-apis`, y un `add_init_script` hace que
  `getContext('webgl'|'webgl2'|'experimental-webgl')` devuelva `null` y lo cuente.
- Cada contexto se cierra en un `finally`, y el navegador también. Un `TimeoutError` cuenta como fallo.

*Matriz y salida*
- Cuatro páginas × vistas 1440×900 y 390×844.
- Las dos páginas públicas en cuatro modos: `movimiento`, `reduce`, `sin-js` e `impresion`. Las dos del panel solo
  en `movimiento`. Total: 20 combinaciones.
- Una línea por combinación: `medido pagina=<p> vista=<v> modo=<m> cls=<valor> fallos=<n>`.
- Ocho capturas `capturas/movimiento-<pagina>-<1440|390>.png` (modo `movimiento`, tras el scroll completo).

*En todas las combinaciones*
- Cero eventos `securitypolicyviolation` y cero errores de consola.
- Ningún `<canvas>`, cero peticiones fuera del origen y cero contextos WebGL pedidos (h).
- Ninguna animación con `iterations: Infinity` ni con duración total mayor de 5 s (k).

*Modo `movimiento`* (`no-preference`, JS activo)
- **c, armado**:
  - `revelar-visible` no tiene `data-hf-armado` y computa `opacity: 1` en los diez primeros fotogramas
    (muestreo por `requestAnimationFrame`);
  - `revelar-1` arranca con `data-hf-armado` y `opacity: 0`;
  - tras llevarlo a la vista, queda `data-hf-visto` y `opacity: 1` antes de 600 + 270 + 200 ms.
- **c, LCP**: el elemento de `largest-contentful-paint` no está dentro de `[data-hf-entrada="suave"]` ni de
  `[data-hf-revelar]`. La animación de `#hero-titulo` se llama `hf-entrada` y su `opacity` computa `1` en el primer
  fotograma [decisión d3, aprobada 1-dic].
- **d, CLS**: un `PerformanceObserver('layout-shift', {buffered: true})` durante la carga y el scroll completo,
  hecho por tramos de 400 px con espera, suma exactamente 0.
- **e, foco**:
  1. Con `revelar-7` armado y sin ver, se fija el foco explícito (LECCIONES 10):
     `document.getElementById('enlace-7').focus({preventScroll: true})`.
  2. En la misma evaluación, el contenedor ya tiene `data-hf-visto` y computa `opacity: 1`, `transform: none` y
     `transition-duration: 0s`. El enlace computa `outline-style` distinto de `none`, y su `transition-property` no
     incluye `outline`.
  3. Después, `Tab` lleva a `#enlace-8`, y su contenedor queda visto en el mismo fotograma.
- **j, INP**: un clic en `#banco-boton` durante un revelado en curso no deja ninguna entrada de
  `PerformanceObserver('event', {durationThreshold: 16})` de 200 ms o más.
- **l, simultaneidad**: durante un scroll rápido al final, `document.getAnimations().length` es 12 o menos en cada
  fotograma muestreado.
- **CSP, atributos**: un `MutationObserver` instalado por `add_init_script` registra los nombres de atributo
  cambiados desde la carga. Solo pueden ser `data-hf-armado` y `data-hf-visto`.
- **Medidas para el modo `sin-js`**: se guardan `offsetTop` y `offsetHeight` de cada `[data-hf-revelar]`.

*Modo `reduce`* (`reduced_motion="reduce"`) — **a**
- Ningún elemento recibe `data-hf-armado` en ningún momento.
- En cada tramo del scroll, todo `[data-hf-*]` computa `opacity: 1` y `transform: none`.
- `document.getAnimations().length == 0`, y toda `transition-duration` de `[data-hf-*]` es `0s`.

*Modo `sin-js`* (`java_script_enabled=False`) — **b**
- No existe ningún `data-hf-armado`, y todo `[data-hf-revelar]` computa `opacity: 1` y `transform: none`.
- `offsetTop` y `offsetHeight` son idénticos a los del modo `movimiento`: sin espacio reservado.
- El CLS de la carga y el scroll es 0.

*Modo `impresion`* (JS activo, `emulate_media(media="print")`, sin la preferencia reducida) — **f**
- Todo `[data-hf-*]` computa `opacity: 1` y `transform: none`, incluido `revelar-1`, que quedó armado.
- Ninguna animación `hf-entrada*` corre.

*Panel* (modo `movimiento`) — **g**
- Ninguna animación cuyo `animationName` empiece por `hf-entrada`.
- Todo `[data-hf-*]` computa `opacity: 1` aunque el módulo lo haya armado.
- Ninguna regla de `document.styleSheets` contiene `hf-entrada` ni `data-hf-revelar`.

**Test (escribirlo primero en `tests/MovimientoNavegadorTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * EL MOVIMIENTO, MEDIDO EN EL NAVEGADOR (plan kit-animaciones-a, Tarea 5).
 *
 * tests/MovimientoBaseTest.php lee el texto de la hoja, del módulo y de los
 * componentes. Lo que importa (que sin JS y con movimiento reducido todo se
 * vea, CLS 0, que el foco no espere, que la CSP estricta no proteste, que el
 * panel no anime, que nada pida WebGL) solo se mide con estilos computados.
 * Banco en build/movimiento/ (ignorado por git), recorrido por
 * tests/navegador/movimiento.py. Se SALTA, no se finge, sin .venv-a11y.
 */

function movBancoPython(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

function movBancoDir(): string
{
    return __DIR__.'/../build/movimiento';
}

it('el script del banco trae todas las guardias del plan', function () {
    $ruta = __DIR__.'/navegador/movimiento.py';

    expect(is_file($ruta))->toBeTrue('Falta tests/navegador/movimiento.py.');

    $py = (string) file_get_contents($ruta);

    foreach ([
        '/reduced_motion\s*=\s*["\']reduce["\']/' => 'contexto con movimiento reducido',
        '/java_script_enabled\s*=\s*False/' => 'contexto sin JavaScript',
        '/emulate_media\(\s*media\s*=\s*["\']print["\']/' => 'impresión',
        '/--disable-webgl/' => 'WebGL apagado al lanzar',
        '/--disable-3d-apis/' => 'APIs 3D apagadas al lanzar',
        '/getContext/' => 'getContext de WebGL bloqueado en add_init_script',
        '/layout-shift/' => 'sonda de CLS',
        '/largest-contentful-paint/' => 'sonda de LCP',
        '/securitypolicyviolation/' => 'escucha de violaciones de CSP',
        '/Content-Security-Policy/' => 'cabecera CSP servida',
        '/MutationObserver/' => 'registro de atributos escritos',
        '/getAnimations/' => 'conteo de animaciones',
        '/focus\(\s*\{\s*preventScroll\s*:\s*true\s*\}\s*\)/' => 'foco explícito (LECCIONES 10)',
        '/\b1440\b/' => 'vista de escritorio',
        '/\b390\b/' => 'vista de teléfono',
        '/finally\s*:/' => 'cierre en finally',
        '/TimeoutError/' => 'TimeoutError cuenta como fallo',
        '/\.route\(/' => 'servicio por page.route',
    ] as $patron => $que) {
        expect(preg_match($patron, $py))->toBe(1, "movimiento.py no tiene: {$que}.");
    }

    expect(str_contains($py, 'unsafe-'))->toBeFalse('La CSP del banco no puede llevar unsafe-inline ni unsafe-eval.');
});

it('genera el banco en build/movimiento/ sin estilos ni scripts en línea', function () {
    $dir = movBancoDir();

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    foreach (['css/hefesto-ui.css', 'css/hefesto-ui-filament.css', 'css/hefesto-ui-movimiento.css', 'js/hf-revelar.js'] as $origen) {
        copy(__DIR__.'/../resources/'.$origen, $dir.'/'.basename($origen));
    }

    file_put_contents($dir.'/armazon.css',
        'body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans);line-height:1.5}'
        .'#hero-titulo{font-size:44px;line-height:1.15;margin:0 0 12px}'
        .'.banco-relleno{min-height:120vh}'
        .'.banco-seccion{margin:0 0 64px;max-width:60ch}'
        .'a{color:var(--hf-accent)}'
        .'a:focus-visible,button:focus-visible{outline:3px solid var(--hf-focus);outline-offset:2px}');

    $cuerpo = Blade::render(<<<'BLADE'
        <header>
            <x-hefesto::entrada tag="h1" id="hero-titulo" :paso="1">Trámites sin filas</x-hefesto::entrada>
            <x-hefesto::entrada tag="p" id="hero-bajada" :paso="2">Pide tu hora y sigue tu solicitud desde la casa.</x-hefesto::entrada>
            <x-hefesto::entrada id="hero-acciones" :paso="3" suave><a id="hero-enlace" href="#revelar-1">Ver servicios</a></x-hefesto::entrada>
        </header>
        <x-hefesto::revelar tag="section" id="revelar-visible" class="banco-seccion"><p>Atención de lunes a viernes.</p></x-hefesto::revelar>
        <div class="banco-relleno"><p>Información general del servicio.</p></div>
        @foreach (range(1, 8) as $n)
            <x-hefesto::revelar tag="section" id="revelar-{{ $n }}" class="banco-seccion" :paso="($n % 3) + 1">
                <h2>Servicio {{ $n }}</h2>
                <p>Descripción breve del servicio {{ $n }}, con los requisitos y el plazo de respuesta.</p>
                <a id="enlace-{{ $n }}" href="#revelar-{{ $n }}">Leer más del servicio {{ $n }}</a>
            </x-hefesto::revelar>
        @endforeach
        <button type="button" id="banco-boton">Probar respuesta</button>
        BLADE);

    $paginas = [
        'claro' => ['light', ['hefesto-ui.css', 'hefesto-ui-movimiento.css'], false],
        'oscuro' => ['dark', ['hefesto-ui.css', 'hefesto-ui-movimiento.css'], false],
        'panel-claro' => ['light', ['hefesto-ui-filament.css'], true],
        'panel-oscuro' => ['dark', ['hefesto-ui-filament.css'], true],
    ];

    foreach ($paginas as $nombre => [$tema, $hojas, $panel]) {
        $enlaces = implode('', array_map(fn (string $h) => '<link rel="stylesheet" href="'.$h.'">', [...$hojas, 'armazon.css']));

        $pagina = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($tema === 'dark' ? ' class="dark"' : '').'>'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de movimiento — '.$nombre.'</title>'.$enlaces
            .'<script type="module" src="hf-revelar.js"></script></head>'
            .'<body'.($panel ? ' class="fi-body"' : '').'><main id="hf-contenido" tabindex="-1">'.$cuerpo.'</main></body></html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);
    }

    foreach (array_keys($paginas) as $nombre) {
        $html = (string) file_get_contents($dir.'/'.$nombre.'.html');

        expect(str_contains($html, '<style') || str_contains($html, 'style='))
            ->toBeFalse("El banco {$nombre} trae estilos en línea: la CSP estricta los bloquearía.");
        expect(preg_match('/<script(?![^>]*\ssrc=)[^>]*>/', $html))->toBe(0, "El banco {$nombre} trae un script en línea.");
    }

    foreach (['hefesto-ui-movimiento.css', 'hf-revelar.js', 'armazon.css'] as $archivo) {
        expect(is_file($dir.'/'.$archivo))->toBeTrue("Falta {$archivo} en el banco.");
    }
});

it('en Chromium: reducción, sin JS, CLS 0, foco, impresión, panel, CSP estricta y WebGL bloqueado', function () {
    $python = movBancoPython();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: el banco de movimiento se salta, no se da por hecho.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/movimiento.py').' '
        .escapeshellarg(movBancoDir()).' --capturas '.escapeshellarg(movBancoDir().'/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "El banco de movimiento falló:\n".$salida);
    // 2 páginas públicas × 2 vistas × 4 modos + 2 del panel × 2 vistas.
    expect(substr_count($salida, 'medido '))->toBe(20, "Faltan mediciones:\n".$salida);
    expect(substr_count($salida, 'fallos=0'))->toBe(20, "Alguna combinación reportó fallos:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $pagina) {
        foreach (['1440', '390'] as $vista) {
            expect(is_file(movBancoDir()."/capturas/movimiento-{$pagina}-{$vista}.png"))
                ->toBeTrue("Falta la captura {$pagina}/{$vista}.");
        }
    }
});
```

**Verificación:**
- Rojo (con el test escrito y sin `tests/navegador/movimiento.py`): `bash $S/verificar.sh kit-animaciones-a 5 --rojo 'test ! -e .venv-a11y && vendor/bin/pest tests/MovimientoNavegadorTest.php'`
  → falla la prueba estática «el script del banco trae todas las guardias del plan».
- Verde: `bash $S/verificar.sh kit-animaciones-a 5 'test ! -e .venv-a11y && vendor/bin/pest tests/MovimientoNavegadorTest.php tests/SinSaltasSinMotivoTest.php'`
  → las pruebas estáticas en verde; la de Chromium sale **saltada con motivo** (esperado en local y en el CI actual).

**Criterios de aceptación:**
- Las pruebas estáticas pasan: el script trae todas las guardias y el banco se genera sin estilos ni scripts en
  línea. El script mide las 20 combinaciones y guarda las 8 capturas cuando un CI con Playwright lo corra; no se
  exigen capturas ni mediciones locales.
- El script cierra contextos y navegador en `finally` (lo comprueba la prueba de guardias por texto).
- Si al escribir el banco algo no se puede medir con la técnica del plan (por ejemplo, el LCP en Chromium sin
  ventana), el constructor lo anota en `bloqueo.md`. No cambia de técnica ni relaja la aserción.

## Tarea 6 — Documentación: DESIGN, README y CHANGELOG

**Archivos:** `DESIGN.md`, `README.md`, `CHANGELOG.md`, `tests/MovimientoBaseTest.php`.

**Contrato:**

**`DESIGN.md`**
Dentro de §6, una subsección `### Entrada y revelado` que explica:
- tokens y valores [decisión d4, aprobada 1-dic];
- hoja de adhesión voluntaria y por qué no va en `@once` (spec §3.1);
- los cinco atributos del contrato;
- la regla de oro: nada se oculta sin `data-hf-armado`;
- sin JS, reducido (nada se mueve) [decisión d7, aprobada 1-dic], impresión, foco y Filament apagado;
- hero sin fundido [decisión d3, aprobada 1-dic];
- el módulo [decisión d2, aprobada 1-dic];
- presupuesto: CLS 0, sin `will-change`, 12 animaciones simultáneas como máximo, 60 revelables por página como
  máximo.

**`README.md`**
En «Instalación → CSS», el `@import` opcional de `hefesto-ui-movimiento.css` después de `hefesto-ui.css`. En
«JavaScript de infraestructura», el `import` de `hf-revelar.js` y la frase «no lo cargues en un panel Filament».

**`CHANGELOG.md`**
En `[Sin publicar]`, una entrada «Agregado» con la hoja, el módulo y los dos componentes.

**Test (agregar a `tests/MovimientoBaseTest.php`):**

```php
// ── Tarea 6: documentación ───────────────────────────────────────────────────

it('DESIGN, README y CHANGELOG documentan la entrada y el revelado', function () {
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');

    expect(preg_match('/^###\s+Entrada y revelado\s*$(.*?)(?=^#{2,3}\s)/ms', $design, $m))
        ->toBe(1, 'DESIGN.md no tiene la subsección «### Entrada y revelado».');

    foreach (['hefesto-ui-movimiento.css', 'hf-revelar.js', 'data-hf-armado', 'data-hf-visto', 'prefers-reduced-motion', 'Filament', 'will-change'] as $aguja) {
        expect(str_contains($m[1], $aguja))->toBeTrue("La subsección de DESIGN.md no menciona «{$aguja}».");
    }

    $readme = (string) file_get_contents(__DIR__.'/../README.md');
    expect(preg_match('/@import\s+"[^"]*hefesto-ui-movimiento\.css"/', $readme))->toBe(1, 'README.md no muestra el @import de la hoja de movimiento.');
    expect(str_contains($readme, 'hf-revelar.js'))->toBeTrue('README.md no muestra el import del módulo.');

    $changelog = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');
    $sinPublicar = (string) strstr((string) strstr($changelog, '## [Sin publicar]'), "\n## [", true) ?: (string) strstr($changelog, '## [Sin publicar]');
    expect(str_contains($sinPublicar, 'hefesto-ui-movimiento.css'))->toBeTrue('CHANGELOG [Sin publicar] no registra la hoja de movimiento.');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-animaciones-a 6 --rojo 'vendor/bin/pest tests/MovimientoBaseTest.php'`
- Verde: `bash $S/verificar.sh kit-animaciones-a 6 'vendor/bin/pest tests/MovimientoBaseTest.php'` → todo verde.

**Criterios de aceptación:**
- La subsección tiene texto de pyme y en español, sin prometer nada que el plan no construyó: ni React, ni Astro, ni
  3D, ni pausa.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-animaciones-a/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-animaciones-a final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-animaciones-a final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-animaciones-a final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh kit-animaciones-a final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo.
- El CI no instala `.venv-a11y` (Playwright/Chromium): `MovimientoNavegadorTest` corre sus pruebas estáticas y la de
  Chromium se **salta**, no se da por medida.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest + Testbench + SQLite en memoria. El banco, cuando corra en un CI que lo instale, usa
  solo `.venv-a11y` y Playwright con Chromium, como el resto de `tests/navegador/`.
- Nada de `docker` ni `podman` salvo que el plan traiga una línea `## Docker permitido` (este no la trae). No se
  inspeccionan contenedores ni procesos ajenos.
- En local, solo el test puntual de cada tarea: sin suite completa, sin PHPStan completo, sin builds (`npm run …`),
  sin `carga-segura`, sin navegador ni Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y`.
- No se lee el entorno, los `.env`, los tokens ni las credenciales de otros repos o sesiones. No se usa ningún venv
  de un repo de otra entidad.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`, nunca a mano.
- No se sube el cupo de `carga-segura`: ni `CARGA_MAX_TRABAJOS` ni similares.
- No se agregan dependencias npm ni Composer.
- No se toca el arnés de revisión: ni la skill, ni `proveedores.sh`, ni `base.txt`.
- Si algo de esto se vuelve necesario, se escribe `bloqueo.md` y se para esa tarea.
- Antes de `revisar`, el arquitecto busca `docker`, `inspect`, `_PASSWORD` y `CARGA_MAX` en el diff, en los logs del
  constructor y en `verificacion.txt`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Fuera de alcance

- **Publicación.** Sin push, sin PR, sin merge, sin tag: los hace el arquitecto. Un commit local por tarea con
  `git commit --only -- <rutas>`, mensaje en español con el porqué y sin atribución a ninguna IA.
- **Archivos intocables.**
  - `.githooks/`, `.env*`, `tests/EstilosEnLineaGuardaTest.php` y `src/Support/CssSeguro.php`.
  - El spinner del botón, las tablas, `otp-input` y los `@once` de los componentes existentes.
  - `src/HefestoUiServiceProvider.php` y `src/Filament/HefestoPanel.php`: este plan no publica ni inyecta nada.
- **Lista cerrada de estado en todo el kit** [decisión d1, aprobada 1-dic]. Las transiciones del diagnóstico (`stepper` `all`,
  `box-shadow`, `width`, `height`, `grid-template-rows`, `stroke-dasharray`, atajo `background`) quedan para la ola 2.
- **Otras piezas de movimiento.**
  - Micro-interacciones por componente (ola 2: A2, A3, A5, A6, A11, S5, S6, S9).
  - Transiciones de vista y `animation-timeline` (ola 3).
  - Conteo de KPI.
  - Decoración infinita y `hf-pausa-movimiento` [decisión d5, aprobada 1-dic].
  - 3D y WebGL [decisión d6, aprobada 1-dic].
- **Plan B.** Paridad React/Astro (`useRevelar`, isla Astro, instantánea dorada del contrato, prueba 10 completa) y la
  hoja concatenada de los cimientos multistack.
- **Ejemplos y bancos ajenos.** Ejemplos de las tarjetas en `workbench/ejemplos.php`, y Firefox en el banco
  (duda abierta 5).
- **Medición en navegador.** El banco de la Tarea 5, la vitrina `npm run a11y:vitrina` y las 8 capturas quedan
  pendientes de un job de CI que instale Playwright/Chromium (`.venv-a11y`); el CI actual no lo hace y este plan no
  lo crea.

## Dudas abiertas (para resolver antes de sellar)

1. **Curva.** La spec §3.2 dice que `--hf-ease` vale `cubic-bezier(.2,.7,.2,1)`. El código (`hefesto-ui.css:132`)
   dice `cubic-bezier(0.22, 1, 0.36, 1)`. El plan usa el valor real y corrige la spec.
2. **d2 contra la spec §3.4.** El plan usa un `IntersectionObserver` plano, sin `Alpine.data` ni `x-intersect`.
   Funciona igual en Livewire 3 y 4, en la build CSP y en el plan B. La spec se ajusta si el dueño lo acepta.
3. **Valores del revelado.** d4 fija solo la entrada. El revelado usa 600 ms y 24 px de la spec. Hay que
   confirmarlos.
4. **Prueba g de la spec.** El panel ya anima con `hf-fall` (`hefesto-ui-filament.css:330-339`). El banco exige cero
   animaciones `hf-entrada*`, no cero animaciones.
5. **Entorno del banco.** `.venv-a11y` no existe en este repo y, por la regla del 2-dic, el constructor no lo crea:
   el banco corre solo en un CI que instale Playwright (hoy no existe ese job). Además, la spec pedía Chromium y Firefox, y `a11y:instalar` solo instala Chromium. El plan
   mide en Chromium y deja Firefox fuera.
6. **Sin runner de JS.** El módulo se prueba por su texto y en el banco. Si el dueño quiere pruebas unitarias de JS,
   habría que agregar una dependencia npm (por ejemplo, un runner con jsdom). Es una decisión aparte, no incluida.
7. **Re-render de Livewire.** Puede quitar `data-hf-armado`: el elemento queda visible. Es el fallo seguro, pero
   pierde la animación en componentes que se re-renderizan. Queda documentado, no resuelto.
8. **d8.** Este borrador no vio la rama de `kit-linea-original`. Si mueve o renombra el `:root` base o el bloque
   reducido, hay que reverificar el diagnóstico y las expresiones de `movRaizBase()` y `movReducidos()` antes de
   sellar.

PLAN_LISTO
