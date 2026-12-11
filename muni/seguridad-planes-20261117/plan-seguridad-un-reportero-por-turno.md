# Plan

Que por cada turno reporte la posición UN solo teléfono a la vez, decidido por el servidor, con relevo automático cuando ese teléfono calla, sin perder rastro y sin dejar a la sala a ciegas. Nace detrás del interruptor Pennant `un-reportero-por-turno`, apagado. Cinco tareas: dos del servidor (no exigen APK nuevo) y tres de la app de terreno (van en el APK siguiente). Va DESPUÉS de los planes `posiciones-en-vivo` y `posiciones-por-lote`, ya integrados.

## Diagnóstico

Confirmado leyendo `feature/claude-rastro-nativo-20261118` (HEAD `63c21b78`) y con un prototipo fuera del repo (`/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-un-reportero-por-turno/`: copia del repo con los cambios del servidor, y copia de `resources/app-terreno/` del prototipo de `posiciones-por-lote` con los cambios de la app). Diseño completo: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-un-reportero-por-turno.md`.

**Hoy reportan los dos teléfonos.**
- `resources/app-terreno/turno.ts:2399-2400`: `cargarTurno()` llama a `arrancarGpsDelTurno()` en todo teléfono cuyo turno tenga patrulla. `arranque-nativo.ts:213-241` no mira el rol. `terreno-nativo.js:262-314` (`reportarUbicacion`) manda o encola cada punto.
- La app no puede elegir sola: `GET turno` entrega la dotación sin decir cuál es quien pregunta (`PatrulleroController.php:381-392`, `tipos.ts` `Ocupante`: «Sin `id`»).
- `SoloPatrulleroConTurno.php:35-39` resuelve el turno por la dotación: cualquier ocupante pasa. `ubicacion()` (`PatrulleroController.php:664-693`) y `ubicacionLote()` (`:709-781`) guardan lo que llegue. El código ya lo dice: `:75-80` («La dotación de una patrulla son dos personas con dos teléfonos»), `:676-681`, y `PosicionVehiculo.php:33-36` (la clave única `LECTURA_UNICA` lleva las coordenadas porque los dos teléfonos dan lecturas distintas del mismo segundo: el `upsert` no las funde).
- `Vehiculo::registrarRastro()` (`Vehiculo.php:387-444`) guarda, mueve `ultima_*` y difunde por cada petición de cada teléfono.
- `Turno` (`app/Models/Turno.php`) tiene `ocupantes()` (`:133`), `tramos()` (`:160`), `conductor()` (`:695-700`) y nada que diga quién reporta. `RolOcupante` son `Conductor` y `Acompanante`. Ningún código cambia `turno_ocupantes` con el turno abierto (sólo `Turno::abrir()`, `:476-485`): no existe «cambio de conductor» en el sistema.

**Lo que cuesta (medido en el prototipo, sin contar el token, cola en `sync`).** Un lote de un teléfono: 14 sentencias, 2 escrituras (`insert posiciones_vehiculo`, `update vehiculos`) y un trabajo de difusión. Con dos teléfonos, el doble por patrulla.

**Restricciones que el diseño respeta.**
- Pennant guarda en la base (`config/pennant.php`, `'default' => 'database'`): leer un interruptor es una consulta. El plan `posiciones-en-vivo` (Tarea 5) fija el costo por posición; este plan no le suma ninguna consulta a quien reporta.
- La app sólo sondea `GET turno` en primer plano (`arranque-nativo.ts:132-135`): con la pantalla apagada lo único que corre es el oyente del GPS.
- La cola del teléfono descarta lo que recibe un 4xx y avisa al patrullero lo que venga en `rechazados` (`api.js`, `rechazadosDelLote()` y `avisoDePuntosRechazados()`): a una app anterior hay que contestarle 200 y no usar `rechazados`.
- `tests/Feature/ContratoDeTiposDeTerrenoTest.php:105-126` exige que `Patrulla` de `tipos.ts` tenga exactamente las claves de `turnoComoArray()`; las claves de primer nivel de la respuesta CON turno no están cerradas (sólo las del caso sin turno, `:220-228`). Por eso el dato nuevo va en una clave de primer nivel (`reportero`) y no dentro de `patrulla`.
- En producción las migraciones se aplican a mano (`docs/migraciones/*.sql.txt`): el código tiene que funcionar sin la columna mientras el interruptor esté apagado.

**Qué falta:** que el servidor decida quién reporta y lo diga en las respuestas que la app ya recibe; relevo cuando el reportero calla; que el teléfono de reserva no envíe cada punto pero pueda tomar el relevo y cubrir el tramo; que el pánico reporte siempre; tolerar APK anteriores.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un servicio con una decisión (`ReporteroDelTurno`), un valor inmutable con su resultado (`DecisionDeRastro`) y un `UPDATE` condicional; en la app, un módulo de estado y un búfer en memoria. Sin jerarquías.

## Tarea 1

**Servidor: quién reporta. El reportero se fija al cargar el turno y `GET turno` lo dice.**

Archivos: `database/migrations/2026_11_19_090000_agregar_reportero_a_turnos.php` (nuevo), `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt` (nuevo), `app/Models/Turno.php`, `config/features.php`, `config/despacho.php`, `app/Services/Terreno/ReporteroDelTurno.php` (nuevo), `app/Http/Controllers/Api/PatrulleroController.php`, `tests/Feature/UnReporteroPorTurnoTest.php` (nuevo), `tests/Feature/UnReporteroPorTurnoConcurrenteTest.php` (nuevo).

Reglas:
1. **Migración aditiva** (dos columnas nulables en `turnos`, sin llave foránea ni índice; `null` = reportan todos, que es el estado de todos los turnos de hoy). Archivo completo:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Un solo teléfono reporta la posición por turno (interruptor
 * `un-reportero-por-turno`).
 *
 * `turnos.reportero_user_id` dice a cuál de los ocupantes le toca reportar y
 * `reportero_desde`, desde cuándo. null = la regla no rige para ese turno:
 * reportan todos, como siempre (todos los turnos de hoy). Aditiva: dos columnas
 * nulables, sin llave foránea ni índice -es un puntero blando que se valida en
 * cada uso contra la dotación-. Aplicar a mano antes de ENCENDER el
 * interruptor; ver `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('turnos', function (Blueprint $tabla): void {
            $tabla->unsignedBigInteger('reportero_user_id')->nullable();
            $tabla->timestamp('reportero_desde')->nullable();
        });
    }

    public function down(): void
    {
        Schema::table('turnos', function (Blueprint $tabla): void {
            $tabla->dropColumn(['reportero_user_id', 'reportero_desde']);
        });
    }
};
```

2. `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`, con el mismo formato que `docs/migraciones/2026-11-18-desvinculado-en.sql.txt` (propósito, conteo de control, riesgo, orden, rollback, el `alter table` y el `INSERT` en `migrations`). El SQL se obtiene con `php artisan migrate --pretend` en una base desechable; no escribirlo de memoria. Orden que debe decir: **el código puede desplegarse antes que la columna** (con el interruptor apagado no la lee ni la escribe; encendido sin columna, la regla no rige); la columna tiene que existir **antes de encender el interruptor**.
3. `app/Models/Turno.php`: agregar al docblock `@property int|null $reportero_user_id A cuál de los ocupantes le toca reportar la posición; null = reportan todos.` y `@property Carbon|null $reportero_desde Desde cuándo.`, y a `casts()` `'reportero_desde' => 'datetime'`. **No** agregarlas a `$fillable`. No tocar `abrir()`, `cerrar()` ni ninguna firma.
4. `config/features.php`: `'un-reportero-por-turno' => false,` al final, con un comentario que diga qué hace, que nace apagado, que exige la migración de la regla 1 antes de encenderse y cómo se enciende (`php artisan feature un-reportero-por-turno encendida`). **No** se agrega a `InterruptoresAdministrables` (el panel): ver «Fuera de alcance».
5. `config/despacho.php`, después de `rastro_dias`, con un comentario por clave:

```php
    'reportero' => [
        // Segundos de silencio del teléfono que reporta antes de pasarle el
        // relevo al otro. El servicio lo acota entre 20 y 90.
        'relevo_tras_s' => (int) env('DESPACHO_REPORTERO_RELEVO_TRAS_S', 45),
        // Si el conductor recupera el relevo cuando vuelve a presentarse.
        'vuelve_al_conductor' => (bool) env('DESPACHO_REPORTERO_VUELVE_AL_CONDUCTOR', true),
        // Cuánto conserva el relevo quien lo recibió antes de que el conductor
        // pueda recuperarlo: sin esto, una señal que va y viene lo haría rebotar.
        'retencion_s' => (int) env('DESPACHO_REPORTERO_RETENCION_S', 120),
    ],
```

6. `app/Services/Terreno/ReporteroDelTurno.php`. En ESTA tarea, exactamente este archivo (la Tarea 2 le agrega el resto; no adelantar métodos sin uso, PHPStan los marca):

```php
<?php

declare(strict_types=1);

namespace App\Services\Terreno;

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use Illuminate\Support\Facades\Cache;
use Laravel\Pennant\Feature;

/**
 * Cuál de los teléfonos de un turno reporta la posición del móvil.
 *
 * Un turno puede llevar dos ocupantes con la app abierta y hasta ahora los dos
 * mandaban el mismo recorrido: el doble de peticiones, escrituras, trabajos y
 * avisos a la sala por patrulla. Con el interruptor `un-reportero-por-turno`
 * reporta UNO, y lo decide el servidor:
 *
 * - nace en quien conduce (o en quien pregunta, si el turno no tiene conductor);
 * - si el reportero calla `despacho.reportero.relevo_tras_s` segundos mientras
 *   el otro teléfono sigue presentando puntos, el relevo pasa a ese otro;
 * - el conductor lo recupera cuando vuelve, pero no antes de
 *   `despacho.reportero.retencion_s` (sin eso, una señal que va y viene haría
 *   rebotar el relevo);
 * - con un pánico abierto del turno la regla se suspende: reportan todos.
 *
 * LO QUE CUESTA. Quién reporta vive en `turnos.reportero_user_id`, y el turno
 * ya lo trae cargado `SoloPatrulleroConTurno`: la posición de quien reporta no
 * agrega NINGUNA consulta, sólo una escritura en la caché (su latido). El
 * interruptor de Pennant -que sí es una consulta- se lee al consultar el turno
 * y en la petición de quien NO reporta, que es justo donde la regla descarta
 * algo: apagado, nunca se descarta un punto.
 *
 * LO QUE NO HACE. No pierde evidencia: lo que un teléfono capturó antes de que
 * el reportero vigente tomara el relevo se guarda siempre, llegue cuando llegue.
 */
final class ReporteroDelTurno
{
    public const string INTERRUPTOR = 'un-reportero-por-turno';

    /**
     * Al consultar el turno: fija el reportero si falta y dice si a este
     * teléfono le toca. `null`: la regla no rige (interruptor apagado).
     */
    public function alConsultarTurno(Turno $turno, User $usuario, bool $enPanico): ?bool
    {
        // Sin la columna (la migración todavía no se aplicó) la regla no rige,
        // aunque alguien encienda el interruptor: el turno tiene que cargar igual.
        if (! array_key_exists('reportero_user_id', $turno->getAttributes())) {
            return null;
        }

        if (! Feature::active(self::INTERRUPTOR)) {
            $this->soltar($turno);

            return null;
        }

        $reporteroId = $this->reporteroDe($turno);

        if ($reporteroId === null) {
            $conductorId = $turno->ocupantes()->where('rol', RolOcupante::Conductor)->value('user_id');
            $elegido = $conductorId === null ? (int) $usuario->id : (int) $conductorId;

            $reporteroId = $this->entregar($turno, null, $elegido, 'inicio', $usuario) ? $elegido : $this->reporteroVigente($turno);
        }

        return $enPanico || $reporteroId === (int) $usuario->id;
    }

    private function reporteroDe(Turno $turno): ?int
    {
        $valor = $turno->getAttribute('reportero_user_id');

        return $valor === null ? null : (int) $valor;
    }

    private function reporteroVigente(Turno $turno): ?int
    {
        $valor = Turno::query()->whereKey($turno->getKey())->value('reportero_user_id');

        return $valor === null ? null : (int) $valor;
    }

    /**
     * Cambia el reportero SÓLO si sigue siendo el que esta petición leyó: de dos
     * peticiones que compiten por el mismo relevo, una sola lo recibe. Va por
     * el constructor de consultas, sin eventos del modelo: no es un cambio que
     * la sala dibuje.
     */
    private function entregar(Turno $turno, ?int $anterior, int $nuevo, string $motivo, User $autor): bool
    {
        $ahora = now();

        $cambio = Turno::query()->toBase()
            ->where('id', $turno->getKey())
            ->when(
                $anterior === null,
                fn ($consulta) => $consulta->whereNull('reportero_user_id'),
                fn ($consulta) => $consulta->where('reportero_user_id', $anterior),
            )
            ->update(['reportero_user_id' => $nuevo, 'reportero_desde' => $ahora]);

        if ($cambio === 0) {
            return false;
        }

        $turno->setRawAttributes([...$turno->getAttributes(), 'reportero_user_id' => $nuevo, 'reportero_desde' => $ahora->toDateTimeString()], true);
        $this->latir($turno);

        // Quién y por qué, nunca dónde (Ley 21.719): la bitácora del relevo no
        // lleva coordenadas.
        activity('terreno')
            ->performedOn($turno)
            ->causedBy($autor)
            ->event('relevo-de-reportero')
            ->withProperties(['motivo' => $motivo, 'de_user_id' => $anterior, 'a_user_id' => $nuevo])
            ->log('Relevo del teléfono que reporta la posición');

        return true;
    }

