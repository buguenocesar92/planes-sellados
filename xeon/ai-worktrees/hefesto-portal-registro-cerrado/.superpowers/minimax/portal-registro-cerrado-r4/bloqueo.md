# Bloqueo r4, Tarea 1, primera verificación

verificar.sh registró `exit=1` (`### VERIFICAR fin tarea=1 rojo=0 exit=1`) aunque Pest salió bien:
"Tests: 6 passed (20 assertions)", los 6 tests del archivo en verde.

Causa: el comando del plan hace `grep -qE "Tests:[^0-9]*6 passed"` sobre la salida, que lleva códigos ANSI de color:
`Tests:^[[39m    ^[[32;1m6 passed`. `[^0-9]*` no puede cruzar los dígitos de `^[[39m` y `^[[32;1m`, así que el grep nunca casa.
Es un defecto del comando del plan (no del código). Afecta igual a las otras verificaciones con `grep "Tests:..."`
(AltaTest filtro y AltaTest completo).

No se corrigió nada ni se editó verificacion.txt. Se detiene aquí; el arquitecto debe re-sellar con `--no-ansi`
o con un grep tolerante a ANSI (p. ej. quitar `\x1b\[[0-9;]*m` antes del grep).
