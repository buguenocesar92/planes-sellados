# Plan — ci-dependabot-sin-xeon

## Diagnóstico

- El preset `completo` copia el scaffold. Los presets pueden aportar workflows anidados en su árbol `archivos`, y `aplicar-motor-db.php` puede reescribir el workflow de CI después de la copia. El candado revisa los workflows raíz, los workflows de presets y el código que los escribe. En `HEAD` (`8e19f39654bd`), la búsqueda literal de `dependabot[bot]` en ese alcance y en `tests/Generador/` solo devuelve el propio candado. [presets/completo/Preset.php:41](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/completo/Preset.php:41) · [presets/python-fastapi/Preset.php:14](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/python-fastapi/Preset.php:14) · [tools/aplicar-motor-db.php:262](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tools/aplicar-motor-db.php:262)
- La detección por línea ya usa `stripos` y los clasificadores ya limitan las rutas correctamente. El detector YAML examina `jobs.*.runs-on` como cadena o lista. Las dos pruebas YAML ya aíslan ambos detectores, pero el literal plegado contiene dos expresiones independientes y omite la selección del runner. [CiSinDependabotAlXeonTest.php:17](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:17) · [Clasificadores](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:38) · [Detector YAML](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:85) · [Casos YAML](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:219)
- El recorrido ya acepta una raíz temporal y llama a ambos detectores. `str_replace` quita todas las apariciones de la raíz, y el test reordena el resultado antes de compararlo. Su fixture produce dos hallazgos por workflow, carece de un PHP directamente bajo `.github/workflows/` y limpia por glob. El candado de CI hospedado ya exige `ubuntu-24.04` y excluye ambos candados de su búsqueda del conmutador. [Recorrido](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:139) · [Fixture actual](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:262) · [Compatibilidad](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiHospedadoSinXeonTest.php:42)
- La revisión 4 identifica cuatro faltas de evidencia. El lint de la tarea 2 cubre un solo archivo y falta Pest con PHP 8.5. El cuerpo del commit contiene las coincidencias, pero la cabecera conserva `%s\n`. Los escáneres cuentan dos archivos, pero el registro carece de la comparación de blobs. Los checks archivados del PR #187 corresponden a `e6e255455f74`, anterior al `HEAD` revisado. `verificar.sh` registra la salida y el código real del comando que recibe. La compuerta exige al menos un bloque verde por tarea numerada. [Revisión 4](/home/cesar/.local/state/minimax-arquitecto/hefesto-scaffold-dependabot-sin-xeon-722477989172/ci-dependabot-sin-xeon/revision-4.md:1) · [verificar.sh:163](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:163) · [comprobar-entrega.sh:152](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:152)
- `composer.lock` fija Laravel `13.45.0`, Pest `4.7.8`, Finder `8.2.0` y Yaml `8.1.11`. El checkout del Xeon tiene `php8.5`, pero carece de `vendor/bin/pest`. El job `Pint + Pest` de GitHub configura PHP 8.5 y ejecuta Pest. `phpunit.xml` incluye `tests/Generador`. [Laravel](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:3209) · [Finder](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:8294) · [Pest](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:12518) · [Yaml](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:14845) · [PHP en CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:170) · [Pest en CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:278) · [Suite Generador](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/phpunit.xml:16)

## Patrones de diseño (Refactoring Guru)

**No**. Las funciones existentes y la raíz inyectable bastan para comprobar los detectores y el recorrido real.

## Cambios al plan

Se conservan los criterios de aceptación. El plan se entrega en una sola copia. Para Pest se hacen dos invocaciones de un archivo en la tarea 2, con los mismos ocho casos del candado y dos de compatibilidad. La evidencia de commit se verifica con `cmp`, cada escáner acredita sus propios blobs y el arquitecto obtiene el número del PR nuevo directamente de GitHub. El correctivo modifica un solo archivo. El diff acumulado de ambos tests contra `672190e6` mide hoy 10.960 bytes y debe quedar bajo 20.000 bytes.

### Reglas de ejecución

MiniMax ejecuta las tareas 1 a 3. El arquitecto ejecuta la tarea 4 y coordina el ejecutor PHP 8.5 fuera del Xeon. El Xeon admite `php -l`, Git, el registro de evidencias y los dos escáneres acotados. Pest, Pint, PHPStan, Composer, npm, Docker y builds se ejecutan fuera del Xeon. Corre los bloques desde la raíz del repositorio. `verificar.sh` escribe `.superpowers/minimax/ci-dependabot-sin-xeon/verificacion.txt` y su espejo.

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Para registrar Pest, el arquitecto debe disponer de un checkout dedicado fuera del Xeon, con Bash como shell remoto, PHP 8.5, dependencias instaladas del `composer.lock` y el mismo commit base que el checkout de MiniMax. Exporta `CI_PEST_HOST` con el destino SSH y `CI_PEST_DIR` con la ruta absoluta de ese checkout. No se confirmó un ejecutor disponible en esta revisión. Si falta, deja Pest pendiente y reporta ese requisito. El siguiente bloque define una función en la sesión local. Envía únicamente el PHP corregido al checkout dedicado y guarda la salida remota en la evidencia local.

```bash
registrar_pest() {
    local programa remoto base blob
    base=$(git rev-parse HEAD) || return
    blob=$(git hash-object --no-filters tests/Generador/CiSinDependabotAlXeonTest.php) || return
    programa=$(cat <<'BASH'
set -euo pipefail
cd "$1"
test "$(git rev-parse HEAD)" = "$2"
php -r 'exit(PHP_MAJOR_VERSION === 8 && PHP_MINOR_VERSION === 5 ? 0 : 1);'
php -v
test -f vendor/bin/pest
archivo=tests/Generador/CiSinDependabotAlXeonTest.php
cat > "$archivo"
test "$(git hash-object --no-filters "$archivo")" = "$3"
test "$(git diff --name-only HEAD)" = "$archivo"
printf 'Base Pest=%s blob probado=%s\n' "$2" "$3"

probar() {
    local cantidad=$1 salida rc=0
    shift
    printf 'Comando Pest:'
    printf ' %q' php vendor/bin/pest --compact --colors=never "$@"
    printf '\n'
    salida=$(php vendor/bin/pest --compact --colors=never "$@" 2>&1) || rc=$?
    printf '%s\n' "$salida"
    test "$rc" -eq 0
    grep -Eq "Tests:[[:space:]]+${cantidad} passed[[:space:]]+\(" <<< "$salida"
}

case "$4" in
    yaml)
        probar 2 "$archivo" --filter='detecta el job cuyo runs-on'
        ;;
    ambos)
        vendor/bin/pint --dirty --format agent
        test "$(git hash-object --no-filters "$archivo")" = "$3"
        test "$(git diff --name-only HEAD)" = "$archivo"
        probar 8 "$archivo"
        probar 2 tests/Generador/CiHospedadoSinXeonTest.php
        ;;
    *) exit 64 ;;
esac
BASH
    ) || return
    printf -v remoto 'bash -c %q bash %q %q %q %q' \
        "$programa" "${CI_PEST_DIR:?falta checkout externo}" "$base" "$blob" "$2"
    export CI_PEST_COMANDO="$remoto"
    bash "$S/verificar.sh" ci-dependabot-sin-xeon "$1" \
        'ssh -T -- "${CI_PEST_HOST:?falta ejecutor externo}" "$CI_PEST_COMANDO" < tests/Generador/CiSinDependabotAlXeonTest.php'
}
```

