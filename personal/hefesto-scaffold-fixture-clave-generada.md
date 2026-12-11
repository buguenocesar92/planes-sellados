# hefesto-scaffold: fixture-clave-generada (2-dic-2026)

Estado: **aprobado** (Claude Opus). PR #209 → develop, abierto. **Falta la evidencia final del CI**: GitHub Actions de la cuenta personal no arranca jobs desde las 05:17 (pago o límite de gasto; lo resuelve César). Cuando vuelva: `gh run rerun <id> --failed` y anexar la entrada final.

- `tests/Feature/EscaladaDeRolesTest.php:120` y `:202` usan `Str::password(20)` en lugar de literales. `:120` era el único hallazgo de gitleaks en los tests del scaffold y bloqueaba el primer push de portafolio-backend (preflight de strix-guard).
- Fuera de alcance: el ejemplo de Boost en `.claude/skills` (lo reinstala `boost:install`) y la allowlist de strix-guard (espera a César).
