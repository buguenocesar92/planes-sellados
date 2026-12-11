# hefesto-scaffold — fix-frankenphp-cve (aprobado 2026-11-13)

- **Rama:** `bugfix/claude-frankenphp-cve` (worktree `/tmp/ai-worktrees/hefesto-scaffold-claude-fix-frankenphp-cve`), 2 commits sobre `origin/develop` `0169748`. Sin push ni PR.
- **Qué entrega:** `Dockerfile` raíz en `dunglas/frankenphp:1.13.5-php8.5-alpine` fijado por digest (cierra CVE-2026-78661, alto, en `golang.org/x/net` dentro del binario); test candado en `tests/Feature/HigieneDeDespliegueTest.php` que falla si la base pierde el digest o baja de 1.13.5; entrada en `CHANGELOG.md`.
- **Quién hizo qué:** plan redactado por un subagente Sonnet y revisado y sellado por Claude (Fable); construcción Claude Sonnet; revisión Codex (aprobado provisional); confirmación Claude Opus (aprobado).
- **Verificación:** Trivy sobre la 1.13.4 lista CVE-2026-78661 (y CVE-2026-92392 en curl/libcurl); sobre la 1.13.5 por digest, 0 hallazgos. Pest, Pint, `git diff --check`, `red-team-fuzzer` y `universal-pattern-detector` en 0, corridos en el stack propio de Hefesto con `hefesto-php-runtime:local`.
- **Sin probar:** la construcción completa de la imagen de la app (necesita el secreto de Composer). Hay que construirla y desplegarla para que el arreglo llegue a producción.
- **Notas:** la compuerta mecánica se apagó una vez por evidencia vieja (una verificación interrumpida y dos intentos con un nombre con guion que `test-aislado.sh` no admite). Quedan sin digest `composer:2` y `node:26-alpine`, y el CI solo corre `trivy fs`, no `trivy image`.
