# seg-ci-filtros: en un PR a develop, cada job pesado corre solo si cambió lo suyo

## Diagnóstico
Medición de base, CI de PR verde (run 47231733880, PR de `fix/emulador-runner-grande`): 31 min de punta a punta.
- Playwright E2E: 1/2 = 27,0 min y 2/2 = 26,4 min.
- Pint + Pest: 1/4 a 4/4 entre 13,7 y 17,6 min.
- E2E del APK en emulador: 13,5 min. Espera a `tests` (`.github/workflows/ci.yml:1154`).
- Vision 0,8 min, Transcriptor 0,7 min.
- Hoy todos corren en cualquier PR que no sea solo docs (`paths-ignore`, `ci.yml:19-34`).

Ya existen filtros. No se tocan:
- El emulador ya filtra con `cambios-terreno` (`ci.yml:1103`).
- `avd.yml` ya filtra con `paths` + `schedule`.
- `ya-probado` (`ci.yml:83`) salta los pesados si el mismo árbol ya pasó verde.
  - Exige `success` en todos los `JOBS_PESADOS`, así que un PR con jobs saltados por filtro nunca deja el árbol «probado».
  - El push a develop/main vuelve a correr todo. Es lo que se busca.

No hay protección de rama ni checks requeridos (API: «Branch not protected» en develop y main). Igual hace falta un único
check que resuma el veredicto. La evidencia final del arquitecto no acepta «skipping» como verde.

Pest lee archivos de casi todo el repo:
- `docker/` en 16 tests, `android/` y `tools/` en 6.
- `vision/` y `transcriptor/` en 7 (`grep -rlE "vision/|transcriptor/" tests`).
- Ningún test de Pest lee `vision/{app,tests}` ni `transcriptor/{app,tests}` (verificado: solo los Dockerfiles,
  `VersionDePythonFijadaPorDigestTest.php:61-62`; `HilosDeServiciosPesadosTest.php:20` es un comentario). Por eso la
  lista de la regla 4 es cerrada y estática.
- Acoplamiento con el emulador: `e2e-android` solo acepta `tests` saltado si `probado == 'true'` (`ci.yml:1158`). Un PR
  con `pest=false` y `terreno=true` dejaría el emulador saltado y «CI listo» en rojo; hoy no ocurre porque la lista
  cerrada no toca rutas de `cambios-terreno` (`ci.yml:1142`). El caso de estructura «exentos vs. regex de `cambios-terreno`» lo blinda.
- Barrido de recorridos genéricos en `tests/` (`RecursiveDirectoryIterator|allFiles|Finder::create|ls-files|scandir|glob`):
  todos parten de `resources/`, `database/migrations`, `resources/js`, `tests/`, `app` o `vendor/` (Octane); ninguno alcanza
  `vision/` ni `transcriptor/` (arquitecto, 3-dic).

- Exentos de `e2e` (arquitecto, 4-dic): el job `e2e` corre `npm run build`, `app:build`, `app:build:espejo`, `typecheck` y
  Playwright (`ci.yml:736-809`); Vitest (`npm run test:js`, que sí lee `android/` y `tools/e2e-android/`) corre en el job
  de Pest (`ci.yml:513`), no en `e2e`. Barrido `grep -rnE "android/|tools/e2e-android|deploy/|\.githooks|tests/(Unit|Feature)/|\.github|vision/|transcriptor/" e2e resources/js resources/app-terreno vite*.config.* vitest.config.ts package.json`:
  solo aparecen archivos `*.vitest.ts` / `*.test.ts` (Vitest, job de Pest), `e2e/tsconfig.json:29` (`android/**` es
  `e2e/android/`, no la raíz) y comentarios que citan `tests/Feature/…`. Ninguna spec de Playwright ni config de build
  lee un prefijo exento. Deriva futura: la cubre el push a develop, que corre todo.
  Barrido del código que sirve Laravel en las E2E (`app config routes database bootstrap resources/views public`, mismo
  patrón + `base_path('(android|deploy|vision|transcriptor|tools)`): solo `app/Console/Commands/PruebaDeCargaReverb.php:167`
  (`tools/carga-reverb/`, no exento), el comentario `app/Support/Patente.php:8` y coincidencias dentro de JS minificado
  de Filament en `public/js/filament/` (cadenas de agente de usuario, no lecturas). Ningún prefijo exento se lee.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es un filtro de rutas en shell y un job que agrega resultados.

