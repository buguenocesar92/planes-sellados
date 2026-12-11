# calidad-seguridad-b1: los tokens de la Headless API exigen un permiso propio que solo tiene `administrator`

Anexo de `calidad-seguridad`. Se sella aparte para no re-sellar el plan original. Mismo worktree
`~/ai-worktrees/hefesto-calidad-barrido`, misma rama `feature/calidad-barrido-20261201`. **Se construye encima de los
commits de `calidad-seguridad`** (Tarea 1 de ese plan: `HeadlessApiTokenPolicy`, `->authorize('create'/'update')` y
auditoría de emisión y revocación). Si al empezar `app/Policies/HeadlessApiTokenPolicy.php` no está commiteado en
`HEAD`, escribir `bloqueo.md` y parar.

Origen: hallazgo **B1** de la auditoría de portafolio-backend (`~/Dev/reports/personal/auditoria-hefesto-portafolio-backend-20261201.md`).
El recurso viene del scaffold. Plan de referencia del otro repo, solo de lectura:
`~/Dev/reports/personal/portafolio-backend-tokens-api-plan-20261201.md`. Allá no hay policy; acá sí, así que el
permiso se aplica en la policy.

## Reglas para el constructor (obligatorias)

- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Todo lo pesado (suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Antes de cada comando de tests: `source .superpowers/minimax/_base/env-tests.sh`. Ese entorno da la MariaDB efímera
  del carril en 127.0.0.1:18761, `APP_ENV=testing` y una APP_KEY desechable. No crear ni leer `.env`.
- Los tests de aceptación están en `.superpowers/minimax/calidad-seguridad-b1/aceptacion/` y se copian **literales** a
  `tests/Feature/`, con el mismo nombre y usando `cp`. `HeadlessApiTokenAutorizacionTest.php` **reemplaza** al que dejó
  `calidad-seguridad`: el permiso cambió de dueño. Si uno no se puede cumplir, se escribe `bloqueo.md` con la salida
  exacta, sin editar el test.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/`, `composer.*`, `phpstan.neon` ni `phpunit.xml`.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-b1 <N|final> [--rojo] '<comando>'`.

## Diagnóstico (sobre `calidad-seguridad` construido)

- `app/Policies/HeadlessApiTokenPolicy.php`: `viewAny`, `view`, `create` y `update` piden `view_any_headless_api_token`,
  `view_headless_api_token`, `create_headless_api_token` y `update_headless_api_token`. Son permisos de recurso que
  genera Shield y que la pantalla de Roles ofrece como casilla a cualquier rol. Además, «ver» y «emitir» quedan
  separados, cuando el encargo pide que todo el recurso sea de un solo permiso de administración.
- `database/seeders/RolesSeeder.php:53-63`: crea `access_panel_admin` y hace `$admin->syncPermissions([...])`.
  `syncPermissions` **quita** lo que no esté en la lista, así que un permiso dado solo por migración se perdería en la
  próxima siembra (`env:provision`). Por eso el permiso va en el seeder **y** en una migración de datos.
- `config/filament-shield.php:121-123`: `custom_permissions` solo tiene `access_panel_admin`.
- `config/filament-shield.php:96-98`: `resources.exclude` está vacío. Shield genera los permisos de recurso de los
  tokens y, con `policies.generate => true`, podría reescribir la policy.
- Auditoría:
  - `ListHeadlessApiTokens.php`, acción `issueToken`: `withProperties(['nombre'=>…, 'permisos'=>…])`, sin prefijo;
  - `HeadlessApiTokenResource.php:104-108`, revocación: `withProperties(['nombre'=>…])`, sin prefijo.
- `app/Models/HeadlessApiToken.php:77-83`: `token_prefix = 'hfs_'.substr($secret,0,4)` y el token en claro es
  `"{$prefix}_{$secret}"`. El prefijo solo no sirve para autenticarse; seguido de `_` ya es parte del secreto.
- El recurso tiene una sola página (`index`). No hay vista de detalle ni endpoint HTTP para emitir o revocar: la CLI
  `ManageHeadlessTokenCommand` es de operador y queda fuera.
- `tests/Feature/PoliciesCubrenTodoTest.php`: saca los permisos de cada policy con la regex `can\(\s*'([a-z_0-9]+)'`.
  Por eso la policy tiene que llamar `can('manage_headless_api_token')` con el **literal**, no con una constante. El
  conteo de policies (5) no cambia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Se cambia el permiso de una policy, se agrega una semilla y una migración de
  datos, y se suma un dato a la auditoría.

## Tarea 1: un solo permiso, `manage_headless_api_token`, solo para `administrator`

Archivos y cambios:

1. **`app/Policies/HeadlessApiTokenPolicy.php`**
   - `viewAny`, `view`, `create` y `update` devuelven `$authUser->can('manage_headless_api_token')`, con el literal en
     cada método.
   - Agregar `delete(AuthUser $authUser, HeadlessApiToken $token): bool`, con el mismo permiso.
   - Reescribir el docblock. Debe decir que todo el recurso (ver, emitir y revocar, que es `update`) es de
     administración. Debe nombrar el hallazgo B1 y decir quién tiene el permiso: `administrator`, por el seeder y la
     migración, y `super_admin`, por el Gate::before. Quitar el párrafo «OJO … shield:generate», porque el punto 4 lo
     resuelve.
2. **`database/seeders/RolesSeeder.php`**
   - `$permissions = ['access_panel_admin', 'manage_headless_api_token'];`
   - `$admin->syncPermissions(['access_panel_admin', 'manage_headless_api_token', ...$this->permisosDeAdministrador()]);`
   - Un comentario corto del porqué (B1).
   - El rol `user` no cambia.
3. **`config/filament-shield.php`**: `custom_permissions` pasa a `['access_panel_admin', 'manage_headless_api_token']`,
   un elemento por línea.
4. **`config/filament-shield.php`**: en `resources.exclude` va `\App\Filament\Resources\HeadlessApiTokenResource::class`
   (o con `use`), con un comentario. El recurso se gobierna por su permiso propio. Los permisos de recurso de Shield
   para él serían casillas que no abren nada en la pantalla de Roles, y `shield:generate` podría reescribir la policy.
   - Comprobar que `ConvencionPermisosPanelTest` sigue en verde: el recurso conserva su policy.
   - Si Shield 4 no admite excluir un recurso por esa clave (falla el test de aceptación de Shield), escribir
     `bloqueo.md` con la salida y no buscar otra vía.
5. **Migración nueva** `database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php`:
   ```php
   <?php

   declare(strict_types=1);

   use Illuminate\Database\Migrations\Migration;
   use Spatie\Permission\Models\Permission;
   use Spatie\Permission\Models\Role;
   use Spatie\Permission\PermissionRegistrar;

   // Auditoría 2026-12-01, B1: los tokens de la Headless API se gobernaban con permisos de lectura.
   // El permiso propio se da a `administrator` en las bases ya desplegadas: producción no siembra al
   // arrancar, y sin esto el administrador real perdería la pantalla de tokens. Nombre literal a
   // propósito: una migración no cambia de efecto si mañana se renombra una clase.
   return new class extends Migration
   {
       private const PERMISO = 'manage_headless_api_token';

       public function up(): void
       {
           // Primero la caché: findOrCreate la consulta antes que la base, y una caché viva de otra
           // base (migrate:fresh --database=…, despliegue con caché persistida) daba por existente un
           // permiso que no está y asignaba un id ajeno.
           app(PermissionRegistrar::class)->forgetCachedPermissions();

           $permiso = Permission::query()->firstOrCreate(['name' => self::PERMISO, 'guard_name' => 'web']);

           $administrador = Role::query()
               ->where('name', 'administrator')
               ->where('guard_name', 'web')
               ->first();

           // givePermissionTo no duplica: correrla dos veces deja una sola asignación.
           $administrador?->givePermissionTo($permiso);

           app(PermissionRegistrar::class)->forgetCachedPermissions();
       }

       public function down(): void
       {
           app(PermissionRegistrar::class)->forgetCachedPermissions();

           Permission::query()->where('name', self::PERMISO)->where('guard_name', 'web')->delete();

           app(PermissionRegistrar::class)->forgetCachedPermissions();
       }
   };
   ```
   Si PHPStan nivel 8 objeta algo, se permite el ajuste mínimo de tipos (variable intermedia, `instanceof`). Nada al
   baseline y **ningún `@phpstan-ignore`**.
6. **Auditoría con prefijo**: en las dos llamadas a `activity()` se agrega `'prefijo' => <token>->token_prefix` a
   `withProperties`.
   - En la emisión, es `$issued['token']->token_prefix`.
   - En la revocación, es `$record->token_prefix`.
   - Nunca `plainTextToken`, el hash ni `$prefix.'_'…`.
   - Ajustar los comentarios que hoy dicen «sin el token en claro ni su hash».
7. **`tests/Feature/PoliciesCubrenTodoTest.php`**: si el comentario de las líneas 153-156 cita un número de métodos
   revisados, actualizarlo al que dé la corrida. Ninguna otra línea.

Tests: copiar `aceptacion/HeadlessApiTokenAutorizacionTest.php` y `aceptacion/PermisoDeTokensHeadlessTest.php` a
`tests/Feature/`.

Verificación, primero en rojo (con los tests copiados y antes del cambio) y después en verde:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csb1-t1 -- php artisan test --compact tests/Feature/HeadlessApiTokenAutorizacionTest.php tests/Feature/PermisoDeTokensHeadlessTest.php
```
También en verde:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csb1-t1b -- php artisan test --compact tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/MigracionesPortablesTest.php tests/Feature/FronteraVpnEnAccionesLivewireTest.php
```

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-seguridad-b1 final`:
1. `bash -c 'for f in HeadlessApiTokenAutorizacionTest PermisoDeTokensHeadlessTest; do diff -q .superpowers/minimax/calidad-seguridad-b1/aceptacion/$f.php tests/Feature/$f.php || exit 1; done'` (exit 0).
2. `~/bin/carga-segura csb1-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
3. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csb1-suite -- php artisan test --compact'` (exit 0).
4. `./vendor/bin/pint --test` sobre los archivos tocados (exit 0).
5. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
6. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- app config database tests)"'` (exit 0): nada
   de este plan queda sin commitear.

