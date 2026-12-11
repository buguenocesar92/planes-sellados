# Plan seg-sello-motivo — el motivo de cada punto rechazado del rastro, de punta a punta

Repo: seguridad-graneros (municipal). Worktree `/home/cesar/ai-worktrees/seg-sello-motivo`, rama
`feature/claude-seg-sello-motivo-20261128` desde `release/claude-apk-1311-20261128` @159232d8.
Objetivo (César: «déjalo perfecto», sin aflojar umbrales): que cada punto que el servidor rechaza en
`POST /api/patrullero/ubicacion/lote` lleve un MOTIVO estable, que el servidor lo registre en el log y que el
teléfono lo cuente, lo muestre en `RastroNativo.estado` y avise si es de reloj. El E2E del rastro con la
pantalla apagada pasa a decir POR QUÉ se rechazó un punto.

## Diagnóstico

### Servidor
- `app/Http/Controllers/Api/PatrulleroController.php:784-888` (`ubicacionLote`): cada punto se valida con
  `Validator::make($punto, $reglas)` (`:812`) y, si pasa, con `marcaDeCaptura()` (`:823-830`, que envuelve
  `SelloDeCaptura::validar`). Las dos ramas hacen `$rechazados++` y `continue` (`:815`, `:827`): el MOTIVO se
  pierde. La respuesta (`:878-887`) sólo trae el número.
- Las reglas reales de un punto (`reglasDeUnPunto()`, `:896-905`) dan exactamente cinco rechazos posibles:
  1. `latitud`/`longitud` ausente o no numérica (`required`, `numeric`) → **`coordenadas_invalidas`**;
  2. `latitud`/`longitud` fuera de la caja regional `bbox_terreno` (`min`/`max`, `config/despacho.php:619-624`)
     → **`fuera_de_zona`**;
  3. `capturado_en` con otro formato (`date_format`, `SelloDeCaptura::reglaDeValidacion()`) → **`sello_ilegible`**;
  4. sello más de `MARGEN_DE_RELOJ_EN_MINUTOS` (2) en el futuro (`app/Support/Terreno/SelloDeCaptura.php:79`)
     → **`sello_futuro`**;
  5. sello anterior a `turno.iniciado_en` (`SelloDeCaptura.php:85`) → **`sello_anterior_al_turno`**.
- NO existen como rechazo (y por eso no son motivos): la precisión (`precisionReportada()`, `:989-994`, nunca
  rechaza), la batería (`:929-942`), el rumbo (`:1000-1005`) ni el duplicado (la clave única
  `PosicionVehiculo::LECTURA_UNICA` lo absorbe con `upsert` y cuenta como aceptado; `RastroSinDuplicadosTest`).
- Tests que fijan la respuesta EXACTA con rechazos (hay que agregarles la clave nueva, nada más):
  `tests/Feature/RastroPorLotesTest.php:155` y `:199`, `tests/Feature/RastroDelLoteEnVivoTest.php:148`,
  `tests/Feature/RelevoDelReporteroTest.php:163`. Los que fijan respuestas SIN rechazos (`'rechazados' => 0`)
  no cambian, porque la clave nueva sólo aparece con rechazos.
- **Choque con un test existente:** `tests/Feature/RastroPorLotesTest.php:292-303` («no escribe coordenadas en
  el log») exige que un lote CON un rechazo no escriba NADA en el log (`Log::shouldNotHaveReceived('warning')`).
  El objetivo pide un log por lote con rechazos. La intención de ese test es «sin coordenadas en el log», no
  «sin log»: la Tarea 1 lo reescribe para exigir exactamente eso (un único `warning` con el mensaje fijo y un
  contexto sin coordenadas ni datos personales; ningún otro nivel). Es el único test existente cuya aserción
  cambia de sentido, y se declara acá a propósito.

### Cliente nativo
- `android/app/src/main/java/cl/graneros/seguridad/terreno/SubidaDeRastro.java:237-260`: en `ENTREGADO` el lote
  se confirma (`cola.confirmar(lote)`: lo rechazado sale de la cola, NO se reintenta) y sólo se suma
  `ReglasDeSubida.rechazados(cuerpo)` (`ReglasDeSubida.java:154-163`, regex `"rechazados"\s*:\s*(\d{1,4})`).
  El motivo no se lee ni se registra en ninguna parte; ningún log local.
- `RastroNativoPlugin.java:250-264` (`informe()`): expone `rechazados` como número; nada más.
- `CanalDelRastro.java:354-370` (`avisarSiCambio`): el aviso `cambio` al JavaScript sólo sale cuando cambia
  `estado:captura`; un reloj desfasado nunca dispararía un aviso.
- `CanalDelRastro.java:373-379` (`armar`): construye `SubidaDeRastro` con `System::currentTimeMillis`.
- `TransporteHttpDelRastro.java:94-106`: lee el cuerpo del 2xx con tope de 4096 bytes: el mapa de motivos (≤ 5
  claves) cabe holgado.
- `resources/app-terreno/rastro-nativo.js:58-80` (`interpretarInforme`) y `rastro-nativo.d.ts:6-16`
  (`InformeDelRastroNativo`): el contrato JS no conoce motivos ni reloj.
- La regex de `rechazados` NO choca con la clave nueva: `"rechazados_por_motivo"` no contiene la cadena
  `"rechazados"` con la comilla de cierre inmediatamente después.

### E2E y la sospecha del reloj (investigado, NO confirmado)
- `e2e/android/rastro-pantalla-apagada.spec.ts:399` sólo dice «el servidor rechazó puntos del rastro» con un
  número; si falla, no se sabe por qué.
- El sello del teléfono es `Location.getTime()` (`RastroNativoPlugin.java:64`, `ServicioDeRastro.java:246`),
  formateado en UTC (`PuntoDeRastro.java:94-99`); el servidor lo compara contra `now()` y `turno.iniciado_en`,
  las dos del reloj del SERVIDOR (`SelloDeCaptura.php:79,85`). Las dos barreras usan una sola fuente de hora: la
  ventana NO es objetivamente incorrecta para teléfonos reales. Un teléfono cuyo `getTime()` venga de un reloj
  de sistema mal puesto (proveedor fusionado/red) o de un chip GNSS con el desborde de semana GPS queda fuera
  con razón: es el caso que debe avisar `relojDesfasado`, no el que hay que tolerar.
- Experimento en el Xeon (28-nov, AVD `terreno`, emulador 37.1.11, `-read-only`, puerto 5590, por carga-segura):
  `auto_time=1`, zona `America/Santiago`; `date +%s` del emulador = reloj del host (3 muestras, desfase < 1 s;
  `$EPOCHREALTIME` 1795894618.946 vs host 1795894618.707). No se pudo leer el `getTime()` de una fijación de
  `geo fix` (ningún cliente pidió GPS a tiempo: `last location=null`). Además el turno del E2E se REUSA entre
  corridas (`e2e/tests/terreno-acceso.ts:24`, `Turno::abrir` sólo si no hay uno abierto), así que
  `sello_anterior_al_turno` por un turno recién abierto es improbable.
