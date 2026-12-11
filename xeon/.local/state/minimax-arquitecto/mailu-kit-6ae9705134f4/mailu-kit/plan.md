# Plan: kit `hefesto-correo-mailu` al estado de cierre del Grupo A

Repo: `hefesto-correo-mailu` (Mailu 2024.06.64) · worktree `~/ai-worktrees/mailu-kit` · rama `feature/minimax-mailu-kit`.
Base: `d5373fe` (`plan/mailu-compose-valid`).

## Datos de cliente: no

Objetivo compacto: *el kit no tiene `deploy/` con compose y
`.env.example`; falta el contrato backup/restore/check probado, la entrada de catálogo y el estado de despliegue*.

Contexto: `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md` → «Grupo A» y
`~/Dev/reports/personal/patrones-kit-grupo-a.md` (los cinco puntos, las reglas de TLS/restore/tar/firma/gitleaks/Coolify
y los bugs que solo aparecen en el ensayo real). **Este kit maneja correo de vecinos**: credenciales, correos y
adjuntos son datos personales (Ley 21.719). El respaldo no puede quedar en claro y el token del correo no puede ir en
el repo ni en los logs.

## Diagnóstico (medido sobre `d5373fe` en el worktree)

Falta (los cinco puntos):
- `deploy/compose.yaml` · `deploy/.env.example` · `deploy/README.md`: **no existen** (no hay directorio `deploy/`).
- `scripts/backup.py` · `scripts/check_backup.py` · `scripts/restore.py`: **no existen**.
- `catalogo.yaml`: **no existe**. `VALIDACION.txt`: **no existe**.
- `tests/receta.bats` · `tests/ensayo-restauracion.sh`: **no existen**.
- Estado de despliegue en Coolify: **sin registro** (no hay `scripts/estado-coolify.sh` ni `docs/COOLIFY.md`).

Existe y hay que corregir, no reescribir:
- `compose.yaml` (raíz): 8 servicios (`front resolver admin imap smtp antispam webmail redis`), 8 volúmenes
  (`certs data dkim mail mailqueue filter webmail redis`), red `default` con `subnet: ${SUBNET:-192.168.203.0/24}`
  (`compose.yaml:345`) y `ipv4_address: ${RESOLVER_IP:-192.168.203.9}` (`compose.yaml:139`). Es el **compose canónico**:
  la receta de `deploy/` lo referencia, no lo copia.
- `compose.yaml:90-92` y el resto: `env_file: - .env` → el `.env` se resuelve **respecto del compose que lo declara**.
- `compose.yaml:307`: bind `./config/overrides/${WEBMAIL:-roundcube}:/overrides:ro` → rutas relativas a la raíz del repo.
- `.env.example` (raíz): 52 variables; las sensibles ya van vacías (las líneas 37, 96, 167 y 259-261).
- **Defecto 1 (`.env.example:88`)**: `WEBMAIL=webmail` con el comentario «Subdominio del webmail». En Mailu `WEBMAIL` es
  el **tipo** de webmail (`roundcube`/`snappymail`/`none`; `ghcr.io/mailu/admin:2024.06.64 → /app/mailu/configuration.py:69`
  y `compose.yaml:307`), no un subdominio. Con ese valor el bind apunta a `config/overrides/webmail`, que no existe.
- **Defecto 2 (`scripts/backup-mailu.sh:225`, `scripts/restore-mailu.sh:203,215`)**: ambos leen
  `docker volume inspect -f '{{ .Mountpoint }}'` y hacen `ls -A` sobre `/var/lib/docker/volumes`, que es de root: sin
  root el volumen del correo se ve vacío y el respaldo aborta (`backup-mailu.sh:241-242`).
- **Defecto 3 (`scripts/backup-mailu.sh:95`)**: `relanzar_servicios` ejecuta `docker compose up -d` → levanta el stack
  completo y **publica el puerto 25**.
