# Reporte de construcción — md-sync-endurece

Rama `feature/md-sync-pull` · worktree `~/ai-worktrees/hefesto-md-sync-pull` · base `cc835d2`.
Plan: `.superpowers/minimax/md-sync-endurece/plan.md`. Sin push, sin merge (el plan no los pide).

## Qué se hizo

| Tarea | Cambio | Commit |
|---|---|---|
| 1 — M-1 | `SyncEntityRegistry::pullMode` rechaza `pull: public` sobre una entidad `security.publicWritable` (`SyncMisconfigured`, «public no admite una entidad publicWritable»). `owned` y `shared` siguen permitidos. | `4ebd0c0` |
| 2 — B-1 | En `SyncBatchProcessor::apply`, un `create` anónimo sobre un id ya tomado responde `forbidden` (la misma respuesta que sin permiso) en vez de `record_exists`. Con usuario no cambia nada. | `713fbd1` |
| 3 | README: una frase por cambio, en la tabla de pasos, en «Sin oráculo de existencia» y en la sección de descarga. | `0f1dffd` |

## Desviaciones del plan

Ninguna. Los dos «por si acaso» del plan resultaron no hacer falta:

- **Tarea 1.** El plan advertía que la clave de reemplazo `"publicWritable": false` podía no estar en el dorado.
  Sí está: `schemas/modulos/remate_cierre.ui.schema.json:13`, y aparece una sola vez, así que el `str_replace` de
  `SyncTestCase::variante` no tocó nada más. El test se copió tal cual.
- **Tarea 2.** El plan advertía que el alta anónima previa podía no quedar `applied`. Sí queda: `FichaComercio`
  (`publicWritable: true`, `push_only`, `append_only`) pasa la validación y no tiene policy, así que el `create`
  anónimo se aplicó. No hubo que sembrar la fila a mano.

## Verificaciones (en `.superpowers/minimax/md-sync-endurece/verificacion.txt`)

- Tarea 1: rojo (exit 1) y verde (exit 0) sobre `tests/Declarativo/Sync`.
- Tarea 2: rojo (exit 1) y verde (exit 0) sobre la suite completa del paquete (1214 tests, 7786 aserciones).
- Tarea 3: `ReadmeSyncTest` + `grep publicWritable` (exit 0).
- Final: suite completa + PHPStan nivel 8 (`packages/hefesto-php/phpstan.neon`, sin errores) + `pint --test`
  (exit 0); `red-team-fuzzer .` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep .`
  (0 ALTO, 0 MEDIO, 10 BAJO).

## Lo que quedó fuera y conviene que sepa el arquitecto

1. **`packages/hefesto-php/config/hefesto-sync.php` quedó desactualizado** (el plan lo pone fuera de alcance, así que
   no se tocó). Su comentario dice «public = sin usuario ni policy, solo manifiestos sin campos pii» y ya no menciona
   que `public` tampoco admite una entidad `publicWritable`. Es una línea de documentación; el error al arrancar es
   explícito, pero el comentario puede inducir a configurar mal.
2. **Olor BAJO preexistente en `SyncBatchProcessor`:** el `match` de `policyRejection` (`src/Declarativo/Sync/SyncBatchProcessor.php:111`)
   evalúa 5 ramas y el detector sugiere Strategy. No lo introduce este plan (el diff empieza en la línea 168) y el
   arquitecto decidió que estas dos validaciones no ameritan patrón, así que no se tocó.
3. Los demás BAJO del escáner (`engine.ts`, `ContractValue`, `Mutation`, `SyncPullController`) son de archivos fuera del
   alcance del plan.
4. **B-2** (columna de dueño declarada como campo del manifiesto) sigue fuera de alcance, como manda el plan.
