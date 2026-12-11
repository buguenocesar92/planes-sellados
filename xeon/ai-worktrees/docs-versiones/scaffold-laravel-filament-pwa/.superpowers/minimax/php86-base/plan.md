# Plan php86-base: imagen base municipal sobre PHP 8.6 (FrankenPHP 1.14.0) y Redis por predis

## Diagnóstico
- Base: `docker/base/docker-bake.hcl` (grupo `default` línea 24: `php85`, `php84`), `docker/base/php-runtime/Dockerfile`
  (ARG por defecto = PHP 8.5, receta go-jose con `FrankenPHP v1.13.6` fijo en el `-ldflags` y `RUN install-php-extensions pdo_mysql pcntl opcache redis zip gd intl`),
  `docker/base/php-runtime/smoke.sh` (exige `redis` y `FrankenPHP v1.13.6`), `tools/dev/imagen-base.sh` (`variantes`, `imagen_de`, `php_de` solo conocen php85/php84),
  `.github/workflows/imagen-base.yml` (job `publicar` exige exactamente 2 imágenes), `tests/Feature/ImagenBaseTest.php`, `docs/IMAGEN-BASE.md`,
  fixtures `tests/Fixtures/imagen-base/metadata-bake*.json`.
- Decisión de César, ya tomada: la base nueva es FrankenPHP **1.14.0** con PHP **8.6.0** ZTS, etiqueta fija. FrankenPHP 1.14.0 sigue enlazando go-jose v3.0.5
  (`caddy/go.mod:73`), así que el parche de go-jose se mantiene con la misma receta.
- Referencias verificadas (Docker Hub, 2026-11-28):
  - builder: `dunglas/frankenphp:1.14.0-builder-php8.6.0-alpine@sha256:6a4ec18989b6189b236ccbd572130379f836d31f2439afbed5ab1e8801993452`
  - runtime: `dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:0b1a04c35c52056de21f09983a01d7bdfe0c16ee7e66b2f9c238a0c8688e6469`
- La imagen oficial 8.6 ya NO trae `mbstring` ni PECL. **Sin phpredis** en la imagen 8.6 (no hay release estable; ninguna extensión RC va a producción): el cliente Redis es predis.
- Las bases php85 y php84 NO cambian de contenido (los sistemas aún no migrados siguen usándolas). La 8.6 se AÑADE.
- La app: `config/database.php` no existe en el scaffold (Laravel 13 usa el del framework), por lo que `REDIS_CLIENT` solo se controla por entorno. No hay `PDO::MYSQL_ATTR_SSL_CA` en el repo (grep vacío).
- `config/session.php` ya fija `http_only` y `same_site` por entorno con default explícito `lax`; las sesiones NATIVAS (ini) en cambio no.
- El `FROM` del `Dockerfile` raíz apunta a la base 8.5 ya publicada: NO se toca (no hay imagen 8.6 publicada; publicar no es de este carril).
- `composer.lock` NO se toca en este plan: dev-48 hace el bump de Laravel 13.44.1 / Filament 5.12.0 en `bugfix/claude-laravel-13441-20261128`; el lock de predis se regenera después de traer esa rama.

## Patrones de diseño (Refactoring Guru)
No aplica patrón nuevo: es configuración (HCL, Dockerfile, shell). La variación entre versiones de PHP se resuelve con ARG de build (Parameterize), no con ramas de código.

