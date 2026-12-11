## Cambios al plan

- El `HEAD` real es `25762576`, con dos commits sobre `origin/develop`; se conserva lo ya implementado en `53a95ad9` y `25762576`.
- No se repite la implementación funcional del step-up. Solo se corrige el alias de `Response` y la ubicación de su regresión.
- La prueba textual se mueve de `CargaRealRecursoTest.php` a `FilamentResourceEmitterTest.php`; por eso la suite funcional pasa de 28 a 27 casos sin perder cobertura.
- Las verificaciones usarán JUnit temporal y normalización explícita. No se crea ni se lee `.env`.
- `module verify` se ejecutará con `SCAFFOLD_MODULOS_DIR` apuntando al módulo temporal; ejecutarlo desde la raíz falla por `ir_ausente` y `manifiesto_ausente`.

## Diagnóstico

- `generador/Importador/Emisor/FilamentResourceEmitter.php:41-45` obtiene el callback desde `Gate::abilities()['step-up-mfa']` y exige autenticación cuando se requiere MFA.
- `generador/Importador/Emisor/FilamentResourceEmitter.php:68-79` acepta `true` o una instancia detectada con `is_a(...)` cuyo `allowed() === true`. La revisión exige el contrato literal `instanceof \Illuminate\Auth\Access\Response`.
- `generador/Importador/Emisor/FilamentResourceEmitter.php:181-194` no importa `Response`, lo cual evita colisiones de nombres. No debe añadirse a `$usos`.
- `generador/Importador/Emisor/ReglasUi.php:207-214` convierte cada clase de `$usos` en un `use`; por eso un import agregado al emisor aparecería en el código generado.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:139-150` ya prueba completamente el éxito: motivo `null`, estado `alta` y `guardado === true`, sin base de datos.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:152-252` ya contiene la matriz funcional de valores permitidos y rechazados.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:254-266` contiene la regresión en el archivo equivocado y solo verifica la presencia del FQCN; debe retirarse.
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php:118-127` ya protege el uso de `Gate::abilities()` y prohíbe `Gate::allows('step-up-mfa')`.
- `tests/Generador/fixtures/emisores-ui/veterinaria/.../PacienteResource.php.golden:119-140` y `tests/Generador/fixtures/modulos/veterinaria/.../PacienteResource.php:119-140` contienen actualmente `is_a(...)`.
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json:32` contiene el hash de los bytes actuales del recurso generado.
- `vendor/laravel/framework/src/Illuminate/Auth/Access/Response.php:45-49` acepta valores no booleanos en el constructor; por eso `allowed() === true` debe mantenerse estricto.

## Patrones de diseño (Refactoring Guru)

**No.** Es una corrección local del contrato de código generado; introducir Strategy, Adapter o Value Object añadiría abstracción sin resolver ningún límite arquitectónico.

## Tarea 0: comprobar la base ya implementada

**Estado:** verificación, sin cambios.

**Archivos:** ninguno.

Ejecutar desde la raíz:

```bash
git grep -qF '"health", "credential"]' HEAD -- schemas/ir/modulo-ir-v1.schema.json &&
git grep -qF 'public static function esCredencial' HEAD -- generador/Importador/Emisor/ReglasUi.php &&
git grep -qF 'final class PivoteDeTenant' HEAD -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php &&
git grep -qF 'hefesto_tenant_actual' HEAD -- generador/Importador/Emisor/MigracionPortableEmitter.php &&
echo "dependencias presentes"

