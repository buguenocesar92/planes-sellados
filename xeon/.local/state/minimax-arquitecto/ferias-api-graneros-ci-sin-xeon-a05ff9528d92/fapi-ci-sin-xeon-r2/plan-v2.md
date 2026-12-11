## Diagnóstico

El cambio funcional ya está presente en `HEAD` (`82594d3`), en los cinco archivos esperados:

- Antes, `.github/workflows/ci.yml:46,283,366,397` seleccionaba `self-hosted/xeon-ci` mediante `RUNNER_CI` o Dependabot.
- Antes, `.github/workflows/desplegar.yml:65`, `limpieza-ghcr.yml:52` y `secretos.yml:34` también podían seleccionar Xeon.
- Actualmente esos jobs usan `ubuntu-latest`: `.github/workflows/ci.yml:41,278,361,392`, `.github/workflows/desplegar.yml:59`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- El único runner propio permitido permanece intacto en `.github/workflows/desplegar.yml:203`: `[self-hosted, despliegue]`.
- El contrato automatizado ya existe en `tests/Unit/CiSinXeonTest.php:1-63`.
- La revisión repetida indica cobertura falsa del detector en `.superpowers/minimax/fapi-ci-sin-xeon-r2/verificacion.txt:55-61`: reportó `0 archivos analizados`, aunque había cinco archivos modificados.
- `vendor/` no está presente localmente; las pruebas Pest se ejecutan en CI después de `composer install` (`composer.json:35-49`, `phpunit.xml:8-15`).

La referencia correcta para verificar el diff de esta tarea es `48c1059921ddaa0c59b9791f702d6aab190df670`, padre de `HEAD`; la referencia `1d94bd...` del plan anterior incluye cambios ajenos.

## Patrones de diseño (Refactoring Guru)

**No**. Es una sustitución mecánica de configuración YAML y un test de contrato; no existe un modelo de dominio que justifique un patrón.

## Cambios al plan

No cambian los criterios de aceptación. Se corrigen únicamente:

- La referencia base de verificación: `48c1059921ddaa0c59b9791f702d6aab190df670`.
- La verificación repetida: se ejecutará el detector cinco veces, una por archivo modificado, y se rechazará cualquier resultado con `0 archivos analizados`.

## Tarea 1: eliminar la selección Xeon y blindar el contrato

Estado observado: los cambios funcionales ya están aplicados en `HEAD`; deben conservarse y verificarse, no revertirse.

### Archivos exactos

Modificar:

- `.github/workflows/ci.yml`
- `.github/workflows/desplegar.yml`
- `.github/workflows/limpieza-ghcr.yml`
- `.github/workflows/secretos.yml`

Crear:

- `tests/Unit/CiSinXeonTest.php`

No modificar `.github/copilot-instructions.md`.

### Qué cambiar

1. Antes de editar, comprobar que no exista una dependencia funcional del input `runner`:

```bash
git grep -n "inputs.runner" -- .github || true
```

Salida esperada: ninguna coincidencia. Si aparece una coincidencia fuera de `runs-on`, detener la tarea y escribir `bloqueo.md`; no eliminar el input a ciegas.

2. En cada job indicado, reemplazar la expresión completa de `runs-on` por exactamente:

```yaml
runs-on: ubuntu-latest
```

Aplicar a:

- `ci.yml`: `tests`, `reinicio`, `seguridad`, `e2e`.
- `desplegar.yml`: `construir`.
- `limpieza-ghcr.yml`: `limpiar`.
- `secretos.yml`: `secretos`.

3. Reemplazar los comentarios que describen la selección Xeon por exactamente:

```yaml
# Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).
```

Eliminar toda mención, incluso en comentarios, a las cadenas que coincidan con:

```regex
RUNNER_CI|xeon
```

con búsqueda insensible a mayúsculas.

4. Conservar completamente el job municipal `desplegar` de `.github/workflows/desplegar.yml`, incluido:

```yaml
runs-on: [self-hosted, despliegue]
```

No eliminar pasos ni cambiar sus condiciones, permisos o scripts.

5. No eliminar el paso del emulador de Firestore ni los pasos condicionados por `runner.environment`; esos pasos pertenecen al comportamiento de los runners hospedados y no son selección Xeon.

### Test TDD completo

Crear `tests/Unit/CiSinXeonTest.php` con este contenido exacto:

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * El CI corre siempre en runners hospedados por GitHub (decisión de César, 4-dic-2026). Ningún
 * workflow puede volver a elegir un runner propio de pruebas —ni por una variable de repositorio ni
 * por el actor (dependabot)—: un PR mandado a un runner apagado se queda en cola y termina
 * cancelado. Los únicos runners propios permitidos son los de despliegue del VPS municipal.
 */

