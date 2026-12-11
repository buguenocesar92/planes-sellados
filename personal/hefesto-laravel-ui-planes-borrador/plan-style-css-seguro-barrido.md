# style-css-seguro-barrido — ningún componente deja escribir CSS por sus props

BORRADOR (2026-12-01). Sin sellar: falta worktree propio y la pausa de carga impide prepararlo. Rama prevista
`bugfix/claude-style-css-seguro-barrido`, base `origin/develop` **después** de fusionar el PR #17 (esqueleto).
Origen: lectura de solo código de `resources/views/components/*.blade.php` (subagente auditor, sin ejecutar nada;
ningún hallazgo está probado en navegador).

## Diagnóstico

Blade escapa el valor como atributo HTML, no como CSS: un `;` dentro de una prop interpolada en `style` cierra la
declaración y abre otras (`position:fixed;inset:0`, `background:url(//externo)`). Es el mismo defecto del esqueleto
(PR #17). Quedan **19 interpolaciones en 13 componentes**, agrupadas en cinco tipos de valor:

| Tipo | Componente:línea · prop |
|---|---|
| Medida CSS | `sidebar:174` width · `popover:94` width · `app-shell:49` maxWidth · `dropdown:247` width · `modal:188` maxWidth · `drawer:41` width · `brand-stripe:20` height · `data-table:221` maxHeight |
| Número que termina en `px` | `ring:52` size · `chart-donut:38` size · `chart-bar:32` height |
| Alineación | `data-table:262` columns[*].align · `sortable-table:329,385` columns[*].align · `sortable-table:359,414` `c.align` en `:style` de Alpine (las columnas viajan crudas por `json_encode($columns)`, l.47) |
| Color libre | `chart-donut:62` segments[*].color (y `:48`, atributo `stroke`) |
| Identificador | `combobox:294,362` id del consumidor dentro de `anchor-name:--…` (l.51 sin sanear; solo el respaldo derivado de `name` se limpia, l.63-66) |

Ya correctos y que sirven de patrón: `spinner:41` (regex de medida con respaldo), `popover:45` (identificador
saneado), `sidebar:31-36` (entero tras regex), y todos los colores que salen de un mapa por `tone`.

**Severidad:** son props que escribe quien programa la vista; se explotan solo si un sistema consumidor les pasa un
dato de usuario (ancho guardado en preferencias, columnas armadas desde la base). No se buscaron consumidores.

Los números de línea son de `origin/develop` 3a36de6: el constructor los reverifica antes de tocar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una clase utilitaria de funciones puras de validación; no hay
  jerarquía ni colaboración de objetos que ordenar.

## Tarea 1 — `Hefesto\Ui\Support\CssSeguro`: una sola lista blanca para todo el paquete

**Archivos:** `src/Support/CssSeguro.php` (nuevo), `tests/CssSeguroTest.php` (nuevo).

**Contrato** (métodos estáticos, puros, nunca lanzan; todo valor que no cumple devuelve `$porOmision`):

- `medida(mixed $valor, string $porOmision): string` — tras `trim`, acepta completo
  `^\d+(\.\d+)?(px|rem|em|%|ch|vw|vh|dvh|svh|lvh)?$` (número sin unidad distinto de `0` → se emite con `px`) o
  `^var\(--hf-[a-z0-9-]+\)$`. Además las palabras `auto`, `none`, `100%`… solo si están en esa gramática: `auto` y
  `none` se aceptan como literales porque `max-width:none` y `width:auto` son usos legítimos.
- `numero(mixed $valor, float $porOmision, float $min = 0, float $max = 10000): float|int` — acepta `int`, `float` o
  cadena numérica (`is_numeric`); acota a `[min, max]`; lo demás → `$porOmision`.
- `alineacion(mixed $valor, string $porOmision = 'left'): string` — lista cerrada `left|center|right|start|end`.
- `color(mixed $valor, string $porOmision): string` — acepta `^#[0-9a-fA-F]{3,8}$` (largo 3, 4, 6 u 8),
  `^var\(--hf-[a-z0-9-]+\)$`, y `^(rgb|rgba|hsl|hsla|oklch|oklab)\([0-9a-zA-Z.,%/\s-]+\)$` (sin `;`, sin `url`, sin
  paréntesis anidados). Sin nombres de color sueltos.
- `identificador(mixed $valor): string` — reemplaza todo lo que no sea `[A-Za-z0-9_-]` por `-`; resultado vacío →
  cadena vacía (el llamador pone su respaldo).

**Test (escribirlo primero):** conjuntos de datos por método con, como mínimo: los ocho ataques del plan del
esqueleto (`1px;position:fixed;inset:0`, `1px;background:url(https://externo.example/x)`,
`var(--hf-x,1px;position:fixed)`, `var(--otra)`, `expression(alert(1))`, salto de línea, `</style>`, comillas),
los valores legítimos de cada gramática, y los tipos no cadena (`null`, arreglo, objeto, `true`). Para `color`:
`red;position:fixed`, `url(x)`, `rgb(0,0,0);x:y`, `#12`, y los válidos `#fff`, `#0A7C6Bcc`, `var(--hf-accent)`,
`oklch(62% 0.12 180)`.

**Verificación:** rojo `verificar.sh … 1 --rojo 'vendor/bin/pest tests/CssSeguroTest.php'`; verde el mismo comando.

## Tarea 2 — Medidas y números: diez componentes pasan por `CssSeguro`

**Archivos:** las vistas `sidebar`, `popover`, `app-shell`, `dropdown`, `modal`, `drawer`, `brand-stripe`,
`data-table`, `ring`, `chart-donut`, `chart-bar`; `tests/EstilosEnLineaSegurosTest.php` (nuevo).

**Contrato:** en el bloque `@php` de cada vista, la prop se normaliza con `CssSeguro::medida` (o `::numero` en
`ring`, `chart-donut` y `chart-bar`) usando como respaldo **el valor por omisión que hoy declara su `@props`**.
Nombres y valores por omisión de las props no cambian. `data-table`: `maxHeight` vacío sigue sin emitir `style`.
En `ring` y `chart-donut` la aritmética (`round($size / …)`) se hace sobre el número ya normalizado: un valor no
numérico deja de abortar el render.

**Test:** un conjunto de datos `[componente, atributos Blade mínimos para que rinda, prop, ataque]` que rinde cada
componente con `prop="1px;position:fixed;inset:0;background:url(//externo.example/x)"` y afirma sobre **todo** el
HTML (quitando los bloques `<style>` del paquete): no contiene `position:fixed`, ni `url(`, ni `externo.example`.
Un segundo conjunto con un valor legítimo por componente (`width="320px"`, `max-height="60vh"`, `:size="96"`…)
afirma que aparece tal cual. Un tercero rinde sin la prop y compara con el valor por omisión.

**Verificación:** rojo y verde sobre `tests/EstilosEnLineaSegurosTest.php`, más
`tests/PlantillasCompilanTest.php tests/ComponentesRenderTest.php tests/GeneraVitrinaTest.php` en verde.

## Tarea 3 — Alineación de columnas, color de segmentos e id del combobox

**Archivos:** `data-table`, `sortable-table`, `chart-donut`, `combobox`; el mismo archivo de test.

**Contrato:**

- `sortable-table`: las columnas se normalizan **antes** del `json_encode` (cada `align` por
  `CssSeguro::alineacion`), de modo que el servidor y el `:style` de Alpine reciben el mismo valor ya limpio.
- `data-table`: `align` de cada columna por `CssSeguro::alineacion`.
- `chart-donut`: el `color` de cada segmento por `CssSeguro::color`, con respaldo en el color del mapa de tonos que
  ya se usa cuando el segmento no trae color; aplica al `style` de la leyenda y al atributo `stroke`.
- `combobox`: el `id` que pasa el consumidor se usa tal cual en el atributo `id` (Blade lo escapa), pero el nombre
  de ancla (`anchor-name` / `position-anchor`) se arma con `CssSeguro::identificador($id)`.

**Test:** `align => 'left;position:fixed'` en ambas tablas (para `sortable-table`, afirmar también sobre el JSON
embebido: no contiene `position`); `color => 'red;background:url(//externo.example/x)'` en un segmento;
`id="a;position:fixed"` en el combobox, afirmando que `anchor-name` y `position-anchor` coinciden entre sí y solo
tienen `[A-Za-z0-9_-]`. Casos legítimos: `align => 'right'`, `color => '#0A7C6B'`, `id="comuna"`.

## Tarea 4 — El esqueleto y el spinner usan la misma clase, y una guarda impide la recaída

**Archivos:** `skeleton.blade.php`, `spinner.blade.php`, `tests/EstilosEnLineaSegurosTest.php`, `CHANGELOG.md`.

**Contrato:**

- `skeleton` y `spinner` reemplazan su validación propia por `CssSeguro::medida`, sin cambio de comportamiento
  (`tests/EsqueletoCssSeguroTest.php` sigue verde sin tocarlo).
- Test de guarda: recorre `resources/views/components/*.blade.php`, extrae cada `style="…"` y cada
  `'style' => "…"` con interpolación, y falla si la variable interpolada no está en una lista de permitidas
  declarada en el propio test (nombre de variable por archivo, con un comentario de por qué es segura). Un
  componente nuevo que interpole en `style` obliga a declararlo ahí.
- `CHANGELOG.md`, `## [Sin publicar]` → `### Seguridad`: componentes afectados, formas aceptadas por tipo, y que un
  valor fuera de la lista vuelve al valor por omisión (quien pasaba `calc(…)` usa el atributo `style`).

## Verificación final

- `~/bin/carga-segura ui-barrido-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

## Fuera de alcance

- El `style` que el consumidor pasa como atributo (`$attributes->merge`): es intencional.
- Buscar sistemas consumidores que alimenten estas props con datos de usuario, y el contagio a `laravel-muni-ui`
  (otra entidad: se avisa, no se toca desde acá).
- Mover estilos en línea a clases: lo hace el kit (`kit-cimientos-boton` y sus olas).
- `.githooks/` y `.env`. Sin push, PR ni merge (los hace el arquitecto). Commits con `git commit --only -- <rutas>`,
  Conventional Commits en español (`security: …`), sin atribución a ninguna IA.

## Pendiente antes de sellar

- Rebasar sobre develop con el PR #17 fusionado y reverificar los `archivo:línea`.
- Decidir con César si `medida` acepta `calc(…)`/`min(…)`/`clamp(…)` acotados (hoy: no; se usa el atributo `style`).
- Coordinar con el carril de cimientos del kit: ambos tocan `src/Support/` y varias vistas de la primera ola
  (`app-shell`, `sidebar`); este barrido va **antes**.

PLAN_BORRADOR
