# Plan: clave única y estable en las demás listas de eventos (panel, consola y widgets)

Rama `bugfix/claude-seg-claves-listas-20261127`, worktree `~/ai-worktrees/seg-claves-listas`. Base: la rama
`bugfix/claude-seg-en-vivo-clave-20261127` (`8e3691a6`, en `origin`), **no** `origin/develop`: ese carril trae
`conClave()` en `resources/js/mapa-recarga.js`, que este plan reutiliza. Repo municipal.

## Reglas del carril (obligatorias)

- **Memoria acotada:** Pest y PHPStan SOLO bajo `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock` (una suite
  pesada a la vez entre carriles). El candado puede tardar minutos: esperar, no saltárselo. Para Pest ya está
  envuelto: `bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/pest.sh <rutas>` (carga el entorno y el candado).
- **Base de test propia:** contenedores `seg-claves-db` (puerto 13461) y `seg-claves-redis` (16461), exclusivos de
  este carril. No tocar `phpunit.xml`. Nunca `migrate:fresh` contra otra base. No leer ni imprimir el contenido de
  `/home/cesar/ai-worktrees/_planes/seg-claves-listas/env.sh` ni `env-serve.sh` (tienen claves): solo usarlos a
  través de `pest.sh` y `e2e.sh`.
- **Solo los tests del área** (los que nombra este plan), nunca la suite completa.
- **E2E:** `bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/e2e.sh <filtro>` desde la raíz del repo. Levanta
  `php artisan serve` en el puerto 8461 contra la base de desarrollo del carril (ya migrada y sembrada, con las
  cuentas de demostración) y corre Playwright con `CI=1`. Las páginas usan el JS compilado: **después de tocar
  `resources/js/**` hay que correr `npm run build` antes del E2E**.
- No `pkill -f`, no `git stash`, no cambiar de rama, no push, no `gh`. Commit local con
  `git commit --only -- <rutas>`, mensaje en español (Conventional Commits), **sin ninguna atribución a IA** (ni
  `Co-Authored-By`, ni `Claude-Session`, ni ninguna otra línea de ese tipo).
