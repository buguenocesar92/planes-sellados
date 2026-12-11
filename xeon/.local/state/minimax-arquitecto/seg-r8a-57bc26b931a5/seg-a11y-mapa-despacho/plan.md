# Plan: accesibilidad WCAG 2.2 AA del mapa operativo y del tablero de despacho (panel)

Rama `feature/claude-seg-a11y-mapa-despacho-20261127`, worktree `~/ai-worktrees/seg-a11y-mapa-despacho`,
base `origin/develop` `b5fd833b`. Repo municipal (Decreto N°1/2015 SEGPRES: W3C obligatorio).

## Reglas del carril (obligatorias)

- **Memoria acotada:** todo Pest y PHPStan va precedido de
  `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock` (una suite pesada a la vez entre carriles). El candado
  puede tardar minutos en liberarse: esperar, no saltárselo.
- **Base de test propia:** el entorno del carril se carga con `. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh`
  (contenedor `seg-a11y-db`, puerto 13431, exclusivo de este carril). No tocar `phpunit.xml`. Nunca `migrate:fresh`
  contra otra base. No leer ni imprimir el contenido de `env.sh` (tiene claves): solo cargarlo con «.».
- **Solo los tests del área** (los que nombra este plan), nunca la suite completa.
- No `pkill -f`, no `git stash`, no cambiar de rama, no push, no `gh`. Commit local con
  `git commit --only -- <rutas>`, mensaje en español (Conventional Commits), **sin ninguna atribución a IA** (ni
  `Co-Authored-By`).
