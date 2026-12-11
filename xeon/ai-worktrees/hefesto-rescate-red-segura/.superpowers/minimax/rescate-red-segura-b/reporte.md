# Reporte rescate-red-segura-b (ronda de corrección 1)

## Desviación anotada (revisión ítem 2)
`packages/hefesto-rescate/tests/Pest.php`: el helper `rescate()` del carril 1 pasó de crear la fila a `firstOrCreate`.
El plan solo autorizaba agregar el autoload en ese archivo, así que esto excede el alcance. Se hizo porque los tests del
plan llaman a `rrsbRescate()` varias veces con el mismo id dentro de un test, y la suite completa sigue en verde.
Efecto a vigilar (aviso al carril 1): repetir un id con atributos distintos devuelve la fila vieja sin fallar.

## Ítem 3
Comentario de `PuertaDeRedSegura::jsonDeExito` corregido: «se ignoran los parámetros del content-type».
