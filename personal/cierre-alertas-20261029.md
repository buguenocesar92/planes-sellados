# Cierre alertas 2026-10-28/29 (Ops, CVE, Strix, Digest)

- Docker: 4 contenedores de prueba detenidos (0 unhealthy / 0 restarting).
- CVE personal: PRs mergeados — lead-finder #9 #10 #11, recordatorios-mvp #1 #2, portal #12 #13, ordenia-docker #1, anonimizador #4, hermes #1 #2, shared #4 (tag v0.2.0), ui #5 (tag v0.2.0), scripts #7.
  Abiertos: recordatorios #15 (develop, CI verde), arcop-gen-auditor #1, arcop-sistema-completo #1, scaffold #42, hermes #5, scripts #8 #9.
  Locks ignorados actualizados en local: acceso, arcop-panel, mfa, ui, onboarding, panel-base, shared, candados, centinela.
- strix-guard: 429 = "pospuesto por cuota" (salida 5, cola de reintento, contador 3 noches); post-rotación no da VERDE sin auditar; unificación gate V2 + cuota en scripts #9 (hash da34f9b8…, incluye fix HIGH: rama nueva escanea todos los commits no publicados). Despliegue de pins pendiente.
- ai-core: entidad por remote, digest sin "sin ejecutable", pip-audit +cpu con salida real, ruff 0; integrado en la rama del cron; repo privado buguenocesar92/ai-core.
- Muni: paginaweb #119 #120 (CI en cola xeon-ci); sav-recuperacion archivada en ~/Dev/papelera-worktrees-20261029 (respaldo en ~/Dev/respaldos).
- Bloqueos externos: GitHub Actions sin saldo (cuenta personal), MiniMax y API Anthropic sin crédito.
