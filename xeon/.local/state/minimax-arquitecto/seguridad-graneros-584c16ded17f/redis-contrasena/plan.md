## Diagnóstico

- `sesion` no está instalado. Git confirma que el repositorio está en `develop`, detrás de `origin/develop`, con cambios ajenos ya presentes en `.env.example`, `.githooks/strix-guard.sha256` y `.worktrees/`; no deben sobrescribirse.
- Redis actualmente arranca sin autenticación: `docker-compose.yml:208-235` solo configura memoria y política de expulsión; `docker-compose.prod.yml:153-155` solo añade `restart`.
- En producción, `app`, `worker` y `reverb` reciben `REDIS_HOST`, pero no una credencial en `docker-compose.prod.yml:54-74`, `90-105` y `127-141`.
- El único secreto Docker declarado es `composer_auth`, en `docker-compose.yml:312-318`.
- El despliegue ya materializa SOPS+age desde `secretos-graneros/seguridad/produccion.enc.env` mediante `bin/materializar.sh`, según `.github/workflows/imagen.yml:322-357` y `docs/DESPLIEGUE.md:302-311`. No hay que inventar otro mecanismo.
- `DatosDelMapa::calor()` usa `now()->subMonths($meses)` en `app/Support/Mapa/DatosDelMapa.php:429`; desde el día 31 puede saltar al día 3 del mes siguiente.
- `MapaDeSalaController::calor()` usa `addMonths(12)` en `app/Http/Controllers/Consola/MapaDeSalaController.php:130`; desde `2024-02-29`, por ejemplo, produce `2025-03-01` en vez de `2025-02-28`.
- No encontré una crítica versionada específica para estos dos hallazgos. Sí existe un commit aislado anterior de Redis, `ca9d024d`, fuera de `develop`; su patrón pasa la credencial por el entorno del servicio Redis, por lo que no cumple el requisito más estricto de ocultarla del entorno del contenedor. El plan siguiente usa un secreto Compose montado como archivo.

## Tarea 1: Exigir autenticación Redis sin exponer la clave

### Archivos exactos a crear/modificar

- Modificar `docker-compose.yml`.
- Modificar `docker-compose.prod.yml`.
- Modificar `.env.example`, preservando primero el cambio ajeno existente.
- Crear `tests/Feature/RedisConClaveEnElComposeTest.php`.
- Modificar `tests/Feature/Strix/ConfiguracionSinSecretosTest.php`.
- Modificar externamente, mediante SOPS, `secretos-graneros/seguridad/produccion.enc.env`. No crear una copia descifrada en este repositorio.

### Qué cambiar

1. En `secretos-graneros/seguridad/produccion.enc.env`, añadir la variable `REDIS_PASSWORD` usando el editor SOPS. No imprimir, copiar ni pasar el valor por argumentos de shell. El archivo debe continuar cifrado con SOPS+age.

2. En `docker-compose.yml`, ampliar la sección raíz `secrets:`:

```yaml
secrets:
  composer_auth:
    file: ./auth.json
  redis_password:
    environment: REDIS_PASSWORD
```

3. En el servicio `redis`, conservar `image`, límites de memoria y política actual, añadir:

```yaml
user: "redis"
secrets:
  - redis_password
command:
  - sh
  - -c
  - |
    set -eu
    umask 077
    password="$$(cat /run/secrets/redis_password)"
    test -n "$$password"
    escaped="$$(printf '%s' "$$password" | sed 's/[\\"]/\\&/g')"
    printf 'requirepass "%s"\nmaxmemory 200mb\nmaxmemory-policy volatile-lru\n' "$$escaped" > /tmp/redis.conf
    unset password escaped
    exec redis-server /tmp/redis.conf
```

No usar `--requirepass`, no interpolar `REDIS_PASSWORD` en `command` y no declarar `REDIS_PASSWORD` dentro de `redis.environment`.

4. En `docker-compose.prod.yml`, declarar explícitamente el secreto en el override:

```yaml
redis:
  restart: unless-stopped
  secrets:
    - redis_password
```

No añadir `REDIS_PASSWORD` al `environment` de Redis. `app`, `worker` y `reverb` deben seguir leyendo la variable desde el `.env` montado: sus bloques `environment: !override` no deben incluirla.

5. En `.env.example`, dejar la variable sin valor:

```dotenv
REDIS_PASSWORD=
```

