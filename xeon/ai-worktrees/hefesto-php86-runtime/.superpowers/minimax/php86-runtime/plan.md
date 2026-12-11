# Plan php86-runtime: la imagen base de Hefesto pasa a PHP 8.6 (8.5 en paralelo)

Repo: hefesto-scaffold (Hefesto, cuenta personal). Worktree `/home/cesar/ai-worktrees/hefesto-php86-runtime`,
rama `feature/php86-runtime` desde `origin/develop` (a62d497). Decisión de César del 2026-11-28.

Referencias (solo lectura, no se modifican): `~/Dev/reports/personal/php86-{evaluacion,investigacion,prueba}-hefesto.md`
y la evaluación previa en `~/ai-worktrees/php86-hefesto-runtime` (rama local `feature/evaluar-php86`, 8759a9d), que probó
la base 8.6 compilando phpredis 6.4.0RC1 y pcov master a mano. **Este plan NO hace eso**: nada de RC ni de ramas en producción.

## Decisiones (de César y del arquitecto)

1. **PHP 8.6 por defecto en lo nuevo.** `docker/base/php-runtime/Dockerfile` pasa a FrankenPHP 1.14.0 / PHP 8.6.0 (alpine,
   por digest) y el `Dockerfile` raíz (el que viaja a cada proyecto generado) también.
2. **Sin phpredis ni pcov en 8.6.** phpredis solo tiene 6.4.0RC1 con soporte para 8.6 y pcov no tiene release. Redis va por
   **predis** (paquete de Composer; lo agrega el carril `deps-ultimo`, junto con `REDIS_CLIENT` configurable). Las imágenes
   8.6 fijan `ENV REDIS_CLIENT=predis`, porque sin phpredis el cliente por defecto de Laravel (`phpredis`) no puede funcionar.
3. **mbstring explícita** en `install-php-extensions`: las imágenes oficiales de PHP 8.6 ya no la traen.
4. **8.5 como etiqueta paralela durante la transición: sí.** Se publica del mismo repositorio de imágenes con sufijo:
   `ghcr.io/buguenocesar92/hefesto-php-runtime:AAAA.MM` y `:AAAA.MM-php8.6` (8.6, por defecto) y `:AAAA.MM-php8.5`
   (8.5.13 / FrankenPHP 1.13.6, la base actual intacta, con phpredis y pcov estables). Vive en
   `docker/base/php-runtime/Dockerfile.php85` con un `QUITAR este archivo … cuando` explícito.
5. **Cobertura: ninguna en 8.6.** El CI ya corre con `coverage: none` en todas las patas; no se agrega Xdebug a ninguna imagen
   (nunca en producción). `make cobertura` y `make mutacion` avisan con un mensaje claro si la imagen no trae pcov ni Xdebug.
6. **phpstan_turbo:** lo carga PHPStan solo desde `vendor/phpstan/phpstan/turbo-ext/`; en 8.6 avisa que no inicializa y
   sigue sin él (rc 0 en la prueba). El CI no lo carga a mano ni condiciona PHPStan a él; queda documentado.
7. **CI:** el job `tests` de `ci.yml` (scaffold y proyectos generados) corre con matriz `php: 8.6, 8.5`. El resto de los
   workflows queda en 8.5 durante la transición (ver «Fuera de alcance»).
8. **`composer.json`**: `"php": "^8.4"` ya admite 8.6. **No se toca** (`composer.json`/`composer.lock` son del carril deps-ultimo).

### Dependencia de integración (para quien fusione)

Esta rama **se fusiona después de `deps-ultimo`** (predis + `REDIS_CLIENT`). Sin predis, la imagen 8.6 no tiene cliente de
Redis y la pata 8.6 del CI puede fallar en lo que toque Redis. El constructor de este carril no agrega predis.

### Coordinación con otros carriles

