# Reporte: contexto-presupuesto

Repo `~/.config-claude`, rama `feature/contexto-presupuesto`, base `f74ca1e`.
Plan: `.superpowers/minimax/contexto-presupuesto/plan.md` (r2 + correcciones r3, r4 y r5).

## Qué quedó

Seis piezas aditivas en `skills/minimax-con-arquitecto-claude`, sin cambiar ningún valor por
defecto (cadena, modelos, tops). Con `ARQ_SEMAFORO=0` el comportamiento es el de siempre.

| Pieza | Dónde | Qué hace |
|---|---|---|
| `.claudeignore` del repo | `scripts/contexto/claudeignore.sh` | Anexa (nunca reescribe) un bloque con 21 rutas fijas. Simlink o repo inválido → 4 sin escribir. |
| Brief corto | `scripts/contexto/brief.sh`, `plantillas/ACTIVE_BRIEF.md`, `scripts/contexto/prompt-brief.sh` | Brief de ≤35 líneas, sellado a `$STATE/brief.md`, que viaja al constructor como dato delimitado. |
| Mapa de símbolos | `scripts/contexto/simbolos.sh` | `ruta:línea: firma` de PHP/TS/JS/Rust/TypeSpec, ordenado y recortado a 299 líneas. |
| Semáforo de presupuesto | `scripts/contexto/semaforo.sh`, `semaforo-lib.sh`, `semaforo.py` | Cuenta lo gastado de Claude hoy por unidades ponderadas y filtra opus (amarillo) o Claude entero (rojo) en tiempo de ejecución. |
| Recorte de la verificación | `scripts/contexto/recortar.sh` | Recorta cada bloque de `verificacion.txt` a 38 líneas para el revisor; el original no se toca. |
| Identidad de git por carpeta | `scripts/contexto/identidad-git.sh` | Diagnóstico o aplicación (solo con `--ok-cesar`) de `includeIf.gitdir:~/Dev/muni/.path`. |

## Corrección de esta corrida

La implementación ya venía de una corrida previa; esta corrida cerró los **cuatro pendientes reales
de r5** (los que r6 lista como obligatorios: no se habían aplicado en `72e59ed`).

| Punto | Qué estaba mal | Qué se hizo |
|---|---|---|
| r5.1 | `proveedores.sh` y `criticos.sh` cargaban la librería con `[[ -f ]]` y un `source` sin `\|\| true`: si fallaba al cargarse (o no era legible), el script moría en un llamador con `set -e` | carga condicional (`-r`) y tolerante al fallo (`\|\| true`) |
| r5.2 | las ramas `claude)` y `claude-api)` sobrescribían la lista de modelos sin mirar el código de salida del filtro: un filtro fallido dejaba la lista vacía | la lista se sobrescribe solo si `semaforo_filtrar_modelos` sale con 0 |
| r5.3 | `se10` probaba solo la ausencia de la librería, y sin `set -euo pipefail` | `se10b` (librería que sale con 1 al cargarse), `se10c` (librería ilegible, con `skip` si corre como root) y `se10d` (el filtro falla) |
| r5.4 | (a) `_ahora_estable` evaluaba `00:00–00:09` y su comentario hablaba de `23:50–23:59`; (b) `_semaforo_unidades` usaba `; rc=$?`; (c) `ig6` no cubría `--nombre` | (a) código y comentario dicen lo mismo: las dos ventanas pegadas a la medianoche, con el mediodía local; (b) `\|\| rc=$?`; (c) `ig6` cubre `--nombre=--edit` y `--nombre "--edit"` |

- Test primero: `se10b`, `se10c`, `se10d`, `se14` y `se15` en rojo (`exit=1` en `verificacion.txt`),
  después el arreglo (verde). `ig6` es cobertura: el código ya rechazaba el nombre.
- Commits: `4ca77c3` (semáforo), `bf16ce1` (identidad), `dab160c` (`SKILL.md`).

Un detalle que salió al escribir los tests: `run` de bats apaga el `errexit`, así que un subshell
con `set -e` dentro de una función llamada desde `run` NO aborta. Para que `se10b`/`se10c` midieran
lo que dicen, la cadena corre en un proceso aparte (`bash -c`), donde el `errexit` sí manda.

## Verificaciones

Todo registrado con su código de salida real en `verificacion.txt`.

| Verificación | Resultado |
|---|---|
| `ARQ_SEMAFORO=0 bats tests/` (invariante I6) | exit 0 (541 tests) |
| `bats tests/` | exit 0 (541 tests) |
| `shellcheck -x scripts/contexto/*.sh` | exit 0 |
| `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO |
| `ii4`: `git diff --name-only --diff-filter=M f74ca1e` | exit 0 — solo los 7 archivos del plan |

## Fuera de alcance (no se hizo)

- La aplicación real de T6: la corre César con su nombre y su correo municipal.
- El merge a `main`: la compuerta es la revisión de otra casa.
- Nada del instalador hefesto-hive, ni cadena por defecto, ni integración con ChatGPT.
