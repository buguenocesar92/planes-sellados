# Plan deps-20261128 — hefesto-laravel-shared

## Diagnóstico
- Base: `origin/develop` 9681df1. Paquete Composer, `composer.lock` ignorado (`.gitignore:3`): no hay lockfile que commitear.
- Prototipo (`~/.cache/deps-hefesto-laravel-shared-plan`): `composer update` + `composer audit` = «No security vulnerability advisories found»;
  Pint OK, PHPStan sin errores, Pest 617 passed / 14 skipped. No hay avisos CVE/GHSA ni parches/menores pendientes que cerrar.
- Único PR aplicable: #8 (grupo actions): `actions/checkout@v4` → `@v7` en `.github/workflows/ci.yml` líneas 17, 60, 121
  (tres jobs). `v7` existe (`gh api repos/actions/checkout/git/ref/tags/v7` → 3d3c42e5aac5ba805825da76410c181273ba90b1). El repo usa tags, no SHA: se mantiene el estilo (`@v7`).

| PR | Cambio | Clasificación |
|----|--------|---------------|
| #8 | actions/checkout 4→7 | **aplicable** (Tarea 1) |
| #9 | spatie/laravel-activitylog `^4.12` → `^4.12 \|\| ^5.0` | **major: decisión de César** (fuera de alcance) |
| #10 | spatie/laravel-permission (dev) `^7.0` → `^7.0 \|\| ^8.0` | **major: decisión de César** (fuera de alcance) |

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias.

## Tarea 1 — acciones de GitHub (checkout v4 → v7)
Sin rojo: no cambia comportamiento.
1. `sed -i 's#actions/checkout@v4#actions/checkout@v7#' .github/workflows/ci.yml` (3 ocurrencias; no tocar nada más).
2. Verificación:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 '! grep -n "checkout@v4" .github/workflows/ci.yml && test "$(grep -c "actions/checkout@v7" .github/workflows/ci.yml)" = 3 && composer update --no-interaction --no-progress && composer audit --no-dev && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && ./vendor/bin/pest'`
   Esperado: sin `@v4`, 3 `@v7`, audit «No security vulnerability advisories found», Pint passed, PHPStan `[OK] No errors`, Pest `617 passed, 14 skipped`.
   (`composer.lock` está ignorado y `vendor/` también: no se commitean.)
3. Commit: `git commit --only -m "ci: actions/checkout v4 a v7 (PR #8); sin cambio de comportamiento del paquete" -- .github/workflows/ci.yml`

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'composer update --no-interaction --no-progress && composer audit --no-dev && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && ./vendor/bin/pest && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
(No usar `composer audit --locked`: no hay lockfile versionado. No levantar contenedores: `test:mariadb`/`test:pgsql` quedan para la publicación de versión.)

## Fuera de alcance
- **#9 activitylog ^5 — major: decisión de César.** `5.0.0` («v5: PHP 8.4+, Laravel 11+, modernized API»; release sin más notas; última 5.1.5). Prototipo con `^4.12 || ^5.0`:
  resuelve 5.1.5 y la suite cae: **10 fallos** (607 passed). `activity_log` ya no se crea sola (`TestbenchDescribeElSistemaTest` espera la tabla),
  y fallan `AuditoriaEsObligatoriaTest` y los 8 de `LimpiarDatosOperativosCommandTest`. Requiere adaptar migración/código en `src/Auditoria`, `Privacidad/Bitacora`,
  `LimpiarDatosOperativosCommand`, `HefestoSharedServiceProvider`. Además ampliar la restricción afecta a 5 consumidores que fijan `^4.12` (ver abajo).
  `--prefer-lowest` se queda en 4.12.0 y no prueba nada de #9: cae entero (156 failed) por el resto del mínimo (Laravel 12.8 + testbench 10.2 + pest 4.0.0: `PHPUnit ErrorHandler::enable()` sin argumentos), problema preexistente e independiente de activitylog/permission.
- **#10 permission ^8 (dev) — major: decisión de César.** Prototipo con `^7.0 || ^8.0`: resuelve 8.5.1 y la suite pasa igual: 617 passed / 14 skipped,
  PHPStan y Pint sin cambios. `--prefer-lowest` (permission 7.0.0) cae por la misma razón ajena (framework/testbench/pest mínimos), no por permission. Es solo require-dev (no afecta consumidores), pero queda a decisión de César por ser major.
- Cualquier cambio en `composer.json`, `src/`, `tests/`, `.githooks/`.

PLAN_LISTO
