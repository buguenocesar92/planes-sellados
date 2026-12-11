# Plan: sin-xeon (hefesto-portal): el CI pasa a ubuntu-24.04 hospedado y se agrega «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-portal`. Carril «CI fuera del Xeon» (directiva de
Brain, 4-dic). Rama `ci/sin-xeon` desde `origin/develop`, worktree `/home/cesar/ai-worktrees/hefesto-portal-sin-xeon`
(vendor copiado por hardlinks desde `/home/cesar/ai-worktrees/hefesto-portal-ci-sin-xeon`, mismo `composer.lock`).
Base de sellado `058e5d26e092261d092e9d06933c92c70fd4ae0a`. El PR va a `develop`.

## Crítica del plan: Codex (gpt-5.6-luna, `codex exec -s read-only`, 4-dic), una pasada, `CRITICA: OBJECIONES` (5).
Veredicto literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`. Se sella con `ARQ_CRITICA_PLAN=0`
porque la crítica de otra casa ya se hizo a mano por orden del coordinador del carril (brief del 4-dic) y sus objeciones
válidas están incorporadas abajo.

## Respuesta a la crítica de Codex

1. «CI listo» no cubre `consola.yml`: **por diseño**. El brief del carril prohíbe tocar otros workflows de CI más allá
   del runner y pide listarlos para que Brain decida; queda listado en el diagnóstico.
2. Trivy no bloquea (`continue-on-error` y `--exit-code 0`): **fuera de alcance**. Es la política Report-Only vigente
   del repo; cambiarla no es parte del carril. Queda escrito en el diagnóstico y en «Fuera de alcance».
3. `$S` no llega al `bash -c` de `verificar.sh`: **válida, incorporada**. El remoto usa la ruta absoluta de
   `ci-github.sh`.
4. `RunnerDeCiFijoTest` dejaba pasar un runner propio inventado (`linux-custom`): **válida, incorporada**. Todo job que
   no es de despliegue debe ser exactamente `ubuntu-24.04`, y los de despliegue exactamente `['self-hosted',
   'isla-portal']` (2 jobs).
5. Pint antes de los commits: **válida, incorporada**. Cada tarea formatea su test con Pint (solo estilo) y el Verde
   corre `pint --test`.

Además (crítica de los otros repos del carril): el remoto suma una comprobación de que el check «CI listo» existe y es
`success` en el HEAD, y gitleaks usa `--config .gitleaks.toml`. Las objeciones «CI listo pasa con RESULTADOS vacío» y
«el Rojo acepta cualquier fallo» (de los otros repos) no aplican: el bloque es el canónico del brief, `needs` nunca
queda vacío (el test exige que sea igual al conjunto de los demás jobs), y el patrón
`cond1 && cond2; test $? != 0` sale 0 (rojo inválido) si falla cualquier condición, que es lo que debe pasar.

## Datos de cliente: no

## Diagnóstico (origin/develop 058e5d26)

El Xeon se va: todo job de CI que dependa de `RUNNER_CI` pasa a GitHub hospedado, `ubuntu-24.04` fijo (no
`ubuntu-latest`: el propio `ci.yml:27-28` explica que con 26.04 y qpdf 12.3.2 cae un test de PDF). Brain va a exigir
solo el check «CI listo» en el ruleset de la org.

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`:

| archivo:línea | contenido | clase |
|---|---|---|
| `ci.yml:25-28` | comentario «Runner según cuota… qpdf» del job `tests` | COMENTARIO |
| `ci.yml:29` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' … || 'ubuntu-24.04' }}` (job `tests`) | CI |
| `ci.yml:253-259` | comentario «Runner según cuota…» del job `seguridad` | COMENTARIO |
| `ci.yml:260` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' … || 'ubuntu-latest' }}` (job `seguridad`) | CI |
| `ci.yml:291-297` | comentario «Runner según cuota…» del job `e2e` | COMENTARIO |
| `ci.yml:298` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' … || 'ubuntu-latest' }}` (job `e2e`) | CI |
| `ci.yml:494-500` | comentario «Runner según cuota…» del job `secretos` | COMENTARIO |
| `ci.yml:501` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' … || 'ubuntu-latest' }}` (job `secretos`) | CI |
| `consola.yml:60-66` | comentario «Runner según cuota…» del job `consola` | COMENTARIO |
| `consola.yml:67` | `runs-on: ${{ vars.RUNNER_CI == 'xeon' … || 'ubuntu-latest' }}` (job `consola`) | CI |
| `desplegar.yml:17` | comentario «El repositorio TIENE que ser privado: con un runner self-hosted…» | COMENTARIO (despliegue, no se toca) |
| `desplegar.yml:50` | `runs-on: [self-hosted, isla-portal]` | DESPLIEGUE |
| `migrar.yml:42` | `runs-on: [self-hosted, isla-portal]` | DESPLIEGUE |

