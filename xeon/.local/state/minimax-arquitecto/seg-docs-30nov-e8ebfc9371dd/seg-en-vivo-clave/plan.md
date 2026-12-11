# Plan: clave única y estable en la lista «En vivo» del mapa operativo (panel)

Rama `bugfix/claude-seg-en-vivo-clave-20261127`, worktree `~/ai-worktrees/seg-en-vivo-clave`. Base: la rama local
`feature/claude-seg-a11y-mapa-despacho-20261127` (`13c21219`), **no** `origin/develop`: ese carril reescribió las
mismas líneas del `x-for` (el `<div>` pasó a `<button>`) y partir de `develop` chocaría con él. Repo municipal.

## Reglas del carril (obligatorias)

- **Memoria acotada:** Pest y PHPStan SOLO bajo `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock` (una suite
  pesada a la vez entre carriles). El candado puede tardar minutos: esperar, no saltárselo. Para Pest ya está
  envuelto: `bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/pest.sh <rutas>` (carga el entorno y el candado).
- **Base de test propia:** contenedores `seg-envivo-db` (puerto 13451) y `seg-envivo-redis` (16451), exclusivos de
  este carril. No tocar `phpunit.xml`. Nunca `migrate:fresh` contra otra base. No leer ni imprimir el contenido de
  `/home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/env.sh` ni `env-serve.sh` (tienen claves): solo usarlos a
  través de `pest.sh` y `e2e.sh`.
- **Solo los tests del área** (los que nombra este plan), nunca la suite completa.
- **E2E:** `bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/e2e.sh <filtro>` desde la raíz del repo. Levanta
  `php artisan serve` en el puerto 8452 contra la base de desarrollo del carril (ya migrada y sembrada, con las
  cuentas de demostración) y corre Playwright con `CI=1`. La página usa el JS compilado: **después de tocar
  `resources/js/**` hay que correr `npm run build` antes del E2E**.
- No `pkill -f`, no `git stash`, no cambiar de rama, no push, no `gh`. Commit local con
  `git commit --only -- <rutas>`, mensaje en español (Conventional Commits), **sin ninguna atribución a IA** (ni
  `Co-Authored-By`).
