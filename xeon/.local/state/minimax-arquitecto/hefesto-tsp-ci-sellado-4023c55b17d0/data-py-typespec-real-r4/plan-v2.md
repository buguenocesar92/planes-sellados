# Plan r4 revisado — Evidencia de TypeSpec real en Data PY

## Diagnóstico

- El árbol revisado es `/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado`, en `0b9c91af8b3aa5fd038a40cff50827cefd49994a`. El diff contra `c4830398` contiene únicamente el workflow y el test. El workflow instala TypeSpec con el lock de npm, fija `CI=true` y `HEFESTO_TSP_DIR`, y desactiva la persistencia de credenciales. Los dos tests de compilación real se saltan únicamente si faltan el directorio y el indicador de CI, y comprueban el resultado completo de la compilación. `.github/workflows/data-py.yml:55–59,87–103`, `data-py/tests/test_requerimientos_tsp.py:11–17,130–139`.
- `universal-pattern-detector` filtra `.yml` incluso cuando recibe un archivo explícito. `red-team-fuzzer` selecciona los archivos del diff contra la base indicada y sí cubre el workflow. La crítica previa exige una base explícita y cero hallazgos de todas las severidades que informa cada herramienta. `/usr/local/bin/universal-pattern-detector:1586,1789`, `/usr/local/bin/red-team-fuzzer:199–213,592–609`, `.superpowers/minimax/data-py-typespec-real-r4/critica-codex-20261204T011219.md:2577–2593`.
- **[REPETIDO]** La comprobación original del árbol salió con `exit=1` y el reintento salió con `exit=0`. Reproduje la inversión del orden de las dos rutas con `es_ES.utf8` y confirmé que el orden esperado pasa con `LC_ALL=C`. La ronda continuó sin registrar el bloqueo exigido. `.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt:1–4`, `anexo-ronda2.md:31–44` del mismo directorio.
- **[REPETIDO]** Las líneas 28–30 comprueban rama y checks del PR #214, pero omiten `headRefOid == HEAD`. El SHA documentado del PR es `72564fce03527dee6b957c4f714802a6b385488b`. El run `47265693971` corresponde al `HEAD` revisado y cubre el paso 2 según la evidencia existente. `verificacion.txt:26–30`, `anexo-ronda2.md:46–66` del mismo directorio.
- Encontré la bitácora original íntegra, de 231 líneas, en `/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt`. Contiene las rutas del otro worktree, el bloque fallido que termina en la línea 133 y el `FINAL-OK` de la línea 153 para `52361780723628d313e8198da34ae855e79046af`. La bitácora de 30 líneas del worktree sellado coincide byte a byte con su espejo y con la copia `verificacion-recortada.txt`. Las dos procedencias se pueden demostrar sin reescribir la bitácora activa. `verificar.sh:54–61,105–119`, `comprobar-entrega.sh:226–235`.
- La atribución de las consultas históricas a GitHub sigue sin acreditarse. El reporte del constructor dejó el cierre pendiente y el anexo posterior dice que se usó `gh` en lectura sin identificar al ejecutor de cada bloque. `reporte.md:66–70`, `anexo-ronda2.md:21–26,73` del directorio r4 sellado.

## Patrones de diseño (Refactoring Guru)

**No**. El carril recupera evidencia y verifica el árbol y el CI existentes.

## Entorno

Ejecuta los bloques desde el worktree sellado. Estas variables son comunes a las tareas.

```bash
ROOT=/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
cd "$ROOT" || exit 1
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
D="$ROOT/.superpowers/minimax/data-py-typespec-real-r4"
E=/home/cesar/.local/state/minimax-arquitecto/hefesto-tsp-ci-sellado-4023c55b17d0/data-py-typespec-real-r4
V="$D/verificacion.txt"
ORIGINAL=/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt
R2="$E/verificacion-recortada.txt"
export LC_ALL=C
```

MiniMax ejecuta únicamente las tareas 1 a 4. Usa solo herramientas locales y conserva el slug `data-py-typespec-real-r4`. Toda nueva entrada en la bitácora activa se registra con `verificar.sh`. Si aparece un bloque abierto, conserva sus bytes, registra el número de línea en `bloqueo.md` y detén la ejecución. Ante cualquier resultado local inesperado, registra en `bloqueo.md` la tarea, el código real y la salida pertinente sin secretos, y detén la ejecución antes de reintentar. El fallo histórico de la tarea 1 se documenta en la tarea 2 de este plan.

## Tarea 1: Recuperar las dos rondas completas

**Archivo a crear** — `.superpowers/minimax/data-py-typespec-real-r4/historial-r4.txt`.

Usa el original de 231 líneas como primer tramo y la copia fija de 30 líneas de la ronda 2 como segundo tramo. El archivo resultante es un archivo histórico. La bitácora activa y su espejo conservan su función de evidencia del worktree sellado. Si el archivo histórico ya existe, verifica su contenido con la prueba siguiente. Si difiere, registra el bloqueo.

