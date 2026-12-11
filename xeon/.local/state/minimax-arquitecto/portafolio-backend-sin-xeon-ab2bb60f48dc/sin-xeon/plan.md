# Plan: sin-xeon (portafolio-backend): todo el CI en ubuntu-24.04 hospedado y job agregador «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/portafolio-backend`. Directiva de Brain (4-dic): el Xeon
se va; todo job de CI pasa a GitHub hospedado y `ci.yml` cierra con «CI listo», el único check que exigirá el ruleset.
- Rama: `ci/sin-xeon`, creada desde `origin/develop`.
- Worktree: `/home/cesar/ai-worktrees/portafolio-backend-sin-xeon` (vendor copiado por hardlinks desde
  `portafolio-backend-ci-token`, mismo `composer.lock` que la base).
- Base de sellado: `6ea8958c031d3b5d875d25090aa12818bc96d78c`.
- Rama destino del PR: `develop`.
- Modelo: PR #231 de hefesto-scaffold (commit `89803bda`): `runs-on` a `ubuntu-24.04`, `actionlint.yaml` con solo
  la etiqueta de la isla y el sed de `check-toolchain-pins.test.sh`.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 6 puntos)

Veredicto literal en `.superpowers/minimax/sin-xeon/critica-codex-20261204.md`.

1. **Falsa.** `for r in $RESULTADOS` no dispara SC2086 en un `for … in` (división de palabras buscada). Ensayado:
   `actionlint` con shellcheck sale 0 sobre el `ci.yml` con «CI listo». El bloque es el canónico de la directiva.
2. **Válida en lo de `$S`, incorporada:** `verificar.sh:175` usa `bash -c` y `S` no se exportaba; el comando remoto
   empieza ahora por `export S=…;`. Lo de la salida distinta de 0: **se mantiene a propósito**. El brief exige esa
   línea literal y sin `--rojo`; el CI de este repo ya está rojo en la base por tres jobs ajenos (Diagnóstico). Queda
   registrada como bloqueo conocido y el arquitecto principal la compara contra la base; no se maquilla con `--rojo`.
3. **Válida, incorporada.** El Alcance de la Tarea 1 fija ahora el diff crudo con `--numstat` por archivo (el del ensayo),
   comprueba que «CI listo» es el último job y que el comentario de `motor-declarativo.yml:124` sigue. El contenido de
   `actionlint.yaml` ya lo fija el Pest (etiquetas exactas) y el número de líneas el `--numstat`.
4. **Fuera de alcance por la directiva.** «CI listo» agrega solo los jobs de `ci.yml`; los otros workflows en
   `pull_request` se listan en el Diagnóstico para que Brain decida si los exige aparte.
5. **Válida, aclarada.** La referencia 319-321 es de otro repo (hefesto-scaffold, `89803bda`); el texto lo dice ahora y
   la fuente normativa es el bloque escrito en el plan.
6. **Fuera de alcance.** El ruleset lo configura Brain.

Reensayo tras la respuesta: Rojo, Verde, commits y Alcance de las dos tareas, y la verificación final local, en un
worktree de ensayo sobre la base.

## Datos de cliente: no

## Diagnóstico (origin/develop 6ea8958c)