- Registrar cada verificación con `bash $S/verificar.sh seg-claves-listas <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- `vendor/`, `node_modules/`, `e2e/node_modules/` y `public/build/` ya están instalados en el worktree y no se
  versionan.
- No tocar nada de la skill del arquitecto ni de `/home/cesar/ai-worktrees/_planes/`.
- Antes de escribir vistas Blade/Livewire leer la skill `blade-livewire-design`; antes de tocar
  `resources/js/consola/**`, la skill `inertia-react-design`. Lo que este plan fija manda si hubiera diferencia.

## Diagnóstico

Stack leído de `composer.json`/`package.json`: Laravel 13, Filament 5, Livewire 4 (Alpine incluido), React 19 +
Inertia en `/consola`, Vite 7, Vitest 4, Playwright. El carril anterior arregló la lista «En vivo» del panel; el mismo
defecto (una clave de lista que no es única, o que es la posición) quedó en estos lugares:

1. `resources/views/filament/pages/mapa-operativo.blade.php:236` — capa «Recorrido» del panel:
   `<template x-for="evento in eventosHastaAhora" :key="evento.ts + evento.titulo">`. `eventosHastaAhora`
   (`resources/js/mapa.js:1041`) sale de `datos.eventos`, que sólo se escribe en `datosRecargados()`
   (`resources/js/mapa-recarga.js:189-200`; nace `[]` en `mapa.js:132`). `DatosDelMapa::eventosDelTurno()`
   (`app/Support/Mapa/DatosDelMapa.php:312-390`) no manda id y produce «Le despacharon un incidente», «Llegó al lugar»
   y «Resolvió el incidente» con `ts` al segundo: dos incidentes despachados juntos repiten la clave.
2. `resources/js/consola/pages/ReproduccionDeIncidente.tsx:150` — `key={`${hito.ts}-${hito.titulo}`}` sobre
   `ficha.historial` (`HitoDeFichaData`: `ts`, `hora`, `titulo`; sin id). Caso real: al cerrar un incidente con dos o
   más apoyos, `ArmadorDeFicha::tituloDelHito()` (`app/Support/Consola/ArmadorDeFicha.php:206`) da varios «Se liberó
   un móvil de apoyo» en el mismo segundo.
3. `resources/js/consola/components/sala/MapaDeLaSala.tsx:560` — `key={`${e.ts}-${e.titulo}`}` sobre
   `recorrido.eventos` (`EventoDelMapaData`, sin id). Y `:660`, la lista «Últimas 12 horas»,
   `key={`${e.ts}-${e.titulo}-${e.detalle}`}`: mismo defecto con un campo más (dos eventos idénticos la repiten). No
   estaba en el encargo; se arregla acá porque es la misma línea y el mismo arreglo.
4. `resources/js/consola/components/sala/MapaVivo.tsx:1026` — `poner(`r:e:${evento.ts}:${evento.titulo}`, …)`. `poner`
   (`:858-880`) guarda los marcadores en un `Map` por clave: con la clave repetida el segundo hito **mueve** el
   marcador del primero en vez de crear el suyo.
5. `resources/views/filament/widgets/cronologia-de-audio.blade.php:13` y `:44` — los dos `@foreach` (grabaciones y
   tramos) no tienen `wire:key`, y el widget se refresca solo (`CronologiaDeAudio::getListeners()`, eventos
   `audio.recibido` y `transcripcion.lista`) con un `<audio>` por tramo. El dato sí trae id: `grabacion_id` y
   `tramo['id']`.
6. `resources/views/filament/widgets/todo-sobre-este-caso.blade.php:45` — `wire:key="evento-del-caso-{{ $loop->index }}"`.
   `ArmadorDeCronologia::delIncidente()` ordena por `ts`, así que un evento con hora anterior entra al medio y corre
   el índice de todos los de abajo. El evento no trae id (`ArmadorDeCronologia::evento()`).

**Reproducido antes de planificar** (sobre `8e3691a6`, con los tests de este plan; salidas en
`/home/cesar/ai-worktrees/_planes/seg-claves-listas/rojo-*.log`):

- Navegador (Playwright), turno con dos incidentes despachados en el mismo segundo: en `/admin/mapa` → «Recorrido», el
  servidor entrega 7 eventos y el DOM tiene **0** filas (la lista entera en blanco, sin aviso en consola). En
  `/consola/sala` → «Recorrido», hay **4** marcadores de hito donde corresponden 6.
- Vitest: React avisa «Encountered two children with the same key» en las tres listas; en la bitácora, al insertar un
  hito antes de los repetidos quedan **6** filas para 5 hitos (una vieja no se quita); `MapaVivo` deja 1 marcador de 2.
- Pest: las claves de «Todo sobre este caso» pasan de `…-1,-2,-3` a `…-2,-3,-4` al entrar un evento al medio;
  «Cronología de audio» no tiene ninguna.

**Decisión de diseño.**

- **Panel (Alpine):** `datosRecargados()` devuelve `eventos: conClave(eventos)`, igual que ya hace con `enVivo`. La
  clave se pone al recibir la lista, no en el getter: `eventosHastaAhora` filtra por `ts`, y los eventos de igual firma
  comparten `ts`, así que entran o salen juntos del filtro y conservan su número de aparición durante la reproducción.
- **Consola (React):** se reutiliza **la misma** `conClave()` (una sola implementación). `tsconfig.json` no tiene
  `allowJs`, así que se agrega su declaración de tipos al lado, `resources/js/mapa-recarga.d.ts`. El módulo no tiene
  dependencias ni efectos al cargarse (lo dice su cabecera), así que importarlo desde la consola no arrastra nada.
- **Widgets (Livewire):** «Cronología de audio» usa los ids reales. «Todo sobre este caso» no los tiene en el arreglo
  y `ArmadorDeCronologia` es contrato de otras pantallas: la clave se arma en el widget con la misma regla (firma +
  aparición), sobre campos que no cambian durante la vida del evento.
- No se cambia el orden, la cantidad ni el contenido de ninguna lista. No se agrega id en el servidor
  (`EventoDelMapaData`, `HitoDeFichaData` y los tipos generados no se tocan).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es el mismo arreglo de causa (una clave de lista que no era única)
  aplicado en seis lugares con una función pura que ya existe; no hay acoplamiento ni variación que un patrón ordene.

## Tarea 1: tests de aceptación (en rojo)

**Archivos:**

- Crear, con el contenido exacto de la sección «Tests de aceptación» del final de este plan:
  `tests/js/mapa-recorrido-clave.test.js`,
  `resources/js/consola/pages/ReproduccionDeIncidente.claves.test.tsx`,
  `resources/js/consola/components/sala/MapaDeLaSala.claves.test.tsx`,
  `resources/js/consola/components/sala/MapaVivo.claves.test.tsx`,
  `tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php`,
  `e2e/tests/recorrido-eventos-repetidos.spec.ts`.
- Modificar (sólo una aserción en cada uno; el contrato de `eventos` cambia a propósito, igual que cambió el de
  `enVivo` en el carril anterior):
  - `tests/js/mapa-recarga.test.js:101`: reemplazar `assert.equal(datos.eventos, respuestas.eventos);` por

    ```js
            // `eventos` tampoco pasa ya por identidad: la recarga le pone a cada
            // evento su `clave` (ver mapa-recorrido-clave.test.js). Sigue siendo la misma lista.
            assert.deepEqual(datos.eventos.map(({ clave, ...resto }) => resto), respuestas.eventos);
    ```
  - `tests/js/mapa-eventos-clave.test.js:124`: reemplazar `assert.equal(datos.eventos, respuestas.eventos);` por

    ```js
            assert.deepEqual(datos.eventos.map(({ clave, ...resto }) => resto), respuestas.eventos);
    ```

**Rojo** (antes de tocar `resources/` fuera de los tests y `app/`):

```bash
bash $S/verificar.sh seg-claves-listas 1 --rojo 'node --test tests/js/mapa-recorrido-clave.test.js'
bash $S/verificar.sh seg-claves-listas 1 --rojo 'npx vitest run resources/js/consola/pages/ReproduccionDeIncidente.claves.test.tsx resources/js/consola/components/sala/MapaDeLaSala.claves.test.tsx resources/js/consola/components/sala/MapaVivo.claves.test.tsx'
bash $S/verificar.sh seg-claves-listas 1 --rojo 'bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/pest.sh tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php'
bash $S/verificar.sh seg-claves-listas 1 --rojo 'bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/e2e.sh recorrido-eventos-repetidos'
```

Esperado (ya comprobado por el arquitecto): `node --test` 6 fallos de 8; Vitest 8 fallos de 12; Pest 3 fallos de 6;
Playwright 2 fallos (`panel:` con 0 filas, `consola:` con 4 marcadores de 6) y 2 que pasan.

**Verde de esta tarea** (los tests compilan y los dos archivos tocados siguen pasando):

```bash
bash $S/verificar.sh seg-claves-listas 1 "bash -c 'set -e; npx tsc --noEmit; npm --prefix e2e run typecheck; ./vendor/bin/pint --test tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php; node --test tests/js/mapa-recarga.test.js tests/js/mapa-eventos-clave.test.js'"
```

Esperado: salida 0.

**Criterios de aceptación:** los seis archivos nuevos quedan idénticos a los de este plan (si Pint pide un cambio de
formato en el PHP, se aplica sólo el formato); fallan por los motivos de arriba y no por un error de sintaxis o de
montaje.

**Commit:** `test: claves de lista repetidas en el recorrido, la bitácora y los widgets` con las ocho rutas.

## Tarea 2: panel — clave de «Qué pasó en el turno» (capa «Recorrido»)

**Archivos:** Modificar `resources/js/mapa-recarga.js`, `resources/views/filament/pages/mapa-operativo.blade.php`.

**Contrato:**

- `datosRecargados()` devuelve `eventos: conClave(eventos)`. Las demás capas no cambian. Actualizar el docblock de
  `conClave()` para que diga que sirve a las dos listas («En vivo» y los eventos del turno).
- Blade, línea 236: `<template x-for="evento in eventosHastaAhora" :key="evento.clave">`, con un comentario Blade
  corto encima que diga por qué no es `ts + titulo`. Nada más de esa plantilla cambia.
- `resources/js/mapa.js` no se toca: `eventos` nace `[]` y sólo se escribe por `datosRecargados()`.

**Verificación:**

```bash
bash $S/verificar.sh seg-claves-listas 2 'node --test tests/js/mapa-recorrido-clave.test.js tests/js/mapa-recarga.test.js tests/js/mapa-eventos-clave.test.js tests/js/mapa-coalescencia.test.js'
bash $S/verificar.sh seg-claves-listas 2 'npx vitest run resources/js/geo'
```

Esperado: `fail 0`; Vitest en verde.

**Criterios de aceptación:** con dos hitos del mismo segundo y título, la lista del recorrido tiene una fila por
evento, en el orden del servidor; `:key="evento.ts + evento.titulo"` ya no existe en la vista.

**Commit:** `fix(mapa): clave única por evento en «Qué pasó en el turno» del panel` (con el porqué en el cuerpo).

## Tarea 3: consola — claves de la bitácora, del recorrido, de «Últimas 12 horas» y de los marcadores

**Archivos:**

- Crear: `resources/js/mapa-recarga.d.ts`.
- Modificar: `resources/js/consola/pages/ReproduccionDeIncidente.tsx`,
  `resources/js/consola/components/sala/MapaDeLaSala.tsx`, `resources/js/consola/components/sala/MapaVivo.tsx`.

**Contrato:**

- `resources/js/mapa-recarga.d.ts` declara los tipos de **todo** lo que exporta `mapa-recarga.js`
  (`esRespuestaVigente`, `crearRecargaCoalescida`, `conClave`, `datosRecargados`), con una línea de cabecera que diga
  que el `.js` es la fuente y por qué existe la declaración (la consola es TypeScript sin `allowJs`). La firma que
  importa:

  ```ts
  export function conClave<T extends object>(eventos: readonly T[] | null | undefined): Array<T & { clave: string }>;
  ```

  No se cambia el comportamiento de `conClave()` ni su firma de campos (`ts`, `tipo`, `titulo`, `detalle`, `lat`,
  `lng`; los que un elemento no tenga quedan vacíos en la firma, como hoy).
- Las tres pantallas importan `conClave` desde `@/mapa-recarga.js` y usan `clave` como `key`:
  - `ReproduccionDeIncidente.tsx:150`: la lista sale de `conClave(ficha.historial)` y el `<li>` usa `key={hito.clave}`.
  - `MapaDeLaSala.tsx:560`: `conClave(recorrido.eventos)` y `key={e.clave}`; `irAlEvento(e)` sigue recibiendo el evento.
  - `MapaDeLaSala.tsx:660`: `conClave(eventosEnVivo)` y `key={e.clave}`.
  - `MapaVivo.tsx:1026`: la clave del marcador es `` `r:e:${evento.clave}` ``, con `clave` de
    `conClave(eventosHasta(recorrido.eventos, actual.ts))` (o de `conClave(recorrido.eventos)` filtrado después: da las
    mismas claves). El prefijo `r:e:` se conserva.
- Lo que `MapaDeLaSala` le pasa a `MapaVivo` en `capas.recorrido.eventos` sigue siendo la lista tal como vino.
- Ningún cambio de marcado, clases, textos ni orden. Si se memoiza, sólo con `useMemo` sobre la lista de entrada.

**Verificación:**

```bash
bash $S/verificar.sh seg-claves-listas 3 'npx vitest run resources/js/consola/pages/ReproduccionDeIncidente.claves.test.tsx resources/js/consola/pages/ReproduccionDeIncidente.test.tsx resources/js/consola/components/sala/MapaDeLaSala.claves.test.tsx resources/js/consola/components/sala/MapaDeLaSala.test.tsx resources/js/consola/components/sala/MapaVivo.claves.test.tsx resources/js/consola/components/sala/MapaVivo.test.tsx'
bash $S/verificar.sh seg-claves-listas 3 'npx tsc --noEmit'
bash $S/verificar.sh seg-claves-listas 3 "bash -c 'npm run build && bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/e2e.sh recorrido-eventos-repetidos consola-sala-recorrido mapa-en-vivo-eventos-repetidos'"
```

Esperado: Vitest con los seis archivos en verde; `tsc` sin errores; Playwright sin fallos (el `setup`, las cuatro
pruebas nuevas, las de `consola-sala-recorrido` y las dos de `mapa-en-vivo-eventos-repetidos`).

**Criterios de aceptación:** ninguna de las tres listas produce el aviso de claves repetidas de React; dos hitos del
mismo segundo y título tienen cada uno su marcador en su lugar; al avanzar la reproducción los marcadores no se
recrean; el E2E pasa en el panel y en la consola.

**Commit:** `fix(consola): clave única por evento en la bitácora, el recorrido y sus marcadores`.

## Tarea 4: widgets del panel — `wire:key` propio en «Cronología de audio» y «Todo sobre este caso»

**Archivos:** Modificar `resources/views/filament/widgets/cronologia-de-audio.blade.php`,
`resources/views/filament/widgets/todo-sobre-este-caso.blade.php`,
`app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php`.

**Contrato:**

- `cronologia-de-audio.blade.php`: el `<article>` de cada grabación lleva
  `wire:key="grabacion-{{ $grabacion['grabacion_id'] }}"` y el `<li>` de cada tramo
  `wire:key="tramo-{{ $tramo['id'] }}"` (formato exacto: lo fija el test). El atributo `class` sigue siendo el primero
  de cada etiqueta. Nada más cambia.
- `TodoSobreEsteCaso::caso()`: cada evento sale con un campo más, `clave` (cadena no vacía, sin espacios ni comillas),
  armada con la misma regla que `conClave()`: una **firma** del evento más su **número de aparición** entre los de
  igual firma, en el orden de la lista.
  - Firma: `clase`, `ts`, `titulo`, `procedimiento_id`, la URL de la foto (`foto.url`) y la del audio (`audio.url`),
    resumida con un hash corto para que la clave no repita URLs en el HTML. **No** entran `detalle` ni `autor`: el
    detalle de un procedimiento lleva su estado, que cambia, y la fila no debe recrearse por eso.
  - Forma sugerida: `'evento-del-caso-'.substr(sha1(<firma>), 0, 12).'-'.<aparición>`.
  - Único siempre, determinista, y un evento que entra al medio no cambia la clave de los demás.
- `todo-sobre-este-caso.blade.php:45`: `wire:key="{{ $evento['clave'] }}"`, con `class` como primer atributo del `<li>`
  (`TodoSobreEsteCasoEnLaFichaTest` cuenta `<li class="border-t`). Nada más cambia.
- `ArmadorDeCronologia` no se toca. PHPStan nivel 8 limpio (los eventos son `array<string, mixed>`: leer los campos
  con comprobación de tipo, sin `@phpstan-ignore`).

**Verificación:**

```bash
bash $S/verificar.sh seg-claves-listas 4 'bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/pest.sh tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/CronologiaDelCasoTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/DescargaYRetencionDeAudioTest.php'
bash $S/verificar.sh seg-claves-listas 4 './vendor/bin/pint --test app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php'
```

Esperado: Pest sin fallos; Pint sin cambios pendientes. (Si `tests/Feature/CronologiaDelCasoTest.php` no existe con
ese nombre, usar el test que cubre `ArmadorDeCronologia` y anotarlo.)

**Criterios de aceptación:** las claves de las dos listas son únicas y no dependen de la posición; el HTML de cada fila
es el mismo de antes salvo el `wire:key`.

**Commit:** `fix(panel): wire:key propio por fila en la cronología de audio y en «Todo sobre este caso»`.

## Tarea 5: CHANGELOG

**Archivos:** Modificar `CHANGELOG.md`.

En `## [Sin publicar]`, sección `### Corregido`, agregar como **primera** entrada, con líneas de hasta 120 columnas:

```markdown
- **El recorrido de un turno ya no pierde eventos cuando dos caen en el mismo segundo.** Si a un móvil le despachaban
  dos incidentes a la vez, «Qué pasó en el turno» del mapa operativo del panel quedaba en blanco, entera y sin aviso,
  y en el mapa de la consola faltaba un punto: el de un incidente aparecía en el lugar del otro. Lo mismo se corrigió
  en la bitácora de «Reproducir un incidente» (varios «Se liberó un móvil de apoyo» al cerrar con apoyos) y en
  «Últimas 12 horas». En la ficha del incidente, «Cronología de audio» y «Todo sobre este caso» ya no le cambian el
  audio a un reproductor que está sonando cuando entra un tramo o un movimiento al medio de la lista. El orden y el
  contenido de las listas no cambian. **Al desplegar:** nada. Candados: `tests/js/mapa-recorrido-clave.test.js`,
  los `*.claves.test.tsx` de la consola, `tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php` y
  `e2e/tests/recorrido-eventos-repetidos.spec.ts`.
```

**Verificación:**

```bash
bash $S/verificar.sh seg-claves-listas 5 "bash -c 'set -e; grep -c \"recorrido-eventos-repetidos.spec.ts\" CHANGELOG.md | grep -qx 1; bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/pest.sh tests/Feature/DocumentacionAlDiaTest.php'"
```

Esperado: salida 0.

**Criterios de aceptación:** la entrada está una sola vez, bajo `[Sin publicar]` → `### Corregido`, y
`DocumentacionAlDiaTest` pasa.

**Commit:** `docs(changelog): claves de lista en el recorrido, la bitácora y los widgets`.

## Verificación final

Todo con `bash $S/verificar.sh seg-claves-listas final '<comando>'`, con el árbol limpio (todo commiteado):

1. `node --test tests/js/mapa-recorrido-clave.test.js tests/js/mapa-eventos-clave.test.js tests/js/mapa-recarga.test.js tests/js/mapa-coalescencia.test.js tests/js/mapa-encuadre.test.js`
2. `npx vitest run resources/js/consola/pages resources/js/consola/components/sala resources/js/geo`
3. `npx tsc --noEmit`
4. `npm --prefix e2e run typecheck`
5. `bash -c 'npm run build && bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/e2e.sh recorrido-eventos-repetidos consola-sala-recorrido mapa-en-vivo-eventos-repetidos mapa-recursos'`
6. `bash /home/cesar/ai-worktrees/_planes/seg-claves-listas/pest.sh tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/MapaOperativoTest.php tests/Feature/DocumentacionAlDiaTest.php`
7. `bash -c '. /home/cesar/ai-worktrees/_planes/seg-claves-listas/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
8. `red-team-fuzzer .`
9. `universal-pattern-detector --with-semgrep .`

Todos con salida 0. Si un escáner marca un hallazgo alto en un archivo que este plan no toca, no se arregla acá: se
anota en `.superpowers/minimax/seg-claves-listas/bloqueo.md` con la salida literal.

La verificación en navegador (consola y mapa del panel, escritorio y 390 px, claro y oscuro) la hace el arquitecto
después de la construcción.

## Fuera de alcance

- `app/Support/Mapa/DatosDelMapa.php`, `app/Support/Caso/ArmadorDeCronologia.php`, `ArmadorDeFicha`,
  `EventoDelMapaData`, `HitoDeFichaData`, los tipos generados y cualquier otro PHP que no sea
  `TodoSobreEsteCaso.php`.
- `resources/js/mapa.js`, `CronologiaDeAudio.php`, `theme.css`, `phpunit.xml`, `tsconfig.json`, `vitest.config.ts`,
  migraciones, otros tests existentes (salvo las dos aserciones de la Tarea 1), push, PR.
- Otras claves de lista que hoy son un id real (`key={i.id}`, `key={t.id}`…): están bien.

## Tests de aceptación (contenido exacto de los archivos de la Tarea 1)

`tests/js/mapa-recorrido-clave.test.js`:

````js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { describe, it } from 'node:test';

import { datosRecargados } from '../../resources/js/mapa-recarga.js';

/*
 * La clave de cada fila de «Qué pasó en el turno» (capa «Recorrido» del mapa
 * operativo del panel).
 *
 * EL CASO QUE MOTIVA ESTO: es el mismo defecto de la lista «En vivo»
 * (`mapa-eventos-clave.test.js`), en la lista de al lado. El `x-for` usaba
 * `evento.ts + evento.titulo` como clave, y un turno al que le despachan dos
 * incidentes en el mismo segundo tiene dos «Le despacharon un incidente» con el
 * mismo `ts`: la clave se repite y Alpine deja de dibujar la lista ENTERA, sin
 * avisar en la consola. Quien revisa el turno ve la línea en el mapa y un
 * panel en blanco.
 *
 * Los eventos del turno entran por un solo camino, `datosRecargados()`: ahí se
 * les pone la clave, con la misma regla que a «En vivo» (`conClave`).
 */
