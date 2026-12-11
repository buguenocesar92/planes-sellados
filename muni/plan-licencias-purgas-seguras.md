# Plan

Objetivo: que ningún valor de configuración mal puesto (0, negativo, booleano, texto) pueda (a) purgar los documentos de todas las solicitudes terminadas, (b) cerrar por abandono todas las solicitudes sin documentos o (c) dejar el panel bloqueado tras el primer intento fallido; y que el `throttle` del acceso mágico (3/min) deje de compartir contador con las demás rutas limitadas por número. Sin cambiar ningún número de límite ni ningún valor por omisión.

Repo `licencias-graneros` (municipal), rama `bugfix/claude-purgas-seguras-20261121` desde `develop` (`afad543`), worktree `/tmp/ai-worktrees/licencias-graneros-claude-purgas-seguras`. Versiones (`composer.json` / `composer.lock`): PHP `^8.4` (host 8.4.27), `laravel/framework ^13.0`, `filament/filament ^5.10`, `pestphp/pest ^4.7`, `larastan/larastan ^3.0` (nivel 8 en `phpstan.neon`), `muni-graneros/laravel-muni-shared v1.24.0`.

Preparación (una vez, antes de la Tarea 1; no forma parte del diff):
- `vendor/` ya está instalado en el worktree con su propio `composer install` (no copiado de otra rama). **No correr `composer install` ni `composer update`.**
- La suite necesita MariaDB (`RefreshDatabase`; `tests/bootstrap.php` aborta si el nombre de la base no contiene «test»). El repo la corre con `make test` dentro del contenedor `app`, que no existe para el worktree; se usa una MariaDB efímera con las credenciales de CI (`.github/workflows/ci.yml:48-56`, no son secretos), publicada sólo en loopback:
  `docker start licencias-purgas-test-db 2>/dev/null || docker run -d --name licencias-purgas-test-db -p 127.0.0.1:33961:3306 -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11`
  y luego `until docker exec licencias-purgas-test-db healthcheck.sh --connect >/dev/null 2>&1; do sleep 2; done`.
- **No crear archivo de entorno** en el worktree: los comandos pasan todo por variables (APP_KEY aleatoria en cada corrida). Pest muestra avisos «file_get_contents(…/.env): Failed to open stream» de phpdotenv: son esperados y no cambian el código de salida (comprobado: sale 0).
- Commits siempre con `git commit --only -- <rutas>` (índice compartido) y sin atribución a IA.

## Diagnóstico

