# isla-ghcr-sin-runner-r3: el cotizador publica su imagen en GHCR y se despliega con isla-desplegar, sin runner en la isla

Hefesto, zona sensible (despliegue, secretos, privilegios de base y superficie pública). Construye sonnet y revisa Opus: es la excepción del AJUSTE del 6-dic, porque bloquea producción y Codex está sin cuota hasta el 10-dic. dev-8e fue avisado.
Pedido de dev-8e del 4-dic. La isla la crea dev-71 en infra-contabo con `runner: false` (auditoría A-2: un runner permanente controla el dockerd rootless de la isla y puede leer sus secretos), igual que calify.
Nombres acordados con dev-71: slug `hefestocotizador`, entrada por túnel, backoffice solo por VPN en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`.
Sin crítica previa: Codex no tiene cuota hasta el 10-dic y agy queda fuera por regla de Brain. Lo critica Opus al revisar. El 6-dic se trajo develop por merge antes de re-sellar.

## Enmienda r3 (6-dic): por qué hay r3 y qué cambia

La r2 paró con razón (`../isla-ghcr-sin-runner-r2/bloqueo.md`): `./docker/postgres-init` contiene `01-bd-de-pruebas.sql`, que corre antes que el script del rol. En producción referencia el rol `sistema`, que ya no existe: el init aborta, `db` no arranca, y además crearía bases de prueba en producción. Y al revés: si el script del rol queda en `docker/postgres-init/`, el `docker-compose.yml` de desarrollo (que monta el directorio entero, sin `COTIZADOR_DB_APP_USER` ni su secreto) lo ejecuta y rompe el init de desarrollo.

La r3 **sigue desde el árbol de la r2** (tests escritos, `imagen.yml`, borrados, `.github/actionlint.yaml`, `check-workflow-runners.*`): no se descarta nada salvo lo que se dice abajo.

### R3-1. Ubicación y montaje del script del rol
- El script se mueve a **`docker/postgres-rol-app/10-rol-de-aplicacion.sh`** (`git mv`; sigue ejecutable). `docker/postgres-init/` queda como en origin/develop.
- En `db` del compose endurecido se monta **solo el script**: `./docker/postgres-rol-app/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro`. Ningún volumen de `db` del endurecido monta `./docker/postgres-init` ni `01-bd-de-pruebas.sql`.
- `docker-compose.yml` (desarrollo) no cambia.
- Donde la Decisión 7 dice «`docker/postgres-init/10-rol-de-aplicacion.sh`» o «monta `./docker/postgres-init:/docker-entrypoint-initdb.d:ro`», vale lo de arriba. Las rutas permitidas y la regex final cambian en consecuencia.

### R3-2. Tests que la r2 dejó débiles o rotos (se corrigen en la r3)
- `RolDeAplicacionPostgresTest`:
  - (a) estático: además de lo que ya exige, afirma el montaje exacto de R3-1, que ningún volumen de `db` monta `./docker/postgres-init` ni `01-bd-de-pruebas.sql`, que el script contiene `SET log_statement = 'none'` (o la línea equivalente de calify), los `REVOKE … FROM PUBLIC` sobre la base, `postgres` y `template1`, y `ALTER SCHEMA public OWNER TO`, tal como estén en el script copiado de calify;
  - (b) integración: la limpieza del `finally` no puede enmascarar el fallo original: `DROP OWNED BY`/`DROP ROLE` solo si el rol existe (`DO $$ … IF EXISTS (SELECT 1 FROM pg_roles WHERE rolname = …) … $$`).
- `DespliegueEndurecidoTest`: `cloudflared.depends_on` es exactamente `api: {condition: service_healthy}` (antes apuntaba a `gateway`), y se afirma.
- `HigieneDeDespliegueTest`:
  - `:63-71` lee `desplegar.yml`, que se borra: la comprobación de `/app/auth.json` pasa a leer el paso de comprobación de `imagen.yml`;
  - el caso del README (`:232-250`) inspecciona **toda línea no comentada dentro de bloques cercados** de `README-despliegue.md` que contenga `docker compose` (incluidas `C="docker compose …"` y `cd … && docker compose …`), y cada una usa `--env-file` y `-f docker-compose.endurecido.yml`. La sección del README que llama `docker compose … -f docker-compose.prod.yml config` (`:294-302`) se reescribe sobre el endurecido o se quita.
- `WorkflowDeDespliegueTest`:
  - la prohibición de etiquetas `isla-*` mira **`runs-on`** (y líneas YAML no comentadas), no comentarios: un comentario que nombre `isla-desplegar` es válido;
  - la comprobación de credenciales se hace sobre el `run` (sin comentarios) **del paso de comprobación de la imagen**, distinto del de `docker build`: `/app/.env`, `/app/.env.host`, `/app/auth.json`, `docker history` y `COMPOSER_GH_TOKEN` en ese paso;
  - login: `-u "$GITHUB_ACTOR"` con `GITHUB_ACTOR: ${{ github.actor }}` en el `env:` del paso (ninguna expresión `${{ … }}` dentro de un `run:` de `imagen.yml` salvo en `env:`), y el test lo afirma. `imagen.yml` se ajusta igual.
- `DocumentacionDelDespliegueEndurecidoTest`:
  - `'Cloudflare Access'` (`:58`) se reemplaza por `'VPN'` (Decisión 2);
  - la tabla de secretos se valida **por fila**: cada consumidor (app, db, redis, cloudflared) aparece en una fila con su `uid:gid` y sus archivos de la Decisión 6;
  - los encabezados que el test fije (`## Cada despliegue (\`isla-desplegar\`)`, `## Migraciones (a mano)`) son los del README.

### R3-3. Orden de la r3
1. Corregir los tests (R3-1 y R3-2) sin tocar compose, README ni workflows.
2. Registrar el rojo: `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 --rojo '<comando Tf de la Tarea 1>'` → `rojo=1`.
3. Compose, `imagen.yml`, READMEs, `.env.example`, comentarios de `docker-compose.prod.yml`, CHANGELOG.
4. Verde y commit.

