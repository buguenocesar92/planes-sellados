# Plan critica-gemini-3: t4 al orden nuevo y evidencia desde cero (sin bloques cortados)

Worktree: `/home/cesar/ai-worktrees/config-claude-critica-gemini`, rama `feature/critica-gemini`, sacada de `62dd3cb`.
Reemplaza a `critica-gemini-2`: su verificación de `respaldo.bats` por `carga-segura` quedó cortada (el tope de 10
minutos de la herramienta Bash del constructor; causa raíz hallada por dev-8a, 2-dic) y su plan no permitía actualizar
`t4`, que busca en `SKILL.md` el orden viejo. El código ya está commiteado y **se conserva**: `4623a28`, `e34181d`,
`35b523d` (slug `critica-gemini`) y `901d4f4`, `4d20353`, `3ee1763` (slug `critica-gemini-2`). Sus criterios siguen
vigentes por referencia: `.superpowers/minimax/critica-gemini/plan.md` y `.superpowers/minimax/critica-gemini-2/plan.md`.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/tests/criticos.bats` (test `t4`): exige
  `## Crítica del plan (deepseek → copilot → gemini → opus)` y la fila de tabla `` `ARQ_CRITICOS` | `deepseek,copilot,gemini,opus` ``,
  que con el orden acordado (`gemini,copilot,deepseek,opus`, plan `critica-gemini-2`) ya no son ciertas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: dos líneas de un test y evidencia.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/tests/criticos.bats` (solo las dos líneas de la
  Tarea 1) y, si el test lo exige, `skills/minimax-con-arquitecto-claude/SKILL.md` (solo el encabezado y la fila de
  `ARQ_CRITICOS`).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh` en cualquier forma;
  push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite
  completa de `tests/`; subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar
  procesos ajenos.
- Toda verificación con `bash $S/verificar.sh critica-gemini-3 <N|final> [--rojo] '<comando exacto de este plan>'`.
  Si una verificación se corta, **no** se vuelve a correr encima: se escribe `bloqueo.md` y se termina.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: t4 con el orden nuevo

En `t4` de `criticos.bats`, exactamente dos reemplazos y nada más:
- `grep -qx '## Crítica del plan (deepseek → copilot → gemini → opus)' "$f"` →
  `grep -qx '## Crítica del plan (gemini → copilot → deepseek → opus)' "$f"`
- `` grep -qE '^\| `ARQ_CRITICOS` \| `deepseek,copilot,gemini,opus` \|' "$f" `` →
  `` grep -qE '^\| `ARQ_CRITICOS` \| `gemini,copilot,deepseek,opus` \|' "$f" ``

Si `SKILL.md` no tiene ya ese encabezado y esa fila, se ajustan (solo esas dos líneas).

**Verificación:**
- Verde: `bash $S/verificar.sh critica-gemini-3 1 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats'` sale 0.

## Tarea 2: evidencia de todo lo heredado

**Verificación:**
- Verde: `bash $S/verificar.sh critica-gemini-3 2 'bats skills/minimax-con-arquitecto-claude/tests/calidad.bats skills/minimax-con-arquitecto-claude/tests/raiz-por-partes.bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats && ! grep -n "se sella igual con .AVISO" skills/minimax-con-arquitecto-claude/SKILL.md && grep -q "gemini → copilot → deepseek → opus" skills/minimax-con-arquitecto-claude/SKILL.md'` sale 0.
- Verde: `bash $S/verificar.sh critica-gemini-3 2 'bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'` sale 0
  (un solo archivo, sin `carga-segura`: la cola es lo que cortaba la verificación).

## Verificación final

- `bash $S/verificar.sh critica-gemini-3 final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/*.sh'`
- `bash $S/verificar.sh critica-gemini-3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh critica-gemini-3 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh critica-gemini-3 final 'test -z "$(git diff --name-only 62dd3cb..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/criticos\.sh|scripts/claude-arquitecto\.sh|tests/criticos\.bats|tests/critica-deepseek\.bats|tests/aislar\.bash|SKILL\.md)")"'`

## Fuera de alcance

- Cambiar código de `criticos.sh` o `claude-arquitecto.sh` (ya construido en los slugs anteriores).
- La suite completa y la instalación en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
