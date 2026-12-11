# ESTADO panel-reader-v2 (hefesto-registro, rama feature/panel-reader-v2)
PAUSA hasta el jueves por orden de César (vía dev-8e, 2026-12-06). Sesión dev-9c inactiva.
- Plan SELLADO (ronda 3). Constructor sonnet detenido por PID en Tarea 1, paso rojo (bats en carga-segura).
- El verificar.sh del rojo quedó huérfano y cierra su bloque solo; si al retomar hay «VERIFICAR inicio» sin fin, NO tocarlo: abrir rN.
- Árbol: tests/99_rol_panel.bats (nuevo) y tests/00_carga.bats modificados, sin commit. Migración 0021 aún no escrita.
- Retomar: quitar línea 2 (PAUSA) de lanzador.sh (copia en este directorio; el scratchpad puede borrarse), relanzar desde el paso posterior al rojo; luego copilot2.sh, PR, CI; dev-71 aplica en producción.
- Dependencia: el panel no funciona hasta integrar y desplegar el carril registro-tls (avisar a dev-2c y dev-71 al dar el SHA).
