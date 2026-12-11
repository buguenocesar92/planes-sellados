# Plan

Cerrar los cuatro hallazgos de la auditoría del despliegue con menos corte (rama `feature/claude-despliegue-menos-corte-20261117`): que el drenado de una transcripción no congele la cola `avisos` (B-1), que la vuelta atrás no drene dos veces y el job tenga tiempo para el peor caso (B-2), que el worker anterior no conviva minutos con la app nueva (B-3) y que el candado de migraciones vea llaves foráneas, índices y `MODIFY`/`CHANGE` (B-4).

## Diagnóstico

Estado de partida: `git diff c9dc1e33..HEAD` (9 archivos). Los tests de la rama pasan hoy: `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`, `tests/Unit/MigracionesAditivasTest.php`, `tests/Feature/DespliegueVuelveAtrasTest.php`, `tests/Feature/HorizonConfiguradoTest.php`, `tests/Unit/ProcesosDeColaTest.php` (corridos con `seg-test.sh`, 26 + 77 casos, todos verdes; los «warnings» que imprime Pest son de antes).

**B-1 (Alta), confirmado.**
- `docker-compose.prod.yml:94`: `stop_grace_period: 330s` en el único servicio `worker`.
- `.github/workflows/imagen.yml:990-1000`: `SERVICIOS_FINALES="worker"` y `up -d --force-recreate $SERVICIOS_FINALES`.
- `config/horizon.php:245-334`: cuatro supervisores en un solo maestro. `supervisor-1` lleva `['avisos', 'default']` (línea 252, `timeout` 60 en la 266); `transcripcion` (279-295, `timeout` 300), `transcripcion-urgente` (296-312, `timeout` 300) y `vision` (317-333, `timeout` 90). El entorno `production` (353-371) los levanta a los cuatro.
- `vendor/laravel/horizon/src/MasterSupervisor.php:167-203` (`terminate`): pone `working = false`, manda `terminate` a TODOS los supervisores y espera hasta `longestActiveTimeout()` (300 s). No hay terminación por supervisor: mientras la transcripción termina, nadie toma `avisos`.
- `docker/supervisord.conf:30-37`: un solo `php /app/artisan horizon`; en el mismo contenedor corre `schedule:work` (43-45).
- Consecuencia: hasta 330 s sin worker para `avisos` (pánico, denuncia, escalamiento) y para las difusiones en cola, en cada despliegue que coincida con una transcripción.

**B-2 (Media), confirmado.**
- `imagen.yml:664`: la vuelta atrás hace `up -d --force-recreate $SERVICIOS_A_RECREAR` (`app worker reverb`) y `imagen.yml:681` hace después `$COMPOSE restart worker reverb`: el worker se drena dos veces. Las cachés que se rehacen entre medio (675-680) se escriben en el contenedor de `app` (`bootstrap/cache` no es un volumen; el único compartido es `storage`, `docker-compose.prod.yml:100-102`), así que el `restart` no aporta nada.
- `imagen.yml:262`: `timeout-minutes: 30`. El comentario (259-261) y el test (`tests/Unit/DrenadoDelWorkerAlDesplegarTest.php:71-78`) solo suman un drenado, dos esperas de salud y diez minutos: no cuentan la construcción de 13 minutos que el mismo comentario nombra, ni la espera de Reverb, ni la vuelta atrás.

**B-3 (Media), confirmado.**
- `imagen.yml:896-908`: se recrea solo `app`. `imagen.yml:921-926`: `up -d` del resto y `esperar_sano`. `imagen.yml:935-969`: Shield, cuatro seeders, cuatro cachés, `permission:cache-reset`, `octane:reload`. `imagen.yml:974-978`: `esperar_salud` (hasta 120 s). Recién en `imagen.yml:1000` se recrea el worker. Todo ese tramo el worker anterior toma trabajos encolados por la app nueva y su `schedule:work` corre sobre el esquema ya migrado.

**B-4 (Baja), confirmado en parte.**
- `tests/Unit/MigracionesAditivasTest.php:33-40`: no hay patrón para `dropForeign`, `dropIndex`, `dropUnique`, `dropPrimary`, ni para los que quitan columnas con otro nombre (`dropConstrainedForeignId`, `dropSoftDeletes`, `dropTimestamps`, `dropMorphs`).
- **Diferencia con la auditoría:** `ALTER TABLE … MODIFY COLUMN` y `… CHANGE COLUMN` SÍ se reconocen hoy (línea 39, `(?:DROP|RENAME|MODIFY|CHANGE)\s+COLUMN`). Lo que no se reconoce es la forma sin la palabra `COLUMN`, válida en MariaDB: `ALTER TABLE t MODIFY c …`, `… CHANGE a b …`, `… DROP c`. Comprobado corriendo los casos nuevos contra los patrones actuales: fallan 17, y `MODIFY COLUMN` / `CHANGE COLUMN` pasan.
- Los patrones ampliados de la Tarea 1 se corrieron contra las migraciones reales de `database/migrations/`: no atrapan ninguna más. La lista congelada sigue en cinco.

**Hallazgos propios, que condicionan la solución.**
1. `docker-compose.yml:144`: el control de salud del worker es `pgrep -f 'artisan horizon'`. `pgrep -f` encuentra al shell del propio chequeo (su línea de comandos contiene el patrón): devuelve 0 sin Horizon corriendo. Comprobado en la imagen (`pgrep` de busybox). `esperar_sano "$CONTENEDOR_WORKER"` (`imagen.yml:1001`) hoy no puede fallar. Con el patrón anclado (`'artisan horizon$'`) devuelve 1 sin maestro, 1 con solo un hijo `horizon:work` y 0 con el maestro.
2. `Dockerfile:273-274`: la imagen trae `HEALTHCHECK curl … :8000/up`. Un servicio nuevo sin control propio quedaría «unhealthy» para siempre.
3. `vendor/laravel/horizon/src/ProvisioningPlan.php:69-74`: Horizon fusiona `defaults` en CADA entorno. Un supervisor que el entorno no nombra arranca igual; solo se apaga con `maxProcesses => 0` (`deploy`, líneas 103-121, salta los que no tienen procesos).
4. `vendor/laravel/horizon/src/Console/HorizonCommand.php:19,50`: `horizon --environment=<nombre>` elige el entorno por línea de comandos, sin depender de `APP_ENV` ni de la caché de configuración.
5. `vendor/laravel/horizon/src/MasterSupervisor.php:91-112`: el maestro se llama `slug(hostname)-<4 al azar>`. Dos contenedores tienen hostnames distintos, así que no chocan. `horizon:pause` (`Console/PauseCommand.php`) solo señala a los maestros cuyo nombre empieza con el hostname del contenedor donde se ejecuta.
6. `tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php:95-98` exige `supervisor-1.queue = ['avisos', 'default']` en TODOS los entornos de `config/horizon.php`.
7. `imagen.yml:778`: `grep -vxE 'worker|reverb'` no excluye un servicio `worker-lento`: el `up -d` general lo recrearía de paso.
8. `imagen.yml:790`: `CONTENEDOR_WORKER` se define DESPUÉS de armar la trampa (`imagen.yml:689`). Lo que use `volver_atras` tiene que definirse antes de la 689 (el script corre con `set -u`).
9. `tests/Feature/DespliegueVuelveAtrasTest.php:99`: el doble de `docker` contesta `config --services` con una lista fija, y el doble de `git` (118-137) escribe un `docker-compose.prod.yml` de una línea en cada `reset`. El script ya decide por el contenido de ese archivo (`alinear_clave_redis`, `imagen.yml:481-493`): el mismo mecanismo sirve para saber si la versión trae `worker-lento`.
10. Con `workflow_dispatch`, `SHA` es `github.sha` (`imagen.yml`, bloque `env` del workflow): revertir el merge despliega también el workflow anterior, que no conoce `worker-lento`. Ese caso no lo puede cubrir el script nuevo: va al runbook (Tarea 5).

**Solución elegida (cómo corren los dos workers).**
- Dos maestros de Horizon, uno por contenedor, elegidos por entorno de Horizon. `worker` no cambia de forma (supervisord: Horizon + `schedule:work`), pero el entorno `production` deja solo `supervisor-1`. `worker-lento` es un servicio nuevo, SOLO en `docker-compose.prod.yml`, que ejecuta `php artisan horizon --environment=production-lento` directo (sin supervisord: no hay segundo planificador). Desarrollo (`local`) sigue con un worker y las cuatro colas.
- `worker`: `stop_grace_period: 70s` (60 s de su trabajo más largo + 10). `worker-lento`: `330s`.
- En el despliegue: pausa del Horizon anterior (`horizon:pause`) justo antes de cambiar la app; el worker se recrea apenas la app queda «healthy»; `worker-lento` y Reverb al final. El primer despliegue crea `worker-lento` con ese mismo `up` (no hay paso manual: el compose llega con el `git reset --hard "$SHA"` del checkout del servidor). La vuelta atrás a una versión sin el servicio lo detiene y lo retira.
- Todo lo de abajo se prototipó fuera del repo (montando los archivos modificados sobre el worktree) y los tests de este plan pasaron contra ese prototipo; contra el código actual fallan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es configuración de Horizon y de Compose, un guion de bash y expresiones regulares en un test: no hay objetos ni variación de comportamiento que un patrón ordene.

## Tarea 1: el candado de migraciones reconoce llaves foráneas, índices y SQL sin la palabra COLUMN (B-4)

Archivo: `tests/Unit/MigracionesAditivasTest.php` (solo ese).

Qué cambia:
1. En el comentario de cabecera, antes del párrafo «Lo que este candado NO ve», agregar:

```php
 * También cuenta quitar una llave foránea, un índice o una restricción única:
 * la versión anterior sigue corriendo con las garantías que le daban (la
 * integridad que no valida en código, el «uno solo» de un índice único, la
 * consulta que sin índice recorre la tabla entera).
 *
```

2. Reemplazar la constante `OPERACIONES_QUE_ROMPEN_A_LA_VERSION_ANTERIOR` (líneas 33-40) por:

