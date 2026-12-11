cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:34:32-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
- **FONDO** — El contrato de variantes JSON deja una fuga en la ruta de JSON inválido. El plan (línea 59) genera la variante con `JSON_UNESCAPED_UNICODE`, pero el código actual deriva JSON inválido a `texto()` (`tools/dte-spike/Redactor.php:49-54`). Si contiene, por ejemplo, `P\u00e9rez`, ni la sustitución ni `buscarRemanentes()` encontrarán `Pérez`; la fixture podría publicarse con el dato intacto. Los tests propuestos prueban comillas escapadas, no caracteres Unicode escapados. Añadir ese caso y cubrirlo tanto en redacción como en la búsqueda de remanentes, o hacer que esa ruta falle cerrada.

- **FONDO** — No queda verificado el cableado de la fase B. El spike la ejecuta cuando están configuradas ambas variables (`tools/dte-spike/spike.php:64-65`), y el plan incluye sus datos en `$datosEmisor` (plan, línea 82), pero los tests de aceptación ejercitan el redactor con una sola lista. `spike_test.php` solo comprueba la configuración incompleta de fase B; no ejecuta la ruta exitosa, y el `grep` final del plan comprueba la extracción de fase A, no la de fase B. Si se omite o conecta mal la extracción de fase B, sus datos personales podrían filtrarse sin que fallen las verificaciones descritas. Hace falta una prueba que demuestre que los datos de ambas fases llegan al redactor y al detector de remanentes.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.yxGd2f" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
