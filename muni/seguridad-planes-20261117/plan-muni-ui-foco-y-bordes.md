# Plan: foco visible del botón, límite de casilla y objetivo táctil en el tema Filament (muni-ui 0.23.0)

Repo: `muni-graneros/laravel-muni-ui` (`/home/cesar/Dev/muni/laravel-muni-ui`), base `origin/develop` (`97a9df5`), última etiqueta `v0.22.1`. Slug: `foco-y-bordes`.

Borrador preparado el 2026-11-17. Todo lo que sigue (CSS y tests) se ejecutó en una copia de `origin/develop` fuera del repo: los seis tests nuevos pasan de rojo (4 fallan) a verde, la suite completa queda igual que antes del cambio (ver «Verificación final») y el CSS se midió en Chromium sobre el HTML real de `/admin/login`.

## Diagnóstico

Origen: verificación WCAG 2.2 AA en navegador real sobre `https://dispositivos.municipalidadgraneros.cl/admin/login` (Filament 5.10.1, tema publicado de muni-ui 0.19.0). Se repitió en un banco local con el tema de `origin/develop` (0.22.1).

1. **2.4.7 Foco visible (ALTA) — sigue en `origin/develop`.**
   - `resources/css/muni-ui-filament.css:322`: `.fi-btn.fi-color-primary, .fi-btn-color-primary { box-shadow:0 10px 22px -10px rgba(13,58,68,.55); … }`, **sin capa CSS**.
   - Filament dibuja el foco del botón con un anillo que es `box-shadow` y apaga el contorno: `vendor/filament/support/resources/css/components/button.css:3` (`outline-none`) y `:7` (`focus-visible:ring-2`), compilado dentro de las capas de Tailwind 4. Una regla sin capa le gana a toda capa, así que la sombra decorativa pisa el anillo.
   - Medido con foco de teclado en «Entrar», tema 0.19 y tema 0.22.1, claro y oscuro: `outline: rgb(16,16,16) none 1px`, `box-shadow: rgba(13,58,68,.55) 0 10px 22px -10px` (idéntico al reposo). No hay indicador.
   - El fondo del botón primario es el petróleo del panel: `src/Filament/MuniPanel.php:112` (`Color::hex('#355a63')`), computado `oklch(0.413 0.041 214.86)`.
   - Alcance: todo botón primario de todo panel que use `MuniPanel`. El paquete ya resuelve lo mismo en sus componentes con un `outline` y el token `--muni-focus` (`resources/css/muni-ui-filament.css:80` claro, `:205` oscuro; candado `tests/FocoVisibleTest.php`), pero el tema no lo aplica a `.fi-btn`.

2. **1.4.11 Contraste de UI (ALTA) — la mitad ya está resuelta en `origin/develop`.**
   - Borde de `.fi-input-wrp` a 1,36:1 (`--mg-borde` `#e2ddce`, `resources/css/muni-ui-filament.css:10`): **corregido desde 0.22.0**. Hoy `resources/css/muni-ui-filament.css:340` usa `var(--muni-field-border)` dentro de `@layer components` (`:339`), con `#90815b` en claro (`:42`) y `#52899a` en oscuro (`:181`); candado `tests/BordeDeCampoEnPanelTest.php`. dispositivos lo sigue viendo porque está en `^0.19` (`v0.19.0`, donde la regla era `resources/css/muni-ui-filament.css:292`) y su `public/vendor/muni-ui/filament.css` es copia byte a byte de esa versión. **No hay nada que cambiar en el paquete para el borde del campo.**
   - La casilla `.fi-checkbox-input` (y el radio `.fi-radio-input`): el tema no los toca en ninguna versión. Su límite es de Filament, `ring-1 ring-gray-950/10` y `dark:ring-white/20` (`vendor/filament/support/resources/css/components/input/checkbox.css:2`, `radio.css:2`). Medido: anillo `oklab(0.141 … / 0.1)` sobre blanco = `#e6e6e7`, 1,25:1; en oscuro blanco al 20 % sobre la superficie, 1,64–1,67:1 contra el interior. **Pendiente.**

3. **Objetivo táctil (BAJA).** Medido a 390 px: campo 36 px, botón 36 px, botón de icono del campo (ojo de la contraseña) 28×28. Cumple 2.5.8 de WCAG 2.2 AA (24×24); no llega a los 44×44 que el ecosistema pide para lo que se usa en terreno. El tema no declara ningún `min-height` para `.fi-btn` ni `.fi-input`.

Cómo llega el CSS a los sistemas: **no hay build**. `src/MuniUiServiceProvider.php:40-44` publica `resources/css/muni-ui-filament.css` tal cual en `public/vendor/muni-ui/filament.css` con `vendor:publish --tag=muni-ui-filament`, y `src/Filament/MuniPanel.php:74` lo enlaza. La copia publicada se versiona en cada sistema: subir la versión en `composer.json` no cambia nada hasta republicar con `--force` (`README.md:96-117`).

### Colores elegidos (contraste WCAG calculado)

No se inventa ningún color: se reutilizan los tokens del tema, que ya estaban medidos.

| Uso | Token | Claro | Oscuro |
|---|---|---|---|
| Límite de casilla y radio | `--muni-field-border` | `#90815b`: 3,83 sobre `#ffffff` · 3,52 sobre `--muni-bg` `#f8f5ec` · 3,46 sobre `--muni-surface-2` · 3,24 sobre `--muni-surface-3` `#efece1` (peor caso) | `#52899a`: contra el interior (blanco al 5 %) 4,28 sobre `--muni-bg` · 3,77 sobre `--muni-surface` · 3,95 sobre `--muni-surface-2` · 3,31 sobre `--muni-surface-3` (peor caso) · 3,99 sobre la tarjeta de ingreso `#18181b`; contra la superficie 3,85–4,81 |
| Anillo de foco del botón | `--muni-focus` | `#355a63`: 7,52 sobre `#ffffff` · 6,89 sobre `--muni-bg` · 6,77 sobre `--muni-surface-2` · 6,35 sobre `--muni-surface-3` | `#7ccbe1`: 10,22 sobre `--muni-bg` `#081418` · 9,16 sobre `--muni-surface` · 9,54 sobre `--muni-surface-2` · 8,18 sobre `--muni-surface-3` · 9,69 sobre `#18181b` · **4,11 contra el botón `#355a63`** |

