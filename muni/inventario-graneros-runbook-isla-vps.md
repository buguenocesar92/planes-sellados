# Runbook: primera isla de producción de inventario-graneros en el VPS municipal

Fecha: 2026-12-03. Fuentes: worktree `~/ai-worktrees/inv-endurecer-predespliegue` (rama
`bugfix/dev-68-endurecer-predespliegue`, commit `5527d8b`), `~/Dev/muni/seguridad-graneros`
(checkout local en `develop`, **último commit del 6-nov: puede estar desactualizado**),
`~/Dev/muni/secretos-graneros` (checkout local del 2-oct) y notas de memoria del VPS.
Las rutas de abajo son relativas al repo de inventario salvo que se diga otra cosa.

Este runbook **no** se ejecutó. El 3-dic se leyó el VPS en modo solo lectura (Brain, y luego esta
revisión: scripts `isla-*.sh`, unidad del runner de seguridad y `/etc/caddy/Caddyfile`, sin leer
ningún `.env`, llave ni secreto). Todo valor secreto es un marcador `<...>`; nunca se escribe en
este documento ni en un commit.

**Cambios del 3-dic (hechos verificados en el VPS):** rama por defecto `main` y `produccion` solo
`main`, sin revisor; dominio `inventario.municipalidadgraneros.cl`; Caddy v2.11.4 en un solo
archivo, con Cloudflare como proxy de confianza global; `sops` y `age` ya en `/usr/local/bin`;
UID 1017; red del compose con subred fija `172.18.0.0/16` (en curso en el repo), así que
`TRUSTED_PROXIES=172.18.0.1` y ya no hace falta levantar `db`/`redis` antes; la isla lee
`secretos-graneros` con una llave de despliegue propia, como seguridad.

---

## 0. Bloqueantes que hay que resolver ANTES de empezar

Son contradicciones entre fuentes o defectos que, tal como están, impiden que el despliegue
funcione. No se adivinaron: hay que decidirlos o corregirlos.

