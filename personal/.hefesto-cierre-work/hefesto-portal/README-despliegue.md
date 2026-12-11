# Despliegue en la isla Docker rootless `portal` (Contabo, infra-contabo)

El portal corre en su **isla**: un usuario sin privilegios (`isla-portal`) con **su propio
dockerd rootless**, creado por el rol `islas` de infra-contabo (`make apply TAGS=islas`,
rama `feat/islas-rootless`). El Docker de root del servidor no se toca. Ser del grupo `docker`
equivale a ser root; una isla no lo es, y un workflow comprometido (el runner corre como la
isla) queda dentro de ella.

```
internet ──443──▶ vps-ingress (Caddy, Docker de root)
                       │ red interna `islas` 172.31.251.0/24 (ufw: sólo 172.31.251.2 → 172.31.251.1:<puerto>)
                       ▼
            172.31.251.1:<ISLA_PUERTO>  ──▶  app (FrankenPHP/Octane :8000)            ┐
                                             worker · scheduler · db · redis           │ dockerd rootless
                                             anonimizador (red interna `asistente`)    ┘ de isla-portal
                                             (sin puertos publicados)                    red de ISLA_SUBRED
```

## Estado al 2026-11-30

Leído de GitHub con `gh` y del repositorio. **No se entró al servidor**: todo lo
que depende de él queda «sin verificar».

| Qué | Estado | Cómo se comprobó |
|---|---|---|
| Rama `main` | **No existe** en el remoto; la rama por omisión es `develop`. Sin `main` no corren «Despliegue» ni «Migrar», que solo aceptan esa rama | `gh api repos/…/branches`, verificado 2026-11-30 |
| Variable `DESPLIEGUE_ISLA` | `false`: el despliegue está apagado | `gh api …/actions/variables`, verificado 2026-11-30 |
| Variable `RUNNER_CI` | `xeon`: el CI corre en el Xeon | ídem |
| Environment `produccion` | Existe, con regla de ramas (`main`). **No tiene revisor obligatorio**, que este documento pide en «Primera vez», paso 8 | `gh api …/environments`, verificado 2026-11-30 |
| Runner de la isla | Hay un runner propio con la etiqueta `isla-portal` y aparece en línea | `gh api …/actions/runners`, verificado 2026-11-30 |
| Llaves de despliegue | Dos, las dos de solo lectura | `gh api …/keys`, verificado 2026-11-30 |
| Workflows registrados | `gh workflow list --all` solo muestra «CI» y «Consola»; «Despliegue» y «Migrar» no aparecen. Causa sin verificar | verificado 2026-11-30 |
| Secretos del repositorio | Está definido `HEFESTO_READ_TOKEN`. `COMPOSER_GH_TOKEN`, que `ci.yml` nombra, no está definido (el portal no usa paquetes privados) | `gh api …/actions/secrets` (solo nombres), verificado 2026-11-30 |
| Qué versión corre en producción, si corre alguna | Sin verificar | — |
| Migraciones aplicadas en producción | Sin verificar | — |
| Funciones encendidas en producción | Sin verificar | — |

Hacia dónde va: la plataforma unificada (decisión D1, 2026-11-30) deja al portal
como solo sitio público y lleva la cuenta del cliente a «Central». Cuando eso
ocurra, este despliegue pierde el área `/app` y la API de cliente. Sin fecha.

## El contrato (lo que cumple este repo)

| Pieza | Regla |
|---|---|
| Runner | `runs-on: [self-hosted, isla-portal]`. Trae `DOCKER_HOST` (socket rootless), `ISLA_SLUG`, `ISLA_ENV_FILE`, `ISLA_DATOS`, `ISLA_REPO`. Sin `sudo`, sin `/var/run/docker.sock`, sin `docker login`. |
| Compose | `docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml up -d --wait`. Archivo **autónomo** (no extiende el de desarrollo). |
| Puertos | Un único servicio publica, y sólo así: `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000`. Base, Redis, worker, scheduler, anonimizador y ClamAV sin puertos. |
| Entorno | `env_file: ${ISLA_ENV_FILE}` en app, worker y scheduler; los tres arrancan con el entrypoint de producción. Dentro del contenedor no hay archivo `.env`: la configuración llega sólo por entorno. |
| Red | Sin `subnet` fija: el dockerd de la isla reparte de `ISLA_SUBRED`. `TRUSTED_PROXIES` = `ISLA_SUBRED` (la app ve como origen la puerta de enlace de su red y el cliente real en `X-Forwarded-For`, que pone vps-ingress). |
| Recursos | `cpus`, `mem_limit` y `pids_limit` por servicio; la suma (5,5 CPU, 7,5 GiB, 1792 procesos; el anonimizador solo pide 3 GiB y ClamAV 1,5 GiB) no puede pasar el tope de la isla: `recursos: {cpus: 6, memoria: 9G, pids: 4096}` como mínimo. `restart: unless-stopped`. |
| Datos | Bind mounts bajo `${ISLA_DATOS}` (`storage/`, `mariadb/`, `redis/`, `clamav/`): entran al respaldo de la isla. |
| Secretos | El `.env` lo escribe el host desde sops. **El workflow no crea ni copia secretos.** |
| Migraciones | **Nunca automáticas.** Ver «Migraciones». |
| Repositorio | **Privado.** Con un runner self-hosted, un PR desde un fork correría código ajeno dentro de la isla. Por eso tampoco hay disparo por `pull_request`. |

