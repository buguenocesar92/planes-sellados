# kit-foco-marca — foco visible en la barra y el pie de marca, y el token `--hf-brand-on-dark`

BORRADOR (2026-12-01). Repo `hefesto-laravel-ui`, rama `feature/claude-kit-foco-marca`, worktree propio, base
`origin/develop` (`3100f62`) **con el PR #18 ya fusionado** (`bugfix/claude-filament-foco-visible`). Compatibilidad
con ese PR: agrega reglas `.fi-*:focus-visible` en `hefesto-ui-filament.css:292+` y una línea en `CHANGELOG.md`;
este plan escribe en el `:root` de esa hoja (`:87-94`) y en `### Corregido`/`### Agregado` del changelog: no se
pisan. El PR #18 resuelve el mismo problema en la barra lateral de Filament (oscura en los dos temas) con
`--hf-t-cielo`; acá se resuelve igual para `brand-bar` y `brand-footer`, que no son de Filament.
Convenciones: `DESIGN.md` (§1, §2, §5, §7, §10), `LECCIONES.md` (las 13), skill `blade-livewire-design`.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

Verificado leyendo `origin/develop`. Contraste con la fórmula WCAG sobre los hex de las hojas (cálculo, no navegador).
El fondo de la barra y del pie es `--hf-brand-dark`: `#223b59` en `hefesto-ui.css:35` y `#22364e` en el panel
(`hefesto-ui-filament.css:93` → `--hf-t-acero-d`, `:8`). Es invariante: **no cambia con el tema**.

| Hallazgo | Evidencia | Medida |
|---|---|---|
| **Sin regla de foco** (2.4.7) | `brand-bar.blade.php:36-48` y `brand-footer.blade.php:67-82` no declaran ningún `:focus-visible`. Enlaces: `.hf-brand-bar__brand` (`:20`), `.hf-brand-bar__back` (`:30`), lo que el consumidor ponga en el slot (`:29`), y en el pie `tel:`/`mailto:` (`:41-42`), el slot `links` (`:47`) y «Sitio principal» (`:49`). | Queda el contorno del navegador, sin garantía de color. |
| **`--hf-focus` no sirve sobre la marca** (1.4.11) | Un botón del kit puesto en el slot de la barra pinta su foco con `--hf-focus` (`button.blade.php:70`). | Sobre `--hf-brand-dark`: **2,09:1** (ui claro, `#0f766e`) y **1,64:1** (panel claro, `#44566c`); 5,32 (ui oscuro) y 6,73 (panel oscuro). El respaldo `#767676`: 2,52 y 2,71. En claro, bajo el 3:1. |
| **Colores literales** (DESIGN §1 y §10) — esto motiva el token | `brand-bar.blade.php:37,45` (`#e8f1f2` ×2); `brand-footer.blade.php:68,77` (`#d9e6e8` ×2), `:71,78` (`#fff` ×2), `:79` (`rgba(255,255,255,.12)`). | Hoy leen bien: `#e8f1f2` 9,95 / 10,73 · `#d9e6e8` 8,94 / 9,63 · `#fff` 11,43 / 12,31 (ui / panel). Con las opacidades: volver `.8` 7,03 · sistema `.85` 7,70 · separador `.55` 4,21 (decorativo, `aria-hidden`) · párrafo del pie `.85` 6,95 · legal `.7` 5,29. `--hf-brand-accent` (títulos del pie, `:75`): 6,35 / 6,85. |
| **Objetivos chicos** | `.hf-brand-bar__back`: 11,5 px en línea ≈ 15 px de alto. `.hf-brand-bar__brand`: 26 px (el logo). Enlaces del pie: 12,5 px × 1,55 = 19,4 px. | Pasan 2.5.8 solo por la excepción de separación; ninguno llega a 44 con el dedo. |

**El problema concreto que motiva `--hf-brand-on-dark`:** no es un contraste roto hoy, es que el color de lo que va
ENCIMA de `--hf-brand-dark` no tiene token. Una organización que redefine `--hf-brand-dark` (por ejemplo a un color
de marca claro) no puede corregir el texto ni el foco sin editar el paquete; DESIGN §1 dice que eso no puede pasar.
Y el foco necesita justo ese color: el único con ≥ 3:1 garantizado contra la barra en los dos temas.
`--hf-brand-accent` no sirve de comodín (es la brasa: acento, no texto de cuerpo).

