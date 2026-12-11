# Plan r4: data-py-typespec-real, verificación del detector que sí se puede cumplir

## Diagnóstico

El r3 sellado (`../data-py-typespec-real-r3/plan.md`, «Verificación final», segundo comando) exige «N ≥ 1 archivos analizados» de `universal-pattern-detector` también para `.github/workflows/data-py.yml`. Eso no se puede cumplir: la herramienta no tiene analizador de YAML.
- `EXTENSIONES_SOPORTADAS` (`/usr/local/bin/universal-pattern-detector:1586`) no incluye `.yml`.
- El filtro de la línea 1789 también se aplica a un archivo explícito.

Lo documenta `../data-py-typespec-real-r3/bloqueo.md`, y la salida real quedó en `../data-py-typespec-real-r3/verificacion.txt`: «Alcance: archivo · 0 archivos analizados». El error es del plan, no del código, y este r4 lo corrige.

Todo lo demás del r3 salió en verde y la auditoría a)-e) del carril salió limpia. **El código no cambia**: 413480bc, 43246688 y 0b9c91af quedan como están, y este r4 solo produce evidencia, sin commits.

El workflow lo cubre `red-team-fuzzer .`, que no filtra por extensión. Su salida real fue «Alcance: diff contra c4830398d8a9 · 2 archivos analizados», y esos dos archivos son el workflow y el test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es solo evidencia.

## Corrección del r4 (11-dic-2026)

Este carril se construyó el 4-dic sobre un worktree con `HEAD` en `0b9c91af`. Después, el merge de
`origin/develop` movió la rama `ci/data-py-typespec-real` (de `0b9c91af` a `72564fce`) y el árbol
del worktree dejó de coincidir con el plan: la revisión 2 lo señaló («El árbol real no coincide con
el plan: `HEAD` es `52361780`, no `0b9c91af`»). El código nunca estuvo en discusión.

Tres correcciones, y ninguna toca el código:

1. **El árbol**: el worktree queda en el checkout **detached** de `0b9c91af`, la sha del carril.
   La rama publicada `ci/data-py-typespec-real` **no se toca**: sigue en `72564fce`, que es lo que
   el PR #214 ve en GitHub. `git checkout --detach 0b9c91af` deja `HEAD` en la sha sellada y el
   `git diff --name-only c4830398 HEAD` con solo los dos archivos del carril.
2. **El locale**: el plan espera el orden por bytes (`.github/…` antes que `data-py/…`) y el host
   tiene `LANG=es_ES.UTF-8`, colación que ignora la puntuación y pone `data-py` primero.
   `LC_ALL=C` como prefijo no sirve (`LC_ALL=C git diff … | sort` solo alcanza al `git`): hay que
   **exportar** `LC_ALL=C` en el entorno con el que se invoca `verificar.sh`. La cadena del
   comando queda byte a byte igual que la del plan; lo que cambia es el entorno.
3. **La base del sellado**: se sella con `HEAD` en `c4830398`, la base del carril completo, para
   que la revisión vea el diff de los tres commits (`413480bc`, `43246688`, `0b9c91af`) y no un
   diff vacío.

La evidencia del 4-dic queda en `verificacion.txt` como historial (es de solo anexar). Este r4
anexa una corrida nueva, contra el árbol actual.

## Entorno

- `export LC_ALL=C` **antes** de cada `verificar.sh` (ver «Corrección del r4», punto 2).

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- El constructor no usa docker, gh, push ni red, y no edita ningún archivo rastreado.
- `UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci` en cada `uv run`. NO crees `data-py/.venv`.

## Tarea 1: el árbol es el del r3

- `bash $S/verificar.sh data-py-typespec-real-r4 1 'test "$(git rev-parse HEAD)" = "$(git rev-parse 0b9c91af)" && test "$(git rev-parse 413480bc:data-py/tests/test_requerimientos_tsp.py)" = "$(git hash-object data-py/tests/test_requerimientos_tsp.py)" && test "$(git diff --name-only c4830398 HEAD | sort | paste -sd,)" = ".github/workflows/data-py.yml,data-py/tests/test_requerimientos_tsp.py"'` → exit 0.

## Verificación final

