# Plan `mfa-upgrade-idempotente`: actualizar una base 0.2.0 a 0.3.0 con una migración de conversión

Repo `Hefesto-spa/hefesto-laravel-mfa`, worktree `/home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0`, rama
`feature/mfa-0-3-0` (PR #14). Zona sensible (migraciones, códigos de recuperación, dispositivos de confianza, ajustes
del step-up). Se construye **después** de `mfa-dueno-polimorfico-r2` (commiteado entero) y **antes** de
`mfa-integrar-develop` (orden fijado por César el 10-dic).

## Decisión de César (10-dic): opción (a)

Migración de **conversión** del esquema 0.2.0 al 0.3.0 que **descarta** los códigos de recuperación y los
dispositivos de confianza de 0.2.0: cada persona los vuelve a generar. README y CHANGELOG lo avisan. Tests: una base
0.2.0 con datos sintéticos queda en 0.3.0 válido; los datos descartados ya no están; correr la conversión dos veces es
idempotente; una instalación nueva (y una 0.3.0 ya migrada) no se ve afectada. Plan acotado, 5 rondas como máximo.

## Diagnóstico

Medido el 10-dic contra `origin/main` (0.2.0) y la rama:

| Tabla | 0.2.0 (`git show origin/main:database/migrations/2026_11_17_00000{2,4,5}_*.php.stub`) | 0.3.0 (rama) |
|---|---|---|
| `mfa_recovery_codes` | `user_id` string 191, `identifier` 16, `secret_hash`, `consumed_at` | `authenticatable_type`/`_id`, `identificador` 8, `code_hash`, `used_at` (`database/migrations/crear_codigos_mfa_recuperacion.php.stub:11-21`) |
| `mfa_trusted_devices` | `user_id`, `token_hash`, `expires_at`, `last_used_at` | no existe: 0.3.0 usa otra tabla, `mfa_dispositivos_confiables` (`crear_dispositivos_mfa_confiables.php.stub:11`, `src/Support/TrustedDevice.php:37`) |
| `mfa_settings` | `clave` string 100 único, `valor` json (0.2.0 solo escribía `step_up`, `git show origin/main:src/Filament/Pages/MfaSettings.php:36,48`) | `clave` 64 único, `habilitado` bool, `actualizado_por` (`crear_ajustes_mfa.php.stub:11-20`) |

1. Publicar `hefesto-mfa-migrations` sobre una base 0.2.0 y correr `migrate` falla: `crear_codigos_mfa_recuperacion`
   (publicada como `2026_11_04_000003_…`, `src/HefestoMfaServiceProvider.php`, arreglo de `hefesto-mfa-migrations`)
   hace `Schema::create('mfa_recovery_codes')` sin guarda y la tabla existe desde 0.2.0. `crear_ajustes_mfa`
   (etiqueta `hefesto-mfa-migracion-ajustes`, `2026_11_17_000001_…`) falla igual con `mfa_settings`.
2. Con solo `hasTable` en las `crear_*`, `migrate` saldría 0 pero las tablas quedarían con columnas de 0.2.0 y el
   código 0.3.0 fallaría al usarlas (`src/Support/CodigosDeRecuperacion.php:32-60,81` usa `code_hash`/`used_at`/
   `authenticatable_*`; `src/Support/AjustesMfa.php` lee `habilitado`). Por eso hace falta una conversión, no una guarda.
3. No hay correspondencia segura de `identifier` (16) a `identificador` (8) ni de `user_id` string a
   `authenticatable_type`/`_id`: los códigos de 0.2.0 se descartan (decisión de César). Los dispositivos de
   `mfa_trusted_devices` también. `mfa_settings` sí se convierte: `valor` JSON `true`/`false` pasa a `habilitado`.
4. **Tablas de 0.2.0** (commit del release `9c13921`, `git ls-tree 9c13921 database/migrations/`): solo
   `2026_11_17_000002_create_mfa_recovery_codes_table`, `…000004_create_mfa_trusted_devices_table` y
   `…000005_create_mfa_settings_table` (más la purga, que ya cubre `purgar_los_codigos_mfa_en_claro`). No hay
   `…000001` ni `…000003` en el release: `mfa_telegram_links` existió solo en `develop` sin etiqueta y
   `CHANGELOG.md:66-68` ya pide borrarla a mano a quien venía de ahí; el README de la Tarea 2 lo repite.
5. **Cómo escribía 0.2.0 los ajustes:** `MfaSettings::guardar` (`git show origin/main:src/Filament/Pages/MfaSettings.php:47-59`)
   hace `$settings->put($clave, $valor)` con `$despues = ['step_up' => (bool) $this->stepUp, 'correo' => true]`, y
   `MfaSettingsRepository::put` (`origin/main:src/Support/MfaSettingsRepository.php:40-46`) escribe por el modelo
   `MfaSetting`, cuyo cast es `['valor' => 'json']` (`origin/main:src/Models/MfaSetting.php:15-18`): la columna
   guarda `json_encode(true|false)`, o sea `true`/`false` en crudo. Las únicas claves que 0.2.0 escribía son
   `step_up` y `correo`; `correo` no tiene equivalente en 0.3.0 (el correo está siempre encendido,
   `src/Support/AjustesMfa.php:104-106`). Por eso la conversión conserva **solo** `step_up`.
6. El orden lo da el nombre publicado: la conversión se publica como
   `2026_11_04_000000_convertir_tablas_mfa_desde_0_2.php`, antes que `2026_11_04_000001_agregar_totp_a_users`,
   `…000002_crear_passkeys` y `…000003_crear_codigos_mfa_recuperacion`, y antes que `2026_11_17_000001_crear_ajustes_mfa`.
   Laravel corre las pendientes por nombre aunque haya otras ya corridas con fecha posterior (las `2026_11_17_*` de
   0.2.0), así que la conversión corre primero entre las nuevas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una migración de datos con detección del esquema por columnas;
  no hay variantes de algoritmo ni jerarquías nuevas.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <ruta>`, `env -C <ruta>`.
- TDD: rojo con `bash $S/verificar.sh mfa-upgrade-idempotente <N> --rojo '<cmd>'`, cambio, verde con
  `bash $S/verificar.sh mfa-upgrade-idempotente <N> '<cmd>'`. Todo lo pesado por
  `~/bin/carga-segura mfa-upgrade-idempotente -- <cmd>`.
- Commits `git -C <ruta> -c core.fsmonitor=false commit --only -- <rutas>` (archivos nuevos: antes `git -C <ruta> add -- <esas rutas>`).
  Mensajes en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`. Si un hook bloquea: `bloqueo.md` y PARAR.
