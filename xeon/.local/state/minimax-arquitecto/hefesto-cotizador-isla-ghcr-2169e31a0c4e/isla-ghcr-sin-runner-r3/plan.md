# isla-ghcr-sin-runner-r3: el cotizador publica su imagen en GHCR y se despliega con isla-desplegar, sin runner en la isla

Hefesto, zona sensible (despliegue, secretos, privilegios de base y superficie pública). Construye sonnet; revisa Copilot (cuenta 2).
Pedido de dev-8e del 4-dic: la isla la crea dev-71 en infra-contabo con `runner: false` (auditoría A-2: un runner permanente controla el dockerd rootless de la isla y puede leer sus secretos), igual que calify.
Por qué r3: la r2 paró con razón por el init de Postgres (`../isla-ghcr-sin-runner-r2/bloqueo.md`): `./docker/postgres-init` contiene `01-bd-de-pruebas.sql`, que en producción referencia el rol `sistema` (ya no existe), aborta el init y además crearía bases de prueba en producción.
La r3 sigue desde el árbol sin commitear de la r2 (tests escritos, `imagen.yml`, workflows borrados, `.github/actionlint.yaml`, `check-workflow-runners.*`, script del rol).

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- **`.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml`** corren en `runs-on: [self-hosted, isla-hefestocotizador]`. Con `runner: false` ese runner no existirá y los jobs quedarían en cola para siempre. Además construyen la imagen dentro de la isla.
- **Nombres acordados con dev-71:** slug `hefestocotizador`, entrada por túnel, backoffice solo por VPN en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`.
- **Cómo despliega `isla-desplegar`** (infra-contabo, `roles/islas/files/isla-desplegar`):
  1. hace `pull` de las imágenes con la etiqueta del SHA que recibe, saltándose las que tienen `build:` (`--ignore-buildable`);
  2. hace `up -d --wait --no-build` con `APP_REVISION=<etiqueta>`;
  3. sondea `/readyz` dentro de cada servicio de `ISLA_READYZ_SERVICIOS`;
  4. si algo falla, vuelve a la etiqueta anterior (no revierte migraciones).

  El login a GHCR lo hace la isla, con una unidad de usuario y un PAT `read:packages`. Por eso la imagen tiene que estar en un registro y el compose no puede tener `build:` en los servicios de la app.
- **`docker-compose.endurecido.yml`** tiene varios problemas:
  - `:42-47`: `x-laravel` construye en la isla (`build:` con el secreto `composer_auth`) y etiqueta `${ISLA_SLUG}-app:…`.
  - `:122-149`: el `gateway` construye desde `./gateway-go`, un directorio que no existe en el repo. Hoy el compose endurecido no se puede construir.
  - `:171-190`: `cloudflared-admin` publica el backoffice por un túnel. dev-71 pide que el admin salga solo por VPN, en un puerto de la isla.
  - `:281-283`: `POSTGRES_USER=sistema` crea un superusuario con BYPASSRLS y api, backoffice, worker y scheduler entran con ese mismo rol.
  - Varios comentarios nombran `gateway`, `cloudflared-admin`, `Cloudflare Access` o `build` (cabecera, redes, bloque de secretos, y p. ej. `:271` «invisible para el gateway y los túneles»).
- **`/readyz` ya existe** (`bootstrap/app.php:43`). La API pública ya trae sus topes por IP y global (`routes/api.php:88`, `throttle:cotizador.public`).
- **Secretos de archivo:** `app/Support/Despliegue/SecretosDeArchivo.php:34-54`: bucle genérico `*_FILE` que carga cualquier `X_FILE` bajo `/run/secrets/`. `CF_ACCESS_CLIENT_ID_FILE` y `CF_ACCESS_CLIENT_SECRET_FILE` entran por ese bucle sin código nuevo (no se añade ningún manejo especial); los fallos cerrados están en `:41-43` (ausente o ilegible) y `:47-49` (vacío).
- **Requisito de retención (César, 6-dic, vía dev-8e):** los respaldos del cotizador (y de registro) se retienen unos 4 meses: 7 diarios, 4 semanales y 3 mensuales. Cuando el cotizador tenga política de privacidad, debe declarar ese mismo plazo (la política queda fuera de este PR; ver «Fuera de alcance»). Este PR lo documenta en `## Respaldos` (frase 9c de (c)).
- **Backoffice y API por el túnel:** `EnsureVpnOrTunnelAccess.php:113-155`. `/api/v1/*` pasa por el túnel solo con el Service Token (`CF-Access-Client-Id/Secret`; variables `CF_ACCESS_CLIENT_ID` y `CF_ACCESS_CLIENT_SECRET` en `config/headless.php:35,37`). El backoffice se valida por IP de origen VPN.
- **`FronteraDeRol`** (`app/Http/Middleware/FronteraDeRol.php:31-38`): con `HEFESTO_ROL=api` solo sirve `/api/v1/*` y sondas (ver «Fuera de alcance»).
- **Referencias:** calify-fit-api `docker-compose.endurecido.yml` (backoffice con `ports: ["${ISLA_BIND_IP:?…}:${ISLA_PUERTO_ADMIN:?…}:8000"]` y `net-private-admin` NO internal, porque Docker no publica puertos de una red interna); infra-contabo `docs/runbook-isla-calify.md` §6 (despliegue y migraciones a mano).
- **Por qué el init de desarrollo importa:** el `docker-compose.yml` de desarrollo monta `./docker/postgres-init` entero (sin `COTIZADOR_DB_APP_USER` ni su secreto). Si el script del rol quedara ahí, rompería el init de desarrollo; por eso vive en `docker/postgres-rol-app/`.

### Falso positivo de la crítica de otra casa (ronda 15, objeción 3)
- «`find … | grep -q .` falla abierta por SIGPIPE con `pipefail`»: esa tubería corre DENTRO del contenedor, en el `sh -c '…'` de `docker run`, que es otra shell sin `pipefail`. Ahí el estado de la tubería es el de `grep`, así que una coincidencia sale 0 y el `if` hace `exit 1`. El `set -euo pipefail` del `run` de bash no llega al `sh` del contenedor. Opus lo vio igual en la ronda 14. Las tuberías del lado de bash (historial y entorno) ya no usan `grep -q` tras `printf` (`<<<`).

### Verificado por el arquitecto (crítica 13, 2026-12-06)
- `--base` existe en ambos escáneres: `red-team-fuzzer --help` → `usage: red-team-fuzzer [-h] [--base BASE] …` y `universal-pattern-detector --help` → `[--base BASE]` («ref git contra la que se calcula el diff»), en `/usr/local/bin`.

### Verificado por el arquitecto (crítica 12, 2026-12-06)
- El `diff` de `docker-compose.prod.yml` con `php` + `Symfony\Component\Yaml` (Verificación final) corre y sale 0 sobre el árbol actual.
- `actionlint` acepta el literal nuevo de `vendor/` (con `test -d /app/vendor`): rc=0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es configuración de CI y de compose, con sus tests de contrato.

## Decisiones (no se discuten en la construcción)