```bash
(
  set -euo pipefail
  printf '%s  %s\n' \
    e7e1dfff7cfbe363905759d3d41cfbc3c4453d758cdc7b5b216fb36d42210eef "$ORIGINAL" \
    17571bc1ec5c2308b91ce8519cbb3c0c6b17777891bc38522cd6f55d1c9fcfdc "$R2" |
    sha256sum --check --status
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  if [[ ! -e "$D/historial-r4.txt" ]]; then
    set -o noclobber
    cat "$ORIGINAL" "$R2" > "$D/historial-r4.txt"
  fi
)
```

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  H="$D/historial-r4.txt"
  cmp -s "$H" <(cat "$ORIGINAL" "$R2")
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  test "$(wc -l < "$H")" -eq 261
  sed -n '133p' "$H" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=1'
  sed -n '153p' "$H" | grep -q '^FINAL-OK'
  sed -n '233p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '235p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  printf '%s\n' HISTORIAL_OK
)
```

**Aceptación** — `HISTORIAL_OK`, salida 0. El histórico conserva literalmente las dos rondas y los resultados fallidos. El `FINAL-OK` de la línea 153 conserva su carácter histórico. La bitácora activa sigue siendo idéntica al espejo.

## Tarea 2: Registrar el fallo de colación antes de verificar otra vez [REPETIDO]

**Archivos** — Crear `.superpowers/minimax/data-py-typespec-real-r4/bloqueo.md`. `verificar.sh` anexa al `verificacion.txt` activo y a `$E/verificacion.espejo`.

1. Anexa a `bloqueo.md` este bloque exacto, una sola vez, antes de ejecutar el comando del árbol. Si el encabezado ya existe, verifica el bloque con la prueba de abajo.

   ```markdown
   ## Bloqueo histórico de la tarea 1 de r4

   - Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
   - Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
   - Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
   - Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
   ```

2. Verifica las dos marcas históricas. Solo si pasan, registra un bloque nuevo que compruebe el worktree, el SHA, el blob de referencia y el conjunto exacto de rutas. El `LC_ALL=C` se aplica al invocar `verificar.sh`.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  B="$D/bloqueo.md"
  grep -Fxq '## Bloqueo histórico de la tarea 1 de r4' "$B"
  grep -Fxq -- '- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.' "$B"
  grep -Fxq -- '- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.' "$B"
  grep -Fxq -- '- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.' "$B"
  grep -Fxq -- '- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.' "$B"
  sed -n '2p' "$V" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '4p' "$V" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  LC_ALL=C bash "$S/verificar.sh" data-py-typespec-real-r4 2 '
    set -euo pipefail
    h=$(git rev-parse HEAD)
    f=data-py/tests/test_requerimientos_tsp.py
    test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
    test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
    test "$(git hash-object "$f")" = "$(git rev-parse "413480bc:$f")"
    test "$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 "$h" | sort)" = "$(printf "%s\n" .github/workflows/data-py.yml "$f")"
    printf "ARBOL_OK %s\n" "$h"
  '
  cmp -s "$V" "$E/verificacion.espejo"
)
```

**Aceptación** — `ARBOL_OK 0b9c91af8b3aa5fd038a40cff50827cefd49994a`, salida 0. El bloqueo histórico, las dos marcas originales y el bloque nuevo quedan disponibles para revisión.

## Tarea 3: Conservar las cuatro verificaciones locales aprobadas

**Archivos** — `.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt` y `$E/verificacion.espejo`, solo lectura mientras la prueba siguiente pase. Las verificaciones originales ya constan en las líneas 5–25. Reutilízalas junto con la comprobación actual de la raíz, el SHA y la limpieza.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  test "$(git rev-parse --show-toplevel)" = "$ROOT"
  test "$(git rev-parse HEAD)" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  test -z "$(git status --short --untracked-files=all)"
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  sed -n '5,12p' "$V" | grep -Fq 'universal-pattern-detector --with-semgrep'
  sed -n '7p' "$V" | grep -Fxq "Objetivo: $ROOT/data-py/tests/test_requerimientos_tsp.py"
  sed -n '8p' "$V" | grep -Eq '^Alcance: +archivo · 1 archivos analizados · semgrep: /'
  sed -n '9p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO'
  sed -n '13p' "$V" | grep -Fq 'red-team-fuzzer --base c4830398d8a9238a0f9fe715433cd333b75c7e09 .'
  sed -n '15p' "$V" | grep -Fxq "Objetivo: $ROOT"
  sed -n '16p' "$V" | grep -Eq '^Alcance: +diff contra c4830398d8a9 · 2 archivos analizados$'
  sed -n '17p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO'
  sed -n '21p' "$V" | grep -Fq 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'
  sed -n '22p' "$V" | grep -q '^Política de workflows OK'
  sed -n '24p' "$V" | grep -Fq 'git status --short --untracked-files=all'
  for line in 12 20 23 25; do
    sed -n "${line}p" "$V" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=0'
  done
  printf '%s\n' VERIFICACIONES_LOCALES_OK
)
```

**Aceptación** — `VERIFICACIONES_LOCALES_OK`, salida 0. Un archivo Python analizado con Semgrep, los dos archivos del diff analizados contra la base explícita, cero hallazgos de todas las severidades informadas, `actionlint` y política en verde, y árbol limpio.

## Tarea 4: Documentar la autoría de las consultas históricas

**Archivo a modificar** — `.superpowers/minimax/data-py-typespec-real-r4/anexo-ronda2.md`. Anexa una sección `## Atribución de consultas a GitHub`. Conserva el texto existente.

