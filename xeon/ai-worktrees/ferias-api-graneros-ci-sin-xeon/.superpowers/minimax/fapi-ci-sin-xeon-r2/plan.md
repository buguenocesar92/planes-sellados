## Diagnóstico

La funcionalidad ya está aplicada en `HEAD` (`82594d3`) sobre la base `48c1059921ddaa0c59b9791f702d6aab190df670`.

- La base seleccionaba Xeon mediante `RUNNER_CI` o Dependabot en `.github/workflows/ci.yml:46,283,366,397`, `.github/workflows/desplegar.yml:65`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- Actualmente esos jobs usan `runs-on: ubuntu-latest` en `.github/workflows/ci.yml:41,278,361,392`, `.github/workflows/desplegar.yml:59`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- El único runner propio permitido permanece en `.github/workflows/desplegar.yml:203`: `[self-hosted, despliegue]`.
- El contrato Pest ya existe en `tests/Unit/CiSinXeonTest.php:1-63` y cubre menciones prohibidas y todos los `runs-on`.
- `composer.json:46-48` confirma Pest/PHPUnit; `phpunit.xml:7-14` incluye `tests/Unit`.
- La revisión repetida detectó una verificación inválida: `universal-pattern-detector` reporta `0 archivos analizados` para YAML porque solo admite `.php`, `.ts`, `.js`, `.jsx`, `.tsx`, `.py`, `.go` y `.rs`, y además excluye `tests/`.
- La verificación funcional actual sí produce `menciones=0`, `propios=desplegar.yml:desplegar` y `SIN_XEON_OK`.
- El diff correcto contra la base contiene exactamente cinco archivos: los cuatro workflows y `tests/Unit/CiSinXeonTest.php`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una sustitución declarativa de configuración CI y un test de contrato; no hay lógica de dominio ni una familia de objetos que justifique un patrón.

## Cambios al plan

Se conserva el alcance y los criterios funcionales.

Se modifica únicamente el criterio imposible de la verificación repetida: `universal-pattern-detector` no puede analizar cuatro archivos `.yml` ni el archivo bajo `tests/`. La cobertura verificable será:

- `red-team-fuzzer --base ... .`: cinco archivos modificados.
- `actionlint`: los cuatro workflows YAML.
- `universal-pattern-detector --todo --json`: el archivo PHP.
- El total debe ser cinco archivos procesados por los analizadores adecuados; no se acepta ocultar ni ignorar un resultado `0`.

También se añaden explícitamente la prueba Pest y las comprobaciones separadas de `git status`, `git diff --check` y alcance del diff.

## Tarea 1: eliminar la selección Xeon y blindar el contrato

### Archivos exactos

Modificar, solo si aún no contienen el estado actual:

- `.github/workflows/ci.yml`
- `.github/workflows/desplegar.yml`
- `.github/workflows/limpieza-ghcr.yml`
- `.github/workflows/secretos.yml`

Crear, solo si no existe:

- `tests/Unit/CiSinXeonTest.php`

No tocar:

- `.github/workflows/desplegar.yml:183-220`, salvo el job `construir` indicado.
- `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`.
- `composer.json`, `composer.lock` o dependencias.

### Qué cambiar

1. Comprobar primero que no exista una dependencia adicional de `inputs.runner`:

```bash
git grep -n "inputs.runner" -- .github || true
```

Salida esperada: ninguna coincidencia. Si aparece una coincidencia fuera de `runs-on`, detenerse y reportar el bloqueo.

2. Usar exactamente esta configuración:

```yaml
runs-on: ubuntu-latest
```

Aplicarla a:

- `ci.yml`: jobs `tests`, `reinicio`, `seguridad` y `e2e`.
- `desplegar.yml`: job `construir`.
- `limpieza-ghcr.yml`: job `limpiar`.
- `secretos.yml`: job `secretos`.

3. Eliminar de `.github` todas las menciones que coincidan, sin distinguir mayúsculas:

```regex
RUNNER_CI|xeon
```

