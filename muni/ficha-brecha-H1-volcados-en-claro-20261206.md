# Ficha de brecha H1: volcados y respaldos en claro en el VPS municipal (hechos)

Fecha de recolección: 2026-12-06 (≈16:36-16:55 -03). Servidor: VPS municipal (`host-170-246-172-113.anacondaweb.com`, acceso por VPN/Tailscale).
Alcance: solo hechos. La decisión de notificar o no la toma Jurídica. Todo fue solo lectura: no se abrió ningún volcado, no se leyó ningún `.env`, no se descifró nada, y los datos de producción aparecen solo como conteos.
Convención: **[V]** verificado con comando o archivo citado; **[I]** inferido (con el razonamiento).

Fuentes base: registro de cifrado (`/root/registro-cifrado-volcados-20261206.txt` en el servidor y `/home/cesar/Dev/reports/muni/registro-cifrado-volcados-20261206.txt` en local); `stat`/`getfacl`/`getent`/`id` en el servidor; `/var/log/secure*`; `journalctl`; `lastlog`; `/var/log/audit/`; `/srv/estado-notebook/`; `/usr/local/sbin/respaldo-assets.sh` y `respaldo-pull.sh` (repo plataforma-graneros).

---

## 0. Hallazgos que conviene leer primero

1. **[V] El registro no trae hora de shred.** Solo trae la hora del cifrado (mtime del `.age`) y la línea «borrados con shred: 52 inodos, 107 rutas». Como cota inferior del borrado hay que usar el mtime de los directorios (sección 4).
2. **[V] Quedan zips de spatie en el disco, pero con entradas cifradas.** En `inclusion` quedan 12 zips (2026-11-25 a 2026-12-06), 1 en el volumen vivo y su copia por hardlink en las 7 carpetas de `/srv/respaldos-assets/app-inclusion/<fecha>/` (63 rutas). Se comprobó con `zipfile.flag_bits & 1` (solo la bandera de cifrado del encabezado, sin leer contenido): todos los inodos `.zip` encontrados bajo `app-ferias`, `app-inclusion` y `respaldos-assets` (111 inodos únicos) tienen todas sus entradas cifradas. No hay ningún `.zip` en claro en esas rutas hoy.
3. **[V] El notebook conserva en sus snapshots de media los zips en claro de inclusión (ago-oct).** Quedan fuera del shred del servidor y no se ha verificado su estado en el notebook (ver sección 5).
4. **[V] Los zips de ferias se siguen generando en claro cada noche.** El timer temporal `cifrar-zips-ferias-temporal.timer` los cifra a las 02:00, y spatie los crea a las 01:30 (queda una ventana diaria de unos 30 minutos). La descripción del servicio dice «hasta 20-dic o hasta tener clave». Es una exposición vigente, no histórica.
5. **[V] El notebook recibió acceso temporal hoy a los directorios de `app-ferias`, `app-accesos` y otras islas.** El drop-in `/etc/systemd/system/respaldo-graneros.service.d/10-lectura-notebook-temporal.conf` se creó a las 15:52 de hoy y el `ctime` de `/srv/app-ferias` y `/srv/app-accesos` es 15:49:42. Antes de eso, `/srv/app-ferias` era 700 sin el notebook, como indicaron. Hoy el notebook solo recibe ACL de lectura sobre `*.age` de esas islas.

---

## 1. Sistema, propietario y quién podía leer

### Cuentas y pertenencias (`getent group`, `id respaldo-notebook`, `/etc/passwd`)

- Cada grupo `app-<x>` tiene como único miembro por gid primario a su propio usuario `app-<x>`. **[V]**
- `respaldo-notebook` (uid 975) está como miembro suplementario de `app-web`, `app-inclusion`, `app-atencion`, `app-secretos`, `app-analitica`, `app-seguridad`, `app-vault`. **[V]** No es miembro de `app-accesos` ni de `app-ferias`.
- Los grupos `app-accesos` (gid 1012) y `app-ferias` (gid 1014) no tienen miembros adicionales. **[V]**
- `sudoers`: solo `root` y `%wheel`; `wheel` y `adm` sin miembros; `docker` solo `root`. **[V]** No hay cuentas con sudo distintas de root. En el periodo cubierto por `/var/log/secure`, las 2.404 líneas de sudo vienen de `root`; `app-seguridad` aparece 4 veces como invocador.
- Hay un runner de GitHub Actions (`Runner.Listener`) por usuario `app-*` (accesos, atencion, dispositivos, escaneo, ferias, inclusion, inventario, rrhh, seguridad, web). **[V]** Ejecuta con los permisos de cada usuario, de modo que el código de un workflow de ese repo corre como ese usuario. Esto es una capacidad de acceso, no evidencia de lectura.
- Cuenta `deploy` (uid 1002): grupo propio, sin pertenencia a grupos `app-*`. **[V]**

### G1. Volcados `.sql` de registro de accesos (2)

