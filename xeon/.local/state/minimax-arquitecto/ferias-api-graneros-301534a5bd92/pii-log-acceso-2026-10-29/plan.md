# Plan: seudonimizar el correo del registro de accesos (Ley 21.719) — ferias-api-graneros

Repo: `/home/cesar/Dev/muni/ferias-api-graneros` · rama `bugfix/minimax-strix-2026-10-27` · HEAD `e7fb8aa`.
Laravel 13.38.0, Filament 5.10.3, Octane, Pest, PHPStan nivel 8.
Zona sensible: TODO este plan toca autenticación (limitador de ingreso) y una migración de datos. Revisar con cuidado extra.

Variables para los comandos (las del constructor anterior, ver `.superpowers/minimax/appurl-failclosed-2026-10-29/verificacion.txt`):

```
PHP=/tmp/php85-ext/php85                       # PHP 8.5.12
PEST="env DB_HOST=127.0.0.1 DB_PORT=8002 $PHP vendor/bin/pest"
```
Sin `DB_HOST=127.0.0.1 DB_PORT=8002` Pest no conecta a MariaDB (el .env apunta a un host de docker). Los tests de este plan
necesitan MariaDB real (consultas JSON); no usar SQLite.

## Diagnóstico

1. `app/Listeners/RegistrarAcceso.php:60-82` (`alFallar`): hoy guarda `cuenta_hash = hash_hmac('sha256', mb_strtolower(trim((string) $correo)), config('app.key'))`
   con guarda `filled($correo)`. La fórmula vive INLINE en el listener: no hay un punto único.
   El commit inicial `ea4e7a7` guardaba `'cuenta' => $evento->credentials['email'] ?? null` con `description = 'ingreso fallido'`;
   `c0333ad` pasó a la huella. Las filas entre ambos conservan el correo en claro en `activity_log.properties->cuenta`.
2. No hay migración que las limpie. Retención: `config/activitylog` NO está publicado (se usa el default del vendor,
   `vendor/spatie/laravel-activitylog/config/activitylog.php`: `delete_records_older_than_days = 365`, `table_name = activity_log`,
   `database_connection = null`); `routes/console.php:62` programa `activitylog:clean` semanal. Hasta 365 días de PII en claro y en cada respaldo.
3. `app/Filament/Pages/Auth/Ingresar.php:236-239` (`llaveDeCuenta`): `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))`.
   - sha1 sin clave: recuperable por diccionario desde Redis/tabla `cache` (los contadores viven ~60 s: `contarIntentoFallido`, `Ingresar.php:~206`, `RateLimiter::hit($llaveCuenta, 60)`).
   - `strtolower` (bytes) vs `mb_strtolower` del listener: «ÑANDÚ@x.cl» da dos cuentas distintas según el sitio. El docblock de la propia función afirma «se normaliza igual que en el limitador de /login»: ya no hay /login y la afirmación es falsa respecto del listener.
   - Usos: `Ingresar.php:77` (`authenticate`) y `tests/Feature/UnaSolaPuertaDeAccesoTest.php:236` (`RateLimiter::clear(Ingresar::llaveDeCuenta(...))`). La firma pública se mantiene.
4. Otros HMAC con `config('app.key')` en el repo (`InscripcionController.php:479,501,503,572`, `NotificacionConVoucher.php:181`, `app/Support/HuellaMfa.php:35`) y `ip_hash` del listener usan APP_KEY directamente: la convención del repo es APP_KEY como llave de huellas.
5. Patrón de migración de datos del repo: `database/migrations/2026_10_09_120000_olvidar_codigos_mfa_en_claro.php` (clase anónima, guarda `Schema::hasTable`, `down()` vacío con explicación) y su test `tests/Feature/CodigoMfaHasheadoTest.php:124-137` (`require database_path('migrations/…')->up()`). `app/Console/Commands/` solo tiene comandos operativos manuales (`CleanData`, `Doctor`, `CodigoDeRescate`…), ninguno de limpieza de datos tras despliegue.
6. `app/Support/Seguridad/ArranqueDeProduccion.php`: no valida nada sobre llaves de huellas; `comprobar()` sale temprano si `app.key === ''` (build de imagen).

## Decisiones