    /** Interruptor apagado: el turno vuelve a «reportan todos». */
    private function soltar(Turno $turno): void
    {
        if ($this->reporteroDe($turno) === null) {
            return;
        }

        Turno::query()->toBase()->where('id', $turno->getKey())->update(['reportero_user_id' => null, 'reportero_desde' => null]);
        $turno->setRawAttributes([...$turno->getAttributes(), 'reportero_user_id' => null, 'reportero_desde' => null], true);
    }

    private function relevoTras(): int
    {
        return max(20, min(90, (int) config('despacho.reportero.relevo_tras_s', 45)));
    }

    /** El reportero mandó algo: su latido vive `relevo_tras_s` segundos. */
    private function latir(Turno $turno): void
    {
        Cache::put("reportero:latido:{$turno->getKey()}", 1, $this->relevoTras());
    }
}
```

   Puntos que no se negocian: el interruptor se lee con `Feature::active()` (scope global, como el resto); el cambio de reportero es UN `UPDATE` condicionado al valor leído (`whereNull` / `where`), por el constructor de consultas y sin eventos del modelo (`TurnoObserver` no debe avisar a la sala por esto); la bitácora va al canal `terreno` de `activity()`, con `event('relevo-de-reportero')` y sólo `motivo`, `de_user_id`, `a_user_id` (**sin coordenadas**, Ley 21.719); nada de esto va a `Log::` ni a Telegram.
7. `PatrulleroController`: inyectar el servicio y usarlo en `turno()`. `panicoPropio($turno)` se calcula UNA vez y se reusa. La clave `reportero` sólo viaja cuando la regla rige. El caso sin turno no cambia (sigue con sus cuatro claves exactas). Cambio exacto (los números de línea de todos los `diff` de este plan son los de `63c21b78` o los del prototipo: ubicar por el contexto, no por el número):

```diff
@@ -34,6 +34,7 @@
 use App\Services\Despacho\RegistroDePanico;
 use App\Services\Despacho\ReglaDelPanico;
 use App\Services\Terreno\FotoDeTerreno;
+use App\Services\Terreno\ReporteroDelTurno;
 use App\Support\AvisoEnVivo;
 use App\Support\Roles;
 use App\Support\Terreno\SelloDeCaptura;
@@ -90,6 +91,7 @@
     public function __construct(
         private readonly Despachador $despachador,
         private readonly RegistroDePanico $registroDePanico,
+        private readonly ReporteroDelTurno $reportero,
     ) {}
 
     /** Qué móvil tripula y qué tiene asignado ahora mismo. */
@@ -108,6 +110,9 @@
             ]);
         }
 
+        $panicoPropio = $this->panicoPropio($turno);
+        $teToca = $this->reportero->alConsultarTurno($turno, $this->autor($request), $panicoPropio !== null);
+
         return response()->json([
             'patrulla' => $this->turnoComoArray($turno),
             'dotacion' => $this->dotacionComoArray($turno),
@@ -121,7 +126,10 @@
             'resumen' => $this->resumenDelTurno($turno),
             // El pánico que pidió esta patrulla: no es «su» incidente (no lo
             // atiende ni lo opera), así que no viaja en `incidente`.
-            'panico_propio' => $this->panicoPropio($turno),
+            'panico_propio' => $panicoPropio,
+            // Sólo con el interruptor `un-reportero-por-turno` encendido: sin la
+            // clave, la app reporta como siempre.
+            ...($teToca === null ? [] : ['reportero' => ['te_toca' => $teToca]]),
         ]);
     }
 
```

8. No tocar `Vehiculo.php`, `SoloPatrulleroConTurno`, `TurnoObserver`, `routes/api.php` ni `phpunit.xml`.

Tests de aceptación.

`tests/Feature/UnReporteroPorTurnoTest.php` (archivo completo; pasa en el prototipo):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Despacho\RegistroDePanico;
use App\Services\Terreno\ReporteroDelTurno;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * UN SOLO TELÉFONO POR TURNO REPORTA LA POSICIÓN: QUIÉN ES.
 *
 * Un turno puede llevar conductor y acompañante, cada uno con la app abierta, y
 * los dos mandaban el recorrido del mismo móvil. Con el interruptor
 * `un-reportero-por-turno` encendido reporta uno, y lo decide el servidor. Acá,
 * la primera mitad: quién es y cómo se entera cada teléfono al cargar el turno.
 *
 * - apagado (por defecto) el turno no dice nada y nada se fija;
 * - encendido, el reportero nace en el conductor (o en quien pregunta, si el
 *   turno no tiene conductor) y `GET turno` trae `reportero.te_toca`;
 * - con un pánico abierto del turno les toca a todos;
 * - apagarlo suelta el turno en la consulta siguiente;
 * - sin la columna (migración sin aplicar) la regla no rige y el turno carga.
 *
 * El relevo y lo que pasa con las posiciones: `RelevoDelReporteroTest`.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->conductor = User::factory()->create();
    $this->conductor->assignRole(Roles::PATRULLERO);

    $this->acompanante = User::factory()->create();
    $this->acompanante->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir([
        [$this->conductor, RolOcupante::Conductor],
        [$this->acompanante, RolOcupante::Acompanante],
    ], Vehiculo::factory()->create(['codigo' => 'M-07']), $this->operador);
});

/**
 * El teléfono de `$quien` carga el turno en la app.
 *
 * @return array<string, mixed>
 */
function turnoEnElTelefono(object $caso, User $quien): array
{
    Sanctum::actingAs($quien, ['terreno']);

    return (array) $caso->getJson('/api/patrullero/turno')->assertOk()->json();
}

it('apagado (por defecto) el turno no trae la clave reportero y no se fija nada', function () {
    expect(Feature::active(ReporteroDelTurno::INTERRUPTOR))->toBeFalse()
        ->and(turnoEnElTelefono($this, $this->conductor))->not->toHaveKey('reportero')
        ->and(turnoEnElTelefono($this, $this->acompanante))->not->toHaveKey('reportero')
        ->and($this->turno->fresh()->reportero_user_id)->toBeNull()
        ->and(Activity::query()->where('event', 'relevo-de-reportero')->count())->toBe(0);
});

it('encendido, el reportero nace en el conductor aunque pregunte primero el acompañante', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);

    expect(turnoEnElTelefono($this, $this->acompanante)['reportero'])->toBe(['te_toca' => false])
        ->and(turnoEnElTelefono($this, $this->conductor)['reportero'])->toBe(['te_toca' => true]);

    $turno = $this->turno->fresh();

    expect($turno->reportero_user_id)->toBe($this->conductor->id)
        ->and($turno->reportero_desde)->not->toBeNull();

    // Una sola anotación, sin coordenadas: quién y por qué.
    $anotaciones = Activity::query()->where('event', 'relevo-de-reportero')->get();

    expect($anotaciones)->toHaveCount(1)
        ->and($anotaciones[0]->log_name)->toBe('terreno')
        ->and($anotaciones[0]->subject_id)->toBe($this->turno->id)
        ->and($anotaciones[0]->properties->all())->toBe(['motivo' => 'inicio', 'de_user_id' => null, 'a_user_id' => $this->conductor->id]);
});

it('con un solo ocupante le toca a él, sea cual sea su rol', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);

    $solo = User::factory()->create();
    $solo->assignRole(Roles::PATRULLERO);
    $turno = Turno::abrir([[$solo, RolOcupante::Acompanante]], Vehiculo::factory()->create(['codigo' => 'M-08']), $this->operador);

    expect(turnoEnElTelefono($this, $solo)['reportero'])->toBe(['te_toca' => true])
        ->and($turno->fresh()->reportero_user_id)->toBe($solo->id);
});

it('con un pánico abierto del turno, el turno le dice a los dos teléfonos que les toca', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);
    turnoEnElTelefono($this, $this->conductor);

    app(RegistroDePanico::class)->registrar($this->turno, $this->acompanante, null, null, 'Pánico de prueba', []);

    expect(turnoEnElTelefono($this, $this->acompanante)['reportero'])->toBe(['te_toca' => true])
        ->and(turnoEnElTelefono($this, $this->conductor)['reportero'])->toBe(['te_toca' => true])
        // El pánico no cambia de quién es el relevo.
        ->and($this->turno->fresh()->reportero_user_id)->toBe($this->conductor->id);
});

it('apagar el interruptor suelta el turno en la consulta siguiente', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);
    turnoEnElTelefono($this, $this->conductor);

    expect($this->turno->fresh()->reportero_user_id)->toBe($this->conductor->id);

    Feature::deactivate(ReporteroDelTurno::INTERRUPTOR);

    expect(turnoEnElTelefono($this, $this->acompanante))->not->toHaveKey('reportero')
        ->and($this->turno->fresh()->reportero_user_id)->toBeNull()
        ->and($this->turno->fresh()->reportero_desde)->toBeNull();
});

it('encendido sin la columna (migración sin aplicar) la regla no rige y el turno carga igual', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);

    // Un turno como lo leería el servidor antes de la migración: sin la columna.
    $turno = Turno::query()->findOrFail($this->turno->id);
    $atributos = $turno->getAttributes();
    unset($atributos['reportero_user_id'], $atributos['reportero_desde']);
    $turno->setRawAttributes($atributos, true);

    expect(app(ReporteroDelTurno::class)->alConsultarTurno($turno, $this->conductor, false))->toBeNull()
        ->and($this->turno->fresh()->reportero_user_id)->toBeNull();
});
```

`tests/Feature/UnReporteroPorTurnoConcurrenteTest.php` (archivo completo; grupo `concurrencia`, mismo armazón que `RastroPorLotesConcurrenteTest`; en el prototipo pasa tres veces seguidas y **falla** si se le quita la condición al `UPDATE` de `entregar()`):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Terreno\ReporteroDelTurno;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Process\Pool;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Process;
use Laravel\Pennant\Feature;
use Spatie\Permission\PermissionRegistrar;

/*
 * LOS DOS TELÉFONOS DE UN TURNO PREGUNTAN A LA VEZ QUIÉN REPORTA.
 *
 * Con `un-reportero-por-turno` encendido, la primera consulta del turno fija el
 * reportero. Conductor y acompañante abren la app al mismo tiempo: varias
 * peticiones leen «sin reportero» en el mismo instante y todas intentan
 * fijarlo (y, si el turno no tiene conductor, cada una se propone a sí misma). El cambio va condicionado en el propio `UPDATE` (sólo si sigue
 * siendo el que la petición leyó), así que UNA sola lo fija, queda UNA sola
 * anotación y a cada teléfono se le contesta lo mismo que quedó en la base.
 *
 * Procesos de verdad y sin `RefreshDatabase`, por lo mismo que
 * `RastroPorLotesConcurrenteTest`: dos peticiones de un mismo proceso nunca son
 * simultáneas, y los hijos tienen que ver comiteado lo que siembra el padre.
 *
 * CÓMO SE FUERZA LA CARRERA. Cada hijo lee el turno ANTES de la barrera -lo que
 * en producción hace `SoloPatrulleroConTurno` al entrar la petición- y decide
 * DESPUÉS: los doce deciden con un turno que dice «sin reportero». Por HTTP la
 * ventana entre leer y decidir son milisegundos y la carrera casi nunca se da
 * (comprobado: sin la condición del `UPDATE`, la versión por HTTP pasaba igual).
 */

/** Cuántos procesos preguntan a la vez (la mitad con cada ocupante). */
const PROCESOS_QUE_PREGUNTAN_POR_EL_REPORTERO = 12;

/**
 * @return array<string, int>
 */
function reporteroConcurrenteMaximos(): array
{
    return collect(['users', 'roles', 'permissions', 'vehiculos', 'turnos', 'activity_log', 'features'])
        ->mapWithKeys(fn (string $tabla): array => [$tabla => (int) DB::table($tabla)->max('id')])
        ->all();
}

/**
 * Deja la base de pruebas como la encontró.
 *
 * @param  array<string, int>  $maximos
 */
function reporteroConcurrenteLimpiar(array $maximos): void
{
    $usuarios = DB::table('users')->where('id', '>', $maximos['users'])->pluck('id');

    DB::table('activity_log')->where('id', '>', $maximos['activity_log'])->delete();
    DB::table('turnos')->where('id', '>', $maximos['turnos'])->delete();
    DB::table('vehiculos')->where('id', '>', $maximos['vehiculos'])->delete();
    DB::table('notifications')->where('notifiable_type', User::class)->whereIn('notifiable_id', $usuarios)->delete();
    DB::table('model_has_roles')->where('model_type', User::class)->whereIn('model_id', $usuarios)->delete();
    DB::table('model_has_permissions')->where('model_type', User::class)->whereIn('model_id', $usuarios)->delete();
    DB::table('users')->whereIn('id', $usuarios)->delete();
    DB::table('roles')->where('id', '>', $maximos['roles'])->delete();
    DB::table('permissions')->where('id', '>', $maximos['permissions'])->delete();
    DB::table('features')->where('id', '>', $maximos['features'])->delete();

    Feature::flushCache();
    app(PermissionRegistrar::class)->forgetCachedPermissions();
}

/**
 * El proceso hijo: lee el turno, espera la barrera y recién entonces pregunta
 * quién reporta. Contesta lo que le dijeron.
 */