## Tarea 1: Aislar la detección YAML de la detección por línea

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Reemplaza los dos bloques `it(...)` que empiezan hoy en las líneas 219 y 234. Conserva los cuatro anteriores y el test de clasificadores. Conserva `clausulasDependabotAlXeon(string $contenido): array` con `list<int>` desde 1, `stripos($linea, 'dependabot[bot]')` y `/runs-on|RUNNER_CI|xeon|self-hosted/i`. Conserva `hallazgosDeJobsConDependabot(string $ruta, string $contenido): array` con `list<string>` en formato `ruta: job <nombre>`.

**Tests completos.** Copia los nowdocs con sus saltos exactos. El primer `runs-on` contiene un solo par `${{ … }}` y el renglón del actor carece de los marcadores que busca el detector por línea. El segundo deja el actor como elemento citado de la lista. [Expectativa `toBe()` de Pest](https://pestphp.com/docs/expectations#toBe)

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

**Verificación.** Ejecuta el lint local y luego el filtro en el ejecutor externo. [Filtro por descripción de Pest](https://pestphp.com/docs/filtering-tests#filter)

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 1 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && git diff --check HEAD'
registrar_pest 1 yaml
```

**Aceptación.** El primer bloque muestra `No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php`, `git diff --check` queda silencioso y el cierre indica `exit=0`. El segundo registra `PHP 8.5.x`, el comando Pest filtrado, `2 passed (4 assertions)` y `exit=0`. Los ejemplos de la revisión 2 que ponían el actor y el marcador del runner en el mismo renglón harían fallar la primera aserción. Un detector YAML que devolviera `[]` haría fallar la segunda aserción de ambos casos.

## Tarea 2: Comprobar el recorrido real y su orden

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Conserva la importación `use Illuminate\Support\Facades\File;`, los clasificadores y su test. Conserva la firma `function hallazgosDependabotAlXeonEnElArbol(?string $raiz = null): array`, el PHPDoc `@return list<string>` y el caso del árbol real sin argumentos.

1. Conserva `$raiz = rtrim($raiz ?? base_path(), '/').'/';` y `->in([$raiz.'.github/workflows', $raiz.'generador', $raiz.'tools', $raiz.'presets'])`. Conserva las exclusiones, el filtro de extensiones y las opciones de Finder.
2. Sustituye la asignación de `$relativa` dentro del `foreach` por `$relativa = substr($archivo->getPathname(), strlen($raiz));`. Conserva `ruta:línea` en workflows y código elegible, y `ruta: job <nombre>` en workflows elegibles.
3. Inserta `sort($hallazgos, SORT_STRING);` inmediatamente antes del `return $hallazgos;` de **esa función**.
4. Reemplaza el último `it(...)`, que empieza hoy en la línea 262, por el bloque siguiente. Elimina el `afterEach` que aparece inmediatamente después y borra por glob. El `finally` del test se encarga del directorio que crea.

**Test completo**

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

**Verificación [REPETIDO].** Ejecuta literalmente el primer comando con los **dos** `php -l` dentro de la misma invocación de `verificar.sh`. Después ejecuta `registrar_pest 2 ambos`. Si Pint cambia el PHP del checkout externo, incorpora ese formato al PHP local y repite ambos comandos. La evidencia aceptada debe probar los bytes que entren al commit.

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 2 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && php -l tests/Generador/CiHospedadoSinXeonTest.php && git diff --check HEAD'
registrar_pest 2 ambos
```

**Aceptación.** El registro de lint contiene estas dos líneas, seguidas del cierre `exit=0`. El `git diff --check HEAD` no emite salida.

```text
No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php
No syntax errors detected in tests/Generador/CiHospedadoSinXeonTest.php
```

El bloque Pest muestra `PHP 8.5.x`, `8 passed` para el candado, `2 passed` para compatibilidad y `exit=0`. La comparación se hace directamente sobre el retorno y exige los tres hallazgos exactos en el orden indicado. Si el recorrido usa el árbol real, falta la lista esperada. Si omite `presets/`, falta el tercer hallazgo. Si omite la detección YAML, faltan los dos `job pest`. Si acepta cualquiera de los dos archivos excluidos, aparece un hallazgo adicional. La limpieza solo apunta a `$raiz`.

## Tarea 3: Acreditar el árbol del commit y los blobs escaneados

**Archivos.** Crea el commit correctivo únicamente con `tests/Generador/CiSinDependabotAlXeonTest.php`. El escaneo incluye también el contenido final de `tests/Generador/CiHospedadoSinXeonTest.php`, cuya compatibilidad ya quedó incorporada. Los bloques usan directorios temporales y los registros normales de `verificar.sh`.

### Mensaje y prueba literal [REPETIDO]

Ejecuta el bloque una vez, con índice limpio y las tareas 1 y 2 verificadas. La cabecera se construye como argumento de `printf '%s\n'`, con el ID ya interpolado en el mismo renglón. El verificador vuelve a obtener el árbol desde el commit, repite la búsqueda y compara el cuerpo completo. Las coincidencias se obtienen de los tres PHP indicados.

```bash
(
    set -euo pipefail
    archivo=tests/Generador/CiSinDependabotAlXeonTest.php
    test -z "$(git diff --cached --name-only)"
    test "$(git diff --name-only HEAD)" = "$archivo"

    git add -- "$archivo"
    arbol=$(git write-tree)
    tmp=$(mktemp -d /tmp/ci-dependabot-mensaje.XXXXXX)
    trap 'rm -rf -- "$tmp"' EXIT

    git grep -n 'dependabot\[bot\]' "$arbol" -- \
        tests/Generador/CiDelNucleoTest.php \
        tests/Generador/CiHospedadoSinXeonTest.php \
        "$archivo" > "$tmp/coincidencias"

    {
        printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
        printf '%s\n' "Árbol examinado por git grep -n: $arbol"
        printf '%s\n' 'Salida literal de git grep -n:'
        cat "$tmp/coincidencias"
    } > "$tmp/mensaje"
    git commit --cleanup=verbatim --file "$tmp/mensaje"

    export CI_DEPENDABOT_ARBOL="$arbol"
    bash "$S/verificar.sh" ci-dependabot-sin-xeon 3 "$(cat <<'BASH'
set -euo pipefail
sha=$(git rev-parse HEAD)
arbol=$(git rev-parse "$sha^{tree}")
test "$arbol" = "${CI_DEPENDABOT_ARBOL:?falta el árbol preparado}"
tmp=$(mktemp -d /tmp/ci-dependabot-comparacion.XXXXXX)
trap 'rm -rf -- "$tmp"' EXIT

git grep -n 'dependabot\[bot\]' "$arbol" -- \
    tests/Generador/CiDelNucleoTest.php \
    tests/Generador/CiHospedadoSinXeonTest.php \
    tests/Generador/CiSinDependabotAlXeonTest.php > "$tmp/coincidencias"
{
    printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
    printf '%s\n' "Árbol examinado por git grep -n: $arbol"
    printf '%s\n' 'Salida literal de git grep -n:'
    cat "$tmp/coincidencias"
} > "$tmp/esperado"
git show -s --format=format:%B "$sha" > "$tmp/real"
cmp "$tmp/esperado" "$tmp/real"

printf 'SHA correctivo=%s árbol examinado=%s árbol del commit=%s\n' \
    "$sha" "$CI_DEPENDABOT_ARBOL" "$arbol"
sed -n '3,$p' "$tmp/real"
printf '%s\n' 'Mensaje y coincidencias verificados byte a byte'
test "$(git diff-tree --no-commit-id --name-only -r "$sha")" \
    = tests/Generador/CiSinDependabotAlXeonTest.php
bytes=$(git diff 672190e6 "$sha" -- \
    tests/Generador/CiSinDependabotAlXeonTest.php \
    tests/Generador/CiHospedadoSinXeonTest.php | wc -c)
printf 'Diff acumulado de los dos tests: %s bytes\n' "$bytes"
test "$bytes" -lt 20000
BASH
)"
)
```

**Aceptación.** El bloque `tarea=3` muestra el SHA completo, ambos IDs de árbol idénticos, la cabecera `Árbol examinado por git grep -n: <identificador>` en una sola línea, todas las coincidencias literales, la confirmación de `cmp`, el tamaño dentro del límite y `exit=0`.

### Alcance de los escáneres [REPETIDO]

Ejecuta el bloque después del commit. Cada invocación `final` crea su **propio** Git temporal con base vacía. Extrae los dos blobs dentro del comando registrado, verifica el hash de cada copia, registra ambos IDs y pasa los dos PHP en la raíz del Git temporal a su escáner. Esto permite que el detector universal incluya los archivos aunque excluya directorios llamados `tests`. [Exclusión del detector universal](/usr/local/bin/universal-pattern-detector:935) · [Reporte de cobertura](/usr/local/bin/universal-pattern-detector:1819)

```bash
(
    set -euo pipefail
    export CI_DEPENDABOT_ESCANEO_SHA
    CI_DEPENDABOT_ESCANEO_SHA=$(git rev-parse HEAD)

    preparar=$(cat <<'BASH'
set -euo pipefail
sha=${CI_DEPENDABOT_ESCANEO_SHA:?falta el SHA final}
test "$(git rev-parse HEAD)" = "$sha"
printf 'SHA escaneado: %s\n' "$sha"

dir=$(mktemp -d /tmp/ci-dependabot-escaneo.XXXXXX)
trap 'rm -rf -- "$dir"' EXIT
git -C "$dir" init --quiet --template=
git -C "$dir" -c core.hooksPath=/dev/null \
    -c user.name='Verificación local' -c user.email=verificacion@example.invalid \
    -c commit.gpgsign=false commit --allow-empty -qm 'Base vacía para el escaneo'

for nombre in CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php; do
    ruta="tests/Generador/$nombre"
    esperado=$(git rev-parse "$sha:$ruta")
    git cat-file blob "$sha:$ruta" > "$dir/$nombre"
    real=$(git hash-object --no-filters "$dir/$nombre")
    test "$real" = "$esperado"
    printf '%s blob=%s copia=%s igualdad=OK\n' "$nombre" "$esperado" "$real"
    git -C "$dir" -c core.hooksPath=/dev/null add -f -- "$nombre"
done

cd "$dir"
test "$(git diff --name-only HEAD)" = \
    "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
BASH
)

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$preparar
"$(cat <<'BASH'
rc=0
salida=$(red-team-fuzzer . 2>&1) || rc=$?
printf '%s\n' "$salida"
test "$rc" -eq 0
grep -Eq '^Alcance:.* · 2 archivos analizados$' <<< "$salida"
BASH
)

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$preparar
"$(cat <<'BASH'
rc=0
salida=$(universal-pattern-detector --with-semgrep . 2>&1) || rc=$?
printf '%s\n' "$salida"
test "$rc" -eq 0
grep -Eq '^Alcance:.* · 2 archivos analizados · semgrep: /' <<< "$salida"
if grep -Eiq 'no analizado|sin analizar|aviso: semgrep:' <<< "$salida"; then
    printf '%s\n' 'Cobertura incompleta en el detector universal'
    exit 1
fi
printf '%s\n' 'Semgrep sin avisos de cobertura incompleta'
BASH
)
)
```

Para ejecutar el bloque, las dos llamadas que concatenan el comando deben pasar **un solo argumento** a `verificar.sh`. Usa la forma `"$preparar"$'\n'"$(cat <<'BASH' … BASH … )"` al copiar cada llamada. Los cuerpos de ambos escáneres van dentro de esa sustitución entre comillas.

**Aceptación.** Hay dos bloques `tarea=final`, uno por escáner. Ambos muestran el SHA correctivo completo, los dos nombres, dos líneas `igualdad=OK` con `blob` y `copia` idénticos, `2 archivos analizados` y `exit=0`. El segundo muestra una configuración de Semgrep activa y la confirmación de cobertura completa. Si cambia `HEAD`, repite ambas verificaciones para el SHA que se publicará.

## Tarea 4: Publicar un PR nuevo y registrar CI para el SHA exacto

**Responsable** arquitecto. Sin cambios versionados. MiniMax entrega el commit y los registros de las tareas 1 a 3. El arquitecto toma el SHA del bloque `tarea=3`, coteja ambos bloques de escaneo y confirma que ese SHA sigue siendo `HEAD`. El CI se activa al abrir un PR hacia `develop`. [Disparadores de CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:14)

**Verificación numerada previa a publicar.** Actualiza `origin/develop`, comprueba el alcance del PR y verifica la exclusión de compatibilidad en el blob final.

```bash
git fetch origin refs/heads/develop:refs/remotes/origin/develop
bash "$S/verificar.sh" ci-dependabot-sin-xeon 4 "$(cat <<'BASH'
set -euo pipefail
sha=$(git rev-parse HEAD)
archivo=tests/Generador/CiSinDependabotAlXeonTest.php
test "$(git diff --name-only "origin/develop...$sha")" = "$archivo"
printf 'SHA revisado: %s\n' "$sha"
git diff --name-only "origin/develop...$sha"
git show "$sha:tests/Generador/CiHospedadoSinXeonTest.php" |
    grep -nF "['CiHospedadoSinXeonTest.php', 'CiSinDependabotAlXeonTest.php']"
BASH
)"
```

La salida esperada incluye el SHA completo, una única ruta, la línea de exclusión de ambos candados y `exit=0`. Si falla el alcance, detén la publicación y reporta el diff.

**Publicación y prueba de CI [REPETIDO].** Ejecuta en la misma sesión. Exporta `CI_DEPENDABOT_SHA` con el SHA completo del bloque `tarea=3`, antes de ejecutar este bloque. Obtén el número desde la URL de `gh pr create`. La rama nueva queda ligada al SHA y el PR apunta a `develop`. Si la creación devuelve error después de publicar la rama, consulta por esa rama y usa el PR de esta ronda si ya existe. [Manual de `gh pr view`](https://cli.github.com/manual/gh_pr_view) · [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
(
    set -euo pipefail
    sha=${CI_DEPENDABOT_SHA:?falta el SHA acreditado en la tarea 3}
    test "$(git rev-parse HEAD)" = "$sha"
    repo=Hefesto-spa/hefesto-scaffold
    rama="fix/ci-dependabot-sin-xeon-r4-${sha:0:12}"

    git push origin "$sha:refs/heads/$rama"
    url=$(gh pr create -R "$repo" --base develop --head "$rama" \
        --title 'Prueba el recorrido del candado de Dependabot' \
        --body 'Aísla la detección YAML y verifica los hallazgos del recorrido sobre un árbol temporal.')
    printf '%s\n' "$url"
    CI_DEPENDABOT_PR=$(gh pr view "$url" -R "$repo" --json number --jq .number)
    export CI_DEPENDABOT_PR CI_DEPENDABOT_RAMA="$rama"

    # Espera a que GitHub publique el job antes de iniciar el watch registrado.
    listo=0
    for intento in {1..20}; do
        estado=$(gh pr view "$CI_DEPENDABOT_PR" -R "$repo" --json headRefOid,statusCheckRollup)
        jq -e --arg sha "$sha" '.headRefOid == $sha' <<< "$estado" >/dev/null
        if jq -e 'any(.statusCheckRollup[]?; .name == "Pint + Pest")' <<< "$estado" >/dev/null; then
            listo=1
            break
        fi
        sleep 30
    done
    if [[ "$listo" != 1 ]]; then
        printf 'PR #%s SHA %s: GitHub todavía no publicó Pint + Pest\n' "$CI_DEPENDABOT_PR" "$sha" >&2
        exit 1
    fi

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=${CI_DEPENDABOT_PR:?falta el PR de esta ronda}
sha=${CI_DEPENDABOT_SHA:?falta el SHA acreditado}
rama=${CI_DEPENDABOT_RAMA:?falta la rama del correctivo}
[[ "$pr" =~ ^[0-9]+$ && "$pr" != 187 ]]
test "$(git rev-parse HEAD)" = "$sha"

identidad() {
    local datos oid
    datos=$(gh pr view "$pr" -R "$repo" --json headRefOid,baseRefName,headRefName,url)
    oid=$(jq -er '.headRefOid' <<< "$datos")
    printf 'PR #%s %s: headRefOid=%s SHA revisado=%s\n' "$pr" "$1" "$oid" "$sha"
    jq -er --arg sha "$sha" --arg rama "$rama" '
        select(.headRefOid == $sha and .baseRefName == "develop" and .headRefName == $rama)
        | [.url, .baseRefName, .headRefName] | @tsv
    ' <<< "$datos"
}

identidad antes
gh pr checks "$pr" -R "$repo" --watch --fail-fast --interval 30
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket)
jq -er '
    select(length > 0
        and all(.[]; .bucket == "pass" or .bucket == "skipping")
        and any(.[]; .name == "Pint + Pest" and .bucket == "pass"))
    | .[] | [.name, .bucket] | @tsv
' <<< "$checks"
identidad después
test "$(git rev-parse HEAD)" = "$sha"
BASH
)"
)
```

**Aceptación.** El bloque final identifica el PR nuevo hacia `develop`, contiene `--watch --fail-fast` y acredita el mismo `headRefOid` completo antes y después, idéntico al SHA revisado y escaneado. La tabla contiene `Pint + Pest` en `pass`, todos los demás checks en `pass` o `skipping` y el cierre da `exit=0`. Si cambia el SHA, vuelve a revisar el correctivo, repite las verificaciones de contenido para ese SHA y vuelve a acreditar CI. Ante un check rojo, deja la tarea abierta y registra el nombre y el SHA.

## Fuera de alcance

- Sistemas ya generados, otros repositorios y cambios al mecanismo general de selección de runners.
- Cambios a workflows, presets, generador, dependencias, configuración de Semgrep o código de los escáneres.
- Modificar `CiHospedadoSinXeonTest.php`, reescribir el historial, fusionar el PR o reutilizar los checks del #187 para esta ronda.
- Generar un proyecto completo, ejecutar cargas de CI en el Xeon o resolver fallos ajenos de `composer audit` o gitleaks.
- Abrir archivos de credenciales o llaves, o imprimir valores de secretos.

PLAN_LISTO
# Plan — ci-dependabot-sin-xeon

## Diagnóstico

- El preset `completo` copia el scaffold. Los presets pueden aportar workflows anidados en su árbol `archivos`, y `aplicar-motor-db.php` puede reescribir el workflow de CI después de la copia. El candado revisa los workflows raíz, los workflows de presets y el código que los escribe. En `HEAD` (`8e19f39654bd`), la búsqueda literal de `dependabot[bot]` en ese alcance y en `tests/Generador/` solo devuelve el propio candado. [presets/completo/Preset.php:41](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/completo/Preset.php:41) · [presets/python-fastapi/Preset.php:14](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/presets/python-fastapi/Preset.php:14) · [tools/aplicar-motor-db.php:262](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tools/aplicar-motor-db.php:262)
- La detección por línea ya usa `stripos` y los clasificadores ya limitan las rutas correctamente. El detector YAML examina `jobs.*.runs-on` como cadena o lista. Las dos pruebas YAML ya aíslan ambos detectores, pero el literal plegado contiene dos expresiones independientes y omite la selección del runner. [CiSinDependabotAlXeonTest.php:17](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:17) · [Clasificadores](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:38) · [Detector YAML](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:85) · [Casos YAML](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:219)
- El recorrido ya acepta una raíz temporal y llama a ambos detectores. `str_replace` quita todas las apariciones de la raíz, y el test reordena el resultado antes de compararlo. Su fixture produce dos hallazgos por workflow, carece de un PHP directamente bajo `.github/workflows/` y limpia por glob. El candado de CI hospedado ya exige `ubuntu-24.04` y excluye ambos candados de su búsqueda del conmutador. [Recorrido](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:139) · [Fixture actual](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiSinDependabotAlXeonTest.php:262) · [Compatibilidad](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/tests/Generador/CiHospedadoSinXeonTest.php:42)
- La revisión 4 identifica cuatro faltas de evidencia. El lint de la tarea 2 cubre un solo archivo y falta Pest con PHP 8.5. El cuerpo del commit contiene las coincidencias, pero la cabecera conserva `%s\n`. Los escáneres cuentan dos archivos, pero el registro carece de la comparación de blobs. Los checks archivados del PR #187 corresponden a `e6e255455f74`, anterior al `HEAD` revisado. `verificar.sh` registra la salida y el código real del comando que recibe. La compuerta exige al menos un bloque verde por tarea numerada. [Revisión 4](/home/cesar/.local/state/minimax-arquitecto/hefesto-scaffold-dependabot-sin-xeon-722477989172/ci-dependabot-sin-xeon/revision-4.md:1) · [verificar.sh:163](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:163) · [comprobar-entrega.sh:152](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:152)
- `composer.lock` fija Laravel `13.45.0`, Pest `4.7.8`, Finder `8.2.0` y Yaml `8.1.11`. El checkout del Xeon tiene `php8.5`, pero carece de `vendor/bin/pest`. El job `Pint + Pest` de GitHub configura PHP 8.5 y ejecuta Pest. `phpunit.xml` incluye `tests/Generador`. [Laravel](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:3209) · [Finder](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:8294) · [Pest](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:12518) · [Yaml](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/composer.lock:14845) · [PHP en CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:170) · [Pest en CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:278) · [Suite Generador](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/phpunit.xml:16)

## Patrones de diseño (Refactoring Guru)

**No**. Las funciones existentes y la raíz inyectable bastan para comprobar los detectores y el recorrido real.

## Cambios al plan

Se conservan los criterios de aceptación. El plan se entrega en una sola copia. Para Pest se hacen dos invocaciones de un archivo en la tarea 2, con los mismos ocho casos del candado y dos de compatibilidad. La evidencia de commit se verifica con `cmp`, cada escáner acredita sus propios blobs y el arquitecto obtiene el número del PR nuevo directamente de GitHub. El correctivo modifica un solo archivo. El diff acumulado de ambos tests contra `672190e6` mide hoy 10.960 bytes y debe quedar bajo 20.000 bytes.

### Reglas de ejecución

MiniMax ejecuta las tareas 1 a 3. El arquitecto ejecuta la tarea 4 y coordina el ejecutor PHP 8.5 fuera del Xeon. El Xeon admite `php -l`, Git, el registro de evidencias y los dos escáneres acotados. Pest, Pint, PHPStan, Composer, npm, Docker y builds se ejecutan fuera del Xeon. Corre los bloques desde la raíz del repositorio. `verificar.sh` escribe `.superpowers/minimax/ci-dependabot-sin-xeon/verificacion.txt` y su espejo.

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Para registrar Pest, el arquitecto debe disponer de un checkout dedicado fuera del Xeon, con Bash como shell remoto, PHP 8.5, dependencias instaladas del `composer.lock` y el mismo commit base que el checkout de MiniMax. Exporta `CI_PEST_HOST` con el destino SSH y `CI_PEST_DIR` con la ruta absoluta de ese checkout. No se confirmó un ejecutor disponible en esta revisión. Si falta, deja Pest pendiente y reporta ese requisito. El siguiente bloque define una función en la sesión local. Envía únicamente el PHP corregido al checkout dedicado y guarda la salida remota en la evidencia local.

```bash
registrar_pest() {
    local programa remoto base blob
    base=$(git rev-parse HEAD) || return
    blob=$(git hash-object --no-filters tests/Generador/CiSinDependabotAlXeonTest.php) || return
    programa=$(cat <<'BASH'
set -euo pipefail
cd "$1"
test "$(git rev-parse HEAD)" = "$2"
php -r 'exit(PHP_MAJOR_VERSION === 8 && PHP_MINOR_VERSION === 5 ? 0 : 1);'
php -v
test -f vendor/bin/pest
archivo=tests/Generador/CiSinDependabotAlXeonTest.php
cat > "$archivo"
test "$(git hash-object --no-filters "$archivo")" = "$3"
test "$(git diff --name-only HEAD)" = "$archivo"
printf 'Base Pest=%s blob probado=%s\n' "$2" "$3"

probar() {
    local cantidad=$1 salida rc=0
    shift
    printf 'Comando Pest:'
    printf ' %q' php vendor/bin/pest --compact --colors=never "$@"
    printf '\n'
    salida=$(php vendor/bin/pest --compact --colors=never "$@" 2>&1) || rc=$?
    printf '%s\n' "$salida"
    test "$rc" -eq 0
    grep -Eq "Tests:[[:space:]]+${cantidad} passed[[:space:]]+\(" <<< "$salida"
}

case "$4" in
    yaml)
        probar 2 "$archivo" --filter='detecta el job cuyo runs-on'
        ;;
    ambos)
        vendor/bin/pint --dirty --format agent
        test "$(git hash-object --no-filters "$archivo")" = "$3"
        test "$(git diff --name-only HEAD)" = "$archivo"
        probar 8 "$archivo"
        probar 2 tests/Generador/CiHospedadoSinXeonTest.php
        ;;
    *) exit 64 ;;