Registra una línea para `verificacion.txt:26–27` y otra para `verificacion.txt:28–30`. Usa el formato `- <rango> | autor=<estado> | fuente=<referencia>`. Los estados válidos son `arquitecto`, `MiniMax` y `no acreditado`. Usa un autor concreto solo si hay una constancia que identifica al ejecutor de ese bloque. Si falta, usa `no acreditado` y cita la discrepancia entre `reporte.md:66–70` y `anexo-ronda2.md:73`. Si se acredita que lo ejecutó MiniMax, anexa `- Desvío: MiniMax ejecutó gh en <rango>.`, con el mismo rango literal. Termina la sección con `- Validación de GitHub: reservada al arquitecto.`

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  A="$D/anexo-ronda2.md"
  section=$(sed -n '/^## Atribución de consultas a GitHub$/,$p' "$A")
  for range in 'verificacion.txt:26–27' 'verificacion.txt:28–30'; do
    row=$(printf '%s\n' "$section" | grep -F -- "- $range | autor=")
    test "$(printf '%s\n' "$row" | wc -l)" -eq 1
    printf '%s\n' "$row" | grep -Eq ' \| autor=(arquitecto|MiniMax|no acreditado) \| fuente=.+$'
    if [[ "$row" == *' | autor=MiniMax | '* ]]; then
      printf '%s\n' "$section" | grep -Fxq -- "- Desvío: MiniMax ejecutó gh en $range."
    fi
  done
  printf '%s\n' "$section" | grep -Fxq -- '- Validación de GitHub: reservada al arquitecto.'
  cmp -s "$R2" <(head -c 4674 "$V")
  printf '%s\n' ATRIBUCION_DOCUMENTADA
)
```

**Aceptación** — `ATRIBUCION_DOCUMENTADA`, salida 0. Cada bloque tiene atribución y fuente, o consta como no acreditado. Se explicita cualquier desvío acreditado y se conservan las salidas históricas.

## Tarea 5: Aplicar la igualdad de SHA al cierre estricto del PR [REPETIDO]

**Solo arquitecto.** **Archivo a modificar** — `.superpowers/minimax/data-py-typespec-real-r4/bloqueo.md` cuando diverjan los SHA. El paso 0 de r3 queda cubierto por la publicación existente. La referencia local `origin/ci/data-py-typespec-real` contiene `0b9c91af` y apunta a `72564fce`. No se necesita otro push.

Ejecuta el bloque desde el worktree sellado. Consulta `headRefName` y `headRefOid` en **una sola respuesta**. Compara los SHA completos antes de consultar checks. Si divergen, registra ambos SHA y devuelve `1` antes de llegar al comando de checks. Ese rojo documenta el bloqueo del paso 1 fuera de la bitácora activa. Un fallo de consulta se trata como error distinto, sin inferir el SHA remoto.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job='Tests, tipos y seguridad del motor de datos'
  reviewed=$(git rev-parse HEAD)
  test "$reviewed" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  if ! pr=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid); then
    printf '%s\n' 'Paso estricto 1 sin validar: falló la consulta del PR #214.' >> "$D/bloqueo.md"
    exit 2
  fi
  branch=$(jq -er '.headRefName' <<< "$pr")
  remote=$(jq -er '.headRefOid | select(test("^[0-9a-f]{40}$"))' <<< "$pr")
  if [[ "$remote" != "$reviewed" ]]; then
    line="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remote | HEAD=$reviewed"
    if ! grep -Fxq -- "$line" "$D/bloqueo.md"; then
      printf '%s\n' "$line" >> "$D/bloqueo.md"
    fi
    printf '%s\n' "$line"
    exit 1
  fi
  test "$branch" = ci/data-py-typespec-real
  gh pr checks 214 -R "$repo" --watch --interval 300 >/dev/null
  checks=$(gh pr checks 214 -R "$repo" --json name,bucket)
  jq -e --arg job "$job" '
    length > 0
    and all(.[]; .bucket == "pass" or .bucket == "skipping")
    and ([.[] | select(.name == $job) | .bucket] == ["pass"])
  ' <<< "$checks" >/dev/null
  test "$(gh pr view 214 -R "$repo" --json headRefOid -q .headRefOid)" = "$reviewed"
  test "$(git rev-parse HEAD)" = "$reviewed"
  printf 'PASO_ESTRICTO_1_OK %s\n' "$reviewed"
)
```

