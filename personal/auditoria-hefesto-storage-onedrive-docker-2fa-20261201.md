# Auditoría storage-onedrive-docker-2fa (1-dic-2026)
Rama y commit auditados: `origin/main` @ `6bb4df4` (17-oct-2026, único commit), worktree `~/ai-worktrees/auditoria-20261201/storage-onedrive-docker-2fa` · Stack: Docker Compose v2 (Caddy 2 + Authelia 4.39 + File Browser 2.30.0 + Rclone FUSE union sobre dos OneDrive), scripts Bash/Python · Qué hace: portal web de archivos con contraseña + TOTP que guarda en la unión de dos cuentas OneDrive · Toca: auth sí (Authelia 2FA + auth proxy) / cobro no / datos personales sí (lo que se respalde; tokens OAuth de Microsoft).
Alcance leído: todo el árbol (19 archivos): `docker-compose.yml`, `.env.example`, `config/*/*.example`, `scripts/*`, `setup.sh`, `portal/*`, `deploy/storage-mount.service`, `tests/check_config.py`, `.gitignore`, README (arquitectura). Historial: 1 commit, sin secretos. · No se leyó: `VALIDATION.md` y `scripts/smoke.sh` en detalle. No se verificó nada en ejecución (sin Docker, sin red), así que las versiones vulnerables de terceros quedan «por confirmar».

## Hallazgos

### [MEDIA] ST-1 Contenedor con `SYS_ADMIN` + `apparmor:unconfined` que corre como root desde la imagen `rclone/rclone:latest`
- Categoría: seguridad (cadena de suministro / escape de contenedor)
- Dónde: `docker-compose.yml:9-13` (`image: ${RCLONE_IMAGE:-rclone/rclone:latest}`, `cap_add: [SYS_ADMIN]`, `devices: /dev/fuse`, `security_opt: [apparmor:unconfined]`, sin `user:`), `.env.example:16`; también `caddy:2-alpine` sin fijar (`docker-compose.yml:81`, `.env.example:18`), y `docker-compose.yml:17` monta `./config/rclone` en lectura-escritura junto con el secreto que lo descifra (`:24`, `scripts/mount.sh:4`).
- Vector: un `docker compose pull`/`up --build` toma lo que el tag `latest` apunte ese día. Un contenedor root con `CAP_SYS_ADMIN` sin AppArmor puede montar y, con el seccomp por omisión que relaja `mount`/`unshare` cuando se concede esa capacidad, es la combinación clásica para escapar al host; además tiene en claro los tokens OAuth de ambas cuentas Microsoft (rclone.conf descifrado en memoria + `rclone_password`). El README ya avisa «desplegar en VM dedicada», pero el tag flotante deja la confianza en manos de quien publique la imagen.
- Test que lo reproduce (pytest, extendiendo `tests/check_config.py`):
```python
import yaml, re
from pathlib import Path
c = yaml.safe_load(Path('docker-compose.yml').read_text())
def test_imagenes_privilegiadas_fijadas_por_digest():
    img = c['services']['rclone-mount']['image']
    default = re.search(r':-(.+)\}', img).group(1)
    assert '@sha256:' in default, f'rclone con SYS_ADMIN usa tag flotante: {default}'   # hoy falla: rclone/rclone:latest
def test_rclone_config_solo_lectura_en_el_montaje():
    vols = c['services']['rclone-mount']['volumes']
    assert './config/rclone:/config/rclone:ro' in vols                                  # hoy falla (rw; ver nota)
```
- Arreglo sugerido: fijar `rclone/rclone:<versión>@sha256:…` y `caddy:<versión>@sha256:…` en compose y `.env.example`; añadir un perfil seccomp/AppArmor propio para FUSE en vez de `unconfined`. (rclone refresca el token OAuth y necesita escribir el conf: si se monta `:ro`, mover el refresco a un paso controlado o aceptar rw y dejarlo documentado.)

### [BAJA] ST-2 Sin HSTS ni CSP en el portal y el login en producción
- Categoría: seguridad (TLS / cabeceras)
- Dónde: `scripts/render.py:49-73` (Caddyfile generado: solo `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` en el portal; en `AUTH_HOST` solo `nosniff`), mismo contenido en `config/caddy/Caddyfile.example:1-24`.
- Vector: en producción (dominio público, `BIND_IP=0.0.0.0`) un primer acceso por `http://` en una red hostil puede ser degradado antes de la redirección de Caddy; la cookie de sesión de Authelia es `Secure`, pero sin HSTS el usuario puede terminar tecleando credenciales + TOTP en un sitio falso servido por HTTP. Sin CSP en File Browser, cualquier XSS en su UI (histórico en ese proyecto) corre sin freno.
- Test que lo reproduce (pytest, tras `setup.sh render` con `MODE=production`):
```python
def test_caddyfile_produccion_tiene_hsts():
    s = Path('runtime/caddy/Caddyfile').read_text()
    assert s.count('Strict-Transport-Security') >= 2      # hoy 0
    assert 'Content-Security-Policy' in s                  # hoy ausente
```
- Arreglo sugerido: en modo `production` añadir `Strict-Transport-Security "max-age=31536000; includeSubDomains"` a ambos hosts y una CSP mínima (`default-src 'self'; frame-ancestors 'none'`) al portal, probándola contra la UI de File Browser.

