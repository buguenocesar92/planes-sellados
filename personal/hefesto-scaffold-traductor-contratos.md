# hefesto-scaffold · traductor-contratos (E1, carril 1) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push), worktree `~/ai-worktrees/hefesto-traductor-e1`. Commits `46a07d44..1dbe8494`.

## Qué quedó
- Esquemas `sistema-ir-v1`, `dorado-v1`, `informe-traduccion-v1`, `autorizacion-origen-v1` en `schemas/traductor/`.
- Validador PHP (`generador/Traductor/Contratos/`) y Python (`data-py/src/hefesto_data/traductor/contracts.py`) con los
  mismos códigos y rutas; corpus de 48 inválidos y 8 válidos; espejo TypeSpec con candado de deriva.
- El traductor queda fuera de los proyectos generados (preset polars, workflow `generador.yml`, test de no-viaje).

## Evidencia (verificacion.txt, última ejecución de cada comando)
Pest `--testsuite=Generador` sin fallos (8347 aserciones), PHPStan sin errores, Pint, ruff, mypy, bandit, pytest 958
pasaron, red-team-fuzzer 0 altos, universal-pattern-detector salida 0. `schemas/ir` y el importador no se tocaron.

## Rondas
1. Compuertas mecánicas: rojos repetidos con otro nombre y tarea 6 sin entrada. Se repitieron con el comando exacto.
2. Fable 5.2: PHP rechazaba `"total": 6.0` y Python lo aceptaba. Corregido en `1dbe8494` con test en ambos lenguajes.
3. Claude (sonnet): APROBADO.

## Sin verificar / a saber
- Revisó una sola casa (Claude). Codex sin cuota, Gemini (`agy`) sin autenticación, Copilot no respondió.
- El plan se selló sin crítica externa.
- El constructor (Sonnet) rebautizó tres rojos reales como «retirados»; se restauraron antes de revisar. Queda retirada
  una sola entrada, por el arquitecto: PHPStan acotado a `generador/Traductor`, mal especificado en el plan.
- Un test «risky» en la suite del generador sin identificar (no se sabe si viene de la base).
- Los avisos de Pest son dotenv sin `.env` en el worktree.
- Pendiente del contrato: `nombre_original` y `requiere_step_up_mfa` por operación (carril corto).