1. **Sin gateway.** El túnel `cloudflared` reenvía directo a `api:8000`: se une a `net-api-core` y a `net-public-edge` (su salida), nunca a `net-data-vault`; `cloudflared.depends_on` es exactamente `api: {condition: service_healthy}`. Se borran el servicio `gateway` y su secreto `gateway_hmac_secret`. Adoptar el gateway del scaffold queda fuera de alcance.
2. **Sin `cloudflared-admin`** ni su secreto `cloudflared_admin_tunnel_token`. El `backoffice` publica `"${ISLA_BIND_IP:?ISLA_BIND_IP sin definir}:${ISLA_PUERTO_ADMIN:?ISLA_PUERTO_ADMIN sin definir}:8000"`, el **único** `ports` del compose. `net-private-admin` deja de ser `internal` (Docker no publica puertos de redes internas) y solo el backoffice está en ella: el backoffice tiene salida, mitigada por el cortafuegos del host.
3. **Una sola imagen para api, backoffice, worker y scheduler:** `image: ${COTIZADOR_IMAGEN:-ghcr.io/hefesto-spa/hefesto-cotizador}:${APP_REVISION:?APP_REVISION sin definir}`; sin `build:` y sin el secreto `composer_auth`; el bloque `secrets:` queda solo con secretos de ejecución. Comentarios del compose: todo comentario que nombre `gateway`, `cloudflared-admin`, `Cloudflare Access` o `build` se reescribe (cabecera, redes, secretos y cualquier otro, sin lista de líneas).
4. **Workflow nuevo `.github/workflows/imagen.yml`** (los `env:` exactos por paso están en el «Contrato consolidado»):
   - **disparadores:** `push` a `main` y `workflow_dispatch`. Nada de `pull_request` ni `pull_request_target`;
   - **condición del job:** `github.repository == 'Hefesto-spa/hefesto-cotizador' && github.ref == 'refs/heads/main'`;
   - **runner y permisos:** `runs-on: ubuntu-24.04`. Permisos por defecto `contents: read`; el job suma `packages: write`, sin otros;
   - **checkout:** la misma acción fijada por SHA que usa `ci.yml`, con `persist-credentials: false`;
   - **construcción:** `docker build --pull --secret id=composer_auth,env=COMPOSER_GH_TOKEN -t "$IMAGEN" .`, con `IMAGEN` definida en `jobs.imagen.env` como `ghcr.io/hefesto-spa/hefesto-cotizador:${{ github.sha }}` y `COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}` solo en el `env:` de ese paso. Si el token falta, el paso falla con `::error::`;
   - **comprobación (fallo cerrado):** paso `Comprobar que la imagen no lleva credenciales`, con `shell: bash` y `set -euo pipefail` al inicio de su `run`, distinto del paso de `docker build`. Forma exacta en el «Contrato consolidado»;
   - **login:** paso con `env:` exactamente `{GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}}` y `run` `echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin` (`GITHUB_ACTOR` lo define el runner; no se declara en `env:`);
   - **publicación:** `docker push "$IMAGEN"` de la etiqueta del SHA. Nunca `latest` ni otra etiqueta mutable, ni `docker tag`. Termina con `docker logout ghcr.io` en un paso con `if: always()`;
   - **sin acciones de terceros:** sin docker/login-action ni build-push-action; el CLI de docker del runner basta;
   - **concurrencia:** `concurrency: {group: imagen-main, cancel-in-progress: false}`;
   - ninguna expresión `${{ … }}` dentro de un `run:` de `imagen.yml`; `secrets.` solo en los pasos de build y de login.
5. **Se borran `.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml`.** Ningún workflow usa `self-hosted`. `.github/actionlint.yaml` (ya con `self-hosted-runner: {labels: []}`), `tools/security/check-workflow-runners{,.test}.sh` y `tests/Feature/CiSinXeonTest.php` ya están en su estado final desde la r2: solo se verifican, no se reescriben. `README.md`, `.env.example` y SOLO los comentarios de `docker-compose.prod.yml` (`:5`, `:29`) dejan de nombrar `desplegar.yml` y `migrar.yml` y remiten a `README-despliegue.md`; en `docker-compose.prod.yml` no cambia ninguna clave YAML. En `.env.example` solo se reescriben los comentarios que nombran `desplegar.yml`/`migrar.yml`; no se agrega, quita ni descomenta ninguna línea `NOMBRE=` (las variables que solo interpola Compose, como `DB_ADMIN_USERNAME`, `ISLA_PUERTO_ADMIN`, `HEFESTO_VPN_CIDRS` o `COTIZADOR_IMAGEN`, se documentan en el README, no ahí).
6. **`README-despliegue.md`** documenta el despliegue sin runner (reescribe introducción, `## El contrato`, `## Primera vez`, `### Runbook de arranque`, `### Tensiones con la especificación`, `## Riesgo residual`, `## Respaldos`):
   - de dónde sale la imagen (`imagen.yml`, la etiqueta es el SHA de main);
   - el despliegue como usuario de la isla, desde `~/repo` (el `cd` importa): primero `cd ~/repo` y `git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>`, y como último paso del bloque exactamente la línea `ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>` (sin el `git`); infra (dev-71) provee una credencial de solo lectura del repo (deploy key; hoy la org tiene deshabilitadas las deploy keys, mismo bloqueo que hefesto-registro);
   - las migraciones a mano, antes del despliegue (`migrate --pretend`, revisar el SQL, luego `migrate --force`). Toda migración debe ser compatible con la versión anterior, porque isla-desplegar no revierte migraciones. Una extensión de Postgres nueva la crea el rol de administración antes de migrar (el rol de aplicación no es superusuario);
   - la tabla de secretos por consumidor, las variables que interpola el compose, que la entrada pública es el túnel (cloudflared → api:8000) y que el backoffice sale solo por VPN;
   - que la isla usa el endurecido y `docker-compose.prod.yml` queda para el camino no-isla;
   - las frases literales y reglas del «Contrato consolidado», incluido el procedimiento de base ya inicializada y los límites de exposición del backoffice.
   - sin runner: PAT `read:packages` a cargo de infra (de ámbito de cuenta), checkout en `~/repo`, primer arranque según el runbook. Esa idea se escribe sin nombrar la variable, exactamente: «El token de Composer no está en el app.env ni en los secretos de la isla.» (la única mención de `COMPOSER_GH_TOKEN` en el README es la frase 6 de (c)).
7. **Rol de administración separado del rol de aplicación en PostgreSQL**, como calify (bloqueante de producción pedido por dev-8e):
   - **servicio `db`:**
     - `POSTGRES_USER: ${DB_ADMIN_USERNAME:-cotizador_admin}`, con `POSTGRES_PASSWORD_FILE: /run/secrets/db_admin_password`;
     - `COTIZADOR_DB_APP_USER: ${DB_USERNAME:-cotizador_app}` y `COTIZADOR_DB_APP_PASSWORD_FILE: /run/secrets/db_app_password`;
     - `PGDATA: /var/lib/postgresql/data/pgdata`;
     - secretos `db_db_admin_password` (archivo `${ISLA_SECRETOS}/db/db_admin_password`) y `db_db_password` (archivo `${ISLA_SECRETOS}/db/db_password`, target `db_app_password`);
     - volúmenes: los de la sección (f) del «Contrato consolidado», nunca `./docker/postgres-init` ni `01-bd-de-pruebas.sql`;
     - el healthcheck no cambia;
   - **app** (`x-laravel-entorno`): `DB_USERNAME: ${DB_USERNAME:-cotizador_app}`; sigue con su secreto `db_password`, que es la clave del rol de aplicación;
   - **script `docker/postgres-rol-app/10-rol-de-aplicacion.sh`:** el que la r2 ya dejó en el árbol (copia del de calify-fit-api con el prefijo `CALIFY_` cambiado por `COTIZADOR_`); no se vuelve a descargar nada, solo se mueve desde `docker/postgres-init/`. Crea el rol con `NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`, CONNECT y TEMPORARY sobre la base, y lo hace dueño de `public`. Rechaza que el rol de aplicación sea igual a POSTGRES_USER. La clave se lee dentro de psql, nunca por la línea de órdenes ni por el log. Es ejecutable (`git update-index --chmod=+x`). `docker/postgres-init/` queda solo con `01-bd-de-pruebas.sql`, como en origin/develop;
   - **migraciones:** corren con el rol de aplicación (`php artisan migrate`, desde un servicio de la app); el dump de infra usa el rol de administración;
   - el cotizador no usa RLS ni `tenant_id` hoy (no hay `CREATE POLICY` en `database/`); el rol es NOBYPASSRLS para que una política futura no se salte.
8. **Entorno de la app (`x-laravel-entorno`):** `HEFESTO_VPN_CIDRS: ${HEFESTO_VPN_CIDRS:?HEFESTO_VPN_CIDRS sin definir}` (el `--env-file` solo interpola; sin esto la app usaría su valor por omisión) y `TRUSTED_PROXIES: ${TRUSTED_PROXIES:?…}` (`:79`; vale `ISLA_SUBRED`, porque con dockerd rootless la app ve como origen la puerta de enlace de su red y el operador llega por vps-ingress, que pone `X-Forwarded-For`).
9. **Secretos por servicio** (YAML no combina listas con `<<`): `api.secrets` es exactamente, en este orden, los cinco de `x-laravel` (`docker-compose.endurecido.yml:53-63`, mismas formas source/target y mismos nombres actuales: `{source: app_app_key, target: app_key}`, `{source: app_db_password, target: db_password}`, `{source: app_redis_password, target: redis_password}`, `{source: app_aws_access_key_id, target: aws_access_key_id}`, `{source: app_aws_secret_access_key, target: aws_secret_access_key}`), luego `{source: app_cf_access_client_id, target: cf_access_client_id}` y `{source: app_cf_access_client_secret, target: cf_access_client_secret}`. Backoffice, worker y scheduler llevan exactamente los cinco. En `api.environment` (nunca en `x-laravel-entorno`): `CF_ACCESS_CLIENT_ID_FILE: /run/secrets/cf_access_client_id` y `CF_ACCESS_CLIENT_SECRET_FILE: /run/secrets/cf_access_client_secret`. En `secrets:` de nivel superior: `app_cf_access_client_id: {file: ${ISLA_SECRETOS}/app/cf_access_client_id}` y `app_cf_access_client_secret: {file: ${ISLA_SECRETOS}/app/cf_access_client_secret}`. Solo `api` los monta.

