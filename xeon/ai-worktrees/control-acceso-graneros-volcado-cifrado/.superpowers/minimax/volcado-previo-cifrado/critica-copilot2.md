cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:34:26-03:00 contexto: git archive HEAD d6df328 + .superpowers/minimax/volcado-previo-cifrado/plan.md tests
---
- **[FONDO]** La versión exigida no garantiza las carpetas cuando no hay base. `.github/workflows/imagen.yml:526-531` inicia la creación solo dentro del `if`, y el plan propone `mkdir -p "$PREVIO"` también dentro de él (`plan.md:794-803`). Si `respaldos/` no existe y no hay base, queda sin crear; además el test lo falsea con `sembrar: true` (`plan.md:605-615`), por lo que pasa aunque falte este caso.
- **[FONDO]** El aviso de restauración no es ejecutable tal como se escribe. `plan.md:852` mezcla marcadores `<ruta>`, `<copia>` con `<`, `>` del shell y no distingue una ruta local remota de la copia local. Además, el test solo exige substrings (`plan.md:617-629`) y no ejecuta el comando completo, por lo que una restauración manual fallaría sin detectarse.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/home/cesar/ai-worktrees/_planes/tmp/cp2.zfcQfL" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
