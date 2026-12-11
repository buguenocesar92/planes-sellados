# Plan php86-runtime-ext: extensiones de PHP 8.6 en la base (evaluacion local)

## Diagnóstico
- `docker/base/php-runtime/Dockerfile` instala las extensiones con una sola línea `RUN install-php-extensions pdo_mysql pcntl opcache redis zip gd intl`.
- Medido en la imagen `dunglas/frankenphp:1.13.6-php8.6.0-alpine`: no trae `mbstring` (las oficiales 8.6 ya no la incluyen) y `pecl` no existe. `phpredis` 6.3.0 NO compila contra 8.6 (zval_dtor, ZEND_WRONG_PARAM_COUNT); `redis-6.4.0RC1` sí, bajándolo de `https://pecl.php.net/get/redis-6.4.0RC1.tgz` con `phpize && ./configure --enable-redis && make && make install` y `extension=redis` en conf.d.
- Los targets php85/php84 deben seguir construyéndose igual que hoy.

## Patrones de diseño (Refactoring Guru)
No: es una receta de Dockerfile con una rama condicional por ARG; no hay lógica que amerite un patrón.

## Tarea 1
En `docker/base/php-runtime/Dockerfile`:
1. Añadir `ARG REDIS_PECL=""` justo antes del `RUN install-php-extensions`.
2. Reemplazar ese RUN por un único RUN con `set -eu` que: si `REDIS_PECL` está vacío ejecuta exactamente `install-php-extensions pdo_mysql pcntl opcache redis zip gd intl` (comportamiento actual); si no, ejecuta `install-php-extensions pdo_mysql pcntl opcache zip gd intl mbstring`, luego `apk add --no-cache --virtual .redis-build $PHPIZE_DEPS curl`, descarga `https://pecl.php.net/get/redis-${REDIS_PECL}.tgz` a un directorio temporal, `tar xzf`, `phpize`, `./configure --enable-redis`, `make -j2`, `make install`, escribe `extension=redis` en `/usr/local/etc/php/conf.d/20-redis.ini`, borra el directorio temporal y hace `apk del .redis-build`. Comentar que es solo para evaluar PHP 8.6.
3. NO tocar el resto del archivo.
En `docker/base/docker-bake.hcl`, target `php86`: añadir al bloque `args` la línea `REDIS_PECL = "6.4.0RC1"`.
Aceptación: `grep -c REDIS_PECL docker/base/php-runtime/Dockerfile` imprime al menos 3; `grep -c REDIS_PECL docker/base/docker-bake.hcl` imprime 1 (solo en php86);
`docker buildx bake -f docker/base/docker-bake.hcl --print php86 php85 php84` sale 0.
Verificación: `bash /tmp/claude-1000/-home-cesar-Dev/783eda52-aa00-4a21-be76-19e52d074091/scratchpad/ver2.sh`

## Fuera de alcance
smoke.sh, tests, digests, push, publicación, otros archivos.

PLAN_LISTO
