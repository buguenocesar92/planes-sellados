**Revisión ronda 1 de `desplegar-comando` (tareas 1-4)**

Lo que está bien:
- Los esquemas, `hefesto-graduacion.py`, `hefesto-islas-lista.py`, `bin/hefesto`, `group_vars/contabo/islas.yml`, `islas/_asignaciones.yml`, `vars_contabo` y el `Makefile` cumplen el contrato del plan.
- Los tests que revisé (`hefesto-islas.bats`, `hefesto-graduacion.bats` y las mutaciones de `hefesto-esquemas.bats`) son los del plan, sin cambios.
- No encontré inyección, secretos en el código ni cambios en `roles/**`.
- `bin/hefesto` limita el subcomando a `^[a-z][a-z-]{1,30}$`, así que no hay forma de escapar del directorio de scripts.

Hay tres cosas que corregir:

1. **`scripts/hefesto-esquema.py:34` y `:114-119`: el validador inventa una segunda ruta para cada error `required`, y no hay test que la pida.**
   - **Qué pide el plan:** la ruta sale de `error.absolute_path` y nada más (Tarea 1, «Contrato CLI»).
   - **Qué hizo:** por cada `required` agrega otra línea con `<objeto>.<clave>`. Eso duplica los errores en la salida de texto y en `--json`, y deja `--json` distinto del contrato que va a usar el plan b.
   - **Por qué la justificación no se sostiene:** `reporte.md` (desviación 1) dice que un test espera `del(.mvp_origen.version)` → `$.mvp_origen.version`. Es falso:
     - `tests/hefesto-esquemas.bats:273` espera `del(.mvp_origen.version)|$.mvp_origen`, la ruta del objeto.
     - El test «caso aprobado» del plan (`plan.md:1691`) busca el patrón `*'$.mvp_origen'*`, que ya coincide con la ruta del objeto.
   - **Corrección:** borrar `FALTANTE` (`:34`) y el bloque `if error.validator == "required": …` (`:114-119`). `errores_de` queda en una sola línea `salida.append((ruta(partes), texto))` por error. Volver a registrar `verificar.sh desplegar-comando 1 'bats tests/hefesto-esquemas.bats'` y `… 2 'bats tests/hefesto-esquemas.bats tests/hefesto-graduacion.bats'`, y corregir la desviación 1 del informe.

2. **`verificacion.txt:832-834`: el registro de la suite completa se editó a mano y quedó sin salida.**
   - **Qué pasó:** MiniMax corrió la suite en paralelo con otras verificaciones. Después movió a mano la línea `inicio` (`reporte.md`, desviación 5). La salida `COMPUERTA_SUITE_OK 11 rojos conocidos` quedó en la línea 832, fuera del bloque, y el bloque 833-834 registra `exit=0` sin ninguna salida.
   - **Por qué importa:** con eso no se puede comprobar que la corrida terminó en verde con todos los archivos. Además, editar el archivo de evidencia anula su valor.
   - **Corrección:** no tocar `verificacion.txt` a mano. Volver a correr, en serie y sin otra verificación en paralelo, `bash $S/verificar.sh desplegar-comando 4 'bash .superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt tests/*.bats'`, en segundo plano y con timeout amplio. Tiene que quedar un bloque bien emparejado con `COMPUERTA_SUITE_OK …` dentro y `exit=0`.

3. **`.superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt:3-11` y `reporte.md:17-39`: se agregaron 9 rojos «de la base» sin ninguna salida que lo pruebe.**
   - **Qué pide el plan:** agregar un ID solo «con la evidencia de la base en el informe» (Tarea 4). El informe trae una explicación por ID, pero ninguna salida de bats corrida en `a318168`, y en `verificacion.txt` no hay ningún registro hecho en el checkout de la base.
   - **Inconsistencia en el informe:** `reporte.md:14` dice que la compuerta de los 27 da «11 rojos conocidos». La evidencia (`verificacion.txt:588` y `:836`) dice `2 rojos conocidos`.
   - **Corrección:**
     - Recrear `git worktree add --detach /home/cesar/ai-worktrees/_base-desplegar-comando a318168`.
     - Desde ese worktree, correr la compuerta con las rutas absolutas del `compuerta-suite.sh` y del `rojos-base.txt` del worktree de la rama, sobre `tests/coolify.bats tests/despachador.bats tests/hermes-estado.bats tests/hermes-gh.bats tests/islas-hermes.bats tests/tenants-host.bats tests/vpn-acceso-kernel.bats`.
     - Pegar en `reporte.md` la salida literal: tiene que dar `COMPUERTA_SUITE_OK 9 rojos conocidos`, que prueba que los 9 fallan igual en la base, y las líneas `not ok` de cada ID.
     - `git worktree remove` al terminar.
     - Corregir `reporte.md:14` a «2 rojos conocidos».

VEREDICTO: CAMBIOS