1. **Purga con plazo 0 o negativo.** `app/Console/Commands/PurgarDocumentos.php:32` lee `(int) config('licencias.retencion.documentos_meses', 12)` y `:38` calcula `Carbon::now()->subMonthsNoOverflow((int) $meses)` sin validar: con `0` el corte es «ahora» y con un negativo cae en el futuro, así que la consulta de `:44-52` (`whereIn('estado_actual', ['finalizado','rechazado'])->where('updated_at', '<', $limite)` o `orWhere('deleted_at', '<', $limite)`) selecciona **todas** las solicitudes terminadas y todo lo que está en la papelera, y `:67-76` borra archivos y OCR sensible. `config/licencias.php:147-148` documenta «Un `0` explícito sí vale 0» (purgar apenas termina la solicitud) y `:151` usa `VariableDeEntorno::entero(env('RETENCION_DOCUMENTOS_MESES'), 12)`, que deja pasar negativos y convierte booleanos en 1 (ver 2). El test vigente `tests/Unit/ConfigEnvVaciaTest.php:166-169` fija que `'0'` en el entorno da `0`. Decisión: **0 pasa a significar «purga desactivada»** (el comando no toca nada, lo avisa y sale 0: sirve de interruptor ante una retención legal o judicial) y **un negativo es error** (no toca nada, sale 1). La config sigue entregando 0 cuando se escribe 0 (el test `:166-169` sigue valiendo), pero booleanos, negativos y no enteros valen 12.
2. **Plazos de abandono sin piso.** `config/licencias.php:136-137` usa `(int) env('RECORDATORIO_ABANDONO_AVISO_DIAS', 7)` y `(int) env('RECORDATORIO_ABANDONO_CIERRE_DIAS', 30)`: `X=` da 0 y `X=true` da 1. `app/Console/Commands/EnviarRecordatorios.php:54` lee el cierre y `:70-80` rechaza (`transitionTo(Rechazado::class)`) toda solicitud `pendiente_docs` con `updated_at < now()->subDays($cierre)`: con 0 o un negativo rechaza **todas** las solicitudes sin documentos en la corrida diaria; con un cierre que no supera al aviso (el docblock de `:16` exige M > N) cierra sin haber avisado. `VariableDeEntorno::entero` (`vendor/muni-graneros/laravel-muni-shared/src/Support/VariableDeEntorno.php:46-57`) **no sirve tal cual**: `is_int(true)` es falso, `is_scalar(true)` verdadero y `trim((string) true)` es `'1'`, así que `entero(true, 90)` devuelve **1**: el mismo defecto visto en seguridad-graneros (`Env::get` de Laravel convierte `X=true` en `true`). El paquete compartido es otro repo: acá se agrega `App\Support\EnteroDeEntorno::conMinimo()` (rechaza booleanos, exige un entero escrito tal cual con `FILTER_VALIDATE_INT` y aplica un piso) y el arreglo del paquete queda fuera de alcance.
3. **Throttle numérico con contador compartido.** `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:85-105` arma la llave como `$prefix.$this->resolveRequestSignature($request)` y `:224-233` la firma es `sha1(dominio|IP)` (o el id del usuario si hay sesión). Sin tercer argumento el prefijo es `''`, así que todas las rutas `throttle:N,M` comparten un contador por IP (o por usuario), cada una con su propio tope. Rutas afectadas (líneas reales en `develop`; las del hallazgo estaban corridas): `routes/web.php:101` csp-report 60/min, `:228` acceso mágico 3/min, `:415` verificación pública de licencia 30/min, `:523` webhook OCR 120/min, `:528` asistente de voz 30/min, `routes/api.php:26` hub 60/min y la subida temporal de Livewire en `app/Providers/AppServiceProvider.php:149` 60/min (confirmado con `php artisan route:list --json`: esas 7 rutas llevan `ThrottleRequests:N,M` sin prefijo). Reproducido en prototipo: tres `POST /csp-report` (el navegador los manda solo) o tres `GET /licencia/verificar/{folio}` desde la misma IP y el `POST /entrar-por-correo` siguiente responde **429**. Arreglo: tercer argumento `prefix` propio en cada uno (`throttle:3,1,acceso-magico`, etc.), mismos números. Los limitadores con nombre (`auth`, `tramites`) ya tienen llave propia y no se tocan.
4. **Topes de intentos del panel.** `config/seguridad.php:39,41` usan `(int) env('SEGURIDAD_INTENTOS_POR_CUENTA', 5)` y `(int) env('SEGURIDAD_INTENTOS_POR_ORIGEN', 20)`; `app/Filament/Pages/Auth/Ingresar.php:174-190` los pasa a `RateLimiter::tooManyAttempts()`. En `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`, con tope `0` o negativo `attempts >= max` siempre se cumple, y apenas existe el `:timer` de la llave (lo crea el primer `RateLimiter::hit` de `Ingresar.php:210-214`) devuelve `true`. Verificado en prototipo: `tooManyAttempts('k', 0)` es `false` antes del primer `hit` y `true` después (igual con `-1`). O sea, con 0 el **primer** fallo deja fuera del panel a la cuenta (o, por origen, a toda la municipalidad, que sale por la misma IP) durante el minuto completo, incluso con la contraseña correcta. Arreglo: `EnteroDeEntorno::conMinimo(..., 5, 1)` y `(..., 20, 1)`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son guardas de validación (un piso numérico al leer la config y dos cláusulas de guarda en los comandos) más un argumento extra del middleware: un helper estático de quince líneas, sin variación de comportamiento que justifique Strategy ni otro patrón.

