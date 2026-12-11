# Brief común: redactar un plan sellable de CORRECCIONES (NO escribir código en el repo)

Eres el planificador de UN carril de correcciones de cierre en `hefesto-scaffold` (Hefesto). Español; código en inglés.
Lee primero `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md` (incluida la «Enmienda 1», que manda) y
los fixtures `schemas/statemachine/fixtures/` (ya actualizados: 25 máquinas inválidas, 24 casos, 6 contextos
inválidos). Los hallazgos de las reviews que te tocan van en tu prompt.

## Entrega
Un único archivo: `<worktree>/.superpowers/minimax/<slug>/plan.md`. No toques nada más del repo, no commitees, no
selles. Trabaja solo en tu worktree y en `/home/cesar/.cache/<slug>-plan/` para prototipos (nunca en /tmp: se borra en
reinicios). El constructor (haiku/sonnet) no tiene tu contexto.

Forma obligatoria:
- `## Diagnóstico` con archivo:línea reales.
- `## Patrones de diseño (Refactoring Guru)` justo después: «**No**» + razón (o «**Sí**» con patrón, regla de
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron <nombre>` y enlace; solo
  con ≥3 casos).
- `## Tarea 1..N` (2 a 5): archivos exactos, contratos exactos, test COMPLETO escrito primero, comando de
  verificación exacto con salida esperada, criterios de aceptación; cada tarea cierra en verde sola. El constructor
  registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <N> [--rojo] '<cmd>'`
  (el rojo de cada tarea ANTES del código) y commitea por tarea con `git commit --only -- <rutas>`, mensaje en
  español sin atribución a IA.
- Verificación `final` con la suite completa del carril + `red-team-fuzzer .` + `universal-pattern-detector --with-semgrep .`.
- `## Fuera de alcance`. Última línea exacta: `PLAN_LISTO`.

## Reglas
- Ejecuta cada comando de verificación antes de entregar (instala deps ignoradas por git si hace falta:
  `composer install --no-interaction --no-scripts`, `npm ci --prefix schemas/typespec`, `uv sync --locked` en data-py).
  Si dejas `data-py/.venv`, muévelo fuera del worktree al terminar (el sellado rechaza symlinks fuera del repo).
- `node --test` con comodín que no encuentra archivos sale 0: nombra archivos explícitos.
- No inventes APIs; verifica en vendor/node_modules/Cargo.lock.
- No cambies los fixtures ni el spec (son del arquitecto); si un fixture te parece mal, dilo en tu respuesta.
- Prohibido tocar `.githooks/` o la skill del arquitecto. Nada de push/PR/CI.

Responde en ≤12 líneas: ruta del plan, tareas, modelo constructor recomendado, comandos que ejecutaste y resultado,
dudas.