function ciSinXeonWorkflows(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.{yml,yaml}', GLOB_BRACE) ?: [];
    sort($archivos);

    return $archivos;
}

it('ningún workflow menciona RUNNER_CI ni el Xeon', function () {
    $archivos = ciSinXeonWorkflows();
    expect($archivos)->not->toBeEmpty();

    $hallazgos = [];
    foreach ($archivos as $archivo) {
        foreach (preg_split('/\R/', (string) file_get_contents($archivo)) ?: [] as $n => $linea) {
            if (preg_match('/RUNNER_CI|xeon/i', $linea) === 1) {
                $hallazgos[] = basename($archivo).':'.($n + 1).': '.trim($linea);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});

it('todo job corre en ubuntu-latest salvo el despliegue en el runner municipal', function () {
    $propios = [];
    $otros = [];

    foreach (ciSinXeonWorkflows() as $archivo) {
        $workflow = Yaml::parseFile($archivo);
        foreach ($workflow['jobs'] ?? [] as $nombre => $job) {
            $clave = basename($archivo).':'.$nombre;
            if (! array_key_exists('runs-on', $job) && isset($job['uses'])) {
                continue;
            }
            $runsOn = $job['runs-on'] ?? null;
            if ($runsOn === 'ubuntu-latest') {
                continue;
            }
            if (is_array($runsOn) && in_array('self-hosted', $runsOn, true)) {
                $propios[] = $clave;

                continue;
            }
            $otros[] = $clave.' => '.json_encode($runsOn);
        }
    }

    sort($propios);
    expect($otros)->toBe([]);
    expect($propios)->toBe(['desplegar.yml:desplegar']);
});
```

### Verificación TDD inicial

Ejecutar una sola vez, antes de modificar archivos:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fapi-ci-sin-xeon-r2 1 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'
```

Salida esperada:

```text
SIN_XEON_FALLA
```

Código de salida esperado: `1`.

### Verificación funcional

```bash
set -e
python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
! git grep -niE "RUNNER_CI|xeon" -- .github
for f in .github/workflows/*.yml; do
    timeout 90 "$HOME/.local/bin/actionlint" \
        -shellcheck= \
        -pyflakes= \
        -ignore 'label "despliegue" is unknown' \
        "$f"
done
test -z "$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 -- . ':!.github' ':!tests/Unit/CiSinXeonTest.php')"
test "$(git show 48c1059921ddaa0c59b9791f702d6aab190df670:.github/workflows/desplegar.yml | awk '/^  desplegar:/{p=1} p')" = "$(awk '/^  desplegar:/{p=1} p' .github/workflows/desplegar.yml)"
echo VERIFICACION_CI_OK
```

Salida esperada:

```text
menciones=0
otros=
propios=desplegar.yml:desplegar
SIN_XEON_OK
VERIFICACION_CI_OK
```

`actionlint` debe terminar con código `0` para todos los workflows.

En CI, después de instalar dependencias:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/CiSinXeonTest.php
```

Salida esperada: `2 passed`, código de salida `0`.

### Verificación específica del ítem repetido

Procesar explícitamente los cinco archivos modificados. No usar únicamente el análisis global del repositorio:

```bash
set -euo pipefail

archivos=(
    .github/workflows/ci.yml
    .github/workflows/desplegar.yml
    .github/workflows/limpieza-ghcr.yml
    .github/workflows/secretos.yml
    tests/Unit/CiSinXeonTest.php
)

total=0

for archivo in "${archivos[@]}"; do
    salida="$(HOME=/home/cesar universal-pattern-detector --with-semgrep "$archivo")"
    printf '%s\n' "$salida"

    analizados="$(printf '%s\n' "$salida" |
        sed -nE 's/.*Alcance:.*· ([0-9]+) archivos analizados.*/\1/p' |
        tail -n 1)"

    test -n "$analizados"
    test "$analizados" -ge 1
    total=$((total + analizados))
done

test "$total" -eq 5
echo "UPD_OK: 5 archivos analizados"
```

Cada invocación debe informar al menos `1 archivos analizados`; la salida `0 archivos analizados` debe hacer fallar el comando. La salida final esperada es:

```text
UPD_OK: 5 archivos analizados
```

Verificación adicional:

```bash
red-team-fuzzer --base 48c1059921ddaa0c59b9791f702d6aab190df670 .
```

Debe informar:

```text
5 archivos analizados
0 ALTO, 0 MEDIO
```

### Criterios de aceptación verificables

- `git grep -niE "RUNNER_CI|xeon" -- .github` no devuelve resultados.
- Todos los jobs salvo `desplegar.yml:desplegar` usan exactamente `ubuntu-latest`.
- `desplegar.yml:desplegar` conserva exactamente `runs-on: [self-hosted, despliegue]` y su bloque completo no cambia.
- `tests/Unit/CiSinXeonTest.php` contiene exactamente las dos pruebas indicadas y ambas pasan.
- El diff relativo a `48c1059921ddaa0c59b9791f702d6aab190df670` contiene únicamente los cinco archivos indicados.
- `actionlint` termina correctamente para todos los workflows.
- El detector universal analiza cinco archivos explícitos y nunca acepta cobertura cero.
- No se modifican credenciales, archivos `.env`, llaves ni certificados.

## Tarea 2: cierre limpio del cambio ya realizado

### Archivos exactos

No crear ni modificar archivos adicionales.

### Verificación

```bash
git status --short
git diff --check
git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670
```

Salida esperada para el diff:

```text
.github/workflows/ci.yml
.github/workflows/desplegar.yml
.github/workflows/limpieza-ghcr.yml
.github/workflows/secretos.yml
tests/Unit/CiSinXeonTest.php
```

No hacer commit ni push desde este plan; quedan fuera de esta revisión.

### Criterios de aceptación verificables

- El árbol no contiene cambios ajenos.
- No hay archivos de bloqueo o verificación agregados al repositorio.
- El job municipal sigue idéntico.
- La tarea queda lista para revisión humana.

## Fuera de alcance

- `.github/copilot-instructions.md`.
- `.github/dependabot.yml`, salvo una futura mención explícita a Xeon.
- Cualquier archivo fuera de `.github/` y `tests/Unit/CiSinXeonTest.php`.
- Cambios en Docker, Composer, npm, Laravel, tests existentes o configuración de despliegue.
- El runner `[self-hosted, despliegue]` del VPS municipal.
- Variables de repositorio u organización, incluido `RUNNER_CI`.
- Reejecución de workflows o PRs de Dependabot cancelados.
- Commit, push, PR, merge o despliegue.
- Lectura, restauración o modificación de secretos, `.env`, llaves, certificados o archivos SOPS.

PLAN_LISTO
## Diagnóstico

El cambio funcional ya está presente en `HEAD` (`82594d3`), en los cinco archivos esperados:

- Antes, `.github/workflows/ci.yml:46,283,366,397` seleccionaba `self-hosted/xeon-ci` mediante `RUNNER_CI` o Dependabot.
- Antes, `.github/workflows/desplegar.yml:65`, `limpieza-ghcr.yml:52` y `secretos.yml:34` también podían seleccionar Xeon.
- Actualmente esos jobs usan `ubuntu-latest`: `.github/workflows/ci.yml:41,278,361,392`, `.github/workflows/desplegar.yml:59`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- El único runner propio permitido permanece intacto en `.github/workflows/desplegar.yml:203`: `[self-hosted, despliegue]`.
- El contrato automatizado ya existe en `tests/Unit/CiSinXeonTest.php:1-63`.
- La revisión repetida indica cobertura falsa del detector en `.superpowers/minimax/fapi-ci-sin-xeon-r2/verificacion.txt:55-61`: reportó `0 archivos analizados`, aunque había cinco archivos modificados.
- `vendor/` no está presente localmente; las pruebas Pest se ejecutan en CI después de `composer install` (`composer.json:35-49`, `phpunit.xml:8-15`).

La referencia correcta para verificar el diff de esta tarea es `48c1059921ddaa0c59b9791f702d6aab190df670`, padre de `HEAD`; la referencia `1d94bd...` del plan anterior incluye cambios ajenos.

## Patrones de diseño (Refactoring Guru)

**No**. Es una sustitución mecánica de configuración YAML y un test de contrato; no existe un modelo de dominio que justifique un patrón.

## Cambios al plan

No cambian los criterios de aceptación. Se corrigen únicamente:

- La referencia base de verificación: `48c1059921ddaa0c59b9791f702d6aab190df670`.
- La verificación repetida: se ejecutará el detector cinco veces, una por archivo modificado, y se rechazará cualquier resultado con `0 archivos analizados`.

## Tarea 1: eliminar la selección Xeon y blindar el contrato

Estado observado: los cambios funcionales ya están aplicados en `HEAD`; deben conservarse y verificarse, no revertirse.

### Archivos exactos

Modificar:

- `.github/workflows/ci.yml`
- `.github/workflows/desplegar.yml`
- `.github/workflows/limpieza-ghcr.yml`
- `.github/workflows/secretos.yml`

Crear:

- `tests/Unit/CiSinXeonTest.php`

No modificar `.github/copilot-instructions.md`.

### Qué cambiar

1. Antes de editar, comprobar que no exista una dependencia funcional del input `runner`:

```bash
git grep -n "inputs.runner" -- .github || true
```

Salida esperada: ninguna coincidencia. Si aparece una coincidencia fuera de `runs-on`, detener la tarea y escribir `bloqueo.md`; no eliminar el input a ciegas.

2. En cada job indicado, reemplazar la expresión completa de `runs-on` por exactamente:

```yaml
runs-on: ubuntu-latest
```

Aplicar a:

- `ci.yml`: `tests`, `reinicio`, `seguridad`, `e2e`.
- `desplegar.yml`: `construir`.
- `limpieza-ghcr.yml`: `limpiar`.
- `secretos.yml`: `secretos`.

3. Reemplazar los comentarios que describen la selección Xeon por exactamente:

```yaml
# Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).
```

Eliminar toda mención, incluso en comentarios, a las cadenas que coincidan con:

```regex
RUNNER_CI|xeon
```

con búsqueda insensible a mayúsculas.

4. Conservar completamente el job municipal `desplegar` de `.github/workflows/desplegar.yml`, incluido:

```yaml
runs-on: [self-hosted, despliegue]
```

No eliminar pasos ni cambiar sus condiciones, permisos o scripts.

5. No eliminar el paso del emulador de Firestore ni los pasos condicionados por `runner.environment`; esos pasos pertenecen al comportamiento de los runners hospedados y no son selección Xeon.

### Test TDD completo

Crear `tests/Unit/CiSinXeonTest.php` con este contenido exacto:

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * El CI corre siempre en runners hospedados por GitHub (decisión de César, 4-dic-2026). Ningún
 * workflow puede volver a elegir un runner propio de pruebas —ni por una variable de repositorio ni
 * por el actor (dependabot)—: un PR mandado a un runner apagado se queda en cola y termina
 * cancelado. Los únicos runners propios permitidos son los de despliegue del VPS municipal.
 */

function ciSinXeonWorkflows(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.{yml,yaml}', GLOB_BRACE) ?: [];
    sort($archivos);

    return $archivos;
}

it('ningún workflow menciona RUNNER_CI ni el Xeon', function () {
    $archivos = ciSinXeonWorkflows();
    expect($archivos)->not->toBeEmpty();

    $hallazgos = [];
    foreach ($archivos as $archivo) {
        foreach (preg_split('/\R/', (string) file_get_contents($archivo)) ?: [] as $n => $linea) {
            if (preg_match('/RUNNER_CI|xeon/i', $linea) === 1) {
                $hallazgos[] = basename($archivo).':'.($n + 1).': '.trim($linea);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});

it('todo job corre en ubuntu-latest salvo el despliegue en el runner municipal', function () {
    $propios = [];
    $otros = [];

    foreach (ciSinXeonWorkflows() as $archivo) {
        $workflow = Yaml::parseFile($archivo);
        foreach ($workflow['jobs'] ?? [] as $nombre => $job) {
            $clave = basename($archivo).':'.$nombre;
            if (! array_key_exists('runs-on', $job) && isset($job['uses'])) {
                continue;
            }
            $runsOn = $job['runs-on'] ?? null;
            if ($runsOn === 'ubuntu-latest') {
                continue;
            }
            if (is_array($runsOn) && in_array('self-hosted', $runsOn, true)) {
                $propios[] = $clave;

                continue;
            }
            $otros[] = $clave.' => '.json_encode($runsOn);
        }
    }

    sort($propios);
    expect($otros)->toBe([]);
    expect($propios)->toBe(['desplegar.yml:desplegar']);
});
```

### Verificación TDD inicial

Ejecutar una sola vez, antes de modificar archivos:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fapi-ci-sin-xeon-r2 1 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'
```

Salida esperada:

```text
SIN_XEON_FALLA
```

Código de salida esperado: `1`.

### Verificación funcional

```bash
set -e
python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
! git grep -niE "RUNNER_CI|xeon" -- .github
for f in .github/workflows/*.yml; do
    timeout 90 "$HOME/.local/bin/actionlint" \
        -shellcheck= \
        -pyflakes= \
        -ignore 'label "despliegue" is unknown' \
        "$f"
done
test -z "$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 -- . ':!.github' ':!tests/Unit/CiSinXeonTest.php')"
test "$(git show 48c1059921ddaa0c59b9791f702d6aab190df670:.github/workflows/desplegar.yml | awk '/^  desplegar:/{p=1} p')" = "$(awk '/^  desplegar:/{p=1} p' .github/workflows/desplegar.yml)"
echo VERIFICACION_CI_OK
```

Salida esperada:

```text
menciones=0
otros=
propios=desplegar.yml:desplegar
SIN_XEON_OK
VERIFICACION_CI_OK
```

`actionlint` debe terminar con código `0` para todos los workflows.

En CI, después de instalar dependencias:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/CiSinXeonTest.php
```

Salida esperada: `2 passed`, código de salida `0`.

### Verificación específica del ítem repetido

Procesar explícitamente los cinco archivos modificados. No usar únicamente el análisis global del repositorio:

```bash
set -euo pipefail

archivos=(
    .github/workflows/ci.yml
    .github/workflows/desplegar.yml
    .github/workflows/limpieza-ghcr.yml
    .github/workflows/secretos.yml
    tests/Unit/CiSinXeonTest.php
)

total=0

for archivo in "${archivos[@]}"; do
    salida="$(HOME=/home/cesar universal-pattern-detector --with-semgrep "$archivo")"
    printf '%s\n' "$salida"

    analizados="$(printf '%s\n' "$salida" |
        sed -nE 's/.*Alcance:.*· ([0-9]+) archivos analizados.*/\1/p' |
        tail -n 1)"

    test -n "$analizados"
    test "$analizados" -ge 1
    total=$((total + analizados))
done

test "$total" -eq 5
echo "UPD_OK: 5 archivos analizados"
```

Cada invocación debe informar al menos `1 archivos analizados`; la salida `0 archivos analizados` debe hacer fallar el comando. La salida final esperada es:

```text
UPD_OK: 5 archivos analizados
```

Verificación adicional:

```bash
red-team-fuzzer --base 48c1059921ddaa0c59b9791f702d6aab190df670 .
```

Debe informar:

```text
5 archivos analizados
0 ALTO, 0 MEDIO
```

### Criterios de aceptación verificables

- `git grep -niE "RUNNER_CI|xeon" -- .github` no devuelve resultados.
- Todos los jobs salvo `desplegar.yml:desplegar` usan exactamente `ubuntu-latest`.
- `desplegar.yml:desplegar` conserva exactamente `runs-on: [self-hosted, despliegue]` y su bloque completo no cambia.
- `tests/Unit/CiSinXeonTest.php` contiene exactamente las dos pruebas indicadas y ambas pasan.
- El diff relativo a `48c1059921ddaa0c59b9791f702d6aab190df670` contiene únicamente los cinco archivos indicados.
- `actionlint` termina correctamente para todos los workflows.
- El detector universal analiza cinco archivos explícitos y nunca acepta cobertura cero.
- No se modifican credenciales, archivos `.env`, llaves ni certificados.

## Tarea 2: cierre limpio del cambio ya realizado

### Archivos exactos

No crear ni modificar archivos adicionales.

### Verificación

```bash
git status --short
git diff --check
git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670
```

Salida esperada para el diff:

```text
.github/workflows/ci.yml
.github/workflows/desplegar.yml
.github/workflows/limpieza-ghcr.yml
.github/workflows/secretos.yml
tests/Unit/CiSinXeonTest.php
```

No hacer commit ni push desde este plan; quedan fuera de esta revisión.

### Criterios de aceptación verificables

- El árbol no contiene cambios ajenos.
- No hay archivos de bloqueo o verificación agregados al repositorio.
- El job municipal sigue idéntico.
- La tarea queda lista para revisión humana.

## Fuera de alcance

- `.github/copilot-instructions.md`.
- `.github/dependabot.yml`, salvo una futura mención explícita a Xeon.
- Cualquier archivo fuera de `.github/` y `tests/Unit/CiSinXeonTest.php`.
- Cambios en Docker, Composer, npm, Laravel, tests existentes o configuración de despliegue.
- El runner `[self-hosted, despliegue]` del VPS municipal.
- Variables de repositorio u organización, incluido `RUNNER_CI`.
- Reejecución de workflows o PRs de Dependabot cancelados.
- Commit, push, PR, merge o despliegue.
- Lectura, restauración o modificación de secretos, `.env`, llaves, certificados o archivos SOPS.

PLAN_LISTO
