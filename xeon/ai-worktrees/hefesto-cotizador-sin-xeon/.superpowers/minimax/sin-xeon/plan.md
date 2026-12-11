# Plan: sin-xeon (hefesto-cotizador): todo el CI en ubuntu-24.04 hospedado y job agregador «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/hefesto-cotizador`. Directiva de Brain (4-dic): el Xeon
se va; todo job de CI pasa a GitHub hospedado y `ci.yml` cierra con «CI listo», el único check que exigirá el ruleset.
- Rama: `ci/sin-xeon`, creada desde `origin/develop`.
- Worktree: `/home/cesar/ai-worktrees/hefesto-cotizador-sin-xeon` (vendor copiado por hardlinks desde
  `hefesto-cotizador-deps-laravel`, mismo `composer.lock` que la base).
- Base de sellado: `02fa91921ed4394241a9c0d40295034e4e0f07e8`.
- Rama destino del PR: `develop`.
- Modelo: PR #231 de hefesto-scaffold (commit `89803bda`).

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 6 puntos)

Veredicto literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`.

1. **Válida, incorporada.** `verificar.sh:175` corre el comando con `bash -c` y `S=…;` no se exporta: dentro, `$S`
   quedaba vacío. El comando remoto pasa a empezar por `export S=…;` (el resto, literal como lo pide el brief).
   Los demás comandos no usan `$S` dentro de las comillas.
2. **Falsa.** El repo no tiene `presets/` (`find` sobre un árbol inexistente no devuelve nada); el comentario de
   `check-workflow-policy.sh:19-22` es herencia del scaffold. No hay workflows fuera de `.github/workflows`.
3. **Fuera de alcance, cubierta en parte.** La lista permitida `[self-hosted, isla-*]` es la de despliegue y no la
   cambia esta directiva. El Pest nuevo sí cierra el hueco para este repo: exige que los workflows sean exactamente los
   cuatro de CI más desplegar y migrar, que ningún workflow de CI nombre `self-hosted` y que desplegar y migrar queden
   byte a byte. Un workflow de CI nuevo en una isla rompe ese test.
4. **Fuera de alcance.** El ruleset de la org lo configura Brain; el plan solo garantiza el job «CI listo».
5. **Falsa para este plan.** El bloque de «CI listo» es el canónico de la directiva (success o skipped), igual en todos
   los repos. `skipped` es necesario: hay jobs con `if:` legítimos. Cambiarlo es decisión de Brain.
6. **Fuera de alcance, preexistente.** `ci.yml:399-407` descarga gitleaks sin checksum desde antes de este cambio; el
   plan no toca ese job salvo el `runs-on`. Queda anotado para Brain.

Reensayo tras la respuesta: los comandos de la Tarea 1, la Tarea 2 y la verificación final se volvieron a correr en un
worktree de ensayo sobre la base (rojos por la aserción, verdes en 0, commits y alcance en 0).

## Datos de cliente: no

## Diagnóstico (origin/develop 02fa9192)

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`.
Las líneas CI con el conmutador tienen todas este valor exacto (lo llamamos «el conmutador»):
`runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`

