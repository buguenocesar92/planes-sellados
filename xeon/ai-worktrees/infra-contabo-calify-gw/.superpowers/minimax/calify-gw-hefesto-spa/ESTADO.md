# ESTADO calify-gw-hefesto-spa (PR #92) — pausa 2026-12-06 hasta el jueves

- Head 96d50407e3dcd6a2c01f245d2e0455478633a271 (9634c21 + merges de main + BASE_SECRETOS 69c42b0→dd70254 por #95).
- Revisión Opus APROBADO sobre 9634c21. CI del head nuevo: SIN verificar (watcher detenido por la pausa).
- Al retomar: `ci-github.sh --repo Hefesto-spa/infra-contabo --sha 96d5040… --intervalo 120`; si main avanzó, merge de main
  (ruleset 28886390/28886246 exige strict). Hito a dev-8e (él fusiona; nunca gh pr merge desde aquí).
- Después: despliegue de calify 52baa55 (ver ~/Dev/reports/personal/infra-contabo-calify-despliegue-ESTADO.md).
