# ESTADO — kit-cotizaciones-odoo-r4 (10-dic, carril c06)

- r4 reemplaza a r3. Tres rondas de crítica Opus (`sellar`), todas OBJECIONES (14 → 16 → 9), aplicadas en el plan;
  las de la ronda 3 se aplicaron después de esa ronda: **plan sin sellar**. Siguiente paso:
  `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar kit-cotizaciones-odoo-r4` (ronda 4) y, si sella, construir
  tarea por tarea (0 a 5 + final).
- El árbol conserva sin commitear el trabajo del constructor del 6-dic (addon, compose, scripts, legacy, tests). No borrar.
- PR #1 (`feature/ci-kit` → `develop`) sigue abierta con el estado remoto `b3e6db2`; los 5 commits locales de plan no
  están publicados. CI de la PR roja hasta construir (faltan `mappings/` y `seed/`).
- Diff toca `.github/workflows/ci.yml` → zona sensible (CI): PR abierta con CI verde, sin merge.
