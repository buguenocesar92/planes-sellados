# seg-ci-docs-filtro — PRs de solo documentación con CI, y documentación exenta de E2E

Worktree `/home/cesar/ai-worktrees/seg-ci-docs-filtro`, rama `ci/docs-filtro-y-listo`. Base: `80ef7e9f` (develop).

## Diagnóstico

- `.github/workflows/ci.yml:26-33` pone `paths-ignore` en `pull_request` (`docs/**`, `**.md`, `manuales/**`, `videos/**`, `**.mp4`, `**.webm`).
  - Un PR que solo toca esas rutas no dispara el workflow, y nunca aparece «CI listo». Si «CI listo» pasa a ser check obligatorio, esos PR quedan esperando para siempre.
  - Hoy un cambio de documentación entra sin Pest, y hay 25 tests que leen `docs/`, `CHANGELOG.md` o `README.md`: `CapturasDelManualTest`, `ManualesReemplazadosTest`, `ChangelogTest`, `QueuePreforkRunbookDeEncendidoTest`, entre otros. Si uno de esos documentos se rompe, no lo detecta nadie.
- El `paths-ignore` de `push` (`ci.yml:17-24`) no cambia: el push no tiene checks obligatorios.
- `tools/ci/cambios-por-ruta.sh:15`: `EXENTOS_DE_E2E` no incluye `docs/`. Un PR con `docs/` + `tests/Unit/` corre E2E sin necesidad (lo mostró la demo #418).
  - **Solo se exime `docs/`**, como pide la orden. `CHANGELOG.md`, `README.md`, `.superpowers/`, `manuales/` y `videos/` siguen corriendo E2E:
    - el prefijo se compara con `"$prefijo"*`, así que un nombre de archivo exacto también eximiría `README.mdx`;
    - `.superpowers/` es el destino de las capturas de varios specs;
    - `manuales/` y `videos/` no están en `.dockerignore` y entran en la imagen (`Dockerfile:202`, `COPY . .`).
  - `docs/` puede quedar exento de E2E porque ni la app ni el E2E del CI lo nombran en código. Ojo: el job `e2e` levanta la app **desde el checkout** (`ci.yml:765-781`, `:808`), no desde la imagen, así que `.dockerignore` no sirve de argumento.
  - Comprobado por el arquitecto antes de sellar, con la misma regex del candado nuevo (un literal entre comillas que sea `docs` o tenga `/docs` como segmento, fuera de comentarios):
    - `grep -rnE "['\"\`]([^'\"\`]*/)?docs(/[^'\"\`]*)?['\"\`]" app routes config bootstrap resources vite*.config.* package.json e2e --include=*.php --include=*.ts --include=*.tsx --include=*.js --include=*.mjs --include=*.cjs --include=*.json --exclude-dir=node_modules`, sin `e2e/manual/`, `manual.config`, `build-manual`/`build-video` ni líneas de comentario (`*`, `//`, `/*`, `#`, `|`): **sale vacío**.
    - Las dos menciones que quedan antes de quitar los comentarios son de `config/privacidad.php:56,68`, dentro del bloque de comentario `| …`.
  - El job `e2e` también migra y siembra (`migrate --force --seed`). En `database/` y `lang/` hay una sola mención en código: `database/migrations/2026_10_03_200000_reparar_candados_omitidos_con_driver_mariadb.php:45` (`DIAGNOSTICO`). Es una ruta que solo aparece en un mensaje de error (`:119`) y nunca se lee. El candado la deja en una lista blanca con su línea exacta.
  - **Tailwind sí mira `docs/`.** `resources/css/app.css:1` es `@import 'tailwindcss';` sin `source(none)`, así que la detección automática de fuentes también recorre `docs/**/*.md`. Un cambio de documentación puede agregar utilidades al CSS que arma el job `e2e`. Se acepta: solo agrega clases que ninguna vista usa y no cambia la cascada de las que sí se usan. Poner `source(none)` queda fuera de alcance.
  - Vitest (`npm run test:js`, que incluye los `e2e/*.vitest.ts`) corre en el job `tests` (`ci.yml:540-542`), que depende de `pest`, no de `e2e`. Por eso el candado no mira `*.test.*` ni `*.vitest.*`.
  - Las únicas lecturas de `docs/` en `e2e/` son las del manual: `e2e/manual/**`, `e2e/manual.config.ts`, `e2e/build-manual.mjs` y `e2e/build-video.mjs`. Usan `e2e/manual.config.ts`, que el CI no corre: el CI usa `e2e/playwright.config.ts`, `testDir: './tests'`.
  - El test nuevo de la Tarea 1 lo deja fijado: si la app o el E2E del CI empiezan a nombrar `docs`, falla.
- **Pest no se exime.** `EXENTOS_DE_PEST` no cambia, y su `toBe` exhaustivo (`FiltrosPorRutaDelCiTest.php:181` y `:516`) ya falla si alguien agrega un prefijo. Este plan solo le agrega un mensaje.
- `ci-listo` (`ci.yml:1766-1778`) ya corre con `if: always()`.
- **Costo aceptado:**
  - Un PR de solo documentación **a develop** ahora corre Pest (hoy ~23 min, 4 fragmentos), Trivy, `ya-probado`, `cambios`, `cambios-terreno`, `redis-reinicio` (~1 min) y `escenarios-terreno` (~2 min, se salta si no cambia terreno). Salta E2E, Vision y Transcriptor.
  - Un PR de solo documentación **a main** corre la suite completa: `cambios-por-ruta.sh:33-37` prueba todo si la base no es develop. En la práctica, a main solo llegan releases.
  - Gitleaks ya corría en esos PR: vive en `secretos.yml`, que no tiene `paths-ignore`.
  - No cambia la superficie de seguridad: permisos, secretos y PRs desde forks (`ci.yml:85`) quedan igual.
- **Otros candados sobre `ci.yml`:** no se descartan con un grep. La verificación corre **todos** los tests que nombran `ci.yml` (`grep -rlE "ci\.yml" tests/`).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es una lista de prefijos, el disparador de un workflow y sus tests.

## Datos de cliente: no

Solo CI y tests.

## Hooks omitidos: ninguno

Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, con el pre-commit activo y sin `--no-verify`.

## Tarea 1 — `docs/` exento de E2E y PRs sin `paths-ignore`

### Cambios exactos

1. **`tools/ci/cambios-por-ruta.sh`,** línea 15. Queda exactamente:

```bash
EXENTOS_DE_E2E=('tests/Unit/' 'tests/Feature/' 'vision/' 'transcriptor/' 'android/' 'tools/e2e-android/' 'deploy/' '.githooks/' '.github/workflows/' 'docs/')
```

No se toca ninguna otra línea del script.

2. **`.github/workflows/ci.yml`:** se borran **solo** las 7 líneas del bloque `paths-ignore:` de `pull_request` (`ci.yml:27-33`).
   - Encima de `pull_request:` va este comentario:

```yaml
  # Sin paths-ignore en los PR: un PR de solo documentación también corre (Pest lee docs/)
  # y «CI listo» siempre aparece. En un PR a develop, el filtro `cambios` le salta E2E,
  # Vision y Transcriptor; a main prueba completo. El push conserva su paths-ignore.
```

   - `pull_request:` queda con `branches: [main, develop]`, y nada más.
   - El resto del workflow no se toca.

3. **`tests/Unit/FiltrosPorRutaDelCiTest.php`:**
   - a) **Casos nuevos.** En `filtrosPorRutaCiCasosCambios()`, después de `'zb tests Unit y Feature'`:

```php
        'zc docs' => $caso($pr, 'docs/DESPLIEGUE.md', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'zd docs y unit' => $caso($pr, "docs/x.md\ntests/Unit/X.php", ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'ze docs y app' => $caso($pr, "docs/x.md\napp/Models/Turno.php", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'zf docsx' => $caso($pr, 'docsx/a.md', ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'zg readme y changelog' => $caso($pr, "README.md\nCHANGELOG.md", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'zh manuales' => $caso($pr, "manuales/rol.pdf\nvideos/demo.mp4\n.superpowers/x/plan.md", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
```

   - b) **`it('declara las listas cerradas y el fallo abierto del filtro', …)`:**
     - el `toBe([...])` de `$e2ePrefijos[1]` (`:185`) termina en `..., '.github/workflows/', 'docs/']`;
     - el `toBe([...])` de `$pestPrefijos[1]` (`:181`) recibe el mensaje como segundo argumento: `'Pest lee docs/, CHANGELOG.md y README.md: esas rutas no se eximen de Pest.'`.
   - c) **Al final del archivo, dos tests nuevos:**

```php
it('corre el CI en todo PR, aunque solo cambie documentación', function (): void {
    $workflow = Yaml::parseFile(filtrosPorRutaCiRaiz().'/.github/workflows/ci.yml');
    $disparadores = $workflow['on'];

    expect($disparadores)->toHaveKey('pull_request')
        ->and($disparadores['pull_request'])->toBe(['branches' => ['main', 'develop']])
        ->and($disparadores['push']['paths-ignore'])->toBe(['docs/**', '**.md', 'manuales/**', 'videos/**', '**.mp4', '**.webm']);
});

/** @param array<string, string> $archivos @return list<string> */
function filtrosPorRutaCiCodigoQueNombraDocs(array $archivos): array
{
    $fueraDelCi = ['e2e/manual/', 'e2e/manual.config.ts', 'e2e/build-manual.mjs', 'e2e/build-video.mjs'];
    // Ruta que solo aparece en un mensaje de error de la migración (:119), nunca se lee.
    $permitidas = ['database/migrations/2026_10_03_200000_reparar_candados_omitidos_con_driver_mariadb.php:45'];
    $hallazgos = [];
    foreach ($archivos as $ruta => $contenido) {
        if (preg_match('/\.(php|ts|tsx|mts|cts|mjs|cjs|js|json|css)$/', $ruta) !== 1 || preg_match('/\.(test|vitest)\.[a-z]+$/', $ruta) === 1) {
            continue;
        }
        foreach ($fueraDelCi as $prefijo) {
            if (str_starts_with($ruta, $prefijo)) {
                continue 2;
            }
        }
        foreach (preg_split('/\R/', $contenido) as $numero => $linea) {
            if (preg_match('/^\s*(?:\*|\/\/|\/\*|#(?!\[)|\|)/', $linea)) {
                continue;
            }
            if (in_array($ruta.':'.($numero + 1), $permitidas, true)) {
                continue;
            }
            if (preg_match('/[\'"`](?:[^\'"`]*\/)?docs(?:\/[^\'"`]*)?[\'"`]/', $linea)
                || preg_match('/from\s+[\'"][^\'"]*(?:\/manual\/|build-(?:manual|video))/', $linea)
                || preg_match('/import\(\s*[\'"][^\'"]*\/manual\//', $linea)) {
                $hallazgos[] = $ruta.':'.($numero + 1).': '.trim($linea);
            }
        }
    }

    return $hallazgos;
}