```php
const OPERACIONES_QUE_ROMPEN_A_LA_VERSION_ANTERIOR = [
    'dropColumn' => '/(?:->|Schema::)\s*dropColumns?\s*\(|->\s*drop(?:ConstrainedForeignId(?:For)?|ForeignIdFor|SoftDeletes(?:Tz)?|Timestamps(?:Tz)?|Morphs|RememberToken)\s*\(/',
    'renameColumn' => '/->\s*renameColumn\s*\(/',
    'dropTable' => '/Schema::\s*drop(?:IfExists|AllTables)?\s*\(|->\s*dropTable\s*\(|\bDROP\s+TABLE\b/i',
    'renombrar tabla' => '/Schema::\s*rename\s*\(|\bRENAME\s+TABLE\b|\bRENAME\s+TO\b/i',
    'change()' => '/->\s*change\s*\(\s*\)/',
    'dropForeign' => '/->\s*dropForeign\s*\(|\bDROP\s+(?:FOREIGN\s+KEY|CONSTRAINT)\b/i',
    'dropIndex' => '/->\s*drop(?:Index|Unique|Primary|SpatialIndex|FullText)\s*\(|->\s*renameIndex\s*\(|\bDROP\s+(?:INDEX|KEY|PRIMARY\s+KEY)\b|\bRENAME\s+(?:INDEX|KEY)\b/i',
    // Con la palabra COLUMN, o sin ella: `ALTER TABLE t MODIFY c …`, `… CHANGE a b …` y `… DROP c` también valen en MariaDB.
    'SQL destructivo' => '/\b(?:DROP|RENAME|MODIFY|CHANGE)\s+COLUMN\b|\bALTER\s+TABLE\s+[`"\w.]+\s+(?:[^;\'"]*?,\s*)?(?:MODIFY|CHANGE|DROP)\s+(?!COLUMN\b|INDEX\b|KEY\b|PRIMARY\b|FOREIGN\b|CONSTRAINT\b|TABLE\b)[`\w]/i',
];
```

3. Agregar estos casos al final del dataset de `it('reconoce cada operación que rompe a la versión anterior', …)` (después de `'SQL crudo de tabla'`):

```php
    'dropConstrainedForeignId' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropConstrainedForeignId(\'persona_id\'));', 'dropColumn'],
    'dropSoftDeletes' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropSoftDeletes());', 'dropColumn'],
    'dropTimestamps' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropTimestamps());', 'dropColumn'],
    'dropMorphs' => ['Schema::table(\'avisos\', fn (Blueprint $t) => $t->dropMorphs(\'notifiable\'));', 'dropColumn'],
    'dropForeign' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropForeign([\'turno_id\']));', 'dropForeign'],
    'SQL crudo de llave foránea' => ['DB::statement(\'ALTER TABLE incidentes DROP FOREIGN KEY incidentes_turno_id_foreign\');', 'dropForeign'],
    'SQL crudo de restricción' => ['DB::statement(\'ALTER TABLE turnos drop constraint turnos_un_abierto\');', 'dropForeign'],
    'dropIndex' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropIndex(\'incidentes_estado_created_at_index\'));', 'dropIndex'],
    'dropUnique' => ['Schema::table(\'rondas\', fn (Blueprint $t) => $t->dropUnique(\'rondas_turno_abierta_unique\'));', 'dropIndex'],
    'dropPrimary' => ['Schema::table(\'rondas\', fn (Blueprint $t) => $t->dropPrimary());', 'dropIndex'],
    'renameIndex' => ['Schema::table(\'rondas\', fn (Blueprint $t) => $t->renameIndex(\'a\', \'b\'));', 'dropIndex'],
    'SQL crudo de índice' => ['DB::statement(\'ALTER TABLE incidentes DROP INDEX incidentes_estado_index\');', 'dropIndex'],
    'SQL crudo DROP INDEX … ON' => ['DB::statement(\'drop index incidentes_estado_index on incidentes\');', 'dropIndex'],
    'MODIFY COLUMN' => ['DB::statement(\'ALTER TABLE users MODIFY COLUMN nombre VARCHAR(50) NOT NULL\');', 'SQL destructivo'],
    'CHANGE COLUMN' => ['DB::statement(\'ALTER TABLE users CHANGE COLUMN nombre nombre_completo VARCHAR(120)\');', 'SQL destructivo'],
    'MODIFY sin la palabra COLUMN' => ['DB::statement(\'ALTER TABLE users MODIFY nombre VARCHAR(50) NOT NULL\');', 'SQL destructivo'],
    'CHANGE sin la palabra COLUMN' => ['DB::statement(\'ALTER TABLE `users` change nombre nombre_completo VARCHAR(120)\');', 'SQL destructivo'],
    'DROP sin la palabra COLUMN' => ['DB::statement(\'ALTER TABLE users DROP sesiones_validas_desde\');', 'SQL destructivo'],
    'MODIFY tras otra cláusula' => ['DB::statement(\'ALTER TABLE users ADD COLUMN apodo VARCHAR(30) NULL, MODIFY nombre VARCHAR(50)\');', 'SQL destructivo'],
```

4. Agregar estos casos al final del dataset de `it('lo que solo agrega pasa', …)` (después de `'una operación comentada no cuenta'`):

```php
    'llave foránea nueva' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->foreign(\'turno_id\')->references(\'id\')->on(\'turnos\'));'],
    'índice único nuevo por SQL' => ['DB::statement(\'ALTER TABLE turno_vehiculos ADD UNIQUE INDEX turno_vehiculos_movil_vigente_unique (vehiculo_id_vigente)\');'],
    'columna nueva por SQL' => ['DB::statement(\'ALTER TABLE users ADD COLUMN apodo VARCHAR(30) NULL\');'],
    'restricción nueva por SQL' => ['DB::statement(\'ALTER TABLE turnos ADD CONSTRAINT turnos_inicio_valido CHECK (inicio <= fin)\');'],
    'un UPDATE que nombra una columna «change_at»' => ['DB::statement(\'UPDATE incidentes SET change_at = NULL\');'],
    'quitar un disparador' => ['DB::unprepared(\'DROP TRIGGER IF EXISTS turnos_sincronizar_ocupantes\');'],
```

Reglas:
- No tocar `MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO` ni su conteo (5): los patrones nuevos no atrapan ninguna migración existente. Si el test `ninguna migración nueva quita…` falla, el patrón quedó distinto al de arriba: no se agrega la migración a la lista.
- No tocar ningún archivo de `database/migrations/`.
- Orden TDD: primero los pasos 3 y 4 (rojo: fallan 17 casos de «reconoce»), después los pasos 1 y 2 (verde).

Verificación:
```bash
bash "$S/verificar.sh" menos-corte-ajustes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/MigracionesAditivasTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/MigracionesAditivasTest.php'
```

Commit: `test(migraciones): el candado reconoce llaves foráneas, índices y ALTER sin la palabra COLUMN`

## Tarea 2: las colas lentas en su propio servicio, `worker-lento` (B-1, configuración)

Archivos: `config/horizon.php`, `docker-compose.prod.yml`, `docker-compose.yml` (una línea), `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`, `tests/Feature/HorizonConfiguradoTest.php`. No se toca `.github/workflows/imagen.yml` en esta tarea.

Qué cambia:

1. `config/horizon.php`: reemplazar el bloque `'production' => [ … ],` de `environments` (líneas 353-371) por los dos de abajo. `defaults` y `local` no cambian. Actualizar el comentario de las líneas 336-351 donde dice que el contenedor tiene `mem_limit: 512m` solo si hace falta para que no contradiga lo nuevo; no reescribirlo.

```php
/*
 * Producción corre DOS maestros de Horizon, uno por contenedor, y cada
 * supervisor vive en uno solo:
 *
 *  - `production` (servicio `worker`, junto al planificador): solo
 *    `supervisor-1`, las colas `avisos` y `default`. Su trabajo más
 *    largo dura 60 s, así que un despliegue lo drena en segundos.
 *  - `production-lento` (servicio `worker-lento`, que arranca con
 *    `horizon --environment=production-lento`): transcripción y visión.
 *    Una transcripción dura hasta 300 s; al recibir SIGTERM Horizon deja
 *    de tomar trabajos en TODOS sus supervisores hasta que termina el
 *    que tiene, y con las colas juntas eso congelaba los avisos de
 *    pánico hasta 330 s en cada despliegue.
 *
 * Horizon fusiona `defaults` en cada entorno, así que un supervisor que
 * no se nombra acá SÍ arranca: el que no corresponde se apaga con
 * `maxProcesses => 0` (Horizon no provisiona un supervisor sin procesos).
 * Lo ata tests/Feature/HorizonConfiguradoTest.php.
 */
'production' => [
    'supervisor-1' => [
        'queue' => ['avisos', 'default'],
        'minProcesses' => 1,
        'maxProcesses' => 3,
    ],
    'transcripcion' => ['maxProcesses' => 0],
    'transcripcion-urgente' => ['maxProcesses' => 0],
    'vision' => ['maxProcesses' => 0],
],

'production-lento' => [
    // Apagado acá. Repite `queue` porque E2ColaDeAvisosDelCadTest exige
    // el orden `avisos, default` en supervisor-1 de TODOS los entornos.
    'supervisor-1' => [
        'queue' => ['avisos', 'default'],
        'maxProcesses' => 0,
    ],
    'transcripcion' => [
        'minProcesses' => 1,
        'maxProcesses' => 1,
    ],
    'transcripcion-urgente' => [
        'minProcesses' => 1,
        'maxProcesses' => 1,
    ],
    'vision' => [
        'minProcesses' => 1,
        'maxProcesses' => 1,
    ],
],
```

2. `docker-compose.prod.yml`, servicio `worker`: reemplazar el comentario y el `stop_grace_period: 330s` (líneas 88-94) por:

```yaml
# Docker espera esto antes del SIGKILL (por defecto, 10 s). Este servicio
# lleva solo `avisos` y `default` (entorno `production` de
# config/horizon.php), cuyo trabajo más largo dura 60 s: 70 s lo cubren con
# margen. NO 330: al recibir SIGTERM Horizon deja de tomar trabajos, y con
# 330 s un despliegue podía dejar los avisos de pánico sin worker cinco
# minutos y medio. Las colas largas viven en `worker-lento`, más abajo.
# Sin este plazo el `stopwaitsecs=3600` de docker/supervisord.conf no sirve
# de nada, porque quien mata el contenedor es Docker.
# Lo ata tests/Unit/DrenadoDelWorkerAlDesplegarTest.php.
stop_grace_period: 70s
```

3. `docker-compose.prod.yml`: agregar el servicio nuevo entre `worker` y el comentario de `reverb` (antes de la línea 122). El `environment` y los `volumes` son los mismos valores que los de `worker` (el test lo exige); acá van sin `!override` porque el base no define este servicio.

```yaml
  # Las colas lentas: transcripción de audio (hasta 300 s por trabajo) y visión.
  # Es un segundo maestro de Horizon, con el entorno `production-lento` de
  # config/horizon.php, para que su drenado al desplegar (330 s) no detenga los
  # avisos, que lleva `worker`.
  #
  # Este servicio existe SOLO acá: el compose base es de desarrollo y allá un
  # solo worker lleva todas las colas (entorno `local`). Por eso declara todo lo
  # que `worker` hereda del base: nombre, memoria, redes y control de salud.
  #
  # Sin supervisord: el `command:` le llega al entrypoint como argumentos y este
  # lo ejecuta con su-exec www-data. Así acá NO corre un segundo `schedule:work`
  # (el planificador vive solo en `worker`). `init: true` pone un init mínimo
  # como PID 1, que reenvía el SIGTERM a Horizon y recoge procesos huérfanos.
  worker-lento:
    container_name: seguridad-graneros-app-worker-lento
    # El maestro de Horizon se nombra por el hostname: en el panel se lee cuál es.
    hostname: worker-lento
    image: ${APP_IMAGE:-ghcr.io/muni-graneros/seguridad-graneros:latest}
    pull_policy: always
    restart: unless-stopped
    init: true
    # Un maestro, tres supervisores y tres procesos de cola: siete PHP de
    # 80-90 MB. Ver HorizonConfiguradoTest.
    mem_limit: 640m
    mem_reservation: 200m
    cpus: 1
    # El trabajo más largo de estas colas (`timeout: 300`) más medio minuto.
    # Es también el techo: pasado, Docker lo mata.
    stop_grace_period: 330s
    user: "root"
    entrypoint: ["/app/docker/docker-entrypoint.prod.sh"]
    command: ["php", "artisan", "horizon", "--environment=production-lento"]
    # Propio y obligatorio: sin él heredaría el HEALTHCHECK de la imagen (curl a
    # :8000/up) y quedaría «unhealthy» para siempre. El `$$` final (un `$` para
    # Compose) ancla el patrón: sin ancla, `pgrep -f` encuentra al propio shell
    # del chequeo y declara sano un contenedor sin Horizon.
    healthcheck:
      test: ["CMD-SHELL", "pgrep -f 'artisan horizon --environment=production-lento$$' > /dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    depends_on:
      redis:
        condition: service_healthy
    volumes:
      - ./.env:/app/.env.host:ro
      - seguridad-graneros_storage:/app/storage
    environment:
      - APP_ENV=production
      - APP_DEBUG=false
      - APP_URL=${APP_URL}
      - XDG_DATA_HOME=/data
      - XDG_CONFIG_HOME=/config
      - DB_CONNECTION=mariadb
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=${DB_DATABASE}
      - DB_USERNAME=${DB_USERNAME}
      - DB_PASSWORD=${DB_PASSWORD}
      - REDIS_HOST=redis
      - CACHE_STORE=redis
      - SESSION_DRIVER=redis
      - QUEUE_CONNECTION=redis
      - OCTANE_SERVER=frankenphp
    networks:
      - seguridad-graneros_network
      - seguridad-graneros_transcripcion
      - seguridad-graneros_vision
```

4. `docker-compose.yml:144` (control de salud de `worker`): anclar el patrón. Solo cambia esa línea:

```yaml
      test: ["CMD-SHELL", "pgrep -f 'artisan horizon$$' > /dev/null || exit 1"]
```

Agregar al comentario de arriba (137-142) una frase: el `$$` es un `$` para Compose y ancla el patrón al final; sin ancla `pgrep -f` encuentra al shell del propio chequeo.

Reglas:
- NO agregar `worker-lento` a `docker-compose.yml` (el test lo comprueba).
- NO poner `hostname:` al servicio `worker`: `horizon:pause` filtra los maestros por prefijo del hostname, y un `worker` llamado «worker» también señalaría a `worker-lento-…` con un PID de otro contenedor.
- NO cambiar `docker/supervisord.conf`, `docker/docker-entrypoint.prod.sh` ni el `mem_limit` de `worker`.
- `tests/Unit/ProcesosDeColaTest.php` y `tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php` no se tocan y tienen que seguir pasando (por eso `production-lento` repite `queue` en `supervisor-1`).

Tests de aceptación.

a) `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`: reemplazar el archivo completo por:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

