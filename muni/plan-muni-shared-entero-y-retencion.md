## Diagnóstico

- `src/Support/VariableDeEntorno.php:46-57`: `entero()` acepta cualquier `is_numeric()`, por lo que `true` se convierte en `1`, los decimales se truncan y también pasan formatos numéricos no enteros. Debe aceptar únicamente `int` o cadenas que coincidan exactamente con un entero.
- `config/privacidad.php:24,29,128,137`: usa `entero()` para plazos, lote y candado. `lote` se corrige parcialmente con `max(1, ...)` en `src/Privacidad/AplicarRetencion.php:159`, pero el candado puede recibir cero.
- `src/Privacidad/AplicarRetencion.php:43-47`: filtra finalidades activas con `whereNotNull()`, por lo que cero y negativos siguen entrando.
- `tests/Privacidad/RetencionTest.php:41-48`: el resolvedor calcula `subMonths((int) $finalidad->plazo_retencion_meses)`. Con cero o negativo puede devolver prácticamente todos los titulares.
- `src/Privacidad/AplicarRetencion.php:119-121,197-200`: los titulares devueltos por el resolvedor terminan purgados y anonimizados.
- `src/Privacidad/Console/AplicarRetencionCommand.php:135-157`: solo avisa cuando no hay finalidades con plazo no nulo; no identifica plazos inválidos ni avisa cuando conviven con finalidades válidas.
- `src/Privacidad/Modelos/Finalidad.php:49-56` y `database/migrations/2026_08_13_000001_create_privacidad_finalidades_table.php:25`: el modelo castea el plazo a entero y la columna es `unsignedInteger`, pero no existe una defensa en `AplicarRetencion` contra valores inválidos.
- `CLAUDE.md:34-53`, `composer.json:58-64` y `.github/workflows/ci.yml:26-38`: la verificación real usa Pest, Pint, PHPStan y Composer audit. No hay `Makefile` versionado.
- No existe `vendor/` en el worktree. La preparación deberá usar un contenedor desechable; el token de Composer se obtendrá mediante `gh auth token --user muni-graneros`, se mantendrá solo en memoria y nunca se imprimirá.
- No hay un archivo versionado dedicado de crítica o revisión anterior pendiente de corregir.

## Patrones de diseño (Refactoring Guru)

**No**. Son validaciones de entrada y un filtro defensivo de datos; introducir un patrón añadiría estructura sin resolver una variación real de comportamiento.

## Tarea 1: Endurecer la lectura de enteros

Archivos:

- Modificar `src/Support/VariableDeEntorno.php`.
- Modificar `config/privacidad.php`.
- Crear `tests/Support/VariableDeEntornoTest.php`.
- Ampliar `tests/Privacidad/ConfigEnvVaciaTest.php`.

Qué cambiar:

1. Reemplazar la lógica de `entero()` por este contrato exacto:

   - Aceptar valores `int`.
   - Aceptar únicamente cadenas que coincidan con `/\A-?[0-9]+\z/D`.
   - Rechazar booleanos, floats, arrays, `null`, texto, decimales, notación científica y cadenas con espacios alrededor.
   - Lo rechazado devuelve `$porOmision`.
   - No usar `is_numeric()` ni conversión previa a string para valores no string.

   Fragmento crítico:

   ```php
   if (is_int($valor)) {
       return $valor;
   }

   if (! is_string($valor) || preg_match('/\A-?[0-9]+\z/D', $valor) !== 1) {
       return $porOmision;
   }

   return (int) $valor;
   ```

2. Agregar:

   ```php
   public static function enteroPositivo(mixed $valor, int $porOmision): int
   {
       $entero = self::entero($valor, $porOmision);

       return $entero < 1 ? $porOmision : $entero;
   }
   ```

3. En `config/privacidad.php:128,137`, usar `enteroPositivo()` para:

   - `retencion.lote`, con omisión `100`.
   - `retencion.candado_segundos`, con omisión `21600`.

   No cambiar los plazos legales de respuesta ni notificación.

Test nuevo completo, crear como `tests/Support/VariableDeEntornoTest.php`:

```php
<?php

declare(strict_types=1);

use Muni\Shared\Support\VariableDeEntorno;

it('acepta enteros reales y cadenas escritas exactamente como enteros', function () {
    expect(VariableDeEntorno::entero(-7, 41))->toBe(-7)
        ->and(VariableDeEntorno::entero('0', 41))->toBe(0)
        ->and(VariableDeEntorno::entero('007', 41))->toBe(7)
        ->and(VariableDeEntorno::entero('-12', 41))->toBe(-12);
});

it('rechaza booleanos, decimales, texto y formatos no exactos', function () {
    foreach ([true, false, 1.5, '1.5', '1e2', 'texto', '', ' ', ' 7 ', null, []] as $valor) {
        expect(VariableDeEntorno::entero($valor, 41))
            ->toBe(41, 'valor='.var_export($valor, true));
    }
});

it('enteroPositivo devuelve la omisión para valores menores que uno', function () {
    foreach ([true, false, 0, -1, '0', '-1', '1.5', 'texto', null] as $valor) {
        expect(VariableDeEntorno::enteroPositivo($valor, 41))
            ->toBe(41, 'valor='.var_export($valor, true));
    }

    expect(VariableDeEntorno::enteroPositivo(1, 41))->toBe(1)
        ->and(VariableDeEntorno::enteroPositivo('007', 41))->toBe(7);
});
```

Ampliar `tests/Privacidad/ConfigEnvVaciaTest.php` con una prueba que verifique que `PRIVACIDAD_RETENCION_LOTE` y `PRIVACIDAD_RETENCION_CANDADO_SEGUNDOS` devuelven sus omisiones para `'0'`, `'-1'`, `'1.5'` y `'texto'`.

TDD:

1. Crear primero el test.
2. Ejecutar:

   ```bash
   verificar.sh --rojo
   ```

   Salida esperada: código distinto de cero y fallos en los tests nuevos; `true`/decimal deben demostrar que la implementación actual devuelve un valor distinto de la omisión.
3. Implementar el cambio.
4. Verificar:

   ```bash
   ./vendor/bin/pest tests/Support/VariableDeEntornoTest.php tests/Privacidad/ConfigEnvVaciaTest.php
   ```

   Salida esperada: todos los tests indicados pasan, sin fallos ni skips nuevos.
5. Verificar estilo y análisis:

   ```bash
   ./vendor/bin/pint --test
   ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
   ```

Criterios de aceptación:

- `entero(true, 41)`, `entero(1.5, 41)` y `entero('1.5', 41)` devuelven `41`.
- `entero('007', 41)` devuelve `7`.
- `enteroPositivo(0, 41)` y `enteroPositivo('-1', 41)` devuelven `41`.
- Los valores positivos válidos de lote y candado permanecen iguales.
- Cero, negativos y decimales en esas dos variables usan las omisiones configuradas.
- No se modifica `interruptor()`, `lista()` ni el comportamiento de los demás valores de configuración.

## Tarea 2: Omitir y avisar finalidades con plazo inválido

Archivos:

- Modificar `src/Privacidad/AplicarRetencion.php`.
- Modificar `src/Privacidad/Console/AplicarRetencionCommand.php`.
- Modificar `tests/Privacidad/RetencionTest.php`.
- Modificar `tests/Privacidad/RetencionPorFinalidadTest.php` solo si se agrega cobertura de mezcla entre finalidades válidas e inválidas.

Qué cambiar:

1. En `AplicarRetencion::ejecutar()`, reemplazar:

   ```php
   ->whereNotNull('plazo_retencion_meses')
   ```

   por:

   ```php
   ->where('plazo_retencion_meses', '>', 0)
   ```

   Esto excluye `NULL`, cero y negativos antes de llamar a `ResuelveTitularesVencidos`.

2. Mantener la intersección y la evidencia únicamente con las finalidades válidas. No modificar migraciones ni convertir la columna unsigned en signed.

3. En `AplicarRetencionCommand`, agregar `avisarSiHayPlazosInvalidos()` y llamarlo al inicio de `correr()`, antes de ejecutar el servicio. Debe consultar finalidades activas del sistema cuyo plazo sea `NULL` o `<= 0`, y emitir exactamente un aviso con sus códigos y valores.

   Mensaje mínimo obligatorio:

   ```text
   Se omitieron finalidades con plazo_retencion_meses inválido (debe ser un entero mayor que cero)
   ```

   El aviso debe incluir que no se tocaron los titulares de esas finalidades.

4. En `avisarSiNoHayNadaQueRevisar()`, contar solo finalidades con:

   ```php
   ->where('plazo_retencion_meses', '>', 0)
   ```

   Mantener el texto existente como prefijo para no romper consumidores, ampliándolo a “plazo de retención válido”.

