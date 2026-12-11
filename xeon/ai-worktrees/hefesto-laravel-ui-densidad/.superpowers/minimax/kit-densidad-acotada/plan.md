# kit-densidad-acotada — escala de espaciado y densidad global acotada a tablas, listas y formularios

Plan (2026-12-03, adaptado del borrador del 2026-12-01 a la base real). Repo `hefesto-laravel-ui`, rama
`feature/claude-kit-densidad-acotada`, worktree `~/ai-worktrees/hefesto-laravel-ui-densidad` (nunca `/tmp`). PR #26
(borrador, contra `develop`). `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Base: `42dddbc`** = `develop` `e85293d` + #18 (foco del panel Filament) + #25 (`kit-linea-original`: primitivos
`--hf-p-*`, semánticos como alias, oscuro por omisión, paleta calibrada, tipografía, marca coral, Forja y el banco
`linea-original.py`). **#25 y #18 no están en develop: esta rama los apila.** Si cambian antes de entrar a develop,
el arquitecto los vuelve a traer y re-sella; el constructor no los trae ni los toca. Este plan usa los ayudantes de
#25 en `tests/Helpers/TokensDeTema.php`: `reglasDeHoja()` (`:54`), `declaracionesDe()` (`:125`), `bloquesDeTema()`
(`:167`) y `rutaDeHoja()` (`:21`). Si al empezar alguno no existe, el constructor escribe `bloqueo.md` y para.

Sale de `plan-kit-tokens-base.md` (su tarea 4, menos lo que #25 ya hizo: la capa de primitivos, el arreglo de
`hefesto-ui-tailwind.css:30` y la sección «Las tres capas» de `DESIGN.md`). Implementa la decisión 9, opción A, de la
spec `docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (rama `origin/feature/docs-claude-kit-multistack-spec`):
densidad **global pero acotada** a tablas, listas y formularios; nunca navegación ni botones; piso de objetivo 24×24
(44×44 con `pointer: coarse`); sin altura fija; y `DensidadDeTablaTest` pasa de «solo tabla» a lista cerrada,
citando la decisión anterior del juez. Reglas: `LECCIONES.md` (las 24).

Zona sensible: no. Toca dos hojas CSS (declaraciones nuevas, ninguna existente cambia), pruebas, documentación y
**una línea** de `paths:` de `.github/workflows/bancos-navegador.yml` (la exige `tests/BancosDeNavegadorEnCiTest.php`
para el banco nuevo de la tarea 3). Sin auth, datos, rutas, middleware, migraciones, CSP ni scripts en línea.

