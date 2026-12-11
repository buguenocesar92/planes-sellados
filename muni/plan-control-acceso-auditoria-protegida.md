## Diagnóstico

- `config/activitylog.php:11` usa `env('ACTIVITY_LOGGER_ENABLED', true)` directamente. Si la variable está definida pero vacía, Laravel devuelve `''`, que es falso, y la bitácora queda deshabilitada.
- `config/activitylog.php:28` usa `VariableDeEntorno::entero(...)`. Ese método acepta explícitamente `0` y negativos (`app/Support/VariableDeEntorno.php:52-63`), por lo que `activitylog:clean` puede recibir un plazo destructivo.
- `VariableDeEntorno::enteroPositivo()` ya existe y devuelve el valor por omisión para cero, negativos, booleanos, vacíos y valores no enteros (`app/Support/VariableDeEntorno.php:65-76`).
- La purga se ejecuta diariamente (`routes/console.php:52-63`) y aplica directamente `activitylog.delete_records_older_than_days`; por eso el valor `0` puede borrar toda la bitácora.
- Ya existen pruebas de configuración en `tests/Unit/ConfigEnvVaciaTest.php:127-177`, pero no cubren cero/negativos para Activity Log ni el interruptor vacío.
- El nombre real del repositorio es `ACTIVITY_LOGGER_ENABLED` (`config/activitylog.php:11`). No existe `ACTIVITYLOG_ENABLED`; no debe introducirse un alias.
- `spatie/laravel-activitylog` está fijado en `composer.json:31`; Pest en `composer.json:47-49`. CI instala dependencias, migra y ejecuta Pest (`.github/workflows/ci.yml:96-134`). `tests/bootstrap.php:22-25` impide ejecutar la suite contra una base que no termine en `_test`.
- El worktree no tiene `vendor/` ni `verificar.sh`; no se encontró archivo versionado de crítica o revisión previa.

## Patrones de diseño (Refactoring Guru)

**No**. Es una normalización directa de variables de entorno en un archivo de configuración; no hay objetos intercambiables, creación compleja ni flujo que justifique un patrón GoF.

## Tarea 1: Blindar la configuración de Activity Log con regresiones TDD

### Archivos exactos

Modificar:

- `tests/Unit/ConfigEnvVaciaTest.php`
- `config/activitylog.php`

No crear archivos nuevos ni modificar dependencias, migraciones, rutas o el helper existente.

### Qué cambiar

Primero añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` este test completo:

```php
describe('ACTIVITY_LOGGER_ENABLED (bitácora de auditoría)', function () {
    it('sin la variable, vacía o en blanco mantiene la bitácora encendida', function () {
        foreach ([null, '', '  '] as $valor) {
            expect(configConEntornoVacio('activitylog', [
                'ACTIVITY_LOGGER_ENABLED' => $valor,
            ])['enabled'])
                ->toBeTrue("ACTIVITY_LOGGER_ENABLED='{$valor}'");
        }
    });

    it('un valor explícito puede apagar o encender la bitácora', function () {
        expect(configConEntornoVacio('activitylog', [
            'ACTIVITY_LOGGER_ENABLED' => 'false',
        ])['enabled'])->toBeFalse()
            ->and(configConEntornoVacio('activitylog', [
                'ACTIVITY_LOGGER_ENABLED' => 'true',
            ])['enabled'])->toBeTrue();
    });
});

describe('AUDITORIA_CONSERVACION_DIAS con valor no positivo', function () {
    it('cero o negativo cae al valor seguro de 365 días', function (string $valor) {
        expect(configConEntornoVacio('activitylog', [
            'AUDITORIA_CONSERVACION_DIAS' => $valor,
        ])['delete_records_older_than_days'])->toBe(365);
    })->with(['0', '-1', '-30']);
});
```

Después del test rojo, modificar `config/activitylog.php` exactamente así:

```php
'enabled' => VariableDeEntorno::interruptor(env('ACTIVITY_LOGGER_ENABLED'), true),
```

y:

```php
'delete_records_older_than_days' => VariableDeEntorno::enteroPositivo(
    env('AUDITORIA_CONSERVACION_DIAS'),
    365,
),
```

Actualizar únicamente el comentario de conservación para que documente que vacío, no numérico, booleano, cero y negativo caen a `365`; un entero positivo explícito conserva su valor.

No modificar `VariableDeEntorno::enteroPositivo()`: ya contiene el contrato requerido y su prueba está en `tests/Unit/VariableDeEntornoTest.php:41-59`.

### Ejecución TDD roja

Con las pruebas añadidas y antes de cambiar `config/activitylog.php`:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de cero y fallos en las pruebas de `ACTIVITY_LOGGER_ENABLED` vacío/blanco y de `AUDITORIA_CONSERVACION_DIAS` con cero/negativos.

Verificación directa equivalente:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --filter='ACTIVITY_LOGGER_ENABLED|AUDITORIA_CONSERVACION_DIAS'
```

Salida esperada: `FAIL` y código distinto de cero.

### Preparación si falta `vendor/`

No usar `.env`, `auth.json`, llaves, certificados ni secretos del worktree. Preparar un contenedor desechable y una red temporal usando las mismas imágenes, extensiones y variables de prueba declaradas en `.github/workflows/ci.yml:48-76`.

Composer debe ejecutarse sin imprimir autenticación:

```bash
set -euo pipefail

export COMPOSER_AUTH
COMPOSER_AUTH="$(gh auth token --user muni-graneros | awk '{printf "{\"github-oauth\":{\"github.com\":\"%s\"}}",$0}')"

docker run --rm \
  --env COMPOSER_AUTH \
  --mount type=bind,src="$PWD",dst=/app \
  --mount type=volume,src=graneros-vendor-test,dst=/app/vendor \
  --workdir /app \
  composer:2 \
  install --no-interaction --prefer-dist --no-progress --no-scripts --ignore-platform-reqs

unset COMPOSER_AUTH
```