- **Defecto 4 (`scripts/backup-mailu.sh:197`)**: sonda `exec 3<>/dev/tcp/mx.gmail.com/25` → salida a la red en cada respaldo.
- **Defecto 5**: el contrato normativo del propio repo (`docs/CONTRATO-RESPALDO.md:10-31,44-45`) exige
  `scripts/backup.py` (o `respaldar.sh`), `data.tar.gz`, `SHA256SUMS`, `manifest.json` con las cinco claves
  (`software version database sha256 status`), `status=completed`, script de **verificación**, `--confirmar` explícito,
  destino vacío validado y **auditoría append-only**. El kit actual solo tiene `SHA256SUMS` + `manifiesto.txt` +
  `.completo`: no cumple su propio contrato.
- `.github/workflows/ci.yml:37-50`: ya renderiza el compose, pasa shellcheck a `scripts/*.sh`, corre `bats tests/` y
  gitleaks. Faltan: el render de `deploy/`, `bash -n`/`shellcheck` de `tests/*.sh` y `python3 -m py_compile scripts/*.py`.

Comprobado en este host (no es hipótesis):
- `docker compose` v5.8.0 resuelve `include: - ../compose.yaml` **con el directorio de proyecto = `deploy/`**; el
  `env_file: .env` y los binds `./config/...` del compose incluido se resuelven **respecto del compose incluido** (la
  raíz del repo). Con `--project-directory <raíz>` el `include` se busca fuera del repo y falla.
- El compose incluido **no** aporta su `name:`: el nombre del proyecto sale de `COMPOSE_PROJECT_NAME` (del `.env`) o del
  directorio de proyecto (`deploy` → todos los kits compartirían `deploy_mail`). **`COMPOSE_PROJECT_NAME` es obligatorio.**
- Línea base de las 7 rutas de volumen leída de las imágenes (`docker run --rm --pull=never --network none`): **vacías**
  en `/certs`, `/data`, `/dkim`, `/mail`, `/queue`, `/var/lib/rspamd` y `/data` (webmail). Se lee de la imagen, no de una
  lista fija.
- Imágenes ya presentes en el host: `ghcr.io/mailu/{admin,nginx,unbound,dovecot,postfix,rspamd,webmail}:2024.06.64` y
  `redis:7.2.16-alpine@sha256:29e8589c…`. Disco: 4,2 GB libres.
- `age`/`age-keygen` disponibles en `~/.local/bin`.

## Nota de sellado (por qué se sella sin crítica)

9-dic-2026: la cadena de críticos (`copilot → deepseek → opus`) no tiene a nadie disponible en esta sesión:
`copilot` no resuelve cuenta para esta ruta (`sin-entidad`), `deepseek` respondió **HTTP 402 sin saldo** y `opus` está
vetado en la sesión MiniMax (`sesion-minimax`). Se sella con `ARQ_CRITICA_PLAN=0`, que es la vía que el propio método
contempla ("si no hay crítico disponible, sella con `ARQ_CRITICA_PLAN=0` y deja el porqué escrito en el plan"). La
revisión del diff la da después la cadena de `revisar`.

## Patrones de diseño (Refactoring Guru)

**No.** El trabajo es configuración de despliegue (compose), scripts de operación (respaldo/restauración) y una entrada
YAML: no hay jerarquías ni variantes de comportamiento en código propio que un patrón ordene. El módulo compartido
`respaldo_contrato.py` (copiado byte a byte del contrato común ya cerrado en los kits del Grupo A) es la reutilización
que corresponde, no un patrón de diseño.

## Docker permitido

Solo para la Tarea 3 (`tests/ensayo-restauracion.sh`) y para renders `docker compose … config` (que no levantan nada):

- El ensayo se ejecuta **únicamente** así:
  `/home/cesar/bin/carga-segura ensayo-hefesto-correo-mailu -- bash tests/ensayo-restauracion.sh`.
- Contenedores, red y volúmenes **propios y efímeros**, nombre con `ensayo-mailu-$$` y `ensayo-mailu-$$_*`, borrados en el
  `trap`. Nunca `docker ps -a`/`rm`/`stop`/`prune`/`volume prune` sobre recursos ajenos.
- **Nunca `docker compose up`**: publicaría el puerto 25 y levantaría los 8 servicios. Solo `docker compose run --rm
  --no-deps` y `docker run --rm`.