### R3-5. CHANGELOG y rutas del commit
- La entrada va en `## Sin publicar` (no existe `## [Unreleased]`).
- Las rutas del commit son **exactamente** las de la regex de la Verificación final: `.github/workflows/{imagen,desplegar,migrar}.yml`, `.github/actionlint.yaml`, `docker-compose.endurecido.yml`, `docker-compose.prod.yml` (solo comentarios), `README-despliegue.md`, `README.md`, `.env.example`, `CHANGELOG.md`, `docker/postgres-rol-app/10-rol-de-aplicacion.sh`, `tools/security/check-workflow-runners{,.test}.sh` y los tests `CiSinXeon`, `DespliegueEndurecido`, `WorkflowDeDespliegue`, `HigieneDeDespliegue`, `DocumentacionDelDespliegueEndurecido` y `RolDeAplicacionPostgres` (`tests/Feature/<Nombre>Test.php`).

### R3-6. Fuera de alcance, anotado (crítica, objeción 10)
Con `HEFESTO_ROL=api`, `FronteraDeRol` (`app/Http/Middleware/FronteraDeRol.php:31-38`) solo sirve `/api/v1/*` y sondas: la API pública del cotizador (`/api/public/v1/*`, `routes/api.php:88`) responde 404 en el servicio `api`. Además `api` no tiene salida a `challenges.cloudflare.com` ni `TURNSTILE_SECRET`/`COTIZADOR_FRONTEND_ORIGIN`. Es un problema previo de la topología endurecida, de app y de zona sensible (endpoint público): **no se toca en este carril**. Va a un carril siguiente («api pública en la isla») y es prerrequisito antes de abrir tráfico público. reporte.md lo anota. (Citas corregidas: `/readyz` está en `bootstrap/app.php:43`; el throttle en `routes/api.php:88`.)

### R3-7. Más correcciones de la segunda crítica
- **Literales de montaje:** en `DespliegueEndurecidoTest.php:202` la excepción del volumen de `db` pasa al literal exacto `./docker/postgres-rol-app/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro`, y la constante `SCRIPT_ROL_DE_APLICACION` de `RolDeAplicacionPostgresTest.php:15` pasa a `'docker/postgres-rol-app/10-rol-de-aplicacion.sh'`.
- **Mover el script** (paso 3 de R3-3, después del rojo): `mkdir -p docker/postgres-rol-app`; `git mv` si está en el índice (la r2 lo dejó `A`), si no `mv`; `chmod +x` y `git update-index --chmod=+x` al preparar el commit. `docker/postgres-init/` queda solo con `01-bd-de-pruebas.sql`, como en origin/develop.
- **Entorno:** el prefijo es `env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)"`, delante de `~/bin/carga-segura`: `env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest <Tf>`. Solo el caso (b) de `RolDeAplicacionPostgresTest` puede saltarse dentro de Tf.
- **`imagen.yml`, paso de comprobación (fallo cerrado):**
  - (a) un único `docker run --rm --network none --entrypoint sh "$IMAGEN" -c 'for ruta in /app/.env /app/.env.host /app/auth.json; do if [ -e "$ruta" ]; then echo "La imagen contiene $ruta y no debería." >&2; exit 1; fi; done'` **sin `if` alrededor de `docker run`**, para que `set -e` corte tanto si hay un archivo como si `docker run` falla;
  - (b) `historial="$(docker history --no-trunc --format '{{.CreatedBy}}' "$IMAGEN")"` antes, y `if printf '%s\n' "$historial" | grep -qF COMPOSER_GH_TOKEN; then …; exit 1; fi` (sin `docker history` dentro de la tubería con `grep -q`, por SIGPIPE con `pipefail`);
  - `WorkflowDeDespliegueTest` afirma ambas formas sobre el `run` de ese paso.
- **`WorkflowDeDespliegueTest`:** el `env` estricto del paso de login (`:137-138`) es exactamente `GITHUB_TOKEN` y `GITHUB_ACTOR`; la regex de expresiones en `run:` (`:173`) se amplía para que ninguna `${{ … }}` aparezca en un `run:` de `imagen.yml`.
- **`RolDeAplicacionPostgresTest` (a):** las comprobaciones del SQL (`NOSUPERUSER … NOBYPASSRLS`, `log_statement`, los `REVOKE … FROM PUBLIC`, `ALTER SCHEMA public OWNER TO`, `PASSWORD :'clave'`) se evalúan sobre `sqlDelScriptDeRol()` (el heredoc), no sobre el archivo con comentarios.
- **`README-despliegue.md`:** se reescriben también `### Runbook de arranque` (exporta `APP_REVISION`, sin `$C build`, sin `<slug>-gateway`) y `### Tensiones con la especificación`, y desaparecen del README las menciones vigentes a `gateway`, `cloudflared-admin`, `Cloudflare Access`, `db_root_password`, `COMPOSER_GH_TOKEN` (salvo como secreto de `imagen.yml` en GitHub) y `DESPLIEGUE_ISLA`. `DocumentacionDelDespliegueEndurecidoTest` afirma que esas cadenas no aparecen fuera de un párrafo que diga «ya no» / «se quitó», y que el runbook define `APP_REVISION`.
- **Precedencia:** si el cuerpo del plan (Decisiones, Tarea 1) contradice una sección R3, manda R3.

