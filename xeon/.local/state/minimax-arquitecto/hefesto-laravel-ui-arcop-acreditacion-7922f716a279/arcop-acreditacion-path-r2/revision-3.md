# Revisión 3 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): gh pr checks 21 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 21 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 21 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
VEREDICTO: CAMBIOS
