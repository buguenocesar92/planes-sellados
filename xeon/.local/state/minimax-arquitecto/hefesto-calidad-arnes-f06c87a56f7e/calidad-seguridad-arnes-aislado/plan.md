# calidad-seguridad-arnes-aislado: test-aislado.sh levanta su propia base efímera y deja de leer credenciales del stack

**Lugar de trabajo (único):** worktree `~/ai-worktrees/hefesto-calidad-arnes`, rama
`feature/calidad-arnes-aislado-20261201`, base `4ae6c3ef`. Todas las rutas relativas de este plan son relativas a ese
worktree. MariaDB de Pest del carril: la que indica `.superpowers/minimax/_base/env-tests.sh`. Se integra después en la
rama del barrido; eso lo hace el arquitecto, fuera de este plan.

Anexo de `calidad-seguridad`, sellado aparte. Independiente de `calidad-seguridad-terreno-cola`: no comparten archivos.

Origen: barrido de calidad del 1-dic. `tools/dev/test-aislado.sh` saca el usuario y la clave de la base **del stack del
checkout principal** (`hefesto-scaffold-app-mariadb`) con `docker exec … printenv`, la usa como root con
`MARIADB_ROOT_PASSWORD` y además hace `docker inspect` de contenedores del stack. Leer el entorno o las credenciales de
contenedores o procesos ajenos queda prohibido.

## Decisión de diseño (arquitecto) y su porqué

Se implementa la **opción (a)**: el arnés crea y destruye **sus propios** contenedores. Nada de leer el entorno ni la
configuración de contenedores que no creó él.

- **Base, redis y red propios, efímeros.** Por corrida: `test-aislado-<nombre>-$$-<8 hex de openssl rand>` como prefijo,
  con `-db`, `-redis`, `-pest` y `-red`. Todos los contenedores (incluido el de Pint) y la red llevan
  `--label hefesto.test-aislado=1`; los de Pest además `--label hefesto.test-aislado.corrida=<prefijo>`. Base, redis y
  Pest van con `--rm`: no choca con la espera de la base, porque la espera es `docker exec` sobre el contenedor propio
  y, si la base muere durante el arranque, el `exec` falla, se agota `TEST_AISLADO_ESPERA` y el script falla cerrado
  («no quedó lista»). `--rm` no cubre un SIGKILL del script (los contenedores siguen corriendo); para eso está la
  etiqueta y la poda (abajo).
- **Red `--internal` y sin puertos publicados.** La red se crea con `docker network create --internal`. La base y el
  redis **no publican ningún puerto**: nadie usa el puerto publicado, porque Pest entra por la red con los alias `db` y
  `redis` (el DNS embebido de Docker funciona en redes internas). Es más estricto que «publicar en 127.0.0.1»: con
  loopback, cualquier proceso o usuario del host podía conectarse a la base mientras dura la corrida; sin puerto, solo
  los contenedores de esa red. `--internal` promete **solo «sin salida externa»**: un test con una petición a
  Internet (SSRF por descuido, o un `Http::` sin `fake`) falla rápido en vez de salir. **No promete aislar del host**:
  según el modo de Docker (rootful, rootless con slirp4netns o pasta) y las reglas de iptables/nftables, el host o la
  puerta de enlace del bridge **podrían seguir alcanzables** desde la red interna, y con ellos los servicios del host
  que escuchan en esa IP o en todas. Riesgo residual, no verificado: lo mide el humo obligatorio del arquitecto (desde
  el contenedor de Pest hacia la IP del bridge y un puerto de un servicio del host) y su resultado queda registrado.
  Revisado: Pest no necesita Internet (vendor/ va montado; no hay `composer install` dentro; los tests usan
  `Http::fake`). Otro riesgo residual, no verificado: un test que hoy salga a Internet sin `fake` pasa a rojo; el humo
  lo mostraría y sería un defecto de ese test, no del arnés. El camino de Pint no usa red.
- **ADVERTENCIA: `TEST_AISLADO_IMAGEN` y `TEST_AISLADO_IMAGEN_DB` ejecutan el código de esa imagen.** La de la app corre
  con escritura sobre el checkout montado en `/app` (puede modificar `tools/`, `tests/`, `composer.json`… y, si se corre
  desde el checkout principal, donde `.git` es un directorio dentro de `/app`, también `.git/hooks`); la de la base corre en la red de Pest. Solo imágenes confiables. La advertencia va en el
  encabezado del script y en CLAUDE.md.
