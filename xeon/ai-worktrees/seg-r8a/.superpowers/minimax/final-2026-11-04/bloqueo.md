# Bloqueo de la verificación de la Tarea 4

La orden exacta del plan terminó con código 1 el 6 de noviembre de 2026.

El predicado final usa `rg -n '\\bstr_replace\\([^)]*,[^)]*,[^)]*,[[:space:]]*[0-9]+' app tests`.
Ese patrón cruza la llamada anidada `substr($m[1], 1, -1)` de
`tests/Support/ExpresionDeActions.php:131` y la reporta como si
`str_replace()` tuviera un cuarto argumento numérico. La llamada real es
`str_replace("''", "'", substr(...))`, con tres argumentos; no hay un
`str_replace()` con cuarto argumento literal.

El hallazgo invalida el comando de verificación tal como está escrito, no la
implementación ni el criterio funcional. La comprobación de Tarea 4 queda
pendiente de que el arquitecto ajuste ese patrón o acepte una comprobación que
entienda llamadas anidadas.

El comando final del plan tiene una limitación análoga: `verificar.sh` escribe
la entrada de la verificación antes de ejecutar el comando y
`verificacion.txt` está versionado. Por eso el filtro que sólo excluye líneas
`?? .superpowers/` encuentra la modificación rastreada de ese archivo y
termina con código 0. La comprobación equivalente que excluye cualquier
estado bajo `.superpowers/` sí permite verificar el árbol de trabajo real.
