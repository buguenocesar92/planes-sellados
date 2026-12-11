# ci-xeon: podar-contenedores (2026-11-12) — APROBADO (Claude Opus, ronda 1)

- Causa medida: 80 contenedores de test huérfanos (hasta 3 semanas) → MemAvailable < 16 GiB → xeon-alivio recortaba el CI a 2 slots → esperas de 40-200 min.
- Limpieza manual: 80 detenidos, MemAvailable 14 → 32 GiB. Lista: ~/.local/state/xeon-limpieza/detenidos-20261112.txt
- Automático: ~/bin/podar-contenedores.sh + xeon-podar-contenedores.timer (cada hora, docker stop de huérfanos >24 h; nunca rm).
- xeon-prioridad-ci.timer (cada 2 min): contenedores de test con cpu-shares 64 (peso 12 < VMs del CI 30).
- Rama local feature/claude-podar-contenedores-20261112 en ci-xeon (worktree /tmp/ai-worktrees/ci-xeon-claude-podar-contenedores), commits cda0f1c y 52667af. Sin push ni merge.
- Bats 14/14, shellcheck limpio, red-team-fuzzer y universal-pattern-detector en verde, corrida seca real 0.
