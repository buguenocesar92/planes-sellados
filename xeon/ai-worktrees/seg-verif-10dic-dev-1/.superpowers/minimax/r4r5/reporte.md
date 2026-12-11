# Integración 11 (R4+R5) — reporte v8

Rama `release/claude-integracion-11-20261125`, worktree `/home/cesar/ai-worktrees/seguridad-integracion-11`.
Base de la revisión: `6d1e670c` (último HEAD aprobado). Sin push ni PR (orden de César). HEAD verificado: `b910b460`.

## Por qué hay una v8

El Xeon se reinició dos veces el 26-nov: se perdieron `/tmp/ai-worktrees` y el scratchpad (con el `verificacion.txt` y
el `reporte.md` de la v7, y el arnés). Worktree y arnés pasan a `~/ai-worktrees`; el plan se commitea (`1b2300f7`).

## Lo construido antes del reinicio (no se rehízo)

- **Tarea 14, `760325ef`** — merge de R3 (`7541d10d`). `git show --remerge-diff 760325ef`: 11 archivos, +16/−175.
  - `NoConviveCon.php` borrado; sus brazos y `clavesQueNoConviven()` fuera de `GuardasDeEncendido`; `tomarEnOrden()` y
    `borrarLasNacidas()` fuera de `FilaDeInterruptor`. `CambiadorDeInterruptores` y `FeatureCommand` toman SOLO la fila
    propia (upsert neutro + `valor(bloqueando: true)` + reevaluación de guardas dentro de la transacción).
  - `vite.config.js` y `AdminPanelProvider`: `foco-en-error.js` y `punto-en-el-mapa.ts`, una vez cada una.
  - `CLAUDE.md`: 22 entradas de Vite (11 del sistema + mapa + 2 consola + 2 público + ubicación + emergencia + 2 vecino +
    demo + sesión inactiva), igual a `vite.config.js`.
  - `README.md`: cuenta real; `docs/DESPLIEGUE.md:821`: «pueden encenderse juntas»; `CHANGELOG.md`: unión.
  - `phpunit.xml` = R3 (techo 1G, `sistema_test`); la base propia solo en disco con skip-worktree.
  - `TokenTerrenoController`: 426 y «sin ubicación»/«imprecisa» antes del cupo de fallos; «fuera de comuna» después del
    cupo y de comprobar la clave, misma respuesta con clave buena o mala; `IngresoEnLaZona::reglas()`/`delPedido()`.
    `HuellaIngresoController` sigue revisando la geocerca.
- **Tarea 15, `ed8c6ffa`** — `GeocercaYHuellaSimultaneasTest`: pedidos simultáneos (8 procesos, 20 vueltas, panel y
  consola) dejan las DOS encendidas.
