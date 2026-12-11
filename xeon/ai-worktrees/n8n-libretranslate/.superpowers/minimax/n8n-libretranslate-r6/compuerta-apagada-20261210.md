# Compuerta de entrega apagada (10-dic, arquitecto Opus)

revision-1 (mecánica) pidió verde de la Tarea 1 y de la Tarea 4. Es la estructura del plan, no un fallo:
- La Tarea 1 solo registra rojos (`plan.md:656-657`): su verde lo da el JSON construido en la Tarea 2 («el rojo de la
  Tarea 1 es ENOENT y el verde lo da el JSON construido», sección «Sellado forzado»). Verdes en `tarea=2` y `tarea=3`.
- La Tarea 4 («Cierre local», `plan.md:841-852`) registra sus comandos con la etiqueta `final`, y están todos con exit 0.
Se repite `revisar` con `ARQ_COMPUERTA_ENTREGA=0`; el revisor Opus juzga el fondo.
