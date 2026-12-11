# inventario-graneros — plan del primer despliegue a producción

Fecha: 2026-12-01. Estado: **solo plan; no se ejecutó nada** (sin SSH al VPS, sin variables ni secretos creados en
GitHub, sin push/merge/PR, sin leer `.env` ni valores de secretos).

Fuente del repo: worktree `~/ai-worktrees/inv-verif-ola3`, detached en `origin/develop` `a8f70a1`. Las citas
`archivo:línea` sin otro prefijo son de ese worktree.

## 0. Conclusión corta

**El repo no se puede desplegar tal como está en `develop`.** Los archivos de despliegue son los del scaffold sin
adaptar a la isla municipal: el job de instalación no entra a ghcr, no materializa secretos, el `worker` de
producción arranca con el entrypoint de desarrollo, el servicio `ocr` no tiene imagen y el primer `env:provision`
cargaría el mapeo recinto→dirección que César decidió dejar para después. Hay una **Fase 0 de arreglos en el repo**
(rama → PR a `develop`, flujo normal con plan sellado) antes de tocar el servidor. Detalle en la sección 5.

Sistema de referencia elegido: **dispositivos-graneros** (`origin/main` `b78d918`). Es el más parecido: mismo linaje
de scaffold, mismo `desplegar.yml` con runner `[self-hosted, despliegue]`, mismo `README-despliegue.md`, isla rootless
propia, secretos por `secretos-graneros`. rrhh usa `cd.yml` con runner `[self-hosted, municipal]` y discapacidad un
`ci-cd.yml` único con secretos de Actions (patrón viejo).

Comparación de lo que hay hoy en GitHub (consultado el 1-dic con la cuenta `muni-graneros`):

| | inventario-graneros | dispositivos-graneros (referencia) |
|---|---|---|
| Rama por defecto | `develop` | — |
| `main` | `b84da62` (commit inicial del scaffold); `develop` va 189 commits adelante | en producción |
| Variables | solo `RUNNER_CI=xeon` | `RUNNER_CI`, `RUTA_DESPLIEGUE=/srv/app-dispositivos/repo`, `URL_SALUD=http://127.0.0.1:8090/up`, `RUTA_SECRETOS=/srv/app-dispositivos/secretos-graneros`, `APLICAR_MIGRACIONES=false` |
| Secretos (nombres) | `COMPOSER_GH_TOKEN` | `COMPOSER_GH_TOKEN` |
| Environments | ninguno | `produccion` (sin reglas de protección) |
| Runners del repo | solo `xeon-ci-*` (CI) | runner de la isla con etiqueta `despliegue` |
| Deploy keys | ninguna | las de la isla |
| Runs de «Despliegue» | ninguno | — |
| CI en `a8f70a1` | `success` (push a develop, 30-nov 12:45Z) | — |
| DNS `inventario.municipalidadgraneros.cl` | no resuelve (ni interno ni en 1.1.1.1) | interno `10.8.0.1`, público Cloudflare |

---

## 1. Prerrequisitos (se verifican ANTES de tocar el servidor)

Convención para los comandos: `export GH_TOKEN="$(gh auth token --user muni-graneros)"` y
`R=muni-graneros/inventario-graneros`. Nunca `gh auth switch`. Los comandos «en el VPS» son de solo lectura y se
entra por Tailscale (`ssh graneros` se cuelga por MTU):
`ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_srv_graneros root@100.70.63.120`.

### 1.1 GitHub

