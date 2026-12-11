# Despliegue en una isla Docker rootless (Contabo, infra-contabo)

Cada sistema generado desde este scaffold corre en su **isla**: un usuario sin privilegios
(`isla-<slug>`) con **su propio dockerd rootless**, creado por el rol `islas` de
infra-contabo (`make apply TAGS=islas`). El Docker de root del servidor no se toca. Ser del
grupo `docker` equivale a ser root; una isla no lo es, y un workflow comprometido (el runner
corre como la isla) queda dentro de ella.

```
internet ──443──▶ vps-ingress (Caddy, Docker de root)
                       │ red interna `islas` 172.31.251.0/24 (ufw: sólo 172.31.251.2 → 172.31.251.1:<puerto>)
                       ▼
            172.31.251.1:<ISLA_PUERTO>  ──▶  app (FrankenPHP/Octane :8000)   ┐
                                             worker · scheduler · db · redis ├ dockerd rootless de isla-<slug>
                                             (sin puertos publicados)         ┘  red de ISLA_SUBRED
```

## El contrato (lo que cumple este repo)

| Pieza | Regla |
|---|---|
| Runner | `runs-on: [self-hosted, isla-<slug>]`. Trae `DOCKER_HOST` (socket rootless), `ISLA_SLUG`, `ISLA_ENV_FILE`, `ISLA_DATOS`, `ISLA_REPO`. Sin `sudo`, sin `/var/run/docker.sock`, sin `docker login`. |
| Compose | `docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml up -d --wait`. Archivo **autónomo** (no extiende el de desarrollo). |
| Puertos | Un único servicio publica, y sólo así: `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000`. Base, Redis, worker y scheduler sin puertos. |
| Entorno | `env_file: ${ISLA_ENV_FILE}` en app, worker y scheduler; el worker y el scheduler arrancan con el entrypoint de producción. Dentro del contenedor no hay archivo `.env`: la configuración llega sólo por entorno. |
| Red | Sin `subnet` fija: el dockerd de la isla reparte de `ISLA_SUBRED`. `TRUSTED_PROXIES` = `ISLA_SUBRED` (la app ve como origen la puerta de enlace de su red y el cliente real en `X-Forwarded-For`, que pone vps-ingress). |
| Recursos | `cpus`, `mem_limit` y `pids_limit` por servicio; la suma no puede pasar el tope de la isla (`recursos`). `restart: unless-stopped`. |
| Datos | Bind mounts bajo `${ISLA_DATOS}` (`storage/`, `mariadb/` o `postgres/`, `redis/`): entran al respaldo de la isla. |
| Secretos | El `.env` lo escribe el host desde sops. **El workflow no crea ni copia secretos.** |
| Migraciones | **Nunca automáticas.** Ver «Migraciones». |
| Repositorio | **Privado.** Con un runner self-hosted, un PR desde un fork correría código ajeno dentro de la isla. Por eso tampoco hay disparo por `pull_request`. |

