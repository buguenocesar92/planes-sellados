# laravel-muni-mfa — mfa-release-126 (integración del release 1.26.0)

- **Estado:** APROBADO el 22-nov-2026.
  - Gemini dio la aprobación provisional en la revisión 3.
  - Claude la confirmó en la revisión 4.
- **Rama:** `release/claude-mfa-126-20261122`, desde develop `4854ff4` (1.25.2).
- **Qué integra:**
  - Las ramas tope-diario (vía PR #24), canales y casillas (`269ed05`), Telegram, WhatsApp y dispositivos confiables.
  - El choque de `ChannelOtp`: la clase de Telegram pasa a llamarse `TelegramOtp`.
  - Migraciones con prefijo único y tag propio: `-telegram`, `-dispositivos`, `-ajustes` y `-canales`.
  - Telegram, WhatsApp y step-up obedecen a los ajustes del superadmin.
  - Webhook de Telegram con 404 cuando el canal está apagado.
  - Exige Laravel 13.
  - CHANGELOG de la 1.26.0.
- **Verificación:** 861 tests pasados (4550 aserciones), Pint y PHPStan limpios, y los escáneres corridos.
- **Pendiente antes del tag:** construir el slug `mfa-126-endurecimiento`, que corrige los hallazgos de la auditoría de seguridad A-1, M-1, M-2, B-1, B-2 y B-3.
