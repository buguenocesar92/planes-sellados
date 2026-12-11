# Plan: po-umbrales-propuesta-r2 (patron-oportuno, PR #12): umbrales de Python de la propuesta original, aprobados por César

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
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta-r2 1 'test "$(git rev-parse HEAD)" = 12cc24da31bda6dd8e8de610d8a90eb208cdc146 && test -z "$(git status --porcelain)" && git merge-base --is-ancestor 2c47d165d4d0ed2b6125a32d97d7d1a95381ce51 HEAD && grep -qF "\"python\": {\"frag_entradas\": 6, \"frag_salidas\": 1, \"frag_sent\": 4, \"em_exigir_x2\": True}" src/patron_oportuno/reglas.py && test -z "$(git ls-files .superpowers/minimax/po-calibracion-lenguaje)"'`

## Verificación final

De a una y en orden, **todas** (también `actionlint` y `gitleaks`), cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta-r2 final '<cmd>'` → 0:
1. `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x .venv/bin/python`
2. `~/bin/carga-segura po12-suite -- env PO_FACTOR_TIEMPO=3 GIT_AUTHOR_NAME=ci GIT_AUTHOR_EMAIL=ci@localhost GIT_COMMITTER_NAME=ci GIT_COMMITTER_EMAIL=ci@localhost bash -c ".venv/bin/pip check && .venv/bin/ruff check src tests scripts && .venv/bin/pytest -q -p no:cacheprovider"` (mismo alcance que el CI, `ci.yml:21-34`; la paridad real de versiones la da el CI remoto, que instala desde `requirements-ci.txt` con hashes)
3. `actionlint`
4. `~/bin/carga-segura po12-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura po12-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="2c47d165d4d0ed2b6125a32d97d7d1a95381ce51..HEAD" .`
7. `d="$(mktemp -d)" && .venv/bin/python -m patron_oportuno.medir --casos corpus/casos-python.jsonl --raiz . --predictor patron-oportuno --json "$d/m.json" --md "$d/m.md" && diff <(grep -v "^- Fecha:" "$d/m.md") <(grep -v "^- Fecha:" docs/medicion/patron-oportuno-python.md) && grep -qxF -- "- Exactitud: 0.7833" docs/medicion/patron-oportuno-python.md && grep -qxF -- "- Sobreingeniería: 0.05" docs/medicion/patron-oportuno-python.md && grep -qF "| Extract Method | 7 | 3 | 5 | 12 | 0.7 |" docs/medicion/patron-oportuno-python.md && grep -qF "| 0.5833 |" docs/medicion/patron-oportuno-python.md`
8. `test -z "$(git status --porcelain)" && test -z "$(git ls-files .superpowers)" && msgs="$(git log --format=%B 2c47d165d4d0ed2b6125a32d97d7d1a95381ce51..HEAD)" && ! printf "%s\n" "$msgs" | grep -qiE "co-authored|anthropic|generated with"`

Publicación (la hace el arquitecto o el coordinador después de las finales; nunca con force):
`test "$(git remote get-url origin)" = git@github.com:Hefesto-spa/patron-oportuno.git && test "$(git remote get-url --push origin)" = git@github.com:Hefesto-spa/patron-oportuno.git && git fetch origin feature/po-calibracion-lenguaje && git merge-base --is-ancestor origin/feature/po-calibracion-lenguaje HEAD && GIT_SSH_COMMAND="ssh -o ServerAliveInterval=15" git push origin HEAD:feature/po-calibracion-lenguaje`
Si `merge-base` sale distinto de 0 (la rama del PR avanzó), no se empuja: se reporta al coordinador.

Remoto, después de publicar en `feature/po-calibracion-lenguaje` (salida 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" po-umbrales-propuesta-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/patron-oportuno --intervalo 120'`

## Respuesta a la crítica del r2 (6-dic)

1. Slug: **corregido**.
2. ruff: **incorporada**. `ruff check .` da 195 errores fuera del alcance del CI; la final usa el mismo alcance que
   `ci.yml:26` (`src tests scripts`), que hoy da «All checks passed!».
3. `PO_FACTOR_TIEMPO=3`: **incorporada**, igual que `ci.yml:30`.
4. Publicación: **incorporada**, como comando con comprobación de fast-forward.
5. Cifras de la medición: **incorporada** (final 7). Se comprueba que el documento versionado diga exactamente esas
   cifras; regenerarlas es trabajo del PR, no de este slug.
6. Cita de `reglas.py`: es el bloque 50-54 y el override está en la línea 52; la verificación usa `grep -F` sobre el
   texto. La Tarea 1 y la final 1 ya dieron 0 con el slug viejo y se repiten con r2.

## Respuesta a la crítica, ronda 3 (6-dic)

1. Medición: **incorporada** (final 7). Regenera la medición de Python con la cabeza actual, usando la misma invocación
   del plan `po-calibracion-lenguaje` (`plan.md:565`), y la compara con el documento versionado. El arquitecto la
   ensayó el 6-dic y salió IGUAL.
2. Paridad con el CI: el texto ahora dice «mismo alcance», y se agregan `pip check` y las variables `GIT_*` del CI.
3. `git log` que falla: **incorporada**, ahora con `msgs=… &&`.

## Respuesta a la crítica, ronda 4 (6-dic)

1. Comillas: la final 2 usa comillas dobles adentro. 2. La Tarea 1 compara el SHA completo.

## Respuesta a la crítica de otra casa, ronda 4 (Copilot 2, 9-dic)

1. La final 7 compara el informe **completo**, salvo la línea `- Fecha:`. El arquitecto lo ensayó el 9-dic: el
   regenerado solo difiere en la fecha. En el JSON solo difiere la clave `metadatos`.
2. Envoltorio: todas las finales van con `verificar.sh`, también `actionlint` y `gitleaks`.

## Respuesta a la crítica de otra casa, ronda 5 (Copilot 2, 9-dic)

1. Remoto: **incorporado**. Antes de `fetch` y `push` se comprueba que `origin`, tanto la URL de fetch como la de push, sea exactamente `git@github.com:Hefesto-spa/patron-oportuno.git`.

## Fuera de alcance

- La regla 40/10 y la medición de CC: descartadas por decisión de César.
- La limitación de «empeorado» en `revision.py:392` (`po-revision-crece`, sin prioridad).
- Sacar el PR #12 de borrador y fusionarlo: lo decide el coordinador.

PLAN_LISTO

> **Sellado con crítica externa:** `/home/cesar/ai-worktrees/patron-oportuno-umbrales-python/.superpowers/minimax/po-umbrales-propuesta-r2/critica-otra-casa.md` (Copilot cuenta 2, 2026-12-09, CRITICA: SIN_OBJECIONES), según la mecánica temporal autorizada por César vía dev-8e: `ARQ_CRITICA_PLAN=0` solo con crítica de otra casa sin objeciones de fondo.
