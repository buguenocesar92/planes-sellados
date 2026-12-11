# bloqueo nucleo-comun-r8b (script)

falló: bash $S/verificar.sh nucleo-comun-r8b 1 'sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8b/verificacion.txt | grep -a "Tests:" > /tmp/nc8b-tests.txt; test "$(wc -l < /tmp/nc8b-tests.txt)" = 4 && sed -n 1p /tmp/nc8b-tests.txt | grep -qE "Tests: +2 failed, 1 warning" && sed -n 4p /tmp/nc8b-tests.txt | grep -qE "\([1-9][0-9]* assertions?\)"' (rc=1); salida en verificacion.txt