## Tarea 1

Helper `EnteroDeEntorno` + plazo de retención seguro en la config y en `datos:purgar-documentos`.

Archivos: crear `app/Support/EnteroDeEntorno.php` y `tests/Unit/EnteroDeEntornoTest.php`; modificar `config/licencias.php` (import de la línea 3 y bloque `retencion` de las líneas 144-152), `app/Console/Commands/PurgarDocumentos.php:32-38`; añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` y de `tests/Feature/RetencionDatosTest.php`.

Tests de aceptación. `tests/Unit/EnteroDeEntornoTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use App\Support\EnteroDeEntorno;

/**
 * `(int) env()` y `VariableDeEntorno::entero()` dejan pasar valores que apagan
 * o invierten un plazo o un tope: `0`, negativos y booleanos (`env()` convierte
 * `true` en booleano y `entero(true, 90)` devolvía 1). Con un piso, todo lo que
 * quede por debajo, lo que no sea un entero escrito tal cual y los booleanos
 * valen el valor por omisión.
 */
it('un entero explícito igual o mayor que el piso manda', function (mixed $valor, int $esperado): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe($esperado);
})->with([
    'cadena' => ['10', 10],
    'con espacios' => [' 45 ', 45],
    'el piso justo' => ['1', 1],
    'entero nativo' => [7, 7],
]);

it('vacío, en blanco, booleano, no entero o bajo el piso vale el valor por omisión', function (mixed $valor): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe(30);
})->with([
    'ausente' => [null],
    'vacía' => [''],
    'en blanco' => ['  '],
    'true' => [true],
    'false' => [false],
    'cero' => ['0'],
    'cero nativo' => [0],
    'negativo' => ['-5'],
    'decimal' => ['1.5'],
    'exponente' => ['1e3'],
    'texto' => ['treinta'],
    'arreglo' => [['30']],
]);

it('con piso 0 el cero explícito sí manda', function (): void {
    expect(EnteroDeEntorno::conMinimo('0', 12, 0))->toBe(0)
        ->and(EnteroDeEntorno::conMinimo('-1', 12, 0))->toBe(12)
        ->and(EnteroDeEntorno::conMinimo(true, 12, 0))->toBe(12);
});
```

Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` (usa su helper `configConEntornoVacio`):

```php

describe('RETENCION_DOCUMENTOS_MESES con booleanos o negativos', function () {
    it('true, false o un negativo valen los 12 meses por omisión, no 1 ni un plazo hacia el futuro', function () {
        foreach (['true', 'false', '-3', '1.5'] as $valor) {
            expect(configConEntornoVacio('licencias', ['RETENCION_DOCUMENTOS_MESES' => $valor])['retencion']['documentos_meses'])
                ->toBe(12, "RETENCION_DOCUMENTOS_MESES={$valor}");
        }
    });
});
```

Añadir al final de `tests/Feature/RetencionDatosTest.php` (usa su helper `solicitudTerminada()` y su `beforeEach` con `Storage::fake`):

