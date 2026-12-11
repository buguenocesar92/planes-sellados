# ferias-api-graneros — npm-audit-picomatch (2-dic-2026)

Rama `bugfix/claude-filament-5122-20261130` (PR #135), commits `4d0cf76`, `6f550ce`, `3befc1c`. PR sin fusionar: lo fusiona la sesión principal.

- **Causa:** la excepción `GHSA-fc5q-39xc-vjpf` (picomatch) de `tools/ci/npm-audit-excepciones.json` venció el 1-dic y `npm run audit:ci` tumbaba el job E2E.
- **Arreglo:** GitHub retiró ese aviso el 18-nov y picomatch 4.0.7 sigue siendo la última versión, así que no había nada que actualizar. Se borró la excepción y la lista quedó en `[]`. Se ajustaron los dos tests que fijaban su contenido: `tests/js/npm-audit.test.mjs` y `PipelineAuditaNpmTest.php:84`.
- **Fuera del plan original:** con el CI del Xeon apagado, el job «Reinicio de Redis y worker» cae a `ubuntu-latest`, que trae `fs.protected_regular=0`, y la prueba se niega a correr así. `ci.yml` ahora lo sube a 1 antes de la prueba. El test nuevo es `CiReinicioProtectedRegularTest`.
- **Verificación:** `gh pr checks 135` dio los 5 checks en pass (E2E, Pint+Pest, Redis, gitleaks, Trivy) con headRefOid `3befc1c` igual al HEAD. Los escáneres terminaron en 0.
- **Revisión:** Codex no tenía cuota. Gemini dio APROBADO-PROVISIONAL y Claude Opus 5.5 lo confirmó con APROBADO. Hay una observación menor: el test JS usa `doesNotThrow` en vez de exigir `ok === true`.
- **Constructor:** MiniMax no tenía saldo (rc=6), así que construyó Claude sonnet por suscripción.
- **Barrido muni (origin/develop):** solo ferias-api tenía la excepción. seguridad-graneros ya tiene la lista vacía y nombra el GHSA solo en tests y CHANGELOG. El scaffold no lo tiene.