- Conclusión: la causa del 0 filas NO está confirmada y la evidencia disponible va EN CONTRA del reloj del
  sistema del emulador. Este plan no afloja nada y no agrega una sincronización de hora sin evidencia: instrumenta
  para que la próxima corrida lo diga (motivos en la respuesta, en el log del servidor y en el
  estado del plugin). Si la corrida muestra `rechazadosPorMotivo` vacío y aun así 0 filas, la causa NO es un
  rechazo (mirar la consulta `posicionesDelTurnoDesde`, `e2e/android/servidor.ts:90-105`, y el `reporta`), y eso
  queda para otro carril.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es clasificar un rechazo que ya existe en cinco valores
  fijos (un `enum` respaldado por string y un contador), sin variantes de comportamiento intercambiables ni
  acoplamiento probado que romper; el aviso de log del teléfono es un único callback, no un Observer.

## Tarea 1 — Servidor: motivo por punto, `rechazados_por_motivo` y log por lote

Archivos:
- NUEVO `app/Support/Terreno/MotivoDeRechazoDelPunto.php`
- `app/Support/Terreno/SelloDeCaptura.php`
- `app/Http/Controllers/Api/PatrulleroController.php` (sólo `ubicacionLote()` y un método privado nuevo)
- NUEVO `tests/Feature/MotivosDeRechazoDelRastroTest.php`
- `tests/Feature/RastroPorLotesTest.php` (sólo las líneas 155, 199 y el test de las líneas 292-303)
- `tests/Feature/RastroDelLoteEnVivoTest.php` (sólo la línea 148)
- `tests/Feature/RelevoDelReporteroTest.php` (sólo la línea 163)
- `CHANGELOG.md` (una entrada en `## [Sin publicar]` → `### Agregado`, texto abajo en los criterios)

Contrato exacto:

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

/**
 * Por qué el servidor rechazó UN punto del rastro (`POST ubicacion/lote`). Los valores viajan al teléfono
 * (`rechazados_por_motivo`) y al log: son estables, en español y nunca llevan datos del punto.
 */
enum MotivoDeRechazoDelPunto: string
{
    case CoordenadasInvalidas = 'coordenadas_invalidas';
    case FueraDeZona = 'fuera_de_zona';
    case SelloIlegible = 'sello_ilegible';
    case SelloFuturo = 'sello_futuro';
    case SelloAnteriorAlTurno = 'sello_anterior_al_turno';

    /** Si el rechazo se explica por el reloj del teléfono. */
    public function esDeReloj(): bool
    {
        return $this === self::SelloFuturo || $this === self::SelloAnteriorAlTurno;
    }
}
```

`SelloDeCaptura` — UNA sola fuente de las dos barreras; `validar()` conserva firma, excepción y los DOS mensajes
de error textuales actuales (los usan `ubicacion()` y la foto, F4-32):

```php
/** La marca tal como la entiende el servidor: en la zona de la app. */
public static function interpretar(string $valor): Carbon
{
    return Carbon::parse($valor)->setTimezone(config('app.timezone'));
}

/** Qué barrera no pasa la marca, o null si pasa las dos. Sin tolerancia nueva: los mismos umbrales. */
public static function motivoDeRechazo(Carbon $marca, Turno $turno): ?MotivoDeRechazoDelPunto
{
    if ($marca->greaterThan(now()->addMinutes(self::MARGEN_DE_RELOJ_EN_MINUTOS))) {
        return MotivoDeRechazoDelPunto::SelloFuturo;
    }

    if ($marca->lessThan($turno->iniciado_en)) {
        return MotivoDeRechazoDelPunto::SelloAnteriorAlTurno;
    }

    return null;
}
```
y `validar()` pasa a: `$marca = self::interpretar($valor); $motivo = self::motivoDeRechazo($marca, $turno);`
→ `SelloFuturo` lanza el mensaje actual del futuro, `SelloAnteriorAlTurno` el actual del turno, `null` devuelve
`$marca`. `MARGEN_DE_RELOJ_EN_MINUTOS` sigue en 2.

`PatrulleroController::ubicacionLote()`:
- Imports nuevos en `PatrulleroController.php`: `use App\Http\Middleware\ExigirVersionMinimaDeTerreno;` y
  `use App\Support\Terreno\MotivoDeRechazoDelPunto;` (hoy no están).
- En el bucle, el `if ($validador->fails())` cuenta el motivo de `$this->motivoDeLaValidacion($validador)`;
  el bloque `try { $capturadoEn = isset(...) ? $this->marcaDeCaptura(...) : null; } catch (ValidationException)`
  se reemplaza EXACTAMENTE por (la guarda `isset` se conserva: `capturado_en` es `nullable` y un punto sin sello
  es válido, `RastroPorLotesTest.php:339`):

```php
$capturadoEn = null;