Candidatos descartados para el borde:
- `#5c6f6d` (el de `/instalar`): 5,32:1 sobre blanco, pero en oscuro da 2,42–3,13:1 contra el interior del campo y 2,81:1 sobre `--muni-surface-3`. No sirve como valor único para los dos modos.
- `--mg-borde` `#e2ddce` (1,36), `--muni-border-2` `#cfc7b3` (1,68) y, en oscuro, `#1c343a` (1,02–1,43), `#2a4a52` (1,35–1,96) y `#467c89` (2,76 sobre el interior en `--muni-surface-3`): bajo 3:1.

**Límite que hay que conocer del anillo de foco en claro.** El anillo (`#355a63`) y el fondo del botón primario (`#355a63`) son el mismo color: 1,00:1. Ningún color único puede medir 3:1 contra el botón y contra la página a la vez: el blanco contra ese petróleo da 7,52:1 y harían falta 9:1 (3 × 3); el mejor color intermedio se queda en 2,74:1 contra cada uno. Por eso el anillo va **separado 2 px**: entre el botón y el anillo queda el fondo de la página, que mide 6,35–7,52:1 contra el botón, y el anillo mide 6,35–7,52:1 contra ese fondo. Es el patrón de dos colores de la técnica C40 de WCAG. En oscuro no hace falta el argumento (`#7ccbe1` da 4,11:1 contra el botón), pero la separación se conserva. El test lo fija así: 3:1 directo contra el botón **o** separación ≥ 2 px con un hueco que mida 3:1 contra el botón.

Medición en Chromium del CSS propuesto (banco con el HTML real de `/admin/login` y el `app.css` de Filament 5.10.1):

| | Antes (0.22.1) | Después |
|---|---|---|
| «Entrar» con `:focus-visible`, claro | `outline: none` | `outline: rgb(53,90,99) solid 2px`, `outline-offset: 2px` |
| «Entrar» con `:focus-visible`, oscuro | `outline: none` | `outline: rgb(124,203,225) solid 2px`, `outline-offset: 2px` |
| Anillo de la casilla en reposo, claro | `oklab(0.141 … / 0.1)` 1 px | `rgb(144,129,91)` 1 px |
| Anillo de la casilla en reposo, oscuro | `oklab(0.999 … / 0.2)` 1 px | `rgb(82,137,154)` 1 px |
| Botón / campo / ojo, puntero grueso (390 px) | 36 / 36 / 28×28 px | 44 / 44 / 44×44 px |
| Botón / campo / ojo, mouse (1280 px) | 36 / 36 / 28×28 px | sin cambio |

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son correcciones de estilos y de marcado; no hay estructura de código que diseñar.

## Reglas para el constructor

- TDD por tarea: test rojo → cambio mínimo → verde → commit local con `git commit --only -- <rutas>`.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con `bash "$S/verificar.sh" foco-y-bordes <N|final> [--rojo] '<comando>'`.
- **No correr `composer install` ni `composer update`** ni `npm install`: `vendor/` y `node_modules/` ya están.
- Antes de tocar: `/home/cesar/Dev/scripts/sesion estado .` y `sesion tomar . "foco-y-bordes"`; al terminar, `sesion soltar .`.
- Commits en español, Conventional Commits, **sin atribución a ninguna IA** (ni `Co-Authored-By` ni «Generated with»). César es el único autor.
- No tocar `tests/Pest.php`, `tests/Helpers/` ni ningún otro test existente. Las funciones auxiliares del test nuevo llevan el prefijo `fbc` y viven en su propio archivo: `tests/ArchivosDePruebaIndependientesTest.php` prohíbe llamar funciones declaradas en otro `*Test.php` (por eso no se reutiliza `bdcCompuesto()` de `BordeDeCampoEnPanelTest.php`).
- No agregar ninguna regla `.dark …`: el color del anillo y del borde cambian solos porque `--muni-focus` y `--muni-field-border` ya están redefinidos en `.dark` (`resources/css/muni-ui-filament.css:181` y `:205`). `tests/ImpresionGanaAlTemaTest.php` vigila las reglas `.dark` nuevas.
- El CSS de este archivo se escribe sin espacios tras los dos puntos (`outline:2px …`, `min-height:2.75rem`): los tests comparan texto.

## Tarea 1

**Foco de teclado visible en `.fi-btn` (hallazgo 1, WCAG 2.4.7).**

Archivos: `tests/FocoYBordeDeControlesEnPanelTest.php` (nuevo), `resources/css/muni-ui-filament.css`.

### 1.1 Test (rojo)

Crear `tests/FocoYBordeDeControlesEnPanelTest.php` con este contenido exacto (cabecera, funciones auxiliares de las tres tareas y los tres tests del foco):

