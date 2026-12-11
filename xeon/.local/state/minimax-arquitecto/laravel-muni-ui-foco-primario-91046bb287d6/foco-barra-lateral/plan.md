# Plan: el ítem enfocado de la barra lateral se lee en claro (laravel-muni-ui 0.23.2)

- Repo: `muni-graneros/laravel-muni-ui` (Municipalidad de Graneros). **Mismo worktree y rama** que
  `foco-boton-primario`: `~/ai-worktrees/laravel-muni-ui-foco-primario`, rama
  `bugfix/claude-foco-boton-primario-20261130`. **Base de este plan: `cc58f37`** (head aprobado de
  `foco-boton-primario`). Ningún rango relativo al commit anterior: todo rango se escribe contra `cc58f37`.
- Slug: `foco-barra-lateral`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Defecto (dev-68 y dev-66, inventario-graneros, 390×844, claro; informe
  `~/Dev/reports/muni/inventario-graneros-sidebar-movil-20261130.md`, «Contraste barra móvil»): el ítem de la
  barra lateral de Filament con `:focus-visible` deja el rótulo a **1,21:1** (`#cfe3e1` sobre `#f4f4f5`) y el
  icono a **2,50:1** (`#7ea3a3` sobre `#f4f4f5`). Incumple WCAG 1.4.3 (4,5:1) y 1.4.11 (3:1).
- Va en la **misma 0.23.2**: se suma una viñeta al bloque `[Sin publicar]` del CHANGELOG que ya existe.
- Alcance: corrección local + commit por tarea. **Nada de push, PR, merge ni tag.** Se verifica el
  **componente** `<x-filament-panels::sidebar.item>` con el CSS real de Filament y el tema; no la ruta de un host.

## Diagnóstico

### Filament (vendor instalado 5.12.2)

- `vendor/filament/filament/resources/css/components/sidebar.css:202-206`: en `.fi-sidebar-item.fi-sidebar-item-has-url
  > .fi-sidebar-item-btn`, `@apply hover:bg-gray-100 focus-visible:bg-gray-100 dark:hover:bg-white/5
  dark:focus-visible:bg-white/5;`. El foco se pinta **igual que el hover**: gray-100 opaco en claro
  (`oklch(0.967 0.001 286.375)` = `#f4f4f5`), blanco al 5 % en oscuro. Todo en `@layer components`
  (`vendor/filament/filament/resources/css/index.css` importa los componentes con `layer(components)`, como en el plan
  anterior).
- `sidebar.css:209-215`: `.fi-sidebar-item-btn` lleva `outline-hidden`; el indicador de foco lo pone el tema.
- Confirmado en el navegador (Chromium y WebKit, banco de este plan, claro, ítem normal con foco por Tab):
  `getComputedStyle(a).backgroundColor = oklch(0.967 0.001 286.375)` y el rótulo `rgb(207, 227, 225)`.

### El tema

- `resources/css/muni-ui-filament.css:232-236`: barra oscura en **los dos modos** (degradado `#10424c → #082228`).
- `:258` `.fi-sidebar-item-label { color:var(--mg-sb-txt) !important; }` (`#cfe3e1`) y `:259`
  `.fi-sidebar-item-icon { color:var(--mg-sb-mut) !important; }` (`#7ea3a3`): rótulo e icono claros siempre.
- `:260-262`: anula el fondo claro de Filament y aclara rótulo e icono **solo en `:hover`**
  (`background:rgba(255,255,255,.06) !important`, `#fff`, `--mg-lima-br`).
- `:265-273`: el ítem activo tiene fondo propio con `!important` (0,3,0): gana también con foco.
- **No hay regla para `:focus-visible`**: en claro sobrevive el gray-100 de Filament bajo el rótulo y el icono claros.
  En oscuro Filament usa `bg-white/5`, que sigue siendo oscuro.
- `:257` anima `background-color` y `color` 160 ms, y esa transición **no** se apaga con movimiento reducido (el
  bloque de `:153-155` solo baja `--muni-dur`). Por eso el banco espera a que terminen las animaciones: con una espera
  fija de 250 ms y el equipo cargado, WebKit capturó el fotograma anterior y dio un falso verde (visto por el arquitecto).

### Medido por el arquitecto (banco de este plan; Chromium, Firefox, WebKit 27.2; 1440×900 y 390×844)

| Caso | Rótulo | Icono | Contorno lima vs. separación / exterior |
|---|---|---|---|
| claro · ítem normal con foco · **hoy** | **1,21:1** | **2,50:1** | 7,91 / 7,91 |
| claro · ítem activo con foco · hoy | 8,34 | 5,37 | 10,16 / 8,13 |
| oscuro · ítem normal con foco · hoy | 7,52 | 3,66 | 7,91 / 7,91 |
| oscuro · ítem activo con foco · hoy | 8,34 | 5,37 | 10,16 / 8,13 |
| claro y oscuro · ítem normal con foco · **con el arreglo** | **9,87** | **6,72** | 7,91 / 7,91 |

(Valores de Chromium a 390 px; los tres motores y los dos anchos dan el mismo veredicto.)

Respuestas a lo que pidió el coordinador:

- **¿Pasa en oscuro?** No: 7,52:1 y 3,66:1 (el icono pasa por poco; con el arreglo sube a 6,72:1).
- **¿Solo en la barra móvil?** No: la regla de Filament no depende del ancho. Falla igual a 1440 y a 390 px, en los
  tres motores.
- **¿Se ve el contorno lima de `:284-287`?** Sí, antes y después: separado 2 px, sus vecinos son la barra oscura
  (separación y exterior) y da 7,91:1 o más. El arreglo no cambia nada fuera del ítem.