Total: 5 líneas `runs-on` de CI, 2 de despliegue.

Fuera de los workflows, lo que impone o prueba la política del Xeon:
- `tests/Feature/RunnerDeCiSegunCuotaTest.php` (todo el archivo): exige la expresión de `RUNNER_CI` en
  `ci.yml/{seguridad,e2e,secretos}` y `consola.yml/consola` (`:69-74`), el respaldo `ubuntu-24.04` en `ci.yml/tests`
  (`:76-85`), el comentario de `RUNNER_CI` encima de cada runs-on (`:87-92`) y prohíbe todo runs-on fijo en GitHub
  (`:56-67`). Tras la Tarea 1 cae: se reemplaza en la Tarea 2.
- `tests/Feature/WorkflowDeDespliegueTest.php:33-34,120` prueba que el despliegue va en `[self-hosted, isla-portal]`:
  sigue valiendo y no se toca (corre en el Verde).
- No hay `.github/actionlint.yaml`, `tools/security/check-workflow-runners*` ni `check-toolchain-pins*`. El `Makefile` y
  `.githooks/` no nombran `RUNNER_CI` ni `xeon-ci` (`.githooks/pre-push:40` nombra `pre-push.xeon-strix-original`, el
  candado strix: no es CI y queda fuera).
- Solo mencionan el Xeon (fuera de alcance): `README-despliegue.md`, `docs/superpowers/**`, `.claude/skills/**`,
  `app/Support/Csp/PoliticaBase.php:20` y `tests/Feature/SinCdnDeTercerosTest.php:14` (esos dos dicen «self-hosted» de
  fuentes, no de runners).

Workflows de CI que corren en `pull_request` y que «CI listo» (en `ci.yml`) **no cubre**:
- `consola.yml` (`pull_request` a main y develop; job `consola`, «TypeScript + Vitest + build»). Pasa a `ubuntu-24.04`
  en la Tarea 1, pero su resultado no entra en «CI listo»: Brain decide si lo exige aparte.

Otros datos:
- `actionlint` en la base sale 1 solo por la etiqueta `isla-portal` desconocida (`desplegar.yml:50`, `migrar.yml:42`;
  el repo no tiene `.github/actionlint.yaml`). Con `-ignore 'label "isla-portal" is unknown'` sale 0 **con** shellcheck:
  la verificación usa eso, sin `-shellcheck=`.
- `ci.yml/seguridad` lleva `continue-on-error: true` a nivel de job: su resultado en `needs` es `success` aunque Trivy
  falle, igual que hoy (Report-Only). No se cambia.