### R3-8. Correcciones de la crítica de Opus (manda sobre todo lo anterior)
1. **Commit con archivos nuevos:** antes del `git commit --only`, `git add -- .github/workflows/imagen.yml tests/Feature/RolDeAplicacionPostgresTest.php docker/postgres-rol-app/10-rol-de-aplicacion.sh` y `git update-index --chmod=+x docker/postgres-rol-app/10-rol-de-aplicacion.sh`; `git ls-files -s docker/postgres-rol-app/10-rol-de-aplicacion.sh` debe dar `100755`.
2. **README: alcance de la regla de `docker compose`.** El README sigue documentando también `docker-compose.prod.yml` (`## Primera vez`, `## Respaldos`, `## Desarrollo local…`). La regla de `HigieneDeDespliegueTest` (todo `docker compose` en bloque cercado usa `--env-file` y `-f docker-compose.endurecido.yml`) aplica **solo dentro** de las secciones `## Despliegue endurecido…`, `## Cada despliegue (\`isla-desplegar\`)` y `## Migraciones (a mano)`, delimitadas por encabezado en el test. Fuera de ellas, `-f docker-compose.prod.yml` queda permitido. `DocumentacionDelDespliegueEndurecidoTest.php:67` (nombrar `docker-compose.prod.yml`) se mantiene.
3. **Cadenas prohibidas (reemplaza el criterio «ya no / se quitó» de R3-7):** dentro de esas tres secciones, búsqueda **sin distinguir mayúsculas** de: `gateway`, `cloudflared-admin`, `backoffice detrás de Cloudflare Access`, `db_root_password`, `DESPLIEGUE_ISLA`, `$C build`. Antes de buscar, el test quita solo estas frases literales, que el README escribe tal cual: «La isla no usa `gateway` (fuera de alcance).» y «`COMPOSER_GH_TOKEN` es un secreto del repositorio en GitHub que solo lee `imagen.yml`.». `COMPOSER_GH_TOKEN` fuera de esa frase también está prohibido en esas secciones.
4. **Cloudflare Access sigue vigente para la API:** `EnsureVpnOrTunnelAccess.php:117,136-153` deja pasar `/api/v1/*` por el túnel solo con el Service Token (`CF-Access-Client-Id/Secret`). El README lo documenta en la sección de la isla: nombra `Service Token` y las variables de `config/headless.php` por su nombre (`HEFESTO_CF_ACCESS_CLIENT_ID`/`_SECRET` o los que defina ese archivo; sin valores) y de dónde salen (app.env de la isla). `DocumentacionDelDespliegueEndurecidoTest` exige `'Service Token'` y esos nombres. El cambio de R3-2 de `'Cloudflare Access'` por `'VPN'` se refiere solo al backoffice.
5. **IP de origen del backoffice (igual que calify):** con dockerd rootless la app ve como origen la puerta de enlace de su red; el operador llega por vps-ingress del host, que pone `X-Forwarded-For`, y la app confía en `TRUSTED_PROXIES=${ISLA_SUBRED}` (ya en el compose, `:79`). `HEFESTO_VPN_CIDRS` viene del app.env de la isla. El README dice literalmente: «`HEFESTO_VPN_CIDRS` nunca incluye `ISLA_SUBRED` ni redes de Docker: marcaría como VPN al contenedor `cloudflared` y a todo Internet.» y que el acceso al backoffice es por vps-ingress. El test afirma esa frase. Si el backoffice responde 403 en la isla real, es configuración de infra (dev-71), no de este carril; reporte.md lo anota como verificación del primer despliegue.
6. **Paso de comprobación de la imagen:** se identifica por `name: Comprobar que la imagen no lleva credenciales`, con `shell: bash` y `set -euo pipefail` al inicio de su `run`. Sobre su `run` sin comentarios el test afirma el literal del `docker run --rm --network none --entrypoint sh "$IMAGEN" -c '…'` de R3-7(a), la asignación `historial="$(docker history --no-trunc --format '{{.CreatedBy}}' "$IMAGEN")"`, la asignación `entorno="$(docker image inspect --format '{{json .Config.Env}}' "$IMAGEN")"` con su `if printf '%s\n' "$entorno" | grep -qE 'COMPOSER_AUTH|GITHUB_TOKEN'; then …; exit 1; fi`, y que **no** contiene `if docker run` ni `docker history … |` ni `docker image inspect … |`.
7. **Rojo con nombres:** el rojo se registra con `--log-junit` (comando de la Verificación). Después, el constructor comprueba en `rojo-junit.xml` que fallan los casos nuevos: montaje de R3-1, `cloudflared.depends_on: api`, login con `$GITHUB_ACTOR`, tabla de secretos por fila, cadenas prohibidas del README, paso de comprobación de la imagen. Si alguno pasa antes de tocar compose, README o workflow, bloqueo.md y PARA.
8. **Aserción literal de volúmenes:** `RolDeAplicacionPostgresTest.php:55-61` pasa a exigir `volumes` de `db` igual a `['${ISLA_DATOS}/postgres:/var/lib/postgresql/data', './docker/postgres-rol-app/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro']`, exactamente y en ese orden (si el volumen de datos del compose de la r2 se escribe distinto, se usa el literal del compose y se anota en reporte.md).
9. **PGDATA vacío:** el runbook de arranque dice que el script del rol solo corre con `PGDATA` vacío en el primer `up`, cómo comprobarlo (`${ISLA_DATOS}/postgres` vacío) y, si ya existe, el procedimiento manual: `psql` como el rol de administración ejecutando el SQL del script. `DocumentacionDelDespliegueEndurecidoTest` afirma la frase «solo corre con `PGDATA` vacío».

