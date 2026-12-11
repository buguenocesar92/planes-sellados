# filament-foco-visible — el foco de teclado se ve en los controles del panel Filament

Bug reportado desde `hefesto-scaffold` (build real, 2026-12-01): en el panel con el tema «Forja» el botón primario
no muestra foco (capturas con y sin foco idénticas) y el foco del botón gris «Ayuda» es un anillo al 10 % de
opacidad. Incumple WCAG 2.2 AA 2.4.7 (foco visible) y 1.4.11 (3:1 del indicador).
Repo `hefesto-laravel-ui`, rama `bugfix/claude-filament-foco-visible` (worktree propio, base `origin/develop` 3a36de6).
Convenciones: `DESIGN.md` y la skill `blade-livewire-design`.

## Estado al retomar (1-dic, 20:35)

El código de las dos tareas YA está commiteado en la rama: `8c6a3a1` (Tarea 1, las pruebas) y `01dcecf` (Tarea 2, el
CSS y el CHANGELOG). El worktree original se perdió con `/tmp`, y con él `verificacion.txt`. Lo que falta es la
EVIDENCIA y corregir lo que la verificación descubra:

- Rojos de las Tareas 1 y 2: el defecto ya no está en HEAD. Para reproducirlo, restaurar temporalmente la hoja
  anterior con `git show 3a36de6:resources/css/hefesto-ui-filament.css > resources/css/hefesto-ui-filament.css`,
  correr los `verificar.sh … --rojo` de las Tareas 1 y 2 tal como están escritos, y devolver la hoja con
  `git checkout -- resources/css/hefesto-ui-filament.css`. Ese paso no se commitea. Confirmar con `git status` que
  la hoja quedó igual a HEAD.
- Verdes de las Tareas 1 y 2 y la verificación final, tal como están escritos.
- El entorno del banco: `.venv-a11y` vive fuera del worktree, en `~/ai-worktrees/_venvs/hefesto-laravel-ui-a11y`
  (Playwright instalado; Chromium en `~/.cache/ms-playwright`). Antes de correr el banco: `ln -s` no sirve (el
  arquitecto rechaza enlaces que salen del repo); copiarlo con `cp -a ~/ai-worktrees/_venvs/hefesto-laravel-ui-a11y
  .venv-a11y`, y al terminar TODA la verificación, borrar la copia con `rm -rf .venv-a11y` (está en `.gitignore`;
  nunca se commitea). No crear otro venv ni instalar nada con red.
- Si un verde falla, se corrige en un commit nuevo (`fix(foco): …`), sin reescribir los dos commits existentes.

## Diagnóstico

- `resources/css/hefesto-ui-filament.css:293`: `.fi-btn.fi-color-primary, .fi-btn-color-primary { box-shadow:0 10px 22px -10px …; }`.
  Filament dibuja su indicador de foco con `box-shadow` (`--tw-ring-shadow`) en
  `.fi-btn:not(.fi-disabled):not([disabled]):focus-visible` (`vendor/filament/filament/dist/theme.css`), y ese CSS
  vive en `@layer components`. La regla del tema no tiene capa, así que gana siempre: el `box-shadow` del foco se
  reemplaza por la sombra decorativa y el botón primario enfocado se ve igual que sin foco.
- Botones sin color (gris, «Ayuda»): Filament usa `--tw-ring-color: color-mix(in oklab, var(--gray-950) 10%, transparent)`
  (en oscuro, blanco al 20 %). No llega a 3:1.
- El propio tema ya lo sabe para los componentes `<x-hefesto::*>` (`hefesto-ui-filament.css:64-70`: «el anillo es una
  `box-shadow` y aquí dentro se pierde… El indicador real es un `outline`»), pero no aplica esa regla a los controles
  de Filament: en todo el archivo no hay ni un `outline` declarado (`grep -n outline` solo da comentarios).
- La barra lateral es oscura también en tema claro (`:203-207`, degradado `#293d59 → #151f2f`): ahí `--hf-focus`
  claro (`--hf-t-acero` `#44566c`, `:71`) no contrasta; hace falta un color claro (`--hf-t-cielo` `#91c5f3`).
