# control-acceso-graneros: onboarding-selector (hallazgo M-1), cerrado el 2026-12-02

- **Vector**: `onboarding.js` hacía `document.querySelector(step.pre_action_selector).click()` con un valor que se guarda desde el editor de tours (`update_onboarding_tour`). Como el tour arranca solo, quien edita tours podía hacer que el navegador de un administrador hiciera clic en cualquier botón con su sesión. No había fuente en la URL ni XSS.
- **Fix**: la única pre-acción admitida es `[data-tour-accion="<id>"]`, con `<id>` en `[a-z0-9-]{1,64}`. Se valida en cuatro bordes: el modelo (`saving`), el API (que también filtra las filas heredadas), el formulario de Filament y el JS, que revalida antes de pulsar. Una migración idempotente sanea lo existente. El asset se cargó con `?v=2`.
- **Rama**: `bugfix/claude-onboarding-selector-20261201`, base `37ab9a6`, worktree `/home/cesar/ai-worktrees/control-acceso-graneros-onboarding`.
- **PR**: Graneros-Municipalidad/control-acceso-graneros#192, fusionado a develop en `53c3d84` (merge commit, rama conservada).
- **Evidencia**:
  - Tests JS: 7 de 8 en rojo antes y 8 de 8 en verde después.
  - `php -l` sin errores; red-team-fuzzer y universal-pattern-detector `--base`, limpios.
  - CI del PR estrictamente verde, con `headRefOid` igual a HEAD.
- **Revisión**: Codex APROBADO (provisional) y Claude lo confirmó como APROBADO.
- **Cambio incompatible**: el tour solo pulsa elementos marcados con `data-tour-accion`.