**Bancos de navegador desde #22:** corren solo en GitHub (`bancos-navegador.yml`: `vendor/bin/pest --group=bancos
--fail-on-skipped`, Chromium hacia `develop`). Todo archivo que lance un banco lleva `uses()->group('bancos');` y
está en `paths:`; todo `.py` importa `from lanzamiento import motores_activos, opciones_de_lanzamiento`, lanza con
`.launch(**opciones_de_lanzamiento(motor))` y elige motores con `motores_activos(("chromium", "firefox"))`; toda
aserción que cuenta pasadas multiplica por `count(motoresDeBancos())`. El constructor no abre navegador.

## Prerrequisito del entorno (arquitecto, antes de lanzar el constructor)

En `42dddbc` el worktree tiene `vendor` como **enlace** a `../hefesto-laravel-ui-linea-original/vendor` (los demás
worktrees del kit tienen una copia). Pest calcula su raíz desde la ruta real de `vendor/pestphp/pest/bin/pest`
(`$rootPath = dirname($autoloadPath, 2)`), así que corre con la raíz y el `tests/Pest.php` de linea-original: desde
este worktree toda prueba que usa Blade cae con «A facade root has not been set» (medido el 3-dic: el juego de
regresión de la tarea 1 da 7 fallos desde el worktree y 0 desde una copia con `vendor` real). El arquitecto
reemplaza el enlace por una copia antes de lanzar (`rm vendor && cp -a ../hefesto-laravel-ui-linea-original/vendor
vendor`; `vendor/` está ignorado y no se commitea). **Constructor:** antes de la tarea 1, `test ! -L vendor`; si
`vendor` sigue siendo un enlace, escribe `bloqueo.md` con esa línea y para.

## Diagnóstico

Verificado en `42dddbc` (líneas releídas tras #25).

- `tests/DensidadDeTablaTest.php:5` lleva `uses()->group('bancos');` y está en `paths:` del workflow
  (`bancos-navegador.yml:36`). Cabecera del candado `:7-41`: el juez bajó la ficha `densidad` (modo compacto global)
  a «densidad de tabla y solo de tabla»; cuatro puntos: (1) alcance solo las dos tablas `:18-20`, (2) sin tokenizar
  el espaciado, variables de fila locales y nunca `--hf-` `:21-25`, (3) piso 24×24 / 44×44 `:26-29`, (4) nunca
  `height` fija `:30-32`.
- `tests/DensidadDeTablaTest.php:454-477`: «el alcance es solo tabla» recorre los componentes y falla si alguno
  fuera de `data-table`/`sortable-table` contiene `data-hf-densidad` o `$densidad`. Es la prueba que la decisión 9
  reemplaza (el borrador la citaba en `:452-475`).
- `tests/DensidadDeTablaTest.php:292-299` prohíbe `--hf-row-` en las tablas (punto 2) y `:440-452` los colores
  literales de las tablas (el borrador decía `:290-299` y `:438-450`). Las dos se quedan.
- En local, tres pruebas de `DensidadDeTablaTest` no corren: `:663` «genera el banco de navegador en
  build/densidad-de-tabla/» **falla** sin `node_modules/alpinejs` (el worktree no tiene `node_modules`), y `:774`
  «en Chromium y Firefox: …» y `:812` «la reja de accesibilidad …» se **saltan** sin `.venv-a11y`. Los comandos
  locales las excluyen por nombre con `--exclude-filter` (PHPUnit 12.5.33, Pest 4.7.8) y llevan
  `--fail-on-skipped`; las mide el job de bancos del PR.
- Ningún componente lee hoy la densidad salvo las dos tablas (barrido de `resources/views/components/*.blade.php`
  con las reglas de la prueba nueva: lectores = `data-table`, `sortable-table`). Las 42 vistas de las dos listas
  del borrador existen.
- `resources/css/hefesto-ui.css`: tres `:root` sin media que no son tema: primitivos `:38-48`, marca `:60-67`,
  invariantes de forma, tipografía y movimiento `:73-103`. Oscuro `:109-202` (selector `:root, [data-hf-theme="dark"],
  [data-theme="dark"], .dark`), crema por «Sistema» `:208-256`, crema explícito `:262-308`, movimiento reducido
  `:311-313`, `@media print` `:344`. No hay escala de espaciado ni tokens de densidad.
- `resources/css/hefesto-ui-filament.css`: un solo `:root{` `:8-154`, que **es a la vez** el bloque de tema claro del
  panel (`mapaDeTemas()` lo llama `filament·claro`, declara `--hf-text` en `:47`) y el lugar de los invariantes
  (`--hf-dur` `:119`, `--hf-topbar-h` `:124`, la línea `:129-136`). `.dark` `:170-228`, `@media print` `:581`.
  **Cambio respecto del borrador:** su prueba prohibía los tokens nuevos en todo bloque de tema, y en el panel el
  único `:root` es un bloque de tema; se exceptúa el bloque cuyo selector es exactamente `:root`, igual que hacen
  `tests/TipografiaYMarcaTest.php:75-80` y `tests/AnilloDeAvanceTest.php:271`.
- `tests/TemaFilamentTest.php:148-149`: todo `var(--hf-*)` que lea un componente tiene que estar en el `:root{` del
  panel (`bloqueDelTema(':root{')` recorta hasta la primera `}`): los tokens nuevos van **dentro** de ese bloque, no en
  un `:root` aparte del panel.
- `tests/TipografiaYMarcaTest.php:152-167`: «Son N.» de `DESIGN.md` es el conteo real de `--hf-*` no primitivos de
  `hefesto-ui.css` (hoy 65, `DESIGN.md:25`) y cada uno tiene que aparecer entre comillas invertidas. Los 12 nuevos lo
  suben a 77 **en cuanto entran a la hoja**: por eso, a diferencia del borrador, el conteo y la tabla de invariantes
  (`DESIGN.md:49-57`) se actualizan en la tarea 1 y no en la 2 (si no, la tarea 1 deja rojo `TipografiaYMarcaTest`).
- `tests/EspecificidadDeTemaTest.php:43-56` cuenta 4 reglas con `--hf-text` en `hefesto-ui.css`; la regla compacta no
  declara `--hf-text`, así que no la cambia. `tests/TemaForjaTest.php:60-78` prohíbe hexadecimales fuera de `:root` y
  del papel: la regla compacta solo lleva `px`.
- `.github/workflows/bancos-navegador.yml`: el banco que hoy mide la densidad es `densidad-de-tabla.py` (solo
  `hefesto-ui.css`, cuatro páginas, **sin capturas**). `linea-original.py` saca capturas claro/oscuro × 1440/390 de
  las dos hojas, pero ninguna página suya lleva `data-hf-densidad`. Ningún banco captura el modo compacto: la tarea 3
  agrega uno (regla del coordinador: evidencia visual del artefacto «bancos-navegador» para fusionar cambios de UI).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son declaraciones CSS, una lista cerrada en una prueba y un banco
  de navegador con el mismo esqueleto que `linea-original.py`; no hay objetos ni colaboración que ordenar.

## Decisiones de diseño

1. **Escala de espaciado** invariante: `--hf-esp-1: 2px`, `--hf-esp-2: 4px`, `--hf-esp-3: 6px`, `--hf-esp-4: 8px`,
   `--hf-esp-5: 12px`, `--hf-esp-6: 16px`, `--hf-esp-7: 24px`, `--hf-esp-8: 32px`.
2. **Tokens de densidad** invariantes: `--hf-campo-py: 10px`, `--hf-campo-px: 12px`, `--hf-fila-py: 8px`,
   `--hf-fila-px: 12px`. `[data-hf-densidad="compacta"]` los baja a `6px`, `10px`, `4px`, `8px`. Solo relleno: ninguna
   altura, ningún tamaño de objetivo.
3. **Dónde viven.** En `hefesto-ui.css`, un `:root` propio entre el de invariantes (`:73-103`) y el oscuro (`:105`).
   En el panel, dentro de su único `:root{` (antes de su `}` de `:154`). No son tokens de tema (no cambian con
   claro/oscuro/papel) y son literales, así que no tienen el problema de los alias de «Las tres capas».
4. **La regla compacta** va después de los bloques de tema y antes del papel, con especificidad 0,1,0 (un atributo):
   en `hefesto-ui.css` tras el crema explícito (`:308`) y antes del bloque de movimiento reducido (`:310`); en el panel
   tras `.dark` (`:228`) y antes de la barra lateral (`:230`). A igual especificidad le gana al `:root` por orden.
5. **Lista cerrada**: `DENSIDAD_PERMITIDA` (tablas, listas, formularios: 26) y `DENSIDAD_VETADA` (navegación,
   botones, menús: 16). Un componente que lea la densidad sin estar en la permitida falla.
6. **Las dos tablas no se tocan**: conservan sus variables locales, sus candados 2, 3 y 4 y su prop `densidad`.
   Adoptan los tokens cuando su rama lo decida.
7. **Banco de navegador (cambia respecto del borrador, que decía «sin banco»).** Ningún componente lee todavía los
   tokens nuevos, así que no hay cambio visual que medir en un componente; lo que sí hay es CSS nuevo en las dos hojas
   que se publican, y ningún banco captura el modo compacto. La tarea 3 mide en Chromium y Firefox qué valor gana en
   `<html>` (los doce tokens en las dos hojas y los dos temas, cómodo y compacto), que el botón (vetado) mide lo mismo
   con y sin compacto, y saca capturas claro/oscuro × 1440/390 de las dos hojas, cómoda y compacta, para el artefacto
   `bancos-navegador`.

## Tarea 1 — Escala de espaciado, tokens de densidad, conteo de DESIGN y candado de lista cerrada

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`,
`tests/EspaciadoYDensidadTest.php` (nuevo), `tests/DensidadDeTablaTest.php` (cabecera `:18-25` y la prueba
`:454-477`; nada más), `DESIGN.md` (`:25` y la tabla `:51-57`; nada más).

**Contrato:**

- `hefesto-ui.css`: entre el cierre del `:root` de invariantes (`:103`) y el comentario del OSCURO (`:105`), un
  `:root` nuevo con los 12 tokens de las decisiones 1 y 2, precedido de un comentario «Espaciado y densidad (decisión
  9, opción A)» que diga que son invariantes, solo rellenos y que la lista cerrada está en
  `tests/EspaciadoYDensidadTest.php`. Forma exacta:

  ```css
  :root {
      --hf-esp-1: 2px;
      --hf-esp-2: 4px;
      --hf-esp-3: 6px;
      --hf-esp-4: 8px;
      --hf-esp-5: 12px;
      --hf-esp-6: 16px;
      --hf-esp-7: 24px;
      --hf-esp-8: 32px;
      --hf-campo-py: 10px;
      --hf-campo-px: 12px;
      --hf-fila-py: 8px;
      --hf-fila-px: 12px;
  }
  ```
- `hefesto-ui-filament.css`: los mismos 12, con los mismos valores, **dentro** del `:root{` de `:8`, después de
  `--hf-heading-muted` (`:153`) y antes de su `}` (`:154`), con un comentario de una línea («Espaciado y densidad
  (decisión 9): invariantes, mismos valores que en hefesto-ui.css»). No se crea otro `:root` en el panel ni se mueve el
  ancla `:root{`.
- En las dos hojas, la regla

  ```css
  [data-hf-densidad="compacta"] {
      --hf-campo-py: 6px;
      --hf-campo-px: 10px;
      --hf-fila-py: 4px;
      --hf-fila-px: 8px;
  }
  ```
  con un comentario corto (la pinta el anfitrión en `<html>` desde una cookie leída en servidor; solo baja
  rellenos). En `hefesto-ui.css`, entre el cierre del crema explícito (`:308`) y el comentario del movimiento reducido
  (`:310`). En el panel, entre el cierre de `.dark` (`:228`) y el comentario de la barra lateral (`:230`). Ningún otro
  contenido en esa regla. Ninguna declaración existente cambia.
- `tests/DensidadDeTablaTest.php`: se **borra** la prueba «el alcance es solo tabla» (`:454-477`, con la línea en
  blanco `:453` que la precede) y en la cabecera el punto 1 (`:18-20`) se reemplaza por este texto exacto (los puntos
  2, 3 y 4 y el resto de la cabecera quedan):

  ```
   *   1. El alcance. El juez bajó la ficha `densidad` (modo compacto GLOBAL) a
   *      «tabla y solo tabla». El 2026-12-01 (spec kit-multistack, decisión 9,
   *      opción A) se amplía a una LISTA CERRADA: tablas, listas y formularios,
   *      que es donde comprimir aporta filas; la navegación y los botones siguen
   *      fuera porque ahí no aporta ninguna y sí come área táctil. La lista vive
   *      en tests/EspaciadoYDensidadTest.php. El piso de objetivo (punto 3) no se
   *      negocia en ningún componente de la lista.
  ```
  y al final del punto 2 (después de `:25`) se agregan estas dos líneas:

  ```
   *      Los únicos `--hf-` de espaciado son los doce de la escala y la densidad,
   *      declarados en las dos hojas; las tablas siguen con sus variables locales.
  ```
- `DESIGN.md:25-26`: «Son 65. Seis de marca, diecisiete invariantes de forma, tipografía y movimiento, y cuarenta y
  dos de tema.» pasa a «Son 77. Seis de marca, diecisiete invariantes de forma, tipografía y movimiento, doce de
  espaciado y densidad (también invariantes) y cuarenta y dos de tema.» (el resto del párrafo igual). En la tabla de
  invariantes, después de la fila «La línea» (`:57`), dos filas:

  ```
  | Espaciado | `--hf-esp-1` `--hf-esp-2` `--hf-esp-3` `--hf-esp-4` `--hf-esp-5` `--hf-esp-6` `--hf-esp-7` `--hf-esp-8` (ver «Espaciado») |
  | Densidad | `--hf-campo-py` `--hf-campo-px` `--hf-fila-py` `--hf-fila-px` (bajan con `[data-hf-densidad="compacta"]`; ver «Densidad») |
  ```
  (las secciones «Espaciado» y «Densidad» las escribe la tarea 2).
- No se toca ningún componente.

**Test (escribirlo primero) — `tests/EspaciadoYDensidadTest.php`:**

```php
<?php

/*
 * Espaciado y densidad (spec kit-multistack, decisión 9, opción A). La densidad
 * es global pero ACOTADA: la leen tablas, listas y formularios; nunca la
 * navegación ni los botones, porque ahí comprimir no aporta filas y sí come área
 * táctil. Solo rellenos: el objetivo táctil (24×24, 44×44 en pointer: coarse) y
 * la altura no se tocan. Reemplaza «el alcance es solo tabla» de
 * DensidadDeTablaTest, que cita la decisión anterior del juez.
 */