const evento = (extra = {}) => ({
    ts: 1795802640,
    hora: '14:04',
    titulo: 'Le despacharon un incidente',
    detalle: '2026-000001 · Robo',
    tipo: 'incidente',
    lat: -34.0667,
    lng: -70.7264,
    ...extra,
});

const recarga = (eventos) => datosRecargados({
    patrullas: [],
    incidentes: [],
    calor: [],
    cobertura: [],
    recorrido: [],
    eventos,
    enVivo: [],
    sinUbicar: [],
});

const claves = (lista) => lista.map((e) => e.clave);

describe('la recarga del mapa escribe los eventos del turno con su clave', () => {
    it('dos despachos del mismo segundo reciben claves distintas, en el mismo orden', () => {
        const datos = recarga([evento({ detalle: '2026-000001 · Robo' }), evento({ detalle: '2026-000002 · Riña' })]);

        assert.equal(new Set(claves(datos.eventos)).size, 2);
        assert.deepEqual(datos.eventos.map((e) => e.detalle), ['2026-000001 · Robo', '2026-000002 · Riña']);
    });

    it('dos eventos idénticos en todos sus campos también reciben claves distintas', () => {
        const datos = recarga([evento(), evento(), evento()]);

        assert.equal(new Set(claves(datos.eventos)).size, 3);

        for (const clave of claves(datos.eventos)) {
            assert.equal(typeof clave, 'string');
            assert.notEqual(clave, '');
        }
    });

    it('no cambia el orden, la cantidad ni los campos de los eventos', () => {
        const entrada = [
            evento({ ts: 1795802000, titulo: 'Comenzó el turno', tipo: 'turno', detalle: 'M-03', lat: null, lng: null }),
            evento(),
            evento(),
            evento({ ts: 1795802700, titulo: 'Llegó al lugar' }),
        ];
        const copia = structuredClone(entrada);

        const datos = recarga(entrada);

        assert.deepEqual(datos.eventos.map(({ clave, ...resto }) => resto), copia);
        // Y no toca lo que recibió.
        assert.deepEqual(entrada, copia);
    });

    it('durante la reproducción las claves no cambian: el tramo ya ocurrido conserva las suyas', () => {
        // `eventosHastaAhora` filtra por `ts`: lo que queda tiene que tener las
        // mismas claves que tenía en la lista completa, o Alpine recrearía las
        // filas en cada paso de la reproducción.
        const datos = recarga([
            evento({ ts: 100, titulo: 'Comenzó el turno', tipo: 'turno', lat: null, lng: null }),
            evento({ ts: 200 }),
            evento({ ts: 200 }),
            evento({ ts: 300, titulo: 'Llegó al lugar' }),
        ]);

        const hastaElSegundo200 = datos.eventos.filter((e) => e.ts <= 200);

        assert.deepEqual(claves(hastaElSegundo200), claves(datos.eventos).slice(0, 3));
        assert.equal(new Set(claves(hastaElSegundo200)).size, 3);
    });

    it('la misma lista da las mismas claves en cada recarga', () => {
        const lista = [evento(), evento(), evento({ ts: 1795802700, titulo: 'Llegó al lugar' })];

        assert.deepEqual(claves(recarga(structuredClone(lista)).eventos), claves(recarga(structuredClone(lista)).eventos));
    });

    it('sin eventos escribe una lista vacía (la vista hace .length)', () => {
        assert.deepEqual(recarga(undefined).eventos, []);
        assert.deepEqual(recarga([]).eventos, []);
    });
});

