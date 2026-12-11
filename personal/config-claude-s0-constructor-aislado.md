# config-claude · s0-constructor-aislado (29-nov) — APROBADO ronda 3 (Claude sonnet; Codex/Copilot sin respuesta, Antigravity con la autenticación vencida)
Rama feature/s0-constructor-aislado (worktree ~/ai-worktrees/config-claude-s0-sandbox): 8ffc529 deb7ecf 7d19b97 f329fd6 0520def 459ec42 56be9db 8f2e8a6. Sin push ni merge.
- `scripts/aislar-constructor.sh`: `ejecutar_constructor_aislado <repo> -- <cmd>`, que encierra al constructor en bwrap:
  - raíz en solo lectura; tmpfs sobre ~/Dev, ~/ai-worktrees, el estado del arquitecto, dbus y ~/.claude;
  - entorno `env -i` con lista blanca;
  - refs verificadas antes y después (código 90);
  - CLAUDE_CONFIG_DIR efímero, sin hooks ni mcpServers;
  - credenciales tapadas: ~/.codex, ~/.config/{anthropic,deepseek,github-copilot}, ~/.gemini, ~/.claude.json, ~/.npmrc y los archivos de key.
- Solo se activa con ARQ_CONSTRUCTOR_AISLADO=1; la ruta por defecto de minimax-construye.sh es idéntica byte a byte.
- Banderas: ARQ_CONSTRUCTOR_DOCKER y ARQ_CONSTRUCTOR_SIN_RED.
- Evidencia: bats verde y sin saltos, shellcheck limpio, pruebas de humo reales (claude-switch minimax y pest/node/php dentro del sandbox), escáneres en 0. La skill viva (~/.config-claude) no cambió.
Riesgo residual: la red no está aislada (localhost, Redis sin clave, MariaDB) hasta S0b; ARQ_CONSTRUCTOR_SIN_RED=1 la corta. En un worktree, el git common dir queda escribible.
Para integrarla a la skill viva hace falta un merge en ~/.config-claude, y eso lo decide César.