/** @return array<string, string> */
function filtrosPorRutaCiCodigoDelE2eYLaApp(): array
{
    $raiz = filtrosPorRutaCiRaiz();
    $archivos = [];
    foreach (['e2e', 'app', 'routes', 'config', 'bootstrap', 'resources', 'database', 'lang'] as $directorio) {
        $poda = new RecursiveCallbackFilterIterator(
            new RecursiveDirectoryIterator($raiz.'/'.$directorio, FilesystemIterator::SKIP_DOTS),
            fn (SplFileInfo $actual): bool => ! ($actual->isDir() && in_array($actual->getFilename(), ['node_modules', 'playwright-report', 'test-results', '.auth'], true)),
        );
        foreach (new RecursiveIteratorIterator($poda) as $archivo) {
            if ($archivo->isFile() && preg_match('/\.(php|ts|tsx|mts|cts|mjs|cjs|js|json|css)$/', $archivo->getFilename()) === 1) {
                $archivos[str_replace($raiz.'/', '', $archivo->getPathname())] = (string) file_get_contents($archivo->getPathname());
            }
        }
    }
    foreach ([...glob($raiz.'/vite*.config.*') ?: [], ...glob($raiz.'/postcss.config.*') ?: [], $raiz.'/package.json'] as $suelto) {
        $archivos[str_replace($raiz.'/', '', $suelto)] = (string) file_get_contents($suelto);
    }

    return $archivos;
}

