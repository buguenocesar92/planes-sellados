## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git muestran la rama correcta `bugfix/claude-correo-en-log-2026-10-29`, un cambio ajeno en `.env.example` que no debe tocarse, y varios worktrees activos.
- No se leyó `.env.example` ni ningún archivo de credenciales.
- No existe un archivo separado de crítica/revisión. La revisión anterior está documentada dentro de `tests/Unit/VersionDeFrankenPHPTest.php:1792-1803`; sus casos de `latest` y etiquetas preliminares deben conservarse.
- `docs/redis-acl.md:32` y `:140` conceden `+@write` y `+@scripting`. Eso habilita comandos innecesarios como `FUNCTION`, `SCRIPT`, `FCALL` y variantes de evaluación de solo lectura.
- La mitigación actual depende de `-@dangerous` y del orden de reglas (`docs/redis-acl.md:45-47`), sin denegaciones explícitas para `RESTORE` y comandos de replicación.
- `tests/Unit/RedisConAclTest.php:465-491` valida precisamente las categorías amplias actuales; debe cambiarse al contrato mínimo.
- El smoke test real de Redis está en `tests/Unit/RedisConAclTest.php:726-844`; actualmente prueba `CONFIG`, `ACL`, `KEYS` y `FLUSHALL`, pero no los comandos indicados.
- `Dockerfile:8` usa `composer:2`, `:100` usa `node:26-alpine`, `:162` usa `dunglas/frankenphp:1.13.2-php8.5-alpine` y `:186` vuelve a copiar Composer desde `composer:2`.
- `Dockerfile:14` ejecuta `install-php-extensions`, pero el archivo no contiene el `COPY` del instalador. La corrección exacta indicada es `mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8`.
- `tests/Unit/VersionDeFrankenPHPTest.php:683-691` devuelve `null` ante cualquier digest; por tanto rechaza correctamente la política nueva y debe invertirse.
- `tests/Feature/HigieneDeDespliegueTest.php:290-315` solo acepta `FROM dunglas/frankenphp:<tag>` y no valida digest.
- `docker-compose.yml:166` y `:205` usa `mariadb:11` y `redis:7-alpine` sin digest.
- `.github/dependabot.yml:61-74` solo configura `package-ecosystem: docker`; falta `docker-compose`.
- No hay ningún digest `sha256:<64 hex>` versionado. Los digest de Composer, Node, FrankenPHP, MariaDB y Redis deben resolverse contra el registro; no se deben inventar ni dejar marcadores en el código.

## Tarea 1: ACL Redis mínima y denegaciones explícitas

Archivos a modificar:

- `docs/redis-acl.md`
- `tests/Unit/RedisConAclTest.php`

Qué cambiar:

1. Reemplazar la regla `app` tanto en `docs/redis-acl.md:32` como en el bloque de desarrollo de `:140` por exactamente:

```text
user app on ><CONTRASEÑA> ~* &* +@read +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@transaction +@connection +eval +evalsha -@admin -@dangerous -acl -config -debug -module -restore -migrate -psync -sync -replicaof -client|unblock -script|* -function|* -fcall* -eval_ro -evalsha_ro
```

`<CONTRASEÑA>` es únicamente el marcador documental; nunca debe reemplazarse por un valor real versionado.

2. El orden debe mantenerse: todos los permisos positivos primero y todas las denegaciones al final.

3. Actualizar la explicación de `docs/redis-acl.md:45-48`:

- Eliminar la afirmación de que se concede `+@write` o `+@scripting`.
- Explicar que las operaciones de datos se conceden mediante las categorías específicas existentes.
- Explicar que Laravel solo recibe `+eval` y `+evalsha`.
- Documentar las denegaciones explícitas de `RESTORE`, replicación, `CLIENT UNBLOCK`, `SCRIPT`, `FUNCTION`, `FCALL` y `EVAL_*_RO`.
- Mantener `-@dangerous`, pero aclarar que ya no es la única protección de `RESTORE`.

4. Sustituir el cuerpo del test de `tests/Unit/RedisConAclTest.php:465-491` por este contrato exacto:

```php
it('el ACL documentado concede sólo las operaciones mínimas y niega explícitamente los comandos peligrosos', function () {
    $app = reglaAclDocumentada('app');

    $tokens = preg_split('/\s+/', trim($app));

    expect($tokens)->toBe([
        'user',
        'app',
        'on',
        '>CLAVE',
        '~*',
        '&*',
        '+@read',
        '+@keyspace',
        '+@list',
        '+@hash',
        '+@set',
        '+@sortedset',
        '+@string',
        '+@stream',
        '+@pubsub',
        '+@transaction',
        '+@connection',
        '+eval',
        '+evalsha',
        '-@admin',
        '-@dangerous',
        '-acl',
        '-config',
        '-debug',
        '-module',
        '-restore',
        '-migrate',
        '-psync',
        '-sync',
        '-replicaof',
        '-client|unblock',
        '-script|*',
        '-function|*',
        '-fcall*',
        '-eval_ro',
        '-evalsha_ro',
    ]);

    expect($app)
        ->not->toContain('+@write')
        ->not->toContain('+@scripting')
        ->not->toContain('+@all');

    expect(reglaAclDocumentada('default'))->toBe('user default off');
});
```

5. Extender el smoke test existente `tests/Unit/RedisConAclTest.php:726-844` con estas pruebas, antes de las comprobaciones positivas de `SET`, `EVAL` y `PUBLISH`:

```php
$comandosNegados = [
    ['RESTORE', 'candado', '0', 'valor'],
    ['MIGRATE', '127.0.0.1', '6379', 'candado', '0', '1'],
    ['PSYNC', '?', '-1'],
    ['SYNC'],
    ['REPLICAOF', 'NO', 'ONE'],
    ['CLIENT', 'UNBLOCK', '1'],
    ['SCRIPT', 'LOAD', 'return 1'],
    ['SCRIPT', 'FLUSH'],
    ['SCRIPT', 'DEBUG', 'YES'],
    ['FUNCTION', 'LOAD', "#!lua name=candado\nredis.register_function('candado', function() return 1 end)"],
    ['FUNCTION', 'RESTORE', 'valor'],
    ['FCALL', 'candado', '0'],
    ['FCALL_RO', 'candado', '0'],
    ['EVAL_RO', 'return 1', '0'],
    ['EVALSHA_RO', str_repeat('0', 40), '0'],
];

foreach ($comandosNegados as $comando) {
    $resultado = ejecutarDocker(array_merge([
        'exec',
        $contenedor,
        'redis-cli',
        '--user',
        'app',
        '--pass',
        $clave,
    ], $comando));

    expect($resultado->getOutput())->toContain(
        'NOPERM',
        'el comando Redis '.implode(' ', $comando).' quedó permitido',
    );
}
```

6. Mantener las comprobaciones positivas existentes:

- `SET` debe funcionar.
- `EVAL` debe funcionar.
- Añadir también `EVALSHA` con un script previamente cargado no es posible porque `SCRIPT LOAD` debe quedar negado; por tanto el contrato de aplicación debe ser `EVAL`/`EVALSHA` permitidos por ACL, aunque el smoke test solo pueda ejecutar `EVAL` directamente.

Test completo adicional de orden:

```php
it('las denegaciones explícitas del ACL aparecen después de todos los permisos', function () {
    $tokens = preg_split('/\s+/', trim(reglaAclDocumentada('app')));

    $primerPermisoNegado = null;

    foreach ($tokens as $indice => $token) {
        if (str_starts_with($token, '-')) {
            $primerPermisoNegado = $indice;

            break;
        }
    }

    expect($primerPermisoNegado)->not->toBeNull();

    foreach ($tokens as $indice => $token) {
        if (str_starts_with($token, '+')) {
            expect($indice)->toBeLessThan($primerPermisoNegado);
        }
    }
});
```

Comando exacto:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/RedisConAclTest.php
```

Salida esperada:

```text
PASS  tests/Unit/RedisConAclTest.php
Tests: ... passed
```

Criterios de aceptación:

- No aparece `+@write`, `+@scripting` ni `+@all`.
- Aparecen exactamente `+eval` y `+evalsha`.
- Aparecen las once denegaciones explícitas solicitadas.
- Las denegaciones están después de los permisos positivos.
- El smoke test obtiene `NOPERM` para todos los comandos peligrosos.
- `SET`, `EVAL` y `PUBLISH` siguen funcionando.
- La regla de `healthcheck` no cambia.
- No se lee ni se versiona ningún valor real de `REDIS_PASSWORD`.

## Tarea 2: Imágenes fijadas por digest y candado de FrankenPHP

Archivos a crear o modificar:

- `Dockerfile`
- `tests/Unit/VersionDeFrankenPHPTest.php`
- `tests/Feature/HigieneDeDespliegueTest.php`
- `tests/Feature/ComposerEnElBuildTest.php`
- Crear `tests/Unit/ImagenesFijadasTest.php`

Resolución obligatoria de digest:

Ejecutar contra el registro, para cada etiqueta exacta:

```bash
docker buildx imagetools inspect composer:2 | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect node:26-alpine | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect dunglas/frankenphp:1.13.2-php8.5-alpine | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect mariadb:11 | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect redis:7-alpine | awk '/^Digest:/ {print $2; exit}'
```

Cada salida debe ser exactamente `sha256:` seguido de 64 caracteres hexadecimales. No usar placeholders, `latest`, tags sin digest ni digest inventados. El digest conocido del instalador es:

```text
sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8
```

Cambios críticos en `Dockerfile`:

```dockerfile
FROM composer:2@sha256:<DIGEST_COMPOSER_2> AS vendor

COPY --from=mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8 /usr/bin/install-php-extensions /usr/local/bin/

RUN install-php-extensions pdo_mysql pcntl redis zip gd intl
```

```dockerfile
FROM node:26-alpine@sha256:<DIGEST_NODE_26_ALPINE> AS assets
```

```dockerfile
FROM dunglas/frankenphp:1.13.2-php8.5-alpine@sha256:<DIGEST_FRANKENPHP_1_13_2>
```

```dockerfile
COPY --from=composer:2@sha256:<DIGEST_COMPOSER_2> /usr/bin/composer /usr/bin/composer
```

El mismo digest debe usarse en `FROM composer:2@...` y `COPY --from=composer:2@...`.

Actualizar `tests/Feature/ComposerEnElBuildTest.php` con este test completo:

```php
it('copia install-php-extensions desde una imagen fijada antes de invocarlo', function () {
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));

    $copia = 'COPY --from=mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8 /usr/bin/install-php-extensions /usr/local/bin/';
    $posicionCopia = strpos($dockerfile, $copia);
    $posicionUso = strpos($dockerfile, 'RUN install-php-extensions pdo_mysql pcntl redis zip gd intl');

    expect($posicionCopia)->not->toBeFalse()
        ->and($posicionUso)->not->toBeFalse()
        ->and($posicionCopia)->toBeLessThan($posicionUso);
});
```

Cambios en `tests/Unit/VersionDeFrankenPHPTest.php`:

1. Mantener la firma de `versionDeLaImagen(string $referencia): ?string`.
2. Cambiar su contrato: una referencia con etiqueta y digest válido debe devolver la versión de la etiqueta.

```php
function versionDeLaImagen(string $referencia): ?string
{
    $partes = separarReferenciaDeImagen($referencia);

    if ($partes['etiqueta'] === null) {
        return null;
    }

    return versionDeUnaEtiqueta($partes['etiqueta']);
}
```

3. Añadir:

```php
function tieneDigestValido(string $referencia): bool
{
    $digest = separarReferenciaDeImagen($referencia)['digest'];

    return $digest !== null
        && preg_match('/^sha256:[0-9a-f]{64}$/i', $digest) === 1;
}
```

4. En `referenciasActivasDeFrankenPHP()` y `revisarSobreescritura()`, rechazar cualquier referencia de FrankenPHP sin digest válido con este texto exacto:

```text
(la imagen no está fijada por un digest sha256 válido)
```

La validación debe ejecutarse antes de aceptar una etiqueta. Una etiqueta válida sin digest no pasa; una etiqueta válida con digest sí se compara contra `VERSION_MINIMA_DE_FRANKENPHP`.

5. Reemplazar el test actual `una imagen fijada por digest no se aprueba sin saber su versión` por estos tests completos:

```php
it('una imagen con etiqueta mínima y digest válido pasa', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => 'FROM dunglas/frankenphp:1.13.2-php8.5-alpine@sha256:'.str_repeat('a', 64)."\n",
    ]);

    try {
        expect(referenciasActivasDeFrankenPHP($raiz))->toBeEmpty();
    } finally {
        borrarArbolTemporal($raiz);
    }
});

