## 1. ic02-rotar-vpn (plan + anexo, Tarea 4: reversión automática)

1. **Alta: `make verificar` en verde no prueba la PSK nueva, y desarmar con eso puede dejarte sin acceso al servidor.** La PSK solo entra al handshake. `wg syncconf` y `wg set … preshared-key` cambian la clave sin cortar la sesión ya negociada, que sigue viva unos 120 a 180 s. `tests/servidor/verificar-wireguard.sh:9-23` solo mira peers, servicio, puerto y permisos. Con PSK distintas a cada lado, verificar pasa por la sesión vieja, el temporizador se desarma, y en el siguiente rekey el túnel muere con `fw_ssh_publico: false`.
   **Corrección:** el desarme lo hace un script en el servidor, `wg-confirmar`. Se niega a desarmar si `wg show wg0 latest-handshakes` para la clave del peer no es posterior al instante en que se armó. `make rotar-psk` lo llama en bucle, con `ping 10.77.0.1` para generar tráfico, hasta unos 200 s. La ventana del temporizador sube a 10 min o más.

2. **Alta: `systemctl stop wg-revertir.timer` devuelve 0 aunque el temporizador ya haya corrido.** Eso es una confirmación falsa: el servidor ya volvió a la PSK vieja y la interfaz local se queda con la nueva, sin túnel.
   **Corrección:** copiar el patrón de `roles/firewall/files/firewall-confirmar:14-56`, con las salidas CONFIRMADO, YA REVERTIDO y REVIRTIENDO y una marca `ultimo.armado`. Cualquier resultado que no sea CONFIRMADO, incluido el rc 4 (UNREACHABLE) de Ansible, restaura la PSK previa en la interfaz local.

3. **Alta: la copia de seguridad va en el lugar equivocado.** El anexo pide copiar `wg0.conf` "antes del `wg syncconf`", pero el syncconf es el handler y la plantilla ya sobrescribe el archivo en `roles/wireguard/tasks/main.yml:29-38`. Copiado ahí, `wg0.conf.anterior` sería la configuración nueva.
   **Corrección:** copiar y armar ANTES de la tarea "Escribir wg0.conf". Si ya hay un temporizador activo, conservar la copia previa y solo rearmar, como `firewall-armar-reversion:54-58`. Si no, un segundo `rotar-psk` dentro de la ventana deja la reversión sin efecto.

4. **Alta: la restauración "por el script" no se puede hacer con la receta actual.** `Makefile:151-156` encadena líneas sueltas y make se detiene en la que falla, así que nada corre después de un `verificar` rojo. Además, poner `|| …` en la misma línea que `$(MAKE)` hace que `make -n` ejecute los scripts de verdad (`Makefile:29-31`).
   **Corrección:** orquestar todo en un subcomando `wg-peer-rotar-psk.sh rotar`, con `trap` que restaure lo local si algo falla, y dejar el target como una sola llamada. Ajustar el test de orden con `make -n` del propio carril y probar el flujo ejecutándolo con stubs de `ansible-playbook` y `ansible`.

5. **Media: restaurar con `git checkout` falla en los tests y no es fiable en producción.** El repo de los tests no es git (`tests/ayudante.bash:23-43` copia con `cp`). Además, HEAD puede no tener la PSK que hoy usa la interfaz.
   **Corrección:** `generar` guarda el `.psk.sops.yaml` cifrado previo en `$XDG_RUNTIME_DIR` (0600) y la restauración lo devuelve con `mv`.

6. **Media: los tests del anexo pueden pasar sin la implementación.** "Verificación en rojo ⇒ cero desarmes y `.psk.sops.yaml` igual" también pasa si el flujo cae antes por un stub roto.
   **Corrección:** en el escenario rojo, comprobar con `llamada_exacta` que hubo generar, apply y aplicar-local, y que verificar se llamó y falló. Agregar dos casos: confirmar devuelve YA REVERTIDO, y confirmar devuelve rc 4. En ambos debe registrarse la restauración local.

7. **Media: `aplicar-local` no comprueba que la clave del servidor sea un peer de la interfaz** (`scripts/wg-peer-rotar-psk.sh:61-71`). `wg set <if> peer X` crea un peer nuevo sin aviso y `wg-quick save` lo deja persistido. La rotación local no se aplica.
   **Corrección:** exigir que `sudo wg show <if> peers` contenga `pub_servidor` antes de `wg set`, con test.

8. **Media: 5 min es poco.** Entran el apply (sin ControlMaster, `ansible.cfg:15`), las 7 llamadas de verificar con become y la espera del handshake.
   **Corrección:** armar con una ventana larga durante el apply y rearmar corta al final del rol, como el firewall con `--rearmar`.

9. **Baja: varios detalles de la Tarea 4.**
   - Borrar `wg0.conf.anterior` al confirmar: guarda la PSK posiblemente expuesta y la clave privada del servidor.
   - Agregar los archivos nuevos del rol a `SCRIPTS_SH` (`Makefile:71-84`), que es una lista explícita; si no, shellcheck no los revisa.
   - Leer la variable del rol con `| bool`, porque `-e` la entrega como texto.
   - Hacer que `rotar-psk` falle si `VIA` no es `vpn`.

10. **Baja: el runbook del README dice algo falso.** Plan, línea 681: "Falla el make apply: el servidor sigue con la PSK anterior" no es cierto si la falla ocurre después del handler.
    **Corrección:** reescribir con el temporizador (esperar la reversión, nunca abrir SSH público) y conservar las cadenas que exige `tests/rotar-psk-runbook.bats`.