| Archivo:línea | Contenido | Clase |
|---|---|---|
| `.github/workflows/ci.yml:25` | job `tests`, el conmutador | CI |
| `.github/workflows/ci.yml:162` | job `seguridad`, el conmutador | CI |
| `.github/workflows/ci.yml:192` | job `e2e`, el conmutador | CI |
| `.github/workflows/ci.yml:392` | job `secretos`, el conmutador | CI |
| `.github/workflows/preview.yml:18` | job `build`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:20` | job `policy`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:36` | job `sbom`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:68` | job `provenance`, `runs-on: ubuntu-24.04` | CI (ya hospedado, no cambia) |
| `.github/workflows/supply-chain.yml:92` | job `cosign`, `runs-on: ubuntu-24.04` | CI (ya hospedado, no cambia) |
| `.github/workflows/astro-cloudflare-pages.yml:37` | job `build-and-deploy`, `runs-on: ubuntu-24.04` | CI (ya hospedado, no cambia) |
| `.github/workflows/desplegar.yml:17` | comentario «con un runner self-hosted…» | COMENTARIO (despliegue, no se toca) |
| `.github/workflows/desplegar.yml:55` | `runs-on: [self-hosted, isla-hefestocotizador]` | DESPLIEGUE |
| `.github/workflows/migrar.yml:45` | `runs-on: [self-hosted, isla-hefestocotizador]` | DESPLIEGUE |

Totales: 10 líneas `runs-on` de CI (7 con el conmutador, 3 ya en `ubuntu-24.04`), 2 de DESPLIEGUE, 1 COMENTARIO.
Los workflows de CI no tienen comentarios sobre el Xeon.

`ci.yml` (`on: workflow_dispatch, push a main, pull_request a main/develop`) tiene 4 jobs: `tests`, `seguridad`,
`e2e`, `secretos`. Ninguno usa `needs`. El archivo termina en la línea 414 (paso «Buscar credenciales en el historial»).

Workflows de CI que corren en `pull_request` y que «CI listo» **no cubre** (no se tocan salvo el `runs-on`):
- `preview.yml` (PR a main/develop): job `build`.
- `supply-chain.yml` (PR a main/develop): jobs `policy`, `sbom`, `provenance`, `cosign`.
- `astro-cloudflare-pages.yml` (PR a main/develop con filtro `paths` de `frontend-astro/**` y otros): job `build-and-deploy`.

Fuera de los workflows, lo que impone o prueba la política del Xeon:
- `tools/security/check-workflow-runners.sh:2-9,20-23,47-48,59`: la lista permitida incluye el conmutador
  (`canonica`). Con el Xeon apagado, el conmutador debe fallar. Lo llama `tools/security/check-workflow-policy.sh:58`,
  que corre en `supply-chain.yml` (job `policy`) y en `preview.yml`.
- `tools/security/check-workflow-runners.test.sh:36-37`: espera que el conmutador pase (`esperar 0`); 16 líneas
  esperan el texto `fuera de vars.RUNNER_CI`.
- `tools/security/check-workflow-policy.sh:57`: comentario «nada va al Xeon fuera de RUNNER_CI».
- `.github/actionlint.yaml`: solo etiquetas de isla (`isla-hefestoscaffold`, `isla-hefestocotizador`), sin
  `xeon-ci`. No cambia.
- `tools/security/check-toolchain-pins.test.sh:27-48,129,138`: ya usa `runs-on: ubuntu-24.04` literal en sus repos de
  juguete y el sed de `ubuntu-latest` ya es el de la forma fija. No cambia.
- `tests/Feature/WorkflowDeDespliegueTest.php:29-36`: exige `[self-hosted, isla-<slug>]` en desplegar y migrar.
  Sigue válido, no cambia.
- No hay Pest que exija el conmutador. `.githooks/pre-push:20` nombra `xeon-strix-original` (hook local, no CI): no se toca.
- Solo mencionan el Xeon y no se rompen: `docs/CI-CD-SUPPLY-CHAIN.md`, `README-despliegue.md`, `CHANGELOG.md`,
  `.superpowers/`. Fuera de alcance.

Línea base comprobada por el arquitecto en el worktree, sobre `02fa9192`: `actionlint` (con shellcheck) sale 0;
`check-workflow-policy.sh`, `check-workflow-runners.test.sh`, `check-toolchain-pins.sh` y su `.test.sh` salen 0;
`red-team-fuzzer`, `universal-pattern-detector --with-semgrep` y `gitleaks` salen 0. En GitHub, el último CI de
develop/PR está verde (CI, Supply chain y PR Preview del 4-dic, `fix/org-hefesto-spa`).

La suite Pest completa necesita base de datos (Docker): no corre en local. Los Pest de este plan leen solo YAML y
corren sin base (ensayado: 0 fallos).

## Patrones de diseño (Refactoring Guru)

**No.** Cambio de configuración de CI y de un script de política; no hay diseño de código que amerite un patrón.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`,
  `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o cualquier forma de saltar hooks, `core.hooksPath`, `composer install|update|require`,
  `npm install|ci`, `carga-segura`, editar la skill y leer archivos de entorno.
- Solo se tocan estos archivos, y nada más en ellos que lo indicado:
  - Tarea 1: `.github/workflows/ci.yml`, `.github/workflows/preview.yml`, `.github/workflows/supply-chain.yml` y el
    test nuevo `tests/Feature/CiSinXeonTest.php`;
  - Tarea 2: `tools/security/check-workflow-runners.sh`, `tools/security/check-workflow-runners.test.sh` y
    `tools/security/check-workflow-policy.sh` (solo la línea 57).
  `desplegar.yml`, `migrar.yml`, `astro-cloudflare-pages.yml` y `.github/actionlint.yaml` no se tocan.
- Pest corre con `php -d memory_limit=1G vendor/bin/pest --colors=never` sobre archivos concretos, nunca la suite entera.
- Mensajes de commit en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita, recorta ni renombra a mano.
- Todo comando de verificación lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Sin `## Docker permitido`: el constructor no usa Docker.

## Tarea 1: los workflows de CI corren en ubuntu-24.04 hospedado y ci.yml cierra con «CI listo»

Archivos: `tests/Feature/CiSinXeonTest.php` (nuevo), `.github/workflows/ci.yml`, `.github/workflows/preview.yml`,
`.github/workflows/supply-chain.yml`.

### Test primero

`tests/Feature/CiSinXeonTest.php`, con exactamente este contenido (las huellas son de la base 02fa9192, calculadas por
el arquitecto; no se recalculan):
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se apagó (4-dic-2026): todo el CI de Hefesto-spa corre en GitHub hospedado,
 * en ubuntu-24.04 fijo. El despliegue sigue en el runner propio de la isla del cotizador
 * y no cambia. El ruleset de la organización exige un solo check, «CI listo», que
 * agrega todos los jobs de ci.yml.
 */

