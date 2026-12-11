# Reporte queue-prefork: Tarea 3 y Tarea final (2026-11-27)

## Tarea 3: commit `7fe4f762`

- Rojo con `QUEUE_PREFORK=false` (cambio temporal en el test, revertido enseguida): falla porque no aparece
  `hp-template`, ya que Horizon corre stock (`verificacion.txt`, `tarea=3 rojo=1`).
- Verde con el comando exacto del plan: `1 passed (16 assertions)`, sin saltos (`tarea=3 exit=0`). Tras la
  corrida quedan 0 claves `qp_it_*` en Redis.
- Hubo tres arreglos respecto de lo que había escrito en la ronda 1:
  1. `new Redis` construía la fachada importada, no phpredis. Ahora usa `new \Redis` para el barrido y
     `Redis::connection()->ping()` para el chequeo de `beforeEach`, como pide el plan.
  2. `Redis::connection()->client('id')`, que aparece en el plan, no devuelve el CLIENT ID: `Connection::client()`
     de Laravel devuelve el objeto phpredis y no usa el argumento. El job fallaba con «Object of class Redis could
     not be converted to int». Se reemplazó por `->command('client', ['id'])`, que sí ejecuta `CLIENT ID`. Pasa
     lo mismo en el fixture y en el test.
  3. **El test, no la app.** Antes de lanzar Horizon se hace `DB::disconnect()`. Sin eso, Horizon hereda el socket
     de MariaDB que abre `TestCase::setUp()` y queue-prefork rechaza el template con «unsafe template: fd 5:
     socket». También se rehacen el `RedisManager` y `Horizon::use()` después de cambiar el prefijo, porque los
     dos copian las opciones al construirse. Sin eso la suite despachaba a `laravel-database-queues:default`.
- Limpieza de mis corridas de diagnóstico en la infraestructura de prueba del carril (`pest-qp-redis`,
  `sistema_test`): borré 10 claves `laravel*`, que eran 6 jobs del fixture encolados con el prefijo viejo y sus
  registros de Horizon, y 4 filas de `failed_jobs` del fixture.

## Tarea final

- `final` 2: PHPStan `[OK] No errors` (exit 0).
- `final` 3: `red-team-fuzzer` 0 ALTO y 0 MEDIO. `universal-pattern-detector --with-semgrep` 0/0/0.
- **`final` 1: NO está en verde.** Exit 2: `145 failed, 101 skipped, 8303 passed` en 4060 s. Los tres archivos de
  queue-prefork pasan dentro de la suite.
  El informe no trae una línea base de develop, así que clasifiqué los 145 fallos uno por uno. Todos caen en
  dos causas del **entorno del runner** y ninguno en el diff de la rama, que solo toca composer, `.env.example`,
  CHANGELOG, DESPLIEGUE y los tests nuevos:
  - **103 por Reverb sin clave**: «Failed to create broadcaster for connection "reverb" … `$auth_key` must be of
    type string». `queue-prefork-docker.sh` no define `REVERB_*` (el `.env` montado está vacío); el CI las genera
    (`.github/workflows/ci.yml:630`). Son 16 archivos de broadcasting, canales y tiempo real.
  - **42 por `bash: not found`** (exit 127): la imagen `seguridad-graneros-worker` es Alpine sin bash, y estos tests
    corren scripts de bash. Son 6 archivos: `RedisSobreviveAlReinicioEnElCiTest`, `WorkflowDeDespliegueTest`,
    `WorkflowSincronizarApkTest`, `AuditarReconoceLaBaseMunicipalTest`, `EscenariosDeTerrenoEnElCiTest` y
    `LimpiezaGhcrTest`.
  No toqué tests ajenos. Para que `final` 1 salga en verde en este carril, el coordinador tendría que darle al
  runner las `REVERB_*` sintéticas y una imagen con bash, o aceptar como línea base la corrida en CI.
