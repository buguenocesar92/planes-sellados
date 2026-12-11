# ci-github: las suites corren en GitHub, no en el Xeon

Todas las rutas de este plan son relativas a la raíz del repo config-claude.
`K=skills/minimax-con-arquitecto-claude` y `S=$PWD/$K/scripts`.

## Diagnóstico

César pidió el 4-dic-2026: «todo debería correr en GitHub». El CI/CD del Xeon está apagado desde el
2-dic: en el Xeon solo se construye código, sin carga. Pero la verificación de los planes sigue
corriendo las suites completas en local:

- `$K/scripts/verificar.sh:1-186` corre cualquier comando con `bash -c`. Los planes le pasan Pest
  completo, PHPStan, Playwright y E2E, que van a la cola de `~/bin/carga-segura`, un trabajo a la
  vez.
- Caso real, seguridad-graneros #407 (4-dic): la verificación final del release estuvo detenida
  5 h 26 min. `actionlint` quedó en deadlock (futex, 0 % de CPU) con el candado de `verificar.sh`
  tomado, mientras los 26 checks del mismo commit ya estaban en verde en GitHub.

La evidencia de que la suite pasó se obtiene dos veces. La de GitHub es más rápida (shards, runner
de 4 núcleos); la local es la que bloquea.

**Diseño.** Un script nuevo, `$K/scripts/ci-github.sh`, convierte los checks de GitHub de un commit
en un código de salida. El plan lo usa como comando de verificación dentro de `verificar.sh`. La
compuerta, el espejo y `verificacion.txt` no cambian. Regla nueva (SKILL.md):

- Las suites completas se verifican con `ci-github.sh` sobre el commit publicado.
- En local quedan solo:
  - el test focal rojo→verde de cada tarea, con un archivo o `--filter`;
  - los linters rápidos;
  - los escáneres estáticos.

`sellar` avisa, sin bloquear, cuando una verificación `final` del plan corre una suite completa en
local.

## Patrones de diseño (Refactoring Guru)

**No.** Es un script de sondeo único y un aviso de una regex: no hay jerarquía ni variación que
justifique un patrón.

## Tarea 1: `$K/scripts/ci-github.sh`

Uso: `bash ci-github.sh --repo <dueño/repo> [--sha <sha>] [--timeout <s>] [--intervalo <s>]`

**Argumentos (salida 64 si no valen, sin llamar a `gh`):**

- `--repo` es obligatorio y tiene que casar con `^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$`.
  - Se rechaza un dueño o un repo igual a `.` o `..`.
- `--sha` tiene que ser de 40 hex.
  - Por omisión se usa `git rev-parse HEAD` del directorio actual.
  - Fuera de un repo git y sin `--sha`, sale 64.
- `--timeout` (por omisión 5400) e `--intervalo` (por omisión 120) son enteros.
  - `--timeout` tiene que ser ≥ 1.
  - `--intervalo` tiene que ser ≥ 1, salvo con `CI_GITHUB_TEST=1`, donde se admite 0.
- `jq` es una dependencia comprobada al inicio. Si falta, sale 2.

**Cuenta por dueño.** La comparación no distingue mayúsculas. Nunca se usa `gh auth switch`.

| Dueño | Cuenta |
|---|---|
| `graneros-municipalidad` o `muni-graneros` | `muni-graneros` |
| `hefesto-spa` o `buguenocesar92` | `buguenocesar92` |
| cualquier otro | sale 64 con «dueño sin cuenta asignada» |

- El token sale de `gh auth token --user <cuenta>`. Si ese comando falla o devuelve vacío, sale 2
  con «sin token para <cuenta>» y no llama a la API. Así se evita que `gh` caiga en la cuenta activa
  de otra entidad.
- El token se pasa solo en el entorno de las llamadas a `gh api` (`GH_TOKEN=... gh api ...`). Nunca
  se imprime ni se escribe.

**Commit publicado.** Primero se llama a `gh api repos/<repo>/commits/<sha>`.

- Si falla y stderr contiene `HTTP 404` o `HTTP 422`, sale 3 con «el commit <sha> no está publicado
  en <repo>: empuja la rama». No consulta checks.
- Cualquier otro error (403, 429, 5xx) cuenta como vuelta fallida, igual que en el bucle.

**Bucle.** El reloj es `date +%s`. Se termina cuando `ahora - inicio >= timeout`.

