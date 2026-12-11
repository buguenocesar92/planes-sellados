# Plan r4 — Evidencia de TypeSpec real en Data PY

## Diagnóstico

- El worktree sellado tiene `HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a` y el árbol está limpio. Desde `c4830398d8a9238a0f9fe715433cd333b75c7e09` cambian únicamente `.github/workflows/data-py.yml` y `data-py/tests/test_requerimientos_tsp.py`. El workflow desactiva la persistencia de credenciales del checkout, instala las dependencias de TypeSpec con `npm ci` y ejecuta Pytest con `CI=true` y `HEFESTO_TSP_DIR`. El lock fija `@typespec/compiler` en `1.18.0`. Los dos tests comprueban el resultado completo de compilar TypeSpec válido e inválido. `.github/workflows/data-py.yml:55–59,87–103`, `schemas/typespec/package-lock.json:9`, `data-py/tests/test_requerimientos_tsp.py:11–17,130–139`.
- El histórico de 261 líneas ya coincide con la concatenación sellada. La bitácora activa tiene 289 líneas y 43 600 bytes, idénticos a su espejo. La copia fija de 30 líneas y 4 674 bytes sigue íntegra al principio de la bitácora y al final del histórico. La ruta `verificacion-recortada.txt` contiene ahora el resumen automático de 94 líneas y 20 078 bytes. El revisor borra y regenera ese nombre al preparar su contexto. `historial-r4.txt:232–261`, `verificacion.txt:1–30`, `claude-arquitecto.sh:1252–1266`, `revision-3.md`, punto 2.
- **[REPETIDO]** La primera comprobación del árbol falló por el orden de colación y la segunda pasó con `LC_ALL=C`. El registro retrospectivo quedó en `bloqueo-ronda2.md`. La línea 268 acredita el árbol, pero la secuencia anterior no acredita el registro literal, las dos marcas históricas y la comparación final con el espejo. El revisor sale con `1` al encontrar `bloqueo.md`, antes de revisar el diff. `verificacion.txt:1–4,267–269`, `anexo-ronda2.md:31–44,77–83`, `bloqueo-ronda2.md:10–15`, `claude-arquitecto.sh:1131–1135`.
- Las cuatro verificaciones locales de la ronda sellada ya existen. El detector con Semgrep cubrió el archivo Python y el fuzzer cubrió los dos archivos contra la base explícita. Las salidas registran cero hallazgos de todas las severidades informadas. El `FINAL-OK` del histórico corresponde al otro worktree y a otro SHA. `verificacion.txt:5–25`, `historial-r4.txt:133,153`, `/usr/local/bin/universal-pattern-detector:1586,1789`, `/usr/local/bin/red-team-fuzzer:199–213,592–609`, `critica-codex-20261204T011219.md:2577–2593`.
- **[REPETIDO]** Ninguna fuente identifica al ejecutor de los dos bloques históricos de GitHub. El reporte del constructor dejó esos pasos pendientes y el anexo registra uso de `gh` en lectura. La declaración explícita de MiniMax corresponde a las consultas posteriores. `reporte.md:66–70`, `anexo-ronda2.md:73,89–99,105–111`, `verificacion.txt:26–30,276–289`.
- **[REPETIDO]** El último bloque del paso estricto consultó solo `headRefOid` y terminó con `exit=0`. El SHA remoto documentado es `72564fce03527dee6b957c4f714802a6b385488b`. El run `47265693971` aporta evidencia histórica del SHA sellado. Sus dos `PASSED` están en la bitácora, pero la ejecución por el arquitecto sigue pendiente. `anexo-ronda2.md:46–66,89–99`, `verificacion.txt:276–289`, `revision-3.md`, puntos 4 y 5.

## Patrones de diseño (Refactoring Guru)

**No**. El trabajo restaura artefactos y verifica contratos existentes de la bitácora, Git y GitHub.

## Entorno

Ejecuta las tareas en orden. MiniMax ejecuta las tareas 1 a 4 con herramientas locales. El arquitecto ejecuta las tareas 5 y 6. Cada bloque de prueba se pega completo en Bash después de cargar este entorno.

```bash
ROOT=/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
cd "$ROOT" || exit 1
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
slug=data-py-typespec-real-r4
D="$ROOT/.superpowers/minimax/$slug"
E="/home/cesar/.local/state/minimax-arquitecto/hefesto-tsp-ci-sellado-4023c55b17d0/$slug"
V="$D/verificacion.txt"
M="$E/verificacion.espejo"
H="$D/historial-r4.txt"
B="$D/bloqueo.md"
A="$D/anexo-ronda2.md"
ORIGINAL="/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/$slug/verificacion.txt"
R2="$E/verificacion-recortada.txt"
RESUMEN="$E/resumen-revision-3.txt"
BASE=c4830398d8a9238a0f9fe715433cd333b75c7e09
SELLADO=0b9c91af8b3aa5fd038a40cff50827cefd49994a
HASH_ORIGINAL=e7e1dfff7cfbe363905759d3d41cfbc3c4453d758cdc7b5b216fb36d42210eef
HASH_R2=17571bc1ec5c2308b91ce8519cbb3c0c6b17777891bc38522cd6f55d1c9fcfdc
HASH_RESUMEN=e56654f6b5e4c81017f92c66aa794fce701ac6aa07635f163063d68c0d7be3d8
HASH_ACTIVA=cf3d13221a67e4ce544ecb974acb5f042fbe67c3941cbc0eee992e2bc04cba27
export LC_ALL=C

hash() { sha256sum | cut -d' ' -f1; }
prefijo_intacto() { test "$(head -c 43600 "$V" | hash)" = "$HASH_ACTIVA"; }
copia_fija_ok() {
  test "$(wc -l < "$R2")" -eq 30 &&
  test "$(wc -c < "$R2")" -eq 4674 &&
  test "$(hash < "$R2")" = "$HASH_R2" &&
  cmp -s "$R2" <(head -c 4674 "$V")
}
bitacora_cerrada() {
  local ultima
  ultima=$(awk '/^### VERIFICAR / { print NR ": " $0 }' "$V" | tail -n 1)
  if [[ "$ultima" == *': ### VERIFICAR fin '* ]]; then
    return 0
  fi
  printf 'Bitácora sin cierre verificable | última marca=%s\n' \
    "${ultima%%: *}" >> "$B"
  return 1
}
```

Ejecuta las pruebas en serie, sin otra construcción o revisión del mismo slug. Las únicas escrituras nuevas en la bitácora activa pasan por `verificar.sh`. Ante una prueba local inesperadamente fallida, registra en `bloqueo.md` la tarea, el código real y la salida pertinente sin secretos. Si hay un bloque abierto, conserva sus bytes, registra la línea y detente. Las condiciones esperadas de bloqueo remoto tienen su tratamiento en las tareas 5 y 6.

## Tarea 1: Conservar el histórico y restituir la copia fija

**Archivos.** Conservar `$H`. Crear `$E/resumen-revision-3.txt` y `$E/prueba-tarea-1.txt`. Restaurar `$E/verificacion-recortada.txt`. La bitácora fuente, la activa y el espejo se leen.

1. Contrasta los 4 674 bytes finales de `$H` con los primeros 4 674 bytes de `$V` y el hash sellado.
2. Si `$R2` aún tiene el hash del resumen de la revisión 3, conserva esos mismos bytes en `$RESUMEN`. Valida la copia antes de reemplazar `$R2` mediante un temporal en el mismo directorio. Si `$R2` ya tiene el hash fijo, comprueba también que el resumen archivado exista y tenga el hash esperado.
3. Ejecuta la prueba de histórico después de la restauración. El archivo de 261 líneas ya existe y se conserva byte a byte.

