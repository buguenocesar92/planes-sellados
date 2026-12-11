cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:06:27-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
- **FONDO — normalización Unicode:** El plan acepta NFD sin mitigación (`plan.md:49`). Si la respuesta contiene la misma cadena en forma descompuesta, ni `texto()` ni `buscarRemanentes()` la reconocen y el artefacto puede publicarse. La hipótesis de que OpenFactura devuelve siempre los bytes originales no está verificada por las pruebas. Hace falta normalizar o fallar cerrado ante esa diferencia.
- **FONDO — valores cortos:** Se excluyen del redactor y del detector las cadenas de menos de tres caracteres (`plan.md:47, 74`; la prueba de `plan.md:157` confirma esa exclusión). La afirmación de que los campos identificativos siempre tienen al menos tres caracteres no queda demostrada; un nombre breve en contexto de emisor puede seguir siendo dato personal.
- **FONDO — artefactos anteriores:** El plan identifica que el workflow publica datos durante siete días (`plan.md:41`; el workflow actual configura `retention-days: 7`), pero no contempla comprobar ni retirar artefactos de ejecuciones previas. La existencia de alguno no está verificada; si los hay, el cambio no elimina esa exposición.

No encontré desajustes relevantes en las referencias archivo:línea ni comandos de verificación claramente inválidos; sí quedan los riesgos de cobertura anteriores.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.Jyg1NY" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
