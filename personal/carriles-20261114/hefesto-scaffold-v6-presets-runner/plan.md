# Plan sellado — Carril `v6-presets-runner`: workflows plantilla de los presets fijados a `ubuntu-24.04` y con candado

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-presets-runner` · **Rama:** `bugfix/minimax-v6-presets-runner` · **Base:** `origin/develop` (`24a620c`).
- **Constructor:** MiniMax. **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude`.
- **Tipo de cambio:** una línea en cada uno de los 4 workflows plantilla de `presets/` y una prueba Pest nueva. No toca código de producción.

## Diagnóstico

Todo comprobado el 2026-11-14 en el worktree, ejecutando cada comando.

1. **Qué workflows plantilla copia el generador a los proyectos nuevos.** Se buscaron todos los archivos con `^jobs:` (fuera de `vendor/`, `node_modules/`, `.git/`, `.superpowers/`) y todo `runs-on` en `generador/`, `app/`, `resources/`, `docker/`, `config/`, `database/`, `schemas/`, `bin/`, `agent-harness/`, `e2e/`, `tools/`, `scaffold`; no existen `stubs/` ni `plantillas/`:
   - **Bajo `presets/` (alcance de este plan, 4 archivos):**
     - `presets/inertia-react/archivos/.github/workflows/consola.yml:59` `runs-on: ubuntu-latest` (sin `timeout-minutes`).
     - `presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml:23` `runs-on: ubuntu-latest`.
     - `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml:37` `runs-on: ubuntu-latest`.
     - `presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml:26` `runs-on: ubuntu-latest`.
   - **De la raíz que viajan al proyecto generado** (`generador/Operaciones/Exclusiones.php:114-125` solo excluye `generador.yml`, `core-rs.yml`, `gateway-go.yml`, `data-py.yml`, `base-images.yml`): `ci.yml`, `preview.yml`, `supply-chain.yml`, `desplegar.yml`, `migrar.yml` y (no figura excluido) `core-wasm.yml`; y los tres que copian los presets `rust-wasm`, `go-gateway` y `polars` (`presets/rust-wasm/Preset.php:22`, `presets/go-gateway/Preset.php:22`, `presets/polars/Preset.php:22`). **Todos son de `.github/workflows/` raíz: los fija el carril `v6-ci-nucleo` (plan en `/tmp/ai-worktrees/hefesto-scaffold-antigravity-v6-ci-nucleo/.superpowers/minimax/v6-ci-nucleo/plan.md`, Tarea 2, y su `tests/Feature/CiDelNucleoTest.php`, que cubre 9 workflows hospedados). Este plan NO los toca.** `desplegar.yml` y `migrar.yml` usan runner propio `[self-hosted, isla-<slug>]` (los fija `tests/Feature/WorkflowDeDespliegueTest.php:29-37`).
   - No hay otra fuente: el único `runs-on` fuera de esos árboles es una frase en un comentario de `generador/Consola/ComandoProvision.php:224` (no es una clave YAML de línea).
