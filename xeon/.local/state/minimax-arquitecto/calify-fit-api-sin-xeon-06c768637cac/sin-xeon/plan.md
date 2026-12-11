# Plan: sin-xeon (calify-fit-api): el CI corre en GitHub hospedado y suma el check «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/calify-fit-api`. Rama `ci/sin-xeon` desde `origin/develop`,
worktree `/home/cesar/ai-worktrees/calify-fit-api-sin-xeon`. Base `7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063`. El PR va a
**develop**. `vendor/` lo copió el arquitecto desde `~/ai-worktrees/calify-fit-api-laravel-1345` (mismo `composer.lock`,
md5 `74b917be…`); no está versionado y el constructor no lo toca.
Directiva de Brain (4-dic): el Xeon se va; todo job de CI pasa a GitHub hospedado; el despliegue en la isla no se toca;
«CI listo» agrega todos los jobs de `ci.yml` y es el único check que va a exigir el ruleset de la organización.

## Datos de cliente: no

## Diagnóstico (base 7f70a5d1)

Inventario de `.github/workflows/*` (líneas con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):

- **CI** (conmutador `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (…) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`), 10 líneas:
  - `ci.yml:30` (tests), `ci.yml:176` (seguridad), `ci.yml:211` (e2e), `ci.yml:411` (secretos);
  - `imagen.yml:39` (imagen);
  - `preview.yml:23` (build);
  - `supply-chain.yml:25` (policy), `:41` (sbom), `:80` (provenance), `:109` (cosign).
- **COMENTARIO**: encima de cada una de esas 10 líneas hay el mismo bloque de 5 líneas que explica el conmutador
  (`ci.yml:25-29,171-175,206-210,406-410`, `imagen.yml:34-38`, `preview.yml:18-22`, `supply-chain.yml:20-24,36-40,75-79,104-108`);
  las coincidencias de `grep` en `:26,172,207,407`, `imagen.yml:35`, `preview.yml:19`, `supply-chain.yml:21,37,76,105` son
  su segunda línea (`# RUNNER_CI=xeon (la pone el vigilante…`).
- **DESPLIEGUE** (runner propio de la isla, no se toca), 2 líneas: `desplegar.yml:31` y `migrar.yml:35`, ambas
  `runs-on: [self-hosted, isla-calify]`.

Fuera de los workflows, lo que **exige** el Xeon o `RUNNER_CI` y se rompe al quitarlo:

- `tests/Pest.php:70-73`: constante `RUNNER_CI_XEON_O_GITHUB` (la expresión del conmutador), usada en
  `tests/Feature/CiInstalaConTokenAcotadoTest.php:57,107` y `tests/Feature/WorkflowDeImagenTest.php:47`.
- `tests/Feature/CiInstalaConTokenAcotadoTest.php:23-33` (docblock), `:40` («todo job va al Xeon…»), `:81-102`
  («ningún job fuera del despliegue queda fijado a ubuntu»: exige lo contrario de la política nueva) y `:104` (provenance).
- `tests/Feature/Calify/CiIntegradoTest.php:27`: exige que `runs-on` termine en `|| 'ubuntu-24.04' }}` (la expresión).
- `tests/Feature/WorkflowDeImagenTest.php:9,41,47`.
- `tools/security/check-workflow-runners.sh:2-9,20-23,47-48,59`: acepta la expresión canónica como permitida. Lo corre
  `tools/security/check-workflow-policy.sh:52-55`, que corre en CI (`supply-chain.yml:32`, `preview.yml:33`).
- `tools/security/check-workflow-runners.test.sh:36-37` exige que la expresión canónica PASE.
- `.github/actionlint.yaml:3-4,8`: declara la etiqueta `xeon-ci`.

Solo **mencionan** el Xeon y no se rompen (fuera de alcance): `docs/`, `CHANGELOG.md`, `.githooks/pre-push.xeon-*`,
`tests/githooks/pre-push-tags.bats`, `tests/Feature/HookPrePushTest.php`, `tests/Feature/PruebaPuntaAPunta*Test.php`
(`xeon.conservar`), `tests/Feature/SinCdnDeTercerosTest.php` y `app/Support/Csp/PoliticaBase.php` («self-hosted» de fuentes).