### R3-9. Correcciones de la segunda crítica de Opus (manda sobre R3-1…R3-8 y sobre el cuerpo)
1. **Variables de Cloudflare Access:** se llaman `CF_ACCESS_CLIENT_ID` y `CF_ACCESS_CLIENT_SECRET` (`config/headless.php:35,37`). Llegan al contenedor `api` como secretos de archivo: `CF_ACCESS_CLIENT_ID_FILE: /run/secrets/cf_access_client_id` y `CF_ACCESS_CLIENT_SECRET_FILE: /run/secrets/cf_access_client_secret` (`SecretosDeArchivo`, `app/Support/Despliegue/SecretosDeArchivo.php:36-37`), con secretos de compose `app_cf_access_client_id` y `app_cf_access_client_secret` en `${ISLA_SECRETOS}/app/cf_access_client_id` y `…/cf_access_client_secret`. Solo `api` los monta. La tabla de secretos del README suma esas filas al consumidor app (82:82). `DespliegueEndurecidoTest` y `DocumentacionDelDespliegueEndurecidoTest` lo afirman. Reemplaza el «viene del app.env» de R3-8.4.
2. **`HEFESTO_VPN_CIDRS`:** en `x-laravel-entorno`, `HEFESTO_VPN_CIDRS: ${HEFESTO_VPN_CIDRS:?HEFESTO_VPN_CIDRS sin definir}` (el `--env-file` solo interpola; sin esto la app usaría el valor por omisión). El README lo documenta como variable obligatoria del app.env que interpola el compose, con la frase de R3-8.5. `DespliegueEndurecidoTest` lo afirma.
3. **`TRUSTED_PROXIES`:** el README dice que `TRUSTED_PROXIES` del app.env vale `ISLA_SUBRED` (la cita correcta del compose es `:79`, `${TRUSTED_PROXIES:?…}`); el test afirma esa frase.
4. **Exposición del backoffice:** en `### Tensiones con la especificación`, el README documenta que `net-private-admin` no es `internal` (Docker no publica puertos de redes internas), así que el backoffice tiene salida, mitigada por el cortafuegos del host; y que vps-ingress **debe** filtrar la ruta del admin por IP de origen VPN (`remote_ip`), con la comprobación de la app como segunda capa. `DocumentacionDelDespliegueEndurecidoTest` afirma ambas frases; el caso `DespliegueEndurecidoTest.php:56` se renombra según lo que afirma (redes con salida reales). reporte.md lo anota para dev-71.
5. **README completo, no solo tres secciones:** `DESPLIEGUE_ISLA`, `islas_runner_tokens`, `self-hosted` y `COMPOSER_GH_TOKEN` (salvo la frase permitida de R3-8.3) quedan prohibidos en **todo** `README-despliegue.md` salvo `## Desarrollo local…`. Se reescriben la introducción, `## El contrato` y `## Primera vez` paso a paso: sin runner, PAT `read:packages` a cargo de infra, checkout en `~/repo`, primer arranque según el punto 11. `COMPOSER_GH_TOKEN` sale del app.env y de los secretos de la isla documentados.
6. **Secciones:** cada sección va desde su línea `^## ` hasta la siguiente `^## ` (nivel 2 exacto), con sus `###` incluidos.
7. **Comentarios del compose endurecido:** se reescriben la cabecera (`:6`, `:11-15`), los comentarios de redes (`:343-375`) y del bloque de secretos (`:378`). Un caso de `DespliegueEndurecidoTest` exige que el **texto completo** del compose (comentarios incluidos) no contenga `gateway`, `cloudflared-admin`, `Cloudflare Access` ni ` build:`/`docker compose build`.
8. **Login (reemplaza R3-7 y la Decisión 4 en esto):** `GITHUB_ACTOR` lo define el runner; el `env:` del paso de login es exactamente `{GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}}` y el `run` usa `-u "$GITHUB_ACTOR"`. El test afirma ese `env` exacto y el literal `-u "$GITHUB_ACTOR"`.
9. **Regex del paso de comprobación:** sobre el `run` sin comentarios del paso con `name` exactamente `Comprobar que la imagen no lleva credenciales` (que tiene `shell: bash`), el test afirma que NO casan `/docker history[^\n]*\|/`, `/docker image inspect[^\n]*\|/` ni `/if\s+docker run/`.
10. **Limpieza de (b) en `RolDeAplicacionPostgresTest`:** en el `finally`, primero `DB::purge` de la conexión del rol y `DROP TABLE IF EXISTS` de la tabla de prueba; después, literal: `DB::unprepared("DO \$\$ BEGIN IF EXISTS (SELECT 1 FROM pg_roles WHERE rolname = '{$rol}') THEN EXECUTE format('DROP OWNED BY %I', '{$rol}'); EXECUTE format('DROP ROLE %I', '{$rol}'); END IF; END \$\$");`, con `$rol` = prefijo fijo + hex aleatorio (`bin2hex(random_bytes(6))`). Un caso estático afirma que el archivo contiene `pg_roles` en la limpieza y ningún `DROP OWNED BY` fuera del `DO`.
11. **Orden del primer arranque** (`### Runbook de arranque`): (1) `APP_REVISION=<sha> docker compose … up -d db redis`; (2) comprobar el rol de aplicación (`psql` como administración: `\du`); (3) `migrate --pretend`, revisar, `migrate --force`; (4) `isla-desplegar <sha>`. Dice además que `run --rm api` espera a la base sin límite (`docker/docker-entrypoint.endurecido.sh:35-37`). El test afirma que, dentro de esa sección, el índice de `migrate --force` es menor que el de `isla-desplegar`.

### R3-10. Correcciones de la tercera crítica de Opus (manda sobre todo lo anterior)
1. **Secretos por servicio (YAML no combina listas con `<<`):** `api.secrets` es exactamente los cinco de `x-laravel` (`app_key`, `db_password`, `redis_password`, `aws_access_key_id`, `aws_secret_access_key`, con sus nombres de compose actuales) más `app_cf_access_client_id` y `app_cf_access_client_secret`; backoffice, worker y scheduler llevan exactamente los cinco. `CF_ACCESS_CLIENT_ID_FILE`/`CF_ACCESS_CLIENT_SECRET_FILE` van solo en `api.environment`, nunca en `x-laravel-entorno`. `DespliegueEndurecidoTest` lo afirma servicio por servicio con `toBe`.
2. **Backoffice: la app NO es una segunda capa ante orígenes locales.** Se quita la expresión «la comprobación de la app como segunda capa» (R3-9.4): queda «segunda capa salvo origen local». `## Riesgo residual` dice que otros procesos del host (incluidas otras islas) pueden abrir `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}` y falsear `X-Forwarded-For`, porque la app confía en `ISLA_SUBRED`. El README exige literalmente: «El puerto de administración solo acepta conexiones desde vps-ingress (cortafuegos del host, también sobre `lo`), o se publica en un `bind` que las otras islas no alcanzan.» El test afirma la frase; reporte.md lo anota como prerrequisito de infra (dev-71) antes de abrir el backoffice.
3. **Archivo de entorno único:** en las secciones de la isla, todo `--env-file` es literalmente `~/config/app.env` (no `$ISLA_ENV_FILE`). La regla de `HigieneDeDespliegueTest` lo afirma en cada línea con `docker compose` dentro de esas secciones.
4. **Regex de expresiones en `run:`:** `WorkflowDeDespliegueTest.php:173` usa exactamente `/\$\{\{/` sobre cada `$paso['run']` de `imagen.yml`; un caso afirma que el `run` del paso de comprobación SÍ contiene `{{.CreatedBy}}` (plantilla Go, válida).
5. **Diff contra la base común:** antes de la Verificación final, `git fetch origin develop` (solo lectura; única red permitida además del `gh api` de calify). La regex de rutas usa `git diff --name-only origin/develop...HEAD` (tres puntos), y los escáneres mantienen `--base origin/develop`; si develop avanzó, se anota en reporte.md.
6. **Paso 0:** antes de R3-3.1, `command -v actionlint || { escribir bloqueo.md; PARA; }`.
7. **PGDATA:** el compose fija `PGDATA: /var/lib/postgresql/data/pgdata`. El README dice que el init solo corre si no existe `${ISLA_DATOS}/postgres/pgdata/PG_VERSION`, y que, con una base ya inicializada, el procedimiento es `docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml exec db /docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh` (el script lee `POSTGRES_USER`, `POSTGRES_DB` y el secreto montado). Reemplaza la frase de R3-8.9; el test afirma `pgdata/PG_VERSION`.
8. **Orden del runbook:** se compara dentro del **bloque cercado** de `### Runbook de arranque`: `strpos($bloque,'migrate --pretend') < strpos($bloque,'migrate --force') < strpos($bloque,'/usr/local/sbin/isla-desplegar')`.
9. **Rutas del túnel:** el README de la isla exige: «La regla de entrada del túnel en el panel de Cloudflare se limita a la ruta `^/api/`, con una regla final 404; `/healthz`, `/readyz` y `/up` no se publican.» El test afirma la frase; reporte.md lo anota para dev-71.