function reporteroConcurrenteScriptDeHijo(): string
{
    $base = base_path();
    $script = tempnam(sys_get_temp_dir(), 'reportero_concurrencia_');

    if ($script === false) {
        throw new RuntimeException('no se pudo crear el script temporal');
    }

    file_put_contents($script, <<<PHP
        <?php

        require '{$base}/vendor/autoload.php';

        \$app = require '{$base}/bootstrap/app.php';
        \$app->make(Illuminate\\Contracts\\Console\\Kernel::class)->bootstrap();

        try {
            // Lo que la petición ya trae leído al llegar al controlador.
            \$turno = App\\Models\\Turno::query()->findOrFail((int) \$argv[1]);
            \$usuario = App\\Models\\User::query()->findOrFail((int) \$argv[2]);
            \$arranque = (float) \$argv[3];

            // La barrera: todos deciden en el mismo instante.
            while (microtime(true) < \$arranque) {
                usleep(1_000);
            }

            \$teToca = \$app->make(App\\Services\\Terreno\\ReporteroDelTurno::class)->alConsultarTurno(\$turno, \$usuario, false);

            echo 'OK:'.var_export(\$teToca, true);
        } catch (Throwable \$e) {
            echo 'ERROR:'.\$e::class.':'.\$e->getMessage();
        }
        PHP);

    return $script;
}

/**
 * Suelta los procesos a la vez y devuelve lo que contestó cada uno.
 *
 * @param  list<int>  $usuarios  Quién pregunta en cada proceso.
 * @return Collection<int, string>
 */
function reporteroConcurrenteCorrer(string $script, int $turnoId, array $usuarios): Collection
{
    // Cinco segundos de margen para que todos terminen de arrancar y de leer.
    $arranque = microtime(true) + 5;

    $resultados = Process::pool(function (Pool $pool) use ($script, $turnoId, $usuarios, $arranque): void {
        foreach ($usuarios as $indice => $usuarioId) {
            $pool->as((string) $indice)
                ->path(base_path())
                ->env([
                    'DB_DATABASE' => (string) config('database.connections.mariadb.database'),
                    'APP_DEBUG' => 'true',
                ])
                ->timeout(120)
                ->command(['php', $script, (string) $turnoId, (string) $usuarioId, (string) $arranque]);
        }
    })->run();

    return $resultados->collect()->map(fn ($resultado): string => trim($resultado->output()));
}

it('dos teléfonos de un turno sin conductor preguntan a la vez: el reportero se fija una sola vez y a cada uno se le contesta lo que quedó', function () {
    $maximos = reporteroConcurrenteMaximos();
    $script = null;

    try {
        $this->seed(RolesSeeder::class);

        $operador = User::factory()->create();
        $operador->assignRole(Roles::OPERADOR);

        $uno = User::factory()->create();
        $uno->assignRole(Roles::PATRULLERO);

        $otro = User::factory()->create();
        $otro->assignRole(Roles::PATRULLERO);

        // SIN conductor a propósito: cada teléfono se propone a sí mismo, que
        // es el único caso en que los que compiten quieren escribir valores
        // distintos. (Con conductor todos escriben el mismo y no hay nada que
        // perder.)
        $turno = Turno::abrir([
            [$uno, RolOcupante::Acompanante],
            [$otro, RolOcupante::Acompanante],
        ], Vehiculo::factory()->create(), $operador);

        Feature::activate(ReporteroDelTurno::INTERRUPTOR);

        $usuarios = [];

        for ($i = 0; $i < PROCESOS_QUE_PREGUNTAN_POR_EL_REPORTERO; $i++) {
            $usuarios[] = $i % 2 === 0 ? $uno->id : $otro->id;
        }

        $script = reporteroConcurrenteScriptDeHijo();
        $salidas = reporteroConcurrenteCorrer($script, $turno->id, $usuarios);

        $elegido = (int) DB::table('turnos')->where('id', $turno->id)->value('reportero_user_id');

        expect([$uno->id, $otro->id])->toContain($elegido);

        // A cada proceso se le contestó lo que quedó en la base: `true` a los
        // del elegido y `false` a los del otro, sin excepción.
        $esperadas = collect($usuarios)->map(fn (int $usuarioId): string => $usuarioId === $elegido ? 'OK:true' : 'OK:false')->all();

        expect($salidas->values()->all())->toBe($esperadas)
            ->and(DB::table('activity_log')->where('id', '>', $maximos['activity_log'])->where('event', 'relevo-de-reportero')->count())->toBe(1);
    } finally {
        if ($script !== null) {
            @unlink($script);
        }

        reporteroConcurrenteLimpiar($maximos);
    }
})->group('concurrencia');
```

Comprobado en el prototipo: los seis casos y el de concurrencia con este estado intermedio (sin lo de la Tarea 2), Pint y PHPStan sobre los archivos tocados, y que `ContratoDeTiposDeTerrenoTest` e `InterruptoresDeFeaturesTest` (que exige que toda feature declarada la lea algún código) siguen en verde.

Verificación:
```
bash "$S/verificar.sh" un-reportero-por-turno 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/UnReporteroPorTurnoTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/UnReporteroPorTurnoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/ResumenDelTurnoTest.php tests/Feature/CentralEnElTurnoTest.php tests/Feature/SenalEnElTurnoTest.php tests/Feature/PanicoNaceSinAsignarTest.php tests/Feature/TurnoConPanicoAbiertoTest.php tests/Feature/SinLazyLoadingTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/UnReporteroPorTurnoConcurrenteTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 1 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" un-reportero-por-turno 1 './vendor/bin/pint --test'
```

Commit: `feat(terreno): el servidor fija qué teléfono del turno reporta la posición y lo dice al cargar el turno`

## Tarea 2

**Servidor: el rastro y el relevo. Lo del reportero se guarda, lo reciente de la reserva se omite sin error, y el relevo pasa cuando el reportero calla.**

Archivos: `app/Support/Terreno/DecisionDeRastro.php` (nuevo), `app/Services/Terreno/ReporteroDelTurno.php`, `app/Http/Controllers/Api/PatrulleroController.php`, `tests/Feature/RelevoDelReporteroTest.php` (nuevo), `.env.example`, `docs/DESPLIEGUE.md`, `CHANGELOG.md`.

Reglas:
1. `app/Support/Terreno/DecisionDeRastro.php` (archivo completo):

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use Illuminate\Support\Carbon;

/**
 * Qué hace el servidor con el rastro que acaba de mandar un teléfono.
 *
 * `reporta` es lo que se le contesta: `true` le toca reportar, `false` queda de
 * reserva, `null` la regla no rige para su turno (la respuesta no lleva la
 * clave). `soloAntesDe`, cuando viene, es el corte de quien NO reporta: de lo
 * suyo sólo se guarda lo capturado antes de que el reportero vigente tomara el
 * relevo (el tramo que ese reportero no cubre).
 */
final readonly class DecisionDeRastro
{
    public function __construct(
        public ?bool $reporta,
        public ?Carbon $soloAntesDe = null,
    ) {}

    /** Si un punto capturado en `$marca` entra al rastro. */
    public function guarda(Carbon $marca): bool
    {
        return $this->soloAntesDe === null || $marca->lessThan($this->soloAntesDe);
    }

    /**
     * Lo que se suma a la respuesta: nada si la regla no rige.
     *
     * @return array{reporta?: bool}
     */
    public function paraLaRespuesta(): array
    {
        return $this->reporta === null ? [] : ['reporta' => $this->reporta];
    }
}
```

2. `ReporteroDelTurno`: se le agregan `CANDIDATO_MIN_S`, `alRecibirRastro()`, `desdeCuando()`, `vuelveAlConductor()`, `late()` y `anotarCandidato()`, con sus dos `use` (`DecisionDeRastro`, `Carbon`). Lo escrito en la Tarea 1 no cambia. El archivo queda exactamente así:

```php
<?php

declare(strict_types=1);

namespace App\Services\Terreno;

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Support\Terreno\DecisionDeRastro;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Laravel\Pennant\Feature;

/**
 * Cuál de los teléfonos de un turno reporta la posición del móvil.
 *
 * Un turno puede llevar dos ocupantes con la app abierta y hasta ahora los dos
 * mandaban el mismo recorrido: el doble de peticiones, escrituras, trabajos y
 * avisos a la sala por patrulla. Con el interruptor `un-reportero-por-turno`
 * reporta UNO, y lo decide el servidor:
 *
 * - nace en quien conduce (o en quien pregunta, si el turno no tiene conductor);
 * - si el reportero calla `despacho.reportero.relevo_tras_s` segundos mientras
 *   el otro teléfono sigue presentando puntos, el relevo pasa a ese otro;
 * - el conductor lo recupera cuando vuelve, pero no antes de
 *   `despacho.reportero.retencion_s` (sin eso, una señal que va y viene haría
 *   rebotar el relevo);
 * - con un pánico abierto del turno la regla se suspende: reportan todos.
 *
 * LO QUE CUESTA. Quién reporta vive en `turnos.reportero_user_id`, y el turno
 * ya lo trae cargado `SoloPatrulleroConTurno`: la posición de quien reporta no
 * agrega NINGUNA consulta, sólo una escritura en la caché (su latido). El
 * interruptor de Pennant -que sí es una consulta- se lee al consultar el turno
 * y en la petición de quien NO reporta, que es justo donde la regla descarta
 * algo: apagado, nunca se descarta un punto.
 *
 * LO QUE NO HACE. No pierde evidencia: lo que un teléfono capturó antes de que
 * el reportero vigente tomara el relevo se guarda siempre, llegue cuando llegue.
 */
final class ReporteroDelTurno
{
    public const string INTERRUPTOR = 'un-reportero-por-turno';

    /**
     * Cuánto debe llevar presentando puntos el otro teléfono antes de recibir
     * el relevo. Evita el relevo en falso al arrancar tras una detención: los
     * dos teléfonos vuelven a mandar a la vez y el del reportero puede llegar
     * un instante después.
     */
    public const int CANDIDATO_MIN_S = 20;

    /**
     * Al consultar el turno: fija el reportero si falta y dice si a este
     * teléfono le toca. `null`: la regla no rige (interruptor apagado).
     */
    public function alConsultarTurno(Turno $turno, User $usuario, bool $enPanico): ?bool
    {
        // Sin la columna (la migración todavía no se aplicó) la regla no rige,
        // aunque alguien encienda el interruptor: el turno tiene que cargar igual.
        if (! array_key_exists('reportero_user_id', $turno->getAttributes())) {
            return null;
        }

        if (! Feature::active(self::INTERRUPTOR)) {
            $this->soltar($turno);

            return null;
        }

        $reporteroId = $this->reporteroDe($turno);

        if ($reporteroId === null) {
            $conductorId = $turno->ocupantes()->where('rol', RolOcupante::Conductor)->value('user_id');
            $elegido = $conductorId === null ? (int) $usuario->id : (int) $conductorId;

            $reporteroId = $this->entregar($turno, null, $elegido, 'inicio', $usuario) ? $elegido : $this->reporteroVigente($turno);
        }

        return $enPanico || $reporteroId === (int) $usuario->id;
    }

    /** Al recibir posiciones (un punto o un lote) de `$usuario`. */
    public function alRecibirRastro(Turno $turno, User $usuario): DecisionDeRastro
    {
        $reporteroId = $this->reporteroDe($turno);

        // Sin reportero fijado la regla no rige: nada cambia y nada cuesta.
        if ($reporteroId === null) {
            return new DecisionDeRastro(null);
        }

        $usuarioId = (int) $usuario->id;

        if ($reporteroId === $usuarioId) {
            $this->latir($turno);

            return new DecisionDeRastro(true);
        }

        // De acá en adelante habla el teléfono que NO reporta: el caso raro.
        if (! Feature::active(self::INTERRUPTOR)) {
            $this->soltar($turno);

            return new DecisionDeRastro(null);
        }

        // El turno lo cargó el middleware al entrar: otra petición pudo mover
        // el relevo desde entonces (dos envíos del mismo teléfono a la vez).
        // Se relee sólo acá, en el camino de quien no reporta.
        $reporteroId = $this->reporteroVigente($turno);

        if ($reporteroId === null) {
            return new DecisionDeRastro(null);
        }

        if ($reporteroId === $usuarioId) {
            $this->latir($turno);

            return new DecisionDeRastro(true);
        }

        if ($turno->tienePanicoAbierto()) {
            return new DecisionDeRastro(true);
        }

        $ahora = now();
        $desde = $this->desdeCuando($turno);
        $presentaDesde = $this->anotarCandidato($turno, $usuarioId, $ahora);

        $motivo = match (true) {
            ! $this->late($turno) && $presentaDesde <= $ahora->getTimestamp() - self::CANDIDATO_MIN_S => 'silencio',
            $this->vuelveAlConductor($turno, $usuarioId, $desde, $ahora) => 'conductor',
            default => null,
        };

        // Si otra petición ganó el relevo en este instante, `entregar()` no
        // cambia nada y este teléfono sigue de reserva hasta su próximo envío.
        if ($motivo !== null && $this->entregar($turno, $reporteroId, $usuarioId, $motivo, $usuario)) {
            return new DecisionDeRastro(true);
        }

        return new DecisionDeRastro(false, $desde);
    }

    private function reporteroDe(Turno $turno): ?int
    {
        $valor = $turno->getAttribute('reportero_user_id');

        return $valor === null ? null : (int) $valor;
    }

    private function reporteroVigente(Turno $turno): ?int
    {
        $valor = Turno::query()->whereKey($turno->getKey())->value('reportero_user_id');

        return $valor === null ? null : (int) $valor;
    }

    private function desdeCuando(Turno $turno): Carbon
    {
        $desde = $turno->getAttribute('reportero_desde');

        return $desde instanceof Carbon ? $desde : $turno->iniciado_en;
    }

    /**
     * Cambia el reportero SÓLO si sigue siendo el que esta petición leyó: de dos
     * peticiones que compiten por el mismo relevo, una sola lo recibe. Va por
     * el constructor de consultas, sin eventos del modelo: no es un cambio que
     * la sala dibuje.
     */
    private function entregar(Turno $turno, ?int $anterior, int $nuevo, string $motivo, User $autor): bool
    {
        $ahora = now();

        $cambio = Turno::query()->toBase()
            ->where('id', $turno->getKey())
            ->when(
                $anterior === null,
                fn ($consulta) => $consulta->whereNull('reportero_user_id'),
                fn ($consulta) => $consulta->where('reportero_user_id', $anterior),
            )
            ->update(['reportero_user_id' => $nuevo, 'reportero_desde' => $ahora]);

        if ($cambio === 0) {
            return false;
        }

        $turno->setRawAttributes([...$turno->getAttributes(), 'reportero_user_id' => $nuevo, 'reportero_desde' => $ahora->toDateTimeString()], true);
        $this->latir($turno);

        // Quién y por qué, nunca dónde (Ley 21.719): la bitácora del relevo no
        // lleva coordenadas.
        activity('terreno')
            ->performedOn($turno)
            ->causedBy($autor)
            ->event('relevo-de-reportero')
            ->withProperties(['motivo' => $motivo, 'de_user_id' => $anterior, 'a_user_id' => $nuevo])
            ->log('Relevo del teléfono que reporta la posición');

        return true;
    }

    /** Interruptor apagado: el turno vuelve a «reportan todos». */
    private function soltar(Turno $turno): void
    {
        if ($this->reporteroDe($turno) === null) {
            return;
        }

        Turno::query()->toBase()->where('id', $turno->getKey())->update(['reportero_user_id' => null, 'reportero_desde' => null]);
        $turno->setRawAttributes([...$turno->getAttributes(), 'reportero_user_id' => null, 'reportero_desde' => null], true);
    }

    private function vuelveAlConductor(Turno $turno, int $usuarioId, Carbon $desde, Carbon $ahora): bool
    {
        if (! (bool) config('despacho.reportero.vuelve_al_conductor', true)) {
            return false;
        }

        if ($desde->greaterThan($ahora->copy()->subSeconds((int) config('despacho.reportero.retencion_s', 120)))) {
            return false;
        }

        return $turno->ocupantes()->where('user_id', $usuarioId)->where('rol', RolOcupante::Conductor)->exists();
    }

    private function relevoTras(): int
    {
        return max(20, min(90, (int) config('despacho.reportero.relevo_tras_s', 45)));
    }

    /** El reportero mandó algo: su latido vive `relevo_tras_s` segundos. */
    private function latir(Turno $turno): void
    {
        Cache::put("reportero:latido:{$turno->getKey()}", 1, $this->relevoTras());
    }

    private function late(Turno $turno): bool
    {
        return Cache::has("reportero:latido:{$turno->getKey()}");
    }

    /**
     * Anota que el teléfono de reserva sigue presentando puntos y devuelve
     * desde cuándo lo hace sin pausa (marca Unix). Vence con el mismo plazo que
     * el latido: tras una detención larga, los dos arrancan de cero.
     */
    private function anotarCandidato(Turno $turno, int $usuarioId, Carbon $ahora): int
    {
        $llave = "reportero:candidato:{$turno->getKey()}:{$usuarioId}";
        $desde = (int) (Cache::get($llave) ?? $ahora->getTimestamp());

        Cache::put($llave, $desde, $this->relevoTras());

        return $desde;
    }
}
```

   Lo que la regla garantiza, en orden:
   - Turno sin reportero fijado (`reportero_user_id` null, o la columna no existe): `DecisionDeRastro(null)`. **Ni una consulta ni una lectura de caché**: es el camino de todos mientras el interruptor esté apagado.
   - Manda el reportero: una escritura en caché (su latido, `Cache::put` con vencimiento `relevo_tras_s`) y nada más. **Cero consultas nuevas** (el test lo cobra).
   - Manda el otro: recién ahí se lee el interruptor (apagado → suelta el turno y no descarta nada), se relee el reportero, se mira el pánico (`Turno::tienePanicoAbierto()`: con pánico abierto reportan todos) y se decide el relevo.
   - Relevo por `silencio`: el latido venció **y** este teléfono lleva al menos `CANDIDATO_MIN_S` presentando puntos sin pausa (su llave de candidato vence con el mismo plazo que el latido: tras una detención larga los dos parten de cero y el primero en llegar no se queda con el relevo).
   - Relevo por `conductor`: `vuelve_al_conductor`, el relevo vigente cumplió `retencion_s` y quien manda es el conductor del turno.
   - Si no hay relevo: `DecisionDeRastro(false, <reportero_desde>)`. De lo suyo sólo entra lo capturado ANTES de ese instante.
   - Las llaves de caché llevan ids de turno y de usuario, nunca coordenadas.
