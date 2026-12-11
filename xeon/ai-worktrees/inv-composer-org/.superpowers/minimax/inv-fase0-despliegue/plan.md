# Plan — inv-fase0-despliegue: Fase 0 del primer despliegue de inventario-graneros

Rama `bugfix/dev-68-fase0-despliegue` (desde `origin/develop` `a8f70a1`), worktree
`~/ai-worktrees/inv-fase0-despliegue`. Origen: `~/Dev/reports/muni/inventario-graneros-primer-despliegue-plan.md`,
sección 5 (H1–H9), más el cambio de alcance de César del 1-dic: **el sistema se publica en internet, sin VPN**, en
`inventario.municipalidadgraneros.cl`, con el modelo de seguridad-graneros.

Sistemas de referencia (solo lectura, con `git -C <repo> show origin/main:<ruta>`; nunca copiar nombres de esos
sistemas a este repo):

- despliegue en isla rootless: `~/Dev/muni/dispositivos-graneros`, `.github/workflows/desplegar.yml` (job `desplegar`,
  líneas 179-763) y `docker-compose.prod.yml`;
- exposición pública: `~/Dev/muni/seguridad-graneros`.

## Reglas para el constructor (obligatorias, valen para todas las tareas)

1. **Prohibido** exportar, definir o modificar cualquier variable `CARGA_MAX_*` o `CARGA_*`, y prohibido editar
   `~/bin/carga-segura`. Todo lo pesado (suite en contenedor, PHPStan, builds) va por `~/bin/carga-segura <nombre> -- <comando>`
   tal como está escrito en cada comando de verificación, un trabajo a la vez.
2. **Prohibido** tocar `.githooks/` y cualquier archivo `.env` real (`.env`, `.env.host`, `.env.testing`…): ni leerlos, ni
   crearlos, ni editarlos. `.env.example` solo se toca si una tarea lo dice de forma expresa.
3. **Prohibido** saltarse hooks: nada de `--no-verify`, `-n`, `core.hooksPath`, `HUSKY=0`, `SKIP=…` ni commits con
   `-c` que desactiven verificaciones. Si un hook rechaza el commit, se corrige la causa.
4. **Prohibido** tocar la skill del arquitecto (`~/.claude/skills/**`), `~/.local/state/minimax-arquitecto/**`,
   el plan y las revisiones.
5. Sin `Co-Authored-By` ni ninguna atribución a una IA en commits. Mensajes en español, Conventional Commits, un
   commit por tarea con `git commit --only -- <rutas>`.
6. Nunca una credencial, token o clave real en código, tests o commits. Los valores de prueba son sintéticos y
   evidentes (`clave-sintetica-123`).
7. No tocar el VPS, ni variables o secretos de GitHub, ni hacer `git push`, ni abrir PR.
8. Los comandos de verificación se registran con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-fase0-despliegue <N> [--rojo] '<comando>'`
   **con el comando literal de este plan, sin cambiarle una letra**. En las tareas 1, 2, 3, 4, 5, 8 y 9 el rojo se
   registra ANTES de escribir el código, con `--rojo` y el mismo comando (el primero de la tarea si hay dos). En las
   tareas 6 y 7 buena parte de los tests son candado de algo que ya existe: ahí el rojo es opcional y el verde es
   obligatorio.
9. Los tests de este plan se escriben **tal cual**. No se renombran, no se les quita ni se les debilita una aserción,
   no se marcan `skip`/`todo`. Si un test del plan resulta imposible de cumplir, se escribe `bloqueo.md` con el motivo
   exacto en vez de adaptarlo.
10. Después de cada tarea: `vendor/bin/pint --dirty` (sin `--test`) sobre lo tocado.
11. Los tests que ejecutan guiones bash del workflow corren **en el host** (`php vendor/bin/pest …`): la imagen de
    pruebas no trae bash y ahí se omitirían. Los que usan base de datos corren con `tools/dev/test-aislado.sh fase0 …`.
    Los avisos «file_get_contents(.env): Failed to open stream» del host son esperados (no hay `.env` en el worktree y
    no se crea).

## Estado de la construcción (ampliación del 1-dic, tras la auditoría de seguridad)

Las **tareas 1 a 9 ya están implementadas y commiteadas** en esta rama (`20dc973` … `18f2007`). **No se rehacen ni se
tocan** salvo donde las tareas 10 y 11 lo piden de forma expresa. En esta pasada se construyen **solo las tareas 10 y
11**, cada una con su commit.

Regla adicional de verificación: **una verificación a la vez**. Se espera a que cada `verificar.sh` termine (su marca
`### VERIFICAR fin`) antes de lanzar la siguiente; nunca en paralelo ni en segundo plano: las marcas intercaladas
invalidan toda la evidencia. El constructor registra solo los comandos de las tareas 10 y 11; la re-verificación de
las tareas 1 a 9 y la verificación final las corre el arquitecto.

## Diagnóstico

Las rutas son de este worktree. Render usado para confirmar: `docker compose -f docker-compose.yml -f
docker-compose.prod.yml config --format json` con valores ficticios (1-dic).

| # | Hueco | archivo:línea | Confirmado |
|---|---|---|---|
| H1 | El job `desplegar` no entra a ghcr ni tiene `packages: read`; el repo es privado, la imagen también: `$COMPOSE pull` falla con «denied» | `.github/workflows/desplegar.yml:44-45` (permisos del workflow: solo `contents: read`), `:184-205` (job sin `permissions` ni login), `:342` (`$COMPOSE pull`) | lectura |
| H2 | `worker` de producción sin `entrypoint`: hereda el de desarrollo de la imagen | `docker-compose.prod.yml:47-64`; `Dockerfile:271` | render: `services.worker.entrypoint = null` |
| H3 | No hay paso que materialice los secretos ni genere el ACL de Redis | `.github/workflows/desplegar.yml:207-239` | lectura |
| H4 | El workflow solo exige `.env.host` y el compose monta `./.env` | `.github/workflows/desplegar.yml:227,239` frente a `docker-compose.prod.yml:31,53,88`; `README-despliegue.md:93-100` solo crea `.env.host` | lectura |
| H5 | El servicio `ocr` no tiene imagen, solo `build:`; el job `construir` solo publica la app | `docker-compose.yml:256-260`; `.github/workflows/desplegar.yml:112-154` | render: `services.ocr.image = null`, `build.context = servicios/ocr` |
| H6 | `environment` de app/worker/reverb se fusiona con el de desarrollo | `docker-compose.prod.yml:33-45,55-64,90-96` sobre `docker-compose.yml:35-52,84-101,136-153` | render: `worker.APP_URL = http://localhost:8021`, `DB_DATABASE = DB_USERNAME = sistema` fijos |
| H7 | La base de producción hereda el montaje de `docker/mariadb-init` (crea las bases de pruebas) | `docker-compose.yml:197`; `docker-compose.prod.yml:98-103` | render: `db.volumes` trae `/docker-entrypoint-initdb.d` |
| H8 | El respaldo previo usa `backup:run --only-db --force` y esa opción no existe | `.github/workflows/desplegar.yml:335`; `vendor/spatie/laravel-backup/src/Commands/BackupCommand.php:19-31` (spatie/laravel-backup 10.5.0: la firma solo trae `--filename`, `--filename-suffix`, `--only-db`, `--db-name`, `--only-files`, `--only-to-disk`, `--exclude`, `--destination-path`, `--disable-notifications`, `--timeout`, `--tries`, `--config`) | lectura del vendor instalado |
| H9 | `env:provision` siembra siempre la estructura municipal (mapeo recinto→dirección) y `DatabaseSeeder` también | `app/Console/Commands/ProvisionEnvironment.php:50-51`; `database/seeders/DatabaseSeeder.php:14`; `README-despliegue.md:149-152` (`migrate --seed`) | lectura |
| H14 | MariaDB y Redis no publican puertos en producción, pero ningún test lo cobra sobre el compose resuelto | `docker-compose.prod.yml:100` (`ports: !override []`), `docker-compose.yml:201-250` (redis sin `ports`) | render: solo `app` publica, en `127.0.0.1:8000` |

Alcance público (numeración del cambio de alcance del 1-dic; **no** es la H10–H23 del informe de origen). Primero se
verificó qué trae ya el repo; solo se planifica el hueco real:

| # | Ya existe (no se toca) | Hueco real | archivo:línea |
|---|---|---|---|
| H10 | Un solo middleware `mfa` sin exención por rol en `/admin`, `/consola`, `/terreno` y `/api/v1`; `MFA_ENABLED` encendido por omisión y exigido por el arranque; `exentas = []` | Telegram y WhatsApp siguen en la lista de métodos del paquete (un super_admin podría encenderlos); no hay test que recorra los seis roles por superficie ni barrido de rutas de consola y terreno | `app/Providers/Filament/AdminPanelProvider.php:282-292`, `routes/consola.php:160-172`, `routes/terreno.php:222`, `routes/api.php:113`, `config/muni-mfa.php:23,133,182`; hueco: `vendor/muni-graneros/laravel-muni-mfa/config/muni-mfa.php:41`, `tests/Feature/MfaDoceSeisConfiguracionTest.php:21-29` |
| H11 | Topes en ingreso, desafío, recuperación, API y telemetría, con sus tests (detalle en la tarea 7) | El interruptor `SEGURIDAD_LIMITAR_INTENTOS=false` apaga los topes en producción sin que el arranque lo impida | `config/seguridad.php:27-30`, `app/Support/Seguridad/ArranqueDeProduccion.php:58-65` |
| H12 | Cabeceras de endurecimiento con HSTS, CSP con nonce en sitio, consola y terreno; cookie `Secure` y `__Host-` exigidas en producción; `SESSION_SECURE_COOKIE` y `TRUSTED_PROXIES` en `.env.example:95,61` | El arranque no revisa `http_only` ni `same_site`; no hay test de config que los cobre | `config/session.php:200,217`, `app/Support/Seguridad/ArranqueDeProduccion.php:144-167` |
| H13 | `/terreno` y la API solo con sesión + segundo factor; telemetría con token POR EQUIPO, tope por IP y por token (429), validación estricta; tests de 401 y 429 | El cuerpo demasiado grande responde 422, no 413 | `app/Http/Middleware/AutenticarTokenTelemetria.php:89-95`, `tests/Feature/Inventario/Telemetria/TokenDeTelemetriaTest.php:110-119` |
| H15 | — | No hay plantilla de Caddy pública ni está documentada; el README es el del scaffold | `README-despliegue.md:30-57,91-160`. El bloque real del sistema de seguridad vive en el `/etc/caddy/Caddyfile` del servidor, fuera de su repositorio (`docs/DESPLIEGUE.md:143,687-710` de seguridad-graneros solo lo describe: `reverse_proxy` a la loopback con `lb_try_duration`); la plantilla sigue esa forma |

Decisiones ya tomadas que este plan respeta:

- **H9 (César):** el mapeo recinto→dirección se carga después, con el dato validado por la DAF. El aprovisionamiento
  no lo siembra; queda disponible a pedido.
- **H1:** se resuelve como en dispositivos-graneros: `permissions: packages: read` en el job, `DOCKER_CONFIG` propio
  por corrida, `docker login` por stdin con el testigo en `env:` y `docker logout` al final.
- **H8:** `mariadb-dump` contra el contenedor por su nombre fijo, como la referencia.

Candados existentes que leen estos archivos y deben seguir en verde (se adaptan solo donde este plan lo dice):
`tests/Feature/WorkflowDeDespliegueTest.php` (usa `steps[0]` en `:91,105` y prohíbe la palabra «graneros» en `:56`),
`tests/Feature/DespliegueVuelveAtrasTest.php` (ejecuta el paso «Desplegar y verificar» con comandos falsos),
`tests/Feature/HigieneDeDespliegueTest.php:240-277`, `tests/Feature/HigieneDeWorkflowsTest.php`,
`tests/Unit/OctaneServerConfigTest.php`, `tests/Unit/MemLimitProduccionTest.php`,
`tests/Feature/ReverbEnProduccionSinRootTest.php`, `tests/Feature/PuertosDeProduccionTest.php`,
`tests/Feature/EspacioDeNombresDockerTest.php`, `tests/Unit/ImagenesFijadasTest.php`, `tests/Unit/RedisConAclTest.php`,
`tests/Feature/ComposerEnElBuildTest.php`, `tests/Feature/GeneradorRenombraIdentidadDockerTest.php`,
`tests/Feature/DiscoDeEvidenciaPrivadoTest.php:80-85`, `tests/Feature/Inventario/EstructuraMunicipalTest.php:99-107`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son arreglos de causa en archivos de configuración (compose,
  workflow), un guion de shell y una opción de un comando: no hay tres casos concretos ni un acoplamiento probado que
  justifiquen introducir un patrón, y hacerlo sería patternitis.

## Tarea 1 — Compose de producción sin herencia del de desarrollo (H2, H5, H6, H7, H14)

**Archivos:** `docker-compose.prod.yml` (único archivo de código), `tests/scripts/compose-produccion.bats` (nuevo),
`tests/Feature/ComposeDeProduccionSinHerenciaTest.php` (nuevo). `docker-compose.yml` **no se toca**.

**Cambios exactos en `docker-compose.prod.yml`:**

- `app`: agregar `build: !reset null`; `environment: !override` con EXACTAMENTE estas entradas (los comentarios que
  hoy explican XDG y OCTANE_SERVER se conservan):

  ```yaml
      environment: !override
        - APP_ENV=production
        - APP_DEBUG=false
        - APP_URL=${APP_URL:?APP_URL sin definir en .env}
        - HOME=/tmp
        - XDG_DATA_HOME=/data
        - XDG_CONFIG_HOME=/config
        - OCTANE_WORKERS=${OCTANE_WORKERS:-2}
        - DB_CONNECTION=mariadb
        - DB_HOST=db
        - DB_PORT=3306
        - DB_DATABASE=${DB_DATABASE:?DB_DATABASE sin definir en .env}
        - DB_USERNAME=${DB_USERNAME:?DB_USERNAME sin definir en .env}
        - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD sin definir en .env}
        - REDIS_HOST=redis
        - REDIS_PASSWORD=${REDIS_PASSWORD:?REDIS_PASSWORD sin definir en .env}
        - REDIS_USERNAME=app
        - OCTANE_SERVER=frankenphp
  ```

- `worker`: agregar `build: !reset null` y `entrypoint: ["/app/docker/docker-entrypoint.prod.sh"]` (con un comentario
  que diga por qué: sin él hereda el entrypoint de desarrollo de la imagen, que busca `/app/.env`, no lo encuentra y
  entra en bucle con `key:generate`; el de producción recibe el `command:` del base —supervisord— y lo ejecuta como
  `www-data`). `environment: !override` con la misma lista que `app` **menos** `OCTANE_WORKERS`.