- Pruebas que leen este CSS como texto y deben seguir verdes: `tests/TemaFilamentTest.php` (en especial `:34`
  «toda regla de color tiene su contraparte en modo oscuro» y `:283` «ninguna regla del tema anima all…») y
  `tests/FocoVisibleTest.php`. Ayudantes disponibles en `tests/Pest.php`: `cssHefestoUiFilament()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un bloque de reglas CSS en la hoja del tema; no hay estructura
  de objetos que ordenar.

## Tarea 1 — Banco de navegador que reproduce el defecto (queda en rojo)

**Archivos:** `tests/FocoDelPanelNavegadorTest.php` (nuevo), `tests/navegador/foco-del-panel.py` (nuevo).

Mismo patrón que `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` (banco estático en
`build/`, se salta —no se finge— sin `.venv-a11y/bin/python`; cada navegador y contexto se cierran en `finally`; un
`TimeoutError` cuenta como fallo).

**Banco (`build/foco-del-panel/{claro,oscuro}.html`), generado por el test PHP:**

- Carga DOS hojas en este orden, como el panel real: primero el CSS compilado de Filament
  (`vendor/filament/filament/dist/theme.css`, incrustado en un `<style>`), después `cssHefestoUiFilament()`.
  Si falta el archivo de Filament, el test se salta con el motivo.
- `<html lang="es">`, con `class="dark"` en la página oscura. Cuerpo con el armazón del panel:
  `<body class="fi-body"><div class="fi-layout">` + barra lateral + `<div class="fi-main-ctn"><main class="fi-main"><section class="fi-section">…`.
- Controles, con el marcado REAL de Filament rendido con `Blade::render()` (el `TestCase` ya registra
  `FilamentServiceProvider`): `<x-filament::button id="p-primario">Guardar</x-filament::button>`,
  `<x-filament::button id="p-gris" color="gray">Ayuda</x-filament::button>`,
  `<x-filament::button id="p-peligro" color="danger">Eliminar</x-filament::button>`,
  `<x-filament::link id="p-enlace" href="#">Revisar</x-filament::link>` y un
  `<x-filament::icon-button id="p-icono" icon="heroicon-m-question-mark-circle" label="Ayuda" />`.
  Si un componente no rinde bajo Testbench, se escribe su marcado a mano copiando las clases del HTML que emite la
  vista del vendor (`vendor/filament/support/resources/views/components/`), y se cita el archivo en un comentario.
- Barra lateral a mano, con las clases de `vendor/filament/filament/resources/views/components/sidebar/`:
  `<aside class="fi-sidebar fi-sidebar-open"><nav class="fi-sidebar-nav"><ul class="fi-sidebar-nav-groups"><li class="fi-sidebar-group"><ul class="fi-sidebar-group-items"><li class="fi-sidebar-item"><a id="p-lateral" class="fi-sidebar-item-btn" href="#"><span class="fi-sidebar-item-label">Clientes</span></a></li>…`.

**`foco-del-panel.py` mide en Chromium (1440×900), en las dos páginas, para cada id
(`p-primario`, `p-gris`, `p-peligro`, `p-enlace`, `p-icono`, `p-lateral`):**

1. Llega al control con la tecla Tab (nunca `element.focus()` desde script: tiene que cumplirse
   `el.matches(':focus-visible')`; si no se cumple, falla).
2. El indicador es un contorno: `outline-style` computado `solid` y `outline-width` ≥ 2 px (se espera 3 px).
3. Contraste del color del contorno ≥ 3:1 contra el fondo que lo rodea: el `background-color` opaco del ancestro más
   cercano que lo tenga; si ese ancestro pinta un degradado (`background-image`), contra CADA color del degradado.
   La fórmula de luminancia relativa es la de WCAG, escrita en el script.
4. La captura del control (su caja más 8 px por lado) con foco es distinta, byte a byte, de la misma captura sin
   foco (tras `page.mouse.click` en una zona vacía y `blur`). Es la comprobación directa del reporte.
5. Con `reduced_motion="reduce"` el contorno sigue presente (no depende de una transición).
6. Sin errores de consola. Guarda capturas con foco de cada control en `--capturas`
   (`build/foco-del-panel/capturas/`), claro y oscuro.

El script imprime una línea por control y página (`OK`/`FALLA`, ancho, color, razón de contraste) y sale con 1 si
algo falla.

**Verificación (rojo: el defecto existe hoy):**

- `bash $S/verificar.sh filament-foco-visible 1 --rojo 'vendor/bin/pest tests/FocoDelPanelNavegadorTest.php'`
  → falla, y la salida nombra al menos `p-primario` y `p-gris`. Si NO falla, el banco no reproduce el defecto:
  escribir `bloqueo.md` con la salida y no seguir.

Commit de la Tarea 1: solo las pruebas (`test: …`).

## Tarea 2 — El tema declara el foco como contorno

**Archivos:** `resources/css/hefesto-ui-filament.css`, `tests/FocoDelPanelFilamentTest.php` (nuevo), `CHANGELOG.md`.

**Contrato:**

- Un bloque nuevo en la sección «BOTONES / BADGES / FORM / TABLAS» del tema, con comentario que explique el porqué
  (la sombra decorativa pisa el anillo de Filament). Una regla cuya lista de selectores incluye, tal cual:
  `.fi-btn:focus-visible`, `.fi-icon-btn:focus-visible`, `.fi-link:focus-visible`,
  `.fi-dropdown-list-item:focus-visible`, `.fi-tabs-item:focus-visible`, `.fi-topbar-item-btn:focus-visible`,
  `.fi-pagination-item-btn:focus-visible`; cuerpo: `outline:3px solid var(--hf-focus) !important; outline-offset:2px;`.
  `--hf-focus` ya cambia solo entre claro (`:71`) y oscuro (`:175`).
- Barra lateral: una regla con `.fi-sidebar .fi-sidebar-item-btn:focus-visible`, `.fi-sidebar .fi-sidebar-group-btn:focus-visible`
  y `.fi-sidebar .fi-icon-btn:focus-visible`; cuerpo: `outline:3px solid var(--hf-t-cielo) !important;` con un
  `outline-offset` que no quede recortado por el `overflow` de la barra (negativo si hace falta; lo decide el banco).
- No se quita la sombra decorativa del botón primario ni se toca el anillo de Filament: el contorno se suma.
- Ninguna `transition` sobre `outline` (lo vigila `TemaFilamentTest.php:283`). Sin colores literales nuevos.
- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Corregido`: una entrada que diga qué fallaba, el criterio WCAG y
  que se midió en el navegador con el CSS real de Filament.

