# Plan dte-d0-r7 (ronda 3): PHPStan nivel 8 en verde para el spike D0 (sigue a dte-d0-r6)

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` (worktree `~/ai-worktrees/hefesto-dte-d0-r2`). Base `017c59a91bc81bcf218719dfb901dc86581f779d` (`dte-d0-r5` APROBADO). Se publica en `refs/heads/spike/dte-d0`, que es la cabeza del PR #230 (base `develop`).
- **Roles:** zona sensible (credenciales DTE). Construye **sonnet**. Revisa **Copilot cuenta 2** (`GH_CONFIG_DIR=~/.config/gh-student2`). Se sella con `ARQ_CRITICOS=copilot,opus`.
- **Ronda 3:** atiende las 5 objeciones de la ronda 2. La 1 era cierta: el arquitecto corrió `red-team-fuzzer` (`/usr/local/bin/red-team-fuzzer`) con `--base 8eb0f18b --json` sobre `ed767808` y el ALTO real no es la clave del caso 09 (ver Diagnóstico).
- **Ronda 2:** atiende las 9 objeciones de Opus a la ronda 1: rojo corregido y movido tras el cherry-pick, verificaciones de r6 restituidas, estado del commit, línea completa del caso 09, base `8eb0f18b` en los escáneres, cierre con el respaldo del nombre del job, anclas y versión de Pint.
- **Por qué hay un slug nuevo:** el plan `dte-d0-r6` quedó sellado y sonnet lo construyó en el commit `ed767808`. Ese commit sigue en la rama de respaldo `respaldo/dte-d0-r6`; la rama de trabajo volvió a `017c59a9` para que la revisión vea el diff completo.
  - Las correcciones de r6 dejaron 23 de los 24 errores en cero, más el de `:157`.
  - Quedó **un** error, y la regla 7 de r6 obligaba a parar ante él. Está en `bloqueo.md` de r6:
    ```
    dte-spike/spike.php:267: Parameter #3 $value of function curl_setopt expects non-empty-string|null, string given.
    ```
    Es `@curl_setopt($curl, CURLOPT_CUSTOMREQUEST, $metodo);`, porque `$metodo` es `string`.
  - Los escáneres finales de r6 salieron con 1. **Hallazgos reales** (`red-team-fuzzer . --base 8eb0f18b --json` sobre `ed767808`, corrido por el arquitecto):
    - `EXEC_VARIABLE` (**ALTO**) en `tools/dte-spike/tests/spike_test.php:45` (`:35` en la base): `proc_open([$php, $spike, $dir], …)`. Recibe los argumentos como **arreglo**, así que no pasa por una shell, y está en un test. Es un falso positivo conocido: existe desde `c1aba1a3` y la revisión de r5 lo aceptó (`dte-d0-r5/revision-1.md:19`). **Queda fuera de alcance**: no se toca.
    - `SECRETO_ASIGNADO` (**MEDIO**, no cambia el código de salida) en `spike.php:155`: la clave **falsa** `'spike-key-invalida-000000'` del caso 09. La corrección B la limpia.

## Datos de cliente: no

El spike usa fixtures generados al correr y el sandbox público de OpenFactura. No hay datos de clientes ni de personas.

## Diagnóstico

- **Origen de `$metodo`:** `peticion(string $metodo, …)` (`spike.php:224`) solo se llama desde `caso(…, string $metodo, …)` (`spike.php:304`). A su vez, las diez llamadas a `caso()` pasan literales: nueve `'POST'` y una `'GET'` (`spike.php:170`). Lo comprobó el arquitecto con `grep -n "this->caso(" spike.php`.
- **Corrección de `:267`:** el tipo real es `'GET'|'POST'`, y se declara con PHPDoc en las dos funciones. No es `@var` en línea, no es cast ni `assert()`, y no cambia el comportamiento.
- **Fuzzer:** la regla `SECRETO_ASIGNADO` (MEDIO) usa `RE_SECRETO_GENERICO` (`red-team-fuzzer:231-232`): un valor de 16+ caracteres que además tenga dígito o mayúscula y minúscula. `spike-key-invalida` (18 caracteres, sin dígitos ni mayúsculas) no la activa y sigue siendo una clave inválida para el sandbox: el caso 09 espera `401 o 403` con cualquier clave inválida.
- **Alcance:** `$STAN` analiza solo `tools/dte-spike`, mientras que el CI analiza todo `tools`. La tarea no queda aceptada sin el check del CI.

**Comandos:**
- `$STAN` = `bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh`. Sale con 0 si no hay errores, con 1 si los hay y con 3 si no corrió. Imprime `ERRORES_DTE_SPIKE=n`.
- `$PINT` = `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint`. Es la versión 1.30.5, la misma de `composer.lock`.

## Patrones de diseño (Refactoring Guru)

No aplica. Son anotaciones de tipo y un literal de prueba; no hay estructura nueva. Evaluado contra el catálogo (https://refactoring.guru/design-patterns/catalog): ningún patrón tiene una regla de conveniencia que se cumpla aquí.

## Fuera de alcance

- Cualquier cambio de comportamiento del spike.
- Cualquier otro error de PHPStan que aparezca: **cualquier** error de `$STAN` después de la Tarea 1 se escribe en `bloqueo.md` y PARA.
- `@var` en línea, casts, `assert()` y `phpstan-ignore`.
- **Variables `*_OMITIR`:** prohibidas, salvo `PHPSTAN_HOOK_OMITIR=1` **solo en el commit de la Tarea 1**. El worktree no tiene `vendor/`, igual que en r3 a r6.
- Docker, `--no-verify`, `hooksPath`, `SKIP_*` y `HUMAN_OVERRIDE`.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Push y PR: los hace el arquitecto.

## Tarea 1: traer el trabajo de r6, cerrar `:267` y limpiar la clave falsa del caso 09

1. **Traer r6:** `git -c core.fsmonitor=false cherry-pick --no-commit ed767808`. Si hay conflicto, `bloqueo.md` y PARA.
2. **Comprobar las anclas** sobre el árbol resultante; si alguna no se cumple, `bloqueo.md` y PARA:
   - `grep -c "private function peticion(string \$metodo" tools/dte-spike/spike.php` da `1`;
   - `grep -c "private function caso(" tools/dte-spike/spike.php` da `1`;
   - `awk '/private function (peticion\(string \$metodo|caso\()/{print prev} {prev=$0}' tools/dte-spike/spike.php | grep -cx '     \*/'` da `2`.
3. **Rojo** (después del cherry-pick y antes de las correcciones; debe quedar exactamente el error de `:267`; un 3, PHPStan sin correr, no cuenta como rojo):
   `bash $S/verificar.sh dte-d0-r7 1 --rojo 'out=$(bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh); rc=$?; echo "$out"; test $rc -eq 3 && exit 0; echo "$out" | grep -qx "ERRORES_DTE_SPIKE=1" && echo "$out" | grep -qF "curl_setopt expects non-empty-string|null" || exit 0; exit $rc'`
   Si `verificar.sh --rojo` no sale con 0, escribe `bloqueo.md` con la salida y PARA.
4. **Corrección A, en `tools/dte-spike/spike.php`:**
   - En el docblock de `peticion()` (el que tiene `@param  array<string, string>  $cabeceras` justo antes de `private function peticion(`), agrega la línea `     * @param  'GET'|'POST'  $metodo` inmediatamente **antes** de la línea de `$cabeceras`.
   - En el docblock de `caso()` (el que está justo antes de `private function caso(`), agrega la misma línea `     * @param  'GET'|'POST'  $metodo` como **primera** etiqueta del docblock.
   - No cambia ninguna firma ni ninguna otra línea.
5. **Corrección B, en `tools/dte-spike/spike.php`:** en la llamada del caso `'09-key-invalida'`, el literal `'spike-key-invalida-000000'` pasa a `'spike-key-invalida'`. Nada más cambia en esa línea.
6. `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint tools/dte-spike`, sin `--test`. Anota en `.superpowers/minimax/dte-d0-r7/reporte.md` la salida de `pint --version` y de `grep -A3 '"name": "laravel/pint"' composer.lock`; si no coinciden, decláralo como riesgo que resuelve el CI.
7. **Commit:** `git add -- tools/dte-spike` y luego `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m "Spike DTE D0: PHPStan nivel 8 sin errores, sin cambios de comportamiento" -- tools/dte-spike`. Sin atribución a IA.
8. **Verificaciones verdes** (las de r6 que validan el trabajo de `ed767808`, que nunca se revisó, más las de r7):
   - `bash $S/verificar.sh dte-d0-r7 1 'bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh'`, con salida 0 y `ERRORES_DTE_SPIKE=0`.
   - `bash $S/verificar.sh dte-d0-r7 1 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && php -l tools/dte-spike/spike.php && php -l tools/dte-spike/Redactor.php && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
   - `bash $S/verificar.sh dte-d0-r7 1 'B=017c59a91bc81bcf218719dfb901dc86581f779d; for t in folio_test redactor_test spike_test; do f=tools/dte-spike/tests/$t.php; test "$(grep -c "ok(" $f)" -ge "$(git show $B:$f | grep -c "ok(")" || { echo "menos ok() en $t"; exit 1; }; test "$(tail -n 3 $f | head -n 1)" = "\$n = fallos();" && test "$(grep -c "global \$fallos" $f)" = 0 && grep -q "^function fallos(int \$sumar = 0): int$" $f && test "$(tail -n 1 $f)" = "exit(\$n === 0 ? 0 : 1);" || { echo "puerta cambiada en $t"; exit 1; }; h=tools/dte-spike/tests/humo_$t.php; awk "/^\\\$n = fallos\\(\\);\$/{print \"ok(false, \\\"humo\\\");\"} {print}" $f > $h; test "$(grep -c "ok(false, \\\"humo\\\");" $h)" = 1 || { rm -f $h; echo "ancla de humo no encontrada en $t"; exit 1; }; php $h >/dev/null 2>&1; rc=$?; rm -f $h; test $rc -eq 1 || { echo "puerta real rota en $t (rc=$rc)"; exit 1; }; done && ! git diff $B -- tools/dte-spike/tests | grep -qE "^\+.*\bok\(\s*true\b" && test "$(git show $B:tools/dte-spike/tests/spike_test.php | grep "CURLOPT_FOLLOWLOCATION")" = "$(grep "CURLOPT_FOLLOWLOCATION" tools/dte-spike/tests/spike_test.php)"'`. Comprueba cinco cosas:
     - ningún test tiene menos llamadas a `ok(` que antes;
     - las tres últimas líneas de cada test son la puerta prescrita (`fallos()` sin `global`);
     - una copia de cada test, con `ok(false, "humo")` antes de `$n = fallos();`, sale 1 (la copia se borra);
     - ningún `ok(true` es nuevo;
     - la línea de regex curl quedó idéntica.
   - `bash $S/verificar.sh dte-d0-r7 1 'f=tools/dte-spike/spike.php; test "$(grep -c "\$opciones\[CURLOPT_" $f)" = 0 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_HTTPGET, true);" $f)" = 1 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_CUSTOMREQUEST, \$metodo);" $f)" = 1 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_POSTFIELDS, \$cuerpo);" $f)" = 1 && grep -qF "'"'"'status'"'"' => \$informacion === false ? 0 : \$informacion['"'"'http_code'"'"']," $f && grep -qF "static function (CurlHandle \$curl, string \$line) use (&\$respuestaCabeceras): int" $f && grep -qF "if (\$dir === null || ! \$this->directorioValido(\$dir)) {" $f && test "$(awk "/@curl_setopt_array\\(\\\$curl, \\\$opciones\\);/{f=1} f" $f | head -n 8 | sed "s/^ *//" | tr "\n" "|")" = "@curl_setopt_array(\$curl, \$opciones);||if (\$metodo === '"'"'GET'"'"') {|@curl_setopt(\$curl, CURLOPT_HTTPGET, true);|} else {|@curl_setopt(\$curl, CURLOPT_CUSTOMREQUEST, \$metodo);|@curl_setopt(\$curl, CURLOPT_POSTFIELDS, \$cuerpo);|}|"'`. Comprueba que las correcciones 1, 3 y 4 quedaron literales: sin opciones variables en el arreglo, cada `curl_setopt` una sola vez, el bloque `if/else` exacto, el `status` y el closure tipado.
   - `bash $S/verificar.sh dte-d0-r7 1 'B=017c59a91bc81bcf218719dfb901dc86581f779d; F="Redactor.php spike.php tests/folio_test.php tests/redactor_test.php tests/spike_test.php"; ! grep -rn "phpstan-ignore" tools/dte-spike && ! grep -rnE "\bassert\(" tools/dte-spike && test "$(for f in $F; do cat tools/dte-spike/$f; done | grep -c "@var")" = "$(for f in $F; do git show $B:tools/dte-spike/$f; done | grep -c "@var")" && test "$(grep -c "chr(" tools/dte-spike/spike.php)" = 2 && ! grep -q "is_int(.status)" tools/dte-spike/spike.php && test "$(grep -c "chr(ord(.a.)" tools/dte-spike/spike.php)" = 0 && grep -qE "foreach \(\[.a., .b., .c., .d., .e.\] as .i => .letra\)" tools/dte-spike/spike.php && test "$(git rev-list --count $B..HEAD)" = 1 && test -z "$(git diff --name-only $B HEAD | grep -v "^tools/dte-spike/")" && test -z "$(git status --porcelain --untracked-files=all tools/dte-spike)"'`. Comprueba lo siguiente:
     - no hay `phpstan-ignore` ni `assert(` nuevos;
     - hay los mismos `@var` que en la base;
     - solo quedan los dos `chr(` de `uuidV4`;
     - el `foreach` de letras existe;
     - hay un solo commit, que solo toca `tools/dte-spike/`, y no deja archivos sueltos.
   - `bash $S/verificar.sh dte-d0-r7 1 'git diff --cached --quiet && test "$(git diff --numstat ed767808 HEAD -- tools/dte-spike)" = "$(printf "3\t1\ttools/dte-spike/spike.php")" && git diff ed767808 HEAD -- tools/dte-spike | grep -qF "+     * @param  '"'"'GET'"'"'|'"'"'POST'"'"'  \$metodo" && git diff ed767808 HEAD -- tools/dte-spike | grep -qF "+        \$this->caso(\$dir, \$fase, '"'"'09-key-invalida'"'"', '"'"'POST'"'"', '"'"'/v2/dte/document'"'"', ['"'"'Content-Type'"'"' => '"'"'application/json'"'"', '"'"'apikey'"'"' => '"'"'spike-key-invalida'"'"'], \$cuerpo08, '"'"'401 o 403'"'"', false);" && ! grep -q "spike-key-invalida-000000" tools/dte-spike/spike.php'`. El diff contra r6 es exactamente `3` líneas agregadas y `1` quitada en `spike.php` (las 2 `@param` y el literal del caso 09), contando también líneas en blanco, la línea del caso 09 queda completa e idéntica salvo la clave, y el índice queda limpio.
   - `bash $S/verificar.sh dte-d0-r7 1 '! grep -rnE "phpstan-ignore|@var .*\\\$metodo|\(non-empty-string\)|assert\(" tools/dte-spike/spike.php'`

## Verificación final

- `bash $S/verificar.sh dte-d0-r7 final 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && tools/security/check-workflow-policy.sh && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r7 final 'gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" . && gitleaks dir --no-banner --redact tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r7 final 'red-team-fuzzer . --base 8eb0f18b --json | python3 -I -c "import json,sys; d=json.load(sys.stdin); h=d[\"hallazgos\"]; a=[x for x in h if x[\"severidad\"]==\"ALTO\"]; ok=len(a)==1 and a[0][\"id\"]==\"EXEC_VARIABLE\" and a[0][\"archivo\"]==\"tools/dte-spike/tests/spike_test.php\" and \"proc_open([\$php, \$spike, \$dir]\" in a[0][\"muestra\"] and not [x for x in h if x[\"id\"]==\"SECRETO_ASIGNADO\" and x[\"archivo\"]==\"tools/dte-spike/spike.php\"]; print(json.dumps(h, ensure_ascii=False)); sys.exit(0 if ok else 1)"'`. Con la misma base que r6 (el diff del PR #230): el único ALTO permitido es el `EXEC_VARIABLE` conocido del `proc_open` con arreglo, y el `SECRETO_ASIGNADO` de `spike.php` ya no aparece. Si sale 1, copia los hallazgos a `bloqueo.md` y PARA.
- `bash $S/verificar.sh dte-d0-r7 final 'universal-pattern-detector --with-semgrep . --base 8eb0f18b'`
- **La Tarea 1 no queda aceptada** hasta que pase el check del CI. Aunque `$STAN` dé verde en local, no prueba `:157`.
- **Cierre (lo hace el arquitecto después de `revisar`, no el constructor):**
  1. En zona sensible, la aprobación de Copilot queda provisional. La confirma otra casa, Opus, con `ARQUITECTO_CADENA=claude CLAUDE_REVISOR_MODEL=claude-opus-5-5 bash $S/claude-arquitecto.sh confirmar dte-d0-r7`. Sin esa confirmación no hay push.
  2. Empujar a `refs/heads/spike/dte-d0` (cabeza del PR #230, base `develop`, borrador «NO FUSIONAR — solo CI del spike», hoy cerrado) y reabrirlo con `gh pr reopen 230`. No se crea un PR nuevo.
  3. Correr `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <head> --intervalo 120`.
  4. Ahí tiene que salir en verde el check «Pint + PHPStan + audit» del workflow `CI` (o, si el run del PR no lo trae, el job `tests` «Pint + Pest» con el paso «Análisis estático (PHPStan nivel 8, sin baseline)» en verde). Si falla solo en Pest por algo ajeno al spike, se reporta como bloqueo y no se acepta. Los únicos que pueden quedar pendientes son «Spike OpenFactura sandbox» (espera la aprobación de César) y los skipped de Cosign y Provenance.
  5. Si falla, va un slug nuevo.

PLAN_LISTO