- Registrar cada verificación con `bash $S/verificar.sh seg-a11y-mapa-despacho <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- `vendor/`, `node_modules/` y `public/build/` ya están instalados en el worktree y no se versionan.
- No tocar `resources/js/**`, ni `theme.css`, ni ningún otro test existente.

## Diagnóstico

Los tres defectos son de vistas Blade del panel Filament (Livewire 4.3 / Filament 5.7 / Tailwind 4.3, Alpine incluido
en Livewire). Ambas páginas viven tras el interruptor `mapas-del-panel` (`app/Support/MapasDelPanel.php:27`).

1. `resources/views/filament/pages/mapa-operativo.blade.php:258-269`: cada evento de la línea de tiempo «En vivo» es
   un `<div class="cursor-pointer …" @click="evento.lat && mapa.flyTo(…)">`. No recibe foco, no tiene rol ni nombre
   (WCAG 2.1.1 Teclado, 4.1.2 Nombre-función-valor): con teclado o lector de pantalla no se puede centrar el mapa.
   Además `mapa` es `null` si MapLibre no cargó (`resources/js/mapa.js:114`, `:484`; la vista ya lo contempla en
   `:222`), y ahí `mapa.flyTo` lanzaría un `TypeError`.
   El foco visible **no** necesita clases: `resources/css/filament/admin/theme.css:117` pinta un anillo de 3 px a todo
   `button:focus-visible` del panel (candado en `tests/Feature/AccesibilidadDelPanelTest.php`), y gana a las
   utilidades `focus-visible:outline-*` (regla sin capa contra `@layer utilities`). Basta con que sea un `<button>` y
   con no apagarle el contorno.
2. `resources/views/filament/pages/despacho.blade.php:33-52`: el aviso «Sin conexión en vivo…» / «Se actualiza
   solo…» cambia con `x-show` según el estado del WebSocket, sin `role="status"` ni `aria-live` (WCAG 4.1.3 Mensajes
   de estado): quien usa lector no se entera de que el tablero dejó de actualizarse solo.
   `despacho.blade.php:119-125`: el botón de sonido lleva `:aria-pressed="silenciado ? 'true' : 'false'"` **y** un
   texto que cambia (`x-text="silenciado ? 'Activar sonido' : 'Silenciar sonido'"`). Silenciado se anuncia «Activar
   sonido, presionado»: dos señales que se contradicen. Se deja una sola: el texto (que además es la única visible).
3. `mapa-operativo.blade.php:154-157`: el `<label>` «Ocultar los demás» (`text-xs`, sin alto mínimo) mide ~16 px de
   alto: bajo los 24×24 px de WCAG 2.5.8. Precedente del repo: `resources/js/consola/components/sala/BarraDeFiltros.tsx:173`
   (`min-h-[32px]` en la etiqueta de cada casilla). Los botones vecinos de la misma fila (`:147-151`, `py-1.5 text-xs`)
   miden 28 px: con `min-h-7` la fila no cambia de alto al aparecer la casilla.

Un test existente condiciona la solución: `tests/Feature/AccesibilidadDelPanelTest.php:721` cuenta los
`aria-pressed="true|false"` **estáticos** del mapa y exige exactamente cuatro. El botón nuevo no lleva `aria-pressed`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cuatro correcciones de marcado en dos vistas Blade (un
  elemento, tres atributos y una clase); no hay tres casos ni acoplamiento probado. Un arreglo de causa no es un patrón.

## Tarea 1: test de vista en rojo y corrección de las dos vistas

**Archivos:** `tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php` (nuevo, primero),
`resources/views/filament/pages/mapa-operativo.blade.php`, `resources/views/filament/pages/despacho.blade.php`.

### Paso 1 — Test (crear el archivo tal cual, sin cambiar una coma)

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Despacho;
use App\Filament\Pages\MapaOperativo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/*
 * Tres detalles de WCAG 2.2 AA del mapa operativo y del tablero de despacho
 * que escribía ESTE repo y ninguna prueba miraba (Decreto N°1/2015 SEGPRES:
 * los sitios del Estado cumplen los estándares W3C).
 *
 * 1. La línea de tiempo «En vivo» del mapa centraba el mapa con un `<div>` con
 *    `@click`: sin teclado ni lector de pantalla no existía (2.1.1, 4.1.2).
 * 2. El tablero avisaba «Sin conexión en vivo» sin región viva (4.1.3) y el
 *    botón de sonido decía su estado dos veces y al revés: `aria-pressed` y un
 *    texto que cambia («Activar sonido, presionado»).
 * 3. La casilla «Ocultar los demás» medía menos de 24 px de alto (2.5.8).
 *
 * Son pruebas de vista: miran el HTML que entrega el servidor. Lo que sólo se
 * ve en el navegador (el foco pintado, los 24 px reales, que Tab+Enter mueva el
 * mapa) se verificó en vivo al hacer el cambio.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    // «Mapa operativo» y «Tablero de despacho» viven ocultas tras
    // `mapas-del-panel` (2026-10-02); esto prueba esas páginas.
    Feature::activate('mapas-del-panel');

    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

function htmlDeLaPaginaDelPanel(string $url): string
{
    return (string) test()
        ->actingAs(usuarioConRol(Roles::OPERADOR))
        ->get($url)
        ->assertOk()
        ->getContent();
}

/**
 * Las etiquetas de apertura de `$elemento` que contienen `$marca`.
 *
 * La expresión respeta las comillas: un `>` dentro de un atributo (`() => {`
 * en un `x-init`, `length > 1` en un `x-show`) no corta la etiqueta.
 *
 * @return list<string>
 */
function etiquetasDeAperturaCon(string $html, string $elemento, string $marca): array
{
    preg_match_all('/<'.$elemento.'\b(?:[^>"\']++|"[^"]*+"|\'[^\']*+\')*+>/', $html, $etiquetas);

    return array_values(array_filter(
        $etiquetas[0],
        static fn (string $etiqueta): bool => str_contains($etiqueta, $marca),
    ));
}

/** El valor de un atributo de una etiqueta de apertura, o `null` si no lo lleva. */
function atributoDeLaEtiqueta(string $etiqueta, string $nombre): ?string
{
    $encontrado = preg_match('/(?<=\s)'.preg_quote($nombre, '/').'="([^"]*)"/', $etiqueta, $partes);

    return $encontrado === 1 ? $partes[1] : null;
}

/** Lo que hay entre una etiqueta de apertura y el primer cierre de su elemento. */
function interiorDeLaEtiqueta(string $html, string $etiqueta, string $elemento): string
{
    $desde = strpos($html, $etiqueta);
    expect($desde)->not->toBeFalse();

    $resto = substr($html, (int) $desde + strlen($etiqueta));
    $hasta = strpos($resto, '</'.$elemento.'>');
    expect($hasta)->not->toBeFalse();

    return substr($resto, 0, (int) $hasta);
}

