# Plan: sin-xeon (hefesto-laravel-acceso): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-acceso`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
`/home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon`. Base de sellado `49e50291d8be2fb4910db3dafcecbfd112b9071b`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
Las dependencias del worktree las instaló el arquitecto (`composer install`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` están ignorados). El constructor no instala nada.

## Crítica del plan: Codex (`codex exec -s read-only`, 4-dic). Codex agotó la cuota a mitad de la lectura de este repo (límite hasta las 15:49) y no emitió veredicto; la misma crítica completa sobre el plan gemelo de `hefesto-laravel-panel-base` (mismo test y misma implementación) dio `CRITICA: OBJECIONES` y sus objeciones se aplican aquí. Salida literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`.

## Datos de cliente: no

## Diagnóstico (origin/develop `49e50291`)

Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):

- `.github/workflows/ci.yml:15-16`: **COMENTARIO**. explica el conmutador («Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca / corren en hardware propio.»), job `test`.
- `.github/workflows/ci.yml:17`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
- `.github/workflows/ci.yml:63-64`: **COMENTARIO**. el mismo comentario, job `test-mariadb`.
- `.github/workflows/ci.yml:65`: **CI**. job `test-mariadb` (Pest sobre MariaDB): el mismo conmutador.

Totales: **2 líneas de CI** (2 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.

- No hay workflows de despliegue: `.github/workflows/` solo tiene `ci.yml`. Líneas de despliegue: **0**.
- `ci.yml:120` (`docker run --rm --network host mariadb:11 …`, paso «La corrida usó MariaDB de verdad») corre en el runner hospedado, que trae Docker: no cambia.
- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original` del encadenado del hook; no es un runner) y planes viejos en `.superpowers/`. Fuera de alcance.
- Tests que leen `ci.yml` y siguen en verde con el cambio (ensayado): `tests/CiTest.php:13-32` (recorre los `steps` de todo job buscando `composer install`; «CI listo» no instala nada).
- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.

Workflows de CI en `pull_request` que «CI listo» NO cubre: ninguno: `ci.yml` es el único workflow del repo.

Por qué `ubuntu-24.04` y no `ubuntu-latest`: imagen fijada, como el scaffold; una imagen que cambia sola rompe el CI sin aviso.

## Patrones de diseño (Refactoring Guru)

- No amerita: es configuración de CI y un test de política.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout` de rama,
  `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier variable `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks (`--no-verify`),
  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo, ningún otro workflow.
- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
- Mensajes de commit en español, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»

Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
```php
<?php

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
 * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
 * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
 * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
 * terminó en success o skipped.
 */
const CI_SIN_XEON_WORKFLOWS = ['ci.yml'];

// Los jobs de ci.yml: los de siempre más el agregador. Un job nuevo (o uno de despliegue) obliga a tocar esta lista.
const CI_SIN_XEON_JOBS = ['ci-listo', 'test', 'test-mariadb'];

// El paso canónico de «CI listo» (directiva del 4-dic), tal como queda en el `run` del YAML.
const CI_SIN_XEON_PASO = <<<'SH'
for r in $RESULTADOS; do
  case "$r" in
    success|skipped) ;;
    *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
  esac
done

SH;

it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    $raiz = dirname(__DIR__).'/.github/workflows/';
    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    sort($archivos);

    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
});

it('ci.yml tiene exactamente sus jobs de siempre más «CI listo»', function () {
    $jobs = array_keys((array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []));
    sort($jobs);

    expect($jobs)->toBe(CI_SIN_XEON_JOBS);
});

it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);

    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    }

    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);

    expect($jobs)->not->toBeEmpty();

    foreach ($jobs as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    $jobs = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
    $listo = $jobs['ci-listo'] ?? null;

    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');

    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($resto);
    sort($needs);

    expect($resto)->not->toBeEmpty()
        ->and($needs)->toBe($resto)
        ->and($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"])
        ->and($listo['steps'][0]['run'] ?? null)->toBe(CI_SIN_XEON_PASO);
});

it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
    $script = (string) ($listo['steps'][0]['run'] ?? '');

    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');

    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
    $proceso->run();

    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
})->with([
    'todos en success' => ['success success', 0],
    'success y skipped' => ['success skipped', 0],
    'todos en skipped' => ['skipped skipped', 0],
    'uno en failure' => ['success failure', 1],
    'uno en cancelled' => ['cancelled success', 1],
]);
```

Qué prueba: (1) la lista de workflows del repo es exactamente la de CI, así que un workflow de despliegue nuevo obliga a
clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
todo job corre en `ubuntu-24.04`; (3) `ci.yml` tiene exactamente sus jobs de siempre más `ci-listo` (un job nuevo, también uno de
despliegue, obliga a tocar la lista); «CI listo» existe con `if: always()`, su `needs` es exactamente el resto de los jobs y
su `run` es literalmente el paso canónico; (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
pasa con success/skipped y falla con failure/cancelled. `symfony/process` llega por Laravel/Testbench (ya en `vendor/`).

Rojo (antes de tocar `ci.yml`; fallan exactamente 8 por aserción: el runner en `ci.yml`, el conjunto de jobs sin `ci-listo`, «CI listo»
ausente y los 5 casos del paso; pasa 1):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +8 failed, 1 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`

Implementación (solo `.github/workflows/ci.yml`):

- `.github/workflows/ci.yml:15-17` (job `test`): las tres líneas de antes
  ```yaml
      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
      # corren en hardware propio.
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  quedan en una sola:
  ```yaml
      runs-on: ubuntu-24.04
  ```
- `.github/workflows/ci.yml:63-65` (job `test-mariadb`): las tres líneas de antes
  ```yaml
      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
      # corren en hardware propio.
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  quedan en una sola:
  ```yaml
      runs-on: ubuntu-24.04
  ```
- Al final del archivo, después de `ci.yml:131` (el `fi` final del paso «La corrida usó MariaDB de verdad»), una línea en blanco y este job (dentro de `jobs:`, con dos espacios de
  indentación como los demás), literal:
  ```yaml
    ci-listo:
      name: CI listo
      if: always()
      needs: [test, test-mariadb]
      runs-on: ubuntu-24.04
      timeout-minutes: 5
      permissions: {}
      steps:
        - name: Todos los jobs de CI terminaron en success o skipped
          env:
            RESULTADOS: ${{ join(needs.*.result, ' ') }}
          run: |
            for r in $RESULTADOS; do
              case "$r" in
                success|skipped) ;;
                *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
              esac
            done
  ```
- Nada más cambia: ni el resto de los jobs, ni `on`, ni `permissions`, ni otros workflows. El Verde lo comprueba con el
  sha256 del `ci.yml` resultante (`0fc85c50c8b01c71045dff2e30c1edaa26435642b83b71d2cd1f98e39ce1de5a`, calculado por el arquitecto aplicando exactamente esta implementación a la base).

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/CiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && test "$(sha256sum < .github/workflows/ci.yml | cut -d" " -f1)" = "0fc85c50c8b01c71045dff2e30c1edaa26435642b83b71d2cd1f98e39ce1de5a" && actionlint && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`

Commit (una sola invocación de shell, literal):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (un commit, dos archivos exactos, árbol limpio):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor; ninguna necesita Docker)

Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint` — `actionlint` (con shellcheck) sale 0 en la base y con el cambio (ensayado).
3. `~/bin/carga-segura sin-xeon-acceso-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never && ~/bin/carga-segura sin-xeon-acceso-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest completo sobre SQLite (155 en la base, 163 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. `composer test:mariadb` usa Docker: queda para GitHub (job `test-mariadb`).
4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
5. `gitleaks git --redact --log-opts="49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD" .`
6. `git merge-base --is-ancestor 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD && test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test -z "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD -- .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso'`

`export` porque `verificar.sh` corre el comando con `bash -c`: sin exportar, el `$S` interno queda vacío (objeción 5 de la crítica). Es la única desviación de la forma literal del brief.

Y que el check requerido por el ruleset existe con ese nombre y en verde (nombre de job `CI listo`; el ruleset lo ajusta Brain):
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr checks ci/sin-xeon -R Hefesto-spa/hefesto-laravel-acceso --json name,bucket --jq ".[] | select(.name == \"CI listo\") | .bucket" | grep -qx pass'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue; si apareciera uno, no se toca en este plan.
- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
- Cualquier otro cambio en `ci.yml` (acciones, pasos, permisos, triggers), incluido fijar por SHA `actions/checkout@v4` y `shivammathur/setup-php@v2` (riesgo de cadena de suministro previo, va en un plan propio).

## Respuesta a la crítica de Codex

Codex se quedó sin cuota en este repo antes de veredicto; se aplican las 8 objeciones del plan gemelo (panel-base), que valen igual aquí.

1. «El test ejecuta el `run` del YAML, controlado por el PR»: **falsa como riesgo nuevo**. Un PR ya controla todo el código de
   pruebas y el propio workflow que corre en su job; ejecutar su `run` no le da nada que no tenga (el job de Pest no recibe
   secretos: el token de Composer solo va en el `env` del paso `composer install`). Igual se **incorpora** una aserción que endurece el test: el `run` tiene que ser literalmente el paso
   canónico (`CI_SIN_XEON_PASO`), así que un paso distinto cae antes de ejecutarse.
2. «La aceptación permite vaciar el CI real o cambiar `on`/`permissions`»: **válida, incorporada**. El Verde exige el sha256 exacto
   del `ci.yml` resultante (base + esta implementación, calculado por el arquitecto): cualquier otro cambio en el archivo lo
   rompe.
3. «Un job de despliegue dentro de `ci.yml` pasaría»: **válida, incorporada**. Prueba nueva: el conjunto de jobs de `ci.yml` es
   exactamente `CI_SIN_XEON_JOBS`.
4. «No se verifica que «CI listo» sea el check requerido»: **parcial**. El ruleset lo ajusta Brain (fuera de alcance); se
   **agrega** una verificación remota que exige un check llamado exactamente `CI listo` en `pass` en el PR.
5. «`$S` no exportada dentro de `verificar.sh`»: **válida** (`verificar.sh:175` corre `bash -c` y `S` no se exporta). Los
   comandos remotos llevan `export S=…;`.
6. «`composer.lock` sin versionar y dependencias transitivas»: **fuera de alcance**. Es la política del paquete (`.gitignore`);
   `symfony/yaml` ya lo usan tests existentes (`tests/CiTest.php:3`) y `symfony/process` llega por `laravel/framework`.
7. «Acciones por tag mutable»: **válida, fuera de alcance**: `ci.yml:22,25,83,86` usan `actions/checkout@v4` y `shivammathur/setup-php@v2`. Riesgo previo, va en un plan propio; queda en «Fuera de alcance».
8. «El commit no lleva `S=…;`»: **válida, incorporada**: el comando de commit va prefijado.

Re-ensayo tras la respuesta: Rojo (8 fallan por aserción), Verde, commit, Alcance y finales 1, 2, 5 y 6 en un worktree
temporal desde la base; todos con el resultado esperado.

PLAN_LISTO
