# xeon-rc-orchestrator: xrc-traspaso-seguro (XRC-1, XRC-2), 2026-12-01

- PR: https://github.com/buguenocesar92/xeon-rc-orchestrator/pull/8 (a `develop`, sin fusionar). Head: `40331e0`.
- Revisión: APROBADO en la ronda 4 (Claude Opus, definitivo).
  - R1 (Copilot): `ValueError` por NUL en `gitdir:`.
  - R2 (Copilot): `.git` FIFO bloqueante.
  - R3: rechazo mecánico por un `ruff format --check` rojo que agregó el constructor.
- Verificación: pytest 415 passed. `ruff check` y `ruff format --check` limpios. `red-team-fuzzer` sin hallazgos altos ni medios; `universal-pattern-detector` con exit 0, solo avisos bajos.
- Cambio de comportamiento: los paneles interactivos fuera de `TRASPASO_ROOTS` (por omisión `~/Dev/personal:~/ai-worktrees`) ya no se reconectan al cambiar de cuenta. `~/Dev/muni` y `~/Dev/muni-kit` quedan vetados siempre.

## Constructor
- Ronda 1: Sonnet headless (`claude-sub-construye.sh`). `minimax-construye.sh` salió rc=6 con un mensaje ambiguo: «minimax-cuentas: ninguna cuenta MiniMax con saldo (o todas están en enfriamiento)». Las dos cuentas estaban en enfriamiento.
- Rondas 2 a 4: Sonnet headless. La sonda directa a la cuenta principal respondió:
  `HTTP 429 {"type":"error","error":{"type":"rate_limit_error","message":"Token Plan usage limit reached: Upgrade your Token Plan or purchase Credits for more usage. (2056)"}}`.
  Con un 2056, MiniMax cuenta como no disponible (decisión de César).

## Pendientes y decisiones de César
- Las ventanas de la flota `rc-fleet` siguen reiniciándose con `--resume` en `~/Dev/muni` al cambiar de cuenta. Falta decidir cómo asociar cada cuenta a una entidad.
- Un clon completo de un repo municipal dentro de `~/ai-worktrees` pasaría el filtro, porque el filtro mira solo la ubicación.
- `rc-fleet vigilar-cuenta --json` sigue mostrando email y `cwd` en la salida local.
- La crítica del plan con DeepSeek no corrió: estaba sin saldo y se selló con AVISO.
