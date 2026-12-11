cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-07T01:07:15-03:00 plan sha256=2ecaa9b463dcacb3 HEAD=f74ca1e
---
Revisión completada sobre [plan.md](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md) frente a HEAD (`f74ca1e`) en [bin/copilot-worker](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/bin/copilot-worker), [comun.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/comun.sh), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh), [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/criticos.sh), [claude-arquitecto.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh), [arquitecto-sesion.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/hooks/arquitecto-sesion.sh), [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/SKILL.md) y la suite de tests del skill y de `bin/tests/`.

## FONDO

Sin objeciones de fondo. El diseño, los fragmentos literales (`jq` 1.8.1 verificado, `shellcheck` limpio, `set -euo pipefail`, sin `while read < <(...)`, sin SIGPIPE), el orden de dependencias entre Tarea 1 y Tarea 2, los comandos de verificación (rojo, verde, `shellcheck`, regresiones y escáneres finales) y los controles de seguridad (`MUNI_REAL` y `GH_CONFIG_PERSONAL2` fijos, `env -u GH_CONFIG_DIR` / `unset GH_CONFIG_DIR`, `core.fsmonitor=`, `realpath -m`, compuerta `COPILOT_CUENTA2_HABILITADA=1` cerrada por defecto en arnés y worker, filtrado de eventos JSON excluyendo `assistant.*`/`tool.*`/`user.*`, validación estricta en `copilot_lectura` y `arquitecto-sesion.sh`, y regresión `cpc25` de máscaras) son consistentes con el código base.

## FORMA

1. **Rango de líneas desfasado para la rama `copilot)` de `consultar`** — [plan.md:168](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L168)
   - El plan cita `(líneas 979-1014)` en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L998-L1033), pero `979-997` pertenecen a la rama `minimax)` y la rama `copilot)` ocupa `998-1033` (como el propio plan cita en las líneas 13, 20, 171 y 172).
   - **Arreglo concreto:** reemplazar `(líneas 979-1014)` por `(líneas 998-1033)` en `plan.md:168`.

2. **Números de línea desfasados para `rm -rf -- "$sub"` en `_critico_copilot`** — [plan.md:185](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L185)
   - El plan cita `(hoy :374, :377, :381)` en [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L374-L385), pero en HEAD los tres `rm -rf -- "$sub"` de las ramas de clasificación están en `:374`, `:380` y `:384` (`:377` es `if [[ $rc -eq 3 ]]` y `:381` es `return 6`).
   - **Arreglo concreto:** reemplazar `(hoy :374, :377, :381)` por `(hoy :374, :380, :384)` en `plan.md:185`.

3. **Número de línea desfasado del `if` en `_accion_estado`** — [plan.md:199](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L199)
   - El plan cita `(líneas 914-915)` y «como `elif` del `if` de la línea 915» en [claude-arquitecto.sh](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh#L914-L925), pero la línea 915 es `epoch="$(cat "$archivo" 2>/dev/null)" || continue` y el `if [[ "$epoch" =~ ^[0-9]{1,12}$ ]]` está en la línea `916` (bloque `916-925`).
   - **Arreglo concreto:** actualizar la cita a `(líneas 916-925)` y «como `elif` del `if` de la línea 916» en `plan.md:199`.

4. **`cw10` no distingue `ENTIDAD=muni` de `ENTIDAD=""`** — [plan.md:112](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L112)
   - `cw10` prueba `COPILOT_CUENTA=buguenocesar92` en el worktree municipal bajo `personal/wt` verificando solo `[ "$status" -eq 5 ]` y ausencia de `auth token` en `gh.log`. Como tanto `ENTIDAD=muni` ([copilot-worker:80-81](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/bin/copilot-worker#L80-L81)) como `ENTIDAD=""` ([copilot-worker:71-72](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/bin/copilot-worker#L71-L72)) salen 5 sin pedir token, el test no demuestra que ganó `muni` frente a entidad vacía (aunque el bloque literal de `plan.md:67-76` sí lo fija).
   - **Arreglo concreto:** agregar `[[ "$output" == *"repo municipal"* ]]` en `cw10` (y opcionalmente una corrida en el mismo worktree sin `COPILOT_CUENTA` verificando `grep -q 'gh auth token --user muni-graneros ' "$BATS_TEST_TMPDIR/gh.log"`).

5. **Aclaraciones menores en mocks de tests (`eco`, `cpc20`/`cpc24`, `cpc23`)** — [plan.md:96](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L96), [plan.md:213](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L213), [plan.md:251](file:///home/cesar/ai-worktrees/config-claude-copilot-cuentas/.superpowers/minimax/copilot-cuota-por-cuenta/plan.md#L251)
   - `plan.md:96` (`eco`): conviene explicitar que los tres eventos JSON se imprimen en **tres líneas separadas (JSONL)**; si se imprimieran en una sola línea, `fromjson` fallaría y `jq` emitiría la línea cruda disparando un falso 402 en `cw7`.
   - `plan.md:213`: al enumerar los mocks que siguen la construcción de `cpc1`, incluir también `cpc20` y `cpc24` (la segunda parte de `cpc24` lee `$HOME/mockout/copilot-cuentas`).
   - `plan.md:251` (`cpc23`): escribir explícitamente `COPILOT_TIMEOUT=1 run bash "$ARQ" criticar demo` (o `export COPILOT_TIMEOUT=1`) para que no quede sin exportar hacia `bin/copilot-worker`.

CRITICA: OK
--- rc=0