/*
|--------------------------------------------------------------------------
| 1. Mapa operativo: los eventos de «En vivo» se alcanzan con teclado
|--------------------------------------------------------------------------
*/

it('ningún div del mapa operativo centra el mapa con un clic', function () {
    $html = htmlDeLaPaginaDelPanel(MapaOperativo::getUrl());

    expect(etiquetasDeAperturaCon($html, 'div', 'flyTo('))->toBe([])
        ->and(etiquetasDeAperturaCon($html, 'button', 'flyTo('))->toHaveCount(1);
});

it('cada evento de «En vivo» es un botón con nombre accesible que dice que centra el mapa', function () {
    $html = htmlDeLaPaginaDelPanel(MapaOperativo::getUrl());
    $boton = etiquetasDeAperturaCon($html, 'button', 'flyTo(')[0] ?? '';

    expect(atributoDeLaEtiqueta($boton, 'type'))->toBe('button');

    // El nombre lleva la acción y lo que se lee en la fila (2.5.3: la etiqueta
    // visible va dentro del nombre accesible).
    expect(atributoDeLaEtiqueta($boton, ':aria-label'))
        ->toContain("'Centrar el mapa en '")
        ->toContain('evento.titulo')
        ->toContain('evento.hora');

    // No es un botón de alternancia, y el foco no se apaga: lo pinta el anillo
    // global del tema (candado en AccesibilidadDelPanelTest).
    expect($boton)
        ->not->toContain('aria-pressed')
        ->not->toContain('outline-none')
        ->not->toContain('tabindex');
});

it('el botón de un evento sin ubicación queda deshabilitado y lo dice en su nombre', function () {
    $html = htmlDeLaPaginaDelPanel(MapaOperativo::getUrl());
    $boton = etiquetasDeAperturaCon($html, 'button', 'flyTo(')[0] ?? '';

    // Sin `evento.lat` no hay adónde ir; sin mapa (`mapa === null`, falló la
    // descarga) `mapa.flyTo` reventaría.
    expect(atributoDeLaEtiqueta($boton, ':disabled'))
        ->toContain('evento.lat')
        ->toContain('mapa === null');

    expect(atributoDeLaEtiqueta($boton, ':aria-label'))
        ->toContain("'Sin ubicación en el mapa: '");
});

it('dentro del botón del evento sólo hay contenido de frase', function () {
    $html = htmlDeLaPaginaDelPanel(MapaOperativo::getUrl());
    $boton = etiquetasDeAperturaCon($html, 'button', 'flyTo(')[0] ?? '';
    $interior = interiorDeLaEtiqueta($html, $boton, 'button');

    // Un <p> o un <div> dentro de un <button> es HTML inválido.
    expect($interior)
        ->not->toMatch('/<(?:p|div|h[1-6]|ul|ol|li|section)\b/')
        ->toContain('x-text="evento.hora"')
        ->toContain('x-text="evento.titulo"')
        ->toContain('x-text="evento.detalle"');
});

/*
|--------------------------------------------------------------------------
| 2. Tablero de despacho: el aviso de conexión y el botón de sonido
|--------------------------------------------------------------------------
*/

it('el aviso de conexión del tablero es una región viva, con una sola declaración', function () {
    $html = htmlDeLaPaginaDelPanel(Despacho::getUrl());
    $avisos = etiquetasDeAperturaCon($html, 'div', 'enVivo: false');

    expect($avisos)->toHaveCount(1);

    // `role="status"` ya implica `aria-live="polite"` y `aria-atomic="true"`:
    // sumar `aria-live` sería declararlo dos veces (mismo criterio que el
    // `role="alert"` del mapa).
    expect(atributoDeLaEtiqueta($avisos[0], 'role'))->toBe('status')
        ->and($avisos[0])->not->toContain('aria-live');

    expect(interiorDeLaEtiqueta($html, $avisos[0], 'div'))
        ->toContain('Se actualiza solo cuando entra o cambia un incidente.')
        ->toContain('Sin conexión en vivo: recarga la página para ver los cambios.');
});

