# Plan: traer develop (c3fac55) a la rama del PR #143 de discapacidad-graneros

Rama `bugfix/claude-laravel-13441-20261128`, HEAD `0189ab8`, worktree `/home/cesar/ai-worktrees/discapacidad-graneros-laravel`.
**Solo local:** el commit de merge queda local; el arquitecto publica.

## Diagnóstico

- `origin/develop` = `c3fac55` trae el PR #131: `a39f475` (laravel-muni-ui 0.19.0 → 0.22.2, `composer.json`, `composer.lock`,
  `public/vendor/muni-ui/filament.css`, CHANGELOG, tabla del CLAUDE.md) y `ac3739d` (`tests/Feature/MuniUiAlDiaTest.php`).
- La rama trae Laravel 13.44.1, Livewire 4.4.10 y Filament 5.12.1 en `composer.lock`, los assets republicados y el
  arreglo del layout (`0189ab8`).
- `git merge-tree --write-tree --name-only HEAD origin/develop` da un único conflicto: `CLAUDE.md`, en la tabla
  «Versiones de ESTE repo» (líneas 220-229). Cada lado cambió filas distintas de la misma tabla y la fecha.
  `composer.lock` se fusiona sin marcadores, pero un merge textual del lock no recalcula el `content-hash` ni garantiza
  que el lock sea el que resolvería composer: por eso el lock no se toma del merge textual.

## Patrones de diseño (Refactoring Guru)

**No.** Es una integración de ramas (merge y regeneración del lock); no hay código nuevo que diseñar.

## Tarea 1 — merge de develop con el lock regenerado

1. Precondición: `git -c core.fsmonitor= status --short --untracked-files=no` vacío y `git rev-parse HEAD` = `0189ab8…`
   (si no, detenerse y escribir `bloqueo.md`).
2. `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin develop` y comprobar
   que `git rev-parse --short origin/develop` = `c3fac55` (si cambió, detenerse y escribir `bloqueo.md`).
3. `git -c core.fsmonitor= merge --no-ff --no-commit c3fac55`.
4. `CLAUDE.md`: resolver la tabla con la fecha `2026-11-29` y estas filas exactas, en este orden:
   `laravel/framework` `v13.44.1`, `livewire/livewire` `v4.4.10`, `filament/filament` `v5.12.1`,
   `bezhansalleh/filament-shield` `4.2.0`, `muni-graneros/laravel-muni-shared` `v1.24.0`, `muni-graneros/laravel-muni-ui` `v0.22.2`.
   Nada más del archivo cambia respecto de la resolución automática.
5. `composer.lock`: partir del de la rama (`git checkout 0189ab8 -- composer.lock`) y aplicar solo el cambio de develop con
   `COMPOSER_AUTH="$(...)" php85 dev26/composer/composer.phar update muni-graneros/laravel-muni-ui --with=muni-graneros/laravel-muni-ui:0.22.2 --no-scripts`
   (usa la misma receta de credenciales que los carriles deps-1129: el token de la cuenta muni-graneros va solo en esa
   orden, nunca exportado ni impreso). Luego `php85 artisan vendor:publish --tag=muni-ui-filament --force` y comprobar
   que `public/vendor/muni-ui/filament.css` quede idéntico al de `c3fac55` (`git diff --quiet c3fac55 -- public/vendor/muni-ui/filament.css`).
6. Commit del merge: `git -c core.fsmonitor= commit -m "Merge develop en bugfix/claude-laravel-13441-20261128: trae laravel-muni-ui 0.22.2 (#131)"`.

Verificaciones (cada una con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-develop 1 '<cmd>'`):
- Sin marcadores de conflicto: `bash -c '! git -c core.fsmonitor= grep -n -E "^(<<<<<<<|>>>>>>>) " -- .'` rc 0.
- `python3 -c` que lea `composer.lock` (`packages` y `packages-dev`) y exija: laravel/framework v13.44.1, livewire/livewire v4.4.10,
  filament/filament v5.12.1, muni-graneros/laravel-muni-ui v0.22.2, bezhansalleh/filament-shield 4.2.0.
- `php85 dev26/composer/composer.phar validate --no-check-publish` rc 0 (lock al día con composer.json).
- `~/bin/carga-segura disc-merge -- php85 vendor/bin/pest tests/Feature/MuniUiAlDiaTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php` en verde.
- `~/bin/carga-segura disc-merge -- php85 vendor/bin/phpstan analyse --memory-limit=2G` rc 0.
- `git diff --name-only c3fac55 HEAD` debe ser exactamente lo que la rama traía frente a develop (composer.lock, CLAUDE.md,
  public/{js,css,fonts}/filament/**, el override del layout, PoliticaDeContenido.php y los dos tests de Seguridad).

(Rutas relativas: `dev26/` = `/home/cesar/ai-worktrees/dev26/`; `php85` = el binario que ya usaron los carriles de hoy,
`/home/cesar/ai-worktrees/dev26/php85`.)

## Final

Registrar con `final`: phpstan rc 0 y el pest de la Tarea 1 en verde, y `git status --short --untracked-files=no` vacío.

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto). Cualquier otro paquete del lock. Editar tests.

PLAN_LISTO
