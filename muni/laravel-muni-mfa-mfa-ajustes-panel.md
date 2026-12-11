# laravel-muni-mfa — mfa-ajustes-panel (casillas del superadmin)

- **Estado:** APROBADO el 22-nov-2026. La revisión provisional de Codex quedó confirmada por Claude en la revisión 20.
- **Rama:** `feature/claude-mfa-canales-20261116` @ `269ed05`. Se integra en el release 1.26.0.
- **Qué entrega:**
  - Tabla `mfa_settings` con su tag propio, `muni-mfa-migracion-ajustes`.
  - `AjustesMfa`, con caché, cerrojo, transacción y auditoría.
  - Pantalla de ajustes con autorización en el middleware y otra vez en `boot()`.
  - El step-up se apaga por defecto.
  - Si el cerrojo falla a mitad del guardado, la pantalla informa lo que sí se guardó.
- **Verificación:**
  - `make check`: Pint, PHPStan sin errores y 635 tests pasados.
  - `red-team-fuzzer` y `universal-pattern-detector`: 0 hallazgos altos y 0 medios.
- **Pendiente:**
  - Telegram, WhatsApp y el step-up todavía leen la configuración directamente: las casillas no los apagan. Lo corrige la Tarea 5 del release 1.26.
  - `mfa_settings` no entra en `muni-mfa-migrations`.