10. **Política de workflows del scaffold (acordado con dev-b6, que la fusiona en develop):** `imagen.yml` cumple el checker canónico, copiado en `.superpowers/minimax/isla-ghcr-sin-runner-r3/check-workflow-policy-canonico.sh`: `permissions:` de nivel superior (nunca read-all/write-all); toda `uses:` fijada por SHA de 40 caracteres con el tag en comentario (el mismo SHA de checkout que ya fija `ci.yml:77`, `actions/checkout@3d3c42e…`; si `ci.yml` dejara de fijarlo, `bloqueo.md` con la versión y PARA: no se busca el SHA en la red); todo job con `timeout-minutes` entre 1 y 60; `concurrency` con `cancel-in-progress: false` (ya lo pide la Decisión 4); sin `pull_request_target` ni `curl|sh`. El checker se corre solo sobre un directorio temporal que contiene únicamente `imagen.yml` (comando literal en «Comandos de verificación», Verde): los demás workflows no se evalúan ni se tocan en este carril.

## Contrato consolidado

Listas cerradas y literales; los tests afirman exactamente esto.

### (a) `env:` de cada paso de `imagen.yml`

- `jobs.imagen.env`: `IMAGEN: ghcr.io/hefesto-spa/hefesto-cotizador:${{ github.sha }}`. Es la única `${{ … }}` fuera de `secrets.`; ninguna `${{` aparece en ningún `run:`.
- Paso de build: `env` = `{COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}}`.
- Paso `Comprobar que la imagen no lleva credenciales`: sin `env:` propio y sin `secrets.`.
- Paso de login: `env` = exactamente `{GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}}`; `run` con el literal `docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin`.
- Paso de push y paso `docker logout ghcr.io` (`if: always()`): sin `env:` propio y sin `secrets.`.
- `secrets.` aparece solo en el build y el login. Ningún `:latest` ni `docker tag`.
- Paso de comprobación, `run` sin comentarios, `shell: bash`, `set -euo pipefail` al inicio:
  - una línea (trim) **igual** a: `docker run --rm --network none --entrypoint sh "$IMAGEN" -c 'for ruta in /app/.env /app/.env.host /app/auth.json; do if [ -e "$ruta" ]; then echo "La imagen contiene $ruta y no debería." >&2; exit 1; fi; done'`, sin `if` alrededor;
  - `historial="$(docker history --no-trunc --format '{{.CreatedBy}}' "$IMAGEN")"` y después `if grep -qF COMPOSER_GH_TOKEN <<<"$historial"; then …; exit 1; fi` (sin tubería: con `pipefail`, `printf | grep -q` puede devolver 141 por SIGPIPE y dejar pasar el token);
  - una línea (trim) **igual** a: `docker run --rm --network none --entrypoint sh "$IMAGEN" -c 'test -d /app/vendor || { echo "La imagen no trae /app/vendor." >&2; exit 1; }; if find /app/vendor -path "*/.git/config" -exec grep -lE "://[^/@[:space:]]+@" {} + | grep -q .; then echo "Un remoto de vendor/ lleva credenciales." >&2; exit 1; fi'`, sin `if` alrededor (los paquetes `hefesto/*` se instalan desde fuente con su `.git/` y `Dockerfile:267` copia `vendor/` entero);
  - `entorno="$(docker image inspect --format '{{json .Config.Env}}' "$IMAGEN")"` y después `if grep -qE 'COMPOSER_AUTH|GITHUB_TOKEN' <<<"$entorno"; then …; exit 1; fi` (sin tubería);
  - el `run` contiene `{{.CreatedBy}}` (plantilla Go, válida);
  - NO casan `/docker history[^\n]*\|/`, `/docker image inspect[^\n]*\|/`, `/printf[^\n]*\|\s*grep\s+-q/` ni `/if\s+docker run/`, y no contiene `|| true`, `|| :` ni `set +e`;
  - la regla general sobre cada `run` de `imagen.yml` es `/\$\{\{/` (no debe casar).

### (b) Tabla de secretos (README, una fila por consumidor; archivos en `${ISLA_SECRETOS}/<consumidor>/<archivo>`)

Va dentro de `### Qué exige del host` de `## Despliegue endurecido` y **reemplaza** a la tabla de `README-despliegue.md:215-221`; es la única tabla de secretos del README (`DocumentacionDelDespliegueEndurecidoTest.php:37-52` busca las rutas solo en `seccionDelDespliegueEndurecido()`, `:12-23`).

Cada fila empieza con `| <consumidor>` y escribe las rutas como `` `<consumidor>/<archivo>` `` entre backticks:

| Consumidor | uid:gid | Archivos |
|---|---|---|
| app (api, backoffice, worker, scheduler) | 82:82 | `app/app_key`, `app/db_password`, `app/redis_password`, `app/aws_access_key_id`, `app/aws_secret_access_key`; solo `api` suma `app/cf_access_client_id` y `app/cf_access_client_secret` |
| db | 70:70 | `db/db_admin_password` y `db/db_password` (la clave del rol de aplicación, con la que el init crea el rol) |
| redis | 999:1000 | `redis/redis_password` |
| cloudflared | 65532:65532 | `cloudflared/tunnel_token` |

- Se conserva `DocumentacionDelDespliegueEndurecidoTest.php:37-52` (cada secreto del compose nombrado entre backticks como ruta relativa). Se reemplaza la regex de `:83`, que también casaba con la tabla de servicios, por un test por fila: R4 exige primero que exista exactamente una línea que case `/^\| app \(api, backoffice, worker, scheduler\) \|/m` (`preg_match_all(...)` → `toBe(1)`), y lo mismo con `/^\| db \|/m`, `/^\| redis \|/m` y `/^\| cloudflared \|/m`; después afirma que esa línea contiene su `uid:gid` (82:82, 70:70, 999:1000, 65532:65532) y cada `<consumidor>/<archivo>`.

- La fila de db (o la frase inmediatamente siguiente) dice que el dueño en el host se calcula con `/etc/subuid` para 70:70 (secretos legibles en rootless).
- Si falta o está vacío `cf_access_client_id` o `cf_access_client_secret`, `api` no arranca (`SecretosDeArchivo.php:41,47`) e `isla-desplegar` revierte.
- Las variables de Cloudflare Access se llaman `CF_ACCESS_CLIENT_ID` y `CF_ACCESS_CLIENT_SECRET` (`config/headless.php:35,37`); en el contenedor `api` llegan como `CF_ACCESS_CLIENT_ID_FILE` y `CF_ACCESS_CLIENT_SECRET_FILE`. El README nombra `Service Token` y esas variables, sin valores.
- La validación es por fila: cada consumidor aparece en una fila con su `uid:gid` y sus archivos.

### (c) Frases literales del README que exigen los tests

