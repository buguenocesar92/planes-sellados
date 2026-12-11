Los dos ítems de la ronda 1 quedaron corregidos.

1. **Totales que no cuadraban:** `verificacion.txt:3098-3105` ahora explica cada diferencia.
   - **`ordenia` (34 contra 0):** no es una caída. El repo no es git (`rev-parse` falla) y solo contiene `.next/`. El principal analiza 6 archivos de `.next/build/chunks`, que dan 19 LONG_METHOD, 11 SWITCH_ABUSE, 3 LARGE_CLASS y 1 LONG_PARAM_LIST, es decir 34. El secundario excluye `.next` por `IGNORAR_DIRS`. Se registró el exit code del secundario (`exit=0`, líneas 1445-1448).
   - **`seguridad-graneros` (694 contra 651):** los 43 ítems "solo principal" están bajo `database/`: 1 + 10 + 26 + 6 = 43. Es la diferencia entre `IGNORAR_DIRS` y `EXCLUIR_RUTAS`, que el plan acepta como residual.
   - **`web-graneros` (145 contra 144):** es 1 LARGE_CLASS bajo `database/`, por la misma causa.

2. **Submódulos en el modo diff:** `universal-pattern-detector:1082-1084` añade `--ignore-submodules=all` a `git diff`, con el resto de argumentos igual. El test nuevo `TestGitNoEjecutaFiltrosDeSubmodulos` sigue lo pedido:
   - Usa un gitlink con un `filter.malo.clean` en `.git/modules/sub/config` y un `.py` modificado dentro del submódulo.
   - Incluye un control positivo con `git diff HEAD` sin protección, que sí deja el marcador.
   - Prueba el modo `--base HEAD` y el diff por defecto del principal, más el secundario.
   - El rojo fue el esperado: los dos tests del principal fallaron (`verificacion.txt:1394-1419`). Con el cambio pasan los 4, y la suite completa da 233 tests OK (skipped=1) (`verificacion.txt:1421-1437`).

No hay cambios fuera de alcance: el diff incremental solo toca el archivo de tests y el detector principal. No vi problemas de seguridad nuevos. No ejecuté nada: lo anterior sale del diff y de `verificacion.txt`.

VEREDICTO: APROBADO