- Registrar cada verificación con `bash $S/verificar.sh seg-en-vivo-clave <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- `vendor/`, `node_modules/`, `e2e/node_modules/` y `public/build/` ya están instalados en el worktree y no se
  versionan.
- No tocar nada de la skill del arquitecto ni de `/home/cesar/ai-worktrees/_planes/`.

## Diagnóstico

Stack leído de `composer.json`/`package.json`: Laravel 13, Filament 5, Livewire 4 (Alpine 3.17.5 incluido), Vite 7,
Vitest 4, Playwright. La página vive tras el interruptor `mapas-del-panel`.

1. `resources/views/filament/pages/mapa-operativo.blade.php:277`: la lista «En vivo» se dibuja con
   `<template x-for="evento in datos.enVivo" :key="evento.ts + evento.titulo">`. `ts` es el segundo Unix del hito y
   `titulo` es un texto fijo por tipo de hito («Entró un incidente», «Resuelto», «Salió un turno»…).
2. `app/Support/Mapa/DatosDelMapa.php:395-453` (`eventosEnVivo()`): cada evento es
   `{ts, hora, titulo, detalle, tipo, lat, lng}`. **No trae id.** El folio va en `detalle`, que no entra en la clave.
   Dos avisos que entran en el mismo segundo producen dos «Entró un incidente» con el mismo `ts`: clave repetida.
   Ordena con lo último primero y corta en 40 (`array_slice($eventos, 0, 40)`).
3. **Reproducido en navegador contra `origin/develop` (`cb8ee913`, sin el cambio de accesibilidad)**, con
   `mapas-del-panel` encendido y dos incidentes creados con el mismo `created_at`: el componente tiene los dos
   eventos (`datos.enVivo.length === 2`, mismo `ts` 1795802640, mismo título, folios `2026-000001` y `2026-000002`)
   y el DOM tiene **cero** filas (`[x-text="evento.titulo"]` → 0 nodos). El mensaje «Sin movimiento en las últimas
   12 horas» tampoco se ve (la lista no está vacía) y la consola no muestra ningún aviso: el panel queda en blanco
   en silencio. No es que falte una fila: se pierde la lista entera.
4. Los datos entran al cliente por dos caminos, y los dos tienen que quedar con clave:
   - el primer render: `resources/js/mapa.js:132`, `datos: { …, enVivo, sinUbicar }`, con lo que viene del `@js(...)`;
   - cada recarga: `resources/js/mapa.js:595-604` llama a `datosRecargados({ …, enVivo: enVivoNuevo, … })`
     (`resources/js/mapa-recarga.js:163-174`), que arma el objeto `datos` y está bajo test
     (`tests/js/mapa-recarga.test.js`).
5. `tests/js/mapa-recarga.test.js:98` exige hoy `assert.equal(datos.enVivo, respuestas.enVivo)` (identidad). Con este
   arreglo `datosRecargados()` devuelve una lista nueva con la clave puesta: esa línea cambia de contrato a propósito
   (Tarea 1).

**Decisión de diseño.** El payload no trae id, así que la clave se asigna en el cliente al recibir la lista. No se
agrega un id en el servidor porque el mismo arreglo alimenta la consola (`MapaDeSalaController::listaDeEventos()` hace
`new EventoDelMapaData(...$e)`): un campo nuevo rompería ese contrato y sus tipos generados, fuera del alcance de este
bug. Tampoco se usa un contador global que crezca con cada recarga: cambiaría todas las claves en cada evento de
Echo, Alpine recrearía las 40 filas y quien navega con teclado perdería el foco del botón en que está parado (los
eventos son botones desde el carril de accesibilidad). La clave es **la firma del evento más su número de aparición
entre los eventos de igual firma dentro de la lista**: única siempre, y la misma en cada recarga mientras el evento
siga en la lista.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (una clave de lista que no era única); se
  resuelve con una función pura de una decena de líneas y no hay tres casos ni acoplamiento que justifiquen un patrón.

## Tarea 1: clave única y estable para cada evento de «En vivo»

**Archivos:**

- Crear: `tests/js/mapa-eventos-clave.test.js`, `resources/js/geo/mapaDelPanel.enVivo.test.ts`,
  `e2e/tests/mapa-en-vivo-eventos-repetidos.spec.ts`.
- Modificar: `tests/js/mapa-recarga.test.js` (solo la aserción de identidad de `enVivo`, ver abajo),
  `resources/js/mapa-recarga.js`, `resources/js/mapa.js`,
  `resources/views/filament/pages/mapa-operativo.blade.php` (solo el `:key` del `x-for` de `datos.enVivo`).

**Contrato:**

- `resources/js/mapa-recarga.js` exporta `conClave(eventos)`:
  - devuelve un arreglo **nuevo**, con los mismos eventos, en el **mismo orden** y la **misma cantidad**;
  - cada elemento es una copia del evento con un campo más, `clave` (cadena no vacía); no muta la entrada;
  - las claves de una lista son todas distintas, aunque dos eventos sean idénticos en todos sus campos;
  - es determinista y estable: la misma lista da las mismas claves, y agregar un evento distinto al principio no
    cambia las claves de los que ya estaban;
  - `conClave(undefined)` y `conClave(null)` devuelven `[]`.
  - Forma sugerida: firma = los campos `ts`, `tipo`, `titulo`, `detalle`, `lat`, `lng` unidos con un separador;
    clave = firma + `#` + número de veces que esa firma ya apareció antes en la lista. Sin estado fuera de la llamada.
- `datosRecargados()` devuelve `enVivo: conClave(enVivo)`. Las demás capas no cambian (`eventos` sigue pasando por
  identidad).