it('una imagen con etiqueta anterior y digest válido falla por versión', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => 'FROM dunglas/frankenphp:1.13.1-php8.5-alpine@sha256:'.str_repeat('a', 64)."\n",
    ]);

    try {
        $hallazgos = referenciasActivasDeFrankenPHP($raiz);

        expect($hallazgos)->toHaveCount(1)
            ->and($hallazgos[0])->toContain('1.13.1')
            ->and($hallazgos[0])->toContain('anterior a 1.13.2');
    } finally {
        borrarArbolTemporal($raiz);
    }
});

it('una imagen con etiqueta válida pero sin digest falla explícitamente', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => "FROM dunglas/frankenphp:1.13.2-php8.5-alpine\n",
    ]);

    try {
        $hallazgos = referenciasActivasDeFrankenPHP($raiz);

        expect($hallazgos)->toHaveCount(1)
            ->and($hallazgos[0])->toContain('digest sha256 válido');
    } finally {
        borrarArbolTemporal($raiz);
    }
});
```

6. Actualizar todos los fixtures positivos de `VersionDeFrankenPHPTest.php` para incluir un digest de prueba:

```php
function referenciaFrankenPHPDePrueba(string $etiqueta): string
{
    return 'dunglas/frankenphp:'.$etiqueta.'@sha256:'.str_repeat('a', 64);
}
```

Los casos de `latest`, variables sin resolver, `--build-arg` viejo, etiquetas preliminares y archivos alternativos deben conservarse y seguir fallando por su motivo original.

Crear `tests/Unit/ImagenesFijadasTest.php` con este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

$raizDeImagenes = dirname(__DIR__, 2);

function imagenesExternasDelDockerfile(string $contenido): array
{
    $imagenes = [];

    foreach (preg_split('/\R/', $contenido) ?: [] as $linea) {
        if (preg_match('/^\s*FROM\s+(?:--platform=\S+\s+)?(\S+)/i', $linea, $coincidencia) === 1) {
            $imagenes[] = $coincidencia[1];
        }

        if (preg_match('/^\s*COPY\s+--from=(\S+)/i', $linea, $coincidencia) === 1
            && (str_contains($coincidencia[1], ':') || str_contains($coincidencia[1], '@'))) {
            $imagenes[] = $coincidencia[1];
        }
    }

    return $imagenes;
}

it('todas las imágenes externas del Dockerfile llevan tag y digest', function () use ($raizDeImagenes) {
    $imagenes = imagenesExternasDelDockerfile(
        (string) file_get_contents($raizDeImagenes.'/Dockerfile'),
    );

    expect($imagenes)->toHaveCount(5);

    $nombres = array_map(
        static fn (string $imagen): string => explode('@', $imagen, 2)[0],
        $imagenes,
    );

    expect($nombres)->toEqualCanonicalizing([
        'composer:2',
        'mlocati/php-extension-installer:2.13.1',
        'node:26-alpine',
        'dunglas/frankenphp:1.13.2-php8.5-alpine',
        'composer:2',
    ]);

    foreach ($imagenes as $imagen) {
        expect($imagen)->toMatch(
            '/^(?:[a-z0-9.-]+\/)*[a-z0-9._-]+:[^@\s]+@sha256:[0-9a-f]{64}$/i',
        );
    }
});

it('las imágenes literales de los compose llevan tag y digest', function () use ($raizDeImagenes) {
    $imagenes = [];

    foreach (['docker-compose.yml', 'docker-compose.prod.yml'] as $archivo) {
        $yaml = Yaml::parseFile($raizDeImagenes.'/'.$archivo, Yaml::PARSE_CUSTOM_TAGS);

        foreach ($yaml['services'] ?? [] as $servicio) {
            $imagen = $servicio['image'] ?? null;

            if (is_string($imagen) && ! str_starts_with($imagen, '${')) {
                $imagenes[] = $imagen;
            }
        }
    }

    expect($imagenes)->toHaveCount(2);

    $nombres = array_map(
        static fn (string $imagen): string => explode('@', $imagen, 2)[0],
        $imagenes,
    );

    expect($nombres)->toEqualCanonicalizing([
        'mariadb:11',
        'redis:7-alpine',
    ]);

    foreach ($imagenes as $imagen) {
        expect($imagen)->toMatch(
            '/^(?:[a-z0-9.-]+\/)*[a-z0-9._-]+:[^@\s]+@sha256:[0-9a-f]{64}$/i',
        );
    }
});
```

