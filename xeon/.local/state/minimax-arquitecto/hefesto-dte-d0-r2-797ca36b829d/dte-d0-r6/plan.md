# Plan dte-d0-r6: PHPStan nivel 8 en verde para el spike D0

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` (worktree `~/ai-worktrees/hefesto-dte-d0-r2`). Head `017c59a91bc81bcf218719dfb901dc86581f779d`, que es el `dte-d0-r5` APROBADO. Se publica como `refs/heads/spike/dte-d0`.
- **Roles:** zona sensible (credenciales DTE). Construye **sonnet**, por la decisión del 6-dic de noche (dev-8e, «se levanta la pausa»). Revisa **Copilot cuenta 2** (`GH_CONFIG_DIR=~/.config/gh-student2`), que es de otra casa.
- **Crítica:** `ARQ_CRITICOS=copilot,opus`, con la cuenta 2. Ronda 2: atiende los 9 puntos de la crítica de Opus.

## Datos de cliente: no

El spike usa fixtures generados al correr y el sandbox público de OpenFactura. No hay datos de clientes ni de personas.

## Diagnóstico

**Alcance:** `$STAN` (`stan-d0.sh`) analiza solo `tools/dte-spike`; el CI analiza todo `tools` (`phpstan.neon:32`). Por eso la Tarea 1 no queda aceptada sin el check del CI.

El CI del PR #230 sobre `017c59a9`, job «Pint + PHPStan + audit» (run 47360582534, workflow `CI`, evento `pull_request`: corre el `ci.yml` del commit de merge con la base `develop`, cuyo `ci.yml` trae el job `estatico` «Pint + PHPStan + audit»; el PR #230 tiene cabeza `spike/dte-d0` y base `develop` (comprobado con `gh pr view 230 --json baseRefName,headRefName`), por eso el nombre no aparece en el `ci.yml` de `017c59a9`, donde el job equivalente es `tests` «Pint + Pest»; lo comprobó el arquitecto con `gh run view 47360582534 --json jobs`), falló en `phpstan analyse` (nivel 8). La corrida local con `$STAN` (ver abajo) da exactamente estos 24 errores, más el de `:157` que solo aparece en el CI:

```
spike.php:18: Method DteSpike::run() has parameter $argumentos with no value type specified in iterable type array.
spike.php:157 (solo CI): Parameter #1 $codepoint of function chr expects int<0, 255>, int<0, 259> given.
spike.php:269: Parameter #2 $options of function curl_setopt_array expects array{19913: bool, 42: bool, 52: bool, 64: bool, 81: 0|2, 78: int, 13: int, 181: int, ...}, array{19913: true, 42: false, 52: false, 64: true, 81: 2, 78: 5, 13: 30, 181: 2, ...} given.
spike.php:276: Offset 'http_code' on (array{...}|false) on left side of ?? always exists and is not nullable.
tests/folio_test.php:24,25: Strict comparison using === between 0 and 0 will always evaluate to true.
tests/redactor_test.php:84,93: Parameter #1 $json of method Redactor::cuerpoJson() expects string, string|false given.
tests/redactor_test.php:118 (x2): Parameter #1 $haystack of function str_contains expects string, string|false given.
tests/redactor_test.php:142: Parameter #2 $array of function array_map expects array, list<string>|false given.
tests/redactor_test.php:146,147: Strict comparison using === between 0 and 0 will always evaluate to true.
tests/spike_test.php:21,24: str_contains con string|false.  :22 preg_match_all, :23 (x2) substr_count, :25,26,27,29 preg_match, todos con string|false.
tests/spike_test.php:37: Parameter #1 $process of function proc_close expects resource, resource|false given.
tests/spike_test.php:70,71: Strict comparison using === between 0 and 0 will always evaluate to true.
```

- **Mensaje de `:269`:** el propio PHPStan lo corta en `...`, y esa es la salida completa del JSON (lo comprobó el arquitecto). Por eso la corrección 3 cubre las dos causas posibles: el arreglo con dos formas y el closure sin tipo.
- **PHPStan local:** es una **aproximación**. La versión de PHPStan y la de PHP difieren de las del CI, por eso `:157` no aparece. Además, el `phpstan.neon` de `hefesto-pos-endurecer` tiene `scanDirectories` que este worktree no tiene. **Lo que manda es el job del CI sobre el commit publicado.**
- **`identical.alwaysTrue`:** no es una aserción floja. `$fallos === 0` es la puerta de salida del runner. PHPStan no ve que `ok()` modifica `$fallos` con `global $fallos`, y por eso cree que la comparación siempre es verdadera.

## Comando PHPStan local (`$STAN`)

`STAN=/home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh`

- El script está en el estado del slug, donde el constructor no escribe.
- Corre `vendor/bin/phpstan analyse --error-format=json -c phpstan.neon` de `hefesto-pos-endurecer` sobre `tools/dte-spike`.
- Imprime los errores del spike y `ERRORES_DTE_SPIKE=<n>`.
- Códigos de salida:
  - **0:** no hay errores;
  - **1:** hay errores en el spike;
  - **3:** PHPStan no corrió (falta el binario, un fatal o una salida que no es JSON).

## Correcciones prescritas (exactas)

1. **`spike.php:18`.** `run()` no tiene docblock.
   - Crear justo encima `/** @param array<int, string> $argumentos */`. Es un `@param`, no un `@var` en línea.
   - En `:22`, la condición pasa a `if ($dir === null || ! $this->directorioValido($dir)) {`. Así `$dir` queda acotado a `string` sin anotaciones y el comportamiento no cambia.
   - Si no se usa exactamente esta forma, aparecen errores nuevos con `$dir`, que es `string|null`.
2. **`spike.php:157`:** reemplazar el `for` con `chr(ord('a') + $i)` por `foreach (['a', 'b', 'c', 'd', 'e'] as $i => $letra) { … }`, con el mismo cuerpo. Los casos `10a` a `10e`, el orden y el `$i > 0` no cambian.
3. **`spike.php:269`.** El arreglo literal `$opciones` (líneas 239-259) se queda **solo con las opciones fijas**. Las regex de `spike_test.php:28` exigen la forma `CURLOPT_X => valor`, así que no cambia ni su texto ni sus valores.
   - Tipar el closure de `CURLOPT_HEADERFUNCTION` como `static function (CurlHandle $curl, string $line) use (&$respuestaCabeceras): int`. (sin barra inicial: el preset `laravel` de Pint 1.30.5 la quita, lo comprobó el arquitecto).
   - Borrar las líneas 262-267, el `if` que agrega `CURLOPT_HTTPGET`, `CURLOPT_CUSTOMREQUEST` y `CURLOPT_POSTFIELDS` al arreglo.
   - La línea `@curl_setopt_array($curl, $opciones);` queda seguida exactamente de este bloque (conserva el orden original: primero CUSTOMREQUEST y después POSTFIELDS):
     ```php
     @curl_setopt_array($curl, $opciones);

     if ($metodo === 'GET') {
         @curl_setopt($curl, CURLOPT_HTTPGET, true);
     } else {
         @curl_setopt($curl, CURLOPT_CUSTOMREQUEST, $metodo);
         @curl_setopt($curl, CURLOPT_POSTFIELDS, $cuerpo);
     }
     ```
   - No se toca el `@`.
   - **Antes de editar**, copia a `.superpowers/minimax/dte-d0-r6/reporte.md` el mensaje completo de `:269` que imprime `$STAN`.
   - Si después de la corrección `$STAN` muestra **cualquier** error en `curl_setopt_array` o dentro de `peticion()`, nombre la clave que nombre, escribe el mensaje completo en `bloqueo.md` y PARA. No pruebes otros tipos.
4. **`spike.php:276`:** conservar `$informacion = curl_getinfo($curl);` y escribir `'status' => $informacion === false ? 0 : $informacion['http_code'],`. El comportamiento no cambia: devuelve 0 si falla. No se usa `CURLINFO_RESPONSE_CODE` ni `is_int`, porque la versión de PHPStan del CI puede tiparlo distinto.
5. **La puerta de salida de los tres tests** (`folio_test.php`, `redactor_test.php` y `spike_test.php`).
   - Se quitan `$fallos = 0;` y la línea `global $fallos;`, y la línea `$fallos++;` se reemplaza por `fallos(1);`. El cuerpo de `ok()` queda exactamente así:
     ```php
     function ok(bool $c, string $nombre): void
     {
         if ($c) {
             echo "ok   {$nombre}\n";

             return;
         }
         fallos(1);
         echo "FALLO {$nombre}\n";
     }
     ```
   - `fallos()` va en forma multilínea, con la `}` de cierre en la columna 0:
     ```php
     function fallos(int $sumar = 0): int
     {
         static $n = 0;
         $n += $sumar;

         return $n;
     }
     ```
   - Las dos últimas líneas de cada test pasan a ser exactamente estas tres:
     ```php
     $n = fallos();
     echo $n === 0 ? "TODO OK\n" : "{$n} FALLO(S)\n";
     exit($n === 0 ? 0 : 1);
     ```
   - `function fallos` va inmediatamente después de la `}` de cierre de `ok()`, separada por una línea en blanco.
   - Los mensajes `ok   …` y `FALLO …` no cambian.
6. **`string|false` y `resource|false`.** Aplica la corrección 6 **antes** que la 5. Los números de línea se refieren al commit base `017c59a9`; cada inserción se ancla por contenido, no por número:
   - **`spike_test.php`, sentencia `$src = …` (`:20` en la base):** inmediatamente después de la sentencia que asigna `$src`, se agrega `if ($src === false) { fwrite(STDERR, "no se pudo leer spike.php\n"); exit(1); }`. Ninguna otra sentencia cambia de texto.
   - **`spike_test.php`, sentencia `$p = proc_open(...);` (`:35` en la base):** inmediatamente después de esa sentencia y antes de `stream_get_contents`, `if ($p === false) { fwrite(STDERR, "proc_open falló\n"); exit(1); }`.
   - **`redactor_test.php`**, con código literal:
     - Debajo del `json_encode([...]);` que asigna `$json`, y antes de `$j = $r->cuerpoJson($json);`: `if ($json === false) { fwrite(STDERR, "json_encode falló\n"); exit(1); }`.
     - La línea de `$otro = json_decode($r->cuerpoJson(json_encode([...])), true);` pasa a tres sentencias:
       1. `$jsonOtro = json_encode(['documento' => base64_encode('%PDF-1.7 '.str_repeat('x', 60)), 'adjunto' => base64_encode($xml)]);`
       2. `if ($jsonOtro === false) { fwrite(STDERR, "json_encode falló\n"); exit(1); }`
       3. `$otro = json_decode($r->cuerpoJson($jsonOtro), true);`
     - Antes de `ok(! str_contains(json_encode($h), $secreto) && …)`, en líneas separadas: primero `$hJson = json_encode($h);` y en la línea siguiente la guarda multilínea:
       ```php
       if ($hJson === false) {
           fwrite(STDERR, "json_encode falló\n");
           exit(1);
       }
       ```
       Las dos llamadas usan `$hJson`, y el mensaje del `ok` no cambia.
     - `array_map('unlink', glob($dir.'/*'));` pasa a tres partes, cada una en su línea: `$restos = glob($dir.'/*');`, luego la guarda multilínea
       ```php
       if ($restos === false) {
           fwrite(STDERR, "glob falló\n");
           exit(1);
       }
       ```
       y por último `array_map('unlink', $restos);`. El aviso de `unlink` sobre `sub` ya existía y no se toca.
   - No se usan casts.
   - **Toda** guarda `if (… === false) { … }` de la corrección 6 se escribe ya en forma multilínea (como los bloques de arriba), una sentencia por línea; las versiones en una línea de este plan describen el contenido, no el formato.
7. **Regla general:** si después de las correcciones `$STAN` muestra **cualquier** error, escribe el mensaje completo en `bloqueo.md` y PARA. Antes de la corrección 5, corre `grep -rnE "^function (ok|fallos)\(" tools --include=*.php | grep -v '^tools/dte-spike/'`; si devuelve algo, `bloqueo.md` y PARA. Esto incluye cualquier error que `$STAN` o el CI marquen dentro de `fallos()` (por el tipo de `static $n`): `bloqueo.md` y PARA, sin `@var`. No agregues anotaciones, comprobaciones ni tipos que no estén prescritos aquí.
8. **Prohibido en general:**
   - `@phpstan-ignore`, el baseline, cambiar `phpstan.neon`;
   - `assert()`, `@var` en línea;
   - casts que solo silencian el error, ensanchar tipos;
   - borrar o debilitar llamadas a `ok(`;
   - cambiar regex.

## Fuera de alcance

- El workflow `.github/workflows/dte-spike-d0.yml`, `phpstan.neon`, Docker, `composer install` y el push.
- Archivos fuera de `tools/dte-spike/`.
- Variables `*_OMITIR`, salvo `PHPSTAN_HOOK_OMITIR=1` **solo en el commit de la Tarea 1** (el worktree no tiene `vendor/`, igual que en r3 a r5).
- `SKIP_*`, `STRIX_GUARD_*`, `HUMAN_OVERRIDE`, `--no-verify` y `-c core.hooksPath=…`.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Si una corrección exige cambiar la lógica del spike, escribe `bloqueo.md` y PARA.

## Patrones de diseño (Refactoring Guru)

**No.** Son correcciones de tipos, sin diseño nuevo.

## Tarea 1: PHPStan nivel 8 sin errores en tools/dte-spike

**Verificación:**

- **Rojo**, antes de editar. Un 3, que significa que PHPStan no corrió, se convierte en 0 y por eso no cuenta como rojo:
  `bash $S/verificar.sh dte-d0-r6 1 --rojo 'bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh; rc=$?; test $rc -eq 3 && exit 0; exit $rc'`
- **Verde**, después del commit. Son cuatro:
  - `bash $S/verificar.sh dte-d0-r6 1 'bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh'`
  - `bash $S/verificar.sh dte-d0-r6 1 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && php -l tools/dte-spike/spike.php && php -l tools/dte-spike/Redactor.php && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
  - `bash $S/verificar.sh dte-d0-r6 1 'B=017c59a91bc81bcf218719dfb901dc86581f779d; for t in folio_test redactor_test spike_test; do f=tools/dte-spike/tests/$t.php; test "$(grep -c "ok(" $f)" -ge "$(git show $B:$f | grep -c "ok(")" || { echo "menos ok() en $t"; exit 1; }; test "$(tail -n 3 $f | head -n 1)" = "\$n = fallos();" && test "$(grep -c "global \$fallos" $f)" = 0 && grep -q "^function fallos(int \$sumar = 0): int$" $f && test "$(tail -n 1 $f)" = "exit(\$n === 0 ? 0 : 1);" || { echo "puerta cambiada en $t"; exit 1; }; h=tools/dte-spike/tests/humo_$t.php; awk "/^\\\$n = fallos\\(\\);\$/{print \"ok(false, \\\"humo\\\");\"} {print}" $f > $h; test "$(grep -c "ok(false, \\\"humo\\\");" $h)" = 1 || { rm -f $h; echo "ancla de humo no encontrada en $t"; exit 1; }; php $h >/dev/null 2>&1; rc=$?; rm -f $h; test $rc -eq 1 || { echo "puerta real rota en $t (rc=$rc)"; exit 1; }; done && ! git diff $B -- tools/dte-spike/tests | grep -qE "^\+.*\bok\(\s*true\b" && test "$(git show $B:tools/dte-spike/tests/spike_test.php | grep "CURLOPT_FOLLOWLOCATION")" = "$(grep "CURLOPT_FOLLOWLOCATION" tools/dte-spike/tests/spike_test.php)"'`. Comprueba cinco cosas:
    - ningún test tiene menos llamadas a `ok(` que antes;
    - las tres últimas líneas de cada test son la puerta prescrita;
    - una copia de cada test, con `ok(false, "humo")` antes de `$n = fallos();`, sale 1 (la copia queda junto al original y se borra);
    - ningún `ok(true` es nuevo;
    - la línea de regex curl quedó idéntica.
  - `bash $S/verificar.sh dte-d0-r6 1 'f=tools/dte-spike/spike.php; test "$(grep -c "\$opciones\[CURLOPT_" $f)" = 0 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_HTTPGET, true);" $f)" = 1 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_CUSTOMREQUEST, \$metodo);" $f)" = 1 && test "$(grep -cF "@curl_setopt(\$curl, CURLOPT_POSTFIELDS, \$cuerpo);" $f)" = 1 && grep -qF "'"'"'status'"'"' => \$informacion === false ? 0 : \$informacion['"'"'http_code'"'"']," $f && grep -qF "static function (CurlHandle \$curl, string \$line) use (&\$respuestaCabeceras): int" $f && grep -qF "if (\$dir === null || ! \$this->directorioValido(\$dir)) {" $f && test "$(awk "/@curl_setopt_array\\(\\\$curl, \\\$opciones\\);/{f=1} f" $f | head -n 8 | sed "s/^ *//" | tr "\n" "|")" = "@curl_setopt_array(\$curl, \$opciones);||if (\$metodo === '"'"'GET'"'"') {|@curl_setopt(\$curl, CURLOPT_HTTPGET, true);|} else {|@curl_setopt(\$curl, CURLOPT_CUSTOMREQUEST, \$metodo);|@curl_setopt(\$curl, CURLOPT_POSTFIELDS, \$cuerpo);|}|"'`. Comprueba que las correcciones 1, 3 y 4 quedaron literales: sin opciones variables en el arreglo, cada `curl_setopt` una sola vez, el bloque `if/else` exacto, el `status` y el closure tipado.
  - `bash $S/verificar.sh dte-d0-r6 1 'B=017c59a91bc81bcf218719dfb901dc86581f779d; F="Redactor.php spike.php tests/folio_test.php tests/redactor_test.php tests/spike_test.php"; ! grep -rn "phpstan-ignore" tools/dte-spike && ! grep -rnE "\bassert\(" tools/dte-spike && test "$(for f in $F; do cat tools/dte-spike/$f; done | grep -c "@var")" = "$(for f in $F; do git show $B:tools/dte-spike/$f; done | grep -c "@var")" && test "$(grep -c "chr(" tools/dte-spike/spike.php)" = 2 && ! grep -q "is_int(.status)" tools/dte-spike/spike.php && test "$(grep -c "chr(ord(.a.)" tools/dte-spike/spike.php)" = 0 && grep -qE "foreach \(\[.a., .b., .c., .d., .e.\] as .i => .letra\)" tools/dte-spike/spike.php && test "$(git rev-list --count $B..HEAD)" = 1 && test -z "$(git diff --name-only $B HEAD | grep -v "^tools/dte-spike/")" && test -z "$(git status --porcelain --untracked-files=all tools/dte-spike)"'`. Comprueba lo siguiente:
    - no hay `phpstan-ignore` ni `assert(` nuevos;
    - hay los mismos `@var` que en la base;
    - solo quedan los dos `chr(` de `uuidV4`;
    - el `foreach` de letras existe;
    - hay un solo commit, que solo toca `tools/dte-spike/`, y no deja archivos sueltos.

**Antes del commit:** `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint tools/dte-spike`, sin `--test`. Ese binario es Pint 1.30.5, la misma versión que fija el `composer.lock` de esta rama (`laravel/pint` `v1.30.5`, comprobado por el arquitecto); agrega al `reporte.md` la salida de `pint --version` y de `grep -A3 '"name": "laravel/pint"' composer.lock`, y si no coinciden, decláralo como riesgo que resuelve el CI.

**Commit:** `git add -- tools/dte-spike` y luego `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m "Spike DTE D0: PHPStan nivel 8 sin errores, sin cambios de comportamiento" -- tools/dte-spike`. Sin atribución a IA.

## Verificación final

- `bash $S/verificar.sh dte-d0-r6 final 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && tools/security/check-workflow-policy.sh && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r6 final 'gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" . && gitleaks dir --no-banner --redact tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r6 final 'red-team-fuzzer . --base 8eb0f18b'`
- `bash $S/verificar.sh dte-d0-r6 final 'universal-pattern-detector --with-semgrep . --base 8eb0f18b'`
- **La Tarea 1 no queda aceptada** hasta que pase el check del CI. Aunque `$STAN` dé verde en local, no prueba `:157`.
- **Cierre (lo hace el arquitecto después de `revisar`, no el constructor):**
  1. En zona sensible, la aprobación de Copilot queda provisional. La confirma otra casa, Opus, con `ARQUITECTO_CADENA=claude CLAUDE_REVISOR_MODEL=claude-opus-5-5 bash $S/claude-arquitecto.sh confirmar dte-d0-r6`. Sin esa confirmación no hay push.
  2. Empujar a `refs/heads/spike/dte-d0` (cabeza del PR #230, base `develop`, borrador «NO FUSIONAR — solo CI del spike», hoy cerrado) y reabrirlo con `gh pr reopen 230`. No se crea un PR nuevo.
  3. Correr `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <head>`.
  4. Ahí tiene que salir en verde el check «Pint + PHPStan + audit» del workflow `CI` (o, si el run del PR no lo trae, el job `tests` «Pint + Pest» con el paso «Análisis estático (PHPStan nivel 8, sin baseline)» en verde). Si falla solo en Pest por algo ajeno al spike, se reporta como bloqueo y no se acepta. Los únicos que pueden quedar pendientes son «Spike OpenFactura sandbox» (espera la aprobación de César) y los skipped de Cosign y Provenance.
  5. Si falla, va un slug nuevo.

PLAN_LISTO
