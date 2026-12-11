# EN ESPERA: no ejecutar hasta que César avise

> **secretos-graneros (6-dic, Cerebro):** la clave `BACKUP_ARCHIVE_PASSWORD` para main está en la rama `fix/claude-ferias-clave-respaldo-en-main-20261206` (d8b7f79, sin PR). El PR a **main** con esa rama va **junto con esta rotación**, no antes: durante las ferias nada cambia lo que el despliegue escribe en el `.env`. El esbozo del #55 en develop ya se corrigió con el back-merge #56 (develop = main en `ferias/produccion.enc.env`). Los valores nuevos de la rotación se agregan sobre esa misma rama.
> **Timer temporal de zips (02:00):** sin fecha de vencimiento; se apaga solo cuando el worker tenga la clave efectiva (después de esta rotación).

> La ventana del 6-dic (23:00–23:30) quedó **cancelada** (coordinador, 6-dic 17:30). César avisará la fecha nueva,
> después de las ferias. Antes de usar este runbook en esa fecha: repetir el ensayo en seco completo (§ Ensayo) y
> revisar §0, porque el estado del VPS y del repo de secretos puede haber cambiado.

# Runbook — rotación de credenciales de ferias-api-graneros (Municipalidad de Graneros)

- **Ejecuta:** el coordinador (dev-9e). **Preparó:** sesión Claude, 6-dic-2026. Ningún script se corrió en `--real`.
- **Alcance:** `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`, `FERIAS_QR_CLAVE` (vieja → `FERIAS_QR_CLAVE_ANTERIOR`),
  y recrear contenedores para que el worker vea `BACKUP_ARCHIVE_PASSWORD`.
- **Fuera de alcance:** `APP_KEY` (rompería las columnas ARCOP cifradas sin recifrar), MAIL, Graph, Telegram, AWS,
  `FERIAS_PASE_CLAVE` (ver «Decisiones»).
- **Scripts:** este directorio. Todos `set -euo pipefail`, `--seco` por omisión, `--real` para ejecutar. Ninguno imprime
  valores: solo nombres, largos, clases (`hex`/`base64`), códigos y conteos. Los valores van por tubería
  `sops -d → ssh (stdin) → read -r` en el VPS, o `awk remoto → ssh → jq → sops set --value-stdin`.
- **Variables de entorno de los scripts:** `SOPS_FILE` (por omisión `/home/cesar/ai-worktrees/secretos-ferias/ferias/produccion.enc.env`),
  `VPS_HOST`, `SSH_KEY`, `ESPERA_SEG` (tope del `--wait`, 600). Estado y línea base en `trabajo/` (700).

## Hallazgos que cambian el plan original (comprobados en el ensayo, 6-dic 17:27)

1. **Hay dos archivos y la app NO lee `.env.host`.** `docker compose --env-file .env.host` interpola `DB_PASSWORD`,
   `DB_ROOT_PASSWORD` y `REDIS_PASSWORD` (db, redis y el `DB_PASSWORD` de app/worker). Pero app y worker montan
   `./.env` como `/app/.env.host` (`docker-compose.prod.yml`, `volumes`), y Laravel lee ese. Por eso los scripts
   escriben **los dos archivos** en cada cambio.
2. **`BACKUP_ARCHIVE_PASSWORD` está en `.env.host` (64) pero VACÍA en `.env`.** El worker se recreó a las ~16:40 y
   `ferias-tiene-clave.php` sigue dando `no`. Recrear no basta: la F4 la copia de `.env.host` a `.env` en el VPS.
