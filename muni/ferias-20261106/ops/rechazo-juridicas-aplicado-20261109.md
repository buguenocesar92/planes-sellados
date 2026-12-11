# Rechazo de inscripciones de persona jurídica y preparación de la feria (2026-11-09)

Feria `wtRy7JllD8EOFrES4tRX`, API de ferias de Graneros (producción). Autorizado por César y Rentas (bases: solo personas naturales). Sin datos personales en este informe.

## Tarea 1: rechazo con correo

Recuento (Firestore REST, solo lectura): 322 inscripciones (250 `pendiente`, 72 `por_confirmar`). RUT con cuerpo >= 50.000.000 y estado rechazable: **6**, igual que el informe previo.

| Documento | INS | Estado previo |
|---|---|---|
| 1dGJf0dtYxAAwYBm3cnk | INS-TH787S | pendiente |
| NioW3DnPSmyuQZeFMFaT | INS-YP2GWQ | pendiente |
| e7sFotyGlhfkji6iVK1k | INS-RRLW2B | pendiente |
| gGtUeTn3iqRFC8N9LYDn | INS-CMG8M9 | pendiente |
| w1fRbhqUESczGSgrcnGQ | INS-K3E8Z6 | pendiente |
| qQs5VLG150KTkClrzuDl | (sin número) | por_confirmar |

Comando: `php artisan ferias:rechazar <feria> <6 ids> --motivo="Las bases de la festividad establecen que solo pueden postular personas naturales. Tu inscripción se hizo con un RUT de empresa. Puedes volver a postular con tu RUT personal cuando el formulario esté abierto."`

- Simulación (sin `--aplicar`): las 6 `→ rechazado`, `correo: sí` en las 6; no escribió nada.
- Con `--aplicar`: `Rechazadas: 6. Correos encolados: 6. Con problemas: 0.` (04:25 UTC).

Verificación:
- Firestore: las 6 en estado `rechazado`, `notas` con el motivo.
- Historial: 6 documentos `inscripcion_rechazada` (colección raíz `historial`), operador «sistema (soporte)`, uno por inscripción.
- `voucher_envios`: 6 filas `origen=rechazo`, `estado=enviado`, `intentos=1`, sin `error_codigo`.
- Cola: `jobs` = 0 (procesada); `failed_jobs` sin nuevos en los últimos 15 min (2 antiguos preexistentes, no relacionados).
- Todas tenían correo.

## Tarea 2: qué falta para que la feria esté «lista» (solo lectura)

`PreparacionDeFeria::evaluar(feria, espejo, now())`, igual que `GET /api/v1/ferias/{id}/preparacion`:

- `lista`: **false**
- `faltantes`:
  - `ventana`: «Falta la fecha de apertura de inscripciones.»
  - `ventana`: «Falta la fecha de cierre de inscripciones.»
- `avisos`: ninguno

Todo lo demás (nombre, activa, fechas, ubicación, sectores, procedencia, tarifas, citas, normas, tenant, config) cumple. Solo falta definir `abreEn` y `cierraEn` al abrir (`AperturaDeFeria::cambiar` las acepta en el cuerpo).
