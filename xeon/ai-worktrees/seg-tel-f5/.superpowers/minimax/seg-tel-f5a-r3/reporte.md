# Reporte seg-tel-f5a-r3

- Los tests nuevos de la guarda de humo se llaman **g1d** y **g1e** (no g1b/g1c): `g1b` ya existía (proyecto Compose propio).
- Ajuste a `i6` por el refactor de `humo.sh` (`valor_efectivo`: el patrón del bloque `TRANSCRIBIR_LAB`).
- Corrección de revision-1: `i4b` vuelve a probar el comportamiento (extrae `DIR` y `valor_efectivo` con awk, sin `source` del archivo de entorno: por omisión, archivo sin la clave, archivo con la clave, entorno gana); `a5c` extrae `LAB_SUBNET` y `ASTERISK_LAB_IP` de la receta del README, comprueba la pertenencia con máscara en bash antes del `skip` y renderiza Compose con esos mismos valores; `d10h` renderiza Compose (300 por omisión, 120 exportado) y conserva el `grep` como respaldo sin docker. Corregida la afirmación anterior de que los tests no renderizaban Compose.
- Los rojos de las tareas 1-3 se registraron antes de implementar; los tests de las tres tareas estaban escritos a la vez, por eso el verde de 1-3 se registró tras implementar la 2. `a5c` quedó en el commit de la tarea 1.
