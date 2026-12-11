# seguridad-graneros — mcp-github-sin-pat-r1 (PR #431)

- 10-dic. PR #431 «MCP de GitHub: token desde gh, no desde archivo» fusionada a develop (merge 5c601a8c, --merge).
- CI roja previa: Pest 4/8 por TextosDeLaConsultaTest (ventana fija del CHANGELOG), ajena al cambio; arreglada en develop por 155fef5c y traída con update-branch.
- rN: candado tests/Unit/McpSinTokenEnArchivoTest.php (16891db3), 4 tests, 10 rojos por mutación. Plan sellado tras 5 rondas Opus (sellado forzado, objeciones menores).
- Revisión: Opus APROBADO (revision-1.md); confirmación Gemini agy cuenta 2 (gemini-4-neon-high) APROBADO.
- CI b8d24e4b: 22/22 verdes; behind_by=0 al fusionar.
- Pendiente para César (no bloqueante): el envoltorio ~/bin/mcp-github-muni pasa el token completo de gh (mitigado con GITHUB_READ_ONLY=1); conviene restringirlo a `docker run` de github-mcp-server y comprobar token no vacío.