```php

it('con plazo 0 la purga queda desactivada: no borra nada y lo dice', function () {
    config(['licencias.retencion.documentos_meses' => 0]);
    $vieja = solicitudTerminada('finalizado', 13);
    $recien = solicitudTerminada('rechazado', 0);

    $this->artisan('datos:purgar-documentos')
        ->expectsOutputToContain('desactivada')
        ->assertExitCode(0);

    expect(Storage::disk(Documento::DISK)->exists("solicitudes/{$vieja->id}/ci.jpg"))->toBeTrue()
        ->and(Storage::disk(Documento::DISK)->exists("solicitudes/{$recien->id}/ci.jpg"))->toBeTrue()
        ->and($vieja->documentos()->first()->fresh()->file_path)->not->toBeNull()
        ->and($vieja->documentos()->first()->fresh()->ocr_data)->toHaveKey('texto_crudo');
});

it('con plazo negativo se niega a purgar y termina en error', function (int $meses) {
    config(['licencias.retencion.documentos_meses' => $meses]);
    $vieja = solicitudTerminada('finalizado', 13);

    $this->artisan('datos:purgar-documentos')
        ->expectsOutputToContain('inválido')
        ->assertExitCode(1);

    expect(Storage::disk(Documento::DISK)->exists("solicitudes/{$vieja->id}/ci.jpg"))->toBeTrue()
        ->and($vieja->documentos()->first()->fresh()->file_path)->not->toBeNull();
})->with([-1, -12]);

it('con plazo 0 tampoco purga en --dry-run ni lista nada', function () {
    config(['licencias.retencion.documentos_meses' => 0]);
    solicitudTerminada('finalizado', 13);

    $this->artisan('datos:purgar-documentos', ['--dry-run' => true])
        ->doesntExpectOutputToContain('purgaría')
        ->assertExitCode(0);
});
```

Rojo esperado: `Class "App\Support\EnteroDeEntorno" not found` (17 casos); los cuatro de la purga fallan porque el comando purga y sale 0 sin «desactivada» ni «inválido»; el de config falla con `'true'` → 1 y `'-3'` → -3.

Implementación. `app/Support/EnteroDeEntorno.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * Entero de una variable de entorno con un piso, para plazos y topes.
 *
 * `(int) env(...)` convierte una variable vacía en 0, y `VariableDeEntorno::entero()`
 * acepta el 0, los negativos y los booleanos (`env()` devuelve `true` para
 * `X=true` y `entero(true, 30)` daba 1). En un plazo de cierre o en un tope de
 * intentos cualquiera de esos valores invierte la regla: cerrar todo, bloquear
 * todo. Acá solo manda un entero escrito tal cual que llegue al piso; todo lo
 * demás vale el valor por omisión. Se usa desde `config/` para sobrevivir a
 * `config:cache`.
 */
final class EnteroDeEntorno
{
    public static function conMinimo(mixed $valor, int $porOmision, int $minimo): int
    {
        if (is_int($valor)) {
            $entero = $valor;
        } elseif (is_string($valor)) {
            $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);
        } else {
            return $porOmision;
        }

        return is_int($entero) && $entero >= $minimo ? $entero : $porOmision;
    }
}
```

`config/licencias.php`: reemplazar `use Muni\Shared\Support\VariableDeEntorno;` (línea 3) por `use App\Support\EnteroDeEntorno;` (tras el cambio no queda otro uso de `VariableDeEntorno` en el archivo) y reemplazar las dos últimas líneas del comentario y el bloque de retención (líneas 147-152) por:

```php
    | RETENCION_DOCUMENTOS_MESES vacía, booleana, negativa o no entera vale 12.
    | Un `0` explícito DESACTIVA la purga (datos:purgar-documentos no borra nada
    | y lo avisa): ya no significa «purgar apenas termina la solicitud».
    */
    'retencion' => [
        'documentos_meses' => EnteroDeEntorno::conMinimo(env('RETENCION_DOCUMENTOS_MESES'), 12, 0),
    ],
```

`app/Console/Commands/PurgarDocumentos.php`: inmediatamente después de `$meses = (int) config('licencias.retencion.documentos_meses', 12);` (línea 32) insertar:

```php

        // Con 0 el corte caía en «ahora» y con un negativo en el futuro: la purga
        // borraba los documentos de TODAS las solicitudes terminadas. El 0 queda
        // como interruptor explícito (p. ej. una retención por orden judicial) y
        // un negativo es un error de configuración: en ninguno se toca nada.
        if ($meses === 0) {
            $this->warn('Retención desactivada (RETENCION_DOCUMENTOS_MESES=0): no se purga nada.');

            return self::SUCCESS;
        }
        if ($meses < 0) {
            $this->error("Plazo de retención inválido ({$meses} meses): no se purga nada.");

            return self::FAILURE;
        }

```