3. **El sops de la rama `feature/claude-ferias-clave-respaldo-20261206` es un esbozo de 4 líneas** (solo
   `BACKUP_ARCHIVE_PASSWORD`), y ya está **mergeado en `develop`** (PR #55, 6-dic 19:22 UTC). `origin/main` tiene el
   archivo completo (~95 variables, con `APP_KEY`, cifrado para César y para `app-ferias`). El despliegue de ferias
   (`desplegar.yml`, paso «Materializar») hace `reset --hard origin/HEAD` (= `main`) y corre `materializar.sh`, que
   **sobrescribe `.env` y `.env.host`** desde sops. Consecuencias:
   - si `develop` de secretos-graneros llega a `main` con el esbozo, el siguiente despliegue de ferias aborta
     («no trae APP_KEY»);
   - si se rota en el VPS y `main` sigue con las contraseñas viejas, **el siguiente despliegue devuelve las viejas
     a `.env`, la base ya tiene las nuevas, y ferias se cae**.

## §0 Prerrequisitos (antes de la ventana)

| # | Qué | Comando / verificación |
|---|-----|------------------------|
| 0.1 | Rama de secretos **desde `origin/main`** (el archivo completo), no desde `develop` | `git -C /home/cesar/Dev/muni/secretos-graneros worktree add /home/cesar/ai-worktrees/secretos-rotacion-ferias -b security/rotacion-ferias-AAAAMMDD origin/main` y luego `export SOPS_FILE=/home/cesar/ai-worktrees/secretos-rotacion-ferias/ferias/produccion.enc.env`. `00-precheck.sh` debe decir «sops es el archivo completo» |
| 0.2 | Decidir qué hacer con el esbozo del PR #55 en `develop` | César/coordinador. El PR de esta rotación (rama 0.1) choca con él en `ferias/produccion.enc.env`: resolver **a favor del archivo completo**. Hasta entonces no hacer release `develop → main` de secretos-graneros |
| 0.3 | Congelar despliegues de ferias durante la ventana y hasta que `main` de secretos tenga los valores nuevos | `GH_TOKEN="$(gh auth token --user muni-graneros)" gh workflow disable desplegar.yml -R Graneros-Municipalidad/ferias-api-graneros`. Reversa: `… gh workflow enable …` |
| 0.4 | Avisar a funcionarios del panel e inspectores: 20 min con cortes cortos | — |
| 0.5 | Cola vacía (recrear el worker espera hasta 960 s si hay un trabajo en curso) | `00-precheck.sh`: «cola del worker» sin claves y `jobs (tabla): 0` |

## Caída esperada

Cortes **intermitentes**, no uno continuo. Cada recreado de app espera a `healthy` (healthcheck cada 30 s):

| Fase | Qué se recrea | Corte estimado |
|------|---------------|----------------|
| F1 usuario | app + worker | 40–75 s de 502 en la API y el panel |
| F2 root | db | 15–30 s de errores de base |
| F3 Redis | redis + app + worker | 45–90 s |
| F4 QR | app + worker | 40–75 s |

**Total: ~3–4,5 min de corte acumulado dentro de ~20 min.** Peor caso: +16 min por fase si el worker está a mitad de
un trabajo (`stop_grace_period: 960s`); la API sigue arriba mientras tanto, solo se demora el `--wait`.

**Las sesiones NO se cierran en esta rotación.** `SESSION_DRIVER=database` (no se toca la tabla) y no se rota
`APP_KEY`: los funcionarios siguen logueados; a lo sumo ven un error durante un recreado y recargan. La caché y la
cola viven en Redis: la F3 hace `SAVE` antes y `/data` es un volumen que se conserva al recrear.

## Pasos (hora objetivo relativa a la ventana H = 23:00 del día que fije César)

Todos se corren desde la máquina de César: `D=/home/cesar/Dev/reports/muni/rotacion-ferias-20261206`.

| # | Hora | Comando | Verificación esperada | Reversa |
|---|------|---------|-----------------------|---------|
| 1 | H−30 | `bash $D/00-precheck.sh --real` | 4 contenedores `running/healthy`, `/up: 200`, `compose OK`, DB/REDIS/QR con `.env y .env.host IGUALES`, `root@localhost con unix_socket: 0`, cola vacía, «sops es el archivo completo». Guarda `trabajo/conteos-base.txt` | Solo lee: no hay |
| 2 | H−25 | `bash $D/09-revertir.sh --seco` | «reversa probada en seco» (sops de prueba en el scratchpad) | — |
| 3 | H−20 | `bash $D/01-respaldo.sh --real` | `age-encryption.org/v1`, `estrofas X25519: 1`, `mac: 1`, tamaño ≥ 50 % del anterior (~1 MB), `RESPALDO_PREVIO=…` (anotarlo). **Si falla, se suspende la ventana** | No cambia nada en producción |
| 4 | H−10 | `bash $D/02-guardar-anteriores.sh --real` | 4× «_ANTERIOR guardada en sops … huella igual a producción»; `BACKUP_ARCHIVE_PASSWORD` coincide o copiada; `git diff --stat` con 1 archivo | `git -C <worktree> checkout -- ferias/produccion.enc.env` (aún no hay commit). No toca producción |
| 5 | H−5 | Commit local en la rama 0.1: `git -C <worktree> commit --only -m "ferias: guardar credenciales anteriores antes de rotar" -- ferias/produccion.enc.env` | Commit creado (sin push todavía) | `git reset --soft HEAD~1` |
| 6 | H+0 | `bash $D/03-rotar.sh --real --fase=1` | `ALTER USER sistema y SELECT 1 con la nueva`, `F1 lista: /up 200` | Automática dentro de la fase si falla `SELECT 1`, el recreado o `/up`. Manual: `09-revertir.sh --real --fase=1` |
| 7 | H+5 | `bash $D/03-rotar.sh --real --fase=2` | `unix_socket: 0`, root `localhost` y `%` con `SELECT 1`, `db running/healthy`, `/up 200` | Automática (autentica con la nueva o la vieja). Manual: `09-revertir.sh --real --fase=2` |
| 8 | H+10 | `bash $D/03-rotar.sh --real --fase=3` | `SAVE`, `PONG con la nueva`, `/up 200`, `claves en Redis` ≈ las del precheck | Automática. Manual: `--fase=3` |
| 9 | H+15 | `bash $D/03-rotar.sh --real --fase=4` | `app: qr.clave=64 qr.clave_anterior=64`, `worker ve la clave de respaldo: si`, `/up 200` | Automática. Manual: `--fase=4` |
| 10 | H+20 | `bash $D/04-verificar.sh --real` | Todo `OK`: `/up 200`, 4 `healthy`, `SELECT 1` usuario y root (socket y TCP) con sops, `MARIADB_ROOT_PASSWORD del contenedor = sops`, Redis `PONG` con sops, QR 64/64, worker `si`, conteos iguales (`voucher_envios` puede crecer). **Si sale 1: paso 10b en el acto** | 10b: `bash $D/09-revertir.sh --real` (V4→V3→V2→V1, deja sops = producción y corre 04) |
| 11 | H+25 | Commit de los valores nuevos: `git -C <worktree> commit --only -m "ferias: rotación de credenciales de base, Redis y QR" -- ferias/produccion.enc.env`; push y PR (repo sin CI) con `GH_TOKEN="$(gh auth token --user muni-graneros)"`, merge, y release a `main` **antes** de reactivar despliegues (0.3) | `sops -d` en la rama muestra los largos esperados (64) y los `_ANTERIOR` (48/48/48/64) | Revertir el PR; producción no cambia con esto |
| 12 | H+30 | Reactivar despliegues solo si `main` de secretos ya tiene los valores nuevos (`gh workflow enable …`) | Un despliegue posterior materializa las nuevas | Volver a deshabilitar |

Fases sueltas: `--fase=N` en 03 y 09. Sin `--fase`, 03 corre 1→4 y 09 corre 4→3→2→1 sin pausa; el runbook prefiere
fase por fase para poder mirar `/up` entre medio.

## Después (no en la ventana)

- Quitar `DB_PASSWORD_ANTERIOR`, `DB_ROOT_PASSWORD_ANTERIOR`, `REDIS_PASSWORD_ANTERIOR` de sops cuando 04 lleve 24 h
  en verde (materializar las copiaría a `.env`, donde no sirven y amplían la exposición).
- `FERIAS_QR_CLAVE_ANTERIOR` **sí** es una variable que la app usa: mientras exista, un QR firmado con la clave vieja
  (que se considera filtrada) se acepta. Quitarla invalida los vouchers ya impresos. César fija la fecha (fin de la
  temporada de ferias).
- El respaldo diario de las 03:22 usa `MARIADB_ROOT_PASSWORD` del contenedor: la F2 recrea `db` justamente por eso.
  Mirar el journal del día siguiente (`OK … ferias-api-graneros-….sql.gz.age`).

## Decisiones técnicas

- **QR anterior: el código ya lo acepta.** `config/ferias.php:454` (`'clave_anterior' => env('FERIAS_QR_CLAVE_ANTERIOR') ?: null`),
  inyectado en `app/Providers/AppServiceProvider.php:141-145`; `CodigoDeVerificacion::__construct` (`app/Ferias/Fiscalizacion/CodigoDeVerificacion.php:51-57`)
  junta las dos claves (≥ 32 caracteres) y `firmaValida` (`:180-195`) compara con `hash_equals` contra ambas. Firma
  siempre con la primera (la vigente). Comprobado también en la imagen desplegada (`c6e871c…`, `config/ferias.php:454`).
- **Redis:** el `command` del compose de producción escribe `/tmp/redis.conf` con `requirepass` desde `REDISCLI_AUTH`
  **al arrancar**, y el healthcheck usa ese mismo `REDISCLI_AUTH`. `CONFIG SET requirepass` dejaría el healthcheck
  en falso y se perdería en el próximo reinicio: se **recrea** redis+app+worker, con `SAVE` antes.
- **unix_socket:** `root@localhost` usa solo `mysql_native_password` (`SHOW CREATE USER` sin `unix_socket`). La F2
  usa `ALTER USER … IDENTIFIED BY` en `root@%` y `root@localhost`; si en la fecha real apareciera `unix_socket`, el
  script lo detecta y usa `IDENTIFIED VIA mysql_native_password USING PASSWORD(…) OR unix_socket`.
- **PASE:** `FERIAS_PASE_CLAVE`, `FERIAS_PASE_CLAVE_ANTERIOR` y `FERIAS_EXIGIR_PASE` **no existen** en `.env` ni en
  `.env.host` de producción ni en el sops de `main`, y web-graneros (`main` y `develop`) no tiene código que firme el
  pase. No hay nada que rotar ni que coordinar: no se preparó bloque opcional. Cuando el sitio firme pases, la clave
  nace nueva (no filtrada), con el orden API (nueva + anterior) → sitio → vaciar anterior.
- **`docker compose up --pull never`:** el compose de producción tiene `pull_policy: always`; en la ventana no se
  depende de ghcr. La imagen en uso se lee del contenedor (`APP_IMAGE`).
- **Contraseñas:** `openssl rand -hex 32` (64 hex, sin comillas que escapar). Las SQL viajan por stdin a `mariadb`
  dentro del contenedor (`printf` es builtin: no aparecen en `ps`); la contraseña de root, en la primera línea de stdin.
- **Reintentos:** si 03 se corta, al volver a correrlo reutiliza el valor nuevo que ya está en sops (lo distingue del
  `_ANTERIOR` por comparación, sin imprimir). 02 se niega a pisar un `_ANTERIOR` distinto (perdería la reversa).

## Ensayo en seco

`ensayo-seco.txt` (6-dic 17:31): los seis scripts en `--seco`, salida 0, solo lecturas, ningún valor impreso
(verificado buscando cadenas hex/base64 largas). Lo que marcan `MAL` es lo esperado antes de la ventana: el sops del
worktree es el esbozo y aún no hay `_ANTERIOR`; la app tiene `qr.clave_anterior=0` y el worker no ve la clave de respaldo.