Comandos exactos:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/VersionDeFrankenPHPTest.php tests/Unit/ImagenesFijadasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/HigieneDeDespliegueTest.php
```

```bash
DOCKER_BUILDKIT=1 docker build --progress=plain --secret id=composer_auth,src=docker/composer-auth.placeholder -t scaffold-laravel-filament-pwa:pin-check .
```

Salida esperada:

```text
PASS  tests/Unit/VersionDeFrankenPHPTest.php
PASS  tests/Unit/ImagenesFijadasTest.php
PASS  tests/Feature/ComposerEnElBuildTest.php
PASS  tests/Feature/HigieneDeDespliegueTest.php
```

y el build debe terminar sin `exit=127`, especialmente en el `RUN install-php-extensions`.

Criterios de aceptación:

- Todas las referencias externas del Dockerfile tienen tag y digest.
- `composer:2` usa el mismo digest en `FROM` y `COPY`.
- El instalador queda fijado exactamente a `2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8`.
- FrankenPHP conserva la etiqueta real `1.13.2-php8.5-alpine`.
- Una etiqueta FrankenPHP válida con digest se compara contra `1.13.2`.
- Una etiqueta válida sin digest falla.
- Un digest sin etiqueta sigue fallando por versión indeterminada.
- Las pruebas de `latest`, `rc`, `beta`, `alpha`, `dev`, ARG y sobreescrituras no se eliminan.
- Los dos compose tienen digest para sus imágenes literales `mariadb` y `redis`.
- No se modifican las imágenes de servicio de GitHub Actions.

## Tarea 3: Actualizar Dependabot para Docker Compose

Archivos a crear o modificar:

- `.github/dependabot.yml`
- Crear `tests/Unit/DependabotDockerComposeTest.php`

Qué cambiar:

Conservar el bloque existente `package-ecosystem: docker` para el Dockerfile y añadir este bloque independiente:

```yaml
  - package-ecosystem: docker-compose
    target-branch: develop
    directory: "/"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    groups:
      menores:
        patterns: ["*"]
        update-types: [minor, patch]
```

No reemplazar el bloque `docker`: uno vigila `Dockerfile` y el nuevo vigila `docker-compose.yml` y `docker-compose.prod.yml`.

Test completo en `tests/Unit/DependabotDockerComposeTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

it('Dependabot vigila las imágenes de Docker Compose en develop', function () {
    $configuracion = Yaml::parseFile(dirname(__DIR__, 2).'/.github/dependabot.yml');

    $actualizaciones = array_values(array_filter(
        $configuracion['updates'] ?? [],
        static fn (mixed $actualizacion): bool => is_array($actualizacion)
            && ($actualizacion['package-ecosystem'] ?? null) === 'docker-compose',
    ));

    expect($actualizaciones)->toHaveCount(1);

    $actualizacion = $actualizaciones[0];

    expect($actualizacion)->toMatchArray([
        'package-ecosystem' => 'docker-compose',
        'target-branch' => 'develop',
        'directory' => '/',
        'schedule' => [
            'interval' => 'weekly',
            'day' => 'monday',
        ],
        'open-pull-requests-limit' => 5,
        'groups' => [
            'menores' => [
                'patterns' => ['*'],
                'update-types' => ['minor', 'patch'],
            ],
        ],
    ]);
});

it('Dependabot conserva el ecosistema docker para el Dockerfile', function () {
    $configuracion = Yaml::parseFile(dirname(__DIR__, 2).'/.github/dependabot.yml');

    $ecosistemas = array_map(
        static fn (array $actualizacion): string => (string) ($actualizacion['package-ecosystem'] ?? ''),
        array_filter($configuracion['updates'] ?? [], 'is_array'),
    );

    expect($ecosistemas)->toContain('docker')
        ->and($ecosistemas)->toContain('docker-compose');
});
```

Comando exacto:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/DependabotDockerComposeTest.php
```

Salida esperada:

```text
PASS  tests/Unit/DependabotDockerComposeTest.php
Tests: 2 passed
```

Criterios de aceptación:

- `.github/dependabot.yml` contiene ambos ecosistemas: `docker` y `docker-compose`.
- El nuevo ecosistema apunta a `/` y a `develop`.
- La frecuencia es semanal los lunes.
- Dependabot puede actualizar los digest de `mariadb:11` y `redis:7-alpine`.
- No se elimina ni se modifica la configuración existente de Composer, npm, GitHub Actions ni Docker.
- La prueba falla si desaparece cualquiera de los dos ecosistemas.

## Fuera de alcance