- Imágenes: solo las de Mailu ya presentes en el host, siempre con `--pull=never`; **sin descargas durante el ensayo**. Si
  falta una imagen, el ensayo falla con un mensaje explícito (no descarga nada).
- `.env` sintético generado al vuelo y clave `age` desechable en el temporal. **Nunca** se lee, imprime ni copia un
  `.env` real; nunca se imprime un token.
- Subred de Docker: el ensayo **elige un segmento /24 libre** (comprueba las redes Docker y las rutas del kernel, sin
  tocar redes ajenas) para no provocar `Pool overlaps`.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni subir el cupo de carga-segura.

## Tarea 1: receta de despliegue única y su índice de variables

Archivos: `deploy/compose.yaml` (crear), `deploy/.env.example` (crear), `deploy/README.md` (crear),
`tests/receta.bats` (crear), `.env.example` (corregir la línea 88: `WEBMAIL=roundcube`).

- `deploy/compose.yaml` es la **única** receta: dos líneas útiles que incluyen el compose canónico de la raíz
  (`include:` + `- ../compose.yaml`). **No** se copia el compose: su `env_file: .env` y sus binds `./config/overrides/…`
  se resuelven respecto al compose que los declara (la raíz del repo); una copia en `deploy/` apuntaría a
  `deploy/config/…` y a `deploy/.env`, y no habría una sola fuente de verdad.
- El directorio de proyecto es `deploy/` y el `.env` real vive en la **raíz del repo** (allí lo resuelve el compose
  incluido). `COMPOSE_PROJECT_NAME` es **obligatorio** (con el nombre del directorio el proyecto se llamaría `deploy` y
  sus volúmenes chocarían con los de otro kit).
- `deploy/.env.example` es un **índice de nombres**: las 52 variables de la raíz, **todas con valor vacío** y sin un solo
  valor real. Documenta en la cabecera que **no** es una plantilla para copiar tal cual: Mailu convierte a número
  `AUTH_RATELIMIT_IP_V4_MASK`, `AUTH_RATELIMIT_IP_V6_MASK`, `AUTH_RATELIMIT_EXEMPTION_LENGTH`, `MESSAGE_SIZE_LIMIT` y
  compañía (`ghcr.io/mailu/admin:2024.06.64 → /app/mailu/configuration.py`, `int(self.config[…])`), y un valor vacío
  hace que el panel no arranque; el punto de partida es el `.env.example` de la raíz (que ya trae los valores por defecto
  verificados de Mailu) y de ahí se sacan los secretos.
- `deploy/README.md`: orden de instalación (DNS → secretos → recurso Compose → dominio → alta del primer buzón), qué se
  respalda y cada cuánto, cómo se restaura, qué pasos quedan manuales, la advertencia del puerto 25 (SPF/DKIM/DMARC/PTR
  o la IP entra en listas negras), el aviso de que la red interna debe ser un segmento libre, y que el `include` exige
  `--project-directory deploy`.
- Corrección del defecto 1: `.env.example:88` pasa a `WEBMAIL=roundcube` (el tipo de webmail, y el directorio
  `config/overrides/roundcube/` existe), con el comentario corregido.

Tests (`tests/receta.bats`, bats):
1. `deploy/compose.yaml` incluye el compose canónico: existe el fichero, `grep -qxE '[[:space:]]*-[[:space:]]*\.\./compose\.yaml'`
   y no tiene más de dos líneas con contenido.
2. **El render de `deploy/compose.yaml` es idéntico al del compose canónico de la raíz** (prueba `cmp`): se renderizan
   los dos en JSON (`config --format json`), se quitan las claves de extensión `x-*` y se comparan con `cmp`. Es la
   atadura real: la receta de `deploy/` no puede desviarse del compose que se despliega.
