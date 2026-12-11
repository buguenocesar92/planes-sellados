## Diagnóstico

- El repo está limpio en `bugfix/claude-tope-diario-20261121`; no hay archivo de crítica/revisión anterior detectable.
- No existe `vendor/`; la ejecución oficial es `make check`, definido en [Makefile:7-18](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/Makefile:7), y CI usa PHP 8.4, `composer install`, Pint, PHPStan y Pest en [.github/workflows/ci.yml:31-78](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/.github/workflows/ci.yml:31).
- Solo `MFA_TOPE_DIARIO` y `MFA_FALLOS_POR_CODIGO` se leen actualmente desde entorno; vigencias, ventanas y expiraciones siguen literales en [config/muni-mfa.php:87-108](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/config/muni-mfa.php:87).
- `VariableDeEntorno::entero()` convierte `0` y negativos a `1`, y rechaza booleanos únicamente por no ser strings, en [src/Support/VariableDeEntorno.php:38-54](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/VariableDeEntorno.php:38).
- El test viejo fija genéricamente que `0` termina en `1`, aunque el requisito solo conserva esa semántica para `MFA_TOPE_DIARIO`, en [tests/Feature/TopesPorVariableDeEntornoTest.php:49-54](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/TopesPorVariableDeEntornoTest.php:49).
- Los consumidores ya tienen valores de seguridad de respaldo (`max(1)`), por ejemplo [src/Support/CodigoPendiente.php:68-112](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/CodigoPendiente.php:68) y [src/Livewire/VerificarMfa.php:626-633](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Livewire/VerificarMfa.php:626). No deben modificarse: la normalización debe ocurrir al cargar la configuración.
- Se resolverá la aparente excepción del requisito así: `MFA_TOPE_DIARIO=0` produce exactamente `1`; los demás valores numéricos de entorno con `0`, vacío o `true` vuelven al valor por omisión.

## Patrones de diseño (Refactoring Guru)

**No**. Es parsing y normalización determinista de configuración; introducir un patrón añadiría abstracción sin intercambiar algoritmos, crear familias de objetos ni variar el flujo MFA.

## Preparación de pruebas

`vendor/` no está presente. Antes de ejecutar Pest, preparar un contenedor desechable con las versiones reales de `composer.json` y las versiones de los hermanos declaradas en CI. No imprimir el token ni `COMPOSER_AUTH`.

```bash
export COMPOSER_AUTH="$(gh auth token --user muni-graneros | jq -cn --arg token "$(gh auth token --user muni-graneros)" '{"github-oauth":{"github.com":$token}}')"

docker run --rm \
  -e COMPOSER_AUTH \
  -e XDEBUG_MODE=off \
  -v "$PWD":/app \
  -w /app \
  php:8.4-cli bash -lc '
    set -euo pipefail
    apt-get update -qq
    apt-get install -yqq git unzip libsqlite3-dev
    docker-php-ext-install -j2 pdo_sqlite
    php -r "copy(\"https://getcomposer.org/installer\", \"/tmp/composer-setup.php\");"
    php /tmp/composer-setup.php --quiet --install-dir=/usr/local/bin --filename=composer
    token="$(php -r '\''$a=json_decode(getenv("COMPOSER_AUTH"), true); echo $a["github-oauth"]["github.com"];'\'' )"
    auth="basic $(printf "x-access-token:%s" "$token" | base64 -w0)"
    git -c http.extraheader="AUTHORIZATION: $auth" clone --quiet --depth 1 --branch v0.22.1 https://github.com/muni-graneros/laravel-muni-ui.git ../laravel-muni-ui
    git -c http.extraheader="AUTHORIZATION: $auth" clone --quiet --depth 1 --branch v1.23.1 https://github.com/muni-graneros/laravel-muni-shared.git ../laravel-muni-shared
    unset token auth
    composer install --no-progress --prefer-dist
  '
unset COMPOSER_AUTH
```