y en la línea 38 cambiar `subMonthsNoOverflow((int) $meses)` por `subMonthsNoOverflow($meses)`.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 1 --rojo 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/RetencionDatosTest.php'
bash "$S/verificar.sh" purgas-seguras 1 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/RetencionDatosTest.php tests/Feature/CorteTemporalSinOverflowTest.php tests/Feature/PapeleraDeSolicitudesTest.php'
bash "$S/verificar.sh" purgas-seguras 1 './vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `fix(retencion): la purga no borra nada con plazo 0 o negativo y la config rechaza booleanos`

## Tarea 2

Plazos de abandono con piso de un día y cierre automático que no corre si el plazo es inválido.

Archivos: `config/licencias.php:135-138`, `app/Console/Commands/EnviarRecordatorios.php` (antes del bloque «Cierre automático», línea 69); añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` y de `tests/Feature/RecordatoriosTest.php`.

Tests de aceptación. Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php

describe('RECORDATORIO_ABANDONO_AVISO_DIAS y RECORDATORIO_ABANDONO_CIERRE_DIAS', function () {
    it('ausentes, vacías, en cero, negativas, booleanas o no enteras valen 7 y 30 días', function () {
        foreach ([null, '', ' ', '0', '-5', 'true', 'false', '1.5', 'treinta'] as $valor) {
            $recordatorios = configConEntornoVacio('licencias', [
                'RECORDATORIO_ABANDONO_AVISO_DIAS' => $valor,
                'RECORDATORIO_ABANDONO_CIERRE_DIAS' => $valor,
            ])['recordatorios'];

            expect($recordatorios['abandono_aviso_dias'])->toBe(7, "AVISO='{$valor}'")
                ->and($recordatorios['abandono_cierre_dias'])->toBe(30, "CIERRE='{$valor}'");
        }
    });

    it('un entero positivo explícito manda', function () {
        $recordatorios = configConEntornoVacio('licencias', [
            'RECORDATORIO_ABANDONO_AVISO_DIAS' => '10',
            'RECORDATORIO_ABANDONO_CIERRE_DIAS' => ' 45 ',
        ])['recordatorios'];

        expect($recordatorios['abandono_aviso_dias'])->toBe(10)
            ->and($recordatorios['abandono_cierre_dias'])->toBe(45);
    });
});
```

Añadir al final de `tests/Feature/RecordatoriosTest.php` (usa `$this->ciudadano` y `$this->tipo` de su `beforeEach`):

```php

it('con un plazo de cierre menor que 1 o que no supera al de aviso no cierra nada y termina en error', function (int $aviso, int $cierre) {
    config([
        'licencias.recordatorios.abandono_aviso_dias' => $aviso,
        'licencias.recordatorios.abandono_cierre_dias' => $cierre,
    ]);
    // Ocho días sin actividad: con cualquiera de estos plazos caía en el cierre automático.
    $s = Solicitud::create(['user_id' => $this->ciudadano->id, 'tipo_tramite_id' => $this->tipo->id]);
    DB::table('solicitudes')->where('id', $s->id)->update(['updated_at' => now()->subDays(8)]);

    $this->artisan('recordatorios:enviar')
        ->expectsOutputToContain('Cierre automático omitido')
        ->assertExitCode(1);

    expect((string) $s->fresh()->estado_actual)->toBe('pendiente_docs');
})->with([
    'cierre en 0' => [7, 0],
    'cierre negativo' => [7, -1],
    'cierre igual al aviso' => [7, 7],
    'cierre antes del aviso' => [7, 5],
]);
```

Rojo esperado: la config da `'0'` → 0 y `'true'` → 1; los cuatro casos del comando rechazan la solicitud y salen 0.

Implementación. `config/licencias.php`, bloque `recordatorios` (líneas 135-138):