- **¿Otros elementos con el mismo patrón?** (`focus-visible:bg-gray-100` de Filament + color claro forzado por el tema)
  - `.fi-sidebar-group-btn` es un `<div>` sin `tabindex` (`vendor/filament/filament/resources/views/components/sidebar/group.blade.php:52`):
    no recibe foco. Su selector en `:287` no hace nada, pero tampoco daña.
  - Botón de plegar el grupo: es `<x-filament::icon-button class="fi-sidebar-group-collapse-btn">` (`group.blade.php:63-73`).
    Su foco es un anillo (`support/…/icon-button.css:15`), **no** un fondo gray-100: no tiene el patrón. El tema
    escribe `.fi-sidebar-group-collapse-button` (`:278`, `:285`), una clase que no existe en Filament 5, pero el
    mismo botón queda cubierto por `.fi-sidebar-group .fi-icon-btn` (`:251`, `:286`).
  - `.fi-sidebar-group-dropdown-trigger-btn` (`sidebar.css:35-41`, solo con la barra plegada en escritorio) y
    `.fi-sidebar-database-notifications-btn` (`sidebar.css:264-273`, solo con notificaciones en la barra) **sí**
    llevan `focus-visible:bg-gray-100`, pero el tema no les fuerza color: el defecto ahí es otro. Medido con los
    grises de Filament: el icono del disparador (zinc-400) da 2,35:1 sobre gray-100 con foco en claro y zinc-500 da
    2,38:1 sobre `#10424c` en reposo en oscuro; el rótulo de notificaciones (zinc-700) da 1,05:1 **en reposo** sobre
    la barra. Son defectos de reposo y de otros componentes: van a «Fuera de alcance» con estas medidas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es sumar `:focus-visible` a tres selectores CSS para que el foco
  herede el estilo del hover; no hay objetos ni variantes que organizar. Un arreglo de causa no es un patrón.

## Tarea 1: el foco del ítem toma el estilo del hover (TDD)

### Archivos

- Nuevo `tests/ItemEnfocadoDeLaBarraLateralTest.php` (copia exacta de
  `.superpowers/minimax/foco-barra-lateral/aceptacion/ItemEnfocadoDeLaBarraLateralTest.php`).
- Nuevo `tests/navegador/item-enfocado-barra-lateral.py` (copia exacta de
  `.superpowers/minimax/foco-barra-lateral/aceptacion/item-enfocado-barra-lateral.py`).
- Modificar `resources/css/muni-ui-filament.css`, **solo las líneas 260-262**.

**Los archivos de aceptación no se editan.** El repo activa sus hooks con `core.hooksPath=.githooks` (verificado con
`git config --get core.hooksPath`), y `.githooks/pre-commit:35-54` corre `./vendor/bin/pint --quiet` sobre los `.php`
staged y vuelve a agregar lo que cambie: así pasó en la ronda 2b del plan anterior. El PHP de aceptación ya está en la
forma de Pint (`pint --test` da `passed`, corrido por el arquitecto y repetido en el Paso 1), así que el hook no lo
toca. Sus sha256:

```
c120ebe6f660450bb2dd86d6e9c9eb2ae0cd959584f641385bd72aa7e8b17be0  tests/ItemEnfocadoDeLaBarraLateralTest.php
f2ae192df9f7b3ac9ae7f7f7af85cfca3095cbeb1eaee9a981fe2c4311e20ad0  tests/navegador/item-enfocado-barra-lateral.py
```

Si aun así el pre-commit cambiara el PHP, **no** se usa `--no-verify` ni `--amend`: se escribe `bloqueo.md` con el sha
del blob commiteado y se para. El banco se lanza con `Symfony\Component\Process\Process` y los argumentos en un
arreglo, **sin `exec`** (el escáner marca `EXEC_VARIABLE`, revisión 1 del plan anterior).

### El test (escrito primero) — `tests/ItemEnfocadoDeLaBarraLateralTest.php`

