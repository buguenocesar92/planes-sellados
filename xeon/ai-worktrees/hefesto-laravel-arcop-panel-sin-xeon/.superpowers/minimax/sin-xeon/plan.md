# Plan: sin-xeon (hefesto-laravel-arcop-panel): el CI pasa a ubuntu-24.04 hospedado y se agrega «CI listo»

**Zona NO sensible por decisión de César (6-dic): los workflows de CI no son zona sensible.** Construye MiniMax. El
alcance queda limitado al runner del job de CI de `ci.yml`, a «CI listo» y a su test de política: nada de
despliegue, código del paquete, `composer.json`, secretos ni hooks.

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-arcop-panel`. Carril «CI fuera del Xeon»
(directiva de Brain, 4-dic). Rama `bugfix/ci-sin-xeon` desde `origin/develop`, worktree
`/home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon`. Base de sellado `0a9187b2f5256e00873d70b33cc508c90c82d64c`. El PR va a `develop`.

Roles: constructor **MiniMax** (`minimax-construye.sh`); revisor **MiniMax meticuloso** (`ARQUITECTO_CADENA=minimax`).

Entorno preparado por el arquitecto: `vendor/` (ignorado por git) es una copia del `vendor/` del checkout principal
`/home/cesar/Dev/personal/hefesto-laravel-arcop-panel`, cuyo `composer.json` difiere de la base solo en la URL del
repositorio vcs (misma resolución). Con él la suite de la base sale verde (Pest: 106 passed, 1 skipped). El constructor
no corre `composer install|update`.

## Crítica del plan: sin crítica

Codex no tiene cuota hasta el 10-dic, y gemini y agy están prohibidos en este carril: se sella con
`ARQ_CRITICA_PLAN=0`. Se compensa con un **ensayo completo** antes de sellar (ver «Ensayo»).

## Datos de cliente: no

## Diagnóstico (origin/develop 0a9187b2)

El Xeon se va: el único job de CI que depende de `RUNNER_CI` pasa a GitHub hospedado, `ubuntu-24.04` fijo (ya era su
respaldo). Brain va a exigir solo el check «CI listo» en el ruleset de la org.

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on` (hay un solo
workflow, `ci.yml`):

| archivo:línea | contenido | clase |
|---|---|---|
| `ci.yml:15-16` | «Va al Xeon con RUNNER_CI=xeon; las PR desde forks nunca corren en hardware propio.» (job `test`) | COMENTARIO |
| `ci.yml:17` | `runs-on: ${{ (vars.RUNNER_CI == 'xeon' \|\| github.actor == 'dependabot[bot]') && (…forks…) && fromJSON('["self-hosted","xeon-ci"]') \|\| 'ubuntu-24.04' }}` (job `test`) | CI |

Total: 1 línea `runs-on` de CI y 0 de despliegue (el paquete no tiene workflows de despliegue).

