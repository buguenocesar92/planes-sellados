cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:27:24-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
- **FONDO — fuga mediante base64:** el plan cubre JSON inválido y XML/PDF en base64, pero no una respuesta JSON válida con un valor personal codificado en base64 que no decodifique a `<...` ni `%PDF`. En el código actual, `redactarJson()` deja ese valor pasar por `texto()` y `buscarRemanentes()` no inspecciona base64; así podría publicarse sin detectar. Añadir una comprobación que falle cerrado para ese caso y un test de aceptación con JSON válido.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.FDdWJU" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
