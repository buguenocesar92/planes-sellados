# venta-puestos — ventas-integracion (merge de develop en `ventas-exportadas`)

Rama `feature/claude-ventas-exportadas-20261120` · worktree
`/tmp/ai-worktrees/venta-puestos-claude-ventas-exportadas` · base `13276eb` · plan
`.superpowers/minimax/ventas-integracion/plan.md` (sellado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 1, salida 0). Sin pendientes en la cola de
provisionales.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Merge `--no-ff` de `origin/develop` (PR #117, RUT/bitácora) con los dos conflictos resueltos | `33ec1db` |

La resolución conserva **ambos** cambios, tal como pedía el plan:

- `app/firestore.rules`: `esAuditoriaDeExportacion` reconoce los tres tipos de auditoría de
  exportación en una sola lista literal — `'historial_exportado'`, `'inscritos_exportados'`,
  `'ventas_exportadas'` — y el comentario nombra los tres tipos y las dos fuentes de los roles
  que exportan (`ROLES_EXPORTAN_VENTAS` en `src/lib/exportVentas.js` y `exportarPadron` en
  `Inscritos.jsx`).
- `app/tests/reglas/historial.rules.test.js`: el catálogo `TIPOS` queda sin `inscritos_exportados`
  ni `ventas_exportadas` (los dos los escriben solo devs y admin, así que no son escribibles por
  el usuario genérico del catálogo). Se conservan sin cambios el helper `escribirComo` y el test
  de la exportación de inscritos que trae develop.

No hubo otros conflictos y no se tocó nada fuera del alcance.

## Verificación (en `verificacion.txt`)

- Tarea 1 — suite de reglas filtrada a los cuatro archivos del plan: **28 en verde**, exit 0.
- Tarea 1 — `tests/unit/exportVentasSeguridad.test.js`: **11 en verde**, exit 0.
- Final — `npm run test:reglas` completa: **82 archivos, 1.148 tests en verde**, exit 0.
- Final — `npm run test:unit`: **505 archivos, 5.660 tests en verde** (6 omitidos), exit 0.
- Final — `npm run build`: 12 páginas, exit 0.
- Final — `red-team-fuzzer .`: **0 ALTO, 0 MEDIO**, exit 0.
- Final — `universal-pattern-detector --with-semgrep .`: **0 ALTO, 0 MEDIO**, exit 0. Con la base
  real de la tarea (`13276eb`): 4 BAJO, todos en `reporteVentas.js` (Clase masiva y Lista larga de
  parámetros), heredados de develop en archivos que la rama no toca.

## Notas de entorno

- `libfaketime` no está en el sistema en este host, así que `relojDeMediodia.mjs` corría la suite
  con el reloj real. Con la ventana 03:00–04:00 UTC abierta, las ventas exitosas fallan. Se
  extrajo el `.deb` a `/tmp/faketime-extract` y se exportó `FAKETIME_LIB` para todas las corridas
  con emulador: el reloj quedó al mediodía de Chile (`Reloj de las pruebas: 15:00 UTC`).
- La suite de reglas completa tardó ~35 min (la máquina estaba cargada por otras sesiones); las
  verificaciones van en serie porque `verificar.sh` anida sus marcas en `verificacion.txt`.

## Publicación

- Rama subida a `origin` (`13276eb..33ec1db`). El PR #123, que estaba en `CONFLICTING`, pasó a
  `MERGEABLE` con este merge.
- CI del PR #123 **verde** (9 checks: aislamiento del runner, emulador, tests de funciones, 5
  shards de reglas de Firestore, tests unitarios, build).
- PR #123 marcado como listo (estaba en borrador) y **fusionado en `develop`**: commit de merge
  `f79066d`. `origin/develop` ya contiene `33ec1db` y la regla quedó con los tres tipos.
- Sin despliegue: el job de deploy es manual (`workflow_dispatch`), solo desde `main` y con
  `vars.DEPLOY_FIREBASE == 'true'`; un merge a `develop` no lo dispara.
- La rama de la feature no se borró (el worktree sigue encima).