Clasificación de cada línea de `.github/workflows/*` con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`.
Las líneas CI con el conmutador tienen todas este valor exacto («el conmutador»):
`runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`
Y casi todas llevan encima estas dos líneas de comentario («el comentario del conmutador»):
`    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a`
`    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.`

| Archivo:línea | Contenido | Clase |
|---|---|---|
| `.github/workflows/ci.yml:25-26` | comentario del conmutador (job `tests`) | COMENTARIO de CI |
| `.github/workflows/ci.yml:27` | job `tests`, el conmutador | CI |
| `.github/workflows/ci.yml:197-198` | comentario del conmutador (job `seguridad`) | COMENTARIO de CI |
| `.github/workflows/ci.yml:199` | job `seguridad`, el conmutador | CI |
| `.github/workflows/ci.yml:229-230` | comentario del conmutador (job `e2e`) | COMENTARIO de CI |
| `.github/workflows/ci.yml:231` | job `e2e`, el conmutador | CI |
| `.github/workflows/ci.yml:432-433` | comentario del conmutador (job `secretos`) | COMENTARIO de CI |
| `.github/workflows/ci.yml:434` | job `secretos`, el conmutador | CI |
| `.github/workflows/esquemas-ui.yml:28-29` | comentario del conmutador | COMENTARIO de CI |
| `.github/workflows/esquemas-ui.yml:30` | job `verificar`, el conmutador | CI |
| `.github/workflows/motor-declarativo.yml:42` | job `paquetes-ts`, el conmutador (sin comentario) | CI |
| `.github/workflows/motor-declarativo.yml:92` | job `paridad`, el conmutador (sin comentario) | CI |
| `.github/workflows/motor-declarativo.yml:124` | comentario «Runner sin rustup (VM del Xeon)…» de un paso | COMENTARIO (no se toca) |
| `.github/workflows/preview.yml:19-20` | comentario del conmutador | COMENTARIO de CI |
| `.github/workflows/preview.yml:21` | job `build`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:20-21` | comentario del conmutador (job `policy`) | COMENTARIO de CI |
| `.github/workflows/supply-chain.yml:22` | job `policy`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:38-39` | comentario del conmutador (job `sbom`) | COMENTARIO de CI |
| `.github/workflows/supply-chain.yml:40` | job `sbom`, el conmutador | CI |
| `.github/workflows/supply-chain.yml:72` | job `provenance`, el conmutador (sin comentario) | CI |
| `.github/workflows/supply-chain.yml:96` | job `cosign`, el conmutador (sin comentario) | CI |
| `.github/workflows/desplegar.yml:17` | comentario «con un runner self-hosted…» | COMENTARIO (despliegue, no se toca) |
| `.github/workflows/desplegar.yml:55` | `runs-on: [self-hosted, isla-portafoliobackend]` | DESPLIEGUE |
| `.github/workflows/migrar.yml:45` | `runs-on: [self-hosted, isla-portafoliobackend]` | DESPLIEGUE |

Totales: 13 líneas `runs-on` de CI (las 13 con el conmutador), 9 comentarios del conmutador (18 líneas), 2 líneas
de DESPLIEGUE y 2 comentarios que no se tocan.

`ci.yml` (`on: workflow_dispatch, push, pull_request a main/develop`) tiene 4 jobs: `tests` (:23), `seguridad`
(:195), `e2e` (:227), `secretos` (:430). Ninguno usa `needs`. El archivo termina en la línea 456.

Workflows de CI que corren en `pull_request` y que «CI listo» **no cubre** (no se tocan salvo `runs-on` y el comentario):
- `supply-chain.yml` (PR a main/develop): jobs `policy`, `sbom`, `provenance`, `cosign`.
- `preview.yml` (PR): job `build`.
- `esquemas-ui.yml` (PR a main/develop con filtro `paths`): job `verificar`.
- `motor-declarativo.yml` (PR a main/develop con filtro `paths`): jobs `paquetes-ts`, `paridad`.

Fuera de los workflows, lo que impone o prueba la política del Xeon:
- `.github/actionlint.yaml:1-6`: declara `xeon-ci` y `isla-hefestoscaffold` (resto del scaffold), pero no
  `isla-portafoliobackend`, la etiqueta real de la isla de este repo. Por eso **`actionlint` falla en la base**
  (`desplegar.yml:55:28` y `migrar.yml:45:28`: `label "isla-portafoliobackend" is unknown`). Queda solo la
  etiqueta de la isla, como en el scaffold.
- `tools/security/check-toolchain-pins.test.sh:75-77`: el caso de `ubuntu-latest` busca el conmutador
  (`'ubuntu-24.04' }}`). Se cambia al sed de la forma fija del scaffold (`89803bda`, sus líneas 319-321).
  **Aviso:** este test y `check-toolchain-pins.sh` ya fallan en la base por otra causa: el repo no tiene el núcleo
  políglota (`core-rs/`, `gateway-go/`, `data-py/`, `docker/base/`), y el script no lo tolera
  (`FALLO: rust: no se pudo leer la versión`, 9 incumplimientos). Arreglar eso queda fuera de alcance (en
  hefesto-cotizador lo resolvió una rama propia, `bugfix/toolchain-pins-sin-nucleo`). Por eso la Tarea 2 verifica el
  sed nuevo aislado y no corre el test entero.
- `tests/Feature/WorkflowDeDespliegueTest.php:29-36`: exige `[self-hosted, isla-<slug>]` en desplegar y migrar.
  Sigue válido, no cambia.
- No hay Pest ni script que exija el conmutador. `tests/Feature/HookPrePushTest.php:123` nombra
  `pre-push.xeon-strix-original` (hook local, no CI): no se toca.
- Solo mencionan el Xeon o `self-hosted` y no se rompen: `README-despliegue.md`, `docs/`, `CHANGELOG.md`,
  `.superpowers/`, `app/Support/Csp/PoliticaBase.php` y `tests/Feature/SinCdnDeTercerosTest.php` (fuentes
  self-hosted, otro sentido). Fuera de alcance.

Línea base comprobada por el arquitecto en el worktree, sobre `6ea8958c`: `actionlint` sale 1 (la etiqueta de la isla,
arriba); `check-workflow-policy.sh` sale 0; `check-toolchain-pins.sh` y su `.test.sh` salen 1 (núcleo ausente);
`red-team-fuzzer`, `universal-pattern-detector --with-semgrep` y `gitleaks` salen 0.

**En GitHub el CI de este repo ya está rojo antes de este cambio** (run de `main` del 4-dic 10:00 y las PR del día):
- `CI / Pint + Pest`: falla en el paso «Auditoría de dependencias (composer audit)»;
- `CI / Trivy`: `laravel/framework` v13.42.0, CVE-2026-142610 (HIGH, corregido en 13.44.1);
- `Supply chain / Política de workflows`: `check-toolchain-pins.sh` (núcleo ausente).
Lo arreglan otras ramas (`chore/deps-laravel-13-45` para el CVE). Mientras tanto «CI listo» saldrá rojo en este repo
aunque este plan esté bien hecho, y la verificación remota también: el arquitecto principal la compara contra la base
(mismos jobs rojos por las mismas causas, ningún job nuevo en rojo, «CI listo» rojo solo por ellos).

La suite Pest completa necesita base de datos (Docker): no corre en local. Los Pest de este plan leen solo YAML y
corren sin base (ensayado: 0 fallos).

## Patrones de diseño (Refactoring Guru)

**No.** Cambio de configuración de CI y de una línea de un test de shell; no hay diseño de código que amerite un patrón.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`,
  `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`,
  `--no-verify` o cualquier forma de saltar hooks, `core.hooksPath`, `composer install|update|require`,
  `npm install|ci`, `carga-segura`, editar la skill y leer archivos de entorno.
