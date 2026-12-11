# dispositivos-graneros: la sonda de redis exige PONG (28-nov-2026)

Rama `bugfix/healthcheck-redis-pong-20261128` (worktree `~/ai-worktrees/redis-noauth-dispositivos`).
Base `6ba6cf9`. **Solo local: sin push, sin PR, sin merge y sin despliegue** (fuera de alcance del plan).

## Qué estaba mal

`redis-cli --user healthcheck ping` sale con **0** aunque Redis conteste NOAUTH o WRONGPASS: el
error de autenticación va en la respuesta, no en el código de salida. La sonda marcaba el
contenedor `healthy` sin haberse autenticado nunca, así que una contraseña mal puesta o un ACL
roto pasaban inadvertidos y el Redis caía después de que el despliegue dijera que estaba bien.

Comprobado contra un `redis:7-alpine` con ACL (contenedor desechable, no se tocó el stack):

| Caso | `redis-cli … ping` | `… \| grep -q PONG` |
|---|---|---|
| sin contraseña (NOAUTH) | imprime el error, **sale 0** | sale 1 |
| contraseña incorrecta (WRONGPASS) | imprime el error, sale 1 | sale 1 |
| contraseña correcta | PONG, sale 0 | sale 0 |

## Qué cambió

La sonda es ahora fail-closed: `| grep -q PONG` exige la respuesta, no el código de salida.

- `docker-compose.yml` y `docker-compose.prod.yml`: la línea del `test:` del servicio `redis`.
  Los dos compose comparten la sonda y el ACL, así que el arreglo no puede depender del orden
  de fusión.
- `tests/Unit/RedisEndurecidoTest.php`: se extiende la prueba existente del healthcheck (no se
  crea una nueva) con `toMatch('/ping \| grep -q PONG$/')`, sobre las dos variantes del dataset.
- `docs/redis-acl.md`: reproducía la línea del compose tal cual; con la sonda nueva el
  documento mostraba un comando que ya no es el del despliegue.

Fuera de alcance y sin tocar: el ACL, el `redis.conf`, el usuario `healthcheck`, la forma de leer
la contraseña del secreto, `RedisAclTest.php` y `DockerComposeProduccionTest.php`.

## Verificación

Todo en `.superpowers/minimax/redis-pong-dispositivos/verificacion.txt`:

- TDD: `./vendor/bin/pest tests/Unit/RedisEndurecidoTest.php` en **rojo** primero (2 fallos, las
  dos variantes) y luego en **verde** (15 pruebas).
- Affected area: `RedisEndurecidoTest` + `DockerComposeProduccionTest` + `RedisAclTest` → 29
  pruebas, 231 assertions, en verde.
- Sonda fail-closed contra `redis:7-alpine` con ACL: los tres casos del cuadro de arriba.
- Configuración efectiva de producción (`docker compose config` con base + prod fusionados):
  la sonda sale con `| grep -q PONG`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: 0 hallazgos.
- Compuerta de entrega (`comprobar-entrega.sh`): sale 0.

### Fallos preexistentes (no del cambio)

`tests/Unit` deja 17 fallos en `ConfigEnvVaciaTest` y `MfaVersion1262Test`: el `vendor/` de este
worktree tiene `laravel-muni-mfa` como checkout `dev-develop` en vez de la `v1.26.2` que fija
`composer.lock` (`Call to undefined method …enteroConCeroComoUno()`). Se reproducen idénticos en
el commit base `6ba6cf9`, en un worktree temporal con el mismo `vendor/`.

## Estado de la revisión

**APROBADO-PROVISIONAL (Codex)**, sin hallazgos: «modifica únicamente ambos healthchecks y el
test existente; cubre las dos variantes de Compose».

Queda provisional porque el diff toca **zona sensible** (`docker-compose*.yml`), y en esa zona la
confirmación la da otra casa. En este entorno no se pudo obtener:

- **Gemini**: vetado para los repos municipales por política (cuenta Google personal). No se
  forzó con `ARQ_GEMINI_MUNI=1`.
- **MiniMax**: no puede aprobar un diff que toque zona sensible (regla de la cadena).
- **Copilot**: la cuenta `muni-graneros` no tiene Copilot operativo (`gh copilot rc=1`).
- **claude / claude-api**: la clave de `~/.config/anthropic/arquitecto-api.key` responde
  «Invalid API key» y la CLI local está fijada a MiniMax-M3.

Dos condiciones del entorno que conviene conocer: `bwrap` no puede crear namespaces, así que
Codex necesita `CODEX_SIN_AISLAR=1` (sin eso devuelve un «CAMBIOS» falso porque no puede leer
nada); y la detección de entidad por ruta no reconoce los worktrees, así que Copilot necesita
`COPILOT_CUENTA=muni-graneros`.

**Pendiente:** la confirmación (segunda opinión) de la zona sensible, antes de cualquier push o
merge. No hay nada publicado.

## Commits

- `3182269` La sonda de redis exigía la respuesta, no el código de salida
- `78982f9` La documentación del ACL mostraba la sonda sin PONG
