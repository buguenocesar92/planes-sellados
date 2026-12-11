# Revisión 6 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
VEREDICTO: CAMBIOS
