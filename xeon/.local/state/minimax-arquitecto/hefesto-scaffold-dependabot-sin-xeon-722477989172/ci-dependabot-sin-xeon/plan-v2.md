# Plan — ci-dependabot-sin-xeon

## Diagnóstico

- El preset `completo` copia el árbol base del scaffold. Los presets agregan su propio árbol `archivos`, que también puede contener workflows a varios niveles. `aplicar-motor-db.php` reescribe el workflow de CI después de la copia. [presets/completo/Preset.php:41](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/completo/Preset.php:41) · [presets/python-fastapi/Preset.php:14](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/python-fastapi/Preset.php:14) · [tools/aplicar-motor-db.php:262](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tools/aplicar-motor-db.php:262)
- En `HEAD` (`3bb8a29e7eac`), la búsqueda literal en los workflows, el generador, las herramientas, los presets y los tests del generador encuentra `dependabot[bot]` únicamente dentro del candado. El CI hospedado ya exige `ubuntu-24.04`. La exclusión mutua de los dos candados ya está incorporada y se conserva. [tests/Generador/CiDelNucleoTest.php:19](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiDelNucleoTest.php:19) · [tests/Generador/CiHospedadoSinXeonTest.php:34](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiHospedadoSinXeonTest.php:34)
- La primera ronda ya corrigió la comparación insensible a mayúsculas y los clasificadores de rutas. Quedan dos huecos. Los ejemplos YAML actuales permiten que la detección por línea también encuentre la infracción. La prueba del recorrido llama a los clasificadores por separado, de modo que omitir `presets/` del `Finder` o quitar la llamada al detector YAML del recorrido deja la prueba verde. [tests/Generador/CiSinDependabotAlXeonTest.php:16](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:16) · [tests/Generador/CiSinDependabotAlXeonTest.php:138](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:138) · [tests/Generador/CiSinDependabotAlXeonTest.php:217](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:217) · [tests/Generador/CiSinDependabotAlXeonTest.php:243](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:243)
- El fuzzer toma por defecto el diff contra el ancestro común con `origin/develop`, que aquí es `e6e25545`. Ese diff omite el ajuste de compatibilidad que ya entró en `develop`. El detector universal, además, excluye `tests/` al escanear directorios, incluso antes de pasar los archivos a Semgrep. Esto explica los recuentos de uno y cero de la revisión. [/usr/local/bin/red-team-fuzzer:145](/usr/local/bin/red-team-fuzzer:145) · [/usr/local/bin/universal-pattern-detector:935](/usr/local/bin/universal-pattern-detector:935) · [/usr/local/bin/universal-pattern-detector:1787](/usr/local/bin/universal-pattern-detector:1787)
- La evidencia archivada del PR #187 muestra `11 pass` y `2 skipping` para `e6e255455f7468eb04089f99f0cb56855d21174b`. El SHA revisado después fue `3bb8a29e7eac1a5b35372be7c9d1a75118f2ff27`. El #187 figura como fusionado en el registro. No pude consultar su estado en vivo desde esta sesión. [verificacion.espejo:255](/home/cesar/.local/state/minimax-arquitecto/hefesto-scaffold-dependabot-sin-xeon-722477989172/ci-dependabot-sin-xeon/verificacion.espejo:255)
- `composer.lock` fija Pest `4.7.8`, Symfony Finder `8.2.0` y Symfony Yaml `8.1.11`. El host consultado tiene PHP `8.4.28` y carece de `vendor/`. GitHub Actions ejecuta Pest con PHP `8.5`. [composer.lock:8294](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:8294) · [composer.lock:12518](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:12518) · [composer.lock:14845](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:14845) · [.github/workflows/ci.yml:173](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:173) · [.github/workflows/ci.yml:279](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:279)

## Patrones de diseño (Refactoring Guru)

**No**. Las funciones existentes y una raíz inyectable bastan para probar ambos detectores y el recorrido real.

## Cambios al plan

- Se conservan los tres casos originales, el caso de mayúsculas, los clasificadores y la exclusión en `CiHospedadoSinXeonTest.php`. Se sustituyen los dos ejemplos YAML defectuosos y se añade una prueba que ejecuta el recorrido real.
- Se conservan los dos comandos de escaneo y el requisito de cubrir ambos archivos con salida `0`. Se ejecutan sobre una copia temporal verificable de los dos blobs finales. El escaneo por directorio dentro del checkout original no puede satisfacer la cobertura del detector universal debido a su exclusión fija de `tests/`.
- La prueba de CI sigue exigiendo `--watch --fail-fast`, estados `pass` o `skipping` e igualdad exacta entre `headRefOid` y el SHA final. Se usa un PR nuevo hacia `develop` porque el #187 ya se fusionó con otro SHA.
- El `git grep -n` del commit se limita a las tres pruebas de CI identificadas. Su salida se incorpora literalmente y se vincula al árbol del commit. Este alcance evita leer archivos de credenciales o llaves en una búsqueda global.
- La referencia antigua a `RUNS_ON_CONMUTABLE` quedó obsoleta. La regla vigente para el CI hospedado es `ubuntu-24.04`. En la revisión actual no hay una cláusula activa que justifique editar workflows.
- Se conserva la excepción de crítica externa registrada en el plan original. `critico-plan.txt` indica `omitida`. Para esta reescritura se cotejaron ambas revisiones con el código y los registros existentes. El diff original de los dos archivos contra `672190e6` mide 8.952 bytes. El objetivo sigue siendo menos de 20 KB.

