# Plan: scaffold-ci-rapido (hefesto-scaffold): CI hospedado sin Xeon, ci.yml reutilizable por las apps y más rápido

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** (token de Composer, permisos). Orden de César vía dev-8e
(4-dic). Rama `feature/ci-rapido` desde `origin/develop` `9bafc0f4`, worktree
`/home/cesar/ai-worktrees/hefesto-scaffold-ci-rapido` (vendor copiado por hardlinks, mismo `composer.lock`).
Base de sellado `9bafc0f4`.

## Crítica del plan: Opus (agy sin sesión, 4-dic; Codex sin cuota hasta las 10:48); ARQ_CRITICA_PLAN=0 por la excepción de Brain, con Opus como relevo de la orden del coordinador. Veredicto literal en .superpowers/minimax/scaffold-ci-rapido/critica-opus-20261204.md.

## Respuesta a la crítica de Opus (4-dic, una pasada, `CRITICA: OBJECIONES`, 10 puntos; todas INCORPORADAS)

1. 24 jobs, no 27: corregido en el diagnóstico y en el test (`>= 24`).
2. `WorkflowGeneraUnProyectoTest.php:103` (on de generador = on de ci): autorizado; compara sin `workflow_call`. Va al Verde 2.
3. `MotorPostgresTest`: `estatico` va sin `env:` ni `services` (también en el test) y el test va al Verde 2.
4. `CiDelNucleoTest.php:83-89`: se borra entero, de forma explícita, junto con la constante.
5. `tools/ci/probar-guardia-token.sh` (3 1 1, total 5) y `probar-auth-composer.sh` (punto 5 invertido para el Pest de
   ci.yml; la cabecera se actualiza): autorizados y corridos en el Verde 2 y en el final 2. Los dos salen 0 en la base.
6. `->not->toHaveKey($k, $msg)` no prueba nada: pasan a `array_key_exists(...)->toBeFalse`.
7. `cache: npm` solo en e2e (el job tests no corre `npm ci`).
8. Razonamiento de seguridad escrito sobre el paso del token. Segunda guardia sobre el cache-dir y el home de Composer.
   La guardia literal sobre `vendor` no cambia, porque probar-guardia-token.sh la extrae por texto.
9. Cobertura del sondeo vcs: el Pest se salta sin token, y la sincronización de locks contra los vcs privados sigue
   probada en `generador.yml:170-183`. Queda escrito en probar-auth-composer.sh.
10. actionlint sobre todo el directorio; el conteo de `persist-credentials` queda solo en el test vía YAML. El cambio de
    política (las PR reciben el token, sin scripts ni plugins) y lo de ubuntu-24.04 van en el hito al coordinador.

## Condiciones del coordinador (4-dic, tras el primer sellado)

- ubuntu-24.04 fijo: aprobado.
- Token en PR del mismo repo, solo en la instalación sin scripts ni plugins: aprobado con tres guardias, cada una con su
  test en `CiReutilizableTest.php`:
  - las PR desde un fork nunca reciben el token (expresión del `env:`, patrón de calify-fit-api `ci.yml:120`);
  - ningún workflow usa `pull_request_target`;
  - nada pasa `secrets: inherit`. En los llamadores de las apps, la misma guardia va en sus planes.
- Acceso de Actions a `organization` tras el merge, lo hace el arquitecto (nunca `enterprise` ni público).

## Datos de cliente: no

## Diagnóstico (origin/develop 9bafc0f4)

- **El Xeon de Hefesto está apagado y el CI sigue atado a él.** En 14 workflows, 24 jobs usan el conmutador
  `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (…) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`. Por ejemplo,
  `ci.yml:27,215,247,451`; el resto se lista con `grep -c 'runs-on: ${{ vars.RUNNER_CI' .github/workflows/*.yml`. Otros
  archivos lo fijan o lo nombran:
  - `tests/Generador/CiDelNucleoTest.php:16-33,76-80` (constante `RUNS_ON_CONMUTABLE`);
  - `tests/Generador/ImagenDelGatewayTest.php:82-91`;
  - `tools/security/check-toolchain-pins.test.sh:319-322`;
  - `.github/actionlint.yaml:1-6` (etiqueta `xeon-ci`).

  Solo `desplegar.yml` y `migrar.yml` usan `[self-hosted, isla-hefestoscaffold]`: es la isla, no es CI, y no se toca.