## Tarea 1: Dockerfile parametrizado y target php86
Archivos: `docker/base/php-runtime/Dockerfile`, `docker/base/docker-bake.hcl`.
1. Dockerfile: añadir `ARG FRANKENPHP_VERSION=v1.13.6`, `ARG PHPREDIS=1`, `ARG EXTRA_EXTENSIONS=""` (los defaults reproducen EXACTAMENTE la receta actual).
   La etapa `frankenphp-parcheado` redeclara `ARG FRANKENPHP_VERSION` y usa `CustomVersion=FrankenPHP ${FRANKENPHP_VERSION} PHP $PHP_VERSION Caddy`.
   La etapa final redeclara los ARG que use. El RUN de extensiones pasa a:
   `exts="pdo_mysql pcntl opcache zip gd intl ${EXTRA_EXTENSIONS}"; if [ "${PHPREDIS}" = "1" ]; then exts="${exts} redis"; fi; install-php-extensions ${exts}` (con `set -eu`).
   Actualizar los comentarios (LABEL y cabecera) para decir que hay variantes 8.6 / 8.5 / 8.4 y que el go-jose se quita cuando FrankenPHP deje de enlazar go-jose v3 <= 3.0.5 (conservar la frase `QUITAR ... cuando`).
2. Bake: añadir `target "php86"` con los dos digests de arriba (builder y runtime), `FRANKENPHP_VERSION = "v1.14.0"`, `PHPREDIS = "0"`, `EXTRA_EXTENSIONS = "mbstring"`,
   tag `${REGISTRY}/muni-php-runtime:1.14.0-php8.6-${TAG}`, mismas `labels`, `context`, `platforms`. Añadir `php86` al grupo `default` (queda `["php86", "php85", "php84"]`).
   Los targets php85 y php84 pasan `FRANKENPHP_VERSION = "v1.13.6"` y `PHPREDIS = "1"` explícitos.
3. Tests en `tests/Feature/ImagenBaseTest.php` (escribir primero, ver rojo):
   - el test de extensiones: la base declara `pdo_mysql pcntl opcache zip gd intl` en el `exts=` del RUN, tiene el condicional `PHPREDIS` que agrega `redis`, y `EXTRA_EXTENSIONS`; los paquetes apk siguen exigidos.
   - el test del Dockerfile: `CustomVersion=FrankenPHP ${FRANKENPHP_VERSION} PHP $PHP_VERSION Caddy` reemplaza al texto con v1.13.6 fijo; los ARG por defecto de PHP 8.5 y todo lo demás siguen igual.
   - el test del bake: añadir `php86` al arreglo `$esperados` (builder/runtime/etiqueta de arriba) y `->toContain('target "php86"')`; el bloque php86 contiene `PHPREDIS`, `"0"`, `mbstring`, `v1.14.0`; el grupo default lista los tres.
Aceptación: `docker buildx bake -f docker/base/docker-bake.hcl --print php86` sale 0 y muestra los dos digests; `./vendor/bin/pest tests/Feature/ImagenBaseTest.php` en verde.
Verificación: `docker buildx bake -f docker/base/docker-bake.hcl --print php86 >/dev/null && ./vendor/bin/pest tests/Feature/ImagenBaseTest.php tests/Unit/ImagenesFijadasTest.php tests/Unit/VersionDeFrankenPHPTest.php tests/Unit/AppUsaBaseMunicipalCorregidaTest.php`

## Tarea 2: sesiones nativas explícitas, smoke y script de la base
Archivos: `docker/base/php-runtime/99-security-cve-2026-126714.ini`, `docker/base/php-runtime/smoke.sh`, `tools/dev/imagen-base.sh`.
1. `.ini`: añadir `session.cookie_httponly = 1` y `session.cookie_samesite = Lax` (PHP 8.6 los cambia por defecto; se dejan explícitos para no depender del default, MFA y SSO incluidos). Comentario que lo diga.
   Actualizar el test `la base endurece las sesiones nativas`: la lista exacta pasa a SEIS directivas (las cuatro de siempre + estas dos, en ese orden al final) y el smoke debe mencionar `session.cookie_httponly` y `session.cookie_samesite`.