/**
 * Cada worker tiene tiempo real para terminar el trabajo en curso cuando un
 * despliegue lo recrea, y ese tiempo no congela los avisos.
 *
 * `docker/supervisord.conf` declara `stopwaitsecs=3600` para que Horizon no
 * muera «a media entrega de un aviso de pánico». Ese plazo nunca protegió nada:
 * quien detiene el contenedor es Docker, y sin `stop_grace_period` Docker manda
 * SIGKILL a los 10 segundos, pase lo que pase adentro (el 16-11-2026 recrear el
 * worker tardó 11,1 s: llegó al SIGKILL). El plazo que manda es el de Compose.
 *
 * Pero el plazo también es lo que la cola está DETENIDA: al recibir SIGTERM,
 * Horizon deja de tomar trabajos en todos sus supervisores hasta que termina el
 * que tiene. Con una sola cola de 330 s, una transcripción en curso dejaba los
 * avisos de pánico sin worker cinco minutos y medio. Por eso son dos servicios:
 *
 *  - `worker`: `avisos` y `default` (entorno `production` de Horizon) más el
 *    planificador. Plazo corto: su trabajo más largo más diez segundos.
 *  - `worker-lento`: transcripción y visión (entorno `production-lento`).
 *    Plazo largo: su trabajo más largo más medio minuto.
 */
function segundosDeCompose(string $duracion): int
{
    if (preg_match('/^(?:(\d+)m)?(?:(\d+)s)?$/', trim($duracion), $partes) !== 1 || trim($duracion) === '') {
        throw new RuntimeException("duración de Compose no reconocida: «{$duracion}»");
    }

    return ((int) ($partes[1] ?? 0)) * 60 + (int) ($partes[2] ?? 0);
}

/** @return array<string, mixed> */
function servicioDeProduccion(string $servicio): array
{
    $produccion = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.prod.yml', Yaml::PARSE_CUSTOM_TAGS);

    return (array) ($produccion['services'][$servicio] ?? []);
}

function graciaEnProduccion(string $servicio): int
{
    return segundosDeCompose((string) (servicioDeProduccion($servicio)['stop_grace_period'] ?? ''));
}

/**
 * El `timeout` de cada supervisor que un entorno de Horizon de verdad levanta.
 * Misma fusión que hace Horizon (`array_replace_recursive` de `defaults` con el
 * entorno), y fuera quedan los que el entorno apaga con `maxProcesses => 0`.
 *
 * @return array<string, int>
 */
function tiemposDeLosSupervisores(string $entorno): array
{
    /** @var array{defaults: array<string, array<string, mixed>>, environments: array<string, array<string, array<string, mixed>>>} $horizon */
    $horizon = require dirname(__DIR__, 2).'/config/horizon.php';
    $plan = array_replace_recursive($horizon['defaults'], $horizon['environments'][$entorno] ?? []);
    $activos = array_filter($plan, fn (array $supervisor): bool => (int) ($supervisor['maxProcesses'] ?? 1) > 0);

    return array_map(fn (array $supervisor): int => (int) $supervisor['timeout'], $activos);
}

it('los dos workers de producción declaran cuánto espera Docker antes de matarlos', function (string $servicio): void {
    expect(servicioDeProduccion($servicio))->toHaveKey('stop_grace_period');
})->with(['worker', 'worker-lento']);

it('el worker de los avisos se drena en segundos: su plazo cubre su trabajo más largo y nada más', function (): void {
    $masLargo = max(tiemposDeLosSupervisores('production'));

    expect(tiemposDeLosSupervisores('production'))->toHaveKeys(['supervisor-1'])
        ->and($masLargo)->toBeLessThanOrEqual(60)
        ->and(graciaEnProduccion('worker'))->toBeGreaterThanOrEqual($masLargo + 10)
        // El techo es lo que importa: es lo máximo que un despliegue deja los avisos sin worker.
        ->and(graciaEnProduccion('worker'))->toBeLessThanOrEqual(90);
});

it('ninguna cola lenta vive en el worker de los avisos', function (): void {
    expect(array_keys(tiemposDeLosSupervisores('production')))->toBe(['supervisor-1'])
        ->and(array_keys(tiemposDeLosSupervisores('production-lento')))->toBe(['transcripcion', 'transcripcion-urgente', 'vision']);
});

it('el plazo de las colas lentas cubre su trabajo más largo, con medio minuto de margen', function (): void {
    $masLargo = max(tiemposDeLosSupervisores('production-lento'));

    expect($masLargo)->toBeGreaterThanOrEqual(300)
        ->and(graciaEnProduccion('worker-lento'))->toBeGreaterThanOrEqual($masLargo + 30);
});

it('el plazo de las colas lentas tiene techo: un worker colgado no deja el despliegue esperando sin fin', function (): void {
    expect(graciaEnProduccion('worker-lento'))->toBeLessThanOrEqual(600);
});

it('supervisord espera a Horizon al menos lo que Docker espera al contenedor', function (): void {
    $conf = (string) file_get_contents(dirname(__DIR__, 2).'/docker/supervisord.conf');
    preg_match('/\[program:laravel-worker\](.*?)(?=\n\[|\z)/s', $conf, $programa);
    preg_match('/^stopwaitsecs=(\d+)$/m', $programa[1] ?? '', $espera);

    expect((int) ($espera[1] ?? 0))->toBeGreaterThanOrEqual(graciaEnProduccion('worker'));
});

it('worker-lento corre Horizon con su entorno y sin supervisord: el planificador no se duplica', function (): void {
    $lento = servicioDeProduccion('worker-lento');
    $comando = implode(' ', (array) ($lento['command'] ?? []));

    expect($comando)->toBe('php artisan horizon --environment=production-lento')
        ->and($comando)->not->toContain('supervisord')
        ->and($comando)->not->toContain('schedule')
        // Pasa por el entrypoint de producción, que copia el .env y baja a www-data.
        ->and($lento['entrypoint'] ?? null)->toBe(servicioDeProduccion('worker')['entrypoint'])
        // Un init como PID 1 reenvía el SIGTERM a Horizon y recoge huérfanos.
        ->and($lento['init'] ?? false)->toBeTrue()
        // El worker de los avisos sí sigue con supervisord (Horizon y planificador): no declara otro comando.
        ->and(servicioDeProduccion('worker'))->not->toHaveKey('command');
});

it('worker-lento declara lo que worker hereda del compose base, porque solo existe en producción', function (): void {
    $lento = servicioDeProduccion('worker-lento');
    $worker = servicioDeProduccion('worker');
    $base = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.yml', Yaml::PARSE_CUSTOM_TAGS);
    $valores = fn (mixed $lista): array => array_values((array) ($lista instanceof TaggedValue ? $lista->getValue() : $lista));

    expect($base['services'])->not->toHaveKey('worker-lento')
        ->and($lento['container_name'] ?? '')->toBe('seguridad-graneros-app-worker-lento')
        ->and($lento['image'] ?? '')->toBe($worker['image'])
        ->and($lento['restart'] ?? '')->toBe('unless-stopped')
        ->and($lento['user'] ?? '')->toBe('root')
        ->and($lento['depends_on'] ?? [])->toBe($worker['depends_on'])
        // Mismas variables y volúmenes que el worker: misma base, mismo Redis, mismo .env.
        ->and($valores($lento['environment'] ?? []))->toBe($valores($worker['environment']))
        ->and($valores($lento['volumes'] ?? []))->toBe($valores($worker['volumes']))
        // Las redes del transcriptor y de visión: sin ellas no llega a los microservicios.
        ->and($lento['networks'] ?? [])->toBe($base['services']['worker']['networks'])
        ->and($lento)->toHaveKeys(['mem_limit', 'cpus'])
        // El maestro de Horizon se nombra por el hostname: distinto del de `worker`, que no fija ninguno.
        ->and($lento['hostname'] ?? '')->toBe('worker-lento')
        ->and($worker)->not->toHaveKey('hostname')
        ->and($base['services']['worker'])->not->toHaveKey('hostname');
});

