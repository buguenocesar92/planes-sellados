# S0: el constructor corre aislado (bwrap) — informe de construcción

Repo `config-claude`, rama `feature/s0-constructor-aislado`, worktree `/home/cesar/ai-worktrees/config-claude-s0-sandbox`.
Plan: `.superpowers/minimax/s0-constructor-aislado/plan.md`. Evidencia: `verificacion.txt` (marcas `### VERIFICAR` con su
código de salida real). Sin push ni merge: fuera de alcance.

> **Ronda 2 (corrección).** La revisión 1 pidió CAMBIOS: tres hallazgos, los tres resueltos. El detalle está más abajo,
> en «Ronda 2: qué cambió». La tabla de commits de la primera corrida se conserva; la ronda 2 agregó tres commits.
>
> **Ronda 3 (corrección).** La revisión 2 pidió CAMBIOS por un solo motivo: faltaba verificación registrada **después**
> de los commits `0520def`, `459ec42` y `8f2e8a6`. No hubo cambio de código: se repitió toda la batería de
> verificaciones del plan con `verificar.sh` y quedó registrada con su código de salida real. Detalle en
> «Ronda 3: verificación».

## Qué quedó

Cuatro commits locales, uno por tarea del plan:

| Commit | Tarea | Qué aporta |
|---|---|---|
| `8ffc529` | 1 | `scripts/aislar-constructor.sh`: validación de repo y rutas, montajes de bwrap en el orden del plan, `env -i` con lista blanca, control de refs. `tests/aislar-constructor.bats` (13 tests) y `tests/.gitignore` |
| `deb7ecf` | 2 | Docker detrás de bandera (tapado por defecto), `ARQ_CONSTRUCTOR_SIN_RED`, correr sin aislar solo con las dos confirmaciones. 6 tests más |
| `7d19b97` | 3 | `minimax-construye.sh`: el aislamiento solo con `ARQ_CONSTRUCTOR_AISLADO=1`; el `tee` queda fuera del sandbox; el log dice `aislado=si|no`. 2 tests más |
| `f329fd6` | 4 | Sección «Constructor aislado (solo runner de Studio)» del `SKILL.md` y el aviso de red compartida en el log |

### Ronda 2: qué cambió

| Commit | Tarea | Qué aporta |
|---|---|---|
| `0520def` | 1 | `aislar-constructor.sh`: tmpfs para `~/.codex`, `~/.config/anthropic`, `~/.config/deepseek`, `~/.config/github-copilot`, `~/.gemini`; `/dev/null` para `~/.claude.json` y para los archivos de key que el arnés apunta por variable. Tres tests nuevos |
| `459ec42` | 3 | `minimax-construye.sh`: el log dice `docker=si` solo con `ARQ_CONSTRUCTOR_AISLADO=1` **y** `ARQ_CONSTRUCTOR_DOCKER=1`. Un test nuevo |
| `56be9db` | 4 | `SKILL.md`: qué no ve el constructor de los otros proveedores |
| `8f2e8a6` | 1 | El mismo hueco del hallazgo 1 en `~/.npmrc` (el `authToken` del registro npm): `/dev/null` y su centinela en el test |


## Verificación

- `bats skills/minimax-con-arquitecto-claude/tests/` → **354/354**, exit 0 (tarea 3 y final; los 4 tests nuevos).
- `bats --formatter tap .../aislar-constructor.bats | grep -c '# skip' | grep -qx 0` → exit 0: **ningún salto**.
- `shellcheck` de los dos scripts → exit 0.
- `red-team-fuzzer .` → 0 alto, 0 medio.
- `universal-pattern-detector --with-semgrep .` → 0 alto, 0 medio; los 27 bajos son de `skills/logo-design/` (preexistentes, ninguno de mis archivos).
- `comprobar-entrega.sh` (la compuerta que contrasta la evidencia con el plan) → exit 0.

### Pruebas de humo reales (tarea 3)

1. `ejecutar_constructor_aislado` con `claude-switch minimax` de verdad (no un stub), en un repo de prueba fuera de
   `/tmp`: salida 0, `ok.txt` creado, y el modelo corrió `git status`, `node -v` y `php -v` dentro.
2. Repo Laravel con `vendor/` instalado: `vendor/bin/pest --version` (4.7.8), `node -v` (v22.23.4) y `php -v` (8.4.28)
   corren dentro del sandbox, salida 0.

### Ronda 2: verificación

Las tres correcciones de la revisión 1, con su TDD:

| Hallazgo | Test rojo | Fix | Verde |
|---|---|---|---|
| 1. Credenciales de otros proveedores legibles | `bats --filter 'credenciales de otros proveedores\|config efímera\|symlink de'` → **not ok** (tarea 1, `--rojo`) | tmpfs + `/dev/null` en `aislar-constructor.sh` | mismo filtro → **ok** (tarea 1) |
| 2. La config efímera sin test | (ya pasaba: el comportamiento estaba, faltaba la cobertura) | sin cambio de código | filtro con los dos tests de config → **ok** |
| 3. `docker=si` sin efecto | `bats --filter 'docker=si solo con las dos banderas'` → **not ok** (tarea 3, `--rojo`) | `docker_log` exige las dos banderas | mismo filtro → **ok** (tarea 3) |

