# Respuesta del arquitecto a revision-1 (4-dic)

Ítem 1, el rojo duplicado: no se corrige borrando, porque `verificacion.txt` es de solo anexar por regla y nadie lo
edita ni lo regenera, ni el arquitecto ni el constructor. Las dos entradas son el mismo comando, en el mismo commit
(dfa52556), y las dos tienen `exit=1`. La primera corrida del script la cortó un error mío en su chequeo del resultado
del rojo: `verificar.sh --rojo` sale 0 cuando el rojo falla como se espera, y el script tenía la condición al revés.
Está documentado en `bloqueo-resuelto-script-rojo-invertido.md`. La segunda corrida repitió el rojo y siguió con los
verdes. Que un rojo aparezca dos veces con el mismo resultado no cambia lo que prueba: antes del merge, 8eb0f18b no
era ancestro. Para esta ronda, el plan se cumple con «el rojo con `exit=1`», y las dos entradas lo cumplen.