- Prohibido: docker, `git stash`, `git reset`, `git checkout -- .`, `git clean`, editar `verificacion.txt` o este plan,
  push, PR, tocar archivos fuera de los nombrados. Si un test es contradictorio: `bloqueo.md` y PARAR.
- Pint y PHPStan acotado sobre los archivos tocados antes del verde de cada tarea:
  `~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pint <archivos>` y
  `~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/phpstan analyse --memory-limit=1G <archivos de src>` (los `.php.stub` no los analiza PHPStan).
- Pint **nunca** se corre sobre `tests/Fixtures/migraciones-0-2-0/` (copia literal de `origin/main`, la valida `cmp`):
  solo sobre `tests/Feature/ActualizarDesde020Test.php`, `tests/Feature/PurgaDeCodigosEnClaroTest.php`,
  `tests/Feature/DocumentacionTest.php`, `src/HefestoMfaServiceProvider.php` y los tres stubs de `database/migrations/` tocados.

## Tarea 1: la conversión 0.2.0 → 0.3.0

**Archivos:**
- Nuevos `tests/Fixtures/migraciones-0-2-0/2026_11_17_000002_create_mfa_recovery_codes_table.php.stub`,
  `…/2026_11_17_000004_create_mfa_trusted_devices_table.php.stub`, `…/2026_11_17_000005_create_mfa_settings_table.php.stub`:
  copia **literal** de `origin/main`, con
  `git -C <ruta> show origin/main:database/migrations/<nombre> > <ruta>/tests/Fixtures/migraciones-0-2-0/<nombre>` (sin editarlos).
- Nuevo `tests/Feature/ActualizarDesde020Test.php` (texto exacto abajo).
- Nuevo `database/migrations/convertir_tablas_mfa_desde_0_2.php.stub`.
- `database/migrations/crear_codigos_mfa_recuperacion.php.stub` y `database/migrations/crear_ajustes_mfa.php.stub`: guarda al principio de `up()`.
- `src/HefestoMfaServiceProvider.php`: publicar la conversión.
- `tests/Feature/PurgaDeCodigosEnClaroTest.php:29-43` (test «se publica con la etiqueta hefesto-mfa-migrations…»,
  la única lista **exacta** del grupo): solo se le agrega la entrada nueva, sin tocar otras aserciones.
  `tests/Feature/PublicacionTest.php` y `tests/Feature/PublicacionParaQuienActualizaTest.php` **no** se tocan (no
  afirman la lista exacta; solo se corren en la verificación).

**Pasos:**
1. Fixtures y test (texto exacto abajo). Rojo:
   `bash $S/verificar.sh mfa-upgrade-idempotente 1 --rojo '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php'`
   (falla: el stub de conversión no existe). Antes, comprobar que los tres fixtures se cargan con `require`:
   `bash $S/verificar.sh mfa-upgrade-idempotente 1 'grep -L "return new class" tests/Fixtures/migraciones-0-2-0/*.php.stub | (! grep .)'`
   y que el de códigos de 0.2.0 no tiene guarda `hasTable` (premisa del test de las migraciones viejas):
   `bash $S/verificar.sh mfa-upgrade-idempotente 1 '! grep -q "hasTable" tests/Fixtures/migraciones-0-2-0/2026_11_17_000002_create_mfa_recovery_codes_table.php.stub'`
   (si alguna falla: `bloqueo.md` y PARAR, sin editar los fixtures).
2. `database/migrations/convertir_tablas_mfa_desde_0_2.php.stub` (`return new class extends Migration`), `up()`:
   - **Códigos de recuperación:** si `Schema::hasTable('mfa_recovery_codes') && Schema::hasColumns('mfa_recovery_codes', ['user_id', 'identifier', 'secret_hash'])`
     (esquema de 0.2.0) → `Schema::drop('mfa_recovery_codes')` (los crea de nuevo `crear_codigos_mfa_recuperacion`, que corre después).
   - **Dispositivos:** si `Schema::hasTable('mfa_trusted_devices') && Schema::hasColumns('mfa_trusted_devices', ['user_id', 'token_hash', 'expires_at'])`
     (esquema de 0.2.0) → `Schema::drop('mfa_trusted_devices')`. Con otro esquema no se toca (puede ser de otro paquete).
   - **Ajustes, reanudación** (primero): si `! Schema::hasTable('mfa_settings') && Schema::hasTable('mfa_settings_desde_0_2') && Schema::hasColumn('mfa_settings_desde_0_2', 'habilitado')`
     (una corrida anterior se cortó entre el `drop` y el `rename`) → `Schema::rename('mfa_settings_desde_0_2', 'mfa_settings')`.
   - **Ajustes, conversión:** si `Schema::hasTable('mfa_settings') && Schema::hasColumns('mfa_settings', ['clave', 'valor']) && ! Schema::hasColumn('mfa_settings', 'habilitado')`
     (esquema de 0.2.0; con cualquier otro esquema no se toca):
     1. `Schema::dropIfExists('mfa_settings_desde_0_2')` (restos de una corrida cortada antes del `drop`);
     2. crear `mfa_settings_desde_0_2` con el esquema exacto de `crear_ajustes_mfa.php.stub:12-19` (`id`, `clave`
        string 64, `habilitado` boolean, `actualizado_por` string 255 nullable, `timestamps`) y el único de `clave`
        con nombre explícito `mfa_settings_clave_unico_0_3` (en SQLite y PostgreSQL el nombre de un índice es global y
        `mfa_settings_clave_unique` ya existe en la tabla vieja);
     3. de `DB::table('mfa_settings')->where('clave', 'step_up')->first(['valor', 'created_at', 'updated_at'])` se copia
        la fila **solo** si `json_decode((string) valor, true)` es exactamente `true` o `false` (`is_bool`):
        `clave` = `'step_up'`, `habilitado` = ese bool, `actualizado_por` = `null`, fechas tal cual. Las demás filas
        (`correo` y cualquier otra) se descartan (manda la configuración; diagnóstico 5);
     4. `Schema::drop('mfa_settings')` y `Schema::rename('mfa_settings_desde_0_2', 'mfa_settings')`.
     Si se corta antes del `drop`, la tabla vieja sigue intacta y la siguiente corrida rehace desde 1; si se corta
     entre el `drop` y el `rename`, la rama de reanudación lo termina.
   - **Ajustes, índice** (al final, siempre): si `mfa_settings` existe y
     `collect(Schema::getIndexes('mfa_settings'))->pluck('name')` contiene `mfa_settings_clave_unico_0_3` →
     `Schema::table('mfa_settings', fn (Blueprint $t) => $t->dropUnique('mfa_settings_clave_unico_0_3'))` y luego
     `Schema::table('mfa_settings', fn (Blueprint $t) => $t->unique('clave'))` (queda `mfa_settings_clave_unique`,
     el mismo nombre que en una instalación nueva, `crear_ajustes_mfa.php.stub:14`).
   - En cualquier otro esquema (instalación nueva, 0.3.0 ya migrada) no hace nada. Docblock de la clase: qué detecta,
     qué descarta y por qué (sin correspondencia segura de `identifier` 16 → `identificador` 8 ni de `user_id` al
     dueño polimórfico), que cada persona debe generar códigos nuevos y volver a confiar en sus dispositivos, y
     «Respalda la base antes de migrar: la conversión borra tablas y no se puede revertir.»
   - `down()`: no hace nada (comentario: los datos descartados no se pueden recuperar; revertir no recrea 0.2.0).
