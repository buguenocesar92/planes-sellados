# seguridad-graneros — dependabot-runners-github (10-dic-2026)

- PR #440 a develop, fusionada (`--merge --match-head-commit`), merge `1b5a03d3`. CI 22/22 verde sobre `b854492a`.
- Problema: 17 `runs-on` mandaban a `dependabot[bot]` a `self-hosted, xeon-ci` (regla de `5104223e`, 5-oct, por cuota de minutos agotada). Con el Xeon apagado, las corridas quedaban 24 h en cola.
- El motivo no eran los secretos. Antes del 5-oct Dependabot estaba EXCLUIDO del Xeon (cadena de suministro). Se restituye esa exclusión, reforzada con `triggering_actor`. Con `RUNNER_CI=github` todo va a GitHub; con `RUNNER_CI=xeon`, Dependabot sigue en GitHub.
- Candado nuevo `tests/Unit/NingunJobAlRunnerPropioTest.php` (evalúa cada `runs-on` con `ExpresionDeActions`). Excepción explícita: `[self-hosted, municipal]` + `produccion` (despliegue VPS).
- Plan sellado tras 5 rondas de crítica Opus (forzado según el brief, con objeciones menores aplicadas). Construyó Sonnet headless. Revisión Opus APROBADO; confirmación Gemini (agy2, gemini-4-neon-high) APROBADO.
- Pendiente de César: Dependabot no recibe `COMPOSER_GH_TOKEN`, así que los jobs que instalan `laravel-muni-mfa` fallan en sus PR por la credencial, no por el runner. Hay que decidir si se crea como secreto de Dependabot.
- Riesgo residual documentado: un commit de una persona en una rama `dependabot/*` con `RUNNER_CI=xeon`.
