Revisé los 5 commits contra el plan sellado y comparé `verificacion.txt` con la salida esperada en cada tarea. El código cumple el plan. Hay un solo cambio pedido, y es de evidencia, no de código.

**Contraste por tarea**
- **Tarea 1:** el rojo falla porque falta `lib/rut.ts` y el verde da `# pass 7`. `validateRut` vive solo en `lib/rut.ts`, con el cuerpo igual al original, y `partners.ts` la reexporta. `lib/pos.ts:197` valida el RUT al guardar el cliente. El script de diagnóstico no imprime RUTs.
- **Tarea 2:** el rojo da `# fail 7` y el verde `# pass 10`. Solo cambió la primera regla de `safeLog`, en `lib/odoo/sync.ts:67`.
- **Tarea 3:** el rojo da `# fail 5` y el verde `# pass 6`. En `client.ts` solo cambian el número de intentos para `create` y el error final, más un salto de línea al final del archivo. `sales.ts`, `payments.ts`, `stock.ts` y `partners.ts` no cambian su lógica.
- **Tarea 4:** el rojo falla porque falta `lib/odoo/sweep.ts` y el verde da `# pass 11`. Todos los bucles tienen tope: 5 reintentos de CAS, lotes de 5, 8 intentos y un solo lazo por proceso. `sweep.ts` no importa `db/` ni `next/`.
- **Tarea 5:** el verde da `# pass 3`, `route.test.mjs` sigue en `# pass 8` y el build termina en 0 con la traza `Instrumentation`. Desaparece `version + 2`, no hay rutas nuevas bajo `app/api/` y `middleware.ts` no cambia.
- **Verificación final:** suite, eslint, build, `red-team-fuzzer` y `universal-pattern-detector` salen 0. Los dos escáneres no reportan hallazgos altos ni medios.
- **Seguridad:** no se abre ningún endpoint y la URL de Odoo sigue saliendo solo del entorno, así que no hay SSRF ni IDOR. `lastError` pasa por `safeLog` y se corta a 200 caracteres. Ningún mensaje del barrido lleva RUT, correo ni nombre, y no hay secretos en el código.
- **Alcance:** no se tocaron `docker/`, `.github/`, `package.json`, `pnpm-lock.yaml` ni `middleware.ts`.

**CAMBIOS**

1. `verificacion.txt:1647-1668` (rojo de la Tarea 5). La salida no coincide con la esperada. El plan pide que el rojo falle con `does not provide an export named 'afterCallbacks'`, pero falló con `ERR_MODULE_NOT_FOUND` de `instrumentation.ts`. Eso muestra que `tests/integration/_next-server-stub.mjs` ya estaba modificado cuando se tomó el rojo, fuera del orden TDD.
   **Corrección:** volver a tomar la evidencia sin tocar código ni commits. Desde la raíz del worktree:
   1. `git show 2c64bab:tests/integration/_next-server-stub.mjs > tests/integration/_next-server-stub.mjs`
   2. `bash $S/verificar.sh fix-pos-sync-odoo 5 --rojo 'unset DATABASE_URL ODOO_BASE_URL; node --experimental-strip-types tests/integration/sync-pendiente.test.mjs'`, que debe mostrar `does not provide an export named 'afterCallbacks'` y salir distinto de 0.
   3. `git checkout -- tests/integration/_next-server-stub.mjs`
   4. Repetir el verde de la Tarea 5 con el comando del plan, para dejar la evidencia final en verde.

   Sin commits nuevos ni cambios en otros archivos.

VEREDICTO: CAMBIOS
