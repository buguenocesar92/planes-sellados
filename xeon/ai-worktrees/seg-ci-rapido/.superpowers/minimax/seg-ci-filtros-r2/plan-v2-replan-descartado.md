# seg-ci-filtros-r2: en un PR a develop, cada job pesado corre solo si cambió lo suyo

## Diagnóstico

### Línea base y motivación
Medición de base, CI de PR verde (run 47231733880, PR de `fix/emulador-runner-grande`): 31 min de punta a punta.
- Playwright E2E: 1/2 = 27,0 min y 2/2 = 26,4 min.
- Pint + Pest: 1/4 a 4/4 entre 13,7 y 17,6 min.
- E2E del APK en emulador: 13,5 min. Espera a `tests` (`.github/workflows/ci.yml`, job `e2e-android`).
- Vision 0,8 min, Transcriptor 0,7 min.
- Antes de este cambio, todos los jobs pesados corrían en cualquier PR que no fuera solo docs (`paths-ignore`, `.github/workflows/ci.yml:19-34`).

Filtros previos (no se tocan):
- `cambios-terreno` filtra `e2e-android`.
- `avd.yml` filtra con `paths` + `schedule`.
- `ya-probado` (`.github/workflows/ci.yml:83`) salta pesados solo si el mismo árbol ya pasó verde con `success` en todos los jobs pesados; un PR filtrado nunca deja el árbol «probado» para release y el push a `develop`/`main` vuelve a correr completo.

Barridos de dependencias verificados por el arquitecto:
- Ningún test de Pest lee `vision/{app,tests}` ni `transcriptor/{app,tests}` (solo Dockerfiles en `tests/Unit/VersionDePythonFijadaPorDigestTest.php:61-62`), y ninguno de esos prefijos calza con la regex de `cambios-terreno`.
- Ninguna spec de Playwright ni config de build de `e2e` lee prefijos de `EXENTOS_DE_E2E` (Vitest corre en `tests`, no en `e2e`).

