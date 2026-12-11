# Plan: sin-xeon-r2 (hefesto-laravel-arcop-panel): el CI pasa a ubuntu-24.04 hospedado y se agrega «CI listo»

**Zona NO sensible por decisión de César (6-dic): los workflows de CI no son zona sensible.** La construyó Claude sonnet en la ronda `sin-xeon`; en r2 no construye nadie («MODO r2»). El
alcance queda limitado al runner del job de CI de `ci.yml`, a «CI listo» y a su test de política: nada de
despliegue, código del paquete, `composer.json`, secretos ni hooks.

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-arcop-panel`. Carril «CI fuera del Xeon»
(directiva de Brain, 4-dic). Rama `bugfix/ci-sin-xeon` desde `origin/develop`, worktree
`/home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon`. Base de sellado `0a9187b2f5256e00873d70b33cc508c90c82d64c`. El PR va a `develop`.

Roles (r2): el diff lo escribió **Claude sonnet** en la ronda `sin-xeon` (cabeza `4a18bce`). En r2 **nadie implementa**: el ARQUITECTO registra la evidencia («MODO r2») y revisa **Copilot cuenta 2** con `~/Dev/reports/personal/herramientas/copilot2.sh` directo (regla del coordinador dev-8e del 6-dic: quien construye no revisa). No se usa `ARQUITECTO_CADENA` ni `minimax-construye.sh`.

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

- Constructor: **ninguno en r2** (se construyó en la ronda `sin-xeon`; nunca `minimax-construye.sh`). Estas restricciones eran del constructor de la ronda `sin-xeon`. En r2 todo lo hace el ARQUITECTO, que sí usa red (`gh`), `carga-segura` y `git switch` exactamente en los pasos de «MODO r2» y «Verificación final», y en ningún otro lugar. Zona no sensible por decisión de César (6-dic: los workflows de
  CI no son zona sensible).
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o saltar
  hooks, `core.hooksPath`, `composer install|update`, `npm install|ci`, `carga-segura`, leer `.env` o secretos.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree. No tocar `vendor/`.
- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo; ninguna
  aserción existente se borra ni se debilita.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando que pasa por `verificar.sh` lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea. Las excepciones son los comandos directos del arquitecto: el paso 0 (`git switch`) y la revisión (`revisar-copilot2.sh`).

> **r2:** esta tarea ya está construida; ver «MODO r2» al final. No ejecutar sus pasos.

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
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 --rojo 'o="$(./vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +9 failed \(" && test "$(printf "%s\n" "$o" | grep -c "has the key .ci-listo.")" = 6 && ! printf "%s\n" "$o" | grep -qE "ErrorException|passed"; test $? != 0'`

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
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 './vendor/bin/pest --colors=never tests/CiSinXeonTest.php && ./vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test "$(git diff --name-only -- . | sort | tr "\n" " ")" = ".github/workflows/ci.yml "'`

Commit (una sola invocación de shell, literal; el pre-commit del repo corre gitleaks y Pint, y no se salta):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el job test corre en ubuntu-24.04 hospedado y se suma «CI listo»" "El Xeon se va (directiva del 4-dic): el conmutador RUNNER_CI ya no tiene a dónde mandar el job. Queda en ubuntu-24.04 fijo, que ya era su respaldo. «CI listo» agrega los jobs del workflow para que el ruleset de la org exija un solo check." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'test "$(git rev-list --count 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x ./vendor/bin/pest && test -x ./vendor/bin/phpstan && test -x ./vendor/bin/pint && test -x "$HOME/bin/carga-segura"`
2. `actionlint` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-arcop-suite -- bash -c "./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest --colors=never"` (comillas dobles adentro: el envoltorio de `verificar.sh` usa simples)
4. `~/bin/carga-segura sin-xeon-arcop-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-arcop-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD" .` (el repo no tiene `.gitleaks.toml`).
7. `git merge-base --is-ancestor 0a9187b2f5256e00873d70b33cc508c90c82d64c HEAD && test "$(git rev-list --count 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD)" = 1 && test "$(git diff --name-only 0a9187b2f5256e00873d70b33cc508c90c82d64c HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)" && test "$(git log --format=%B 0a9187b2f5256e00873d70b33cc508c90c82d64c..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO con el PR #14 ya abierto (prueba de ejecución
real: Pint, PHPStan, Pest y `composer audit` en ubuntu-24.04, más «CI listo»). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-laravel-arcop-panel --intervalo 120'`