esac
BASH
    ) || return
    printf -v remoto 'bash -c %q bash %q %q %q %q' \
        "$programa" "${CI_PEST_DIR:?falta checkout externo}" "$base" "$blob" "$2"
    export CI_PEST_COMANDO="$remoto"
    bash "$S/verificar.sh" ci-dependabot-sin-xeon "$1" \
        'ssh -T -- "${CI_PEST_HOST:?falta ejecutor externo}" "$CI_PEST_COMANDO" < tests/Generador/CiSinDependabotAlXeonTest.php'
}
```

## Tarea 1: Aislar la detección YAML de la detección por línea

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Reemplaza los dos bloques `it(...)` que empiezan hoy en las líneas 219 y 234. Conserva los cuatro anteriores y el test de clasificadores. Conserva `clausulasDependabotAlXeon(string $contenido): array` con `list<int>` desde 1, `stripos($linea, 'dependabot[bot]')` y `/runs-on|RUNNER_CI|xeon|self-hosted/i`. Conserva `hallazgosDeJobsConDependabot(string $ruta, string $contenido): array` con `list<string>` en formato `ruta: job <nombre>`.

**Tests completos.** Copia los nowdocs con sus saltos exactos. El primer `runs-on` contiene un solo par `${{ … }}` y el renglón del actor carece de los marcadores que busca el detector por línea. El segundo deja el actor como elemento citado de la lista. [Expectativa `toBe()` de Pest](https://pestphp.com/docs/expectations#toBe)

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

**Verificación.** Ejecuta el lint local y luego el filtro en el ejecutor externo. [Filtro por descripción de Pest](https://pestphp.com/docs/filtering-tests#filter)

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 1 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && git diff --check HEAD'
registrar_pest 1 yaml
```

