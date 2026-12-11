# licencias-graneros: paleta del panel con contraste AA (23-nov-2026)

PR #169 a develop: https://github.com/muni-graneros/licencias-graneros/pull/169 (rama `bugfix/claude-primario-aa-20261123`).

- Causa: `AdminPanelProvider.php` usaba `Color::hex()`; en Filament 5 conserva sólo el tono y aplica su escala de
  luminosidad (mismo defecto que laravel-muni-ui #42). Los cuatro botones fallaban AA en oscuro.
- Medido con `ButtonComponent::getColorMap()` + `Color::calculateContrastRatio()`:
  - primario #0d9488: 7,31 / 3,33 → `generateV3Palette('#0f766e')` 6,02 / 6,02 (V3 de #0d9488 daba 4,46: no alcanzaba)
  - éxito #0f7a5a: 7,18 / 3,43 → V3 5,82 / 5,82
  - advertencia #d97706: 6,95 / 4,14 → `generateV3Palette('#b45309')` 5,55 / 5,55 (V3 de #d97706 daba 3,84 en oscuro)
  - peligro #b03030: 6,85 / 4,35 → V3 6,98 / 6,98
- Commits: 15ed9d0 (test `tests/Feature/PaletaDelPanelConContrasteTest.php`, rojo con 5 fallos), e4ba411
  (`AdminPanelProvider.php` + `CHANGELOG.md`).
- Verificación: Pest completo 215 verde, PHPStan 0, Pint, red-team-fuzzer y universal-pattern-detector sin altos.
- Construyó Sonnet headless (MiniMax rc=6). Revisión: Claude Opus APROBADO en ronda 2 (ronda 1: faltaba el verde
  registrado de la Tarea 1).
- Pendiente: CI del Xeon; release a main junto con las demás de licencias (después de dev-23). Los degradados y
  colores de las vistas propias quedan fuera de alcance.
