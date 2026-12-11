# Plan: dos ajustes antes de la PR

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Commit por tarea
`git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/previo-pr/verificacion.txt`: `make test`,
`PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `npm run test:js`, y
`gitleaks detect --no-banner --redact --source . --log-opts="ea1008c..HEAD"` sin hallazgos.

## Tarea 1 — Datos de prueba que no parezcan secretos
`tests/bats/runner-isla.bats:183-188`: gitleaks (`generic-api-key`) marca los valores inventados de
`MICROSOFT_GRAPH_*`. Cambiarlos por valores de baja entropía y evidentemente falsos (p. ej. `FALSO_TENANT`,
`FALSO_CLIENTE`, `FALSO_SECRETO`) y ajustar las aserciones del mismo test que los buscan. No usar `.gitleaksignore`
ni comentarios `gitleaks:allow`. Revisar el resto de `tests/` con el mismo comando y corregir igual si aparece otro.

## Tarea 2 — El guion acepta solo ids como los del servidor
`public/js/confirmar-inscripcion.js:18`: `i` debe calzar `^[A-Za-z0-9]{20}$` (igual que `ConfirmacionController`).
Agregar a `tests/js/confirmar-inscripcion.test.mjs`: `i` de 19 y de 21 caracteres y `i` con guion → rechazado; uno de
20 alfanuméricos → aceptado. Ajustar los casos existentes que usaban otros largos.

PLAN_LISTO