**Aceptación.** El primer bloque muestra `No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php`, `git diff --check` queda silencioso y el cierre indica `exit=0`. El segundo registra `PHP 8.5.x`, el comando Pest filtrado, `2 passed (4 assertions)` y `exit=0`. Los ejemplos de la revisión 2 que ponían el actor y el marcador del runner en el mismo renglón harían fallar la primera aserción. Un detector YAML que devolviera `[]` haría fallar la segunda aserción de ambos casos.

## Tarea 2: Comprobar el recorrido real y su orden

**Modificar** `tests/Generador/CiSinDependabotAlXeonTest.php`. Conserva la importación `use Illuminate\Support\Facades\File;`, los clasificadores y su test. Conserva la firma `function hallazgosDependabotAlXeonEnElArbol(?string $raiz = null): array`, el PHPDoc `@return list<string>` y el caso del árbol real sin argumentos.

1. Conserva `$raiz = rtrim($raiz ?? base_path(), '/').'/';` y `->in([$raiz.'.github/workflows', $raiz.'generador', $raiz.'tools', $raiz.'presets'])`. Conserva las exclusiones, el filtro de extensiones y las opciones de Finder.
2. Sustituye la asignación de `$relativa` dentro del `foreach` por `$relativa = substr($archivo->getPathname(), strlen($raiz));`. Conserva `ruta:línea` en workflows y código elegible, y `ruta: job <nombre>` en workflows elegibles.
3. Inserta `sort($hallazgos, SORT_STRING);` inmediatamente antes del `return $hallazgos;` de **esa función**.
4. Reemplaza el último `it(...)`, que empieza hoy en la línea 262, por el bloque siguiente. Elimina el `afterEach` que aparece inmediatamente después y borra por glob. El `finally` del test se encarga del directorio que crea.

