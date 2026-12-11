# laravel-muni-mfa — mfa-126-endurecimiento

- **Estado:** APROBADO el 22-nov-2026 por Codex, en la revisión 11.
- **Rama:** `release/claude-mfa-126-20261122`, desde la base `2bef745` hasta `13c6aca`.
- **Qué corrige** (auditoría de seguridad del release 1.26.0):
  - **A-1:** no deja apagar el último canal que cumple `metodo_minimo`. Se valida en la pantalla y también en el servidor, dentro del cerrojo.
  - **M-1:** `/mfa/ajustes` exige un factor fuerte, o los dos factores si el step-up está encendido. La marca de sesión guarda el método con que se verificó.
  - **M-2:** el step-up ya no cuenta los códigos de recuperación como canal.
  - **B-1:** el webhook de Telegram ya no deja ver si el canal está encendido. Primero pasa el tope de peticiones, después el de tamaño, después el secreto y recién entonces responde 404.
  - **B-2:** WhatsApp envía con el cliente HTTP sin eventos y solo a `paises_permitidos` (por omisión, solo +56).
  - **B-3:** README (`$hidden` con `telegram_chat_id`) y CHANGELOG.
- **Verificación:**
  - 889 tests pasados.
  - Pint y PHPStan limpios.
  - Escáneres: 0 hallazgos altos y 0 medios.
- **Crítica previa del plan:** dos rondas de DeepSeek.
- **Efecto al actualizar:** quien administre el MFA necesitará TOTP o passkey. Las sesiones abiertas antes de 1.26.0 reciben 403 en `/mfa/ajustes` hasta volver a verificarse.