2. **`ubuntu-latest` pasó a Ubuntu 26.04** y rompió el CI de otro repo del ecosistema (sudo-rs, uutils). Cada proyecto generado con estos presets hereda ese riesgo. Decisión de versión idéntica a la del carril `v6-ci-nucleo` (su plan, «Decisiones de diseño»): `ubuntu-24.04`.
3. **`tools/security/check-workflow-policy.sh` YA cubre las plantillas de presets** (líneas 14-16 y 45-50: su `find` recorre `.github/workflows` y `$root/presets`, `-path '*/.github/workflows/*'`): `permissions:` de nivel superior (línea 18), sin `read-all`/`write-all` (23), acciones con SHA de 40 caracteres (28-34), sin `pull_request_target` (36), sin `curl|sh` / `wget|sh` (41). Comprobado: `bash tools/security/check-workflow-policy.sh` → `Política de workflows OK…`, sale 0, y los 4 archivos de preset están dentro. **No revisa `runs-on`**, ni `sh <(curl …)`, ni `permissions:` declarado solo por job. Se agrega el candado equivalente en Pest (no se edita el script: lo toca la Tarea 2 del carril `v6-ci-nucleo` a través de `check-toolchain-pins.sh` y evitarlo previene un conflicto; el script ya cubre lo suyo).
4. **Estado actual de las 4 plantillas contra esas reglas (comprobado):** `actionlint` sobre cada una sale 0; las 4 declaran `permissions:` (`consola.yml:49`, `terreno-…:13`, `astro-…:26`, `python-fastapi.yml:16`); todas las acciones `uses:` tienen SHA de 40 caracteres (checkout `3d3c42e…`, setup-node `949feb2…`, upload-artifact `cf430e0…`, wrangler-action `953926a…`); ninguna usa `curl|sh`. **El único incumplimiento real es `runs-on: ubuntu-latest`.** Ninguna usa runner self-hosted.
5. **Pruebas existentes que fijan el contenido de estas plantillas: ninguna.** `grep -rln ubuntu tests docs presets` solo devuelve tres pruebas del CI raíz (`CiInstalaNodeParaGenerarConConsolaTest`, `HookPreCommitConPhpExcluidoTest`, `HookPrePushTest`, comentarios sobre `ci.yml`) y los 4 workflows. `tests/Generador/Nucleo/PresetsRealesTest.php`, `FrontendAstroReactTest.php`, `PresetsDelNucleoPoliglotaTest.php` y `WorkflowGeneraUnProyectoTest.php` usan los presets sin fijar `runs-on`. No hay checksums de los archivos de preset (`presets/*/preset.json` no los llevan). No se necesita autorizar el cambio de ningún test existente.
6. **Línea base (comprobado el 2026-11-14 tras `composer install --no-interaction`):** `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh presets_base tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/FrontendAstroReactTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Feature/WorkflowDeDespliegueTest.php` → **59 passed**. `tests/Generador/CmsAstroContractTest.php` NO se usa como línea base: su caso de la suite Node falla en este equipo con `127` (la imagen `hefesto-php-runtime:local` no trae `node`), con o sin este cambio.
7. **La prueba nueva se probó antes de entregar el plan** (copiada a `tests/Feature/`, ejecutada y retirada del árbol): rojo con el comando de la Tarea 1 = **4 failed, 11 passed**; los 4 fallos son exactamente los `runs-on` de las 4 plantillas (`runs-on debe ser ubuntu-24.04`). Con las 4 plantillas en `ubuntu-24.04` (copia desechable fuera del árbol: el hook del arquitecto impide editar presets) se verificó que cada `runs-on` leído por el mismo analizador YAML devuelve `ubuntu-24.04` y que `actionlint` sobre las 4 sale 0. Pint de la prueba: `passed`. PHPStan (`phpstan.neon` del repo, que sí analiza `tests/`) sobre el archivo: `No errors`. Los dos patrones de `curl|sh` y `sh <(curl …)` se comprobaron con cuatro cadenas (dos positivas, una de proceso sustituido, una negativa `curl -o a x && echo ok`).
8. **Dos trampas de Pest ya resueltas en el código del plan (no las reintroduzcas):** los datasets se evalúan al cargar el archivo, antes de arrancar Laravel, así que `base_path()` falla con `Call to undefined method Illuminate\Container\Container::basePath()` — la prueba usa `dirname(__DIR__, 2)` (función `rutaDePlantillas`) y datasets perezosos `->with(fn (): array => …)`; y PHPStan marca `foreach.emptyArray` si se itera la constante vacía `PLANTILLAS_CON_RUNNER_PROPIO` directamente — se accede por la función `plantillasConRunnerPropio()`.

## Decisiones de diseño

