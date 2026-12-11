# Plan: hallazgos de la revisión independiente sobre S1 por feria y S2 (venta-puestos, 2026-10-29)

## Diagnóstico
Revisión de Codex (lectura de código) sobre HEAD `0874a28`, rama `bugfix/minimax-cve-2026-10-27`. Cada hallazgo debe REPRODUCIRSE primero con un test en rojo.
1. ALTA `app/firestore.rules:205` (`vendedorUidPropio`): `!('vendedorUid' in c) || !('vendedorUid' in v) || v.vendedorUid == request.auth.uid`. Con ticket, un update puede reasignar a su uid o BORRAR `venta.vendedorUid` de una venta ajena.
2. ALTA `app/firestore.rules:122` (`esHoyEnChile`): acepta a la vez `fechaIso(request.time - 3h)` y `fechaIso(request.time - 4h)`, así que en la primera hora local también se acepta el día anterior.
3. ALTA `seed/migrar-personas-por-feria.mjs:16` y `seed/lib/migracionPersonas.mjs:35`: sin `--solo-con-venta`, la migración (Admin SDK, ignora reglas) copia la ficha a TODAS las ferias de `feriasIds`, aunque no haya venta de ese RUT en esa feria. `seed/tests/migracionPersonas.test.mjs:38` lo fija. Además, al fallar una escritura imprime `error.message` (puede contener la ruta con el RUT).
4. MEDIA (S2) ids de puesto con tilde o ñ: la grilla arma ids con el nombre del sector (`app/src/hooks/useFirestore.js:133-139`), la regla del ticket solo acepta `[A-Za-z0-9_-]{1,60}` (`firestore.rules` ~412-413) e `idDeGrilla` permite hasta 80: una venta en `artesanía_1` no se puede anular.
5. MEDIA (S2) `app/src/components/Historial.jsx:461-463` monta `CodigoDinamicoDisplay` sin `feriaId`: el código generado ahí no autoriza nada.
6. BAJA: el ticket acepta `puestos` duplicados.

## Tarea 1 (PROVISIONAL): la atribución de una venta no se puede cambiar
- Test primero en `app/tests/reglas/` (nuevo `hallazgosCodex.rules.test.js`): con ticket vigente de su feria, un vendedor (a) cambia `venta.vendedorUid` de una venta ajena a su uid → `assertFails`; (b) borra `venta.vendedorUid` → `assertFails`; (c) un update de seguimiento de pago y una anulación con ticket que NO tocan `vendedorUid` → `assertSucceeds`; (d) un admin tampoco puede reasignar.
- Regla: en update de una venta existente, `venta.vendedorUid` debe existir, ser string y ser igual al anterior; la igualdad con `request.auth.uid` solo en la venta nueva. Si la anulación deja `venta: null`, eso sigue permitido con ticket (no es reasignación).
- Verificación: el test nuevo en rojo antes y verde después; `npm run test:reglas` completo en verde.

## Tarea 2 (PROVISIONAL): una sola fecha válida para el cupo
- Opción a implementar: documento `config/dia` mantenido por un admin/devs (`{fecha: 'YYYY-MM-DD', desde: timestamp, hasta: timestamp}`); la regla acepta `cupoFecha == get(config/dia).data.fecha` solo si `request.time >= desde && request.time < hasta`; si el documento no existe o está fuera de ventana, FALLA CERRADO (no se vende). Reglas de `config/dia`: escribe solo `devs` y `admin`, lee cualquier usuario activo. Si te parece mejor otra opción que garantice UNA fecha, justifícala por escrito antes de implementarla.
- Cliente: el panel lee `config/dia` y usa su `fecha` como `cupoFecha`; si falta o está vencido, muestra un mensaje claro ("la jornada de venta no está abierta") y no intenta vender. Una pantalla o acción mínima para que un admin abra la jornada del día (fecha de hoy en America/Santiago, `desde` = ahora, `hasta` = fin del día local). Sigue el estilo existente del panel.
- Tests: sembrar `config/dia` en `tests/helpers/cierre.js` (ya existe algo en `FECHA`/`config/dia`: reutilízalo); casos: fecha correcta dentro de ventana → OK; día anterior → falla; sin documento → falla; fuera de ventana → falla. Ajusta los fixtures existentes que dependan de la fecha.
- Documentación en `docs/hardening-2026-10-27.md`: cómo se mantiene el documento y qué pasa si no está.

## Tarea 3: la migración de fichas solo copia con venta comprobada y no imprime PII
- `--solo-con-venta` pasa a ser el comportamiento por defecto; el modo permisivo solo con `--sin-verificar-ventas --confirmar`, imprimiendo una advertencia. Ante un error de escritura, imprimir `error.code` (y un contador), nunca `error.message`.
- Tests en `seed/tests/` primero (rojo): por defecto no copia a una feria sin venta; con las dos banderas sí; el mensaje de error no contiene el RUT.

## Tarea 4 (PROVISIONAL): toda venta existente se puede anular con ticket
- Elegir la opción que no deje ventas existentes sin poder anularse: ampliar la validación de `puestos` del ticket al formato y largo reales de `idDeGrilla` (incluye letras con tilde y ñ, hasta 80, sin `/` ni coma), manteniendo las salvaguardas actuales (lista 1-50, `join/split`). Si además normalizas los ids nuevos de la grilla, los existentes deben seguir funcionando.
- Test: ticket con `["artesanía_1"]` y `["ñuñoa_2"]` → emisión OK y anulación OK; ids con `/`, coma o > 80 → fallan.

## Tarea 5: el código de Historial nace con su feria
- `Historial.jsx`: exigir elegir la feria antes de generar el código (como `GestionFerias`), o quitar ese punto de generación si no tiene uso; justificarlo. Test unitario del componente (o del texto/props, siguiendo los tests existentes del repo).

## Tarea 6: el cliente deduplica los puestos del ticket
- En el cliente que arma `puestos` para el ticket, deduplicar. Test unitario.

## Tarea 7: verificación final
- `cd app && npm run test:unit`, `npm run test:reglas` (emulador de `firebase.test.json`, puerto 8380, compartido con otras sesiones: si está ocupado, usa una copia con puerto 8396 y `npx --yes firebase-tools@15.34.0 emulators:exec --config <copia> --only firestore --project demo-venta-puestos "vitest run tests/reglas --no-file-parallelism"`; nunca el 8181), `npm run build`, tests del seed. Volver a correr las pruebas adversariales de `.superpowers/minimax/s1-por-feria-2026-10-29/auditoria-tests/` si aplican. Salidas reales a `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`.
- Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje en español, PROVISIONAL si toca reglas, sin atribución a IA.

## Fuera de alcance
S3 (sondeo de códigos vivos: requiere backend), historial falsificable, `user_sessions`, CSP, runner de deploy, `.github/workflows/`, ejecutar migraciones en producción, publicar (push/PR/merge/deploy), la rama paralela `fixup/tarea2-autorizacion-20261027`.

PLAN_LISTO