test "$(git rev-list --count "$(git merge-base HEAD origin/develop)"..HEAD)" = 2
```

Salida esperada:

```text
dependencias presentes
```

El segundo comando no imprime nada y devuelve código `0`.

Si alguna comprobación falla, detenerse y reportar la salida. No crear `bloqueo.md`, `.env` ni ningún archivo auxiliar.

Criterios:

- No se modifica ningún archivo.
- El branch conserva los dos commits previos.
- Las dependencias requeridas están presentes.

## Tarea 1: conservar la prueba funcional ya completada

**Estado:** ya cumplida en `53a95ad9`; no editar ni duplicar.

**Archivo:** `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`.

Debe permanecer exactamente este test:

```php
it('con el step-up completado la transición pasa la verificación reforzada, cambia el estado y llama a guardar (sin base de datos)', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn (): bool => true);

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect($motivo)->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('alta')
        ->and($registro->guardado)->toBeTrue();
});
```

Verificación exacta:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="con el step-up completado" \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

Criterios:

- El motivo es exactamente `null`.
- El estado termina en `alta`.
- `guardado` termina en `true`.
- No se cambia la semántica ni el nombre del test.

## Tarea 2: emitir `Response` con `instanceof` FQCN y mover la regresión

### Archivos exactos

Modificar:

- `generador/Importador/Emisor/FilamentResourceEmitter.php`
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
- `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
- `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

### TDD: agregar la regresión antes del emisor

En `FilamentResourceEmitterTest.php`, después del test de las líneas `118-127`, agregar exactamente:

```php
it('emite Response con FQCN y no importa el nombre corto en el recurso generado', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))[UI_RECURSO_PACIENTE];

    expect($recurso)
        ->toContain('instanceof \\Illuminate\\Auth\\Access\\Response')
        ->and($recurso)->not->toContain('use Illuminate\\Auth\\Access\\Response;')
        ->and($recurso)->not->toContain('is_a($resultado');
});
```

Antes de modificar el emisor, ejecutar:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
set +e
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
set -e
test "$rc" -eq 1
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); $p=count($c)-count($b); if (count($b) !== 1 || $p !== 0) exit(1); echo "1 failed, 0 passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 failed, 0 passed
```

El rojo debe deberse a que el recurso actual no contiene `instanceof \Illuminate\Auth\Access\Response`, no a un error de sintaxis, suite vacía o fallo de carga.

### Cambiar el emisor

En `generador/Importador/Emisor/FilamentResourceEmitter.php:76-79`, sustituir exactamente:

```php
return $resultado === true
    || (is_object($resultado)
        && is_a($resultado, 'Illuminate\Auth\Access\Response')
        && $resultado->allowed() === true);
```

por:

```php
return $resultado === true
    || ($resultado instanceof \Illuminate\Auth\Access\Response
        && $resultado->allowed() === true);
```

Actualizar el PHPDoc de `BLOQUE_MAQUINA` para que no diga `is_a()` ni describa un import. Debe indicar que la comprobación usa `instanceof \Illuminate\Auth\Access\Response`.

En la rama `if ($campoMaquina !== null)`, conservar exactamente:

```php
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Support\\Facades\\Gate');
```

No añadir `Illuminate\\Auth\\Access\\Response` a `$usos`.

Conservar sin cambios:

```php
$verificacion = Gate::abilities()['step-up-mfa'] ?? null;
```

y no introducir:

```php
Gate::allows('step-up-mfa')
```

### Retirar la regresión del archivo incorrecto

En `CargaRealRecursoTest.php`:

1. Eliminar el bloque completo de las líneas actuales `254-266`, desde:

```php
it('el recurso emitido no importa la Response del gate sin calificar
```

hasta el cierre `});`.

2. Eliminar también el `use` directo de `FilamentResourceEmitter` si queda sin referencias. Mantener `use Illuminate\Auth\Access\Response`, porque la matriz funcional lo utiliza.

3. No modificar los tests funcionales de las líneas `139-252`.

### Formatear y regenerar

Después de modificar el emisor y los tests, pero antes de regenerar fixtures, ejecutar:

```bash
vendor/bin/pint --dirty --format agent
```

No ejecutar Pint sobre los fixtures después de regenerarlos: el FQCN literal del código generado es parte del contrato byte a byte y el fixer podría convertirlo nuevamente en un import corto.

Regenerar solo mediante el comando real:

```bash
(
    T="$(mktemp -d)"
    trap 'rm -rf -- "$T"' EXIT

    SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
        --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
        --reemplazar --json >/dev/null

    R="app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php"

    cp "$T/veterinaria/$R" \
        "tests/Generador/fixtures/emisores-ui/veterinaria/$R.golden"

    cp "$T/veterinaria/$R" \
        "tests/Generador/fixtures/modulos/veterinaria/$R"

    cp "$T/veterinaria/manifest.json" \
        tests/Generador/fixtures/modulos/veterinaria/manifest.json

    diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria
)
```

No editar manualmente los fixtures ni el hash del manifiesto.

### Verificación verde de la regresión

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

### Verificación de suites

Suite funcional:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
27 passed
```

Suite del emisor:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
9 passed
```

### Verificación de bytes y manifiesto

```bash
if grep -Fq 'use Illuminate\Auth\Access\Response;' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php; then
    exit 1
fi

grep -Fq 'instanceof \Illuminate\Auth\Access\Response' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php

if grep -Fq 'is_a($resultado' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php; then
    exit 1
fi

diff -u \
    tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php

T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
    --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
    --reemplazar --json >/dev/null

SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold module verify veterinaria --json
```