Test completo para agregar a `tests/Privacidad/RetencionTest.php`:

```php
it('omite una finalidad con plazo cero y avisa sin tocar titulares', function () {
    $this->finalidad->update(['plazo_retencion_meses' => 0]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});

it('omite una finalidad con plazo nulo y avisa sin tocar titulares', function () {
    $this->finalidad->update(['plazo_retencion_meses' => null]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});

it('omite una finalidad con plazo negativo y avisa sin tocar titulares', function () {
    if (\Muni\Shared\Tests\TestCase::hayMariaDb()) {
        $this->markTestSkipped('La columna unsigned no permite insertar negativos en MariaDB.');
    }

    $this->finalidad->update(['plazo_retencion_meses' => -1]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});
```

Agregar además un caso en `RetencionPorFinalidadTest.php` donde exista una finalidad válida y otra con plazo cero; debe comprobar que:

- La finalidad inválida no aparece en `ResumenDeRetencion::$finalidades`.
- El titular vencido solo por la finalidad válida no se anonimiza por causa de la inválida.
- El comando emite el aviso aunque sí exista una finalidad válida.

TDD:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de cero y fallo porque el código actual procesa el plazo cero/negativo o no imprime el aviso.

Después del arreglo:

```bash
./vendor/bin/pest tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php
```

Salida esperada: todos los tests seleccionados pasan; el único skip permitido es el caso de plazo negativo al usar MariaDB.

Criterios de aceptación:

- `NULL`, `0` y valores negativos nunca llegan al resolvedor.
- Ninguno de esos plazos produce `purgarDatosSensibles()`, `anonimizar()`, evidencia ni desvinculación.
- El aviso aparece con `--ejecutar` y sin `--ejecutar`.
- Una finalidad inválida no altera la intersección de finalidades válidas.
- Las finalidades válidas conservan exactamente el comportamiento actual.
- No se modifican `Finalidad`, migraciones, `Supresiones` ni el contrato del resolvedor.

## Tarea 3: Verificación reproducible sin `vendor/`

Archivos a crear o modificar: ninguno.

Si `vendor/` continúa ausente, ejecutar Pest en una copia temporal del repo dentro de un contenedor. El token no debe aparecer en argumentos, logs ni salida:

```bash
set -euo pipefail
REPO_TEMP="$(mktemp -d)"
trap 'rm -rf "$REPO_TEMP"' EXIT
cp -a --exclude=.git . "$REPO_TEMP/"

gh auth token --user muni-graneros |
docker run --rm -i \
  -v "$REPO_TEMP":/app \
  -w /app \
  composer:2 \
  sh -eu -c '
    IFS= read -r GH_TOKEN
    export GH_TOKEN
    export COMPOSER_AUTH="$(php -r '\''echo json_encode(["github-oauth" => ["github.com" => getenv("GH_TOKEN")]], JSON_THROW_ON_ERROR);'\'')"
    unset GH_TOKEN
    composer install --no-progress --prefer-dist
    ./vendor/bin/pest tests/Support/VariableDeEntornoTest.php tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php
  '
```

Salida esperada:

```text
PASS
```

y código de salida `0`. No usar `set -x`, `echo` sobre `COMPOSER_AUTH` ni imprimir el resultado de `gh auth token`.

Verificación final en un entorno con Composer instalado:

```bash
composer test
composer test:mariadb
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
composer audit --no-dev --format=plain
```

Commits sugeridos, en español y Conventional Commits:

```text
fix(config): endurece la lectura de enteros de entorno
fix(privacidad): omite plazos de retención inválidos
```

## Fuera de alcance

- Publicar una nueva versión, modificar tags o `CHANGELOG.md`.
- Cambiar migraciones o el tipo `unsignedInteger`.
- Alterar `Finalidad::validarInvariantes()`.
- Cambiar la semántica de `interruptor()`, `lista()` o de los plazos legales.
- Modificar `Supresiones`, ARCOP, bitácora, maestro de personas o propagación.
- Añadir patrones de diseño, nuevas dependencias o nuevos comandos.
- Leer o modificar `.env`, llaves, certificados, tokens, `auth.json` o archivos sops.
- Ejecutar `git commit`, `git push`, `git merge` o publicar artefactos.

PLAN_LISTO
## Diagnóstico

