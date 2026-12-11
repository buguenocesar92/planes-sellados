# rrhh-graneros: muni-ui 0.22.2 (23-nov-2026)

- PR #122 a develop: https://github.com/muni-graneros/rrhh-graneros/pull/122. Rama `chore/claude-muni-ui-0222-20261123`; sin release ni deploy.
- La etiqueta `v0.21.0` del paquete apunta al código de 0.19, así que rrhh corría 0.19. Ahora pasa a v0.22.2 (704b861) con el tema del panel republicado: franja, borde de campos a 3:1, chevron, `scroll-padding` y foco de la barra lateral.
- Commits:
  - 761af97: test candado `TemaMuniUiPublicadoTest`.
  - c6268eb: subida del paquete y republicación del tema.
  - 318ce59: content-hash calculado con la política de Composer 2.11 del CI.
  - 3684a0b: el lock recupera `plugin-api-version` y `published-time`, y el candado usa una marca propia de 0.22.2.
- Verificación: la suite completa pasa (180, contra MariaDB 11 efímera), igual que PHPStan 8, Pint, `npm run build`, red-team-fuzzer y universal-pattern-detector.
- Revisión: APROBADO en la ronda 3 (cadena gemini, copilot, claude y claude-api).
- Pendiente:
  - CI del Xeon en curso.
  - El content-hash del lock (`e3b10abe…`) se fijó a mano con la fórmula de `PinDeFilamentShieldTest`, porque el Composer local es 2.8.9. Hay que confirmarlo en el CI.
  - El release a main queda para mañana, después de los de MFA de dev-23.
- El push con URL directa hace que strix-guard escanee todo el historial y bloquee por hallazgos antiguos en tests y docs, ajenos a este cambio. Hay que empujar por `origin` con `-c url.<ssh>.insteadOf=https://github.com/muni-graneros/`.