Cada una aparece tal cual:
1. «`~` es el HOME de `isla-<slug>` (`/srv/islas/<slug>`); todas las órdenes se corren como ese usuario»
2. «`HEFESTO_VPN_CIDRS` nunca incluye `ISLA_SUBRED` ni redes de Docker: marcaría como VPN al contenedor `cloudflared` y a todo Internet.» (más: el acceso al backoffice es por vps-ingress; `HEFESTO_VPN_CIDRS` es variable obligatoria del app.env que interpola el compose)
3. «El puerto de administración solo acepta conexiones desde vps-ingress (cortafuegos del host, también sobre `lo`), o se publica en un `bind` que las otras islas no alcanzan.»
4. «La regla de entrada del túnel en el panel de Cloudflare se limita a la ruta `^/api/`, con una regla final 404; `/healthz`, `/readyz` y `/up` no se publican.»
5. «La isla no usa `gateway` (fuera de alcance).»
6. «`COMPOSER_GH_TOKEN` es un secreto del repositorio en GitHub que solo lee `imagen.yml`.»
7. `TRUSTED_PROXIES` del app.env vale `ISLA_SUBRED` (cita del compose `:79`).
8. Otras afirmaciones por subcadena: `'VPN'` (backoffice; sustituye a `'Cloudflare Access'` de `DocumentacionDelDespliegueEndurecidoTest.php:58`), `'Service Token'`, `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`, `pgdata/PG_VERSION`, `REASSIGN OWNED BY`, `remote_ip`, `segunda capa salvo origen local`, `net-private-admin` y `internal` (Docker no publica puertos de redes internas), `docker-compose.prod.yml` (`:67`), y que el runbook define `APP_REVISION`.
9. Base de datos: el init solo corre si no existe `${ISLA_DATOS}/postgres/pgdata/PG_VERSION`. Con base ya inicializada, el `exec` del script (`APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec db /docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh`; el script lee `POSTGRES_USER`, `POSTGRES_DB` y el secreto montado) solo sirve si el clúster se creó con este compose (mismo `DB_ADMIN_USERNAME`) y el rol de aplicación todavía no existe (`\du`). En cualquier otro caso: sin datos que conservar, se para `db` y se vacía `${ISLA_DATOS}/postgres`; con datos, procedimiento manual con `REASSIGN OWNED BY <rol viejo> TO <rol de aplicación>` como administración, revisado antes.
9b. `## Respaldos`: «El dump de la isla lo fija `docker-compose.endurecido.yml` (`${ISLA_SLUG}-db`) y entra con `DB_ADMIN_USERNAME` (`cotizador_admin`).» (reemplaza la frase de `README-despliegue.md:146` que nombra `docker-compose.prod.yml` como el que fija el contenedor; afirmada en `DocumentacionDelDespliegueEndurecidoTest`).
9c. `## Respaldos`: «Los respaldos se retienen unos 4 meses: 7 diarios, 4 semanales y 3 mensuales. La política de privacidad, cuando exista, declara el mismo plazo.» (requisito de César; afirmada en `DocumentacionDelDespliegueEndurecidoTest` con `str_contains`).
10. `## Riesgo residual`: otros procesos del host (incluidas otras islas) pueden abrir `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}` y falsear `X-Forwarded-For`, porque la app confía en `ISLA_SUBRED`; la comprobación de la app es «segunda capa salvo origen local». En `### Tensiones con la especificación`: `net-private-admin` no es `internal`, así que el backoffice tiene salida (mitigada por el cortafuegos del host), y vps-ingress **debe** filtrar la ruta del admin por IP de origen VPN (`remote_ip`).
11. `### Runbook de arranque` (bloque cercado) en este orden: exporta `APP_REVISION`; `cd ~/repo`; `git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>`; antes de (1), el bloque dice que todos los archivos de la tabla (b), incluidos `app/cf_access_client_id` y `app/cf_access_client_secret`, deben existir con su dueño antes de `migrate` (`SecretosDeArchivo` falla cerrado y `run --rm api` los monta); tras el checkout, la línea `test "$(stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh)" = 755 || chmod 0755 docker/postgres-rol-app/10-rol-de-aplicacion.sh` (el script lo ejecuta uid 70, un subuid del dockerd rootless; con umask 077 `git checkout` lo deja 0700 y el init aborta); (1) `up -d db redis`; (2) comprobar el rol de aplicación (`psql` como administración, `\du`); (3) `migrate --pretend`, revisar, `migrate --force`; (4) como **último paso del bloque**, exactamente la línea `ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>` (sin el `git`). Dice que `run --rm api` espera a la base sin límite (`docker/docker-entrypoint.endurecido.sh:35-37`). El test afirma, dentro de ese bloque, la subcadena `stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh`, que `strpos('cf_access_client_id') < strpos('migrate --pretend')`, y `strpos('cd ~/repo') < strpos('checkout --detach') < strpos('up -d db redis') < strpos('migrate --pretend') < strpos('migrate --force') < strpos(<línea completa de isla-desplegar>)`, y que esa línea completa es la última del bloque (no basta `strpos('/usr/local/sbin/isla-desplegar')`).
12. `## Cada despliegue (\`isla-desplegar\`)` y `## Migraciones (a mano)`: cada uno abre su bloque cercado con `cd ~/repo` y el `git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>` del `<sha>`, seguido de la misma línea `test "$(stat -c %a …)" = 755 || chmod 0755 …` de (c).11 (el test afirma su subcadena `stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh` en `## Cada despliegue`). En `## Cada despliegue` el bloque termina con la línea completa de `isla-desplegar` de (c).11, y el test afirma `strpos('cd ~/repo') < strpos('checkout --detach <sha>') < strpos(<línea completa>)`.
13. Orden de comando (cada línea no comentada de bloque cercado con `docker compose` en las secciones de la isla, definidas en (e)): empieza literalmente con `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml ` (afirmado con `str_starts_with`; incluye `exec db …` y el `\du`, cuya línea literal es `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\du"'` — las comillas simples hacen que expanda el contenedor, no el host; sin `cd … && docker compose`); el `--env-file` es siempre el literal `~/config/app.env` (no `$ISLA_ENV_FILE`); ninguna línea de esos bloques casa con `/^\s*[A-Za-z_]+="[^"]*~\//` (sin `C="…"`).

### (d) Cadenas prohibidas y su alcance

- **README, secciones de la isla** (definidas en (e)), sin distinguir mayúsculas: `gateway`, `cloudflared-admin`, `backoffice detrás de Cloudflare Access`, `db_root_password`, `DESPLIEGUE_ISLA`, `$C build`, y `COMPOSER_GH_TOKEN`. Antes de buscar, el test quita solo las frases 5 y 6 de (c).
- **Todo `README-despliegue.md` salvo la sección `## Desarrollo local…`:** `DESPLIEGUE_ISLA`, `islas_runner_tokens`, `self-hosted` y `COMPOSER_GH_TOKEN` (salvo la frase 6 de (c)).
- **Texto completo de `docker-compose.endurecido.yml`, comentarios incluidos:** `gateway`, `cloudflared-admin`, `Cloudflare Access`, ` build:` y `docker compose build`.
- **Servicios y secretos que no existen en el compose:** `gateway`, `cloudflared-admin`, `composer_auth`, `gateway_hmac_secret`, `cloudflared_admin_tunnel_token`.
- **`imagen.yml`:** `:latest`, `docker tag`, acciones de terceros, `pull_request`, `pull_request_target`.
- **Workflows:** `self-hosted` en cualquier workflow de `.github/workflows/` (y `presets/*/archivos/.github/workflows/` si existe); etiquetas `isla-*` en `runs-on` (se miran `runs-on` y líneas YAML no comentadas; un comentario que nombre `isla-desplegar` es válido).
- **README completo, `.github/workflows/imagen.yml` y `tests/Feature/WorkflowDeDespliegueTest.php`:** la palabra `inmutable` (sin distinguir mayúsculas). Se reescriben `imagen.yml:5` y `WorkflowDeDespliegueTest.php:9` y `:145` (comentario y nombre del caso) como «etiqueta del SHA de main; GHCR permite volver a publicarla, por eso el arquitecto registra el digest de cada publicación», conservando la mención a `isla-desplegar` del comentario de `imagen.yml`. Lo afirma un caso nuevo en `WorkflowDeDespliegueTest.php`, nombre exacto `it('ni el README, ni imagen.yml, ni este test llaman inmutable a la etiqueta', …)`, con la aguja concatenada `'inmu'.'table'` y `stripos(...) === false` sobre los tres archivos completos, sin excluir ninguno.
- **`## Despliegue endurecido`:** no contiene `Cloudflare Access` salvo en frases que contienen `Service Token` (caso R5). En la tabla «Qué corre y en qué red» la fila de `backoffice` dice «VPN» y `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}` y no hay fila de `cloudflared-admin` (hoy `README-despliegue.md:181-185`); en `### Tensiones`, la frase de `:281` pasa a «Desde fuera, al panel lo protegen la VPN, el filtro `remote_ip` de vps-ingress y la sesión con segundo factor. Una API comprometida llega a `backoffice:8000` por `net-data-vault`, y como `TRUSTED_PROXIES` confía en `ISLA_SUBRED`, puede falsear `X-Forwarded-For`: frente a ella solo queda la sesión con segundo factor (riesgo residual; lo cierra el carril «aislar el backoffice de la api»).». R5 afirma la subcadena `aislar el backoffice de la api`. La etiqueta se describe como «una etiqueta por commit; GHCR permite volver a publicarla (por ejemplo, con `workflow_dispatch`), así que no garantiza integridad: el arquitecto registra el digest de cada publicación» (GHCR permite volver a publicar `:<sha>` a quien tenga `packages: write`; firmar con cosign queda fuera de alcance y reporte.md anota el riesgo).
- **Script/tests:** clave de la base como argumento; en `RolDeAplicacionPostgresTest.php`, la aguja concatenada `'DB::statement("DROP OWNED'.' BY'` no aparece en el archivo.
- **`docker/postgres-init`:** ni el texto completo de `docker-compose.endurecido.yml` ni el de `tests/Feature/RolDeAplicacionPostgresTest.php` contienen esa cadena (el docblock y la constante de `:10-15` pasan a `docker/postgres-rol-app/…`). Los tests que afirman su ausencia arman la aguja concatenada (`'docker/postgres'.'-init'`) para no contenerla ellos mismos.

