# isla-propia-sin-muni: recordatorios despliega en su isla de Contabo (sin runner), sin rastros de infraestructura municipal y con entidad hefesto

Hefesto, zona sensible (despliegue, secretos y separación de entidades). Es un solo PR. Construye sonnet y revisa Opus: es la excepción del AJUSTE del 6-dic, porque bloquea producción y Codex está sin cuota hasta el 10-dic. dev-8e fue avisado.

Decisión de César del 4-dic, vía dev-8e: recordatorios va a una isla propia en Contabo, igual que calify. La isla la crea dev-71 en infra-contabo con `runner: false`, por la auditoría A-2.

Codex está sin cuota hasta las 15:49 y agy queda fuera por regla de Brain, así que el plan no tuvo crítica previa. Lo critica Opus al revisar.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- **El job `desplegar`** de `.github/workflows/desplegar.yml` (~línea 485 del conjunto de workflows) usa `runs-on: [self-hosted, despliegue]`, que es el runner municipal `vps-municipal` (`README-despliegue.md:42-53`). Usarlo mezcla entidades. Todos los Despliegue de main quedaron cancelados (11, 14 y 21 de noviembre).
- **El job `construir`** del mismo workflow ya publica `ghcr.io/hefesto-spa/recordatorios:<sha>` en GitHub hosted, pero además empuja `:latest`.
- **`docker-compose.prod.yml`:**
  - publica `127.0.0.1:8000:8000` fijo (`:21`) y monta `./.env:/app/.env.host:ro` (`:23`, `:45`);
  - su cabecera dice «Sistemas Municipales Boilerplate» (`:2`) y cita `secretos-graneros` (`:68`).
- **`isla-desplegar`**, de infra-contabo (`roles/islas/files/isla-desplegar`):
  1. hace `pull` de la etiqueta inmutable, saltándose las imágenes con `build:`;
  2. corre `up -d --wait --no-build` con `APP_REVISION=<etiqueta>`;
  3. sondea `/readyz` dentro de cada servicio de `ISLA_READYZ_SERVICIOS`, con `curl http://localhost:8000/readyz` en el contenedor;
  4. si algo falla, vuelve a la etiqueta anterior.

  El `.env` de la isla lo escribe el host (`ISLA_ENV_FILE`, `/srv/islas/<slug>/config/app.env`) y trae `ISLA_SLUG`, `ISLA_BIND_IP`, `ISLA_PUERTO`, `ISLA_DATOS` y `ISLA_SUBRED`. La referencia del contrato es `hefesto-cotizador/docker-compose.prod.yml`, la versión de develop, que se puede leer con `gh api` en modo solo lectura: un servicio publica `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000`, `env_file: ${ISLA_ENV_FILE}` y los datos en bind mounts bajo `${ISLA_DATOS}`.