El `.env` que entrega el rol (`/srv/islas/<slug>/config/app.env`, 0600, valores entre
comillas simples) trae `ISLA_SLUG`, `ISLA_BIND_IP=172.31.251.1`, `ISLA_PUERTO`,
`ISLA_SUBRED`, `ISLA_DOMINIO`, `ISLA_DATOS`, `APP_URL=https://<dominio>`,
`TRUSTED_PROXIES=<ISLA_SUBRED>`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`,
`APP_KEY`, las variables `env` de la isla y, para este scaffold, `COMPOSER_GH_TOKEN`.

Con `APP_ENV=production` la aplicación **no arranca** (y dice qué variable corregir) si
`TRUSTED_PROXIES` trae `*`, `REMOTE_ADDR` o un rango más ancho que /16
(`App\Support\Seguridad\ProxiesDeConfianza`), ni si `MFA_ENABLED` no está encendido,
`MFA_SHOW_CODE=true`, `SESSION_SECURE_COOKIE` no es true, `APP_URL` no es https con el
dominio público, o la cookie de sesión no empieza con `__Host-` (con `SESSION_PATH=/` y sin
`SESSION_DOMAIN`): `App\Support\Seguridad\ArranqueDeProduccion`. La cookie segura y el
prefijo `__Host-` ya son el valor por omisión en producción; lo que lo rompe es copiar al
`.env` de la isla el `SESSION_SECURE_COOKIE=false` o un `SESSION_COOKIE` del de desarrollo.

## Primera vez

Desde el equipo de administración, **por WireGuard** (el SSH del servidor no está abierto
a internet; ver el README de infra-contabo).

1. **Repositorio privado** en GitHub (`buguenocesar92/<proyecto>`) con este proyecto.
2. **La entrada de la isla**: en el checkout del scaffold,

   ```bash
   ./scaffold provision <slug-del-proyecto> --uid=<2100–2199 libre> --dominio=<dominio> [--db=postgres]
   ```

   imprime la entrada de `islas_lista` (uid, puerto y subred derivados del uid, recursos,
   el dump de la base para el respaldo) y los nombres de los secretos. No se conecta a nada
   ni genera secretos: se revisa y se pega a mano en `group_vars/<servidor>/vars.yml` de
   infra-contabo, con `islas_activo: true`. El slug de la isla (`^[a-z][a-z0-9]{2,19}$`) es
   el de la etiqueta `isla-<slug>` de `desplegar.yml` y `migrar.yml`: si se elige otro con
   `--slug-isla`, cambiar también esas dos etiquetas.
3. **Secretos** en sops (en infra-contabo, sin imprimirlos):

   ```bash
   make isla-secretos ISLA=<slug> VARIABLES="DB_PASSWORD DB_ROOT_PASSWORD REDIS_PASSWORD APP_KEY"
   sops edit group_vars/<servidor>/secretos.sops.yaml   # COMPOSER_GH_TOKEN, y APP_KEY si hace falta el formato base64:
   ```

   `APP_KEY` tiene que tener el formato de Laravel (`base64:<32 bytes>`;
   `php artisan key:generate --show`). `COMPOSER_GH_TOKEN`: token *fine-grained* de GitHub,
   **sólo Contents: read**, acotado a los repositorios `hefesto-laravel-*`. Lo usa el build
   de la imagen en la isla (secreto de BuildKit, nunca ARG ni ENV) y el entrypoint lo borra
   del entorno antes de arrancar PHP.
4. **Aplicar** (la regla de ufw arma la reversión de siempre):

   ```bash
   make check TAGS=firewall,islas
   make apply TAGS=firewall,islas
   make confirmar
   ```

   El apply imprime la **llave pública de despliegue**: agregarla en el repositorio como
   *deploy key* de **solo lectura** (los workflows traen el código con ella, no con el
   `GITHUB_TOKEN`).
5. **Runner**: token de registro de un solo uso (vence en 1 h), sólo por línea de comandos:

   ```bash
   make apply TAGS=islas EXTRA='-e {"islas_runner_tokens": {"<slug>": "<token>"}}'
   ```

6. `make verificar ROL=islas` y `make verificar ROL=firewall`. DNS: el rol escribe la
   especificación en `salida/dns/` para crear el registro a mano.
7. **Encender el despliegue**: variable de repositorio `DESPLIEGUE_ISLA=true` (Settings →
   Secrets and variables → Actions → Variables). Sin ella el job de «Despliegue» se salta:
   antes de que exista el runner quedaría EN COLA para siempre, bloqueando los siguientes
   (`timeout-minutes` no corre hasta que el job empieza). No es un secreto.
8. **Primer despliegue**: Actions → «Despliegue» → *Run workflow* (un push forzado no lo
   dispara). Con la base vacía se detiene a propósito: correr «Migrar» (abajo) con el SHA
   que muestra.

## Cada despliegue (`.github/workflows/desplegar.yml`)

Con cada push a `main` (o a mano). Los dos workflows (este y «Migrar») exigen
`github.repository == '<cuenta>/<slug>'` y `github.ref == 'refs/heads/main'`, y declaran el
environment **`produccion`** (Settings → Environments: regla de ramas «sólo `main`» y revisor
obligatorio), así que un *Run workflow* sobre otra rama o desde una copia no llega al runner
de la isla. El generador escribe `<cuenta>/<slug>` (la convención de `provision`); si el
repositorio se llama distinto, cambiar esa cadena en ambos archivos. En el scaffold la
cadena es `plantilla/sin-generar`: nunca corren.

1. Comprueba que es el runner de **esta** isla y que `DOCKER_HOST` es el socket rootless.
2. Trae el commit a `$ISLA_REPO` con la llave de despliegue.
3. `docker compose … build`: imagen `<slug>-app:<sha>` (la limpieza semanal de la isla
   conserva las 3 más recientes: son el rollback).
4. Comprueba que la imagen no lleva `.env` ni `auth.json`.
5. **Migraciones pendientes**: corre `migrate --pretend` con la imagen nueva contra la base
   actual. Si hay alguna, deja el SQL en el resumen del job, **no levanta la versión nueva**
   y falla a propósito: la anterior sigue sirviendo.
6. `up -d --wait --no-build`: si la versión nueva no queda sana, vuelve sola a la anterior
   (`$ISLA_DATOS/.ultima-revision`) y el job falla igual, para que se note.

## Migraciones (`.github/workflows/migrar.yml`)

El SQL lo revisa una persona. Cuando «Despliegue» se detiene por migraciones pendientes:

1. Leer el SQL del resumen del job.
2. **Respaldo** de la base, hecho por el host (los dumps de la isla corren contra su
   dockerd): en infra-contabo, `make respaldo-ahora REPO=isla-<slug>`.
3. Actions → «Migrar» → *Run workflow* con `revision=<sha completo>` y `confirmar=MIGRAR`.
   Rechaza una revisión que no esté en `main`, deja en el resumen el SQL (`migrate --pretend`)
   y aplica `migrate --force` con la imagen de esa revisión y levanta esa versión.

El procedimiento completo de verificación de R2, prueba de restauración y
rollback seguro está en [`docs/RESPALDOS-RECUPERACION.md`](docs/RESPALDOS-RECUPERACION.md).
Antes de migrar se exige una verificación de integridad y un respaldo reciente;
la restauración de prueba se hace en un directorio temporal, nunca sobre la isla
activa.

## Respaldos

Los hace **el host**, no la aplicación: el rol `respaldos` de infra-contabo (restic, cifrado,
a R2) respalda `~/datos` y los volúmenes de la isla, y el dump de la base declarado en
`respaldo.dumps` (contenedor `<slug>-db`, que fija `docker-compose.prod.yml`). Con dump, el
datadir crudo se excluye (no es consistente en caliente). El paquete
`spatie/laravel-backup` sigue disponible para desarrollo y para la página «Respaldos» del
panel, y su programación diaria se apaga sola dentro de una isla (`routes/console.php` mira
`ISLA_SLUG`). Una corrida manual que no deba mandar avisos es
`backup:run --only-db --disable-notifications` (la opción `--force` que usaba el despliegue
heredado no existe en `backup:run`).

La retención mínima recomendada es 7 diarios, 4 semanales, 12 mensuales y 3
anuales. `make backup-policy` valida esa política sin ejecutar `forget` ni
`prune`; `make backup-verify CHECK=1` ejecuta la comprobación restic y
`make backup-restore-test` prueba una restauración temporal cuando se ejecuta
en el host con sus credenciales. Estas comprobaciones no sustituyen el dump
lógico de la base que declara infra-contabo.

## Riesgo residual (documentado en infra-contabo)

Los procesos locales del host (incluidas otras islas, por su slirp4netns) pueden abrir
`172.31.251.1:<puerto>` por `lo`. Ese puerto es el HTTP que ya es público por Caddy; lo que
permite de más es falsear `X-Forwarded-For`, porque la app confía en `ISLA_SUBRED`. Que el
límite de intentos y la auditoría no dependan sólo de esa cabecera.

## Despliegue endurecido (`docker-compose.endurecido.yml`)

Es el compose de producción que cumple la sección 3 de la Especificación Maestra Motor
Hefesto v2026.11. **Todavía no lo usa ningún workflow**: `desplegar.yml` y `migrar.yml`
siguen levantando `docker-compose.prod.yml` (y su servicio `app`). El corte es un cambio
aparte, de los workflows y de infra-contabo; hasta entonces conviven los dos archivos.
Exige el gateway (`gateway-go/`): el proyecto tiene que haberse generado con
`--with-go-gateway`.

### Qué corre y en qué red

| Servicio | Qué es | Usuario | Redes | Salida a internet |
|---|---|---|---|---|
| `cloudflared` | Túnel saliente de las API (Cloudflare → gateway) | 65532 | `net-public-edge` | sí |
| `gateway` | Gateway Go delante de `/api/v1/*` | 65532 | `net-public-edge`, `net-api-core` | sí |
| `api` | Laravel con `HEFESTO_ROL=api`: solo `/api/v1/*` y las sondas | 82 | `net-api-core`, `net-data-vault`, `net-observability` | no |
| `backoffice` | Laravel con `HEFESTO_ROL=backoffice`: Filament y Livewire | 82 | `net-private-admin`, `net-data-vault`, `net-observability` | no |
| `cloudflared-admin` | Túnel saliente del backoffice, detrás de Cloudflare Access | 65532 | `net-private-admin`, `net-egress` | sí |
| `worker` | `queue:work` (colas `default` y `cf-pages-webhooks`) | 82 | `net-workers`, `net-data-vault`, `net-egress` | sí |
| `scheduler` | `schedule:work` | 82 | `net-workers`, `net-data-vault` | no |
| `db` | MariaDB o PostgreSQL | 999 o 70 | `net-data-vault` | no |
| `redis` | Redis | 999:1000 | `net-data-vault` | no |

**Ningún servicio publica puertos al host.** `api`, `backoffice`, `worker` y `scheduler`
son la misma imagen (`<slug>-app:<sha>`) y el mismo código: la mitad que sirve cada uno la
decide `App\Http\Middleware\FronteraDeRol`. Todos corren con usuario numérico sin
privilegios, `read_only: true`, `cap_drop: ["ALL"]`, `no-new-privileges` y tmpfs
`noexec,nosuid,nodev` solo en `/tmp` (y `/run/mysqld` o `/run/postgresql` en la base).

**Cómputo sin estado.** Los servicios de aplicación no montan ningún volumen: Laravel
escribe solo en el tmpfs `/tmp` (`LARAVEL_STORAGE_PATH`, `APP_*_CACHE`), las sesiones, la
caché y las colas van a Redis, los archivos al disco `s3` (`AWS_ENDPOINT`, `AWS_BUCKET`) y
los logs salen en JSON por stderr. Destruir un contenedor no pierde nada. Lo único en
disco son los datos de `db` y `redis`, bajo `${ISLA_DATOS}`.

### Qué exige del host (lo aplica infra-contabo, no este repo)

1. **Demonio rootless** (ya es así: una isla por sistema, sin `/var/run/docker.sock`).
   Los topes `cpus`, `mem_limit` y `pids_limit` necesitan cgroup v2 con delegación al
   usuario de la isla; sin eso el demonio rootless los ignora.
2. **Siete redes por isla** en vez de una: el `default-address-pools` del dockerd de la
   isla tiene que alcanzar para siete subredes dentro de `ISLA_SUBRED`.
3. **Recursos**: la suma de los nueve servicios es 4,5 CPU y unos 4 GB; el tope `recursos`
   de la isla tiene que cubrirla.
4. **Secretos como archivos**, uno por secreto y por consumidor, en `${ISLA_SECRETOS}`
   (por ejemplo `/srv/islas/<slug>/config/secretos`), modo `0400`:

   | Archivo | Lo lee | Dueño dentro del contenedor |
   |---|---|---|
   | `app/app_key`, `app/db_password`, `app/redis_password`, `app/aws_access_key_id`, `app/aws_secret_access_key` | api, backoffice, worker, scheduler | 82:82 |
   | `db/db_password`, `db/db_root_password` (solo MariaDB) | db | 999:999 (MariaDB) o 70:70 (PostgreSQL) |
   | `redis/redis_password` | redis | 999:1000 |
   | `gateway/hmac_secret` | gateway | 65532:65532 |
   | `cloudflared/tunnel_token`, `cloudflared/admin_tunnel_token` | cloudflared, cloudflared-admin | 65532:65532 |

   Compose **ignora** `uid`, `gid` y `mode` en los secretos de archivo (avisa «secrets
   `uid`, `gid` and `mode` are not supported, they will be ignored») y no admite secretos
   tomados del entorno en un servicio de solo lectura: los permisos son los del archivo en
   el host. En rootless el usuario N del contenedor (N ≥ 1) es, en el host,
   `inicio_del_rango_subuid + N − 1` (el rango está en `/etc/subuid`); el archivo tiene
   que pertenecer a ese uid. Con un `0400` del usuario de la isla el proceso del
   contenedor recibe «Permission denied» y la aplicación no arranca: lo dice nombrando la
   variable `*_FILE`, nunca el contenido. `db_password` y `redis_password` están dos veces
   (para la aplicación y para el servicio de datos) con el mismo contenido y distinto dueño.
5. **Datos**: `${ISLA_DATOS}/mariadb` (999:999) o `${ISLA_DATOS}/postgres` (70:70) y
   `${ISLA_DATOS}/redis` (999:1000), con el mismo cálculo de dueño. Ya no existe
   `${ISLA_DATOS}/storage`.
6. **El `.env` de la isla** (`$ISLA_ENV_FILE`) solo interpola el compose; no entra a
   ningún contenedor. Trae `ISLA_SLUG`, `ISLA_DATOS`, `ISLA_SECRETOS`, `APP_URL`,
   `TRUSTED_PROXIES`, `AWS_ENDPOINT`, `AWS_BUCKET` y `COMPOSER_GH_TOKEN` (solo para el
   build). Ya no trae `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD` ni `APP_KEY`.
   Una variable nueva no secreta se agrega al bloque `x-laravel-entorno`; un secreto
   nuevo, como archivo más su `X_FILE: /run/secrets/x`
   (`App\Support\Despliegue\SecretosDeArchivo`).
7. **Cloudflare**: dos túneles gestionados por token. El de las API apunta su nombre
   público a `http://gateway:8080`; el del backoffice, protegido con Cloudflare Access, a
   `http://backoffice:8000`.
8. **Cortafuegos de salida**: Compose no filtra destinos. Acotar la salida de
   `net-public-edge` y `net-egress` a Cloudflare, al correo y al Deploy Hook es una regla
   del host.

### Runbook de arranque

```bash
C="docker compose --env-file $ISLA_ENV_FILE -f docker-compose.endurecido.yml"
$C config --quiet                    # 1. interpola y valida; falla si falta una variable
$C build                             # 2. imágenes <slug>-app y <slug>-gateway
$C up -d --wait --no-build db redis  # 3. datos primero
$C run --rm --no-deps -T backoffice php artisan migrate --pretend   # 4. revisar el SQL
$C run --rm --no-deps -T backoffice php artisan migrate --force     # 5. aplicar
$C up -d --wait --no-build           # 6. todo; espera los healthchecks
$C exec -T api curl -fsS http://localhost:8000/readyz                # 7. base y Redis
$C exec -T backoffice curl -fsS http://localhost:8000/readyz
```

Las migraciones se corren **con** el entrypoint (sin `--entrypoint php`): es el que crea
las carpetas del tmpfs y la caché de configuración que guarda los secretos. Si un servicio
de aplicación reinicia en bucle, `docker compose logs <servicio>` muestra la causa en la
primera línea (un `*_FILE` ilegible, o `ArranqueDeProduccion`).

### Tensiones con la especificación (decididas, no ocultas)

- **`net-egress` no está en la especificación.** Una red `internal: true` no tiene salida,
  y `cloudflared-admin` y el `worker` (Deploy Hook de Cloudflare Pages, correo en cola) la
  necesitan. Es una séptima red, sin puertos, con esos dos miembros y nadie más.
- **`api` y `backoffice` no tienen salida a internet.** El almacenamiento de objetos
  (`AWS_ENDPOINT`) tiene que ser alcanzable desde `net-data-vault`; si es un servicio
  externo hace falta un punto de acceso dentro de esa red, que este compose no despliega.
  Lo mismo vale para cualquier llamada HTTP saliente hecha en línea desde el panel: va por
  cola (el `worker` sí sale) o no funciona.
- **`api` y `backoffice` se ven entre sí** porque comparten `net-data-vault` y
  `net-observability` (comprobado: desde `api`, `backoffice:8000` responde). Las redes de
  la especificación separan el borde de los datos, no un backend de otro. Lo que impide
  que una API comprometida use el panel es Cloudflare Access más la sesión con segundo
  factor, no la red. Separarlos del todo exige una bóveda por consumidor o reglas en el
  host.
- **tmpfs solo en `/tmp` y `/run`**: la base necesita además su socket, que vive en
  `/run/mysqld` (o `/run/postgresql`); un tmpfs sobre `/run` entero tapa ese directorio
  y MariaDB aborta.
- **Sin healthcheck en `gateway`, `cloudflared` y `cloudflared-admin`**: sus imágenes no
  traen shell ni cliente HTTP. El gateway expone `GET /healthz` para quien lo consulte
  desde fuera.
- **El límite de tasa del gateway es en memoria**, no en Redis: el gateway no entra a
  `net-data-vault`.


## Desarrollo local contra el compose de producción

Para probar `docker-compose.prod.yml` sin isla, un `.env` de mentira con las mismas claves
(`ISLA_SLUG`, `ISLA_BIND_IP=127.0.0.1`, `ISLA_PUERTO`, `ISLA_DATOS=/tmp/isla-prueba`, …) y
`ISLA_ENV_FILE` apuntando a él:

```bash
ISLA_ENV_FILE=/ruta/isla.env docker compose --env-file /ruta/isla.env -f docker-compose.prod.yml config
```