- **Migración, no comando artisan.** Es el patrón del repo para «borrar PII heredada» (la de MFA del 2026-10-09), corre sola en el flujo de despliegue (`migrate --force`) sin depender de que alguien se acuerde de lanzar un comando, queda registrada en `migrations` y es idempotente por contenido (solo toca filas que aún tienen `cuenta`). Un comando exigiría un paso manual y se podría olvidar en un entorno.
- **Un único helper** `App\Support\Seguridad\HuellaDeCuenta` (misma carpeta que `ArranqueDeProduccion`/`ProxiesDeConfianza`) con normalización (`mb_strtolower(trim())`) y clave en UN solo lugar. Lo usan listener, limitador y migración. La fórmula es EXACTAMENTE la actual (`hash_hmac('sha256', mb_strtolower(trim($c)), config('app.key'))`), así las huellas ya guardadas desde `c0333ad` siguen coincidiendo y se pueden correlacionar con las que genere la migración.
- **Sin estado estático** en el helper: se lee `config('app.key')` en cada llamada (Octane: no cachear la llave entre peticiones; permite `config(['app.key'=>…])` en tests).
- **Llave vacía → `RuntimeException`** (mismo criterio que `HuellaMfa`). En la migración la llave se pide de forma perezosa: solo si hay al menos una fila que necesita huella, para que `migrate:fresh` / build sin APP_KEY y base vacía no fallen, pero un despliegue real con filas y sin llave aborte en vez de calcular huellas con llave vacía (falla cerrada).
- **Hallazgo 3 (LOG_HASH_KEY): NO se hace.** Razones: (a) `ip_hash`, los cubos de inscripciones, el rescate MFA y `HuellaMfa` también dependen de APP_KEY; una llave propia solo para `cuenta_hash` dejaría una rotación incoherente (la IP se cortaría igual) y no cierra el riesgo de fondo (quien tiene la base+APP_KEY ya tiene casi todo); (b) una llave nueva es un secreto obligatorio más: si se valida en `ArranqueDeProduccion` el despliegue falla cerrado en TODOS los entornos hasta que se provisione (prerrequisito de runbook nuevo), y si no se valida es una llave silenciosamente vacía; (c) las huellas ya guardadas están calculadas con APP_KEY: una llave independiente las huérfana (o exige un modo dual con llave anterior, complejidad que no se justifica por una correlación forense de 365 días); una llave derivada de APP_KEY no ayuda a rotar APP_KEY, que es el motivo declarado. (d) Rotar APP_KEY es raro y ya corta sesiones/MFA/cifrado: perder la correlación de intentos fallidos es el menor de sus costos y ya está documentado en el docblock de `RegistrarAcceso` (`b2cc978`). Lo que SÍ se hace: la llave queda en el método privado `HuellaDeCuenta::clave()`, un único punto, de modo que introducir `LOG_HASH_KEY` en el futuro es un cambio de una línea + la validación en `ArranqueDeProduccion`. Dejarlo dicho en el docblock del helper.
- **Efecto del cambio de llave del limitador:** al desplegar, los contadores `acceso-panel:cuenta:*` en curso quedan huérfanos (la llave nueva es otra) y se reinician a cero; expiran solos en ≤60 s (`RateLimiter::hit(..., 60)`). Un atacante en pleno barrido gana, como mucho, una ventana de un minuto de cupo nuevo por cuenta; el tope por origen (`llaveDelOrigen`, sha1 de la IP, fuera de alcance de este plan) no cambia. Aceptable; documentarlo en el docblock de `llaveDeCuenta` y en el informe.
- **Respaldos:** la migración limpia la base viva, no los respaldos anteriores al despliegue, que conservan el correo hasta su rotación. Mencionarlo en el informe de cierre (no se puede resolver desde el repo).

---

## Tarea 1: helper `HuellaDeCuenta` + listener y limitador lo usan (hallazgo 2 y base del 1)

**Zona sensible: autenticación (limitador de ingreso).**

