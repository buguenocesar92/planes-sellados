# ESTADO — pausa de César hasta el jueves (2026-12-06)

- plan.md completo (termina en PLAN_LISTO), SIN sellar: sellar lanza críticos y la pausa lo prohíbe.
- Medido en una copia de la base: rojo 3 fallan / 2 pasan; verde 5 pasan; no regresión 92 en base y con el cambio; total 97 con `contar.sh`.
- Al retomar: `ARQ_CRITICOS=copilot,deepseek,opus claude-arquitecto.sh sellar fa-vuelta-honesta`, construir con Sonnet (zona sensible), revisar con Opus, PR a develop y ci-github. Va ANTES del próximo despliegue a main de ferias-api.
- Prerrequisito antes de main: en el servidor, `docker compose up --help` debe listar `--no-build` y `--pull`.
