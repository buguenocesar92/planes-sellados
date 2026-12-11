**Ronda 4: el único ítem pedido en la ronda anterior sigue sin corregirse.** `diff-incremental.patch` está vacío, y eso es lo esperado: esa corrección no requería código ni commits. Lo que faltaba era la evidencia, y esa no cambió.

1. [REPETIDO] `verificacion.txt:1647-1668` (rojo de la Tarea 5). La salida sigue siendo `ERR_MODULE_NOT_FOUND` de `instrumentation.ts`. El plan exige que el rojo falle con `does not provide an export named 'afterCallbacks'`, y esa cadena no aparece en lo que revisé. El archivo termina en el verde de la Tarea 5 (líneas 5311 y anteriores, con `# pass 3` y build en 0). Entre ese verde y el rojo antiguo no encontré ningún rojo repetido, aunque no pude buscar en todo el archivo (5312 líneas), así que no descarto uno en un tramo que no leí.

   **Corrección exacta**, sin commits ni cambios en otros archivos. Desde la raíz del worktree:
   1. `git show 2c64bab:tests/integration/_next-server-stub.mjs > tests/integration/_next-server-stub.mjs`
   2. `bash $S/verificar.sh fix-pos-sync-odoo 5 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/integration/sync-pendiente.test.mjs'`. La salida debe contener `does not provide an export named 'afterCallbacks'` y terminar con código distinto de 0.
   3. `git checkout -- tests/integration/_next-server-stub.mjs`
   4. Repetir el verde de la Tarea 5 con el comando del plan, para que `verificacion.txt` termine en verde.

   Verifica que `git status` quede sin cambios en `tests/integration/_next-server-stub.mjs` antes de pasar a `revisar`.

El resto no cambió desde la ronda 3, donde ya lo revisé y lo di por cumplido. No encontré ningún problema nuevo de seguridad ni de alcance.

VEREDICTO: CAMBIOS