```php
<?php

use Filament\Facades\Filament;
use Illuminate\Support\Facades\Blade;
use Symfony\Component\Process\Process;

/*
|--------------------------------------------------------------------------
| EL ÍTEM ENFOCADO DE LA BARRA LATERAL
|--------------------------------------------------------------------------
|
| Reportado por dev-68 y dev-66 en inventario-graneros (390×844, claro): con
| `:focus-visible`, el rótulo del ítem quedaba a 1,21:1 (#cfe3e1 sobre #f4f4f5)
| y el icono a 2,50:1 (#7ea3a3 sobre #f4f4f5): WCAG 1.4.3 y 1.4.11.
|
| Causa: Filament pinta el ítem con foco igual que con hover,
| `hover:bg-gray-100 focus-visible:bg-gray-100` (sidebar.css, en
| `@layer components`). Este tema vuelve oscura la barra y fuerza rótulo e
| icono claros con `!important`, pero anulaba el fondo claro de Filament solo
| en `:hover` y en el ítem activo. Sin regla para `:focus-visible`, en claro
| sobrevivía el gray-100 bajo el texto claro. En oscuro Filament usa
| `bg-white/5`, que ya era oscuro.
|
| Arreglo: el foco toma exactamente lo del hover (fondo blanco al 6 %, rótulo
| blanco, icono lima). Se exige como REGLA GENERAL: cada regla del tema con
| `.fi-sidebar-item-btn:hover` tiene su gemela con `:focus-visible` y el mismo
| cuerpo, así un hover nuevo no puede volver a dejar el foco atrás.
*/

/** La hoja del tema sin comentarios. */
function iebHoja(): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', cssMuniUiFilament());
}

/** [selector normalizado => cuerpo normalizado] de cada selector simple de las reglas de la hoja. */
function iebReglas(): array
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', iebHoja(), $reglas, PREG_SET_ORDER);

    $mapa = [];

    foreach ($reglas as [, $selector, $cuerpo]) {
        $cuerpo = trim((string) preg_replace('/\s+/', ' ', $cuerpo));

        foreach (explode(',', $selector) as $s) {
            $s = trim((string) preg_replace('/\s+/', ' ', $s));
            $mapa[$s] = isset($mapa[$s]) ? $mapa[$s].' '.$cuerpo : $cuerpo;
        }
    }

    return $mapa;
}

it('cada regla de hover del ítem de la barra tiene su gemela de foco con el mismo cuerpo', function () {
    $reglas = iebReglas();
    $hover = array_filter(array_keys($reglas), fn (string $s) => str_contains($s, '.fi-sidebar-item-btn:hover'));

    expect(count($hover))->toBeGreaterThanOrEqual(3, 'Se esperaban las tres reglas de hover del ítem (fondo, rótulo, icono).');

    foreach ($hover as $selector) {
        $foco = str_replace('.fi-sidebar-item-btn:hover', '.fi-sidebar-item-btn:focus-visible', $selector);

        expect(array_key_exists($foco, $reglas))->toBeTrue(
            "Falta «{$foco}»: con foco, Filament pone gray-100 bajo el texto claro del tema (1,21:1)."
        );
        expect(str_contains($reglas[$foco], $reglas[$selector]))->toBeTrue(
            "«{$foco}» no repite lo de «{$selector}» ({$reglas[$selector]})."
        );
    }
});

it('el foco del ítem anula el fondo claro de Filament con !important', function () {
    $reglas = iebReglas();

    expect($reglas['.fi-sidebar-item-btn:focus-visible'] ?? '')
        ->toMatch('/background\s*:\s*rgba\(255,255,255,\.06\)\s*!important/');
});

/*
|--------------------------------------------------------------------------
| Lo que el texto no ve: el banco de navegador
|--------------------------------------------------------------------------
|
| Con el CSS REAL de Filament (vendor/filament/filament/dist/theme.css), sus
| variables (@filamentStyles del panel «prueba») y este tema después, como lo
| carga el render hook STYLES_AFTER. Los ítems son
| `<x-filament-panels::sidebar.item>` de verdad (uno normal y uno activo)
| dentro de `.fi-sidebar.fi-sidebar-open`. Lo recorre
| `tests/navegador/item-enfocado-barra-lateral.py` en Chromium, Firefox y
| WebKit, a 1440×900 y a 390×844. Es el componente de Filament con el tema, no
| la ruta de un sistema host.
*/

function iebPython(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/item-enfocado-barra-lateral/', function () {
    $temaFilament = __DIR__.'/../vendor/filament/filament/dist/theme.css';
    if (! is_file($temaFilament)) {
        $this->markTestSkipped('Sin vendor/filament no hay CSS real de Filament: el banco no se genera.');
    }

    Filament::setCurrentPanel(Filament::getPanel('prueba'));
    Filament::bootCurrentPanel();

    $variables = (string) preg_replace('#<(link|script)\b[^>]*>(</script>)?#i', '', Blade::render('@filamentStyles'));

    $item = fn (string $id, string $rotulo, bool $activo) => Blade::render(
        '<x-filament-panels::sidebar.item :url="$url" :active="$activo" icon="heroicon-o-archive-box" id="'.$id.'">'.$rotulo.'</x-filament-panels::sidebar.item>',
        ['url' => '#'.$id, 'activo' => $activo],
    );

    $cuerpo = '<p><a href="#antes" id="antes">Enlace antes</a></p>'
        .'<aside class="fi-sidebar fi-sidebar-open"><nav class="fi-sidebar-nav"><ul class="fi-sidebar-nav-groups">'
        .'<li class="fi-sidebar-group"><div class="fi-sidebar-group-btn"><span class="fi-sidebar-group-label">Inventario</span></div>'
        .'<ul class="fi-sidebar-group-items">'
        .$item('item-normal', 'Bienes', false)
        .$item('item-activo', 'Movimientos', true)
        .'</ul></li></ul></nav></aside>';

    $dir = __DIR__.'/../build/item-enfocado-barra-lateral';
    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    foreach (['claro' => false, 'oscuro' => true] as $nombre => $oscuro) {
        file_put_contents($dir.'/'.$nombre.'.html', '<!doctype html><html lang="es" class="fi'.($oscuro ? ' dark' : '').'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco del ítem enfocado — '.$nombre.'</title>'
            .'<style>'.file_get_contents($temaFilament).'</style>'.$variables
            .'<style>'.cssMuniUiFilament().'</style></head><body class="fi-body">'.$cuerpo.'</body></html>');
    }

    $claro = (string) file_get_contents($dir.'/claro.html');
    expect($claro)->toContain('fi-sidebar-item-has-url')->toContain('fi-sidebar-item-label')->toContain('fi-sidebar-item-icon');
});

it('en Chromium, Firefox y WebKit: el ítem enfocado de la barra se lee (texto 4,5:1, icono 3:1) y su contorno se ve, en claro y en oscuro, a 1440 y a 390 px', function () {
    $python = iebPython();
    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegadores: se salta, no se da por hecha.');
    }

    $proceso = new Process([$python, __DIR__.'/navegador/item-enfocado-barra-lateral.py']);
    $proceso->setTimeout(900);
    $codigo = $proceso->run();

    expect($codigo)->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
});
```

### El banco — `tests/navegador/item-enfocado-barra-lateral.py`