Cierre de la ronda 2, todo con su código de salida real en `verificacion.txt`:

- `bats skills/minimax-con-arquitecto-claude/tests/` → **354/354**, exit 0 (final; los 4 tests nuevos).
- `bats --formatter tap .../aislar-constructor.bats | grep -c '# skip' | grep -qx 0` → exit 0: **ningún salto**.
- `shellcheck` de los dos scripts → exit 0.
- `red-team-fuzzer .` → 0 alto, 0 medio.
- `universal-pattern-detector --with-semgrep .` → 0 alto, 0 medio; los 27 bajos son de `skills/logo-design/` (preexistentes).
- Las **dos pruebas de humo reales se repitieron** con las máscaras nuevas (tapan `~/.config/anthropic` y `~/.claude.json`):
  `claude-switch minimax` creó `ok.txt` y corrió `git status`, `node -v` y `php -v` dentro (salida 0), y `pest --version` +
  `node -v` + `php -v` corrieron en el repo Laravel (salida 0). El sandbox no rompe al constructor.
- **El camino de `minimax-construye.sh` bajo `set -euo pipefail`** (esa es la shell del script, y `set -e` aborta con un
  comando fallido) se comprobó aparte, con el bwrap real: el comando corrió dentro del sandbox (escribió su archivo en el
  repo), el código de salida 7 del comando se propagó y el script NO se abortó (`rc=7`, salida 0 de la comprobación).
- `comprobar-entrega.sh` → exit 0.

Sobre el `~/.claude.json` que pedía verificar la revisión: **no existe en esta máquina** (`~/.claude.json` no está en el
HOME; el `oauth` de Claude vive en `~/.claude/.credentials.json`, que ya iba tapado). La máscara se implementó igual,
condicional a que el archivo exista, para que las máquinas que sí lo tengan queden cubiertas.

**Un hueco más del mismo tipo, encontrado al revisar:** el `~/.npmrc` de esta máquina tiene el `authToken` del registro
npm y seguía legible dentro del sandbox. Se tapó con `/dev/null` (`8f2e8a6`), con su centinela en el test. Con esto, lo que
queda legible en el HOME y es credencial es solo lo que no es un archivo suelto con token conocido.

### Ronda 3: verificación (el motivo del CAMBIOS de la revisión 2)

La revisión 2 no encontró un fallo de comportamiento: pidió la **evidencia** que faltaba después de los commits
`0520def`, `459ec42` y `8f2e8a6`. No hubo cambio de código en esta ronda: se repitió la batería completa del plan
con `verificar.sh`, y todo quedó registrado en `verificacion.txt` con su código de salida real.

| Comando (el del plan) | Tarea | Resultado |
|---|---|---|
| `bats .../tests/aislar-constructor.bats` | 1 y 2 | `1..25`, los 25 `ok`, exit 0 |
| `ejecutar_constructor_aislado` con `claude-switch minimax` de verdad (humo) | 3 | exit 0, `ok.txt` creado, el modelo corrió `git status`, `node -v` y `php -v` dentro |
| `ejecutar_constructor_aislado` en el repo Laravel (humo): `vendor/bin/pest --version`, `node -v`, `php -v` | 3 | Pest 4.7.8, node v22.23.4, PHP 8.4.28, exit 0 |
| `bats skills/minimax-con-arquitecto-claude/tests/` | final | `1..354`, los 354 `ok`, exit 0 |
| `bats --formatter tap .../aislar-constructor.bats \| grep -c '# skip' \| grep -qx 0` | 4 y final | exit 0: **ningún salto** |
| `shellcheck` de `aislar-constructor.sh` y `minimax-construye.sh` | 4 y final | exit 0, sin avisos |
| `red-team-fuzzer .` | final | 0 alto, 0 medio, exit 0 |
| `universal-pattern-detector --with-semgrep .` | final | 0 alto, 0 medio, exit 0 (los 27 bajos son de `skills/logo-design/`, preexistentes) |
| `npm --version` y `npm config get registry` dentro del sandbox (extra) | final | 10.9.9 y el registro público, exit 0 |

Dos comprobaciones que pedía la revisión 2 de forma expresa, porque las máscaras nuevas cambian lo que el
constructor encuentra al arrancar:

- **`claude-switch minimax` sigue arrancando** con `~/.claude.json` y `~/.npmrc` montados como `/dev/null`: la prueba
  de humo real corrió de punta a punta y creó `ok.txt` (exit 0).
- **`npm` sigue arrancando** con `~/.npmrc` vacío: `npm --version` (10.9.9) y `npm config get registry` responden
  dentro del sandbox. Lo que se pierde es el `authToken` del registro privado, que es justo lo que la máscara busca.