**Test (escribirlo primero en `tests/FocoDelPanelFilamentTest.php`):**

```php
<?php

/*
 * El foco del panel Filament (reporte del 2026-12-01 desde hefesto-scaffold):
 * la sombra decorativa del botón primario pisaba el anillo de foco de Filament
 * y el botón enfocado se veía igual que sin foco (WCAG 2.4.7).
 */

/** El tema sin comentarios CSS. */
function temaFilamentSinComentariosParaFoco(): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', cssHefestoUiFilament());
}

/** Cuerpos de las reglas cuya lista de selectores contiene exactamente $selector. */
function cuerposDeLaReglaDeFoco(string $selector): array
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', temaFilamentSinComentariosParaFoco(), $reglas, PREG_SET_ORDER);

    $cuerpos = [];

    foreach ($reglas as [, $selectores, $cuerpo]) {
        $lista = array_map(
            fn (string $s): string => trim((string) preg_replace('/\s+/', ' ', $s)),
            explode(',', $selectores)
        );

        if (in_array($selector, $lista, true)) {
            $cuerpos[] = $cuerpo;
        }
    }

    return $cuerpos;
}

it('el tema dibuja el foco de los controles del panel con un contorno', function (string $selector) {
    $conContorno = array_filter(
        cuerposDeLaReglaDeFoco($selector),
        fn (string $cuerpo): bool => (bool) preg_match('/outline\s*:\s*3px\s+solid\s+var\(--hf-focus\)\s*!important/', $cuerpo)
    );

    expect($conContorno)->not->toBe([],
        "El tema no declara `outline:3px solid var(--hf-focus) !important` para `{$selector}`: ".
        'la sombra del tema pisa el anillo de Filament y el foco no se ve.'
    );
})->with([
    '.fi-btn:focus-visible',
    '.fi-icon-btn:focus-visible',
    '.fi-link:focus-visible',
    '.fi-dropdown-list-item:focus-visible',
    '.fi-tabs-item:focus-visible',
    '.fi-topbar-item-btn:focus-visible',
    '.fi-pagination-item-btn:focus-visible',
]);

it('en la barra lateral oscura el foco usa un color claro', function (string $selector) {
    $conContorno = array_filter(
        cuerposDeLaReglaDeFoco($selector),
        fn (string $cuerpo): bool => (bool) preg_match('/outline\s*:\s*3px\s+solid\s+var\(--hf-t-cielo\)\s*!important/', $cuerpo)
    );

    expect($conContorno)->not->toBe([],
        "`{$selector}` no declara un contorno con `--hf-t-cielo`: el foco del panel (acero) no contrasta ".
        'sobre la barra lateral, que es oscura también en tema claro.'
    );
})->with([
    '.fi-sidebar .fi-sidebar-item-btn:focus-visible',
    '.fi-sidebar .fi-sidebar-group-btn:focus-visible',
    '.fi-sidebar .fi-icon-btn:focus-visible',
]);

it('ninguna regla del tema apaga el contorno de un control de Filament', function () {
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', temaFilamentSinComentariosParaFoco(), $reglas, PREG_SET_ORDER);

    $culpables = [];

    foreach ($reglas as [, $selectores, $cuerpo]) {
        if (preg_match('/outline\s*:\s*(none|0)\b/', $cuerpo)) {
            $culpables[] = trim((string) preg_replace('/\s+/', ' ', $selectores));
        }
    }

    expect($culpables)->toBe([], 'Estas reglas apagan el contorno: '.implode(' | ', $culpables));
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh filament-foco-visible 2 --rojo 'vendor/bin/pest tests/FocoDelPanelFilamentTest.php'`
  (antes de tocar el CSS).