| Dato | Valor |
|---|---|
| Sistema | `app-accesos`, app `registro-accesos-graneros` (repo `plataforma-graneros/registro-accesos-graneros`) |
| Archivo | `registro-accesos-graneros-20261122-141603.sql` (20.730 B) y `...20261204-103500.sql` (24.211 B). Modo 600, dueño `app-accesos` (dato aportado por quien pidió la ficha). |
| Ubicación original | **[I]** `/srv/app-accesos/respaldos/` (ahí quedaron los `.age`; el registro no guarda la ruta). |
| `/srv` | `drwxr-xr-x root:root` **[V]** |
| `/srv/app-accesos` | `drwxr-x---+ app-accesos:app-accesos`. Hoy hay ACL `user:respaldo-notebook:r-x` con `ctime` 2026-12-06 15:49:42. **[V]** Antes de hoy: **[I]** sin ACL del notebook (el `ctime` indica cambio hoy; el informe del notebook nunca listó `app-accesos`, ver sección 5). |
| `/srv/app-accesos/respaldos` | `drwxr-x---+ app-accesos:app-accesos`, ACL `respaldo-notebook:r-x` (`ctime` 15:52:56 de hoy). **[V]** |

Quién podía leer los `.sql`:
- `app-accesos` (dueño, modo 600) y `root`. **[V]** (modo + permisos de directorio)
- Otros: bloqueados por `/srv/app-accesos` (otros `---`). **[V]**
- Grupo `app-accesos`: sin miembros adicionales. **[V]**
- `respaldo-notebook`: **[I]** no. Antes de hoy no tenía ACL (el `ctime` es de hoy), y aun con acceso al directorio el modo 600 le impedía leer el archivo.
- Código de workflow ejecutado por el runner de `app-accesos` (corre como ese usuario). **[I]**, y de hecho el volcado lo generó el paso de respaldo previo a migrar del workflow `imagen-registro-accesos.yml` (línea 466, `mariadb-dump ... --single-transaction --routines --triggers`).

### G2. `manual-pre-*.sql.gz` (6: 5 de app-ferias y 1 de app-web, 2026-11-09)

| Archivo | Sistema/ubicación (donde está hoy el `.age`) |
|---|---|
| `manual-pre-rechazo-2026-11-09_0030`, `manual-pre-compuerta-2026-11-09_0057`, `manual-pre-canal-declaraciones-2026-11-09_0613`, `manual-pre-rut-unico-2026-11-09_0533`, `manual-pre-recordatorio-2026-11-09_0918` | `app-ferias`, `/srv/app-ferias/respaldos/` |
| `manual-pre-ferias-2026-11-09_0932` (1.147.097 B; coincide en tamaño con los volcados diarios de web-graneros) | `app-web`, `/srv/app-web/respaldos/` |

Cadena de directorios (**[V]** salvo indicación):
- Ferias: `/srv` 755 root; `/srv/app-ferias` `drwxr-x---+ app-ferias:app-ferias` con ACL notebook agregada hoy a las 15:49 (antes 700 según quien pidió la ficha; `ctime` de hoy lo es coherente); `/srv/app-ferias/respaldos` `drwxr-x---+` con ACL notebook (15:52:56 de hoy).
- Web: `/srv/app-web` `drwxr-x--- app-web:app-web` (sin ACL, `mtime` 2026-08-22); `/srv/app-web/respaldos` `drwxr-x--- app-web:app-web`.

Quién podía leer:
- Ferias (5): `app-ferias` y `root`. El archivo en 644 (dueño root) tampoco era legible por otros porque `/srv/app-ferias` era 700. Sin miembros de grupo adicionales. `respaldo-notebook` no (sin acceso al directorio hasta hoy). **[V]/[I]** (permisos actuales + `ctime` de hoy).
- Web (1): `app-web` y `root`. `respaldo-notebook` **sí podía recorrer** `/srv/app-web` y `respaldos` (es miembro del grupo `app-web`, dirs `r-x` para el grupo). Pero con modo 600 (dato aportado) no podía leer el archivo. Si hubiera tenido un modo con lectura de grupo, sí. **[V]** (membresía + dirs), **[I]** (modo 600 no verificable, el archivo ya no existe).
- Además, el `rsync` de bd del notebook solo trae `*.age` (ver sección 5).

### G3. `respaldo-limpieza-*.json.gz` (2, app-ferias, 2026-11-10)

`respaldo-limpieza-dup-20261110-143742.json.gz` (2.308 B) y `respaldo-limpieza-20261110-140838.json.gz` (39.650 B). Modo 600, dueño root (dato aportado). Hoy los `.age` están en `/srv/app-ferias/respaldos/` con dueño root, grupo `app-ferias`.
- Lectura: `root`. `app-ferias` solo si era el dueño del archivo, lo que no era (dueño root, 600). El registro no guarda los dueños originales. **[V]/[I]**
- Cadena de directorios: igual que ferias en G2.

### G4. Zips de spatie/laravel-backup en claro (registro: 33 ferias + 9 inclusión + 10 en la carpeta snapshot `2026-11-30`; 107 rutas = 33 + 9 + 65 copias)

**Ferias (33)**: volumen Docker rootless de `app-ferias`
`/srv/app-ferias/.local/share/docker/volumes/ferias-api-graneros_storage/_data/app/private/<nombre del respaldo>/<fecha>.zip` (dos carpetas: «Sistema Boilerplate», «Ferias de Graneros - Municipalidad de Graneros»).

