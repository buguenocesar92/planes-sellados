cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:51:29-03:00 contexto: git archive HEAD 6ea5f7e + .superpowers/minimax/foto-ia-api/plan.md
---
1. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:397,413` — La compuerta solo comprueba que política y consentimiento contengan `legal_name`; la configuración de país y el `zdr` no exigen que esos textos declaren el país ni la retención cero. Así, la función podría activarse con textos que omiten datos requeridos por la spec (`docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md:44,89`). Exigir esas declaraciones en la validación y añadir casos negativos para ambas.

2. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:807-821` — El test afirma que no se escribe en ningún disco, pero solo finge y comprueba `local` y `public`. El repo también configura `s3` (`config/filesystems.php:54-64`), por lo que una escritura allí pasaría inadvertida. Fijar y comprobar también `s3` —o todos los discos configurados—.

3. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:557-562,959` — Los casos WebP solo envían bytes falsos o un tipo incompatible; no prueban una imagen WebP válida. Una implementación que rechace todo WebP pasaría las pruebas, pese a que el plan declara que lo admite. Añadir un WebP válido y comprobar que se procesa, o dejar de anunciar ese formato si no puede garantizarse el soporte GD.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.YbHmuX" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
