# Compuerta apagada (10-dic, arquitecto Opus)

El comando de autores de la Tarea 4 del plan tiene un error de comillas: dentro de la sustitución `$(…)` del `bash -c`,
las `\"` llegan como comillas literales al patrón de `grep -vxF`, que nunca coincide; sale 1 con cualquier autor.
El arquitecto corrió la misma comprobación sin ese error (`verificar.sh final`, bloque siguiente en verificacion.txt):
exit 0, único autor `buguenocesar92@gmail.com`. Por eso la revisión se repite con `ARQ_COMPUERTA_ENTREGA=0`.

Revisión 1 (compuertas): además de lo anterior, «Tarea 1 sin verde» y «Tarea 4 sin verde» son de forma del plan: la
Tarea 1 solo prevé `--rojo` (plan:731; el verde de ese mismo test es el de la Tarea 2, exit 0) y la Tarea 4 se registra
como `final` (seis bloques, todos exit 0 salvo el comando de autores erróneo, corregido en el bloque siguiente).