Permisos de la cadena **[V]** (numéricos, `stat`/`getfacl` hoy):

| Ruta | Modo | Dueño |
|---|---|---|
| `/srv` | 755 | root |
| `/srv/app-ferias` | 700 efectivo (hoy ACL notebook `r-x` desde las 15:49 de hoy) | app-ferias |
| `.local` | 711 (ACL `user:respaldo-notebook:---`) | app-ferias |
| `.local/share` | 711 | app-ferias |
| `.../docker` | 710 | app-ferias |
| `.../volumes` | 701 | app-ferias |
| `.../ferias-api-graneros_storage` | 701 | app-ferias |
| `.../_data` y `.../_data/app` | 775 | uid 820977 (subuid del contenedor) |
| `.../_data/app/private` | 700 | uid 820977 |
| carpetas por respaldo y los `.age` actuales | 700 / 600 | uid 820977 |

Lectura: `app-ferias`, `root` y el proceso del contenedor de ferias (uid 820977 en el userns). **[I]** El modo original de los zips no está en el registro; hoy los `.age` que los reemplazan son 600. Ni el grupo `app-ferias` (sin miembros), ni otros, ni el notebook (ACL explícita `---` en `.local`) podían atravesar la cadena. **[V]**

**Inclusión (9 + 1)**: volumen rootless de `app-inclusion`
`/srv/app-inclusion/.local/share/docker/volumes/graneros_storage/_data/app/private/Graneros/<fecha>.zip` (9 zips, 2026-08-30 a 2026-10-26), y en las copias snapshot `/srv/respaldos-assets/app-inclusion/<fecha>/app/private/Graneros/` (10 zips en la carpeta 2026-11-30; el de 2026-09-06 ya no estaba en el volumen vivo, solo en el snapshot).

Cadena en el volumen vivo **[V]**: `/srv/app-inclusion` 750 `app-inclusion:app-inclusion` sin ACL (el grupo incluye al notebook); `.local` 711, `share` 711, `docker` 710 (grupo con `x`), `volumes` y `graneros_storage` **705** (grupo sin permisos), `_data`, `app`, `private` 775 (uid 231153), `private/Graneros` 700.
- Por el volumen vivo: `app-inclusion` + contenedor (uid 231153) + `root`. **El notebook no llega**: `/volumes` es 705 y como el notebook pertenece al grupo `app-inclusion`, se le aplican los bits de grupo (`---`), no los de «otros». **[V]**

Cadena en los snapshots **[V]**: `/srv/respaldos-assets` `drwxr-x---+ root:respaldo-notebook` con ACL `group:respaldo-notebook:r-x`, otros `---` (`ctime` 2026-12-06 02:37:01); `/srv/respaldos-assets/app-inclusion/<fecha>` 755 con ACL notebook `r-x`; `.../app` y `.../app/private` 775 uid 231153 con ACL notebook `r-x`; `.../Graneros` `drwxr-x---+` con ACL notebook `r-x`; los zips remanentes de hoy están en 644 con ACL notebook `r--`.
- Lectura por snapshot: `root`, `respaldo-notebook` (ACL explícita + grupo `respaldo-notebook`) y el uid 231153. Otros: bloqueados porque `/srv/respaldos-assets` es `---` para otros. **[V]** para los zips remanentes; **[I]** que los zips Aug-Oct tenían el mismo modo (misma jerarquía, copiados por el mismo `rsync -a`).
- Hay 65 rutas de copia (hardlinks) de los 10 inodos Aug-Oct: 7 carpetas de snapshot (2026-11-30 a 2026-12-06), retención del servidor `RETENER=7` (`respaldo-assets.sh` línea 22).
- Ferias no está en la lista de snapshots (`respaldo-assets.sh` líneas 105-116: web, atencion, inclusion, seguridad, vault). **[V]**

Resumen de cuentas con capacidad de lectura, por grupo:

| Grupo | Podían leer | No podían (verificado) |
|---|---|---|
| G1 | `app-accesos`, `root` (+ runner de app-accesos como ese usuario) | notebook, otros, `deploy`, demás `app-*` |
| G2 ferias | `app-ferias`, `root` (+ runner de app-ferias) | notebook, otros |
| G2 web | `app-web`, `root` (+ runner de app-web); el notebook solo si el modo daba lectura al grupo (dato aportado: 600, no) | otros |
| G3 | `root` | todos los demás **[I]** |
| G4 ferias | `app-ferias`, `root`, contenedor (uid 820977) | notebook (ACL `---`), otros |
| G4 inclusión (volumen) | `app-inclusion`, `root`, contenedor (uid 231153) | notebook, otros |
| G4 inclusión (snapshots) | `root`, **`respaldo-notebook`**, uid 231153 | otros |

---

## 2. Evidencia de acceso

### 2.1 Desde cuándo hay registros **[V]**