```php
<?php

/*
|--------------------------------------------------------------------------
| FOCO DEL BOTÓN, LÍMITE DE LA CASILLA Y OBJETIVO TÁCTIL EN UN PANEL FILAMENT
|--------------------------------------------------------------------------
|
| Medido en navegador real sobre /admin/login de dispositivos-graneros
| (Filament 5.10, tema 0.19) y repetido en un banco con el tema de 0.22.1:
|
| 1. 2.4.7 Foco visible. Filament apaga el contorno de `.fi-btn` (`outline-none`)
|    y dibuja el foco con un anillo `box-shadow` dentro de sus capas. El tema
|    pone una sombra decorativa SIN capa en `.fi-btn.fi-color-primary`, que le
|    gana a cualquier capa: al tabular hasta «Entrar» el estilo computado no
|    cambiaba (outline none, la misma sombra). El indicador pasa a ser un
|    `outline`, igual que en los componentes <x-muni::*> (FocoVisibleTest).
|
|    En claro el anillo (--muni-focus, petróleo #355a63) y el fondo del botón
|    primario son EL MISMO color: 1:1. Ningún color único llega a 3:1 contra el
|    botón y contra la página a la vez (blanco contra petróleo da 7,52:1 y haría
|    falta 9:1), así que el anillo va separado 2px: lo que lo distingue del botón
|    es el hueco del fondo de la página, que sí mide 3:1 contra los dos.
|
| 2. 1.4.11 Contraste de UI. La casilla y el botón de radio dibujan su límite con
|    `ring-gray-950/10` (1,25:1 sobre blanco) y `ring-white/20` en oscuro
|    (1,65:1). Pasan al token del borde de campo, que ya mide 3:1.
|
| 3. Objetivo táctil. Con puntero grueso, botón, campo y botón de icono del campo
|    miden 44px (2.5.8 exige 24px; 44px es la regla del ecosistema para lo que
|    se usa con el teléfono en la mano).
*/

/** La hoja del tema sin comentarios. */
function fbcHoja(): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', cssMuniUiFilament());
}

/** El contenido de cada bloque que abre `$apertura` (regex), contando llaves. */
function fbcBloques(string $css, string $apertura): string
{
    $contenido = '';
    $desde = 0;

    while (preg_match($apertura, $css, $m, PREG_OFFSET_CAPTURE, $desde)) {
        $inicio = $m[0][1] + strlen($m[0][0]);
        $nivel = 1;

        for ($i = $inicio; $i < strlen($css) && $nivel > 0; $i++) {
            $nivel += $css[$i] === '{' ? 1 : ($css[$i] === '}' ? -1 : 0);
        }

        $contenido .= substr($css, $inicio, $i - $inicio - 1)."\n";
        $desde = $i;
    }

    return $contenido;
}

/** Lo que va dentro de `@layer components { … }`. */
function fbcCapa(string $css): string
{
    return fbcBloques($css, '/@layer\s+components\s*\{/');
}

/** Lo que queda fuera de toda capa `components`. */
function fbcSinCapa(string $css): string
{
    $capa = fbcCapa($css);

    return $capa === '' ? $css : str_replace(trim($capa), '', $css);
}

/** [selector normalizado, cuerpo] de cada regla simple de `$css`. */
function fbcReglas(string $css): array
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);

    return array_map(
        fn (array $r) => [trim((string) preg_replace('/\s+/', ' ', $r[1])), trim($r[2])],
        $reglas,
    );
}

/** Los selectores de una lista separada por comas de primer nivel. */
function fbcSelectores(string $lista): array
{
    $partes = [];
    $actual = '';
    $nivel = 0;

    foreach (str_split($lista) as $c) {
        $nivel += $c === '(' ? 1 : ($c === ')' ? -1 : 0);

        if ($c === ',' && $nivel === 0) {
            $partes[] = trim($actual);
            $actual = '';

            continue;
        }

        $actual .= $c;
    }

    $partes[] = trim($actual);

    return array_values(array_filter($partes, fn (string $p) => $p !== ''));
}

/** Mezcla `$frente` al `$alfa` sobre `$fondo` (lo que hace `bg-white/5`). */
function fbcCompuesto(string $frente, float $alfa, string $fondo): string
{
    $hex = '#';

    for ($i = 1; $i < 7; $i += 2) {
        $f = hexdec(substr($frente, $i, 2));
        $b = hexdec(substr($fondo, $i, 2));
        $hex .= str_pad(dechex((int) round($f * $alfa + $b * (1 - $alfa))), 2, '0', STR_PAD_LEFT);
    }

    return $hex;
}

/** El color primario que MuniPanel le da al panel: es el fondo del botón primario. */
function fbcFondoDelBotonPrimario(): string
{
    $fuente = (string) file_get_contents(__DIR__.'/../src/Filament/MuniPanel.php');

    expect(preg_match("/'primary'\s*=>\s*Color::hex\('(#[0-9a-fA-F]{6})'\)/", $fuente, $m))->toBe(1,
        'No se encontró el color primario del panel en MuniPanel.');

    return strtolower($m[1]);
}

/**
 * Las superficies sobre las que puede quedar un botón o una casilla, por rama.
 * La tarjeta de las páginas simples (ingreso, recuperación) es de Filament:
 * blanca en claro y gray-900 (#18181b) en oscuro; el tema no la repinta.
 *
 * @return array{claro: array<string, string>, oscuro: array<string, string>}
 */
function fbcSuperficies(): array
{
    $hoja = cssMuniUiFilament();
    $claro = bloqueTrasAncla($hoja, ':root{');
    $oscuro = bloqueTrasAncla($hoja, 'En oscuro mandan los tonos institucionales');

    $superficies = [
        'claro' => ['tarjeta de ingreso (blanco)' => '#ffffff'],
        'oscuro' => ['tarjeta de ingreso (gray-900)' => '#18181b'],
    ];

    foreach (['bg', 'surface', 'surface-2', 'surface-3'] as $n) {
        $superficies['claro']["--muni-{$n}"] = (string) tokenColor($claro, $hoja, $n);
        $superficies['oscuro']["--muni-{$n}"] = (string) tokenHex($oscuro, $n);
    }

    return $superficies;
}

/** El `--muni-{$token}` resuelto a hex en cada rama. */
function fbcTokenPorRama(string $token): array
{
    $hoja = cssMuniUiFilament();

    return [
        'claro' => tokenColor(bloqueTrasAncla($hoja, ':root{'), $hoja, $token),
        'oscuro' => tokenColor(bloqueTrasAncla($hoja, 'En oscuro mandan los tonos institucionales'), $hoja, $token),
    ];
}

/** Las reglas SIN capa que alcanzan al botón primario con foco de teclado. */
function fbcReglasDeFocoDelBoton(): array
{
    return array_values(array_filter(
        fbcReglas(fbcSinCapa(fbcHoja())),
        fn (array $r) => array_intersect(
            fbcSelectores($r[0]),
            ['.fi-btn:focus-visible', '.fi-btn.fi-color-primary:focus-visible'],
        ) !== [],
    ));
}

/** Los px de `outline-offset` de un cuerpo de regla, o null si no lo declara en px. */
function fbcSeparacionEnPx(string $cuerpo): ?float
{
    return preg_match('/(?:^|[;\s])outline-offset\s*:\s*(-?[\d.]+)px/', $cuerpo, $m) === 1 ? (float) $m[1] : null;
}

it('el botón con foco de teclado declara un outline propio, sin capa y con !important', function () {
    $reglas = fbcReglasDeFocoDelBoton();

    expect($reglas)->not->toBe([],
        'Ninguna regla sin capa alcanza a `.fi-btn.fi-color-primary:focus-visible`: la sombra decorativa del tema '
        .'pisa el anillo de Filament y el botón primario se queda sin indicador de foco (2.4.7).');

    $cuerpo = implode(';', array_column($reglas, 1));

    // Un outline REAL: algo que no sea none ni 0, con el token de foco del tema.
    expect((bool) preg_match('/(^|[;\s])outline\s*:\s*(?!none|0\b)[^;]*var\(--muni-focus\)[^;]*!important/', $cuerpo))->toBeTrue(
        "El foco del botón no declara `outline: … var(--muni-focus) !important`. Cuerpo: {$cuerpo}");

    // Al menos 2px de grosor (2.4.13 lo toma como referencia; 1px se pierde).
    expect((bool) preg_match('/(^|[;\s])outline\s*:\s*([2-9]|\d{2,})px\s+solid\b/', $cuerpo))->toBeTrue(
        "El outline del botón mide menos de 2px o no es sólido. Cuerpo: {$cuerpo}");

    // Y ninguna regla del tema lo vuelve a apagar.
    foreach (fbcReglas(fbcHoja()) as [$selector, $cuerpoRegla]) {
        if (str_contains($selector, '.fi-btn') && str_contains($selector, ':focus')) {
            expect(preg_match('/(^|[;\s])outline\s*:\s*(none|0)\b/', $cuerpoRegla))->toBe(0,
                "«{$selector}» apaga el contorno del botón.");
        }
    }
});

it('el anillo de foco del botón llega a 3:1 contra el fondo de la página, en claro y en oscuro', function () {
    $foco = fbcTokenPorRama('focus');
    $fallos = [];

    foreach (fbcSuperficies() as $rama => $superficies) {
        expect($foco[$rama])->not->toBeNull("No se pudo resolver --muni-focus en {$rama}.");

        foreach ($superficies as $nombre => $fondo) {
            $ratio = ratioContraste((string) $foco[$rama], $fondo);

            if ($ratio < 3.0) {
                $fallos[] = sprintf('%s: anillo %s sobre %s %s = %.2f:1', $rama, $foco[$rama], $nombre, $fondo, $ratio);
            }
        }
    }

    expect($fallos)->toBe([], implode(' · ', $fallos));
});

it('el anillo de foco se distingue del fondo del botón primario: 3:1 directo, o separado por un hueco que mide 3:1', function () {
    $boton = fbcFondoDelBotonPrimario();
    $foco = fbcTokenPorRama('focus');
    $separacion = fbcSeparacionEnPx(implode(';', array_column(fbcReglasDeFocoDelBoton(), 1)));
    $fallos = [];

    foreach (fbcSuperficies() as $rama => $superficies) {
        if (ratioContraste((string) $foco[$rama], $boton) >= 3.0) {
            continue;
        }

        // El anillo no contrasta con el botón (en claro son el mismo petróleo):
        // tiene que ir separado, y el hueco —el fondo de la página— es el que
        // carga el 3:1 contra el botón.
        if ($separacion === null || $separacion < 2.0) {
            $fallos[] = sprintf('%s: el anillo %s mide %.2f:1 contra el botón %s y no va separado 2px',
                $rama, $foco[$rama], ratioContraste((string) $foco[$rama], $boton), $boton);

            continue;
        }

        foreach ($superficies as $nombre => $fondo) {
            $ratio = ratioContraste($fondo, $boton);

            if ($ratio < 3.0) {
                $fallos[] = sprintf('%s: el hueco %s %s contra el botón %s = %.2f:1', $rama, $nombre, $fondo, $boton, $ratio);
            }
        }
    }

    expect($fallos)->toBe([], implode(' · ', $fallos));
});
```