- Solo se tocan estos archivos, y nada más en ellos que lo indicado:
  - Tarea 1: `.github/workflows/ci.yml`, `.github/workflows/esquemas-ui.yml`, `.github/workflows/motor-declarativo.yml`,
    `.github/workflows/preview.yml`, `.github/workflows/supply-chain.yml`, `.github/actionlint.yaml` y el test nuevo
    `tests/Feature/CiSinXeonTest.php`;
  - Tarea 2: `tools/security/check-toolchain-pins.test.sh` (solo las líneas 75-77).
  `desplegar.yml` y `migrar.yml` no se tocan. `check-toolchain-pins.sh` no se toca.
- Pest corre con `php -d memory_limit=1G vendor/bin/pest --colors=never` sobre archivos concretos, nunca la suite entera.
- Mensajes de commit en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita, recorta ni renombra a mano.
- Todo comando de verificación lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Sin `## Docker permitido`: el constructor no usa Docker.

## Tarea 1: los workflows de CI corren en ubuntu-24.04 hospedado y ci.yml cierra con «CI listo»

Archivos: `tests/Feature/CiSinXeonTest.php` (nuevo), los cinco workflows de CI y `.github/actionlint.yaml`.

### Test primero

`tests/Feature/CiSinXeonTest.php`, con exactamente este contenido (las huellas son de la base 6ea8958c, calculadas por
el arquitecto; no se recalculan):
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se apagó (4-dic-2026): todo el CI de Hefesto-spa corre en GitHub hospedado,
 * en ubuntu-24.04 fijo. El despliegue sigue en el runner propio de la isla del portafolio
 * y no cambia. El ruleset de la organización exige un solo check, «CI listo», que
 * agrega todos los jobs de ci.yml.
 */