| Fuente | Cubre desde |
|---|---|
| `journalctl --list-boots` | 1 solo boot: 2026-11-24 12:44:56 a 2026-12-06 16:37 (`/var/log/journal` no existe, journal volátil). `journalctl -u sshd`: primera entrada 2026-11-24 12:45:04. |
| `/var/log/secure-20261115` | 2026-11-08 02:43:32 a 11-14 21:22 |
| `/var/log/secure-20261122` | 11-15 02:38 a 11-21 23:58 |
| `/var/log/secure-20261129` | 11-22 00:01 a 11-28 23:58 |
| `/var/log/secure-20261206` | 11-29 00:01 a 12-05 23:59 |
| `/var/log/secure` | 12-06 00:04 a ahora |
| `/var/log/wtmp` | `last` solo registra reinicios desde el 26-oct (reboot 2026-11-22 22:39 es el vigente); `btmp-20261201` solo intentos fallidos |
| `auditd` | activo (pid 846), `lost 0`, pero **"No rules"** y la rotación (5 archivos de 8 MB) solo retiene desde 2026-12-03 08:59:46 |

Rotación de logs: semanal con 4 copias (`logrotate`). **No hay registro de `sshd` ni de `secure` para 2026-10-26 a 2026-11-07 inclusive** (13 días). El periodo pedido (26-oct a 6-dic) queda cubierto solo desde el 8-nov a las 02:43.

### 2.2 Inicios de sesión SSH aceptados, 8-nov a 6-dic (`/var/log/secure*`, solo conteos) **[V]**

Total de líneas «Accepted»: 3.749 (la agrupación sumó 3.748; diferencia de 1 por una línea que mi patrón no capturó).

| Usuario | Origen (IP) | Método | Aceptados | Fechas | Tipo |
|---|---|---|---|---|---|
| `root` | 10.8.0.4 | publickey | 3.200 | 8-nov a 6-dic | cuenta root, VPN (≈110/día, patrón de automatización) **[I]** |
| `root` | 100.88.136.51 | publickey | 377 | 16-nov a 6-dic | cuenta root, Tailscale |
| `root` | 100.70.105.19 | publickey | 84 | solo 23-nov | cuenta root, Tailscale |
| `respaldo-notebook` | 100.96.52.71 | publickey | 87 (3 por día, 8-nov a 6-dic, 29 días) | 8-nov a 6-dic | **cuenta de servicio** (pull del notebook) |

- Cuentas de servicio con ssh: solo `respaldo-notebook`. `deploy` y los usuarios `app-*` (runners) **no** aparecen con ssh aceptado en el periodo cubierto. **[V]**
- Interactivas: solo `root`. No hay sesiones SSH de usuarios que no sean `root` ni `respaldo-notebook`. **[V]** El conteo de `root` no permite distinguir persona de automatización; **[I]** las tres IPs son de VPN/Tailscale.
- Desde 11-24 12:45 el journal de sshd coincide en lo grueso: 1.613 root desde 10.8.0.4, 399 root desde 100.88.136.51, 36 `respaldo-notebook`. **[V]**

### 2.3 Sesiones de usuarios que no son root ni de servicio **[V]**

- `session opened` vía `runuser`/`sudo`/`su`: todas invocadas por `root` (sin invocador visible en las de `runuser`, que son cron/systemd). 0 líneas `login[` (no hay logins de consola) y 0 sudo con `TTY=pts/tty`.
- `lastlog`, últimos 45 días: `root` (4-dic 09:58), `deploy` (**2026-11-06 07:17:33**), los `app-*` (cron/runuser), `app-analitica` etc. **El login de `deploy` del 6-nov cae antes del inicio de `/var/log/secure` (8-nov): no hay registro de su origen.** `lastlog` no guarda la IP. **[V]**
- `mailman` y `respaldo-notebook` aparecen con sesiones `systemd-user`. **[V]**

### 2.4 auditd **[V]**

- `ausearch`/`auditctl`: existe, activo. **No hay reglas** (`auditctl -l` → «No rules»). No se auditan lecturas de archivos en `/srv`. Los tipos de registro retenidos son de sesión y credenciales (`USER_START`, `CRED_ACQ`, etc.), no de acceso a archivos.

---

## 3. Categorías de datos personales por sistema (deducidas del esquema; ningún valor)

**Aviso sobre la fuente:** las migraciones de `ferias-api-graneros` (local, rama `bugfix/minimax-strix-2026-10-27`, tope 2026-11-06) no tienen las de ventas/recordatorios/credenciales; para ferias y web se leyeron también las migraciones desplegadas en `/srv/app-<x>/app|repo/database/migrations` del servidor (solo nombres de columna). Las migraciones de web local (`web-graneros`, `paginaweb-graneros`) no coinciden exactamente con las del servidor (78 en el servidor vs 56-57 locales).

### G1: registro de accesos (`plataforma-graneros/registro-accesos-graneros`, migraciones 2026-09-05 a 2026-10-01)