Archivos:
- CREAR `app/Support/Seguridad/HuellaDeCuenta.php`
- EDITAR `app/Listeners/RegistrarAcceso.php` (método `alFallar` y docblock de clase)
- EDITAR `app/Filament/Pages/Auth/Ingresar.php` (método `llaveDeCuenta`, ~líneas 226-239, y su docblock; añadir `use App\Support\Seguridad\HuellaDeCuenta;` en orden alfabético de imports, Pint lo ordena)
- CREAR `tests/Feature/HuellaDeCuentaTest.php`
- EDITAR `tests/Feature/RegistroDeAccesosTest.php` (añadir 2 tests al final)

### 1.1 Test primero (ROJO): `tests/Feature/HuellaDeCuentaTest.php`

```php
<?php

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

/**
 * La huella del correo es UNA sola, la use quien la use: el registro de accesos
 * (cuenta_hash), el limitador de intentos de «Ingresar» y la migración que
 * limpia los correos en claro viejos. Si cada uno la calculara a su manera,
 * «Ana@…» y «ana@…» —o «ÑANDÚ» y «ñandú»— serían cuentas distintas según quién
 * pregunte, y la correlación forense y el tope por cuenta dejarían de ser fiables.
 */
beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('es el HMAC-SHA256 del correo normalizado con la clave de la aplicación', function () {
    expect(HuellaDeCuenta::de('  Quien@Ejemplo.cl '))->toBe(
        hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'),
    );
});

it('normaliza con mb_strtolower: mayúsculas con tilde y eñe dan la misma huella', function () {
    // strtolower() de bytes no baja «Ñ» ni «Ú»; mb_strtolower sí. Esta es la
    // diferencia que había entre el listener y el limitador.
    expect(HuellaDeCuenta::de('ÑANDÚ@Ejemplo.cl'))
        ->toBe(HuellaDeCuenta::de(' ñandú@ejemplo.cl '))
        ->toBe(hash_hmac('sha256', 'ñandú@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('cuentas distintas dan huellas distintas y otra clave da otra huella', function () {
    $una = HuellaDeCuenta::de('una@ejemplo.cl');

    expect($una)->not->toBe(HuellaDeCuenta::de('otra@ejemplo.cl'));

    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::de('una@ejemplo.cl'))->not->toBe($una);
});

it('sin clave de aplicación no calcula nada en vez de usar una llave vacía', function () {
    config(['app.key' => '']);

    expect(fn () => HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->toThrow(RuntimeException::class, 'APP_KEY');
});

it('la llave del limitador usa la misma huella y no un sha1 recuperable por diccionario', function () {
    $llave = Ingresar::llaveDeCuenta('Quien@Ejemplo.cl');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->and($llave)->not->toContain(sha1('quien@ejemplo.cl'))
        ->and($llave)->not->toContain('quien@ejemplo.cl');
});

it('la llave del limitador no distingue mayúsculas, espacios ni tildes en mayúscula', function () {
    expect(Ingresar::llaveDeCuenta('  ANA@Ejemplo.CL '))->toBe(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))
        ->and(Ingresar::llaveDeCuenta('ÑANDÚ@ejemplo.cl'))->toBe(Ingresar::llaveDeCuenta('ñandú@ejemplo.cl'))
        ->and(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))->not->toBe(Ingresar::llaveDeCuenta('beto@ejemplo.cl'));
});

it('cambiar la clave de la aplicación cambia la llave del limitador', function () {
    $antes = Ingresar::llaveDeCuenta('ana@ejemplo.cl');

    config(['app.key' => 'otra-clave-de-prueba']);

    expect(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))->not->toBe($antes);
});
```

Añadir AL FINAL de `tests/Feature/RegistroDeAccesosTest.php` (los imports `Failed`, `Activity` ya existen; añadir `use App\Support\Seguridad\HuellaDeCuenta;`):

```php
it('cuenta_hash sale del mismo helper que usa el limitador', function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    event(new Failed('web', null, ['email' => ' ÑANDÚ@Ejemplo.cl ']));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::de('ñandú@ejemplo.cl'));
});

it('un correo que no es texto no rompe el registro ni deja huella', function () {
    // Un formulario manipulado puede mandar «email[]=…»: el intento fallido se
    // registra igual, sin huella, y sin un «Array to string» que tumbe el ingreso.
    event(new Failed('web', null, ['email' => ['a@b.cl']]));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull();
});
```

