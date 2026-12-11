# Reporte · portal-seo-sin-historial

Plan: `plan.md` (tarea 1, única tarea del plan). Commit: `304d4c2`
«test(sitio): los tests de la portada dejan de depender del historial de git».

## Qué quedó implementado

1. `tests/fixtures/portada-original.json`: línea base fija y versionada, generada una sola vez con la
   historia completa desde el `dist/index.html` del commit raíz `aa16c39` (script de un solo uso:
   `generar-fixture.cjs`, en este directorio, no commiteado).
2. `scripts/test-unified.cjs`: sin `git`; recorre `fixture.secciones`, exige los `id` de
   `fixture.scripts.porId` y contrasta los sha256 de `fixture.scripts.sha256` contra el `textContent` de
   los `<script>` de la portada actual.
3. `scripts/test-portada-proximamente.cjs`: sin `BASE` ni `execFileSync`; la aserción queda
   `assert.deepEqual(errores,[],'errores al cargar la portada')`.
4. `scripts/test-sin-historial.cjs`: guardia nueva, agregada al final del script `test` de `package.json`.
5. `scripts/test-clon-superficial.sh`: clona el HEAD con `--depth 1`, enlaza `node_modules` y corre
   `npm test` en el clon; documentado en el README.

## Verificaciones

Todas las del plan quedaron en `verificacion.txt` con su código de salida real. La única
incidencia fue de entorno: la primera corrida de la verificación final `npm test` quedó esperando
cupo en `carga-segura` y el harness la cortó a los ~8 minutos, dejando en `verificacion.txt` un bloque
`inicio` sin su `fin` correspondiente (el comando en sí nunca llegó a ejecutarse). Se relanzó y
terminó en verde (`exit=0`), con el bloque completo y su `fin` registrado; el bloque huérfano del
primer intento no se editó a mano.

## Lo que no se tocó

El `fetch-depth` del workflow, el contenido de la portada, los tests que leen el árbol de trabajo
(`git ls-files`, `git grep`), Ordenia y el carril de exposición interna quedan fuera de alcance según
el plan. `dist/` y `public/` no tienen deriva.

## Nota

La verificación del clon superficial se ejecutó después del commit: `git clone --depth 1` solo ve el
contenido commiteado, que es exactamente lo que hace el CI. Ese orden es el que reproduce el fallo
del run 46784567644.