Cada vuelta hace dos llamadas:

- `gh api --paginate repos/<repo>/commits/<sha>/check-runs`. La salida (un objeto JSON por página)
  se lee con `jq -s '[.[].check_runs[]]'`.
- `gh api repos/<repo>/commits/<sha>/status`. Se evalúa solo `.statuses[]`, uno por `context`. El
  `.state` de nivel superior se ignora, porque vale `pending` cuando no hay estados.

**Errores de la API.** Una vuelta es fallida si alguna de las dos llamadas sale distinto de 0 o
devuelve un JSON que `jq` no puede leer.

- Una vuelta fallida nunca cuenta como verde ni como «sin checks».
- Con 5 vueltas fallidas consecutivas, sale 2 con «API de GitHub no disponible».
- El contador vuelve a 0 solo en una vuelta en que las dos llamadas responden bien.

**Clasificación.**

| Clase | Qué entra |
|---|---|
| Pendiente | check run con `status` distinto de `completed`; estado clásico `pending` |
| Verde | conclusión `success`, `skipped` o `neutral`; estado clásico `success` |
| No verde | todo lo demás: `cancelled`, `failure`, `timed_out`, `action_required`, `stale`, `startup_failure`; estados `failure` o `error` |

**Salidas.**

| Situación | Salida |
|---|---|
| Hay pendientes y no se agotó el timeout | duerme `--intervalo` y vuelve a consultar |
| Hay pendientes al agotarse el timeout | 124 |
| 0 checks, sigue esperando hasta el timeout | 4, con «no hay checks para <sha>: ¿el workflow corre en esta rama?» |
| Sin pendientes, con checks, todos verdes | 0 |
| Sin pendientes, con al menos un no verde | 1 |

**Lo que imprime al final**, en cualquier salida que llegue a consultar checks:

- una línea por check, ordenadas por nombre: `<conclusión|pendiente>\t<nombre>\t<url>`;
- un resumen: `ci-github: <repo>@<sha 7>: <N> checks, <V> verdes, <F> no verdes, <P> pendientes`.

`set -uo pipefail`, sin `eval`.

### Tests de aceptación: `$K/tests/ci-github.bats`

`load aislar` y `aislar_entorno`. Cada test exporta `CI_GITHUB_TEST=1` salvo el 13d, y usa
`SHA=0123456789abcdef0123456789abcdef01234567`.

El mock de `gh` va en `$BATS_TEST_TMPDIR/bin`, antepuesto al `PATH`:

- Registra cada invocación en `$BATS_TEST_TMPDIR/gh.log`: los argumentos, más
  `TOKEN:<usuario>` si `GH_TOKEN` vale `tok-<usuario>`.
- `auth token --user X`: imprime `tok-X` y sale 0, salvo que exista `resp/token.rc`; entonces
  imprime nada y sale con ese código.
- `api ...`: elige la cola según el argumento.
  - Si contiene `/check-runs`, la cola es `resp/check-runs/`.
  - Si contiene `/status`, la cola es `resp/status/`.
  - Si no, es `resp/commit/`.
- De la cola se consume el fixture de número más bajo: `<n>.json` es el cuerpo y `<n>.rc` el código
  (0 si falta). `<n>.err` va a stderr.
- Con la cola vacía, se repite el último fixture consumido.
- Cada llamada a `api` duerme 0.05 s, para que los tests de timeout no hagan espera activa.

Fixtures por defecto de cada test, salvo que el test diga otra cosa:

- `commit/1.json` es `{}`.
- `status/1.json` es `{"state":"pending","statuses":[],"total_count":0}`.

Tests:

1. Todo verde sale 0. Tres check runs `completed/success`. La salida trae las 3 líneas y el resumen
   `3 checks, 3 verdes, 0 no verdes, 0 pendientes`.
2. Sin estados clásicos no se cuelga. Dos check runs en success, con el `status` por defecto: sale 0.
3. `skipped` y `neutral` cuentan como verdes: sale 0.
4. Un `failure` sale 1. La salida contiene `failure` y el nombre del check.
5. `cancelled` no es verde: sale 1.
6. Un estado clásico `{"context":"x","state":"error"}` con check runs en success sale 1.
7. Pendiente y después verde sale 0. `check-runs/1.json` trae `in_progress` y `2.json` trae
   `completed/success`. El log tiene al menos 2 llamadas a check-runs.