Mantener `REDIS_URL` comentada y sin una URL con contraseña vacía.

6. En `tests/Feature/Strix/ConfiguracionSinSecretosTest.php`:

- Añadir `REDIS_PASSWORD` a `CLAVES_DE_CREDENCIAL`.
- Añadir `REDIS_PASSWORD` a la expresión que valida variables de credenciales del `.env.example`.
- Añadir `REDIS_PASSWORD=valor-de-prueba` a los entornos sintéticos usados por los tests de `docker compose config --quiet`.

### Test completo TDD

Crear `tests/Feature/RedisConClaveEnElComposeTest.php` con este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

function composeRedisDesde(string $ruta): array
{
    return Yaml::parseFile($ruta, Yaml::PARSE_CUSTOM_TAGS);
}

function quitarEtiquetaRedis(mixed $valor): mixed
{
    return $valor instanceof TaggedValue ? $valor->getValue() : $valor;
}

function entornoRedis(mixed $environment): array
{
    $environment = quitarEtiquetaRedis($environment);

    if (! is_array($environment)) {
        return [];
    }

    $resultado = [];

    foreach ($environment as $clave => $valor) {
        if (is_int($clave)) {
            [$clave, $valor] = array_pad(explode('=', (string) $valor, 2), 2, '');
        }

        $resultado[(string) $clave] = (string) $valor;
    }

    return $resultado;
}

function secretosDelServicioRedis(mixed $secretos): array
{
    $secretos = quitarEtiquetaRedis($secretos);

    if (! is_array($secretos)) {
        return [];
    }

    return array_values(array_map(
        static fn (mixed $secreto): string => is_array($secreto)
            ? (string) ($secreto['source'] ?? '')
            : (string) $secreto,
        $secretos,
    ));
}

function comandoRedisSeguro(array $compose): string
{
    $comando = $compose['services']['redis']['command'] ?? [];

    return is_array($comando)
        ? implode("\n", array_map(static fn (mixed $parte): string => (string) $parte, $comando))
        : (string) $comando;
}

it('declara la contraseña como secreto Compose y ejecuta Redis como usuario redis', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));
    $redis = $compose['services']['redis'];

    expect($compose['secrets']['redis_password'] ?? null)
        ->toBe(['environment' => 'REDIS_PASSWORD'])
        ->and($redis['user'] ?? null)
        ->toBe('redis')
        ->and(secretosDelServicioRedis($redis['secrets'] ?? null))
        ->toContain('redis_password');
});

it('genera requirepass en archivo privado y no en los argumentos', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));
    $comando = comandoRedisSeguro($compose);

    expect($comando)
        ->toContain('/run/secrets/redis_password')
        ->toContain('umask 077')
        ->toContain('requirepass')
        ->toContain('/tmp/redis.conf')
        ->not->toContain('--requirepass')
        ->not->toContain('${REDIS_PASSWORD')
        ->not->toContain('REDISCLI_AUTH');
});

