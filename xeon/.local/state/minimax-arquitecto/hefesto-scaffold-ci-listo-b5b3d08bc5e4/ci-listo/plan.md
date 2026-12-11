# Plan: ci-listo (hefesto-scaffold): job agregador «CI listo» en el ci.yml reutilizable

Entidad: **Hefesto** (org `Hefesto-spa`). Zona: **no sensible** por decisión del coordinador (solo agrega un job sin
secretos ni checkout). Directiva de Brain (4-dic): el ruleset de la org exigirá un único check, «CI listo».
- Repo: `Hefesto-spa/hefesto-scaffold`, checkout `/home/cesar/Dev/personal/hefesto-scaffold`.
- Rama: `ci/ci-listo`, creada desde `origin/feature/ci-rapido`.
- Worktree: `/home/cesar/ai-worktrees/hefesto-scaffold-ci-listo` (vendor por hardlinks desde
  `/home/cesar/ai-worktrees/hefesto-scaffold-ci-rapido/vendor`, `cmp` de `composer.lock` idéntico).
- Base (SHA completo): `adbc1927bcde71197877fe742552dfc818f101fa` (cabeza de `feature/ci-rapido`, PR #231 sin fusionar).
- Rama destino del PR: `feature/ci-rapido` (PR apilado). Cuando #231 se fusione, el PR se redirige a `develop`.

## Datos de cliente: no

## Diagnóstico (base adbc1927)

- **El Xeon ya no está en el CI del scaffold.** El PR #231 dejó todo el CI en `ubuntu-24.04` y lo prueba
  `tests/Generador/CiHospedadoSinXeonTest.php` (sin `RUNNER_CI` ni `xeon-ci` en workflows, `tests/Generador/*.php`,
  `.github/actionlint.yaml` y `tools/security/check-toolchain-pins.test.sh`). Este plan no toca nada de eso.
- **Clasificación de `runs-on` / `self-hosted` en `.github/workflows/*` (relevante a este plan):**
  - CI, `ci.yml`: `:34` (estatico), `:109` (tests), `:282` (seguridad), `:314` (e2e), `:533` (secretos), todos
    `runs-on: ubuntu-24.04`. Los otros 13 workflows de CI también están en `ubuntu-24.04` (lo prueba
    `CiDelNucleoTest.php:61-66` y `CiHospedadoSinXeonTest.php`).
  - DESPLIEGUE (no se toca): `desplegar.yml:55` y `migrar.yml:45`, `runs-on: [self-hosted, isla-hefestoscaffold]`; la
    etiqueta se declara en `.github/actionlint.yaml:2`. Su contrato lo prueba `tests/Feature/WorkflowDeDespliegueTest.php:29-37`.
  - COMENTARIO: `desplegar.yml:17` (explica por qué el repo es privado).
- **Falta el agregador.** `ci.yml` (`:31-560`) tiene 5 jobs en paralelo sin `needs`: `estatico`, `tests`, `seguridad`,
  `e2e`, `secretos`. No hay un job que resuma el resultado, así que el ruleset tendría que nombrar 5 checks. Las apps
  llaman a `ci.yml` con `workflow_call` (`ci.yml:9-13`): el job nuevo lo heredan sin tocar sus llamadores.
- **La aserción del CI rápido que choca.** `tests/Generador/CiReutilizableTest.php:87-94` exige que los jobs sean
  exactamente `['estatico', 'tests', 'seguridad', 'e2e', 'secretos']` (`:89`) y que ninguno tenga `needs` (`:91`). Se
  actualiza de forma explícita en la Tarea 1 (abajo, el texto exacto) y se prueba en el Rojo (cae) y en el Verde (pasa).
- **Otros tests que leen `ci.yml` y que el job nuevo respeta** (todos corren en el Verde):
  - `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php:120-127`: todo job con `timeout-minutes` (va `5`);
  - `tests/Generador/CiDelNucleoTest.php:61-66`: todo job en `ubuntu-24.04`;
  - `CiReutilizableTest.php:105-116`: 5 checkouts con `persist-credentials: false` (el job nuevo no hace checkout);
  - `CiReutilizableTest.php:118-121`: 3 apariciones de `secrets.COMPOSER_GH_TOKEN` y de `COMPOSER_AUTH` (el job nuevo no
    las nombra, ni en comentarios);
  - `tests/Feature/PuertaDeAccesibilidadCiTest.php:18-40` busca desde `\n  e2e:\n`; el job nuevo va al final, después
    de `secretos`;
  - `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php:78` (comentarios cerca de `advisories`: el job nuevo no
    los menciona); `tests/Generador/MotorPostgresTest.php` y `tools/aplicar-motor-db.php:262-290` reemplazan bloques
    anclados en `tests`/`e2e`, que no cambian.
  - `CiHospedadoSinXeonTest.php:35-48` lee todos los `tests/Generador/*.php`: el test nuevo **no puede** contener los
    literales `RUNNER_CI` ni `xeon-ci`.
- **actionlint en la base:** `actionlint -shellcheck=` sale 0; `actionlint` con shellcheck sale 1 por el aviso previo
  SC2016 en `ci.yml:245` (`php -r '…'`), ajeno a este plan. El bloque nuevo no agrega avisos de shellcheck (ensayado:
  0 avisos en `ci.yml:561-582`). La verificación usa `actionlint -shellcheck=`.
- **Workflows de CI en `pull_request` que «CI listo» NO cubre** (no se tocan; Brain debe saberlo): `base-images.yml`,
  `contratos-node.yml`, `core-rs.yml`, `core-wasm.yml`, `data-py.yml`, `esquemas-ui.yml`, `gateway-go.yml`,
  `gateway-imagen.yml`, `integracion-nucleo.yml` y `motor-declarativo.yml` (con filtro `paths`), y `generador.yml`,
  `preview.yml` y `supply-chain.yml` (en todo PR a main/develop).
- **Nombre del check en las apps.** En el scaffold el check se llama `CI listo`. En una app que llama a `ci.yml` desde
  un job `ci`, GitHub lo publica como `<nombre del job llamador> / CI listo`: el ruleset de la org debe exigir ese
  contexto en las apps (aviso para Brain, fuera del constructor).
- **Cancelación.** `ci.yml:23-27` cancela la corrida anterior del mismo PR. Con `if: always()`, «CI listo» de la
  corrida cancelada termina en rojo; la corrida nueva es la que decide. Es el comportamiento buscado (nunca verde con
  jobs cancelados).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un job de configuración de CI (agregador nativo con `needs` + `if: always()`), sin
  código de aplicación.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`, `checkout`
  de rama o de archivos, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o cualquier forma de saltar hooks, `core.hooksPath`, `composer install|update|require`, `npm install|ci`,
  `carga-segura`, leer archivos de entorno (`.env*`) y editar la skill `minimax-con-arquitecto-claude`.
- Solo se tocan estos tres archivos: `.github/workflows/ci.yml`, `tests/Generador/CiReutilizableTest.php` (solo las
  líneas 87-91 indicadas) y `tests/Generador/CiListoTest.php` (nuevo). Ningún otro.
- No se borra ni se debilita ninguna otra aserción existente.
- Pest corre con `php -d memory_limit=1G vendor/bin/pest --colors=never` sobre archivos concretos, nunca la suite entera.
  Los avisos `! … .env: Failed to open stream` son del entorno sin `.env` (el test pasa igual) y no se "arreglan".
- Mensajes de commit en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita a mano.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: job «CI listo» en ci.yml, con su test

Archivos: `tests/Generador/CiListoTest.php` (nuevo), `tests/Generador/CiReutilizableTest.php:87-91`,
`.github/workflows/ci.yml` (al final, tras la línea 560).

**Paso 1, test primero.** Crear `tests/Generador/CiListoTest.php` con exactamente este contenido (nowdoc para todo
`${{`):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * «CI listo» (4-dic): el ruleset de Hefesto-spa exige un solo check por repo. El job agregador de ci.yml espera a todos
 * los demás jobs, corre siempre (también si alguno falló o se canceló) y falla si alguno no terminó en success ni en
 * skipped. Las apps lo heredan al llamar a ci.yml con workflow_call. La ausencia del Xeon la prueba
 * CiHospedadoSinXeonTest; la isla (desplegar y migrar), WorkflowDeDespliegueTest.
 */
const CI_LISTO_RESULTADOS = <<<'GH'
${{ join(needs.*.result, ' ') }}
GH;

const CI_LISTO_RUN = <<<'SH'
for r in $RESULTADOS; do
  case "$r" in
    success|skipped) ;;
    *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
  esac
done
SH;

/** @return array<string, mixed> */
function ciListoJobs(): array
{
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow['jobs'];
}

it('ci.yml termina con el job «CI listo», que corre siempre y espera exactamente a todos los demás jobs', function (): void {
    $jobs = ciListoJobs();
    expect(array_key_exists('ci-listo', $jobs))->toBeTrue('ci.yml no tiene el job ci-listo');
    expect(array_key_last($jobs))->toBe('ci-listo');
    $listo = $jobs['ci-listo'];
    $demas = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    expect($demas)->toHaveCount(5);
    expect($listo['name'] ?? null)->toBe('CI listo');
    expect($listo['if'] ?? null)->toBe('always()');
    expect($listo['needs'] ?? null)->toBe($demas, 'needs debe nombrar a todos los demás jobs de ci.yml, en su orden');
    expect($listo['runs-on'] ?? null)->toBe('ubuntu-24.04');
    expect($listo['timeout-minutes'] ?? null)->toBe(5);
    expect($listo['permissions'] ?? null)->toBe([]);
    expect(array_keys($listo))->toBe(['name', 'if', 'needs', 'runs-on', 'timeout-minutes', 'permissions', 'steps']);
});

it('el paso de «CI listo» recibe los resultados de needs por env y no hace checkout ni usa acciones', function (): void {
    $pasos = array_values(ciListoJobs()['ci-listo']['steps'] ?? []);
    expect($pasos)->toHaveCount(1);
    expect(array_keys($pasos[0]))->toBe(['name', 'env', 'run']);
    expect($pasos[0]['name'])->toBe('Todos los jobs de CI terminaron en success o skipped');
    expect($pasos[0]['env'])->toBe(['RESULTADOS' => CI_LISTO_RESULTADOS]);
    expect(rtrim((string) $pasos[0]['run']))->toBe(rtrim(CI_LISTO_RUN));
});

it('el paso de «CI listo» pasa con success y skipped, y falla con cualquier otro resultado', function (string $resultados, bool $pasa): void {
    $pasos = array_values(ciListoJobs()['ci-listo']['steps'] ?? []);
    expect($pasos)->toHaveCount(1);
    // El mismo intérprete que usa GitHub para `run:` en Linux.
    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', (string) $pasos[0]['run']], null, ['RESULTADOS' => $resultados]);
    $proceso->run();
    expect($proceso->isSuccessful())->toBe($pasa, $proceso->getOutput().$proceso->getErrorOutput());
    if (! $pasa) {
        expect($proceso->getOutput())->toContain('::error::un job de CI terminó en ');
    }
})->with([
    'todos success' => ['success success success success success', true],
    'success y skipped' => ['success skipped success skipped success', true],
    'uno failure' => ['success success failure success success', false],
    'uno cancelled' => ['success success success cancelled success', false],
    'el último failure' => ['success skipped success success failure', false],
]);

it('ningún job fuera de la isla corre en un runner self-hosted', function (): void {
    foreach (glob(base_path('.github/workflows/*.yml')) ?: [] as $ruta) {
        if (in_array(basename($ruta, '.yml'), ['desplegar', 'migrar'], true)) {
            continue;
        }
        foreach (Yaml::parseFile($ruta)['jobs'] ?? [] as $job => $definicion) {
            expect(in_array('self-hosted', (array) ($definicion['runs-on'] ?? []), true))->toBeFalse(basename($ruta).", job {$job}");
        }
    }
});
```

**Paso 2, actualizar la aserción del CI rápido** en `tests/Generador/CiReutilizableTest.php`. Las líneas 87-91 de la base:

```php
it('cinco jobs en paralelo, en ubuntu-24.04 y con tope de minutos; Pint, PHPStan y audit van aparte de Pest', function (): void {
    $jobs = ciRapidoWorkflow()['jobs'];
    expect(array_keys($jobs))->toBe(['estatico', 'tests', 'seguridad', 'e2e', 'secretos']);
    foreach ($jobs as $nombre => $job) {
        expect(array_key_exists('needs', $job))->toBeFalse("job {$nombre}: no espera a otro job");
```

quedan exactamente así (las líneas 92 en adelante no cambian):

```php
it('cinco jobs en paralelo y el agregador «CI listo», en ubuntu-24.04 y con tope de minutos; Pint, PHPStan y audit van aparte de Pest', function (): void {
    $jobs = ciRapidoWorkflow()['jobs'];
    expect(array_keys($jobs))->toBe(['estatico', 'tests', 'seguridad', 'e2e', 'secretos', 'ci-listo']);
    foreach ($jobs as $nombre => $job) {
        // Solo «CI listo» espera: su needs exacto lo prueba CiListoTest.
        expect(array_key_exists('needs', $job))->toBe($nombre === 'ci-listo', "job {$nombre}: solo ci-listo espera a otros jobs");
```

Los otros cinco jobs siguen sin `needs` (la aserción se mantiene para ellos) y `ci-listo` debe tenerlo.

Rojo (antes de tocar `ci.yml`): fallan por aserción 8 tests (7 de `CiListoTest`: el de estructura, el del paso y los 5
casos del dataset; y el de jobs de `CiReutilizableTest`); pasan 7 (6 de `CiReutilizableTest` y la guardia
self-hosted de `CiListoTest`, que ya se cumple en la base). Ensayado por el arquitecto: `Tests: 8 failed, 7 warnings`.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiListoTest.php tests/Generador/CiReutilizableTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +8 failed, 7 (passed|warnings)" && printf "%s\n" "$o" | grep -q "ci.yml no tiene el job ci-listo"; test $? != 0'`

**Paso 3, implementación** en `.github/workflows/ci.yml`. Después de la última línea de la base (`:560`,
`        run: gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD`), agregar una línea en blanco y
este bloque exacto, con 2 espacios de indentación de job (queda en `ci.yml:561-582`):

```yaml

  # Agregador para el ruleset de Hefesto-spa: el único check exigido. Espera a todos los demás jobs de este
  # workflow (si se agrega uno, va también en needs; CiListoTest lo exige) y falla si alguno no terminó en
  # success o skipped. Las apps lo heredan al llamar a este archivo con workflow_call.
  ci-listo:
    name: CI listo
    if: always()
    needs: [estatico, tests, seguridad, e2e, secretos]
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

Ninguna otra línea de `ci.yml` cambia (en particular, ningún `runs-on` existente: todos siguen `ubuntu-24.04`).

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiListoTest.php tests/Generador/CiReutilizableTest.php tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint -shellcheck= && bash tools/security/check-toolchain-pins.sh && bash tools/ci/probar-guardia-token.sh && bash tools/ci/probar-auth-composer.sh && git diff --quiet adbc1927bcde71197877fe742552dfc818f101fa -- .github/workflows/desplegar.yml .github/workflows/migrar.yml .github/actionlint.yaml && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- tests/Generador/CiListoTest.php)"'`

Ensayado por el arquitecto sobre la base con el cambio aplicado: Pest `Tests: 106 warnings (1239 assertions)`, sin
fallos; actionlint, check-toolchain-pins, probar-guardia-token y probar-auth-composer en 0.

Commit (una sola invocación de shell, literal):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: job «CI listo» que resume los resultados de ci.yml para el ruleset de la org" "Brain exigirá un solo check por repo en el ruleset de Hefesto-spa. «CI listo» espera a todos los demás jobs de ci.yml, corre siempre y falla si alguno no terminó en success o skipped. Las apps lo heredan al llamar a ci.yml con workflow_call. CiReutilizableTest deja de exigir cinco jobs sin needs: ahora son seis y solo el agregador espera." >"$m" && git add -- tests/Generador/CiListoTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/Generador/CiListoTest.php tests/Generador/CiReutilizableTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (un commit, tres archivos exactos, árbol limpio):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo 1 'test "$(git rev-list --count adbc1927bcde71197877fe742552dfc818f101fa..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: job «CI listo» que resume los resultados de ci.yml para el ruleset de la org" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Generador/CiListoTest.php tests/Generador/CiReutilizableTest.php " && test "$(git diff --numstat HEAD~1 HEAD -- .github/workflows/ci.yml tests/Generador/CiReutilizableTest.php | cut -f1,2 | tr "\t\n" ", ")" = "22,0 4,3 " && cmp -s <(git show adbc1927bcde71197877fe742552dfc818f101fa:.github/workflows/ci.yml) <(git show HEAD:.github/workflows/ci.yml | head -n 560) && cmp -s <(git show adbc1927bcde71197877fe742552dfc818f101fa:tests/Generador/CiReutilizableTest.php | sed 87,91d) <(git show HEAD:tests/Generador/CiReutilizableTest.php | sed 87,92d) && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Verificación final (la corre el ARQUITECTO, no el constructor; ningún comando usa Docker)

De a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v php && command -v gh && command -v jq && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint -shellcheck= && bash tools/security/check-toolchain-pins.sh && bash tools/security/check-toolchain-pins.test.sh && bash tools/ci/probar-guardia-token.sh && bash tools/ci/probar-auth-composer.sh`
3. `~/bin/carga-segura ci-listo-pest -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiListoTest.php tests/Generador/CiReutilizableTest.php tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Generador/MotorPostgresTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php`
4. `~/bin/carga-segura ci-listo-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura ci-listo-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="adbc1927bcde71197877fe742552dfc818f101fa..HEAD" .`
7. `git merge-base --is-ancestor adbc1927bcde71197877fe742552dfc818f101fa HEAD && test "$(git rev-list --count adbc1927bcde71197877fe742552dfc818f101fa..HEAD)" = 1 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain -- . ":!vendor")" && test "$(git log --format=%B adbc1927bcde71197877fe742552dfc818f101fa..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

La suite Pest completa, PHPStan nivel 8 y el E2E corren en GitHub. Remoto, que registra el ARQUITECTO tras empujar
`ci/ci-listo` y abrir el PR apilado sobre `feature/ci-rapido` (se redirige a `develop` cuando #231 se fusione). Además
de los cinco jobs, el run debe mostrar el check `CI listo` en verde. Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`

Y el check agregador, exigido por nombre, sobre la cabeza local (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" ci-listo final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; test "$(gh pr view ci/ci-listo -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && c="$(gh pr checks ci/ci-listo -R Hefesto-spa/hefesto-scaffold --json name,bucket,workflow)" && printf "%s\n" "$c" | jq -e "[.[] | select(.name == \"CI listo\" and .workflow == \"CI\")] | length == 1 and all(.bucket == \"pass\")"'`

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 7 puntos)

Veredicto literal en `.superpowers/minimax/ci-listo/critica-codex-20261204.md`.

1. `ci.yml:561-583` en vez de `:561-582`: **falsa**. El bloque son 22 líneas (1 en blanco, 3 de comentario, 18 del job);
   el ensayo dio `git diff --numstat` = `22 0` sobre 560 líneas de base: termina en `:582`.
2. El remoto no exige `CI listo`: **válida**. Se agrega un segundo comando remoto que exige con `gh pr checks` un único
   check `CI listo` del workflow `CI` en `pass`, sobre la cabeza local del PR. Los checks de otros workflows siguen
   en `ci-github.sh` a propósito (el PR no debe romper nada).
3. `$S` no llega al `bash -c` de `verificar.sh` (`verificar.sh:174`): **válida**. El remoto usa la ruta absoluta.
4. Precondición sin `gh` ni `jq`: **válida**, agregados.
5. El Alcance solo miraba nombres: **válida**. Ahora exige `numstat` exacto (`22,0` en `ci.yml`, `4,3` en
   `CiReutilizableTest.php`), las 560 primeras líneas de `ci.yml` idénticas a la base y `CiReutilizableTest.php` idéntico a la base fuera de
   las líneas 87-91 (87-92 tras el cambio). El contenido del bloque nuevo ya lo fija `CiListoTest`
   (claves exactas del job y del paso, `env` y `run` literales).
6. Falta integración con un fallo real: **se rechaza**. Provocar un fallo o una cancelación en el CI de GitHub exige
   un commit roto o cancelar a mano, fuera de lo que el constructor puede hacer. La semántica de `if: always()` con
   `needs` es de GitHub y documentada; el test fija la declaración y ejecuta el `run` real extraído del YAML con
   `bash -eo pipefail` (el mismo intérprete de Actions) sobre resultados simulados, que es lo que pide el brief.
7. Commit sin prefijo `S=`: **válida**, agregado.

Re-ensayo tras la respuesta (sobre el worktree, revertido después): Rojo sale 1 (rojo confirmado), Verde 0, la
precondición 0, y las comprobaciones de contenido del Alcance (`numstat`, `cmp` de `ci.yml` y de
`CiReutilizableTest.php`) pasan sobre el árbol sin commit; el conteo de commits y el asunto se comprueban recién con
el commit del constructor. El filtro `jq` del remoto se probó con el PR #231 (sale 1: aún no hay «CI listo») y con un
JSON sintético con «CI listo» en `pass` (sale 0).

## Fuera de alcance

- La isla: `desplegar.yml`, `migrar.yml` y `.github/actionlint.yaml`.
- Los otros 13 workflows de CI (no cubiertos por «CI listo»; listados en el diagnóstico) y cualquier cambio de `runs-on`.
- Los llamadores de las apps y el nombre del check en su ruleset (`<job llamador> / CI listo`): los ve Brain.
- El ruleset de la org, docs, CHANGELOG y `.superpowers/` salvo este plan.
- El aviso SC2016 previo en `ci.yml:245`.
- Cualquier otra cosa no listada en la Tarea 1.

PLAN_LISTO