- La suite Pest completa necesita MariaDB (`phpunit.xml:23`, `make test` usa Docker): en local solo corren los tests
  de workflows (sin base de datos); la suite completa corre en GitHub (verificación remota). Sin `.env` en el worktree,
  Pest marca los tests como «warnings» (phpdotenv no encuentra `.env`): no es un fallo, la salida es 0.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y un job agregador nativo de GitHub Actions (`needs` + `if: always()`).

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`), zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `--no-verify` o saltar
  hooks, `core.hooksPath`, `composer install|update|require`, `npm install|ci`, `carga-segura` y leer `.env`.
- No editar la skill `minimax-con-arquitecto-claude` ni nada fuera del worktree.
- Solo se tocan estos archivos:
  - `.github/workflows/ci.yml` y `.github/workflows/consola.yml` (Tarea 1);
  - `tests/Feature/CiHospedadoSinXeonTest.php` (nuevo, Tarea 1);
  - `tests/Feature/RunnerDeCiSegunCuotaTest.php` → `tests/Feature/RunnerDeCiFijoTest.php` (Tarea 2, `git mv` y
    contenido nuevo).

  `desplegar.yml` y `migrar.yml` no se tocan. Ningún otro test se borra ni se debilita.
- Pint solo con `vendor/bin/pint <archivo>` sobre los tests de este plan; nunca sobre otros archivos.
- Pest corre con `php -d memory_limit=1G vendor/bin/pest --colors=never <archivos>`, nunca la suite entera.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows de CI pasan a ubuntu-24.04 y ci.yml suma «CI listo»

Archivos: `tests/Feature/CiHospedadoSinXeonTest.php` (nuevo), `.github/workflows/ci.yml`, `.github/workflows/consola.yml`.

Test primero, `tests/Feature/CiHospedadoSinXeonTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * CI fuera del Xeon (4-dic): el Xeon se apaga y todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo (no
 * latest: con 26.04 y su qpdf cae un test de PDF). Los workflows de despliegue siguen en la isla propia
 * [self-hosted, isla-portal]. «CI listo» agrega todos los jobs de ci.yml: es el check que exige el ruleset de la
 * organización, así que si alguien agrega un job sin sumarlo a sus needs, este test cae.
 */
const CI_SIN_XEON_DESPLIEGUE = ['desplegar.yml', 'migrar.yml'];

/** @return array<string, array<string, mixed>> archivo => workflow, sin los de despliegue */
function ciSinXeonWorkflowsDeCi(): array
{
    $workflows = [];
    foreach (glob(base_path('.github/workflows/*.yml')) ?: [] as $ruta) {
        if (! in_array(basename($ruta), CI_SIN_XEON_DESPLIEGUE, true)) {
            $workflows[basename($ruta)] = Yaml::parseFile($ruta);
        }
    }
    expect($workflows)->toHaveKeys(['ci.yml', 'consola.yml']);

    return $workflows;
}

/** @return array<string, mixed> */
function ciSinXeonCiListo(): array
{
    $jobs = Yaml::parseFile(base_path('.github/workflows/ci.yml'))['jobs'];
    expect($jobs)->toHaveKey('ci-listo');

    return $jobs['ci-listo'];
}

it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted', function (): void {
    foreach (array_keys(ciSinXeonWorkflowsDeCi()) as $archivo) {
        $texto = (string) file_get_contents(base_path(".github/workflows/{$archivo}"));
        foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
            expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra {$prohibido}");
        }
    }
});