**Restauración y prueba completa.** Ejecuta este bloque. La primera comprobación `copia_fija_ok` da rojo en el estado recibido y selecciona la restauración. El resultado final esperado es `HISTORIAL_OK`, salida `0`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  test "$(hash < "$ORIGINAL")" = "$HASH_ORIGINAL"
  test "$(tail -c 4674 "$H" | hash)" = "$HASH_R2"
  cmp -s <(tail -c 4674 "$H") <(head -c 4674 "$V")

  if ! copia_fija_ok; then
    test "$(hash < "$R2")" = "$HASH_RESUMEN"
    if [[ ! -e "$RESUMEN" ]]; then
      (set -o noclobber; cat "$R2" > "$RESUMEN")
    fi
    cmp -s "$R2" "$RESUMEN"
    temporal=$(mktemp "$E/copia-fija.XXXXXX")
    trap 'rm -f -- "$temporal"' EXIT
    tail -c 4674 "$H" > "$temporal"
    test "$(hash < "$temporal")" = "$HASH_R2"
    mv -T -- "$temporal" "$R2"
  fi

  test "$(hash < "$RESUMEN")" = "$HASH_RESUMEN"
  test "$(wc -l < "$RESUMEN")" -eq 94
  test "$(wc -c < "$RESUMEN")" -eq 20078
  copia_fija_ok
  cmp -s "$H" <(cat "$ORIGINAL" "$R2")
  cmp -s "$V" "$M"
  test "$(wc -l < "$H")" -eq 261
  test "$(wc -c < "$H")" -eq 33984
  sed -n '133p' "$H" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=1'
  sed -n '153p' "$H" | grep -q '^FINAL-OK.*52361780723628d313e8198da34ae855e79046af'
  sed -n '233p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '235p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  printf '%s\n' HISTORIAL_OK | tee "$E/prueba-tarea-1.txt"
)
```

**Aceptación.** La concatenación conserva las dos rondas, incluidas las salidas fallidas y el `FINAL-OK` histórico. La activa y el espejo coinciden. La copia fija tiene 30 líneas, 4 674 bytes y su hash sellado en la ruta consumida por las tareas 1, 3 y 4. El resumen anterior tiene su propio nombre y su hash original.

## Tarea 2: Registrar el fallo de colación y probar la secuencia completa

**Archivos.** Crear o ampliar `$D/bloqueo.md`. Anexar a `$A` la constancia del centinela. `verificar.sh` anexa a `$V` y `$M`. Conservar `bloqueo-ronda2.md` como evidencia de la ronda anterior.

1. Ejecuta el bloque de abajo completo y una vez. El bloque instala el registro literal si falta. Si el encabezado existe, exige un único ejemplar con los seis renglones exactos.
2. El comando registrado por `verificar.sh` valida el registro y las dos marcas **dentro del mismo bloque** que comprueba el árbol. Sus tres líneas de salida quedan en orden. La prueba exterior compara el bloque nuevo completo y, al final, la activa con el espejo.
3. El archivo `bloqueo.md` activa el rechazo documentado de `revisar` y `confirmar`. Deja la constancia del centinela que escribe el comando. La revisión automatizada queda bloqueada en la ruta sellada. Conserva el registro en esa ruta y entrega las pruebas directas para revisión del arquitecto.

**Prueba completa y comando de verificación.** Antes de la corrección falta el registro en `$B`, y la salida histórica de la línea 268 carece de las dos comprobaciones previas. La prueba exige la siguiente secuencia nueva, en una ejecución con salida `0`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  bitacora_cerrada

  BLOQUE_COLACION=$(cat <<'MARKDOWN'
## Bloqueo histórico de la tarea 1 de r4

- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
MARKDOWN
)
  encabezado=${BLOQUE_COLACION%%$'\n'*}
  if [[ ! -f "$B" ]] || ! grep -Fxq -- "$encabezado" "$B"; then
    printf '\n%s\n' "$BLOQUE_COLACION" >> "$B"
  fi

  constancia='- Revisión automatizada bloqueada por el centinela `bloqueo.md` (`claude-arquitecto.sh:1131–1135`, salida 1 antes del diff). Evidencia disponible para revisión directa.'
  if ! grep -Fxq -- "$constancia" "$A"; then
    printf '\n## Estado de la revisión automatizada\n\n%s\n' "$constancia" >> "$A"
  fi

  export BLOQUE_COLACION
  antes=$(wc -l < "$V")
  comando=$(cat <<'BASH'
set -euo pipefail
d=.superpowers/minimax/data-py-typespec-real-r4
b="$d/bloqueo.md"
v="$d/verificacion.txt"
cabecera=${BLOQUE_COLACION%%$'\n'*}
test "$LC_ALL" = C
test "$(grep -Fxc -- "$cabecera" "$b")" -eq 1
awk -v cabecera="$cabecera" '$0 == cabecera { quedan=6 } quedan > 0 { print; --quedan }' "$b" |
  cmp -s - <(printf '%s\n' "$BLOQUE_COLACION")
printf '%s\n' BLOQUEO_HISTORICO_OK
sed -n '2p' "$v" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
sed -n '4p' "$v" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
printf '%s\n' MARCAS_HISTORICAS_OK
h=$(git rev-parse HEAD)
f=data-py/tests/test_requerimientos_tsp.py
test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
test "$(git hash-object "$f")" = "$(git rev-parse "413480bc:$f")"
rutas=$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 "$h" | sort)
test "$rutas" = "$(printf '%s\n' .github/workflows/data-py.yml "$f")"
printf 'ARBOL_OK %s\n' "$h"
BASH
)
  LC_ALL=C bash "$S/verificar.sh" "$slug" 2 "$comando"
  tail -n "+$((antes + 1))" "$V" | cmp -s - <(
    printf '%s\n' \
      "### VERIFICAR inicio tarea=2 rojo=0 cmd=${comando//$'\n'/ }" \
      BLOQUEO_HISTORICO_OK MARCAS_HISTORICAS_OK "ARBOL_OK $SELLADO" \
      '### VERIFICAR fin tarea=2 rojo=0 exit=0'
  )
  prefijo_intacto
  cmp -s "$V" "$M"
  printf '%s\n' ESPEJO_OK
)
```

**Aceptación.** Un único bloque literal en `bloqueo.md`, las marcas de las líneas 2 y 4 intactas, `BLOQUEO_HISTORICO_OK`, `MARCAS_HISTORICAS_OK`, `ARBOL_OK 0b9c91af8b3aa5fd038a40cff50827cefd49994a` y `ESPEJO_OK`, en ese orden. El bloque nuevo y la invocación con `LC_ALL=C` quedan acreditados. El anexo documenta el centinela como bloqueo de la revisión automatizada.

## Tarea 3: Conservar las cuatro verificaciones locales aprobadas

**Archivos.** Crear `$E/prueba-tarea-3.txt`. Leer `$V`, `$M` y `$R2`. Reutiliza las verificaciones ya acreditadas en las líneas 5–25 y comprueba el árbol actual. Esta tarea no ejecuta nuevamente los escáneres.

**Prueba completa y comando de verificación.** Ejecuta el bloque después de restaurar la copia fija. Salida esperada `VERIFICACIONES_LOCALES_OK`, código `0`.

```bash
(
  set -euo pipefail
  test "$(git rev-parse --show-toplevel)" = "$ROOT"
  test "$(git rev-parse HEAD)" = "$SELLADO"
  test -z "$(git status --short --untracked-files=all)"
  prefijo_intacto
  cmp -s "$V" "$M"
  copia_fija_ok
  sed -n '5p' "$V" | grep -Fq 'universal-pattern-detector --with-semgrep'
  sed -n '7p' "$V" | grep -Fxq "Objetivo: $ROOT/data-py/tests/test_requerimientos_tsp.py"
  sed -n '8p' "$V" | grep -Eq '^Alcance: +archivo · 1 archivos analizados · semgrep: /'
  sed -n '9p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO'
  sed -n '13p' "$V" | grep -Fq "red-team-fuzzer --base $BASE ."
  sed -n '15p' "$V" | grep -Fxq "Objetivo: $ROOT"
  sed -n '16p' "$V" | grep -Eq '^Alcance: +diff contra c4830398d8a9 · 2 archivos analizados$'
  sed -n '17p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO'
  sed -n '21p' "$V" | grep -Fq 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'
  sed -n '22p' "$V" | grep -q '^Política de workflows OK'
  sed -n '24p' "$V" | grep -Fq 'git status --short --untracked-files=all'
  for linea in 12 20 23 25; do
    sed -n "${linea}p" "$V" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=0'
  done
  printf '%s\n' VERIFICACIONES_LOCALES_OK | tee "$E/prueba-tarea-3.txt"
)
```

