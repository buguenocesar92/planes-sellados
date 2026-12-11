# ESTADO — n8n-mautic-r5 (10-dic)

- Plan r5 **sellado** el 10-dic 15:37 (estado en ~/.local/state/minimax-arquitecto/n8n-mautic-03c51fc704e1/n8n-mautic-r5).
  Se construye (constructor Sonnet headless) y revisa con Opus. El aviso «NO CONSTRUIR» del 9-dic quedó obsoleto.
- Correcciones por kit en `~/ai-worktrees/_carriles/n8n/pendientes-r6.md`.

## 10-dic tarde — BLOQUEADO en Tarea 2 (defecto del plan)
- Tarea 1 commiteada (42f84f2). Tarea 2 sin commit: en Mautic 7.2.1 una baja DNC **no actualiza `date_modified`**
  (`LeadBundle/Entity/Lead.php:1928-1936`, `shouldSkipSettingModifiedProperties` descarta `dnc_channel_status`;
  verificado por el arquitecto). El `where date_modified >= ventana` del plan nunca vería las bajas.
- Detalle y lo confirmado (1a-1d) en `bloqueo.md`. Requiere replan `n8n-mautic-r6` (webhook
  `mautic.lead_channel_subscription_changed` o sondeo con `search` + filtro de `dateAdded` en n8n). No se revisó ni publicó.