describe('la vista usa esa clave', () => {
    const vista = readFileSync(new URL('../../resources/views/filament/pages/mapa-operativo.blade.php', import.meta.url), 'utf8');

    it('el x-for de eventosHastaAhora usa evento.clave', () => {
        const plantilla = vista.match(/<template\s+x-for="evento in eventosHastaAhora"\s+:key="([^"]+)"/);

        assert.notEqual(plantilla, null, 'no se encontró el x-for de eventosHastaAhora con su :key');
        assert.equal(plantilla[1], 'evento.clave');
    });

    it('ningún x-for de la vista vuelve a armar la clave con la hora y el título', () => {
        assert.equal(vista.includes(':key="evento.ts + evento.titulo"'), false);
    });
});
````

`resources/js/consola/pages/ReproduccionDeIncidente.claves.test.tsx`:

````tsx
import { render, screen, within } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import ReproduccionDeIncidente from './ReproduccionDeIncidente';

/*
 * La clave de cada fila de «Lo que pasó» (la bitácora en texto de «Reproducir
 * un incidente»).
 *
 * EL CASO QUE MOTIVA ESTO: la clave era `ts-titulo`, y al cerrar un caso con
 * dos o más móviles de apoyo el sistema los libera a todos en el mismo
 * segundo: la bitácora trae varios «Se liberó un móvil de apoyo» idénticos en
 * hora y título. Con la clave repetida React avisa («two children with the
 * same key») y, cuando la lista cambia, deja filas viejas en pantalla o se
 * come alguna: la alternativa en texto del recorrido deja de decir lo que pasó.
 *
 * El hito no trae id (`HitoDeFichaData`: ts, hora, titulo), así que la clave se
 * arma como en el mapa del panel: la firma del hito más su número de aparición
 * entre los de igual firma (`conClave`, `resources/js/mapa-recarga.js`).
 */
vi.mock('@inertiajs/react', () => ({
    Head: () => null,
    Link: (p: { children: unknown }) => <a>{String(p.children)}</a>,
    usePage: () => ({ url: '/consola/sala/incidentes/1/reproduccion', props: { app: { nombre: 'Seguridad' }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: ['reproducir_incidente_cerrado'] } } } }),
}));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/components/sala/MapaVivo', () => ({
    MapaVivo: ({ panel }: { panel?: ReactNode }) => <section aria-label="Mapa de patrullas e incidentes">{panel}</section>,
}));

type Hito = App.Data.Consola.Sala.HitoDeFichaData;

const ENTRO: Hito = { ts: 1_695_800_000, hora: '27/09 10:00', titulo: 'Entró el aviso' };
const SUMADO: Hito = { ts: 1_695_800_900, hora: '27/09 10:15', titulo: 'Se sumó un móvil de apoyo' };
// Los dos apoyos se liberan en el mismo segundo, al cerrar.
const LIBERADO: Hito = { ts: 1_695_801_800, hora: '27/09 10:30', titulo: 'Se liberó un móvil de apoyo' };
const RESUELTO: Hito = { ts: 1_695_801_800, hora: '27/09 10:30', titulo: 'Pasó de En sitio a Resuelto' };

function pantalla(historial: Hito[]) {
    const ficha: App.Data.Consola.Sala.Mapa.FichaDeReproduccionData = {
        folio: '2026-000123',
        tipo: 'Robo',
        estado_label: 'Resuelto',
        direccion: 'Av. Brasil 100',
        relato: '',
        historial,
    };

    return <ReproduccionDeIncidente reproduccion={{ ficha, recorrido: [], codigo: 'Sin patrulla asignada', tipo: 'auto', rastro_purgado: false, recorrido_truncado: false }} />;
}

const titulos = (): string[] => within(screen.getByLabelText('Historial del incidente', { selector: 'section' }))
    .getAllByRole('listitem')
    .map((fila) => fila.querySelector('span:nth-of-type(2)')?.textContent ?? '');

/** Los avisos de React por claves repetidas que llegaron a `console.error`. */
function avisosDeClaveRepetida(espia: { mock: { calls: unknown[][] } }): string[] {
    return espia.mock.calls.map((llamada) => llamada.map(String).join(' ')).filter((texto) => /same key/i.test(texto));
}

