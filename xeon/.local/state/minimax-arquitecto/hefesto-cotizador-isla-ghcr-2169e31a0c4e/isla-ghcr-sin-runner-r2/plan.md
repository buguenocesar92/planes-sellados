# isla-ghcr-sin-runner-r2: el cotizador publica su imagen en GHCR y se despliega con isla-desplegar, sin runner en la isla

Hefesto, zona sensible (despliegue, secretos, privilegios de base y superficie pública). Construye sonnet y revisa Opus: es la excepción del AJUSTE del 6-dic, porque bloquea producción y Codex está sin cuota hasta el 10-dic. dev-8e fue avisado.
Pedido de dev-8e del 4-dic. La isla la crea dev-71 en infra-contabo con `runner: false` (auditoría A-2: un runner permanente controla el dockerd rootless de la isla y puede leer sus secretos), igual que calify.
Nombres acordados con dev-71: slug `hefestocotizador`, entrada por túnel, backoffice solo por VPN en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`.
Sin crítica previa: Codex no tiene cuota hasta el 10-dic y agy queda fuera por regla de Brain. Lo critica Opus al revisar. El 6-dic se trajo develop por merge antes de re-sellar.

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
   - **login:** `echo "$GITHUB_TOKEN" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin`, con `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` solo en ese paso;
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

   La sección vieja del runner `[self-hosted, isla-<slug>]` y de `desplegar.yml`/`migrar.yml` se reemplaza, no se deja contradictoria. `docker-compose.prod.yml` no se toca; el README aclara que la isla usa el endurecido.

7. **Rol de administración separado del rol de aplicación en PostgreSQL**, como calify (dev-71 lo encontró y dev-8e lo pidió como bloqueante de producción). Hoy, en `docker-compose.endurecido.yml:281-283`, `POSTGRES_USER=sistema` crea un superusuario con BYPASSRLS, y api, backoffice, worker y scheduler entran con ese mismo rol. Queda así:
   - **servicio `db`:**
     - `POSTGRES_USER: ${DB_ADMIN_USERNAME:-cotizador_admin}`, con `POSTGRES_PASSWORD_FILE: /run/secrets/db_admin_password`;
     - `COTIZADOR_DB_APP_USER: ${DB_USERNAME:-cotizador_app}` y `COTIZADOR_DB_APP_PASSWORD_FILE: /run/secrets/db_app_password`;
     - secretos `db_db_admin_password` (archivo `${ISLA_SECRETOS}/db/db_admin_password`) y `db_db_password` (archivo `${ISLA_SECRETOS}/db/db_password`, target `db_app_password`);
     - monta `./docker/postgres-init:/docker-entrypoint-initdb.d:ro`;
     - el healthcheck no cambia;
   - **app** (x-laravel): `DB_USERNAME: ${DB_USERNAME:-cotizador_app}`. Sigue con su `db_password`, que es la clave del rol de aplicación;
   - **script nuevo `docker/postgres-init/10-rol-de-aplicacion.sh`:** se copia el de calify-fit-api, `docker/postgres-init/10-rol-de-aplicacion.sh`, que se lee con `gh api` en modo solo lectura, cambiando el prefijo `CALIFY_` por `COTIZADOR_`. Crea el rol con `NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`, CONNECT y TEMPORARY sobre la base, y lo hace dueño de `public`. Rechaza que el rol de aplicación sea igual a POSTGRES_USER. La clave se lee dentro de psql, nunca por la línea de órdenes ni por el log. El archivo es ejecutable (`git update-index --chmod=+x`);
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
    - el `push` lleva `${{ github.sha }}`;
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

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo con `bash $S/verificar.sh isla-ghcr-sin-runner-r2 1 '<cmd>'`, desde la raíz del worktree `~/ai-worktrees/hefesto-cotizador-isla-ghcr`. Tf = los cinco archivos de test de arriba más `tests/Feature/CiSinXeonTest.php`.

- **Rojo**, antes de tocar workflows, compose o README: `--rojo '~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest <Tf>'` → `rojo=1`, exit≠0.
- **Verde:**
  - `~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest <Tf>` → exit 0;
  - `bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-runners.sh && bash tools/security/check-workflow-policy.sh` → exit 0;
  - `actionlint .github/workflows/imagen.yml` → exit 0. Si `actionlint` no está instalado, se escribe bloqueo.md y se PARA; no se instala nada;
  - `docker compose` NO se ejecuta. El YAML se valida en los tests con el parser que ya usan;
  - `~/bin/carga-segura isla-ghcr -- ./vendor/bin/pest tests/Feature` → exit 0, para que nada más se rompa;
  - `./vendor/bin/pint --dirty --format agent` → exit 0.
- **Commit único**, sin atribución a IA, ANTES de la verificación de árbol limpio:

  ```
  git -c core.fsmonitor=false commit --only -m "ci(despliegue): la imagen se publica en GHCR y la isla despliega con isla-desplegar, sin runner" -- <rutas>
  ```

  Rutas permitidas:
  - `.github/workflows/imagen.yml`, `.github/workflows/desplegar.yml` y `.github/workflows/migrar.yml` (los dos últimos, borrados);
  - `docker-compose.endurecido.yml`;
  - `README-despliegue.md`;
  - `CHANGELOG.md`, con una entrada en `## [Unreleased]`;
  - los cuatro tests;
  - `tools/security/check-workflow-runners.sh` y `tools/security/check-workflow-runners.test.sh`;
  - `docker/postgres-init/10-rol-de-aplicacion.sh` y `tests/Feature/RolDeAplicacionPostgresTest.php`.

## Verificación final

- `bash $S/verificar.sh isla-ghcr-sin-runner-r2 final 'red-team-fuzzer --base origin/develop .'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r2 final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `bash $S/verificar.sh isla-ghcr-sin-runner-r2 final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only origin/develop HEAD | grep -vxE "\.github/workflows/(imagen|desplegar|migrar)\.yml|docker-compose\.endurecido\.yml|README-despliegue\.md|CHANGELOG\.md|tests/Feature/(DespliegueEndurecido|WorkflowDeDespliegue|HigieneDeDespliegue|DocumentacionDelDespliegueEndurecido)Test\.php|tools/security/check-workflow-runners(\.test)?\.sh|docker/postgres-init/10-rol-de-aplicacion\.sh|tests/Feature/RolDeAplicacionPostgresTest\.php|tests/Feature/CiSinXeonTest\.php|\.github/actionlint\.yaml|README\.md|\.env\.example|docker-compose\.prod\.yml")"'`
- **Evidencia remota**, la registra el arquitecto después del push y del PR: `ci-github.sh --repo Hefesto-spa/hefesto-cotizador --sha <HEAD>` en 0, y en el log de «Pint + Pest» el caso (b) de `RolDeAplicacionPostgresTest` en PASS (no saltado).

## Prohibido

- docker (ni `docker compose config`), push, PR, red (salvo `gh api` de solo lectura para leer el script de calify) e instalar paquetes;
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
