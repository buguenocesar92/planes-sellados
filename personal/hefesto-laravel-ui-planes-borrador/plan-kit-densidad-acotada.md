# kit-densidad-acotada — escala de espaciado y densidad global acotada a tablas, listas y formularios

BORRADOR (2026-12-01). Repo `hefesto-laravel-ui`, rama `feature/claude-kit-densidad-acotada`, worktree propio en
`~/ai-worktrees/` (nunca `/tmp`). **Base: `develop` con `kit-linea-original` ya fusionado** (usa sus ayudantes
`bloquesDeTema()`, `reglasDeHoja()`, `declaracionesDe()` e `invariantesDeCss()` de `tests/Helpers/TokensDeTema.php`
y su `:root` invariante). Si al crear el worktree `tests/Helpers/TokensDeTema.php` no existe en develop, el
constructor escribe `bloqueo.md` y no sigue. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Sale de `plan-kit-tokens-base.md` (su tarea 4, menos lo que `kit-linea-original` ya hizo: la capa de primitivos, el
arreglo de `hefesto-ui-tailwind.css:30` y la sección «Las tres capas» de `DESIGN.md`). Implementa la decisión 9,
opción A, de la spec `docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (rama
`origin/feature/docs-claude-kit-multistack-spec`): densidad **global pero acotada** a tablas, listas y formularios;
nunca navegación ni botones; piso de objetivo 24×24 (44×44 con `pointer: coarse`); sin altura fija; y
`DensidadDeTablaTest` pasa de «solo tabla» a lista cerrada, citando la decisión anterior del juez.

## Diagnóstico

Verificado en `origin/develop` `3100f62` (las líneas de las hojas se mueven con `kit-linea-original`; el
constructor ubica por contenido, no por número).

- `tests/DensidadDeTablaTest.php:5-34`: cabecera del candado. El juez bajó la ficha `densidad` (modo compacto
  global) a «densidad de tabla y solo de tabla»; cuatro puntos: (1) alcance solo las dos tablas, (2) sin tokenizar
  el espaciado: variables de fila locales con prefijo propio y nunca `--hf-`, (3) piso de objetivo 24×24 / 44×44,
  (4) nunca `height` fija.
- `tests/DensidadDeTablaTest.php:452-475`: «el alcance es solo tabla» recorre los componentes y falla si alguno
  fuera de `data-table`/`sortable-table` contiene `data-hf-densidad` o `$densidad`. Es la prueba que la decisión 9
  reemplaza.
- `tests/DensidadDeTablaTest.php:290-299`: prohíbe `--hf-row-` en las tablas (punto 2). `:438-450`: sin colores
  literales en las tablas. Los dos se quedan.
- El paquete no tiene escala de espaciado ni tokens de densidad: cada componente escribe sus `px` (los más
  repetidos: 2, 4, 6, 8, 12, 16, 24, 32).
- `tests/TemaFilamentTest.php` exige que todo `var(--hf-*)` que lea un componente exista en el tema del panel: los
  tokens nuevos tienen que declararse en las dos hojas.
- `DESIGN.md` (tras `kit-linea-original`) tiene «Las tres capas» y la tabla con «Son N.»; no tiene «Espaciado» ni
  «Densidad». `TipografiaYMarcaTest` (de `kit-linea-original`) exige que «Son N.» sea el conteo real de `--hf-*`
  no primitivos de `hefesto-ui.css`: los 12 tokens nuevos lo suben (65 → 77).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son declaraciones CSS y una lista cerrada en una prueba; no hay
  objetos ni colaboración que ordenar.

## Decisiones de diseño

1. **Escala de espaciado** invariante en el `:root` de las dos hojas: `--hf-esp-1: 2px`, `--hf-esp-2: 4px`,
   `--hf-esp-3: 6px`, `--hf-esp-4: 8px`, `--hf-esp-5: 12px`, `--hf-esp-6: 16px`, `--hf-esp-7: 24px`,
   `--hf-esp-8: 32px`.
2. **Tokens de densidad** en el mismo `:root`: `--hf-campo-py: 10px`, `--hf-campo-px: 12px`, `--hf-fila-py: 8px`,
   `--hf-fila-px: 12px`. Una regla `[data-hf-densidad="compacta"]` en las dos hojas los baja a `6px`, `10px`, `4px`,
   `8px`. Solo relleno: ninguna altura, ningún tamaño de objetivo.
3. **No son tokens de tema**: no cambian con claro/oscuro/papel, así que viven en `:root` (sin el problema de los
   alias de la decisión 7 de `kit-linea-original`: son literales). La regla compacta va **después** de los bloques
   de tema y antes del papel; especificidad 0,1,0.
4. **Lista cerrada**: `DENSIDAD_PERMITIDA` (tablas, listas, formularios) y `DENSIDAD_VETADA` (navegación, botones,
   menús). Un componente que lea la densidad sin estar en la permitida falla.
5. **Las dos tablas no se tocan** (choque con trabajo en curso): conservan sus variables locales, sus candados 2, 3
   y 4 y su atributo `densidad`. Adoptan los tokens cuando su rama lo decida.
6. **Sin banco de navegador**: este plan no cambia nada que se pinte. Ningún componente lee todavía los tokens
   nuevos (lo hacen las olas del kit al migrar formularios y listas), y la regla compacta solo reasigna variables
   que nadie consume. No hay render que medir; el banco corresponde al primer plan que haga que un componente los
   lea. Lo que sí se prueba es la forma de las hojas y el candado.

## Tarea 1 — Escala de espaciado, tokens de densidad y candado de lista cerrada

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`,
`tests/EspaciadoYDensidadTest.php` (nuevo), `tests/DensidadDeTablaTest.php` (cabecera `:5-34` y la prueba
`:452-475`; nada más).

