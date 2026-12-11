# ferias: rechazadas del 8-nov, turnos y cupos (9-nov-2026, solo lectura)

Feria `wtRy7JllD8EOFrES4tRX`. Dos auditorías de solo lectura; no se escribió nada. Fuentes: `/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/rechazadas-con-cita.md` y `.../cupos-citas.md`. Sin datos personales.

## Qué se pidió
Comprobar (1) si alguna de las inscripciones del 8-nov rechazadas (126 + 6 jurídicas = 132) recibió su turno antes del rechazo, contra el criterio de Daniel Torrealba «solo los que no han recibido turno ya»; (2) si los cupos de citas se liberaron.

## Diagnóstico
**Turnos**
- De las 132 rechazadas, 110 tienen `citaPago` (`modo=orden`, `asignadoPor=sistema`, 09:27 Chile; 68 para el 23-nov y 42 para el 24-nov). Se escribió ~80 min antes del rechazo (10:48-10:50).
- **Correo con la cita enviado antes del rechazo: 0 de 110.** Todas tienen fila `voucher_envios` `origen=cita_pago` `estado=descartado` con `estado_no_admitido` (procesada 10:58-11:04, tras el rechazo). Recibieron antes el correo de `confirmacion` (sin turno) y después el de `rechazo` (132/132 enviado).
- Criterio aplicado: «recibió turno» = existe `cita_pago` en `enviado`; las 130 con ese envío quedaron fuera del rechazo.
- Riesgo residual: durante ~80 min la cita figuraba en el documento y quizá en el panel; estas tablas no detectan si alguien la vio.

**Cupos**
- No hay contador de cupos de citas: `CitasPago::ocupacion()` (`app/Ferias/Citas/CitasPago.php`, ~L139) cuenta en vivo solo `pendiente`/`asignado` (`ESTADOS_CON_CITA`, ~L33). Rechazar libera el cupo sin hacer más.
- `FirestoreRest::rechazarInscripcion` (~L2215) escribe solo `estado` y `notas`: **no borra `citaPago`** (residuo inofensivo mientras esté rechazada).
- `contadores/citasPago` es solo un cerrojo de concurrencia.

## Qué se cambió
Nada (solo lectura).

## Verificación (datos Firestore ~15:42)
Estados: pendiente 422, por_confirmar 116, rechazado 132, duplicada 98.

| Fecha | Activas con cita | Cupo | Rechazadas con cita residual |
|---|---|---|---|
| 23-nov | 200 | 200 | 68 |
| 24-nov | 200 | 200 | 42 |
| 25-nov | 22 | 200 | 0 |

Tras el rechazo (13:48Z) se asignaron citas nuevas que rellenaron los lugares liberados. Las 422 pendientes tienen cita.

## Estado y pendientes
- **Conclusión:** 0 de 110 rechazadas recibió turno; los cupos se liberaron y ya fueron reutilizados.
- Cosmético: el 23-nov tiene turnos hasta 202 con 200 personas (faltan los 69 y 121, de rechazadas). Sin duplicados.
- Opcional: borrar `citaPago` de las 110 rechazadas (si una volviera a estado activo reaparecería con esa cita). No se hizo.
- No existe comando artisan para recalcular citas; la reasignación va por el panel (GestionCitasPago).
- Descalce abierto: tope de 1.100 confirmadas vs 1.000 cupos de pago (200 x 5 días).