- No tocar `.env.example`, cuyo cambio ya existía antes de esta tarea.
- No leer, imprimir, copiar ni modificar `.env`, secretos montados, archivos SOPS, tokens, contraseñas, certificados o llaves.
- No modificar `docker-compose.prod.yml` salvo que el cambio de digest requiera ajustar una imagen literal; sus referencias `${APP_IMAGE:?...}` deben conservarse.
- No modificar las imágenes `mariadb`/`redis` de los servicios de GitHub Actions en `.github/workflows/ci.yml` o `generador.yml`.
- No cambiar dependencias PHP/npm, versiones de Laravel, FrankenPHP, Redis o MariaDB; solo fijar las etiquetas actuales mediante digest.
- No eliminar pruebas existentes de FrankenPHP relacionadas con ARG, `latest`, etiquetas preliminares, workflows, Makefiles o Dockerfiles alternativos.
- No hacer commits, push, merge, checkout, switch, stash ni limpieza de worktrees.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git muestran la rama correcta `bugfix/claude-correo-en-log-2026-10-29`, un cambio ajeno en `.env.example` que no debe tocarse, y varios worktrees activos.
- No se leyó `.env.example` ni ningún archivo de credenciales.
- No existe un archivo separado de crítica/revisión. La revisión anterior está documentada dentro de `tests/Unit/VersionDeFrankenPHPTest.php:1792-1803`; sus casos de `latest` y etiquetas preliminares deben conservarse.
- `docs/redis-acl.md:32` y `:140` conceden `+@write` y `+@scripting`. Eso habilita comandos innecesarios como `FUNCTION`, `SCRIPT`, `FCALL` y variantes de evaluación de solo lectura.
- La mitigación actual depende de `-@dangerous` y del orden de reglas (`docs/redis-acl.md:45-47`), sin denegaciones explícitas para `RESTORE` y comandos de replicación.
- `tests/Unit/RedisConAclTest.php:465-491` valida precisamente las categorías amplias actuales; debe cambiarse al contrato mínimo.
- El smoke test real de Redis está en `tests/Unit/RedisConAclTest.php:726-844`; actualmente prueba `CONFIG`, `ACL`, `KEYS` y `FLUSHALL`, pero no los comandos indicados.
- `Dockerfile:8` usa `composer:2`, `:100` usa `node:26-alpine`, `:162` usa `dunglas/frankenphp:1.13.2-php8.5-alpine` y `:186` vuelve a copiar Composer desde `composer:2`.
- `Dockerfile:14` ejecuta `install-php-extensions`, pero el archivo no contiene el `COPY` del instalador. La corrección exacta indicada es `mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8`.
- `tests/Unit/VersionDeFrankenPHPTest.php:683-691` devuelve `null` ante cualquier digest; por tanto rechaza correctamente la política nueva y debe invertirse.
- `tests/Feature/HigieneDeDespliegueTest.php:290-315` solo acepta `FROM dunglas/frankenphp:<tag>` y no valida digest.
- `docker-compose.yml:166` y `:205` usa `mariadb:11` y `redis:7-alpine` sin digest.
- `.github/dependabot.yml:61-74` solo configura `package-ecosystem: docker`; falta `docker-compose`.
- No hay ningún digest `sha256:<64 hex>` versionado. Los digest de Composer, Node, FrankenPHP, MariaDB y Redis deben resolverse contra el registro; no se deben inventar ni dejar marcadores en el código.

## Tarea 1: ACL Redis mínima y denegaciones explícitas

Archivos a modificar:

- `docs/redis-acl.md`
- `tests/Unit/RedisConAclTest.php`

Qué cambiar:

1. Reemplazar la regla `app` tanto en `docs/redis-acl.md:32` como en el bloque de desarrollo de `:140` por exactamente:

```text
user app on ><CONTRASEÑA> ~* &* +@read +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@transaction +@connection +eval +evalsha -@admin -@dangerous -acl -config -debug -module -restore -migrate -psync -sync -replicaof -client|unblock -script|* -function|* -fcall* -eval_ro -evalsha_ro
```

`<CONTRASEÑA>` es únicamente el marcador documental; nunca debe reemplazarse por un valor real versionado.

2. El orden debe mantenerse: todos los permisos positivos primero y todas las denegaciones al final.

3. Actualizar la explicación de `docs/redis-acl.md:45-48`:

- Eliminar la afirmación de que se concede `+@write` o `+@scripting`.
- Explicar que las operaciones de datos se conceden mediante las categorías específicas existentes.
- Explicar que Laravel solo recibe `+eval` y `+evalsha`.
- Documentar las denegaciones explícitas de `RESTORE`, replicación, `CLIENT UNBLOCK`, `SCRIPT`, `FUNCTION`, `FCALL` y `EVAL_*_RO`.
- Mantener `-@dangerous`, pero aclarar que ya no es la única protección de `RESTORE`.

4. Sustituir el cuerpo del test de `tests/Unit/RedisConAclTest.php:465-491` por este contrato exacto:

```php
it('el ACL documentado concede sólo las operaciones mínimas y niega explícitamente los comandos peligrosos', function () {
    $app = reglaAclDocumentada('app');

    $tokens = preg_split('/\s+/', trim($app));

    expect($tokens)->toBe([
        'user',
        'app',
        'on',
        '>CLAVE',
        '~*',
        '&*',
        '+@read',
        '+@keyspace',
        '+@list',
        '+@hash',
        '+@set',
        '+@sortedset',
        '+@string',
        '+@stream',
        '+@pubsub',
        '+@transaction',
        '+@connection',
        '+eval',
        '+evalsha',
        '-@admin',
        '-@dangerous',
        '-acl',
        '-config',
        '-debug',
        '-module',
        '-restore',
        '-migrate',
        '-psync',
        '-sync',
        '-replicaof',
        '-client|unblock',
        '-script|*',
        '-function|*',
        '-fcall*',
        '-eval_ro',
        '-evalsha_ro',
    ]);

    expect($app)
        ->not->toContain('+@write')
        ->not->toContain('+@scripting')
        ->not->toContain('+@all');

    expect(reglaAclDocumentada('default'))->toBe('user default off');
});
```

5. Extender el smoke test existente `tests/Unit/RedisConAclTest.php:726-844` con estas pruebas, antes de las comprobaciones positivas de `SET`, `EVAL` y `PUBLISH`:

```php
$comandosNegados = [
    ['RESTORE', 'candado', '0', 'valor'],
    ['MIGRATE', '127.0.0.1', '6379', 'candado', '0', '1'],
    ['PSYNC', '?', '-1'],
    ['SYNC'],
    ['REPLICAOF', 'NO', 'ONE'],
    ['CLIENT', 'UNBLOCK', '1'],
    ['SCRIPT', 'LOAD', 'return 1'],
    ['SCRIPT', 'FLUSH'],
    ['SCRIPT', 'DEBUG', 'YES'],
    ['FUNCTION', 'LOAD', "#!lua name=candado\nredis.register_function('candado', function() return 1 end)"],
    ['FUNCTION', 'RESTORE', 'valor'],
    ['FCALL', 'candado', '0'],
    ['FCALL_RO', 'candado', '0'],
    ['EVAL_RO', 'return 1', '0'],
    ['EVALSHA_RO', str_repeat('0', 40), '0'],
];

foreach ($comandosNegados as $comando) {
    $resultado = ejecutarDocker(array_merge([
        'exec',
        $contenedor,
        'redis-cli',
        '--user',
        'app',
        '--pass',
        $clave,
    ], $comando));

    expect($resultado->getOutput())->toContain(
        'NOPERM',
        'el comando Redis '.implode(' ', $comando).' quedó permitido',
    );
}
```

6. Mantener las comprobaciones positivas existentes:

- `SET` debe funcionar.
- `EVAL` debe funcionar.
- Añadir también `EVALSHA` con un script previamente cargado no es posible porque `SCRIPT LOAD` debe quedar negado; por tanto el contrato de aplicación debe ser `EVAL`/`EVALSHA` permitidos por ACL, aunque el smoke test solo pueda ejecutar `EVAL` directamente.

Test completo adicional de orden:

```php
it('las denegaciones explícitas del ACL aparecen después de todos los permisos', function () {
    $tokens = preg_split('/\s+/', trim(reglaAclDocumentada('app')));

    $primerPermisoNegado = null;

    foreach ($tokens as $indice => $token) {
        if (str_starts_with($token, '-')) {
            $primerPermisoNegado = $indice;

            break;
        }
    }

    expect($primerPermisoNegado)->not->toBeNull();

    foreach ($tokens as $indice => $token) {
        if (str_starts_with($token, '+')) {
            expect($indice)->toBeLessThan($primerPermisoNegado);
        }
    }
});
```

Comando exacto:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/RedisConAclTest.php
```

Salida esperada:

```text
PASS  tests/Unit/RedisConAclTest.php
Tests: ... passed
```

Criterios de aceptación:

- No aparece `+@write`, `+@scripting` ni `+@all`.
- Aparecen exactamente `+eval` y `+evalsha`.
- Aparecen las once denegaciones explícitas solicitadas.
- Las denegaciones están después de los permisos positivos.
- El smoke test obtiene `NOPERM` para todos los comandos peligrosos.
- `SET`, `EVAL` y `PUBLISH` siguen funcionando.
- La regla de `healthcheck` no cambia.
- No se lee ni se versiona ningún valor real de `REDIS_PASSWORD`.

## Tarea 2: Imágenes fijadas por digest y candado de FrankenPHP

Archivos a crear o modificar:

- `Dockerfile`
- `tests/Unit/VersionDeFrankenPHPTest.php`
- `tests/Feature/HigieneDeDespliegueTest.php`
- `tests/Feature/ComposerEnElBuildTest.php`
- Crear `tests/Unit/ImagenesFijadasTest.php`

Resolución obligatoria de digest:

Ejecutar contra el registro, para cada etiqueta exacta:

```bash
docker buildx imagetools inspect composer:2 | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect node:26-alpine | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect dunglas/frankenphp:1.13.2-php8.5-alpine | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect mariadb:11 | awk '/^Digest:/ {print $2; exit}'
docker buildx imagetools inspect redis:7-alpine | awk '/^Digest:/ {print $2; exit}'
```

Cada salida debe ser exactamente `sha256:` seguido de 64 caracteres hexadecimales. No usar placeholders, `latest`, tags sin digest ni digest inventados. El digest conocido del instalador es:

```text
sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8
```

Cambios críticos en `Dockerfile`:

```dockerfile
FROM composer:2@sha256:<DIGEST_COMPOSER_2> AS vendor

COPY --from=mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8 /usr/bin/install-php-extensions /usr/local/bin/

RUN install-php-extensions pdo_mysql pcntl redis zip gd intl
```

```dockerfile
FROM node:26-alpine@sha256:<DIGEST_NODE_26_ALPINE> AS assets
```

```dockerfile
FROM dunglas/frankenphp:1.13.2-php8.5-alpine@sha256:<DIGEST_FRANKENPHP_1_13_2>
```

```dockerfile
COPY --from=composer:2@sha256:<DIGEST_COMPOSER_2> /usr/bin/composer /usr/bin/composer
```

El mismo digest debe usarse en `FROM composer:2@...` y `COPY --from=composer:2@...`.

Actualizar `tests/Feature/ComposerEnElBuildTest.php` con este test completo:

```php
it('copia install-php-extensions desde una imagen fijada antes de invocarlo', function () {
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));

    $copia = 'COPY --from=mlocati/php-extension-installer:2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8 /usr/bin/install-php-extensions /usr/local/bin/';
    $posicionCopia = strpos($dockerfile, $copia);
    $posicionUso = strpos($dockerfile, 'RUN install-php-extensions pdo_mysql pcntl redis zip gd intl');

    expect($posicionCopia)->not->toBeFalse()
        ->and($posicionUso)->not->toBeFalse()
        ->and($posicionCopia)->toBeLessThan($posicionUso);
});
```

Cambios en `tests/Unit/VersionDeFrankenPHPTest.php`:

1. Mantener la firma de `versionDeLaImagen(string $referencia): ?string`.
2. Cambiar su contrato: una referencia con etiqueta y digest válido debe devolver la versión de la etiqueta.

```php
function versionDeLaImagen(string $referencia): ?string
{
    $partes = separarReferenciaDeImagen($referencia);

    if ($partes['etiqueta'] === null) {
        return null;
    }

    return versionDeUnaEtiqueta($partes['etiqueta']);
}
```

3. Añadir:

```php
function tieneDigestValido(string $referencia): bool
{
    $digest = separarReferenciaDeImagen($referencia)['digest'];

    return $digest !== null
        && preg_match('/^sha256:[0-9a-f]{64}$/i', $digest) === 1;
}
```

4. En `referenciasActivasDeFrankenPHP()` y `revisarSobreescritura()`, rechazar cualquier referencia de FrankenPHP sin digest válido con este texto exacto:

```text
(la imagen no está fijada por un digest sha256 válido)
```

La validación debe ejecutarse antes de aceptar una etiqueta. Una etiqueta válida sin digest no pasa; una etiqueta válida con digest sí se compara contra `VERSION_MINIMA_DE_FRANKENPHP`.

5. Reemplazar el test actual `una imagen fijada por digest no se aprueba sin saber su versión` por estos tests completos:

```php
it('una imagen con etiqueta mínima y digest válido pasa', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => 'FROM dunglas/frankenphp:1.13.2-php8.5-alpine@sha256:'.str_repeat('a', 64)."\n",
    ]);

    try {
        expect(referenciasActivasDeFrankenPHP($raiz))->toBeEmpty();
    } finally {
        borrarArbolTemporal($raiz);
    }
});