const ESCALA_Y_DENSIDAD = [
    '--hf-esp-1' => '2px', '--hf-esp-2' => '4px', '--hf-esp-3' => '6px', '--hf-esp-4' => '8px',
    '--hf-esp-5' => '12px', '--hf-esp-6' => '16px', '--hf-esp-7' => '24px', '--hf-esp-8' => '32px',
    '--hf-campo-py' => '10px', '--hf-campo-px' => '12px', '--hf-fila-py' => '8px', '--hf-fila-px' => '12px',
];

const DENSIDAD_COMPACTA = [
    '--hf-campo-py' => '6px', '--hf-campo-px' => '10px', '--hf-fila-py' => '4px', '--hf-fila-px' => '8px',
];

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

dataset('hojas con densidad', [
    'hefesto-ui.css' => ['ui'],
    'hefesto-ui-filament.css' => ['filament'],
]);

/** Las reglas sin media cuyo selector es exactamente el dado. */
function reglasConSelector(string $css, string $selector): array
{
    return array_values(array_filter(
        reglasDeHoja($css),
        fn (array $r): bool => $r['media'] === null && $r['selector'] === $selector
    ));
}

it('la escala y la densidad son invariantes: una vez, en :root, con su valor', function (string $hoja) {
    $css = (string) file_get_contents(rutaDeHoja($hoja));
    $raiz = [];

    foreach (reglasConSelector($css, ':root') as $r) {
        $raiz += declaracionesDe($r['cuerpo']);
    }

    $sinComentarios = (string) preg_replace('#/\*.*?\*/#s', '', $css);

    foreach (ESCALA_Y_DENSIDAD as $token => $valor) {
        expect($raiz[$token] ?? null)->toBe($valor, "{$hoja}: falta {$token}: {$valor} en el :root invariante.");
        expect(preg_match_all('/'.preg_quote($token, '/').'\s*:/', $sinComentarios))
            ->toBe(array_key_exists($token, DENSIDAD_COMPACTA) ? 2 : 1, "{$hoja}: {$token} se declara de más.");
    }

    foreach (bloquesDeTema() as $clave => $b) {
        // En el panel el claro vive en el `:root` invariante, que es justo donde
        // estos tokens TIENEN que estar (como en TipografiaYMarcaTest): se exceptúa.
        if ($b['hoja'] !== $hoja || $b['selector'] === ':root') {
            continue;
        }

        foreach (array_keys(ESCALA_Y_DENSIDAD) as $token) {
            expect(array_key_exists($token, $b['declaraciones']))
                ->toBeFalse("«{$clave}» redeclara {$token}: no es un token de tema.");
        }
    }
})->with('hojas con densidad');

it('el modo compacto solo baja rellenos, va tras los temas y antes del papel', function (string $hoja) {
    $css = (string) file_get_contents(rutaDeHoja($hoja));
    $compacta = reglasConSelector($css, '[data-hf-densidad="compacta"]');

    expect($compacta)->toHaveCount(1);
    expect(declaracionesDe($compacta[0]['cuerpo']))->toBe(DENSIDAD_COMPACTA);
    expect((bool) preg_match('/(^|[;{\s])(min-|max-)?(height|width|block-size|inline-size)\s*:/', $compacta[0]['cuerpo']))
        ->toBeFalse("{$hoja}: el modo compacto fija un tamaño; solo puede bajar rellenos.");

    $vistos = 0;

    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['hoja'] !== $hoja) {
            continue;
        }

        $vistos++;

        if ($b['tema'] === 'papel') {
            expect($compacta[0]['orden'])->toBeLessThan($b['orden'], "{$hoja}: la regla compacta va antes del papel.");
        } else {
            expect($compacta[0]['orden'])->toBeGreaterThan($b['orden'], "{$hoja}: la regla compacta va después de «{$clave}».");
        }
    }

    expect($vistos)->toBeGreaterThanOrEqual(3);

    // 0,1,0: un atributo, sin :root, clases ni ids.
    expect($compacta[0]['selector'])->toBe('[data-hf-densidad="compacta"]');
})->with('hojas con densidad');

it('las dos listas no se pisan y nombran componentes que existen', function () {
    expect(array_values(array_intersect(DENSIDAD_PERMITIDA, DENSIDAD_VETADA)))->toBe([]);

    foreach ([...DENSIDAD_PERMITIDA, ...DENSIDAD_VETADA] as $nombre) {
        expect(file_exists(__DIR__."/../resources/views/components/{$nombre}.blade.php"))
            ->toBeTrue("No existe el componente «{$nombre}».");
    }
});

it('solo la lista cerrada lee la densidad', function () {
    $lectores = [];

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $vista) {
        $nombre = basename($vista, '.blade.php');
        $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', (string) file_get_contents($vista));
        $fuente = (string) preg_replace('#/\*.*?\*/#s', '', $fuente);

        $lee = str_contains($fuente, 'data-hf-densidad')
            || preg_match('/\$densidad\b/', $fuente) === 1
            || preg_match('/var\(\s*--hf-(campo|fila)-p[xy]/', $fuente) === 1;

        if ($lee && ! in_array($nombre, DENSIDAD_PERMITIDA, true)) {
            $lectores[] = $nombre;
        }
    }

    expect($lectores)->toBe(
        [],
        'Leen la densidad sin estar en la lista cerrada (navegación y botones quedan fuera por el área táctil): '.implode(', ', $lectores)
    );
});

it('la lista vetada cubre lo que se navega y lo que se pulsa', function () {
    foreach (['button', 'nav-item', 'sidebar', 'topbar', 'tabs', 'pagination', 'dropdown-item'] as $imprescindible) {
        expect(DENSIDAD_VETADA)->toContain($imprescindible);
    }
});