```bash
bash "$S/verificar.sh" foco-y-bordes 1 --rojo './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php' 
```

Rojo esperado: fallan «el botón con foco de teclado declara un outline propio…» y «el anillo de foco se distingue del fondo del botón primario…». «el anillo de foco del botón llega a 3:1 contra el fondo de la página…» ya pasa: es un candado del token, no un test rojo.

### 1.2 Implementación

`resources/css/muni-ui-filament.css:321-323`.

ANTES:

```css
.fi-btn { border-radius:11px !important; font-weight:600; }
.fi-btn.fi-color-primary, .fi-btn-color-primary { box-shadow:0 10px 22px -10px rgba(13,58,68,.55); background-image:linear-gradient(180deg,rgba(255,255,255,.1),transparent); }
.fi-btn:active { transform:translateY(1px); }
```

DESPUÉS:

```css
.fi-btn { border-radius:11px !important; font-weight:600; }
.fi-btn.fi-color-primary, .fi-btn-color-primary { box-shadow:0 10px 22px -10px rgba(13,58,68,.55); background-image:linear-gradient(180deg,rgba(255,255,255,.1),transparent); }
/* FOCO DEL BOTÓN (2.4.7): Filament apaga el contorno (`outline-none`) y dibuja el
   foco con un anillo `box-shadow` dentro de sus capas; la sombra decorativa de
   arriba va sin capa, le gana, y al tabular hasta «Entrar» no cambiaba nada.
   El indicador es un `outline`, que la cadena de sombras no toca, con el mismo
   token que los componentes <x-muni::*>. Separado 2px: en claro el anillo y el
   botón primario son el mismo petróleo (1:1) y lo que los distingue es el hueco
   del fondo (7,52:1 contra el botón). Sin capa y con `!important`, como el foco
   del campo. Candado: FocoYBordeDeControlesEnPanelTest. */
.fi-btn:focus-visible { outline:2px solid var(--muni-focus) !important; outline-offset:2px; }
.fi-btn:active { transform:translateY(1px); }
```

Una sola regla nueva, fuera de `@layer`. No se toca la sombra decorativa ni se agrega variante `.dark`.

### 1.3 Verde

```bash
bash "$S/verificar.sh" foco-y-bordes 1 './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php'
bash "$S/verificar.sh" foco-y-bordes 1 './vendor/bin/pest tests/FocoVisibleTest.php tests/BordeDeCampoEnPanelTest.php tests/ImpresionGanaAlTemaTest.php tests/MovimientoReducidoEnPanelTest.php tests/ArchivosDePruebaIndependientesTest.php' 
```

### 1.4 Commit

```bash
git commit --only -m "fix(tema): el botón de Filament muestra el foco de teclado con un outline

La sombra decorativa del botón primario va sin capa y pisaba el anillo
box-shadow con que Filament dibuja el foco: al tabular hasta «Entrar» no
cambiaba nada (WCAG 2.4.7). El indicador pasa a ser un outline con
--muni-focus, separado 2 px porque en claro el anillo y el botón son el
mismo petróleo." -- tests/FocoYBordeDeControlesEnPanelTest.php resources/css/muni-ui-filament.css
```