Comando (debe fallar en rojo: `Class "App\Support\Seguridad\HuellaDeCuenta" not found`):
```
$PEST tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```
Esperado en rojo: fallos en `HuellaDeCuentaTest` (clase inexistente) y en los 2 tests nuevos de `RegistroDeAccesosTest`; los 6 tests viejos de `RegistroDeAccesosTest` en verde.

### 1.2 Implementación mínima

`app/Support/Seguridad/HuellaDeCuenta.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

use RuntimeException;

/**
 * La huella seudonimizada de un correo: HMAC-SHA256 del correo normalizado
 * (sin espacios, en minúsculas Unicode) con la clave de la aplicación.
 *
 * Es el ÚNICO lugar donde se calcula. La usan el registro de accesos
 * (`cuenta_hash`), el limitador de intentos de «Ingresar» y la migración que
 * borró los correos en claro del registro. Las tres tienen que coincidir
 * bit a bit: si una normalizara distinto, una misma cuenta sería dos cuentas
 * según quién pregunte.
 *
 * Es SEUDONIMIZACIÓN (Ley 21.719), no anonimización: quien tenga APP_KEY puede
 * recalcular la huella de un correo conocido. Sin la clave no se puede armar
 * una tabla de antemano.
 *
 * Rotar APP_KEY cambia todas las huellas: los intentos registrados antes de la
 * rotación dejan de coincidir con los posteriores, y los contadores del
 * limitador se reinician (expiran en ≤60 s). Se decidió NO tener una llave
 * propia (LOG_HASH_KEY): `ip_hash`, los cubos de inscripciones y el segundo
 * factor también dependen de APP_KEY, y una llave más es un secreto obligatorio
 * más. Si algún día se quiere, es un cambio acá, en `clave()`, más su
 * validación en `ArranqueDeProduccion`.
 *
 * Sin estado compartido a propósito: la llave se lee en cada llamada (Octane).
 */
final class HuellaDeCuenta
{
    public static function normalizar(string $correo): string
    {
        return mb_strtolower(trim($correo));
    }

    public static function de(string $correo): string
    {
        return hash_hmac('sha256', self::normalizar($correo), self::clave());
    }

    private static function clave(): string
    {
        $clave = (string) config('app.key');

        if ($clave === '') {
            throw new RuntimeException('Sin APP_KEY no se puede seudonimizar el correo del registro de accesos.');
        }

        return $clave;
    }
}
```

`RegistrarAcceso::alFallar` — reemplazar el cuerpo del arreglo por:

```php
$correo = $evento->credentials['email'] ?? null;

activity()
    ->withProperties($this->contexto() + [
        // (conservar el comentario existente sobre por qué no se guarda el correo)
        'cuenta_hash' => is_string($correo) && trim($correo) !== ''
            ? HuellaDeCuenta::de($correo)
            : null,
    ])
    ->log('ingreso fallido');
```
y `use App\Support\Seguridad\HuellaDeCuenta;`. Docblock de clase: cambiar el punto de `cuenta_hash` a «HMAC-SHA256 … calculado por `HuellaDeCuenta`, el mismo que usa el limitador de «Ingresar»»; el resto (ip_hash no es HMAC, rotación de APP_KEY) se conserva.
Compatibilidad: `filled($correo)` y `is_string && trim !== ''` coinciden para strings (`filled('  ')` es false); el cambio solo evita el `(string)` de un array.

`Ingresar::llaveDeCuenta`:

```php
public static function llaveDeCuenta(string $correo): string
{
    return 'acceso-panel:cuenta:'.HuellaDeCuenta::de($correo);
}
```
Docblock: «Sin la IP a propósito (…conservar). El correo se normaliza y se firma con `HuellaDeCuenta`, igual que el registro de accesos: en la caché no queda un hash recuperable por diccionario. Al desplegar este cambio la llave cambia y los contadores en curso se reinician; expiran en ≤60 s.» Eliminar la frase falsa sobre «/login».

### 1.3 Verificación y criterios

```
$PEST tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```
Esperado: todo en verde (HuellaDeCuentaTest 7, RegistroDeAccesosTest 8, UnaSolaPuertaDeAccesoTest sin regresiones; en particular los tests de tope por cuenta que usan `Ingresar::llaveDeCuenta`).

