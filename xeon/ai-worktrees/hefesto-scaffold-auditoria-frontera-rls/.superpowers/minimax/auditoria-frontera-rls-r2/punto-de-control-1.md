# PUNTO DE CONTROL 1 — auditoria-frontera-rls-r2 (constructor, 10-dic)

## Preparación
1. `composer install`: hecho por el arquitecto (no repetido). Vendor medido: laravel/framework v13.45.0 (`d511e1f`),
   livewire/livewire v4.4.10 (`33bd7d1`), filament/actions v5.12.4 (`cd32715`).
2. `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
3. `git status --porcelain` al empezar: vacío (nada versionado cambió).
4. Trampas re-comprobadas en el vendor del lock:
   - `memo.route` (razón de la Tarea 0): `vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:101-103`
     (`extractRequestContextFromSnapshot`: `abort(404)` si falta `memo.route` o no es array/null) y `:110`
     (`$this->routeContext = $snapshot['memo']['route']`).
   - `Str::before`: mismo archivo `:238`, `return Str::before($value, ':') == $iValue;` (en `filterMiddlewareByPersistentMiddleware`, `:225-243`).
   - Grupo `filament.actions`: `vendor/filament/actions/routes/web.php:10` (`Route::middleware(['filament.actions', AuthenticateDownload::class])`)
     y su definición `vendor/filament/actions/src/ActionsServiceProvider.php:35` (`middlewareGroup('filament.actions', ['web'])`).
   - `AuthenticateDownload`: `vendor/filament/actions/routes/web.php:4,10`; clase en
     `vendor/filament/actions/src/Http/Middleware/AuthenticateDownload.php:13`, `implements AuthenticatesRequests`;
     hace `abort_unless(auth(...)->check(), 401)`. Queda en la lista de middleware de la ruta, DESPUÉS del grupo
     `filament.actions` (= `web`). Pero el router ordena por prioridad
     (`vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php:103-115`: `AuthenticatesRequests` en `:109`,
     antes que `SubstituteBindings` en `:113`; `bootstrap/app.php` no redefine la prioridad), así que
     **`AuthenticateDownload` corre antes que `SubstituteBindings`**.

## Código esperado del caso 8 en el rojo
**500.** El caso 8 hace `actingAs(...)` con sesión verificada: `AuthenticateDownload` ve `auth()->check() === true`
y deja pasar (no da 401); luego `SubstituteBindings` busca el `Export` 999999 en la tabla `exports`, que no existe en
el scaffold → 500. El 401 solo aparecería sin usuario autenticado.

## Commits
- `90995e96` test(seguridad): la frontera VPN en acciones Livewire fija memo.route, como exige Livewire 4.4.10; sin eso el rojo era un 404
  (Tarea 0: `$ruta =` en el `match` y `$snapshot['memo']['route'] = ['uri' => ..., 'domain' => ...]` con sus dos líneas de comentario).
- Sobre `origin/develop`, sin merges: `90995e96`, `74023480`, `6bf2f70a` (lo que exige el punto 1 del PUNTO DE CONTROL 1).

## Verificaciones
- Congelado (paso 2 de la Tarea 0): `diff -u` de `/tmp/frontera-r2/frontera.php` y `/tmp/frontera-r2/rls.php` contra
  los dos tests: ambos vacíos (exit 0).
- `verificar.sh … 0 'php -l tests/Feature/FronteraVpnDelBackofficeTest.php'` → exit 0.
- `./vendor/bin/pint --test tests/Feature/FronteraVpnDelBackofficeTest.php` → `passed`.
- Rojo local T3: `verificar.sh … 3 --rojo '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/RlsDelMvpSupabaseTest.php'`
  → `tarea=3 rojo=1 exit=1`: 3 fallidos (los tres del dataset: `records_select_member`, `records_update_owner`,
  `records_delete_owner`, «no exige membresía»), 1 omitido (PostgreSQL, sin `PORTABILIDAD_PGSQL_HOST`).
- `git status --porcelain` al cerrar: vacío.

## Pendiente (Fase V, tras el orquestador)
Implementación de T1, T2 completa, implementación de T3, Verificación final 1-4. Sin push, sin `gh`, sin docker.

## Orquestador (10-dic)
Push de 90995e96 a bugfix/claude-auditoria-frontera-rls (PR #191). Registrados `tarea=1 --rojo` y `tarea=3 --rojo` con ci-github.sh: 13 checks, 2 no verdes (Pint + Pest, CI listo). `--log-failed` del run 48632401184: el paso Pest falla solo en FronteraVpnDelBackofficeTest (7 casos: persistente, acción Livewire, segundo factor, onboarding, subida/previsualización, descargas, invariante) y RlsDelMvpSupabaseTest (4). Fase V autorizada.