it('el control de salud de cada worker busca a SU maestro de Horizon y no se encuentra a sí mismo', function (): void {
    $base = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.yml', Yaml::PARSE_CUSTOM_TAGS);
    $deLento = implode(' ', (array) (servicioDeProduccion('worker-lento')['healthcheck']['test'] ?? []));
    $deWorker = implode(' ', (array) ($base['services']['worker']['healthcheck']['test'] ?? []));

    // `$$` es un `$` para Compose: el patrón queda anclado al final. Sin ancla,
    // `pgrep -f` encuentra al shell del propio chequeo (que lleva el patrón en
    // su línea de comandos) y declara sano un contenedor sin Horizon.
    expect($deLento)->toContain("pgrep -f 'artisan horizon --environment=production-lento\$\$'")
        ->and($deWorker)->toContain("pgrep -f 'artisan horizon\$\$'")
        // Sin control propio, worker-lento heredaría el de la imagen (curl a :8000/up).
        ->and($deLento)->not->toContain('curl')
        // El worker de producción no pisa el control del base.
        ->and(servicioDeProduccion('worker'))->not->toHaveKey('healthcheck');
});

it('el job de despliegue dura lo suficiente para drenar las colas lentas y volver atrás', function (): void {
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/imagen.yml');
    $minutos = (int) ($flujo['jobs']['desplegar']['timeout-minutes'] ?? 0);

    // El drenado más largo, más las dos esperas de salud con su techo de 300 s,
    // más diez minutos para respaldar, bajar la imagen y construir.
    expect($minutos * 60)->toBeGreaterThanOrEqual(graciaEnProduccion('worker-lento') + 2 * 300 + 600);
});

it('la app y Reverb no heredan ese plazo: un corte HTTP no se alarga para esperar a nadie', function (): void {
    expect(servicioDeProduccion('app'))->not->toHaveKey('stop_grace_period')
        ->and(servicioDeProduccion('reverb'))->not->toHaveKey('stop_grace_period');
});
```

b) `tests/Feature/HorizonConfiguradoTest.php`:
- En el dataset de `it('supervisa las dos colas de transcripción con timeout largo y un proceso fijo', …)`, las dos filas `['production', …]` pasan a `['production-lento', 'transcripcion', 300]` y `['production-lento', 'transcripcion-urgente', 300]`.
- En `it('supervisa la cola de visión con timeout y un proceso fijo', …)`, el dataset pasa de `['production', 'local']` a `['production-lento', 'local']`.
- Reemplazar el último test del archivo (`it('los cuatro supervisores juntos no superan los cinco procesos que caben en el worker', …)`, con su comentario) por:

```php
/**
 * Los supervisores que un entorno de Horizon de verdad levanta: Horizon no
 * provisiona los que quedan con `maxProcesses` en cero (`ProvisioningPlan::deploy`).
 *
 * @return list<string>
 */
function supervisoresQueLevanta(string $entorno): array
{
    $plan = ProvisioningPlan::get('maestro');

    return array_values(array_filter(
        array_keys((array) config('horizon.defaults')),
        fn (string $supervisor): bool => ($plan->optionsFor($entorno, $supervisor)->maxProcesses ?? 0) > 0,
    ));
}

function procesosDeColaDe(string $entorno): int
{
    $plan = ProvisioningPlan::get('maestro');

    return array_sum(array_map(
        fn (string $supervisor): int => (int) $plan->optionsFor($entorno, $supervisor)->maxProcesses,
        supervisoresQueLevanta($entorno),
    ));
}

/*
 * Producción corre dos maestros de Horizon: `worker` (entorno `production`)
 * lleva los avisos y `worker-lento` (entorno `production-lento`) la
 * transcripción y la visión. Al recibir SIGTERM, Horizon deja de tomar trabajos
 * en TODOS sus supervisores hasta que termina el que tiene: con las colas
 * juntas, una transcripción de 300 s dejaba los avisos de pánico sin worker
 * durante todo el drenado de un despliegue.
 *
 * Horizon fusiona `defaults` en cada entorno, así que un supervisor que el
 * entorno no nombra SÍ arranca. Si una cola quedara en los dos maestros se
 * procesaría con el doble de procesos; si no quedara en ninguno, sus trabajos
 * esperarían para siempre sin que nada dé error.
 */
it('en producción cada supervisor vive en un solo maestro de Horizon y ninguno queda sin dueño', function () {
    $todos = array_keys((array) config('horizon.defaults'));
    $rapido = supervisoresQueLevanta('production');
    $lento = supervisoresQueLevanta('production-lento');

    expect($rapido)->toBe(['supervisor-1'])
        ->and($lento)->toBe(['transcripcion', 'transcripcion-urgente', 'vision'])
        ->and(array_intersect($rapido, $lento))->toBe([])
        ->and(array_values(array_merge($rapido, $lento)))->toBe($todos);
});

it('el worker de los avisos no espera a ningún trabajo de más de un minuto', function () {
    $plan = ProvisioningPlan::get('maestro');

    foreach (supervisoresQueLevanta('production') as $supervisor) {
        expect($plan->optionsFor('production', $supervisor)->timeout)->toBeLessThanOrEqual(60, $supervisor);
    }
});

it('en desarrollo un solo worker sigue llevando todas las colas', function () {
    expect(supervisoresQueLevanta('local'))->toBe(array_keys((array) config('horizon.defaults')));
});

/*
 * El techo de procesos de cada contenedor, atado a su `mem_limit`. Cada PHP de
 * cola ronda los 80-120 MB, y al lado corren el maestro y un proceso por
 * supervisor (y, en `worker`, supervisord y schedule:work). Lo vería el OOM
 * killer, no una prueba.
 */
it('los procesos de cada worker caben en la memoria de su contenedor', function () {
    $base = Yaml::parseFile(base_path('docker-compose.yml'), Yaml::PARSE_CUSTOM_TAGS);
    $produccion = Yaml::parseFile(base_path('docker-compose.prod.yml'), Yaml::PARSE_CUSTOM_TAGS);

    // `worker`: producción hereda los 896m del base, donde (desarrollo) lleva las cuatro colas.
    expect(procesosDeColaDe('local'))->toBeLessThanOrEqual(6)
        ->and(procesosDeColaDe('production'))->toBeLessThanOrEqual(3)
        ->and($base['services']['worker']['mem_limit'])->toBe('896m', 'el worker volvió a menos de 896m: seis procesos de cola no caben')
        ->and($produccion['services']['worker'])->not->toHaveKey('mem_limit')
        // `worker-lento`: tres procesos de cola, tres supervisores y el maestro.
        ->and(procesosDeColaDe('production-lento'))->toBeLessThanOrEqual(3)
        ->and($produccion['services']['worker-lento']['mem_limit'] ?? null)->toBe('640m');
});
```

Verificación:
```bash
bash "$S/verificar.sh" menos-corte-ajustes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/HorizonConfiguradoTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/HorizonConfiguradoTest.php tests/Unit/ProcesosDeColaTest.php tests/Feature/MemoriaDelMaestroDeHorizonTest.php tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php tests/Feature/DespliegueVuelveAtrasTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 2 'APP_URL=x DB_DATABASE=x DB_USERNAME=x DB_PASSWORD=x DB_ROOT_PASSWORD=x REDIS_PASSWORD=x TRANSCRIPTOR_TOKEN=x VISION_TOKEN=x docker compose --env-file /dev/null -f docker-compose.yml -f docker-compose.prod.yml config -q'
```

Commit: `fix(despliegue): las colas de transcripción y visión pasan a worker-lento para que su drenado no detenga los avisos`

## Tarea 3: el despliegue pausa el worker anterior, lo recrea apenas la app queda sana y deja las colas lentas para el final (B-3 y B-1, la ida)

Archivos: `.github/workflows/imagen.yml` (solo el `run` del paso «Desplegar y verificar», fuera de `volver_atras`), `tests/Feature/DespliegueVuelveAtrasTest.php`.

Qué cambia en el guion (los fragmentos van sin la sangría del YAML; el constructor los pone con la sangría del bloque `run`).

1. Antes del comentario «Al commit que pasó el CI…» (`imagen.yml:529`), y por lo tanto antes de la trampa de la línea 689, agregar:

```bash
# Las colas lentas (transcripción y visión) viven en su propio servicio,
# `worker-lento`, desde la versión que lo trae. El script despliega
# también versiones anteriores (vuelta atrás), así que le pregunta al
# compose del checkout, igual que `alinear_clave_redis`.
CONTENEDOR_WORKER_LENTO="seguridad-graneros-app-worker-lento"
tiene_worker_lento() {
    [ -f docker-compose.prod.yml ] && grep -qE '^  worker-lento:' docker-compose.prod.yml
}
# Si el checkout no trae el servicio pero el contenedor quedó de una
# versión que sí, se retira: correría código de otra versión sobre las
# mismas colas que el worker único de la versión anterior. `docker stop`
# respeta el plazo con que se creó (330 s): termina el trabajo en curso.
retirar_worker_lento_huerfano() {
    if tiene_worker_lento; then
        return 0
    fi
    if [ -z "$(docker ps -aq --filter "name=^${CONTENEDOR_WORKER_LENTO}$" 2>/dev/null || true)" ]; then
        return 0
    fi
    echo "::warning::La versión de este checkout no trae el servicio worker-lento: se detiene y se retira el contenedor que quedó de la versión que sí."
    docker stop "$CONTENEDOR_WORKER_LENTO" || true
    docker rm -f "$CONTENEDOR_WORKER_LENTO" || true
}
```

2. `imagen.yml:778`: el filtro pasa a `grep -vxE 'worker|worker-lento|reverb'` (el `up -d` general no recrea ninguno de los tres). Ajustar el comentario de arriba (772-777): ya no dice «al final» para el worker.

3. Reemplazar el bloque de `imagen.yml:896-906` (desde `SERVICIOS_A_RECREAR="app"` hasta `LEVANTE_NUEVA=1`, ambos incluidos) por el de abajo. El `# shellcheck disable=SC2086` y el `up -d --force-recreate $SERVICIOS_A_RECREAR` que siguen (907-908) no cambian. Ajustar el comentario de 891-895: ya no hay segunda recreación del worker.

