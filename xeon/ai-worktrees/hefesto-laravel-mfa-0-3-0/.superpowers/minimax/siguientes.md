# MFA: lo que queda para después de la 0.3.0

Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` y el carril passkey-dueno.

- **MFA-W11.** Suspender el método (no la cuenta) tras 100 fallos consecutivos, NIST SP 800-63B-4 §3.2.2.
  Hoy los topes de fallos (30 por hora y 100 por día) dejan ~3.000 intentos al mes sobre TOTP. Necesita
  definir quién reactiva y cómo se avisa. **0.3.1.**
- **MFA-W16.** Anti-reuso de TOTP persistido en la base (último paso aceptado por dueño), no solo en la caché
  de Filament. Un desalojo de caché reabre un paso. **0.3.1.**
- **B4 (passkey-dueno §5).** `ExigirSegundoFactor` y `PasskeyMfaController` leen el guard por omisión. Deben
  aceptar el guard de la ruta, con un test de que la sesión de staff no sirve en rutas de cliente y al revés.
  **0.3.1.**
- **MFA-W02/W03.** Antigüedad de la verificación (reautenticación por tiempo y step-up por acción sensible) y
  nivel de garantía (AAL, solo resistente a phishing por rol). **0.3.1**, con decisiones de César.
- **A4 del kit.** Si la 0.3.0 sale antes que la versión de `hefesto-laravel-ui` con el arreglo de dev-77:
  subir la restricción y quitar el `skip` de `CodigoAccesibleTest`.
- **Aviso de recuperación por correo por WhatsApp.** La 0.3.0 avisa por correo y Telegram; WhatsApp necesita una
  plantilla aprobada por Meta para mensajes fuera de la ventana de 24 h. **0.3.1**, cuando haya plantilla.
- **Prueba de carrera real de la recuperación por correo** con dos conexiones en MariaDB (el arnés del paquete es
  SQLite). Va en la integración del anfitrión.
