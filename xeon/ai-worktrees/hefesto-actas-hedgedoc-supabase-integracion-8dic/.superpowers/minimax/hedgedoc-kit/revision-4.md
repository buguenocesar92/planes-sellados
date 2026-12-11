## Revisión ronda 4: hedgedoc-kit

En esta ronda no hay commits nuevos: el log sigue en `1553a24` y el working tree está limpio. El plan solo pedía anexar evidencia (3.R y 4.X), así que reviso eso.

**Estado de los ítems de la revisión 3:**

| # | Estado |
|---|---|
| 1 Rojo de la Tarea 3 | **Corregido en el fondo.** `verificacion.txt:815-823` da `1..2` con los dos tests en `not ok` y `exit=1`. Las líneas del fallo coinciden con los `.bats` de HEAD: `tests/backup_restore.bats:341` es el `grep` de `deploy/compose.yaml` en el log del stub, y `tests/plantilla_entorno.bats:58` es el `COMPOSE_PROJECT_NAME` de la raíz. Los dos fallos son los que daría el código de `5f06f0b`: el stub todavía no registraba argumentos y la plantilla no declaraba la variable. Se apartó de la receta del plan porque el comando entra a un directorio preparado fuera del comando (`/home/cesar/ai-worktrees/tmp-hedgedoc-rojo-t3`) en vez de usar `git archive 5f06f0b` dentro de él. Aun así sigue la forma que propuso la revisión 3 y el resultado es coherente, así que no lo bloqueo. |
| 2 Verificaciones extra de la Tarea 4 | **Parcial.** El shellcheck sí quedó: `verificacion.txt:824-825` muestra el comando exacto del plan con `exit=0`. Como shellcheck no imprime nada cuando no hay avisos, la falta de salida es aceptable. El render del overlay **no** se puede comprobar (ítem 1). |

**Seguridad:** no hay cambios de código en esta ronda. Sigue valiendo lo de la revisión 3: no hay inyección, SSRF, IDOR ni secretos, y los escáneres no dan hallazgos altos ni medios (`verificacion.txt:779,785`).

**CAMBIOS:**

1. `.superpowers/minimax/hedgedoc-kit/verificacion.txt:826-828`: el render del overlay quedó registrado como `bash /home/cesar/ai-worktrees/render-overlay-hedgedoc.sh`.
   - **Qué está mal:**
     - El script está fuera del repo, no está versionado y no deja ninguna salida. No hay forma de saber qué renderizó, ni con qué plantilla, ni si incluyó `tests/ensayo.compose.yaml`.
     - Tampoco aparece `render overlay: OK`.
     - Falla la comprobación del propio plan (`plan.md:405-408`): `grep -c 'tests/ensayo.compose.yaml config --quiet' verificacion.txt` da 0.
   - **Corrección:** desde la raíz del worktree, correr el comando literal del paso 4 de 4.X (`plan.md:398-400`): `bash "$S/verificar.sh" hedgedoc-kit 4 'set -euo pipefail; TMP_ENV="$(mktemp)"; … docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml -f tests/ensayo.compose.yaml config --quiet && echo "render overlay: OK"'`. El bloque tiene que incluir `render overlay: OK` y terminar en `### VERIFICAR fin tarea=4 rojo=0 exit=0`. Si falla, se reporta la salida y no se toca `tests/ensayo.compose.yaml` ni `.env.example`.

2. `.superpowers/minimax/hedgedoc-kit/verificacion.txt` (después de la línea 828): falta la verificación final de la ronda (`plan.md:436-441`).
   - **Corrección:** después del ítem 1, correr `bash "$S/verificar.sh" hedgedoc-kit final 'bats tests/'`. Se espera `1..36`, todos en `ok`, con `exit=0`.
   - Luego comprobar que `git status --porcelain` no devuelve nada, o solo `.superpowers/…`.

VEREDICTO: CAMBIOS