/** Workflows de CI: corren en GitHub hospedado, sin RUNNER_CI ni runners propios. */
const CI_SIN_XEON_WORKFLOWS = ['astro-cloudflare-pages.yml', 'ci.yml', 'preview.yml', 'supply-chain.yml'];

/**
 * Huella de cada workflow de CI sin `runs-on` ni el job «ci-listo», tomada en la base
 * 02fa9192. Si cambia, el diff tocó algo más que el runner, los comentarios y el job nuevo.
 */
const CI_SIN_XEON_HUELLAS = [
    'astro-cloudflare-pages.yml' => '7139156c9a0809dfa6932845000e98b93f39dc80e7ea4975363c5783d7a10356',
    'ci.yml' => 'f2f3428d318ef351b10e4054af8af0fd976b45a6a964992aa3c64309ec879757',
    'preview.yml' => 'bf0e81fd946cfadc467eb1ea090906ca0a5ecc8a121f750dd921c53d2bf9cf30',
    'supply-chain.yml' => 'c2293590466bbf5958882cd028bd7d5d3167f7bdd913b455e8891f8db89b3c0a',
];

/** Despliegue en la isla: el archivo entero queda byte a byte como en la base 02fa9192. */
const CI_SIN_XEON_DESPLIEGUE = [
    'desplegar.yml' => ['job' => 'desplegar', 'sha256' => '2d7117774607e6f1c24087f92955226723a704aa78ede0c51b24ea825c30fd3d'],
    'migrar.yml' => ['job' => 'migrar', 'sha256' => '4f0ef99b7da8787d1fb61284cdea5271f1e2c1d3bc9ab665811949036e674088'],
];

function ciSinXeonWorkflow(string $archivo): array
{
    return Yaml::parseFile(base_path(".github/workflows/{$archivo}"));
}