/** Workflows de CI: corren en GitHub hospedado, sin RUNNER_CI ni runners propios. */
const CI_SIN_XEON_WORKFLOWS = ['ci.yml', 'esquemas-ui.yml', 'motor-declarativo.yml', 'preview.yml', 'supply-chain.yml'];

/**
 * Huella de cada workflow de CI sin `runs-on` ni el job «ci-listo», tomada en la base
 * 6ea8958c. Si cambia, el diff tocó algo más que el runner, los comentarios y el job nuevo.
 */
const CI_SIN_XEON_HUELLAS = [
    'ci.yml' => 'aeaa1b5cdfb75ddb5a870e02aab08b4ece039120dbad998db34e0e930ec72ea3',
    'esquemas-ui.yml' => '9625b0e1aff465746046d9afccd1601b1912a3de6e032a94c053cab8ce1df5af',
    'motor-declarativo.yml' => 'bb7ad062adc370d48a5a1becb3992c20c0cb2e1aef70c8c0536a3c66646250c1',
    'preview.yml' => '544a3c2da0f31d0a19b4ed6dac9dc515d9506c8a8cf76cf07228a37c637c12c8',
    'supply-chain.yml' => 'c2293590466bbf5958882cd028bd7d5d3167f7bdd913b455e8891f8db89b3c0a',
];

