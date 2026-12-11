# calidad-seguridad-arnes-aislado: test-aislado.sh levanta su propia base efímera y deja de leer credenciales del stack

Anexo de `calidad-seguridad`, sellado aparte. Mismo worktree `~/ai-worktrees/hefesto-calidad-barrido`, misma rama
`feature/calidad-barrido-20261201`. Independiente de `calidad-seguridad-terreno-cola`: no comparten archivos.

Origen: barrido de calidad del 1-dic. `tools/dev/test-aislado.sh` saca el usuario y la clave de la base **del stack del
checkout principal** (`hefesto-scaffold-app-mariadb`) con `docker exec … printenv`, la usa como root con
`MARIADB_ROOT_PASSWORD` y además hace `docker inspect` de contenedores del stack. Leer el entorno o las credenciales de
contenedores o procesos ajenos queda prohibido.

## Decisión de diseño (arquitecto) y su porqué

Se implementa la **opción (a)**: el arnés crea y destruye **sus propios** contenedores. Nada de leer el entorno de
contenedores que no creó él.

- **Base propia efímera.** Un contenedor MariaDB (o Postgres con `TEST_AISLADO_MOTOR=postgres`) por corrida, con
  nombre único `test-aislado-<nombre>-$$-<8 hex de openssl rand>-db`, datos en `--tmpfs`, publicado **solo** en
  loopback con puerto elegido por Docker (`-p "127.0.0.1::3306"`, sin carreras por un puerto «libre»). La imagen sale del
  `image: mariadb:<tag>` / `image: postgres:<tag>` del `docker-compose.yml` de ESTE checkout (forzable con
  `TEST_AISLADO_IMAGEN_DB`).
- **Claves generadas al vuelo** con `openssl rand -hex 24` (48 hex). Viajan **solo** por `--env-file`, en archivos de
  `mktemp` con 0600: uno para la base (usuario, clave, clave root) y otro para Pest (`DB_USERNAME` y `DB_PASSWORD`, **sin**
  la root: mínimo privilegio). Nunca en argv (`ps` las mostraría a cualquier usuario del host), nunca en stdout/stderr.
- **Red propia** (`…-red`) con alias `db` para la base y un **redis propio** efímero (`…-redis`, alias `redis`, imagen del
  compose o `redis:7-alpine`). Hoy Pest usa el redis del stack por su red; si se pasa a una red propia sin redis, un test
  que lo toque daría un rojo falso que el constructor no puede ver (no corre Docker). Se conserva la paridad.
- **Limpieza en `trap … EXIT`**: `docker rm -f -v` de la base y el redis propios, `docker network rm` de la red propia y
  borrado de los dos env-file. Para que el trap corra, el `docker run` de Pest **deja de ser `exec`**: se corre, se guarda
  su código y se sale con él.
- **Espera de la base** con `docker exec` **sobre el contenedor propio** (`healthcheck.sh --connect --innodb_initialized`
  en MariaDB, `pg_isready -h 127.0.0.1` en Postgres), con tope `TEST_AISLADO_ESPERA` (90 s por omisión). Si no queda
  lista: falla cerrado con «no quedó lista», sin correr Pest, y limpia.
- **La imagen de la app** se sigue deduciendo del stack, pero **sin `inspect`**: se lee de
  `docker ps --format '{{.Names}} {{.Image}}'` (la misma lista de nombre e imagen que el script ya muestra como
  candidatos; no expone entorno ni credenciales) buscando exactamente `<prefijo>-app-frankenphp`. `TEST_AISLADO_IMAGEN`
  sigue mandando.
- **`TEST_AISLADO_DB` deja de existir**: si viene definida, el script sale con 2 y lo explica, antes de lanzar nada.
  Ignorarla en silencio haría creer a quien la pasa que corre contra la base que eligió.
- `--pint` y `--js` no cambian (salvo que la imagen se deduce sin `inspect`).

Lo que esta decisión **no** cubre, y se dice tal cual en la doc:
- la imagen de la app sigue saliendo del stack que corre (o de `TEST_AISLADO_IMAGEN`); construirla aparte es otro tema;
- `--parallel` sigue sin funcionar (el usuario solo es dueño de su base);
- cada corrida inicializa una base desde cero (unos segundos más de arranque) y suma ~1,25 GB de RAM mientras dura; va
  por `carga-segura` como hoy.