- Verde: `bash $S/verificar.sh filament-foco-visible 2 'vendor/bin/pest tests/FocoDelPanelFilamentTest.php tests/FocoDelPanelNavegadorTest.php tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/BotonEstadosNavegadorTest.php'`
  → todo verde y sin saltados en `FocoDelPanelNavegadorTest`.

**Verificación final (por `verificar.sh filament-foco-visible final`; lo pesado con `~/bin/carga-segura <nombre> --`,
sin subir `CARGA_MAX_*`):**

- `~/bin/carga-segura ui-foco-panel-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** el banco pasa en claro y oscuro para los seis controles; las capturas con foco existen
en `build/foco-del-panel/capturas/`; no queda ningún navegador vivo; la suite completa pasa.

## Fuera de alcance

- El foco de los campos (`.fi-input-wrp:focus-within`, `:297` y `:427`): cambia borde y halo; el script lo puede
  informar, no lo exige ni se arregla acá.
- Cambiar la sombra, el degradado o los colores del botón primario; tocar `hefesto-ui.css`, los componentes
  `<x-hefesto::*>` o el plugin `HefestoPanel`.
- `hefesto-scaffold` y su copia publicada (`public/vendor/hefesto-ui/filament.css`): se actualiza allá al publicar
  la versión del kit.
- `.githooks/` y `.env`: no se tocan. Sin push, sin PR, sin merge (los hace el arquitecto): commits locales por
  tarea con `git commit --only -- <rutas>`, Conventional Commits en español y sin atribución a ninguna IA.
- `vendor/`, `.venv-a11y` y `node_modules` de este worktree son prestados de otro worktree (copia o enlace): no
  se actualizan ni se commitean.

## Prohibiciones del entorno (regla fija desde el 1-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.

## Crítica de sellado independiente

La cadena automática no obtuvo crítico disponible (rc=6). Se intentó crítica directa con `agy2` y
`gemini-4-neon-high`, sin datos de clientes; la herramienta no respondió durante varios minutos y
se canceló con rc=130. Se sella con `ARQ_CRITICA_PLAN=0` por bloqueo de disponibilidad de críticos,
dejando pendiente contrastar el plan mediante las verificaciones y la revisión del carril.

PLAN_LISTO