/** Despliegue en la isla: el archivo entero queda byte a byte como en la base 6ea8958c. */
const CI_SIN_XEON_DESPLIEGUE = [
    'desplegar.yml' => ['job' => 'desplegar', 'sha256' => '0b78a746cc801f4b6cd3e82acf8f11e31b21eae60416a420e1d630ef50cf351a'],
    'migrar.yml' => ['job' => 'migrar', 'sha256' => 'ddbe919f606c6d5c7a7265498e6f7a05e0c480ef7701fc59b63c59feaa2125d2'],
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

it('los workflows son exactamente los cinco de CI más los dos de despliegue', function (): void {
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

    expect(ciSinXeonWorkflow($archivo)['jobs'][$esperado['job']]['runs-on'] ?? null)->toBe(['self-hosted', 'isla-portafoliobackend'])
        ->and(hash_file('sha256', base_path(".github/workflows/{$archivo}")))->toBe($esperado['sha256'], "{$archivo} cambió");
})->with(array_keys(CI_SIN_XEON_DESPLIEGUE));

it('actionlint solo conoce la etiqueta del runner de la isla', function (): void {
    $config = Yaml::parseFile(base_path('.github/actionlint.yaml'));

    expect($config['self-hosted-runner']['labels'] ?? null)->toBe(['isla-portafoliobackend']);
});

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

Rojo (antes de tocar nada más; fallan 19 tests y los otros 8 pasan, que en este entorno Pest informa como
`warnings` por avisos previos del repo):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +19 failed, 8 (warnings|passed)"; test $? != 0'`

### Implementación

1. En cada una de estas 13 líneas, el conmutador se reemplaza por `ubuntu-24.04`.
   Antes: `    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`
   Después: `    runs-on: ubuntu-24.04`
   - `.github/workflows/ci.yml:27`, `:199`, `:231`, `:434`;
   - `.github/workflows/esquemas-ui.yml:30`;
   - `.github/workflows/motor-declarativo.yml:42`, `:92`;
   - `.github/workflows/preview.yml:21`;
   - `.github/workflows/supply-chain.yml:22`, `:40`, `:72`, `:96`.
2. Se borran las 9 parejas del comentario del conmutador (texto exacto arriba), sin dejar líneas en blanco en su lugar:
   `ci.yml:25-26`, `:197-198`, `:229-230`, `:432-433`; `esquemas-ui.yml:28-29`; `preview.yml:19-20`;
   `supply-chain.yml:20-21`, `:38-39`. `motor-declarativo.yml:124` no se toca. Nada más cambia en esos jobs (el test
   de huellas lo comprueba).
3. `.github/actionlint.yaml` queda exactamente así (4 líneas):
```yaml
# Etiqueta del runner propio de la isla (desplegar.yml y migrar.yml).
self-hosted-runner:
  labels:
    - isla-portafoliobackend
```
4. Al final de `.github/workflows/ci.yml` (después de la línea 456, `run: gitleaks git . --no-banner --redact --config .gitleaks.toml`)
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

Diff de referencia de los cuatro workflows chicos y de `actionlint.yaml` (ensayado por el arquitecto):
```diff
diff --git a/.github/actionlint.yaml b/.github/actionlint.yaml
index 720cc2a..a4fc98e 100644
--- a/.github/actionlint.yaml
+++ b/.github/actionlint.yaml
@@ -1,6 +1,4 @@
-# Etiquetas de los runners propios: la isla (desplegar.yml y migrar.yml) y el CI
-# efímero del Xeon (xeon-ci), al que van los jobs hospedados con RUNNER_CI=xeon.
+# Etiqueta del runner propio de la isla (desplegar.yml y migrar.yml).
 self-hosted-runner:
   labels:
-    - isla-hefestoscaffold
-    - xeon-ci
+    - isla-portafoliobackend
diff --git a/.github/workflows/esquemas-ui.yml b/.github/workflows/esquemas-ui.yml
index d1bda2d..6c4fd5a 100644
--- a/.github/workflows/esquemas-ui.yml
+++ b/.github/workflows/esquemas-ui.yml
@@ -25,9 +25,7 @@ concurrency:
 jobs:
   verificar:
     name: Compilador de manifiestos UI y candado de deriva
-    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
-    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 10
 
     steps:
diff --git a/.github/workflows/motor-declarativo.yml b/.github/workflows/motor-declarativo.yml
index 7c74363..cd1e4bb 100644
--- a/.github/workflows/motor-declarativo.yml
+++ b/.github/workflows/motor-declarativo.yml
@@ -39,7 +39,7 @@ concurrency:
 jobs:
   paquetes-ts:
     name: Paquete ${{ matrix.paquete }} (tests, tipos, auditoría)
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 15
     strategy:
       fail-fast: false
@@ -89,7 +89,7 @@ jobs:
 
   paridad:
     name: Paridad Rust/Wasm, Python y PHP
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 40
 
     steps:
diff --git a/.github/workflows/preview.yml b/.github/workflows/preview.yml
index 8c08605..b4c6134 100644
--- a/.github/workflows/preview.yml
+++ b/.github/workflows/preview.yml
@@ -16,9 +16,7 @@ concurrency:
 jobs:
   build:
     name: Construir preview segura
-    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
-    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 10
     permissions:
       contents: read
diff --git a/.github/workflows/supply-chain.yml b/.github/workflows/supply-chain.yml
index 45a65fc..dd5294d 100644
--- a/.github/workflows/supply-chain.yml
+++ b/.github/workflows/supply-chain.yml
@@ -17,9 +17,7 @@ concurrency:
 jobs:
   policy:
     name: Política de workflows
-    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
-    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 10
     permissions:
       contents: read
@@ -35,9 +33,7 @@ jobs:
 
   sbom:
     name: SBOM CycloneDX
-    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
-    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 20
     permissions:
       contents: read
@@ -69,7 +65,7 @@ jobs:
     name: Provenance y attestation SBOM
     needs: sbom
     if: github.event_name == 'push' && github.ref == 'refs/heads/main' && github.event.repository.visibility == 'public'
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 15
     permissions:
       contents: read
@@ -93,7 +89,7 @@ jobs:
     name: Firma Cosign keyless
     needs: sbom
     if: github.event_name == 'push' && github.ref == 'refs/heads/main'
-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
+    runs-on: ubuntu-24.04
     timeout-minutes: 15
     permissions:
       contents: read
```

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/PreviewConcurrenciaPorPrTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint && bash tools/security/check-workflow-policy.sh && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github)" && test -z "$(git grep -nF "una VM efímera del Xeon" -- .github)" && test -z "$(git diff --name-only 6ea8958c031d3b5d875d25090aa12818bc96d78c -- .github/workflows/desplegar.yml .github/workflows/migrar.yml)"'`

### Commit (una sola invocación de shell, literal)

