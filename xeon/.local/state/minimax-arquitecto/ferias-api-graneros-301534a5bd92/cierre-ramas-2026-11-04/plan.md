## Diagnóstico

- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas.
- Rama actual: `bugfix/minimax-strix-2026-10-27`; no es `main`, `master` ni `develop`.
- Hay tres modificaciones pendientes:

  - `.githooks/pre-push:26,85-135`: corrige el salto de línea, revalida el pin antes de cada escaneo y endurece el rango de ramas nuevas.
  - `app/Providers/AppServiceProvider.php:109-118`: guarda el token en una variable antes de `assert`, evitando el acceso ambiguo que PHPStan nivel 8 puede rechazar.
  - `tests/Feature/HookPrePushTest.php:249-301,315-380`: elimina skips condicionados por herramientas disponibles.

- Los asserts del test todavía esperan `--not --remotes`, pero el hook ahora produce `--not --remotes=origin` cuando `origin` es un remoto válido. Deben actualizarse; de lo contrario, el cambio no está listo.
- La recuperación de contraseña ya está implementada y documentada:

  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:97-245`: respuesta neutra, timebox, candado por cuenta, tope atómico y devolución de cupo.
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:35-79`: cola cifrada, después del commit y canal sin fuga.
  - `app/Providers/Filament/AdminPanelProvider.php:54-70`: recuperación integrada al panel.
  - `CHANGELOG.md:19-31`: endurecimiento ya descrito.

- El test de comportamiento del binding ya existe completo en `tests/Feature/CorreoRestablecerContrasenaTest.php:38-82`.
- La configuración real de este checkout no coincide con la nota de sesión que menciona `graneros_test`:

  - `Makefile:66-67` usa `sistema_test`.
  - `phpunit.xml:20-24` fuerza `DB_DATABASE=sistema_test`.
  - `docker-compose.yml:3,41-47,100-145` usa los nombres de contenedor de `ferias-api-graneros`.

  No usar `graneros_test` ni el contenedor `feria-cierre-hmac-app-1` sin comprobar que se trata de otro checkout. Para este repo debe usarse la configuración anterior.
- El repo documenta `tools/dev/test-aislado.sh:1-37,68-152`, pero requiere un stack existente. El Compose de desarrollo fija `container_name`, por lo que cambiar únicamente `COMPOSE_PROJECT_NAME` no evita colisiones.
- Existe un worktree activo ajeno en `.worktrees/redis-upload-progress`, rama `bugfix/claude-redis-upload-progress`, con cambios locales en `.env.example`. No debe borrarse, revertirse, moverse ni limpiarse.
- También existen tres respaldos locales no versionados en `.githooks/*.bak-20261104`; solo pueden eliminarse si fueron creados por esta tarea.
- No se encontró `reporte.md`, `bloqueo.md` ni archivo de crítica/revisión previo mediante búsqueda dirigida. No se leyó ningún `.env` ni archivo de credenciales.

## Patrones de diseño (Refactoring Guru)

**No.** El trabajo consiste en cerrar cambios ya implementados, corregir asserts, verificar, documentar y separar commits. No introduce una nueva colaboración de objetos ni una abstracción de dominio que justifique un patrón de Refactoring Guru.

## Tarea 1: Delimitar cambios propios y artefactos locales

### Archivos exactos

Inspeccionar:

- `.githooks/pre-push`
- `app/Providers/AppServiceProvider.php`
- `tests/Feature/HookPrePushTest.php`
- `.githooks/post-commit.bak-20261104`
- `.githooks/pre-push.bak-20261104`
- `.githooks/strix-guard.sha256.bak-20261104`
- `.worktrees/redis-upload-progress`

### Qué cambiar

- No modificar ni revertir cambios ajenos.
- Eliminar únicamente los tres `.bak-20261104` si se confirma que pertenecen a esta sesión.
- No tocar `.worktrees/redis-upload-progress`: es un worktree registrado y activo de otra rama.
- No modificar `.env.example`, `.env`, plantillas de entorno, claves ni archivos de Compose para resolver este cierre.
- No usar `git clean`, `git reset`, `git restore` ni `git worktree remove`.

### Test TDD completo

Ejecutar antes de continuar:

```bash
bash -c '
set -euo pipefail
test "$(git branch --show-current)" = "bugfix/minimax-strix-2026-10-27"
test "$(git diff --name-only)" = $".githooks/pre-push\napp/Providers/AppServiceProvider.php\ntests/Feature/HookPrePushTest.php"
test "$(git -C .worktrees/redis-upload-progress branch --show-current)" = "bugfix/claude-redis-upload-progress"
test "$(git -C .worktrees/redis-upload-progress status --short --untracked-files=no)" = " M .env.example"
'
```

### Verificación

```text
Sin salida y código 0.
```

### Criterios de aceptación

- Solo permanecen como cambios propios los tres archivos indicados.
- Los respaldos propios desaparecen.
- El worktree ajeno permanece intacto.
- Si se exige literalmente que `git status` quede sin ningún `?? .worktrees/`, detenerse y solicitar que el propietario mueva o retire ese worktree; no resolverlo unilateralmente.

## Tarea 2: Completar el endurecimiento del hook y la comprobación de tipos

### Archivos exactos

Modificar:

- `.githooks/pre-push`
- `tests/Feature/HookPrePushTest.php`
- `app/Providers/AppServiceProvider.php`

### Qué cambiar

En `.githooks/pre-push` conservar exactamente estos contratos:

```text
ref existente:
<remote_sha>..<local_sha>

ref nueva con remoto seguro y validado:
<local_sha> --not --remotes=<nombre-remoto>

ref nueva con URL, remoto inexistente, nombre inválido o remoto padre:
<local_sha> --do-walk
```

El nombre remoto solo puede usarse si cumple:

```regex
^[A-Za-z0-9_][A-Za-z0-9._-]*$
```

y además:

- aparece como línea exacta de `git remote`;
- no existe otro remoto cuyo nombre empiece por `<nombre-remoto>/`;
- un argumento remoto vacío debe abortar con fallo cerrado mediante `${1:?…}`;
- `verificar_pin` debe ejecutarse antes de cada llamada al escáner.

En `tests/Feature/HookPrePushTest.php`:

- quitar los cuatro `->skip(herramientaQueFaltaParaElHookPrePush() !== null, ...)`;
- cambiar los asserts de ramas nuevas y múltiples refs de:

```php
$sha.' --not --remotes'."\n"
```

a:

```php
$sha.' --not --remotes=origin'."\n"
```

- cambiar el caso del commit intermedio de forma equivalente;
- conservar la prueba de fallo del escáner y de rechazo del secreto intermedio.

En `AppServiceProvider.php`, conservar esta forma exacta, sin cambiar la firma pública ni el comportamiento:

```php
static function (mixed $app, array $parametros): RestablecerContrasenaNotification {
    $token = $parametros['token'] ?? null;

    \assert(is_string($token), 'Filament construye la notificación con el testigo');

    return new RestablecerContrasenaNotification($token);
},
```

### Test TDD completo

El test completo que cubre el binding de recuperación es:

```php
it('el panel manda el correo del municipio, no el de fábrica', function () {
    $notificacion = app(
        NotificacionDeFilament::class,
        ['token' => 'token-de-prueba'],
    );

    expect($notificacion)
        ->toBeInstanceOf(RestablecerContrasenaNotification::class);
});
```

La prueba completa del hook debe mantener estos casos existentes:

```text
borra una rama remota desde develop sin correr la suite
publica commits en develop con la suite en verde aunque stdin no sea una terminal
cancela el envío a develop cuando la suite está en rojo, y por esa causa
publica una rama de trabajo desde develop sin correr la suite
sigue bloqueando el envío directo a main
bloquea el envío si el escáner o su pin no son válidos
escanea todas las refs de un envío y rechaza el conjunto si falla la segunda
rechaza una rama nueva cuyo secreto está en un commit intermedio
```

### Comandos exactos y salida esperada

```bash
bash -n .githooks/pre-push
```

Salida esperada: código `0`, sin salida.

```bash
docker exec ferias-api-graneros-app-frankenphp sh -lc \
  'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushTest.php tests/Feature/CorreoRestablecerContrasenaTest.php'
```

Salida esperada: todos los tests seleccionados pasan, con `0 failures`.