## Tarea 1: filtro por rutas y job «CI listo»
`tools/ci/cambios-por-ruta.sh` (bash, `set -uo pipefail`). Entrada por entorno: `EVENTO`, `BASE_REF` (rama base del PR),
`BASE_DEL_PR` (sha). Escribe en `${GITHUB_OUTPUT:-/dev/stdout}` exactamente cuatro líneas `pest=`, `e2e=`, `vision=`,
`transcriptor=` con `true|false`, calculadas en variables y escritas juntas al final con un único `printf`. El script
NUNCA imprime rutas del diff (las controla el autor del PR y una que empiece con `::` sería un comando de workflow); a lo
sumo la cantidad. Orden explícito (la primera regla que aplica decide):
0. Instala `trap '…; exit 0' EXIT` (como `ci.yml:121`): si no llegó a escribir la decisión, escribe las cuatro claves en
   `true`, emite `::warning` y sale 0. El script sale SIEMPRE con 0.
1. `EVENTO` vacío o sin definir, `EVENTO != pull_request`, `BASE_REF` vacío o sin definir, o `BASE_REF == main` → todo
   `true`, sin llamar a git y sin `::warning` (push a develop/main, release, dispatch, schedule).
2. `BASE_DEL_PR` no calza con `^[0-9a-f]{7,40}$` (vacío o sin definir incluido) → todo `true` con `::warning`, sin git.
3. `git -c core.quotePath=false diff --no-renames --name-only "$BASE_DEL_PR"...HEAD` (se descartan las líneas vacías)
   falla o queda vacío → todo `true` con `::warning` (fallo abierto, como `cambios-terreno`). `--no-renames`: un renombre
   `app/X.php → vision/app/x.py` lista el origen.
4. Algún archivo es `.github/workflows/ci.yml` o empieza con `tools/ci/` → todo `true`.
5. Si no: `vision=true` si alguno empieza con `vision/`; `transcriptor=true` si alguno empieza con `transcriptor/`;
   `pest=false` SOLO si TODOS empiezan con un prefijo de `EXENTOS_DE_PEST=(vision/app/ vision/tests/ transcriptor/app/ transcriptor/tests/)`,
   arreglo bash declarado UNA vez en una línea del script (lista cerrada; el test la lee de ahí y exige exactamente
   `['vision/app/', 'vision/tests/', 'transcriptor/app/', 'transcriptor/tests/']` en ese orden; `Dockerfile`,
   `requirements*.txt`, `pytest.ini` los leen tests de Pest, p. ej. `tests/Unit/VersionDePythonFijadaPorDigestTest.php:61-62`);
   `e2e=true` si alguno NO empieza con un prefijo de
   `EXENTOS_DE_E2E=(tests/Unit/ tests/Feature/ vision/ transcriptor/ android/ tools/e2e-android/ deploy/ .githooks/ .github/workflows/)`,
   también en una sola línea; el test lo lee y exige exactamente ese arreglo en ese orden. Sin grep dinámico sobre `tests/`.
   El script no contiene `set -e` ni `set -euo`.