Criterios de aceptación:
- `grep -rn "sha1(strtolower" app` sin resultados; la única fórmula `hash_hmac(... mb_strtolower` está en `HuellaDeCuenta`.
- Los tests viejos de `RegistroDeAccesosTest` (que calculan el HMAC a mano) siguen en verde sin editarse: prueba de que la fórmula no cambió.
- Revertir `llaveDeCuenta` a sha1 hace fallar `HuellaDeCuentaTest` (comprobarlo una vez y volver a aplicar).

Commit (mensaje en español, sin atribución de IA): `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php app/Listeners/RegistrarAcceso.php app/Filament/Pages/Auth/Ingresar.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php -m "fix(ferias): la huella del correo es una sola y con clave, también en el limitador de ingreso"`

---

## Tarea 2: migración de datos que seudonimiza los correos en claro del registro (hallazgo 1)

**Zona sensible: migración de datos sobre `activity_log` (se ejecuta en producción en el siguiente despliegue; NO se ejecuta aquí contra producción).**

Archivos:
- CREAR `database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php`
- CREAR `tests/Feature/SeudonimizarCorreosDelRegistroTest.php`

### 2.1 Test primero (ROJO)

```php
<?php

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Auth\Events\Failed;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;

/**
 * Los intentos fallidos registrados ANTES de guardar solo la huella (commits
 * ea4e7a7..c0333ad) conservan el correo en claro en properties->cuenta, hasta
 * 365 días y en cada respaldo. La migración los pasa a cuenta_hash y borra el
 * correo, con la misma huella que calcula el listener hoy.
 */
uses(RefreshDatabase::class);

const MIGRACION_CUENTAS = 'migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php';

function migracionDeCuentas(): object
{
    return require database_path(MIGRACION_CUENTAS);
}

/** @param array<string, mixed> $propiedades */
function filaDeActividad(string $descripcion, array $propiedades): int
{
    return DB::table('activity_log')->insertGetId([
        'log_name' => 'default',
        'description' => $descripcion,
        'properties' => json_encode($propiedades, JSON_UNESCAPED_UNICODE),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

/** @return array<string, mixed> */
function propiedadesDe(int $id): array
{
    return json_decode((string) DB::table('activity_log')->where('id', $id)->value('properties'), true);
}

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('reemplaza el correo en claro por su huella y conserva el resto de las propiedades', function () {
    $id = filaDeActividad('ingreso fallido', [
        'ip_hash' => 'abc123',
        'dispositivo' => 'computador',
        'cuando' => '2026-09-01 10:00:00',
        'cuenta' => '  Quien@Ejemplo.cl ',
    ]);

    migracionDeCuentas()->up();

    $props = propiedadesDe($id);

    expect($props)->not->toHaveKey('cuenta')
        ->and($props['cuenta_hash'])->toBe(HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->and($props['ip_hash'])->toBe('abc123')
        ->and($props['dispositivo'])->toBe('computador')
        ->and($props['cuando'])->toBe('2026-09-01 10:00:00')
        ->and((string) DB::table('activity_log')->where('id', $id)->value('properties'))
        ->not->toContain('Quien@Ejemplo.cl')
        ->not->toContain('quien@ejemplo.cl');
});

it('la huella de la migración es idéntica a la que guarda el listener hoy', function () {
    // Con tilde y mayúsculas: la diferencia strtolower/mb_strtolower que había
    // entre el listener y el limitador.
    event(new Failed('web', null, ['email' => 'ÑANDÚ@Ejemplo.cl']));
    $delListener = Activity::query()->where('description', 'ingreso fallido')->latest('id')->first()
        ->properties['cuenta_hash'];

    $id = filaDeActividad('ingreso fallido', ['cuenta' => ' ñandú@ejemplo.CL ']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($id)['cuenta_hash'])->toBe($delListener);
});

it('es idempotente: correrla dos veces deja lo mismo', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl', 'ip_hash' => 'x']);

    migracionDeCuentas()->up();
    $primera = DB::table('activity_log')->where('id', $id)->value('properties');

    migracionDeCuentas()->up();
    $segunda = DB::table('activity_log')->where('id', $id)->value('properties');

    expect($segunda)->toBe($primera);
});

it('no toca las filas que ya guardan solo la huella ni las de otro tipo', function () {
    $huellaVigente = filaDeActividad('ingreso fallido', ['cuenta_hash' => HuellaDeCuenta::de('ya@ejemplo.cl'), 'ip_hash' => 'x']);
    $ingreso = filaDeActividad('ingreso', ['ip_hash' => 'x']);
    // Un registro de cambios de modelo con una columna «cuenta» anidada NO es el correo del intento.
    $cambio = filaDeActividad('updated', ['attributes' => ['cuenta' => 'dato-de-negocio']]);

    $antes = DB::table('activity_log')->whereIn('id', [$huellaVigente, $ingreso, $cambio])->orderBy('id')->pluck('properties', 'id')->all();

    migracionDeCuentas()->up();

    $despues = DB::table('activity_log')->whereIn('id', [$huellaVigente, $ingreso, $cambio])->orderBy('id')->pluck('properties', 'id')->all();

    expect($despues)->toBe($antes);
});

it('si ya había huella y quedó el correo, conserva la huella y borra el correo', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl', 'cuenta_hash' => 'huella-previa']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($id))->not->toHaveKey('cuenta')
        ->and(propiedadesDe($id)['cuenta_hash'])->toBe('huella-previa');
});

it('un correo vacío, nulo o que no es texto se borra y no genera huella', function () {
    $nulo = filaDeActividad('ingreso fallido', ['cuenta' => null, 'ip_hash' => 'x']);
    $vacio = filaDeActividad('ingreso fallido', ['cuenta' => '   ', 'ip_hash' => 'x']);
    $lista = filaDeActividad('ingreso fallido', ['cuenta' => ['a@b.cl'], 'ip_hash' => 'x']);

    migracionDeCuentas()->up();

    foreach ([$nulo, $vacio, $lista] as $id) {
        $props = propiedadesDe($id);
        expect($props['cuenta'] ?? null)->toBeNull()
            ->and($props['cuenta_hash'] ?? null)->toBeNull()
            ->and($props['ip_hash'])->toBe('x');
    }

    expect((string) DB::table('activity_log')->where('id', $lista)->value('properties'))->not->toContain('a@b.cl');
});

it('procesa por lotes: más filas que el tamaño del lote quedan todas limpias', function () {
    // 1203 filas = tres lotes de 500 con resto. Se insertan en bloques para que el test sea rápido.
    $ahora = now();
    foreach (array_chunk(range(1, 1203), 300) as $bloque) {
        DB::table('activity_log')->insert(array_map(fn (int $n): array => [
            'log_name' => 'default',
            'description' => 'ingreso fallido',
            'properties' => json_encode(['cuenta' => "persona{$n}@ejemplo.cl", 'ip_hash' => 'x']),
            'created_at' => $ahora,
            'updated_at' => $ahora,
        ], $bloque));
    }

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->where('properties', 'like', '%@ejemplo.cl%')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%"cuenta"%')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%cuenta_hash%')->count())->toBe(1203);

    $ultima = DB::table('activity_log')->orderByDesc('id')->first();
    expect(json_decode($ultima->properties, true)['cuenta_hash'])->toBe(HuellaDeCuenta::de('persona1203@ejemplo.cl'));
});

it('no cambia las fechas de la fila', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    DB::table('activity_log')->where('id', $id)->update(['created_at' => '2026-01-02 03:04:05', 'updated_at' => '2026-01-02 03:04:05']);

    migracionDeCuentas()->up();

    $fila = DB::table('activity_log')->where('id', $id)->first();
    expect($fila->created_at)->toBe('2026-01-02 03:04:05')->and($fila->updated_at)->toBe('2026-01-02 03:04:05');
});

it('con filas por limpiar y sin APP_KEY aborta en vez de calcular huellas con llave vacía', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    config(['app.key' => '']);

    expect(fn () => migracionDeCuentas()->up())->toThrow(RuntimeException::class, 'APP_KEY');

    // El correo sigue ahí: no se perdió ni se "limpió" mal.
    expect(propiedadesDe($id)['cuenta'])->toBe('quien@ejemplo.cl');
});

it('sin filas por limpiar no necesita APP_KEY (migrate:fresh, build de imagen)', function () {
    filaDeActividad('ingreso', ['ip_hash' => 'x']);
    config(['app.key' => '']);

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->count())->toBe(1);
});

it('down no hace nada: el correo en claro no se reconstruye', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta_hash' => 'h']);

    migracionDeCuentas()->down();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'h']);
});
```

