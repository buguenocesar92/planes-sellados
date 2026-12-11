1. [REPETIDO] `verificacion.txt:1647-1668` (rojo de la Tarea 5). La salida sigue siendo `ERR_MODULE_NOT_FOUND` de `instrumentation.ts`, y no aparece `does not provide an export named 'afterCallbacks'`, que es lo que exige el plan. `diff-incremental.patch` está vacío y `verificacion.txt` termina igual que en la ronda 4 (línea 5311, verde de la Tarea 5 con build en 0). No tengo Grep ni Bash en esta sesión. Por eso solo leí los tramos 1640-1684 y 5240-5311. En ellos no hay ningún rojo repetido; el resto del archivo no lo recorrí.

   **Corrección exacta.** No hay que tocar código ni hacer commits. Desde la raíz del worktree:
   1. `git show 2c64bab:tests/integration/_next-server-stub.mjs > tests/integration/_next-server-stub.mjs`
   2. `bash $S/verificar.sh fix-pos-sync-odoo 5 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/integration/sync-pendiente.test.mjs'`. La salida debe contener `does not provide an export named 'afterCallbacks'` y terminar con código distinto de 0.
   3. `git checkout -- tests/integration/_next-server-stub.mjs`
   4. Repetir el verde de la Tarea 5 con el comando del plan, para que `verificacion.txt` termine en verde.

   Antes de pasar a `revisar`, comprueba que `git status` no muestre cambios en `tests/integration/_next-server-stub.mjs`.

Lo demás ya estaba cumplido desde la ronda 3 y el incremental no cambió nada. No veo problemas nuevos de seguridad ni de alcance.

VEREDICTO: CAMBIOS
