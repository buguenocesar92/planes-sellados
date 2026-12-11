# Reporte filament-5123-r3

Commit: e4288c8 `fix(deps): Filament 5.12.3 sobre develop (reemplaza a #135)` (base 0befc48 = graneros/develop).

## git diff --stat graneros/develop HEAD (salida real, sin editar)
```
 CHANGELOG.md                                       |  14 +++
 README.md                                          |   2 +-
 composer.json                                      |   2 +-
 composer.lock                                      | 106 ++++++++++-----------
 public/js/filament/forms/components/select.js      |   2 +-
 .../filament/tables/components/columns/select.js   |   2 +-
 .../Integracion/CiReinicioProtectedRegularTest.php |  33 +++++++
 tests/Feature/PisoDeFilamentTest.php               |  23 +++--
 8 files changed, 120 insertions(+), 64 deletions(-)
```

## Verificaciones (todas con verificar.sh; detalle en verificacion.txt)
- lock-solo-filament.sh: salida 0 (filament/* 5.12.1->5.12.3, league/csv 9.30.0->9.30.1).
- Ningún workflow cambia (`git diff --name-only HEAD -- .github` vacío): salida 0.
- `composer audit --locked --no-dev`: "No security vulnerability advisories found", salida 0.
- Pest (PisoDeFilament, CiReinicioProtectedRegular, PipelineAuditaNpm): salida 0, 6 warnings / 29 aserciones.
  Los avisos son por falta de `.env` en el worktree (los tests de Feature salen como warning); quedan para el CI.
- red-team-fuzzer --base graneros/develop: 0 ALTO, 0 MEDIO, salida 0.
- universal-pattern-detector --with-semgrep --base graneros/develop: salida 0; 0 ALTO, 10 MEDIO (semgrep js-innerhtml-variable) y 2 BAJO (switch de 26 ramas), todos sobre los dos select.js minificados que publica Filament 5.12.3 (`public/js/filament/forms/components/select.js` y `public/js/filament/tables/components/columns/select.js`); son assets del proveedor, no código propio. Detalle en verificacion.txt líneas 35-125.

Sin push, sin PR, sin Docker, sin --no-verify. No se tocó el plan ni lock-solo-filament.sh.
