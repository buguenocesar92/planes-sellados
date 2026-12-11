# Plan dte-d0-ci (ronda 9): el spike DTE D0 solo corre a mano y su workflow queda clasificado en el candado del CI

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` (worktree `/home/cesar/ai-worktrees/hefesto-dte-d0-r2`). Base `3f9835da67aa3268ad77e34e016612a046ebbdfb` (`dte-d0-r7` APROBADO por Opus). Se publica en `refs/heads/spike/dte-d0`, que es la cabeza del PR #230 (base `develop`, «NO FUSIONAR — solo CI del spike»).

## Roles

- **Zona sensible: sí.** El workflow usa los secretos del environment `dte-sandbox` (OpenFactura).
- **Construye:** sonnet o Codex, nunca MiniMax. Lo decidió dev-8e por encargo de César el 2026-12-06 (`~/Dev/reports/personal/reparto-hefesto-6dic.md`).
  - Sonnet se lanza headless desde el worktree: `ARQUITECTO_ESTRICTO=0 claude -p "Ejecuta la Tarea 1 de .superpowers/minimax/dte-d0-ci/plan.md al pie de la letra; no hagas push" --model sonnet --permission-mode bypassPermissions < /dev/null > .superpowers/minimax/dte-d0-ci/construccion.log 2>&1`.
  - Codex se lanza con `codex exec` y la misma instrucción, siempre con `< /dev/null`.
  - `minimax-construye.sh` **no** se usa.
- **Revisa:** otra casa distinta de la que construyó. Si construyó sonnet, revisa Copilot cuenta 2 (`GH_CONFIG_DIR=~/.config/gh-student2 ARQUITECTO_CADENA=copilot`). Si construyó Codex, revisa Opus. `confirmar` lo da una casa distinta de la que aprobó `revisar`, y nunca Codex.
- **Sellado:** `ARQ_CRITICOS=copilot,opus`.
- **Ronda 9:** atiende la objeción de la cuarta crítica de Copilot cuenta 2 (`critica-otra-casa-r8.md`): el contenido del workflow queda fijado byte a byte. El arquitecto dejó el archivo esperado en `/home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/dte-spike-d0.esperado.yml`, que es la base con los cambios A, y la verificación lo compara con `cmp`. Así quedan fijados el `environment: dte-sandbox`, los cuatro secretos y todo lo demás.
- **Ronda 8:** atiende las 2 objeciones de la tercera crítica de Copilot cuenta 2 (`critica-otra-casa-r7.md`).
  - **1.** La precondición para fusionar exige que César sea el **único** revisor requerido y que el bypass de administradores esté deshabilitado. Sigue siendo una precondición de la fusión, no de esta tarea.
  - **2.** El paso 0 exporta `S` antes de cualquier `verificar.sh`.
- **Ronda 7:** atiende las 2 objeciones de fondo de la segunda crítica de Copilot cuenta 2 (`critica-otra-casa-r6.md`; la primera quedó en `critica-otra-casa-r5.md`).
  - **1.** `workflow_dispatch` deja elegir la rama, así que el job `spike` pasa a llevar `if: github.ref == 'refs/heads/spike/dte-d0'`: aunque alguien lo despache, solo corre con el código de la rama del spike. El test de Pest y `clasificacion.php` lo comprueban. La precondición para fusionar exige que el revisor requerido sea César.
  - **2.** El `--sha` del cierre pasa a ser `--sha "$(git rev-parse HEAD)"`.
- **Ronda 6:** atiende la objeción de fondo de Copilot cuenta 2 (`critica-otra-casa.md`, 2026-12-06T18:00). El comentario del workflow ya no promete «con la aprobación de César», porque `workflow_dispatch` no impone ninguna aprobación. Ahora dice lo que el workflow realmente hace y lo que falta antes de llevarlo a la rama por defecto. La protección del environment queda como **precondición** para fusionar el spike, en Fuera de alcance; esta tarea no lo fusiona.
- **Ronda 5:** atiende las 6 objeciones de la ronda 4, con la decisión de dev-8e:
  1. `bloqueo.md` va siempre en `.superpowers/minimax/dte-d0-ci/bloqueo.md`.
  2. El numstat previo al commit se compara contra `HEAD`, así que un `git add` no lo cambia.
  3. La versión de Pint se comprueba **antes** de usarlo.
  4. El push del cierre trae el comando literal y el chequeo de runs.
  5. Se agrega esta sección de Roles con el comando del constructor.
  6. Fuera de alcance advierte del riesgo de `workflow_dispatch` en `develop`.
- **Ronda 2:** atiende la crítica de la ronda 1, con la decisión de dev-8e:
  - **1.** Los comandos van completos y literales, sin variables que el constructor tenga que expandir.
  - **2.** Se quita el `gitleaks git`: `.gitleaks.toml:22` excluye `tests/`, así que pasaba siempre. Lo reemplazan el `gitleaks stdin` del diff con las reglas por defecto y los `grep` de contenido.
  - **3.** El diagnóstico ahora cuenta todos los usos de la constante, y el chequeo local cubre las cinco reglas.
  - **4.** Cambio de alcance pedido por dev-8e: un push ya **no** puede disparar el spike contra el sandbox sin la aprobación de César. El workflow pasa a tener solo `workflow_dispatch`, y un test nuevo lo comprueba.
  - **5.** Se verifica el numstat después de Pint y antes del commit.
- **Ronda 4:** atiende la crítica de la ronda 3.
  - **1.** El arquitecto corrió `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --version` y la salida literal es `Pint 1.30.5`, sin la `v`.
  - **2.** El test de Pest no puede correr en local porque el worktree no tiene `vendor/` y el disco está al 95 %. Por eso la aceptación se separa en dos niveles:
    - la Tarea 1 se acepta en local con `clasificacion.php` y los `grep` literales;
    - el slug solo queda aceptado cuando `ci-github.sh` sale con rc=0 y «Pint + Pest» queda en verde (Cierre 3).

    Si el CI falla, no se publica nada más: se abre un slug nuevo. Hasta ese punto el PR #230 no se fusiona.
  - **3.** Se declara en Fuera de alcance que el workflow y `tools/dte-spike/` viajan a los proyectos generados desde esta rama.
  - **4.** El comentario de `clasificacion.php` quedó corregido.
- **Ronda 3:** atiende las 5 objeciones de la ronda 2.
  - **1.** Se verifican las dos líneas literales del cuerpo del test nuevo, no solo su título. Con eso y el numstat `6	2`, el contenido queda fijado.
  - **2.** Se verifica el mensaje del commit y que no tenga atribución.
  - **3.** Las verificaciones corren de a una.
  - **4.** El arquitecto comprobó que Pint de `hefesto-pos-endurecer` es 1.30.5, la misma versión que `laravel/pint` en el `composer.lock` de esta rama. Hay una verificación que lo comprueba.
  - **5.** `clasificacion.php` solo evalúa una constante si es un literal: una cadena con comillas simples o un arreglo de cadenas. Cualquier otra cosa sale con 3 sin evaluar. El arquitecto lo probó con `[strtoupper('x')]`: salió con 3 y mostró «no es un literal simple».
- **Variable de la skill:** `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