Salida esperada: `composer install` termina con código `0` y `Generating autoload files`; no aparece ningún valor de credencial.

## Tarea 1: Fijar el contrato numérico con tests TDD

Archivos a modificar:

- [tests/Unit/VariableDeEntornoTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Unit/VariableDeEntornoTest.php)
- [tests/Feature/TopesPorVariableDeEntornoTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/TopesPorVariableDeEntornoTest.php)
- [tests/Feature/DocumentacionTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/DocumentacionTest.php)

Qué cambiar:

1. Reemplazar el test unitario que actualmente espera `0 => 1` para `VariableDeEntorno::entero()`. El parser genérico debe esperar el valor por omisión para `0`, negativos, vacío, `false`, `true`, espacios y valores no numéricos.

2. Añadir este test completo:

```php
it('el tope diario conserva un intento cuando el entorno vale cero', function (): void {
    expect(VariableDeEntorno::enteroConCeroComoUno('0', 30))->toBe(1)
        ->and(VariableDeEntorno::enteroConCeroComoUno(0, 30))->toBe(1)
        ->and(VariableDeEntorno::enteroConCeroComoUno(true, 30))->toBe(30);
});
```

3. Reemplazar el test viejo de [TopesPorVariableDeEntornoTest.php:49] por este test, explicando la excepción:

```php
it('MFA_TOPE_DIARIO=0 deja exactamente un intento diario, no desactiva el tope', function (): void {
    $config = configuracionConEntorno(['MFA_TOPE_DIARIO' => '0']);

    expect($config['intentos_por_dia']['maximo'])->toBe(1);
})->group('seguridad');
```

4. Añadir este test completo para todos los nuevos nombres de entorno:

```php
it('lee desde entorno todos los parámetros numéricos con valores válidos', function (): void {
    $config = configuracionConEntorno([
        'MFA_VIGENCIA_MINUTOS' => '11',
        'MFA_INTENTOS_POR_MINUTO' => '7',
        'MFA_TOPE_DIARIO' => '12',
        'MFA_TOPE_DIARIO_SEGUNDOS' => '86401',
        'MFA_FALLOS_POR_CODIGO' => '4',
        'MFA_REENVIOS_MAXIMO' => '6',
        'MFA_REENVIOS_SEGUNDOS' => '301',
        'MFA_ENVIOS_POR_VENTANA_MAXIMO' => '8',
        'MFA_ENVIOS_POR_VENTANA_SEGUNDOS' => '1801',
        'MFA_RESCATE_VIGENCIA_MINUTOS' => '6',
        'MFA_RESCATE_FALLOS' => '2',
    ]);

    expect($config['vigencia_minutos'])->toBe(11)
        ->and($config['intentos_por_minuto'])->toBe(7)
        ->and($config['intentos_por_dia'])->toBe([
            'maximo' => 12,
            'segundos' => 86401,
        ])
        ->and($config['fallos_por_codigo'])->toBe(4)
        ->and($config['reenvios'])->toBe([
            'maximo' => 6,
            'segundos' => 301,
        ])
        ->and($config['envios_por_ventana'])->toBe([
            'maximo' => 8,
            'segundos' => 1801,
        ])
        ->and($config['rescate'])->toBe([
            'vigencia_minutos' => 6,
            'fallos' => 2,
        ]);
})->group('seguridad');
```

5. Añadir este test completo para `0`, vacío y `true`. La única excepción es el tope diario con `0`, cubierto por el test anterior:

```php
it('usa el valor por omisión para ceros, vacíos y true en los demás numéricos', function (string $valor): void {
    $config = configuracionConEntorno([
        'MFA_VIGENCIA_MINUTOS' => $valor,
        'MFA_INTENTOS_POR_MINUTO' => $valor,
        'MFA_TOPE_DIARIO_SEGUNDOS' => $valor,
        'MFA_FALLOS_POR_CODIGO' => $valor,
        'MFA_REENVIOS_MAXIMO' => $valor,
        'MFA_REENVIOS_SEGUNDOS' => $valor,
        'MFA_ENVIOS_POR_VENTANA_MAXIMO' => $valor,
        'MFA_ENVIOS_POR_VENTANA_SEGUNDOS' => $valor,
        'MFA_RESCATE_VIGENCIA_MINUTOS' => $valor,
        'MFA_RESCATE_FALLOS' => $valor,
    ]);

    expect($config['vigencia_minutos'])->toBe(10)
        ->and($config['intentos_por_minuto'])->toBe(5)
        ->and($config['intentos_por_dia']['segundos'])->toBe(86400)
        ->and($config['fallos_por_codigo'])->toBe(5)
        ->and($config['reenvios'])->toBe([
            'maximo' => 3,
            'segundos' => 300,
        ])
        ->and($config['envios_por_ventana'])->toBe([
            'maximo' => 5,
            'segundos' => 1800,
        ])
        ->and($config['rescate'])->toBe([
            'vigencia_minutos' => 10,
            'fallos' => 3,
        ]);
})->with(['0', '', 'true'])->group('seguridad');
```

6. En `DocumentacionTest.php`, comprobar que `README.md` menciona todos los nombres `MFA_*` nuevos.

Verificación TDD, antes de implementar:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de `0`, con fallos en los tests nuevos por valores literales no leídos desde entorno y por `entero('0', 30)` conservando el comportamiento anterior.

Criterios de aceptación:

- Los tests nuevos fallan antes de modificar producción.
- El test de `MFA_TOPE_DIARIO=0` exige explícitamente `1`.
- Los tests no contienen secretos ni imprimen valores de entorno.
- El test viejo ya no afirma que todo entero inválido se convierte en `1`.

## Tarea 2: Normalizar configuración numérica sin modificar flujos MFA

Archivos exactos a modificar:

- [src/Support/VariableDeEntorno.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/VariableDeEntorno.php)
- [config/muni-mfa.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/config/muni-mfa.php)
- [README.md](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/README.md)

Qué cambiar:

1. En `VariableDeEntorno`, mantener la firma pública de `interruptor()`.

2. Cambiar `entero()` para que solo acepte enteros positivos representados como entero o string decimal. `0`, negativos, vacío, espacios, floats, arrays, `true` y `false` deben devolver `max(1, $porOmision)`.

   Contrato exacto:

```php
public static function entero(mixed $valor, int $porOmision): int
```

   Regex exacta para strings válidos:

```text
/^\s*[1-9]\d*\s*$/D
```

3. Añadir:

```php
public static function enteroConCeroComoUno(mixed $valor, int $porOmision): int
```

   Esta función debe devolver `1` solo para `0`, `'0'`, `'00'` o sus variantes con espacios; para cualquier otro valor inválido debe delegar en `entero()`. Así `true` vuelve al valor por omisión y no se convierte en `1`.

4. Sustituir el bloque numérico de `config/muni-mfa.php` por este contrato de variables:

| Configuración | Variable | Omisión |
|---|---|---:|
| `vigencia_minutos` | `MFA_VIGENCIA_MINUTOS` | `10` |
| `intentos_por_minuto` | `MFA_INTENTOS_POR_MINUTO` | `5` |
| `intentos_por_dia.maximo` | `MFA_TOPE_DIARIO` | `30`; `0` explícito → `1` |
| `intentos_por_dia.segundos` | `MFA_TOPE_DIARIO_SEGUNDOS` | `86400` |
| `fallos_por_codigo` | `MFA_FALLOS_POR_CODIGO` | `5` |
| `reenvios.maximo` | `MFA_REENVIOS_MAXIMO` | `3` |
| `reenvios.segundos` | `MFA_REENVIOS_SEGUNDOS` | `300` |
| `envios_por_ventana.maximo` | `MFA_ENVIOS_POR_VENTANA_MAXIMO` | `5` |
| `envios_por_ventana.segundos` | `MFA_ENVIOS_POR_VENTANA_SEGUNDOS` | `1800` |
| `rescate.vigencia_minutos` | `MFA_RESCATE_VIGENCIA_MINUTOS` | `10` |
| `rescate.fallos` | `MFA_RESCATE_FALLOS` | `3` |

