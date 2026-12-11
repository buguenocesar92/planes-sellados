# Anexo de construcción — bloqueo del sellado crítico

El plan local existía, pero el estado externo no tenía `critico-plan.txt`. El
script autorizado `claude-arquitecto.sh sellar nucleo-comun` terminó con código
6 porque copilot y deepseek fueron omitidos por la compuerta de datos de cliente.

Se intentó el fallback autorizado con `flock ~/.cache/agy1.turno agy2
--model gemini-4-neon-high`; no respondió durante 60 segundos y fue interrumpido
sin modificar el estado externo. Se continúa con el plan y la revisión-2
disponibles.
