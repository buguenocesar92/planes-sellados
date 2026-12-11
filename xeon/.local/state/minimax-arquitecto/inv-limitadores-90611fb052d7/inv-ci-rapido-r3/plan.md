# inv-ci-rapido-r3: fallback seguro en los scripts de filtro del CI

## Diagnóstico
La rama `feature/ci-rapido-develop` lleva `inv-ci-rapido-r2` y el PR #18, con los 7 checks en verde. Base de este plan: `96dbf3b`.
Ninguno de los dos scripts de filtro tiene un fallback ante un error inesperado:
- `tools/ci/cambios-por-ruta.sh:3`: solo `set -uo pipefail`, sin `trap`. Si aborta antes del `printf` final (variable sin
  definir, comando que no existe, señal), el paso `id: filtro` falla. Entonces el job `cambios` queda en `failure` y
  «CI listo» sale rojo, cuando debería correr todo.
- `tools/ci/tests-impactados.sh:3`: tampoco tiene `trap`. Hay salidas parciales (`:11`, `:22`) y el resultado se escribe
  por partes (`:52-53`). Un error a mitad de camino puede dejar `$SALIDA` vacío o truncado, y entonces Pest correría una
  lista incompleta.
Decisión del coordinador (CEREBRO, 4-dic): cualquier error en esos scripts debe terminar en «correr todo», con exit 0,
nunca en rojo ni en «saltar». `tools/ci/ci-listo.sh` es el veredicto y sigue fallando cerrado: no se toca.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es un `trap` de bash y una bandera; no hay estructura que modelar.

## Reglas del constructor
- Solo se modifican `tools/ci/cambios-por-ruta.sh`, `tools/ci/tests-impactados.sh` y `tests/Unit/FiltrosPorRutaDelCiTest.php`.
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci`, la suite completa, Playwright,
  push y `claude-arquitecto.sh`. Nunca editar `verificacion.txt` ni el plan. Nunca leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks activos y sin
  atribución a una IA.
- Ningún caso existente del test se relaja ni se borra.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: trap de fallo abierto con exit 0
En los dos scripts, justo después de `set -uo pipefail`:
- Variable `DECIDIDO=0`.
- `trap '<fallback>' EXIT`. Si `DECIDIDO` no vale `1`, el fallback hace dos cosas:
  - escribe el valor de «correr todo»: `e2e=true` en `${GITHUB_OUTPUT:-/dev/stdout}` para `cambios-por-ruta.sh`, y
    `TODO` (sobrescribiendo con `>`) en `$SALIDA` para `tests-impactados.sh`;
  - emite `::warning::<script> falló; se corre todo`.
  En los dos casos termina con `exit 0`. Si `DECIDIDO=1`, el fallback no escribe nada y también sale con 0.
- `DECIDIDO=1` se fija en una sola línea, inmediatamente después de la escritura final y completa de la decisión.
  En `tests-impactados.sh`, la lista se arma completa en una variable o en un temporal y se escribe a `$SALIDA` de una
  vez. Las salidas anticipadas actuales (`exit 0` tras escribir `TODO`) fijan `DECIDIDO=1` después de escribir.
- Gancho de prueba: si `CI_FILTRO_FORZAR_ERROR=1`, el script, después de instalar el trap y antes de decidir, ejecuta
  `: "${__CI_FILTRO_VARIABLE_INEXISTENTE}"`, que aborta por `set -u`. Va en una sola línea, con un comentario que diga
  que es solo para tests. Sin esa variable de entorno, el comportamiento no cambia.

Casos nuevos en `tests/Unit/FiltrosPorRutaDelCiTest.php`, con el mismo git falso y el mismo `Process` que los existentes:
- `cambios-por-ruta.sh`:
  - PR a develop + `tests/Unit/X.php` (que hoy da `e2e=false`) + `CI_FILTRO_FORZAR_ERROR=1`: exit 0, `GITHUB_OUTPUT` con
    exactamente una línea `e2e=true` y la salida contiene `::warning::`.
  - El mismo caso sin `CI_FILTRO_FORZAR_ERROR`: sigue dando `e2e=false`, exit 0 y ningún `falló`.
- `tests-impactados.sh`:
  - Solo `tests/Unit/FiltrosPorRutaDelCiTest.php` (que hoy da la lista) + `CI_FILTRO_FORZAR_ERROR=1`: exit 0, `$SALIDA`
    idéntico a `TODO\n` y la salida contiene `::warning::`.
  - El mismo caso sin el gancho: la lista de siempre.
- Estructura, para los dos scripts:
  - el texto calza `/^trap '[^']*' EXIT$/m`;
  - aparece exactamente una línea `DECIDIDO=0`;
  - hay al menos una línea `DECIDIDO=1`;
  - `CI_FILTRO_FORZAR_ERROR` aparece exactamente una vez;
  - `tools/ci/ci-listo.sh` NO contiene `trap` (el veredicto falla cerrado).
- En todos los casos nuevos, ninguna ruta de `FAKE_CAMBIOS` aparece en stdout ni en stderr.

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; shellcheck tools/ci/cambios-por-ruta.sh tools/ci/tests-impactados.sh tools/ci/ci-listo.sh; T=$(grep -rlE "workflows/" tests --include=*.php | grep -vE "HigieneDeDespliegueTest|WorkflowDeConsolaTest|WorkflowDeDespliegueTest" | LC_ALL=C sort -u); ./vendor/bin/pest tests/Unit/FiltrosPorRutaDelCiTest.php $T --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php; bash ~/.local/share/arquitecto-carriles/lint-workflows.sh'`

## Verificación final
- `bash $S/verificar.sh inv-ci-rapido-r3 final 'red-team-fuzzer .'` y `bash $S/verificar.sh inv-ci-rapido-r3 final 'universal-pattern-detector .'`.
  Sin semgrep, porque el modo semgrep excluye `tests/` y `*.sh` y daría «0 archivos analizados».
- El arquitecto empuja a `feature/ci-rapido-develop` y registra con `verificar.sh … final`
  `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 18 --watch --interval 120 -R Graneros-Municipalidad/inventario-graneros`.

## Fuera de alcance
- `ci-listo.sh` (falla cerrado a propósito), `ci.yml` y el resto del plan r2.
- La validación del formato del SHA base: el valor lo pone GitHub y llega entre comillas a git.
- Fusionar el #18: sigue en borrador hasta que inventario esté en producción. Después, el PR de prueba que toque solo
  `tests/Unit/`.

## Crítica
CEREBRO decidió el 4-dic sobre la revisión del r2 (`../inv-ci-rapido-r2/revision-3.md`, ronda 3, CAMBIOS): las tres
objeciones repetidas quedan descartadas con fundamento.
1. El plan y el reporte en el diff son el patrón del flujo.
2. El detector sin semgrep cubrió los 162 archivos.
3. No quitar los comentarios en línea endurece el candado.
Pidió este rN corto, construido por Codex. Con `ARQ_CRITICA_PLAN=0`: agy sigue sin sesión y el cambio es acotado y
lo dictó el coordinador; la revisión de Codex hace de crítica.

PLAN_LISTO
