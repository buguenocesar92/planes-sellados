# xrc-release-030-r2 — cierre de los CAMBIOS de la revisión 1 de xrc-release-030

## Objetivo

La revisión 1 (Opus) de `xrc-release-030` aprobó el código de la Tarea 2 (`c474a4c`, `cedc197`, rama
`fix/xrc-cd-guarda-reinstalar`, PR #9 a `develop`) y pidió tres cambios. Este rN los cierra y nada más. Parte del
estado ya commiteado: rama `fix/xrc-cd-guarda-reinstalar` en `cedc197`. La base de revisión es `cedc197`.

## Diagnóstico (verificado en `cedc197`)

- CAMBIO 1: `CHANGELOG.md:5` dice `## Sin liberar (en `develop`)`; no hay encabezado `0.3.0`, aunque `pyproject.toml:3`
  y `src/xeon_rc/__init__.py:1` ya dicen `0.3.0`. Faltan líneas para PR #3 (Python fijado), PR #4 (vigilancia del bot y
  tope de reinicios), PR #5 (traspaso probado contra tmux real) y la guarda de reinstalación (PR #9). Las líneas
  existentes `:7-14` se conservan.
- La fecha `2026-12-10` del encabezado es la prevista para la fusión del PR #7 (Cierre B). Antes de `gh pr merge 7`,
  si `date +%F` ≠ `2026-12-10`, el arquitecto abre un PR de una línea a `develop` que cambia la fecha del encabezado
  `0.3.0` y repite el paso 1 del Cierre B (`CHANGELOG.md:3`: «solo lo fusionado en `develop` o liberado»).
- Atribución de PR, comprobada con `git log --merges --oneline 69497aa..f30621c`: `8eee85d` PR #4
  (`feature/rc-cd-vigila-bot`), `897ba6d` PR #5 (`feature/rc-traspaso-prueba`), `fd253a8` PR #3
  (`feature/rc-venv-python`), `c977a09` PR #6 (`docs/dev-45-al-dia-20261130`), `f30621c` PR #8
  (`bugfix/xrc-traspaso-seguro`). PR #9 es `fix/xrc-cd-guarda-reinstalar`.
- CAMBIO 2: la verificación final de `xrc-release-030` incluía `uv run ruff format --check .`, que la crítica añadió y
  que `ci.yml:64-76` no ejecuta; falla con 43 archivos ya sin formatear en `develop` f30621c (no vienen de este
  release). Decisión del arquitecto (opción b de la revisión): la verificación final queda igual a `ci.yml`, sin
  `ruff format --check`. Reformatear 43 archivos queda fuera de alcance.
- CAMBIO 3: hecho por el arquitecto: rama publicada (`cedc197`) y PR #9 a `develop`, registrado en `verificacion.txt`
  de `xrc-release-030` (tarea 2). Se vuelve a registrar aquí en la Tarea 2.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? No: es una entrada de CHANGELOG y un ajuste del comando de verificación.

## Tarea 1 — CHANGELOG 0.3.0

En la rama `fix/xrc-cd-guarda-reinstalar` (worktree `/home/cesar/ai-worktrees/xrc-release-030`):
- reemplazar la línea 5 por `## 0.3.0 (2026-12-10)`; conservar la línea 6 en blanco;
- insertar entre la línea 6 y la actual línea 7 (`- Traspaso de cuenta: solo toca…`), sin línea en blanco entre los
  bloques, exactamente estas cinco líneas:

```
- Python del venv fijado en 3.12 gestionado por `uv`; `install.sh` falla si el venv no importa `xeon_rc` (PR #3).
- El CD vigila el bot en cada corrida (venv y unidad), avisa una vez por caída y reinstala; la unidad del bot limita
  sus reinicios con `StartLimitIntervalSec`/`StartLimitBurst` (PR #4).
- Traspaso de cuenta probado contra un tmux real con socket aislado; versión 0.3.0 (PR #5).
- El CD no reinstala el bot si la copia tiene cambios, no está en `main` o no desciende de `origin/main`: avisa una
  vez y sale con error (PR #9).
```

- en la entrada existente del traspaso, cambiar `(auditoría 2026-12-01, XRC-1 y XRC-2).` por
  `(auditoría 2026-12-01, XRC-1 y XRC-2; PR #8).`;