- `wcag-ci` también toca `.github/workflows/ci.yml` (job `e2e`). Este plan solo toca el job `tests` (líneas 23-28 y el paso
  «Setup PHP» 86-93) y no toca `e2e`. Cualquier conflicto se resuelve conservando lo de wcag-ci en `e2e`.
- No se tocan archivos de los carriles observabilidad, registro-21719, propagacion ni deps-ultimo, ni `CHANGELOG.md`
  (lo comparten todos; la entrada se agrega al integrar).

## Re-plan 29-nov (tras `bloqueo.md`)

El adjunto `adjuntos/ImagenDeLaAppPhp86Test.php` venía sin el formato de Pint (línea 92, comillas dobles con
escapes). Era un defecto del plan: el arquitecto lo reemitió ya formateado y ahora es idéntico byte a byte a
`tests/Feature/ImagenDeLaAppPhp86Test.php`. Los otros adjuntos PHP pasan Pint sin cambios. No hay código que
cambiar por esto. Lo único pendiente es **volver a registrar con `verificar.sh`, con el comando literal de antes**,
las verificaciones que quedaron en rojo: el `cmp` de la Tarea 3 (paso 4) y el `cmp` de los cuatro adjuntos de la
verificación final (paso 5), más el `pint --test` del paso 3 final. No se edita ningún adjunto ni se borra
`verificacion.txt`. El bloqueo anterior quedó archivado en `bloqueo-1-resuelto.md`.

## Diagnóstico

- `docker/base/php-runtime/Dockerfile:14` y `:28`: FrankenPHP 1.13.6 / PHP 8.5.13 por digest; `:43`
  `install-php-extensions pdo_mysql pdo_pgsql pcntl opcache redis zip gd intl pcov`; `:48` `pcov.enabled=0`. Sin mbstring
  explícita (en 8.6 no viene en la imagen oficial).
- `docker/base/php-runtime/smoke.sh:11-14,68`: exige `redis` y `pcov`, PHP `8.5` y `FrankenPHP v1.13.6`, todo fijo.
- `docker/base/docker-bake.hcl:98-110`: un solo target `php-runtime` con etiqueta `hefesto-php-runtime:${TAG}`.
- `tools/dev/base-images.sh:9,22,37-68`: `TODAS=(php-runtime kernel-build data-runtime)`; el humo busca
  `docker/base/<imagen>/smoke.sh`; el segundo escaneo (`--pkg-types library`, `:60-66`) solo mira `php-runtime:local`.
- `.github/workflows/base-images.yml:69-70` matriz `imagen: [php-runtime, kernel-build, data-runtime]`; `:106,108`
  `tag=$TAG` y `nombre=…/hefesto-$IMAGEN` (con un target `php-runtime-php85` saldría un repositorio GHCR distinto).
- `Dockerfile` (raíz, viaja a los proyectos): `:16` la etapa `vendor` instala `redis`; `:165,174,178` FrankenPHP 1.13.6 /
  PHP 8.5.13; `:197-211` `install-php-extensions … redis … pcov` con comentarios DENTRO de la continuación de la `RUN`.
- `Makefile:118-126` (`cobertura`) y `:127-152` (`mutacion`): `php -d pcov.enabled=1`; sin pcov fallan con un error
  críptico de Pest («No code coverage driver available»).
- `.github/workflows/ci.yml:23-28` job `tests` sin matriz; `:86-93` `setup-php` con `php-version: '8.5'` y
  `extensions: … redis …`, `coverage: none`; `:156-157` PHPStan.
- `tests/Generador/ImagenesBaseTest.php:88,119,123,131,148,232`: fijan 8.5.13/1.13.6, redis y pcov en la base.
- `docs/IMAGENES-BASE.md:8,25-26`: describen la base como «FrankenPHP 8.5».
- Ya generales y que siguen valiendo con 1.14.0/8.6.0 (no se tocan): `tests/Feature/FrankenphpParcheadoTest.php`,
  `tests/Feature/HigieneDeDespliegueTest.php:259-300`, `tools/auditar.sh:141-150`.