3. `PatrulleroController::ubicacion()` y `ubicacionLote()`. La decisión se pide DESPUÉS de validar y de resolver el turno. El punto suelto omitido responde 200 con `registrado_en` como siempre. En el lote, `aceptados` pasa a ser lo que de verdad se guardó, `rechazados` sigue siendo sólo lo inválido, y —sólo cuando la regla rige— se suman `omitidos` y `reporta`. Con la regla sin regir las dos respuestas son idénticas a las de hoy (hay tests existentes con `assertExactJson`). Cambio exacto:

```diff
@@ -672,6 +680,11 @@
             : null;
 
         $vehiculo = $turno->vehiculoActual();
+        $decision = $this->reportero->alRecibirRastro($turno, $this->autor($request));
+
+        if (! $decision->guarda($capturadoEn ?? now())) {
+            return response()->json(['registrado_en' => ($capturadoEn ?? now())->toIso8601String(), ...$decision->paraLaRespuesta()]);
+        }
 
         /*
          * El punto suelto ALSO puede chocar: dos teléfonos del mismo móvil
@@ -689,7 +702,7 @@
             );
         }, self::INTENTOS_DE_CONCURRENCIA);
 
-        return response()->json(['registrado_en' => ($capturadoEn ?? now())->toIso8601String()]);
+        return response()->json(['registrado_en' => ($capturadoEn ?? now())->toIso8601String(), ...$decision->paraLaRespuesta()]);
     }
 
     /**
@@ -773,11 +786,22 @@
         // ENTERA, así que el lote se guarda una vez y el aviso a la sala sale
         // una vez (el intento revertido se cae con él: el aviso sale después
         // del commit).
-        DB::transaction(function () use ($validos, $turno, $vehiculo): void {
-            $vehiculo?->registrarRastro($validos, $turno);
+        $decision = $this->reportero->alRecibirRastro($turno, $this->autor($request));
+        $ahora = now();
+        $porGuardar = array_values(array_filter(
+            $validos,
+            fn (array $punto): bool => $decision->guarda($punto['capturado_en'] ?? $ahora),
+        ));
+
+        DB::transaction(function () use ($porGuardar, $turno, $vehiculo): void {
+            $vehiculo?->registrarRastro($porGuardar, $turno);
         }, self::INTENTOS_DE_CONCURRENCIA);
 
-        return response()->json(['aceptados' => count($validos), 'rechazados' => $rechazados]);
+        return response()->json([
+            'aceptados' => count($porGuardar),
+            'rechazados' => $rechazados,
+            ...($decision->reporta === null ? [] : ['omitidos' => count($validos) - count($porGuardar), 'reporta' => $decision->reporta]),
+        ]);
     }
 
     /**
```

4. No tocar `Vehiculo.php` (lo modifica el plan `posiciones-en-vivo`): lo atrasado de la reserva pasa por `registrarRastro()` tal cual, que ya no mueve `ultima_*` hacia atrás.
5. `.env.example`: las tres variables de `despacho.reportero` junto a `DESPACHO_RASTRO_DIAS`, comentadas, con sus valores por defecto. Ningún secreto.
6. `docs/DESPLIEGUE.md`: sección «Un solo teléfono por turno reporta la posición» dentro de «La app de terreno (APK)»: qué hace; orden para encender (1. aplicar `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`; 2. comprobar que la caché de producción es Redis —`CACHE_STORE`— porque el latido se escribe en cada envío del reportero; 3. `php artisan feature un-reportero-por-turno encendida`); que con teléfonos sin el APK nuevo el servidor igual omite lo de la reserva (ahorra escrituras y difusiones, no peticiones); vuelta atrás (`… apagada`: deja de omitir en la petición siguiente y cada turno se suelta solo); cómo ver los relevos (registro de actividad, canal `terreno`, evento `relevo-de-reportero`); los tres parámetros.
7. `CHANGELOG.md` → «Agregado»: la regla, que nace apagada, **Al desplegar:** hay una migración aditiva (`docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`) que puede aplicarse después del código pero ANTES de encender; variables opcionales `DESPACHO_REPORTERO_*`; candados (`tests/Feature/UnReporteroPorTurnoTest.php`, `tests/Feature/RelevoDelReporteroTest.php`, `tests/Feature/UnReporteroPorTurnoConcurrenteTest.php`).

Tests de aceptación — `tests/Feature/RelevoDelReporteroTest.php` (archivo completo; los doce casos pasan en el prototipo):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Events\VehiculoActualizoPosicion;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Despacho\RegistroDePanico;
use App\Services\Terreno\ReporteroDelTurno;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * UN SOLO TELÉFONO POR TURNO REPORTA LA POSICIÓN: EL RASTRO Y EL RELEVO.
 *
 * Quién reporta se fija al cargar el turno (`UnReporteroPorTurnoTest`). Acá, lo
 * que el servidor hace con las posiciones de cada teléfono:
 *
 * - lo del reportero se guarda como siempre; el otro queda de reserva y lo suyo
 *   reciente no se guarda (200, `omitidos`, `reporta: false`: una app anterior
 *   no ve ningún error);
 * - si el reportero calla `relevo_tras_s` y la reserva lleva al menos 20 s
 *   presentando puntos, el relevo pasa a la reserva;
 * - el conductor lo recupera al volver, pero no antes de `retencion_s`;
 * - lo capturado ANTES de que el reportero vigente tomara el relevo se guarda
 *   siempre, lo mande quien lo mande: no se pierde evidencia;
 * - con un pánico abierto del turno reportan todos;
 * - apagado (por defecto) nada cambia, y a quien reporta no le cuesta ni una
 *   consulta más.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->conductor = User::factory()->create();
    $this->conductor->assignRole(Roles::PATRULLERO);

    $this->acompanante = User::factory()->create();
    $this->acompanante->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['codigo' => 'M-07', 'ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([
        [$this->conductor, RolOcupante::Conductor],
        [$this->acompanante, RolOcupante::Acompanante],
    ], $this->vehiculo, $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);
});

/**
 * Un punto como lo manda la app en el cuerpo del lote, capturado hace `$segundosAtras`.
 *
 * @return array{latitud: float, longitud: float, capturado_en: string}
 */
function puntoDelRelevo(int $segundosAtras, float $latitud = -34.0672): array
{
    return ['latitud' => $latitud, 'longitud' => -70.7271, 'capturado_en' => now()->subSeconds($segundosAtras)->toIso8601String()];
}

/**
 * El teléfono de `$quien` manda un lote y devuelve la respuesta.
 *
 * @param  list<array{latitud: float, longitud: float, capturado_en: string}>  $puntos
 * @return array<string, mixed>
 */
function loteDelTelefono(object $caso, User $quien, array $puntos): array
{
    Sanctum::actingAs($quien, ['terreno']);

    return (array) $caso->postJson('/api/patrullero/ubicacion/lote', ['puntos' => $puntos])->assertOk()->json();
}

/** El teléfono de `$quien` abre el turno en la app: es lo que fija el reportero. */
function abrirTurnoEnElTelefono(object $caso, User $quien): array
{
    Sanctum::actingAs($quien, ['terreno']);

    return (array) $caso->getJson('/api/patrullero/turno')->assertOk()->json();
}

/** Enciende la regla y deja a los dos teléfonos con el turno abierto en la app. */
function conUnReporteroPorTurno(object $caso): void
{
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);

    abrirTurnoEnElTelefono($caso, $caso->acompanante);
    abrirTurnoEnElTelefono($caso, $caso->conductor);

    // Lo capturado antes de fijar el reportero se guarda siempre: los casos
    // hablan de lo que pasa después.
    $caso->travel(10)->seconds();
}

/** Deja el relevo en el acompañante: el conductor calla y la reserva insiste. */
function relevoAlAcompanante(object $caso): void
{
    loteDelTelefono($caso, $caso->conductor, [puntoDelRelevo(1, -34.0660)]);

    $caso->travel(50)->seconds();
    loteDelTelefono($caso, $caso->acompanante, [puntoDelRelevo(1, -34.0661)]);

    $caso->travel(25)->seconds();
    loteDelTelefono($caso, $caso->acompanante, [puntoDelRelevo(20, -34.0662), puntoDelRelevo(1, -34.0663)]);
}

it('apagado (por defecto) reportan los dos teléfonos y las respuestas no cambian', function () {
    expect(Feature::active(ReporteroDelTurno::INTERRUPTOR))->toBeFalse();

    expect(abrirTurnoEnElTelefono($this, $this->conductor))->not->toHaveKey('reportero');

    Sanctum::actingAs($this->conductor, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelRelevo(2, -34.0660)]])
        ->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);

    Sanctum::actingAs($this->acompanante, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelRelevo(1, -34.0661)]])
        ->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0662, 'longitud' => -70.7271])
        ->assertOk()->assertJsonMissingPath('reporta');

    expect(PosicionVehiculo::query()->where('turno_id', $this->turno->id)->count())->toBe(3)
        ->and($this->turno->fresh()->reportero_user_id)->toBeNull()
        ->and(Activity::query()->where('event', 'relevo-de-reportero')->count())->toBe(0);
});

