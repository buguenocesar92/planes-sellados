# Plan r3: data-py-typespec-real, evidencia exacta tras la crítica post hoc de Codex

## Diagnóstico

Codex hizo una crítica post hoc de `data-py-typespec-real-r2` (`../data-py-typespec-real-r2/critica-codex-20261203T161930.md`, sha256 del plan sellado registrado allí). El código ya está en 413480bc, 43246688 y 0b9c91af, y NO cambia: este r3 solo produce evidencia, sin commits.

Respuesta a sus 7 objeciones:
1. **No hay evidencia remota.** Es correcto, pero no es un defecto del plan: los pasos remotos son solo del arquitecto y quedaron en espera mientras Actions estuvo bloqueado. Se hacen aquí, en «Solo arquitecto», y exigen además un run `pull_request` con `headSha` = HEAD.
2. **El detector universal analizó 0 archivos.** Ahora corre sobre los dos archivos del carril y exige «N archivos analizados» con N ≥ 1.
3. **Los grep de PASSED aceptan otro test.** Ahora exigen la ruta `tests/test_requerimientos_tsp.py::` y fijan el test con su hash de blob contra 413480bc.
4. **«2 failed» es una subcadena.** Ahora se exige el resumen completo: `^2 failed, 19 deselected in `, `^2 passed, 19 deselected in ` o `^2 skipped, 19 deselected in `. El arquitecto lo comprobó antes de sellar: `2 failed, 19 deselected in 0.16s`.
5. **La limpieza ocultaba los archivos no rastreados.** Ahora se usa `--untracked-files=all`. El arquitecto comprobó que hoy sale vacío, porque `.superpowers/` está ignorado.
6. **El rojo sobrescribía el checkout.** Ahora se hace en un worktree temporal desechable, sin tocar el checkout de trabajo.
7. **Runner propio.** El `runs-on` de `data-py.yml:47` elige `self-hosted, xeon-ci` solo si `vars.RUNNER_CI == 'xeon'`. Tras la migración a la org Hefesto-spa, `gh variable list -R Hefesto-spa/hefesto-scaffold` sale vacío y el rerun 46840229906 corrió el job con la etiqueta `ubuntu-24.04`. Es un runner hosted, efímero y fuera del Xeon. El arquitecto lo vuelve a exigir en el final remoto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es solo evidencia.

## Entorno local (para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada comando que usa `uv run` lleva `UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci`. El venv ya existe: NO crees `data-py/.venv`.
- `schemas/typespec/node_modules` ya está instalado y lo ignora git.
- El constructor no usa docker, gh, push ni red. Los pasos de «Solo arquitecto» sí usan gh, push y red, y los corre solo el arquitecto.
- No edites ningún archivo rastreado del checkout de trabajo.

## Tarea 1: rojo en un worktree temporal, verde exacto en el checkout

Esta tarea no produce commit; la revisión la evalúa por `verificacion.txt`. `T=$HOME/ai-worktrees/tsp-rojo-r3`.

1. Si `$HOME/ai-worktrees/tsp-rojo-r3` ya existe, escribe bloqueo.md y PARA. Si no existe:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'T=$HOME/ai-worktrees/tsp-rojo-r3 && git worktree add --detach "$T" HEAD && git show 413480bc^:data-py/tests/test_requerimientos_tsp.py > "$T/data-py/tests/test_requerimientos_tsp.py" && ! git -C "$T" diff --quiet -- data-py/tests/test_requerimientos_tsp.py'` → exit 0.
2. Rojo con la versión anterior del test en `$T`:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 --rojo 'cd $HOME/ai-worktrees/tsp-rojo-r3/data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "^2 failed, 19 deselected in "'`. Con el test anterior el comando interno falla (los tests se saltan, rc=0): `verificacion.txt` registra `rojo=1 exit=1` y `verificar.sh` sale 0 (`verificar.sh:181-184`).
3. La causa del rojo es el salto. En `$T`:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'cd $HOME/ai-worktrees/tsp-rojo-r3/data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^2 skipped, 19 deselected in "'` → exit 0.
   Si este paso no sale 0, el rojo no vale: haz el paso 4, escribe bloqueo.md y PARA.
4. Borra el worktree temporal:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'git worktree remove --force $HOME/ai-worktrees/tsp-rojo-r3 && test ! -e $HOME/ai-worktrees/tsp-rojo-r3 && ! git worktree list | command grep -q tsp-rojo-r3'` → exit 0.
5. El test del checkout es exactamente el de 413480bc:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'test "$(git rev-parse 413480bc:data-py/tests/test_requerimientos_tsp.py)" = "$(git hash-object data-py/tests/test_requerimientos_tsp.py)" && git diff --quiet HEAD -- data-py/tests/test_requerimientos_tsp.py'` → exit 0.
6. Verde con CI=true y sin compilador, en el checkout, con el mismo comando del paso 2 pero desde `data-py` del checkout:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "^2 failed, 19 deselected in "'` → exit 0.
7. Verde real con el compilador:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env -u CI HEFESTO_TSP_DIR=$PWD/../schemas/typespec uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^2 passed, 19 deselected in "'` → exit 0.
8. Sin CI y sin directorio, en local se sigue saltando:
   `bash $S/verificar.sh data-py-typespec-real-r3 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env -u CI HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^2 skipped, 19 deselected in "'` → exit 0.