Consumidores (LECCIÓN 3): ningún componente del paquete usa `<x-hefesto::brand-bar>` ni `<x-hefesto::brand-footer>`;
los ponen los anfitriones. Pruebas que los leen: `tests/ComponentesDeMarcaTest.php:63-98` (texto y `href`),
`tests/ComponentesAccesibilidadTest.php:95-97` (exige, literal, `.hf-brand-footer__legal { … opacity:.7; … }`),
`tests/FranjaDeMarcaTest.php:39-41` (`body:has(.hf-brand-bar)` en otros componentes). Barridos que vigilan tokens:
`tests/FocoVisibleTest.php:208-251` (todo `var(--hf-x` leído por un componente existe en las DOS hojas),
`tests/TemaFilamentTest.php:147-176` (existe en el `:root{` del panel; busca `--hf-x:` sin espacio antes de los dos
puntos y `var(--hf-x` sin espacio tras el paréntesis), `tests/FocoVisibleTest.php:169-206` (quien lea
`var(--hf-focus` usa la cadena `var(--hf-focus, var(--hf-accent, #767676))`). **Ninguna prueba cuenta tokens por
número**; el conteo solo está en la prosa de `DESIGN.md:25` («Son 48. Cinco de marca…») y `README.md:95-97`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un token CSS y reglas de estilo en dos vistas; no hay objetos ni colaboración que ordenar.

## Decisiones de diseño

1. **`--hf-brand-on-dark` es un invariante de marca**, como sus cinco hermanos: una declaración por hoja, en el
   bloque de marca, **fuera** de los bloques de tema. Como `--hf-brand-dark` vale lo mismo en claro y en oscuro, una
   sola declaración cubre los dos temas; redeclararlo en `.dark` invitaría a que diverjan. La prueba mide el par en
   las dos hojas y el banco en los dos temas.
2. **Valor `#e8f1f2` en las dos hojas** (el que ya usa la barra): 9,95:1 sobre `#223b59` y 10,73:1 sobre `#22364e`.
   La barra no cambia de aspecto. El pie pasa de `#d9e6e8`/`#fff` a `#e8f1f2` (cuerpo 8,94 → 9,95; nombre
   11,43 → 9,95, que se sigue distinguiendo por tamaño y peso).
3. **Respaldo literal único:** los componentes escriben `var(--hf-brand-on-dark, #e8f1f2)`. Sin respaldo, un
   anfitrión que actualiza el paquete sin republicar la hoja (DESIGN §6, pasa en los nueve sistemas) quedaría con la
   declaración inválida y texto oscuro heredado sobre la barra oscura. Mismo criterio que `#767676` (DESIGN §5) y
   que `var(--hf-brand-dark, #223b59)` en `brand-logo.blade.php:43`. Es el único literal que queda.
4. **El foco se resuelve re-apuntando `--hf-focus` dentro de la marca:** `.hf-brand-bar` y `.hf-brand-footer`
   declaran `--hf-focus: var(--hf-brand-on-dark, #e8f1f2)`. Así los enlaces propios **y lo que el consumidor ponga
   en los slots** (incluido un `<x-hefesto::button>`) pintan un foco de ≥ 9:1 sin que nadie escriba nada.
5. **La línea del pie** (`rgba(255,255,255,.12)`, que compuesta da `#3d536d`) pasa a `var(--hf-brand-primary)`
   (`#44566c`): mismo tono, con token, sin `color-mix()` (DESIGN §10). Es un separador: 1.4.11 no aplica.

## Tarea 1 — El token `--hf-brand-on-dark` en las dos hojas

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`, `DESIGN.md`, `README.md`,
`tests/MarcaSobreOscuroTest.php` (nuevo).

**Contrato:**

- `hefesto-ui.css`, bloque «Identidad de marca (INVARIANTE)» (`:33-39`): `--hf-brand-on-dark: #e8f1f2;` y el
  comentario de `:30-32` se actualiza (el texto sobre `--hf-brand-dark` sale de este token; medido 9,95:1).
- `hefesto-ui-filament.css`, junto a los `--hf-brand-*` (`:90-94`): `--hf-brand-on-dark: #e8f1f2;` con su medida
  (10,73:1 sobre `--hf-t-acero-d`). El nombre va pegado a los dos puntos (`TemaFilamentTest:172`).
- No se declara en ningún bloque de tema ni de impresión. Ningún token se renombra, se borra ni cambia de valor.
- `DESIGN.md` §1 («los seis `--hf-brand-*`»), §2 (el total sube en uno respecto del número que tenga el archivo; «Seis
  de marca»; el token nuevo en la lista con su hex y «texto y foco sobre `--hf-brand-dark`: 9,95:1 / 10,73:1»; la
  frase «No sirven como color de texto…» aclara que este sí, y solo sobre `--hf-brand-dark`). `README.md:95-97`:
  lo suma a la lista de tokens de marca y dice que quien redefine `--hf-brand-dark` redefine también este.
- Si existe `tests/fixtures/tokens-resueltos.json` (plan `kit-tokens-base`) y su prueba enumera el bloque de marca,
  se agrega ahí el token en el mismo commit; si no existe, nada.

**Test (escribirlo primero; archivo completo de esta tarea):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * La barra y el pie de marca pintan sobre --hf-brand-dark, que es oscuro en los
 * DOS temas. Lo que va encima (texto y foco) no tenía token: eran literales, y
 * el foco de un control del kit ahí dentro medía 2,09:1 (claro) y 1,64:1 (panel).
 */