if (isset($datos['capturado_en'])) {
    $marca = SelloDeCaptura::interpretar((string) $datos['capturado_en']);
    $motivo = SelloDeCaptura::motivoDeRechazo($marca, $turno);

    if ($motivo === MotivoDeRechazoDelPunto::SelloFuturo) {
        $adelantoMaximoS = max($adelantoMaximoS ?? 0, $marca->getTimestamp() - now()->getTimestamp());
    } elseif ($motivo === MotivoDeRechazoDelPunto::SelloAnteriorAlTurno) {
        $atrasoMaximoS = max($atrasoMaximoS ?? 0, $turno->iniciado_en->getTimestamp() - $marca->getTimestamp());
    }

    if ($motivo !== null) {
        $rechazados++;
        $porMotivo[$motivo->value] = ($porMotivo[$motivo->value] ?? 0) + 1;

        continue;
    }

    $capturadoEn = $marca;
}
```
  con `$adelantoMaximoS = null; $atrasoMaximoS = null; $porMotivo = [];` inicializados antes del bucle
  (`int|null`, `array<string, int>`; enteros por `getTimestamp()`, NUNCA `diffInSeconds()`, que en Carbon 3
  devuelve float con signo). Si `ValidationException` deja de usarse en el archivo, se quita su import.
- Nuevo método privado (orden de precedencia fijo, de lo más grave a lo menos):

```php
/** El motivo de un punto que no pasó `reglasDeUnPunto()`; `failed()` trae las reglas en StudlyCase. */
private function motivoDeLaValidacion(\Illuminate\Validation\Validator $validador): MotivoDeRechazoDelPunto
{
    $fallidas = $validador->failed();

    foreach (['latitud', 'longitud'] as $campo) {
        if (isset($fallidas[$campo]['Required']) || isset($fallidas[$campo]['Numeric'])) {
            return MotivoDeRechazoDelPunto::CoordenadasInvalidas;
        }
    }

    if (isset($fallidas['latitud']) || isset($fallidas['longitud'])) {
        return MotivoDeRechazoDelPunto::FueraDeZona;
    }

    return MotivoDeRechazoDelPunto::SelloIlegible;
}
```
- `rechazados_por_motivo`: `array<string, int>` con SÓLO los motivos con n > 0, en el orden de
  `MotivoDeRechazoDelPunto::cases()`. Va en la respuesta inmediatamente después de `rechazados` y SÓLO cuando
  `$rechazados > 0` (sin rechazos la respuesta es byte a byte la de hoy). `rechazados` sigue siendo el número
  y es siempre igual a la suma del mapa. `aceptados`, `omitidos`, `reporta` y `rastro` no cambian.
- Log: cuando `$rechazados > 0`, DESPUÉS de que la transacción terminó (un reintento de concurrencia no
  duplica el log) y antes del `return`, exactamente:

```php
Log::warning('rastro-lote-con-rechazos', [
    'turno_id' => $turno->id,
    'vehiculo_id' => $vehiculo?->id,
    'version' => ExigirVersionMinimaDeTerreno::versionDeclarada($request),
    'recibidos' => count($puntos),
    'aceptados' => count($validos),
    'rechazados' => $rechazados,
    'por_motivo' => $rechazadosPorMotivo,
    'sello_adelanto_max_s' => $adelantoMaximoS,   // int|null: null si no hubo sello_futuro
    'sello_atraso_max_s' => $atrasoMaximoS,       // int|null: null si no hubo sello_anterior_al_turno
]);
```
  Sin coordenadas, sin token, sin id de usuario, sin correo, sin el sello mismo. Canal por defecto de la app
  (el mismo `Log::` que `MedicionDeTerrenoController.php:95`). Sin rechazos no se loguea nada (un lote cada 5 s
  por teléfono no puede llenar el log).
- `ubicacion()` (punto suelto) NO cambia: sigue respondiendo 422 con los mismos mensajes.

Test nuevo, escrito PRIMERO (`tests/Feature/MotivosDeRechazoDelRastroTest.php`):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use App\Support\Terreno\MotivoDeRechazoDelPunto;
use App\Support\Terreno\SelloDeCaptura;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Log;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * Cada punto que el lote rechaza lleva su MOTIVO (seg-sello-motivo, 28-nov). El teléfono los descarta de su
 * cola sin reintentar: sin el motivo, un reloj mal puesto o un GPS delirante se veían igual que nada.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], $this->vehiculo, $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);

    Sanctum::actingAs($this->patrullero, ['terreno']);
});

/** @return array{latitud: float, longitud: float, capturado_en: string} */
function puntoSanoDelMotivo(int $minutosAtras = 10): array
{
    return ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->subMinutes($minutosAtras)->toIso8601String()];
}

/** @return list<MessageLogged> */
function registrosDelRastro(array &$registros): array
{
    return array_values(array_filter($registros, fn (MessageLogged $r): bool => $r->message === 'rastro-lote-con-rechazos'));
}

/**
 * El punto de cada caso del dataset. Sin closures en el dataset a propósito: así no depende de cómo Pest
 * resuelva un `Closure` en los argumentos.
 *
 * @return array<string, mixed>
 */
function puntoDelCasoDeMotivo(string $caso, Turno $turno): array
{
    return match ($caso) {
        'latitud_no_numerica' => ['latitud' => 'no-es-numero', 'longitud' => -70.7271],
        'sin_latitud' => ['longitud' => -70.7271],
        'sin_longitud' => ['latitud' => -34.0672],
        'coordenadas_como_lista' => ['latitud' => [-34.0672], 'longitud' => ['x' => 1]],
        'arica' => ['latitud' => -18.4783, 'longitud' => -70.3126],
        'longitud_fuera' => ['latitud' => -34.0672, 'longitud' => -60.0],
        'sello_ayer' => ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => 'ayer'],
        'sello_futuro' => ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String()],
        'sello_anterior' => ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $turno->iniciado_en->copy()->subMinute()->toIso8601String()],
        'coordenada_mala_y_sello_futuro' => ['latitud' => 'x', 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String()],
        'fuera_de_zona_y_sello_ilegible' => ['latitud' => -18.4783, 'longitud' => -70.3126, 'capturado_en' => 'ayer'],
        'latitud_fuera_y_longitud_no_numerica' => ['latitud' => -18.4783, 'longitud' => 'no-es-numero'],
    };
}

it('cada regla de un punto tiene su motivo en la respuesta del lote', function (string $caso, string $motivo) {
    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoSanoDelMotivo(), puntoDelCasoDeMotivo($caso, $this->turno)],
    ])->assertOk()->assertExactJson([
        'aceptados' => 1,
        'rechazados' => 1,
        'rechazados_por_motivo' => [$motivo => 1],
    ]);

    expect(PosicionVehiculo::query()->count())->toBe(1);
})->with([
    'latitud no numérica' => ['latitud_no_numerica', 'coordenadas_invalidas'],
    'sin latitud' => ['sin_latitud', 'coordenadas_invalidas'],
    'sin longitud' => ['sin_longitud', 'coordenadas_invalidas'],
    'coordenadas como lista' => ['coordenadas_como_lista', 'coordenadas_invalidas'],
    'latitud fuera de la caja (Arica)' => ['arica', 'fuera_de_zona'],
    'longitud fuera de la caja' => ['longitud_fuera', 'fuera_de_zona'],
    'sello que no es ISO-8601' => ['sello_ayer', 'sello_ilegible'],
    'sello diez minutos en el futuro' => ['sello_futuro', 'sello_futuro'],
    'sello anterior al turno' => ['sello_anterior', 'sello_anterior_al_turno'],
    'coordenada mala y sello futuro: manda la coordenada' => ['coordenada_mala_y_sello_futuro', 'coordenadas_invalidas'],
    'fuera de zona y sello ilegible: manda la zona' => ['fuera_de_zona_y_sello_ilegible', 'fuera_de_zona'],
    'latitud fuera y longitud no numérica: manda la coordenada inválida' => ['latitud_fuera_y_longitud_no_numerica', 'coordenadas_invalidas'],
]);

it('un lote mezclado cuenta cada motivo, en orden fijo, y la suma es rechazados', function () {
    $respuesta = $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subHours(9)->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(30)->toIso8601String()],
            ['latitud' => -18.4783, 'longitud' => -70.3126],
            ['latitud' => 'x', 'longitud' => -70.7271],
            puntoSanoDelMotivo(),
        ],
    ])->assertOk();

    expect($respuesta->json())->toBe([
        'aceptados' => 1,
        'rechazados' => 5,
        'rechazados_por_motivo' => [
            'coordenadas_invalidas' => 1,
            'fuera_de_zona' => 1,
            'sello_futuro' => 2,
            'sello_anterior_al_turno' => 1,
        ],
    ]);
});

it('sin rechazos la respuesta es exactamente la de antes, sin la clave nueva y sin log', function () {
    $registros = [];
    Log::listen(function (MessageLogged $r) use (&$registros) { $registros[] = $r; });

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoSanoDelMotivo(20), puntoSanoDelMotivo(10)]])
        ->assertOk()
        ->assertExactJson(['aceptados' => 2, 'rechazados' => 0])
        ->assertJsonMissingPath('rechazados_por_motivo');

    expect(registrosDelRastro($registros))->toBe([]);
});

it('los umbrales del sello no se aflojan: el borde exacto entra y un segundo más afuera no', function () {
    $this->travelTo(Carbon::parse('2026-11-28 12:00:00', config('app.timezone')));
    $this->turno->update(['iniciado_en' => now()->subHours(1)]);
    $inicio = $this->turno->refresh()->iniciado_en;
    $margen = SelloDeCaptura::MARGEN_DE_RELOJ_EN_MINUTOS;

    expect($margen)->toBe(2);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            ['latitud' => -34.0601, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes($margen)->toIso8601String()],
            ['latitud' => -34.0602, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes($margen)->addSecond()->toIso8601String()],
            ['latitud' => -34.0603, 'longitud' => -70.7271, 'capturado_en' => $inicio->copy()->toIso8601String()],
            ['latitud' => -34.0604, 'longitud' => -70.7271, 'capturado_en' => $inicio->copy()->subSecond()->toIso8601String()],
        ],
    ])->assertOk()->assertExactJson([
        'aceptados' => 2,
        'rechazados' => 2,
        'rechazados_por_motivo' => ['sello_futuro' => 1, 'sello_anterior_al_turno' => 1],
    ]);

    // Entraron justo los dos bordes, no los de un segundo más afuera.
    expect(PosicionVehiculo::query()->orderBy('latitud')->pluck('latitud')->map(fn ($lat): float => (float) $lat)->all())
        ->toBe([-34.0603, -34.0601]);
});

it('un lote con rechazos deja UN log estructurado por motivo, sin coordenadas ni datos personales', function () {
    $registros = [];
    Log::listen(function (MessageLogged $r) use (&$registros) { $registros[] = $r; });

    $this->withHeader('X-Terreno-Version', '10311')->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            puntoSanoDelMotivo(),
            // El MAYOR adelanto primero y el MAYOR atraso al final: el log tiene que tomar el máximo, no el primero ni el último.
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(5)->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subMinute()->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subMinutes(3)->toIso8601String()],
            ['latitud' => -18.4783, 'longitud' => -70.3126],
        ],
    ])->assertOk();

    $delRastro = registrosDelRastro($registros);

    expect($delRastro)->toHaveCount(1);

    $registro = $delRastro[0];
    $contexto = $registro->context;

    expect($registro->level)->toBe('warning')
        ->and(array_keys($contexto))->toBe(['turno_id', 'vehiculo_id', 'version', 'recibidos', 'aceptados', 'rechazados', 'por_motivo', 'sello_adelanto_max_s', 'sello_atraso_max_s'])
        ->and($contexto['turno_id'])->toBe($this->turno->id)
        ->and($contexto['vehiculo_id'])->toBe($this->vehiculo->id)
        ->and($contexto['version'])->toBe(10311)
        ->and($contexto['recibidos'])->toBe(6)
        ->and($contexto['aceptados'])->toBe(1)
        ->and($contexto['rechazados'])->toBe(5)
        ->and($contexto['por_motivo'])->toBe(['fuera_de_zona' => 1, 'sello_futuro' => 2, 'sello_anterior_al_turno' => 2])
        ->and($contexto['sello_adelanto_max_s'])->toBeInt()->toBeGreaterThanOrEqual(595)->toBeLessThanOrEqual(605)
        ->and($contexto['sello_atraso_max_s'])->toBeInt()->toBeGreaterThanOrEqual(175)->toBeLessThanOrEqual(185);

    $texto = json_encode($contexto, JSON_THROW_ON_ERROR);

    foreach (['-34.0672', '-70.7271', '-18.4783', '-70.3126', $this->patrullero->email, $this->patrullero->name] as $prohibido) {
        expect(str_contains($texto, (string) $prohibido))->toBeFalse("el log del lote lleva «{$prohibido}»");
    }
});

it('sin sellos de reloj los dos desfases del log van en null', function () {
    $registros = [];
    Log::listen(function (MessageLogged $r) use (&$registros) { $registros[] = $r; });

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => 'x', 'longitud' => -70.7271]]])->assertOk();

    $contexto = registrosDelRastro($registros)[0]->context;

    expect($contexto['sello_adelanto_max_s'])->toBeNull()
        ->and($contexto['sello_atraso_max_s'])->toBeNull()
        ->and($contexto['por_motivo'])->toBe(['coordenadas_invalidas' => 1]);
});

it('el punto suelto sigue respondiendo 422 con los mismos mensajes del sello', function () {
    $this->postJson('/api/patrullero/ubicacion', [
        'latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String(),
    ])->assertStatus(422)->assertJsonPath('errors.capturado_en.0', 'La hora de captura está en el futuro: revisa el reloj del teléfono.');

    $this->postJson('/api/patrullero/ubicacion', [
        'latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subMinute()->toIso8601String(),
    ])->assertStatus(422)->assertJsonPath('errors.capturado_en.0', 'La hora de captura es anterior al inicio de tu turno: ese dato no es de este turno.');
});

it('el motivo de reloj se distingue del resto', function () {
    expect(MotivoDeRechazoDelPunto::SelloFuturo->esDeReloj())->toBeTrue()
        ->and(MotivoDeRechazoDelPunto::SelloAnteriorAlTurno->esDeReloj())->toBeTrue()
        ->and(MotivoDeRechazoDelPunto::CoordenadasInvalidas->esDeReloj())->toBeFalse()
        ->and(MotivoDeRechazoDelPunto::FueraDeZona->esDeReloj())->toBeFalse()
        ->and(MotivoDeRechazoDelPunto::SelloIlegible->esDeReloj())->toBeFalse()
        ->and(array_map(fn (MotivoDeRechazoDelPunto $m): string => $m->value, MotivoDeRechazoDelPunto::cases()))
        ->toBe(['coordenadas_invalidas', 'fuera_de_zona', 'sello_ilegible', 'sello_futuro', 'sello_anterior_al_turno']);
});
```