Fragmento crítico esperado:

```php
'vigencia_minutos' => VariableDeEntorno::entero(env('MFA_VIGENCIA_MINUTOS'), 10),

'intentos_por_minuto' => VariableDeEntorno::entero(env('MFA_INTENTOS_POR_MINUTO'), 5),

'intentos_por_dia' => [
    'maximo' => VariableDeEntorno::enteroConCeroComoUno(env('MFA_TOPE_DIARIO'), 30),
    'segundos' => VariableDeEntorno::entero(env('MFA_TOPE_DIARIO_SEGUNDOS'), 86400),
],

'fallos_por_codigo' => VariableDeEntorno::entero(env('MFA_FALLOS_POR_CODIGO'), 5),

'reenvios' => [
    'maximo' => VariableDeEntorno::entero(env('MFA_REENVIOS_MAXIMO'), 3),
    'segundos' => VariableDeEntorno::entero(env('MFA_REENVIOS_SEGUNDOS'), 300),
],

'envios_por_ventana' => [
    'maximo' => VariableDeEntorno::entero(env('MFA_ENVIOS_POR_VENTANA_MAXIMO'), 5),
    'segundos' => VariableDeEntorno::entero(env('MFA_ENVIOS_POR_VENTANA_SEGUNDOS'), 1800),
],

'rescate' => [
    'vigencia_minutos' => VariableDeEntorno::entero(env('MFA_RESCATE_VIGENCIA_MINUTOS'), 10),
    'fallos' => VariableDeEntorno::entero(env('MFA_RESCATE_FALLOS'), 3),
],
```

5. Actualizar la tabla de configuración del README para documentar las variables y la excepción exacta de `MFA_TOPE_DIARIO=0`.

6. No modificar `VerificarMfa`, `DesafioMfa`, `CodigoPendiente`, `CodigoDeAcceso`, middleware, canales MFA, migraciones ni contratos. Los overrides de `config()->set()` en tests existentes deben conservar su comportamiento actual.

Verificación:

```bash
XDEBUG_MODE=off ./vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Feature/TopesPorVariableDeEntornoTest.php tests/Feature/DocumentacionTest.php
make check
```

Salida esperada:

```text
PASS
Tests: ... passed
```

y `make check` termina con código `0` después de Pint, PHPStan y Pest.

Criterios de aceptación:

- Valores válidos se reflejan exactamente en la configuración.
- `MFA_TOPE_DIARIO=0` produce `intentos_por_dia.maximo === 1`.
- Para todos los demás parámetros numéricos, `0`, vacío y `true` producen el valor por omisión.
- `MFA_ENABLED` continúa usando `interruptor()`; una variable vacía no apaga MFA.
- No cambia ningún flujo de verificación ni se agrega una exención.
- El diff total permanece por debajo de 20 KB.
- Si se crea commit, usar Conventional Commits en español, por ejemplo:

```text
fix(mfa): normaliza enteros de configuración sin apagar el segundo factor
```

## Fuera de alcance

- Publicar versión, modificar tags, `CHANGELOG.md` o hacer releases.
- Cambiar `composer.json`, dependencias, PHP/Laravel/Livewire/Pest o CI.
- Cambiar la lógica de topes, Redis, cerrojos, auditoría o conteo diario.
- Cambiar el flujo de correo, passkey, TOTP, recuperación o rescate.
- Modificar migraciones, SQL, vistas, JavaScript, middleware o rutas.
- Leer, copiar, imprimir o alterar `.env`, tokens, contraseñas, certificados, llaves o archivos de credenciales.
- Añadir documentación de secretos o valores concretos de `COMPOSER_AUTH`.

PLAN_LISTO
## Diagnóstico