**Aceptación.** Un archivo Python analizado con Semgrep, dos archivos analizados por el fuzzer contra la base explícita, cero hallazgos de todas las severidades informadas, `actionlint` y política en verde, y árbol limpio en el SHA sellado.

## Tarea 4: Corregir la autoría de los dos bloques históricos

**Archivos.** Modificar únicamente el cuerpo de `## Atribución de consultas a GitHub` en `$A`. Crear `$E/prueba-tarea-4.txt`.

1. Ubica el encabezado existente en `anexo-ronda2.md:105`. Sustituye sus cinco viñetas originales de las líneas 107–111 por estas tres. El contraste entre el reporte y el anexo es la fuente de `autor=no acreditado` para cada rango.

   ```markdown
   - verificacion.txt:26–27 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
   - verificacion.txt:28–30 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
   - Validación de GitHub: reservada al arquitecto.
   ```

2. Conserva el relato de MiniMax en `anexo-ronda2.md:89–99` para las consultas posteriores. Los dos desvíos atribuidos a los rangos `26–27` y `28–30` se retiran de la sección. Los bloques históricos de la bitácora se conservan.

**Prueba completa y comando de verificación.** Ejecútala antes y después del reemplazo. Antes falla la comparación literal de la sección. Después imprime `ATRIBUCION_DOCUMENTADA`, código `0`.

```bash
(
  set -euo pipefail
  test "$(grep -Fxc '## Atribución de consultas a GitHub' "$A")" -eq 1
  awk '
    $0 == "## Atribución de consultas a GitHub" { dentro=1; next }
    dentro && /^## / { exit }
    dentro && NF { print }
  ' "$A" | cmp -s - <(cat <<'MARKDOWN'
- verificacion.txt:26–27 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
- verificacion.txt:28–30 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
- Validación de GitHub: reservada al arquitecto.
MARKDOWN
  )
  sed -n '66,70p' "$D/reporte.md" | grep -Fq 'Queda pendiente'
  sed -n '73p' "$A" | grep -Fq 'gh` solo en modo lectura'
  sed -n '89,93p' "$A" | grep -Fq 'MiniMax las ejecutó en esta ronda'
  prefijo_intacto
  copia_fija_ok
  printf '%s\n' ATRIBUCION_DOCUMENTADA | tee "$E/prueba-tarea-4.txt"
)
```

**Aceptación.** Los dos rangos históricos tienen `autor=no acreditado` con ambas referencias exactas. El desvío acreditado de las consultas nuevas sigue documentado. La prueba conserva el prefijo histórico íntegro y verifica la copia fija restaurada.

## Tarea 5: Ejecutar el paso estricto del PR con los dos SHA completos

**Solo arquitecto. Archivos.** Anexar el bloqueo a `$B` y guardar el recibo en `$E/paso-estricto-1-r4.txt`. La bitácora activa y el espejo se leen. GitHub se consulta en modo lectura. El paso 0 queda acreditado por la referencia local `origin/ci/data-py-typespec-real`, que contiene el SHA revisado.

1. Ejecuta el comando desde el worktree sellado. La primera consulta recupera `headRefName` y `headRefOid` juntos. Valida el formato de ambos SHA y compáralos antes de cualquier llamada a `gh pr checks`.
2. Si divergen, escribe los SHA completos en `$B`, imprime `checks=omitidos` y sale con `1`. Conserva ese código real en el recibo externo. La prueba exterior valida el `1` esperado y la ausencia de escrituras a la bitácora.
3. Si coinciden, exige la rama correcta, espera los checks y exige que todos estén en `pass` o `skipping`, con el job nombrado en `pass`. Consulta los dos campos juntos otra vez al terminar. Si la consulta inicial falla o devuelve datos inválidos, registra el error real y deja el paso pendiente. El SHA histórico sirve como expectativa, jamás como sustituto de la respuesta.

**Prueba completa y comando de verificación.** Ejecuta el bloque como arquitecto. El shell interno devuelve `1` con los SHA documentados. La prueba exterior devuelve `0` al acreditar ese bloqueo.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  antes=$(hash < "$V")
  git merge-base --is-ancestor "$SELLADO" origin/ci/data-py-typespec-real
  evidencia="$E/paso-estricto-1-r4.txt"
  printf 'autor=arquitecto | fecha=%s\n' "$(date -u +%FT%TZ)" > "$evidencia"

  codigo=0
  GH_DEBUG= GH_PROMPT_DISABLED=1 bash -s -- "$SELLADO" "$B" \
    >> "$evidencia" <<'BASH' || codigo=$?
set -euo pipefail
sellado=$1
bloqueo=$2
repo=Hefesto-spa/hefesto-scaffold
job='Tests, tipos y seguridad del motor de datos'
head=$(git rev-parse HEAD)
test "$head" = "$sellado"

if respuesta=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid); then
  if ! rama=$(jq -er '.headRefName | strings | select(length > 0)' <<< "$respuesta") ||
     ! remoto=$(jq -er '.headRefOid | strings | select(test("^[0-9a-f]{40}$"))' <<< "$respuesta"); then
    printf '%s\n' 'Paso estricto 1 pendiente | respuesta inválida del PR #214' | tee -a "$bloqueo"
    exit 2
  fi
else
  error_gh=$?
  printf 'Paso estricto 1 pendiente | gh pr view #214 | exit=%s\n' "$error_gh" | tee -a "$bloqueo"
  exit 2
fi

printf 'PR #214 | headRefName=%s | headRefOid=%s | HEAD=%s\n' "$rama" "$remoto" "$head"
if [[ "$remoto" != "$head" ]]; then
  linea="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remoto | HEAD=$head"
  if [[ ! -f "$bloqueo" ]] || ! grep -Fxq -- "$linea" "$bloqueo"; then
    printf '%s\n' "$linea" >> "$bloqueo"
  fi
  printf '%s\n' "$linea" 'checks=omitidos'
  exit 1
fi

test "$rama" = ci/data-py-typespec-real
gh pr checks 214 -R "$repo" --watch --interval 300 >/dev/null
checks=$(gh pr checks 214 -R "$repo" --json name,bucket)
jq -e --arg job "$job" '
  length > 0 and all(.[]; .bucket == "pass" or .bucket == "skipping")
  and ([.[] | select(.name == $job) | .bucket] == ["pass"])
' <<< "$checks" >/dev/null
respuesta=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid)
jq -e --arg rama "$rama" --arg sha "$head" \
  '.headRefName == $rama and .headRefOid == $sha' <<< "$respuesta" >/dev/null
test "$(git rev-parse HEAD)" = "$head"
printf 'PASO_ESTRICTO_1_OK %s\n' "$head"
BASH
  printf 'exit=%s\n' "$codigo" >> "$evidencia"

  test "$(hash < "$V")" = "$antes"
  cmp -s "$V" "$M"
  if [[ "$codigo" -eq 0 ]]; then
    test "$(tail -n 2 "$evidencia" | head -n 1)" = "PASO_ESTRICTO_1_OK $SELLADO"
    printf 'PASO_ESTRICTO_1_OK %s\n' "$SELLADO"
    exit 0
  fi

  remoto_documentado=72564fce03527dee6b957c4f714802a6b385488b
  linea="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remoto_documentado | HEAD=$SELLADO"
  test "$codigo" -eq 1
  tail -n +2 "$evidencia" | cmp -s - <(
    printf '%s\n' \
      "PR #214 | headRefName=ci/data-py-typespec-real | headRefOid=$remoto_documentado | HEAD=$SELLADO" \
      "$linea" 'checks=omitidos' 'exit=1'
  )
  grep -Fxq -- "$linea" "$B"
  printf '%s\n' "$linea" 'checks=omitidos' 'exit=1'
)
```