- **Tarea 16, `f37ba10f`** — merge de develop `c3b2658a` (#352), sin cambios de árbol.

## Commits de la v8

| commit | qué | por qué |
|---|---|---|
| `1b2300f7` | plan v8 | que sobreviva a los reinicios |
| `608a6d59` (+ mayúscula en `07487292`) | docblock de `GeocercaYHuellaSimultaneasTest` sin «NoConviveCon» | el acuerdo pide `grep NoConviveCon app tests` vacío; el `! git grep` de la verificación de la Tarea 14 no corta con `set -e` y lo dejaba pasar |
| `07487292` | `CHANGELOG.md`: la entrada de R3 ya no anuncia que geocerca y huella no pueden quedar encendidas a la vez | hallazgo de la revisión Opus (punto 7 del acuerdo); la retirada de `NoConviveCon` queda escrita como retirada |
| `beedbceb` | `CercanasDeLaSalaTest`: el turno `DEMO-CARGA-003` se abre con `simulacionDeCarga: true` | conciliación: la guarda de #305 (R3, `07c7ff35`) rechaza asignar un móvil de simulación a un turno; el test de la integración 11 (`4d3c924b`) lo abría sin la bandera |
| `b910b460` | `EtaSinMovilesDeSimulacionTest`: igual para `DEMO-CARGA-001/002` | misma causa (`4b276525` frente a `07c7ff35`) |

Ningún test se borró ni se relajó: las aserciones quedan iguales; los tests de simulación abren el turno por la única
puerta legítima (la de `carga:tiempo-real`). `AsignacionDeMovilDeSimulacionTest` («solo carga:tiempo-real abre turnos con
simulacionDeCarga: true») mira solo `app/` y sigue verde.

## Verificaciones (todas en `verificacion.txt`)

| verificación | resultado |
|---|---|
| Tarea 16 (comando del plan, con `f37ba10f`) | exit 1 por defecto del comando: `rev-list --count --merges f37ba10f^1..f37ba10f` da 2 porque `c3b2658a` también es merge. Comprobación corregida (los únicos commits traídos son `c3b2658a` y `f37ba10f`; `git diff f37ba10f^1 f37ba10f` y `git diff 7541d10d c3b2658a` vacíos): exit 0 |
| Acuerdo (`acuerdo.sh`) | exit 0 |
| Tarea 14 (comando del plan) | exit 0 (los «!» de Pest son avisos de phpdotenv por no haber `.env` en el worktree) |
| Tarea 15 (comando del plan) | exit 255: Pest rechaza el archivo y su carpeta a la vez. Sin duplicar (`tests/Feature/Interruptores` + `CambiadorDeInterruptoresTest` + grep): exit 0. `MEDIDO`: 20/20 vueltas con las dos encendidas y 2 auditorías; 160/160 respuestas OK |
| Tarea 15, detecta la regresión (`--rojo`) | worktree desechable con `NoConviveCon`, `GuardasDeEncendido`, `FilaDeInterruptor`, `CambiadorDeInterruptores` y `FeatureCommand` de R3: la prueba falla (una sola encendida por vuelta, la otra RECHAZADO). Worktree borrado |
| Pint / PHPStan nivel 8 / tsc / Vitest | exit 0 los cuatro |
| composer audit `--locked` / npm audit | exit 0, sin avisos / 0 vulnerabilidades |
| red-team-fuzzer | exit 0, 0 ALTO / 0 MEDIO |
| universal-pattern-detector `--with-semgrep` | exit 0 (solo sugerencias de refactor) |
| Suite Pest por tandas (973 archivos, 9 tandas) | primera corrida: 6 verdes, 3 rojas. 01: `CercanasDeLaSalaTest` (real, `beedbceb`). 02 y 04: contaminadas porque el arquitecto corrió pruebas sueltas a la vez en el mismo worktree (`RefreshDatabase` con migrate:fresh y discos falsos compartidos en `storage/framework/testing`), más `EtaSinMovilesDeSimulacionTest` (real, `b910b460`). Re-corridas en serie con base aparte sobre `b910b460`: 01 exit 0, 02 exit 0 (979 verdes), 04 exit 0 (943 verdes) |
| `DocumentacionAlDiaTest` | verde (Tarea 14 y tandas) |
| Playwright shard 1/2 (bwrap `--unshare-net`, base y Redis propios) | exit 0: 423 verdes, 0 flaky, 0 rojas, 54 saltadas |
| Playwright shard 2/2 | exit 0: 372 verdes, 0 flaky, 0 rojas, 2 saltadas |

Los dos rojos conocidos del arnés (`panel-spa.spec.ts:137` «Echo disconnected» y
`consola-vista-de-demostracion.spec.ts:122`) NO salieron en esta corrida; el arnés los toleraría y los imprimiría como
«ROJO CONOCIDO DEL ARNÉS LOCAL».

## Re-verificación en serie (la que cuenta)

La primera corrida dejó marcas intercaladas en `verificacion.txt` (varios `verificar.sh` a la vez): la compuerta de la
revisión 1 la rechazó por «verificaciones interrumpidas». Esa corrida queda archivada en
`verificacion-v8-intercalada.txt` (con la prueba `--rojo` de la Tarea 15) y se repitió TODO en serie, sin nada más
corriendo en el worktree, sobre `bd96d7ec` (árbol de código = `b910b460`), en un `verificacion.txt` nuevo:

acuerdo 0 · Tarea 16 (comprobación corregida) 0 · Tarea 14 (comando del plan) 0 · Tarea 15 (sin duplicar la ruta) 0 ·
Pint 0 · PHPStan 0 · tsc 0 · Vitest 0 · composer audit 0 · npm audit 0 · suite Pest por tandas 0 (973 archivos, 9 tandas,
0 rojas) · Playwright 1/2 0 (423 verdes, 0 flaky, 0 rojas) · Playwright 2/2 0 (372 verdes, 0 flaky, 0 rojas) ·
red-team-fuzzer 0 · universal-pattern-detector 0.

## Límites

- PHP local 8.4.28 (CI 8.5; sin `gmp` local).
- Observaciones no bloqueantes de la revisión Opus, previas a esta conciliación: reevaluación de guardas redundante
  dentro de la transacción; `feature X apagada` sin fila deja una fila `false`; el cupo en «fuera de comuna» como pista
  de la clave (5 fallos / 15 min).
