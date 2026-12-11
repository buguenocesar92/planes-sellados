# ESTADO — n8n-shlink-r6 (9-dic, dev-2c)

- Plan r6 escrito y **sin sellar**: corrige las objeciones de la crítica r5 (`../n8n-shlink-r5/critica-otra-casa.md`). Falta la crítica a la medida (Codex, 10-dic) y sellar. **NO CONSTRUIR** todavía.
- Plantilla n8n r5 convergida (dev-8e, 9-dic); correcciones por kit en `~/ai-worktrees/_carriles/n8n/pendientes-r6.md`.
- Para criticar: `bash ~/ai-worktrees/_carriles/n8n/criticar-kits-r5.sh` con `SUF=-r6` delante.
- 10-dic (s7, Opus): rondas 4 y 5 de crítica Opus aplicadas (A1-A7, B1-B5). La 5.ª trajo objeciones mayores (mínimo
  privilegio de la clave tras el webhook, tests que no fijaban nombre del Webhook, cadena del aviso y códigos de
  respuesta); quedan corregidas en el plan pero **sin crítica que las confirme**: NO sellado (no se fuerza una objeción
  de seguridad). Falta que César autorice una 6.ª ronda: `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar n8n-shlink-r6`.
- 10-dic 17:0x (ronda 6 extra autorizada por César, Opus): la crítica trajo una objeción MAYOR nueva (el test no probaba
  `IF Validar`: un IF con las subcadenas y lógica nula o invertida pasaba) + 5 menores. Todas aplicadas en «Ajustes del
  kit, ronda 6» (C1-C6) y en el test literal (R1 literal + prueba por comportamiento, ensayada en seco: pasa). typeVersion
  y `n8n >= 2.41` comprobados en `n8n-nodes-base@2.41.4`. **NO sellado** (no se fuerza seguridad): falta una 7.ª ronda.
- 10-dic (7.ª ronda autorizada por César, Opus): 8 objeciones menores aplicadas (D1-D8, ronda 7). SELLADO FORZADO
  (`## Sellado forzado (César, 10-dic, ronda extra)`), base 5e7498c. Construye Sonnet; el plan no publica (sin develop en el remoto).
- 10-dic: construido (33d1e67, 318b073, 7ce9817) y APROBADO por Opus (revision-2). Sin publicar (plan sin push; sin develop).