- `reverb`: agregar `build: !reset null`; `environment: !override` con la misma lista que `app` **menos**
  `OCTANE_WORKERS` y `OCTANE_SERVER`. Su `entrypoint`, `user` y `command` no cambian.
- `db`: `volumes: !override` con una sola entrada `mariadb_inventario-graneros_data:/var/lib/mysql` (comentario: el
  base monta además `docker/mariadb-init`, que crea las bases de pruebas y les da permisos; MariaDB solo lo ejecuta
  con el volumen vacío, así que hay que quitarlo antes del primer arranque). `environment` pasa a:

  ```yaml
      environment:
        MARIADB_DATABASE: ${DB_DATABASE:?DB_DATABASE sin definir en .env}
        MARIADB_USER: ${DB_USERNAME:?DB_USERNAME sin definir en .env}
        MARIADB_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD sin definir en .env}
        MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?DB_ROOT_PASSWORD sin definir en .env}
  ```

  `ports: !override []` se conserva. **No** se agrega healthcheck a `db` (lo trae la PR #10, abierta).
- `ocr` (servicio nuevo en el override):

  ```yaml
    ocr:
      # En producción no se construye nada en el servidor: la imagen la publica
      # el job `construir` de desplegar.yml junto a la de la app.
      image: ${OCR_IMAGE:?OCR_IMAGE sin definir}
      pull_policy: always
      build: !reset null
  ```

- El puerto de `app` sigue siendo `127.0.0.1:8000:8000` y ningún otro servicio gana `ports`.
- En la cabecera del archivo, un comentario breve con la forma de uso
  (`docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml …`) y la advertencia de que
  `environment`, `volumes` y `build` se fusionan con el base salvo `!override`/`!reset`.

**Test 1 (nuevo, completo): `tests/scripts/compose-produccion.bats`**

```bash
#!/usr/bin/env bats
# El compose de PRODUCCIÓN tal como lo resuelve Docker Compose de verdad
# (`docker compose -f docker-compose.yml -f docker-compose.prod.yml config`),
# con valores ficticios. Los candados de Pest fusionan los YAML a mano porque
# dentro del contenedor de pruebas no hay docker; este archivo corre en el host
# y comprueba el resultado real de la fusión: lo que hereda del compose de
# desarrollo es justo lo que una lectura del override solo no muestra.
#
# Uso: bats tests/scripts/compose-produccion.bats   (necesita docker compose y jq)

setup() {
    RAIZ="${RAIZ_COMPOSE:-$(cd "$BATS_TEST_DIRNAME/../.." && pwd)}"
}

# Resuelve el compose con un entorno limpio. Los argumentos extra son
# asignaciones VAR=valor que pisan las de abajo (VAR= la deja vacía).
render() {
    env -i PATH="$PATH" HOME="$HOME" \
        APP_IMAGE=ghcr.io/ejemplo/sistema:abc \
        OCR_IMAGE=ghcr.io/ejemplo/sistema-ocr:abc \
        APP_URL=https://inventario.example.test \
        DB_DATABASE=base_prod \
        DB_USERNAME=usuario_prod \
        DB_PASSWORD=clave-db \
        DB_ROOT_PASSWORD=clave-root \
        REDIS_PASSWORD=clave-redis \
        REDIS_ACL_FILE=/tmp/no-existe.acl \
        "$@" \
        docker compose --project-directory "$RAIZ" --env-file /dev/null \
        -f "$RAIZ/docker-compose.yml" -f "$RAIZ/docker-compose.prod.yml" \
        config --format json
}

q() {
    render 2>/dev/null | jq -r "$1"
}

@test "el compose de producción se resuelve sin errores" {
    run render
    [ "$status" -eq 0 ]
}

@test "H2: app y worker arrancan con el entrypoint de producción, no con el de la imagen" {
    [ "$(q '.services.app.entrypoint | join(" ")')" = "/app/docker/docker-entrypoint.prod.sh" ]
    [ "$(q '.services.worker.entrypoint | join(" ")')" = "/app/docker/docker-entrypoint.prod.sh" ]
    [ "$(q '.services.reverb.entrypoint | join(" ")')" = "/app/docker/docker-entrypoint-reverb.sh" ]
}

@test "H6: app, worker y reverb toman la URL y la base del entorno de producción" {
    for servicio in app worker reverb; do
        [ "$(q ".services.${servicio}.environment.APP_URL")" = "https://inventario.example.test" ]
        [ "$(q ".services.${servicio}.environment.APP_ENV")" = "production" ]
        [ "$(q ".services.${servicio}.environment.APP_DEBUG")" = "false" ]
        [ "$(q ".services.${servicio}.environment.DB_DATABASE")" = "base_prod" ]
        [ "$(q ".services.${servicio}.environment.DB_USERNAME")" = "usuario_prod" ]
        [ "$(q ".services.${servicio}.environment.DB_PASSWORD")" = "clave-db" ]
        [ "$(q ".services.${servicio}.environment.DB_HOST")" = "db" ]
        [ "$(q ".services.${servicio}.environment.REDIS_HOST")" = "redis" ]
        [ "$(q ".services.${servicio}.environment.REDIS_USERNAME")" = "app" ]
        [ "$(q ".services.${servicio}.environment.REDIS_PASSWORD")" = "clave-redis" ]
    done
    [ "$(q '.services.app.environment.OCTANE_SERVER')" = "frankenphp" ]
    [ "$(q '.services.worker.environment.OCTANE_SERVER')" = "frankenphp" ]
    [ "$(q '.services.app.environment.OCTANE_WORKERS')" = "2" ]
}

@test "H6: ningún servicio conserva un valor del compose de desarrollo" {
    sobrantes="$(q '[.services[] | (.environment // {}) | to_entries[] | (.value // "" | tostring) | select(test("sistema_pass|root_pass|localhost:8021|/tmp/caddy|/tmp/composer"))] | length')"
    [ "$sobrantes" = "0" ]
}

@test "H7: la base de producción monta solo sus datos, sin los scripts que crean las bases de pruebas" {
    [ "$(q '[.services.db.volumes[].target] | join(",")')" = "/var/lib/mysql" ]
    [ "$(q '.services.db.volumes[0].source')" = "mariadb_inventario-graneros_data" ]
    [ "$(q '.services.db.environment.MARIADB_DATABASE')" = "base_prod" ]
    [ "$(q '.services.db.environment.MARIADB_USER')" = "usuario_prod" ]
    [ "$(q '.services.db.environment.MARIADB_PASSWORD')" = "clave-db" ]
    [ "$(q '.services.db.environment.MARIADB_ROOT_PASSWORD')" = "clave-root" ]
}

@test "H5: en producción nada se construye en el servidor; el OCR viene del registro" {
    [ "$(q '[.services[] | select(.build != null)] | length')" = "0" ]
    [ "$(q '.services.ocr.image')" = "ghcr.io/ejemplo/sistema-ocr:abc" ]
    [ "$(q '.services.ocr.pull_policy')" = "always" ]
    [ "$(q '.services.app.image')" = "ghcr.io/ejemplo/sistema:abc" ]
}

@test "sin una variable obligatoria el compose falla y dice cuál falta" {
    for variable in APP_IMAGE OCR_IMAGE APP_URL DB_DATABASE DB_USERNAME DB_PASSWORD DB_ROOT_PASSWORD REDIS_PASSWORD REDIS_ACL_FILE; do
        run render "${variable}="
        [ "$status" -ne 0 ]
        [[ "$output" == *"${variable}"* ]]
    done
}

@test "H14: MariaDB, Redis, Reverb, el worker y el OCR no publican ningún puerto" {
    [ "$(q '[.services | to_entries[] | select(.key != "app") | select(((.value.ports // []) | length) > 0) | .key] | join(",")')" = "" ]
}

@test "H14: la app publica un solo puerto y solo en la loopback, para el Caddy del servidor" {
    [ "$(q '.services.app.ports | length')" = "1" ]
    [ "$(q '.services.app.ports[0].host_ip')" = "127.0.0.1" ]
    [ "$(q '.services.app.ports[0].target')" = "8000" ]
}
```

(Hoy: los casos 2 a 7 fallan; 1, 8 y 9 pasan. Los dos de H14 son candado: el hueco era que nada lo cobraba.)

**Test 2 (nuevo, completo): `tests/Feature/ComposeDeProduccionSinHerenciaTest.php`** — el mismo contrato leído del
YAML, para que lo cobre el CI (que no corre bats):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

/**
 * El override de producción no puede heredar del compose de desarrollo lo que
 * Compose FUSIONA en silencio: `environment`, `volumes` y `build` se mezclan con
 * los del base salvo que lleven `!override` / `!reset`, y `entrypoint` se hereda
 * de la imagen si no se declara. Así llegaron a producción (en el papel) un
 * worker con el entrypoint de desarrollo, APP_URL=http://localhost:8021, las
 * bases de pruebas dentro de MariaDB y un OCR que se construía en el servidor.
 *
 * El resultado real de la fusión lo comprueba tests/scripts/compose-produccion.bats
 * con `docker compose config`; acá se cobra lo mismo sobre el YAML porque el CI
 * no tiene docker dentro del contenedor de pruebas.
 *
 * @return array<string, mixed>
 */
function servicioDelOverrideDeProduccion(string $servicio): array
{
    $compose = Yaml::parseFile(base_path('docker-compose.prod.yml'), Yaml::PARSE_CUSTOM_TAGS);

    return (array) ($compose['services'][$servicio] ?? []);
}

it('el entorno del servicio reemplaza al de desarrollo en vez de fusionarse', function (string $servicio) {
    $entorno = servicioDelOverrideDeProduccion($servicio)['environment'] ?? null;

    expect($entorno)->toBeInstanceOf(TaggedValue::class);
    expect($entorno->getTag())->toBe('override');

    /** @var list<string> $valores */
    $valores = $entorno->getValue();

    expect($valores)->toContain('APP_ENV=production')
        ->and($valores)->toContain('APP_DEBUG=false')
        ->and($valores)->toContain('DB_CONNECTION=mariadb')
        ->and($valores)->toContain('DB_HOST=db')
        ->and($valores)->toContain('DB_PORT=3306')
        ->and($valores)->toContain('REDIS_HOST=redis')
        ->and($valores)->toContain('REDIS_USERNAME=app');

    foreach (['APP_URL', 'DB_DATABASE', 'DB_USERNAME', 'DB_PASSWORD', 'REDIS_PASSWORD'] as $variable) {
        $definida = array_filter(
            $valores,
            fn (string $linea): bool => str_starts_with($linea, $variable.'=${'.$variable.':?'),
        );

        expect($definida)->toHaveCount(1, "{$servicio}: {$variable} debe venir del .env y ser obligatoria");
    }

    foreach ($valores as $linea) {
        expect((bool) preg_match('/sistema_pass|localhost:8021|\/tmp\/caddy/', $linea))
            ->toBeFalse("{$servicio} conserva un valor de desarrollo: {$linea}");
    }
})->with(['app', 'worker', 'reverb']);

it('el worker arranca con el entrypoint de producción', function () {
    expect(servicioDelOverrideDeProduccion('worker')['entrypoint'] ?? null)
        ->toBe(['/app/docker/docker-entrypoint.prod.sh']);
});

it('la base de producción no monta los scripts que crean las bases de pruebas', function () {
    $db = servicioDelOverrideDeProduccion('db');
    $volumenes = $db['volumes'] ?? null;

    expect($volumenes)->toBeInstanceOf(TaggedValue::class);
    expect($volumenes->getTag())->toBe('override');
    expect($volumenes->getValue())->toBe(['mariadb_inventario-graneros_data:/var/lib/mysql']);
});

it('la base y sus credenciales salen del .env, las cuatro obligatorias', function () {
    $entorno = (array) (servicioDelOverrideDeProduccion('db')['environment'] ?? []);

    expect((string) ($entorno['MARIADB_DATABASE'] ?? ''))->toStartWith('${DB_DATABASE:?')
        ->and((string) ($entorno['MARIADB_USER'] ?? ''))->toStartWith('${DB_USERNAME:?')
        ->and((string) ($entorno['MARIADB_PASSWORD'] ?? ''))->toStartWith('${DB_PASSWORD:?')
        ->and((string) ($entorno['MARIADB_ROOT_PASSWORD'] ?? ''))->toStartWith('${DB_ROOT_PASSWORD:?');
});

it('ningún servicio se construye en el servidor', function (string $servicio) {
    $build = servicioDelOverrideDeProduccion($servicio)['build'] ?? null;

    expect($build)->toBeInstanceOf(TaggedValue::class);
    expect($build->getTag())->toBe('reset');
})->with(['app', 'worker', 'reverb', 'ocr']);

it('el OCR viene del registro, con una imagen obligatoria', function () {
    $ocr = servicioDelOverrideDeProduccion('ocr');

    expect((string) ($ocr['image'] ?? ''))->toStartWith('${OCR_IMAGE:?')
        ->and($ocr['pull_policy'] ?? null)->toBe('always');
});

it('fuera de la app, ningún servicio del override publica puertos', function () {
    $compose = Yaml::parseFile(base_path('docker-compose.prod.yml'), Yaml::PARSE_CUSTOM_TAGS);

    foreach ($compose['services'] as $nombre => $servicio) {
        if ($nombre === 'app') {
            continue;
        }

        $puertos = $servicio['ports'] ?? null;
        $puertos = $puertos instanceof TaggedValue ? $puertos->getValue() : $puertos;

        expect($puertos ?? [])->toBe([], "{$nombre} publica puertos en producción");
    }
});
```

**Verificación (literal):**

```
bats tests/scripts/compose-produccion.bats
```

Salida esperada: `1..9` y nueve líneas `ok`, código 0.

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/ComposeDeProduccionSinHerenciaTest.php tests/Unit/OctaneServerConfigTest.php tests/Unit/MemLimitProduccionTest.php tests/Feature/ReverbEnProduccionSinRootTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Unit/ImagenesFijadasTest.php tests/Unit/RedisConAclTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php --colors=never
```

Salida esperada: ningún `FAIL`, código 0.

**Criterios de aceptación:** los dos comandos en verde; `docker-compose.yml` sin cambios; ningún candado existente
debilitado.

## Tarea 2 — El despliegue entra a ghcr y publica la imagen del OCR (H1, H5)

**Archivos:** `.github/workflows/desplegar.yml`, `tests/Feature/WorkflowDeDespliegueTest.php` (adaptación acotada),
`tests/Feature/DespliegueEntraAlRegistroTest.php` (nuevo).

**Cambios exactos en `.github/workflows/desplegar.yml`:**

Job `construir`:

- `timeout-minutes: 30` (construye dos imágenes).
- ANTES del paso «Publicar la imagen», un paso `name: Construir la imagen del OCR` con la MISMA acción y el mismo
  commit clavado que «Construir la imagen» (`docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0`):

  ```yaml
        - name: Construir la imagen del OCR
          uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
          with:
            context: ./servicios/ocr
            target: final
            push: false
            load: true
            tags: ${{ env.IMAGEN }}-ocr:${{ env.SHA }}
            labels: org.opencontainers.image.source=https://github.com/${{ github.repository }}
            cache-from: type=gha,scope=ocr
            cache-to: type=gha,mode=max,scope=ocr
  ```

  Va antes de publicar para que un OCR que no construye no deje publicada una imagen de la app sin su pareja.
- DESPUÉS de «Publicar la imagen», un paso:

  ```yaml
        - name: Publicar la imagen del OCR
          env:
            ETIQUETA: ${{ env.IMAGEN }}-ocr:${{ env.SHA }}
          run: docker push "$ETIQUETA"
  ```

Job `desplegar`:

- `permissions:` del job con una sola entrada `packages: read` (comentario: menor privilegio; el único uso del
  `GITHUB_TOKEN` es bajar las imágenes; el `git fetch` usa la llave de solo lectura del checkout del servidor).
- Primeros dos pasos del job (antes de cualquier otro), copiados de la referencia:

  ```yaml
        - name: Aislar la sesión de Docker de este job
          run: echo "DOCKER_CONFIG=$RUNNER_TEMP/docker-$GITHUB_RUN_ID" >> "$GITHUB_ENV"

        - name: Entrar al registro de GitHub
          env:
            TOKEN: ${{ secrets.GITHUB_TOKEN }}
            USUARIO: ${{ github.actor }}
          run: |
            mkdir -p "$DOCKER_CONFIG"
            printf '%s' "$TOKEN" | docker login ghcr.io -u "$USUARIO" --password-stdin
  ```

  con los comentarios de la referencia (por qué un `DOCKER_CONFIG` por job; por qué el testigo va por `env:` y no
  interpolado en el guion).
- Último paso del job:

  ```yaml
        - name: Cerrar la sesión del registro
          if: always()
          run: docker logout ghcr.io || true
  ```

- En el guion de «Desplegar y verificar»: inmediatamente después de `export APP_IMAGE="${IMAGEN}:${SHA}"`, la línea
  `export OCR_IMAGE="${IMAGEN}-ocr:${SHA}"`; y en `volver_atras`, inmediatamente después de
  `export APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"`, la línea `export OCR_IMAGE="${IMAGEN}-ocr:${SHA_ANTERIOR}"`.
- Corregir el comentario de la cabecera `:14-16`: la rama por defecto de este repositorio es `develop`, así que bajo
  `workflow_run` rige la versión de este archivo que está en `develop`.

**Adaptación de `tests/Feature/WorkflowDeDespliegueTest.php`** (solo esto; el resto del archivo no se toca):

- Agregar al archivo esta función y usarla en lugar de `$yaml['jobs']['desplegar']['steps'][0]` en las líneas `:91`
  y `:105` (el paso deja de ser el primero):

  ```php
  /**
   * El paso del job `desplegar` con ese nombre: el job tiene varios pasos y el
   * orden puede cambiar; el nombre no.
   *
   * @param  array<string, mixed>  $yaml
   * @return array<string, mixed>
   */
  function pasoDelJobDesplegar(array $yaml, string $nombre): array
  {
      foreach ($yaml['jobs']['desplegar']['steps'] as $paso) {
          if (($paso['name'] ?? '') === $nombre) {
              return $paso;
          }
      }

      throw new RuntimeException("El job desplegar no tiene el paso «{$nombre}»");
  }
  ```

  `:91` queda `$script = (string) pasoDelJobDesplegar($yaml, 'Desplegar y verificar')['run'];` y `:105` queda
  `->and(pasoDelJobDesplegar($yaml, 'Desplegar y verificar')['env'])->toHaveKey('APLICAR_MIGRACIONES');`.
- El test «no queda ningún nombre del sistema del que se copió» (`:51-59`) venía del scaffold genérico y prohibía
  «graneros» y «municipal»; este repositorio ES un sistema de Graneros y su workflow nombra su propio contenedor y el
  repositorio de secretos. La intención (que no quede un nombre AJENO) se conserva con esta lista, que reemplaza a la
  de `:56`:

  ```php
      foreach (['paginaweb', 'dispositivos', 'seguridad-graneros', 'atencion', 'inclusion', 'rrhh', 'ferias', 'tu-sistema', 'tu-organizacion'] as $resto) {
  ```

  y el comentario de `:52-53` pasa a decir que el workflow se adaptó copiando de otro sistema municipal y que un
  nombre ajeno acá despliega o respalda el sistema equivocado.

**Test (nuevo, completo): `tests/Feature/DespliegueEntraAlRegistroTest.php`**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El repositorio es privado y sus imágenes en ghcr también. El job que instala
 * en el servidor tiene que entrar al registro con su propio testigo, de solo
 * lectura, y salir al terminar; y todo lo que el compose de producción levanta
 * tiene que existir en el registro: en el servidor no se construye nada.
 *
 * @return array<string, mixed>
 */
function flujoDeDespliegue(): array
{
    return Yaml::parseFile(base_path('.github/workflows/desplegar.yml'));
}

/**
 * @return list<string>
 */
function nombresDeLosPasos(string $job): array
{
    return array_map(
        static fn (array $paso): string => (string) ($paso['name'] ?? ''),
        flujoDeDespliegue()['jobs'][$job]['steps'],
    );
}

/**
 * @return array<string, mixed>
 */
function pasoDelFlujo(string $job, string $nombre): array
{
    foreach (flujoDeDespliegue()['jobs'][$job]['steps'] as $paso) {
        if (($paso['name'] ?? '') === $nombre) {
            return $paso;
        }
    }

    throw new RuntimeException("El job {$job} no tiene el paso «{$nombre}»");
}

it('el job que instala solo puede leer paquetes', function () {
    expect(flujoDeDespliegue()['jobs']['desplegar']['permissions'] ?? null)->toBe(['packages' => 'read']);
});

it('entra al registro antes de desplegar y sale siempre al terminar', function () {
    $pasos = nombresDeLosPasos('desplegar');

    $aislar = array_search('Aislar la sesión de Docker de este job', $pasos, true);
    $entrar = array_search('Entrar al registro de GitHub', $pasos, true);
    $desplegar = array_search('Desplegar y verificar', $pasos, true);
    $salir = array_search('Cerrar la sesión del registro', $pasos, true);

    expect($aislar)->toBe(0)
        ->and($entrar)->toBe(1)
        ->and($desplegar)->toBeGreaterThan($entrar)
        ->and($salir)->toBe(count($pasos) - 1);

    $cierre = pasoDelFlujo('desplegar', 'Cerrar la sesión del registro');

    expect($cierre['if'] ?? null)->toBe('always()')
        ->and((string) $cierre['run'])->toContain('docker logout ghcr.io');
});

it('cada corrida usa su propia sesión de Docker', function () {
    $guion = (string) pasoDelFlujo('desplegar', 'Aislar la sesión de Docker de este job')['run'];

    expect($guion)->toContain('DOCKER_CONFIG=$RUNNER_TEMP/docker-$GITHUB_RUN_ID')
        ->and($guion)->toContain('>> "$GITHUB_ENV"');
});

it('el testigo entra por la entrada estándar y nunca interpolado en el guion', function () {
    $paso = pasoDelFlujo('desplegar', 'Entrar al registro de GitHub');
    $guion = (string) $paso['run'];

    expect($paso['env']['TOKEN'] ?? null)->toBe('${{ secrets.GITHUB_TOKEN }}')
        ->and($guion)->toContain('docker login ghcr.io')
        ->and($guion)->toContain('--password-stdin')
        ->and(str_contains($guion, '${{'))->toBeFalse('el guion interpola una expresión de Actions');
});

it('la imagen del OCR se construye antes de publicar nada y se publica con el mismo SHA', function () {
    $pasos = nombresDeLosPasos('construir');

    $construirOcr = array_search('Construir la imagen del OCR', $pasos, true);
    $publicarApp = array_search('Publicar la imagen', $pasos, true);
    $publicarOcr = array_search('Publicar la imagen del OCR', $pasos, true);

    expect($construirOcr)->not->toBeFalse()
        ->and($publicarApp)->not->toBeFalse()
        ->and($publicarOcr)->not->toBeFalse()
        ->and($construirOcr)->toBeLessThan($publicarApp)
        ->and($publicarOcr)->toBeGreaterThan($publicarApp);

    $construccion = pasoDelFlujo('construir', 'Construir la imagen del OCR');

    expect((string) $construccion['uses'])->toMatch('/^docker\/build-push-action@[0-9a-f]{40}$/')
        ->and($construccion['with']['context'] ?? null)->toBe('./servicios/ocr')
        ->and($construccion['with']['target'] ?? null)->toBe('final')
        ->and($construccion['with']['push'] ?? null)->toBeFalse()
        ->and($construccion['with']['load'] ?? null)->toBeTrue()
        ->and((string) ($construccion['with']['tags'] ?? ''))->toBe('${{ env.IMAGEN }}-ocr:${{ env.SHA }}');

    $publicacion = pasoDelFlujo('construir', 'Publicar la imagen del OCR');

    expect($publicacion['env']['ETIQUETA'] ?? null)->toBe('${{ env.IMAGEN }}-ocr:${{ env.SHA }}')
        ->and((string) $publicacion['run'])->toContain('docker push "$ETIQUETA"');
});

it('el despliegue le dice al compose qué imagen del OCR bajar, también al volver atrás', function () {
    $guion = (string) pasoDelFlujo('desplegar', 'Desplegar y verificar')['run'];

    expect($guion)->toContain('export OCR_IMAGE="${IMAGEN}-ocr:${SHA}"')
        ->and($guion)->toContain('export OCR_IMAGE="${IMAGEN}-ocr:${SHA_ANTERIOR}"');

    // Compose interpola el archivo COMPLETO en cualquier subcomando: las dos
    // imágenes tienen que estar exportadas antes de la primera llamada.
    $primerUso = strpos($guion, "\n".'$COMPOSE ');
    $primerUsoSangrado = strpos($guion, ' $COMPOSE ');

    expect(strpos($guion, 'export OCR_IMAGE="${IMAGEN}-ocr:${SHA}"'))
        ->toBeLessThan(min(array_filter([$primerUso, $primerUsoSangrado], 'is_int')));
});
```

**Verificación (literal):**

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/ComposerEnElBuildTest.php --colors=never
```

Salida esperada: ningún `FAIL`, código 0.

**Criterios de aceptación:** comando en verde; el workflow sigue siendo YAML válido; las acciones siguen clavadas a
un commit; ningún job nuevo pide escritura.

## Tarea 3 — Secretos materializados, ACL de Redis y los dos archivos de entorno (H3, H4)

**Archivos:** `.github/workflows/desplegar.yml`, `tests/Feature/DespliegueMaterializaSecretosTest.php` (nuevo),
`tests/Feature/DespliegueVuelveAtrasTest.php` (adaptación acotada de la función `desplegarConComandosFalsos`).

**Cambios exactos en `.github/workflows/desplegar.yml`, job `desplegar`:**

Dos pasos nuevos entre «Entrar al registro de GitHub» y «Desplegar y verificar», adaptados de la referencia
(`dispositivos-graneros`, `desplegar.yml:260-371`):

1. `name: Materializar los secretos de producción`, con `working-directory: ${{ vars.RUTA_DESPLIEGUE }}` y
   `env: RUTA_SECRETOS: ${{ vars.RUTA_SECRETOS }}`. Guion (`set -euo pipefail`):
   - `SECRETOS="${RUTA_SECRETOS:-$HOME/secretos-graneros}"`;
   - si no existe `$SECRETOS/.git`: `::warning::` diciendo que no está el repositorio de secretos y que se usa el
     entorno que ya está en el servidor; `exit 0`;
   - `git -C "$SECRETOS" fetch --quiet origin` y `git -C "$SECRETOS" reset --quiet --hard origin/HEAD`;
   - si no existe `$SECRETOS/inventario/produccion.enc.env`: `::warning::` y `exit 0`;
   - `"$SECRETOS/bin/materializar.sh" inventario "$(pwd)"`.
2. `name: Generar el ACL de Redis`, con `working-directory: ${{ vars.RUTA_DESPLIEGUE }}`. Es el guion de la
   referencia (`:291-371`) con estas diferencias obligatorias:
   - la línea del usuario `app` lleva EXACTAMENTE los permisos de `docs/redis-acl.md:151` de ESTE repositorio (todo
     lo que sigue a `user app on >$REDIS_PASSWORD ` en esa línea), no los de la referencia;
   - la imagen de `docker run` es EXACTAMENTE la de `services.redis.image` de `docker-compose.yml:207`, con su digest
     (`redis:7-alpine@sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`), no la etiqueta suelta;
   - se conserva todo lo demás: lee `REDIS_PASSWORD` y `REDIS_ACL_FILE` de `.env` con `awk` sin ejecutar el archivo
     como shell; falla con `::error::` si falta `.env` o si la clave está vacía, vale `null` o trae espacios; ruta
     relativa → absoluta bajo `$PWD` (por omisión `$PWD/.secretos/redis.acl`); `umask 077`; temporal con `mktemp` en
     la carpeta del ACL y `trap` que lo borra; la clave se escribe con `printf` a un archivo y **nunca** va en un
     argumento de `docker`; `docker run --rm --network none --user 0:0 --entrypoint /bin/sh -v "$DIR_ACL:/acl" <imagen>
     -c 'install -m 0640 -o 999 -g 1000 "/acl/$1" "/acl/$2" && rm -f "/acl/$1"' sh "$(basename "$ACL_TEMP")"
     "$(basename "$ACL_FILE")"`; y `actualizar_env` deja `REDIS_ACL_FILE=<ruta absoluta>` una sola vez en `.env` y en
     `.env.host`, ambos en modo 0600.

En «Desplegar y verificar», el punto 1 del guion pasa a exigir LOS DOS archivos, con estos mensajes exactos (y el
comentario actualizado: los escribe el paso de materializar; el compose los usa a los dos, `.env.host` para
interpolar y `./.env` montado en los contenedores):

```bash
          if [ ! -f .env ]; then
              echo "::error::Falta .env en $(pwd): es el archivo que el compose monta en los contenedores. Ver README-despliegue.md, «Secretos de producción»."
              exit 1
          fi
          if [ ! -f .env.host ]; then
              echo "::error::Falta .env.host en $(pwd): es el archivo con que Compose interpola. Ver README-despliegue.md, «Secretos de producción»."
              exit 1
          fi
```

`COMPOSE` sigue usando `--env-file .env.host`.

**Adaptación de `tests/Feature/DespliegueVuelveAtrasTest.php`:** en `desplegarConComandosFalsos`, agregar un
parámetro final `array $archivos = ['.env', '.env.host']` (docblock `@param list<string> $archivos archivos de
entorno que existen en el checkout`) y reemplazar `touch("$dir/trabajo/.env.host");` por un `foreach ($archivos as
$archivo) { touch("$dir/trabajo/$archivo"); }`. Y agregar al final del archivo estos dos tests:

```php
it('sin el .env que montan los contenedores no toca nada', function () {
    $r = desplegarConComandosFalsos(archivos: ['.env.host']);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('Falta .env en ')
        ->and($r['bitacora'])->not->toContain('git reset --hard')
        ->and($r['bitacora'])->not->toContain(' up ')
        ->and($r['marca'])->toBe(DESPLIEGUE_SHA_VIEJO);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');

it('sin el .env.host con que Compose interpola no toca nada', function () {
    $r = desplegarConComandosFalsos(archivos: ['.env']);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('Falta .env.host en ')
        ->and($r['bitacora'])->not->toContain('git reset --hard')
        ->and($r['bitacora'])->not->toContain(' up ')
        ->and($r['marca'])->toBe(DESPLIEGUE_SHA_VIEJO);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');
```

**Test (nuevo, completo): `tests/Feature/DespliegueMaterializaSecretosTest.php`**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * El entorno de producción no se edita a mano en el servidor: la fuente de
 * verdad es el repositorio cifrado de secretos y el despliegue lo materializa
 * en cada corrida; el ACL de Redis se deriva de la clave ya materializada.
 *
 * Se ejecutan los guiones REALES del workflow con `git` y `docker` falsos en el
 * PATH, igual que DespliegueVuelveAtrasTest: lo que se prueba es el bash que
 * corre en el servidor.
 */
const CLAVE_REDIS_SINTETICA = 'clave-sintetica-123';

function secretosSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash']))->run() !== 0;
}