`comprobar-entrega.sh` (la compuerta que contrasta la evidencia con el plan) → **exit 0**: cada `## Tarea N` del plan
tiene su bloque verde, los dos escáneres salieron con 0 y no queda ningún cambio sin commitear.

### «El comportamiento por defecto no cambia» (tarea 3), comprobado byte a byte

Comparé los argumentos que recibe `claude-switch` con la versión actual de `minimax-construye.sh` (sin
`ARQ_CONSTRUCTOR_AISLADO`) y con la versión anterior al cambio (`e7bdf18`), con un `claude-switch` que graba su `argv`:

- sin `MINIMAX_SIN_MCP`: **idénticos** (24 argumentos);
- con `MINIMAX_SIN_MCP=1`: **idénticos** (25 argumentos, `--strict-mcp-config` en el mismo lugar).

Las dos versiones se corrieron con el mismo plan sellado y el mismo repo de prueba; lo único que se normalizó fue la
ruta del arnés (la copia de la versión anterior vivía en otro directorio).

## Decisiones y desviaciones respecto del plan

- **El constructor arranca con `--strict-mcp-config` en el camino aislado**, no solo cuando `MINIMAX_SIN_MCP=1`: es lo
  que pide el punto 6 del plan y es lo más cerrado. El camino sin aislar conserva la condición `MINIMAX_SIN_MCP` tal
  cual (comprobado arriba).
- **Tests: desviaciones con motivo** (documentadas en la cabecera de `aislar-constructor.bats`): el socket de D-Bus se
  crea en un path corto y se enlaza desde el `XDG_RUNTIME_DIR` (el path de un socket unix tiene un tope de 108 bytes y
  el HOME de prueba ya es largo); la sonda de red usa `/proc/net/dev` y no `/sys/class/net` (con la raíz montada
  entrada por entrada el sysfs no es del netns nuevo); el repo de prueba lleva `user.name`/`user.email` en su config
  local (el HOME de prueba no tiene `~/.gitconfig`).
- **Control positivo en cada test**: el plan pide que ningún test pase por lo falso. A los que solo comprueban una
  ausencia se les añadió un marcador que demuestra que el comando corrió dentro (`corrio`, `git-ok`, `proc-ok`, el
  `HOME=` de la lista blanca, el segundo commit del repo).
- **`tests/.gitignore`**: el plan pide que la carpeta `tests/.tmp` (donde vive el HOME de prueba) esté ignorada por git;
  no lo estaba. Es un archivo nuevo, no toca los archivos del arnés que el plan prohíbe.
- **Dos arreglos al código heredado de la corrida anterior**: la comparación de refs ahora usa `awk` con prefijo exacto
  (un nombre de rama con metacaracteres de regex podía dejar fuera una ref que sí cambió) y la config efímera se borra
  también cuando el carril se aborta con el código 90.

## Estado del `verificacion.txt`

La corrida anterior dejó un bloque **truncado** (un `### VERIFICAR inicio` sin su `fin`: el `bats` de la suite completa
se cortó a 144 de 350 tests cuando esa sesión se interrumpió). La compuerta de entrega lo rechaza como «verificación
interrumpida» y no avanza mientras exista. Quité ese fragmento corrupto: el mismo comando ya está registrado dos veces
completo y en verde (tarea 3 y final). No se inventó ningún código de salida.

## Riesgo residual (no resuelto por este plan, queda para S0b)

- **La red sigue compartida.** El sandbox no aísla la red: el constructor puede hablar con `localhost` (Redis sin clave,
  MariaDB, los otros servicios del Xeon) y con los sockets abstractos. `ARQ_CONSTRUCTOR_SIN_RED=1` lo corta para las
  tareas que no instalan dependencias. Cada corrida aislada repite el aviso en el log.
- **El directorio común de git es escribible cuando está fuera del repo** (es lo que exige el punto 3 del plan: sin
  eso no hay commits en un worktree). Lo que sí queda cerrado es lo que el plan apuntaba: `hooks/`, `config` e `info/`
  van en solo lectura, y mover una ref que no sea la rama del carril termina con el código 90.
- **Dentro no funcionan** Docker (sin `ARQ_CONSTRUCTOR_DOCKER=1`), `composer install` con paquetes privados (no hay
  `auth.json` ni `GH_TOKEN`) ni los servicios de localhost por socket Unix (el socket queda en una raíz de solo lectura).
- **El usuario `hefesto-runner`, el netns con proxy de lista blanca y el proxy de inferencia** quedan para S0b/S2, y los
  constructores Claude lanzados con `claude -p` también (necesitan credenciales de Claude).

## Nota de alcance

El plan limita el cambio de `SKILL.md` a «una sección»: la nueva sección lleva su propia tabla de variables, así que la
tabla «Variables de entorno» del `SKILL.md` **no** se tocó y sigue sin listar las variables nuevas. Si el arquitecto
prefiere un solo índice, es un ajuste de una línea por variable.