`tools/ci/ci-listo.sh`: lee `NECESIDADES` (JSON de `toJSON(needs)`: objeto job → `{result, outputs}`) con `jq`.
Empieza con `command -v jq >/dev/null || { echo "::error::ci-listo necesita jq"; exit 1; }` (jq está en ubuntu-latest
y en la VM del Xeon, `~/Dev/scripts/ci-xeon/guest/provisionar.sh:57`). Los pares job→clave (`tests→pest`, `e2e→e2e`, `vision→vision`, `transcriptor→transcriptor`) se declaran UNA vez, en una
sola línea `PARES_DE_SALTO='{"tests":"pest","e2e":"e2e","vision":"vision","transcriptor":"transcriptor"}'`; el test la lee,
la decodifica y exige exactamente ese objeto. Claves con guion en jq: `.["ya-probado"]`, `.["cambios-terreno"]`, `.["e2e-android"]`. Las líneas por job van a stdout.
Si `e2e-android` está `skipped` con terreno=true y `tests` saltado por pest=false (los dos filtros vieron diffs
distintos), imprime `::error::e2e-android skipped (tests saltado por pest=false con terreno=true: relanzar la corrida)`.
Redacción: `ci-listo.sh` imprime solo el id del job, su `result` si es `success|failure|cancelled|skipped` (si no, la
palabra `desconocido`) y motivos de valores fijos (`pest=false`, `probado=true`, `terreno=false`, `android=true`); nunca
reimprime un valor de `outputs`. Caso: `tests` con `result: "::error::x"` → 1 y stdout+stderr no contienen `::error::x`.
Todo rechazo imprime `::error::<job> <result>` (también `::error::<job> skipped` en un salto no permitido). Lista blanca: sale 0 SOLO si cada job está en
`success` o en un `skipped` permitido; cualquier otro `result` (vacío, `null`, desconocido) → 1. Sale 1 con
`::error::<job> <result>` si `NECESIDADES` está vacío o no es JSON válido, si algún job está `failure` o
`cancelled`, o si falta la clave `cambios`, `ya-probado` o `cambios-terreno`. `skipped` se permite SOLO: `tests` si `cambios.outputs.pest == "false"` o
`ya-probado.outputs.probado == "true"`; ídem `e2e`/`e2e`, `vision`/`vision`, `transcriptor`/`transcriptor`;
`e2e-android` si `cambios-terreno.outputs.terreno == "false"` o `ya-probado.outputs.android == "true"`. Cualquier otro
`skipped` → 1 (un output ausente o vacío NO permite saltar). Si no, 0 e imprime exactamente una línea por job de `NECESIDADES` (nombre, resultado y, si se saltó, el motivo: p. ej.
`pest=false` o `probado=true`).

`.github/workflows/ci.yml`:
- Si un test existente choca con algo que este plan exige (`if: ${{ always() }}`, `needs`, `runs-on`, checkout), el
  constructor no elige: se detiene y lo deja en `bloqueo.md` con el test y la línea.
- Si cae otro test de documentación (no el conteo), el constructor se detiene y lo reporta en `bloqueo.md`.
- Si `DocumentacionAlDiaTest` cae por el conteo de pruebas del README (`DocumentacionAlDiaTest.php:291-310`), se
  actualiza ese número en `README.md`: único archivo extra permitido fuera de `ci.yml`, `tools/ci/`, el test nuevo y
  `JobsLivianosEnGitHubTest.php`.
- `cambios` y `ci-listo` son jobs livianos: se agregan a la lista cerrada `'ci.yml' => [...]` de
  `tests/Feature/JobsLivianosEnGitHubTest.php:31` (ampliar la lista, no relajar el candado; así les aplican la expresión
  exacta y la tabla de verdad de ese test). Es el único test existente que se modifica.
