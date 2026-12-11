# ferias: buzón de correo transaccional bloqueado por Microsoft 365 (9-nov-2026)

Sin datos personales. Fuente: cronología de la sesión (`TX2` 1699-1746, 2802), tabla `voucher_envios` y el reenvío con `ferias:recordar-confirmacion`.

## Qué pasó
- 14:46: el buzón `noreplysistemas@` (dirección de envío `no-reply@`) superó el límite diario de Microsoft 365 de **1.000 destinatarios** (961 externos + 38 internos) y quedó bloqueado. Todo lo enviado desde las 14:46 rebotó.
- Causa de fondo: el pico de inscripciones del día (436 envíos y 346 correos de confirmación desde la apertura de las 10:48) más los 132 correos de rechazo y las citas.
- Diagnóstico previo de las 14:29 (reporte de Daniel Torrealba a las 14:07): ya descartaba que fuera falla de entrega por código (0 correos de confirmación fallidos hasta ese momento).

## Qué se hizo
- ~15:04: César (administrador de Exchange) desbloqueó el buzón con `Remove-BlockedSenderAddress`.
- Se creó la directiva saliente **«Correo transaccional noreplysistemas»**: 2.000 por hora y 5.000 por día, con regla de prioridad 0.
- Los correos vuelven a llegar desde las 15:46.
- Afectados estimados al principio: 8 inscripciones sin enlace de confirmación y 1 confirmada sin comprobante.
- Reenvío (~15:49-15:55) con `RecordarConfirmacion::recordar` a **30 inscripciones** (15 las excluyó la propia herramienta: mismo RUT ya confirmado, o intento más reciente ya recordado) y el comprobante `InscripcionRecibida` a **1**. La diferencia con la estimación inicial (9) no está explicada en las fuentes.

## Verificación
- Los correos llegan desde las 15:46 (confirmado en la sesión). La entrega al buzón de cada persona no se midió: `enviado` significa aceptado por el servidor de correo.

## Estado y pendientes
- Producción: buzón activo con límites nuevos (2.000/h, 5.000/día).
- Pendiente: vigilar el consumo diario (el tope de 1.100 inscripciones confirmadas implica varios miles de correos entre confirmación, comprobante y cita).
- Pendiente: los 132 rechazos salieron a las 10:58, antes del bloqueo; su entrega real tampoco está medida.
- Pendiente: confirmar quién recibió realmente el reenvío tras el bloqueo.