describe('la bitácora de «Reproducir un incidente» con hitos repetidos', () => {
    it('dos apoyos liberados en el mismo segundo salen los dos, sin claves repetidas', () => {
        const errores = vi.spyOn(console, 'error').mockImplementation(() => {});

        render(pantalla([ENTRO, LIBERADO, { ...LIBERADO }, RESUELTO]));

        expect(titulos()).toEqual(['Entró el aviso', 'Se liberó un móvil de apoyo', 'Se liberó un móvil de apoyo', 'Pasó de En sitio a Resuelto']);
        expect(avisosDeClaveRepetida(errores)).toEqual([]);
    });

    it('tres apoyos liberados juntos salen los tres', () => {
        const errores = vi.spyOn(console, 'error').mockImplementation(() => {});

        render(pantalla([ENTRO, LIBERADO, { ...LIBERADO }, { ...LIBERADO }, RESUELTO]));

        expect(titulos().filter((titulo) => titulo === 'Se liberó un móvil de apoyo')).toHaveLength(3);
        expect(avisosDeClaveRepetida(errores)).toEqual([]);
    });

    it('si la bitácora cambia, la lista queda igual a la bitácora: ni filas viejas ni filas de menos', () => {
        vi.spyOn(console, 'error').mockImplementation(() => {});

        const { rerender } = render(pantalla([ENTRO, LIBERADO, { ...LIBERADO }, RESUELTO]));

        // Entra un hito ANTES de los repetidos: con la clave repetida React
        // dejaba en pantalla una de las filas viejas (cinco hitos, seis filas).
        rerender(pantalla([ENTRO, SUMADO, LIBERADO, { ...LIBERADO }, RESUELTO]));

        expect(titulos()).toEqual([
            'Entró el aviso',
            'Se sumó un móvil de apoyo',
            'Se liberó un móvil de apoyo',
            'Se liberó un móvil de apoyo',
            'Pasó de En sitio a Resuelto',
        ]);
    });

    it('no cambia el orden ni el contenido de las filas', () => {
        render(pantalla([ENTRO, SUMADO, LIBERADO, RESUELTO]));

        const filas = within(screen.getByLabelText('Historial del incidente', { selector: 'section' })).getAllByRole('listitem');

        expect(filas.map((fila) => fila.textContent)).toEqual([
            '27/09 10:00Entró el aviso',
            '27/09 10:15Se sumó un móvil de apoyo',
            '27/09 10:30Se liberó un móvil de apoyo',
            '27/09 10:30Pasó de En sitio a Resuelto',
        ]);
    });
});
````

`resources/js/consola/components/sala/MapaDeLaSala.claves.test.tsx`:

````tsx
import { act, fireEvent, render, screen, within } from '@testing-library/react';
import type { ReactNode } from 'react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import type { CapasDelMapa } from '@/consola/components/sala/MapaVivo';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { MapaDeLaSala } from './MapaDeLaSala';

/*
 * La clave de cada fila en las dos líneas de tiempo del mapa de la sala: «Lo
 * que pasó en el turno» (capa «Recorrido») y «Últimas 12 horas» (en vivo).
 *
 * EL CASO QUE MOTIVA ESTO: la del recorrido usaba `ts-titulo` y la de en vivo
 * `ts-titulo-detalle`. A un turno le despachan dos incidentes en el mismo
 * segundo y hay dos «Le despacharon un incidente» con el mismo `ts`: la clave
 * se repite, React avisa («two children with the same key») y al cambiar la
 * lista puede dejar filas viejas o comerse alguna. El evento no trae id
 * (`EventoDelMapaData`), así que la clave es la firma más el número de
 * aparición (`conClave`, `resources/js/mapa-recarga.js`), como en el panel.
 */
const capasRecibidas: CapasDelMapa[] = [];
const respuestas: Record<string, unknown> = {};

vi.mock('./MapaVivo', () => ({
    MapaVivo: ({ capas, barra, panel }: { capas: CapasDelMapa; barra: ReactNode; panel: ReactNode }) => {
        capasRecibidas.push(capas);

        return <section aria-label="Mapa de patrullas e incidentes">{barra}{panel}</section>;
    },
}));
const { rutaFalsa } = vi.hoisted(() => ({
    rutaFalsa: (nombre: string, p?: Record<string, string | number | null>) => {
        const consulta = p ? Object.entries(p).filter(([, v]) => v !== null && v !== undefined && v !== '').map(([k, v]) => `${k}=${v}`).join('&') : '';

        return `/${nombre}${consulta ? `?${consulta}` : ''}`;
    },
}));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => true }));
vi.mock('@/consola/sala/api', () => ({
    ErrorDeSala: class extends Error {},
    pedir: async (url: string) => {
        const clave = Object.keys(respuestas).find((k) => url.startsWith(k));

        return (clave ? respuestas[clave] : {}) as unknown;
    },
}));

const sala = {
    incidentes: [],
    patrullas: [{ turno_id: 7, codigo: 'M-07', tipo: 'moto', tipo_label: 'Motocicleta', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.05, longitud: -70.71, actualizado_en: '2026-09-23T12:00:00Z', incidente_id: null, en_panico: false }],
    umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
    centro: { lat: -34.07, lng: -70.75 },
    generado_en: 'x',
    umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, atrasado_horas: 24, transiciones: {},
};

// Dos incidentes despachados al mismo turno en el mismo segundo.
const despacho = (folio: string, lat: number) => ({ ts: 150, hora: '12:00', titulo: 'Le despacharon un incidente', detalle: folio, tipo: 'incidente', lat, lng: -70.72 });

const recorrido = {
    turno_id: 7,
    codigo: 'M-07',
    tipo: 'moto',
    puntos: [
        { lat: -34.06, lng: -70.72, hora: '12:00', ts: 100 },
        { lat: -34.061, lng: -70.721, hora: '12:01', ts: 160 },
        { lat: -34.062, lng: -70.722, hora: '12:02', ts: 220 },
    ],
    eventos: [
        { ts: 90, hora: '11:59', titulo: 'Comenzó el turno', detalle: 'M-07', tipo: 'turno', lat: null, lng: null },
        despacho('2026-000001 · Robo', -34.06),
        despacho('2026-000002 · Riña', -34.07),
        { ts: 200, hora: '12:01', titulo: 'Llegó al lugar', detalle: '2026-000001 · Robo', tipo: 'incidente', lat: -34.06, lng: -70.72 },
    ],
};

async function esperar(): Promise<void> {
    await act(async () => {
        for (let vez = 0; vez < 4; vez += 1) {
            await Promise.resolve();
        }
    });
}

const grupoDeCapas = () => screen.getByLabelText('Capa del mapa', { selector: '[role="group"]' });
const botonDeCapa = (nombre: string) => within(grupoDeCapas()).getByText(nombre, { selector: 'button' });

/** Los avisos de React por claves repetidas que llegaron a `console.error`. */
function avisosDeClaveRepetida(espia: { mock: { calls: unknown[][] } }): string[] {
    return espia.mock.calls.map((llamada) => llamada.map(String).join(' ')).filter((texto) => /same key/i.test(texto));
}

beforeEach(() => {
    restablecerParaPruebas();
    capasRecibidas.length = 0;
    for (const clave of Object.keys(respuestas)) {
        delete respuestas[clave];
    }
    respuestas['/consola.sala.mapa.rastros'] = { rastros: [] };
    respuestas['/consola.sala.mapa.eventos'] = { eventos: [] };
    respuestas['/consola.sala.mapa.opciones'] = { turnos: [{ id: 7, nombre: 'M-07 · 23/09 12:00' }], tipos: [] };
    respuestas['/consola.sala.mapa.recorrido'] = recorrido;
    despachar({ tipo: 'sala/cargar', sala });
});

afterEach(() => vi.useRealTimers());

describe('«Lo que pasó en el turno» con eventos repetidos', () => {
    async function abrirElRecorrido(): Promise<HTMLElement> {
        render(<MapaDeLaSala />);
        await esperar();
        fireEvent.click(botonDeCapa('Recorrido'));
        await esperar();
        fireEvent.change(screen.getByLabelText('Turno'), { target: { value: '7' } });
        await esperar();

        return screen.getByLabelText('Lo que pasó en el turno', { selector: 'ol' });
    }

    it('dos despachos del mismo segundo salen los dos, en orden y sin claves repetidas', async () => {
        const errores = vi.spyOn(console, 'error').mockImplementation(() => {});

        const lista = await abrirElRecorrido();

        expect(within(lista).getAllByRole('listitem').map((fila) => fila.textContent)).toEqual([
            '11:59Comenzó el turnoM-07(ya ocurrió)',
            '12:00Le despacharon un incidente2026-000001 · Robo(ya ocurrió)',
            '12:00Le despacharon un incidente2026-000002 · Riña(ya ocurrió)',
            '12:01Llegó al lugar2026-000001 · Robo(ya ocurrió)',
        ]);
        expect(avisosDeClaveRepetida(errores)).toEqual([]);
    });

    it('cada fila repetida sigue llevando a SU evento: elegir la segunda salta a su instante', async () => {
        vi.spyOn(console, 'error').mockImplementation(() => {});

        const lista = await abrirElRecorrido();

        fireEvent.click(within(lista).getByText('2026-000002 · Riña').closest('button')!);

        // El evento ocurrió en ts 150: el último punto hasta ese instante es el primero.
        expect(capasRecibidas.at(-1)!.recorrido!.indice).toBe(1);
    });

    it('al mapa le llegan los eventos tal como vinieron: mismos, en el mismo orden', async () => {
        vi.spyOn(console, 'error').mockImplementation(() => {});

        await abrirElRecorrido();

        expect(capasRecibidas.at(-1)!.recorrido!.eventos.map((e) => e.detalle)).toEqual(recorrido.eventos.map((e) => e.detalle));
    });
});