- Imágenes ya verificadas (pull por `mirror.gcr.io`, mismos digests que Docker Hub, en caché local):
  `dunglas/frankenphp:1.14.0-builder-php8.6.0-alpine@sha256:6a4ec18989b6189b236ccbd572130379f836d31f2439afbed5ab1e8801993452`
  y `dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:0b1a04c35c52056de21f09983a01d7bdfe0c16ee7e66b2f9c238a0c8688e6469`.
  FrankenPHP 1.14.0 todavía enlaza go-jose v3.0.5: el parche de go-jose se conserva (la evaluación lo compiló y pasó el humo).
- El `smoke.sh` adjunto ya se probó contra las imágenes de la evaluación: `php85-eval/hefesto-runtime:local 8.5` →
  `SMOKE_OK php-runtime PHP 8.5`; `php86-eval/hefesto-runtime:local 8.6` → falla con «la extension redis no va en la imagen
  PHP 8.6» (esa imagen trae la RC: es el rechazo correcto).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de versiones y de configuración (Dockerfile, bake, matriz
  de CI, script de humo con un `case` de dos ramas); no hay jerarquía de objetos ni tres casos de variación en código PHP.

## Tarea 1: base php-runtime 8.6 por defecto y 8.5 en paralelo

Archivos:
- `tests/Generador/ImagenesBaseTest.php` ← **copia literal** de `.superpowers/minimax/php86-runtime/adjuntos/ImagenesBaseTest.php`
  (reemplaza el archivo entero; es el test de aceptación, escrito primero).
- `docker/base/php-runtime/smoke.sh` ← **copia literal** de `.superpowers/minimax/php86-runtime/adjuntos/smoke.sh` (modo 0755).
- `docker/base/php-runtime/Dockerfile.php85` (nuevo): el `docker/base/php-runtime/Dockerfile` actual **tal cual**
  (`git show HEAD:docker/base/php-runtime/Dockerfile`), más, en la cabecera, estas líneas de comentario:
  ```
  # ETIQUETA PARALELA DE TRANSICIÓN: hefesto-php-runtime:AAAA.MM-php8.5 (target php-runtime-php85 del bake).
  # La base por defecto es PHP 8.6 (Dockerfile de esta carpeta). Esta se mantiene mientras haya sistemas en 8.5.
  # QUITAR este archivo (y su target en docker-bake.hcl y su entrada en base-images.yml) cuando ningún sistema
  # generado siga en PHP 8.5.
  ```
  Nada más cambia en ese archivo (mismas etapas, digests, extensiones con redis y pcov, `pcov.enabled=0`).
- `docker/base/php-runtime/Dockerfile` (8.6). Partir del de la evaluación (`git -C ~/ai-worktrees/php86-hefesto-runtime show
  8759a9d:docker/base/php-runtime/Dockerfile`) y **quitar** el bloque que compila phpredis/pcov a mano. Requisitos exactos:
  - Etapa de parche: `FROM dunglas/frankenphp:1.14.0-builder-php8.6.0-alpine@sha256:6a4ec18989b6189b236ccbd572130379f836d31f2439afbed5ab1e8801993452 AS frankenphp-parcheado`,
    mismas `RUN` de go-jose con `CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy` y `setcap`.
  - Final: `FROM dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:0b1a04c35c52056de21f09983a01d7bdfe0c16ee7e66b2f9c238a0c8688e6469`.
  - LABEL con description «Base de produccion FrankenPHP 8.6 con extensiones PHP para apps Laravel de Hefesto».
  - Mismo `COPY --from=frankenphp-parcheado …`, mismo instalador `mlocati/php-extension-installer:2.13.2@sha256:4fd45396c16685266d32bf147a24ecd5e81029d3820295895bf4a90131190ac9`.
  - `RUN apk update && apk upgrade && rm -rf /var/cache/apk/*`
  - `RUN install-php-extensions mbstring pdo_mysql pdo_pgsql pcntl opcache zip gd intl` (una línea, sin comentarios dentro).
  - `RUN apk add --no-cache curl supervisor mariadb-client postgresql-client su-exec`
  - `ENV REDIS_CLIENT=predis`
  - Sin `zz-pcov.ini`, sin `git clone`, `phpize`, `pecl`, `docker-php-ext-enable`, `RC1` fuera de comentarios. `USER www-data` al final.
  - Comentarios de cabecera que digan: PHP 8.6 por defecto; la 8.5 sigue en paralelo como `:AAAA.MM-php8.5`
    (`Dockerfile.php85`); sin phpredis porque solo hay 6.4.0RC1 para 8.6 (Redis por predis, `REDIS_CLIENT=predis`); sin pcov
    porque no tiene release para 8.6; mbstring explícita porque la imagen 8.6 no la trae; cuándo volver a agregarlas (phpredis
    ≥ 6.4.0 estable, pcov con release para 8.6). Conservar el bloque del parche de go-jose con `CVE-2026-116587`, `go-jose#314`
    y `QUITAR esta etapa … cuando …`.
