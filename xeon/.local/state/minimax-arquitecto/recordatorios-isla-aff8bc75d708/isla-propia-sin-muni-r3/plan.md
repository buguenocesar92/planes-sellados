# isla-propia-sin-muni-r3: recordatorios despliega en su isla de Contabo (sin runner), sin rastros de infraestructura municipal y con entidad hefesto

Hefesto, zona sensible (despliegue, secretos y separación de entidades). Es un solo PR. Es la r2 de isla-propia-sin-muni. Construye sonnet y revisa Opus: es la excepción del AJUSTE del 6-dic, porque bloquea producción y Codex está sin cuota hasta el 10-dic. dev-8e fue avisado.

Decisión de César del 4-dic, vía dev-8e: recordatorios va a una isla propia en Contabo, igual que calify. La isla la crea dev-71 en infra-contabo con `runner: false`, por la auditoría A-2.

Codex está sin cuota hasta las 15:49 y agy queda fuera por regla de Brain, así que el plan no tuvo crítica previa. Lo critica Opus al revisar.

## Enmienda r3 (6-dic): por qué hay r3

La Tarea 1 de la r2 quedó hecha y commiteada (`aa37b38`). La r3 **no la rehace**: arranca desde ese commit y solo agrega la Tarea 2. La r2 paró en la verificación final (`../isla-propia-sin-muni-r2/bloqueo.md`): `red-team-fuzzer` sale 1 con dos `EXEC_VARIABLE` ALTO en tests que este PR toca:
- `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php:98` (`shell_exec('sh -c '.escapeshellarg($prefijo."\n".$cuerpo).' 2>&1')`);
- `tests/Unit/DockerComposeDesarrolloTest.php:138` (`exec(sprintf('php %s %s …', escapeshellarg(...), …), $salida, $estado)`).

Son anteriores al PR y hoy no explotables, pero un ALTO se corrige. La corrección quita el shell exterior y el armado de texto con `escapeshellarg` (en Migraciones el `sh -c` interior se queda: es lo que el test prueba), con `Symfony\Component\Process\Process` y el comando como **arreglo**.

La Tarea 2 está después de la Tarea 1, antes de la Verificación final.

## Enmienda r2 (6-dic): por qué hay r2 y qué cambia

La r1 dejó el cambio hecho y sin commitear en el árbol (63 rutas) y paró antes del commit. Su bloqueo está en `../isla-propia-sin-muni/bloqueo.md`. La r2 **sigue desde ese árbol**: no se descarta nada salvo lo que se dice abajo.

Decisiones del arquitecto sobre el bloqueo:
1. **La suite completa en local no es exigible.**
   - En el worktree no hay `.env` y no puede haberlo.
   - Varios tests necesitan MariaDB, y la única disponible es la del checkout principal, que no se toca.
   - Las suites corren en GitHub. La evidencia de la suite completa es la CI del PR, y la registra el arquitecto.
   - En local se corren los Tn y PHPStan, con una `APP_KEY` aleatoria SOLO en el entorno del proceso: `env APP_KEY="base64:$(openssl rand -base64 32)" …`. Nunca se escribe en un archivo ni se imprime.
2. **`.claude/skills/blade-livewire-design/SKILL.md`:**
   - se revierte a como está en origin/develop (`git checkout origin/develop -- <ruta>`);
   - esas menciones quedan como conocimiento de la skill, clase (D);
   - no se toca `~/.claude`;
   - `SkillsDelProyectoTest` tiene que quedar verde.
3. **Se aceptan las desviaciones 1 a 5 de la r1**, que son mejoras:
   - no hay servicio `scheduler`, porque el agendador corre en el worker;
   - `/readyz` nuevo con su test;
   - el entrypoint no se toca;
   - el worker usa el entrypoint de producción;
   - se quitan las referencias (I) extra.

   En los tests y en los textos del plan donde dice «app, worker y scheduler», vale «app y worker».
4. **`.scaffold-meta.json` se queda como está:** es un metadato histórico del generador.

   Las skills que nombran «muni-kit», `tools/aplicar-frontend-inertia-react.php` y `tools/paletas-de-entidad.php` también se quedan: son clase (D), código del generador. Se anotan en reporte.md.

