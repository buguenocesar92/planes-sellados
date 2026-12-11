# Plan: dependabot-runners-github — las PR de Dependabot corren en los runners de GitHub, con candado

Worktree `/home/cesar/ai-worktrees/seg-dependabot-runners`, rama `ci/dependabot-runners-github` creada desde
`origin/develop` (`5c601a8c`). Repo `Graneros-Municipalidad/seguridad-graneros` (Municipalidad de Graneros).
**Zona sensible** (CI/despliegue): la aprobación de Opus queda provisional hasta la confirmación de Gemini (agy cuenta 2).
Push, PR y merge los hace el arquitecto.

## Datos de cliente: no

## Diagnóstico

1. **El síntoma.** Toda corrida cuyo actor es `dependabot[bot]` pide `self-hosted, xeon-ci`. Con el CI del Xeon apagado
   desde el 2-dic-2026 (`RUNNER_CI=github` en el repo, verificado con `gh variable list`), esos jobs quedan en cola 24 h y
   GitHub los cancela: la PR #432 tiene todos los checks en `fail` sin haber corrido (run 48655476058).
2. **Dónde está la regla.** La cláusula `|| github.actor == 'dependabot[bot]'` dentro de `runs-on`, en 17 lugares:
   - `.github/workflows/ci.yml`, 13 jobs: líneas 88, 269, 300, 405, 658, 698, 1038, 1075, 1127, 1246, 1294, 1757, 1882,
     forma R1 `((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]')`.
   - `.github/workflows/secretos.yml:39` y `.github/workflows/avd.yml:55`, forma R1.
   - `.github/workflows/apk.yml:64` y `:424`, forma R2 `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')`.
   Conteo medido con `grep -cF`: R1 = 13 + 1 + 1, R2 = 2. Ningún otro `runs-on` menciona al actor.
3. **Por qué existía (no era por secretos).** La introdujo `5104223e` («CI: las PR de Dependabot corren en las VMs
   efímeras del Xeon», 5-oct-2026). El motivo escrito en el commit es **la cuota de minutos de GitHub Actions agotada**.
   Antes de ese commit la regla era la contraria: Dependabot estaba **excluido** del Xeon con `github.actor !=
   'dependabot[bot]'` en cada `runs-on`, incluso con `RUNNER_CI=xeon` (diff de `docs/CI-RUNNERS-XEON.md:63` y de
   `tests/Feature/RunnersPropiosDelCiTest.php` en `5104223e`), porque es código de terceros sin revisar (cadena de
   suministro) que no debe ejecutarse en una máquina propia. La regla del 5-oct fue una concesión de costo que
   **desactivó** ese control. Hoy la org es de pago y `RUNNER_CI=github`.
4. **Decisión: se restituye el control original, reforzado.** En vez de solo quitar la cláusula, cada `runs-on` vuelve a
   excluir a Dependabot del runner propio, ahora también por quien dispara la corrida:
   `… && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]'`. Resultado: con
   `RUNNER_CI=github` todo va a GitHub (hoy), y si alguien vuelve a poner `RUNNER_CI=xeon` o pide `runner: xeon`, el
   código de Dependabot sigue en `ubuntu-latest`. Los demás controles quedan intactos:
   - *Secretos.* Las corridas disparadas por Dependabot no reciben secretos de Actions en ningún runner (lo impone
     GitHub) y el repo no tiene secretos de Dependabot (`gh secret list --app dependabot` vacío). El CI declara
     `permissions: contents: read` (`ci.yml:42-43`).
   - *Evidencia de la release.* `ya-probado` descarta las corridas de Dependabot (`ci.yml:191-200`, candado
     `tests/Feature/ReleaseSinRepetirLaSuiteTest.php:234`).
   - *Imagen y despliegue.* `imagen.yml:62-66` no construye ni despliega tras una corrida de Dependabot
     (`github.event.workflow_run.actor.login != 'dependabot[bot]'`, candado `tests/Feature/DespliegueTrasElCiTest.php:57`).
   - *Forks.* La condición `github.event.pull_request.head.repo.full_name == github.repository` sigue en cada `runs-on`.
   - *Runner del VPS.* `imagen.yml:263` (`desplegar`) y `sincronizar-apk-vps.yml:48` (`sincronizar`) son
     `[self-hosted, municipal]` con `environment: produccion`: el despliegue, no el CI; única excepción del candado.
5. **Jobs que no llevan la exclusión, y por qué no la necesitan** (el candado lo comprueba): `imagen.yml:construir`
   (`runs-on` en `imagen.yml:67`; el job solo corre si el `if` de `imagen.yml:62-66` descarta a Dependabot),
   `limpieza-cache.yml:limpiar` (`:59`, disparos `schedule` y `workflow_dispatch`) y `limpieza-ghcr.yml:limpiar` (`:49`,
   solo `workflow_dispatch`): Dependabot no puede disparar ninguno con su código.