**Referencia validada.** El arquitecto armó una implementación de referencia en un directorio temporal (fuera del repo) y
comprobó que `aceptacion/test-aislado.bats` queda **7/7 en verde** con ella y **7/7 en rojo** con el script actual, y que
detecta estas mutaciones: `exec docker run` sin trap, publicar fuera de loopback, clave en argv, clave a stderr,
`rm` sin `-v` y base sin tmpfs. Los bloques de código de la Tarea 1 son esa referencia: el constructor puede escribirla
así o equivalente, siempre que los tests de aceptación pasen sin editarlos.

## Reglas para el constructor (obligatorias)

- **Prohibido** ejecutar `docker` real en cualquier forma (`docker run`, `exec`, `inspect`, `ps`, `compose`, `logs`,
  `cp`, `network`) y **prohibido** inspeccionar contenedores o procesos ajenos (`docker inspect`, `/proc/<pid>/environ`,
  `ps e`). **Prohibido** leer el entorno o las credenciales de otros procesos o contenedores. La base de pruebas de Pest
  la levanta el arquitecto; el constructor solo hace `source` de `env-tests.sh`.
- **Prohibido ejecutar `tools/dev/test-aislado.sh` directamente** (lanzaría Docker real). El script solo se ejercita a
  través de `tools/dev/tests/test-aislado.bats` y `tests/Generador/TestAisladoSimuladoTest.php`, que lo copian a un
  directorio temporal con un `docker` **falso** antepuesto al PATH. El `setup()` del bats aborta si el falso no gana en el
  PATH. No cambiar ese candado.
- **Prohibido** editar `verificacion.txt` a mano. Solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo, el que dice el plan: `bats` (1.13, el instalado: `/usr/bin/bats`) para
  `tools/dev/tests/*.bats`, como ya hace el repo (`docs/superpowers/arquitectura/nucleo-v6.md:576`, `bats tools/dev/tests/`),
  y Pest con `php artisan test` para `tests/Generador/`. No se cambia ni se agrega otro.
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Todo lo pesado (suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`. `bats` y `shellcheck` sobre un
  archivo son livianos y van directos.
- Para Pest: `source .superpowers/minimax/_base/env-tests.sh` antes. No crear ni leer `.env`.
- Tests de aceptación en `.superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/`, copiados **literales**:
  - `test-aislado.bats` va a `tools/dev/tests/test-aislado.bats` (archivo nuevo);
  - `TestAisladoSimuladoTest.php` **reemplaza** `tests/Generador/TestAisladoSimuladoTest.php`.
  Si uno no se puede cumplir, se escribe `bloqueo.md` con la salida exacta, sin editar el test.
- Nunca `set -x` en el script (imprimiría las claves); el bats lo prohíbe.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/` (el de la raíz), `composer.*`, `phpstan.neon` ni `phpunit.xml`.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-arnes-aislado <N|final> [--rojo] '<comando>'`.

## Diagnóstico

`tools/dev/test-aislado.sh` (222 líneas):
- `:14-15` (encabezado): «unido a la red del compose que ya corre (alcanza `db` y `redis`; no crea redes…)».
- `:24-26` (encabezado): base «creada con el usuario administrador del contenedor de la base leído de SU propio entorno».
- `:79-80`: `prefijo` sale del `container_name` del compose y `db_cont="${TEST_AISLADO_DB:-${prefijo}-app-${sufijo_db}}"`,
  es decir `hefesto-scaffold-app-mariadb` en el scaffold: **la base del stack del checkout principal**.
- `:83-95` `fallar_stack()`: lista candidatos `frankenphp|mariadb|postgres` con `docker ps` y pide `TEST_AISLADO_DB`.
- `:99`: `docker inspect "${prefijo}-app-frankenphp" --format '{{.Config.Image}}'` (inspect de un contenedor ajeno).
- `:165-167`: `docker inspect "$db_cont"` para ver si corre y para sacar su red (`.NetworkSettings.Networks`).
- `:172-177`: **`docker exec "$db_cont" printenv POSTGRES_USER|POSTGRES_PASSWORD|MARIADB_USER|MARIADB_PASSWORD`**, exportadas
  como `DB_USERNAME`/`DB_PASSWORD`. Es el hallazgo.
- `:183-192`: `docker exec … sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" …'` (usa la clave **root** del stack para
  `CREATE DATABASE` y `GRANT`) o `psql -U "$POSTGRES_USER"`.
