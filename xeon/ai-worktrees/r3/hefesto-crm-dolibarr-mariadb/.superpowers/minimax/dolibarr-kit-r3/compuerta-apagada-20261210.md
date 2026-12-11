# Compuerta de entrega apagada — dolibarr-kit-r3 (10-dic, arquitecto Opus)

Motivo: error de nombrado del plan, no de la entrega. La compuerta pide «Tarea 6 sin verificación en verde», pero el plan
titula «Tarea 6 — Tarea final» y todos sus comandos se registran con `verificar.sh dolibarr-kit-r3 final '…'`
(plan.md, sección Tarea 6). En `verificacion.txt` hay 10 entradas `tarea=final rojo=0 exit=0`, una por comando de la
Tarea 6, en el orden del plan. Las Tareas 1-5 tienen rojo (exit=1) y verde (exit=0) registrados.

Se repite `revisar` con `ARQ_COMPUERTA_ENTREGA=0`; la revisión de fondo la hace Opus sobre el diff.