- en la línea existente de documentación, cambiar `` `docs/PENDIENTE.md`. `` (final de línea) por
  `` `docs/PENDIENTE.md` (PR #6). ``;
- ninguna otra línea cambia.

Rojo: `bash $S/verificar.sh xrc-release-030-r2 1 --rojo "grep -qE '^## 0\.3\.0 \(2026-12-10\)' CHANGELOG.md && grep -q '(PR #9)' CHANGELOG.md"`
Verde: `bash $S/verificar.sh xrc-release-030-r2 1 "grep -qE '^## 0\.3\.0 \(2026-12-10\)' CHANGELOG.md && grep -q '(PR #3)' CHANGELOG.md && grep -q '(PR #4)' CHANGELOG.md && grep -q '(PR #5)' CHANGELOG.md && grep -q '(PR #9)' CHANGELOG.md && grep -q 'XRC-2; PR #8)' CHANGELOG.md && grep -q 'PENDIENTE.md. (PR #6)' CHANGELOG.md && ! grep -q 'Sin liberar' CHANGELOG.md && grep -q 'TRASPASO_ROOTS' CHANGELOG.md && grep -qE '^## 0\.2\.0' CHANGELOG.md && test -n \"\$(git rev-parse -q --verify cedc197)\" && ! git diff cedc197 -- CHANGELOG.md | grep -nE '^\+.*([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}|/home/[a-z]|ghp_|github_pat_|[0-9]{8,10}:[A-Za-z0-9_-]{30,}|Dev/muni/)' && test \"\$(git diff -U0 cedc197 -- CHANGELOG.md | grep -vE '^--- (a/|/dev/null)' | grep -c '^-')\" -eq 3 && test \"\$(git diff -U0 cedc197 -- CHANGELOG.md | grep -vE '^\+\+\+ (b/|/dev/null)' | grep -c '^\+')\" -eq 8 && awk '/^## 0\.3\.0/{a=NR} /\(PR #3\)/{b=NR} /\(PR #9\)/{c=NR} /^- Traspaso de cuenta: solo toca/{d=NR} /^## 0\.2\.0/{e=NR} END{exit !(a<b && b<c && c<d && d<e)}' CHANGELOG.md && test -z \"\$(sed -n 6p CHANGELOG.md)\" && sed -n 7p CHANGELOG.md | grep -qF -- '- Python del venv fijado en 3.12 gestionado por' && sed -n 7p CHANGELOG.md | grep -qF 'falla si el venv no importa' && sed -n 8p CHANGELOG.md | grep -qF -- '- El CD vigila el bot en cada corrida (venv y unidad), avisa una vez por caída y reinstala; la unidad del bot limita' && sed -n 9p CHANGELOG.md | grep -qF 'StartLimitBurst' && sed -n 10p CHANGELOG.md | grep -qxF -- '- Traspaso de cuenta probado contra un tmux real con socket aislado; versión 0.3.0 (PR #5).' && sed -n 11p CHANGELOG.md | grep -qF -- '- El CD no reinstala el bot si la copia tiene cambios, no está en' && sed -n 12p CHANGELOG.md | grep -qxF '  vez y sale con error (PR #9).' && sed -n 13p CHANGELOG.md | grep -qF -- '- Traspaso de cuenta: solo toca'"`
(3 borradas: encabezado viejo, fin de la entrada del traspaso y la línea de documentación `- Documentación al día…`, que en el diff aparece como `-- …` y sí se cuenta; añadidas: encabezado, las 5
líneas físicas del bloque y las 2 líneas modificadas).
Commit: `git -C /home/cesar/ai-worktrees/xrc-release-030 commit --only -m "docs(changelog): entrada 0.3.0 con los cambios del release" -- CHANGELOG.md`

## Tarea 2 — evidencia de publicación

La corre el constructor después del commit de la Tarea 1 y sin push; el SHA remoto esperado es `cedc197`:
`bash $S/verificar.sh xrc-release-030-r2 2 'r=$(git ls-remote --exit-code origin refs/heads/fix/xrc-cd-guarda-reinstalar | cut -f1) && test "$r" = "$(git rev-parse cedc197)" && gh pr list -R buguenocesar92/xeon-rc-orchestrator --state all --head fix/xrc-cd-guarda-reinstalar --json number,baseRefName,state --jq ".[] | select(.number==9) | \"\(.baseRefName) \(.state)\"" | grep -qx "develop OPEN"'`

## Verificación final

`command -v tmux >/dev/null || { echo 'falta tmux'; false; } && uv sync --frozen && out=$(mktemp) && { PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -rs -p no:cacheprovider >"$out"; rc=$?; cat "$out"; test $rc -eq 0 && ! grep -qiE '\bskipped\b' "$out"; } && uv run ruff check . && { ok=1; for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f" || { echo "sintaxis: $f"; ok=0; }; done; test "$ok" = 1; } && { command -v shellcheck >/dev/null || { echo 'falta shellcheck'; false; }; } && shellcheck install.sh scripts/*.sh termux/*.sh`
(los pasos de `.github/workflows/ci.yml:64-76`; el CI de GitHub no corre por la facturación de Actions de la cuenta
y el runner del Xeon apagado; César aceptó la suite local como evidencia.)

## Revisión

`ARQ_COMPUERTA_ENTREGA=0 CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude ARQ_REPLAN_AUTO=0 bash $S/claude-arquitecto.sh revisar xrc-release-030-r2`

## Cierre (arquitecto)

Con salida 0 de `revisar` y antes del Cierre A de `xrc-release-030`:
`git push origin fix/xrc-cd-guarda-reinstalar && test "$(git ls-remote origin refs/heads/fix/xrc-cd-guarda-reinstalar | cut -f1)" = "$(git rev-parse HEAD)"`;
el `--match-head-commit` del merge del PR #9 usa ese HEAD (el commit del CHANGELOG), no `cedc197`.

Revisor Opus a propósito: César ordenó el 10-dic que todo el cierre de PR de esta cuenta se revise con Opus
(`ARQUITECTO_CADENA=claude`), y así se mantiene la misma casa que la revisión 1.

## Sellado forzado (César, 10-dic)

Tras 5 rondas de crítica Opus solo quedaron objeciones menores (redacción de una entrada y la cadena de revisión),
incorporadas o justificadas arriba; se sella con `ARQ_CRITICA_PLAN=0` según el brief del 10-dic.

## Reglas de trabajo

- Sin Docker. No cambies `CARGA_MAX_*`. No toques el checkout principal `~/Dev/personal/xeon-rc-orchestrator`.
- Sin push, PR ni merge (los hace el arquitecto). Solo se toca `CHANGELOG.md`.

## Fuera de alcance

- Reformatear con `ruff format` (43 archivos previos al release).
- Cualquier cambio de código; el Cierre A/B de `xrc-release-030` (lo hace el arquitecto tras aprobar este rN).

PLAN_LISTO
