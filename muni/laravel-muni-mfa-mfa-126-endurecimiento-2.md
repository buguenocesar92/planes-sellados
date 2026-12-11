# laravel-muni-mfa — mfa-126-endurecimiento-2

- **Estado:** APROBADO el 22-nov-2026 en la revisión 6.
  - Construyó Claude Opus headless y revisó Claude Opus en otra instancia.
  - No hubo otra casa disponible: MiniMax sin saldo, Codex hasta el 27-nov, Antigravity sin cuota unos 6 días y la cuenta muni-graneros sin Copilot.
  - Una auditoría independiente (auditor-seguridad) reprodujo los dos ataques y dio «LISTO PARA PUBLICAR».
- **Rama:** `release/claude-mfa-126-20261122`, de `13c6aca` a `f2e5c0b`.
- **Qué corrige:**
  - **M-a:** con step-up, los ajustes exigen dos factores distintos, al menos uno fuerte, en cualquier orden. La recuperación no cuenta como factor, pero sigue dejando entrar al panel.
  - **M-b:** la regla del mínimo y el selector comparten `alcanzaElMinimo` y respetan `metodos_permitidos`.
  - Tests que fijan dos cosas: que `marcar()` sin método borra el anterior, y los códigos exactos del webhook de Telegram.
  - CHANGELOG con los riesgos residuales.
- **Verificación:**
  - 904 tests en el repo; la auditoría pasó 911 en una copia con sus pruebas de ataque.
  - PHPStan y Pint limpios.
  - Escáneres: 0 hallazgos altos y 0 medios.
- **Pendiente para 1.26.x:** las llaves del step-up no caducan dentro de una sesión (hallazgo bajo, B-1 de la auditoría). Hoy no se puede llegar a ese caso.