`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y cierra con «CI listo»" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, porque la política de pines rechaza una imagen que cambia sola. «CI listo» depende de todos los jobs de ci.yml para que el ruleset de la organización exija un solo check. actionlint conoce ahora la etiqueta real de la isla (isla-portafoliobackend) y ya no xeon-ci. La isla (desplegar y migrar) no cambia." >"$m" && git add -- tests/Feature/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/actionlint.yaml .github/workflows/ci.yml .github/workflows/esquemas-ui.yml .github/workflows/motor-declarativo.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Feature/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit, código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y cierra con «CI listo»" && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = ".github/actionlint.yaml .github/workflows/ci.yml .github/workflows/esquemas-ui.yml .github/workflows/motor-declarativo.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Feature/CiSinXeonTest.php " && test "$(git diff --numstat HEAD~1 HEAD | tr "\t\n" " ;")" = "2 4 .github/actionlint.yaml;28 12 .github/workflows/ci.yml;1 3 .github/workflows/esquemas-ui.yml;2 2 .github/workflows/motor-declarativo.yml;1 3 .github/workflows/preview.yml;4 8 .github/workflows/supply-chain.yml;139 0 tests/Feature/CiSinXeonTest.php;" && test "$(tail -n 1 .github/workflows/ci.yml)" = "          done" && git grep -qF "VM del Xeon" -- .github/workflows/motor-declarativo.yml && test -z "$(git status --porcelain)"'`

El conteo de líneas por archivo (`--numstat`) es el del ensayo del arquitecto: fija el diff crudo (no solo el YAML
parseado), así que tampoco se cuelan cambios de comentarios ni líneas en blanco. «CI listo» queda como último job.

## Tarea 2: el caso ubuntu-latest de check-toolchain-pins.test.sh usa la forma fija, no el conmutador

Archivo: `tools/security/check-toolchain-pins.test.sh:75-77`.

El test de shell entero no corre en este repo (núcleo ausente, ver Diagnóstico), así que la aceptación es el bloque
del caso `ubuntu-latest` extraído y ejecutado sobre un `core-rs.yml` de juguete con `runs-on: ubuntu-24.04`: tiene
que dejarlo en `ubuntu-latest`.

### Rojo (antes de tocar el archivo; falla porque el bloque nuevo no existe)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'grep -qF "# runs-on va fijo en ubuntu-24.04" tools/security/check-toolchain-pins.test.sh && ! grep -qE "RUNNER_CI|xeon" tools/security/check-toolchain-pins.test.sh && bash -n tools/security/check-toolchain-pins.test.sh && t="$(mktemp -d)" && mkdir -p "$t/repo/.github/workflows" && printf "jobs:\n  j:\n    runs-on: ubuntu-24.04\n" > "$t/repo/.github/workflows/core-rs.yml" && tmp="$t" bash -euo pipefail -c "$(sed -n "/^# runs-on va fijo/,/^esperar 1 .ubuntu-latest.\$/p" tools/security/check-toolchain-pins.test.sh | sed "\$d")" && grep -qx "    runs-on: ubuntu-latest" "$t/repo/.github/workflows/core-rs.yml"'`

### Implementación