- **`scaffold.json`** dice `"entidad": "kraftdo"`.
- **Referencias municipales** (`grep -riE "muni|graneros|vps-municipal"`, sin vendor, node_modules ni composer.lock): tienen tres naturalezas distintas.
  - **(I) Infraestructura, cuentas, paquetes o código de origen municipal.** Se QUITAN. Ejemplos:
    - `README-despliegue.md` (runner `vps-municipal`);
    - `.mcp.json:52` (`GH_PAT_MUNI`);
    - `docker-compose.prod.yml:2,68`;
    - `tests/Feature/RedisDeProduccionTest.php:7` (`secretos-graneros`);
    - `tools/usar-paquete-compartido.php` y `docs/PAQUETE-COMPARTIDO.md` (paquetes `muni-graneros/*`);
    - `.ai/rules/composer.md:16-17`;
    - `Makefile:95-102` (`make new shared=muni`);
    - las menciones a `muni-graneros/laravel-muni-ui` en `.claude/skills/blade-livewire-design/SKILL.md`;
    - los `SKILL.md.bak-*`, que se borran: son respaldos sin versión útil;
    - `CHANGELOG.md` y comentarios que nombran repos municipales (`dispositivos-graneros`, `web-graneros`, `rrhh-graneros`, `consola-muni`) como origen de un gotcha: se reescriben sin nombrar el repo;
    - tests con fixtures municipales (`funcionaria@graneros.test`, «el correo del municipio»): pasan a datos neutros.
  - **(D) Dominio del producto.** Se CONSERVAN. Recordatorios avisa de obligaciones periódicas, y «patente municipal», «permiso de circulación» y «la comuna» son vocabulario del negocio. `database/data/comunas.csv` es un dato público.
  - **(P) Candados de probidad.** Se CONSERVAN: dicen que el producto NO es municipal y prohíben traer cosas de Graneros. Son `README.md:4-5,24-26,83`, `CLAUDE.md:16-35` y `tests/Guardrails/SinReferenciasMunicipalesInternasTest.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es configuración de despliegue, limpieza de referencias y tests de contrato.

## Decisiones (no se discuten en la construcción)

1. **Workflow de despliegue:**
   - se borra el job `desplegar` de `.github/workflows/desplegar.yml`;
   - el job `construir` queda y se renombra el archivo a `.github/workflows/imagen.yml`, con `name: Imagen`;
   - sigue publicando `ghcr.io/hefesto-spa/recordatorios:${{ github.sha }}` con sus comprobaciones, pero **sin `:latest`**: sin `docker tag … latest`, sin `push` de `latest` y sin `tags:` con `latest`;
   - disparadores: `push` a `main` (con sus `paths-ignore`) y `workflow_dispatch`;
   - el job lleva `if: github.repository == 'Hefesto-spa/recordatorios' && github.ref == 'refs/heads/main'`;
   - el workflow no puede tener ningún `self-hosted`.
2. **`docker-compose.prod.yml` pasa a ser autónomo, con el contrato ISLA_\*:**
   - `name: ${ISLA_SLUG:?…}`;
   - app, worker y scheduler usan `image: ${RECORDATORIOS_IMAGEN:-ghcr.io/hefesto-spa/recordatorios}:${APP_REVISION:?APP_REVISION sin definir}`, sin `build:`;
   - un único `ports`, en el servicio `app`: `"${ISLA_BIND_IP:?ISLA_BIND_IP sin definir}:${ISLA_PUERTO:?ISLA_PUERTO sin definir}:8000"`;
   - `env_file: ${ISLA_ENV_FILE:?ISLA_ENV_FILE sin definir}` en app, worker y scheduler, en lugar del montaje `./.env:/app/.env.host`. Si el entrypoint de producción exige `/app/.env.host`, se ajusta para que tome el entorno del proceso, sin escribir secretos en la imagen ni en el log, y se dice en reporte.md;
   - los datos en bind mounts bajo `${ISLA_DATOS:?…}`: storage, base y redis, cada uno en su subdirectorio;
   - sin `subnet` fija;
   - servicio `db`: MariaDB 11 (la imagen que ya usa el repo), con `container_name: ${ISLA_SLUG}-db`, `MARIADB_DATABASE: ${DB_DATABASE:-sistema}`, `MARIADB_USER: ${DB_USERNAME:-sistema}`, `MARIADB_PASSWORD: ${DB_PASSWORD:?…}` y `MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?…}`. El respaldo de infra-contabo hace dump de `recordatorios-db` con esos nombres;
   - base y Redis sin puertos;
   - healthcheck HTTP de `app` contra `/readyz`. Si la app no tiene `/readyz`, se agrega con un test: responde 200 cuando la base y Redis responden y 503 si no, sin filtrar detalles;
   - la cabecera y los comentarios no nombran sistemas ni repos municipales.
3. **README-despliegue.md se reescribe** para la isla sin runner. Explica:
   - que la imagen sale de `imagen.yml`, con el SHA de main como etiqueta;
   - el comando, como usuario de la isla y desde `~/repo`: `ISLA_COMPOSE_ARCHIVOS=docker-compose.prod.yml ISLA_READYZ_SERVICIOS=app /usr/local/sbin/isla-desplegar <sha>`;
   - las migraciones a mano antes del despliegue (`… run --rm app php artisan migrate --pretend`, revisar, y luego `--force`) y que tienen que ser compatibles con la versión anterior;
   - las variables que interpola el compose;
   - que el host escribe el `.env` desde sops.

   Ninguna mención a `vps-municipal`, a runners self-hosted ni a la red municipal.
4. **`scaffold.json`:** `"entidad": "hefesto"`. Si el repo valida los valores de `entidad` (tests, `tools/`, Makefile), el conjunto pasa a `hefesto`. `kraftdo` sale de lo que es configuración del proyecto; el texto histórico de CHANGELOG sobre KraftDo se queda.
5. **Limpieza de referencias**, según las tres clases del Diagnóstico:
   - las de clase (I) se quitan o se neutralizan;
   - las de clase (D) y (P) se conservan.

   Cada archivo de la clase (I) que se toca queda listado en reporte.md con una línea: «archivo:línea, qué era, qué quedó». También van ahí las coincidencias que quedan, cada una justificada como (D) o (P).

## Tarea 1 (TDD): contrato de despliegue en isla

### Tests nuevos o ajustados, en rojo contra develop

- **`tests/Feature/WorkflowDeDespliegueTest.php`**, que hoy valida el job con runner, se reescribe para la decisión 1:
  - `desplegar.yml` no existe y `imagen.yml` existe;
  - ningún workflow de `.github/workflows/` contiene `self-hosted`;
  - `imagen.yml` publica la etiqueta `${{ github.sha }}` y en ninguna parte aparece `latest`;
  - el `if` del job es el exacto;
  - los disparadores son los exactos.
  - El caso actual de `:228-232`, «sin nombres del sistema de origen», se conserva.
- **Nuevo `tests/Feature/ComposeDeIslaTest.php`**, que parsea `docker-compose.prod.yml` con el parser YAML que ya usa el repo y comprueba la decisión 2:
  - `name`;
  - la `image:` exacta en app, worker y scheduler, sin `build:`;
  - un solo `ports` en todo el archivo, con el valor exacto;
  - `env_file` con `ISLA_ENV_FILE` y ningún volumen que monte `.env`;
  - los volúmenes de datos bajo `${ISLA_DATOS`;
  - ningún `127.0.0.1`;
  - el healthcheck de `app` contra `/readyz`;
  - el `container_name` y las variables MARIADB_* del servicio `db` como en la decisión 2;
  - ningún nombre municipal en el archivo (`graneros`, `municipal`, `muni-`).
- **`tests/Feature/RedisDeProduccionTest.php`** y los demás tests que lean `docker-compose.prod.yml`: se ajustan sin aflojar lo que protegen.
- **Candado nuevo en `tests/Guardrails/SinInfraestructuraMunicipalTest.php`.** Ningún archivo versionado (fuera de `vendor/`, `node_modules/`, `composer.lock`, `database/data/`, `CHANGELOG.md`, `README.md`, `CLAUDE.md` y del propio candado de probidad) contiene `vps-municipal`, `GH_PAT_MUNI`, `secretos-graneros`, `muni-graneros/`, `laravel-muni-` ni `Muni\\`. Además, `scaffold.json` tiene `entidad = hefesto`.

### Verificación

Todo con `bash $S/verificar.sh isla-propia-sin-muni 1 '<cmd>'`, desde la raíz del worktree `~/ai-worktrees/recordatorios-isla`, con `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Tn = los tests nuevos y los ajustados.

- **Rojo**, antes de los cambios: `--rojo '~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest <Tn>'` → `rojo=1`, exit≠0.
- **Verde:**
  - `~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest <Tn>` → exit 0;
  - `~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest` → exit 0 (suite completa). Si algún test necesita una base que no hay en local, se escribe bloqueo.md con la lista y se PARA; no se salta ningún test;
  - `actionlint .github/workflows/*.yml` → exit 0;
  - `./vendor/bin/pint --dirty --format agent` → exit 0;
  - `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → exit 0, solo si hubo cambios PHP fuera de tests.
- **Commit único**, sin atribución a IA, ANTES de la verificación de árbol limpio:

  ```
  git -c core.fsmonitor=false commit --only -m "ci(despliegue): isla propia en Contabo sin runner, sin referencias a infraestructura municipal y entidad hefesto" -- <rutas>
  ```

  Los `.bak` se borran con `git rm` y entran en el mismo commit.

## Verificación final

- `bash $S/verificar.sh isla-propia-sin-muni final 'red-team-fuzzer --base origin/develop .'`
- `bash $S/verificar.sh isla-propia-sin-muni final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `bash $S/verificar.sh isla-propia-sin-muni final 'test -z "$(git status --short --untracked-files=all)" && ! git grep -nIE "vps-municipal|GH_PAT_MUNI|secretos-graneros|self-hosted, despliegue" -- . ":!CHANGELOG.md" ":!.superpowers"'`
- **Evidencia remota**, la registra el arquitecto después del push y del PR: CI del PR en verde con headRefOid = HEAD.

## Prohibido

- docker, push, PR, red (salvo `gh api` de solo lectura para leer el compose de referencia del cotizador) e instalar paquetes;
- `--no-verify`, `core.hooksPath` y `*_OMITIR`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar `.env`, `.githooks` o `composer.*`;
- editar o borrar verificacion.txt;
- traer cualquier cosa de repos municipales.

Si un resultado difiere del plan: bloqueo.md con la salida y PARA.

## Fuera de alcance

- La entrada de la isla en infra-contabo (dev-71).
- La release develop→main y el primer despliegue (arquitecto, con el hito de dev-8e).
- El túnel o gateway delante de la app: la isla publica por el borde en `ISLA_PUERTO`, igual que el contrato actual.

## Solo arquitecto

- **Paso 0:** `composer install` con COMPOSER_AUTH sacado de `gh auth token -u buguenocesar92`, sin imprimirlo.
- Después del APROBADO: push, PR a develop, CI, y pasarle a dev-71 los nombres finales.

PLAN_LISTO
