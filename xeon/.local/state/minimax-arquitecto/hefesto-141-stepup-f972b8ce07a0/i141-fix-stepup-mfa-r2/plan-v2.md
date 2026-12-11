# Plan `i141-fix-stepup-mfa-r3`

## Cambios al plan

- Se conservan las tareas ya realizadas en `53a95ad9` y `2b571d4f`; no se deben repetir ni revertir.
- La revisión repetida de verificaciones se corrige usando JUnit temporal y una salida normalizada (`15 passed`, etc.). No se crea ni se lee `.env`; sus warnings son ambientales y no forman parte del resultado funcional.
- La revisión de `Response` se corrige usando el FQCN directamente en el código generado, eliminando el `use` conflictivo. Se añade una prueba de regresión textual antes de modificar el emisor.

## Diagnóstico

- El branch ya contiene dos commits del cambio:
  - `53a95ad9`: endurece el test de éxito en `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:139-150`.
  - `2b571d4f`: implementa la aceptación de `Response` en el emisor y añade la matriz de pruebas.
- La lógica funcional actual está en `generador/Importador/Emisor/FilamentResourceEmitter.php:62-72`: acepta `true` exacto o `Response` con `allowed() === true`; deniega cualquier otro valor.
- El defecto pendiente está en `generador/Importador/Emisor/FilamentResourceEmitter.php:175-178`: añade `Illuminate\Auth\Access\Response` al bloque de `use` y luego usa `instanceof Response`. El código generado puede tener una entidad llamada `Response`, provocando colisión de nombres.
- El mismo alias incorrecto ya fue propagado a:
  - `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden:21,133`.
  - `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php:21,133`.
  - Su hash está en `tests/Generador/fixtures/modulos/veterinaria/manifest.json:32`.
- `ReglasUi::lineasUse()` ordena y emite todas las clases recibidas (`generador/Importador/Emisor/ReglasUi.php:207-214`), por lo que el import no desaparece por sí solo.
- `Response` permite valores no booleanos en su constructor (`vendor/laravel/framework/src/Illuminate/Auth/Access/Response.php:45-49`), pero `allowed()` debe compararse estrictamente con `true`.
- `FilamentResourceEmitterTest.php:118-127` fija que el step-up use el callback de `Gate::abilities()` y no `Gate::allows()`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una normalización local dentro del bloque PHP emitido; introducir Strategy, Value Object u otra abstracción duplicaría indirección en cada módulo generado.

## Tarea 0: comprobar la base actual

**Archivos:** ninguno.

Ejecutar desde la raíz:

```bash
git grep -qF '"health", "credential"]' HEAD -- schemas/ir/modulo-ir-v1.schema.json && git grep -qF 'function esCredencial' HEAD -- generador/Importador/Emisor/Datos/Esquema.php && git grep -qF 'final class PivoteDeTenant' HEAD -- generador/Importador && git grep -qF 'hefesto_tenant_actual' HEAD -- generador && echo "dependencias presentes" || { echo "BLOQUEO: faltan dependencias previas"; exit 1; }
```

Salida esperada:

```text
dependencias presentes
```

Si sale `BLOQUEO`, crear `bloqueo.md` con la salida y detenerse.

Criterios:

- No se modifica ningún archivo.
- El branch conserva los dos commits previos.
- `git rev-list --count "$(git merge-base HEAD origin/develop)"..HEAD` devuelve `2`.

## Tarea 1: conservar el test fuerte de transición

**Estado:** ya cumplida en `53a95ad9`. No editar ni duplicar.

**Archivo:** `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`.

El test completo que debe permanecer es:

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

Verificación:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="con el step-up completado" \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

Criterios de aceptación:

- El motivo es exactamente `null`.
- El estado termina en `alta`.
- `guardado` termina en `true`.
- No se modifica el archivo ni se crea un commit adicional para esta tarea.

## Tarea 2: eliminar el alias `Response` del código generado

**Archivos a modificar:**

- `generador/Importador/Emisor/FilamentResourceEmitter.php`
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
- `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
- `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

`CargaRealRecursoTest.php` ya contiene la matriz funcional completa; no reescribirla.

### 2.1. TDD: agregar la regresión

Insertar en `FilamentResourceEmitterTest.php`, después del test de `:118-127`:

```php
it('emite Response con FQCN y no importa el nombre corto en el recurso generado', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))[UI_RECURSO_PACIENTE];

    expect($recurso)
        ->toContain('instanceof \\Illuminate\\Auth\\Access\\Response')
        ->and($recurso)->not->toContain('use Illuminate\\Auth\\Access\\Response;');
});
```