it('lo del reportero se guarda y lo reciente de la reserva no: sin error, sin escritura y sin aviso a la sala', function () {
    conUnReporteroPorTurno($this);

    expect(loteDelTelefono($this, $this->conductor, [puntoDelRelevo(3, -34.0660), puntoDelRelevo(1, -34.0661)]))
        ->toBe(['aceptados' => 2, 'rechazados' => 0, 'omitidos' => 0, 'reporta' => true]);

    Event::fake([VehiculoActualizoPosicion::class]);

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(3, -34.0670), puntoDelRelevo(1, -34.0671)]))
        ->toBe(['aceptados' => 0, 'rechazados' => 0, 'omitidos' => 2, 'reporta' => false]);

    // El punto suelto de una app anterior: 200 y nada guardado.
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])
        ->assertOk()->assertJsonPath('reporta', false);

    Event::assertNotDispatched(VehiculoActualizoPosicion::class);

    expect(PosicionVehiculo::query()->where('turno_id', $this->turno->id)->count())->toBe(2)
        ->and($this->vehiculo->refresh()->ultima_lat)->toBe(-34.0661);
});

it('un punto inválido de la reserva se sigue contando como rechazado, no como omitido', function () {
    conUnReporteroPorTurno($this);

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1), ['latitud' => 10.0, 'longitud' => -70.7271]]))
        ->toBe(['aceptados' => 0, 'rechazados' => 1, 'omitidos' => 1, 'reporta' => false]);
});

it('a quien reporta la regla no le cuesta ninguna consulta más', function () {
    $sentencias = function (float $latitud): int {
        $cuenta = 0;
        $contar = true;
        DB::listen(function () use (&$cuenta, &$contar): void {
            if ($contar) {
                $cuenta++;
            }
        });

        loteDelTelefono($this, $this->conductor, [puntoDelRelevo(0, $latitud)]);
        $contar = false;

        return $cuenta;
    };

    $sentencias(-34.0660);
    $this->travel(5)->seconds();
    $apagado = $sentencias(-34.0661);

    conUnReporteroPorTurno($this);

    $this->travel(5)->seconds();
    $encendido = $sentencias(-34.0662);

    expect($encendido)->toBe($apagado);
});

it('si el reportero calla y la reserva insiste, el relevo pasa a la reserva y su lote entra completo', function () {
    conUnReporteroPorTurno($this);
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0660)]);

    // 50 s de silencio del conductor (el plazo es 45). La primera vez que la
    // reserva se presenta todavía no recibe el relevo: tiene que insistir.
    $this->travel(50)->seconds();

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0661)]))
        ->toBe(['aceptados' => 0, 'rechazados' => 0, 'omitidos' => 1, 'reporta' => false]);

    $this->travel(25)->seconds();

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(60, -34.0662), puntoDelRelevo(20, -34.0663), puntoDelRelevo(1, -34.0664)]))
        ->toBe(['aceptados' => 3, 'rechazados' => 0, 'omitidos' => 0, 'reporta' => true]);

    expect($this->turno->fresh()->reportero_user_id)->toBe($this->acompanante->id)
        ->and($this->vehiculo->refresh()->ultima_lat)->toBe(-34.0664)
        ->and(abrirTurnoEnElTelefono($this, $this->acompanante)['reportero'])->toBe(['te_toca' => true])
        ->and(abrirTurnoEnElTelefono($this, $this->conductor)['reportero'])->toBe(['te_toca' => false]);

    $relevo = Activity::query()->where('event', 'relevo-de-reportero')->latest('id')->firstOrFail();

    expect($relevo->properties->all())->toBe(['motivo' => 'silencio', 'de_user_id' => $this->conductor->id, 'a_user_id' => $this->acompanante->id])
        ->and($relevo->causer_id)->toBe($this->acompanante->id)
        ->and(json_encode($relevo->properties))->not->toContain('34.06');
});

it('tras una detención larga, que la reserva llegue primero no le quita el relevo al conductor', function () {
    conUnReporteroPorTurno($this);
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0660)]);
    loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0661)]);

    // El móvil estuvo detenido cinco minutos: ninguno de los dos mandó nada.
    $this->travel(5)->minutes();

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0662)])['reporta'])->toBeFalse()
        ->and(loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0663)])['reporta'])->toBeTrue();

    $this->travel(12)->seconds();
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0664)]);
    $this->travel(12)->seconds();

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0665)])['reporta'])->toBeFalse()
        ->and($this->turno->fresh()->reportero_user_id)->toBe($this->conductor->id)
        ->and(Activity::query()->where('event', 'relevo-de-reportero')->count())->toBe(1);
});

it('el conductor que vuelve con cola atrasada no pierde su tramo, pero no recupera el relevo antes de la retención', function () {
    conUnReporteroPorTurno($this);
    relevoAlAcompanante($this);

    $this->travel(30)->seconds();

    // Vuelve con dos puntos de cuando el relevo todavía no había pasado (hace
    // 100 s y 80 s; el relevo fue hace 30 s) y uno de ahora.
    expect(loteDelTelefono($this, $this->conductor, [puntoDelRelevo(100, -34.0650), puntoDelRelevo(80, -34.0651), puntoDelRelevo(1, -34.0652)]))
        ->toBe(['aceptados' => 2, 'rechazados' => 0, 'omitidos' => 1, 'reporta' => false]);

    expect($this->turno->fresh()->reportero_user_id)->toBe($this->acompanante->id)
        ->and(PosicionVehiculo::query()->where('turno_id', $this->turno->id)->whereIn('latitud', [-34.0650, -34.0651])->count())->toBe(2)
        ->and(PosicionVehiculo::query()->where('turno_id', $this->turno->id)->where('latitud', -34.0652)->count())->toBe(0)
        // Lo atrasado no mueve «dónde está ahora».
        ->and($this->vehiculo->refresh()->ultima_lat)->toBe(-34.0663);
});

it('pasada la retención, el conductor recupera el relevo; y con vuelve_al_conductor apagado, no', function (bool $vuelve) {
    config(['despacho.reportero.vuelve_al_conductor' => $vuelve]);

    conUnReporteroPorTurno($this);
    relevoAlAcompanante($this);

    // El acompañante sigue reportando: el conductor no vuelve por silencio.
    foreach (range(1, 5) as $vez) {
        $this->travel(25)->seconds();
        loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0670 - $vez / 10000)]);
    }

    $respuesta = loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0690)]);

    expect($respuesta['reporta'])->toBe($vuelve)
        ->and($respuesta['aceptados'])->toBe($vuelve ? 1 : 0)
        ->and($this->turno->fresh()->reportero_user_id)->toBe($vuelve ? $this->conductor->id : $this->acompanante->id)
        ->and(Activity::query()->where('event', 'relevo-de-reportero')->where('properties->motivo', 'conductor')->count())->toBe($vuelve ? 1 : 0);
})->with([true, false]);

it('con un pánico abierto del turno reportan todos', function () {
    conUnReporteroPorTurno($this);
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0660)]);

    app(RegistroDePanico::class)->registrar($this->turno, $this->acompanante, null, null, 'Pánico de prueba', []);

    expect(loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0661)]))
        ->toBe(['aceptados' => 1, 'rechazados' => 0, 'omitidos' => 0, 'reporta' => true])
        ->and(abrirTurnoEnElTelefono($this, $this->acompanante)['reportero'])->toBe(['te_toca' => true])
        ->and(abrirTurnoEnElTelefono($this, $this->conductor)['reportero'])->toBe(['te_toca' => true])
        // El pánico no cambia de quién es el relevo.
        ->and($this->turno->fresh()->reportero_user_id)->toBe($this->conductor->id);
});

it('apagar el interruptor deja de descartar en la petición siguiente y suelta el turno', function () {
    conUnReporteroPorTurno($this);
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0660)]);

    Feature::deactivate(ReporteroDelTurno::INTERRUPTOR);

    Sanctum::actingAs($this->acompanante, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelRelevo(1, -34.0661)]])
        ->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);

    expect($this->turno->fresh()->reportero_user_id)->toBeNull()
        ->and(abrirTurnoEnElTelefono($this, $this->conductor))->not->toHaveKey('reportero');
});

it('de dos peticiones que compiten por el mismo relevo, una sola lo anota', function () {
    conUnReporteroPorTurno($this);
    loteDelTelefono($this, $this->conductor, [puntoDelRelevo(1, -34.0660)]);
    $this->travel(50)->seconds();
    loteDelTelefono($this, $this->acompanante, [puntoDelRelevo(1, -34.0661)]);
    $this->travel(25)->seconds();

    // Dos peticiones del acompañante leyeron el turno ANTES de que ninguna
    // cambiara el reportero.
    $primera = Turno::query()->findOrFail($this->turno->id);
    $segunda = Turno::query()->findOrFail($this->turno->id);
    $servicio = app(ReporteroDelTurno::class);

    expect($servicio->alRecibirRastro($primera, $this->acompanante)->reporta)->toBeTrue()
        ->and($servicio->alRecibirRastro($segunda, $this->acompanante)->reporta)->toBeTrue()
        ->and(Activity::query()->where('event', 'relevo-de-reportero')->where('properties->motivo', 'silencio')->count())->toBe(1);
});

it('con un solo ocupante nunca se omite nada', function () {
    Feature::activate(ReporteroDelTurno::INTERRUPTOR);

    $solo = User::factory()->create();
    $solo->assignRole(Roles::PATRULLERO);
    $turno = Turno::abrir([[$solo, RolOcupante::Acompanante]], Vehiculo::factory()->create(['codigo' => 'M-08']), $this->operador);
    $turno->update(['iniciado_en' => now()->subHours(4)]);

    abrirTurnoEnElTelefono($this, $solo);
    $this->travel(10)->seconds();

    expect(loteDelTelefono($this, $solo, [puntoDelRelevo(1)]))->toBe(['aceptados' => 1, 'rechazados' => 0, 'omitidos' => 0, 'reporta' => true]);

    // Aunque calle diez minutos: no hay a quién pasarle el relevo.
    $this->travel(10)->minutes();

    expect(loteDelTelefono($this, $solo, [puntoDelRelevo(1, -34.0680)]))->toBe(['aceptados' => 1, 'rechazados' => 0, 'omitidos' => 0, 'reporta' => true])
        ->and($turno->fresh()->reportero_user_id)->toBe($solo->id);
});
```

Notas para quien construye (comprobadas en el prototipo):
- `conUnReporteroPorTurno()` avanza 10 s después de fijar el reportero a propósito: lo capturado antes de ese instante se guarda siempre, y los casos hablan de lo que pasa después.
- La caché de pruebas es `array` (`phpunit.xml`) y respeta `$this->travel()`: los vencimientos del latido y del candidato se prueban viajando en el tiempo.
- Medido: la petición de la reserva son 6 sentencias, todas lecturas (`turnos`, `turno_vehiculos`, `vehiculos` del middleware; `features`; `turnos`; `incidentes`), sin escrituras ni difusión; la de quien reporta, las mismas 14 de hoy.

Verificación:
```
bash "$S/verificar.sh" un-reportero-por-turno 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RelevoDelReporteroTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RelevoDelReporteroTest.php tests/Feature/UnReporteroPorTurnoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroSinDuplicadosTest.php tests/Feature/BateriaEnLaUbicacionTest.php tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/ApiPatrulleroTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DifusionDePosicionTest.php tests/Feature/ConsultasPorPosicionTest.php tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php tests/Feature/PanicoNaceSinAsignarTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/RastroPorLotesConcurrenteTest.php tests/Feature/UnReporteroPorTurnoConcurrenteTest.php'
bash "$S/verificar.sh" un-reportero-por-turno 2 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" un-reportero-por-turno 2 './vendor/bin/pint --test'
```

(`DifusionDePosicionTest` y `ConsultasPorPosicionTest` los crea el plan `posiciones-en-vivo`; si al construir todavía no existen, este plan no puede empezar: ver «Fuera de alcance».)

Commit: `feat(terreno): con un reportero por turno, lo reciente del otro teléfono se omite y el relevo pasa cuando el reportero calla`

## Tarea 3

**App: el teléfono recuerda lo que el servidor dijo sobre quién reporta.**

Archivos: `resources/app-terreno/reportero.js` (nuevo), `resources/app-terreno/reportero.d.ts` (nuevo), `resources/app-terreno/api.js`, `resources/app-terreno/tipos.ts`, `resources/app-terreno/reportero.test.ts` (nuevo).

Reglas:
1. `reportero.js` (archivo completo). Sin dependencias a propósito: lo importan `api.js` y `terreno-nativo.js`, que ya se importan entre sí, y `turno.ts`; ningún test existente lo simula.

```js
/*
 * A CUÁL DE LOS TELÉFONOS DEL TURNO LE TOCA REPORTAR LA POSICIÓN.
 *
 * Un turno puede llevar dos personas con la app abierta, y los dos teléfonos
 * mandaban el recorrido del mismo móvil. Con la regla encendida en el servidor
 * reporta uno solo, y LO DECIDE EL SERVIDOR: lo dice al cargar el turno
 * (`reportero.te_toca`) y en cada respuesta del rastro (`reporta`). Este módulo
 * sólo recuerda lo último que dijo. Nunca se decide acá.
 *
 * Sin la clave -un servidor anterior, o la regla apagada- vale «te toca»: la
 * app reporta como siempre.
 *
 * Sin dependencias a propósito: lo leen `api.js` y `terreno-nativo.js`, que ya
 * se importan entre sí.
 */

let teToca = true;
let panicoPropio = false;

/** Si este teléfono debe ENVIAR su posición ahora. */
export function meTocaReportar() {
    return teToca || panicoPropio;
}

/** Lo que dijo el servidor. Sólo un `false` explícito deja al teléfono de reserva. */
export function fijarReportero(valor) {
    teToca = valor !== false;
}

/**
 * Quien aprieta el pánico reporta SIEMPRE, sea o no el reportero, desde el
 * toque: sin esperar a que el servidor lo confirme (puede no haber señal).
 */
export function marcarPanicoPropio(activo) {
    panicoPropio = activo === true;
}