```bash
SERVICIOS_A_RECREAR="app"
REVERB_YA_RECREADO=""
COLA_YA_RECREADA=""
LENTO=""
if tiene_worker_lento; then
    LENTO="worker-lento"
fi
if redis_al_dia; then
    echo "Redis ya corre con la clave vigente: no se reinicia."
else
    echo "Redis se recrea: su clave cambió, no tiene o no se pudo comprobar. Con él van sus clientes."
    SERVICIOS_A_RECREAR="redis app worker ${LENTO:+$LENTO }reverb"
    REVERB_YA_RECREADO=1
    COLA_YA_RECREADA=1
fi
iniciar_sondeo
# Antes de la pausa, no después: desde acá cualquier fallo recrea el
# worker en la vuelta atrás, y un Horizon recreado no queda en pausa.
LEVANTE_NUEVA=1

# El worker anterior deja de TOMAR trabajos (termina el que tiene): lo
# que encole la app nueva lo toma solo el worker nuevo, que se recrea
# apenas la app queda sana. Si no se puede pausar (no hay worker
# corriendo) se avisa y se sigue: es el comportamiento anterior.
PAUSA_DESDE=""
RESUMEN_PAUSA="no hubo pausa: el worker se recreó junto con Redis"
if [ -z "$COLA_YA_RECREADA" ]; then
    if $COMPOSE exec -T --user www-data worker php artisan horizon:pause; then
        PAUSA_DESDE=$(date +%s)
    else
        RESUMEN_PAUSA="no se pudo pausar el worker anterior"
        echo "::warning::No se pudo pausar Horizon en el worker anterior: hasta que se recree puede tomar trabajos encolados por la app nueva."
    fi
fi
```

4. Inmediatamente después del chequeo `if ! redis_al_dia; then … exit 1; fi` de `imagen.yml:927-930`, y antes del comentario de Shield (932), agregar:

```bash
# ── El worker de avisos: apenas la app nueva está sana ───────────────
# Antes se recreaba al final, después de Shield, los catálogos y las
# cachés: entre uno y seis minutos con el worker ANTERIOR tomando los
# trabajos de la app nueva y su planificador corriendo sobre el esquema
# migrado. Ahora va acá. Lleva solo `avisos` y `default` (60 s por
# trabajo), así que Docker lo espera 70 s y no los 330 de una
# transcripción: esas colas viven en `worker-lento`.
DRENADO_SEGUNDOS=0
if [ -z "$COLA_YA_RECREADA" ]; then
    DRENADO_DESDE=$(date +%s)
    APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --force-recreate worker
    if [ -n "$PAUSA_DESDE" ]; then
        RESUMEN_PAUSA="$(( $(date +%s) - PAUSA_DESDE )) s"
    fi
    if ! esperar_sano "$CONTENEDOR_WORKER"; then
        echo "::error::El worker no quedó sano con la imagen nueva: se vuelve atrás."
        exit 1
    fi
    DRENADO_SEGUNDOS=$(( $(date +%s) - DRENADO_DESDE ))
fi
```

5. Reemplazar el bloque final de `imagen.yml:980-1009` (desde el comentario «Worker y Reverb: una sola vez, al final» hasta `DRENADO_SEGUNDOS=$(( … ))`, ambos incluidos) por:

```bash
# ── Las colas lentas y Reverb: una sola vez, al final ────────────────
# `worker-lento` (transcripción y visión) se recrea acá: Docker le da
# 330 s (`stop_grace_period`) para terminar la transcripción en curso,
# y esa espera ya no congela los avisos, que tienen su propio worker
# recreado más arriba. En el primer despliegue con este servicio el
# contenedor no existe todavía: este mismo `up` lo crea. Reverb, solo
# si cambió lo que carga.
SERVICIOS_FINALES=""
LENTO_SE_RECREO="no: esta versión no trae worker-lento"
if [ -n "$LENTO" ]; then
    if [ -n "$COLA_YA_RECREADA" ]; then
        LENTO_SE_RECREO="sí, junto con Redis"
    else
        SERVICIOS_FINALES="$LENTO"
    fi
fi
REVERB_SE_RECREO="no: no cambió lo que carga, el WebSocket no se cortó"
RECREAR_REVERB=""
if [ -n "$REVERB_YA_RECREADO" ]; then
    REVERB_SE_RECREO="sí, junto con Redis"
elif [ -n "$REVERB_CAMBIA" ]; then
    RECREAR_REVERB=1
    SERVICIOS_FINALES="${SERVICIOS_FINALES:+$SERVICIOS_FINALES }reverb"
    REVERB_SE_RECREO="sí: cambió lo que carga o no había huella"
fi
if [ -n "$SERVICIOS_FINALES" ]; then
    LENTO_DESDE=$(date +%s)
    # shellcheck disable=SC2086
    APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --force-recreate $SERVICIOS_FINALES
    if [ -n "$LENTO" ] && [ -z "$COLA_YA_RECREADA" ]; then
        if ! esperar_sano "$CONTENEDOR_WORKER_LENTO"; then
            echo "::error::El worker de las colas lentas no quedó sano con la imagen nueva: se vuelve atrás."
            exit 1
        fi
        LENTO_SE_RECREO="sí; drenado y arranque, $(( $(date +%s) - LENTO_DESDE )) s"
    fi
    if [ -n "$RECREAR_REVERB" ] && ! esperar_sano "$CONTENEDOR_REVERB"; then
        echo "::error::Reverb no quedó sano con la imagen nueva: se vuelve atrás."
        exit 1
    fi
fi
# Una versión sin `worker-lento` (vuelta atrás a mano) no deja el
# contenedor de la versión que sí lo traía.
retirar_worker_lento_huerfano
```

6. En el resumen (`imagen.yml:1068`), después de la línea «Worker: recreado una vez…» agregar dos líneas; la de Worker y la de Reverb no cambian:

```bash
echo "- Worker: recreado una vez; drenado y arranque, ${DRENADO_SEGUNDOS} s."
echo "- Cola de avisos en pausa: ${RESUMEN_PAUSA}."
echo "- Colas lentas (worker-lento) recreadas: ${LENTO_SE_RECREO}."
```

Reglas:
- `LEVANTE_NUEVA=1` queda ANTES de la pausa: cualquier fallo posterior recrea el worker en la vuelta atrás, y un Horizon recreado no queda en pausa.
- La pausa no puede abortar el despliegue: va dentro de `if …; then … else … fi`.
- Solo se pausa `worker`. `worker-lento` no se pausa ni se toca hasta el final.
- En esta tarea NO se toca el cuerpo de `volver_atras` (líneas 623-688) ni `timeout-minutes`: es la Tarea 4.
- Las variables `CONTENEDOR_WORKER` y `CONTENEDOR_REVERB` (790-791) se quedan donde están.

Tests de aceptación, todos en `tests/Feature/DespliegueVuelveAtrasTest.php`.

a) El helper `desplegarConDoblesDeDocker` gana tres parámetros al final de la firma, con valor por defecto `false` (así los tests existentes no cambian de escenario): `bool $versionNuevaConWorkerLento = false, bool $versionViejaConWorkerLento = false, bool $workerLentoCorriendo = false`. En el docblock, después de la línea de `$composeListaServicios`:

```php
 * @param  bool  $versionNuevaConWorkerLento  el compose de la versión pedida trae el servicio `worker-lento`
 * @param  bool  $versionViejaConWorkerLento  el compose de la versión anterior trae el servicio `worker-lento`
 * @param  bool  $workerLentoCorriendo  `docker ps -aq` encuentra el contenedor de `worker-lento`
```

Reemplazar la línea `$servicios = $composeListaServicios ? … : 'true';` (99) por:

```php
// La lista sale del compose del checkout: con `worker-lento` solo si esa versión lo trae.
$servicios = $composeListaServicios
    ? "printf 'app\\nreverb\\nworker\\ndb\\nredis\\nosrm\\ntranscriptor\\nvision\\n'; if grep -q 'worker-lento' '$dir/trabajo/docker-compose.prod.yml' 2>/dev/null; then echo worker-lento; fi"
    : 'true';
$lentoQueResponde = $workerLentoCorriendo ? '*"ps -aq"*"worker-lento"*) echo contenedor ;;' : '';
```

En el `case` del doble de `docker`, agregar la línea `  $lentoQueResponde` justo debajo de `  $baseQueResponde`. Y reemplazar las dos líneas de `$composeViejo` / `$composeNuevo` (118-119) por:

```php
$composeViejo = ($versionViejaSinClave ? 'services: {}' : 'secrets: redis_password').($versionViejaConWorkerLento ? "\n  worker-lento:" : '');
$composeNuevo = ($versionNuevaSinClave ? 'services: {}' : 'secrets: redis_password').($versionNuevaConWorkerLento ? "\n  worker-lento:" : '');
```

b) Tests existentes que cambian (el resto no se toca):

- En el dataset de `it('vuelve al commit y a la imagen anteriores, con cachés y salud, si falla el paso indicado', …)`, la entrada `'recrear el worker al final' => […]` se reemplaza por `'comprobar el tiempo real, al final' => ['tinker --execute'],` (en ese escenario Redis se recrea con sus clientes y ya no hay un `up` aparte del worker; el fallo al recrear el worker lo cubre un test nuevo de abajo).
- `it('con la clave vigente el despliegue no reinicia Redis', …)` queda:

```php
it('con la clave vigente el despliegue no reinicia Redis', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toMatch('/up -d --force-recreate app\n/')
        ->and($r['bitacora'])->toMatch('/up -d --force-recreate worker\n/')
        ->and($r['bitacora'])->toMatch('/up -d --force-recreate reverb\n/')
        ->and($r['bitacora'])->not->toContain('force-recreate redis')
        ->and($r['salida'].$r['bitacora'])->not->toContain(hash('sha256', CLAVE_REDIS_DE_PRUEBA));
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

- `it('el worker y Reverb se recrean una sola vez, al final, y ya no hay segundo reinicio', …)` se reemplaza por:

```php
it('el worker se recrea una sola vez, apenas la app está sana, y Reverb una sola vez, al final', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente');
    $b = $r['bitacora'];
    $worker = (int) strpos($b, "up -d --force-recreate worker\n");
    $reverb = (int) strpos($b, "up -d --force-recreate reverb\n");

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->not->toContain('restart')
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\bworker\b/', $b))->toBe(1)
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\breverb\b/', $b))->toBe(1)
        // Primero solo la app…
        ->and($b)->toMatch('/up -d --force-recreate app\n/')
        // …y el worker en cuanto la app está sana: antes de Shield, los catálogos y las cachés.
        ->and($worker)->toBeGreaterThan((int) strpos($b, "up -d --force-recreate app\n"))
        ->and($worker)->toBeLessThan((int) strpos($b, 'shield:generate'))
        ->and($worker)->toBeLessThan((int) strpos($b, 'config:cache'))
        // Reverb, al final.
        ->and($reverb)->toBeGreaterThan((int) strpos($b, 'octane:reload'))
        // El `up -d` general nombra a todos menos a la cola y a Reverb: a secas los recrearía.
        ->and($b)->toMatch('/compose [^\n]* up -d app db redis osrm transcriptor vision\n/')
        ->and($r['resumen'])->toContain('Worker: recreado una vez');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

- En `it('Reverb no se recrea si no cambió lo que carga: …', …)`, la aserción `->and($primero['bitacora'])->toContain('up -d --force-recreate worker reverb')` pasa a `->and($primero['bitacora'])->toMatch('/up -d --force-recreate reverb\n/')`. El resto del test no cambia.
- En `it('Reverb sí se recrea si cambió lo que carga, o si no se puede saber', …)`, `->and($r['bitacora'])->toContain('up -d --force-recreate worker reverb')` pasa a `->and($r['bitacora'])->toMatch('/up -d --force-recreate reverb\n/')`.
- En `it('sin huella anterior Reverb se recrea, como siempre', …)`, `expect($r['bitacora'])->toContain('up -d --force-recreate worker reverb')` pasa a `expect($r['bitacora'])->toMatch('/up -d --force-recreate reverb\n/')`.
- `it('si cambia la clave de Redis sus clientes van con él, y el worker vuelve a recrearse al final', …)` se reemplaza por:

```php
it('si cambia la clave de Redis sus clientes van con él, una sola vez y sin pausa', function () {
    $base = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');
    $r = desplegarConDoblesDeDocker(redisVivo: 'otra', arbolDeReverb: 'arbol-1', huellaDeReverbPrevia: $base['huella']);
    $b = $r['bitacora'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->toContain('up -d --force-recreate redis app worker reverb')
        // Ni el worker ni Reverb se recrean por segunda vez.
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\bworker\b/', $b))->toBe(1)
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\breverb\b/', $b))->toBe(1)
        // El worker anterior muere con Redis: no hay nada que pausar.
        ->and($b)->not->toContain('horizon:pause')
        ->and($r['resumen'])->toContain('junto con Redis');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

c) Tests nuevos, al final del archivo:

```php
/*
 * ── Ajustes de la auditoría del despliegue con menos corte (2026-11-18) ──────
 *
 *  - B-1: las colas lentas (transcripción, visión) viven en `worker-lento`; el
 *    worker de `avisos` ya no espera 330 s a que termine una transcripción;
 *  - B-2: la vuelta atrás no reinicia lo que acaba de recrear;
 *  - B-3: el worker anterior se pausa antes de cambiar la app y el nuevo se
 *    recrea apenas la app queda sana.
 */
it('pausa el Horizon anterior justo antes de cambiar la app y recrea el worker apenas queda sana', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente');
    $b = $r['bitacora'];
    $pausa = (int) strpos($b, 'exec -T --user www-data worker php artisan horizon:pause');
    $app = (int) strpos($b, "up -d --force-recreate app\n");
    $worker = (int) strpos($b, "up -d --force-recreate worker\n");

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($pausa)->toBeGreaterThan(0)
        ->and($pausa)->toBeLessThan($app)
        // Entre la pausa y el cambio de la app no hay nada: ni build, ni pull, ni migración.
        ->and(substr($b, $pausa, $app - $pausa))->not->toMatch('/ build | pull |migrate/')
        ->and($app)->toBeLessThan($worker)
        // Entre la app y el worker solo se levanta lo demás y se espera la salud.
        ->and(substr($b, $app, $worker - $app))->not->toMatch('/shield:generate|db:seed|:cache|octane:reload/')
        ->and($r['resumen'])->toMatch('/Cola de avisos en pausa: \d+ s\./');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si no puede pausar el worker anterior avisa y despliega igual', function () {
    $r = desplegarConDoblesDeDocker(fallaSi: 'horizon:pause', redisVivo: 'vigente');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('No se pudo pausar Horizon')
        ->and($r['bitacora'])->toMatch('/up -d --force-recreate worker\n/')
        ->and($r['resumen'])->toContain('Cola de avisos en pausa: no se pudo pausar el worker anterior.')
        ->and($r['marca'])->toBe(SHA_NUEVO_DESPLIEGUE);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si el despliegue falla con el worker en pausa, la vuelta atrás lo recrea: no queda pausado', function (string $fallaSi) {
    $r = desplegarConDoblesDeDocker(fallaSi: $fallaSi, redisVivo: 'vigente');
    $vuelta = despuesDeVolver($r['bitacora']);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['bitacora'])->toContain('horizon:pause')
        ->and($vuelta)->toMatch('/APP_IMAGE=\S+:'.SHA_VIEJO_DESPLIEGUE.' compose .* up -d --force-recreate app worker reverb\n/');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash')->with([
    'recrear la app' => ['up -d --force-recreate app$'],
    'levantar lo demás' => ['up -d app db redis'],
    'recrear el worker' => ['APP_IMAGE=\S+:'.SHA_NUEVO_DESPLIEGUE.' .* up -d --force-recreate worker$'],
]);