/**
 * @return array<string, mixed>
 */
function pasoDeSecretos(string $nombre): array
{
    $flujo = Yaml::parseFile(base_path('.github/workflows/desplegar.yml'));

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === $nombre) {
            return $paso;
        }
    }

    throw new RuntimeException("no está el paso «{$nombre}»");
}

/**
 * Corre un paso del job `desplegar` en un directorio desechable.
 *
 * @param  callable(string, string): void  $preparar  recibe el checkout falso y la raíz desechable
 * @param  callable(string): array<string, mixed>|null  $inspeccionar  lee del checkout lo que el test necesite, antes de borrarlo
 * @param  array<string, string|false>  $entorno
 * @return array{codigo: int, salida: string, bitacora: string, visto: array<string, mixed>}
 */
function correrPasoDeSecretos(string $nombre, callable $preparar, ?callable $inspeccionar = null, array $entorno = []): array
{
    $raiz = sys_get_temp_dir().'/secretos-'.bin2hex(random_bytes(4));
    mkdir("$raiz/bin", 0777, true);
    mkdir("$raiz/trabajo", 0777, true);
    mkdir("$raiz/hogar", 0777, true);

    $bitacora = "$raiz/bitacora";
    touch($bitacora);

    file_put_contents("$raiz/bin/git", "#!/bin/bash\necho \"git \$*\" >> '$bitacora'\nexit 0\n");
    // El docker falso anota sus argumentos y hace lo que haría el contenedor:
    // dejar el temporal del ACL con su nombre definitivo dentro de la carpeta montada.
    file_put_contents("$raiz/bin/docker", <<<SH
#!/bin/bash
echo "docker \$*" >> '$bitacora'
montaje=""
previo=""
for argumento in "\$@"; do
    if [ "\$previo" = "-v" ]; then montaje="\${argumento%%:*}"; fi
    previo="\$argumento"
done
if [ "\$1" = "run" ] && [ -n "\$montaje" ]; then
    origen="\${@: -2:1}"
    destino="\${@: -1}"
    mv "\$montaje/\$origen" "\$montaje/\$destino"
fi
exit 0
SH);
    chmod("$raiz/bin/git", 0755);
    chmod("$raiz/bin/docker", 0755);

    $preparar("$raiz/trabajo", $raiz);

    $proceso = new Process(['bash', '-c', (string) pasoDeSecretos($nombre)['run']], "$raiz/trabajo", $entorno + [
        'PATH' => "$raiz/bin:".getenv('PATH'),
        'HOME' => "$raiz/hogar",
        'RUTA_SECRETOS' => "$raiz/secretos",
        // Que una variable del entorno de quien corre la suite no decida la ruta del ACL.
        'REDIS_ACL_FILE' => false,
    ]);
    $proceso->setTimeout(60)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'bitacora' => (string) file_get_contents($bitacora),
        'visto' => $inspeccionar !== null ? $inspeccionar("$raiz/trabajo") : [],
    ];

    (new Process(['rm', '-rf', $raiz]))->run();

    return $resultado;
}