El `.env` que entrega el rol (`/srv/islas/portal/config/app.env`, 0600, valores entre
comillas simples) trae `ISLA_SLUG`, `ISLA_BIND_IP=172.31.251.1`, `ISLA_PUERTO`,
`ISLA_SUBRED`, `ISLA_DOMINIO`, `ISLA_DATOS`, `APP_URL=https://<dominio>`,
`TRUSTED_PROXIES=<ISLA_SUBRED>`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`,
`APP_KEY` y las variables `env` de la isla. El portal no usa paquetes privados de Composer:
no hace falta `COMPOSER_GH_TOKEN`.

## El anonimizador, dentro de la isla

`hefesto-anonimizador` corre como servicio `anonimizador` del mismo compose: sin puertos,
sólo en la red `asistente` (interna: sin salida a internet; los modelos vienen horneados),
con `read_only`, `cap_drop: ALL`, `mem_limit: 3g` (medido ~965 MiB por lote de 32 textos;
no bajar de 2g sin volver a medir). La app, el worker y el scheduler lo llaman en
`http://anonimizador:8080` (fijado en el compose, no en el `.env`).

- **Token**: uno solo, `ASISTENTE_ANONIMIZADOR_SECRETO` (≥ 32 caracteres), que llega del
  compartido `token_anonimizador` del rol `islas` (`make isla-secretos COMPARTIDO=token_anonimizador`).
  NO se genera también como secreto propio de la isla: el rol rechaza una variable con dos
  fuentes. La app lo
  manda como Bearer (llega por `env_file`); al anonimizador le llega como **archivo**
  (`ANONIMIZADOR_TOKEN_FILE=/run/secrets/anonimizador_token`, secreto de Compose con
  `environment:`), nunca en su entorno.
- **Imagen** (~4 GB): no se construye en este repo ni se baja de un registro
  (`pull_policy: never`, para que Compose nunca busque ese nombre en Docker Hub). Se
  construye en el equipo de administración desde `hefesto-anonimizador` (`make build`, con
  `make trivy`) y se carga en el dockerd de la isla, que es el único que la ve:

  ```bash
  docker save hefesto-anonimizador:<versión> | ssh <servidor> \
      'sudo -u isla-portal DOCKER_HOST=unix:///run/user/<uid>/docker.sock docker load'
  ```

  La etiqueta va en el `.env` de la isla como variable `env` (no secreta):
  `ANONIMIZADOR_IMAGEN: hefesto-anonimizador:<versión>`. Sin ella, Compose no arranca.
  **No verificado** contra una isla real: el rol no cubre cómo llegan imágenes que no se
  construyen en el runner.

## Lo que el portal necesita de otras islas

El registro de tenants (Postgres) y los webhooks internos de n8n viven en la isla
`control` (hefesto-registro, README «Isla control»). Cada dockerd rootless tiene su propia
red, así que una isla no ve a la otra por nombre: el rol `islas` de infra-contabo
(README «Islas: red entre islas») publica los puertos de `control` en la IP del host en
br-islas (`172.31.251.1`) y, como `control` declara `acceso: {portal: [postgres, interno]}`,
abre sólo esos dos puertos sólo a la isla portal (cadena `ISLAS-SALIDA`). En el `app.env`
del portal el rol escribe:

| Variable (la escribe el rol) | Ejemplo | El compose la convierte en |
|---|---|---|
| `ISLA_CONTROL_POSTGRES_IP` | `172.31.251.1` | `REGISTRY_HOST` |
| `ISLA_CONTROL_POSTGRES_PUERTO` | `18004` | `REGISTRY_PORT` |
| `ISLA_CONTROL_INTERNO_IP` | `172.31.251.1` | `N8N_INTERNAL_URL = http://<ip>:<puerto>/webhook/` |
| `ISLA_CONTROL_INTERNO_PUERTO` | `18005` | (idem) |

El compose fija además `REGISTRY_SSLMODE: prefer` y `N8N_RED_INTERNA: "true"`: el tráfico
va por br-islas del mismo host y no sale del servidor. No hay ningún host ni IP escrito a
mano (`PuertosDeProduccionTest`): sin las cuatro variables, Compose no arranca.

`N8N_RED_INTERNA=true` **no** abre http en general: en producción el arranque
(`ArranqueDeProduccion`) sólo acepta `N8N_INTERNAL_URL` en http si el host es exactamente
la IP de br-islas (`config('n8n.ip_red_islas')`, fija en código); cualquier otro host, un
nombre o una URL con `usuario@` sigue exigiendo https.

Los secretos llegan por `env_file` desde `compartidos` del rol, nunca interpolados en el
compose:

- `REGISTRY_PASSWORD` ← `pg_portal_reader` (la misma clave que `REGISTRO_PORTAL_READER_PASSWORD`
  de `control`). `REGISTRY_DATABASE`/`REGISTRY_USERNAME` quedan en sus valores por omisión
  (`hefesto_registry`, `portal_reader`).
