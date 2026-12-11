# xeon-rc-orchestrator — traspaso automático de cuenta (23-nov-2026)

**Estado:** en producción en el Xeon desde 02:16. El CD desplegó 0dda87c (release PR #2; feature PR #1 → develop en 69497aa).

## Qué hace
- `xeon-rc-orchestrator-cuenta.path` vigila `~/.claude/.config.json`. Además, `.timer` corre cada 5 minutos como respaldo.
- Si cambia la cuenta de Claude Code, `rc-fleet vigilar-cuenta` reconecta Remote Control en los paneles tmux que están en reposo. Los paneles ocupados no se tocan y se reintentan 10 veces cada 60 s.
- Al terminar escribe un informe `traspaso-cuenta-*.md` acá y avisa por Telegram.
- Solo cubre las sesiones dentro de tmux: hay que abrirlas con `cdev`. Las terminales de VS Code fuera de tmux no se pueden reconectar (TIOCSTI está deshabilitado), y en esas hay que escribir `/rc` a mano.

## Verificación en vivo
- `desplegado` = 0dda87c. `.path` activo (waiting) y `.timer` programado.
- `rc-fleet vigilar-cuenta --json` → `sin_cambio` con la cuenta actual. El servicio terminó con Result=success.
- Antes del merge: 363 tests y ruff limpio; red-team-fuzzer y universal-pattern-detector sin hallazgos. La revisión de Antigravity fue provisional y la confirmó Claude Opus.

## Pendiente
- Falta probar un cambio real de cuenta, con `/login` o con cswap, y ver que los paneles de `cdev` se reconecten.
