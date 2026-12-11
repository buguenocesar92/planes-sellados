# Plan: sin-xeon (hefesto-laravel-mfa): el CI corre en GitHub hospedado y agrega el check «CI listo»

- Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/hefesto-laravel-mfa`.
- Rama `ci/sin-xeon`, worktree `/home/cesar/ai-worktrees/hefesto-laravel-mfa-sin-xeon`.
- Base de sellado `0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3` (`origin/develop`, 4-dic). El PR va a `develop`.
- Orden: directiva de Brain (4-dic). El Xeon se va: todo job de CI pasa a GitHub hospedado, y el workflow de CI
  agrega «CI listo», el único check que el ruleset de la organización va a exigir.
- `vendor/` está copiado del worktree `hefesto-laravel-mfa-sin-telegram-whatsapp`, cuyo `composer.json` es idéntico
  al de la base (ignorado por git): las pruebas corren sin `composer install`.

## Crítica del plan: sin crítica (Codex sin cuota)

`codex exec -s read-only` salió con rc=1 el 4-dic: «You've hit your usage limit… try again at 3:49 PM». La salida
literal está en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`. Por orden del coordinador no se usa otro
crítico (gemini, agy y otro Claude están prohibidos), y el plan se sella con `ARQ_CRITICA_PLAN=0`. El ensayo completo
(Rojo, Verde, commits, Alcance y la verificación final local) se corrió en un worktree desechable sobre la base y salió
como se espera en cada paso.

## Datos de cliente: no

## Diagnóstico (base 0ca0d7d9)

Inventario de `.github/workflows/*` (el repo tiene un solo workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `.github/workflows/ci.yml:30` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-latest' }}` (job `pruebas`) | CI |

- Líneas de CI: **1**. Líneas de despliegue: **0** (no hay `desplegar.yml`, `migrar.yml` ni runners `isla-*`).
- Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).
- `ci.yml` tiene un solo job, `pruebas` (matriz PHP 8.4 y 8.5). `needs.pruebas.result` resume la matriz entera.
- La alternativa del conmutador es `ubuntu-latest` (`:30`): pasa a `ubuntu-24.04` fijo, como el resto de Hefesto.
  Además, a diferencia de candados y del scaffold, el conmutador de este repo no excluía las PR desde forks.
- Fuera de los workflows, lo que **exige** el Xeon:
  - `tests/Unit/CiCorreEnElXeonTest.php:5-8` (docblock «Todo el CI corre en el Xeon»);
  - `:16-20` exige el conmutador literal de `ci.yml:30`;
  - `:10-14` (sin `runs-on: ubuntu-latest` fijo) sigue valiendo y se conserva.

  El archivo pasa a llamarse `CiCorreEnGithubTest.php` en la Tarea 2.
- Solo **menciona** el Xeon: `.githooks/pre-push:30,40` (mensaje «BLOQUEO XEON» y el hook previo
  `*.xeon-strix-original`). Es política de tags y del strix-guard, no del CI, y no se toca. No hay `tools/`,
  `.github/actionlint.yaml` ni objetivos del `Makefile` que nombren el Xeon.
- `tests/Unit` arranca Testbench (`tests/Pest.php:20`). `symfony/yaml` llega por `orchestra/testbench`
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
  - `tests/Unit/CiCorreEnElXeonTest.php`, que pasa a `tests/Unit/CiCorreEnGithubTest.php` con `git mv` (Tarea 2).
- Mensajes de commit en español, con el porqué y sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
- El hook `pre-commit` del repo (gitleaks y Pint sobre lo staged) corre en cada commit y no se salta.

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

1. Se reemplaza la línea `:30`. Antes:
```yaml
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```
Después:
```yaml
    runs-on: ubuntu-24.04
```
2. Al final del archivo, después del paso `Pest` (`:68-69`), van una línea en blanco y este job, tal cual:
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
3. Nada más cambia: `on`, `permissions`, `concurrency`, la matriz y los pasos de `pruebas` quedan iguales.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiHospedadoSinXeonTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && printf "%s\n" "$o" | grep -qE "Tests: +8 passed" && actionlint && vendor/bin/pint --test tests/Unit/CiHospedadoSinXeonTest.php && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted|ubuntu-latest" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, para que la imagen no cambie sola. CI listo espera a todos los demás jobs de ci.yml y es el único check que va a exigir el ruleset de la organización." >"$m" && git add -- tests/Unit/CiHospedadoSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/Unit/CiHospedadoSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (1 commit, 2 archivos, árbol limpio):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y agrega el check CI listo" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Unit/CiHospedadoSinXeonTest.php " && test -z "$(git status --porcelain -- . ":!.superpowers")"'`

## Tarea 2: la prueba «el CI corre en el Xeon» pasa a «el CI corre en GitHub, ubuntu-24.04 fijo»

