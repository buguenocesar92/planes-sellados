# Barrido 4 — tools/mcp-hefesto-context
Sin críticos/altos/medios. Comandos sin shell ni argv del cliente, entorno de hijos en lista blanca, DoS acotado.
- B-1 BAJA: `tools/mcp-hefesto-context/lib/catalog.mjs:7,10,19,22,40,43,50-56` — `catalog` sigue symlinks de archivo
  (`existsSync`/`readFileSync`) y lleva al contexto del LLM campos de JSON/TOML fuera del repo; contradice
  `fs-util.mjs:10`. Fix: `readInsideRoot` con `lstat` o `realpath` dentro de la raíz; test node:test con symlink.
- I-1 informativa: `lib/statemachine-check.mjs:32` importa JS del repo en el proceso del servidor (entorno completo);
  avisarlo en la descripción o moverlo a worker con `env: {}`.
- El MCP, `.mcp.json` y `.gemini/config.json` viajan a los proyectos generados (diagnostics → scaffold_missing).
