# scaffold-laravel-filament-pwa — scaffold-mfa-125

- **Estado:** APROBADO el 22-nov-2026. La revisión provisional de Codex quedó confirmada por Claude en la revisión 20.
- **Rama:** `feature/claude-scaffold-mfa-125-20261117` @ `f049910`.
- **Qué entrega:** el scaffold se pone al día con laravel-muni-mfa 1.25:
  - middleware de corte en microsegundos, que falla cerrado;
  - cinco migraciones;
  - `User` con TOTP cifrado y passkeys;
  - menú «Métodos de verificación»;
  - podador del preset;
  - 13 capturas de pantalla.
- **Verificación:**
  - Suite: 1422 tests pasados y 38 saltados.
  - PHPStan y `tsc --noEmit` limpios.
  - Escáneres: 0 hallazgos altos y 0 medios.
- **Siguiente paso:** la adopción de 1.26 en el scaffold depende de este cambio.