Si `version` en el log saliera como string en vez de int, NO se cambia el test: se pasa el valor de
`versionDeclarada()` (que devuelve `int`) tal cual. Si el test del borde («los umbrales…») no pasa por cómo
Carbon/MariaDB redondea `iniciado_en`, se corrige la implementación (comparación con la misma precisión que hoy),
NUNCA el umbral ni el test.

Ajuste de los tests existentes (sólo agregar la clave nueva; nada más cambia en ellos):
- `RastroPorLotesTest.php:155`: `assertExactJson(['aceptados' => 2, 'rechazados' => 6, 'rechazados_por_motivo' => ['coordenadas_invalidas' => 3, 'fuera_de_zona' => 1, 'sello_ilegible' => 1, 'sello_futuro' => 1]])`.
- `RastroPorLotesTest.php:199`: `assertExactJson(['aceptados' => 1, 'rechazados' => 2, 'rechazados_por_motivo' => ['sello_anterior_al_turno' => 2]])`.
- `RastroDelLoteEnVivoTest.php:148`: `assertExactJson(['aceptados' => 0, 'rechazados' => 1, 'rechazados_por_motivo' => ['coordenadas_invalidas' => 1]])`.
- `RelevoDelReporteroTest.php:163`: `->toBe(['aceptados' => 0, 'rechazados' => 1, 'rechazados_por_motivo' => ['fuera_de_zona' => 1], 'omitidos' => 1, 'reporta' => false])`.
- `RastroPorLotesTest.php:292-303` («no escribe coordenadas en el log») queda así (mismo nombre, misma petición):

```php
it('no escribe coordenadas en el log', function () {
    Log::spy();
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoDelLote(5), ['latitud' => 'x', 'longitud' => -70.7271]],
    ])->assertOk();

    foreach (['debug', 'info', 'notice', 'error', 'critical'] as $nivel) {
        Log::shouldNotHaveReceived($nivel);
    }

    // El único registro es el del lote con rechazos (seg-sello-motivo): contadores, nunca el punto.
    Log::shouldHaveReceived('warning')->once()->withArgs(function (string $mensaje, array $contexto): bool {
        $texto = json_encode($contexto, JSON_THROW_ON_ERROR);

        return $mensaje === 'rastro-lote-con-rechazos'
            && ! str_contains($texto, '-34.0672')
            && ! str_contains($texto, '-70.7271');
    });
});
```