Antes de tocar el emisor, ejecutar solo este test. Debe fallar porque hoy se genera `instanceof Response` y el `use`.

Salida lógica esperada del rojo:

```text
1 failed, 0 passed
```

### 2.2. Cambiar el emisor

En `BLOQUE_MAQUINA`, sustituir exactamente:

```php
return $resultado === true
    || ($resultado instanceof Response && $resultado->allowed() === true);
```

por:

```php
return $resultado === true
    || ($resultado instanceof \Illuminate\Auth\Access\Response && $resultado->allowed() === true);
```

Eliminar también el comentario y el import de `Response` de `recurso()`:

```php
// La Response del gate va en el bloque de `use` con el nombre corto: Pint
// (fully_qualified_strict_types) acorta un FQCN, y el módulo emitido tiene que
// quedar byte a byte igual a lo que emite el emisor (module verify compara hashes).
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Auth\\Access\\Response', 'Illuminate\\Support\\Facades\\Gate');
```

Debe quedar:

```php
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Support\\Facades\\Gate');
```

No cambiar:

```php
$verificacion = Gate::abilities()['step-up-mfa'] ?? null;
```

ni introducir `Gate::allows('step-up-mfa')`.

### 2.3. Formatear y regenerar

Ejecutar:

```bash
vendor/bin/pint --dirty --format agent
```

Regenerar únicamente mediante el comando real:

```bash
(
    T="$(mktemp -d)" &&
    SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
        --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
        --reemplazar --json >/dev/null &&
    R="app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php" &&
    cp "$T/veterinaria/$R" "tests/Generador/fixtures/emisores-ui/veterinaria/$R.golden" &&
    cp "$T/veterinaria/$R" "tests/Generador/fixtures/modulos/veterinaria/$R" &&
    cp "$T/veterinaria/manifest.json" tests/Generador/fixtures/modulos/veterinaria/manifest.json &&
    diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria"
    rc=$?
    rm -rf "$T"
    test "$rc" -eq 0
)
```

No editar manualmente los fixtures.

### 2.4. Verificación verde

Test de regresión:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida:

```text
1 passed
```