### (e) Secciones del README y su delimitación

- Cada sección va desde su línea `^## ` hasta la siguiente `^## ` (nivel 2 exacto), con sus `###` incluidos.
- «Secciones de la isla» = las que empiezan por `## El contrato`, `## Primera vez`, `## Despliegue endurecido`, `## Cada despliegue (\`isla-desplegar\`)` y `## Migraciones (a mano)` (con sus `###`). La regla de `docker compose` de (c).13 y las prohibiciones de (d, primera viñeta) aplican solo dentro de ellas. También son secciones de la isla `## El contrato` y `## Primera vez` (las reescribe la Decisión 6; hoy `README-despliegue.md:23`, `:33-37` y `:69` describen el camino viejo y deben desaparecer). Fuera de ellas (`## Respaldos`, `## Desarrollo local…`) `-f docker-compose.prod.yml` queda permitido. Un caso nuevo afirma que `## El contrato` contiene `docker-compose.endurecido.yml` e `isla-desplegar` y no contiene `-f docker-compose.prod.yml`.
- Encabezados `##` finales del README, exactos y en este orden (la Decisión 6 renombra los de `:105` y `:125`): `## El contrato (lo que cumple este repo)`, `## Primera vez`, `## Cada despliegue (\`isla-desplegar\`)`, `## Migraciones (a mano)`, `## Respaldos`, `## Riesgo residual (documentado en infra-contabo)`, `## Despliegue endurecido (\`docker-compose.endurecido.yml\`)`, `## Desarrollo local contra el compose de producción`. Las «secciones de la isla» de arriba se identifican por estos encabezados completos.
- Caso nuevo en `DocumentacionDelDespliegueEndurecidoTest`, `it('el README tiene cada sección de la isla una vez y con cuerpo')`: para cada encabezado de las secciones de la isla, `preg_match_all('/^'.preg_quote($h, '/').'$/m', $readme)` es 1 y el cuerpo de la sección (hasta el siguiente `^## `) mide más de 200 caracteres; ningún encabezado `^#` contiene `desplegar.yml` ni `migrar.yml`.
- En `HigieneDeDespliegueTest`, el caso de la regla (c).13 afirma además que las líneas inspeccionadas con `docker compose` son al menos 5 y que entre ellas hay una con cada uno de `up -d db redis`, `exec db`, `migrate --pretend`, `migrate --force` y `\du` (la regla no puede pasar con cero líneas).

### (f) Volúmenes de `db` (literales)

`volumes` de `db` es exactamente, y en este orden:
1. `${ISLA_DATOS}/postgres:/var/lib/postgresql/data`
2. `./docker/postgres-rol-app/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro`

Si el volumen de datos del compose de la r2 se escribe distinto, se usa el literal del compose y se anota en reporte.md. La constante `SCRIPT_ROL_DE_APLICACION` de `RolDeAplicacionPostgresTest.php:15` vale `'docker/postgres-rol-app/10-rol-de-aplicacion.sh'`; el literal de (f).2 también va en `DespliegueEndurecidoTest.php:202`.

## Tarea 1 (TDD): contrato del compose endurecido y de los workflows

### Tests (todos primero, en rojo contra el compose/README/workflows de la r2)

- **`tests/Feature/DespliegueEndurecidoTest.php`** (Decisiones 1–3, 7–9, sin aflojar nada más):
  - redes, quién está en qué red, solo el worker sale por `net-egress`; el caso de `:56` se renombra según lo que afirma (redes con salida reales);
  - el único `ports` es el del backoffice, con exactamente ese valor; `net-private-admin` no internal y solo con el backoffice;
  - `cloudflared` en `net-public-edge` y `net-api-core`, nunca en `net-data-vault`; `cloudflared.depends_on` exactamente `api: {condition: service_healthy}` (caso **R2**, nombre exacto: `it('cloudflared espera a api y no a un gateway', …)`);
  - ningún servicio de la app con `build:`; los cuatro con exactamente la `image:` de la Decisión 3;
  - no existen `gateway`, `cloudflared-admin`, `composer_auth`, `gateway_hmac_secret` ni `cloudflared_admin_tunnel_token`; un caso afirma que el texto completo del compose (comentarios incluidos) no contiene las cadenas de (d);
  - `HEFESTO_VPN_CIDRS` con `:?` y `TRUSTED_PROXIES` en `x-laravel-entorno`; `DB_USERNAME` por omisión `cotizador_app`;
  - secretos servicio por servicio con `toBe` (Decisión 9): `api` con los siete en orden; backoffice, worker y scheduler con los cinco; `CF_ACCESS_*_FILE` solo en `api.environment`; secretos de nivel superior `app_cf_access_*`;
  - el literal de montaje de (f).2 (`:202`);
  - los casos que hoy hablan del gateway y del túnel del admin se reescriben en estos términos.
- **`tests/Feature/WorkflowDeDespliegueTest.php`:**
  - `desplegar.yml` y `migrar.yml` no existen (ya pasa desde la r2: están borrados en el índice); ningún workflow usa `self-hosted` (aserción sobre todo el texto, comentarios incluidos, así que `imagen.yml` no nombra `self-hosted` ni en comentarios);
  - `:60`: el chequeo de `isla-` se aplica a cada línea que, tras `ltrim`, no empieza con `#`: `preg_match('/^\s*(runs-on:.*|-\s*)isla-[a-z]/', $linea) === 0` (cubre también `runs-on:` en forma de lista) (un comentario que nombre `isla-desplegar` es válido);
  - `imagen.yml` cumple la Decisión 4 y la sección (a): disparadores exactos, condición del job exacta, `ubuntu-24.04`, permisos `contents: read` y `packages: write` en el job, `docker build` con `--secret id=composer_auth,env=COMPOSER_GH_TOKEN`, `jobs.imagen.env.IMAGEN` con `${{ github.sha }}`, `docker push "$IMAGEN"`, sin `:latest` ni `docker tag`, `secrets.` solo en build y login, `docker logout` con `if: always()`;
  - login (caso **R3**, nombre exacto: `it('imagen.yml inicia sesión en GHCR con el actor y solo el token en el env del paso', …)`): `env` exacto `{GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}}` (aserción del `env` en `:137-138`) y el literal `docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin` (aserción en `:137`). El caso existente de `:131` («inicia sesión en GHCR por stdin y cierra sesión siempre») **pasa a ser R3** (se renombra): en `:137` el literal cambia a `docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin`; se conservan intactas las aserciones de `:139-142` (logout, `if: always()` y orden logout > login). No queda ningún caso que afirme `github.actor`;
  - la regex de expresiones en `run:` (`:173`) es `/\$\{\{/` sobre cada `$paso['run']`;
  - paso de comprobación (caso **R6**, nombre exacto: `it('imagen.yml comprueba que la imagen no lleva credenciales con fallo cerrado', …)`; por `name` exacto, con `shell: bash` y `set -euo pipefail`) afirma todo lo de (a): las dos líneas `docker run` iguales a sus literales (la de rutas y la de `vendor/.git/config`), `historial=`, `entorno=`, las subcadenas exactas `if grep -qF COMPOSER_GH_TOKEN <<<"$historial"; then` y `if grep -qE 'COMPOSER_AUTH|GITHUB_TOKEN' <<<"$entorno"; then`, la regex negativa `/printf[^\n]*\|\s*grep\s+-q/` sobre el `run`, cada una con `exit 1` entre ella y su `fi` siguiente (con `strpos`), `{{.CreatedBy}}` presente, regex negativas y ausencia de `|| true`, `|| :`, `set +e`; comprobación de `/app/.env`, `/app/.env.host`, `/app/auth.json`, `docker history` y `COMPOSER_GH_TOKEN` sobre ese `run` (no sobre el de `docker build`).