/** Al salir: el siguiente patrullero parte como cualquier teléfono, reportando. */
export function olvidarReportero() {
    teToca = true;
    panicoPropio = false;
}
```

2. `reportero.d.ts` (mismo esquema que `gps-estado.d.ts`):

```ts
/** Tipos de `reportero.js`: a cuál de los teléfonos del turno le toca reportar. */
export declare function meTocaReportar(): boolean;

export declare function fijarReportero(valor: boolean | null | undefined): void;

export declare function marcarPanicoPropio(activo: boolean): void;

export declare function olvidarReportero(): void;
```

3. `api.js`, en `pedir()`: toda respuesta correcta de una ruta del rastro (`cupoDe(ruta) === 'rastro'`) anota `cuerpo?.reporta`. Ninguna otra ruta lo toca. Una respuesta del rastro SIN la clave devuelve el teléfono a reportar: es lo que hace que apagar el interruptor en el servidor surta efecto en la app.

```diff
@@ -1,5 +1,6 @@
 import { Preferences } from '@capacitor/preferences';
 import { esFalloDeRed, sePuedeReintentar } from './reintentos.js';
+import { fijarReportero } from './reportero.js';
 
 /**
  * El puente con el servidor de la Muni.
@@ -471,6 +472,12 @@
         avisarAccionEntregada();
     }
 
+    // Cada respuesta del rastro dice si a este teléfono le toca reportar
+    // (`reporta`). Sin la clave -servidor anterior o regla apagada- le toca.
+    if (cupoDe(ruta) === 'rastro') {
+        fijarReportero(cuerpo?.reporta);
+    }
+
     return cuerpo;
 }
 
```

4. `tipos.ts`: la clave de primer nivel de `RespuestaDeTurno` y su interfaz. NO se agrega nada a `Patrulla` (`ContratoDeTiposDeTerrenoTest` la compara clave por clave con el servidor).

```diff
@@ -175,6 +175,17 @@
      * servidor anterior no lo manda. Nunca trae acciones: lo cierra la central.
      */
     panico_propio?: PanicoPropio | null;
+    /**
+     * Cuál de los teléfonos del turno reporta la posición (interruptor
+     * `un-reportero-por-turno`). Sólo con turno y con la regla encendida: sin
+     * la clave, este teléfono reporta como siempre.
+     */
+    reportero?: ReporteroDelTurno;
+}
+
+/** `RespuestaDeTurno.reportero`: si a ESTE teléfono le toca reportar. Lo decide el servidor. */
+export interface ReporteroDelTurno {
+    te_toca: boolean;
 }
 
 /** El pánico de la propia patrulla (`PatrulleroController::panicoPropio()`). */
```

5. Nada de coordenadas en `console.*`.

Tests de aceptación — `resources/app-terreno/reportero.test.ts` (archivo completo; pasa en el prototipo):

```ts
/**
 * @vitest-environment node
 *
 * A CUÁL DE LOS TELÉFONOS DEL TURNO LE TOCA REPORTAR: LO DICE EL SERVIDOR.
 *
 * Con la regla `un-reportero-por-turno` encendida, cada respuesta del rastro
 * (`ubicacion`, `ubicacion/lote`) trae `reporta`. `pedir()` lo anota en
 * `reportero.js`, que es lo que mira el GPS. La app nunca se autoproclama: sólo
 * recuerda lo último que dijo el servidor, y sin la clave -servidor anterior o
 * regla apagada- reporta como siempre.
 */
import { beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken, pedir } = await import('./api.js');
const { fijarReportero, marcarPanicoPropio, meTocaReportar, olvidarReportero } = await import('./reportero.js');

/** La central contesta a cada ruta con el cuerpo que diga `responder`. */
function servidorFalso(responder: (ruta: string) => Record<string, unknown>): void {
    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => responder(ruta) };
    };
}