### R3-11. Correcciones de la cuarta crítica de Opus (manda sobre todo lo anterior)
1. **La construcción completa de la imagen no está verificada en este carril.** reporte.md y «Fuera de alcance» dicen textual: «La construcción completa de la imagen con `no-api` + `github-oauth` no está verificada. El primer run de `imagen.yml` en `main` es prerrequisito del primer despliegue. Si falla en `composer install`, es el hueco conocido de los repositorios `vcs` con `no-api` (nota del 19-nov) y se resuelve en un carril aparte.» Evidencia remota del arquitecto: un run verde de `imagen.yml` (con `docker push`) antes de avisar a dev-71 que puede desplegar.
2. **Sin `C="…"` en las secciones de la isla:** cada orden va completa (`docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml …`). `HigieneDeDespliegueTest` afirma además que ninguna línea de bloque cercado de esas secciones casa con `/^\s*[A-Za-z_]+="[^"]*~\//`.
3. **`api.secrets` literal, en este orden:** los cinco de `x-laravel` en su orden actual (`docker-compose.endurecido.yml:53-63`, mismas formas source/target), luego `{source: app_cf_access_client_id, target: cf_access_client_id}` y `{source: app_cf_access_client_secret, target: cf_access_client_secret}`. En `secrets:` de nivel superior: `app_cf_access_client_id: {file: ${ISLA_SECRETOS}/app/cf_access_client_id}` y `app_cf_access_client_secret: {file: ${ISLA_SECRETOS}/app/cf_access_client_secret}`. El README dice que si falta o está vacío uno de esos archivos `api` no arranca (`SecretosDeArchivo.php:41,47`) e `isla-desplegar` revierte.
4. **Base ya inicializada (acota R3-10.7):** el README dice que el `exec` del script solo sirve si el clúster se creó con este compose (mismo `DB_ADMIN_USERNAME`) y el rol de aplicación todavía no existe (`\du`). En cualquier otro caso: si no hay datos que conservar, se para `db` y se vacía `${ISLA_DATOS}/postgres`; si hay datos, procedimiento manual con `REASSIGN OWNED BY <rol viejo> TO <rol de aplicación>` como administración, revisado antes. El test afirma `REASSIGN OWNED BY`.
5. **Fallo cerrado de verdad en el paso de comprobación:** el test busca la línea del `docker run` (trim) y exige que sea **igual** al literal de R3-7(a); y afirma que el `run` no contiene `|| true`, `|| :` ni `set +e`.

### R3-12. Correcciones de la quinta crítica de Opus (manda sobre todo lo anterior)
1. **`APP_REVISION` en toda orden de compose:** compose interpola el archivo entero, así que toda orden `docker compose` de las secciones de la isla (incluidas `exec db …` y el `psql … \du`) empieza literalmente con `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml `. La regla por línea de `HigieneDeDespliegueTest` lo afirma con `str_starts_with`. Los literales de R3-10.7 y R3-9.11 cambian en consecuencia.
2. **Casos estáticos de la limpieza de (b):** el caso extrae con regex el cuerpo del bloque `finally { … }` del caso (b) y afirma sobre ese cuerpo que contiene `FROM pg_roles WHERE rolname` y `format('DROP OWNED BY %I'`; la parte negativa arma la aguja concatenada (`'DB::statement("DROP OWNED'.' BY'`) y exige que no aparezca en el archivo. Reemplaza el caso de R3-9.10.
3. **Cómo llega `~/repo` al `<sha>`:** `## Primera vez` y `## Cada despliegue` dicen que infra (dev-71) provee una credencial de solo lectura del repo (deploy key; hoy la org tiene deshabilitadas las deploy keys, mismo bloqueo que hefesto-registro), y que antes de `isla-desplegar <sha>` va `git -C ~/repo fetch && git -C ~/repo checkout --detach <sha>`. `DocumentacionDelDespliegueEndurecidoTest` afirma `checkout --detach <sha>` con índice menor que `/usr/local/sbin/isla-desplegar` dentro del bloque cercado de `## Cada despliegue`. reporte.md lo anota como prerrequisito.
4. **Login, sin ambigüedad:** las viñetas de login de R3-2 y de R3-7 quedan **reemplazadas por R3-9.8**: `env:` exacto `{GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}}` y la aserción de `WorkflowDeDespliegueTest.php:135` pasa a `docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin`.
5. **Mover el script ANTES del rojo:** el `git mv`/`mv` a `docker/postgres-rol-app/` (R3-7) va en el paso 1 de R3-3, junto con los tests; no es compose, README ni workflow. Así el rojo no sale por «archivo inexistente». En `rojo-junit.xml`, ningún caso nuevo de R3-8.7 puede fallar con un mensaje de archivo ausente (`is_file`/`file_get_contents`); si alguno lo hace, bloqueo.md y PARA.
6. **Secretos legibles en rootless:** la fila de db de la tabla nombra `db_admin_password` y `db_password`, y la misma fila (o la frase inmediatamente siguiente) dice que el dueño en el host se calcula con `/etc/subuid` para 70:70. `DocumentacionDelDespliegueEndurecidoTest` lo afirma ligado a esa fila.
7. **Citas corregidas:** `SecretosDeArchivo.php:34-48` (bucle `*_FILE`, fallo cerrado ante archivo ausente o vacío); `EnsureVpnOrTunnelAccess.php:113-155`; `/readyz` en `bootstrap/app.php:43`.
8. **actionlint:** solo el Paso 0 (`command -v actionlint`); en la Verificación queda únicamente `actionlint .github/workflows/imagen.yml`.
9. **reporte.md (fuera de alcance):** `ci.yml:54` usa `pg_isready … -d sistema_portabilidad_test` contra `POSTGRES_DB: sistema_test` (`ci.yml:48`); si el caso (b) no corre en la CI, la causa probable es esa.