### Reglas de ejecución

MiniMax hace las tareas 1 a 3 y crea un commit en español, sin atribución a IA. El arquitecto publica y verifica la tarea 4. En el Xeon se permite `php -l`, Git y los dos escáneres acotados. Pest, Pint, PHPStan, Composer, npm, Docker y builds se ejecutan fuera del Xeon. Registra cada verificación local con el comando indicado desde la raíz del repo. `verificacion.txt` y su espejo los escribe `verificar.sh`.

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

## Tarea 1: Aislar la detección YAML de la detección por línea

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Sustituye exclusivamente los dos bloques `it(...)` de las líneas actuales 217–241 por el bloque siguiente. Conserva las funciones de detección y los cuatro casos anteriores.

Los contratos existentes se mantienen. `clausulasDependabotAlXeon(string $contenido): array` devuelve `list<int>` desde 1. Busca el actor con `stripos($linea, 'dependabot[bot]')` y el otro marcador con `/runs-on|RUNNER_CI|xeon|self-hosted/i`. `hallazgosDeJobsConDependabot(string $ruta, string $contenido): array` devuelve `list<string>` con formato `ruta: job <nombre>`, mediante `Yaml::parse` y la búsqueda insensible a mayúsculas de `dependabot` dentro de `runs-on`.

