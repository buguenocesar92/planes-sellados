# kit-tokens-base — primitivos, alias y espaciado antes de migrar el kit

BORRADOR listo para sellar (2026-12-01). Falta solo el worktree: rama `feature/claude-kit-tokens-base`, base
`origin/develop` con el barrido de CSS seguro ya fusionado. Va **antes** de `kit-cimientos-boton`.
Spec: `docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (decisiones 6 y 9). Convenciones: `DESIGN.md`
y la skill `blade-livewire-design`. Los `archivo:línea` son de develop `3a36de6`: reverificarlos.

## Diagnóstico

- **Tokens.** `resources/css/hefesto-ui.css` declara 53 nombres `--hf-*` con hexadecimales directos, repetidos en
  cinco bloques: claro `:root` (`:42-155`), sistema operativo (`:168-226`), activadores explícitos (`:231-289`),
  claro forzado (`:294-351`) e impresión (`:387-504`). `hefesto-ui-filament.css` los repite en `:root{` (`:7-125`),
  `.dark {` (`:141-200`) e impresión (`:524-734`), y es la única hoja con primitivos (18 `--hf-t-*`, `:8-12`).
  No hay capa de primitivos común ni escala de espaciado.
- **Trampa de especificidad** (`DESIGN.md:87-90`): la regla del sistema operativo
  `:root:not([data-hf-theme="light"]):not([data-theme="light"]):not(.light)` (`hefesto-ui.css:169`) puntúa 0,4,0 y
  los activadores explícitos (`:231-233`) 0,1,0. Sobre `:root` gana el sistema operativo; hoy no se nota porque los
  dos bloques son idénticos. `selector-tema.blade.php:191-198` repite el mismo par para `color-scheme`.
  No se puede cerrar subiendo los activadores: `tests/ImpresionGanaAlTemaTest.php:226-280` exige que ninguna regla
  de tema fuera de `@media screen` puntúe más que el `:root` de impresión.
- **Pruebas que leen hexadecimales literales** y dejarían de medir si un semántico pasa a alias: `tokenHex`
  (`tests/Pest.php:87-94`) y sus usos en `ContrasteTokensTest`, `ImpresionGanaAlTemaTest:491-523`,
  `AnuncioYResumenTest:466-495`, `TextareaYCasillaTest:309-330`, `ZonaArchivosAccesibleTest:268-295`; las
  expresiones `--hf-hint:\s*#…` (`ContrasteTokensTest.php:71-81`) y `--hf-danger-(fg|bg):\s*#…`
  (`ContrasteMensajeErrorTest.php:69-87`); y el resolutor propio de `FocoVisibleTest.php:95-167`, que solo entiende
  hexadecimal o `var(--hf-t-*)`.
- **Defecto de medición:** `FocoVisibleTest.php:140` busca el bloque «light forzado» con el ancla
  `[data-hf-theme="light"]`, cuya primera aparición es la regla del sistema operativo (`hefesto-ui.css:169`): mide
  el oscuro.
- **Defectos sueltos:** `hefesto-ui-tailwind.css:30` lee `--hf-border-strong`, que no existe en ninguna hoja;
  `DESIGN.md:25` dice «48» y son 53 (faltan en la tabla `--hf-field-border`, `--hf-field-border-error`,
  `--hf-overlay-border`, `--hf-scrim`).
- **Densidad.** Solo las dos tablas la leen, con variables locales (`data-table.blade.php:304-318`,
  `sortable-table.blade.php:437-463`). `tests/DensidadDeTablaTest.php:452-476` prohíbe que cualquier otro
  componente la lea. Decisión del 2026-12-01: lista cerrada (tablas, listas, formularios; nunca navegación ni
  botones), piso táctil y sin altura fija.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es reorganización de declaraciones CSS y de ayudantes de
  prueba; no hay estructura de objetos.

## Tarea 1 — Red de seguridad: los colores resueltos de hoy quedan fijados

**Archivos:** `tests/TokensResueltosTest.php` (nuevo), `tests/fixtures/tokens-resueltos.json` (nuevo, lo genera el
constructor con las hojas SIN tocar), `tests/Pest.php`, `tests/FocoVisibleTest.php`.

**Contrato:**

- Ayudante nuevo en `tests/Pest.php`: `bloquesDeTema(): array` → mapa `nombre => [hoja, bloque]` con los ocho
  bloques, recortados por **selector** y no por comentario: `ui·claro`, `ui·sistema`, `ui·explicito`,
  `ui·claro-forzado`, `ui·impresion`, `filament·claro`, `filament·oscuro`, `filament·impresion`.
  `ui·claro-forzado` es el bloque cuyo selector es exactamente `[data-hf-theme="light"]`.
- `tokenHex($bloque, $nombre)` conserva su firma y además resuelve un alias `var(--hf-p-…)` buscando el primitivo
  en las dos hojas (los primitivos son invariantes de tema: una sola declaración por hoja).
- `FocoVisibleTest`: el caso «light forzado» toma su bloque de `bloquesDeTema()['ui·claro-forzado']`, y su
  resolutor entiende también `var(--hf-p-*)`.
- `tests/fixtures/tokens-resueltos.json`: para cada bloque, cada token `--hf-*` cuyo valor resuelve a un color
  (`#rrggbb`, vía `tokenColor`) con su hexadecimal en minúsculas. Se genera una vez, antes de tocar las hojas, y
  se commitea.

**Test (escribirlo primero):**

```php
<?php

/*
 * Red de seguridad de la reorganización de tokens: ningún color RESUELTO puede
 * cambiar. El archivo de referencia se generó con las hojas de la 0.2.1; si un
 * valor cambia a propósito, se cambia acá en el mismo commit y se dice por qué.
 */

it('hay ocho bloques de tema y cada uno declara --hf-text', function () {
    $bloques = bloquesDeTema();

    expect(array_keys($bloques))->toBe([
        'ui·claro', 'ui·sistema', 'ui·explicito', 'ui·claro-forzado', 'ui·impresion',
        'filament·claro', 'filament·oscuro', 'filament·impresion',
    ]);

    foreach ($bloques as $nombre => [$hoja, $bloque]) {
        expect(tokenValor($bloque, 'text'))->not->toBeNull("El bloque «{$nombre}» no declara --hf-text: se recortó mal.");
    }
});

it('el bloque del claro forzado es el de su selector, no la regla del sistema operativo', function () {
    [$hoja, $forzado] = bloquesDeTema()['ui·claro-forzado'];
    [, $claro] = bloquesDeTema()['ui·claro'];

    expect(tokenColor($forzado, $hoja, 'bg'))->toBe(tokenColor($claro, $hoja, 'bg'));
});

it('ningún color resuelto cambió respecto de la referencia', function () {
    $referencia = json_decode((string) file_get_contents(__DIR__.'/fixtures/tokens-resueltos.json'), true, 512, JSON_THROW_ON_ERROR);

    expect(array_keys($referencia))->toBe(array_keys(bloquesDeTema()));

    foreach (bloquesDeTema() as $nombre => [$hoja, $bloque]) {
        expect($referencia[$nombre])->not->toBeEmpty();

        foreach ($referencia[$nombre] as $token => $hex) {
            expect(tokenColor($bloque, $hoja, $token))->toBe($hex, "{$nombre}: --hf-{$token} ya no resuelve a {$hex}.");
        }
    }
});

it('tokenHex resuelve un alias a un primitivo', function () {
    $hoja = ':root { --hf-p-prueba-500: #0A7C6B; }';

    expect(tokenHex('{ --hf-accent: var(--hf-p-acero-700); --hf-x: #ABCDEF; }', 'x'))->toBe('#abcdef');
    // El primitivo se busca en las hojas del paquete; uno inexistente no inventa un valor.
    expect(tokenHex('{ --hf-accent: var(--hf-p-no-existe-1); }', 'accent'))->toBeNull();
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-tokens-base 1 --rojo 'vendor/bin/pest tests/TokensResueltosTest.php'`.
- Verde: `bash $S/verificar.sh kit-tokens-base 1 'vendor/bin/pest tests/TokensResueltosTest.php tests/FocoVisibleTest.php tests/ContrasteTokensTest.php'`.

## Tarea 2 — La trampa de especificidad se cierra con `:where()`

**Archivos:** `resources/css/hefesto-ui.css`, `resources/views/components/selector-tema.blade.php`,
`tests/EspecificidadDeTemaTest.php` (nuevo), `DESIGN.md` (§3 y §10).

**Contrato:**

- La regla del sistema operativo pasa a `:root:where(:not([data-hf-theme="light"]):not([data-theme="light"]):not(.light))`
  (0,1,0), dentro del mismo `@media screen and (prefers-color-scheme: dark)` y **antes** de los activadores
  explícitos. Sus declaraciones no cambian. Lo mismo en el `color-scheme` de `selector-tema`.
- Los comentarios que sirven de ancla a otras pruebas («Regla 1: preferencia del OS», «Regla 2: …», «Regla 3: …»,
  «Valores LIGHT (default)») no se mueven ni se renombran.
- `DESIGN.md` §3: la «trampa conocida» se reemplaza por la regla nueva (el sistema operativo y los activadores
  puntúan igual y gana el orden). §10: `:where()` queda anotado como CSS base permitido sin `@supports`, con su
  razón (si no se entiende, cae solo el seguimiento del sistema operativo; los activadores explícitos siguen).

**Test (escribirlo primero):**

```php
<?php

/*
 * DESIGN §3: sobre :root, un activador explícito de tema tiene que ganarle a la
 * preferencia del sistema operativo. Antes la regla del sistema puntuaba 0,4,0
 * contra 0,1,0 y solo «funcionaba» porque los dos bloques eran idénticos.
 */

/** Especificidad (ids, clases, tipos) de un selector simple; `:where()` no suma. */
function especificidadDeTema(string $selector): array
{
    $s = (string) preg_replace('/:where\((?:[^()]|\((?:[^()]|\([^()]*\))*\))*\)/', '', $selector);
    $ids = preg_match_all('/#[A-Za-z_-]/', $s);
    $clases = preg_match_all('/\.[A-Za-z_-]|\[[^\]]+\]|:(?!not\(|where\(|is\()[a-z-]+/', $s);

    return [$ids, $clases, 0];
}

dataset('fuentes de tema', [
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'selector-tema' => [fn () => (string) file_get_contents(__DIR__.'/../resources/views/components/selector-tema.blade.php')],
]);

it('la regla del sistema operativo no puntúa más que un activador explícito', function (Closure $fuente) {
    $css = $fuente();

    expect(preg_match('/@media screen and \(prefers-color-scheme: dark\)\s*\{\s*([^{]+)\{/', $css, $m))->toBe(1);

    $sistema = trim($m[1]);

    expect(especificidadDeTema($sistema))->toBe([0, 1, 0], "La regla del sistema «{$sistema}» no puntúa 0,1,0.");
    expect(especificidadDeTema('[data-hf-theme="dark"]'))->toBe([0, 1, 0]);
    expect($sistema)->toContain(':not([data-hf-theme="light"])')
        ->toContain(':not([data-theme="light"])')
        ->toContain(':not(.light)');
})->with('fuentes de tema');

it('los activadores explícitos van después de la regla del sistema operativo', function (Closure $fuente) {
    $css = $fuente();

    $sistema = strpos($css, 'prefers-color-scheme: dark');
    $explicito = strpos($css, '[data-hf-theme="dark"]', (int) $sistema);

    expect($sistema)->not->toBeFalse()->and($explicito)->not->toBeFalse();
    expect($explicito)->toBeGreaterThan($sistema);
})->with('fuentes de tema');

it('el ayudante de especificidad cuenta como CSS', function (string $selector, array $esperado) {
    expect(especificidadDeTema($selector))->toBe($esperado);
})->with([
    [':root', [0, 1, 0]],
    [':root:not(.light)', [0, 2, 0]],
    [':root:where(:not(.light):not([data-theme="light"]))', [0, 1, 0]],
    ['.dark', [0, 1, 0]],
]);
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-tokens-base 2 --rojo 'vendor/bin/pest tests/EspecificidadDeTemaTest.php'`.
- Verde: `bash $S/verificar.sh kit-tokens-base 2 'vendor/bin/pest tests/EspecificidadDeTemaTest.php tests/ImpresionGanaAlTemaTest.php tests/SelectorDeTemaTest.php tests/TokensResueltosTest.php tests/FocoVisibleTest.php'`.

## Tarea 3 — Primitivos `--hf-p-*` y semánticos como alias

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`,
`tests/TokensEnCapasTest.php` (nuevo); se adaptan `tests/ContrasteTokensTest.php` y
`tests/ContrasteMensajeErrorTest.php`.

**Contrato:**

- Capa 1, primitivos: `--hf-p-<familia>-<paso>` (familia en minúsculas, paso numérico; por ejemplo
  `--hf-p-gris-50`, `--hf-p-teal-600`, `--hf-p-ambar-400`). Solo hexadecimales `#rrggbb`. Se declaran **una vez por
  hoja**, en un bloque `:root` propio rotulado «Primitivos», con los mismos nombres y valores en las dos hojas. No
  cambian con el tema ni con la impresión. Un hexadecimal usado en varios semánticos es un solo primitivo.
- Capa 2, semánticos: los `--hf-*` de siempre. Todo valor que hoy es un `#rrggbb` pasa a `var(--hf-p-…)`, en todos
  los bloques de las dos hojas. Ningún nombre se renombra ni se borra, y **ningún color resuelto cambia**
  (`TokensResueltosTest` sigue verde sin tocar la referencia). No se tocan: los `--hf-brand-*`, los `--hf-t-*` de
  Filament, los valores que no son un hexadecimal suelto (sombras, `color-mix`, `rgba`), ni `--hf-dur`,
  `--hf-dur-slow`, `--hf-ease`, radios y fuentes.
- Los bloques gemelos (sistema operativo y activadores explícitos; claro y claro forzado) siguen idénticos byte a
  byte en sus declaraciones.
- Capa 3, de componente: no se declara nada acá. Queda escrita la convención (tarea 4).
- Las dos pruebas que emparejaban hexadecimales literales pasan a comparar el valor **resuelto** por bloque
  (`bloquesDeTema()` + `tokenColor`), conservando cada afirmación: mismas cuatro declaraciones de `--hf-hint` con
  los mismos pares iguales; el par `danger-fg`/`danger-bg` de cada bloque con 4,5:1.

**Test (escribirlo primero):**

```php
<?php

/*
 * Tokens en tres capas (decisión del 2026-12-01): primitivos --hf-p-* invariantes,
 * semánticos --hf-* que los aliasan por tema, y variables de componente con
 * prefijo propio. Solo aditivo: DESIGN prohíbe renombrar o borrar un token.
 */

/** nombre => valor de cada primitivo declarado en una hoja. */
function primitivosDe(string $css): array
{
    preg_match_all('/(--hf-p-[a-z0-9-]+)\s*:\s*([^;}]+)/', $css, $m, PREG_SET_ORDER);

    $out = [];
    foreach ($m as [, $nombre, $valor]) {
        $out[$nombre][] = trim($valor);
    }

    return $out;
}

it('cada primitivo se declara una sola vez por hoja y es un hexadecimal', function (string $css) {
    $primitivos = primitivosDe($css);

    expect($primitivos)->not->toBeEmpty();

    foreach ($primitivos as $nombre => $valores) {
        expect($valores)->toHaveCount(1, "{$nombre} se declara más de una vez: un primitivo no cambia con el tema.");
        expect($valores[0])->toMatch('/^#[0-9a-fA-F]{6}$/', "{$nombre} no es un #rrggbb.");
        expect($nombre)->toMatch('/^--hf-p-[a-z]+(-[a-z]+)*-\d{1,4}$/', "{$nombre} no sigue --hf-p-<familia>-<paso>.");
    }
})->with([
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'hefesto-ui-filament.css' => [fn () => cssHefestoUiFilament()],
]);

it('las dos hojas declaran los mismos primitivos con los mismos valores', function () {
    $ui = primitivosDe(cssHefestoUi());
    $filament = primitivosDe(cssHefestoUiFilament());

    ksort($ui);
    ksort($filament);

    expect($filament)->toBe($ui);
});

it('ningún semántico de tema queda con un hexadecimal suelto', function () {
    foreach (bloquesDeTema() as $nombre => [$hoja, $bloque]) {
        preg_match_all('/(--hf-(?!p-|t-|brand-)[a-z0-9-]+)\s*:\s*(#[0-9a-fA-F]{3,8})\s*[;}]/', $bloque, $m, PREG_SET_ORDER);

        expect(array_column($m, 1))->toBe([], "{$nombre}: estos semánticos siguen con hexadecimal directo.");
    }
});

it('todo primitivo que un semántico lee existe', function () {
    foreach (bloquesDeTema() as $nombre => [$hoja, $bloque]) {
        preg_match_all('/var\(\s*(--hf-p-[a-z0-9-]+)/', $bloque, $m);

        foreach (array_unique($m[1]) as $primitivo) {
            expect(primitivosDe($hoja))->toHaveKey($primitivo, "{$nombre} lee {$primitivo}, que su hoja no declara.");
        }
    }
});

it('ningún primitivo queda sin uso', function () {
    foreach (['hefesto-ui.css' => cssHefestoUi(), 'hefesto-ui-filament.css' => cssHefestoUiFilament()] as $nombre => $css) {
        foreach (array_keys(primitivosDe($css)) as $primitivo) {
            expect(substr_count($css, "var({$primitivo})"))->toBeGreaterThan(0, "{$nombre}: {$primitivo} no lo usa nadie.");
        }
    }
});

it('los bloques gemelos siguen idénticos', function () {
    $normal = fn (string $b) => preg_replace('/\s+/', ' ', trim($b));
    $b = bloquesDeTema();

    expect($normal($b['ui·sistema'][1]))->toBe($normal($b['ui·explicito'][1]));
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-tokens-base 3 --rojo 'vendor/bin/pest tests/TokensEnCapasTest.php'`.
- Verde: `bash $S/verificar.sh kit-tokens-base 3 '~/bin/carga-segura ui-tokens-pest -- vendor/bin/pest --compact'`
  → 0 fallos (la suite entera: muchas pruebas leen las hojas).

## Tarea 4 — Escala de espaciado, tokens de densidad y candado de lista cerrada

**Archivos:** las dos hojas, `resources/css/hefesto-ui-tailwind.css`, `tests/EspaciadoYDensidadTest.php` (nuevo),
`tests/DensidadDeTablaTest.php`, `DESIGN.md`, `README.md`, `CHANGELOG.md`.

**Contrato:**

- Escala de espaciado, invariante, en el `:root` de las dos hojas: `--hf-esp-1: 2px`, `-2: 4px`, `-3: 6px`,
  `-4: 8px`, `-5: 12px`, `-6: 16px`, `-7: 24px`, `-8: 32px` (los valores que más usan hoy los componentes).
- Tokens de densidad, en el `:root` de las dos hojas: `--hf-campo-py: 10px`, `--hf-campo-px: 12px`,
  `--hf-fila-py: 8px`, `--hf-fila-px: 12px`. Una regla `[data-hf-densidad="compacta"]` en las dos hojas los baja a
  `6px`, `10px`, `4px`, `8px`. Solo relleno: ninguna altura.
- Las dos tablas **no se tocan**: conservan sus variables locales y todos sus candados.
- `DensidadDeTablaTest`: la prueba «el alcance es solo tabla» se reemplaza por la de lista cerrada de abajo, y el
  comentario de cabecera agrega un párrafo: qué decidió el juez, qué se decidió el 2026-12-01 y por qué se amplía
  (los formularios y las listas largas son donde el modo compacto aporta filas; la navegación y los botones
  siguen fuera por el área táctil). Los puntos 2, 3 y 4 del candado no cambian.
- `hefesto-ui-tailwind.css:30`: `--color-hf-border-strong` pasa a leer `--hf-border-2`.
- `DESIGN.md`: §2 con el conteo real y los cuatro tokens que faltaban en la tabla; sección nueva «Las tres capas»
  (primitivos, semánticos, variables de componente con prefijo propio y nunca `--hf-`), «Espaciado» y «Densidad»
  con la lista cerrada. `README.md` y `CHANGELOG.md` (`### Agregado`).

**Test (escribirlo primero):**

```php
<?php

/*
 * Espaciado y densidad (decisión del 2026-12-01). La densidad es global pero
 * ACOTADA: la leen tablas, listas y formularios; nunca la navegación ni los
 * botones, porque ahí comprimir no aporta filas y sí come área táctil.
 */

const DENSIDAD_PERMITIDA = [
    // tablas
    'data-table', 'sortable-table', 'table-header',
    // listas
    'record-list', 'record-item', 'description-list', 'description-item', 'timeline',
    // formularios
    'field', 'input', 'input-password', 'select', 'textarea', 'combobox', 'date-input', 'rut-input', 'otp-input',
    'checkbox', 'checkbox-group', 'radio-group', 'switch', 'segmented', 'file-dropzone', 'filter-bar',
    'formulario-seccion', 'formulario-tramite',
];

const DENSIDAD_VETADA = [
    'button', 'nav-item', 'nav-grupo', 'nav-menu', 'nav-section', 'sidebar', 'topbar', 'tabs', 'tabs-ruta',
    'breadcrumb', 'pagination', 'dropdown', 'dropdown-item', 'command-palette', 'stepper', 'bulk-bar',
];

it('la escala de espaciado y los tokens de densidad están en las dos hojas', function (string $css) {
    foreach (['esp-1' => '2px', 'esp-2' => '4px', 'esp-3' => '6px', 'esp-4' => '8px', 'esp-5' => '12px', 'esp-6' => '16px', 'esp-7' => '24px', 'esp-8' => '32px',
        'campo-py' => '10px', 'campo-px' => '12px', 'fila-py' => '8px', 'fila-px' => '12px'] as $token => $valor) {
        expect((bool) preg_match('/--hf-'.$token.'\s*:\s*'.preg_quote($valor, '/').'\s*;/', $css))
            ->toBeTrue("Falta --hf-{$token}: {$valor}.");
    }
})->with([
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'hefesto-ui-filament.css' => [fn () => cssHefestoUiFilament()],
]);

it('el modo compacto solo baja rellenos y nunca fija una altura', function (string $css) {
    expect(preg_match('/\[data-hf-densidad="compacta"\]\s*\{([^}]*)\}/', $css, $m))->toBe(1);

    preg_match_all('/([a-z-]+)\s*:\s*([^;]+);/', $m[1], $d, PREG_SET_ORDER);

    expect(array_column($d, 2, 1))->toBe([
        '--hf-campo-py' => '6px', '--hf-campo-px' => '10px', '--hf-fila-py' => '4px', '--hf-fila-px' => '8px',
    ]);
})->with([
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'hefesto-ui-filament.css' => [fn () => cssHefestoUiFilament()],
]);

it('las dos listas no se pisan y nombran componentes que existen', function () {
    expect(array_intersect(DENSIDAD_PERMITIDA, DENSIDAD_VETADA))->toBe([]);

    foreach ([...DENSIDAD_PERMITIDA, ...DENSIDAD_VETADA] as $nombre) {
        expect(file_exists(__DIR__."/../resources/views/components/{$nombre}.blade.php"))->toBeTrue("No existe el componente «{$nombre}».");
    }
});

it('solo la lista cerrada lee la densidad', function () {
    $lectores = [];

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $vista) {
        $nombre = basename($vista, '.blade.php');
        $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', (string) file_get_contents($vista));
        $fuente = (string) preg_replace('#/\*.*?\*/#s', '', $fuente);

        $lee = str_contains($fuente, 'data-hf-densidad')
            || preg_match('/\$densidad\b/', $fuente)
            || preg_match('/var\(\s*--hf-(campo|fila)-p[xy]/', $fuente);

        if ($lee && ! in_array($nombre, DENSIDAD_PERMITIDA, true)) {
            $lectores[] = $nombre;
        }
    }

    expect($lectores)->toBe([], 'Leen la densidad sin estar en la lista cerrada: '.implode(', ', $lectores));
});

it('la hoja de Tailwind no lee tokens que no existen', function () {
    $tailwind = (string) file_get_contents(__DIR__.'/../resources/css/hefesto-ui-tailwind.css');

    preg_match_all('/var\(\s*(--hf-[a-z0-9-]+)/', $tailwind, $m);

    foreach (array_unique($m[1]) as $token) {
        expect(cssHefestoUi())->toContain($token.':', "hefesto-ui-tailwind.css lee {$token}, que no está declarado.");
    }
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh kit-tokens-base 4 --rojo 'vendor/bin/pest tests/EspaciadoYDensidadTest.php'`.
- Verde: `bash $S/verificar.sh kit-tokens-base 4 'vendor/bin/pest tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/TokensResueltosTest.php'`.

## Verificación final (lo pesado con `~/bin/carga-segura <nombre> --`, sin subir `CARGA_MAX_*`)

- `bash $S/verificar.sh kit-tokens-base final '~/bin/carga-segura ui-tokens-pest -- vendor/bin/pest --compact'` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.
- Los bancos de navegador no corren en este plan (pausa de carga). El arquitecto los corre antes del merge, cuando
  se permita: claro, oscuro por sistema, oscuro explícito, claro forzado sobre sistema oscuro, e impresión.

**Criterios de aceptación:** ningún color resuelto cambió; ningún token se renombró ni se borró; la suite completa
pasa sin haber debilitado ninguna afirmación existente.

## Fuera de alcance

- Que algún componente consuma los tokens nuevos (lo hacen las olas del kit; formularios y listas adoptan la
  densidad cuando migren).
- Movimiento por propósito y tema persistido en cookie (decisión 6 y 7: van después).
- Tocar las dos tablas o sus candados 2, 3 y 4.
- Cambiar cualquier valor de color. Renombrar o borrar un token.
- `.githooks/` y `.env`. Sin push, PR ni merge (los hace el arquitecto). Commit local por tarea con
  `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a ninguna IA.
- `vendor/` del worktree es una copia prestada: no se actualiza ni se commitea.

PLAN_LISTO
