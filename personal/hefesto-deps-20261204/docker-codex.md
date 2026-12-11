Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/hefesto-deps-docker
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a24267-04c8-7df0-bd2c-c60826e8cb64
--------
user
Revisa (solo lectura, no edites, no leas .env) el diff git diff origin/develop...HEAD de esta rama: bump de dependencias Docker (#168, #167) más CustomVersion=FrankenPHP v1.14.0 en la etapa frankenphp-parcheado, que exige FrankenphpParcheadoTest. ¿Cambian solo las imágenes anunciadas? ¿Los digests corresponden a las etiquetas? ¿La etapa de parche de go-jose sigue siendo coherente con FrankenPHP 1.14.0 (el binario oficial enlaza go-jose/v3 v3.0.5)? ¿Hay cambios fuera de lo anunciado? Última línea exactamente REVISION: APROBADO o REVISION: CAMBIOS.
codex
Haré una revisión estrictamente de solo lectura: inspeccionaré el diff solicitado, las reglas aplicables y las referencias Docker/FrankenPHP, excluyendo `.env` y variantes. No modificaré archivos.
exec
/bin/bash -lc 'pwd && git status --short && git diff --stat origin/develop...HEAD && git diff --name-status origin/develop...HEAD' in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
/home/cesar/ai-worktrees/hefesto-deps-docker
 Dockerfile | 10 +++++-----
 1 file changed, 5 insertions(+), 5 deletions(-)
M	Dockerfile

exec
/bin/bash -lc "if [ -f .ai/rules/index.md ]; then sed -n '1,240p' .ai/rules/index.md; else echo 'NO_RULES_INDEX'; fi
printf '\\n--- rule keyword scan ---\\n'
if [ -d .ai/rules ]; then rg -n -i --glob '"'!*.env*'"' 'docker|frankenphp|go-jose|digest|dependency|image|dockerfile' .ai/rules || true; fi" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Support/Csp/**, app/Http/Middleware/CabecerasDeEndurecimiento.php, app/Http/Middleware/NoncePorPeticion.php, config/csp.php | .ai/rules/cabeceras-y-csp.md |
| composer.json | .ai/rules/composer.md |
| config/**, .env.example, app/Services/**, app/Console/Commands/** | .ai/rules/configuracion.md |
| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
| config/octane.php, app/Providers/**, app/Services/**, app/Jobs/** | .ai/rules/octane.md |
| app/Policies/**, app/Models/** | .ai/rules/policies.md |
| bootstrap/app.php, config/proxies.php, app/Providers/AppServiceProvider.php, routes/** | .ai/rules/proxies-y-limites-por-ip.md |
| .ai/rules/**, boost.json, CLAUDE.md, AGENTS.md | .ai/rules/reglas-y-boost.md |
| routes/sitio.php, app/Http/Controllers/Sitio/**, app/Support/Sitio/**, resources/views/sitio/**, resources/views/components/sitio/**, resources/css/sitio.css, tools/paletas-de-entidad.php | .ai/rules/sitio-publico.md |
| tests/**, e2e/** | .ai/rules/tests.md |
| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |

--- rule keyword scan ---
.ai/rules/cabeceras-y-csp.md:76:| `worker-src 'self' blob:` | FilePond decodifica la imagen en un Web Worker nacido de un `blob:` | recuadro **gris** para siempre |
.ai/rules/octane.md:16:`vendor/laravel/octane/bin/frankenphp-worker.php` es UN script de larga vida en bucle
.ai/rules/octane.md:17:sobre `frankenphp_handle_request()`: PHP ejecuta las funciones de apagado únicamente
.ai/rules/octane.md:41:`--server=frankenphp`. Sin la variable, el reload muere con `Undefined array key
.ai/rules/octane.md:44:`docker-compose.prod.yml` (versionado), no solo en el `.env`. Candado:
.ai/rules/frontend-y-assets.md:35:página pide un asset con el hash anterior y da 404. `docker compose restart app` (o

exec
/bin/bash -lc "git diff --no-ext-diff --unified=80 origin/develop...HEAD -- Dockerfile
printf '\\n--- current Dockerfile (numbered) ---\\n'
nl -ba Dockerfile
printf '\\n--- relevant tracked files ---\\n'
rg --files -g '"'!*.env'"' -g '"'!*.env.*'"' | rg '("'^|/)(Dockerfile|docker-compose|compose|.*docker.*|.*frankenphp.*|.*go-jose.*)'"' || true" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
diff --git a/Dockerfile b/Dockerfile
index 8af10bcf..4e212491 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -1,258 +1,258 @@
 # ─── Stage 1: Dependencias de Composer ──────────────────────────────────────
 # Etapa propia, no el entrypoint: así el `vendor/` que sirve producción es el
 # que compiló ESTE build a partir de composer.lock, no lo que un
 # `composer install` corrido al arrancar el contenedor decida bajar de
 # internet ese día —con el arranque de producción dependiendo de github.com y
 # de packagist, y sin garantía de que un rollback a la imagen anterior vuelva
 # con el mismo `vendor`—.
-FROM composer:2@sha256:4ed71c38c6d788eb4e4e3747b5332f5b40d5b5a6fcadd5062a1a70986a118e0a AS vendor
+FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
 # Mismas extensiones que la etapa de runtime (más abajo): sin esto, `composer
 # install` verifica los requisitos de plataforma de cada paquete contra ESTE
 # PHP —el de la imagen composer:2, no el de producción— y falla en el primer
 # paquete que declare "ext-intl" (filament/support la exige) aunque la imagen
 # final sí la traiga.
 # composer:2 ya no trae install-php-extensions; se copia desde mlocati fijado por digest.
 COPY --from=mlocati/php-extension-installer:2.13.2@sha256:4fd45396c16685266d32bf147a24ecd5e81029d3820295895bf4a90131190ac9 /usr/bin/install-php-extensions /usr/local/bin/
 RUN install-php-extensions pdo_mysql pdo_pgsql pcntl redis zip gd intl
 WORKDIR /app
 
 # Solo lo que decide QUÉ paquetes bajar. Así esta capa —la única que llama a
 # github.com/packagist— se invalida SOLO cuando cambian las dependencias, no
 # cuando cambia cualquier otro archivo del repo (un .php de app/, un test, el
 # README): si copiara todo el código antes de instalar (como antes), un
 # commit ajeno a composer.json forzaba un `composer install` con red real en
 # cada `docker build`/`up --build` — la misma dependencia de red que este
 # hallazgo sacó del arranque del contenedor, reintroducida en el build. El
 # stage `assets`, más abajo, ya sigue este mismo patrón con `package.json`.
 COPY composer.json composer.lock ./
 
 # El secreto vive SOLO en este mount: no queda en ninguna capa de la imagen ni
 # en su historial (a diferencia de un ARG o un ENV con el token, que build args
 # y env sí dejan grabados). Los paquetes hefesto/* viven en repositorios
 # PRIVADOS de GitHub: sin un token de lectura `composer install` no los
 # resuelve. En una isla el token llega desde el .env de la isla
 # (COMPOSER_GH_TOKEN, ver docker-compose.prod.yml, bloque `secrets:`); en
 # desarrollo, desde `COMPOSER_AUTH_FILE` (docker-compose.yml). Nunca como ARG
 # ni ENV: quedaría en el historial de la imagen.
 #
 # --no-scripts / --no-autoloader: los scripts de composer.json
 # (`post-autoload-dump`: `package:discover`, `filament:upgrade`) necesitan
 # `artisan` y el resto de la app, que en esta capa todavía no existe —se
 # corren más abajo, después de copiar el código, sin volver a tocar la red—.
 # El secreto llega en DOS formatos posibles, y ambos son legítimos:
 #   - Token crudo: el COMPOSER_GH_TOKEN del .env de la isla (un fine-grained
 #     token de GitHub de solo lectura, tal cual, sin comillas ni llaves).
 #   - `auth.json`: lo que genera `composer config --auth github-oauth...` a
 #     mano en desarrollo (ver docker-compose.yml, bloque `secrets:`), que es
 #     JSON, no un token. Antes esta capa asumía SIEMPRE token crudo y le
 #     pasaba el JSON entero a `--global github-oauth.github.com`: Composer
 #     terminaba con un "token" que empezaba por `{"github-oauth"...}` y
 #     packagist devolvía 401/404 sin ninguna pista de qué estaba mal.
 #   Se distingue por el primer carácter no vacío: `{` es JSON, cualquier otra
 #   cosa es el token crudo.
 #
 # `policy.advisories.block false`, más abajo: composer se niega a instalar si
 # alguna dependencia tiene un aviso de seguridad publicado. Se desactiva a
 # propósito —no se puede comentar en la línea, porque esta RUN es un único
 # script de shell y un `#` ahí comentaría también el `composer install` que
 # sigue—: quien decide es el paso «composer audit» de CI, que bloquea el
 # merge y además dice cuál es el paquete. Una imagen de producción no debe
 # negarse a construirse porque anoche se publicó un aviso.
 RUN --mount=type=secret,id=composer_auth,required=false \
     if [ -s /run/secrets/composer_auth ]; then \
         primer_caracter="$(tr -d '[:space:]' < /run/secrets/composer_auth | head -c 1)"; \
         if [ "$primer_caracter" = '{' ]; then \
             mkdir -p "$COMPOSER_HOME" && \
             cp /run/secrets/composer_auth "$COMPOSER_HOME/auth.json"; \
         else \
             composer config --global github-oauth.github.com "$(tr -d '[:space:]' < /run/secrets/composer_auth)"; \
         fi; \
     fi && \
     composer config policy.advisories.block false && \
     composer install --no-dev --no-interaction --prefer-dist \
         --no-scripts --no-autoloader
 
 # El resto del código: `--classmap-authoritative` escanea `app/` (PSR-4) para
 # construir el mapa de clases, y `package:discover`/`filament:upgrade`
 # necesitan `artisan`. Esta capa se invalida en cada cambio de código —es
 # inevitable, es lo que hace `dump-autoload`—, pero ya no arrastra con ella
 # ninguna llamada de red: no baja paquetes, solo lee lo que ya está en
 # `vendor/` y en el propio código copiado.
 COPY . .
 # Las carpetas de caché de Laravel tienen que existir ANTES de `dump-autoload`:
 # su hook `post-autoload-dump` (`package:discover`) arranca la aplicación, y la
 # config por defecto de Laravel resuelve `view.compiled` con
 # `realpath(storage/framework/views)`, que devuelve false si la carpeta no está
 # → «Please provide a valid cache path» y el build muere acá (primer despliegue
 # de un sistema generado). En el disco de quien desarrolla
 # las carpetas existen porque la app ya corrió; en el checkout limpio del CI
 # sólo existen si git las versiona (su .gitkeep), y el .dockerignore además
 # deja fuera su contenido. No es estado de runtime: son carpetas vacías, y el
 # entrypoint vuelve a asegurarlas al arrancar. El candado es
 # tests/Feature/CarpetasDeCacheEnElBuildTest.php.
 RUN mkdir -p storage/framework/views storage/framework/cache/data \
              storage/framework/sessions storage/framework/testing \
              storage/logs bootstrap/cache
 RUN composer dump-autoload --no-interaction --optimize --classmap-authoritative
 
 # ─── Stage 2: Compilación de assets con Vite ───────────────────────────────
 FROM node:26-alpine AS assets
 WORKDIR /app
 COPY package.json package-lock.json ./
 # «npm ci» a secas instalaba también las devDependencies —ahí vive
 # herramientas de desarrollo que NUNCA corren en el servidor— y ejecutaba los
 # `postinstall` de terceros dentro del build: un `postinstall` que baja un
 # binario de internet deja la imagen de producción sin poder construirse si
 # ese servidor no responde, y mete al build código que ningún archivo del repo
 # declara ni verifica.
 # `--omit=dev` deja fuera todo eso; `--ignore-scripts` es la segunda
 # cerradura, para que ninguna dependencia de producción ejecute un
 # `postinstall` propio en el futuro (esbuild no lo necesita: resuelve su
 # binario por `require.resolve` contra `@esbuild/linux-x64`, que sí se instala
 # porque es `optionalDependencies`, no un script).
 #
 # Consecuencia obligatoria: `vite`, `laravel-vite-plugin`, `@tailwindcss/vite`
 # y `tailwindcss` (la cadena que invoca `vite.config.js`) y `axios` (lo
 # importa `resources/js/bootstrap.js`, que entra al bundle de `app.js`) tienen
 # que estar en `dependencies`, no en `devDependencies` como es costumbre en un
 # Laravel recién generado: acá esa división decide qué entra a la imagen de
 # producción. El candado `Hefesto\Candados\Candados::higieneDeLaEtapaDeAssets()`
 # (`tests/Feature/CandadosDelEcosistemaTest.php`) falla si alguien vuelve a
 # mover alguno de vuelta o a soltar el `npm ci` a secas.
 RUN npm ci --omit=dev --ignore-scripts
 # Tailwind 4 se configura desde el CSS: ya no hay tailwind.config.js ni
 # postcss.config.js que copiar, y dejarlos en esta línea rompe el build de la
 # imagen con «file not found».
 COPY vite.config.js ./
 COPY resources ./resources
 # Tailwind 4 recorre el código para saber qué clases generar, y `app` es una de
 # las fuentes que declara `resources/css/app.css`: hay clases escritas en línea
 # en los render hooks de Filament. Sin este COPY la carpeta no existe dentro de
 # la imagen y el CSS sale incompleto —sin ruido, sin error—: la hoja bajaba de
 # 20 kB a 9,5 kB y se perdían utilidades que las vistas sí usan.
 COPY app ./app
 RUN npm run build
 
 # ─── Stage 3: Aplicación (FrankenPHP) ───────────────────────────────────────
 # La versión va COMPLETA y no `1-php8.5-alpine`: esa etiqueta la reapunta el
 # mantenedor cada vez que publica una menor, así que dos construcciones del
 # mismo commit dan imágenes distintas. Basta con que el CI reconstruya —una
 # dependencia actualizada, un reintento— para que el servidor se lleve un
 # FrankenPHP que nadie eligió y que ningún commit explica; y si trae una
 # regresión no hay a qué volver, porque la etiqueta vieja ya apunta a otra
 # imagen. Es la misma versión en todos los sistemas generados, para que un
 # problema reproducido en uno valga para los demás.
 #
 # La etiqueta lleva además el digest: una versión completa sigue siendo mutable
 # (el mantenedor puede republicarla) y solo el digest fija los bytes. 1.13.5
 # cierra CVE-2026-78661 (golang.org/x/net dentro del binario de FrankenPHP).
 #
 # Para subirla: se cambia el número acá a propósito, en su propio commit, se
 # corre `docker buildx imagetools inspect dunglas/frankenphp:<etiqueta>` y se
 # pega el `Digest` tras la etiqueta; se construye la imagen y se prueba. El
 # candado de tests/Feature/HigieneDeDespliegueTest.php falla si falta el digest
 # o la versión baja de 1.13.5, y `tools/auditar.sh` comprueba la etiqueta en
 # todos los repos hermanos de una pasada.
 #
 # El binario oficial de FrankenPHP enlaza go-jose v3.0.5 (vía smallstep/certificates),
 # que tiene CVE-2026-116587 (DoS al validar un JWK con RSA). No existe una v3.0.6:
 # el parche oficial está fusionado en la rama v3 de go-jose (go-jose#314, commit
 # 0e502b87c7aa) y se usa como pseudo-versión v3.0.6-0.20261030183946-0e502b87c7aa.
-# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.13.6,
+# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.14.0,
 # cambiando solo esa librería. Sin «setcap»: el paso que descarta
 # cap_net_bind_service está más abajo y no lo necesita.
 # QUITAR esta etapa y el COPY de abajo cuando FrankenPHP ya no enlace go-jose v3 <= 3.0.5.
-FROM dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:de4abd91e9e6b10e350d49f5a5a1900588cb52525a5ceeb2d255212a32311fd8 AS frankenphp-parcheado
+FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
 
 WORKDIR /go/src/app/caddy
 RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
     && go mod download github.com/go-jose/go-jose/v3 \
     && go mod tidy
 
 WORKDIR /go/src/app/caddy/frankenphp
 RUN GOBIN=/usr/local/bin ../../go.sh install \
-        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.13.6 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
+        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
         -buildvcs=true \
     && frankenphp version
 
-FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:8a71903362459768627d4b2af9cfb9bb0dfe4fe822cc486e265930f00c111ca6
+FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
 # El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587).
 COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp
 # ──────────────────────────────────────────────────────────────────────────────
 #  Actualización del sistema base de la imagen (CVE-2026-109618 / CVE-2026-109619).
 #
 #  La base de FrankenPHP es Alpine: sus paquetes de sistema (musl, busybox,
 #  openssl) llegan con la foto publicada y se quedan en la versión de ese día.
 #  «apk update && apk upgrade» los trae al último parche disponible en el momento
 #  de construir esta imagen, para que el contenedor no herede los CVE del paquete
 #  tal como estaba cuando se publicó la etiqueta.
 #
 #  OJO: «apk upgrade» NO es apt y NO acepta «-y»: con «-y» el build falla.
 # ──────────────────────────────────────────────────────────────────────────────
 RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
 
 # Instalación de extensiones de alto rendimiento
 # pdo_mysql y pdo_pgsql van los dos: el motor se elige al generar (`--db`) y la
 # imagen es la misma; cuesta unos cientos de KB y evita una imagen por motor.
 RUN install-php-extensions \
     pdo_mysql \
     pdo_pgsql \
     pcntl \
     opcache \
     redis \
     zip \
     gd \
     intl \
     # pcov mide qué líneas tocan las pruebas. Va apagado —«pcov.enabled=0»— y
     # solo se enciende al pedirlo («make cobertura»), así que no cuesta nada en
     # producción. Se elige pcov y no Xdebug porque para esto es varias veces más
     # rápido y no trae depurador ni profiler, que en una imagen de producción
     # son superficie de más.
     pcov
 
 # Supervisor, clientes de MariaDB y PostgreSQL (los usan `php artisan db` y los
 # respaldos de spatie/laravel-backup en desarrollo), Node y NPM (para dev y
 # compilación de assets), curl (lo usa el HEALTHCHECK más abajo -- sin esto el
 # contenedor queda "unhealthy" para siempre aunque la app esté sana)
 RUN apk add --no-cache curl supervisor mariadb-client postgresql-client nodejs npm su-exec
 
 # El binario de FrankenPHP trae la capacidad de archivo cap_net_bind_service
 # (para escuchar en 80/443). Con `cap_drop: ["ALL"]` el kernel se niega a
 # ejecutar un binario que pide una capacidad que el contenedor no puede tener:
 # «exec /usr/local/bin/frankenphp: operation not permitted». Octane escucha en
 # el 8000 y no la necesita: copiar el archivo descarta la capacidad (cp no
 # conserva atributos extendidos). Candado: tests/Feature/DespliegueEndurecidoTest.php.
 RUN cp /usr/local/bin/frankenphp /usr/local/bin/frankenphp.sincap && mv -f /usr/local/bin/frankenphp.sincap /usr/local/bin/frankenphp
 
 # Composer
 COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
 
 # El worker mode lo gestiona `php artisan octane:start --server=frankenphp`
 # (ver entrypoints). No usamos FRANKENPHP_CONFIG/APP_RUNTIME porque Octane
 # genera su propio Caddyfile y esas variables entrarían en conflicto.
 
 WORKDIR /app
 COPY . .
 
 # vendor/ compilado en la etapa 1: composer.lock manda, no lo que resuelva un
 # `composer install` corrido al arrancar el contenedor.
 COPY --from=vendor /app/vendor ./vendor
 
 # Copiar assets Vite compilados en stage 2
 COPY --from=assets /app/public/build ./public/build
 
 # Copiar configuración de supervisor
 COPY docker/supervisord.conf /etc/supervisord.conf
 
 # Ajustes de PHP propios (ver el archivo: expose_php, límites de subida y
 # trazas sin argumentos)
 COPY docker/php-seguridad.ini /usr/local/etc/php/conf.d/zz-seguridad.ini
 
 # Endurecimiento defensivo contra CVE-2026-109618 / CVE-2026-109619 (PHP2Shell).
 # Se copia como «99-…» a propósito: en «conf.d» los ficheros se cargan por orden
 # alfabético y «99-» carga ANTES que «zz-seguridad.ini», así que este fichero no
 # pisa ningún ajuste del repo (topes de subida, «zend.exception_ignore_args»).
 COPY docker/99-php2shell-hardening.ini /usr/local/etc/php/conf.d/99-php2shell-hardening.ini
 
 # Capa defensiva de Octane: el wrapper reescribe «--max-requests» a 100 y
 # antepone a «PATH» el shim de «php», que hace lo mismo en cualquier invocación

--- current Dockerfile (numbered) ---
     1	# ─── Stage 1: Dependencias de Composer ──────────────────────────────────────
     2	# Etapa propia, no el entrypoint: así el `vendor/` que sirve producción es el
     3	# que compiló ESTE build a partir de composer.lock, no lo que un
     4	# `composer install` corrido al arrancar el contenedor decida bajar de
     5	# internet ese día —con el arranque de producción dependiendo de github.com y
     6	# de packagist, y sin garantía de que un rollback a la imagen anterior vuelva
     7	# con el mismo `vendor`—.
     8	FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
     9	# Mismas extensiones que la etapa de runtime (más abajo): sin esto, `composer
    10	# install` verifica los requisitos de plataforma de cada paquete contra ESTE
    11	# PHP —el de la imagen composer:2, no el de producción— y falla en el primer
    12	# paquete que declare "ext-intl" (filament/support la exige) aunque la imagen
    13	# final sí la traiga.
    14	# composer:2 ya no trae install-php-extensions; se copia desde mlocati fijado por digest.
    15	COPY --from=mlocati/php-extension-installer:2.13.2@sha256:4fd45396c16685266d32bf147a24ecd5e81029d3820295895bf4a90131190ac9 /usr/bin/install-php-extensions /usr/local/bin/
    16	RUN install-php-extensions pdo_mysql pdo_pgsql pcntl redis zip gd intl
    17	WORKDIR /app
    18	
    19	# Solo lo que decide QUÉ paquetes bajar. Así esta capa —la única que llama a
    20	# github.com/packagist— se invalida SOLO cuando cambian las dependencias, no
    21	# cuando cambia cualquier otro archivo del repo (un .php de app/, un test, el
    22	# README): si copiara todo el código antes de instalar (como antes), un
    23	# commit ajeno a composer.json forzaba un `composer install` con red real en
    24	# cada `docker build`/`up --build` — la misma dependencia de red que este
    25	# hallazgo sacó del arranque del contenedor, reintroducida en el build. El
    26	# stage `assets`, más abajo, ya sigue este mismo patrón con `package.json`.
    27	COPY composer.json composer.lock ./
    28	
    29	# El secreto vive SOLO en este mount: no queda en ninguna capa de la imagen ni
    30	# en su historial (a diferencia de un ARG o un ENV con el token, que build args
    31	# y env sí dejan grabados). Los paquetes hefesto/* viven en repositorios
    32	# PRIVADOS de GitHub: sin un token de lectura `composer install` no los
    33	# resuelve. En una isla el token llega desde el .env de la isla
    34	# (COMPOSER_GH_TOKEN, ver docker-compose.prod.yml, bloque `secrets:`); en
    35	# desarrollo, desde `COMPOSER_AUTH_FILE` (docker-compose.yml). Nunca como ARG
    36	# ni ENV: quedaría en el historial de la imagen.
    37	#
    38	# --no-scripts / --no-autoloader: los scripts de composer.json
    39	# (`post-autoload-dump`: `package:discover`, `filament:upgrade`) necesitan
    40	# `artisan` y el resto de la app, que en esta capa todavía no existe —se
    41	# corren más abajo, después de copiar el código, sin volver a tocar la red—.
    42	# El secreto llega en DOS formatos posibles, y ambos son legítimos:
    43	#   - Token crudo: el COMPOSER_GH_TOKEN del .env de la isla (un fine-grained
    44	#     token de GitHub de solo lectura, tal cual, sin comillas ni llaves).
    45	#   - `auth.json`: lo que genera `composer config --auth github-oauth...` a
    46	#     mano en desarrollo (ver docker-compose.yml, bloque `secrets:`), que es
    47	#     JSON, no un token. Antes esta capa asumía SIEMPRE token crudo y le
    48	#     pasaba el JSON entero a `--global github-oauth.github.com`: Composer
    49	#     terminaba con un "token" que empezaba por `{"github-oauth"...}` y
    50	#     packagist devolvía 401/404 sin ninguna pista de qué estaba mal.
    51	#   Se distingue por el primer carácter no vacío: `{` es JSON, cualquier otra
    52	#   cosa es el token crudo.
    53	#
    54	# `policy.advisories.block false`, más abajo: composer se niega a instalar si
    55	# alguna dependencia tiene un aviso de seguridad publicado. Se desactiva a
    56	# propósito —no se puede comentar en la línea, porque esta RUN es un único
    57	# script de shell y un `#` ahí comentaría también el `composer install` que
    58	# sigue—: quien decide es el paso «composer audit» de CI, que bloquea el
    59	# merge y además dice cuál es el paquete. Una imagen de producción no debe
    60	# negarse a construirse porque anoche se publicó un aviso.
    61	RUN --mount=type=secret,id=composer_auth,required=false \
    62	    if [ -s /run/secrets/composer_auth ]; then \
    63	        primer_caracter="$(tr -d '[:space:]' < /run/secrets/composer_auth | head -c 1)"; \
    64	        if [ "$primer_caracter" = '{' ]; then \
    65	            mkdir -p "$COMPOSER_HOME" && \
    66	            cp /run/secrets/composer_auth "$COMPOSER_HOME/auth.json"; \
    67	        else \
    68	            composer config --global github-oauth.github.com "$(tr -d '[:space:]' < /run/secrets/composer_auth)"; \
    69	        fi; \
    70	    fi && \
    71	    composer config policy.advisories.block false && \
    72	    composer install --no-dev --no-interaction --prefer-dist \
    73	        --no-scripts --no-autoloader
    74	
    75	# El resto del código: `--classmap-authoritative` escanea `app/` (PSR-4) para
    76	# construir el mapa de clases, y `package:discover`/`filament:upgrade`
    77	# necesitan `artisan`. Esta capa se invalida en cada cambio de código —es
    78	# inevitable, es lo que hace `dump-autoload`—, pero ya no arrastra con ella
    79	# ninguna llamada de red: no baja paquetes, solo lee lo que ya está en
    80	# `vendor/` y en el propio código copiado.
    81	COPY . .
    82	# Las carpetas de caché de Laravel tienen que existir ANTES de `dump-autoload`:
    83	# su hook `post-autoload-dump` (`package:discover`) arranca la aplicación, y la
    84	# config por defecto de Laravel resuelve `view.compiled` con
    85	# `realpath(storage/framework/views)`, que devuelve false si la carpeta no está
    86	# → «Please provide a valid cache path» y el build muere acá (primer despliegue
    87	# de un sistema generado). En el disco de quien desarrolla
    88	# las carpetas existen porque la app ya corrió; en el checkout limpio del CI
    89	# sólo existen si git las versiona (su .gitkeep), y el .dockerignore además
    90	# deja fuera su contenido. No es estado de runtime: son carpetas vacías, y el
    91	# entrypoint vuelve a asegurarlas al arrancar. El candado es
    92	# tests/Feature/CarpetasDeCacheEnElBuildTest.php.
    93	RUN mkdir -p storage/framework/views storage/framework/cache/data \
    94	             storage/framework/sessions storage/framework/testing \
    95	             storage/logs bootstrap/cache
    96	RUN composer dump-autoload --no-interaction --optimize --classmap-authoritative
    97	
    98	# ─── Stage 2: Compilación de assets con Vite ───────────────────────────────
    99	FROM node:26-alpine AS assets
   100	WORKDIR /app
   101	COPY package.json package-lock.json ./
   102	# «npm ci» a secas instalaba también las devDependencies —ahí vive
   103	# herramientas de desarrollo que NUNCA corren en el servidor— y ejecutaba los
   104	# `postinstall` de terceros dentro del build: un `postinstall` que baja un
   105	# binario de internet deja la imagen de producción sin poder construirse si
   106	# ese servidor no responde, y mete al build código que ningún archivo del repo
   107	# declara ni verifica.
   108	# `--omit=dev` deja fuera todo eso; `--ignore-scripts` es la segunda
   109	# cerradura, para que ninguna dependencia de producción ejecute un
   110	# `postinstall` propio en el futuro (esbuild no lo necesita: resuelve su
   111	# binario por `require.resolve` contra `@esbuild/linux-x64`, que sí se instala
   112	# porque es `optionalDependencies`, no un script).
   113	#
   114	# Consecuencia obligatoria: `vite`, `laravel-vite-plugin`, `@tailwindcss/vite`
   115	# y `tailwindcss` (la cadena que invoca `vite.config.js`) y `axios` (lo
   116	# importa `resources/js/bootstrap.js`, que entra al bundle de `app.js`) tienen
   117	# que estar en `dependencies`, no en `devDependencies` como es costumbre en un
   118	# Laravel recién generado: acá esa división decide qué entra a la imagen de
   119	# producción. El candado `Hefesto\Candados\Candados::higieneDeLaEtapaDeAssets()`
   120	# (`tests/Feature/CandadosDelEcosistemaTest.php`) falla si alguien vuelve a
   121	# mover alguno de vuelta o a soltar el `npm ci` a secas.
   122	RUN npm ci --omit=dev --ignore-scripts
   123	# Tailwind 4 se configura desde el CSS: ya no hay tailwind.config.js ni
   124	# postcss.config.js que copiar, y dejarlos en esta línea rompe el build de la
   125	# imagen con «file not found».
   126	COPY vite.config.js ./
   127	COPY resources ./resources
   128	# Tailwind 4 recorre el código para saber qué clases generar, y `app` es una de
   129	# las fuentes que declara `resources/css/app.css`: hay clases escritas en línea
   130	# en los render hooks de Filament. Sin este COPY la carpeta no existe dentro de
   131	# la imagen y el CSS sale incompleto —sin ruido, sin error—: la hoja bajaba de
   132	# 20 kB a 9,5 kB y se perdían utilidades que las vistas sí usan.
   133	COPY app ./app
   134	RUN npm run build
   135	
   136	# ─── Stage 3: Aplicación (FrankenPHP) ───────────────────────────────────────
   137	# La versión va COMPLETA y no `1-php8.5-alpine`: esa etiqueta la reapunta el
   138	# mantenedor cada vez que publica una menor, así que dos construcciones del
   139	# mismo commit dan imágenes distintas. Basta con que el CI reconstruya —una
   140	# dependencia actualizada, un reintento— para que el servidor se lleve un
   141	# FrankenPHP que nadie eligió y que ningún commit explica; y si trae una
   142	# regresión no hay a qué volver, porque la etiqueta vieja ya apunta a otra
   143	# imagen. Es la misma versión en todos los sistemas generados, para que un
   144	# problema reproducido en uno valga para los demás.
   145	#
   146	# La etiqueta lleva además el digest: una versión completa sigue siendo mutable
   147	# (el mantenedor puede republicarla) y solo el digest fija los bytes. 1.13.5
   148	# cierra CVE-2026-78661 (golang.org/x/net dentro del binario de FrankenPHP).
   149	#
   150	# Para subirla: se cambia el número acá a propósito, en su propio commit, se
   151	# corre `docker buildx imagetools inspect dunglas/frankenphp:<etiqueta>` y se
   152	# pega el `Digest` tras la etiqueta; se construye la imagen y se prueba. El
   153	# candado de tests/Feature/HigieneDeDespliegueTest.php falla si falta el digest
   154	# o la versión baja de 1.13.5, y `tools/auditar.sh` comprueba la etiqueta en
   155	# todos los repos hermanos de una pasada.
   156	#
   157	# El binario oficial de FrankenPHP enlaza go-jose v3.0.5 (vía smallstep/certificates),
   158	# que tiene CVE-2026-116587 (DoS al validar un JWK con RSA). No existe una v3.0.6:
   159	# el parche oficial está fusionado en la rama v3 de go-jose (go-jose#314, commit
   160	# 0e502b87c7aa) y se usa como pseudo-versión v3.0.6-0.20261030183946-0e502b87c7aa.
   161	# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.14.0,
   162	# cambiando solo esa librería. Sin «setcap»: el paso que descarta
   163	# cap_net_bind_service está más abajo y no lo necesita.
   164	# QUITAR esta etapa y el COPY de abajo cuando FrankenPHP ya no enlace go-jose v3 <= 3.0.5.
   165	FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
   166	
   167	WORKDIR /go/src/app/caddy
   168	RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
   169	    && go mod download github.com/go-jose/go-jose/v3 \
   170	    && go mod tidy
   171	
   172	WORKDIR /go/src/app/caddy/frankenphp
   173	RUN GOBIN=/usr/local/bin ../../go.sh install \
   174	        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
   175	        -buildvcs=true \
   176	    && frankenphp version
   177	
   178	FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
   179	# El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587).
   180	COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp
   181	# ──────────────────────────────────────────────────────────────────────────────
   182	#  Actualización del sistema base de la imagen (CVE-2026-109618 / CVE-2026-109619).
   183	#
   184	#  La base de FrankenPHP es Alpine: sus paquetes de sistema (musl, busybox,
   185	#  openssl) llegan con la foto publicada y se quedan en la versión de ese día.
   186	#  «apk update && apk upgrade» los trae al último parche disponible en el momento
   187	#  de construir esta imagen, para que el contenedor no herede los CVE del paquete
   188	#  tal como estaba cuando se publicó la etiqueta.
   189	#
   190	#  OJO: «apk upgrade» NO es apt y NO acepta «-y»: con «-y» el build falla.
   191	# ──────────────────────────────────────────────────────────────────────────────
   192	RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
   193	
   194	# Instalación de extensiones de alto rendimiento
   195	# pdo_mysql y pdo_pgsql van los dos: el motor se elige al generar (`--db`) y la
   196	# imagen es la misma; cuesta unos cientos de KB y evita una imagen por motor.
   197	RUN install-php-extensions \
   198	    pdo_mysql \
   199	    pdo_pgsql \
   200	    pcntl \
   201	    opcache \
   202	    redis \
   203	    zip \
   204	    gd \
   205	    intl \
   206	    # pcov mide qué líneas tocan las pruebas. Va apagado —«pcov.enabled=0»— y
   207	    # solo se enciende al pedirlo («make cobertura»), así que no cuesta nada en
   208	    # producción. Se elige pcov y no Xdebug porque para esto es varias veces más
   209	    # rápido y no trae depurador ni profiler, que en una imagen de producción
   210	    # son superficie de más.
   211	    pcov
   212	
   213	# Supervisor, clientes de MariaDB y PostgreSQL (los usan `php artisan db` y los
   214	# respaldos de spatie/laravel-backup en desarrollo), Node y NPM (para dev y
   215	# compilación de assets), curl (lo usa el HEALTHCHECK más abajo -- sin esto el
   216	# contenedor queda "unhealthy" para siempre aunque la app esté sana)
   217	RUN apk add --no-cache curl supervisor mariadb-client postgresql-client nodejs npm su-exec
   218	
   219	# El binario de FrankenPHP trae la capacidad de archivo cap_net_bind_service
   220	# (para escuchar en 80/443). Con `cap_drop: ["ALL"]` el kernel se niega a
   221	# ejecutar un binario que pide una capacidad que el contenedor no puede tener:
   222	# «exec /usr/local/bin/frankenphp: operation not permitted». Octane escucha en
   223	# el 8000 y no la necesita: copiar el archivo descarta la capacidad (cp no
   224	# conserva atributos extendidos). Candado: tests/Feature/DespliegueEndurecidoTest.php.
   225	RUN cp /usr/local/bin/frankenphp /usr/local/bin/frankenphp.sincap && mv -f /usr/local/bin/frankenphp.sincap /usr/local/bin/frankenphp
   226	
   227	# Composer
   228	COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
   229	
   230	# El worker mode lo gestiona `php artisan octane:start --server=frankenphp`
   231	# (ver entrypoints). No usamos FRANKENPHP_CONFIG/APP_RUNTIME porque Octane
   232	# genera su propio Caddyfile y esas variables entrarían en conflicto.
   233	
   234	WORKDIR /app
   235	COPY . .
   236	
   237	# vendor/ compilado en la etapa 1: composer.lock manda, no lo que resuelva un
   238	# `composer install` corrido al arrancar el contenedor.
   239	COPY --from=vendor /app/vendor ./vendor
   240	
   241	# Copiar assets Vite compilados en stage 2
   242	COPY --from=assets /app/public/build ./public/build
   243	
   244	# Copiar configuración de supervisor
   245	COPY docker/supervisord.conf /etc/supervisord.conf
   246	
   247	# Ajustes de PHP propios (ver el archivo: expose_php, límites de subida y
   248	# trazas sin argumentos)
   249	COPY docker/php-seguridad.ini /usr/local/etc/php/conf.d/zz-seguridad.ini
   250	
   251	# Endurecimiento defensivo contra CVE-2026-109618 / CVE-2026-109619 (PHP2Shell).
   252	# Se copia como «99-…» a propósito: en «conf.d» los ficheros se cargan por orden
   253	# alfabético y «99-» carga ANTES que «zz-seguridad.ini», así que este fichero no
   254	# pisa ningún ajuste del repo (topes de subida, «zend.exception_ignore_args»).
   255	COPY docker/99-php2shell-hardening.ini /usr/local/etc/php/conf.d/99-php2shell-hardening.ini
   256	
   257	# Capa defensiva de Octane: el wrapper reescribe «--max-requests» a 100 y
   258	# antepone a «PATH» el shim de «php», que hace lo mismo en cualquier invocación
   259	# de «php». Es la red de seguridad para el caso de que el código montado en
   260	# «/app» sea una versión vieja con «--max-requests=500».
   261	COPY docker/harden-octane-maxrequests.sh /usr/local/bin/harden-octane-maxrequests.sh
   262	COPY docker/php-shim /opt/php2shell/bin/php
   263	RUN chmod +x /usr/local/bin/harden-octane-maxrequests.sh /opt/php2shell/bin/php
   264	
   265	# Las reglas de caché de los estáticos. Se copian a /etc/caddy porque es la ruta
   266	# que busca config/octane.php: si el archivo no está, la clave queda vacía y el
   267	# sitio funciona igual, solo que cada visitante se vuelve a bajar todo.
   268	COPY docker/caddy/estaticos.caddyfile /etc/caddy/estaticos.caddyfile
   269	
   270	# Permisos. Las carpetas de caché se crean también acá, y no sólo en el
   271	# entrypoint: `php artisan` arranca la aplicación igual que `package:discover`
   272	# (ver la etapa vendor), y una imagen cuyo storage/framework/views sólo lo crea
   273	# el entrypoint falla con cualquier `docker run --entrypoint` (depuración, un
   274	# job puntual). En producción /app/storage es un volumen con nombre, que se
   275	# puebla con esto la primera vez.
   276	RUN mkdir -p storage/framework/views storage/framework/cache/data \
   277	             storage/framework/sessions storage/framework/testing \
   278	             storage/logs bootstrap/cache && \
   279	    chown -R www-data:www-data /app/storage /app/bootstrap/cache && \
   280	    chmod -R 775 /app/storage /app/bootstrap/cache
   281	
   282	# FrankenPHP/Caddy necesita dónde escribir su config y sus certificados. Al correr
   283	# como www-data (no root), su HOME no es escribible: se le dan directorios propios.
   284	ENV XDG_DATA_HOME=/data XDG_CONFIG_HOME=/config
   285	RUN mkdir -p /data/caddy /config/caddy && chown -R www-data:www-data /data /config
   286	
   287	EXPOSE 8000
   288	
   289	# Contra la ruta de salud de Laravel (bootstrap/app.php: health: '/up'), que
   290	# comprueba la app sin tocar la base de datos ni la cola. `start-period` le da
   291	# margen al arranque de Octane/FrankenPHP antes de contar el primer fallo.
   292	#
   293	# Esto SOBREESCRIBE el chequeo que trae `dunglas/frankenphp`, que apunta a
   294	# `localhost:2019/metrics` —la API admin de Caddy—. Ese puerto lo abre Caddy y
   295	# responde 200 aunque Octane haya dejado de atender en el 8000: el contenedor se
   296	# declaraba sano con la aplicación caída, el despliegue lo aceptaba y el reinicio
   297	# automático nunca se disparaba. Ojo: borrar estas dos líneas no deja la imagen
   298	# sin chequeo, la deja con el heredado, que miente en verde.
   299	#
   300	# `-o /dev/null` porque `/up` devuelve la página de salud de Laravel entera, y
   301	# sin eso Docker guarda ese HTML en el registro de cada chequeo.
   302	HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
   303	    CMD curl -fsS http://localhost:8000/up -o /dev/null || exit 1
   304	
   305	# FrankenPHP/Octane y el entrypoint de producción no requieren privilegios de
   306	# root. Mantener este USER explícito también hace que Trivy bloquee regresiones
   307	# que vuelvan a ejecutar la aplicación como root.
   308	USER www-data
   309	
   310	ENTRYPOINT ["/usr/local/bin/harden-octane-maxrequests.sh"]

--- relevant tracked files ---
docker/99-php2shell-hardening.ini
docker/php-shim
docker/mariadb-init/01-bd-de-pruebas.sql
docker/harden-octane-maxrequests.sh
docker/php-seguridad.ini
docker/docker-entrypoint.endurecido.sh
docker/supervisord.conf
docker/docker-entrypoint.prod.sh
docker/caddy/estaticos.caddyfile
docker/composer-auth.placeholder
composer.lock
docker/base/php-runtime/smoke.sh
docker/base/php-runtime/Dockerfile
docker/base/data-runtime/smoke.sh
docker/base/data-runtime/Dockerfile
docker/base/docker-bake.hcl
docker/base/README.md
docker/base/kernel-build/smoke.sh
docker/base/kernel-build/Dockerfile
Dockerfile
tools/compose-extract-ir/ValidadorComposeExtractIr.php
docker-compose.endurecido.yml
docker-compose.prod.yml
public/frankenphp-worker.php
docker-compose.yml
tests/Generador/fixtures/scaffold-minimo/docker-compose.yml
packages/hefesto-php/composer.json
tests/Generador/fixtures/scaffold-minimo/composer.json
tests/Generador/fixtures/compose-extract-ir/extract-ir-network-mode.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-token-archivo-suelto.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-url-otro-host.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-tercer-servicio.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-red-interna-sin-bloque.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-ok.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-alias-tercero.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-red-external.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-internal-false.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-montaje-rw.yml
presets/terreno/archivos/docker-compose.tunnel.yml
presets/python-fastapi/archivos/services/automation/docker-compose.yml
composer.json
gateway-go/Dockerfile
docker-entrypoint.sh
presets/astro-react/archivos/docker-compose.tunnel.yml
presets/python-fastapi/archivos/services/automation/Dockerfile

exec
/bin/bash -lc 'git diff --no-ext-diff --unified=3 origin/develop...HEAD -- Dockerfile' in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
diff --git a/Dockerfile b/Dockerfile
index 8af10bcf..4e212491 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -5,7 +5,7 @@
 # internet ese día —con el arranque de producción dependiendo de github.com y
 # de packagist, y sin garantía de que un rollback a la imagen anterior vuelva
 # con el mismo `vendor`—.
-FROM composer:2@sha256:4ed71c38c6d788eb4e4e3747b5332f5b40d5b5a6fcadd5062a1a70986a118e0a AS vendor
+FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
 # Mismas extensiones que la etapa de runtime (más abajo): sin esto, `composer
 # install` verifica los requisitos de plataforma de cada paquete contra ESTE
 # PHP —el de la imagen composer:2, no el de producción— y falla en el primer
@@ -158,11 +158,11 @@ RUN npm run build
 # que tiene CVE-2026-116587 (DoS al validar un JWK con RSA). No existe una v3.0.6:
 # el parche oficial está fusionado en la rama v3 de go-jose (go-jose#314, commit
 # 0e502b87c7aa) y se usa como pseudo-versión v3.0.6-0.20261030183946-0e502b87c7aa.
-# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.13.6,
+# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.14.0,
 # cambiando solo esa librería. Sin «setcap»: el paso que descarta
 # cap_net_bind_service está más abajo y no lo necesita.
 # QUITAR esta etapa y el COPY de abajo cuando FrankenPHP ya no enlace go-jose v3 <= 3.0.5.
-FROM dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:de4abd91e9e6b10e350d49f5a5a1900588cb52525a5ceeb2d255212a32311fd8 AS frankenphp-parcheado
+FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
 
 WORKDIR /go/src/app/caddy
 RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
@@ -171,11 +171,11 @@ RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jos
 
 WORKDIR /go/src/app/caddy/frankenphp
 RUN GOBIN=/usr/local/bin ../../go.sh install \
-        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.13.6 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
+        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
         -buildvcs=true \
     && frankenphp version
 
-FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:8a71903362459768627d4b2af9cfb9bb0dfe4fe822cc486e265930f00c111ca6
+FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
 # El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587).
 COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp
 # ──────────────────────────────────────────────────────────────────────────────

codex
El diff contiene solo cinco cambios de contenido en `Dockerfile`: un digest de `composer:2`, la base builder y runtime de FrankenPHP, y la cadena `CustomVersion`/comentario de 1.13.6 a 1.14.0. Ahora comprobaré por separado la correspondencia etiqueta–digest y la coherencia real del módulo `go-jose`, sin abrir ningún `.env`.
exec
/bin/bash -lc 'if command -v docker >/dev/null 2>&1; then
  echo "DOCKER=$(command -v docker)"
  docker buildx imagetools inspect '"'composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365' 2>&1
  docker buildx imagetools inspect 'dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3' 2>&1
  docker buildx imagetools inspect 'dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc' 2>&1
else
  echo 'DOCKER_NOT_INSTALLED'
fi" in /home/cesar/ai-worktrees/hefesto-deps-docker
 exited 1 in 231ms:
DOCKER=/usr/bin/docker
ERROR: failed to do request: Head "https://registry-1.docker.io/v2/library/composer/manifests/sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365": dial tcp: lookup registry-1.docker.io on 127.0.0.53:53: dial udp 127.0.0.53:53: socket: operation not permitted
ERROR: failed to do request: Head "https://registry-1.docker.io/v2/dunglas/frankenphp/manifests/sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3": dial tcp: lookup registry-1.docker.io on 127.0.0.53:53: dial udp 127.0.0.53:53: socket: operation not permitted
ERROR: failed to do request: Head "https://registry-1.docker.io/v2/dunglas/frankenphp/manifests/sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc": dial tcp: lookup registry-1.docker.io on 127.0.0.53:53: dial udp 127.0.0.53:53: socket: operation not permitted

web search: 
web search: site:hub.docker.com/layers/library/composer 5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 ...
web search: 
web search: 
web search: 
web search: "1.14.0-builder-php8.5.13-alpine" "eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3" ...
web search: 
web search: https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags/1.14.0-builder-php8.5.13-alpine
web search: 
web search: "1.14.0-php8.5.13-alpine" "Digest" dunglas/frankenphp ...
exec
/bin/bash -lc "git log --oneline --decorate -12 HEAD && printf '\\n--- range commits ---\\n' && git log --oneline --decorate origin/develop..HEAD && printf '\\n--- files changed (including mode) ---\\n' && git diff --summary origin/develop...HEAD && printf '\\n--- all changed names ---\\n' && git diff --name-only origin/develop...HEAD" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
0104c7ec (HEAD -> chore/deps-docker-20261204, origin/chore/deps-docker-20261204) Merge remote-tracking branch 'origin/develop' into chore/deps-docker-20261204
0b438505 (origin/develop) Merge pull request #234 from Hefesto-spa/chore/deps-actions-20261204
62060dbc (origin/chore/deps-actions-20261204, chore/deps-actions-20261204) Merge remote-tracking branch 'origin/develop' into chore/deps-actions-20261204
b6621efe Merge pull request #233 from Hefesto-spa/chore/deps-npm-raiz-20261204
9e384ee0 Merge remote-tracking branch 'origin/develop' into chore/deps-actions-20261204
74b8c150 (origin/chore/deps-npm-raiz-20261204, chore/deps-npm-raiz-20261204) Merge remote-tracking branch 'origin/develop' into chore/deps-npm-raiz-20261204
becb2533 (feature/caja-anular-misma-caja) Merge pull request #232 from Hefesto-spa/chore/deps-npm-e2e-20261204
2ec04c2a Merge de origin/develop en chore/deps-docker-20261204
4cff2112 Merge de origin/develop en chore/deps-actions-20261204
5ab4d3a9 Merge de origin/develop en chore/deps-npm-raiz-20261204
710c162b (origin/chore/deps-npm-e2e-20261204, chore/deps-npm-e2e-20261204) Merge de origin/develop en chore/deps-npm-e2e-20261204
792762d3 Merge pull request #226 from Hefesto-spa/feature/nucleo-caja

--- range commits ---
0104c7ec (HEAD -> chore/deps-docker-20261204, origin/chore/deps-docker-20261204) Merge remote-tracking branch 'origin/develop' into chore/deps-docker-20261204
2ec04c2a Merge de origin/develop en chore/deps-docker-20261204
5c78bf29 chore(deps): sube composer (digest) y FrankenPHP a 1.14.0

--- files changed (including mode) ---

--- all changed names ---
Dockerfile

exec
/bin/bash -lc "git show --no-ext-diff --stat --oneline 5c78bf29 && git show --no-ext-diff --format=fuller --find-renames --find-copies 5c78bf29 -- Dockerfile && printf '\\n--- merge ancestry ---\\n' && git rev-list --parents -n 3 HEAD" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
5c78bf29 chore(deps): sube composer (digest) y FrankenPHP a 1.14.0
 Dockerfile | 10 +++++-----
 1 file changed, 5 insertions(+), 5 deletions(-)
commit 5c78bf2958e1f4122659bcf6c27d1b03cf701459
Author:     César Bugueño <buguenocesar92@gmail.com>
AuthorDate: Fri Dec 4 12:33:23 2026 -0300
Commit:     César Bugueño <buguenocesar92@gmail.com>
CommitDate: Fri Dec 4 12:33:23 2026 -0300

    chore(deps): sube composer (digest) y FrankenPHP a 1.14.0
    
    Agrupa #168 y #167. El bump de FrankenPHP además actualiza CustomVersion y el
    comentario de la receta a v1.14.0: FrankenphpParcheadoTest exige que coincida
    con la versión de la etapa de parche.

diff --git a/Dockerfile b/Dockerfile
index 8af10bcf..4e212491 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -5,7 +5,7 @@
 # internet ese día —con el arranque de producción dependiendo de github.com y
 # de packagist, y sin garantía de que un rollback a la imagen anterior vuelva
 # con el mismo `vendor`—.
-FROM composer:2@sha256:4ed71c38c6d788eb4e4e3747b5332f5b40d5b5a6fcadd5062a1a70986a118e0a AS vendor
+FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
 # Mismas extensiones que la etapa de runtime (más abajo): sin esto, `composer
 # install` verifica los requisitos de plataforma de cada paquete contra ESTE
 # PHP —el de la imagen composer:2, no el de producción— y falla en el primer
@@ -158,11 +158,11 @@ RUN npm run build
 # que tiene CVE-2026-116587 (DoS al validar un JWK con RSA). No existe una v3.0.6:
 # el parche oficial está fusionado en la rama v3 de go-jose (go-jose#314, commit
 # 0e502b87c7aa) y se usa como pseudo-versión v3.0.6-0.20261030183946-0e502b87c7aa.
-# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.13.6,
+# Se recompila con la MISMA receta del alpine.Dockerfile de FrankenPHP v1.14.0,
 # cambiando solo esa librería. Sin «setcap»: el paso que descarta
 # cap_net_bind_service está más abajo y no lo necesita.
 # QUITAR esta etapa y el COPY de abajo cuando FrankenPHP ya no enlace go-jose v3 <= 3.0.5.
-FROM dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:de4abd91e9e6b10e350d49f5a5a1900588cb52525a5ceeb2d255212a32311fd8 AS frankenphp-parcheado
+FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
 
 WORKDIR /go/src/app/caddy
 RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
@@ -171,11 +171,11 @@ RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jos
 
 WORKDIR /go/src/app/caddy/frankenphp
 RUN GOBIN=/usr/local/bin ../../go.sh install \
-        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.13.6 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
+        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
         -buildvcs=true \
     && frankenphp version
 
-FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:8a71903362459768627d4b2af9cfb9bb0dfe4fe822cc486e265930f00c111ca6
+FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
 # El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587).
 COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp
 # ──────────────────────────────────────────────────────────────────────────────

--- merge ancestry ---
0104c7ec03b93bf8156125bc014132d6370e7756 2ec04c2a2d6aef29c33e350599bd3ea037f0e409 0b438505a83af662ad5aee211a8f86a80c7da4f0
0b438505a83af662ad5aee211a8f86a80c7da4f0 b6621efee749c81b53d13a3cfdbc1d62fe4412dc 62060dbc6984d9f0eccb61122742da9a5901dc0a
62060dbc6984d9f0eccb61122742da9a5901dc0a 9e384ee0e20fd00883499aca8b0dffd435e45396 b6621efee749c81b53d13a3cfdbc1d62fe4412dc

web search: 
web search: site:github.com/dunglas/frankenphp v1.14.0 alpine.Dockerfile go-jose ...
web search: 
web search: https://raw.githubusercontent.com/php/frankenphp/v1.14.0/alpine.Dockerfile
web search: 
web search: "v3.0.6-0.20261030183946-0e502b87c7aa" ...
web search: 
web search: hub.docker.com/r/dunglas/frankenphp/tags?name=1.14.0-php8.5.13-alpine ...
exec
/bin/bash -lc "rg -n --hidden --glob '"'!*.env'"' --glob '"'!*.env.*'"' --glob '"'!vendor/**'"' --glob '"'!node_modules/**'"' --glob '"'!storage/**'"' '5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365|eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3|45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc|FrankenPHP 1\\.14\\.0|go-jose|FrankenphpParcheado' . || true
printf '\\n--- Docker-related tests/rules ---\\n'
rg -n --hidden --glob '"'!*.env'"' --glob '"'!*.env.*'"' --glob '"'!vendor/**'"' --glob '"'!node_modules/**'"' 'HigieneDeDespliegue|FrankenphpParcheado|builder-php|dunglas/frankenphp|composer:2' tests tools .ai Dockerfile 2>/dev/null | head -240" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
./tests/Generador/ImagenesBaseTest.php:114:it('la base PHP recompila FrankenPHP con el parche oficial de go-jose v3 (CVE-2026-116587)', function (): void {
./tests/Generador/ImagenesBaseTest.php:120:        ->and($texto)->toContain('-replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa')
./tests/Generador/ImagenesBaseTest.php:134:it('el Dockerfile de la base PHP dice cuándo quitar el parche de go-jose', function (): void {
./tests/Generador/ImagenesBaseTest.php:138:        ->and($crudo)->toContain('go-jose#314')
./tests/Generador/ImagenesBaseTest.php:142:it('la prueba de humo y el escaneo de la base PHP comprueban el parche de go-jose', function (): void {
./tests/Generador/ImagenesBaseTest.php:155:it('la prueba de humo exige la flecha del parche de go-jose y que la imagen final no traiga go', function (): void {
./Dockerfile:8:FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
./Dockerfile:157:# El binario oficial de FrankenPHP enlaza go-jose v3.0.5 (vía smallstep/certificates),
./Dockerfile:159:# el parche oficial está fusionado en la rama v3 de go-jose (go-jose#314, commit
./Dockerfile:164:# QUITAR esta etapa y el COPY de abajo cuando FrankenPHP ya no enlace go-jose v3 <= 3.0.5.
./Dockerfile:165:FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
./Dockerfile:168:RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
./Dockerfile:169:    && go mod download github.com/go-jose/go-jose/v3 \
./Dockerfile:178:FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
./Dockerfile:179:# El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587).
./CHANGELOG.md:57:PHP 8.5.13 (CVE-2026-126714) y go-jose v3 parcheado (CVE-2026-116587); la imagen de la app no lleva
./CHANGELOG.md:58:`cap_net_bind_service`. El `hotfix/cve-2026-126714` (imagen oficial de dunglas sin el parche de go-jose) nunca llegó a
./tests/Feature/FrankenphpParcheadoTest.php:20:it('la imagen de la app recompila FrankenPHP con el parche de go-jose v3 (CVE-2026-116587)', function (): void {
./tests/Feature/FrankenphpParcheadoTest.php:28:    expect($texto)->toContain('-replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa')
./tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php:47:    // recompila FrankenPHP con go-jose parchado (CVE-2026-116587). Shared y ui
./docs/IMAGENES-BASE.md:26:| `dunglas/frankenphp` | `1.13.5-builder-php8.5-alpine` (solo para recompilar el binario en la etapa de parche de go-jose; no llega a la imagen final) |
./docs/IMAGENES-BASE.md:52:## Parche de go-jose en `php-runtime`
./docs/IMAGENES-BASE.md:54:El binario de FrankenPHP 1.13.5 enlaza `github.com/go-jose/go-jose/v3 v3.0.5`, afectado por
./docs/IMAGENES-BASE.md:57:de go-jose ya tiene el parche oficial fusionado (PR `go-jose#314`, commit `0e502b87c7aa`), que se usa
./docs/IMAGENES-BASE.md:76:**Condición para quitarlo**: cuando la base suba a una versión de FrankenPHP que ya no enlace go-jose
./docs/IMAGENES-BASE.md:78:`Dockerfile`, y con ellos las comprobaciones de go-jose de la prueba de humo.
./docker/base/php-runtime/smoke.sh:20:printf "%s\n" "$build_info" | grep -q "=>" || { echo "build-info no declara ninguna sustitucion de modulo (=>): falta el parche de go-jose v3 (CVE-2026-116587)" >&2; exit 1; }
./docker/base/php-runtime/smoke.sh:21:printf "%s\n" "$build_info" | grep -q "=>.*v3.0.6-0.20261030183946-0e502b87c7aa" || { echo "el binario no lleva el parche de go-jose v3 (CVE-2026-116587)" >&2; exit 1; }
./docker/base/php-runtime/Dockerfile:7:# Etapa de compilación: FrankenPHP 1.13.6 recompilado con el parche oficial de go-jose v3.
./docker/base/php-runtime/Dockerfile:8:# CVE-2026-116587 (go-jose v3, DoS al validar un JWK con RSA): el binario oficial enlaza
./docker/base/php-runtime/Dockerfile:9:# go-jose v3.0.5 (vía smallstep/certificates) y no existe una v3.0.6. La rama v3 de go-jose
./docker/base/php-runtime/Dockerfile:10:# sí tiene el parche oficial fusionado (go-jose#314, commit 0e502b87c7aa), que se usa como
./docker/base/php-runtime/Dockerfile:13:# QUITAR esta etapa y el COPY de abajo cuando la base suba a un FrankenPHP que ya no enlace go-jose v3 <= 3.0.5.
./docker/base/php-runtime/Dockerfile:17:RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
./docker/base/php-runtime/Dockerfile:18:    && go mod download github.com/go-jose/go-jose/v3 \
./docker/base/php-runtime/Dockerfile:34:# El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587). Solo el binario:

--- Docker-related tests/rules ---
Dockerfile:8:FROM composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS vendor
Dockerfile:11:# PHP —el de la imagen composer:2, no el de producción— y falla en el primer
Dockerfile:14:# composer:2 ya no trae install-php-extensions; se copia desde mlocati fijado por digest.
Dockerfile:151:# corre `docker buildx imagetools inspect dunglas/frankenphp:<etiqueta>` y se
Dockerfile:153:# candado de tests/Feature/HigieneDeDespliegueTest.php falla si falta el digest
Dockerfile:165:FROM dunglas/frankenphp:1.14.0-builder-php8.5.13-alpine@sha256:eda4187aba57eb5f7bbf1e6134c6bb8cb55e3f8f31ea5de90d57bbf89e49bbe3 AS frankenphp-parcheado
Dockerfile:178:FROM dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e677ae199015523e2e4d4a3543cf852d15e9c2aa6dca0f441a959f749dc
Dockerfile:228:COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
Dockerfile:293:# Esto SOBREESCRIBE el chequeo que trae `dunglas/frankenphp`, que apunta a
tools/auditar.sh:141:  if grep -qE '^FROM[[:space:]]+dunglas/frankenphp:' Dockerfile 2>/dev/null; then
tools/auditar.sh:144:    # Etiqueta flotante: `dunglas/frankenphp:1-php8.5-alpine` la reapunta el
tools/auditar.sh:149:    local flotantes; flotantes="$(grep -nE '^FROM[[:space:]]+dunglas/frankenphp:' Dockerfile \
tools/auditar.sh:150:      | grep -vE 'dunglas/frankenphp:[0-9]+\.[0-9]+\.[0-9]+-(builder-)?php[0-9]+\.[0-9]+')"
tools/auditar.sh:170:      # El chequeo heredado de `dunglas/frankenphp` apunta a la API admin de
tests/Generador/ElGeneradorNoViajaNiContaminaTest.php:79: * De HigieneDeDespliegueTest: artefactos locales que existen en el checkout
tests/Generador/ElGeneradorNoViajaNiContaminaTest.php:84: * del Dockerfile (lo vigila HigieneDeDespliegueTest) y la copia del generador
tests/Generador/ImagenesBaseTest.php:119:    expect($texto)->toMatch('/^FROM dunglas\/frankenphp:1\.13\.6-builder-php8\.5\.13-alpine@sha256:[a-f0-9]{64} AS frankenphp-parcheado$/m')
tests/Generador/ImagenesBaseTest.php:131:    expect(end($froms))->toStartWith('FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:');
tests/Generador/ImagenesBaseTest.php:213:        fn (string $l): bool => str_starts_with($l, 'FROM dunglas/frankenphp:'),
tests/Feature/DespliegueEndurecidoTest.php:373:    // El binario de dunglas/frankenphp trae la capacidad de archivo
tests/Feature/FrankenphpParcheadoTest.php:25:    expect(preg_match('/^FROM dunglas\/frankenphp:(\d+\.\d+\.\d+)-builder-php(\d+\.\d+\.\d+)-alpine@sha256:[a-f0-9]{64} AS frankenphp-parcheado$/m', $texto, $builder))
tests/Feature/HigieneDeDespliegueTest.php:260:    // `dunglas/frankenphp:1-php8.5-alpine` es una etiqueta que se MUEVE: el
tests/Feature/HigieneDeDespliegueTest.php:293:    // Para subirla: `docker buildx imagetools inspect dunglas/frankenphp:<tag>`
tests/Feature/HigieneDeDespliegueTest.php:320:    // `dunglas/frankenphp` declara el suyo contra `localhost:2019/metrics`, la
tests/Feature/InstaladorDeExtensionesPhpTest.php:8:        '/^FROM composer:2@sha256:[0-9a-f]{64} AS vendor\b(?<contenido>.*?)(?=^FROM\s|\z)/ms',
tests/Feature/InstaladorDeExtensionesPhpTest.php:13:    expect($encontroEtapa)->toBe(1, 'No existe la etapa vendor basada en composer:2');
tests/Feature/InstaladorDeExtensionesPhpTest.php:16:    $comentario = '# composer:2 ya no trae install-php-extensions; se copia desde mlocati fijado por digest.';
tests/Feature/CandadosDelEcosistemaTest.php:20: * `dunglas/frankenphp`, misma clave de configuración `proxies.confiables`,

exec
/bin/bash -lc "printf '%s\\n' '--- FrankenphpParcheadoTest ---'
nl -ba tests/Feature/FrankenphpParcheadoTest.php
printf '%s\\n' '--- ImagenesBaseTest relevant ---'
nl -ba tests/Generador/ImagenesBaseTest.php | sed -n '90,175p'
printf '%s\\n' '--- generated base php-runtime Dockerfile ---'
nl -ba docker/base/php-runtime/Dockerfile | sed -n '1,80p'
printf '%s\\n' '--- git diff check outside announced file ---'
git diff --check origin/develop...HEAD
printf '%s\\n' '--- tracked .env names only (not contents) ---'
git ls-files | rg '("'^|/)('"\\.env|\\.env\\.)' || true" in /home/cesar/ai-worktrees/hefesto-deps-docker
 succeeded in 0ms:
--- FrankenphpParcheadoTest ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	/** @return list<string> líneas lógicas del Dockerfile raíz, sin comentarios y con las continuaciones unidas */
     6	function lineasDelDockerfileDeLaApp(): array
     7	{
     8	    $texto = preg_replace('/\\\\\r?\n/', ' ', (string) file_get_contents(base_path('Dockerfile'))) ?? '';
     9	    $lineas = [];
    10	    foreach (preg_split('/\r?\n/', $texto) ?: [] as $linea) {
    11	        $linea = trim($linea);
    12	        if ($linea !== '' && ! str_starts_with($linea, '#')) {
    13	            $lineas[] = $linea;
    14	        }
    15	    }
    16	
    17	    return $lineas;
    18	}
    19	
    20	it('la imagen de la app recompila FrankenPHP con el parche de go-jose v3 (CVE-2026-116587)', function (): void {
    21	    $lineas = lineasDelDockerfileDeLaApp();
    22	    $texto = implode("\n", $lineas);
    23	
    24	    $builder = [];
    25	    expect(preg_match('/^FROM dunglas\/frankenphp:(\d+\.\d+\.\d+)-builder-php(\d+\.\d+\.\d+)-alpine@sha256:[a-f0-9]{64} AS frankenphp-parcheado$/m', $texto, $builder))
    26	        ->toBe(1, 'falta la etapa frankenphp-parcheado fijada por versión completa y digest');
    27	
    28	    expect($texto)->toContain('-replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa')
    29	        ->and($texto)->toContain('../../go.sh install')
    30	        ->and($texto)->toContain("CustomVersion=FrankenPHP v{$builder[1]} PHP \$PHP_VERSION Caddy");
    31	
    32	    $final = [];
    33	    expect(preg_match('/^FROM dunglas\/frankenphp:(\d+\.\d+\.\d+)-php(\d+\.\d+\.\d+)-alpine@sha256:[a-f0-9]{64}$/m', $texto, $final))
    34	        ->toBe(1, 'falta la etapa final de FrankenPHP fijada por versión completa y digest');
    35	    expect([$final[1], $final[2]])->toBe([$builder[1], $builder[2]], 'la etapa de parche y la final deben ser la misma versión');
    36	
    37	    $indiceFinal = array_search($final[0], $lineas, true);
    38	    $indiceCopy = array_search('COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp', $lineas, true);
    39	    $indiceSinCap = null;
    40	    foreach ($lineas as $i => $linea) {
    41	        if (str_starts_with($linea, 'RUN cp /usr/local/bin/frankenphp /usr/local/bin/frankenphp.sincap')) {
    42	            $indiceSinCap = $i;
    43	        }
    44	    }
    45	
    46	    expect($indiceFinal)->toBeInt()
    47	        ->and($indiceCopy)->toBeInt('la etapa final no copia el binario parchado')
    48	        ->and($indiceSinCap)->toBeInt('se perdió el paso que descarta cap_net_bind_service');
    49	    expect($indiceCopy)->toBeGreaterThan($indiceFinal)
    50	        ->and($indiceSinCap)->toBeGreaterThan($indiceCopy);
    51	});
    52	
    53	it('la imagen de la app lleva PHP 8.5.13 o superior (CVE-2026-126714)', function (): void {
    54	    $etiquetas = [];
    55	    preg_match_all('/^FROM dunglas\/frankenphp:\S*?php(\d+\.\d+\.\d+)-alpine@/m', implode("\n", lineasDelDockerfileDeLaApp()), $etiquetas);
    56	
    57	    expect($etiquetas[1])->not->toBeEmpty('ninguna etapa de FrankenPHP fija la versión de PHP');
    58	    foreach ($etiquetas[1] as $php) {
    59	        expect(version_compare($php, '8.5.13', '>='))
    60	            ->toBeTrue("PHP {$php} trae CVE-2026-126714: la imagen no puede ser menor que 8.5.13");
    61	    }
    62	});
--- ImagenesBaseTest relevant ---
    90	    }
    91	    expect($base)->toContain('apk upgrade')
    92	        ->and($base)->not->toMatch('/apk\s+upgrade\s+-y/');
    93	});
    94	
    95	it('las bases de producción no traen compiladores', function (string $imagen): void {
    96	    $texto = strtolower(implode("\n", lineasDelDockerfile($imagen)));
    97	
    98	    expect($texto)->not->toMatch('/\b(rustup|cargo|build-base|build-essential)\b/')
    99	        ->and($texto)->not->toMatch('/\bgolang\b/');
   100	})->with(['php-runtime', 'data-runtime']);
   101	
   102	it('el archivo bake declara las tres imágenes y ninguna etiqueta flotante', function (): void {
   103	    $ruta = base_path('docker/base/docker-bake.hcl');
   104	    expect(is_file($ruta))->toBeTrue();
   105	    $bake = (string) file_get_contents($ruta);
   106	
   107	    foreach (IMAGENES_BASE as $imagen) {
   108	        expect($bake)->toContain("target \"{$imagen}\"");
   109	    }
   110	    expect($bake)->toContain('ghcr.io/buguenocesar92/hefesto-')
   111	        ->and($bake)->not->toContain(':latest');
   112	});
   113	
   114	it('la base PHP recompila FrankenPHP con el parche oficial de go-jose v3 (CVE-2026-116587)', function (): void {
   115	    $lineas = lineasDelDockerfile('php-runtime');
   116	    $texto = implode("\n", $lineas);
   117	
   118	    // Etapa de compilación: imagen builder oficial de la MISMA versión que la final, por digest.
   119	    expect($texto)->toMatch('/^FROM dunglas\/frankenphp:1\.13\.6-builder-php8\.5\.13-alpine@sha256:[a-f0-9]{64} AS frankenphp-parcheado$/m')
   120	        ->and($texto)->toContain('-replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa')
   121	        // Misma receta que alpine.Dockerfile de FrankenPHP: go.sh, mismos ldflags y nombre de versión.
   122	        ->and($texto)->toContain('../../go.sh install')
   123	        ->and($texto)->toContain('CustomVersion=FrankenPHP v1.13.6 PHP $PHP_VERSION Caddy')
   124	        ->and($texto)->toContain('-extldflags \'-Wl,-z,stack-size=0x80000\'')
   125	        ->and($texto)->toContain('setcap cap_net_bind_service=+ep /usr/local/bin/frankenphp')
   126	        // La etapa final toma solo el binario; no hereda compiladores.
   127	        ->and($texto)->toContain('COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp');
   128	
   129	    // La etapa final es la última y sigue saliendo de la imagen de producción, no de la builder.
   130	    $froms = array_values(array_filter($lineas, fn (string $l): bool => str_starts_with($l, 'FROM ')));
   131	    expect(end($froms))->toStartWith('FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:');
   132	});
   133	
   134	it('el Dockerfile de la base PHP dice cuándo quitar el parche de go-jose', function (): void {
   135	    $crudo = (string) file_get_contents(base_path('docker/base/php-runtime/Dockerfile'));
   136	
   137	    expect($crudo)->toContain('CVE-2026-116587')
   138	        ->and($crudo)->toContain('go-jose#314')
   139	        ->and($crudo)->toMatch('/QUITAR .*cuando/i');
   140	});
   141	
   142	it('la prueba de humo y el escaneo de la base PHP comprueban el parche de go-jose', function (): void {
   143	    $smoke = (string) file_get_contents(base_path('docker/base/php-runtime/smoke.sh'));
   144	    $script = (string) file_get_contents(base_path('tools/dev/base-images.sh'));
   145	
   146	    expect($smoke)->toContain('frankenphp build-info')
   147	        ->and($smoke)->toContain('v3.0.6-0.20261030183946-0e502b87c7aa')
   148	        ->and($smoke)->toContain('FrankenPHP v1.13.6')
   149	        ->and($smoke)->toContain('cap_net_bind_service');
   150	
   151	    // Segundo escaneo, solo para php-runtime: librerías enlazadas en binarios, SIN --ignore-unfixed ni ignorefile.
   152	    expect($script)->toMatch('/--pkg-types library(?![^\n]*--ignore-unfixed)[^\n]*hefesto-php-runtime:local/');
   153	});
   154	
   155	it('la prueba de humo exige la flecha del parche de go-jose y que la imagen final no traiga go', function (): void {
   156	    $smoke = (string) file_get_contents(base_path('docker/base/php-runtime/smoke.sh'));
   157	
   158	    // build-info se guarda para poder exigir la relación "=>" hacia la pseudo-versión parcheada:
   159	    // con la pseudo-versión suelta se aceptaría un binario que solo la menciona sin aplicarla.
   160	    expect($smoke)->toMatch('/build_info=.*frankenphp build-info/')
   161	        ->and($smoke)->toMatch('/=>.*v3\.0\.6-0\.20261030183946-0e502b87c7aa/');
   162	
   163	    // La imagen final no puede heredar el compilador de Go de la etapa de parche.
   164	    expect($smoke)->toMatch('/for bin in node npm go gcc make; do/');
   165	});
   166	
   167	it('el workflow de imágenes base no usa atestaciones de GitHub y sí firma y verifica con Cosign', function (): void {
   168	    $workflow = (string) file_get_contents(base_path('.github/workflows/base-images.yml'));
   169	
   170	    // GitHub no ofrece atestaciones en repos privados de una cuenta de usuario: el paso fallaba al publicar.
   171	    expect($workflow)->not->toContain('actions/attest')
   172	        ->and($workflow)->not->toContain('attestations: write')
   173	        ->and($workflow)->toContain('cosign sign --yes "$REFERENCIA"')
   174	        ->and($workflow)->toContain('cosign verify "$REFERENCIA"')
   175	        ->and($workflow)->toContain('id-token: write')
--- generated base php-runtime Dockerfile ---
     1	# Base de PRODUCCIÓN de la app Laravel: FrankenPHP + extensiones + paquetes de
     2	# sistema. Sin Node ni compiladores: la app los trae en su propia etapa si los
     3	# necesita. FrankenPHP 1.13.6 sobre PHP 8.5.13 (la 1.13.4 del Dockerfile raíz trae
     4	# CVE-2026-78661 en golang.org/x/net; PHP 8.5.13 es lo que cierra CVE-2026-126714
     5	# en las sesiones), con digest.
     6	
     7	# Etapa de compilación: FrankenPHP 1.13.6 recompilado con el parche oficial de go-jose v3.
     8	# CVE-2026-116587 (go-jose v3, DoS al validar un JWK con RSA): el binario oficial enlaza
     9	# go-jose v3.0.5 (vía smallstep/certificates) y no existe una v3.0.6. La rama v3 de go-jose
    10	# sí tiene el parche oficial fusionado (go-jose#314, commit 0e502b87c7aa), que se usa como
    11	# pseudo-versión v3.0.6-0.20261030183946-0e502b87c7aa. Se recompila con la MISMA receta del
    12	# alpine.Dockerfile de FrankenPHP v1.13.6, cambiando solo esa librería.
    13	# QUITAR esta etapa y el COPY de abajo cuando la base suba a un FrankenPHP que ya no enlace go-jose v3 <= 3.0.5.
    14	FROM dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:de4abd91e9e6b10e350d49f5a5a1900588cb52525a5ceeb2d255212a32311fd8 AS frankenphp-parcheado
    15	
    16	WORKDIR /go/src/app/caddy
    17	RUN go mod edit -replace=github.com/go-jose/go-jose/v3=github.com/go-jose/go-jose/v3@v3.0.6-0.20261030183946-0e502b87c7aa \
    18	    && go mod download github.com/go-jose/go-jose/v3 \
    19	    && go mod tidy
    20	
    21	WORKDIR /go/src/app/caddy/frankenphp
    22	RUN GOBIN=/usr/local/bin ../../go.sh install \
    23	        -ldflags "-w -s -extldflags '-Wl,-z,stack-size=0x80000' -X 'github.com/caddyserver/caddy/v2.CustomVersion=FrankenPHP v1.13.6 PHP $PHP_VERSION Caddy' -X 'github.com/caddyserver/caddy/v2.CustomBinaryName=frankenphp' -X 'github.com/caddyserver/caddy/v2/modules/caddyhttp.ServerHeader=FrankenPHP Caddy'" \
    24	        -buildvcs=true \
    25	    && setcap cap_net_bind_service=+ep /usr/local/bin/frankenphp \
    26	    && frankenphp version
    27	
    28	FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:8a71903362459768627d4b2af9cfb9bb0dfe4fe822cc486e265930f00c111ca6
    29	
    30	LABEL org.opencontainers.image.source="https://github.com/buguenocesar92/hefesto-scaffold" \
    31	      org.opencontainers.image.description="Base de produccion FrankenPHP 8.5 con extensiones PHP para apps Laravel de Hefesto" \
    32	      org.opencontainers.image.licenses="UNLICENSED"
    33	
    34	# El binario recompilado arriba, con go-jose v3 parcheado (CVE-2026-116587). Solo el binario:
    35	# la etapa final no hereda compiladores ni el código fuente.
    36	COPY --from=frankenphp-parcheado /usr/local/bin/frankenphp /usr/local/bin/frankenphp
    37	
    38	COPY --from=mlocati/php-extension-installer:2.13.2@sha256:4fd45396c16685266d32bf147a24ecd5e81029d3820295895bf4a90131190ac9 /usr/bin/install-php-extensions /usr/local/bin/
    39	
    40	# «apk upgrade» no acepta «-y» (rompe el build en Alpine).
    41	RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
    42	
    43	RUN install-php-extensions pdo_mysql pdo_pgsql pcntl opcache redis zip gd intl pcov
    44	
    45	RUN apk add --no-cache curl supervisor mariadb-client postgresql-client su-exec
    46	
    47	# pcov va apagado: se enciende solo al pedir cobertura.
    48	RUN echo "pcov.enabled=0" > /usr/local/etc/php/conf.d/zz-pcov.ini
    49	
    50	USER www-data
--- git diff check outside announced file ---
--- tracked .env names only (not contents) ---
.env.example
presets/astro-react/archivos/.env.tunnel.example
presets/terreno/archivos/.env.tunnel.example

web search: 
web search: "1.14.0-builder-php8.5.13" "sha256:" "dunglas/frankenphp" ...
web search: 
web search: site:hub.docker.com/layers/dunglas/frankenphp/1.14.0-builder-php8.5.13-alpine/images "Index digest" ...
web search: 
web search: https://hub.docker.com/r/dunglas/frankenphp/tags?name=1.14.0-php8.5.13-alpine
mcp: codex_apps/tinyfish.search started
mcp: codex_apps/tinyfish.search (completed)
mcp: codex_apps/tinyfish.fetch_content started
mcp: codex_apps/tinyfish.fetch_content (completed)
mcp: codex_apps/tinyfish.fetch_content started
mcp: codex_apps/tinyfish.fetch_content (completed)
mcp: codex_apps/tinyfish.search started
mcp: codex_apps/tinyfish.search (completed)
mcp: codex_apps/tinyfish.fetch_content started
mcp: codex_apps/tinyfish.fetch_content (completed)
codex
Resultado: no encontré cambios fuera de lo anunciado.

- El diff modifica únicamente [`Dockerfile`](/home/cesar/ai-worktrees/hefesto-deps-docker/Dockerfile): digest de `composer:2`, builder/runtime de FrankenPHP y `CustomVersion` a `v1.14.0`. `git diff --check` está limpio.
- Los tres digests corresponden a sus etiquetas: [`composer:2`](https://hub.docker.com/layers/library/composer/2/images/sha256-a1c1f770295f5ce9148a0024b9836281de4f5167f6af3674b9d3e04701a5f150), [builder](https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags/?name=1.14.0-builder-php8.5.13-alpine&page_size=100) y [runtime](https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags/?name=1.14.0-php8.5.13-alpine&page_size=100).
- La etapa de parche sigue siendo coherente: FrankenPHP 1.14.0 declara `go-jose/v3 v3.0.5` ([go.mod oficial](https://raw.githubusercontent.com/php/frankenphp/v1.14.0/caddy/go.mod)); el reemplazo apunta a una pseudo-versión válida cuyo commit es `0e502b87c7aa` ([Go proxy](https://proxy.golang.org/github.com/go-jose/go-jose/v3/@v/v3.0.6-0.20261030183946-0e502b87c7aa.info)).
- `CustomVersion`, builder y runtime quedan alineados con `FrankenphpParcheadoTest` ([test](/home/cesar/ai-worktrees/hefesto-deps-docker/tests/Feature/FrankenphpParcheadoTest.php:20)).

Nota no bloqueante: permanece preexistente el `COPY --from=composer:2` flotante en la línea 228; no forma parte de este diff.

REVISION: APROBADO
tokens used
184.913
Resultado: no encontré cambios fuera de lo anunciado.

- El diff modifica únicamente [`Dockerfile`](/home/cesar/ai-worktrees/hefesto-deps-docker/Dockerfile): digest de `composer:2`, builder/runtime de FrankenPHP y `CustomVersion` a `v1.14.0`. `git diff --check` está limpio.
- Los tres digests corresponden a sus etiquetas: [`composer:2`](https://hub.docker.com/layers/library/composer/2/images/sha256-a1c1f770295f5ce9148a0024b9836281de4f5167f6af3674b9d3e04701a5f150), [builder](https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags/?name=1.14.0-builder-php8.5.13-alpine&page_size=100) y [runtime](https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags/?name=1.14.0-php8.5.13-alpine&page_size=100).
- La etapa de parche sigue siendo coherente: FrankenPHP 1.14.0 declara `go-jose/v3 v3.0.5` ([go.mod oficial](https://raw.githubusercontent.com/php/frankenphp/v1.14.0/caddy/go.mod)); el reemplazo apunta a una pseudo-versión válida cuyo commit es `0e502b87c7aa` ([Go proxy](https://proxy.golang.org/github.com/go-jose/go-jose/v3/@v/v3.0.6-0.20261030183946-0e502b87c7aa.info)).
- `CustomVersion`, builder y runtime quedan alineados con `FrankenphpParcheadoTest` ([test](/home/cesar/ai-worktrees/hefesto-deps-docker/tests/Feature/FrankenphpParcheadoTest.php:20)).

Nota no bloqueante: permanece preexistente el `COPY --from=composer:2` flotante en la línea 228; no forma parte de este diff.

REVISION: APROBADO