- Job `cambios` (`name: ¿Qué cambió en este PR?`): sin `needs`, SIN `permissions` ni `continue-on-error` (hereda `contents: read` de
  `ci.yml:39-40`; `tests/Feature/RunnersPropiosDelCiTest.php:141-148` lo exige), `timeout-minutes: 5`, mismo `runs-on`
  que `cambios-terreno`, `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (literal, `ci.yml:1110`) con `fetch-depth: 0`, paso `id: filtro` que corre
  `bash tools/ci/cambios-por-ruta.sh` con `EVENTO: ${{ github.event_name }}`, `BASE_REF: ${{ github.event.pull_request.base.ref }}`,
  `BASE_DEL_PR: ${{ github.event.pull_request.base.sha }}`; `outputs` con las cuatro claves.
- `tests`, `e2e`, `vision`, `transcriptor`: `needs: ya-probado` pasa a `needs: [ya-probado, cambios]` y su `if:` (hoy
  `${{ !cancelled() && needs.ya-probado.outputs.probado != 'true' }}`, `ci.yml:256`, 559, 899, 936) queda LITERAL
  `if: ${{ !cancelled() && needs.ya-probado.outputs.probado != 'true' && needs.cambios.outputs.<clave> != 'false' }}`
  con `<clave>` = `pest`, `e2e`, `vision`, `transcriptor` (vacío si `cambios` falla → el job corre). El test de
  estructura compara ese `if` por igualdad exacta.
- Job `ci-listo` (`name: CI listo`): `needs` = TODOS los demás jobs de `ci.yml`; `if: ${{ always() }}` (una corrida
  cancelada deja «CI listo» en rojo, no en `skipped`, que cuenta como éxito para un check requerido, `ci.yml:78-79`);
  sin `permissions` ni `continue-on-error`; `timeout-minutes: 5`; mismo `runs-on` que `cambios-terreno`;
  `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` y
  `bash tools/ci/ci-listo.sh` con `env: NECESIDADES: ${{ toJSON(needs) }}`.
- Comentarios: `ci.yml:72-73` («Todo lo demás (PR a develop, forks, workflow_dispatch) prueba completo») se actualiza
  para decir que en un PR a develop los pesados se saltan además según `cambios` (`tools/ci/cambios-por-ruta.sh`);
  `cambios` y `ci-listo` llevan comentario de cabecera al estilo de `cambios-terreno` (`ci.yml:1098-1102`): qué decide
  cada uno y que «CI listo» es el check que resume `ci.yml`.
- Los demás tests existentes que parsean `ci.yml` mandan: si uno cae, se ajusta el YAML, nunca el test.

Test de aceptación `tests/Unit/FiltrosPorRutaDelCiTest.php` (Pest, solo lee archivos, como
`tests/Unit/VersionDePythonFijadaPorDigestTest.php`). En `tests/Unit` no arranca la app: usar SOLO `dirname(__DIR__, 2)`
(nunca `base_path()`), y `Symfony\Component\Yaml\Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml')`.
Helpers como closures o con prefijo único `filtrosPorRutaCi…` (los helpers de todos los archivos comparten el espacio global, como `jobsLivianosDelCi()` en
`JobsLivianosEnGitHubTest.php:28`; `tests/Pest.php:46-48` aplica `TestCase` solo a `Feature`).
Los casos de `cambios-por-ruta.sh` llevan `->skip(fn () => (new ExecutableFinder)->find('bash') === null, '…')` y los de
`ci-listo.sh` además saltan si falta `jq`
(patrón de `ReleaseSinRepetirLaSuiteTest.php:327-331`); los de estructura nunca se saltan. En cada caso `BASE_REF` y
`BASE_DEL_PR` van explícitos, o `false` cuando el caso pide que falten; caso r: `'EVENTO' => false` en el entorno del
Process (patrón de `ReleaseSinRepetirLaSuiteTest.php:369-371`).
- Corre `tools/ci/cambios-por-ruta.sh` con `Symfony\Component\Process\Process`, cwd = raíz del repo,
  `PATH=<tmp>:`.getenv('PATH'), `'DIR' => $tmp`, invocado siempre como `new Process(['bash', 'tools/ci/cambios-por-ruta.sh'], …)`
  (igual `ci-listo.sh`), `GITHUB_OUTPUT` a un archivo temporal. `<tmp>/git` es ejecutable (`#!/usr/bin/env bash`) y su
  cuerpo es literal: `printf '%s ' "$@" >> "$DIR/args"; printf '\n' >> "$DIR/args"; [ "${FAKE_FALLA:-0}" = 1 ] && exit 1;
  [ -n "${FAKE_CAMBIOS:-}" ] && printf '%s\n' "$FAKE_CAMBIOS"; exit 0` (`$DIR` = `<tmp>`).
  Control: en los casos de PR que llegan a git, `<tmp>/args` tiene exactamente una línea no vacía y, recortada, es
  `toBe('-c core.quotePath=false diff --no-renames --name-only 0123abcd...HEAD')` (una sola llamada a git). En los casos a, b, r, r2, r3, r4 y r5 exige que `<tmp>/args` no exista o esté vacío (las reglas 1 y 2 no consultan git). En los
  demás casos de PR aplica el control de una sola línea exacta de arriba.
- En TODOS los casos de `cambios-por-ruta.sh`, `expect($proceso->getExitCode())->toBe(0)`.
- Cada caso crea su propio directorio `sys_get_temp_dir().'/filtros-ci-'.bin2hex(random_bytes(6))` (git falso, `args`,
  `GITHUB_OUTPUT`) y lo borra al terminar; `FAKE_FALLA` y `FAKE_CAMBIOS` van explícitos en todos (`false` si no se usan).