6. **Tests que hoy fijan la regla vieja** (medido aplicando el cambio en un worktree desechable):
   - `tests/Feature/RunnersPropiosDelCiTest.php:34-36`: exige `github.actor == 'dependabot[bot]'` en cada job de `ci.yml`.
   - `tests/Feature/JobsLivianosEnGitHubTest.php:57-61` (`expresionDeRunnerAnteriorDelCi`) y la tabla de verdad
     (`:511-514`, `'Dependabot va al Xeon'`). Fallan 3 tests de ese archivo.
   `DespliegueTrasElCiTest`, `ReleaseSinRepetirLaSuiteTest`, `PuertaDelEmuladorAndroidCiTest`,
   `TopeDelJobDePestEnElCiTest`, `PermisosMinimosDeJobsCiTest`, `WorkflowRunRamaRealTest` y el resto de los 37 archivos de
   test que leen `.github/workflows/` o el runbook (lista exacta en el comando de 1d) pasan con el cambio.
7. **Comentarios que quedan falsos:** `ci.yml:52`, `ci.yml:425`, `apk.yml:57-58`, `imagen.yml:52`, `docs/CI-RUNNERS-XEON.md:85`.
8. **Evaluador disponible.** `tests/Support/ExpresionDeActions.php` evalúa expresiones de Actions con contexto plano y la
   semántica real de `&&`/`||` (`:159-181`); lo usa `tests/Unit/WorkflowRunRamaRealTest.php`. Los tests de `tests/Unit`
   no extienden el `TestCase` de Laravel (`tests/Pest.php:46-48`): el candado no necesita base de datos ni `.env`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar una cláusula en 17 expresiones `runs-on` y añadir un
  test de contrato; un arreglo de configuración no es un patrón.

## Resultado esperado tras el merge (léase antes de dar algo por resuelto)

- Las corridas de Dependabot dejan de quedar en cola: sus jobs se ejecutan en `ubuntu-latest`. El arquitecto lo
  comprueba en el run nuevo de la #432 (tras `@dependabot rebase`) mirando el runner de cada job.
- **No** basta para que la #432 quede verde: Dependabot no recibe `COMPOSER_GH_TOKEN`, así que los jobs que instalan el
  paquete privado `muni-graneros/laravel-muni-mfa` (`estaticos`, `tests`, `e2e`, `escenarios-terreno`, `e2e-android`)
  fallarán en la instalación con 404, por la credencial y no por el runner. El arquitecto no declara resuelta la #432
  en ese caso y reporta a César la decisión pendiente: crear `COMPOSER_GH_TOKEN` como secreto de Dependabot (PAT de solo
  lectura expuesto a corridas de Dependabot) o aceptar que esas PR se integran a mano.

## Reglas para el constructor

- Trabajas en `/home/cesar/ai-worktrees/seg-dependabot-runners`, rama `ci/dependabot-runners-github` (ya activa). No
  cambies de rama, no hagas push, no abras PR, no hagas merge.
- Sin Docker y sin `carga-segura`. `vendor/` ya está instalado (Tarea 0 lo comprueba). No imprimas ni escribas
  credenciales.
- Las ediciones son **reemplazos literales** con los scripts de abajo, nada más: no reformatees YAML ni toques otras
  líneas. Los scripts comprueban el número de apariciones y salen con error si no coincide: en ese caso para y repórtalo.
- Commits con `git commit --only -m "<mensaje>" -- <rutas>` (archivo nuevo: antes `git add -- <esa ruta>`), en español,
  sin ninguna atribución a IA. No corras `vendor/bin/pint --test` (lo prohíbe el `CLAUDE.md` del repo).
- Corre todo con `env -C /home/cesar/ai-worktrees/seg-dependabot-runners` y `bash $S/verificar.sh dependabot-runners-github <N> ...`.

## Tarea 0 — Dependencias

`bash $S/verificar.sh dependabot-runners-github 0 'test -x vendor/bin/pest && test -x vendor/bin/pint && git diff --quiet -- composer.json composer.lock'`
→ `exit=0`. Sin commit.

## Tarea 1 — Candado y arreglo de los `runs-on`

### 1a. Test nuevo, primero

Crea `tests/Unit/NingunJobAlRunnerPropioTest.php` con **este comando literal** (heredoc con delimitador entre comillas,
sin expansión; el archivo termina en `});` seguido de un único salto de línea; ya pasado por Pint, sin cambios;
sha256 `eb1de5d502e184e4c1112b514f15bf94cae882fafeb4f643ea242cb4d8e42255`):

```
cat > /home/cesar/ai-worktrees/seg-dependabot-runners/tests/Unit/NingunJobAlRunnerPropioTest.php <<'PHPFIN'
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;
use Tests\Support\ExpresionDeActions;

/*
 * Candado de los runners propios (Xeon `self-hosted`/`xeon-ci`/`xeon-android`, apagados desde el
 * 2-dic-2026 con la variable RUNNER_CI=github):
 *
 *  1. Con la configuración real ningún job cae en un runner propio, sea quien sea el actor.
 *  2. Una corrida de Dependabot (código de terceros sin revisar; actor o quien la disparó) NUNCA
 *     cae en un runner propio, ni siquiera si alguien vuelve a poner RUNNER_CI=xeon o pide
 *     `runner: xeon` a mano. Un commit de una persona en una rama `dependabot/*` cuenta como de
 *     esa persona: ese riesgo residual está escrito en docs/CI-RUNNERS-XEON.md.
 *  3. Ningún `runs-on` manda trabajo a un runner propio POR ser Dependabot. Esa regla existió
 *     (5-oct-2026, por la cuota de minutos agotada) y, con el Xeon apagado, dejaba las PR de
 *     Dependabot 24 h en cola hasta que GitHub las cancelaba.
 *
 * Las únicas excepciones son las dos instalaciones en el VPS municipal (`[self-hosted, municipal]`,
 * environment `produccion`): son el despliegue, no el CI. Las expresiones se EVALÚAN
 * (Tests\Support\ExpresionDeActions), no se buscan como texto.
 */