- `src/Support/VariableDeEntorno.php:46-57`: `entero()` acepta cualquier `is_numeric()`, por lo que `true` se convierte en `1`, los decimales se truncan y también pasan formatos numéricos no enteros. Debe aceptar únicamente `int` o cadenas que coincidan exactamente con un entero.
- `config/privacidad.php:24,29,128,137`: usa `entero()` para plazos, lote y candado. `lote` se corrige parcialmente con `max(1, ...)` en `src/Privacidad/AplicarRetencion.php:159`, pero el candado puede recibir cero.
- `src/Privacidad/AplicarRetencion.php:43-47`: filtra finalidades activas con `whereNotNull()`, por lo que cero y negativos siguen entrando.
- `tests/Privacidad/RetencionTest.php:41-48`: el resolvedor calcula `subMonths((int) $finalidad->plazo_retencion_meses)`. Con cero o negativo puede devolver prácticamente todos los titulares.
- `src/Privacidad/AplicarRetencion.php:119-121,197-200`: los titulares devueltos por el resolvedor terminan purgados y anonimizados.
- `src/Privacidad/Console/AplicarRetencionCommand.php:135-157`: solo avisa cuando no hay finalidades con plazo no nulo; no identifica plazos inválidos ni avisa cuando conviven con finalidades válidas.
- `src/Privacidad/Modelos/Finalidad.php:49-56` y `database/migrations/2026_08_13_000001_create_privacidad_finalidades_table.php:25`: el modelo castea el plazo a entero y la columna es `unsignedInteger`, pero no existe una defensa en `AplicarRetencion` contra valores inválidos.
- `CLAUDE.md:34-53`, `composer.json:58-64` y `.github/workflows/ci.yml:26-38`: la verificación real usa Pest, Pint, PHPStan y Composer audit. No hay `Makefile` versionado.
- No existe `vendor/` en el worktree. La preparación deberá usar un contenedor desechable; el token de Composer se obtendrá mediante `gh auth token --user muni-graneros`, se mantendrá solo en memoria y nunca se imprimirá.
- No hay un archivo versionado dedicado de crítica o revisión anterior pendiente de corregir.

## Patrones de diseño (Refactoring Guru)

**No**. Son validaciones de entrada y un filtro defensivo de datos; introducir un patrón añadiría estructura sin resolver una variación real de comportamiento.

## Tarea 1: Endurecer la lectura de enteros

Archivos:

- Modificar `src/Support/VariableDeEntorno.php`.
- Modificar `config/privacidad.php`.
- Crear `tests/Support/VariableDeEntornoTest.php`.
- Ampliar `tests/Privacidad/ConfigEnvVaciaTest.php`.

Qué cambiar:

1. Reemplazar la lógica de `entero()` por este contrato exacto:

   - Aceptar valores `int`.
   - Aceptar únicamente cadenas que coincidan con `/\A-?[0-9]+\z/D`.
   - Rechazar booleanos, floats, arrays, `null`, texto, decimales, notación científica y cadenas con espacios alrededor.
   - Lo rechazado devuelve `$porOmision`.
   - No usar `is_numeric()` ni conversión previa a string para valores no string.

   Fragmento crítico:

   ```php
   if (is_int($valor)) {
       return $valor;
   }

   if (! is_string($valor) || preg_match('/\A-?[0-9]+\z/D', $valor) !== 1) {
       return $porOmision;
   }

   return (int) $valor;
   ```

2. Agregar:

   ```php
   public static function enteroPositivo(mixed $valor, int $porOmision): int
   {
       $entero = self::entero($valor, $porOmision);

       return $entero < 1 ? $porOmision : $entero;
   }
   ```

3. En `config/privacidad.php:128,137`, usar `enteroPositivo()` para:

   - `retencion.lote`, con omisión `100`.
   - `retencion.candado_segundos`, con omisión `21600`.

   No cambiar los plazos legales de respuesta ni notificación.

Test nuevo completo, crear como `tests/Support/VariableDeEntornoTest.php`:

```php
<?php

declare(strict_types=1);

use Muni\Shared\Support\VariableDeEntorno;

it('acepta enteros reales y cadenas escritas exactamente como enteros', function () {
    expect(VariableDeEntorno::entero(-7, 41))->toBe(-7)
        ->and(VariableDeEntorno::entero('0', 41))->toBe(0)
        ->and(VariableDeEntorno::entero('007', 41))->toBe(7)
        ->and(VariableDeEntorno::entero('-12', 41))->toBe(-12);
});

it('rechaza booleanos, decimales, texto y formatos no exactos', function () {
    foreach ([true, false, 1.5, '1.5', '1e2', 'texto', '', ' ', ' 7 ', null, []] as $valor) {
        expect(VariableDeEntorno::entero($valor, 41))
            ->toBe(41, 'valor='.var_export($valor, true));
    }
});

it('enteroPositivo devuelve la omisión para valores menores que uno', function () {
    foreach ([true, false, 0, -1, '0', '-1', '1.5', 'texto', null] as $valor) {
        expect(VariableDeEntorno::enteroPositivo($valor, 41))
            ->toBe(41, 'valor='.var_export($valor, true));
    }

    expect(VariableDeEntorno::enteroPositivo(1, 41))->toBe(1)
        ->and(VariableDeEntorno::enteroPositivo('007', 41))->toBe(7);
});
```

Ampliar `tests/Privacidad/ConfigEnvVaciaTest.php` con una prueba que verifique que `PRIVACIDAD_RETENCION_LOTE` y `PRIVACIDAD_RETENCION_CANDADO_SEGUNDOS` devuelven sus omisiones para `'0'`, `'-1'`, `'1.5'` y `'texto'`.

TDD:

1. Crear primero el test.
2. Ejecutar:

   ```bash
   verificar.sh --rojo
   ```

   Salida esperada: código distinto de cero y fallos en los tests nuevos; `true`/decimal deben demostrar que la implementación actual devuelve un valor distinto de la omisión.
3. Implementar el cambio.
4. Verificar:

   ```bash
   ./vendor/bin/pest tests/Support/VariableDeEntornoTest.php tests/Privacidad/ConfigEnvVaciaTest.php
   ```

   Salida esperada: todos los tests indicados pasan, sin fallos ni skips nuevos.
5. Verificar estilo y análisis:

   ```bash
   ./vendor/bin/pint --test
   ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
   ```

Criterios de aceptación:

- `entero(true, 41)`, `entero(1.5, 41)` y `entero('1.5', 41)` devuelven `41`.
- `entero('007', 41)` devuelve `7`.
- `enteroPositivo(0, 41)` y `enteroPositivo('-1', 41)` devuelven `41`.
- Los valores positivos válidos de lote y candado permanecen iguales.
- Cero, negativos y decimales en esas dos variables usan las omisiones configuradas.
- No se modifica `interruptor()`, `lista()` ni el comportamiento de los demás valores de configuración.

## Tarea 2: Omitir y avisar finalidades con plazo inválido

Archivos:

- Modificar `src/Privacidad/AplicarRetencion.php`.
- Modificar `src/Privacidad/Console/AplicarRetencionCommand.php`.
- Modificar `tests/Privacidad/RetencionTest.php`.
- Modificar `tests/Privacidad/RetencionPorFinalidadTest.php` solo si se agrega cobertura de mezcla entre finalidades válidas e inválidas.

Qué cambiar:

1. En `AplicarRetencion::ejecutar()`, reemplazar:

   ```php
   ->whereNotNull('plazo_retencion_meses')
   ```

   por:

   ```php
   ->where('plazo_retencion_meses', '>', 0)
   ```

   Esto excluye `NULL`, cero y negativos antes de llamar a `ResuelveTitularesVencidos`.

2. Mantener la intersección y la evidencia únicamente con las finalidades válidas. No modificar migraciones ni convertir la columna unsigned en signed.

3. En `AplicarRetencionCommand`, agregar `avisarSiHayPlazosInvalidos()` y llamarlo al inicio de `correr()`, antes de ejecutar el servicio. Debe consultar finalidades activas del sistema cuyo plazo sea `NULL` o `<= 0`, y emitir exactamente un aviso con sus códigos y valores.

   Mensaje mínimo obligatorio:

   ```text
   Se omitieron finalidades con plazo_retencion_meses inválido (debe ser un entero mayor que cero)
   ```

   El aviso debe incluir que no se tocaron los titulares de esas finalidades.

4. En `avisarSiNoHayNadaQueRevisar()`, contar solo finalidades con:

   ```php
   ->where('plazo_retencion_meses', '>', 0)
   ```

   Mantener el texto existente como prefijo para no romper consumidores, ampliándolo a “plazo de retención válido”.

Test completo para agregar a `tests/Privacidad/RetencionTest.php`:

```php
it('omite una finalidad con plazo cero y avisa sin tocar titulares', function () {
    $this->finalidad->update(['plazo_retencion_meses' => 0]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});

it('omite una finalidad con plazo nulo y avisa sin tocar titulares', function () {
    $this->finalidad->update(['plazo_retencion_meses' => null]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});

it('omite una finalidad con plazo negativo y avisa sin tocar titulares', function () {
    if (\Muni\Shared\Tests\TestCase::hayMariaDb()) {
        $this->markTestSkipped('La columna unsigned no permite insertar negativos en MariaDB.');
    }

    $this->finalidad->update(['plazo_retencion_meses' => -1]);

    $this->artisan('privacidad:aplicar-retencion --ejecutar')
        ->expectsOutputToContain('plazo_retencion_meses inválido')
        ->expectsOutputToContain('atencion')
        ->expectsOutputToContain('no se tocaron sus titulares')
        ->assertSuccessful();

    expect($this->vencida->refresh()->nombre)->toBe('Rocío Paredes')
        ->and($this->vencida->diagnostico)->toBe('dato sensible de salud')
        ->and(EntradaBitacora::count())->toBe(0);
});
```

Agregar además un caso en `RetencionPorFinalidadTest.php` donde exista una finalidad válida y otra con plazo cero; debe comprobar que:

- La finalidad inválida no aparece en `ResumenDeRetencion::$finalidades`.
- El titular vencido solo por la finalidad válida no se anonimiza por causa de la inválida.
- El comando emite el aviso aunque sí exista una finalidad válida.

TDD:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de cero y fallo porque el código actual procesa el plazo cero/negativo o no imprime el aviso.

Después del arreglo:

```bash
./vendor/bin/pest tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php
```

Salida esperada: todos los tests seleccionados pasan; el único skip permitido es el caso de plazo negativo al usar MariaDB.

Criterios de aceptación:

- `NULL`, `0` y valores negativos nunca llegan al resolvedor.
- Ninguno de esos plazos produce `purgarDatosSensibles()`, `anonimizar()`, evidencia ni desvinculación.
- El aviso aparece con `--ejecutar` y sin `--ejecutar`.
- Una finalidad inválida no altera la intersección de finalidades válidas.
- Las finalidades válidas conservan exactamente el comportamiento actual.
- No se modifican `Finalidad`, migraciones, `Supresiones` ni el contrato del resolvedor.

## Tarea 3: Verificación reproducible sin `vendor/`

Archivos a crear o modificar: ninguno.

Si `vendor/` continúa ausente, ejecutar Pest en una copia temporal del repo dentro de un contenedor. El token no debe aparecer en argumentos, logs ni salida:

```bash
set -euo pipefail
REPO_TEMP="$(mktemp -d)"
trap 'rm -rf "$REPO_TEMP"' EXIT
cp -a --exclude=.git . "$REPO_TEMP/"

gh auth token --user muni-graneros |
docker run --rm -i \
  -v "$REPO_TEMP":/app \
  -w /app \
  composer:2 \
  sh -eu -c '
    IFS= read -r GH_TOKEN
    export GH_TOKEN
    export COMPOSER_AUTH="$(php -r '\''echo json_encode(["github-oauth" => ["github.com" => getenv("GH_TOKEN")]], JSON_THROW_ON_ERROR);'\'')"
    unset GH_TOKEN
    composer install --no-progress --prefer-dist
    ./vendor/bin/pest tests/Support/VariableDeEntornoTest.php tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php
  '
```

Salida esperada:

```text
PASS
```

y código de salida `0`. No usar `set -x`, `echo` sobre `COMPOSER_AUTH` ni imprimir el resultado de `gh auth token`.

Verificación final en un entorno con Composer instalado:

```bash
composer test
composer test:mariadb
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
composer audit --no-dev --format=plain
```

Commits sugeridos, en español y Conventional Commits:

```text
fix(config): endurece la lectura de enteros de entorno
fix(privacidad): omite plazos de retención inválidos
```

## Fuera de alcance

- Publicar una nueva versión, modificar tags o `CHANGELOG.md`.
- Cambiar migraciones o el tipo `unsignedInteger`.
- Alterar `Finalidad::validarInvariantes()`.
- Cambiar la semántica de `interruptor()`, `lista()` o de los plazos legales.
- Modificar `Supresiones`, ARCOP, bitácora, maestro de personas o propagación.
- Añadir patrones de diseño, nuevas dependencias o nuevos comandos.
- Leer o modificar `.env`, llaves, certificados, tokens, `auth.json` o archivos sops.
- Ejecutar `git commit`, `git push`, `git merge` o publicar artefactos.

PLAN_LISTO