```python
#!/usr/bin/env python3
"""El ítem enfocado de la barra lateral de Filament se lee, medido por píxel.

    .venv-a11y/bin/python tests/navegador/item-enfocado-barra-lateral.py [build/item-enfocado-barra-lateral]

Lo corre `tests/ItemEnfocadoDeLaBarraLateralTest.php` después de generar el banco
con el CSS real de Filament y el tema municipal encima. Corre en los TRES motores
(Chromium, Firefox y WebKit); un motor que no arranca es un FALLO, no un salto.
Por cada motor, página (claro, oscuro), ancho (1440×900 y 390×844) e ítem (normal
y activo), se llega al ítem con Tab y, con `:focus-visible` verdadero, se mide
sobre la captura:

  · rótulo (WCAG 1.4.3): fondo = color más frecuente en la caja del rótulo;
    texto = el píxel de esa caja que más contrasta con el fondo. Mínimo 4,5:1.
  · icono (WCAG 1.4.11): lo mismo en la caja del icono. Mínimo 3:1.
  · contorno de foco (2.4.7 y 1.4.11): color más frecuente en la franja de 2 a 5
    px fuera del ítem contra el más frecuente en la separación (0 a 2 px) y en el
    exterior (5 a 8 px). Mínimo 3:1 contra los dos.

Antes del arreglo, en claro el ítem normal enfocado da 1,21:1 el rótulo y 2,50:1
el icono (dev-68, inventario-graneros). Movimiento reducido emulado; antes de cada
captura se espera a que terminen las animaciones (el tema anima el fondo 160 ms y
esa transición no se apaga con movimiento reducido) y a dos fotogramas.

Devuelve 0 si todo pasa; 1 con la lista de fallos; 2 si el banco no está.
"""
from __future__ import annotations

import struct
import sys
import zlib
from collections import Counter
from pathlib import Path

RAIZ = Path(__file__).resolve().parent.parent.parent
BANCO = Path(sys.argv[1]) if len(sys.argv) > 1 else RAIZ / "build" / "item-enfocado-barra-lateral"
MOTORES = ("chromium", "firefox", "webkit")
ANCHOS = ((1440, 900), (390, 844))
ITEMS = ("item-normal", "item-activo")
MIN_TEXTO, MIN_ICONO, MIN_CONTORNO = 4.5, 3.0, 3.0


def png_rgb(datos: bytes) -> list[bytearray]:
    """Decodifica un PNG RGB/RGBA de 8 bits a filas RGB."""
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
            if f == 1:
                linea[x] = (linea[x] + a) & 255
            elif f == 2:
                linea[x] = (linea[x] + b) & 255
            elif f == 3:
                linea[x] = (linea[x] + (a + b) // 2) & 255
            elif f == 4:
                p = a + b - c
                pa, pb, pc = abs(p - a), abs(p - b), abs(p - c)
                linea[x] = (linea[x] + (a if pa <= pb and pa <= pc else b if pb <= pc else c)) & 255
        previa = linea
        filas.append(linea if bpp == 3 else bytearray(v for k, v in enumerate(linea) if k % 4 != 3))
    return filas


def lum(c: tuple[int, int, int]) -> float:
    v = [x / 255 for x in c]
    v = [x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in v]
    return 0.2126 * v[0] + 0.7152 * v[1] + 0.0722 * v[2]


def contraste(p: tuple[int, int, int], q: tuple[int, int, int]) -> float:
    a, b = lum(p), lum(q)
    return (max(a, b) + 0.05) / (min(a, b) + 0.05)


def px(img: list[bytearray], x: int, y: int) -> tuple[int, int, int]:
    return tuple(img[y][x * 3:x * 3 + 3])


def caja_px(img: list[bytearray], c: dict) -> list[tuple[int, int, int]]:
    x0, y0 = int(c["x"]), int(c["y"])
    x1, y1 = int(c["x"] + c["width"]), int(c["y"] + c["height"])
    return [px(img, x, y) for y in range(y0, y1) for x in range(x0, x1)]


def anillo(img: list[bytearray], c: dict, desde: int, hasta: int) -> list[tuple[int, int, int]]:
    x0, y0 = int(c["x"]), int(c["y"])
    x1, y1 = int(c["x"] + c["width"]), int(c["y"] + c["height"])
    alto, ancho = len(img), len(img[0]) // 3
    salida = []
    for y in range(max(0, y0 - hasta), min(alto, y1 + hasta)):
        for x in range(max(0, x0 - hasta), min(ancho, x1 + hasta)):
            if not (x0 - desde <= x < x1 + desde and y0 - desde <= y < y1 + desde):
                salida.append(px(img, x, y))
    return salida


def frente_y_fondo(pixeles: list[tuple[int, int, int]]) -> tuple[float, tuple, tuple]:
    fondo = Counter(pixeles).most_common(1)[0][0]
    frente = max(pixeles, key=lambda p: contraste(p, fondo))
    return contraste(frente, fondo), frente, fondo


def hexa(c: tuple) -> str:
    return "#" + "".join(f"{v:02x}" for v in c)


CAJAS = """id => {
  const caja = el => { const r = el.getBoundingClientRect();
    return {x: r.x + scrollX, y: r.y + scrollY, width: r.width, height: r.height}; };
  const li = document.getElementById(id), a = li.querySelector('.fi-sidebar-item-btn');
  return {btn: caja(a), rotulo: caja(li.querySelector('.fi-sidebar-item-label')),
          icono: caja(li.querySelector('.fi-sidebar-item-icon'))};
}"""


def medir(navegador, motor: str, paginas: list[Path]) -> list[str]:
    fallos: list[str] = []
    for ruta in paginas:
        for ancho, alto in ANCHOS:
            ctx = navegador.new_context(viewport={"width": ancho, "height": alto}, device_scale_factor=1,
                                        reduced_motion="reduce")
            pagina = ctx.new_page()
            pagina.goto(ruta.as_uri())
            pagina.focus("#antes")
            for ident in ITEMS:
                pagina.keyboard.press("Tab")
                # El tema anima el fondo del ítem 160 ms y esa transición NO se apaga con
                # movimiento reducido. Una espera fija no alcanza con el equipo cargado
                # (WebKit llegó a capturar el fotograma anterior): se espera a que
                # terminen todas las animaciones y a dos fotogramas más.
                pagina.evaluate("() => Promise.allSettled(document.getAnimations().map(a => a.finished))")
                pagina.evaluate("() => new Promise(r => requestAnimationFrame(() => requestAnimationFrame(r)))")
                pagina.wait_for_timeout(100)
                etiqueta = f"{motor} · {ruta.stem} · {ancho}px · {ident}"
                estado = pagina.evaluate(
                    "() => { const e = document.activeElement;"
                    " return {li: e.closest('li') ? e.closest('li').id : '', fv: e.matches(':focus-visible')}; }")
                if estado["li"] != ident or not estado["fv"]:
                    fallos.append(f"{etiqueta}: Tab no llegó al ítem con :focus-visible ({estado})")
                    continue
                cajas = pagina.evaluate(CAJAS, ident)
                img = png_rgb(pagina.screenshot(full_page=True))
                for parte, minimo in (("rotulo", MIN_TEXTO), ("icono", MIN_ICONO)):
                    ratio, frente, fondo = frente_y_fondo(caja_px(img, cajas[parte]))
                    if ratio < minimo:
                        fallos.append(f"{etiqueta}: {parte} {hexa(frente)} sobre {hexa(fondo)} = {ratio:.2f}:1 (mínimo {minimo}:1)")
                contorno = Counter(anillo(img, cajas["btn"], 2, 5)).most_common(1)[0][0]
                for nombre, desde, hasta in (("separación", 0, 2), ("exterior", 5, 8)):
                    vecino = Counter(anillo(img, cajas["btn"], desde, hasta)).most_common(1)[0][0]
                    ratio = contraste(contorno, vecino)
                    if ratio < MIN_CONTORNO:
                        fallos.append(f"{etiqueta}: contorno {hexa(contorno)} contra la {nombre} {hexa(vecino)} = {ratio:.2f}:1 (mínimo 3:1)")
            ctx.close()
    return fallos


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


if __name__ == "__main__":
    sys.exit(main())
```