Comando (rojo primero con el test nuevo; después verde):
```
bash $S/verificar.sh seg-sello-motivo 1 --rojo '~/bin/carga-segura seg-sello-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sello-motivo tests/Feature/MotivosDeRechazoDelRastroTest.php'
bash $S/verificar.sh seg-sello-motivo 1 '~/bin/carga-segura seg-sello-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sello-motivo tests/Feature/MotivosDeRechazoDelRastroTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroSinDuplicadosTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/TopesDelRastroTest.php tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RelevoDelReporteroTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroSin500Test.php tests/Feature/RastroPorLotesConcurrenteTest.php tests/Feature/RastroDuranteRelevosTest.php tests/Feature/CustodiaDeFotosTest.php tests/Feature/Geocerca/PrecisionDelRastroTest.php tests/Feature/Geocerca/RastroReducidoTest.php tests/Feature/DotacionFusionadaTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/EscenarioDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash $S/verificar.sh seg-sello-motivo 1 '~/bin/carga-segura seg-sello-phpstan -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G app/Support/Terreno/MotivoDeRechazoDelPunto.php app/Support/Terreno/SelloDeCaptura.php app/Http/Controllers/Api/PatrulleroController.php'
```
(`$S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`). Salida esperada: el rojo falla (la clase y la clave
no existen); los dos verdes salen 0 (Pest sin fallos, PHPStan «No errors»).

Criterios de aceptación:
- Los 5 motivos, con la precedencia fija, en `rechazados_por_motivo` sólo con rechazos; `rechazados` = suma.
- Respuesta sin rechazos idéntica a la de hoy; punto suelto idéntico (422 y mensajes).
- Umbrales intactos (2 min y `iniciado_en` exacto), fijados por test de borde.
- Un único `warning` `rastro-lote-con-rechazos` por lote con rechazos, con las 9 claves exactas, sin
  coordenadas, token ni datos personales; ninguno sin rechazos.
- Los tests existentes nombrados siguen verdes con sólo los cambios listados.
- CHANGELOG, como PRIMERA viñeta bajo `## [Sin publicar]` → `### Agregado`, exactamente:
  `- **El rastro dice por qué rechazó cada punto.** \`POST /api/patrullero/ubicacion/lote\` agrega \`rechazados_por_motivo\` (\`coordenadas_invalidas\`, \`fuera_de_zona\`, \`sello_ilegible\`, \`sello_futuro\`, \`sello_anterior_al_turno\`) cuando hay rechazos, y cada lote con rechazos deja un aviso \`rastro-lote-con-rechazos\` en el log con los contadores, sin coordenadas. El teléfono los cuenta en \`RastroNativo.estado\` (\`rechazadosPorMotivo\`, \`relojDesfasado\`). Los umbrales no cambian. **Al desplegar:** nada; un APK anterior ignora la clave nueva.`
  (En la Tarea 2 se commitea sin tocar más el CHANGELOG.)

## Tarea 2 — Cliente nativo: contar por motivo, descartar sin reintentar, `relojDesfasado`

Archivos:
- `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDeSubida.java`
- `android/app/src/main/java/cl/graneros/seguridad/terreno/SubidaDeRastro.java`
- `android/app/src/main/java/cl/graneros/seguridad/terreno/CanalDelRastro.java` (sólo `avisarSiCambio()`)
- `android/app/src/main/java/cl/graneros/seguridad/terreno/RastroNativoPlugin.java` (sólo `informe()`)
- `android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDeSubidaTest.java`
- `android/app/src/test/java/cl/graneros/seguridad/terreno/SubidaDeRastroTest.java`

Contratos exactos:

`ReglasDeSubida` (Java puro, sin `org.json`: en la JVM de los tests es un stub):
```java
/** El motivo con que se cuentan los rechazos de un servidor anterior, que no los explica. */
static final String SIN_MOTIVO = "sin_motivo";

/** Los motivos que se explican por el reloj del teléfono (`MotivoDeRechazoDelPunto::esDeReloj()`). */
static final java.util.Set<String> MOTIVOS_DE_RELOJ = java.util.Collections.unmodifiableSet(new java.util.HashSet<>(java.util.Arrays.asList("sello_futuro", "sello_anterior_al_turno")));

/** Tope de claves que se leen: el servidor manda a lo más cinco. */
static final int MAXIMO_DE_MOTIVOS = 16;

private static final Pattern MAPA_DE_MOTIVOS = Pattern.compile("\"rechazados_por_motivo\"\\s*:\\s*\\{([^{}]{0,1024})\\}");
private static final Pattern MOTIVO = Pattern.compile("\\s*\"([a-z_]{1,40})\"\\s*:\\s*(\\d{1,4})\\s*"); // se usa con matches() sobre cada pedazo

/**
 * Los rechazos de un lote aceptado, por motivo. Lo que `rechazados` cuenta y el mapa no explica (un servidor
 * anterior, un mapa ilegible) va a `SIN_MOTIVO`: la suma del resultado es siempre `rechazados(cuerpo)`.
 * Un motivo con 0 no aparece. Orden alfabético (TreeMap). Nunca null.
 */
static java.util.SortedMap<String, Integer> rechazadosPorMotivo(String cuerpo)

/** Si algún motivo con n > 0 es de reloj. */
static boolean hayMotivoDeReloj(java.util.Map<String, Integer> porMotivo)
```
Reglas de `rechazadosPorMotivo`: el interior del mapa se parte por `,` y CADA pedazo tiene que cumplir `MOTIVO` ENTERO (`matcher(pedazo).matches()`, no `find()`): un pedazo que no lo cumple (clave con mayúsculas, espacios o comillas escapadas, valor no entero) se salta, así `"a\"b":1` no se lee como `b`. `n = rechazados(cuerpo)`; si `n == 0` → mapa vacío (aunque el cuerpo traiga un
mapa: no se inventan rechazos). Se leen a lo más `MAXIMO_DE_MOTIVOS` pares del mapa con n > 0; si la suma leída
supera `n`, el mapa se ignora entero y todo va a `SIN_MOTIVO` (= n); si es menor, la diferencia va a `SIN_MOTIVO`.
Toda inserción es `merge(clave, valor, Integer::sum)` (claves repetidas o un `sin_motivo` que venga en el mapa
suman, no pisan): la suma del resultado es siempre `n`.

`SubidaDeRastro`:
```java
/** Copia (`new TreeMap<>(acumulado)`) inmodificable (`Collections.unmodifiableSortedMap`), orden alfabético,
 *  acumulada en la vida de esta subida (la sesión del rastro). NUNCA la vista viva: `informe()` la recorre
 *  desde otro hilo. */
synchronized java.util.SortedMap<String, Integer> rechazadosPorMotivo()

/** El último lote ENTREGADO tuvo rechazos de reloj; se apaga con el primer lote entregado que no los tenga. */
synchronized boolean relojDesfasado()
```
- Los constructores NO cambian (ningún parámetro nuevo).
- En LAS DOS ramas de `ENTREGADO` (`:238-251` con `reporta:false` y `:253-260`), el `rechazados += ...` actual se
  reemplaza por una sola llamada privada `anotarRechazos(respuesta.cuerpo)` que: suma `rechazados(cuerpo)` a
  `rechazados` (comportamiento actual), suma (con `merge(..., Integer::sum)`) el mapa de
  `rechazadosPorMotivo(cuerpo)` al acumulado y fija `relojDesfasado = hayMotivoDeReloj(delLote)`.
- Los puntos rechazados siguen saliendo de la cola con `cola.confirmar(lote)` (NO se reintentan); `entregados`
  sigue sumando el lote entero (sin cambio de semántica en este carril).
- `DESCARTAR`, `SESION_VENCIDA`, `SIN_TURNO` y `REINTENTAR` no tocan ni los motivos ni `relojDesfasado`.