- En los casos c, d, r2, r4 y r5 la salida contiene `::warning`; en todos los demás NO contiene `::warning`. En TODOS los casos de PR, stdout+stderr no contienen ninguna
  ruta de `FAKE_CAMBIOS`, y el archivo `GITHUB_OUTPUT` tiene exactamente 4 líneas `^(pest|e2e|vision|transcriptor)=(true|false)$`.
- Casos fijos (`with`), PR a develop salvo indicación — pest/e2e/vision/transcriptor:
  a `push` → t/t/t/t · b PR a `main` + `vision/app/caras.py` → t/t/t/t · c git falla → t/t/t/t · d diff vacío → t/t/t/t ·
  e `.github/workflows/ci.yml` → t/t/t/t · f `tools/ci/ci-listo.sh` → t/t/t/t · g `vision/app/caras.py` → f/f/t/f ·
  h `vision/Dockerfile` → t/f/t/f · i `transcriptor/app/audio.py` → f/f/f/t · j `tests/Feature/CualquieraTest.php` → t/f/f/f ·
  k `app/Models/Turno.php` → t/t/f/f · l `.github/workflows/apk.yml` → t/f/f/f ·
  m `resources/views/sitio/portada.blade.php` + `vision/app/caras.py` → t/t/t/f · n `ruta/nueva/desconocida.txt` → t/t/f/f ·
  o `app/Viejo.php` + `vision/app/nuevo.py` (renombre) → t/t/t/f · p `vision/tests/test_caras.py` + `transcriptor/app/audio.py` → f/f/t/t ·
  q `vision/app/x.py` + `android/app/build.gradle` → t/f/t/f · r `EVENTO` sin definir → t/t/t/t · r2 PR a develop con `BASE_DEL_PR` vacío y diff vacío → t/t/t/t ·
  r3 PR con `BASE_REF` sin definir + `vision/app/caras.py` → t/t/t/t · r4 `BASE_DEL_PR='--output=/tmp/x'` → t/t/t/t · r5 PR a develop con `'BASE_DEL_PR' => false` → t/t/t/t ·
  (el sha de prueba de los demás casos es `0123abcd`) ·
  g2 `FAKE_CAMBIOS` = `"\nvision/app/caras.py\n\nvision/tests/test_x.py"` (vacías al principio y en medio) → f/f/t/f ·
  t `deploy/vision-remoto/Caddyfile` → t/f/f/f · u `.githooks/pre-commit` → t/f/f/f · v `tools/e2e-android/avd.conf` → t/f/f/f ·
  w `tests/Unit/X.php` → t/f/f/f · x `vision/application.py` → t/f/t/f · y `visionaria/x.py` → t/t/f/f ·
  z `transcriptor/tests_extra/a.py` → t/f/f/t · za `transcriptor/tests/test_audio.py` → f/f/f/t ·
  s `vision/app/caras.py` + una línea `::error::inyectada` → t/t/t/f y la salida del proceso (stdout y stderr) no contiene `::error::inyectada`.