```php
    'recordatorios' => [
        // Con 0, un negativo o `true` (que valía 1) el cierre rechazaba todas las
        // solicitudes sin documentos en la corrida siguiente: piso de 1 día.
        'abandono_aviso_dias' => EnteroDeEntorno::conMinimo(env('RECORDATORIO_ABANDONO_AVISO_DIAS'), 7, 1),
        'abandono_cierre_dias' => EnteroDeEntorno::conMinimo(env('RECORDATORIO_ABANDONO_CIERRE_DIAS'), 30, 1),
    ],
```

`app/Console/Commands/EnviarRecordatorios.php`, justo antes de `// Cierre automático: M días sin actividad → rechazado (puede volver a postular).`:

```php
        // Un cierre en 0 o negativo rechazaba todo lo pendiente, y uno que no supera
        // al aviso cerraba sin haber avisado. La config ya pone piso, pero el valor
        // puede llegar por config()->set: acá no se cierra nada y se avisa el error.
        if ($cierre < 1 || $cierre <= $aviso) {
            $this->error("Cierre automático omitido: el plazo de cierre ({$cierre} días) debe ser mayor que el de aviso ({$aviso} días).");

            return self::FAILURE;
        }

```

(Los recordatorios de cita y los avisos de abandono de esa corrida se envían igual; sólo se omite el cierre.)

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 2 --rojo 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/RecordatoriosTest.php'
bash "$S/verificar.sh" purgas-seguras 2 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/RecordatoriosTest.php'
bash "$S/verificar.sh" purgas-seguras 2 './vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `fix(recordatorios): piso de un día en los plazos de abandono y sin cierre automático si el plazo es inválido`

## Tarea 3

Prefijo propio en cada `throttle:N,M` para que no compartan contador. Mismos números.

Archivos: `routes/web.php:101,220,228,415,523,528`, `routes/api.php:26`, `app/Providers/AppServiceProvider.php:149`; crear `tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php`. **No tocar** `routes/web.php:456` (ver Fuera de alcance).

Tests de aceptación. `tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php` (nuevo, completo):

```php
<?php

use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Sleep;

/**
 * `throttle:N,M` sin tercer argumento arma la llave solo con el dominio y la IP
 * (o con el id del usuario autenticado), así que TODAS las rutas limitadas así
 * comparten el mismo contador: tres reportes CSP —que el navegador manda solo—
 * o tres verificaciones de licencia desde la misma conexión agotaban el cupo de
 * 3/min del acceso mágico. Cada ruta lleva su propio prefijo; los números no
 * cambian.
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    $this->seed(RolesSeeder::class);
    Notification::fake();
    Sleep::fake();
});

it('tres reportes CSP desde la misma IP no agotan el cupo del acceso mágico', function (): void {
    for ($i = 0; $i < 3; $i++) {
        $this->postJson('/csp-report', ['csp-report' => ['violated-directive' => "script-src 'self'"]])
            ->assertNoContent();
    }

    $this->post('/entrar-por-correo', ['email' => 'ciudadano@example.com'])
        ->assertStatus(302)
        ->assertSessionHas('status');
});

it('tres verificaciones públicas de licencia desde la misma IP no agotan el cupo del acceso mágico', function (): void {
    for ($i = 0; $i < 3; $i++) {
        $this->get('/licencia/verificar/NO-EXISTE-'.$i)->assertOk();
    }

    $this->post('/entrar-por-correo', ['email' => 'ciudadano@example.com'])
        ->assertStatus(302)
        ->assertSessionHas('status');
});

it('el acceso mágico sigue cortando en la cuarta petición del minuto', function (): void {
    for ($i = 0; $i < 3; $i++) {
        $this->post('/entrar-por-correo', ['email' => 'ciudadano@example.com'])->assertStatus(302);
    }

    $this->post('/entrar-por-correo', ['email' => 'ciudadano@example.com'])->assertStatus(429);
});

it('ninguna ruta usa un throttle numérico sin prefijo propio', function (): void {
    $sinPrefijo = [];
    foreach (Route::getRoutes() as $ruta) {
        foreach ($ruta->gatherMiddleware() as $middleware) {
            if (is_string($middleware) && preg_match('/^throttle:\d+,\d+$/', $middleware) === 1) {
                $sinPrefijo[] = $ruta->uri().' => '.$middleware;
            }
        }
    }

    expect($sinPrefijo)->toBe([]);
});

it('cada ruta conserva sus números con un prefijo propio', function (): void {
    $esperados = [
        'csp-report' => 'throttle:60,1,csp-report',
        'entrar-por-correo' => 'throttle:3,1,acceso-magico',
        'licencia/verificar/{folio}' => 'throttle:30,1,verificar-licencia',
        'api/ocr-progreso' => 'throttle:120,1,ocr-progreso',
        'asistente/voz' => 'throttle:30,1,asistente-voz',
        'api/hub/funcionarios' => 'throttle:60,1,hub-funcionarios',
    ];

    foreach ($esperados as $uri => $throttle) {
        $middlewares = collect(Route::getRoutes()->getRoutes())
            ->filter(fn ($ruta) => $ruta->uri() === $uri)
            ->flatMap(fn ($ruta) => $ruta->gatherMiddleware())
            ->all();

        expect($middlewares)->toContain($throttle);
    }

    expect(config('livewire.temporary_file_upload.middleware'))->toContain('throttle:60,1,livewire-subida');
});
```

