# ESTADO calify-llaves-backoffice — 2026-12-06
- SELLADO (base dd70254) con crítica externa agy cuenta 1 (critica-otra-casa.md): SIN OBJECIONES DE FONDO, 4 de forma.
  Tras la crítica solo se movió la sección de patrones a su sitio (compuerta de formato) y se agregó «## Sellado».
- Tarea 0 (generar DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE en sops) la hace el arquitecto antes del constructor.
- Depende de: separar-llaves-backoffice (dev-2b) y aislar-backoffice-de-api en calify-fit-api.
- Choca con calify-secretos-archivo (mismas claves de la isla calify): el segundo trae main por merge.
- CONDICIÓN DE LA TAREA 0 (dev-8e, 6-dic): generar APP_KEY_BACKOFFICE y DATA_ENCRYPTION_KEY es manejar llaves de
  producción. NO se corre sin confirmación DIRECTA de César en el chat del arquitecto, o la corre César mismo:
  `env -C /home/cesar/ai-worktrees/infra-contabo-calify-llaves scripts/isla-secretos.sh --formato app_key calify DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE`
  (genera sin imprimir; después el arquitecto commitea el sops). Va aquí y no en plan.md porque el plan está sellado.
- 2026-12-07: dependencia separar-llaves-backoffice SELLADA (dev-2b): /home/cesar/ai-worktrees/calify-fit-api-llaves/.superpowers/minimax/separar-llaves-backoffice/plan.md
