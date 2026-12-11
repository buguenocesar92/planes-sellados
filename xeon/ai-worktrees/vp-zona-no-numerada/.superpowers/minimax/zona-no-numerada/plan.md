# zona-no-numerada — en «MOLINO – Zona no numerada» se puede vender 22 y 24 a la misma persona

Repo venta-puestos. Worktree ~/ai-worktrees/vp-zona-no-numerada, rama bugfix/claude-zona-no-numerada-20261207 (desde graneros/develop). Es urgente: la feria está en curso. Pedido de César.

## Diagnóstico

- app/src/lib/topePuestos.js:84-111 (`evaluarPuestosPorInscrito`) y su copia byte a byte app/functions/compartido/topePuestos.js: cuando `sectorTieneParidad` es false, `saltoMaximo = 1`. En la zona no numerada (paridad "todos", app/src/lib/matrizOficialNov2026.js:35) los números 22 y 24 se rechazan como «no consecutivos», y en una zona sin numeración real la contigüidad no tiene sentido.
- La detección de la zona vive solo en matrizOficialNov2026.js:15 (`ZONAS_MATRIZ_OFICIAL.MOLINO_NO_NUMERADA`, nombres ya normalizados con `normalizarNombreSector` de sectores.js:10). matrizOficialNov2026.js no está en functions/compartido; sectores.js sí (verificarlo; si no estuviera, crear la función en un módulo que sí esté copiado en compartido).

## Tarea 1 — función común y omisión del chequeo de consecutivos

1. En app/src/lib/sectores.js:
   - Exportar `NOMBRES_ZONA_NO_NUMERADA`, un `Object.freeze` con la misma lista que hoy está en matrizOficialNov2026.js:15.
   - Exportar `esZonaNoNumerada(sector)`, que devuelve `NOMBRES_ZONA_NO_NUMERADA.includes(normalizarNombreSector(sector))`. Con algo que no sea string, devuelve false.
   - Copiar el archivo byte a byte a app/functions/compartido/sectores.js.
2. En matrizOficialNov2026.js, `MOLINO_NO_NUMERADA: NOMBRES_ZONA_NO_NUMERADA`, importado de ./sectores.js. Así hay una sola fuente.
3. En topePuestos.js (las dos copias, byte a byte), dentro de `evaluarPuestosPorInscrito`:
   - Después del chequeo de mismo sector y de `lista.length < 2`: `if (esZonaNoNumerada(sector)) return { permitido: true, mensaje: "" };`.
   - Antes de la línea que hoy es :94, mover `const sector = lista[0].sector;`.
   - El tope por persona y el mismo sector se mantienen sin cambios, porque van antes.
4. Correr el test existente compartidoFunciones.test.js: exige copias idénticas por sha256. Si tiene una lista de archivos que hay que actualizar, actualizarla.

Tests de aceptación: archivo nuevo app/tests/unit/zonaNoNumerada.test.js, importando `evaluarPuestosPorInscrito` de src/lib/topePuestos.js y también de functions/compartido/topePuestos.js, con `describe.each` sobre las dos copias. Feria de prueba con `maxPuestosPorInscrito` según el helper real: leer maxPuestosPorInscrito en el código y usar una feria con tope 3, o el mínimo que permita 2 y 3 puestos.
1. `sector: "MOLINO – Zona no numerada"`, números 22 y 24 → `permitido: true`.
2. Lo mismo con «Zona no numerada» y con «molino - zona no numerada» (variantes de la lista) → `permitido: true`.
3. Un sector numerado sin paridad (por ejemplo «Tranque» o «Estacionamientos», con una feria donde `sectorTieneParidad` dé false), números 22 y 24 → `permitido: false`, y el mensaje contiene «no son consecutivos».
4. Zona no numerada, actuales [22, 24] y nuevo [30] con tope 2 → `permitido: false` por el tope (el mensaje del tope de siempre).
5. Puestos de zona no numerada mezclados con uno de «Tranque» → `permitido: false` («mismo sector»).
6. `esZonaNoNumerada`: true para las 3 variantes y para mayúsculas o tildes; false para «Sector Molino», «Molino», "" y `undefined`.
Rojo antes del cambio: los tests 1 y 2 tienen que fallar.

Verificación: `npm --prefix app exec -- vitest run tests/unit/zonaNoNumerada.test.js tests/unit/topePuestos.test.js tests/unit/consecutivosPorNumeroOLado.test.js tests/unit/compartidoFunciones.test.js tests/unit/maxPuestosPorInscrito.test.js`

## Verificación final

- `npm --prefix app run test:unit` y `npm --prefix app/functions run test:unit`, en verde.
- `git diff --stat graneros/develop..HEAD` toca solo sectores.js (las 2 copias), topePuestos.js (las 2 copias), matrizOficialNov2026.js y los tests. Nada en firestore.rules, firebase.json, functions/src/index.js ni .github.

## Fuera de alcance

Cambios de precio, de la matriz o de las reglas de Firestore. Sin push, sin PR y sin merge.

PLAN_LISTO
