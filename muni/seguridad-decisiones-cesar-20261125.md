# Decisiones de César para la release grande de seguridad (25-nov, ~20:45)

1. **Enumeración en ingresos: APROBADA** (mensajes genéricos, tiempos uniformes; rama `bugfix/claude-ingreso-tiempo-constante-20261125`).
   **Límites:** 30 intentos/min por IP (NAT municipal y CGNAT móvil) **y** 5 intentos fallidos cada 15 min por usuario/RUT, parametrizados por `.env`. Reemplaza la «propuesta 2» de tope por concurrencia (no se publica).
   Riesgo informado y aceptado por diseño: el límite por usuario permite a un tercero bloquear temporalmente una cuenta ajena (15 min).
2. **Destinatarios del reporte diario:** editable desde panel/BD (o `.env`); provisionalmente solo el correo de administración de César; él carga los 3 definitivos antes del mediodía del 26-nov sin redeploy.
3. **APK 1.3.10 (huella y geocerca):** a producción con interruptores apagados; César prueba el jueves en teléfono real antes de encender.
4. **F2 plazos de escalamiento:** apagado por defecto, tiempos editables desde administración; la Dirección entrega los plazos oficiales.
5. **Prueba de carga:** scripts y escenarios en el repo; se ejecuta en horario valle (02:00–05:00, sin patrullajes) tras cerrar R5.
6. **Orden:** R1 → R5; R1 al liberarse Antigravity (~23:00) y encadenar según CI. Módulos que requieren validación en terreno, apagados.
