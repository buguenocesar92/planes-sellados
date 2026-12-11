# calidad-seguridad: barrido de seguridad del núcleo de hefesto-scaffold

Rama `feature/calidad-barrido-20261201` (worktree `~/ai-worktrees/hefesto-calidad-barrido`, base `origin/develop` @ a62d497a).
Zona sensible: policies, middleware, rutas. Informe de hallazgos completo en
`~/Dev/reports/personal/hefesto-scaffold-calidad-hallazgos.md`.

## Reglas para el constructor (obligatorias)

- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, ni editar
  `~/bin/carga-segura` ni `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y lo rechaza.
- Todo lo pesado (suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Antes de cada comando de tests: `source .superpowers/minimax/_base/env-tests.sh` (MariaDB efímera propia del carril en
  127.0.0.1:18761; APP_KEY desechable). No crear ni leer `.env`. No usar otra base.
- Los tests de aceptación están en `.superpowers/minimax/calidad-seguridad/aceptacion/`. Se copian **literales** a
  `tests/Feature/` (mismo nombre de archivo) con `cp`, sin cambiar una línea. La revisión los compara con `diff`.
  Si uno es imposible de cumplir, escribir `bloqueo.md` con el motivo exacto; no editarlo.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con
  `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/`, `composer.json`, `composer.lock` ni `phpstan.neon` (PHPStan nivel 8 sin baseline nuevo
  ni `ignoreErrors` nuevos).
- Registrar cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad <N|final> [--rojo] '<comando>'`.

## Diagnóstico

Hallazgos de la auditoría (ninguno alto; los medios y bajos con arreglo barato entran acá):

- **S1 (media): tokens de la API headless sin policy propia.**
  - `app/Filament/Resources/HeadlessApiTokenResource.php:42-45`: `canViewAny()` reutiliza `view_any_user`.
  - `HeadlessApiTokenResource.php:86-100`: la acción `revoke` no autoriza nada.
  - `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:23-53`: `issueToken` tampoco.
  - No existe `app/Policies/HeadlessApiTokenPolicy.php`. Cualquier rol con `view_any_user` emite tokens `write:cms` y revoca
    el de Astro. Emitir y revocar no deja rastro en la auditoría.
- **S2 (media): la frontera VPN del panel no cubre las acciones Livewire.**
  - `app/Providers/Filament/AdminPanelProvider.php:211-212`: `EnsureVpnOrTunnelAccess::class.':admin'` está en el middleware
    del panel.
  - `app/Providers/AppServiceProvider.php:241`: `Livewire::addPersistentMiddleware([...])` no la incluye.
  - Livewire 4.4.8 (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:171-210`) reaplica
    en `/livewire-*/update` solo los middleware de la ruta original cuya clase (sin `:param`) esté en la lista persistente,
    y lo hace sobre un request que conserva `REMOTE_ADDR`. Sin declararla, una sesión válida fuera de la VPN opera el panel.
- **S4 (baja): escritura de la API sin manejo de errores de integridad.**
  - `app/Http/Controllers/Api/V1/AutoFilamentApiController.php:216-219` (`store`) y `:249-251` (`update`): una
    `QueryException` por NOT NULL o UNIQUE sale como 500.
- **S7 (info, bug funcional): nombre de permiso de Shield v3.**
  - `app/Http/Controllers/OnboardingController.php:35` y `:132` preguntan por `view_any_onboarding::tour`; desde
    `database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php` es `view_any_onboarding_tour`.
- **Caminos de error de tokens sin prueba:** solo `insufficient_scope` y `network_restricted` tienen test
  (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:71-104`: `unauthenticated`, `invalid_token`, `ip_not_allowed`).