function ciSinXeonPasoListo(): array
{
    $jobs = ciSinXeonWorkflow('ci.yml')['jobs'];

    expect($jobs)->toHaveKey('ci-listo');
    expect($jobs['ci-listo']['steps'] ?? [])->toHaveKey(0);

    return $jobs['ci-listo']['steps'][0];
}

function ciSinXeonCorrerPaso(string $resultados): int
{
    $proceso = new Process(
        ['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', (string) ciSinXeonPasoListo()['run']],
        null,
        ['RESULTADOS' => $resultados],
    );

    return $proceso->run();
}

it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted', function (string $archivo): void {
    $texto = (string) file_get_contents(base_path(".github/workflows/{$archivo}"));

    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} todavía nombra «{$prohibido}»");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('todo job de CI corre en ubuntu-24.04 hospedado', function (string $archivo): void {
    foreach (ciSinXeonWorkflow($archivo)['jobs'] as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}/{$nombre}");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('los workflows son exactamente los cuatro de CI más los dos de despliegue', function (): void {
    $archivos = array_map('basename', array_merge(
        glob(base_path('.github/workflows/*.yml')) ?: [],
        glob(base_path('.github/workflows/*.yaml')) ?: [],
    ));

    expect($archivos)->toEqualCanonicalizing([...CI_SIN_XEON_WORKFLOWS, ...array_keys(CI_SIN_XEON_DESPLIEGUE)]);
});

it('el cambio de runner no toca nada más de los workflows de CI', function (string $archivo): void {
    $workflow = ciSinXeonWorkflow($archivo);
    unset($workflow['jobs']['ci-listo']);

    foreach (array_keys($workflow['jobs']) as $nombre) {
        unset($workflow['jobs'][$nombre]['runs-on']);
    }

    $huella = hash('sha256', json_encode($workflow, JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE));

    expect($huella)->toBe(CI_SIN_XEON_HUELLAS[$archivo], "{$archivo} cambió fuera de runs-on y de «ci-listo»");
})->with(CI_SIN_XEON_WORKFLOWS);

it('el despliegue sigue en el runner de la isla, sin cambios', function (string $archivo): void {
    $esperado = CI_SIN_XEON_DESPLIEGUE[$archivo];

    expect(ciSinXeonWorkflow($archivo)['jobs'][$esperado['job']]['runs-on'] ?? null)->toBe(['self-hosted', 'isla-hefestocotizador'])
        ->and(hash_file('sha256', base_path(".github/workflows/{$archivo}")))->toBe($esperado['sha256'], "{$archivo} cambió");
})->with(array_keys(CI_SIN_XEON_DESPLIEGUE));

it('«CI listo» agrega todos los demás jobs de ci.yml y corre siempre', function (): void {
    $jobs = ciSinXeonWorkflow('ci.yml')['jobs'];

    expect($jobs)->toHaveKey('ci-listo');

    $listo = $jobs['ci-listo'];
    $demas = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);

    sort($demas);
    sort($needs);

    expect($demas)->toBe(['e2e', 'secretos', 'seguridad', 'tests'])
        ->and($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($needs)->toBe($demas)
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and(ciSinXeonPasoListo()['env']['RESULTADOS'] ?? null)->toBe("\${{ join(needs.*.result, ' ') }}");
});

it('el paso de «CI listo» pasa con success y skipped', function (string $resultados): void {
    expect(ciSinXeonCorrerPaso($resultados))->toBe(0, "falló con «{$resultados}»");
})->with(['success success success success', 'success skipped skipped success', 'skipped']);

it('el paso de «CI listo» falla con failure o cancelled', function (string $resultados): void {
    expect(ciSinXeonCorrerPaso($resultados))->not->toBe(0, "pasó con «{$resultados}»");
})->with(['success failure success success', 'success success cancelled success', 'failure', 'cancelled skipped']);
```

Rojo (antes de tocar nada más; fallan 14 tests y los otros 9 pasan, que en este entorno Pest informa como
`warnings` por avisos previos del repo, igual que `WorkflowDeDespliegueTest`):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +14 failed, 9 (warnings|passed)"; test $? != 0'`