- `docker/base/docker-bake.hcl`:
  - `group "default"`: `targets = ["php-runtime", "php-runtime-php85", "kernel-build", "data-runtime"]`.
  - target `php-runtime`: `tags = ["${REGISTRY}/hefesto-php-runtime:${TAG}", "${REGISTRY}/hefesto-php-runtime:${TAG}-php8.6"]`
    (resto igual).
  - target nuevo, después de `php-runtime`:
    ```hcl
    target "php-runtime-php85" {
      context    = "docker/base/php-runtime"
      dockerfile = "Dockerfile.php85"
      tags       = ["${REGISTRY}/hefesto-php-runtime:${TAG}-php8.5"]
      platforms  = ["linux/amd64"]
      labels = {
        "org.opencontainers.image.revision" = REVISION
        "org.opencontainers.image.created"  = CREATED
      }
    }
    ```
  - Actualizar el comentario de cabecera: la referencia publicada de la 8.6 y la etiqueta paralela `-php8.5`.
- `tools/dev/base-images.sh`:
  - `TODAS=(php-runtime php-runtime-php85 kernel-build data-runtime)` (literal), uso y `case` del segundo argumento con
    `php-runtime-php85`.
  - Función `referencia_local <imagen>`: `php-runtime-php85` → `${REGISTRY}/hefesto-php-runtime:local-php8.5`; cualquier
    otra → `${REGISTRY}/hefesto-<imagen>:local`.
  - `probar`: `php-runtime` → `docker/base/php-runtime/smoke.sh "${REGISTRY}/hefesto-php-runtime:local" 8.6`;
    `php-runtime-php85` → `docker/base/php-runtime/smoke.sh "${REGISTRY}/hefesto-php-runtime:local-php8.5" 8.5`
    (esas dos líneas literales); las demás como hoy.
  - `escanear`: el primer escaneo usa `referencia_local`. El segundo pasa a una función
    `escanear_binarios() { docker run … "$TRIVY_IMAGEN" image --exit-code 1 --severity CRITICAL,HIGH --pkg-types library "$1"; }`
    (sin `--ignore-unfixed` ni `--ignorefile`) llamada con las líneas literales
    `escanear_binarios "${REGISTRY}/hefesto-php-runtime:local"` (si está `php-runtime`) y
    `escanear_binarios "${REGISTRY}/hefesto-php-runtime:local-php8.5"` (si está `php-runtime-php85`), cada una con `|| return 1`.
  - Sigue solo con `--load`; nunca `--push`.