Rojo esperado: los dos primeros reciben **429** en vez de 302 («Expected response status code [302] but received 429»); el estructural lista las rutas sin prefijo; el de prefijos no encuentra `throttle:60,1,csp-report`. El tercero (corte en la cuarta petición) pasa antes y después: es el candado de que el número no cambió.

Implementación (sólo el argumento del middleware y un comentario):
- `routes/web.php:101` `->middleware('throttle:60,1')` → `->middleware('throttle:60,1,csp-report')`
- `routes/web.php:220` comentario «El `throttle:3,1` de abajo» → «El `throttle:3,1,acceso-magico` de abajo»
- `routes/web.php:228` `throttle:3,1` → `throttle:3,1,acceso-magico`
- `routes/web.php:415` `throttle:30,1` → `throttle:30,1,verificar-licencia`
- `routes/web.php:523` `throttle:120,1` → `throttle:120,1,ocr-progreso`
- `routes/web.php:528` `'throttle:30,1'` → `'throttle:30,1,asistente-voz'`
- `routes/api.php:26` `throttle:60,1` → `throttle:60,1,hub-funcionarios`
- `app/Providers/AppServiceProvider.php:149` `'throttle:60,1'` → `'throttle:60,1,livewire-subida'`

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 3 --rojo 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php'
bash "$S/verificar.sh" purgas-seguras 3 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php tests/Feature/AccesoMagicoTest.php tests/Feature/ReceptorCspNoRegistraElCuerpoCompletoTest.php tests/Feature/OcrProgresoWebhookTest.php tests/Feature/RateLimitAuthTest.php'
bash "$S/verificar.sh" purgas-seguras 3 './vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `fix(seguridad): cada throttle numérico con prefijo propio para que el acceso mágico no comparta cupo`

## Tarea 4

Topes de intentos del panel con piso de 1.

Archivos: `config/seguridad.php:30,39,41`; añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`.

Tests de aceptación. Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php

describe('SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN', function () {
    // RateLimiter::tooManyAttempts($llave, 0) es verdadero apenas existe el
    // temporizador de la llave: con tope 0 el PRIMER fallo bloqueaba la cuenta
    // (o, por origen, toda la municipalidad) durante el minuto completo, incluso
    // con la contraseña correcta. Con un negativo, igual.
    it('ausentes, vacías, en cero, negativas, booleanas o no enteras valen 5 y 20', function () {
        foreach ([null, '', ' ', '0', '-1', 'true', 'false', '2.5', 'cinco'] as $valor) {
            $seguridad = configConEntornoVacio('seguridad', [
                'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
                'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
            ]);

            expect($seguridad['intentos_por_cuenta'])->toBe(5, "CUENTA='{$valor}'")
                ->and($seguridad['intentos_por_origen'])->toBe(20, "ORIGEN='{$valor}'");
        }
    });

    it('un entero positivo explícito manda', function () {
        $seguridad = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '3',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => '50',
        ]);

        expect($seguridad['intentos_por_cuenta'])->toBe(3)
            ->and($seguridad['intentos_por_origen'])->toBe(50);
    });
});
```