PHPStan nivel 8 de la base: `[OK] No errors`, exit 0, sin baseline (`.superpowers/minimax/_base/phpstan.txt`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son arreglos de causa puntuales (una policy de Laravel, una entrada en
  una lista de middleware, un `try/catch` y un nombre de permiso), no hay tres casos de variación ni acoplamiento probado.

## Tarea 1: policy propia para los tokens headless, acciones autorizadas y auditadas (S1)

Archivos:
- Nuevo `app/Policies/HeadlessApiTokenPolicy.php` (descubrimiento automático: el modelo está en `App\Models`).
- `app/Filament/Resources/HeadlessApiTokenResource.php`.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`.
- Test: `tests/Feature/HeadlessApiTokenAutorizacionTest.php` (copia literal de `aceptacion/`).
- `tests/Feature/PoliciesCubrenTodoTest.php`: la policy nueva sube el conteo. Cambio exacto en la línea 106:
  `toHaveCount(4, ` → `toHaveCount(5, `, y en el comentario de las líneas 153-156 «hoy quedan 74 con las cuatro
  policies locales» → «hoy quedan 82 con las cinco policies locales» (4 métodos × 2 revisiones más). Nada más en ese archivo.

Contrato:
- `HeadlessApiTokenPolicy`, con el estilo de `app/Policies/SolicitudPolicy.php` (`HandlesAuthorization`,
  `Illuminate\Foundation\Auth\User as AuthUser`), exactamente estos métodos y permisos (los nombres los genera Shield v4
  con `snake` y `_`; `PoliciesCubrenTodoTest` los recorre por reflexión):
  - `viewAny(AuthUser)` → `can('view_any_headless_api_token')`
  - `view(AuthUser, HeadlessApiToken)` → `can('view_headless_api_token')`
  - `create(AuthUser)` → `can('create_headless_api_token')`
  - `update(AuthUser, HeadlessApiToken)` → `can('update_headless_api_token')` (revocar es actualizar)
- Quitar el override `canViewAny()` del recurso: Filament usará la policy.
- Docblock de la policy: una línea que avise que `config/filament-shield.php` tiene `policies.generate`/`merge` en
  `true`, así que `shield:generate` sin `--option=permissions` la reescribiría con 12 métodos y cambiaría el conteo de
  `PoliciesCubrenTodoTest`.
- `issueToken`: `->authorize('create')` (Filament antepone el modelo del recurso; oculta y bloquea sin permiso). Al emitir:
  ```php
  activity()
      ->causedBy(auth()->user())
      ->performedOn($issued['token'])
      ->event('token_emitido')
      ->withProperties(['nombre' => $name, 'permisos' => $abilities])
      ->log('emitió un token de la API headless');
  ```
- `revoke`: `->authorize('update')` (Filament antepone el `$record`) además del `visible` actual. Al revocar, `activity()` igual con `->event('token_revocado')`, `withProperties(['nombre' => $record->name])`
  y `->log('revocó un token de la API headless')`.
- Las propiedades de la auditoría **nunca** llevan el token en claro, `token_prefix` ni `token_hash`.
- No cambiar `RolesSeeder` ni `SOLO_SUPER_ADMIN`: los permisos de recurso no los recibe `administrator`; quedan para
  super_admin (Gate::before) o para el rol al que César se los delegue.

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-t1 -- php artisan test --compact tests/Feature/HeadlessApiTokenAutorizacionTest.php
```
Primero con `--rojo` antes del código (falla: no existe la policy), después en verde: 5 pruebas pasan. Además en verde:
`tests/Feature/PoliciesCubrenTodoTest.php` y `tests/Feature/NingunPermisoHuerfanoTest.php`.

Criterios: los 5 tests pasan; `PoliciesCubrenTodoTest` incluye la policy nueva (5 policies) y pasa.

## Tarea 2: la frontera VPN del panel también en las acciones Livewire (S2)

Archivos:
- `app/Providers/AppServiceProvider.php` (la llamada `Livewire::addPersistentMiddleware([...])` de la línea ~241).
- Test: `tests/Feature/FronteraVpnEnAccionesLivewireTest.php` (copia literal).

Contrato: agregar `EnsureVpnOrTunnelAccess::class` (sin `:admin`: Livewire compara la clase con `Str::before($value, ':')`
y reaplica la entrada de la ruta original, con su parámetro) a la lista persistente, con un comentario corto del porqué
en el estilo de los vecinos. No mover ni quitar `EnsureVpnOrTunnelAccess::class.':admin'` de `AdminPanelProvider`.

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-t2 -- php artisan test --compact tests/Feature/FronteraVpnEnAccionesLivewireTest.php tests/Feature/MfaProtegeAccionesTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/VidaDeSesionTest.php
```
Rojo antes (`--rojo` solo con el archivo nuevo: fallan «persistente» y «desde fuera de la VPN»), verde después.

Criterios: 4 tests nuevos en verde; los de MFA, frontera y sesión siguen verdes.

## Tarea 3: escrituras inválidas de la API responden 422 (S4)

Archivos:
- `app/Http/Controllers/Api/V1/AutoFilamentApiController.php` (`store` y `update`).
- Test: `tests/Feature/HeadlessApiEscrituraInvalidaTest.php` (copia literal).

Contrato:
- Envolver `create(...)` en `store` y `fill(...)->save()` en `update` en un `try/catch (QueryException $e)`.
  Es un dato inválido —y se responde 422— si el SQLSTATE (`$e->errorInfo[0] ?? ''`) empieza con `23` (integridad:
  NOT NULL, UNIQUE, FK; incluye `UniqueConstraintViolationException`; así lo da PostgreSQL) o con `22` (dato fuera de
  rango o demasiado largo), **o** si el código del motor (`(int) ($e->errorInfo[1] ?? 0)`) es `1364`
  (`ER_NO_DEFAULT_FOR_FIELD`: MariaDB en modo estricto, que Laravel activa, reporta el NOT NULL ausente con SQLSTATE
  `HY000`, no `23xxx`). En ese caso responder:
  ```php
  return response()->json([
      'error' => 'invalid_payload',
      'message' => 'El registro no cumple las restricciones del recurso (campo obligatorio ausente o valor duplicado).',
  ], 422);
  ```
  Cualquier otra `QueryException` se relanza (`throw $e;`): no se tapan fallas de infraestructura.
- En `update`, si falla, el registro no queda modificado en BD (el `save()` no se completó); no hace falta transacción.
- La respuesta no incluye `$e->getMessage()` ni nada del SQL. Un método privado compartido para no duplicar.

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-t3 -- php artisan test --compact tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessListaPermitidaTest.php
```
Rojo antes con el archivo nuevo (500 en vez de 422), verde después.

Criterios: 5 tests nuevos en verde; los de la API existentes siguen verdes.

## Tarea 4: nombre de permiso v4 en el onboarding (S7) y sus caminos de error

Archivos:
- `app/Http/Controllers/OnboardingController.php:35` y `:132`: `view_any_onboarding::tour` → `view_any_onboarding_tour`.
- Test: `tests/Feature/OnboardingPermisoDelegadoTest.php` (copia literal).

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-t4 -- php artisan test --compact tests/Feature/OnboardingPermisoDelegadoTest.php tests/Feature/OnboardingControllerTest.php tests/Feature/OnboardingXssTest.php tests/Feature/PoliciesDeOnboardingTest.php
```
Rojo antes con el archivo nuevo, verde después.

## Tarea 5: caminos de error de los tokens con prueba (cobertura)

Archivos: `tests/Feature/HeadlessTokenRechazosTest.php` (copia literal). No cambia código de `app/`: estas pruebas deben
pasar con el código actual. Si alguna falla, es un bug real: escribirlo en `bloqueo.md` con la salida exacta, no tocar el test.

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-t5 -- php artisan test --compact tests/Feature/HeadlessTokenRechazosTest.php
```
Verde: 9 pruebas.

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-seguridad final`:
1. `bash -c 'for f in HeadlessApiTokenAutorizacionTest FronteraVpnEnAccionesLivewireTest HeadlessApiEscrituraInvalidaTest OnboardingPermisoDelegadoTest HeadlessTokenRechazosTest; do diff -q .superpowers/minimax/calidad-seguridad/aceptacion/$f.php tests/Feature/$f.php || exit 1; done'` (exit 0).
2. `~/bin/carga-segura cs-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0, `[OK] No errors`).
3. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cs-suite -- php artisan test --compact'` (suite completa, exit 0).
4. `./vendor/bin/pint --test` sobre los archivos tocados (exit 0).
5. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
6. `git -c core.fsmonitor=false status --porcelain` sin cambios fuera de lo commiteado (salvo `.superpowers/`, ignorado).

Un commit por tarea, en español, con el porqué.

## Fuera de alcance

- S3 (un delegado con `create_user`/`update_user` asigna roles con más permisos que los suyos): cambia la regla de
  delegación y la UI del selector de roles; queda registrado para decisión de César.
- Vencimiento por omisión de los tokens (cortaría la reconstrucción de Astro en silencio a los N días): decisión de César.
- `destroy` de la API (una FK `restrict` en otro recurso expuesto también daría 500): mismo arreglo, sin prueba hoy
  porque el scaffold no publica recursos con FK; se registra.
- **T1 de la segunda auditoría (envenenamiento del `Host` en el enlace de restablecimiento)**: el arreglo obvio
  (`URL::forceRootUrl(APP_URL)` en producción) rompería el restablecimiento y las redirecciones si el panel se sirve por
  la VPN en un host distinto del dominio público de `APP_URL`, que es la topología de Hefesto (público por túnel,
  backoffice tras VPN). La alternativa (`trustHosts` con la lista de hosts del panel) necesita una variable de entorno
  nueva por despliegue. Decisión de César con infra-contabo; queda en el informe con su test escrito.
- **S2 queda parcial**: después de esta tarea siguen sin frontera VPN, para una sesión válida fuera de la VPN,
  `filament/exports/{export}/download` e `imports/{import}/failed-rows/download` (grupo `filament.actions` = `['web']`,
  `vendor/filament/actions/src/ActionsServiceProvider.php:35`), la subida temporal y la previsualización de Livewire
  (`AppServiceProvider.php`, tras la lista persistente), `/verificar-mfa` (`routes/web.php:74`) y `api/onboarding/*`
  (`routes/api.php:24`). El scaffold no usa exportaciones ni importaciones; cerrarlas pide decidir si el sitio público
  usa la subida temporal. Se registra con nombre.
- S1, diseño: con `create_headless_api_token` un rol delegado emite tokens `write:cms`; separar el permiso de escritura
  es decisión de César.
- S5 (throttle de la API headless y permiso propio para métricas), S6 (endurecer MFA: bloqueo tras N fallos, código
  hasheado, regenerar sesión) y S8 (`direccion` cifrada): registrados en el informe de hallazgos, no se tocan acá.
- T2 (tope de intentos de ingreso no atómico en `app/Filament/Pages/Auth/Ingresar.php:79-101,182,211-212`), T3 (CSP del
  panel con `unsafe-inline`/`unsafe-eval`), T4 (nonce en respuesta `s-maxage=300` del grupo `sitio`) y T5 (bloqueo
  dirigido de una cuenta): registrados en el informe; T2 se planifica aparte porque reescribe el flujo de ingreso.
- Rendimiento, a11y y simplificación: planes `calidad-rendimiento` y `calidad-a11y` en sus propios worktrees.
- Push, PR y cualquier cambio en otros repos.

PLAN_LISTO