**Contrato:**

- Los 12 tokens de las decisiones 1 y 2 en el `:root` invariante de las dos hojas (en `hefesto-ui.css`, el `:root`
  sin media que no declara `--hf-text`; en el panel, dentro de su `:root{` junto a los invariantes, sin mover el
  ancla `:root{`), agrupados con un comentario «Espaciado y densidad (decisión 9)».
- `[data-hf-densidad="compacta"] { --hf-campo-py: 6px; --hf-campo-px: 10px; --hf-fila-py: 4px; --hf-fila-px: 8px; }`
  en las dos hojas, después de los bloques de tema y antes de `@media print`. Ningún otro contenido en esa regla.
- `tests/DensidadDeTablaTest.php`: se **borra** la prueba «el alcance es solo tabla» (`:452-475`) y la cabecera
  cambia el punto 1 por este texto (el resto de la cabecera y los puntos 2, 3 y 4 quedan iguales):

  ```
   *   1. El alcance. El juez bajó la ficha `densidad` (modo compacto GLOBAL) a
   *      «tabla y solo tabla». El 2026-12-01 (spec kit-multistack, decisión 9,
   *      opción A) se amplía a una LISTA CERRADA: tablas, listas y formularios,
   *      que es donde comprimir aporta filas; la navegación y los botones siguen
   *      fuera porque ahí no aporta ninguna y sí come área táctil. La lista vive
   *      en tests/EspaciadoYDensidadTest.php. El piso de objetivo (punto 3) no se
   *      negocia en ningún componente de la lista.
  ```
  El punto 2 se precisa con una oración al final: «Los únicos `--hf-` de espaciado son los doce de la escala y la
  densidad, declarados en las dos hojas; las tablas siguen con sus variables locales.»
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
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'hefesto-ui-filament.css' => [fn () => cssHefestoUiFilament()],
]);

/** Las reglas sin media cuyo selector es exactamente el dado. */
function reglasConSelector(string $css, string $selector): array
{
    return array_values(array_filter(
        reglasDeHoja($css),
        fn (array $r): bool => $r['media'] === null && $r['selector'] === $selector
    ));
}

it('la escala y la densidad son invariantes: una vez, en :root, con su valor', function (Closure $hoja) {
    $css = $hoja();
    $raiz = [];

    foreach (reglasConSelector($css, ':root') as $r) {
        $raiz += declaracionesDe($r['cuerpo']);
    }

    foreach (ESCALA_Y_DENSIDAD as $token => $valor) {
        expect($raiz[$token] ?? null)->toBe($valor, "Falta {$token}: {$valor} en el :root invariante.");
        expect(preg_match_all('/'.preg_quote($token, '/').'\s*:/', (string) preg_replace('#/\*.*?\*/#s', '', $css)))
            ->toBe(in_array($token, array_keys(DENSIDAD_COMPACTA), true) ? 2 : 1, "{$token} se declara de más.");
    }

    foreach (bloquesDeTema() as $clave => $b) {
        foreach (array_keys(ESCALA_Y_DENSIDAD) as $token) {
            expect($b['declaraciones'])->not->toHaveKey($token, "«{$clave}» redeclara {$token}: no es un token de tema.");
        }
    }
})->with('hojas con densidad');

