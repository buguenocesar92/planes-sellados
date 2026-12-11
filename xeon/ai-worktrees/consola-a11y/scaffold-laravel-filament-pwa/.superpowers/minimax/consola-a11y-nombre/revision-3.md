**Revisión — ronda 3 — `consola-a11y-nombre`**

El código y la evidencia de verificación cumplen el plan; queda un solo criterio de la tarea 2 sin cumplir: `vendor/` sigue existiendo en el worktree.

Los dos ítems de la revisión 2 quedaron corregidos:
- **Ítem 1 (verificación final en rojo):** el último bloque `tarea=final … pest tests/Generador` termina en `exit=0` (`verificacion.txt:831-1444`), con 482 avisos y ningún `failed`. Las tres pruebas que fallaban ahora pasan (`:927`, `:1065`, `:1421`), y 479 + 3 = 482 cuadra con la corrida anterior. El texto del comando es idéntico al de la ronda 2.
- **Ítem 2 (marca huérfana):** la línea duplicada ya no está (`verificacion.txt:106` es el único `inicio` y cierra en `:794`). El respaldo `verificacion.antes-de-limpiar.txt:106-107` conserva la duplicada.

También conforme:
- **Tarea 2, herramientas:** hay un bloque `tarea=2` con `exit=0` (`verificacion.txt:827-830`).
- **Archivos auxiliares:** `entorno.sh` y `notas.md` tienen el contenido exacto del plan, y `bloqueo.md` no existe.
- **Commit y alcance:** sigue habiendo un solo commit (`342b91b`), en español y sin atribución a IA, con los tres archivos del plan. El diff coincide con los blobs `ab501ad` y `97df6bf`, y la prueba Pest es la del plan.
- **Seguridad:** sin hallazgos; es un texto de atributo y pruebas que leen archivos locales.

No pude comprobar el `compuerta=0` del paso 7: el plan lo corre a mano, sin registro en `verificacion.txt`, y el hook me bloqueó listar la carpeta para ver `cambiados.txt` y `sin-commit.txt`. Nada de lo que sí leí lo contradice.

## Cambios requeridos

1. `vendor/` (raíz del worktree; existe `vendor/autoload.php`) — el paso 9 del plan no dejó el resultado esperado. El criterio de aceptación de la tarea 2 exige que no exista `vendor`. No toca ningún archivo versionado ni pide commit nuevo.

   Corrección esperada, el comando del paso 9 desde la raíz del repo:
   `test -d vendor && test ! -L vendor && rm -rf vendor; rm -rf "$HOME/.cache/consola-a11y/tmp"; git status --porcelain`
   - Salida esperada: nada.
   - Si `vendor` resultara ser un enlace simbólico, quitarlo con `rm vendor` (sin `-r`), para no tocar el `vendor/` de `arcop-buscador`.
   - No volver a correr ninguna verificación ni editar `verificacion.txt`.

VEREDICTO: CAMBIOS