it('el botón de sonido dice su estado una sola vez: con el texto, sin aria-pressed', function () {
    $html = htmlDeLaPaginaDelPanel(Despacho::getUrl());
    $botones = etiquetasDeAperturaCon($html, 'button', 'alternarSonido()');

    expect($botones)->toHaveCount(1);

    expect($botones[0])->not->toContain('aria-pressed')
        ->and(atributoDeLaEtiqueta($botones[0], 'type'))->toBe('button')
        ->and(atributoDeLaEtiqueta($botones[0], 'x-text'))
        ->toBe("silenciado ? 'Activar sonido' : 'Silenciar sonido'");
});

/*
|--------------------------------------------------------------------------
| 3. Mapa operativo: «Ocultar los demás» con área táctil de 24 px o más
|--------------------------------------------------------------------------
*/

it('la etiqueta «Ocultar los demás» reserva 24 px de alto o más y sigue envolviendo a su casilla', function () {
    $html = htmlDeLaPaginaDelPanel(MapaOperativo::getUrl());
    $etiquetas = etiquetasDeAperturaCon($html, 'label', 'movilSeguido !== null');

    expect($etiquetas)->toHaveCount(1);

    // `min-h-6` son 24 px; vale cualquier mínimo igual o mayor (hasta `min-h-12`
    // o un valor arbitrario en píxeles de 24 o más).
    expect((string) atributoDeLaEtiqueta($etiquetas[0], 'class'))
        ->toMatch('/(?<![\w:-])min-h-(?:[6-9]|1[0-2]|\[(?:2[4-9]|[3-9]\d)px\])(?![\w-])/');

    expect(interiorDeLaEtiqueta($html, $etiquetas[0], 'label'))
        ->toContain('type="checkbox"')
        ->toContain('x-model="soloSeguido"')
        ->toContain('Ocultar los demás');
});
```

Si alguno de los nombres de función (`htmlDeLaPaginaDelPanel`, `etiquetasDeAperturaCon`, `atributoDeLaEtiqueta`,
`interiorDeLaEtiqueta`) ya existiera en `tests/` (hoy no existen: comprobar con `git grep -n "function <nombre>" tests`),
escribir `bloqueo.md`; no renombrar por cuenta propia.

### Paso 2 — Rojo (antes de tocar las vistas)

```bash
bash $S/verificar.sh seg-a11y-mapa-despacho 1 --rojo "bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php'"
```

Esperado: Pest falla (los 7 tests fallan por aserción, ninguno por error de sintaxis ni por 403/500); `verificar.sh`
sale 0 por el `--rojo`.

### Paso 3 — `mapa-operativo.blade.php`: el evento de «En vivo» pasa a ser un botón

Reemplazar el bloque del `<template x-for="evento in datos.enVivo" …>` (hoy `:258-269`) por exactamente esto
(conservando la indentación del archivo). El `<template x-if="capa === 'recorrido'">` de más arriba **no** se toca:
sus filas no hacen nada al clic.

```blade
                        {{--
                            Botón y no un `<div>` con `@click`: centrar el mapa en un
                            evento era imposible con teclado o lector de pantalla (WCAG
                            2.1.1 y 4.1.2). El nombre accesible lleva la acción y lo
                            mismo que se lee en la fila (2.5.3).

                            Deshabilitado si el evento no tiene ubicación -no hay adónde
                            ir, y el nombre lo dice- o si el mapa no llegó a cargar
                            (`mapa === null`): antes eso era un `TypeError` silencioso.

                            Sin clases de foco a propósito: el anillo lo pinta la regla
                            global `:focus-visible` del tema (`theme.css`), que además
                            les gana a las utilidades `focus-visible:outline-*`.
                            Adentro van `<span class="block">`: un `<p>` dentro de un
                            `<button>` es HTML inválido.
                        --}}
                        <template x-for="evento in datos.enVivo" :key="evento.ts + evento.titulo">
                            <button type="button"
                                    class="block w-full border-l-2 py-2 pl-3 text-left enabled:cursor-pointer enabled:hover:bg-gray-50 dark:enabled:hover:bg-gray-800"
                                    :class="{
                                       'border-amber-500': evento.tipo === 'incidente',
                                       'border-gray-300 dark:border-gray-600': evento.tipo !== 'incidente',
                                    }"
                                    :disabled="! evento.lat || mapa === null"
                                    :aria-label="(evento.lat ? 'Centrar el mapa en ' : 'Sin ubicación en el mapa: ') + evento.titulo + ', ' + evento.hora + (evento.detalle ? ', ' + evento.detalle : '')"
                                    @click="mapa.flyTo({ center: [evento.lng, evento.lat], zoom: 16 })">
                                <span class="block font-mono text-xs text-gray-600 dark:text-gray-400" x-text="evento.hora"></span>
                                <span class="block text-sm font-medium" x-text="evento.titulo"></span>
                                <span class="block text-xs text-gray-600 dark:text-gray-400" x-show="evento.detalle" x-text="evento.detalle"></span>
                            </button>
                        </template>