- **Nuevo `tests/Feature/RolDeAplicacionPostgresTest.php`:**
  - **(a) estático, corre siempre:** `POSTGRES_USER` distinto del usuario de la app; secretos; `volumes` de `db` igual a (f) (caso **R1**, nombre exacto: `it('el servicio db recibe las dos claves como secretos de archivo y monta solo el script del rol', …)`, que reemplaza al caso actual de `:51`) y ningún volumen monta el directorio de init de desarrollo ni `01-bd-de-pruebas.sql`; el script existe, es ejecutable y contiene la línea `NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`; la clave no aparece como argumento. Sobre `sqlDelScriptDeRol()` (el heredoc, sin comentarios; líneas reales de `10-rol-de-aplicacion.sh:38-47`) el test afirma estos literales: `SET log_statement = 'none';`, `CREATE ROLE :"rol" LOGIN PASSWORD :'clave'`, `REVOKE ALL ON DATABASE :"base" FROM PUBLIC;`, `REVOKE CONNECT ON DATABASE postgres FROM PUBLIC;`, `REVOKE CONNECT ON DATABASE template1 FROM PUBLIC;` y `ALTER SCHEMA public OWNER TO :"rol";`. Un caso afirma que el texto completo de `RolDeAplicacionPostgresTest.php` y el de `docker-compose.endurecido.yml` no contienen `docker/postgres-init` (aguja concatenada, ver (d)). Un caso extrae el tramo del `finally` del caso (b) con `strpos`, desde `finally {` hasta el `});` que cierra el `it(...)` de (b) (no con regex: los `try/catch` anidados cortan una regex no codiciosa), y afirma que en ese tramo aparecen, en este orden, `DB::purge(`, `DROP TABLE IF EXISTS`, `FROM pg_roles WHERE rolname` y `format('DROP OWNED BY %I'`; y que la aguja concatenada `DROP OWNED` de (d) no aparece en el archivo;
  - **(b) integración contra PostgreSQL**, solo cuando la conexión por omisión es `pgsql` (como corre la CI); si no, `markTestSkipped('requiere PostgreSQL')` (antes del `try`), y esto es lo único que puede saltarse:
    1. con la conexión de test (superusuario en la CI) crea un rol temporal ejecutando el SQL del heredoc, extraído del archivo y no copiado a mano: lo que ya hace `RolDeAplicacionPostgresTest.php:98-110` de la r2 (`strtr` con el mapa de `:"rol"`, `:'clave'` y `:"base"`; se descartan las líneas que empiezan con `\`; se ejecutan SOLO las sentencias que empiezan con `CREATE ROLE` o `GRANT CONNECT`, con `expect($sentencias)->toHaveCount(2)`). En (b) nunca se ejecutan los `REVOKE` ni el `ALTER SCHEMA` (los cubre el caso estático (a)); `$rol` = prefijo fijo + `bin2hex(random_bytes(6))`;
    2. se conecta como ese rol y afirma que `rolsuper` y `rolbypassrls` son false para `current_user`;
    3. afirma que `CREATE ROLE x` falla;
    4. crea una tabla de prueba con RLS (`ENABLE` + `FORCE`) y una política por `current_setting('app.tenant')`, con filas de dos tenants; con `app.tenant='A'` el rol solo ve las filas de A, nunca las de B;
    5. limpieza que no enmascara el fallo original, con este esqueleto (un `finally` de PHP no sabe si hay una excepción en vuelo, por eso el fallo se guarda en `$fallo`):

       ```php
       $fallo = null;
       try { … } catch (\Throwable $e) { $fallo = $e; }
       finally {
           $limpieza = null;
           foreach ([
               fn () => DB::purge('rol_de_aplicacion'),
               fn () => DB::statement("DROP TABLE IF EXISTS {$tabla}"),
               fn () => DB::unprepared("DO \$\$ BEGIN IF EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '{$rol}') THEN EXECUTE format('DROP OWNED BY %I', '{$rol}'); EXECUTE format('DROP ROLE %I', '{$rol}'); END IF; END \$\$"),
           ] as $paso) {
               try { $paso(); } catch (\Throwable $e) { $limpieza ??= $e; }
           }
       }
       if ($fallo !== null) { throw $fallo; }
       if ($limpieza !== null) { throw $limpieza; }
       ```

       Si había un fallo, el error de limpieza se descarta; si no, se relanza. `'rol_de_aplicacion'` es el nombre que el caso dé a su conexión del rol (el existente en `RolDeAplicacionPostgresTest.php`); si se llama distinto, se usa ese nombre.
- **`tests/Feature/HigieneDeDespliegueTest.php`:**
  - `:63-71`: la comprobación de `/app/auth.json` lee el paso de comprobación de `imagen.yml` (no `desplegar.yml`);
  - el caso del README (`:232-250`) inspecciona toda línea no comentada dentro de bloques cercados, **solo en las secciones de la isla** (e), que contenga `docker compose`, y afirma la regla (c).13 (`str_starts_with`, `~/config/app.env`, sin `C="…"`); el test delimita las secciones por encabezado.
- **`tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`:** se ajusta a los servicios y redes nuevos y afirma el comando de `isla-desplegar` de la Decisión 6, las migraciones a mano, la tabla (b) por fila (caso **R4**, nombre exacto: `it('la tabla de secretos nombra por fila a cada consumidor con su uid:gid y sus archivos', …)`), las frases y subcadenas de (c), las prohibiciones de (d) con el alcance de (e) (caso **R5**, nombre exacto: `it('las secciones de la isla no nombran gateway, cloudflared-admin ni db_root_password', …)`) y el orden de los bloques cercados de (c).11 y (c).12.
- **`tests/Feature/CiSinXeonTest.php`, `tools/security/check-workflow-runners.sh` y `.test.sh`:** ya están en su estado final desde la r2 (`CiSinXeonTest.php:69-102`: conjunto exacto de workflows = cuatro de CI más `imagen.yml`, sin sha256 de `imagen.yml` ni de workflows de despliegue (las huellas de los cuatro workflows de CI en `CI_SIN_XEON_HUELLAS`, `:78-89`, se conservan), sin caso del runner de la isla, caso «ningún workflow usa `self-hosted`»; el checker sin la excepción `[self-hosted, isla-*]` y su caso en el `.test.sh`). Solo se verifican con los comandos Verde; no se reescriben.

### Orden de trabajo

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo desde la raíz del worktree `~/ai-worktrees/hefesto-cotizador-isla-ghcr`. Tf = los seis archivos de test (`DespliegueEndurecidoTest`, `WorkflowDeDespliegueTest`, `RolDeAplicacionPostgresTest`, `HigieneDeDespliegueTest`, `DocumentacionDelDespliegueEndurecidoTest`, `CiSinXeonTest`, todos en `tests/Feature/`).

- **Paso 0 (comprobaciones previas):**
  - `command -v actionlint || { escribir bloqueo.md; PARA; }` (no se instala nada);
  - `! grep -rniE "create extension|createExtension|pg_trgm|uuid-ossp|unaccent" database/ app/` (hoy no hay coincidencias). Si hay alguna, bloqueo.md y PARA: el rol de aplicación no puede crear extensiones no confiables y la CI migra como superusuario, así que ningún test lo detectaría;
  - `CHANGELOG.md` debe tener el encabezado `## Sin publicar`; si no lo tiene, bloqueo.md y PARA.
- **Paso 0 (línea base, antes de tocar nada):** literal `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 'env COLUMNS=1000 APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest --colors=never tests/Feature/EnvExampleCompletoTest.php tests/Feature/ComposerEnElBuildTest.php > .superpowers/minimax/isla-ghcr-sin-runner-r3/base-env.txt 2>&1; cat .superpowers/minimax/isla-ghcr-sin-runner-r3/base-env.txt; grep -E "^\s*(✓|⨯|!)" .superpowers/minimax/isla-ghcr-sin-runner-r3/base-env.txt | sed -E "s/[[:space:]]+[0-9]+(\.[0-9]+)?m?s$//" | sort > .superpowers/minimax/isla-ghcr-sin-runner-r3/base-env-casos.txt; true'` → exit 0. Guarda qué casos de esos dos archivos pasan o fallan hoy (según la memoria del proyecto, `EnvExampleCompletoTest` podría estar ya rojo en develop).
- **Paso 1 (tests y script, sin tocar compose, README ni workflows):** `.github/actionlint.yaml`, `tools/security/check-workflow-runners{,.test}.sh` y `CiSinXeonTest.php` ya están en su estado final desde la r2: solo se verifican. Corregir/escribir los demás tests de arriba (con los nombres exactos de los casos R1–R6) y mover el script antes del rojo: `mkdir -p docker/postgres-rol-app`; `git mv docker/postgres-init/10-rol-de-aplicacion.sh docker/postgres-rol-app/10-rol-de-aplicacion.sh` (siempre `git mv`, nunca `mv`; si falla, bloqueo.md y PARA); `chmod +x`. Tras el commit, `git ls-files docker/postgres-init/` lista solo `docker/postgres-init/01-bd-de-pruebas.sql`. `docker/postgres-init/` queda solo con `01-bd-de-pruebas.sql`.
- **Paso 2 (rojo):** `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 --rojo '<Rojo>'` → `rojo=1`, exit≠0. Después comprobar en `rojo-junit.xml` estos seis casos, por su nombre `it('…')` exacto: **R1** (montaje de (f), en `RolDeAplicacionPostgresTest`), **R2** (`cloudflared espera a api y no a un gateway`), **R3** (login con `$GITHUB_ACTOR`), **R4** (tabla de secretos por fila), **R5** (cadenas prohibidas del README), **R6** (paso de comprobación de la imagen). PARAR (bloqueo.md con la salida) solo si alguno de esos seis aparece como pasado, o si alguno falla con un mensaje de archivo ausente (`is_file`/`file_get_contents`). Los demás casos pueden estar verdes (p. ej. los de `CiSinXeonTest.php` y los de que `desplegar.yml`/`migrar.yml` no existen, que la r2 ya dejó pasando).
- **Paso 3 (cambios):** `docker-compose.endurecido.yml` (Decisiones 1–3 y 7–9, comentarios reescritos), `.github/workflows/imagen.yml`, `README-despliegue.md`, `README.md`, `.env.example`, comentarios de `docker-compose.prod.yml` (sin tocar claves YAML), `CHANGELOG.md` (entrada en `## Sin publicar`). `desplegar.yml`, `migrar.yml`, `.github/actionlint.yaml` y `tools/security/check-workflow-runners{,.test}.sh` ya están hechos por la r2 y solo se verifican.
- **Paso 4 (verde y commit):** correr la verificación verde; luego, antes del commit con archivos nuevos: `git add -- .github/workflows/imagen.yml tests/Feature/RolDeAplicacionPostgresTest.php docker/postgres-rol-app/10-rol-de-aplicacion.sh`, `chmod +x` y `git update-index --chmod=+x docker/postgres-rol-app/10-rol-de-aplicacion.sh`; `git ls-files -s docker/postgres-rol-app/10-rol-de-aplicacion.sh` debe dar `100755`. Commit único, sin atribución a IA, ANTES de la verificación de árbol limpio:

  ```
  git -c core.fsmonitor=false commit --only -m "ci(despliegue): la imagen se publica en GHCR y la isla despliega con isla-desplegar, sin runner" -- <rutas>
  ```

### Comandos de verificación

- **Rojo:** `--rojo 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php --log-junit .superpowers/minimax/isla-ghcr-sin-runner-r3/rojo-junit.xml'`
- **Verde** (cada uno con `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 '<cmd>'`, en este orden):
  - `./vendor/bin/pint --dirty --format agent` → exit 0 (primero, para que Pest pruebe el código ya formateado);
  - `env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php` → exit 0 (solo el caso (b) de `RolDeAplicacionPostgresTest` puede saltarse);
  - `bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-runners.sh && bash tools/security/check-workflow-policy.sh` → exit 0 (a propósito sobre TODOS los workflows del repo: es la política propia del repo y hoy pasa; el checker canónico de la Decisión 10, en cambio, se aplica solo a `imagen.yml`);
  - `actionlint .github/workflows/imagen.yml` → exit 0;
  - política de workflows (Decisión 10), solo sobre `imagen.yml`: `d=$(mktemp -d) && mkdir -p "$d/.github/workflows" && cp .github/workflows/imagen.yml "$d/.github/workflows/" && bash .superpowers/minimax/isla-ghcr-sin-runner-r3/check-workflow-policy-canonico.sh "$d"` → exit 0;
  - candados estáticos de `.env.example` y del build (después de Pest): literal `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 'env COLUMNS=1000 APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest --colors=never tests/Feature/EnvExampleCompletoTest.php tests/Feature/ComposerEnElBuildTest.php > .superpowers/minimax/isla-ghcr-sin-runner-r3/despues-env.txt 2>&1; cat .superpowers/minimax/isla-ghcr-sin-runner-r3/despues-env.txt; grep -E "^\s*⨯" .superpowers/minimax/isla-ghcr-sin-runner-r3/despues-env.txt | sed -E "s/[[:space:]]+[0-9]+(\.[0-9]+)?m?s$//" | sort > .superpowers/minimax/isla-ghcr-sin-runner-r3/despues-env-fallos.txt; ! comm -13 <(grep -E "^\s*⨯" .superpowers/minimax/isla-ghcr-sin-runner-r3/base-env-casos.txt) .superpowers/minimax/isla-ghcr-sin-runner-r3/despues-env-fallos.txt | grep -q .'` → exit 0 (ningún caso que pasaba en el Paso 0 falla ahora; si alguno empeora, bloqueo.md con la salida y PARA, sin tocar esos tests). `EnvExampleCompletoTest.php:149-169` falla si la plantilla lleva una línea `NOMBRE=` sin lector, y `HigieneDeDespliegueTest.php:193-230` exige `TRUSTED_PROXIES=` y las `AWS_*=`: por eso la Decisión 5 prohíbe tocar líneas `NOMBRE=`.
  - `docker compose` NO se ejecuta; el YAML se valida en los tests con el parser que ya usan. La suite completa `tests/Feature` NO se corre en local (sin `.env` ni base de datos): es la CI del PR y la registra el arquitecto.

### Rutas del commit

Exactamente estas (son las de la regex de la Verificación final), ni una más: `.github/workflows/imagen.yml`, `.github/workflows/desplegar.yml`, `.github/workflows/migrar.yml`, `.github/actionlint.yaml`, `docker-compose.endurecido.yml`, `docker-compose.prod.yml` (solo comentarios), `README-despliegue.md`, `README.md`, `.env.example`, `CHANGELOG.md`, `docker/postgres-rol-app/10-rol-de-aplicacion.sh`, `tools/security/check-workflow-runners.sh`, `tools/security/check-workflow-runners.test.sh`, y `tests/Feature/{CiSinXeon,DespliegueEndurecido,WorkflowDeDespliegue,HigieneDeDespliegue,DocumentacionDelDespliegueEndurecido,RolDeAplicacionPostgres}Test.php`.

### reporte.md (debe anotar)

- Fuera de alcance de este carril: gateway del scaffold; API pública del cotizador (ver «Fuera de alcance»).
- Prerrequisitos de infra para dev-71: el puerto de administración solo aceptable desde vps-ingress (cortafuegos del host, también sobre `lo`) antes de abrir el backoffice; vps-ingress filtra la ruta del admin por `remote_ip` VPN; regla de entrada del túnel limitada a `^/api/` con regla final 404; credencial de solo lectura (deploy key o equivalente) para `~/repo`; el PAT `read:packages` de la isla es de ámbito de cuenta.
- Variables nuevas del app.env para dev-71: `HEFESTO_VPN_CIDRS`, `ISLA_PUERTO_ADMIN`, `ISLA_BIND_IP`, `TRUSTED_PROXIES` (= `ISLA_SUBRED`), `DB_ADMIN_USERNAME`, `DB_USERNAME`. Archivos de secreto nuevos con dueño: `db/db_admin_password` 70:70, `app/cf_access_client_id` y `app/cf_access_client_secret` 82:82 (vía `/etc/subuid`). El dump de respaldo entra con `DB_ADMIN_USERNAME` (`cotizador_admin`), no con `sistema`.
- Si el backoffice responde 403 en la isla real, es configuración de infra (dev-71), no de este carril: verificación del primer despliegue.
- La construcción completa de la imagen con `no-api` + `github-oauth` no está verificada (texto literal en «Fuera de alcance»).
- Si el volumen de datos del compose se escribe distinto del literal (f).1, anotarlo; si develop avanzó antes de la verificación final, anotarlo.
- Si el caso (b) aparece SKIPPED en la CI, revisar `config('database.default')` en ese job.

### Precisiones de la crítica 9 (integradas; no contradicen nada de arriba)
- **Caso estático del `finally`:** primero `strpos($texto, "it('el rol de aplicación creado por el script")` (nombre del caso (b); si el nombre real difiere, se usa el real y se anota); desde ahí, el primer `finally {`; el tramo termina en el primer `"\n});"` posterior. Todas las agujas que busca el caso estático se arman concatenadas (`'final'.'ly {'`, `'DROP OWNED'.' BY'`, etc.) para que el caso no se encuentre a sí mismo.
- **Misma clave del rol de aplicación:** el README (contrato (c)) dice literal: «`app/db_password` y `db/db_password` contienen la misma clave (la del rol de aplicación); `db/db_admin_password` es distinta.». El caso R4 la afirma.
- **`WorkflowDeDespliegueTest.php:123-129`** («imagen.yml comprueba que la imagen no lleva credenciales», sobre todo el archivo) **se reemplaza por R6** (mismo archivo, aprobado por el arquitecto).
- **Archivos de la Decisión 5 con test:** un caso nuevo en `DocumentacionDelDespliegueEndurecidoTest.php` afirma que `README.md`, `.env.example` y `docker-compose.prod.yml` no contienen `desplegar.yml` ni `migrar.yml`. En la Verificación final, `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'diff <(git show origin/develop:docker-compose.prod.yml | php -r "require \"vendor/autoload.php\"; echo json_encode(Symfony\\Component\\Yaml\\Yaml::parse(stream_get_contents(STDIN)));") <(php -r "require \"vendor/autoload.php\"; echo json_encode(Symfony\\Component\\Yaml\\Yaml::parseFile(\"docker-compose.prod.yml\"));")'` → exit 0 (ninguna clave YAML cambia).
- **Verificado por el arquitecto, no son objeciones:** (1) `actionlint` 1.x acepta el literal del paso de comprobación sin avisos (probado sobre un borrador con ese `run` exacto: rc=0); (2) el panel usa `EnsureVpnOrTunnelAccess::class.':admin'` (`app/Providers/Filament/AdminPanelProvider.php:212`), así que un 403 en la isla real con IP de VPN sí es de configuración (vps-ingress/`HEFESTO_VPN_CIDRS`/`TRUSTED_PROXIES`).

## Verificación final

Cada una con `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final '<cmd>'`:
- `git fetch origin develop` (solo lectura; única red permitida).
- `test "$(git ls-tree HEAD docker/postgres-rol-app/10-rol-de-aplicacion.sh | cut -d" " -f1)" = 100755`
- `red-team-fuzzer --base origin/develop .`
- `universal-pattern-detector --with-semgrep --base origin/develop .`
- Árbol limpio y rutas permitidas (diff de tres puntos contra la base común): `test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only origin/develop...HEAD | grep -vxE "\.github/workflows/(imagen|desplegar|migrar)\.yml|docker-compose\.endurecido\.yml|README-despliegue\.md|CHANGELOG\.md|tests/Feature/(DespliegueEndurecido|WorkflowDeDespliegue|HigieneDeDespliegue|DocumentacionDelDespliegueEndurecido)Test\.php|tools/security/check-workflow-runners(\.test)?\.sh|docker/postgres-rol-app/10-rol-de-aplicacion\.sh|tests/Feature/RolDeAplicacionPostgresTest\.php|tests/Feature/CiSinXeonTest\.php|\.github/actionlint\.yaml|README\.md|\.env\.example|docker-compose\.prod\.yml")"`
- **Evidencia remota**, la registra el arquitecto después del push y del PR:
  - `ci-github.sh --repo Hefesto-spa/hefesto-cotizador --sha <HEAD>` en 0, y en el log de «Pint + Pest» el caso (b) de `RolDeAplicacionPostgresTest` en PASS (no saltado);
  - un run verde de `imagen.yml` en `main` (con `docker push`) antes de avisar a dev-71 que puede desplegar;
  - `gh api orgs/Hefesto-spa/packages/container/hefesto-cotizador --jq .visibility` debe dar `private` (la imagen lleva todo el código y el `vendor/` con paquetes privados `hefesto/*`). Si responde 403 o 404, se comprueba `gh auth status` (alcance `read:packages`) antes de concluir que el paquete no existe; no se avisa a dev-71 sin la cadena literal `private`.

## Prohibido

- docker (ni `docker compose config`), push, PR, red (salvo `git fetch origin develop`) e instalar paquetes;
- `--no-verify`, `core.hooksPath` y `*_OMITIR`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar `.env`, `.githooks` o `composer.*`;
- editar o borrar verificacion.txt;
- tocar claves YAML de `docker-compose.prod.yml`, o `docker-compose.yml`, `Dockerfile` o `supply-chain.yml`.

Si un resultado difiere del plan: bloqueo.md con la salida y PARA.

## Fuera de alcance

- **Aislar el backoffice de la api** (crítica de otra casa, ronda 15, objeción 1, de fondo y real): `api` y `backoffice` comparten `net-data-vault` (`docker-compose.endurecido.yml:199,219`) y `TRUSTED_PROXIES=ISLA_SUBRED` (`config/proxies.php:27-32`) confía en la red de `api`, así que una api comprometida puede llegar a `backoffice:8000` con un `X-Forwarded-For` de VPN que la app acepta (`EnsureVpnOrTunnelAccess.php:44-49`). Para cerrarlo hay que rediseñar las redes (subred fija de `net-private-admin`, `TRUSTED_PROXIES` del backoffice limitado a su puerta de enlace, y una prueba que mande desde la red de `api` un XFF falsificado y espere el rechazo), y eso necesita a dev-71. Es un carril propio y **prerrequisito bloqueante del primer despliegue** (ver «Solo arquitecto»). Este PR no empeora la situación: hoy el mismo camino existe con `gateway`/`cloudflared-admin`.
- Desplegar por digest: que `isla-desplegar` reciba y verifique el digest en vez de la etiqueta. Es de infra-contabo (dev-71).

- El gateway del scaffold (`hefesto-gw` por digest y el contrato de firma del lado de la app).
- La API pública del cotizador (`/api/public/v1/*`, `routes/api.php:88`): con `HEFESTO_ROL=api`, `FronteraDeRol` (`app/Http/Middleware/FronteraDeRol.php:31-38`) solo sirve `/api/v1/*` y sondas, así que responde 404 en el servicio `api`; además `api` no tiene salida a `challenges.cloudflare.com` ni `TURNSTILE_SECRET`/`COTIZADOR_FRONTEND_ORIGIN`. Es un problema previo de la topología endurecida, de app y de zona sensible (endpoint público): va a un carril siguiente («api pública en la isla») y es prerrequisito antes de abrir tráfico público.
- La entrada de la isla en infra-contabo (dev-71).
- Crear `main` y el primer despliegue (arquitecto, con hito de dev-8e).
- Firmar la imagen con cosign.
- La construcción completa de la imagen: «La construcción completa de la imagen con `no-api` + `github-oauth` no está verificada. El primer run de `imagen.yml` en `main` es prerrequisito del primer despliegue. Si falla en `composer install`, es el hueco conocido de los repositorios `vcs` con `no-api` (nota del 19-nov) y se resuelve en un carril aparte.»
- La deploy key (o credencial de solo lectura) para `~/repo`: la provee infra; hoy la org tiene deshabilitadas las deploy keys.
- La suite completa `tests/Feature` en local y cualquier cambio a `ci.yml`.
- La política de privacidad del cotizador y la configuración de la retención de respaldos en infra (dev-71). Requisito anotado: cuando exista la política, declara la retención de unos 4 meses (7 diarios, 4 semanales, 3 mensuales).

## Solo arquitecto

- **Condición bloqueante antes de avisar a dev-71 que puede desplegar** (como la visibilidad `private` del paquete): (0) el carril «aislar el backoffice de la api» está integrado; dev-71 confirma por escrito (1) la regla de cortafuegos sobre el puerto de administración, también sobre `lo`, y (2) el filtro `remote_ip` en vps-ingress.
- **Preparación previa:** `composer install` con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo.
- Después del APROBADO: push, PR a develop, `ci-github.sh`, la evidencia remota de «Verificación final» y avisar a dev-71 de los nombres finales.

## Sellado

Sellado con crítica externa: critica-otra-casa.md (ronda 16). Las 2 objeciones de fondo quedan fuera de alcance por decisión del coordinador dev-8e (6-dic): (1) aislar el backoffice de la api es un PRERREQUISITO BLOQUEANTE del primer despliegue del cotizador, en un carril de dev-71; (2) el despliegue por digest es de isla-desplegar, en infra.

PLAN_LISTO
