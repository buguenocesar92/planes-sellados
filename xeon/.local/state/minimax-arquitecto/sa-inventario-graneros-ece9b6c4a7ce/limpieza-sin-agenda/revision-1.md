Revisé el diff de la Tarea 1 contra el plan sellado y lo apruebo sin cambios.

**Cambios pedidos:**
- **Cabecera:** en `.github/workflows/limpieza-ghcr.yml:4`, «Una vez por semana» pasó a «Al lanzarlo a mano» y el resto de la línea quedó igual.
- **Comentario nuevo:** las tres líneas de «Sin agenda (4-dic-2026)…» están justo después de la última línea de comentario de la cabecera y antes de la línea en blanco que precede a `on:`.
- **Disparadores:** se borraron `schedule:` y su cron. `on:` ahora solo tiene `workflow_dispatch`.
- **Comentario de `SIMULAR`:** se reemplazó por el texto pedido con la misma sangría. La expresión de `SIMULAR` no cambió, como exige «Fuera de alcance».
- **Documentación:** en `docs/OPERACION.md:20` la celda ahora dice «Solo manual (sin agenda desde el 4-dic-2026).».

**Alcance:** el diff solo toca esos dos archivos. No hay cambios en otros workflows, tests ni `.githooks`.

**Commit `a6fc1db`:**
- El mensaje está en español y explica el porqué.
- No tiene `Co-Authored-By` ni ninguna atribución a IA.
- Solo incluye las dos rutas pedidas.

**`verificacion.txt`** (lo escribió MiniMax; lo contrasté con el diff y coincide):
- **Rojo:** salida 1 antes del cambio, que es lo esperado.
- **Verde:** `comprobar.py` y `actionlint` salieron 0, tanto en la tarea 1 como en la verificación final.
- **`red-team-fuzzer`:** salida 0, sin hallazgos en los 2 archivos.
- **`universal-pattern-detector`:** salida 0, pero analizó 0 archivos. Lo más probable es que no tenga reglas para YAML ni Markdown; no es un incumplimiento del plan.

**Seguridad:** el cambio cierra el borrado automático. Como ya no existe el evento programado, la rama `'false'` de `SIMULAR` deja de alcanzarse. Por omisión, una corrida manual queda en `simular=true`. No hay secretos nuevos ni otros vectores.

VEREDICTO: APROBADO