- El repo está limpio en `bugfix/claude-tope-diario-20261121`; no hay archivo de crítica/revisión anterior detectable.
- No existe `vendor/`; la ejecución oficial es `make check`, definido en [Makefile:7-18](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/Makefile:7), y CI usa PHP 8.4, `composer install`, Pint, PHPStan y Pest en [.github/workflows/ci.yml:31-78](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/.github/workflows/ci.yml:31).
- Solo `MFA_TOPE_DIARIO` y `MFA_FALLOS_POR_CODIGO` se leen actualmente desde entorno; vigencias, ventanas y expiraciones siguen literales en [config/muni-mfa.php:87-108](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/config/muni-mfa.php:87).
- `VariableDeEntorno::entero()` convierte `0` y negativos a `1`, y rechaza booleanos únicamente por no ser strings, en [src/Support/VariableDeEntorno.php:38-54](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/VariableDeEntorno.php:38).
- El test viejo fija genéricamente que `0` termina en `1`, aunque el requisito solo conserva esa semántica para `MFA_TOPE_DIARIO`, en [tests/Feature/TopesPorVariableDeEntornoTest.php:49-54](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/TopesPorVariableDeEntornoTest.php:49).
- Los consumidores ya tienen valores de seguridad de respaldo (`max(1)`), por ejemplo [src/Support/CodigoPendiente.php:68-112](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/CodigoPendiente.php:68) y [src/Livewire/VerificarMfa.php:626-633](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Livewire/VerificarMfa.php:626). No deben modificarse: la normalización debe ocurrir al cargar la configuración.
- Se resolverá la aparente excepción del requisito así: `MFA_TOPE_DIARIO=0` produce exactamente `1`; los demás valores numéricos de entorno con `0`, vacío o `true` vuelven al valor por omisión.

## Patrones de diseño (Refactoring Guru)

**No**. Es parsing y normalización determinista de configuración; introducir un patrón añadiría abstracción sin intercambiar algoritmos, crear familias de objetos ni variar el flujo MFA.

## Preparación de pruebas

`vendor/` no está presente. Antes de ejecutar Pest, preparar un contenedor desechable con las versiones reales de `composer.json` y las versiones de los hermanos declaradas en CI. No imprimir el token ni `COMPOSER_AUTH`.

```bash
export COMPOSER_AUTH="$(gh auth token --user muni-graneros | jq -cn --arg token "$(gh auth token --user muni-graneros)" '{"github-oauth":{"github.com":$token}}')"

docker run --rm \
  -e COMPOSER_AUTH \
  -e XDEBUG_MODE=off \
  -v "$PWD":/app \
  -w /app \
  php:8.4-cli bash -lc '
    set -euo pipefail
    apt-get update -qq
    apt-get install -yqq git unzip libsqlite3-dev
    docker-php-ext-install -j2 pdo_sqlite
    php -r "copy(\"https://getcomposer.org/installer\", \"/tmp/composer-setup.php\");"
    php /tmp/composer-setup.php --quiet --install-dir=/usr/local/bin --filename=composer
    token="$(php -r '\''$a=json_decode(getenv("COMPOSER_AUTH"), true); echo $a["github-oauth"]["github.com"];'\'' )"
    auth="basic $(printf "x-access-token:%s" "$token" | base64 -w0)"
    git -c http.extraheader="AUTHORIZATION: $auth" clone --quiet --depth 1 --branch v0.22.1 https://github.com/muni-graneros/laravel-muni-ui.git ../laravel-muni-ui
    git -c http.extraheader="AUTHORIZATION: $auth" clone --quiet --depth 1 --branch v1.23.1 https://github.com/muni-graneros/laravel-muni-shared.git ../laravel-muni-shared
    unset token auth
    composer install --no-progress --prefer-dist
  '
unset COMPOSER_AUTH
```

Salida esperada: `composer install` termina con código `0` y `Generating autoload files`; no aparece ningún valor de credencial.

