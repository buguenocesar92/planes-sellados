## Crítica del plan `cobro-flow-final`

Revisé el plan contra el repo. No tuve shell, así que leí `.git` y los archivos directamente. Lo que dependía de correr comandos en b1c00c3 queda marcado como no verificado.

1. **El worktree no está en la cabeza del PR (objeción bloqueante).** El plan dice (`plan.md:4`) que la cabeza del worktree es `b1c00c3`, pero no lo es:
   - `.git/worktrees/hefesto-bundle-cobro-flow-contrato/HEAD` contiene `060a4dd14ebf…`, con HEAD desacoplado.
   - `b1c00c3` solo está en `refs/heads/feature/cobro-flow-contrato` y en `refs/remotes/origin/feature/cobro-flow-contrato`.
   - Consecuencia: la Tarea 1 (`plan.md:26`) falla de entrada.
   - Lo peor es que si alguien corre la verificación final igual, varios pasos pasan sin probar nada. `gitleaks --log-opts="060a4dd..HEAD"` (`:38`) y el grep de commits (`:39`) operan sobre un rango vacío. bats y lint (`:33-34`) se ejecutan sobre el código de develop, no sobre el del PR.
   - **Corrección:** antes de la Tarea 1, agregar el paso `git switch feature/cobro-flow-contrato` y comprobar que el árbol queda limpio. Además, en cada comando de la verificación final, anteponer `test "$(git rev-parse HEAD)" = b1c00c3fa717202b6931a3b4d124a6a96059c792 &&` para que ninguno pueda pasar sobre la base. También hay que corregir la frase de `:4`.

2. **Los pasos 7 y 8 pueden pasar sin revisar nada.** Aun con el HEAD correcto, ninguno de los dos comprueba que el rango tenga commits.
   - **Corrección:** agregar `test "$(git rev-list --count 060a4dd..HEAD)" -gt 0` (o `= 19` si ese número es contractual), y `test "$(git diff --name-only 060a4dd..HEAD | wc -l)" = 46` si se mantiene la cifra del diagnóstico (`:13`). Hoy los "46 archivos, 19 commits" no los verifica ningún comando.

3. **El revisor elegido no es de otra casa.** `plan.md:14` dice que revisa Codex, "de otra casa que los constructores sonnet, Codex y MiniMax". Es una contradicción: Codex construyó tramos, así que revisaría su propio trabajo. Además, según el CLAUDE.md la cadena es Copilot primero, y en zona sensible (CI y pagos, `:3`) la confirmación nunca la da Codex, porque comparte proveedor con Copilot.
   - **Corrección:** exportar `ARQUITECTO_CADENA=copilot,codex,claude,claude-api,minimax` y `COPILOT_ARQUITECTO_MODEL=auto`, sacar a Codex como revisor de este slug y exigir `confirmar` por Claude.

4. **El conteo de 61 tests no lo comprueba nada.** El plan llama a la verificación remota "prueba de ejecución real de los 61 tests de contenedores" (`:42-43`), pero solo mira que los jobs estén en `pass`. No cuenta los tests.
   - **Corrección:** tras el `--watch`, obtener el run de `ci.yml` del `headRefOid` con `gh run list -R $R --workflow ci.yml --commit "$(git rev-parse HEAD)" --json databaseId -q '.[0].databaseId'`. Luego exigir que `gh run view <id> -R $R --log --job <id del job de contenedores>` contenga `^1\.\.61$` y ninguna línea `^not ok`. Si no se quiere eso, retirar la cifra del criterio.

5. **Los nombres de jobs están fijados a mano sin anclarlos al código.**
   - El job `"n8n contrato Flow (contenedores)"` no lo pude ver en b1c00c3. En la base, `ci.yml:13` solo tiene `Pruebas y lint (sin servicios externos)`.
   - Lo mismo pasa con `"Fixture hefesto-registro igual al origen"`. Si ese nombre está mal escrito, el `test -z` final pasa en vacío y no demuestra que la fixture quedó fuera del PR.
   - **Corrección:** agregar al paso 6 local `git grep -qF 'name: n8n contrato Flow (contenedores)' HEAD -- .github/workflows/ci.yml && git grep -qF 'Fixture hefesto-registro igual al origen' HEAD -- .github/workflows`. Así la aserción remota negativa apunta a un nombre que existe.

6. **No hay ninguna aserción de seguridad sobre los workflows del PR.** El diagnóstico (`:15-17`) lista riesgos como el token en el código del PR o en logs, `pull_request_target` y permisos, pero la verificación no contiene ninguna aserción mecánica sobre ellos. Todo queda al criterio del revisor. El reflog muestra commits que justamente tocan esto: el token pasa de `HEFESTO_READ_TOKEN` a uno de solo `hefesto-registro`, el checkout sin credenciales y la fixture solo a mano.
   - **Corrección:** agregar al paso 6:
     - `! git grep -n 'pull_request_target' HEAD -- .github/workflows`
     - comprobar que ningún job alcanzable por `pull_request` en `ci.yml` referencia `secrets.` (si lo hace, debe estar bajo un `if:` que excluya `pull_request` y con `environment: e2e-n8n`)
     - comprobar que todo `actions/checkout` lleva `persist-credentials: false`
     - comprobar que todo `uses:` está fijado a un SHA de 40 caracteres (`git grep -nE 'uses: [^@]+@[0-9a-f]{40}'` frente al total de `uses:`).

7. **`! grep` bajo `set -e` queda diferido aunque es justo lo que el revisor debe buscar.** El fuera de alcance (`:51`) difiere `tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`. En bats, una línea `! cmd` que no es la última del test no la hace fallar: son tests que pasan aunque el código esté mal.
   - Las líneas 28 y 34 y `n8n-nodos.bats:78` ya existen en `060a4dd`, así que son previas al PR.
   - **Corrección:** el plan debe indicar si alguna de esas líneas (o líneas nuevas del mismo patrón) la introduce el diff `060a4dd..b1c00c3`, con `git diff 060a4dd..HEAD -- tests | grep -nE '^\+\s*! '`. Si alguna es nueva, no puede quedar fuera de alcance en una revisión que dice buscar exactamente ese defecto. Las previas pueden ir a r12, explícitamente marcadas como "previas al PR".

8. **Falta una precondición de remoto.** La Tarea 1 compara con `origin/develop` sin `git fetch`, y la verificación remota compara `headRefOid` con el HEAD local sin confirmar que la rama remota sea la misma.
   - **Corrección:** anteponer `git fetch origin develop feature/cobro-flow-contrato` y comprobar `test "$(git rev-parse origin/feature/cobro-flow-contrato)" = b1c00c3fa717202b6931a3b4d124a6a96059c792`.

CRITICA: OBJECIONES