## Enmienda r2 (6-dic): por qué hay r2

La r1 paró antes de tocar nada, y con razón. Su bloqueo está en `../isla-ghcr-sin-runner/bloqueo.md`. `tests/Feature/CiSinXeonTest.php` fija el sha256 de `desplegar.yml` y de `migrar.yml` (`:30-33`), exige que existan los cuatro workflows de CI más esos dos (`:80-87`) y que el despliegue siga en el runner de la isla (`:98-103`). Además, otros archivos nombran los workflows que se borran.

Esta r2 agrega a las rutas permitidas, y al trabajo, lo siguiente:
- `tests/Feature/CiSinXeonTest.php`:
  - el conjunto exacto de workflows pasa a ser los cuatro de CI más `imagen.yml`;
  - se quitan el sha256 y el caso «el despliegue sigue en el runner de la isla»;
  - en su lugar queda un caso que afirma que ningún workflow usa `self-hosted`;
  - lo demás del test no se afloja.
- `.github/actionlint.yaml`: se quitan las etiquetas `isla-hefestocotizador` e `isla-hefestoscaffold`. Si el archivo queda sin etiquetas, se deja con `self-hosted-runner: {labels: []}` o se borra, lo que actionlint acepte.
- `README.md`, `.env.example` y SOLO los comentarios de `docker-compose.prod.yml` (`:5`, `:29`): dejan de nombrar `desplegar.yml` y `migrar.yml` y remiten a `README-despliegue.md`. En `docker-compose.prod.yml` no cambia ninguna clave YAML.

La regex de la verificación final de rutas suma esos archivos.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- **`.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml`** corren en `runs-on: [self-hosted, isla-hefestocotizador]`. Con `runner: false` ese runner no existirá, y los jobs quedarían en cola para siempre. Además construyen la imagen dentro de la isla.
- **Cómo despliega `isla-desplegar`** (infra-contabo, `roles/islas/files/isla-desplegar`):
  1. hace `pull` de las imágenes con la etiqueta inmutable que recibe, saltándose las que tienen `build:` (`--ignore-buildable`);
  2. hace `up -d --wait --no-build` con `APP_REVISION=<etiqueta>`;
  3. sondea `/readyz` dentro de cada servicio de `ISLA_READYZ_SERVICIOS`;
  4. si algo falla, vuelve a la etiqueta anterior.

  El login a GHCR lo hace la isla, con una unidad de usuario y un PAT `read:packages`. Por eso **la imagen tiene que estar en un registro y el compose no puede tener `build:` en los servicios de la app**.
- **`docker-compose.endurecido.yml`** tiene varios problemas:
  - `:42-47`: `x-laravel` construye en la isla (`build:` con el secreto `composer_auth`) y etiqueta `${ISLA_SLUG}-app:…`.
  - `:122-149`: el `gateway` construye desde `./gateway-go`, **un directorio que no existe en el repo**. Hoy el compose endurecido no se puede construir.
  - `:171-190`: `cloudflared-admin` publica el backoffice por un túnel. dev-71 pide que el admin salga solo por VPN, en un puerto de la isla.
- **`/readyz` ya existe** (`bootstrap/app.php:42`). La API pública ya trae sus propios topes por IP y global (`routes/api.php:72-83`, `throttle:cotizador.public`).
- **Referencias:**
  - calify-fit-api `docker-compose.endurecido.yml`, backoffice con `ports: ["${ISLA_BIND_IP:?…}:${ISLA_PUERTO_ADMIN:?…}:8000"]` y `net-private-admin` NO internal, porque Docker no publica puertos de una red interna;
  - infra-contabo `docs/runbook-isla-calify.md` §6, despliegue a mano y migraciones a mano.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es configuración de CI y de compose, con sus tests de contrato.

## Decisiones (no se discuten en la construcción)

1. **Sin gateway en este carril.** El túnel `cloudflared` reenvía directo a `api:8000`: se une a `net-api-core` y a `net-public-edge`, que es su salida. Adoptar el gateway del scaffold (`HEFESTO_GW_IMAGEN` por digest, con su contrato de firma del lado de la app) queda fuera de alcance; lo anota el reporte. Se borran el servicio `gateway` y su secreto `gateway_hmac_secret`.
2. **Sin `cloudflared-admin`** ni su secreto `cloudflared_admin_tunnel_token`. El `backoffice` publica `"${ISLA_BIND_IP:?ISLA_BIND_IP sin definir}:${ISLA_PUERTO_ADMIN:?ISLA_PUERTO_ADMIN sin definir}:8000"`. Es el **único** puerto publicado del compose. `net-private-admin` deja de ser `internal` y solo el backoffice está en ella.
3. **Una sola imagen para api, backoffice, worker y scheduler:**
   - `image: ${COTIZADOR_IMAGEN:-ghcr.io/hefesto-spa/hefesto-cotizador}:${APP_REVISION:?APP_REVISION sin definir}`;
   - sin `build:` y sin el secreto `composer_auth` en el compose endurecido;
   - el bloque `secrets:` del compose queda solo con secretos de ejecución.
4. **Workflow nuevo `.github/workflows/imagen.yml`:**
   - **disparadores:** `push` a `main` y `workflow_dispatch`. Nada de `pull_request` ni de `pull_request_target`;
   - **condición del job:** `github.repository == 'Hefesto-spa/hefesto-cotizador' && github.ref == 'refs/heads/main'`;
   - **runner y permisos:** `runs-on: ubuntu-24.04`. Permisos por defecto `contents: read`; el job suma `packages: write`;
   - **checkout:** la misma acción fijada por SHA que ya usa `ci.yml`, con `persist-credentials: false`;
   - **construcción:** `docker build --pull --secret id=composer_auth,env=COMPOSER_GH_TOKEN -t "$IMAGEN" .`, con `IMAGEN=ghcr.io/hefesto-spa/hefesto-cotizador:${{ github.sha }}` y `COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}` solo en el env de ese paso. Si el token falta, el paso falla con `::error::`;
   - **comprobación:** sin credenciales dentro, igual que el paso de calify `imagen.yml`, sobre `/app/.env`, `/app/.env.host` y `/app/auth.json`, más `docker history` sin `COMPOSER_GH_TOKEN`;
   - **login:** `echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin`, con `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` y `GITHUB_ACTOR: ${{ github.actor }}` solo en el `env:` de ese paso;
   - **publicación:** `docker push` de la etiqueta del SHA. **Nunca `latest`** ni otra etiqueta mutable. Termina con `docker logout ghcr.io`, en un paso con `if: always()`;
   - **sin acciones de terceros:** sin docker/login-action ni build-push-action; el CLI de docker del runner basta.
   - **concurrencia:** `concurrency: {group: imagen-main, cancel-in-progress: false}`.