## Tarea 2

**Límite de la casilla y del botón de radio a 3:1 (hallazgo 2, WCAG 1.4.11).**

Archivos: `tests/FocoYBordeDeControlesEnPanelTest.php`, `resources/css/muni-ui-filament.css`.

### 2.1 Test (rojo)

Agregar al final de `tests/FocoYBordeDeControlesEnPanelTest.php`, tras una línea en blanco:

```php
it('la casilla y el botón de radio en reposo toman su límite del token de borde de campo', function () {
    $capa = fbcReglas(fbcCapa(fbcHoja()));

    foreach (["input[type='checkbox'].fi-checkbox-input" => 'casilla', "input[type='radio'].fi-radio-input" => 'botón de radio'] as $base => $nombre) {
        $selectores = [];
        $cuerpos = '';

        foreach ($capa as [$selector, $cuerpo]) {
            foreach (fbcSelectores($selector) as $uno) {
                if (str_starts_with($uno, $base) && str_contains($cuerpo, '--tw-ring-color')) {
                    $selectores[] = $uno;
                    $cuerpos .= $cuerpo.';';
                }
            }
        }

        expect($selectores)->not->toBe([],
            "La {$nombre} no redefine su anillo en @layer components: sigue con el gris de Filament, 1,25:1 en claro y 1,65:1 en oscuro (1.4.11 pide 3:1).");
        expect(str_contains($cuerpos, '--tw-ring-color:var(--muni-field-border)'))->toBeTrue(
            "La {$nombre} no usa --muni-field-border para su límite.");
        // Dentro de una capa, `!important` le ganaría hasta a las utilidades.
        expect(str_contains($cuerpos, '!important'))->toBeFalse("El límite de la {$nombre} lleva !important dentro de la capa.");

        // Solo en reposo: marcada, con foco, inválida y deshabilitada conservan
        // el color que les da Filament (primario, anillo de foco, peligro, atenuado).
        foreach ($selectores as $uno) {
            foreach ([':checked', ':focus', ':disabled', '.fi-invalid'] as $estado) {
                expect((bool) preg_match('/:not\([^)]*'.preg_quote($estado, '/').'/', $uno))->toBeTrue(
                    "«{$uno}» no excluye {$estado}: le cambiaría el color a un estado que no es reposo.");
            }
        }
    }

    // Fuera de la capa no queda nada que pise el anillo de la casilla.
    foreach (fbcReglas(fbcSinCapa(fbcHoja())) as [$selector, $cuerpo]) {
        if (preg_match('/\.fi-(checkbox|radio)-input/', $selector)) {
            expect(str_contains($cuerpo, '--tw-ring-color'))->toBeFalse(
                "«{$selector}» fija el anillo sin capa: ninguna utilidad ni estado de Filament podrá cambiarlo.");
        }
    }
});

it('el límite del campo y de la casilla llega a 3:1 en claro y en oscuro, también en la tarjeta de ingreso', function () {
    $borde = fbcTokenPorRama('field-border');
    $fallos = [];

    foreach (fbcSuperficies() as $rama => $superficies) {
        expect($borde[$rama])->not->toBeNull("No se pudo resolver --muni-field-border en {$rama}.");

        // 1.4.11 pide 3:1 contra lo adyacente, que son dos cosas: lo de afuera
        // (la superficie) y lo de adentro del control. Filament pinta el interior
        // `bg-white` en claro y `dark:bg-white/5` en oscuro.
        $adyacentes = $superficies;

        if ($rama === 'claro') {
            $adyacentes['interior (bg-white)'] = '#ffffff';
        } else {
            foreach ($superficies as $nombre => $fondo) {
                $adyacentes["interior (white/5 sobre {$nombre})"] = fbcCompuesto('#ffffff', 0.05, $fondo);
            }
        }

        foreach ($adyacentes as $nombre => $fondo) {
            $ratio = ratioContraste((string) $borde[$rama], $fondo);

            if ($ratio < 3.0) {
                $fallos[] = sprintf('%s: borde %s sobre %s %s = %.2f:1', $rama, $borde[$rama], $nombre, $fondo, $ratio);
            }
        }
    }

    expect($fallos)->toBe([], implode(' · ', $fallos));
});
```

```bash
bash "$S/verificar.sh" foco-y-bordes 2 --rojo './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php' 
```

Rojo esperado: falla «la casilla y el botón de radio en reposo toman su límite del token de borde de campo». «el límite del campo y de la casilla llega a 3:1…» ya pasa (el token está bien desde 0.22.0): agrega a lo que mide `BordeDeCampoEnPanelTest` la tarjeta de ingreso de Filament (`#ffffff` y `#18181b`), que es donde se encontró el defecto.

### 2.2 Implementación

`resources/css/muni-ui-filament.css`, dentro del bloque `@layer components { … }` que abre en `:339`, después de la regla del chevron (`:350-351`).

ANTES:

```css
    .fi-input-wrp select.fi-select-input,
    .fi-input-wrp .fi-select-input .fi-select-input-btn { background-image:var(--muni-select-chevron); }
    /* FOCO NO OCULTO BAJO LA BARRA (2.4.11): `.fi-topbar-ctn` es sticky y el que
```

DESPUÉS:

```css
    .fi-input-wrp select.fi-select-input,
    .fi-input-wrp .fi-select-input .fi-select-input-btn { background-image:var(--muni-select-chevron); }
    /* CASILLA Y BOTÓN DE RADIO (1.4.11): Filament dibuja su límite con un anillo
       `ring-gray-950/10` (1,25:1 sobre el blanco) y `ring-white/20` en oscuro
       (1,65:1). Mismo token que el borde del campo. Solo en reposo: marcada,
       con foco, inválida o deshabilitada conserva el color de Filament. Puntúa
       0,3,1 contra el 0,2,1 de Filament, así que gana aunque la hoja llegue antes. */
    input[type='checkbox'].fi-checkbox-input:not(:checked, :indeterminate, :focus, :disabled, .fi-invalid),
    input[type='radio'].fi-radio-input:not(:checked, :focus, :disabled, .fi-invalid) { --tw-ring-color:var(--muni-field-border); }
    /* FOCO NO OCULTO BAJO LA BARRA (2.4.11): `.fi-topbar-ctn` es sticky y el que
```

