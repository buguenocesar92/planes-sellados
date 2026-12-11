Revisé el plan contra `criticos.sh`, la batería bats y `SKILL.md`. El diagnóstico es correcto: el `flock -w` está en `criticos.sh:478-485`, la espera por defecto es de 900 s y el actual gc6 (`critico-gemini-copia.bats:129-139`) toma el candado en el mismo proceso de bats, así que actúa como ancestro. Las rutas existen y el subshell que lanza agy cierra solo `fd_candado` (`criticos.sh:572-577`). Tengo estas objeciones:

1. **El mecanismo admite una implementación que no arregla un caso real.** El criterio 1 permite «PID de `/proc/locks` que sea ancestro **o** equivalente con fdinfo». Con el patrón `exec 8>>lock; flock 8; bash claude-arquitecto.sh …`, el candado lo toma el `flock` hijo, que termina enseguida. `/proc/locks` puede mostrar ese PID muerto en vez del bash ancestro que tiene el descriptor. Si el constructor elige la vía de `/proc/locks`, ese caso se sigue autobloqueando 15 min y ningún test lo detecta.
   **Corrección:** exigir solo la vía fdinfo. Para `$BASHPID` y cada ancestro, recorrer `/proc/<pid>/fd/*` y quedarse con los descriptores cuyo destino tenga el mismo dispositivo e inodo que el candado (`stat -L -c '%d:%i'`). Cuenta como tomado solo si `/proc/<pid>/fdinfo/<fd>` tiene una línea `lock:` con `FLOCK` y `WRITE`. Agregar este test:
   ```bash
   @test "gr4: envoltorio bash con exec+flock sobre un descriptor: no espera y critica" {
     L="$XDG_RUNTIME_DIR/critica-gemini.lock"
     inicio=$(date +%s)
     GEMINI_CANDADO_ESPERA_S=30 run bash -c 'exec 8>>"$1"; flock 8; bash "$2" criticar demo' _ "$L" "$ARQ"
     fin=$(date +%s)
     [ "$status" -eq 0 ] || { echo "$output"; return 1; }
     [ $((fin - inicio)) -lt 10 ]
     [ ! -e "$HOME/mockout/fd.heredado" ]
     log | grep -q 'criticar gemini ok'
   }
   ```

2. **Si se usa `/proc/locks`, comparar solo el inodo da falsos positivos.** `/proc/locks` muestra `MAJ:MIN:INODO`. Los inodos de tmpfs en `/run/user` son números bajos y pueden coincidir con un archivo de otro sistema de archivos bloqueado por un ancestro (systemd --user, tmux, el CLI). Un falso positivo salta el `flock` y deja correr dos Gemini a la vez, que es justo lo que el candado debe impedir.
   **Corrección:** si quedara alguna comparación contra `/proc/locks`, exigir dispositivo más inodo (`stat -L -c '%Hd:%Ld:%i'` convertido al formato hexadecimal `%02x:%02x:%lu`). Con la vía fdinfo de la objeción 1 basta con `stat -L -c '%d:%i'` del descriptor contra el del candado.

3. **Falta un test contra el falso positivo más probable.** La implementación ingenua es «un ancestro tiene el archivo abierto **y** el inodo aparece bloqueado por cualquiera». gr3 no la detecta, porque ahí nadie tiene el candado. Esa implementación aprobaría gr1–gr3 y dejaría pasar críticas en paralelo.
   **Corrección:** agregar este test:
   ```bash
   @test "gr5: ancestro con el archivo abierto sin candado y un tercero no ancestro con el candado: espera y sale ocupado" {
     L="$XDG_RUNTIME_DIR/critica-gemini.lock"
     bash -c 'exec 8>>"$1"; flock 8; : > "$2"; exec sleep 60' _ "$L" "$T/titular.listo" 3>&- &
     titular=$!
     for _ in $(seq 50); do [ -e "$T/titular.listo" ] && break; sleep 0.1; done
     exec 9>>"$L"
     GEMINI_CANDADO_ESPERA_S=1 run bash "$ARQ" criticar demo
     exec 9>&-
     kill "$titular" 2>/dev/null || true; wait "$titular" 2>/dev/null || true
     [ "$status" -eq 6 ]
     [[ "$output" != *"ya lo tiene un proceso padre"* ]]
     log | grep -q 'criticar gemini ocupado'
   }
   ```

4. **En el gc6 nuevo, el proceso de fondo hereda el fd 3 de bats.** `bash -c '…; exec sleep 60' … &` no cierra el fd 3. Si una aserción falla antes del `kill`, bats puede quedarse colgado hasta 60 s esperando ese descriptor (gc4 ya usa `3>&-`, en `critico-gemini-copia.bats:102`). Además, si `titular.listo` no aparece, el bucle termina sin fallar y el test sigue con premisas falsas.
   **Corrección:** lanzar el titular con `3>&-` y agregar `[ -e "$T/titular.listo" ]` después del bucle de espera, en gc6 y en gr5.

5. **El criterio 3 compara rutas en texto.** «Todo descriptor cuyo destino sea la ruta del candado» invita a hacer `readlink` y compararlo con `"$runtime/critica-gemini.lock"`. Esa ruta no está canonizada: `XDG_RUNTIME_DIR` puede tener enlaces, `//` o `/` final, y entonces no se cierra el descriptor heredado y llega a agy. Tampoco dice cómo cerrar un descriptor numérico en bash.
   **Corrección:** comparar por dispositivo e inodo (`stat -L -c '%d:%i' /proc/$BASHPID/fd/$n` igual al del candado) y cerrar con `exec {n}>&-` o `eval "exec $n>&-"` solo si `$n` cumple `^[0-9]+$`. Agregar `[ ! -e "$HOME/mockout/fd.heredado" ]` a gr3, donde el bats ancestro deja abierto el fd 9 sin candado y ese descriptor no debe llegar a agy.

6. **El criterio 2 no dice qué pasa con un candado compartido.** Si un ancestro tiene `flock -s` (READ), otros procesos también pueden tenerlo, así que saltarse el candado no garantiza exclusividad.
   **Corrección:** cuenta como titular solo un candado `FLOCK … WRITE`. Con READ de un ancestro se sigue el camino normal (espera y luego `ocupado`) y se documenta así.

7. **Tarea 2 es ambigua en la tabla.** «Agregar `; no aplica si un proceso padre ya tiene el candado`» en la fila de `SKILL.md:275` no dice dónde. Si queda después del `|` final, rompe la tabla Markdown.
   **Corrección:** insertarlo dentro de la tercera celda, justo después de «pasa al siguiente crítico» y antes de ` |`, y agregar a la verificación de Tarea 2 un `grep -qF 'siguiente crítico; no aplica si un proceso padre ya tiene el candado |'`.

8. **El paso rojo solo exige `≠ 0` y no muestra qué falló.** Basta con que cualquier test falle por otra causa para que el rojo pase.
   **Corrección:** cambiar el comando rojo por `bats -f 'gr1|gr2|gr4' skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` (≠ 0) y, aparte, en verde antes del código, `bats -f 'gc6|gr3|gr5' …` (= 0). Así se demuestra que el gc6 nuevo, gr3 y gr5 ya describen el comportamiento actual y que solo fallan los casos de ancestro.

CRITICA: OBJECIONES
