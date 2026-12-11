cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:47:20-03:00 contexto: git archive HEAD 6ea5f7e + .superpowers/minimax/account-deleted-410/plan.md
---
1. [FONDO] `.superpowers/minimax/account-deleted-410/plan.md:33-39, 82-99` — La promesa de 410 durante 30 días no se cumple necesariamente al pasar por el gateway: sus claves de sesión duran 900 segundos por defecto y tienen un máximo de 24 horas (`app/Support/Seguridad/SesionDelGateway.php:34,61-66`); volver a emitir una requiere autenticación (`GatewaySessionController.php:17-22`), que la sesión borrada ya no tiene. Además, las rutas `/me` están detrás de `calify.gateway-session` (`routes/api.php:137-146`), mientras la prueba usa el rol por defecto `completo` (`config/despliegue.php:13`) y no ejercita la puerta real. **Corrección:** incluir una vía de reintento segura en el gateway para esas rutas y probarla con una clave vencida; si no, ajustar el plazo que promete el plan.

2. [FORMA] `.superpowers/minimax/account-deleted-410/plan.md:78, 289-300` — Se anuncian cuatro métodos estáticos, pero la lista especifica cinco: `huella`, `huellasPosibles`, `purgarVencidas`, `registrar` y `borrada`. Cambiar «cuatro» por «cinco».

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.3fWyiR" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