Por qué así: el límite de la casilla es un anillo de Tailwind, no un `border` (Filament le pone `border-none`), así que se cambia el color del anillo (`--tw-ring-color`) y no se agrega un borde. Va en la capa `components`, sin `!important`, como el borde del campo. El `:not(…)` deja fuera los estados en que Filament pone su propio color (marcada: sin anillo; foco: primario; inválida: peligro; deshabilitada: atenuado) y sube la especificidad a 0,3,1, por encima del 0,2,1 de Filament.

### 2.3 Verde

```bash
bash "$S/verificar.sh" foco-y-bordes 2 './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php tests/BordeDeCampoEnPanelTest.php tests/ImpresionGanaAlTemaTest.php' 
```

### 2.4 Commit

```bash
git commit --only -m "fix(tema): la casilla y el radio de Filament usan el borde de campo a 3:1

Su límite era el anillo gris de Filament: 1,25:1 en claro y 1,65:1 en
oscuro (WCAG 1.4.11). En reposo toman --muni-field-border, en la capa
components; marcada, con foco, inválida o deshabilitada no cambian." -- tests/FocoYBordeDeControlesEnPanelTest.php resources/css/muni-ui-filament.css
```

## Tarea 3

**Objetivo táctil de 44 px con puntero grueso (hallazgo 5).**

Archivos: `tests/FocoYBordeDeControlesEnPanelTest.php`, `resources/css/muni-ui-filament.css`.

### 3.1 Test (rojo)

Agregar al final de `tests/FocoYBordeDeControlesEnPanelTest.php`, tras una línea en blanco:

```php
it('con puntero grueso el botón, el campo y el botón de icono del campo miden 44px', function () {
    $capa = fbcCapa(fbcHoja());
    $tactil = fbcBloques($capa, '/@media\s*\(\s*pointer\s*:\s*coarse\s*\)\s*\{/');

    expect($tactil)->not->toBe('', 'Falta el bloque `@media (pointer:coarse)` dentro de @layer components.');

    $reglas = fbcReglas($tactil);

    /** El cuerpo de las reglas del bloque táctil que alcanzan a `$selector`. */
    $cuerpoDe = function (string $selector) use ($reglas): string {
        $cuerpos = '';

        foreach ($reglas as [$lista, $cuerpo]) {
            foreach (fbcSelectores($lista) as $uno) {
                if ($uno === $selector || str_starts_with($uno, $selector.':')) {
                    $cuerpos .= $cuerpo.';';
                }
            }
        }

        return $cuerpos;
    };

    // 2.75rem = 44px con la raíz en 16px, y crece si la persona agranda el texto.
    expect($cuerpoDe('.fi-btn'))->toContain('min-height:2.75rem');
    expect($cuerpoDe('.fi-input'))->toContain('min-height:2.75rem');
    expect($cuerpoDe('.fi-input-wrp .fi-icon-btn'))->toContain('min-height:2.75rem');
    expect($cuerpoDe('.fi-input-wrp .fi-icon-btn'))->toContain('min-width:2.75rem');

    // Sin !important: va en la capa para que una utilidad del host pueda ganarle.
    expect(str_contains($tactil, '!important'))->toBeFalse('El bloque táctil lleva !important dentro de la capa.');

    // Y fuera del bloque táctil la densidad de escritorio no cambia.
    foreach (fbcReglas(str_replace(trim($tactil), '', fbcHoja())) as [$selector, $cuerpo]) {
        if (preg_match('/(^|[\s,])\.fi-(btn|input)(?![\w-])/', $selector)) {
            expect(str_contains($cuerpo, 'min-height'))->toBeFalse(
                "«{$selector}» cambia el alto mínimo también con mouse.");
        }
    }
});
```

```bash
bash "$S/verificar.sh" foco-y-bordes 3 --rojo './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php' 
```

Rojo esperado: falla «con puntero grueso el botón, el campo y el botón de icono del campo miden 44px».

### 3.2 Implementación

`resources/css/muni-ui-filament.css`, mismo bloque `@layer components`, a continuación de la regla de la tarea 2.

ANTES:

```css
    input[type='radio'].fi-radio-input:not(:checked, :focus, :disabled, .fi-invalid) { --tw-ring-color:var(--muni-field-border); }
    /* FOCO NO OCULTO BAJO LA BARRA (2.4.11): `.fi-topbar-ctn` es sticky y el que
```

DESPUÉS:

```css
    input[type='radio'].fi-radio-input:not(:checked, :focus, :disabled, .fi-invalid) { --tw-ring-color:var(--muni-field-border); }
    /* OBJETIVO TÁCTIL: con puntero grueso (teléfono, tableta) el botón, el campo
       y el botón de icono dentro del campo (el ojo de la contraseña) miden 44px.
       Con mouse no cambia nada: la densidad del panel de escritorio se conserva.
       Los botones `xs` y `sm` quedan fuera: son los de las filas de tabla. */
    @media (pointer:coarse) {
        .fi-btn:not(.fi-size-xs):not(.fi-size-sm) { min-height:2.75rem; }
        .fi-input, .fi-select-input { min-height:2.75rem; }
        .fi-input-wrp .fi-icon-btn { min-width:2.75rem; min-height:2.75rem; }
    }
    /* FOCO NO OCULTO BAJO LA BARRA (2.4.11): `.fi-topbar-ctn` es sticky y el que
```

Por qué acotado a `pointer:coarse`: subir el alto de todos los botones y campos cambiaría la densidad de todas las tablas y formularios de escritorio de todos los paneles. Con mouse no cambia nada.

### 3.3 Verde

```bash
bash "$S/verificar.sh" foco-y-bordes 3 './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php tests/BordeDeCampoEnPanelTest.php tests/DensidadDeTablaTest.php' 
```

### 3.4 Commit

```bash
git commit --only -m "feat(tema): botones y campos de 44 px con puntero grueso

En teléfono y tableta el botón, el campo y el botón de icono del campo
medían 36 y 28 px. Con pointer:coarse pasan a 44 px; con mouse la
densidad del panel no cambia." -- tests/FocoYBordeDeControlesEnPanelTest.php resources/css/muni-ui-filament.css
```

## Tarea 4

**Registro de cambios y nota de actualización de la 0.23.0.**

Archivos: `CHANGELOG.md`, `docs/UPGRADE-0.23.0.md` (nuevo), `README.md`.