| # | Bloqueante | Evidencia | Qué hacer |
|---|---|---|---|
| B1 | **El nombre de la imagen lleva mayúsculas.** `IMAGEN: ghcr.io/${{ github.repository }}` da `ghcr.io/Graneros-Municipalidad/inventario-graneros`, y Docker rechaza las mayúsculas en el nombre de repositorio: `construir` falla al etiquetar y `desplegar` falla en `pull`. | `.github/workflows/desplegar.yml:38` y `:403`. Lo mismo está en `origin/develop`. Memoria `muni-repos-en-organizacion-graneros-municipalidad`: «Docker rechaza las mayúsculas… se calcula `${GITHUB_REPOSITORY,,}`». | **En curso (3-dic):** lo corrige el repo en el mismo carril que fija la subred (nombre de imagen en minúsculas; `limpieza-ghcr.yml` pasa a la API `/orgs/`). Con la rama por defecto en `main`, basta con que llegue a `main`. Hasta entonces no hay despliegue posible. |
| B2 | **La regla de ramas del environment `produccion` solo admite `main`.** Con `develop` como rama por defecto, un `workflow_run` corre con la ref `develop` y GitHub rechaza el job contra esa regla: el despliegue automático nunca corre. | `README-despliegue.md:155-157`; `desplegar.yml:232-237`; seguridad `docs/DESPLIEGUE.md:233-241` («con `main` sola bloquearía todo despliegue automático»). La decisión de César dice «solo `main»`. | **Decidido (3-dic, Brain):** (b) la rama por defecto pasa a `main`, como en seguridad (lo cambia Brain). Los PR se abren con `--base develop` explícito. |
| B3 | **Resuelto (3-dic, Brain):** el dominio es `inventario.municipalidadgraneros.cl`, como ya dice el repo y como todos los sistemas municipales (`seguridad.`, `dispositivos.`, `sav.`…). | `README-despliegue.md:10`; `docs/caddy-publico.caddyfile:9`; seguridad `docs/DESPLIEGUE.md:137-138` (zona en Cloudflare). | Solo falta crear el registro DNS de `inventario.` en la zona `municipalidadgraneros.cl`. |
| B4 | **Sin `COMPOSER_GH_TOKEN` válido no se construye la imagen.** El CI hoy da 404 con los paquetes privados. | `desplegar.yml:123-124`; `composer.json:108-123` (los `url` siguen apuntando a `github.com/muni-graneros/…`, que tras el traspaso a la organización vive por redirección). | **Causa confirmada (3-dic):** es el token (seguridad construye con su secreto ya rotado). Pendiente de César: un token de organización con lectura sobre los `laravel-muni-*` de `Graneros-Municipalidad`, cargado como secreto del repo (§3). Los `url` de `composer.json` pueden quedar como están mientras la redirección funcione. |
| B5 | **El endurecimiento (#15) tiene que estar en `main`.** El VPS despliega lo que está en `main` (`desplegar.yml:472`, `:550`). | Rama actual `bugfix/dev-68-endurecer-predespliegue`. | Gitflow: PR a `develop`, release a `main`. Sin eso el VPS recibiría la versión sin respaldo cifrado ni compuertas. |

Contradicciones menores, sin efecto en el despliegue pero que confunden:

- `README-despliegue.md:66` registra el runner contra `github.com/muni-graneros/…` y `:168` clona desde ahí; `:306-307` usa `ghcr.io/muni-graneros/…`. Tras el traspaso del 2-dic todo es `Graneros-Municipalidad` (y la imagen, en minúsculas).
- `README-despliegue.md:152-154` pide **revisor obligatorio** en `produccion`; César decidió que no lo tenga. Consecuencia documentada en `README-despliegue.md:139-148`: quien pueda empujar una rama con un workflow que pida `[self-hosted, despliegue]` ejecuta código en la isla, con sus secretos.
- `docker-compose.prod.yml:147` dice «El entrypoint de PRODUCCIÓN migra, siembra», pero `docker/docker-entrypoint.prod.sh:60-66` ya no migra. Vale el entrypoint.
- Las siembras de `README-despliegue.md:319-335` usan `exec` sin `--user www-data` (corren como root, porque `docker-compose.prod.yml:51` fija `user: "root"`); el workflow siempre usa `--user www-data` (`desplegar.yml:746-757`) y seguridad también (`docs/DESPLIEGUE.md:307`). Este runbook usa `--user www-data`.

---

## 1. Prerrequisitos (lista de verificación)

| ✔ | Prerrequisito | Quién | Cómo se comprueba |
|---|---|---|---|
| ☐ | B1, B4 y B5 resueltos; en `main` el carril que pone la imagen en minúsculas **y** fija la subred `172.18.0.0/16` | César / carril aparte | `git -C <repo> show origin/main:docker-compose.prod.yml \| grep -n 172.18` muestra la subred y el `gateway` |
| ☐ | DNS `inventario.municipalidadgraneros.cl` en la zona de Cloudflare, igual que `seguridad.` (ver §2.11: el Caddy del VPS ya confía en Cloudflare) | César | `dig +short inventario.municipalidadgraneros.cl` responde (IP del VPS o de Cloudflare, según la nube) |
| ☑ | Rama por defecto `main`; `produccion` admite solo `main`, sin revisor (decisión de César, 3-dic) | César / Brain | `gh api repos/Graneros-Municipalidad/inventario-graneros --jq .default_branch` → `main` |
| ☐ | Secreto `COMPOSER_GH_TOKEN` válido en el repo | César | Un CI de `main` en verde |
| ☐ | Par de llaves **age para los respaldos** generado en la máquina de César; la privada en su gestor de contraseñas, **nunca** en el VPS | César | `age-keygen -y <llave> ` reproduce la pública cargada en `RESPALDO_AGE_RECIPIENTE` |
| ☑ | Correo de salida: Graph reutilizado, remitente de seguridad (decidido 3-dic) | César | Ver §5, R6 |
| ☐ | Puerto `127.0.0.1:8000` libre en el VPS | Quien ejecuta | §2.1 |
| ☐ | Ventana sin `dnf` en curso (los scriptlets de cPanel matan a Caddy) | Quien ejecuta | `pgrep -a dnf` vacío |

### 1.1 Llave age de respaldos (en la máquina de César, no en el VPS)

Es **distinta** de la llave SOPS de la isla (§2.6). Las dos son age, pero sirven para cosas opuestas:
la de SOPS tiene la privada en el VPS (para descifrar el `.env`); la de respaldos tiene la privada
**fuera** del VPS (para que el volcado no se pueda abrir desde la máquina).

```bash
umask 077
mkdir -p ~/.config/inventario-respaldo
age-keygen -o ~/.config/inventario-respaldo/llave.txt
# Imprime «Public key: age1…»: eso va a RESPALDO_AGE_RECIPIENTE.
age-keygen -y ~/.config/inventario-respaldo/llave.txt
```

Verificación: la pública cumple `^age1[0-9a-z]{58}$` (`desplegar.yml:431`):

```bash
age-keygen -y ~/.config/inventario-respaldo/llave.txt | grep -Ec '^age1[0-9a-z]{58}$'   # → 1
```

Usar `age-keygen` normal: una llave poscuántica (más larga) no pasa esa expresión. Guardar la privada
en el gestor de contraseñas y borrar el archivo local si no se va a restaurar desde esta máquina.

---

## 2. En el VPS, en orden

Acceso (la VPN `ssh graneros` se cuelga por MTU; memoria `vps-graneros-ssh-por-tailscale`):

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_srv_graneros root@100.70.63.120
```

Todo lo de abajo corre como root en esa sesión salvo donde dice `isla`. Lanzar cualquier `dnf` con
`systemd-run` y log, porque la sesión puede cortarse (memoria `vps-municipal-parchado-y-reinicio`).

### 2.1 Comprobaciones previas (solo lectura)

```bash
# Puerto de la app libre en la loopback.
ss -ltnp | grep -E '127\.0\.0\.1:8000\b|\*:8000\b|:::8000\b' || echo LIBRE
# Esperado: LIBRE

# Que no exista ya la isla.
getent passwd app-inventario || echo NO-EXISTE
# Esperado: NO-EXISTE

# UID 1017 libre (verificado el 3-dic: 1002–1016 ocupados, app-rrhh=1016).
getent passwd 1017 || echo LIBRE
# Esperado: LIBRE

# Delegación de cgroups para usuarios: TIENE que existir ANTES de habilitar linger, o los
# `cpus:` del compose no se aplican y el error culpa al kernel (seguridad docs/DESPLIEGUE.md:295-298).
ls -l /etc/systemd/system/user@.service.d/delegate.conf
# Esperado: el archivo existe

# Herramientas que ya usan las otras islas (sops y age verificados el 3-dic en /usr/local/bin).
command -v dockerd-rootless-setuptool.sh sops age age-keygen git curl
systemctl is-active caddy
# Esperado: /usr/local/bin/sops, /usr/local/bin/age, /usr/local/bin/age-keygen, las demás rutas y «active»
```

### 2.2 Usuario de la isla

Propósito: un usuario sin privilegios por sistema, con su propio Docker rootless
(`README-despliegue.md:41-58`; seguridad `docs/DESPLIEGUE.md:292-294`).

```bash
UID_ISLA=1017
useradd -u "$UID_ISLA" -m -d /srv/app-inventario -s /bin/bash app-inventario
chmod 750 /srv/app-inventario
```

Verificación: **una sola línea** por archivo de rangos subordinados (duplicarla deja dos rangos), y
sin solaparse con otras islas:

```bash
grep -c '^app-inventario:' /etc/subuid /etc/subgid
# Esperado: /etc/subuid:1  /etc/subgid:1
sort -t: -k2,2n /etc/subuid | awk -F: '{print $1, $2, $2+$3-1}'
# Esperado: el rango de app-inventario no se cruza con ningún otro
```

### 2.3 Linger y Docker rootless

```bash
loginctl enable-linger app-inventario
systemctl start "user@${UID_ISLA}.service"

# Ayudante para correr como la isla con un entorno LIMPIO (sin heredar nada de root ni de esta
# sesión; memoria runner-entorno-heredado). Definirlo en cada sesión SSH nueva.
isla() {
  runuser -u app-inventario -- env -i \
    HOME=/srv/app-inventario USER=app-inventario LOGNAME=app-inventario LANG=C.UTF-8 \
    PATH=/usr/local/bin:/usr/bin:/bin \
    XDG_RUNTIME_DIR=/run/user/$UID_ISLA \
    DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$UID_ISLA/bus \
    DOCKER_HOST=unix:///run/user/$UID_ISLA/docker.sock \
    "$@"
}

isla dockerd-rootless-setuptool.sh install
isla systemctl --user enable --now docker.service
```

Verificación:

```bash
loginctl show-user app-inventario -p Linger          # → Linger=yes
isla docker info --format '{{.SecurityOptions}}'      # → contiene name=rootless
isla docker run --rm --network none hello-world >/dev/null && echo OK   # → OK
```

Nota de la memoria: en algunas islas `sudo -iu <isla> docker ps` no responde; por eso el ayudante
fija `XDG_RUNTIME_DIR` y `DOCKER_HOST` a mano.

### 2.4 Estructura de directorios

| Ruta | Para qué | Variable |
|---|---|---|
| `/srv/app-inventario/repo` | checkout del repo; acá corre `docker compose` (proyecto Compose = `repo`) | `RUTA_DESPLIEGUE` |
| `/srv/app-inventario/secretos-graneros` | clon de `secretos-graneros` (solo cifrado) | `RUTA_SECRETOS` |
| `/srv/app-inventario/runner` | runner de Actions (mismo nombre que en seguridad y atención) | — |
| `/srv/app-inventario/.config/sops/age/keys.txt` | llave SOPS de la isla (privada, 600) | — |
| `/srv/app-inventario/repo/.secretos/redis.acl` | ACL de Redis (lo regenera cada despliegue) | `REDIS_ACL_FILE` |
| `/srv/app-inventario/repo/respaldos/` | volcados `.sql.age`, 700 | — |

`.secretos/`, `.env.host`, `secretos-runtime/` y `.ultimo-sha-desplegado` no están en `.gitignore`
(solo `.env`, `/respaldos/` y `docker/redis/redis_acl*`, `.gitignore:12-29`): quedan como no
versionados en el checkout. `git reset --hard` no los borra; **nunca** correr `git clean` ahí.

### 2.5 Llaves de despliegue de solo lectura y clones

El workflow hace `git fetch` en el checkout (`desplegar.yml:472`) y en el repo de secretos
(`desplegar.yml:287-288`) con las credenciales del servidor, no con un token de GitHub. Una llave
de despliegue sirve para un solo repo, así que son dos.

Es el patrón que ya usan las islas (verificado el 3-dic, solo lectura): `app-seguridad` tiene
`~/.ssh/config` con los alias `github-seguridad` y `github-secretos` (llaves `id_seguridad` e
`id_secretos`) y su clon de secretos apunta a `github-secretos:muni-graneros/secretos-graneros.git`
(nombre viejo, funciona por la redirección del traspaso); `app-atencion` lo arma con
`/srv/app-atencion/isla-llave.sh` y `isla-repo.sh`. Inventario usa ya el nombre nuevo de la
organización.

```bash
isla bash -c 'umask 077; mkdir -p ~/.ssh
  ssh-keygen -t ed25519 -N "" -C "vps-municipal app-inventario: inventario-graneros (lectura)" -f ~/.ssh/id_inventario
  ssh-keygen -t ed25519 -N "" -C "vps-municipal app-inventario: secretos-graneros (lectura)" -f ~/.ssh/id_secretos
  cat > ~/.ssh/config <<EOF
Host github-inventario
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_inventario
  IdentitiesOnly yes
Host github-secretos
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_secretos
  IdentitiesOnly yes
EOF
  cat ~/.ssh/id_inventario.pub ~/.ssh/id_secretos.pub'
```

César agrega las dos públicas (solo lectura: **sin** `--allow-write`), desde su máquina:

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"
gh repo deploy-key add id_inventario.pub -R Graneros-Municipalidad/inventario-graneros -t "vps-municipal app-inventario"
gh repo deploy-key add id_secretos.pub   -R Graneros-Municipalidad/secretos-graneros   -t "vps-municipal app-inventario"
```

Huella de GitHub: la primera conexión la muestra; compararla con la publicada en
`docs.github.com` («GitHub's SSH key fingerprints») antes de aceptar.

```bash
isla ssh -o StrictHostKeyChecking=ask -T github-inventario   # aceptar solo si la huella coincide
isla ssh -T github-secretos
# Esperado en ambos: «Hi Graneros-Municipalidad/<repo>! You've successfully authenticated…» (sale con código 1)

isla git clone -b main github-inventario:Graneros-Municipalidad/inventario-graneros.git /srv/app-inventario/repo
isla git -C /srv/app-inventario/repo log -1 --oneline
# Esperado: la punta de main, que ya trae B1 y B5
```

El clon de `secretos-graneros` va en §2.7, cuando el archivo cifrado de inventario ya exista.

### 2.6 `age` en el host y llave SOPS de la isla

`age` hace falta en el host del runner para cifrar el respaldo (`desplegar.yml:621-624`); sin él,
el despliegue se detiene. Ya está instalado en `/usr/local/bin` (verificado el 3-dic): no hay paso
de instalación, solo comprobar que el usuario de la isla lo ve con el `PATH` que tendrá el runner.

```bash
isla age --version                 # → una versión
isla sops --version                # → una versión
```

Llave SOPS de la isla (la privada se queda acá; solo la pública sale del servidor;
`secretos-graneros/README.md`, «Preparar un servidor»):

```bash
isla bash -c 'mkdir -p ~/.config/sops/age && umask 077 && age-keygen -o ~/.config/sops/age/keys.txt'
isla grep '^# public key:' /srv/app-inventario/.config/sops/age/keys.txt
stat -c '%a %U' /srv/app-inventario/.config/sops/age/keys.txt     # → 600 app-inventario
```

### 2.7 El archivo cifrado de secretos (`secretos-graneros`, en la máquina de César)

El workflow busca `inventario/produccion.enc.env` (`desplegar.yml:290`) y corre
`bin/materializar.sh inventario <RUTA_DESPLIEGUE>` (`desplegar.yml:295`), que exige la llave en
`~/.config/sops/age/keys.txt` (`secretos-graneros/bin/materializar.sh:33-35`) y un `APP_KEY` con
prefijo `base64:` (`materializar.sh:42`).

1. En `secretos-graneros/.sops.yaml`, agregar una regla **antes** de la regla general del final
   (que hoy cifra para «solo César»; con ella la isla no podría descifrar):

   ```yaml
   # inventario-graneros → usuario app-inventario
   - path_regex: ^inventario/.*\.enc\.env$
     encrypted_regex: ^.*$
     age: >-
       <AGE_PUBLICA_DE_CESAR>,
       <AGE_PUBLICA_DE_APP_INVENTARIO>
   ```

2. Generar el archivo desde el `.env.example` del repo:

   ```bash
   bin/nuevo-proyecto.sh inventario ~/ai-worktrees/inv-endurecer-predespliegue   # o el checkout de main
   ```

   Genera solo `APP_KEY`, contraseñas y tokens internos (`nuevo-proyecto.sh:41-54`) y copia el
   resto **tal cual** del ejemplo, que trae valores de desarrollo. Hay que corregirlos con
   `sops edit inventario/produccion.enc.env`.

3. Contenido final (nombres y origen; **ningún valor real acá**):

| Variable | Valor | Origen / por qué |
|---|---|---|
| `APP_NAME` | `"Inventario Graneros"` | el ejemplo dice «Sistema Boilerplate» |
| `APP_ENV` | `production` | `nuevo-proyecto.sh:41` |
| `APP_DEBUG` | `false` | bloquea el arranque si no (`ArranqueDeProduccion.php:100-107`) |
| `APP_KEY` | `base64:<GENERADA>` | la genera `nuevo-proyecto.sh:43`; o `openssl rand -base64 32` con prefijo `base64:` |
| `APP_URL` | `https://inventario.municipalidadgraneros.cl` | https y no localhost, o no arranca (`ArranqueDeProduccion.php:312-322`); depende de B3 |
| `APP_TIMEZONE` / `APP_LOCALE` | `America/Santiago` / `es` | ejemplo |
| `LOG_LEVEL` | `info` | el ejemplo trae `debug` |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` | `mariadb` / `db` / `3306` | el compose de prod los fija igual (`docker-compose.prod.yml:76-78`) |
| `DB_DATABASE` | `inventario` | nunca la del ejemplo (`README-despliegue.md:217`) |
| `DB_USERNAME` | `inventario_app` | ídem |
| `DB_PASSWORD` | `<GENERADA>` | `openssl rand -hex 32`; exigida por el compose (`docker-compose.prod.yml:81`) y el arranque (`ArranqueDeProduccion.php:140-143`) |
| `DB_ROOT_PASSWORD` | `<GENERADA>` | la agrega `nuevo-proyecto.sh:57`; la usa el respaldo dentro del contenedor (`docker-compose.prod.yml:189`) |
| `REDIS_PASSWORD` | `<GENERADA>` | `openssl rand -hex 32` (32+ caracteres, `[A-Za-z0-9]`, sin espacios: `desplegar.yml:328`; criterio de 32+ de seguridad `docs/DESPLIEGUE.md:334-336`) |
| `REDIS_ACL_FILE` | `/srv/app-inventario/repo/.secretos/redis.acl` | el workflow lo reescribe igual (`desplegar.yml:349`, `:387-399`); ruta absoluta para que los comandos manuales usen el mismo archivo |
| `REDIS_HOST` / `REDIS_PORT` | `redis` / `6379` | ejemplo. **No** definir `REDIS_URL`. `REDIS_USERNAME=app` lo pone el compose (`docker-compose.prod.yml:86`) |
| `CACHE_STORE` / `QUEUE_CONNECTION` | `redis` / `redis` | ejemplo |
| `SESSION_DRIVER` | `database` | ejemplo; además permite la verificación de §4.3 |
| `SESSION_SECURE_COOKIE` | `true` | el ejemplo trae `false`; bloquea el arranque (`ArranqueDeProduccion.php:163-165`) |
| `SESSION_SAME_SITE` / `SESSION_HTTP_ONLY` | `lax` / `true` | `ArranqueDeProduccion.php:184-195` |
| `SESSION_PATH` / `SESSION_DOMAIN` | `/` / `null` | cookie `__Host-` (`ArranqueDeProduccion.php:173-179`). **No** definir `SESSION_COOKIE` |
| `SEGURIDAD_LIMITAR_INTENTOS` | `true` | escribirla explícita (`ArranqueDeProduccion.php:208-215`) |
| `MFA_ENABLED` / `MFA_SHOW_CODE` | `true` / `false` | `README-despliegue.md:210-211` |
| `TRUSTED_PROXIES` | `172.18.0.1` | puerta de enlace fija de la red del compose (§2.10); sin valor la app no arranca (`ArranqueDeProduccion.php:234-259`) |
| `SEGURIDAD_FILTRACIONES` | sin definir (queda `cerrado` por omisión) | el VPS llega a `api.pwnedpasswords.com` (200, verificado el 3-dic): la consulta funciona y no hace falta `abierto` ni `apagado` (`.env.example:205-216`) |
| `REVERB_APP_ID` | `inventario` | ejemplo trae `sistema` |
| `REVERB_APP_KEY` | `<GENERADA>` | `nuevo-proyecto.sh:53` la deja en `PENDIENTE` por terminar en `_KEY`: generar con `openssl rand -hex 16` |
| `REVERB_APP_SECRET` | `<GENERADA>` | `openssl rand -hex 20` |
| `REVERB_HOST` / `REVERB_PORT` / `REVERB_SCHEME` | `reverb` / `8080` / `http` | lado servidor (`config/broadcasting.php:58-60`); `VITE_REVERB_*` vacías = mismo origen |
| `OCR_URL` / `OCR_TOKEN` | `http://ocr:8080` / `<GENERADO>` | `.env.example:264-267` |
| `BACKUP_ARCHIVE_PASSWORD` | `<GENERADA>` | `openssl rand -base64 32` (`.env.example:187-196`) |
| `BACKUP_NOTIFICATION_EMAIL` | `<CORREO_MUNICIPAL_REAL>` | el ejemplo trae `admin@sistema.cl` |
| `MAIL_MAILER` | `graph` | patrón de seguridad (`docs/DESPLIEGUE.md:110-113`, `:2068-2070`); decidido en R6 |
| `MICROSOFT_GRAPH_TENANT_ID` / `_CLIENT_ID` / `_CLIENT_SECRET` / `_REMITENTE` / `_SECRET_VENCE` | los mismos valores que ya usan seguridad/atención/inclusión/web, copiados por César de archivo cifrado a archivo cifrado (R6) | nombres de `vendor/muni-graneros/laravel-muni-shared/config/correo-graph.php`. Nunca pasan por chat ni por la terminal en claro |
| `MAIL_FROM_ADDRESS` / `MAIL_FROM_NAME` | `<REMITENTE_MUNICIPAL>` / `"${APP_NAME}"` | |
| `MUNI_CORREO_SISTEMA` / `MUNI_CORREO_UNIDAD` | `<…>` o sin definir | `.env.example:156-157` |
| `PRIVACIDAD_DISCO_EVIDENCIA` | `evidencia` | `.env.example:273` |
| `PRIVACIDAD_SISTEMA` | `inventario` | no está en el `.env.example` de inventario; la lee `laravel-muni-shared/config/privacidad.php:20`; seguridad usa el nombre corto del sistema (`PRIVACIDAD_SISTEMA=seguridad`, `docs/DESPLIEGUE.md:488-491`); decidido por César el 3-dic (R7). Sin ella las filas ARCOP quedan con `sistema=''` y el RAT falla al exportarse (`laravel-muni-shared/tests/Privacidad/ExportarRatTest.php:106-128`) |
| `FILESYSTEM_DISK` | `local` | ejemplo |
| `AWS_*` | borrar las líneas | `nuevo-proyecto.sh` deja `AWS_SECRET_ACCESS_KEY=PENDIENTE…`; con disco local no se usan |
| `PERSONA_RESOLVER` | `local` | ejemplo; con `local`, `PERSONAS_API_TOKEN`/`SERVICIOS_API_TOKEN` sobran (dejarlas vacías) |
| `DOMINIOS_INDEXABLES` | vacía | sistema interno: todo sale `noindex` (`.env.example:26-28`) |
| `GEOCODER_CONTACTO` | vacía | apagado (Ley 21.719, `.env.example:38-45`) salvo decisión contraria |

   Verificación sin revelar valores:

   ```bash
   sops -d inventario/produccion.enc.env | grep -c PENDIENTE            # → 0
   sops -d inventario/produccion.enc.env | cut -d= -f1 | grep -v '^#' | sort | uniq -d   # → nada (sin duplicadas)
   ```

4. Commit en una rama, PR y merge a la rama por defecto de `secretos-graneros` (el workflow usa
   `origin/HEAD`, `desplegar.yml:288`).

5. En el VPS, clonar y probar el descifrado:

   ```bash
   isla git clone github-secretos:Graneros-Municipalidad/secretos-graneros.git /srv/app-inventario/secretos-graneros
   isla sops -d --input-type dotenv --output-type dotenv /srv/app-inventario/secretos-graneros/inventario/produccion.enc.env >/dev/null && echo DECRYPT_OK
   # Esperado: DECRYPT_OK (nunca imprimir el descifrado)
   ```

### 2.8 Probar el materializador una vez (sin levantar nada)

Propósito: confirmar antes del primer despliegue que la isla descifra y que el materializador
escribe los dos archivos de entorno. Es exactamente lo que hará el workflow en cada corrida
(`desplegar.yml:295`); el ACL de Redis lo genera el workflow en el paso siguiente
(`desplegar.yml:300-399`), así que **no** hace falta armarlo a mano.

```bash
isla bash -c 'cd /srv/app-inventario/repo && /srv/app-inventario/secretos-graneros/bin/materializar.sh inventario "$PWD"'
# Esperado: «✅ Secretos materializados en /srv/app-inventario/repo …» y ningún aviso de PENDIENTE
stat -c '%a %U %n' /srv/app-inventario/repo/.env /srv/app-inventario/repo/.env.host
# Esperado: 600 app-inventario para los dos
```

No se levanta `db` ni `redis` antes del despliegue (cambio del 3-dic): la subred queda fija en el
compose (§2.10), así que no hay que crear la red para conocer la puerta de enlace. Consecuencia: en
el primer despliegue no hay base previa y **no se genera respaldo** (`desplegar.yml:598-603`); el
respaldo cifrado se verifica en el segundo despliegue (§4.5).

Sobre el `-g 1000` del ACL (`desplegar.yml:385`): la memoria `project-redis-sin-clave-islas`
advierte que en el host el gid 1000 es `cpaneldemo`. Dentro de Docker rootless el gid 1000 del
contenedor se traduce a un gid subordinado de la isla, no al 1000 del host. Se comprueba después
del primer despliegue (§4.4).

### 2.9 Proyecto de Compose

Todo comando manual de Compose va desde `/srv/app-inventario/repo` y sin `-p`: el proyecto es el
nombre de la carpeta (`repo`) y el workflow usa el mismo. Otro directorio o `-p` crea otra red y
choca con los `container_name` fijos (`docker-compose.yml:3`, `:163`, `:208`).

### 2.10 `TRUSTED_PROXIES=172.18.0.1`

La app no arranca en producción sin `TRUSTED_PROXIES` (`ArranqueDeProduccion.php:234-259`) y
rechaza la loopback (`:248-250`); el valor correcto es la puerta de enlace de la red del compose
(`README-despliegue.md:264-296`).

Hoy la red no tiene subred fija (`docker-compose.yml:292-300`). **En curso (3-dic):** el carril de
código fija en `docker-compose.prod.yml` la subred `172.18.0.0/16` con puerta de enlace
`172.18.0.1`. Cada isla tiene su propio Docker rootless y su propio espacio de red, así que ese
rango no choca con el de otras islas. Con eso el valor se conoce de antemano y va directo en el
archivo cifrado (§2.7):

```
TRUSTED_PROXIES=172.18.0.1
```

Precondición: ese cambio del compose tiene que estar en `main` **antes** del primer despliegue; sin
él Docker elige la subred y el valor podría no coincidir. Después del despliegue se comprueba con
`docker network inspect` (§4.3) y con una petición real (§4.3).

### 2.11 Caddy: el bloque del sitio (después del DNS)

El Caddy nativo publica todos los sitios del VPS: un error al recargarlo los afecta a todos. Va
**después** de que el DNS resuelva (si no, Caddy reintenta el certificado y puede chocar con los
límites de Let's Encrypt) y es el interruptor de publicación: hasta este paso nada es público.

1. Cómo está armado (verificado el 3-dic, solo lectura): **Caddy v2.11.4**, `/etc/caddy/Caddyfile`
   es **un solo archivo, sin `import`**, con un bloque por sitio (`www.`, `analitica.`, `siredic.`,
   `vault.`, `sav.`, `dispositivos.`, `seguridad.`, `api-ferias.`, `manuales.` y servicios internos).
   El bloque global (líneas 9-25) declara los rangos de Cloudflare como `trusted_proxies static`,
   `trusted_proxies_strict` y `client_ip_headers Cf-Connecting-Ip X-Forwarded-For`: con eso
   `{client_ip}` es la IP real del visitante **aunque el dominio pase por el proxy de Cloudflare**,
   que es como está publicado `seguridad.` (comentario de su bloque, línea ~263). El bloque de
   inventario se agrega **al final del archivo**; no se edita ningún bloque ajeno ni el global.

2. Respaldo, bloque, validación y recarga (`README-despliegue.md:498-505`):

   ```bash
   cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.$(date +%Y%m%d-%H%M%S).bak
   ```

   Bloque: copiar `docs/caddy-publico.caddyfile` cambiando **solo** la línea del sitio
   (`docs/caddy-publico.caddyfile:9`) por `inventario.municipalidadgraneros.cl {`. El resto se conserva:
   `reverse_proxy 127.0.0.1:8000` con `header_up X-Forwarded-For {client_ip}`, topes de cuerpo
   (64KB telemetría, 24MB el resto), HSTS, sin cabecera `Server`, registro en
   `/var/log/caddy/inventario.log` con 30 días y `token`/`email` redactados. El WebSocket de Reverb
   (`/app/*`) no necesita bloque aparte: lo deriva el Caddy interno de FrankenPHP
   (`docker/caddy/estaticos.caddyfile`, copiado a `/etc/caddy/` de la imagen en `Dockerfile:226`).

   Recomendado, para quedar igual que `seguridad.` (que lo agregó el 17-nov tras un
   `X-Forwarded-Host` falsificado que pasaba por Cloudflare): dentro del `reverse_proxy`, sumar

   ```caddy
   header_up X-Forwarded-Host {host}
   header_up -X-Forwarded-Port
   header_up -X-Forwarded-Prefix
   ```

   Inventario ya no acepta `Host` ni `Port` reenviados de nadie (`config/proxies.php`, comentario
   «Solo se aceptan X-Forwarded-For y X-Forwarded-Proto»), así que es defensa en profundidad. Lo
   ideal es llevar esas líneas también a `docs/caddy-publico.caddyfile` en el repo.

   ```bash
   install -d -m 0755 /var/log/caddy
   caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
   # Esperado: «Valid configuration». Si falla el filtro del log, es la versión de Caddy
   # (README-despliegue.md:512-514): corregir antes de recargar.
   systemctl reload caddy
   systemctl is-active caddy           # → active
   ```

3. Comprobar que **los demás sitios** siguen respondiendo (uno por sistema público):

   ```bash
   for d in <DOMINIOS_PUBLICOS_EXISTENTES>; do curl -s -o /dev/null -w "%{http_code} $d\n" "https://$d/"; done
   ```

Cloudflare con o sin proxy funciona igual gracias al bloque global. Si se usa el proxy (como
`seguridad.`), la lista de rangos de Cloudflare del bloque global es estática: si Cloudflare la
cambia y nadie la actualiza, `{client_ip}` vuelve a ser la IP del nodo de Cloudflare para los
rangos nuevos.

### 2.12 Runner de Actions con su propia etiqueta

El job pide `runs-on: [self-hosted, despliegue]` (`desplegar.yml:238`). Se registra **a nivel de
repositorio**, así que esa etiqueta solo la ven los workflows de este repo. Se agrega además
`inventario` para identificarlo; el workflow no la exige.

Testigo de registro (lo saca César, vale una hora; no pegarlo en ningún chat ni archivo):

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api -X POST repos/Graneros-Municipalidad/inventario-graneros/actions/runners/registration-token --jq .token
```

En el VPS (la versión y su SHA-256 se leen de la página de la release de `actions/runner`; no se
inventan):

```bash
isla bash -c '
  set -euo pipefail
  mkdir -p ~/runner && cd ~/runner
  V=<VERSION_RUNNER>
  curl -fsSLo runner.tar.gz "https://github.com/actions/runner/releases/download/v${V}/actions-runner-linux-x64-${V}.tar.gz"
  echo "<SHA256_PUBLICADO>  runner.tar.gz" | sha256sum -c -
  tar xzf runner.tar.gz && rm runner.tar.gz
'

# El testigo se escribe sin eco y no queda en el historial ni en `ps` más allá del config.sh.
read -rs TESTIGO
isla bash -c 'cd ~/runner && ./config.sh --unattended \
  --url https://github.com/Graneros-Municipalidad/inventario-graneros \
  --token "$0" --name vps-municipal-inventario \
  --labels despliegue,inventario --work _work' "$TESTIGO"
unset TESTIGO
```

No copiar el patrón de `/srv/app-atencion/isla-runner.sh`: ese script deja el testigo de registro
**escrito en claro** dentro del archivo (visto el 3-dic; no se copió el valor). Ya caducó (dura una
hora), pero es mala costumbre y conviene borrarlo de ahí.

Unidad de usuario de systemd. Es la de seguridad (`/srv/app-seguridad/isla-servicio.sh`, verificada
el 3-dic: `ExecStart=%h/runner/run.sh`, `Environment=DOCKER_HOST=…` y `PATH=/usr/local/bin:/usr/bin:/bin`,
`Restart=always`) con un endurecimiento: `env -i`, para que el runner tampoco herede lo que se haya
cargado en el gestor de usuario con `systemctl --user set-environment` (memoria
`runner-entorno-heredado`: nunca `run.sh` a mano desde una shell con credenciales):

```bash
isla bash -c 'mkdir -p ~/.config/systemd/user && cat > ~/.config/systemd/user/runner.service <<"EOF"
[Unit]
Description=Runner de Actions: despliegue de inventario-graneros
After=network-online.target docker.service
Wants=docker.service

[Service]
Type=simple
WorkingDirectory=%h/runner
ExecStart=/usr/bin/env -i HOME=%h USER=app-inventario LOGNAME=app-inventario LANG=C.UTF-8 PATH=/usr/local/bin:/usr/bin:/bin XDG_RUNTIME_DIR=/run/user/%U DOCKER_HOST=unix:///run/user/%U/docker.sock %h/runner/run.sh
Restart=always
RestartSec=10
KillMode=process
KillSignal=SIGTERM
TimeoutStopSec=5min

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now runner.service'
```

Verificación:

```bash
isla systemctl --user is-active runner.service                     # → active
P=$(pgrep -u app-inventario -x Runner.Listener)
tr '\0' '\n' < /proc/$P/environ | cut -d= -f1 | sort | tr '\n' ' '
# Esperado: solo nombres de este tipo (HOME USER LOGNAME LANG PATH XDG_RUNTIME_DIR DOCKER_HOST
# y los que agregue el runner). Nada de *TOKEN*, ANTHROPIC*, TELEGRAM*, GEMINI*.
```

Y en GitHub (César):

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api repos/Graneros-Municipalidad/inventario-graneros/actions/runners \
  --jq '.runners[] | {name, status, labels: [.labels[].name]}'
# Esperado: vps-municipal-inventario, online, [self-hosted, Linux, X64, despliegue, inventario]

# Que ningún runner de ORGANIZACIÓN tenga la etiqueta «despliegue» y acceso a este repo: tomaría
# el job y desplegaría en otra isla.
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api orgs/Graneros-Municipalidad/actions/runners --jq '.runners[] | {name, labels: [.labels[].name]}'
```

---

## 3. GitHub: variables, secreto y environment

Todas con `GH_TOKEN="$(gh auth token --user muni-graneros)"` y `-R Graneros-Municipalidad/inventario-graneros`.
Nunca `gh auth switch`. Las variables no son secretas; los secretos sí.

| Orden | Nombre | Tipo | Valor propuesto | Quién | Comando |
|---|---|---|---|---|---|
| 1 | `COMPOSER_GH_TOKEN` | secreto | `<TOKEN_LECTURA_PAQUETES_PRIVADOS>` | César (pendiente: token de organización; el 404 actual es el token, R13) | `gh secret set COMPOSER_GH_TOKEN -R …` (pide el valor por la entrada estándar, sin eco) |
| 2 | `RESPALDO_AGE_RECIPIENTE` | variable | `age1…` de §1.1 | César | `gh variable set RESPALDO_AGE_RECIPIENTE --body "$(age-keygen -y ~/.config/inventario-respaldo/llave.txt)" -R …` |
| 3 | `URL_SALUD` | variable | `http://127.0.0.1:8000/up` | César | `gh variable set URL_SALUD --body 'http://127.0.0.1:8000/up' -R …` |
| 4 | `RUTA_SECRETOS` | variable | `/srv/app-inventario/secretos-graneros` | César | `gh variable set RUTA_SECRETOS --body '/srv/app-inventario/secretos-graneros' -R …` |
| 5 | `APLICAR_MIGRACIONES` | variable | `false` (la base vacía migra igual, `desplegar.yml:713-715`) | César | `gh variable set APLICAR_MIGRACIONES --body false -R …` |
| 6 | `RUNNER_CI` | variable | `xeon` si el CI va al Xeon (política vigente) | César | `gh variable list -R …` para ver si ya está |
| **ÚLTIMA** | `RUTA_DESPLIEGUE` | variable | `/srv/app-inventario/repo` | César | `gh variable set RUTA_DESPLIEGUE --body '/srv/app-inventario/repo' -R …` |

`RUTA_DESPLIEGUE` es el interruptor del job `desplegar` (`desplegar.yml:228-229`): se define
**solo** cuando el runner está `online`, los secretos descifran y `TRUSTED_PROXIES` está cargado.
Sin ella, un merge a `main` construye y publica la imagen sin instalar nada.

Verificación:

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" gh variable list -R Graneros-Municipalidad/inventario-graneros
GH_TOKEN="$(gh auth token --user muni-graneros)" gh secret list   -R Graneros-Municipalidad/inventario-graneros   # solo nombres
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api repos/Graneros-Municipalidad/inventario-graneros/environments/produccion/deployment-branch-policies --jq '.branch_policies[].name'   # → solo main (decisión de César, 3-dic)
```

Recomendado además (no lo decide este runbook): en *Settings → Actions → General*, exigir
aprobación para workflows de forks.

---

## 4. Primer despliegue y verificación

### 4.1 Disparo

Con todo lo anterior en verde y `RUTA_DESPLIEGUE` recién definida: el disparo normal es un merge a
`main` con CI verde (`workflow_run`). Si `main` ya tiene un CI verde para su punta, sirve el manual:

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh workflow run desplegar.yml --ref main -R Graneros-Municipalidad/inventario-graneros
```

**Un solo despliegue a la vez**: si hubo merge y disparo manual, cancelar uno (memoria
`project-deploy-muni-workflow`). El merge a `main` pasa por `mavis-main-gate` y requiere la
autorización explícita de César.

Qué va a pasar en esta primera corrida, según el código:

1. Materializa `.env`/`.env.host` y regenera el ACL (`desplegar.yml:271-399`).
2. No hay base previa corriendo ⇒ **no hay respaldo** en esta corrida, con un `::warning::`
   (`desplegar.yml:598-603`). El respaldo cifrado se prueba en el segundo despliegue (§4.5).
3. `migrate:status` ve la base sin migraciones ⇒ migra sin pedir `APLICAR_MIGRACIONES`, con un
   `::warning::` (`desplegar.yml:713-715`).
4. `up -d --wait`, cachés, `octane:reload`, salud en `URL_SALUD` (`desplegar.yml:743-766`).
5. Si falla después de empezar: **no hay versión anterior** (`.ultimo-sha-desplegado` no existe),
   así que no vuelve solo (`desplegar.yml:525-528`). Ver §4.6.

Seguimiento:

```bash
GH_TOKEN="$(gh auth token --user muni-graneros)" gh run list -w desplegar.yml -L 3 -R Graneros-Municipalidad/inventario-graneros
GH_TOKEN="$(gh auth token --user muni-graneros)" gh run watch <RUN_ID> -R Graneros-Municipalidad/inventario-graneros --exit-status
```

### 4.2 La app quedó de pie (en el VPS)

```bash
C='cd /srv/app-inventario/repo && export APP_IMAGE=$(docker inspect -f "{{.Config.Image}}" inventario-graneros-app-frankenphp) OCR_IMAGE=$(docker inspect -f "{{.Config.Image}}" inventario-graneros-app-ocr) && docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml'

isla docker ps --format '{{.Names}} {{.Image}} {{.Status}}'
# Esperado: app, worker, reverb, db, redis y ocr «healthy», con ghcr.io/graneros-municipalidad/…:<SHA de main>

curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/up      # → 200
cat /srv/app-inventario/repo/.ultimo-sha-desplegado                       # → el SHA de main

# Las cinco del postmortem (docs/POSTMORTEM-DESPLIEGUE.md:65-76):
isla bash -c "$C exec -T app sh -c 'ps -o user,args | grep [o]ctane'"      # → www-data, no root
isla bash -c "$C exec -T app ls -l /app/.env"                              # → www-data, -rw-------
isla bash -c "$C exec -T --user www-data app php artisan tinker --execute='echo config(\"app.key\") ? \"OK\" : \"SIN KEY\";'"   # → OK
isla bash -c "$C exec -T --user www-data app php artisan tinker --execute='echo app()->environment(), var_export(config(\"app.debug\"), true);'"   # → productionfalse
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/login     # → 200 (o 302 a la ruta de ingreso)
```

### 4.3 `TRUSTED_PROXIES`: la app ve la IP del visitante, no la del proxy

Primero, que la red quedó con la subred fija del compose (§2.10):

```bash
isla docker network inspect repo_inventario-graneros_network \
  --format '{{range .IPAM.Config}}{{.Gateway}} {{.Subnet}}{{end}}'
# Esperado: 172.18.0.1 172.18.0.0/16
# Si sale otra cosa: el compose de main no trae la subred fija; la app arrancó con un proxy de
# confianza que no es el que llega. Detener app/worker/reverb y corregir antes de publicar.
```

Prueba determinista desde el host (el mismo camino que usa Caddy: `127.0.0.1:8000` → puerta de
enlace → contenedor). Con la sesión en base de datos, cada visita a `/login` deja su IP en
`sessions.ip_address` (`database/migrations/0001_01_01_000000_create_users_table.php`).

```bash
curl -s -o /dev/null -H 'X-Forwarded-For: 203.0.113.77' http://127.0.0.1:8000/login
isla bash -c "$C exec -T --user www-data app php artisan tinker --execute='echo DB::table(\"sessions\")->orderByDesc(\"last_activity\")->value(\"ip_address\");'"
# Esperado: 203.0.113.77  (dirección de documentación, RFC 5737)
# Si sale 172.18.0.1 (u otra 172.x): la conexión del host no llega desde la puerta de enlace, o
# TRUSTED_PROXIES no quedó cargada. Revisar el .env materializado (nombre, no valor) y §2.10.
```

Y con el sitio ya publicado, desde un teléfono por datos móviles (fuera de la red municipal),
abrir `https://inventario.municipalidadgraneros.cl/login` y repetir la consulta: tiene que salir la IP pública
del teléfono. Borrar esas sesiones de prueba si se quiere (es dato personal mínimo).

### 4.4 Redis con ACL

```bash
isla docker exec inventario-graneros-app-redis sh -c 'unset REDISCLI_AUTH; redis-cli ping'
# Esperado: NOAUTH Authentication required.
isla docker exec inventario-graneros-app-redis sh -c 'REDISCLI_AUTH=$(sed -n "s/^user app on >//p" /run/secrets/redis_acl | cut -d" " -f1) redis-cli --user app ping'
# Esperado: PONG
isla docker exec inventario-graneros-app-redis sh -c 'REDISCLI_AUTH=$(sed -n "s/^user app on >//p" /run/secrets/redis_acl | cut -d" " -f1) redis-cli --user app config get maxmemory'
# Esperado: NOPERM …

stat -c '%a %u:%g' /srv/app-inventario/repo/.secretos/redis.acl
# Esperado: 640 con uid/gid del RANGO SUBORDINADO de la isla (números grandes), NO :1000 del host
# (el gid 1000 del host es cpaneldemo). Si mostrara :1000, parar y corregir.
```

### 4.5 Respaldo cifrado, sin `.sql` en claro

En el primer despliegue no hay respaldo (no había base). Esto se comprueba **después del segundo
despliegue** (cualquier `workflow_dispatch` desde `main` sirve):

```bash
ls -l /srv/app-inventario/repo/respaldos/
# Esperado: drwx------ la carpeta; inventario-graneros-AAAAMMDD-HHMMSS.sql.age con -rw-------
find /srv/app-inventario/repo/respaldos -type f -name '*.sql' | wc -l          # → 0
find /srv/app-inventario/repo/respaldos -type f -name '.volcado.*' | wc -l     # → 0 (sin temporales)
head -c 21 /srv/app-inventario/repo/respaldos/inventario-graneros-*.sql.age; echo
# Esperado: age-encryption.org/v1
```

Prueba de que se puede restaurar (en la máquina de César, que es donde está la privada):

```bash
scp -i ~/.ssh/id_ed25519_srv_graneros root@100.70.63.120:/srv/app-inventario/repo/respaldos/<ARCHIVO>.sql.age /tmp/
age -d -i ~/.config/inventario-respaldo/llave.txt /tmp/<ARCHIVO>.sql.age | tail -1
# Esperado: «-- Dump completed on …». Después: shred -u /tmp/<ARCHIVO>.sql.age
```

### 4.6 Siembra inicial y primer administrador

El despliegue no siembra (`README-despliegue.md:313-316`). Con `--user www-data`:

```bash
for s in RolesSeeder OnboardingToursSeeder TourDelTerrenoSeeder; do
  isla bash -c "$C exec -T --user www-data app php artisan db:seed --class=$s --force"
done
isla bash -c "$C exec -T --user www-data app php artisan permission:cache-reset"

# Primer administrador: SIN -T (la contraseña se pide por pantalla y no queda en el historial).
# runuser no da TTY: entrar a la isla con una sesión interactiva.
machinectl shell app-inventario@ /bin/bash -lc "$C exec --user www-data app php artisan env:provision --skip-shield --admin-email=<CORREO_MUNICIPAL> --admin-name='Administración'"

isla bash -c "$C exec -T --user www-data app php artisan privacidad:diagnostico"
```

El primer ingreso del administrador pide el segundo factor. Los métodos habilitados son
`passkey`, `totp`, `email` y `recuperacion` (`config/muni-mfa.php:222`); hasta que el administrador
enrole una llave o una aplicación TOTP, el único canal es el correo, así que **Graph tiene que estar
funcionando antes** (R6). Salida de emergencia si el correo falla:
`php artisan panel:codigo-de-rescate <correo>` (de `laravel-muni-mfa`), igual que en seguridad
(`docs/DESPLIEGUE.md:125-130`); corre con TTY, como el `env:provision` de arriba.

La estructura municipal **no** se siembra hasta que la DAF valide el mapeo
(`README-despliegue.md:338-347`).

### 4.7 Público (después de §2.11)

```bash
curl -sI https://inventario.municipalidadgraneros.cl/up | grep -iE '^HTTP|strict-transport|^server'
# Esperado: HTTP/2 200, Strict-Transport-Security presente, sin cabecera Server
curl -s -o /dev/null -w '%{http_code}\n' https://inventario.municipalidadgraneros.cl/storage/x.php    # → 403
curl -sI https://inventario.municipalidadgraneros.cl/ | grep -i x-robots-tag                          # → noindex, nofollow
tail -n 3 /var/log/caddy/inventario.log                                                  # existe y no trae token=/email= en claro
```

### 4.8 Vuelta atrás

| Situación | Qué hacer |
|---|---|
| Falla el **primer** despliegue | No hay versión anterior. Dejar `db`/`redis` como están, mirar `gh run view <RUN_ID> --log-failed` y `isla bash -c "$C logs --tail=200 app"`. Lo típico: una variable que `ArranqueDeProduccion` rechaza (el mensaje nombra la variable, nunca el valor). Corregir en el archivo cifrado y relanzar. Para que no quede nada a medias sirviendo: `isla bash -c "$C stop app worker reverb"`. |
| Falla un despliegue posterior | El workflow vuelve solo al último SHA sano y comprueba su salud (`desplegar.yml:514-543`). Si se migró, el esquema **no** vuelve: restaurar a mano (abajo). |
| Volver a propósito a una versión anterior | `workflow_dispatch` despliega la **punta de `main`** (`desplegar.yml:39`): para volver hay que revertir en `main`. A mano en el VPS, si la imagen anterior sigue en local: `isla bash -c 'cd /srv/app-inventario/repo && git reset --hard <SHA> && export APP_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros:<SHA> OCR_IMAGE=ghcr.io/graneros-municipalidad/inventario-graneros-ocr:<SHA> && docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml up -d --wait --pull never && echo <SHA> > .ultimo-sha-desplegado'`. Sin `--pull never` falla por `unauthorized`: el login al registro solo existe durante el workflow (memoria `dispositivos-secretos-no-recrean-contenedor`). |
| Restaurar la base | La privada no está en el VPS: se descifra en la máquina de César y se manda por SSH. `age -d -i ~/.config/inventario-respaldo/llave.txt <ARCHIVO>.sql.age \| ssh -i ~/.ssh/id_ed25519_srv_graneros root@100.70.63.120 "runuser -u app-inventario -- env XDG_RUNTIME_DIR=/run/user/<UID_ISLA> DOCKER_HOST=unix:///run/user/<UID_ISLA>/docker.sock docker exec -i inventario-graneros-app-mariadb sh -c 'mariadb -u root -p\"\$MARIADB_ROOT_PASSWORD\" \"\$MARIADB_DATABASE\"'"` con `<UID_ISLA>` = 1017 (variante de `README-despliegue.md:394-398`). |
| Despublicar ya | Quitar el bloque de Caddy (restaurar el `.bak`), `caddy validate`, `systemctl reload caddy`. Y borrar `RUTA_DESPLIEGUE` para que un merge no vuelva a instalar: `gh variable delete RUTA_DESPLIEGUE -R …`. El apagado tiene que ser persistente (memoria `feedback-sitio-nada-publico-sin-panel`). |
| Cambió solo un secreto | Con el mismo SHA, `up` no recrea y el contenedor sigue con el `.env` viejo (memorias `dispositivos-…` y `ferias-…`). Tras el despliegue: `isla bash -c "$C up -d --wait --pull never --force-recreate app worker reverb"` y verificar el efecto, no el valor. |

---

## 5. Riesgos y decisiones abiertas

Estado al 3-dic. Los cerrados quedan con el hecho que los cerró.

### Cerrados

- **R2 (B2) — cerrado.** La rama por defecto de inventario es `main`; `produccion` admite solo
  `main` y no tiene revisor (decisión de César). El `workflow_run` corre con la ref `main` y pasa la
  regla. Riesgo que queda, asumido: sin revisor, escribir en el repo equivale a ejecutar en la isla
  (`README-despliegue.md:139-148`).
- **R4 (B3) — cerrado.** Dominio `inventario.municipalidadgraneros.cl`. Falta crear el registro DNS
  en la zona de Cloudflare (prerrequisito, §1).
- **R5 — cerrado.** Caddy v2.11.4; `/etc/caddy/Caddyfile` es un solo archivo, sin `import`; bloque
  global con Cloudflare como proxy de confianza (§2.11). El bloque de inventario va al final.
- **R8 — cerrado.** El VPS llega a `api.pwnedpasswords.com` (200): `SEGURIDAD_FILTRACIONES` queda
  en su valor por omisión (`cerrado`), que ahora sí tiene a quién preguntar.
- **R9 / R10 — cerrados.** `sops` y `age` están en `/usr/local/bin`; EPEL habilitado. No hay paso
  de instalación: solo `isla age --version` (§2.6).
- **R11 — cerrado.** UID 1002–1016 ocupados (`app-rrhh`=1016): `app-inventario` usa **1017**.
- **R12 — cerrado (patrón de seguridad).** Las islas leen `secretos-graneros` con una llave de
  despliegue propia de solo lectura y el alias `github-secretos` en `~/.ssh/config` (verificado en
  `app-seguridad`); `materializar.sh` descifra con la llave age de la isla, que solo abre los
  archivos de su regla en `.sops.yaml`. Inventario hace lo mismo (§2.5, §2.7). Límite conocido y
  aceptado por el diseño: la isla ve los **nombres** de variables de los otros sistemas, no sus
  valores.
- **R13 — causa confirmada.** El 404 del CI es el token; seguridad construye con su secreto rotado.
  Pendiente de César: el token a nivel de organización (§3).

### En curso

- **R1 (B1).** Nombre de imagen en minúsculas y `limpieza-ghcr.yml` con la API `/orgs/`: lo
  corrige el carril de código. Sin eso en `main`, no hay despliegue.
- **R3.** Subred fija `172.18.0.0/16`, puerta de enlace `172.18.0.1`, en `docker-compose.prod.yml`
  (mismo carril). Cada isla tiene su propio espacio de red, así que no choca con otras. Con eso
  `TRUSTED_PROXIES=172.18.0.1` y desaparece el paso de levantar `db`/`redis` antes. Tiene que estar
  en `main` antes del primer despliegue; se comprueba en §4.3.

### Decididos por César (3-dic)

- **R6 — correo y MFA. DECIDIDO (César, 3-dic):** se reutiliza la aplicación de Entra ID (Graph) de
  las otras islas, con el **mismo remitente de seguridad**. `MAIL_MAILER=graph` y las cinco
  `MICROSOFT_GRAPH_*` se copian de archivo cifrado a archivo cifrado con `sops edit` (nunca por chat
  ni en claro). Costo aceptado: una rotación del secreto obliga a redesplegar todas las islas que lo
  usan, inventario incluida. Rescate: `panel:codigo-de-rescate`.
- **R7 — `PRIVACIDAD_SISTEMA=inventario`. DECIDIDO (César, 3-dic).** Queda por revisar si inventario
  tiene un seeder equivalente a `FinalidadesPrivacidadSeeder` de seguridad (no se buscó).

### Siguen abiertos

- **R14.** El workflow no recrea contenedores cuando cambia solo un secreto (mismo defecto que
  dispositivos y ferias): ver §4.8.
- **R15.** Ningún runner de organización debe tener la etiqueta `despliegue` con acceso a este
  repo: falta listarlos (§2.12 trae el comando).
- **R16 (nuevo).** `/srv/app-atencion/isla-runner.sh` guarda en claro el testigo de registro de su
  runner (visto el 3-dic; no se copió). Ya caducó, pero conviene borrarlo del archivo.
- **R17 (nuevo).** El clon de secretos de `app-seguridad` apunta a
  `github-secretos:muni-graneros/secretos-graneros.git`, y su checkout a
  `https://github.com/Graneros-Municipalidad/seguridad-graneros.git` sin credenciales. Funcionan
  por redirección o porque el repo es accesible así; si GitHub corta la redirección del nombre
  viejo, el `fetch` de secretos de seguridad falla. No afecta a inventario, que usa el nombre nuevo.
- **R18 — DECIDIDO (César, 3-dic):** `inventario.municipalidadgraneros.cl` con **proxy de
  Cloudflare**, como seguridad. La lista estática de rangos de Cloudflare del bloque global de Caddy
  hay que mantenerla al día.
  **DNS comprobado desde el Xeon (3-dic, 15:5x):**
  - `dig` (también contra `@1.1.1.1`) da A `104.21.56.44`/`172.67.177.95` y AAAA
    `2606:4700:3035::ac43:b15f`/`2606:4700:3033::6815:382c`, las mismas IP anycast de `seguridad.`;
  - NS `algin`/`amalia.ns.cloudflare.com`, o sea con proxy;
  - `curl -I https://inventario.municipalidadgraneros.cl/` responde `HTTP/2 525`, `server: cloudflare`, con `cf-ray`.

  El 525 es lo esperado hoy: el Caddy del VPS todavía no tiene el bloque de `inventario.`, así que no hay certificado de
  origen. Tiene que desaparecer al terminar §4 (bloque de Caddy, `caddy validate` y recarga). Si sigue, revisar el
  modo SSL de Cloudflare («Full (strict)», como en seguridad) y que Caddy haya emitido el certificado.