- **El runner queda `ubuntu-24.04`, no `ubuntu-latest`.** La política de pines del repo rechaza `ubuntu-latest`
  (`tools/security/check-toolchain-pins.sh:149`, `CiDelNucleoTest.php:93-103`), porque una imagen que cambia sola rompe
  el CI sin aviso. Es GitHub hospedado igual que `ubuntu-latest`, con la versión fijada. Esta desviación de la orden
  literal se le avisa al coordinador.
- **Ninguna app puede reutilizar el CI.** Ningún workflow declara `workflow_call`. Calify, cotizador, portal y
  recordatorios llevan copias de `ci.yml` que ya divergieron (calify usa `composer config --global github-oauth` con
  `trap`, y portal y recordatorios usan acciones por tag). Además, el acceso de Actions del repo está en `none`
  (`gh api repos/Hefesto-spa/hefesto-scaffold/actions/permissions/access`): aunque `ci.yml` fuera reutilizable, ningún
  otro repo privado podría llamarlo. Ese ajuste lo hace el ARQUITECTO al publicar (fuera del constructor).
- **El token de Composer llega a código de la rama.**
  - `ci.yml:117-138` y `:303-325`: en push o manual, `composer install` corre con `COMPOSER_AUTH` y con plugins y
    scripts del repo.
  - `ci.yml:181-189` (Pest): la suite entera recibe el token fuera de PR.
  - El patrón ya aprobado en `Hefesto-spa/hefesto-laravel-ui` PR #27 es pasar el token solo al
    `composer install --no-scripts --no-plugins` y luego `composer dump-autoload` sin token.
- **Lentitud.** Calify (copia de este `ci.yml`) tarda 313–481 s por corrida en `ubuntu-24.04`, con el E2E como camino
  crítico (277–352 s), seguido de Pint+Pest (223–275 s). Causas:
  - el E2E baja Chromium y sus dependencias en cada corrida (`ci.yml:398-401`), sin caché de navegadores;
  - el job `tests` hace en serie Pint, PHPStan, audit, migraciones y Pest (`:162-189`);
  - `actions/checkout` deja el token del job en `.git/config` (`:84,220,290,454`, sin `persist-credentials: false`).
- **actionlint en la base:** `actionlint` sale 1 en 9bafc0f4 por un aviso previo de shellcheck (SC2016 info en
  `ci.yml:168`, el `php -r '…'` de la base de portabilidad). Las verificaciones usan `actionlint -shellcheck=` (sintaxis,
  expresiones y acciones), sin tocar ese paso.
- **Concurrencia.** `ci.yml:16-18` agrupa por `github.ref` y cancela la corrida anterior. Llamado desde una app con el
  mismo nombre de grupo que el llamador, se cancelaría a sí mismo. El grupo nuevo lleva prefijo propio y número de PR.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No** de Refactoring Guru: es configuración de CI. La reutilización usa el mecanismo nativo
  `workflow_call` (un solo `ci.yml`, fuente única), sin capas nuevas.

## Restricciones del constructor (obligatorias)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh` (incluidos `gh api` y `gh pr merge`), merge o
  push a develop o main, `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`,
  `SKIP_PREPUSH_TESTS`, `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `composer install|update|require`,
  `npm install|ci`, editar la skill y leer archivos de entorno.
- Solo se tocan:
  - `.github/workflows/*.yml`, excepto `desplegar.yml` y `migrar.yml`;
  - `.github/actionlint.yaml`;
  - `tests/Generador/CiDelNucleoTest.php`, `tests/Generador/ImagenDelGatewayTest.php` y
    `tools/security/check-toolchain-pins.test.sh` (Tarea 1);
  - `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php`, `tools/ci/probar-guardia-token.sh` y
    `tools/ci/probar-auth-composer.sh` (Tarea 2, solo en lo indicado);
  - los dos tests nuevos de este plan.

  Un test existente solo cambia el valor esperado del runner (el conmutador pasa a `'ubuntu-24.04'`), su título y su
  comentario. No se borra ni se debilita ninguna otra aserción.
- Pest corre con `php -d memory_limit=1G vendor/bin/pest --colors=never` sobre archivos concretos, nunca la suite entera
  (la suite completa corre en GitHub).
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: todo el CI corre en ubuntu-24.04 hospedado, sin el conmutador RUNNER_CI

Archivos: `tests/Generador/CiHospedadoSinXeonTest.php` (nuevo); los 14 workflows con conmutador; `.github/actionlint.yaml`;
`tests/Generador/CiDelNucleoTest.php`; `tests/Generador/ImagenDelGatewayTest.php`; `tools/security/check-toolchain-pins.test.sh`.

Test primero, `tests/Generador/CiHospedadoSinXeonTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El Xeon de Hefesto está apagado (4-dic): todo el CI corre en GitHub hospedado, en ubuntu-24.04 fijo (la política de
 * pines rechaza ubuntu-latest), sin el conmutador RUNNER_CI ni la etiqueta xeon-ci. desplegar.yml y migrar.yml corren
 * en la isla (runner propio): no son CI y quedan fuera.
 */