3. Guardas en las `crear_*` (al principio de `up()`):
   - `crear_codigos_mfa_recuperacion.php.stub`: si `Schema::hasTable('mfa_recovery_codes')`: con la columna
     `code_hash` → `return;`; con `secret_hash` → `throw new RuntimeException('mfa_recovery_codes tiene el esquema de 0.2.0: publica la conversión con --tag=hefesto-mfa-migracion-desde-0-2 y corre migrate antes que esta migración.');`;
     en cualquier otro caso → `throw new RuntimeException('mfa_recovery_codes existe con un esquema desconocido: revísala a mano.');`.
   - `crear_ajustes_mfa.php.stub`: igual con `mfa_settings`: `habilitado` → `return;`; `clave` **y** `valor` sin
     `habilitado` → el mensaje de 0.2.0 con `mfa_settings`; otro → `mfa_settings existe con un esquema desconocido: revísala a mano.`
   Sin `use`: `throw new RuntimeException(...)` tal cual, como en `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub:97`
   (un `use RuntimeException;` en un archivo sin `namespace` da un aviso de compilación que Laravel vuelve excepción).
4. `src/HefestoMfaServiceProvider.php`: en el arreglo de `hefesto-mfa-migrations`, entrada nueva
   `__DIR__.'/../database/migrations/convertir_tablas_mfa_desde_0_2.php.stub' => database_path('migrations/2026_11_04_000000_convertir_tablas_mfa_desde_0_2.php'),`
   como **última** entrada del arreglo; y un bloque propio con la etiqueta `hefesto-mfa-migracion-desde-0-2` con
   solo esa entrada (mismo destino), con un comentario de una línea como los de las otras etiquetas propias.
5. En la lista exacta de `tests/Feature/PurgaDeCodigosEnClaroTest.php:29-43` (un `toBe` sobre arreglo asociativo,
   estricto con el orden), agregar como **última** línea, después de la de `agregar_columnas_del_codigo_por_correo`:
   `'convertir_tablas_mfa_desde_0_2.php.stub' => database_path('migrations/2026_11_04_000000_convertir_tablas_mfa_desde_0_2.php'),`

**Test exacto** (`tests/Feature/ActualizarDesde020Test.php`):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\HefestoMfaServiceProvider;
use Hefesto\Mfa\Support\AjustesMfa;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\ServiceProvider;

/**
 * Actualizar de 0.2.0 a 0.3.0 (decisión de César, 10-dic, opción a): la conversión descarta los códigos de
 * recuperación y los dispositivos de confianza de 0.2.0, convierte los ajustes y deja el esquema de 0.3.0.
 * Las migraciones se corren con `require` y no con `vendor:publish` (en Testbench `database_path()` cae dentro de
 * vendor/ y lo publicado se cargaría en las demás pruebas).
 */

/** Las migraciones de este cambio, en el orden en que Laravel las corre (por el nombre publicado). */
function upgMigracionesOrdenadas(): array
{
    $nombres = [
        'convertir_tablas_mfa_desde_0_2.php.stub',
        'crear_passkeys.php.stub',
        'crear_codigos_mfa_recuperacion.php.stub',
        'crear_dispositivos_mfa_confiables.php.stub',
        'crear_ajustes_mfa.php.stub',
        'agregar_tipo_de_dueno_a_credenciales_mfa.php.stub',
    ];
    $porDestino = [];

    foreach (['hefesto-mfa-migrations', 'hefesto-mfa-migracion-ajustes'] as $etiqueta) {
        foreach (ServiceProvider::pathsToPublish(HefestoMfaServiceProvider::class, $etiqueta) as $origen => $destino) {
            if (in_array(basename($origen), $nombres, true)) {
                $porDestino[basename($destino)] = $origen;
            }
        }
    }

    ksort($porDestino);
    expect(array_map('basename', array_values($porDestino)))->toHaveCount(count($nombres))
        ->and(basename(array_values($porDestino)[0]))->toBe('convertir_tablas_mfa_desde_0_2.php.stub');

    return array_values($porDestino);
}

function upgCorrerTodas(): void
{
    foreach (upgMigracionesOrdenadas() as $origen) {
        (require $origen)->up();
    }
}

function upgConversion(): object
{
    return require __DIR__.'/../../database/migrations/convertir_tablas_mfa_desde_0_2.php.stub';
}

