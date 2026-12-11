# Plan: el correo del ingreso fallido no se guarda en claro (scaffold)

Slug: `correo-en-log-2026-10-29`. Repo: `/home/cesar/Dev/muni/scaffold-laravel-filament-pwa`.
Motivo: Ley 21.719 (minimización). Referencia ya hecha en `ferias-api-graneros`: commits `c0333ad` (cuenta_hash) y `b2cc978` (docblock: seudonimización, rotar APP_KEY corta la correlación).

## Estado encontrado al planificar (2026-10-29)

- `git status -sb`: `## develop...origin/develop [detrás 10]`, árbol limpio. Rama actual: `develop`. HEAD detrás del remoto: el ejecutor crea su rama de trabajo desde `develop` actual (p. ej. `bugfix/correo-en-log-2026-10-29`); no tocar `develop`.
- `sesion estado`: "Sin marcador de sesión en: /home/cesar/Dev/muni/scaffold-laravel-filament-pwa". No hay trabajo ajeno detectado. El ejecutor corre `sesion estado .` y `git status` de nuevo antes de empezar (el HEAD puede moverse) y commitea con `git commit --only -- <rutas>`.
- Bóveda `Generado/Graneros/scaffold-laravel-filament-pwa.md`: NO existe (leído `composer.json`, código y tests directamente).
- Versiones reales: PHP `^8.4`, Laravel `^13.0`, `spatie/laravel-activitylog ^4.12` (instalado 4.12.3), Pest `^4.7`, Larastan `^3.10` nivel 8, Pint `^1.13` (sin `pint.json`, preset por defecto). Los hijos web-graneros y dispositivos-graneros ya están en activitylog 5.1.x (ver Propagación).
- DB de la suite: MariaDB `sistema_test` (`phpunit.xml` fuerza `DB_DATABASE`; CI usa servicio mariadb 127.0.0.1:3306, usuario `sistema`). La suite necesita MariaDB accesible; el ejecutor la levanta como hace el CI (`.github/workflows/ci.yml:70-78`) o con el compose del repo. Si no hay DB, reportarlo, no inventar sqlite.

## Diagnóstico