8. Un 403 nunca da verde. `check-runs/1` sale con rc=1, cuerpo vacío y `HTTP 403` en `.err`;
   `2.json` trae `failure`. Sale 1.
9. Cinco vueltas fallidas seguidas salen 2. check-runs siempre con rc=1. Sale 2 y stderr dice
   «API de GitHub no disponible».
10. Sin checks hasta el timeout sale 4. Lista vacía, `--timeout 1 --intervalo 0`.
11. Pendiente hasta el timeout sale 124. Siempre `queued`, `--timeout 1 --intervalo 0`.
12. Commit no publicado.
    - a) `commit/1` con rc=1 y `HTTP 404` en `.err`: sale 3 y el log no tiene `check-runs`.
    - b) `commit/1` con rc=1 y `HTTP 403`, y `commit/2.json` `{}` con checks verdes: sale 0, no 3.
13. Argumentos inválidos salen 64 sin llamadas `api` en el log. Un `@test` por caso:
    - a) `--repo 'a b/c'`;
    - b) `--repo Hefesto-spa/..`;
    - c) `--sha abc`;
    - d) `env -u CI_GITHUB_TEST bash ci-github.sh --repo Hefesto-spa/x --sha $SHA --intervalo 0`;
    - e) sin `--sha` en un directorio sin git.
14. Cuenta por dueño.
    - a) `--repo Graneros-Municipalidad/x`: las líneas `api` del log llevan `TOKEN:muni-graneros`.
    - b) `--repo hefesto-spa/x`: llevan `TOKEN:buguenocesar92`.
    - En los dos, el log no contiene `auth switch`.
15. Dueño desconocido: `--repo otro/x` sale 64, sin llamadas `api`.
16. Token fallido: con `resp/token.rc` = 1, sale 2 y el log no tiene llamadas `api`.
17. El token no se filtra. Ni la salida ni stderr contienen `tok-`.
18. El sha por omisión. En un repo temporal (`git init -q`, un commit vacío con
    `-c user.name=t -c user.email=t@t`), sin `--sha`, el log contiene `commits/<sha de HEAD>`.
19. Dentro de `verificar.sh`:
    - preparación: `export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"`, un repo temporal con
      `git init -q`, `cd` a él y mock en verde;
    - se corre `bash "$BATS_TEST_DIRNAME/../scripts/verificar.sh" demo final "bash $BATS_TEST_DIRNAME/../scripts/ci-github.sh --repo Hefesto-spa/x --sha $SHA --intervalo 0"`;
    - resultado: sale 0 y `.superpowers/minimax/demo/verificacion.txt` contiene la línea exacta
      `### VERIFICAR fin tarea=final rojo=0 exit=0`.

Verificación de la tarea (el test rojo antes de escribir el script):

- `bash $S/verificar.sh ci-github 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/ci-github.bats'`
- `bash $S/verificar.sh ci-github 1 'bats skills/minimax-con-arquitecto-claude/tests/ci-github.bats'`
- `bash $S/verificar.sh ci-github 1 'shellcheck skills/minimax-con-arquitecto-claude/scripts/ci-github.sh'`

## Tarea 2: aviso en `sellar` y sección en SKILL.md

**Aviso en `$K/scripts/claude-arquitecto.sh`, comando `sellar`.** Va después de las validaciones
que ya existen y no cambia el código de salida.

- Se revisan las líneas del plan que casan con
  `verificar\.sh[[:space:]]+[^[:space:]]+[[:space:]]+final([[:space:]]|$)`. Cuentan también las que
  están dentro de bloques de código.
- Se salta toda línea que contenga `ci-github.sh`.
- Se avisa si una línea casa con alguna de estas formas:
  - `(^|[ /'])(pest|phpunit)([ ']|$)`, sin `--filter` y sin ningún argumento que termine en `.php`;
  - `phpstan analyse`;
  - `playwright test`;
  - `npm run test:e2e`;
  - `make test`;
  - `artisan test` sin `--filter`.
- El aviso va a stderr, una vez por plan:
  `aviso: la verificación final corre una suite completa en local; las suites van en GitHub con ci-github.sh (SKILL.md, «Suites en GitHub»)`

**SKILL.md:** sección nueva `## Suites en GitHub`, de 10 a 15 líneas, con:

- la regla;
- el uso de `ci-github.sh` y sus siete códigos de salida: 0, 1, 2, 3, 4, 64 y 124;
- que el commit tiene que estar empujado y con su CI disparado (un PR, borrador si hace falta);
- qué queda en local;
- el porqué: el CI del Xeon está apagado y el caso #407.

### Tests de aceptación: agregar a `$K/tests/claude-arquitecto.bats`

Cada plan de prueba es válido para `sellar`: incluye `$SECCION` (`claude-arquitecto.bats:8`), una
`## Tarea 1` y `PLAN_LISTO`.

1. Con la línea `bash $S/verificar.sh demo final './vendor/bin/pest'`: `[ "$status" -eq 0 ]` y la
   salida contiene `las suites van en GitHub con ci-github.sh`.
2. Con `... final './vendor/bin/pest --filter Foo'`: sale 0 y la salida no contiene
   `las suites van en GitHub`.
3. Con `... final 'bash x/ci-github.sh --repo Hefesto-spa/x'`: sin aviso.
4. Con `... 1 './vendor/bin/pest'`, en una tarea numerada y no en final: sin aviso.
5. Con `... final 'php artisan test'`: con aviso.
6. `"$BATS_TEST_DIRNAME/../SKILL.md"` contiene `## Suites en GitHub`. Las líneas hasta el
   siguiente `## ` nombran `ci-github.sh` y los números 0, 1, 2, 3, 4, 64 y 124.

Verificación:

- `bash $S/verificar.sh ci-github 2 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats'`
- `bash $S/verificar.sh ci-github 2 'bats skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats'`

## Tarea 3: CLAUDE.md alineado con la regla

En `CLAUDE.md` (raíz del repo), paso 4 del «Flujo único», la línea 75 queda así:
`   - Test focal de cada tarea, \`tsc --noEmit\` y \`ruff\` en local; PHPStan nivel 8 y las suites completas (Pest/Playwright/E2E) en GitHub, con \`ci-github.sh\` sobre el commit publicado (skill, «Suites en GitHub»).`
No se toca ninguna otra línea.

Verificación:
- `bash $S/verificar.sh ci-github 3 'grep -q "suites completas (Pest/Playwright/E2E) en GitHub, con \`ci-github.sh\`" CLAUDE.md'`
- `bash $S/verificar.sh ci-github 3 'test "$(git diff --numstat main -- CLAUDE.md | cut -f1,2)" = "$(printf "1\t1")"'`

## Precisiones tras la crítica 2 (mandan sobre lo anterior)

1. **Intervalo en los tests.** TODOS los tests de `ci-github.bats` pasan `--intervalo 0`.
2. **Precedencia de las salidas.** En cada vuelta, el orden es:
   1. Si la vuelta falló, se suma al contador. Si llega a 5, sale 2.
   2. Si la vuelta respondió bien, se clasifica y puede salir 0 o 1.
   3. Luego se mira el reloj. Agotado el timeout, sale 124 si la última vuelta buena tenía pendientes. Sale 4 si nunca hubo una vuelta buena con checks. Sale 2 si ninguna vuelta respondió bien.
   Una vuelta fallida no cambia el último estado bueno.
3. **El commit se reintenta.** La llamada a `commits/<sha>` se repite en cada vuelta hasta que responde 0. Cuenta para el contador de 5 y se rige por el mismo reloj. Recién cuando responde 0 se consultan checks. El test 12b, además, comprueba que el log tiene 2 llamadas a `commits/` antes de la primera a `check-runs`.
4. **Mensaje del 404 y el 422.** La salida 3 dice: «el commit <sha> no existe en <repo> o la cuenta <cuenta> no tiene acceso: empuja la rama o revisa la cuenta».
5. **Reejecuciones y cancelaciones por concurrencia.** Antes de clasificar, se queda un solo check run por `name`: el de mayor `id`. Un `cancelled` reemplazado por un run posterior del mismo nombre ya no cuenta. Para los estados clásicos se queda el primero de cada `context`, porque la API los devuelve del más nuevo al más viejo.
   - **Test 20:** check runs `{id:1,name:"ci",cancelled}` y `{id:2,name:"ci",success}`. Sale 0.
   - **Test 21:** `{id:2,name:"ci",cancelled}` y `{id:1,name:"ci",success}`. Sale 1.