| Tabla | Columnas | Categoría |
|---|---|---|
| `accesos` | `titular_seudonimo` (char 64, seudónimo), `recurso_ref`, `actor_ref` (**cifrados con `EncryptedSeguro`**), `accion`, `recurso`, `finalidad`, `categorias` (json, nombres de categoría accedida, no datos), `ip_hash` (hash), `ocurrido_en`, `recibido_en`, `hash`, `hash_anterior` | seudonimización de titulares; cadena hash; referencias cifradas; trazabilidad de quién consultó a quién |
| `consultas_accesos` | `titular_seudonimo`, `motivo`, `filas_devueltas`, `consultado_en` | consultas sobre titulares seudonimizados |
| `sistemas_consumidores`, `cadena_cabezas` | nombres de sistemas, hashes | sin datos personales |
| `users` | `name`, `email`, `password` (hash) | identificación y contacto de operadores/funcionarios |
| `sessions` | `ip_address`, `user_agent` | ubicación técnica (IP) |
| `personal_access_tokens` | `name`, `token` (hash), `abilities` | credenciales de API (hash) |

Sin RUT en claro ni salud/biometría/menores en el esquema. Los identificadores de titular están seudonimizados y las referencias cifradas con una clave que no vive en el volcado. **[I]** Tamaño: 20-24 KB, volumen de filas bajo. **[V]**

### G2 ferias (5 volcados de 2026-11-09; esquema desplegado al 9-nov)

| Tabla | Columnas | Categoría |
|---|---|---|
| `users` | `name`, `email`, `direccion`, `latitud`, `longitud`, `password` (hash), más campos de MFA | identificación, contacto y ubicación de operadores |
| `voucher_envios` | `feria_id`, `inscripcion_id`, `destinatario_hash` (hash), `destinatario_mascara`, `disparado_por_nombre`, `disparado_por_uid_hash`, `folio`, `asignacion_clave`, `rechazo_clave`, `smtp_message_id`, `estado` | contacto enmascarado o hasheado de postulantes; referencias a inscripciones que viven en Firebase; nombre del funcionario que disparó |
| `recordatorio_envios` | `feria_id`, `inscripcion_id`, `fecha_feria`, `destinatario_mascara`, `estado` | contacto enmascarado |
| `exportaciones` | `user_id`, `tipo`, `feria_id`, `archivo`, `filas`, `sha256` | metadatos de exportaciones |
| `firebase_identities` | `firebase_project_id`, `firebase_uid`, `last_seen_at` | identificador de cuenta Firebase |
| `personas` (scaffold) | `nombre_completo`, `nombres`, `apellidos`, `tipo_documento`, `nro_documento`, `telefono`, `email`, `fecha_nacimiento`, `direccion` | identificación, contacto, fecha de nacimiento, domicilio. **[I]** estructura de scaffold; no se sabe si hay filas |
| `activity_log` | `properties` (json), `causer`, `subject` | bitácora de acciones y de accesos; los correos de ingresos fallidos se seudonimizaron en la migración 2026-10-29 |
| `sessions` | `ip_address`, `user_agent` | IP |
| `textos_formulario_versiones`, `plantillas_correo_versiones`, `recordatorio_ferias` | textos y plantillas | sin datos personales |

Datos de postulantes (RUT, teléfono, correo en claro) **no están en la base MariaDB** según el esquema: las inscripciones viven en Firebase. **[I]** El tamaño del volcado `recordatorio` (743 KB frente a 54 KB de los otros cuatro) indica más volumen de filas, pero sin abrirlo no se puede saber de qué tabla. Tampoco el esquema de la rama local cubre esa versión. **[V]** de los tamaños, **[I]** de lo demás.

### G2 web (`manual-pre-ferias-2026-11-09_0932`; 55 tablas en el esquema al 9-nov)

| Tabla | Columnas | Categoría |
|---|---|---|
| `personas` | `nombre_completo`, `nombres`, `apellidos`, `tipo_documento`, `nro_documento`(+`_norm`), `documento_acreditado`, `telefono`(+`_norm`), `email`, `origen` | identificación (RUT/documento), contacto |
| `prestamos` | `solicitante`, `fecha_prestamo`, `fecha_devolucion`, `estado` (vinculado a `personas` por la migración `agregar_persona_a_los_modulos_con_datos_personales`) | préstamo de implementos a personas |
| `contactos` | `nombre`, `telefono`, `url_imagen` | contacto, imagen |
| `concejales` | `nombre`, `cargo` | funcionarios/autoridades (datos públicos) |
| `departamentos` | `nombre`, `telefono`, `correo`, `direccion` | contacto institucional |
| `users` | `name`, `email`, `direccion`, `latitud`, `longitud`, `password` (hash), MFA (`passkeys.credential_id`, códigos de recuperación) | operadores |
| `auditoria_heredada` | `ip_huella` | IP (huella) |
| `sessions` | `ip_address`, `user_agent` | IP |
| `contacto_del_sitio`, `museo_config` | clave/valor, `direccion`, `telefono`, `email` | contacto institucional |

Sin salud, discapacidad, biometría ni datos de menores en el esquema de web. **[I]**

### G3: limpieza de ferias (`respaldo-limpieza-*.json.gz`, 2026-11-10)

JSON de respaldo de una limpieza de duplicados; el contenido no se puede deducir del esquema. **[Lo que no se puede saber]** Por el nombre («dup») y la fecha **[I]** se refiere a registros de ferias; tamaño 2,3 KB y 39,6 KB.