Salida final esperada:

```json
{"ok":true,"command":"module verify","slug":"veterinaria","errores":[]}
```

Criterios de aceptación:

- La regresión TDD falla antes del cambio con `1 failed, 0 passed`.
- La regresión pasa después con `1 passed`.
- La suite funcional queda en `27 passed`; no se elimina ningún caso de la matriz.
- La suite del emisor queda en `9 passed`.
- El código generado contiene exactamente `instanceof \Illuminate\Auth\Access\Response`.
- El código generado no contiene `is_a($resultado`.
- El código generado no contiene `use Illuminate\Auth\Access\Response;`.
- `Gate::abilities()['step-up-mfa']` permanece intacto.
- No aparece `Gate::allows('step-up-mfa')`.
- El golden y el módulo generado son idénticos.
- `module verify` devuelve `ok: true`.
- El alcance final contiene solamente los seis archivos declarados en esta tarea.

## Fuera de alcance

- No cambiar la lógica funcional ya cubierta en `CargaRealRecursoTest.php`.
- No cambiar `Gate::abilities()` por `Gate::allows()`.
- No modificar `ReglasUi.php`, `TestModuloEmitter.php`, otros emisores ni otros fixtures.
- No añadir una abstracción de patrón de diseño.
- No modificar Laravel, Filament, Composer, `vendor/` ni dependencias.
- No crear, leer, restaurar ni modificar `.env`, `.env.testing`, llaves, certificados, tokens, API keys o credenciales.
- No editar manualmente archivos generados ni hashes del manifiesto.
- No tocar `.superpowers/`, `.githooks/`, `CHANGELOG.md` ni documentación.
- No ejecutar `module verify` contra la raíz del repositorio sin `SCAFFOLD_MODULOS_DIR`.
- No usar red, Docker, `gh`, `git push` ni reescritura destructiva del historial.

PLAN_LISTO
## Cambios al plan

- El `HEAD` real es `25762576`, con dos commits sobre `origin/develop`; se conserva lo ya implementado en `53a95ad9` y `25762576`.
- No se repite la implementación funcional del step-up. Solo se corrige el alias de `Response` y la ubicación de su regresión.
- La prueba textual se mueve de `CargaRealRecursoTest.php` a `FilamentResourceEmitterTest.php`; por eso la suite funcional pasa de 28 a 27 casos sin perder cobertura.
- Las verificaciones usarán JUnit temporal y normalización explícita. No se crea ni se lee `.env`.
- `module verify` se ejecutará con `SCAFFOLD_MODULOS_DIR` apuntando al módulo temporal; ejecutarlo desde la raíz falla por `ir_ausente` y `manifiesto_ausente`.

## Diagnóstico

- `generador/Importador/Emisor/FilamentResourceEmitter.php:41-45` obtiene el callback desde `Gate::abilities()['step-up-mfa']` y exige autenticación cuando se requiere MFA.
- `generador/Importador/Emisor/FilamentResourceEmitter.php:68-79` acepta `true` o una instancia detectada con `is_a(...)` cuyo `allowed() === true`. La revisión exige el contrato literal `instanceof \Illuminate\Auth\Access\Response`.
- `generador/Importador/Emisor/FilamentResourceEmitter.php:181-194` no importa `Response`, lo cual evita colisiones de nombres. No debe añadirse a `$usos`.
- `generador/Importador/Emisor/ReglasUi.php:207-214` convierte cada clase de `$usos` en un `use`; por eso un import agregado al emisor aparecería en el código generado.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:139-150` ya prueba completamente el éxito: motivo `null`, estado `alta` y `guardado === true`, sin base de datos.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:152-252` ya contiene la matriz funcional de valores permitidos y rechazados.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:254-266` contiene la regresión en el archivo equivocado y solo verifica la presencia del FQCN; debe retirarse.
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php:118-127` ya protege el uso de `Gate::abilities()` y prohíbe `Gate::allows('step-up-mfa')`.
- `tests/Generador/fixtures/emisores-ui/veterinaria/.../PacienteResource.php.golden:119-140` y `tests/Generador/fixtures/modulos/veterinaria/.../PacienteResource.php:119-140` contienen actualmente `is_a(...)`.
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json:32` contiene el hash de los bytes actuales del recurso generado.
- `vendor/laravel/framework/src/Illuminate/Auth/Access/Response.php:45-49` acepta valores no booleanos en el constructor; por eso `allowed() === true` debe mantenerse estricto.

## Patrones de diseño (Refactoring Guru)

**No.** Es una corrección local del contrato de código generado; introducir Strategy, Adapter o Value Object añadiría abstracción sin resolver ningún límite arquitectónico.

## Tarea 0: comprobar la base ya implementada

**Estado:** verificación, sin cambios.

**Archivos:** ninguno.

Ejecutar desde la raíz:

```bash
git grep -qF '"health", "credential"]' HEAD -- schemas/ir/modulo-ir-v1.schema.json &&
git grep -qF 'public static function esCredencial' HEAD -- generador/Importador/Emisor/ReglasUi.php &&
git grep -qF 'final class PivoteDeTenant' HEAD -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php &&
git grep -qF 'hefesto_tenant_actual' HEAD -- generador/Importador/Emisor/MigracionPortableEmitter.php &&
echo "dependencias presentes"