2. `smoke.sh`: firma `smoke.sh <imagen> <php> [frankenphp]` (tercer argumento opcional, por defecto `1.13.6`). La comprobación de FrankenPHP usa ese valor (`FrankenPHP v${frankenphp}`), exportado al contenedor.
   Si la versión de PHP pedida empieza por `8.6.`: exigir `mbstring` cargada, `redis` NO cargada (la base 8.6 no lleva phpredis) y `PHP_ZTS` = 1 (`php -r 'echo PHP_ZTS;'`). Para 8.5 y 8.4: exigir `redis` como hoy (y `mbstring`, que ya viene). Añadir comprobación de `session.cookie_httponly`=`1` y `session.cookie_samesite`=`Lax` en todas las variantes.
   El texto de uso dice `<8.6.0|8.5.13|8.4.28>`. Conservar los textos que `ImagenBaseTest` busca (`frankenphp build-info`, el pseudo-versión go-jose, `=>`, `cap_net_bind_service`, el `for bin in ... go ... gcc ... make`, y la cadena `FrankenPHP v` — ajustar el test que hoy busca `FrankenPHP v1.13.6` para que busque `frankenphp version | grep` con la variable).
3. `imagen-base.sh`: `variantes` por defecto `php86 php85 php84`; `imagen_de php86` = `${REGISTRY}/muni-php-runtime:1.14.0-php8.6-${TAG}`; `php_de php86` = `8.6.0`; nueva función `frankenphp_de` (php86 → `1.14.0`, php85/php84 → `1.13.6`) que `probar` pasa como tercer argumento a smoke; mensaje de uso con `[php86|php85|php84]`.
Aceptación: `bash -n tools/dev/imagen-base.sh docker/base/php-runtime/smoke.sh`; `bash tools/dev/imagen-base.sh build php86` y `bash tools/dev/imagen-base.sh smoke php86` terminan en `SMOKE_OK ghcr.io/muni-graneros/muni-php-runtime:1.14.0-php8.6-local`; `smoke php85` y `smoke php84` siguen en verde solo si la imagen ya está construida (no es obligatorio construirlas: su contenido no cambia, y `bake --print php85 php84` debe seguir sin diferencias salvo los dos ARG nuevos).
Verificación: `bash -n tools/dev/imagen-base.sh && bash -n docker/base/php-runtime/smoke.sh && ./vendor/bin/pest tests/Feature/ImagenBaseTest.php`

## Tarea 3: workflow, fixtures y documentación de la base
Archivos: `.github/workflows/imagen-base.yml`, `tests/Fixtures/imagen-base/metadata-bake.json`, `tests/Fixtures/imagen-base/metadata-bake-sin-digest.json`, `tests/Feature/ImagenBaseTest.php`, `tools/dev/digests-bake.php` (solo el comentario de cabecera), `docs/IMAGEN-BASE.md`.
1. Workflow: el job `publicar` espera 3 imágenes (`-ne 3`, mensajes con 3). NO cambiar permisos, disparadores ni pins. Comentario del bake: «(php86, php85, php84)».
2. Fixtures: añadir el target `php86` (image.name `ghcr.io/muni-graneros/muni-php-runtime:1.14.0-php8.6-local`, digest `sha256:` + 64 `c`) al fixture completo; en el de «sin digest» el php86 también con digest válido (la prueba sigue verificando que falla por php84 y que `stderr` nombra php84).
   Actualizar el test del lector de digests: la salida contiene también la línea de php86.
3. Doc: `docs/IMAGEN-BASE.md` — la sección «## Qué trae» dice FrankenPHP 1.14.0 / PHP 8.6.0 (ZTS) y FrankenPHP 1.13.6 con PHP 8.5.13 o 8.4.28; extensiones: `pdo_mysql`, `pcntl`, `opcache`, `zip`, `gd`, `intl` en todas, `mbstring` explícita en la 8.6, `redis` (phpredis) solo en 8.5/8.4. Nueva sección «## PHP 8.6» corta: sin phpredis (el cliente es predis, `REDIS_CLIENT=predis`), sin pcov (la cobertura usa Xdebug solo en el job de cobertura), imagen oficial siempre ZTS, sesiones nativas con los defaults de 8.6 fijados explícitos. La sección «Qué trae» debe seguir conteniendo `1.13.6` y `PHP 8.5.13 o 8.4.28` y no `1.13.5` ni `8.5.12` (lo exige el test existente); el test se amplía para exigir también `1.14.0` y `8.6.0`.
Aceptación y verificación: `./vendor/bin/pest tests/Feature/ImagenBaseTest.php tests/Feature/HigieneDeWorkflowsTest.php`