Token de Composer (zona delicada): `ci.yml` (jobs `tests` y `e2e`), `imagen.yml` y `preview.yml` leen
`secrets.COMPOSER_GH_TOKEN` solo en el paso de instalación, nunca para forks, con `trap` de limpieza. El cambio de
runner **no** toca nada de eso: el test nuevo compara una huella SHA-256 de cada workflow de CI, parseado, sin `runs-on`
ni `ci-listo`, contra la de la base (los comentarios no entran al YAML parseado). Además, los tests de token existentes
(`CiInstalaConTokenAcotadoTest.php:112-162`, `CiIntegradoTest.php`) siguen corriendo y su cola no cambia (Alcance 1).

Workflows de CI que corren en `pull_request` y que «CI listo» (en `ci.yml`) **no** cubre: `imagen.yml`
(`pull_request` sin filtro), `preview.yml` (`pull_request` a main/develop) y `supply-chain.yml` (`pull_request` a
main/develop). Se cambia su runner, nada más. `ci.yml` corre en `pull_request` a main/develop, push a main y manual.

actionlint en la base: `actionlint` (con shellcheck) sale 0; se usa sin desactivar shellcheck.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y sus candados.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`), push, PR, tags, merge, `gh`, `git stash`, `reset`, `rebase`, `checkout`
  de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks
  (`--no-verify`), `core.hooksPath`, `composer install/update`, `npm install/ci`, `carga-segura`, leer `.env`.
- No editar la skill (`~/.claude/skills/minimax-con-arquitecto-claude/**`).
- Solo se tocan los archivos listados en cada tarea. Ningún otro, ni `vendor/`.
- Un test existente solo cambia lo indicado aquí (valor esperado del runner, título, comentario). No se borra ni se
  debilita ninguna otra aserción; las de token de Composer no se tocan.
- Pest corre sobre archivos concretos con `php -d memory_limit=1G vendor/bin/pest --colors=never <archivos>`, nunca la
  suite entera (necesita PostgreSQL; corre en GitHub). Sin `.env` en el worktree Pest muestra «warnings» por el `.env`
  ausente: es esperado y no es un fallo.
- Mensajes de commit en español, con el porqué, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows de CI pasan a ubuntu-24.04 hospedado y se agrega «CI listo»

Archivos: `tests/Feature/CiSinXeonTest.php` (nuevo), `.github/workflows/ci.yml`, `.github/workflows/imagen.yml`,
`.github/workflows/preview.yml`, `.github/workflows/supply-chain.yml`, `tests/Pest.php`,
`tests/Feature/CiInstalaConTokenAcotadoTest.php`, `tests/Feature/Calify/CiIntegradoTest.php`,
`tests/Feature/WorkflowDeImagenTest.php`. **No** se tocan `desplegar.yml` ni `migrar.yml`.

### Test primero

`tests/Feature/CiSinXeonTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se apagó (4-dic-2026): todo el CI de Hefesto-spa corre en GitHub hospedado,
 * en ubuntu-24.04 fijo. El despliegue sigue en el runner propio de la isla de Calify
 * y no cambia. El ruleset de la organización exige un solo check, «CI listo», que
 * agrega todos los jobs de ci.yml.
 */

/** Workflows de CI: corren en GitHub hospedado, sin RUNNER_CI ni runners propios. */
const CI_SIN_XEON_WORKFLOWS = ['ci.yml', 'imagen.yml', 'preview.yml', 'supply-chain.yml'];

/**
 * Huella de cada workflow de CI sin `runs-on` ni el job «ci-listo», tomada en la base
 * 7f70a5d1. Si cambia, el diff tocó algo más que el runner, los comentarios y el job
 * nuevo (por ejemplo, el manejo del token de Composer).
 */
const CI_SIN_XEON_HUELLAS = [
    'ci.yml' => '1307d8e89329619d843ce9faac3a7e2fd3e2f86f86440f6ef48717a51451cb61',
    'imagen.yml' => '79f2fb89c9165c487c9475c3391fc670232a945a538eec6104956cd165d7714d',
    'preview.yml' => 'bf0e81fd946cfadc467eb1ea090906ca0a5ecc8a121f750dd921c53d2bf9cf30',
    'supply-chain.yml' => '9abb24b2a60e83a70c5c424855635c0950dbfc2601436f0665721e93bbad07f3',
];

