cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:16:44-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
- **FONDO — RUT numérico sin cobertura:** `datosDelEmisor()` solo conserva números en las claves de `CAMPOS_PERSONALES` (plan, línea 97), que omite `RUTEmisor`. El `RUT_PATTERN` actual (`Redactor.php:7`) solo detecta RUT con dígito verificador y separador; además `redactarJson()` deja intactos los valores no string (`Redactor.php:202-203`). Así, un `RUTEmisor` numérico puede permanecer en la fixture y pasar el detector. Añadir un caso de aceptación con RUT numérico y cubrirlo en extracción/redacción/detección.

- **FONDO — escape Unicode reconocido como fuga posible:** el plan deja fuera un dato NFD expresado como `\uXXXX` dentro de JSON inválido, pero en ese caso `cuerpoJson()` recurre a `texto()` y el detector no decodifica escapes JSON. El valor puede llegar al artefacto sin coincidir con las variantes NFC. En zona sensible, el caso debe redactarse o hacer fallar cerrado; añadir una prueba que compruebe que no se publica.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.XM2vee" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