- `mapa.js`: el estado inicial usa `enVivo: conClave(enVivo)` (importándola junto a `datosRecargados`).
- Blade: `<template x-for="evento in datos.enVivo" :key="evento.clave">`. No se toca nada más de esa plantilla, ni el
  `x-for` de `eventosHastaAhora` (ver «Fuera de alcance»). Dejar una línea en el comentario Blade que ya está encima
  explicando por qué la clave no es `ts + titulo`.
- No cambia el orden ni el tope de la lista (los decide el servidor: lo último primero, 40).

**Paso 1 — tests primero.** Crear los tres archivos con este contenido exacto y cambiar la aserción indicada.

`tests/js/mapa-eventos-clave.test.js`:

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { describe, it } from 'node:test';

import { conClave, datosRecargados } from '../../resources/js/mapa-recarga.js';

/*
 * La clave de cada fila de «En vivo» (mapa operativo del panel).
 *
 * EL CASO QUE MOTIVA ESTO: la lista se dibuja con un `x-for` de Alpine cuya
 * clave era `evento.ts + evento.titulo`. Dos avisos que entran en el mismo
 * segundo dan dos «Entró un incidente» con el mismo `ts`: la clave se repite
 * y Alpine deja de dibujar la lista ENTERA, sin ningún aviso en la consola.
 * La central se queda sin la línea de tiempo justo cuando hay más movimiento.
 *
 * El servidor no manda un id por evento (`DatosDelMapa::eventosEnVivo()`), así
 * que la clave se arma acá, al recibir la lista. Tiene que ser única SIEMPRE y
 * además estable entre recargas: el mapa se recarga con cada evento de Echo, y
 * si las claves cambiaran Alpine recrearía todas las filas y quien navega con
 * teclado perdería el foco del botón en que estaba.
 */
const evento = (extra = {}) => ({
    ts: 1795802640,
    hora: '14:04',
    titulo: 'Entró un incidente',
    detalle: '2026-000001 · Robo',
    tipo: 'incidente',
    lat: -34.0667,
    lng: -70.7264,
    ...extra,
});

const claves = (lista) => lista.map((e) => e.clave);

describe('clave de cada evento de «En vivo»', () => {
    it('dos eventos del mismo segundo y con el mismo título reciben claves distintas', () => {
        const lista = conClave([evento({ detalle: '2026-000001 · Robo' }), evento({ detalle: '2026-000002 · Riña' })]);

        assert.equal(new Set(claves(lista)).size, 2);
    });

    it('dos eventos idénticos en todos sus campos también reciben claves distintas', () => {
        const lista = conClave([evento(), evento(), evento()]);

        assert.equal(new Set(claves(lista)).size, 3);
    });

    it('la clave es una cadena no vacía', () => {
        for (const clave of claves(conClave([evento(), evento({ ts: 1795802700, titulo: 'Resuelto' }), evento({ lat: null, lng: null })]))) {
            assert.equal(typeof clave, 'string');
            assert.notEqual(clave, '');
        }
    });

    it('no cambia el orden, la cantidad ni los campos de los eventos', () => {
        const entrada = [
            evento({ ts: 1795802700, titulo: 'Resuelto' }),
            evento(),
            evento({ ts: 1795802000, titulo: 'Salió un turno', tipo: 'turno', detalle: 'M-03', lat: null, lng: null }),
            evento(),
        ];

        const salida = conClave(entrada);

        assert.equal(salida.length, entrada.length);
        assert.deepEqual(salida.map(({ clave, ...resto }) => resto), entrada);
    });

    it('no modifica la lista ni los eventos que recibe', () => {
        const entrada = [evento(), evento()];
        const copia = structuredClone(entrada);

        const salida = conClave(entrada);

        assert.deepEqual(entrada, copia);
        assert.notEqual(salida, entrada);
        assert.equal('clave' in entrada[0], false);
    });

    it('la misma lista da las mismas claves en cada recarga', () => {
        const lista = [evento(), evento(), evento({ ts: 1795802700, titulo: 'Resuelto' })];

        assert.deepEqual(claves(conClave(structuredClone(lista))), claves(conClave(structuredClone(lista))));
    });

    it('un evento nuevo arriba no les cambia la clave a los que ya estaban', () => {
        // Es lo que pasa en cada recarga: entra algo y se suma al principio.
        // Con un índice o un contador global TODAS las claves se correrían.
        const antes = [evento({ detalle: '2026-000002 · Riña' }), evento(), evento()];
        const despues = [evento({ ts: 1795802999, titulo: 'Despachado a M-03' }), ...antes];

        assert.deepEqual(claves(conClave(despues)).slice(1), claves(conClave(antes)));
    });

    it('sin lista devuelve una lista vacía (la vista hace .length)', () => {
        assert.deepEqual(conClave(undefined), []);
        assert.deepEqual(conClave(null), []);
        assert.deepEqual(conClave([]), []);
    });
});