Matriz funcional completa:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
27 passed
```

Comprobaciones de salida:

```bash
! grep -Fq 'use Illuminate\Auth\Access\Response;' tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
grep -Fq 'instanceof \Illuminate\Auth\Access\Response' tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
diff -u tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
php bin/scaffold module verify veterinaria --json
```

Salida final de `module verify`:

```json
{"ok":true,"command":"module verify","slug":"veterinaria","errores":[]}
```

Criterios de aceptación:

- La regresión TDD falla antes y pasa después.
- El recurso generado contiene `instanceof \Illuminate\Auth\Access\Response`.
- No contiene `use Illuminate\Auth\Access\Response;`.
- Los dos recursos `PacienteResource.php` son idénticos.
- `diff -r` del módulo regenerado devuelve `0`.
- `module verify veterinaria --json` devuelve código `0`.
- La matriz funcional completa no permite `false`, `null`, números, textos, arreglos, objetos ajenos ni `Response` denegadas.
- Solo se modifica el conjunto de cinco archivos declarado en esta tarea, además del test de regresión declarado.
- Pint pasa con `vendor/bin/pint --test generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`.

## Fuera de alcance

- No cambiar `Gate::abilities()['step-up-mfa']` por `Gate::allows()`.
- No modificar `TestModuloEmitter.php`, `ReglasUi.php`, otros emisores ni otros fixtures.
- No capturar excepciones del callback del gate.
- No cambiar `Response`, Laravel, Filament, Composer ni dependencias.
- No crear, leer, restaurar ni modificar `.env`, llaves, certificados, tokens o credenciales.
- No crear archivos de documentación.
- No tocar `vendor/`, `.github/`, `.githooks/`, `.superpowers/` ni archivos de verificación generados.
- No usar Docker, `gh`, red, `git push` ni reescritura destructiva del historial.

PLAN_LISTO
# Plan `i141-fix-stepup-mfa-r3`

## Cambios al plan

- Se conservan las tareas ya realizadas en `53a95ad9` y `2b571d4f`; no se deben repetir ni revertir.
- La revisión repetida de verificaciones se corrige usando JUnit temporal y una salida normalizada (`15 passed`, etc.). No se crea ni se lee `.env`; sus warnings son ambientales y no forman parte del resultado funcional.
- La revisión de `Response` se corrige usando el FQCN directamente en el código generado, eliminando el `use` conflictivo. Se añade una prueba de regresión textual antes de modificar el emisor.

## Diagnóstico

- El branch ya contiene dos commits del cambio:
  - `53a95ad9`: endurece el test de éxito en `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:139-150`.
  - `2b571d4f`: implementa la aceptación de `Response` en el emisor y añade la matriz de pruebas.
- La lógica funcional actual está en `generador/Importador/Emisor/FilamentResourceEmitter.php:62-72`: acepta `true` exacto o `Response` con `allowed() === true`; deniega cualquier otro valor.
- El defecto pendiente está en `generador/Importador/Emisor/FilamentResourceEmitter.php:175-178`: añade `Illuminate\Auth\Access\Response` al bloque de `use` y luego usa `instanceof Response`. El código generado puede tener una entidad llamada `Response`, provocando colisión de nombres.
- El mismo alias incorrecto ya fue propagado a:
  - `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden:21,133`.
  - `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php:21,133`.
  - Su hash está en `tests/Generador/fixtures/modulos/veterinaria/manifest.json:32`.
- `ReglasUi::lineasUse()` ordena y emite todas las clases recibidas (`generador/Importador/Emisor/ReglasUi.php:207-214`), por lo que el import no desaparece por sí solo.
- `Response` permite valores no booleanos en su constructor (`vendor/laravel/framework/src/Illuminate/Auth/Access/Response.php:45-49`), pero `allowed()` debe compararse estrictamente con `true`.
- `FilamentResourceEmitterTest.php:118-127` fija que el step-up use el callback de `Gate::abilities()` y no `Gate::allows()`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una normalización local dentro del bloque PHP emitido; introducir Strategy, Value Object u otra abstracción duplicaría indirección en cada módulo generado.

## Tarea 0: comprobar la base actual

**Archivos:** ninguno.

Ejecutar desde la raíz:

```bash
git grep -qF '"health", "credential"]' HEAD -- schemas/ir/modulo-ir-v1.schema.json && git grep -qF 'function esCredencial' HEAD -- generador/Importador/Emisor/Datos/Esquema.php && git grep -qF 'final class PivoteDeTenant' HEAD -- generador/Importador && git grep -qF 'hefesto_tenant_actual' HEAD -- generador && echo "dependencias presentes" || { echo "BLOQUEO: faltan dependencias previas"; exit 1; }
```

Salida esperada:

```text
dependencias presentes
```

Si sale `BLOQUEO`, crear `bloqueo.md` con la salida y detenerse.

Criterios:

- No se modifica ningún archivo.
- El branch conserva los dos commits previos.
- `git rev-list --count "$(git merge-base HEAD origin/develop)"..HEAD` devuelve `2`.

## Tarea 1: conservar el test fuerte de transición

**Estado:** ya cumplida en `53a95ad9`. No editar ni duplicar.

**Archivo:** `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`.

El test completo que debe permanecer es:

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

Verificación:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="con el step-up completado" \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
1 passed
```

Criterios de aceptación:

- El motivo es exactamente `null`.
- El estado termina en `alta`.
- `guardado` termina en `true`.
- No se modifica el archivo ni se crea un commit adicional para esta tarea.

## Tarea 2: eliminar el alias `Response` del código generado

**Archivos a modificar:**

- `generador/Importador/Emisor/FilamentResourceEmitter.php`
- `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`
- `tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`
- `tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php`
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

`CargaRealRecursoTest.php` ya contiene la matriz funcional completa; no reescribirla.

### 2.1. TDD: agregar la regresión

Insertar en `FilamentResourceEmitterTest.php`, después del test de `:118-127`:

```php
it('emite Response con FQCN y no importa el nombre corto en el recurso generado', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))[UI_RECURSO_PACIENTE];

    expect($recurso)
        ->toContain('instanceof \\Illuminate\\Auth\\Access\\Response')
        ->and($recurso)->not->toContain('use Illuminate\\Auth\\Access\\Response;');
});
```

Antes de tocar el emisor, ejecutar solo este test. Debe fallar porque hoy se genera `instanceof Response` y el `use`.

Salida lógica esperada del rojo:

```text
1 failed, 0 passed
```

### 2.2. Cambiar el emisor

En `BLOQUE_MAQUINA`, sustituir exactamente:

```php
return $resultado === true
    || ($resultado instanceof Response && $resultado->allowed() === true);
```

por:

```php
return $resultado === true
    || ($resultado instanceof \Illuminate\Auth\Access\Response && $resultado->allowed() === true);
```

Eliminar también el comentario y el import de `Response` de `recurso()`:

```php
// La Response del gate va en el bloque de `use` con el nombre corto: Pint
// (fully_qualified_strict_types) acorta un FQCN, y el módulo emitido tiene que
// quedar byte a byte igual a lo que emite el emisor (module verify compara hashes).
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Auth\\Access\\Response', 'Illuminate\\Support\\Facades\\Gate');
```

Debe quedar:

```php
array_push($usos, 'Filament\\Actions\\Action', 'Filament\\Notifications\\Notification', 'Illuminate\\Support\\Facades\\Gate');
```

No cambiar:

```php
$verificacion = Gate::abilities()['step-up-mfa'] ?? null;
```

ni introducir `Gate::allows('step-up-mfa')`.

### 2.3. Formatear y regenerar

Ejecutar:

```bash
vendor/bin/pint --dirty --format agent
```

Regenerar únicamente mediante el comando real:

```bash
(
    T="$(mktemp -d)" &&
    SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import \
        --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json \
        --reemplazar --json >/dev/null &&
    R="app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php" &&
    cp "$T/veterinaria/$R" "tests/Generador/fixtures/emisores-ui/veterinaria/$R.golden" &&
    cp "$T/veterinaria/$R" "tests/Generador/fixtures/modulos/veterinaria/$R" &&
    cp "$T/veterinaria/manifest.json" tests/Generador/fixtures/modulos/veterinaria/manifest.json &&
    diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria"
    rc=$?
    rm -rf "$T"
    test "$rc" -eq 0
)
```

No editar manualmente los fixtures.

### 2.4. Verificación verde

Test de regresión:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  --filter="emite Response con FQCN" \
  tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida:

```text
1 passed
```

Matriz funcional completa:

```bash
T="$(mktemp -d)"
trap 'rm -rf "$T"' EXIT
env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest \
  --cache-directory "$T/cache" \
  --log-junit "$T/out.xml" \
  --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite \
  tests/Generador/Importador/Emisores/CargaRealRecursoTest.php >/dev/null 2>&1
rc=$?
test "$rc" -eq 0
php -r '$x=simplexml_load_file($argv[1]); $c=$x->xpath("//testcase"); $b=$x->xpath("//failure|//error|//skipped"); if (count($b) !== 0) exit(1); echo count($c)." passed\n";' "$T/out.xml"
```

Salida esperada:

```text
27 passed
```

Comprobaciones de salida:

```bash
! grep -Fq 'use Illuminate\Auth\Access\Response;' tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
grep -Fq 'instanceof \Illuminate\Auth\Access\Response' tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
diff -u tests/Generador/fixtures/emisores-ui/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden tests/Generador/fixtures/modulos/veterinaria/app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php
php bin/scaffold module verify veterinaria --json
```

Salida final de `module verify`:

```json
{"ok":true,"command":"module verify","slug":"veterinaria","errores":[]}
```

Criterios de aceptación:

- La regresión TDD falla antes y pasa después.
- El recurso generado contiene `instanceof \Illuminate\Auth\Access\Response`.
- No contiene `use Illuminate\Auth\Access\Response;`.
- Los dos recursos `PacienteResource.php` son idénticos.
- `diff -r` del módulo regenerado devuelve `0`.
- `module verify veterinaria --json` devuelve código `0`.
- La matriz funcional completa no permite `false`, `null`, números, textos, arreglos, objetos ajenos ni `Response` denegadas.
- Solo se modifica el conjunto de cinco archivos declarado en esta tarea, además del test de regresión declarado.
- Pint pasa con `vendor/bin/pint --test generador/Importador/Emisor/FilamentResourceEmitter.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`.

## Fuera de alcance

- No cambiar `Gate::abilities()['step-up-mfa']` por `Gate::allows()`.
- No modificar `TestModuloEmitter.php`, `ReglasUi.php`, otros emisores ni otros fixtures.
- No capturar excepciones del callback del gate.
- No cambiar `Response`, Laravel, Filament, Composer ni dependencias.
- No crear, leer, restaurar ni modificar `.env`, llaves, certificados, tokens o credenciales.
- No crear archivos de documentación.
- No tocar `vendor/`, `.github/`, `.githooks/`, `.superpowers/` ni archivos de verificación generados.
- No usar Docker, `gh`, red, `git push` ni reescritura destructiva del historial.

PLAN_LISTO