$raizDelRepo = dirname(__DIR__, 2);

/** @return array<string, array<string, mixed>> archivo => workflow */
$workflows = static function () use ($raizDelRepo): array {
    $todos = [];
    foreach (glob($raizDelRepo.'/.github/workflows/*.y*ml') ?: [] as $ruta) {
        $todos[basename($ruta)] = Yaml::parseFile($ruta);
    }
    ksort($todos);

    return $todos;
};

/** @return array<string, mixed> archivo:job => definición */
$jobs = static function () use ($workflows): array {
    $todos = [];
    foreach ($workflows() as $archivo => $workflow) {
        foreach (is_array($workflow['jobs'] ?? null) ? $workflow['jobs'] : [] as $nombre => $job) {
            $todos[$archivo.':'.$nombre] = $job;
        }
    }

    return $todos;
};

$desplieguesEnElVps = ['imagen.yml:desplegar', 'sincronizar-apk-vps.yml:sincronizar'];

/*
 * Jobs que Dependabot no puede disparar, por eso no llevan la exclusión en su `runs-on`. El test
 * «las excepciones de Dependabot» comprueba que el motivo sigue siendo cierto.
 */
$sinDisparoDeDependabot = ['imagen.yml:construir', 'limpieza-cache.yml:limpiar', 'limpieza-ghcr.yml:limpiar'];

/**
 * @param  list<string|null>  $runnerCis
 * @param  list<string|null>  $inputs
 * @param  list<array{0: string, 1: string}>  $actores  [actor, triggering_actor]
 * @return list<array<string, mixed>>
 */
$escenarios = static function (array $runnerCis, array $inputs, array $actores): array {
    $repo = 'Graneros-Municipalidad/seguridad-graneros';
    $lista = [];
    foreach ($runnerCis as $runnerCi) {
        foreach ([null, 'github'] as $liviano) {
            foreach (['ubuntu-4-cores', null] as $android) {
                foreach ($inputs as $input) {
                    foreach ($actores as [$actor, $disparo]) {
                        foreach (['push', 'pull_request', 'workflow_dispatch', 'schedule', 'workflow_run'] as $evento) {
                            foreach ([$repo, 'alguien/seguridad-graneros'] as $cabeza) {
                                $lista[] = [
                                    'vars.RUNNER_CI' => $runnerCi,
                                    'vars.RUNNER_CI_LIVIANO' => $liviano,
                                    'vars.RUNNER_ANDROID' => $android,
                                    'inputs.runner' => $input,
                                    'github.actor' => $actor,
                                    'github.triggering_actor' => $disparo,
                                    'github.event_name' => $evento,
                                    'github.repository' => $repo,
                                    'github.event.pull_request.head.repo.full_name' => $evento === 'pull_request' ? $cabeza : null,
                                ];
                            }
                        }
                    }
                }
            }
        }
    }

    return $lista;
};

$configuracionReal = static fn (): array => $escenarios(
    ['github', null],
    [null, 'auto', 'github'],
    [['muni-graneros', 'muni-graneros'], ['dependabot[bot]', 'dependabot[bot]'], ['dependabot[bot]', 'muni-graneros']],
);

$cualquierConfiguracionConDependabot = static fn (): array => $escenarios(
    ['github', null, 'xeon'],
    [null, 'auto', 'github', 'xeon'],
    [['dependabot[bot]', 'dependabot[bot]'], ['dependabot[bot]', 'muni-graneros'], ['muni-graneros', 'dependabot[bot]']],
);

/**
 * Las situaciones en que un `runs-on` elige un runner propio, o ninguno.
 *
 * @param  list<array<string, mixed>>  $situaciones
 * @return list<string>
 */
$conRunnerPropio = static function (mixed $runsOn, array $situaciones): array {
    $malas = [];
    foreach ($situaciones as $contexto) {
        $elegido = is_string($runsOn) && str_contains($runsOn, '${{')
            ? ExpresionDeActions::evaluar($runsOn, $contexto)
            : $runsOn;
        $etiquetas = array_map(
            static fn (mixed $etiqueta): string => strtolower(trim(is_scalar($etiqueta) ? (string) $etiqueta : '')),
            is_array($elegido) ? array_values($elegido) : [$elegido],
        );
        $propias = array_filter(
            $etiquetas,
            static fn (string $etiqueta): bool => $etiqueta === '' || $etiqueta === 'self-hosted' || str_starts_with($etiqueta, 'xeon'),
        );
        if ($propias !== []) {
            $malas[] = sprintf(
                'actor=%s disparo=%s evento=%s RUNNER_CI=%s RUNNER_CI_LIVIANO=%s runner=%s -> [%s]',
                $contexto['github.actor'],
                $contexto['github.triggering_actor'],
                $contexto['github.event_name'],
                $contexto['vars.RUNNER_CI'] ?? '(vacía)',
                $contexto['vars.RUNNER_CI_LIVIANO'] ?? '(vacía)',
                $contexto['inputs.runner'] ?? '(sin input)',
                implode(',', $etiquetas),
            );
        }
    }

    return array_values(array_unique($malas));
};