1. El detector sobre el test de Python analiza exactamente ese archivo:
   `bash $S/verificar.sh data-py-typespec-real-r4 final 'f=data-py/tests/test_requerimientos_tsp.py; out="$(universal-pattern-detector --with-semgrep "$f" 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^Objetivo: .*/$f$" && printf "%s\n" "$out" | command grep -qE "· 1 archivos analizados" && printf "%s\n" "$out" | command grep -qE "^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$"'` → exit 0.
2. El workflow lo analiza `red-team-fuzzer` sobre el diff, con los dos archivos:
   `bash $S/verificar.sh data-py-typespec-real-r4 final 'out="$(red-team-fuzzer --base c4830398d8a9238a0f9fe715433cd333b75c7e09 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "diff contra c4830398[0-9a-f]* · 2 archivos analizados" && printf "%s\n" "$out" | command grep -qE "^Hallazgos: 0 ALTO, 0 MEDIO$"'` → exit 0.
3. `actionlint` y la política de workflows sobre el workflow:
   `bash $S/verificar.sh data-py-typespec-real-r4 final 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'` → exit 0.
4. `bash $S/verificar.sh data-py-typespec-real-r4 final 'test -z "$(git status --short --untracked-files=all)"'` → exit 0.
5. (Solo arquitecto, paso 2 de «Solo arquitecto») El run `pull_request` de Data PY en el `HEAD`
   sellado, con success y el job «Tests, tipos y seguridad del motor de datos» en `pass`:
   `bash $S/verificar.sh data-py-typespec-real-r4 final 'R=Hefesto-spa/hefesto-scaffold; h="$(git rev-parse HEAD)"; id="$(gh run list -R $R --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --json databaseId,headSha,status,conclusion -q ".[] | select(.headSha==\"$h\" and .status==\"completed\" and .conclusion==\"success\") | .databaseId" | head -1)"; test -n "$id" && test "$(gh api repos/$R/actions/runs/$id/jobs -q ".jobs[] | select(.name==\"Tests, tipos y seguridad del motor de datos\") | .labels | join(\",\")")" = ubuntu-24.04 && log="$(gh run view "$id" -R $R --log)" && printf "%s\n" "$log" | command grep -qE "PASSED tests/test_requerimientos_tsp\.py::test_compila_con_typespec_real" && printf "%s\n" "$log" | command grep -qE "PASSED tests/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila" && ! printf "%s\n" "$log" | command grep -qE "(SKIPPED|FAILED) .*tests/test_requerimientos_tsp\.py"'` → exit 0.

Si un resultado difiere del esperado, NO cambies el patrón: escribe bloqueo.md con la salida y PARA.

## Solo arquitecto (el constructor NO corre esto)

Son los pasos 0, 1 y 2 de «Solo arquitecto» del r3, sin cambios, registrados con el slug `data-py-typespec-real-r4`: push sin `--force`, final estricto con el job «Tests, tipos y seguridad del motor de datos» en `pass` y run `pull_request` de Data PY en el HEAD, con success, `ubuntu-24.04` y los PASSED por ruta.

El paso 2 ya está registrado (verificación final 5): el run `47265693971` del `HEAD` sellado `0b9c91af` está en `success`. **Este carril no hace push, PR ni merge.**

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código o el detector.
- La evidencia del r3: queda tal cual, rojo incluido.
- La rama publicada `ci/data-py-typespec-real`: no se reescribe ni se empuja.

## Crítica previa al sellado

agy sin sesión, 4-dic: excepción de Brain. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex-20261204T011219.md`: «CRITICA: OBJECIONES». Se aceptan las 3 objeciones: `--base` explícito en `red-team-fuzzer`, y cero hallazgos en ambos escáneres (los formatos están comprobados en `../data-py-typespec-real-r3/verificacion.txt:87,95`).

11-dic: no hay crítico disponible en ninguna casa, comprobado hoy:
- `copilot`: sin créditos (la cuenta `buguenocesar92` no tiene cuota para hoy).
- `deepseek`: 402, sin saldo (y vetado en repos municipales).
- `opus`: no se llama desde una sesión MiniMax.
- Antigravity directo (`agy2` y `agy`, con `--model gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`): los dos respondieron `429 Individual quota reached. Resets in 52h34m` (cuota agotada en las dos cuentas).

Por eso este sellado va con `ARQ_CRITICA_PLAN=0` y el porqué queda escrito acá, como autorizó César. La crítica de Codex del 4-dic sigue siendo la vigente: el plan no cambió de forma, solo corrige el árbol, el locale y la base.

## Datos de cliente: no

PLAN_LISTO