**Aceptación.** Con los SHA documentados, `bloqueo.md` contiene ambos SHA completos y el recibo acredita una sola consulta inicial con los dos campos, ninguna consulta de checks y `exit=1` real. Los bloques históricos `28–30` y `287–289` permanecen intactos. Una aprobación futura requiere todos los checks definidos arriba y la igualdad de los SHA. Si GitHub devuelve un SHA distinto de los dos documentados, conserva el bloqueo con los valores observados y reporta la divergencia de la expectativa.

## Tarea 6: Acreditar el run exacto mediante una ejecución del arquitecto

**Solo arquitecto. Archivos.** Anexar a `$A`. `verificar.sh` anexa a `$V` y `$M`. Anexar a `$B` si la validación queda pendiente. Esta tarea se ejecuta aunque el paso estricto 1 esté bloqueado.

1. Ejecuta el comando sellado de abajo con etiqueta `final`. Conserva las líneas 26–27 y 276–289 como historial. La atribución nueva usa exclusivamente el rango anexado por esta ejecución.
2. El comando prueba el run `47265693971` de `data-py.yml`, evento `pull_request`, SHA sellado, estado `completed` y conclusión `success`. Exige exactamente un job con el nombre indicado, etiqueta `ubuntu-24.04` y conclusión `success`. Procesa los logs en la tubería y registra las dos líneas de Pytest comprobadas.
3. La prueba exterior compara el bloque nuevo completo, incluidas las dos líneas `PASSED`, la salida `PASO_2_OK` y la marca de cierre. Solo después añade la constancia de autoría, fecha UTC y rango inclusivo. Si GitHub ya no entrega el run o sus logs, el rango nuevo conserva el error real y el anexo registra la validación pendiente con el código. Si GitHub devuelve una lista vacía y `jq` falla sin salida, el código real y el rango son la evidencia del fallo.

**Prueba completa y comando de verificación.** Salida esperada en verde, código `0`, las dos líneas `PASSED` y `PASO_2_OK run=47265693971 head=0b9c91af8b3aa5fd038a40cff50827cefd49994a runner=ubuntu-24.04`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  bitacora_cerrada
  inicio=$(($(wc -l < "$V") + 1))
  momento=$(date -u +%FT%TZ)

  comando=$(cat <<'BASH'
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job="Tests, tipos y seguridad del motor de datos"
  id=47265693971
  h=$(git rev-parse HEAD)
  test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  runs=$(gh run list -R "$repo" --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --commit "$h" --json databaseId,headSha,event,status,conclusion)
  jq -e --arg sha "$h" --argjson id "$id" '
    any(.[]; .databaseId == $id and .headSha == $sha and .event == "pull_request"
      and .status == "completed" and .conclusion == "success")
  ' <<< "$runs" >/dev/null
  jobs=$(gh api --paginate --slurp "repos/$repo/actions/runs/$id/jobs")
  job_id=$(jq -er --arg job "$job" '
    [.[].jobs[] | select(.name == $job)] |
    select(length == 1) | .[0] |
    select(.labels == ["ubuntu-24.04"] and .conclusion == "success") | .id
  ' <<< "$jobs")
  gh run view "$id" -R "$repo" --job "$job_id" --log | awk '
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_compila_con_typespec_real[[:space:]]*$/ { good=1 }
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila[[:space:]]*$/ { bad=1 }
    /(^|[[:space:]])(SKIPPED|FAILED) .*tests\/test_requerimientos_tsp\.py/ { rejected=1 }
    END {
      if (!good || !bad || rejected) exit 1
      print "PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real"
      print "PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila"
    }
  '
  printf "PASO_2_OK run=%s head=%s runner=ubuntu-24.04\n" "$id" "$h"
BASH
)
  codigo=0
  GH_DEBUG= GH_PROMPT_DISABLED=1 LC_ALL=C \
    bash "$S/verificar.sh" "$slug" final "$comando" || codigo=$?
  fin=$(wc -l < "$V")
  prefijo_intacto
  cmp -s "$V" "$M"

  if (( fin >= inicio )); then
    rango="verificacion.txt:$inicio–$fin"
    sed -n "${fin}p" "$V" |
      grep -Fxq "### VERIFICAR fin tarea=final rojo=0 exit=$codigo"
  else
    rango='sin bloque nuevo'
  fi

  if (( codigo != 0 )); then
    constancia="- Paso 2 pendiente | autor=arquitecto | fecha=$momento | evidencia=$rango | exit=$codigo"
    printf '%s\n' "$constancia" >> "$B"
    printf '\n## Validación del run por el arquitecto\n\n%s\n' "$constancia" >> "$A"
    exit "$codigo"
  fi

  test "$fin" -eq "$((inicio + 4))"
  sed -n "${inicio},${fin}p" "$V" | cmp -s - <(
    printf '%s\n' \
      "### VERIFICAR inicio tarea=final rojo=0 cmd=${comando//$'\n'/ }" \
      'PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real' \
      'PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila' \
      "PASO_2_OK run=47265693971 head=$SELLADO runner=ubuntu-24.04" \
      '### VERIFICAR fin tarea=final rojo=0 exit=0'
  )
  constancia="- Paso 2 validado | autor=arquitecto | fecha=$momento | evidencia=$rango | exit=0"
  printf '\n## Validación del run por el arquitecto\n\n%s\n' "$constancia" >> "$A"
  grep -Fxq -- "$constancia" "$A"
)
```

**Aceptación.** El bloque nuevo del arquitecto contiene las dos salidas exactas de Pytest y `PASO_2_OK`. El anexo vincula ese bloque a la autoría, fecha UTC y rango. Si falla la consulta o la descarga, la validación sigue pendiente y el error real queda asociado a la ejecución. Las verificaciones de MiniMax de las líneas 276–289 siguen disponibles como historial del desvío.

## Cambios al plan

- Los criterios de aceptación se mantienen. Las pruebas nuevas acreditan la secuencia que faltaba, el origen de la copia fija y la diferencia entre evidencia histórica y ejecución del arquitecto.
- El registro literal en `bloqueo.md` y el acceso a `revisar` o `confirmar` son incompatibles con el script instalado. Se conserva la ruta sellada, se documenta el bloqueo del centinela y se entregan pruebas directas. El script de revisión también reutiliza el nombre de la copia fija para su resumen. El resumen de la revisión 3 se archiva antes de restaurar esa ruta.
- Los SHA de la revisión anterior impiden un cierre estricto en verde con esos datos. El resultado esperado del comando del arquitecto es el bloqueo con salida `1`. La comprobación del run mantiene su propio resultado. Esta replanificación verificó las fuentes locales en lectura y deja las consultas vivas de GitHub a las tareas 5 y 6.

## Fuera de alcance

- Cambios en código, tests Python, workflows, dependencias, escáneres, scripts del arquitecto, planes sellados anteriores y commits del carril. El diff rastreado previsto es de **0 bytes**.
- Reescribir la evidencia histórica, modificar la bitácora fuente del otro worktree, mover `HEAD` o la rama publicada, abrir o reabrir PR, hacer push o emitir `FINAL-OK` mientras el paso estricto esté bloqueado.
- Sustituir o retirar el centinela, desactivar compuertas, ejecutar el generador de contexto mientras `verificacion-recortada.txt` sea la copia fija, o aumentar `CARGA_MAX_TRABAJOS` y `CARGA_MAX_HOLGADO`.
- Para MiniMax, `gh`, red y Docker. Para todo el carril, crear `data-py/.venv` o acceder a archivos de credenciales o llaves.

PLAN_LISTO
# Plan r4 — Evidencia de TypeSpec real en Data PY

## Diagnóstico

- El worktree sellado tiene `HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a` y el árbol está limpio. Desde `c4830398d8a9238a0f9fe715433cd333b75c7e09` cambian únicamente `.github/workflows/data-py.yml` y `data-py/tests/test_requerimientos_tsp.py`. El workflow desactiva la persistencia de credenciales del checkout, instala las dependencias de TypeSpec con `npm ci` y ejecuta Pytest con `CI=true` y `HEFESTO_TSP_DIR`. El lock fija `@typespec/compiler` en `1.18.0`. Los dos tests comprueban el resultado completo de compilar TypeSpec válido e inválido. `.github/workflows/data-py.yml:55–59,87–103`, `schemas/typespec/package-lock.json:9`, `data-py/tests/test_requerimientos_tsp.py:11–17,130–139`.
- El histórico de 261 líneas ya coincide con la concatenación sellada. La bitácora activa tiene 289 líneas y 43 600 bytes, idénticos a su espejo. La copia fija de 30 líneas y 4 674 bytes sigue íntegra al principio de la bitácora y al final del histórico. La ruta `verificacion-recortada.txt` contiene ahora el resumen automático de 94 líneas y 20 078 bytes. El revisor borra y regenera ese nombre al preparar su contexto. `historial-r4.txt:232–261`, `verificacion.txt:1–30`, `claude-arquitecto.sh:1252–1266`, `revision-3.md`, punto 2.
- **[REPETIDO]** La primera comprobación del árbol falló por el orden de colación y la segunda pasó con `LC_ALL=C`. El registro retrospectivo quedó en `bloqueo-ronda2.md`. La línea 268 acredita el árbol, pero la secuencia anterior no acredita el registro literal, las dos marcas históricas y la comparación final con el espejo. El revisor sale con `1` al encontrar `bloqueo.md`, antes de revisar el diff. `verificacion.txt:1–4,267–269`, `anexo-ronda2.md:31–44,77–83`, `bloqueo-ronda2.md:10–15`, `claude-arquitecto.sh:1131–1135`.
- Las cuatro verificaciones locales de la ronda sellada ya existen. El detector con Semgrep cubrió el archivo Python y el fuzzer cubrió los dos archivos contra la base explícita. Las salidas registran cero hallazgos de todas las severidades informadas. El `FINAL-OK` del histórico corresponde al otro worktree y a otro SHA. `verificacion.txt:5–25`, `historial-r4.txt:133,153`, `/usr/local/bin/universal-pattern-detector:1586,1789`, `/usr/local/bin/red-team-fuzzer:199–213,592–609`, `critica-codex-20261204T011219.md:2577–2593`.
- **[REPETIDO]** Ninguna fuente identifica al ejecutor de los dos bloques históricos de GitHub. El reporte del constructor dejó esos pasos pendientes y el anexo registra uso de `gh` en lectura. La declaración explícita de MiniMax corresponde a las consultas posteriores. `reporte.md:66–70`, `anexo-ronda2.md:73,89–99,105–111`, `verificacion.txt:26–30,276–289`.
- **[REPETIDO]** El último bloque del paso estricto consultó solo `headRefOid` y terminó con `exit=0`. El SHA remoto documentado es `72564fce03527dee6b957c4f714802a6b385488b`. El run `47265693971` aporta evidencia histórica del SHA sellado. Sus dos `PASSED` están en la bitácora, pero la ejecución por el arquitecto sigue pendiente. `anexo-ronda2.md:46–66,89–99`, `verificacion.txt:276–289`, `revision-3.md`, puntos 4 y 5.

## Patrones de diseño (Refactoring Guru)

**No**. El trabajo restaura artefactos y verifica contratos existentes de la bitácora, Git y GitHub.

## Entorno

Ejecuta las tareas en orden. MiniMax ejecuta las tareas 1 a 4 con herramientas locales. El arquitecto ejecuta las tareas 5 y 6. Cada bloque de prueba se pega completo en Bash después de cargar este entorno.

```bash
ROOT=/home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
cd "$ROOT" || exit 1
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
slug=data-py-typespec-real-r4
D="$ROOT/.superpowers/minimax/$slug"
E="/home/cesar/.local/state/minimax-arquitecto/hefesto-tsp-ci-sellado-4023c55b17d0/$slug"
V="$D/verificacion.txt"
M="$E/verificacion.espejo"
H="$D/historial-r4.txt"
B="$D/bloqueo.md"
A="$D/anexo-ronda2.md"
ORIGINAL="/home/cesar/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/$slug/verificacion.txt"
R2="$E/verificacion-recortada.txt"
RESUMEN="$E/resumen-revision-3.txt"
BASE=c4830398d8a9238a0f9fe715433cd333b75c7e09
SELLADO=0b9c91af8b3aa5fd038a40cff50827cefd49994a
HASH_ORIGINAL=e7e1dfff7cfbe363905759d3d41cfbc3c4453d758cdc7b5b216fb36d42210eef
HASH_R2=17571bc1ec5c2308b91ce8519cbb3c0c6b17777891bc38522cd6f55d1c9fcfdc
HASH_RESUMEN=e56654f6b5e4c81017f92c66aa794fce701ac6aa07635f163063d68c0d7be3d8
HASH_ACTIVA=cf3d13221a67e4ce544ecb974acb5f042fbe67c3941cbc0eee992e2bc04cba27
export LC_ALL=C

