## Diagnóstico

- `sesion` no está instalado; `git status` muestra cinco cambios locales ajenos: `tests/Feature/LimpiezaDeDatosOperativosTest.php`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`, `tests/Feature/NoncePorPeticionTest.php`, `tests/Feature/PersonaTest.php` y `tests/Unit/VersionDeFrankenphpTest.php`. No deben tocarse ni commitearse.
- La rama está en `c4f68bf`, `bugfix/claude-correo-en-log-2026-10-29`, y diverge de `origin/develop`.
- El bypass de ancho completo ya está corregido en `app/Support/Seguridad/HuellaDeCuenta.php:90-139`: aplica `Normalizer::FORM_KC`, después `FORM_D`, elimina `Mn` e ignorables y tiene fallback manual U+FF01–U+FF5E/U+3000.
- La regresión de ancho completo ya está cubierta por `tests/Feature/HuellaDeCuentaTest.php:114-122` y `tests/Feature/TopePorCuentaEnRecuperacionTest.php:601-650`.
- La huella neutra para `APP_KEY` ausente ya captura `InvalidArgumentException|RuntimeException` en `app/Filament/Pages/Auth/Ingresar.php:245-270`; el test completo está en `tests/Feature/LlaveDeCuentaDelLimitadorTest.php:65-87`.
- La búsqueda canónica usa el proveedor real mediante `retrieveByCredentials()` en `app/Filament/Pages/Auth/Ingresar.php:293-314`.
- No existe `devolver()` ni `devolverCupo()` en `app/` o `tests/`; tampoco existe `RateLimiter::resetAttempts()` en esta funcionalidad. El flujo actual solo cobra con `RateLimiter::hit()` en `app/Filament/Pages/Auth/SolicitarRecuperacion.php:164-203`. El hallazgo de devolución no aplica.
- No existen `tests/Unit/AuditoriaFueraDeImagenTest.php` ni `tests/Unit/PinDelEscanerStrixGuardTest.php`. El test relacionado usa un binario falso temporal en `tests/Feature/HookPrePushGateStrixTest.php`.
- El piso del Timebox está configurado en `config/auth.php:31` y aplicado en `SolicitarRecuperacion.php:213-235`. El contenedor `app` tiene `cpus: 2` en `docker-compose.yml:3-6`; Octane usa por defecto dos workers en `docker/docker-entrypoint.prod.sh:84-89` y recicla cada 100 peticiones.
- `reporte.md` es local e ignorado por `.gitignore:60-64` y `.dockerignore:49-52`, pero contiene una afirmación incorrecta en `reporte.md:256-260`: dice que `/reporte.md` está commiteado, mientras `git ls-files reporte.md` demuestra que no está versionado. Debe rectificarse.
- Los informes `.superpowers/minimax/final-2026-11-04/revision-1.md` a `revision-6.md` registran verificaciones incompletas y cambios locales pendientes; la nueva evidencia debe sustituir cualquier afirmación no confirmada sobre el contenedor usado.

## Patrones de diseño (Refactoring Guru)

**No**. Solo se verifican correcciones ya existentes y se registra evidencia; introducir Command, Decorator, Strategy o Extract Class no aporta una variación de comportamiento y ampliaría innecesariamente el diff.

## Tarea 1: Aislar la verificación y conservar cambios ajenos

**Archivos exactos**

- Crear únicamente un worktree temporal fuera del repositorio.
- Modificar únicamente `reporte.md`, que es ignorado por Git.
- No modificar ningún archivo de `app/`, `tests/`, `docker-compose.yml` ni `phpunit.xml`.

**Qué cambiar**

Crear un worktree exclusivo desde el `HEAD` actual; no hacer `checkout` ni `switch` en la raíz compartida:

```bash
REPO=/home/cesar/Dev/muni/dispositivos-graneros
BASE="$(git -C "$REPO" rev-parse HEAD)"
ID="dispositivos-graneros-verificacion-$(date +%s)-$$"
WT="/tmp/ai-worktrees/$ID"
RAMA="bugfix/minimax-verificacion-correo-20261105"