Registrar ambos mediante:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 2 'bash -n .githooks/pre-push'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 2 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushTest.php tests/Feature/CorreoRestablecerContrasenaTest.php'\'''
```

### Criterios de aceptación

- Los asserts reflejan `--not --remotes=origin`.
- El caso de secreto en commit intermedio sigue fallando el push.
- El hook no acepta rangos manipulados por remotos ambiguos.
- PHPStan puede inferir que el constructor recibe un `string`.
- No se modifica ninguna plantilla de entorno ni configuración de despliegue.

## Tarea 3: Verificar suite completa, Pint y PHPStan nivel 8

### Archivos exactos

No crear ni modificar archivos del repositorio. La única evidencia temporal permitida es la generada por `verificar.sh` en `.superpowers/`; no debe incluirse en commits.

### Qué cambiar

Nada. Usar la base y credenciales que realmente declara este checkout, no valores del `.env` del host.

No ejecutar `make test` sin revisar antes su configuración: en este repo `Makefile:66-67` apunta a `sistema_test`, mientras que la nota de sesión menciona otro esquema.

### Comandos exactos

Registrar cada comando con salida y código real:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'\'''
```

Salida esperada: migraciones y seeders terminan con código `0`.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'\'''
```

Salida esperada: `0 failures`. La corrida de referencia indicada por la sesión fue `823 passed, 13 skipped, 4497 assertions`; registrar el recuento real impreso por este checkout.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''php -d memory_limit=1G ./vendor/bin/pint --test'\'''
```

Salida esperada: formato correcto y código `0`.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress'\'''
```

Salida esperada:

```text
No errors
```

### Fallback obligatorio

Si el contenedor `ferias-api-graneros-app-frankenphp` no existe, no crear contenedores con nombres fijos ni eliminar contenedores ajenos. Usar la vía documentada:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'bash tools/dev/test-aislado.sh cierre_pr_20261104'
```

Si tampoco existe Docker o no es posible ejecutar PHPStan, registrar el comando exacto y la salida literal del fallo en el reporte. No declarar verde una verificación no ejecutada.

### Criterios de aceptación

- Pest completo termina con código `0`.
- PHPStan nivel 8 termina con código `0`.
- Pint termina con código `0`.
- Se registran los códigos reales mediante `verificar.sh`.
- Si aparecen fallos en `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest`, `RedisEndurecidoTest`, `DesenlaceTest`, `DesenlaceAlResolverTest` o `PlantillasDeCierreTest`, documentarlos con su salida literal y comprobar que no están en:

```bash
git diff --name-only origin/develop...HEAD
```

No modificar esos tests.

## Tarea 4: Changelog, commits y cierre

### Archivos exactos

Modificar:

- `CHANGELOG.md`
- `.githooks/pre-push`
- `tests/Feature/HookPrePushTest.php`
- `app/Providers/AppServiceProvider.php`

Crear solo temporalmente:

- `reporte.md`

### Qué cambiar

En `CHANGELOG.md`, bajo `## Sin publicar`, añadir una entrada visible para operadores sobre la integración de `develop`, sin repetir todo el detalle ya existente de recuperación:

```markdown
### Integración

- **Correo institucional integrado desde `develop`** (`config/correo-institucional.php`):
  las variables de identidad vacías vuelven a los valores institucionales, evitando
  correos sin nombre de sistema o unidad. La recuperación de contraseña mantiene
  el endurecimiento documentado en la sección Seguridad: tope por cuenta, respuesta
  neutra, cola cifrada y ausencia de datos personales en logs y trabajos fallidos.
```

No tocar el texto ni los valores de `.env.example`.

Crear `reporte.md` con:

- rama y HEAD;
- archivos funcionales cambiados;
- commits creados;
- comandos ejecutados;
- código de salida real de cada verificación;
- recuento real de Pest;
- salida literal de fallos preexistentes, si los hubo;
- evidencia de que esos archivos no pertenecen al diff de la rama;
- nota de que no se leyó ningún secreto.

No incluir contraseñas, tokens, API keys, certificados ni valores de variables secretas.

### Commits exactos

Después de verificar y revisar el diff:

```bash
git diff --check
git commit --only -- .githooks/pre-push tests/Feature/HookPrePushTest.php \
  -m "security(hooks): endurece el escaneo de ramas nuevas"
```