5. **Se borran `.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml`.**
6. **`README-despliegue.md`** documenta el despliegue sin runner:
   - de dónde sale la imagen (`imagen.yml`, la etiqueta es el SHA de main);
   - el comando como usuario de la isla, desde `~/repo` (el `cd` importa): `ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" /usr/local/sbin/isla-desplegar <sha>`;
   - las migraciones a mano, antes: `APP_REVISION=<sha> docker compose --env-file ~/config/app.env -f docker-compose.endurecido.yml run --rm api php artisan migrate --pretend`, revisar el SQL, y luego `migrate --force`. Toda migración tiene que ser compatible con la versión anterior, porque isla-desplegar no revierte migraciones;
   - la tabla de secretos por consumidor (`${ISLA_SECRETOS}/<consumidor>/<archivo>`, uid:gid):
     - app 82:82: `app_key`, `db_password`, `redis_password`, `aws_access_key_id`, `aws_secret_access_key`;
     - db 70:70: `db_admin_password` y `db_password` (la clave del rol de aplicación, con la que el init crea el rol);
     - redis 999:1000: `redis_password`;
     - cloudflared 65532:65532: `tunnel_token`;
   - las variables que interpola el compose;
   - que la entrada pública es el túnel (cloudflared → api:8000) y el backoffice sale solo por VPN.

   La sección vieja del runner `[self-hosted, isla-<slug>]` y de `desplegar.yml`/`migrar.yml` se reemplaza, no se deja contradictoria. En `docker-compose.prod.yml` solo cambian los comentarios de la Enmienda r2; el README aclara que la isla usa el endurecido.

7. **Rol de administración separado del rol de aplicación en PostgreSQL**, como calify (dev-71 lo encontró y dev-8e lo pidió como bloqueante de producción). Hoy, en `docker-compose.endurecido.yml:281-283`, `POSTGRES_USER=sistema` crea un superusuario con BYPASSRLS, y api, backoffice, worker y scheduler entran con ese mismo rol. Queda así:
   - **servicio `db`:**
     - `POSTGRES_USER: ${DB_ADMIN_USERNAME:-cotizador_admin}`, con `POSTGRES_PASSWORD_FILE: /run/secrets/db_admin_password`;
     - `COTIZADOR_DB_APP_USER: ${DB_USERNAME:-cotizador_app}` y `COTIZADOR_DB_APP_PASSWORD_FILE: /run/secrets/db_app_password`;
     - secretos `db_db_admin_password` (archivo `${ISLA_SECRETOS}/db/db_admin_password`) y `db_db_password` (archivo `${ISLA_SECRETOS}/db/db_password`, target `db_app_password`);
     - monta solo `./docker/postgres-rol-app/10-rol-de-aplicacion.sh:/docker-entrypoint-initdb.d/10-rol-de-aplicacion.sh:ro` (R3-1);
     - el healthcheck no cambia;
   - **app** (x-laravel): `DB_USERNAME: ${DB_USERNAME:-cotizador_app}`. Sigue con su `db_password`, que es la clave del rol de aplicación;
   - **script nuevo `docker/postgres-rol-app/10-rol-de-aplicacion.sh` (R3-1):** se copia el de calify-fit-api, `docker/postgres-init/10-rol-de-aplicacion.sh`, que se lee con `gh api` en modo solo lectura, cambiando el prefijo `CALIFY_` por `COTIZADOR_`. Crea el rol con `NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`, CONNECT y TEMPORARY sobre la base, y lo hace dueño de `public`. Rechaza que el rol de aplicación sea igual a POSTGRES_USER. La clave se lee dentro de psql, nunca por la línea de órdenes ni por el log. El archivo es ejecutable (`git update-index --chmod=+x`);
   - **migraciones:** corren con el rol de aplicación (`php artisan migrate`, desde un servicio de la app);
   - **dump de infra:** usa el rol de administración;
   - **README:** documenta los dos roles y el consumidor db con sus dos archivos.

   El cotizador no usa RLS ni `tenant_id` hoy (no hay `CREATE POLICY` en `database/`). Igual el rol de aplicación tiene que ser NOBYPASSRLS, para que una política futura no se salte.

## Tarea 1 (TDD): contrato del compose endurecido y de los workflows

### Tests

Primero los tests, en rojo contra develop:
- **`tests/Feature/DespliegueEndurecidoTest.php`.** Se ajusta a las decisiones 1–3, sin aflojar nada más:
  - redes;
  - quién está en qué red;
  - quién sale por `net-egress` (solo el worker);
  - el único `ports` permitido es el del backoffice, con exactamente ese valor y nada más;
  - `net-private-admin` no internal, con solo el backoffice;
  - `cloudflared` en `net-public-edge` y `net-api-core`, nunca en `net-data-vault`;
  - ningún servicio de la app con `build:`;
  - los cuatro de la app con exactamente esa `image:`;
  - no existen `gateway`, `cloudflared-admin`, `composer_auth`, `gateway_hmac_secret` ni `cloudflared_admin_tunnel_token`.
  - Los casos que hoy hablan del gateway y del túnel del admin se reescriben en esos términos.
- **`tests/Feature/WorkflowDeDespliegueTest.php`.** Se reescribe:
  - `desplegar.yml` y `migrar.yml` no existen;
  - ningún workflow de `.github/workflows/` (ni de `presets/*/archivos/.github/workflows/`, si existe) usa `self-hosted`;
  - `imagen.yml` cumple la decisión 4:
    - disparadores exactos;
    - condición del job exacta;
    - `ubuntu-24.04`;
    - permisos `contents: read` y, en el job, `packages: write`, sin otros;
    - el `docker build` con `--secret id=composer_auth,env=COMPOSER_GH_TOKEN`;
    - login con `--password-stdin`;
    - ninguna aparición de `:latest` ni de `docker tag`;
    - `docker push "$IMAGEN"`, y `jobs.imagen.env.IMAGEN` contiene `${{ github.sha }}` (ninguna `${{ … }}` dentro de un `run:`);
    - `secrets.` solo en los pasos de build y de login;
    - `docker logout` con `if: always()`.