**Salida esperada con los datos documentados** — `exit=1` y esta línea, también presente en `bloqueo.md`.

```text
Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=72564fce03527dee6b957c4f714802a6b385488b | HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a
```

**Aceptación** — El paso 1 queda bloqueado con los dos SHA completos. El bloque histórico de las líneas 28–30 conserva su salida original y carece de validez para el cierre estricto. Cualquier aprobación futura exige igualdad de SHA, rama correcta, todos los checks en `pass` o `skipping` y el job por nombre en `pass`.

## Tarea 6: Acreditar el run de Data PY por separado

**Solo arquitecto.** **Archivos** — Anexar a `.superpowers/minimax/data-py-typespec-real-r4/anexo-ronda2.md`. El comando registra la validación en la bitácora activa y en su espejo mediante `verificar.sh`. La evidencia histórica de las líneas 26–27 se conserva. La tarea es independiente del resultado del paso estricto 1.

**Prueba completa y comando de verificación**

```bash
bash "$S/verificar.sh" data-py-typespec-real-r4 final '
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job="Tests, tipos y seguridad del motor de datos"
  id=47265693971
  h=$(git rev-parse HEAD)
  test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  runs=$(gh run list -R "$repo" --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --commit "$h" --json databaseId,headSha,event,status,conclusion)
  jq -e --arg sha "$h" --argjson id "$id" '"'"'
    any(.[]; .databaseId == $id and .headSha == $sha and .event == "pull_request"
      and .status == "completed" and .conclusion == "success")
  '"'"' <<< "$runs" >/dev/null
  jobs=$(gh api --paginate --slurp "repos/$repo/actions/runs/$id/jobs")
  job_id=$(jq -er --arg job "$job" '"'"'
    [.[].jobs[] | select(.name == $job)] |
    select(length == 1) | .[0] |
    select(.labels == ["ubuntu-24.04"] and .conclusion == "success") | .id
  '"'"' <<< "$jobs")
  gh run view "$id" -R "$repo" --job "$job_id" --log | awk '"'"'
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_compila_con_typespec_real[[:space:]]*$/ { good=1 }
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila[[:space:]]*$/ { bad=1 }
    /(^|[[:space:]])(SKIPPED|FAILED) .*tests\/test_requerimientos_tsp\.py/ { rejected=1 }
    END {
      if (!good || !bad || rejected) exit 1
      print "PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real"
      print "PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila"
    }
  '"'"'
  printf "PASO_2_OK run=%s head=%s runner=ubuntu-24.04\n" "$id" "$h"
'
```

**Aceptación** — Salida 0, las dos líneas `PASSED` y `PASO_2_OK run=47265693971 head=0b9c91af8b3aa5fd038a40cff50827cefd49994a runner=ubuntu-24.04`. El arquitecto anexa a `anexo-ronda2.md` su autoría de esta validación, la fecha y las líneas nuevas de la bitácora. Si GitHub ya no entrega el run o sus logs, registra el error real y deja pendiente la validación de autoría; conserva la evidencia original del paso 2.

## Cambios al plan

- La igualdad de SHA sigue siendo obligatoria. Con el PR #214 documentado en `72564fce` y el árbol sellado en `0b9c91af`, un cierre estricto en verde es imposible en el alcance de esta revisión. La entrega registra el bloqueo verificable y conserva por separado el run exitoso del `HEAD`.
- La recuperación de ambas rondas va en `historial-r4.txt` porque la bitácora activa de 30 líneas ya tiene un espejo válido. La concatenación conserva los bytes y el orden de las rondas sin invalidar la comprobación del espejo. Son 33 984 bytes de evidencia preexistente en un archivo ignorado por Git. El diff rastreado de este plan es de 0 bytes.

## Fuera de alcance