/** Deja la base como la de un sistema sin las tablas del paquete (los fixtures crean las de 0.3.0). */
function upgSinTablasDelPaquete(): void
{
    foreach (['mfa_recovery_codes', 'mfa_dispositivos_confiables', 'mfa_trusted_devices', 'mfa_settings', 'passkeys'] as $tabla) {
        Schema::dropIfExists($tabla);
    }
}

/** Una base 0.2.0 con datos sintéticos, creada con el texto literal de las migraciones de 0.2.0. */
function upgBase020(): void
{
    upgSinTablasDelPaquete();

    foreach (glob(__DIR__.'/../Fixtures/migraciones-0-2-0/*.php.stub') ?: [] as $stub) {
        (require $stub)->up();
    }

    $ahora = now();
    DB::table('mfa_recovery_codes')->insert([
        ['user_id' => '1', 'identifier' => 'abcdabcdabcdabcd', 'secret_hash' => password_hash('x', PASSWORD_BCRYPT), 'consumed_at' => null, 'created_at' => $ahora, 'updated_at' => $ahora],
        ['user_id' => '1', 'identifier' => 'efghefghefghefgh', 'secret_hash' => password_hash('y', PASSWORD_BCRYPT), 'consumed_at' => $ahora, 'created_at' => $ahora, 'updated_at' => $ahora],
    ]);
    DB::table('mfa_trusted_devices')->insert([
        'user_id' => '1', 'token_hash' => str_repeat('a', 64), 'expires_at' => $ahora->copy()->addDays(30), 'last_used_at' => null, 'created_at' => $ahora, 'updated_at' => $ahora,
    ]);
    DB::table('mfa_settings')->insert([
        // Lo que escribía 0.2.0: el cast `json` de `MfaSetting` guarda `true`/`false` en crudo, y solo `step_up` y `correo`.
        ['clave' => 'step_up', 'valor' => json_encode(true), 'created_at' => $ahora, 'updated_at' => $ahora],
        ['clave' => 'correo', 'valor' => json_encode(true), 'created_at' => $ahora, 'updated_at' => $ahora],
        ['clave' => 'nota', 'valor' => json_encode('no es un interruptor'), 'created_at' => $ahora, 'updated_at' => $ahora],
        ['clave' => 'Clave-Mala', 'valor' => json_encode(true), 'created_at' => $ahora, 'updated_at' => $ahora],
    ]);

    // Precondición: si la base no es 0.2.0, el test no prueba nada.
    expect(Schema::hasColumn('mfa_recovery_codes', 'secret_hash'))->toBeTrue()
        ->and(Schema::hasColumn('mfa_settings', 'valor'))->toBeTrue()
        ->and(DB::table('mfa_recovery_codes')->count())->toBe(2)
        ->and(DB::table('mfa_trusted_devices')->count())->toBe(1);
}

/** El esquema de 0.3.0 en las tres tablas. */
function upgEsquema030(): void
{
    expect(Schema::hasColumns('mfa_recovery_codes', ['authenticatable_type', 'authenticatable_id', 'identificador', 'code_hash', 'used_at']))->toBeTrue()
        ->and(Schema::hasColumn('mfa_recovery_codes', 'secret_hash'))->toBeFalse()
        ->and(Schema::hasColumn('mfa_recovery_codes', 'user_id'))->toBeFalse()
        ->and(Schema::hasColumns('mfa_settings', ['clave', 'habilitado', 'actualizado_por']))->toBeTrue()
        ->and(Schema::hasColumn('mfa_settings', 'valor'))->toBeFalse()
        ->and(Schema::hasTable('mfa_dispositivos_confiables'))->toBeTrue()
        ->and(Schema::hasTable('mfa_settings_desde_0_2'))->toBeFalse()
        ->and(collect(Schema::getIndexes('mfa_settings'))->pluck('name')->all())->toContain('mfa_settings_clave_unique')
        ->and(collect(Schema::getIndexes('mfa_settings'))->pluck('name')->all())->not->toContain('mfa_settings_clave_unico_0_3');
}

it('una base 0.2.0 con datos queda en 0.3.0 válido y el código 0.3.0 la usa', function (): void {
    upgBase020();

    upgCorrerTodas();

    upgEsquema030();

    $usuario = Usuario::factory()->create();
    $codigos = app(CodigosDeRecuperacion::class)->generar($usuario);
    // `habilitado('step_up')` pide dos canales encendidos: se fijan, y se borra la fila cacheada.
    config(['hefesto-mfa.canales.totp.enabled' => true, 'hefesto-mfa.canales.passkey.enabled' => true, 'hefesto-mfa.step_up.enabled' => false]);
    Cache::forget('hefesto-mfa.ajuste.step_up');
    expect(app(CodigosDeRecuperacion::class)->consumir($usuario, $codigos[0]))->toBeTrue()
        ->and(DB::table('mfa_settings')->where('clave', 'step_up')->value('habilitado'))->toBeTruthy()
        ->and(app(AjustesMfa::class)->habilitado('step_up'))->toBeTrue();
});

it('un step_up apagado en 0.2.0 sigue apagado en 0.3.0', function (): void {
    upgBase020();
    DB::table('mfa_settings')->where('clave', 'step_up')->update(['valor' => json_encode(false)]);

    upgCorrerTodas();

    config(['hefesto-mfa.canales.totp.enabled' => true, 'hefesto-mfa.canales.passkey.enabled' => true, 'hefesto-mfa.step_up.enabled' => true]);
    Cache::forget('hefesto-mfa.ajuste.step_up');
    expect(DB::table('mfa_settings')->where('clave', 'step_up')->value('habilitado'))->toBeFalsy()
        ->and(app(AjustesMfa::class)->habilitado('step_up'))->toBeFalse();
});

it('los códigos de recuperación, los dispositivos de confianza y los ajustes inválidos de 0.2.0 se descartan', function (): void {
    upgBase020();

    upgCorrerTodas();

    expect(DB::table('mfa_recovery_codes')->count())->toBe(0)
        ->and(Schema::hasTable('mfa_trusted_devices'))->toBeFalse()
        ->and(DB::table('mfa_settings')->orderBy('clave')->pluck('clave')->all())->toBe(['step_up']);
});

