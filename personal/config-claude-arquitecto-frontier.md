# config-claude: arquitecto-frontier (2026-10-31)

Sesión `claude-switch minimax` sin Claude: cadena Codex → Gemini → Copilot → MiniMax; `confirmar` cruzado entre proveedores.
Rama `feature/claude-arquitecto-frontier`; aprobada por Claude (salida 0, ronda 7). 205 tests bats en verde.
Prueba real sin mocks: Codex y Gemini (flash) planifican en sesión MiniMax, sin ninguna llamada a Claude.

Pendiente: merge a main e instalación de hooks vivos (el clasificador bloquea la auto-modificación; la ejecuta César).
Riesgos: Codex recibe código municipal con cuenta personal (preexistente); `frontier-architect` declara solo lectura pero agy escribe; cruce Codex/Copilot-GPT es débil.
