El plan no está listo para ejecutarse: la revisión de Codex de la que depende ya terminó en **CAMBIOS**, y la comprobación que debería detectarlo pasaría igual.

1. **El criterio (a) de la Tarea 5 pasa aunque el veredicto sea CAMBIOS.** El log `/home/cesar/ai-worktrees/_logs/codex-revision-409-post.log` termina con `VEREDICTO: CAMBIOS` (línea 10005). Pero en la línea 14 está el prompt, que contiene literalmente `'VEREDICTO: APROBADO'`. Por eso `grep -q "VEREDICTO: APROBADO" …` (plan.md:55) sale 0 hoy. **Corrección:** reemplazar el comando por `[ "$(grep -E '^VEREDICTO: (APROBADO|CAMBIOS)$' /home/cesar/ai-worktrees/_logs/codex-revision-409-post.log | tail -n1)" = "VEREDICTO: APROBADO" ]`. El veredicto tiene que salir de un log nuevo, generado después de la corrección de la objeción 2. El log actual debe quedar marcado como superado.

2. **El plan no ve un hallazgo alto que ya existe.** El plan dice «Si termina en CAMBIOS, la corrección va en un carril aparte» (plan.md:49), pero ya terminó así y el diagnóstico (plan.md:5-16) no lo menciona. El hallazgo de Codex, que confirmé en el código:
   - `.github/workflows/ci.yml:251` manda el job a `ubuntu-latest` en más casos que `vars.RUNNER_CI_LIVIANO == 'github'`: `RUNNER_CI` vacío, `inputs.runner == 'github'` y PRs de forks.
   - En cambio, `ci.yml:410-418` decide ejecutar Pest en serie **solo** según esa variable. En los demás casos corre en paralelo sobre 2 vCPU y vuelve el cuelgue de MariaDB que 30fa80fc quería evitar.

   **Corrección:** añadir al diagnóstico el hallazgo con `ci.yml:251` y `ci.yml:410-418`. Antes de este slug, abrir un carril de corrección con su propio plan:
   - Condicionar al runner real: `RUNNER_ES_GITHUB: ${{ runner.environment == 'github-hosted' }}` y `if [ "$RUNNER_ES_GITHUB" = "true" ]`.
   - Un test Pest que lea `ci.yml` y exija que la elección serie/paralelo del paso «Pest» dependa de `runner.environment` y no de `vars.RUNNER_CI_LIVIANO`.

   Ese carril se fusiona a develop. Recién entonces se repite el Paso 0 y se regenera la revisión de Codex.

3. **El rango del criterio (a) no corresponde a lo que se revisó.** El plan dice «diff `8bf86969..17ff7ad8`» (plan.md:49). El log, en cambio, revisó los 4 commits por SHA, en otro worktree (`seg-e2e-develop`, HEAD 8bf86969, línea 9971), con un parche en un scratchpad de `/tmp`. **Corrección:** declarar el objeto exacto de la nueva revisión: `git diff 5b9a819a..<cabeza de develop tras la corrección>`, limitado a las rutas de los 4 commits más la corrección. El log debe guardar ese SHA.

4. **La Tarea 3 no verifica 8469cf45.** `tests/Feature/RastroSinDuplicadosTest.php:19-37` mide que reenviar un punto GPS no duplique filas en `posiciones_vehiculo`; no tiene nada que ver con `tools/e2e-android/avd.conf`. Ningún test local cubre el cambio de `AVD_REVISION`. **Corrección:**
   - Cambiar el título de la Tarea 3 a «Rastro del APK sin duplicados».
   - Declarar que 8469cf45 solo se verifica con el job `e2e-android` del #407 (incluido en `pr-verde-estricto.sh`).
   - Anotar en «Fuera de alcance» el riesgo operativo que señala Codex: el AVD horneado del Xeon queda frío hasta rehacer la imagen (`ci.yml:1282-1295`).

5. **El criterio (d), «apunta a la organización», no se comprueba.** `composer validate` (plan.md:59) no mira las URLs. **Corrección:** agregar
   `verificar.sh … 5 'php -r '"'"'$j=json_decode(file_get_contents("composer.json"),true);foreach(["muni-mfa","muni-shared","muni-ui","muni-candados"] as $k){if(!str_starts_with($j["repositories"][$k]["url"]??"","https://github.com/Graneros-Municipalidad/")){exit(1);}} $l=file_get_contents("composer.lock"); exit(preg_match("#github\.com/muni-graneros/laravel-muni-#i",$l)?1:0);'"'"''`.
   Sin `grep -c`, que sale 1 cuando el conteo es 0.

6. **Falta un prerrequisito del merge a main: el alcance de `COMPOSER_GH_TOKEN`.** `imagen.yml:31-35` corre solo con `workflow_run` sobre `main`, así que el CI del #407 nunca prueba el `composer install` de la imagen contra `Graneros-Municipalidad`. Codex lo marca como riesgo medio (log:9988-9989). **Corrección:** añadir un prerrequisito a la Aceptación del release. Confirmar que el paso de `composer install` de `ci.yml:339-359` pasó en el #407 y que `imagen.yml` usa el **mismo** secreto, por nombre; si es otro, verificarlo aparte. Además, hay que avisar a César de que el token debe ser fine-grained, de solo lectura y limitado a los 4 repos.

7. **La comprobación de `tar` mira solo la copia de primer nivel.** `packages["node_modules/tar"]` (plan.md:57) no ve copias anidadas como `node_modules/@capacitor/cli/node_modules/tar`. **Corrección:** `node -e 'const p=require("./package-lock.json").packages;const t=Object.entries(p).filter(([k])=>/(^|\/)node_modules\/tar$/.test(k));if(!t.length)process.exit(1);for(const[,v]of t){const[a,b,c]=v.version.split(".").map(Number);if(!(a>8||(a===8&&(b>0||c>=5))))process.exit(1)}'`.

8. **«Sin excepciones de `tar`» (criterio b) no tiene comando.** **Corrección:** agregar `node -e 'const e=require("./tools/ci/npm-audit-excepciones.json");process.exit(e.some(x=>/tar/i.test(x.paquete??""))?1:0)'`.

9. **Un criterio de aceptación no es verificable.** «El revisor confirma que el diff `5b9a819a..origin/develop` no trae nada fuera de los carriles» (plan.md:72) no tiene comando ni lista. **Corrección:** listar las rutas esperadas por carril y registrar `git diff --name-only 5b9a819a..origin/develop` en `verificacion.txt` con `verificar.sh … final`, junto con un script que compare la salida contra esa lista (sale 1 si sobra una ruta).

10. **El título de la Tarea 1 no coincide con sus tests.** Dice «Denuncia en React» (plan.md:30), pero sus tests son de workflows y de la tarjeta de acceso. **Corrección:** quitar «Denuncia en React» del título o agregar el test que la cubra.

CRITICA: OBJECIONES
