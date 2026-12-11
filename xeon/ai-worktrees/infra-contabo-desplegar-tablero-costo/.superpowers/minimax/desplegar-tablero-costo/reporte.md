# Reporte de la ronda de corrección (revisión 1 → 2)

Slug `desplegar-tablero-costo`, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo`, rama
`feature/desplegar-tablero-costo`. La revisión 1 (codex, 2026-11-29) pidió CAMBIOS con cuatro hallazgos; esta ronda
los resuelve. Nada de lo que se planificó quedó a medias.

## Qué pedía la revisión y qué se hizo

1. **Al apagar el tablero quedaban sus artefactos** (`roles/islas/tasks/tablero.yml`): ahora se borran el script
   (`/usr/local/sbin/islas-tablero`), la configuración (`/etc/islas/tablero.json`), el bloque de Caddy
   (`/etc/islas/caddy/zz-tablero.caddy`), el directorio de estado (`/var/lib/islas-tablero`) y lo publicado
   (`index.html`, `estado.json`, `tablero.css` y el directorio). Lo publicado se borra solo si el directorio es el
   del borde (`borde_dir/conf/tablero`): con una ruta cualquiera no se toca nada. `/var/lib/hefesto-estado` **no** se
   borra: es de los timers vecinos (vencimientos, restauración, smoke). Test: «desinstalar: al apagar el tablero se
   borran TODOS sus artefactos…».
2. **La validación convertía en vez de validar** (`roles/islas/tasks/tablero-validar.yml`): un `cliente` numérico
   pasaba como «42», un extra sin `concepto` o sin `mensual` pasaba, un `compose` como cadena pasaba. Ahora los tipos
   se comprueban (cadena, mapa o lista), con controles y rangos, y `compose` tiene que ser una lista. Test: «validar:
   un tipo inválido (cliente, costo, extras, compose, cmd, canal o plan) falla» (15 casos negativos).
3. **`plan: null` se aceptaba y se renderizaba en null** (el tablero lo rechazaba después): null quiere decir «sin
   plan declarado» y ahora cae al plan de respaldo y, si tampoco lo hay, al de por omisión (`intermedio`), en la
   plantilla y en la validación por igual. Test: «plan sin declarar: null cae al plan de respaldo o al de por
   omisión, y el tablero acepta esa configuración» (además comprueba que `islas-tablero` acepta ese JSON).
4. **El contrato prometía cuatro etapas y el código emitía dos** (`roles/islas/files/islas-tablero`): ahora la
   falla distingue `json` (construcción del JSON de la isla), `estado` (escritura del estado.json), `html`
   (construcción del index.html) y `publicar` (copia al directorio del borde). El HTML se construye antes de mover
   nada, así que un fallo suyo no deja un estado nuevo junto a un HTML viejo. Test nuevo:
   `tests/islas-tablero-etapas.bats` (5 casos) con el stub `tests/stubs/tablero-jq` (jq que falla solo en un
   programa; por eso el jq del script pasa por `JQ_BIN`, como los demás binarios).

## Evidencia (`verificacion.txt`)

| Tarea | Comando | Estado |
|---|---|---|
| 1 | `bats tests/islas-tablero-etapas.bats && shellcheck roles/islas/files/islas-tablero tests/stubs/tablero-*` | verde |
| 1 | `bats tests/islas-tablero-medir.bats && shellcheck roles/islas/files/islas-tablero tests/stubs/tablero-* roles/alertas/files/alertas.sh` | verde |
| 2 | `bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats && shellcheck roles/islas/files/islas-tablero roles/alertas/files/alertas.sh` | verde |
| 3 | `bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats` | verde |
| 4 | `bats tests/islas-tablero-rol.bats` | verde |
| 4 | `bats tests/islas-tablero-rol.bats tests/islas.bats tests/alertas-envio.bats tests/estructura.bats tests/isla-calify.bats tests/borde.bats tests/isla-desplegar.bats` | verde (ronda anterior) |
| 5 | `bats tests/hefesto-estado.bats && shellcheck scripts/hefesto-estado` | verde |
| final | `make shellcheck`, `yamllint -s . && ansible-lint`, `make secretos`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` | verde |
| 6 | `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` | verde |

Los rojos del TDD están registrados con `--rojo` (el test contra el código anterior): tres de los cinco casos de
etapas fallaban (json, estado y html salían como otra etapa), y en el rol fallaban la desinstalación, los tipos y
el plan nulo.

**Dos corridas interrumpidas:** la suite larga de la tarea 4 se paró dos veces (el host tenía otras sesiones
corriendo `bats tests/` y la suite no cabía en el tiempo). Cada parada dejó un bloque `### VERIFICAR inicio` sin su
`fin`; se borraron **solo esos bloques huérfanos** del `verificacion.txt` (nunca se inventó un `fin`). El resto de
la evidencia, incluidos los bloques verdes de esta ronda, se conservó.

**Un hueco que encontró la propia revisión al sondear el código:** el `default([], true)` de ansible-core reemplaza
cualquier valor *falsy* (un diccionario o una cadena vacíos) por el de omisión, así que `costo.extras = {}` pasaba
la validación como si fuera una lista vacía; y en Jinja un diccionario también es `sequence` (tiene `__len__` y
`__getitem__`), de modo que `extras is sequence` no lo rechazaba. Ahora el valor de omisión solo aplica cuando el
campo está ausente o es null, `extras` tiene que ser una lista y no un mapa, y la plantilla sigue la misma regla.
Commit `bd0fc22`, con cinco casos negativos nuevos (`extras = {}`, `extras = ""`, `smoke = {}`,
`smoke.compose = {}`, `smoke.compose = ""`).

**Y un bug de `scripts/hefesto-estado`** (el mismo sondeo lo destapó): la comprobación de existencia de la isla
aceptaba el slug **o** el cliente en minúsculas, pero el filtro de salida —la tabla y el `--json`— usaba solo el
slug. Pedir una isla por su nombre de cliente salía con 0 y sin imprimir nada, y el `--json` devolvía
`"islas": []`. Ahora los dos filtros buscan igual que la comprobación (commit `d91a413`, con su test).


## Fuera de alcance (no se tocó)

`group_vars/contabo/vars.yml`, el registro DNS del dominio, `roles/respaldos`, `hefesto-tenant-disco`, el esquema
de las islas (`islas/*.yml`, `schemas/*`), `roles/islas/files/isla-desplegar` y el paso 3b de `ISLA_SMOKE_CMD`,
`bin/hefesto` y el enlace `hefesto estado`. Encender el tablero y cargar las tarifas siguen siendo decisión del
dueño (`islas_tablero_activo: false` en `group_vars/contabo/tablero.yml`, tarifas en cero).
