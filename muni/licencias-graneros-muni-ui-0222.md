# licencias-graneros: laravel-muni-ui 0.19.0 → 0.22.2 (23-nov-2026)

- PR a develop: https://github.com/muni-graneros/licencias-graneros/pull/167 (rama `chore/claude-muni-ui-0222-20261123`).
- Commits: 02b6762 (candado `tests/Feature/TemaMuniUiAlDiaTest.php`), 068f2e9 (`composer.json` `^0.22`, `composer.lock` v0.22.2, `public/vendor/muni-ui/filament.css` republicado, CHANGELOG).
- Plan sellado `muni-ui-0222`; construyó Sonnet headless (MiniMax rc=6 sin saldo); revisión APROBADO por Claude (Opus).
- Verificación: candado rojo con 0.19 (7 fallos) y verde con 0.22.2; Pest completo, PHPStan, Pint, `npm ci && npm run build`, red-team-fuzzer y universal-pattern-detector con exit 0.
- Sin cambios en vistas, middleware CSP ni `AdminPanelProvider.php`: licencias solo usa `<x-muni::input>` y ya llamaba `Vite::useCspNonce`.

## Pendiente
- Los tests locales salen con warnings por falta de `.env` en el worktree (no fallos); el CI del Xeon es la verificación completa.
- Release a main: mañana, después de las releases de MFA de dev-23 (hoy está abierta la release #166 develop→main de otra sesión; no se tocó).
- `conColores(false)` en `AdminPanelProvider.php:124`: el panel no usa el primario municipal (misma decisión de marca que cas-graneros, ítem 11).