(Ruta absoluta: `verificar.sh` corre el comando con `bash -c` y `S` no llega.) Como `ci-github.sh` da verde con
cualquier conjunto de checks verdes, una segunda línea exige que «CI listo» exista en la cabeza del PR y esté en
`pass`, y que esa cabeza sea el HEAD local:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; test "$(gh pr view bugfix/ci-sin-xeon -R Hefesto-spa/hefesto-laravel-arcop-panel --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && gh pr checks bugfix/ci-sin-xeon -R Hefesto-spa/hefesto-laravel-arcop-panel --json name,bucket,workflow | jq -e "([.[] | select(.name == \"CI listo\" and .workflow == \"CI\")] | length == 1 and all(.bucket == \"pass\")) and ([.[] | select(.name == \"Pint + PHPStan + Pest\" and .workflow == \"CI\")] | length >= 1 and all(.bucket == \"pass\"))"'`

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

## MODO r2 (manda sobre las secciones «Tarea» de arriba)

Las tareas ya están implementadas y commiteadas en `bugfix/ci-sin-xeon` (`4a18bce106ab7c4c7205674876352de0ca8f9ea0`); el PR #14 (a `develop`) ya existe.
Las secciones «Tarea» son **referencia** de lo construido: en r2 **no** se ejecutan su «Test primero», su «Rojo», su
implementación ni su «Commit».

0. ARQUITECTO, antes de nada: `git -C /home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon switch bugfix/ci-sin-xeon && test "$(git -C /home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon rev-parse HEAD)" = 4a18bce106ab7c4c7205674876352de0ca8f9ea0`; si falla, PARA. Durante `sellar` el worktree queda en
   detached sobre la base a propósito, porque `sellar` fija como base el HEAD; vuelve a la rama al terminar.
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 'test "$(git branch --show-current)" = bugfix/ci-sin-xeon && test "$(git rev-parse HEAD)" = 4a18bce106ab7c4c7205674876352de0ca8f9ea0 && test -z "$(git status --porcelain)"'` (si no sale 0, `bloqueo.md` y PARA)
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r2 1 './vendor/bin/pest --colors=never tests/CiSinXeonTest.php && ./vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test -z "$(git status --porcelain)"'`
3. el **Alcance** de la Tarea 1, tal cual (con HEAD = el único commit sobre la base, vale)

Después, las finales locales de «Verificación final» en orden. Las finales con `carga-segura` (pueden esperar cola más de una hora) y el remoto los corre el ARQUITECTO en segundo
plano (`run_in_background`), nunca en un Bash con tiempo límite. **No se empuja nada**: el PR ya existe y su cabeza es
`4a18bce106ab7c4c7205674876352de0ca8f9ea0`. Si la cabeza del PR no coincide con HEAD, PARA y se reporta al coordinador (no se abre otro PR).

Revisión (ARQUITECTO, después de las finales y del remoto): `bash ~/Dev/reports/personal/herramientas/revisar-copilot2.sh /home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon sin-xeon-r2`.
Llama a Copilot cuenta 2 directo, con el plan y `verificacion.txt` como rutas extra, y escribe
`revision-copilot2-N.md` en el directorio de estado del slug. Se aprueba si la última línea es `VEREDICTO: APROBADO`.
Con `VEREDICTO: CAMBIOS`, se corrige en un slug nuevo (r3) con plan propio; aquí no se edita nada.


El Rojo no se puede reproducir sobre código ya cambiado. Su evidencia está en
`.superpowers/minimax/sin-xeon/verificacion.txt` (`tarea=1 rojo=1 exit=1` (`verificacion.txt:183`)), que es de solo lectura: no se edita, no se borra y no
se copia. La compuerta de entrega no exige rojo, solo el último verde de cada comando y de cada tarea. El bloque
abierto del slug `sin-xeon` es la razón de este r2 y se deja tal cual.

## Respuesta a la crítica del r2 (6-dic)

1. Slug equivocado: **corregido**.
2. PR de Dependabot y `HEFESTO_READ_TOKEN`: el secreto existe **también como secreto de Dependabot** de la organización,
   con visibilidad `private` (dato del coordinador, 6-dic). Este repo es privado. Si una PR de Dependabot fallara por
   el token, eso es del secreto, no de este cambio; queda en «Fuera de alcance».
3. Cadena de revisión: la regla vigente del carril es otra (coordinador dev-8e, 6-dic): revisa **Copilot cuenta 2 vía
   `copilot2.sh`, directo**, porque construyó Claude sonnet. La línea `ARQUITECTO_CADENA=minimax` del plan no se usa.
4. El job `test` hospedado: **incorporada**. El remoto exige además que el check `test` esté en `pass`; `skipped` no
   cuenta.
5. Dependencias transitivas: sin cambios; el comentario del test ya lo dice.

## Respuesta a la crítica, ronda 3 (6-dic)

Reestructurado como «MODO r2». Las tareas son referencia y no se re-ejecutan. El Verde y el Alcance tienen su forma r2
(sin `git diff` del árbol; en arcop el Alcance original con `HEAD~1` vale tal cual, porque `4a18bce` es el único commit sobre la base). Hay un paso 0 del arquitecto para volver a la rama, el SHA completo
en la comprobación, los roles reales (autor sonnet, revisión con copilot2.sh) y el PR existente sin abrir otro. El
remoto lo corre el arquitecto en segundo plano. Se corrigieron la ruta de la crítica de Codex, el nombre real del check
del job (`Pint + PHPStan + Pest`, en arcop) y la evidencia de rojo citada.

## Respuesta a la crítica, ronda 4 (6-dic)

Corregidos: las referencias a «Retomar» (ahora «MODO r2»); las menciones a MiniMax como constructor; la revisión con
comando, salida y criterio; las finales lentas en segundo plano; el paso 0 que comprueba el SHA; y que no se empuja
nada. La final 3 usa comillas dobles adentro, el filtro del remoto incluye `.workflow == "CI"`, y se aclaró el Alcance.

## Respuesta a la crítica de otra casa, ronda 4 (Copilot 2, 9-dic; `critica-otra-casa.md`)

1. PR de forks sin secreto: no aplica. `Hefesto-spa/hefesto-laravel-arcop-panel` es **privado y con
   `allow_forking: false`** (API, 9-dic), así que no existen PR desde forks.
2. y 3. Triggers y permisos globales del workflow: este cambio no los toca (`ci.yml:2-10` quedan igual; la final 7
   exige que el diff solo cambie `ci.yml` en los runners y en «CI listo», y la revisión compara el diff). Que un test
   los blinde es justo lo que hace el **checker canónico de Política** (`tools/security/check-workflow-policy.sh`:
   permisos de primer nivel, nunca read-all/write-all, concurrencia de PR), que llega en el PR de Política de cada
   repo. Queda en «Fuera de alcance».

## Respuesta a la crítica de otra casa, ronda 5 (Copilot 2, 9-dic)

1. Reglas contra pasos de r2: **corregido**. Las prohibiciones eran del constructor; en r2 el arquitecto usa `gh`, `carga-segura` y `git switch` solo en los pasos donde el plan los pide.
2. Regla del prefijo `S=`: **corregida**; aplica solo a lo que pasa por `verificar.sh`, con las excepciones del arquitecto enumeradas.

## Fuera de alcance

- Blindar con tests los triggers y los permisos globales del workflow: lo hace el checker canónico de Política, en su propio PR.


- Despliegue (no hay) y cualquier secreto, incluido `HEFESTO_READ_TOKEN` (también existe como secreto de Dependabot de la org, visibilidad `private`; si una PR de Dependabot fallara por el token, se corrige el secreto, no este cambio).
- `composer.json`, `src/`, las vistas, los demás tests, `phpstan.neon`, `pint.json` y `.githooks/`.
- Los pasos, `on`, `permissions` y `defaults` de `ci.yml`.
- Docs, README y CHANGELOG.
- El ruleset de la org (lo pone Brain) y cualquier otra cosa.

PLAN_LISTO

> **Sellado con crítica externa:** `/home/cesar/ai-worktrees/hefesto-laravel-arcop-panel-sin-xeon/.superpowers/minimax/sin-xeon-r2/critica-otra-casa.md` (Copilot cuenta 2, 2026-12-09, CRITICA: SIN_OBJECIONES), según la mecánica temporal autorizada por César vía dev-8e: `ARQ_CRITICA_PLAN=0` solo con crítica de otra casa sin objeciones de fondo.