beforeEach(async () => {
    olvidarReportero();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

describe('lo que recuerda reportero.js', () => {
    it('parte reportando, y sólo un false explícito deja al teléfono de reserva', () => {
        expect(meTocaReportar()).toBe(true);

        fijarReportero(undefined);
        expect(meTocaReportar()).toBe(true);

        fijarReportero(null);
        expect(meTocaReportar()).toBe(true);

        fijarReportero(false);
        expect(meTocaReportar()).toBe(false);

        fijarReportero(true);
        expect(meTocaReportar()).toBe(true);
    });

    it('el pánico propio reporta aunque el servidor lo tenga de reserva, y olvidar lo deja como un teléfono nuevo', () => {
        fijarReportero(false);

        marcarPanicoPropio(true);
        expect(meTocaReportar()).toBe(true);

        marcarPanicoPropio(false);
        expect(meTocaReportar()).toBe(false);

        marcarPanicoPropio(true);
        olvidarReportero();
        fijarReportero(false);
        expect(meTocaReportar()).toBe(false);

        olvidarReportero();
        expect(meTocaReportar()).toBe(true);
    });
});

describe('pedir() anota lo que dice el servidor en las respuestas del rastro', () => {
    it('reporta en false deja de reserva, tanto en el punto suelto como en el lote', async () => {
        servidorFalso(() => ({ registrado_en: 'x', reporta: false }));
        await pedir('ubicacion', { method: 'POST', body: '{}' });
        expect(meTocaReportar()).toBe(false);

        olvidarReportero();

        servidorFalso(() => ({ aceptados: 0, rechazados: 0, omitidos: 3, reporta: false }));
        await pedir('ubicacion/lote', { method: 'POST', body: '{}' });
        expect(meTocaReportar()).toBe(false);
    });

    it('reporta en true devuelve el relevo', async () => {
        fijarReportero(false);
        servidorFalso(() => ({ aceptados: 3, rechazados: 0, omitidos: 0, reporta: true }));

        await pedir('ubicacion/lote', { method: 'POST', body: '{}' });

        expect(meTocaReportar()).toBe(true);
    });

    it('una respuesta del rastro SIN la clave (servidor anterior o regla apagada) lo devuelve a reportar', async () => {
        fijarReportero(false);
        servidorFalso(() => ({ aceptados: 1, rechazados: 0 }));

        await pedir('ubicacion/lote', { method: 'POST', body: '{}' });

        expect(meTocaReportar()).toBe(true);
    });

    it('lo que conteste cualquier otra ruta no cambia quién reporta', async () => {
        servidorFalso(() => ({ reporta: false }));

        await pedir('turno');
        await pedir('panico', { method: 'POST', body: '{}' });

        expect(meTocaReportar()).toBe(true);

        fijarReportero(false);
        servidorFalso(() => ({ reporta: true }));
        await pedir('disponibilidad', { method: 'POST', body: '{}' });

        expect(meTocaReportar()).toBe(false);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" un-reportero-por-turno 3 --rojo 'npx vitest run resources/app-terreno/reportero.test.ts'
bash "$S/verificar.sh" un-reportero-por-turno 3 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" un-reportero-por-turno 3 'npx tsc --noEmit'
bash "$S/verificar.sh" un-reportero-por-turno 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ContratoDeTiposDeTerrenoTest.php'
```

Commit: `feat(app-terreno): el teléfono recuerda si el servidor le dijo que le toca reportar la posición`

## Tarea 4

**App: el teléfono de reserva sigue capturando, no manda cada punto y se presenta cada 30 s para tomar el relevo.**

Archivos: `resources/app-terreno/terreno-nativo.js`, `resources/app-terreno/terreno-nativo.d.ts`, `resources/app-terreno/terreno-nativo-reserva.test.ts` (nuevo).

Reglas (prototipadas sobre `terreno-nativo.js` tal como lo deja el plan `posiciones-por-lote`: existen `ultimoEnvioDelRastro`, `ESPERA_ENTRE_LOTES_MS` y `enviarRastroYa()`; si al construir no existen, este plan no puede empezar):
1. El GPS **no se apaga** en el teléfono de reserva. Razones (van en el comentario del código): el pánico necesita una posición fresca; con la pantalla apagada el oyente del GPS es el único reloj que queda para enterarse del relevo; y lo capturado mientras el reportero calla es lo que cubre ese tramo.
2. En `reportarUbicacion()`, después de leer la batería y de la comprobación de generación de sesión: si `! meTocaReportar()`, el punto va a `latirDeReserva()` y la función termina: **no se manda suelto ni se encola**. Si le toca y quedó reserva guardada (el relevo llegó por `GET turno` y no por una presentación), la reserva pasa a la cola con `guardarPunto()` ANTES del punto nuevo.
3. La reserva vive **sólo en memoria**: los últimos `VENTANA_DE_RESERVA_MS` (120 s), `TOPE_DE_LA_RESERVA` (100) puntos como mucho. Se presenta por `ubicacion/lote` a lo más cada `LATIDO_DE_RESERVA_MS` (30 s), disparada por el punto que llega —nunca por un temporizador—, una sola a la vez, y respetando la espera que haya pedido el servidor (`esperaDelServidorMs('rastro')`). Cada presentación lleva la reserva completa, no sólo lo nuevo. `pedir()` anota la respuesta (Tarea 3): si tras ella `meTocaReportar()` es verdadero y la sesión es la misma, lo presentado se quita de la reserva (el servidor lo guardó). Si falla (sin señal, 429, lo que sea) la reserva se conserva y se vuelve a presentar en el latido siguiente. Nunca lanza.
4. `detenerGpsDeFondo()`: vacía la reserva, pone `ultimoLatido` en 0 y llama a `olvidarReportero()`. Lo capturado por quien sale no viaja con la sesión siguiente (Ley 21.719), y el siguiente parte reportando.
5. `terreno-nativo.d.ts`: declarar las dos constantes exportadas.
6. Nada de coordenadas en `console.*`. No se toca la cola sin señal (`api.js`), su tope, el orden «acciones primero» ni el pánico a la cabeza. No se toca `distanceFilter`.

```diff
@@ -5,6 +5,7 @@
 import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
 import { App } from '@capacitor/app';
 import { alAccionEntregada, encolar, esperaDelServidorMs, generacionDeSesion, pedir, rastroAtascado, sePuedeReintentar, vaciarCola } from './api.js';
+import { meTocaReportar, olvidarReportero } from './reportero.js';
 
 /**
  * Lo que la app hace y la PWA no puede: seguir reportando con la pantalla
@@ -186,6 +187,12 @@
     // El turno siguiente arranca con la ventana abierta: su primer punto sale directo.
     ultimoEnvioDelRastro = 0;
 
+    // La reserva es de quien sale: sus coordenadas no se mandan con la sesión
+    // siguiente (Ley 21.719), y el siguiente parte reportando.
+    reserva = [];
+    ultimoLatido = 0;
+    olvidarReportero();
+
     if (vigilancia === null) {
         return;
     }
@@ -290,6 +297,25 @@
         punto.bateria = bateria;
     }
 
+    // DE RESERVA: el servidor dijo que reporta el otro teléfono del turno. El
+    // punto no se manda ni se encola: queda en memoria y cada tanto se presenta.
+    if (! meTocaReportar()) {
+        await latirDeReserva(punto, generacion);
+
+        return;
+    }
+
+    // Recién recibido el relevo sin haberlo visto en un latido (lo dijo el
+    // turno): lo guardado en reserva sale por la cola, antes que este punto.
+    if (reserva.length > 0) {
+        const guardados = reserva;
+        reserva = [];
+
+        for (const guardado of guardados) {
+            await guardarPunto(JSON.stringify(guardado.punto), generacion);
+        }
+    }
+
     const cuerpo = JSON.stringify(punto);
 
     // UN SOLO PUNTO DIRECTO A LA VEZ, y ninguno si ya hay rastro esperando o si
@@ -323,6 +349,69 @@
 /** Si hay un punto del GPS viajando directo ahora mismo. */
 let envioDirectoEnVuelo = false;
 
+/*
+ * EL TELÉFONO DE RESERVA.
+ *
+ * No apaga el GPS: sigue capturando, por tres razones. El pánico necesita una
+ * posición fresca de quien lo aprieta. Con la pantalla apagada el WebView frena
+ * los temporizadores y el oyente del GPS es el único reloj que queda para
+ * enterarse de que hay que tomar el relevo. Y lo capturado mientras el
+ * reportero calla es lo que cubre ese tramo cuando el relevo llega.
+ *
+ * Lo capturado vive SÓLO en memoria (los últimos dos minutos, cien puntos como
+ * mucho) y cada `LATIDO_DE_RESERVA_MS` -movido por el GPS- se presenta al
+ * servidor por `ubicacion/lote`. El servidor contesta `reporta`: si es `false`
+ * no guardó nada y la reserva sigue; si es `true` (o no lo dice) lo guardó todo
+ * y este teléfono pasa a reportar.
+ */
+
+/** Cada cuánto se presenta el teléfono de reserva, como mucho. */
+export const LATIDO_DE_RESERVA_MS = 30_000;
+
+/** Cuánto recorrido reciente conserva la reserva en memoria. */
+export const VENTANA_DE_RESERVA_MS = 120_000;
+
+/** Lo que cabe en un lote (`PUNTOS_POR_LOTE` de `api.js`). */
+const TOPE_DE_LA_RESERVA = 100;
+
+/** @type {{ punto: import('./tipos.js').PosicionReportada, en: number }[]} */
+let reserva = [];
+let ultimoLatido = 0;
+let latidoEnVuelo = false;
+
+/** Guarda el punto en la reserva y, si toca, la presenta al servidor. Nunca lanza. */
+async function latirDeReserva(punto, generacion) {
+    const ahora = Date.now();
+
+    reserva.push({ punto, en: ahora });
+    reserva = reserva.filter((guardado) => ahora - guardado.en <= VENTANA_DE_RESERVA_MS).slice(-TOPE_DE_LA_RESERVA);
+
+    if (latidoEnVuelo || ahora - ultimoLatido < LATIDO_DE_RESERVA_MS || esperaDelServidorMs('rastro') > 0) {
+        return;
+    }
+
+    latidoEnVuelo = true;
+    ultimoLatido = ahora;
+
+    const presentados = reserva.slice();
+
+    try {
+        // `pedir()` anota lo que el servidor diga sobre quién reporta.
+        await pedir('ubicacion/lote', { method: 'POST', body: JSON.stringify({ puntos: presentados.map((guardado) => guardado.punto) }) });
+
+        // Le tocó: el servidor guardó lo presentado. Si `salir()` cayó en
+        // medio, la reserva ya se vació y no hay nada que tocar.
+        if (generacion === generacionDeSesion() && meTocaReportar()) {
+            reserva = reserva.filter((guardado) => ! presentados.includes(guardado));
+        }
+    } catch {
+        // Sin señal o con la central pidiendo esperar: la reserva sigue en
+        // memoria y se vuelve a presentar en el próximo latido.
+    } finally {
+        latidoEnVuelo = false;
+    }
+}
+
 /** Cada cuánto sale el rastro acumulado, como mucho. */
 export const ESPERA_ENTRE_LOTES_MS = 12_000;
 
```

```diff
@@ -60,6 +60,12 @@
 /** Adelanta el envío del rastro acumulado. Nunca lanza. */
 export declare function enviarRastroYa(): void;
 
+/** Cada cuánto se presenta al servidor el teléfono que no reporta. */
+export declare const LATIDO_DE_RESERVA_MS: number;
+
+/** Cuánto recorrido reciente conserva en memoria el teléfono que no reporta. */
+export declare const VENTANA_DE_RESERVA_MS: number;
+
 export declare function avisarIncidente(incidente: IncidenteParaAviso): Promise<void>;
 
 /** Calla los tres avisos -inmediato, 60 s y 3 min- de un incidente. */
```

Tests de aceptación — `resources/app-terreno/terreno-nativo-reserva.test.ts` (archivo completo; mismo arnés que `terreno-nativo-por-lote.test.ts`; los diez casos pasan en el prototipo):

```ts
/**
 * @vitest-environment node
 *
 * UN SOLO TELÉFONO POR TURNO REPORTA: QUÉ HACE EL QUE QUEDA DE RESERVA.
 *
 * El servidor decide cuál de los teléfonos del turno reporta y lo dice en cada
 * respuesta del rastro (`reporta`). El que queda de reserva NO apaga el GPS:
 * guarda en memoria el recorrido reciente y cada `LATIDO_DE_RESERVA_MS` -movido
 * por el GPS, no por un reloj- lo presenta por `ubicacion/lote`. Si el servidor
 * contesta `reporta: true`, tomó el relevo y lo presentado quedó guardado.
 * Mismo arnés que `terreno-nativo-por-lote.test.ts`.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    alPosicion: null as null | ((posicion: unknown, error?: unknown) => Promise<void>),
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) =>
        nombre === 'BackgroundGeolocation'
            ? {
                  addWatcher: async (_opciones: unknown, alPosicion: (posicion: unknown, error?: unknown) => Promise<void>) => {
                      nativo.alPosicion = alPosicion;

                      return 'vigilante-1';
                  },
                  removeWatcher: async () => {},
                  openSettings: async () => {},
              }
            : {},
}));
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: {} }));
vi.mock('@capacitor/network', () => ({
    Network: { addListener: async () => ({ remove: async () => {} }), getStatus: async () => ({ connected: true }) },
}));
vi.mock('@capacitor/haptics', () => ({ Haptics: {}, ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: {}, CameraResultType: {}, CameraSource: {} }));
vi.mock('@capacitor/app', () => ({ App: { addListener: async () => ({ remove: async () => {} }) } }));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

function ventanaNueva(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        Capacitor: { isNativePlatform: () => true },
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

ventanaNueva();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas } = await import('./api.js');
const { detenerGpsDeFondo, iniciarGpsDeFondo, LATIDO_DE_RESERVA_MS, sincronizarCuandoSePueda, VENTANA_DE_RESERVA_MS } = await import('./terreno-nativo.js');
const { fijarReportero, marcarPanicoPropio, meTocaReportar, olvidarReportero } = await import('./reportero.js');

interface Pedido {
    ruta: string;
    cuerpo: string | null;
}

/** Lo que contesta la central a cada petición: el cuerpo JSON, o «sin señal». */
type Contestacion = Record<string, unknown> | 'sin-senal';

function servidorFalso(responder: (ruta: string, numero: number) => Contestacion = () => ({})): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        const contestacion = responder(ruta, pedidos.length);

        if (contestacion === 'sin-senal') {
            throw new TypeError('Failed to fetch');
        }

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => contestacion };
    };

    return pedidos;
}

const INICIO = Date.parse('2026-11-17T12:00:00.000Z');

/** Entrega al oyente del GPS el punto número `n`, con su propia hora de captura. */
function llegaPosicion(n: number): Promise<void> {
    return (nativo.alPosicion as (posicion: unknown) => Promise<void>)({
        latitude: -34.06 - n / 100000,
        longitude: -70.72,
        time: Date.now(),
    });
}

/** Las latitudes de los puntos que viajaron en una petición, suelta o en lote. */
function latitudesDe(pedido: Pedido): number[] {
    const cuerpo = JSON.parse(pedido.cuerpo ?? '{}') as { latitud?: number; puntos?: { latitud: number }[] };

    return pedido.ruta === 'ubicacion/lote' ? (cuerpo.puntos ?? []).map((p) => p.latitud) : [cuerpo.latitud as number];
}

const latitud = (n: number): number => -34.06 - n / 100000;
const rutasDe = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

/** `segundos` de marcha con un punto cada 3 s, empezando en el punto número `desde`. Devuelve el número siguiente. */
async function enMarcha(desde: number, segundos: number): Promise<number> {
    let n = desde;

    for (let transcurrido = 0; transcurrido < segundos; transcurrido += 3) {
        await llegaPosicion(n);
        n += 1;
        await vi.advanceTimersByTimeAsync(3_000);
    }

    return n;
}

beforeEach(async () => {
    vi.useFakeTimers({ now: INICIO });
    ventanaNueva();

    await detenerGpsDeFondo();
    await olvidarCola();
    olvidarEsperas();
    olvidarReportero();

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');

    await iniciarGpsDeFondo();
    sincronizarCuandoSePueda();
    await vi.advanceTimersByTimeAsync(0);
});

afterEach(() => {
    vi.useRealTimers();
});

describe('el teléfono al que le toca', () => {
    it('sin la clave (servidor anterior o regla apagada) reporta como siempre', async () => {
        const pedidos = servidorFalso(() => ({ registrado_en: 'x' }));

        await llegaPosicion(1);

        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
        expect(meTocaReportar()).toBe(true);
    });

    it('cuando la central le contesta reporta en false, deja de mandar cada punto en el acto', async () => {
        const pedidos = servidorFalso((ruta) => (ruta === 'ubicacion' ? { registrado_en: 'x', reporta: false } : { aceptados: 0, rechazados: 0, omitidos: 1, reporta: false }));

        // El primer punto sale directo y la respuesta lo deja de reserva.
        await llegaPosicion(0);
        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
        expect(meTocaReportar()).toBe(false);

        // El segundo ya no se manda suelto ni se encola: se presenta como reserva.
        await vi.advanceTimersByTimeAsync(3_000);
        await llegaPosicion(1);

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion/lote']);
        expect(await leerCola()).toEqual([]);
    });
});

describe('el teléfono de reserva', () => {
    it('no manda ni encola cada punto: dos minutos de marcha son a lo más cinco peticiones y la cola queda vacía', async () => {
        const pedidos = servidorFalso(() => ({ aceptados: 0, rechazados: 0, omitidos: 1, reporta: false }));
        fijarReportero(false);

        await enMarcha(0, 120);

        // Reportando serían una directa y un lote cada 12 s: once peticiones.
        expect(pedidos.length).toBeLessThanOrEqual(5);
        expect(new Set(rutasDe(pedidos))).toEqual(new Set(['ubicacion/lote']));
        expect(await leerCola()).toEqual([]);
    });

    it('se presenta movido por el GPS: sin puntos nuevos no hay peticiones, aunque pase el tiempo', async () => {
        const pedidos = servidorFalso(() => ({ aceptados: 0, rechazados: 0, omitidos: 1, reporta: false }));
        fijarReportero(false);

        await llegaPosicion(0);
        expect(pedidos).toHaveLength(1);

        // El móvil se detuvo diez minutos: ni un temporizador, ni una petición.
        await vi.advanceTimersByTimeAsync(10 * 60_000);
        expect(pedidos).toHaveLength(1);
        expect(vi.getTimerCount()).toBe(0);
    });

    it('cada presentación lleva el recorrido reciente completo, no sólo lo nuevo, y nada más viejo que la ventana', async () => {
        const pedidos = servidorFalso(() => ({ aceptados: 0, rechazados: 0, omitidos: 1, reporta: false }));
        fijarReportero(false);

        await enMarcha(0, 180);
        await llegaPosicion(60);

        const ultima = latitudesDe(pedidos.at(-1) as Pedido);

        // 120 s de ventana a un punto cada 3 s: los últimos cuarenta y uno.
        expect(ultima.at(-1)).toBe(latitud(60));
        expect(ultima[0]).toBe(latitud(20));
        expect(ultima).toHaveLength(VENTANA_DE_RESERVA_MS / 3_000 + 1);
    });

    it('al recibir el relevo pasa a reportar, y lo que ya presentó no se manda dos veces', async () => {
        // La segunda presentación recibe el relevo.
        const pedidos = servidorFalso((_ruta, numero) => (numero === 2 ? { aceptados: 11, rechazados: 0, omitidos: 0, reporta: true } : numero === 1 ? { aceptados: 0, rechazados: 0, omitidos: 1, reporta: false } : { aceptados: 1, rechazados: 0, omitidos: 0, reporta: true, registrado_en: 'x' }));
        fijarReportero(false);

        // t=0 (presenta 1 punto, sin relevo) … t=30 (presenta 11 puntos, con relevo).
        const siguiente = await enMarcha(0, 33);

        expect(pedidos).toHaveLength(2);
        expect(latitudesDe(pedidos[1])).toHaveLength(11);
        expect(meTocaReportar()).toBe(true);

        // Ya reporta: lo siguiente sale como el rastro de siempre.
        await enMarcha(siguiente, 30);

        const despues = pedidos.slice(2).flatMap(latitudesDe);

        expect(despues.length).toBeGreaterThan(0);
        expect(despues.every((valor) => valor <= latitud(siguiente))).toBe(true);
        expect(new Set(despues).size).toBe(despues.length);
    });

    it('sin señal, la reserva no se pierde ni se encola: la presentación siguiente la lleva', async () => {
        let hayRed = false;
        const pedidos = servidorFalso(() => (hayRed ? { aceptados: 21, rechazados: 0, omitidos: 0, reporta: true } : 'sin-senal'));
        fijarReportero(false);

        await enMarcha(0, 33);

        expect(pedidos).toHaveLength(2);
        expect(meTocaReportar()).toBe(false);
        expect(await leerCola()).toEqual([]);

        hayRed = true;
        await enMarcha(11, 30);

        expect(latitudesDe(pedidos[2])).toHaveLength(21);
        expect(latitudesDe(pedidos[2])[0]).toBe(latitud(0));
        expect(meTocaReportar()).toBe(true);
    });

    it('con pánico propio reporta aunque el servidor lo tenga de reserva', async () => {
        const pedidos = servidorFalso(() => ({ registrado_en: 'x', aceptados: 0, rechazados: 0, omitidos: 1, reporta: false }));
        fijarReportero(false);
        marcarPanicoPropio(true);

        await llegaPosicion(0);
        await llegaPosicion(1);

        // Como cualquier teléfono que reporta: el primero directo, el siguiente a la cola.
        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
        expect(await leerCola()).toHaveLength(1);
    });

    it('si el turno dice que le toca con reserva guardada, la reserva llega a la central una sola vez, por el rastro de siempre', async () => {
        // La única presentación de reserva se queda sin señal; después hay red.
        const pedidos = servidorFalso((_ruta, numero) => (numero === 1 ? 'sin-senal' : { registrado_en: 'x', aceptados: 1, rechazados: 0, reporta: true }));
        fijarReportero(false);

        await llegaPosicion(0);
        await vi.advanceTimersByTimeAsync(3_000);
        await llegaPosicion(1);

        // Lo que hace `cargarTurno()` con `reportero.te_toca` en true.
        fijarReportero(true);
        await vi.advanceTimersByTimeAsync(3_000);
        await llegaPosicion(2);
        await vi.advanceTimersByTimeAsync(15_000);

        const entregadas = pedidos.slice(1).flatMap(latitudesDe);

        expect(entregadas.slice().sort()).toEqual([latitud(0), latitud(1), latitud(2)].sort());
        expect(await leerCola()).toEqual([]);
    });

    it('al salir, la reserva se borra: lo capturado por quien salió no viaja con la sesión siguiente', async () => {
        const pedidos = servidorFalso((_ruta, numero) => (numero === 1 ? 'sin-senal' : { registrado_en: 'x', aceptados: 1, rechazados: 0 }));
        fijarReportero(false);

        await enMarcha(0, 12);

        await detenerGpsDeFondo();
        await guardarToken('token-del-siguiente');
        await iniciarGpsDeFondo();

        await vi.advanceTimersByTimeAsync(LATIDO_DE_RESERVA_MS);
        await llegaPosicion(50);

        // El siguiente parte reportando, y sólo viaja SU punto.
        expect(meTocaReportar()).toBe(true);
        expect(pedidos.slice(1).flatMap(latitudesDe)).toEqual([latitud(50)]);
        expect(await leerCola()).toEqual([]);
    });
});
```

Los demás tests de la carpeta pasan sin tocarlos (comprobado en el prototipo: 1.499 de 1.511; los 12 restantes leen archivos de la raíz del repo y sólo fallan por la ubicación de la copia).

Verificación:
```
bash "$S/verificar.sh" un-reportero-por-turno 4 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-reserva.test.ts'
bash "$S/verificar.sh" un-reportero-por-turno 4 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" un-reportero-por-turno 4 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" un-reportero-por-turno 4 'npx tsc --noEmit'
```

Commit: `feat(app-terreno): el teléfono que no reporta guarda el recorrido reciente y se presenta cada 30 s para tomar el relevo`

## Tarea 5

**App: el turno le dice al GPS si le toca, y quien aprieta el pánico reporta siempre.**

Archivos: `resources/app-terreno/turno.ts`, `resources/app-terreno/turno-reportero.test.ts` (nuevo), `CHANGELOG.md`, `docs/DESPLIEGUE.md`.

Reglas:
1. `cargarTurno()`, después de la comprobación `salioDesde(generacion)` y antes de `escribir({ … })`: `fijarReportero(datos.patrulla === null ? true : datos.reportero?.te_toca)`. Sin turno, o sin la clave, el teléfono reporta.
2. Pánico: en `panico()`, en el segundo toque y antes de enviar, `marcarPanicoPropio(true)`: el teléfono reporta desde ese instante aunque estuviera de reserva y aunque no haya señal. Se apaga en `cargarTurno()` sólo cuando el turno MOSTRABA el pánico y dejó de mostrarlo (`estado.panicoPropio !== null` y la respuesta trae `panico_propio` nulo): un pánico que todavía no llegó a la central no se apaga por recargar el turno. Al salir de la sesión lo limpia `detenerGpsDeFondo()` (Tarea 4).
3. El `POST panico` no cambia: ya lleva la posición de quien lo aprieta (`posicionActual()`), sea o no el reportero.
4. Sin cambios de interfaz: ni marcado, ni textos, ni foco, ni áreas táctiles.

```diff
@@ -54,6 +54,7 @@
 /** Qué pasó al pedir otro código por correo. `vencido`: hay que volver a la contraseña. */
 export type ResultadoDeReenvio = { estado: EstadoDelCorreoDeIngreso | 'vencido' | 'error'; esperaS: number; mensaje: string };
 import { arrancarGpsDelTurno, marcarGpsDetenido } from './arranque-nativo.js';
+import { fijarReportero, marcarPanicoPropio } from './reportero.js';
 import { distanciaEntreM, type Punto } from './distancia.js';
 import { contarAccionesPendientes, olvidarTodo, pendientes as loQueEsperaSenal, sincronizar, yaEstaEncolada } from './cola.js';
 import { encolarTramo, leerColaDeAudio, olvidarColaDeAudio, sincronizarAudio } from './cola-audio.js';
@@ -2287,6 +2288,17 @@
 
             const grabacionHabilitada = datos.patrulla?.grabacion_habilitada === true;
 
+            // Cuál de los teléfonos del turno reporta la posición lo decide el
+            // servidor. Sin la clave (servidor anterior, regla apagada o sin
+            // turno) reporta este, como siempre.
+            fijarReportero(datos.patrulla === null ? true : datos.reportero?.te_toca);
+
+            // El pánico propio obliga a reportar desde el toque; deja de hacerlo
+            // cuando la central lo cerró: el turno lo mostraba y ya no.
+            if (estado.panicoPropio !== null && (datos.panico_propio ?? null) === null) {
+                marcarPanicoPropio(false);
+            }
+
             escribir({
                 patrulla: datos.patrulla,
                 dotacion: datos.dotacion ?? [],
@@ -4032,6 +4044,11 @@
 
         const cuerpo = posicion === null ? {} : { latitud: posicion.lat, longitud: posicion.lng };
 
+        // Quien aprieta el pánico reporta su posición SIEMPRE desde este
+        // momento, aunque el servidor lo tuviera de reserva y aunque no haya
+        // señal para preguntarle (`reportero.js`).
+        marcarPanicoPropio(true);
+
         // Sin candado y sin esperar a la cola, las dos cosas deliberadas. Y como
         // emergencia: un rechazo del servidor no la descarta, y lo que se guarda
         // para reintentar va SIN las coordenadas -si el 422 vino por la
```

5. `CHANGELOG.md` → «Agregado» (misma entrada de la Tarea 2, ampliada): la app de terreno entiende la regla; el teléfono de reserva sigue capturando pero no envía cada punto; **va en el APK siguiente**; con un servidor sin la regla, o con la regla apagada, la app se comporta como siempre. Candados: `resources/app-terreno/reportero.test.ts`, `resources/app-terreno/terreno-nativo-reserva.test.ts`, `resources/app-terreno/turno-reportero.test.ts`.
6. `docs/DESPLIEGUE.md`, en la sección de la Tarea 2: qué probar en terreno con el APK nuevo antes de dar la regla por buena (dos teléfonos en el mismo móvil, pantalla apagada: apagar el del conductor en marcha y medir cuánto tarda el relevo en `activity_log`; que el pánico desde el teléfono de reserva deje rastro propio).

Tests de aceptación — `resources/app-terreno/turno-reportero.test.ts` (archivo completo; los seis casos pasan en el prototipo):

```ts
/**
 * @vitest-environment node
 *
 * QUIÉN REPORTA LA POSICIÓN, VISTO DESDE EL TURNO.
 *
 * El servidor lo dice en `GET turno` (`reportero.te_toca`) y `cargarTurno()` lo
 * anota en `reportero.js`, que es lo que mira el GPS. Sin la clave, el teléfono
 * reporta como siempre. Y el pánico: quien lo aprieta reporta desde el toque,
 * hasta que la central lo cierra.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'desconocido',
    pedirUbicacionDeFondo: async () => 'desconocido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'desconocido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: false }),
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    borrarTramoDeAudio: async (): Promise<void> => {},
    leerTramoDeAudio: async () => '',
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken } = await import('./api.js');
const { accionesDelTurno, leerEstado, restablecerParaPruebas } = await import('./turno.js');
const { meTocaReportar, olvidarReportero } = await import('./reportero.js');

/** La central contesta `GET turno` con `turno` y cualquier otra cosa con `{}`. */
function servidorCon(turno: Record<string, unknown>): string[] {
    const rutas: string[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        rutas.push(ruta);

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => (ruta === 'turno' ? turno : { incidente: {} }) };
    };

    return rutas;
}

const PATRULLA = { id: 5, codigo: 'M-03', nombre: 'Móvil 3', estado: 'disponible', estado_label: 'Disponible', disponible: true, es_mixto: false, grabacion_habilitada: false };
const PANICO = { incidente_id: 9, folio: 'INC-9', estado: 'pendiente', estado_label: 'Pendiente', apoyo: null };

const conTurno = (extra: Record<string, unknown> = {}): Record<string, unknown> => ({ patrulla: PATRULLA, incidente: null, dotacion: [], ...extra });

beforeEach(async () => {
    (globalThis as Record<string, unknown>).window = {
        ...(globalThis as Record<string, unknown>).window as object,
        localStorage: new AlmacenDePrueba(),
    };
    Object.defineProperty(globalThis.navigator, 'geolocation', { value: undefined, configurable: true });
    restablecerParaPruebas();
    olvidarReportero();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

describe('cargar el turno anota a quién le toca reportar', () => {
    it('sin la clave reportero (servidor anterior o regla apagada), le toca', async () => {
        servidorCon(conTurno());

        await accionesDelTurno.cargarTurno();

        expect(meTocaReportar()).toBe(true);
    });

    it('con te_toca en false queda de reserva, y con true vuelve a reportar', async () => {
        servidorCon(conTurno({ reportero: { te_toca: false } }));
        await accionesDelTurno.cargarTurno();
        expect(meTocaReportar()).toBe(false);

        servidorCon(conTurno({ reportero: { te_toca: true } }));
        await accionesDelTurno.cargarTurno();
        expect(meTocaReportar()).toBe(true);
    });

    it('sin turno abierto no queda de reserva de nadie', async () => {
        servidorCon(conTurno({ reportero: { te_toca: false } }));
        await accionesDelTurno.cargarTurno();

        servidorCon({ patrulla: null, incidente: null, mensaje: 'No tienes un turno abierto.' });
        await accionesDelTurno.cargarTurno();

        expect(meTocaReportar()).toBe(true);
    });
});

describe('quien aprieta el pánico reporta siempre', () => {
    it('de reserva, el segundo toque del pánico lo pone a reportar aunque el servidor no haya dicho nada', async () => {
        const rutas = servidorCon(conTurno({ reportero: { te_toca: false } }));
        await accionesDelTurno.cargarTurno();
        expect(meTocaReportar()).toBe(false);

        await accionesDelTurno.panico();
        expect(meTocaReportar()).toBe(false);

        await accionesDelTurno.panico();

        expect(rutas).toContain('panico');
        expect(meTocaReportar()).toBe(true);
    });

    it('sigue reportando mientras el turno muestre el pánico, y vuelve a la reserva cuando la central lo cierra', async () => {
        servidorCon(conTurno({ reportero: { te_toca: false } }));
        await accionesDelTurno.cargarTurno();
        await accionesDelTurno.panico();
        await accionesDelTurno.panico();

        // El servidor, con el pánico abierto, dice que reportan todos.
        servidorCon(conTurno({ reportero: { te_toca: true }, panico_propio: PANICO }));
        await accionesDelTurno.cargarTurno();
        expect(leerEstado().panicoPropio).not.toBeNull();
        expect(meTocaReportar()).toBe(true);

        // La central cerró el pánico: el turno ya no lo trae y el reportero es el otro.
        servidorCon(conTurno({ reportero: { te_toca: false }, panico_propio: null }));
        await accionesDelTurno.cargarTurno();

        expect(meTocaReportar()).toBe(false);
    });

    it('un pánico que todavía no llegó a la central no se apaga por recargar el turno', async () => {
        servidorCon(conTurno({ reportero: { te_toca: false } }));
        await accionesDelTurno.cargarTurno();
        await accionesDelTurno.panico();
        await accionesDelTurno.panico();

        // El turno se recarga antes de que la central registre el pánico.
        await accionesDelTurno.cargarTurno();

        expect(meTocaReportar()).toBe(true);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" un-reportero-por-turno 5 --rojo 'npx vitest run resources/app-terreno/turno-reportero.test.ts'
bash "$S/verificar.sh" un-reportero-por-turno 5 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" un-reportero-por-turno 5 'npx tsc --noEmit'
```

Commit: `feat(app-terreno): el turno fija si este teléfono reporta la posición, y quien aprieta el pánico reporta siempre`

## Tarea final

```
bash "$S/verificar.sh" un-reportero-por-turno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" un-reportero-por-turno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" un-reportero-por-turno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/UnReporteroPorTurnoConcurrenteTest.php tests/Feature/RastroPorLotesConcurrenteTest.php'
bash "$S/verificar.sh" un-reportero-por-turno final 'npm run test:js'
bash "$S/verificar.sh" un-reportero-por-turno final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" un-reportero-por-turno final 'npx tsc --noEmit'
bash "$S/verificar.sh" un-reportero-por-turno final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" un-reportero-por-turno final './vendor/bin/pint --test'
bash "$S/verificar.sh" un-reportero-por-turno final 'red-team-fuzzer .'
bash "$S/verificar.sh" un-reportero-por-turno final 'universal-pattern-detector --with-semgrep .'
```

El plan no toca interfaz pública ni de consola: no hay specs de Playwright afectados.

Si algún test existente fuera de los nombrados falla por la clave `reportero` de `GET turno` o por `reporta`/`omitidos` en las respuestas del rastro, revisa primero que el interruptor esté apagado en ese test (apagado, las respuestas son idénticas a las de antes); no relajes aserciones que no tengan que ver.

## Fuera de alcance

- **Empezar antes de que `posiciones-en-vivo` y `posiciones-por-lote` estén integrados.** La Tarea 4 se apoya en el envío por lotes de `posiciones-por-lote` (sus tests cuentan peticiones con esa ventana de 12 s) y la Tarea 2 corre los tests que crea `posiciones-en-vivo`.
- **Encender el interruptor en producción.** Exige la migración aplicada y revisar `CACHE_STORE`. Decisión y acción de César. También la decisión sobre los valores por defecto (conductor primero, 45 s, 120 s, `vuelve_al_conductor`).
- **El interruptor en el panel («Interruptores del sistema»).** Queda administrable sólo con `php artisan feature`. Sumarlo es una entrada en `InterruptoresAdministrables` y tocar `CambiadorDeInterruptoresTest`. Decisión de César.
- **Decirle al patrullero que su teléfono está de reserva** (indicador en la cabecera, texto de la notificación fija «Reportando tu posición a la central»). Es texto de cara al trabajador sobre el tratamiento de su ubicación: decisión de César y, si corresponde, de Jurídica.
- **Un evento por el canal privado para avisar el relevo.** Con la pantalla apagada no llega; el teléfono se entera por las respuestas que ya recibe.
- **Apagar el GPS del teléfono de reserva.** Evaluado y descartado (pánico, relevo con pantalla apagada, tramo sin cubrir). Ver el diseño.
- **Que `posiciones_vehiculo.user_id` guarde quién envió el punto.** Hoy guarda al conductor (`Vehiculo.php:394`) y este plan no lo cambia.
- **Exigir cercanía al móvil para recibir el relevo** (el acompañante a pie lejos del vehículo puede quedarse con el relevo si el conductor está detenido). Riesgo anotado en el diseño; decisión de César.
- **Cambio de conductor a mitad de turno.** El sistema no lo permite hoy; nada que hacer.
- **Recortar las consultas de la petición de la reserva** (interruptor, relectura, pánico) o de `SoloPatrulleroConTurno`.
- **Publicar el APK** y la prueba en teléfonos reales.

PLAN_LISTO