mkdir -p /tmp/ai-worktrees
git -C "$REPO" worktree add "$WT" -b "$RAMA" "$BASE"
cd "$WT"
```

Registrar en `reporte.md` que los cinco cambios locales de la raíz fueron preservados y no forman parte de esta verificación.

**Test TDD completo**

```bash
set -eu
test "$(git status --porcelain=v1 --untracked-files=all | wc -l)" -eq 0
test "$(git branch --show-current)" = "bugfix/minimax-verificacion-correo-20261105"
test "$(git rev-parse HEAD)" = "$BASE"
```

**Verificación exacta y salida esperada**

```bash
git status
git branch --show-current
git worktree list
git diff --name-only origin/develop...HEAD
```

Esperado: worktree limpio, rama exclusiva y la lista de archivos de la rama ya existente. La raíz compartida seguirá mostrando los cinco cambios ajenos; no deben copiarse al worktree.

**Criterios de aceptación**

- No se toca ni se commitea ninguno de los cinco archivos modificados localmente.
- La verificación se ejecuta desde `$WT`.
- No se crea ningún archivo de credenciales dentro del repositorio.

## Tarea 2: Confirmar las correcciones de seguridad ya presentes

**Archivos exactos**

- Solo lectura: `app/Support/Seguridad/HuellaDeCuenta.php`.
- Solo lectura: `app/Filament/Pages/Auth/Ingresar.php`.
- Solo lectura: `tests/Feature/HuellaDeCuentaTest.php`.
- Solo lectura: `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.
- Solo lectura: `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.
- Registrar resultados en `reporte.md`.

**Qué cambiar**

No cambiar código: los commits `f5cf569` y `57a9a9a` ya contienen las correcciones.

El test de huella debe permanecer equivalente a:

```php
it('pliega formas de ancho completo antes de calcular la huella', function () {
    $normal = 'miguel@ejemplo.invalid';
    $anchoCompleto = 'ｍｉｇｕｅｌ@ejemplo.invalid';

    expect(HuellaDeCuenta::paraRegistro($anchoCompleto))
        ->toBe(HuellaDeCuenta::paraRegistro($normal))
        ->and(HuellaDeCuenta::paraLimitador($anchoCompleto))
        ->toBe(HuellaDeCuenta::paraLimitador($normal));
});
```

El test de ambas puertas con `APP_KEY` ausente debe permanecer equivalente a:

```php
it('las dos puertas usan una llave neutra cuando falta APP_KEY', function () {
    config(['app.key' => '']);

    $excepcion = null;
    $ingreso = null;
    $recuperacion = null;

    try {
        $ingreso = Ingresar::llaveDeCuenta('a@ejemplo.cl');
        $recuperacion = SolicitarRecuperacion::llaveDeCuenta('a@ejemplo.cl');
    } catch (Throwable $fallo) {
        $excepcion = $fallo::class;
    }

    expect($excepcion)->toBeNull()
        ->and($ingreso)->toBe('acceso-panel:cuenta:sin-correo')
        ->and($recuperacion)->toBe('recuperacion:sin-correo');
});
```

No crear otro test duplicado. Si cualquiera de estos tests falla, registrar la salida roja antes de considerar cualquier modificación.

**Comando exacto y salida esperada**

```bash
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/TopePorCuentaEnRecuperacionTest.php'
```

Esperado: código `0`, todos los tests focalizados en verde.

**Criterios de aceptación**

- La huella de `ｍｉｇｕｅｌ@ejemplo.invalid` coincide con la normal.
- La secuencia de respuestas y el cupo de recuperación son idénticos.
- Ninguna puerta propaga `RuntimeException` por `APP_KEY` ausente.
- No se modifica la implementación ya corregida.

## Tarea 3: Clasificar los hallazgos no aplicables y rectificar `reporte.md`

**Archivos exactos**

- Modificar solo `reporte.md`.
- No crear `AuditoriaFueraDeImagenTest.php`.
- No crear ni modificar `PinDelEscanerStrixGuardTest.php`.
- No añadir métodos de devolución al limitador.

**Qué cambiar**

Sustituir la afirmación falsa de `reporte.md:256-260` por evidencia actual:

- `git ls-files --error-unmatch reporte.md` termina con código `1`.
- `git check-ignore -q -- reporte.md` termina con código `0`.
- `.gitignore` contiene `/reporte.md`.
- `.dockerignore` contiene `*.md`.

Registrar también:

- `devolver()`/`devolverCupo()`: no aplican porque no existen.
- Auditoría fuera de imagen: no aplica porque el test no existe.
- Pin del escáner externo: no aplica; el test existente usa un binario falso temporal.
- `str_replace()` con cuarto argumento: no existe en la superficie `app/`/`tests/`.
- El piso de 800 ms y los recursos de Octane quedan documentados con referencias `docker-compose.yml:3-6`, `docker/docker-entrypoint.prod.sh:84-89`, `Dockerfile:253-257`.

**Test TDD completo**

```bash
set -eu