describe('«Últimas 12 horas» con eventos repetidos', () => {
    it('dos eventos idénticos en hora, título y detalle salen los dos, sin claves repetidas', async () => {
        const errores = vi.spyOn(console, 'error').mockImplementation(() => {});
        const turno = { ts: 9, hora: '12:05', titulo: 'Salió un turno', detalle: 'M-03', tipo: 'turno', lat: null, lng: null };
        respuestas['/consola.sala.mapa.eventos'] = { eventos: [{ ts: 10, hora: '12:06', titulo: 'Entró un incidente', detalle: '2026-000009 · Robo', tipo: 'incidente', lat: -34.06, lng: -70.72 }, turno, { ...turno }] };

        render(<MapaDeLaSala />);
        await esperar();

        const lista = screen.getByLabelText('Eventos recientes', { selector: 'ol' });

        expect(within(lista).getAllByRole('listitem').map((fila) => fila.textContent)).toEqual([
            '12:06Entró un incidente2026-000009 · Robo',
            '12:05Salió un turnoM-03',
            '12:05Salió un turnoM-03',
        ]);
        expect(avisosDeClaveRepetida(errores)).toEqual([]);
    });
});
````

`resources/js/consola/components/sala/MapaVivo.claves.test.tsx`:

````tsx
import { render } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { avanzar, conResizeObserver, doble, movimientoReducido } from './MapaVivo.doble';
import { MapaVivo } from './MapaVivo';

/*
 * La clave del marcador de cada hito del recorrido reproducido.
 *
 * EL CASO QUE MOTIVA ESTO: la clave era `r:e:<ts>:<titulo>`. A un turno le
 * despachan dos incidentes en el mismo segundo y hay dos «Le despacharon un
 * incidente» con el mismo `ts`, cada uno en su esquina. Con la clave repetida
 * el segundo no crea su marcador: MUEVE el del primero. En el mapa queda un
 * solo punto, con el texto del primer incidente y en el lugar del segundo: el
 * mapa afirma que algo ocurrió donde no ocurrió.
 *
 * El evento no trae id (`EventoDelMapaData`), así que la clave es la firma más
 * el número de aparición (`conClave`, `resources/js/mapa-recarga.js`).
 */
conResizeObserver();

vi.mock('maplibre-gl', async () => (await import('./MapaVivo.doble')).moduloDeMapLibre());
vi.mock('maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url', () => ({ default: '/maplibre-gl-worker.js' }));
vi.mock('maplibre-gl/dist/maplibre-gl.css', () => ({}));

const sala = {
    incidentes: [],
    patrullas: [],
    umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
    centro: { lat: -34.07, lng: -70.73 },
    generado_en: 'x', atrasado_horas: 24,
    umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 },
    transiciones: {},
};

const despacho = (folio: string, lat: number, lng: number) => ({ ts: 150, hora: '12:00', titulo: 'Le despacharon un incidente', detalle: folio, tipo: 'incidente', lat, lng });

const recorrido = (eventos: Array<ReturnType<typeof despacho>>, indice: number) => ({
    puntos: [
        { lat: -34.06, lng: -70.72, hora: '12:00', ts: 100 },
        { lat: -34.061, lng: -70.721, hora: '12:01', ts: 160 },
        { lat: -34.062, lng: -70.722, hora: '12:02', ts: 220 },
    ],
    eventos,
    indice,
    codigo: 'M-07',
    tipo: 'moto',
});

/** Los marcadores de hito que están en el mapa ahora. */
const hitos = () => doble.marcadores.filter((m) => !m.quitado && m.elemento.dataset.punto === 'evento');

beforeEach(() => {
    restablecerParaPruebas();
    doble.reiniciar();
    movimientoReducido(true);
    despachar({ tipo: 'sala/cargar', sala });
});

describe('los hitos del recorrido con hora y título repetidos', () => {
    const ROBO = despacho('2026-000001 · Robo', -34.0605, -70.7205);
    const RINA = despacho('2026-000002 · Riña', -34.07, -70.73);

    it('dos despachos del mismo segundo tienen cada uno su marcador, en su lugar', async () => {
        render(<MapaVivo capas={{ capa: 'recorrido', recorrido: recorrido([ROBO, RINA], 3) }} />);
        await avanzar();

        expect(hitos().map((m) => m.elemento.title)).toEqual([
            '12:00 · Le despacharon un incidente · 2026-000001 · Robo',
            '12:00 · Le despacharon un incidente · 2026-000002 · Riña',
        ]);
        expect(hitos().map((m) => m.posiciones.at(-1))).toEqual([[-70.7205, -34.0605], [-70.73, -34.07]]);
    });

    it('dos hitos idénticos en todo (mismo incidente, mismo lugar) también son dos marcadores', async () => {
        render(<MapaVivo capas={{ capa: 'recorrido', recorrido: recorrido([ROBO, { ...ROBO }], 3) }} />);
        await avanzar();

        expect(hitos()).toHaveLength(2);
    });

    it('al avanzar la reproducción los marcadores que ya estaban no se recrean', async () => {
        const { rerender } = render(<MapaVivo capas={{ capa: 'recorrido', recorrido: recorrido([ROBO, RINA], 2) }} />);
        await avanzar();

        const antes = hitos().map((m) => m.elemento);
        expect(antes).toHaveLength(2);

        rerender(<MapaVivo capas={{ capa: 'recorrido', recorrido: recorrido([ROBO, RINA], 3) }} />);
        await avanzar();

        // Los mismos dos elementos: si la clave cambiara en cada paso, el
        // marcador se quitaría y se pondría de nuevo (parpadeo, foco perdido).
        expect(hitos().map((m) => m.elemento)).toEqual(antes);
        expect(doble.marcadores.filter((m) => m.elemento.dataset.punto === 'evento')).toHaveLength(2);
    });

    it('antes de que ocurran, no hay ninguno', async () => {
        render(<MapaVivo capas={{ capa: 'recorrido', recorrido: recorrido([ROBO, RINA], 1) }} />);
        await avanzar();

        expect(hitos()).toHaveLength(0);
    });
});
````

`tests/Feature/ClavesEstablesDeLasListasDelPanelTest.php`:

````php
<?php

declare(strict_types=1);

use App\Enums\OrigenIncidente;
use App\Filament\Resources\Incidentes\Widgets\TodoSobreEsteCaso;
use App\Filament\Widgets\CronologiaDeAudio;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * La clave (`wire:key`) de cada fila en dos listas del panel que se vuelven a
 * dibujar solas y que llevan un reproductor `<audio>` adentro.
 *
 * EL CASO QUE MOTIVA ESTO: Livewire no reemplaza el HTML, lo compara con el que
 * ya está en pantalla. Sin clave -o con la POSICIÓN como clave- empareja las
 * filas por su lugar en la lista, así que cuando entra una fila al medio (un
 * tramo que sube tarde, un movimiento anotado con hora anterior) cada fila de
 * abajo recibe el contenido de su vecina: al `<audio>` que alguien está
 * escuchando se le cambia el `src` por el de otro tramo. Con una clave propia
 * de cada fila, la fila nueva se inserta y las demás no se tocan.
 *
 *   · «Cronología de audio» se refresca con cada tramo que llega y con cada
 *     transcripción que termina (`central.audio`): no tenía ninguna clave.
 *   · «Todo sobre este caso» usaba el índice del bucle.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->travelTo(Carbon::parse('2026-11-27 14:00:00'));

    $this->supervisor = User::factory()->create(['name' => 'Supervisor Rojas']);
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->incidente = Incidente::factory()->create(['origen' => OrigenIncidente::Llamada]);
});