- **`ubuntu-24.04`, no `ubuntu-latest` ni `ubuntu-26.04`**: la misma decisión del carril `v6-ci-nucleo` (24.04 es LTS, fue el `latest` hasta hace poco, los toolchains los instalan las acciones y no dependen del sistema, y es la versión fija reciente que `actionlint` conoce). Subir de versión será un cambio explícito y su propio commit.
- **Candado solo sobre `presets/`; los workflows de la raíz los cubre `CiDelNucleoTest` del carril `v6-ci-nucleo`.** Una prueba que exigiera `ubuntu-24.04` también en `.github/workflows/` raíz quedaría en rojo en esta rama (esos archivos aún dicen `ubuntu-latest` y no se pueden tocar aquí). Cuando ambas ramas estén en `develop`, la cobertura es completa: los 9 hospedados de la raíz (incluidos los que viajan o que un preset copia) + los 4 de presets. Queda como seguimiento anotado en `## Fuera de alcance`.
- **Prueba nueva en archivo propio** (`tests/Feature/PlantillasDeWorkflowsDePresetsTest.php`), no en `CiDelNucleoTest.php`: ese archivo lo crea el otro carril y editarlo aquí produciría un conflicto de fusión. Todas las funciones y constantes llevan prefijo `plantilla…`/`PLANTILLAS_…`/`RUNNER_FIJO_DE_PLANTILLAS`/`rutaDePlantillas` para no chocar con las del otro archivo (`workflowDeCi`, `disparadoresDe`, `pasosDe`, `ordenesDe`, `WORKFLOWS_HOSPEDADOS`) ni con las de `WorkflowDeDespliegueTest` (`workflowDe`, `textoDelWorkflow`), porque Pest carga todos los archivos en el mismo proceso.
- **Descubrimiento dinámico** de las plantillas (Symfony Finder sobre `presets/**/.github/workflows/*.yml`), con un caso que exige que aparezcan las 4 conocidas (para que el candado no pase en vacío si el Finder se rompe). Un preset nuevo con workflow queda cubierto sin tocar la prueba.
- **Lista explícita de plantillas con runner propio** (`PLANTILLAS_CON_RUNNER_PROPIO`, ruta → motivo), **vacía hoy** porque ninguna plantilla de preset usa self-hosted; se deja la estructura porque el encargo la pide y un preset de isla futuro la necesitará. Una entrada que ya no usa runner propio o ya no existe hace fallar la prueba (no se pudre en silencio).
- **Segundo descubrimiento: «no hay otra fuente de workflows»**. Un caso falla si aparece una línea `runs-on:` (clave YAML) en `generador/`, `app/`, `resources/`, `docker/`, `config/`, `database/`, `schemas/`, `stubs/`, `plantillas/` o `agent-harness/`. Si el generador empieza a emitir workflows desde un heredoc de PHP o un stub, la prueba obliga a cubrirlos. Hoy pasa (comprobado).
- **Se replican en Pest las reglas del script de política para las plantillas** (permisos, SHA, `curl|sh`, `pull_request_target`) y se agregan las que el script no tiene (`runs-on`, `sh <(curl …)`, `permissions:` por job). No se edita el script (ver Diagnóstico 3). El duplicado es deliberado y mínimo: la imagen de PHP de este equipo no trae `bash`, así que Pest no puede ejecutar el script.
- **Fuera de las reglas pedidas, y sin cambiar:** `consola.yml` no tiene `timeout-minutes` (las otras 3 sí); la imagen `container: python:3.12.9-slim` de `python-fastapi.yml:28` no está fijada por digest. Ninguna es parte de este encargo; quedan anotadas en `## Fuera de alcance`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un cambio de una línea en cuatro archivos de configuración y una prueba que lee YAML: no hay jerarquías de objetos, familias de algoritmos intercambiables ni tres casos concretos que justifiquen una abstracción.

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero la prueba (rojo con `verificar.sh <slug> <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `verificar.sh <slug> <N> '<cmd>'`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. El slug es `v6-presets-runner`.
- Un commit local por tarea con `git commit --only -- <rutas>`; mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. Si el hook de pre-commit rechaza, se corrige la causa. Nada de `rebase`, `squash` ni `--amend`.
- **No tocar:** `.github/workflows/` de la raíz (otro carril, `v6-ci-nucleo`, ya los fija y agrega `tests/Feature/CiDelNucleoTest.php`), `generador/Operaciones/Exclusiones.php` ni `presets/rust-wasm/preset.json` (otro carril, `v6-coherencia`), `tools/security/*`, `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude`, el arnés de revisión. No `push`, PR ni merge. No instalar toolchains. No tocar contenedores en marcha ni los `scaffold-laravel-filament-pwa-app-*` (son de otra entidad).
- **Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/v6-presets-runner/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.**
- Toda acción de `uses:` sigue fijada por SHA de 40 caracteres; `permissions:` explícito; nada de `curl … | sh` / `wget … | sh`. Este plan no agrega ni cambia ninguna acción.
- Pest desde el worktree: `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh <nombre[a-z0-9_]> <args>` (db y redis del stack `hefesto-scaffold` ya están arriba; esa imagen no trae bash, git ni node). Nunca `make test`. El worktree nace sin `vendor/`: `composer install --no-interaction` primero. Pint y PHPStan en el host: `./vendor/bin/pint --test <archivo>`, `./vendor/bin/phpstan analyse --memory-limit=2G <archivo>`.
- Las pruebas del plan son el contrato: se les puede pasar el formateador (Pint) y hacer el ajuste mínimo que exija el linter, pero **no se cambian, quitan ni debilitan casos ni aserciones**. Si un caso parece equivocado: `bloqueo.md` con la evidencia.
- Los bloques de código de este plan son la fuente exacta: se pegan tal cual (conservando comentarios y comillas).
- Si el hook del entorno rechaza un comando compuesto largo, se parte en comandos simples.

## Tarea 1

**Prueba de las plantillas de workflow de los presets y fijado de sus 4 `runs-on` a `ubuntu-24.04`.**

Archivos:
- `tests/Feature/PlantillasDeWorkflowsDePresetsTest.php` (nuevo).
- `presets/inertia-react/archivos/.github/workflows/consola.yml` (editar `runs-on`).
- `presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml` (editar `runs-on`).
- `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml` (editar `runs-on`).
- `presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml` (editar `runs-on`).

**1. Prueba primero** — `tests/Feature/PlantillasDeWorkflowsDePresetsTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Finder\Finder;
use Symfony\Component\Yaml\Yaml;

/**
 * Candado de los workflows PLANTILLA que el generador copia a los proyectos
 * nuevos (presets/<preset>/archivos/**\/.github/workflows/*.yml). Cada sistema
 * nuevo nace con lo que estas plantillas digan: un `ubuntu-latest` que se
 * mueva de versión sin aviso rompe el CI de todos los proyectos generados.
 *
 * Los workflows de la raíz (.github/workflows) los cubre CiDelNucleoTest; los que
 * un preset copia desde la raíz (core-rs, gateway-go, data-py) son esos mismos.
 */
const RUNNER_FIJO_DE_PLANTILLAS = 'ubuntu-24.04';

/**
 * Plantillas que corren en un runner propio (self-hosted) y por eso no llevan
 * una versión de Ubuntu de GitHub. Clave: ruta relativa a la raíz; valor: motivo.
 * Hoy ninguna plantilla de preset usa runner propio. Una entrada sobrante, que
 * ya no usa runner propio o ya no existe, hace fallar el test.
 *
 * @var array<string, string>
 */
const PLANTILLAS_CON_RUNNER_PROPIO = [];

/** @return array<string, string> */
function plantillasConRunnerPropio(): array
{
    return PLANTILLAS_CON_RUNNER_PROPIO;
}

/** Los datasets se evalúan antes de arrancar la aplicación: no se puede usar base_path(). */
function rutaDePlantillas(string $relativa): string
{
    return dirname(__DIR__, 2).'/'.$relativa;
}

/** @return list<string> rutas relativas a la raíz del repo */
function plantillasDeWorkflowDePresets(): array
{
    $rutas = [];
    $archivos = Finder::create()->files()->in(rutaDePlantillas('presets'))
        ->ignoreDotFiles(false)->ignoreVCS(true)->exclude(['node_modules', 'vendor'])
        ->path('#(^|/)\.github/workflows/#')->name('/\.ya?ml$/')->sortByName();

    foreach ($archivos as $archivo) {
        $rutas[] = 'presets/'.str_replace('\\', '/', $archivo->getRelativePathname());
    }

    return $rutas;
}

/** @return array<mixed> */
function plantillaDeWorkflowParseada(string $ruta): array
{
    $workflow = Yaml::parseFile(rutaDePlantillas($ruta));
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/** Sin comentarios YAML: los comentarios explican justo lo que está prohibido. */
function plantillaDeWorkflowSinComentarios(string $ruta): string
{
    return (string) preg_replace('/^\s*#.*$/m', '', (string) file_get_contents(rutaDePlantillas($ruta)));
}

/** @return array<string, array{string}> */
function plantillasDeWorkflowParaDataset(): array
{
    $dataset = [];
    foreach (plantillasDeWorkflowDePresets() as $ruta) {
        $dataset[$ruta] = [$ruta];
    }

    return $dataset;
}

it('encuentra las plantillas de workflow de los presets', function (): void {
    // Si el descubrimiento se rompe (ruta, Finder), los demás casos pasarían en vacío.
    expect(plantillasDeWorkflowDePresets())->toContain(
        'presets/inertia-react/archivos/.github/workflows/consola.yml',
        'presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml',
        'presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml',
        'presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml',
    );
});

it('toda plantilla de workflow de un preset fija el runner a ubuntu-24.04, salvo las de runner propio listadas', function (string $ruta): void {
    foreach (plantillaDeWorkflowParseada($ruta)['jobs'] as $job => $definicion) {
        $runner = $definicion['runs-on'] ?? null;

        if (array_key_exists($ruta, plantillasConRunnerPropio())) {
            expect($runner)->toBeArray("{$ruta}, job {$job}: figura en PLANTILLAS_CON_RUNNER_PROPIO pero ya no usa un runner propio")
                ->and($runner[0] ?? null)->toBe('self-hosted');

            continue;
        }

        expect($runner)->toBe(RUNNER_FIJO_DE_PLANTILLAS, "{$ruta}, job {$job}: runs-on debe ser ".RUNNER_FIJO_DE_PLANTILLAS.' (ni ubuntu-latest ni un runner sin versión)');
    }
})->with(fn (): array => plantillasDeWorkflowParaDataset());

it('la lista de plantillas con runner propio no tiene entradas muertas', function (): void {
    foreach (plantillasConRunnerPropio() as $ruta => $motivo) {
        expect(is_file(rutaDePlantillas($ruta)))->toBeTrue("{$ruta} figura en PLANTILLAS_CON_RUNNER_PROPIO pero no existe");
        expect($motivo)->not->toBe('', "{$ruta}: falta el motivo");
    }
    expect(plantillasConRunnerPropio())->toBeArray();
});

it('toda plantilla de workflow de un preset declara permissions y fija cada acción por SHA de 40 caracteres', function (string $ruta): void {
    $workflow = plantillaDeWorkflowParseada($ruta);
    $texto = plantillaDeWorkflowSinComentarios($ruta);

    $declara = array_key_exists('permissions', $workflow);
    foreach ($workflow['jobs'] as $definicion) {
        $declara = $declara || array_key_exists('permissions', $definicion);
    }
    expect($declara)->toBeTrue("{$ruta}: sin permissions: explícito");
    expect($texto)->not->toMatch('/permissions:\s*(read-all|write-all)\b/', "{$ruta}: permisos globales read-all/write-all");

    preg_match_all('/^\s*-?\s*uses:\s*(\S+)/m', $texto, $usos);
    foreach ($usos[1] as $uso) {
        if (str_starts_with($uso, './')) {
            continue;
        }
        expect($uso)->toMatch('/@[0-9a-f]{40}$/', "{$ruta}: la acción {$uso} no está fijada por SHA de 40 caracteres");
    }
})->with(fn (): array => plantillasDeWorkflowParaDataset());

it('ninguna plantilla de workflow de un preset descarga y ejecuta un instalador remoto ni usa pull_request_target', function (string $ruta): void {
    $texto = plantillaDeWorkflowSinComentarios($ruta);

    expect($texto)->not->toMatch('/\b(curl|wget)\b[^\n|]*\|\s*(sudo\s+)?(ba|da|z)?sh\b/', "{$ruta}: curl/wget | sh")
        ->and($texto)->not->toMatch('/\b(ba|da|z)?sh\s*<\(\s*(curl|wget)\b/', "{$ruta}: sh <(curl ...)")
        ->and($texto)->not->toContain('pull_request_target');
})->with(fn (): array => plantillasDeWorkflowParaDataset());

it('no hay otra fuente de workflows plantilla fuera de presets/ y de .github/workflows', function (): void {
    // Si el generador empieza a copiar workflows desde otro sitio (stubs, plantillas,
    // un heredoc en PHP), este test obliga a cubrirlo con el candado de arriba.
    $directorios = array_values(array_filter(
        ['generador', 'app', 'resources', 'docker', 'config', 'database', 'schemas', 'stubs', 'plantillas', 'agent-harness'],
        fn (string $d): bool => is_dir(rutaDePlantillas($d)),
    ));

    $encontrados = [];
    foreach (Finder::create()->files()->in(array_map('rutaDePlantillas', $directorios))->exclude(['node_modules', 'vendor', 'target', '.venv'])->ignoreDotFiles(false) as $archivo) {
        if ($archivo->getSize() > 1_000_000) {
            continue;
        }
        if (preg_match('/^\s*-?\s*runs-on:/m', (string) file_get_contents($archivo->getRealPath())) === 1) {
            $encontrados[] = $archivo->getRelativePathname();
        }
    }

    expect($encontrados)->toBe([], 'Un archivo con «runs-on:» fuera de presets/ y .github/workflows: agrégalo al candado de plantillas.');
});
```

**2. Cambio de los 4 workflows plantilla:** en cada uno, la línea `    runs-on: ubuntu-latest` pasa a `    runs-on: ubuntu-24.04` (una aparición por archivo, 4 en total). Comando exacto, desde la raíz del worktree:

```bash
sed -i 's/runs-on: ubuntu-latest/runs-on: ubuntu-24.04/' presets/inertia-react/archivos/.github/workflows/consola.yml presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml
```

No se toca nada más de esos archivos (ni acciones, ni `permissions:`, ni `timeout-minutes`, ni `container:`).

Verificación:
- Rojo (Pest escrito, workflows sin cambiar): `bash $S/verificar.sh v6-presets-runner 1 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh plantillas_runner tests/Feature/PlantillasDeWorkflowsDePresetsTest.php'` → **4 failed, 11 passed** (comprobado); los 4 fallos son `runs-on debe ser ubuntu-24.04` de las cuatro plantillas.
- Verde: `bash $S/verificar.sh v6-presets-runner 1 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh plantillas_runner tests/Feature/PlantillasDeWorkflowsDePresetsTest.php && actionlint presets/inertia-react/archivos/.github/workflows/consola.yml presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml && bash tools/security/check-workflow-policy.sh && ./vendor/bin/pint --test tests/Feature/PlantillasDeWorkflowsDePresetsTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/PlantillasDeWorkflowsDePresetsTest.php'`
- Salida esperada: Pest **15 passed** o más (la cifra es un mínimo), `actionlint` sin salida (sale 0; sus 4 archivos se pasan por ruta, NO se corre `actionlint` sin argumentos porque los workflows raíz tienen una etiqueta de runner propio que este carril no declara), `Política de workflows OK…`, Pint `passed`, PHPStan `[OK] No errors`.
- Suites vecinas que no deben romperse: `bash $S/verificar.sh v6-presets-runner 1 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh presets_vecinos tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/FrontendAstroReactTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Feature/WorkflowDeDespliegueTest.php'` → 59 passed o más (línea base comprobada). No incluir `CmsAstroContractTest` (falla por `node` ausente en la imagen, ajeno al cambio).

Criterios de aceptación: la prueba nueva pasa; `git diff --stat origin/develop` muestra solo los 4 workflows (una línea cada uno) y el archivo de prueba; `grep -rn 'runs-on: ubuntu-latest' presets` no imprime nada (comprobado que hoy los únicos «ubuntu» bajo `presets/` son esas 4 líneas, ninguna en comentario); ningún archivo de `.github/workflows/` raíz, `generador/` ni `tools/` aparece en el diff.

## Verificación final (antes de `revisar`)

`bash $S/verificar.sh v6-presets-runner final 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh plantillas_runner_final tests/Feature/PlantillasDeWorkflowsDePresetsTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/FrontendAstroReactTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Feature/WorkflowDeDespliegueTest.php && actionlint presets/inertia-react/archivos/.github/workflows/consola.yml presets/terreno/archivos/.github/workflows/terreno-cloudflare-pages.yml presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml presets/python-fastapi/archivos/services/automation/.github/workflows/python-fastapi.yml && bash tools/security/check-workflow-policy.sh && ./vendor/bin/pint --test tests/Feature/PlantillasDeWorkflowsDePresetsTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/PlantillasDeWorkflowsDePresetsTest.php && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida 1 de los dos escáneres = hallazgo alto: se corrige. No prueban ausencia de vulnerabilidades. Revisión: `ARQUITECTO_CADENA=codex,claude bash $S/claude-arquitecto.sh revisar v6-presets-runner`.

## Fuera de alcance

- **Los workflows de `.github/workflows/` raíz** (incluidos los que viajan al proyecto generado: `ci.yml`, `preview.yml`, `supply-chain.yml`, `core-wasm.yml`; los que un preset copia: `core-rs.yml`, `gateway-go.yml`, `data-py.yml`; y los de runner propio `desplegar.yml` y `migrar.yml`): carril `v6-ci-nucleo`.
- `generador/Operaciones/Exclusiones.php` y `presets/rust-wasm/preset.json`: carril `v6-coherencia`. Observación para ese carril: `core-wasm.yml` no figura entre los excluidos de `Exclusiones.php:114-125` ni lo copia ningún preset, así que viaja en el árbol base de un proyecto generado; que lo decidan allí.
- Seguimiento tras fusionar ambos carriles: si se quiere un solo candado, mover `RUNNER_FIJO_DE_PLANTILLAS` y el descubrimiento a un único archivo que recorra raíz + presets. No se hace aquí porque dejaría esta rama en rojo.
- Añadir `timeout-minutes` a `consola.yml` (las otras 3 plantillas lo traen) y fijar por digest la imagen `container: python:3.12.9-slim` de `python-fastapi.yml:28`: mejoras reales pero distintas de este encargo.
- Extender `tools/security/check-workflow-policy.sh` con `runs-on` o con `sh <(curl …)`: lo cubre la prueba Pest; el script lo reescribe el carril `v6-ci-nucleo` (junto a `check-toolchain-pins.sh`) y tocarlo aquí invita a un conflicto.
- Subir a otra versión de Ubuntu: será un cambio explícito aparte.
- `push`, PR, merge, `docker push`, cambios en `CHANGELOG.md`.

PLAN_LISTO
