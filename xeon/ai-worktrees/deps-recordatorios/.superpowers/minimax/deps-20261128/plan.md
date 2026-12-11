# Plan: dependencias y CVE 28-nov (recordatorios)

## Diagnóstico
Base `origin/develop` 5173f99. Sin ramas deps/CVE de otras sesiones; los PR abiertos #33 (CI Xeon) y #34 (healthchecks
de docker) no son de dependencias y no se tocan. No hay PR de dependabot abiertos. npm audit: 0 vulnerabilidades.

Avisos `composer audit --locked` (todos transitivos, via laravel/framework/filament; `composer.json` no cambia):
| Paquete | Actual | Aviso | Mínimo que cierra | Objetivo (probado) |
|---|---|---|---|---|
| league/csv | 9.28.0 | PKSA-kwst-yd6p-pksp (GHSA-m9j4-54gj-jvf8) | 9.30.0 (9.28.1 y 9.29.1 son ramas viejas) | 9.30.0 |
| symfony/html-sanitizer | 8.1.11 | CVE-2026-133756 | 8.1.12 | 8.1.13 |
| symfony/http-kernel | 8.1.11 | CVE-2026-133743 | 8.1.12 | 8.1.13 |
| symfony/mailer | 8.1.10 | CVE-2026-133751 | 8.1.12 | 8.1.12 |
| symfony/routing | 8.1.11 | CVE-2026-133746 | 8.1.12 | 8.1.12 |
Mismo major, sin saltos. `composer update <5 pkgs> --with-dependencies` en prototipo arrastra además symfony/http-foundation
8.1.13; resultado: `composer audit --locked` = "No security vulnerability advisories found", PHPStan nivel 8 sin errores,
`npm audit` 0.
Suite en prototipo (`~/.cache/deps-recordatorios-plan`, MariaDB 11 propio): Pest verde salvo `HookPreCommitConPhpExcluido*`
(ProcessTimedOutException: ejecuta el hook git en el prototipo, ambiental, no por las dependencias). Requiere en el entorno
`APP_KEY`, `WAITLIST_HASH_SALT` (>=16 chars), `DB_CONNECTION=mariadb` y DB (sin ellas cae a sqlite y fallan 8 tests de esquema/waitlist; con ellas pasan). No se leyó ni editó `.env`.

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias.

## Tarea 1 (composer)
Sin rojo: no cambia comportamiento.
1. `composer update symfony/html-sanitizer symfony/http-kernel symfony/mailer symfony/routing league/csv --with-dependencies --no-interaction`
   Esperado: league/csv 9.30.0, symfony/* 8.1.12/8.1.13. Solo deben cambiar `composer.lock` (y verificar con `git status` que
   `public/` y demás archivos publicados por los hooks post-update no quedan modificados; si lo están, `git checkout -- public`).
2. Verificación (MariaDB de test accesible; exportar APP_KEY, WAITLIST_HASH_SALT, DB_CONNECTION=mariadb, DB_HOST/PORT/USERNAME/PASSWORD del entorno de test):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G && php -d memory_limit=1G ./vendor/bin/pest'`
   Esperado: auditoría sin avisos, PHPStan `[OK] No errors`, Pest verde (los tests del hook pre-commit pueden agotar tiempo
   fuera del contenedor: si son los únicos rojos, repetir con `--exclude-group` o `--filter` que los omita y dejarlo anotado).
3. Commit: `git commit --only -m "chore(deps): symfony 8.1.12/13 y league/csv 9.30.0 cierran 5 avisos de composer audit" -- composer.lock`

## Tarea 2 (npm)
Sin cambios: `npm audit --package-lock-only --audit-level=moderate` da 0 vulnerabilidades. Ejecutar solo
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 2 'npm audit --package-lock-only --audit-level=moderate && npm ci && npm run build'`.
Sin commit (sin cambios).

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G && php -d memory_limit=1G ./vendor/bin/pest && npm audit --package-lock-only --audit-level=moderate && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance
- PR #33 (CI Xeon) y #34 (healthchecks): de otras sesiones.
- Acciones de GitHub Actions: no hay PR ni aviso; no se tocan.
- Subir versiones de laravel/framework, filament u otras dependencias sin aviso.
- Push, PR, CI y merges.

PLAN_LISTO