```

### Paso 4 — `mapa-operativo.blade.php`: «Ocultar los demás» con 28 px de alto

Reemplazar el `<label>` de `:154-157` por:

```blade
                    {{-- `min-h-7` (28 px): el área táctil mínima de WCAG 2.5.8 es 24×24 y
                         la etiqueta medía 16 px. 28 es el alto de los botones de móvil
                         de esta misma fila, así que la fila no salta al aparecer. --}}
                    <label x-show="movilSeguido !== null" x-cloak class="flex min-h-7 cursor-pointer items-center gap-1.5 text-xs text-gray-600 dark:text-gray-400">
                        <input type="checkbox" x-model="soloSeguido" @change="pintar()" class="h-4 w-4 rounded">
                        Ocultar los demás
                    </label>
```

### Paso 5 — `despacho.blade.php`: región viva y una sola señal en el botón de sonido

a) En el `<div x-data="{ enVivo: false }" …>` (`:33-44`) agregar `role="status"` como atributo propio, justo antes de
   `class="rounded-lg px-4 py-3 text-sm"`. **No** agregar `aria-live` ni `aria-atomic`. Agregar encima del `<div>`,
   dentro del comentario Blade que ya existe (`:22-32`) o en uno nuevo a continuación, este párrafo:

```blade
    {{--
        `role="status"`: el texto cambia solo cuando el WebSocket conecta o se
        cae, sin mover el foco, y sin región viva quien usa lector de pantalla
        seguía creyendo que el tablero se actualizaba (WCAG 4.1.3). Es «status»
        y no «alert»: no interrumpe lo que se esté leyendo. Ya implica
        `aria-live="polite"` y `aria-atomic="true"`; no se repiten. El sondeo de
        cada 5 s no re-anuncia nada: si el estado no cambió, el DOM tampoco.
    --}}
```

b) En el botón de sonido (`:119-125`) **quitar** la línea `:aria-pressed="silenciado ? 'true' : 'false'"`. El resto
   del botón queda igual (`type="button"`, `@click="alternarSonido()"`, la misma `class`, el mismo `x-text` y el texto
   de respaldo «Silenciar sonido»). Agregar al final del comentario Blade que lo precede (`:114-118`):

```blade
                 Una sola señal de estado: el texto, que nombra lo que el botón
                 va a hacer. Con `aria-pressed` además, silenciado se anunciaba
                 «Activar sonido, presionado»: dos mensajes que se contradicen.
```

### Paso 6 — Verde y commit

```bash
bash $S/verificar.sh seg-a11y-mapa-despacho 1 "bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php tests/Feature/AccesibilidadDelPanelTest.php tests/Feature/TableroDespachoTest.php tests/Feature/UbicarDesdeLaBandejaTest.php tests/Feature/MapaOperativoTest.php tests/Feature/Mapa'"
```

Esperado: salida 0, ningún `failed` (los avisos amarillos «!» de la suite son normales).

Commit: `git add` de las tres rutas y
`git commit --only -- tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php resources/views/filament/pages/mapa-operativo.blade.php resources/views/filament/pages/despacho.blade.php`
con mensaje `fix(a11y): eventos del mapa con teclado, aviso de conexión como región viva y casilla de 28 px`.

### Criterios de aceptación

- Los 7 tests del archivo nuevo pasan y los archivos de test preexistentes del comando siguen en verde, sin editarlos.
- En `mapa-operativo.blade.php` no queda ningún `<div>` con `flyTo(`; el botón nuevo no lleva `aria-pressed`,
  `tabindex` ni `outline-none`.
- En `despacho.blade.php` no queda `aria-pressed` en el botón de sonido ni `aria-live` en el aviso de conexión.
- No cambia ningún otro marcado, texto ni archivo JS/CSS.

## Tarea 2: CHANGELOG

**Archivo:** `CHANGELOG.md`.

Agregar como **primer** ítem de `### Corregido` dentro de `## [Sin publicar]` (hoy esa sección empieza en la línea
207 con «Anonimizar a una persona también borra los códigos de consulta…»), respetando el ancho de ~120 columnas:

```markdown
- **El mapa operativo y el tablero de despacho del panel se pueden usar con teclado y lector de pantalla**
  (WCAG 2.2 AA). En el mapa, cada evento de «En vivo» es ahora un botón: con Tab y Enter se centra el mapa en él, y
  queda deshabilitado —y lo dice— si el evento no tiene ubicación o el mapa no cargó; la casilla «Ocultar los demás»
  mide 28 px de alto (el mínimo táctil es 24). En el tablero, el aviso «Sin conexión en vivo» se anuncia al lector
  cuando cambia, y el botón de sonido dejó de anunciarse «Activar sonido, presionado»: su estado lo dice sólo el texto.
  **Al desplegar:** nada. Candado: `tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php`.
```

Verificación:

```bash
bash $S/verificar.sh seg-a11y-mapa-despacho 2 "bash -c 'set -e; grep -c \"AccesibilidadDelMapaYElDespachoTest\" CHANGELOG.md | grep -qx 1; . /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/DocumentacionAlDiaTest.php'"
```

Esperado: salida 0.

Commit: `git commit --only -- CHANGELOG.md` con mensaje
`docs(changelog): accesibilidad del mapa operativo y del tablero de despacho`.

### Criterios de aceptación

- La entrada está una sola vez, bajo `## [Sin publicar]` → `### Corregido`, y `DocumentacionAlDiaTest` pasa.

## Cierre (tarea `final`)

Cada comando registrado con `bash $S/verificar.sh seg-a11y-mapa-despacho final '<comando>'`, todos con salida 0:

1. `./vendor/bin/pint --test`
2. `bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
3. `bash -c '. /home/cesar/ai-worktrees/_planes/seg-a11y/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php tests/Feature/AccesibilidadDelPanelTest.php tests/Feature/TableroDespachoTest.php tests/Feature/UbicarDesdeLaBandejaTest.php tests/Feature/MapaOperativoTest.php tests/Feature/Mapa tests/Feature/DocumentacionAlDiaTest.php'`
4. `npm run build` (Tailwind tiene que generar `min-h-7` y las variantes `enabled:`; deja `public/build/`, que no se
   versiona).
5. `grep -rlq min-h-7 public/build/assets`
6. `grep -rlq enabled.:cursor-pointer public/build/assets`
7. `red-team-fuzzer .`
8. `universal-pattern-detector --with-semgrep .`

Los comandos que llevan comillas simples por dentro (2 y 3) se pasan a `verificar.sh` entre comillas dobles, como en
los ejemplos de las tareas 1 y 2.

Si `pint --test` marca el test nuevo, correr `./vendor/bin/pint tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php`,
confirmar que el contenido sólo cambió de formato, enmendar con un commit `style:` propio y volver a registrar.
`git status --short` tiene que quedar limpio (salvo `.superpowers/`).

La verificación en navegador (escritorio y 390 px, claro y oscuro, teclado, contraste y foco) la hace el arquitecto
después de la construcción; no es tarea del constructor.

## Fuera de alcance

- La consola Inertia/React (`resources/js/consola/**`) y `resources/js/mapa.js` / `aviso-denuncia.js`.
- Las filas de «Qué pasó en el turno» (capa recorrido): no tienen acción.
- La clase duplicada `dark:text-gray-400` de `despacho.blade.php:42` y `:89`, y el área táctil del botón de sonido.
- `theme.css`, `phpunit.xml`, migraciones, e2e de Playwright, push, PR.

PLAN_LISTO