- `ci-listo.sh`: el JSON base se arma desde el YAML, `array_diff(array_keys(Yaml::parseFile(...)['jobs']), ['ci-listo'])`,
  cada job `{result, outputs}` (forma de `toJSON(needs)` documentada por GitHub) con `outputs` vacíos salvo `cambios`,
  `ya-probado` y `cambios-terreno`: caso base todo `success` con `cambios.outputs = {pest:"true", e2e:"true",
  vision:"true", transcriptor:"true"}`, `ya-probado.outputs = {probado:"false", android:"false"}`,
  `cambios-terreno.outputs = {terreno:"true"}`; cada caso modifica ese base («falta la clave X» la quita del primer
  nivel). El conteo de líneas se hace solo sobre stdout (`$proceso->getOutput()`). El caso «`redis-reinicio` skipped → 1» exige
  `::error::redis-reinicio skipped` en la salida.
  todo success → 0 · un `failure` → 1 · un `cancelled` → 1 · `cambios` failure → 1 · falta la clave `cambios` → 1 ·
  `tests` skipped con pest=false → 0 · `tests` skipped con pest=true y probado=false → 1 · `tests` skipped con probado=true → 0 ·
  `tests` skipped con `cambios.outputs` vacío y probado=false → 1 · `e2e`, `vision`, `transcriptor` skipped con su clave false → 0 ·
  `e2e-android` skipped con terreno=false → 0 · `e2e-android` skipped con terreno=true y android=false → 1 ·
  `e2e-android` skipped con android=true → 0 · `e2e-android` skipped con `cambios-terreno.outputs` vacío y android=false → 1 · `e2e-android` skipped con terreno=true y `tests`
  skipped por pest=false → 1 y el mensaje contiene `relanzar` · `redis-reinicio` skipped → 1 · falta `ya-probado` → 1 ·
  falta `cambios-terreno` → 1 · `NECESIDADES` vacío → 1 · `NECESIDADES` no JSON → 1 ·
  `cambios` success con `outputs.pest` vacío, `tests` skipped y probado=false → 1 · `cambios` success sin la clave `pest`,
  `tests` skipped y probado=false → 1. En «todo success → 0» la salida, partida por líneas, tiene exactamente `count($jobs)` líneas y cada id
  aparece una sola vez como primer campo (`preg_split('/\s+/', $linea)[0]`; `e2e` es subcadena de `e2e-android`);
  `tests` con `result` vacío → 1. Para cada par job→clave (`tests→pest`, `e2e→e2e`, `vision→vision`,
  `transcriptor→transcriptor`), con el job `skipped` y probado=false: solo su clave en false y las otras tres en true → 0;
  su clave en true y las otras tres en false → 1; en «`tests` skipped con pest=false → 0» la línea de `tests` contiene `pest=false`.
- Estructura del script: calza con `/trap '[^']*exit 0' EXIT/` y el cuerpo del trap contiene `pest=true`, `e2e=true`,
  `vision=true`, `transcriptor=true` y `::warning`.