! rg -n 'devolverCupo|devolver[[:space:]]*\(' app tests
! rg -n 'RateLimiter::resetAttempts' app tests

test ! -e tests/Unit/AuditoriaFueraDeImagenTest.php
test ! -e tests/Unit/PinDelEscanerStrixGuardTest.php

! rg -n 'PinDelEscanerStrixGuardTest|/Dev/scripts/strix-guard/strix-guard' app tests
! rg -n 'str_replace[[:space:]]*\([^)]*,[^)]*,[^)]*,[^)]*\)' app tests

git ls-files --error-unmatch reporte.md >/dev/null 2>&1 && exit 1 || test "$?" -eq 1
git check-ignore -q -- reporte.md
grep -Fqx '/reporte.md' .gitignore
grep -Fqx '*.md' .dockerignore
```

**Comando exacto de verificación**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-hallazgos 3 'git ls-files --error-unmatch reporte.md >/dev/null 2>&1; test $? -eq 1'
```

**Salida esperada**

Código `0`, sin salida sensible. Las comprobaciones `rg` no deben producir coincidencias.

**Criterios de aceptación**

- Cada hallazgo no aplicable queda documentado con comando y código real.
- No se introduce `resetAttempts()` donde no existe función de devolución.
- No se modifica `.gitignore`, `.dockerignore`, `docker-compose.yml` ni `phpunit.xml`.

## Tarea 4: Verificar la rama dentro del contenedor correcto

**Archivos exactos**

- Modificar solo `reporte.md`.
- Crear archivos temporales únicamente fuera del repositorio.
- No modificar el compose versionado.

**Qué cambiar**

Primero localizar el contenedor que monta exactamente `$WT`:

```bash
docker ps --format '{{.Names}}\t{{.Mounts}}'
```

Para cada candidato:

```bash
docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

Solo es válido un candidato cuya salida contenga:

```text
$WT -> /app
```

No usar `control-acceso-graneros-app-frankenphp` salvo que la inspección confirme explícitamente `$WT -> /app`.

Registrar cada comando con el verificador:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-montaje 1 "docker ps --format '{{.Names}}\t{{.Mounts}}'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-montaje 2 "docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{\"\\n\"}}{{end}}'"
```

Si no existe un contenedor válido, levantar un stack temporal sin tocar el repositorio:

```bash
TMP="$(mktemp -d /tmp/dispositivos-graneros-compose.XXXXXX)"
PROJECT="dg-verify-$(date +%s)-$$"
cp "$WT/docker-compose.yml" "$TMP/docker-compose.yml"

sed -i -E \
  "s/(container_name: )dispositivos-graneros-app-(frankenphp|worker|mariadb|redis)/\1${PROJECT}-\2/" \
  "$TMP/docker-compose.yml"

umask 077
REDIS_PASSWORD="$(openssl rand -hex 32)"
REDIS_ACL_FILE="$TMP/redis.acl"

printf 'user default off\nuser app on >%s ~* &* +@read +@write +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@scripting +@transaction +@connection -@admin -@dangerous -acl -config -debug -module\nuser healthcheck on >%s +ping\n' \
  "$REDIS_PASSWORD" "$REDIS_PASSWORD" > "$REDIS_ACL_FILE"

chmod 0640 "$REDIS_ACL_FILE"
export COMPOSE_PROJECT_NAME="$PROJECT"
export REDIS_ACL_FILE

docker compose \
  --project-directory "$WT" \
  -f "$TMP/docker-compose.yml" \
  -p "$PROJECT" up -d --wait app
```