/** Un repositorio de secretos de mentira, con su `materializar.sh` que anota cómo lo llamaron. */
function repositorioDeSecretosFalso(string $ruta, string $bitacora, bool $conArchivoCifrado = true): void
{
    mkdir("$ruta/.git", 0777, true);
    mkdir("$ruta/bin", 0777, true);

    if ($conArchivoCifrado) {
        mkdir("$ruta/inventario", 0777, true);
        touch("$ruta/inventario/produccion.enc.env");
    }

    file_put_contents("$ruta/bin/materializar.sh", "#!/bin/bash\necho \"materializar \$*\" >> '$bitacora'\nexit 0\n");
    chmod("$ruta/bin/materializar.sh", 0755);
}

function entornoDePruebaParaElAcl(string $trabajo, string $lineas): void
{
    file_put_contents("$trabajo/.env", $lineas);
    file_put_contents("$trabajo/.env.host", $lineas);
}

/** Los permisos del usuario `app` que documenta ESTE repositorio (docs/redis-acl.md). */
function permisosDocumentadosDelUsuarioApp(): string
{
    $doc = (string) file_get_contents(base_path('docs/redis-acl.md'));

    if (preg_match('/^user app on >\$REDIS_PASSWORD (.+)$/m', $doc, $coincidencia) !== 1) {
        throw new RuntimeException('docs/redis-acl.md ya no trae la línea del usuario app');
    }

    return trim($coincidencia[1]);
}

it('los pasos de secretos van después de entrar al registro y antes de desplegar', function () {
    $nombres = array_map(
        static fn (array $paso): string => (string) ($paso['name'] ?? ''),
        Yaml::parseFile(base_path('.github/workflows/desplegar.yml'))['jobs']['desplegar']['steps'],
    );

    $materializar = array_search('Materializar los secretos de producción', $nombres, true);
    $acl = array_search('Generar el ACL de Redis', $nombres, true);
    $desplegar = array_search('Desplegar y verificar', $nombres, true);

    expect($materializar)->not->toBeFalse()
        ->and($acl)->not->toBeFalse()
        ->and($materializar)->toBeGreaterThan(array_search('Entrar al registro de GitHub', $nombres, true))
        ->and($acl)->toBeGreaterThan($materializar)
        ->and($desplegar)->toBeGreaterThan($acl);

    $paso = pasoDeSecretos('Materializar los secretos de producción');

    expect($paso['working-directory'] ?? null)->toBe('${{ vars.RUTA_DESPLIEGUE }}')
        ->and($paso['env']['RUTA_SECRETOS'] ?? null)->toBe('${{ vars.RUTA_SECRETOS }}')
        ->and(pasoDeSecretos('Generar el ACL de Redis')['working-directory'] ?? null)->toBe('${{ vars.RUTA_DESPLIEGUE }}');
});