/**
 * Las claves de las filas de «Todo sobre este caso», en el orden en que salen,
 * cada una con el título de su evento.
 *
 * @return array<int, array{clave: string, titulo: string}>
 */
function filasDelCasoConClave(string $html): array
{
    preg_match_all('/<li\b[^>]*\bwire:key="([^"]+)"[^>]*>.*?<span class="font-semibold[^"]*">([^<]*)<\/span>/s', $html, $filas, PREG_SET_ORDER);

    return array_map(fn (array $fila): array => ['clave' => $fila[1], 'titulo' => trim(html_entity_decode($fila[2]))], $filas);
}

/** @return array<int, string> */
function clavesDeLaEtiqueta(string $html, string $etiqueta): array
{
    preg_match_all('/<'.$etiqueta.'\b[^>]*\bwire:key="([^"]+)"/', $html, $claves);

    return $claves[1];
}

function anotarMovimientoDelCaso(Incidente $incidente, string $cuando, string $descripcion): void
{
    test()->travelTo(Carbon::parse($cuando));

    activity('despacho')->performedOn($incidente)->log($descripcion);
}

describe('«Todo sobre este caso»', function () {
    beforeEach(function () {
        // Al cerrar un caso con dos móviles de apoyo, los dos se liberan en el
        // mismo segundo: dos filas idénticas en hora y título.
        anotarMovimientoDelCaso($this->incidente, '2026-11-27 14:10:00', 'apoyo_liberado');
        anotarMovimientoDelCaso($this->incidente, '2026-11-27 14:10:00', 'apoyo_liberado');
        anotarMovimientoDelCaso($this->incidente, '2026-11-27 14:20:00', 'apoyo_sumado');

        $this->seccion = fn (): string => Livewire::actingAs($this->supervisor)
            ->test(TodoSobreEsteCaso::class, ['record' => Incidente::query()->findOrFail($this->incidente->id)])
            ->assertOk()
            ->html();
    });

    it('cada fila tiene su clave y ninguna se repite, ni con dos movimientos iguales en el mismo segundo', function () {
        $filas = filasDelCasoConClave(($this->seccion)());

        expect(array_column($filas, 'titulo'))->toBe([
            'Se creó el caso',
            'Se liberó un móvil de apoyo',
            'Se liberó un móvil de apoyo',
            'Se sumó un móvil de apoyo',
        ]);

        $claves = array_column($filas, 'clave');

        expect($claves)->each->not->toBe('')
            ->and(array_unique($claves))->toHaveCount(4);
    });

    it('un evento que entra al medio no les cambia la clave a los que ya estaban', function () {
        $antes = filasDelCasoConClave(($this->seccion)());

        // Se anota tarde algo que pasó antes: cae entre la creación y los apoyos.
        anotarMovimientoDelCaso($this->incidente, '2026-11-27 14:05:00', 'cierre_sin_tipificar');

        $despues = filasDelCasoConClave(($this->seccion)());

        expect(array_column($despues, 'titulo'))->toBe([
            'Se creó el caso',
            'Cierre sin tipificar',
            'Se liberó un móvil de apoyo',
            'Se liberó un móvil de apoyo',
            'Se sumó un móvil de apoyo',
        ]);

        // Con el índice como clave, las tres filas de abajo quedaban con la
        // clave de su vecina y Livewire les cambiaba el contenido en su lugar.
        $sinElNuevo = array_values(array_filter($despues, fn (array $fila): bool => $fila['titulo'] !== 'Cierre sin tipificar'));

        expect(array_column($sinElNuevo, 'clave'))->toBe(array_column($antes, 'clave'))
            ->and(array_unique(array_column($despues, 'clave')))->toHaveCount(5);
    });

    it('la misma lista da las mismas claves cada vez que se dibuja', function () {
        expect(array_column(filasDelCasoConClave(($this->seccion)()), 'clave'))
            ->toBe(array_column(filasDelCasoConClave(($this->seccion)()), 'clave'));
    });

    it('sigue siendo una fila por evento, con el mismo contenido', function () {
        $html = ($this->seccion)();

        expect(substr_count($html, '<li class="border-t'))->toBe(4)
            ->and($html)->toContain('aria-label="Línea de tiempo del caso"')
            ->and($html)->toContain('27-11-2026 14:10')
            ->and($html)->toContain('27-11-2026 14:20');
    });
});

describe('«Cronología de audio»', function () {
    beforeEach(function () {
        $this->grabador = User::factory()->create(['name' => 'Patrullero Pérez']);

        $this->nuevoTramo = fn (string $grabacion, int $orden, string $hora): AudioDeTerreno => AudioDeTerreno::factory()->create([
            'incidente_id' => $this->incidente->id,
            'grabado_por_user_id' => $this->grabador->id,
            'grabacion_id' => $grabacion,
            'orden' => $orden,
            'capturado_en' => Carbon::parse("2026-11-27 {$hora}"),
            'recibido_en' => Carbon::parse("2026-11-27 {$hora}"),
        ]);

        $this->tramos = [
            ($this->nuevoTramo)('01J8Q2Z3K4M5N6P7R8S9T0V1A1', 1, '13:30:00'),
            ($this->nuevoTramo)('01J8Q2Z3K4M5N6P7R8S9T0V1A1', 2, '13:31:00'),
            ($this->nuevoTramo)('01J8Q2Z3K4M5N6P7R8S9T0V1B2', 1, '13:40:00'),
            ($this->nuevoTramo)('01J8Q2Z3K4M5N6P7R8S9T0V1B2', 2, '13:41:00'),
        ];

        $this->cronologia = fn (): string => Livewire::actingAs($this->supervisor)
            ->test(CronologiaDeAudio::class, ['record' => $this->incidente])
            ->assertOk()
            ->html();
    });

    it('cada grabación y cada tramo llevan una clave hecha con su id', function () {
        $html = ($this->cronologia)();

        expect(clavesDeLaEtiqueta($html, 'article'))->toBe([
            'grabacion-01J8Q2Z3K4M5N6P7R8S9T0V1A1',
            'grabacion-01J8Q2Z3K4M5N6P7R8S9T0V1B2',
        ])->and(clavesDeLaEtiqueta($html, 'li'))->toBe(array_map(fn (AudioDeTerreno $tramo): string => "tramo-{$tramo->id}", $this->tramos));

        // Los cuatro reproductores siguen ahí, uno por tramo.
        expect(substr_count($html, '<audio'))->toBe(4);
    });

    it('un tramo que sube tarde y cae al medio no les cambia la clave a los demás', function () {
        $antes = clavesDeLaEtiqueta(($this->cronologia)(), 'li');

        // El tercer tramo de la PRIMERA grabación llega después que la segunda entera.
        $tardio = ($this->nuevoTramo)('01J8Q2Z3K4M5N6P7R8S9T0V1A1', 3, '13:32:00');

        $despues = clavesDeLaEtiqueta(($this->cronologia)(), 'li');

        expect($despues)->toHaveCount(5)
            ->and($despues[2])->toBe("tramo-{$tardio->id}")
            ->and(array_values(array_diff($despues, ["tramo-{$tardio->id}"])))->toBe($antes);
    });
});
````

`e2e/tests/recorrido-eventos-repetidos.spec.ts`:

````ts
import { expect, test } from '@playwright/test';

import { conMapasDelPanel } from './mapasDelPanel';
import { borrarIncidentesDePrueba } from './sala-datos';
import { conTeselasSimuladas } from './teselasDeTerceros';
import { enLaAplicacion } from './tinker';

// El mapa carga teselas de un tercero: se simulan (ver teselasDeTerceros.ts).
conTeselasSimuladas();

// /admin/mapa vive oculta tras `mapas-del-panel` (2026-10-02).
conMapasDelPanel();