Fuera de los workflows no hay nada que imponga o pruebe la política del Xeon: ningún test, `tools/security/check-*`,
`.github/actionlint.yaml`, `Makefile` ni hook nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` (búsqueda en todo el
árbol salvo `vendor/`). Por eso no hay Tarea 2.

Workflows de CI en `pull_request` que «CI listo» no cubre: **ninguno** (`ci.yml` es el único workflow).

Otros datos:
- `ci.yml` corre en `push` y `pull_request` a `main` y `develop`, con `defaults.run.working-directory` solo en el job
  `test`; «CI listo» no hace checkout y su `run` no depende del directorio.
- El test nuevo lee el YAML con `Symfony\Component\Yaml\Yaml` (llega con `orchestra/testbench`, que lo usa para
  `testbench.yaml`) y corre el paso con `Symfony\Component\Process\Process` (llega con `pestphp/pest`): no se toca
  `composer.json`. Se usa `Process` y no `proc_open` porque `red-team-fuzzer` marca `proc_open` con argumento variable
  como ALTO (comprobado en el ensayo).
- Symfony Yaml lee `permissions: {}` como `[]` y `on:` como la clave `on`.
- PHPStan solo analiza `src` (`phpstan.neon`); Pint (`preset laravel`) sí revisa `tests/`.
- `actionlint` (con shellcheck) sale 0 en la base.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y un job agregador nativo de GitHub Actions (`needs` + `if: always()`).

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión de César (6-dic: los workflows de
  CI no son zona sensible).
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o saltar
  hooks, `core.hooksPath`, `composer install|update`, `npm install|ci`, `carga-segura`, leer `.env` o secretos.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree. No tocar `vendor/`.
- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo; ninguna
  aserción existente se borra ni se debilita.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: el job test pasa a ubuntu-24.04 hospedado y se suma «CI listo»

Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * CI fuera del Xeon (6-dic): el Xeon se apaga y el CI corre siempre en GitHub
 * hospedado, ubuntu-24.04 fijo. «CI listo» agrega todos los jobs de ci.yml: es
 * el único check que exige el ruleset de la organización. Este repo no tiene
 * workflows de despliegue: ningún job queda en un runner propio.
 * symfony/yaml llega con orchestra/testbench (lo usa para leer testbench.yaml)
 * y symfony/process con pestphp/pest.
 */

/** @return list<string> */
function workflowsSinXeon(): array
{
    $archivos = glob(__DIR__.'/../.github/workflows/*.y*ml') ?: [];
    sort($archivos);

    return $archivos;
}

/** @return array<string, mixed> */
function jobsDeCiSinXeon(): array
{
    return Yaml::parseFile(__DIR__.'/../.github/workflows/ci.yml')['jobs'];
}

/** @return array{0: int, 1: string} código de salida y salida del paso de «CI listo» */
function correrCiListo(string $resultados): array
{
    expect(jobsDeCiSinXeon())->toHaveKey('ci-listo');
    $run = jobsDeCiSinXeon()['ci-listo']['steps'][0]['run'];
    $proceso = new Process(['bash', '-c', $run], null, ['RESULTADOS' => $resultados]);
    $proceso->run();

    return [(int) $proceso->getExitCode(), $proceso->getOutput().$proceso->getErrorOutput()];
}

it('ningún workflow nombra RUNNER_CI, xeon-ci ni self-hosted', function () {
    expect(workflowsSinXeon())->not->toBeEmpty();

    foreach (workflowsSinXeon() as $archivo) {
        expect((string) file_get_contents($archivo))
            ->not->toContain('RUNNER_CI')
            ->not->toContain('xeon-ci')
            ->not->toContain('self-hosted');
    }
});

it('todo job de todo workflow corre en ubuntu-24.04 hospedado', function () {
    $jobs = 0;

    foreach (workflowsSinXeon() as $archivo) {
        foreach (Yaml::parseFile($archivo)['jobs'] ?? [] as $nombre => $job) {
            expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', basename($archivo).":{$nombre}");
            $jobs++;
        }
    }

    expect($jobs)->toBeGreaterThanOrEqual(2);
});

it('ningún job salta las PR desde forks: el único if de job es el de ci-listo', function () {
    $ifs = collect(jobsDeCiSinXeon())
        ->filter(fn (array $job) => array_key_exists('if', $job))
        ->map(fn (array $job) => $job['if'])
        ->all();

    expect($ifs)->toBe(['ci-listo' => 'always()']);
});

it('«CI listo» corre siempre y espera exactamente a todos los demás jobs de ci.yml', function () {
    $jobs = jobsDeCiSinXeon();

    expect($jobs)->toHaveKey('ci-listo');

    $listo = $jobs['ci-listo'];
    $needs = (array) $listo['needs'];
    $otros = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    sort($needs);
    sort($otros);

    expect($listo['name'])->toBe('CI listo')
        ->and($listo['if'])->toBe('always()')
        ->and($listo['runs-on'])->toBe('ubuntu-24.04')
        ->and($listo['timeout-minutes'])->toBe(5)
        ->and($listo['permissions'])->toBe([])
        ->and($needs)->toBe($otros)
        ->and($listo['steps'])->toHaveCount(1)
        ->and($listo['steps'][0]['env'])->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
});

it('el paso de «CI listo» pasa con success y skipped', function (string $resultados) {
    [$codigo, $salida] = correrCiListo($resultados);

    expect($codigo)->toBe(0, $salida);
})->with(['success', 'skipped', 'success skipped']);

it('el paso de «CI listo» falla con failure o cancelled', function (string $resultados, string $malo) {
    [$codigo, $salida] = correrCiListo($resultados);

    expect($codigo)->toBe(1)
        ->and($salida)->toContain("::error::un job de CI terminó en {$malo}");
})->with([
    ['failure', 'failure'],
    ['success cancelled', 'cancelled'],
]);
```