**Sin `android.util.Log`:** `resources/app-terreno/rastro-nativo-candado.test.ts:69-73` prohíbe CUALQUIER
`Log.x(` en las clases del rastro (una coordenada en logcat es un dato personal a la vista) y ese candado NO se
afloja. El «evento local» de un lote con rechazos es el aviso `cambio` del plugin al JavaScript, que ya lleva el
informe (contadores, sin coordenadas): `CanalDelRastro.avisarSiCambio()` pasa a armar la cadena del aviso como
`estado + ":" + capturaEncendida + ":" + rechazados + ":" + relojDesfasado` (con `actual == null` → `0` y
`false`), así cada pasada que sume rechazos o cambie el reloj emite `cambio` (la llamada ya existe al final de
`pasada()`, `CanalDelRastro.java:311`). `armar()` NO cambia. El E2E (Tarea 4) adjunta el informe del plugin, que
es donde se leen los motivos.

`RastroNativoPlugin.informe()` agrega, sin quitar nada:
```java
JSObject motivos = new JSObject();
if (actual != null) {
    for (java.util.Map.Entry<String, Integer> motivo : actual.rechazadosPorMotivo().entrySet()) {
        motivos.put(motivo.getKey(), motivo.getValue());
    }
}
respuesta.put("rechazadosPorMotivo", motivos);
respuesta.put("relojDesfasado", actual != null && actual.relojDesfasado());
```

Tests JVM, escritos PRIMERO.

En `ReglasDeSubidaTest.java` (agregar imports `java.util.Map`, `java.util.TreeMap`, `java.util.Collections`
si faltan):
```java
@Test
public void leeLosRechazosPorMotivoDelLote() {
    Map<String, Integer> esperado = new TreeMap<>();
    esperado.put("fuera_de_zona", 1);
    esperado.put("sello_futuro", 2);

    assertEquals(esperado, ReglasDeSubida.rechazadosPorMotivo(
        "{\"aceptados\":7,\"rechazados\":3,\"rechazados_por_motivo\":{\"fuera_de_zona\":1,\"sello_futuro\":2}}"));
}

@Test
public void sinRechazosNoHayMotivosAunqueElCuerpoTraigaUnMapa() {
    assertEquals(Collections.emptyMap(), ReglasDeSubida.rechazadosPorMotivo("{\"aceptados\":3,\"rechazados\":0}"));
    assertEquals(Collections.emptyMap(), ReglasDeSubida.rechazadosPorMotivo("{\"rechazados\":0,\"rechazados_por_motivo\":{\"sello_futuro\":2}}"));
    assertEquals(Collections.emptyMap(), ReglasDeSubida.rechazadosPorMotivo(null));
    assertEquals(Collections.emptyMap(), ReglasDeSubida.rechazadosPorMotivo("<html>"));
}

@Test
public void unServidorAnteriorSinMapaCuentaTodoSinMotivo() {
    assertEquals(Collections.singletonMap(ReglasDeSubida.SIN_MOTIVO, 4), ReglasDeSubida.rechazadosPorMotivo("{\"aceptados\":1,\"rechazados\":4}"));
}

@Test
public void unMapaQueNoCuadraConRechazadosNoSeCree() {
    // Suma de más: el mapa se ignora entero.
    assertEquals(Collections.singletonMap(ReglasDeSubida.SIN_MOTIVO, 1),
        ReglasDeSubida.rechazadosPorMotivo("{\"rechazados\":1,\"rechazados_por_motivo\":{\"sello_futuro\":5}}"));

    // Suma de menos: lo que falta va a sin_motivo.
    Map<String, Integer> esperado = new TreeMap<>();
    esperado.put("sello_futuro", 1);
    esperado.put(ReglasDeSubida.SIN_MOTIVO, 2);
    assertEquals(esperado, ReglasDeSubida.rechazadosPorMotivo("{\"rechazados\":3,\"rechazados_por_motivo\":{\"sello_futuro\":1}}"));

    // Claves que no son motivos (mayúsculas, espacios, inyección) no se leen.
    assertEquals(Collections.singletonMap(ReglasDeSubida.SIN_MOTIVO, 2),
        ReglasDeSubida.rechazadosPorMotivo("{\"rechazados\":2,\"rechazados_por_motivo\":{\"Sello Futuro\":1,\"a\\\"b\":1}}"));
}

@Test
public void laClaveNuevaNoConfundeAlContadorDeRechazados() {
    assertEquals(3, ReglasDeSubida.rechazados("{\"aceptados\":1,\"rechazados\":3,\"rechazados_por_motivo\":{\"sello_futuro\":3}}"));
    assertEquals(3, ReglasDeSubida.rechazados("{\"rechazados_por_motivo\":{\"sello_futuro\":3},\"rechazados\":3}"));
}

@Test
public void distingueLosMotivosDeReloj() {
    assertTrue(ReglasDeSubida.hayMotivoDeReloj(Collections.singletonMap("sello_futuro", 1)));
    assertTrue(ReglasDeSubida.hayMotivoDeReloj(Collections.singletonMap("sello_anterior_al_turno", 1)));
    assertFalse(ReglasDeSubida.hayMotivoDeReloj(Collections.singletonMap("fuera_de_zona", 3)));
    assertFalse(ReglasDeSubida.hayMotivoDeReloj(Collections.singletonMap("sello_futuro", 0)));
    assertFalse(ReglasDeSubida.hayMotivoDeReloj(Collections.emptyMap()));
}
```

