César, 29-nov (vía dev-ec): DESPLEGAR la prioridad de repos en el CI del Xeon. Arquitecto Fable 5.2.
Contexto: hoy el job de seguridad-graneros esperó 27 min en cola porque el despachador reparte por turnos (round-robin)
entre repos. El carril aprobado feat/ci-prioridad-en-caliente (~/ai-worktrees/scripts-ci-prioridad, 6 commits sobre
origin/main de buguenocesar92/ci-xeon: prioridad desde archivo validado, niveles releídos en cada vuelta, la personal
solo toma prestado si la municipal no tiene cola) resuelve eso.
El checkout VIVO es ~/Dev/scripts/ci-xeon en la rama rescate/ci-xeon-vivo-20261128 (f6e2534), que NO es origin/main:
1. Integra en una rama nueva desde el vivo: feat/ci-prioridad-en-caliente + lo que el vivo necesite de origin/main
   (tú ya conoces los 56 commits de diferencia: decide y documenta qué entra). Conserva lo propio del vivo
   (inventario-graneros en CI_REPOS, etc.).
2. Archivo de prioridad: nivel 1 seguridad-graneros; nivel 2 inventario-graneros; nivel 3 resto de la muni; personal al
   final (prestado). Validado por el propio script.
3. Suite bats completa por ~/bin/carga-segura; compara fallos con los preexistentes del vivo.
4. Despliegue: reiniciar ci-xeon-despachador MATA las VMs. Hazlo solo con 0 VMs activas (deja de asignar o espera a que
   se vacíen; nunca cortes un job de seguridad), y avisa antes por Telegram («CI del Xeon: reinicio por prioridad»).
5. Verifica en el journal que la vuelta siguiente sirve primero a seguridad-graneros. Commit en el vivo y push de la rama.
Nada de gh auth switch; el repo es personal (buguenocesar92). Avísame a dev-ec con el resultado.