Comando (rojo: el archivo de migración no existe, `require` falla en cada test):
```
$PEST tests/Feature/SeudonimizarCorreosDelRegistroTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```

### 2.2 Implementación mínima

`database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php` (estilo de `2026_10_09_120000_olvidar_codigos_mfa_en_claro.php`; la migración queda DESPUÉS de todas las existentes, la última era `2026_10_09_…`):

```php
<?php

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Pasa a huella los correos intentados que quedaron EN CLARO en el registro de accesos.
 * (docblock en castellano: contexto de ea4e7a7..c0333ad, 365 días de retención y respaldos;
 *  que la huella es la de HuellaDeCuenta, la misma del listener; que solo toca
 *  `properties->cuenta` de filas «ingreso fallido»; idempotente; sin vuelta atrás;
 *  los respaldos anteriores conservan el correo hasta su rotación.)
 */
return new class extends Migration
{
    private const int LOTE = 500;

    public function up(): void
    {
        $conexion = config('activitylog.database_connection');
        $tabla = (string) config('activitylog.table_name');

        if (! Schema::connection($conexion)->hasTable($tabla)) {
            return;
        }

        DB::connection($conexion)
            ->table($tabla)
            ->select(['id', 'properties'])
            ->where('description', 'ingreso fallido')
            ->whereNotNull('properties->cuenta')
            ->chunkById(self::LOTE, function (Collection $filas) use ($conexion, $tabla): void {
                foreach ($filas as $fila) {
                    $propiedades = json_decode((string) $fila->properties, true);

                    if (! is_array($propiedades) || ! array_key_exists('cuenta', $propiedades)) {
                        continue;
                    }

                    $correo = $propiedades['cuenta'];
                    unset($propiedades['cuenta']);

                    // Si ya había huella (fila medio migrada), se conserva: no se recalcula.
                    if (! array_key_exists('cuenta_hash', $propiedades)) {
                        $propiedades['cuenta_hash'] = is_string($correo) && trim($correo) !== ''
                            ? HuellaDeCuenta::de($correo)   // lanza RuntimeException si no hay APP_KEY
                            : null;
                    }

                    DB::connection($conexion)->table($tabla)->where('id', $fila->id)->update([
                        'properties' => json_encode($propiedades, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR),
                    ]);
                }
            });
    }

    /** No hay vuelta atrás: el correo en claro es justo lo que no debe conservarse. */
    public function down(): void {}
};
```