hash() { sha256sum | cut -d' ' -f1; }
prefijo_intacto() { test "$(head -c 43600 "$V" | hash)" = "$HASH_ACTIVA"; }
copia_fija_ok() {
  test "$(wc -l < "$R2")" -eq 30 &&
  test "$(wc -c < "$R2")" -eq 4674 &&
  test "$(hash < "$R2")" = "$HASH_R2" &&
  cmp -s "$R2" <(head -c 4674 "$V")
}
bitacora_cerrada() {
  local ultima
  ultima=$(awk '/^### VERIFICAR / { print NR ": " $0 }' "$V" | tail -n 1)
  if [[ "$ultima" == *': ### VERIFICAR fin '* ]]; then
    return 0
  fi
  printf 'Bitácora sin cierre verificable | última marca=%s\n' \
    "${ultima%%: *}" >> "$B"
  return 1
}
```

Ejecuta las pruebas en serie, sin otra construcción o revisión del mismo slug. Las únicas escrituras nuevas en la bitácora activa pasan por `verificar.sh`. Ante una prueba local inesperadamente fallida, registra en `bloqueo.md` la tarea, el código real y la salida pertinente sin secretos. Si hay un bloque abierto, conserva sus bytes, registra la línea y detente. Las condiciones esperadas de bloqueo remoto tienen su tratamiento en las tareas 5 y 6.

## Tarea 1: Conservar el histórico y restituir la copia fija

**Archivos.** Conservar `$H`. Crear `$E/resumen-revision-3.txt` y `$E/prueba-tarea-1.txt`. Restaurar `$E/verificacion-recortada.txt`. La bitácora fuente, la activa y el espejo se leen.

1. Contrasta los 4 674 bytes finales de `$H` con los primeros 4 674 bytes de `$V` y el hash sellado.
2. Si `$R2` aún tiene el hash del resumen de la revisión 3, conserva esos mismos bytes en `$RESUMEN`. Valida la copia antes de reemplazar `$R2` mediante un temporal en el mismo directorio. Si `$R2` ya tiene el hash fijo, comprueba también que el resumen archivado exista y tenga el hash esperado.
3. Ejecuta la prueba de histórico después de la restauración. El archivo de 261 líneas ya existe y se conserva byte a byte.

**Restauración y prueba completa.** Ejecuta este bloque. La primera comprobación `copia_fija_ok` da rojo en el estado recibido y selecciona la restauración. El resultado final esperado es `HISTORIAL_OK`, salida `0`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  test "$(hash < "$ORIGINAL")" = "$HASH_ORIGINAL"
  test "$(tail -c 4674 "$H" | hash)" = "$HASH_R2"
  cmp -s <(tail -c 4674 "$H") <(head -c 4674 "$V")

  if ! copia_fija_ok; then
    test "$(hash < "$R2")" = "$HASH_RESUMEN"
    if [[ ! -e "$RESUMEN" ]]; then
      (set -o noclobber; cat "$R2" > "$RESUMEN")
    fi
    cmp -s "$R2" "$RESUMEN"
    temporal=$(mktemp "$E/copia-fija.XXXXXX")
    trap 'rm -f -- "$temporal"' EXIT
    tail -c 4674 "$H" > "$temporal"
    test "$(hash < "$temporal")" = "$HASH_R2"
    mv -T -- "$temporal" "$R2"
  fi

  test "$(hash < "$RESUMEN")" = "$HASH_RESUMEN"
  test "$(wc -l < "$RESUMEN")" -eq 94
  test "$(wc -c < "$RESUMEN")" -eq 20078
  copia_fija_ok
  cmp -s "$H" <(cat "$ORIGINAL" "$R2")
  cmp -s "$V" "$M"
  test "$(wc -l < "$H")" -eq 261
  test "$(wc -c < "$H")" -eq 33984
  sed -n '133p' "$H" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=1'
  sed -n '153p' "$H" | grep -q '^FINAL-OK.*52361780723628d313e8198da34ae855e79046af'
  sed -n '233p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
  sed -n '235p' "$H" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
  printf '%s\n' HISTORIAL_OK | tee "$E/prueba-tarea-1.txt"
)
```