### G4 ferias (zips de spatie 2026-10-26 a 2026-12-06)

Contenido: dump de la base + archivos del proyecto. **[I]** Según `config/backup.php` (commit `ea4e7a7`, 2026-10-23) la inclusión es `base_path()` completo con exclusiones solo de `vendor`, `node_modules` y `storage/framework`. Es decir, **el zip arrastraba el árbol de la app, y por tanto probablemente el `.env` con credenciales** (Firebase, base de datos, correo, etc.) además del dump. No se verificó porque los zips ya no existen. Categorías de datos personales del dump: las de ferias arriba (incluye `voucher_envios`, `recordatorio_envios`, `credenciales_de_correccion` con `credencial_hash` hasheado). El spatie de ferias corre sin `BACKUP_ARCHIVE_PASSWORD` (nota del registro).

### G4 inclusión (zips de spatie 2026-08-30 a 2026-10-26; sistema `discapacidad-graneros`)

Esquema (migraciones locales al 2026-10-26, 24 tablas) y categorías:

| Tabla | Columnas | Categoría |
|---|---|---|
| `personas` | `nro_documento`, `nombres`, `apellidos`, `fecha_nacimiento`, `sexo`, `telefono`, `email`, `direccion`, `sector`, `latitud`, `longitud`, `nombre_tutor`, `tutor_id`, `consentimiento_path`, `fecha_registro` | identificación (RUT), contacto, ubicación (domicilio, coordenadas, sector), sexo, fecha de nacimiento; tutor (posibles menores o personas dependientes) |
| `persona_discapacidades` | `tipo_discapacidad_id`, `credencial_senadis`, `credencial_vencimiento`, `certificado_medico`, `descripcion` (cifrada con `EncryptedSeguro`), `pension_basica_solidaria`, `programa_social_id`, `credencial_senadis_path`, `certificado_medico_path`, `firma_path`, `consentimiento_verbal` | **salud/discapacidad**, **situación social** (PBS, programa social), imagen/firma (rutas a documentos) |
| `persona_discapacidad_ayudas` | `ayuda_tecnica_id` | salud (ayudas técnicas) |
| `tutores` | `nombre`, `rut`, `telefono` | identificación y contacto de tutores/cuidadores |
| `atenciones`, `citas` | `fecha`, `hora`, `estado`, `funcionario`, `profesional`, `motivo`, `motivo_cierre`, `observaciones` | atención y citas (motivo y observaciones pueden ser salud) |
| `persona_lookups` | `rut_buscado`, `rut_buscado_norm`, `ip_address`, `found` | RUT consultado, IP |
| `users` | `name`, `email`, `rut`, `password` (hash) | funcionarios |
| `sso_sessions`, `sessions`, `notifications`, `accesos_pendientes`, `activity_log` | sesión, IP, carga/errores | técnico |

Biometría (huella/rostro): el esquema no tiene columnas de ese tipo. La `firma_path` y los `*_path` son rutas, no contenido; los documentos viven en `storage/app/sensibles` / `storage/app/private`, **excluidos del zip por el commit `db91b7b` (2026-10-24) del repo**: «el árbol sensible queda fuera». Antes de ese commit el respaldo tomaba el proyecto entero, `.env` y los documentos sensibles incluidos (según el propio mensaje y comentario del commit). **[V]** (repo) / **[I]** (a qué fecha se desplegó). Los 9 zips (2026-08-30 a 2026-10-26) miden 13 KB cada uno, casi constante (12.977 a 13.276 B), lo que **[I]** indica poco volumen de filas y que no incluían documentos sensibles voluminosos. No se pudo comprobar.

---

## 4. Fechas de creación, cifrado y shred

| Grupo | Archivo más antiguo (nombre/registro) | Cifrado (mtime `.age` / registro) | Shred: cota inferior (mtime del directorio) |
|---|---|---|---|
| G1 | `registro-accesos-graneros-20261122-141603.sql` (creado 2026-11-22 14:16:03; el mtime de `/srv/app-accesos` también es 11-22 14:16:03) | 2026-12-06 15:52:23 -03 | `/srv/app-accesos/respaldos` mtime 15:52:23 |
| G2 | `manual-pre-rechazo-2026-11-09_0030` (2026-11-09 00:30); los demás entre 00:57 y 09:32 el mismo día | 2026-12-06 15:52:23 a 15:52:24 | `/srv/app-ferias/respaldos` y `/srv/app-web/respaldos` mtime 15:52:24 |
| G3 | `respaldo-limpieza-20261110-140838` (2026-11-10 14:08:38) | 2026-12-06 15:52:24 | `/srv/app-ferias/respaldos` mtime 15:52:24 |
| G4 ferias | `2026-10-26-13-41-44.zip` (carpeta «Sistema Boilerplate») | 2026-12-06T16:20:31 | carpetas de respaldo mtime 16:20:32 a 16:20:34 |
| G4 inclusión (volumen) | `2026-08-30-01-30-05.zip` | 2026-12-06T16:20:31/32 | `.../Graneros` mtime 16:20:35 |
| G4 inclusión (snapshots) | idem (`2026-08-30-01-30-05.zip`; la primera copia en el snapshot más antiguo disponible `2026-11-30`) | 2026-12-06T16:20:31 | `.../2026-11-30/.../Graneros` y `.../2026-12-06/.../Graneros` mtime 16:20:32 |