- `:213`: `exec docker run … --network "$red"`: al ser `exec`, ningún `trap` correría después.
- `:216-217`: `-e DB_USERNAME -e DB_PASSWORD` (por entorno, no en argv: eso está bien y se conserva la idea con
  `--env-file`) y `REDIS_HOST=redis` del stack.

Lo que el script debe conservar (lo cobran tests existentes):
- `MOTOR_DB="${TEST_AISLADO_MOTOR:-mariadb}"` literal: `tools/aplicar-motor-db.php:319-325` lo reescribe a `postgres`
  y `tests/Generador/MotorPostgresTest.php:160-175` lo exige.
- `tests/Generador/TestAisladoViajaAlProyectoTest.php`: en el código (sin comentarios) no puede aparecer
  `hefesto-scaffold`; deben aparecer `container_name`, `docker-compose.yml`, `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN`,
  `core.fsmonitor=false`, `--user "$(id -u):$(id -g)"` y `sistema_def_${nombre}_test`; nada de `--dirty`.
  `TEST_AISLADO_DB` queda en el mensaje que rechaza la variable.
- `tests/Generador/Nucleo/ExclusionesTest.php:153,181,202-215` e `ImagenDelGatewayTest.php:225`: el script **viaja** al
  proyecto generado, y un `.bats` de `tools/dev/tests/` viaja salvo que pruebe un guion excluido. `test-aislado.bats`
  prueba `tools/dev/test-aislado.sh`, que viaja: el bats viaja también y el candado sigue verde.
- `tests/Generador/TestAisladoSimuladoTest.php` (330 líneas) ya ejercita el script con `docker` y `git` falsos. Tres
  pruebas codifican **el comportamiento prohibido** y se reemplazan (archivo de aceptación):
  `:250-265` («No corre hefesto-scaffold-app-mariadb»), `:291-309` (exige `docker exec` sobre
  `otro-proyecto-app-mariadb`) y `:311-329` (exige `exec` sobre `mi-sistema-app-mariadb`); su falso de `docker`
  (`:57-74`) responde a `inspect` y a `printenv`. El reemplazo conserva las cinco de `--pint` y las de deducción de
  imagen, su falso no sabe responder a `inspect`, y lo del camino de Pest pasa al bats.

Quién más usa el script:
- Documentación del repo: `CLAUDE.md:315-330`, `README.md:138-139`, `packages/hefesto-php/README.md:281`
  (`TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh nucleo …`: sigue funcionando igual).
- 67 `plan.md` de `~/ai-worktrees/*/.superpowers/minimax/` lo citan, todos con la interfaz
  `tools/dev/test-aislado.sh <nombre> [args de pest]`, que **no cambia**. Solo `hefesto-deps-ultimo/…/deps-ultimo/plan.md:138,235`
  pasaba `TEST_AISLADO_DB=hefesto-depsultimo-mariadb`; ese carril ya tiene `reporte.md` (cerrado). Con este cambio esa
  línea saldría con 2.
- `~/ai-worktrees/hefesto-cms-webhook-firma-inequivoca/.superpowers/minimax/cms-webhook-firma-inequivoca/plan.md:76,352,355,404,458`:
  el **arquitecto** corre `~/bin/carga-segura cwfi-… -- tools/dev/test-aislado.sh cwfi tests/Feature/…` sin variables. No
  depende de leer credenciales del stack: depende de la interfaz y de que haya una imagen de la app. Está en su propia
  rama con su propia copia del script, así que este cambio solo le llega al rebasar. Tras el rebase sigue funcionando y
  deja de necesitar la base del stack corriendo (sí la imagen del frankenphp o `TEST_AISLADO_IMAGEN`). Su línea 355
  («si `test-aislado.sh` no encuentra el stack…») sigue valiendo para la imagen.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Es un guion de shell con una función de limpieza en un `trap`.

## Tarea 1: base propia efímera, claves al vuelo, limpieza con trap y sin inspeccionar contenedores ajenos

Archivos:

1. **`tools/dev/tests/test-aislado.bats`**: copia literal de `aceptacion/test-aislado.bats`.
2. **`tests/Generador/TestAisladoSimuladoTest.php`**: reemplazo literal por `aceptacion/TestAisladoSimuladoTest.php`.
3. **`tools/dev/test-aislado.sh`**. El uso (`<nombre> [args de pest…]`, `--pint`, `--js`), la validación de `nombre`,
   `--js`, vendor/, public/build, `comun`, `--pint`, el `.env` vacío, `app_key` y `cuerpo_pest` **no cambian**. Cambia:

   a. **Bloque «contenedores del stack» (`:71-109`)** pasa a «imagen de la app y motor de la base»:
      - el `case` de `MOTOR_DB` suma `datos_db=/var/lib/mysql` (mariadb) y `datos_db=/var/lib/postgresql/data` (postgres);
        la línea `MOTOR_DB="${TEST_AISLADO_MOTOR:-mariadb}"` queda **literal**;
      - justo después: si `TEST_AISLADO_DB` no está vacía, mensaje a stderr que contenga `TEST_AISLADO_DB` y explique que
        el arnés levanta su propia base, y `exit 2`;
      - se elimina `db_cont` (`:80`); `prefijo` se calcula igual;
      - nueva `imagen_del_compose <nombre>`: primer `image: <nombre>:<tag>` del `docker-compose.yml` de `$raiz`;
      - `fallar_stack()` lista solo contenedores `frankenphp` (`grep -E -e '^[^ ]*frankenphp '`), encabezado
        «Contenedores frankenphp que SÍ corren (nombre imagen):», y sugiere solo `TEST_AISLADO_IMAGEN=<imagen>`;
      - la imagen, sin `inspect`:
        ```bash
        imagen="$(docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | awk -v n="${prefijo}-app-frankenphp" '$1 == n { print $2; exit }' || true)"
        ```
      - los mensajes de `fallar_stack` cuando no hay imagen quedan como hoy, cambiando «imagen del stack» por «imagen».
   b. **Bloque «base de datos y red del stack» y «credenciales» (`:162-193`)** se reemplaza entero por «base propia,
      efímera». Referencia validada:
      ```bash
      imagen_db="${TEST_AISLADO_IMAGEN_DB:-$(imagen_del_compose "$sufijo_db")}"
      [ -n "$imagen_db" ] || { echo "docker-compose.yml no declara 'image: ${sufijo_db}:<tag>': fíjala con TEST_AISLADO_IMAGEN_DB." >&2; exit 1; }
      imagen_redis="$(imagen_del_compose redis)"
      imagen_redis="${imagen_redis:-redis:7-alpine}"
      espera="${TEST_AISLADO_ESPERA:-90}"
      [[ "$espera" =~ ^[0-9]{1,4}$ ]] || { echo "TEST_AISLADO_ESPERA debe ser un entero de segundos." >&2; exit 2; }

      base="sistema_def_${nombre}_test"
      usuario_db=sistema
      propio="test-aislado-${nombre}-$$-$(openssl rand -hex 4)"
      db_propio="${propio}-db"
      redis_propio="${propio}-redis"
      red_propia="${propio}-red"
      env_db=""
      env_app=""
      # shellcheck disable=SC2329  # la invoca el trap
      limpiar() {
          local rc=$?
          trap - EXIT
          docker rm -f -v "$db_propio" "$redis_propio" >/dev/null 2>&1 || true
          docker network rm "$red_propia" >/dev/null 2>&1 || true
          rm -f -- "$env_db" "$env_app"
          exit "$rc"
      }
      trap limpiar EXIT
      trap 'exit 130' INT
      trap 'exit 143' TERM

      umask 077
      env_db="$(mktemp "${TMPDIR:-/tmp}/test-aislado-db.XXXXXX")"
      env_app="$(mktemp "${TMPDIR:-/tmp}/test-aislado-app.XXXXXX")"
      chmod 600 "$env_db" "$env_app"
      clave_app="$(openssl rand -hex 24)"
      if [ "$MOTOR_DB" = postgres ]; then
          printf 'POSTGRES_DB=%s\nPOSTGRES_USER=%s\nPOSTGRES_PASSWORD=%s\n' "$base" "$usuario_db" "$clave_app" >"$env_db"
      else
          printf 'MARIADB_DATABASE=%s\nMARIADB_USER=%s\nMARIADB_PASSWORD=%s\nMARIADB_ROOT_PASSWORD=%s\n' \
              "$base" "$usuario_db" "$clave_app" "$(openssl rand -hex 24)" >"$env_db"
      fi
      printf 'DB_USERNAME=%s\nDB_PASSWORD=%s\n' "$usuario_db" "$clave_app" >"$env_app"
      unset clave_app

      docker network create "$red_propia" >/dev/null
      docker run -d --name "$db_propio" --network "$red_propia" --network-alias db \
          --env-file "$env_db" -p "127.0.0.1::${puerto_db}" --tmpfs "${datos_db}:rw,size=1g" \
          --memory 1g --cpus 1 "$imagen_db" >/dev/null
      docker run -d --name "$redis_propio" --network "$red_propia" --network-alias redis \
          --memory 256m "$imagen_redis" >/dev/null

      lista=0
      for _ in $(seq 1 "$espera"); do
          if [ "$MOTOR_DB" = postgres ]; then
              docker exec "$db_propio" pg_isready -h 127.0.0.1 -U "$usuario_db" -d "$base" >/dev/null 2>&1 && { lista=1; break; }
          else
              docker exec "$db_propio" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && { lista=1; break; }
          fi
          sleep 1
      done
      [ "$lista" = 1 ] || { echo "La base propia ($db_propio) no quedó lista en ${espera} s." >&2; exit 1; }
      ```
      Notas que el bats exige: opciones y valores como **argumentos separados** (`--name X`, `--env-file X`, `-p X`,
      `--tmpfs X`, `--network X`; nada de `--opcion=valor`), `-d` literal en las corridas en segundo plano, y
      `rm -f -v` literal. El `trap` se instala **antes** de crear el primer archivo o contenedor.
   c. **El `docker run` de Pest (`:213-221`)** deja de ser `exec`:
      ```bash
      set +e
      docker run "${comun[@]}" --network "$red_propia" "${tty[@]}" --env-file "$env_app" \
          -e APP_ENV=testing -e APP_KEY="$app_key" \
          -e DB_CONNECTION="$conexion" -e DB_HOST=db -e DB_PORT="$puerto_db" -e DB_DATABASE="$base" \
          -e REDIS_HOST=redis -e REDIS_DB=14 -e REDIS_CACHE_DB=15 -e REDIS_PREFIX="def_${nombre}_" \
          -e REVERB_APP_ID=test-aislado -e REVERB_APP_KEY=test-aislado \
          -e REVERB_APP_SECRET="$(head -c 16 /dev/urandom | od -An -tx1 | tr -d ' \n')" \
          -e BASE="$base" \
          "$imagen" sh -c "$cuerpo_pest" pest "$@"
      rc=$?
      set -e
      exit "$rc"
      ```
      Desaparecen `export DB_USERNAME DB_PASSWORD` y `-e DB_USERNAME -e DB_PASSWORD`.
   d. **Línea `montaje_vendor` (`:118`)**: agregar encima `# shellcheck disable=SC2054  # las comas son opciones de --tmpfs`
      (aviso previo de nivel warning, falso positivo) para que `shellcheck -S warning` salga 0.
   e. **Encabezado (`:13-40`)**: reescribir «Qué hace» y «Límites» para que diga lo que hace ahora: base y redis propios y
      efímeros en una red propia, claves generadas al vuelo que viajan solo por `--env-file` 0600 y nunca se imprimen,
      puerto solo en `127.0.0.1`, datos en tmpfs, limpieza con `trap` (`rm -f -v`); la imagen de la app se deduce de
      `docker ps` o de `TEST_AISLADO_IMAGEN`; `TEST_AISLADO_IMAGEN_DB` y `TEST_AISLADO_ESPERA`; `TEST_AISLADO_DB` ya no se
      admite; «nunca lee el entorno ni las credenciales de contenedores que no creó». Prohibido que el encabezado nombre
      `hefesto-scaffold-app-mariadb` o use las palabras `inspect`/`printenv` como algo que el script hace. Se conserva el
      límite de `--parallel` y el de `--user`.