## Fuera de alcance

- Borrar los permisos de recurso que Shield ya generó (`*_headless_api_token`) en instalaciones existentes: quedan
  inertes; la policy no los consulta.
- Auditar la CLI `ManageHeadlessTokenCommand` (operador con shell en el servidor).
- Dueño por token (columna `user_id`), vencimiento obligatorio y los demás hallazgos fuera de alcance de `calidad-seguridad`.
- portafolio-backend: lo construye dev-77.
- Riesgos que se anotan para el informe y no se corrigen acá (crítica del 1-dic):
  - **Escalada por la pantalla de Roles.** Quien tiene `update_role` puede marcar `manage_headless_api_token` en su
    propio rol, y quien gestiona usuarios puede dar `administrator`. Hoy solo `super_admin` está protegido
    (`EscaladaDeRolesTest`). Hace falta una regla de «no conceder lo que no se tiene», y es una tarea aparte.
  - **El token en claro pasa por la sesión.** La notificación persistente de la emisión lleva `plainTextToken` hasta que
    se muestra. Es anterior a este plan.
  - **El prefijo expone 4 caracteres del secreto** (`hfs_` más los primeros 4). Con 40 caracteres aleatorios el riesgo
    es aceptable. El comentario de la auditoría tiene que decirlo y no afirmar que el prefijo «no revela nada».
- Push y PR.

PLAN_LISTO