- **[V]** El registro dice «cifrado y borrado... ejecutado por dev-9e... autorizado por César (6-dic-2026)»: «borrados con shred: 52 inodos, 107 rutas (incluye copias en respaldos-assets)». No hay hora de shred explícita. El mtime de directorio es la última modificación (creación del `.age` o unlink) y es una cota inferior, no la hora exacta de cada shred.
- Registro modificado por última vez: 2026-12-06 16:40:23.

Periodo de existencia en claro (solo cota por nombres de archivo): G1 desde 2026-11-22 (14 días el primero) y 2026-12-04; G2 desde 2026-11-09 (27 días); G3 desde 2026-11-10 (26 días); G4 ferias desde 2026-10-26 (41 días); G4 inclusión desde 2026-08-30 (98 días).

---

## 5. Copias previas fuera del servidor

### 5.1 Notebook (`respaldo-notebook`, 100.96.52.71) **[V]**

- Trae por `rsync` (de `respaldo-pull.sh`, líneas 55-64): solo `/srv/*/respaldos/*.age` y `/srv/respaldos-externos/*/*.age` (bd); `respaldos-assets` completo con `rsync -aH --delete` (media) y retención por número de snapshots.
- Informe `/srv/estado-notebook/informe-2026-12-06.txt` (07:31): «Almacén cifrado: montado y en uso» (LUKS; `preparar-almacen-luks.sh` crea un contenedor LUKS con frase de paso); «Último pull de media: 2026-12-06T05:41:39-03:00»; 16 snapshots de media; `app-inclusion` 536 KB en media; `app-atencion`, `app-seguridad`, `app-vault`, `app-web` también; 98-100 copias de bd por isla; 692 volcados, 886 MB; almacén 9,6 GB de 118 GB.
- Pull de media de cada día entre 2026-11-21 y 2026-12-06 (16 informes, entre 05:33 y 05:49 todos los días). Los informes anteriores al 21-nov no están en el servidor.
- «Último pull de bd: 2026-10-01T05:12:17-03:00» se mantiene fijo en todos los informes mientras las copias más nuevas son del 6-dic: **inconsistencia del informe**; el campo parece no actualizarse. **[V]** del hecho, **[I]** del motivo.
- El notebook entra por SSH 3 veces al día (8-nov a 6-dic). **[V]**

Por grupo:

| Grupo | ¿Pudo salir al notebook? | Razón |
|---|---|---|
| G1 (`.sql` accesos) | **No** según lo verificable. | No es `.age`; `/srv/app-accesos` no era accesible antes de hoy; el informe del notebook nunca listó `app-accesos`. Hoy se le dio lectura de los `.age` y el próximo pull traerá los `.age` de G1-G3. |
| G2/G3 ferias | **No** | Mismo razonamiento (no listado en el informe; `/srv/app-ferias` 700; filtro `*.age`). |
| G2 web (`.sql.gz`) | **No** | El filtro solo trae `*.age`, aunque el notebook podía recorrer el directorio. |
| G4 ferias | **No** | Ferias no está en la lista de snapshots de `respaldo-assets.sh` ni en el informe del notebook. |
| G4 inclusión | **Sí, probable** | El snapshot diario (02:37) incluye `graneros_storage` y los zips de ago-oct (10 inodos) estaban en cada snapshot desde que existen; el notebook trae `respaldos-assets` completo con `-aH`. Mínimo desde el pull del 2026-11-21 (el informe más antiguo disponible), cada día hasta el 6-dic. En el notebook hay hasta 16 snapshots que contienen los zips; los zips en el notebook **no** se han shredded desde el servidor. **[V]** del mecanismo y del informe; **[I]** de que esos zips concretos estén en el notebook (no se inspeccionó el notebook). |

### 5.2 Otras copias externas

- `/root/.r2-graneros.env` no existe (confirmado). `rclone` está instalado (`/usr/local/bin/rclone`) pero `/root/.config/rclone/` está vacío (sin remotos configurados). **[V]**
- `respaldo-graneros.sh` solo sube a R2 «si existe `/root/.r2-graneros.env`» (líneas 14 y 28-104). **[V]** Sin ese archivo no sube.
- Sin `restic`, `borg`, `aws`, `s3cmd` ni destinos de `rsync` salientes en `/usr/local/sbin/*.sh`; sin `rclone` en el crontab de root; cPanel/Comet: `/backup` vacío, `/var/cpanel/backups` vacío, `/var/log/comet_backup_jobs_helper.log` de 0 B (el cron `backup_jobs_helper` corre cada 5 min sin salida). **[V]**
- Los workflows de CI (`imagen-registro-accesos.yml`, `ci.yml`) hacen el volcado en el servidor y no lo suben como artifact (el único `upload-artifact` visible es `playwright-report` y solo si falla el E2E). **[V]**
- Sin conexiones salientes persistentes inspeccionadas (se listaron 99 conexiones TCP ESTABLISHED, solo conteo). **[V]**