it('correr la conversión dos veces da el mismo resultado', function (): void {
    upgBase020();
    // Dos veces sobre la base 0.2.0 recién sembrada (no solo sobre un esquema ya convertido).
    upgConversion()->up();
    upgConversion()->up();
    expect(DB::table('mfa_settings')->orderBy('clave')->get(['clave', 'habilitado'])->map(fn ($f): array => ['clave' => $f->clave, 'habilitado' => (bool) $f->habilitado])->all())
        ->toBe([['clave' => 'step_up', 'habilitado' => true]])
        ->and(Schema::hasTable('mfa_recovery_codes'))->toBeFalse();
    upgCorrerTodas();
    $ajustes = DB::table('mfa_settings')->orderBy('clave')->get(['clave', 'habilitado'])->map(fn ($f): array => (array) $f)->all();

    upgConversion()->up();
    upgConversion()->up();

    upgEsquema030();
    expect(DB::table('mfa_settings')->orderBy('clave')->get(['clave', 'habilitado'])->map(fn ($f): array => (array) $f)->all())->toBe($ajustes)
        ->and(DB::table('mfa_recovery_codes')->count())->toBe(0);
});

it('una corrida cortada a la mitad se rehace: la tabla intermedia sobrante no la rompe', function (): void {
    upgBase020();
    DB::statement('CREATE TABLE mfa_settings_desde_0_2 (id INTEGER PRIMARY KEY, basura TEXT)');

    upgCorrerTodas();

    upgEsquema030();
    expect(DB::table('mfa_settings')->where('clave', 'step_up')->value('habilitado'))->toBeTruthy();
});

it('si se cortó entre el drop y el rename, la siguiente corrida termina el rename', function (): void {
    upgBase020();
    // El estado exacto del corte: la intermedia ya llena (como la deja el paso 2.2-2.3) y sin `mfa_settings`.
    Schema::drop('mfa_settings');
    Schema::create('mfa_settings_desde_0_2', function (Illuminate\Database\Schema\Blueprint $t): void {
        $t->id();
        $t->string('clave', 64);
        $t->boolean('habilitado');
        $t->string('actualizado_por', 255)->nullable();
        $t->timestamps();
        $t->unique('clave', 'mfa_settings_clave_unico_0_3');
    });
    DB::table('mfa_settings_desde_0_2')->insert(['clave' => 'step_up', 'habilitado' => true, 'actualizado_por' => null, 'created_at' => now(), 'updated_at' => now()]);

    upgCorrerTodas();

    upgEsquema030();
    expect(DB::table('mfa_settings')->where('clave', 'step_up')->value('habilitado'))->toBeTruthy();
});

it('una instalación nueva no se ve afectada', function (): void {
    upgSinTablasDelPaquete();

    upgCorrerTodas();

    upgEsquema030();
    expect(Schema::hasTable('mfa_trusted_devices'))->toBeFalse()
        ->and(DB::table('mfa_recovery_codes')->count())->toBe(0)
        ->and(DB::table('mfa_settings')->count())->toBe(0);
});