**Tests completos.** Copia los saltos de línea de ambos nowdocs. La línea del actor debe quedar sola en el literal plegado y como elemento citado en la lista. [`toBe()` en Pest](https://pestphp.com/docs/expectations#toBe)

```php
it('detecta el job cuyo runs-on es un texto con el actor dentro', function (): void {
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on: >-
          ${{ (vars.RUNNER_CI == 'xeon' ||
          github.actor == 'dependabot[bot]')
          && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
        steps: []
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([]);
    expect(hallazgosDeJobsConDependabot('presets/astro-react/archivos/.github/workflows/ejemplo.yml', $yaml))
        ->toBe(['presets/astro-react/archivos/.github/workflows/ejemplo.yml: job pest']);
});

it('detecta el job cuyo runs-on es una lista con una etiqueta del bot', function (): void {
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on:
          - self-hosted
          - 'dependabot[bot]'
        steps: []
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([]);
    expect(hallazgosDeJobsConDependabot('.github/workflows/ejemplo.yml', $yaml))
        ->toBe(['.github/workflows/ejemplo.yml: job pest']);
});
```

**Verificación y aceptación**

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 1 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && git diff --check HEAD'
```

Salida esperada `No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php`, sin salida de `git diff --check` y `exit=0`.

En el ejecutor PHP 8.5 con dependencias instaladas, el comando focalizado es:

```bash
php vendor/bin/pest --compact tests/Generador/CiSinDependabotAlXeonTest.php --filter='detecta el job cuyo runs-on'
```

Deben pasar dos tests. Con cualquiera de los ejemplos anteriores, la nueva expectativa `->toBe([])` correspondiente falla. Con cualquiera de los ejemplos nuevos, una regresión que haga devolver `[]` al detector YAML falla en la segunda expectativa. Los casos de una línea, mención inocua, mayúsculas y árbol real limpio siguen pasando.

## Tarea 2: Ejecutar el recorrido real sobre un árbol temporal

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Conserva la prueba de clasificadores y agrega el nuevo `it(...)` al final. Agrega `use Illuminate\Support\Facades\File;` junto a las demás importaciones. El directorio temporal se crea durante el test y se elimina en `finally`, como en otros tests del generador. [tests/Generador/TestAisladoSimuladoTest.php:19](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/TestAisladoSimuladoTest.php:19)

1. Cambia la firma a `function hallazgosDependabotAlXeonEnElArbol(?string $raiz = null): array`. Conserva `@return list<string>` y la llamada sin argumentos del caso del árbol real.
2. Reemplaza la inicialización de raíz por `$raiz = rtrim($raiz ?? base_path(), '/').'/';`. Cambia el `in()` a `->in([$raiz.'.github/workflows', $raiz.'generador', $raiz.'tools', $raiz.'presets'])`. Conserva las exclusiones `vendor` y `node_modules`, `ignoreDotFiles(false)`, los filtros de extensión y los clasificadores.
3. Obtén la ruta relativa con `$relativa = substr($archivo->getPathname(), strlen($raiz));`. Conserva las dos llamadas reales de detección. Reporta por línea en workflows y código elegible y por job en workflows elegibles. Agrega `sort($hallazgos, SORT_STRING);` justo antes de devolver la lista.

**Test completo.** Ambos workflows elegibles solo pueden producir un hallazgo por job. El YAML anidado bajo `.github/workflows/` es el mismo del workflow raíz y el PHP fuera de alcance contiene el mismo texto que el generador.

```php
it('detecta infracciones al recorrer un árbol temporal del scaffold', function (): void {
    $raiz = sys_get_temp_dir().'/ci-dependabot-'.bin2hex(random_bytes(8));
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on:
          - self-hosted
          - 'dependabot[bot]'
        steps: []
    YAML;
    $codigo = <<<'PHP'
    <?php
    // if: vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]'
    PHP;

    $archivos = [
        '.github/workflows/raiz.yml' => $yaml,
        '.github/workflows/anidados/ignorado.yml' => $yaml,
        '.github/workflows/ignorado.php' => $codigo,
        'generador/workflow.php' => $codigo,
        'presets/ejemplo/archivos/app/.github/workflows/preset.yaml' => $yaml,
    ];

    try {
        File::ensureDirectoryExists($raiz.'/tools');

        foreach ($archivos as $relativa => $contenido) {
            $ruta = $raiz.'/'.$relativa;
            File::ensureDirectoryExists(dirname($ruta));
            File::put($ruta, $contenido);
        }

        expect(hallazgosDependabotAlXeonEnElArbol($raiz))->toBe([
            '.github/workflows/raiz.yml: job pest',
            'generador/workflow.php:2',
            'presets/ejemplo/archivos/app/.github/workflows/preset.yaml: job pest',
        ]);
    } finally {
        File::deleteDirectory($raiz);
    }
});
```

**Verificación y aceptación**

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 2 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && php -l tests/Generador/CiHospedadoSinXeonTest.php && git diff --check HEAD'
```

Salida esperada `No syntax errors detected` para los dos archivos, sin salida de `git diff --check` y `exit=0`.

En el ejecutor PHP 8.5 con dependencias instaladas:

```bash
php vendor/bin/pest --compact tests/Generador/CiSinDependabotAlXeonTest.php tests/Generador/CiHospedadoSinXeonTest.php
```

Deben pasar los ocho tests del candado y los dos de compatibilidad. Con el recorrido previo, el test temporal falla porque el escaneo sigue usando el árbol real. Si se quita `presets/` del `Finder`, falta el tercer hallazgo. Si se quita la llamada YAML del recorrido, faltan los dos hallazgos `job pest`. Si se admiten los archivos fuera de alcance, la comparación exacta falla por los hallazgos adicionales.

## Tarea 3: Registrar la búsqueda literal y escanear los dos archivos del commit final

**Archivos del repo.** No hay cambios adicionales de código. El commit de esta ronda incluye únicamente `tests/Generador/CiSinDependabotAlXeonTest.php`. `tests/Generador/CiHospedadoSinXeonTest.php` debe figurar en el alcance del escaneo con su contenido final, aunque su ajuste provenga del commit anterior. Los únicos artefactos son el registro generado por `verificar.sh` y un directorio temporal fuera del repo.

**Prueba del mensaje del commit.** Ejecuta este bloque con el índice inicialmente limpio. La búsqueda se obtiene del árbol preparado para el commit y su salida se comprueba byte a byte, salvo el salto de línea final que elimina la sustitución de comandos. El mismo árbol contiene el candado y su ajuste de compatibilidad.

```bash
(
    set -euo pipefail
    archivo=tests/Generador/CiSinDependabotAlXeonTest.php
    test -z "$(git diff --cached --name-only)"
    git add -- "$archivo"
    arbol=$(git write-tree)
    coincidencias=$(git grep -n 'dependabot\[bot\]' "$arbol" -- \
        tests/Generador/CiDelNucleoTest.php \
        tests/Generador/CiHospedadoSinXeonTest.php \
        "$archivo")
    {
        printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
        printf 'Árbol examinado por git grep -n: %s\n' "$arbol"
        printf 'Salida literal de git grep -n:\n%s\n' "$coincidencias"
    } | git commit --only --cleanup=verbatim -F - -- "$archivo"
    test "$(git rev-parse 'HEAD^{tree}')" = "$arbol"
    test "$(git show -s --format=%B HEAD |
        sed -n '/^Salida literal de git grep -n:$/,$p' | tail -n +2)" = "$coincidencias"
    printf 'Búsqueda literal verificada para el árbol %s\n' "$arbol"
)
```

**Prueba de alcance y comandos exactos.** Ejecuta el bloque después del commit. Si cambia `HEAD` antes de publicar, vuélvelo a ejecutar para el SHA que se publicará. El Git temporal arranca con un commit vacío y contiene únicamente los dos PHP en la raíz. Así, el modo de directorio selecciona ambos cambios y ninguna ruta coincide con la exclusión `tests/`. Cada copia se comprueba contra el identificador de su blob original.

```bash
(
    set -euo pipefail
    sha=$(git rev-parse HEAD)
    dir=$(mktemp -d /tmp/ci-dependabot-escaneo.XXXXXX)
    trap 'rm -rf -- "$dir"' EXIT
    git -C "$dir" init --quiet --template=
    git -C "$dir" -c core.hooksPath=/dev/null \
        -c user.name='Verificación local' -c user.email=verificacion@example.invalid \
        -c commit.gpgsign=false commit --allow-empty -qm 'Base vacía para el escaneo'

    for nombre in CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php; do
        ruta="tests/Generador/$nombre"
        git cat-file blob "$sha:$ruta" > "$dir/$nombre"
        test "$(git hash-object --no-filters "$dir/$nombre")" = "$(git rev-parse "$sha:$ruta")"
        git -C "$dir" -c core.hooksPath=/dev/null add -f -- "$nombre"
    done
    export CI_DEPENDABOT_ESCANEO_DIR="$dir" CI_DEPENDABOT_ESCANEO_SHA="$sha"

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
printf 'SHA escaneado: %s\n' "$CI_DEPENDABOT_ESCANEO_SHA"
cd "$CI_DEPENDABOT_ESCANEO_DIR"
test "$(git diff --name-only HEAD)" = "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
salida=$(red-team-fuzzer . 2>&1)
printf '%s\n' "$salida" | grep -E '^Alcance:.* · 2 archivos analizados$'
BASH
)"

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
printf 'SHA escaneado: %s\n' "$CI_DEPENDABOT_ESCANEO_SHA"
cd "$CI_DEPENDABOT_ESCANEO_DIR"
test "$(git diff --name-only HEAD)" = "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
salida=$(universal-pattern-detector --with-semgrep . 2>&1)
printf '%s\n' "$salida" | grep -E '^Alcance:.* · 2 archivos analizados · semgrep: '
if grep -Eq 'no analizado|sin analizar' <<< "$salida"; then
    printf '%s\n' 'Cobertura incompleta en el detector universal'
    exit 1
fi
BASH
)"
)
```

**Aceptación.** El mensaje del commit incluye el identificador de árbol y todas las líneas de la búsqueda indicada. Cada bloque de escaneo registra el mismo SHA final, los dos nombres, `2 archivos analizados` y `exit=0`. El detector universal también registra que usó Semgrep y falla ante un aviso de análisis incompleto. Se revisan ambos bloques en `verificacion.txt`. Un escaneo directo de un archivo o una corrida con cero archivos no satisface esta tarea.

## Tarea 4: Registrar CI verde para el SHA final revisado

**Responsable** arquitecto. Esta tarea no modifica archivos versionados. MiniMax termina tras entregar el commit y la evidencia local.

1. Revisa el diff del correctivo contra `origin/develop` y confirma que contiene únicamente `tests/Generador/CiSinDependabotAlXeonTest.php`. Confirma que el árbol final conserva la exclusión de compatibilidad de `CiHospedadoSinXeonTest.php:42` y que los escáneres de la tarea 3 registraron ese `HEAD`.
2. Publica ese commit en una rama nueva. Usa la cuenta con acceso a `Hefesto-spa/hefesto-scaffold`. Crea un PR hacia `develop` y toma el número de la URL devuelta. La rama queda identificada por el SHA revisado.

```bash
sha=$(git rev-parse HEAD)
rama="fix/ci-dependabot-sin-xeon-r3-${sha:0:12}"
git push origin "$sha:refs/heads/$rama"
gh pr create -R Hefesto-spa/hefesto-scaffold \
    --base develop --head "$rama" \
    --title 'Prueba el recorrido del candado de Dependabot' \
    --body 'Separa los ejemplos de detección YAML y prueba el recorrido real sobre un árbol temporal.'
```

3. Desde el checkout del commit final, asigna a `CI_DEPENDABOT_PR` el número del PR devuelto en el paso anterior y exporta ambas variables. Ejecuta la prueba de identidad y de checks. El SHA se compara **antes y después** de la espera. Se exige además que `Pint + Pest` haya pasado, para acreditar que corrió la suite que contiene los tests. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
export CI_DEPENDABOT_PR
export CI_DEPENDABOT_SHA="$(git rev-parse HEAD)"

bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=${CI_DEPENDABOT_PR:?falta el número del PR nuevo}
sha=${CI_DEPENDABOT_SHA:?falta el SHA final revisado}
test "$pr" != 187
test "$(git rev-parse HEAD)" = "$sha"
antes=$(gh pr view "$pr" -R "$repo" --json headRefOid --jq .headRefOid)
printf 'PR #%s antes: headRefOid=%s SHA revisado=%s\n' "$pr" "$antes" "$sha"
test "$antes" = "$sha"
gh pr checks "$pr" -R "$repo" --watch --fail-fast --interval 30
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket)
jq -er '
    select(length > 0
        and all(.[]; .bucket == "pass" or .bucket == "skipping")
        and any(.[]; .name == "Pint + Pest" and .bucket == "pass"))
    | .[] | [.name, .bucket] | @tsv
