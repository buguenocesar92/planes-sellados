# Compuerta de entrega apagada (10-dic, arquitecto Opus)

revision-1 pidió CAMBIOS solo por la compuerta mecánica: «Tarea 1 sin verificación en verde» y «Tarea 4 sin verificación en verde».
Es forma del plan, no falta del constructor:
- El plan sellado da a la Tarea 1 solo el rojo (`plan.md:534`); su verde es el de la Tarea 2 (`plan.md:615`), registrado con exit 0.
- La Tarea 4 («Cierre local») usa la etiqueta `final` (`plan.md:660-664`); los 5 comandos están en `verificacion.txt` con exit 0.
Se repite `revisar` con ARQ_COMPUERTA_ENTREGA=0 para que Opus juzgue el fondo.
