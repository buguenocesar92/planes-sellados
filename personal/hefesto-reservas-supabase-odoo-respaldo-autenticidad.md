# hefesto-reservas-supabase-odoo · respaldo-autenticidad (10-dic-2026)

- Rama `bugfix/claude-respaldo-autenticidad-reservas-20261210` → PR #5 a `develop` (abierta, SIN merge: zona sensible).
- Commits: cherry-pick -x de los tres commits de seguridad huérfanos (5f4a5f8, 66d9b2a, 7fff141), pruebas de node del
  digest externo y la firma (5648fd0), README (49fc276).
- Verificación local: npm test 69/69, bats 28/28 sin skips, typecheck/lint, shellcheck, escáneres en 0. Rojos por mutación registrados.
- Revisión: Opus, ronda 1, APROBADO (`revision-1.md`). CI de GitHub: verde (2/2 checks).
- Pendiente: confirmación de otra casa; no llevar a `main` hasta rotar `certs/respaldo-firma.pub` (clave de desarrollo);
  ayuda de `restaurar.sh:35` y saltos de línea en `--autoriza/--motivo` de `restaurar-emergencia.sh` (cinco kits a la vez).
