# Plan: sin-xeon (hefesto-laravel-candados): el CI corre en GitHub hospedado y agrega el check «CI listo»

- Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/hefesto-laravel-candados`.
- Rama `ci/sin-xeon`, worktree `/home/cesar/ai-worktrees/hefesto-laravel-candados-sin-xeon`.
- Base de sellado `b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf` (`origin/develop`, 4-dic). El PR va a `develop`.
- Orden: directiva de Brain (4-dic). El Xeon se va: todo job de CI pasa a GitHub hospedado, y el workflow de CI
  agrega «CI listo», el único check que el ruleset de la organización va a exigir.
- `vendor/` está copiado del checkout principal (ignorado por git): las pruebas corren sin `composer install`.

## Crítica del plan: sin crítica (Codex sin cuota)

`codex exec -s read-only` salió con rc=1 el 4-dic: «You've hit your usage limit… try again at 3:49 PM». La salida
literal está en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`. Por orden del coordinador no se usa otro
crítico (gemini, agy y otro Claude están prohibidos), y el plan se sella con `ARQ_CRITICA_PLAN=0`. El ensayo completo
(Rojo, Verde, commits, Alcance y la verificación final local) se corrió en un worktree desechable sobre la base y salió
como se espera en cada paso.

## Datos de cliente: no

## Diagnóstico (base b58239d1)

Inventario de `.github/workflows/*` (el repo tiene un solo workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `.github/workflows/ci.yml:31-35` | comentario que explica el conmutador `RUNNER_CI=xeon` | COMENTARIO |
| `.github/workflows/ci.yml:36` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (…) && fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-24.04' }}` (job `pruebas`) | CI |

- Líneas de CI: **1**. Líneas de despliegue: **0** (no hay `desplegar.yml`, `migrar.yml` ni runners `isla-*`).
- Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).
- `ci.yml` tiene un solo job, `pruebas` (matriz PHP 8.4 y 8.5). `needs.pruebas.result` resume la matriz entera.
- Fuera de los workflows, lo que **exige** el Xeon:
  - `tests/Unit/PoliticaDeWorkflowsTest.php:5-13` (docblock «César pidió todo el CI en el Xeon»);
  - `:15-55` prohíbe un `runs-on: ubuntu-24.04` fijo, que ahora es justo lo que se quiere;
  - `:57-61` exige el conmutador literal de `ci.yml:36`.

  Las dos pruebas caen en cuanto `ci.yml` cambia, así que se reescriben en la Tarea 2.
- Solo **mencionan** «self-hosted» con otro sentido (fuentes servidas por la propia app), y no se tocan:
  `src/Candados/SinCdnDeFuentesNiIconos.php:27,122`, `tests/Candados/SinCdnDeFuentesNiIconosTest.php:18` y
  `tests/Fixtures/Cumple/resources/css/panel-fuente.css`. No hay `tools/`, `.github/actionlint.yaml` ni objetivos
  del `Makefile` que nombren el Xeon. `.githooks/pre-push` solo bloquea tags y no toca el CI.
- `tests/Unit` no levanta Laravel (`tests/Pest.php:19-20`). `symfony/yaml` llega por `orchestra/testbench`
  (require-dev), así que está en el CI y en `vendor/`.
- `actionlint` (con shellcheck) sale 0 en la base: la verificación usa `actionlint` completo.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es configuración de CI y dos archivos de prueba.

## Restricciones del constructor

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido:
  - Docker, red (`git fetch`/`pull`), push, PR, tags y merge;
  - `git stash`, `reset`, `rebase`, `checkout` de rama y `commit --amend`;
  - `pkill`, `CARGA_MAX_*`, `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o cualquier otra forma de saltar
    hooks, y `core.hooksPath`;
  - `composer install`/`update`, `npm install`/`ci` y `carga-segura`;
  - editar la skill o leer archivos de entorno.
- Solo se tocan estos archivos:
  - `.github/workflows/ci.yml`;
  - `tests/Unit/CiHospedadoSinXeonTest.php` (nuevo, Tarea 1);
  - `tests/Unit/PoliticaDeWorkflowsTest.php` (Tarea 2).
- Mensajes de commit en español, con el porqué y sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).

## Tarea 1: el CI corre en ubuntu-24.04 hospedado y agrega «CI listo»

Archivos: `tests/Unit/CiHospedadoSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/Unit/CiHospedadoSinXeonTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se apagó (4-dic): todo el CI corre en GitHub hospedado, en
 * ubuntu-24.04 fijo. Este repo no tiene workflows de despliegue, así que
 * ningún workflow puede pedir un runner propio. «CI listo» es el único check
 * que exige el ruleset de la organización: espera a todos los demás jobs de
 * ci.yml y falla si alguno no terminó en success ni skipped.
 */

/** @return array<string, mixed> */
function ciSinXeonJobs(): array
{
    $workflow = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml');
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow['jobs'];
}

