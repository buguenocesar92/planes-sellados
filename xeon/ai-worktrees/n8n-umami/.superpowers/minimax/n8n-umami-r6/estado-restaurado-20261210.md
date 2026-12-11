# Estado del sello restaurado (10-dic, arquitecto)

Entre el sello (~16:45, base 67211b9de916b4829556f15f28444871ae854278) y el `revisar` (16:55), algo ajeno a este
carril borró `~/.local/state/minimax-arquitecto/n8n-umami-*/n8n-umami-r6/{plan.md,base.txt}`, y además otros
directorios de estado (el de calify cobros-conciliacion-r4 desapareció entero tras su revisión). El causante no está
identificado. `revisar` salía con «no hay plan sellado».

Para restaurarlo se re-selló el mismo `plan.md`, sin ningún cambio, con `ARQ_CRITICA_PLAN=0`; el sello forzado ya
estaba justificado en el plan. Después se repuso en `base.txt` la base original, `67211b9`, que es la que había
registrado el primer sello. `verificacion.txt` y `verificacion.espejo` no se tocaron (el espejo coincide byte a byte
con la copia previa).
