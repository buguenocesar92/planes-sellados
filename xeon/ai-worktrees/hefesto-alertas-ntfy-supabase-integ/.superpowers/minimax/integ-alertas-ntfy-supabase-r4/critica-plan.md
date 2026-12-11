## Crítica al plan `integ-alertas-ntfy-supabase-r4`, ronda 5

Encontré cuatro objeciones. La más grave es la 1: la verificación de la Tarea 1 sale con `exit=0` aunque la suite de `n8n` falle.

1. **El chequeo de `n8n` en la Tarea 1 no cuenta para el código de salida** (plan:100). El comando hace `test $rc -eq 0 && printf … | grep -qE "^# pass [1-9]"; grep -qF "node --test …" … && grep -qF …`. Por el `;`, el resultado de `node --test` y de `# pass N` se descarta, y el código de salida queda en manos de los tres `grep` sobre `ci.yml`. Si `n8n` falla, la verificación igual registra `exit=0`.
   **Corrección:** `… printf "%s\n" "$out"; { test $rc -eq 0 && printf "%s\n" "$out" | grep -qE "^# pass [1-9]"; } || exit 1; grep -qF … && grep -qF … && grep -qF …`.

2. **El ensayo de la Tarea 3 corre sobre un código que la Tarea 4 cambia después, y no se repite.** `restore.py:168-169` llama a `restore_files.py` en cuanto existe `files.tar.gz`, y el ensayo pasa justo por ahí: `tests/ensayo-restauracion.sh:187-207` hace el respaldo con `files.tar.gz` y restaura con `restore.py`. Ningún test de `tests/restore.bats` prueba el camino feliz de `restore_files.py` contra un volumen real: el único test nuevo usa un `docker` falso. Por eso, si la Tarea 4 rompe la restauración de adjuntos válidos (una errata en la condición, por ejemplo), solo el ensayo lo detectaría. Y ese ensayo ya se habría corrido antes del cambio.
   **Corrección:** hacer la Tarea 4 antes que la Tarea 3, renumerándolas. Así la evidencia del ensayo (`restored_files=1 (files)`, `ENSAYO OK`) queda sobre el HEAD final, que es lo que se revisará en la PR. Si no se reordena, hay que repetir los tres comandos de la Tarea 3 después de la Tarea 4. El `awk` del comprobador ya toma solo el último bloque.

3. **`## Docker permitido` no cubre los `bats` de la Tarea 4** (plan:43-48). Solo autoriza el ensayo (Tarea 3), `docker compose config` y los `bats` de la Tarea 2. Pero el rojo, el verde y la suite completa de la Tarea 4 corren `tests/restore.bats`, y su `setup` levanta `ntfy_pg_origen_$$` y `ntfy_pg_destino_$$` con `docker run` (`tests/helper.bash:35`, `tests/restore.bats:14-15`). Según la regla del 2026-12-01, el constructor no puede usar Docker si el plan no lo permite, así que se bloqueará o la hará fuera de la regla.
   **Corrección:** en plan:43-44, cambiar «para `bats` sobre `tests/` en la Tarea 2» por «para `bats` sobre `tests/` en las Tareas 2 y 4 (rojo, verde y suite completa), siempre bajo `carga-segura`».

4. **El rojo de la Tarea 4 puede pasar por un fallo de entorno** (plan:174). `--rojo` solo pide que `bats` salga ≠ 0. Si el `setup` falla (no consigue puerto en `arrancar_pg`, `esperar_pg` agota el tiempo o `backup.py --directo` falla en `restore.bats:22-24`), el rojo queda registrado sin haber probado nada. La Tarea 2 ya se protege de esto, pero esta no.
   **Corrección:** correr el rojo con salida TAP en un temporal y exigir que el fallo esté en la aserción del mensaje:
   ```
   bash $V integ-alertas-ntfy-supabase-r4 4 --rojo 'o=$(mktemp); env -u … HEFESTO_RESPALDO_AUDIT=…/audit-t4.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bats --tap --filter "restore_files.py rechaza files.tar.gz sin hash" tests/restore.bats > "$o" 2>&1; cat "$o"; grep -q "^not ok .*restore_files.py rechaza" "$o" && grep -qF "sin sha256 en el manifiesto\"* ]]'"'"' failed" "$o" && ! grep -q "in setup" "$o"; r=$?; rm -f "$o"; test $r -ne 0'
   ```
   La última línea invierte el resultado para que `--rojo` lo registre como rojo. Otra opción, si se prefiere no invertirlo: registrar el rojo sin `--rojo` y que el comando salga 0 solo cuando el fallo esté en esa aserción, igual que el primer comando de la Tarea 2. El reporte del constructor debe copiar la línea `# (in test file … line N)`.

CRITICA: OBJECIONES
