Repo: hefesto-app-agencia-viajes
Estado inicial: `main` = `develop` = `aee983e` (un solo commit), sin CI propia. El `api/` no tenía `artisan` ni `public/index.php`, `composer install` no resolvía (`laravel/tinker` no admite Laravel 13) y no había lock. `npm install` en `web/` caía en arborist (`edgesOut`). Faltaba el `.gitignore` de `web/`. El código nunca se había ejecutado (docs/10).
Qué hice (rama `feature/api-y-web-construibles`, worktree `/home/cesar/Dev/ai-worktrees/construible-agencia-viajes`):
- API: versioné el esqueleto (`artisan`, `public/index.php`, `bootstrap/providers.php` con `AppServiceProvider` y `AuthServiceProvider`, `storage/`), quité `laravel/tinker` y generé el primer `composer.lock` con Composer 2.11.3 y PHP 8.4. `php artisan --version` → Laravel Framework 13.45.0.
- API, errores reales corregidos:
  - Sintaxis: seis migraciones sin el `;` que cierra la clase anónima, `function_describirDiferencias`, y el import de `Blueprint` que faltaba en asientos (a esa tabla además le faltaban los timestamps que el modelo escribe).
  - Modelos: faltaban `HasUuids` (Pago, ReservaEvento, BitacoraAcceso) y `HasFactory`, y `Usuario` no era `Authenticatable`.
  - Factories: el `tenant_id` apuntaba a otro modelo y cada padre nacía en otra agencia, así que la RLS lo rechazaba.
  - Bitácora: insertaba sin id y, al tragarse el error, abortaba la transacción que estaba auditando. Ahora genera el id y escribe en un punto de guardado propio.
  - El contexto de agencia sobrevivía a una transacción anidada. Ahora se repone el valor previo, solo en el camino feliz para no tapar errores.
  - El 409 de asientos salía como 500 por el tipo de retorno.
  - El listado de pagos incompletos usaba una política que exige una reserva concreta; agregué `listar`.
  - La semilla escribía sin contexto y ponía `creado_en` en una tabla que usa timestamps.
  - Pruebas: corregí errores propios (pasaban el escenario en vez de la reserva, contexto de la agencia equivocada, slug repetido, una aserción que no podía fallar) y la de UPDATE sobre una fila ajena (0 filas).
- Web: pasé a pnpm 11.25.0 con lockfile congelado, alineé `vue-router` ^5 con Nuxt 4.6, agregué `@types/node` y el `.gitignore`. Corregí TS7022/TS7024/TS7006 en el BFF con tipos explícitos (`Promise<unknown>`, `$fetch.raw<unknown>`); el typecheck pasó de 3 errores a 0. Sin `any`, `!` ni `@ts-ignore`. Alineé el Dockerfile con pnpm.
- CI nueva: igual que en almacén (gitleaks con sha256, API con PHP 8.4 y PostgreSQL 18.6 usando un rol sin BYPASSRLS, suite y migrate + `viajes:verificar-aislamiento` + seed, web con Node 22, agregador `CI listo`). Instala con `scripts/install-ci.sh`.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-agencia-viajes/pull/1 · release #2 https://github.com/Hefesto-spa/hefesto-app-agencia-viajes/pull/2
Merge develop: `a43d0a8`   Release main: `a9c2210`
CI: verde en el PR #1 (run 47666028442), en la release #2 (run 47666231137, más CodeQL) y en el push a `main` (run 47666407997, `a9c2210`). Local: `php artisan test` OK (45 pruebas, 119 aserciones); `viajes:verificar-aislamiento` → «Aislamiento entre agencias verificado correctamente.»; seed OK; `pnpm run typecheck` 0 errores; build OK.
Producción: no despliega. Solo hay `deploy/` con Docker Compose manual; no hay `imagen.yml` ni `RUTA_DESPLIEGUE`.
Qué quedó a medias:
- La imagen de producción no se construyó.
- La web no tiene pruebas propias.
- La columna `subjekt_authentik` tiene el nombre mal escrito, pero es coherente en todo el código. No la renombré porque sería un cambio de esquema fuera de este alcance.
- El comentario del BFF dice que el cuerpo se reenvía como texto, pero se usa `readBody`, que lo parsea. No lo toqué.