## Tarea 1: Fijar el contrato numérico con tests TDD

Archivos a modificar:

- [tests/Unit/VariableDeEntornoTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Unit/VariableDeEntornoTest.php)
- [tests/Feature/TopesPorVariableDeEntornoTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/TopesPorVariableDeEntornoTest.php)
- [tests/Feature/DocumentacionTest.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/tests/Feature/DocumentacionTest.php)

Qué cambiar:

1. Reemplazar el test unitario que actualmente espera `0 => 1` para `VariableDeEntorno::entero()`. El parser genérico debe esperar el valor por omisión para `0`, negativos, vacío, `false`, `true`, espacios y valores no numéricos.

2. Añadir este test completo:

```php
it('el tope diario conserva un intento cuando el entorno vale cero', function (): void {
    expect(VariableDeEntorno::enteroConCeroComoUno('0', 30))->toBe(1)
        ->and(VariableDeEntorno::enteroConCeroComoUno(0, 30))->toBe(1)
        ->and(VariableDeEntorno::enteroConCeroComoUno(true, 30))->toBe(30);
});
```

3. Reemplazar el test viejo de [TopesPorVariableDeEntornoTest.php:49] por este test, explicando la excepción:

```php
it('MFA_TOPE_DIARIO=0 deja exactamente un intento diario, no desactiva el tope', function (): void {
    $config = configuracionConEntorno(['MFA_TOPE_DIARIO' => '0']);

    expect($config['intentos_por_dia']['maximo'])->toBe(1);
})->group('seguridad');
```

4. Añadir este test completo para todos los nuevos nombres de entorno:

```php
it('lee desde entorno todos los parámetros numéricos con valores válidos', function (): void {
    $config = configuracionConEntorno([
        'MFA_VIGENCIA_MINUTOS' => '11',
        'MFA_INTENTOS_POR_MINUTO' => '7',
        'MFA_TOPE_DIARIO' => '12',
        'MFA_TOPE_DIARIO_SEGUNDOS' => '86401',
        'MFA_FALLOS_POR_CODIGO' => '4',
        'MFA_REENVIOS_MAXIMO' => '6',
        'MFA_REENVIOS_SEGUNDOS' => '301',
        'MFA_ENVIOS_POR_VENTANA_MAXIMO' => '8',
        'MFA_ENVIOS_POR_VENTANA_SEGUNDOS' => '1801',
        'MFA_RESCATE_VIGENCIA_MINUTOS' => '6',
        'MFA_RESCATE_FALLOS' => '2',
    ]);

    expect($config['vigencia_minutos'])->toBe(11)
        ->and($config['intentos_por_minuto'])->toBe(7)
        ->and($config['intentos_por_dia'])->toBe([
            'maximo' => 12,
            'segundos' => 86401,
        ])
        ->and($config['fallos_por_codigo'])->toBe(4)
        ->and($config['reenvios'])->toBe([
            'maximo' => 6,
            'segundos' => 301,
        ])
        ->and($config['envios_por_ventana'])->toBe([
            'maximo' => 8,
            'segundos' => 1801,
        ])
        ->and($config['rescate'])->toBe([
            'vigencia_minutos' => 6,
            'fallos' => 2,
        ]);
})->group('seguridad');
```

5. Añadir este test completo para `0`, vacío y `true`. La única excepción es el tope diario con `0`, cubierto por el test anterior:

```php
it('usa el valor por omisión para ceros, vacíos y true en los demás numéricos', function (string $valor): void {
    $config = configuracionConEntorno([
        'MFA_VIGENCIA_MINUTOS' => $valor,
        'MFA_INTENTOS_POR_MINUTO' => $valor,
        'MFA_TOPE_DIARIO_SEGUNDOS' => $valor,
        'MFA_FALLOS_POR_CODIGO' => $valor,
        'MFA_REENVIOS_MAXIMO' => $valor,
        'MFA_REENVIOS_SEGUNDOS' => $valor,
        'MFA_ENVIOS_POR_VENTANA_MAXIMO' => $valor,
        'MFA_ENVIOS_POR_VENTANA_SEGUNDOS' => $valor,
        'MFA_RESCATE_VIGENCIA_MINUTOS' => $valor,
        'MFA_RESCATE_FALLOS' => $valor,
    ]);

    expect($config['vigencia_minutos'])->toBe(10)
        ->and($config['intentos_por_minuto'])->toBe(5)
        ->and($config['intentos_por_dia']['segundos'])->toBe(86400)
        ->and($config['fallos_por_codigo'])->toBe(5)
        ->and($config['reenvios'])->toBe([
            'maximo' => 3,
            'segundos' => 300,
        ])
        ->and($config['envios_por_ventana'])->toBe([
            'maximo' => 5,
            'segundos' => 1800,
        ])
        ->and($config['rescate'])->toBe([
            'vigencia_minutos' => 10,
            'fallos' => 3,
        ]);
})->with(['0', '', 'true'])->group('seguridad');
```

6. En `DocumentacionTest.php`, comprobar que `README.md` menciona todos los nombres `MFA_*` nuevos.

Verificación TDD, antes de implementar:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de `0`, con fallos en los tests nuevos por valores literales no leídos desde entorno y por `entero('0', 30)` conservando el comportamiento anterior.

Criterios de aceptación:

- Los tests nuevos fallan antes de modificar producción.
- El test de `MFA_TOPE_DIARIO=0` exige explícitamente `1`.
- Los tests no contienen secretos ni imprimen valores de entorno.
- El test viejo ya no afirma que todo entero inválido se convierte en `1`.

## Tarea 2: Normalizar configuración numérica sin modificar flujos MFA

Archivos exactos a modificar:

- [src/Support/VariableDeEntorno.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/src/Support/VariableDeEntorno.php)
- [config/muni-mfa.php](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/config/muni-mfa.php)
- [README.md](/tmp/ai-worktrees/laravel-muni-mfa-claude-tope-diario/README.md)

Qué cambiar:

1. En `VariableDeEntorno`, mantener la firma pública de `interruptor()`.

2. Cambiar `entero()` para que solo acepte enteros positivos representados como entero o string decimal. `0`, negativos, vacío, espacios, floats, arrays, `true` y `false` deben devolver `max(1, $porOmision)`.

   Contrato exacto:

```php
public static function entero(mixed $valor, int $porOmision): int
```

   Regex exacta para strings válidos:

```text
/^\s*[1-9]\d*\s*$/D
```

3. Añadir:

```php
public static function enteroConCeroComoUno(mixed $valor, int $porOmision): int
```

   Esta función debe devolver `1` solo para `0`, `'0'`, `'00'` o sus variantes con espacios; para cualquier otro valor inválido debe delegar en `entero()`. Así `true` vuelve al valor por omisión y no se convierte en `1`.

4. Sustituir el bloque numérico de `config/muni-mfa.php` por este contrato de variables:

| Configuración | Variable | Omisión |
|---|---|---:|
| `vigencia_minutos` | `MFA_VIGENCIA_MINUTOS` | `10` |
| `intentos_por_minuto` | `MFA_INTENTOS_POR_MINUTO` | `5` |
| `intentos_por_dia.maximo` | `MFA_TOPE_DIARIO` | `30`; `0` explícito → `1` |
| `intentos_por_dia.segundos` | `MFA_TOPE_DIARIO_SEGUNDOS` | `86400` |
| `fallos_por_codigo` | `MFA_FALLOS_POR_CODIGO` | `5` |
| `reenvios.maximo` | `MFA_REENVIOS_MAXIMO` | `3` |
| `reenvios.segundos` | `MFA_REENVIOS_SEGUNDOS` | `300` |
| `envios_por_ventana.maximo` | `MFA_ENVIOS_POR_VENTANA_MAXIMO` | `5` |
| `envios_por_ventana.segundos` | `MFA_ENVIOS_POR_VENTANA_SEGUNDOS` | `1800` |
| `rescate.vigencia_minutos` | `MFA_RESCATE_VIGENCIA_MINUTOS` | `10` |
| `rescate.fallos` | `MFA_RESCATE_FALLOS` | `3` |

