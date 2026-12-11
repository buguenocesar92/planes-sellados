# Reporte del constructor — seg-pest-serie-r2

## Desvío del plan: la tarea `mutacion` de verificar.sh

El plan pide `verificar.sh seg-pest-serie-r2 mutacion --rojo '…'`. verificar.sh solo acepta
como tarea un número o `final` (`verificar.sh:103`); salió 64 («tarea inválida: 'mutacion'») sin
registrar nada, y el trap restauró ci.yml (`git diff --quiet HEAD` = 0).

Usé el equivalente `verificar.sh seg-pest-serie-r2 1 --rojo '<mismo comando del plan>'`, con el
mismo bloque (copia, trap y sed `-le 2` → `-le 3`). Resultado: 2 fallos (la línea literal de la
condición y la fila «GitHub con 3 núcleos», que espera `pest-modo=paralelo nproc=3 procesos=2` y
recibe `pest-modo=serie nproc=3`). El wrapper salió 0 y ci.yml quedó sin rastro.

Nota: ese bloque `--rojo` de la tarea 1 tiene el mismo comando que el rojo TDD (solo
PestEnSerieSegunElRunnerTest.php). El verde de la tarea 1 es otro comando, porque suma CiEnParaleloTest.php.

## Corrección de la revisión 1 (mutación)

La discrepancia herramienta/plan sigue: `verificar.sh:103` solo admite `^[0-9]+$` o `final`, así
que la tarea `mutacion` del plan no se puede registrar (sale 64 sin escribir nada). No toqué la
skill ni el plan (prohibido para el constructor); queda para el arquitecto decidir si `verificar.sh`
debe aceptar `mutacion`.

Corrí de nuevo el bloque del plan tal cual (cwd = worktree, `ci.yml` limpio, `mktemp` + `trap`
+ `sed -le 2 → -le 3`), cambiando solo la tarea `mutacion` por `1` y anteponiendo al comando una
etiqueta y una prueba de que la mutación estaba aplicada al correr:
`: prueba-de-mutacion le-2-a-le-3; grep -n -- "-le 3" .github/workflows/ci.yml && <comando del plan>`.

Bloque nuevo en `verificacion.txt` (tarea=1 rojo=1 exit=1), con la línea 418 mutada visible y
2 fallos: la línea literal de la condición (`toContain … -le 2`) y la fila «GitHub con 3 núcleos»
(espera `pest-modo=paralelo nproc=3 procesos=2`, recibe `pest-modo=serie nproc=3`). Wrapper: 0.

Inmediatamente después registré `verificar.sh seg-pest-serie-r2 final 'git diff --quiet HEAD --
.github/workflows/ci.yml'` → exit 0: el `trap` restauró `ci.yml` sin rastro.
