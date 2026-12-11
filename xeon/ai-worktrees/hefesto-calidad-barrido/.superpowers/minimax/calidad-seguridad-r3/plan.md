# calidad-seguridad-r3: revisión del barrido de seguridad del núcleo (T2 a T5) sobre la punta de develop

Worktree `~/ai-worktrees/hefesto-calidad-barrido`, rama `feature/calidad-barrido-20261201`, PR #189. **Base: e7644b23**
(la punta de develop que se mezcló en cd8f4aa9: `git rev-parse cd8f4aa9^2`). Así `git diff e7644b23..HEAD` muestra solo
este trabajo, sin el ruido de #184: los 8 archivos de abajo.

Este slug es la r2 de `calidad-seguridad`. Ese slug tiene en `verificacion.txt` un `inicio` de la Tarea 3 sin su `fin`
(por el reinicio del Xeon del 2-dic) y nunca pasó por la revisión. Zona sensible: middleware, controladores de API y
permisos. El plan original fue criticado y sellado el 1-dic; los contratos de abajo son los suyos, sin cambios.

**Crítica del plan: `ARQ_CRITICA_PLAN=0`.** Los contratos son los del plan `calidad-seguridad`, que ya pasó crítica y se selló el 1-dic. Este re-sellado solo agrega el estado y el régimen de verificación del 2-dic, por orden del coordinador. No cambia ningún contrato.

**Por qué r3 (2-dic).** En `calidad-seguridad-r2/verificacion.txt`, el arquitecto lanzó en paralelo dos
`verificar.sh` (`composer audit` y el `pint` de los commits sin hook), y sus bloques quedaron intercalados. La compuerta
leyó el `composer audit` como «verificación interrumpida» (revision-1 de r2). El archivo no se edita, así que la
evidencia se rehace acá con **un solo script secuencial**. El plan es el de r2, sin cambios en los contratos.

## Estado al re-sellar (2-dic)

Todo está construido y commiteado. No queda nada por construir. Este slug existe para registrar la evidencia y revisar.
- **T1 (B1, policy propia de los tokens headless): retirada.** Se construyó en cf29a5d5 y se revirtió en 52f39377, porque
  la lleva otra sesión (`fix/tokens-headless-permiso-propio`). No está en el diff.
- **T2:** f8fca320 (`app/Providers/AppServiceProvider.php`, `EnsureVpnOrTunnelAccess` persistente en Livewire).
  Luego a786bb22: el helper del test fija `memo.route`, que Livewire 4.4.10 exige.
- **T3:** 53cd159d (`AutoFilamentApiController`: 422 ante SQLSTATE 23/22 o el código 1364; cualquier otra
  `QueryException` se relanza). Su test pasó Pint en 14c2912e.
- **T4:** e50bda23 (`OnboardingController`: `view_any_onboarding_tour`).
- **T5:** ac6a8c51 (tests de los rechazos de tokens). Formato de Pint en 14c2912e.
- **CHANGELOG:** 4ae6c3ef.
- **Merge de develop:** cd8f4aa9 trae #184 (Filament 5.12.4, Livewire 4.4.10 y gitleaks limitado a HEAD). Queda fuera
  del diff por la base.
- **Dónde estuvo el rojo.**
  - En el CI del #189 en 14c2912e fallaron `composer audit` (avisos de Filament) y gitleaks (falsos positivos en la
    historia): los dos se arreglaron en develop con #184.
  - En cd8f4aa9 fallaron 3 casos de `FronteraVpnEnAccionesLivewireTest` (404 por Livewire 4.4.10): se arregló en
    a786bb22.
  - En a786bb22 el CI estricto quedó todo en pass o skipping.
- **Commits con `--no-verify`.** 53cd159d y ac6a8c51 se hicieron así el 1-dic por el choque con Pint. La historia no se
  reescribe. Pint, PHPStan y gitleaks los corre el CI sobre el árbol final.
- Las copias de `aceptacion/` de este slug son los 4 tests tal como están hoy en `tests/Feature/`.

## Reglas para el constructor (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- No hay nada que construir. Si un verificar sale rojo por el código, `bloqueo.md` con la salida exacta. Nada de editar
  `app/` ni los tests sin un plan nuevo.
- Prohibido: docker, tests con base local, suites, Playwright, `--no-verify`, `git stash`, `git add -A`, push, PR,
  merge, editar `verificacion.txt` a mano, subir `CARGA_MAX*`, leer `.env` o credenciales, `pkill`.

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


## Contratos de las tareas (del plan original, sin cambios)

Las rutas de verificación con MariaDB local (`env-tests.sh`) de abajo **no se ejecutan**: desde el 2-dic no hay base
local sin docker. El verde de cada tarea es el CI del PR (ver «Verificación»).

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


## Verificación (régimen del 2-dic) [ARQUITECTO]

`verificar.sh` corre cada comando con `bash -c`; no se envuelve en otro.

**Por tarea (2 a 5), verde remoto.** El CI del PR corre la suite completa con MariaDB, que incluye los tests de cada
tarea. Se registra con el script equivalente al comando literal del brief, sobre jobs ya terminados, que no arranca
ninguno:
```bash
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 2 '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 3 '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 4 '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 5 '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'
```

**Final, en local (por carga-segura cuando es pesado):**
1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final 'for f in FronteraVpnEnAccionesLivewireTest HeadlessApiEscrituraInvalidaTest HeadlessTokenRechazosTest OnboardingPermisoDelegadoTest; do diff -q .superpowers/minimax/calidad-seguridad-r3/aceptacion/$f.php tests/Feature/$f.php || exit 1; done'`
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final './vendor/bin/pint --test app/Providers/AppServiceProvider.php app/Http/Controllers/Api/V1/AutoFilamentApiController.php app/Http/Controllers/OnboardingController.php tests/Feature/FronteraVpnEnAccionesLivewireTest.php tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php tests/Feature/OnboardingPermisoDelegadoTest.php'`
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final '~/bin/carga-segura csr3-audit -- composer audit --locked --no-interaction'`
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final 'red-team-fuzzer .'` y `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final 'universal-pattern-detector --with-semgrep .'`
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final 'test -z "$(git -c core.fsmonitor=false status --porcelain -- app tests)"'`

6. Los commits que se hicieron con `--no-verify` (53cd159d y ac6a8c51), contra lo que el hook habría corrido:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final '~/bin/carga-segura csr3-pint-nv -- ./vendor/bin/pint --test app/Http/Controllers/Api/V1/AutoFilamentApiController.php tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php'`
   y `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final '~/bin/carga-segura csr3-gitleaks-nv -- gitleaks detect --source . --no-banner --redact --config .gitleaks.toml --log-opts=53cd159d3931ff0ede18f7e836376b22845143e6^..ac6a8c51b5b05d57c1d131439661a6a6b5763c59'`.

**Final remoto:**
`GH_TOKEN="$(gh auth token --user buguenocesar92)" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-r3 final '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'`. Todo pass o skipping, `headRefOid` = HEAD. El CI
de a786bb22 terminó antes del bloqueo de pago de Actions, y `gh pr checks` sobre jobs terminados no arranca jobs.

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