6. **Cuentas.** No es un falso positivo de mezcla: el 2-dic se transfirieron los repos municipales de `muni-graneros` a la organización `Graneros-Municipalidad`. La cuenta `muni-graneros` es su dueña y ve sus repos. `Hefesto-spa` es la organización de Hefesto, y la cuenta personal es su dueña.
7. **Roles.** `ci-github.sh` en la verificación `final` lo corre quien publica, es decir, el coordinador, después de empujar la rama. No lo corre el constructor, que no empuja. Las tareas numeradas del constructor siguen con los tests focales en local. Para la final del constructor bastan `red-team-fuzzer`, `universal-pattern-detector` y el test focal. Retener el candado de `verificar.sh` mientras espera es intencional: es una verificación del mismo slug.
8. **Test 6 de la Tarea 2.** Se comprueba cada código como palabra completa en la sección: `grep -wq` sobre 0, 1, 2, 3, 4, 64 y 124, uno por uno.
9. **Aviso por stderr y una sola vez.** Los tests 1 y 5 de la Tarea 2 usan `run --separate-stderr`. El aviso tiene que estar en `$stderr` y no en `$output`. Un plan con dos líneas finales de Pest completo produce exactamente una línea de aviso, con `grep -c` igual a 1 (test 7).
10. **Regex de `pest` y `phpunit`.** Se aplica sobre la línea entera. `(^|[[:space:]/'"])(pest|phpunit)([[:space:]'"]|$)` casa con `./vendor/bin/pest`, `vendor/bin/phpunit` y `pest --parallel`. No casa con `pestaña` ni `phpunit.xml`. Se excluye si la línea contiene `--filter` o un token que termina en `.php`. Más casos de prueba en la Tarea 2: `'./vendor/bin/pest --parallel'` con aviso (test 8) y `'./vendor/bin/pest tests/Feature/FooTest.php'` sin aviso (test 9).
11. **CLAUDE.md.** Se resuelve con la Tarea 3.
12. **Test 13e aislado.** Se corre con `GIT_CEILING_DIRECTORIES="$BATS_TEST_TMPDIR"` y `cd` a un subdirectorio nuevo de `$BATS_TEST_TMPDIR`.
13. **Test 17 con token presente.** Además de comprobar que no aparece `tok-`, el log tiene que contener `TOKEN:buguenocesar92` en las líneas `api`.
14. **URL ausente.** Si un check run no trae `html_url` o un estado clásico no trae `target_url`, la URL se imprime como `-`. El test 6 de la Tarea 1 usa un estado sin `target_url` y su línea termina en `\t-`.
15. **Prueba sin jq (test 22).** El `PATH` del test es solo un directorio con enlaces a `bash`, `git`, `date`, `sleep`, `cat`, `printf`, `sort`, `cut`, `tr`, `head` y el mock de `gh`, sin `jq`. Sale 2, el mensaje menciona `jq` y el log no tiene llamadas `api`.

## Precisiones tras la crítica 3 (mandan sobre todo lo anterior)

16. **Host fijo.** Todas las llamadas a `gh` van con `env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN GH_TOKEN=<token> gh api --hostname github.com ...`.
    - **Test 23:** con `GH_HOST=evil.example` y `GH_ENTERPRISE_TOKEN=x` exportadas, el mock registra su entorno y ninguna de las dos aparece en las llamadas `api`. Además, todas las líneas `api` contienen `--hostname github.com`.
17. **El token nunca va en argumentos.** El test 17 también comprueba que ninguna línea del log de argumentos del mock contiene `tok-`. El token solo entra por el entorno.
18. **Ningún test usa el timeout por defecto.** Todos los tests pasan `--timeout 5` como máximo, y `--timeout 1` los de timeout. Cada test corre envuelto en `timeout 30`. Un error del script hace fallar el test en segundos y no lo cuelga.
19. **Orden de las salidas al agotarse el timeout.** El orden reemplaza el de la precisión 2.3:
    1. Ninguna vuelta respondió bien: sale 2.
    2. Hubo vueltas buenas, pero ninguna con checks: sale 4.
    3. Si no, sale 124.