No imprimir `REDIS_PASSWORD`, `REDIS_ACL_FILE` ni ningún entorno completo. Si el archivo ACL necesita propietario de Redis, ajustar permisos fuera del repositorio según `docs/redis-acl.md`; no escribirlo en el repo.

Usar siempre el esquema de pruebas del `phpunit.xml`:

```bash
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec <app-valido> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'
```

Registrar cada uno:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-migracion 4 "docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-suite 5 "docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-phpstan 6 "docker exec <app-valido> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'"
```

**Salida esperada**

- Migración: código `0`, migraciones y seed completados.
- Suite: código `0`; si termina en `1`, registrar literalmente cada fallo y clasificarlo contra `git diff --name-only origin/develop...HEAD`.
- PHPStan: código `0` y `[OK] No errors`.
- Si `verificar.sh` está bloqueado, registrar el motivo literal y el comando equivalente que sí se ejecutó.

Al terminar, si se levantó stack temporal:

```bash
docker compose --project-directory "$WT" -f "$TMP/docker-compose.yml" -p "$PROJECT" down
```

**Criterios de aceptación**

- La suite corre dentro de un contenedor que monta `$WT`, nunca otro checkout.
- No se modifica ni se commitea un compose temporal.
- Los fallos de `tests/Unit/RedisAclTest.php` o `tests/Unit/VersionDeFrankenphpTest.php` solo se clasifican como preexistentes si no aparecen en `git diff --name-only origin/develop...HEAD`.
- La salida literal y el código real quedan en `reporte.md`.

## Tarea 5: Cierre y evidencia consistente

**Archivos exactos**

- Modificar solo `reporte.md`.
- No modificar archivos de aplicación, tests ajenos o configuración.

**Qué cambiar**

Añadir una sección final de verificación que incluya:

```bash
git diff --name-only origin/develop...HEAD
git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/'
git diff --check
```

El árbol del worktree exclusivo debe quedar limpio. `reporte.md` no debe aparecer porque está ignorado. La raíz compartida conservará sus cinco cambios ajenos.

No crear un commit vacío. Si la verificación no requiere cambios de código, no hay commit nuevo. Si apareciera una regresión real de esta rama, hacer un único commit Conventional Commit para ese cambio, sin incluir modificaciones ajenas.

**Test completo**

```bash
set -eu
test -z "$(git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/' || true)"
git diff --check
git status --porcelain=v1 --untracked-files=all
```

**Salida esperada**

Código `0` y ninguna salida del primer ni tercer comando.

**Criterios de aceptación**

- `reporte.md` contiene evidencia actual, literal y sin secretos.
- El árbol del worktree de verificación está limpio.
- No se publican cambios, no se hace push, no se abre PR y no se hace merge.
- No se ocultan ni revierten los cinco cambios locales ajenos.

## Fuera de alcance

- Cambiar el comportamiento de autenticación, recuperación, huellas o limitadores ya corregidos.
- Implementar `devolver()`/`devolverCupo()` donde no existe.
- Tocar `docker-compose.yml`, `docker-compose.prod.yml`, `phpunit.xml`, `Dockerfile`, `.env.example`, plantillas de entorno o archivos ACL versionados.
- Crear o corregir `AuditoriaFueraDeImagenTest.php` o `PinDelEscanerStrixGuardTest.php`.
- Modificar los cinco tests locales ajenos.
- Leer, imprimir, copiar o resumir secretos, credenciales, tokens, certificados, `.env` o archivos SOPS.
- Commit, push, publicación, PR o merge, salvo un commit estrictamente necesario por una regresión real confirmada.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado; `git status` muestra cinco cambios locales ajenos: `tests/Feature/LimpiezaDeDatosOperativosTest.php`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`, `tests/Feature/NoncePorPeticionTest.php`, `tests/Feature/PersonaTest.php` y `tests/Unit/VersionDeFrankenphpTest.php`. No deben tocarse ni commitearse.
- La rama está en `c4f68bf`, `bugfix/claude-correo-en-log-2026-10-29`, y diverge de `origin/develop`.
- El bypass de ancho completo ya está corregido en `app/Support/Seguridad/HuellaDeCuenta.php:90-139`: aplica `Normalizer::FORM_KC`, después `FORM_D`, elimina `Mn` e ignorables y tiene fallback manual U+FF01–U+FF5E/U+3000.
- La regresión de ancho completo ya está cubierta por `tests/Feature/HuellaDeCuentaTest.php:114-122` y `tests/Feature/TopePorCuentaEnRecuperacionTest.php:601-650`.
- La huella neutra para `APP_KEY` ausente ya captura `InvalidArgumentException|RuntimeException` en `app/Filament/Pages/Auth/Ingresar.php:245-270`; el test completo está en `tests/Feature/LlaveDeCuentaDelLimitadorTest.php:65-87`.
- La búsqueda canónica usa el proveedor real mediante `retrieveByCredentials()` en `app/Filament/Pages/Auth/Ingresar.php:293-314`.
- No existe `devolver()` ni `devolverCupo()` en `app/` o `tests/`; tampoco existe `RateLimiter::resetAttempts()` en esta funcionalidad. El flujo actual solo cobra con `RateLimiter::hit()` en `app/Filament/Pages/Auth/SolicitarRecuperacion.php:164-203`. El hallazgo de devolución no aplica.
- No existen `tests/Unit/AuditoriaFueraDeImagenTest.php` ni `tests/Unit/PinDelEscanerStrixGuardTest.php`. El test relacionado usa un binario falso temporal en `tests/Feature/HookPrePushGateStrixTest.php`.
- El piso del Timebox está configurado en `config/auth.php:31` y aplicado en `SolicitarRecuperacion.php:213-235`. El contenedor `app` tiene `cpus: 2` en `docker-compose.yml:3-6`; Octane usa por defecto dos workers en `docker/docker-entrypoint.prod.sh:84-89` y recicla cada 100 peticiones.
- `reporte.md` es local e ignorado por `.gitignore:60-64` y `.dockerignore:49-52`, pero contiene una afirmación incorrecta en `reporte.md:256-260`: dice que `/reporte.md` está commiteado, mientras `git ls-files reporte.md` demuestra que no está versionado. Debe rectificarse.
- Los informes `.superpowers/minimax/final-2026-11-04/revision-1.md` a `revision-6.md` registran verificaciones incompletas y cambios locales pendientes; la nueva evidencia debe sustituir cualquier afirmación no confirmada sobre el contenedor usado.

