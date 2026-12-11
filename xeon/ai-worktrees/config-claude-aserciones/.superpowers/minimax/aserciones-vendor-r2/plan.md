# Plan aserciones-vendor-r2: misma entrega, evidencia desde cero y coherente con la compuerta instalada

Worktree: `/home/cesar/ai-worktrees/config-claude-aserciones`, rama `feature/sin-evidencia-aserciones`, sobre
`6d42574`. El código ya está construido y **se conserva**: `b02a9c8` (tests, rojo registrado en el slug
`aserciones-vendor`), `1ab0c1f` (verificar.sh) y `6d42574` (SKILL.md). Sus criterios siguen vigentes por referencia en
`.superpowers/minimax/aserciones-vendor/plan.md`.

Motivo (revisión 1 de Codex): aquel plan declaraba `## Sin universal-pattern-detector`, pero la compuerta **instalada**
(e24892b) todavía no conoce esa declaración (vive en `compuerta-sin-detector`, sin instalar) y exige el detector con
salida 0. El arquitecto lo corrió para pasar la compuerta y Codex, con razón, lo marcó como fuera del plan. Este plan lo
pide explícitamente: con el `verificar.sh` instalado sale 0 aunque analiza 0 archivos; **no es evidencia de calidad**,
solo satisface la compuerta instalada hasta que se instale `compuerta-sin-detector`.

## Datos de cliente: no

## Diagnóstico

- Ver `.superpowers/minimax/aserciones-vendor/plan.md` (sin cambios de código en este slug).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: solo evidencia.

## Reglas para el constructor

- Solo este worktree. **No se cambia ningún archivo versionado**: solo se registran las verificaciones de abajo.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commits;
  editar `verificacion.txt` a mano o con `tee`/`>>`; docker; subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar
  `~/.config-claude`; inspeccionar procesos ajenos; correr verificaciones que este plan no pide. Si una verificación se
  corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh aserciones-vendor-r2 <N|final> '<comando exacto de este plan>'`.

## Tarea 1: suite completa

**Verificación:**
- Verde: `bash $S/verificar.sh aserciones-vendor-r2 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aserciones-vendor-r2 -- bats skills/minimax-con-arquitecto-claude/tests/'` sale 0.

## Tarea 2: SKILL.md

**Verificación:**
- Verde: `bash $S/verificar.sh aserciones-vendor-r2 2 'grep -qF "0 assertions" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "vendor/" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "67" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh aserciones-vendor-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aserciones-vendor-r2 final 'universal-pattern-detector --with-semgrep .'` (exigido por la
  compuerta instalada; analiza 0 archivos sobre este diff: no es evidencia de calidad)
- `bash $S/verificar.sh aserciones-vendor-r2 final 'test -z "$(git diff --name-only b184941..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-aserciones-vendor\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Cambios de código.
- Instalar `compuerta-sin-detector` (Brain, con aprobación de César).

PLAN_LISTO