it('una base 0.3.0 ya migrada y con datos no se toca', function (): void {
    upgSinTablasDelPaquete();
    upgCorrerTodas();
    $usuario = Usuario::factory()->create();
    app(CodigosDeRecuperacion::class)->generar($usuario);
    DB::table('mfa_settings')->insert(['clave' => 'step_up', 'habilitado' => true, 'actualizado_por' => '7', 'created_at' => now(), 'updated_at' => now()]);
    $codigos = DB::table('mfa_recovery_codes')->orderBy('id')->get()->map(fn ($f): array => (array) $f)->all();
    $ajustes = DB::table('mfa_settings')->orderBy('id')->get()->map(fn ($f): array => (array) $f)->all();

    upgConversion()->up();
    (require __DIR__.'/../../database/migrations/crear_codigos_mfa_recuperacion.php.stub')->up();
    (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up();

    expect(DB::table('mfa_recovery_codes')->orderBy('id')->get()->map(fn ($f): array => (array) $f)->all())->toBe($codigos)
        ->and(DB::table('mfa_settings')->orderBy('id')->get()->map(fn ($f): array => (array) $f)->all())->toBe($ajustes);
});

it('sin la conversión, las crear_* fallan con un mensaje claro sobre una base 0.2.0 en vez de dejarla a medias', function (): void {
    upgBase020();

    expect(fn () => (require __DIR__.'/../../database/migrations/crear_codigos_mfa_recuperacion.php.stub')->up())
        ->toThrow(RuntimeException::class, 'hefesto-mfa-migracion-desde-0-2')
        ->and(fn () => (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up())
        ->toThrow(RuntimeException::class, 'hefesto-mfa-migracion-desde-0-2');
});

it('con un esquema desconocido las crear_* fallan sin culpar a 0.2.0, y la conversión no lo toca', function (): void {
    upgSinTablasDelPaquete();
    DB::statement('CREATE TABLE mfa_recovery_codes (id INTEGER PRIMARY KEY, otra TEXT)');
    DB::statement('CREATE TABLE mfa_settings (id INTEGER PRIMARY KEY, valor TEXT)');
    DB::statement('CREATE TABLE mfa_trusted_devices (id INTEGER PRIMARY KEY, de_otro_paquete TEXT)');
    DB::table('mfa_trusted_devices')->insert(['de_otro_paquete' => 'x']);

    upgConversion()->up();

    expect(Schema::hasColumn('mfa_recovery_codes', 'otra'))->toBeTrue()
        ->and(Schema::hasColumn('mfa_settings', 'valor'))->toBeTrue()
        ->and(Schema::hasColumn('mfa_settings', 'habilitado'))->toBeFalse()
        ->and(DB::table('mfa_trusted_devices')->count())->toBe(1)
        ->and(fn () => (require __DIR__.'/../../database/migrations/crear_codigos_mfa_recuperacion.php.stub')->up())
        ->toThrow(RuntimeException::class, 'esquema desconocido')
        ->and(fn () => (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up())
        ->toThrow(RuntimeException::class, 'esquema desconocido');
});

it('un step_up de 0.2.0 que no es booleano se descarta y manda la configuración', function (): void {
    upgBase020();
    DB::table('mfa_settings')->where('clave', 'step_up')->update(['valor' => json_encode('si')]);

    upgCorrerTodas();

    config(['hefesto-mfa.step_up.enabled' => false]);
    Cache::forget('hefesto-mfa.ajuste.step_up');
    expect(DB::table('mfa_settings')->where('clave', 'step_up')->exists())->toBeFalse()
        ->and(app(AjustesMfa::class)->habilitado('step_up'))->toBeFalse();
});

it('una tabla de códigos de develop o muni (user_id + code_hash) no se descarta: la convierte la migración del dueño', function (): void {
    upgSinTablasDelPaquete();
    Schema::create('mfa_recovery_codes', function (Illuminate\Database\Schema\Blueprint $t): void {
        $t->id();
        $t->unsignedBigInteger('user_id');
        $t->string('code_hash');
        $t->timestamp('used_at')->nullable();
        $t->timestamps();
    });
    DB::table('mfa_recovery_codes')->insert(['user_id' => 7, 'code_hash' => 'h', 'created_at' => now(), 'updated_at' => now()]);

    upgCorrerTodas();

    expect(DB::table('mfa_recovery_codes')->count())->toBe(1)
        ->and((int) DB::table('mfa_recovery_codes')->value('authenticatable_id'))->toBe(7)
        ->and(DB::table('mfa_recovery_codes')->value('code_hash'))->toBe('h');
});

// Test de documentación (no cubre la conversión): muestra por qué el README pide borrar las migraciones viejas.
it('las migraciones viejas de 0.2.0 que quedan en el anfitrión rompen una base desde cero: por eso el README pide borrarlas', function (): void {
    upgSinTablasDelPaquete();
    upgCorrerTodas();

    // `migrate:fresh` correría después, por nombre, la vieja `2026_11_17_000002_create_mfa_recovery_codes_table`.
    expect(fn () => (require __DIR__.'/../Fixtures/migraciones-0-2-0/2026_11_17_000002_create_mfa_recovery_codes_table.php.stub')->up())
        ->toThrow(Illuminate\Database\QueryException::class);
});

it('la conversión se publica en hefesto-mfa-migrations y con su etiqueta propia, antes que las crear_*', function (): void {
    $stub = (string) realpath(__DIR__.'/../../database/migrations/convertir_tablas_mfa_desde_0_2.php.stub');
    $destino = database_path('migrations/2026_11_04_000000_convertir_tablas_mfa_desde_0_2.php');
    $normalizar = function (string $etiqueta): array {
        $rutas = [];
        foreach (ServiceProvider::pathsToPublish(HefestoMfaServiceProvider::class, $etiqueta) as $origen => $d) {
            $rutas[(string) realpath($origen)] = $d;
        }

        return $rutas;
    };

    expect($normalizar('hefesto-mfa-migracion-desde-0-2'))->toBe([$stub => $destino])
        ->and($normalizar('hefesto-mfa-migrations'))->toHaveKey($stub)
        ->and($normalizar('hefesto-mfa-migrations')[$stub])->toBe($destino);
});
```

Notas para el constructor:
- Si `Schema::rename` o el `CREATE TABLE` del test fallan en SQLite por algo ajeno a la conversión, o si `upgCorrerTodas`
  falla en un stub que no es de este plan (`crear_passkeys`, `crear_dispositivos_mfa_confiables`,
  `agregar_tipo_de_dueno_a_credenciales_mfa`), `bloqueo.md` con la salida exacta y PARAR: no se ajusta el test.
- Los dos rojos de mutación (después del verde, restaurando con la comprobación por `diff` como en
  `mfa-dueno-polimorfico-r2`): (a) en la conversión, comentar el `Schema::drop('mfa_recovery_codes')` →
  `bash $S/verificar.sh mfa-upgrade-idempotente 1 --rojo '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php --filter="queda en 0.3.0 válido"'`;
  (b) quitar la condición `is_bool` (copiar toda fila) →
  `bash $S/verificar.sh mfa-upgrade-idempotente 1 --rojo '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php --filter="no es booleano"'`.
  Antes de mutar, `git diff -- database/migrations/convertir_tablas_mfa_desde_0_2.php.stub` no sirve (archivo sin
  rastrear): respaldar con `cp` a `.superpowers/minimax/mfa-upgrade-idempotente/respaldo/` y restaurar con `cp`,
  comprobando con `cmp` sin salida. (d) quitar la rama de reanudación de los ajustes →
  `… --filter="termina el rename"'` (mismo respaldo con `cp`/`cmp`). (e) reducir la condición de borrado de
  `mfa_recovery_codes` a `Schema::hasColumn('mfa_recovery_codes', 'user_id')` → `… --filter="develop o muni"'`
  (mismo respaldo con `cp`/`cmp`). (c) en `crear_ajustes_mfa.php.stub`, reemplazar el `return;` de la guarda por el
  `throw` → `bash $S/verificar.sh mfa-upgrade-idempotente 1 --rojo '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php --filter="ya migrada"'`
  (respaldo y restauración con `git diff -- <archivo>` y `diff` sin salida, porque ese archivo sí está rastreado).
  Si una mutación no da rojo: `bloqueo.md` y PARAR.

**Verificación:**
- `bash $S/verificar.sh mfa-upgrade-idempotente 1 '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/ActualizarDesde020Test.php'` (14 passed)
- `bash $S/verificar.sh mfa-upgrade-idempotente 1 '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/PurgaDeCodigosEnClaroTest.php tests/Feature/PublicacionTest.php tests/Feature/PublicacionParaQuienActualizaTest.php tests/Feature/MfaAjustesMigracionTest.php tests/Feature/MfaRecuperacionTest.php tests/Feature/MigracionesDe126Test.php tests/Feature/MigracionTipoDeDuenoTest.php'`
- `bash $S/verificar.sh mfa-upgrade-idempotente 1 'for f in 2026_11_17_000002_create_mfa_recovery_codes_table.php.stub 2026_11_17_000004_create_mfa_trusted_devices_table.php.stub 2026_11_17_000005_create_mfa_settings_table.php.stub; do git show origin/main:database/migrations/$f | cmp - tests/Fixtures/migraciones-0-2-0/$f || exit 1; done'`
- `bash $S/verificar.sh mfa-upgrade-idempotente 1 '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/phpstan analyse --memory-limit=1G src/HefestoMfaServiceProvider.php'`

**Commit:** `git -C <ruta> add -- tests/Fixtures/migraciones-0-2-0 tests/Feature/ActualizarDesde020Test.php database/migrations/convertir_tablas_mfa_desde_0_2.php.stub`
y `git -C <ruta> -c core.fsmonitor=false commit --only -- tests/Fixtures/migraciones-0-2-0 tests/Feature/ActualizarDesde020Test.php database/migrations/convertir_tablas_mfa_desde_0_2.php.stub database/migrations/crear_codigos_mfa_recuperacion.php.stub database/migrations/crear_ajustes_mfa.php.stub src/HefestoMfaServiceProvider.php tests/Feature/PurgaDeCodigosEnClaroTest.php`,
mensaje `feat(mfa): una base 0.2.0 se convierte a 0.3.0 y descarta los códigos de recuperación y los dispositivos de confianza`

## Tarea 2: documentación

- `README.md`: sección nueva `## Actualizar desde 0.2.0` con, en este orden: los comandos
  `php artisan vendor:publish --tag=hefesto-mfa-migrations`, `php artisan vendor:publish --tag=hefesto-mfa-migracion-ajustes`
  y `php artisan migrate`; la frase literal en una sola línea física: «Al actualizar desde 0.2.0 se descartan los
  códigos de recuperación y los dispositivos de confianza: cada persona debe generar códigos nuevos y volver a confiar
  en sus dispositivos.»; la frase literal «Avisa a las personas antes de migrar: quien solo tenía códigos de
  recuperación como respaldo se queda sin ellos hasta generar otros.»; la frase literal «Respalda la base antes de
  migrar: la conversión borra tablas y no se puede revertir.»; la frase literal «Después de migrar, borra del
  sistema `database/migrations/2026_11_17_000002_create_mfa_recovery_codes_table.php`,
  `2026_11_17_000004_create_mfa_trusted_devices_table.php` y `2026_11_17_000005_create_mfa_settings_table.php`: si
  quedan, `migrate:fresh` falla.» (una sola línea física); la frase literal «`migrate:rollback` del lote de la
  actualización no está soportado: la conversión no se puede revertir.»; la frase literal «De `mfa_settings` se
  conserva solo `step_up` (`true` o `false`); lo demás se descarta y manda la configuración.»; la etiqueta
  `--tag=hefesto-mfa-migracion-desde-0-2` (la nombra el mensaje de error de las guardas); y la
  frase literal «Si la base viene de `develop` sin etiqueta y tiene `mfa_telegram_links`, bórrala a mano antes de
  migrar: guarda identificadores de chat que 0.3.0 no usa.» (`DocumentacionTest` la exige).
- **No** nombrar `hefesto-mfa-new-migrations` en el README (`tests/Feature/DocumentacionTest.php:90` lo prohíbe):
  las migraciones de 0.2.0 se nombran solo por sus archivos.
- `CHANGELOG.md`, `[Sin publicar]`: en `### Migración`, reemplazar la línea «Actualizar desde 0.2.0: pendiente; no
  publicar `hefesto-mfa-migrations` completo sobre una base de 0.2.0.» (la dejó `mfa-dueno-polimorfico-r2`) por la
  entrada de la conversión (`convertir_tablas_mfa_desde_0_2`, etiqueta `hefesto-mfa-migracion-desde-0-2`) con la
  misma frase literal del README sobre lo que se descarta. Si esa línea no está, se agrega la entrada igual y se anota
  en el commit.
- `tests/Feature/DocumentacionTest.php`, test nuevo al final, texto exacto:

```php
it('README y CHANGELOG avisan que al actualizar desde 0.2.0 se descartan códigos y dispositivos', function () {
    $readme = (string) file_get_contents(__DIR__.'/../../README.md');
    $changelog = (string) file_get_contents(__DIR__.'/../../CHANGELOG.md');
    $descarte = 'Al actualizar desde 0.2.0 se descartan los códigos de recuperación y los dispositivos de confianza: cada persona debe generar códigos nuevos y volver a confiar en sus dispositivos.';

    expect($readme)->toContain($descarte)
        ->and($changelog)->toContain($descarte)
        ->and($readme)->toContain('Avisa a las personas antes de migrar: quien solo tenía códigos de recuperación como respaldo se queda sin ellos hasta generar otros.')
        ->and($readme)->toContain('Respalda la base antes de migrar: la conversión borra tablas y no se puede revertir.')
        ->and($readme)->toContain('Después de migrar, borra del sistema `database/migrations/2026_11_17_000002_create_mfa_recovery_codes_table.php`, `2026_11_17_000004_create_mfa_trusted_devices_table.php` y `2026_11_17_000005_create_mfa_settings_table.php`: si quedan, `migrate:fresh` falla.')
        ->and($readme)->toContain('Si la base viene de `develop` sin etiqueta y tiene `mfa_telegram_links`, bórrala a mano antes de migrar: guarda identificadores de chat que 0.3.0 no usa.')
        ->and($readme)->toContain('`migrate:rollback` del lote de la actualización no está soportado: la conversión no se puede revertir.')
        ->and($readme)->toContain('De `mfa_settings` se conserva solo `step_up` (`true` o `false`); lo demás se descarta y manda la configuración.')
        ->and($readme)->toContain('--tag=hefesto-mfa-migracion-desde-0-2')
        ->and($readme)->toContain('--tag=hefesto-mfa-migracion-ajustes')
        ->and($changelog)->not->toContain('Actualizar desde 0.2.0: pendiente');
});
```

  Cada frase va en el README y el CHANGELOG en **una sola línea física**, tal como está en el test.

**Rojo:** `bash $S/verificar.sh mfa-upgrade-idempotente 2 --rojo '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php --filter="desde 0.2.0"'`

**Verificación:**
- `bash $S/verificar.sh mfa-upgrade-idempotente 2 '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php'`
- `bash $S/verificar.sh mfa-upgrade-idempotente 2 'grep -q "^## Actualizar desde 0.2.0" README.md && ! grep -qF "Actualizar desde 0.2.0: pendiente" CHANGELOG.md && grep -q "convertir_tablas_mfa_desde_0_2" CHANGELOG.md'`

**Commit:** `git -C <ruta> -c core.fsmonitor=false commit --only -- README.md CHANGELOG.md tests/Feature/DocumentacionTest.php`,
mensaje `docs(mfa): cómo actualizar desde 0.2.0 y qué se descarta`

## Tarea final

La registra el arquitecto:
- `bash $S/verificar.sh mfa-upgrade-idempotente final '~/bin/carga-segura mfa-upgrade-idempotente -- ./vendor/bin/pint --test'`,
  `… final 'composer audit'`, `… final 'red-team-fuzzer .; r=$?; test $r -ne 1 && test $r -ne 2 && test $r -lt 126'`,
  `… final 'universal-pattern-detector --with-semgrep .; r=$?; test $r -ne 1 && test $r -ne 2 && test $r -lt 126'`.
- La suite completa y PHPStan nivel 8 los corre el CI de la PR #14 después de `mfa-integrar-develop` (hoy la PR
  está `CONFLICTING` y GitHub no dispara el workflow); se registran en la tarea final de ese slug.

## Fuera de alcance

- Avisar por correo a cada persona (una migración no manda notificaciones); lo hace quien administra, según el README.
- Convertir códigos o dispositivos (decisión de César: se descartan).
- Otras tablas o columnas de 0.2.0 (`users.*`, la purga): las cubren sus migraciones con `hasColumn` o `mfa-integrar-develop`.
- Políticas de MFA propias por cuenta; integrar develop; merge de la PR #14, release, tag.
- Probar la conversión en MariaDB: los tests corren en SQLite (`tests/TestCase.php:92-97`); `rename`, `dropUnique` y
  los nombres de índice se comportan distinto en MariaDB y no quedan cubiertos aquí (lo que corre el CI de la PR
  también es SQLite). Antes de usarla en producción conviene un ensayo sobre una copia de la base.

## Sellado forzado (César, 10-dic)

La quinta ronda de crítica Opus trajo solo objeciones menores, todas aplicadas: (1) test de que una tabla de códigos
de `develop`/muni (`user_id` + `code_hash`) no se descarta, con mutación (e) (el diseño ya exigía las tres columnas de
0.2.0; el test lo protege); (2) `MigracionesDe126Test` y `MigracionTipoDeDuenoTest` en la verificación; (3) no
nombrar `hefesto-mfa-new-migrations` en el README; (4) premisa del fixture sin `hasTable` comprobada antes del rojo;
nota: MariaDB no cubierto, en «Fuera de alcance». Ninguna abre un vector ni cambia el diseño: se sella con
`ARQ_CRITICA_PLAN=0` según la regla de César (5 rondas como máximo).

## Ronda 4 de crítica (Opus, 10-dic): cómo quedó cada objeción

1. Pint nunca sobre los fixtures de 0.2.0 (regla nueva).
2. Tres frases más del README, literales y exigidas por el test de `DocumentacionTest`.

## Ronda 3 de crítica (Opus, 10-dic): cómo quedó cada objeción

1. Test nuevo «no es booleano» y la mutación (b) apunta a él (13 tests).
2. `mfa_settings` 0.2.0 = `clave` y `valor` sin `habilitado`, en la conversión y en la guarda; test de esquema
   desconocido con `valor` sin `clave`.
3. Posición literal (última) de la entrada nueva en `PurgaDeCodigosEnClaroTest`.
4. Commit con `PurgaDeCodigosEnClaroTest.php` nombrado, sin `git diff --name-only`.
5. Comprobación de `return new class` en los fixtures antes del rojo.
6. Test de `DocumentacionTest` literal.
7. El test de las migraciones viejas queda marcado como de documentación.

## Ronda 2 de crítica (Opus, 10-dic): cómo quedó cada objeción

1. Migraciones viejas de 0.2.0 en el anfitrión: README pide borrarlas (frase exigida) y un test muestra por qué;
   `migrate:rollback` del lote no soportado, dicho en el README.
2. `mfa_telegram_links`: **falso positivo**. El release 0.2.0 (`git show 9c13921:src/HefestoMfaServiceProvider.php:130-133`)
   publicaba con `hefesto-mfa-new-migrations` solo `…000002`, `…000004` y `…000005`; su `CHANGELOG.md:107` dice que
   Telegram «nunca se publicó» y que quien instaló desde develop borre `mfa_telegram_links` a mano. La línea de
   `CHANGELOG.md:106` de la rama que lista esa tabla es texto viejo del [0.2.0]; no se toca aquí. `CHANGELOG.md:66-68`
   (borrar a mano `mfa_trusted_devices` si se venía de develop) sigue siendo correcto: con otro esquema la conversión no la toca.
3. Detección por esquema completo en `mfa_recovery_codes` y `mfa_trusted_devices`; test de esquema ajeno.
4. Test del corte con el estado exacto (índice `mfa_settings_clave_unico_0_3`) y `upgEsquema030()`; mutación (d).
5. Mensaje de esquema desconocido en las dos `crear_*`, con test.
6. Configuración y caché explícitas en el test 1; test de `step_up` apagado.
7. Frase de respaldo en README (exigida) y en el docblock.
8. Lista exacta solo en `PurgaDeCodigosEnClaroTest.php:29-43`; verificación sin `git grep`.

## Ronda 1 de crítica (Opus, 10-dic): cómo quedó cada objeción

1. `use RuntimeException;` en stubs sin namespace: quitado (paso 3).
2. Corte entre `drop` y `rename`: rama de reanudación y test nuevo (9 tests).
3. `mfa_telegram_links`: **no** era del release 0.2.0 (`git ls-tree 9c13921 database/migrations/`: solo tres tablas);
   venía de `develop` sin etiqueta. Se elige (b): README con frase literal exigida por `DocumentacionTest`, sin ampliar
   la decisión de César (diagnóstico 4).
4. Lo que escribía 0.2.0: transcrito (diagnóstico 5); el sembrado usa esa misma forma y la conversión solo conserva `step_up`.
5. Nombre del índice: normalizado a `mfa_settings_clave_unique` y comprobado en `upgEsquema030()`.
6. Doble conversión sobre la base 0.2.0 recién sembrada.
7. Las `crear_*` se corren otra vez en el test «ya migrada» y mutación (c).

PLAN_LISTO