Notas para el constructor:
- No se pasa `updated_at` en el `update()` con query builder: no se toca solo (el builder no lo hace), el test «no cambia las fechas» lo comprueba.
- `chunkById` es seguro aunque la propia consulta se vacíe al actualizar: pagina por `id > último`, no por offset. No usar `chunk()`, que saltaría filas.
- La llave sale perezosa de `HuellaDeCuenta::de()`: solo se invoca con una fila que lo necesita (test «sin filas… no necesita APP_KEY»). Si una excepción corta el lote, las filas ya actualizadas están limpias y las demás intactas; la migración no queda registrada y se puede reintentar (idempotente).
- Verificar con `->toSql()` (una sola vez, en tinker o en un dd temporal que NO se commitea) que `whereNotNull('properties->cuenta')` genera `json_extract(`properties`, '$."cuenta"') is not null` en MariaDB. Si en la MariaDB de pruebas no filtra bien, sustituir por `->where('properties', 'like', '%"cuenta"%')` (más ancho, igualmente correcto porque el PHP re-comprueba `array_key_exists`) y que el test lo siga cubriendo. No usar SQLite para estos tests.
- Un valor `"cuenta": null` (JSON null) puede o no casar con el `whereNotNull` según el motor; no es PII y el test lo acepta en ambos casos (`$props['cuenta'] ?? null` es null).
- Tipos para PHPStan 8: `$fila` es `stdClass` (usar `(string) $fila->properties`, `(int)` donde haga falta); `$conexion` es `?string`. Si PHPStan se queja de `config()` mixed, castear con `is_string(...) ? ... : null`.
- `tests/Feature/SupresionCoherenteConElEsquemaTest.php` parsea todas las migraciones por regex de columnas: esta migración no declara columnas, no debe afectarle; correrlo para confirmar.

