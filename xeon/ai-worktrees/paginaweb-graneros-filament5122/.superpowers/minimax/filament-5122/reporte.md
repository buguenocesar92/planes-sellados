# Reporte filament-5122 — Filament 5.12.1 → 5.12.3

Commits (sobre BASE 3c0abf2):
- 31ab871 fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 (composer.json, composer.lock: 11 filament/* a v5.12.3 y league/csv 9.30.1)
- 65b6a9b chore(deps): republica los assets de Filament 5.12.3 en public/ (solo los dos select.js)

Suite (Tests:)
- BASE : 102 failed, 2161 warnings, 3 skipped, 183 passed (8384 assertions)
- FINAL: 102 failed, 2161 warnings, 3 skipped, 183 passed (8384 assertions) — sin fallos nuevos (comparar-completa-prefijo.sh, rc 0)
- Fallos previos de BASE: herramientas ausentes en la imagen (gitleaks, pdftoppm) y VentanaDeServiciosTest (2 tests); no se tocaron.
- Humo fillForm/libros: 61 warnings, 0 fallos. Humo de assets: 1 warning, 0 fallos.

audit-cero.sh: avisos: 0 (filament/*, symfony/* y league/csv, otros: vacíos).
PHPStan: [OK] No errors. Pint --test: passed. view:cache/view:clear: OK.
red-team-fuzzer: 0 ALTO, 0 MEDIO. universal-pattern-detector --with-semgrep: 0 ALTO (10 MEDIO/2 BAJO heurísticos sobre 2 archivos de assets, rc 0).
cmp de markdown-editor/rich-editor/support contra vendor/: iguales (rc 0).

Assets commiteados (Final 10):
M public/js/filament/forms/components/select.js
M public/js/filament/tables/components/columns/select.js
Sin desviaciones.

Pendiente del arquitecto: E2E del PR y humo manual de un Select del panel con opciones de base.
