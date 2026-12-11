# seg-deps-menores — dependencias al día dentro de sus restricciones (sin mayores)

Rama `feature/deps-menores-20261129` desde `origin/develop` @ `59442a3e`. Sin push (lo hace el arquitecto).

## Diagnóstico

- CVE: `composer audit --locked` y `npm audit --package-lock-only` (raíz y `e2e/`) en `59442a3e`: **0 avisos**. Las alertas de Dependabot y code scanning están deshabilitadas en el repo (silenciadas a propósito), sin PRs de Dependabot abiertas.
- `composer outdated --direct --locked`, solo los que caben en la restricción actual de `composer.json` (marcados `!`):
  filament/filament y filament/upgrade 5.11.3→5.12.1, inertiajs/inertia-laravel 3.7.0→3.8.0, laravel/framework 13.42.0→13.44.1,
  horizon 5.50.1→5.52.0, octane 2.24.0→2.26.0, pail 1.2.7→1.3.0, pennant 1.26.0→1.28.0, pint 1.32.1→1.32.3,
  reverb 1.12.0→1.14.0, sail 1.69.0→1.71.0, sanctum 4.3.3→4.5.0, tinker 3.0.2→3.2.0, sentry/sentry-laravel 4.29.0→4.31.0,
  spatie/laravel-backup 10.4.0→10.5.0, spatie/laravel-csp 3.31.1→3.32.0, spatie/laravel-health 1.41.0→1.42.0, tightenco/ziggy 2.6.5→2.7.0.
- npm (raíz), lock contra «wanted» del rango actual: @inertiajs/react y @inertiajs/vite 3.7.1→3.11.0, @tailwindcss/vite y tailwindcss 4.3.3→4.3.5,
  @tanstack/react-table 9.2.4→9.3.1, autoprefixer 10.5.4→10.7.1, driver.js 1.4.0→1.14.0, laravel-echo 2.4.0→2.6.3, maplibre-gl 6.9.0→6.20.0,
  motion 13.1.0→13.5.1, postcss 8.5.26→8.5.34, react y react-dom 19.3.0→19.3.1, vite 7.3.7→7.3.8, ziggy-js 2.6.4→2.7.0.
- Trampa conocida: un `composer update` amplio arrastra mayores por dependencias transitivas (pasó con laravel-permission 7→8). Por eso se actualiza la LISTA y se audita el diff del lock.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es mantenimiento de dependencias, sin código nuevo.

## Tarea 1 — Composer: menores y parches dentro de las restricciones

1. `composer update <la lista de arriba> --with-dependencies --no-interaction` (NO `--with-all-dependencies`, NO `composer update` sin lista). No editar restricciones de `composer.json`.
2. Auditar el diff de `composer.lock`: listar cada paquete cuyo número MAYOR cambió (incluidas transitivas). Si hay alguno, revertir ese paquete con `composer update <paquete>:<versión anterior exacta>` o excluirlo, y reportarlo. Ninguna mayor entra en este carril.
3. `composer audit --locked` → 0 avisos.
4. Si `php artisan filament:upgrade` o publicar assets (`php artisan filament:assets`, `vendor:publish --tag=laravel-assets`) cambian archivos versionados, incluirlos en el commit.

Verificación (desde la raíz del worktree, todo lo pesado por carga-segura):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-deps-menores 1 '~/bin/carga-segura seg-deps-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-deps-20261129'` (suite completa verde)
- `verificar.sh seg-deps-menores 1 '~/bin/carga-segura seg-deps-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-deps-menores 1 'composer audit --locked'`
Commit: `git commit --only -m "deps(composer): menores y parches al día (Laravel 13.44, Filament 5.12, …)" -- composer.lock [archivos publicados]`.

## Tarea 2 — npm: al «wanted» del rango actual

1. `npm update` en la raíz (respeta los rangos de `package.json`; no editar `package.json`). Auditar el diff de `package-lock.json`: ninguna mayor nueva en dependencias directas; reportar las transitivas mayores si aparecen.
2. `npm audit --package-lock-only` → 0.
3. `e2e/`: no se toca (está al día).

Verificación:
- `verificar.sh seg-deps-menores 2 'npm ci && npm run build'`
- `verificar.sh seg-deps-menores 2 'npx vitest run resources/app-terreno && npx tsc --noEmit'`
- `verificar.sh seg-deps-menores 2 'npm audit --package-lock-only'`
Commit: `git commit --only -m "deps(npm): menores y parches al día dentro de sus rangos" -- package-lock.json`.

## Verificación final

`verificar.sh seg-deps-menores final` con: la suite Pest completa (como en la Tarea 1), PHPStan, `npm run build`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Mayores: pestphp/pest 4→5, pest-plugin-livewire 4→5, phpunit 12→13, vite 7→8, @vitejs/plugin-react 5→6, laravel-vite-plugin 2→3, motion 13→14 (carril aparte).
- PHP 8.6 (depende de la imagen base muni-php-runtime).
- Restricciones de `composer.json` / `package.json`, Gradle/Android, código de la app.
- Push, PR, merge.

## Crítica del plan

Plan mecánico (actualización de lockfiles dentro de restricciones); se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