**Test completo**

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

**Verificación [REPETIDO].** Ejecuta literalmente el primer comando con los **dos** `php -l` dentro de la misma invocación de `verificar.sh`. Después ejecuta `registrar_pest 2 ambos`. Si Pint cambia el PHP del checkout externo, incorpora ese formato al PHP local y repite ambos comandos. La evidencia aceptada debe probar los bytes que entren al commit.

```bash
bash "$S/verificar.sh" ci-dependabot-sin-xeon 2 'php -l tests/Generador/CiSinDependabotAlXeonTest.php && php -l tests/Generador/CiHospedadoSinXeonTest.php && git diff --check HEAD'
registrar_pest 2 ambos
```

**Aceptación.** El registro de lint contiene estas dos líneas, seguidas del cierre `exit=0`. El `git diff --check HEAD` no emite salida.

```text
No syntax errors detected in tests/Generador/CiSinDependabotAlXeonTest.php
No syntax errors detected in tests/Generador/CiHospedadoSinXeonTest.php
```

El bloque Pest muestra `PHP 8.5.x`, `8 passed` para el candado, `2 passed` para compatibilidad y `exit=0`. La comparación se hace directamente sobre el retorno y exige los tres hallazgos exactos en el orden indicado. Si el recorrido usa el árbol real, falta la lista esperada. Si omite `presets/`, falta el tercer hallazgo. Si omite la detección YAML, faltan los dos `job pest`. Si acepta cualquiera de los dos archivos excluidos, aparece un hallazgo adicional. La limpieza solo apunta a `$raiz`.