test "$(git rev-list --count "$(git merge-base HEAD origin/develop)"..HEAD)" = 2
```

Salida esperada:

```text
dependencias presentes
```

El segundo comando no imprime nada y devuelve código `0`.

Si alguna comprobación falla, detenerse y reportar la salida. No crear `bloqueo.md`, `.env` ni ningún archivo auxiliar.

Criterios:

- No se modifica ningún archivo.
- El branch conserva los dos commits previos.
- Las dependencias requeridas están presentes.

## Tarea 1: conservar la prueba funcional ya completada

**Estado:** ya cumplida en `53a95ad9`; no editar ni duplicar.

**Archivo:** `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`.

Debe permanecer exactamente este test:

```php
it('con el step-up completado la transición pasa la verificación reforzada, cambia el estado y llama a guardar (sin base de datos)', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn (): bool => true);

    $this->actingAs(uiUsuario(superAdmin: true));
    $registro = uiPacienteGuardado('hospitalizado');
    $motivo = PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true);

    expect($motivo)->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('alta')
        ->and($registro->guardado)->toBeTrue();
});
```

Verificación exacta:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="con el step-up completado" \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

Criterios:

- El motivo es exactamente `null`.
- El estado termina en `alta`.
- `guardado` termina en `true`.
- No se cambia la semántica ni el nombre del test.

## Tarea 2: emitir `Response` con `instanceof` FQCN y mover la regresión

### Archivos exactos

Modificar:

- `generador/Importador/Emisor/FilamentResourceEmitter.php`
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`
- `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
- `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

### TDD: agregar la regresión antes del emisor

En `FilamentResourceEmitterTest.php`, después del test de las líneas `118-127`, agregar exactamente:

```php
it('emite Response con FQCN y no importa el nombre corto en el recurso generado', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))[UI_RECURSO_PACIENTE];

    expect($recurso)
        ->toContain('instanceof \\Illuminate\\Auth\\Access\\Response')
        ->and($recurso)->not->toContain('use Illuminate\\Auth\\Access\\Response;')
        ->and($recurso)->not->toContain('is_a($resultado');
});
```

Antes de modificar el emisor, ejecutar:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
set +e
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
set -e
test "$rc" -eq 1
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); $p=count($c)-count($b); if (count($b) !== 1 || $p !== 0) exit(1); echo "1 failed, 0 passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 failed, 0 passed
```

El rojo debe deberse a que el recurso actual no contiene `instanceof \Illuminate\Auth\Access\Response`, no a un error de sintaxis, suite vacía o fallo de carga.

### Cambiar el emisor

En `generador/Importador/Emisor/FilamentResourceEmitter.php:76-79`, sustituir exactamente:

```php
return $resultado === true
    || (is_object($resultado)
        && is_a($resultado, 'Illuminate\Auth\Access\Response')
        && $resultado->allowed() === true);
```

por:

```php
return $resultado === true
    || ($resultado instanceof \Illuminate\Auth\Access\Response
        && $resultado->allowed() === true);