- **Nuevo `tests/Feature/RolDeAplicacionPostgresTest.php`:**
  - **(a) Estático, corre siempre:** comprueba la decisión 7 sobre el compose:
    - POSTGRES_USER y el usuario de la app son distintos;
    - los secretos;
    - el montaje del init;
    - el script existe, es ejecutable y contiene la línea `NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`;
    - la clave no aparece como argumento.
  - **(b) Integración contra PostgreSQL**, solo cuando la conexión por omisión es `pgsql`, que es como corre la CI. Si no hay pgsql, `markTestSkipped('requiere PostgreSQL')`, y esto es lo único que puede saltarse:
    1. con la conexión de test, que es superusuario en la CI, crea un rol temporal ejecutando el SQL del heredoc del script, extraído del archivo y no copiado a mano;
    2. se conecta como ese rol y afirma que `rolsuper` y `rolbypassrls` son false para `current_user`;
    3. afirma que `CREATE ROLE x` falla;
    4. crea una tabla temporal de prueba con RLS habilitado (`ENABLE` + `FORCE`) y una política por `current_setting('app.tenant')`, con filas de dos tenants. Comprueba que el rol de aplicación, con `app.tenant='A'`, solo ve las filas de A y nunca las de B;
    5. limpia el rol y la tabla en un `finally`.
- **`tests/Feature/HigieneDeDespliegueTest.php:232`.** El caso «cada llamada a docker compose de los workflows de la isla…» se reemplaza por uno equivalente para el README: cada `docker compose` del README de la isla usa `--env-file` y `-f docker-compose.endurecido.yml`.
- **`tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`.** Se ajusta a los servicios y redes nuevos. Además exige que el README traiga:
  - el comando de `isla-desplegar` de la decisión 6;
  - la tabla de secretos con esos cuatro consumidores y sus uid:gid;
  - las migraciones a mano.
- **`tools/security/check-workflow-runners.sh` y `.test.sh`:** si permiten `[self-hosted, isla-*]`, se quita esa excepción y se agrega el caso en su `.test.sh` (un workflow con `[self-hosted, isla-x]` falla).

### Verificación

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo con `bash $S/verificar.sh isla-ghcr-sin-runner-r3 1 '<cmd>'`, desde la raíz del worktree `~/ai-worktrees/hefesto-cotizador-isla-ghcr`. Tf = los cinco archivos de test de arriba más `tests/Feature/CiSinXeonTest.php`.

- **Rojo**, antes de tocar workflows, compose o README: `--rojo 'env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php --log-junit .superpowers/minimax/isla-ghcr-sin-runner-r3/rojo-junit.xml'` → `rojo=1`, exit≠0.
- **Verde:**
  - `env APP_ENV=testing APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest tests/Feature/DespliegueEndurecidoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RolDeAplicacionPostgresTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/CiSinXeonTest.php` → exit 0;
  - `bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-runners.sh && bash tools/security/check-workflow-policy.sh` → exit 0;
  - `actionlint .github/workflows/imagen.yml` → exit 0. Si `actionlint` no está instalado, se escribe bloqueo.md y se PARA; no se instala nada;
  - `docker compose` NO se ejecuta. El YAML se valida en los tests con el parser que ya usan;
  - (r3) la suite completa `tests/Feature` NO se corre en local (sin `.env` ni base de datos): es la CI del PR y la registra el arquitecto;
  - `./vendor/bin/pint --dirty --format agent` → exit 0.
- **Commit único**, sin atribución a IA, ANTES de la verificación de árbol limpio:

  ```
  git -c core.fsmonitor=false commit --only -m "ci(despliegue): la imagen se publica en GHCR y la isla despliega con isla-desplegar, sin runner" -- <rutas>
  ```

  Rutas permitidas:
  - exactamente las de R3-5 (la regex de la Verificación final), ni una más.

## Verificación final

- `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'git fetch origin develop'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'test "$(git ls-tree HEAD docker/postgres-rol-app/10-rol-de-aplicacion.sh | cut -d" " -f1)" = 100755'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'red-team-fuzzer --base origin/develop .'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r3 final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only origin/develop...HEAD | grep -vxE "\.github/workflows/(imagen|desplegar|migrar)\.yml|docker-compose\.endurecido\.yml|README-despliegue\.md|CHANGELOG\.md|tests/Feature/(DespliegueEndurecido|WorkflowDeDespliegue|HigieneDeDespliegue|DocumentacionDelDespliegueEndurecido)Test\.php|tools/security/check-workflow-runners(\.test)?\.sh|docker/postgres-rol-app/10-rol-de-aplicacion\.sh|tests/Feature/RolDeAplicacionPostgresTest\.php|tests/Feature/CiSinXeonTest\.php|\.github/actionlint\.yaml|README\.md|\.env\.example|docker-compose\.prod\.yml")"'`
- **Evidencia remota**, la registra el arquitecto después del push y del PR: `ci-github.sh --repo Hefesto-spa/hefesto-cotizador --sha <HEAD>` en 0, y en el log de «Pint + Pest» el caso (b) de `RolDeAplicacionPostgresTest` en PASS (no saltado).

## Prohibido

- docker (ni `docker compose config`), push, PR, red (salvo `gh api` de solo lectura del script de calify y `git fetch origin develop`) e instalar paquetes;
- `--no-verify`, `core.hooksPath` y `*_OMITIR`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar `.env`, `.githooks` o `composer.*`;
- editar o borrar verificacion.txt;
- tocar claves YAML de `docker-compose.prod.yml`, o `docker-compose.yml`, `Dockerfile` o `supply-chain.yml`.

Si un resultado difiere del plan: bloqueo.md con la salida y PARA.

## Fuera de alcance

- El gateway del scaffold (`hefesto-gw` por digest y el contrato de firma del lado de la app).
- La entrada de la isla en infra-contabo (dev-71).
- Crear `main` y el primer despliegue (arquitecto, con hito de dev-8e).
- Firmar la imagen con cosign.

## Solo arquitecto

- **Paso 0:** `composer install` con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo.
- Después del APROBADO: push, PR a develop, `ci-github.sh`, y avisar a dev-71 de los nombres finales.

PLAN_LISTO