- `.github/workflows/base-images.yml`, job `publicar`:
  - Matriz:
    ```yaml
    matrix:
      include:
        - imagen: php-runtime
          repositorio: hefesto-php-runtime
          sufijo: ''
        - imagen: php-runtime-php85
          repositorio: hefesto-php-runtime
          sufijo: '-php8.5'
        - imagen: kernel-build
          repositorio: hefesto-kernel-build
          sufijo: ''
        - imagen: data-runtime
          repositorio: hefesto-data-runtime
          sufijo: ''
    ```
  - Paso `publicar`: `env` agrega `REPOSITORIO: ${{ matrix.repositorio }}` y `SUFIJO: ${{ matrix.sufijo }}`; las salidas pasan a
    `echo "tag=${TAG}${SUFIJO}"` y `echo "nombre=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/${REPOSITORIO}"` (literales). El
    `docker buildx bake … --push`, el digest por target, la firma y la verificación quedan igual.
  - El nombre del paso `Construir, probar y escanear las tres imágenes` NO cambia (lo fija el test).
- `docs/IMAGENES-BASE.md`: tabla de la línea 8 dice «FrankenPHP 8.6 (por defecto; 8.5 en paralelo)»; tabla de versiones con
  las etiquetas 1.14.0/8.6.0 y 1.13.6/8.5.13; y una sección nueva `## PHP 8.6 por defecto y 8.5 en paralelo` que explique:
  etiquetas `:AAAA.MM` y `:AAAA.MM-php8.6` (8.6) y `:AAAA.MM-php8.5` (`Dockerfile.php85`), cuándo se quita la 8.5; por qué no
  hay phpredis (`6.4.0RC1`) ni pcov en 8.6; Redis por predis con `REDIS_CLIENT=predis`; `mbstring` explícita; sin cobertura en
  8.6 (ni pcov ni Xdebug en imágenes; Xdebug nunca en producción); `phpstan_turbo` no carga en 8.6 y PHPStan corre igual.
  `docker/base/README.md`: una línea que mencione la variante 8.5.

Test de aceptación: `tests/Generador/ImagenesBaseTest.php` (adjunto, copia literal). Debe fallar antes del cambio.

Verificación (en este orden, cada una con `bash $S/verificar.sh php86-runtime 1 '<cmd>'`; la primera con `--rojo` ANTES de
tocar Dockerfiles):
1. `--rojo` `./vendor/bin/pest tests/Generador/ImagenesBaseTest.php` → falla (rojo) con solo el test copiado.
2. `./vendor/bin/pest tests/Generador/ImagenesBaseTest.php` → `Tests: … passed`, 0 failed (los warnings de Dotenv por falta de
   `.env` no cuentan; ver nota de entorno).
3. `cmp .superpowers/minimax/php86-runtime/adjuntos/ImagenesBaseTest.php tests/Generador/ImagenesBaseTest.php && cmp .superpowers/minimax/php86-runtime/adjuntos/smoke.sh docker/base/php-runtime/smoke.sh` → sin salida, exit 0.
4. `shellcheck -S warning docker/base/php-runtime/smoke.sh tools/dev/base-images.sh` → exit 0.
5. `actionlint .github/workflows/base-images.yml` → exit 0.
6. `./vendor/bin/pest tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php` → 0 failed.

Criterios: la base por defecto es 8.6 sin phpredis/pcov/Xdebug y con mbstring; la 8.5 queda idéntica a la actual en su propio
archivo; las dos se construyen, prueban y escanean por el script y se publican del mismo repositorio con etiquetas distintas.

## Tarea 2: construir y probar en local las dos bases (sin publicar)

Sin cambios de código salvo que el build falle (entonces se corrige en los archivos de la Tarea 1 y se vuelve a verificar
la Tarea 1). **Un build a la vez, siempre por `~/bin/carga-segura`, nunca `--push` ni login a registros.**

Nota de red: si BuildKit devuelve 429 de Docker Hub al resolver `dunglas/frankenphp@sha256:…`, las imágenes ya están en caché
local con el mismo digest bajo `mirror.gcr.io/dunglas/frankenphp`; se puede `docker pull mirror.gcr.io/dunglas/frankenphp:<etiqueta>@sha256:<digest>`
y `docker tag` al nombre `dunglas/frankenphp:<etiqueta>`. No cambiar los `FROM` del Dockerfile por el mirror.