it('el modo compacto solo baja rellenos, va tras los temas y antes del papel', function (Closure $hoja) {
    $css = $hoja();
    $compacta = reglasConSelector($css, '[data-hf-densidad="compacta"]');

    expect($compacta)->toHaveCount(1);
    expect(declaracionesDe($compacta[0]['cuerpo']))->toBe(DENSIDAD_COMPACTA);
    expect((bool) preg_match('/(^|[;{\s])(min-|max-)?(height|width|block-size|inline-size)\s*:/', $compacta[0]['cuerpo']))
        ->toBeFalse('El modo compacto fija un tamaño: solo puede bajar rellenos.');

    $hojaNombre = $css === cssHefestoUi() ? 'ui' : 'filament';

    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['hoja'] !== $hojaNombre) {
            continue;
        }

        if ($b['tema'] === 'papel') {
            expect($compacta[0]['orden'])->toBeLessThan($b['orden'], 'La regla compacta va antes del papel.');
        } else {
            expect($compacta[0]['orden'])->toBeGreaterThan($b['orden'], "La regla compacta va después de «{$clave}».");
        }
    }

    // 0,1,0: un atributo, sin :root ni ids.
    expect(substr_count($compacta[0]['selector'], '['))->toBe(1);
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

    expect($candado)->not->toContain('el alcance es solo tabla')
        ->toContain('LISTA CERRADA')
        ->toContain('decisión 9')
        ->toContain('El juez bajó la ficha `densidad`');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-densidad-acotada 1 --rojo 'vendor/bin/pest tests/EspaciadoYDensidadTest.php'` →
  fallan la escala, el modo compacto y la cita del candado (hoy no existen). «Las dos listas» y «solo la lista
  cerrada» pueden salir verdes desde el principio: son candados, se dice en el commit.
- Verde: `bash $S/verificar.sh kit-densidad-acotada 1 'test ! -e .venv-a11y && vendor/bin/pest tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php'`
  → 0 fallos. `DensidadDeTablaTest` trae un banco de navegador: el `test ! -e .venv-a11y` garantiza que localmente
  se salta y no abre Chromium. `TemaFilamentTest`, `TokensEsperadosTest`, `TokensDeTemaTest` y
  `EspecificidadDeTemaTest` (regresión) los corre el CI con la suite completa, no el constructor.

**Criterios de aceptación:** pruebas en verde; `git diff --stat` no muestra ningún archivo de
`resources/views/components/`; `DensidadDeTablaTest` pierde exactamente una prueba y conserva las demás sin cambios.

## Tarea 2 — Documentación: «Espaciado» y «Densidad» en DESIGN, README y CHANGELOG

**Archivos:** `DESIGN.md`, `README.md`, `CHANGELOG.md`, `tests/DocumentacionDeDensidadTest.php` (nuevo).

**Contrato:**

- `DESIGN.md`: «Son N.» sube al conteo real (77 esperado: 65 + 12; lo exige `TipografiaYMarcaTest` de
  `kit-linea-original`), la tabla nombra los 12 tokens con su valor; sección nueva **«Espaciado»** (la escala, cuándo
  usarla, y que los componentes migran a ella en sus olas, no en este plan) y sección nueva **«Densidad»**: qué hace
  `[data-hf-densidad="compacta"]`, quién pinta el atributo (el anfitrión, en `<html>`, desde una cookie leída en
  servidor), la lista permitida y la vetada **copiadas tal cual de la prueba**, por qué navegación y botones quedan
  fuera, el piso 24×24 / 44×44 y la regla «solo rellenos, nunca alturas» (WCAG 1.4.12). Cita la decisión anterior
  del juez y la decisión 9.
- `README.md`: una línea en la sección de tokens que apunte a «Densidad» de `DESIGN.md`.
- `CHANGELOG.md`, bajo `## [Sin publicar]`, `### Agregado`: «Escala de espaciado `--hf-esp-1…8` y tokens de
  densidad `--hf-campo-*`/`--hf-fila-*` con modo `[data-hf-densidad="compacta"]`, acotado a tablas, listas y
  formularios. Sin cambio visual: ningún componente los lee todavía.»

**Test (escribirlo primero) — `tests/DocumentacionDeDensidadTest.php`:**

