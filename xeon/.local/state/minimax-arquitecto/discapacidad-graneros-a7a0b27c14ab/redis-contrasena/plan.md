## Diagnóstico

- `docker-compose.prod.yml:172-173` solo redefine `restart` para Redis. No declara `command`, `requirepass`, `healthcheck`, `secrets` ni contraseña.
- `docker-compose.yml:218-226` levanta `redis:7-alpine` únicamente en `red_interna`; por eso `redis-cli ping` responde sin autenticación.
- `docker-compose.prod.yml:61-85`, `111-123` y `149-153` no pasan credenciales Redis a `app`, `worker` ni `reverb`. Además, `reverb` hereda `env_file: [.env]` desde `docker-compose.yml:171-174`.
- `config/database.php:151-176` admite `env('REDIS_PASSWORD')`, pero no puede leer un secreto montado como archivo.
- `.github/workflows/ci-cd.yml:602-659` ya aplica `umask 077` y descifra `secretos-graneros/inclusion/produccion.enc.env`; actualmente solo extrae `RESPALDO_CLAVE` en `:668-676`.
- `app/Privacidad/TitularesVencidosPorAtencion.php:38` usa `subMonths`, cuyo overflow desplaza el corte de marzo 31 menos un mes hasta marzo 3.
- `tests/Feature/Privacidad/RetencionYVerificacionTest.php:13-44` usa transacciones y helpers existentes, pero no congela el reloj ni cubre fin de mes.
- `docs/seguridad-strix-20261024.md:49-63` es la revisión previa disponible; no menciona Redis ni el overflow de retención. Sus restricciones de no reescribir histórico ni ejecutar SQL se conservan.
- No se editó ningún archivo. `sesion` no está instalado; el árbol ya tenía cambios ajenos en `develop`.

## Tarea 1: Exigir autenticación Redis sin filtrar la contraseña

Archivos:

- Crear `tests/Feature/Seguridad/RedisAutenticadoTest.php`.
- Modificar `docker-compose.prod.yml`.
- Modificar `config/database.php`.
- Modificar `.github/workflows/ci-cd.yml`.
- Modificar `.gitignore`.
- Modificar `README.md`.
- En el repositorio externo `secretos-graneros`, modificar mediante SOPS `inclusion/produccion.enc.env` para agregar la variable `REDIS_PASSWORD`; nunca imprimir ni copiar su valor.

Test TDD completo, crear primero:

```php
<?php

declare(strict_types=1);

$compose = static fn (): string => (string) file_get_contents(
    base_path('docker-compose.prod.yml')
);

$bloqueDeServicio = static function (string $contenido, string $servicio): string {
    preg_match(
        '/^  '.preg_quote($servicio, '/').':\R(.*?)(?=^  [a-zA-Z0-9_-]+:\R|\z)/ms',
        $contenido,
        $coincidencia,
    );

    return $coincidencia[0] ?? '';
};

it('declara el secreto Docker local y lo mantiene fuera de git', function () use ($compose): void {
    $gitignore = (string) file_get_contents(base_path('.gitignore'));

    expect($compose())
        ->toMatch('/^secrets:\R  redis_password:\R    file:\s+\.\/\.redis_password\s*$/m')
        ->and($gitignore)
        ->toMatch('/^\/\.redis_password$/m')
        ->toMatch('/^\/\.redis_password\.nuevo$/m');
});

it('monta el secreto en todos los consumidores sin pasarlo por environment', function () use ($compose, $bloqueDeServicio): void {
    $contenido = $compose();

    foreach (['app', 'worker', 'reverb'] as $servicio) {
        $bloque = $bloqueDeServicio($contenido, $servicio);

        expect($bloque)
            ->not->toBe('')
            ->toMatch('/^\s+secrets:\R\s+- redis_password$/m')
            ->not->toMatch('/^\s*(?:-\s*)?(?:REDIS_PASSWORD|REDISCLI_AUTH)(?:=|:)/m');
    }

    expect($bloqueDeServicio($contenido, 'reverb'))
        ->toContain('env_file: !override []');
});

it('genera requirepass en archivo privado y usa REDISCLI_AUTH solo para el healthcheck', function () use ($compose, $bloqueDeServicio): void {
    $redis = $bloqueDeServicio($compose(), 'redis');

    expect($redis)
        ->toContain('umask 077')
        ->toContain('password="$$(cat /run/secrets/redis_password)"')
        ->toContain('requirepass %s')
        ->toContain('/tmp/redis.conf')
        ->toContain('exec redis-server /tmp/redis.conf')
        ->toContain('REDISCLI_AUTH="$$(cat /run/secrets/redis_password)"')
        ->not->toMatch('/--requirepass\b/')
        ->not->toMatch('/redis-cli\s+-a\b/');
});

it('permite a Laravel leer el secreto montado sin exigir REDIS_PASSWORD en el entorno', function (): void {
    $database = (string) file_get_contents(base_path('config/database.php'));

    expect($database)
        ->toContain("is_readable('/run/secrets/redis_password')")
        ->toContain("file_get_contents('/run/secrets/redis_password')")
        ->toMatch("/'password'\s*=>\s*\\\$redisPassword/")
        ->not->toMatch("/'password'\s*=>\s*env\('REDIS_PASSWORD'/");
});

it('materializa REDIS_PASSWORD desde SOPS sin exportarla ni conservarla en .env', function (): void {
    $workflow = (string) file_get_contents(base_path('.github/workflows/ci-cd.yml'));

    $descifrado = strpos($workflow, 'sops --decrypt --input-type dotenv --output-type dotenv "$SECRETOS/inclusion/produccion.enc.env" > .env.nuevo');
    $extraccion = strpos($workflow, 'REDIS_PASSWORD_VALUE="$(sed -n \'s/^REDIS_PASSWORD=//p\' .env.nuevo | head -1 || true)"');
    $validacion = strpos($workflow, "grep -qE '^[A-Za-z0-9._~+/=-]+$'");
    $escritura = strpos($workflow, 'printf \'%s\n\' "$REDIS_PASSWORD_VALUE" > .redis_password.nuevo');
    $limpieza = strpos($workflow, "sed -i '/^REDIS_PASSWORD=/d' .env.nuevo");
    $movimientoSecreto = strpos($workflow, 'mv .redis_password.nuevo .redis_password');
    $movimientoEnv = strpos($workflow, 'mv .env.nuevo .env');

    foreach ([$descifrado, $extraccion, $validacion, $escritura, $limpieza, $movimientoSecreto, $movimientoEnv] as $posicion) {
        expect($posicion)->not->toBeFalse();
    }

    expect($descifrado)
        ->toBeLessThan($extraccion)
        ->and($extraccion)->toBeLessThan($validacion)
        ->and($validacion)->toBeLessThan($escritura)
        ->and($escritura)->toBeLessThan($limpieza)
        ->and($limpieza)->toBeLessThan($movimientoSecreto)
        ->and($movimientoSecreto)->toBeLessThan($movimientoEnv);

    expect($workflow)
        ->toContain('chmod 600 .redis_password.nuevo')
        ->not->toMatch('/export\s+REDIS_PASSWORD_VALUE/')
        ->not->toContain('echo "$REDIS_PASSWORD_VALUE"');
});
```

Cambios exactos:

1. En `config/database.php`, inmediatamente antes de `'redis' => [`:

```php
$redisPassword = env('REDIS_PASSWORD');

if (! is_string($redisPassword) || $redisPassword === '') {
    $redisPassword = is_readable('/run/secrets/redis_password')
        ? trim((string) file_get_contents('/run/secrets/redis_password'))
        : null;
}
```

Reemplazar ambas líneas actuales:

```php
'password' => env('REDIS_PASSWORD'),
```

por:

```php
'password' => $redisPassword,
```

2. En `docker-compose.prod.yml`, agregar `secrets` a `app`, `worker`, `reverb` y `redis`. En `reverb`, además:

```yaml
env_file: !override []
```

El bloque Redis debe ser exactamente equivalente a:

```yaml
  redis:
    restart: unless-stopped
    secrets:
      - redis_password
    command:
      - sh
      - -ec
      - |
          umask 077
          password="$$(cat /run/secrets/redis_password)"
          [ -n "$$password" ] || { echo "Falta REDIS_PASSWORD" >&2; exit 1; }
          printf 'requirepass %s\n' "$$password" > /tmp/redis.conf
          exec redis-server /tmp/redis.conf
    healthcheck:
      test:
        - CMD-SHELL
        - >-
          REDISCLI_AUTH="$$(cat /run/secrets/redis_password)"
          redis-cli ping | grep -q '^PONG$$'
```

Al final del archivo:

```yaml
secrets:
  redis_password:
    file: ./.redis_password
```

No usar `--requirepass`, `-a`, `${REDIS_PASSWORD}` ni `REDIS_PASSWORD` dentro de `environment`.

3. En `.github/workflows/ci-cd.yml`, después de validar `APP_KEY` y reemplazando el `chmod/mv` actual, insertar:

```bash
          REDIS_PASSWORD_VALUE="$(sed -n 's/^REDIS_PASSWORD=//p' .env.nuevo | head -1 || true)"
          case "$REDIS_PASSWORD_VALUE" in
            \"*\"|\'*\') REDIS_PASSWORD_VALUE="${REDIS_PASSWORD_VALUE:1:${#REDIS_PASSWORD_VALUE}-2}" ;;
          esac
          if [ -z "$REDIS_PASSWORD_VALUE" ] \
             || ! printf '%s' "$REDIS_PASSWORD_VALUE" | grep -qE '^[A-Za-z0-9._~+/=-]+$'; then
            rm -f .env.nuevo .redis_password.nuevo
            echo "::error::el entorno materializado no trae REDIS_PASSWORD válida."
            exit 1
          fi
          printf '%s\n' "$REDIS_PASSWORD_VALUE" > .redis_password.nuevo
          chmod 600 .redis_password.nuevo
          sed -i '/^REDIS_PASSWORD=/d' .env.nuevo
          chmod 600 .env.nuevo
          mv .redis_password.nuevo .redis_password
          mv .env.nuevo .env
          unset REDIS_PASSWORD_VALUE
```

La contraseña permanece únicamente en el archivo Docker secreto y en el archivo cifrado SOPS. No se exporta, no se escribe en logs, no se incluye en el `.env` final ni en `environment`.

4. En `.gitignore`:

```gitignore
/.redis_password
/.redis_password.nuevo
```

5. En `README.md`, actualizar la sección de despliegue para documentar que el paso SOPS también materializa `.redis_password` con permisos `600`, y agregar estas verificaciones sin imprimir el secreto:

```bash
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
docker compose config --quiet
docker compose exec -T redis redis-cli ping
docker compose exec -T redis sh -c 'REDISCLI_AUTH="$(cat /run/secrets/redis_password)" redis-cli ping'
```

La primera consulta Redis debe fallar con:

```text
(error) NOAUTH Authentication required.
```

La segunda debe devolver:

```text
PONG
```

Comandos de verificación:

```bash
./vendor/bin/pest tests/Feature/Seguridad/RedisAutenticadoTest.php
```

Salida esperada:

```text
Tests: 5 passed
```

```bash
php -l config/database.php
```

Salida esperada:

```text
No syntax errors detected in config/database.php
```

En un checkout productivo con `.redis_password` ya materializado:

```bash
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
docker compose config --quiet
```

Salida esperada: sin salida y código `0`.

Verificación de ausencia de contraseña en entorno y argumentos:

```bash
for servicio in app worker reverb redis; do
  id="$(docker compose ps -q "$servicio")"
  docker inspect "$id" --format '{{range .Config.Env}}{{println .}}{{end}}' \
    | grep -E '^REDIS_(PASSWORD|CLI_AUTH)=' && exit 1 || true
  docker inspect "$id" --format '{{json .Config.Cmd}} {{json .Config.Entrypoint}}' \
    | grep -E -- '--requirepass|REDIS_PASSWORD' && exit 1 || true
done
```

Salida esperada: sin salida y código `0`.

Criterios de aceptación:

- Redis rechaza `PING` sin autenticación.
- Redis acepta `PING` mediante `REDISCLI_AUTH` leído desde `/run/secrets/redis_password`.
- `redis-server` recibe únicamente `/tmp/redis.conf` en sus argumentos.
- Ningún contenedor contiene `REDIS_PASSWORD` o `REDISCLI_AUTH` en `Config.Env`.
- `.redis_password` y `.redis_password.nuevo` son ignorados por Git.
- El archivo secreto se crea con permisos `600`.
- Si falta `REDIS_PASSWORD` o no coincide con `^[A-Za-z0-9._~+/=-]+$`, el deploy aborta antes de reemplazar `.env`.
- Laravel usa el archivo secreto para las conexiones `default` y `cache`.
- La variable se agrega cifrada en `secretos-graneros/inclusion/produccion.enc.env`; nunca se agrega su valor a este repositorio.

## Tarea 2: Corregir el corte legal de retención sin overflow

Archivos:

- Modificar `app/Privacidad/TitularesVencidosPorAtencion.php:38`.
- Modificar `tests/Feature/Privacidad/RetencionYVerificacionTest.php`.
- No cambiar firmas, relaciones, columnas ni consultas SQL.

Agregar `use Carbon\Carbon;` al test y añadir este caso completo:

```php
it('calcula el corte legal sin desbordar el mes cuando el día no existe', function () {
    Carbon::setTestNow(Carbon::create(2026, 3, 31, 12, 0, 0));

    try {
        $finalidad = finalidadDePrueba(1);
        $vencida = personaConRegistro('91.111.111-1', '2026-02-27');
        $conservada = personaConRegistro('92.222.222-2', '2026-03-01');

        $vencidos = collect(
            app(ResuelveTitularesVencidos::class)->vencidos($finalidad)
        );

        expect($vencidos->pluck('id')->all())
            ->toContain($vencida->id)
            ->not->toContain($conservada->id);
    } finally {
        Carbon::setTestNow();
    }
});
```

Cambiar únicamente la línea 38 de:

```php
$corte = now()->subMonths((int) $finalidad->getAttribute('plazo_retencion_meses'));
```

a:

```php
$corte = now()->subMonthsNoOverflow(
    (int) $finalidad->getAttribute('plazo_retencion_meses')
);
```

El SQL generado debe seguir siendo el mismo en estructura:

```sql
WHERE fecha_registro < :corte
   OR (fecha_registro IS NULL AND created_at < :corte)
```

No cambiar los operadores `<`, `>=`, las relaciones `atenciones`/`citas` ni la exclusión `ANON-%`.

Comando exacto:

```bash
./vendor/bin/pest tests/Feature/Privacidad/RetencionYVerificacionTest.php \
  --filter='calcula el corte legal sin desbordar el mes'
```

Salida esperada:

```text
Tests: 1 passed
```

Comprobación sintáctica:

```bash
php -l app/Privacidad/TitularesVencidosPorAtencion.php
php -l tests/Feature/Privacidad/RetencionYVerificacionTest.php
```

Salida esperada:

```text
No syntax errors detected in app/Privacidad/TitularesVencidosPorAtencion.php
No syntax errors detected in tests/Feature/Privacidad/RetencionYVerificacionTest.php
```

Criterios de aceptación:

- Con reloj congelado en 31 de marzo y plazo de un mes, el corte es 28 de febrero, no 3 de marzo.
- Una persona del 27 de febrero aparece como vencida.
- Una persona del 1 de marzo no aparece como vencida.
- Todos los tests existentes de retención continúan pasando.
- No se modifica `ArchivarAuditoria.php`, aunque también use `subMonths`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir valores de `REDIS_PASSWORD`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `COMPOSER_AUTH`, claves age, `.env` ni archivos descifrados.
- No modificar `docker-compose.yml` de desarrollo para exigir autenticación Redis.
- No usar `aclfile`, usuarios ACL ni persistencia adicional de Redis.
- No agregar volúmenes, migraciones, SQL ni borrar claves existentes.
- No modificar MariaDB, FrankenPHP, Reverb salvo el montaje del secreto Redis.
- No cambiar otros usos de `subMonths`.
- No reescribir históricos de auditoría ni ejecutar procedimientos de limpieza de datos.
- No hacer checkout, commit, push, merge ni cambios en `main`, `master` o `develop`.