El token no debe aparecer en stdout, logs, comandos de depuración ni archivos del repositorio. El contenedor Composer, la red y el volumen deben eliminarse al terminar.

### Verificación verde

Después de aplicar la configuración:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --filter='ACTIVITY_LOGGER_ENABLED|AUDITORIA_CONSERVACION_DIAS'
```

Salida esperada: `PASS`, cero fallos y código `0`.

Luego ejecutar la suite completa siguiendo CI:

```bash
php -d memory_limit=1G ./vendor/bin/pest
```

Salida esperada: todos los tests pasan, código `0`.

### Criterios de aceptación

- `ACTIVITY_LOGGER_ENABLED` ausente, vacía o con espacios produce `config('activitylog.enabled') === true`.
- Valores explícitos `false` y `true` siguen respetándose.
- `AUDITORIA_CONSERVACION_DIAS=0`, `-1` o cualquier negativo produce `delete_records_older_than_days === 365`.
- Un valor positivo explícito, por ejemplo `730`, continúa produciendo `730`.
- `activitylog:clean` conserva el plazo seguro y ya no recibe cero ni negativos por configuración.
- No se modifica el esquema de `activity_log`, el comando de limpieza, el scheduler ni otros plazos de privacidad.
- El commit, si se crea, usa exactamente un mensaje Conventional Commit en español, por ejemplo: `fix(auditoria): evita purgas destructivas por configuración inválida`.

## Tarea 2: La purga lee de verdad el plazo configurado

Hallazgo de la construcción (bloqueo de la ronda 1, verificado con `tinker` en la base de prueba): la versión instalada de
`spatie/laravel-activitylog` lee `config('activitylog.clean_after_days')`
(`vendor/spatie/laravel-activitylog/src/Commands/CleanActivitylogCommand.php:28`), pero `config/activitylog.php:29`
define `delete_records_older_than_days` (nombre antiguo). Como el archivo del app reemplaza al del paquete, la purga usa
siempre el 365 por omisión del paquete y `AUDITORIA_CONSERVACION_DIAS` no tiene efecto.

Decisión del arquitecto (opción B del bloqueo): renombrar la clave a la que el paquete lee.

- `config/activitylog.php`: la clave pasa a llamarse `clean_after_days`, con el mismo blindaje de la Tarea 1
  (`VariableDeEntorno::enteroPositivo(env('AUDITORIA_CONSERVACION_DIAS'), 365)`). `delete_records_older_than_days` desaparece.
- `routes/console.php`: SOLO el comentario que menciona `delete_records_older_than_days` (~línea 55) se corrige para
  nombrar `clean_after_days`. No cambia ninguna línea de código ni la frecuencia.
- Tests (actualiza los de la Tarea 1 a la clave nueva y agrega):
  1. `AUDITORIA_CONSERVACION_DIAS=730` → `config('activitylog.clean_after_days') === 730`.
  2. `0`, `-1`, vacía, `true` → `clean_after_days === 365`.
  3. `config('activitylog.delete_records_older_than_days')` es `null` (la clave muerta ya no existe).
  4. Integración (Pest, base de prueba): con `AUDITORIA_CONSERVACION_DIAS=30`, una entrada de `activity_log` de hace 40
     días se borra con `activitylog:clean --force` y una de hace 10 días se conserva; con `AUDITORIA_CONSERVACION_DIAS=0`
     ambas se conservan (el plazo cae a 365).
- Con el `.env.example` actual (365) y sin la variable fijada, el plazo efectivo sigue siendo 365: no cambia el
  comportamiento de hoy (el sistema además no está desplegado en producción).

Verificación (rojo antes del cambio, verde después; mismos comandos que la Tarea 1):

```bash
bash "$S/verificar.sh" auditoria-protegida 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" auditoria-protegida 2 'php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" auditoria-protegida final 'php -d memory_limit=1G ./vendor/bin/pest'
bash "$S/verificar.sh" auditoria-protegida final 'red-team-fuzzer .'
bash "$S/verificar.sh" auditoria-protegida final 'universal-pattern-detector --with-semgrep .'
```

(Si el test de integración va en otro archivo, agrégalo a los comandos de la tarea 2 y dilo en `reporte.md`.)

Commit: `fix(auditoria): la purga de la bitácora lee el plazo que el municipio configura`.

Al terminar, renombra `bloqueo.md` a `bloqueo-clave-resuelto.md` y escribe `reporte.md` con lo hecho.

## Fuera de alcance

- No modificar `app/Support/VariableDeEntorno.php`.
- No agregar ni renombrar `ACTIVITYLOG_ENABLED`; el contrato real usa `ACTIVITY_LOGGER_ENABLED`.
- En `routes/console.php`, solo el comentario de la Tarea 2; no cambiar `activitylog:clean` ni la frecuencia del scheduler.
- No cambiar migraciones, modelos, policies ni el esquema de `activity_log`.
- No cambiar `composer.json`, `composer.lock`, CI, Dockerfiles ni `docker-compose`.
- No tocar `.env`, archivos de credenciales, `auth.json`, llaves, certificados ni archivos SOPS.
- No modificar `config/privacidad.php`, `config/seguridad.php` ni el comportamiento de otras purgas.
- No agregar frontend, E2E ni scripts permanentes de verificación.
- No incluir `vendor/` ni artefactos temporales en el diff.

PLAN_LISTO