## Tarea 4: Redis por predis en el scaffold
Archivos: `composer.json` (solo `require`), `.env.example`, `docker-compose.yml`, `phpunit.xml`, `app/Console/Commands/Doctor.php` (solo si hace falta), tests nuevos/ajustados.
1. `composer.json`: `"predis/predis": "^3.8"` en `require` (orden alfabético, entre `muni-graneros/laravel-muni-ui` y `sentry/sentry-laravel`). NO regenerar `composer.lock` (se hace tras traer la rama de dev-48; dejarlo anotado en el informe).
2. `.env.example`: `REDIS_CLIENT=predis` junto a `REDIS_HOST`, con un comentario de por qué (PHP 8.6 sin phpredis estable). `docker-compose.yml`: `- REDIS_CLIENT=predis` en los TRES servicios que hoy declaran `REDIS_HOST=redis` (líneas ~47, ~95, ~146). `phpunit.xml`: `<env name="REDIS_CLIENT" value="predis" force="true"/>` junto a las demás.
3. Doctor (`checkRedis`): si `config('database.redis.client')` es `predis`, el mensaje de éxito dice `conectado (predis)`; si es `phpredis` y `extension_loaded('redis')` es false, falla con un mensaje claro. Mantener el resto.
4. Tests (escribir primero, ver rojo):
   - `tests/Feature/RedisConPredisTest.php`: (a) `config('database.redis.client')` es `predis` bajo la suite; (b) `.env.example` declara `REDIS_CLIENT=predis`; (c) los tres servicios del compose lo declaran (contar ocurrencias = 3); (d) `composer.json` requiere `predis/predis`; (e) la clase `Predis\Client` existe — SOLO si el paquete está instalado (`class_exists`), de lo contrario `markTestSkipped` con el motivo «falta composer install tras el bump»; (f) si hay un Redis alcanzable (`REDIS_HOST` responde en 2 s) un `Cache::store('redis')->put/get` y `Redis::connection()->ping()` funcionan con predis y una cola `Queue::connection('redis')` encola y la saca; si no hay Redis, `skip` con el motivo.
   - Ajustar `tests/Feature/EnvExampleCompletoTest.php` solo si falla por la variable nueva.
Aceptación: el archivo nuevo en rojo antes de los cambios y en verde después (los casos (e) y (f) pueden quedar `skipped` por falta de predis instalado o de Redis, lo que se reporta tal cual).
Verificación: `./vendor/bin/pest tests/Feature/RedisConPredisTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/DockerComposeDesarrollo* tests/Unit/DockerComposeDesarrolloTest.php`

## Tarea 5: suite y verificación final
Sin código nuevo. Correr la suite Pest completa (`php -d memory_limit=1G ./vendor/bin/pest`) y `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y anotar los resultados. Si algo del código de las tareas 1-4 falla, corregir ahí. NO tocar tests ajenos para ponerlos en verde: un fallo preexistente (que también falle en `origin/develop`) se reporta, no se esconde.

## Fuera de alcance
- `composer.lock`, versiones de Laravel/Filament/shield (dev-48), `Dockerfile` raíz de la app (su FROM sigue en la base 8.5 publicada; pcov se mantiene ahí), `ci.yml` (el job de pruebas sigue en 8.5: `composer install` con dev no resuelve en 8.6 por `brianium/paratest`, se documenta en el informe), publicación de imágenes, tags, push, main.
- No usar `--ignore-platform-req=php` en ningún archivo ni script.
- No tocar los targets php85/php84 más allá de los dos ARG explícitos; no cambiar sus digests.

PLAN_LISTO