it('no expone REDIS_PASSWORD en el entorno del contenedor Redis ni en los procesos clientes', function () {
    $desarrollo = composeRedisDesde(base_path('docker-compose.yml'));
    $produccion = composeRedisDesde(base_path('docker-compose.prod.yml'));

    foreach (['redis'] as $servicio) {
        expect(entornoRedis($desarrollo['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }

    foreach (['app', 'worker', 'reverb'] as $servicio) {
        expect(entornoRedis($produccion['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }
});

it('el override de producción monta explícitamente el secreto en Redis', function () {
    $compose = composeRedisDesde(base_path('docker-compose.prod.yml'));
    $redis = $compose['services']['redis'];

    expect(secretosDelServicioRedis($redis['secrets'] ?? null))
        ->toContain('redis_password');
});

it('el ejemplo documenta REDIS_PASSWORD vacío y no una URL con autenticación vacía', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)
        ->toMatch('/^REDIS_PASSWORD=[ \t]*$/m')
        ->not->toMatch('/^REDIS_PASSWORD=\S+/m')
        ->not->toMatch('/^#?\s*REDIS_URL=redis:\/\/\S*:@/m');
});

it('los servicios sin Redis no reciben el secreto', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));

    foreach (['vision', 'transcriptor', 'osrm'] as $servicio) {
        expect(entornoRedis($compose['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }
});
```

### Comandos exactos de verificación y salida esperada

```bash
docker exec -w /app seguridad-graneros-app-frankenphp \
  php -d memory_limit=1G vendor/bin/pest \
  tests/Feature/RedisConClaveEnElComposeTest.php \
  tests/Feature/Strix/ConfiguracionSinSecretosTest.php
```

Salida esperada: código `0`, todos los tests en verde y `0 failed`.

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  config --quiet
```

Salida esperada: stdout vacío y código `0`.

Con el stack levantado:

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T redis redis-cli ping
```

Salida esperada: `(error) NOAUTH Authentication required.`

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T redis sh -c \
  'REDISCLI_AUTH="$(cat /run/secrets/redis_password)" redis-cli ping'
```

Salida esperada: `PONG`. El valor nunca se imprime.

```bash
docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' \
  seguridad-graneros-app-redis | grep -q '^REDIS_PASSWORD='
```

Salida esperada: código `1` y ninguna salida.

```bash
docker exec seguridad-graneros-app-redis \
  sh -c "tr '\0' ' ' < /proc/1/cmdline"
```

Salida esperada: una línea equivalente a `redis-server /tmp/redis.conf`, sin contraseña ni `--requirepass`.

### Criterios de aceptación verificables

- `redis-cli ping` sin autenticación devuelve `NOAUTH`.
- `redis-cli ping` usando `REDISCLI_AUTH` desde el archivo secreto devuelve `PONG`.
- El proceso Redis no tiene la contraseña en `/proc/1/cmdline`.
- `docker inspect` no muestra `REDIS_PASSWORD` en `Config.Env` del contenedor Redis.
- El archivo de configuración temporal se crea después de `umask 077`.
- `app`, `worker` y `reverb` siguen autenticándose usando el `.env` materializado, sin duplicar el secreto en `environment`.
- La contraseña de producción solo existe en `secretos-graneros/seguridad/produccion.enc.env`, cifrada.
- No se modifican `.githooks/strix-guard.sha256`, `.worktrees/` ni se sobrescribe el cambio ajeno de `.env.example`.

## Tarea 2: Corregir aritmética mensual sin desbordamiento

### Archivos exactos a modificar

- `app/Support/Mapa/DatosDelMapa.php:429`.
- `app/Http/Controllers/Consola/MapaDeSalaController.php:130`.
- `tests/Feature/Consola/MapaDeLaSalaTest.php`.

### Qué cambiar

En `DatosDelMapa.php`, cambiar únicamente:

```php
now()->subMonths($meses)
```

por:

```php
now()->subMonthsNoOverflow($meses)
```

La expresión completa debe quedar:

```php
->where('created_at', '>=', $desde?->copy()->startOfDay() ?? now()->subMonthsNoOverflow($meses))
```

En `MapaDeSalaController.php`, cambiar únicamente:

```php
$desde->copy()->addMonths(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)
```

por:

```php
$desde->copy()->addMonthsNoOverflow(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)
```

La condición completa debe quedar:

```php
if ($desde !== null && $desde->copy()->addMonthsNoOverflow(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)->lt($hasta ?? now()->startOfDay())) {
```

No modificar el límite de 24 meses de `app/Http/Controllers/Consola/MapaDeSalaController.php:126`.

### Tests completos TDD

En `tests/Feature/Consola/MapaDeLaSalaTest.php`, añadir `use Carbon\Carbon;` junto a los imports y estos dos tests:

```php
it('el calor incluye el último día del mes anterior al restar meses sin desbordar', function () {
    $this->travelTo(Carbon::parse('2025-03-31 12:00:00'));

    Incidente::factory()->create([
        'latitud' => -34.060,
        'longitud' => -70.720,
        'prioridad' => 'alta',
        'created_at' => Carbon::parse('2025-02-28 12:00:00'),
        'updated_at' => Carbon::parse('2025-02-28 12:00:00'),
    ]);

    $respuesta = $this->actingAs(operadorDelMapa())
        ->getJson('/consola/sala/mapa/calor?meses=1')
        ->assertOk();

    expect($respuesta->json('puntos'))->toHaveCount(1);
});

it('rechaza un rango de doce meses y un día cuando el inicio cae en un día bisiesto', function () {
    $this->travelTo(Carbon::parse('2025-03-01 12:00:00'));

    $this->actingAs(operadorDelMapa())
        ->getJson('/consola/sala/mapa/calor?desde=2024-02-29&hasta=2025-03-01')
        ->assertUnprocessable()
        ->assertJsonValidationErrors('hasta');
});
```

El primer test falla con `subMonths()` porque `2025-03-31 - 1 mes` produce `2025-03-03`, excluyendo el incidente del `2025-02-28`. El segundo falla con `addMonths()` porque `2024-02-29 + 12 meses` produce `2025-03-01`, aceptando un rango que debe rechazarse.

### Comando exacto de verificación y salida esperada

```bash
docker exec -w /app \
  -e APP_ENV=testing \
  -e DB_DATABASE=sistema_mapa_calendario_test \
  -e PRIVACIDAD_SISTEMA=seguridad \
  seguridad-graneros-app-frankenphp \
  php -d memory_limit=1G vendor/bin/pest \
  tests/Feature/Consola/MapaDeLaSalaTest.php
```

Salida esperada: código `0`, todos los tests del archivo en verde y `0 failed`.

### Criterios de aceptación verificables

- El incidente del `2025-02-28` aparece en la ventana de un mes calculada desde `2025-03-31`.
- El rango `2024-02-29`–`2025-03-01` es rechazado por superar 12 meses calendario.
- Los rangos válidos existentes del mapa continúan aceptándose.
- Solo se modifican las dos expresiones solicitadas; no se cambian consultas SQL, contratos HTTP, nombres de parámetros ni límites funcionales.

## Fuera de alcance

- No leer, descifrar, imprimir, copiar ni resumir valores de `.env`, SOPS, age, contraseñas, tokens, certificados o llaves.
- No editar directamente `.env` ni archivos descifrados.
- No modificar `.githooks/strix-guard.sha256`, `.worktrees/` ni otros cambios ajenos.
- No cambiar `config/database.php`, `config/reverb.php`, sesiones, colas, Horizon, MariaDB, Reverb, redes Docker ni imágenes.
- No cambiar `.github/workflows/imagen.yml`: ya materializa el repositorio SOPS+age existente.
- No cambiar el límite de retención de 24 meses ni otros usos de fechas.
- No borrar claves Redis existentes, vaciar la base Redis ni rotar sesiones manualmente.
- No ejecutar commits, push, merge, PR ni limpieza de worktrees.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Git confirma que el repositorio está en `develop`, detrás de `origin/develop`, con cambios ajenos ya presentes en `.env.example`, `.githooks/strix-guard.sha256` y `.worktrees/`; no deben sobrescribirse.
- Redis actualmente arranca sin autenticación: `docker-compose.yml:208-235` solo configura memoria y política de expulsión; `docker-compose.prod.yml:153-155` solo añade `restart`.
- En producción, `app`, `worker` y `reverb` reciben `REDIS_HOST`, pero no una credencial en `docker-compose.prod.yml:54-74`, `90-105` y `127-141`.
- El único secreto Docker declarado es `composer_auth`, en `docker-compose.yml:312-318`.
- El despliegue ya materializa SOPS+age desde `secretos-graneros/seguridad/produccion.enc.env` mediante `bin/materializar.sh`, según `.github/workflows/imagen.yml:322-357` y `docs/DESPLIEGUE.md:302-311`. No hay que inventar otro mecanismo.
- `DatosDelMapa::calor()` usa `now()->subMonths($meses)` en `app/Support/Mapa/DatosDelMapa.php:429`; desde el día 31 puede saltar al día 3 del mes siguiente.
- `MapaDeSalaController::calor()` usa `addMonths(12)` en `app/Http/Controllers/Consola/MapaDeSalaController.php:130`; desde `2024-02-29`, por ejemplo, produce `2025-03-01` en vez de `2025-02-28`.
- No encontré una crítica versionada específica para estos dos hallazgos. Sí existe un commit aislado anterior de Redis, `ca9d024d`, fuera de `develop`; su patrón pasa la credencial por el entorno del servicio Redis, por lo que no cumple el requisito más estricto de ocultarla del entorno del contenedor. El plan siguiente usa un secreto Compose montado como archivo.

## Tarea 1: Exigir autenticación Redis sin exponer la clave

### Archivos exactos a crear/modificar

- Modificar `docker-compose.yml`.
- Modificar `docker-compose.prod.yml`.
- Modificar `.env.example`, preservando primero el cambio ajeno existente.
- Crear `tests/Feature/RedisConClaveEnElComposeTest.php`.
- Modificar `tests/Feature/Strix/ConfiguracionSinSecretosTest.php`.
- Modificar externamente, mediante SOPS, `secretos-graneros/seguridad/produccion.enc.env`. No crear una copia descifrada en este repositorio.

### Qué cambiar

1. En `secretos-graneros/seguridad/produccion.enc.env`, añadir la variable `REDIS_PASSWORD` usando el editor SOPS. No imprimir, copiar ni pasar el valor por argumentos de shell. El archivo debe continuar cifrado con SOPS+age.

2. En `docker-compose.yml`, ampliar la sección raíz `secrets:`:

```yaml
secrets:
  composer_auth:
    file: ./auth.json
  redis_password:
    environment: REDIS_PASSWORD
```

3. En el servicio `redis`, conservar `image`, límites de memoria y política actual, añadir:

```yaml
user: "redis"
secrets:
  - redis_password
command:
  - sh
  - -c
  - |
    set -eu
    umask 077
    password="$$(cat /run/secrets/redis_password)"
    test -n "$$password"
    escaped="$$(printf '%s' "$$password" | sed 's/[\\"]/\\&/g')"
    printf 'requirepass "%s"\nmaxmemory 200mb\nmaxmemory-policy volatile-lru\n' "$$escaped" > /tmp/redis.conf
    unset password escaped
    exec redis-server /tmp/redis.conf
```

No usar `--requirepass`, no interpolar `REDIS_PASSWORD` en `command` y no declarar `REDIS_PASSWORD` dentro de `redis.environment`.

4. En `docker-compose.prod.yml`, declarar explícitamente el secreto en el override:

```yaml
redis:
  restart: unless-stopped
  secrets:
    - redis_password
```

No añadir `REDIS_PASSWORD` al `environment` de Redis. `app`, `worker` y `reverb` deben seguir leyendo la variable desde el `.env` montado: sus bloques `environment: !override` no deben incluirla.

5. En `.env.example`, dejar la variable sin valor:

```dotenv
REDIS_PASSWORD=
```

Mantener `REDIS_URL` comentada y sin una URL con contraseña vacía.

6. En `tests/Feature/Strix/ConfiguracionSinSecretosTest.php`:

- Añadir `REDIS_PASSWORD` a `CLAVES_DE_CREDENCIAL`.
- Añadir `REDIS_PASSWORD` a la expresión que valida variables de credenciales del `.env.example`.
- Añadir `REDIS_PASSWORD=valor-de-prueba` a los entornos sintéticos usados por los tests de `docker compose config --quiet`.

### Test completo TDD

Crear `tests/Feature/RedisConClaveEnElComposeTest.php` con este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

function composeRedisDesde(string $ruta): array
{
    return Yaml::parseFile($ruta, Yaml::PARSE_CUSTOM_TAGS);
}

function quitarEtiquetaRedis(mixed $valor): mixed
{
    return $valor instanceof TaggedValue ? $valor->getValue() : $valor;
}

function entornoRedis(mixed $environment): array
{
    $environment = quitarEtiquetaRedis($environment);

    if (! is_array($environment)) {
        return [];
    }

    $resultado = [];

    foreach ($environment as $clave => $valor) {
        if (is_int($clave)) {
            [$clave, $valor] = array_pad(explode('=', (string) $valor, 2), 2, '');
        }

        $resultado[(string) $clave] = (string) $valor;
    }

    return $resultado;
}

function secretosDelServicioRedis(mixed $secretos): array
{
    $secretos = quitarEtiquetaRedis($secretos);

    if (! is_array($secretos)) {
        return [];
    }

    return array_values(array_map(
        static fn (mixed $secreto): string => is_array($secreto)
            ? (string) ($secreto['source'] ?? '')
            : (string) $secreto,
        $secretos,
    ));
}

function comandoRedisSeguro(array $compose): string
{
    $comando = $compose['services']['redis']['command'] ?? [];

    return is_array($comando)
        ? implode("\n", array_map(static fn (mixed $parte): string => (string) $parte, $comando))
        : (string) $comando;
}

it('declara la contraseña como secreto Compose y ejecuta Redis como usuario redis', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));
    $redis = $compose['services']['redis'];

    expect($compose['secrets']['redis_password'] ?? null)
        ->toBe(['environment' => 'REDIS_PASSWORD'])
        ->and($redis['user'] ?? null)
        ->toBe('redis')
        ->and(secretosDelServicioRedis($redis['secrets'] ?? null))
        ->toContain('redis_password');
});

it('genera requirepass en archivo privado y no en los argumentos', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));
    $comando = comandoRedisSeguro($compose);

    expect($comando)
        ->toContain('/run/secrets/redis_password')
        ->toContain('umask 077')
        ->toContain('requirepass')
        ->toContain('/tmp/redis.conf')
        ->not->toContain('--requirepass')
        ->not->toContain('${REDIS_PASSWORD')
        ->not->toContain('REDISCLI_AUTH');
});

it('no expone REDIS_PASSWORD en el entorno del contenedor Redis ni en los procesos clientes', function () {
    $desarrollo = composeRedisDesde(base_path('docker-compose.yml'));
    $produccion = composeRedisDesde(base_path('docker-compose.prod.yml'));

    foreach (['redis'] as $servicio) {
        expect(entornoRedis($desarrollo['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }

    foreach (['app', 'worker', 'reverb'] as $servicio) {
        expect(entornoRedis($produccion['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }
});

it('el override de producción monta explícitamente el secreto en Redis', function () {
    $compose = composeRedisDesde(base_path('docker-compose.prod.yml'));
    $redis = $compose['services']['redis'];

    expect(secretosDelServicioRedis($redis['secrets'] ?? null))
        ->toContain('redis_password');
});

it('el ejemplo documenta REDIS_PASSWORD vacío y no una URL con autenticación vacía', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)
        ->toMatch('/^REDIS_PASSWORD=[ \t]*$/m')
        ->not->toMatch('/^REDIS_PASSWORD=\S+/m')
        ->not->toMatch('/^#?\s*REDIS_URL=redis:\/\/\S*:@/m');
});

it('los servicios sin Redis no reciben el secreto', function () {
    $compose = composeRedisDesde(base_path('docker-compose.yml'));

    foreach (['vision', 'transcriptor', 'osrm'] as $servicio) {
        expect(entornoRedis($compose['services'][$servicio]['environment'] ?? null))
            ->not->toHaveKey('REDIS_PASSWORD');
    }
});
```

### Comandos exactos de verificación y salida esperada

```bash
docker exec -w /app seguridad-graneros-app-frankenphp \
  php -d memory_limit=1G vendor/bin/pest \
  tests/Feature/RedisConClaveEnElComposeTest.php \
  tests/Feature/Strix/ConfiguracionSinSecretosTest.php
```

Salida esperada: código `0`, todos los tests en verde y `0 failed`.

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  config --quiet
```

Salida esperada: stdout vacío y código `0`.

Con el stack levantado:

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T redis redis-cli ping
```

Salida esperada: `(error) NOAUTH Authentication required.`

```bash
docker compose --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T redis sh -c \
  'REDISCLI_AUTH="$(cat /run/secrets/redis_password)" redis-cli ping'
```

Salida esperada: `PONG`. El valor nunca se imprime.

```bash
docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' \
  seguridad-graneros-app-redis | grep -q '^REDIS_PASSWORD='
```

Salida esperada: código `1` y ninguna salida.

```bash
docker exec seguridad-graneros-app-redis \
  sh -c "tr '\0' ' ' < /proc/1/cmdline"
```

Salida esperada: una línea equivalente a `redis-server /tmp/redis.conf`, sin contraseña ni `--requirepass`.

### Criterios de aceptación verificables

- `redis-cli ping` sin autenticación devuelve `NOAUTH`.
- `redis-cli ping` usando `REDISCLI_AUTH` desde el archivo secreto devuelve `PONG`.
- El proceso Redis no tiene la contraseña en `/proc/1/cmdline`.
- `docker inspect` no muestra `REDIS_PASSWORD` en `Config.Env` del contenedor Redis.
- El archivo de configuración temporal se crea después de `umask 077`.
- `app`, `worker` y `reverb` siguen autenticándose usando el `.env` materializado, sin duplicar el secreto en `environment`.
- La contraseña de producción solo existe en `secretos-graneros/seguridad/produccion.enc.env`, cifrada.
- No se modifican `.githooks/strix-guard.sha256`, `.worktrees/` ni se sobrescribe el cambio ajeno de `.env.example`.

## Tarea 2: Corregir aritmética mensual sin desbordamiento

### Archivos exactos a modificar

- `app/Support/Mapa/DatosDelMapa.php:429`.
- `app/Http/Controllers/Consola/MapaDeSalaController.php:130`.
- `tests/Feature/Consola/MapaDeLaSalaTest.php`.

### Qué cambiar

En `DatosDelMapa.php`, cambiar únicamente:

```php
now()->subMonths($meses)
```

por:

```php
now()->subMonthsNoOverflow($meses)
```

La expresión completa debe quedar:

```php
->where('created_at', '>=', $desde?->copy()->startOfDay() ?? now()->subMonthsNoOverflow($meses))
```

En `MapaDeSalaController.php`, cambiar únicamente:

```php
$desde->copy()->addMonths(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)
```

por:

```php
$desde->copy()->addMonthsNoOverflow(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)
```

La condición completa debe quedar:

```php
if ($desde !== null && $desde->copy()->addMonthsNoOverflow(self::ANCHO_MAXIMO_DEL_CALOR_EN_MESES)->lt($hasta ?? now()->startOfDay())) {
```

No modificar el límite de 24 meses de `app/Http/Controllers/Consola/MapaDeSalaController.php:126`.

### Tests completos TDD

En `tests/Feature/Consola/MapaDeLaSalaTest.php`, añadir `use Carbon\Carbon;` junto a los imports y estos dos tests:

```php
it('el calor incluye el último día del mes anterior al restar meses sin desbordar', function () {
    $this->travelTo(Carbon::parse('2025-03-31 12:00:00'));

    Incidente::factory()->create([
        'latitud' => -34.060,
        'longitud' => -70.720,
        'prioridad' => 'alta',
        'created_at' => Carbon::parse('2025-02-28 12:00:00'),
        'updated_at' => Carbon::parse('2025-02-28 12:00:00'),
    ]);

    $respuesta = $this->actingAs(operadorDelMapa())
        ->getJson('/consola/sala/mapa/calor?meses=1')
        ->assertOk();

    expect($respuesta->json('puntos'))->toHaveCount(1);
});

it('rechaza un rango de doce meses y un día cuando el inicio cae en un día bisiesto', function () {
    $this->travelTo(Carbon::parse('2025-03-01 12:00:00'));

    $this->actingAs(operadorDelMapa())
        ->getJson('/consola/sala/mapa/calor?desde=2024-02-29&hasta=2025-03-01')
        ->assertUnprocessable()
        ->assertJsonValidationErrors('hasta');
});
```

El primer test falla con `subMonths()` porque `2025-03-31 - 1 mes` produce `2025-03-03`, excluyendo el incidente del `2025-02-28`. El segundo falla con `addMonths()` porque `2024-02-29 + 12 meses` produce `2025-03-01`, aceptando un rango que debe rechazarse.

### Comando exacto de verificación y salida esperada

```bash
docker exec -w /app \
  -e APP_ENV=testing \
  -e DB_DATABASE=sistema_mapa_calendario_test \
  -e PRIVACIDAD_SISTEMA=seguridad \
  seguridad-graneros-app-frankenphp \
  php -d memory_limit=1G vendor/bin/pest \
  tests/Feature/Consola/MapaDeLaSalaTest.php
```

Salida esperada: código `0`, todos los tests del archivo en verde y `0 failed`.

### Criterios de aceptación verificables

- El incidente del `2025-02-28` aparece en la ventana de un mes calculada desde `2025-03-31`.
- El rango `2024-02-29`–`2025-03-01` es rechazado por superar 12 meses calendario.
- Los rangos válidos existentes del mapa continúan aceptándose.
- Solo se modifican las dos expresiones solicitadas; no se cambian consultas SQL, contratos HTTP, nombres de parámetros ni límites funcionales.

## Fuera de alcance

- No leer, descifrar, imprimir, copiar ni resumir valores de `.env`, SOPS, age, contraseñas, tokens, certificados o llaves.
- No editar directamente `.env` ni archivos descifrados.
- No modificar `.githooks/strix-guard.sha256`, `.worktrees/` ni otros cambios ajenos.
- No cambiar `config/database.php`, `config/reverb.php`, sesiones, colas, Horizon, MariaDB, Reverb, redes Docker ni imágenes.
- No cambiar `.github/workflows/imagen.yml`: ya materializa el repositorio SOPS+age existente.
- No cambiar el límite de retención de 24 meses ni otros usos de fechas.
- No borrar claves Redis existentes, vaciar la base Redis ni rotar sesiones manualmente.
- No ejecutar commits, push, merge, PR ni limpieza de worktrees.

PLAN_LISTO