**Aceptación.** La concatenación conserva las dos rondas, incluidas las salidas fallidas y el `FINAL-OK` histórico. La activa y el espejo coinciden. La copia fija tiene 30 líneas, 4 674 bytes y su hash sellado en la ruta consumida por las tareas 1, 3 y 4. El resumen anterior tiene su propio nombre y su hash original.

## Tarea 2: Registrar el fallo de colación y probar la secuencia completa

**Archivos.** Crear o ampliar `$D/bloqueo.md`. Anexar a `$A` la constancia del centinela. `verificar.sh` anexa a `$V` y `$M`. Conservar `bloqueo-ronda2.md` como evidencia de la ronda anterior.

1. Ejecuta el bloque de abajo completo y una vez. El bloque instala el registro literal si falta. Si el encabezado existe, exige un único ejemplar con los seis renglones exactos.
2. El comando registrado por `verificar.sh` valida el registro y las dos marcas **dentro del mismo bloque** que comprueba el árbol. Sus tres líneas de salida quedan en orden. La prueba exterior compara el bloque nuevo completo y, al final, la activa con el espejo.
3. El archivo `bloqueo.md` activa el rechazo documentado de `revisar` y `confirmar`. Deja la constancia del centinela que escribe el comando. La revisión automatizada queda bloqueada en la ruta sellada. Conserva el registro en esa ruta y entrega las pruebas directas para revisión del arquitecto.

**Prueba completa y comando de verificación.** Antes de la corrección falta el registro en `$B`, y la salida histórica de la línea 268 carece de las dos comprobaciones previas. La prueba exige la siguiente secuencia nueva, en una ejecución con salida `0`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  bitacora_cerrada

  BLOQUE_COLACION=$(cat <<'MARKDOWN'
## Bloqueo histórico de la tarea 1 de r4

- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
MARKDOWN
)
  encabezado=${BLOQUE_COLACION%%$'\n'*}
  if [[ ! -f "$B" ]] || ! grep -Fxq -- "$encabezado" "$B"; then
    printf '\n%s\n' "$BLOQUE_COLACION" >> "$B"
  fi

  constancia='- Revisión automatizada bloqueada por el centinela `bloqueo.md` (`claude-arquitecto.sh:1131–1135`, salida 1 antes del diff). Evidencia disponible para revisión directa.'
  if ! grep -Fxq -- "$constancia" "$A"; then
    printf '\n## Estado de la revisión automatizada\n\n%s\n' "$constancia" >> "$A"
  fi

  export BLOQUE_COLACION
  antes=$(wc -l < "$V")
  comando=$(cat <<'BASH'
set -euo pipefail
d=.superpowers/minimax/data-py-typespec-real-r4
b="$d/bloqueo.md"
v="$d/verificacion.txt"
cabecera=${BLOQUE_COLACION%%$'\n'*}
test "$LC_ALL" = C
test "$(grep -Fxc -- "$cabecera" "$b")" -eq 1
awk -v cabecera="$cabecera" '$0 == cabecera { quedan=6 } quedan > 0 { print; --quedan }' "$b" |
  cmp -s - <(printf '%s\n' "$BLOQUE_COLACION")
printf '%s\n' BLOQUEO_HISTORICO_OK
sed -n '2p' "$v" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=1'
sed -n '4p' "$v" | grep -Fxq '### VERIFICAR fin tarea=1 rojo=0 exit=0'
printf '%s\n' MARCAS_HISTORICAS_OK
h=$(git rev-parse HEAD)
f=data-py/tests/test_requerimientos_tsp.py
test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-tsp-ci-sellado
test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
test "$(git hash-object "$f")" = "$(git rev-parse "413480bc:$f")"
rutas=$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 "$h" | sort)
test "$rutas" = "$(printf '%s\n' .github/workflows/data-py.yml "$f")"
printf 'ARBOL_OK %s\n' "$h"
BASH
)
  LC_ALL=C bash "$S/verificar.sh" "$slug" 2 "$comando"
  tail -n "+$((antes + 1))" "$V" | cmp -s - <(
    printf '%s\n' \
      "### VERIFICAR inicio tarea=2 rojo=0 cmd=${comando//$'\n'/ }" \
      BLOQUEO_HISTORICO_OK MARCAS_HISTORICAS_OK "ARBOL_OK $SELLADO" \
      '### VERIFICAR fin tarea=2 rojo=0 exit=0'
  )
  prefijo_intacto
  cmp -s "$V" "$M"
  printf '%s\n' ESPEJO_OK
)
```

**Aceptación.** Un único bloque literal en `bloqueo.md`, las marcas de las líneas 2 y 4 intactas, `BLOQUEO_HISTORICO_OK`, `MARCAS_HISTORICAS_OK`, `ARBOL_OK 0b9c91af8b3aa5fd038a40cff50827cefd49994a` y `ESPEJO_OK`, en ese orden. El bloque nuevo y la invocación con `LC_ALL=C` quedan acreditados. El anexo documenta el centinela como bloqueo de la revisión automatizada.

## Tarea 3: Conservar las cuatro verificaciones locales aprobadas

**Archivos.** Crear `$E/prueba-tarea-3.txt`. Leer `$V`, `$M` y `$R2`. Reutiliza las verificaciones ya acreditadas en las líneas 5–25 y comprueba el árbol actual. Esta tarea no ejecuta nuevamente los escáneres.

**Prueba completa y comando de verificación.** Ejecuta el bloque después de restaurar la copia fija. Salida esperada `VERIFICACIONES_LOCALES_OK`, código `0`.

```bash
(
  set -euo pipefail
  test "$(git rev-parse --show-toplevel)" = "$ROOT"
  test "$(git rev-parse HEAD)" = "$SELLADO"
  test -z "$(git status --short --untracked-files=all)"
  prefijo_intacto
  cmp -s "$V" "$M"
  copia_fija_ok
  sed -n '5p' "$V" | grep -Fq 'universal-pattern-detector --with-semgrep'
  sed -n '7p' "$V" | grep -Fxq "Objetivo: $ROOT/data-py/tests/test_requerimientos_tsp.py"
  sed -n '8p' "$V" | grep -Eq '^Alcance: +archivo · 1 archivos analizados · semgrep: /'
  sed -n '9p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO'
  sed -n '13p' "$V" | grep -Fq "red-team-fuzzer --base $BASE ."
  sed -n '15p' "$V" | grep -Fxq "Objetivo: $ROOT"
  sed -n '16p' "$V" | grep -Eq '^Alcance: +diff contra c4830398d8a9 · 2 archivos analizados$'
  sed -n '17p' "$V" | grep -Fxq 'Hallazgos: 0 ALTO, 0 MEDIO'
  sed -n '21p' "$V" | grep -Fq 'actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh'
  sed -n '22p' "$V" | grep -q '^Política de workflows OK'
  sed -n '24p' "$V" | grep -Fq 'git status --short --untracked-files=all'
  for linea in 12 20 23 25; do
    sed -n "${linea}p" "$V" | grep -Fxq '### VERIFICAR fin tarea=final rojo=0 exit=0'
  done
  printf '%s\n' VERIFICACIONES_LOCALES_OK | tee "$E/prueba-tarea-3.txt"
)
```

**Aceptación.** Un archivo Python analizado con Semgrep, dos archivos analizados por el fuzzer contra la base explícita, cero hallazgos de todas las severidades informadas, `actionlint` y política en verde, y árbol limpio en el SHA sellado.

## Tarea 4: Corregir la autoría de los dos bloques históricos

**Archivos.** Modificar únicamente el cuerpo de `## Atribución de consultas a GitHub` en `$A`. Crear `$E/prueba-tarea-4.txt`.

