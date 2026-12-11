# patron-oportuno — despliegue local (22-nov)

- `main` en 020b4eb (merge de la integración: hook multilenguaje, modos, revisar --base/--todo, MCP, correcciones de auditoría; 716 tests). Sin push: uso personal hasta el permiso de Refactoring Guru.
- Marketplace local `hefesto-local` (`.claude-plugin/marketplace.json` en la raíz del repo) → plugin `patron-oportuno@hefesto-local`, scope user, leído en sitio desde `plugin/`.
- Venv del plugin: `~/.claude/plugins/data/patron-oportuno-hefesto-local/venv` (instalación no editable de main con `[mcp]`; tras cambiar el código hay que reinstalarlo).
- Semana de sombra: `PATRON_OPORTUNO_MODO=sombra` en `env` de `~/.claude/settings.json` (respaldo previo en el scratchpad de la sesión).
- Prueba de punta a punta: una sesión `claude -p` real editó un archivo Python → el hook midió y registró 1 aviso en sombra (`diagnostico --por-modo`); el MCP `plugin:patron-oportuno:patron-oportuno` conecta.
- Para ver la semana: `CLAUDE_PLUGIN_DATA=~/.claude/plugins/data/patron-oportuno-hefesto-local ~/.claude/plugins/data/patron-oportuno-hefesto-local/venv/bin/patron-oportuno diagnostico --por-modo`. Para pasar a avisar: quitar la variable o ponerla en `avisar`.