3. `deploy/.env.example` **solo declara nombres**: `grep -nE '^[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]'` no devuelve nada.
4. `deploy/.env.example` declara **las 52** variables de `.env.example` de la raíz, cada una `^NOMBRE=$`.
5. `.env.example` de la raíz ya no dice `WEBMAIL=webmail` (defecto 1 cerrado).
6. El compose efectivo renderiza limpio: `docker compose --project-directory deploy -f deploy/compose.yaml --env-file
   <.env con los vacíos cambiados a un valor de prueba> config -q` sale 0.

Verificación:
`bash $S/verificar.sh mailu-kit 1 'bats tests/receta.bats'` → sale 0.

## Tarea 2: contrato de respaldo y restauración en Python, probado

Archivos: `scripts/respaldo_contrato.py` (copiar **byte a byte** del módulo común ya cerrado en los kits del Grupo A:
`git -C ~/Dev/personal/mvp/hefesto-wiki-bookstack-mariadb show HEAD:scripts/respaldo_contrato.py`), `scripts/backup.py`,
`scripts/check_backup.py`, `scripts/restore.py` (crear), `tests/stubs/docker` (crear), `tests/ayudante.bash`
(reescribir para este kit), `tests/backup_restore.bats` (reescribir), `scripts/backup-mailu.sh` y
`scripts/restore-mailu.sh` (retirar: sus cuatro defectos y el formato que producen no lo que exige
`docs/CONTRATO-RESPALDO.md`; dejar dos contratos distintos en el mismo kit es una trampa para el operador),
`README.md` y `docs/05-RESPALDOS-Y-RESTAURACION.md` (actualizar las referencias a los scripts retirados).

El contrato (el del propio repo, `docs/CONTRATO-RESPALDO.md`):
- `scripts/backup.py`: **7 volúmenes** (`mail data dkim certs mailqueue filter webmail`; `redis` no se respalda: es
  efímero). Cada volumen se empaqueta **dentro de un contenedor** (`docker compose run --rm --no-deps -T --user 0
  --entrypoint tar <servicio> -czf - -C <ruta> .`), nunca leyendo el `Mountpoint` del host (defecto 2). **Todo** el
  contenido de volumen sale **cifrado con `age`** (`<volumen>.tar.gz.age`): el correo de los vecinos, los adjuntos, las
  claves DKIM, las claves TLS y la base del panel son datos personales o secretos (Ley 21.719). Sin receptor `age`
  (`AGE_RECIPIENT`/`SOPS_AGE_RECIPIENT`) el respaldo **aborta con código 5**: no hay modo degradado en claro. El `.env`
  sale solo como `env.vars` (nombres) y `env.age` (cifrado) mediante el módulo común; se copia el `compose.yaml`;
  `manifest.json` con `software=hefesto-correo-mailu`, `version=2024.06.64`, `database=sqlite`, `sha256` de cada artefacto
  y `status=completed` (si algo falla, `status=failed` y no se restaura).
- `scripts/check_backup.py`: 0 íntegro · 1 uso · 2 manifiesto/sha256 inválido · 4 secreto o tar en claro dentro del
  respaldo. Rechaza además cualquier `.tar.gz` en claro y cualquier `.env` en claro.
- `scripts/restore.py`: sin `--confirmar CONFIRMAR_RESTAURACION` no escribe nada (código 3); `--dry-run` simula; con
  `--confirmar` valida **los sha256 antes de escribir**, valida **los miembros del tar** (solo ficheros y directorios
  regulares: symlink, hard link, nodo de dispositivo y FIFO se rechazan, código 2), exige que el **destino esté vacío**
  — comparando contra la **línea base de la imagen** leída con `docker run --rm --pull=never --network none`, nunca contra
  una lista fija, porque Docker repuebla el volumen con lo de la imagen y la restauración abortaría siempre en
  producción —, rechaza el destino ocupado con **código 5** dejando el **aborto auditado**, escribe con
  `O_EXCL|O_NOFOLLOW` (no sigue symlinks, no sobrescribe), deja `restore-report.json` y el registro append-only
  `logs/restore.log` (solo nombres, origen, destino y resultado; nunca valores de secretos).

