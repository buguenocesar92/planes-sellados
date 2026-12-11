# Bloqueo (6-dic, constructor)

Paso 2 (rojo de la Tarea 1) no arranca: `carga-segura portal-portal-registro-cerrado-pest` lleva mas de 1 h 30 min
en espera por carga del host, sin llegar a ejecutar el test (PID de verificar.sh 1716254, aun vivo, con su
`### VERIFICAR inicio` abierto en verificacion.txt). Ultima linea de ~/.local/state/carga-segura.log:

2026-12-06 17:23:46 portal-portal-registro-cerrado-pest espera: ram=12G io=1% mem=0% carga=12 trabajos=0

Estado del worktree: solo el test de aceptacion reemplazado (tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php),
sin implementar nada ni commitear, para que el rojo pendiente sea valido cuando corra. No se toco CARGA_MAX_*.
Al terminar esa corrida, seguir en el paso 3 (implementar) del plan.
