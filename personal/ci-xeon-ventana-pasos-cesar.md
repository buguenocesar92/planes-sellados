> **OBSOLETO (2-dic 02:30):** César apagó el CI/CD del Xeon. No correr la ventana ni los scripts de sudo.

# Ventana del CI: imagen nueva y 8 o 9 slots

La ventana es apenas el release 3 de seguridad quede desplegado; te avisan.
Antes de tu paso, la sesión de ci-xeon:
1. espera a que no quede ninguna VM corriendo;
2. detiene los dos despachadores;
3. deja el código nuevo en el checkout vivo.

Cuando te diga «listo para sudo», corres tú:

1. `sudo bash ~/Dev/reports/personal/ci-xeon-ventana-sudo-20261201.sh comprobar`
   - Sale bien si termina con **LISTO para aplicar**.
   - Si dice **NO LISTO**, no cambió nada: pásale el mensaje a la sesión.
2. `sudo bash ~/Dev/reports/personal/ci-xeon-ventana-sudo-20261201.sh aplicar 8` (o `aplicar 9`)
   - Con 8 slots: VMs con tope de 60G y tu sesión con 56G/60G; suman 120 de 121 GB. Es lo recomendado para partir.
   - Con 9 slots: VMs con tope de 64G y tu sesión con 56G/64G; suman 128 GB, y el pico simultáneo lo cubre el swap.
   - Tarda varios minutos, porque rehace la imagen de las VMs.
   - Sale bien si termina con **OK VENTANA**. Antes de esa línea muestra lo que quedó configurado:
     - `CI_SLOTS=8` (o 9)
     - `CI_RAM_GB=6`
     - los topes de memoria del caso elegido
     - la caché montada desde `/srv/rapido`
3. Le avisas a la sesión, y ella arranca los despachadores y confirma por Telegram.

**Para volver atrás:** `sudo bash ~/Dev/reports/personal/ci-xeon-ventana-sudo-20261201.sh revertir`
- Deja la imagen, las unidades, la caché y la configuración como estaban antes de la ventana.
- Termina con **OK REVERTIDO**.

**Durante la semana siguiente:** si la presión de memoria del Xeon pasa de 5 % sostenido, la sesión baja un slot. Eso no necesita sudo.
