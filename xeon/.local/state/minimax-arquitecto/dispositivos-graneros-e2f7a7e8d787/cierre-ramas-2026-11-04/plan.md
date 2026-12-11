## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git muestran:
  - Rama: `bugfix/claude-correo-en-log-2026-10-29`.
  - `HEAD`: `06be044`.
  - Rama divergente de `origin/develop`; no cambiar de rama ni de worktree.
  - Cambio visible: `tests/Feature/HookPrePushGateStrixTest.php`.
- Hay cuatro archivos con `skip-worktree` (`git ls-files -v`): `.githooks/pre-commit`, `.githooks/pre-push`, `AGENTS.md` y `CLAUDE.md`. Solo `.githooks/pre-push` contiene cambios pendientes de esta tarea; los otros tres quedan fuera.
- `.githooks/pre-push:26` ya conserva la cadena hacia el hook original. La versión local pendiente añade:
  - Revalidación del pin mediante `verificar_pin()` en las líneas 85-94 y 129-131.
  - Escaneo seguro de ramas nuevas en la línea 127, usando `--not --remotes=<remoto>` solo cuando el remoto es válido; en otro caso usa `--do-walk`.
- `tests/Feature/HookPrePushGateStrixTest.php:25-27,48-151` ya prepara el repositorio temporal con hooks inactivos y activa el wrapper solo durante el push bajo prueba; no usa `--no-verify`.
- El cambio visible actual eliminó `ExecutableFinder` y los tres `->skip(...)`. Es incorrecto para el contenedor: `Dockerfile:181-202` instala `curl`, `supervisor`, `mariadb-client`, Node y npm, pero no garantiza `bash`, `git` ni `sha256sum`. Deben restaurarse los skips condicionales.
- `config/auth.php:31`, `app/Filament/Pages/Auth/SolicitarRecuperacion.php:106-301`, `app/Notifications/Auth/RestablecerContrasenaNotification.php:27`, `app/Listeners/RegistrarAcceso.php:26-107` y `CHANGELOG.md:81-133` ya contienen el endurecimiento de recuperación y la documentación visible. No reimplementar ni duplicar.
- El repositorio real usa `sistema_test` y credenciales `sistema` en `Makefile:66-67` y `docker-compose.yml:53-55,132-135`; por tanto, no asumir `graneros_test` para este checkout. Usar preferentemente `tools/dev/test-aislado.sh:13-151`, que obtiene las credenciales del contenedor sin imprimirlas.
- No existe `reporte.md` en la raíz. `.superpowers/` está ignorado y contiene artefactos históricos; no tocarlo. `bloqueo.md` queda intacto.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección puntual de un hook, su prueba de integración y el cierre/verificación de una rama; introducir un patrón no aporta una abstracción útil.

## Tarea 1: Cerrar el contrato del hook y su prueba

**Archivos exactos a modificar:**

- `.githooks/pre-push`
- `tests/Feature/HookPrePushGateStrixTest.php`

Primero hacer visible únicamente el archivo pendiente:

```bash
git update-index --no-skip-worktree .githooks/pre-push
```

No ejecutar `git update-index` sobre `.githooks/pre-commit`, `AGENTS.md` ni `CLAUDE.md`.

### Qué cambiar

En `.githooks/pre-push` conservar:

```bash
printf '%s\n' "$updates" | "$original" "$@"
```

Conservar `verificar_pin()` y su llamada antes de cada ejecución del escáner. Para una rama nueva, el contrato debe ser:

```bash
rango="$local_sha --do-walk"
strix_remoto="${1:?strix-guard: falta el nombre del remoto del push}"
strix_remotos=$'\n'"$(git remote </dev/null 2>/dev/null)"$'\n'

if [[ "$strix_remoto" =~ ^[A-Za-z0-9_][A-Za-z0-9._-]*$ &&
      "$strix_remotos" == *$'\n'"$strix_remoto"$'\n'* &&
      "$strix_remotos" != *$'\n'"$strix_remoto/"* ]]; then
    rango="$local_sha --not --remotes=$strix_remoto"
fi
```

