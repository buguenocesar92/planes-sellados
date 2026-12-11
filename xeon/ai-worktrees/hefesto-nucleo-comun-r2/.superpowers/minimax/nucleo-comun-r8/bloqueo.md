# bloqueo nucleo-comun-r8 (script)

falló: bash $S/verificar.sh nucleo-comun-r8 1 'test "$(sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8/verificacion.txt | grep -aE "^ *! " | grep -avc "file_get_contents(.*/\.env): Failed to open stream")" = 0' (rc=1); salida en verificacion.txt