it('ni la app ni el E2E del CI nombran docs/, que está exento de E2E', function (): void {
    $controles = [
        'e2e/tests/a.spec.ts' => "const x = readFileSync('../docs/manual/a.md');",
        'e2e/tests/b.spec.ts' => "const d = path.join(raiz, 'docs', 'x.md');",
        'e2e/playwright.config.ts' => 'const r = `../docs/x`;',
        'e2e/tests/f.spec.tsx' => "readFileSync('../docs/a.md')",
        'app/X.php' => "\$m = base_path('docs/manual');",
        'e2e/tests/c.spec.ts' => '// ver docs/DESPLIEGUE.md',
        'config/y.php' => "    | `docs/privacidad/decisiones.md`",
        'e2e/tests/d.spec.ts' => "const y = 'docsx/a';",
        'e2e/manual/e.spec.ts' => "const IMG = '../docs/manual/img';",
        'e2e/build-manual.mjs' => "resolve(here, '../docs/manual');",
        'resources/js/z.test.ts' => "const t = '../docs/a';",
        'e2e/tests/g.spec.ts' => "import { x } from '../manual/util';",
        'database/seeders/S.php' => "\$t = file_get_contents(base_path('docs/x.md'));",
    ];

    expect(filtrosPorRutaCiCodigoQueNombraDocs($controles))->toBe([
        "e2e/tests/a.spec.ts:1: const x = readFileSync('../docs/manual/a.md');",
        "e2e/tests/b.spec.ts:1: const d = path.join(raiz, 'docs', 'x.md');",
        'e2e/playwright.config.ts:1: const r = `../docs/x`;',
        "e2e/tests/f.spec.tsx:1: readFileSync('../docs/a.md')",
        "app/X.php:1: \$m = base_path('docs/manual');",
        "e2e/tests/g.spec.ts:1: import { x } from '../manual/util';",
        "database/seeders/S.php:1: \$t = file_get_contents(base_path('docs/x.md'));",
    ]);

    $reales = filtrosPorRutaCiCodigoDelE2eYLaApp();
    expect(count($reales))->toBeGreaterThan(500)
        ->and($reales)->toHaveKey('e2e/playwright.config.ts')
        ->and(filtrosPorRutaCiCodigoQueNombraDocs($reales))->toBe([], 'La app o el E2E del CI nombran docs/: saca docs/ de EXENTOS_DE_E2E o mueve esa lectura fuera del CI.');
});
```

   No se usa `filtrosPorRutaCiArchivosDelRepo()`: de `e2e/` solo incluye `*.vitest.ts` (`:404`), y este candado necesita los specs, la configuración y la app.

### Rojo primero

El constructor aplica **solo** el punto 3 y registra:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro 1 --rojo 'php vendor/bin/pest --configuration=phpunit.xml tests/Unit/FiltrosPorRutaDelCiTest.php'`

Fallan exactamente 4, y el resumen dice `4 failed`:
- los casos `"zc docs"` y `"zd docs y unit"`;
- `declara las listas cerradas…`;
- `corre el CI en todo PR…`.

Pasan desde el rojo:
- los controles `ze`, `zf`, `zg` y `zh`;
- `ni la app ni el E2E del CI nombran docs/…`, porque fija un estado que ya es cierto (comprobado en el Diagnóstico).

Si el conteo no es 4, se escribe `bloqueo.md` con la salida y se detiene. Después se aplican los puntos 1 y 2.