### Estado actual en el árbol de trabajo (tras ronda 2 / `revision-2.md`)
Ya están implementados, en alcance y verificados (el CI del PR #413 incluyendo `CI listo` pasó en verde, y los ítems 1, 2, 3, 4, 6, 7, 8 y 10 de `revision-1.md` quedaron resueltos):
- `.github/workflows/ci.yml` (`:4-6`, `:72-75`, `:232-235`, `:253-275`, `:1759-1778`, y `needs`/`if` en `tests`, `e2e`, `vision`, `transcriptor`).
- `tools/ci/cambios-por-ruta.sh` (`:1-102`).
- `tools/ci/ci-listo.sh` (`:1-113`).
- `tests/Feature/JobsLivianosEnGitHubTest.php` (`:31`).
- `tests/Unit/FiltrosPorRutaDelCiTest.php` excepto los dos defectos puntuales listados abajo.

Quedan EXACTAMENTE **3 defectos pendientes** reportados en `revision-2.md` (dos de ellos `[REPETIDO]`):
1. **`[REPETIDO]` `tests/Unit/FiltrosPorRutaDelCiTest.php:270,306-326`**: el caso `'tests failure y android'` solo comprueba `$contiene = '::error::e2e-android skipped'` y el conteo/unicidad de IDs en stdout, pero NO exige `::error::tests failure`. Ocurrió porque la tupla solo guarda una cadena en `$contiene` y el bloque especial en `:323-325` solo se agregó para `'redis y seguridad skipped'`.
2. **Regresión de ronda 2 en `tests/Unit/FiltrosPorRutaDelCiTest.php:105-106,125`**: al pasar `FAKE_CAMBIOS` a `false` donde no se usa, los casos `'b PR a main'` (`:105`), `'b2 PR a release'` (`:106`) y `'r3 base ausente'` (`:125`) quedaron con `false` en vez de `'vision/app/caras.py'`, rompiendo la especificación de esos 3 casos (que deben demostrar que la regla 1 ignora rutas de `vision/app/caras.py` sin llamar a `git`).
3. **`[REPETIDO]` `.superpowers/minimax/seg-ci-filtros-r2/commits.md:23`**: la línea 23 agrupa los comentarios de `ci.yml` en una sola línea genérica (`- [x] Los comentarios de \`ci.yml\` quedaron corregidos, ubicados en sus bloques y cubiertos por aserciones.`) en lugar de 4 líneas `- [x]` separadas, una por cada subcadena literal exigida.

## Patrones de diseño (Refactoring Guru)
**No**: es un filtro de rutas en shell, un job agregador de resultados y correcciones puntuales en sus pruebas unitarias y checklist.

## Tarea 1: Filtro por rutas y job «CI listo» (YA CUMPLIDA — conservar sin cambios)

### Archivos ya cumplidos (NO modificar ni revertir)
- `tools/ci/cambios-por-ruta.sh`
- `tools/ci/ci-listo.sh`
- `.github/workflows/ci.yml`
- `tests/Feature/JobsLivianosEnGitHubTest.php`

### Contrato vigente ya cumplido
- `tools/ci/cambios-por-ruta.sh` (`set -uo pipefail`, sin `set -e` ni `set -euo`):
  - Instala `trap 'if [ "$decidido" != true ]; then pest=true; e2e=true; vision=true; transcriptor=true; echo "::warning ..."; printf ... >> "$salida"; fi; exit 0' EXIT` y sale siempre con `0`.
  - Declara en una sola línea cada arreglo:
    - `EXENTOS_DE_PEST=('vision/app/' 'vision/tests/' 'transcriptor/app/' 'transcriptor/tests/')`
    - `EXENTOS_DE_E2E=('tests/Unit/' 'tests/Feature/' 'vision/' 'transcriptor/' 'android/' 'tools/e2e-android/' 'deploy/' '.githooks/' '.github/workflows/')`
  - Reglas en orden: (1) `EVENTO != pull_request` o `BASE_REF != develop` o vacíos → todo `true` sin git ni `::warning`; (2) `BASE_DEL_PR` no calza `^[0-9a-f]{7,40}$` → todo `true` con `::warning` sin git; (3) `git -c core.quotePath=false diff --no-renames --name-only "$BASE_DEL_PR"...HEAD` falla o queda vacío (descartando líneas vacías) → todo `true` con `::warning`; (4) `.github/workflows/ci.yml` o `tools/ci/*` → todo `true`; (5) clasificación por prefijos de `vision/`, `transcriptor/`, `EXENTOS_DE_PEST` y `EXENTOS_DE_E2E`. Nunca imprime rutas del diff.
- `tools/ci/ci-listo.sh`:
  - Verifica `jq`, declara en una sola línea `PARES_DE_SALTO='{"tests":"pest","e2e":"e2e","vision":"vision","transcriptor":"transcriptor"}'`.
  - Validación corta: `NECESIDADES` vacío/no JSON/no objeto → `::error::NECESIDADES inválidas` (exit 1); falta `cambios`, `ya-probado` o `cambios-terreno` → `::error::<clave> missing` (exit 1).
  - Dos pasadas completas que acumulan antes de imprimir (en orden `jq -r 'keys[]'`), guardando consultas `jq` con `objects` y `strings`, sanitizando `result` fuera de `success|failure|cancelled|skipped` como `desconocido`, permitiendo `skipped` solo a claves de `PARES_DE_SALTO` (por su clave en `cambios.outputs == "false"` o `ya-probado.outputs.probado == "true"`) y a `e2e-android` (`terreno == "false"` o `android == "true"`), y emitiendo el mensaje con `EXENTOS_DE_PEST` si `e2e-android` es `skipped` con `terreno=true` y `tests` saltado por `pest=false`.
- `.github/workflows/ci.yml`:
  - `cambios` (`name: ¿Qué cambió en este PR?`) sin `needs`/`permissions`/`continue-on-error`, `timeout-minutes: 5`, checkout `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` con `fetch-depth: 0`, paso `id: filtro` con `EVENTO`, `BASE_REF`, `BASE_DEL_PR`, outputs `pest`, `e2e`, `vision`, `transcriptor`.
  - `tests`, `e2e`, `vision`, `transcriptor` con `needs: [ya-probado, cambios]` e `if: ${{ !cancelled() && needs.ya-probado.outputs.probado != 'true' && needs.cambios.outputs.<clave> != 'false' }}`.
  - `ci-listo` (`name: CI listo`) con `needs` = todos los demás jobs, `if: ${{ always() }}`, `timeout-minutes: 5`, sin `permissions`/`continue-on-error`, `env.NECESIDADES: ${{ toJSON(needs) }}`, checkout fijado y `bash tools/ci/ci-listo.sh`.
  - Comentarios corregidos en sus bloques exactos con las 4 subcadenas literales (`El push a develop corre el CI completo`, `Un PR filtrado también deja la constancia`, `«CI listo» es el check que resume ci.yml`, `Si falla «¿Qué cambió en este PR?», se relanza la corrida`) y sin `El push directo a develop NO gasta CI`.
- `tests/Feature/JobsLivianosEnGitHubTest.php`: incluye `'cambios'` y `'ci-listo'` en `'ci.yml' => [...]`.

### Criterios de aceptación de Tarea 1
- Ninguno de estos 4 archivos tiene cambios adicionales respecto al estado actual validado en `revision-2.md` y el comando completo de verificación (al final de la Tarea 3) sale con código `0`.

## Tarea 2: Corregir en `tests/Unit/FiltrosPorRutaDelCiTest.php` los ítems 1 (`[REPETIDO]`) y 2 de `revision-2.md`

### Archivo exacto a modificar
- `tests/Unit/FiltrosPorRutaDelCiTest.php` (ÚNICO archivo PHP a tocar).

### Qué cambiar (paso a paso, fragmentos exactos)

#### Paso 2.1 — Restaurar `'vision/app/caras.py'` en `'b PR a main'`, `'b2 PR a release'` y `'r3 base ausente'` (ítem 2 de `revision-2.md`)
En `filtrosPorRutaCiCasosCambios()` (`tests/Unit/FiltrosPorRutaDelCiTest.php:104-128`):
- **NO tocar** `false` en `'a push'` (`:104`), `'c git falla'` (`:107`), `'r evento ausente'` (`:123`), `'r4 sha inyectado'` (`:126`) ni `'r5 sha falso'` (`:127`).
- **NO tocar** `''` en `'d diff vacío'` (`:108`) ni `'r2 sha vacío'` (`:124`).
- **Reemplazar exactamente** las líneas `105-106`:

Antes (`tests/Unit/FiltrosPorRutaDelCiTest.php:105-106`):
```php
        'b PR a main' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'main', 'BASE_DEL_PR' => '0123abcd'], false, $todo, false, false),
        'b2 PR a release' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'release/x', 'BASE_DEL_PR' => '0123abcd'], false, $todo, false, false),
```

Después:
```php
        'b PR a main' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'main', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
        'b2 PR a release' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'release/x', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
```

- **Reemplazar exactamente** la línea `125`:

Antes (`tests/Unit/FiltrosPorRutaDelCiTest.php:125`):
```php
        'r3 base ausente' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => false, 'BASE_DEL_PR' => '0123abcd'], false, $todo, false, false),
```

Después:
```php
        'r3 base ausente' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => false, 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
```

#### Paso 2.2 — Exigir también `::error::tests failure` en `'tests failure y android'` (`[REPETIDO]`, ítem 1 de `revision-2.md`)
En `it('resume todas las necesidades y acumula los rechazos hasta el final', ...)` (`tests/Unit/FiltrosPorRutaDelCiTest.php:323-326`):
- **NO tocar** la línea `270` (`'tests failure y android' => [['tests.result' => 'failure', 'e2e-android.result' => 'skipped'], 1, '::error::e2e-android skipped'],`): sigue cobrando `::error::e2e-android skipped`.
- **NO tocar** el bloque de líneas `311-322`: sigue cobrando `count($necesidades)` líneas en stdout y unicidad de cada id.
- **Reemplazar exactamente** el bloque de las líneas `323-326`:

Antes (`tests/Unit/FiltrosPorRutaDelCiTest.php:323-326`):
```php
        if ($nombre === 'redis y seguridad skipped') {
            expect($salida)->toContain('::error::seguridad skipped');
        }
    }
```

Después:
```php
        if ($nombre === 'redis y seguridad skipped') {
            expect($salida)->toContain('::error::seguridad skipped');
        }
        if ($nombre === 'tests failure y android') {
            expect($salida)->toContain('::error::tests failure');
        }
    }
```

### Test completo de la parte modificada (TDD)
El test `tests/Unit/FiltrosPorRutaDelCiTest.php` ya existe completo; los dos bloques completos que prueban esta tarea son:

1. Casos de `filtrosPorRutaCiCasosCambios()` (`tests/Unit/FiltrosPorRutaDelCiTest.php:103-138`) ejecutados por `it('clasifica los cambios por ruta y siempre deja cuatro outputs', ...)` (`:140-164`):
```php
    return [
        'a push' => $caso(['EVENTO' => 'push', 'BASE_REF' => 'develop', 'BASE_DEL_PR' => '0123abcd'], false, $todo, false, false),
        'b PR a main' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'main', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
        'b2 PR a release' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'release/x', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
        'c git falla' => $caso($pr, false, $todo, true, true, true),
        'd diff vacío' => $caso($pr, '', $todo, true),
        'e workflow' => $caso($pr, '.github/workflows/ci.yml', $todo),
        'f filtro' => $caso($pr, 'tools/ci/ci-listo.sh', $todo),
        'g vision app' => $caso($pr, 'vision/app/caras.py', ['pest' => 'false', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'false']),
        'g2 vacías' => $caso($pr, "\nvision/app/caras.py\n\nvision/tests/test_x.py", ['pest' => 'false', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'false']),
        'h vision Dockerfile' => $caso($pr, 'vision/Dockerfile', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'false']),
        'i transcriptor app' => $caso($pr, 'transcriptor/app/audio.py', ['pest' => 'false', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'true']),
        'j tests Feature' => $caso($pr, 'tests/Feature/CualquieraTest.php', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'k app' => $caso($pr, 'app/Models/Turno.php', ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'l workflow apk' => $caso($pr, '.github/workflows/apk.yml', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'm mezcla vision' => $caso($pr, "resources/views/sitio/portada.blade.php\nvision/app/caras.py", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'true', 'transcriptor' => 'false']),
        'n desconocida' => $caso($pr, 'ruta/nueva/desconocida.txt', ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'o renombre' => $caso($pr, "app/Viejo.php\nvision/app/nuevo.py", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'true', 'transcriptor' => 'false']),
        'p dos exentos' => $caso($pr, "vision/tests/test_caras.py\ntranscriptor/app/audio.py", ['pest' => 'false', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'true']),
        'q android' => $caso($pr, "vision/app/x.py\nandroid/app/build.gradle", ['pest' => 'true', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'false']),
        'r evento ausente' => $caso(['EVENTO' => false, 'BASE_REF' => 'develop', 'BASE_DEL_PR' => '0123abcd'], false, $todo, false, false),
        'r2 sha vacío' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'develop', 'BASE_DEL_PR' => ''], '', $todo, true, false),
        'r3 base ausente' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => false, 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),
        'r4 sha inyectado' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'develop', 'BASE_DEL_PR' => '--output=/tmp/x'], false, $todo, true, false),
        'r5 sha falso' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'develop', 'BASE_DEL_PR' => false], false, $todo, true, false),
        's línea de comando' => $caso($pr, "vision/app/caras.py\n::error::inyectada", ['pest' => 'true', 'e2e' => 'true', 'vision' => 'true', 'transcriptor' => 'false']),
        't deploy' => $caso($pr, 'deploy/vision-remoto/Caddyfile', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'u hook' => $caso($pr, '.githooks/pre-commit', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'v android tools' => $caso($pr, 'tools/e2e-android/avd.conf', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'w unit' => $caso($pr, 'tests/Unit/X.php', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'false']),
        'x vision raíz' => $caso($pr, 'vision/application.py', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'true', 'transcriptor' => 'false']),
        'y visionaria' => $caso($pr, 'visionaria/x.py', ['pest' => 'true', 'e2e' => 'true', 'vision' => 'false', 'transcriptor' => 'false']),
        'z transcriptor extra' => $caso($pr, 'transcriptor/tests_extra/a.py', ['pest' => 'true', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'true']),
        'za transcriptor tests' => $caso($pr, 'transcriptor/tests/test_audio.py', ['pest' => 'false', 'e2e' => 'false', 'vision' => 'false', 'transcriptor' => 'true']),
    ];
```

2. Test completo `it('resume todas las necesidades y acumula los rechazos hasta el final', ...)` (`tests/Unit/FiltrosPorRutaDelCiTest.php:289-339`):
```php
it('resume todas las necesidades y acumula los rechazos hasta el final', function (): void {
    $definidos = filtrosPorRutaCiCasosListo();

    foreach ($definidos['casos'] as $nombre => [$cambios, $codigo, $contiene]) {
        $necesidades = filtrosPorRutaCiNecesidadesBase();
        foreach ($cambios as $ruta => $valor) {
            if ($valor === null && ! str_contains($ruta, '.')) {
                unset($necesidades[$ruta]);

                continue;
            }
            $necesidades = filtrosPorRutaCiAplicarCambios($necesidades, [$ruta => $valor]);
        }
        $resultado = filtrosPorRutaCiEjecutarListo($necesidades);

        $salida = $resultado['stdout'].$resultado['stderr'];
        expect($resultado['codigo'])->toBe($codigo, $nombre.': '.$salida);
        if ($contiene !== null) {
            expect($salida)->toContain($contiene);
        }
        expect($salida)->not->toContain('::error::x');

        if (in_array($nombre, ['todo success', 'failure', 'tests failure y android', 'redis y seguridad skipped'], true)) {
            $lineas = preg_split('/\R/', trim($resultado['stdout']), -1, PREG_SPLIT_NO_EMPTY);
            expect($lineas)->toHaveCount(count($necesidades), $nombre.': '.$salida);
            $ids = array_map(static function (string $linea): string {
                $id = preg_split('/\s+/', $linea)[0];

                return str_starts_with($id, '::error::') ? substr($id, 9) : $id;
            }, $lineas);
            foreach (array_keys($necesidades) as $id) {
                expect(array_count_values($ids)[$id] ?? 0)->toBe(1, $nombre.': '.$salida);
            }
        }
        if ($nombre === 'redis y seguridad skipped') {
            expect($salida)->toContain('::error::seguridad skipped');
        }
        if ($nombre === 'tests failure y android') {
            expect($salida)->toContain('::error::tests failure');
        }
    }

    foreach (['', 'no-json', '[]'] as $crudo) {
        $resultado = filtrosPorRutaCiEjecutarListo([], $crudo);
        expect($resultado['codigo'])->toBe(1)
            ->and($resultado['stdout'])->toContain('::error::NECESIDADES inválidas');
    }
})->skip(
    fn (): bool => (new ExecutableFinder)->find('bash') === null || (new ExecutableFinder)->find('jq') === null,
    'bash y jq no están instalados',
);
```

### Comando exacto de verificación y salida esperada
```bash
python3 - <<'PY'
from pathlib import Path
t = Path("tests/Unit/FiltrosPorRutaDelCiTest.php").read_text(encoding="utf-8")
for esperado in [
    "'b PR a main' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'main', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),",
    "'b2 PR a release' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => 'release/x', 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),",
    "'r3 base ausente' => $caso(['EVENTO' => 'pull_request', 'BASE_REF' => false, 'BASE_DEL_PR' => '0123abcd'], 'vision/app/caras.py', $todo, false, false),",
    "if ($nombre === 'tests failure y android') {\n            expect($salida)->toContain('::error::tests failure');\n        }",
]:
    assert esperado in t, f"FALTA: {esperado}"
assert t.count("::error::tests failure") == 2, f"Esperadas 2 ocurrencias, hay {t.count('::error::tests failure')}"
print("OK: Tarea 2 verificada")
PY
./vendor/bin/pest tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-skipped --fail-on-incomplete && ./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php
```
Salida esperada:
- `OK: Tarea 2 verificada`
- Pest pasa todos los casos de `tests/Unit/FiltrosPorRutaDelCiTest.php` con `0 skipped`, `0 incomplete` y exit code `0`.
- Pint reporta `PASS` con exit code `0`.

### Criterios de aceptación de Tarea 2
1. En `tests/Unit/FiltrosPorRutaDelCiTest.php`, `'b PR a main'`, `'b2 PR a release'` y `'r3 base ausente'` pasan `'vision/app/caras.py'` como segundo argumento (`$cambios`), mientras `'a push'`, `'c git falla'`, `'r evento ausente'`, `'r4 sha inyectado'` y `'r5 sha falso'` mantienen `false`.
2. En `tests/Unit/FiltrosPorRutaDelCiTest.php`, el caso `'tests failure y android'` exige las tres cosas: `::error::e2e-android skipped`, `::error::tests failure`, y `count($necesidades)` líneas en stdout con cada id exactamente una vez.
3. El script de verificación de arriba imprime `OK: Tarea 2 verificada`, y tanto Pest como Pint `--test` salen con código `0`.

## Tarea 3: Desglosar las 4 líneas `[x]` de comentarios de `ci.yml` en `.superpowers/minimax/seg-ci-filtros-r2/commits.md` (`[REPETIDO]` ítem 3) y correr la verificación completa

### Archivo exacto a modificar
- `.superpowers/minimax/seg-ci-filtros-r2/commits.md` (solo línea 23).

### Qué cambiar (paso a paso, fragmento exacto)
En `.superpowers/minimax/seg-ci-filtros-r2/commits.md`, reemplazar la **única línea 23**:

Antes (`.superpowers/minimax/seg-ci-filtros-r2/commits.md:23`):
```markdown
- [x] Los comentarios de `ci.yml` quedaron corregidos, ubicados en sus bloques y cubiertos por aserciones.
```

Después (reemplazar esa línea por estas **4 líneas exactas**, una por cada subcadena literal; no unirlas en una sola línea ni cambiar los caracteres `«`, `»`, `¿`, `?` ni las tildes):
```markdown
- [x] Comentario en `ci.yml` verificado: `El push a develop corre el CI completo`
- [x] Comentario en `ci.yml` verificado: `Un PR filtrado también deja la constancia`
- [x] Comentario en `ci.yml` verificado: `«CI listo» es el check que resume ci.yml`
- [x] Comentario en `ci.yml` verificado: `Si falla «¿Qué cambió en este PR?», se relanza la corrida`
```

No eliminar ninguna otra línea del checklist existente (`:15-22` y `:24-26`).

### Test que lo prueba (verificación automatizada de las 4 líneas `[x]` distintas + suite completa)
```bash
python3 - <<'PY'
from pathlib import Path
ruta = Path(".superpowers/minimax/seg-ci-filtros-r2/commits.md")
lineas = [l for l in ruta.read_text(encoding="utf-8").splitlines() if l.startswith("- [x] ")]
requeridas = [
    "El push a develop corre el CI completo",
    "Un PR filtrado también deja la constancia",
    "«CI listo» es el check que resume ci.yml",
    "Si falla «¿Qué cambió en este PR?», se relanza la corrida",
]
indices = set()
for req in requeridas:
    hits = [i for i, l in enumerate(lineas) if req in l]
    assert len(hits) == 1, f"Se esperaba exactamente 1 línea '- [x] ' con {req!r}, hay {len(hits)}"
    indices.add(hits[0])
assert len(indices) == 4, f"Las 4 subcadenas deben estar en 4 líneas '- [x] ' distintas, hay {len(indices)}"
print("OK: 4 líneas [x] distintas verificadas en commits.md")
PY
```

### Comando exacto de verificación completa y salida esperada
Tras pasar la comprobación de `commits.md`, correr de nuevo el comando literal completo de verificación de la Tarea 1:
```bash
bash -c 'set -e; { command -v shellcheck >/dev/null && command -v jq >/dev/null && command -v actionlint >/dev/null && command -v python3 >/dev/null && python3 -c "import yaml" && git rev-parse --verify -q origin/develop >/dev/null && test -f ~/.local/share/arquitecto-carriles/lint-workflows.sh; } || { echo "falta herramienta"; exit 3; }; shellcheck tools/ci/cambios-por-ruta.sh tools/ci/ci-listo.sh; T=$( { grep -rlE "\.github/workflows|workflows/" tests --include=*.php | grep -v CallejeroEnElDespliegueTest; echo tests/Unit/FiltrosPorRutaDelCiTest.php; echo tests/Feature/DocumentacionAlDiaTest.php; } | sort -u ); ./vendor/bin/pest $T --fail-on-skipped --fail-on-incomplete; node --test $(grep -lE "workflows" tests/js/*.test.js); ./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php; bash ~/.local/share/arquitecto-carriles/lint-workflows.sh'
```
Salida esperada:
- El script Python imprime `OK: 4 líneas [x] distintas verificadas en commits.md` (rc=0).
- `shellcheck` sobre `tools/ci/cambios-por-ruta.sh` y `tools/ci/ci-listo.sh`: 0 hallazgos (rc=0).
- `./vendor/bin/pest $T --fail-on-skipped --fail-on-incomplete`: todos los tests en verde, 0 skipped, 0 incomplete (rc=0).
- `node --test $(grep -lE "workflows" tests/js/*.test.js)`: 55 pass, 0 skipped (rc=0).
- `./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php`: `PASS` (rc=0).
- `lint-workflows.sh`: `nuevos=0` (rc=0). (Salida 3 = falta herramienta → `bloqueo.md`, no editar código.)

### Criterios de aceptación de Tarea 3
1. `.superpowers/minimax/seg-ci-filtros-r2/commits.md` contiene exactamente 4 líneas `- [x] ` separadas, cada una con una de las 4 subcadenas literales exigidas (`El push a develop corre el CI completo`, `Un PR filtrado también deja la constancia`, `«CI listo» es el check que resume ci.yml`, `Si falla «¿Qué cambió en este PR?», se relanza la corrida`).
2. Todas las demás líneas del checklist en `commits.md` se conservan marcadas `[x]`.
3. El comando literal completo de verificación corre después de aplicar las Tareas 2 y 3 y termina con código `0`.

## Verificación final
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- El arquitecto empuja, abre/actualiza el PR a `develop` y registra `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/seguridad-graneros` (ese PR toca `ci.yml`: por la regla 4 corre todo y `CI listo` debe salir `pass`).
- Prueba del salto en un PR real borrador a `develop` que solo toque `vision/app/caras.py` (después de fusionar este PR en `develop` y tras llegar el release #407 a `main`): los checks de `Pint + Pest`, `Playwright E2E`, `Transcriptor` y `E2E del APK en emulador Android` quedan en `skipping`; `Vision (ruff, pytest)`, `Escenarios de terreno (app real contra API real)`, `Redis sobrevive al reinicio`, `Trivy (vulnerabilidades)`, `¿Qué cambió en este PR?`, `¿Este árbol ya pasó el CI?`, `¿Cambió lo que instala el teléfono?` y `CI listo` quedan en `pass`. Queda como PENDIENTE en el informe de cierre con `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> -R Graneros-Municipalidad/seguridad-graneros`.

## Portabilidad
Se portará a `hefesto-scaffold` como workflow reutilizable. Por eso `EXENTOS_DE_PEST`, `EXENTOS_DE_E2E` y `PARES_DE_SALTO` quedan cada uno en una sola línea al inicio de su script. Convertirlos en `inputs` de un `workflow_call` es de un plan posterior.

## Fuera de alcance
- No tocar `.github/workflows/ci.yml`, `tools/ci/cambios-por-ruta.sh`, `tools/ci/ci-listo.sh` ni `tests/Feature/JobsLivianosEnGitHubTest.php` (ya validados en `revision-2.md`), ni ningún otro archivo fuera de `tests/Unit/FiltrosPorRutaDelCiTest.php` y `.superpowers/minimax/seg-ci-filtros-r2/commits.md`.
- Sin Docker, sin `composer install` ni `npm ci`, sin la suite completa ni Playwright locales (solo los tests del comando de verificación). No se usa `~/bin/carga-segura` ni se sube `CARGA_MAX_*`.
- `verificacion.txt` solo se anexa.
- Seguridad: `cambios` y `ci-listo` ejecutan scripts del checkout del propio PR; la barrera contra un PR malicioso es la revisión humana del diff de `tools/ci/` y `ci.yml`.
- Si el job `cambios` falla por el runner, los pesados corren todos (fallo abierto) pero `CI listo` queda rojo por `cambios failure`; se relanza la corrida.
- `CI listo` resume solo `ci.yml`: una protección de rama debe exigir también `secretos.yml` (gitleaks) y resolver primero los PR solo-docs (`paths-ignore` en `ci.yml:19-34`).
- Costo aceptado: con `always()` y `cancel-in-progress`, una corrida cancelada igual levanta `ci-listo` unos segundos.
- Ya existía: `cambios-terreno` y `redis-reinicio` llaman a `git diff` sin `core.quotePath=false`; se corrige en otro plan.
- Riesgo aceptado: con `pest=false` no corren `composer audit` ni `npm audit`, y `pip-audit` no corre si no cambian `vision/` o `transcriptor/`; el push a `develop` y el release corren todo siempre.
- No tocar la lógica de `ya-probado`, `cambios-terreno`, `avd.yml`, `imagen.yml`, `.githooks`, la rama de release ni ninguna aserción existente.
- Sin push ni PR del constructor; el arquitecto hace el commit local con `git commit --only -- <rutas>`.
- El repo es `Graneros-Municipalidad/seguridad-graneros` (`muni-graneros/...` en tests viejos no se cambia).

PLAN_LISTO