Rojo (antes de tocar `ci.yml`): fallan los 9 casos por aserción (`RUNNER_CI` en `ci.yml`, la expresión en vez de
`ubuntu-24.04`, `ifs == []`, y «Failed asserting that an array has the key 'ci-listo'» en los 6 que necesitan el job),
sin ningún `ErrorException` ni `passed`:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(./vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +9 failed \(" && test "$(printf "%s\n" "$o" | grep -c "has the key .ci-listo.")" = 6 && ! printf "%s\n" "$o" | grep -qE "ErrorException|passed"; test $? != 0'`

Implementación (solo esto cambia en `.github/workflows/ci.yml`; los bloques llevan 2 espacios de más por la sangría
de la lista markdown: en el archivo los jobs van a 2 espacios y sus claves a 4):
- `:15-17` (job `test`). Antes:
  ```
      # Va al Xeon con RUNNER_CI=xeon; las PR desde forks nunca corren en hardware
      # propio.
      runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  Después:
  ```
      # GitHub hospedado, ubuntu-24.04 fijo: el Xeon se apagó (6-dic) y ninguna
      # variable ni el actor eligen el runner.
      runs-on: ubuntu-24.04
  ```
- Al final del archivo, después del último paso del job `test` (hoy `:47`), una línea en blanco y este bloque, literal:
  ```yaml
    # Agregador: el ruleset de la organización exige solo este check. needs lleva
    # TODOS los demás jobs de este workflow (lo prueba tests/CiSinXeonTest.php).
    ci-listo:
      name: CI listo
      if: always()
      needs: [test]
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

Nada más cambia: `on`, `permissions`, `defaults` y los pasos del job `test` quedan igual.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 './vendor/bin/pest --colors=never tests/CiSinXeonTest.php && ./vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test "$(git diff --name-only -- . | sort | tr "\n" " ")" = ".github/workflows/ci.yml "'`

Commit (una sola invocación de shell, literal; el pre-commit del repo corre gitleaks y Pint, y no se salta):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el job test corre en ubuntu-24.04 hospedado y se suma «CI listo»" "El Xeon se va (directiva del 4-dic): el conmutador RUNNER_CI ya no tiene a dónde mandar el job. Queda en ubuntu-24.04 fijo, que ya era su respaldo. «CI listo» agrega los jobs del workflow para que el ruleset de la org exija un solo check." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x ./vendor/bin/pest && test -x ./vendor/bin/phpstan && test -x ./vendor/bin/pint && test -x "$HOME/bin/carga-segura"`
2. `actionlint` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-arcop-suite -- bash -c './vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest --colors=never'`
4. `~/bin/carga-segura sin-xeon-arcop-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-arcop-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD" .` (el repo no tiene `.gitleaks.toml`).
7. `git merge-base --is-ancestor 0a9187b2f5256e00873d70b33cc508c90c82d64c HEAD && test "$(git rev-list --count 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD)" = 1 && test "$(git diff --name-only 0a9187b2f5256e00873d70b33cc508c90c82d64c HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)" && test "$(git log --format=%B 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `bugfix/ci-sin-xeon` y abrir el PR a `develop` (prueba de ejecución
real: Pint, PHPStan, Pest y `composer audit` en ubuntu-24.04, más «CI listo»). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-laravel-arcop-panel --intervalo 120'`

(Ruta absoluta: `verificar.sh` corre el comando con `bash -c` y `S` no llega.) Como `ci-github.sh` da verde con
cualquier conjunto de checks verdes, una segunda línea exige que «CI listo» exista en la cabeza del PR y esté en
`pass`, y que esa cabeza sea el HEAD local:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; test "$(gh pr view bugfix/ci-sin-xeon -R Hefesto-spa/hefesto-laravel-arcop-panel --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && gh pr checks bugfix/ci-sin-xeon -R Hefesto-spa/hefesto-laravel-arcop-panel --json name,bucket,workflow | jq -e "[.[] | select(.name == \"CI listo\")] | length == 1 and all(.bucket == \"pass\")"'`

## Ensayo (6-dic, arquitecto, sobre la base 0a9187b2, worktree desechable ya retirado)

Se aplicó el plan literal (test, bloques y comandos extraídos de este archivo) en `~/ai-worktrees/_ensayo-arcop-sin-xeon`,
detached en la base y con la misma copia de `vendor/`:
- Rojo: «Tests: 9 failed (10 assertions)», 6 «has the key 'ci-listo'», sin `ErrorException` → sale 1 (rojo válido).
- Implementación + Verde: 9 passed (30 assertions), Pint `passed`, `actionlint` 0, solo `ci.yml` modificado. Commit
  literal (el pre-commit corrió gitleaks y Pint) y Alcance: 0.
- Mutaciones: un job `extra` sin sumarlo a `needs` hace caer «CI listo … espera exactamente…»; aceptar `failure` en el
  `case` hace caer el caso `failure`.
- Verificación final local 1-7: todo 0 (Pest 115 passed / 1 skipped, PHPStan y Pint limpios; red-team-fuzzer y
  universal-pattern-detector sin hallazgos; gitleaks «no leaks found»). Una primera versión del test con `proc_open`
  dio un ALTO `EXEC_VARIABLE` en red-team-fuzzer: por eso usa `Process`.
- No se ensayó el remoto (necesita push y PR).

## Fuera de alcance

- Despliegue (no hay) y cualquier secreto, incluido `HEFESTO_READ_TOKEN`.
- `composer.json`, `src/`, las vistas, los demás tests, `phpstan.neon`, `pint.json` y `.githooks/`.
- Los pasos, `on`, `permissions` y `defaults` de `ci.yml`.
- Docs, README y CHANGELOG.
- El ruleset de la org (lo pone Brain) y cualquier otra cosa.

PLAN_LISTO
