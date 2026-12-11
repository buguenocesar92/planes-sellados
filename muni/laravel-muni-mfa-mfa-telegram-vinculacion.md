# laravel-muni-mfa — mfa-telegram-vinculacion (21-nov-2026)
- Estado: APROBADO en ronda 1. Rama feature/claude-mfa-telegram-20261116, HEAD 074e368.
- Confirmación por código del vínculo de Telegram en «Métodos de verificación»; ChannelOtp con variantes …ConCerrojoTomado; el token se consume dentro del cerrojo de cuenta; deshacer completo ante fallos; guardar antes de borrar pendiente; test WCAG del formulario.
- Decisión: si falla el envío o el guardado, el token/código quedan gastados y se pide un enlace nuevo.
- Sin push: se integra en el release 1.26.0.
