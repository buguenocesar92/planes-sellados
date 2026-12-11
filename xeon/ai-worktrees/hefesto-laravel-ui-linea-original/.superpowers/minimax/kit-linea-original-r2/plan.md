# kit-linea-original-r2: el botón primario medido de verdad, un candado que no se esquiva y las cifras de la paleta en los comentarios del panel

Plan del 2026-12-03. Repo `hefesto-laravel-ui`, rama `feature/claude-kit-linea-original` (PR #25 contra `develop`),
worktree `~/ai-worktrees/hefesto-laravel-ui-linea-original` (nunca `/tmp`).
**Base única: `42dddbc`** (HEAD de la rama, con las seis tareas de `kit-linea-original` ya construidas).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Responde la crítica de Opus a `kit-linea-original`
(`~/.local/state/minimax-arquitecto/hefesto-laravel-ui-linea-original-073cf3dd4ed6/kit-linea-original/critica-plan.md`).
Las objeciones 3, 4 y 5 se resuelven con tareas; la 1, la 2, la 6 y la 7 se contestan en `## Respuesta a la crítica`.

**Rama apilada que no se toca:** `feature/claude-kit-densidad-acotada` (PR #26) está apilada sobre `42dddbc` y tiene su
propio carril de corrección. El constructor no hace checkout, merge, rebase ni cherry-pick hacia ella. Cuando este
plan quede aprobado, el arquitecto trae los commits a densidad. Leída sin tocarla (`git show`): densidad no agrega
ninguna llamada a `bloqueTrasAncla` y no edita `tests/Pest.php`, `tests/MovimientoReducidoEnPanelTest.php`,
`tests/HefestoPanelTest.php`, `tests/TemaForjaTest.php` ni `src/Filament/HefestoPanel.php`. Sí edita
`resources/css/hefesto-ui-filament.css` (+26) y `CHANGELOG.md` (+1): al traer este plan puede haber conflicto de texto
en esos dos archivos, y lo resuelve el arquitecto.

Zona sensible: no. Toca un plugin de panel (colores), comentarios de CSS, una regla de CSS (solo su comentario) y
pruebas. No toca auth, rutas, middleware, datos, CSP, CI ni hooks.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1 se corre `test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot no responde y DeepSeek da 402. Se sella con la
crítica de Codex registrada (`critica-codex.txt`, veredicto literal al final) y `ARQ_CRITICA_PLAN=0`. Las objeciones se
incorporaron antes de sellar: ver «Respuesta a la crítica de Codex (4-dic)».

## Datos de cliente: no

Tokens CSS, comentarios de la hoja y pruebas del kit; sin datos de clientes ni de la municipalidad.

## Estado

| Tarea | Plan | Commit | Estado |
|---|---|---|---|
| r1·1 Los ayudantes recortan por selector | `kit-linea-original` | `1fb33e2` | construida; no se reejecuta |
| r1·2 Oscuro por omisión, una sola copia | `kit-linea-original` | `19c1410` | construida; no se reejecuta |
| r1·3 Primitivos `--hf-p-*` y paleta | `kit-linea-original` | `24eeaaa` | construida; no se reejecuta |
| r1·4 Tipografía y marca coral | `kit-linea-original` | `09d805d` | construida; no se reejecuta |
| r1·5 «Forja» con la línea | `kit-linea-original` | `ff1d582` | construida; no se reejecuta |
| r1·6 Banco de navegador de la línea | `kit-linea-original` | `42dddbc` | construida; no se reejecuta |
| r2·1 Botón primario de Filament ≥ 4,5:1 (obj. 3) | este | — | pendiente |
| r2·2 Candado de `bloqueTrasAncla` por tokens (obj. 4) | este | — | pendiente |
| r2·3 Cifras de la paleta en los comentarios del panel (obj. 5a) | este | — | pendiente |
| r2·4 Encabezado de tabla medido en los dos temas (obj. 5b) | este | — | pendiente |
| Final remoto del PR #25 | este | — | pendiente (arquitecto) |

El constructor solo hace las tareas r2·1 a r2·4 y la parte local de `## Verificación final`. El plan `kit-linea-original`
no se vuelve a sellar ni a ejecutar.

## Respuesta a la crítica

1. **«El plan no coincide con la rama».** Tiene razón en el hecho y no aplica en la consecuencia: la crítica se pidió
   **después** de construir, y el plan r1 no se va a volver a sellar ni a ejecutar. Por eso este plan es nuevo, con
   otro slug (`kit-linea-original-r2`), una base única (`42dddbc`, no `a8b973f` ni `32d7385`) y la tabla de `## Estado`
   con el commit de cada tarea r1. Los rojos de las tareas 1–3 son rojos de verdad sobre `42dddbc` (corridos, ver cada tarea). El de la Tarea 4 corre después del commit de la Tarea 3, porque usa `cifraWcag()`, que agrega la Tarea 3 (crítica de Codex 4-dic, obj. 6).
2. **Texto contradictorio sobre `BancosDeNavegadorEnCiTest`.** Era del plan r1 (`:2156-2160` contra `:2153` y la nota
   1). Se resuelve no heredándolo: este plan no repite ese texto. El estado real en `42dddbc`: #18 cumple los
   candados de #22 desde `7c4267d`, y `tests/BancosDeNavegadorEnCiTest.php` no se toca acá.
3. **`findShade` pasa con casi cualquier color.** Correcto, y medido: con `Color::hex()` de `#44566c`, `#e11d48`,
   `#ffff00` y `#ff744b`, `findShade(…, '#ffffff')` da 700 y `findShade(…, '#101110')` da 50 en los cuatro (Filament
   genera la paleta con luminosidad y croma fijos por tono, `Color.php:675-689`; solo cambia el matiz). Peor: el
   botón que dibuja Filament **no cumple** hoy en oscuro (4,29:1). → Tarea 1.
4. **El candado se esquiva con una constante, una variable o una llamada en varias líneas.** Correcto. → Tarea 2: se
   borra la función, se migra su único uso y el candado pasa a leer tokens de PHP en todo `tests/**/*.php`.
5. **Cifras viejas y dos criterios en el encabezado de tabla.** Correcto. → Tarea 3 (comentarios, con prueba que
   calcula las cifras) y Tarea 4 (encabezado: los dos temas pasan 4,5:1, así que la diferencia se conserva escrita y
   medida).
6. **El rojo de la tarea 3 de r1 no se entiende.** Se resuelve igual que la 1: ese texto queda en el plan r1, que no
   se ejecuta más. Acá cada rojo dice qué prueba falla y con qué mensaje, copiado de la corrida.
7. **Firefox no se prueba antes de `develop`.** Correcto y aceptado. Se declara en `## Criterios de aceptación`: en
   este PR los bancos corren solo con Chromium (`HF_BANCOS_MOTORES` del workflow); la parte de Firefox se mide al
   llevar `develop` a `main` o con `workflow_dispatch`, y **no** se da por verificada en este PR.

## Diagnóstico

Verificado el 2026-12-03 leyendo el worktree en `42dddbc` (Filament `v5.12.4`, Pest `v4.7.8`, Testbench `v11.3.0`,
PHP 8.4). `vendor/` del worktree es un directorio real.

**Botón primario (obj. 3)**

- `tests/TipografiaYMarcaTest.php:145-150`: la prueba débil, `Color::findShade($paleta, '#ffffff')` y
  `Color::findShade($paleta, '#101110', …)` sin acotar. `:3` importa `Color` solo para ella.
- `vendor/filament/support/src/Colors/Color.php:580-587`: `findShade(array $palette, string $surface, float
  $minRatio = self::WCAG_AA_TEXT, ?int $maxShade = null, ?int $minShade = null, bool $shouldStartFromDarkest =
  false): ?int`. `:540-560`: `calculateContrastRatio()` usa potencia 2,2 (`:548`), no la fórmula WCAG por tramos.
  `:667-690`: `generatePalette()` fija luminosidad y croma de cada tono; del color de entrada solo toma el matiz.
- Lo que pinta el botón: `vendor/filament/support/src/View/Components/ButtonComponent.php:43-48`
  (`ButtonComponentColorMap` con `lightBackground(bg: 600, hover: 500)`, `lightBackground(bg: 400, hover: 300,
  alternateHover: 500)`, `darkBackground(bg: 600, hover: 500, alternateHover: 700)`).
  `vendor/filament/support/src/View/Components/ColorMaps/ButtonComponentColorMap.php:121-161` elige el texto de cada fondo (tono ≥ 800 oscuro, si no el 50, si no
  `0`); `:102-111` devuelve `bg`, `hover:bg`, `dark:bg`, `dark:hover:bg` y sus `text`.
  `Colors/ColorManager.php:139-157` los convierte en clases `fi-bg-color-N` / `fi-text-color-N`;
  `vendor/filament/support/resources/css/utilities.css:261-263`: `fi-text-color-0` es `oklch(1 0 0)`, blanco.
- `src/Filament/HefestoPanel.php:38-42`: `PRIMARIO = '#ff744b'` con un comentario que dice que Filament «elige solo el
  tono legible (`Color::findShade()`)»; `:122-124`: `$panel->colors(['primary' => Color::hex(self::PRIMARIO)])`.
- El tema no pisa el color del botón: `resources/css/hefesto-ui-filament.css:316-318` solo pone radio, peso, sombra y
  desplazamiento.
- Medido sobre `42dddbc` (mapa real de Filament, contraste WCAG exacto):

  | Estado | Fondo | Texto | WCAG |
  |---|---|---|---|
  | claro | 400 `#fe8967` | 950 `#45190c` | 6,43:1 |
  | claro, hover | 300 `#ffb299` | 800 `#8b351b` | 4,61:1 |
  | **oscuro** | **600 `#d0512a`** | **0 `#ffffff`** | **4,29:1** (falla) |
  | oscuro, hover | 700 `#ac3f1e` | 0 `#ffffff` | 6,03:1 |

**Candado (obj. 4)**

- `tests/Pest.php:71-84`: define `bloqueTrasAncla()` (primer `{` tras un texto).
- Usos reales hoy, medidos con el tokenizador sobre `tests/**/*.php`: **dos**: la definición (`tests/Pest.php:72`) y
  una llamada (`tests/MovimientoReducidoEnPanelTest.php:98`, ancla `"\n.dark {"` sobre la hoja sin comentarios).
  Solo lo nombran en comentarios: `tests/Helpers/TokensDeTema.php:8`, `tests/TokensDeTemaTest.php:5` y
  `tests/ContrasteTokensTest.php:13`. Lo nombra en un texto el propio candado (`tests/TokensDeTemaTest.php:106`).
- `tests/TokensDeTemaTest.php:91-127`: el candado actual. Recorre solo `tests/*Test.php` (`:104`, sin subcarpetas)
  línea por línea y exige que el ancla aparezca literal entre comillas en la misma línea que `bloqueTrasAncla(`
  (`:106-113`).

**Comentarios con cifras viejas (obj. 5a)** — `resources/css/hefesto-ui-filament.css`

- `:439-441`: «`--hf-t-tinta` (#252e37)», «1,22:1 sobre la tarjeta oscura (#161e2a)». Hoy la regla clara de la
  etiqueta es `color:var(--hf-muted)` (`:311`) y la tarjeta oscura es `--hf-surface` = `#141511` (`:179`).
- `:446-448`: «6,11:1 sobre la tarjeta», «subordinado al valor (15:1)». `:451-452`: «la regla clara … también lo
  lleva [`!important`]»: `:311` no lo lleva.
- `:456-460`: «petróleo oscuro», «sube a 15:1».
- `:480`: «(en oscuro, `--hf-t-brasa-br`) el borde queda sobre 12:1».
- Cifras con la paleta actual (fórmula WCAG, python3 y `ratioContraste()`, 2026-12-03):
  `--hf-t-sb-mut` `#a5a79e` sobre `#141511` = **7,53:1**; `--hf-text` `#f0f0e8` sobre `#141511` = **16,01:1**;
  `--hf-accent-strong` oscuro `#ff916f` sobre `#141511` = **8,32:1**.

**Encabezado de tabla (obj. 5b)**

- `:374`: `.fi-ta-header-cell { background:var(--hf-surface-2); color:var(--hf-muted); … }` → crema: `#59614f` sobre
  `#eae9df` = **5,30:1**.
- `:455`: `.dark .fi-ta-header-cell { background:var(--hf-surface); color:var(--hf-accent-strong); }` → oscuro:
  `#ff916f` sobre `#141511` = **8,32:1** (con `--hf-muted` oscuro, `#a5a79e`, sería 7,53:1).
- Los dos pasan 4,5:1 → se conserva la diferencia, escrita y medida (Tarea 4). Ninguna regla cambia de color.

**Workflow de bancos:** `.github/workflows/bancos-navegador.yml:66`: el job `bancos` se llama **`Bancos de navegador`**
(el otro job, `aviso-fork`, es `Aviso de PR desde un fork` y en un PR propio sale `skipping`).
`gh pr checks 25 -R Hefesto-spa/hefesto-laravel-ui --json name,bucket` devolvió el 2026-12-03:
`[{"bucket":"fail","name":"Pint + PHPStan + Pest"},{"bucket":"skipping","name":"Aviso de PR desde un fork"},{"bucket":"fail","name":"Bancos de navegador"}]`
(Actions bloqueado por facturación); el filtro `select(.name == "Bancos de navegador") | .bucket` devolvió `fail`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son una constante y un método privado en un plugin, comentarios
  de CSS y pruebas. Lo que hace falta es medir lo que Filament ya decide (`ButtonComponent::getColorMap()`), no
  envolverlo: un *Decorator* o un *Adapter* sobre `ButtonComponent` cambiaría el botón de todos los paneles del
  anfitrión para corregir un solo tono de la paleta.

## Decisiones

1. **Botón primario: se corrige la paleta, no Filament.** La paleta que registra `HefestoPanel` es la que genera
   Filament desde el coral, con el tono 600 reemplazado por el primitivo `--hf-p-coral-600` (`#c6502c`, ya en las dos
   hojas). Medido con el mapa real de Filament y fórmula WCAG:

   | Tono 600 | claro | claro hover | oscuro | oscuro hover |
   |---|---|---|---|---|
   | `#d0512a` (Filament, hoy) | 6,43 | 4,61 | **4,29** | 6,03 |
   | **`#c6502c` (coral-600)** | 6,43 | 4,61 | **4,58** | 6,03 |
   | `#aa3717` (coral-700) | 6,43 | 4,61 | 5,99 | 5,62 |
   | `#ff744b` (coral-400) | 6,43 | 4,61 | 5,62 | 4,91 |

   Se elige `#c6502c`: es el cambio visible más chico (casi el mismo coral), mantiene la paleta ordenada (500 `#ee6c45`
   > 600 > 700 `#ac3f1e`) y es un primitivo que ya existe. `#ff744b` rompería el orden (el 600 sería más claro que el
   500), y cualquier otro uso del 600 en el tema claro perdería contraste. El margen (4,58) es chico pero es medido; la
   prueba de la Tarea 1 lo vigila. No es un cambio de marca: el claro no cambia y el oscuro pasa de `#d0512a` a
   `#c6502c`.
2. **Candado: se borra la función.** Con un solo uso real, lo más fuerte es que `bloqueTrasAncla()` deje de existir
   (`bloquesDeTema()` ya hace el trabajo) y que el candado lea **tokens** de PHP: una llamada en varias líneas, una
   definición nueva, un nombre calificado o el nombre en un texto (`call_user_func('…')`, una variable) se detectan; un
   comentario no. Lista blanca cerrada y vacía. Límite honesto: no detecta otra función con otro nombre que recorte
   por comentario; eso se ve en la revisión.
3. **Encabezado de tabla: se conserva la diferencia** (los dos ≥ 4,5:1). No se decide nada de marca.
4. **Hover claro del primario: medido, no se cambia en este plan.** WCAG 1.4.11 pide 3:1 a lo que hace falta
   para identificar el control; el botón primario se identifica por su texto (≥ 4,5:1 en los cuatro estados,
   Tarea 1), así que el relleno no es requisito. Igual se vigila el relleno en reposo (≥ 3:1, tercera prueba de
   la Tarea 1). El `hover` claro (tono 500 `#ee6c45`) mide 2,46–2,73:1 contra el crema: queda anotado, no es
   falla, y subirlo cambia la marca. Lo decide `/design-sync` (ver «Fuera de alcance»).

## Tarea 1 — El botón primario de Filament mide ≥ 4,5:1 en los dos temas (obj. 3)

Archivos: `tests/HefestoPanelTest.php`, `tests/TipografiaYMarcaTest.php`, `src/Filament/HefestoPanel.php`,
`CHANGELOG.md`.

**1a. Prueba (antes de tocar código).** En `tests/HefestoPanelTest.php`, agregar dos `use` en orden alfabético y
las dos pruebas al final del archivo. El archivo queda así en sus partes nuevas:

```php
use Filament\Facades\Filament;
use Filament\Panel;
use Filament\Support\Colors\Color;
use Filament\Support\Facades\FilamentView;
use Filament\Support\View\Components\ButtonComponent;
use Filament\View\PanelsRenderHook;
use Hefesto\Ui\Filament\HefestoPanel;
```

```php
/*
 * El botón primario que Filament dibuja de verdad (kit-linea-original-r2, tarea 1).
 * `ButtonComponent::getColorMap()` elige el tono de fondo y el del texto para cada
 * estado; el texto `0` es blanco (`oklch(1 0 0)`). Se mide el par con la fórmula
 * WCAG exacta (`ratioContraste`), no con la aproximación de Filament.
 */
it('el botón primario de Filament, con la paleta que registra el panel, mide ≥ 4,5:1 en claro y en oscuro', function () {
    /** @var array<int, string> $paleta */
    $paleta = Filament::getPanel('prueba')->getColors()['primary'];
    $mapa = ButtonComponent::make()->getColorMap($paleta);
    $hex = fn (int $tono): string => $tono === 0 ? '#ffffff' : Color::convertToHex($paleta[$tono]);

    $estados = ['' => 'claro', 'hover:' => 'claro con el puntero', 'dark:' => 'oscuro', 'dark:hover:' => 'oscuro con el puntero'];

    foreach ($estados as $prefijo => $estado) {
        $fondo = $hex($mapa[$prefijo.'bg']);
        $texto = $hex($mapa[$prefijo.'text']);
        $r = ratioContraste($texto, $fondo);

        expect($r)->toBeGreaterThanOrEqual(4.5, sprintf(
            'Botón primario en %s: texto %s (tono %d) sobre %s (tono %d) mide %.2f:1.',
            $estado, $texto, $mapa[$prefijo.'text'], $fondo, $mapa[$prefijo.'bg'], $r,
        ));
    }
});

it('el tono 600 de la paleta primaria es el primitivo coral-600 de la hoja', function () {
    $paleta = Filament::getPanel('prueba')->getColors()['primary'];

    expect(Color::convertToHex($paleta[600]))->toBe(invariantesDe('filament')['--hf-p-coral-600']);

    // El resto de la paleta es EXACTAMENTE la que genera Filament desde el coral: ni un tono más cambiado.
    $generada = Color::hex(HefestoPanel::PRIMARIO);
    expect(array_keys($paleta))->toBe(array_keys($generada));
    foreach ($generada as $tono => $color) {
        if ($tono !== 600) {
            expect(Color::convertToHex($paleta[$tono]))->toBe(Color::convertToHex($color), "El tono {$tono} no es el que genera Filament.");
        }
    }
});

/*
 * WCAG 1.4.11 (3:1): el relleno EN REPOSO del primario contra las cuatro superficies
 * de cada tema (`--hf-bg`, `--hf-surface`, `--hf-surface-2`, `--hf-surface-3`:
 * crema-100/50/200/300 en claro y gris-950/940/920/900 en oscuro, hefesto-ui-filament.css
 * :51-54 y :178-181). El `hover` claro (tono 500) queda fuera a propósito: ver la
 * decisión «Hover claro del primario» del plan.
 */
it('el relleno en reposo del primario se distingue ≥ 3:1 de las cuatro superficies de cada tema', function () {
    $paleta = Filament::getPanel('prueba')->getColors()['primary'];
    $mapa = ButtonComponent::make()->getColorMap($paleta);
    $p = invariantesDe('filament');
    $superficies = [
        'bg' => ['--hf-p-crema-100', '--hf-p-crema-50', '--hf-p-crema-200', '--hf-p-crema-300'],
        'dark:bg' => ['--hf-p-gris-950', '--hf-p-gris-940', '--hf-p-gris-920', '--hf-p-gris-900'],
    ];

    foreach ($superficies as $clave => $primitivos) {
        $relleno = Color::convertToHex($paleta[$mapa[$clave]]);

        foreach ($primitivos as $primitivo) {
            $r = ratioContraste($relleno, $p[$primitivo]);

            expect($r)->toBeGreaterThanOrEqual(3.0, sprintf(
                'Relleno %s (tono %d, %s) sobre %s (%s) mide %.2f:1.',
                $clave, $mapa[$clave], $relleno, $primitivo, $p[$primitivo], $r,
            ));
        }
    }
});
```

Esta tercera prueba es una guarda, no un rojo: medida con la fórmula WCAG, el tono 600 da 3,69–4,09:1 sobre
el crema y 3,54–4,13:1 sobre el oscuro con `#c6502c`, y también pasa con el `#d0512a` de la base. El
constructor la escribe igual en 1a; si en `42dddbc` falla, eso es un hallazgo: `bloqueo.md` con la salida y
PARA.

En `tests/TipografiaYMarcaTest.php`: borrar la prueba `it('Filament encuentra un tono legible en la paleta coral,
sobre claro y sobre oscuro', …)` entera (`:145-150` y la línea en blanco que la sigue) y el `use
Filament\Support\Colors\Color;` de `:3` (queda sin uso; Pint lo rechaza).

**Rojo** (corrido sobre `42dddbc` con solo esta prueba agregada):

- `bash $S/verificar.sh kit-linea-original-r2 1 --rojo 'vendor/bin/pest tests/HefestoPanelTest.php --filter="botón primario|tono 600" --fail-on-incomplete --fail-on-skipped'`
  → 2 fallan (`Tests: 2 failed`): «Botón primario en oscuro: texto #ffffff (tono 0) sobre #d0512a (tono 600) mide 4,29:1.» y, en «el tono 600…», `'#c6502c'` esperado contra `'#d0512a'` obtenido.

**1b. Código.** En `src/Filament/HefestoPanel.php`:

- Reemplazar el comentario y la constante de `:38-42` por:

```php
    /**
     * Primario de Filament: el coral de la marca. Filament genera la paleta en
     * OKLCH desde este color; el botón primario usa el tono 400 en claro y el 600
     * en oscuro (`ButtonComponent::getColorMap()`).
     */
    public const PRIMARIO = '#ff744b';

    /**
     * Tono 600 de la paleta primaria: el primitivo `--hf-p-coral-600`. El 600 que
     * genera Filament (#d0512a) deja el texto blanco del botón primario oscuro en
     * 4,29:1; con #c6502c mide 4,58:1 (fórmula WCAG, HefestoPanelTest).
     */
    public const PRIMARIO_600 = '#c6502c';
```

- En `register()`, `$panel->colors(['primary' => Color::hex(self::PRIMARIO)]);` pasa a
  `$panel->colors(['primary' => self::paletaPrimaria()]);`.
- Agregar, justo antes del docblock de `asset()`:

```php
    /**
     * La paleta que Filament genera desde el coral, con el tono 600 de la marca.
     *
     * @return array<int, string>
     */
    private static function paletaPrimaria(): array
    {
        $paleta = Color::hex(self::PRIMARIO);
        $paleta[600] = Color::convertToOklch(self::PRIMARIO_600);

        return $paleta;
    }
```

En `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Corregido`, una viñeta nueva **inmediatamente después** de la que
empieza con «- Tema del panel Filament: el foco de los controles ya se ve.»:

```markdown
- Tema del panel Filament: el botón primario en oscuro (texto blanco sobre el tono 600 que Filament genera desde el coral, `#d0512a`) medía 4,29:1, bajo el 4,5:1 de WCAG 1.4.3. `HefestoPanel` fija el tono 600 en el primitivo coral-600 (`#c6502c`, 4,58:1); el resto de la paleta es la que genera Filament. `HefestoPanelTest` mide los cuatro estados del botón (claro, oscuro y sus `hover`) con la fórmula WCAG, y el relleno en reposo contra las cuatro superficies de cada tema (≥ 3:1, WCAG 1.4.11).
```

**Verde** (corrido en la copia con el contrato aplicado):

- `bash $S/verificar.sh kit-linea-original-r2 1 'vendor/bin/pest tests/HefestoPanelTest.php tests/TipografiaYMarcaTest.php --fail-on-incomplete --fail-on-skipped'`
  → `Tests: 21 passed`: las 20 de antes más la guarda de 3:1. Las aserciones subieron con la comprobación de toda la paleta, así que no se fija la cifra.
- `bash $S/verificar.sh kit-linea-original-r2 1 'vendor/bin/phpstan analyse src/Filament/HefestoPanel.php --memory-limit=1G --no-progress'`
  → `[OK] No errors`.

Commit: `git -c core.fsmonitor=false commit --only -- tests/HefestoPanelTest.php tests/TipografiaYMarcaTest.php src/Filament/HefestoPanel.php CHANGELOG.md -m "fix(panel): el botón primario en oscuro llega a 4,5:1 con el tono 600 coral de la marca"`

## Tarea 2 — Candado de `bloqueTrasAncla` por tokens, y la función se va (obj. 4)

Archivos: `tests/TokensDeTemaTest.php`, `tests/Pest.php`, `tests/MovimientoReducidoEnPanelTest.php`,
`tests/ContrasteTokensTest.php`.

**2a. Prueba.** En `tests/TokensDeTemaTest.php`, reemplazar la prueba `it('ninguna prueba recorta un bloque de tema
por comentario', …)` (`:91-127`, hasta el final del archivo) por:

```php
it('ninguna prueba ni ayudante usa la función de recorte por ancla: los bloques de tema salen de bloquesDeTema()', function () {
    // El nombre se arma por partes para que esta prueba no se encuentre a sí misma.
    $nombre = 'bloque'.'Tras'.'Ancla';
    $prohibida = strtolower($nombre);

    // Lista blanca CERRADA: ruta relativa a tests/ => motivo. Vacía desde
    // kit-linea-original-r2 (la función ya no existe); una entrada nueva exige
    // cambiar esta prueba y decir por qué.
    $listaBlanca = [];

    foreach ($listaBlanca as $archivo => $motivo) {
        expect(is_file(__DIR__.'/'.$archivo))->toBeTrue("Lista blanca: {$archivo} no existe.");
        expect(trim($motivo))->not->toBe('', "Lista blanca: {$archivo} no dice el motivo.");
    }

    $culpables = [];
    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(__DIR__, FilesystemIterator::SKIP_DOTS));

    foreach ($archivos as $archivo) {
        if ($archivo->getExtension() !== 'php') {
            continue;
        }

        $relativo = substr($archivo->getPathname(), strlen(__DIR__) + 1);

        if (array_key_exists($relativo, $listaBlanca)) {
            continue;
        }

        // Por tokens: una llamada repartida en varias líneas, una definición, un
        // `callable` en texto o un nombre calificado cuentan; un comentario no.
        foreach (token_get_all((string) file_get_contents($archivo->getPathname())) as $token) {
            if (! is_array($token)) {
                continue;
            }

            [$tipo, $texto, $linea] = $token;
            $minusculas = strtolower($texto);

            $esNombre = in_array($tipo, [T_STRING, T_NAME_QUALIFIED, T_NAME_FULLY_QUALIFIED, T_NAME_RELATIVE], true)
                && ($minusculas === $prohibida || str_ends_with($minusculas, '\\'.$prohibida));
            $esTexto = in_array($tipo, [T_CONSTANT_ENCAPSED_STRING, T_ENCAPSED_AND_WHITESPACE], true)
                && str_contains($minusculas, $prohibida);

            if ($esNombre || $esTexto) {
                $culpables[] = $relativo.':'.$linea;
            }
        }
    }

    expect($culpables)->toBe([], "Usan {$nombre}() (recortar con bloquesDeTema()): ".implode(' | ', $culpables));

    // Lo que ya vigilaba la versión anterior: el ayudante de paletas no recorta por comentario.
    $anclas = [
        'Valores LIGHT (default)',
        'Regla 1: preferencia del OS',
        'Regla 2: activadores EXPLÍCITOS de dark',
        'Regla 3: override EXPLÍCITO a light',
        '[data-hf-theme="light"]',
        'En oscuro mandan los tonos claros de la paleta',
        'Tema Filament de Hefesto',
    ];
    $paletas = (string) file_get_contents(__DIR__.'/Helpers/PaletasYTonosDeAlerta.php');

    foreach ($anclas as $ancla) {
        expect(str_contains($paletas, "'".$ancla."'"))->toBeFalse("Helpers/PaletasYTonosDeAlerta.php recorta por el comentario «{$ancla}».");
    }
});
```

(Conserva la comprobación de anclas de `Helpers/PaletasYTonosDeAlerta.php` que ya hacía la prueba anterior: no se
debilita nada.)

**Rojo:**

- `bash $S/verificar.sh kit-linea-original-r2 2 --rojo 'vendor/bin/pest tests/TokensDeTemaTest.php --filter="recorte por ancla" --fail-on-incomplete --fail-on-skipped'`
  → 1 falla (`Tests: 1 failed (1 assertions)`), con culpables `Pest.php:72` (la definición) y `MovimientoReducidoEnPanelTest.php:98` (la llamada).

**2b. Código.**

- `tests/Pest.php`: borrar `bloqueTrasAncla()` entera con su docblock (`:71-84`) y la línea en blanco que la sigue.
- `tests/MovimientoReducidoEnPanelTest.php`: la prueba `it('ningún bloque de tema del panel rearma --hf-dur', …)`
  (`:96-105`) queda así:

```php
it('ningún bloque de tema del panel rearma --hf-dur', function () {
    // El bloque por su selector (`bloquesDeTema()`), no por un ancla de texto.
    $oscuro = bloquesDeTema()['filament·oscuro']['declaraciones'];

    // Redeclarado en `.dark`, dentro de un contenedor oscuro volvería a valer
    // 160 ms: el bloque de movimiento reducido solo alcanza a `:root`.
    expect($oscuro)->toHaveKey('--hf-text')
        ->not->toHaveKey('--hf-dur', 'hefesto-ui-filament.css redeclara --hf-dur en .dark.')
        ->not->toHaveKey('--hf-dur-slow', 'hefesto-ui-filament.css redeclara --hf-dur-slow en .dark.');
});
```

- `tests/ContrasteTokensTest.php:13-15`: el párrafo de los ayudantes queda así (deja de nombrar una función que ya no
  existe):

```php
 * Los helpers de medición (`cssHefestoUi`, `tokenHex`, `luminanciaRelativa`,
 * `ratioContraste`) viven en `tests/Pest.php` y los bloques de tema salen de
 * `bloquesDeTema()` (`tests/Helpers/TokensDeTema.php`): los comparte
 * `FocoVisibleTest.php` y allí no dependen del orden de carga.
```

**Verde:**

- `bash $S/verificar.sh kit-linea-original-r2 2 'vendor/bin/pest tests/TokensDeTemaTest.php tests/MovimientoReducidoEnPanelTest.php tests/ContrasteTokensTest.php --fail-on-incomplete --fail-on-skipped'`
  → `Tests: 20 passed (389 assertions)`.

Commit: `git -c core.fsmonitor=false commit --only -- tests/TokensDeTemaTest.php tests/Pest.php tests/MovimientoReducidoEnPanelTest.php tests/ContrasteTokensTest.php -m "test(tokens): bloqueTrasAncla desaparece y el candado lee tokens, no líneas"`

## Tarea 3 — Los comentarios de medición del panel dicen las cifras de la paleta actual (obj. 5a)

Archivos: `tests/TemaForjaTest.php`, `resources/css/hefesto-ui-filament.css` (solo comentarios).

**3a. Prueba.** En `tests/TemaForjaTest.php`, agregar este ayudante justo antes del docblock de `colorDeForja()`:

```php
/** Cifra WCAG con dos decimales y coma decimal, como la escriben los comentarios de la hoja. */
function cifraWcag(string $delante, string $fondo): string
{
    return number_format(ratioContraste($delante, $fondo), 2, ',', '').':1';
}

/** El comentario `/* … *\/` que termina justo antes de `$selector` (solo espacio en medio), o ''. */
function comentarioPegadoA(string $css, string $selector): string
{
    $pos = strpos($css, $selector);
    if ($pos === false) {
        return '';
    }
    $antes = rtrim(substr($css, 0, $pos));
    if (! str_ends_with($antes, '*/')) {
        return '';
    }
    $inicio = strrpos($antes, '/*');

    return $inicio === false ? '' : substr($antes, $inicio);
}
```

y esta prueba al final del archivo:

```php
/*
 * kit-linea-original-r2, tarea 3: los comentarios de medición del bloque oscuro
 * dicen las cifras de la paleta actual, calculadas acá con la fórmula WCAG.
 */
it('los comentarios de medición del bloque oscuro dicen las cifras de la paleta actual', function () {
    $css = cssHefestoUiFilament();
    $tarjeta = (string) colorDeTema('filament·oscuro', 'surface');

    foreach (['#161e2a', '#252e37', '6,11:1', 'petróleo', '`--hf-t-brasa-br`) el borde'] as $vieja) {
        expect(str_contains($css, $vieja))->toBeFalse("hefesto-ui-filament.css todavía dice «{$vieja}», de la paleta anterior.");
    }

    // «15:1» y «12:1» sueltos; «1,12:1» del bloque de impresión es otra cifra.
    expect((bool) preg_match('/(?<![\d,])(15|12):1/', $css))->toBeFalse('hefesto-ui-filament.css todavía dice 15:1 o 12:1, de la paleta anterior.');

    $esperadas = [
        'la etiqueta del KPI' => cifraWcag((string) colorDeForja('--hf-t-sb-mut'), $tarjeta),
        'el valor del KPI y el título de tarjeta' => cifraWcag((string) colorDeTema('filament·oscuro', 'text'), $tarjeta),
        'el borde de foco de un campo' => cifraWcag((string) colorDeTema('filament·oscuro', 'accent-strong'), $tarjeta),
    ];

    // Cada cifra en el comentario que va PEGADO a su regla (solo espacio entre «*/» y el selector),
    // no en cualquier parte de la hoja.
    $reglas = [
        'la etiqueta del KPI' => '.dark .fi-wi-stats-overview-stat-label',
        'el valor del KPI y el título de tarjeta' => '.dark .fi-section-header-heading',
        'el borde de foco de un campo' => '.dark .fi-ta-ctn',
    ];

    foreach ($esperadas as $que => $cifra) {
        $comentario = comentarioPegadoA($css, $reglas[$que]);

        expect($comentario)->not->toBe('', "La regla de {$que} no tiene un comentario pegado.")
            ->and(str_contains($comentario, $cifra))->toBeTrue("El comentario sobre {$que} no dice {$cifra}.");
    }

    // La justificación vieja del `!important` (la regla clara ya no lo lleva) no puede quedar.
    expect(str_contains($css, 'porque la regla clara de este archivo también lo'))->toBeFalse('Sigue la justificación vieja del !important.');
});
```

**Rojo:**

- `bash $S/verificar.sh kit-linea-original-r2 3 --rojo 'vendor/bin/pest tests/TemaForjaTest.php --filter="comentarios de medición" --fail-on-incomplete --fail-on-skipped'`
  → 1 falla: «hefesto-ui-filament.css todavía dice «#161e2a», de la paleta anterior.»

**3b. Comentarios.** En `resources/css/hefesto-ui-filament.css`, cuatro reemplazos de texto exacto (no cambia ninguna
declaración):

1. Reemplazar exactamente:

```css
 * La regla clara de más arriba la pinta con `--hf-t-tinta` (#252e37), correcta
 * sobre papel. Sin esta contraparte quedaba en 1,22:1 sobre la tarjeta oscura
 * (#161e2a), contra un mínimo AA de 4,5:1: en la pantalla se veían los NÚMEROS y
 * no se veía qué significaba cada uno.
```

   por:

```css
 * Antes la regla clara la pintaba con una tinta oscura fija, correcta sobre
 * papel. Sin esta contraparte quedaba en 1,22:1 sobre la tarjeta oscura de
 * entonces, contra un mínimo AA de 4,5:1: en la pantalla se veían los NÚMEROS y
 * no se veía qué significaba cada uno.
```

2. Reemplazar exactamente:

```css
 * Va con `--hf-t-sb-mut`, el tono que este mismo paquete ya usa para texto
 * atenuado sobre fondo oscuro: 6,11:1 sobre la tarjeta, claramente legible y
 * subordinado al valor (15:1), que es la jerarquía que corresponde. En papel no
 * hay fondo oscuro: el bloque de impresión lo redefine al atenuado de la hoja.
 *
 * Hace falta `!important` porque la regla clara de este archivo también lo
 * lleva; sin él ganaría la de arriba por orden.
```

   por:

```css
 * Va con `--hf-t-sb-mut` (#a5a79e), el tono que este mismo paquete ya usa para
 * texto atenuado sobre fondo oscuro: 7,53:1 sobre la tarjeta (`--hf-surface`,
 * #141511), claramente legible y subordinado al valor (`--hf-text`, 16,01:1),
 * que es la jerarquía que corresponde. En papel no hay fondo oscuro: el bloque de
 * impresión lo redefine al atenuado de la hoja.
 *
 * El `!important` se conserva tal cual: con 0,2,0 esta regla ya le gana a la
 * clara (0,1,0), que hoy no lo lleva.
```

3. Reemplazar exactamente:

```css
/* El título de cada tarjeta. Mismo motivo que los tres de abajo: arriba se
   pinta de petróleo oscuro y el bloque oscuro no lo enumeraba, así que sobre la
   tarjeta oscura quedaba en 1,36:1 —medido con getComputedStyle en el escritorio
   de un sistema anfitrión, el 2026-08-18—. Con el color que ya usa el título de página
   sube a 15:1. */
```

   por:

```css
/* El título de cada tarjeta. Mismo motivo que los tres de abajo: arriba se
   pintaba con un tono oscuro fijo y el bloque oscuro no lo enumeraba, así que sobre
   la tarjeta oscura quedaba en 1,36:1 —medido con getComputedStyle en el escritorio
   de un sistema anfitrión, el 2026-08-18—. Con `--hf-text` (#f0f0e8), el color del
   título de página, mide 16,01:1 sobre la tarjeta (#141511). */
```

4. Reemplazar exactamente:

```css
      `--hf-accent-strong` (en oscuro, `--hf-t-brasa-br`) el borde queda sobre 12:1. No es cosmético: los sistemas del
```

   por:

```css
      `--hf-accent-strong` (en oscuro, coral-300 #ff916f) el borde mide 8,32:1 sobre
      la tarjeta (#141511). No es cosmético: los sistemas del
```

**Verde:**

- `bash $S/verificar.sh kit-linea-original-r2 3 'vendor/bin/pest tests/TemaForjaTest.php tests/TemaFilamentTest.php tests/ImpresionGanaAlTemaTest.php --fail-on-incomplete --fail-on-skipped'`
  → en verde: 0 fallan y 0 saltadas.

Commit: `git -c core.fsmonitor=false commit --only -- tests/TemaForjaTest.php resources/css/hefesto-ui-filament.css -m "docs(forja): los comentarios de medición del oscuro dicen las cifras de la paleta actual"`

## Tarea 4 — Encabezado de tabla: los dos temas medidos y la diferencia escrita (obj. 5b)

Archivos: `tests/TemaForjaTest.php`, `resources/css/hefesto-ui-filament.css` (solo un comentario nuevo).

**4a. Prueba,** al final de `tests/TemaForjaTest.php` (usa `cifraWcag()` de la Tarea 3):

```php
/*
 * kit-linea-original-r2, tarea 4: el encabezado de tabla usa `--hf-muted` en
 * claro y `--hf-accent-strong` en oscuro. Los dos pasan 4,5:1, así que la
 * diferencia se conserva, escrita y medida.
 */
it('el encabezado de tabla mide ≥ 4,5:1 en los dos temas y la diferencia está escrita', function () {
    $sin = forjaSinComentarios();

    expect((bool) preg_match('/(?:^|\n)\.fi-ta-header-cell\s*\{[^}]*background:var\(--hf-surface-2\);\s*color:var\(--hf-muted\);/', $sin))
        ->toBeTrue('El encabezado claro ya no es --hf-muted sobre --hf-surface-2.');
    expect((bool) preg_match('/\n\.dark \.fi-ta-header-cell\s*\{\s*background:var\(--hf-surface\);\s*color:var\(--hf-accent-strong\);/', $sin))
        ->toBeTrue('El encabezado oscuro ya no es --hf-accent-strong sobre --hf-surface.');

    $pares = [
        'claro' => [(string) colorDeTema('filament·claro', 'muted'), (string) colorDeTema('filament·claro', 'surface-2')],
        'oscuro' => [(string) colorDeTema('filament·oscuro', 'accent-strong'), (string) colorDeTema('filament·oscuro', 'surface')],
    ];

    foreach ($pares as $tema => [$texto, $fondo]) {
        expect(ratioContraste($texto, $fondo))->toBeGreaterThanOrEqual(4.5, "Encabezado de tabla en {$tema}: {$texto} sobre {$fondo}.");
    }

    expect(preg_match('#/\*((?:(?!\*/).)*)\*/\s*\.dark \.fi-ta-header-cell\b#s', cssHefestoUiFilament(), $comentario))
        ->toBe(1, 'La regla .dark .fi-ta-header-cell no lleva encima el comentario que explica la diferencia.');

    expect($comentario[1])
        ->toContain('--hf-muted')
        ->toContain('--hf-accent-strong')
        ->toContain(cifraWcag(...$pares['claro']))
        ->toContain(cifraWcag(...$pares['oscuro']));
});
```

**Rojo** (sobre HEAD después del commit de la Tarea 3, porque usa `cifraWcag()` de esa tarea):

- `bash $S/verificar.sh kit-linea-original-r2 4 --rojo 'vendor/bin/pest tests/TemaForjaTest.php --filter="encabezado de tabla" --fail-on-incomplete --fail-on-skipped'`
  → 1 falla: «La regla .dark .fi-ta-header-cell no lleva encima el comentario que explica la diferencia.» (las dos reglas y los dos contrastes ya pasan: 6 aserciones antes de esa).

**4b. Comentario.** Inmediatamente encima de `.dark .fi-ta-header-cell { background:var(--hf-surface);
color:var(--hf-accent-strong); }` (`:455` en `42dddbc`; queda después de la regla
`.dark .fi-wi-stats-overview-stat-label`), sin cambiar la regla:

```css
/* Encabezado de tabla: en claro va con `--hf-muted` (#59614f, 5,30:1 sobre
   `--hf-surface-2` #eae9df) y en oscuro con `--hf-accent-strong` (#ff916f,
   8,32:1 sobre `--hf-surface` #141511). La diferencia se conserva: los dos pasan
   4,5:1 con la fórmula WCAG (lo mide TemaForjaTest). */
```

**Verde:**

- `bash $S/verificar.sh kit-linea-original-r2 4 'vendor/bin/pest tests/TemaForjaTest.php tests/TemaFilamentTest.php tests/ImpresionGanaAlTemaTest.php tests/TokensEnCapasTest.php tests/TokensEsperadosTest.php --fail-on-incomplete --fail-on-skipped'`
  → todas pasan, 0 fallan y 0 saltadas. `TokensEnCapasTest` y `TokensEsperadosTest` son los contratos de «ningún
  token cambia de valor» (crítica de Codex 4-dic, obj. 4).

Commit: `git -c core.fsmonitor=false commit --only -- tests/TemaForjaTest.php resources/css/hefesto-ui-filament.css -m "test(forja): el encabezado de tabla se mide en los dos temas y la diferencia queda escrita"`

## Verificación final

**Constructor (local; en local nada de suites, PHPStan completo, builds ni navegador):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-linea-original-r2/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-linea-original-r2 final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-linea-original-r2 final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-linea-original-r2 final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (remoto, tras empujar HEAD a la rama del PR #25):**

- `bash $S/verificar.sh kit-linea-original-r2 final 'gh pr checks 25 -R Hefesto-spa/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 25 -R Hefesto-spa/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 25 -R Hefesto-spa/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && test "$(gh pr checks 25 -R Hefesto-spa/hefesto-laravel-ui --json name,bucket -q ".[] | select(.name == \"Bancos de navegador\") | .bucket")" = pass'`
  → al menos un check; todos en `pass` o `skipping` (un `cancel` o una lista vacía no valen); el `headRefOid` del PR
  igual a `git rev-parse HEAD`; y el job **`Bancos de navegador`** en `pass` (corrió y pasó: `skipping` no vale para
  ese job). El nombre sale de `.github/workflows/bancos-navegador.yml:66`. Hoy los checks están en `fail` porque
  Actions está bloqueado por facturación: este final no se cumple hasta que se destrabe.

## Criterios de aceptación

- El botón primario de Filament, con la paleta que registra `HefestoPanel`, mide ≥ 4,5:1 (WCAG exacto) en claro, en
  oscuro y en sus dos `hover`; el claro queda igual que en `42dddbc`.
- `bloqueTrasAncla` no existe en `tests/` (ni llamada, ni definición, ni texto), lo vigila un candado por tokens con
  lista blanca cerrada, y la prueba de `--hf-dur` lee el bloque por su selector.
- Los comentarios de medición del bloque oscuro de `hefesto-ui-filament.css` dicen las cifras de la paleta actual,
  calculadas por la prueba; las cifras y colores viejos no vuelven.
- El encabezado de tabla mide ≥ 4,5:1 en claro (5,30:1) y en oscuro (8,32:1), y la diferencia queda escrita encima de
  la regla oscura.
- Ninguna aserción existente se debilita; ningún token cambia de valor.
- **Firefox (obj. 7):** hacia `develop` el job `Bancos de navegador` corre solo Chromium (`HF_BANCOS_MOTORES`). La
  parte de Firefox del banco de la línea (y de todos los bancos) se mide al llevar `develop` a `main` o con
  `workflow_dispatch`, y **no se da por verificada en este PR**.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma (este plan no trae `## Docker permitido`).
- Prohibido inspeccionar procesos, contenedores o servicios ajenos (`ps`, `pgrep`, `docker inspect`, `systemctl`
  sobre lo que no lanzó el propio constructor).
- Prohibido leer `.env`, variables de entorno, credenciales o llaves (de este repo, de otros repos, servicios o
  usuarios); `HF_BANCOS_MOTORES` no se fija ni se lee a mano en local.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`; nunca se edita a mano.
- En local, solo el test puntual de cada tarea, siempre por `verificar.sh` con el comando literal de esa tarea:
  sin suite completa, sin PHPStan completo, sin builds (`npm run …`), sin `carga-segura`, sin navegador ni
  Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y` (los bancos corren en GitHub).
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- No se toca la rama `feature/claude-kit-densidad-acotada` (PR #26): ni checkout, ni merge, ni rebase, ni cherry-pick.
- Commit local por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>` (el índice es compartido), mensajes en español, **sin
  atribución a ninguna IA** (ni `Co-Authored-By`). Sin push, PR ni merge: los hace el arquitecto.
- `.githooks/`, `.env` y `vendor/` no se tocan; `composer.json` no se edita.

## Respuesta a la crítica de Codex (4-dic)

1. Referencias: `utilities.css` y `ButtonComponentColorMap` llevan su ruta completa en `vendor/`. El nombre del job
   está en `bancos-navegador.yml:66`. El repo es `Hefesto-spa/hefesto-laravel-ui`.
2. Paleta: la segunda prueba de la Tarea 1 exige que cada tono, salvo el 600, sea exactamente el que genera Filament,
   con las mismas claves.
3. Comentarios: cada cifra se busca en el comentario pegado a su regla (`comentarioPegadoA()`), no en toda la hoja.
   Además se prohíbe la justificación vieja del `!important`.
4. «Ningún token cambia de valor»: `TokensEnCapasTest` y `TokensEsperadosTest` entran en el verde de la Tarea 4.
5. **El candado se puede evadir renombrando la función:** no se incorpora. Detectar «cualquier función que recorte
   un bloque por comentario» exige un análisis semántico. Un patrón de texto daría falsos positivos con los
   ayudantes por selector (`TemaFilamentTest.php:134-145`), o seguiría siendo evadible con otro nombre. El candado
   cubre lo que la crítica del r1 pidió: que esa función no vuelva, con su nombre en cualquier forma. El límite
   queda escrito en la Decisión 2, y la revisión lo mira en el diff.
6. El rojo de la Tarea 4 corre después del commit de la Tarea 3. Lo dicen el «Estado» y la propia tarea.

## Fuera de alcance

- Reejecutar o resellar `kit-linea-original` (r1).
- Otros componentes de Filament con color (`LinkComponent`, `BadgeComponent`, `IconButtonComponent`,
  `ToggleComponent`…): miden con la misma paleta pero no son objeción de la crítica. El cambio del tono 600 los
  oscurece apenas (mejor contraste sobre claro). Si se quieren medir, es otro plan.
- Quitar el `!important` de `.dark .fi-wi-stats-overview-stat-label` o la regla misma (hoy `--hf-muted` del oscuro
  es el mismo `#a5a79e`): solo se corrige su comentario.
- Cambiar el color del encabezado de tabla en cualquiera de los dos temas.
- `.github/workflows/*`, `tests/BancosDeNavegadorEnCiTest.php`, los bancos `tests/navegador/*.py`.
- Versión y tag: la entrada queda bajo `## [Sin publicar]`; el tag lo pone César tras el merge verificado.
- `/design-sync`: después del merge hay que llevar al sistema de diseño el tono 600 de la paleta primaria
  (`#c6502c`, primitivo coral-600) y el `hover` claro medido (2,46–2,73:1 sobre el crema, decisión 4). Lo hace
  el arquitecto, no el constructor.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T01:16:30-03:00
slug: kit-linea-original-r2
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-linea-original/.superpowers/minimax/kit-linea-original-r2/plan.md
sha256 del plan criticado: 10300d8ed21f4c5de15b3c00484455ef570f38af2ac581cecd4ab84b9e268939
HEAD del repo: 42dddbc7b16257fb8bfb9cc30b6d4ea8052afbde
rc de codex_lectura: 0
----
1. **Referencias de archivo/línea incorrectas.** En [plan.md:86-89] se cita `resources/css/utilities.css`, pero no existe; el archivo real es `vendor/filament/support/resources/css/utilities.css:261-263`. También `ButtonComponentColorMap` está en `vendor/filament/support/src/View/Components/ColorMaps/ButtonComponentColorMap.php`. En [plan.md:134,665] se atribuye el nombre del job a la línea 69, pero está en `.github/workflows/bancos-navegador.yml:66` (la 69 es comentario). Corrigir todas las rutas y líneas.

2. **La prueba del botón no protege toda la paleta.** La prueba propuesta en [plan.md:202-226] solo fija los tonos 600 y 400. Una implementación podría alterar 50, 100, 300, 500, 700, etc., y pasar. Esto contradice [plan.md:670-671] y la afirmación de que el resto lo genera Filament. Añadir una aserción que compare cada tono salvo 600 con `Color::hex(HefestoPanel::PRIMARIO)` y fije 600 al primitivo esperado.

3. **La prueba de comentarios acepta texto en cualquier lugar.** En [plan.md:473-493] se usa `str_contains($css, $cifra)`, por lo que las cifras pueden ponerse en un comentario irrelevante mientras permanece la explicación falsa de `!important` de `resources/css/hefesto-ui-filament.css:451-452`. Extraer y validar los comentarios asociados a cada regla (`:454`, `:461` y `:484-486`) y rechazar explícitamente la justificación antigua.

4. **“Ningún token cambia de valor” no se verifica en las tareas 3/4.** El criterio aparece en [plan.md:678], pero los comandos de [plan.md:582] y [plan.md:645] no ejecutan los contratos existentes de [tests/TokensEnCapasTest.php:42-50] ni [tests/TokensEsperadosTest.php:9-17]. Añadirlos al verde final de la tarea 4, o crear una prueba equivalente.

5. **El candado se evade renombrando el helper.** El escáner propuesto en [plan.md:367-388] solo busca `bloqueTrasAncla`; el propio plan admite que una función distinta que conserve el recorte por comentario pasa. Eso deja incumplible automáticamente la intención de [plan.md:672-673]. Añadir una comprobación estructural contra extractores de bloques por posición/comentario, con una lista blanca explícita para los helpers selectoriales existentes como [tests/TemaFilamentTest.php:134-145].

6. **El rojo de la tarea 4 no es reproducible sobre HEAD limpio.** La prueba de [plan.md:591-624] depende de `cifraWcag()` introducida en la tarea 3, pero [tests/TemaForjaTest.php:24-35] no la tiene en HEAD. Por tanto el comando rojo de [plan.md:629] falla por función indefinida, no por el comentario ausente como afirma. Hacer la prueba autosuficiente, mover el helper a un archivo compartido antes del rojo, o declarar formalmente que el rojo corre después del verde de la tarea 3 y retirar la afirmación de que todos los rojos son sobre `42dddbc`.

El cierre remoto sí exige `Bancos de navegador=pass`, rechaza listas vacías o estados distintos de `pass|skipping`, y compara `headRefOid` con el HEAD local.

CRITICA: OBJECIONES
1. **Referencias de archivo/línea incorrectas.** En [plan.md:86-89] se cita `resources/css/utilities.css`, pero no existe; el archivo real es `vendor/filament/support/resources/css/utilities.css:261-263`. También `ButtonComponentColorMap` está en `vendor/filament/support/src/View/Components/ColorMaps/ButtonComponentColorMap.php`. En [plan.md:134,665] se atribuye el nombre del job a la línea 69, pero está en `.github/workflows/bancos-navegador.yml:66` (la 69 es comentario). Corrigir todas las rutas y líneas.

2. **La prueba del botón no protege toda la paleta.** La prueba propuesta en [plan.md:202-226] solo fija los tonos 600 y 400. Una implementación podría alterar 50, 100, 300, 500, 700, etc., y pasar. Esto contradice [plan.md:670-671] y la afirmación de que el resto lo genera Filament. Añadir una aserción que compare cada tono salvo 600 con `Color::hex(HefestoPanel::PRIMARIO)` y fije 600 al primitivo esperado.

3. **La prueba de comentarios acepta texto en cualquier lugar.** En [plan.md:473-493] se usa `str_contains($css, $cifra)`, por lo que las cifras pueden ponerse en un comentario irrelevante mientras permanece la explicación falsa de `!important` de `resources/css/hefesto-ui-filament.css:451-452`. Extraer y validar los comentarios asociados a cada regla (`:454`, `:461` y `:484-486`) y rechazar explícitamente la justificación antigua.

4. **“Ningún token cambia de valor” no se verifica en las tareas 3/4.** El criterio aparece en [plan.md:678], pero los comandos de [plan.md:582] y [plan.md:645] no ejecutan los contratos existentes de [tests/TokensEnCapasTest.php:42-50] ni [tests/TokensEsperadosTest.php:9-17]. Añadirlos al verde final de la tarea 4, o crear una prueba equivalente.

5. **El candado se evade renombrando el helper.** El escáner propuesto en [plan.md:367-388] solo busca `bloqueTrasAncla`; el propio plan admite que una función distinta que conserve el recorte por comentario pasa. Eso deja incumplible automáticamente la intención de [plan.md:672-673]. Añadir una comprobación estructural contra extractores de bloques por posición/comentario, con una lista blanca explícita para los helpers selectoriales existentes como [tests/TemaFilamentTest.php:134-145].

6. **El rojo de la tarea 4 no es reproducible sobre HEAD limpio.** La prueba de [plan.md:591-624] depende de `cifraWcag()` introducida en la tarea 3, pero [tests/TemaForjaTest.php:24-35] no la tiene en HEAD. Por tanto el comando rojo de [plan.md:629] falla por función indefinida, no por el comentario ausente como afirma. Hacer la prueba autosuficiente, mover el helper a un archivo compartido antes del rojo, o declarar formalmente que el rojo corre después del verde de la tarea 3 y retirar la afirmación de que todos los rojos son sobre `42dddbc`.

El cierre remoto sí exige `Bancos de navegador=pass`, rechaza listas vacías o estados distintos de `pass|skipping`, y compara `headRefOid` con el HEAD local.

CRITICA: OBJECIONES
```

PLAN_LISTO