Verificación (cada una con `bash $S/verificar.sh php86-runtime 2 '<cmd>'`):
1. `~/bin/carga-segura php86-build-86 -- tools/dev/base-images.sh build php-runtime` → exit 0.
2. `tools/dev/base-images.sh smoke php-runtime` → imprime `PHP 8.6.0 …`, la lista de `php -m` (con `mbstring`, sin `redis`
   ni `pcov`) y `SMOKE_OK php-runtime PHP 8.6`; exit 0.
3. `~/bin/carga-segura php86-scan-86 -- tools/dev/base-images.sh scan php-runtime` → exit 0. Si falla solo por red (no
   descarga la base de Trivy), registrar la salida y seguir: no es un hallazgo; si falla por un CVE HIGH/CRITICAL con arreglo,
   se corrige.
4. `~/bin/carga-segura php86-build-85 -- tools/dev/base-images.sh build php-runtime-php85` → exit 0.
5. `tools/dev/base-images.sh smoke php-runtime-php85` → `SMOKE_OK php-runtime PHP 8.5`; exit 0.
6. `docker image ls ghcr.io/buguenocesar92/hefesto-php-runtime` → muestra `local`, `local-php8.6` y `local-php8.5`.

Al terminar la Tarea 2: `docker image rm ghcr.io/buguenocesar92/hefesto-php-runtime:local ghcr.io/buguenocesar92/hefesto-php-runtime:local-php8.6 ghcr.io/buguenocesar92/hefesto-php-runtime:local-php8.5`
y `docker builder prune -f --filter until=2h` (no borrar las imágenes `dunglas/*` ni `mirror.gcr.io/*` de caché).

## Tarea 3: la imagen de la app (Dockerfile raíz, viaja a los proyectos) en PHP 8.6

Archivos:
- `tests/Feature/ImagenDeLaAppPhp86Test.php` ← **copia literal** de `.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php`.
- `Dockerfile` (raíz):
  - `:16` etapa `vendor`: `RUN install-php-extensions pdo_mysql pdo_pgsql pcntl zip gd intl` (se quita `redis`; nada más
    cambia en esa etapa).
  - `:165` → `FROM dunglas/frankenphp:1.14.0-builder-php8.6.0-alpine@sha256:6a4ec18989b6189b236ccbd572130379f836d31f2439afbed5ab1e8801993452 AS frankenphp-parcheado`
  - `:174` → `CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy` (resto de la línea igual; sin `setcap`, como hoy).
  - `:178` → `FROM dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:0b1a04c35c52056de21f09983a01d7bdfe0c16ee7e66b2f9c238a0c8688e6469`
  - `:194-211` → un comentario ARRIBA de la `RUN` (no dentro de la continuación) que diga por qué no hay phpredis (solo
    6.4.0RC1 para 8.6; Redis por predis) ni pcov (sin release para 8.6; sin cobertura en esta imagen, Xdebug nunca en
    producción) y por qué mbstring va explícita; y la `RUN`:
    ```dockerfile
    RUN install-php-extensions \
        mbstring \
        pdo_mysql \
        pdo_pgsql \
        pcntl \
        opcache \
        zip \
        gd \
        intl
    ```
  - Justo después de esa `RUN`: un comentario y `ENV REDIS_CLIENT=predis`.
  - Actualizar los comentarios de `:136-164` (1.13.6 → 1.14.0, PHP 8.6.0; la receta es la del alpine.Dockerfile de
    FrankenPHP v1.14.0; mencionar que la base `hefesto-php-runtime` usa los mismos pines). No tocar ninguna otra etapa.