```

Actualizar el PHPDoc de `BLOQUE_MAQUINA` para que no diga `is_a()` ni describa un import. Debe indicar que la comprobación usa `instanceof \Illuminate\Auth\Access\Response`.

En la rama `if ($campoMaquina !== null)`, conservar exactamente:

```php
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Support\\Facades\\Gate');
```

No añadir `Illuminate\\Auth\\Access\\Response` a `$usos`.

Conservar sin cambios:

```php
$verificacion = Gate::abilities()['step-up-mfa'] ?? null;
```

y no introducir:

```php
Gate::allows('step-up-mfa')
```

### Retirar la regresión del archivo incorrecto

En `CargaRealRecursoTest.php`:

1. Eliminar el bloque completo de las líneas actuales `254-266`, desde:

```php
it('el recurso emitido no importa la Response del gate sin calificar
```

hasta el cierre `});`.

2. Eliminar también el `use` directo de `FilamentResourceEmitter` si queda sin referencias. Mantener `use Illuminate\Auth\Access\Response`, porque la matriz funcional lo utiliza.

3. No modificar los tests funcionales de las líneas `139-252`.

### Formatear y regenerar

Después de modificar el emisor y los tests, pero antes de regenerar fixtures, ejecutar:

```bash
vendor/bin/pint --dirty --format agent
```

No ejecutar Pint sobre los fixtures después de regenerarlos: el FQCN literal del código generado es parte del contrato byte a byte y el fixer podría convertirlo nuevamente en un import corto.

Regenerar solo mediante el comando real:

```bash
(
    T="$(mktemp -d)"
    trap 'rm -rf -- "$T"' EXIT

    SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
        --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
        --reemplazar --json >/dev/null

    R="app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php"

    cp "$T/veterinaria/$R" \
        "tests/Generador/fixtures/emisores-ui/veterinaria/$R.golden"

    cp "$T/veterinaria/$R" \
        "tests/Generador/fixtures/modulos/veterinaria/$R"

    cp "$T/veterinaria/manifest.json" \
        tests/Generador/fixtures/modulos/veterinaria/manifest.json

    diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria
)
```

No editar manualmente los fixtures ni el hash del manifiesto.

### Verificación verde de la regresión

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

### Verificación de suites

Suite funcional:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
27 passed
```

Suite del emisor:

```bash
T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
if [ "$rc" -ne 0 ]; then
    exit "$rc"
fi
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
9 passed
```

### Verificación de bytes y manifiesto

```bash
if grep -Fq 'use Illuminate\Auth\Access\Response;' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php; then
    exit 1
fi

grep -Fq 'instanceof \Illuminate\Auth\Access\Response' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php

if grep -Fq 'is_a($resultado' \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php; then
    exit 1
fi

diff -u \
    tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden \
    tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php

T="$(mktemp -d)"
trap 'rm -rf -- "$T"' EXIT
SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
    --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
    --reemplazar --json >/dev/null

SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold module verify veterinaria --json
```

Salida final esperada:

```json
{"ok":true,"command":"module verify","slug":"veterinaria","errores":[]}
```

Criterios de aceptación:

- La regresión TDD falla antes del cambio con `1 failed, 0 passed`.
- La regresión pasa después con `1 passed`.
- La suite funcional queda en `27 passed`; no se elimina ningún caso de la matriz.
- La suite del emisor queda en `9 passed`.
- El código generado contiene exactamente `instanceof \Illuminate\Auth\Access\Response`.
- El código generado no contiene `is_a($resultado`.
- El código generado no contiene `use Illuminate\Auth\Access\Response;`.
- `Gate::abilities()['step-up-mfa']` permanece intacto.
- No aparece `Gate::allows('step-up-mfa')`.
- El golden y el módulo generado son idénticos.
- `module verify` devuelve `ok: true`.
- El alcance final contiene solamente los seis archivos declarados en esta tarea.

## Fuera de alcance

- No cambiar la lógica funcional ya cubierta en `CargaRealRecursoTest.php`.
- No cambiar `Gate::abilities()` por `Gate::allows()`.
- No modificar `ReglasUi.php`, `TestModuloEmitter.php`, otros emisores ni otros fixtures.
- No añadir una abstracción de patrón de diseño.
- No modificar Laravel, Filament, Composer, `vendor/` ni dependencias.
- No crear, leer, restaurar ni modificar `.env`, `.env.testing`, llaves, certificados, tokens, API keys o credenciales.
- No editar manualmente archivos generados ni hashes del manifiesto.
- No tocar `.superpowers/`, `.githooks/`, `CHANGELOG.md` ni documentación.
- No ejecutar `module verify` contra la raíz del repositorio sin `SCAFFOLD_MODULOS_DIR`.
- No usar red, Docker, `gh`, `git push` ni reescritura destructiva del historial.

PLAN_LISTO
