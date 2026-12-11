Revisé el diff contra el plan sellado y lo cambiado coincide byte a byte con lo pedido.

**Cambios en `.github/workflows/limpieza-ghcr.yml` (lo único que se tocó, en el commit `edbb8da`):**
- **Línea 4:** «Una vez por semana» pasó a «Al lanzarlo a mano». El resto de la línea no cambió.
- **Líneas 21-23:** se agregaron las tres líneas de comentario textuales del plan, justo antes de la línea en blanco que precede a `on:`.
- **Disparador:** se borraron `schedule:` y `cron: '17 5 * * 0'`. Ahora `on:` solo tiene `workflow_dispatch`, con `simular` en `true` por omisión.
- **Comentario de `SIMULAR`:** se reemplazó con la misma sangría.
- **Lo que no se tocó:** la expresión `SIMULAR`, `KEEP`, `PAQUETES` y el guion quedaron intactos, como pide el plan.

**Verificaciones (según `verificacion.txt`):**
- **Rojo:** `comprobar.py` salió con 1 antes del cambio. Es coherente: el árbol estaba en la base.
- **Verde de la tarea 1 y verificación final:** `comprobar.py` más `actionlint` salieron con 0.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` salieron con 0, sin hallazgos.

**Commit:** el mensaje está en español, explica el porqué y no trae `Co-Authored-By`. No hay push.

**Seguridad:** el cambio reduce riesgo, porque el workflow ya no puede borrar imágenes solo por la agenda. No agrega secretos, entradas nuevas ni superficie de inyección. Tampoco hay cambios fuera de alcance.

VEREDICTO: APROBADO
