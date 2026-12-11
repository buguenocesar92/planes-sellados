# hefesto-scaffold — adopción base única, oleada 1 (2026-11-23)

Plan maestro: `.superpowers/claude/adopcion-base-unica/plan.md` (rama `feature/adopcion-base-unica`, b0a5557).
Constructor: Claude headless con la suscripción (MiniMax, Codex y la consola API sin cuota). Revisor: Claude Opus
(Copilot y Gemini sin cuota). DeepSeek no criticó ningún plan (sin saldo / falso positivo de secreto).

| Carril | Rama (worktree `/tmp/ai-worktrees/hefesto-<carril>`) | Commits | Rondas | Veredicto |
|---|---|---|---|---|
| A0 entidad muni | `feature/a0-entidad-muni` | 7 | 2 | APROBADO |
| A4 infra y despliegue | `feature/a4-infra-despliegue` | 5 | 2 | APROBADO |
| A6 skills y docs | `feature/a6-skills-docs` | 6 | 2 | APROBADO |

Decisiones del arquitecto: `seguridad-web` fuera de A6 (claves AWS de ejemplo rompen red-team-fuzzer en todo
proyecto generado; diferida a preset opcional). Redis con `default` restringido (no `default off`) para no cortar
la app vieja durante el despliegue. MariaDB fijada en 11.8.9 por digest. `LosTestsDeLosPresetsUsanLaMarcaDelPaqueteTest` pasa a A1.

Sin probar: `composer update` real contra los paquetes privados de muni-graneros (A0), tests de `tests/Feature`
con base de datos (quedan para el CI del Xeon), humo de la imagen base con el `.ini` nuevo (A4, en `base-images.yml`).
Pendiente de integrar: tres ramas locales, sin push; `PROCEDENCIA.md` tendrá conflicto trivial entre carriles.
Deuda para A5: rutas de un sistema real en `mapa-funcional` y enlace `[[identidad_visual_municipal]]` inexistente.