Solo se tocan un workflow y un test de estructura del CI. No hay datos de clientes ni de personas.

## Diagnóstico

- **Rojo del CI:** el CI de GitHub sobre `3f9835da` (run 47696756618, job «Pint + Pest») falla en un solo test, «ningún workflow de la raíz queda fuera del candado ni usa ubuntu-latest» (`tests/Generador/CiDelNucleoTest.php:91-104`). El mensaje es `workflow sin clasificar: agregarlo a WORKFLOWS_HOSPEDADOS o a los de la isla`, con el arreglo sobrante `['dte-spike-d0']`. El mismo rojo ya estaba en la base `017c59a9`.
- **El workflow hoy:** `.github/workflows/dte-spike-d0.yml` tiene un solo job, `spike`.
  - Se dispara con `on.push.branches: [spike/dte-d0]` (`:4-6`).
  - Usa `runs-on: ubuntu-24.04` y `environment: dte-sandbox`, con cuatro secretos del sandbox de OpenFactura.
  - Por eso cada push a la rama vuelve a correr el spike contra el sandbox.
- **Decisión de dev-8e:**
  - El workflow se clasifica como **hospedado en GitHub**, no como isla, y se queda en el spike.
  - El push no debe dispararlo: solo `workflow_dispatch`.
  - Efecto de esa decisión: GitHub solo permite `workflow_dispatch` de un workflow que existe en la rama por defecto. El spike nunca llega ahí, así que en la práctica queda **apagado** hasta que César decida cómo correrlo. Es lo buscado.
