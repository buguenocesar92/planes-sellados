# Compuerta de entrega apagada (ARQ_COMPUERTA_ENTREGA=0) — vig-sin-camara-r2

Motivo: GitHub Actions no corre en la cuenta `buguenocesar92` por facturación. César aceptó la CI local como
evidencia (10-dic-2026).

- Runs 48648884560 (pull_request, PR #3) y 48648866483 (push) sobre `cc1bb92`: job «Pruebas · Python 3.11»
  (id 149518525715) con 0 pasos. Anotación del check run: «The job was not started because recent account payments
  have failed or your spending limit needs to be increased. Please check the 'Billing & plans' section in your
  settings». No es un fallo del diff.
- `main` no tiene protección de rama (API: 404 «Branch not protected»): ningún check es requerido para el merge.
- Evidencia que lo reemplaza: Tarea 2 del plan r2, mismo entorno que `.github/workflows/ci.yml`: Python 3.11
  (venv de uv en `.venv/` del worktree), `shellcheck-py==0.11.0.1`, `VIG_CI_PYTHON=python bash scripts/ci.sh .` y
  `shellcheck scripts/*.sh`, con `env -i` (sin variables de la sesión), registrada con
  `verificar.sh vig-sin-camara-r2 final`.

## Revisor
César (10-dic-2026) pidió explícitamente revisar este slug con Opus: `ARQ_COMPUERTA_ENTREGA=0
CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude REPLAN_AUTO=0`, en lugar de la cadena
por defecto con Copilot.