PLAN_LISTO
## Diagnóstico

- `docker-compose.prod.yml:172-173` solo redefine `restart` para Redis. No declara `command`, `requirepass`, `healthcheck`, `secrets` ni contraseña.
- `docker-compose.yml:218-226` levanta `redis:7-alpine` únicamente en `red_interna`; por eso `redis-cli ping` responde sin autenticación.
- `docker-compose.prod.yml:61-85`, `111-123` y `149-153` no pasan credenciales Redis a `app`, `worker` ni `reverb`. Además, `reverb` hereda `env_file: [.env]` desde `docker-compose.yml:171-174`.
- `config/database.php:151-176` admite `env('REDIS_PASSWORD')`, pero no puede leer un secreto montado como archivo.
- `.github/workflows/ci-cd.yml:602-659` ya aplica `umask 077` y descifra `secretos-graneros/inclusion/produccion.enc.env`; actualmente solo extrae `RESPALDO_CLAVE` en `:668-676`.
- `app/Privacidad/TitularesVencidosPorAtencion.php:38` usa `subMonths`, cuyo overflow desplaza el corte de marzo 31 menos un mes hasta marzo 3.
- `tests/Feature/Privacidad/RetencionYVerificacionTest.php:13-44` usa transacciones y helpers existentes, pero no congela el reloj ni cubre fin de mes.
- `docs/seguridad-strix-20261024.md:49-63` es la revisión previa disponible; no menciona Redis ni el overflow de retención. Sus restricciones de no reescribir histórico ni ejecutar SQL se conservan.
- No se editó ningún archivo. `sesion` no está instalado; el árbol ya tenía cambios ajenos en `develop`.

## Tarea 1: Exigir autenticación Redis sin filtrar la contraseña

Archivos:

- Crear `tests/Feature/Seguridad/RedisAutenticadoTest.php`.
- Modificar `docker-compose.prod.yml`.
- Modificar `config/database.php`.
- Modificar `.github/workflows/ci-cd.yml`.
- Modificar `.gitignore`.
- Modificar `README.md`.
- En el repositorio externo `secretos-graneros`, modificar mediante SOPS `inclusion/produccion.enc.env` para agregar la variable `REDIS_PASSWORD`; nunca imprimir ni copiar su valor.

Test TDD completo, crear primero:

```php
<?php

declare(strict_types=1);

$compose = static fn (): string => (string) file_get_contents(
    base_path('docker-compose.prod.yml')
);

$bloqueDeServicio = static function (string $contenido, string $servicio): string {
    preg_match(
        '/^  '.preg_quote($servicio, '/').':\R(.*?)(?=^  [a-zA-Z0-9_-]+:\R|\z)/ms',
        $contenido,
        $coincidencia,
    );

    return $coincidencia[0] ?? '';
};

it('declara el secreto Docker local y lo mantiene fuera de git', function () use ($compose): void {
    $gitignore = (string) file_get_contents(base_path('.gitignore'));

    expect($compose())
        ->toMatch('/^secrets:\R  redis_password:\R    file:\s+\.\/\.redis_password\s*$/m')
        ->and($gitignore)
        ->toMatch('/^\/\.redis_password$/m')
        ->toMatch('/^\/\.redis_password\.nuevo$/m');
});

it('monta el secreto en todos los consumidores sin pasarlo por environment', function () use ($compose, $bloqueDeServicio): void {
    $contenido = $compose();

    foreach (['app', 'worker', 'reverb'] as $servicio) {
        $bloque = $bloqueDeServicio($contenido, $servicio);

        expect($bloque)
            ->not->toBe('')
            ->toMatch('/^\s+secrets:\R\s+- redis_password$/m')
            ->not->toMatch('/^\s*(?:-\s*)?(?:REDIS_PASSWORD|REDISCLI_AUTH)(?:=|:)/m');
    }

    expect($bloqueDeServicio($contenido, 'reverb'))
        ->toContain('env_file: !override []');
});

it('genera requirepass en archivo privado y usa REDISCLI_AUTH solo para el healthcheck', function () use ($compose, $bloqueDeServicio): void {
    $redis = $bloqueDeServicio($compose(), 'redis');

    expect($redis)
        ->toContain('umask 077')
        ->toContain('password="$$(cat /run/secrets/redis_password)"')
        ->toContain('requirepass %s')
        ->toContain('/tmp/redis.conf')
        ->toContain('exec redis-server /tmp/redis.conf')
        ->toContain('REDISCLI_AUTH="$$(cat /run/secrets/redis_password)"')
        ->not->toMatch('/--requirepass\b/')
        ->not->toMatch('/redis-cli\s+-a\b/');
});

it('permite a Laravel leer el secreto montado sin exigir REDIS_PASSWORD en el entorno', function (): void {
    $database = (string) file_get_contents(base_path('config/database.php'));

    expect($database)
        ->toContain("is_readable('/run/secrets/redis_password')")
        ->toContain("file_get_contents('/run/secrets/redis_password')")
        ->toMatch("/'password'\s*=>\s*\\\$redisPassword/")
        ->not->toMatch("/'password'\s*=>\s*env\('REDIS_PASSWORD'/");
});

it('materializa REDIS_PASSWORD desde SOPS sin exportarla ni conservarla en .env', function (): void {
    $workflow = (string) file_get_contents(base_path('.github/workflows/ci-cd.yml'));

    $descifrado = strpos($workflow, 'sops --decrypt --input-type dotenv --output-type dotenv "$SECRETOS/inclusion/produccion.enc.env" > .env.nuevo');
    $extraccion = strpos($workflow, 'REDIS_PASSWORD_VALUE="$(sed -n \'s/^REDIS_PASSWORD=//p\' .env.nuevo | head -1 || true)"');
    $validacion = strpos($workflow, "grep -qE '^[A-Za-z0-9._~+/=-]+$'");
    $escritura = strpos($workflow, 'printf \'%s\n\' "$REDIS_PASSWORD_VALUE" > .redis_password.nuevo');
    $limpieza = strpos($workflow, "sed -i '/^REDIS_PASSWORD=/d' .env.nuevo");
    $movimientoSecreto = strpos($workflow, 'mv .redis_password.nuevo .redis_password');
    $movimientoEnv = strpos($workflow, 'mv .env.nuevo .env');

    foreach ([$descifrado, $extraccion, $validacion, $escritura, $limpieza, $movimientoSecreto, $movimientoEnv] as $posicion) {
        expect($posicion)->not->toBeFalse();
    }

    expect($descifrado)
        ->toBeLessThan($extraccion)
        ->and($extraccion)->toBeLessThan($validacion)
        ->and($validacion)->toBeLessThan($escritura)
        ->and($escritura)->toBeLessThan($limpieza)
        ->and($limpieza)->toBeLessThan($movimientoSecreto)
        ->and($movimientoSecreto)->toBeLessThan($movimientoEnv);

    expect($workflow)
        ->toContain('chmod 600 .redis_password.nuevo')
        ->not->toMatch('/export\s+REDIS_PASSWORD_VALUE/')
        ->not->toContain('echo "$REDIS_PASSWORD_VALUE"');
});
```

Cambios exactos:

1. En `config/database.php`, inmediatamente antes de `'redis' => [`:

```php
$redisPassword = env('REDIS_PASSWORD');

if (! is_string($redisPassword) || $redisPassword === '') {
    $redisPassword = is_readable('/run/secrets/redis_password')
        ? trim((string) file_get_contents('/run/secrets/redis_password'))
        : null;
}
```

Reemplazar ambas líneas actuales:

```php
'password' => env('REDIS_PASSWORD'),
```

por:

```php
'password' => $redisPassword,
```

2. En `docker-compose.prod.yml`, agregar `secrets` a `app`, `worker`, `reverb` y `redis`. En `reverb`, además:

```yaml
env_file: !override []
```

El bloque Redis debe ser exactamente equivalente a:

```yaml
  redis:
    restart: unless-stopped
    secrets:
      - redis_password
    command:
      - sh
      - -ec
      - |
          umask 077
          password="$$(cat /run/secrets/redis_password)"
          [ -n "$$password" ] || { echo "Falta REDIS_PASSWORD" >&2; exit 1; }
          printf 'requirepass %s\n' "$$password" > /tmp/redis.conf
          exec redis-server /tmp/redis.conf
    healthcheck:
      test:
        - CMD-SHELL
        - >-
          REDISCLI_AUTH="$$(cat /run/secrets/redis_password)"
          redis-cli ping | grep -q '^PONG$$'
```

Al final del archivo:

```yaml
secrets:
  redis_password:
    file: ./.redis_password
```

No usar `--requirepass`, `-a`, `${REDIS_PASSWORD}` ni `REDIS_PASSWORD` dentro de `environment`.

3. En `.github/workflows/ci-cd.yml`, después de validar `APP_KEY` y reemplazando el `chmod/mv` actual, insertar:

```bash
          REDIS_PASSWORD_VALUE="$(sed -n 's/^REDIS_PASSWORD=//p' .env.nuevo | head -1 || true)"
          case "$REDIS_PASSWORD_VALUE" in
            \"*\"|\'*\') REDIS_PASSWORD_VALUE="${REDIS_PASSWORD_VALUE:1:${#REDIS_PASSWORD_VALUE}-2}" ;;
          esac
          if [ -z "$REDIS_PASSWORD_VALUE" ] \
             || ! printf '%s' "$REDIS_PASSWORD_VALUE" | grep -qE '^[A-Za-z0-9._~+/=-]+$'; then
            rm -f .env.nuevo .redis_password.nuevo
            echo "::error::el entorno materializado no trae REDIS_PASSWORD válida."
            exit 1
          fi
          printf '%s\n' "$REDIS_PASSWORD_VALUE" > .redis_password.nuevo
          chmod 600 .redis_password.nuevo
          sed -i '/^REDIS_PASSWORD=/d' .env.nuevo
          chmod 600 .env.nuevo
          mv .redis_password.nuevo .redis_password
          mv .env.nuevo .env
          unset REDIS_PASSWORD_VALUE
```

La contraseña permanece únicamente en el archivo Docker secreto y en el archivo cifrado SOPS. No se exporta, no se escribe en logs, no se incluye en el `.env` final ni en `environment`.

4. En `.gitignore`:

```gitignore
/.redis_password
/.redis_password.nuevo
```

5. En `README.md`, actualizar la sección de despliegue para documentar que el paso SOPS también materializa `.redis_password` con permisos `600`, y agregar estas verificaciones sin imprimir el secreto:

```bash
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
docker compose config --quiet
docker compose exec -T redis redis-cli ping
docker compose exec -T redis sh -c 'REDISCLI_AUTH="$(cat /run/secrets/redis_password)" redis-cli ping'
```

La primera consulta Redis debe fallar con:

```text
(error) NOAUTH Authentication required.
```

La segunda debe devolver:

```text
PONG
```

Comandos de verificación:

```bash
./vendor/bin/pest tests/Feature/Seguridad/RedisAutenticadoTest.php
```

Salida esperada:

```text
Tests: 5 passed
```

```bash
php -l config/database.php
```

Salida esperada:

```text
No syntax errors detected in config/database.php
```

En un checkout productivo con `.redis_password` ya materializado:

```bash
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
docker compose config --quiet
```

Salida esperada: sin salida y código `0`.

Verificación de ausencia de contraseña en entorno y argumentos:

```bash
for servicio in app worker reverb redis; do
  id="$(docker compose ps -q "$servicio")"
  docker inspect "$id" --format '{{range .Config.Env}}{{println .}}{{end}}' \
    | grep -E '^REDIS_(PASSWORD|CLI_AUTH)=' && exit 1 || true
  docker inspect "$id" --format '{{json .Config.Cmd}} {{json .Config.Entrypoint}}' \
    | grep -E -- '--requirepass|REDIS_PASSWORD' && exit 1 || true
done
```

Salida esperada: sin salida y código `0`.

Criterios de aceptación:

- Redis rechaza `PING` sin autenticación.
- Redis acepta `PING` mediante `REDISCLI_AUTH` leído desde `/run/secrets/redis_password`.
- `redis-server` recibe únicamente `/tmp/redis.conf` en sus argumentos.
- Ningún contenedor contiene `REDIS_PASSWORD` o `REDISCLI_AUTH` en `Config.Env`.
- `.redis_password` y `.redis_password.nuevo` son ignorados por Git.
- El archivo secreto se crea con permisos `600`.
- Si falta `REDIS_PASSWORD` o no coincide con `^[A-Za-z0-9._~+/=-]+$`, el deploy aborta antes de reemplazar `.env`.
- Laravel usa el archivo secreto para las conexiones `default` y `cache`.
- La variable se agrega cifrada en `secretos-graneros/inclusion/produccion.enc.env`; nunca se agrega su valor a este repositorio.

## Tarea 2: Corregir el corte legal de retención sin overflow

Archivos:

- Modificar `app/Privacidad/TitularesVencidosPorAtencion.php:38`.
- Modificar `tests/Feature/Privacidad/RetencionYVerificacionTest.php`.
- No cambiar firmas, relaciones, columnas ni consultas SQL.

Agregar `use Carbon\Carbon;` al test y añadir este caso completo:

```php
it('calcula el corte legal sin desbordar el mes cuando el día no existe', function () {
    Carbon::setTestNow(Carbon::create(2026, 3, 31, 12, 0, 0));

    try {
        $finalidad = finalidadDePrueba(1);
        $vencida = personaConRegistro('91.111.111-1', '2026-02-27');
        $conservada = personaConRegistro('92.222.222-2', '2026-03-01');

        $vencidos = collect(
            app(ResuelveTitularesVencidos::class)->vencidos($finalidad)
        );

        expect($vencidos->pluck('id')->all())
            ->toContain($vencida->id)
            ->not->toContain($conservada->id);
    } finally {
        Carbon::setTestNow();
    }
});
```

Cambiar únicamente la línea 38 de:

```php
$corte = now()->subMonths((int) $finalidad->getAttribute('plazo_retencion_meses'));
```

a:

```php
$corte = now()->subMonthsNoOverflow(
    (int) $finalidad->getAttribute('plazo_retencion_meses')
);
```

El SQL generado debe seguir siendo el mismo en estructura:

```sql
WHERE fecha_registro < :corte
   OR (fecha_registro IS NULL AND created_at < :corte)
```

No cambiar los operadores `<`, `>=`, las relaciones `atenciones`/`citas` ni la exclusión `ANON-%`.

Comando exacto:

```bash
./vendor/bin/pest tests/Feature/Privacidad/RetencionYVerificacionTest.php \
  --filter='calcula el corte legal sin desbordar el mes'
```

Salida esperada:

```text
Tests: 1 passed
```

Comprobación sintáctica:

```bash
php -l app/Privacidad/TitularesVencidosPorAtencion.php
php -l tests/Feature/Privacidad/RetencionYVerificacionTest.php
```

Salida esperada:

```text
No syntax errors detected in app/Privacidad/TitularesVencidosPorAtencion.php
No syntax errors detected in tests/Feature/Privacidad/RetencionYVerificacionTest.php
```

Criterios de aceptación:

- Con reloj congelado en 31 de marzo y plazo de un mes, el corte es 28 de febrero, no 3 de marzo.
- Una persona del 27 de febrero aparece como vencida.
- Una persona del 1 de marzo no aparece como vencida.
- Todos los tests existentes de retención continúan pasando.
- No se modifica `ArchivarAuditoria.php`, aunque también use `subMonths`.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir valores de `REDIS_PASSWORD`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `COMPOSER_AUTH`, claves age, `.env` ni archivos descifrados.
- No modificar `docker-compose.yml` de desarrollo para exigir autenticación Redis.
- No usar `aclfile`, usuarios ACL ni persistencia adicional de Redis.
- No agregar volúmenes, migraciones, SQL ni borrar claves existentes.
- No modificar MariaDB, FrankenPHP, Reverb salvo el montaje del secreto Redis.
- No cambiar otros usos de `subMonths`.
- No reescribir históricos de auditoría ni ejecutar procedimientos de limpieza de datos.
- No hacer checkout, commit, push, merge ni cambios en `main`, `master` o `develop`.

PLAN_LISTO
