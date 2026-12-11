# Plan: dependencias y CVE 28-nov (calify-fit-api)

Worktree: `~/ai-worktrees/deps-calify-fit-api`, rama `chore/deps-20261128` desde `origin/develop` (ef8de5f).
Verificador: `V='bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128'`.
Entorno de la suite: Pest necesita PostgreSQL (`sistema_test`, usuario `sistema`) y `pdo_pgsql`; el PHP del host no lo trae.
Sin `.env`: variables de entorno (`APP_KEY`, `DB_CONNECTION=pgsql`, `DB_HOST/PORT`, `REDIS_HOST`) y, si hace falta, el contenedor
`calify-fit-api-app:latest` con `--entrypoint sh` y `--network host`. No tocar `.env`.

**Regla obligatoria (Xeon): todo comando pesado (composer, npm install/ci, Pest, build, docker) va envuelto:**
`~/bin/carga-segura deps-calify-plan -- bash -c '<comando>'`. Los comandos de verificación `$V N '<cmd>'` también.

## Diagnóstico
`composer audit --locked` en la base: 7 avisos (los 5 del barrido más 2 que aparecen al auditar completo).

| Paquete | Aviso | Actual | Objetivo (verificado en prototipo) |
|---|---|---|---|
| league/csv | PKSA-kwst-yd6p-pksp | 9.28.0 | 9.30.0 (<9.28.1 y <9.29.1 afectados) |
| symfony/html-sanitizer | CVE-2026-133756 | v8.1.11 | v8.1.13 |
| symfony/http-kernel | CVE-2026-133743 | v8.1.11 | v8.1.13 |
| symfony/mailer | CVE-2026-133751 y CVE-2026-133755 | v8.1.10 | v8.1.12 (<8.1.12 afectado) |
| symfony/routing | CVE-2026-133746 y CVE-2026-133754 | v8.1.11 | v8.1.12 |

`composer update 'symfony/*' league/csv --with-dependencies` en el prototipo: 19 paquetes cambian (todos symfony/*, league/csv,
egulias/email-validator 4.0.5, masterminds/html5 2.12.0, polyfill-php85 1.44.0), sin saltos de major; `composer audit --locked` queda limpio.
`composer.json` no cambia (todo cae dentro de los rangos actuales; ni symfony ni league/csv están en `require`).

PR de dependabot:
| PR | Cambio | Clasificación |
|---|---|---|
| #41 | @playwright/test 1.65.0 -> 1.65.1 (e2e) | aplicable (patch; `tsc --noEmit` verde) |
| #42 | grupo dependencias-menores: driver.js 1.12.1 -> 1.14.0, motion 14.13.0 -> 14.14.0 (raíz) | aplicable (minors; `npm run build` verde) |
| #43 | marked 18.2.0 -> 18.2.1 (e2e) | aplicable (patch; typecheck verde) |

`npm audit --package-lock-only --audit-level=moderate`: 0 vulnerabilidades en raíz y en e2e (antes y después).
El grupo #42 trae solo minors (driver.js, motion); no arrastra majors (laravel-permission 7->8 y similares no aparecen aquí; en el lock ya está 7.4.2 y NO se toca).
Acciones de `.github/workflows`: todas ya fijadas por SHA de 40 caracteres; no hay tarea de acciones.
Nota: existe `marked` 18.3.0, pero el PR pide 18.2.1; se aplica 18.2.1 (alcance del PR).

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias.

## Tarea 1: composer (CVE symfony y league/csv)
Sin rojo: no cambia comportamiento.
```
cd ~/ai-worktrees/deps-calify-fit-api
composer update 'symfony/*' league/csv --with-dependencies --no-interaction --no-scripts
```
(`--no-scripts` evita `vendor:publish`/`filament:upgrade` y que `post-update-cmd` reescriba `core.hooksPath`; no toques `.githooks/`.)
Esperado: solo cambian `composer.lock` (los 19 paquetes de arriba); `git diff --stat` no toca `composer.json`.
Verificación: `$V 1 '<cmd>'` con cmd =
`composer audit --locked && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && php -d memory_limit=1G ./vendor/bin/pest --exclude-group=lento`
(con el entorno de BD descrito arriba; Pest debe dar el mismo resultado que la base: ver «Fuera de alcance»).
Salida esperada: `No security vulnerability advisories found`, pint `passed`, PHPStan `[OK] No errors`.
Commit: `git commit --only -m "chore(deps): symfony 8.1.12/13 y league/csv 9.30.0 cierran 7 avisos de composer" -- composer.lock`

## Tarea 2: npm raíz (grupo dependencias-menores, PR #42)
Sin rojo: no cambia comportamiento.
```
npm install driver.js@1.14.0 motion@14.14.0
```
Esperado: `package.json` pasa a `^1.14.0` y `^14.14.0`; cambia `package-lock.json`.
Verificación: `$V 2 'npm audit --package-lock-only --audit-level=moderate && npm run build'` (build termina con `built in`).
Commit: `git commit --only -m "chore(deps): driver.js 1.14.0 y motion 14.14.0 (PR #42)" -- package.json package-lock.json`
(`npm run build` escribe `public/build`; si queda sin seguimiento no se commitea.)

## Tarea 3: npm e2e (PR #41 y #43)
Sin rojo: no cambia comportamiento.
```
cd e2e && npm install @playwright/test@1.65.1 marked@18.2.1
```
Esperado: `e2e/package.json` pasa a `^1.65.1` y `^18.2.1`; cambia `e2e/package-lock.json`.
Verificación: `$V 3 'cd e2e && npm audit --package-lock-only --audit-level=moderate && npm run typecheck'`
(los specs de Playwright necesitan la app arriba: se ejecutan en el CI, no aquí).
Commit: `git commit --only -m "chore(deps): @playwright/test 1.65.1 y marked 18.2.1 en e2e (PR #41 y #43)" -- e2e/package.json e2e/package-lock.json`

## Verificación final
`$V final 'composer audit --locked && (cd . && npm audit --package-lock-only --audit-level=moderate) && (cd e2e && npm audit --package-lock-only --audit-level=moderate && npm run typecheck) && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && php -d memory_limit=1G ./vendor/bin/pest --exclude-group=lento && npm run build && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Salida 1 de los escáneres = hallazgo alto: corregir. Los PR #41, #42 y #43 quedan superados al mergear esta rama (dependabot los cierra solo; no cerrarlos a mano).

## Fuera de alcance
- Push, PR, CI, merges y cierre de PR de dependabot.
- `marked` 18.3.0 (el PR pide 18.2.1) y cualquier major.
- `composer.json` (sin cambios de rangos) y `.githooks/`.
- Grupo `@group lento` de Pest (exige npm en el PATH y la red de CI).
- Fallos de Pest ya presentes en la base por el entorno local (sin `.env`, MariaDB, Docker anidado, permisos): la regla es que el conjunto de fallos NO cambie respecto de la base (`origin/develop`), medido con el mismo comando; en el CI con servicios reales debe quedar verde.

PLAN_LISTO
