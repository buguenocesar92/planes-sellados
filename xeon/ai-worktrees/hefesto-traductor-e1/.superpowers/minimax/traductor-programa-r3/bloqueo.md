# Bloqueo: bloque VERIFICAR sin fin en verificacion.txt

Línea afectada (no tocada):
4:### VERIFICAR inicio tarea=1 rojo=1 cmd=~/bin/carga-segura tr-prog-1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Expresiones

Causa: la primera corrida del rojo de la tarea 1 esperó cupo en carga-segura (otras sesiones con cola) y el
comando en segundo plano fue detenido por tiempo (600 s) antes de que verificar.sh escribiera el fin. Quedó un
`inicio` sin su `fin`. No lo toqué ni lo retiré (verificacion.txt es solo de anexar).

Estado: relancé UNA vez el mismo comando rojo (proceso verificar.sh vivo, tiempo largo) y lo dejo terminar para
no crear otro huérfano; el script restaura generador/Traductor/Expresiones con git checkout HEAD al final.
Me detengo aquí: no continúo con las tareas 1-6 hasta que el arquitecto decida cómo cerrar el bloque
(r4 con evidencia limpia, o aceptar el par posicional). Nada commiteado en esta invocación.
