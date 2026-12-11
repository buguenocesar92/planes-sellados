# Plan r4: data-py-typespec-real, verificación del detector que sí se puede cumplir

## Diagnóstico

El r3 sellado (`../data-py-typespec-real-r3/plan.md`, «Verificación final», segundo comando) exige «N ≥ 1 archivos analizados» de `universal-pattern-detector` también para `.github/workflows/data-py.yml`. Eso no se puede cumplir: la herramienta no tiene analizador de YAML.
- `EXTENSIONES_SOPORTADAS` (`/usr/local/bin/universal-pattern-detector:1586`) no incluye `.yml`.
- El filtro de la línea 1789 también se aplica a un archivo explícito.

Lo documenta `../data-py-typespec-real-r3/bloqueo.md`, y la salida real quedó en `../data-py-typespec-real-r3/verificacion.txt`: «Alcance: archivo · 0 archivos analizados». El error es del plan, no del código, y este r4 lo corrige.

Todo lo demás del r3 salió en verde y la auditoría a)-e) del carril salió limpia. El código no cambia: 413480bc, 43246688 y 0b9c91af quedan como están, y este r4 solo produce evidencia, sin commits.

El workflow lo cubre `red-team-fuzzer .`, que no filtra por extensión. Su salida real fue «Alcance: diff contra c4830398d8a9 · 2 archivos analizados», y esos dos archivos son el workflow y el test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es solo evidencia.

## Por qué r5 (4-dic)

El r4 se revisó en el worktree original después del merge de develop (#221, Laravel 13.45), y Codex lo leyó como fuera de alcance. dev-8e aprobó revisarlo en un worktree en detach con la sha sellada: `~/ai-worktrees/hefesto-tsp-ci-sellado`, con HEAD en 0b9c91af.

En ese worktree, la evidencia copiada del r4 apuntaba a otro árbol y Codex la rechazó con razón. Al rehacerla, la Tarea 1 dio exit=1 por el locale: `sort` en `es_CL` ordena `data-py/…` antes que `.github/…`. Además, yo moví esa evidencia nueva fuera del carril, así que el espejo ya no coincide.

Por eso este r5 trae la misma evidencia, desde cero, con `LC_ALL=C` exportado, igual que en los scripts deterministas del r5 y el r6 de #213. El código y los comandos son literalmente los del r4.

Si el `checkout` del worktree en detach es correcto, todas las verificaciones dan exit 0.

## Entorno

- `export LC_ALL=C` antes de cada `verificar.sh`.

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- El constructor no usa docker, gh, push ni red, y no edita ningún archivo rastreado.
- `UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci` en cada `uv run`. NO crees `data-py/.venv`.

## Tarea 1: el árbol es el del r3

- `bash $S/verificar.sh data-py-typespec-real-r5 1 'test "$(git rev-parse HEAD)" = "$(git rev-parse 0b9c91af)" && test "$(git rev-parse 413480bc:data-py/tests/test_requerimientos_tsp.py)" = "$(git hash-object data-py/tests/test_requerimientos_tsp.py)" && test "$(git diff --name-only c4830398 HEAD | sort | paste -sd,)" = ".github/workflows/data-py.yml,data-py/tests/test_requerimientos_tsp.py"'` → exit 0.

## Verificación final

1. El detector sobre el test de Python analiza exactamente ese archivo:
   `bash $S/verificar.sh data-py-typespec-real-r5 final 'f=data-py/tests/test_requerimientos_tsp.py; out="$(universal-pattern-detector --with-semgrep "$f" 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "^Objetivo: .*/$f$" && printf "%s\n" "$out" | command grep -qE "· 1 archivos analizados" && printf "%s\n" "$out" | command grep -qE "^Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO$"'` → exit 0.
2. El workflow lo analiza `red-team-fuzzer` sobre el diff, con los dos archivos:
   `bash $S/verificar.sh data-py-typespec-real-r5 final 'out="$(red-team-fuzzer --base c4830398d8a9238a0f9fe715433cd333b75c7e09 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "diff contra c4830398[0-9a-f]* · 2 archivos analizados" && printf "%s\n" "$out" | command grep -qE "^Hallazgos: 0 ALTO, 0 MEDIO$"'` → exit 0.
3. `actionlint` y la política de workflows sobre el workflow:
   `bash $S/verificar.sh data-py-typespec-real-r5 final 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'` → exit 0.
4. `bash $S/verificar.sh data-py-typespec-real-r5 final 'test -z "$(git status --short --untracked-files=all)"'` → exit 0.

Si un resultado difiere del esperado, NO cambies el patrón: escribe bloqueo.md con la salida y PARA.

## Solo arquitecto (el constructor NO corre esto)

Son los pasos 0, 1 y 2 de «Solo arquitecto» del r3, sin cambios, registrados con el slug `data-py-typespec-real-r5`: push sin `--force`, final estricto con el job «Tests, tipos y seguridad del motor de datos» en `pass` y run `pull_request` de Data PY en el HEAD, con success, `ubuntu-24.04` y los PASSED por ruta.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código o el detector.
- La evidencia del r3: queda tal cual, rojo incluido.

## Crítica previa al sellado

agy sin sesión, 4-dic: excepción de Brain. Critica Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex-20261204T011219.md`: «CRITICA: OBJECIONES». Se aceptan las 3 objeciones: `--base` explícito en `red-team-fuzzer`, y cero hallazgos en ambos escáneres (los formatos están comprobados en `../data-py-typespec-real-r3/verificacion.txt:87,95`).

## Datos de cliente: no

PLAN_LISTO