Conservar las menciones legítimas a `self-hosted` del job municipal.

4. Mantener exactamente este runner:

```yaml
runs-on: [self-hosted, despliegue]
```

5. No modificar pasos del emulador de Firestore ni pasos condicionados por `runner.environment`.

6. El test debe quedar exactamente así:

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

Ejecutar contra un checkout aislado de la base `48c1059921ddaa0c59b9791f702d6aab190df670`, antes de aplicar el cambio:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  fapi-ci-sin-xeon-r2 1 --rojo \
  'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'
```

Salida esperada:

```text
SIN_XEON_FALLA
```

Código esperado: `1`.

### Verificación funcional

```bash
set -euo pipefail

python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
! git grep -niE 'RUNNER_CI|xeon' -- .github

for f in .github/workflows/*.yml; do
    actionlint \
      -shellcheck= \
      -pyflakes= \
      -ignore 'label "despliegue" is unknown' \
      "$f"
done

test -z "$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 -- \
  . ':!.github' ':!tests/Unit/CiSinXeonTest.php')"

test "$(git show 48c1059921ddaa0c59b9791f702d6aab190df670:.github/workflows/desplegar.yml | awk '/^  desplegar:/{p=1} p')" \
  = "$(awk '/^  desplegar:/{p=1} p' .github/workflows/desplegar.yml)"

echo VERIFICACION_CI_OK
```

Salida esperada:

```text
menciones=0
otros=
propios=desplegar.yml:desplegar (permitidos: desplegar.yml:desplegar)
SIN_XEON_OK
VERIFICACION_CI_OK
```

### Verificación del test

Después de instalar dependencias:

```bash
composer install --no-interaction --prefer-dist
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/CiSinXeonTest.php
```

Salida esperada: contiene `2 passed`; código `0`.

### Verificación corregida del ítem repetido

Procesar individualmente los cinco archivos y usar el analizador compatible con cada extensión:

```bash
set -euo pipefail

base=48c1059921ddaa0c59b9791f702d6aab190df670
files=(
  .github/workflows/ci.yml
  .github/workflows/desplegar.yml
  .github/workflows/limpieza-ghcr.yml
  .github/workflows/secretos.yml
  tests/Unit/CiSinXeonTest.php
)

expected="$(printf '%s\n' "${files[@]}" | sort)"
actual="$(git diff --name-only "$base" HEAD | sort)"
test "$actual" = "$expected"

for file in "${files[@]}"; do
    test -f "$file"

    case "$file" in
        .github/workflows/*.yml)
            actionlint \
              -shellcheck= \
              -pyflakes= \
              -ignore 'label "despliegue" is unknown' \
              "$file"
            ;;
        tests/Unit/CiSinXeonTest.php)
            json="$(universal-pattern-detector --todo --json "$file")"
            grep -Eq '"archivos_analizados"[[:space:]]*:[[:space:]]*1' <<<"$json"
            ;;
        *)
            echo "archivo no contemplado: $file" >&2
            exit 1
            ;;
    esac
done

red="$(red-team-fuzzer --base "$base" .)"
grep -F '5 archivos analizados' <<<"$red"
grep -F '0 ALTO, 0 MEDIO' <<<"$red"

echo 'COBERTURA_OK: 5 archivos; red-team=5, actionlint=4, universal-pattern-detector=1'
```

Salida final esperada:

```text
COBERTURA_OK: 5 archivos; red-team=5, actionlint=4, universal-pattern-detector=1
```

No usar `universal-pattern-detector` sobre los `.yml` esperando que informe un archivo analizado: esa salida `0` es el comportamiento documentado de la herramienta, no evidencia de una omisión del cambio.

### Verificación de cierre

Ejecutar cada comprobación por separado:

```bash
git status --short
```

En el estado ya aplicado, salida vacía. Si aún no se ha creado el commit, deben aparecer únicamente los cinco archivos esperados.

```bash
git diff --check
```

Salida esperada: vacía, código `0`.

```bash
expected="$(printf '%s\n' \
  .github/workflows/ci.yml \
  .github/workflows/desplegar.yml \
  .github/workflows/limpieza-ghcr.yml \
  .github/workflows/secretos.yml \
  tests/Unit/CiSinXeonTest.php | sort)"
actual="$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 HEAD | sort)"
test "$actual" = "$expected"
echo 'ALCANCE_OK: exactamente 5 archivos'
```

Salida esperada:

```text
ALCANCE_OK: exactamente 5 archivos
```

### Criterios de aceptación

- Ningún archivo de `.github` contiene `RUNNER_CI` ni `xeon`.
- Todos los jobs salvo `desplegar.yml:desplegar` usan exactamente `ubuntu-latest`.
- El job municipal conserva exactamente `[self-hosted, despliegue]`.
- `tests/Unit/CiSinXeonTest.php` ejecuta dos pruebas y termina con `2 passed`.
- Los cuatro workflows pasan `actionlint`.
- `comprobar-sin-xeon.py` termina con `SIN_XEON_OK`.
- `red-team-fuzzer` informa cinco archivos analizados y cero hallazgos altos o medios.
- El diff contra `48c1059921ddaa0c59b9791f702d6aab190df670` contiene exactamente los cinco archivos indicados.
- No se añade ningún test de despliegue ni se modifica el job municipal.

## Fuera de alcance

- No modificar `desplegar.yml:183-220`, incluido `environment`, permisos, condiciones y scripts.
- No modificar `.github/copilot-instructions.md`.
- No cambiar dependencias, `composer.lock`, Docker, Coolify, ramas de despliegue ni configuración de producción.
- No modificar `/usr/local/bin/universal-pattern-detector`; su soporte YAML requiere otra tarea independiente.
- No leer, mostrar ni alterar `.env`, llaves, certificados, tokens, `auth.json` ni archivos SOPS.
- No crear archivos de evidencia dentro del repositorio.
- No hacer commit, push, merge ni abrir PR sin autorización explícita.

PLAN_LISTO
## Diagnóstico

La funcionalidad ya está aplicada en `HEAD` (`82594d3`) sobre la base `48c1059921ddaa0c59b9791f702d6aab190df670`.

- La base seleccionaba Xeon mediante `RUNNER_CI` o Dependabot en `.github/workflows/ci.yml:46,283,366,397`, `.github/workflows/desplegar.yml:65`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- Actualmente esos jobs usan `runs-on: ubuntu-latest` en `.github/workflows/ci.yml:41,278,361,392`, `.github/workflows/desplegar.yml:59`, `.github/workflows/limpieza-ghcr.yml:52` y `.github/workflows/secretos.yml:34`.
- El único runner propio permitido permanece en `.github/workflows/desplegar.yml:203`: `[self-hosted, despliegue]`.
- El contrato Pest ya existe en `tests/Unit/CiSinXeonTest.php:1-63` y cubre menciones prohibidas y todos los `runs-on`.
- `composer.json:46-48` confirma Pest/PHPUnit; `phpunit.xml:7-14` incluye `tests/Unit`.
- La revisión repetida detectó una verificación inválida: `universal-pattern-detector` reporta `0 archivos analizados` para YAML porque solo admite `.php`, `.ts`, `.js`, `.jsx`, `.tsx`, `.py`, `.go` y `.rs`, y además excluye `tests/`.
- La verificación funcional actual sí produce `menciones=0`, `propios=desplegar.yml:desplegar` y `SIN_XEON_OK`.
- El diff correcto contra la base contiene exactamente cinco archivos: los cuatro workflows y `tests/Unit/CiSinXeonTest.php`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una sustitución declarativa de configuración CI y un test de contrato; no hay lógica de dominio ni una familia de objetos que justifique un patrón.

## Cambios al plan

Se conserva el alcance y los criterios funcionales.

Se modifica únicamente el criterio imposible de la verificación repetida: `universal-pattern-detector` no puede analizar cuatro archivos `.yml` ni el archivo bajo `tests/`. La cobertura verificable será:

- `red-team-fuzzer --base ... .`: cinco archivos modificados.
- `actionlint`: los cuatro workflows YAML.
- `universal-pattern-detector --todo --json`: el archivo PHP.
- El total debe ser cinco archivos procesados por los analizadores adecuados; no se acepta ocultar ni ignorar un resultado `0`.

También se añaden explícitamente la prueba Pest y las comprobaciones separadas de `git status`, `git diff --check` y alcance del diff.

## Tarea 1: eliminar la selección Xeon y blindar el contrato

### Archivos exactos

Modificar, solo si aún no contienen el estado actual:

- `.github/workflows/ci.yml`
- `.github/workflows/desplegar.yml`
- `.github/workflows/limpieza-ghcr.yml`
- `.github/workflows/secretos.yml`

Crear, solo si no existe:

- `tests/Unit/CiSinXeonTest.php`

No tocar:

- `.github/workflows/desplegar.yml:183-220`, salvo el job `construir` indicado.
- `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`.
- `composer.json`, `composer.lock` o dependencias.

### Qué cambiar

1. Comprobar primero que no exista una dependencia adicional de `inputs.runner`:

```bash
git grep -n "inputs.runner" -- .github || true
```

Salida esperada: ninguna coincidencia. Si aparece una coincidencia fuera de `runs-on`, detenerse y reportar el bloqueo.

2. Usar exactamente esta configuración:

```yaml
runs-on: ubuntu-latest
```

Aplicarla a:

- `ci.yml`: jobs `tests`, `reinicio`, `seguridad` y `e2e`.
- `desplegar.yml`: job `construir`.
- `limpieza-ghcr.yml`: job `limpiar`.
- `secretos.yml`: job `secretos`.

3. Eliminar de `.github` todas las menciones que coincidan, sin distinguir mayúsculas:

```regex
RUNNER_CI|xeon
```

Conservar las menciones legítimas a `self-hosted` del job municipal.

4. Mantener exactamente este runner:

```yaml
runs-on: [self-hosted, despliegue]
```

5. No modificar pasos del emulador de Firestore ni pasos condicionados por `runner.environment`.

6. El test debe quedar exactamente así:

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

Ejecutar contra un checkout aislado de la base `48c1059921ddaa0c59b9791f702d6aab190df670`, antes de aplicar el cambio:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh \
  fapi-ci-sin-xeon-r2 1 --rojo \
  'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'
```

Salida esperada:

```text
SIN_XEON_FALLA
```

Código esperado: `1`.

### Verificación funcional

```bash
set -euo pipefail

python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
! git grep -niE 'RUNNER_CI|xeon' -- .github

for f in .github/workflows/*.yml; do
    actionlint \
      -shellcheck= \
      -pyflakes= \
      -ignore 'label "despliegue" is unknown' \
      "$f"
done

test -z "$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 -- \
  . ':!.github' ':!tests/Unit/CiSinXeonTest.php')"

test "$(git show 48c1059921ddaa0c59b9791f702d6aab190df670:.github/workflows/desplegar.yml | awk '/^  desplegar:/{p=1} p')" \
  = "$(awk '/^  desplegar:/{p=1} p' .github/workflows/desplegar.yml)"

echo VERIFICACION_CI_OK
```

Salida esperada:

```text
menciones=0
otros=
propios=desplegar.yml:desplegar (permitidos: desplegar.yml:desplegar)
SIN_XEON_OK
VERIFICACION_CI_OK
```

### Verificación del test

Después de instalar dependencias:

```bash
composer install --no-interaction --prefer-dist
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/CiSinXeonTest.php
```

Salida esperada: contiene `2 passed`; código `0`.

### Verificación corregida del ítem repetido

Procesar individualmente los cinco archivos y usar el analizador compatible con cada extensión:

```bash
set -euo pipefail

base=48c1059921ddaa0c59b9791f702d6aab190df670
files=(
  .github/workflows/ci.yml
  .github/workflows/desplegar.yml
  .github/workflows/limpieza-ghcr.yml
  .github/workflows/secretos.yml
  tests/Unit/CiSinXeonTest.php
)

expected="$(printf '%s\n' "${files[@]}" | sort)"
actual="$(git diff --name-only "$base" HEAD | sort)"
test "$actual" = "$expected"

for file in "${files[@]}"; do
    test -f "$file"

    case "$file" in
        .github/workflows/*.yml)
            actionlint \
              -shellcheck= \
              -pyflakes= \
              -ignore 'label "despliegue" is unknown' \
              "$file"
            ;;
        tests/Unit/CiSinXeonTest.php)
            json="$(universal-pattern-detector --todo --json "$file")"
            grep -Eq '"archivos_analizados"[[:space:]]*:[[:space:]]*1' <<<"$json"
            ;;
        *)
            echo "archivo no contemplado: $file" >&2
            exit 1
            ;;
    esac
done

red="$(red-team-fuzzer --base "$base" .)"
grep -F '5 archivos analizados' <<<"$red"
grep -F '0 ALTO, 0 MEDIO' <<<"$red"

echo 'COBERTURA_OK: 5 archivos; red-team=5, actionlint=4, universal-pattern-detector=1'
```

Salida final esperada:

```text
COBERTURA_OK: 5 archivos; red-team=5, actionlint=4, universal-pattern-detector=1
```

No usar `universal-pattern-detector` sobre los `.yml` esperando que informe un archivo analizado: esa salida `0` es el comportamiento documentado de la herramienta, no evidencia de una omisión del cambio.

### Verificación de cierre

Ejecutar cada comprobación por separado:

```bash
git status --short
```

En el estado ya aplicado, salida vacía. Si aún no se ha creado el commit, deben aparecer únicamente los cinco archivos esperados.

```bash
git diff --check
```

Salida esperada: vacía, código `0`.

```bash
expected="$(printf '%s\n' \
  .github/workflows/ci.yml \
  .github/workflows/desplegar.yml \
  .github/workflows/limpieza-ghcr.yml \
  .github/workflows/secretos.yml \
  tests/Unit/CiSinXeonTest.php | sort)"
actual="$(git diff --name-only 48c1059921ddaa0c59b9791f702d6aab190df670 HEAD | sort)"
test "$actual" = "$expected"
echo 'ALCANCE_OK: exactamente 5 archivos'
```

Salida esperada:

```text
ALCANCE_OK: exactamente 5 archivos
```

### Criterios de aceptación

- Ningún archivo de `.github` contiene `RUNNER_CI` ni `xeon`.
- Todos los jobs salvo `desplegar.yml:desplegar` usan exactamente `ubuntu-latest`.
- El job municipal conserva exactamente `[self-hosted, despliegue]`.
- `tests/Unit/CiSinXeonTest.php` ejecuta dos pruebas y termina con `2 passed`.
- Los cuatro workflows pasan `actionlint`.
- `comprobar-sin-xeon.py` termina con `SIN_XEON_OK`.
- `red-team-fuzzer` informa cinco archivos analizados y cero hallazgos altos o medios.
- El diff contra `48c1059921ddaa0c59b9791f702d6aab190df670` contiene exactamente los cinco archivos indicados.
- No se añade ningún test de despliegue ni se modifica el job municipal.

## Fuera de alcance

- No modificar `desplegar.yml:183-220`, incluido `environment`, permisos, condiciones y scripts.
- No modificar `.github/copilot-instructions.md`.
- No cambiar dependencias, `composer.lock`, Docker, Coolify, ramas de despliegue ni configuración de producción.
- No modificar `/usr/local/bin/universal-pattern-detector`; su soporte YAML requiere otra tarea independiente.
- No leer, mostrar ni alterar `.env`, llaves, certificados, tokens, `auth.json` ni archivos SOPS.
- No crear archivos de evidencia dentro del repositorio.
- No hacer commit, push, merge ni abrir PR sin autorización explícita.

PLAN_LISTO