`tools/security/check-toolchain-pins.test.sh:75-77` pasa de:
```
# runs-on es el conmutador RUNNER_CI: el respaldo 'ubuntu-24.04' va al final de la expresión.
sed -i -E "s/^( +runs-on: .*)'ubuntu-24\.04' \}\}$/\1'ubuntu-latest' }}/" "$tmp/repo/.github/workflows/core-rs.yml"
grep -q "'ubuntu-latest' }}" "$tmp/repo/.github/workflows/core-rs.yml" || { printf 'FALLO: el sed no tocó core-rs.yml\n' >&2; exit 1; }
```
a (idéntico a las líneas 319-321 de `tools/security/check-toolchain-pins.test.sh` en **otro repo**, hefesto-scaffold,
commit `89803bda`; la fuente normativa es el bloque de abajo):
```
# runs-on va fijo en ubuntu-24.04 (el Xeon de Hefesto está apagado): ubuntu-latest debe fallar.
sed -i -E "s/^( +runs-on: )ubuntu-24\.04$/\1ubuntu-latest/" "$tmp/repo/.github/workflows/core-rs.yml"
grep -q "runs-on: ubuntu-latest$" "$tmp/repo/.github/workflows/core-rs.yml" || { printf 'FALLO: el sed no tocó core-rs.yml\n' >&2; exit 1; }
```
La línea `esperar 1 'ubuntu-latest'` (:78) y el resto del archivo no cambian.

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'grep -qF "# runs-on va fijo en ubuntu-24.04" tools/security/check-toolchain-pins.test.sh && ! grep -qE "RUNNER_CI|xeon" tools/security/check-toolchain-pins.test.sh && bash -n tools/security/check-toolchain-pins.test.sh && t="$(mktemp -d)" && mkdir -p "$t/repo/.github/workflows" && printf "jobs:\n  j:\n    runs-on: ubuntu-24.04\n" > "$t/repo/.github/workflows/core-rs.yml" && tmp="$t" bash -euo pipefail -c "$(sed -n "/^# runs-on va fijo/,/^esperar 1 .ubuntu-latest.\$/p" tools/security/check-toolchain-pins.test.sh | sed "\$d")" && grep -qx "    runs-on: ubuntu-latest" "$t/repo/.github/workflows/core-rs.yml" && shellcheck tools/security/check-toolchain-pins.test.sh && test "$(git diff --numstat -- tools/security/check-toolchain-pins.test.sh)" = "$(printf "3\t3\ttools/security/check-toolchain-pins.test.sh")"'`

### Commit (literal)

`m="$(mktemp)" && printf '%s\n\n%s\n' "test: el caso ubuntu-latest de check-toolchain-pins usa runs-on fijo" "Con el Xeon apagado los workflows ya no llevan el conmutador RUNNER_CI, y el sed del caso ubuntu-latest buscaba su respaldo 'ubuntu-24.04' }} al final de la expresión. Pasa a la forma fija, igual que en hefesto-scaffold." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tools/security/check-toolchain-pins.test.sh; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit, código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "test: el caso ubuntu-latest de check-toolchain-pins usa runs-on fijo" && test "$(git diff --name-only HEAD~1 HEAD)" = "tools/security/check-toolchain-pins.test.sh" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el arquitecto principal, no el constructor; ningún comando usa Docker)

Cada `<cmd>` envuelto así, de a uno y en orden:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0.
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint && bash tools/security/check-workflow-policy.sh`
   (actionlint con shellcheck: la base falla solo por la etiqueta de la isla, que arregla la Tarea 1; ensayado en verde
   tras la Tarea 1. `check-toolchain-pins*` no va: falla en la base por el núcleo ausente.)
3. `~/bin/carga-segura portafolio-sinxeon-pest -- php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/PreviewConcurrenciaPorPrTest.php`
   (la suite completa necesita base de datos: corre en GitHub, paso remoto).
4. `~/bin/carga-segura portafolio-sinxeon-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura portafolio-sinxeon-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD" .`
7. `git merge-base --is-ancestor 6ea8958c031d3b5d875d25090aa12818bc96d78c HEAD && test "$(git rev-list --count 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD)" = 2 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 6ea8958c031d3b5d875d25090aa12818bc96d78c..HEAD | grep -ciE "co-authored|claude|anthropic|generated with|no-verify")" = 0`

Remoto, literal, tras empujar `ci/sin-xeon` y abrir el PR a `develop` (lo hace quien tenga esa autorización, no el
constructor). Salida esperada hoy: **distinta de 0** por los tres jobs que ya fallan en la base (ver Diagnóstico); se
acepta solo si los únicos jobs rojos son esos, por las mismas causas, y «CI listo» está rojo únicamente por ellos.
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/portafolio-backend'`

## Fuera de alcance

- Despliegue: `desplegar.yml`, `migrar.yml` y la isla. No se tocan.
- Los fallos previos de GitHub: `composer audit` y Trivy por CVE-2026-142610 (`laravel/framework` 13.42.0) y
  `check-toolchain-pins.sh` sin núcleo políglota. Son de otras ramas.
- `tools/security/check-toolchain-pins.sh` y el resto de `check-toolchain-pins.test.sh`.
- El comentario de `motor-declarativo.yml:124` («VM del Xeon»): describe un paso, no el runner.
- Agregar «CI listo» a `supply-chain.yml`, `preview.yml`, `esquemas-ui.yml` o `motor-declarativo.yml`: quedan
  fuera del check agregador; Brain decide si los exige aparte.
- Documentación (`docs/`, `README*`), `CHANGELOG.md`, `.githooks/`, `.superpowers/`.
- La configuración del ruleset de la organización y las variables `RUNNER_CI` del repositorio (las borra Brain).
- Cualquier otra cosa.

PLAN_LISTO