/** Despliegue en la isla: el archivo entero queda byte a byte como en la base 7f70a5d1. */
const CI_SIN_XEON_DESPLIEGUE = [
    'desplegar.yml' => ['job' => 'desplegar', 'sha256' => '4fb381c6128da8eda7ae0fa606eb144384f14f32c73efe74a47bd24688706c35'],
    'migrar.yml' => ['job' => 'migrar', 'sha256' => '6c2363fa8eb122132da99047b4e669b579018e2fee3b84f3c2948591e89b7a26'],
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

it('los workflows de CI son exactamente los cuatro de la lista más los dos de despliegue', function (): void {
    $archivos = array_map('basename', array_merge(
        glob(base_path('.github/workflows/*.yml')) ?: [],
        glob(base_path('.github/workflows/*.yaml')) ?: [],
    ));

    expect($archivos)->toEqualCanonicalizing([...CI_SIN_XEON_WORKFLOWS, ...array_keys(CI_SIN_XEON_DESPLIEGUE)]);
});

it('el cambio de runner no toca nada más de los workflows de CI, token de Composer incluido', function (string $archivo): void {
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

    expect(ciSinXeonWorkflow($archivo)['jobs'][$esperado['job']]['runs-on'] ?? null)->toBe(['self-hosted', 'isla-calify'])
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

    expect($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($needs)->toBe($demas)
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
        ->and(array_key_exists('continue-on-error', $listo))->toBeFalse('«CI listo» no puede absorber su propio fallo')
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and(ciSinXeonPasoListo()['name'] ?? null)->toBe('Todos los jobs de CI terminaron en success o skipped')
        ->and(array_key_exists('continue-on-error', ciSinXeonPasoListo()))->toBeFalse('el paso de «CI listo» no puede absorber su fallo')
        ->and(ciSinXeonPasoListo()['env']['RESULTADOS'] ?? null)->toBe("\${{ join(needs.*.result, ' ') }}");
});

it('el paso de «CI listo» pasa con success y skipped', function (string $resultados): void {
    expect(ciSinXeonCorrerPaso($resultados))->toBe(0, "falló con «{$resultados}»");
})->with(['success success success success', 'success skipped skipped success', 'skipped']);

it('el paso de «CI listo» falla con failure o cancelled', function (string $resultados): void {
    expect(ciSinXeonCorrerPaso($resultados))->not->toBe(0, "pasó con «{$resultados}»");
})->with(['success failure success success', 'success success cancelled success', 'failure', 'cancelled skipped']);
```

Y en los tests existentes, primero (mismo paso Rojo), estos reemplazos exactos:

1. `tests/Pest.php:70-73`. Antes:
   ```php
   /** Runner compartido por los workflows de CI: Xeon cuando está habilitado y GitHub como fallback. */
   const RUNNER_CI_XEON_O_GITHUB = <<<'EXPR'
   ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   EXPR;
   ```
   Después:
   ```php
   /** Runner de todos los workflows de CI: GitHub hospedado, fijo (el CI del Xeon se apagó el 4-dic-2026). */
   const RUNNER_CI_HOSPEDADO = 'ubuntu-24.04';
   ```
2. `tests/Feature/CiInstalaConTokenAcotadoTest.php:23-32`. Antes (10 líneas, del `/**` de la línea 23 al comentario de la 32):
   ```php
   /**
    * Cuota de GitHub Actions agotada (2026-11-16): un vigilante de ci-xeon pone la
    * variable de repositorio RUNNER_CI=xeon y estos jobs pasan al CI efímero del Xeon
    * (VM QEMU de un solo uso, sin red hacia la LAN). Sin la variable siguen en
    * ubuntu-24.04, nunca en ubuntu-latest. Las PR desde forks van SIEMPRE a GitHub
    * (código ajeno no corre en hardware propio). Dependabot cae a GitHub: sus
    * ejecuciones no reciben vars y, desde el 2-dic-2026, el CI del Xeon está
    * apagado.
    */
   /** Jobs que se quedan SIEMPRE en GitHub, cada uno con su razón. Vacío: César, 22-nov, todo al Xeon (firma y attestation incluidas). */
   ```
   Después:
   ```php
   /**
    * El CI del Xeon se apagó (4-dic-2026): todo job de CI corre en GitHub hospedado,
    * en ubuntu-24.04 fijo, nunca en ubuntu-latest. Solo el despliegue corre en el
    * runner propio de la isla.
    */
   /** Jobs de CI con un runner distinto de RUNNER_CI_HOSPEDADO, cada uno con su razón. Vacío: ninguno. */
   ```
3. Mismo archivo, `:40`: `it('todo job va al Xeon cuando RUNNER_CI=xeon, salvo las excepciones declaradas', function (string $archivo) {`
   → `it('todo job de CI corre en GitHub hospedado y el despliegue en la isla', function (string $archivo) {`
4. Mismo archivo, `:57`: `        expect($destino)->toBe(RUNNER_CI_XEON_O_GITHUB, "{$clave} corre en «".json_encode($destino).'» y no obedece RUNNER_CI');`
   → `        expect($destino)->toBe(RUNNER_CI_HOSPEDADO, "{$clave} corre en «".json_encode($destino).'» y no en GitHub hospedado');`
5. Mismo archivo, `:81`: `it('ningún job fuera del despliegue queda fijado a ubuntu', function (): void {`
   → `it('ningún job fuera del despliegue pide otro runner que ubuntu-24.04', function (): void {`
   y `:98-99`, antes:
   ```php
               expect(is_string($runsOn) && str_starts_with($runsOn, 'ubuntu-'))
                   ->toBeFalse("{$clave} tiene un runs-on fijo en {$runsOn}");
   ```
   después (una línea):
   ```php
               expect($runsOn)->toBe(RUNNER_CI_HOSPEDADO, "{$clave} corre en «".json_encode($runsOn).'»');
   ```
6. Mismo archivo, `:104` y `:107`: `it('omite attestation en repositorios privados y en público corre en el Xeon', function (): void {`
   → `it('omite attestation en repositorios privados y en público corre en GitHub hospedado', function (): void {`;
   `    expect($job['runs-on'] ?? null)->toBe(RUNNER_CI_XEON_O_GITHUB)` → `    expect($job['runs-on'] ?? null)->toBe(RUNNER_CI_HOSPEDADO)`.
   Desde `it('«tests» y «e2e» instalan con composer…` (`:112`) hasta el final del archivo, nada cambia.
7. `tests/Feature/Calify/CiIntegradoTest.php:27`, antes:
   `        ->and(str_ends_with((string) ($job['runs-on'] ?? ''), "|| 'ubuntu-24.04' }}"))->toBeTrue("«{$nombre}» sin RUNNER_CI tiene que seguir en ubuntu-24.04")`
   después:
   `        ->and($job['runs-on'] ?? null)->toBe(RUNNER_CI_HOSPEDADO, "«{$nombre}» tiene que correr en ubuntu-24.04 hospedado")`
8. `tests/Feature/WorkflowDeImagenTest.php:9`: ` * producción de un commit en el runner que manda RUNNER_CI (Xeon o GitHub),`
   → ` * producción de un commit en GitHub hospedado (ubuntu-24.04),`; `:41`:
   `it('corre donde manda RUNNER_CI, con permisos de solo lectura y sin token para forks', function (): void {`
   → `it('corre en GitHub hospedado, con permisos de solo lectura y sin token para forks', function (): void {`; `:47`:
   `        ->and($job['runs-on'] ?? null)->toBe(RUNNER_CI_XEON_O_GITHUB)` → `        ->and($job['runs-on'] ?? null)->toBe(RUNNER_CI_HOSPEDADO)`.

### Rojo

Antes de tocar los workflows. Fallan exactamente 25 tests: 16 del archivo nuevo (las huellas, la lista de archivos y el
despliegue ya pasan en la base y quedan como guardias) y 9 de los existentes (esperan `ubuntu-24.04` y la base tiene la
expresión). Ningún fallo es de entorno: todos son aserciones (`Failed asserting…`).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/Calify/CiIntegradoTest.php tests/Feature/WorkflowDeImagenTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +25 failed" && ! printf "%s\n" "$o" | grep -qE "Error(Exception)?:|ParseError|Class .* not found"; test $? != 0'`

### Implementación

1. En `ci.yml` (4 veces: `:25-30`, `:171-176`, `:206-211`, `:406-411`), `imagen.yml` (`:34-39`), `preview.yml`
   (`:18-23`) y `supply-chain.yml` (4 veces: `:20-25`, `:36-41`, `:75-80`, `:104-109`), este bloque exacto de 6 líneas
   (sangría de 4 espacios):
   ```yaml
       # Runner: GitHub (ubuntu-24.04) por defecto. Con la variable de repositorio
       # RUNNER_CI=xeon (la pone el vigilante de ci-xeon cuando GitHub rechaza por
       # cuota) va a una VM efímera del Xeon, sin red hacia la LAN. Dependabot va
       # a GitHub (sus ejecuciones no reciben vars). Las PR desde forks van
       # SIEMPRE a GitHub: código ajeno no corre en hardware propio.
       runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   ```
   se reemplaza por estas 3 líneas:
   ```yaml
       # Runner: GitHub hospedado (ubuntu-24.04) siempre. El CI del Xeon se apagó
       # (4-dic-2026); solo el despliegue corre en el runner propio de la isla.
       runs-on: ubuntu-24.04
   ```
   Son 10 reemplazos; tras ellos `grep -l RUNNER_CI .github/workflows/{ci,imagen,preview,supply-chain}.yml` no lista nada.
   Nada más cambia en esos archivos (ni `if:`, ni `env:`, ni pasos, ni `permissions`).
2. Al final de `ci.yml` (tras la línea 433, `        run: gitleaks git . --no-banner --redact --config .gitleaks.toml`),
   una línea en blanco y este bloque exacto:
   ```yaml
     # ─────────────────────────────────────────────────────────────────────────
     #  CI listo: único check que exige el ruleset de la organización. Espera a
     #  todos los demás jobs de este workflow y falla si alguno no terminó en
     #  success o skipped.
     # ─────────────────────────────────────────────────────────────────────────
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

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/Calify/CiIntegradoTest.php tests/Feature/WorkflowDeImagenTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint && bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && test -z "$(git grep -nE "RUNNER_CI_XEON_O_GITHUB|vars\.RUNNER_CI|xeon-ci" -- .github/workflows tests ":!tests/Feature/CiSinXeonTest.php")" && test -z "$(git diff --name-only 7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml)"'`

### Commit

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el check «CI listo»" "El Xeon se apagó: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y los diez jobs de CI quedan en ubuntu-24.04 fijo. «CI listo» agrega los cuatro jobs de ci.yml para que el ruleset de la organización exija un solo check. El despliegue en la isla y el manejo del token de Composer no cambian: el test nuevo lo fija con una huella de cada workflow." >"$m" && git add -- tests/Feature/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- tests/Feature/CiSinXeonTest.php .github/workflows/ci.yml .github/workflows/imagen.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Pest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/Calify/CiIntegradoTest.php tests/Feature/WorkflowDeImagenTest.php; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit)

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'B=7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063; test "$(git rev-list --count $B..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el check «CI listo»" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/imagen.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml tests/Feature/Calify/CiIntegradoTest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/CiSinXeonTest.php tests/Feature/WorkflowDeImagenTest.php tests/Pest.php " && test -z "$(git diff -U0 $B HEAD -- .github/workflows | grep "^-" | grep -v "^---" | grep -vE "^-[[:space:]]*(#|runs-on:)")" && test "$(git show HEAD:tests/Feature/CiInstalaConTokenAcotadoTest.php | sed -n "/^it(.«tests» y «e2e» instalan/,\$p" | sha256sum | cut -c1-64)" = 9baa70c8fb7fef7d8816b080fcfb256e3fa7992d4052f0eab5a2e2202b94a405 && test -z "$(git status --porcelain -- . ":!vendor")"'`

   (Las líneas quitadas de los workflows son solo comentarios y `runs-on`; la cola de tests de token de
   `CiInstalaConTokenAcotadoTest.php` es byte a byte la de la base.)

## Tarea 2: la política de runners deja de aceptar el conmutador del Xeon

Archivos: `tools/security/check-workflow-runners.test.sh`, `tools/security/check-workflow-runners.sh`,
`tools/security/check-workflow-policy.sh` (solo el comentario de la línea 52), `.github/actionlint.yaml`.

### Test primero

En `tools/security/check-workflow-runners.test.sh`:

1. `:36-37`, antes:
   ```bash
   caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
   esperar 0 'OK' "$tmp/canonica"
   ```
   después:
   ```bash
   # El conmutador del Xeon ya no está permitido: el CI del Xeon se apagó (4-dic-2026).
   caso canonica "\${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-24.04' }}"
   esperar 1 'fuera de la lista permitida' "$tmp/canonica"
   ```
2. Las 16 apariciones de `'fuera de vars.RUNNER_CI'` (líneas 43, 46, 49, 58, 61, 64, 86, 89, 92, 95, 99, 102, 105, 108,
   114, 119) pasan a `'fuera de la lista permitida'`. Ningún caso se borra; ningún `esperar 1` pasa a `esperar 0`.
3. Antes de la última línea (`printf 'check-workflow-runners.test.sh: OK\n'`), este bloque:
   ```bash
   # actionlint ya no conoce la etiqueta del Xeon: un runs-on a xeon-ci vuelve a ser un error.
   if grep -q 'xeon-ci' "$repo/.github/actionlint.yaml"; then
       printf 'FALLO: .github/actionlint.yaml todavía declara la etiqueta xeon-ci.\n' >&2
       exit 1
   fi

   ```

### Rojo

Falla en el caso `canonica` («se esperaba salida 1 y fue 0»), que es la aserción nueva:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 --rojo 'o="$(bash tools/security/check-workflow-runners.test.sh 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qF "canonica: se esperaba salida 1 y fue 0"; test $? != 0'`

### Implementación

1. `tools/security/check-workflow-runners.sh:2-9`, el comentario de cabecera, pasa a:
   ```bash
   # Política de runners (4-dic-2026): el CI del Xeon se apagó y todo job de CI corre
   # en GitHub Actions hospedado, en ubuntu-24.04 fijo. La regla es una lista permitida
   # incondicional: ubuntu-24.04 o [self-hosted, isla-*] (el runner de despliegue de la
   # isla); todo otro valor falla, incluido el antiguo conmutador vars.RUNNER_CI.
   ```
2. Se borran `:20-23` (la variable `canonica` y su heredoc `EXPR`).
3. `:47-48`, antes:
   ```bash
           elif [[ "$valor" != "$canonica" && "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
               printf "FALLO: %s:%s runs-on fuera de vars.RUNNER_CI == 'xeon' y de la lista permitida (expresión canónica, ubuntu-24.04, [self-hosted, isla-*]): %s\n" "$rel" "$n" "$valor" >&2
   ```
   después:
   ```bash
           elif [[ "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
               printf 'FALLO: %s:%s runs-on fuera de la lista permitida (ubuntu-24.04, [self-hosted, isla-*]): %s\n' "$rel" "$n" "$valor" >&2
   ```
4. `:59` → `printf 'Política de runners OK: CI en ubuntu-24.04 hospedado y runners propios solo [self-hosted, isla-*].\n'`
   (el test busca `Política de runners OK`).
5. `tools/security/check-workflow-policy.sh:52` → `# Política de runners (4-dic-2026): CI en ubuntu-24.04 hospedado; runners propios solo en la isla.`
6. `.github/actionlint.yaml`: se borran las líneas 3-4 (comentario de `xeon-ci`) y la 8 (`    - xeon-ci`). Queda:
   ```yaml
   # Etiquetas propias de los runners self-hosted (actionlint, regla runner-label).
   # isla-calify: el runner de la isla de Calify que registra infra-contabo (rol islas).
   self-hosted-runner:
     labels:
       - isla-calify
   ```

### Verde (código 0)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && actionlint && shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh && o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/Calify/CiIntegradoTest.php tests/Feature/WorkflowDeImagenTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed"'`

### Commit

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; m="$(mktemp)" && printf '%s\n\n%s\n' "ci: la política de runners deja de aceptar el conmutador del Xeon" "Con el CI del Xeon apagado, la expresión vars.RUNNER_CI ya no es un runner válido: check-workflow-runners solo admite ubuntu-24.04 y la isla de despliegue, y actionlint deja de conocer la etiqueta xeon-ci. Así nadie puede volver a mandar un job al Xeon sin que el CI lo frene." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tools/security/check-workflow-runners.test.sh tools/security/check-workflow-runners.sh tools/security/check-workflow-policy.sh .github/actionlint.yaml; r=$?; rm -f "$m"; exit $r`

### Alcance (tras el commit)

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 2 'test "$(git rev-list --count 7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "ci: la política de runners deja de aceptar el conmutador del Xeon" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/actionlint.yaml tools/security/check-workflow-policy.sh tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh " && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Verificación final (la corre el arquitecto principal, no el constructor; ningún comando necesita Docker)

De a uno y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla es bloqueo, nunca verde): `command -v actionlint && command -v shellcheck && command -v gitleaks && command -v red-team-fuzzer && command -v universal-pattern-detector && command -v bats && command -v gh && command -v jq && test -x "$HOME/bin/carga-segura" && test -f vendor/autoload.php`
2. `actionlint` (con shellcheck: la base sale 0).
3. `~/bin/carga-segura sx-api-suite -- bash -c 'php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiSinXeonTest.php tests/Feature/CiInstalaConTokenAcotadoTest.php tests/Feature/Calify/CiIntegradoTest.php tests/Feature/WorkflowDeImagenTest.php tests/Feature/WorkflowDeDespliegueTest.php && bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && bats tests/githooks'`
   (la suite Pest completa necesita PostgreSQL y corre en GitHub).
4. `~/bin/carga-segura sx-api-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sx-api-upd -- universal-pattern-detector --with-semgrep .`
6. `gitleaks git --redact --log-opts="7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063..HEAD" .`
7. `git merge-base --is-ancestor 7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063 HEAD && test "$(git rev-list --count 7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063..HEAD)" = 2 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain -- . ":!vendor")" && test "$(git log --format=%B 7f70a5d1dfbdaaa2a19eb0b490a604057e5ed063..HEAD | grep -ciE "co-authored|claude|anthropic|generated with")" = 0`

Remoto, tras empujar `ci/sin-xeon` y abrir el PR a develop (lo hace el arquitecto principal, no el constructor): la
suite Pest completa, PHPStan, E2E y «CI listo» corriendo en GitHub. Salida esperada 0:
`export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/calify-fit-api'`
(`export`: `verificar.sh` corre el comando en un `bash -c` nuevo y sin él `$S` llega vacío.)

## Fuera de alcance

- El despliegue: `desplegar.yml`, `migrar.yml` y su runner `[self-hosted, isla-calify]`.
- Docs, `CHANGELOG.md`, `.githooks/` y los tests que solo mencionan el Xeon (lista del diagnóstico).
- Cualquier cambio en `imagen.yml`, `preview.yml` y `supply-chain.yml` fuera del runner y su comentario; agregarles un
  agregador propio (no los cubre «CI listo»: lo decide Brain).
- El manejo del token de Composer, `permissions`, disparadores, `concurrency` y pasos de cualquier workflow.
- La variable de repositorio `RUNNER_CI` en GitHub y el ruleset de la organización (los gestiona Brain).
- Cualquier otro archivo.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 5 puntos; veredicto literal en `critica-codex-20261204.md`)

1. Islas permitidas en cualquier workflow: cierto, pero es la regla previa del script y restringirla por archivo cambia la
   política de despliegue (fuera de alcance; se avisa a Brain). Se corrige lo que sí era falso: el mensaje OK ya no
   promete «solo para el despliegue», dice «solo [self-hosted, isla-*]». En CI el test nuevo sí exige `ubuntu-24.04`
   en todos los jobs de los cuatro workflows de CI, así que una isla en `ci.yml` cae igual.
2. `$S` vacío en el remoto: VÁLIDA. El comando del brief queda literal entre comillas simples, con `export S=…` delante.
3. `grep -c` ilustrativo: VÁLIDA. Pasa a «`grep -l RUNNER_CI …` no lista nada».
4. Verificar el ruleset de la organización: FALSA para este plan. El ruleset lo configura Brain después; el plan solo
   crea el check «CI listo», que el test fija y el remoto comprueba en verde.
5. Precondición sin `bats`, `gh` ni `jq`: VÁLIDA. Se agregan.
6. (Propia, por la crítica de calify-fit) El test de «CI listo» comprueba además `timeout-minutes: 5`, el nombre del
   paso y que ni el job ni el paso tengan `continue-on-error`. El Rojo no cambia (25 fallos) y el Verde se reensayó.

PLAN_LISTO