### 2.3 Verificación y criterios

```
$PEST tests/Feature/SeudonimizarCorreosDelRegistroTest.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/CodigoMfaHasheadoTest.php tests/Feature/SupresionCoherenteConElEsquemaTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```
Esperado: todo en verde (SeudonimizarCorreosDelRegistroTest: 11 tests).

Criterios de aceptación:
- Tras `up()` ninguna fila `ingreso fallido` conserva `properties->cuenta` con texto; `cuenta_hash` == `HuellaDeCuenta::de(correo)` == lo que el listener guarda hoy.
- Segunda ejecución no cambia ninguna fila (test de idempotencia por igualdad de JSON).
- 1203 filas se procesan por `chunkById` de 500 (sin `->get()` de toda la tabla).
- Confirmar que el test detecta el defecto: comentar el `unset($propiedades['cuenta'])` provisionalmente y ver rojo; restaurar.
- `php artisan migrate:fresh --force` (con `DB_HOST=127.0.0.1 DB_PORT=8002` y una base de pruebas) corre la migración sin filas y sin errores.

Commit: `git commit --only -- database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php tests/Feature/SeudonimizarCorreosDelRegistroTest.php -m "fix(ferias): migración que reemplaza por huella los correos en claro del registro de accesos"`

---

## Tarea 3: verificación global estática (sin cambios de código salvo lo que Pint corrija)

```
$PHP vendor/bin/pint --test app/Support/Seguridad/HuellaDeCuenta.php app/Listeners/RegistrarAcceso.php app/Filament/Pages/Auth/Ingresar.php database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/SeudonimizarCorreosDelRegistroTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
$PHP vendor/bin/phpstan analyse --memory-limit=2G 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```
Esperado: Pint `{"tool":"pint","result":"passed"}`; PHPStan nivel 8 `[OK] No errors`. Si Pint reordena imports (`ordered_imports`, ya pasó en el plan anterior), aplicar `vendor/bin/pint <archivo>` y amendar con un commit nuevo `git commit --only -- <rutas>`, no con `--amend` sobre commits ya hechos. Nota: PHPStan en este entorno tiene ruido de `PDO::connect` bajo PHP 8.5 en el baseline (ver verificacion.txt anterior); comparar contra la línea base y no tocar lo ajeno.

Suite de seguridad afectada completa (regresión):
```
$PEST --group=seguridad 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
$PEST tests/Feature/ArranqueDeProduccionTest.php 2>&1 | tee -a .superpowers/minimax/pii-log-acceso-2026-10-29/verificacion.txt
```
Esperado: verdes. Además, escáneres del flujo (`red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`) sobre el diff; salida 1 = hallazgo alto, se corrige.

Notas de cierre para el informe (`~/Dev/reports/muni/ferias-api-graneros-pii-log-acceso-2026-10-29.md`):
- Al desplegar, los contadores del limitador por cuenta se reinician (≤60 s); aceptado.
- La migración corre con el `migrate --force` del despliegue y necesita APP_KEY en el entorno (en producción ya la hay: sin ella la app no arranca).
- Los respaldos previos al despliegue conservan el correo hasta su rotación.
- Hallazgo 3 no implementado, con las razones de este plan.

## Fuera de alcance

- Ejecutar la migración en producción o en cualquier entorno remoto (la corre el despliegue normal; este plan no despliega).
- `LOG_HASH_KEY` o cualquier variable de entorno nueva; cambios a `ArranqueDeProduccion.php`, `.env.example`, `config/`.
- Cambiar `ip_hash` ni `llaveDelOrigen` (sha1 de la IP): son hallazgos distintos, no pedidos aquí.
- Limpieza de respaldos, `activitylog:clean`, retención o `routes/console.php`.
- Otros repos del ecosistema (usar `variante-en-ecosistema` después si se quiere propagar).
- `.github/workflows/`, push, PR, merge, publicación.

PLAN_LISTO