1. Ubica el encabezado existente en `anexo-ronda2.md:105`. Sustituye sus cinco viñetas originales de las líneas 107–111 por estas tres. El contraste entre el reporte y el anexo es la fuente de `autor=no acreditado` para cada rango.

   ```markdown
   - verificacion.txt:26–27 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
   - verificacion.txt:28–30 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
   - Validación de GitHub: reservada al arquitecto.
   ```

2. Conserva el relato de MiniMax en `anexo-ronda2.md:89–99` para las consultas posteriores. Los dos desvíos atribuidos a los rangos `26–27` y `28–30` se retiran de la sección. Los bloques históricos de la bitácora se conservan.

**Prueba completa y comando de verificación.** Ejecútala antes y después del reemplazo. Antes falla la comparación literal de la sección. Después imprime `ATRIBUCION_DOCUMENTADA`, código `0`.

```bash
(
  set -euo pipefail
  test "$(grep -Fxc '## Atribución de consultas a GitHub' "$A")" -eq 1
  awk '
    $0 == "## Atribución de consultas a GitHub" { dentro=1; next }
    dentro && /^## / { exit }
    dentro && NF { print }
  ' "$A" | cmp -s - <(cat <<'MARKDOWN'
- verificacion.txt:26–27 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
- verificacion.txt:28–30 | autor=no acreditado | fuente=discrepancia entre reporte.md:66–70 y anexo-ronda2.md:73
- Validación de GitHub: reservada al arquitecto.
MARKDOWN
  )
  sed -n '66,70p' "$D/reporte.md" | grep -Fq 'Queda pendiente'
  sed -n '73p' "$A" | grep -Fq 'gh` solo en modo lectura'
  sed -n '89,93p' "$A" | grep -Fq 'MiniMax las ejecutó en esta ronda'
  prefijo_intacto
  copia_fija_ok
  printf '%s\n' ATRIBUCION_DOCUMENTADA | tee "$E/prueba-tarea-4.txt"
)
```

**Aceptación.** Los dos rangos históricos tienen `autor=no acreditado` con ambas referencias exactas. El desvío acreditado de las consultas nuevas sigue documentado. La prueba conserva el prefijo histórico íntegro y verifica la copia fija restaurada.

## Tarea 5: Ejecutar el paso estricto del PR con los dos SHA completos

**Solo arquitecto. Archivos.** Anexar el bloqueo a `$B` y guardar el recibo en `$E/paso-estricto-1-r4.txt`. La bitácora activa y el espejo se leen. GitHub se consulta en modo lectura. El paso 0 queda acreditado por la referencia local `origin/ci/data-py-typespec-real`, que contiene el SHA revisado.

1. Ejecuta el comando desde el worktree sellado. La primera consulta recupera `headRefName` y `headRefOid` juntos. Valida el formato de ambos SHA y compáralos antes de cualquier llamada a `gh pr checks`.
2. Si divergen, escribe los SHA completos en `$B`, imprime `checks=omitidos` y sale con `1`. Conserva ese código real en el recibo externo. La prueba exterior valida el `1` esperado y la ausencia de escrituras a la bitácora.
3. Si coinciden, exige la rama correcta, espera los checks y exige que todos estén en `pass` o `skipping`, con el job nombrado en `pass`. Consulta los dos campos juntos otra vez al terminar. Si la consulta inicial falla o devuelve datos inválidos, registra el error real y deja el paso pendiente. El SHA histórico sirve como expectativa, jamás como sustituto de la respuesta.

**Prueba completa y comando de verificación.** Ejecuta el bloque como arquitecto. El shell interno devuelve `1` con los SHA documentados. La prueba exterior devuelve `0` al acreditar ese bloqueo.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  antes=$(hash < "$V")
  git merge-base --is-ancestor "$SELLADO" origin/ci/data-py-typespec-real
  evidencia="$E/paso-estricto-1-r4.txt"
  printf 'autor=arquitecto | fecha=%s\n' "$(date -u +%FT%TZ)" > "$evidencia"

  codigo=0
  GH_DEBUG= GH_PROMPT_DISABLED=1 bash -s -- "$SELLADO" "$B" \
    >> "$evidencia" <<'BASH' || codigo=$?
set -euo pipefail
sellado=$1
bloqueo=$2
repo=Hefesto-spa/hefesto-scaffold
job='Tests, tipos y seguridad del motor de datos'
head=$(git rev-parse HEAD)
test "$head" = "$sellado"

if respuesta=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid); then
  if ! rama=$(jq -er '.headRefName | strings | select(length > 0)' <<< "$respuesta") ||
     ! remoto=$(jq -er '.headRefOid | strings | select(test("^[0-9a-f]{40}$"))' <<< "$respuesta"); then
    printf '%s\n' 'Paso estricto 1 pendiente | respuesta inválida del PR #214' | tee -a "$bloqueo"
    exit 2
  fi
else
  error_gh=$?
  printf 'Paso estricto 1 pendiente | gh pr view #214 | exit=%s\n' "$error_gh" | tee -a "$bloqueo"
  exit 2
fi

printf 'PR #214 | headRefName=%s | headRefOid=%s | HEAD=%s\n' "$rama" "$remoto" "$head"
if [[ "$remoto" != "$head" ]]; then
  linea="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remoto | HEAD=$head"
  if [[ ! -f "$bloqueo" ]] || ! grep -Fxq -- "$linea" "$bloqueo"; then
    printf '%s\n' "$linea" >> "$bloqueo"
  fi
  printf '%s\n' "$linea" 'checks=omitidos'
  exit 1
fi

test "$rama" = ci/data-py-typespec-real
gh pr checks 214 -R "$repo" --watch --interval 300 >/dev/null
checks=$(gh pr checks 214 -R "$repo" --json name,bucket)
jq -e --arg job "$job" '
  length > 0 and all(.[]; .bucket == "pass" or .bucket == "skipping")
  and ([.[] | select(.name == $job) | .bucket] == ["pass"])
' <<< "$checks" >/dev/null
respuesta=$(gh pr view 214 -R "$repo" --json headRefName,headRefOid)
jq -e --arg rama "$rama" --arg sha "$head" \
  '.headRefName == $rama and .headRefOid == $sha' <<< "$respuesta" >/dev/null
test "$(git rev-parse HEAD)" = "$head"
printf 'PASO_ESTRICTO_1_OK %s\n' "$head"
BASH
  printf 'exit=%s\n' "$codigo" >> "$evidencia"

  test "$(hash < "$V")" = "$antes"
  cmp -s "$V" "$M"
  if [[ "$codigo" -eq 0 ]]; then
    test "$(tail -n 2 "$evidencia" | head -n 1)" = "PASO_ESTRICTO_1_OK $SELLADO"
    printf 'PASO_ESTRICTO_1_OK %s\n' "$SELLADO"
    exit 0
  fi

  remoto_documentado=72564fce03527dee6b957c4f714802a6b385488b
  linea="Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=$remoto_documentado | HEAD=$SELLADO"
  test "$codigo" -eq 1
  tail -n +2 "$evidencia" | cmp -s - <(
    printf '%s\n' \
      "PR #214 | headRefName=ci/data-py-typespec-real | headRefOid=$remoto_documentado | HEAD=$SELLADO" \
      "$linea" 'checks=omitidos' 'exit=1'
  )
  grep -Fxq -- "$linea" "$B"
  printf '%s\n' "$linea" 'checks=omitidos' 'exit=1'
)
```