Fragmento crítico esperado:

```php
'vigencia_minutos' => VariableDeEntorno::entero(env('MFA_VIGENCIA_MINUTOS'), 10),

'intentos_por_minuto' => VariableDeEntorno::entero(env('MFA_INTENTOS_POR_MINUTO'), 5),

'intentos_por_dia' => [
    'maximo' => VariableDeEntorno::enteroConCeroComoUno(env('MFA_TOPE_DIARIO'), 30),
    'segundos' => VariableDeEntorno::entero(env('MFA_TOPE_DIARIO_SEGUNDOS'), 86400),
],

'fallos_por_codigo' => VariableDeEntorno::entero(env('MFA_FALLOS_POR_CODIGO'), 5),

'reenvios' => [
    'maximo' => VariableDeEntorno::entero(env('MFA_REENVIOS_MAXIMO'), 3),
    'segundos' => VariableDeEntorno::entero(env('MFA_REENVIOS_SEGUNDOS'), 300),
],

'envios_por_ventana' => [
    'maximo' => VariableDeEntorno::entero(env('MFA_ENVIOS_POR_VENTANA_MAXIMO'), 5),
    'segundos' => VariableDeEntorno::entero(env('MFA_ENVIOS_POR_VENTANA_SEGUNDOS'), 1800),
],

'rescate' => [
    'vigencia_minutos' => VariableDeEntorno::entero(env('MFA_RESCATE_VIGENCIA_MINUTOS'), 10),
    'fallos' => VariableDeEntorno::entero(env('MFA_RESCATE_FALLOS'), 3),
],
```

5. Actualizar la tabla de configuración del README para documentar las variables y la excepción exacta de `MFA_TOPE_DIARIO=0`.

6. No modificar `VerificarMfa`, `DesafioMfa`, `CodigoPendiente`, `CodigoDeAcceso`, middleware, canales MFA, migraciones ni contratos. Los overrides de `config()->set()` en tests existentes deben conservar su comportamiento actual.

Verificación:

```bash
XDEBUG_MODE=off ./vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Feature/TopesPorVariableDeEntornoTest.php tests/Feature/DocumentacionTest.php
make check
```

Salida esperada:

```text
PASS
Tests: ... passed
```

y `make check` termina con código `0` después de Pint, PHPStan y Pest.

Criterios de aceptación:

- Valores válidos se reflejan exactamente en la configuración.
- `MFA_TOPE_DIARIO=0` produce `intentos_por_dia.maximo === 1`.
- Para todos los demás parámetros numéricos, `0`, vacío y `true` producen el valor por omisión.
- `MFA_ENABLED` continúa usando `interruptor()`; una variable vacía no apaga MFA.
- No cambia ningún flujo de verificación ni se agrega una exención.
- El diff total permanece por debajo de 20 KB.
- Si se crea commit, usar Conventional Commits en español, por ejemplo:

```text
fix(mfa): normaliza enteros de configuración sin apagar el segundo factor
```

## Fuera de alcance

- Publicar versión, modificar tags, `CHANGELOG.md` o hacer releases.
- Cambiar `composer.json`, dependencias, PHP/Laravel/Livewire/Pest o CI.
- Cambiar la lógica de topes, Redis, cerrojos, auditoría o conteo diario.
- Cambiar el flujo de correo, passkey, TOTP, recuperación o rescate.
- Modificar migraciones, SQL, vistas, JavaScript, middleware o rutas.
- Leer, copiar, imprimir o alterar `.env`, tokens, contraseñas, certificados, llaves o archivos de credenciales.
- Añadir documentación de secretos o valores concretos de `COMPOSER_AUTH`.

PLAN_LISTO
