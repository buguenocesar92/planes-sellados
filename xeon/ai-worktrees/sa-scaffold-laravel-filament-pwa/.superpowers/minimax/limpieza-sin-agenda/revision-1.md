Revisé el diff contra el plan sellado. **Está aprobado.**

**Criterios de aceptación:** se cumplen los cuatro cambios pedidos en `.github/workflows/limpieza-ghcr.yml`.
1. **Línea 4:** el final «Una vez por semana» ahora dice «Al lanzarlo a mano», y el resto de la línea quedó igual.
2. **Líneas 23-25:** las tres líneas de comentario se insertaron tal cual, justo antes de la línea en blanco que precede a `on:`.
3. **Agenda:** se borraron `schedule:` y `cron: '17 5 * * 0'`, así que `on:` lleva solo `workflow_dispatch`. Lo comprobé en el archivo real: el campo `simular` sigue en `default: true` (líneas 30-33).
4. **Comentario de `SIMULAR`:** se reemplazó con la misma sangría. La expresión `SIMULAR`, `KEEP`, `PAQUETES` y el guion no se tocaron.

**Alcance:** el diff toca un solo archivo. El commit `401dbe3` dice lo mismo (1 archivo, 5 líneas agregadas y 4 borradas). No toca tests, otros workflows, `.githooks` ni `vendor`. El mensaje está en español, explica el porqué y no trae `Co-Authored-By`. `archivos.txt` es el listado completo del árbol, no la lista de archivos cambiados, así que no indica nada fuera de alcance.

**Verificación (`verificacion.txt`, contrastada con el diff):**
- **Rojo:** salió con 1 antes del cambio, como se esperaba.
- **Verde:** `comprobar.py` y `actionlint` salieron con 0, tanto en la tarea 1 como en la final.
- **`red-team-fuzzer`:** salió con 0 y 0 hallazgos sobre 1 archivo.
- **`universal-pattern-detector --with-semgrep`:** salió con 0 y 0 hallazgos. Informa «0 archivos analizados», algo coherente si no cubre YAML; no es un hallazgo.

Los resultados coinciden con lo que exige el plan.

**Seguridad:** el cambio quita el disparador que borraba imágenes con `simular=false` sin que nadie lo lanzara. No agrega secretos ni superficie nueva.

VEREDICTO: APROBADO