Si en algún paso el resumen real difiere del esperado solo en el número de deseleccionados, NO cambies el patrón: escribe bloqueo.md con la salida y PARA.

## Verificación final

- `bash $S/verificar.sh data-py-typespec-real-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh data-py-typespec-real-r3 final 'for f in .github/workflows/data-py.yml data-py/tests/test_requerimientos_tsp.py; do out="$(universal-pattern-detector --with-semgrep "$f" 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^Objetivo: .*$f$" && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])[1-9][0-9]* archivos analizados" || exit 1; done'`
- El paso Pytest del CI completo:
  `bash $S/verificar.sh data-py-typespec-real-r3 final 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR=$PWD/../schemas/typespec uv run --no-sync pytest -rA 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && ! printf "%s\n" "$out" | command grep -qE "^(FAILED|SKIPPED|ERROR) .*tests/test_requerimientos_tsp\.py" && printf "%s\n" "$out" | command grep -qE "^PASSED tests/test_requerimientos_tsp\.py::test_compila_con_typespec_real$" && printf "%s\n" "$out" | command grep -qE "^PASSED tests/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila$"'`
- `bash $S/verificar.sh data-py-typespec-real-r3 final 'test -z "$(git status --short --untracked-files=all)" && test "$(git rev-parse HEAD)" = "$(git rev-parse 0b9c91af)"'`

## Solo arquitecto (el constructor NO corre esto)

Sobre el PR #214, en la org Hefesto-spa. Ningún job se declara como no aplicable.
0. Sube la rama, sin `--force`: `git push origin ci/data-py-typespec-real`.
1. Final estricto, con el job por nombre:
   `bash $S/verificar.sh data-py-typespec-real-r3 final 'R=Hefesto-spa/hefesto-scaffold; test "$(gh pr view 214 -R $R --json headRefName -q .headRefName)" = ci/data-py-typespec-real && gh pr checks 214 -R $R --watch --interval 300 && test "$(gh pr view 214 -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 214 -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Tests, tipos y seguridad del motor de datos"; do test "$(gh pr checks 214 -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
2. El run `pull_request` de Data PY en el HEAD: terminado en success, en un runner hosted y con los PASSED por ruta:
   `bash $S/verificar.sh data-py-typespec-real-r3 final 'R=Hefesto-spa/hefesto-scaffold; h="$(git rev-parse HEAD)"; id="$(gh run list -R $R --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --json databaseId,headSha,status,conclusion -q ".[] | select(.headSha==\"$h\" and .status==\"completed\" and .conclusion==\"success\") | .databaseId" | head -1)"; test -n "$id" && test "$(gh api repos/$R/actions/runs/$id/jobs -q ".jobs[] | select(.name==\"Tests, tipos y seguridad del motor de datos\") | .labels | join(\",\")")" = ubuntu-24.04 && log="$(gh run view "$id" -R $R --log)" && printf "%s\n" "$log" | command grep -qE "PASSED tests/test_requerimientos_tsp\.py::test_compila_con_typespec_real" && printf "%s\n" "$log" | command grep -qE "PASSED tests/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila" && ! printf "%s\n" "$log" | command grep -qE "(SKIPPED|FAILED) .*tests/test_requerimientos_tsp\.py"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código: 413480bc, 43246688 y 0b9c91af quedan como están.
- `validador_tsp.py`, otros workflows y los saltos de humo de `test_requerimientos_trozos.py`.
- La evidencia de los slugs anteriores.

## Crítica previa al sellado (Codex, 4-dic)

agy sin sesión, 4-dic: excepción de Brain. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex-20261204T005804.md`: «CRITICA: OBJECIONES».
1. **Redacción del rojo.** Aceptada: se aclara que el comando interno falla y `verificar.sh --rojo` sale 0. El comando no cambia: con el test anterior, `test "$rc" = 1` falla porque los tests se saltan, y el paso 3 prueba esa causa.
2. **`trap` de limpieza.** No aplica: cada `verificar.sh` corre en un `bash -c` propio, así que un `trap` borraría el worktree al terminar el paso 1. Si el proceso muere a medias, el paso 1 de la siguiente corrida encuentra la ruta y PARA con bloqueo.md; el arquitecto la limpia.
3. **Commit sintético de merge.** No se acepta: probar el merge del PR con develop es más estricto que probar solo la cabeza, y es lo que se va a integrar. El `headSha` identifica el run del PR.
4. **JUnit en vez del log.** No se acepta: los pasos del job son los del diff revisado y ninguno imprime esas líneas. `-rA` es el resumen de pytest, y además se exige el job por nombre en `pass`.
5. **El detector debe nombrar el archivo.** Aceptada: se exige `^Objetivo: .*<archivo>$` (`universal-pattern-detector:1850`).
6. **El constructor sin red frente al arquitecto con gh.** Aceptada: se aclara en «Entorno».

## Datos de cliente: no

PLAN_LISTO