20. **Test 6 de la Tarea 2.** La sección `## Suites en GitHub` tiene una tabla con una fila por código, con la forma `| <código> | <significado> |`. El test comprueba con `grep -Eq '^\| *<código> *\|'` cada código: 0, 1, 2, 3, 4, 64 y 124.
21. **Dónde va el aviso.** Entra en `claude-arquitecto.sh`, entre `sellar_plan` y el `echo` que imprime SELLADO (hoy, líneas ~1332-1333), como `_avisar_suites_locales "$WORK/plan.md" || true`. Dentro de la función, cada tubería con `grep` termina en `|| true`. La función nunca cambia la salida de `sellar`.
22. **Flujo del coordinador en SKILL.md.** La sección `## Suites en GitHub` dice el orden:
    1. El constructor termina.
    2. El coordinador empuja la rama y abre o actualiza el PR, en borrador si hace falta.
    3. El coordinador corre `bash $S/verificar.sh <slug> final 'bash $S/ci-github.sh --repo <dueño/repo>'` en el worktree.
    4. Recién entonces se corre `revisar`.
    El test 6 comprueba además que la sección contiene `revisar` y `ci-github.sh --repo`.
23. **Verificación de la Tarea 3 sin depender de `main`.** El segundo comando pasa a ser `test "$(git diff --numstat "$(git merge-base HEAD main)" HEAD -- CLAUDE.md | cut -f1,2)" = "$(printf "1\t1")"`.
24. **Rutas absolutas en los tests.** Todo test llama al script como `bash "$BATS_TEST_DIRNAME/../scripts/ci-github.sh"`. El 13d también.
25. **Versión de bats.** `claude-arquitecto.bats` agrega `bats_require_minimum_version 1.5.0` al principio. `ci-github.bats` también lo hace si usa `--separate-stderr`.
26. **Cuenta de `muni-graneros`: es un falso positivo de la crítica.** La transferencia a `Graneros-Municipalidad` es un hecho comprobado:
    - `gh repo view Graneros-Municipalidad/seguridad-graneros` con el token de `muni-graneros` responde, y el PR #407 se consultó así el 4-dic.
    - Lo registra la memoria muni-repos-en-organizacion-graneros-municipalidad, del 2-dic.
    La sección de cuentas de CLAUDE.md queda fuera de alcance.

## Precisiones tras la crítica 4 (mandan sobre todo lo anterior)

27. **El host fijo también al pedir el token.** La llamada que obtiene el token también va con el
    host fijado:
    `env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN -u GH_TOKEN gh auth token --hostname github.com --user <cuenta>`.
    El test 23 comprueba que la línea `auth token` del log lleva `--hostname github.com` y no hereda
    `GH_HOST`.
28. **Test 22 (sin `jq`).** `timeout` se invoca con su ruta absoluta (`$(command -v timeout)`),
    resuelta antes de cambiar el `PATH`. El directorio de enlaces incluye también `env`.
29. **Tarea 3: cuenta también lo que no está commiteado.** El segundo comando pasa a ser
    `test "$(git diff --numstat "$(git merge-base HEAD main)" -- CLAUDE.md | cut -f1,2)" = "$(printf "1\t1")"`.
    Compara la base con el árbol de trabajo, así que también cuenta lo que aún no se commiteó.
30. **Agrupar por nombre: riesgo aceptado y documentado.** El agrupado por `name` (precisión 5)
    supone que los jobs de workflows distintos tienen nombres distintos. Es la convención de los CI
    del ecosistema y es lo que permite que un re-run en verde reemplace a su intento fallido. La
    sección de SKILL.md lo dice en una línea.
    - **Test 24:** `{id:1,name:"ci",failure}` y `{id:2,name:"ci",success}` sale 0, porque es un re-run.
31. **Test 19 con timeout.** Su comando literal agrega `--timeout 5`, y el `bats` interno va envuelto
    en `timeout 30`.
32. **Crítica 4, punto 6.** Lo acepto como menor y sin cambios. El timeout de la salida 4 (90 min por
    omisión) se ajusta con `--timeout` en cada plan. CLAUDE.md queda coherente con la Tarea 3.

## Verificación final

- `bash $S/verificar.sh ci-github final '~/bin/carga-segura ci-github-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh ci-github final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ci-github final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Cambiar `verificar.sh`, la compuerta de entrega o el formato de `verificacion.txt`.
- Empujar ramas o abrir PR desde el constructor. Lo sigue haciendo el coordinador.
- Migrar planes ya sellados.
- Leer los checks requeridos de la protección de ramas: se exigen todos los checks.
- Editar `proveedores.sh`, `criticos.sh`, `comprobar-entrega.sh` o el arnés de revisión.
- Subir `CARGA_MAX_TRABAJOS`.
- Docker: no permitido.

PLAN_LISTO