## Tarea 3: Acreditar el árbol del commit y los blobs escaneados

**Archivos.** Crea el commit correctivo únicamente con `tests/Generador/CiSinDependabotAlXeonTest.php`. El escaneo incluye también el contenido final de `tests/Generador/CiHospedadoSinXeonTest.php`, cuya compatibilidad ya quedó incorporada. Los bloques usan directorios temporales y los registros normales de `verificar.sh`.

### Mensaje y prueba literal [REPETIDO]

Ejecuta el bloque una vez, con índice limpio y las tareas 1 y 2 verificadas. La cabecera se construye como argumento de `printf '%s\n'`, con el ID ya interpolado en el mismo renglón. El verificador vuelve a obtener el árbol desde el commit, repite la búsqueda y compara el cuerpo completo. Las coincidencias se obtienen de los tres PHP indicados.

```bash
(
    set -euo pipefail
    archivo=tests/Generador/CiSinDependabotAlXeonTest.php
    test -z "$(git diff --cached --name-only)"
    test "$(git diff --name-only HEAD)" = "$archivo"

    git add -- "$archivo"
    arbol=$(git write-tree)
    tmp=$(mktemp -d /tmp/ci-dependabot-mensaje.XXXXXX)
    trap 'rm -rf -- "$tmp"' EXIT

    git grep -n 'dependabot\[bot\]' "$arbol" -- \
        tests/Generador/CiDelNucleoTest.php \
        tests/Generador/CiHospedadoSinXeonTest.php \
        "$archivo" > "$tmp/coincidencias"

    {
        printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
        printf '%s\n' "Árbol examinado por git grep -n: $arbol"
        printf '%s\n' 'Salida literal de git grep -n:'
        cat "$tmp/coincidencias"
    } > "$tmp/mensaje"
    git commit --cleanup=verbatim --file "$tmp/mensaje"

    export CI_DEPENDABOT_ARBOL="$arbol"
    bash "$S/verificar.sh" ci-dependabot-sin-xeon 3 "$(cat <<'BASH'
set -euo pipefail
sha=$(git rev-parse HEAD)
arbol=$(git rev-parse "$sha^{tree}")
test "$arbol" = "${CI_DEPENDABOT_ARBOL:?falta el árbol preparado}"
tmp=$(mktemp -d /tmp/ci-dependabot-comparacion.XXXXXX)
trap 'rm -rf -- "$tmp"' EXIT

git grep -n 'dependabot\[bot\]' "$arbol" -- \
    tests/Generador/CiDelNucleoTest.php \
    tests/Generador/CiHospedadoSinXeonTest.php \
    tests/Generador/CiSinDependabotAlXeonTest.php > "$tmp/coincidencias"
{
    printf '%s\n\n' 'test(ci): prueba la detección YAML y el recorrido del candado'
    printf '%s\n' "Árbol examinado por git grep -n: $arbol"
    printf '%s\n' 'Salida literal de git grep -n:'
    cat "$tmp/coincidencias"
} > "$tmp/esperado"
git show -s --format=format:%B "$sha" > "$tmp/real"
cmp "$tmp/esperado" "$tmp/real"

printf 'SHA correctivo=%s árbol examinado=%s árbol del commit=%s\n' \
    "$sha" "$CI_DEPENDABOT_ARBOL" "$arbol"
sed -n '3,$p' "$tmp/real"
printf '%s\n' 'Mensaje y coincidencias verificados byte a byte'
test "$(git diff-tree --no-commit-id --name-only -r "$sha")" \
    = tests/Generador/CiSinDependabotAlXeonTest.php
bytes=$(git diff 672190e6 "$sha" -- \
    tests/Generador/CiSinDependabotAlXeonTest.php \
    tests/Generador/CiHospedadoSinXeonTest.php | wc -c)
printf 'Diff acumulado de los dos tests: %s bytes\n' "$bytes"
test "$bytes" -lt 20000
BASH
)"
)
```