it('ningún workflow nombra RUNNER_CI, xeon-ci ni self-hosted', function (): void {
    $archivos = array_merge(
        glob(dirname(__DIR__, 2).'/.github/workflows/*.yml') ?: [],
        glob(dirname(__DIR__, 2).'/.github/workflows/*.yaml') ?: [],
    );
    expect($archivos)->not->toBeEmpty();

    foreach ($archivos as $archivo) {
        $texto = (string) file_get_contents($archivo);
        foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
            expect(str_contains($texto, $prohibido))->toBeFalse(basename($archivo)." nombra {$prohibido}");
        }
    }
});

it('todo job de ci.yml corre en ubuntu-24.04 hospedado', function (): void {
    foreach (ciSinXeonJobs() as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "job {$nombre}");
    }
});

it('CI listo espera exactamente a todos los demás jobs de ci.yml, siempre', function (): void {
    $jobs = ciSinXeonJobs();
    expect($jobs)->toHaveKey('ci-listo');

    $listo = $jobs['ci-listo'];
    $demas = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($demas);
    sort($needs);

    expect($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($needs)->toBe($demas)
        ->and($demas)->not->toBeEmpty()
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['timeout-minutes'] ?? null)->toBe(5);
});

it('el paso de CI listo pasa o falla según los resultados de needs', function (string $resultados, int $esperado): void {
    $jobs = ciSinXeonJobs();
    expect($jobs)->toHaveKey('ci-listo');

    $pasos = $jobs['ci-listo']['steps'] ?? [];
    expect($pasos)->toHaveCount(1);
    expect($pasos[0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);

    $proceso = proc_open(
        ['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', (string) $pasos[0]['run']],
        [1 => ['pipe', 'w'], 2 => ['pipe', 'w']],
        $tuberias,
        null,
        ['RESULTADOS' => $resultados, 'PATH' => (string) getenv('PATH')],
    );
    expect($proceso)->not->toBeFalse();
    stream_get_contents($tuberias[1]);
    stream_get_contents($tuberias[2]);
    fclose($tuberias[1]);
    fclose($tuberias[2]);

    expect(proc_close($proceso))->toBe($esperado, "RESULTADOS={$resultados}");
})->with([
    'todo success' => ['success success', 0],
    'success y skipped' => ['success skipped', 0],
    'uno falló' => ['success failure', 1],
    'uno cancelado' => ['cancelled success', 1],
    'todo skipped' => ['skipped skipped', 0],
]);
```

Rojo (antes de tocar `ci.yml`; fallan los 8 casos por aserción, ninguno pasa):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiHospedadoSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +8 failed \(" && ! printf "%s\n" "$o" | grep -qE "[0-9]+ passed" && printf "%s\n" "$o" | grep -qF "Failed asserting that an array has the key"; test $? != 0'`

Implementación en `.github/workflows/ci.yml` (los bloques van sin sangría extra: es el texto literal del archivo).

1. Se reemplazan las líneas `:31-36`. Antes, 6 líneas:
```yaml
    # Sin la variable de repositorio RUNNER_CI=xeon corre en GitHub (ubuntu-24.04).
    # Con RUNNER_CI=xeon va a una VM efímera del Xeon (César pidió todo el CI ahí:
    # los runners de GitHub de esta cuenta fallan por facturación). Dependabot no
    # recibe `vars`: sus PR corren siempre en GitHub. Las PR desde forks
    # van SIEMPRE a GitHub: nunca código ajeno en hardware propio.
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
```
Después, 1 línea, justo debajo de `    name: Pest + PHPStan + Pint + audit`:
```yaml
    runs-on: ubuntu-24.04
```
2. Al final del archivo, después del paso `Pest` (`:69-70`), van una línea en blanco y este job, tal cual:
```yaml
  ci-listo:
    name: CI listo
    if: always()
    needs: [pruebas]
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
3. Nada más cambia: `on`, `concurrency`, `permissions`, la matriz y los pasos de `pruebas` quedan iguales.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiHospedadoSinXeonTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && printf "%s\n" "$o" | grep -qE "Tests: +8 passed" && actionlint && vendor/bin/pint --test tests/Unit/CiHospedadoSinXeonTest.php && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, para que la imagen no cambie sola. CI listo espera a todos los demás jobs de ci.yml y es el único check que va a exigir el ruleset de la organización." >"$m" && git add -- tests/Unit/CiHospedadoSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/Unit/CiHospedadoSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (1 commit, 2 archivos, árbol limpio):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Unit/CiHospedadoSinXeonTest.php " && test -z "$(git status --porcelain -- . ":!.superpowers")"'`

## Tarea 2: la política de workflows pasa de «todo al Xeon» a «ubuntu-24.04 fijo»

Archivo: `tests/Unit/PoliticaDeWorkflowsTest.php` (se reescribe; no se borra ninguna prueba sin reemplazo).

Rojo (tras el commit de la Tarea 1 y antes de tocar el archivo): las dos pruebas de la política vieja caen contra el
`ci.yml` nuevo, por aserción.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/PoliticaDeWorkflowsTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +2 failed \(" && ! printf "%s\n" "$o" | grep -qE "[0-9]+ passed"; test $? != 0'`

Implementación: `tests/Unit/PoliticaDeWorkflowsTest.php` queda exactamente así:
- la prueba de `:15-55` («ningún job queda clavado a un runner ubuntu hosted») pasa a prohibir `ubuntu-latest`;
- la de `:57-61` (el conmutador literal) pasa a exigir `ubuntu-24.04` fijo y que no quede `RUNNER_CI`.
```php
<?php

declare(strict_types=1);

/*
 * Política de workflows: todo el CI corre en GitHub hospedado, en una imagen
 * fijada.
 *
 * El Xeon se apagó (4-dic) y el conmutador RUNNER_CI ya no tiene a dónde
 * mandar los jobs: el CI queda en ubuntu-24.04 fijo. `ubuntu-latest` cambia
 * de imagen sin aviso y rompe el CI sin que nadie toque el repo. Este archivo
 * no levanta Laravel (ver tests/Pest.php): solo lee .github/workflows.
 */

test('ningún job de .github/workflows corre en ubuntu-latest', function () {
    $archivos = array_merge(
        glob(dirname(__DIR__, 2).'/.github/workflows/*.yml') ?: [],
        glob(dirname(__DIR__, 2).'/.github/workflows/*.yaml') ?: [],
    );

    expect($archivos)->not->toBeEmpty();

    foreach ($archivos as $archivo) {
        $texto = (string) file_get_contents($archivo);

        expect(preg_match('/^\s*runs-on:.*ubuntu-latest/m', $texto))->toBe(0, basename($archivo).' usa ubuntu-latest');
    }
});

test('el job pruebas de ci.yml corre en ubuntu-24.04 fijo, sin RUNNER_CI', function () {
    $ci = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/ci.yml');

    expect($ci)->toContain("  pruebas:\n    name: Pest + PHPStan + Pint + audit\n    runs-on: ubuntu-24.04\n")
        ->and($ci)->not->toContain('RUNNER_CI');
});
```

Verde (código 0): toda la carpeta `tests/Unit` (8 de antes, con las 2 reescritas, más las 8 de la Tarea 1).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && printf "%s\n" "$o" | grep -qE "Tests: +16 passed" && vendor/bin/pint --test tests/Unit'`

Commit (literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "test: la política de workflows exige ubuntu-24.04 fijo en lugar del conmutador del Xeon" "La prueba vieja prohibía un runs-on fijo y exigía RUNNER_CI, justo lo contrario de lo que pide el CI sin Xeon. Ahora prohíbe ubuntu-latest y exige ubuntu-24.04 fijo en el job pruebas." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/Unit/PoliticaDeWorkflowsTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (2 commits en total, el último toca solo ese archivo, árbol limpio):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "test: la política de workflows exige ubuntu-24.04 fijo en lugar del conmutador del Xeon" && test "$(git diff --name-only HEAD~1 HEAD)" = "tests/Unit/PoliticaDeWorkflowsTest.php" && test -z "$(git status --porcelain -- . ":!.superpowers")"'`

## Verificación final (la corre el arquitecto principal; nada usa Docker)

Cada `<cmd>`, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0.
1. Precondición (si falla es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint && vendor/bin/pint --test`
3. `~/bin/carga-segura cand-sinxeon-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never` (en el ensayo: 189 pasan)
4. `~/bin/carga-segura cand-sinxeon-rtf -- red-team-fuzzer .`, y aparte, `~/bin/carga-segura cand-sinxeon-upd -- universal-pattern-detector --with-semgrep .`
5. `gitleaks git --redact --log-opts="b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD" .`
6. `git merge-base --is-ancestor b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf HEAD && test "$(git rev-list --count b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD)" = 2 && test -z "$(git diff --name-only b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD -- .superpowers)" && test -z "$(git status --porcelain -- . ":!.superpowers")" && test "$(git log --format=%B b58239d1f5eaa0b0526deafbef0e4ebf8f5154bf..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

PHPStan nivel 8 y la matriz 8.4/8.5 corren en GitHub. Remoto, tras empujar `ci/sin-xeon` y abrir el PR a `develop`:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-candados'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue.
- Docs, README y CHANGELOG.
- Fijar `actions/checkout@v7` y `shivammathur/setup-php@v2` por SHA.
- Las menciones de «self-hosted» de las fuentes (`SinCdnDeFuentesNiIconos`), el hook `pre-push` y `.superpowers/`.
- El ruleset de la organización, que lo configura Brain.
- Cualquier otra cosa.

PLAN_LISTO