- `N8N_INTERNAL_HMAC_SECRET` ← `hmac_portal_n8n`. El portal **no lee** `N8N_HMAC_SECRET`: si
  la isla lo entrega con ese nombre, los comandos a n8n quedan `failed` (fallo cerrado, sin
  firma no se envía nada). El ejemplo del rol (`docs/islas-hefesto-ejemplo.yml`) ya lo entrega
  al portal como `N8N_INTERNAL_HMAC_SECRET` en el checkout local de infra-contabo (verificado
  2026-11-30); en su rama principal y en el servidor, sin verificar.

## Antivirus de las subidas (ClamAV), dentro de la isla

Decisión 6e (opción b, 2026-10-10). Todo archivo que sube un cliente (adjuntos del
Estudio, fotos de maqueta) o César (entregables) pasa por clamd antes de guardarse.

- **Servicio `clamav`**: imagen oficial `clamav/clamav:1.5.4` fijada por digest, sin puertos;
  la app, el worker y el scheduler lo alcanzan en `clamav:3310` por la red **interna**
  `antivirus`. Está también en `default` sólo para que freshclam baje las firmas. Firmas en
  `${ISLA_DATOS}/clamav` (entran al respaldo; no se bajan enteras en cada recreación).
  `mem_limit: 1536m` (clamd tiene la base oficial en RAM, ~1 GiB, y la duplica un momento
  al recargarla).
- **Configuración**: `ANTIVIRUS_DRIVER=clamav`, `CLAMAV_HOST`, `CLAMAV_PUERTO` van fijados en
  el compose; los tiempos (`CLAMAV_SEGUNDOS_CONEXION`, 3 s; `CLAMAV_SEGUNDOS_RESPUESTA`,
  30 s) se pueden ajustar en el `.env`. **Con `ninguno` la aplicación no arranca en
  producción** (`ArranqueDeProduccion::problemasDelAntivirus`).
- **Falla cerrado**: si clamd no responde o contesta con error, la subida NO se pierde ni
  pasa como limpia: queda **en cuarentena** (`pending`), el cliente la ve listada con «En
  revisión de seguridad» y su descarga da 403 (también para César en el panel). El
  scheduler corre `uploads:reescanear` cada 10 minutos; el panel (Estudio → Archivos)
  cuenta en el menú lo que está en cuarentena o infectado y tiene «Reescanear».
- **Infectado**: al subir, se rechaza y queda `upload.infected` en `portal_audit` (tipo de
  subida y SHA-256; nada del cliente). Al reescanear, la fila pasa a `infected`, el archivo
  se borra del disco y se audita igual.
- **Primera vez**: freshclam baja ~300 MB de firmas y clamd no queda sano hasta tenerlas
  (varios minutos), más que el `--wait-timeout 300` del despliegue. Antes del primer
  despliegue, levantarlo solo y esperar a que esté `healthy`:

  ```bash
  mkdir -p "$ISLA_DATOS/clamav"
  docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml up -d --wait --wait-timeout 900 clamav
  ```

  Si freshclam no puede escribir en `$ISLA_DATOS/clamav`, darle ese directorio al usuario
  `clamav` de la imagen (`docker compose … run --rm clamav id clamav`). **No verificado**
  contra una isla real.
- **Lo subido antes de encender el antivirus** queda `unscanned`; pasarlo una vez:
  `docker compose … exec app php artisan uploads:reescanear --sin-escanear`.

## Primera vez

Desde el equipo de administración, **por WireGuard** (el SSH del servidor no está abierto
a internet; ver el README de infra-contabo).

1. **Repositorio privado** en GitHub con este proyecto.
2. **La entrada de la isla** en `group_vars/<servidor>/vars.yml` de infra-contabo, con
   `islas_activo: true`: `slug: portal` (es la etiqueta `isla-portal` de `desplegar.yml` y
   `migrar.yml`; si se elige otro slug, cambiar también esas dos etiquetas), `uid`, `puerto`,
   `subred`, `dominio`, `repo`, `recursos` (ver el contrato), `env` (`ANONIMIZADOR_IMAGEN`,
   `ADMIN_ALLOWED_CIDRS` y el resto de la plantilla; **no** `REGISTRY_HOST`/`N8N_INTERNAL_URL`,
   que salen de las `ISLA_CONTROL_*` del rol), `compartidos` (`REGISTRY_PASSWORD`,
   `N8N_INTERNAL_HMAC_SECRET`, `ASISTENTE_ANONIMIZADOR_SECRETO`) y `respaldo.dumps` con el
   contenedor `portal-db` (ver `docs/islas-hefesto-ejemplo.yml` de infra-contabo). La isla
   `control` tiene que declarar `acceso: {portal: [postgres, interno]}`.
