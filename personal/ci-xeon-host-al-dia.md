# ci-xeon: host-al-dia (2026-11-16) — APROBADO (Codex, ronda 6)

Objetivo: que las VMs del CI no empujen a swap la sesión del operador y que las aserciones del pool reflejen la configuración real del host.

- Tarea 1: la unidad `ci-xeon-vm@.service` de `instalar-host.sh` fija `MemorySwapMax=0` justo después de `MemoryMax=`, con el comentario que explica por qué perder un job es preferible a perder SSH. Cubierto por `tests/test-instalar-host.bats`.
- Tarea 2: `tests/test-config.bats` espera `rrhh-graneros` como primer repo y `7` slots; el resto de la configuración del pool no cambia. `config.sh` no se tocó.
- Tarea 3: la evidencia de `.superpowers/minimax/host-al-dia/verificacion.txt` quedó saneada (sin bloques de corridas previas) y regenerada en verde con `verificar.sh`: Tarea 1 (2 verificaciones), Tarea 2 (1), Tarea 3 (1) y cierre (4).

Verificación (salidas reales en `verificacion.txt`):
- `bats tests/test-instalar-host.bats` → 1/1 verde.
- `bats tests/test-config.bats` → 4/4 verde.
- `bats tests/*.bats` → 147/147 verde, sin `not ok`.
- `shellcheck -x instalar-host.sh` → exit 0.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 0 BAJO.
- Comprobación de alcance: sin cambios sin commitear, sin no-rastreados fuera de `.superpowers/minimax/host-al-dia/`, diff contra `origin/main` limitado a los 3 archivos autorizados (2840 B).

Commits: `2e9c13d` (swap de las VMs) y `c38151f` (aserciones del pool), sobre la base `15c1591`. Rama local `bugfix/claude-host-al-dia` en el worktree `/tmp/ai-worktrees/ci-xeon-claude-host-al-dia`. Sin push ni merge: el plan los deja fuera de alcance.
