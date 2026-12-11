**Revisión de la ronda 1 de rg-m6-detectores-seguridad: hacen falta cambios**

Las tareas 1 a 8 cumplen el plan. El código del diff coincide con lo especificado (`_entorno_git`, `_con_config_git`, `_legible`, `NO_ANALIZADOS` y `ErrorUso` en el secundario, el AST de Python, los mapas de reglas, `.min.js` y `.go`/`.rs`, y los textos de Factory/Adapter). Solo se tocaron los archivos permitidos y hay 8 commits con los mensajes del plan.

Las cifras de `verificacion.txt` coinciden con las esperadas: 202, 211, 218, 224, 227 y 229 tests OK (skipped=1). Los rojos salieron por las razones previstas, las mutaciones A, B y C fallan como deben y el diff quedó vacío. La prueba S1 sobre el worktree termina en "OK: sin marcador".

Una observación sin cambio pedido: `test_principal_archivo` ya pasaba antes del arreglo. MiniMax lo anotó, y el fallo es del diseño del plan, no de la implementación.

Quedan dos problemas:

1. **`verificacion.txt:1205-1219` (tarea 9.2): faltan explicaciones que el plan exige.** El comparador da `DISCREPANCIAS` en 0, pero los totales de los dos detectores no cuadran y nada lo explica:
   - `ordenia`: el principal da 34 items y el secundario 0, en 0.1 s.
   - `seguridad-graneros`: 694 frente a 651.
   - `web-graneros`: 145 frente a 144.

   Que el secundario devuelva 0 items en `ordenia` puede esconder una caída nueva, por ejemplo el `ErrorUso` con exit 2 de `_archivos_git` (`pattern-detector.py:406-411` del diff). El plan dice "Si un repo da error en algún detector… anótalo y no lo ocultes" y "Cada residual: copiar la línea del item y explicar la causa".

   **Corrección esperada:** correr `python3 ./pattern-detector.py --json /home/cesar/Dev/ordenia; echo exit=$?` con `tee -a` y anotar el exit code. Para los tres repos, anotar qué tipos o archivos explican la diferencia (por ejemplo `HARDCODED_COUPLING`, o `IGNORAR_DIRS` frente a `EXCLUIR_RUTAS`, que el plan da como residual aceptado). Si resulta ser una caída, es un defecto y hay que corregirlo.

2. **`universal-pattern-detector:1082` (S1): falta neutralizar los submódulos en el modo diff.** `git diff <base>` sobre el árbol de trabajo revisa si cada submódulo está modificado lanzando `git status` dentro de él. Ese proceso lee el `.git/modules/<x>/config` del submódulo, y `_entorno_git` solo enumera los filtros `filter.*.clean/process` del repo raíz. Un zip hostil con un submódulo que declare un filtro `clean` en su propio config lo ejecutaría. Eso va contra el criterio "ningún marcador en ningún modo".

   No lo reproduje, porque no puedo ejecutar comandos; lo deduzco del funcionamiento de git. MiniMax lo dejó apuntado como residual (`verificacion.txt:324`), pero el plan no lo lista en "Fuera de alcance".

   **Corrección esperada:**
   - Cambiar la llamada a `_git(repo, "diff", "--no-ext-diff", "--no-textconv", "--ignore-submodules=all", "-z", "--name-only", ...)`, dejando el resto de argumentos igual.
   - Añadir un test en `tests/test_detectores_seguridad.py`:
     - Repo con un gitlink y `.git/modules/sub/config` que declare un `filter.malo.clean` con marcador, más `.git/modules/sub/info/attributes` con `*.py filter=malo` y un `.py` modificado dentro del submódulo.
     - Un control positivo con `git diff HEAD` sin protección, que debe dejar el marcador.
     - Los modos `--base HEAD` y diff por defecto del principal, que no deben dejarlo.
   - Si el control positivo no deja el marcador con git 2.43, anotarlo y usar `skipTest`, pero mantener el flag.

VEREDICTO: CAMBIOS