| # | Qué | Comando | Estado hoy |
|---|---|---|---|
| G1 | Fase 0 (sección 5) fusionada en `develop` y CI verde en la punta | `gh api "repos/$R/actions/workflows/ci.yml/runs?branch=develop&per_page=1" --jq '.workflow_runs[0] \| "\(.head_sha[0:8]) \(.conclusion)"'` | pendiente |
| G2 | Qué PR abiertas entran al release (#1, #5, #6, #10 siguen abiertas contra `develop`) | `gh pr list -R $R --state open --json number,title,baseRefName` | decidir |
| G3 | `develop` congelado: ninguna otra sesión fusionando durante el release | `sesion estado ~/Dev/muni/inventario-graneros`; `gh pr list -R $R --base develop --state open` | verificar |
| G4 | `COMPOSER_GH_TOKEN` existe y sirve (lo usa el build, `desplegar.yml:121-122`) | `gh secret list -R $R` (solo nombres); que sirve lo prueba el CI verde | existe (29-nov) |
| G5 | `RUNNER_CI=xeon` y el Xeon atiende este repo | `gh variable list -R $R`; `systemctl --user show-environment \| grep CI_REPOS` (vacío = sin acotar) | `xeon`; `CI_REPOS` sin definir |
| G6 | `RUTA_DESPLIEGUE` **sin definir** hasta que el runner esté en línea (si no, el job queda en cola hasta 24 h y bloquea el grupo, `desplegar.yml:187-193`) | `gh variable list -R $R` | sin definir (correcto) |
| G7 | La imagen base existe con ese digest (`Dockerfile:175`, `muni-php-runtime:1.13.6-php8.5-2026.11@sha256:c6719b…`) | lo prueba el job «Trivy» del CI si construye la imagen; directo: `docker buildx imagetools inspect ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11` con login a ghcr | no verificado: el token de `gh` no tiene `read:packages` |
| G8 | El paquete `ghcr.io/muni-graneros/inventario-graneros` aún no existe; al crearse hereda visibilidad privada | tras el primer build: Packages del repo, o `gh api users/muni-graneros/packages/container/inventario-graneros` con un token `read:packages` | no verificable hoy |
| G9 | Qué archivo de workflow rige: bajo `workflow_run` GitHub usa el de la **rama por defecto = `develop`**, no el de `main` | `gh api repos/$R --jq .default_branch` | `develop` (el comentario de `desplegar.yml:14-16` y `README-despliegue.md:77-78` dicen `main`: están mal) |

### 1.2 VPS (solo lectura; todo «verificar en el VPS»)

| # | Qué | Comando |
|---|---|---|
| V1 | Usuarios de isla existentes, uid libre y home (`/srv/app-<x>`) | `getent passwd \| awk -F: '$1 ~ /^app-/ {print $1, $3, $6}'` |
| V2 | Puerto de loopback libre. El compose publica `127.0.0.1:8000` (`docker-compose.prod.yml:28-29`); ocupados conocidos: 8010, 8020, 8030, 8040, 8050, 8060, 8090, 8100 | `ss -ltn \| awk '{print $4}' \| grep -E ':(8000\|81[0-9]0)$'` |
| V3 | Memoria y disco: los límites del compose suman ~3,7 GB (app 1g, db 1g, worker 512m, reverb 512m, ocr 400m, redis 256m) | `free -h; df -h /srv /home` |
| V4 | `delegate.conf` de systemd presente (sin él `cpus:` del compose falla) | `cat /etc/systemd/system/user@.service.d/delegate.conf` |
| V5 | Caddy sano y con `Restart=always` | `systemctl is-active caddy; systemctl cat caddy \| grep -n Restart` |
| V6 | No hay `dnf` ni reinicio en curso (cPanel mata Caddy en cada `dnf`) | `systemctl list-units --type=service --state=running \| grep -i dnf; uptime` |
| V7 | Cómo clonan las otras islas (llave de despliegue por repo, alias SSH) — solo nombres de host | `sudo -iu app-dispositivos grep -n '^Host\|IdentityFile' .ssh/config` |
| V8 | Versiones que el runner va a usar | `docker --version; docker compose version; git --version; sops --version; age --version` |

### 1.3 DNS y Caddy

| # | Qué | Comando |
|---|---|---|
| D1 | Nombre definitivo (propuesta: `inventario.municipalidadgraneros.cl`) — decisión de César | — |
| D2 | Hoy no resuelve en ningún lado | `dig +short inventario.municipalidadgraneros.cl; dig +short @1.1.1.1 inventario.municipalidadgraneros.cl` (ambos vacíos el 1-dic) |
| D3 | Cómo resuelven los equipos con VPN un sistema ya publicado (referencia: `dispositivos` → `10.8.0.1`) y dónde se edita ese DNS interno | verificar en el VPS: `grep -rn "dispositivos" /etc/dnsmasq.d /etc/hosts /etc/unbound 2>/dev/null` |
| D4 | Bloques actuales de Caddy, para copiar el patrón y ver cuáles filtran por red | verificar en el VPS: `grep -n "^[a-z].* {$\|remote_ip\|reverse_proxy" /etc/caddy/Caddyfile` |
| D5 | El Caddyfile valida antes de tocarlo | verificar en el VPS: `caddy validate --config /etc/caddy/Caddyfile` |

### 1.4 Base de datos

| # | Qué | Comando | Estado |
|---|---|---|---|
| B1 | La base es un contenedor MariaDB propio de la isla, no un servidor compartido: no hay base ni usuario que crear a mano en otro motor | `docker-compose.yml:162-199`, `docker-compose.prod.yml:98-103` | verificado en el repo |
| B2 | Base y usuario se llaman `sistema` (fijos en el compose base y **no** sobreescritos en prod) | `docker compose ... config` con valores ficticios: `MARIADB_DATABASE=sistema`, `MARIADB_USER=sistema`, y `DB_DATABASE=sistema` en app/worker/reverb | verificado (render local con `--env-file /dev/null`) |
| B3 | Las migraciones corren sobre base vacía sin datos previos | `php artisan migrate --pretend` en local contra una base vacía; ninguna migración inserta datos de estructura | revisadas `2026_11_26_000001…000011` |
| B4 | Volúmenes con nombre fijo que no existan ya en la isla | verificar en el VPS (como la isla): `docker volume ls \| grep inventario` |

### 1.5 Runner

| # | Qué | Comando |
|---|---|---|
| R1 | No hay runner con etiqueta `despliegue` en el repo (correcto antes de empezar) | `gh api repos/$R/actions/runners --jq '.runners[] \| "\(.name) \(.status) \([.labels[].name]\|join(","))"'` (hoy: solo `xeon-ci-2-…`) |
| R2 | El runner será de **repositorio** (muni-graneros es cuenta de usuario, no organización): ningún otro repo puede pedirlo | — |
| R3 | Las otras islas tienen la unidad con `DOCKER_HOST` | verificar en el VPS: `grep -c Environment=DOCKER_HOST /srv/*/.config/systemd/user/runner.service` |

### 1.6 Secretos

| # | Qué | Comando |
|---|---|---|
| S1 | Clon **fresco** de `secretos-graneros`: la copia local `~/Dev/muni/secretos-graneros` está en `daad4a8` (2-oct) y el remoto ya tiene `rrhh/` y `ferias/` | `gh api repos/muni-graneros/secretos-graneros --jq .pushed_at` (30-nov) |
| S2 | No existe todavía `inventario/` en el remoto | `gh api repos/muni-graneros/secretos-graneros/contents --jq '.[].name'` (hoy: atencion, dispositivos, ferias, inclusion, rrhh, seguridad, web-graneros) |
| S3 | La llave age de César descifra hoy (la clave se rotó una vez) | en el clon: `sops -d dispositivos/produccion.enc.env >/dev/null && echo DECRYPT_OK` (no imprime valores) |
| S4 | La isla nueva tiene su propia llave age y su pública está en `.sops.yaml` | paso 2.2 |
| S5 | Correo saliente: qué `MAIL_*` usa el ecosistema (plantilla única de `laravel-muni-shared`); los valores salen del sistema de referencia | nombres: `sops -d dispositivos/produccion.enc.env \| cut -d= -f1 \| grep '^MAIL_\|^MUNI_CORREO'` |

---

## 2. Pasos en orden

Cada paso que escribe en el VPS, en GitHub o en `secretos-graneros` lo ejecuta César o lo autoriza él en la sesión
que ejecute este plan. Nada de esto se hizo.

### 2.0 Fase 0 — arreglos en el repo (bloqueante)

Rama desde `origin/develop`, plan sellado, PR a `develop` con verde estricto. Contenido mínimo: H1–H9 de la
sección 5. Como `workflow_run` usa el `desplegar.yml` de la rama por defecto (`develop`), el arreglo rige en cuanto
entra a `develop`; el release lo lleva además a `main`, de donde lo lee el disparo manual.

### 2.1 Preparar la isla en el VPS

Convención de las islas (referencia: `README-despliegue.md` de dispositivos, líneas 72-146 y 177-194): un usuario
`app-<x>` sin privilegios, Docker **rootless**, home en `/srv/app-<x>`, runner como unidad de usuario. El README de
inventario propone `useradd runner` + grupo `docker` + `svc.sh` de sistema (`README-despliegue.md:36-52`): **no
seguirlo**, es el patrón que rompió la isla de inclusión.

Como `root`:

```bash
# uid: el siguiente libre según V1. Home en /srv, como las demás islas.
useradd -m -d /srv/app-inventario -s /bin/bash -u <UID_LIBRE> app-inventario
loginctl enable-linger app-inventario
# subuid/subgid para rootless (comprobar que useradd los dejó)
grep app-inventario /etc/subuid /etc/subgid
```

Como la isla (`sudo -iu app-inventario`):

```bash
dockerd-rootless-setuptool.sh install
systemctl --user enable --now docker.service
docker info --format '{{.SecurityOptions}}'      # debe incluir rootless
```

Ruta, red y volúmenes:

- Ruta del checkout: `/srv/app-inventario/repo`. Clon de secretos: `/srv/app-inventario/secretos-graneros`.
- Dos llaves de despliegue de **solo lectura** (una por repo; GitHub no deja reutilizar la misma): una en
  `inventario-graneros` y otra en `secretos-graneros`, con alias en `~/.ssh/config` igual que las otras islas (V7).
  Las crea César en Settings → Deploy keys.
- `git clone <alias>:muni-graneros/inventario-graneros.git /srv/app-inventario/repo` y
  `git clone <alias>:muni-graneros/secretos-graneros.git /srv/app-inventario/secretos-graneros`. El checkout del
  repo queda en `main` **después** del release; antes de eso `main` es el scaffold inicial (`b84da62`).
- Redes: las crea Compose (`inventario-graneros_network` e `inventario-graneros_interna`, esta última
  `internal: true`; `docker-compose.yml:286-294`). No hay red compartida con otras islas.
- Volúmenes con nombre fijo: `mariadb_inventario-graneros_data` (`docker-compose.yml:296-298`) e
  `inventario-graneros_storage` (`docker-compose.prod.yml:122-124`). Ahí viven la base, las fotos de activos, los
  documentos generados y la evidencia ARCOP: entran al respaldo de la isla (age → R2, como las demás).
- Puerto de loopback: el que confirme V2. Si no es 8000, se cambia `docker-compose.prod.yml:29` en la Fase 0.

### 2.2 Secretos: `.env` y `.env.host` desde `secretos-graneros`

Convención de la referencia: **el `.env` del servidor no se edita a mano**; la fuente de verdad es
`secretos-graneros/<sistema>/produccion.enc.env` (SOPS + age) y `bin/materializar.sh <sistema> <dir>` escribe
`.env`, `.env.host` y `secretos-runtime/` (`materializar.sh:48-49`). Inventario necesita **los dos archivos**: el
workflow exige `.env.host` y lo pasa a `--env-file` (`desplegar.yml:227,239`), pero el compose monta `./.env`
dentro de los contenedores (`docker-compose.prod.yml:31,53,88`).

Nombre del sistema en secretos: `inventario`.

**Nombres de las variables** (sin valores). Origen: `.env.example` y los dos compose.

- Las exige Compose para interpolar (sin ellas no corre ni `ps`): `APP_URL` (`docker-compose.prod.yml:40,95`),
  `DB_PASSWORD` (`:41,62,96,102`), `DB_ROOT_PASSWORD` (`:103`; **no está en `.env.example`**, la agrega
  `nuevo-proyecto.sh:53`), `REDIS_PASSWORD` (`docker-compose.yml:49,98,150`), `REDIS_ACL_FILE`
  (`docker-compose.yml:339`), `OCR_TOKEN` (opcional, `docker-compose.yml:275`). `APP_IMAGE` no va en el archivo: la
  exporta el workflow (`desplegar.yml:249`).
- Las exige el arranque en producción (`app/Support/Seguridad/ArranqueDeProduccion.php:73-172`,
  `README-despliegue.md:105-118`): `APP_ENV`, `APP_DEBUG`, `APP_KEY`, `APP_URL`, `MFA_ENABLED`, `MFA_SHOW_CODE`,
  `TRUSTED_PROXIES`, `SESSION_SECURE_COOKIE`, `SESSION_PATH`, `SESSION_DOMAIN`, `DB_PASSWORD`, `REDIS_PASSWORD`,
  `PRIVACIDAD_DISCO_EVIDENCIA`.
- Generables (los crea `nuevo-proyecto.sh:38-49`): `APP_KEY`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`,
  `BACKUP_ARCHIVE_PASSWORD`, `REVERB_APP_SECRET`, `OCR_TOKEN`, `PERSONAS_API_TOKEN`, `SERVICIOS_API_TOKEN` (estos
  dos no se usan con `PERSONA_RESOLVER=local`).
- Quedan `PENDIENTE` y hay que cargarlas: `REVERB_APP_KEY` (cae en la regla `*_KEY`, `nuevo-proyecto.sh:49`; es
  generable, no externa), `MAIL_PASSWORD`, `AWS_SECRET_ACCESS_KEY` (solo si se usa S3; si no, vaciarla).
- Se copian del ejemplo con valor de desarrollo y **hay que corregirlas**: `APP_NAME`, `APP_URL`, `LOG_LEVEL`,
  `OCTANE_HTTPS`, `SESSION_SECURE_COOKIE`, `TRUSTED_PROXIES`, `REDIS_ACL_FILE` (ruta absoluta en la isla),
  `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_SCHEME`, `MAIL_EHLO_DOMAIN`, `MAIL_FROM_ADDRESS`,
  `MAIL_FROM_NAME`, `BACKUP_NOTIFICATION_EMAIL`, `REVERB_APP_ID`, `SEGURIDAD_FILTRACIONES` (comentada en el
  ejemplo; `nuevo-proyecto.sh:33` salta los comentarios), `MUNI_CORREO_SISTEMA`, `MUNI_CORREO_UNIDAD` (ídem).
- Se dejan como vienen: `APP_TIMEZONE`, `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE`,
  `DOMINIOS_INDEXABLES` (vacía = `noindex` en todo), `GEOCODER_*` (vacías = no sale nada a terceros), `ASSET_URL`,
  `OCTANE_SERVER`, `LOG_CHANNEL`, `LOG_DEPRECATIONS_CHANNEL`, `DB_CONNECTION`, `DB_HOST`, `DB_PORT`,
  `DB_DATABASE`, `DB_USERNAME` (deben seguir en `sistema` mientras no se arregle H6), `SESSION_SAME_SITE`,
  `SESSION_DRIVER`, `SESSION_LIFETIME`, `SESSION_ENCRYPT`, `SESSION_HTTP_ONLY`, `CACHE_STORE`,
  `QUEUE_CONNECTION`, `REDIS_HOST`, `REDIS_PORT`, `FILESYSTEM_DISK`, `AWS_ACCESS_KEY_ID`, `AWS_DEFAULT_REGION`,
  `AWS_BUCKET`, `AWS_URL`, `AWS_ENDPOINT`, `AWS_USE_PATH_STYLE_ENDPOINT`, `MFA_TOPE_DIARIO`,
  `MFA_FALLOS_POR_CODIGO`, `BACKUP_DISKS`, `SEGURIDAD_*` (límites), `PERSONA_RESOLVER`, `PERSONAS_API_URL`,
  `PERSONA_RESOLVER_SISTEMA`, `BROADCAST_CONNECTION`, `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`,
  `VITE_REVERB_*`, `OCR_URL`, `PRIVACIDAD_DISCO_EVIDENCIA`.
- Usadas por `config/` y sin línea propia en `.env.example` (solo nombradas en un comentario,
  `.env.example:108-117`): `SESSION_CONNECTION`, `SESSION_EXPIRE_ON_CLOSE`, `SESSION_PARTITIONED_COOKIE`,
  `SESSION_STORE`, `SESSION_TABLE`. No hace falta definirlas.

**Comandos para César** (sin valores; los valores los escribe él y nunca pasan por el chat ni por la línea de
comandos):

```bash
# (a) En la isla, UNA vez: la llave age de esta isla. Solo sale la pública.
sudo -iu app-inventario
mkdir -p ~/.config/sops/age && chmod 700 ~/.config/sops/age
(umask 077; age-keygen -o ~/.config/sops/age/keys.txt)
grep '^# public key:' ~/.config/sops/age/keys.txt

# (b) En el Xeon, clon fresco y rama propia (el CLAUDE.md de secretos-graneros prohíbe commitear en main/develop).
git clone git@github-graneros:muni-graneros/secretos-graneros.git ~/ai-worktrees/secretos-inventario
cd ~/ai-worktrees/secretos-inventario && git switch -c feature/cesar-inventario-produccion origin/develop

# (c) Regla de acceso: en .sops.yaml, ANTES de la regla comodín final, una entrada
#       path_regex: ^inventario/.*\.enc\.env$   con la pública de César y la de la isla (paso a).
#     Sin esto, el archivo cae en la regla «solo César» y la isla no puede descifrar.
${EDITOR:-nano} .sops.yaml

# (d) Generar el archivo cifrado desde el .env.example del commit que se va a publicar.
bin/nuevo-proyecto.sh inventario ~/ai-worktrees/inv-verif-ola3

# (e) Completar y corregir (abre el editor con el contenido descifrado; al guardar vuelve a cifrar).
sops edit inventario/produccion.enc.env

# (e') Alternativa por variable, sin editor y sin que el valor quede en `ps` ni en el historial (sops 3.13.3):
read -rs V && printf '%s' "$V" | jq -Rs . | sops set --value-stdin inventario/produccion.enc.env '["MAIL_PASSWORD"]'; unset V

# (f) Control sin revelar nada: qué nombres hay y cuáles siguen PENDIENTE (solo nombres).
sops -d inventario/produccion.enc.env | cut -d= -f1 | sort
sops -d inventario/produccion.enc.env | grep PENDIENTE | cut -d= -f1

# (g) Publicar por el flujo del repo de secretos: PR a develop y de ahí a main
#     (materializar hace reset --hard a origin/HEAD = main).
git add .sops.yaml inventario/produccion.enc.env && git commit -m "feat(inventario): secretos de producción"
git push -u origin feature/cesar-inventario-produccion
```

En la isla, tras clonar los dos repos:

```bash
cd /srv/app-inventario/repo
/srv/app-inventario/secretos-graneros/bin/materializar.sh inventario "$(pwd)"   # escribe .env, .env.host (600)
ls -l .env .env.host                                                            # sin abrirlos
```

**ACL de Redis.** `REDIS_ACL_FILE` debe apuntar a un archivo real en la isla, con dueño uid 999 y modo 0640
(`README-despliegue.md:120-129`, `docs/redis-acl.md`). En la referencia lo genera el workflow en cada despliegue a
partir de `REDIS_PASSWORD` (paso «Generar el ACL de Redis»); inventario no tiene ese paso (H3). Para el primer
arranque, a mano y como la isla, con la receta de `docs/redis-acl.md`; destino propuesto
`/srv/app-inventario/repo/.secretos/redis.acl`.

### 2.3 Base de datos y usuario

No hay nada que crear fuera del compose. El contenedor `inventario-graneros-app-mariadb` crea la base `sistema` y el
usuario `sistema` en su primer arranque, con `DB_PASSWORD` y `DB_ROOT_PASSWORD` del `.env.host`
(`docker-compose.yml:169-173`, `docker-compose.prod.yml:101-103`). La base no publica puerto en producción
(`docker-compose.prod.yml:100`).

Dos cosas a corregir en la Fase 0 antes del primer arranque, porque MariaDB solo las aplica con el volumen vacío:

- el compose de producción hereda el montaje de `docker/mariadb-init` (`docker-compose.yml:197`), que crea
  `sistema_test`, `sistema_cobertura_test` y `sistema_mutacion_test` con permisos para `sistema`
  (`docker/mariadb-init/01-bd-de-pruebas.sql`): bases de pruebas dentro de producción (H7);
- el servicio `db` no tiene healthcheck (lo agrega la PR #10, abierta): `up -d --wait db redis`
  (`desplegar.yml:360`) no espera a que MariaDB acepte conexiones.

Comprobación tras el primer arranque (como la isla, sin imprimir claves):
`docker exec inventario-graneros-app-mariadb sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" -e "SHOW DATABASES; SELECT user,host FROM mysql.user;"'`.

### 2.4 Entrada en Caddy y DNS

Caddy nativo del VPS es el único en 80/443. Bloque propuesto, **solo VPN** en el primer despliegue (ver sección 3);
el rango es el que usaba la referencia antes de abrirse (`remote_ip 10.8.0.0/24`), a confirmar con D4:

```caddy
inventario.municipalidadgraneros.cl {
    encode zstd gzip

    @fuera_de_vpn not remote_ip 10.8.0.0/24
    respond @fuera_de_vpn 403

    reverse_proxy 127.0.0.1:<PUERTO> {
        header_up X-Forwarded-For {client_ip}
    }

    log {
        output file /var/log/caddy/inventario.log {
            roll_size 20mb
            roll_keep 10
        }
    }
}
```

- El WebSocket de Reverb no necesita bloque propio: el navegador entra por el mismo origen (`/app/*`) y el Caddy
  interno de FrankenPHP lo manda a `reverb:8080` (`docker/caddy/estaticos.caddyfile:76-77`).
- Sin `header_down Set-Cookie`: la cookie `Secure` la pone la aplicación (`SESSION_SECURE_COOKIE=true`).
- Orden: copia de respaldo del Caddyfile con fecha → agregar el bloque → `caddy validate --config
  /etc/caddy/Caddyfile` → `systemctl reload caddy` → `systemctl is-active caddy`.
- DNS: registro **solo en el DNS interno de la VPN** apuntando al VPS (como `dispositivos` → `10.8.0.1`). **No** se
  crea registro en Cloudflare en este despliegue. El certificado: verificar en el VPS cómo lo obtienen los bloques
  que solo son internos (D4); sin registro público, el desafío HTTP de ACME no sirve y hace falta DNS-01 o el
  certificado de origen que ya use el VPS.
- `TRUSTED_PROXIES`: solo la dirección desde la que Caddy llega al contenedor (con rootless suele ser un rango
  privado). Verificar en el VPS tras el primer arranque: `docker logs inventario-graneros-app-frankenphp 2>&1 |
  tail` o el log de acceso; cargarla en secretos y redeplegar.

### 2.5 Runner de despliegue

Como la isla, receta de la referencia (README de dispositivos, líneas 97-140): runner en `~/actions-runner`,
registrado en `https://github.com/muni-graneros/inventario-graneros` con `--labels self-hosted,despliegue --name
vps-municipal-inventario --unattended`, y **unidad de usuario** `~/.config/systemd/user/runner.service` con
`Environment=DOCKER_HOST=unix:///run/user/%U/docker.sock` y `Environment=PATH=/usr/local/bin:/usr/bin:/bin`.

- Nunca lanzar `run.sh` desde una shell de Claude: hereda tokens de la sesión. La unidad systemd arranca con entorno
  limpio y vuelve sola tras un reinicio (hacen falta las tres: `enable-linger`, `docker.service` y `runner.service`
  habilitados).
- El testigo de registro dura una hora y lo saca César (Settings → Actions → Runners → New self-hosted runner).
- Comprobar: `gh api repos/$R/actions/runners --jq '.runners[] | "\(.name) \(.status) \([.labels[].name]|join(","))"'`
  → `vps-municipal-inventario online …,despliegue`. En el VPS: `systemctl --user is-active runner docker`, y que el
  proceso no heredó nada: `tr '\0' '\n' < /proc/$(pgrep -x Runner.Listener)/environ | cut -d= -f1` (solo nombres).

### 2.6 Primer arranque manual (bootstrap)

El workflow «solo actualiza uno que ya está de pie» (`desplegar.yml:179-182`). Con la Fase 0 hecha se puede dejar
que el primer run haga el arranque (base vacía → migra sola, `desplegar.yml:379-381`); aun así conviene validar la
configuración a mano antes, sin levantar nada:

```bash
cd /srv/app-inventario/repo
export APP_IMAGE=ghcr.io/muni-graneros/inventario-graneros:<sha-del-merge>
PC="docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml"
$PC config >/dev/null && echo CONFIG_OK        # no pide variables ni imprime el .env
```

No usar la receta de `README-despliegue.md:149-152`: `docker compose -f docker-compose.prod.yml up -d` solo no es
un compose válido (el override no define imágenes de db/redis ni redes) y `migrate --seed` corre el
`DatabaseSeeder` completo, estructura municipal incluida (`database/seeders/DatabaseSeeder.php:14`).

### 2.7 Variables de repositorio

Solo cuando el runner esté en línea (2.5) y la isla tenga `.env`, `.env.host` y el ACL (2.2). Comandos para César:

```bash
gh variable set RUTA_DESPLIEGUE -R $R --body /srv/app-inventario/repo
gh variable set URL_SALUD       -R $R --body http://127.0.0.1:<PUERTO>/up
gh variable set APLICAR_MIGRACIONES -R $R --body false
# si la Fase 0 agrega el paso de materializar como en la referencia:
gh variable set RUTA_SECRETOS   -R $R --body /srv/app-inventario/secretos-graneros
```

`URL_SALUD` debe terminar en `/up` (`bootstrap/app.php:30`). `RUTA_DESPLIEGUE` es el interruptor
(`desplegar.yml:200-203`): definirla enciende la instalación en el siguiente run. Opcional y recomendable:
environment `produccion` con revisor obligatorio; ojo que con `develop` por defecto la regla de ramas del
environment tiene que admitir también `develop` para los `workflow_run` (README de dispositivos, líneas 163-172).

### 2.8 Release develop → main (gitflow)

1. `develop` verde y congelado (G1–G3). Sin `hotfix/` ni `release/` directo a `main`.
2. Abrir la PR `develop → main` y esperar el CI de PR (`ci.yml:18-19`); un PR sin checks lo rechaza el gate.
   Con la herramienta del ecosistema: `AUTORIZAR_MAIN=1 ~/Dev/scripts/ci-xeon/release-main.sh inventario-graneros`
   (abre o reutiliza la PR y dice si se puede fusionar; nunca borra `develop`).
3. Verde estricto: `gh pr checks <n> -R $R` con **código de salida 0 y todos los checks en `pass` o `skipping`**
   (un cancelado también sale 0), y `gh pr view <n> -R $R --json headRefOid` igual a la punta de `develop`.
   Consultar cada 5 minutos, no más seguido (un 403 por límite de API vacía la lista y parece verde).
4. Fusionar con merge commit y **sin `--delete-branch`**:
   `AUTORIZAR_MAIN=1 gh pr merge <n> -R $R --merge --match-head-commit <oid>`
   (o `AUTORIZAR_MAIN=1 MERGEAR=1 ~/Dev/scripts/ci-xeon/release-main.sh inventario-graneros`).
   `AUTORIZAR_MAIN=1` es la firma del owner ante `mavis-main-gate`: **solo con autorización explícita de César en
   el chat de la sesión que ejecute**, para ese merge.
5. Comprobar antes de seguir: `gh pr view <n> -R $R --json state,mergeCommit` → `MERGED` y un oid de 40 caracteres.
   Ese oid es el SHA que debe terminar en producción.
6. Un solo despliegue a la vez: no lanzar además `gh workflow run desplegar.yml`. Si aparecen dos runs, cancelar uno.
7. Tag (`VERSION` dice `1.0.0-rc.1`): recién después de 2.9 y 2.11 en verde, sobre el oid del merge.
8. Devolver el commit de fusión: PR `main → develop` al cerrar.

### 2.9 Seguimiento del run y verificación de la imagen

El merge dispara «CI» en `main` (`ci.yml:9-10`) y, al terminar en verde, «Despliegue» por `workflow_run`
(`desplegar.yml:22-26`). **Ese run no lleva el `headSha` del merge** (lleva el de la punta de la rama por defecto):
se busca por workflow y fecha.

```bash
gh run list -R $R --workflow ci.yml --branch main -L 3
gh run list -R $R --workflow desplegar.yml --event workflow_run -L 5 \
  --json databaseId,createdAt,status,conclusion,headSha \
  --jq '.[] | select(.createdAt > "<hora UTC del merge>")'
gh run view <id> -R $R --log | grep -m1 'Desplegado: ghcr.io'      # debe traer el oid del merge
```

Verificación en el servidor (la que vale):

```bash
runuser -u app-inventario -- env XDG_RUNTIME_DIR=/run/user/<uid> DOCKER_HOST=unix:///run/user/<uid>/docker.sock \
  docker ps --format '{{.Names}} {{.Image}} {{.Status}}' | grep inventario
cat /srv/app-inventario/repo/.ultimo-sha-desplegado      # = oid del merge
```

`app`, `worker` y `reverb` deben mostrar `ghcr.io/muni-graneros/inventario-graneros:<oid del merge>` y estado
`healthy`. Nada de «listo» a César ni por Telegram antes de ver eso.

### 2.10 Migraciones y seeders de roles

- **Migraciones.** Primer despliegue: base sin migraciones registradas → el workflow migra sin pedir
  `APLICAR_MIGRACIONES` y lo anuncia con un `::warning::` (`desplegar.yml:366-381,403-405`). De ahí en adelante:
  revisar el SQL con `migrate --pretend`, `APLICAR_MIGRACIONES=true`, redeplegar y volver a `false`.
- **Permisos de Shield.** Los genera el entrypoint de producción en cada arranque de `app`
  (`docker/docker-entrypoint.prod.sh:68-69`, solo permisos). Deben existir **antes** de sembrar roles
  (`database/seeders/RolesSeeder.php:166-168`).
- **Roles.** A mano, una vez, y **solo** estos seeders:

  ```bash
  EJ="$PC exec -T --user www-data app php artisan"
  $EJ db:seed --class=RolesSeeder --force
  $EJ db:seed --class=OnboardingToursSeeder --force
  $EJ db:seed --class=TourDelTerrenoSeeder --force
  $EJ permission:cache-reset
  ```

  **No** correr `db:seed` a secas, `migrate --seed` ni `env:provision`: los tres cargan
  `EstructuraMunicipalSeeder`, es decir, el mapeo recinto→dirección que César dejó para después
  (`database/seeders/DatabaseSeeder.php:14`, `app/Console/Commands/ProvisionEnvironment.php:51`).
- **Primer super_admin.** El único camino previsto es `env:provision --admin-email=…`, que antes de crear la cuenta
  siembra la estructura (`ProvisionEnvironment.php:51`). Hasta que la Fase 0 le agregue una opción para saltarla
  (H9), no hay forma limpia de crear el administrador sin cargar el mapeo. Con H9 resuelto: `$PC exec --user
  www-data app php artisan env:provision --skip-shield --<opción nueva> --admin-email=<correo> --admin-name=<nombre>`
  con terminal interactiva, para que la contraseña se pregunte y no quede en la línea de comandos
  (`ProvisionEnvironment.php:25,77-81`).
- Las cuentas de demostración (`admin@example.com` y las demás) no se crean en producción
  (`RolesSeeder.php:102`). Verificar: `$EJ tinker --execute='echo \App\Models\User::where("email","like","%@example.com")->count();'` → 0.

### 2.11 Health check y smoke tests

En el VPS, sin pasar por Caddy:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<PUERTO>/up                 # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<PUERTO>/api/v1/health      # 200 (routes/api.php:111)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<PUERTO>/admin/login        # 200
curl -sI -H 'X-Forwarded-Proto: https' http://127.0.0.1:<PUERTO>/admin/login | grep -ci 'set-cookie:.*secure'   # 2
$PC exec -T app ps -o user,args | grep octane          # www-data, no root
$PC exec -T app ls -l /app/.env                        # www-data, -rw-------
$PC exec -T worker ps -o user,args | grep queue:work   # www-data, no root (falla hoy: H2)
$PC ps --format '{{.Service}} {{.Health}}'             # app, worker, reverb, redis, ocr: healthy
$EJ migrate:status --pending=1; echo $?                # 0
$EJ privacidad:diagnostico                             # ciclo ARCOP completo (README-despliegue.md:155-160)
$EJ backup:run --only-db                               # el respaldo funciona antes de necesitarlo
```

Desde un equipo con VPN, por el dominio:

1. `https://inventario…/admin/login` carga con certificado válido; ingreso del super_admin; el sistema obliga a
   enrolar el segundo factor.
2. Panel: crear una cuenta `auditor_terreno`; con ella `/admin` responde 403 y `/terreno` abre (informe de olas 1-2,
   carril `acceso-terreno`).
3. Tiempo real: en la consola del navegador, el WebSocket a `/app/<clave>` queda en 101 y no reintenta en bucle.
4. Correo: recuperar contraseña de una cuenta de prueba y confirmar que llega (plantilla municipal).
5. Cola: generar un documento que pase por el worker (acta o planilla) y ver la notificación.
6. Desde **fuera** de la VPN: `curl -s -o /dev/null -w '%{http_code}\n' --resolve inventario.municipalidadgraneros.cl:443:<IP pública> https://inventario.municipalidadgraneros.cl/` → 403 (o sin respuesta si no hay DNS público).
7. Cabeceras: `curl -sI https://inventario…/ | grep -i 'x-robots-tag\|content-security-policy\|strict-transport'`.

Sin estructura municipal sembrada **no se puede** importar la planilla ni dar altas (sección 6, decisión 3): eso no
es un fallo del despliegue.

---

## 3. Qué queda público y qué detrás de la VPN

Lectura de la regla «nada público sin el panel»: nada se expone a internet por omisión ni como efecto lateral de un
despliegue; lo que se abra, se abre por decisión explícita de César y de forma **persistente** (no un apagado a
mano en el `.env` del servidor, que el siguiente despliegue deshace al rematerializar).

**Primer despliegue: nada público.**

| Superficie | Ruta | Primer despliegue | Por qué |
|---|---|---|---|
| Panel Filament | `/admin` (`AdminPanelProvider.php:53-55`) | solo VPN | backoffice con datos personales (`responsable`), respaldos |
| Consola | `/consola` (`routes/consola.php:158`) | solo VPN | operador |
| App de terreno (PWA) | `/terreno` (`routes/terreno.php:197`) | solo VPN | ver decisión abajo |
| API de inventario | `/api/v1/*` con sesión + MFA (`routes/api.php:113`) | solo VPN | la usa la PWA |
| Telemetría de PCs | `POST /api/v1/activos/telemetria-pc` con token (`routes/api/inventario-telemetria.php:15-17`) | solo VPN/LAN | ver decisión abajo |
| Portada, `robots.txt`, `sitemap.xml` | `/` (`routes/sitio.php:28-30`) | solo VPN | es un sistema interno; `DOMINIOS_INDEXABLES` vacío = `noindex` |
| Salud | `/up`, `/api/v1/health` | solo loopback/VPN | — |
| QR legado | `/legacy/qr` (`routes/web.php:93`) | solo VPN | — |
| MariaDB, Redis, Reverb, OCR | sin puertos publicados (`docker-compose.prod.yml:100`, `docker-compose.yml:125-129,213,253-254`) | red interna del compose | — |
| App | `127.0.0.1:<PUERTO>` (`docker-compose.prod.yml:28-29`) | loopback del VPS | delante solo Caddy |

Cómo se sostiene: filtro `remote_ip` en el bloque de Caddy (versionable en el respaldo del Caddyfile) y **ausencia
de registro en Cloudflare**. Las dos cosas sobreviven a un redespliegue, porque ninguna vive en el `.env`.

Decisiones que quedan para César, cada una con su apertura explícita y posterior:

1. **Terreno desde datos móviles.** Si los auditores recorren recintos sin VPN en el teléfono, `/terreno` y
   `/api/v1/*` tendrían que salir a internet (como hizo dispositivos el 16-nov con su panel). Si se abre: solo esas
   rutas en Caddy, el panel sigue en VPN, y lo que protege es login con límite de intentos + MFA obligatorio.
2. **Telemetría.** Los PC municipales que ejecuten el `.ps1` deben alcanzar el dominio: confirmar si la LAN municipal
   llega al VPS por la VPN del sitio o si haría falta abrir solo ese endpoint. Verificar en el VPS con D4 qué
   rangos ve Caddy desde la LAN.

Dato personal: el volumen de storage y los dumps llevan nombres de responsables; los respaldos van cifrados
(`BACKUP_ARCHIVE_PASSWORD`) y el permiso de la página de respaldos es solo de `super_admin`
(`RolesSeeder.php:40-43`).

---

## 4. Plan de vuelta atrás

**Durante el primer despliegue** no hay versión anterior: la vuelta automática del workflow no puede revertir
(`desplegar.yml:304-307`, «No hay una imagen anterior registrada») y el job queda en rojo con lo que haya alcanzado
a levantar. La vuelta atrás es **apagar**, en este orden:

1. Interruptor: `gh variable delete RUTA_DESPLIEGUE -R $R` → ningún run posterior instala nada
   (`desplegar.yml:200-203`). Comprobar que no quede un run en cola: `gh run list -R $R --workflow desplegar.yml -L 3`.
2. En la isla: `$PC down` (sin `-v`: conserva los volúmenes para diagnosticar). Si la base quedó a medio migrar y no
   tiene datos reales, se puede descartar con `docker volume rm mariadb_inventario-graneros_data` — destructivo:
   solo con el nombre comprobado en `docker volume ls` y con César mirando.
3. Caddy: restaurar el Caddyfile de respaldo, `caddy validate`, `systemctl reload caddy`. DNS interno: quitar el
   registro.
4. `main` queda con el release fusionado y sin desplegar; no hace falta revertir el merge mientras el interruptor
   esté apagado. Los arreglos van por `develop` y un release nuevo.

**En despliegues siguientes** (ya existe `.ultimo-sha-desplegado`):

- Fallo durante el run: la trampa `volver_atras` vuelve al checkout y a la imagen anteriores, recarga Octane y
  comprueba salud (`desplegar.yml:293-321`). El job termina en rojo igual.
- Si en esa corrida se migró, **el esquema no vuelve** (`desplegar.yml:301-303`): se restaura a mano desde el
  respaldo previo a la migración. Antes de cualquier despliegue con migraciones, confirmar que ese respaldo existe
  y se puede leer.
- Fallo detectado después de un run verde: revert del cambio en `develop` → release → despliegue normal. El
  disparo manual del workflow **no** permite elegir un SHA anterior (H10): despliega la punta de `main`.
- Emergencia sin esperar un release, como la isla y con la imagen ya descargada:
  `APP_IMAGE=ghcr.io/muni-graneros/inventario-graneros:<sha anterior> $PC up -d --pull never` y luego
  `echo <sha anterior> > .ultimo-sha-desplegado`. Deja el checkout y la imagen desalineados: se corrige con el
  release siguiente.
- Un secreto mal cargado: se corrige en `secretos-graneros` y se redespliega; un cambio solo de secretos **no llega
  al contenedor** si la imagen no cambió (el `.env` va montado como archivo y el contenedor conserva el inodo
  viejo). Hay que recrear: `$PC up -d --no-deps --force-recreate --pull never app worker reverb`.

---

## 5. Riesgos y huecos encontrados

Bloqueantes (impiden desplegar o dejan producción mal):

| # | Hueco | Dónde | Efecto | Arreglo (Fase 0) |
|---|---|---|---|---|
| H1 | El job `desplegar` no entra a ghcr y su token no puede leer paquetes | `desplegar.yml:44-45` (permisos del workflow: solo `contents: read`), job `desplegar` `:184-436` sin `docker login` ni `permissions: packages: read`; `$COMPOSE pull` en `:342` | el repo es privado → la imagen también → `pull` falla con «denied» | copiar de la referencia: `permissions: packages: read`, `DOCKER_CONFIG` propio por job, `docker login` por stdin y `docker logout` al final |
| H2 | `worker` de producción sin `entrypoint`: hereda el de desarrollo | `docker-compose.prod.yml:47-64` (no declara `entrypoint`), `Dockerfile:271` (`ENTRYPOINT ["/app/docker-entrypoint.sh"]`), `docker-entrypoint.sh:85-87` | no existe `/app/.env` (se monta como `.env.host` y ese script no lo copia) → `key:generate` falla → bucle de reinicio → `up -d --wait` falla. Si pasara, el worker correría como root (`docker-entrypoint.sh:97-99`, sin `su-exec`). Confirmado en el render: `worker.entrypoint = None`. Predicho por lectura; reproducir en local antes del release | `entrypoint: ["/app/docker/docker-entrypoint.prod.sh"]` en `worker`, como la referencia |
| H3 | No hay paso que materialice secretos ni genere el ACL de Redis | `desplegar.yml:207-239` (solo comprueba que exista `.env.host`) | el `.env` sería manual y sin fuente de verdad; cada rotación exige entrar al servidor | pasos «Materializar los secretos de producción» y «Generar el ACL de Redis» de la referencia, con `RUTA_SECRETOS` |
| H4 | El workflow lee `.env.host` y el compose monta `./.env` | `desplegar.yml:227,239` frente a `docker-compose.prod.yml:31,53,88`; `README-despliegue.md:99-100` solo crea `.env.host` | siguiendo el README, `./.env` no existe: Docker crea un **directorio** con ese nombre, el entrypoint no encuentra archivo (`docker-entrypoint.prod.sh:28`) y la app arranca sin `APP_KEY` | exigir los dos archivos en el paso 1 del job (los escribe `materializar.sh`) y corregir el README |
| H5 | El servicio `ocr` no tiene imagen: solo `build:` | `docker-compose.yml:256-260`; ausente en `docker-compose.prod.yml`; el job `construir` solo publica la imagen de la app (`desplegar.yml:112-154`) | `up -d --wait` (`:409`) **construye el OCR dentro del VPS** (imagen Python con los modelos horneados en el build, que necesita salida a internet; tamaño y duración sin medir) en el primer despliegue y cada vez que cambie `servicios/ocr`, dentro de un timeout de 15 min (`:205`). Rompe la regla «no se construye nada en el VPS» | publicar `ghcr.io/muni-graneros/inventario-graneros-ocr:<sha>` en `construir` y fijar `image:` + `build: !reset null` en prod |
| H6 | `environment` de app/worker/reverb se **fusiona** con el de desarrollo en vez de reemplazarlo | `docker-compose.prod.yml:33-45,55-64,90-96` (sin `!override`); base `docker-compose.yml:40-52,89-101,141-153` | `worker` queda con `APP_URL=http://localhost:8021` (el override no la redefine): los enlaces de correos y documentos generados en cola salen mal. `DB_DATABASE`/`DB_USERNAME` quedan fijos en `sistema`, ignoran el `.env`. Confirmado en el render | `environment: !override` completo, como la referencia; `OCTANE_WORKERS` explícito |
| H7 | La base de producción crea las bases de pruebas | `docker-compose.yml:197` (montaje de `docker/mariadb-init` heredado), `docker/mariadb-init/01-bd-de-pruebas.sql` | tres bases de test con permisos dentro de producción; solo se evita antes del primer arranque | `volumes: !override` en `db` de prod |
| H8 | El respaldo previo usa una opción que no existe | `desplegar.yml:335` (`backup:run --only-db --force`); `vendor/spatie/laravel-backup/src/Commands/BackupCommand.php:19-28` no define `--force` | el primer despliegue lo salta (no hay contenedor previo), **el segundo falla** en el respaldo y se revierte | `mariadb-dump` contra el contenedor por nombre fijo, como la referencia (dump 600, poda a 37 días) |
| H9 | Crear el primer administrador obliga a cargar el mapeo recinto→dirección | `app/Console/Commands/ProvisionEnvironment.php:51`; `database/seeders/DatabaseSeeder.php:14`; `README-despliegue.md:152` (`migrate --seed`) | contradice la decisión de César (sección 6, decisión 3) | opción para saltar la estructura en `env:provision` y sacar el seeder del camino por omisión |

No bloqueantes, pero conviene resolverlos en la misma Fase 0:

| # | Hueco | Dónde | Efecto |
|---|---|---|---|
| H10 | El disparo manual no sirve para volver a una versión anterior, aunque el comentario lo diga | `desplegar.yml:28-30,39,60` (`SHA = github.sha`, solo `refs/heads/main`) | la vuelta atrás a propósito exige revert + release |
| H11 | `up -d --wait` con `start_period` de 60 s | `desplegar.yml:409`, `docker-compose.yml:29-34`, `Dockerfile:268` (20 s) | en la referencia `--wait` cortó con la app todavía levantando Octane y revirtió un despliegue sano; allá se subió a 180 s y la espera la hace el script |
| H12 | `cache:clear` en cada despliegue | `desplegar.yml:419` | borra de Redis los topes del segundo factor y los limitadores; la referencia lo cambió por `permission:cache-reset` |
| H13 | El worker no se reinicia si la imagen no cambió | `desplegar.yml:407-423` (no hay `restart worker`) | un redespliegue del mismo SHA deja al worker con código viejo en memoria |
| H14 | Un cambio solo de secretos no llega a los contenedores | `docker-compose.prod.yml:31,53,88` (archivo único montado); sin comparación de `.env` en `desplegar.yml` | termina en verde con los secretos viejos; la referencia compara por sha256 y recrea |
| H15 | `README-despliegue.md` es el del scaffold | `:36-52` (usuario `runner` + grupo `docker` + `svc.sh`), `:46,65,94-95,150` (`TU-ORGANIZACION/TU-SISTEMA`, `/opt/TU-SISTEMA`), `:66` (`localhost:8000`), `:77-78` («versión en main»), `:149-152` (compose inválido y `--seed`) | seguirlo al pie rompe la isla; reescribirlo con la receta de la referencia |
| H16 | `DB_ROOT_PASSWORD` no está documentada | exigida en `docker-compose.prod.yml:103`, ausente en `.env.example` | la cubre `nuevo-proyecto.sh:53`; a mano se olvida y MariaDB arranca sin clave de root |
| H17 | `db` sin healthcheck | `docker-compose.yml:162-199`; PR #10 abierta | `up -d --wait db redis` (`desplegar.yml:360`) no garantiza base lista; lo cubre a medias el `until db:show` del entrypoint |
| H18 | Puerto 8000 fijo y fuera de la numeración de las islas | `docker-compose.prod.yml:29` | choque si ya está tomado (V2) |
| H19 | Sin environment `produccion` ni revisor | GitHub: `environments` vacío; `desplegar.yml:184-205` no declara `environment:` | cualquier rama con un workflow que pida `[self-hosted, despliegue]` puede ejecutar código en la isla; en la referencia el environment existe pero sin reglas |
| H20 | Comentarios que afirman lo contrario de la realidad | `desplegar.yml:14-16` (rama por defecto `main`; es `develop`) | quien edite el workflow en `main` creerá que rige, y no |
| H21 | El job de instalación no valida que `URL_SALUD` termine en `/up` | `desplegar.yml:213,283-291` | con la variable vacía `curl` falla siempre y el despliegue se revierte sin explicar |
| H22 | No pude verificar la imagen base ni la visibilidad de los paquetes | `Dockerfile:175`; token de `gh` sin `read:packages` | G7 y G8 quedan como comprobación previa |
| H23 | La copia local de `secretos-graneros` está dos meses atrás | `~/Dev/muni/secretos-graneros` en `daad4a8` (2-oct) | usarla para `nuevo-proyecto.sh` generaría sobre un `.sops.yaml` viejo |

Sin poder saberlo sin entrar al VPS (cada uno con su comando en la sección 1): uid y puerto libres (V1, V2),
memoria y disco (V3), rango real de la VPN y cómo obtienen certificado los bloques internos (D3, D4), dirección para
`TRUSTED_PROXIES`, alcance de la LAN municipal hacia el VPS.

---

## 6. Decisiones de César y su estado en el código

**1. El auditor NO ve «responsable» (minimización, Ley 21.719) — ya es así en el código.**

- Regla: `app/Policies/ActivoPolicy.php:124-128` — `verResponsable` solo para quien administra
  (`super_admin`, `admin_inventario`) o el encargado de la dirección del activo; tabla en `:28`
  («auditor_terreno: no»). `app/Support/AccesoInventario.php:25-28,37-51`: `esDeSuDireccion` exige el rol
  `encargado_direccion`, así que un auditor con `direccion_id` asignada tampoco pasa.
- La API lo aplica por activo: `app/Data/Inventario/ActivoData.php:44,67` (va `null` salvo policy), usado en
  `BuscarActivoController.php:66`, `AltaDeActivoController.php:66`, `VerificarActivoController.php:42`.
- Lo que carga el teléfono no lo lleva: `ActivoFichaData.php:14,44`, `ActivoEsperadoData.php:14`,
  `ChecklistDeSalaData.php:14`, `ContextoInventarioData.php:15`, `BootstrapController.php:34`.
- El auditor tampoco puede escribirlo: `GuardarActivoRequest.php:71-72` (`prohibited`).
- Defensa de fondo: `app/Models/Activo.php:111-113` (`$hidden`). No es columna de la tabla del panel
  (`ActivoResource.php:48`), y el auditor no entra al panel.
- Test que lo cobra: `tests/Feature/Inventario/Api/ReglasDeLaApiTest.php:44-51` (y `:18-19` vigila que
  `shield:generate` no borre el método).
- **Resto abierto de la misma pregunta:** la PWA tiene un campo libre «Responsable de la sala (solo queda en este
  teléfono)» (`resources/js/terreno/components/inventario/EncabezadoInventario.tsx:137-141`). No viaja al servidor
  (`resources/js/terreno/lib/inventario/captura.ts:9`), pero el auditor escribe ahí un nombre y queda guardado en el
  dispositivo. El informe de olas 1-2 lo dejó como pregunta («¿Se mantiene el campo responsable de la ronda en el
  teléfono?») y la decisión comunicada no la responde. Por minimización, lo coherente es quitarlo; es de César.

**2. Roles mínimos — el código tiene seis roles; el informe citado no trae una propuesta de roles.**

- `~/Dev/reports/muni/inventario-graneros-olas-1-2.md` no contiene una lista de «roles mínimos»: solo la pregunta
  pendiente n.º 2 («`administrator` sin acceso al inventario; ¿encargado puede dar altas?») y la corrección del
  acceso del auditor. Tomé como «los propuestos» los que el código siembra; **confirmar con César** que es eso.
- Roles sembrados: `super_admin`, `administrator`, `user`, `admin_inventario`, `auditor_terreno`,
  `encargado_direccion` (`app/Support/Roles.php:25-35`, `database/seeders/RolesSeeder.php:51-58`).
- Permisos mínimos efectivos: `administrator` recibe el panel y sus páginas pero **no** el inventario
  (`ActivoPolicy.php:30-31`); `admin_inventario` y `encargado_direccion` solo `access_panel_admin` y el widget de
  resumen (`RolesSeeder.php:77-85`); `auditor_terreno` no entra al panel (`RolesSeeder.php:76`); respaldos solo
  `super_admin` (`RolesSeeder.php:40-43`); sin cuentas de demostración fuera de local y pruebas (`:102`).
- Sigue abierto del informe: el encargado hoy **no** crea por la policy del panel pero sí por la API en recintos de
  su dirección (`ActivoPolicy.php:20-21`, filas `create` y `crearEn`).

**3. El mapeo recinto→dirección se carga después (dato de la DAF) — hoy el código lo carga por omisión.**

- El mapeo propuesto está versionado en `database/data/estructura-municipal.php:15-28` y lo siembra
  `database/seeders/EstructuraMunicipalSeeder.php:27-40`, llamado desde `DatabaseSeeder.php:14` y desde
  `env:provision` (`ProvisionEnvironment.php:51`). El seeder dice expresamente que no tiene guardia de entorno
  (`EstructuraMunicipalSeeder.php:18-19`). Para cumplir la decisión hay que **no** correrlo (2.10) y arreglar H9.
- ¿Su ausencia bloquea?
  - **Arranque: no.** Ni el entrypoint ni `ArranqueDeProduccion` consultan direcciones o recintos
    (`docker/docker-entrypoint.prod.sh:50-89`, `ArranqueDeProduccion.php:73-172`).
  - **Migraciones: no.** Solo crean tablas; ninguna inserta estructura
    (`2026_11_26_000001_crear_direcciones.php:20-25`, `…000002_crear_recintos.php:53-57`,
    `…000011_agregar_direccion_id_a_users.php:85-86`, `direccion_id` de usuarios es nullable).
  - **Seeder de roles: no.** `RolesSeeder` solo lee `Direccion` dentro del bloque de cuentas de demostración, que no
    corre en producción (`RolesSeeder.php:102,156`).
  - **Operación: sí.** Sin recintos no se puede importar la planilla (`ImportarPlanillaDeInventario.php:68-71` exige
    el recinto «Por verificar» y remite a ese seeder) ni dar de alta un activo (`activos.recinto_id` y
    `direccion_id` son obligatorios, `2026_11_26_000004_crear_activos.php:38-39`; `recintos.direccion_id` también,
    `…000002_crear_recintos.php:56`). Un `encargado_direccion` sin dirección no ve nada
    (`AccesoInventario.php:37-44`).
- Consecuencia: el primer despliegue deja el sistema **en pie y vacío** (cuentas, roles, MFA, correo), sin carga de
  inventario hasta que la DAF valide. Alternativa intermedia, si César quiere empezar a importar antes: sembrar solo
  la pseudo-dirección «Por asignar» con el recinto «Por verificar» (`estructura-municipal.php:28`), que no afirma
  nada sobre a qué dirección pertenece cada recinto; requiere un seeder o una carga desde el panel
  (`DireccionResource`), no existe hoy como comando.
- Cuando llegue el mapeo validado: actualizar `estructura-municipal.php` por PR y correr
  `db:seed --class=EstructuraMunicipalSeeder --force`; el seeder realinea recintos sin borrar los creados a mano
  (`EstructuraMunicipalSeeder.php:15-16`).

---

## 7. Orden resumido

1. Fase 0 en el repo (H1–H9; idealmente H10–H21) → PR a `develop`, verde.
2. Verificaciones de la sección 1 (GitHub, VPS de solo lectura, DNS).
3. Isla `app-inventario`: usuario, rootless, llaves de despliegue, clones.
4. Secretos: llave age de la isla, regla en `.sops.yaml`, `nuevo-proyecto.sh`, `sops edit`, PR en
   `secretos-graneros`, `materializar.sh`, ACL de Redis.
5. Caddy (solo VPN) y DNS interno.
6. Runner como unidad de usuario; comprobar que está en línea.
7. Variables `URL_SALUD`, `APLICAR_MIGRACIONES=false`, `RUTA_SECRETOS` y, la última, `RUTA_DESPLIEGUE`.
8. Release `develop → main` con `AUTORIZAR_MAIN=1` autorizado por César, `--merge`, sin `--delete-branch`.
9. Seguir el run por workflow y fecha; verificar el tag de la imagen en la isla.
10. Seeders de roles (sin estructura), primer `super_admin`, smoke tests.
11. Tag sobre el oid del merge, PR `main → develop`, informe y aviso.