Para una rama existente, conservar:

```bash
rango="$remote_sha..$local_sha"
```

En `tests/Feature/HookPrePushGateStrixTest.php`, restaurar:

```php
use Symfony\Component\Process\ExecutableFinder;
```

y el helper completo:

```php
function herramientaQueFaltaParaElGateStrix(): ?string
{
    $buscador = new ExecutableFinder;

    foreach (['bash', 'git', 'sha256sum'] as $binario) {
        if ($buscador->find($binario) === null) {
            return $binario;
        }
    }

    return null;
}
```

Cada caso debe finalizar con:

```php
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);
```

Los tres tests TDD completos deben comprobar:

```php
it('pide al escáner todos los commits no publicados cuando la rama es nueva en el remoto', function () {
    ['repo' => $repo, 'remoto' => $remoto] = escenarioParaElGateStrix();
    $sha = commitParaElGateStrix($repo, 'cambio.txt', "contenido limpio\n");

    $push = pushConElGateStrix($repo, ['develop:refs/heads/feat/nueva']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect(argumentosDelGateStrix($repo))
        ->not->toBeEmpty("el gate no invocó al escáner:\n".$salida)
        ->and(argumentosDelGateStrix($repo)[0] ?? '')
        ->toBe('secreto')
        ->and(rangoEscaneadoPorElGateStrix($repo))
        ->toBe($sha.' --not --remotes=origin')
        ->and($push->isSuccessful())
        ->toBeTrue("el gate bloqueó un envío sin secretos:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'feat/nueva'))
        ->toBe($sha);
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);

it('bloquea el envío cuando hay un secreto en un commit intermedio de una rama nueva', function () {
    ['repo' => $repo, 'remoto' => $remoto] = escenarioParaElGateStrix();

    commitParaElGateStrix($repo, 'secreto.txt', marcadorSecretoDelGateStrix()."\n");
    commitParaElGateStrix($repo, 'otro.txt', "sin relación con el secreto\n");

    $push = pushConElGateStrix($repo, ['develop:refs/heads/feat/nueva']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect($push->isSuccessful())
        ->toBeFalse("el gate dejó pasar un envío con un secreto en un commit intermedio:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'feat/nueva'))
        ->toBeNull();
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);

it('pide al escáner solo lo que falta en el remoto cuando la rama ya existe', function () {
    ['repo' => $repo, 'remoto' => $remoto, 'base' => $base] = escenarioParaElGateStrix();
    $sha = commitParaElGateStrix($repo, 'cambio.txt', "contenido limpio\n");

    $push = pushConElGateStrix($repo, ['develop']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect(rangoEscaneadoPorElGateStrix($repo))
        ->toBe($base.'..'.$sha)
        ->and($push->isSuccessful())
        ->toBeTrue("el gate bloqueó un envío sin secretos:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'develop'))
        ->toBe($sha);
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);
```

### Verificación exacta

```bash
bash -n .githooks/pre-push
php -l tests/Feature/HookPrePushGateStrixTest.php
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushGateStrixTest.php
```

Salida esperada:

- Host con herramientas: `3 passed`, código `0`.
- Contenedor sin herramientas: `3 skipped`, código `0`.
- Nunca debe haber fallos de infraestructura ni `--no-verify`.

### Criterios de aceptación

- Rama nueva: `sha --not --remotes=origin`.
- Secreto en commit intermedio: push rechazado.
- Rama existente: `base..head`.
- El pin se verifica antes de cada escaneo.
- Solo `.githooks/pre-push` pierde `skip-worktree`.
- El diff nuevo permanece por debajo de 20 KB.

## Tarea 2: Ejecutar la suite y PHPStan

**Archivos exactos:**