it('las colas lentas se recrean aparte y al final: su drenado no detiene a los avisos', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', versionNuevaConWorkerLento: true, versionViejaConWorkerLento: true);
    $b = $r['bitacora'];
    $worker = (int) strpos($b, "up -d --force-recreate worker\n");
    $lento = (int) strpos($b, "up -d --force-recreate worker-lento reverb\n");

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($worker)->toBeGreaterThan(0)
        ->and($lento)->toBeGreaterThan((int) strpos($b, 'octane:reload'))
        ->and($worker)->toBeLessThan((int) strpos($b, 'shield:generate'))
        // Una vez cada uno.
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\bworker-lento\b/', $b))->toBe(1)
        ->and(preg_match_all('/up -d --force-recreate worker\n/', $b))->toBe(1)
        // El `up -d` general tampoco lo recrea de paso.
        ->and($b)->toMatch('/compose [^\n]* up -d app db redis osrm transcriptor vision\n/')
        // Solo se pausa el worker de avisos: las colas lentas siguen hasta su turno.
        ->and($b)->not->toMatch('/exec [^\n]*worker-lento/')
        ->and($b)->not->toContain('docker stop')
        ->and($r['resumen'])->toMatch('/Colas lentas \(worker-lento\) recreadas: sí; drenado y arranque, \d+ s\./');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('el primer despliegue con worker-lento lo crea al final, sin paso manual', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', versionNuevaConWorkerLento: true);
    $b = $r['bitacora'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->toMatch('/APP_IMAGE=\S+:'.SHA_NUEVO_DESPLIEGUE.' compose .* up -d --force-recreate worker-lento reverb\n/')
        ->and($b)->toContain('seguridad-graneros-app-worker-lento')
        ->and($r['marca'])->toBe(SHA_NUEVO_DESPLIEGUE);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si cambia la clave de Redis, worker-lento va con sus clientes y no se recrea otra vez', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'otra', versionNuevaConWorkerLento: true, versionViejaConWorkerLento: true);
    $b = $r['bitacora'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->toMatch('/up -d --force-recreate redis app worker worker-lento reverb\n/')
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\bworker-lento\b/', $b))->toBe(1)
        ->and($b)->not->toContain('horizon:pause')
        ->and($r['resumen'])->toContain('Colas lentas (worker-lento) recreadas: sí, junto con Redis.');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('desplegar a mano una versión sin worker-lento retira el contenedor que quedó de la que sí', function () {
    $r = desplegarConDoblesDeDocker(evento: 'workflow_dispatch', redisVivo: 'vigente', versionViejaConWorkerLento: true, workerLentoCorriendo: true);
    $b = $r['bitacora'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->not->toMatch('/compose [^\n]*worker-lento/')
        ->and($b)->toContain('docker APP_IMAGE= stop seguridad-graneros-app-worker-lento')
        ->and($b)->toContain('docker APP_IMAGE= rm -f seguridad-graneros-app-worker-lento')
        ->and($r['resumen'])->toContain('Colas lentas (worker-lento) recreadas: no: esta versión no trae worker-lento.')
        ->and($r['marca'])->toBe(SHA_NUEVO_DESPLIEGUE);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

Verificación:
```bash
bash "$S/verificar.sh" menos-corte-ajustes 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/Auditoria/C7DespliegueConPasosDeLaAuditoriaTest.php'
```

Commit: `fix(despliegue): pausa el worker anterior, lo recrea apenas la app queda sana y deja las colas lentas para el final`

## Tarea 4: la vuelta atrás no drena dos veces ni deja `worker-lento` huérfano, y el job tiene tiempo para el peor caso (B-2)

Archivos: `.github/workflows/imagen.yml`, `tests/Feature/DespliegueVuelveAtrasTest.php`, `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`.

Qué cambia en el guion.

1. Junto a `LEVANTE_NUEVA=""` (`imagen.yml:547`) agregar `TOQUE_LENTO=""`. Se marca en los dos lugares donde la ida recrea `worker-lento` (código de la Tarea 3):
   - en la rama que recrea Redis con sus clientes, después de `COLA_YA_RECREADA=1`: `TOQUE_LENTO="$LENTO"`;
   - en el bloque final, después de `LENTO_DESDE=$(date +%s)` y antes del `up`: `TOQUE_LENTO="$LENTO"`.

2. En `volver_atras`, reemplazar las líneas `SERVICIOS_A_RECREAR="app worker reverb"` … `fi` (`imagen.yml:659-662`) por:

```bash
SERVICIOS_A_RECREAR="app worker reverb"
# `worker-lento` solo si esta corrida lo tocó o si Redis cambia de
# clave: recrearlo de más cortaría una transcripción por nada. Si no
# existe, lo crea el `up -d` de abajo.
if tiene_worker_lento && { [ -n "${TOQUE_LENTO:-}" ] || ! redis_al_dia; }; then
    SERVICIOS_A_RECREAR="app worker worker-lento reverb"
fi
if ! redis_al_dia; then
    SERVICIOS_A_RECREAR="redis ${SERVICIOS_A_RECREAR}"
fi
```

3. En `volver_atras`, reemplazar `$EJEC octane:reload` + `$COMPOSE restart worker reverb` (`imagen.yml:680-681`) por:

```bash
$EJEC octane:reload
# Sin `restart worker reverb`: el `--force-recreate` de arriba ya los
# dejó con la imagen y el `.env` de esta versión, y las cachés que se
# acaban de rehacer viven en el contenedor de la app, no en los suyos.
# Reiniciarlos drenaba la cola por segunda vez.
retirar_worker_lento_huerfano
```

4. `timeout-minutes` del job `desplegar` (`imagen.yml:259-262`) pasa a:

```yaml
# 80: el peor caso completo, ida y vuelta atrás, con cada espera en su techo.
# La cuenta la hace tests/Unit/DrenadoDelWorkerAlDesplegarTest.php. Un job
# cortado por tiempo no alcanza a volver atrás.
timeout-minutes: 80
```

Reglas:
- La rama de aborto temprano de `volver_atras` (`imagen.yml:644-655`, «nada de lo que sirve cambió») no se toca: ahí no se levantó nada y no hay nada que retirar.
- No agregar esperas de salud nuevas a la vuelta atrás.
- El `timeout-minutes` del job `construir` (línea 69) no cambia.
- El número 80 no se elige a mano: es el primer múltiplo de 5 que cubre el presupuesto del test (4630 s con los plazos de este plan). Si el test pide otro, manda el test.

Tests de aceptación.

a) `tests/Feature/DespliegueVuelveAtrasTest.php`, tests existentes que cambian:

- `it('vuelve al commit y a la imagen anteriores, con cachés y salud, si falla el paso indicado', …)` queda (el dataset ya trae el cambio de la Tarea 3):

```php
it('vuelve al commit y a la imagen anteriores, con cachés y salud, si falla el paso indicado', function (string $fallaSi) {
    $r = desplegarConDoblesDeDocker($fallaSi);
    $vuelta = despuesDeVolver($r['bitacora']);

    expect($r['codigo'])->not->toBe(0)
        // Vuelve al compose y a la imagen del último despliegue sano…
        ->and($r['bitacora'])->toContain('git reset --hard '.SHA_VIEJO_DESPLIEGUE)
        ->and($vuelta)->toContain('build transcriptor vision')
        ->and($vuelta)->toMatch('/docker APP_IMAGE=ghcr\.io\/muni\/seguridad:'.SHA_VIEJO_DESPLIEGUE.' compose .* up -d/')
        ->and($vuelta)->not->toMatch('/up -d --wait/')
        // …rehace las cachés de la versión anterior y reinicia lo que guarda código en memoria…
        ->and($vuelta)->toContain('config:cache')
        ->and($vuelta)->toContain('permission:cache-reset')
        ->and($vuelta)->not->toContain('cache:clear')
        ->and($vuelta)->toContain('octane:reload')
        // El `--force-recreate` ya los dejó con la versión anterior: no hay segundo reinicio.
        ->and($vuelta)->toMatch('/up -d --force-recreate (redis )?app worker reverb\n/')
        ->and($vuelta)->not->toContain('restart')
        // …y le pregunta al sistema si responde.
        ->and($vuelta)->toContain('curl -fsS --max-time 5 -o /dev/null http://127.0.0.1:8050/up')
        ->and($r['salida'])->toContain('volvió a '.SHA_VIEJO_DESPLIEGUE)
        // La marca sigue apuntando a la versión sana.
        ->and($r['marca'])->toBe(SHA_VIEJO_DESPLIEGUE);
})->skip(fn (): bool => sinBashParaElDespliegue(), 'sin bash en este entorno')->with([
    'up -d de la imagen nueva' => ['APP_IMAGE=\S+:'.SHA_NUEVO_DESPLIEGUE.' .* up -d'],
    'shield:generate tras levantar' => ['shield:generate'],
    'un seeder' => ['TiposIncidenteSeeder'],
    'route:cache' => ['route:cache'],
    'comprobar el tiempo real, al final' => ['tinker --execute'],
    'reconstruir transcriptor y vision' => ['APP_IMAGE= .* build transcriptor vision'],
]);
```

- `it('si la versión nueva ya se levantó vuelve la app, y deja a Redis si su clave no cambió', …)` queda:

```php
it('si la versión nueva ya se levantó vuelve la app, y deja a Redis si su clave no cambió', function () {
    $r = desplegarConDoblesDeDocker(fallaSi: 'shield:generate', redisVivo: 'vigente');
    $vuelta = despuesDeVolver($r['bitacora']);

    expect($r['codigo'])->not->toBe(0)
        ->and($vuelta)->toMatch('/APP_IMAGE=\S+:'.SHA_VIEJO_DESPLIEGUE.' compose .* up -d --force-recreate app worker reverb/')
        ->and($r['bitacora'])->not->toContain('force-recreate redis')
        ->and($vuelta)->not->toContain('restart');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

b) Tests nuevos, al final del mismo archivo:

```php
it('si ese primer despliegue falla, la vuelta atrás retira el worker-lento: la versión anterior no lo conoce', function () {
    $r = desplegarConDoblesDeDocker(fallaSi: 'tinker --execute', redisVivo: 'vigente', versionNuevaConWorkerLento: true, workerLentoCorriendo: true);
    $vuelta = despuesDeVolver($r['bitacora']);

    expect($r['codigo'])->not->toBe(0)
        // La versión anterior se recrea sin nombrar un servicio que su compose no tiene…
        ->and($vuelta)->toMatch('/up -d --force-recreate app worker reverb\n/')
        ->and($vuelta)->not->toMatch('/compose [^\n]*worker-lento/')
        // …y el contenedor que quedó se detiene con su plazo y se retira.
        ->and($vuelta)->toContain('docker APP_IMAGE= stop seguridad-graneros-app-worker-lento')
        ->and($vuelta)->toContain('docker APP_IMAGE= rm -f seguridad-graneros-app-worker-lento')
        ->and(strpos($vuelta, 'stop seguridad-graneros-app-worker-lento'))->toBeGreaterThan(strpos($vuelta, 'up -d --force-recreate app worker reverb'))
        ->and($r['salida'])->toContain('no trae el servicio worker-lento')
        ->and($r['marca'])->toBe(SHA_VIEJO_DESPLIEGUE);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('la vuelta atrás no intenta retirar un worker-lento que no existe', function () {
    $r = desplegarConDoblesDeDocker(fallaSi: 'shield:generate', redisVivo: 'vigente');

    expect($r['codigo'])->not->toBe(0)
        ->and($r['bitacora'])->not->toContain('docker APP_IMAGE= stop')
        ->and($r['bitacora'])->not->toContain(' rm -f ');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('entre dos versiones con worker-lento, la vuelta atrás solo lo recrea si esta corrida lo tocó', function (string $fallaSi, bool $loRecrea) {
    $r = desplegarConDoblesDeDocker(fallaSi: $fallaSi, redisVivo: 'vigente', versionNuevaConWorkerLento: true, versionViejaConWorkerLento: true, workerLentoCorriendo: true);
    $vuelta = despuesDeVolver($r['bitacora']);

    expect($r['codigo'])->not->toBe(0)
        ->and($vuelta)->toMatch($loRecrea
            ? '/APP_IMAGE=\S+:'.SHA_VIEJO_DESPLIEGUE.' compose .* up -d --force-recreate app worker worker-lento reverb\n/'
            : '/APP_IMAGE=\S+:'.SHA_VIEJO_DESPLIEGUE.' compose .* up -d --force-recreate app worker reverb\n/')
        // El contenedor es de un servicio que la versión anterior sí tiene: no se retira.
        ->and($r['bitacora'])->not->toContain('docker APP_IMAGE= stop')
        ->and($vuelta)->not->toContain('restart');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash')->with([
    'falla antes de tocarlo: sigue con su transcripción' => ['shield:generate', false],
    'falla al recrearlo' => ['up -d --force-recreate worker-lento', true],
    'falla después de recrearlo' => ['tinker --execute', true],
]);
```

c) `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`:
- Al final del comentario de cabecera, reemplazar el cierre ` */` por:

```php
 *
 * Y el job de despliegue dura lo suficiente para el peor caso completo: la ida
 * con cada espera en su techo y, además, la vuelta atrás.
 */
```

- Agregar estas dos funciones después de `tiemposDeLosSupervisores()`:

```php
function guionDelDespliegue(): string
{
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/imagen.yml');

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

/**
 * El peor caso del job `desplegar`, en segundos: la ida completa con cada espera
 * en su techo y, después, la vuelta atrás. Los plazos salen de los archivos; lo
 * que no tiene techo en el guion (respaldo, descarga, artisan, construcción) va
 * como constante medida.
 *
 * @return array{ida: int, vuelta: int, total: int}
 */
function presupuestoDelDespliegue(): array
{
    $guion = guionDelDespliegue();
    if (preg_match('/^\s*TECHO_ARRANQUE=(\d+)\s*$/m', $guion, $techo) !== 1) {
        throw new RuntimeException('el guion ya no declara TECHO_ARRANQUE');
    }
    if (preg_match('/esperar_salud\(\) \{\s*for _ in \$\(seq 1 (\d+)\); do\s*if curl -fsS --max-time (\d+) [^\n]*\n\s*return 0\s*fi\s*sleep (\d+)/', $guion, $salud) !== 1) {
        throw new RuntimeException('el guion ya no declara esperar_salud como un bucle de curl y sleep');
    }

    $esperaSano = (int) $techo[1];                                  // techo de `esperar_sano`, por contenedor
    $esperaSalud = (int) $salud[1] * ((int) $salud[2] + (int) $salud[3]); // `esperar_salud` completo
    $rapido = graciaEnProduccion('worker');
    $lento = graciaEnProduccion('worker-lento');
    // Respaldo de la base, descarga de la imagen, migración, Shield, catálogos y cachés.
    $fijo = 600;
    // Construir transcriptor y vision: 13 minutos medidos el 16-11-2026.
    $construir = 780;

    // Ida: construir, cambiar la app, recrear el worker de avisos, esperar la
    // salud, y al final drenar las colas lentas y esperar a worker-lento y Reverb.
    $ida = $fijo + $construir + $esperaSano + $rapido + $esperaSano + $esperaSalud + $lento + $esperaSano + $esperaSano;
    // Vuelta: reconstruir, recrear (el drenado más largo manda: van en un solo
    // `up`, o es el retiro de worker-lento), esperar a la app y la salud.
    $vuelta = $construir + max($rapido, $lento) + $esperaSano + $esperaSalud;

    return ['ida' => $ida, 'vuelta' => $vuelta, 'total' => $ida + $vuelta];
}
```

- Reemplazar `it('el job de despliegue dura lo suficiente para drenar las colas lentas y volver atrás', …)` por:

```php
it('el job de despliegue dura lo suficiente para la ida completa y, además, la vuelta atrás', function (): void {
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/imagen.yml');
    $segundos = ((int) ($flujo['jobs']['desplegar']['timeout-minutes'] ?? 0)) * 60;
    $presupuesto = presupuestoDelDespliegue();

    expect($presupuesto['ida'])->toBeGreaterThan(graciaEnProduccion('worker') + graciaEnProduccion('worker-lento'))
        ->and($presupuesto['vuelta'])->toBeGreaterThan(graciaEnProduccion('worker-lento'))
        ->and($segundos)->toBeGreaterThanOrEqual($presupuesto['total'], "el peor caso son {$presupuesto['total']} s (ida {$presupuesto['ida']} + vuelta {$presupuesto['vuelta']})")
        // Y no mucho más: un job colgado retiene la cola de despliegues hasta su techo.
        ->and($segundos)->toBeLessThanOrEqual($presupuesto['total'] + 600);
});
```

Verificación:
```bash
bash "$S/verificar.sh" menos-corte-ajustes 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/Auditoria/C7DespliegueConPasosDeLaAuditoriaTest.php'
```

Commit: `fix(despliegue): la vuelta atrás no reinicia lo que acaba de recrear, retira worker-lento si la versión anterior no lo trae y el job cubre el peor caso`

## Tarea 5: runbook y registro de cambios

Archivos: `docs/DESPLIEGUE.md`, `CHANGELOG.md`, `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php` (un test).

Test de aceptación (agregar al final de `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`):

```php
it('el runbook y el registro de cambios explican los dos workers, la pausa y cómo deshacerla', function (): void {
    $runbook = (string) file_get_contents(dirname(__DIR__, 2).'/docs/DESPLIEGUE.md');
    $cambios = (string) file_get_contents(dirname(__DIR__, 2).'/CHANGELOG.md');

    expect($runbook)->toContain('worker-lento')
        ->toContain('production-lento')
        ->toContain('horizon:pause')
        ->toContain('horizon:continue')
        ->toContain('docker rm seguridad-graneros-app-worker-lento')
        ->toContain('Cola de avisos en pausa')
        ->toContain('Colas lentas (worker-lento) recreadas')
        ->toContain('80 minutos (`timeout-minutes`)')
        ->not->toContain('el worker se recrea una segunda vez')
        ->not->toContain('30 minutos (`timeout-minutes`)')
        ->and($cambios)->toContain('worker-lento')
        ->toContain('horizon:continue')
        ->not->toContain('pasa a 30 minutos');
});
```

Qué cambia en `docs/DESPLIEGUE.md`:

1. Línea 18 (lista de contenedores): agregar `worker-lento` (colas de transcripción y visión; solo en producción).
2. Líneas 205-218 (resumen del job): donde dice «reinicia `worker` y `reverb`» y «Ese reinicio … no es opcional», decir lo que pasa ahora: el worker se recrea apenas la app queda sana, `worker-lento` y Reverb al final (Reverb solo si cambió lo que carga), y remitir a «Despliegue con menos corte».
3. Sección «Despliegue con menos corte» (lista numerada, líneas 505-539), reescribir los pasos afectados:
   - paso 3: la lista de servicios se parte en la cola (`worker`, `worker-lento`) y Reverb, y todos los demás;
   - paso 8: antes de recrear la app se pausa el Horizon del worker anterior (`horizon:pause`): termina el trabajo que tiene y no toma más; la excepción de Redis pasa a «Redis y sus clientes (app, worker, worker-lento, Reverb) se recrean juntos, una sola vez, sin pausa»;
   - paso nuevo tras «espera a que la app esté healthy»: se recrea `worker` (Docker lo espera 70 s);
   - el paso de Shield, catálogos y cachés queda después;
   - paso final: se recrean `worker-lento` (Docker lo espera 330 s) y Reverb si su huella cambió.
4. «Qué se reinicia y cuántas veces» (541-555):
   - **El worker**: una vez, apenas la app queda sana; lleva `avisos`, `default` y el planificador; plazo de 70 s. Decir cuánto queda la cola `avisos` sin worker (desde la pausa hasta que arranca el worker nuevo) y que el resumen lo publica.
   - **worker-lento** (viñeta nueva): una vez, al final; transcripción y visión; plazo de 330 s; entorno de Horizon `production-lento`; sin planificador. Mientras tanto el worker-lento anterior sigue procesando esas colas con el código anterior (los trabajos llevan solo un id y las migraciones son aditivas).
   - El job tiene «80 minutos (`timeout-minutes`)» y por qué (ida completa más vuelta atrás; la cuenta está en `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`).
   - **Excepción** de Redis: sin «segunda vez».
5. «Qué publica el resumen del run» (562-575): son seis líneas; agregar `Cola de avisos en pausa: N s.` (o por qué no hubo pausa) y `Colas lentas (worker-lento) recreadas: sí/no.`
6. Subsección nueva «Los dos workers» (después de «Qué se reinicia…»), con:
   - qué corre en cada uno y por qué están separados (el SIGTERM de Horizon detiene todos sus supervisores);
   - cómo se comprueba: `docker exec seguridad-graneros-app-worker php artisan horizon:status` y lo mismo con `seguridad-graneros-app-worker-lento`; `docker inspect -f "{{.Config.StopTimeout}}"` da `70` y `330`;
   - **si un despliegue se corta a medias** (runner caído, job cancelado) el worker puede quedar en pausa: `docker exec -u www-data seguridad-graneros-app-worker php artisan horizon:continue`;
   - **si se revierte el merge de esta entrega**, el workflow anterior no conoce `worker-lento` y no lo retira; a mano, después de ese despliegue: `docker stop seguridad-graneros-app-worker-lento && docker rm seguridad-graneros-app-worker-lento` (el `stop` espera hasta 330 s a que termine la transcripción en curso);
   - levantar solo `worker` a mano en producción deja transcripción y visión sin nadie que las tome: siempre los dos.
7. «Guion del primer despliegue real» (634-662): en el paso 2 el orden esperado del log pasa a `horizon:pause`, `up -d --force-recreate app`, `up -d --force-recreate worker`, «⏱ Sin responder en …», `up -d --force-recreate worker-lento reverb`; en el paso 4, `StopTimeout` → `70` para `worker` y `330` para `worker-lento`, `docker ps` muestra los cuatro (app, worker, worker-lento, reverb) «healthy», y `horizon:status` en los dos workers; anotar que entre el `up` del worker y el de `worker-lento` (primer despliegue solamente) nadie atiende transcripción ni visión: los trabajos esperan en la cola; en el paso 6, la vuelta atrás recrea `app worker reverb` y retira `worker-lento`.
8. Línea 1019 (runbook manual de `octane:reload`): `$COMPOSE restart worker reverb` pasa a `$COMPOSE restart worker worker-lento reverb`, con una nota: es el camino manual, fuera del job.
9. Líneas 1130-1136 («Horizon con las colas nuevas»): aclarar que `horizon:terminate` dentro de `worker` solo reinicia el maestro de `avisos`/`default` (supervisord lo relanza); en `worker-lento` el maestro es el proceso principal del contenedor, así que termina el contenedor y lo relanza `restart: unless-stopped`.

Qué cambia en `CHANGELOG.md`, sección `## [Sin publicar]`:
- En «Cambiado», actualizar la entrada «El despliegue migra pegado al cambio de contenedor, recrea el worker y Reverb una sola vez y mide el corte»: el worker se recrea apenas la app queda sana, previa pausa del anterior, y ya no «al final».
- En «Cambiado», entrada nueva: **Las colas de transcripción y visión corren en un servicio propio, `worker-lento`.** Por qué (el drenado de 330 s congelaba `avisos`), plazos (70 s y 330 s), que el primer despliegue lo crea solo, y **Al desplegar:** el VPS suma un contenedor con tope de 640 MB; si un despliegue se corta a medias, `horizon:continue`; si se revierte esta entrega, retirar el contenedor a mano (remitir a `docs/DESPLIEGUE.md`, «Los dos workers»). Candados: `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`, `tests/Feature/HorizonConfiguradoTest.php`, `tests/Feature/DespliegueVuelveAtrasTest.php`.
- En «Corregido», actualizar la entrada «El worker tenía plazo real para terminar el trabajo en curso»: quitar «Compose espera 330 s» como plazo único y «pasa a 30 minutos»; decir 70 s / 330 s por servicio y 80 minutos.
- En «Corregido», entradas nuevas: la vuelta atrás ya no reinicia el worker y Reverb después de recrearlos; el control de salud del worker ya no se encuentra a sí mismo (`pgrep` anclado); el candado de migraciones reconoce llaves foráneas, índices y `ALTER` sin la palabra `COLUMN`.

Reglas: no subir ninguna versión ni crear una sección de versión nueva; no tocar `README.md`.

Verificación:
```bash
bash "$S/verificar.sh" menos-corte-ajustes 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'
bash "$S/verificar.sh" menos-corte-ajustes 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Auditoria/C7DespliegueConPasosDeLaAuditoriaTest.php'
```

Commit: `docs(despliegue): documenta los dos workers, la pausa de Horizon y el retiro de worker-lento`

## Tarea final

Verificación completa, desde la raíz del worktree. Cada comando por separado:

```bash
bash "$S/verificar.sh" menos-corte-ajustes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" menos-corte-ajustes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" menos-corte-ajustes final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" menos-corte-ajustes final './vendor/bin/pint --test'
bash "$S/verificar.sh" menos-corte-ajustes final 'red-team-fuzzer .'
bash "$S/verificar.sh" menos-corte-ajustes final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" menos-corte-ajustes final 'APP_URL=x DB_DATABASE=x DB_USERNAME=x DB_PASSWORD=x DB_ROOT_PASSWORD=x REDIS_PASSWORD=x TRANSCRIPTOR_TOKEN=x VISION_TOKEN=x docker compose --env-file /dev/null -f docker-compose.yml -f docker-compose.prod.yml config -q'
```

Notas:
- El `config -q` se puede validar sin el `.env`: `--env-file /dev/null` impide que Compose lea el del directorio y las variables van con valores de relleno en la línea. Comprobado con el prototipo (sale 0). No leer ni imprimir ningún `.env`.
- Lo que estas verificaciones NO prueban, y queda para el primer despliegue real (guion de `docs/DESPLIEGUE.md`): que `init: true` arranque en el Docker del VPS, que el control de salud anclado marque «healthy» a los dos workers, cuánto dura de verdad la pausa de `avisos`, y que el VPS tenga memoria para el contenedor nuevo.
- Después de construir, comprobar que el constructor no tocó `phpunit.xml`, la skill ni archivos fuera de los listados en cada tarea (`git diff --stat c9dc1e33..HEAD`).

## Fuera de alcance

- `phpunit.xml`, versiones (`composer.json`, `package.json`, etiquetas) y `README.md`.
- `docker/supervisord.conf` y `docker/docker-entrypoint.prod.sh`.
- Agregar `worker-lento` al compose de desarrollo, o cambiar el entorno `local` de Horizon.
- Pausar o recrear antes las colas lentas: el `worker-lento` anterior sigue procesando transcripción y visión hasta el final del despliegue.
- Detener el `schedule:work` anterior antes de cambiar la app (supervisord no expone `supervisorctl`): la ventana queda reducida al arranque de la app, no eliminada.
- Que la vuelta atrás espere la salud de `worker`, `worker-lento` o Reverb, o que deje de recrear Reverb cuando no cambió.
- Bajar el `mem_limit` de `worker` ahora que lleva menos procesos.
- El plazo de 10 s con que supervisord detiene `schedule:work` (una tarea programada en curso se corta, igual que hoy).
- Migraciones, código de `app/`, la consola React y los jobs de transcripción o visión.
- Publicar: push, PR, merge a `main` y despliegue no forman parte de este plan.
- Staging o ensayo del despliegue en un servidor (decisión vigente: sin staging hasta 2027).

PLAN_LISTO