## Patrones de diseño (Refactoring Guru)

**No**. Solo se verifican correcciones ya existentes y se registra evidencia; introducir Command, Decorator, Strategy o Extract Class no aporta una variación de comportamiento y ampliaría innecesariamente el diff.

## Tarea 1: Aislar la verificación y conservar cambios ajenos

**Archivos exactos**

- Crear únicamente un worktree temporal fuera del repositorio.
- Modificar únicamente `reporte.md`, que es ignorado por Git.
- No modificar ningún archivo de `app/`, `tests/`, `docker-compose.yml` ni `phpunit.xml`.

**Qué cambiar**

Crear un worktree exclusivo desde el `HEAD` actual; no hacer `checkout` ni `switch` en la raíz compartida:

```bash
REPO=/home/cesar/Dev/muni/dispositivos-graneros
BASE="$(git -C "$REPO" rev-parse HEAD)"
ID="dispositivos-graneros-verificacion-$(date +%s)-$$"
WT="/tmp/ai-worktrees/$ID"
RAMA="bugfix/minimax-verificacion-correo-20261105"

mkdir -p /tmp/ai-worktrees
git -C "$REPO" worktree add "$WT" -b "$RAMA" "$BASE"
cd "$WT"
```

Registrar en `reporte.md` que los cinco cambios locales de la raíz fueron preservados y no forman parte de esta verificación.