Rojo esperado: `''` → 0, `'0'` → 0, `'-1'` → -1, `'true'` → 1, `'2.5'` → 2.

Implementación. `config/seguridad.php`: añadir `use App\Support\EnteroDeEntorno;` antes de `use Muni\Shared\Support\VariableDeEntorno;` (línea 30; esta sigue usándose en `limitar_intentos`) y reemplazar las claves de las líneas 39 y 41 por:

```php
    // Con tope 0 (o negativo, o `true`=1 de VariableDeEntorno::entero) el
    // limitador bloquea apenas hay un fallo: la cuenta —o, por origen, toda la
    // municipalidad— queda fuera del panel el minuto completo. Piso de 1.
    'intentos_por_cuenta' => EnteroDeEntorno::conMinimo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5, 1),

    'intentos_por_origen' => EnteroDeEntorno::conMinimo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20, 1),
```

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 4 --rojo 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" purgas-seguras 4 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php'
bash "$S/verificar.sh" purgas-seguras 4 './vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `fix(seguridad): los topes de intentos del panel no aceptan 0, negativos ni booleanos`

## Tarea final

Suite completa (equivalente a `make test` y al job de CI, contra la MariaDB efímera), PHPStan nivel 8, Pint y los escáneres sobre el diff:

```bash
bash "$S/verificar.sh" purgas-seguras final 'DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33961 DB_DATABASE=sistema_test DB_USERNAME=sistema DB_PASSWORD=sistema_pass MFA_ENABLED=false OCR_REMOTO_ENABLED=false SCOUT_DRIVER=collection BROADCAST_CONNECTION=null APP_KEY=base64:$(head -c32 /dev/urandom | base64) php -d memory_limit=1G ./vendor/bin/pest'
bash "$S/verificar.sh" purgas-seguras final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" purgas-seguras final './vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras final 'red-team-fuzzer .'
bash "$S/verificar.sh" purgas-seguras final 'universal-pattern-detector --with-semgrep .'
```

Antes de `revisar`: `git status --short` sin archivos sueltos (ningún archivo de entorno, ningún `sistema_test`, nada fuera de las rutas de las tareas). Si un test ajeno a este diff ya falla en `develop`, se anota con evidencia (corriéndolo sobre `afad543`) y no se arregla acá.

## Fuera de alcance

- Arreglar `VariableDeEntorno::entero()` en `muni-graneros/laravel-muni-shared` (booleano → 1, sin piso): es otro repo; acá se esquiva con `App\Support\EnteroDeEntorno`. Conviene llevarlo al paquete y a sus consumidores después (seguridad-graneros ya lo vio).
- `routes/web.php:456`: el `->middleware('throttle:30,1')` va encadenado DESPUÉS de `Route::middleware('restricciones')->group(...)`, que ya registró las rutas: es código muerto (comprobado con `route:list`: `solicitud/profesional`, `solicitud/homologacion` y `solicitud/primera-extranjero` no lo llevan; sí llevan `throttle:tramites` del grupo padre). Activarlo sería un límite nuevo: no se toca sin decisión de César.
- Otros `(int) env()` sin piso: `config/licencias.php:108,123,124,188,189,231,232,240` (con `VIGENCIA_*_DIAS=0` todo certificado saldría vencido) y `config/asistente.php:7,9,30,31,35,43` (incluye `ASISTENTE_THROTTLE`). Mismo patrón, otra tarea.
- Cambiar números de límites o valores por omisión; los limitadores con nombre `auth` y `tramites`.
- Documentación (`docs/SISTEMA.md:198-200`, `docs/CHECKLIST_PRODUCCION.md:35-36`), salvo el comentario de config que cambia de sentido.

PLAN_LISTO