- **Usos de las constantes** (comprobados por el arquitecto con `grep -rn "WORKFLOWS_HOSPEDADOS\|JOBS_SOLO_EN_GITHUB"` sobre todo el repo: solo aparecen en `tests/Generador/CiDelNucleoTest.php`):
  - `:76-81`: cada job hospedado usa `RUNS_ON_CONMUTABLE`, salvo los de `JOBS_SOLO_EN_GITHUB`, que usan `ubuntu-24.04`. El job usa secretos de un environment y no puede correr en hardware propio, así que se declara `dte-spike-d0/spike` en `JOBS_SOLO_EN_GITHUB`.
  - `:83-89`: cada excepción nombra un workflow hospedado y un job que existe.
  - `:91-104`: no queda ningún workflow sin clasificar y ninguno usa `ubuntu-latest`.
  - `:373-376`: ningún hospedado contiene `--test-directory=packages/hefesto-php/tests`. `dte-spike-d0.yml` no lo contiene.
- **Política de workflows:** el arquitecto corrió `tools/security/check-workflow-policy.sh` sobre una copia con el cambio de la Tarea 1, y salió con 0.
- **Chequeo local:** el worktree no tiene `vendor/`. `clasificacion.php` replica las cinco reglas anteriores y la regla nueva (que los disparadores sean exactamente `['workflow_dispatch']`). Lee las constantes del propio test y usa el `symfony/yaml` del checkout principal. El arquitecto lo probó:
  - sobre la base, sale con 1 e imprime `FALLOS: sin clasificar: dte-spike-d0 | dte-spike-d0 tiene disparadores distintos de workflow_dispatch`;
  - sobre una copia con el cambio de la Tarea 1, sale con 0 e imprime `CLASIFICACION_OK`.

  En esa copia, el numstat del workflow dio `4	3`, el del test dio `8	2`, Pint pasó y `php -l` pasó. La suite completa la corre el CI.

## Patrones de diseño (Refactoring Guru)