it('DensidadDeTablaTest ya no limita la densidad a las tablas y cita las dos decisiones', function () {
    $candado = (string) file_get_contents(__DIR__.'/DensidadDeTablaTest.php');

    expect(str_contains($candado, 'el alcance es solo tabla'))->toBeFalse('Sigue la prueba «el alcance es solo tabla».');
    expect($candado)->toContain('LISTA CERRADA')
        ->toContain('decisión 9')
        ->toContain('El juez bajó la ficha `densidad`')
        ->toContain('tests/EspaciadoYDensidadTest.php');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-densidad-acotada 1 --rojo 'vendor/bin/pest tests/EspaciadoYDensidadTest.php --fail-on-incomplete --fail-on-skipped'`
  → fallan «la escala y la densidad son invariantes» (las dos hojas), «el modo compacto…» (las dos) y «DensidadDeTablaTest
  ya no limita…». «Las dos listas…», «solo la lista cerrada…» y «la lista vetada…» salen verdes desde el principio:
  son candados, se dice en el commit.
- Verde: `bash $S/verificar.sh kit-densidad-acotada 1 'vendor/bin/pest tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php tests/TipografiaYMarcaTest.php tests/TemaFilamentTest.php tests/TokensEsperadosTest.php tests/TokensDeTemaTest.php tests/EspecificidadDeTemaTest.php tests/TokensEnCapasTest.php tests/TemaForjaTest.php tests/ArchivosDePruebaIndependientesTest.php --exclude-filter "genera el banco|Chromium y Firefox|reja de accesibilidad" --fail-on-incomplete --fail-on-skipped'`
  → 96 pruebas, 0 fallos, 0 saltadas (medido por el arquitecto en una copia de `42dddbc` con este contrato aplicado:
  96 passed, 2026 assertions). El filtro excluye solo las tres de `DensidadDeTablaTest` del diagnóstico (ningún otro
  archivo de la lista tiene pruebas con esos nombres).

**Criterios de aceptación:** pruebas en verde; `git diff --stat` no muestra ningún archivo de
`resources/views/components/`; `DensidadDeTablaTest` pierde exactamente una prueba y conserva las demás sin cambios;
en las hojas solo hay líneas agregadas.

**Commit:** `git commit --only -- resources/css/hefesto-ui.css resources/css/hefesto-ui-filament.css tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php DESIGN.md`
con `feat(tokens): escala de espaciado y densidad acotada a tablas, listas y formularios`.

## Tarea 2 — Documentación: «Espaciado» y «Densidad» en DESIGN, README y CHANGELOG

**Archivos:** `DESIGN.md`, `README.md`, `CHANGELOG.md`, `tests/DocumentacionDeDensidadTest.php` (nuevo).

**Contrato:**

- `DESIGN.md`: dos subsecciones nuevas al final de «## 2. El catálogo de tokens», después de «### La línea» y antes
  de «## 3. La jerarquía de tema» (`:111`). Texto de referencia (puede ajustarse la prosa, no las listas, los valores
  ni las cadenas que mira la prueba):

```markdown
### Espaciado

La escala de espaciado del kit, invariante (igual en los dos temas y en las dos hojas):

| Paso | Valor | Uso típico |
|---|---|---|
| `--hf-esp-1` | 2px | separación mínima entre icono y texto |
| `--hf-esp-2` | 4px | dentro de una insignia o un chip |
| `--hf-esp-3` | 6px | entre etiqueta y campo |
| `--hf-esp-4` | 8px | entre controles de un grupo |
| `--hf-esp-5` | 12px | relleno de una tarjeta compacta |
| `--hf-esp-6` | 16px | relleno de una tarjeta o sección |
| `--hf-esp-7` | 24px | entre bloques de una pantalla |
| `--hf-esp-8` | 32px | entre secciones grandes |

Los componentes escriben hoy sus `px` sueltos; migran a la escala en sus olas, componente por
componente y cada una con su banco de navegador. Este contrato solo la declara.

### Densidad

Cuatro tokens de **relleno** (decisión 9 de la spec kit-multistack, opción A): `--hf-campo-py`
(10px), `--hf-campo-px` (12px), `--hf-fila-py` (8px) y `--hf-fila-px` (12px).
`[data-hf-densidad="compacta"]` los baja a 6px, 10px, 4px y 8px. El atributo lo pinta el
**anfitrión** en `<html>`, desde una cookie leída en servidor; el paquete no lee cookies.

El juez había bajado la ficha `densidad` (modo compacto global) a «tabla y solo tabla». La decisión 9
la amplía a una **lista cerrada** (la de `tests/EspaciadoYDensidadTest.php`, copiada tal cual):

- **Pueden leerla** (tablas, listas y formularios, donde comprimir aporta filas): `data-table`,
  `sortable-table`, `table-header`, `record-list`, `record-item`, `description-list`,
  `description-item`, `timeline`, `field`, `input`, `input-password`, `select`, `textarea`,
  `combobox`, `date-input`, `rut-input`, `otp-input`, `checkbox`, `checkbox-group`, `radio-group`,
  `switch`, `segmented`, `file-dropzone`, `filter-bar`, `formulario-seccion`, `formulario-tramite`.
- **Nunca la leen** (navegación y botones: comprimir no aporta ninguna fila y sí come área
  táctil): `button`, `nav-item`, `nav-grupo`, `nav-menu`, `nav-section`, `sidebar`, `topbar`,
  `tabs`, `tabs-ruta`, `breadcrumb`, `pagination`, `dropdown`, `dropdown-item`, `command-palette`,
  `stepper`, `bulk-bar`.

Reglas que no se negocian en ningún componente de la lista:

- **Solo rellenos, nunca alturas**: nada de `height` fija; `padding-block` y, si hace falta,
  `min-height`, para no romper WCAG 1.4.12 (espaciado de texto) cuando el usuario fuerza
  `line-height: 1.5`.
- **El objetivo no encoge**: todo control mide al menos 24×24 (WCAG 2.2 AA 2.5.8) y 44×44 bajo
  `pointer: coarse`, también en compacto.
- `data-table` y `sortable-table` conservan sus variables locales (`--mdt-*`, `--mst-*`) y su
  prop `densidad`; adoptan estos tokens cuando su rama lo decida.

Hoy ningún componente lee los cuatro tokens: declararlos no cambia nada que se pinte.
```
  Las dos listas son **copia exacta** de `DENSIDAD_PERMITIDA` y `DENSIDAD_VETADA` de la prueba de la tarea 1.
- `README.md`, en «### CSS», después del bloque de `vendor:publish` (`:72-74`), un párrafo:
  «Escala de espaciado (`--hf-esp-1` … `--hf-esp-8`) y densidad compacta (`[data-hf-densidad="compacta"]` en
  `<html>`, solo tablas, listas y formularios): ver «Espaciado» y «Densidad» de `DESIGN.md`.»
- `CHANGELOG.md`, bajo `## [Sin publicar]`, primer punto de `### Agregado` (`:48`): «Escala de espaciado
  `--hf-esp-1…8` y tokens de densidad `--hf-campo-*`/`--hf-fila-*` con modo `[data-hf-densidad="compacta"]`, en las
  dos hojas, acotado a tablas, listas y formularios (lista cerrada en `tests/EspaciadoYDensidadTest.php`). Sin cambio
  visual: ningún componente los lee todavía.» (la tarea 3 le agrega el banco).

**Test (escribirlo primero) — `tests/DocumentacionDeDensidadTest.php`:**

```php
<?php

/*
 * DESIGN.md documenta la escala y la densidad con la MISMA lista cerrada que
 * vigila tests/EspaciadoYDensidadTest.php (kit-densidad-acotada, tarea 2). Si
 * alguien amplía la lista en la prueba y no en el documento, esto falla.
 */

/** El cuerpo de la sección de DESIGN.md cuyo título contiene `$titulo`, hasta el siguiente título. */
function seccionDeDesign(string $titulo): string
{
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');

    expect(preg_match('/^###? [^\n]*'.preg_quote($titulo, '/').'[^\n]*\n(.*?)(?=^##|\z)/ms', $design, $m))
        ->toBe(1, "DESIGN.md no tiene la sección «{$titulo}».");

    return $m[1];
}

/** Las constantes de lista de la prueba de densidad, leídas del fuente (los archivos de prueba son independientes). */
function listaDeLaPrueba(string $constante): array
{
    $fuente = (string) file_get_contents(__DIR__.'/EspaciadoYDensidadTest.php');

    expect(preg_match('/const '.$constante.' = \[(.*?)\];/s', $fuente, $m))->toBe(1, "No encuentro {$constante}.");
    preg_match_all("/'([a-z-]+)'/", $m[1], $nombres);

    return $nombres[1];
}

it('«Espaciado» nombra los ocho pasos con su valor', function () {
    $seccion = seccionDeDesign('Espaciado');

    foreach (['1' => '2px', '2' => '4px', '3' => '6px', '4' => '8px', '5' => '12px', '6' => '16px', '7' => '24px', '8' => '32px'] as $paso => $valor) {
        expect((bool) preg_match('/`--hf-esp-'.$paso.'`[^\n]*'.preg_quote($valor, '/').'/', $seccion))
            ->toBeTrue("«Espaciado» no dice `--hf-esp-{$paso}` = {$valor} en la misma línea.");
    }
});

it('«Densidad» trae las dos listas completas, el piso táctil y la regla de las alturas', function () {
    $seccion = seccionDeDesign('Densidad');
    $permitida = listaDeLaPrueba('DENSIDAD_PERMITIDA');
    $vetada = listaDeLaPrueba('DENSIDAD_VETADA');

    expect(count($permitida))->toBeGreaterThan(20);
    expect(count($vetada))->toBeGreaterThan(10);

    foreach ([...$permitida, ...$vetada] as $componente) {
        expect(str_contains($seccion, '`'.$componente.'`'))->toBeTrue("«Densidad» no nombra `{$componente}`.");
    }

    foreach (['data-hf-densidad="compacta"', '24×24', '44×44', '1.4.12', 'decisión 9', '`--hf-campo-py`', '`--hf-fila-px`'] as $pieza) {
        expect(str_contains($seccion, $pieza))->toBeTrue("«Densidad» no dice «{$pieza}».");
    }
});

it('el README apunta a «Densidad» de DESIGN.md', function () {
    $readme = (string) file_get_contents(__DIR__.'/../README.md');

    expect(str_contains($readme, '--hf-esp-'))->toBeTrue('El README no nombra la escala --hf-esp-*.');
    expect(str_contains($readme, '«Densidad» de `DESIGN.md`'))->toBeTrue('El README no apunta a «Densidad» de DESIGN.md.');
});

it('el CHANGELOG lo anuncia bajo Sin publicar', function () {
    $changelog = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');

    expect(preg_match('/^## \[Sin publicar\]\n(.*?)(?=^## \[)/ms', $changelog, $m))->toBe(1);
    expect(str_contains($m[1], '--hf-esp-'))->toBeTrue('El CHANGELOG no anuncia la escala bajo [Sin publicar].');
    expect(str_contains($m[1], 'data-hf-densidad'))->toBeTrue('El CHANGELOG no anuncia la densidad bajo [Sin publicar].');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-densidad-acotada 2 --rojo 'vendor/bin/pest tests/DocumentacionDeDensidadTest.php --fail-on-incomplete --fail-on-skipped'`
  → las cuatro fallan (medido: 4 failed sobre la tarea 1 aplicada).
- Verde: `bash $S/verificar.sh kit-densidad-acotada 2 'vendor/bin/pest tests/DocumentacionDeDensidadTest.php tests/TipografiaYMarcaTest.php tests/EspaciadoYDensidadTest.php --fail-on-incomplete --fail-on-skipped'`
  → 25 pruebas, 0 fallos, 0 saltadas (medido en la copia: 25 passed, 506 assertions). Incluye el conteo «Son N.» y que
  `DESIGN.md` nombre cada token.

**Criterios de aceptación:** pruebas en verde; DESIGN dice el número real; las listas del documento y de la prueba
coinciden; el README no promete nada que el paquete no haga (el atributo lo pinta el anfitrión).

**Commit:** `git commit --only -- DESIGN.md README.md CHANGELOG.md tests/DocumentacionDeDensidadTest.php` con
`docs(densidad): escala de espaciado y densidad acotada en DESIGN, README y CHANGELOG`.

## Tarea 3 — Banco de navegador: los tokens ganan en las dos hojas y el compacto se captura

**Archivos:** `tests/EspaciadoYDensidadNavegadorTest.php` (nuevo), `tests/navegador/espaciado-y-densidad.py` (nuevo),
`.github/workflows/bancos-navegador.yml` (**una línea** en `paths:`), `CHANGELOG.md` (un punto).

**Contrato:**

- El banco sigue el patrón de `tests/navegador/linea-original.py` y `tests/LineaOriginalNavegadorTest.php`: banco
  estático en `build/espaciado-y-densidad/` (ignorado por git), generado por Pest con Blade; guion Playwright con
  servidor local, `Registro` con `OK …`/`FALLA …`, `TimeoutError` como fallo, cada contexto y navegador cerrados en
  `finally`, `TOTAL OK <n>` al final, salida 0/1/2.
- Ocho páginas: `ui-oscuro` (sin atributo), `ui-claro` (`data-hf-theme="light"`), `filament-claro` (`class="fi"`),
  `filament-oscuro` (`class="fi dark"`), cada una `-comoda` y `-compacta` (`data-hf-densidad="compacta"` en
  `<html>`). Las `ui-*` cargan `hefesto-ui.css`; las `filament-*`, solo `hefesto-ui-filament.css` (sin el CSS de
  Filament: el banco no se salta por falta de `vendor/filament/filament/dist/theme.css`). Contenido real:
  `<x-hefesto::button id="v-boton">` y `<x-hefesto::input id="v-campo">`.
- Mide, en Chromium y Firefox, a 1440 y 390: los 12 tokens en `<html>` (`getPropertyValue`) con su valor cómodo o
  compacto; el botón con la misma caja en cómoda y compacta; sin desborde a 390; consola sin errores. 224 mediciones
  por motor. Con `--capturas`, Chromium guarda `<página>-<ancho>.png` (16 capturas: claro y oscuro de cada hoja × 1440
  y 390 × cómoda y compacta), que suben en el artefacto `bancos-navegador` (`build/**/capturas/`).
- `.github/workflows/bancos-navegador.yml`: en `paths:`, después de `- 'tests/DialogoDeConfirmacionTest.php'` (`:37`),
  la línea `      - 'tests/EspaciadoYDensidadNavegadorTest.php'`. Nada más del workflow cambia.
- `CHANGELOG.md`, en el punto de la tarea 2, se agrega al final: «Banco `tests/navegador/espaciado-y-densidad.py`
  (`EspaciadoYDensidadNavegadorTest`, grupo `bancos`) con capturas claro/oscuro × 1440/390 de las dos hojas.»

**Test (escribirlo primero) — `tests/EspaciadoYDensidadNavegadorTest.php`:**

```php
<?php

use Illuminate\Support\Facades\Blade;

uses()->group('bancos');

/*
 * ESPACIADO Y DENSIDAD, MEDIDOS EN EL NAVEGADOR (kit-densidad-acotada, tarea 3).
 *
 * EspaciadoYDensidadTest lee el texto de las hojas; esto mide qué valor GANA en
 * un navegador real: los doce tokens en `<html>` de las dos hojas y los dos
 * temas, el modo compacto pintado por el anfitrión y el botón (lista vetada)
 * igual con y sin él. Con capturas claro/oscuro × 1440/390 de cada hoja, cómoda
 * y compacta, para el artefacto «bancos-navegador». Banco estático en
 * build/espaciado-y-densidad/ (ignorado por git), recorrido por
 * tests/navegador/espaciado-y-densidad.py. Se SALTA —no se finge— sin
 * .venv-a11y/bin/python.
 */

function pythonDelEspaciado(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

/** Las páginas del banco: `nombre => [atributos del <html>, hoja]`. */
function paginasDelEspaciado(): array
{
    $bases = [
        'ui-oscuro' => ['', 'ui'],
        'ui-claro' => [' data-hf-theme="light"', 'ui'],
        'filament-claro' => [' class="fi"', 'filament'],
        'filament-oscuro' => [' class="fi dark"', 'filament'],
    ];
    $paginas = [];

    foreach ($bases as $base => [$atributos, $hoja]) {
        $paginas[$base.'-comoda'] = [$atributos, $hoja];
        $paginas[$base.'-compacta'] = [$atributos.' data-hf-densidad="compacta"', $hoja];
    }

    return $paginas;
}

it('genera el banco en build/espaciado-y-densidad/', function () {
    $dir = __DIR__.'/../build/espaciado-y-densidad';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $contenido = Blade::render(
        '<p style="margin:0 0 var(--hf-esp-6);color:var(--hf-text)">Registro de clientes</p>'
        .'<x-hefesto::button id="v-boton">Guardar</x-hefesto::button>'
        .'<x-hefesto::input id="v-campo" name="rut" label="RUT" />'
    );

    foreach (paginasDelEspaciado() as $nombre => [$atributos, $hoja]) {
        $css = $hoja === 'ui' ? cssHefestoUi() : cssHefestoUiFilament();

        file_put_contents($dir.'/'.$nombre.'.html', '<!doctype html><html lang="es"'.$atributos.'><head><meta charset="utf-8">'
            .'<meta name="viewport" content="width=device-width,initial-scale=1"><title>Banco espaciado — '.e($nombre).'</title>'
            .'<style>'.$css.'</style>'
            .'<style>body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}'
            .'section{padding:var(--hf-esp-6);background:var(--hf-surface)}</style>'
            .'</head><body><main><section>'.$contenido.'</section></main></body></html>');
    }

    foreach (array_keys(paginasDelEspaciado()) as $nombre) {
        $escrito = (string) file_get_contents($dir.'/'.$nombre.'.html');

        expect(str_contains($escrito, 'id="v-boton"'))->toBeTrue("El banco {$nombre} no trae #v-boton.");
        expect(str_contains($escrito, '[data-hf-densidad="compacta"]'))->toBeTrue("El banco {$nombre} no trae la regla compacta de su hoja.");
        expect(str_contains($escrito, 'data-hf-densidad="compacta"><head>'))
            ->toBe(str_ends_with($nombre, '-compacta'), "El <html> de {$nombre} no lleva la densidad que dice su nombre.");
    }
});

it('en Chromium y Firefox: los tokens resuelven, el compacto baja solo rellenos y el botón no cambia', function () {
    $python = pythonDelEspaciado();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: el banco se salta, no se da por hecho.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/espaciado-y-densidad.py').' '
        .escapeshellarg(__DIR__.'/../build/espaciado-y-densidad').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/espaciado-y-densidad/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "El banco de espaciado y densidad falló:\n".$salida);
    expect((bool) preg_match('/TOTAL OK (\d+)/', $salida, $m))->toBeTrue("El banco no informó su total:\n".$salida);
    // 224 mediciones por motor (4 páginas base × 1440/390 × cómoda/compacta): nunca un número fijo de navegadores (LECCIÓN 19).
    expect((int) $m[1])->toBeGreaterThanOrEqual(224 * count(motoresDeBancos()), "El banco midió muy poco:\n".$salida);

    // Las capturas las saca Chromium; el workflow siempre lo incluye.
    if (in_array('chromium', motoresDeBancos(), true)) {
        foreach (array_keys(paginasDelEspaciado()) as $nombre) {
            foreach ([1440, 390] as $ancho) {
                expect(is_file(__DIR__."/../build/espaciado-y-densidad/capturas/{$nombre}-{$ancho}.png"))->toBeTrue("Falta la captura {$nombre}-{$ancho}.");
            }
        }
    }
});

/*
 * Candado estático: el constructor no abre navegador y `ci.yml` no instala
 * .venv-a11y, así que ahí el caso anterior se salta; lo corre
 * `bancos-navegador.yml` en el PR, con --fail-on-skipped. Esto corre siempre.
 */
it('el banco de espaciado y densidad existe, mide lo pedido y se cierra solo (candado estático)', function () {
    $ruta = __DIR__.'/navegador/espaciado-y-densidad.py';

    expect(is_file($ruta))->toBeTrue('Falta tests/navegador/espaciado-y-densidad.py.');

    $py = (string) file_get_contents($ruta);

    foreach (['firefox', 'getPropertyValue', '--hf-esp-8', '--hf-fila-px', 'data-hf-densidad', '#v-boton', 'scrollWidth', 'TimeoutError', 'finally', 'TOTAL OK', '--capturas', '1440', '390'] as $pieza) {
        expect(str_contains($py, $pieza))->toBeTrue("espaciado-y-densidad.py no contiene «{$pieza}».");
    }

    expect(preg_match('/^from lanzamiento import motores_activos, opciones_de_lanzamiento$/m', $py))->toBe(1);
    expect(preg_match_all('/\.launch\(/', $py))->toBeGreaterThan(0)
        ->toBe(preg_match_all('/\.launch\(\*\*opciones_de_lanzamiento\(/', $py));
    expect(preg_match_all('/\(\s*"chromium"\s*,\s*"firefox"\s*\)/', $py))->toBeGreaterThan(0)
        ->toBe(preg_match_all('/motores_activos\(\(\s*"chromium"\s*,\s*"firefox"\s*\)\)/', $py));

    foreach (['ui-oscuro', 'ui-claro', 'filament-claro', 'filament-oscuro'] as $base) {
        expect(str_contains($py, '"'.$base.'"'))->toBeTrue("espaciado-y-densidad.py no recorre {$base}.");
    }

    expect(preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", (string) file_get_contents(__FILE__)))->toBe(1);
    expect(str_contains((string) file_get_contents(__DIR__.'/../.github/workflows/bancos-navegador.yml'), "- 'tests/EspaciadoYDensidadNavegadorTest.php'"))
        ->toBeTrue('El workflow de los bancos no se dispara con este archivo.');
});
```

**Banco — `tests/navegador/espaciado-y-densidad.py`:**

```python
#!/usr/bin/env python3
"""Espaciado y densidad acotada, medidos en el navegador.

    .venv-a11y/bin/python tests/navegador/espaciado-y-densidad.py [build/espaciado-y-densidad] [--capturas DIR]

La corre `tests/EspaciadoYDensidadNavegadorTest.php` después de generar el banco
(y se salta sin `.venv-a11y`). Las pruebas de Pest leen el TEXTO de las hojas;
lo que solo se ve acá es qué valor GANA en un navegador real:

  · los doce tokens (`--hf-esp-1…8`, `--hf-campo-*`, `--hf-fila-*`) resuelven
    en `<html>` a su valor en las dos hojas y en los dos temas;
  · con `<html data-hf-densidad="compacta">` bajan los cuatro rellenos y la
    escala no se mueve (la regla compacta le gana al `:root` por orden);
  · el botón (lista vetada) mide lo mismo con y sin el modo compacto;
  · a 390 px sin desborde horizontal; sin errores de consola.

Con `--capturas`, Chromium guarda cada página × 1440/390 (claro y oscuro de
cada hoja, cómoda y compacta). Cada medición imprime `OK …`; un fallo (también
un TimeoutError) se anota y al final se listan todos. La salida termina con
`TOTAL OK <n>`. Devuelve 0 si todo pasa, 1 con fallos y 2 si el banco no está.
"""
from __future__ import annotations

import argparse
import sys
import threading
from functools import partial
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

from lanzamiento import motores_activos, opciones_de_lanzamiento

RAIZ = Path(__file__).resolve().parent.parent.parent
BANCO_POR_DEFECTO = RAIZ / "build" / "espaciado-y-densidad"
NAVEGADORES = motores_activos(("chromium", "firefox"))
ANCHOS = {1440: {"width": 1440, "height": 900}, 390: {"width": 390, "height": 844}}

# Página base → esquema de color con que se abre (el tema lo fija la página).
BASES = {"ui-oscuro": "dark", "ui-claro": "light", "filament-claro": "light", "filament-oscuro": "dark"}
DENSIDADES = ("comoda", "compacta")

ESCALA = {
    "--hf-esp-1": "2px", "--hf-esp-2": "4px", "--hf-esp-3": "6px", "--hf-esp-4": "8px",
    "--hf-esp-5": "12px", "--hf-esp-6": "16px", "--hf-esp-7": "24px", "--hf-esp-8": "32px",
    "--hf-campo-py": "10px", "--hf-campo-px": "12px", "--hf-fila-py": "8px", "--hf-fila-px": "12px",
}
COMPACTA = {"--hf-campo-py": "6px", "--hf-campo-px": "10px", "--hf-fila-py": "4px", "--hf-fila-px": "8px"}

SONDA_TOKENS = """
nombres => {
  const c = getComputedStyle(document.documentElement);
  return Object.fromEntries(nombres.map(n => [n, c.getPropertyValue(n).trim()]));
}
"""


class Servidor(SimpleHTTPRequestHandler):
    def log_message(self, *args):  # silencio: el resumen es lo único que se imprime
        pass


def servir(carpeta: Path) -> tuple[ThreadingHTTPServer, str]:
    servidor = ThreadingHTTPServer(("127.0.0.1", 0), partial(Servidor, directory=str(carpeta)))
    threading.Thread(target=servidor.serve_forever, daemon=True).start()
    return servidor, f"http://127.0.0.1:{servidor.server_address[1]}"


class Registro:
    def __init__(self) -> None:
        self.ok = 0
        self.fallos: list[str] = []

    def comprobar(self, condicion: bool, etiqueta: str, detalle: str) -> None:
        if condicion:
            self.ok += 1
            print(f"OK {etiqueta}: {detalle}")
        else:
            self.fallos.append(f"{etiqueta}: {detalle}")
            print(f"FALLA {etiqueta}: {detalle}")


def caja(pagina, selector: str) -> dict[str, float]:
    el = pagina.query_selector(selector)
    if el is None:
        raise LookupError(f"no está {selector}")
    return el.evaluate("e => { const r = e.getBoundingClientRect(); return {ancho: r.width, alto: r.height}; }")


def recorrer(navegador, motor: str, base: str, raiz: str, ancho: int, capturas: Path | None, reg: Registro) -> None:
    from playwright.sync_api import TimeoutError as PlaywrightTimeoutError

    contexto = navegador.new_context(viewport=ANCHOS[ancho], color_scheme=BASES[raiz], reduced_motion="reduce")
    botones: dict[str, dict[str, float]] = {}
    try:
        for densidad in DENSIDADES:
            nombre = f"{raiz}-{densidad}"
            etiqueta = f"{nombre} [{motor} {ancho}]"
            pagina = contexto.new_page()
            errores: list[str] = []
            pagina.on("console", lambda m: errores.append(m.text) if m.type == "error" else None)
            pagina.on("pageerror", lambda e: errores.append(str(e)))
            pagina.goto(f"{base}/{nombre}.html", wait_until="load")

            esperado = dict(ESCALA, **(COMPACTA if densidad == "compacta" else {}))
            leidos = pagina.evaluate(SONDA_TOKENS, list(esperado))
            for token, valor in esperado.items():
                reg.comprobar(leidos.get(token) == valor, f"{etiqueta} {token}", f"{leidos.get(token)!r} (esperado {valor})")

            botones[densidad] = caja(pagina, "#v-boton")
            if ancho == 390:
                d = pagina.evaluate("() => ({ancho: document.documentElement.scrollWidth, ventana: innerWidth})")
                reg.comprobar(d["ancho"] <= d["ventana"], f"{etiqueta} sin desborde", f"scrollWidth {d['ancho']} ≤ {d['ventana']}")
            if capturas is not None:
                pagina.evaluate("() => document.activeElement && document.activeElement.blur()")
                pagina.screenshot(path=str(capturas / f"{nombre}-{ancho}.png"), full_page=True)
            reg.comprobar(errores == [], f"{etiqueta} consola", "; ".join(errores) or "sin errores")
            pagina.close()

        c, k = botones["comoda"], botones["compacta"]
        igual = abs(c["ancho"] - k["ancho"]) < 0.5 and abs(c["alto"] - k["alto"]) < 0.5
        reg.comprobar(igual, f"{raiz} [{motor} {ancho}] botón igual en compacto", f"{c} → {k}")
    except PlaywrightTimeoutError as e:
        reg.comprobar(False, f"{raiz} [{motor} {ancho}] tiempo", f"TimeoutError: {e}")
    except LookupError as e:
        reg.comprobar(False, f"{raiz} [{motor} {ancho}] banco", str(e))
    finally:
        contexto.close()


def main(argv: list[str]) -> int:
    parser = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    parser.add_argument("banco", nargs="?", default=str(BANCO_POR_DEFECTO))
    parser.add_argument("--capturas", default=None)
    args = parser.parse_args(argv[1:])

    carpeta = Path(args.banco).resolve()
    if not all((carpeta / f"{r}-{d}.html").is_file() for r in BASES for d in DENSIDADES):
        print(f"Banco incompleto en {carpeta}: genera primero `vendor/bin/pest tests/EspaciadoYDensidadNavegadorTest.php`.")
        return 2

    capturas = Path(args.capturas).resolve() if args.capturas else None
    if capturas is not None:
        capturas.mkdir(parents=True, exist_ok=True)

    from playwright.sync_api import sync_playwright

    reg = Registro()
    servidor, base = servir(carpeta)
    try:
        with sync_playwright() as pw:
            for motor in NAVEGADORES:
                navegador = getattr(pw, motor).launch(**opciones_de_lanzamiento(motor))
                try:
                    for raiz in BASES:
                        for ancho in ANCHOS:
                            recorrer(navegador, motor, base, raiz, ancho, capturas if motor == "chromium" else None, reg)
                finally:
                    navegador.close()
    finally:
        servidor.shutdown()

    if reg.fallos:
        print(f"\n{len(reg.fallos)} fallo(s):")
        for f in reg.fallos:
            print(f"  - {f}")
    print(f"TOTAL OK {reg.ok}")
    return 1 if reg.fallos else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

**Verificación (local: el caso de navegador se excluye por nombre; lo mide el job de bancos del PR):**

- Rojo: `bash $S/verificar.sh kit-densidad-acotada 3 --rojo 'vendor/bin/pest tests/EspaciadoYDensidadNavegadorTest.php --exclude-filter "en Chromium y Firefox" --fail-on-incomplete --fail-on-skipped'`
  → falla el candado estático (falta el `.py` y la línea del workflow); el generador pasa porque la tarea 1 ya puso la
  regla compacta (medido: 1 failed, 1 passed).
- Verde: `bash $S/verificar.sh kit-densidad-acotada 3 'vendor/bin/pest tests/EspaciadoYDensidadNavegadorTest.php tests/BancosDeNavegadorEnCiTest.php tests/SinSaltasSinMotivoTest.php tests/ArchivosDePruebaIndependientesTest.php --exclude-filter "en Chromium y Firefox" --fail-on-incomplete --fail-on-skipped'`
  → 21 pruebas, 0 fallos, 0 saltadas (medido en la copia: 21 passed, 143 assertions).
- `bash $S/verificar.sh kit-densidad-acotada 3 'python3 -c "import ast; ast.parse(open(\"tests/navegador/espaciado-y-densidad.py\").read())"'`
  → sin salida: el guion es Python válido (no lo ejecuta, no abre navegador ni deja `__pycache__`).

**Criterios de aceptación:** candado estático y generador en verde; el workflow cambia en una sola línea; ningún
banco existente se edita; el caso de navegador queda escrito con el umbral `224 * count(motoresDeBancos())`.

**Commit:** `git commit --only -- tests/EspaciadoYDensidadNavegadorTest.php tests/navegador/espaciado-y-densidad.py .github/workflows/bancos-navegador.yml CHANGELOG.md`
con `test(navegador): banco de espaciado y densidad con capturas en las dos hojas`.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-densidad-acotada/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-densidad-acotada final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-densidad-acotada final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-densidad-acotada final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (remoto, tras empujar la rama del PR #26 contra `develop`):**

El número real (#26) quedó puesto antes de sellar (LECCIONES 21 y 23).

- `bash $S/verificar.sh kit-densidad-acotada final 'gh pr checks 26 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 26 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 26 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → al menos un check y todos en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0; una lista vacía
  tampoco), con el `headRefOid` del PR igual a `git rev-parse HEAD`. HEAD empujado antes; esperar a que aparezcan los
  checks; un rojo remoto solo con checks terminados; al pedir el merge, el log del final muestra la lista de checks.
- Los checks son `ci.yml` (`composer install`, `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y
  `vendor/bin/pest` completo, donde los casos de navegador se saltan sin `.venv-a11y`) y `bancos-navegador.yml` (se
  dispara por `resources/**`, `tests/DensidadDeTablaTest.php` y el archivo nuevo: `vendor/bin/pest --group=bancos
  --fail-on-skipped` con Chromium hacia `develop`). Ahí corren `EspaciadoYDensidadNavegadorTest` (las 16 capturas del
  compacto), `DensidadDeTablaTest` (sus cuatro páginas, dos con `data-hf-densidad="compacta"` en `<html>`, ahora con la
  regla compacta de la hoja: las tablas no la leen y no deben cambiar) y `LineaOriginalNavegadorTest` (capturas
  claro/oscuro × 1440/390 de las dos hojas con los tokens nuevos). Firefox se mide al llevar `develop` a `main`.
- Antes de pedir el merge: ningún bloque verde de `verificacion.txt` con «(0 assertions)» (patrón exacto con
  paréntesis, LECCIONES 24), y el artefacto `bancos-navegador` del PR trae `build/espaciado-y-densidad/capturas/`.

**Criterios de aceptación del plan:** los 12 tokens existen una vez en el `:root` invariante de cada hoja con su valor;
la regla compacta baja solo los cuatro rellenos, va tras los temas y antes del papel en las dos hojas y gana en el
navegador; solo la lista cerrada lee la densidad; `DESIGN.md` dice 77 y documenta las dos listas iguales a la prueba;
ningún token existente se renombró, borró ni cambió de valor; ninguna aserción existente se debilitó salvo la prueba
de alcance que la decisión 9 reemplaza; el job `Bancos de navegador` del PR en verde sin pruebas saltadas y con las
capturas en el artefacto.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma (este plan no trae `## Docker permitido`).
- Prohibido inspeccionar procesos, contenedores o servicios ajenos (`ps`, `pgrep`, `docker inspect`, `systemctl`
  sobre lo que no lanzó el propio constructor).
- Prohibido leer `.env`, variables de entorno, credenciales o llaves (de este repo, de otros repos, servicios o
  usuarios); `HF_BANCOS_MOTORES` no se fija ni se lee a mano en local.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`; nunca se edita a mano.
- En local, solo los comandos literales de cada tarea, siempre por `verificar.sh`: sin suite completa, sin PHPStan
  completo, sin builds (`npm run …`, `npm install`), sin `carga-segura` ni cambiar su cupo (`CARGA_MAX_*`), sin navegador
  ni Playwright (no se ejecuta `espaciado-y-densidad.py`), sin `npm run a11y:instalar` ni crear `.venv-a11y` o
  `node_modules`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Commits locales con `git commit --only -- <rutas>`, mensajes en español, sin `Co-Authored-By` ni ninguna atribución
  a una IA.

## Fuera de alcance

- **Trabajo ya en develop o en #25 que este plan no edita:** `data-table.blade.php`, `sortable-table.blade.php`,
  `otp-input.blade.php`, `spinner.blade.php`, `src/Support/CssSeguro.php`, `tests/EstilosEnLineaGuardaTest.php`,
  `tests/Helpers/*`, `tests/navegador/lanzamiento.py`, los bancos existentes (`densidad-de-tabla.py`,
  `linea-original.py`) y sus pruebas, `tests/BancosDeNavegadorEnCiTest.php` y del workflow todo salvo la línea de la
  tarea 3. Las tablas y `otp-input` solo se **nombran** en la lista permitida. Si la rama de las tablas también edita
  `tests/DensidadDeTablaTest.php`, el conflicto esperado es solo en la cabecera y en la prueba borrada: se rebasa
  conservando sus cambios de los puntos 2–4 y aplicando el punto 1 de este plan.
- Que un componente consuma los tokens nuevos (lo hacen las olas del kit al migrar formularios y listas; cada una
  trae su banco y, al hacerlo, revisa este banco). Pintar el atributo desde la cookie (decisión 7 de la spec: es del
  anfitrión; el paquete no lee cookies).
- Cambiar cualquier color o token de `kit-linea-original`; renombrar o borrar un token.
- **Versión y tag:** la entrada queda bajo `## [Sin publicar]`; no se edita `composer.json` ni se crea tag (el tag lo
  pone César tras el merge verificado).
- El constructor no hace push, PR ni merge (los hace el arquitecto tras la tarea final). `.githooks/` y `.env` no se
  tocan. `CHANGELOG.md` solo bajo `## [Sin publicar]`. `vendor/` del worktree es prestado: no se actualiza ni se
  commitea.

## Notas del arquitecto (3-dic)

Crítica del plan: no es zona sensible (tokens de CSS y plantillas; sin auth, datos ni endpoints); se sella con ARQ_CRITICA_PLAN=0.

Qué cambió respecto del borrador y por qué:

1. Líneas re-verificadas en `42dddbc`: la prueba de alcance está en `DensidadDeTablaTest.php:454-477` (no `:452-475`),
   `--hf-row-` en `:292-299` y colores literales en `:440-452`. Las anclas de las hojas se dan por línea y por contenido.
2. #25 ya trae lo que el borrador daba por supuesto (ayudantes `bloquesDeTema()`, `reglasDeHoja()`,
   `declaracionesDe()`, `rutaDeHoja()`, la sección «Las tres capas», el conteo «Son N.»). Ningún token de este plan
   lo declaraba #25 (barrido de `--hf-esp-`, `--hf-campo-`, `--hf-fila-` en las dos hojas: cero), así que ninguna
   tarea se quita; se quitó del borrador la condición «si TokensDeTema.php no existe» (existe) y se dejó como guarda.
3. La prueba del borrador prohibía los tokens en todo bloque de tema y en el panel el único `:root` es el bloque
   `filament·claro`: se exceptúa el bloque con selector exactamente `:root`, como ya hacen `TipografiaYMarcaTest` y
   `AnilloDeAvanceTest`. El dataset pasa nombres de hoja (`ui`/`filament`) y usa `rutaDeHoja()`, en vez de comparar
   el CSS entero para saber qué hoja es. La regla compacta se exige con selector literal (0,1,0).
4. El conteo «Son 77.» y las dos filas de la tabla de invariantes pasan a la tarea 1: `TipografiaYMarcaTest` cae en
   cuanto los tokens entran a la hoja.
5. Comandos: todos con `--fail-on-incomplete --fail-on-skipped`. `DensidadDeTablaTest` está en el grupo `bancos`, así
   que `--exclude-group=bancos` lo dejaría en «No tests found»; se excluyen por nombre las tres pruebas que en local
   no pueden correr (una falla sin `node_modules`, dos se saltan sin `.venv-a11y`). El borrador usaba
   `test ! -e .venv-a11y &&`, que no evita ni el salto ni el fallo del generador. Dentro de `verificar.sh '…'` el filtro
   va con comillas dobles.
6. Se agrega la tarea 3 (banco con capturas), por la regla del coordinador: ningún banco existente captura el modo
   compacto. El borrador decía «sin banco» (su decisión 6).
7. Las pruebas de las tres tareas se corrieron sobre una copia de `42dddbc` (`git ls-files` + `vendor` real, en el
   scratchpad del arquitecto) con el contrato aplicado: los números de cada verde son de esa corrida. `pint --test`
   sobre los cuatro archivos de prueba: limpio. El `.py` compila; no se ejecutó (sin navegador en local).

Choques que no resuelvo:

1. **`vendor` enlazado** (ver «Prerrequisito del entorno»): desde el worktree, la línea base de la tarea 1 da 7 fallos
   «A facade root has not been set»; con `vendor` real, 0. Lo arregla quien prepare el worktree antes de lanzar; el
   plan solo pone la guarda.
2. **Apilado sobre #25 y #18:** si cualquiera cambia antes de entrar a develop, las líneas de las hojas y de `DESIGN.md`
   se mueven; re-sellar tras re-traerlos.
3. El job de bancos del PR también corre los bancos ajenos (los dispara `resources/**`); si alguno cae, no es de este
   plan salvo `densidad-de-tabla.py`, cuyas páginas `anfitrion-*` ahora reciben la regla compacta de la hoja.

Preguntas abiertas (no decididas):

1. **Alcance de la tarea 3.** El borrador excluía el banco a propósito («no hay render que medir»); la regla 7 del
   coordinador lo exige. Si el coordinador prefiere no gastar minutos de CI en un banco cuyo objeto no cambia nada
   visible, la tarea 3 se puede quitar al re-sellar sin tocar las tareas 1 y 2.
2. **Versión:** queda bajo `[Sin publicar]` junto con #25 (que ya prevé v0.3.0). Si este cambio aditivo va en la misma
   menor o en otra, lo decide César.

Decisión del arquitecto (3-dic): la Tarea 3 se mantiene. El modo compacto cambia lo que se ve, y el coordinador exige
evidencia visual del artefacto «bancos-navegador» (claro/oscuro × 1440/390) para fusionar cambios de UI del kit.
`vendor/` del worktree ya es una copia real (no un enlace).

PLAN_LISTO