it('con la configuración real ningún job cae en un runner propio, sea quien sea el actor', function () use ($jobs, $desplieguesEnElVps, $configuracionReal, $conRunnerPropio): void {
    $situaciones = $configuracionReal();
    $revisados = 0;
    foreach ($jobs() as $clave => $job) {
        if (in_array($clave, $desplieguesEnElVps, true)) {
            continue;
        }
        expect(is_array($job) && array_key_exists('runs-on', $job))->toBeTrue("{$clave} no declara runs-on.");
        $malas = $conRunnerPropio($job['runs-on'], $situaciones);
        expect($malas)->toBe([], "{$clave} manda trabajo a un runner propio: ".($malas[0] ?? ''));
        $revisados++;
    }

    expect($revisados)->toBeGreaterThanOrEqual(20);
});

it('Dependabot nunca cae en un runner propio, ni con RUNNER_CI=xeon ni con runner: xeon', function () use ($jobs, $desplieguesEnElVps, $sinDisparoDeDependabot, $cualquierConfiguracionConDependabot, $conRunnerPropio): void {
    $situaciones = $cualquierConfiguracionConDependabot();
    $revisados = 0;
    foreach ($jobs() as $clave => $job) {
        if (in_array($clave, [...$desplieguesEnElVps, ...$sinDisparoDeDependabot], true)) {
            continue;
        }
        $malas = $conRunnerPropio(is_array($job) ? ($job['runs-on'] ?? '') : '', $situaciones);
        expect($malas)->toBe([], "{$clave} ejecuta código de Dependabot en un runner propio: ".($malas[0] ?? ''));
        $revisados++;
    }

    expect($revisados)->toBeGreaterThanOrEqual(17);
});

it('ningún runs-on manda trabajo a un runner propio por ser Dependabot', function () use ($jobs): void {
    foreach ($jobs() as $clave => $job) {
        $runsOn = is_array($job) ? ($job['runs-on'] ?? '') : '';
        $texto = is_string($runsOn) ? $runsOn : (string) json_encode($runsOn);
        expect(preg_match("/github\\.(triggering_)?actor\\s*==\\s*'dependabot/i", $texto))
            ->toBe(0, "{$clave} elige el runner propio para las corridas de Dependabot.");
    }
});

it('los únicos jobs en un runner propio son las dos instalaciones en el VPS, bajo el environment produccion', function () use ($jobs, $desplieguesEnElVps, $configuracionReal, $conRunnerPropio): void {
    $situaciones = $configuracionReal();
    $todos = $jobs();
    $conPropio = [];
    foreach ($todos as $clave => $job) {
        if ($conRunnerPropio(is_array($job) ? ($job['runs-on'] ?? '') : '', $situaciones) !== []) {
            $conPropio[] = $clave;
        }
    }
    sort($conPropio);
    expect($conPropio)->toBe($desplieguesEnElVps);

    foreach ($desplieguesEnElVps as $clave) {
        $job = $todos[$clave];
        $environment = is_array($job['environment'] ?? null) ? ($job['environment']['name'] ?? null) : ($job['environment'] ?? null);
        expect($job['runs-on'])->toBe(['self-hosted', 'municipal'])
            ->and($environment)->toBe('produccion', "{$clave} instala en el VPS sin el environment produccion.");
    }
});

it('las excepciones de Dependabot siguen sin poder dispararse con código de Dependabot', function () use ($workflows): void {
    $todos = $workflows();
    foreach (['limpieza-cache.yml', 'limpieza-ghcr.yml'] as $archivo) {
        $disparos = $todos[$archivo]['on'] ?? $todos[$archivo][true] ?? [];
        $nombres = is_array($disparos) ? array_keys($disparos) : [(string) $disparos];
        expect(array_diff($nombres, ['schedule', 'workflow_dispatch']))->toBe([], "{$archivo} ganó un disparo que Dependabot puede provocar.");
    }

    $construir = $todos['imagen.yml']['jobs']['construir'];
    expect((string) ($construir['if'] ?? ''))->toContain("github.event.workflow_run.actor.login != 'dependabot[bot]'");
});