---

## 6. Lo que no se puede saber

1. **Accesos de `root` a los archivos.** `root` entra por clave desde 3 orígenes y no hay forma de saber qué leyó. `auditd` activo sin reglas: no hay registro de lecturas en `/srv`.
2. **Lecturas locales de `app-*`** (runners, contenedores, procesos propios) sobre sus propios archivos: no quedan registros por archivo.
3. **Periodo 2026-10-26 a 2026-11-07**: sin `secure` ni journal de ssh (rotación semanal con 4 copias y journal volátil desde el reinicio del 11-24). Incluye el login de `deploy` del 6-nov (07:17:33, `lastlog`), sin origen conocido.
4. **Qué contenía realmente cada archivo** (filas, tablas, si un zip llevaba `.env`): no se abrió nada y ya no existen. Todo lo de la sección 3 es deducción de esquema y configuración.
5. **Modos y dueños originales** de cada archivo: el registro solo guarda ruta (parcial), tamaño y sha256 del `.age`. Los modos que aparecen se tomaron de lo informado por quien pidió la ficha.
6. **Estado del notebook** (si realmente conserva los zips de inclusión, quién lo usa, si la frase LUKS se comparte): solo se vio su informe de estado en el servidor y el script de preparación. El almacén LUKS se declara en los scripts y en el informe («Almacén cifrado: montado y en uso»), no se comprobó el disco.
7. **Si los zips en claro de ferias o los `.sql` fueron copiados por alguien manualmente** (scp, descarga desde otra sesión): nada en el servidor lo registra para antes del 8-nov, y para después solo hay conteos de login.
8. **Si el conjunto de IPs de `root` corresponde a una persona o a automatización:** solo hay conteos, sin atribución.
9. **Contenido de los volcados de ferias del 9-nov** (en especial `recordatorio`, 743 KB) y de `respaldo-limpieza-*.json.gz`.
10. **Si los zips de ferias que se sigan generando antes de que corra el timer de las 02:00** quedan expuestos esa ventana (a quién): no se evaluó más allá de los permisos de la cadena (lectura solo por `app-ferias` y `root`).

## Decisiones de César (6-dic, vía Cerebro)
- Ferias: se rotan todas las credenciales (BD, terceros regenerables por el municipio y APP_KEY con `APP_PREVIOUS_KEYS` y recifrado), con respaldo previo, en el despliegue del plan de ferias. `.env` y otros secretos quedan excluidos del respaldo de spatie. Los valores nuevos van a sops por stdin. Las credenciales de proveedores externos quedan como tarea de César.
- Notebook: los zips de inclusión de ago-oct que ya están en el notebook (cifrado LUKS) **no se borran ahora: rotan solos**. Esto se aparta de la recomendación de eliminarlos de la ficha de incidente evaluado.
- Login de `deploy` del 6-nov 07:17: César lo reconoce como suyo (despliegue). **Acceso autorizado**; la reserva queda cerrada. Estado para Jurídica: **no notificable**.

## Ampliación (6-dic, tarde): volcados en claro que el primer barrido no vio
- El inventario de los planes de volcado encontró `.sql` en claro en `repo/respaldos` de cada isla (fuera de `~/respaldos`): **39 en `/srv/app-seguridad/repo/respaldos`** (3,5 GB, incluido un `pre-release-*.sql` que ninguna poda alcanzaba) y **15 en `/srv/app-dispositivos/repo/respaldos`**, además de `desarrollom_web.sql` en `/root/pre-cpanel-off/` y `/root/respaldo-desarrollom-20260822/` (sitio antiguo de cPanel).
- Permisos: 38 en 600 y 1 en 644 en seguridad (legible por cualquier usuario local del VPS), 15 en 600 en dispositivos, 644 en `/root` (protegidos por `/root` 550).
- **Acción (autorización de César vía Cerebro):** 56 archivos cifrados con age (misma clave pública de `lib-respaldo.sh`), verificada la cabecera, 600 con el mismo dueño, y los originales borrados con `shred -u`. 0 fallos; 0 volcados en claro en esas carpetas. Registro (nombre, tamaño, sha256 del `.age`, fecha) en `registro-cifrado-volcados-20261206.txt` (segunda tanda). No se abrió ningún volcado.
- **Efecto en la vuelta atrás:** los despliegues de seguridad y dispositivos restauraban desde `.sql` en claro; ahora restaurar exige la clave privada de César. Lo resuelven los planes `volcado-previo-cifrado` (en sellado).
- **Queda para el jueves (solo listado):** `/root/respaldo-desarrollom-20260822/desarrollom-home.tar.gz` (82 MB, home completo del sitio antiguo; puede contener datos y credenciales) y archivos de configuración de cPanel en `/root/pre-cpanel-off/2026-08-24/`.
- Ferias: la clave de respaldo cargada en `.env.host` no llega al worker (la app lee `./.env`); el timer de las 02:00 sigue cifrando los zips y ya no vence el 20-dic.