En `SubidaDeRastroTest.java` (agregar imports `java.util.Map`, `java.util.TreeMap`, `java.util.Collections`,
`static org.junit.Assert.fail` si faltan):
```java
@Test
public void cuentaLosRechazosPorMotivoYLosSacaDeLaColaSinReintentar() {
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"fuera_de_zona\":1}}");
    llega(0);
    assertEquals(1, transporte.cuerpos.size());

    // El 1 y el 2 llegan DENTRO de la ventana: salen juntos en el segundo lote.
    llega(1);
    llega(2);
    assertEquals(1, transporte.cuerpos.size());

    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":2,\"rechazados_por_motivo\":{\"fuera_de_zona\":1,\"sello_futuro\":1}}");
    subida.enviar(false);

    assertEquals(2, transporte.cuerpos.size());
    assertEquals(2, puntosEn(transporte.cuerpos.get(1)));

    Map<String, Integer> esperado = new TreeMap<>();
    esperado.put("fuera_de_zona", 2);
    esperado.put("sello_futuro", 1);

    assertEquals(esperado, subida.rechazadosPorMotivo());
    assertEquals(3, subida.rechazados());
    // Lo rechazado NO se reintenta: la cola queda vacía y no sale otro lote.
    assertEquals(0, subida.pendientes());
    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    subida.enviar(false);
    assertEquals(2, transporte.cuerpos.size());
}

@Test
public void unRechazoDeRelojMarcaElRelojDesfasadoYUnLoteLimpioLoApaga() {
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"sello_futuro\":1}}");
    llega(0);
    assertTrue(subida.relojDesfasado());

    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"fuera_de_zona\":1}}");
    llega(1);
    assertFalse(subida.relojDesfasado());

    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"sello_anterior_al_turno\":1}}");
    llega(2);
    assertTrue(subida.relojDesfasado());

    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    transporte.contestar(200, null, "{\"aceptados\":1,\"rechazados\":0}");
    llega(3);
    assertFalse(subida.relojDesfasado());
}

@Test
public void elRelojSeMarcaTambienEnElTelefonoDeReservaYUnFalloNoLoToca() {
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"sello_futuro\":1},\"omitidos\":0,\"reporta\":false}");
    llega(0);
    assertTrue(subida.relojDesfasado());
    assertEquals(Collections.singletonMap("sello_futuro", 1), subida.rechazadosPorMotivo());

    ahora += ReglasDeSubida.ESPERA_SIN_REPORTAR_MS;
    transporte.contestar(503);
    llega(1);
    assertTrue(subida.relojDesfasado());
    assertEquals(Collections.singletonMap("sello_futuro", 1), subida.rechazadosPorMotivo());
}

@Test
public void unServidorAnteriorQueNoExplicaLosRechazosLosCuentaSinMotivo() {
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1}");
    llega(0);

    assertEquals(Collections.singletonMap(ReglasDeSubida.SIN_MOTIVO, 1), subida.rechazadosPorMotivo());
    assertFalse(subida.relojDesfasado());
}

@Test
public void sinRechazosNoHayMotivos() {
    llega(0);

    assertEquals(Collections.emptyMap(), subida.rechazadosPorMotivo());
    assertFalse(subida.relojDesfasado());
}

@Test
public void losMotivosQueSeEntreganSonUnaFotoQueNoSePuedeModificar() {
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"fuera_de_zona\":1}}");
    llega(0);

    Map<String, Integer> foto = subida.rechazadosPorMotivo();

    try {
        foto.put("fuera_de_zona", 99);
        fail("el mapa entregado se pudo modificar");
    } catch (UnsupportedOperationException esperado) {
        // Bien: es de sólo lectura.
    }

    ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
    transporte.contestar(200, null, "{\"aceptados\":0,\"rechazados\":1,\"rechazados_por_motivo\":{\"sello_futuro\":1}}");
    llega(1);

    // La foto no cambia con el lote siguiente: es una copia, no la vista viva.
    assertEquals(Collections.singletonMap("fuera_de_zona", 1), foto);
    assertEquals(2, subida.rechazadosPorMotivo().size());
}
```
Si un test choca con el ritmo de lotes de `llega()` (ventana de 5 s, `reporta:false` con 30 s), se ajusta el
avance de `ahora` en el test para que el lote salga, sin cambiar lo que se afirma.

Comando:
```
bash $S/verificar.sh seg-sello-motivo 2 --rojo '~/bin/carga-segura seg-sello-jvm -- env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./android/gradlew -p android testDebugUnitTest --no-daemon --tests cl.graneros.seguridad.terreno.ReglasDeSubidaTest --tests cl.graneros.seguridad.terreno.SubidaDeRastroTest'
bash $S/verificar.sh seg-sello-motivo 2 '~/bin/carga-segura seg-sello-jvm -- env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./android/gradlew -p android testDebugUnitTest --no-daemon'
```
ANTES del rojo, obligatorio (sin esto Gradle falla en `capacitor.build.gradle:10`: falta
`capacitor-cordova-android-plugins/cordova.variables.gradle`, comprobado el 28-nov):
`bash $S/verificar.sh seg-sello-motivo 2 'npm run app:build && npx cap sync android'` (genera archivos ignorados por git;
si deja algún archivo versionado modificado, se revierte con `git checkout -- <ruta>` y no se commitea). Salida esperada: el rojo falla al compilar (no existen los
métodos); el verde, `BUILD SUCCESSFUL` con TODOS los tests JVM del módulo en verde (incluidos `ColaDeRastroTest`,
`SesionDelRastroTest`, `TransporteHttpDelRastroTest`).

Criterios de aceptación:
- `RastroNativo.estado` trae `rechazadosPorMotivo` (objeto motivo→n) y `relojDesfasado` (boolean), además de
  todo lo de hoy.
- Lo rechazado sale de la cola y no se reintenta; queda contado por motivo.
- El aviso `cambio` sale cuando suben los rechazos o cambia `relojDesfasado`.
- `rastro-nativo-candado.test.ts` sigue verde SIN tocarlo (lo corre la Tarea 3).

## Tarea 3 — Contrato JS del plugin

Archivos: `resources/app-terreno/rastro-nativo.js`, `resources/app-terreno/rastro-nativo.d.ts`,
`resources/app-terreno/rastro-nativo.test.ts`.

Contrato:
- `rastro-nativo.d.ts`, en `InformeDelRastroNativo`, después de `descartados`:
```ts
    /** Los rechazos del servidor por motivo (`sello_futuro`, `fuera_de_zona`…, o `sin_motivo` de un servidor anterior). */
    rechazadosPorMotivo: Record<string, number>;
    /** El último lote entregado tuvo rechazos por la hora del teléfono: hay que revisar el reloj. */
    relojDesfasado: boolean;
```
- `interpretarInforme` agrega `rechazadosPorMotivo: motivos(crudo.rechazadosPorMotivo)` y
  `relojDesfasado: crudo.relojDesfasado === true`, con `motivos()` privado: si no es un objeto plano (null,
  array, otro tipo) → `{}`; si no, `Object.fromEntries(Object.entries(valor).filter(([clave, n]) => /^[a-z][a-z_]{0,38}[a-z]$/.test(clave) && Number.isInteger(n) && n > 0).slice(0, 16))`
  (el tope de 16 se aplica DESPUÉS de filtrar; el patrón no admite `_` al principio ni al final, así `__proto__` no
  entra; `Object.fromEntries` crea propiedades propias). Devuelve un objeto nuevo (nunca el del puente).

Test (`rastro-nativo.test.ts`): el helper `informe()` agrega los defaults `rechazadosPorMotivo: {}` y
`relojDesfasado: false` (las expectativas existentes no cambian), y se agrega en `describe('lo que el plugin informa')`:
```ts
    it('interpretarInforme deja pasar los rechazos por motivo y el reloj desfasado, ya comprobados', () => {
        expect(interpretarInforme(informe({ rechazados: 3, rechazadosPorMotivo: { sello_futuro: 2, fuera_de_zona: 1 }, relojDesfasado: true })))
            .toEqual(informe({ rechazados: 3, rechazadosPorMotivo: { sello_futuro: 2, fuera_de_zona: 1 }, relojDesfasado: true }));

        expect(interpretarInforme(informe({
            rechazadosPorMotivo: { 'Sello Futuro': 1, sello_futuro: -1, fuera_de_zona: 1.5, coordenadas_invalidas: '2', sin_motivo: 0, sello_anterior_al_turno: 4 },
        }))?.rechazadosPorMotivo).toEqual({ sello_anterior_al_turno: 4 });

        for (const raro of [null, [], 'sello_futuro', 7, undefined]) {
            expect(interpretarInforme(informe({ rechazadosPorMotivo: raro }))?.rechazadosPorMotivo).toEqual({});
        }

        expect(interpretarInforme(informe({ relojDesfasado: 'true' }))?.relojDesfasado).toBe(false);
        expect(interpretarInforme(informe({ rechazadosPorMotivo: JSON.parse('{"__proto__":3,"_x":1,"x_":1,"fuera_de_zona":2}') }))?.rechazadosPorMotivo)
            .toEqual({ fuera_de_zona: 2 });
        expect(Object.getPrototypeOf(interpretarInforme(informe({ rechazadosPorMotivo: JSON.parse('{"__proto__":{"a":1}}') }))?.rechazadosPorMotivo)).toBe(Object.prototype);
        expect(interpretarInforme({ estado: 'activo' })).toEqual(informe());

        const muchos = Object.fromEntries(Array.from({ length: 30 }, (_, i) => [`motivo_${String.fromCharCode(97 + (i % 26))}${i >= 26 ? 'x' : ''}`, 1]));
        expect(Object.keys(interpretarInforme(informe({ rechazadosPorMotivo: muchos }))?.rechazadosPorMotivo ?? {})).toHaveLength(16);
    });

    it('un APK anterior sin las claves nuevas da motivos vacíos y reloj sin desfase', () => {
        const anterior = { estado: 'activo', pendientes: 0, recibidos: 2, entregados: 2, rechazados: 0, descartados: 0, ultimoEnvioEn: 5 };

        expect(interpretarInforme(anterior)).toEqual(informe({ recibidos: 2, entregados: 2, ultimoEnvioEn: 5 }));
    });
```
(El generador produce 30 claves distintas que cumplen `/^[a-z][a-z_]{0,38}[a-z]$/`: `motivo_a`…`motivo_z`, `motivo_ax`…`motivo_dx`.)