No aplica. Son una entrada en una lista, otra en un mapa de excepciones, un disparador y un test; no hay estructura nueva. Evaluado contra el catálogo (https://refactoring.guru/design-patterns/catalog): ningún patrón tiene una regla de conveniencia que se cumpla aquí.

## Fuera de alcance

- `tools/dte-spike/` y cualquier workflow distinto de `dte-spike-d0.yml`.
- Las demás líneas de `dte-spike-d0.yml`: jobs, environment, secretos, `concurrency` y artefacto.
- `generador/Operaciones/Exclusiones.php:117-153` no excluye `.github/workflows/dte-spike-d0.yml` ni `tools/dte-spike/`, así que viajarían a un proyecto generado desde esta rama. No hace daño: la rama del spike nunca se fusiona y no se generan proyectos desde ella. Si el spike llega a `develop`, la exclusión va en otro slug.
- El aviso de PHP de `redactor_test.php:167` (`unlink` de un directorio).
- Correr el spike: **nunca** se lanza `gh workflow run` ni se dispara a mano.
- **PRECONDICIÓN para volver a correr el spike:** el redactor de `out/` debe eliminar nombre, domicilio y cualquier dato personal del emisor, no solo secretos y RUT (slug `dte-redactor-datos-personales`). Hoy `spike.php:29-30,86-102` incorpora `OPENFACTURA_DEV_EMISOR_JSON` al DTE y el redactor deja pasar otros valores de texto; el workflow publica `out/` como artefacto. Esta tarea no lo corrige; con ella el spike ya no se puede disparar.
- Cualquier otro test que falle en el CI se anota en `.superpowers/minimax/dte-d0-ci/bloqueo.md`, y ahí se PARA.
- **Advertencia de seguridad.** Con solo `workflow_dispatch`, si este workflow llega a `develop` o `main`, cualquiera con permiso de escritura en el repo podría dispararlo con los secretos de `dte-sandbox`.
  - Por eso no debe llegar ahí sin una decisión de César. **Precondición para fusionar el spike** (no para esta tarea, que no fusiona): que `gh api repos/Hefesto-spa/hefesto-scaffold/environments/dte-sandbox --jq '[.protection_rules[] | select(.type=="required_reviewers") | .reviewers[].reviewer.login] == ["buguenocesar92"] and .can_admins_bypass == false'` dé `true`: César es el **único** revisor requerido de `dte-sandbox` y los administradores no pueden saltarse la aprobación.
  - Conviene además que el environment `dte-sandbox` exija aprobación (required reviewers: César). Eso se configura en GitHub, fuera del código, y no es parte de esta tarea: lo hace César o un admin de la org.

## Tarea 1: spike solo a mano, workflow clasificado y su test

**Cambian exactamente dos archivos.** (El numstat esperado es `4	3` en el workflow y `8	2` en el test.)

**A. `.github/workflows/dte-spike-d0.yml`.** Estas cuatro líneas (`:3-6`):
```yaml
# Solo en la rama del spike. Nunca llega a develop ni a main.
on:
  push:
    branches: [spike/dte-d0]
```
se reemplazan por estas cuatro, literales:
```yaml
# Solo workflow_dispatch: un push no lo dispara (usa los secretos del sandbox de OpenFactura).
# No llega a develop ni a main sin que dte-sandbox exija la aprobación de César.
on:
  workflow_dispatch:
```
Además, justo debajo de la línea `    name: Spike OpenFactura sandbox` del job `spike`, se agrega esta línea literal:
```yaml
    if: github.ref == 'refs/heads/spike/dte-d0'
```
El resto del archivo no cambia.

**B. `tests/Generador/CiDelNucleoTest.php`.** Lleva tres cambios:
1. La línea 13 queda, literal:
   ```php
   const WORKFLOWS_HOSPEDADOS = ['base-images', 'ci', 'contratos-node', 'core-rs', 'core-wasm', 'data-py', 'dte-spike-d0', 'esquemas-ui', 'gateway-go', 'gateway-imagen', 'generador', 'integracion-nucleo', 'motor-declarativo', 'preview', 'supply-chain'];
   ```
2. La línea `const JOBS_SOLO_EN_GITHUB = [];` queda, literal:
   ```php
   const JOBS_SOLO_EN_GITHUB = ['dte-spike-d0/spike' => 'Usa el environment dte-sandbox con los secretos del sandbox de OpenFactura: no corre en hardware propio.'];
   ```
3. Al final del archivo, después de la última línea `});`, se agregan una línea en blanco y este bloque literal:
   ```php
   it('el spike DTE D0 solo corre a mano: ningún push ni PR lo dispara contra el sandbox', function (): void {
       $workflow = workflowDeCi('dte-spike-d0');
       expect(array_keys(disparadoresDe($workflow)))->toBe(['workflow_dispatch'])
           ->and($workflow['jobs']['spike']['if'] ?? null)->toBe("github.ref == 'refs/heads/spike/dte-d0'");
   });
   ```

**Pasos.** Todos se corren desde `/home/cesar/ai-worktrees/hefesto-dte-d0-r2`.

0. Antes de todo, en la misma shell que correrá los demás pasos: `export S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts && test -x "$S/verificar.sh"`. Si falla, escribir en `.superpowers/minimax/dte-d0-ci/bloqueo.md` y PARAR.

1. **Rojo**, antes de editar. Debe imprimir `FALLOS: sin clasificar: dte-spike-d0 | dte-spike-d0 tiene disparadores distintos de workflow_dispatch`:
   `bash $S/verificar.sh dte-d0-ci 1 --rojo 'php /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/clasificacion.php /home/cesar/ai-worktrees/hefesto-dte-d0-r2'`
2. Aplicar A y B.
3. Comprobar la versión de Pint y luego correrlo sobre el test:
   `test "$(/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --version)" = "Pint 1.30.5" && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint tests/Generador/CiDelNucleoTest.php`
   Si la versión no coincide, Pint no se corre: se escribe en `.superpowers/minimax/dte-d0-ci/bloqueo.md` la salida de `pint --version` y se PARA.
4. Comprobar el numstat contra `HEAD`, **antes** del commit (no depende de lo que haya en el índice):
   `test "$(git diff HEAD --numstat -- tests/Generador/CiDelNucleoTest.php | cut -f1,2)" = "$(printf "8\t2")" && test "$(git diff HEAD --numstat -- .github/workflows/dte-spike-d0.yml | cut -f1,2)" = "$(printf "4\t3")"`
   Si falla, escribir en `.superpowers/minimax/dte-d0-ci/bloqueo.md` la salida de `git diff HEAD` y PARAR.
5. Hacer el commit:
   `git -c core.fsmonitor=false commit --only -m "El spike DTE D0 solo corre a mano y su workflow queda clasificado en el candado del CI" -- .github/workflows/dte-spike-d0.yml tests/Generador/CiDelNucleoTest.php`
   - Sin variables `*_OMITIR` y sin `--no-verify`.
   - Sin `Co-Authored-By` ni ninguna atribución a una IA.
   - Si un hook falla, anotar su mensaje literal en `.superpowers/minimax/dte-d0-ci/bloqueo.md` y PARAR.

**Verificaciones verdes**, después del commit, literales:
- `bash $S/verificar.sh dte-d0-ci 1 'cmp /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/dte-spike-d0.esperado.yml .github/workflows/dte-spike-d0.yml'` (el workflow queda exactamente igual al esperado).
- `bash $S/verificar.sh dte-d0-ci 1 'php /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/clasificacion.php /home/cesar/ai-worktrees/hefesto-dte-d0-r2'`. Debe imprimir `CLASIFICACION_OK`.
- `bash $S/verificar.sh dte-d0-ci 1 'php -l tests/Generador/CiDelNucleoTest.php && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php && bash tools/security/check-workflow-policy.sh "$PWD"'`
- `bash $S/verificar.sh dte-d0-ci 1 'test "$(git diff --name-only 3f9835da67aa3268ad77e34e016612a046ebbdfb HEAD | sort | tr "\n" " ")" = ".github/workflows/dte-spike-d0.yml tests/Generador/CiDelNucleoTest.php " && test "$(git diff --numstat 3f9835da67aa3268ad77e34e016612a046ebbdfb HEAD -- tests/Generador/CiDelNucleoTest.php | cut -f1,2)" = "$(printf "8\t2")" && test "$(git diff --numstat 3f9835da67aa3268ad77e34e016612a046ebbdfb HEAD -- .github/workflows/dte-spike-d0.yml | cut -f1,2)" = "$(printf "4\t3")" && test "$(git rev-list --count 3f9835da67aa3268ad77e34e016612a046ebbdfb..HEAD)" = 1'`
- `bash $S/verificar.sh dte-d0-ci 1 'grep -qxF "it('"'"'el spike DTE D0 solo corre a mano: ningún push ni PR lo dispara contra el sandbox'"'"', function (): void {" tests/Generador/CiDelNucleoTest.php && grep -qxF "    expect(array_keys(disparadoresDe(\$workflow)))->toBe(['"'"'workflow_dispatch'"'"'])" tests/Generador/CiDelNucleoTest.php && grep -qxF "        ->and(\$workflow['"'"'jobs'"'"']['"'"'spike'"'"']['"'"'if'"'"'] ?? null)->toBe(\"github.ref == '"'"'refs/heads/spike/dte-d0'"'"'\");" tests/Generador/CiDelNucleoTest.php && grep -qxF "    if: github.ref == '"'"'refs/heads/spike/dte-d0'"'"'" .github/workflows/dte-spike-d0.yml'`
- `bash $S/verificar.sh dte-d0-ci 1 'test "$(git log -1 --format=%s)" = "El spike DTE D0 solo corre a mano y su workflow queda clasificado en el candado del CI" && ! git log -1 --format=%B | grep -qiE "co-authored-by|generated with|claude|anthropic"'`
- `bash $S/verificar.sh dte-d0-ci 1 'test "$(/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --version)" = "Pint 1.30.5" && grep -qF "\"version\": \"v1.30.5\"" <(python3 -c "import json; d=json.load(open(\"composer.lock\")); print(json.dumps([p for p in d[\"packages-dev\"]+d[\"packages\"] if p[\"name\"]==\"laravel/pint\"][0]))")'`
- `bash $S/verificar.sh dte-d0-ci 1 'grep -qxF "  workflow_dispatch:" .github/workflows/dte-spike-d0.yml && ! grep -qE "^\s*(push|pull_request|pull_request_target|schedule|workflow_run):" .github/workflows/dte-spike-d0.yml && ! grep -qE "ubuntu-latest|--test-directory=packages/hefesto-php/tests" .github/workflows/dte-spike-d0.yml && grep -qF "ningún push ni PR lo dispara contra el sandbox" tests/Generador/CiDelNucleoTest.php && grep -qF "dte-spike-d0/spike" tests/Generador/CiDelNucleoTest.php'`
- `bash $S/verificar.sh dte-d0-ci final 'git diff 3f9835da67aa3268ad77e34e016612a046ebbdfb HEAD | gitleaks stdin --no-banner --redact --config /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/gitleaks-default.toml'`. `gitleaks-default.toml` solo dice `[extend] useDefault = true`: usa las reglas por defecto sin el allowlist de `tests/` del repo. El arquitecto comprobó que con un token `ghp_` de prueba sale con 1. Con `--config /dev/null` no hay reglas y pasa siempre.

**Reglas para el constructor:**
- Las llamadas a `verificar.sh` se corren **de a una**, en el orden del plan y esperando que termine cada una. Nunca en paralelo ni en segundo plano: comparten `verificacion.txt`.
- `bloqueo.md` va **siempre** en `.superpowers/minimax/dte-d0-ci/bloqueo.md`, que está ignorado por git. Es la única excepción a la regla de no tocar otros archivos.
- Si el numstat del paso 4 falla, `bloqueo.md` lleva la salida de `git diff HEAD` y la de `pint --version`.
- No toca este plan, `clasificacion.php` ni `verificacion.txt` a mano.
- Fuera de `bloqueo.md`, no toca ningún archivo que no sea uno de los dos de la tarea.
- No hace push ni dispara workflows.
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su fin, no lo toca: escribe `.superpowers/minimax/dte-d0-ci/bloqueo.md` con la línea y PARA.

## Cierre (no lo hace el constructor)

1. `bash $S/claude-arquitecto.sh revisar dte-d0-ci` con la casa que indica `## Roles`. Como es zona sensible, después va `bash $S/claude-arquitecto.sh confirmar dte-d0-ci`, también según `## Roles`.
2. Push, desde el worktree:
   1. `git fetch origin spike/dte-d0 && test "$(git rev-parse origin/spike/dte-d0)" = 3f9835da67aa3268ad77e34e016612a046ebbdfb`. Si no coincide, alguien movió la rama: PARAR y avisar a dev-8e.
   2. `git push origin HEAD:refs/heads/spike/dte-d0`, sin `--force`.
   3. Con el cambio de la Tarea 1, ese push **no** dispara el spike. Comprobarlo con `gh run list -R Hefesto-spa/hefesto-scaffold --workflow dte-spike-d0.yml --commit "$(git rev-parse HEAD)" --json databaseId --jq length`, que debe dar `0`. Si da más que 0, cancelar cada run con `gh run cancel <id> -R Hefesto-spa/hefesto-scaffold` y avisar a dev-8e.
3. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$(git rev-parse HEAD)" --intervalo 120`: debe dar rc=0, con «Pint + Pest» y «CI listo» en verde.
4. Hito a dev-8e. El PR #230 **no se fusiona**.

Sellado con crítica externa: `.superpowers/minimax/dte-d0-ci/critica-otra-casa.md` (Copilot cuenta 2, 2026-12-06T18:07, ronda 9). La última objeción queda fuera de alcance por decisión del coordinador dev-8e (6-dic): precondición del spike, slug aparte (`dte-redactor-datos-personales`). Las críticas anteriores están en `critica-otra-casa-r5.md` a `-r8.md` y quedaron atendidas.

PLAN_LISTO