**Test TDD completo**

```bash
set -eu
test "$(git status --porcelain=v1 --untracked-files=all | wc -l)" -eq 0
test "$(git branch --show-current)" = "bugfix/minimax-verificacion-correo-20261105"
test "$(git rev-parse HEAD)" = "$BASE"
```

**Verificación exacta y salida esperada**

```bash
git status
git branch --show-current
git worktree list
git diff --name-only origin/develop...HEAD
```

Esperado: worktree limpio, rama exclusiva y la lista de archivos de la rama ya existente. La raíz compartida seguirá mostrando los cinco cambios ajenos; no deben copiarse al worktree.

**Criterios de aceptación**

- No se toca ni se commitea ninguno de los cinco archivos modificados localmente.
- La verificación se ejecuta desde `$WT`.
- No se crea ningún archivo de credenciales dentro del repositorio.

## Tarea 2: Confirmar las correcciones de seguridad ya presentes

**Archivos exactos**

- Solo lectura: `app/Support/Seguridad/HuellaDeCuenta.php`.
- Solo lectura: `app/Filament/Pages/Auth/Ingresar.php`.
- Solo lectura: `tests/Feature/HuellaDeCuentaTest.php`.
- Solo lectura: `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.
- Solo lectura: `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.
- Registrar resultados en `reporte.md`.

**Qué cambiar**

No cambiar código: los commits `f5cf569` y `57a9a9a` ya contienen las correcciones.

El test de huella debe permanecer equivalente a:

```php
it('pliega formas de ancho completo antes de calcular la huella', function () {
    $normal = 'miguel@ejemplo.invalid';
    $anchoCompleto = 'ｍｉｇｕｅｌ@ejemplo.invalid';

    expect(HuellaDeCuenta::paraRegistro($anchoCompleto))
        ->toBe(HuellaDeCuenta::paraRegistro($normal))
        ->and(HuellaDeCuenta::paraLimitador($anchoCompleto))
        ->toBe(HuellaDeCuenta::paraLimitador($normal));
});
```

El test de ambas puertas con `APP_KEY` ausente debe permanecer equivalente a:

```php
it('las dos puertas usan una llave neutra cuando falta APP_KEY', function () {
    config(['app.key' => '']);

    $excepcion = null;
    $ingreso = null;
    $recuperacion = null;

    try {
        $ingreso = Ingresar::llaveDeCuenta('a@ejemplo.cl');
        $recuperacion = SolicitarRecuperacion::llaveDeCuenta('a@ejemplo.cl');
    } catch (Throwable $fallo) {
        $excepcion = $fallo::class;
    }

    expect($excepcion)->toBeNull()
        ->and($ingreso)->toBe('acceso-panel:cuenta:sin-correo')
        ->and($recuperacion)->toBe('recuperacion:sin-correo');
});
```

No crear otro test duplicado. Si cualquiera de estos tests falla, registrar la salida roja antes de considerar cualquier modificación.

**Comando exacto y salida esperada**

```bash
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/TopePorCuentaEnRecuperacionTest.php'
```

Esperado: código `0`, todos los tests focalizados en verde.

**Criterios de aceptación**

- La huella de `ｍｉｇｕｅｌ@ejemplo.invalid` coincide con la normal.
- La secuencia de respuestas y el cupo de recuperación son idénticos.
- Ninguna puerta propaga `RuntimeException` por `APP_KEY` ausente.
- No se modifica la implementación ya corregida.

## Tarea 3: Clasificar los hallazgos no aplicables y rectificar `reporte.md`

**Archivos exactos**

- Modificar solo `reporte.md`.
- No crear `AuditoriaFueraDeImagenTest.php`.
- No crear ni modificar `PinDelEscanerStrixGuardTest.php`.
- No añadir métodos de devolución al limitador.

**Qué cambiar**