Archivo: `tests/Unit/CiCorreEnElXeonTest.php`, que pasa a `tests/Unit/CiCorreEnGithubTest.php`. No se borra
ninguna prueba sin reemplazo.

Rojo (tras el commit de la Tarea 1 y antes de tocar el archivo): la prueba del conmutador cae contra el `ci.yml`
nuevo, por aserción, y la de `ubuntu-latest` sigue pasando.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiCorreEnElXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +1 failed, 1 passed \(" && printf "%s\n" "$o" | grep -qF "el job de pruebas elige el runner del Xeon con RUNNER_CI"; test $? != 0'`

Implementación:
1. `git mv tests/Unit/CiCorreEnElXeonTest.php tests/Unit/CiCorreEnGithubTest.php`.
2. `tests/Unit/CiCorreEnGithubTest.php` queda exactamente así:
   - la prueba de `ubuntu-latest` se conserva, con una regex que también ve `ubuntu-latest` dentro de una expresión;
   - la del conmutador pasa a exigir `ubuntu-24.04` fijo en `pruebas` y que no quede `RUNNER_CI`.
```php
<?php

declare(strict_types=1);

/*
 * El Xeon se apagó (4-dic): todo el CI corre en GitHub hospedado, en
 * ubuntu-24.04 fijo. `ubuntu-latest` cambia de imagen sin aviso y rompe el CI
 * sin que nadie toque el repo.
 */

it('ningún job del CI queda fijo en ubuntu-latest', function (): void {
    $ci = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/ci.yml');

    expect(preg_match('/^\s*runs-on:.*ubuntu-latest/m', $ci))->toBe(0);
});

it('el job de pruebas corre en ubuntu-24.04 fijo, sin RUNNER_CI', function (): void {
    $ci = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/ci.yml');

    expect($ci)->toContain("  pruebas:\n    name: Pest + PHPStan + Pint + audit\n    runs-on: ubuntu-24.04\n")
        ->and($ci)->not->toContain('RUNNER_CI');
});
```

Verde (código 0): los dos archivos de CI de `tests/Unit` (2 + 8 pruebas).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiCorreEnGithubTest.php tests/Unit/CiHospedadoSinXeonTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && printf "%s\n" "$o" | grep -qE "Tests: +10 passed" && test ! -e tests/Unit/CiCorreEnElXeonTest.php && vendor/bin/pint --test tests/Unit'`

Commit (literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "test: la prueba del CI exige ubuntu-24.04 fijo en lugar del conmutador del Xeon" "CiCorreEnElXeonTest exigía el conmutador RUNNER_CI, que ya no existe. Pasa a CiCorreEnGithubTest: sigue prohibiendo ubuntu-latest y exige ubuntu-24.04 fijo en el job pruebas." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/Unit/CiCorreEnElXeonTest.php tests/Unit/CiCorreEnGithubTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (2 commits en total, el último solo el renombre, árbol limpio):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "test: la prueba del CI exige ubuntu-24.04 fijo en lugar del conmutador del Xeon" && test "$(git diff --no-renames --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/Unit/CiCorreEnElXeonTest.php tests/Unit/CiCorreEnGithubTest.php " && test -z "$(git status --porcelain -- . ":!.superpowers")"'`

## Verificación final (la corre el arquitecto principal; nada usa Docker)

Cada `<cmd>`, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0.
1. Precondición (si falla es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint && vendor/bin/pint --test`
3. `~/bin/carga-segura mfa-sinxeon-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never` (en el ensayo: 310 pasan)
4. `~/bin/carga-segura mfa-sinxeon-rtf -- red-team-fuzzer .`, y aparte, `~/bin/carga-segura mfa-sinxeon-upd -- universal-pattern-detector --with-semgrep .`
5. `gitleaks git --redact --log-opts="0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD" .`
6. `git merge-base --is-ancestor 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3 HEAD && test "$(git rev-list --count 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD)" = 2 && test -z "$(git diff --name-only 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD -- .superpowers)" && test -z "$(git status --porcelain -- . ":!.superpowers")" && test "$(git log --format=%B 0ca0d7d9c15e876bd5c361acb24e3b14ada1d9e3..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

PHPStan nivel 8 y la matriz 8.4/8.5 corren en GitHub. Remoto, tras empujar `ci/sin-xeon` y abrir el PR a `develop`:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-mfa'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue.
- Docs, README y CHANGELOG.
- Fijar `actions/checkout@v7` y `shivammathur/setup-php@v2` por SHA.
- El paso del token `HEFESTO_READ_TOKEN` (`ci.yml:49-56`).
- El hook `pre-push` y `.superpowers/`.
- El ruleset de la organización, que lo configura Brain.
- Cualquier otra cosa.

PLAN_LISTO