El navegador se cierra siempre (`finally: navegador.close()`), el banco emula `prefers-reduced-motion: reduce` y un
motor que no arranca cuenta como fallo.

### Paso 0: estado inicial

```bash
set -euo pipefail
cd ~/ai-worktrees/laravel-muni-ui-foco-primario
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
SESION=/home/cesar/Dev/scripts/sesion
test -x "$SESION" || { echo "ABORTA: $SESION no es ejecutable"; exit 1; }
test "$(git -c core.fsmonitor= rev-parse HEAD)" = "$(git -c core.fsmonitor= rev-parse cc58f37)" || { echo "ABORTA: HEAD no es cc58f37"; exit 1; }
test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 || { echo "ABORTA: Filament no es v5.12.2"; exit 1; }
"$SESION" tomar . "foco-barra-lateral: el ítem enfocado de la barra se lee en claro (0.23.2)"
git -c core.fsmonitor= status --short > .superpowers/minimax/foco-barra-lateral/status-inicial.txt
test -f vendor/filament/filament/dist/theme.css || ~/bin/carga-segura barra-install -- composer install --no-interaction --no-progress
test -x .venv-a11y/bin/python || ~/bin/carga-segura barra-venv -- npm run a11y:instalar
~/bin/carga-segura barra-motores -- .venv-a11y/bin/python -m playwright install chromium firefox webkit
bash $S/verificar.sh foco-barra-lateral 1 'test "$(composer show filament/filament --format=json | jq -r ".versions[0]")" = v5.12.2 && test "$(composer show filament/support --format=json | jq -r ".versions[0]")" = v5.12.2'
```

Si `sesion` no está, HEAD no es `cc58f37` o Filament no es 5.12.2, se para **antes** de tomar el marcador y se
escribe `bloqueo.md` con la salida. **Todo camino que termine en `bloqueo.md`** (en cualquier paso, también en la
verificación final) cierra con `/home/cesar/Dev/scripts/sesion soltar .`, para no dejar el marcador tomado.