- Estructura (YAML parseado): `cambios` sin `needs`; `tests`, `e2e`, `vision`, `transcriptor` con `needs` lista que
  contiene `ya-probado` y `cambios`, y su `if` es exactamente la línea literal de arriba; `ci-listo.needs` ordenado == `array_keys(jobs)` sin `ci-listo` ordenado;
  `ci-listo.if` == `${{ always() }}`; `jobs.cambios.outputs.<clave>` == `${{ steps.filtro.outputs.<clave> }}` para las
  cuatro; el paso `id: filtro` tiene `env.EVENTO` == `${{ github.event_name }}`, `env.BASE_REF` ==
  `${{ github.event.pull_request.base.ref }}`, `env.BASE_DEL_PR` == `${{ github.event.pull_request.base.sha }}` y su `run`
  contiene `tools/ci/cambios-por-ruta.sh`; el checkout de `cambios` lleva `fetch-depth: 0`; `ci-listo` tiene
  `env.NECESIDADES` == `${{ toJSON(needs) }}` y su `run` contiene `tools/ci/ci-listo.sh`; ni `cambios` ni `ci-listo`
  tienen `permissions` ni `continue-on-error`; `jobs.cambios.timeout-minutes === 5`, `jobs.ci-listo.timeout-minutes === 5`,
  y el primer paso de ambos tiene `uses === 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1'` (el parser
  descarta el comentario `# v7.0.1`); el test lee `EXENTOS_DE_PEST` del script y la regex del paso `id: filtro`
  de `cambios-terreno` con `preg_match("/grep -Eq '([^']+)'/", $run, $m)` (exigir que dé 1), compila `'#'.$m[1].'#'`
  (la regex tiene `/`), y para cada prefijo exento `<prefijo>x.py` exige `preg_match(...) === 0` (si calzara, un PR con `pest=false` y `terreno=true` dejaría el emulador saltado).
  Candado de deriva de Pest (helper `filtrosPorRutaCiDeriva(array $archivos): array` que devuelve hallazgos): recorre
  `tests/**/*.php`, `tests/js/**`, `resources/**/*.{test,vitest}.{ts,tsx,js}`, `e2e/**/*.vitest.ts`, `app/`, `config/`,
  `routes/`, `database/`, `bootstrap/` (`**/*.php`) y `tools/**` salvo `tools/ci/` (sin el propio test). Falla si una
  línea que NO es comentario (no empieza, tras espacios, con `*`, `//`, `/*` ni `#`) contiene `vision/app`,
  `vision/tests`, `transcriptor/app` o `transcriptor/tests`; o calza con la ruta armada
  `/['"](vision|transcriptor)['"]\s*\.\s*['"]\/?(app|tests)/`; o combina `/['"\/](vision|transcriptor)['"\/]?\s*\)?/`
  con `glob(`, `scandir(`, `RecursiveDirectoryIterator`, `Finder`, `readdir` o `allFiles` en la misma línea. Mensaje:
  «saca ese prefijo de EXENTOS_DE_PEST». Casos de control con archivos temporales: `$x = base_path('vision').'/app';` y
  `glob(base_path('vision').'/*')` son detectados. (Medido 4-dic sobre develop: los cuatro prefijos solo aparecen en
  comentarios — `PatenteTest.php:8`, `HilosDeServiciosPesadosTest.php:20`, `app/Support/Patente.php:8`,
  `tools/demo/verificar-calidad.sh:436`; la combinación con `glob(`/`scandir(`/`RecursiveDirectoryIterator`/`Finder`/
  `readdir`/`allFiles` no aparece en ninguna línea.) Regla adicional, solo sobre `tests/**` y los archivos de Vitest:
  una línea que no sea comentario con `ls-files` sin pathspec (seguido de `'`, `"`, `]` o fin de línea), o con
  `RecursiveDirectoryIterator(`, `FilesystemIterator(`, `DirectoryIterator(`, `File::allFiles(`, `File::files(` o `->in(`
  cuyo argumento sea `base_path()`, `base_path('')` o `dirname(__DIR__, N)` sin subcarpeta → hallazgo. Casos de control:
  `$p = new Process(['git', 'ls-files']);`, `new RecursiveDirectoryIterator(base_path())`,
  `Finder::create()->in(base_path())` y `File::allFiles(dirname(__DIR__, 2))` son detectados;
  `new RecursiveDirectoryIterator(base_path('resources'))` NO. (Medido 4-dic:
  en `tests/` solo aparece en comentarios — `BootstrapCacheNoVersionadoTest.php:15`, `CandadoDeKeystoresIgnoradosTest.php:16`;
  `tools/auditar.sh:124` usa `git ls-files` pero filtra `storage/framework` y no es un test: fuera de esta regla.) Si el candado cae sobre código existente, el constructor se detiene
  y lo deja en `bloqueo.md`.

Comando de verificación de la Tarea 1 (primero `--rojo`):
`bash -c 'set -e; { command -v shellcheck >/dev/null && command -v jq >/dev/null && test -f ~/.local/share/arquitecto-carriles/lint-workflows.sh; } || { echo "falta herramienta"; exit 3; }; shellcheck tools/ci/cambios-por-ruta.sh tools/ci/ci-listo.sh; T=$( { grep -rlE "\.github/workflows|workflows/" tests --include=*.php | grep -v CallejeroEnElDespliegueTest; echo tests/Unit/FiltrosPorRutaDelCiTest.php; echo tests/Feature/DocumentacionAlDiaTest.php; } | sort -u ); ./vendor/bin/pest $T --fail-on-skipped --fail-on-incomplete; node --test tests/js/*.test.js; ./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php; bash ~/.local/share/arquitecto-carriles/lint-workflows.sh'`
(Salida 3 = falta una herramienta: va a `bloqueo.md`, no a una corrección del código. `vendor/` y `.env` ya están en el worktree, copiados por el arquitecto de un worktree con el mismo `composer.lock`; son
tests que solo leen archivos, segundos de CPU. Medido por el arquitecto sobre develop sin el test nuevo (4-dic):
35 archivos de `$T` → 1 solo cae en local, `CallejeroEnElDespliegueTest` (QueryException: necesita base; queda «solo
CI»); los demás pasan sin saltos. `node --test tests/js/*.test.js`: 55 pass, 0 skipped, sin `node_modules`.
PHPStan analiza `paths: [app]` (`phpstan.neon:6`) y este plan no toca `app/`: corre en el CI del PR. )