describe('la recarga del mapa escribe «En vivo» con su clave', () => {
    const respuestas = {
        patrullas: [{ id: 1 }],
        incidentes: [{ id: 2 }],
        calor: [[1, 2]],
        cobertura: [[3, 4]],
        recorrido: [[5, 6]],
        eventos: [{ ts: 1, titulo: 'Comenzó el turno' }],
        enVivo: [evento({ detalle: '2026-000001 · Robo' }), evento({ detalle: '2026-000002 · Riña' })],
        sinUbicar: [],
    };

    it('cada evento de enVivo sale con una clave distinta y en el mismo orden', () => {
        const datos = datosRecargados(respuestas);

        assert.equal(new Set(claves(datos.enVivo)).size, 2);
        assert.deepEqual(datos.enVivo.map((e) => e.detalle), ['2026-000001 · Robo', '2026-000002 · Riña']);
    });

    it('las demás capas no se tocan', () => {
        const datos = datosRecargados(respuestas);

        assert.equal(datos.eventos, respuestas.eventos);
        assert.equal(datos.patrullas, respuestas.patrullas);
        assert.equal(datos.incidentes, respuestas.incidentes);
    });
});

describe('la vista usa esa clave', () => {
    const vista = readFileSync(new URL('../../resources/views/filament/pages/mapa-operativo.blade.php', import.meta.url), 'utf8');

    it('el x-for de datos.enVivo usa evento.clave', () => {
        const plantilla = vista.match(/<template\s+x-for="evento in datos\.enVivo"\s+:key="([^"]+)"/);

        assert.notEqual(plantilla, null, 'no se encontró el x-for de datos.enVivo con su :key');
        assert.equal(plantilla[1], 'evento.clave');
    });
});
```

`resources/js/geo/mapaDelPanel.enVivo.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import '../mapa.js';

/*
 * «En vivo» del mapa operativo del panel, en el PRIMER render.
 *
 * La lista llega dos veces: en el HTML inicial (`@js(...)`) y en cada
 * `recargar()`. La recarga está cubierta en `tests/js/mapa-eventos-clave.test.js`;
 * esto cubre el estado con que nace el componente, que es lo que Alpine dibuja
 * antes de que conteste el servidor. Sin clave ahí, dos avisos del mismo
 * segundo dejaban la lista en blanco hasta la primera recarga.
 */
type Evento = { ts: number; hora: string; titulo: string; detalle: string; tipo: string; lat: number | null; lng: number | null; clave?: string };
type Componente = { datos: { enVivo: Evento[] } };

const repetido = { ts: 1795802640, hora: '14:04', titulo: 'Entró un incidente', tipo: 'incidente', lat: -34.0667, lng: -70.7264 };