### Verificación de la tarea

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro 1 'php vendor/bin/pest --configuration=phpunit.xml $(grep -rlE --include="*Test.php" "ci\.yml" tests/ | sort -u | tr "\n" " ")'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro 1 'bash -n tools/ci/cambios-por-ruta.sh'`

Si falla un test que no es `FiltrosPorRutaDelCiTest.php`, se escribe `bloqueo.md` con la salida y se detiene. No se edita ningún otro archivo. El arquitecto corrió los 28 archivos sobre la base: 238 tests en verde. Los que leen `['on']` o `'pull_request'` son `FiltrosPorRutaDelCiTest`, `JobsLivianosEnGitHubTest`, `DespliegueTrasElCiTest`, `PuertaDelEmuladorAndroidCiTest`, `ReleaseSinRepetirLaSuiteTest`, `RedisSobreviveAlReinicioEnElCiTest` y `RunnersPropiosDelCiTest`, y todos entran en el comando.

### Commit

Antes de commitear, se corre `php vendor/bin/pint --format agent tests/Unit/FiltrosPorRutaDelCiTest.php`. Luego:

`git -c core.fsmonitor=false add -- tools/ci/cambios-por-ruta.sh .github/workflows/ci.yml tests/Unit/FiltrosPorRutaDelCiTest.php`, y después:

`git -c core.fsmonitor=false commit --only -m "CI en todo PR aunque solo cambie documentación, y docs/ exento de E2E" -- tools/ci/cambios-por-ruta.sh .github/workflows/ci.yml tests/Unit/FiltrosPorRutaDelCiTest.php`

El cuerpo, en español, explica el porqué:
- el check obligatorio queda colgado;
- 25 tests leen documentación;
- el E2E del CI no lee `docs/`.

Sin atribución a IA.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'php vendor/bin/pest --configuration=phpunit.xml $(grep -rlE --include="*Test.php" "ci\.yml" tests/ | sort -u | tr "\n" " ")'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'php vendor/bin/pint --format agent tests/Unit/FiltrosPorRutaDelCiTest.php && git diff --exit-code -- tests/Unit/FiltrosPorRutaDelCiTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'timeout 90 actionlint -shellcheck= -ignore "label \".*\" is unknown" .github/workflows/ci.yml'`
  - Si sale 124, se repite una vez. Si vuelve a salir 124, o si sale 127 (no instalado), se escribe `bloqueo.md` y no se reemplaza por otra herramienta.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'git fetch -q origin develop && test "$(git diff --name-only "$(git merge-base origin/develop HEAD)"..HEAD | grep -v "^\.superpowers/" | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Unit/FiltrosPorRutaDelCiTest.php tools/ci/cambios-por-ruta.sh "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-docs-filtro final 'universal-pattern-detector --with-semgrep .'`

**Escáneres.** Salida 1 = hallazgo alto.
- Si el hallazgo está en uno de los 3 archivos, se corrige.
- Si está en otro, se escribe `bloqueo.md` y no se toca.

**Reintento.**
- Si `verificacion.txt` ya tiene el `--rojo` de la tarea 1, no se repite: se corrige lo observado con un commit nuevo (no `--amend`).
- Si hubo merge de develop en la rama, el chequeo de alcance se repite: usa `merge-base`.

## Crítica del plan

Sellado con `ARQ_CRITICA_PLAN=0` por decisión del coordinador (4-dic): `criticos.sh` no acepta Codex y se ahorra Claude. Motivo: 5 rondas de crítica de Opus, todas las objeciones incorporadas al plan.

## Fuera de alcance

- El `paths-ignore` de `push`.
- `runs-on`, `RUNNER_CI` y las etiquetas del Xeon: los lleva otro carril.
- `EXENTOS_DE_PEST` (solo se le agrega un mensaje al `toBe`).
- `source(none)` en `resources/css/app.css`.
- Eximir de E2E `CHANGELOG.md`, `README.md`, `.superpowers/`, `manuales/` o `videos/`.
- Cualquier otro job o workflow.
- El orden de merge: el PR se abre y se deja en verde. Se fusiona solo después de que #417 entre a develop y #415 esté en main y desplegado, y con aviso de dev-9e. Si #417 entra antes, se hace merge (no rebase) de develop en la rama.

## Pendiente en GitHub (para el revisor)

- En el PR, `cambios` debe dar `pest=true e2e=true`, porque el PR toca `ci.yml` y `tools/ci/`.
- `CI listo` en verde.
- La compuerta es `ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha <cabeza>`.

PLAN_LISTO
