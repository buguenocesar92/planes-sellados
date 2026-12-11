cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:06:44-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-d0-ci/plan.md
---
- **FONDO — datos sensibles en el artefacto:** el plan excluye `tools/dte-spike/` y el artefacto de su revisión (plan:85-89), pero el workflow publica `out/` (workflow:36-43). `spike.php` incorpora `OPENFACTURA_DEV_EMISOR_JSON` al DTE (spike.php:29-30, 86-102); el redactor elimina secretos y RUT, pero deja pasar otros valores de texto (Redactor.php:34-46, 192-240). Así, nombres o domicilios del emisor pueden quedar en las fixtures subidas. Las pruebas actuales no comprueban que esos campos se eliminen. Antes de publicar, el plan debe exigir datos enteramente sintéticos o una redacción verificada con pruebas que cubran esos campos; de lo contrario, quitar la publicación del artefacto.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.YD7RMw" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