/**
 * Un turno con dos hitos de la misma hora y el mismo título, en la capa
 * «Recorrido» del panel (`/admin/mapa`) y de la consola (`/consola/sala`).
 *
 * EL CASO QUE MOTIVA ESTO: a un móvil le despachan dos incidentes en el mismo
 * segundo y el turno tiene dos «Le despacharon un incidente» con el mismo
 * `ts` (y acá, además, dos «Resolvió el incidente»). Las dos pantallas armaban
 * la clave de cada fila con la hora y el título:
 *
 *   · en el panel (Alpine), la clave repetida deja «Qué pasó en el turno» en
 *     blanco, entera y sin ningún aviso;
 *   · en la consola (React), el segundo hito no crea su marcador en el mapa:
 *     mueve el del primero. Queda un punto de menos, con el texto de un
 *     incidente en el lugar del otro.
 *
 * Los datos nacen acá con tinker y se borran al final: un móvil inactivo y un
 * turno ya cerrado (no aparece en la sala en vivo).
 */
const PREFIJO = '[e2e:recorrido-clave]';
const CODIGO = `E2R-${Date.now() % 100_000}`;

let turnoId = 0;
let folios: string[] = [];

type Evento = { titulo: string; detalle: string; lat: number | null };

/** Los eventos del turno tal como los arma el servidor para el panel, en su orden. */
function eventosDelServidor(): Evento[] {
  const salida = enLaAplicacion(
    `echo "@@JSON@@" . json_encode(app(\\App\\Support\\Mapa\\DatosDelMapa::class)->eventosDelTurno(${turnoId}));`,
  );

  return JSON.parse(salida.split('@@JSON@@')[1] ?? '[]') as Evento[];
}

test.beforeAll(() => {
  // `$b` se calcula UNA vez: los dos despachos comparten el segundo exacto, y los dos cierres también.
  const salida = enLaAplicacion(
    '$b = now()->subHours(3)->startOfMinute();' +
      ` $v = \\App\\Models\\Vehiculo::factory()->create(["codigo" => "${CODIGO}", "tipo" => \\App\\Enums\\TipoVehiculo::Auto, "activo" => false]);` +
      ' $t = \\App\\Models\\Turno::factory()->create(["iniciado_en" => $b->copy(), "finalizado_en" => $b->copy()->addHours(2), "estado" => \\App\\Enums\\EstadoTurno::Cerrado]);' +
      ' \\App\\Models\\TurnoVehiculo::factory()->create(["turno_id" => $t->id, "vehiculo_id" => $v->id, "desde" => $b->copy(), "hasta" => $b->copy()->addHours(2)]);' +
      ' for ($n = 0; $n < 12; $n++) { $v->registrarPosicion(-34.0667 - $n * 0.0004, -70.7264 + $n * 0.0004, $t, $b->copy()->addMinutes(5 + $n * 3)); }' +
      ' foreach ([1, 2] as $n) {' +
      ` $i = \\App\\Models\\Incidente::factory()->delCatalogo()->create(["estado" => "resuelto", "descripcion" => "${PREFIJO} despacho repetido " . $n, "latitud" => -34.0667 - $n * 0.002, "longitud" => -70.7264 + $n * 0.002, "turno_id" => $t->id, "created_at" => $b->copy()->addMinutes(8), "asignado_en" => $b->copy()->addMinutes(10), "en_sitio_en" => $b->copy()->addMinutes(14 + $n), "resuelto_en" => $b->copy()->addMinutes(30)]);` +
      ' echo "FOLIO=" . $i->folio . "\\n"; }' +
      ' echo "TURNO=" . $t->id . "\\n";',
  );

  turnoId = Number(salida.match(/TURNO=(\d+)/)?.[1] ?? Number.NaN);
  folios = [...salida.matchAll(/FOLIO=(\S+)/g)].map((m) => m[1]!);

  if (!Number.isInteger(turnoId) || folios.length !== 2) {
    throw new Error('No se pudo sembrar el turno con dos despachos del mismo segundo: ' + salida.slice(0, 300));
  }
});

test.afterAll(() => {
  borrarIncidentesDePrueba(PREFIJO);
  enLaAplicacion(
    `try { \\App\\Models\\Incidente::withTrashed()->where("descripcion", "like", "${PREFIJO} %")->get()->each->forceDelete(); } catch (\\Throwable $e) {}` +
      ` $v = \\App\\Models\\Vehiculo::where("codigo", "${CODIGO}")->first(); if ($v) {` +
      ' $turnos = \\App\\Models\\TurnoVehiculo::where("vehiculo_id", $v->id)->pluck("turno_id")->all();' +
      ' \\App\\Models\\PosicionVehiculo::where("vehiculo_id", $v->id)->delete();' +
      ' \\App\\Models\\TurnoVehiculo::where("vehiculo_id", $v->id)->delete();' +
      ' foreach ($turnos as $t) { if (! \\App\\Models\\Incidente::withTrashed()->where("turno_id", $t)->exists()) { try { \\App\\Models\\Turno::whereKey($t)->delete(); } catch (\\Throwable $e) {} } }' +
      ' try { $v->delete(); } catch (\\Throwable $e) {} }',
  );
});

test('la siembra es el caso: el turno tiene dos pares de hitos con la misma hora y el mismo título', () => {
  const eventos = eventosDelServidor();

  expect(eventos.filter((e) => e.titulo === 'Le despacharon un incidente')).toHaveLength(2);
  expect(eventos.filter((e) => e.titulo === 'Resolvió el incidente')).toHaveLength(2);
  expect(eventos).toHaveLength(7);
});

test('panel: «Qué pasó en el turno» dibuja todos los eventos, también los dos del mismo segundo', async ({ page }) => {
  const esperados = eventosDelServidor();

  await page.goto('/admin/mapa');
  await expect(page.getByRole('heading', { name: 'Mapa operativo' })).toBeVisible();

  await page.getByRole('button', { name: 'Recorrido', exact: true }).click();
  await expect(page.getByRole('heading', { name: 'Qué pasó en el turno', exact: true })).toBeVisible();

  const turno = page.getByRole('combobox', { name: 'Turno' });
  await expect(turno.locator(`option[value="${turnoId}"]`)).toHaveCount(1);
  await turno.selectOption(String(turnoId));

  const titulos = page.locator('[x-text="evento.titulo"]');
  const detalles = page.locator('[x-text="evento.detalle"]');

  // Cada despacho tiene su fila, con su folio en el detalle.
  for (const folio of folios) {
    await expect(detalles.filter({ hasText: folio }), `faltan las filas del incidente ${folio}`).toHaveCount(3);
  }

  // La lista entera, en el orden del servidor: ni una fila de menos ni una de más.
  await expect(titulos).toHaveCount(esperados.length);
  // `allTextContents` y no `allInnerTexts`: no depende de lo que el navegador pinte.
  expect(await titulos.allTextContents()).toEqual(esperados.map((e) => e.titulo));
  expect(await detalles.allTextContents()).toEqual(esperados.map((e) => e.detalle));

  // El mapa se recarga solo (Echo, filtros) y reescribe la lista: sigue completa después.
  await page.waitForTimeout(3000);
  await expect(titulos).toHaveCount(esperados.length);
});

test('consola: el recorrido lista los dos despachos y el mapa pone un marcador por cada hito', async ({ page }) => {
  const conLugar = eventosDelServidor().filter((e) => e.lat !== null);

  await page.goto('/consola/sala');
  await page.getByRole('group', { name: 'Capa del mapa' }).getByRole('button', { name: 'Recorrido', exact: true }).click();

  const turno = page.getByRole('combobox', { name: 'Turno' });
  await expect(turno.locator(`option[value="${turnoId}"]`)).toHaveCount(1);
  await turno.selectOption(String(turnoId));
  await expect(page.getByRole('slider', { name: 'Instante del recorrido' })).toBeVisible();

  const filas = page.getByRole('list', { name: 'Lo que pasó en el turno' }).getByRole('listitem');

  await expect(filas).toHaveCount(7);
  await expect(filas.filter({ hasText: 'Le despacharon un incidente' })).toHaveCount(2);
  for (const folio of folios) {
    await expect(filas.filter({ hasText: 'Le despacharon un incidente' }).filter({ hasText: folio })).toHaveCount(1);
  }

  // Al elegir el turno se muestra completo: todos los hitos con lugar ya ocurrieron.
  const hitos = page.locator('[data-punto="evento"]');

  await expect(hitos).toHaveCount(conLugar.length);
  for (const folio of folios) {
    await expect(page.locator(`[data-punto="evento"][title*="Le despacharon un incidente"][title*="${folio}"]`), `falta el marcador del despacho de ${folio}`).toHaveCount(1);
  }
});
````

PLAN_LISTO