- `Makefile`:
  - `cobertura` (`:118-126`): descripción `## Mide qué parte del código tocan las pruebas (necesita pcov o Xdebug; la imagen PHP 8.6 no trae ninguno)`.
    Primera línea de la receta (antes de la que corre Pest):
    ```make
    	@$(DC) exec app php -r 'exit(extension_loaded("pcov") || extension_loaded("xdebug") ? 0 : 1);' || { echo "La imagen PHP 8.6 no trae pcov (sin release estable para 8.6) ni Xdebug (nunca en producción): no hay cobertura en local."; exit 1; }
    ```
    y la línea de Pest pasa a `php -d pcov.enabled=1 -d xdebug.mode=coverage -d memory_limit=1G` (resto igual).
  - `mutacion` (`:127-152`): la misma línea de guardia antes de la que corre Pest, y `-d pcov.enabled=1 -d xdebug.mode=coverage`.
  - Las recetas usan TAB (es un Makefile).

Test de aceptación: `tests/Feature/ImagenDeLaAppPhp86Test.php` (adjunto, copia literal).

Verificación (`bash $S/verificar.sh php86-runtime 3 '<cmd>'`):
1. `--rojo` `./vendor/bin/pest tests/Feature/ImagenDeLaAppPhp86Test.php` → falla antes del cambio.
2. `./vendor/bin/pest tests/Feature/ImagenDeLaAppPhp86Test.php tests/Feature/FrankenphpParcheadoTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CarpetasDeCacheEnElBuildTest.php` → 0 failed.
3. `./vendor/bin/pest tests/Feature/HigieneDeDespliegueTest.php` → 0 failed (con el `.env` de la nota de entorno).
4. `cmp .superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php` → exit 0.
5. `make -n cobertura` → muestra la línea de guardia antes de la de Pest; exit 0.

Nota: el `Dockerfile` raíz NO se construye en local: su etapa `vendor` necesita el token de los paquetes privados
`hefesto/*` (404 sin él). La combinación FrankenPHP 1.14.0 / PHP 8.6.0 + extensiones queda probada por la Tarea 2.

## Tarea 4: CI con PHP 8.6 y 8.5 en el job `tests`

Archivos:
- `tests/Feature/CiMatrizPhpTest.php` ← **copia literal** de `.superpowers/minimax/php86-runtime/adjuntos/CiMatrizPhpTest.php`.
- `.github/workflows/ci.yml`, **solo el job `tests`** (no tocar `seguridad` ni `e2e`):
  - `name: Pint + Pest (PHP ${{ matrix.php }})`
  - Después de `timeout-minutes: 30` (`:28`), con un comentario (8.6 por defecto; 8.5 mientras dure la transición; la pata
    8.6 sin phpredis ni pcov, Redis por predis; sin cobertura):
    ```yaml
        strategy:
          fail-fast: false
          matrix:
            include:
              - php: '8.6'
                extensiones: mbstring, pdo_mysql, pdo_pgsql, pdo_sqlite, gd, intl, zip, pcntl, bcmath, opcache
              - php: '8.5'
                extensiones: pdo_mysql, pdo_pgsql, pdo_sqlite, redis, gd, intl, zip, pcntl, bcmath, opcache
    ```
  - Paso «Setup PHP» (`:86-93`): `php-version: ${{ matrix.php }}` y `extensions: ${{ matrix.extensiones }}`; `coverage: none`,
    `tools: composer:v2` y `github-token: ''` quedan igual.
  - Encima del paso de PHPStan (`:156`), un comentario: en PHP 8.6 PHPStan avisa que su extensión `phpstan_turbo` no
    inicializa y corre sin ella; el CI no la carga ni depende de ella.
  - Los nombres de los servicios y del `env` del job no cambian (`tools/aplicar-motor-db.php` los usa como anclas).

Test de aceptación: `tests/Feature/CiMatrizPhpTest.php` (adjunto, copia literal).

