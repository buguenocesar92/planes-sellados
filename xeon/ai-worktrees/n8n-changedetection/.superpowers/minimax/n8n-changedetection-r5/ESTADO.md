# ESTADO — n8n-changedetection-r5 (9-dic, dev-2c)

- Plan r5.1 regenerado y **sin sellar**: la crítica a la medida quedó pendiente porque Copilot 3 cortó (rc=1, 9-dic 19:16). Falta la crítica (Codex, 10-dic) y sellar. **NO CONSTRUIR** todavía.
- Plantilla n8n r5 convergida (dev-8e, 9-dic); correcciones por kit en `~/ai-worktrees/_carriles/n8n/pendientes-r6.md`.
- Para criticar: `bash ~/ai-worktrees/_carriles/n8n/criticar-kits-r5.sh` con `SUF=-r5` delante.
- 10-dic (s7, Opus): rondas 4 y 5 de crítica Opus aplicadas (T1-T7, U1-U8). La 5.ª trajo objeciones mayores (rojo de
  la Tarea 3 imposible, credencial HTTP sin `genericAuthType`, test que aceptaba la lógica invertida, path de webhook
  adivinable): corregidas en el plan pero **sin crítica que las confirme** → NO sellado. Falta que César autorice una
  6.ª ronda: `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar n8n-changedetection-r5`.
- 10-dic (ronda 6 extra autorizada por César, Opus): 10 objeciones, varias mayores (ningún test fijaba la typeVersion;
  el path UUID versionado se vendía como barrera de seguridad; la opción (b) afirmaba «cambio» sin test; texto superado
  contradictorio). Aplicadas en «ronda 6» (V1-V10), en el test literal (sintaxis comprobada con `node --check`) y en una
  «Especificación vigente (ronda 6)». Versiones comprobadas en `n8n-nodes-base@2.41.4` (n8n 2.41.5). **NO sellado**:
  falta una 7.ª ronda.
- 10-dic (7.ª ronda autorizada por César, Opus): 9 objeciones; la W1 es MAYOR (el test no probaba la cadena Split Out:
  el workflow podía no avisar nunca con todo en verde) y la W5 toca privacidad (pie de n8n en el correo). Aplicadas (W1-W9,
  ronda 7) pero **sin crítica que las confirme: BLOQUEADO, NO CONSTRUIR**. Falta una 8.ª ronda que decide César.
- 10-dic (8.ª ronda autorizada por César, Opus): 3 objeciones; X1 y X2 son MAYORES (la salida falsa del IF podía quedar
  sin conectar, con lo que se perdía la alarma de secreto filtrado, y ningún test fijaba las claves de Config; las dos
  pasaban con todo en verde). Aplicadas (X1-X3) pero **sin crítica que las confirme: BLOQUEADO, NO CONSTRUIR**.
