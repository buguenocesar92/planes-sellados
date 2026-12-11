# Despliegue en una isla Docker rootless (Contabo, infra-contabo)

Cada sistema generado desde este scaffold corre en su **isla**: un usuario sin privilegios
(`isla-<slug>`) con **su propio dockerd rootless**, creado por el rol `islas` de
infra-contabo (`make apply TAGS=islas`). El Docker de root del servidor no se toca. Ser del
grupo `docker` equivale a ser root; una isla no lo es, así que un proceso comprometido en
ella se queda dentro de ella.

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
| Imagen | La construye `imagen.yml` en GitHub hospedado y la publica en GHCR con la etiqueta del SHA de `main`. En la isla no se compila nada: `isla-desplegar` (en el host) la trae y la levanta. |
| Compose | `docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml …`. Archivo **autónomo** (no extiende el de desarrollo). |
| Puertos | Un único servicio publica: el backoffice, en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`. Base, Redis, worker y scheduler sin puertos. |
| Entrada | La API pública entra por el túnel `cloudflared`, que reenvía directo a `api:8000`. El backoffice no sale por el túnel: se publica en el puerto de administración y se alcanza solo por VPN. |
| Entorno | El `--env-file` solo interpola el compose: no entra a ningún contenedor. Dentro del contenedor no hay archivo `.env`: la configuración llega por entorno y los secretos por archivos montados. |
| Red | Sin `subnet` fija: el dockerd de la isla reparte de `ISLA_SUBRED`. `TRUSTED_PROXIES` del app.env vale `ISLA_SUBRED` (la app ve como origen la puerta de enlace de su red y el cliente real en `X-Forwarded-For`, que pone vps-ingress). |
| Recursos | `cpus`, `mem_limit` y `pids_limit` por servicio; la suma no puede pasar el tope de la isla (`recursos`). `restart: unless-stopped`. |
| Datos | Bind mounts bajo `${ISLA_DATOS}` (`postgres/`, `redis/`): entran al respaldo de la isla. |
| Secretos | Los escribe el host desde sops. **Ni este repo ni el despliegue crean ni copian secretos.** |
| Migraciones | **Nunca automáticas.** Ver «Migraciones (a mano)». |
| Repositorio | **Privado.** El despliegue lo hace el host de la isla con una credencial de solo lectura; el repositorio no publica la imagen desde un fork. |
| Revisión | `APP_REVISION` lo define el runbook de arranque y fija la etiqueta del SHA que se levanta. |

`~` es el HOME de `isla-<slug>` (`/srv/islas/<slug>`); todas las órdenes se corren como ese usuario.

La isla no usa `gateway` (fuera de alcance).

`COMPOSER_GH_TOKEN` es un secreto del repositorio en GitHub que solo lee `imagen.yml`. El token de Composer no está en el app.env ni en los secretos de la isla.

`HEFESTO_VPN_CIDRS` nunca incluye `ISLA_SUBRED` ni redes de Docker: marcaría como VPN al contenedor `cloudflared` y a todo Internet.

## Primera vez

Desde el equipo de administración, **por WireGuard** (el SSH del servidor no está abierto
a internet; ver el README de infra-contabo).

1. **Repositorio privado** en GitHub (`Hefesto-spa/<proyecto>`) con este proyecto.
2. **La entrada de la isla**: en el checkout del scaffold,

   ```bash
   ./scaffold provision <slug-del-proyecto> --uid=<2100–2199 libre> --dominio=<dominio> [--db=postgres]
   ```

   imprime la entrada de `islas_lista` (uid, puerto y subred derivados del uid, recursos,
   el dump de la base para el respaldo) y los nombres de los secretos. No se conecta a nada
   ni genera secretos: se revisa y se pega a mano en `group_vars/<servidor>/vars.yml` de
   infra-contabo, con `islas_activo: true`.
3. **Secretos** en sops (en infra-contabo, sin imprimirlos):

   ```bash
   make isla-secretos ISLA=<slug> VARIABLES="DB_ADMIN_PASSWORD DB_PASSWORD REDIS_PASSWORD APP_KEY"
   sops edit group_vars/<servidor>/secretos.sops.yaml   # APP_KEY si hace falta el formato base64:
   ```

   `APP_KEY` tiene que tener el formato de Laravel (`base64:<32 bytes>`;
   `php artisan key:generate --show`).
4. **Aplicar** (la regla de ufw arma la reversión de siempre):

   ```bash
   make check TAGS=firewall,islas
   make apply TAGS=firewall,islas
   make confirmar
   ```

5. `make verificar ROL=islas` y `make verificar ROL=firewall`. DNS: el rol escribe la
   especificación en `salida/dns/` para crear el registro a mano.
6. **Login de la isla en GHCR**: un PAT `read:packages` de ámbito de cuenta, para el
   usuario de la isla. La imagen es privada: sin ese token `isla-desplegar` no puede
   traerla, y el despliegue no llega ni a intentarlo.
7. **Credencial de solo lectura del repositorio** para `~/repo` (una deploy key o
   equivalente): la provee infra. Hoy la organización tiene deshabilitadas las deploy keys.
8. **Primer arranque**: el runbook de arranque de «Despliegue endurecido», al pie de la
   letra.

## Cada despliegue (`isla-desplegar`)

La imagen la publica `imagen.yml` en `main`, con la etiqueta del SHA. El despliegue lo hace
el host de la isla, no un runner: `isla-desplegar` trae la imagen de GHCR, levanta el
compose endurecido con `APP_REVISION=<sha>`, espera `/readyz` de `api` y `backoffice` y, si
algo no queda sano, vuelve a la etiqueta anterior (no revierte migraciones).

```bash
cd ~/repo
git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>
test "$(stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh)" = 755 || chmod 0755 docker/postgres-rol-app/10-rol-de-aplicacion.sh
ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>
```

## Migraciones (a mano)

El SQL lo revisa una persona, antes de levantar la versión nueva.
isla-desplegar no revierte migraciones: **toda migración tiene que ser compatible con la
versión anterior**.

```bash
cd ~/repo
git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>
test "$(stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh)" = 755 || chmod 0755 docker/postgres-rol-app/10-rol-de-aplicacion.sh
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml run --rm api php artisan migrate --pretend
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml run --rm api php artisan migrate --force
```

1. Leer el SQL que imprime `migrate --pretend`.
2. **Respaldo** de la base, hecho por el host (los dumps de la isla corren contra su
   dockerd): en infra-contabo, `make respaldo-ahora REPO=isla-<slug>`.
3. Si el SQL cambia el esquema (una extensión nueva, por ejemplo), el rol de administración
   la crea antes de migrar: el rol de la aplicación no es superusuario.

## Respaldos

Los hace **el host**, no la aplicación: el rol `respaldos` de infra-contabo (restic,
cifrado, a R2) respalda `~/datos` y los volúmenes de la isla, y el dump de la base
declarado en `respaldo.dumps`. El dump de la isla lo fija `docker-compose.endurecido.yml` (`${ISLA_SLUG}-db`) y entra con `DB_ADMIN_USERNAME` (`cotizador_admin`). Con dump, el datadir crudo se excluye (no es consistente en caliente). El paquete
`spatie/laravel-backup` sigue disponible para desarrollo y para la página «Respaldos» del
panel, y su programación diaria se apaga sola dentro de una isla (`routes/console.php` mira
`ISLA_SLUG`). Una corrida manual que no deba mandar avisos es
`backup:run --only-db --disable-notifications` (la opción `--force` que usaba el despliegue
heredado no existe en `backup:run`).

Los respaldos se retienen unos 4 meses: 7 diarios, 4 semanales y 3 mensuales. La política de privacidad, cuando exista, declara el mismo plazo.

`make backup-policy` valida esa política sin ejecutar `forget` ni `prune`;
`make backup-verify CHECK=1` ejecuta la comprobación restic y
`make backup-restore-test` prueba una restauración temporal cuando se ejecuta
en el host con sus credenciales. Estas comprobaciones no sustituyen el dump
lógico de la base que declara infra-contabo.

## Riesgo residual (documentado en infra-contabo)

Los procesos locales del host (incluidas otras islas, por su slirp4netns) pueden abrir
`${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}` por `lo`. Ese puerto es el del panel, que no es
público por Caddy; lo que permite de más es falsear `X-Forwarded-For`, porque la app
confía en `ISLA_SUBRED`. La comprobación de la app es «segunda capa salvo origen local»:
el acceso real al panel exige, además, el filtro `remote_ip` de vps-ingress y la sesión
con segundo factor. Que el límite de intentos y la auditoría no dependan sólo de esa
cabecera.

## Despliegue endurecido (`docker-compose.endurecido.yml`)

Es el compose de producción que cumple la sección 3 de la Especificación Maestra Motor
Hefesto v2026.11, y es el que usa la isla: `docker-compose.prod.yml` queda para el camino
no-isla (desarrollo contra el compose de producción). La imagen se trae de GHCR; en la
isla no se compila nada.

### Qué corre y en qué red

| Servicio | Qué es | Usuario | Redes | Salida a internet |
|---|---|---|---|---|
| `cloudflared` | Túnel saliente de las API públicas (Cloudflare → `api:8000`) | 65532:65532 | `net-public-edge`, `net-api-core` | sí |
| `api` | Laravel con `HEFESTO_ROL=api`: solo `/api/v1/*` y las sondas | 82:82 | `net-api-core`, `net-data-vault`, `net-observability` | no |
| `backoffice` | Laravel con `HEFESTO_ROL=backoffice`: Filament y Livewire; se publica en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}` y se alcanza solo por VPN | 82:82 | `net-private-admin`, `net-data-vault`, `net-observability` | no |
| `worker` | `queue:work` (colas `default` y `cf-pages-webhooks`) | 82:82 | `net-workers`, `net-data-vault`, `net-egress` | sí |
| `scheduler` | `schedule:work` | 82:82 | `net-workers`, `net-data-vault` | no |
| `db` | PostgreSQL 17: rol de administración y rol de la aplicación | 70:70 | `net-data-vault` | no |
| `redis` | Redis | 999:1000 | `net-data-vault` | no |

**El único servicio que publica un puerto es el `backoffice`, y sale por VPN.** `api`,
`worker` y `scheduler` son la misma imagen (`${COTIZADOR_IMAGEN}:${APP_REVISION}`) y el
mismo código: la mitad que sirve cada uno la decide `App\Http\Middleware\FronteraDeRol`.
Todos corren con usuario numérico sin privilegios, `read_only: true`, `cap_drop: ["ALL"]`,
`no-new-privileges` y tmpfs `noexec,nosuid,nodev` solo en `/tmp` (y `/run/postgresql` en la
base).

**Cómputo sin estado.** Los servicios de aplicación no montan ningún volumen: Laravel
escribe solo en el tmpfs `/tmp` (`LARAVEL_STORAGE_PATH`, `APP_*_CACHE`), las sesiones, la
caché y las colas van a Redis, los archivos al disco `s3` (`AWS_ENDPOINT`, `AWS_BUCKET`) y
los logs salen en JSON por stderr. Destruir un contenedor no pierde nada. Lo único en
disco son los datos de `db` y `redis`, bajo `${ISLA_DATOS}`.

**Una etiqueta por commit; GHCR permite volver a publicarla (por ejemplo, con `workflow_dispatch`), así que no garantiza integridad: el arquitecto registra el digest de cada publicación.**

### Qué exige del host (lo aplica infra-contabo, no este repo)

1. **Demonio rootless** (ya es así: una isla por sistema, sin `/var/run/docker.sock`).
   Los topes `cpus`, `mem_limit` y `pids_limit` necesitan cgroup v2 con delegación al
   usuario de la isla; sin eso el demonio rootless los ignora.
2. **Siete redes por isla** en vez de una: el `default-address-pools` del dockerd de la
   isla tiene que alcanzar para siete subredes dentro de `ISLA_SUBRED`.
3. **Recursos**: la suma de los siete servicios es 4,5 CPU y unos 4 GB; el tope `recursos`
   de la isla tiene que cubrirla.
4. **Datos**: `${ISLA_DATOS}/postgres` (70:70) y `${ISLA_DATOS}/redis` (999:1000), con el
   mismo cálculo de dueño.
5. **El app.env de la isla** (`~/config/app.env`) solo interpola el compose; no entra a
   ningún contenedor. Trae `ISLA_SLUG`, `ISLA_DATOS`, `ISLA_SECRETOS`, `APP_URL`,
   `TRUSTED_PROXIES`, `HEFESTO_VPN_CIDRS`, `ISLA_BIND_IP`, `ISLA_PUERTO_ADMIN`,
   `DB_ADMIN_USERNAME`, `DB_USERNAME` y `AWS_ENDPOINT`, `AWS_BUCKET`.
   Una variable nueva no secreta se agrega al bloque `x-laravel-entorno`; un secreto
   nuevo, como archivo más su `X_FILE: /run/secrets/x`
   (`App\Support\Despliegue\SecretosDeArchivo`).
6. **Cloudflare**: un túnel gestionado por token, cuya ruta de ingreso apunta a
   `http://api:8000`. La regla de entrada del túnel en el panel de Cloudflare se limita a la ruta `^/api/`, con una regla final 404; `/healthz`, `/readyz` y `/up` no se publican.
   El API público se valida con un Service Token de Cloudflare Access: sus variables son `CF_ACCESS_CLIENT_ID` y `CF_ACCESS_CLIENT_SECRET`, y en el contenedor `api` llegan como `CF_ACCESS_CLIENT_ID_FILE` y `CF_ACCESS_CLIENT_SECRET_FILE` (sin valores, por supuesto).
7. **Cortafuegos de salida**: Compose no filtra destinos. Acotar la salida de
   `net-public-edge` y `net-egress` a Cloudflare, al correo y al Deploy Hook es una regla
   del host.
8. **El puerto de administración**: El puerto de administración solo acepta conexiones desde vps-ingress (cortafuegos del host, también sobre `lo`), o se publica en un `bind` que las otras islas no alcanzan.

#### Secretos como archivos

Un archivo por secreto y por consumidor, en `${ISLA_SECRETOS}/<consumidor>/<archivo>`
(por ejemplo `/srv/islas/<slug>/config/secretos`), modo `0400`:

| Consumidor | uid:gid | Archivos |
|---|---|---|
| app (api, backoffice, worker, scheduler) | 82:82 | `app/app_key`, `app/db_password`, `app/redis_password`, `app/aws_access_key_id`, `app/aws_secret_access_key`; solo `api` suma `app/cf_access_client_id` y `app/cf_access_client_secret` |
| db | 70:70 | `db/db_admin_password` y `db/db_password` (la clave del rol de aplicación, con la que el init crea el rol) |
| redis | 999:1000 | `redis/redis_password` |
| cloudflared | 65532:65532 | `cloudflared/tunnel_token` |

`app/db_password` y `db/db_password` contienen la misma clave (la del rol de aplicación); `db/db_admin_password` es distinta.

Compose **ignora** `uid`, `gid` y `mode` en los secretos de archivo (avisa «secrets
`uid`, `gid` and `mode` are not supported, they will be ignored») y no admite secretos
tomados del entorno en un servicio de solo lectura: los permisos son los del archivo en
el host. En rootless el usuario N del contenedor (N ≥ 1) es, en el host,
`inicio_del_rango_subuid + N − 1` (el rango está en `/etc/subuid`); el archivo tiene
que pertenecer a ese uid. Con un `0400` del usuario de la isla el proceso del
contenedor recibe «Permission denied» y la aplicación no arranca: lo dice nombrando la
variable `*_FILE`, nunca el contenido. El dueño de los secretos de la fila `db` se
calcula igual, con `/etc/subuid`, para 70:70: si el archivo no es legible por el proceso
del contenedor, el init no puede leer la clave y aborta.

Si falta o está vacío `cf_access_client_id` o `cf_access_client_secret`, `api` no arranca
(`SecretosDeArchivo` falla cerrado) e `isla-desplegar` revierte.

### Runbook de arranque

La primera vez, con la base vacía. Antes de (1), todos los archivos de la tabla de
secretos tienen que existir en el host con su dueño.

```bash
# Antes: app/app_key, app/db_password, app/redis_password, app/aws_access_key_id,
# app/aws_secret_access_key, app/cf_access_client_id y app/cf_access_client_secret
# tienen que existir en el host, con su dueño.
export APP_REVISION=<sha>
cd ~/repo
git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>
test "$(stat -c %a docker/postgres-rol-app/10-rol-de-aplicacion.sh)" = 755 || chmod 0755 docker/postgres-rol-app/10-rol-de-aplicacion.sh
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml up -d db redis
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\du"'
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml run --rm api php artisan migrate --pretend
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml run --rm api php artisan migrate --force
ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>
```

(1) `up -d db redis`: los datos primero. (2) El `\du` comprueba que el rol de la
aplicación existe y no es superusuario. (3) `migrate --pretend` imprime el SQL: revísalo
antes de `migrate --force`. (4) `isla-desplegar` levanta todo y espera `/readyz`; si algo
no queda sano, vuelve a la etiqueta anterior.

`run --rm api` espera a la base sin límite (`docker/docker-entrypoint.endurecido.sh:35-37`).
Si un servicio de aplicación reinicia en bucle, `docker compose logs <servicio>` muestra la
causa en la primera línea (un `*_FILE` ilegible, o `ArranqueDeProduccion`).

### Base de datos: el rol de administración y el de la aplicación

PostgreSQL corre con dos roles distintos: `POSTGRES_USER` es el rol de ADMINISTRACIÓN
(superusuario, el único que puede respaldar y el que crea al otro), y el rol de la
aplicación lo crea el init, sin superusuario y sin BYPASSRLS, para que una política RLS
futura no se la salte. Las migraciones corren con el rol de la aplicación; el dump de
infra, con el de administración.

El init solo corre si no existe `${ISLA_DATOS}/postgres/pgdata/PG_VERSION`. Con la base ya
inicializada, el `exec` del script

```bash
APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec db /docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh
```

(el script lee `POSTGRES_USER`, `POSTGRES_DB` y el secreto montado) solo sirve si el
clúster se creó con este compose (mismo `DB_ADMIN_USERNAME`) y el rol de la aplicación
todavía no existe (`\du`). En cualquier otro caso: sin datos que conservar, se para `db` y
se vacía `${ISLA_DATOS}/postgres`; con datos, procedimiento manual con `REASSIGN OWNED BY <rol viejo> TO <rol de aplicación>` como administración, revisado antes.

### Tensiones con la especificación (decididas, no ocultas)

- **`net-egress` no está en la especificación.** Una red `internal: true` no tiene salida,
  y el `worker` (Deploy Hook de Cloudflare Pages, correo en cola) la necesita. Es una
  séptima red, sin puertos, con ese único miembro.
- **`net-private-admin` no es `internal`**: Docker no publica los puertos de una red interna,
  así que el backoffice, que se publica en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`,
  necesita una red con salida. Lo que acota el panel es el cortafuegos del host.
  vps-ingress **debe** filtrar la ruta del admin por IP de origen VPN (`remote_ip`).
- **`api` y `backoffice` no tienen salida a internet.** El almacenamiento de objetos
  (`AWS_ENDPOINT`) tiene que ser alcanzable desde `net-data-vault`; si es un servicio
  externo hace falta un punto de acceso dentro de esa red, que este compose no despliega.
  Lo mismo vale para cualquier llamada HTTP saliente hecha en línea desde el panel: va por
  cola (el `worker` sí sale) o no funciona.
- **`api` y `backoffice` se ven entre sí** porque comparten `net-data-vault` y
  `net-observability`. Desde fuera, al panel lo protegen la VPN, el filtro `remote_ip` de vps-ingress y la sesión con segundo factor. Una API comprometida llega a `backoffice:8000` por `net-data-vault`, y como `TRUSTED_PROXIES` confía en `ISLA_SUBRED`, puede falsear `X-Forwarded-For`: frente a ella solo queda la sesión con segundo factor (riesgo residual; lo cierra el carril «aislar el backoffice de la api»).
- **tmpfs solo en `/tmp` y `/run`**: la base necesita además su socket, que vive en
  `/run/postgresql`; un tmpfs sobre `/run` entero tapa ese directorio y PostgreSQL aborta.
- **Sin healthcheck en `cloudflared`**: su imagen no trae shell ni cliente HTTP.

## Desarrollo local contra el compose de producción

Para probar `docker-compose.prod.yml` sin isla, un `.env` de mentira con las mismas claves
(`ISLA_SLUG`, `ISLA_BIND_IP=127.0.0.1`, `ISLA_PUERTO`, `ISLA_DATOS=/tmp/isla-prueba`, …) y
`ISLA_ENV_FILE` apuntando a él:

```bash
ISLA_ENV_FILE=/ruta/isla.env docker compose --env-file /ruta/isla.env -f docker-compose.prod.yml config
```
