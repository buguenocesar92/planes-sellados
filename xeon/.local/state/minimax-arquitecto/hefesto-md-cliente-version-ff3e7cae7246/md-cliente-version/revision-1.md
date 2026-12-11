Revisé el diff completo contra el plan sellado y lo contrasté con `verificacion.txt`. Apruebo, sin ítems de CAMBIOS.

**Contra el plan**
- **Tarea 1:** el código de `types.ts`, `indexeddb.ts`, `schema-sync.ts` y `tauri-sql.ts` es igual a los diffs del plan. Los tests de `storage-contract.ts`, `indexeddb.test.ts`, `tauri-sql.test.ts`, `schema-sync.test.ts` y `exports.test.ts` son los mismos que pide el plan. `validServerVersion` se exporta por el `export * from './storage/types'` que ya existía en `src/index.ts:5`.
- **Tarea 2:** los cambios en `engine.ts` son idénticos al diff del plan:
  - `parseResult` usa `validServerVersion`.
  - `remove` recibe `baseVersion` con valor por omisión `null`.
  - `send` resuelve la versión al enviar con `baseVersionFor`.
  - `learnVersion` corre dentro de `apply()`, antes de `removeOutbox`.
  - `conflict` y `rejected` quedan sin cambios.

  `tests/outbox-version.test.ts` es idéntico al del plan, y `tests/outbox-engine.test.ts` no se modificó (lo comprobó el `git diff --quiet 3bf22d1` de la Tarea 3).
- **Tarea 3:** el README trae los siete cambios pedidos, con el texto exacto.

**Verificaciones (lo que registró MiniMax, coherente con el diff)**
- **Tarea 1:** en rojo fallan 27 tests y pasan 45, con salida 1, y los fallos son los esperados (`is not a function`, la lista de almacenes, `_hefesto_versions`, exportaciones). En verde pasan los 72 tests y `tsc` no reporta nada.
- **Tarea 2:** en rojo da `14 failed | 3 passed (17)`, exactamente lo que pide el plan, y los tres que pasan son los que el plan anticipa. En verde pasan los 50 tests.
- **Verificación final:** 12 archivos y 165 tests en verde, `tsc` limpio. `red-team-fuzzer` no encontró nada alto ni medio. `universal-pattern-detector` solo dio hallazgos bajos (olores de código, sin seguridad), y los tres que caen en `hefesto-php` vienen de la comparación contra `08c48fe`: ese paquete no aparece en este diff.

**Seguridad**
- En SQLite, `entity`, `record_id` y `sealed` van siempre como parámetros (`$1`, `$2`, `$3`). Lo único interpolado es la constante `VERSIONS_TABLE`, y hay un test que comprueba que los valores no aparecen en el SQL.
- La versión se guarda sellada, ligada a su fila (`_hefesto_versions:<entity>:<id>`). Solo `CryptoIntegrityError` se convierte en `null`; cualquier otro error se propaga.
- Un `conflict` nunca adopta la versión que devuelve el servidor, así que una edición siguiente no puede pisar datos que el cliente no leyó.
- No hay red, rutas ni cabeceras nuevas, y no hay secretos en el código.

**Alcance:** el diff (calculado desde `3bf22d1`) solo toca `packages/hefesto-mobile-ui/`: `src/storage/*`, `src/outbox/engine.ts`, `tests/*` y `README.md`. No toca `package.json`, el lock ni `hefesto-php`. `archivos.txt` es la lista de todo el repo y no la del diff, así que no la usé para juzgar el alcance.

VEREDICTO: APROBADO
