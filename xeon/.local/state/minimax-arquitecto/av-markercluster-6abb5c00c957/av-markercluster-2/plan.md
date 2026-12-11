# av-markercluster-2: migrar el mapa a leaflet.markercluster 2.0 (PR #190)

## Diagnóstico
Dependabot #190 sube `leaflet.markercluster` 1.5.3 → 2.0.0 (`package.json:20`, lock). La 2.0 rompe el mapa de
`/requerimientos/mapa` tal como está (notas de versión, «Breaking changes»):
- «The package entry is now an ES module that exports MarkerClusterGroup and MarkerCluster, and no longer sets
  L.MarkerClusterGroup, L.markerClusterGroup or other globals. Use new MarkerClusterGroup(options)».
  `resources/js/mapa-requerimientos.js:31-38` (`cargarClusters`) hace `window.L = L` e
  `import('leaflet.markercluster')` esperando que el plugin se cuelgue del global, y la línea 224 usa
  `L.markerClusterGroup({...})`: con la 2.0 eso es `undefined is not a function`.
- «Remove MarkerCluster.css … drop its import (keep MarkerCluster.Default.css)». `mapa-requerimientos.js:6` importa
  `leaflet.markercluster/dist/MarkerCluster.css`, que ya no existe: el build de Vite falla.
- No se usan `__parent`, `_spiderLeg` ni `.leaflet-cluster-anim` (grep en develop): nada más que migrar.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: cambio de forma de importar una dependencia.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/av-markercluster`, rama `feature/dev-2a-markercluster-2` (ya trae el bump de
  dependabot). `node_modules` ya instalado por el arquitecto.
- Solo se modifican `resources/js/mapa-requerimientos.js` y el test nuevo `tests/js/mapa-clusters.test.mjs`.
  Prohibido: Docker, `CARGA_MAX*`, `npm install/ci/update`, `package*.json`, push, `verificacion.txt`, el plan.
  No leer `.env`.
- Mantener el import dinámico en su propio chunk (el comentario de `cargarClusters` explica por qué no un import
  estático con top-level await); conservar la memorización de la promesa; actualizar ese comentario (ya no es «un
  plugin de los de antes»). No tocar las opciones que hoy se pasan al grupo.
- Commits en español con el porqué, sin atribución a una IA:
  `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`.

## Tarea 1: test y migración
Test nuevo `tests/js/mapa-clusters.test.mjs` (escríbelo primero, tal cual):
```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {readFileSync} from 'node:fs';

const fuente = readFileSync('resources/js/mapa-requerimientos.js', 'utf8');

test('no importa MarkerCluster.css, que no existe en markercluster 2', () => {
    assert.doesNotMatch(fuente, /leaflet\.markercluster\/dist\/MarkerCluster\.css/);
    assert.match(fuente, /leaflet\.markercluster\/dist\/MarkerCluster\.Default\.css/);
});

test('usa la clase exportada MarkerClusterGroup y no el global de la 1.x', () => {
    assert.match(fuente, /MarkerClusterGroup/);
    assert.match(fuente, /new\s+MarkerClusterGroup\s*\(/);
    assert.doesNotMatch(fuente, /L\.markerClusterGroup\s*\(/);
    assert.doesNotMatch(fuente, /window\.L\s*=/);
});

test('el paquete instalado exporta MarkerClusterGroup', () => {
    const pkg = JSON.parse(readFileSync('node_modules/leaflet.markercluster/package.json', 'utf8'));
    assert.match(pkg.version, /^2\./);
});
```
Migración en `resources/js/mapa-requerimientos.js`:
- Quitar el import de `MarkerCluster.css` (dejar `MarkerCluster.Default.css`).
- `cargarClusters()` devuelve una promesa memorizada de la clase:
  `import('leaflet.markercluster').then((modulo) => modulo.MarkerClusterGroup)`, sin `window.L = L`.
- Quien hoy hace `await cargarClusters()` y luego `L.markerClusterGroup({...})` pasa a
  `const MarkerClusterGroup = await cargarClusters();` y `new MarkerClusterGroup({...mismas opciones})`.

Verificación, primero `--rojo` (antes de migrar: el test cae y el build falla) y después verde, mismo comando:
`bash $S/verificar.sh av-markercluster-2 1 [--rojo] '~/bin/carga-segura av-markercluster -- bash -c "node --test tests/js/*.test.mjs && npx vite build"'`

## Verificación final (arquitecto)
Escáneres con salida 0; prueba en navegador del mapa (clusters visibles al alejar, se abren al hacer clic, foco por
teclado); push y `ci-github.sh --intervalo 120`.

## Fuera de alcance
Leaflet 2.0, otras dependencias, opciones nuevas del plugin (`animationDuration`).

## Crítica
ARQ_CRITICA_PLAN=0: migración acotada con las notas oficiales de la versión citadas literalmente; DeepSeek vetado
en muni.

PLAN_LISTO