### Paso 1: rojo

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
cp .superpowers/minimax/foco-barra-lateral/aceptacion/ItemEnfocadoDeLaBarraLateralTest.php tests/ItemEnfocadoDeLaBarraLateralTest.php
cp .superpowers/minimax/foco-barra-lateral/aceptacion/item-enfocado-barra-lateral.py tests/navegador/item-enfocado-barra-lateral.py
bash $S/verificar.sh foco-barra-lateral 1 'printf "%s  %s\n" c120ebe6f660450bb2dd86d6e9c9eb2ae0cd959584f641385bd72aa7e8b17be0 tests/ItemEnfocadoDeLaBarraLateralTest.php f2ae192df9f7b3ac9ae7f7f7af85cfca3095cbeb1eaee9a981fe2c4311e20ad0 tests/navegador/item-enfocado-barra-lateral.py | sha256sum -c -'
bash $S/verificar.sh foco-barra-lateral 1 'php vendor/bin/pint --test tests/ItemEnfocadoDeLaBarraLateralTest.php'
bash $S/verificar.sh foco-barra-lateral 1 --rojo '~/bin/carga-segura barra-rojo -- vendor/bin/pest tests/ItemEnfocadoDeLaBarraLateralTest.php --fail-on-skipped --display-skipped > .superpowers/minimax/foco-barra-lateral/rojo.log 2>&1'
bash $S/verificar.sh foco-barra-lateral 1 'L=.superpowers/minimax/foco-barra-lateral/rojo.log; T=$(sed "s/\x1b\[[0-9;]*m//g" $L); grep -q "12 fallo(s)" <<<"$T" && grep -q "3 failed, 1 passed" <<<"$T" && ! grep -qiE "skipped|no arranca|Tab no llegó|Traceback" <<<"$T" && test "$(grep -cE "FALLA .* claro .* item-normal" <<<"$T")" = 12 && test "$(grep -c "FALLA" <<<"$T")" = 12'
```

`--rojo` da 0 ante **cualquier** fallo; la línea siguiente comprueba que falló **por la causa**: 3 tests fallidos y 1
pasado, 12 fallos del banco y todos en claro sobre el ítem normal, sin saltos, sin motores caídos, sin «Tab no llegó»
y sin traceback. (Se quitan los colores ANSI antes de contar: Pest pinta la primera línea del mensaje.) Pint se
adelanta al Paso 1: si el test no estuviera en la forma de Pint, el pre-commit lo reformatearía y el sha no cerraría.

Salida esperada del rojo (corrida por el arquitecto el 2026-11-30 sobre `cc58f37`, con `--fail-on-skipped`):
`Tests: 3 failed, 1 passed` (el número de aserciones no se exige). Fallan los dos candados de CSS («cada regla de hover del ítem… tiene su
gemela de foco», «el foco del ítem anula el fondo claro…») y el banco, con 12 fallos: claro, ítem normal, rótulo e
icono, en 1440 y 390 px, en los tres motores. Oscuro y el ítem activo pasan.

```
FALLA chromium · claro · 1440px · item-normal: rotulo #cfe3e1 sobre #f4f4f5 = 1.21:1 (mínimo 4.5:1)
FALLA chromium · claro · 1440px · item-normal: icono #7ea3a3 sobre #f4f4f5 = 2.50:1 (mínimo 3.0:1)
…
FALLA webkit · claro · 390px · item-normal: icono #7ea3a3 sobre #f4f4f5 = 2.50:1 (mínimo 3.0:1)
12 fallo(s)
```

Control positivo del arquitecto: el mismo banco con el tema ya corregido (las líneas 260-262 del Paso 2 aplicadas a
una copia de la hoja) da `0 fallo(s)` en los tres motores, y la lógica de los dos candados de CSS, corrida sobre esa
copia, da las tres gemelas y el fondo con `!important`.

Si el rojo **no** falla, o algún test sale *skipped*, se para: el candado no está midiendo. `bloqueo.md`.

### Paso 2: verde — el arreglo mínimo

En `resources/css/muni-ui-filament.css`, reemplazar **exactamente** las líneas 260-262:

```css
.fi-sidebar-item-btn:hover { background:rgba(255,255,255,.06) !important; }
.fi-sidebar-item-btn:hover .fi-sidebar-item-label { color:#fff !important; }
.fi-sidebar-item-btn:hover .fi-sidebar-item-icon { color:var(--mg-lima-br) !important; }
```

por:

```css
/* Con foco de teclado, lo mismo que con el puntero. Filament pinta el ítem enfocado
   como el del hover (`focus-visible:bg-gray-100`, sidebar.css): sin estas gemelas,
   en claro quedaba gray-100 bajo el rótulo y el icono claros de arriba, a 1,21:1 y
   2,50:1 (inventario-graneros). Con ellas: 9,87:1 y 6,72:1, en claro y en oscuro.
   Candado: ItemEnfocadoDeLaBarraLateralTest. */
.fi-sidebar-item-btn:hover,
.fi-sidebar-item-btn:focus-visible { background:rgba(255,255,255,.06) !important; }
.fi-sidebar-item-btn:hover .fi-sidebar-item-label,
.fi-sidebar-item-btn:focus-visible .fi-sidebar-item-label { color:#fff !important; }
.fi-sidebar-item-btn:hover .fi-sidebar-item-icon,
.fi-sidebar-item-btn:focus-visible .fi-sidebar-item-icon { color:var(--mg-lima-br) !important; }
```

Reglas: nada más en el archivo; sin `@layer`, sin regla `.dark`, sin literales de color nuevos, sin tocar la
transición de `:257` ni el contorno de `:284-287`.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh foco-barra-lateral 1 '~/bin/carga-segura barra-verde -- vendor/bin/pest tests/ItemEnfocadoDeLaBarraLateralTest.php --fail-on-skipped --display-skipped'
bash $S/verificar.sh foco-barra-lateral 1 '~/bin/carga-segura barra-vecinos -- vendor/bin/pest tests/FocoDeLaBarraLateralTest.php tests/FocoDelBotonDelPanelTest.php tests/BordeDeCampoEnPanelTest.php tests/TemaFilamentTest.php tests/ImpresionGanaAlTemaTest.php tests/FocoVisibleTest.php tests/MovimientoReducidoEnPanelTest.php --fail-on-skipped'
bash $S/verificar.sh foco-barra-lateral 1 'python3 -I -m py_compile tests/navegador/item-enfocado-barra-lateral.py'
```

Si el banco del verde sale con un `Traceback` (fallo del navegador, no del arreglo), se repite **una** vez la misma
orden; si se repite, `bloqueo.md`. Salida esperada: `Tests: 4 passed`, sin *skipped*; los vecinos en verde; Pint `passed`; `py_compile` sin salida.

### Paso 3: commit

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh foco-barra-lateral 1 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "resources/css/muni-ui-filament.css tests/ItemEnfocadoDeLaBarraLateralTest.php tests/navegador/item-enfocado-barra-lateral.py "'
git -c core.fsmonitor= add -- tests/ItemEnfocadoDeLaBarraLateralTest.php tests/navegador/item-enfocado-barra-lateral.py
git -c core.fsmonitor= commit --only -m "fix(panel): el ítem enfocado de la barra lateral se lee en claro

Filament pinta el ítem con foco como el del puntero (focus-visible:bg-gray-100)
y el tema solo anulaba ese fondo en :hover: en claro el rótulo quedaba a
1,21:1 y el icono a 2,50:1 (inventario-graneros). El foco toma ahora lo
mismo que el hover. Candado de CSS y banco por píxel en Chromium, Firefox
y WebKit, en claro y en oscuro, a 1440 y a 390 px." -- resources/css/muni-ui-filament.css tests/ItemEnfocadoDeLaBarraLateralTest.php tests/navegador/item-enfocado-barra-lateral.py
bash $S/verificar.sh foco-barra-lateral 1 'git -c core.fsmonitor= show HEAD:tests/ItemEnfocadoDeLaBarraLateralTest.php | sha256sum | grep -q ^c120ebe6f660450bb2dd86d6e9c9eb2ae0cd959584f641385bd72aa7e8b17be0'
bash $S/verificar.sh foco-barra-lateral 1 'git -c core.fsmonitor= show HEAD:tests/navegador/item-enfocado-barra-lateral.py | sha256sum | grep -q ^f2ae192df9f7b3ac9ae7f7f7af85cfca3095cbeb1eaee9a981fe2c4311e20ad0'
bash $S/verificar.sh foco-barra-lateral 1 'git -c core.fsmonitor= show HEAD:resources/css/muni-ui-filament.css | sha256sum | grep -q ^2b6de0ce3a299150a32da361777482b60574730f1ae291bea88e278aae9e82f4'
bash $S/verificar.sh foco-barra-lateral 1 'test "$(git -c core.fsmonitor= diff --numstat cc58f37 HEAD -- resources/css/muni-ui-filament.css | cut -f1,2 | tr "\t" " ")" = "11 3" && test "$(git -c core.fsmonitor= diff -U0 cc58f37 HEAD -- resources/css/muni-ui-filament.css | grep "^@@")" = "@@ -260,3 +260,11 @@"'
```

El sha `2b6de0ce…82f4` es el de la hoja de `cc58f37` con las líneas 260-262 reemplazadas **exactamente** por el bloque
del Paso 2 (comentario incluido); el arquitecto lo calculó sobre una copia y midió que `git diff` da `11 3` y un único
tramo `@@ -260,3 +260,11 @@`.

Sin `Co-Authored-By` ni atribución a una IA. Sin `--no-verify`. La última línea comprueba que el pre-commit no
cambió el test (el blob commiteado tiene el sha de aceptación).

### Criterios de aceptación

- Los 4 tests de `tests/ItemEnfocadoDeLaBarraLateralTest.php` pasan con `--fail-on-skipped`.
- El banco pasa en los tres motores, claro y oscuro, 1440 y 390 px.
- El diff de `resources/css/muni-ui-filament.css` contra `cc58f37` son solo las líneas 260-262 reemplazadas.
- Los dos archivos de aceptación, en el commit, tienen los sha256 de arriba.

## Tarea 2: CHANGELOG (misma 0.23.2)

### Archivo y cambio exacto

- Solo `CHANGELOG.md`. En el bloque `## [Sin publicar]` (0.23.2) que ya existe en `cc58f37`, agregar al final de
  `### Corregido` —es decir, **después de la línea 30** de `cc58f37:CHANGELOG.md`, la que termina en «sobre el
  componente de Filament con el tema).» y antes de la línea en blanco que precede a `### Qué hacer al subir`— el
  contenido exacto de `.superpowers/minimax/foco-barra-lateral/aceptacion/changelog-barra-lateral.md` (sha256
  `ca18c15734831ef9ffa08ad9b0b1c9a3697f763225699efc548aca088a2f7fa0`):

```markdown
- **El ítem de la barra lateral con foco de teclado no se leía en claro** (WCAG 1.4.3 y 1.4.11). Reportado en
  inventario-graneros: con `:focus-visible`, el rótulo quedaba a 1,21:1 (`#cfe3e1` sobre `#f4f4f5`) y el icono a
  2,50:1. Filament pinta el ítem enfocado igual que el del puntero (`focus-visible:bg-gray-100`), y el tema solo
  anulaba ese fondo claro en `:hover` y en el ítem activo. Ahora el foco toma lo mismo que el hover (fondo blanco
  al 6 % sobre la barra oscura, rótulo blanco, icono lima), en escritorio y en la barra móvil. En oscuro no
  fallaba. Candado: `ItemEnfocadoDeLaBarraLateralTest` (CSS, y banco por píxel en Chromium, Firefox y WebKit, en
  claro y en oscuro, a 1440 y a 390 px).
```

Nada más cambia: ni el encabezado, ni el párrafo de republicar (sigue valiendo: es el mismo tema), ni la 0.23.1.

### Verificación y commit

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh foco-barra-lateral 2 'printf "%s  %s\n" ca18c15734831ef9ffa08ad9b0b1c9a3697f763225699efc548aca088a2f7fa0 .superpowers/minimax/foco-barra-lateral/aceptacion/changelog-barra-lateral.md | sha256sum -c -'
bash $S/verificar.sh foco-barra-lateral 2 '{ git -c core.fsmonitor= show cc58f37:CHANGELOG.md | head -n 30; cat .superpowers/minimax/foco-barra-lateral/aceptacion/changelog-barra-lateral.md; git -c core.fsmonitor= show cc58f37:CHANGELOG.md | tail -n +31; } | cmp - CHANGELOG.md'
bash $S/verificar.sh foco-barra-lateral 2 'test "$(git -c core.fsmonitor= status --porcelain | cut -c4-)" = "CHANGELOG.md"'
git -c core.fsmonitor= commit --only -m "docs(changelog): 0.23.2 también corrige el ítem enfocado de la barra lateral" -- CHANGELOG.md
bash $S/verificar.sh foco-barra-lateral 2 '{ git -c core.fsmonitor= show cc58f37:CHANGELOG.md | head -n 30; cat .superpowers/minimax/foco-barra-lateral/aceptacion/changelog-barra-lateral.md; git -c core.fsmonitor= show cc58f37:CHANGELOG.md | tail -n +31; } | cmp - <(git -c core.fsmonitor= show HEAD:CHANGELOG.md)'
```

El último comando (después del commit) deja una verificación en verde de la Tarea 2 contra lo commiteado.

### Criterios de aceptación

- `CHANGELOG.md` es byte a byte `cc58f37:CHANGELOG.md` con el bloque de aceptación insertado tras la línea 30.

## Verificación final

Igual que la ronda 2c del plan anterior: la suite completa tarda más que el tope de los procesos en segundo plano del
constructor, así que se lanza **desacoplada** y se espera mirando el log cada 2 minutos, sin lanzar otra copia:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh foco-barra-lateral final 'command -v red-team-fuzzer && command -v universal-pattern-detector'
setsid nohup bash -c 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh foco-barra-lateral final '"'"'~/bin/carga-segura barra-pest -- vendor/bin/pest --exclude-filter="en Chromium y Firefox: salto" --fail-on-skipped --display-skipped'"'"'' > .superpowers/minimax/foco-barra-lateral/suite.log 2>&1 &
```

Esperar hasta que `suite.log` tenga `Tests:` y el `verificacion.txt` el `### VERIFICAR fin` de esa orden (mirar cada 2
minutos). Si queda un `inicio` sin `fin`, `bloqueo.md` y parar. Después:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh foco-barra-lateral final --rojo '~/bin/carga-segura barra-pest-preexistente -- vendor/bin/pest tests/PlantillaDePantallaTest.php --filter="en Chromium y Firefox: salto"'
bash $S/verificar.sh foco-barra-lateral final '~/bin/carga-segura barra-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh foco-barra-lateral final 'php vendor/bin/pint --test'
bash $S/verificar.sh foco-barra-lateral final 'test "$(git -c core.fsmonitor= diff --name-only cc58f37...HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md resources/css/muni-ui-filament.css tests/ItemEnfocadoDeLaBarraLateralTest.php tests/navegador/item-enfocado-barra-lateral.py "'
bash $S/verificar.sh foco-barra-lateral final 'git -c core.fsmonitor= status --short > .superpowers/minimax/foco-barra-lateral/status-final.txt; diff .superpowers/minimax/foco-barra-lateral/status-inicial.txt .superpowers/minimax/foco-barra-lateral/status-final.txt'
bash $S/verificar.sh foco-barra-lateral final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)"'
bash $S/verificar.sh foco-barra-lateral final 'red-team-fuzzer --base cc58f37 . > /dev/null'
bash $S/verificar.sh foco-barra-lateral final 'universal-pattern-detector --base cc58f37 --with-semgrep . > /dev/null'
/home/cesar/Dev/scripts/sesion soltar .
```

**Línea base.** La suite de `cc58f37` con la exclusión dio `Tests: 1606 passed (7760 assertions)`
(`.superpowers/minimax/foco-boton-primario/suite.log`). Con los 4 tests nuevos se espera **`1610 passed`**, ninguno
*skipped*. El fallo preexistente de `PlantillaDePantallaTest` (Firefox, Shift+Tab en la página pública) se excluye y
se registra aparte con `--rojo`, igual que en el plan anterior. PHPStan `[OK] No errors` (analiza solo `src`, que no
cambia), Pint `PASS`, los dos escáneres con salida 0 (con el árbol limpio analizan exactamente los cuatro archivos del
diff contra `cc58f37`; su salida va a `/dev/null`).

Prohibido en todo el plan: comandos que nombren `.env`; `rm -rf` o `mv` sobre `vendor/`; exportar o cambiar `CARGA_*`;
rangos relativos al commit anterior; `git add -A`/`git add .`; `--dirty` en Pint; `--no-verify`; `--amend`; `exec()` en los tests; enlaces de
`vendor`, `node_modules` o `.venv-a11y` hacia fuera del worktree; tocar los commits de `foco-boton-primario`; push, PR,
merge o tag.

## Fuera de alcance

- `.fi-sidebar-group-dropdown-trigger-btn` (barra plegada en escritorio): icono zinc-400 a 2,35:1 sobre gray-100 con
  foco en claro, y zinc-500 a 2,38:1 sobre `#10424c` en reposo en oscuro. Otro componente, otra medida: seguimiento.