- **Claves generadas al vuelo** (`openssl rand -hex 24` para las de la base, `openssl rand -hex 16` para
  `REVERB_APP_SECRET`, `head -c 32 /dev/urandom | base64` para `APP_KEY`). Viajan **solo** por `--env-file`, en archivos
  de `mktemp` con `umask 077` y `chmod 600`: uno para la base (usuario, clave y clave root) y otro para Pest
  (`DB_USERNAME`, `DB_PASSWORD`, `APP_KEY`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`; **sin** la root). Ningún argumento de
  ninguna llamada a `docker` calza con `^(APP_KEY|[A-Z_]*(PASSWORD|SECRET|KEY))=` (`ps` muestra argv a cualquier
  usuario del host) y ningún valor generado sale por stdout ni stderr. **Docker guarda el entorno de `--env-file` en la
  configuración del contenedor** (visible con `docker inspect` para quien tenga el socket de Docker, que ya equivale a
  root): por eso las claves son desechables, distintas en cada corrida, y mueren con contenedores que se destruyen al
  salir.
- **Postgres: la cuenta de Pest es superusuario de una base efímera (se elige el matiz, no la cuenta separada).** En la
  imagen oficial `POSTGRES_USER` es superusuario. Separar una cuenta admin de init y una de app exigiría montar un
  script de init o un `docker exec psql` con la clave de la app (otro canal para un secreto) y podría romper migraciones
  que crean extensiones (pgvector u otras; no verificado), sin paridad con el stack ni con el CI, que hoy también usan
  `POSTGRES_USER` superusuario. El riesgo queda acotado por el diseño: base en tmpfs, red interna sin salida, sin
  puertos, contenedor destruido al terminar; lo peor que puede hacer el superusuario (`COPY … PROGRAM`) ocurre dentro
  de ese contenedor desechable. El matiz va escrito en el encabezado del script («la cuenta de Pest es superusuario de
  una base efímera») y en el CLAUDE.md. En MariaDB sí hay mínimo privilegio: `MARIADB_USER` solo tiene permisos sobre
  su base y Pest nunca recibe la clave root.
- **Borrar solo lo creado por esta corrida.** Cada recurso se registra en una variable (`red_creada`, `db_creado`,
  `redis_creado`, `pest_creado`, `env_db`, `env_app`) **después** de que su creación tuvo éxito; `limpiar()` borra solo
  los registrados. Si `network create` o un `run -d` fallan porque el nombre ya existe, ese recurso ajeno no se toca.
  El de Pest se registra **antes** de lanzarlo (un TERM a mitad de suite debe poder borrarlo) y se desregistra al
  volver: con `--rm` Docker ya lo quitó, y con código 125 (nombre tomado, imagen ausente) nunca fue de esta corrida.
  Riesgo residual documentado: un TERM que coincida con un 125 de Pest borraría un contenedor ajeno con el mismo
  nombre aleatorio; con `$$` + 32 bits aleatorios es despreciable.
- **Señales.** `trap limpiar EXIT`, `trap 'exit 130' INT`, `trap 'exit 143' TERM`, `trap 'exit 129' HUP`, instalados
  **antes** de crear el primer archivo o recurso. `limpiar()` hace `set +e` dentro, quita los traps, borra y sale con
  el `rc` que traía: nunca lo cambia. Un TERM que llega mientras corre Pest **se atiende cuando la suite termina**:
  bash difiere el trap hasta que vuelve el proceso en primer plano (`docker run`). Ctrl-C llega a todo el grupo de
  procesos: el `docker run` lo reenvía a Pest (`--sig-proxy` por omisión), Pest termina y entonces corre el trap.
- **Espera de la base** con `docker exec` **sobre el contenedor propio** (`healthcheck.sh --connect --innodb_initialized`
  en MariaDB, `pg_isready -h 127.0.0.1` en Postgres), con tope `TEST_AISLADO_ESPERA` que debe calzar con
  `^[1-9][0-9]{0,3}$` (90 s por omisión; 0, ceros iniciales, más de 4 cifras o texto salen con 2). **`healthcheck.sh`
  de `mariadb:11`: no verificado** en este host (que exista en la imagen, que `--connect` no dé verde con el servidor
  temporal del entrypoint). Lo confirma el humo del arquitecto: la primera migración de Pest no puede dar
  «Connection refused».
- **Imágenes por servicio del compose.** `campo_de_servicio <servicio> <clave>` lee las claves que cuelgan
  **directamente** de `services.<servicio>` en el `docker-compose.yml` de ESTE checkout (indentación del scaffold:
  servicio a 2 espacios, clave a 4; quita comillas y comentario final):
  - **base**: la `image:` del servicio `db`, tal cual, con el digest `@sha256:…` completo. Cero → falla explícito
    pidiendo `TEST_AISLADO_IMAGEN_DB`; varias → falla explícito; una referencia no literal (`${…}`, sin soporte de
    interpolación) → falla explícito. `TEST_AISLADO_IMAGEN_DB` reemplaza la del compose, pero debe ser una referencia
    literal válida (si no, sale con 2).
  - **motor, siempre**: la imagen de la base, **forzada o del compose**, tiene que ser del motor: el nombre del
    repositorio sin registro, etiqueta ni digest contiene `mariadb` o `postgres` según `MOTOR_DB`
    (`registro.local/mi-mariadb:1` vale para mariadb; `postgres:17-alpine` no). Si no, falla explícito con un mensaje
    que nombra la imagen, su origen, el motor y `TEST_AISLADO_IMAGEN_DB`, antes de crear nada.
  - **redis**: la `image:` del servicio `redis`; cero → `redis:7-alpine`; varias o no literal → falla explícito.
  - **app**: el `container_name` del servicio `app`; la imagen sale de `docker ps --format '{{.Names}} {{.Image}}'`
    (la lista de nombre e imagen que el script ya mostraba; no expone entorno ni credenciales), buscando exactamente
    ese nombre, digest incluido si `docker ps` lo muestra. Cero → `fallar_stack` (lista los frankenphp que corren y
    pide `TEST_AISLADO_IMAGEN`); varias → falla explícito. `TEST_AISLADO_IMAGEN` manda.
- **Recursos.** Pest `--memory 2g`; base `--memory 1536m --cpus 1` con `--tmpfs <datos>:rw,size=1g` (el tmpfs se
  cobra al cgroup del contenedor, de ahí 1536m); redis `--memory 256m`. **`carga-segura` no gobierna los cgroups de
  los contenedores**: cuelgan del demonio de Docker, no del proceso que lanzó el script. Los topes reales son los
  `--memory`. Pico por corrida: ~3,8 GB.
- **Pest sale con `--rm`** (viene en `comun`): el bats exige `--rm` en su `docker run` y que, tras un Pest exitoso y
  tras uno fallido, su nombre no quede sin `--rm` ni sin `rm -f -v`.
- **Limpieza en `trap … EXIT`**: `docker rm -f -v` de cada contenedor registrado (base, redis y Pest),
  `docker network rm` de la red registrada y borrado de los dos env-file. Para que el trap corra, el `docker run` de
  Pest **deja de ser `exec`**: se corre con `set +e`, se guarda su código y se sale con él.
- **Huérfanos y poda.** Tras un SIGKILL (el único caso que el trap no cubre), la limpieza manual por etiqueta, solo si
  no hay corridas en curso, queda documentada en el encabezado:
  `docker ps -aq --filter label=hefesto.test-aislado=1 | xargs -r docker rm -f -v` y
  `docker network prune -f --filter label=hefesto.test-aislado=1`. La poda automática del Xeon la suma el arquitecto
  (paso [ARQUITECTO] de la tarea final).
- **`TEST_AISLADO_DB` deja de existir**: si viene definida, el script sale con 2 y lo explica, antes de lanzar nada.
- `--pint` y `--js` no cambian (salvo que la imagen se deduce sin `inspect` y el contenedor de Pint lleva la etiqueta).

Lo que esta decisión **no** cubre, y se dice tal cual en la doc:
- la imagen de la app sigue saliendo del stack que corre (o de `TEST_AISLADO_IMAGEN`); construirla aparte es otro tema;
- `--parallel` sigue sin funcionar (el usuario solo es dueño de su base);
- cada corrida inicializa una base desde cero (unos segundos más de arranque);
- el compose no se interpola (una imagen con `${…}` se fuerza con la variable).

**Referencia validada (1-dic).** El arquitecto armó una implementación de referencia fuera del repo y comprobó, siempre
con un `docker` falso antepuesto al PATH: `aceptacion/test-aislado.bats` **21/21 en verde** con la referencia y
**21/21 en rojo** con el script actual (ronda 2 de la crítica incluida); `shellcheck -S warning` de la referencia y del
bats sale 0. Mutaciones que el bats mata: red sin `--internal`, puerto publicado, `APP_KEY` en argv, `rm` sin `-v`, base
sin registrar, borrar la base sin registro, borrar el de Pest siempre, sin trap HUP, redis sin alias, Pest sin
`--memory`, red sin etiqueta, regex de espera laxa, sin `network rm`, `exec docker run` para Pest, `limpiar()` que
cambia el rc, Pest sin `--rm`, `TEST_AISLADO_IMAGEN_DB` sin validar contra el motor. Una mutación equivalente
sobrevive (quitar el chequeo de «varias imágenes»: el chequeo de referencia literal la rechaza igual, porque dos
líneas no calzan con la regex). Los bloques de código de la Tarea 1 son esa referencia: el constructor puede escribirla
así o equivalente, siempre que los tests de aceptación pasen sin editarlos.

## Reglas para el constructor (obligatorias)

- **Prohibido** ejecutar `docker` real en cualquier forma (`docker run`, `exec`, `inspect`, `ps`, `compose`, `logs`,
  `cp`, `network`) y **prohibido** inspeccionar contenedores o procesos ajenos (`docker inspect`, `/proc/<pid>/environ`,
  `ps e`). **Prohibido** leer el entorno o las credenciales de otros procesos o contenedores. La base de pruebas de Pest
  la levanta el arquitecto; el constructor solo hace `source` de `env-tests.sh`.
- **Prohibido ejecutar `tools/dev/test-aislado.sh` directamente** (lanzaría Docker real). El script solo se ejercita a
  través de `tools/dev/tests/test-aislado.bats` y `tests/Generador/TestAisladoSimuladoTest.php`, que lo copian a un
  directorio temporal con un `docker` **falso** antepuesto al PATH. El `setup()` del bats aborta si el falso no gana en
  el PATH y el test PHP lanza una excepción si el falso no existe o no es ejecutable. No cambiar esos candados.
- **Prohibido** crear un ejecutable llamado `docker` en cualquier directorio del PATH (ni alias, ni función, ni enlace)
  fuera de los falsos que crean los propios tests en sus directorios temporales.
- **Prohibido** editar `.superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/**`, `~/.claude/skills/**` y
  `~/bin/**`. Prohibido editar `verificacion.txt` a mano: solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo: `bats` (1.13, el instalado: `/usr/bin/bats`) para `tools/dev/tests/*.bats`, como ya
  hace el repo (`docs/superpowers/arquitectura/nucleo-v6.md:576`), y Pest con `php artisan test` para
  `tests/Generador/`. No se cambia ni se agrega otro.
- **Carga.** El constructor ya corre entero dentro de
  `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh` (lo lanza el
  arquitecto). **Prohibido invocar `pesado-8c.sh` desde dentro**: pide el mismo candado `flock` y quedaría bloqueado
  para siempre. Todo lo pesado (suites de Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`. `bats` y
  `shellcheck` sobre un archivo son livianos y van directos. **Prohibido `nice` e `ionice`.**
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Para Pest: `source .superpowers/minimax/_base/env-tests.sh` antes. No crear ni leer `.env`.
- Tests de aceptación en `.superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/`, copiados **literales**:
  - `test-aislado.bats` va a `tools/dev/tests/test-aislado.bats` (archivo nuevo);
  - `TestAisladoSimuladoTest.php` **reemplaza** `tests/Generador/TestAisladoSimuladoTest.php`.
  Si uno no se puede cumplir, se escribe `bloqueo.md` con la salida exacta, sin editar el test.
  `aceptacion/humo-arquitecto.sh` es del arquitecto (docker real): **prohibido ejecutarlo, copiarlo al repo o
  registrarlo con `verificar.sh`**.
- **El `--rojo` y el verde se registran con el comando literalmente idéntico** (la compuerta indexa por tarea y comando
  literal). No renombrar ni reescribir un comando entre el rojo y el verde.
- Si `command -v red-team-fuzzer` o `command -v universal-pattern-detector` fallan, se escribe `bloqueo.md` con esa
  salida y **no se instalan**.
- Nunca `set -x` en el script (imprimiría las claves); el bats lo prohíbe.
- **Commits explícitos.** Cada tarea termina con un commit en español, sin `Co-Authored-By` ni atribución a IA. Como
  `git commit --only` no acepta archivos sin seguimiento, primero
  `git -c core.fsmonitor=false add -- <archivos nuevos exactos>` (nunca `-A`, nunca `.`), y luego
  `git -c core.fsmonitor=false commit --only -m '<mensaje>' -- <rutas exactas, incluidos los archivos nuevos>`.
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
- `:198` y `:217`: `APP_KEY` y `REVERB_APP_SECRET` viajan en argv (`-e APP_KEY="$app_key"`, `-e REVERB_APP_SECRET=…`).
- `:213`: `exec docker run … --network "$red"`: al ser `exec`, ningún `trap` correría después.
- `:216-217`: `-e DB_USERNAME -e DB_PASSWORD` (por entorno, no en argv) y `REDIS_HOST=redis` del stack.

Lo que el script debe conservar (lo cobran tests existentes):
- `MOTOR_DB="${TEST_AISLADO_MOTOR:-mariadb}"` literal: `tools/aplicar-motor-db.php:319-325` lo reescribe a `postgres`
  y `tests/Generador/MotorPostgresTest.php:160-175` lo exige. `aplicar-motor-db.php` deja el servicio `db` con
  `image: postgres:17-alpine` (`:109`), que la resolución por servicio lee igual.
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
  imagen, su falso no sabe responder a `inspect`, comprueba que el falso existe y es ejecutable antes de correr, y lo
  del camino de Pest pasa al bats.

Quién más usa el script:
- Documentación del repo: `CLAUDE.md:315-330`, `README.md:138-139`, `packages/hefesto-php/README.md:281`
  (`TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh nucleo …`: sigue funcionando igual).
- 67 `plan.md` de `~/ai-worktrees/*/.superpowers/minimax/` lo citan, todos con la interfaz
  `tools/dev/test-aislado.sh <nombre> [args de pest]`, que **no cambia**. Solo `hefesto-deps-ultimo/…/deps-ultimo/plan.md:138,235`
  pasaba `TEST_AISLADO_DB=hefesto-depsultimo-mariadb`; ese carril ya tiene `reporte.md` (cerrado). Con este cambio esa
  línea saldría con 2.
- `~/ai-worktrees/hefesto-cms-webhook-firma-inequivoca/.superpowers/minimax/cms-webhook-firma-inequivoca/plan.md:76,352,355,404,458`:
  el **arquitecto** corre `~/bin/carga-segura cwfi-… -- tools/dev/test-aislado.sh cwfi tests/Feature/…` sin variables.
  Depende de la interfaz y de que haya una imagen de la app; tras el rebase sigue funcionando y deja de necesitar la
  base del stack corriendo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Es un guion de shell con una función de limpieza en un `trap`.

## Tarea 1: base propia efímera, claves al vuelo, red interna, limpieza con trap y sin inspeccionar contenedores ajenos

Archivos:

1. **`tools/dev/tests/test-aislado.bats`**: copia literal de `aceptacion/test-aislado.bats` (archivo nuevo).
2. **`tests/Generador/TestAisladoSimuladoTest.php`**: reemplazo literal por `aceptacion/TestAisladoSimuladoTest.php`.
3. **`tools/dev/test-aislado.sh`**. El uso (`<nombre> [args de pest…]`, `--pint`, `--js`), la validación de `nombre`,
   `--js`, vendor/, public/build, `--pint`, el `.env` vacío y `cuerpo_pest` **no cambian**. Cambia:

   a. **Bloque «contenedores del stack» (`:71-109`)** pasa a «imagen de la app y motor de la base»:
      - el `case` de `MOTOR_DB` suma `datos_db=/var/lib/mysql` (mariadb) y `datos_db=/var/lib/postgresql/data`
        (postgres); la línea `MOTOR_DB="${TEST_AISLADO_MOTOR:-mariadb}"` queda **literal**;
      - justo después: si `TEST_AISLADO_DB` no está vacía, mensaje a stderr que la nombre y `exit 2`;
      - se eliminan `prefijo` y `db_cont`; entran `campo_de_servicio`, `imagen_de_servicio` y `cont_app`;
      - `fallar_stack()` lista solo contenedores `frankenphp` y sugiere solo `TEST_AISLADO_IMAGEN=<imagen>`.
      Referencia:
      ```bash
      # campo_de_servicio <servicio> <clave>: cada valor de `<clave>:` que cuelga DIRECTAMENTE
      # de services.<servicio> en el docker-compose.yml de ESTE checkout, uno por línea, sin
      # comillas ni comentario final. Indentación del scaffold: servicio a 2 espacios, clave a 4.
      campo_de_servicio() {
          awk -v s="$1" -v k="$2" -v q="'" '
              function limpio(v) {
                  sub(/[[:space:]]+#.*$/, "", v); sub(/[[:space:]]+$/, "", v)
                  if (substr(v, 1, 1) == "\"" || substr(v, 1, 1) == q) v = substr(v, 2, length(v) - 2)
                  return v
              }
              /^[^[:space:]#]/ { en_servicios = ($0 ~ /^services:[[:space:]]*$/); dentro = 0; next }
              en_servicios && /^  [^[:space:]#]/ {
                  n = $0; sub(/^  /, "", n); sub(/:.*$/, "", n); n = limpio(n); dentro = (n == s); next
              }
              en_servicios && dentro && index($0, "    " k ":") == 1 {
                  v = substr($0, length(k) + 6); sub(/^[[:space:]]+/, "", v); print limpio(v)
              }
          ' "$raiz/docker-compose.yml"
      }

      # imagen_de_servicio <servicio>: la imagen del servicio, tal cual (digest incluido). Vacío si
      # no declara ninguna; sale con 1 si declara varias o si usa interpolación.
      imagen_de_servicio() {
          local valores n
          valores="$(campo_de_servicio "$1" image)"
          n="$(grep -c . <<<"$valores" || true)"
          if [ "$n" -gt 1 ]; then
              echo "docker-compose.yml: el servicio '$1' declara $n imágenes; esperaba una." >&2
              return 1
          fi
          if [ -n "$valores" ] && ! [[ "$valores" =~ ^[A-Za-z0-9][A-Za-z0-9._/:@-]*$ ]]; then
              echo "docker-compose.yml: la imagen del servicio '$1' no es una referencia literal (sin \${…}): fíjala por variable." >&2
              return 1
          fi
          printf '%s' "$valores"
      }

      cont_app="$(campo_de_servicio app container_name | head -n 1)"
      fallar_stack() {
          local candidatos
          candidatos="$(docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | grep -E -e '^[^ ]*frankenphp ' | sed 's/^/  /' || true)"
          {
              echo "$1"
              echo "Contenedores frankenphp que SÍ corren (nombre imagen):"
              echo "${candidatos:-  (ninguno)}"
              echo "Si alguno es la imagen de ESTE proyecto, fuérzala:"
              echo "  TEST_AISLADO_IMAGEN=<imagen> $0 $nombre ..."
          } >&2
          exit 1
      }
      if [ -n "${TEST_AISLADO_IMAGEN:-}" ]; then
          imagen="$TEST_AISLADO_IMAGEN"
      elif [ -n "$cont_app" ]; then
          coincidencias="$(docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | awk -v n="$cont_app" '$1 == n { print $2 }' || true)"
          if [ "$(grep -c . <<<"$coincidencias" || true)" -gt 1 ]; then
              fallar_stack "Hay varias imágenes para $cont_app en docker ps: no elijo ninguna."
          fi
          imagen="$coincidencias"
      else
          imagen=""
      fi
      if [ -z "$imagen" ]; then
          if [ -n "$cont_app" ]; then
              fallar_stack "No pude deducir la imagen: no corre $cont_app (container_name del servicio app en docker-compose.yml)."
          else
              fallar_stack "No pude deducir la imagen: el servicio app de docker-compose.yml no declara container_name."
          fi
      fi
      ```
   b. **`comun`** suma `--label "$etiqueta"` (con `etiqueta=hefesto.test-aislado=1` definida justo antes), y la línea
      `montaje_vendor` lleva encima `# shellcheck disable=SC2054  # las comas son opciones de --tmpfs` (falso positivo
      de nivel warning) para que `shellcheck -S warning` salga 0.
   c. **Bloques «base de datos y red del stack» y «credenciales» (`:162-193`)** se reemplazan enteros por «imágenes de
      la base y del redis propios» y «base, redis y red propios, efímeros». Referencia:
      ```bash
      if [ -n "${TEST_AISLADO_IMAGEN_DB:-}" ]; then
          imagen_db="$TEST_AISLADO_IMAGEN_DB"
          origen_db=TEST_AISLADO_IMAGEN_DB
          [[ "$imagen_db" =~ ^[A-Za-z0-9][A-Za-z0-9._/:@-]*$ ]] \
              || { echo "TEST_AISLADO_IMAGEN_DB no es una referencia de imagen válida." >&2; exit 2; }
      else
          imagen_db="$(imagen_de_servicio db)" || exit 1
          [ -n "$imagen_db" ] || { echo "docker-compose.yml: el servicio db no declara image: fíjala con TEST_AISLADO_IMAGEN_DB." >&2; exit 1; }
          origen_db="el servicio db de docker-compose.yml"
      fi
      # La imagen (forzada o del compose) tiene que ser del motor: el nombre del repositorio, sin
      # registro, etiqueta ni digest, contiene mariadb o postgres según MOTOR_DB.
      repo_db="${imagen_db%%@*}"
      repo_db="${repo_db##*/}"
      repo_db="${repo_db%%:*}"
      case "$repo_db" in
          *"$sufijo_db"*) ;;
          *) echo "La imagen de la base ($imagen_db, de $origen_db) no es de $sufijo_db (TEST_AISLADO_MOTOR=$MOTOR_DB): usa una imagen de $sufijo_db en TEST_AISLADO_IMAGEN_DB." >&2; exit 1 ;;
      esac
      imagen_redis="$(imagen_de_servicio redis)" || exit 1
      imagen_redis="${imagen_redis:-redis:7-alpine}"
      espera="${TEST_AISLADO_ESPERA:-90}"
      [[ "$espera" =~ ^[1-9][0-9]{0,3}$ ]] || { echo "TEST_AISLADO_ESPERA debe ser un entero de segundos entre 1 y 9999." >&2; exit 2; }

      base="sistema_def_${nombre}_test"
      usuario_db=sistema
      propio="test-aislado-${nombre}-$$-$(openssl rand -hex 4)"
      db_propio="${propio}-db"
      redis_propio="${propio}-redis"
      pest_propio="${propio}-pest"
      red_propia="${propio}-red"
      # Cada recurso se registra SOLO si su creación tuvo éxito; limpiar() borra solo esos.
      env_db=""
      env_app=""
      red_creada=""
      db_creado=""
      redis_creado=""
      pest_creado=""
      # shellcheck disable=SC2329  # la invoca el trap
      limpiar() {
          local rc=$?
          set +e
          trap - EXIT INT TERM HUP
          [ -z "$pest_creado" ] || docker rm -f -v "$pest_propio" >/dev/null 2>&1
          [ -z "$redis_creado" ] || docker rm -f -v "$redis_propio" >/dev/null 2>&1
          [ -z "$db_creado" ] || docker rm -f -v "$db_propio" >/dev/null 2>&1
          [ -z "$red_creada" ] || docker network rm "$red_propia" >/dev/null 2>&1
          [ -z "$env_db" ] || rm -f -- "$env_db"
          [ -z "$env_app" ] || rm -f -- "$env_app"
          exit "$rc"
      }
      trap limpiar EXIT
      trap 'exit 130' INT
      trap 'exit 143' TERM
      trap 'exit 129' HUP

      umask 077
      env_db="$(mktemp "${TMPDIR:-/tmp}/test-aislado-db.XXXXXX")"
      env_app="$(mktemp "${TMPDIR:-/tmp}/test-aislado-app.XXXXXX")"
      chmod 600 "$env_db" "$env_app"
      clave_db="$(openssl rand -hex 24)"
      if [ "$MOTOR_DB" = postgres ]; then
          printf 'POSTGRES_DB=%s\nPOSTGRES_USER=%s\nPOSTGRES_PASSWORD=%s\n' "$base" "$usuario_db" "$clave_db" >"$env_db"
      else
          printf 'MARIADB_DATABASE=%s\nMARIADB_USER=%s\nMARIADB_PASSWORD=%s\nMARIADB_ROOT_PASSWORD=%s\n' \
              "$base" "$usuario_db" "$clave_db" "$(openssl rand -hex 24)" >"$env_db"
      fi
      # Todo lo que se parezca a una clave va aquí, nunca en argv. La de la app no lleva la root.
      printf 'DB_USERNAME=%s\nDB_PASSWORD=%s\nAPP_KEY=base64:%s\nREVERB_APP_KEY=test-aislado\nREVERB_APP_SECRET=%s\n' \
          "$usuario_db" "$clave_db" "$(head -c 32 /dev/urandom | base64)" "$(openssl rand -hex 16)" >"$env_app"
      unset clave_db

      docker network create --internal --label "$etiqueta" --label "hefesto.test-aislado.corrida=$propio" "$red_propia" >/dev/null
      red_creada=1
      docker run -d --rm --name "$db_propio" --label "$etiqueta" --label "hefesto.test-aislado.corrida=$propio" \
          --network "$red_propia" --network-alias db --env-file "$env_db" \
          --tmpfs "${datos_db}:rw,size=1g" --memory 1536m --cpus 1 "$imagen_db" >/dev/null
      db_creado=1
      docker run -d --rm --name "$redis_propio" --label "$etiqueta" --label "hefesto.test-aislado.corrida=$propio" \
          --network "$red_propia" --network-alias redis --memory 256m "$imagen_redis" >/dev/null
      redis_creado=1

      # Espera con `docker exec` SOBRE EL CONTENEDOR PROPIO. healthcheck.sh de mariadb:11: no verificado
      # en este host (lo confirma el humo del arquitecto).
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
      Se elimina la línea `app_key="base64:…"` (la clave va al env-file). Notas que el bats exige: opciones y valores
      como **argumentos separados** (`--name X`, `--env-file X`, `--tmpfs X`, `--network X`, `--network-alias X`,
      `--label X`, `--memory X`; nada de `--opcion=valor`), `-d` literal en las corridas en segundo plano, `rm -f -v`
      literal, ningún `-p`/`--publish`, y el `trap` instalado **antes** de crear el primer archivo o recurso.
   d. **El `docker run` de Pest (`:213-221`)** deja de ser `exec`:
      ```bash
      # Sin `exec`: el trap tiene que correr después. Se registra antes de lanzarlo para que un
      # TERM a mitad de suite lo borre; si docker mismo falla (125: nombre tomado, imagen ausente)
      # no lo creó esta corrida y no se toca.
      pest_creado=1
      set +e
      docker run "${comun[@]}" --name "$pest_propio" --label "hefesto.test-aislado.corrida=$propio" \
          --memory 2g --network "$red_propia" "${tty[@]}" --env-file "$env_app" \
          -e APP_ENV=testing \
          -e DB_CONNECTION="$conexion" -e DB_HOST=db -e DB_PORT="$puerto_db" -e DB_DATABASE="$base" \
          -e REDIS_HOST=redis -e REDIS_DB=14 -e REDIS_CACHE_DB=15 -e REDIS_PREFIX="def_${nombre}_" \
          -e REVERB_APP_ID=test-aislado \
          -e BASE="$base" \
          "$imagen" sh -c "$cuerpo_pest" pest "$@"
      rc=$?
      set -e
      # Con --rm, Docker ya lo quitó al terminar; con 125 nunca fue de esta corrida.
      pest_creado=""
      exit "$rc"
      ```
      Desaparecen `export DB_USERNAME DB_PASSWORD`, `-e DB_USERNAME -e DB_PASSWORD`, `-e APP_KEY=…`,
      `-e REVERB_APP_KEY=…` y `-e REVERB_APP_SECRET=…`.
   e. **Encabezado (`:13-40`)**: reescribir «Qué hace» y «Límites» para que diga lo que hace ahora: base y redis propios
      y efímeros en una red propia `--internal`, sin puertos publicados, alias `db` y `redis`; nombres únicos y
      etiqueta `hefesto.test-aislado=1`; «nunca lee el entorno ni las credenciales de contenedores que no creó»;
      claves generadas al vuelo que viajan solo por `--env-file` 0600 y nunca se imprimen ni van en argv, con la nota
      de que Docker guarda ese entorno en la configuración de sus contenedores (por eso desechables y por corrida);
      datos en tmpfs; topes `--memory` y que carga-segura no gobierna los cgroups de los contenedores; limpieza con
      trap (EXIT, INT, TERM, HUP) solo de lo creado, y que un TERM durante Pest se atiende al terminar la suite;
      imágenes por servicio (`db`, `redis`, `container_name` de `app`), `TEST_AISLADO_IMAGEN_DB`, `TEST_AISLADO_IMAGEN`,
      `TEST_AISLADO_ESPERA`; `TEST_AISLADO_DB` ya no se admite; en postgres, «la cuenta de Pest es superusuario de una
      base efímera»; en mariadb, sin la clave root; la imagen de la base, forzada o no, validada contra el motor; la
      **ADVERTENCIA** de que `TEST_AISLADO_IMAGEN` y `TEST_AISLADO_IMAGEN_DB` ejecutan el código de esa imagen (la de la
      app con escritura sobre el checkout montado): solo imágenes confiables. En «Límites»: `--parallel`, red interna
      «sin salida externa» (un test que salga a Internet falla; el host o la puerta de enlace del bridge podrían seguir
      alcanzables), compose sin interpolación, la limpieza por etiqueta tras un SIGKILL (los dos comandos de arriba)
      y `--user`. Prohibido que el encabezado nombre `hefesto-scaffold-app-mariadb` o use las palabras
      `inspect`/`printenv` como algo que el script hace.

Verificación, primero en rojo (con los dos tests copiados y antes de tocar el script) y después en verde, **con el
comando literalmente idéntico**:
- `bats tools/dev/tests/test-aislado.bats`
- `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csaa-t1 -- php artisan test --compact tests/Generador/TestAisladoSimuladoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/ImagenDelGatewayTest.php'`

Rojo esperado: el bats 21/21 en rojo (validado por el arquitecto con el script actual) y en Pest las pruebas nuevas de
`TestAisladoSimuladoTest` (la imagen ya no se deduce con `inspect`).

Y en verde, además:
- `shellcheck -S warning tools/dev/test-aislado.sh tools/dev/tests/test-aislado.bats` (exit 0). Nivel `warning`
  porque el script ya trae dos SC2016 de nivel info en `cuerpo_pest` (comillas simples a propósito) que no se tocan.
  Validado por el arquitecto con la referencia: 0.

Commit de la tarea:
```bash
git -c core.fsmonitor=false add -- tools/dev/tests/test-aislado.bats
git -c core.fsmonitor=false commit --only -m 'test-aislado.sh levanta su propia base, redis y red interna efímeros y deja de leer credenciales del stack' -- tools/dev/test-aislado.sh tools/dev/tests/test-aislado.bats tests/Generador/TestAisladoSimuladoTest.php
```

## Tarea 2: la documentación dice lo que el script hace ahora

1. **`CLAUDE.md:315-330`** (párrafo «Tests desde un worktree…»): reemplazar «deduce contenedor MariaDB e imagen del
   `docker-compose.yml`» y la frase de `TEST_AISLADO_DB=<contenedor de la base>` por: levanta **su propia base y su
   propio redis, efímeros, en una red interna sin puertos publicados**, con claves generadas al vuelo que solo viajan
   por `--env-file` y se borran al terminar; **no lee credenciales de ningún contenedor ajeno**; la imagen de la app se
   deduce del contenedor del servicio `app` que corre (o `TEST_AISLADO_IMAGEN=<imagen>`); `TEST_AISLADO_IMAGEN_DB` fuerza
   la imagen de la base; `TEST_AISLADO_DB` ya no existe; en postgres la cuenta de Pest es superusuario de una base
   efímera; restos de un SIGKILL: limpieza por la etiqueta `hefesto.test-aislado=1`; la red es interna «sin salida
   externa» (el host podría seguir alcanzable); y la advertencia literal «`TEST_AISLADO_IMAGEN` y
   `TEST_AISLADO_IMAGEN_DB` ejecutan código con escritura sobre el checkout montado: solo imágenes confiables».
   Conservar `--pint`, `--parallel` y `--user`.
2. **`README.md:138-139`**: «(contenedor desechable con base propia…)» pasa a «(contenedor desechable con base y redis
   propios y efímeros; no lee credenciales de otros contenedores; `TEST_AISLADO_MOTOR=postgres` en proyectos Postgres)».

Verificación (solo verde; es texto):
- `bash -c 'grep -q "no lee credenciales de ningún contenedor ajeno" CLAUDE.md && grep -q "TEST_AISLADO_IMAGEN_DB" CLAUDE.md && grep -q "hefesto.test-aislado=1" CLAUDE.md && grep -q "solo imágenes confiables" CLAUDE.md && ! grep -nE "TEST_AISLADO_DB=<|deduce contenedor MariaDB" CLAUDE.md README.md && grep -q "no lee credenciales de otros contenedores" README.md'`

Commit de la tarea:
```bash
git -c core.fsmonitor=false commit --only -m 'Documenta que test-aislado.sh usa base y redis propios y no lee credenciales ajenas' -- CLAUDE.md README.md
```

## Tarea final: verificación completa

Comprobación previa (si algo falta, `bloqueo.md` con la salida, sin instalar nada):
`bash -c 'test -x ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh && test -x ~/bin/carga-segura && test -d .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion && command -v red-team-fuzzer && command -v universal-pattern-detector'`

Registrar con `verificar.sh calidad-seguridad-arnes-aislado final`:
1. `bash -c 'diff -q .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/test-aislado.bats tools/dev/tests/test-aislado.bats && diff -q .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/TestAisladoSimuladoTest.php tests/Generador/TestAisladoSimuladoTest.php'` (exit 0).
2. `bats tools/dev/tests/test-aislado.bats` (exit 0).
3. `shellcheck -S warning tools/dev/test-aislado.sh tools/dev/tests/test-aislado.bats` (exit 0).
4. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura csaa-gen -- php artisan test --compact tests/Generador/TestAisladoSimuladoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/ImagenDelGatewayTest.php'` (exit 0).
5. `~/bin/carga-segura csaa-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0; el
   cambio no toca PHP de `app/` ni `tools/`, pero la regla es PHPStan completo).
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
7. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- tools/dev tests/Generador/TestAisladoSimuladoTest.php CLAUDE.md README.md)"'`
   (exit 0; coherente porque las tareas 1 y 2 terminan con su commit explícito).

**[ARQUITECTO, no el constructor]** Fuera de la compuerta del constructor:
1. **Poda del Xeon.** Sumar `test-aislado-` a `PODA_TEST_ERE` en `~/bin/podar-contenedores.sh:27` (queda
   `^(pest-|e2e-|…|repro-|test-aislado-)`), para que los restos de un SIGKILL (contenedores con nombre
   `test-aislado-*`, sin directorio de compose) se poden como `test-huerfano` tras `PODA_HORAS`. Es `~/bin/**`: el
   constructor no lo toca.
2. **Humo real: REQUISITO para revisar e integrar.** Cuando la carga del Xeon lo permita, el arquitecto corre, desde la
   raíz del worktree y **antes de `claude-arquitecto.sh revisar`**:
   ```bash
   bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-arnes-aislado final \
     'bash .superpowers/minimax/calidad-seguridad-arnes-aislado/aceptacion/humo-arquitecto.sh'
   ```
   **Sin ese registro en `verificacion.txt` con exit 0, el carril no se revisa ni se integra.** El humo
   (`aceptacion/humo-arquitecto.sh`, docker real; el constructor nunca lo ejecuta) comprueba y registra:
   - readiness de `mariadb:11` sobre tmpfs con `healthcheck.sh --connect --innodb_initialized`, y que la primera
     migración de Pest **no** da «Connection refused» (exige que la muestra use `RefreshDatabase`; por omisión
     `tests/Unit tests/Feature/GeocoderTest.php`, cambiable con `HUMO_TESTS`);
   - limpieza sin restos: ningún contenedor ni red `test-aislado-csaahumo-*`, tampoco con la etiqueta;
   - alcance desde una red `--internal` creada igual que la del arnés, con un contenedor de la imagen de la app y un
     `php -r` con `fsockopen`: Internet (`1.1.1.1:443`) **no** alcanzable (exigido) y el resultado hacia la puerta de
     enlace del bridge en `HUMO_PUERTO_HOST` (22 por omisión) **registrado**. Si dice `ALCANZA`, no hace fallar el
     humo, pero se anota en `reporte.md` como riesgo residual confirmado (la promesa ya es solo «sin salida externa»).

## Fuera de alcance

- Construir la imagen de la app aparte del stack (hoy se deduce del contenedor del servicio `app` o de
  `TEST_AISLADO_IMAGEN`).
- Hacer funcionar `--parallel` (con root propio se podría dar permiso sobre `_test_N`; es otra mejora).
- Cuenta de app de mínimo privilegio en Postgres (decidido el matiz; ver «Decisión de diseño»).
- Interpolar variables del compose.
- `make test` y `make cobertura`/`make mutacion`, que siguen usando el stack (`docker compose exec app`).
- Corregir los 67 planes que citan el script: la interfaz no cambia. El de `deps-ultimo` ya está cerrado.
- El plan `cms-webhook-firma-inequivoca` (otra rama): lo recibe al rebasar, sin cambios en su plan.
- Editar `~/bin/podar-contenedores.sh` (lo hace el arquitecto).
- Push y PR.

## Crítica del plan (1-dic)

Opus (auditor-seguridad) y Copilot dijeron **CORREGIR**. Corregido:

1. Encabezado con un solo lugar de trabajo (worktree, rama y base); fuera toda mención de `hefesto-calidad-barrido`
   como lugar de trabajo.
2. Huérfanos: `--rm` en base, redis y Pest; `--label hefesto.test-aislado=1` en todo contenedor y red; limpieza por
   etiqueta documentada; paso [ARQUITECTO] para sumar `test-aislado-` a `PODA_TEST_ERE`.
3. Señales: Pest con `--name …-pest` incluido en `limpiar()`; `trap 'exit 129' HUP`; TERM durante Pest documentado;
   `set +e` dentro de `limpiar()`, que no cambia el rc (mutación probada).
4. Solo se borra lo creado por esta corrida: registro por variable tras cada creación exitosa; cuatro pruebas de
   colisión (red, base, redis, Pest con 125).
5. Ninguna clave en argv: `APP_KEY`, `REVERB_APP_KEY` y `REVERB_APP_SECRET` pasan al env-file; aserción sobre todos
   los argumentos de todas las llamadas y sobre stdout/stderr; nota de que Docker guarda el entorno en la
   configuración del contenedor.
6. Red `--internal` y sin puertos publicados (más estricto que loopback; porqué escrito); Pest no necesita Internet;
   aserciones de `--internal`, sin `-p`/`--publish` y alias `db`/`redis` en la misma red que Pest.
7. Redis probado (creación, red, alias, limpieza) en mariadb y postgres. Postgres: se eligió el matiz «superusuario de
   una base efímera», escrito en el plan, en el encabezado del script y en CLAUDE.md, con su porqué.
8. Imágenes por servicio (`db`, `redis`, `container_name` de `app`), digest completo, falla explícita ante cero o
   varias coincidencias, interpolación y motor equivocado; fixtures en el bats.
9. Recursos: Pest `--memory 2g`, base `--memory 1536m` con tmpfs `size=1g`, redis `256m`; carga-segura no gobierna
   los cgroups de los contenedores.
10. `TEST_AISLADO_ESPERA` con `^[1-9][0-9]{0,3}$` (prueba con 0, 01, 10000, texto y negativo).
11. `healthcheck.sh` de `mariadb:11` marcado «no verificado»; el humo confirma que la primera migración no da
    «Connection refused».
12. Bats extra: todo `--name` de un `run -d` en un `rm -f -v`; `network rm` también en «no quedó lista»; pruebas de
    TERM (143) y HUP (129) con el falso haciendo `kill` a `$PPID`, limpieza y TMPDIR sin env-files.
13. Reglas del constructor: prohibido editar `aceptacion/`, `~/.claude/skills/**` y `~/bin/**`; prohibido un `docker`
    en el PATH fuera de los falsos; rojo y verde con comando idéntico; carga por `carga-segura` dentro del
    `pesado-8c.sh` que lanza el arquitecto (prohibido anidarlo: candado `flock`); prohibido `nice`/`ionice`; si faltan
    los escáneres, `bloqueo.md` sin instalar.
14. Commits explícitos por tarea, con `git add --` previo de los archivos nuevos exactos (`commit --only` no acepta
    archivos sin seguimiento); el criterio de `git status` limpio queda coherente; comprobación previa de
    `verificar.sh`, `carga-segura` y `aceptacion/`.
15. El test PHP comprueba que el docker falso existe y es ejecutable antes de correr el script.

**Copilot ronda 2: OBJECIONES (5), corregidas.**

1. Pest con `--rm`: ya venía en `comun`; ahora el bats lo exige en el `docker run` de Pest y comprueba que, tras un
   Pest exitoso y tras uno fallido, su nombre lleva `--rm` o aparece en un `rm -f -v` (mutación «Pest sin `--rm`»
   muere).
2. Red `--internal`: la promesa queda en «sin salida externa»; documentado que el host o la puerta de enlace del
   bridge podrían seguir alcanzables. El humo lo mide desde un contenedor de la imagen de la app en una red interna
   igual, con `fsockopen` a la puerta de enlace y a un puerto del host, y registra el resultado.
3. `TEST_AISLADO_IMAGEN_DB` se valida contra el motor igual que la del compose (y como referencia literal); caso bats
   con imagen incompatible en ambos motores y con una referencia inválida: fallan con mensaje claro sin crear nada.
4. Advertencia explícita en el encabezado del script, en el plan y en CLAUDE.md (con grep en la verificación de la
   tarea 2): `TEST_AISLADO_IMAGEN`/`_DB` ejecutan código con escritura sobre el checkout montado; solo imágenes
   confiables.
5. El humo real pasa a requisito: `aceptacion/humo-arquitecto.sh`, registrado por el arquitecto con `verificar.sh …
   final` antes de `revisar`; sin ese registro en exit 0 el carril no se revisa ni se integra.

Descartado, con su porqué:
- **Cuenta admin de init y cuenta de app separadas en Postgres** (Copilot, punto 2): desproporcionado para una base
  efímera en tmpfs, sin red de salida ni puertos y destruida al terminar; obligaría a otro canal para la clave de la
  app (script montado o `exec psql`), podría romper migraciones que crean extensiones (no verificado) y rompería la
  paridad con el stack y el CI. Queda el matiz explícito. Por lo mismo, se descarta la prueba «Pest no recibe la cuenta
  admin» en Postgres (en MariaDB sí se prueba: el env-file de Pest no lleva `ROOT`).
- **«Verificar el aislamiento de puertos en 127.0.0.1»** (Copilot, punto 4): superado; ya no se publica ningún puerto
  y el bats exige que ninguna llamada lleve `-p`/`--publish`.
- **Soportar interpolación `${…}` en el compose** (Copilot, punto 6): reimplementar la interpolación de Compose en
  shell es frágil; se falla explícito y se fuerza con `TEST_AISLADO_IMAGEN_DB`. La imagen de la app no sale del
  compose (su servicio usa `build:`), sino del contenedor que corre.
- **Comprobación previa de nombres con `docker ps -a`** antes de crear: es TOCTOU y no agrega nada al registro por
  creación exitosa, que ya cubre la colisión.

- Copilot ronda 3: **CRITICA: SIN_OBJECIONES**.

PLAN_LISTO
