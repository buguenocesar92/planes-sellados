# Plan queue-prefork (seguridad-graneros, rama feature/queue-prefork desde develop f63f2373)

Objetivo: bajar la RAM del contenedor `worker` (Horizon) integrando `tevkert/queue-prefork` v1.2.0, que arranca los
procesos de Horizon (maestro, supervisores, workers) como forks de un template que comparte el código compilado por
opcache. Sin cambiar código de la app ni la configuración de Horizon.

## Diagnóstico

- Auditoría del paquete (código leído en el commit `9178f8468a483f512728860e00082ac0cf580d8d`, tag v1.2.0, MIT,
  sin scripts de composer, sin red salvo sockets unix y Redis de Horizon). El template NO carga la app: cada worker
  hace `require artisan` después del fork (`bin/template.php:28`), así que no hereda conexiones DB/Redis. Su hook de
  autoload (`src/hook.php:11-13`) sale si `PHP_SAPI !== 'cli'`, así que no toca el proceso web de Octane/FrankenPHP.
- Medido en un contenedor de prueba con la imagen `seguridad-graneros-worker` (PHP 8.5.12 ZTS, pcntl+posix+opcache,
  sin FFI) y el código de develop: `queue-prefork:doctor` dice `Horizon: prefork, master forked from a host
  template`. Stock (6 supervisores + 7 workers del entorno `local`): 892 MiB de 896 MiB; prefork: 221 MiB. Un job
  despachado lo procesó un `horizon:work` hijo del fork server, con su propia conexión MariaDB.
- `queue:work` NO sirve en esta imagen: en PHP ZTS `stat('/proc/self/fd/N')` de un socket devuelve false
  (`vendor/tevkert/queue-prefork/src/Support/Fd.php:37`), el stub cae a stock y deja un template ocioso de ~20 MB.
  Este repo no corre `queue:work` en ningún contenedor (`docker/supervisord.conf` corre `php /app/artisan horizon`),
  pero hay que apagar ese modo para que un `queue:work` manual no levante un template inútil.
- Horizon instalado: `laravel/horizon` v5.50.1 (`composer.lock`); el paquete verifica por reflexión 5.23–5.52
  (`src/Horizon/Compatibility.php:18`).
- PID 1: el paquete corre stock si Horizon es PID 1. Desarrollo: `docker-compose.yml` worker = `supervisord -n`
  (PID 1 supervisord). Producción: `worker` usa supervisord y `worker-lento` corre Horizon con `init: true`
  (`docker-compose.prod.yml`, servicio `worker-lento`). Ambos quedan bien; hay que blindarlo con un test.
- Healthchecks `pgrep -f 'artisan horizon$'` siguen valiendo: con prefork el maestro conserva la línea de comandos
  `php /app/artisan horizon` (verificado con `ps` en el contenedor de prueba).
- Tests: CI corre PHP 8.5 con pcntl y un servicio Redis (`.github/workflows/ci.yml:276-305`).
  Para verificar en el Xeon con la misma PHP de producción se usa
  `/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh <comando>` (ya existe, no se
  modifica): corre el comando en la imagen `seguridad-graneros-worker` con `--init`, montando este worktree en `/app`,
  contra MariaDB `pest-qp-db` (base `sistema_test`) y Redis `pest-qp-redis` de prueba, aislados en la red
  `qp-test-net`.
- Bloqueo de la ronda 1 resuelto por el coordinador: el runner ahora monta un `.env` de solo comentario y solo
  lectura en `/app/.env` (el worktree no tiene `.env`), así que `tests/Feature` arranca. Las tareas 1, 2 y 4 ya
  están commiteadas (`a84649c0`, `6f7c23fd`, `7221c95c`) y no se rehacen. Al correr la Tarea 3 con el runner
  arreglado, el test se salta con «Call to undefined method Illuminate\Support\Facades\Redis::connect()»: la
  comprobación de Redis de `beforeEach` debe usar una API real (p. ej. `Redis::connection()->ping()`), y la Tarea 3
  no admite saltos en la verificación.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? No: razón: no se escribe código de aplicación; se instala una dependencia auditada,
se documentan interruptores y se agregan tests de caracterización (contratos de contenedor y comportamiento del
worker tras el fork). El Proxy a nivel de proceso lo implementa el paquete, no este repo.

## Tarea 1: Instalar tevkert/queue-prefork fijado al commit auditado

### Archivos
- `composer.json`, `composer.lock` (solo por el paquete nuevo).
- Crear `tests/Unit/QueuePreforkFijadoTest.php`.