it('una imagen con etiqueta anterior y digest válido falla por versión', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => 'FROM dunglas/frankenphp:1.13.1-php8.5-alpine@sha256:'.str_repeat('a', 64)."\n",
    ]);

    try {
        $hallazgos = referenciasActivasDeFrankenPHP($raiz);

        expect($hallazgos)->toHaveCount(1)
            ->and($hallazgos[0])->toContain('1.13.1')
            ->and($hallazgos[0])->toContain('anterior a 1.13.2');
    } finally {
        borrarArbolTemporal($raiz);
    }
});

it('una imagen con etiqueta válida pero sin digest falla explícitamente', function () {
    $raiz = arbolTemporalParaElCandado([
        'Dockerfile' => "FROM dunglas/frankenphp:1.13.2-php8.5-alpine\n",
    ]);

    try {
        $hallazgos = referenciasActivasDeFrankenPHP($raiz);

        expect($hallazgos)->toHaveCount(1)
            ->and($hallazgos[0])->toContain('digest sha256 válido');
    } finally {
        borrarArbolTemporal($raiz);
    }
});
```

6. Actualizar todos los fixtures positivos de `VersionDeFrankenPHPTest.php` para incluir un digest de prueba:

```php
function referenciaFrankenPHPDePrueba(string $etiqueta): string
{
    return 'dunglas/frankenphp:'.$etiqueta.'@sha256:'.str_repeat('a', 64);
}
```

Los casos de `latest`, variables sin resolver, `--build-arg` viejo, etiquetas preliminares y archivos alternativos deben conservarse y seguir fallando por su motivo original.

Crear `tests/Unit/ImagenesFijadasTest.php` con este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

$raizDeImagenes = dirname(__DIR__, 2);

function imagenesExternasDelDockerfile(string $contenido): array
{
    $imagenes = [];

    foreach (preg_split('/\R/', $contenido) ?: [] as $linea) {
        if (preg_match('/^\s*FROM\s+(?:--platform=\S+\s+)?(\S+)/i', $linea, $coincidencia) === 1) {
            $imagenes[] = $coincidencia[1];
        }

        if (preg_match('/^\s*COPY\s+--from=(\S+)/i', $linea, $coincidencia) === 1
            && (str_contains($coincidencia[1], ':') || str_contains($coincidencia[1], '@'))) {
            $imagenes[] = $coincidencia[1];
        }
    }

    return $imagenes;
}

it('todas las imágenes externas del Dockerfile llevan tag y digest', function () use ($raizDeImagenes) {
    $imagenes = imagenesExternasDelDockerfile(
        (string) file_get_contents($raizDeImagenes.'/Dockerfile'),
    );

    expect($imagenes)->toHaveCount(5);

    $nombres = array_map(
        static fn (string $imagen): string => explode('@', $imagen, 2)[0],
        $imagenes,
    );

    expect($nombres)->toEqualCanonicalizing([
        'composer:2',
        'mlocati/php-extension-installer:2.13.1',
        'node:26-alpine',
        'dunglas/frankenphp:1.13.2-php8.5-alpine',
        'composer:2',
    ]);

    foreach ($imagenes as $imagen) {
        expect($imagen)->toMatch(
            '/^(?:[a-z0-9.-]+\/)*[a-z0-9._-]+:[^@\s]+@sha256:[0-9a-f]{64}$/i',
        );
    }
});

it('las imágenes literales de los compose llevan tag y digest', function () use ($raizDeImagenes) {
    $imagenes = [];

    foreach (['docker-compose.yml', 'docker-compose.prod.yml'] as $archivo) {
        $yaml = Yaml::parseFile($raizDeImagenes.'/'.$archivo, Yaml::PARSE_CUSTOM_TAGS);

        foreach ($yaml['services'] ?? [] as $servicio) {
            $imagen = $servicio['image'] ?? null;

            if (is_string($imagen) && ! str_starts_with($imagen, '${')) {
                $imagenes[] = $imagen;
            }
        }
    }

    expect($imagenes)->toHaveCount(2);

    $nombres = array_map(
        static fn (string $imagen): string => explode('@', $imagen, 2)[0],
        $imagenes,
    );

    expect($nombres)->toEqualCanonicalizing([
        'mariadb:11',
        'redis:7-alpine',
    ]);

    foreach ($imagenes as $imagen) {
        expect($imagen)->toMatch(
            '/^(?:[a-z0-9.-]+\/)*[a-z0-9._-]+:[^@\s]+@sha256:[0-9a-f]{64}$/i',
        );
    }
});
```