Verificación (`bash $S/verificar.sh php86-runtime 4 '<cmd>'`):
1. `--rojo` `./vendor/bin/pest tests/Feature/CiMatrizPhpTest.php` → falla antes del cambio.
2. `./vendor/bin/pest tests/Feature/CiMatrizPhpTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Generador/MotorPostgresTest.php tests/Generador/CiDelNucleoTest.php` → 0 failed.
3. `actionlint .github/workflows/ci.yml` → exit 0.
4. `bash tools/ci/probar-auth-composer.sh` → exit 0.
5. `cmp .superpowers/minimax/php86-runtime/adjuntos/CiMatrizPhpTest.php tests/Feature/CiMatrizPhpTest.php` → exit 0.

## Verificación final

Con `bash $S/verificar.sh php86-runtime final '<cmd>'`; lo pesado por `~/bin/carga-segura`:
1. `~/bin/carga-segura php86-pest -- php -d memory_limit=2G ./vendor/bin/pest --testsuite=Feature,Generador,Unit` → mismos
   fallos que la línea base de develop (`.superpowers/minimax/php86-runtime/linea-base-pest.txt`, tomada por el arquitecto
   antes de construir) y ninguno nuevo. Si hay fallos, registrar además
   `php -d memory_limit=2G ./vendor/bin/pest --testsuite=Feature,Generador,Unit 2>&1 | grep -E '^\s+FAILED' | sort` y
   comparar con la misma lista de la línea base: la lista de la rama debe ser igual o menor.
2. `~/bin/carga-segura php86-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `./vendor/bin/pint --test tests/Generador/ImagenesBaseTest.php tests/Feature/ImagenDeLaAppPhp86Test.php tests/Feature/CiMatrizPhpTest.php` → exit 0.
4. `actionlint .github/workflows/ci.yml .github/workflows/base-images.yml` → exit 0.
5. `cmp` de los cuatro adjuntos contra su destino (los tres tests y `smoke.sh`) → exit 0.
6. `red-team-fuzzer .` → exit 0.
7. `universal-pattern-detector --with-semgrep .` → exit 0.
8. `git status --porcelain` → vacío (todo commiteado; `.env` está ignorado).

Nota de entorno: el worktree no trae `.env`; sin él Dotenv avisa en cada test y `HigieneDeDespliegueTest` falla en dos casos
ajenos a este plan. Antes de verificar: `cp .env.example .env` y `php artisan key:generate` (`.env` está en `.gitignore`; no
se commitea). No correr `composer install` (vendor ya copiado). hadolint no está instalado: no se exige.

Commits: uno por tarea, en español, sin atribución a IA, con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`. Nada de push, PR, tags ni publicar imágenes.

## Fuera de alcance

- `composer.json`, `composer.lock`, predis y `REDIS_CLIENT` en `config/`/`.env.example` (carril deps-ultimo).
- El job `e2e` de `ci.yml` (carril wcag-ci; queda en 8.5 hasta que exista predis), `generador.yml`, `integracion-nucleo.yml`,
  `core-rs.yml`, `motor-declarativo.yml` (siguen en 8.5/8.4; se mueven a 8.6 en un carril aparte, tras deps-ultimo).
- Pasar el `Dockerfile` raíz y los `docker-compose*.yml` a `FROM hefesto-php-runtime`: depende de la primera publicación de la
  base (pendiente documentado en `docs/IMAGENES-BASE.md`). Los compose no cambian: construyen el `Dockerfile` raíz, que ya
  queda en 8.6 con `REDIS_CLIENT=predis`.
- Xdebug en cualquier imagen; recompilar `phpstan_turbo`; subir Laravel a ≥ 13.44.1 (deps-ultimo).
- `CHANGELOG.md`, `CLAUDE.md` del repo («running on PHP 8.5» lo genera boost), `docker/php-seguridad.ini` (`pcov.enabled = 0`
  es inocuo sin pcov), `docs/superpowers/arquitectura/nucleo-v6.md`.
- muni-php-runtime y el scaffold municipal: no se tocan.
- Publicar imágenes, push, PR, CI remoto.

PLAN_LISTO