### Implementación

1. En cada una de estas líneas, el conmutador (texto exacto en el Diagnóstico) se reemplaza por `ubuntu-24.04`.
   Antes: `    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`
   Después: `    runs-on: ubuntu-24.04`
   - `.github/workflows/ci.yml:25`, `:162`, `:192`, `:392`;
   - `.github/workflows/preview.yml:18`;
   - `.github/workflows/supply-chain.yml:20`, `:36`.
   Nada más cambia en esos jobs (el test de huellas lo comprueba).
2. Al final de `.github/workflows/ci.yml` (después de la línea 414, `run: gitleaks git . --no-banner --redact --config .gitleaks.toml`)
   se agrega exactamente este bloque, con una línea en blanco antes y dos espacios de sangría para el job:
```yaml
  # ────────────────────────────────────────────────────────────────────────────
  #  CI listo: el único check que exige el ruleset de la organización.
  #  Depende de TODOS los demás jobs de este workflow y falla si alguno no
  #  terminó en success o skipped. Un job nuevo va también a su `needs`.
  # ────────────────────────────────────────────────────────────────────────────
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
   El `needs` es exactamente `[tests, seguridad, e2e, secretos]`: los cuatro jobs del workflow.

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/NingunTestExigeUnWorkflowInexistenteTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-workflow-runners.test.sh && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github)" && test -z "$(git diff --name-only 02fa91921ed4394241a9c0d40295034e4e0f07e8 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml .github/workflows/astro-cloudflare-pages.yml .github/actionlint.yaml)"'`

### Commit (una sola invocación de shell, literal)

`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y cierra con «CI listo»" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, porque la política de pines rechaza una imagen que cambia sola. «CI listo» depende de todos los jobs de ci.yml para que el ruleset de la organización exija un solo check. La isla (desplegar y migrar) no cambia." >"$m" && git add -- tests/Feature/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Feature/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit, código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 02fa91921ed4394241a9c0d40295034e4e0f07e8..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y cierra con «CI listo»" && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Feature/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Tarea 2: la política de runners ya no admite el conmutador RUNNER_CI

Archivos: `tools/security/check-workflow-runners.test.sh` (primero), `tools/security/check-workflow-runners.sh`,
`tools/security/check-workflow-policy.sh:57`.

### Test primero

En `tools/security/check-workflow-runners.test.sh`:
- `:36-37` (el caso `canonica`): se agrega antes el comentario
  `# El conmutador RUNNER_CI del Xeon ya no está permitido: el Xeon se apagó (4-dic-2026).`, la línea `caso canonica …`
  queda igual y `esperar 0 'OK' "$tmp/canonica"` pasa a `esperar 1 'fuera de la lista permitida' "$tmp/canonica"`.
- Las 16 apariciones de `'fuera de vars.RUNNER_CI'` pasan a `'fuera de la lista permitida'`. Ninguna otra línea cambia
  (ningún caso se borra ni cambia de salida esperada, salvo `canonica`).