- `reporte.md`, temporal y local.
- Ningún archivo de código adicional.

Registrar cada comando con código real mediante:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 1 \
'bash -n .githooks/pre-push && php -l tests/Feature/HookPrePushGateStrixTest.php && php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushGateStrixTest.php'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 2 \
'tools/dev/test-aislado.sh cierre_correo_full'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 3 \
'./vendor/bin/pint --test'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo final \
'./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

PHPStan debe terminar con código `0` y sin errores; `phpstan.neon:5` fija nivel 8.

Si se usa el stack externo ya verificado por la sesión, ejecutar exactamente:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc \
'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
```

```bash
docker exec feria-cierre-hmac-app-1 sh -lc \
'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
```

Solo usar esos comandos si el contenedor confirmado monta este worktree. Para este checkout, la vía documentada y coherente con `Makefile:66-67` es `tools/dev/test-aislado.sh`.

Si hay que levantar Compose, no usar los nombres fijos de otro worktree. Generar valores efímeros sin imprimirlos:

```bash
set -euo pipefail
tmp_dir="$(mktemp -d)"
trap 'rm -rf "$tmp_dir"' EXIT
acl_file="$tmp_dir/redis.acl"
db_root_password="$(openssl rand -base64 32)"
redis_password="$(openssl rand -base64 32)"

printf 'user default off\nuser app on >%s ~* &* +@read +@write ...\nuser healthcheck on >%s +ping\n' \
  "$redis_password" "$redis_password" > "$acl_file"

chmod 0640 "$acl_file"

COMPOSE_PROJECT_NAME=cierre_correo_20261104 \
DB_ROOT_PASSWORD="$db_root_password" \
REDIS_PASSWORD="$redis_password" \
REDIS_ACL_FILE="$acl_file" \
docker compose -p cierre_correo_20261104 up -d
```

No imprimir variables, ACL ni valores de credenciales.

### Reporte obligatorio

`reporte.md` debe registrar:

- Estado inicial y archivos realmente pendientes.
- Diferencia `git diff --name-only origin/develop...HEAD`.
- Cada comando, código de salida y recuento real.
- Fallos preexistentes únicamente si aparecen en la corrida real.
- Evidencia de que no pertenecen al diff.
- Que no se corrigieron tests fuera de alcance.
- Que no se tocaron `.env*`, `.secretos/`, `.superpowers/` ni `bloqueo.md`.

No copiar secretos ni mensajes que contengan valores sensibles; conservar solo nombres de variables y reemplazar valores por `<REDACTADO>`.

### Criterios de aceptación

- No declarar verde una corrida con código distinto de `0`.
- Si la vía correcta produce `823 passed, 13 skipped, 4497 assertions`, registrarlo.
- Si aparecen fallos preexistentes, documentar el número real y la salida no sensible.
- No inventar los fallos de los archivos indicados por la sesión: en este checkout varios no existen y eso debe quedar documentado.

## Tarea 3: Changelog, commit y árbol limpio

**Archivos exactos:**

- `.githooks/pre-push`
- `tests/Feature/HookPrePushGateStrixTest.php`
- `CHANGELOG.md`, solo si la comprobación detecta que falta la entrada visible.
- `reporte.md`, temporal; no debe entrar al commit final.

`CHANGELOG.md:81-133` ya documenta el endurecimiento visible de recuperación: tope por cuenta, respuesta uniforme, reloj común, huella canónica, cola cifrada y fallos de transporte neutralizados. La integración de `develop` no es visible para operadores, así que no añadir una entrada artificial ni duplicar contenido.

Antes del commit:

```bash
git diff --check -- .githooks/pre-push tests/Feature/HookPrePushGateStrixTest.php
git status --short --untracked-files=all
git diff --name-only -- .env .env.example .env.sample .env.template .env.dist
git diff --name-only -- .superpowers reporte.md .secretos
```

El commit debe incluir solo las dos rutas de la tarea:

```bash
git commit --only \
  -m "fix(hooks): escanea todos los commits no publicados" \
  -- .githooks/pre-push tests/Feature/HookPrePushGateStrixTest.php