### Qué hacer
1. Test primero (rojo): `tests/Unit/QueuePreforkFijadoTest.php` lee `composer.json` y `composer.lock` desde
   `base_path()` y comprueba:
   - `require["tevkert/queue-prefork"] === "^1.2"`;
   - en `composer.lock`, el paquete `tevkert/queue-prefork` tiene `version === "v1.2.0"` y
     `source.reference === "9178f8468a483f512728860e00082ac0cf580d8d"` y `dist.reference` igual. Mensaje de fallo
     en español: «subir queue-prefork exige auditar de nuevo el código del paquete (informe devsecops 2026-11-27)».
2. Instalar SOLO ese paquete (nunca `composer update` general):
   ```
   export COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}"
   composer require tevkert/queue-prefork:^1.2 --no-update
   composer update tevkert/queue-prefork --with-dependencies --no-interaction --no-scripts
   ```
   No imprimir el token. Si composer quiere actualizar o quitar cualquier otro paquete, detenerse y escribir
   `bloqueo.md`.
3. Commit: `git commit --only -- composer.json composer.lock tests/Unit/QueuePreforkFijadoTest.php`.

### Tests de aceptación
- `QueuePreforkFijadoTest` en verde; en rojo antes de instalar.
- El lock cambia únicamente por el paquete nuevo (comando de verificación 1b).

### Verificación
1a. `/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php vendor/bin/pest tests/Unit/QueuePreforkFijadoTest.php --colors=never`
1b. `/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-lockdiff.sh` (ya existe; sale 0 solo si el lock difiere de origin/develop únicamente en `tevkert/queue-prefork v1.2.0 9178f846…`)

## Tarea 2: Interruptores y contratos de contenedor

### Archivos
- `.env.example`: agregar, junto a las variables de Horizon (cerca de `HORIZON_MEMORY_LIMIT`), un bloque comentado
  en español:
  ```
  # Workers de Horizon como forks de un template que comparte opcache (tevkert/queue-prefork).
  # false = todos los procesos de Horizon arrancan stock (apagado de emergencia: config:cache y reiniciar el worker;
  # sin redeploy: php artisan queue-prefork:switch disable --mode=horizon).
  QUEUE_PREFORK=true
  # queue:work no puede preforkear en PHP ZTS (FrankenPHP): apagado para que no levante un template ocioso.
  QUEUE_PREFORK_QUEUE_WORK=false
  ```
- (La Tarea 5 publica `config/queue-prefork.php`.)
- Crear `tests/Unit/QueuePreforkContenedoresTest.php`.

### Tests de aceptación (`QueuePreforkContenedoresTest`, parseando YAML con `Symfony\Component\Yaml\Yaml` como los
tests vecinos `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`)
1. En `docker-compose.yml`, el servicio `worker` tiene `command` que empieza por `supervisord` (Horizon no es PID 1).
2. En `docker-compose.prod.yml`, `worker-lento` tiene `init: true` y su `command` es Horizon; el servicio `worker`
   no redefine `command` como Horizon directo (si lo hace, debe tener `init: true`).
3. `docker/supervisord.conf` lanza `php /app/artisan horizon` (sin `--once` ni `--stop-when-empty`).
4. `.env.example` contiene `QUEUE_PREFORK=true` y `QUEUE_PREFORK_QUEUE_WORK=false` (líneas exactas).
5. Con el paquete instalado, `config('queue-prefork.queue_work')` existe como clave (la config del paquete se
   fusiona); leer el nombre real de la clave en `vendor/tevkert/queue-prefork/config/queue-prefork.php` y no
   inventarla. Si `.env.example` lo deja en false, el valor por entorno `QUEUE_PREFORK_QUEUE_WORK=false` da false
   (usar `putenv` + recargar config o `Config::set` según lo que haga el test vecino `ConfigEnvVaciaTest`).
Cada aserción con mensaje en español que diga por qué importa (PID 1 o ZTS).

### Verificación
`/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php vendor/bin/pest tests/Unit/QueuePreforkContenedoresTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php --colors=never`

## Tarea 3: El worker procesa jobs tras el fork y con conexiones propias (integración real)

### Archivos
- Crear `tests/Fixtures/QueuePrefork/RegistrarProcesoDelWorker.php` (namespace `Tests\Fixtures\QueuePrefork`, job
  `ShouldQueue` con `Dispatchable, InteractsWithQueue, Queueable, SerializesModels`), que en `handle()`:
  - guarda en Redis (conexión `default`, clave `qp-it:resultado:{$this->n}`) un JSON con: `pid` (`getmypid()`),
    `ancestros` (las líneas de comando de cada ancestro leyendo `/proc/<pid>/stat` y `/proc/<pid>/cmdline` hasta
    pid 1), `db_antes` (`DB::selectOne('select connection_id() as id')->id`), `db_despues` (lo mismo tras
    `DB::reconnect()`), `redis_antes` (`Redis::connection()->client('id')`) y `redis_despues` (lo mismo tras
    `Redis::purge()`).