**Aceptación.** El bloque `tarea=3` muestra el SHA completo, ambos IDs de árbol idénticos, la cabecera `Árbol examinado por git grep -n: <identificador>` en una sola línea, todas las coincidencias literales, la confirmación de `cmp`, el tamaño dentro del límite y `exit=0`.

### Alcance de los escáneres [REPETIDO]

Ejecuta el bloque después del commit. Cada invocación `final` crea su **propio** Git temporal con base vacía. Extrae los dos blobs dentro del comando registrado, verifica el hash de cada copia, registra ambos IDs y pasa los dos PHP en la raíz del Git temporal a su escáner. Esto permite que el detector universal incluya los archivos aunque excluya directorios llamados `tests`. [Exclusión del detector universal](/usr/local/bin/universal-pattern-detector:935) · [Reporte de cobertura](/usr/local/bin/universal-pattern-detector:1819)

```bash
(
    set -euo pipefail
    export CI_DEPENDABOT_ESCANEO_SHA
    CI_DEPENDABOT_ESCANEO_SHA=$(git rev-parse HEAD)

    preparar=$(cat <<'BASH'
set -euo pipefail
sha=${CI_DEPENDABOT_ESCANEO_SHA:?falta el SHA final}
test "$(git rev-parse HEAD)" = "$sha"
printf 'SHA escaneado: %s\n' "$sha"

dir=$(mktemp -d /tmp/ci-dependabot-escaneo.XXXXXX)
trap 'rm -rf -- "$dir"' EXIT
git -C "$dir" init --quiet --template=
git -C "$dir" -c core.hooksPath=/dev/null \
    -c user.name='Verificación local' -c user.email=verificacion@example.invalid \
    -c commit.gpgsign=false commit --allow-empty -qm 'Base vacía para el escaneo'

for nombre in CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php; do
    ruta="tests/Generador/$nombre"
    esperado=$(git rev-parse "$sha:$ruta")
    git cat-file blob "$sha:$ruta" > "$dir/$nombre"
    real=$(git hash-object --no-filters "$dir/$nombre")
    test "$real" = "$esperado"
    printf '%s blob=%s copia=%s igualdad=OK\n' "$nombre" "$esperado" "$real"
    git -C "$dir" -c core.hooksPath=/dev/null add -f -- "$nombre"
done

cd "$dir"
test "$(git diff --name-only HEAD)" = \
    "$(printf '%s\n' CiHospedadoSinXeonTest.php CiSinDependabotAlXeonTest.php)"
git diff --name-only HEAD
BASH
)

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$preparar
"$(cat <<'BASH'
rc=0
salida=$(red-team-fuzzer . 2>&1) || rc=$?
printf '%s\n' "$salida"
test "$rc" -eq 0
grep -Eq '^Alcance:.* · 2 archivos analizados$' <<< "$salida"
BASH
)

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$preparar
"$(cat <<'BASH'
rc=0
salida=$(universal-pattern-detector --with-semgrep . 2>&1) || rc=$?
printf '%s\n' "$salida"
test "$rc" -eq 0
grep -Eq '^Alcance:.* · 2 archivos analizados · semgrep: /' <<< "$salida"
if grep -Eiq 'no analizado|sin analizar|aviso: semgrep:' <<< "$salida"; then
    printf '%s\n' 'Cobertura incompleta en el detector universal'
    exit 1
fi
printf '%s\n' 'Semgrep sin avisos de cobertura incompleta'
BASH
)
)
```

Para ejecutar el bloque, las dos llamadas que concatenan el comando deben pasar **un solo argumento** a `verificar.sh`. Usa la forma `"$preparar"$'\n'"$(cat <<'BASH' … BASH … )"` al copiar cada llamada. Los cuerpos de ambos escáneres van dentro de esa sustitución entre comillas.

**Aceptación.** Hay dos bloques `tarea=final`, uno por escáner. Ambos muestran el SHA correctivo completo, los dos nombres, dos líneas `igualdad=OK` con `blob` y `copia` idénticos, `2 archivos analizados` y `exit=0`. El segundo muestra una configuración de Semgrep activa y la confirmación de cobertura completa. Si cambia `HEAD`, repite ambas verificaciones para el SHA que se publicará.

