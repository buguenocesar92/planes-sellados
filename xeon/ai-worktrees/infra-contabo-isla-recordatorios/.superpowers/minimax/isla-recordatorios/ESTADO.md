# ESTADO isla-recordatorios (PR #93) — pausa 2026-12-06 hasta el jueves

- Rama local: f4c8365 + merge de origin/main (f5a5871, tras #91). NO empujado aún. Base del PR sigue siendo
  feature/isla-cotizador (ya fusionada): retargetear a main al empujar.
- Revisión Opus APROBADO sobre f4c8365. islas.bats 87/87 local tras el merge; el resto de suites no terminó (pausa).
- Falta además: mover BASE_SECRETOS en tests/multi-servidor.bats si el PR toca secretos (no los toca: verificar) y
  merge de main de nuevo (main avanzó con #95 y avanzará con #92).
- Al retomar: merge origin/main, suites locales, push, `gh pr edit 93 --base main`, ci-github, hito a dev-8e.