const CI_SIN_XEON_ISLA = ['desplegar', 'migrar'];

it('todo job de CI corre en ubuntu-24.04 hospedado', function (): void {
    $archivos = glob(base_path('.github/workflows/*.yml')) ?: [];
    expect(count($archivos))->toBeGreaterThan(10);
    $revisados = 0;
    foreach ($archivos as $ruta) {
        $nombre = basename($ruta, '.yml');
        if (in_array($nombre, CI_SIN_XEON_ISLA, true)) {
            continue;
        }
        foreach (Yaml::parseFile($ruta)['jobs'] as $job => $definicion) {
            if (isset($definicion['uses'])) {
                continue;
            }
            expect($definicion['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$nombre}.yml, job {$job}");
            $revisados++;
        }
    }
    expect($revisados)->toBeGreaterThanOrEqual(24);
});

it('no queda rastro del conmutador RUNNER_CI ni de la etiqueta xeon-ci', function (): void {
    $rutas = array_merge(
        glob(base_path('.github/workflows/*.yml')) ?: [],
        glob(base_path('tests/Generador/*.php')) ?: [],
        [base_path('.github/actionlint.yaml'), base_path('tools/security/check-toolchain-pins.test.sh')],
    );
    foreach ($rutas as $ruta) {
        if (basename($ruta) === 'CiHospedadoSinXeonTest.php') {
            continue;
        }
        $texto = (string) file_get_contents($ruta);
        expect(str_contains($texto, 'RUNNER_CI'))->toBeFalse(basename($ruta).' nombra RUNNER_CI');
        expect(str_contains($texto, 'xeon-ci'))->toBeFalse(basename($ruta).' nombra xeon-ci');
    }
});
```

Rojo (antes de tocar nada más; fallan exactamente los 2 tests del archivo nuevo):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiHospedadoSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +2 failed" && ! printf "%s\n" "$o" | grep -qE "[0-9]+ passed"; test $? != 0'`

Implementación:
- En cada workflow, cada `runs-on:` con el conmutador queda `runs-on: ubuntu-24.04`. Se borran los comentarios que lo
  explican: «Sin la variable RUNNER_CI…», «Con RUNNER_CI=xeon…» y «Las PR desde forks van SIEMPRE a GitHub…». Si borrar
  uno deja vacío un bloque de comentario que solo existía para eso, se borra también. Nada más cambia en esos jobs.
- `.github/actionlint.yaml`: queda solo la etiqueta `isla-hefestoscaffold`, con el comentario «Etiqueta del runner
  propio de la isla (desplegar.yml y migrar.yml).».
- `CiDelNucleoTest.php`:
  - la constante `RUNS_ON_CONMUTABLE` pasa a llamarse `RUNS_ON_HOSPEDADO`, con valor `'ubuntu-24.04'`;
  - su docblock (`:15-25`) dice que el Xeon de Hefesto está apagado y que todo job hospedado corre en ubuntu-24.04 fijo;
  - se borran `JOBS_SOLO_EN_GITHUB` con su docblock y el test completo «cada excepción del conmutador nombra un job que
    existe» (`:83-89`). Es el único que se borra entero: sin excepciones, no tiene nada que comprobar;
  - el test de `:76` queda «todo job hospedado corre en ubuntu-24.04» y espera `RUNS_ON_HOSPEDADO` en todo job;
  - el mensaje de `:102` queda «… usa ubuntu-latest: va ubuntu-24.04 fijo».
- `ImagenDelGatewayTest.php:82-91`: el título queda «solo lee por defecto, construir y publicar corren en ubuntu-24.04,
  y todo job con tope de minutos». `$conmutador` pasa a llamarse `$hospedado`, con valor `'ubuntu-24.04'`, y los
  comentarios y mensajes de `:88-91` dicen ubuntu-24.04.
- `check-toolchain-pins.test.sh:319-321` queda:
  ```
  # runs-on va fijo en ubuntu-24.04 (el Xeon de Hefesto está apagado): ubuntu-latest debe fallar.
  sed -i -E "s/^( +runs-on: )ubuntu-24\.04$/\1ubuntu-latest/" "$tmp/repo/.github/workflows/core-rs.yml"
  grep -q "runs-on: ubuntu-latest$" "$tmp/repo/.github/workflows/core-rs.yml" || { printf 'FALLO: el sed no tocó core-rs.yml\n' >&2; exit 1; }
  ```
  La línea `esperar 1 'ubuntu-latest'` (`:322`) no cambia.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/ImagenDelGatewayTest.php tests/Generador/ImagenesBaseTest.php tests/Generador/CheckToolchainPinsTest.php tests/Generador/LosCandadosDelNucleoNoViajanTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && bash tools/security/check-toolchain-pins.test.sh && bash tools/security/check-toolchain-pins.sh && actionlint -shellcheck= && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github tools/security tests/Generador ":!tests/Generador/CiHospedadoSinXeonTest.php")" && test "$(git diff --name-only -- .github/workflows/desplegar.yml .github/workflows/migrar.yml)" = ""'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: todo el CI corre en ubuntu-24.04 hospedado, sin el conmutador RUNNER_CI del Xeon" "El Xeon de Hefesto está apagado: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs. Queda ubuntu-24.04 fijo, no ubuntu-latest, porque la política de pines del repo rechaza una imagen que cambia sola. La isla (desplegar y migrar) no cambia." >"$m" && git add -- tests/Generador/CiHospedadoSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github tests/Generador tools/security/check-toolchain-pins.test.sh; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 1 'test "$(git rev-list --count 9bafc0f4..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: todo el CI corre en ubuntu-24.04 hospedado, sin el conmutador RUNNER_CI del Xeon" && ! git diff --name-only HEAD~1 HEAD | grep -vE "^(\.github/workflows/[a-z-]+\.yml|\.github/actionlint\.yaml|tests/Generador/(CiHospedadoSinXeonTest|CiDelNucleoTest|ImagenDelGatewayTest)\.php|tools/security/check-toolchain-pins\.test\.sh)$" && ! git diff --name-only HEAD~1 HEAD | grep -qE "workflows/(desplegar|migrar)\.yml" && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Tarea 2: ci.yml es reutilizable por las apps, con token solo en composer install, jobs en paralelo y cachés

Archivos: `tests/Generador/CiReutilizableTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/Generador/CiReutilizableTest.php`, con exactamente este contenido:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * CI rápido de Hefesto (4-dic). ci.yml es a la vez el CI del scaffold y el workflow reutilizable que las apps llaman con
 * un solo `uses: Hefesto-spa/hefesto-scaffold/.github/workflows/ci.yml@<sha>`. El token de Composer solo entra al
 * `composer install --no-scripts --no-plugins` (patrón de Hefesto-spa/hefesto-laravel-ui #27): ni plugins ni scripts de
 * la rama lo ven, y ningún paso posterior lo recibe.
 */
const CI_RAPIDO_INSTALAR = <<<'SH'
if [ -n "$COMPOSER_GH_TOKEN" ]; then
    # shellcheck disable=SC2155
    export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
else
    echo "::notice::Sin COMPOSER_GH_TOKEN: se usarán paquetes públicos."
fi
# La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
# del job «estatico» bloquea el merge y muestra el paquete afectado.
composer config policy.advisories.block false --no-plugins
composer install --no-interaction --prefer-dist --no-progress --no-scripts --no-plugins
# -q no imprime la coincidencia en el log; -F no interpreta el token como regex. Si el token quedó en vendor, la
# caché no se guarda.
if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
    echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
    exit 1
fi
# Los pasos siguientes corren código de la rama: el token tampoco puede quedar en la caché ni en el home de Composer.
if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqsF -- "$COMPOSER_GH_TOKEN" "$(composer config --global cache-dir --no-plugins)" "$(composer config --global home --no-plugins)"; then
    echo "::error::El token de Composer quedó en la caché o el home de Composer, donde lo leerían los pasos siguientes."
    exit 1
fi
SH;

const CI_RAPIDO_TOKEN_SIN_FORKS = <<<'GH'
${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}
GH;

it('ningún workflow usa pull_request_target ni secrets: inherit', function (): void {
    $archivos = glob(base_path('.github/workflows/*.yml')) ?: [];
    expect(count($archivos))->toBeGreaterThan(10);
    foreach ($archivos as $ruta) {
        $w = Yaml::parseFile($ruta);
        $on = $w['on'] ?? $w[1] ?? $w[true] ?? [];
        expect(is_array($on) && array_key_exists('pull_request_target', $on))->toBeFalse(basename($ruta).': pull_request_target corre código de la PR con secretos');
        foreach ($w['jobs'] ?? [] as $job => $definicion) {
            expect(($definicion['secrets'] ?? null) === 'inherit')->toBeFalse(basename($ruta).", job {$job}: los secretos se pasan por nombre, nunca inherit");
        }
    }
});

/** @return array<mixed> */
function ciRapidoWorkflow(): array
{
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/** @return list<array<string, mixed>> */
function ciRapidoPasos(string $job): array
{
    return array_values(ciRapidoWorkflow()['jobs'][$job]['steps'] ?? []);
}

it('ci.yml se puede llamar desde una app y declara el token de Composer como secreto opcional', function (): void {
    $w = ciRapidoWorkflow();
    $on = $w['on'] ?? $w[1] ?? $w[true] ?? null;
    expect($on)->toBeArray()->toHaveKeys(['workflow_call', 'workflow_dispatch', 'push', 'pull_request']);
    expect($on['workflow_call']['secrets']['COMPOSER_GH_TOKEN']['required'] ?? null)->toBeFalse();
    expect($on['pull_request']['branches'] ?? null)->toBe(['main', 'develop']);
    expect($on['push']['branches'] ?? null)->toBe(['main']);
});

it('permisos mínimos y una corrida por PR que cancela la anterior, en un grupo propio que no choca con el del llamador', function (): void {
    $w = ciRapidoWorkflow();
    expect($w['permissions'] ?? null)->toBe(['contents' => 'read']);
    expect($w['concurrency'] ?? null)->toBe([
        'group' => 'ci-nucleo-${{ github.event.pull_request.number || github.ref }}',
        'cancel-in-progress' => true,
    ]);
});

it('cinco jobs en paralelo, en ubuntu-24.04 y con tope de minutos; Pint, PHPStan y audit van aparte de Pest', function (): void {
    $jobs = ciRapidoWorkflow()['jobs'];
    expect(array_keys($jobs))->toBe(['estatico', 'tests', 'seguridad', 'e2e', 'secretos']);
    foreach ($jobs as $nombre => $job) {
        expect(array_key_exists('needs', $job))->toBeFalse("job {$nombre}: no espera a otro job");
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "job {$nombre}");
        expect($job['timeout-minutes'] ?? null)->toBeInt("job {$nombre}");
    }
    $runs = fn (string $job): string => implode("\n", array_map(fn (array $p): string => (string) ($p['run'] ?? ''), ciRapidoPasos($job)));
    foreach (['./vendor/bin/pint --test', './vendor/bin/phpstan analyse --memory-limit=1G --no-progress', 'composer audit --no-dev --format=plain'] as $orden) {
        expect(substr_count($runs('estatico'), $orden))->toBe(1, "estatico: {$orden}");
        expect(substr_count($runs('tests'), $orden))->toBe(0, "tests: {$orden}");
    }
    expect(array_key_exists('services', $jobs['estatico']))->toBeFalse('estatico no levanta servicios');
    expect(array_key_exists('env', $jobs['estatico']))->toBeFalse('estatico no lleva el env de bases (MotorPostgresTest cuenta PORTABILIDAD_* en ci.yml)');
    expect(substr_count($runs('tests'), 'php -d memory_limit=1G ./vendor/bin/pest'))->toBe(1);
});

it('todo checkout de ci.yml va con persist-credentials en false', function (): void {
    $vistos = 0;
    foreach (ciRapidoWorkflow()['jobs'] as $nombre => $job) {
        foreach ($job['steps'] as $paso) {
            if (str_starts_with((string) ($paso['uses'] ?? ''), 'actions/checkout@')) {
                expect($paso['with']['persist-credentials'] ?? null)->toBeFalse("job {$nombre}");
                $vistos++;
            }
        }
    }
    expect($vistos)->toBe(5);
});

it('el token de Composer solo entra al composer install sin scripts ni plugins, y el autoload se arma después sin él', function (): void {
    $texto = (string) file_get_contents(base_path('.github/workflows/ci.yml'));
    expect(substr_count($texto, 'secrets.COMPOSER_GH_TOKEN'))->toBe(3);
    expect(substr_count($texto, 'COMPOSER_AUTH'))->toBe(3);
    foreach (['estatico', 'tests', 'e2e'] as $job) {
        $pasos = ciRapidoPasos($job);
        $indices = array_keys(array_filter($pasos, fn (array $p): bool => str_contains((string) json_encode($p['env'] ?? []), 'secrets.COMPOSER_GH_TOKEN')));
        expect($indices)->toHaveCount(1, "job {$job}: un solo paso con el token");
        $i = $indices[0];
        expect(array_key_exists('if', $pasos[$i]))->toBeFalse("job {$job}: el mismo paso para push, PR y manual");
        // Las PR desde un fork nunca reciben el token: la expresión lo vacía (patrón de calify-fit-api ci.yml).
        expect($pasos[$i]['env'])->toBe(['COMPOSER_GH_TOKEN' => CI_RAPIDO_TOKEN_SIN_FORKS]);
        expect(rtrim((string) $pasos[$i]['run']))->toBe(rtrim(CI_RAPIDO_INSTALAR), "job {$job}");
        expect($pasos[$i + 1]['name'] ?? null)->toBe('Autoload y scripts de Composer (sin token)', "job {$job}");
        expect(rtrim((string) ($pasos[$i + 1]['run'] ?? '')))->toBe('composer dump-autoload --no-interaction', "job {$job}");
        expect(array_key_exists('env', $pasos[$i + 1]))->toBeFalse("job {$job}: el autoload no recibe el token");
    }
});

it('cachea composer, npm y los navegadores de Playwright', function (): void {
    foreach (['estatico', 'tests', 'e2e'] as $job) {
        $cache = array_values(array_filter(ciRapidoPasos($job), fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@') && ($p['with']['path'] ?? null) === 'vendor'));
        expect($cache)->toHaveCount(1, "job {$job}: caché de vendor");
    }
    // npm se cachea donde corre `npm ci` (e2e). El job `tests` no instala con npm: con `cache: npm`, el post-paso de
    // setup-node intentaría guardar un ~/.npm que puede no existir.
    $node = array_values(array_filter(ciRapidoPasos('e2e'), fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'actions/setup-node@')));
    expect($node)->toHaveCount(1)->and($node[0]['with']['cache'] ?? null)->toBe('npm');
    $e2e = ciRapidoPasos('e2e');
    $navegadores = array_values(array_filter($e2e, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@') && ($p['with']['path'] ?? null) === '~/.cache/ms-playwright'));
    expect($navegadores)->toHaveCount(1);
    expect($navegadores[0]['id'] ?? null)->toBe('cache-playwright');
    expect($navegadores[0]['with']['key'] ?? null)->toBe("playwright-\${{ runner.os }}-\${{ hashFiles('e2e/package-lock.json') }}");
    $instalar = array_values(array_filter($e2e, fn (array $p): bool => ($p['name'] ?? null) === 'Instalar navegadores Playwright'));
    expect($instalar)->toHaveCount(1);
    expect($instalar[0]['env'] ?? null)->toBe(['CACHE_NAVEGADORES' => '${{ steps.cache-playwright.outputs.cache-hit }}']);
    expect((string) $instalar[0]['run'])->toContain('npx playwright install-deps chromium')->toContain('npx playwright install --with-deps chromium')->not->toContain('${{');
});
```

Rojo (antes de tocar `ci.yml`): fallan 6 de los 7 tests del archivo nuevo. El de `pull_request_target`/`inherit` ya pasa en la base y queda como guardia:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 2 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiReutilizableTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +6 failed"; test $? != 0'`

Implementación en `.github/workflows/ci.yml`:
- **`on`.** Se agrega `workflow_call` con `secrets: COMPOSER_GH_TOKEN: { description: "Token de solo lectura para paquetes privados de Composer", required: false }`.
  `workflow_dispatch`, `push` (main) y `pull_request` (main, develop) no cambian, y el comentario de ahorro de minutos se
  mantiene. Se añade un comentario que explica que las apps llaman a este archivo con `uses: …/ci.yml@<sha>` y
  `secrets: COMPOSER_GH_TOKEN`.
- **`concurrency`.** `group: ci-nucleo-${{ github.event.pull_request.number || github.ref }}`, con
  `cancel-in-progress: true`. El comentario explica que el prefijo propio evita que se cancele a sí mismo cuando el
  llamador usa `ci-…`. `permissions` sigue en `contents: read`.
- **Job nuevo `estatico`**, primero en `jobs`, con `name: Pint + PHPStan + audit`, `runs-on: ubuntu-24.04`,
  `timeout-minutes: 20` y sin `services`. Sus pasos son:
  1. checkout con `persist-credentials: false`;
  2. Setup PHP, igual que en `tests`;
  3. caché de `vendor`, igual que la actual;
  4. el paso único del token, cuyo `run` es exactamente `CI_RAPIDO_INSTALAR` y cuyo `env` es exactamente
     `COMPOSER_GH_TOKEN: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}` (las PR desde un fork nunca lo reciben). Es igual en `tests` y en `e2e`;
  5. «Autoload y scripts de Composer (sin token)», que corre `composer dump-autoload --no-interaction`;
  6. «Preparar entorno» (`cp .env.example .env` y `php artisan key:generate`);
  7. «Verificar formato (Pint)», «Análisis estático (PHPStan nivel 8, sin baseline)» y «Auditoría de dependencias
     (composer audit)», con los mismos `run` de hoy, que salen del job `tests`.
- **Job `tests`:**
  - sus dos pasos de instalación (`:117-145`) se reemplazan por el paso único del token y el paso de autoload;
  - se quitan Pint, PHPStan y audit (pasan a `estatico`);
  - Pest (`:181-189`) queda sin `env` y su `run` es solo `php -d memory_limit=1G ./vendor/bin/pest`. El comentario dice
    que el test que sondea los vcs privados se salta sin token, a propósito: el token solo entra a la instalación;
  - `setup-node` NO lleva `cache: npm` (el job no corre `npm ci`);
  - el resto no cambia: servicios, base de portabilidad con sus marcadores, migraciones y los pasos del paquete
    hefesto/php.
- **Job `e2e`:**
  - sus dos pasos de instalación (`:303-325`) se reemplazan por el paso único del token y el paso de autoload;
  - antes de «Instalar navegadores Playwright» va el paso «Caché de navegadores Playwright», con
    `id: cache-playwright`, `actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0`,
    `path: ~/.cache/ms-playwright` y la clave `playwright-${{ runner.os }}-${{ hashFiles('e2e/package-lock.json') }}`;
  - «Instalar navegadores Playwright» lleva
    `env: CACHE_NAVEGADORES: ${{ steps.cache-playwright.outputs.cache-hit }}`. Su `run` mantiene la línea
    `sudo rm -f /etc/apt/sources.list.d/google-chrome*`, con su comentario, y sigue con:
    `if [ "$CACHE_NAVEGADORES" = true ]; then npx playwright install-deps chromium; else npx playwright install --with-deps chromium; fi`
    (en varias líneas, con `working-directory: e2e`);
  - el resto no cambia.
- **Comentarios de política del token**: se borran «Las PR ejecutan código controlado por la rama. Nunca reciben el
  token…» (`:115-116`, `:308-309`) y van, sobre el paso único, estas razones:
  - un PR del mismo repo ya podía leer el secreto editando el workflow;
  - las PR desde un fork nunca lo reciben, porque la expresión del `env:` lo vacía, y Dependabot usa sus propios secretos;
  - ningún workflow usa `pull_request_target`, y los llamadores pasan `secrets: COMPOSER_GH_TOKEN` por nombre, nunca `inherit`;
  - con `--no-scripts --no-plugins` ningún código de la rama corre mientras el token existe;
  - las dos guardias impiden que quede en `vendor`, en la caché o en el home de Composer.
- **El job `estatico` no lleva `env:` ni `services`.** `tools/aplicar-motor-db.php` reemplaza `PORTABILIDAD_MARIADB_*`
  en `ci.yml`, y `tests/Generador/MotorPostgresTest.php` exige que aparezcan una sola vez.
- **Tests y herramientas que se ajustan, solo en lo indicado:**
  - `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php:103`: el `on` del generador se compara con el de `ci.yml`
    sin `workflow_call` (`array_diff_key($onDelCi, ['workflow_call' => true])`), con el comentario «ci.yml además se
    llama desde las apps; generador.yml no». `generador.yml` no cambia.
  - `tools/ci/probar-guardia-token.sh`: `esperados=(3 1 1)` y total 5 (`:15`, `:34`, `:39`), y la cabecera dice
    «ci.yml la lleva en sus tres jobs que instalan».
  - `tools/ci/probar-auth-composer.sh`: el punto 5 sigue exigiendo el token condicional en el paso del generador con
    la consola. Para el Pest de `ci.yml`, exige lo contrario: que no declare `COMPOSER_GH_TOKEN` ni arme
    `COMPOSER_AUTH`. La cabecera (`:17-23`) explica por qué: el token solo entra a la instalación, y el sondeo de vcs
    privados del Pest se salta sin token. La cobertura de la sincronización de locks contra los vcs privados queda en
    `generador.yml:170-183` (paso `new … inertia-react`, con el token condicional), que no cambia.
- **Todos los `actions/checkout`** de los 5 jobs llevan `with: persist-credentials: false`. El de `secretos` mantiene
  `fetch-depth: 0`.
- **Lo que no cambia:** las acciones siguen fijadas por los mismos SHA, el contenido de `seguridad` y `secretos` salvo
  el checkout, y los `timeout-minutes` existentes.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 2 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/CiReutilizableTest.php tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/CheckToolchainPinsTest.php tests/Generador/LosCandadosDelNucleoNoViajanTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PreviewConcurrenciaPorPrTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Generador/MotorPostgresTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && actionlint -shellcheck= && bash tools/security/check-toolchain-pins.sh && bash tools/ci/probar-guardia-token.sh && bash tools/ci/probar-auth-composer.sh'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: ci.yml reutilizable por las apps, token de Composer solo en la instalación y jobs en paralelo con caché" "Las apps copiaban ci.yml y las copias ya divergían; ahora lo llaman con workflow_call fijado por SHA. El token solo entra a composer install --no-scripts --no-plugins (patrón de hefesto-laravel-ui #27), Pint, PHPStan y audit corren aparte de Pest, el E2E cachea los navegadores de Playwright, el checkout no deja credenciales y la concurrencia cancela por PR con un grupo propio." >"$m" && git add -- tests/Generador/CiReutilizableTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/Generador/CiReutilizableTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tools/ci/probar-auth-composer.sh tools/ci/probar-guardia-token.sh; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido 2 'test "$(git rev-list --count 9bafc0f4..HEAD)" = 2 && test "$(git log -1 --format=%s)" = "ci: ci.yml reutilizable por las apps, token de Composer solo en la instalación y jobs en paralelo con caché" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Generador/CiReutilizableTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tools/ci/probar-auth-composer.sh tools/ci/probar-guardia-token.sh " && test -z "$(git status --porcelain -- . ":!vendor")"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Desde un shell de fondo SIN tope de tiempo, de a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && test -x "$HOME/bin/carga-segura"`
2. `actionlint -shellcheck= && bash tools/security/check-toolchain-pins.sh && bash tools/security/check-toolchain-pins.test.sh && bash tools/ci/probar-guardia-token.sh && bash tools/ci/probar-auth-composer.sh`
3. `~/bin/carga-segura ci-rapido-rtf -- red-team-fuzzer .`
4. `~/bin/carga-segura ci-rapido-upd -- universal-pattern-detector --with-semgrep .`
5. `gitleaks git --redact --log-opts="9bafc0f4..HEAD" .`
6. `git merge-base --is-ancestor 9bafc0f4 HEAD && test "$(git rev-list --count 9bafc0f4..HEAD)" = 2 && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain -- . ":!vendor")" && test "$(git log --format=%B 9bafc0f4..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `feature/ci-rapido` y abrir el PR a develop (acción autorizada por el
coordinador). Es la prueba de ejecución real: la suite Pest completa, PHPStan nivel 8, el E2E y la caché, en GitHub.
Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" scaffold-ci-rapido final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`

## Publicación (ARQUITECTO, tras el APROBADO y la confirmación)

- Pedir el merge al coordinador con el SHA revisado. El acceso de Actions del repo pasa de `none` a `organization`
  (`gh api -X PUT repos/Hefesto-spa/hefesto-scaffold/actions/permissions/access -f access_level=organization`): así los
  repos privados de Hefesto-spa pueden llamar a `ci.yml`, y ningún repo de fuera puede.
- Medición en la app piloto (calify, `Hefesto-spa/calify-fit-api`), en un plan aparte en ese repo:
  - su `ci.yml` pasa a ser un llamador de una sola línea `uses: Hefesto-spa/hefesto-scaffold/.github/workflows/ci.yml@<sha de develop>`;
  - se mide el tiempo antes (313–481 s, con un E2E de 277–352 s) y después, y va al informe.

## Fuera de alcance

- Las apps llamadoras: calify en el plan piloto, y portal, registro, cotizador y recordatorios en un plan propio cada
  una tras el piloto.
- El generador emitiendo el llamador en proyectos nuevos.
- Los demás workflows, salvo el cambio de `runs-on` de la Tarea 1.
- La isla (`desplegar.yml` y `migrar.yml`).
- Paralelizar Pest (`--parallel`), contenedores de Playwright y los vcs de composer que apuntan a `buguenocesar92/*`.

PLAN_LISTO
