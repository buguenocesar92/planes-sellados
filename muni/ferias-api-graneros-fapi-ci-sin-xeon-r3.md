# ferias-api-graneros — fapi-ci-sin-xeon-r3 (10-dic)

- PR #146 (`bugfix/claude-ci-sin-xeon-20261210` → develop) fusionada con `--merge` (merge `9a84ff39`, punta `6f21c8b`, behind_by=0, CI 5/5 verde).
- Contenido: CI siempre en runners de GitHub (sin Xeon/RUNNER_CI) y el job `desplegar` declara `environment: produccion`, con tests Pest.
- Revisión: Opus APROBADO (ronda 3; la ronda 2 pidió corregir `evidencia-ci.sh`, que no quitaba el ANSI literal `^[[…m`). Confirmación de otra casa: Gemini (agy2, gemini-4-neon-high) APROBADO, sin bloqueantes.
- Estado sellado perdido (~16:53): re-sellado con `## Sellado forzado` + `ARQ_CRITICA_PLAN=0` y base `dacc30b`. Compuerta de entrega apagada (espejo de verificación perdido con el estado); motivo en `compuerta-apagada-20261210.md`.
- Rojo previo de CI sobre `f832cf0`: `composer audit` (guzzle/laravel/carbon), resuelto por #148.
- Riesgo pendiente (César): el environment `produccion` solo tiene `branch_policy`, sin `required_reviewers` → el despliegue sigue sin aprobación humana. Mantener `RUTA_DESPLIEGUE` como variable de repo (el `if` del job no ve variables del environment).