' <<< "$checks"
despues=$(gh pr view "$pr" -R "$repo" --json headRefOid --jq .headRefOid)
printf 'PR #%s después: headRefOid=%s SHA revisado=%s\n' "$pr" "$despues" "$sha"
test "$despues" = "$sha"
test "$(git rev-parse HEAD)" = "$sha"
BASH
)"
```

**Aceptación.** El registro muestra un PR nuevo, el SHA completo idéntico en las dos comparaciones, el comando con `--watch --fail-fast`, `Pint + Pest` en `pass`, el resto de los checks en `pass` o `skipping` y `exit=0`. Si el PR cambia de SHA durante la espera, se revisa el nuevo commit y se repiten el escaneo y la verificación de CI antes de cerrar. Si falla un check ajeno al correctivo, se deja el cierre pendiente y se registra el nombre del check y el SHA.

## Fuera de alcance

- Sistemas ya generados, otros repositorios y cambios al mecanismo general de selección de runners.
- Cambios a workflows, presets, generador, dependencias, configuración de Semgrep o código de los escáneres.
- Reescribir `CiHospedadoSinXeonTest.php`, modificar el historial o volver a usar los checks del PR #187 como evidencia de esta ronda.
- Generar un proyecto completo para probar el candado, correr cargas de CI en el Xeon, o corregir fallos ajenos de `composer audit` y gitleaks.
- Leer archivos de credenciales o llaves, o imprimir valores de secretos.

PLAN_LISTO
# Plan — ci-dependabot-sin-xeon

## Diagnóstico

- El preset `completo` copia el árbol base del scaffold. Los presets agregan su propio árbol `archivos`, que también puede contener workflows a varios niveles. `aplicar-motor-db.php` reescribe el workflow de CI después de la copia. [presets/completo/Preset.php:41](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/completo/Preset.php:41) · [presets/python-fastapi/Preset.php:14](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/python-fastapi/Preset.php:14) · [tools/aplicar-motor-db.php:262](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tools/aplicar-motor-db.php:262)
- En `HEAD` (`3bb8a29e7eac`), la búsqueda literal en los workflows, el generador, las herramientas, los presets y los tests del generador encuentra `dependabot[bot]` únicamente dentro del candado. El CI hospedado ya exige `ubuntu-24.04`. La exclusión mutua de los dos candados ya está incorporada y se conserva. [tests/Generador/CiDelNucleoTest.php:19](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiDelNucleoTest.php:19) · [tests/Generador/CiHospedadoSinXeonTest.php:34](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiHospedadoSinXeonTest.php:34)
- La primera ronda ya corrigió la comparación insensible a mayúsculas y los clasificadores de rutas. Quedan dos huecos. Los ejemplos YAML actuales permiten que la detección por línea también encuentre la infracción. La prueba del recorrido llama a los clasificadores por separado, de modo que omitir `presets/` del `Finder` o quitar la llamada al detector YAML del recorrido deja la prueba verde. [tests/Generador/CiSinDependabotAlXeonTest.php:16](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:16) · [tests/Generador/CiSinDependabotAlXeonTest.php:138](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:138) · [tests/Generador/CiSinDependabotAlXeonTest.php:217](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:217) · [tests/Generador/CiSinDependabotAlXeonTest.php:243](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:243)
- El fuzzer toma por defecto el diff contra el ancestro común con `origin/develop`, que aquí es `e6e25545`. Ese diff omite el ajuste de compatibilidad que ya entró en `develop`. El detector universal, además, excluye `tests/` al escanear directorios, incluso antes de pasar los archivos a Semgrep. Esto explica los recuentos de uno y cero de la revisión. [/usr/local/bin/red-team-fuzzer:145](/usr/local/bin/red-team-fuzzer:145) · [/usr/local/bin/universal-pattern-detector:935](/usr/local/bin/universal-pattern-detector:935) · [/usr/local/bin/universal-pattern-detector:1787](/usr/local/bin/universal-pattern-detector:1787)
- La evidencia archivada del PR #187 muestra `11 pass` y `2 skipping` para `e6e255455f7468eb04089f99f0cb56855d21174b`. El SHA revisado después fue `3bb8a29e7eac1a5b35372be7c9d1a75118f2ff27`. El #187 figura como fusionado en el registro. No pude consultar su estado en vivo desde esta sesión. [verificacion.espejo:255](/home/cesar/.local/state/minimax-arquitecto/hefesto-scaffold-dependabot-sin-xeon-722477989172/ci-dependabot-sin-xeon/verificacion.espejo:255)
- `composer.lock` fija Pest `4.7.8`, Symfony Finder `8.2.0` y Symfony Yaml `8.1.11`. El host consultado tiene PHP `8.4.28` y carece de `vendor/`. GitHub Actions ejecuta Pest con PHP `8.5`. [composer.lock:8294](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:8294) · [composer.lock:12518](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:12518) · [composer.lock:14845](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:14845) · [.github/workflows/ci.yml:173](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:173) · [.github/workflows/ci.yml:279](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:279)

## Patrones de diseño (Refactoring Guru)

**No**. Las funciones existentes y una raíz inyectable bastan para probar ambos detectores y el recorrido real.

## Cambios al plan

- Se conservan los tres casos originales, el caso de mayúsculas, los clasificadores y la exclusión en `CiHospedadoSinXeonTest.php`. Se sustituyen los dos ejemplos YAML defectuosos y se añade una prueba que ejecuta el recorrido real.
- Se conservan los dos comandos de escaneo y el requisito de cubrir ambos archivos con salida `0`. Se ejecutan sobre una copia temporal verificable de los dos blobs finales. El escaneo por directorio dentro del checkout original no puede satisfacer la cobertura del detector universal debido a su exclusión fija de `tests/`.
- La prueba de CI sigue exigiendo `--watch --fail-fast`, estados `pass` o `skipping` e igualdad exacta entre `headRefOid` y el SHA final. Se usa un PR nuevo hacia `develop` porque el #187 ya se fusionó con otro SHA.
- El `git grep -n` del commit se limita a las tres pruebas de CI identificadas. Su salida se incorpora literalmente y se vincula al árbol del commit. Este alcance evita leer archivos de credenciales o llaves en una búsqueda global.
- La referencia antigua a `RUNS_ON_CONMUTABLE` quedó obsoleta. La regla vigente para el CI hospedado es `ubuntu-24.04`. En la revisión actual no hay una cláusula activa que justifique editar workflows.
- Se conserva la excepción de crítica externa registrada en el plan original. `critico-plan.txt` indica `omitida`. Para esta reescritura se cotejaron ambas revisiones con el código y los registros existentes. El diff original de los dos archivos contra `672190e6` mide 8.952 bytes. El objetivo sigue siendo menos de 20 KB.

### Reglas de ejecución

MiniMax hace las tareas 1 a 3 y crea un commit en español, sin atribución a IA. El arquitecto publica y verifica la tarea 4. En el Xeon se permite `php -l`, Git y los dos escáneres acotados. Pest, Pint, PHPStan, Composer, npm, Docker y builds se ejecutan fuera del Xeon. Registra cada verificación local con el comando indicado desde la raíz del repo. `verificacion.txt` y su espejo los escribe `verificar.sh`.

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

## Tarea 1: Aislar la detección YAML de la detección por línea

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Sustituye exclusivamente los dos bloques `it(...)` de las líneas actuales 217–241 por el bloque siguiente. Conserva las funciones de detección y los cuatro casos anteriores.

Los contratos existentes se mantienen. `clausulasDependabotAlXeon(string $contenido): array` devuelve `list<int>` desde 1. Busca el actor con `stripos($linea, 'dependabot[bot]')` y el otro marcador con `/runs-on|RUNNER_CI|xeon|self-hosted/i`. `hallazgosDeJobsConDependabot(string $ruta, string $contenido): array` devuelve `list<string>` con formato `ruta: job <nombre>`, mediante `Yaml::parse` y la búsqueda insensible a mayúsculas de `dependabot` dentro de `runs-on`.

**Tests completos.** Copia los saltos de línea de ambos nowdocs. La línea del actor debe quedar sola en el literal plegado y como elemento citado en la lista. [`toBe()` en Pest](https://pestphp.com/docs/expectations#toBe)

```php
it('detecta el job cuyo runs-on es un texto con el actor dentro', function (): void {
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on: >-
          ${{ (vars.RUNNER_CI == 'xeon' ||
          github.actor == 'dependabot[bot]')
          && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
        steps: []
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([]);
    expect(hallazgosDeJobsConDependabot('presets/astro-react/archivos/.github/workflows/ejemplo.yml', $yaml))
        ->toBe(['presets/astro-react/archivos/.github/workflows/ejemplo.yml: job pest']);
});

it('detecta el job cuyo runs-on es una lista con una etiqueta del bot', function (): void {
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on:
          - self-hosted
          - 'dependabot[bot]'
        steps: []
    YAML;

    expect(clausulasDependabotAlXeon($yaml))->toBe([]);
    expect(hallazgosDeJobsConDependabot('.github/workflows/ejemplo.yml', $yaml))
        ->toBe(['.github/workflows/ejemplo.yml: job pest']);
});
```

**Verificación y aceptación**

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 1 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && git diff --check HEAD'
```

Salida esperada `No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php`, sin salida de `git diff --check` y `exit=0`.

En el ejecutor PHP 8.5 con dependencias instaladas, el comando focalizado es:

```bash
php vendor/bin/pest --compact tests/Generador/CiSinDependabotAlXeonTest.php --filter='detecta el job cuyo runs-on'
```

Deben pasar dos tests. Con cualquiera de los ejemplos anteriores, la nueva expectativa `->toBe([])` correspondiente falla. Con cualquiera de los ejemplos nuevos, una regresión que haga devolver `[]` al detector YAML falla en la segunda expectativa. Los casos de una línea, mención inocua, mayúsculas y árbol real limpio siguen pasando.

## Tarea 2: Ejecutar el recorrido real sobre un árbol temporal

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Conserva la prueba de clasificadores y agrega el nuevo `it(...)` al final. Agrega `use Illuminate\Support\Facades\File;` junto a las demás importaciones. El directorio temporal se crea durante el test y se elimina en `finally`, como en otros tests del generador. [tests/Generador/TestAisladoSimuladoTest.php:19](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/TestAisladoSimuladoTest.php:19)

1. Cambia la firma a `function hallazgosDependabotAlXeonEnElArbol(?string $raiz = null): array`. Conserva `@return list<string>` y la llamada sin argumentos del caso del árbol real.
2. Reemplaza la inicialización de raíz por `$raiz = rtrim($raiz ?? base_path(), '/').'/';`. Cambia el `in()` a `->in([$raiz.'.github/workflows', $raiz.'generador', $raiz.'tools', $raiz.'presets'])`. Conserva las exclusiones `vendor` y `node_modules`, `ignoreDotFiles(false)`, los filtros de extensión y los clasificadores.
3. Obtén la ruta relativa con `$relativa = substr($archivo->getPathname(), strlen($raiz));`. Conserva las dos llamadas reales de detección. Reporta por línea en workflows y código elegible y por job en workflows elegibles. Agrega `sort($hallazgos, SORT_STRING);` justo antes de devolver la lista.

**Test completo.** Ambos workflows elegibles solo pueden producir un hallazgo por job. El YAML anidado bajo `.github/workflows/` es el mismo del workflow raíz y el PHP fuera de alcance contiene el mismo texto que el generador.

```php
it('detecta infracciones al recorrer un árbol temporal del scaffold', function (): void {
    $raiz = sys_get_temp_dir().'/ci-dependabot-'.bin2hex(random_bytes(8));
    $yaml = <<<'YAML'
    jobs:
      pest:
        runs-on:
          - self-hosted
          - 'dependabot[bot]'
        steps: []
    YAML;
    $codigo = <<<'PHP'
    <?php
    // if: vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]'
    PHP;

    $archivos = [
        '.github/workflows/raiz.yml' => $yaml,
        '.github/workflows/anidados/ignorado.yml' => $yaml,
        '.github/workflows/ignorado.php' => $codigo,
        'generador/workflow.php' => $codigo,
        'presets/ejemplo/archivos/app/.github/workflows/preset.yaml' => $yaml,
    ];

    try {
        File::ensureDirectoryExists($raiz.'/tools');

        foreach ($archivos as $relativa => $contenido) {
            $ruta = $raiz.'/'.$relativa;
            File::ensureDirectoryExists(dirname($ruta));
            File::put($ruta, $contenido);
        }

        expect(hallazgosDependabotAlXeonEnElArbol($raiz))->toBe([
            '.github/workflows/raiz.yml: job pest',
            'generador/workflow.php:2',
            'presets/ejemplo/archivos/app/.github/workflows/preset.yaml: job pest',
        ]);
    } finally {
        File::deleteDirectory($raiz);
    }
});
```

**Verificación y aceptación**

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 2 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && php -l tests/Generador/CiHospedadoSinXeonTest.php && git diff --check HEAD'
```

Salida esperada `No syntax errors detected` para los dos archivos, sin salida de `git diff --check` y `exit=0`.

En el ejecutor PHP 8.5 con dependencias instaladas:

```bash
php vendor/bin/pest --compact tests/Generador/CiSinDependabotAlXeonTest.php tests/Generador/CiHospedadoSinXeonTest.php
```

Deben pasar los ocho tests del candado y los dos de compatibilidad. Con el recorrido previo, el test temporal falla porque el escaneo sigue usando el árbol real. Si se quita `presets/` del `Finder`, falta el tercer hallazgo. Si se quita la llamada YAML del recorrido, faltan los dos hallazgos `job pest`. Si se admiten los archivos fuera de alcance, la comparación exacta falla por los hallazgos adicionales.

## Tarea 3: Registrar la búsqueda literal y escanear los dos archivos del commit final

**Archivos del repo.** No hay cambios adicionales de código. El commit de esta ronda incluye únicamente `tests/Generador/CiSinDependabotAlXeonTest.php`. `tests/Generador/CiHospedadoSinXeonTest.php` debe figurar en el alcance del escaneo con su contenido final, aunque su ajuste provenga del commit anterior. Los únicos artefactos son el registro generado por `verificar.sh` y un directorio temporal fuera del repo.

**Prueba del mensaje del commit.** Ejecuta este bloque con el índice inicialmente limpio. La búsqueda se obtiene del árbol preparado para el commit y su salida se comprueba byte a byte, salvo el salto de línea final que elimina la sustitución de comandos. El mismo árbol contiene el candado y su ajuste de compatibilidad.

```bash
(
    set -euo pipefail
    archivo=tests/Generador/CiSinDependabotAlXeonTest.php
    test -z "$(git diff --cached --name-only)"
    git add -- "$archivo"
    arbol=$(git write-tree)
    coincidencias=$(git grep -n 'dependabot\[bot\]' "$arbol" -- \
        tests/Generador/CiDelNucleoTest.php \
        tests/Generador/CiHospedadoSinXeonTest.php \
        "$archivo")
    {
        printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
        printf 'Árbol examinado por git grep -n: %s\n' "$arbol"
        printf 'Salida literal de git grep -n:\n%s\n' "$coincidencias"
    } | git commit --only --cleanup=verbatim -F - -- "$archivo"
    test "$(git rev-parse 'HEAD^{tree}')" = "$arbol"
    test "$(git show -s --format=%B HEAD |
        sed -n '/^Salida literal de git grep -n:$/,$p' | tail -n +2)" = "$coincidencias"
    printf 'Búsqueda literal verificada para el árbol %s\n' "$arbol"
)
```

**Prueba de alcance y comandos exactos.** Ejecuta el bloque después del commit. Si cambia `HEAD` antes de publicar, vuélvelo a ejecutar para el SHA que se publicará. El Git temporal arranca con un commit vacío y contiene únicamente los dos PHP en la raíz. Así, el modo de directorio selecciona ambos cambios y ninguna ruta coincide con la exclusión `tests/`. Cada copia se comprueba contra el identificador de su blob original.

```bash
(
    set -euo pipefail
    sha=$(git rev-parse HEAD)
    dir=$(mktemp -d /tmp/ci-dependabot-escaneo.XXXXXX)
    trap 'rm -rf -- "$dir"' EXIT
    git -C "$dir" init --quiet --template=
    git -C "$dir" -c core.hooksPath=/dev/null \
        -c user.name='Verificación local' -c user.email=verificacion@example.invalid \
        -c commit.gpgsign=false commit --allow-empty -qm 'Base vacía para el escaneo'

    for nombre in CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php; do
        ruta="tests/Generador/$nombre"
        git cat-file blob "$sha:$ruta" > "$dir/$nombre"
        test "$(git hash-object --no-filters "$dir/$nombre")" = "$(git rev-parse "$sha:$ruta")"
        git -C "$dir" -c core.hooksPath=/dev/null add -f -- "$nombre"
    done
    export CI_DEPENDABOT_ESCANEO_DIR="$dir" CI_DEPENDABOT_ESCANEO_SHA="$sha"

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
printf 'SHA escaneado: %s\n' "$CI_DEPENDABOT_ESCANEO_SHA"
cd "$CI_DEPENDABOT_ESCANEO_DIR"
test "$(git diff --name-only HEAD)" = "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
salida=$(red-team-fuzzer . 2>&1)
printf '%s\n' "$salida" | grep -E '^Alcance:.* · 2 archivos analizados$'
BASH
)"

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
printf 'SHA escaneado: %s\n' "$CI_DEPENDABOT_ESCANEO_SHA"
cd "$CI_DEPENDABOT_ESCANEO_DIR"
test "$(git diff --name-only HEAD)" = "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
salida=$(universal-pattern-detector --with-semgrep . 2>&1)
printf '%s\n' "$salida" | grep -E '^Alcance:.* · 2 archivos analizados · semgrep: '
if grep -Eq 'no analizado|sin analizar' <<< "$salida"; then
    printf '%s\n' 'Cobertura incompleta en el detector universal'
    exit 1
fi
BASH
)"
)
```

**Aceptación.** El mensaje del commit incluye el identificador de árbol y todas las líneas de la búsqueda indicada. Cada bloque de escaneo registra el mismo SHA final, los dos nombres, `2 archivos analizados` y `exit=0`. El detector universal también registra que usó Semgrep y falla ante un aviso de análisis incompleto. Se revisan ambos bloques en `verificacion.txt`. Un escaneo directo de un archivo o una corrida con cero archivos no satisface esta tarea.

## Tarea 4: Registrar CI verde para el SHA final revisado

**Responsable** arquitecto. Esta tarea no modifica archivos versionados. MiniMax termina tras entregar el commit y la evidencia local.

1. Revisa el diff del correctivo contra `origin/develop` y confirma que contiene únicamente `tests/Generador/CiSinDependabotAlXeonTest.php`. Confirma que el árbol final conserva la exclusión de compatibilidad de `CiHospedadoSinXeonTest.php:42` y que los escáneres de la tarea 3 registraron ese `HEAD`.
2. Publica ese commit en una rama nueva. Usa la cuenta con acceso a `Hefesto-spa/hefesto-scaffold`. Crea un PR hacia `develop` y toma el número de la URL devuelta. La rama queda identificada por el SHA revisado.

```bash
sha=$(git rev-parse HEAD)
rama="fix/ci-dependabot-sin-xeon-r3-${sha:0:12}"
git push origin "$sha:refs/heads/$rama"
gh pr create -R Hefesto-spa/hefesto-scaffold \
    --base develop --head "$rama" \
    --title 'Prueba el recorrido del candado de Dependabot' \
    --body 'Separa los ejemplos de detección YAML y prueba el recorrido real sobre un árbol temporal.'