- Cambios de código, tests Python, workflows, dependencias, escáneres, scripts del arquitecto y commits del carril.
- Modificar los planes sellados anteriores, la evidencia de r3, la bitácora fuente del otro worktree o cualquier marca histórica de la bitácora activa.
- Cambiar `HEAD`, mover la rama publicada, abrir o reabrir PR, forzar un push o emitir `FINAL-OK` mientras el paso 1 esté bloqueado.
- Para MiniMax, `gh`, red, push y Docker. Para todo el carril, subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`, crear `data-py/.venv` o acceder a credenciales.

PLAN_LISTO
# Plan r4 revisado — Evidencia de TypeSpec real en Data PY

## Diagnóstico

- El árbol revisado es `/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado`, en `0b9c91af8b3aa5fd038a40cff50827cefd49994a`. El diff contra `c4830398` contiene únicamente el workflow y el test. El workflow instala TypeSpec con el lock de npm, fija `CI=true` y `HEFESTO_TSP_DIR`, y desactiva la persistencia de credenciales. Los dos tests de compilación real se saltan únicamente si faltan el directorio y el indicador de CI, y comprueban el resultado completo de la compilación. `.github/workflows/data-py.yml:55–59,87–103`, `data-py/tests/test_requerimientos_tsp.py:11–17,130–139`.
- `universal-pattern-detector` filtra `.yml` incluso cuando recibe un archivo explícito. `red-team-fuzzer` selecciona los archivos del diff contra la base indicada y sí cubre el workflow. La crítica previa exige una base explícita y cero hallazgos de todas las severidades que informa cada herramienta. `/usr/local/bin/universal-pattern-detector:1586,1789`, `/usr/local/bin/red-team-fuzzer:199–213,592–609`, `.superpowers/minimax/data-py-typespec-real-r4/critica-codex-20261204T011219.md:2577–2593`.
- **[REPETIDO]** La comprobación original del árbol salió con `exit=1` y el reintento salió con `exit=0`. Reproduje la inversión del orden de las dos rutas con `es_ES.utf8` y confirmé que el orden esperado pasa con `LC_ALL=C`. La ronda continuó sin registrar el bloqueo exigido. `.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt:1–4`, `anexo-ronda2.md:31–44` del mismo directorio.
- **[REPETIDO]** Las líneas 28–30 comprueban rama y checks del PR #214, pero omiten `headRefOid == HEAD`. El SHA documentado del PR es `72564fce03527dee6b957c4f714802a6b385488b`. El run `47265693971` corresponde al `HEAD` revisado y cubre el paso 2 según la evidencia existente. `verificacion.txt:26–30`, `anexo-ronda2.md:46–66` del mismo directorio.
- Encontré la bitácora original íntegra, de 231 líneas, en `/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt`. Contiene las rutas del otro worktree, el bloque fallido que termina en la línea 133 y el `FINAL-OK` de la línea 153 para `52361780723628d313e8198da34ae855e79046af`. La bitácora de 30 líneas del worktree sellado coincide byte a byte con su espejo y con la copia `verificacion-recortada.txt`. Las dos procedencias se pueden demostrar sin reescribir la bitácora activa. `verificar.sh:54–61,105–119`, `comprobar-entrega.sh:226–235`.
- La atribución de las consultas históricas a GitHub sigue sin acreditarse. El reporte del constructor dejó el cierre pendiente y el anexo posterior dice que se usó `gh` en lectura sin identificar al ejecutor de cada bloque. `reporte.md:66–70`, `anexo-ronda2.md:21–26,73` del directorio r4 sellado.

## Patrones de diseño (Refactoring Guru)

**No**. El carril recupera evidencia y verifica el árbol y el CI existentes.

## Entorno

Ejecuta los bloques desde el worktree sellado. Estas variables son comunes a las tareas.

```bash
ROOT=/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
cd "$ROOT" || exit 1
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
D="$ROOT/.superpowers/minimax/data-py-typespec-real-r4"
E=/home/cesar/.local/state/minimax-arquitecto/hefesto-tsp-ci-sellado-4023c55b17d0/data-py-typespec-real-r4
V="$D/verificacion.txt"
ORIGINAL=/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt
R2="$E/verificacion-recortada.txt"
export LC_ALL=C
```

MiniMax ejecuta únicamente las tareas 1 a 4. Usa solo herramientas locales y conserva el slug `data-py-typespec-real-r4`. Toda nueva entrada en la bitácora activa se registra con `verificar.sh`. Si aparece un bloque abierto, conserva sus bytes, registra el número de línea en `bloqueo.md` y detén la ejecución. Ante cualquier resultado local inesperado, registra en `bloqueo.md` la tarea, el código real y la salida pertinente sin secretos, y detén la ejecución antes de reintentar. El fallo histórico de la tarea 1 se documenta en la tarea 2 de este plan.

## Tarea 1: Recuperar las dos rondas completas

**Archivo a crear** — `.superpowers/minimax/data-py-typespec-real-r4/historial-r4.txt`.

Usa el original de 231 líneas como primer tramo y la copia fija de 30 líneas de la ronda 2 como segundo tramo. El archivo resultante es un archivo histórico. La bitácora activa y su espejo conservan su función de evidencia del worktree sellado. Si el archivo histórico ya existe, verifica su contenido con la prueba siguiente. Si difiere, registra el bloqueo.

```bash
(
  set -euo pipefail
  printf '%s  %s\n' \
    e7e1dfff7cfbe363905759d3d41cfbc3c4453d758cdc7b5b216fb36d42210eef "$ORIGINAL" \
    17571bc1ec5c2308b91ce8519cbb3c0c6b17777891bc38522cd6f55d1c9fcfdc "$R2" |
    sha256sum --check --status
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  if [[ ! -e "$D/historial-r4.txt" ]]; then
    set -o noclobber
    cat "$ORIGINAL" "$R2" > "$D/historial-r4.txt"
  fi
)
```

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  H="$D/historial-r4.txt"
  cmp -s "$H" <(cat "$ORIGINAL" "$R2")
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  test "$(wc -l < "$H")" -eq 261
  sed -n '133p' "$H" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=1'
  sed -n '153p' "$H" | grep -q '^FINAL-OK'
  sed -n '233p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '235p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  printf '%s\n' HISTORIAL_OK
)
```

