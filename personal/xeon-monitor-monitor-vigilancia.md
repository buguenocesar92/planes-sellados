# xeon-monitor · monitor-vigilancia (aprobado 2026-11-22)

Cierra las brechas de las tres auditorías (funcional, fallos silenciosos y WCAG 2.2 AA) del monitor del Xeon.

- **Vigilancia:**
  - frescura real de los datos (`edad_s`, `congelado`) y `/healthz` 200/503, con un vigía del recolector;
  - reintentos de Telegram a 30/120/300 s y último fallo visible en el panel;
  - ventilador detenido, disco ilegible o ausente, SMART caducado o sin discos;
  - throttling por contadores reales del kernel;
  - SMART en su propio hilo y sin errores tragados.
- **Panel:** repintado que conserva el foco y el scroll, regiones accesibles, pausa, estado en texto, contraste ≥3:1 y CLS de 0,446 a 0,001.
- **Verificación:** 78 tests en verde, red-team-fuzzer y universal-pattern-detector sin hallazgos, verificador Playwright en vivo `panel-ok`, `/healthz` 200 y puerto solo en Tailscale.
- **Revisión:** críticas del plan por Antigravity Hydrogen y un subagente Claude (Codex sin cuota); construcción de MiniMax en 2 rondas (la 2 solo regeneró evidencia); aprobación de Hydrogen y confirmación de Opus.
- **Decisión a conocer:** `web` monta `/sys/devices/system/cpu` en `/host/cpu` (solo lectura), porque Docker enmascara `thermal_throttle` dentro de `/sys`.
- **Pendiente:** la prueba real de Telegram.
