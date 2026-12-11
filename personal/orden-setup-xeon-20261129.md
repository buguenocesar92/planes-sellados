César, 29-nov (vía dev-b4): «hay que terminarlo». Entidad: PERSONAL (cuenta buguenocesar92). No toques nada municipal.
Lee /home/cesar/Dev/reports/personal/relevamiento-setup-xeon-20261129.md (diagnóstico con evidencia) y ejecuta sus 10
carriles en orden, con el flujo vigente (~/Dev/reports/personal/orden-roles-20261129.md: tú arquitecto Fable, constructor
MiniMax o haiku/sonnet headless, revisión por la cadena; todo lo pesado por ~/bin/carga-segura). Máximo de subagentes.
Urgente primero (servicio caído): 1 rc-venv-python (bot de Telegram caído desde el 26-nov), 2 monitor-cd-candado,
6 xeon-python-reparar (cswap y podador). Luego 3, 4, 5, 7, 8, 9, 10.
Reglas: reproduce cada falla con un test antes de arreglar; verifica en vivo tras cada arreglo (systemctl --user status,
curl al healthz, journal) y no declares listo sin esa evidencia. Fusiona los PR #1 de vigilancia-ia y xeon-monitor solo
con CI verde estricto. Publicar en GitHub (cuenta personal) y desplegar por el CD propio de cada proyecto está autorizado.
No leas .env ni secretos. strix-guard.service (repos municipales) NO es tuyo: déjalo.
Lo que dependa de César (teléfono, ThinkPad, tokens, confirmar alertas) anótalo, no lo inventes.
Avance: una línea por carril en ~/Dev/reports/personal/avance-20261129.md. Al terminar todo:
avisar-telegram con estado y nombres (sin datos ni código) y mensaje a dev-b4.