/** Una hoja del paquete, sin comentarios. */
function marcaHoja(string $nombre): string
{
    $css = $nombre === 'hefesto-ui.css' ? cssHefestoUi() : cssHefestoUiFilament();

    return (string) preg_replace('#/\*.*?\*/#s', '', $css);
}

/** El color resuelto de un token de marca (invariante: se busca en la hoja entera). */
function marcaColor(string $hoja, string $token): ?string
{
    return colorResuelto(tokenValor($hoja, $token), $hoja);
}

it('--hf-brand-on-dark se declara una sola vez por hoja, como invariante de marca', function (string $nombre) {
    preg_match_all('/--hf-brand-on-dark\s*:\s*([^;}]+)/', marcaHoja($nombre), $m);

    expect($m[1])->toHaveCount(1, "{$nombre}: --hf-brand-on-dark tiene que declararse una vez (no cambia con el tema).");
    expect(marcaColor(marcaHoja($nombre), 'brand-on-dark'))->not->toBeNull("{$nombre}: --hf-brand-on-dark no resuelve a un color.");
})->with(['hefesto-ui.css', 'hefesto-ui-filament.css']);

it('--hf-brand-on-dark es legible sobre --hf-brand-dark como texto, atenuado y como foco', function (string $nombre) {
    $hoja = marcaHoja($nombre);
    $sobre = marcaColor($hoja, 'brand-on-dark');
    $fondo = marcaColor($hoja, 'brand-dark');

    expect($sobre !== null && $fondo !== null)->toBeTrue("{$nombre}: no se resuelven --hf-brand-on-dark y --hf-brand-dark.");

    $pleno = ratioContraste((string) $sobre, (string) $fondo);
    expect($pleno >= 7.0)->toBeTrue("{$nombre}: --hf-brand-on-dark sobre --hf-brand-dark mide ".round($pleno, 2).':1 (se pide 7:1 para que aguante las opacidades).');

    // El texto más atenuado de la marca es el legal del pie, con opacity .7.
    $atenuado = colorResuelto("color-mix(in srgb, {$sobre} 70%, {$fondo})", $hoja);
    $r = ratioContraste((string) $atenuado, (string) $fondo);
    expect($r >= 4.5)->toBeTrue("{$nombre}: al 70 % de opacidad mide ".round($r, 2).':1, bajo el 4,5:1 del texto.');

    // Los rótulos del pie usan --hf-brand-accent sobre el mismo fondo.
    $acento = ratioContraste((string) marcaColor($hoja, 'brand-accent'), (string) $fondo);
    expect($acento >= 4.5)->toBeTrue("{$nombre}: --hf-brand-accent sobre --hf-brand-dark mide ".round($acento, 2).':1.');
})->with(['hefesto-ui.css', 'hefesto-ui-filament.css']);