Comando:
```
bash $S/verificar.sh seg-sello-motivo 3 --rojo 'npx vitest run resources/app-terreno/rastro-nativo.test.ts'
bash $S/verificar.sh seg-sello-motivo 3 'npx vitest run resources/app-terreno/ && npx tsc --noEmit'
```
Salida esperada: el rojo falla en los tests nuevos; el verde, todos los tests de `resources/app-terreno/` y `tsc`
sin errores.

Criterios: contrato tipado y comprobado; informe de un APK anterior sigue interpretándose igual con defaults.

## Tarea 4 — E2E: cero rechazos por motivo, con los motivos en el mensaje

Archivo: `e2e/android/rastro-pantalla-apagada.spec.ts` ÚNICAMENTE (no tocar `e2e/android/dispositivo.ts` ni
`.github/workflows/ci.yml`: los toca otro carril).

Cambios exactos:
1. Tipo `InformeDelRastro` (`:116-125`): agregar al final `rechazadosPorMotivo?: Record<string, number>;` y
   `relojDesfasado?: boolean;` (opcionales: un APK anterior no los trae).
2. Un bloque NUEVO, separado y contiguo, insertado inmediatamente ANTES del comentario
   `// 10. El criterio. Sin relajar umbrales: ...` (hoy `:375`) y después de la anotación `medición` del paso 9.
   NO al final: un punto rechazado no llega a `posiciones_vehiculo`, así que con rechazos la prueba ya muere en
   `expect(medicion.perdidas, ...)` (`:382`) y una aserción al final sería código muerto justo en el caso que
   importa. Ahí la pantalla ya está encendida (paso 8) y el WebView responde. No se toca ninguna otra línea del
   spec (las aserciones existentes de `:398-400` quedan igual).
```ts
  // 9b. Los rechazos del servidor, POR MOTIVO (seg-sello-motivo). Va ANTES del criterio: un punto rechazado
  //     no llega a `posiciones_vehiculo` y la prueba moriría en «perdidas» sin decir por qué. Con rechazos, el
  //     mensaje dice el motivo -reloj (`sello_futuro`, `sello_anterior_al_turno`), zona o formato- y el
  //     informe del plugin queda adjunto. Sin umbrales nuevos: el recorrido normal no tiene NINGÚN rechazo.
  const informeDelPlugin = await estadoDelRastro();
  const porMotivo = informeDelPlugin.rechazadosPorMotivo ?? {};

  await test.info().attach('informe-del-rastro-nativo', {
    body: JSON.stringify(informeDelPlugin, null, 2),
    contentType: 'application/json',
  });

  expect(
    porMotivo,
    `el servidor rechazó puntos del rastro, por motivo: ${JSON.stringify(porMotivo)}; relojDesfasado=${String(informeDelPlugin.relojDesfasado)}; desfase del teléfono=${desfaseDelTelefonoMs} ms`,
  ).toEqual({});
  expect(informeDelPlugin.relojDesfasado ?? false, 'el teléfono quedó con el reloj marcado como desfasado').toBe(false);

```
   (`informeDelPlugin` no lleva coordenadas: el plugin sólo informa estado y contadores, `RastroNativoPlugin.java:249`.)
   Riesgo de conflicto: el otro carril agrega adjuntos «antes de las aserciones»; si al integrar choca en esta
   zona, se conservan los dos bloques uno detrás del otro.

Comando:
```
bash $S/verificar.sh seg-sello-motivo 4 'npx tsc --noEmit -p e2e/tsconfig.json && e2e/node_modules/.bin/playwright test --config e2e/playwright.android.config.ts --list rastro-pantalla-apagada'
```
`e2e/node_modules` ya está copiado (enlaces duros) del checkout principal (es la instalación propia de `e2e/package.json`, con `@playwright/test`; el `playwright` de la raíz no sirve para esto). `--list` sólo comprueba que el spec carga, no necesita emulador. Salida esperada: `tsc` sin errores y el spec
listado. La corrida real en el emulador NO es parte de este carril (la hace el CI del APK).

Criterios: una sola inserción contigua más el tipo; ningún umbral ni aserción existente cambia.

## Verificación final

```
bash $S/verificar.sh seg-sello-motivo final 'red-team-fuzzer .'
bash $S/verificar.sh seg-sello-motivo final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh seg-sello-motivo final 'git diff --check release/claude-apk-1311-20261128...HEAD && git status --porcelain | grep -v "^?? .superpowers/" | wc -l | grep -qx 0'
```
Commits locales, uno por tarea, con `git commit --only -- <rutas>`, mensajes en español con el porqué, sin
atribución a IA. Sin push ni PR.

## Fuera de alcance

- Cualquier cambio de umbral: `MARGEN_DE_RELOJ_EN_MINUTOS` (2), la barrera de `iniciado_en`, la caja
  `bbox_terreno`, los topes del lote (100 puntos, bytes) y los umbrales del E2E.
- Sincronizar la hora del emulador en el E2E: la medición del 28-nov mostró el emulador con `auto_time=1` y el
  mismo reloj que el host (< 1 s); no hay evidencia que lo justifique. Si la próxima corrida muestra
  `sello_futuro`/`sello_anterior_al_turno`, el arreglo de la prueba es fijar la hora del emulador con la del host
  antes del recorrido (`adb shell su 0 date @<epoch del host>` o `adb emu` equivalente) en `dispositivo.ts`,
  que es del otro carril: se propone allá, no se hace acá.
- Mostrar `relojDesfasado` en una pantalla de la app de terreno (banner, texto, a11y, capturas): queda expuesto
  en `RastroNativo.estado` y en el aviso `cambio`; la pantalla es otro carril con parada de UI.
- El punto suelto `POST /api/patrullero/ubicacion` y la foto (F4-32): siguen con su 422; no llevan motivo nuevo.
- La subida web (`resources/app-terreno/api.js`, `rechazadosDelLote`): no lee motivos en este carril.
- La semántica de `entregados` (cuenta el lote entero, también lo rechazado): no se cambia acá.
- Investigar el 0 filas si NO hay rechazos (consulta `posicionesDelTurnoDesde`, `reporta:false`): otro carril.
- `e2e/android/dispositivo.ts`, la tarea de logcat de `.github/workflows/ci.yml`, push, PR, despliegue.

PLAN_LISTO
