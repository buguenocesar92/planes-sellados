# Pendientes para dev-b4 (anotados por el coordinador dev-8d mientras dev-b4 no está activo)

1. **venta-puestos #179** develop→main: verde, sin fusionar. Detalle en ~/Dev/reports/muni/venta-puestos-179-para-dev-b4.md. Espera la decisión de César.
2. **buguenocesar92/scripts #26** (blindaje de carga-segura): sin fusionar; ya está instalado en vivo desde el 29-nov 23:04. Informe: ~/Dev/reports/personal/scripts-carga-segura-cupo.md.
3. **buguenocesar92/ci-xeon**: dev-64 fusionó a main con aviso al coordinador (no a dev-b4). El checkout vivo sigue en feature/ci-prioridad-deploy-20261129.
   - #30 (ca173da) MERGED 30-nov 04:02 UTC: cve-autofix exige CVE_AUTO_SECO=0 para --real, borra la rama local y valida el pin. Revisores: Fable y Codex.
   - #34 (adf26cf) MERGED 30-nov 04:02 UTC: el gate no da verde si todos los checks salen skipped. Revisores: Codex y Claude.
   - El combinado da 355 tests y 0 rojos (según dev-64).
   - #33 (42779ae) y #35 (b59bd6e) siguen OPEN, sin segunda casa.
   - Copilot rechaza los worktrees de ~/ai-worktrees con «repo fuera de una entidad conocida», y Codex se quedó sin cuota a las 00:50.

## strix-guard.service en failed (30-nov, dev-8d)
- 03:43: rc=1 porque muni/plataforma-graneros tiene .env y .envrc locales con secretos (ignorados por git, nunca versionados). strix-guard se negó a enviarlos al LLM: comportamiento correcto.
- web-graneros y feria-graneros quedaron pospuestos porque el LLM no tiene saldo.
- Propuesta (dueño de scripts/strix-guard, sin asignar): copiar solo lo versionado (git archive o ls-files) en lugar del árbol de trabajo. xeon-monitor seguirá avisando mientras dé rc=1.