## Tarea 4: Publicar un PR nuevo y registrar CI para el SHA exacto

**Responsable** arquitecto. Sin cambios versionados. MiniMax entrega el commit y los registros de las tareas 1 a 3. El arquitecto toma el SHA del bloque `tarea=3`, coteja ambos bloques de escaneo y confirma que ese SHA sigue siendo `HEAD`. El CI se activa al abrir un PR hacia `develop`. [Disparadores de CI](/home/cesar/ai-worktrees/hefesto-scaffold-dependabot-sin-xeon/.github/workflows/ci.yml:14)

**Verificación numerada previa a publicar.** Actualiza `origin/develop`, comprueba el alcance del PR y verifica la exclusión de compatibilidad en el blob final.

```bash
git fetch origin refs/heads/develop:refs/remotes/origin/develop
bash "$S/verificar.sh" ci-dependabot-sin-xeon 4 "$(cat <<'BASH'
set -euo pipefail
sha=$(git rev-parse HEAD)
archivo=tests/Generador/CiSinDependabotAlXeonTest.php
test "$(git diff --name-only "origin/develop...$sha")" = "$archivo"
printf 'SHA revisado: %s\n' "$sha"
git diff --name-only "origin/develop...$sha"
git show "$sha:tests/Generador/CiHospedadoSinXeonTest.php" |
    grep -nF "['CiHospedadoSinXeonTest.php', 'CiSinDependabotAlXeonTest.php']"
BASH
)"
```

La salida esperada incluye el SHA completo, una única ruta, la línea de exclusión de ambos candados y `exit=0`. Si falla el alcance, detén la publicación y reporta el diff.

**Publicación y prueba de CI [REPETIDO].** Ejecuta en la misma sesión. Exporta `CI_DEPENDABOT_SHA` con el SHA completo del bloque `tarea=3`, antes de ejecutar este bloque. Obtén el número desde la URL de `gh pr create`. La rama nueva queda ligada al SHA y el PR apunta a `develop`. Si la creación devuelve error después de publicar la rama, consulta por esa rama y usa el PR de esta ronda si ya existe. [Manual de `gh pr view`](https://cli.github.com/manual/gh_pr_view) · [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
(
    set -euo pipefail
    sha=${CI_DEPENDABOT_SHA:?falta el SHA acreditado en la tarea 3}
    test "$(git rev-parse HEAD)" = "$sha"
    repo=Hefesto-spa/hefesto-scaffold
    rama="fix/ci-dependabot-sin-xeon-r4-${sha:0:12}"

    git push origin "$sha:refs/heads/$rama"
    url=$(gh pr create -R "$repo" --base develop --head "$rama" \
        --title 'Prueba el recorrido del candado de Dependabot' \
        --body 'Aísla la detección YAML y verifica los hallazgos del recorrido sobre un árbol temporal.')
    printf '%s\n' "$url"
    CI_DEPENDABOT_PR=$(gh pr view "$url" -R "$repo" --json number --jq .number)
    export CI_DEPENDABOT_PR CI_DEPENDABOT_RAMA="$rama"

    # Espera a que GitHub publique el job antes de iniciar el watch registrado.
    listo=0
    for intento in {1..20}; do
        estado=$(gh pr view "$CI_DEPENDABOT_PR" -R "$repo" --json headRefOid,statusCheckRollup)
        jq -e --arg sha "$sha" '.headRefOid == $sha' <<< "$estado" >/dev/null
        if jq -e 'any(.statusCheckRollup[]?; .name == "Pint + Pest")' <<< "$estado" >/dev/null; then
            listo=1
            break
        fi
        sleep 30
    done
    if [[ "$listo" != 1 ]]; then
        printf 'PR #%s SHA %s: GitHub todavía no publicó Pint + Pest\n' "$CI_DEPENDABOT_PR" "$sha" >&2
        exit 1
    fi

    bash "$S/verificar.sh" ci-dependabot-sin-xeon final "$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=${CI_DEPENDABOT_PR:?falta el PR de esta ronda}
sha=${CI_DEPENDABOT_SHA:?falta el SHA acreditado}
rama=${CI_DEPENDABOT_RAMA:?falta la rama del correctivo}
[[ "$pr" =~ ^[0-9]+$ && "$pr" != 187 ]]
test "$(git rev-parse HEAD)" = "$sha"

identidad() {
    local datos oid
    datos=$(gh pr view "$pr" -R "$repo" --json headRefOid,baseRefName,headRefName,url)
    oid=$(jq -er '.headRefOid' <<< "$datos")
    printf 'PR #%s %s: headRefOid=%s SHA revisado=%s\n' "$pr" "$1" "$oid" "$sha"
    jq -er --arg sha "$sha" --arg rama "$rama" '
        select(.headRefOid == $sha and .baseRefName == "develop" and .headRefName == $rama)
        | [.url, .baseRefName, .headRefName] | @tsv
    ' <<< "$datos"
}

identidad antes
gh pr checks "$pr" -R "$repo" --watch --fail-fast --interval 30
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket)
jq -er '
    select(length > 0
        and all(.[]; .bucket == "pass" or .bucket == "skipping")
        and any(.[]; .name == "Pint + Pest" and .bucket == "pass"))
    | .[] | [.name, .bucket] | @tsv
' <<< "$checks"
identidad después
test "$(git rev-parse HEAD)" = "$sha"
BASH
)"
)
```

**Aceptación.** El bloque final identifica el PR nuevo hacia `develop`, contiene `--watch --fail-fast` y acredita el mismo `headRefOid` completo antes y después, idéntico al SHA revisado y escaneado. La tabla contiene `Pint + Pest` en `pass`, todos los demás checks en `pass` o `skipping` y el cierre da `exit=0`. Si cambia el SHA, vuelve a revisar el correctivo, repite las verificaciones de contenido para ese SHA y vuelve a acreditar CI. Ante un check rojo, deja la tarea abierta y registra el nombre y el SHA.

## Fuera de alcance

- Sistemas ya generados, otros repositorios y cambios al mecanismo general de selección de runners.
- Cambios a workflows, presets, generador, dependencias, configuración de Semgrep o código de los escáneres.
- Modificar `CiHospedadoSinXeonTest.php`, reescribir el historial, fusionar el PR o reutilizar los checks del #187 para esta ronda.
- Generar un proyecto completo, ejecutar cargas de CI en el Xeon o resolver fallos ajenos de `composer audit` o gitleaks.
- Abrir archivos de credenciales o llaves, o imprimir valores de secretos.

PLAN_LISTO