it('el token nuevo está documentado', function () {
    expect((string) file_get_contents(__DIR__.'/../DESIGN.md'))->toContain('--hf-brand-on-dark');
    expect((string) file_get_contents(__DIR__.'/../README.md'))->toContain('--hf-brand-on-dark');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-foco-marca 1 --rojo 'vendor/bin/pest tests/MarcaSobreOscuroTest.php'` → fallan las
  cinco: «tiene que declararse una vez» (0 declaraciones), «no se resuelven…» y «el token nuevo está documentado».
- Verde: `bash $S/verificar.sh kit-foco-marca 1 'vendor/bin/pest tests/MarcaSobreOscuroTest.php'` → 0 fallos.
  `FocoVisibleTest`, `TemaFilamentTest`, `ContrasteTokensTest`, `ImpresionGanaAlTemaTest`,
  `MovimientoReducidoEnPanelTest` y `HefestoPanelTest` (regresión) los corre el CI con la suite completa, no el
  constructor.

**Criterios de aceptación:** pruebas en verde; `git diff` de las dos hojas muestra solo la línea nueva y su comentario.

## Tarea 2 — La barra y el pie leen el token y muestran el foco

**Archivos:** `resources/views/components/brand-bar.blade.php`, `resources/views/components/brand-footer.blade.php`,
`tests/MarcaSobreOscuroTest.php`. (Va después de la Tarea 1: `FocoVisibleTest:208` y `TemaFilamentTest:147` exigen
que el token ya exista en las dos hojas.)

**Contrato** (todo en el `@once` de cada componente; estos dos archivos escriben `@media` sin escapar):

- `brand-bar`: `.hf-brand-bar { …; color:var(--hf-brand-on-dark, #e8f1f2); --hf-focus:var(--hf-brand-on-dark, #e8f1f2); }`.
  `.hf-brand-bar__back`: `color:inherit`, `display:inline-flex; align-items:center; min-height:24px` (conserva
  `opacity:.8` y su transición). `.hf-brand-bar__brand`: `min-height:24px`. Regla nueva
  `.hf-brand-bar a:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; border-radius:var(--hf-radius-sm); opacity:1; }`.
  `@media (pointer: coarse) { .hf-brand-bar__brand, .hf-brand-bar__back { min-height:44px; min-width:44px; } }`.
  `@media (prefers-reduced-motion: reduce) { .hf-brand-bar__back { transition:none; } }`.
- `brand-footer`: `.hf-brand-footer { …; color:var(--hf-brand-on-dark, #e8f1f2); --hf-focus:var(--hf-brand-on-dark, #e8f1f2); }`.
  `.hf-brand-footer__name`: `color:inherit` (se quita `#fff`). `.hf-brand-footer__col a`: `color:inherit;
  display:inline-flex; align-items:center; min-height:24px; max-width:100%`. `…__col a:hover`: solo
  `text-decoration:underline` (se quita `#fff`). Primera regla `.hf-brand-footer__legal`:
  `border-top:1px solid var(--hf-brand-primary)`. Regla nueva
  `.hf-brand-footer a:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; border-radius:var(--hf-radius-sm); }`.
  `@media (pointer: coarse) { .hf-brand-footer__col a { min-height:44px; min-width:44px; } }`.
- **No se toca:** el HTML, las props, los slots, las opacidades, ni la segunda regla
  `.hf-brand-footer__legal { … opacity:.7; … }` (su texto lo exige `ComponentesAccesibilidadTest:96`). Sin
  `!important`, sin `height`, sin `style` en línea nuevo, sin `box-shadow` de foco.

**Test (agregar a `tests/MarcaSobreOscuroTest.php`):**

```php
/** El CSS del componente de marca, sin comentarios de Blade ni de CSS. */
function marcaCss(string $componente): string
{
    $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/'.$componente.'.blade.php');
    $vista = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $vista);
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $vista, $m);

    return (string) preg_replace('#/\*.*?\*/#s', '', implode("\n", $m[1]));
}

/** Declaraciones de las reglas cuya lista de selectores contiene exactamente $selector. */
function marcaDeclaraciones(string $css, string $selector): string
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);
    $junto = '';

    foreach ($reglas as [, $selectores, $cuerpo]) {
        $lista = array_map(fn (string $s): string => trim((string) preg_replace('/\s+/', ' ', $s)), explode(',', $selectores));

        if (in_array($selector, $lista, true)) {
            $junto .= $cuerpo.';';
        }
    }

    return $junto;
}

/** Lo que el componente declara dentro de su @media (pointer: coarse). */
function marcaBloqueGrueso(string $css): string
{
    if (! preg_match('/@media[^{]*\(\s*pointer:\s*coarse\s*\)[^{]*\{/', $css, $m, PREG_OFFSET_CAPTURE)) {
        return '';
    }

    $i = $m[0][1] + strlen($m[0][0]);
    $inicio = $i;
    $nivel = 1;

    while ($i < strlen($css) && $nivel > 0) {
        $nivel += $css[$i] === '{' ? 1 : ($css[$i] === '}' ? -1 : 0);
        $i++;
    }

    return substr($css, $inicio, $i - $inicio - 1);
}

dataset('componentes de marca', [
    'brand-bar' => ['brand-bar', '.hf-brand-bar'],
    'brand-footer' => ['brand-footer', '.hf-brand-footer'],
]);

it('no escribe colores literales: lo que va sobre la marca sale del token', function (string $componente, string $raiz) {
    $css = marcaCss($componente);
    $respaldos = ['var(--hf-brand-on-dark, #e8f1f2)', 'var(--hf-focus, var(--hf-accent, #767676))'];

    preg_match_all('/#[0-9a-fA-F]{3,8}\b|\brgba?\(|\bhsla?\(/', str_replace($respaldos, '', $css), $literales);

    expect($literales[0])->toBe([], "<x-hefesto::{$componente}> escribe colores literales: ".implode(' ', $literales[0]));
    expect((bool) preg_match('/(?<![a-z-])color:\s*var\(--hf-brand-on-dark, #e8f1f2\)/', marcaDeclaraciones($css, $raiz)))->toBeTrue(
        "{$raiz} no toma su color de var(--hf-brand-on-dark, #e8f1f2)."
    );
})->with('componentes de marca');

it('la marca re-apunta el color del foco y sus enlaces lo dibujan con outline de 3px', function (string $componente, string $raiz) {
    $css = marcaCss($componente);

    expect((bool) preg_match('/--hf-focus:\s*var\(--hf-brand-on-dark, #e8f1f2\)/', marcaDeclaraciones($css, $raiz)))->toBeTrue(
        "{$raiz} no re-apunta --hf-focus: el foco de lo que vaya en sus slots mide 2,09:1 (claro) y 1,64:1 (panel)."
    );

    $foco = marcaDeclaraciones($css, $raiz.' a:focus-visible');

    expect((bool) preg_match('/outline:\s*3px solid var\(--hf-focus, var\(--hf-accent, #767676\)\)/', $foco))->toBeTrue(
        "Falta `{$raiz} a:focus-visible` con outline de 3px y la cadena de respaldo."
    );
    expect((bool) preg_match('/outline-offset:\s*2px/', $foco))->toBeTrue('El contorno no se separa 2px del enlace.');
    expect($css)->not->toContain('!important');
})->with('componentes de marca');

it('los enlaces de la marca reservan 24 px y suben a 44×44 con puntero grueso', function (string $componente, array $selectores) {
    $css = marcaCss($componente);
    $grueso = marcaBloqueGrueso($css);

    foreach ($selectores as $selector) {
        expect((bool) preg_match('/min-height:\s*(\d+)px/', marcaDeclaraciones(str_replace($grueso, '', $css), $selector), $m) && (int) $m[1] >= 24)
            ->toBeTrue("{$selector} no reserva 24px de alto (WCAG 2.2 AA 2.5.8).");

        $tactil = marcaDeclaraciones($grueso, $selector);
        expect((bool) preg_match('/min-height:\s*44px/', $tactil) && (bool) preg_match('/min-width:\s*44px/', $tactil))
            ->toBeTrue("{$selector} no sube a 44×44 bajo @media (pointer: coarse).");
    }
})->with([
    'brand-bar' => ['brand-bar', ['.hf-brand-bar__brand', '.hf-brand-bar__back']],
    'brand-footer' => ['brand-footer', ['.hf-brand-footer__col a']],
]);

it('el pie conserva la opacidad medida del texto legal y los enlaces siguen llegando', function () {
    config()->set('hefesto-ui.brand.contact', ['address' => 'Calle Uno 100', 'phone' => '+56 2 2000 0000', 'email' => 'contacto@example.com']);

    $html = Blade::render('<x-hefesto::brand-footer system="Rentas" />');

    expect((bool) preg_match('/\.hf-brand-footer__legal \{[^}]*opacity:\.7;/', $html))->toBeTrue('Se perdió la opacidad .7 del texto legal.');
    expect($html)->toContain('href="tel:+56220000000"')->toContain('href="mailto:contacto@example.com"');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-foco-marca 2 --rojo 'vendor/bin/pest tests/MarcaSobreOscuroTest.php'` → fallan «no
  escribe colores literales» (`#e8f1f2`, `#d9e6e8`, `#fff`, `rgba(`), «re-apunta el color del foco» y «reservan
  24 px»; la última ya pasa (candado).
- Verde: `bash $S/verificar.sh kit-foco-marca 2 'vendor/bin/pest tests/MarcaSobreOscuroTest.php'` → 0 fallos.
  `ComponentesDeMarcaTest`, `ComponentesAccesibilidadTest`, `FranjaDeMarcaTest`, `FocoVisibleTest`,
  `TemaFilamentTest`, `NonceCspEnLineaTest` y `ComponentesRenderTest` (regresión) los corre el CI con la suite
  completa.

**Criterios de aceptación:** pruebas en verde; el HTML de los dos componentes no cambia (solo su `<style>`).

## Tarea 3 — Medido en el navegador: foco, contraste y objetivos sobre la marca

**Archivos:** `tests/MarcaSobreOscuroNavegadorTest.php` (nuevo), `tests/navegador/marca-sobre-oscuro.py` (nuevo),
`CHANGELOG.md` (`## [Sin publicar]`: `### Agregado` el token; `### Corregido` foco, literales y objetivos).

Patrón de `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` (LECCIONES 9 y 10): banco
estático en `build/marca-sobre-oscuro/` (ignorado por git), dos hojas × dos temas, se **salta** sin `.venv-a11y`.
Solo Chromium (`is_mobile` no existe en Firefox).

**`marca-sobre-oscuro.py`** (argumentos `[banco] [--capturas DIR]`; reutiliza la sonda de capas de fondo y la fórmula
de contraste de `boton-estados.py`; sale 0, 1 con la lista de fallos, o 2 si faltan páginas). Por cada una de las
cuatro páginas, dos contextos, cada uno cerrado en su `finally` y el navegador en el suyo; un `TimeoutError` es un fallo:

1. **Fino** — 1440×900; `matchMedia('(pointer: coarse)').matches` es `false`. `.hf-brand-bar__brand`,
   `.hf-brand-bar__back` y todo `.hf-brand-footer__col a` miden ≥ 24 px de alto (`getBoundingClientRect`,
   tolerancia 0,5) y la barra mide menos de 60 px de alto.
2. **Grueso** — 390×844, `has_touch=True`, `is_mobile=True`; primero `matchMedia('(pointer: coarse)').matches` es
   `true` (si no: fallo, y el constructor escribe `bloqueo.md`). `.hf-brand-bar__brand` y todo
   `.hf-brand-footer__col a` miden ≥ 44×44 (`.hf-brand-bar__back` está oculto bajo 560 px: se comprueba que computa
   `display:none` y no se mide).
3. En los dos contextos, contraste del `color` computado (multiplicando las `opacity` de los ancestros) contra el
   fondo efectivo ≥ 4,5:1 en: nombre de la barra, sistema, «volver», nombre del pie, párrafos, enlaces y texto
   legal; ≥ 3:1 en el separador `/`. Sin desborde horizontal; sin errores de consola ni de página.
4. Foco por teclado: `document.activeElement.blur()` y `Tab` hasta 20 veces anotando el elemento activo (LECCIÓN 10:
   no se sale del documento). Tienen que recibir foco: la marca de la barra, `#m-accion` (botón del kit en el
   slot), «volver» (solo en fino), `tel:`, `mailto:` y `#m-enlace` (slot `links`). En cada uno: `outline-style`
   distinto de `none`, `outline-width` `3px`, y contraste del `outline-color` (por su `opacity` efectiva) contra el
   fondo efectivo de la barra o del pie ≥ 3:1.
5. Contexto extra por página con `reduced_motion="reduce"`: la transición de `.hf-brand-bar__back` computa `0s` o
   `none`.
6. Capturas `marca-<pagina>-fino.png` y `marca-<pagina>-grueso.png` en `--capturas`.
7. Una línea por página y contexto, con este formato exacto:
   `marca <pagina> <fino|grueso>: texto_min=<r>:1 foco_min=<r>:1 enlace_min=<ancho>x<alto>`.

**Test (escribirlo primero):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * La barra y el pie de marca, medidos con estilos computados: foco alcanzado con
 * Tab y con 3:1 contra --hf-brand-dark, texto con 4,5:1, objetivos de 24 px y de
 * 44 px con el dedo. Banco en build/marca-sobre-oscuro/ (dos hojas × dos temas),
 * recorrido por tests/navegador/marca-sobre-oscuro.py. Se SALTA sin .venv-a11y.
 */

function pythonDelBancoDeMarca(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/marca-sobre-oscuro/', function () {
    $dir = __DIR__.'/../build/marca-sobre-oscuro';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    config()->set('hefesto-ui.brand.footer_text', 'Tratamos tus datos conforme a la Ley 21.719.');
    config()->set('hefesto-ui.brand.contact', ['address' => 'Calle Uno 100', 'phone' => '+56 2 2000 0000', 'email' => 'contacto@example.com']);

    $piezas = Blade::render(
        '<x-hefesto::brand-bar system="Rentas" home="#inicio">'
        .'<x-hefesto::button id="m-accion" size="sm" href="#ingresar">Ingresar</x-hefesto::button>'
        .'</x-hefesto::brand-bar>'
        .'<main id="hf-contenido" tabindex="-1"><h1>Rentas</h1><p>Contenido de la página.</p></main>'
        .'<x-hefesto::brand-footer system="Rentas" home="#inicio">'
        .'<x-slot:links><p><a id="m-enlace" href="#transparencia">Transparencia activa</a></p></x-slot:links>'
        .'</x-hefesto::brand-footer>'
    );

    $paginas = [
        'claro' => ['light', cssHefestoUi(), false],
        'oscuro' => ['dark', cssHefestoUi(), false],
        'panel-claro' => ['light', cssHefestoUiFilament(), true],
        'panel-oscuro' => ['dark', cssHefestoUiFilament(), true],
    ];

    foreach ($paginas as $nombre => [$tema, $css, $panel]) {
        $oscuro = $tema === 'dark';
        $hoja = $panel ? 'hefesto-ui-filament.css' : 'hefesto-ui.css';
        $armazon = 'body{margin:0;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}main{padding:24px}';

        file_put_contents($dir.'/'.$nombre.'.html',
            '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($oscuro ? ' class="dark"' : '').' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de la marca — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .'<body'.($panel ? ' class="fi-body"' : '').'>'.$piezas.'</body></html>'
        );
    }

    foreach (array_keys($paginas) as $nombre) {
        $html = (string) file_get_contents($dir.'/'.$nombre.'.html');

        expect($html)->toContain('class="hf-brand-bar')->toContain('id="m-accion"')->toContain('id="m-enlace"')
            ->toContain('href="mailto:contacto@example.com"')->toContain('--hf-brand-on-dark');
    }
});

it('en Chromium: foco de 3:1 con Tab, texto de 4,5:1 y objetivos de 24 y 44 px sobre la marca, en las cuatro páginas', function () {
    $python = pythonDelBancoDeMarca();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: la verificación en navegador se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/marca-sobre-oscuro.py').' '
        .escapeshellarg(__DIR__.'/../build/marca-sobre-oscuro').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/marca-sobre-oscuro/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador de la marca falló:\n".$salida);
    // 4 páginas × 2 punteros: un script que no mide nada también sale con 0.
    expect(preg_match_all('/^marca \S+ (fino|grueso): texto_min=/m', $salida))->toBe(8, "Faltan mediciones:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $nombre) {
        foreach (['fino', 'grueso'] as $puntero) {
            expect(is_file(__DIR__.'/../build/marca-sobre-oscuro/capturas/marca-'.$nombre.'-'.$puntero.'.png'))
                ->toBeTrue("Falta la captura {$nombre}/{$puntero}.");
        }
    }
});

// Prueba estática (sin navegador): la que el constructor corre en local. El banco de
// arriba queda escrito para un job de CI que instale Playwright/Chromium.
it('deja escrito el banco de la marca y su entrada en el CHANGELOG', function () {
    $script = __DIR__.'/navegador/marca-sobre-oscuro.py';

    expect(is_file($script))->toBeTrue('Falta tests/navegador/marca-sobre-oscuro.py.');

    $py = (string) file_get_contents($script);

    expect($py)
        ->toContain('--capturas')
        ->toContain('finally:')
        ->toContain('has_touch=True')
        ->toContain('is_mobile=True')
        ->toContain('(pointer: coarse)')
        ->toContain('reduced_motion="reduce"')
        ->toContain('texto_min=')
        ->toContain('foco_min=')
        ->toContain('enlace_min=');

    $changelog = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');
    $inicio = strpos($changelog, '## [Sin publicar]');

    expect($inicio)->not->toBeFalse('CHANGELOG.md no tiene «## [Sin publicar]».');

    $resto = substr($changelog, (int) $inicio + strlen('## [Sin publicar]'));
    $fin = strpos($resto, "\n## [");
    $sinPublicar = $fin === false ? $resto : substr($resto, 0, $fin);

    expect($sinPublicar)->toContain('--hf-brand-on-dark')->toContain('brand-bar')->toContain('brand-footer');
});
```

**Verificación:**

- Rojo (antes de escribir el `.py` y el CHANGELOG): `bash $S/verificar.sh kit-foco-marca 3 --rojo 'test ! -e .venv-a11y && vendor/bin/pest tests/MarcaSobreOscuroNavegadorTest.php'` → falla «deja escrito el banco de la marca…» (el script no existe). La prueba de Chromium se **salta** (sin `.venv-a11y`): el rojo no depende de ella.
- Verde: `bash $S/verificar.sh kit-foco-marca 3 'test ! -e .venv-a11y && vendor/bin/pest tests/MarcaSobreOscuroNavegadorTest.php'` → la generación del banco y la prueba estática en verde; la de Chromium saltada (esperado en local).

**Criterios de aceptación:** la prueba estática y la generación del banco pasan en local; el `.py` cierra cada
contexto y el navegador en un `finally`. La medición en navegador (dos punteros, ocho líneas `marca …`, ocho
capturas) **no se exige en local**: el CI actual no instala Playwright/Chromium, así que ahí también se salta y
queda pendiente (ver «Fuera de alcance»). Si el constructor ve que la decisión 4 no puede dar 3:1 por cálculo,
escribe `bloqueo.md`; no cambia de técnica.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-foco-marca/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-foco-marca final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-foco-marca final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh kit-foco-marca final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh kit-foco-marca final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo.
- El CI no instala `.venv-a11y` (Playwright/Chromium): `MarcaSobreOscuroNavegadorTest` genera el banco y pasa la
  prueba estática, pero la de Chromium se **salta**, no se da por medida. `npm run a11y:vitrina` sale de la
  verificación (abre navegador) y queda con la medición pendiente.

## Pendiente de que el barrido de CSS seguro llegue a develop — franjas de estado de `data-table` (1.4.1)

**No es tarea de este plan.** Otra sesión tiene las tablas en curso y `bugfix/claude-style-css-seguro-barrido`
cambia `data-table.blade.php` (+29 líneas). Queda el diagnóstico y el diseño para sellarlo aparte cuando esa rama
esté en develop.

**Diagnóstico (cierto).** Solo existe `hf-row--danger`: `data-table.blade.php:331-333` (franja
`box-shadow: inset 3px 0 0 var(--hf-danger-fg)` y la primera celda en `--hf-danger-fg` con peso 600), `:396`
(tabla con casillas: color y peso en la segunda celda), `:446` y `:473` (columna fija) y `:371-372` (impresión:
borde sólido y la marca `(*) `). `sortable-table` no tiene franjas. Documentado en `README.md:298`, `SKILL.md:99` y
DESIGN §9. En pantalla el estado lo llevan el rojo y un peso 600: no hay texto ni forma (la marca `(*)` solo sale
en papel). Con una sola franja es débil; con las cinco que piden los lienzos (roja, verde, ámbar, azul y gris) el
color pasaría a ser el **único** diferenciador entre estados: 1.4.1 directo.

**Medidas** (franja de 3 px contra `--hf-surface` / contra `--hf-surface-2`, que es el hover de la fila; mínimo 3:1):

| Estado | Token | ui claro | ui oscuro | panel claro | panel oscuro |
|---|---|---|---|---|---|
| danger | `--hf-danger-fg` | 6,34 / 5,86 | 4,81 / 4,44 | 7,82 / 7,05 | 7,04 / 7,33 |
| ok | `--hf-ok-fg` | 5,31 / 4,91 | 7,95 / 7,33 | 6,15 / 5,54 | 9,34 / 9,72 |
| warn | `--hf-warn-fg` | 5,93 / 5,48 | 8,43 / 7,77 | 5,93 / 5,34 | 10,33 / 10,75 |
| info | `--hf-info-fg` | 6,32 / 5,85 | 4,92 / 4,54 | 7,12 / 6,42 | 9,16 / 9,54 |
| neutral | `--hf-hint` | 5,28 / 4,89 | 5,39 / 4,97 | 5,34 / 4,81 | 5,20 / 5,41 |

Todos pasan 3:1 y no hace falta token nuevo. Ojo: `danger` del texto de la celda sobre el hover en ui oscuro mide
4,44:1, bajo el 4,5 del texto (ya pasa hoy; se corrige en ese plan quitando el recolor en hover o usando `--hf-text`).

**Diseño propuesto.**

1. Clases aditivas `hf-row--ok`, `hf-row--warn`, `hf-row--info`, `hf-row--neutral`; `hf-row--danger` no cambia de
   nombre (DESIGN §10: nada se renombra).
2. **Forma además de color:** la franja pasa de `box-shadow` a un `::before` de la primera celda con
   `border-left` de 3 px y un **estilo de trazo por estado** — `danger` sólido, `warn` discontinuo (`dashed`),
   `info` punteado (`dotted`), `ok` doble (`double`, 4 px), `neutral` sólido de 2 px. Se distinguen en escala de
   grises y en colores forzados.
3. **Texto además de forma:** la franja es un refuerzo, no el portador. La clase exige un texto de estado en la
   fila: un atributo `data-hf-estado="Vencida"` en el `<tr>` que el componente rinde como texto oculto (`.hf-sr`)
   en la primera celda y como marca en impresión (`(*)`, `(!)`, `(i)`, `(ok)`, `(–)`), o una columna de estado con
   `<x-hefesto::badge>`. La prueba falla si una fila con `hf-row--*` no trae ni lo uno ni lo otro.
4. Solo `danger` conserva el recolor y el peso del dato; los demás no recolorean texto.
5. Pruebas: una estática (cada estado declara trazo distinto y token con sus dos ramas) y el banco existente
   `tests/navegador/densidad-de-tabla.py` ampliado (franja ≥ 3:1 en reposo y en hover, cinco trazos distintos
   computados, texto de estado presente en el árbol de accesibilidad, dos hojas × dos temas, impresión).

## Fuera de alcance

- No tocar: `tests/EstilosEnLineaGuardaTest.php`, `src/Support/CssSeguro.php`, `spinner`, tablas (`data-table`,
  `sortable-table`: solo la sección de arriba, sin código), `otp-input`, `segmented` (plan `kit-contraste-estados`),
  `rating`, `rut-input`, `date-input`, `selector-tema`, `.githooks/`, `.env`.
- `brand-logo`, `brand-stripe`, `topbar`, `auth-shell`, `hoja`, `HefestoPanel` y la barra lateral de Filament (su
  foco es del PR #18). Las opacidades de la marca (siguen como están; medidas arriba). Subrayar los enlaces del pie.
- Cambiar el valor de cualquier token existente, renombrar o borrar tokens, declarar el token nuevo en bloques de
  tema. Props nuevas. `!important`. Cualquier `style` con interpolación (no se agrega ninguno).
- La medición en navegador (banco `marca-sobre-oscuro.py`, capturas y `npm run a11y:vitrina`) queda pendiente de un
  job de CI que instale Playwright/Chromium (`.venv-a11y`); este plan no lo crea.
- Sin push, sin PR, sin merge (los hace el arquitecto). Commit local por tarea con `git commit --only -- <rutas>`,
  mensaje en español, sin atribución a ninguna IA. `CHANGELOG.md` bajo `## [Sin publicar]`.
- `vendor/` y `.venv-a11y/` prestados no se actualizan ni se commitean.

## Prohibiciones del entorno (regla fija desde el 1-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- Prohibido editar `verificacion.txt` a mano: es de solo anexar y solo lo escribe `verificar.sh`.
- Docker prohibido salvo que el plan traiga una línea `## Docker permitido` (este no la trae).
- En local, solo el test puntual de cada tarea: sin suite completa, sin PHPStan completo, sin builds (`npm run …`),
  sin `carga-segura`, sin navegador ni Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
