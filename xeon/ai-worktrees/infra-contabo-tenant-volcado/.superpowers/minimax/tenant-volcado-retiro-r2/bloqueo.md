# Bloqueo parcial: tarea 6 (tests/tenants-host.bats)
El comando literal de verde de la tarea 6 sale 1 (ver verificacion.txt, tarea=6 rojo=0 exit=1). Fallan 3 pruebas del archivo:
- #10 «sudoers … visudo lo acepta»: `unknown setting: 'log_input'` (visudo-rs del Xeon; preexistente, del host, no de la rama).
- #41 «verificador: las acciones esperadas …» (tests/tenants-host.bats:574): espera la lista de defaults sin los tres verbos
  de retiro; la tarea 6 los agrega a `tenants_host_acciones_externas`, así que no puede pasar.
- #60 «acciones.conf: datos clave=valor …» (:820): espera el acciones.conf sin `RETIRO_MIN_HORAS` (lo exige la tarea 6) ni `RETIRO_EXIGIR`
  (commit 0311d2f, corrección H1).
El plan dice que el único cambio permitido a un test existente son las líneas :765-772, así que #41 y #60 no se editaron.
El CI completo del PR dará rojo en ellas hasta que el arquitecto autorice actualizarlas.
Evidencia alternativa (verde): tarea 6 con `--filter '^(acciones|retiro|retiro-r2|retiro-age):'` + yamllint (exit 0, registrada).