**Aceptación.** Con los SHA documentados, `bloqueo.md` contiene ambos SHA completos y el recibo acredita una sola consulta inicial con los dos campos, ninguna consulta de checks y `exit=1` real. Los bloques históricos `28–30` y `287–289` permanecen intactos. Una aprobación futura requiere todos los checks definidos arriba y la igualdad de los SHA. Si GitHub devuelve un SHA distinto de los dos documentados, conserva el bloqueo con los valores observados y reporta la divergencia de la expectativa.

## Tarea 6: Acreditar el run exacto mediante una ejecución del arquitecto

**Solo arquitecto. Archivos.** Anexar a `$A`. `verificar.sh` anexa a `$V` y `$M`. Anexar a `$B` si la validación queda pendiente. Esta tarea se ejecuta aunque el paso estricto 1 esté bloqueado.

1. Ejecuta el comando sellado de abajo con etiqueta `final`. Conserva las líneas 26–27 y 276–289 como historial. La atribución nueva usa exclusivamente el rango anexado por esta ejecución.
2. El comando prueba el run `47265693971` de `data-py.yml`, evento `pull_request`, SHA sellado, estado `completed` y conclusión `success`. Exige exactamente un job con el nombre indicado, etiqueta `ubuntu-24.04` y conclusión `success`. Procesa los logs en la tubería y registra las dos líneas de Pytest comprobadas.
3. La prueba exterior compara el bloque nuevo completo, incluidas las dos líneas `PASSED`, la salida `PASO_2_OK` y la marca de cierre. Solo después añade la constancia de autoría, fecha UTC y rango inclusivo. Si GitHub ya no entrega el run o sus logs, el rango nuevo conserva el error real y el anexo registra la validación pendiente con el código. Si GitHub devuelve una lista vacía y `jq` falla sin salida, el código real y el rango son la evidencia del fallo.

**Prueba completa y comando de verificación.** Salida esperada en verde, código `0`, las dos líneas `PASSED` y `PASO_2_OK run=47265693971 head=0b9c91af8b3aa5fd038a40cff50827cefd49994a runner=ubuntu-24.04`.

```bash
(
  set -euo pipefail
  prefijo_intacto
  cmp -s "$V" "$M"
  bitacora_cerrada
  inicio=$(($(wc -l < "$V") + 1))
  momento=$(date -u +%FT%TZ)

  comando=$(cat <<'BASH'
  set -euo pipefail
  repo=Hefesto-spa/hefesto-scaffold
  job="Tests, tipos y seguridad del motor de datos"
  id=47265693971
  h=$(git rev-parse HEAD)
  test "$h" = 0b9c91af8b3aa5fd038a40cff50827cefd49994a
  runs=$(gh run list -R "$repo" --workflow data-py.yml --branch ci/data-py-typespec-real --event pull_request --commit "$h" --json databaseId,headSha,event,status,conclusion)
  jq -e --arg sha "$h" --argjson id "$id" '
    any(.[]; .databaseId == $id and .headSha == $sha and .event == "pull_request"
      and .status == "completed" and .conclusion == "success")
  ' <<< "$runs" >/dev/null
  jobs=$(gh api --paginate --slurp "repos/$repo/actions/runs/$id/jobs")
  job_id=$(jq -er --arg job "$job" '
    [.[].jobs[] | select(.name == $job)] |
    select(length == 1) | .[0] |
    select(.labels == ["ubuntu-24.04"] and .conclusion == "success") | .id
  ' <<< "$jobs")
  gh run view "$id" -R "$repo" --job "$job_id" --log | awk '
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_compila_con_typespec_real[[:space:]]*$/ { good=1 }
    /(^|[[:space:]])PASSED tests\/test_requerimientos_tsp\.py::test_tsp_invalido_no_compila[[:space:]]*$/ { bad=1 }
    /(^|[[:space:]])(SKIPPED|FAILED) .*tests\/test_requerimientos_tsp\.py/ { rejected=1 }
    END {
      if (!good || !bad || rejected) exit 1
      print "PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real"
      print "PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila"
    }
  '
  printf "PASO_2_OK run=%s head=%s runner=ubuntu-24.04\n" "$id" "$h"
BASH
)
  codigo=0
  GH_DEBUG= GH_PROMPT_DISABLED=1 LC_ALL=C \
    bash "$S/verificar.sh" "$slug" final "$comando" || codigo=$?
  fin=$(wc -l < "$V")
  prefijo_intacto
  cmp -s "$V" "$M"

  if (( fin >= inicio )); then
    rango="verificacion.txt:$inicio–$fin"
    sed -n "${fin}p" "$V" |
      grep -Fxq "### VERIFICAR fin tarea=final rojo=0 exit=$codigo"
  else
    rango='sin bloque nuevo'
  fi

  if (( codigo != 0 )); then
    constancia="- Paso 2 pendiente | autor=arquitecto | fecha=$momento | evidencia=$rango | exit=$codigo"
    printf '%s\n' "$constancia" >> "$B"
    printf '\n## Validación del run por el arquitecto\n\n%s\n' "$constancia" >> "$A"
    exit "$codigo"
  fi

  test "$fin" -eq "$((inicio + 4))"
  sed -n "${inicio},${fin}p" "$V" | cmp -s - <(
    printf '%s\n' \
      "### VERIFICAR inicio tarea=final rojo=0 cmd=${comando//$'\n'/ }" \
      'PASSED tests/test_requerimientos_tsp.py::test_compila_con_typespec_real' \
      'PASSED tests/test_requerimientos_tsp.py::test_tsp_invalido_no_compila' \
      "PASO_2_OK run=47265693971 head=$SELLADO runner=ubuntu-24.04" \
      '### VERIFICAR fin tarea=final rojo=0 exit=0'
  )
  constancia="- Paso 2 validado | autor=arquitecto | fecha=$momento | evidencia=$rango | exit=0"
  printf '\n## Validación del run por el arquitecto\n\n%s\n' "$constancia" >> "$A"
  grep -Fxq -- "$constancia" "$A"
)
```

**Aceptación.** El bloque nuevo del arquitecto contiene las dos salidas exactas de Pytest y `PASO_2_OK`. El anexo vincula ese bloque a la autoría, fecha UTC y rango. Si falla la consulta o la descarga, la validación sigue pendiente y el error real queda asociado a la ejecución. Las verificaciones de MiniMax de las líneas 276–289 siguen disponibles como historial del desvío.

## Cambios al plan

- Los criterios de aceptación se mantienen. Las pruebas nuevas acreditan la secuencia que faltaba, el origen de la copia fija y la diferencia entre evidencia histórica y ejecución del arquitecto.
- El registro literal en `bloqueo.md` y el acceso a `revisar` o `confirmar` son incompatibles con el script instalado. Se conserva la ruta sellada, se documenta el bloqueo del centinela y se entregan pruebas directas. El script de revisión también reutiliza el nombre de la copia fija para su resumen. El resumen de la revisión 3 se archiva antes de restaurar esa ruta.
- Los SHA de la revisión anterior impiden un cierre estricto en verde con esos datos. El resultado esperado del comando del arquitecto es el bloqueo con salida `1`. La comprobación del run mantiene su propio resultado. Esta replanificación verificó las fuentes locales en lectura y deja las consultas vivas de GitHub a las tareas 5 y 6.

## Fuera de alcance

- Cambios en código, tests Python, workflows, dependencias, escáneres, scripts del arquitecto, planes sellados anteriores y commits del carril. El diff rastreado previsto es de **0 bytes**.
- Reescribir la evidencia histórica, modificar la bitácora fuente del otro worktree, mover `HEAD` o la rama publicada, abrir o reabrir PR, hacer push o emitir `FINAL-OK` mientras el paso estricto esté bloqueado.
- Sustituir o retirar el centinela, desactivar compuertas, ejecutar el generador de contexto mientras `verificacion-recortada.txt` sea la copia fija, o aumentar `CARGA_MAX_TRABAJOS` y `CARGA_MAX_HOLGADO`.
- Para MiniMax, `gh`, red y Docker. Para todo el carril, crear `data-py/.venv` o acceder a archivos de credenciales o llaves.

PLAN_LISTO