Verificación, primero en rojo (con los dos tests copiados y antes de tocar el script) y después en verde:
- `bats tools/dev/tests/test-aislado.bats`
- `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csaa-t1 -- php artisan test --compact tests/Generador/TestAisladoSimuladoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/ImagenDelGatewayTest.php'`

Rojo esperado: el bats 7/7 en rojo (el estático por `docker inspect`/`printenv`; los dinámicos porque el falso no
responde a `inspect`) y en Pest las pruebas nuevas de `TestAisladoSimuladoTest` (la imagen ya no se deduce con
`inspect`).

Y en verde, además:
- `shellcheck -S warning tools/dev/test-aislado.sh tools/dev/tests/test-aislado.bats` (exit 0). Nivel `warning`
  porque el script ya trae dos SC2016 de nivel info en `cuerpo_pest` (comillas simples a propósito) que no se tocan.
  Validado por el arquitecto con la referencia: 0.

## Tarea 2: la documentación dice lo que el script hace ahora

1. **`CLAUDE.md:315-330`** (párrafo «Tests desde un worktree…»): reemplazar «deduce contenedor MariaDB e imagen del
   `docker-compose.yml`» y la frase de `TEST_AISLADO_DB=<contenedor de la base>` por: levanta **su propia base y su propio
   redis, efímeros**, con claves generadas al vuelo que solo viajan por `--env-file` y se borran al terminar; **no lee
   credenciales de ningún contenedor ajeno**; la imagen de la app se deduce del frankenphp que corre (o
   `TEST_AISLADO_IMAGEN=<imagen>`); `TEST_AISLADO_IMAGEN_DB` fuerza la imagen de la base; `TEST_AISLADO_DB` ya no existe.
   Conservar `--pint`, `--parallel` y `--user`.