**Aceptación** — `HISTORIAL_OK`, salida 0. El histórico conserva literalmente las dos rondas y los resultados fallidos. El `FINAL-OK` de la línea 153 conserva su carácter histórico. La bitácora activa sigue siendo idéntica al espejo.

## Tarea 2: Registrar el fallo de colación antes de verificar otra vez [REPETIDO]

**Archivos** — Crear `.superpowers/minimax/data-py-typespec-real-r4/bloqueo.md`. `verificar.sh` anexa al `verificacion.txt` activo y a `$E/verificacion.espejo`.

1. Anexa a `bloqueo.md` este bloque exacto, una sola vez, antes de ejecutar el comando del árbol. Si el encabezado ya existe, verifica el bloque con la prueba de abajo.

   ```markdown
   ## Bloqueo histórico de la tarea 1 de r4

   - Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
   - Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
   - Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
   - Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
   ```

2. Verifica las dos marcas históricas. Solo si pasan, registra un bloque nuevo que compruebe el worktree, el SHA, el blob de referencia y el conjunto exacto de rutas. El `LC_ALL=C` se aplica al invocar `verificar.sh`.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  B="$D/bloqueo.md"
  grep -Fxq '## Bloqueo histórico de la tarea 1 de r4' "$B"
  grep -Fxq -- '- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.' "$B"
  grep -Fxq -- '- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.' "$B"
  grep -Fxq -- '- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.' "$B"
  grep -Fxq -- '- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.' "$B"
  sed -n '2p' "$V" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '4p' "$V" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  LC_ALL=C bash "$S/verificar.sh" data-py-typespec-real-r4 2 '
    set -euo pipefail
    h=$(git rev-parse HEAD)
    f=data-py/tests/test_requerimientos_tsp.py
    test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
    test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
    test "$(git hash-object "$f")" = "$(git rev-parse "413480bc:$f")"
    test "$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 "$h" | sort)" = "$(printf "%s\n" .github/workflows/data-py.yml "$f")"
    printf "ARBOL_OK %s\n" "$h"
  '
  cmp -s "$V" "$E/verificacion.espejo"
)
```

**Aceptación** — `ARBOL_OK 0b9c91af8b3aa5fd038a40cff50827cefd49994a`, salida 0. El bloqueo histórico, las dos marcas originales y el bloque nuevo quedan disponibles para revisión.

## Tarea 3: Conservar las cuatro verificaciones locales aprobadas

**Archivos** — `.superpowers/minimax/data-py-typespec-real-r4/verificacion.txt` y `$E/verificacion.espejo`, solo lectura mientras la prueba siguiente pase. Las verificaciones originales ya constan en las líneas 5–25. Reutilízalas junto con la comprobación actual de la raíz, el SHA y la limpieza.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  test "$(git rev-parse --show-toplevel)" = "$ROOT"
  test "$(git rev-parse HEAD)" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  test -z "$(git status --short --untracked-files=all)"
  cmp -s "$V" "$E/verificacion.espejo"
  cmp -s "$R2" <(head -c 4674 "$V")
  sed -n '5,12p' "$V" | grep -Fq 'universal-pattern-detector --with-semgrep'
  sed -n '7p' "$V" | grep -Fxq "Objetivo: $ROOT/data-py/tests/test_requerimientos_tsp.py"
  sed -n '8p' "$V" | grep -Eq '^Alcance: +archivo · 1 archivos analizados · semgrep: /'
  sed -n '9p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO'
  sed -n '13p' "$V" | grep -Fq 'red-team-fuzzer --base c4830398d8a9238a0f9fe715433cd333b75c7e09 .'
  sed -n '15p' "$V" | grep -Fxq "Objetivo: $ROOT"
  sed -n '16p' "$V" | grep -Eq '^Alcance: +diff contra c4830398d8a9 · 2 archivos analizados$'
  sed -n '17p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO'
  sed -n '21p' "$V" | grep -Fq 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'
  sed -n '22p' "$V" | grep -q '^Política de workflows OK'
  sed -n '24p' "$V" | grep -Fq 'git status --short --untracked-files=all'
  for line in 12 20 23 25; do
    sed -n "${line}p" "$V" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=0'
  done
  printf '%s\n' VERIFICACIONES_LOCALES_OK
)
```

