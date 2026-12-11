**Revisión ronda 2: contenido-endurecimiento**

El ítem de la ronda 1 (`npx tsc --noEmit` en rojo) está corregido: la última ejecución registrada sale con 0 y el rojo previo mostraba los dos TS2345 que el diff arregla en `markdown.ts`. Las tareas 1 a 4 cumplen sus tests de aceptación (3, 7, 66 en `tests/contenido`, 20; suite completa 89), y los conteos de `verificacion.txt` cuadran con los tests del diff. Queda un criterio de aceptación sin cumplir.

1. **`src/lib/contenido/verificar.ts:104` (aflora por `src/lib/contenido/index.ts:106`): el mensaje de error sigue incluyendo el valor de `CONTENIDO_DIR`.**
   - **Qué está mal:** la Tarea 4 exige que el mensaje de `index.ts` ya no incluya ese valor. Se quitó `${dir}` del prefijo, pero `index.ts:106` concatena `(e as Error).message`, y el mensaje de `sin_manifiesto` es `faltan manifiesto.json o manifiesto.sig en ${citar(base)}`, con `base = resolve(dir)`. En el fallo más habitual (directorio mal configurado o vacío) la ruta sigue saliendo en el log del build, y ningún test lo cubre.
   - **Corrección en `verificar.ts:104`:** dejar el mensaje sin ruta: `'faltan manifiesto.json o manifiesto.sig en el directorio de la instantánea'`.
   - **Corrección en `index.ts:51`:** `leerClavePublica` lanza un `ErrorDeInstantanea` con `${ruta}` cruda. La Tarea 2 pide que toda ruta en esos mensajes vaya con `JSON.stringify` y recortada a 200; usar `JSON.stringify(ruta.slice(0, 200))` o quitar la ruta.
   - **Test nuevo (sin tocar los existentes), por ejemplo en `tests/contenido/endurecimiento-verificar.test.ts`:** crear una instantánea, borrar `manifiesto.sig`, capturar el error de `verificarInstantanea(dir, publica)` y afirmar `codigo === 'sin_manifiesto'` y `expect(message).not.toContain(dir)`. Registrar rojo y verde con `verificar.sh`, y repetir `npx vitest run` y `npx tsc --noEmit`.

**Observaciones que no bloquean**

- **Dependencia nueva:** `typescript` y el script `typecheck` contradicen «no añadir dependencias» del plan sellado. Los acepto solo porque `decision-arquitecto.md` (commit e869d6e) los autoriza; no puedo comprobar quién escribió ese archivo.
- **`CONTENIDO_EXIGIR` con `CONTENIDO_DIR` definido:** `index.ts:112` solo evalúa `debeExigir` cuando no hay `CONTENIDO_DIR`, así que un valor desconocido no aborta en ese caso. No es fallo abierto, porque con directorio no hay respaldo local, pero README y `.env.example` dicen «cualquier otro valor aborta el build». Conviene evaluar `debeExigir` al inicio de `getCases` o precisar la documentación.
- **`MAX_ENTRADAS`:** `verificar.ts` aplica el tope después de que `readdir` recursivo enumeró todo, y no tiene test. Cumple la letra del plan, pero no limita el costo de enumerar.
- **`npx astro check`:** el `exit=0` registrado no chequeó nada (quedó en el prompt de instalación). El constructor lo reporta y la decisión del arquitecto lo deja fuera; no cuenta como evidencia.
- **Paso 4 de la verificación final:** el build con instantánea de demostración y `CONTENIDO_EXIGIR=true` no se repitió tras el commit 74080a4. El cambio posterior es solo `String(...)` en `markdown.ts`, con suite y build local en verde, así que el riesgo es bajo.
- **Tests «tal cual»:** `jsonld.test.ts` y `endurecimiento-instantanea.test.ts` usan escapes `\u2028`/`\u2029` en lugar de los literales del plan. Son equivalentes y está justificado en el reporte, porque los literales rompían el parseo.
- **Seguridad y alcance:** no hay secretos en el diff, ni cambios en `.github/workflows/`, ni tests existentes modificados fuera de `tests/contenido/ayuda.ts`.

VEREDICTO: CAMBIOS