3. **Secretos** en sops (en infra-contabo, sin imprimirlos):

   ```bash
   make isla-secretos ISLA=portal VARIABLES="DB_PASSWORD DB_ROOT_PASSWORD REDIS_PASSWORD"
   make isla-secretos ISLA=portal VARIABLES=APP_KEY FORMATO=app_key   # base64:<32 bytes>, formato de Laravel
   make isla-secretos COMPARTIDO="pg_portal_reader hmac_portal_n8n token_anonimizador"   # REGISTRY_PASSWORD, N8N_INTERNAL_HMAC_SECRET (con control) y ASISTENTE_ANONIMIZADOR_SECRETO
   sops edit group_vars/<servidor>/secretos.sops.yaml   # solo las claves de proveedores (Anthropic, Flow, R2, Turnstile…)
   ```

   Cada `make isla-secretos` genera el valor desde `/dev/urandom` directo a sops: nadie lo ve.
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
   make apply TAGS=islas EXTRA='-e {"islas_runner_tokens": {"portal": "<token>"}}'
   ```

6. `make verificar ROL=islas` y `make verificar ROL=firewall`. DNS: el rol escribe la
   especificación en `salida/dns/` para crear el registro a mano.
7. **La imagen del anonimizador**, cargada en la isla (sección de arriba).
8. **Encender el despliegue**: variable de repositorio `DESPLIEGUE_ISLA=true` (Settings →
   Actions → Variables). Sin ella `desplegar.yml` no corre: sin runner, el job quedaría en
   cola para siempre bloqueando los siguientes. Y el environment **`produccion`**
   (Settings → Environments) con regla de ramas «sólo `main`» y revisor obligatorio: los dos
   workflows lo declaran, así que ninguno llega al runner de la isla desde otra rama ni sin
   que una persona lo apruebe. Los dos exigen además `github.repository` =
   `Hefesto-spa/hefesto-portal` y `github.ref` = `main`; «Migrar» sólo acepta una
   revisión que ya esté en `main`.
9. **Primer despliegue**: Actions → «Despliegue» → *Run workflow* (un push forzado no lo
   dispara). Con la base vacía se detiene a propósito: correr «Migrar» (abajo) con el SHA
   que muestra. Después, una sola vez, el seeder y los borradores legales, con el
   contenedor ya levantado:

   ```bash
   docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml exec app php artisan db:seed --force
   docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml exec app php artisan legal:cargar-borradores
   ```

## La imagen

`Dockerfile` en tres etapas: `composer:2` (dependencias, con el instalador de
extensiones fijado por digest), `node:26-alpine` (build de Vite) y la final sobre
`dunglas/frankenphp:1.13.6-php8.5.13-alpine`, fijada por digest (PR #34). La
versión de FrankenPHP y de PHP no puede bajar: lo vigilan `HigieneDeDespliegueTest`
y `tools/auditar.sh`. Encima van los ajustes de `docker/php-seguridad.ini`,
`docker/99-php2shell-hardening.ini` y `docker/php/99-security-cve-2026-126714.ini`, y Octane recicla cada worker a las 100
peticiones (`docker/docker-entrypoint.prod.sh`; un envoltorio reescribe el valor si
alguien arranca con otro).

## El CI (`ci.yml` y `consola.yml`)

Corren en cada PR hacia `main` o `develop`, en cada push a `main` y a mano. Un
push directo a `develop` no los dispara. Ninguno escribe en el repositorio.

| Workflow | Job | Qué hace | ¿Bloquea? |
|---|---|---|---|
| CI | Pint + Pest | Pint, PHPStan nivel 8 sin baseline, `composer audit`, migraciones y Pest, con MariaDB 11.8.9, Redis 7 y un PostgreSQL 17 que hace de registro de pruebas. PHP 8.5, Node 26 | Sí |
| CI | Trivy (vulnerabilidades) | `trivy fs` 0.74.0, con suma verificada | No: solo informa |
| CI | Playwright E2E | Accesibilidad y recorridos con la aplicación levantada. PHP 8.5, Node 24 | Sí en accesibilidad |
| CI | Secretos (gitleaks) | gitleaks 8.30.1 sobre el árbol y sobre todo el historial | Sí |
| Consola | TypeScript + Vitest + build | `tsc`, Vitest y el build de Vite. Node 24 | Sí |

- **Dónde corren.** Lo decide la variable de repositorio `RUNNER_CI` (PR #24 y
  #35). Con `xeon`, en una máquina virtual limpia y de un solo uso del CI del
  Xeon (etiqueta `xeon-ci`), con salida a internet y sin red hacia la LAN. Sin
  la variable, en GitHub (`ubuntu-24.04` para Pest, porque con 26.04 falla una
  prueba de PDF por la versión de qpdf; `ubuntu-latest` para el resto). Las PR
  de Dependabot van siempre al Xeon; las PR desde forks, siempre a GitHub.
- **Registro de pruebas.** El job de Pest trae las migraciones reales de
  `hefesto-registro` con el secreto `HEFESTO_READ_TOKEN`. La variable opcional
  `HEFESTO_REGISTRO_REF` fija la rama, etiqueta o SHA de ese repositorio; sin
  ella usa `main`.
- **Estado.** El paso `composer audit` falló en la PR #36 el 2026-11-27 por 7
  avisos en 5 paquetes (verificado 2026-11-30 en el registro de esa corrida).
  Mientras no se suban esas dependencias, el job «Pint + Pest» de toda PR queda
  en rojo aunque el cambio no toque código.
- Las pruebas bats de `tools/dev` (`make test-shell`) no corren en el CI.

## Cada despliegue (`.github/workflows/desplegar.yml`)

Con cada push a `main` (o a mano):

1. Comprueba que es el runner de **esta** isla y que `DOCKER_HOST` es el socket rootless.
2. Trae el commit a `$ISLA_REPO` con la llave de despliegue.
3. `docker compose … build`: imagen `portal-app:<sha>` (la limpieza semanal de la isla
   conserva las 3 más recientes: son el rollback).
4. Comprueba que la imagen no lleva `.env` ni `auth.json`.
5. **Migraciones pendientes**: corre `migrate --pretend` con la imagen nueva contra la base
   actual. Si hay alguna, deja el SQL en el resumen del job, **no levanta la versión nueva**
   y falla a propósito: la anterior sigue sirviendo.
6. `up -d --wait --no-build`: si la versión nueva no queda sana, vuelve sola a la anterior
   (`$ISLA_DATOS/.ultima-revision`) y el job falla igual, para que se note. El entrypoint
   compila las cachés de configuración y rutas en cada arranque.

## Migraciones: nunca solas en producción

Ni el entrypoint de producción ni `desplegar.yml` corren `migrate`
(`MigracionesNoSeAplicanSolasEnProduccionTest`). El SQL lo revisa una persona:

1. En desarrollo: `make migraciones-sql DESDE=<prefijo de la primera migración
   nueva>` escribe `docs/migraciones/<fecha>.sql` (`artisan migrate --pretend`
   contra una base desechable; con `DESDE`, solo las nuevas). César lo lee y lo commitea
   junto con la migración.
2. Cuando «Despliegue» se detiene por migraciones pendientes, comparar el SQL del resumen
   del job con el revisado.
3. **Respaldo** de la base, hecho por el host (los dumps de la isla corren contra su
   dockerd): en infra-contabo, `make respaldo-ahora REPO=isla-portal`.
4. Actions → «Migrar» (`.github/workflows/migrar.yml`) → *Run workflow* con
   `revision=<sha completo>` y `confirmar=MIGRAR`. Aplica `migrate --force` con la imagen
   de esa revisión y levanta esa versión.

## Respaldos

Los hace **el host**, no la aplicación: el rol `respaldos` de infra-contabo (restic, cifrado,
a R2) respalda `~/datos` y los volúmenes de la isla, y el dump de la base declarado en
`respaldo.dumps` (contenedor `portal-db`, que fija `docker-compose.prod.yml`). Con dump, el
datadir crudo se excluye (no es consistente en caliente). `spatie/laravel-backup` sigue
disponible para desarrollo y para la página «Respaldos» del panel, y su programación diaria
se apaga sola dentro de una isla (`routes/console.php` mira `ISLA_SLUG`).

## Lo que el despliegue NO hace, a propósito

- **No toca los archivos subidos.** Están en `${ISLA_DATOS}/storage`; si el despliegue los
  tocara, un error se llevaría los adjuntos de los clientes.
- **No corre el seeder.** Solo la primera vez, a mano. Un seeder que corriera en
  cada despliegue borraría el contenido que el editor cargó desde el panel.
- **No abre puertos.** Sólo `${ISLA_BIND_IP}:${ISLA_PUERTO}`, al que llega únicamente
  vps-ingress.

## Riesgo residual (documentado en infra-contabo)

Los procesos locales del host (incluidas otras islas, por su slirp4netns) pueden abrir
`172.31.251.1:<puerto>` por `lo`. Ese puerto es el HTTP que ya es público por Caddy; lo que
permite de más es falsear `X-Forwarded-For`, porque la app confía en `ISLA_SUBRED`. En el
portal eso alcanza al candado de `/admin` por `ADMIN_ALLOWED_CIDRS` (un proceso local puede
declararse dentro de WireGuard; el ingreso y el MFA siguen exigiéndose) y al límite de
intentos por IP: que ninguno dependa sólo de esa cabecera.

## Desarrollo local contra el compose de producción

Para probar `docker-compose.prod.yml` sin isla, un archivo de entorno de mentira con las
mismas claves (`ISLA_SLUG`, `ISLA_BIND_IP=127.0.0.1`, `ISLA_PUERTO`,
`ISLA_DATOS=/tmp/isla-prueba`, `ANONIMIZADOR_IMAGEN`, …) y `ISLA_ENV_FILE` apuntando a él:

```bash
ISLA_ENV_FILE=/ruta/isla.conf docker compose --env-file /ruta/isla.conf -f docker-compose.prod.yml config
```

## Registro de tenants (segunda conexión)

- La imagen trae `pdo_pgsql` (Dockerfile): el portal lee el registro de tenants de Hefesto
  (PostgreSQL) por la conexión `registry` de `config/database.php`.
- Entra SOLO como `portal_reader` (SELECT sobre `v_portal_*`). Variables `REGISTRY_*` en el
  entorno del servidor (sin valores en el repo); la contraseña sale de SOPS. Con
  `REGISTRY_PASSWORD=portal_reader_dev` (la del contenedor de pruebas) el arranque en
  producción se detiene (`CredencialesDePlantilla`).
- En pruebas: `make registry-test` (o `bin/registry-test-up`) levanta un Postgres desechable
  con las migraciones reales de `hefesto-registro` y el fixture `demointerno`. El fixture NO pasa por
  `bin/migrar sembrar` (que solo admite el catálogo, con `registry_seeder`): `registry-test-up` lo carga con
  la conexión de administrador del contenedor de pruebas, y se niega si el contenedor no es ese servicio.

## Portal de Hefesto: lo que hay que tener antes de abrir (R1–R5)

Variables **sin valores** (los valores van por SOPS → entorno; cada una está
explicada en la plantilla de entorno, y `docs/env-pendiente.md` dice lo que falta
corregir en ella):

| Grupo | Variables |
|---|---|
| Registro (solo lectura) | `REGISTRY_HOST`, `REGISTRY_PORT`, `REGISTRY_DATABASE`, `REGISTRY_USERNAME` (= `portal_reader`), `REGISTRY_PASSWORD`, `REGISTRY_SSLMODE` |
| n8n | `N8N_INTERNAL_URL` (red interna), `N8N_INTERNAL_HMAC_SECRET`, `N8N_INTERNAL_HMAC_SECRET_PREVIOUS` (solo durante una rotación) |
| Panel | `ADMIN_ALLOWED_CIDRS` (subred WireGuard), `TRUSTED_PROXIES` (= `ISLA_SUBRED`, lo escribe el rol) |
| Turnstile | `TURNSTILE_ENABLED`, `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET` (en producción no se puede apagar) |
| Marca | `R2_BRAND_ACCESS_KEY_ID`, `R2_BRAND_SECRET_ACCESS_KEY`, `R2_BRAND_ENDPOINT`, `R2_BRAND_BUCKET` (token de UN bucket), `LOGO_PROVIDER`, `LOGO_MONTHLY_CAP_USD` |
| Bitácora | `PORTAL_AUDIT_HMAC_KEY` |
| Contacto | `CONTACTO_DESTINO` (sin valor, el formulario no manda nada), `RESEND_API_KEY`, `CONTACTO_INDICE_HMAC_KEY` (clave del índice ciego del correo de los mensajes; vacía = derivada de `APP_KEY`). Ver `docs/CORREO-RESEND.md` |
| API pública | `API_PUBLICA_ORIGENES` (lista exacta de orígenes para CORS; nunca `*`), `API_PUBLICA_POR_MINUTO` (120 por omisión) |
| API del área de cliente | `AREA_CLIENTE_ORIGENES` (lista exacta, con esquema; **vacía = no pasa ninguna escritura**), `AREA_CLIENTE_POR_MINUTO` (120 por omisión) |
| Sitio | `DOMINIOS_INDEXABLES`, `SITIO_NOMBRE`, `SITIO_DESCRIPCION`, `SITIO_ENTIDAD`, `SITIO_CORREO`, `SITIO_TELEFONO`, `SITIO_DIRECCION` |
| Plantillas | `PLANTILLAS_DESCARGAS_GLOBAL`, `PLANTILLAS_DESCARGAS_POR_IP` |
| Asistente | `ASISTENTE_APAGADO` (corte de emergencia: el chat responde 503) |
| Alertas | `ALERTAS_CORREO`, `ALERTAS_VENTANA_MINUTOS`; correo por Resend (`MAIL_*` del entorno) |
| Estudio | `ESTUDIO_AVISO_CORREO` |
| Exportaciones | `EXPORT_DOWNLOAD_HOSTS` (host exacto del bucket de R2; **obligatoria**: sin ella la aplicación no arranca en producción, porque ninguna exportación se entregaría) |

Las de la API pública, el área de cliente, el sitio y las plantillas llegaron en
noviembre (PR #22 y #33). Si la API se publica detrás de un túnel, la IP real
del visitante solo se ve si `TRUSTED_PROXIES` incluye al túnel
(`config/api-publica.php`); sin eso el límite por conexión cuenta a todos como uno.

### Interruptores de funciones

Además de las variables, hay funciones que nacen apagadas y se encienden desde la
base de datos, sin redesplegar (`config/features.php`):

```bash
docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml exec app php artisan feature <nombre> encendida
docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml exec app php artisan feature <nombre> apagada
docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml exec app php artisan feature <nombre> por-defecto
```

| Función | Qué abre | Qué más exige |
|---|---|---|
| `asistente-ia` | `/asistente` y `POST /api/v1/publico/chat` | n8n configurado, anonimizador sano y la revisión legal pendiente |
| `marca` | Pantalla «Marca» de `/app` | Workflow `interno/marca` en n8n y la credencial R2 de marca |
| `logo-generation` | Generar logos con IA | Proveedor configurado, tope mayor que cero y el punto de control del logo |
| `maquetas` | Maquetas desde una imagen | Aviso `mockup_notice` aprobado, proveedor y tope |
| `plantillas` | Plantillas web por rubro (según `config/features.php`; al 2026-11-30 no hay rutas de plantillas en `routes/`) | Que César importe, revise y publique |
| `plantillas-descargas` | Descarga pública de packs | Revisión de licencias de los packs |

Cuáles están encendidas en producción: sin verificar.

### Textos legales: el candado L19

- El registro público, el alta y los pedidos nuevos del Estudio responden **503
  «próximamente»** mientras alguna versión vigente de `legal_documents` no tenga la
  aprobación del abogado. Es un candado de **datos**: no hay variable que lo abra.
- Los textos cargados hoy son los **borradores** de `diseno-06-datos`
  (`legal:cargar-borradores`, sin aprobar). En producción su texto **no se publica**:
  `/legal/terminos` dice «en revisión legal».
- Para abrir: en el panel → Legal → Textos legales, **publicar la versión revisada
  por el abogado** (versión nueva, `v2`, …) y «Marcar aprobación del abogado» con una
  nota (quién y por qué medio). Queda en `portal_audit`. Una versión aprobada no se
  edita ni se des-aprueba; un cambio es otra versión (la anterior sigue en
  `/legal/terminos/v1`).
- `legal:verificar` alerta cada mañana mientras falte una aprobación.
- Publicar una versión nueva SIN aprobar cierra el registro en el acto. Para
  cambiar un texto sin cortar el servicio: publicarla con «Vigente desde» en el
  futuro, marcar la aprobación y dejar que entre en vigor sola.
- `consents` conserva `ip_hash` y `user_agent` como prueba del consentimiento
  incluso tras un ARCOP de la cuenta: tiene que constar en la política de
  privacidad.

### Migraciones del portal (aplicar a mano, en este orden)

Al 2026-10-06 ninguna migración del portal estaba aplicada en producción (el
encabezado «las anteriores ya están en producción» que escribe la herramienta no
vale para el primer despliegue). Si eso cambió después: sin verificar. En la isla las aplica el workflow «Migrar» (`migrate --force`
corre las migraciones PHP, triggers incluidos); estos archivos son el SQL que se revisa
antes, en este orden (y el esquema base del scaffold antes): `docs/migraciones/2026-10-03.sql`,
`2026-10-04.sql`, `2026-10-06-r5.sql`, `2026-10-07-asistente.sql`, `2026-10-07-maquetas.sql`,
`2026-10-19-site-templates.sql`, `2026-11-16-site-contents.sql`, `2026-11-16-faqs.sql`,
`2026-11-16-contact-messages.sql` y `2026-11-17-contact-messages-email-index.sql`
(lista verificada 2026-11-30 contra `docs/migraciones/`).
El de R5 crea `legal_documents`,
`portal_metrics_daily`, vincula `consents` con `legal_documents` y `prospects`, y
agrega **triggers** que rechazan UPDATE/DELETE en `consents` y `portal_audit`, y
UPDATE/DELETE en `legal_documents` (solo se permite marcar la aprobación; una vez
aprobada, ni la fecha, ni la nota, ni quién la dio cambian). Los triggers con
`BEGIN…END` vienen entre `DELIMITER $$` y `DELIMITER ;`: aplicar el archivo con el
cliente `mariadb` (no con un cliente que ignore `DELIMITER`). Un test
(`RevisionFinalR5RondaDosTest`) falla si alguna migración del portal no consta en
un SQL de `docs/migraciones/`.
Con el binlog activo, crear triggers exige el privilegio `TRIGGER` y, si el
usuario no es `SUPER`, `log_bin_trust_function_creators=1` mientras se aplica.
Después: `php artisan legal:cargar-borradores`.

### Observabilidad

- `GET /internal/health` solo desde WireGuard (fuera, 404): base, Redis, registro,
  n8n, R2 y cola. 200 = sano, 503 = algo falla; la respuesta no trae hosts ni
  errores. Es lo que vigila Uptime Kuma.
- Planificador (`schedule:work` en el servicio `scheduler`; leído de
  `routes/console.php` el 2026-11-30): cada minuto `salud:vigilar` y el sync de
  cobros del Estudio; cada 5 minutos `logos:liberar-colgadas`; cada 10 minutos
  `uploads:reescanear`; cada hora `drafts:purgar`, `commands:purgar-colgados` y
  `maquetas:purgar`; a diario `metrics:recolectar` (00:10), `prospectos:purgar`
  (03:15), la purga de consultas del asistente (03:20), `contacto:purgar` (03:25),
  `uploads:purgar` (03:45), `audit:verificar` (04:30) y `legal:verificar` (08:45);
  cada semana `queue:prune-failed` y `activitylog:clean`. Los respaldos de
  `spatie/laravel-backup` (01:00, 01:30 y 08:30) se apagan solos dentro de una isla.
- Logs en JSON con `request_id`, con correos/RUT/teléfonos enmascarados (también
  en el mensaje de las excepciones). Errores: log + alerta por correo (en
  producción, una por clase de error y ventana; las alertas salen síncronas, no
  por la cola). El SDK de reporte solo se engancha a un DSN **propio** de Hefesto
  (nunca el de otra entidad ni sentry.io) y sale sin PII.
- `audit:verificar` imprime el último id y hash de `portal_audit`: copiarlo fuera
  del servidor (informe o respaldo cifrado) para poder detectar una reescritura
  completa de la cadena.

### Si el registro cae

El portal no se cae con él: un cortacircuitos de 30 s deja «Mi sistema», el
progreso y la marca en **solo lectura** sin reintentar contra Postgres; si sigue
caído 2 minutos llega la alerta `registro.caido`. No hay que reiniciar nada: la
primera lectura sana cierra el circuito. Revisar la red interna/WireGuard hacia
el registro y la contraseña de `portal_reader`.

### Rotar el secreto HMAC de n8n

Firma v1 (cabecera `X-Hefesto-Firma: v1`, HMAC sobre método, ruta, clave de
idempotencia, timestamp y cuerpo). Rotación: (1) el secreto viejo a
`N8N_INTERNAL_HMAC_SECRET_PREVIOUS` y el nuevo a `N8N_INTERNAL_HMAC_SECRET`;
desplegar. (2) Actualizar la credencial `internal-webhook-hmac` en n8n. (3) Vaciar
`..._PREVIOUS` y desplegar. Tres 401 de firma en 10 minutos disparan
`n8n.rechazos_repetidos`. **Coordinación:** zz-hmac de hefesto-bundle debe aceptar
v1 antes de desplegar este portal; `hmac_v1_obligatoria` se enciende recién
cuando el portal en producción ya firme v1.

### Respuestas de n8n: membresías y corte a respuesta firmada

La respuesta de a0 decide qué tenant queda a nombre de una cuenta. El portal la
entrega solo si ningún otro usuario tiene ese tenant y el registro lo tiene
recién creado (`pending`/`provisioning`) con el subdominio del borrador; si no,
alerta `alta.tenant_no_entregado`. Además, cada respuesta puede venir firmada
(`X-Hefesto-Respuesta: v1`, `X-Hefesto-Firma-Respuesta: sha256=HMAC(secreto,
"hefesto-respuesta-v1\n<status>\n<ruta>\n<X-Idempotency-Key>\n<X-Hefesto-Timestamp de la petición>\n<cuerpo crudo>")`;
es el contrato de `zz-firmar-respuesta` en hefesto-bundle, mismo secreto de
`zz-hmac` con el prefijo `hefesto-respuesta-v1` como separación de dominio, de modo
que una firma de petición nunca vale como firma de respuesta):

Desde la decisión 6f (2026-10-10) la firma es **obligatoria en producción**: el
bundle firma todas las rutas de `acciones`. Sin la variable,
`N8N_RESPUESTA_FIRMADA_OBLIGATORIA` vale `true` con `APP_ENV=production` y `false`
fuera (desarrollo y pruebas, contra un n8n sin `zz-firmar-respuesta`), y
`ArranqueDeProduccion` **no arranca** en producción si alguien la deja en `false`.
Encendida, una respuesta sin firma no crea membresías ni marca comandos aceptados
(alerta `n8n.respuesta_sin_firma`); una firma presente e inválida se rechaza
siempre. Si el `.env` de producción salió de una plantilla con
`N8N_RESPUESTA_FIRMADA_OBLIGATORIA=false`, hay que borrar esa línea o ponerla en
`true` antes de desplegar.

`N8N_INTERNAL_URL` va por https en producción; http solo con
`N8N_RED_INTERNA=true` y hacia la IP exacta de br-islas (ver «Lo que el portal necesita de
otras islas»).

### Vista previa de maquetas: el origen aislado

La página de una maqueta contiene texto derivado de una imagen de un desconocido, así que
se sirve desde otro origen (`MAQUETAS_HOST`), sin sesión y con CSP cerrada. Tres reglas de
despliegue, porque de ellas depende el aislamiento:

1. **Dominio.** Lo recomendado es un **dominio registrable aparte** (p. ej.
   `hefesto-vista.cl`, no `maquetas.hefesto.pro`): con otro dominio no hay «mismo sitio»
   (*same-site*) y el cookie tossing no existe. Con un subdominio del dominio del portal
   funciona, pero entonces es obligatorio lo siguiente.
2. **Cookie de sesión `__Host-`.** Con `MAQUETAS_HOST` en producción la aplicación **no
   arranca** si la cookie de sesión no empieza con `__Host-`: poner
   `SESSION_COOKIE=__Host-hefesto_portal_session` junto con `SESSION_SECURE_COOKIE=true`,
   `SESSION_PATH=/` y **sin** `SESSION_DOMAIN`. Así el navegador rechaza una cookie de sesión
   plantada desde un subdominio hermano (`Domain=.hefesto.pro`), que de otro modo permitiría
   fijar la sesión de un usuario. (`XSRF-TOKEN` no se puede renombrar; plantarlo solo da un
   419 al usuario, porque su valor se compara con el token cifrado de la sesión.) Cambiar el
   nombre cierra las sesiones abiertas una vez.
3. **Caddy del host de maquetas: solo `/v/*`.** El vhost de maquetas debe hacer proxy
   **únicamente** de `/v/*` a la aplicación y responder 404 a todo lo demás. **Nunca** servir
   `public/` ahí (`file_server` o `root`): `public/` trae el build del portal y archivos
   estáticos que no deben vivir en ese origen. La aplicación ya responde 404 a todo lo que no sea
   `/v/…` en ese host; el vhost es la segunda barrera.

El rol `islas` sólo escribe en vps-ingress el bloque del dominio de la isla
(`ISLA_DOMINIO`): este bloque de maquetas va a mano en el Caddyfile del borde, fuera de
`# BEGIN islas … # END islas`, apuntando al mismo puerto de la isla.

```caddyfile
maquetas.<zona> {
	@vista path /v/*
	handle @vista {
		reverse_proxy 172.31.251.1:<ISLA_PUERTO>
	}
	handle {
		respond 404
	}
}
```

La página sale solo si el navegador la pide desde un `<iframe>` (`Sec-Fetch-Dest: iframe`):
una URL firmada abierta en la barra de direcciones da 403. Navegadores sin esa cabecera
(Safari anterior a 16.4) no ven la vista previa.

### E2E

`e2e/bin/levantar-e2e` + `BASE_URL=http://localhost:8240 npx playwright test
--project=portal` (desde `e2e/`). Stub de n8n, Flow interceptado, nada sale a
internet. Usa la base `sistema_test`: no correrlo a la vez que `make test`.