- `.fi-sidebar-database-notifications-btn` (notificaciones en la barra): rótulo zinc-700 a 1,05:1 **en reposo** sobre
  la barra oscura. Defecto de reposo, no de foco: seguimiento.
- El selector muerto `.fi-sidebar-group-collapse-button` (`:278`, `:285`; la clase real es `-btn`) y el de
  `.fi-sidebar-group-btn:focus-visible` (`:287`, un `<div>` que no recibe foco). No dañan; se anotan.
- La transición de 160 ms del ítem (`:257`) no respeta `prefers-reduced-motion` (2.3.3 es AAA). No se toca aquí.
- La ruta real de un host (inventario-graneros): tras republicar el tema, repetir la medida de dev-68 allí.
- `README.md`, `docs/`, `src/`, versión, etiqueta, push, PR, merge.

## Respuesta a la crítica

Crítica de Fable (claude-fable-5-2) del 2026-11-30, `critica-plan.md`, veredicto `CRITICA: OBJECIONES`. Plan anterior
respaldado en `plan.v1-antes-de-critica.md`; banco anterior en `item-enfocado-barra-lateral.py.v1`.

Lo que la crítica marcó NO VERIFICADO, verificado con shell por el arquitecto: los tres sha256 coinciden con los
archivos; el rojo (`3 failed, 1 passed`, 12 fallos) y el verde (`0 fallo(s)`) se corrieron en los tres motores; la
línea base `1606 passed (7760 assertions)` está en `foco-boton-primario/suite.log`; `pest --help` lista
`--exclude-filter`, `--fail-on-skipped` y `--display-skipped`; los dos escáneres aceptan `--base` (`--help`);
`composer show … --format=json | jq -r ".versions[0]"` da `v5.12.2` para `filament/filament` y `filament/support`;
`core.hooksPath=.githooks` y el Pint de `.githooks/pre-commit:35-54`; `.venv-a11y` existe en el worktree y Chromium,
Firefox y WebKit 27.2 arrancan.