**Verificación de la r2**, que reemplaza la línea «suite completa» de la Tarea 1:
- `env APP_KEY=… ~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest <Tn> tests/Feature/SkillsDelProyectoTest.php` → exit 0;
- `env APP_KEY=… ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → exit 0;
- `actionlint .github/workflows/*.yml` → exit 0;
- `./vendor/bin/pint --dirty --format agent` → exit 0.

(Solo r2, NO aplica a la r3: en la r3 nunca se usa `git stash`.) Para registrar el rojo de la r2 no hay que deshacer nada: la r2 registra el **verde**. El rojo válido es el de la r1 (`../isla-propia-sin-muni/verificacion.txt`, `rojo=1`). Si la compuerta pide un rojo de la r2, se registra `--rojo` del mismo comando de Tn sobre `git stash` del árbol, y después `git stash pop`. Hay que verificar que el pop no deje conflictos; si los deja, bloqueo.md y PARA.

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

## Contexto: Tarea 1 (hecha en aa37b38; en la r3 no se ejecuta ni se verifica)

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

Todo con `bash $S/verificar.sh isla-propia-sin-muni-r3 1 '<cmd>'`, desde la raíz del worktree `~/ai-worktrees/recordatorios-isla`, con `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Tn = los tests nuevos y los ajustados.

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

## Tarea 2 (r3): los tests no pasan comandos por el shell

Desde la raíz `~/ai-worktrees/recordatorios-isla`, con `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. `APP_KEY` aleatoria solo en el entorno del proceso; nunca se escribe ni se imprime. `APP_ENV` no se toca (phpunit.xml fija `testing`).

### Cambio exacto
- **`MigracionesNoSeAplicanSolasEnProduccionTest.php`**, helper que hoy arma `$prefijo` y llama a `shell_exec`: se ejecuta **`$cuerpo`** (el fragmento ya parcheado; NO `$script`, que es el entrypoint entero) y APP_ENV va por el entorno del proceso, no por texto de shell:
  ```php
  $proceso = new Process(['sh', '-c', $cuerpo], env: ['APP_ENV' => $appEnv ?? false]);
  $proceso->run();
  $salida = $proceso->getOutput().$proceso->getErrorOutput();
  expect($proceso->getExitCode())->toBe(0, 'Falló la evaluación del entrypoint de desarrollo: '.$salida);

  return $salida;
  ```
  Se elimina `$prefijo` (y su `escapeshellarg`). `false` en el env de Process quita la variable, que es el caso `null` (`unset APP_ENV`). Los 7 casos (`production`, `''`, `null`, `prod`, `staging`, `Production`, `local`) deben salir con 0; si alguno sale con otro código en el paso 4, bloqueo.md con la salida y PARA.
- **`DockerComposeDesarrolloTest.php`** (`declare(strict_types=1)`):
  ```php
  $proceso = new Process([PHP_BINARY, $herramienta, $destino, '8197', '3417']);
  $proceso->run();
  $salida = $proceso->getOutput().$proceso->getErrorOutput();

  expect($proceso->getExitCode())->toBe(0, 'parametrizar-puertos.php falló sobre el compose de este repo: '.$salida);
  ```
  Reemplaza las líneas 136-140 completas (`$salida = []`, `$estado = 0`, el `exec(...)` y la aserción con `implode`): no queda ni `$estado` ni `$salida = []`. Ninguna otra aserción cambia.
- El `use Symfony\Component\Process\Process;`: en `MigracionesNoSeAplicanSolasEnProduccionTest.php` (sin namespace ni otros `use`) va después de la línea en blanco que sigue a `<?php` y antes del docblock (lo que Pint deje ahí vale); en `DockerComposeDesarrolloTest.php`, junto a `use Symfony\Component\Yaml\Yaml;`, en orden alfabético. Nada más.

### Prohibido en la Tarea 2
- Comentarios o anotaciones de supresión (`nosec`, `nosemgrep`, `@phpstan-ignore` y similares), nombres de función dinámicos (`call_user_func('shell_'.'exec', …)`), o mover la ejecución a otro archivo para esquivar el escáner.
- Criterio comprobable, antes del commit: `git diff aa37b38 -- tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Unit/DockerComposeDesarrolloTest.php` solo contiene el reemplazo de las líneas 96-98 y 136-140 y las dos líneas `use` (más lo que Pint ajuste en esas líneas).
- Si el escáner marca el código nuevo (`new Process([...])`), bloqueo.md con la línea y PARA: no se busca otra forma de esquivarlo.

### Verificación (en este orden)
1. Rojo: `bash $S/verificar.sh isla-propia-sin-muni-r3 2 --rojo 'red-team-fuzzer --base origin/develop . ; test $? -ne 1'` → exit≠0 (solo sale 1 con un ALTO real; un 2 de la herramienta no cuenta). La salida debe listar `EXEC_VARIABLE` en `MigracionesNoSeAplicanSolasEnProduccionTest.php:98` y `DockerComposeDesarrolloTest.php:138`; si no, bloqueo.md y PARA.
2. Cambio.
3. `bash $S/verificar.sh isla-propia-sin-muni-r3 2 './vendor/bin/pint --dirty --format agent'` → exit 0 (antes de los tests, para probar el código final).
4. `bash $S/verificar.sh isla-propia-sin-muni-r3 2 'env APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Unit/DockerComposeDesarrolloTest.php'` → exit 0.
5. `bash $S/verificar.sh isla-propia-sin-muni-r3 2 'red-team-fuzzer --base origin/develop .'` → exit 0. Si sale 1 con un hallazgo en un archivo que la r3 no tocó, bloqueo.md con la línea y PARA, sin tocar ese archivo.
6. `bash $S/verificar.sh isla-propia-sin-muni-r3 2 'php -l tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php && php -l tests/Unit/DockerComposeDesarrolloTest.php'` → exit 0. (PHPStan analiza solo `app/`, `phpstan.neon:25-28`: no cubre este cambio.)
7. Commit, sin atribución a IA, antes de la verificación final: `git -c core.fsmonitor=false commit --only -m "test: los tests de despliegue ejecutan comandos sin pasar por el shell" -- tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Unit/DockerComposeDesarrolloTest.php`.

Después, la **Verificación final** de este plan. La Tarea 1 (arriba) ya está en `aa37b38`: no se re-ejecuta, no se re-verifica y no se re-commitea; sus comandos son solo contexto.

## Verificación final

- `bash $S/verificar.sh isla-propia-sin-muni-r3 final 'red-team-fuzzer --base origin/develop .'`
- `bash $S/verificar.sh isla-propia-sin-muni-r3 final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `bash $S/verificar.sh isla-propia-sin-muni-r3 final 'test -z "$(git status --short --untracked-files=all)" && ! git grep -nIE "vps-municipal|GH_PAT_MUNI|secretos-graneros|self-hosted, despliegue" -- . ":!CHANGELOG.md" ":!.superpowers"'`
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
