# Entregabilidad del correo de la API de ferias (2026-11-08)

Diagnóstico de solo lectura previo al envío masivo (~250 correos «Tu cita de pago»). No se modificó nada.

## 1. Remitente y transporte en producción
- Host: `ssh graneros`, Docker rootless del usuario `app-ferias` (`DOCKER_HOST=unix:///run/user/1013/docker.sock`), contenedores `ferias-api-graneros-app-frankenphp`, `-app-worker`, `-app-redis`, `-app-mariadb`.
- `mail.default` = **graph**: Microsoft Graph `sendMail` (transporte aportado por `laravel-muni-shared`, `src/Correo/TransporteGraph.php`) sobre el tenant Microsoft 365 del municipio. No es SMTP (el bloque `smtp` apunta a 127.0.0.1:2525 y no se usa).
- `MAIL_FROM_ADDRESS` = `no-reply@municipalidadgraneros.cl`, nombre «Ferias de Graneros - Municipalidad de Graneros». Dominio remitente: `municipalidadgraneros.cl`.
- La app queda en `https://api-ferias.municipalidadgraneros.cl`. Secreto de Graph con vencimiento 2028-08-12.
- Aviso de seguridad: al listar `config("mail.mailers")` con tinker salió el bloque `graph` con tenant, client id y **client secret** en claro en mi salida de terminal (no lo escribí aquí ni en ningún archivo). Conviene considerar rotar ese secreto si la salida de esta sesión queda registrada.

## 2. DNS (consultas con dig, también contra 1.1.1.1)
- NS: Cloudflare (`amalia.ns.cloudflare.com`, `algin.ns.cloudflare.com`).
- MX: `0 municipalidadgraneros-cl.mail.protection.outlook.com` (Exchange Online).
- SPF: `v=spf1 include:spf.protection.outlook.com ~all`. Autoriza a Exchange Online, que es quien envía vía Graph: **SPF alinea y pasa**. Solo es soft-fail (`~all`), correcto mientras el DMARC esté en none.
- DKIM: `selector1._domainkey` y `selector2._domainkey` son CNAME a `selector{1,2}-municipalidadgraneros-cl._domainkey.graneros.onmicrosoft.com` y resuelven a una clave RSA válida: **DKIM de Microsoft 365 habilitado y alineado** con el dominio remitente. Además existe `default._domainkey` (TXT, clave RSA de otro servicio; no interviene en el envío por Graph). Sin registros en google, s1, s2, mail, k1, dkim.
- DMARC: `_dmarc` = `v=DMARC1; p=none; rua=mailto:postmaster@municipalidadgraneros.cl; fo=1`. Existe, política **none** (solo monitoreo). No perjudica la entrega, pero tampoco protege el dominio de suplantación y Gmail/Yahoo lo cuentan como mínimo, no como señal fuerte.
- Conclusión: autenticación completa (SPF + DKIM + DMARC presentes y alineados). No falta nada para entregar; no hay registro DNS bloqueante que arreglar.

## 3. Envíos de hoy (`voucher_envios`, zona America/Santiago)
- Hoy: **258 enviados, 0 fallidos** (tipo `inscripcion`, origen `confirmacion`; son las confirmaciones de inscripción del flujo normal, repartidas entre 10:10 y 22:03, máximo 4 por minuto). Total histórico: 261 enviados, 0 fallidos.
- Motivos de fallo en el registro: ninguno (`error_codigo` vacío en todas las filas).
- `failed_jobs`: 2, ambos de hoy, `ConfirmarInscripcion`, `RfcComplianceException` (dirección no cumple RFC 2822; una con `ñ` en la parte local). Son correos mal escritos por el vecino, no un problema del proveedor. Cualquier lote que incluya direcciones con caracteres no ASCII fallará igual.
- Cola: `QUEUE_CONNECTION=redis`; cola vacía ahora. Worker (supervisord): 2 procesos `queue:work redis --sleep=3 --tries=3 --max-time=3600`. **No hay límite de ritmo en la cola**: 250 notificaciones encoladas de golpe saldrían a la velocidad de 2 workers (del orden de 1–2 correos por segundo, >60/min).
- Importante: «enviado» significa que Graph aceptó el mensaje (202), no que se entregó. La app no ve rebotes ni bloqueos posteriores.
- El tope por ritmo existente (`config/ferias.php`, `recordatorio.por_minuto`, 30/min, "lo que aguanta el correo municipal sin que el proveedor lo marque como envío masivo") solo aplica a la tarea de recordatorios, no a un envío manual o por comando.

## 4. Límites del proveedor relevantes
(Cifras de Exchange Online, de memoria de la documentación de Microsoft; verificar con TI del municipio antes del envío.)
- Límite por buzón: 30 mensajes por minuto y 10.000 destinatarios por día. 250 correos caben en el día, pero a más de 30/min se supera el tope por minuto y Graph/Exchange responde 429 o difiere.
- Graph aplica además su throttling por aplicación/buzón (429 con `Retry-After`). Con `--tries=3` sin `backoff`, un 429 consume los reintentos rápido y el job termina en `failed_jobs`.
- Adjuntos: la app limita el MIME a 4 MB (PDF del voucher), dentro del máximo de `sendMail`.

## 5. Recomendación
Ritmo: **máximo 20 a 25 correos por minuto** (margen bajo el tope de 30/min), es decir 250 correos en ~12 minutos, en tandas de 50 con una pausa de ~1 minuto, o 1 correo cada 2–3 s. Hacerlo en horario hábil, no de madrugada, y enviar primero un lote piloto de 10–20 y revisar rebotes (buzón `no-reply` y NDR) antes de seguir. Para imponer el ritmo sin tocar código: encolar con `delay` escalonado (p. ej. `now()->addSeconds(i*3)`), o reducir temporalmente a un solo worker y un `sleep` mayor; lo ideal es reutilizar el limitador `por_minuto` del recordatorio. Excluir antes las direcciones que no cumplan RFC (ñ, acentos, espacios) para no generar `failed_jobs`.

DNS: no es obligatorio cambiar nada para este envío. Mejoras opcionales, a aplicar por **TI del municipio / quien administre la zona en Cloudflare** (no lo controlamos nosotros):
1. DMARC, tras 2 a 4 semanas de revisar los reportes `rua` y comprobar que todo lo legítimo alinea: `_dmarc.municipalidadgraneros.cl  TXT  "v=DMARC1; p=quarantine; pct=25; rua=mailto:postmaster@municipalidadgraneros.cl; fo=1"`, subiendo después a `pct=100` y a `p=reject`. No cambiarlo justo antes del envío.
2. SPF a `-all` solo cuando DMARC esté en enforcement y se haya comprobado que no hay otros remitentes (el TXT `default._domainkey` indica otro servicio de correo; identificarlo primero): `v=spf1 include:spf.protection.outlook.com -all`.
3. Confirmar en el centro de administración de Exchange que el buzón `no-reply@` tiene licencia y que el dominio no está en la lista de bloqueo; revisar el reporte `rua` para ver el volumen que ya sale desde el dominio.

## Pendiente / no verificado
- No se midió entrega real (rebotes, spam) ni se envió correo de prueba a Gmail/Outlook externos; cifras de límites de Microsoft sin consultar en línea.
- No se revisó el código del envío «Tu cita de pago» (no está identificado como notificación en `origin/main`); el ritmo recomendado asume que usa la misma cola de Redis.