### [BAJA] ST-3 La contraseña SMTP se escribe en claro dentro de `configuration.yml` en vez de leerse del secreto
- Categoría: seguridad (secretos)
- Dónde: `scripts/render.py:42` (`'password': (root/'secrets/smtp_password').read_text()`), escrito en `runtime/authelia/configuration.yml` con 0640 root:1000 (`:45`, `setup.sh:53`); el secreto `smtp_password` ya se monta en Authelia (`docker-compose.yml:76`) y no se usa.
- Vector: la credencial SMTP queda duplicada en un segundo archivo (que además termina en respaldos del directorio del proyecto y en salidas de `authelia validate-config` si alguien las pega en un ticket). Impacto acotado al buzón de envío.
- Test que lo reproduce:
```python
def test_config_authelia_no_contiene_password_smtp():
    a = json.loads(Path('runtime/authelia/configuration.yml').read_text())
    assert 'password' not in a.get('notifier', {}).get('smtp', {})   # hoy falla en producción
```
- Arreglo sugerido: quitar `password` del dict y pasar `AUTHELIA_NOTIFIER_SMTP_PASSWORD_FILE: /run/secrets/smtp_password` en el `environment` de Authelia.

### [BAJA] ST-4 Sin respaldo de la configuración de identidad ni prueba de restauración
- Categoría: seguridad / operación (respaldos)
- Dónde: `.gitignore:1-7` excluye (correctamente) `secrets/`, `data/`, `config/rclone/rclone.conf`, `config/authelia/users_database.yml`; no hay script ni unit que respalde `data/authelia/db.sqlite3` (registros TOTP), `data/filebrowser/filebrowser.db`, `secrets/` ni el `rclone.conf` cifrado. README §arquitectura reconoce que la unión «no replica archivos, no es RAID ni respaldo».
- Vector: pérdida del disco de la VM = re-enrolar TOTP, re-autorizar OAuth y perder lo que estuviera en la caché `writes` sin subir (`scripts/mount.sh:6-8`, write-back 5 s, caché hasta 24 h). Es operación, no explotable.
- Test que lo reproduce: `tests/check_config.py` puede afirmar que existe `scripts/backup.sh` y que cubre esas cuatro rutas; hoy no existe.
- Arreglo sugerido: script de respaldo cifrado (restic/age) de esas rutas fuera del host + procedimiento de restauración probado en `VALIDATION.md`.

## Por confirmar
- **File Browser v2.30.0** (`docker-compose.yml:39`, `portal/Dockerfile:1`, `.env.example:19`): el proyecto publicó en 2025 varios avisos (ejecución de comandos vía el «command runner» con permiso `execute` y bypass de su lista permitida, entre otros) corregidos en versiones 2.3x posteriores; no pude consultar los avisos sin red. El usuario se crea con `--perm.admin` (`setup.sh:63`), que en File Browser incluye `execute`. Mitigan: el acceso exige Authelia 2FA y el contenedor es `read_only`, sin capacidades, UID 1000. Acción: verificar versión vigente/GHSA y crear el usuario con `--perm.execute=false` y `--commands=""` (o el flag de desactivar ejecución si la versión lo tiene).
- Si File Browser en modo `proxy` auto-crea usuarios cuando llega un `Remote-User` desconocido: hoy no importa porque Authelia solo deja pasar `group:storage-admins` (`scripts/render.py:35`), pero si se agregan usuarios a Authelia en otro grupo para otro host del mismo dominio, revisar que la regla siga cerrada.
- `scripts/create-user.py:4` parsea `.env` sin las validaciones de `render.py:11,21`; el nombre llega entrecomillado a `filebrowser users add` (`setup.sh:63`), así que no hay inyección, pero el paso `admin` puede crear un usuario que luego `render` rechace.

## Lo que está bien (breve)
- Solo `auth-proxy` publica puertos, por omisión en `127.0.0.1`; `render.py:25` impide exponer el modo laboratorio; red `net-storage` interna; el portal sin red de salida (`tests/check_config.py` lo afirma).
- Caddy borra `Remote-User/Groups/Email/Name` del cliente antes de `forward_auth` y solo copia las cabeceras de Authelia; `default_policy: deny` y `two_factor` obligatorio; regulación de intentos (5 en 2 min, ban 15 min); sesión 5 min de inactividad, sin «recordarme»; reset de contraseña desactivado.
- Portal y Authelia `read_only`, `cap_drop: ALL`, `no-new-privileges`, UID 1000; el portal se apaga si desaparece el montaje FUSE (no escribe en el disco local).
- Secretos generados con `secrets.token_hex(48)`, 0440 root:1000, nunca en `.env`; `render.py` no hace `eval` y serializa con JSON (sin inyección de YAML); dominios validados por regex antes de entrar al Caddyfile; `rclone.conf` debe estar cifrado para arrancar (`setup.sh:73`).
- Historial (1 commit) sin credenciales; `.gitignore` cubre `.env`, `secrets/`, `data/`, `runtime/`, `rclone.conf` y `users_database.yml`.
