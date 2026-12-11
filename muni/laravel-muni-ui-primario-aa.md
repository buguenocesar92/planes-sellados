# laravel-muni-ui: primario por defecto con contraste AA (23-nov-2026)

PR #42 a develop: https://github.com/muni-graneros/laravel-muni-ui/pull/42 (rama `bugfix/claude-primario-aa-20261123`). Revisión: APROBADO (Claude Opus; Copilot sin cuota). Constructor: Sonnet headless (MiniMax sin saldo, rc=6).

## Causa
- `src/Filament/MuniPanel.php:112` usaba `Color::hex('#355a63')`.
- En Filament 4/5, `hex()` llama a `generatePalette`, que conserva solo el tono y aplica la escala de croma de Tailwind.
  - Resultado: tono 500 `oklch(0.683 0.170 214.97)`, un cian saturado.
  - El botón primario en oscuro da 3,42:1.
- La línea es de v0.11.0 (558a740, 18-jul), escrita para Filament 3, donde `hex()` respetaba el color. El comportamiento cambió al pasar a Filament 5 (piso `^5.10`, ae98966).
- El test existente solo comprobaba que existiera la clave `primary`.

## Cambio
- `Color::generateV3Palette('#355a63')`: el tono 500 queda en el petróleo, y el botón da 8,76:1.
- Commits: 71a7ae1 (código y `tests/PrimarioMunicipalTest.php`) y 6364b84 (CHANGELOG, bajo [Sin publicar]).
- Verificación:
  - Rojo con `hex()`: el tono 500 sale cian y el botón en oscuro da 3,42:1.
  - Verde con el cambio.
  - Suite completa: 1533 pasan, 28 omitidas.
  - PHPStan, Pint, red-team-fuzzer y universal-pattern-detector: exit 0.

## Sistemas afectados
- Ninguno en develop depende del valor por defecto. Revisé los paneles con `MuniPanel::make` en origin/develop y todos llaman `conColores(false)`:
  - credenciales, discapacidad, dispositivos, feria, ferias-api, licencias, paginaweb, rrhh, scaffold, seguridad, web, cas.
- Tras publicar la versión, esos sistemas podrán quitar su `conColores(false)` + `generateV3Palette('#355a63')` manual.
- Los sistemas nuevos sin override ya nacen con el primario correcto.

## Pendiente
- Release y tag: decide César.
- licencias usa su propio acento con `Color::hex('#0d9488')`, que tiene el mismo efecto de croma de Tailwind. Falta medir el contraste de su botón; queda fuera de este carril.
- El worktree usa copias reales de node_modules (axe-core, alpinejs, focus-trap, tabbable) para la suite de navegador.
