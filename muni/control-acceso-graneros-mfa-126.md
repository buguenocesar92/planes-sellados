# control-acceso-graneros — mfa-126 (adopción de laravel-muni-mfa 1.26.0)

- **Estado:** APROBADO el 22-nov-2026, en la revisión 5: Gemini lo aprobó de forma provisional y Claude lo confirmó. Lo construyó Claude Sonnet.
- **Cambios:**
  - Paquete en 1.26, con el lock rehecho con Composer 2.11 (solo cambia `laravel-muni-mfa`).
  - Las 4 migraciones, una por etiqueta.
  - Ajustes en el menú, solo para `super_admin` con factor fuerte.
  - `telegram_chat_id` oculto.
- **Verificación:** 1044 tests pasados.
