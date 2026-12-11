# hefesto-cotizador: ci-runner-xeon (22-nov-2026)

Los jobs de CI del repo pueden correr en el Xeon: la variable de repositorio `RUNNER_CI=xeon` los manda al runner propio `[self-hosted, xeon-ci]`. Sin la variable siguen en `ubuntu-24.04`, y un PR desde un fork nunca va al Xeon. Rama `fix/ci-runner-xeon`: 7 líneas en 3 workflows (`ci.yml` 4 jobs, `preview.yml` 1, `supply-chain.yml` 2). Quedan como estaban los jobs `provenance` y `cosign` de `supply-chain.yml`, el workflow de Pages y los runners de isla (`migrar.yml`, `desplegar.yml`).

Constructor: MiniMax. Revisión: Gemini hydrogen-high **APROBADO**, pero **provisional**: `.github/workflows/` es zona sensible, así que la aprobación queda en cola hasta que otro arquitecto la confirme. No hay arquitecto con cuota ahora mismo (codex, gemini, copilot y claude-api agotados; reintentar con codex tras vencer el enfriamiento volvió a fallar por cuota). Veredictos en `/tmp/ai-worktrees/hefesto-cotizador-ci-xeon/.superpowers/minimax/ci-runner-xeon/revision-*.md`.

Pendiente del arquitecto: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh confirmar ci-runner-xeon` cuando un arquitecto con cuota esté disponible, y después push/PR/merge (fuera del alcance del plan).

Pendiente de César, no lo hace el plan: definir la variable (`gh variable set RUNNER_CI --body xeon` en el repo) y tener la instancia del CI efímero del Xeon activa para este repositorio. Sin la variable los jobs siguen en los runners de GitHub, que hoy no arrancan por facturación.

Evidencia de verificación en `.superpowers/minimax/ci-runner-xeon/verificacion.txt`: rojo previo (0 jobs con el runs-on Xeon), verde de la tarea, verificaciones finales, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` con salida 0.