Tests (`tests/backup_restore.bats` con **Docker simulado** por `tests/stubs/docker`: ningún contenedor, volumen ni dato
real; el ensayo con Docker de verdad está en la Tarea 3):
1. el respaldo genera `manifest.json` con las cinco claves y `status=completed`;
2. el respaldo deja los 7 `.tar.gz.age` y **ningún** `.tar.gz` en claro, ni `.env`, ni `env.vars` con valores;
3. sin receptor `age` el respaldo aborta con 5 y **no deja nada**;
4. `check_backup` acepta el respaldo íntegro (0);
5. `check_backup` rechaza un artefacto alterado (2);
6. `check_backup` rechaza un `.env` en claro (4) y un `.tar.gz` en claro (4);
7. `check_backup` rechaza `status != completed` (2);
8. `restore --dry-run` no escribe nada (0, sin `restore-report.json` ni `logs/`);
9. `restore` sin `--confirmar` no restaura (3);
10. `restore --confirmar` restaura y deja `restore-report.json` y `logs/restore.log` (0);
11. `restore` aborta con 5 si el destino tiene contenido que no es línea base, y el aborto queda auditado;
12. `restore` acepta un destino que solo tiene la línea base de la imagen;
13. `restore` rechaza un tar con un enlace simbólico (2) y uno con un nodo de dispositivo (2);
14. `restore` no escribe el informe **a través** de un enlace simbólico.

