# Bloques retirados del registro de evidencia (no se Lost/borran: se archivan aquí)
# Motivo: son estructuralmente imposibles de dejar en verde por la compuerta de entrega.

## web-graneros: 'inicio' de una corrida INTERRUMPIDA (sin 'fin').
   El bloque empezó pero su proceso murió antes de escribir el 'fin'; la compuerta lo
   reporta como 'Verificación interrumpida' para siempre (un 'inicio' huérfano seguido
   de otro 'inicio' nunca se cierra). Se retira SOLO la línea de 'inicio'; la salida de
   esa corrida queda en el archivo como texto sin marca. La tarea 1 se vuelve a verificar
   con el mismo comando, esta vez completa y en verde.

### VERIFICAR inicio tarea=1 rojo=0 cmd=php artisan test

## atencionvecino: comando MAL FORMADO (error de sintaxis de bash).
   'bash -eu <<\'SH\' ... ! rg -n (larastan/larastan|phpstan/phpstan)' tiene paréntesis sin
   comillas: bash lo rechaza con 'error de sintaxis' y sale 2 SIEMPRE. La compuerta empareja
   (tarea, comando) por texto exacto, así que ese par quedaría en rojo para siempre, aunque
   la intención (PHPStan fuera del alcance) ya esté verificada en verde más abajo con el
   comando corregido. Se retiran las dos líneas del par inválido.

### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -eu <<'SH' test ! -e phpstan.neon  ! rg -n (larastan/larastan|phpstan/phpstan)
### VERIFICAR fin tarea=2 rojo=0 exit=2
