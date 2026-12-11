# Bloqueo (constructor r2)

verificacion.txt quedó con un bloque sin cierre:

    ### VERIFICAR inicio tarea=1 rojo=1 cmd=~/bin/carga-segura candados-pest -- env XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/NingunResourceSinAutorizacionTest.php

Causa: ese verificar.sh esperó cupo de carga-segura más de 10 min (otras sesiones en cola) y el harness lo mató al
cumplirse el límite de tiempo. No lo toqué (regla del anexo: inicio sin fin => bloqueo.md y parar).

Estado: fixtures de la Tarea 1 y el test de aceptación escritos en el árbol de trabajo, SIN commit; src/ sin tocar.
Ya hay un slug candados-h01-h03-r3 con su propio verificar.sh en curso.