2. **`README.md:138-139`**: «(contenedor desechable con base propia…)» pasa a «(contenedor desechable con base y redis
   propios y efímeros; no lee credenciales de otros contenedores; `TEST_AISLADO_MOTOR=postgres` en proyectos Postgres)».

Verificación (solo verde; es texto):
- `bash -c 'grep -q "no lee credenciales de ningún contenedor ajeno" CLAUDE.md && grep -q "TEST_AISLADO_IMAGEN_DB" CLAUDE.md && ! grep -nE "TEST_AISLADO_DB=<|deduce contenedor MariaDB" CLAUDE.md README.md && grep -q "no lee credenciales de otros contenedores" README.md'`

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-seguridad-arnes-aislado final`:
1. `bash -c 'diff -q .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/test-aislado.bats tools/dev/tests/test-aislado.bats && diff -q .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/TestAisladoSimuladoTest.php tests/Generador/TestAisladoSimuladoTest.php'` (exit 0).
2. `bats tools/dev/tests/test-aislado.bats` (exit 0).
3. `shellcheck -S warning tools/dev/test-aislado.sh tools/dev/tests/test-aislado.bats` (exit 0).
4. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csaa-gen -- php artisan test --compact tests/Generador/TestAisladoSimuladoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/ImagenDelGatewayTest.php'` (exit 0).
5. `~/bin/carga-segura csaa-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0; el
   cambio no toca PHP de `app/` ni `tools/`, pero la regla es PHPStan completo).
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
7. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- tools/dev tests/Generador/TestAisladoSimuladoTest.php CLAUDE.md README.md)"'` (exit 0).

**[ARQUITECTO, no el constructor, cuando se levante la pausa de carga del Xeon]**: una corrida real de humo, fuera de la
compuerta del constructor:
`~/bin/carga-segura csaa-humo -- tools/dev/test-aislado.sh csaa tests/Unit` y, al terminar,
`docker ps -a --filter name=test-aislado-csaa --format '{{.Names}}'` y `docker network ls --filter name=test-aislado-csaa`
vacíos. Confirma que `healthcheck.sh --connect --innodb_initialized` existe en `mariadb:11` y que el tmpfs arranca.

## Fuera de alcance

- Construir la imagen de la app aparte del stack (hoy se deduce del frankenphp que corre o de `TEST_AISLADO_IMAGEN`).
- Hacer funcionar `--parallel` (con root propio se podría dar permiso sobre `_test_N`; es otra mejora).
- `make test` y `make cobertura`/`make mutacion`, que siguen usando el stack (`docker compose exec app`).
- Corregir los 67 planes que citan el script: la interfaz no cambia. El de `deps-ultimo` ya está cerrado.
- El plan `cms-webhook-firma-inequivoca` (otra rama): lo recibe al rebasar, sin cambios en su plan.
- Push y PR.

PLAN_LISTO