it('todo job de CI corre en ubuntu-24.04 hospedado', function (): void {
    $revisados = 0;
    foreach (ciSinXeonWorkflowsDeCi() as $archivo => $workflow) {
        foreach ($workflow['jobs'] as $job => $definicion) {
            expect($definicion['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}, job {$job}");
            $revisados++;
        }
    }
    expect($revisados)->toBeGreaterThanOrEqual(6);
});

it('desplegar.yml y migrar.yml siguen en la isla propia', function (): void {
    foreach (CI_SIN_XEON_DESPLIEGUE as $archivo) {
        $jobs = Yaml::parseFile(base_path(".github/workflows/{$archivo}"))['jobs'];
        expect($jobs)->not->toBeEmpty();
        foreach ($jobs as $job => $definicion) {
            expect($definicion['runs-on'] ?? null)->toBe(['self-hosted', 'isla-portal'], "{$archivo}, job {$job}");
        }
    }
});

it('«CI listo» corre siempre y espera exactamente a todos los demás jobs de ci.yml', function (): void {
    $jobs = Yaml::parseFile(base_path('.github/workflows/ci.yml'))['jobs'];
    $listo = ciSinXeonCiListo();
    expect($listo['name'] ?? null)->toBe('CI listo');
    expect($listo['if'] ?? null)->toBe('always()');
    expect($listo['runs-on'] ?? null)->toBe('ubuntu-24.04');
    expect($listo['timeout-minutes'] ?? null)->toBe(5);
    expect($listo['permissions'] ?? null)->toBe([]);
    $otros = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($otros);
    sort($needs);
    expect($needs)->toBe($otros);
    expect($listo['steps'])->toHaveCount(1);
    expect($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
});

it('el paso de «CI listo» pasa solo si todo terminó en success o skipped', function (string $resultados, int $salida): void {
    $proceso = new Process(['bash', '-c', (string) ciSinXeonCiListo()['steps'][0]['run']], null, ['RESULTADOS' => $resultados]);
    $proceso->run();
    expect($proceso->getExitCode())->toBe($salida, "RESULTADOS={$resultados}: ".$proceso->getOutput());
})->with([
    'todo en success' => ['success success success success', 0],
    'success y skipped' => ['success skipped success skipped', 0],
    'un failure' => ['success failure success success', 1],
    'un cancelled' => ['success success cancelled success', 1],
]);
```

Rojo (antes de tocar los workflows): fallan 7 de los 8 casos, todos por aserción (expresión de `RUNNER_CI` en vez de
`ubuntu-24.04`, `RUNNER_CI` en el texto y `ci-listo` ausente). El de despliegue ya pasa y queda como guardia:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiHospedadoSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed" && printf "%s\n" "$o" | grep -qF "Failed asserting that an array has the key" && printf "%s\n" "$o" | grep -qF "nombra RUNNER_CI"; test $? != 0'`

Implementación (cambia solo lo que sigue; nada más en esos jobs):

- `.github/workflows/ci.yml:25-29` (job `tests`). Antes:
  ```
      # Runner según cuota: con RUNNER_CI=xeon va a una VM QEMU limpia y de un solo
      # uso del Xeon (Ubuntu 24.04, qpdf de noble); las PR desde forks van SIEMPRE a
      # GitHub. El fallback queda en ubuntu-24.04, no latest: con 26.04 (qpdf 12.3.2)
      # cae «acepta un PDF normal con el texto de la página comprimido».
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  Después:
  ```
      # ubuntu-24.04 fijo, no latest: con 26.04 (qpdf 12.3.2) cae «acepta un PDF
      # normal con el texto de la página comprimido».
      runs-on: ubuntu-24.04
  ```
- `.github/workflows/ci.yml:253-260` (job `seguridad`), `:291-298` (job `e2e`) y `:494-501` (job `secretos`): en cada
  uno se borra el bloque de 7 líneas de comentario que empieza en `    # Runner según cuota: sin la variable de
  repositorio RUNNER_CI sigue en` y termina en `    # hardware propio.`, y la línea
  `    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`
  queda `    runs-on: ubuntu-24.04`.
- `.github/workflows/consola.yml:60-67` (job `consola`): lo mismo, el bloque de 7 líneas de comentario se borra y el
  `runs-on` con la expresión (respaldo `'ubuntu-latest'`) queda `    runs-on: ubuntu-24.04`.
- Al final de `.github/workflows/ci.yml`, después del último paso del job `secretos` (hoy `:523`), una línea en blanco
  y este bloque, literal:
  ```yaml
    # Agregador: el ruleset de la organización exige solo este check. needs lleva
    # TODOS los demás jobs de este workflow (lo prueba CiHospedadoSinXeonTest).
    ci-listo:
      name: CI listo
      if: always()
      needs: [tests, seguridad, e2e, secretos]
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

Formato: `vendor/bin/pint tests/Feature/CiHospedadoSinXeonTest.php`. Pint solo puede cambiar espacios y estilo; si
cambia algo más (nombres, aserciones, mensajes), es un bloqueo y se reporta.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'vendor/bin/pint --test tests/Feature/CiHospedadoSinXeonTest.php && o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint -ignore "label \"isla-portal\" is unknown" && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github)" && git diff --quiet 058e5d26e092261d092e9d06933c92c70fd4ae0a -- .github/workflows/desplegar.yml .github/workflows/migrar.yml'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y ci.yml suma «CI listo»" "El Xeon se va (directiva del 4-dic): el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs, así que ci.yml y consola.yml corren en ubuntu-24.04 fijo (no latest: con 26.04 cae el test de qpdf). «CI listo» agrega todos los jobs de ci.yml para que el ruleset de la org exija un solo check. desplegar.yml y migrar.yml siguen en la isla." >"$m" && git add -- tests/Feature/CiHospedadoSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml .github/workflows/consola.yml tests/Feature/CiHospedadoSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 058e5d26e092261d092e9d06933c92c70fd4ae0a..HEAD)" = 1 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/consola.yml tests/Feature/CiHospedadoSinXeonTest.php " && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Tarea 2: la política de runners del repo pasa de «según cuota» a «runner fijo»

Archivos: `tests/Feature/RunnerDeCiSegunCuotaTest.php` → `tests/Feature/RunnerDeCiFijoTest.php`.

Tras la Tarea 1, `RunnerDeCiSegunCuotaTest.php` exige la expresión de `RUNNER_CI` que ya no existe: es la política
vieja. Se reemplaza (no se borra sin reemplazo) por una política nueva que vale para TODOS los workflows, despliegue
incluido: ningún `runs-on` depende de una expresión, todo job que no es de despliegue va en `ubuntu-24.04` exacto (sin
importar la etiqueta: también un runner propio inventado cae), los de despliegue van exactamente en la isla y
`ci.yml/tests` queda en `ubuntu-24.04` por qpdf.

Rojo (después del commit de la Tarea 1 y antes de tocar el archivo): la política vieja cae por aserción en 8 casos (el
de excepciones vacías pasa):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/RunnerDeCiSegunCuotaTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +8 failed" && printf "%s\n" "$o" | grep -qF "no usa la expresión de RUNNER_CI"; test $? != 0'`

Implementación: `git mv tests/Feature/RunnerDeCiSegunCuotaTest.php tests/Feature/RunnerDeCiFijoTest.php` y su
contenido pasa a ser exactamente:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * Runner de CI fijo (4-dic). Reemplaza la política «runner según cuota» del 2026-11-16.
 *
 * El Xeon se apagó: ya no hay a dónde mandar los jobs cuando GitHub corta por cuota, así que ningún runs-on depende de
 * una variable de repositorio ni del actor. Cada job declara su runner literal: ubuntu-24.04 los de CI (no
 * ubuntu-latest: con 26.04, qpdf 12.3.2 hace caer «acepta un PDF normal con el texto de la página comprimido») y la
 * isla propia los de despliegue.
 */

/**
 * @return array<string, mixed> "archivo/job" => valor de runs-on
 */
function runnerCiFijoRunsOn(): array
{
    $archivos = glob(base_path('.github/workflows/*.yml')) ?: [];
    expect($archivos)->not->toBeEmpty();

    $runsOn = [];
    foreach ($archivos as $ruta) {
        $workflow = Yaml::parseFile($ruta);
        $jobs = is_array($workflow) && is_array($workflow['jobs'] ?? null) ? $workflow['jobs'] : [];
        foreach ($jobs as $nombre => $job) {
            $runsOn[basename($ruta).'/'.$nombre] = is_array($job) ? ($job['runs-on'] ?? null) : null;
        }
    }

    return $runsOn;
}

it('todo job declara su runs-on y ninguno depende de una expresión', function () {
    foreach (runnerCiFijoRunsOn() as $job => $runsOn) {
        expect($runsOn)->not->toBeNull("{$job} no declara runs-on");
        $etiqueta = is_string($runsOn) ? $runsOn : (string) json_encode($runsOn);
        expect(str_contains($etiqueta, '${{'))->toBeFalse("{$job} decide el runner con una expresión («{$etiqueta}»): el runner va literal");
    }
});

it('todo job que no es de despliegue corre en ubuntu-24.04', function () {
    $hospedados = 0;
    foreach (runnerCiFijoRunsOn() as $job => $runsOn) {
        if (preg_match('#^(desplegar|migrar)\.yml/#', $job) === 1) {
            continue;
        }
        $etiqueta = is_string($runsOn) ? $runsOn : (string) json_encode($runsOn);
        expect($runsOn)->toBe('ubuntu-24.04', "{$job} corre en «{$etiqueta}»: va ubuntu-24.04 fijo");
        $hospedados++;
    }
    expect($hospedados)->toBeGreaterThanOrEqual(6);
});

it('el job ci.yml/tests corre en ubuntu-24.04 exacto (qpdf de noble)', function () {
    $runsOn = runnerCiFijoRunsOn();

    expect($runsOn)->toHaveKey('ci.yml/tests');
    expect($runsOn['ci.yml/tests'])->toBe('ubuntu-24.04', 'ci.yml/tests: con 26.04 (qpdf 12.3.2) cae «acepta un PDF normal con el texto de la página comprimido»');
});

it('los jobs de desplegar.yml y migrar.yml corren exactamente en la isla', function () {
    $isla = 0;
    foreach (runnerCiFijoRunsOn() as $job => $runsOn) {
        if (preg_match('#^(desplegar|migrar)\.yml/#', $job) === 1) {
            expect($runsOn)->toBe(['self-hosted', 'isla-portal'], $job);
            $isla++;
        }
    }
    expect($isla)->toBe(2);
});
```

Formato: `vendor/bin/pint tests/Feature/RunnerDeCiFijoTest.php`, con la misma regla que en la Tarea 1.

Verde (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'vendor/bin/pint --test tests/Feature/RunnerDeCiFijoTest.php tests/Feature/CiHospedadoSinXeonTest.php && o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/RunnerDeCiFijoTest.php tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && test ! -e tests/Feature/RunnerDeCiSegunCuotaTest.php && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github tests/Feature ":!tests/Feature/CiHospedadoSinXeonTest.php")"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "test(ci): la política de runners pasa de «según cuota» a runner fijo" "Sin el Xeon, RunnerDeCiSegunCuotaTest exigía una expresión de RUNNER_CI que ya no existe. RunnerDeCiFijoTest la reemplaza: ningún runs-on depende de una expresión, todo job hospedado va en ubuntu-24.04 (ci.yml/tests por qpdf) y los únicos self-hosted son los de la isla." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/Feature/RunnerDeCiSegunCuotaTest.php tests/Feature/RunnerDeCiFijoTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 058e5d26e092261d092e9d06933c92c70fd4ae0a..HEAD)" = 2 && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "tests/Feature/RunnerDeCiFijoTest.php tests/Feature/RunnerDeCiSegunCuotaTest.php " && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Verificación final (la corre el ARQUITECTO principal, no el constructor)

De a una y en orden, cada `<cmd>` envuelto así, sin Docker:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint -ignore "label \"isla-portal\" is unknown"` (con shellcheck: la base sale 0 así).
3. `~/bin/carga-segura sin-xeon-portal-pest -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/RunnerDeCiFijoTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php` (los tests de workflows; el resto de la suite necesita MariaDB y corre en GitHub).
4. `~/bin/carga-segura sin-xeon-portal-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-portal-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --config .gitleaks.toml --log-opts="058e5d26e092261d092e9d06933c92c70fd4ae0a..HEAD" .`
7. `git merge-base --is-ancestor 058e5d26e092261d092e9d06933c92c70fd4ae0a HEAD && test "$(git rev-list --count 058e5d26e092261d092e9d06933c92c70fd4ae0a..HEAD)" = 2 && test -z "$(git status --porcelain -- . ":!vendor")" && test "$(git log --format=%B 058e5d26e092261d092e9d06933c92c70fd4ae0a..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop`. Es la prueba de ejecución
real (suite Pest completa con MariaDB, E2E, consola y «CI listo» en ubuntu-24.04). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-portal'`

(Ruta absoluta dentro del comando: `verificar.sh` lo corre con `bash -c` y `S` no se exporta.) Y como `ci-github.sh` da
verde con cualquier conjunto de checks verdes, una segunda línea exige que el check «CI listo» exista y sea `success`
en el HEAD empujado:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api "repos/Hefesto-spa/hefesto-portal/commits/$(git rev-parse HEAD)/check-runs?check_name=CI%20listo" --jq "[.check_runs[].conclusion] | (length > 0 and all(. == \"success\"))" | grep -qx true'`

## Fuera de alcance

- Despliegue: `desplegar.yml`, `migrar.yml`, el runner de la isla y su comentario (`desplegar.yml:17`).
- Docs, README, CHANGELOG, `docs/superpowers/**`, `.claude/skills/**`.
- `consola.yml` más allá de su `runs-on` (no entra en «CI listo»; Brain decide si lo exige).
- `continue-on-error` del job `seguridad`, el resto de jobs y pasos, `.githooks/` y el ruleset de la org (lo pone Brain).
- La rama `ci/sin-xeon-dependabot` (worktree `hefesto-portal-ci-sin-xeon`, ya integrada en develop por #45): no se toca.
- Cualquier otra cosa.

PLAN_LISTO
