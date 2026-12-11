# seguridad-graneros — mfa-126 (adopción de laravel-muni-mfa 1.26.0)

- **Estado:** APROBADO el 22-nov-2026. Construyó Claude Sonnet, porque MiniMax y Codex estaban sin cuota; Gemini lo aprobó de forma provisional y Claude lo confirmó.
- **Qué hace:**
  - Sube el paquete a 1.26 y publica 4 migraciones, una por etiqueta.
  - Pone en el menú el enlace a `/mfa/ajustes`. Solo entra el administrador que verificó con TOTP o passkey; no hay autorización propia.
  - Agrega `telegram_chat_id` al candado del esquema.
- **Verificación:** 6902 tests pasados; PHPStan y Pint limpios.
- **Riesgo abierto:** un administrador puede apagar passkey y TOTP, porque el paquete no evalúa la política propia del sistema. Pendiente en el paquete para 1.26.x.