```bash
git commit --only -- app/Providers/AppServiceProvider.php \
  -m "fix(auth): asegura el tipo del token de recuperación"
```

```bash
git commit --only -- CHANGELOG.md \
  -m "docs: documenta la integración y la recuperación endurecida"
```

No incluir `reporte.md`, `.superpowers/`, `.worktrees/` ni ningún respaldo local.

### Verificación final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr final 'git diff --check && test -z "$(git diff --name-only)" && test -z "$(git diff --cached --name-only)"'
```

Salida esperada: código `0`, sin diferencias de trabajo ni staged.

Existe una incompatibilidad entre “dejar `reporte.md`” y “árbol limpio/sin `reporte.md` en el diff”. Bajo las reglas actuales, no se debe commitear ni dejar ese archivo en el árbol final; conservar su contenido únicamente en el reporte de entrega. Si se exige conservarlo físicamente, detenerse y pedir decisión humana.

### Criterios de aceptación

- Los commits contienen únicamente sus rutas autorizadas.
- Los mensajes son Conventional Commits en español y no mencionan IA.
- `CHANGELOG.md` documenta la integración y conserva la entrada del endurecimiento.
- No hay cambios en plantillas de entorno.
- No hay informes ni `.superpowers/` en el diff de commits.
- No se publica, no se abre PR y no se hace merge.

## Fuera de alcance

- No modificar comportamiento adicional de recuperación de contraseña.
- No corregir ninguno de los tests preexistentes de feria, Redis, desenlace, cierre o panel.
- No tocar `.env`, `.env.example`, archivos SOPS, llaves, certificados, `auth.json` ni plantillas de entorno.
- No modificar Docker Compose, Coolify, workflows de despliegue ni nombres de contenedores.
- No borrar, mover, limpiar ni inspeccionar el contenido del worktree ajeno `.worktrees/redis-upload-progress`.
- No ejecutar `git clean`, `git reset`, `git restore`, `git stash` ni `git worktree remove`.
- No hacer push, abrir PR ni merge.
- No commitear `reporte.md`, `.superpowers/`, respaldos `.bak-*` ni archivos generados.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas.
- Rama actual: `bugfix/minimax-strix-2026-10-27`; no es `main`, `master` ni `develop`.
- Hay tres modificaciones pendientes:

  - `.githooks/pre-push:26,85-135`: corrige el salto de línea, revalida el pin antes de cada escaneo y endurece el rango de ramas nuevas.
  - `app/Providers/AppServiceProvider.php:109-118`: guarda el token en una variable antes de `assert`, evitando el acceso ambiguo que PHPStan nivel 8 puede rechazar.
  - `tests/Feature/HookPrePushTest.php:249-301,315-380`: elimina skips condicionados por herramientas disponibles.

- Los asserts del test todavía esperan `--not --remotes`, pero el hook ahora produce `--not --remotes=origin` cuando `origin` es un remoto válido. Deben actualizarse; de lo contrario, el cambio no está listo.
- La recuperación de contraseña ya está implementada y documentada:

  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:97-245`: respuesta neutra, timebox, candado por cuenta, tope atómico y devolución de cupo.
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:35-79`: cola cifrada, después del commit y canal sin fuga.
  - `app/Providers/Filament/AdminPanelProvider.php:54-70`: recuperación integrada al panel.
  - `CHANGELOG.md:19-31`: endurecimiento ya descrito.

- El test de comportamiento del binding ya existe completo en `tests/Feature/CorreoRestablecerContrasenaTest.php:38-82`.
- La configuración real de este checkout no coincide con la nota de sesión que menciona `graneros_test`:

  - `Makefile:66-67` usa `sistema_test`.
  - `phpunit.xml:20-24` fuerza `DB_DATABASE=sistema_test`.
  - `docker-compose.yml:3,41-47,100-145` usa los nombres de contenedor de `ferias-api-graneros`.

  No usar `graneros_test` ni el contenedor `feria-cierre-hmac-app-1` sin comprobar que se trata de otro checkout. Para este repo debe usarse la configuración anterior.
- El repo documenta `tools/dev/test-aislado.sh:1-37,68-152`, pero requiere un stack existente. El Compose de desarrollo fija `container_name`, por lo que cambiar únicamente `COMPOSE_PROJECT_NAME` no evita colisiones.
- Existe un worktree activo ajeno en `.worktrees/redis-upload-progress`, rama `bugfix/claude-redis-upload-progress`, con cambios locales en `.env.example`. No debe borrarse, revertirse, moverse ni limpiarse.
- También existen tres respaldos locales no versionados en `.githooks/*.bak-20261104`; solo pueden eliminarse si fueron creados por esta tarea.
- No se encontró `reporte.md`, `bloqueo.md` ni archivo de crítica/revisión previo mediante búsqueda dirigida. No se leyó ningún `.env` ni archivo de credenciales.

## Patrones de diseño (Refactoring Guru)

**No.** El trabajo consiste en cerrar cambios ya implementados, corregir asserts, verificar, documentar y separar commits. No introduce una nueva colaboración de objetos ni una abstracción de dominio que justifique un patrón de Refactoring Guru.

## Tarea 1: Delimitar cambios propios y artefactos locales

### Archivos exactos

Inspeccionar:

- `.githooks/pre-push`
- `app/Providers/AppServiceProvider.php`
- `tests/Feature/HookPrePushTest.php`
- `.githooks/post-commit.bak-20261104`
- `.githooks/pre-push.bak-20261104`
- `.githooks/strix-guard.sha256.bak-20261104`
- `.worktrees/redis-upload-progress`

### Qué cambiar

- No modificar ni revertir cambios ajenos.
- Eliminar únicamente los tres `.bak-20261104` si se confirma que pertenecen a esta sesión.
- No tocar `.worktrees/redis-upload-progress`: es un worktree registrado y activo de otra rama.
- No modificar `.env.example`, `.env`, plantillas de entorno, claves ni archivos de Compose para resolver este cierre.
- No usar `git clean`, `git reset`, `git restore` ni `git worktree remove`.

### Test TDD completo

Ejecutar antes de continuar:

```bash
bash -c '
set -euo pipefail
test "$(git branch --show-current)" = "bugfix/minimax-strix-2026-10-27"
test "$(git diff --name-only)" = $".githooks/pre-push\napp/Providers/AppServiceProvider.php\ntests/Feature/HookPrePushTest.php"
test "$(git -C .worktrees/redis-upload-progress branch --show-current)" = "bugfix/claude-redis-upload-progress"
test "$(git -C .worktrees/redis-upload-progress status --short --untracked-files=no)" = " M .env.example"
'
```

### Verificación

```text
Sin salida y código 0.
```

### Criterios de aceptación

- Solo permanecen como cambios propios los tres archivos indicados.
- Los respaldos propios desaparecen.
- El worktree ajeno permanece intacto.
- Si se exige literalmente que `git status` quede sin ningún `?? .worktrees/`, detenerse y solicitar que el propietario mueva o retire ese worktree; no resolverlo unilateralmente.

## Tarea 2: Completar el endurecimiento del hook y la comprobación de tipos

### Archivos exactos

Modificar:

- `.githooks/pre-push`
- `tests/Feature/HookPrePushTest.php`
- `app/Providers/AppServiceProvider.php`

### Qué cambiar

En `.githooks/pre-push` conservar exactamente estos contratos:

```text
ref existente:
<remote_sha>..<local_sha>

ref nueva con remoto seguro y validado:
<local_sha> --not --remotes=<nombre-remoto>

ref nueva con URL, remoto inexistente, nombre inválido o remoto padre:
<local_sha> --do-walk
```

El nombre remoto solo puede usarse si cumple:

```regex
^[A-Za-z0-9_][A-Za-z0-9._-]*$
```

y además:

- aparece como línea exacta de `git remote`;
- no existe otro remoto cuyo nombre empiece por `<nombre-remoto>/`;
- un argumento remoto vacío debe abortar con fallo cerrado mediante `${1:?…}`;
- `verificar_pin` debe ejecutarse antes de cada llamada al escáner.

En `tests/Feature/HookPrePushTest.php`:

- quitar los cuatro `->skip(herramientaQueFaltaParaElHookPrePush() !== null, ...)`;
- cambiar los asserts de ramas nuevas y múltiples refs de:

```php
$sha.' --not --remotes'."\n"
```

a:

```php
$sha.' --not --remotes=origin'."\n"
```

- cambiar el caso del commit intermedio de forma equivalente;
- conservar la prueba de fallo del escáner y de rechazo del secreto intermedio.

En `AppServiceProvider.php`, conservar esta forma exacta, sin cambiar la firma pública ni el comportamiento:

```php
static function (mixed $app, array $parametros): RestablecerContrasenaNotification {
    $token = $parametros['token'] ?? null;

    \assert(is_string($token), 'Filament construye la notificación con el testigo');

    return new RestablecerContrasenaNotification($token);
},
```

### Test TDD completo

El test completo que cubre el binding de recuperación es:

```php
it('el panel manda el correo del municipio, no el de fábrica', function () {
    $notificacion = app(
        NotificacionDeFilament::class,
        ['token' => 'token-de-prueba'],
    );

    expect($notificacion)
        ->toBeInstanceOf(RestablecerContrasenaNotification::class);
});
```

La prueba completa del hook debe mantener estos casos existentes:

```text
borra una rama remota desde develop sin correr la suite
publica commits en develop con la suite en verde aunque stdin no sea una terminal
cancela el envío a develop cuando la suite está en rojo, y por esa causa
publica una rama de trabajo desde develop sin correr la suite
sigue bloqueando el envío directo a main
bloquea el envío si el escáner o su pin no son válidos
escanea todas las refs de un envío y rechaza el conjunto si falla la segunda
rechaza una rama nueva cuyo secreto está en un commit intermedio
```

### Comandos exactos y salida esperada

```bash
bash -n .githooks/pre-push
```

Salida esperada: código `0`, sin salida.

```bash
docker exec ferias-api-graneros-app-frankenphp sh -lc \
  'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushTest.php tests/Feature/CorreoRestablecerContrasenaTest.php'
```

Salida esperada: todos los tests seleccionados pasan, con `0 failures`.

Registrar ambos mediante:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 2 'bash -n .githooks/pre-push'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 2 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushTest.php tests/Feature/CorreoRestablecerContrasenaTest.php'\'''
```

### Criterios de aceptación

- Los asserts reflejan `--not --remotes=origin`.
- El caso de secreto en commit intermedio sigue fallando el push.
- El hook no acepta rangos manipulados por remotos ambiguos.
- PHPStan puede inferir que el constructor recibe un `string`.
- No se modifica ninguna plantilla de entorno ni configuración de despliegue.

## Tarea 3: Verificar suite completa, Pint y PHPStan nivel 8

### Archivos exactos

No crear ni modificar archivos del repositorio. La única evidencia temporal permitida es la generada por `verificar.sh` en `.superpowers/`; no debe incluirse en commits.

### Qué cambiar

Nada. Usar la base y credenciales que realmente declara este checkout, no valores del `.env` del host.

No ejecutar `make test` sin revisar antes su configuración: en este repo `Makefile:66-67` apunta a `sistema_test`, mientras que la nota de sesión menciona otro esquema.

### Comandos exactos

Registrar cada comando con salida y código real:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'\'''
```

Salida esperada: migraciones y seeders terminan con código `0`.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'\'''
```

Salida esperada: `0 failures`. La corrida de referencia indicada por la sesión fue `823 passed, 13 skipped, 4497 assertions`; registrar el recuento real impreso por este checkout.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''php -d memory_limit=1G ./vendor/bin/pint --test'\'''
```

Salida esperada: formato correcto y código `0`.

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'docker exec ferias-api-graneros-app-frankenphp sh -lc '\''./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress'\'''
```

Salida esperada:

```text
No errors
```

### Fallback obligatorio

Si el contenedor `ferias-api-graneros-app-frankenphp` no existe, no crear contenedores con nombres fijos ni eliminar contenedores ajenos. Usar la vía documentada:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr 3 'bash tools/dev/test-aislado.sh cierre_pr_20261104'
```

Si tampoco existe Docker o no es posible ejecutar PHPStan, registrar el comando exacto y la salida literal del fallo en el reporte. No declarar verde una verificación no ejecutada.

### Criterios de aceptación

- Pest completo termina con código `0`.
- PHPStan nivel 8 termina con código `0`.
- Pint termina con código `0`.
- Se registran los códigos reales mediante `verificar.sh`.
- Si aparecen fallos en `AccesoRecursosTest`, `AuditoriaFeriaTest`, `BuscarPuestoYFiscalizacionesUsanIndicesTest`, `PersonaResolverTest`, `RedisEndurecidoTest`, `DesenlaceTest`, `DesenlaceAlResolverTest` o `PlantillasDeCierreTest`, documentarlos con su salida literal y comprobar que no están en:

```bash
git diff --name-only origin/develop...HEAD
```

No modificar esos tests.

## Tarea 4: Changelog, commits y cierre

### Archivos exactos

Modificar:

- `CHANGELOG.md`
- `.githooks/pre-push`
- `tests/Feature/HookPrePushTest.php`
- `app/Providers/AppServiceProvider.php`

Crear solo temporalmente:

- `reporte.md`

### Qué cambiar

En `CHANGELOG.md`, bajo `## Sin publicar`, añadir una entrada visible para operadores sobre la integración de `develop`, sin repetir todo el detalle ya existente de recuperación:

```markdown
### Integración

- **Correo institucional integrado desde `develop`** (`config/correo-institucional.php`):
  las variables de identidad vacías vuelven a los valores institucionales, evitando
  correos sin nombre de sistema o unidad. La recuperación de contraseña mantiene
  el endurecimiento documentado en la sección Seguridad: tope por cuenta, respuesta
  neutra, cola cifrada y ausencia de datos personales en logs y trabajos fallidos.
```

No tocar el texto ni los valores de `.env.example`.

Crear `reporte.md` con:

- rama y HEAD;
- archivos funcionales cambiados;
- commits creados;
- comandos ejecutados;
- código de salida real de cada verificación;
- recuento real de Pest;
- salida literal de fallos preexistentes, si los hubo;
- evidencia de que esos archivos no pertenecen al diff de la rama;
- nota de que no se leyó ningún secreto.

No incluir contraseñas, tokens, API keys, certificados ni valores de variables secretas.

### Commits exactos

Después de verificar y revisar el diff:

```bash
git diff --check
git commit --only -- .githooks/pre-push tests/Feature/HookPrePushTest.php \
  -m "security(hooks): endurece el escaneo de ramas nuevas"
```

```bash
git commit --only -- app/Providers/AppServiceProvider.php \
  -m "fix(auth): asegura el tipo del token de recuperación"
```

```bash
git commit --only -- CHANGELOG.md \
  -m "docs: documenta la integración y la recuperación endurecida"
```

No incluir `reporte.md`, `.superpowers/`, `.worktrees/` ni ningún respaldo local.

### Verificación final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-pr final 'git diff --check && test -z "$(git diff --name-only)" && test -z "$(git diff --cached --name-only)"'
```

Salida esperada: código `0`, sin diferencias de trabajo ni staged.

Existe una incompatibilidad entre “dejar `reporte.md`” y “árbol limpio/sin `reporte.md` en el diff”. Bajo las reglas actuales, no se debe commitear ni dejar ese archivo en el árbol final; conservar su contenido únicamente en el reporte de entrega. Si se exige conservarlo físicamente, detenerse y pedir decisión humana.

### Criterios de aceptación

- Los commits contienen únicamente sus rutas autorizadas.
- Los mensajes son Conventional Commits en español y no mencionan IA.
- `CHANGELOG.md` documenta la integración y conserva la entrada del endurecimiento.
- No hay cambios en plantillas de entorno.
- No hay informes ni `.superpowers/` en el diff de commits.
- No se publica, no se abre PR y no se hace merge.

## Fuera de alcance

- No modificar comportamiento adicional de recuperación de contraseña.
- No corregir ninguno de los tests preexistentes de feria, Redis, desenlace, cierre o panel.
- No tocar `.env`, `.env.example`, archivos SOPS, llaves, certificados, `auth.json` ni plantillas de entorno.
- No modificar Docker Compose, Coolify, workflows de despliegue ni nombres de contenedores.
- No borrar, mover, limpiar ni inspeccionar el contenido del worktree ajeno `.worktrees/redis-upload-progress`.
- No ejecutar `git clean`, `git reset`, `git restore`, `git stash` ni `git worktree remove`.
- No hacer push, abrir PR ni merge.
- No commitear `reporte.md`, `.superpowers/`, respaldos `.bak-*` ni archivos generados.

PLAN_LISTO