Sustituir la afirmación falsa de `reporte.md:256-260` por evidencia actual:

- `git ls-files --error-unmatch reporte.md` termina con código `1`.
- `git check-ignore -q -- reporte.md` termina con código `0`.
- `.gitignore` contiene `/reporte.md`.
- `.dockerignore` contiene `*.md`.

Registrar también:

- `devolver()`/`devolverCupo()`: no aplican porque no existen.
- Auditoría fuera de imagen: no aplica porque el test no existe.
- Pin del escáner externo: no aplica; el test existente usa un binario falso temporal.
- `str_replace()` con cuarto argumento: no existe en la superficie `app/`/`tests/`.
- El piso de 800 ms y los recursos de Octane quedan documentados con referencias `docker-compose.yml:3-6`, `docker/docker-entrypoint.prod.sh:84-89`, `Dockerfile:253-257`.

**Test TDD completo**

```bash
set -eu

! rg -n 'devolverCupo|devolver[[:space:]]*\(' app tests
! rg -n 'RateLimiter::resetAttempts' app tests

test ! -e tests/Unit/AuditoriaFueraDeImagenTest.php
test ! -e tests/Unit/PinDelEscanerStrixGuardTest.php

! rg -n 'PinDelEscanerStrixGuardTest|/Dev/scripts/strix-guard/strix-guard' app tests
! rg -n 'str_replace[[:space:]]*\([^)]*,[^)]*,[^)]*,[^)]*\)' app tests

git ls-files --error-unmatch reporte.md >/dev/null 2>&1 && exit 1 || test "$?" -eq 1
git check-ignore -q -- reporte.md
grep -Fqx '/reporte.md' .gitignore
grep -Fqx '*.md' .dockerignore
```

**Comando exacto de verificación**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-hallazgos 3 'git ls-files --error-unmatch reporte.md >/dev/null 2>&1; test $? -eq 1'
```

**Salida esperada**

Código `0`, sin salida sensible. Las comprobaciones `rg` no deben producir coincidencias.

**Criterios de aceptación**

- Cada hallazgo no aplicable queda documentado con comando y código real.
- No se introduce `resetAttempts()` donde no existe función de devolución.
- No se modifica `.gitignore`, `.dockerignore`, `docker-compose.yml` ni `phpunit.xml`.

## Tarea 4: Verificar la rama dentro del contenedor correcto

**Archivos exactos**

- Modificar solo `reporte.md`.
- Crear archivos temporales únicamente fuera del repositorio.
- No modificar el compose versionado.

**Qué cambiar**

Primero localizar el contenedor que monta exactamente `$WT`:

```bash
docker ps --format '{{.Names}}\t{{.Mounts}}'
```

Para cada candidato:

```bash
docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

Solo es válido un candidato cuya salida contenga:

```text
$WT -> /app
```

No usar `control-acceso-graneros-app-frankenphp` salvo que la inspección confirme explícitamente `$WT -> /app`.