- Crear `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php`.

### Qué hace el test
- `beforeEach`: si faltan `pcntl_fork`/`posix_getpid` o Redis no responde, `markTestSkipped` con el motivo exacto
  (en el entorno de verificación NO debe saltarse: el comando de verificación lo exige).
- Identificador único `$id`; para el hijo y para el propio test: `REDIS_PREFIX="qp_it_{$id}_"`,
  `HORIZON_PREFIX="qp_it_{$id}_horizon:"`, `QUEUE_CONNECTION=redis`, `QUEUE_PREFORK=true`. En el test:
  `config()` de `database.redis.options.prefix`, `horizon.prefix` y `queue.default=redis`, y `Redis::purge()`.
- Arranca `php artisan horizon --environment=local` con `Symfony\Component\Process\Process` (cwd `base_path()`, env
  heredado + lo anterior), espera hasta 60 s a que exista un proceso cuyo `/proc/*/cmdline` contenga `hp-template`
  y sea descendiente o el propio pid del Process.
- Despacha dos `RegistrarProcesoDelWorker` (n=1, n=2) a la cola `default` y espera hasta 60 s ambos resultados.
- Aserciones:
  1. ambos jobs procesados;
  2. `pid` distinto de `getmypid()` del test;
  3. algún ancestro contiene `[hp-template:` (prueba de que el worker nació por fork del template);
  4. `db_antes` distinto del `connection_id()` del propio test y `db_despues !== db_antes` (reconecta);
  5. `redis_antes` distinto del `CLIENT ID` del test y `redis_despues !== redis_antes` (reconecta).
- `afterEach` (también si falla): SIGTERM al Process, esperar hasta 40 s, si sigue vivo SIGKILL al grupo; borrar las
  claves `qp_it_{$id}_*` con SCAN (no KEYS) y asertar que el Process terminó.
- Grupo Pest `prefork`. Tiempo total del test < 120 s.

### Verificación
`/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php vendor/bin/pest tests/Feature/QueuePrefork --colors=never --display-skipped 2>&1 | tee /tmp/claude-1000/qp-t3.log; grep -qE 'Tests: +[0-9]+ passed' /tmp/claude-1000/qp-t3.log && ! grep -qE 'skipped|SKIPPED|failed' /tmp/claude-1000/qp-t3.log`
Rojo esperado antes de instalar el paquete o con `QUEUE_PREFORK=false` (aserción 3 falla).

## Tarea 4: CHANGELOG y documentación de operación

### Archivos
- `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`: entrada «**Los workers de Horizon arrancan como
  forks de un template que comparte opcache (tevkert/queue-prefork 1.2.0, auditado).**» con la medición (stock
  892 MiB → prefork 221 MiB en el contenedor de prueba con el entorno `local`), que `queue:work` queda apagado por
  ZTS, y **Al desplegar:** nada extra (va en la imagen; el despliegue ya termina Horizon); apagado de emergencia
  `QUEUE_PREFORK=false` + `config:cache` + reiniciar el worker, o `php artisan queue-prefork:switch disable
  --mode=horizon`; verificación `php artisan queue-prefork:doctor` y `queue-prefork:status` como el usuario del
  worker. Respetar el formato que exige `tests/Unit/ChangelogTest.php`.
- `docs/DESPLIEGUE.md`: subsección corta «Workers preforkeados (queue-prefork)» con lo mismo (sin cifras de RAM).

### Verificación
`/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php vendor/bin/pest tests/Unit/ChangelogTest.php --colors=never`

## Tarea 5: queue-prefork APAGADO por defecto (condición de dev-49)

Condición: sin la variable `QUEUE_PREFORK`, el worker arranca exactamente como hoy (stock). El paquete, sin config
publicada, trae `'enabled' => env('QUEUE_PREFORK', true)` (`vendor/tevkert/queue-prefork/config/queue-prefork.php:9`)
y su lectura temprana (`src/Support/EarlyConfig.php:33-57`, `src/Support/Switches.php:24-48`) trata «variable
ausente» como encendido cuando no hay config cacheada. Por eso hacen falta las dos capas:

### Archivos
- Crear `config/queue-prefork.php` copiando el del paquete tal cual (mismas claves y comentarios, sin inventar
  ninguna) y cambiando SOLO `'enabled' => env('QUEUE_PREFORK', false)`. Esto cubre el camino con config cacheada
  (producción corre `config:cache` en `docker/docker-entrypoint.prod.sh:101`).
- `docker-compose.yml` (servicio `worker`) y `docker-compose.prod.yml` (servicios `worker` y `worker-lento`): agregar
  a `environment` `QUEUE_PREFORK=${QUEUE_PREFORK:-false}` y `QUEUE_PREFORK_QUEUE_WORK=false`. Así el contenedor
  siempre tiene la variable (camino sin caché). ANTES de editar cada compose: `cp <f> <f>.bak-20261127` (no se
  commitea; añadir el patrón `*.bak-20261127` a `.git/info/exclude` del repo común si git lo muestra).
- `.env.example`: el bloque de la Tarea 2 pasa a `QUEUE_PREFORK=false`, con el comentario «apagado por defecto;
  activarlo en producción lo decide César: QUEUE_PREFORK=true en el .env del VPS, config:cache y reiniciar el worker».
- Ajustar `tests/Unit/QueuePreforkContenedoresTest.php` (aserción 4: ahora `QUEUE_PREFORK=false`) y `CHANGELOG.md` /
  `docs/DESPLIEGUE.md` (decir que nace apagado y cómo se enciende). Quitar del CHANGELOG cualquier frase que diga que
  los workers ya arrancan preforkeados.
- Crear `tests/Unit/QueuePreforkApagadoPorDefectoTest.php`.

### Tests de aceptación (`QueuePreforkApagadoPorDefectoTest`)
1. Con `QUEUE_PREFORK` sin definir (`putenv('QUEUE_PREFORK')` y restaurarlo después), cargar `config/queue-prefork.php`
   da `enabled === false`.
2. Camino real del paquete con config cacheada: en un directorio temporal crear `bootstrap/cache/config.php` que
   devuelva `['queue-prefork' => <array de config/queue-prefork.php evaluado con la variable ausente>]` y asertar que
   `\Tevkert\QueuePrefork\Support\Switches::off($dir, 'horizon')` NO está vacío (está apagado). Con
   `QUEUE_PREFORK=true` al evaluar, `Switches::off` queda vacío.
3. Camino sin caché: en los tres servicios de compose (`worker` dev, `worker` y `worker-lento` prod) existe la entrada
   `QUEUE_PREFORK=${QUEUE_PREFORK:-false}` (parsear con `Symfony\Component\Yaml\Yaml`, como los tests vecinos).
4. Si `Switches` o `EarlyConfig` no son invocables así (API distinta), detenerse y escribir `bloqueo.md`.
- La Tarea 3 sigue pasando `QUEUE_PREFORK=true` explícito al Horizon hijo (no cambiarla).

### Verificación
`/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php vendor/bin/pest tests/Unit/QueuePreforkApagadoPorDefectoTest.php tests/Unit/QueuePreforkContenedoresTest.php tests/Unit/QueuePreforkFijadoTest.php tests/Unit/ChangelogTest.php tests/Unit/DockerComposeDesarrolloTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Unit/MemLimitProduccionTest.php tests/Feature/QueuePrefork --colors=never`

## Tarea final: suite, PHPStan y escáneres

- `final` 1: `/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-docker.sh php -d memory_limit=1G vendor/bin/pest --colors=never` (suite completa). Línea base: los únicos fallos admitidos son los que también fallan en `origin/develop` con el mismo runner por falta de `bash` en la imagen Alpine; el coordinador los lista en `/home/cesar/Dev/reports/personal/devsecops-20261127/queue-prefork-fallos-base.txt`. Ningún test nuevo de queue-prefork puede fallar ni saltarse.
- `final` 2: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (nivel 8, sin errores).
- `final` 3: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sin hallazgos altos en el diff.

## Fuera de alcance

- Código en `app/`, `config/horizon.php`, Dockerfile, `docker/supervisord.conf`. En `docker-compose*.yml` solo las
  dos variables de la Tarea 5. No instalar FFI.
- `composer update` general o de cualquier otro paquete.
- Push, PR, merge, tags, despliegue, recrear contenedores del Xeon (lo hace el coordinador).
- ferias-api-graneros y hefesto-portal (queue:work en ZTS: incompatible, ver informe).

Estado al re-sellar (v3): tareas 1–4 commiteadas (`a84649c0`, `6f7c23fd`, `7221c95c`, `7fe4f762`); falta la Tarea 5 y la final.

PLAN_LISTO
