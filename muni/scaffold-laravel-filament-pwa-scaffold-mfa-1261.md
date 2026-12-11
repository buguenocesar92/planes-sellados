# scaffold-laravel-filament-pwa — scaffold-mfa-1261

- **Estado:** APROBADO el 23-nov-2026 en la revisión 2 (Claude). Lo construyeron MiniMax y Claude Sonnet.
- **Qué incluye:**
  - El paquete en 1.26.1. El lock lo escribió Composer 2.11; `plugin-api-version` quedó en 2.11.0, un cambio que el arquitecto aceptó.
  - Las 4 migraciones y `telegram_chat_id` oculto.
  - El tope diario con cero sigue dejando un intento.
  - El menú de ajustes, solo para `super_admin`.
  - El podador del preset KraftDo y las capturas.
- **Bloqueo resuelto:** el plan exigía a la vez usar Composer 2.11 y no cambiar `plugin-api-version`. Se resolvió aceptando el cambio de ese campo.
