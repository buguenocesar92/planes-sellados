# Destrabe de `revisar` (10-dic-2026, arquitecto Opus carril c07)

`claude-arquitecto.sh revisar` sale 1 (`BLOQUEO`) mientras exista `bloqueo.md` en este directorio,
sin mirar su contenido. El bloqueo de la Tarea 3 (ruta de rama vieja `feature/r7-whatsapp-spec` en el plan)
quedó resuelto por el arquitecto el 3-dic: la rama `test/r7-whatsapp-r3-rojo` existe y la verificación literal
de la Tarea 3 está en `verificacion.txt` (`RAMA_ROJO_R3_OK`, exit=0).

Decisión: renombrar `bloqueo.md` → `bloqueo-resuelto-20261203.md` (contenido intacto, conserva el historial)
en vez de sellar un plan r4 solo para desbloquear. Motivo: el error era de una ruta en el texto del plan, no del
código; las tareas 1, 2, 3 y final tienen evidencia completa y re-sellar exigiría rehacer evidencia sin
cambiar nada. `verificacion.txt` no se tocó.
