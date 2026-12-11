# config-claude: DeepSeek critica el plan antes de sellar (9-nov-2026)

Skill `minimax-con-arquitecto-claude` en `~/.config-claude`. Rama `feature/deepseek-critica-plan` (worktree `/tmp/ai-worktrees/config-claude-deepseek`), merge `3db1936` en `main` (17:27 Chile). Plan sellado v3: `.superpowers/minimax/deepseek-critica-plan/plan.md`; correcciones: `reporte.md`. 11 rondas de revisión; la última (revision-11): **APROBADO**.

## Qué se pidió
Sumar una segunda mirada barata al plan antes de sellarlo: DeepSeek (`deepseek-v4-pro`, con razonamiento) lo critica en `sellar` y en un comando `criticar <slug>`.

## Diagnóstico (plan v3)
- Integración en `scripts/deepseek.sh` (~577 líneas nuevas); `criticar` se despacha en `scripts/claude-arquitecto.sh`; `ARQ_CRITICA_PLAN` se limita a `sellar`.
- Fallos que las revisiones fueron cerrando: veredicto aceptado en medio del texto (inyección), caché que no veía cambios fuera del fragmento enviado, redacción de correos sin test, secretos pegados en el plan que viajaban al tercero, conteo de tests desfasado (22, 31, 33 reales) y documentación que describía la política insegura (`SKILL.md`).

## Qué se cambió (5 archivos, +1171 -4)
`SKILL.md`, `claude-arquitecto.sh`, `deepseek.sh` (nuevo), `tests/aislar.bash`, `tests/critica-deepseek.bats` (nuevo, 33 tests).
- **Veto municipal:** `_deepseek_permitido` bloquea repos municipales; solo `ARQ_DEEPSEEK_MUNI=1` lo levanta.
- **Clave:** `~/.config/deepseek/arquitecto-api.key` modo 0600, entregada solo con `curl -K <(...)`; nunca en argv, estado ni repo.
- **Redacción:** RUT y correos tapados antes de enviar; solo archivos rastreados, regulares y permitidos.
- **Freno de secretos:** `_deepseek_detectar_secreto` aborta sin llamar a la red (llaves privadas, tokens conocidos, credenciales en URL, asignaciones con nombre de secreto); informa patrón y línea, nunca el valor.
- **Caché por huella:** plan + modelo + contexto + hash completo de cada archivo citado (el hash no sale hacia el tercero).
- **Veredicto:** solo la última línea no vacía (`CRITICA: OK` / `CRITICA: OBJECIONES`) autoriza; sin veredicto o con texto posterior falla cerrado como objeción.

## Verificación
- Todo con `verificar.sh`, códigos reales en `verificacion.txt`: `bats critica-deepseek.bats` completo exit 0 (`1..33`, todas `ok`), shellcheck exit 0, comparación con `main` sin fallos nuevos, `red-team-fuzzer` y `universal-pattern-detector` exit 0 (0 alto).
- Prueba real (`.superpowers/minimax/prueba-deepseek/critica-plan.md`): crítica útil (3 objeciones concretas, p. ej. un filtro `-f` que arrastraba un test de `sellar` a la Tarea 1 y un conteo de tests mal sumado). Costo: **~8 min y ~45 k tokens por plan**.

## Estado
Mergeado en `~/.config-claude` main; vigente en las sesiones nuevas.

## Pendientes
- Es más permisivo/estricto según la regla del veredicto: vigilar falsos positivos del freno de secretos (un plan con credencial de ejemplo verosímil aborta la crítica).
- Un plan pesa ~45 k tokens y 8 min: valorar si `sellar` debe llamarla siempre o solo en tareas grandes.
- Recordar (memoria): tras construir, comprobar que el constructor no tocó la skill.