1. `app/Listeners/RegistrarAcceso.php:43-48` (`alFallar`): `'cuenta' => $evento->credentials['email'] ?? null` dentro de `withProperties(...)`. Guarda el correo tal cual lo tecleó la persona (incluso un RUT o una contraseña pegada por error en el campo) en `activity_log.properties` en cada login fallido. Dato personal sin necesidad: lo que hace falta es correlacionar intentos contra la misma cuenta. El docblock (líneas 11-21) ya explica por qué la IP no se guarda; el mismo argumento aplica al correo y hoy se contradice.
2. `app/Filament/Pages/Auth/Ingresar.php:236` (`llaveDeCuenta`): `sha1(strtolower(trim($correo)))` sin clave. La llave del limitador vive en la caché (Redis/DB `cache`); quien lea la caché o un volcado recupera los correos por diccionario (SHA-1 sin sal, espacio de correos municipales pequeño). Además `strtolower` es solo ASCII y el registro usará `mb_strtolower`: dos normalizaciones distintas = el bug que ya describe el docblock de líneas 228-232 ("Ana@" y "ana@" dos cupos").
3. Un solo punto de normalización no existe: `Ingresar.php:77` y `:236` normalizan a un lado, `RegistrarAcceso` no normaliza nada. Hay que centralizarlo.
4. Filas ya escritas: todo sistema desplegado desde el scaffold tiene `properties->cuenta` en claro en filas `description = 'ingreso fallido'`. Sin migración de datos, el cambio de código no borra nada.
5. Lo demás verificado limpio: `vendor/muni-graneros/laravel-muni-mfa/src/Support/Auditoria.php` (usa `activity()` pero sin correo); `UserResource` y `Respaldos` no escriben correos de intento. Tests existentes que tocan la llave: `tests/Feature/UnaSolaPuertaDeAccesoTest.php:236` (solo `Ingresar::llaveDeCuenta(...)`, API pública que se conserva) y `tests/Feature/RegistroDeAccesosTest.php:27-35` (afirma `properties['cuenta']` en claro: se reescribe en la Tarea 2).
6. Hallazgo adyacente NO incluido (ver Fuera de alcance): `Ingresar.php:223` `llaveDelOrigen` usa `sha1($ip)` sin clave (IPv4 enumerable).

## Decisiones de diseño (cerradas)

- Helper único: `App\Support\Seguridad\HuellaDeCuenta` (junto a `ArranqueDeProduccion`, `ProxiesDeConfianza`; clase `final`, métodos estáticos, `declare(strict_types=1)`).
- Clave: `(string) config('app.key')` TAL CUAL (con prefijo `base64:` incluido), idéntico a `ferias-api-graneros`, para que la huella del scaffold coincida con la ya desplegada allí.
- Normalización única: `mb_strtolower(trim($correo))`.
- `paraRegistro(?string): ?string`: `hash_hmac('sha256', normalizado, clave)`; `null` si el correo no es "filled" (vacío / solo espacios / null). Mismo valor que ferias (`c0333ad`).
- `paraLimitador(string): string`: `hash_hmac('sha256', 'limitador|'.normalizado, clave)`. Separación de dominio a propósito: la llave de caché NO debe ser igual a `cuenta_hash` del log (quien lea la caché no obtiene un valor buscable en `activity_log`, y viceversa).
- Si `app.key` está vacío no se lanza excepción (Laravel ya aborta antes con `MissingAppKeyException`; lanzar dentro del listener de `Failed` rompería el manejo del fallo de login).
- Seudonimización, no anonimización: el docblock lo dice (texto de `b2cc978` adaptado).
- La migración de datos usa `config('app.key')` del entorno donde corre: en producción es la APP_KEY real. Si se corre con otra clave (CI, local) las huellas no coinciden con las que escribirá la app; se documenta.
- Límite aceptado y documentado: los respaldos anteriores a la migración conservan los correos en claro; el borrado de respaldos viejos es decisión operativa, no de este cambio.

---

## Tarea 1 — Helper `HuellaDeCuenta` (rojo primero)

Archivos:
- crear `tests/Feature/HuellaDeCuentaTest.php`
- crear `app/Support/Seguridad/HuellaDeCuenta.php`

Test (escribir primero; debe fallar con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

/**
 * Una sola forma de reducir un correo a una huella: la usan el registro de
 * accesos y el limitador de intentos, y si cada uno normalizara a su manera
 * «Ana@» y «ana@» serían dos cuentas.
 */
beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('normaliza mayúsculas y espacios antes de calcular la huella', function () {
    expect(HuellaDeCuenta::paraRegistro('  Quien@Ejemplo.cl '))
        ->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'));
});

it('la huella del registro es el HMAC-SHA256 del correo normalizado con la clave de la aplicación', function () {
    expect(HuellaDeCuenta::paraRegistro('Quien@Ejemplo.cl'))
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('normaliza también letras no ASCII', function () {
    // strtolower no toca la «Ñ»; mb_strtolower sí.
    expect(HuellaDeCuenta::paraRegistro('NUÑEZ@Ejemplo.cl'))
        ->toBe(HuellaDeCuenta::paraRegistro('nuñez@ejemplo.cl'));
});

it('cuentas distintas dan huellas distintas', function () {
    expect(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))
        ->not->toBe(HuellaDeCuenta::paraRegistro('otra@ejemplo.cl'));
});

it('cambiar la clave de la aplicación cambia la huella', function () {
    $antes = HuellaDeCuenta::paraRegistro('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))->not->toBe($antes);
});

it('sin correo no hay huella', function (?string $correo) {
    expect(HuellaDeCuenta::paraRegistro($correo))->toBeNull();
})->with([null, '', '   ']);

it('la llave del limitador no es la huella del registro ni un SHA-1 sin clave', function () {
    $limitador = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');

    expect($limitador)->toMatch('/^[0-9a-f]{64}$/')
        ->and($limitador)->not->toBe(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))
        ->and($limitador)->not->toBe(sha1('una@ejemplo.cl'))
        ->and(HuellaDeCuenta::paraLimitador('  UNA@ejemplo.cl '))->toBe($limitador);
});

it('la llave del limitador depende de la clave de la aplicación', function () {
    $antes = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))->not->toBe($antes);
});
```

Implementación mínima (`app/Support/Seguridad/HuellaDeCuenta.php`):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no guardar ni dejar en la caché el
 * correo mismo (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 *   Es lo que va en `activity_log.properties.cuenta_hash` y permite contar
 *   intentos contra la misma cuenta sin leer el correo.
 * - `paraLimitador`: la misma construcción con otro dominio ('limitador|'), para
 *   que la llave de la caché no sirva de pista en el registro ni al revés.
 *
 * Es SEUDONIMIZACIÓN, no anonimización: quien tenga APP_KEY puede calcular la
 * huella de un correo conocido y reconocerla. Siguen siendo datos personales.
 * Rotar APP_KEY corta la correlación (APP_PREVIOUS_KEYS solo sirve para
 * descifrar, no para estas huellas).
 *
 * La normalización es una sola, aquí: minúsculas multibyte y sin espacios
 * alrededor.
 */
final class HuellaDeCuenta
{
    public static function paraRegistro(?string $correo): ?string
    {
        if (! filled($correo)) {
            return null;
        }

        return self::hmac(self::normalizar($correo));
    }

    public static function paraLimitador(string $correo): string
    {
        return self::hmac('limitador|'.self::normalizar($correo));
    }

    private static function normalizar(string $correo): string
    {
        return mb_strtolower(trim($correo));
    }

    private static function hmac(string $mensaje): string
    {
        return hash_hmac('sha256', $mensaje, (string) config('app.key'));
    }
}
```

Verificación: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`. Salida esperada: 8 tests (10 con dataset) en verde, 0 fallos. Confirmar antes el rojo (clase inexistente).

Criterios: un solo lugar con `mb_strtolower(trim(...))`; `paraRegistro` coincide byte a byte con el valor de `ferias-api-graneros` para la misma APP_KEY; PHPStan nivel 8 sin errores en el archivo.
Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta: normalización única para registro y limitador"`.

## Tarea 2 — `RegistrarAcceso` guarda `cuenta_hash`

Archivos: `tests/Feature/RegistroDeAccesosTest.php` (reescribir el test de `:27-35`), `app/Listeners/RegistrarAcceso.php`.

Test primero. Reemplazar `it('deja constancia de un intento fallido, con la cuenta contra la que fue', ...)` por (imports ya existentes: `Failed`, `Activity`; añadir `use App\Support\Seguridad\HuellaDeCuenta;`):

```php
it('registra una huella correlacionable sin guardar el correo crudo', function () {
    // Saber contra qué cuenta iban diez intentos fallidos hace falta; el correo
    // es dato personal (Ley 21.719). Para correlacionar basta la huella.
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    event(new Failed('web', null, ['email' => '  Quien@Ejemplo.cl ']));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties['cuenta_hash'])
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($registro->properties->toJson())->not->toContain('Quien@Ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('quien@ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});

it('no crea una huella de cuenta cuando el fallo no trae correo', function () {
    event(new Failed('web', null, []));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});

it('un correo que no es texto no revienta ni se guarda', function () {
    event(new Failed('web', null, ['email' => ['no', 'es', 'texto']]));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull();
});

it('las huellas de cuentas distintas son distintas', function () {
    event(new Failed('web', null, ['email' => 'una@ejemplo.cl']));
    event(new Failed('web', null, ['email' => 'otra@ejemplo.cl']));

    $huellas = Activity::query()->where('description', 'ingreso fallido')->orderBy('id')->get()
        ->map(fn (Activity $a) => $a->properties['cuenta_hash']);

    expect($huellas)->toHaveCount(2)->and($huellas[0])->not->toBe($huellas[1]);
});
```

Rojo esperado: `cuenta_hash` indefinido / `"cuenta"` presente.

Implementación (`alFallar`, líneas 43-48):

```php
    public function alFallar(Failed $evento): void
    {
        $correo = $evento->credentials['email'] ?? null;

        activity()
            ->withProperties($this->contexto() + [
                // El correo intentado NO se guarda (dato personal, Ley 21.719):
                // se guarda su huella, que alcanza para ver contra qué cuenta
                // fueron diez intentos seguidos. Ver HuellaDeCuenta.
                'cuenta_hash' => HuellaDeCuenta::paraRegistro(is_string($correo) ? $correo : null),
            ])
            ->log('ingreso fallido');
    }
```

Añadir `use App\Support\Seguridad\HuellaDeCuenta;` y, al final del docblock de clase, el párrafo de seudonimización (copiar la sustancia de `b2cc978`): `cuenta_hash` = HMAC-SHA256 del correo normalizado con APP_KEY; `ip_hash` = SHA-256 de `APP_KEY|ip` (sal secreta, NO un HMAC); ambas seudonimización (quien tenga APP_KEY las recalcula, siguen siendo datos personales); rotar APP_KEY corta la correlación (APP_PREVIOUS_KEYS no aplica).

Verificación: `./vendor/bin/pest tests/Feature/RegistroDeAccesosTest.php 2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt` → todo verde (los tests de ingreso y salida existentes siguen verdes). Probar que el test detecta el bug: revertir temporalmente a `'cuenta' => ...` y confirmar rojo, restaurar.
Criterios: ninguna propiedad `cuenta` queda escrita; `ip_hash` intacto.
Commit: `git commit --only -- app/Listeners/RegistrarAcceso.php tests/Feature/RegistroDeAccesosTest.php -m "El ingreso fallido guarda la huella de la cuenta, no el correo (Ley 21.719)"`.

## Tarea 3 — Llave del limitador con clave

Archivos: `tests/Feature/LimiteDeIntentosDelPanelTest.php` (añadir; leer antes su estructura y estilo y seguirlo), `app/Filament/Pages/Auth/Ingresar.php:234-237`.

Test primero (en `LimiteDeIntentosDelPanelTest.php` o archivo nuevo `tests/Feature/LlaveDeCuentaDelLimitadorTest.php` si ese archivo exige estado de DB que no hace falta):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

it('la llave del limitador por cuenta no contiene el SHA-1 del correo', function () {
    $llave = Ingresar::llaveDeCuenta('Victima@Ejemplo.test');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($llave)->not->toContain(sha1('victima@ejemplo.test'));
});

it('mayúsculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'));
});

