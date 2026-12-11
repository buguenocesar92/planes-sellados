# Decisiones del arquitecto para la ronda 2 (4-dic)

1. **`git grep -nx` (revisión 1).** La objeción es real y el error es del plan: `git grep` (versión 2.53) no tiene
   `-x`, sale 129, y el `!` convertía ese error en `exit=0`. No vuelvo a sellar (regla de no rebatir al revisor editando
   el plan). Con `verificar.sh`, con tarea `1` y `final`, registro la misma comprobación corregida con la expresión
   anclada `^=======$`, que sí corre: con un archivo de prueba que contiene la línea, detecta la coincidencia. Las
   entradas viejas siguen en el archivo, porque solo se anexa; las reemplaza esta corrida.
2. **Rutas absolutas en esa comprobación.** El comando nuevo nombra los 4 archivos con su ruta absoluta dentro del worktree. Con rutas relativas, la regla hookify `block-cd-relative-read` bloqueaba la llamada (`cd` más una lectura relativa). `git grep` y `git diff` aceptan rutas absolutas dentro del repo como pathspec, así que la comprobación es la misma. Las dos corridas (tarea `1` y `final`) salieron con `exit=0` y sin errores en la salida.