it('el candado detecta la regla vieja que mandaba las PR de Dependabot al Xeon', function () use ($configuracionReal, $cualquierConfiguracionConDependabot, $conRunnerPropio): void {
    $vieja = <<<'EXPRESION'
        ${{ ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
        EXPRESION;
    $sinExclusion = <<<'EXPRESION'
        ${{ (inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
        EXPRESION;
    $nueva = <<<'EXPRESION'
        ${{ ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
        EXPRESION;

    $malas = $conRunnerPropio($vieja, $configuracionReal());

    expect($malas)->not->toBe([])
        ->and(array_filter($malas, static fn (string $s): bool => ! str_starts_with($s, 'actor=dependabot[bot] ')))->toBe([])
        ->and($conRunnerPropio($sinExclusion, $configuracionReal()))->toBe([])
        ->and($conRunnerPropio($sinExclusion, $cualquierConfiguracionConDependabot()))->not->toBe([])
        ->and($conRunnerPropio($nueva, $configuracionReal()))->toBe([])
        ->and($conRunnerPropio($nueva, $cualquierConfiguracionConDependabot()))->toBe([])
        ->and($conRunnerPropio(['self-hosted', 'xeon-ci'], $configuracionReal()))->not->toBe([])
        ->and($conRunnerPropio('ubuntu-latest', $configuracionReal()))->toBe([])
        ->and($conRunnerPropio('${{ vars.NO_EXISTE }}', $configuracionReal()))->not->toBe([]);
});
PHPFIN
```

Si `sha256sum -c` falla, borra el archivo y vuelve a crearlo con ese mismo comando; si vuelve a fallar, para y repórtalo.

Comprobación de identidad: `bash $S/verificar.sh dependabot-runners-github 1 'echo "eb1de5d502e184e4c1112b514f15bf94cae882fafeb4f643ea242cb4d8e42255  tests/Unit/NingunJobAlRunnerPropioTest.php" | sha256sum -c -'` → `exit=0`.

### 1b. Rojo (antes de tocar workflows)

Medido por el arquitecto sobre `5c601a8c`: fallan los tests 1-4 y pasan el 5 y el 6 (`Tests: 4 failed, 2 passed`).
El comando sale 1 solo con ese rojo exacto; cualquier otro resultado sale 0, `--rojo` lo rechaza y queda la evidencia:

```
bash $S/verificar.sh dependabot-runners-github 1 --rojo 'out=$(vendor/bin/pest tests/Unit/NingunJobAlRunnerPropioTest.php --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 25; [ "$rc" -ne 0 ] || exit 0; printf "%s" "$out" | command grep -qF "manda trabajo a un runner propio: actor=dependabot[bot]" || exit 0; printf "%s" "$out" | command grep -qF "ejecuta código de Dependabot en un runner propio" || exit 0; printf "%s" "$out" | command grep -qF "elige el runner propio para las corridas de Dependabot" || exit 0; printf "%s" "$out" | command grep -qE "Tests: +4 failed, 2 passed" || exit 0; exit 1'
```

### 1c. Arreglo (workflows y los dos tests que fijaban la regla vieja)

Ejecuta exactamente este script (sale 0 e imprime `ok`; cualquier `sys.exit` con mensaje = para y repórtalo):

```
python3 - /home/cesar/ai-worktrees/seg-dependabot-runners <<'PY'
import sys,pathlib
v=pathlib.Path(sys.argv[1])
EX=" && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]'"
R1o="((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]')"
R1n="((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon'))"+EX+")"
R2o="(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')"
R2n="(vars.RUNNER_CI == 'xeon'"+EX+")"
esperado={'ci.yml':(13,0),'secretos.yml':(1,0),'avd.yml':(1,0),'apk.yml':(0,2)}
for nombre,(a,b) in esperado.items():
    f=v/'.github/workflows'/nombre; t=f.read_text()
    if (t.count(R1o),t.count(R2o))!=(a,b): sys.exit(f"{nombre}: apariciones {(t.count(R1o),t.count(R2o))}, se esperaban {(a,b)}")
    f.write_text(t.replace(R1o,R1n).replace(R2o,R2n))
f=v/'tests/Feature/RunnersPropiosDelCiTest.php'; t=f.read_text()
old='''            // Dependabot va al Xeon (VM efímera sin LAN ni secretos) sin depender de `vars`; el fork no.
            ->and(str_contains($runsOn, "github.actor == 'dependabot[bot]'"))->toBeTrue("El job «{$nombre}» dejaría las PR de Dependabot en ubuntu-latest, donde la cuota se agota.")
            ->and(str_contains($runsOn, "github.actor != 'dependabot[bot]'"))->toBeFalse("El job «{$nombre}» excluye a Dependabot del runner propio.")
'''
new='''            // Dependabot (código de terceros) nunca va al Xeon, ni con RUNNER_CI=xeon; el fork tampoco.
            ->and(str_contains($runsOn, "github.actor != 'dependabot[bot]'"))->toBeTrue("El job «{$nombre}» mandaría las PR de Dependabot al runner propio.")
            ->and(str_contains($runsOn, "github.triggering_actor != 'dependabot[bot]'"))->toBeTrue("El job «{$nombre}» mandaría al runner propio una corrida que disparó Dependabot.")
            ->and(str_contains($runsOn, "github.actor == 'dependabot[bot]'"))->toBeFalse("El job «{$nombre}» manda las PR de Dependabot al runner propio.")
'''
if t.count(old)!=1: sys.exit("RunnersPropiosDelCiTest: bloque no encontrado una vez")
f.write_text(t.replace(old,new))
f=v/'tests/Feature/JobsLivianosEnGitHubTest.php'; t=f.read_text()
old="""        ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]') && (github.event_name"""
new="""        ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]') && (github.event_name"""
if t.count(old)!=1: sys.exit("JobsLivianos: expresión no encontrada una vez")
t=t.replace(old,new)
old="""        'Dependabot va al Xeon' => [
            'contexto' => $con(['github.actor' => 'dependabot[bot]']),
            'esperado' => $xeon,
        ],
"""
new="""        'Dependabot sin variables va a GitHub' => [
            'contexto' => $con(['github.actor' => 'dependabot[bot]']),
            'esperado' => 'ubuntu-latest',
        ],
        'Dependabot con RUNNER_CI=xeon sigue en GitHub' => [
            'contexto' => $con(['github.actor' => 'dependabot[bot]', 'vars.RUNNER_CI' => 'xeon']),
            'esperado' => 'ubuntu-latest',
        ],
        'una corrida que disparó Dependabot, con RUNNER_CI=xeon, sigue en GitHub' => [
            'contexto' => $con(['github.triggering_actor' => 'dependabot[bot]', 'vars.RUNNER_CI' => 'xeon']),
            'esperado' => 'ubuntu-latest',
        ],
"""
if t.count(old)!=1: sys.exit("JobsLivianos: escenario no encontrado una vez")
f.write_text(t.replace(old,new))
print("ok")
PY
```

Qué hace: en `ci.yml` (13), `secretos.yml` (1) y `avd.yml` (1) cambia R1 por
`((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]')`;
en `apk.yml` (2) cambia R2 por
`(vars.RUNNER_CI == 'xeon' && github.actor != 'dependabot[bot]' && github.triggering_actor != 'dependabot[bot]')`;
en `RunnersPropiosDelCiTest.php:34-36` exige la exclusión y prohíbe `github.actor == 'dependabot[bot]'`; en
`JobsLivianosEnGitHubTest.php` actualiza la expresión anterior y cambia el escenario `'Dependabot va al Xeon'` por tres
que esperan `ubuntu-latest` (sin variables, con `RUNNER_CI=xeon`, y con `triggering_actor` Dependabot).

### 1d. Verde

```
bash $S/verificar.sh dependabot-runners-github 1 'set -o pipefail; n=$(cat .github/workflows/*.yml | command grep -cF "github.actor == '"'"'dependabot[bot]'"'"'" || true); [ "$n" = 0 ] || { echo "quedan $n"; exit 99; }; out=$(vendor/bin/pest tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/DespliegueTrasElCiTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/EscenariosDeTerrenoEnElCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PuertaDelApkFirmadoTest.php tests/Feature/PuertaDeLasE2eDelBundleTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php tests/Unit/ChangelogTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Unit/FiltrosPorRutaDelCiTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MemoriaDeLaSuiteTest.php tests/Unit/NingunJobAlRunnerPropioTest.php tests/Unit/NodeDelApkEnVersionParcheadaTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/QueuePreforkSinZmqEnElCiTest.php tests/Unit/WorkflowApkSinCuotaDeArtefactosTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/WorkflowSincronizarApkTest.php --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 4; [ "$rc" -eq 0 ] || exit "$rc"; ! printf "%s" "$out" | command grep -q failed || exit 98; printf "%s" "$out" | command grep -E "^ *Tests:" | command grep -oE "[0-9]+ (warnings|passed)" | awk "{s+=\$1} END {exit !(s>=460)}" || exit 97'
```

(Equivale a: no queda ningún `github.actor == 'dependabot[bot]'` en los workflows; Pest sobre los **38 archivos de
test que leen `.github/workflows/` o el runbook** (lista obtenida con `grep -rlE "\.github/workflows|workflows/|CI-RUNNERS-XEON|
Dependabot también va al Xeon|Dependabot sí corre en el Xeon|o Dependabot\)|A diferencia del CI" tests --include=*.php`)
sale 0, sin `failed`, y con al menos 460 tests entre `passed` y `warnings`; los `warnings` vienen de que el worktree no
tiene `.env`.) Medido por el arquitecto: sobre `5c601a8c` sin cambios, los 37 archivos previos dan `294 warnings, 164
passed`, rc 0 (ningún fallo previo); con el cambio y el test nuevo, `294 warnings, 170 passed (3642 assertions)` → 464
tests, rc 0.

Commit: `git add -- tests/Unit/NingunJobAlRunnerPropioTest.php` y
`git commit --only -m "ci: Dependabot vuelve a GitHub y nunca a un runner propio, con candado que evalúa cada runs-on" -- tests/Unit/NingunJobAlRunnerPropioTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php .github/workflows/ci.yml .github/workflows/secretos.yml .github/workflows/avd.yml .github/workflows/apk.yml`

Alcance del commit:
`bash $S/verificar.sh dependabot-runners-github 1 'test "$(git diff HEAD~1 -- .github/workflows | command grep -c "^-  ")" = 17 && test "$(git diff HEAD~1 -- .github/workflows | command grep -c "^+  ")" = 17 && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/apk.yml .github/workflows/avd.yml .github/workflows/ci.yml .github/workflows/secretos.yml tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/NingunJobAlRunnerPropioTest.php "'` → `exit=0`.

## Tarea 2 — Comentarios y runbook

Ejecuta exactamente este script (sale 0 e imprime `ok`; si sale con mensaje, para y repórtalo):

```
python3 - /home/cesar/ai-worktrees/seg-dependabot-runners <<'PY'
import sys,pathlib
v=pathlib.Path(sys.argv[1])
reps=[
('.github/workflows/ci.yml',
 "# Dependabot también va al Xeon (VM efímera sin LAN ni Tailscale y sin secretos de Actions); las PR desde forks siguen yendo SIEMPRE a GitHub.\n",
 "# Dependabot (código de terceros sin revisar) NUNCA va al Xeon, ni con RUNNER_CI=xeon; las PR desde\n# forks tampoco. Candado: tests/Unit/NingunJobAlRunnerPropioTest.php.\n"),
('.github/workflows/ci.yml',
 "    # Con el Xeon como runner (RUNNER_CI=xeon o Dependabot) son 8 VM con MariaDB\n",
 "    # Con el Xeon como runner (RUNNER_CI=xeon) son 8 VM con MariaDB\n"),
('.github/workflows/apk.yml',
 "# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot también va al Xeon (VM efímera sin LAN ni Tailscale y sin\n# secretos de Actions); las PR desde forks siguen yendo SIEMPRE a GitHub.",
 "# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot NUNCA va al Xeon (código de terceros sin revisar),\n# ni con RUNNER_CI=xeon; las PR desde forks siguen yendo SIEMPRE a GitHub."),
('.github/workflows/imagen.yml',
 "# `xeon`; si no, `ubuntu-latest` de GitHub. A diferencia del CI, Dependabot NO\n",
 "# `xeon`; si no, `ubuntu-latest` de GitHub. Como en el CI, Dependabot NO\n"),
('docs/CI-RUNNERS-XEON.md',
 "| Código de un fork ejecutándose en el Xeon (Dependabot sí corre en el Xeon: VM efímera sin LAN ni Tailscale y sin secretos de Actions) | `runs-on` manda las PR de fork a `ubuntu-latest`;",
 "| Código de un fork o de Dependabot ejecutándose en el Xeon | `runs-on` manda a `ubuntu-latest` las PR de fork y toda corrida de Dependabot (actor o quien la disparó), también con `RUNNER_CI=xeon` (una rama `dependabot/*` con commits de una persona cuenta como de esa persona: con `RUNNER_CI=xeon`, revisar antes de empujar a ella);"),
('docs/CI-RUNNERS-XEON.md',
 "| `RunnersPropiosDelCiTest`; log del despachador («RECHAZADO») |\n| Repositorio público",
 "| `RunnersPropiosDelCiTest`, `NingunJobAlRunnerPropioTest`; log del despachador («RECHAZADO») |\n| Repositorio público"),
]
for ruta,de,a in reps:
    f=v/ruta; t=f.read_text(); n=t.count(de)
    if n!=1: sys.exit(f"{ruta}: {n} apariciones")
    f.write_text(t.replace(de,a))
print("ok")
PY
```

Verificación:

```
bash $S/verificar.sh dependabot-runners-github 2 '{ ! command grep -nF -e "Dependabot también va al Xeon" -e "o Dependabot)" -e "A diferencia del CI, Dependabot" -e "Dependabot sí corre en el Xeon" .github/workflows/ci.yml .github/workflows/apk.yml .github/workflows/imagen.yml docs/CI-RUNNERS-XEON.md && command grep -qF NingunJobAlRunnerPropioTest docs/CI-RUNNERS-XEON.md && command grep -qF NingunJobAlRunnerPropioTest .github/workflows/ci.yml && command grep -qF "Dependabot NUNCA va al Xeon" .github/workflows/apk.yml; } || { echo "comentarios o runbook sin actualizar"; exit 96; }; set -o pipefail; n=$(cat .github/workflows/*.yml | command grep -cF "github.actor == '"'"'dependabot[bot]'"'"'" || true); [ "$n" = 0 ] || { echo "quedan $n"; exit 99; }; out=$(vendor/bin/pest tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/DespliegueTrasElCiTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/EscenariosDeTerrenoEnElCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PuertaDelApkFirmadoTest.php tests/Feature/PuertaDeLasE2eDelBundleTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php tests/Unit/ChangelogTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Unit/FiltrosPorRutaDelCiTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MemoriaDeLaSuiteTest.php tests/Unit/NingunJobAlRunnerPropioTest.php tests/Unit/NodeDelApkEnVersionParcheadaTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/QueuePreforkSinZmqEnElCiTest.php tests/Unit/WorkflowApkSinCuotaDeArtefactosTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/WorkflowSincronizarApkTest.php --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 4; [ "$rc" -eq 0 ] || exit "$rc"; ! printf "%s" "$out" | command grep -q failed || exit 98; printf "%s" "$out" | command grep -E "^ *Tests:" | command grep -oE "[0-9]+ (warnings|passed)" | awk "{s+=\$1} END {exit !(s>=460)}" || exit 97'
```

→ `exit=0` (corre los mismos 38 archivos que 1d).

Commit: `git commit --only -m "docs(ci): los comentarios y el runbook dicen que Dependabot nunca va al Xeon" -- .github/workflows/ci.yml .github/workflows/apk.yml .github/workflows/imagen.yml docs/CI-RUNNERS-XEON.md`

## Tarea final — Formato, escáneres y alcance

Cada uno con `bash $S/verificar.sh dependabot-runners-github final '<cmd>'`:

1. `vendor/bin/pint --format agent tests/Unit/NingunJobAlRunnerPropioTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php && git diff --exit-code -- tests` → `exit=0` (medido: Pint no cambia nada).
2. `red-team-fuzzer .` → `exit=0` (salida 1 = hallazgo alto: para y repórtalo).
3. `universal-pattern-detector --with-semgrep .` → `exit=0` (igual).
4. `test -z "$(git status --porcelain --untracked-files=no)" && test "$(git diff --name-only 5c601a8c..HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/apk.yml .github/workflows/avd.yml .github/workflows/ci.yml .github/workflows/imagen.yml .github/workflows/secretos.yml docs/CI-RUNNERS-XEON.md tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/NingunJobAlRunnerPropioTest.php "` → `exit=0`.

Las suites completas (Pest 8 fragmentos, PHPStan, E2E) las verifica el arquitecto en la CI de GitHub de la PR
(`ci-github.sh`) tras el push.

## Fuera de alcance

- Retirar del todo el interruptor del Xeon (`RUNNER_CI=xeon`, input `runner: xeon`, `RUNNER_CI_LIVIANO`, ramas
  `ENTORNO=self-hosted` de los pasos y sus tablas de verdad). Es un interruptor explícito de una persona, con la variable
  en `github` no manda nada al Xeon (candado, test 1) y nunca manda código de Dependabot (test 2). Retirarlo es otro
  cambio, más grande, que decide César.
- `imagen.yml:67`, `limpieza-cache.yml:59` y `limpieza-ghcr.yml:49` no se tocan (ver Diagnóstico 5; el test 5 vigila que
  el motivo siga siendo cierto).
- El secreto `COMPOSER_GH_TOKEN` para Dependabot (ver «Resultado esperado tras el merge»): decisión de César.
- CHANGELOG: cambio de CI sin efecto para quien opera o despliega; la vuelta de la release 1.3.14 toca la cabecera del
  archivo en paralelo. No se añade entrada.
- `ya-probado` (`ci.yml:191-200`) y el `if` de `imagen.yml:62-66`: controles de seguridad que quedan intactos.
- **Riesgo residual (anotado en el runbook):** si una persona empuja un commit a una rama `dependabot/*` del repo,
  `github.actor` y `github.triggering_actor` son esa persona; con `RUNNER_CI=xeon` esa corrida iría al Xeon con la
  dependencia que trajo Dependabot. Cerrarlo exige `!startsWith(github.head_ref, 'dependabot/')`; el evaluador de
  `JobsLivianosEnGitHubTest.php:331-335` lanza un error ante cualquier función distinta de `fromJSON` y ese test compara
  la expresión literal (`Tests\Support\ExpresionDeActions` sí soporta `startsWith`): ampliarlo es otro cambio. Hoy
  `RUNNER_CI=github` y el riesgo no se materializa.

## Respuesta a la crítica de la ronda 1

1. Aceptada la opción (a): se mantiene y refuerza la exclusión de Dependabot (`actor` y `triggering_actor`); el test 2
   lo evalúa con `RUNNER_CI=xeon` y `runner: xeon`; el test 3 prohíbe solo `== 'dependabot`; la fila de la tabla espera
   `ubuntu-latest`; el runbook dice que Dependabot nunca corre en el Xeon. Se corrigió el diagnóstico (puntos 3-4).
2. El rojo sale 0 ante cualquier resultado distinto del esperado.
3. Conteo 17/17 y lista de archivos verificados con `verificar.sh`; identidad del test con `sha256sum -c`.
4. Sección «Resultado esperado tras el merge».
5. Superado por la ronda 3: mínimo de 460 tests sobre los 38 archivos.
6. Test pasado por Pint antes de sellar; la Tarea final usa `pint --format agent` + `git diff --exit-code`.
7. Verificación de la Tarea 2 con un `grep -q` por archivo.
## Respuesta a la crítica de la ronda 2

1. El grep negativo de la Tarea 2 se limita a los cuatro archivos editados.
2. La Tarea 1a da el comando literal (`cat > … <<'PHPFIN'`), el final de archivo (`});` + un `\n`) y qué hacer si el
   sha256 no cuadra. Hash recalculado tras cambiar el comentario del test (punto 3).
3. El runbook y el comentario del test dicen que un commit de una persona en una rama `dependabot/*` cuenta como de esa
   persona; el riesgo residual por `head_ref` queda en «Fuera de alcance».

## Respuesta a la crítica de la ronda 3

1. 1d y la Tarea 2 corren los 38 archivos de test que leen `.github/workflows/` o el runbook (incluye los 17 que nombró
   la crítica y el resto que da el grep), con mínimo de 460 tests. Medido en base y con el cambio: sin fallos previos.

## Respuesta a la crítica de la ronda 4

1. Las comprobaciones de texto de la Tarea 2 van en un grupo `{ …; } || { …; exit 96; }` que corta antes de Pest.
2. Un solo umbral en todo el plan: 460.

## Respuesta a la crítica de la ronda 5

1. `LC_ALL=C sort` en las comprobaciones de alcance de 1d y del paso 4 de la Tarea final.
2. Corregida la razón del riesgo residual por `head_ref`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La ronda 5 solo dejó dos objeciones menores (orden de `sort` según el idioma y una
razón mal atribuida en «Fuera de alcance»), ambas aplicadas arriba. Se sella con `ARQ_CRITICA_PLAN=0` según el brief
del 10-dic de César para tras la 5.ª ronda con solo objeciones menores.

PLAN_LISTO