No lleva test: **el paquete no tiene ninguna prueba que valide el CHANGELOG ni los números de versión** (se buscó `CHANGELOG`, `UPGRADE-`, `Sin publicar` y `0.22` en `tests/`: sin resultados). Tampoco hay que regenerar `demo/catalogo.html` (no incrusta el tema de Filament) ni `registry.json`. `package.json` dice `0.17.1` y no se toca: no acompaña a las etiquetas desde hace seis versiones.

Número de versión: la última etiqueta es `v0.22.1`. Sale **0.23.0** por la regla que el propio CHANGELOG fija en la entrada de 0.22.0: un cambio que altera el aspecto del panel sin que el sistema toque nada es de segunda cifra, para que `^0.22` no lo reciba sin leer la nota.

### 4.1 `CHANGELOG.md`

ANTES (`CHANGELOG.md:13-15`):

```markdown
## [Sin publicar]

## [0.22.1] - 2026-11-14
```

DESPUÉS (la sección `## [0.22.1] - 2026-11-14` queda intacta a continuación):

```markdown
## [Sin publicar]

## [0.23.0] - 2026-11-17

Sale como **0.23.0** y no como 0.22.2: cambia el aspecto del panel sin que nadie toque una línea
(el botón con foco de teclado gana un anillo, la casilla y el botón de radio cambian de borde y,
con puntero grueso, botones y campos pasan de 36 a 44 px). En 0.x eso es la segunda cifra: `^0.22`
no cruza a 0.23 a propósito. El constraint de cada sistema pasa a `^0.23` y **hay que volver a
publicar el tema del panel** (`php artisan vendor:publish --tag=muni-ui-filament --force`) y
commitear `public/vendor/muni-ui/filament.css`. Nada renombra ni quita props, slots, clases ni
eventos, y no hay tokens nuevos.

Antes de subirla, lee [`docs/UPGRADE-0.23.0.md`](docs/UPGRADE-0.23.0.md).

### Corregido

- **El botón primario de Filament no mostraba el foco de teclado (WCAG 2.4.7).** Filament apaga el
  contorno de `.fi-btn` y dibuja el foco con un anillo `box-shadow` dentro de sus capas; la sombra
  decorativa que el tema pone sin capa en `.fi-btn.fi-color-primary` le ganaba. Medido en
  `/admin/login` de dispositivos-graneros: al tabular hasta «Entrar», `outline` seguía en `none` y
  `box-shadow` no cambiaba. Ahora todo `.fi-btn:focus-visible` lleva
  `outline:2px solid var(--muni-focus)` separado 2 px, sin capa y con `!important`. Medido: anillo
  claro `#355a63` 6,35–7,52:1 contra la página; oscuro `#7ccbe1` 8,18–10,22:1 contra la página y
  4,11:1 contra el botón. En claro el anillo y el botón son el mismo petróleo (1:1): los separa el
  hueco de 2 px del fondo, que mide 6,35–7,52:1 contra el botón.
- **La casilla y el botón de radio de Filament no llegaban a 3:1 (WCAG 1.4.11).** Su límite era el
  anillo `ring-gray-950/10` de Filament: 1,25:1 sobre blanco, y 1,65:1 en oscuro. En reposo usan
  ahora `--muni-field-border` (claro `#90815b` 3,24–3,83:1; oscuro `#52899a` 3,31–4,81:1), en
  `@layer components`. Marcada, con foco, inválida o deshabilitada conservan el color de Filament.

### Cambiado

- **Con puntero grueso (`@media (pointer:coarse)`), `.fi-btn`, `.fi-input`, `.fi-select-input` y el
  botón de icono dentro de un campo miden 44 px** (`min-height:2.75rem`). Con mouse no cambia nada.
  Los botones `fi-size-xs` y `fi-size-sm` quedan fuera. Va en `@layer components`: una utilidad del
  host le gana.

Candado de los tres cambios: `tests/FocoYBordeDeControlesEnPanelTest.php`.

## [0.22.1] - 2026-11-14
```

Si la versión se cierra otro día, la fecha del encabezado es la del día del release.

### 4.2 `docs/UPGRADE-0.23.0.md` (nuevo)

```markdown
# Actualizar a 0.23.0

Versión anterior: **0.22.1**. Si vienes de `^0.19`, lee primero
[`UPGRADE-0.20.0.md`](UPGRADE-0.20.0.md) y [`UPGRADE-0.21.0.md`](UPGRADE-0.21.0.md) (lo que esa
nota llama 0.21 se publicó como 0.22.0): todo lo que dicen sigue valiendo y no se repite acá.
Las tres exigen republicar el tema, así que en la práctica se republica una sola vez, al final.

Esta versión no renombra ni quita ninguna prop, slot, clase ni evento, y no agrega tokens. Son
tres cambios en la hoja del tema del panel, que es una copia publicada.

## Por qué es 0.23.0 y no 0.22.2

Porque **cambia el aspecto del panel sin que nadie toque una línea**: el botón con foco de
teclado gana un anillo, la casilla y el botón de radio cambian de borde, y en teléfonos y
tabletas los botones y los campos crecen de 36 a 44 px. Un sistema con capturas de regresión
visual o con un parche propio para el foco de los botones va a notar la diferencia.

## Lo obligatorio

    # 1. El constraint: en versionado 0.x, ^0.22 NO cruza a 0.23
    composer require "muni-graneros/laravel-muni-ui:^0.23"

    # 2. El tema del panel, que es una copia publicada
    php artisan vendor:publish --tag=muni-ui-filament --force
    php artisan view:clear

    # 3. La copia publicada se versiona: commitearla
    git add public/vendor/muni-ui/filament.css

Comprobación: `diff public/vendor/muni-ui/filament.css vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css`
no debe imprimir nada.

## Qué cambia a la vista

| Qué | Antes | Ahora |
|---|---|---|
| Foco de teclado en `.fi-btn` | nada visible en el botón primario | anillo de 2 px (`--muni-focus`) separado 2 px |
| Borde de casilla y radio en reposo | gris de Filament, 1,25:1 (claro) y 1,65:1 (oscuro) | `--muni-field-border`, 3,24:1 o más |
| Botón, campo y botón de icono del campo con puntero grueso | 36 px (el ojo de la contraseña, 28 px) | 44 px |

## Qué revisar en el sistema

- **Parches propios del foco de botones** (un `.fi-btn:focus-visible` en la hoja del sistema): ya
  no hacen falta; si se quedan, que no declaren `outline:none`.
