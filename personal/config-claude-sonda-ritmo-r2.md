# config-claude — sonda-ritmo-r2 (10-dic)

- Rama feature/sonda-ritmo (worktree config-claude-sonda-ritmo), commits 9de80c7 (vigilancia corta ante líneas de
  error de la API sin prefijo) y bf180c6 (respaldo Claude con `env -i` y lista blanca).
- Evidencia: rojos de ambas tareas registrados; bats completo 403 ok; shellcheck, red-team-fuzzer y
  universal-pattern-detector --todo sin altos.
- Comprobación manual: con la lista blanca, `claude -p` responde con la sesión real y los MCP conectan.
- Revisión Opus: APROBADO (revision-1). Rama empujada al remoto local /home/cesar/config-claude.git.
- No instalado ni fusionado en ~/.config-claude: lo decide César (la rama está 106 commits detrás de main).