Comandos exactos:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/VersionDeFrankenPHPTest.php tests/Unit/ImagenesFijadasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/HigieneDeDespliegueTest.php
```

```bash
DOCKER_BUILDKIT=1 docker build --progress=plain --secret id=composer_auth,src=docker/composer-auth.placeholder -t scaffold-laravel-filament-pwa:pin-check .
```

Salida esperada:

```text
PASS  tests/Unit/VersionDeFrankenPHPTest.php
PASS  tests/Unit/ImagenesFijadasTest.php
PASS  tests/Feature/ComposerEnElBuildTest.php
PASS  tests/Feature/HigieneDeDespliegueTest.php
```

y el build debe terminar sin `exit=127`, especialmente en el `RUN install-php-extensions`.

Criterios de aceptación:

- Todas las referencias externas del Dockerfile tienen tag y digest.
- `composer:2` usa el mismo digest en `FROM` y `COPY`.
- El instalador queda fijado exactamente a `2.13.1@sha256:35821db0661308f64aa18483bb3af56bedc3b40090ff441ed961327d1ccbceb8`.
- FrankenPHP conserva la etiqueta real `1.13.2-php8.5-alpine`.
- Una etiqueta FrankenPHP válida con digest se compara contra `1.13.2`.
- Una etiqueta válida sin digest falla.
- Un digest sin etiqueta sigue fallando por versión indeterminada.
- Las pruebas de `latest`, `rc`, `beta`, `alpha`, `dev`, ARG y sobreescrituras no se eliminan.
- Los dos compose tienen digest para sus imágenes literales `mariadb` y `redis`.
- No se modifican las imágenes de servicio de GitHub Actions.

## Tarea 3: Actualizar Dependabot para Docker Compose

Archivos a crear o modificar:

- `.github/dependabot.yml`
- Crear `tests/Unit/DependabotDockerComposeTest.php`

Qué cambiar:

Conservar el bloque existente `package-ecosystem: docker` para el Dockerfile y añadir este bloque independiente:

```yaml
  - package-ecosystem: docker-compose
    target-branch: develop
    directory: "/"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    groups:
      menores:
        patterns: ["*"]
        update-types: [minor, patch]
```

No reemplazar el bloque `docker`: uno vigila `Dockerfile` y el nuevo vigila `docker-compose.yml` y `docker-compose.prod.yml`.

Test completo en `tests/Unit/DependabotDockerComposeTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

it('Dependabot vigila las imágenes de Docker Compose en develop', function () {
    $configuracion = Yaml::parseFile(dirname(__DIR__, 2).'/.github/dependabot.yml');

    $actualizaciones = array_values(array_filter(
        $configuracion['updates'] ?? [],
        static fn (mixed $actualizacion): bool => is_array($actualizacion)
            && ($actualizacion['package-ecosystem'] ?? null) === 'docker-compose',
    ));

    expect($actualizaciones)->toHaveCount(1);

    $actualizacion = $actualizaciones[0];

    expect($actualizacion)->toMatchArray([
        'package-ecosystem' => 'docker-compose',
        'target-branch' => 'develop',
        'directory' => '/',
        'schedule' => [
            'interval' => 'weekly',
            'day' => 'monday',
        ],
        'open-pull-requests-limit' => 5,
        'groups' => [
            'menores' => [
                'patterns' => ['*'],
                'update-types' => ['minor', 'patch'],
            ],
        ],
    ]);
});

it('Dependabot conserva el ecosistema docker para el Dockerfile', function () {
    $configuracion = Yaml::parseFile(dirname(__DIR__, 2).'/.github/dependabot.yml');

    $ecosistemas = array_map(
        static fn (array $actualizacion): string => (string) ($actualizacion['package-ecosystem'] ?? ''),
        array_filter($configuracion['updates'] ?? [], 'is_array'),
    );

    expect($ecosistemas)->toContain('docker')
        ->and($ecosistemas)->toContain('docker-compose');
});
```

Comando exacto:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --compact tests/Unit/DependabotDockerComposeTest.php
```

Salida esperada:

```text
PASS  tests/Unit/DependabotDockerComposeTest.php
Tests: 2 passed
```

Criterios de aceptación:

- `.github/dependabot.yml` contiene ambos ecosistemas: `docker` y `docker-compose`.
- El nuevo ecosistema apunta a `/` y a `develop`.
- La frecuencia es semanal los lunes.
- Dependabot puede actualizar los digest de `mariadb:11` y `redis:7-alpine`.
- No se elimina ni se modifica la configuración existente de Composer, npm, GitHub Actions ni Docker.
- La prueba falla si desaparece cualquiera de los dos ecosistemas.

## Fuera de alcance

- No tocar `.env.example`, cuyo cambio ya existía antes de esta tarea.
- No leer, imprimir, copiar ni modificar `.env`, secretos montados, archivos SOPS, tokens, contraseñas, certificados o llaves.
- No modificar `docker-compose.prod.yml` salvo que el cambio de digest requiera ajustar una imagen literal; sus referencias `${APP_IMAGE:?...}` deben conservarse.
- No modificar las imágenes `mariadb`/`redis` de los servicios de GitHub Actions en `.github/workflows/ci.yml` o `generador.yml`.
- No cambiar dependencias PHP/npm, versiones de Laravel, FrankenPHP, Redis o MariaDB; solo fijar las etiquetas actuales mediante digest.
- No eliminar pruebas existentes de FrankenPHP relacionadas con ARG, `latest`, etiquetas preliminares, workflows, Makefiles o Dockerfiles alternativos.
- No hacer commits, push, merge, checkout, switch, stash ni limpieza de worktrees.

PLAN_LISTO