```

No usar `--no-verify`, no publicar y no abrir PR.

Después del commit, eliminar el `reporte.md` temporal para que el árbol quede limpio:

```bash
rm -f reporte.md
git status --short --branch
git diff --name-only
git diff --cached --name-only
git diff --name-only origin/develop...HEAD
git log -1 --oneline
```

### Criterios de aceptación

- `git status --short` queda vacío.
- El commit usa tipo permitido (`fix`) y mensaje en español.
- El commit solo contiene el hook y su prueba.
- No aparecen `reporte.md`, `.superpowers/`, `.secretos/`, plantillas de entorno ni archivos ajenos.
- `.githooks/pre-commit`, `AGENTS.md`, `CLAUDE.md` y `bloqueo.md` permanecen intactos.
- No hay push, PR ni merge.

## Fuera de alcance

- Cambiar el comportamiento de recuperación de contraseña ya implementado.
- Modificar `CHANGELOG.md` con entradas duplicadas.
- Corregir fallos preexistentes de suites de feria, desenlace, Redis o semilla.
- Modificar `Dockerfile`, `docker-compose*.yml`, `Makefile`, `phpstan.neon` o plantillas `.env*`.
- Leer, imprimir o modificar `.env`, `.secretos/`, llaves, certificados, `auth.json` o ACLs con valores reales.
- Editar o borrar cualquier `bloqueo.md`.
- Tocar `.githooks/pre-commit`, `AGENTS.md`, `CLAUDE.md` u otros archivos `skip-worktree`.
- Añadir informes, logs o `.superpowers/` al commit.
- Hacer `git push`, abrir PR o hacer merge.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git muestran:
  - Rama: `bugfix/claude-correo-en-log-2026-10-29`.
  - `HEAD`: `06be044`.
  - Rama divergente de `origin/develop`; no cambiar de rama ni de worktree.
  - Cambio visible: `tests/Feature/HookPrePushGateStrixTest.php`.
- Hay cuatro archivos con `skip-worktree` (`git ls-files -v`): `.githooks/pre-commit`, `.githooks/pre-push`, `AGENTS.md` y `CLAUDE.md`. Solo `.githooks/pre-push` contiene cambios pendientes de esta tarea; los otros tres quedan fuera.
- `.githooks/pre-push:26` ya conserva la cadena hacia el hook original. La versión local pendiente añade:
  - Revalidación del pin mediante `verificar_pin()` en las líneas 85-94 y 129-131.
  - Escaneo seguro de ramas nuevas en la línea 127, usando `--not --remotes=<remoto>` solo cuando el remoto es válido; en otro caso usa `--do-walk`.
- `tests/Feature/HookPrePushGateStrixTest.php:25-27,48-151` ya prepara el repositorio temporal con hooks inactivos y activa el wrapper solo durante el push bajo prueba; no usa `--no-verify`.
- El cambio visible actual eliminó `ExecutableFinder` y los tres `->skip(...)`. Es incorrecto para el contenedor: `Dockerfile:181-202` instala `curl`, `supervisor`, `mariadb-client`, Node y npm, pero no garantiza `bash`, `git` ni `sha256sum`. Deben restaurarse los skips condicionales.
- `config/auth.php:31`, `app/Filament/Pages/Auth/SolicitarRecuperacion.php:106-301`, `app/Notifications/Auth/RestablecerContrasenaNotification.php:27`, `app/Listeners/RegistrarAcceso.php:26-107` y `CHANGELOG.md:81-133` ya contienen el endurecimiento de recuperación y la documentación visible. No reimplementar ni duplicar.
- El repositorio real usa `sistema_test` y credenciales `sistema` en `Makefile:66-67` y `docker-compose.yml:53-55,132-135`; por tanto, no asumir `graneros_test` para este checkout. Usar preferentemente `tools/dev/test-aislado.sh:13-151`, que obtiene las credenciales del contenedor sin imprimirlas.
- No existe `reporte.md` en la raíz. `.superpowers/` está ignorado y contiene artefactos históricos; no tocarlo. `bloqueo.md` queda intacto.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección puntual de un hook, su prueba de integración y el cierre/verificación de una rama; introducir un patrón no aporta una abstracción útil.

## Tarea 1: Cerrar el contrato del hook y su prueba

**Archivos exactos a modificar:**

- `.githooks/pre-push`
- `tests/Feature/HookPrePushGateStrixTest.php`

Primero hacer visible únicamente el archivo pendiente:

```bash
git update-index --no-skip-worktree .githooks/pre-push
```

No ejecutar `git update-index` sobre `.githooks/pre-commit`, `AGENTS.md` ni `CLAUDE.md`.

### Qué cambiar

En `.githooks/pre-push` conservar:

```bash
printf '%s\n' "$updates" | "$original" "$@"
```

Conservar `verificar_pin()` y su llamada antes de cada ejecución del escáner. Para una rama nueva, el contrato debe ser:

```bash
rango="$local_sha --do-walk"
strix_remoto="${1:?strix-guard: falta el nombre del remoto del push}"
strix_remotos=$'\n'"$(git remote </dev/null 2>/dev/null)"$'\n'