**Aceptación** — `VERIFICACIONES_LOCALES_OK`, salida 0. Un archivo Python analizado con Semgrep, los dos archivos del diff analizados contra la base explícita, cero hallazgos de todas las severidades informadas, `actionlint` y política en verde, y árbol limpio.

## Tarea 4: Documentar la autoría de las consultas históricas

**Archivo a modificar** — `.superpowers/minimax/data-py-typespec-real-r4/anexo-ronda2.md`. Anexa una sección `## Atribución de consultas a GitHub`. Conserva el texto existente.

Registra una línea para `verificacion.txt:26–27` y otra para `verificacion.txt:28–30`. Usa el formato `- <rango> | autor=<estado> | fuente=<referencia>`. Los estados válidos son `arquitecto`, `MiniMax` y `no acreditado`. Usa un autor concreto solo si hay una constancia que identifica al ejecutor de ese bloque. Si falta, usa `no acreditado` y cita la discrepancia entre `reporte.md:66–70` y `anexo-ronda2.md:73`. Si se acredita que lo ejecutó MiniMax, anexa `- Desvío: MiniMax ejecutó gh en <rango>.`, con el mismo rango literal. Termina la sección con `- Validación de GitHub: reservada al arquitecto.`

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  A="$D/anexo-ronda2.md"
  section=$(sed -n '/^## Atribución de consultas a GitHub$/,$p' "$A")
  for range in 'verificacion.txt:26–27' 'verificacion.txt:28–30'; do
    row=$(printf '%s\n' "$section" | grep -F -- "- $range | autor=")
    test "$(printf '%s\n' "$row" | wc -l)" -eq 1
    printf '%s\n' "$row" | grep -Eq ' \| autor=(arquitecto|MiniMax|no acreditado) \| fuente=.+$'
    if [[ "$row" == *' | autor=MiniMax | '* ]]; then
      printf '%s\n' "$section" | grep -Fxq -- "- Desvío: MiniMax ejecutó gh en $range."
    fi
  done
  printf '%s\n' "$section" | grep -Fxq -- '- Validación de GitHub: reservada al arquitecto.'
  cmp -s "$R2" <(head -c 4674 "$V")
  printf '%s\n' ATRIBUCION_DOCUMENTADA
)
```

**Aceptación** — `ATRIBUCION_DOCUMENTADA`, salida 0. Cada bloque tiene atribución y fuente, o consta como no acreditado. Se explicita cualquier desvío acreditado y se conservan las salidas históricas.

## Tarea 5: Aplicar la igualdad de SHA al cierre estricto del PR [REPETIDO]

**Solo arquitecto.** **Archivo a modificar** — `.superpowers/minimax/data-py-typespec-real-r4/bloqueo.md` cuando diverjan los SHA. El paso 0 de r3 queda cubierto por la publicación existente. La referencia local `origin/ci/data-py-typespec-real` contiene `0b9c91af` y apunta a `72564fce`. No se necesita otro push.

Ejecuta el bloque desde el worktree sellado. Consulta `headRefName` y `headRefOid` en **una sola respuesta**. Compara los SHA completos antes de consultar checks. Si divergen, registra ambos SHA y devuelve `1` antes de llegar al comando de checks. Ese rojo documenta el bloqueo del paso 1 fuera de la bitácora activa. Un fallo de consulta se trata como error distinto, sin inferir el SHA remoto.

**Prueba completa y comando de verificación**

```bash
(
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job='Tests, tipos y seguridad del motor de datos'
  reviewed=$(git rev-parse HEAD)
  test "$reviewed" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  if ! pr=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid); then
    printf '%s\n' 'Paso estricto 1 sin validar: falló la consulta del PR #214.' >> "$D/bloqueo.md"
    exit 2
  fi
  branch=$(jq -er '.headRefName' <<< "$pr")
  remote=$(jq -er '.headRefOid | select(test("^[0-9a-f]{40}$"))' <<< "$pr")
  if [[ "$remote" != "$reviewed" ]]; then
    line="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remote | HEAD=$reviewed"
    if ! grep -Fxq -- "$line" "$D/bloqueo.md"; then
      printf '%s\n' "$line" >> "$D/bloqueo.md"
    fi
    printf '%s\n' "$line"
    exit 1
  fi
  test "$branch" = ci/data-py-typespec-real
  gh pr checks 214 -R "$repo" --watch --interval 300 >/dev/null
  checks=$(gh pr checks 214 -R "$repo" --json name,bucket)
  jq -e --arg job "$job" '
    length > 0
    and all(.[]; .bucket == "pass" or .bucket == "skipping")
    and ([.[] | select(.name == $job) | .bucket] == ["pass"])
  ' <<< "$checks" >/dev/null
  test "$(gh pr view 214 -R "$repo" --json headRefOid -q .headRefOid)" = "$reviewed"
  test "$(git rev-parse HEAD)" = "$reviewed"
  printf 'PASO_ESTRICTO_1_OK %s\n' "$reviewed"
)
```

**Salida esperada con los datos documentados** — `exit=1` y esta línea, también presente en `bloqueo.md`.

```text
Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=72564fce03527dee6b957c4f714802a6b385488b | HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a
```

**Aceptación** — El paso 1 queda bloqueado con los dos SHA completos. El bloque histórico de las líneas 28–30 conserva su salida original y carece de validez para el cierre estricto. Cualquier aprobación futura exige igualdad de SHA, rama correcta, todos los checks en `pass` o `skipping` y el job por nombre en `pass`.

## Tarea 6: Acreditar el run de Data PY por separado

**Solo arquitecto.** **Archivos** — Anexar a `.superpowers/minimax/data-py-typespec-real-r4/anexo-ronda2.md`. El comando registra la validación en la bitácora activa y en su espejo mediante `verificar.sh`. La evidencia histórica de las líneas 26–27 se conserva. La tarea es independiente del resultado del paso estricto 1.

**Prueba completa y comando de verificación**

```bash
bash "$S/verificar.sh" data-py-typespec-real-r4 final '
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job="Tests, tipos y seguridad del motor de datos"
  id=47265693971
  h=$(git rev-parse HEAD)
  test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  runs=$(gh run list -R "$repo" --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --commit "$h" --json databaseId,headSha,event,status,conclusion)
  jq -e --arg sha "$h" --argjson id "$id" '"'"'
    any(.[]; .databaseId == $id and .headSha == $sha and .event == "pull_request"
      and .status == "completed" and .conclusion == "success")
  '"'"' <<< "$runs" >/dev/null
  jobs=$(gh api --paginate --slurp "repos/$repo/actions/runs/$id/jobs")
  job_id=$(jq -er --arg job "$job" '"'"'
    [.[].jobs[] | select(.name == $job)] |
    select(length == 1) | .[0] |
    select(.labels == ["ubuntu-24.04"] and .conclusion == "success") | .id
  '"'"' <<< "$jobs")
  gh run view "$id" -R "$repo" --job "$job_id" --log | awk '"'"'
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_compila_con_typespec_real[[:space:]]*$/ { good=1 }
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila[[:space:]]*$/ { bad=1 }
    /(^|[[:space:]])(SKIPPED|FAILED) .*tests\/test_requerimientos_tsp\.py/ { rejected=1 }
    END {
      if (!good || !bad || rejected) exit 1
      print "PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real"
      print "PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila"
    }
  '"'"'
  printf "PASO_2_OK run=%s head=%s runner=ubuntu-24.04\n" "$id" "$h"
'
```

**Aceptación** — Salida 0, las dos líneas `PASSED` y `PASO_2_OK run=47265693971 head=0b9c91af8b3aa5fd038a40cff50827cefd49994a runner=ubuntu-24.04`. El arquitecto anexa a `anexo-ronda2.md` su autoría de esta validación, la fecha y las líneas nuevas de la bitácora. Si GitHub ya no entrega el run o sus logs, registra el error real y deja pendiente la validación de autoría; conserva la evidencia original del paso 2.

## Cambios al plan

- La igualdad de SHA sigue siendo obligatoria. Con el PR #214 documentado en `72564fce` y el árbol sellado en `0b9c91af`, un cierre estricto en verde es imposible en el alcance de esta revisión. La entrega registra el bloqueo verificable y conserva por separado el run exitoso del `HEAD`.
- La recuperación de ambas rondas va en `historial-r4.txt` porque la bitácora activa de 30 líneas ya tiene un espejo válido. La concatenación conserva los bytes y el orden de las rondas sin invalidar la comprobación del espejo. Son 33 984 bytes de evidencia preexistente en un archivo ignorado por Git. El diff rastreado de este plan es de 0 bytes.

## Fuera de alcance

- Cambios de código, tests Python, workflows, dependencias, escáneres, scripts del arquitecto y commits del carril.
- Modificar los planes sellados anteriores, la evidencia de r3, la bitácora fuente del otro worktree o cualquier marca histórica de la bitácora activa.
- Cambiar `HEAD`, mover la rama publicada, abrir o reabrir PR, forzar un push o emitir `FINAL-OK` mientras el paso 1 esté bloqueado.
- Para MiniMax, `gh`, red, push y Docker. Para todo el carril, subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`, crear `data-py/.venv` o acceder a credenciales.

PLAN_LISTO