Registrar cada comando con el verificador:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-montaje 1 "docker ps --format '{{.Names}}\t{{.Mounts}}'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-montaje 2 "docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{\"\\n\"}}{{end}}'"
```

Si no existe un contenedor válido, levantar un stack temporal sin tocar el repositorio:

```bash
TMP="$(mktemp -d /tmp/dispositivos-graneros-compose.XXXXXX)"
PROJECT="dg-verify-$(date +%s)-$$"
cp "$WT/docker-compose.yml" "$TMP/docker-compose.yml"

sed -i -E \
  "s/(container_name: )dispositivos-graneros-app-(frankenphp|worker|mariadb|redis)/\1${PROJECT}-\2/" \
  "$TMP/docker-compose.yml"

umask 077
REDIS_PASSWORD="$(openssl rand -hex 32)"
REDIS_ACL_FILE="$TMP/redis.acl"

printf 'user default off\nuser app on >%s ~* &* +@read +@write +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@scripting +@transaction +@connection -@admin -@dangerous -acl -config -debug -module\nuser healthcheck on >%s +ping\n' \
  "$REDIS_PASSWORD" "$REDIS_PASSWORD" > "$REDIS_ACL_FILE"

chmod 0640 "$REDIS_ACL_FILE"
export COMPOSE_PROJECT_NAME="$PROJECT"
export REDIS_ACL_FILE

docker compose \
  --project-directory "$WT" \
  -f "$TMP/docker-compose.yml" \
  -p "$PROJECT" up -d --wait app
```

No imprimir `REDIS_PASSWORD`, `REDIS_ACL_FILE` ni ningún entorno completo. Si el archivo ACL necesita propietario de Redis, ajustar permisos fuera del repositorio según `docs/redis-acl.md`; no escribirlo en el repo.

Usar siempre el esquema de pruebas del `phpunit.xml`:

```bash
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec <app-valido> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'
```

Registrar cada uno:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-migracion 4 "docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-suite 5 "docker exec <app-valido> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dispositivos-graneros-phpstan 6 "docker exec <app-valido> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'"
```

**Salida esperada**

- Migración: código `0`, migraciones y seed completados.
- Suite: código `0`; si termina en `1`, registrar literalmente cada fallo y clasificarlo contra `git diff --name-only origin/develop...HEAD`.
- PHPStan: código `0` y `[OK] No errors`.
- Si `verificar.sh` está bloqueado, registrar el motivo literal y el comando equivalente que sí se ejecutó.

Al terminar, si se levantó stack temporal:

```bash
docker compose --project-directory "$WT" -f "$TMP/docker-compose.yml" -p "$PROJECT" down
```

**Criterios de aceptación**

- La suite corre dentro de un contenedor que monta `$WT`, nunca otro checkout.
- No se modifica ni se commitea un compose temporal.
- Los fallos de `tests/Unit/RedisAclTest.php` o `tests/Unit/VersionDeFrankenphpTest.php` solo se clasifican como preexistentes si no aparecen en `git diff --name-only origin/develop...HEAD`.
- La salida literal y el código real quedan en `reporte.md`.

## Tarea 5: Cierre y evidencia consistente

**Archivos exactos**

- Modificar solo `reporte.md`.
- No modificar archivos de aplicación, tests ajenos o configuración.

**Qué cambiar**

Añadir una sección final de verificación que incluya:

```bash
git diff --name-only origin/develop...HEAD
git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/'
git diff --check
```

El árbol del worktree exclusivo debe quedar limpio. `reporte.md` no debe aparecer porque está ignorado. La raíz compartida conservará sus cinco cambios ajenos.

No crear un commit vacío. Si la verificación no requiere cambios de código, no hay commit nuevo. Si apareciera una regresión real de esta rama, hacer un único commit Conventional Commit para ese cambio, sin incluir modificaciones ajenas.

**Test completo**

```bash
set -eu
test -z "$(git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/' || true)"
git diff --check
git status --porcelain=v1 --untracked-files=all
```

**Salida esperada**

Código `0` y ninguna salida del primer ni tercer comando.

**Criterios de aceptación**

- `reporte.md` contiene evidencia actual, literal y sin secretos.
- El árbol del worktree de verificación está limpio.
- No se publican cambios, no se hace push, no se abre PR y no se hace merge.
- No se ocultan ni revierten los cinco cambios locales ajenos.

## Fuera de alcance

- Cambiar el comportamiento de autenticación, recuperación, huellas o limitadores ya corregidos.
- Implementar `devolver()`/`devolverCupo()` donde no existe.
- Tocar `docker-compose.yml`, `docker-compose.prod.yml`, `phpunit.xml`, `Dockerfile`, `.env.example`, plantillas de entorno o archivos ACL versionados.
- Crear o corregir `AuditoriaFueraDeImagenTest.php` o `PinDelEscanerStrixGuardTest.php`.
- Modificar los cinco tests locales ajenos.
- Leer, imprimir, copiar o resumir secretos, credenciales, tokens, certificados, `.env` o archivos SOPS.
- Commit, push, publicación, PR o merge, salvo un commit estrictamente necesario por una regresión real confirmada.

PLAN_LISTO