if [[ "$strix_remoto" =~ ^[A-Za-z0-9_][A-Za-z0-9._-]*$ &&
      "$strix_remotos" == *$'\n'"$strix_remoto"$'\n'* &&
      "$strix_remotos" != *$'\n'"$strix_remoto/"* ]]; then
    rango="$local_sha --not --remotes=$strix_remoto"
fi
```

Para una rama existente, conservar:

```bash
rango="$remote_sha..$local_sha"
```

En `tests/Feature/HookPrePushGateStrixTest.php`, restaurar:

```php
use Symfony\Component\Process\ExecutableFinder;
```

y el helper completo:

```php
function herramientaQueFaltaParaElGateStrix(): ?string
{
    $buscador = new ExecutableFinder;

    foreach (['bash', 'git', 'sha256sum'] as $binario) {
        if ($buscador->find($binario) === null) {
            return $binario;
        }
    }

    return null;
}
```

Cada caso debe finalizar con:

```php
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);
```

Los tres tests TDD completos deben comprobar:

```php
it('pide al escáner todos los commits no publicados cuando la rama es nueva en el remoto', function () {
    ['repo' => $repo, 'remoto' => $remoto] = escenarioParaElGateStrix();
    $sha = commitParaElGateStrix($repo, 'cambio.txt', "contenido limpio\n");

    $push = pushConElGateStrix($repo, ['develop:refs/heads/feat/nueva']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect(argumentosDelGateStrix($repo))
        ->not->toBeEmpty("el gate no invocó al escáner:\n".$salida)
        ->and(argumentosDelGateStrix($repo)[0] ?? '')
        ->toBe('secreto')
        ->and(rangoEscaneadoPorElGateStrix($repo))
        ->toBe($sha.' --not --remotes=origin')
        ->and($push->isSuccessful())
        ->toBeTrue("el gate bloqueó un envío sin secretos:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'feat/nueva'))
        ->toBe($sha);
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);

it('bloquea el envío cuando hay un secreto en un commit intermedio de una rama nueva', function () {
    ['repo' => $repo, 'remoto' => $remoto] = escenarioParaElGateStrix();

    commitParaElGateStrix($repo, 'secreto.txt', marcadorSecretoDelGateStrix()."\n");
    commitParaElGateStrix($repo, 'otro.txt', "sin relación con el secreto\n");

    $push = pushConElGateStrix($repo, ['develop:refs/heads/feat/nueva']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect($push->isSuccessful())
        ->toBeFalse("el gate dejó pasar un envío con un secreto en un commit intermedio:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'feat/nueva'))
        ->toBeNull();
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);

it('pide al escáner solo lo que falta en el remoto cuando la rama ya existe', function () {
    ['repo' => $repo, 'remoto' => $remoto, 'base' => $base] = escenarioParaElGateStrix();
    $sha = commitParaElGateStrix($repo, 'cambio.txt', "contenido limpio\n");

    $push = pushConElGateStrix($repo, ['develop']);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect(rangoEscaneadoPorElGateStrix($repo))
        ->toBe($base.'..'.$sha)
        ->and($push->isSuccessful())
        ->toBeTrue("el gate bloqueó un envío sin secretos:\n".$salida)
        ->and(shaEnElRemotoDelGateStrix($remoto, 'develop'))
        ->toBe($sha);
})->skip(
    herramientaQueFaltaParaElGateStrix() !== null,
    'el gate usa bash, git y sha256sum: el entorno no los tiene',
);
```

### Verificación exacta

```bash
bash -n .githooks/pre-push
php -l tests/Feature/HookPrePushGateStrixTest.php
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushGateStrixTest.php
```

Salida esperada:

- Host con herramientas: `3 passed`, código `0`.
- Contenedor sin herramientas: `3 skipped`, código `0`.
- Nunca debe haber fallos de infraestructura ni `--no-verify`.

### Criterios de aceptación

- Rama nueva: `sha --not --remotes=origin`.
- Secreto en commit intermedio: push rechazado.
- Rama existente: `base..head`.
- El pin se verifica antes de cada escaneo.
- Solo `.githooks/pre-push` pierde `skip-worktree`.
- El diff nuevo permanece por debajo de 20 KB.

## Tarea 2: Ejecutar la suite y PHPStan

**Archivos exactos:**

- `reporte.md`, temporal y local.
- Ningún archivo de código adicional.

Registrar cada comando con código real mediante:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 1 \
'bash -n .githooks/pre-push && php -l tests/Feature/HookPrePushGateStrixTest.php && php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HookPrePushGateStrixTest.php'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 2 \
'tools/dev/test-aislado.sh cierre_correo_full'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo 3 \
'./vendor/bin/pint --test'
```

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cierre-correo final \
'./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

PHPStan debe terminar con código `0` y sin errores; `phpstan.neon:5` fija nivel 8.

Si se usa el stack externo ya verificado por la sesión, ejecutar exactamente:

```bash
docker exec feria-cierre-hmac-app-1 sh -lc \
'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
```

```bash
docker exec feria-cierre-hmac-app-1 sh -lc \
'export DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
```

Solo usar esos comandos si el contenedor confirmado monta este worktree. Para este checkout, la vía documentada y coherente con `Makefile:66-67` es `tools/dev/test-aislado.sh`.

Si hay que levantar Compose, no usar los nombres fijos de otro worktree. Generar valores efímeros sin imprimirlos:

```bash
set -euo pipefail
tmp_dir="$(mktemp -d)"
trap 'rm -rf "$tmp_dir"' EXIT
acl_file="$tmp_dir/redis.acl"
db_root_password="$(openssl rand -base64 32)"
redis_password="$(openssl rand -base64 32)"

printf 'user default off\nuser app on >%s ~* &* +@read +@write ...\nuser healthcheck on >%s +ping\n' \
  "$redis_password" "$redis_password" > "$acl_file"

chmod 0640 "$acl_file"

COMPOSE_PROJECT_NAME=cierre_correo_20261104 \
DB_ROOT_PASSWORD="$db_root_password" \
REDIS_PASSWORD="$redis_password" \
REDIS_ACL_FILE="$acl_file" \
docker compose -p cierre_correo_20261104 up -d
```

No imprimir variables, ACL ni valores de credenciales.

### Reporte obligatorio

`reporte.md` debe registrar:

- Estado inicial y archivos realmente pendientes.
- Diferencia `git diff --name-only origin/develop...HEAD`.
- Cada comando, código de salida y recuento real.
- Fallos preexistentes únicamente si aparecen en la corrida real.
- Evidencia de que no pertenecen al diff.
- Que no se corrigieron tests fuera de alcance.
- Que no se tocaron `.env*`, `.secretos/`, `.superpowers/` ni `bloqueo.md`.

No copiar secretos ni mensajes que contengan valores sensibles; conservar solo nombres de variables y reemplazar valores por `<REDACTADO>`.

### Criterios de aceptación

- No declarar verde una corrida con código distinto de `0`.
- Si la vía correcta produce `823 passed, 13 skipped, 4497 assertions`, registrarlo.
- Si aparecen fallos preexistentes, documentar el número real y la salida no sensible.
- No inventar los fallos de los archivos indicados por la sesión: en este checkout varios no existen y eso debe quedar documentado.

## Tarea 3: Changelog, commit y árbol limpio

**Archivos exactos:**

- `.githooks/pre-push`
- `tests/Feature/HookPrePushGateStrixTest.php`
- `CHANGELOG.md`, solo si la comprobación detecta que falta la entrada visible.
- `reporte.md`, temporal; no debe entrar al commit final.

`CHANGELOG.md:81-133` ya documenta el endurecimiento visible de recuperación: tope por cuenta, respuesta uniforme, reloj común, huella canónica, cola cifrada y fallos de transporte neutralizados. La integración de `develop` no es visible para operadores, así que no añadir una entrada artificial ni duplicar contenido.

Antes del commit:

```bash
git diff --check -- .githooks/pre-push tests/Feature/HookPrePushGateStrixTest.php
git status --short --untracked-files=all
git diff --name-only -- .env .env.example .env.sample .env.template .env.dist
git diff --name-only -- .superpowers reporte.md .secretos
```

El commit debe incluir solo las dos rutas de la tarea:

```bash
git commit --only \
  -m "fix(hooks): escanea todos los commits no publicados" \
  -- .githooks/pre-push tests/Feature/HookPrePushGateStrixTest.php
```

No usar `--no-verify`, no publicar y no abrir PR.

Después del commit, eliminar el `reporte.md` temporal para que el árbol quede limpio:

```bash
rm -f reporte.md
git status --short --branch
git diff --name-only
git diff --cached --name-only
git diff --name-only origin/develop...HEAD
git log -1 --oneline
```

### Criterios de aceptación

- `git status --short` queda vacío.
- El commit usa tipo permitido (`fix`) y mensaje en español.
- El commit solo contiene el hook y su prueba.
- No aparecen `reporte.md`, `.superpowers/`, `.secretos/`, plantillas de entorno ni archivos ajenos.
- `.githooks/pre-commit`, `AGENTS.md`, `CLAUDE.md` y `bloqueo.md` permanecen intactos.
- No hay push, PR ni merge.

## Fuera de alcance

- Cambiar el comportamiento de recuperación de contraseña ya implementado.
- Modificar `CHANGELOG.md` con entradas duplicadas.
- Corregir fallos preexistentes de suites de feria, desenlace, Redis o semilla.
- Modificar `Dockerfile`, `docker-compose*.yml`, `Makefile`, `phpstan.neon` o plantillas `.env*`.
- Leer, imprimir o modificar `.env`, `.secretos/`, llaves, certificados, `auth.json` o ACLs con valores reales.
- Editar o borrar cualquier `bloqueo.md`.
- Tocar `.githooks/pre-commit`, `AGENTS.md`, `CLAUDE.md` u otros archivos `skip-worktree`.
- Añadir informes, logs o `.superpowers/` al commit.
- Hacer `git push`, abrir PR o hacer merge.

PLAN_LISTO