## Verificación final
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- El arquitecto empuja, abre el PR a develop y registra `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/seguridad-graneros`
  (esa cuenta ve la organización: verificado en esta sesión)
  (ese PR toca `ci.yml`: por la regla 3 corre todo, y «CI listo» debe salir `pass`).
- Prueba del salto en un PR real: el filtro solo se activa con la base en develop y el PR de entrega toca `ci.yml`, así que
  la primera demostración posible es después de fusionar este PR en develop (y ese merge espera, por orden del
  coordinador, a que el release #407 llegue a main, para no reiniciar su CI): un PR borrador a develop que solo
  toque `vision/app/caras.py` (comentario) debe dar el o los checks cuyo nombre empieza con `Pint + Pest` y con
  `Playwright E2E` (sin expandir o uno por fragmento; se registra la salida tal cual), `Transcriptor` y
  `E2E del APK en emulador Android` en `skipping`; `Vision (ruff, pytest)`, `Escenarios de terreno (app real contra API real)`, `Redis sobrevive al
  reinicio`, `Trivy (vulnerabilidades)`, `¿Qué cambió en este PR?`, `¿Este árbol ya pasó el CI?`, `¿Cambió lo que instala el teléfono?` y
  `CI listo` en `pass`.
  Esa corrida no deja el árbol «probado» para la release (`ci.yml:205-206`) y el push a develop lo vuelve a correr completo;
  se registra y se cierra. Queda como PENDIENTE en el informe de cierre, con el comando exacto:
  `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> -R Graneros-Municipalidad/seguridad-graneros`.

## Portabilidad (pedido de César vía coordinador, 4-dic)
Se portará a hefesto-scaffold como workflow reutilizable. Por eso los scripts no nombran rutas fuera de sus listas:
`EXENTOS_DE_PEST`, los exentos de `e2e` y los pares job→clave de `ci-listo.sh` quedan cada uno en UN arreglo al inicio
del script. Convertirlos en `inputs` de un `workflow_call` es de un plan posterior.

## Fuera de alcance
- Sin Docker, sin `composer install` ni `npm ci`, sin la suite completa ni Playwright locales (solo los tests del comando de verificación). No se usa `~/bin/carga-segura`, ni se sube `CARGA_MAX_*`.
- `verificacion.txt` solo se anexa.
- «CI listo» resume solo `ci.yml`: una protección de rama debe exigir también el check de `secretos.yml` (gitleaks).
- Costo aceptado: con `always()` y `cancel-in-progress`, una corrida cancelada igual levanta `ci-listo` (un runner liviano unos segundos).
- Ya existía: `cambios-terreno` y `redis-reinicio` llaman a `git diff` sin `core.quotePath=false`; se corrige en otro plan.
- Riesgo aceptado: con `pest=false` no corren `composer audit` ni `npm audit` (`ci.yml:390-392`, `483-487`), y
  `pip-audit` (dentro de `vision`/`transcriptor`) no corre en un PR que no toca esas carpetas. Se acepta porque el push a
  develop y el release corren todo siempre; un aviso nuevo aparece ahí. Sacar las auditorías a un job propio queda para
  otro plan.
- Antes de hacer requerido «CI listo» en una protección de rama, resolver los PR que solo tocan docs: hoy el
  `paths-ignore` del workflow (`ci.yml:19-34`) no lo dispara y quedaría «Expected — Waiting». No es de este plan.
- No tocar la lógica de `ya-probado`, `cambios-terreno`, `avd.yml`, `imagen.yml`, `.githooks` ni la rama de release. No quitar ni relajar ninguna aserción existente.
- Constructor: Codex, por orden del coordinador para zona sensible (CI de despliegue; César 3-dic: «sensible → Codex,
  nunca MiniMax»), que reemplaza al paso 3 del flujo general. Codex `-s workspace-write` no puede escribir la metadata git de un worktree (lección registrada del
  13/14-nov): deja en `commits.md` las rutas y el mensaje (español, sin atribución a IA) y el arquitecto hace el commit
  local con `git commit --only -- <rutas>`. Sin push ni PR del constructor.
- El repo es `Graneros-Municipalidad/seguridad-graneros` (transferido el 2-dic; `muni-graneros/...` en tests viejos es el
  nombre anterior que GitHub redirige). No se cambia.

PLAN_LISTO
