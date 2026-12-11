# Plan md-sync-integra — integrar origin/develop en feature/md-sync

Worktree `~/ai-worktrees/hefesto-md-sync` · rama `feature/md-sync` · base `3bf22d1`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

`origin/develop` avanzó (#144 cierres-aceleracion con StateMachine y ChileProvider, #147, #150). `git merge-tree` da
conflicto en tres archivos del paquete PHP. Lo leí en los dos lados; en los tres casos se conservan ambos:

1. `packages/hefesto-php/src/Core/NucleoServiceProvider.php`
   - develop: `use Faker\Generator;`, `use Hefesto\Testing\Faker\ChileProvider;`, la llamada
     `self::registerChileFaker($this->app);` al final de `register()` y el método estático `registerChileFaker(...)`.
   - md-sync: los `use` de Sync (`SyncBatchProcessor`, `SyncEntityRegistry`, `SyncPruneCommand`, `SyncThrottle`,
     `RateLimiter`, `Command`, `Gate`, `LoggerInterface`), el bloque de enlaces de Sync en `register()` (mergeConfigFrom,
     singletons, callAfterResolving del RateLimiter) y en `boot()` los `publishes`/`publishesMigrations`/`commands`.
   - Resolución: todos los `use` de ambos lados en orden alfabético; en `register()`, después del `singletonIf` de
     StepUpMfaGate, primero el bloque de Sync y después `self::registerChileFaker($this->app);`; el método
     `registerChileFaker` queda entre `register()` y `boot()`; `boot()` con lo de md-sync.
2. `packages/hefesto-php/phpstan.neon`: `paths` queda `src`, `config`, `database`, `tests/StateMachine/Fixtures` y el
   comentario + `tests/Declarativo/Filament/Fixtures`.
3. `packages/hefesto-php/composer.json`:
   - `require-dev` con `fakerphp/faker` de develop.
   - `suggest` con cuatro claves: `fakerphp/faker` (texto de develop), `filament/filament` (texto NUEVO de develop),
     `hefesto/laravel-shared` (igual en ambos) y `laravel/framework` (texto de md-sync).
   - `autoload.psr-4` con `Hefesto\\StateMachine\\` y `Hefesto\\Testing\\` de develop.
   - El paquete no tiene `composer.lock` versionado: no se crea ninguno.

Si al fusionar aparece algún conflicto distinto de estos tres, documentarlo en `bloqueo.md` con los dos lados y no
inventar la resolución.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una integración de ramas sin código nuevo.

## Tarea 1 — merge y resolución

`git fetch origin && git merge --no-ff origin/develop -m "Integra develop en feature/md-sync"`, resolver los tres
archivos como dice el diagnóstico y commitear el merge (mensaje en español, sin atribución a IA).

Verificación (primero `cd packages/hefesto-php && composer install --no-interaction --no-progress` si el vendor del
paquete no tiene `fakerphp/faker`):
- `bash $S/verificar.sh md-sync-integra 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
- `bash $S/verificar.sh md-sync-integra 1 'git merge-tree --write-tree origin/develop HEAD >/dev/null'`
- `bash $S/verificar.sh md-sync-integra 1 '! git grep -nE "^(<<<<<<<|>>>>>>>|=======$)" -- packages'`

## Tarea final

- `bash $S/verificar.sh md-sync-integra final 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Sin push.

## Fuera de alcance

- Cualquier cambio de comportamiento; archivos fuera de los tres en conflicto (salvo lo que el merge trae solo);
  `vendor/`.

PLAN_LISTO