- **Botones dentro de un contenedor con `overflow:hidden`**: el anillo ocupa 4 px hacia afuera
  (2 de separación y 2 de trazo). Si se corta, el contenedor necesita 4 px de relleno.
- **Formularios densos en tableta**: los campos miden 44 px con puntero grueso. Una utilidad del
  host (`min-h-9`) le gana al tema si alguna pantalla necesita conservar la densidad.
```

### 4.3 `README.md`

En la fila de `--muni-field-border` de la tabla de componentes (`README.md:268`), una sola frase.

ANTES:

```text
y, dentro del panel, todo `.fi-input-wrp` de Filament (desde 0.21, en `@layer components`, así que una utilidad del host le gana).
```

DESPUÉS:

```text
y, dentro del panel, todo `.fi-input-wrp` de Filament (desde 0.21, en `@layer components`, así que una utilidad del host le gana) y, desde 0.23, el límite en reposo de `.fi-checkbox-input` y `.fi-radio-input`.
```

### 4.4 Verificación

```bash
bash "$S/verificar.sh" foco-y-bordes 4 'grep -q "^## \[0.23.0\]" CHANGELOG.md && test -f docs/UPGRADE-0.23.0.md && grep -q "desde 0.23" README.md'
bash "$S/verificar.sh" foco-y-bordes 4 './vendor/bin/pest tests/FocoYBordeDeControlesEnPanelTest.php' 
```

### 4.5 Commit

```bash
git commit --only -m "docs: registro de cambios y nota de actualización de muni-ui 0.23.0

Foco del botón, límite de casilla y radio y objetivo táctil cambian el
aspecto del panel: es segunda cifra y exige republicar el tema." -- CHANGELOG.md docs/UPGRADE-0.23.0.md README.md
```

## Verificación final

El repo no tiene `Makefile` ni `make check`: el cierre es lo que corre `.github/workflows/ci.yml` (Pint, PHPStan nivel 8, Pest).

```bash
bash "$S/verificar.sh" foco-y-bordes final './vendor/bin/pint --test'
bash "$S/verificar.sh" foco-y-bordes final './vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash "$S/verificar.sh" foco-y-bordes final "./vendor/bin/pest --exclude-filter='PanelArcopTest'"
bash "$S/verificar.sh" foco-y-bordes final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" foco-y-bordes final 'universal-pattern-detector --with-semgrep --base origin/develop .' 
```

Por qué la suite se corre sin `tests/PanelArcopTest.php`: con el `vendor/` que hay hoy en el checkout (Filament 5.10.3, `laravel-muni-shared` v1.16.0) ese archivo ya trae **4 fallos previos, ajenos a este plan** (`QueryException: no such table: cache_locks`), también corriéndolo solo. Medido el 2026-11-17 sobre una copia de `origin/develop` con ese `vendor/`: 4 fallos, 28 omitidos y 1524 en verde antes del cambio; los mismos 4 fallos, 28 omitidos y 1530 en verde después. Este plan no puede actualizar dependencias, así que esos cuatro se reportan en el cierre como deuda previa y no se «arreglan» acá. Si al empezar `./vendor/bin/pest tests/PanelArcopTest.php` pasa en verde, quitar `--exclude-filter` del comando final.

## Criterios de aceptación

1. Los seis tests de `tests/FocoYBordeDeControlesEnPanelTest.php` pasan, y ningún test que pasaba en `origin/develop` deja de pasar.
2. `resources/css/muni-ui-filament.css` tiene exactamente tres añadidos: la regla `.fi-btn:focus-visible` sin capa, y dentro de `@layer components` la regla de casilla y radio y el bloque `@media (pointer:coarse)`. Ninguna regla existente cambia y no hay reglas `.dark` nuevas.
3. `.fi-btn:focus-visible` declara `outline:2px solid var(--muni-focus) !important` y `outline-offset:2px`; el color del anillo mide 3:1 o más contra toda superficie en claro y en oscuro, y contra el botón primario mide 3:1 o va separado por un hueco que mide 3:1.
4. La casilla y el radio en reposo usan `--muni-field-border` (3:1 o más contra el interior y contra la superficie, en claro y en oscuro, incluida la tarjeta de ingreso).
5. Con `pointer:coarse`, `.fi-btn` (salvo `xs` y `sm`), `.fi-input`, `.fi-select-input` y `.fi-input-wrp .fi-icon-btn` tienen `min-height:2.75rem`; fuera de ese bloque no hay `min-height` para `.fi-btn` ni `.fi-input`.
6. `CHANGELOG.md` tiene la sección `## [0.23.0]` bajo `## [Sin publicar]`, existe `docs/UPGRADE-0.23.0.md` y los dos dicen que hay que republicar el tema.
7. Pint y PHPStan en verde; los dos escáneres sin hallazgos altos.
8. Cuatro commits locales, uno por tarea, en español y sin atribución a ninguna IA. Sin push, sin etiqueta.

## Fuera de alcance

- **Etiquetar y publicar `v0.23.0`.** La etiqueta se crea solo después de un merge a `main` verificado (`MERGED` y el oid). No forma parte de este plan.
- **Adoptar la versión en los sistemas** (`composer require …:^0.23`, `vendor:publish --tag=muni-ui-filament --force`, commitear `public/vendor/muni-ui/filament.css`). Es un plan por sistema. Ninguno recibe este cambio solo: todos están en `^0.19` o `^0.21` (que por el error de etiqueta documentado en el CHANGELOG instala el código de 0.19) y en 0.x el caret no cruza de segunda cifra.
- **El borde del campo de dispositivos-graneros** (hallazgo 2, primera mitad): ya está corregido en 0.22.0; lo que falta es que dispositivos suba de `^0.19`.
- Anillo de foco de `.fi-icon-btn`, `.fi-link`, `.fi-dropdown-list-item` y demás controles de Filament: usan el anillo propio de Filament y el tema no lo pisa; no se midió ningún defecto ahí.
- El anillo de foco de la casilla (`focus:ring-2` de Filament) y los colores de la casilla marcada.
- La sombra decorativa del botón primario y cualquier rediseño del botón.
- `resources/css/muni-ui.css` y los componentes `<x-muni::*>`.
- Los cuatro fallos previos de `tests/PanelArcopTest.php`.
- `package.json` (`version` desfasada) y `demo/`.

PLAN_LISTO