it('otra clave de aplicación da otra llave: un volcado de la caché no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});
```

Rojo esperado: la llave actual es `sha1(...)`.

Implementación (`Ingresar.php:234-237`):

```php
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```
Añadir `use App\Support\Seguridad\HuellaDeCuenta;` y actualizar el docblock (líneas 228-232): la normalización y la clave viven en `HuellaDeCuenta`; "sin la IP a propósito" se conserva. No tocar `llaveDelOrigen`.

Verificación: `./vendor/bin/pest tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php 2>&1 | tee -a .../verificacion.txt` → verde. `UnaSolaPuertaDeAccesoTest.php:236` sigue funcionando porque usa la API pública.
Criterios: el bloqueo por cuenta sigue cruzando direcciones IP; el único `sha1(strtolower(...))` del repo desaparece (`grep -rn "sha1(strtolower" app` vacío).
Efecto de despliegue a documentar: los contadores en curso del limitador se reinician una vez (inocuo, ventana de 60 s).
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/... -m "La llave del limitador por cuenta lleva clave, no SHA-1 del correo"`.

## Tarea 4 — Migración de datos idempotente por lotes

Archivos:
- crear `tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php`
- crear `database/migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php`

Reglas de la migración:
- Tabla fija `activity_log` (los sistemas hijos usan nombre fijo; ver comentario en `dispositivos-graneros/database/migrations/2026_06_02_124830_create_activity_log_table.php:13`). Si `Schema::hasTable('activity_log')` es falso, `return`.
- Solo filas `description = 'ingreso fallido'` cuyo `properties` contenga la clave `"cuenta"` (`where('properties','like','%"cuenta"%')`; la clave es ASCII, así que el LIKE vale aunque el JSON escape unicode). No depende de columnas de activitylog 5 (`attribute_changes`): solo toca `properties`, por lo que sirve con 4.x y 5.x.
- `chunkById(500, ...)` (seguro aunque el UPDATE saque la fila del filtro).
- Por fila: `json_decode(..., true)`; si no es array, saltar. Si `cuenta` es string con `filled`, `cuenta_hash = HuellaDeCuenta::paraRegistro($cuenta)` salvo que la fila ya tenga `cuenta_hash` (se conserva). Siempre `unset($props['cuenta'])`. Escribir `properties` con `json_encode($props, JSON_UNESCAPED_UNICODE|JSON_UNESCAPED_SLASHES)`. No tocar `updated_at` ni otras claves.
- Idempotente: segunda corrida no encuentra filas con `"cuenta"` (y no cambia nada). Re-ejecutable tras un corte a medias.
- `down()` vacío con docblock: no hay vuelta atrás (el correo en claro es justo lo que se quiere olvidar).
- No usa transacción global (lotes cortos; tabla de bitácora puede ser grande).
- Sin DDL, sin ventana de mantenimiento.

Test primero (usa `RefreshDatabase`, inserta con `DB::table('activity_log')`, carga la migración con `require database_path('migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php')` como en `CodigoMfaHasheadoTest.php:135`):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

const MIGRACION_CUENTA_HASH = 'migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php';

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

function filaDeBitacora(string $descripcion, array|string|null $propiedades): int
{
    return DB::table('activity_log')->insertGetId([
        'description' => $descripcion,
        'properties' => is_array($propiedades) ? json_encode($propiedades) : $propiedades,
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

function propiedadesDe(int $id): ?array
{
    $json = DB::table('activity_log')->where('id', $id)->value('properties');

    return $json === null ? null : json_decode((string) $json, true);
}

it('convierte el correo en claro de los ingresos fallidos en su huella', function () {
    $id = filaDeBitacora('ingreso fallido', [
        'ip_hash' => 'abc', 'dispositivo' => 'computador', 'cuando' => '2026-10-01 10:00:00',
        'cuenta' => '  Quien@Ejemplo.cl ',
    ]);

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    $props = propiedadesDe($id);
    expect($props)->not->toHaveKey('cuenta')
        ->and($props['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($props['cuenta_hash'])->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($props['ip_hash'])->toBe('abc')
        ->and($props['dispositivo'])->toBe('computador')
        ->and($props['cuando'])->toBe('2026-10-01 10:00:00');
    expect(DB::table('activity_log')->where('id', $id)->value('properties'))
        ->not->toContain('Quien@Ejemplo.cl')->not->toContain('quien@ejemplo.cl');
});

it('es idempotente: una segunda corrida no cambia nada', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    $migracion = require database_path(MIGRACION_CUENTA_HASH);

    $migracion->up();
    $despues = DB::table('activity_log')->where('id', $id)->value('properties');
    $migracion->up();

    expect(DB::table('activity_log')->where('id', $id)->value('properties'))->toBe($despues);
});

it('no toca otras filas de la bitácora ni otras propiedades', function () {
    $ingreso = filaDeBitacora('ingreso', ['ip_hash' => 'x', 'cuenta' => 'no-deberia-existir@ejemplo.cl']);
    $otra = filaDeBitacora('updated', ['attributes' => ['name' => 'Ana']]);
    $sinProps = filaDeBitacora('ingreso fallido', null);
    $sinCuenta = filaDeBitacora('ingreso fallido', ['ip_hash' => 'y', 'cuenta_hash' => 'ya-hecha']);
    $antes = DB::table('activity_log')->whereIn('id', [$ingreso, $otra, $sinProps, $sinCuenta])->orderBy('id')->get()->toArray();

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    expect(DB::table('activity_log')->whereIn('id', [$ingreso, $otra, $sinProps, $sinCuenta])->orderBy('id')->get()->toArray())
        ->toEqual($antes);
});

it('una fila con cuenta nula o vacía pierde la clave y no inventa huella', function () {
    $nula = filaDeBitacora('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => null]);
    $vacia = filaDeBitacora('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => '   ']);

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    foreach ([$nula, $vacia] as $id) {
        expect(propiedadesDe($id))->not->toHaveKey('cuenta')->not->toHaveKey('cuenta_hash')
            ->and(propiedadesDe($id)['ip_hash'])->toBe('x');
    }
});

it('si la fila ya tiene huella, se conserva y solo se quita el correo', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl', 'cuenta_hash' => 'previa']);

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'previa']);
});

it('un JSON corrupto se deja como está y no detiene la migración', function () {
    $mala = filaDeBitacora('ingreso fallido', '"cuenta" no es json {');
    $buena = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    expect(DB::table('activity_log')->where('id', $mala)->value('properties'))->toBe('"cuenta" no es json {')
        ->and(propiedadesDe($buena))->toHaveKey('cuenta_hash')->not->toHaveKey('cuenta');
});

it('procesa por lotes: más filas que el tamaño de lote quedan todas convertidas', function () {
    $ids = collect(range(1, 1203))->map(fn (int $i) => filaDeBitacora('ingreso fallido', ['cuenta' => "u{$i}@ejemplo.cl"]));

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    expect(DB::table('activity_log')->where('properties', 'like', '%"cuenta"%')->count())->toBe(0)
        ->and(propiedadesDe($ids->last())['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('u1203@ejemplo.cl'));
});

it('sin tabla de bitácora no hace nada', function () {
    Schema::dropIfExists('activity_log');

    (require database_path(MIGRACION_CUENTA_HASH))->up();

    expect(Schema::hasTable('activity_log'))->toBeFalse();
});
```
(Añadir `use Illuminate\Support\Facades\Schema;`. Si Pest se queja de la `const` global al correr junto a otros archivos, usar una función `rutaDeMigracion()` en su lugar. Los helpers `filaDeBitacora`/`propiedadesDe` deben tener nombres únicos en la suite: `grep -rn "function filaDeBitacora\|function propiedadesDe" tests` antes de crear.)
Último test mueve el esquema: con `RefreshDatabase` el DDL en MariaDB commitea implícitamente; ponerlo AL FINAL del archivo y, si contamina otros tests, borrarlo y cubrir el `hasTable` con una comprobación de lectura del código (no es crítico).

Rojo: el archivo de migración no existe (`require` falla).

Implementación (esqueleto, estilo de `2026_10_09_120000_olvidar_codigos_mfa_en_claro.php`):

```php
<?php

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Cambia el correo en claro de los ingresos fallidos por su huella.
 * (docblock: por qué; usa app.key del entorno que corre la migración; los
 * respaldos previos conservan el correo; sin vuelta atrás; idempotente.)
 */
return new class extends Migration
{
    public function up(): void
    {
        if (! Schema::hasTable('activity_log')) {
            return;
        }

        DB::table('activity_log')
            ->where('description', 'ingreso fallido')
            ->where('properties', 'like', '%"cuenta"%')
            ->chunkById(500, function ($filas): void {
                foreach ($filas as $fila) {
                    $propiedades = json_decode((string) $fila->properties, true);

                    if (! is_array($propiedades) || ! array_key_exists('cuenta', $propiedades)) {
                        continue;
                    }

                    $cuenta = $propiedades['cuenta'];
                    unset($propiedades['cuenta']);

                    if (! isset($propiedades['cuenta_hash'])) {
                        $huella = HuellaDeCuenta::paraRegistro(is_string($cuenta) ? $cuenta : null);
                        if ($huella !== null) {
                            $propiedades['cuenta_hash'] = $huella;
                        }
                    }

                    DB::table('activity_log')->where('id', $fila->id)->update([
                        'properties' => json_encode($propiedades, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES),
                    ]);
                }
            });
    }

    public function down(): void {}
};
```
Cuidado con el caso JSON corrupto: la fila queda en el filtro LIKE pero `chunkById` avanza por id, así que no hay bucle. `json_encode` de `[]` da `[]`: si tras quitar `cuenta` queda vacío escribir `null` (`$propiedades === [] ? null : json_encode(...)`) y ajustar el test "cuenta nula" (que conserva `ip_hash`, así que no aplica; añadir un caso con solo `cuenta` si se implementa esa rama).
Nota: la migración usa una clase de `App\` desde `database/migrations`; si en el futuro `HuellaDeCuenta` cambia, la migración cambia de comportamiento. Aceptado (es pura y estable); alternativa si el revisor la prefiere: calcular el HMAC inline en la migración con un comentario que apunte al helper.

Verificación: `./vendor/bin/pest tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php 2>&1 | tee -a .../verificacion.txt` → verde. Además prueba manual contra una base de desarrollo desechable con filas sembradas (NO producción): correr `php artisan migrate --pretend` solo para ver que carga, y la migración dos veces.
Criterios: tras la migración no queda ninguna fila con `"cuenta"` en `ingreso fallido`; segunda corrida no cambia nada; no toca otros `description`.
Commit: `git commit --only -- database/migrations/2026_10_29_120000_* tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php -m "Migración: ingresos fallidos viejos pasan de correo en claro a cuenta_hash"`.

## Tarea 5 — SQL de revisión, CHANGELOG, el generador la lleva, verificación global

Archivos:
- crear `docs/migraciones/2026-10-29-seudonimizar-correo-ingresos-fallidos.sql.txt`, mismo formato que `docs/migraciones/2026-10-09-olvidar-codigos-mfa-en-claro.sql.txt` (QUÉ CAMBIA / PRERREQUISITOS / DESPLIEGUE / VERIFICACIÓN / REVERSA). Contenido clave: "Estado: NO APLICADA A PRODUCCIÓN"; es un UPDATE por lotes de `properties` en `activity_log`; PRERREQUISITO crítico: correr con la APP_KEY de producción (si no, las huellas no coinciden con las que escribe la app); respaldo previo; `APLICAR_MIGRACIONES=true` solo para ese despliegue (desplegar.yml se detiene si hay migraciones pendientes); consulta de verificación `SELECT COUNT(*) FROM activity_log WHERE description='ingreso fallido' AND properties LIKE '%"cuenta"%';` debe dar 0; sin reversa; aviso de que los respaldos viejos conservan el correo; rotar APP_KEY corta la correlación; los contadores del limitador se reinician una vez.
- crear `tests/Generador/LaHuellaDeCuentaViajaAlProyectoTest.php`, patrón de `tests/Generador/LaHuellaMfaViajaAlProyectoTest.php` (dataset con `app/Support/Seguridad/HuellaDeCuenta.php`, la migración y el `.sql.txt`; afirma `file_exists(base_path($archivo))` y `Exclusiones::delArbolBase()->dejaAfuera($archivo)` es false).
- editar `CHANGELOG.md`, sección `## Sin publicar` → `### Seguridad`: entrada "El correo del ingreso fallido ya no se guarda en claro" (listener, helper, llave del limitador, migración, SQL de revisión; cita Ley 21.719; aclara seudonimización y APP_KEY).

Test primero: el de Generador (rojo porque los archivos del `.sql.txt` no existen todavía).

Verificación global (todo con `2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`):
1. `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php tests/Generador/LaHuellaDeCuentaViajaAlProyectoTest.php` → verde.
2. Suite completa `./vendor/bin/pest` (excluir el grupo `lento` solo si el CI también lo hace en ese paso; reportar qué se excluyó) → sin fallos nuevos respecto de `develop`.
3. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors` (nivel 8; `HuellaDeCuenta` y el listener tipados; ojo con `$evento->credentials['email']` mixed: ya cubierto por `is_string`).
4. `./vendor/bin/pint --test` (o `pint --dirty` y luego `--test`) → sin diferencias en los archivos tocados.
5. `grep -rn "'cuenta' *=>\|sha1(strtolower" app` → sin resultados.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = corregir.
7. `git diff develop --stat` mostrado en el informe.
Criterios finales: tests en verde, PHPStan y Pint limpios, ninguna escritura de correo en claro en `activity_log` ni en la caché del limitador.
Revisión: `bash $S/claude-arquitecto.sh revisar correo-en-log-2026-10-29`. Reportar al cierre: la migración NO se ejecutó en ningún entorno real.
Commit: `git commit --only -- docs/migraciones/2026-10-29-* tests/Generador/LaHuellaDeCuentaViajaAlProyectoTest.php CHANGELOG.md -m "Doc y candado del generador para la huella de cuenta"`.

## Propagación

Verificado con grep el 2026-10-29. NO se tocan en este plan; la propagación la hace el agente `propagador`, repo por repo, rama nueva y test en cada uno, sin push ni PR. En los tres repos la ruta del patrón es la misma que en el scaffold. Estado git al verificar (no es del scaffold; el propagador lo revisa de nuevo):

| Repo | Listener (correo en claro) | Llave del limitador (SHA-1) | Tests que tocan la llave / el registro | Estado git observado |
|---|---|---|---|---|
| `web-graneros` | `app/Listeners/RegistrarAcceso.php:45` | `app/Filament/Pages/Auth/Ingresar.php:231` (método `llaveDeCuenta` en :229; uso en :77) | `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-87,90-91,129,141` (llave); NO tiene `RegistroDeAccesosTest.php` ni `LimiteDeIntentosDelPanelTest.php` | `develop`, detrás 9; `.githooks/strix-guard.sha256` modificado (trabajo ajeno) y `.worktrees/` sin seguimiento |
| `dispositivos-graneros` | `app/Listeners/RegistrarAcceso.php:45` | `app/Filament/Pages/Auth/Ingresar.php:236` (método en :234; uso en :77) | `tests/Feature/RegistroDeAccesosTest.php:27-35` (afirma `properties['cuenta']` en claro: reescribir); `tests/Feature/UnaSolaPuertaDeAccesoTest.php:236`; `tests/Feature/LimiteDeIntentosDelPanelTest.php` | `develop`, detrás 9; `.githooks/strix-guard.sha256` modificado (ajeno) |
| `ferias-api-despliegue-20261026` | `app/Listeners/RegistrarAcceso.php:45` | `app/Filament/Pages/Auth/Ingresar.php:236` (método en :234; uso en :77) | `tests/Feature/RegistroDeAccesosTest.php` (afirma `cuenta` en claro; reescribir), `UnaSolaPuertaDeAccesoTest.php:236`, `LimiteDeIntentosDelPanelTest.php` | rama `hotfix/codex-ghcr-ferias-isla`, al día con su remoto, limpio |

(Referencia ya corregida, no propagar: `ferias-api-graneros/app/Listeners/RegistrarAcceso.php:60` ya usa `cuenta_hash`; pero su `Ingresar.php:236` sigue con `sha1(strtolower(...))`, así que solo le falta la parte del limitador y, si el helper se adopta allí, unificar con `paraRegistro` conservando el mismo valor.)

Diferencias respecto del scaffold que el propagador debe considerar:

- **web-graneros**
  - `spatie/laravel-activitylog ^5.1` (instalado 5.1.1) y migración `2026_10_20_140000_bitacora_activitylog_5_actualiza_esquema.php` que movió `attributes`/`old` a `attribute_changes` y quitó `batch_uuid`. La migración de este plan solo toca `properties`, así que es compatible; verificar que `withProperties()` sigue escribiendo en `properties` en 5.x y que `Activity::properties` sigue siendo Collection en los tests (adaptar aserciones si cambió).
  - `Ingresar.php` difiere en docblock y comentarios (línea 34-44, 96-99); el método `llaveDeCuenta` es idéntico en lógica, solo cambia el número de línea (231 vs 236). Aplicar el cambio por contenido, no por número.
  - `app/Support/` no tiene `Seguridad/` (tiene `ArranqueDeProduccion.php` suelto en `app/Support/`): crear `App\Support\Seguridad\HuellaDeCuenta` igualmente, o ponerlo junto a lo suyo; mantener el namespace del scaffold para que los candados futuros coincidan.
  - Sin `RegistroDeAccesosTest.php`: el propagador debe CREAR el test del registro (copiar el del scaffold ya reescrito), no reescribir uno.
  - PHP `^8.4` como el scaffold; `config.platform.php` 8.5.
  - Rama `develop` con `.githooks/strix-guard.sha256` modificado por otro: usar `git commit --only -- <rutas>` y nunca `git add -A`; trabajar en worktree/rama nueva. Hay `.worktrees/` sin seguimiento: ojo con `git -C` (ver memoria sobre worktrees fallidos).
  - Pin del escáner strix-guard desactualizado: no saltarlo con `--no-verify`.
- **dispositivos-graneros**
  - activitylog `^5.1` (instalado 5.1.3), migración `2026_10_20_161000_bitacora_activitylog_5_actualiza_esquema.php`; mismas notas que web-graneros. Su migración de creación de `activity_log` (`2026_06_02_124830`) comenta que usa nombre de tabla fijo: coincide con la migración de este plan.
  - `tests/Feature/RegistroDeAccesosTest.php:27-35` es idéntico al viejo del scaffold: sustituir por el bloque de la Tarea 2.
  - Tiene `app/Support/Catalogo/`, `Apk/` propios; no hay colisión de nombres con `Seguridad/HuellaDeCuenta` (confirmar con `ls`).
  - `.githooks/strix-guard.sha256` modificado (ajeno).
  - Tiene dos comandos de limpieza (`CleanData.php:42`, `CleanOperationalData.php:39`) que vacían `activity_log`; no afectan.
- **ferias-api-despliegue-20261026**
  - activitylog `4.12.3` y PHP `^8.5` (composer.json:15; el scaffold dice `^8.4`); sin riesgo para el helper.
  - Ya tiene `app/Support/Seguridad/` (`ArranqueDeProduccion`, `ProxiesDeConfianza`) y además `HuellaMfa.php` y `RescateMfa.php` locales en `app/Support/` (el scaffold ya los reemplazó por `laravel-muni-mfa`); no relacionados, no tocar.
  - Tiene la migración `2026_10_09_120000_olvidar_codigos_mfa_en_claro.php` igual que el scaffold; la nueva se nombra con fecha posterior a la última migración del repo (`ls database/migrations | tail`), no copiar el nombre `2026_10_29_120000` si hay una posterior.
  - `app/Filament/Widgets/ActividadReciente.php:59` solo cuenta filas de `activity_log` por día (no lee `properties`): no hay que adaptarlo.
  - Rama `hotfix/codex-ghcr-ferias-isla` es una rama de despliegue: el propagador crea rama nueva desde ahí o desde la que indique César; NO commitear sobre el hotfix. Este repo es un despliegue (Ferias): coordinar con `ferias-api-graneros`, que ya tiene `cuenta_hash` con el mismo valor; si ambos comparten base de datos NO (son sistemas distintos), pero el criterio de huella es idéntico, así que mismas APP_KEY ⇒ mismas huellas solo si alguna vez se comparten claves (no es el caso; no debe asumirse).
- Para los tres: la migración se versiona pero NO se ejecuta en producción como parte de la propagación; documentar con su propio `.sql.txt` si el repo tiene `docs/migraciones/`; el despliegue con migraciones lo decide César (`APLICAR_MIGRACIONES`). Cada repo corre su PHPStan nivel 8, Pest y Pint con su propio `composer.lock`. No se mueve nada entre entidades: los tres son municipales/Graneros.


## Decisión del arquitecto tras el bloqueo de la ronda 1 (2026-10-29)

El test «un JSON corrupto se deja como está…» de la Tarea 4 no puede insertar su fila: en MariaDB la columna `json` de `activity_log.properties` exige JSON válido (`SQLSTATE[23000] ... 4025 CONSTRAINT activity_log.properties failed`). Por la misma razón ese caso no existe en un sistema desplegado. Se reemplaza la fila de ese test por **JSON válido que no es un objeto**: `'"cuenta"'` (un string JSON). Así prueba la misma rama de la migración (propiedades que no se pueden leer como objeto se dejan intactas) y su título pasa a «propiedades que no son un objeto JSON se dejan como están». No se cambia la migración ni ningún otro test.

Retomar: las Tareas 1 a 3 están commiteadas (`f2a4537`, `336d6ae`, `8ebdd9d`). Aplica esta decisión, termina y commitea la Tarea 4, y haz la Tarea 5 completa (SQL de revisión, CHANGELOG, test del generador, verificación global con la suite completa, PHPStan sobre el repo, escáneres y `git diff` final). La base de datos de pruebas es un contenedor desechable `mariadb:11` como el CI (el envoltorio `/tmp/correo-log-run/pest.sh` y el contenedor `correo-log-20261029-mariadb` en el puerto 13529); levántalo si no está y DETENLO al terminar. No uses las bases de otros proyectos.


## Enmienda del arquitecto (2026-10-29): HuellaDeCuenta v2 (fallar cerrado)

Una revisión independiente (Codex) encontró un defecto CRÍTICO en el helper copiado del scaffold: con APP_KEY vacía calcula un HMAC con clave vacía (y la migración, si existe, borra el correo y deja una huella atacable e irrecuperable). Esta enmienda es OBLIGATORIA y forma parte del alcance de este plan. ALCANCE en este repo: todo: helper (1,2), listener y llave de Ingresar (3), migración (4), tests (5), doc .sql.txt y CHANGELOG.

### Especificación del arquitecto: HuellaDeCuenta v2 (2026-10-29)

Origen: revisión independiente de Codex del scaffold (`f2a4537`..`0b629d2`). CRÍTICO: con `APP_KEY` vacía, el helper calcula un HMAC con clave vacía y la migración borra el correo y lo reemplaza por una huella atacable por diccionario e irrecuperable. Esta especificación es OBLIGATORIA e idéntica en todos los repos que tengan `App\Support\Seguridad\HuellaDeCuenta` (o el equivalente en el namespace de un paquete).

#### 1. Clave (fallar cerrado)
- Fuente: `config('app.key')`, usado como cadena CRUDA (incluido el prefijo `base64:`, sin decodificar). Es la regla del ecosistema y coincide con lo que ya guarda `ferias-api-graneros` (`cuenta_hash`): NO cambiar el material de clave, para que las huellas ya calculadas sigan coincidiendo. Documentarlo en el docblock como "regla única del ecosistema".
- Método privado o público `clave(): string` que lanza `\RuntimeException('APP_KEY ausente o vacía: no se calcula la huella de la cuenta')` si el valor no es string, si `trim($valor) === ''`, o si es exactamente `'base64:'` o `'base64:'` seguido solo de espacios. Nunca incluir el valor en el mensaje.
- `paraRegistro()` y `paraLimitador()` llaman a `clave()` en CADA invocación (sin estado estático, por Octane).

#### 2. Entrada (solo texto)
- `paraRegistro(string $correo)` y `paraLimitador(string $correo)` exigen una cadena que, tras `mb_strtolower(trim(...))`, no sea vacía; si es vacía lanzan `\InvalidArgumentException` (sin incluir el valor).
- Normalización única: `mb_strtolower(trim($correo))`. Además, antes de `trim`, reemplazar los espacios Unicode por espacio normal: `preg_replace('/[\p{Z}\x{00A0}\x{FEFF}]+/u', ' ', $correo)` (NBSP, espacios em/en, BOM).
- Dominio del limitador: el HMAC se calcula sobre `'limitador|'.$normalizado`; el de registro, sobre `$normalizado` (sin prefijo, igual que hoy).

#### 3. Quienes llaman
- Llave del limitador por cuenta (`Ingresar::llaveDeCuenta` y cualquier `RateLimiter::for` con el correo): si el correo NO es string o queda vacío tras `trim`, usar la llave fija `'acceso-panel:cuenta:sin-correo'` (o el prefijo que ya use esa llave + `sin-correo`), SIN calcular huella; si es texto, `prefijo . HuellaDeCuenta::paraLimitador($correo)`. Nunca `(string)` sobre un array.
- Listener del ingreso fallido: guarda `cuenta_hash` solo si el correo es string no vacío; si no, no guarda ninguna clave `cuenta`/`cuenta_hash`.

#### 4. Migración de datos (si el repo la tiene)
- Antes de procesar la PRIMERA fila que necesite huella, llamar a `HuellaDeCuenta::clave()` (o equivalente) y abortar con la excepción: no se modifica ninguna fila si no hay clave. Con la tabla sin filas a procesar, no exige clave (para que `migrate:fresh` sin `APP_KEY` no falle).
- Solo se elimina `cuenta` cuando es un string no vacío (y entonces se escribe `cuenta_hash` si no existía). Si `cuenta` es array, objeto, número, bool o string vacío: la fila NO se toca y se cuenta como "omitida por tipo" (contador visible en la salida de la migración o en el log, sin valores).
- Escritura condicionada contra pérdidas por concurrencia: `UPDATE ... SET properties = :nuevo WHERE id = :id AND properties = :leido` (con el query builder: `->where('id', $id)->where('properties', $leido)->update([...])`). Si afecta 0 filas, se relee esa fila una vez y se reintenta; si vuelve a fallar, se omite y se cuenta.
- `down()`: lanza `\RuntimeException` explicando que la seudonimización es irreversible por diseño (Ley 21.719); no puede quedar vacía.
- Documentar en el docblock: correr en ventana controlada, revisar `EXPLAIN` del `SELECT` con datos representativos; el filtro debe seguir limitándose a `description = 'ingreso fallido'`.

#### 5. Tests obligatorios (Pest, rojo primero)
- `clave()`/`paraRegistro()`/`paraLimitador()` lanzan con `APP_KEY` = `''`, `null`, `'base64:'`.
- Las huellas con la misma clave y los mismos datos siguen dando EXACTAMENTE el mismo valor que antes (fija un vector conocido calculado con la implementación anterior para una clave de prueba, para probar que no cambió el material de clave).
- Espacios Unicode: `"persona@ejemplo.invalid\u{00A0}"` y `" persona@ejemplo.invalid"` dan la misma huella.
- Llave del limitador: correo array/null/vacío → llave fija `…sin-correo`, sin warning de PHP.
- Migración: con `APP_KEY` vacía y filas a procesar → lanza y ninguna fila cambia; con `cuenta` no-string → fila intacta; `down()` lanza.

#### 6. Verificación
Pint, PHPStan nivel 8 y la suite de los archivos tocados (más la completa si el entorno lo permite) con el comando real del CI del repo. Base de datos: SIEMPRE un contenedor desechable `mariadb:11` con nombre y puerto únicos, detenido al terminar; nunca la base real ni bases de otros proyectos.


## Fuera de alcance

- Ejecutar la migración de datos en producción o en cualquier base real, y cualquier despliegue (el SQL de revisión queda como documento "NO APLICADA").
- Push, PR o merge de la rama del scaffold; confirmaciones provisionales de arquitecto se resuelven por el flujo normal.
- Tocar `web-graneros`, `dispositivos-graneros`, `ferias-api-despliegue-20261026` o `ferias-api-graneros` (la propagación es otra tarea con el agente `propagador`).
- `llaveDelOrigen` (`Ingresar.php:223`, `sha1($ip)` sin clave, IPv4 enumerable desde la caché) y `ip_hash` del listener (SHA-256 con prefijo, no HMAC): hallazgo adyacente; proponer en tarea aparte, no mezclar aquí.
- Limpieza de respaldos antiguos que contengan correos en claro, política de retención de `activity_log`, rotación de APP_KEY.
- Cambiar el comportamiento del limitador (topes, ventanas) o del panel.
- Cualquier cambio en `laravel-muni-mfa` o `laravel-muni-shared`.

PLAN_LISTO