it('materializa los secretos de inventario desde la versión remota del repositorio cifrado', function () {
    $r = correrPasoDeSecretos(
        'Materializar los secretos de producción',
        fn (string $trabajo, string $raiz) => repositorioDeSecretosFalso("$raiz/secretos", "$raiz/bitacora"),
    );

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toMatch('#git -C \S+/secretos fetch --quiet origin#')
        ->and($r['bitacora'])->toMatch('#git -C \S+/secretos reset --quiet --hard origin/HEAD#')
        ->and($r['bitacora'])->toMatch('#materializar inventario \S+/trabajo#')
        ->and(strpos($r['bitacora'], 'reset --quiet --hard origin/HEAD'))->toBeLessThan(strpos($r['bitacora'], 'materializar inventario'));
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('sin RUTA_SECRETOS busca el repositorio en la casa del usuario de la isla', function () {
    $r = correrPasoDeSecretos(
        'Materializar los secretos de producción',
        fn (string $trabajo, string $raiz) => repositorioDeSecretosFalso("$raiz/hogar/secretos-graneros", "$raiz/bitacora"),
        entorno: ['RUTA_SECRETOS' => ''],
    );

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toMatch('#git -C \S+/hogar/secretos-graneros fetch --quiet origin#')
        ->and($r['bitacora'])->toMatch('#materializar inventario \S+/trabajo#');
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('sin repositorio de secretos avisa y deja el entorno que ya está en el servidor', function () {
    $r = correrPasoDeSecretos('Materializar los secretos de producción', fn () => null);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::warning::')
        ->and($r['bitacora'])->not->toContain('materializar');
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('sin el archivo cifrado de inventario avisa y no materializa nada', function () {
    $r = correrPasoDeSecretos(
        'Materializar los secretos de producción',
        fn (string $trabajo, string $raiz) => repositorioDeSecretosFalso("$raiz/secretos", "$raiz/bitacora", conArchivoCifrado: false),
    );

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::warning::')
        ->and($r['bitacora'])->not->toContain('materializar');
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('genera el ACL de Redis con la clave del entorno y los permisos documentados', function () {
    $r = correrPasoDeSecretos(
        'Generar el ACL de Redis',
        fn (string $trabajo) => entornoDePruebaParaElAcl(
            $trabajo,
            "APP_NAME=inventario\nREDIS_PASSWORD=".CLAVE_REDIS_SINTETICA."\nREDIS_ACL_FILE=./docker/redis/redis_acl.local\n",
        ),
        fn (string $trabajo): array => [
            'acl' => (string) @file_get_contents("$trabajo/docker/redis/redis_acl.local"),
            'env' => (string) file_get_contents("$trabajo/.env"),
            'envHost' => (string) file_get_contents("$trabajo/.env.host"),
            'modoEnv' => fileperms("$trabajo/.env") & 0777,
            'modoEnvHost' => fileperms("$trabajo/.env.host") & 0777,
            'temporales' => glob("$trabajo/docker/redis/.redis.acl.*") ?: [],
        ],
    );

    expect($r['codigo'])->toBe(0, $r['salida']);

    $lineas = explode("\n", trim($r['visto']['acl']));

    expect($lineas)->toHaveCount(3)
        ->and($lineas[0])->toBe('user default off')
        ->and($lineas[1])->toBe('user app on >'.CLAVE_REDIS_SINTETICA.' '.permisosDocumentadosDelUsuarioApp())
        ->and($lineas[2])->toBe('user healthcheck on >'.CLAVE_REDIS_SINTETICA.' +ping');

    foreach (['env', 'envHost'] as $archivo) {
        expect($r['visto'][$archivo])->toMatch('#^REDIS_ACL_FILE=/\S+/trabajo/docker/redis/redis_acl\.local$#m')
            ->and(substr_count($r['visto'][$archivo], 'REDIS_ACL_FILE='))->toBe(1)
            ->and($r['visto'][$archivo])->toContain('APP_NAME=inventario')
            ->and($r['visto'][$archivo])->toContain('REDIS_PASSWORD='.CLAVE_REDIS_SINTETICA);
    }

    expect($r['visto']['modoEnv'])->toBe(0600)
        ->and($r['visto']['modoEnvHost'])->toBe(0600)
        ->and($r['visto']['temporales'])->toBe([]);
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('la clave de Redis no viaja en los argumentos de docker ni queda en el registro del paso', function () {
    $r = correrPasoDeSecretos(
        'Generar el ACL de Redis',
        fn (string $trabajo) => entornoDePruebaParaElAcl($trabajo, 'REDIS_PASSWORD="'.CLAVE_REDIS_SINTETICA."\"\n"),
        fn (string $trabajo): array => ['acl' => (string) @file_get_contents("$trabajo/.secretos/redis.acl")],
    );

    $imagenDeRedis = (string) Yaml::parseFile(base_path('docker-compose.yml'), Yaml::PARSE_CUSTOM_TAGS)['services']['redis']['image'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        // Entre comillas en el .env: se le quitan; sin REDIS_ACL_FILE: ruta por omisión.
        ->and($r['visto']['acl'])->toContain('user healthcheck on >'.CLAVE_REDIS_SINTETICA.' +ping')
        ->and($r['salida'])->not->toContain(CLAVE_REDIS_SINTETICA)
        ->and($r['bitacora'])->not->toContain(CLAVE_REDIS_SINTETICA)
        ->and($r['bitacora'])->toContain('docker run --rm --network none')
        ->and($r['bitacora'])->toContain($imagenDeRedis)
        ->and($imagenDeRedis)->toContain('@sha256:');
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');

it('sin una clave de Redis utilizable no genera ningún ACL', function (string $entorno) {
    $r = correrPasoDeSecretos(
        'Generar el ACL de Redis',
        fn (string $trabajo) => entornoDePruebaParaElAcl($trabajo, $entorno),
        fn (string $trabajo): array => ['hayAcl' => is_dir("$trabajo/.secretos") || is_dir("$trabajo/docker")],
    );

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('::error::')
        ->and($r['salida'])->toContain('REDIS_PASSWORD')
        ->and($r['bitacora'])->not->toContain('docker run')
        ->and($r['visto']['hayAcl'])->toBeFalse();
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno')->with([
    'sin la variable' => ["APP_NAME=inventario\n"],
    'vacía' => ["REDIS_PASSWORD=\n"],
    'null' => ["REDIS_PASSWORD=null\n"],
    'con espacios' => ["REDIS_PASSWORD=\"dos palabras\"\n"],
]);

it('sin .env no puede generar el ACL y lo dice', function () {
    $r = correrPasoDeSecretos('Generar el ACL de Redis', fn () => null);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('::error::')
        ->and($r['bitacora'])->not->toContain('docker run');
})->skip(fn (): bool => secretosSinBash(), 'sin bash en este entorno');
```

**Verificación (literal):**

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php --colors=never
```

y, como el host no puede omitir nada de esto:

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueMaterializaSecretosTest.php --colors=never 2>&1 | { ! grep -E 'skipped|↓|sin bash'; }
```

Salida esperada: ningún `FAIL`, código 0 en los dos.

**Criterios de aceptación:** comandos en verde; ninguna clave en argumentos ni en la salida; el paso de materializar
no falla cuando la isla todavía no tiene el repositorio de secretos.

## Tarea 4 — Respaldo previo con mariadb-dump (H8)

**Archivos:** `.github/workflows/desplegar.yml`, `.gitignore`, `tests/Feature/DespliegueVuelveAtrasTest.php`
(adaptación acotada + casos nuevos), `tests/Feature/RespaldoPrevioAlDespliegueTest.php` (nuevo).

**API real comprobada:** `vendor/spatie/laravel-backup/src/Commands/BackupCommand.php:19-31` (10.5.0) no define
`--force`: Symfony aborta con «The "--force" option does not exist». Además ese comando exige el contenedor `app`
viejo sano. Se reemplaza por un volcado directo.

**Cambio exacto en `.github/workflows/desplegar.yml`:** el bloque `:330-338` (punto 2, respaldo) pasa a ser, adaptado
de la referencia (`dispositivos-graneros`, `desplegar.yml:443-476`):

```bash
          DB_CONTENEDOR="inventario-graneros-app-mariadb"
          if [ -n "$(docker ps -q --filter "name=^${DB_CONTENEDOR}$" --filter status=running 2>/dev/null || true)" ]; then
              echo "📦 Respaldando la base de datos..."
              (
                  umask 077
                  mkdir -p respaldos
                  chmod 700 respaldos
                  DUMP="respaldos/inventario-graneros-$(date +%Y%m%d-%H%M%S).sql"
                  docker exec -i "$DB_CONTENEDOR" sh -c \
                    'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction --routines "$MARIADB_DATABASE"' \
                    > "$DUMP"
                  chmod 600 "$DUMP"
                  find respaldos -maxdepth 1 -type f -name 'inventario-graneros-*.sql' -mtime +37 -delete
              )
          else
              echo "::warning::No hay base previa corriendo (${DB_CONTENEDOR}); se omite el respaldo."
          fi
```

con un comentario que explique: se busca por el `container_name` fijo y no con `compose ps` (que filtra por la
etiqueta del proyecto); la clave de root se expande DENTRO del contenedor, no en el servidor; el volcado lleva datos
personales (responsables), por eso 600/700 y la poda a 37 días; y que el comando de respaldo de spatie no sirve acá
porque `--force` no existe en su firma. El bloque sigue donde está: después de `git reset --hard "$SHA"` y antes de
`$COMPOSE pull`.

`.gitignore`: agregar la línea `/respaldos/` (con un comentario: volcados previos al despliegue, con datos personales).

**Adaptación de `desplegarConComandosFalsos` en `tests/Feature/DespliegueVuelveAtrasTest.php`:**

- Dos parámetros nuevos, después de `$archivos`: `bool $baseCorriendo = false` y `?callable $preparar = null`
  (docblock: `@param (callable(string): void)|null $preparar recibe el checkout falso antes de correr`).
- Antes de crear el proceso: `if ($preparar !== null) { $preparar("$dir/trabajo"); }`.
- En el `docker` falso, dentro del `case "\$*" in`, dos ramas nuevas ANTES de las existentes (con
  `$idDeLaBase = $baseCorriendo ? 'echo 0123456789ab' : ':';` definido junto a `$pendientes`):

  ```
    "ps -q --filter name="*"inventario-graneros-app-mariadb"*) $idDeLaBase ;;
    "exec -i inventario-graneros-app-mariadb "*) echo '-- volcado de prueba' ;;
  ```

  (el patrón usa comodines para no depender de cómo se escapa el `$` del ancla dentro del heredoc de PHP).
- El resultado gana dos claves, calculadas antes del `rm -rf`:

  ```php
      $volcados = glob("$dir/trabajo/respaldos/*.sql") ?: [];
      sort($volcados);
      // …
          'respaldos' => array_map(
              static fn (string $ruta): array => ['nombre' => basename($ruta), 'modo' => fileperms($ruta) & 0777],
              $volcados,
          ),
          'modoCarpetaRespaldos' => is_dir("$dir/trabajo/respaldos") ? fileperms("$dir/trabajo/respaldos") & 0777 : null,
  ```

  y el `@return` del docblock se actualiza con ellas
  (`respaldos: list<array{nombre: string, modo: int}>, modoCarpetaRespaldos: int|null`).

**Casos nuevos, al final de `tests/Feature/DespliegueVuelveAtrasTest.php` (completos):**

```php
/*
 * Respaldo previo. El scaffold corría el comando de respaldo de spatie con una
 * opción que su firma no tiene: el primer despliegue lo saltaba (no había
 * contenedor) y el SEGUNDO fallaba ahí y volvía atrás.
 */
it('con la base de antes corriendo, la vuelca antes de bajar la imagen nueva', function () {
    $r = desplegarConComandosFalsos(baseCorriendo: true);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('exec -i inventario-graneros-app-mariadb sh -c')
        ->and($r['bitacora'])->toContain('mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction --routines "$MARIADB_DATABASE"')
        ->and($r['bitacora'])->not->toContain('backup:run')
        ->and(strpos($r['bitacora'], 'mariadb-dump'))->toBeLessThan(strpos($r['bitacora'], ' pull'))
        ->and(strpos($r['bitacora'], 'git reset --hard '.DESPLIEGUE_SHA_NUEVO))->toBeLessThan(strpos($r['bitacora'], 'mariadb-dump'));

    expect($r['respaldos'])->toHaveCount(1)
        ->and($r['respaldos'][0]['nombre'])->toMatch('/^inventario-graneros-\d{8}-\d{6}\.sql$/')
        ->and($r['respaldos'][0]['modo'])->toBe(0600)
        ->and($r['modoCarpetaRespaldos'])->toBe(0700);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');

it('sin base previa (primer despliegue) omite el respaldo y lo avisa', function () {
    $r = desplegarConComandosFalsos();

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->not->toContain('mariadb-dump')
        ->and($r['salida'])->toContain('se omite el respaldo')
        ->and($r['respaldos'])->toBe([]);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');

it('si el volcado falla no baja ni levanta la imagen nueva', function () {
    $r = desplegarConComandosFalsos('exec -i inventario-graneros-app-mariadb', baseCorriendo: true);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['bitacora'])->not->toContain(' pull')
        ->and($r['bitacora'])->not->toContain('migrate')
        ->and($r['bitacora'])->not->toContain('APP_IMAGE=ghcr.io/ejemplo/sistema:'.DESPLIEGUE_SHA_NUEVO.' compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml up')
        ->and($r['marca'])->toBe(DESPLIEGUE_SHA_VIEJO);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');

it('poda los volcados de más de 37 días y conserva los recientes', function () {
    $r = desplegarConComandosFalsos(baseCorriendo: true, preparar: function (string $trabajo): void {
        mkdir("$trabajo/respaldos", 0700);
        touch("$trabajo/respaldos/inventario-graneros-20200101-000000.sql", time() - 40 * 86400);
        touch("$trabajo/respaldos/inventario-graneros-20200102-000000.sql", time() - 10 * 86400);
        touch("$trabajo/respaldos/otro-archivo.sql", time() - 40 * 86400);
    });

    $nombres = array_column($r['respaldos'], 'nombre');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($nombres)->not->toContain('inventario-graneros-20200101-000000.sql')
        ->and($nombres)->toContain('inventario-graneros-20200102-000000.sql')
        // Solo poda lo suyo: un archivo ajeno en la carpeta no se toca.
        ->and($nombres)->toContain('otro-archivo.sql')
        ->and($nombres)->toHaveCount(3);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');
```

**Test (nuevo, completo): `tests/Feature/RespaldoPrevioAlDespliegueTest.php`**

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Symfony\Component\Yaml\Yaml;

/**
 * El respaldo previo al despliegue no puede depender de una opción que el
 * comando de respaldo instalado no tiene. Se pregunta al paquete REAL de
 * vendor/, no a la documentación: si un día la agrega, este test avisa.
 */
it('el comando de respaldo instalado no tiene la opción que usaba el despliegue', function () {
    $comando = Artisan::all()['backup:run'] ?? null;

    expect($comando)->not->toBeNull()
        ->and($comando->getDefinition()->hasOption('force'))->toBeFalse()
        ->and($comando->getDefinition()->hasOption('only-db'))->toBeTrue();
});

it('el workflow de despliegue no invoca el comando de respaldo de la aplicación', function () {
    $flujo = Yaml::parseFile(base_path('.github/workflows/desplegar.yml'));

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        $codigo = implode("\n", array_filter(
            explode("\n", (string) ($paso['run'] ?? '')),
            static fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
        ));

        expect(str_contains($codigo, 'backup:run'))->toBeFalse('el paso «'.($paso['name'] ?? '').'» corre backup:run');
    }
});

it('los volcados del despliegue no se versionan', function () {
    $ignorados = array_map('trim', file(base_path('.gitignore')) ?: []);

    expect($ignorados)->toContain('/respaldos/');
});
```

**Verificación (literal):**

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/RespaldoPrevioAlDespliegueTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/DespliegueEntraAlRegistroTest.php --colors=never
```

y:

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueVuelveAtrasTest.php --colors=never 2>&1 | { ! grep -E 'skipped|↓|sin bash'; }
```

Salida esperada: ningún `FAIL`, código 0 en los dos.

**Criterios de aceptación:** comandos en verde; los casos existentes de vuelta atrás siguen pasando sin tocar sus
aserciones.

## Tarea 5 — El aprovisionamiento no siembra el mapeo recinto→dirección (H9)

**Archivos:** `app/Console/Commands/ProvisionEnvironment.php`, `database/seeders/DatabaseSeeder.php`,
`tests/Feature/Inventario/EstructuraMunicipalTest.php` (reemplazo de UN test),
`tests/Feature/Inventario/SiembraSinEstructuraEnProduccionTest.php` (nuevo).

**Contratos:**

- `env:provision` gana la opción `{--con-estructura : Sembrar también la estructura municipal (direcciones y
  recintos). Por omisión NO se siembra: el mapeo recinto→dirección lo valida la DAF y se carga después}`.
  - Sin la opción: **no** llama a `EstructuraMunicipalSeeder`. Sigue sembrando `RolesSeeder` y
    `OnboardingToursSeeder` y creando/promoviendo al super administrador exactamente como hoy.
  - Con la opción: siembra `EstructuraMunicipalSeeder` ANTES de `RolesSeeder` (orden actual).
  - El mensaje informativo y el docblock de la clase dicen lo que de verdad se siembra en cada caso.
- `DatabaseSeeder::run()` llama a `EstructuraMunicipalSeeder` **solo** si `app()->environment(['local', 'testing'])`;
  `RolesSeeder`, `OnboardingToursSeeder` y `TourDelTerrenoSeeder` se llaman siempre, en ese orden, cada uno con su
  propio `$this->call(...)`. Comentario: en un servidor, `db:seed` o `migrate --seed` no deben cargar un mapeo que la
  DAF todavía no validó; cuando llegue, se siembra a propósito con
  `db:seed --class=EstructuraMunicipalSeeder --force` o `env:provision --con-estructura`.
- `EstructuraMunicipalSeeder` **no se toca** (sigue sin guardia de entorno: cuando se pide, siembra en producción).

**Cambio en `tests/Feature/Inventario/EstructuraMunicipalTest.php`:** el test `:99-107`
(«env:provision siembra la estructura municipal») se REEMPLAZA por estos dos (el resto del archivo no se toca):

```php
it('env:provision no siembra la estructura municipal si no se le pide', function () {
    $this->artisan('env:provision', [
        '--skip-shield' => true,
        '--admin-email' => 'jefatura@example.test',
        '--admin-password' => 'clave-sintetica-de-prueba',
    ])->assertSuccessful();

    // El mapeo recinto→dirección lo valida la DAF y se carga después: crear al
    // primer administrador no puede traerlo de regalo.
    expect(Direccion::count())->toBe(0)
        ->and(Recinto::count())->toBe(0)
        ->and(\App\Models\User::where('email', 'jefatura@example.test')->first()?->hasRole('super_admin'))->toBeTrue();
});

it('env:provision --con-estructura siembra la estructura municipal', function () {
    $this->artisan('env:provision', [
        '--skip-shield' => true,
        '--con-estructura' => true,
        '--admin-email' => 'jefatura@example.test',
        '--admin-password' => 'clave-sintetica-de-prueba',
    ])->assertSuccessful();

    expect(Direccion::count())->toBe(14)->and(Recinto::count())->toBe(36);
});
```

**Test (nuevo, completo): `tests/Feature/Inventario/SiembraSinEstructuraEnProduccionTest.php`**

```php
<?php

declare(strict_types=1);

use Database\Seeders\DatabaseSeeder;
use Database\Seeders\EstructuraMunicipalSeeder;
use Database\Seeders\OnboardingToursSeeder;
use Database\Seeders\RolesSeeder;
use Database\Seeders\TourDelTerrenoSeeder;

/**
 * `db:seed` y `migrate --seed` corren DatabaseSeeder. En un servidor no pueden
 * cargar el mapeo recinto→dirección: es un dato que la DAF todavía no validó
 * (decisión de César, primer despliegue). En desarrollo y en las pruebas sí,
 * porque sin recintos no se puede importar ni dar de alta nada.
 *
 * @return list<class-string>
 */
function seedersQueLlamaElSeederRaiz(string $entorno): array
{
    app()->detectEnvironment(fn (): string => $entorno);

    $llamados = [];
    $seeder = Mockery::mock(DatabaseSeeder::class)->makePartial();
    $seeder->shouldReceive('call')->andReturnUsing(function ($clases) use (&$llamados, $seeder) {
        foreach ((array) $clases as $clase) {
            $llamados[] = $clase;
        }

        return $seeder;
    });

    $seeder->run();

    return $llamados;
}

it('fuera de desarrollo y pruebas el seeder raíz no carga la estructura municipal', function (string $entorno) {
    expect(seedersQueLlamaElSeederRaiz($entorno))->toBe([
        RolesSeeder::class,
        OnboardingToursSeeder::class,
        TourDelTerrenoSeeder::class,
    ]);
})->with(['production', 'staging']);

it('en desarrollo y en las pruebas el seeder raíz sí carga la estructura, antes que los roles', function (string $entorno) {
    expect(seedersQueLlamaElSeederRaiz($entorno))->toBe([
        EstructuraMunicipalSeeder::class,
        RolesSeeder::class,
        OnboardingToursSeeder::class,
        TourDelTerrenoSeeder::class,
    ]);
})->with(['local', 'testing']);
```

**Verificación (literal):**

```
~/bin/carga-segura inv-fase0-t5 -- tools/dev/test-aislado.sh fase0 tests/Feature/Inventario/EstructuraMunicipalTest.php tests/Feature/Inventario/SiembraSinEstructuraEnProduccionTest.php tests/Feature/ConsoleCommandsTest.php tests/Feature/SeederSinCuentasDemoTest.php tests/Feature/Inventario/RolesDelInventarioTest.php tests/Feature/NingunPermisoHuerfanoTest.php
```

Salida esperada: ningún `FAIL`, código 0.

**Criterios de aceptación:** comando en verde; `env:provision` sin opciones deja `direcciones` y `recintos` vacías;
el resto de la suite que siembra la estructura a propósito no cambia.

## Tarea 6 — Segundo factor: sin Telegram ni WhatsApp, y candado por rol y por superficie (H10)

**Archivos:** `config/muni-mfa.php`, `tests/Feature/MfaDoceSeisConfiguracionTest.php` (adaptación acotada),
`tests/Feature/SegundoFactorParaTodosLosRolesTest.php` (nuevo).

**Cambio de código (el único):** en `config/muni-mfa.php`, como ÚLTIMA clave del arreglo (después de `middleware`):

```php
    /*
    |--------------------------------------------------------------------------
    | Métodos permitidos
    |--------------------------------------------------------------------------
    |
    | Este sistema se publica en internet y el segundo factor solo se entrega por
    | canales propios: llave de acceso (passkey), aplicación de códigos (TOTP),
    | correo institucional y códigos de recuperación. Telegram y WhatsApp quedan
    | fuera por decisión de César (25-nov-2026): la lista del paquete los trae y,
    | aunque vienen apagados, un super_admin podría encenderlos desde
    | /mfa/ajustes. Fuera de esta lista, la política del paquete no los ofrece
    | ni los acepta aunque el interruptor del canal se encienda.
    |
    */

    'metodos_permitidos' => ['passkey', 'totp', 'email', 'recuperacion'],
```

**Adaptación de `tests/Feature/MfaDoceSeisConfiguracionTest.php`:** en el primer test, la lista esperada de claves
gana `'metodos_permitidos'` al final (después de `'middleware'`); en el segundo test se quita SOLO la línea
`->not->toHaveKey('metodos_permitidos')`; y el docblock de cabecera pasa a decir que la config conserva sus 17 claves
más `metodos_permitidos`, que este sistema fija a propósito para dejar fuera Telegram y WhatsApp. Nada más cambia.

**Test (nuevo, completo): `tests/Feature/SegundoFactorParaTodosLosRolesTest.php`**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Str;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Support\PoliticaMfa;

/**
 * El sistema se publica en internet: una contraseña sola no abre nada. Ningún
 * rol —ni el de más privilegio ni el que solo trabaja en terreno— entra al
 * panel, a la consola o a la app de terreno sin pasar el segundo factor.
 *
 * No existe el estado «sin segundo factor enrolado»: el correo institucional
 * cuenta siempre, así que quien no configuró llave ni aplicación de códigos va
 * a la pantalla de verificación, que es donde se le envía el código y donde se
 * le ofrece enrolar un método más fuerte.
 */
uses(RefreshDatabase::class);

const SUPERFICIES_CON_SESION = ['/admin', '/consola', '/terreno'];

const ROLES_DEL_SISTEMA = [
    Roles::SUPER_ADMIN,
    Roles::ADMINISTRADOR,
    Roles::USUARIO,
    Roles::ADMIN_INVENTARIO,
    Roles::AUDITOR_TERRENO,
    Roles::ENCARGADO_DIRECCION,
];

beforeEach(function () {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    Notification::fake();

    (new RolesSeeder)->run();
});

function personaConRol(string $rol): User
{
    $persona = User::factory()->create();
    $persona->assignRole($rol);

    return $persona;
}

/**
 * Pide cada superficie con la sesión de esa persona, partiendo de una sesión
 * limpia en cada petición.
 *
 * @return array<string, array{estado: int, destino: string}>
 */
function recorrerSuperficiesConSesion(Tests\TestCase $prueba, User $persona): array
{
    $vistas = [];

    foreach (SUPERFICIES_CON_SESION as $ruta) {
        $prueba->flushSession();
        $respuesta = $prueba->actingAs($persona)->get($ruta);

        $vistas[$ruta] = [
            'estado' => $respuesta->status(),
            'destino' => (string) $respuesta->headers->get('Location', ''),
        ];
    }

    return $vistas;
}

it('sin segundo factor el rol no entra a ninguna superficie; donde sí tiene acceso, se le manda a verificarlo', function (string $rol) {
    $persona = personaConRol($rol);

    $sin = recorrerSuperficiesConSesion($this, $persona);

    // A partir de acá la sesión nace con el segundo factor superado.
    conSegundoFactorSuperado();
    $con = recorrerSuperficiesConSesion($this, $persona);

    foreach (SUPERFICIES_CON_SESION as $ruta) {
        expect($sin[$ruta]['estado'])->not->toBe(200, "{$rol} abrió {$ruta} sin segundo factor");

        if ($con[$ruta]['estado'] === 200) {
            expect($sin[$ruta]['estado'])->toBe(302, "{$rol} en {$ruta} sin segundo factor no fue redirigido")
                ->and($sin[$ruta]['destino'])->toMatch('#/(verificar-mfa|terreno/mfa/)#');
        }
    }
})->with(ROLES_DEL_SISTEMA);

it('cada superficie tiene al menos un rol que la usa, así el candado de arriba no pasa en vacío', function () {
    $abren = array_fill_keys(SUPERFICIES_CON_SESION, []);

    conSegundoFactorSuperado();

    foreach (ROLES_DEL_SISTEMA as $rol) {
        foreach (recorrerSuperficiesConSesion($this, personaConRol($rol)) as $ruta => $vista) {
            if ($vista['estado'] === 200) {
                $abren[$ruta][] = $rol;
            }
        }
    }

    foreach (SUPERFICIES_CON_SESION as $ruta) {
        expect($abren[$ruta])->not->toBe([], "ningún rol abre {$ruta} ni con el segundo factor superado");
    }

    expect($abren['/admin'])->toContain(Roles::SUPER_ADMIN)
        ->and($abren['/terreno'])->toContain(Roles::AUDITOR_TERRENO);
});

it('toda ruta de la consola y de terreno exige el segundo factor, salvo la propia verificación', function () {
    $sinSegundoFactor = [];

    foreach (Route::getRoutes() as $ruta) {
        $nombre = (string) $ruta->getName();

        if (! Str::is(['consola.*', 'terreno.*'], $nombre) || Str::is('terreno.mfa.*', $nombre)) {
            continue;
        }

        $middleware = array_map('strval', $ruta->gatherMiddleware());

        if (! in_array('mfa', $middleware, true) && ! in_array(ExigirSegundoFactor::class, $middleware, true)) {
            $sinSegundoFactor[] = $nombre;
        }
    }

    expect($sinSegundoFactor)->toBe([]);
});

it('ningún rol ni ruta queda exento del segundo factor por configuración', function () {
    expect(config('muni-mfa.exentas'))->toBe([])
        ->and(config('muni-mfa.eximir_tokens_personales'))->toBeFalse();
});

it('el segundo factor solo se entrega por llave, aplicación de códigos, correo o código de recuperación', function () {
    expect(PoliticaMfa::permitidosDelSistema())->toBe(['passkey', 'totp', 'email', 'recuperacion'])
        ->and(PoliticaMfa::permitidosDelSistema())->not->toContain('telegram')
        ->and(PoliticaMfa::permitidosDelSistema())->not->toContain('whatsapp');
});
```

Si el barrido de rutas o el candado por rol encuentran una ruta o un rol que entra sin segundo factor, eso es un
hallazgo de seguridad: NO se relaja el test; se escribe `bloqueo.md` con la ruta y el rol.

**Verificación (literal):**

```
~/bin/carga-segura inv-fase0-t6 -- tools/dev/test-aislado.sh fase0 tests/Feature/SegundoFactorParaTodosLosRolesTest.php tests/Feature/MfaDoceSeisConfiguracionTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/MfaEndurecidoTest.php
```

Salida esperada: ningún `FAIL`, código 0. (Rojo previo esperado: solo el último caso del archivo nuevo y el primero
de `MfaDoceSeisConfiguracionTest`; los demás son candado de lo que ya existe.)

**Criterios de aceptación:** comando en verde; Telegram y WhatsApp fuera de la política aunque el canal se encienda.

## Tarea 7 — El arranque en producción exige cookies y topes de intentos sanos (H11, H12)

Lo que ya existe y este plan NO toca (verificado, con su test): topes de login
(`app/Filament/Pages/Auth/Ingresar.php:211-254`, `tests/Feature/LimiteDeIntentosDelPanelTest.php`), del desafío
(`config/muni-mfa.php:66-78`, `tests/Feature/MfaEndurecidoTest.php`, `tests/Feature/Terreno/TopeDeEnvioDeCodigoMfaTest.php`),
de la recuperación (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:81-187`, `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`),
de la API (`routes/api.php:71-106`, 429 en `tests/Feature/Inventario/Api/BootstrapTest.php:100-108` y
`AltaDeActivosTest.php:221-226`) y de la telemetría (`app/Http/Middleware/AutenticarTokenTelemetria.php:69-86`, 429 en
`tests/Feature/Inventario/Telemetria/TokenDeTelemetriaTest.php:85-105`); cabeceras
(`app/Http/Middleware/CabecerasDeEndurecimiento.php:32-49`, `tests/Feature/CabecerasDeEndurecimientoTest.php`) y CSP con
nonce en sitio, consola y terreno (`app/Support/Csp/*`, sus tests); `SESSION_SECURE_COOKIE` y `TRUSTED_PROXIES` ya están
en `.env.example:95,61`.

**Huecos reales:**

- `config/seguridad.php:27-30`: `SEGURIDAD_LIMITAR_INTENTOS=false` apaga en producción el tope del ingreso y del
  segundo factor, y `app/Support/Seguridad/ArranqueDeProduccion.php:58-65` no lo revisa.
- `app/Support/Seguridad/ArranqueDeProduccion.php:144-167` no revisa `session.http_only` ni `session.same_site`
  (`config/session.php:200,217`): con `SESSION_HTTP_ONLY=false` o `SESSION_SAME_SITE=none` el sistema arranca igual.

**Archivos:** `app/Support/Seguridad/ArranqueDeProduccion.php`, `tests/Feature/ArranqueDeProduccionTest.php`
(adaptación acotada + casos nuevos).

**Contrato:** `ArranqueDeProduccion::problemas(true)` agrega, además de lo actual:

- si `filter_var(config('session.http_only'), FILTER_VALIDATE_BOOL) !== true`: un problema cuyo texto contiene
  `SESSION_HTTP_ONLY` (y explica que un script inyectado podría leer la cookie de sesión);
- si `strtolower((string) config('session.same_site'))` no es `lax` ni `strict`: un problema cuyo texto contiene
  `SESSION_SAME_SITE` (y explica que con `none` o vacía la cookie viaja en peticiones de otros sitios);
- si `filter_var(config('seguridad.limitar_intentos'), FILTER_VALIDATE_BOOL) !== true`: un problema cuyo texto
  contiene `SEGURIDAD_LIMITAR_INTENTOS` (y explica que el ingreso y el segundo factor quedarían sin tope de intentos
  en un sistema publicado en internet).

Los dos primeros dentro de `problemasDeLaSesion()`; el tercero en un método privado nuevo
`problemasDeLosTopes(): array` (`@return list<string>`), sumado en `problemas()`. El docblock de la clase gana una
viñeta por cada regla. Ningún mensaje imprime el valor encontrado.

**Adaptación de `tests/Feature/ArranqueDeProduccionTest.php`:**

- `configuracionDeProduccionSana()` gana estas tres líneas (antes de `app.url`):

  ```php
      config()->set('session.http_only', true);
      config()->set('session.same_site', 'lax');
      config()->set('seguridad.limitar_intentos', true);
  ```

- el dataset de «en producción no arranca con una configuración insegura» gana estos casos (después de
  `'cookie __Host- con dominio'`):

  ```php
      'cookie legible por scripts' => ['session.http_only', false, 'SESSION_HTTP_ONLY'],
      'SESSION_HTTP_ONLY vacía' => ['session.http_only', '', 'SESSION_HTTP_ONLY'],
      'SameSite=None' => ['session.same_site', 'none', 'SESSION_SAME_SITE'],
      'SameSite vacío' => ['session.same_site', null, 'SESSION_SAME_SITE'],
      // Los topes de intentos del ingreso y del segundo factor.
      'topes de intentos apagados' => ['seguridad.limitar_intentos', false, 'SEGURIDAD_LIMITAR_INTENTOS'],
      'topes de intentos vacíos' => ['seguridad.limitar_intentos', '', 'SEGURIDAD_LIMITAR_INTENTOS'],
  ```

- y estos tests nuevos al final del archivo:

  ```php
  it('SameSite estricto también arranca', function () {
      configuracionDeProduccionSana();
      config()->set('session.same_site', 'Strict');

      expect(ArranqueDeProduccion::problemas(true))->toBe([]);
  });

  it('la cookie de sesión nace HttpOnly y SameSite=Lax sin tocar el .env', function () {
      $sesion = (string) file_get_contents(config_path('session.php'));

      expect($sesion)->toContain("env('SESSION_SAME_SITE', 'lax')")
          ->and((bool) preg_match("/'http_only'\s*=>.*SESSION_HTTP_ONLY.*true/s", $sesion))->toBeTrue();
  });

  it('la plantilla de entorno declara las variables de la cookie y de los proxies', function () {
      $plantilla = (string) file_get_contents(base_path('.env.example'));

      expect($plantilla)->toMatch('/^SESSION_SECURE_COOKIE=/m')
          ->and($plantilla)->toMatch('/^SESSION_SAME_SITE=lax$/m')
          ->and($plantilla)->toMatch('/^SESSION_HTTP_ONLY=true$/m')
          ->and($plantilla)->toMatch('/^TRUSTED_PROXIES=/m');
  });

  it('fuera de producción los topes apagados y la cookie laxa no detienen nada', function () {
      config()->set('seguridad.limitar_intentos', false);
      config()->set('session.same_site', 'none');
      config()->set('session.http_only', false);

      expect(ArranqueDeProduccion::problemas(false))->toBe([]);
  });
  ```

  Si la aserción sobre `config/session.php` no coincide con el texto real del archivo por una diferencia de formato,
  se ajusta SOLO la expresión para que cobre lo mismo (valor por omisión `true` de `http_only` y `lax` de
  `same_site`), sin tocar `config/session.php`, y se anota en el mensaje del commit.

**Verificación (literal):**

```
~/bin/carga-segura inv-fase0-t7 -- tools/dev/test-aislado.sh fase0 tests/Feature/ArranqueDeProduccionTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/CabecerasSeguridadPanelTest.php tests/Feature/ProxiesDeConfianzaTest.php
```

Salida esperada: ningún `FAIL`, código 0. (Rojo previo esperado: los seis casos nuevos del dataset.)

**Criterios de aceptación:** comando en verde; fuera de producción nada cambia.

## Tarea 8 — La telemetría rechaza un cuerpo demasiado grande con 413 (H13)

Lo que ya existe (verificado): `/terreno/*` y `/api/v1/*` exigen sesión + segundo factor (`routes/terreno.php:199-222`,
`routes/api.php:113`) salvo `/api/v1/health` (con tope) y la telemetría, que usa **token por equipo** con hash,
vencimiento y revocación (`app/Models/TokenTelemetria.php:15-81`, `app/Http/Middleware/AutenticarTokenTelemetria.php:58,104-117`),
tope por IP y por token con 429 (`:69-86`), y validación estricta (`app/Http/Requests/Inventario/TelemetriaPcRequest.php:40-82`).
Tests: 401 en `tests/Feature/Inventario/Telemetria/TokenDeTelemetriaTest.php:40-55`, 429 en `:85-105`.

**Hueco real:** el cuerpo de más de 16 KiB se rechaza con **422** y no con 413
(`app/Http/Middleware/AutenticarTokenTelemetria.php:89-95`; lo fija `TokenDeTelemetriaTest.php:110-119`).

**Archivos:** `app/Http/Middleware/AutenticarTokenTelemetria.php`,
`tests/Feature/Inventario/Telemetria/TokenDeTelemetriaTest.php` (reemplazo de UN test).

**Contrato:** en el punto 4 del middleware la respuesta pasa a ser estado **413** con el mismo cuerpo JSON
(`message` y `errors.cuerpo`). El orden NO cambia (IP → token → tope por token → tamaño): sin token la respuesta sigue
siendo el 401 único, también con cuerpo grande. Los comentarios del archivo que nombran `422` para este caso se
actualizan (el de `:65` pasa a decir `401/413/429`). Si algún otro archivo del repo documenta el 422 del tamaño de la
telemetría (buscar con `grep -rn "422" docs .ai/rules public/scripts tests/scripts`), se corrige ahí también.

**Cambio en el test:** el caso `:110-119` se REEMPLAZA por:

```php
it('un cuerpo de más de 16 KiB se rechaza con 413 (pero sin token sigue siendo 401)', function () {
    $grande = ['relleno' => str_repeat('a', 17000)];

    ($this->llamar)('Bearer '.$this->plano, $grande)
        ->assertStatus(413)
        ->assertJsonPath('errors.cuerpo.0', 'El cuerpo supera el máximo permitido.');
    ($this->llamar)(null, $grande)->assertUnauthorized();
    ($this->llamar)('Bearer '.$this->plano, ['relleno' => str_repeat('a', 16000)])->assertOk();
});

it('el cuerpo demasiado grande no llega a registrarse como uso del token', function () {
    ($this->llamar)('Bearer '.$this->plano, ['relleno' => str_repeat('a', 17000)])->assertStatus(413);

    expect($this->token->fresh()->ultimo_uso_en)->toBeNull();
});
```

**Verificación (literal):**

```
~/bin/carga-segura inv-fase0-t8 -- tools/dev/test-aislado.sh fase0 tests/Feature/Inventario/Telemetria
```

Salida esperada: ningún `FAIL`, código 0. (Rojo previo esperado: los dos casos de arriba.)

**Criterios de aceptación:** comando en verde; 401 sin token, 413 por tamaño y 429 por tasa cubiertos en ese
directorio.

## Tarea 9 — README de despliegue para la isla pública y plantilla de Caddy (H4, H9, H15)

**Archivos:** `README-despliegue.md`, `docs/caddy-publico.caddyfile` (nuevo), `CHANGELOG.md`,
`tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php` (nuevo). No se toca el VPS: la plantilla es documentación.

**`docs/caddy-publico.caddyfile` (contenido exacto):**

```caddy
# Bloque PÚBLICO de inventario para el Caddy nativo del servidor municipal.
#
# Es una PLANTILLA: el Caddyfile real vive en el servidor (/etc/caddy/Caddyfile)
# y lo edita una persona, con respaldo previo, `caddy validate` y `reload`
# (README-despliegue.md, «Caddy: publicar el sistema»). Mismo modelo que el
# sistema de seguridad ciudadana: el sitio completo sale a internet y lo que
# protege es el ingreso con tope de intentos y el segundo factor obligatorio.
# Por eso NO lleva filtro por red de origen.
inventario.municipalidadgraneros.cl {
    encode zstd gzip

    header {
        # La aplicación también la envía cuando sabe que la petición llegó por
        # https (TRUSTED_PROXIES); acá queda garantizada aunque no lo sepa.
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        -Server
    }

    # La telemetría de los PC acepta 16 KiB (config/inventario.php); con margen
    # para cabeceras, lo que pase de esto ni siquiera llega a PHP.
    @telemetria path /api/v1/activos/telemetria-pc
    request_body @telemetria {
        max_size 64KB
    }

    # El resto: el mismo techo que PHP (post_max_size, docker/php-seguridad.ini).
    request_body {
        max_size 24MB
    }

    # La app solo escucha en la loopback del servidor (docker-compose.prod.yml).
    # El WebSocket de Reverb entra por el mismo origen (/app/*): no hace falta
    # otro bloque.
    reverse_proxy 127.0.0.1:8000 {
        header_up X-Forwarded-For {client_ip}
        # Mientras un despliegue recrea el contenedor, Caddy reintenta en vez
        # de responder 502.
        lb_try_duration 30s
        lb_try_interval 250ms
    }

    log {
        output file /var/log/caddy/inventario.log {
            roll_size 20mb
            roll_keep 10
        }
    }
}
```

**`README-despliegue.md`** — reescribir SOLO estas partes (el resto se conserva, incluidas las frases que cobran
otros tests: «No abre puertos», `PRIVACIDAD_DISCO_EVIDENCIA=evidencia`, `privacidad:diagnostico`, la sección
«Migraciones: nunca solas»):

1. «Instalar el runner en el VPS»: la receta de isla, sin `useradd runner`, sin grupo `docker` y sin `svc.sh`:
   usuario `app-inventario` sin privilegios con casa en `/srv/app-inventario`, `loginctl enable-linger`, Docker
   **rootless**, runner en `~/actions-runner` registrado en `https://github.com/muni-graneros/inventario-graneros`
   con `--labels self-hosted,despliegue --name vps-municipal-inventario --unattended`, y **unidad de usuario**
   `~/.config/systemd/user/runner.service` con `Environment=DOCKER_HOST=unix:///run/user/%U/docker.sock`. Nunca
   lanzar `run.sh` desde una shell con credenciales en el entorno.
2. «Qué configurar en GitHub»: variables `RUTA_DESPLIEGUE=/srv/app-inventario/repo` (la última que se define: es el
   interruptor), `URL_SALUD=http://127.0.0.1:8000/up`, `RUTA_SECRETOS=/srv/app-inventario/secretos-graneros`,
   `APLICAR_MIGRACIONES=false`; y que la rama por defecto es `develop`, así que bajo `workflow_run` rige el
   `desplegar.yml` de `develop`. Sin placeholders `TU-ORGANIZACION` / `TU-SISTEMA`.
3. «Preparar el servidor la primera vez», con una subsección nueva `### Secretos de producción`: el entorno NO se
   edita a mano; sale de `secretos-graneros/inventario/produccion.enc.env` (SOPS + age) y
   `bin/materializar.sh inventario "$(pwd)"` escribe **los dos** archivos, `.env` (el que el compose monta en los
   contenedores) y `.env.host` (con el que Compose interpola); el despliegue lo repite en cada corrida y genera el
   ACL de Redis. Nombrar `DB_ROOT_PASSWORD`, `DB_DATABASE` y `DB_USERNAME` como obligatorias del compose, y agregar a
   la lista «lo que no puede quedar como viene»: `SESSION_SAME_SITE=lax` (o `strict`), `SESSION_HTTP_ONLY=true`,
   `SEGURIDAD_LIMITAR_INTENTOS` sin apagar, y `TRUSTED_PROXIES` con la dirección exacta desde la que Caddy llega al
   contenedor (sin ella todos los topes por IP caen en un mismo cubo y cualquiera puede agotarle el ingreso a todo el
   municipio).
4. El primer arranque manual: SIEMPRE los dos archivos de compose y el entorno:
   `docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml config >/dev/null` para
   validar, con `APP_IMAGE` y `OCR_IMAGE` exportadas. Se ELIMINAN `docker compose -f docker-compose.prod.yml up -d` y
   `migrate --seed`.
5. Subsección nueva `### Roles y primer administrador`: tras el primer despliegue,
   `db:seed --class=RolesSeeder --force`, `--class=OnboardingToursSeeder`, `--class=TourDelTerrenoSeeder`,
   `permission:cache-reset`, y `env:provision --skip-shield --admin-email=… --admin-name=…` con terminal interactiva
   (la contraseña se pregunta). Decir expresamente que **no** se siembra la estructura municipal: el mapeo
   recinto→dirección se carga cuando la DAF lo valide, con `env:provision --con-estructura` o
   `db:seed --class=EstructuraMunicipalSeeder --force`, y que sin él no se puede importar la planilla ni dar altas.
6. Sección nueva `## Caddy: publicar el sistema`: el sistema es público, sin VPN; el bloque está en
   `docs/caddy-publico.caddyfile` (incluirlo también dentro del README en un bloque de código); orden: respaldo del
   Caddyfile con fecha → agregar el bloque → `caddy validate --config /etc/caddy/Caddyfile` →
   `systemctl reload caddy` → `systemctl is-active caddy`; registro DNS público; y la lista de lo que protege una vez
   abierto (segundo factor obligatorio para todos los roles, topes de intentos, telemetría con token por equipo).
   Advertir que el puerto 8000 debe estar libre en la loopback del servidor (`ss -ltn`) antes de arrancar.
7. Sección «Respaldos previos al despliegue» (puede ir dentro de «Qué hace el despliegue, en orden»): volcado con
   `mariadb-dump` en `respaldos/` del checkout, modo 600, poda a 37 días; contiene datos personales.

**`CHANGELOG.md`:** bajo `## Sin publicar`, una subsección `### Fase 0 del primer despliegue` con una viñeta por
cambio de comportamiento (compose de producción, imagen del OCR, secretos materializados y ACL, respaldo con
`mariadb-dump`, `env:provision --con-estructura` y `DatabaseSeeder` por entorno, métodos de segundo factor, guardas
nuevas del arranque, 413 de la telemetría, plantilla de Caddy pública), y una línea «Al desplegar» con las variables
que el `.env` de producción debe traer (`DB_ROOT_PASSWORD`, `DB_DATABASE`, `DB_USERNAME`, `TRUSTED_PROXIES`).

**Test (nuevo, completo): `tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * La guía de despliegue era la del scaffold genérico: seguida al pie rompía la
 * isla (runner con el grupo docker, un compose inválido, `migrate --seed` que
 * cargaba el mapeo recinto→dirección) y dejaba al sistema detrás de nada. Estos
 * candados cobran lo que la guía y la plantilla de Caddy tienen que decir para
 * el sistema publicado en internet.
 */
function guiaDeDespliegue(): string
{
    return (string) file_get_contents(base_path('README-despliegue.md'));
}

function plantillaDeCaddy(): string
{
    return (string) file_get_contents(base_path('docs/caddy-publico.caddyfile'));
}

it('la guía ya no trae los restos del scaffold que rompen la isla', function (string $resto) {
    expect(str_contains(guiaDeDespliegue(), $resto))->toBeFalse("la guía todavía dice «{$resto}»");
})->with([
    'TU-ORGANIZACION',
    'TU-SISTEMA',
    'migrate --seed',
    'docker compose -f docker-compose.prod.yml',
    'usermod -aG docker',
    'svc.sh',
    'remote_ip',
]);

it('la guía explica los secretos materializados y los dos archivos de entorno', function () {
    expect(guiaDeDespliegue())->toContain('materializar.sh inventario')
        ->toContain('.env.host')
        ->toContain('DB_ROOT_PASSWORD')
        ->toContain('TRUSTED_PROXIES')
        ->toContain('SESSION_SAME_SITE')
        ->toContain('docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml');
});

it('la guía siembra roles sin cargar el mapeo recinto→dirección', function () {
    expect(guiaDeDespliegue())->toContain('db:seed --class=RolesSeeder --force')
        ->toContain('--con-estructura')
        ->toContain('env:provision --skip-shield');
});

it('la guía documenta la publicación por Caddy y apunta a la plantilla', function () {
    expect(guiaDeDespliegue())->toContain('docs/caddy-publico.caddyfile')
        ->toContain('caddy validate --config /etc/caddy/Caddyfile')
        ->toContain('Strict-Transport-Security')
        ->toContain('inventario.municipalidadgraneros.cl');
});

it('la plantilla de Caddy publica el sitio completo, con HSTS y sin filtro por red', function () {
    $plantilla = plantillaDeCaddy();
    $codigo = implode("\n", array_filter(
        explode("\n", $plantilla),
        static fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
    ));

    expect($codigo)->toContain('inventario.municipalidadgraneros.cl {')
        ->toContain('Strict-Transport-Security "max-age=31536000; includeSubDomains"')
        ->toContain('request_body @telemetria {')
        ->toContain('max_size 64KB')
        ->toContain('lb_try_duration');

    expect(str_contains($codigo, 'remote_ip'))->toBeFalse('la plantilla filtra por red de origen')
        ->and(substr_count($codigo, '{'))->toBe(substr_count($codigo, '}'));
});

it('la plantilla manda al mismo puerto de loopback que publica el compose de producción', function () {
    $compose = Yaml::parseFile(base_path('docker-compose.prod.yml'), Yaml::PARSE_CUSTOM_TAGS);
    $puertos = $compose['services']['app']['ports']->getValue();

    expect($puertos)->toHaveCount(1);
    expect(preg_match('/^127\.0\.0\.1:(\d+):8000$/', (string) $puertos[0], $coincidencia))->toBe(1);

    expect(plantillaDeCaddy())->toContain('reverse_proxy 127.0.0.1:'.$coincidencia[1].' {');
    expect(guiaDeDespliegue())->toContain('http://127.0.0.1:'.$coincidencia[1].'/up');
});

it('la ruta de la telemetría que limita la plantilla es la que existe', function () {
    expect((string) file_get_contents(base_path('routes/api/inventario-telemetria.php')))->toContain('telemetria-pc')
        ->and(plantillaDeCaddy())->toContain('@telemetria path /api/v1/activos/telemetria-pc');
});
```

**Verificación (literal):**

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/DiscoDeEvidenciaPrivadoTest.php tests/Feature/ReverbEnProduccionSinRootTest.php --colors=never
```

Salida esperada: ningún `FAIL`, código 0.

**Criterios de aceptación:** comando en verde; el README no promete nada que el compose o el workflow no cumplan.

## Tarea 10 — Producción no arranca sin proxies de confianza (auditoría de seguridad, hallazgo alto A1)

**Hallazgo (auditor-seguridad, 1-dic, sobre `26d35e5..18f2007`):** el sistema arranca en producción con
`TRUSTED_PROXIES` vacío (`app/Support/Seguridad/ProxiesDeConfianza.php:62-76` acepta la lista vacía;
`config/proxies.php:42-45`; `app/Support/Seguridad/ArranqueDeProduccion.php` no la revisa). Detrás de Caddy, todas las
peticiones llegan entonces con la MISMA dirección (la del proxy), y los topes por origen pasan a ser uno solo para
todo internet: un anónimo con 20 ingresos fallidos por minuto (`app/Filament/Pages/Auth/Ingresar.php:211-253`) deja
sin ingreso a todo el municipio, con 2 por minuto bloquea la recuperación (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:120`)
y con 30 por minuto frena la telemetría de todos los PC (`app/Http/Middleware/AutenticarTokenTelemetria.php:69-73`).
Con el sistema publicado en internet deja de ser un prerrequisito documentado y pasa a ser una guarda del arranque
(esto reemplaza lo que este plan decía en «Fuera de alcance»).

**Archivos:** `app/Support/Seguridad/ArranqueDeProduccion.php`, `config/proxies.php` (solo el comentario),
`.env.example` (solo el comentario de `TRUSTED_PROXIES`; la línea `TRUSTED_PROXIES=` queda igual),
`README-despliegue.md`, `CHANGELOG.md`, `tests/Feature/ArranqueDeProduccionTest.php`,
`tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`.

**Contrato:**

- `ArranqueDeProduccion::problemas(true)` agrega un problema cuyo texto contiene `TRUSTED_PROXIES` cuando
  `config('proxies.confiables')` no es un arreglo con al menos una cadena no vacía (después de `trim`). El texto
  explica el porqué (sin proxies de confianza todo internet comparte una sola dirección y cualquiera puede agotarle
  el ingreso a todos) y no imprime el valor. Va en un método privado nuevo `problemasDeLosProxies(): array`
  (`@return list<string>`), sumado en `problemas()`. El docblock de la clase gana su viñeta y la frase final pasa a
  decir que el FORMATO de los proxies lo sigue vigilando `ProxiesDeConfianza` y que acá se exige que haya alguno.
- `ProxiesDeConfianza` **no se toca** (sigue rechazando comodines y rangos anchos).
- Comentarios de `config/proxies.php` y de `.env.example`: dejan de decir que vacío es aceptable en producción; dicen
  que en producción el arranque lo exige y remiten a README-despliegue.md, «Proxies de confianza».
- `README-despliegue.md`, subsección nueva `### Proxies de confianza` dentro de «Preparar el servidor la primera
  vez»: qué es; que con Docker rootless **nunca es `127.0.0.1`** (el contenedor no ve la loopback del servidor sino
  la dirección desde la que Docker le entrega la conexión, normalmente la puerta de enlace de la red del compose);
  cómo obtenerla sin adivinar: `docker network inspect <red del compose> --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'`
  y confirmarla con la dirección de origen que registra el contenedor de la app ante una petición a `/up` hecha por
  Caddy; que va la dirección exacta (o una subred acotada), se carga en `secretos-graneros` y se redespliega; y que
  sin ella producción no arranca y el despliegue se detiene con el mensaje que nombra la variable.
- `CHANGELOG.md`: una viñeta en la subsección de la Fase 0.

**Adaptación de `tests/Feature/ArranqueDeProduccionTest.php`:**

- `configuracionDeProduccionSana()` gana (antes de `app.url`): `config()->set('proxies.confiables', ['172.30.0.1']);`
- el dataset de «en producción no arranca con una configuración insegura» gana, al final:

  ```php
      // Detrás del proxy, sin proxies de confianza todo internet es una sola dirección.
      'sin proxies de confianza' => ['proxies.confiables', [], 'TRUSTED_PROXIES'],
      'proxies de confianza nulos' => ['proxies.confiables', null, 'TRUSTED_PROXIES'],
      'proxies de confianza en blanco' => ['proxies.confiables', ['', '  '], 'TRUSTED_PROXIES'],
  ```

- y este test nuevo al final del archivo:

  ```php
  it('fuera de producción la lista de proxies vacía no detiene nada', function () {
      config()->set('proxies.confiables', []);

      expect(ArranqueDeProduccion::problemas(false))->toBe([]);
  });
  ```

**Adaptación de `tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`:** agregar al final:

```php
it('la guía explica cómo obtener el proxy de confianza y que no es la loopback', function () {
    expect(guiaDeDespliegue())->toContain('### Proxies de confianza')
        ->toContain('docker network inspect')
        ->toContain('nunca es `127.0.0.1`');
});
```

**Verificación (literal):**

```
~/bin/carga-segura inv-fase0-t10 -- tools/dev/test-aislado.sh fase0 tests/Feature/ArranqueDeProduccionTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/HigieneDeDespliegueTest.php
```

Salida esperada: ningún `FAIL`, código 0. (Rojo previo esperado: los tres casos nuevos del dataset y el del README.)

**Criterios de aceptación:** comando en verde; fuera de producción nada cambia; `.env.example` conserva la línea
`TRUSTED_PROXIES=`.

## Tarea 11 — Quién puede ejecutar en el servidor y qué guarda el registro de Caddy (auditoría: A2 mitigación, M3)

**Hallazgos (auditor-seguridad):**

- **A2 (alto, el control real está FUERA del repositorio):** el runner con etiqueta `despliegue` es de repositorio y
  atiende cualquier workflow de cualquier rama que lo pida (`.github/workflows/desplegar.yml`, `runs-on` del job
  `desplegar`); bajo `workflow_run` rige el `desplegar.yml` de `develop`; y el despliegue ejecuta
  `bin/materializar.sh` tal como esté en `origin/HEAD` del repositorio de secretos. Quien pueda empujar una rama
  ejecuta código en el servidor de producción. En el repositorio solo cabe: pasar el job por un environment (para que
  César le ponga revisor obligatorio), un candado que impida que otro workflow versionado pida ese runner, y decirlo
  sin adornos en la guía. La solución de fondo (despliegue iniciado por el servidor, o runner sin secretos) es una
  decisión de César y queda fuera de este plan.
- **M3 (medio):** la plantilla de Caddy registra la URL completa; el enlace de recuperación de contraseña lleva
  `token` y `email` en la consulta, y el registro solo rota por tamaño (`docs/caddy-publico.caddyfile`, bloque `log`).

**Archivos:** `.github/workflows/desplegar.yml`, `docs/caddy-publico.caddyfile`, `README-despliegue.md`,
`CHANGELOG.md`, `tests/Feature/DespliegueEntraAlRegistroTest.php`, `tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`.

**Cambios exactos:**

- `.github/workflows/desplegar.yml`, job `desplegar`: agregar `environment: produccion` (después del `if:`), con un
  comentario: el job corre dentro de la isla de producción; el environment es donde se configura en GitHub el
  revisor obligatorio; con `develop` como rama por defecto, la regla de ramas del environment tiene que admitir
  `develop` además de `main`, porque los `workflow_run` llegan con esa referencia.
- `docs/caddy-publico.caddyfile`: el bloque `log` pasa a ser EXACTAMENTE:

  ```caddy
      log {
          output file /var/log/caddy/inventario.log {
              roll_size 20mb
              roll_keep 10
              # Retención por tiempo, no solo por tamaño: el registro lleva
              # direcciones IP, que son dato personal.
              roll_keep_for 720h
          }
          # El enlace de recuperación de contraseña trae el token y el correo en
          # la consulta: sin esto quedarían escritos en el registro del servidor.
          format filter {
              wrap json
              fields {
                  request>uri query {
                      replace token REDACTADO
                      replace email REDACTADO
                  }
              }
          }
      }
  ```

  y la copia del bloque dentro de `README-despliegue.md` se actualiza igual.
- `README-despliegue.md`, sección nueva `## Quién puede ejecutar código en el servidor` (después de «Qué configurar
  en GitHub»), que diga sin suavizar: (1) el runner de la isla ejecuta cualquier workflow de cualquier rama que pida
  `[self-hosted, despliegue]`, así que permiso de escritura en el repositorio equivale a ejecutar código en
  producción con los secretos de la isla a mano; (2) lo mismo vale para el repositorio de secretos, cuyo
  `bin/materializar.sh` se ejecuta en cada despliegue; (3) lo que hay que configurar en GitHub, a mano y por César:
  environment `produccion` con revisor obligatorio y regla de ramas `main` y `develop`, y acotar quién puede empujar
  ramas; (4) que eso reduce el riesgo pero no lo elimina, y que la salida de fondo es un despliegue iniciado por el
  servidor que solo aplique imágenes verificadas de `main`. Y en «Caddy: publicar el sistema», una línea que diga que
  el registro redacta `token` y `email`, que se conserva 30 días y que la plantilla hay que validarla con
  `caddy validate` antes de recargar (la sintaxis del filtro depende de la versión de Caddy del servidor).
- `CHANGELOG.md`: una viñeta en la subsección de la Fase 0.

**Tests (completos). En `tests/Feature/DespliegueEntraAlRegistroTest.php`, al final:**

```php
it('el job que instala pasa por el environment de producción', function () {
    expect(flujoDeDespliegue()['jobs']['desplegar']['environment'] ?? null)->toBe('produccion');
});

it('ningún otro workflow versionado pide el runner que vive en el servidor', function () {
    $piden = [];

    foreach (glob(base_path('.github/workflows/*.y*ml')) ?: [] as $ruta) {
        foreach ((array) (Yaml::parseFile($ruta)['jobs'] ?? []) as $job) {
            $donde = $job['runs-on'] ?? [];

            if (in_array('despliegue', is_array($donde) ? $donde : [(string) $donde], true)) {
                $piden[] = basename($ruta);
            }
        }
    }

    // Un candado dentro del repositorio no frena una rama nueva con su propio
    // workflow: eso se controla en GitHub (README-despliegue.md, «Quién puede
    // ejecutar código en el servidor»). Esto solo evita que entre uno por descuido.
    expect(array_values(array_unique($piden)))->toBe(['desplegar.yml']);
});
```

**En `tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`, al final:**

```php
it('el registro de Caddy no guarda el token ni el correo de la recuperación y tiene retención por tiempo', function () {
    expect(plantillaDeCaddy())->toContain('format filter {')
        ->toContain('request>uri query {')
        ->toContain('replace token REDACTADO')
        ->toContain('replace email REDACTADO')
        ->toContain('roll_keep_for 720h');

    expect(guiaDeDespliegue())->toContain('replace token REDACTADO');
});

it('la guía dice sin rodeos quién puede ejecutar código en el servidor', function () {
    expect(guiaDeDespliegue())->toContain('## Quién puede ejecutar código en el servidor')
        ->toContain('environment `produccion`')
        ->toContain('revisor obligatorio');
});
```

**Verificación (literal):**

```
php -d memory_limit=1G vendor/bin/pest tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/WorkflowRunRamaRealTest.php --colors=never
```

Salida esperada: ningún `FAIL`, código 0.

**Criterios de aceptación:** comando en verde; el workflow sigue siendo YAML válido.

## Verificación final (la corre el arquitecto, no el constructor)

Registrada con `verificar.sh inv-fase0-despliegue final '<comando>'`:

- `~/bin/carga-segura inv-fase0-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel 8, completo);
- `~/bin/carga-segura inv-fase0-suite -- tools/dev/test-aislado.sh fase0` (suite completa en contenedor);
- `bats tests/scripts/compose-produccion.bats`;
- los comandos de host de las tareas 2, 3, 4 y 9;
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Tocar el VPS, el Caddyfile real, DNS, runners, variables o secretos de GitHub, `secretos-graneros`.
- `git push`, PR, merge, release, tag.
- H10–H23 del informe del primer despliegue que no estén arriba: espera de salud con techo en vez de `--wait`,
  `cache:clear` → `permission:cache-reset`, reinicio del worker con el mismo SHA, recreación al cambiar solo
  secretos, environment `produccion` con revisor, validación de `URL_SALUD`, healthcheck de `db` (PR #10),
  cambio del puerto 8000, `DB_ROOT_PASSWORD` en `.env.example`, limpieza del paquete `-ocr` en `limpieza-ghcr.yml`.
- Los hallazgos medios y bajos de la auditoría que no están en las tareas 10 y 11 (secretos de más en el `.env` de
  las apps, tope por cuenta sin escalar e IPv6 por /64, limpieza del guion del ACL y del volcado, Reverb abierto,
  cadena de suministro del runner): van al informe para decisión de César.
- El despliegue iniciado por el servidor o el runner sin secretos (fondo del hallazgo A2).
- CSP con nonce en `/admin`: Filament exige `'unsafe-inline'`/`'unsafe-eval'` (igual que el sistema de seguridad
  ciudadana; lo fija `tests/Feature/PoliticaDeContenidoTest.php`).
- Tests de 429 para los limitadores que hoy no lo tienen (`ocr-activos`, el general de terreno, `/inventario/*`,
  documentos, passkey): los topes existen; queda como deuda de pruebas.
- El campo «Responsable de la sala» que la PWA guarda en el teléfono, los roles mínimos y cualquier cambio de
  permisos.
- Cualquier refactor, renombre o «mejora» que no esté pedida en una tarea.

PLAN_LISTO