```php
<?php

/*
 * DESIGN.md documenta la escala y la densidad con la MISMA lista cerrada que
 * vigila tests/EspaciadoYDensidadTest.php (kit-densidad-acotada, tarea 2). Si
 * alguien amplía la lista en la prueba y no en el documento, esto falla.
 */

function seccionDeDesign(string $titulo): string
{
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');

    expect(preg_match('/^##+ [^\n]*'.preg_quote($titulo, '/').'[^\n]*\n(.*?)(?=^## |\z)/ms', $design, $m))
        ->toBe(1, "DESIGN.md no tiene la sección «{$titulo}».");

    return $m[1];
}

/** Las constantes de lista de la prueba de densidad, leídas del fuente (los archivos de prueba son independientes). */
function listaDeLaPrueba(string $constante): array
{
    $fuente = (string) file_get_contents(__DIR__.'/EspaciadoYDensidadTest.php');

    expect(preg_match('/const '.$constante.' = \[(.*?)\];/s', $fuente, $m))->toBe(1);
    preg_match_all("/'([a-z-]+)'/", $m[1], $nombres);

    return $nombres[1];
}

it('«Espaciado» nombra los ocho pasos con su valor', function () {
    $seccion = seccionDeDesign('Espaciado');

    foreach (['1' => '2px', '2' => '4px', '3' => '6px', '4' => '8px', '5' => '12px', '6' => '16px', '7' => '24px', '8' => '32px'] as $paso => $valor) {
        expect($seccion)->toContain('`--hf-esp-'.$paso.'`')->toContain($valor);
    }
});

it('«Densidad» trae las dos listas completas, el piso táctil y la regla de las alturas', function () {
    $seccion = seccionDeDesign('Densidad');

    foreach ([...listaDeLaPrueba('DENSIDAD_PERMITIDA'), ...listaDeLaPrueba('DENSIDAD_VETADA')] as $componente) {
        expect($seccion)->toContain('`'.$componente.'`');
    }

    expect($seccion)->toContain('data-hf-densidad="compacta"')
        ->toContain('24×24')
        ->toContain('44×44')
        ->toContain('1.4.12')
        ->toContain('decisión 9');
});

it('el CHANGELOG lo anuncia bajo Sin publicar', function () {
    $changelog = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');
    $sinPublicar = (string) preg_replace('/^.*?## \[Sin publicar\](.*?)(?=^## \[|\z).*$/ms', '$1', $changelog);

    expect($sinPublicar)->toContain('--hf-esp-')->toContain('data-hf-densidad');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-densidad-acotada 2 --rojo 'vendor/bin/pest tests/DocumentacionDeDensidadTest.php'`.
- Verde: `bash $S/verificar.sh kit-densidad-acotada 2 'vendor/bin/pest tests/DocumentacionDeDensidadTest.php tests/TipografiaYMarcaTest.php'`
  → 0 fallos (incluye el conteo «Son N.»).

**Criterios de aceptación:** pruebas en verde; DESIGN dice el número real; las listas del documento y de la prueba
coinciden.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-densidad-acotada/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-densidad-acotada final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-densidad-acotada final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh kit-densidad-acotada final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo
  alto.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh kit-densidad-acotada final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo.
- Sin banco de navegador nuevo (decisión 6: no hay nada nuevo que se pinte). `tests/LineaOriginalNavegadorTest.php`
  de `kit-linea-original` corre dentro de la suite del CI, pero el CI no instala `.venv-a11y` (Playwright/Chromium):
  ahí se **salta**, no se da por medido.

## Prohibiciones del entorno (regla fija desde el 1-dic, ampliada el 2-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma salvo que el plan traiga una línea `## Docker permitido`
  (este no la trae), e inspeccionar contenedores, procesos o servicios ajenos.
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`, nunca a mano.
- En local, solo el test puntual de cada tarea: sin suite completa, sin PHPStan completo, sin builds (`npm run …`),
  sin `carga-segura`, sin navegador ni Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Fuera de alcance

- **Choques (no se tocan):** `data-table.blade.php`, `sortable-table.blade.php`, `otp-input.blade.php`,
  `spinner.blade.php`, `src/Support/CssSeguro.php`, `tests/EstilosEnLineaGuardaTest.php`. Las tablas y `otp-input`
  solo se **nombran** en la lista permitida. Si la rama de las tablas también edita `tests/DensidadDeTablaTest.php`,
  el conflicto esperado es solo en la cabecera y en la prueba borrada: se rebasa conservando sus cambios de los
  puntos 2–4 y aplicando el punto 1 de este plan; la suite completa la corre el CI del PR, no el constructor.
- Que un componente consuma los tokens nuevos (lo hacen las olas del kit al migrar formularios y listas; cada una
  trae su banco de navegador). Pintar el atributo desde la cookie (decisión 7 de la spec, plan aparte).
- Cambiar cualquier color o token de `kit-linea-original`; renombrar o borrar un token.
- La medición en navegador queda pendiente de un job de CI que instale Playwright/Chromium (`.venv-a11y`); este plan
  no lo crea.
- El constructor no hace push, PR ni merge (los hace el arquitecto tras la tarea final). Commit local por tarea con `git commit --only -- <rutas>`, Conventional Commits en
  español, sin atribución a ninguna IA. `.githooks/` y `.env` no se tocan. `CHANGELOG.md` solo bajo
  `## [Sin publicar]`. `vendor/` del worktree es prestado: no se actualiza ni se commitea.

PLAN_LISTO