Rojo (falla justo en el caso `canonica`, que el script viejo todavía deja pasar):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(bash tools/security/check-workflow-runners.test.sh 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "canonica: se esperaba salida 1 y fue 0"; test $? != 0'`

### Implementación

Diff exacto de los dos scripts y del test (ensayado por el arquitecto; el del test es el del paso anterior):
```diff
diff --git a/tools/security/check-workflow-policy.sh b/tools/security/check-workflow-policy.sh
index 5b5582f..e527267 100755
--- a/tools/security/check-workflow-policy.sh
+++ b/tools/security/check-workflow-policy.sh
@@ -54,7 +54,7 @@ done < <(
         -path '*/.github/workflows/*' -print 2>/dev/null | sort
 )
 
-# Política de runners (César, 2-dic-2026): nada va al Xeon fuera de RUNNER_CI.
+# Política de runners (4-dic-2026): CI en ubuntu-24.04 hospedado; self-hosted solo la isla.
 if ! bash "$(dirname "${BASH_SOURCE[0]}")/check-workflow-runners.sh" "$root"; then
     failures=$((failures + 1))
 fi
diff --git a/tools/security/check-workflow-runners.sh b/tools/security/check-workflow-runners.sh
index ac08556..bdfaa36 100755
--- a/tools/security/check-workflow-runners.sh
+++ b/tools/security/check-workflow-runners.sh
@@ -1,12 +1,10 @@
 #!/usr/bin/env bash
-# Política de runners (César, 2-dic-2026): el CI/CD del Xeon está apagado y todo
-# corre en GitHub Actions hospedado. Un job solo puede pedir un runner propio del
-# Xeon con la expresión canónica, gobernada por vars.RUNNER_CI == 'xeon'. La regla
-# es una lista permitida incondicional: expresión canónica, ubuntu-24.04 o
-# [self-hosted, isla-*]; todo otro valor falla. Ningún
-# actor (dependabot incluido) tiene atajo al Xeon: las ejecuciones de dependabot
-# no reciben vars y caen a ubuntu-24.04. Los runners [self-hosted, isla-*] de
-# despliegue no son el Xeon y quedan permitidos.
+# Política de runners (4-dic-2026): el Xeon se apagó y todo el CI corre en GitHub
+# Actions hospedado, en ubuntu-24.04 fijo. La regla es una lista permitida
+# incondicional: ubuntu-24.04 o [self-hosted, isla-*]; todo otro valor falla,
+# también el conmutador RUNNER_CI que mandaba jobs al Xeon. Los runners
+# [self-hosted, isla-*] son los de despliegue (desplegar.yml y migrar.yml) y
+# quedan permitidos.
 set -euo pipefail
 
 root="${1:-$(git rev-parse --show-toplevel)}"
@@ -17,10 +15,6 @@ if [[ ! -d "$workflow_dir" ]]; then
     exit 1
 fi
 
-canonica=$(cat <<'EXPR'
-${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
-EXPR
-)
 isla='^\[self-hosted, isla-[a-z0-9-]+\]$'
 hospedado='ubuntu-24.04'
 # Cualquier línea que nombre runs-on (clave con comillas o espacio incluida) se revisa.
@@ -44,8 +38,8 @@ while IFS= read -r workflow; do
         elif [[ "$valor" == *"dependabot[bot]"* ]]; then
             printf 'FALLO: %s:%s runs-on manda a dependabot a un runner propio.\n' "$rel" "$n" >&2
             fallos=$((fallos + 1))
-        elif [[ "$valor" != "$canonica" && "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
-            printf "FALLO: %s:%s runs-on fuera de vars.RUNNER_CI == 'xeon' y de la lista permitida (expresión canónica, ubuntu-24.04, [self-hosted, isla-*]): %s\n" "$rel" "$n" "$valor" >&2
+        elif [[ "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
+            printf 'FALLO: %s:%s runs-on fuera de la lista permitida (ubuntu-24.04, [self-hosted, isla-*]): %s\n' "$rel" "$n" "$valor" >&2
             fallos=$((fallos + 1))
         fi
     done < <(grep -n -E '^[[:space:]]*[^#[:space:]].*runs-on|^[[:space:]]*runs-on' "$workflow" | grep -v -E '^[0-9]+:[[:space:]]*#' || true)
@@ -56,4 +50,4 @@ if (( fallos > 0 )); then
     exit 1
 fi
 
-printf 'Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.\n'
+printf 'Política de runners OK: todo el CI en ubuntu-24.04 hospedado y solo la isla en self-hosted.\n'
diff --git a/tools/security/check-workflow-runners.test.sh b/tools/security/check-workflow-runners.test.sh
index 57a3bda..47b0b30 100755
--- a/tools/security/check-workflow-runners.test.sh
+++ b/tools/security/check-workflow-runners.test.sh
@@ -33,20 +33,21 @@ caso() {
 # Los workflows reales del repositorio cumplen la política.
 esperar 0 'Política de runners OK' "$repo"
 
+# El conmutador RUNNER_CI del Xeon ya no está permitido: el Xeon se apagó (4-dic-2026).
 caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
-esperar 0 'OK' "$tmp/canonica"
+esperar 1 'fuera de la lista permitida' "$tmp/canonica"
 
 caso hospedado 'ubuntu-24.04'
 esperar 0 'OK' "$tmp/hospedado"
 
 caso ubuntu_2204 'ubuntu-22.04'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_2204"
+esperar 1 'fuera de la lista permitida' "$tmp/ubuntu_2204"
 
 caso ubuntu_arm 'ubuntu-24.04-arm'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_arm"
+esperar 1 'fuera de la lista permitida' "$tmp/ubuntu_arm"
 
 caso ubuntu_latest 'ubuntu-latest'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_latest"
+esperar 1 'fuera de la lista permitida' "$tmp/ubuntu_latest"
 
 caso isla '[self-hosted, isla-calify]'
 esperar 0 'OK' "$tmp/isla"
@@ -55,13 +56,13 @@ caso dependabot "\${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[b
 esperar 1 'dependabot' "$tmp/dependabot"
 
 caso otro_atajo "\${{ (vars.RUNNER_CI == 'xeon' || github.ref == 'refs/heads/main') && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/otro_atajo"
+esperar 1 'fuera de la lista permitida' "$tmp/otro_atajo"
 
 caso xeon_fijo '[self-hosted, xeon-ci]'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/xeon_fijo"
+esperar 1 'fuera de la lista permitida' "$tmp/xeon_fijo"
 
 caso self_hosted 'self-hosted'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/self_hosted"
+esperar 1 'fuera de la lista permitida' "$tmp/self_hosted"
 
 caso vacio ''
 esperar 1 'varias líneas' "$tmp/vacio"
@@ -83,39 +84,39 @@ esperar 1 'varias líneas' "$tmp/valor_en_otra_linea"
 
 # Cualquier valor fuera de la lista permitida falla, aunque no diga self-hosted ni xeon.
 caso custom_runner 'custom-runner'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/custom_runner"
+esperar 1 'fuera de la lista permitida' "$tmp/custom_runner"
 
 caso indirecto "\${{ inputs.runner }}"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/indirecto"
+esperar 1 'fuera de la lista permitida' "$tmp/indirecto"
 
 caso matriz "\${{ matrix.os }}"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/matriz"
+esperar 1 'fuera de la lista permitida' "$tmp/matriz"
 
 caso grupo '{ group: xeon-pool }'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/grupo"
+esperar 1 'fuera de la lista permitida' "$tmp/grupo"
 
 # Comillas sueltas o sin cerrar no pueden dejar pasar el valor.
 caso comilla_abierta "'ubuntu-24.04"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/comilla_abierta"
+esperar 1 'fuera de la lista permitida' "$tmp/comilla_abierta"
 
 caso comilla_doble_abierta '"[self-hosted, xeon-ci]'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/comilla_doble_abierta"
+esperar 1 'fuera de la lista permitida' "$tmp/comilla_doble_abierta"
 
 caso expresion_sin_cerrar "\${{ vars.RUNNER_CI == 'xeon' && 'ubuntu-24.04"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/expresion_sin_cerrar"
+esperar 1 'fuera de la lista permitida' "$tmp/expresion_sin_cerrar"
 
 caso comentario_final 'ubuntu-24.04 # [self-hosted, xeon-ci]'
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/comentario_final"
+esperar 1 'fuera de la lista permitida' "$tmp/comentario_final"
 
 # La clave entre comillas o con espacio antes de los dos puntos tampoco se escapa.
 mkdir -p "$tmp/clave_comillas/.github/workflows"
 printf 'on: push\njobs:\n  j:\n    "runs-on": [self-hosted, xeon-ci]\n    steps:\n      - run: "true"\n' \
     > "$tmp/clave_comillas/.github/workflows/w.yml"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/clave_comillas"
+esperar 1 'fuera de la lista permitida' "$tmp/clave_comillas"
 
 mkdir -p "$tmp/clave_espacio/.github/workflows"
 printf 'on: push\njobs:\n  j:\n    runs-on : custom-runner\n    steps:\n      - run: "true"\n' \
     > "$tmp/clave_espacio/.github/workflows/w.yml"
-esperar 1 'fuera de vars.RUNNER_CI' "$tmp/clave_espacio"
+esperar 1 'fuera de la lista permitida' "$tmp/clave_espacio"
 
 printf 'check-workflow-runners.test.sh: OK\n'
```
La regla de `dependabot[bot]`, la de varias líneas y la de forma no reconocida no cambian.

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh tools/security/check-workflow-policy.sh && ! grep -nE "canonica|vars\.RUNNER_CI" tools/security/check-workflow-runners.sh && ! grep -nF "fuera de vars.RUNNER_CI" tools/security/check-workflow-runners.test.sh && o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed"'`

### Commit (literal)

`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: la política de runners rechaza el conmutador RUNNER_CI del Xeon" "Con el Xeon apagado, la lista permitida de runs-on queda en ubuntu-24.04 y [self-hosted, isla-*]. Antes el conmutador RUNNER_CI pasaba la política y podía volver a mandar jobs a un runner que ya no existe; ahora falla con su motivo." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh tools/security/check-workflow-policy.sh; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit, código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 02fa91921ed4394241a9c0d40295034e4e0f07e8..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "ci: la política de runners rechaza el conmutador RUNNER_CI del Xeon" && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "tools/security/check-workflow-policy.sh tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh " && test "$(git diff HEAD~1 HEAD --numstat -- tools/security/check-workflow-policy.sh)" = "$(printf "1\t1\ttools/security/check-workflow-policy.sh")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el arquitecto principal, no el constructor; ningún comando usa Docker)

Cada `<cmd>` envuelto así, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0.
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint && bash tools/security/check-workflow-policy.sh && bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-toolchain-pins.sh && bash tools/security/check-toolchain-pins.test.sh`
   (la base pasa `actionlint` con shellcheck: comprobado).
3. `~/bin/carga-segura cotizador-sinxeon-pest -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/NingunTestExigeUnWorkflowInexistenteTest.php`
   (la suite completa necesita base de datos: corre en GitHub, paso remoto).
4. `~/bin/carga-segura cotizador-sinxeon-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura cotizador-sinxeon-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="02fa91921ed4394241a9c0d40295034e4e0f07e8..HEAD" .`
7. `git merge-base --is-ancestor 02fa91921ed4394241a9c0d40295034e4e0f07e8 HEAD && test "$(git rev-list --count 02fa91921ed4394241a9c0d40295034e4e0f07e8..HEAD)" = 2 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 02fa91921ed4394241a9c0d40295034e4e0f07e8..HEAD | grep -ciE "co-authored|claude|anthropic|generated with|no-verify")" = 0`

Remoto, literal, tras empujar `ci/sin-xeon` y abrir el PR a `develop` (lo hace quien tenga esa autorización, no el
constructor). Es la prueba real: suite Pest completa, PHPStan, E2E y el propio «CI listo» en GitHub. Salida esperada: 0.
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-cotizador'`

## Fuera de alcance

- Despliegue: `desplegar.yml`, `migrar.yml` y la isla. No se tocan.
- `astro-cloudflare-pages.yml` (ya en `ubuntu-24.04`), `.github/actionlint.yaml` (sin `xeon-ci`) y
  `check-toolchain-pins*` (ya con la forma fija).
- Agregar «CI listo» a `preview.yml`, `supply-chain.yml` o `astro-cloudflare-pages.yml`: quedan fuera del check
  agregador; Brain decide si los exige aparte.
- Documentación (`docs/`, `README*`), `CHANGELOG.md`, `.githooks/`, `.superpowers/`.
- La configuración del ruleset de la organización y las variables `RUNNER_CI` del repositorio (las borra Brain).
- Cualquier otra cosa.

PLAN_LISTO