describe('estado inicial de «En vivo» en el mapa del panel', () => {
    it('dos eventos del mismo segundo y título nacen con claves distintas, en el mismo orden', () => {
        const fabrica = (window as unknown as { mapaOperativo: (o: Record<string, unknown>) => Componente }).mapaOperativo;

        const componente = fabrica({
            centro: { lat: -34.07, lng: -70.73 },
            patrullas: [],
            incidentes: [],
            calor: [],
            enVivo: [
                { ...repetido, detalle: '2026-000001 · Robo' },
                { ...repetido, detalle: '2026-000002 · Riña' },
            ],
        });

        const claves = componente.datos.enVivo.map((e) => e.clave);

        expect(claves.every((clave) => typeof clave === 'string' && clave !== '')).toBe(true);
        expect(new Set(claves).size).toBe(2);
        expect(componente.datos.enVivo.map((e) => e.detalle)).toEqual(['2026-000001 · Robo', '2026-000002 · Riña']);
    });
});
```

`e2e/tests/mapa-en-vivo-eventos-repetidos.spec.ts`:

```ts
import { test, expect } from '@playwright/test';

import { conMapasDelPanel } from './mapasDelPanel';
import { borrarIncidentesDePrueba } from './sala-datos';
import { conTeselasSimuladas } from './teselasDeTerceros';
import { enLaAplicacion } from './tinker';

// El mapa carga teselas de un tercero: se simulan (ver teselasDeTerceros.ts).
conTeselasSimuladas();

// /admin/mapa vive oculta tras `mapas-del-panel` (2026-10-02).
conMapasDelPanel();

/**
 * Dos eventos de la lista «En vivo» con el mismo segundo y el mismo título.
 *
 * EL CASO QUE MOTIVA ESTO: la lista se dibuja con un `x-for` de Alpine cuya
 * clave era `evento.ts + evento.titulo`. Dos avisos que entran en el mismo
 * segundo producen dos «Entró un incidente» con el mismo `ts`: la clave se
 * repite y Alpine deja de dibujar la lista ENTERA, sin avisar en la consola.
 * La central se queda sin la línea de tiempo justo cuando hay más movimiento.
 *
 * La prueba no depende de si la fila es un `<div>` o un `<button>`: busca los
 * nodos por el `x-text` que los llena, que es lo que Alpine deja en el DOM.
 */
const PREFIJO = '[e2e:en-vivo-clave]';

let folios: string[] = [];

/** Los detalles de «En vivo» tal como los arma el servidor, en su orden. */
function detallesDelServidor(): string[] {
  const salida = enLaAplicacion(
    'echo "@@JSON@@" . json_encode(array_map(fn ($e) => $e["detalle"], app(\\App\\Support\\Mapa\\DatosDelMapa::class)->eventosEnVivo()));',
  );

  return JSON.parse(salida.split('@@JSON@@')[1] ?? '[]') as string[];
}

test.beforeAll(() => {
  // `$cuando` se calcula UNA vez: los dos avisos comparten el segundo exacto.
  const salida = enLaAplicacion(
    '$cuando = now()->subMinutes(5)->startOfMinute();' +
      ' foreach ([1, 2] as $n) {' +
      ` $i = \\App\\Models\\Incidente::factory()->delCatalogo()->create(["estado" => "sin_confirmar", "descripcion" => "${PREFIJO} evento repetido " . $n, "latitud" => -34.0667, "longitud" => -70.7264, "created_at" => $cuando]);` +
      ' echo "FOLIO=" . $i->folio . "\\n"; }',
  );

  folios = [...salida.matchAll(/FOLIO=(\S+)/g)].map((m) => m[1]!);

  if (folios.length !== 2) {
    throw new Error('No se pudieron sembrar los dos avisos del mismo segundo: ' + salida.slice(0, 300));
  }
});

test.afterAll(() => {
  borrarIncidentesDePrueba(PREFIJO);
});