```

3. Desde el checkout del commit final, asigna a `CI_DEPENDABOT_PR` el número del PR devuelto en el paso anterior y exporta ambas variables. Ejecuta la prueba de identidad y de checks. El SHA se compara **antes y después** de la espera. Se exige además que `Pint + Pest` haya pasado, para acreditar que corrió la suite que contiene los tests. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
export CI_DEPENDABOT_PR
export CI_DEPENDABOT_SHA="$(git rev-parse HEAD)"

bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=${CI_DEPENDABOT_PR:?falta el número del PR nuevo}
sha=${CI_DEPENDABOT_SHA:?falta el SHA final revisado}
test "$pr" != 187
test "$(git rev-parse HEAD)" = "$sha"
antes=$(gh pr view "$pr" -R "$repo" --json headRefOid --jq .headRefOid)
printf 'PR #%s antes: headRefOid=%s SHA revisado=%s\n' "$pr" "$antes" "$sha"
test "$antes" = "$sha"
gh pr checks "$pr" -R "$repo" --watch --fail-fast --interval 30
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket)
jq -er '
    select(length > 0
        and all(.[]; .bucket == "pass" or .bucket == "skipping")
        and any(.[]; .name == "Pint + Pest" and .bucket == "pass"))
    | .[] | [.name, .bucket] | @tsv
' <<< "$checks"
despues=$(gh pr view "$pr" -R "$repo" --json headRefOid --jq .headRefOid)
printf 'PR #%s después: headRefOid=%s SHA revisado=%s\n' "$pr" "$despues" "$sha"
test "$despues" = "$sha"
test "$(git rev-parse HEAD)" = "$sha"
BASH
)"
```

**Aceptación.** El registro muestra un PR nuevo, el SHA completo idéntico en las dos comparaciones, el comando con `--watch --fail-fast`, `Pint + Pest` en `pass`, el resto de los checks en `pass` o `skipping` y `exit=0`. Si el PR cambia de SHA durante la espera, se revisa el nuevo commit y se repiten el escaneo y la verificación de CI antes de cerrar. Si falla un check ajeno al correctivo, se deja el cierre pendiente y se registra el nombre del check y el SHA.

## Fuera de alcance

- Sistemas ya generados, otros repositorios y cambios al mecanismo general de selección de runners.
- Cambios a workflows, presets, generador, dependencias, configuración de Semgrep o código de los escáneres.
- Reescribir `CiHospedadoSinXeonTest.php`, modificar el historial o volver a usar los checks del PR #187 como evidencia de esta ronda.
- Generar un proyecto completo para probar el candado, correr cargas de CI en el Xeon, o corregir fallos ajenos de `composer audit` y gitleaks.
- Leer archivos de credenciales o llaves, o imprimir valores de secretos.

PLAN_LISTO
