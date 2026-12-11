# Plan: po-umbrales-propuesta (patron-oportuno, PR #12): umbrales de Python de la propuesta original, aprobados por César

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `patron-oportuno`. Worktree
`/home/cesar/ai-worktrees/patron-oportuno-umbrales-python`, rama local `feature/po-calibracion-lenguaje-r2`. Se publica
como fast-forward en `feature/po-calibracion-lenguaje`, la rama del PR #12 (→ `develop`). Base de sellado
`12cc24d` (HEAD), con develop (2c47d16, PR #17) integrado sin conflictos en f2b7761.

## Datos de cliente: no

## Diagnóstico

- César decidió (6-dic, vía dev-8e) usar los umbrales de **la propuesta original del PR #12**, y no 40/10. Esa propuesta
  ya está implementada en la cabeza del PR y queda en una sola constante:
  - `src/patron_oportuno/reglas.py:50-54`: `UMBRALES_POR_LENGUAJE["python"] = {"frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True}`;
  - PHP (`{}`) y TypeScript (`{}`, hereda PHP) no cambian.
- El plan anterior (`po-umbrales-python`, 40/10) queda **reemplazado**. Su único commit útil, `12cc24d`, se conserva:
  saca `.superpowers/minimax/po-calibracion-lenguaje/` del índice, y eso no va en PRs. Lo demás de ese plan (medición de
  CC, la regla 40/10) se descartó sin commit; el diff parcial quedó respaldado fuera del repo.
- Medición final de Python con la propuesta (`docs/medicion/patron-oportuno-python.md`, la versión que versiona el PR):
  - exactitud 0.7833 y sobreingeniería 0.05;
  - Extract Method: TP 7, FP 3, FN 5, precisión 0.7 y recall 0.5833.

  En develop hoy: exactitud 0.65 y sobreingeniería 0.15.
- No hay código nuevo que construir: este slug es **solo evidencia** sobre el PR completo (`2c47d16..HEAD`), igual que
  en una revisión final.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: no hay cambio de código.

## Restricciones del constructor

No hay constructor. Si una verificación falla, no se arregla aquí: va a un slug nuevo con base en `12cc24d`.

## Tarea 1: sin cambios; cabeza correcta, árbol limpio, la constante es la propuesta

Verificación (salida 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta 1 'test "$(git rev-parse --short HEAD)" = 12cc24d && test -z "$(git status --porcelain)" && git merge-base --is-ancestor 2c47d165d4d0ed2b6125a32d97d7d1a95381ce51 HEAD && grep -qF "\"python\": {\"frag_entradas\": 6, \"frag_salidas\": 1, \"frag_sent\": 4, \"em_exigir_x2\": True}" src/patron_oportuno/reglas.py && test -z "$(git ls-files .superpowers/minimax/po-calibracion-lenguaje)"'`

## Verificación final

De a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta final '<cmd>'` → 0:
1. `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x .venv/bin/python`
2. `~/bin/carga-segura po12-suite -- bash -c '.venv/bin/python -m ruff check . && .venv/bin/python -m pytest -q -p no:cacheprovider'`
3. `actionlint`
4. `~/bin/carga-segura po12-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura po12-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="2c47d165d4d0ed2b6125a32d97d7d1a95381ce51..HEAD" .`
7. `test -z "$(git status --porcelain)" && test -z "$(git ls-files .superpowers)" && test "$(git log --format=%B 2c47d165d4d0ed2b6125a32d97d7d1a95381ce51..HEAD | grep -ciE "co-authored|anthropic|generated with")" = 0`

Remoto, después de publicar en `feature/po-calibracion-lenguaje` (salida 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/patron-oportuno --intervalo 120'`

## Fuera de alcance

- La regla 40/10 y la medición de CC: descartadas por decisión de César.
- La limitación de «empeorado» en `revision.py:392` (`po-revision-crece`, sin prioridad).
- Sacar el PR #12 de borrador y fusionarlo: lo decide el coordinador.

PLAN_LISTO