Verificación:
`bash $S/verificar.sh mailu-kit 2 'bats tests/backup_restore.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Tarea 3: ensayo real de respaldo y restauración (Docker de verdad)

Archivo: `tests/ensayo-restauracion.sh` (crear).

- Trabaja en una **copia temporal** del kit (sin `.git`, sin `.env` real), con `.env` sintético
  (`COMPOSE_PROJECT_NAME=ensayo-mailu-$$`, `SUBNET`/`RESOLVER_IP` de un `/24` libre elegido entre las redes Docker y las
  rutas del kernel) y una clave `age` desechable.
- Crea los 7 volúmenes del proyecto de ensayo y **siembra** en cada uno un archivo testigo; en `data` siembra además un
  `main.db` SQLite sintético con una tabla `testigo` y **1 fila** (el esquema es sintético: el panel de Mailu no corre).
- Ejecuta `python3 scripts/backup.py` (el real) y comprueba el `manifest.json`.
- **Borra los volúmenes** y ejecuta `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`.
- Comprueba que los 7 archivos vuelven **byte a byte** (`cmp`), que la fila vuelve (`restored_rows=1`) y que la tabla
  tras el borrado era 0 (`tables_after_drop=0`).
- Comprueba además que un **destino ocupado** se rechaza con código 5.
- Imprime exactamente: `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`,
  `restored_files=7 (mail data dkim certs mailqueue filter webmail)`; sale 0 solo si vuelve exactamente lo sembrado.
- El `trap` borra **solo** sus volúmenes, su red y sus contenedores (`ensayo-mailu-$$*`). El ensayo **nunca** ejecuta
  `docker compose up` (publicaría el 25) ni toca recursos ajenos.

Verificación:
`bash $S/verificar.sh mailu-kit 3 '/home/cesar/bin/carga-segura ensayo-hefesto-correo-mailu -- bash tests/ensayo-restauracion.sh'`
→ sale 0 y la salida contiene `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1` y `restored_files=7`.

## Tarea 4: catálogo del portal y estado real de despliegue

Archivos: `catalogo.yaml` (crear), `VALIDACION.txt` (crear), `scripts/estado-coolify.sh` (crear),
`docs/COOLIFY.md` (crear).

- `scripts/estado-coolify.sh`: **copiar byte a byte** el script ya cerrado del kit de referencia
  (`git -C ~/Dev/personal/mvp/hefesto-crm-dolibarr-mariadb show HEAD:scripts/estado-coolify.sh`) cambiando solo el
  `KIT` por defecto (`hefesto-correo-mailu`). Consulta **de solo lectura** a la API del panel: el token vive en un
  fichero 0600 y **nunca en argv**, la URL se **parsea** con `urllib.parse` (sin usuario/contraseña ni caracteres de
  control), `http` en claro solo para **loopback exacto** (127.0.0.1/::1/localhost), **no** se siguen redirecciones y, en
  modo SSH, la URL **no se interpola** en el shell remoto (`curl` con `-q` como primer argumento).
- Ejecutar la consulta de verdad y registrar el resultado (fecha, comando reproducible, número de aplicaciones/bases/
  servicios y si el kit está dado de alta). Lo que no se pueda determinar se escribe como **NO VERIFICADO**, no se inventa.
- `catalogo.yaml`: `id`, `nombre`, `descripcion`, `software` (Mailu 2024.06.64, fuente, licencia **SPDX** de Mailu y de
  sus componentes), `licencia_kit`, `base_de_datos` (SQLite del panel + Redis efímero), `receta: deploy/compose.yaml`,
  `variables: deploy/.env.example`, `documentacion: deploy/README.md`, `despliegue` (`plataforma`, `estado`, `url`,
  `verificado` con la fecha y el resultado real, `razon`), `respaldo` (`contrato`, `respaldar`, `verificar`, `restaurar`,
  `que`, `cifrado`, `frecuencia`, `destino`, `prueba` con las líneas reales del ensayo), `secretos` y `datos_personales`
  (Ley 21.719: el correo de los vecinos, credenciales y adjuntos).
- `VALIDACION.txt`: fecha, comando exacto del ensayo y las **líneas reales** que devolvió.
- `docs/COOLIFY.md`: el alta manual que falta (DNS propio, TLS, volumen, dominio, credenciales del propietario, y el
  aviso de que publicar el 25 sin SPF/DKIM/DMARC/PTR quema la reputación de la IP).

Verificación:
`bash $S/verificar.sh mailu-kit 4 'bats tests/receta.bats && python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" catalogo.yaml && grep -q "restored_rows=1" VALIDACION.txt && bash -c "rc=0; bash scripts/estado-coolify.sh >/dev/null 2>&1 || rc=$?; [ \"\$rc\" -eq 3 ]"'`
→ sale 0 (el código 3 es el resultado esperado: el kit **no** está dado de alta en Coolify; si estuviera, se documenta su
estado real y el test se ajusta con el motivo).

## Tarea 5: CI y secretos

Archivo: `.github/workflows/ci.yml` (único cambio permitido: **añadir**, no tocar el job `trivy` ni el resto):
- render de `deploy/compose.yaml` con `deploy/.env.example` (mismo patrón que el paso actual del compose de la raíz);
- `bash -n` y `shellcheck -S warning -x` sobre `tests/*.sh`;
- `python3 -m py_compile scripts/*.py`;
- `bats tests/` ya corre todo (receta, respaldo/restore y, si se puede, el ensayo **no**: la CI no corre el ensayo).

Verificación:
`bash $S/verificar.sh mailu-kit 5 'gitleaks detect --source . --no-banner --redact'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada escáner en su propia entrada y con salida 0:
- `bash $S/verificar.sh mailu-kit final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh mailu-kit final 'universal-pattern-detector --with-semgrep .'` → sale 0.
- `bash $S/verificar.sh mailu-kit final 'bats tests/receta.bats tests/backup_restore.bats'` → sale 0.

Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se
excluye ningún archivo para pasar.

## Fuera de alcance

- No modificar el software de terceros ni sus versiones de imagen; no tocar `compose.yaml` salvo el arreglo de
  `WEBMAIL` en `.env.example` (el compose ya es válido y su regresión está en `tests/compose.bats`).
- No desplegar en Coolify ni llamar a su API salvo la consulta **de solo lectura** de la Tarea 4.
- No push, no PR, no merge, no `gh`. Nada de red salvo la descarga de las imágenes de Mailu ya presente en el host
  (el ensayo usa `--pull=never`).
- No leer, crear ni imprimir `.env` reales; no tocar `.githooks` ni la configuración de hooks; no editar el arnés
  (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía `verificar.sh`).
- No tocar otros kits, ni el portal, ni el bundle del catálogo.
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, **sin atribución a IA**; nada de `git add -A`,
  `.` ni `stash`.

PLAN_LISTO