1. **El rojo pasaría por cualquier fallo — aplicada.** El rojo va a `rojo.log` y una verificación normal exige 3
   failed/1 passed, 12 fallos, todos «claro · item-normal», y nada de skipped, motor caído, «Tab no llegó» o
   traceback. Ajuste a lo propuesto: se quitan los colores ANSI antes de contar (la primera línea de Pest viene con
   color y sin eso el conteo da 11) y no se ancla `^FALLA`. Se quitó «(8 assertions)» de lo exigido; la corrida real
   dio 8, no 7, pero ya no se exige.
2. **Criterios sin comando — aplicada.** Tras el commit: sha del `.py` commiteado, sha de la hoja resultante
   (`2b6de0ce…82f4`, calculado por el arquitecto) y `numstat` `11 3` con un único tramo `@@ -260,3 +260,11 @@`
   (calculado sobre la copia: la propuesta de la crítica coincide).
3. **`$S` solo en el Paso 0 — aplicada.** Cada bloque `bash` que usa `$S` empieza ahora definiéndolo.
4. **`sesion tomar` antes de abortar — aplicada.** Se toma después de comprobar HEAD y Filament; todo camino a
   `bloqueo.md` cierra con `sesion soltar .`.
5. **Pre-commit sin respaldo — aplicada.** Citado `core.hooksPath` y `.githooks/pre-commit:35-54`; `pint --test` del
   test se adelantó al Paso 1.
6. **`getAnimations()` ambiguo — aplicada.** El banco usa `Promise.allSettled`; su sha nuevo es `f2ae192d…0ad0`. Rojo
   y verde vueltos a correr con esta versión (ver el Paso 1). Además, un traceback en el verde se reintenta una vez
   antes de `bloqueo.md`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