test('dos eventos del mismo segundo y con el mismo título se dibujan los dos en «En vivo»', async ({ page }) => {
  const esperados = detallesDelServidor();

  // La siembra es lo que se quiere probar: los dos avisos están en la lista del servidor.
  for (const folio of folios) {
    expect(esperados.filter((detalle) => detalle.includes(folio))).toHaveLength(1);
  }

  await page.goto('/admin/mapa');
  await expect(page.getByRole('heading', { name: 'Mapa operativo' })).toBeVisible();
  await expect(page.getByRole('heading', { name: 'En vivo', exact: true })).toBeVisible();

  const detalles = page.locator('[x-text="evento.detalle"]');

  // Cada aviso sembrado tiene su fila, con su folio en el detalle.
  for (const folio of folios) {
    await expect(detalles.filter({ hasText: folio }), `falta la fila del aviso ${folio}`).toHaveCount(1);
    await expect(detalles.filter({ hasText: folio })).toBeVisible();
  }

  // Y la lista entera está: ni una fila de menos ni una de más.
  await expect(page.locator('[x-text="evento.titulo"]')).toHaveCount(esperados.length);

  // El mapa se recarga solo al abrir (`recargar()`) y vuelve a escribir la
  // lista: tiene que seguir completa después, no sólo en el primer render.
  await page.waitForTimeout(3000);
  await expect(page.locator('[x-text="evento.titulo"]')).toHaveCount(esperados.length);

  for (const folio of folios) {
    await expect(detalles.filter({ hasText: folio })).toHaveCount(1);
  }
});

test('el orden y la cantidad de la lista son los del servidor: lo último arriba', async ({ page }) => {
  const esperados = detallesDelServidor();

  await page.goto('/admin/mapa');
  await expect(page.getByRole('heading', { name: 'En vivo', exact: true })).toBeVisible();
  await expect(page.locator('[x-text="evento.titulo"]')).toHaveCount(esperados.length);

  // `allTextContents` y no `allInnerTexts`: no depende de lo que el navegador pinte.
  expect(await page.locator('[x-text="evento.detalle"]').allTextContents()).toEqual(esperados);
});
```

En `tests/js/mapa-recarga.test.js`, dentro de `it('no pierde ninguna de las capas que ya se escribían', …)`, reemplazar
la línea

```js
        assert.equal(datos.enVivo, respuestas.enVivo);
```

por

```js
        // `enVivo` ya no pasa por identidad: la recarga le pone a cada evento
        // su `clave` (ver mapa-eventos-clave.test.js). Sigue siendo la misma lista.
        assert.deepEqual(datos.enVivo.map(({ id }) => id), [8]);
        assert.equal(datos.eventos, respuestas.eventos);
```

Ningún otro cambio en ese archivo.

**Paso 2 — rojo.** Antes de tocar `resources/`:

```bash
bash $S/verificar.sh seg-en-vivo-clave 1 --rojo 'node --test tests/js/mapa-eventos-clave.test.js'
bash $S/verificar.sh seg-en-vivo-clave 1 --rojo 'npx vitest run resources/js/geo/mapaDelPanel.enVivo.test.ts'
bash $S/verificar.sh seg-en-vivo-clave 1 --rojo 'bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/e2e.sh mapa-en-vivo-eventos-repetidos'
```

Esperado: los tres fallan. El primero porque `conClave` no existe; el segundo porque las claves son `undefined`; el
E2E en `falta la fila del aviso …` con 0 filas (es el bug, reproducido en el navegador).

**Paso 3 — implementación mínima** según el contrato de arriba, y `npm run build`.

**Paso 4 — verde:**

```bash
bash $S/verificar.sh seg-en-vivo-clave 1 'node --test tests/js/mapa-eventos-clave.test.js tests/js/mapa-recarga.test.js'
bash $S/verificar.sh seg-en-vivo-clave 1 'npx vitest run resources/js/geo'
bash $S/verificar.sh seg-en-vivo-clave 1 "bash -c 'npm run build && bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/e2e.sh mapa-en-vivo-eventos-repetidos mapa-recursos'"
```

Esperado: `node --test` con `fail 0`; Vitest con todos los archivos de `resources/js/geo` en verde; Playwright
`5 passed` (el `setup`, las dos pruebas nuevas y las dos de `mapa-recursos`).

**Criterios de aceptación:**

- Con dos avisos creados en el mismo segundo, «En vivo» muestra las dos filas y el resto de la lista, en el primer
  render y después de la recarga.
- El orden y la cantidad de filas son exactamente los que devuelve `eventosEnVivo()`.
- `:key="evento.ts + evento.titulo"` ya no está en el `x-for` de `datos.enVivo`.
- Ningún test se debilitó: los tres archivos nuevos quedan tal cual están escritos acá.

**Commit:** `fix(mapa): clave única por evento en la lista «En vivo» del panel` (con el porqué en el cuerpo), con
`git commit --only --` y las siete rutas de esta tarea.

## Tarea 2: CHANGELOG

**Archivos:** Modificar `CHANGELOG.md`.

En `## [Sin publicar]`, sección `### Corregido`, agregar como **primera** entrada (antes de «El mapa operativo y el
tablero de despacho del panel se pueden usar con teclado…»), con líneas de hasta 120 columnas:

```markdown
- **La lista «En vivo» del mapa operativo ya no queda en blanco cuando dos hechos caen en el mismo segundo.** Si dos
  avisos entraban a la vez (o dos casos se resolvían juntos), el panel dejaba de dibujar la lista entera, sin ningún
  aviso de error, justo cuando había más movimiento. Cada evento tiene ahora su propia identidad en pantalla; el
  orden (lo último arriba) y el tope de 40 no cambian. **Al desplegar:** nada. Candados:
  `tests/js/mapa-eventos-clave.test.js` y `e2e/tests/mapa-en-vivo-eventos-repetidos.spec.ts`.
```

**Verificación:**

```bash
bash $S/verificar.sh seg-en-vivo-clave 2 "bash -c 'set -e; grep -c \"mapa-en-vivo-eventos-repetidos.spec.ts\" CHANGELOG.md | grep -qx 1; bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/pest.sh tests/Feature/DocumentacionAlDiaTest.php'"
```

Esperado: salida 0, Pest sin fallos.

**Criterios de aceptación:** la entrada está una sola vez, bajo `[Sin publicar]` → `### Corregido`, y
`DocumentacionAlDiaTest` pasa.

**Commit:** `docs(changelog): lista «En vivo» con eventos del mismo segundo`.

## Verificación final

Todo con `bash $S/verificar.sh seg-en-vivo-clave final '<comando>'`, con el árbol limpio (todo commiteado):

1. `node --test tests/js/mapa-eventos-clave.test.js tests/js/mapa-recarga.test.js tests/js/mapa-coalescencia.test.js tests/js/mapa-encuadre.test.js`
2. `npx vitest run resources/js/geo`
3. `npx tsc --noEmit`
4. `npm --prefix e2e run typecheck`
5. `bash -c 'npm run build && bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/e2e.sh mapa-en-vivo-eventos-repetidos mapa-recursos'`
6. `bash /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/pest.sh tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php tests/Feature/MapaOperativoTest.php tests/Feature/DocumentacionAlDiaTest.php`
7. `bash -c '. /home/cesar/ai-worktrees/_planes/seg-en-vivo-clave/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
8. `red-team-fuzzer .`
9. `universal-pattern-detector --with-semgrep .`

Todos con salida 0. Si un escáner marca un hallazgo alto en un archivo que este plan no toca, no se arregla acá: se
anota en `.superpowers/minimax/seg-en-vivo-clave/bloqueo.md` con la salida literal.

La verificación en navegador (escritorio y 390 px, claro y oscuro, teclado sobre los botones de la lista) la hace el
arquitecto después de la construcción, con `mapas-del-panel` encendido.

## Fuera de alcance

- El `x-for` de `eventosHastaAhora` (capa «Recorrido», `mapa-operativo.blade.php:236`), que usa la misma clave
  `evento.ts + evento.titulo`: se reporta, no se arregla acá.
- Las claves equivalentes de la consola React (`ReproduccionDeIncidente.tsx`, `MapaDeLaSala.tsx`, `MapaVivo.tsx`) y
  los `wire:key` de los widgets: se reportan, no se arreglan acá.
- `app/Support/Mapa/DatosDelMapa.php`, `EventoDelMapaData`, tipos generados y cualquier PHP: no se tocan.
- `theme.css`, `phpunit.xml`, migraciones, otros tests existentes, push, PR.

PLAN_LISTO
