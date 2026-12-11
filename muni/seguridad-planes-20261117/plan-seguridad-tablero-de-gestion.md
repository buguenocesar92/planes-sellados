# Plan

Completar el Tablero de gestión de Jefatura (panel Filament) con el tramo que falta, del aviso al cierre, detrás del interruptor `tablero-de-gestion-ampliado` (nace apagado), y guardar en caché el cálculo de percentiles. Primera etapa del diseño `diseno-tablero-de-gestion.md`: sólo tablas, sin migraciones, sin permisos nuevos.

## Diagnóstico

El tablero ya existe y está en producción; no se parte de cero.

- `app/Services/Reportes/TableroDeGestion.php:104` (`tiempos()`) mide mediana y P90 desde `created_at` hasta `asignado_en` y hasta `en_sitio_en`, por franja y por tipo, con mínimo de 5 casos (`:48`). Trae una fila de cuatro escalares por aviso asignado (`:106-118`) y calcula los percentiles en PHP con `TiemposDeReaccion::percentil()` (`app/Services/Reportes/TiemposDeReaccion.php:160`). **No mide el cierre**: `resuelto_en` existe y lo escribe `Despachador::resolver()` (`app/Services/Despacho/Despachador.php:331`), pero el tablero no lo usa. El Reporte de operación sí mide «ciclo», pero desde la asignación, no desde el aviso.
- `app/Filament/Pages/TableroDeGestion.php:62` llama a `Tablero::tiempos()` en cada render, sin caché: es la deuda T2-1 anotada en `docs/PENDIENTE.md:1212`.
- `resources/views/filament/pages/tablero-de-gestion.blade.php:63-64` y `:113-114` fijan dos grupos de columnas («Hasta la asignación», «Hasta la llegada»); los cuerpos recorren `['asignacion', 'llegada']` (`:84`, `:130`). `tests/Feature/Panel/TableroDeGestionLegibleTest.php:74` exige que la última celda de cabecera (`P90`) vaya **pegada a `</tr>`** y sin `pr-3`: Livewire mete marcadores de comentario alrededor de `@if`/`@foreach`, así que esa última celda tiene que seguir siendo literal (comprobado en el prototipo: con la cabecera en un `@foreach` ese test deja de encontrar celdas).
- La llegada (`en_sitio_en`, `Despachador.php:301`) es la hora en que la patrulla tocó «En sitio» (o la sala lo marcó por ella, `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:843`), con reloj del servidor y sin cruce con el GPS: la pantalla no lo dice.
- Permiso: `page_tablero_de_gestion` (`database/seeders/RolesSeeder.php:162`), con `HasPageShield` ya puesto (`app/Filament/Pages/TableroDeGestion.php:25`). No cambia.
- Interruptores: se declaran en `config/features.php`; `tests/Feature/InterruptoresDeFeaturesTest.php:50` exige que todo interruptor declarado lo lea algún archivo de `app/`, `resources/` o `routes/` con el nombre entre comillas. La lista de los administrables desde el panel (`app/Support/Interruptores/InterruptoresAdministrables.php`) es cerrada y `CambiadorDeInterruptoresTest` la fija: **no se toca**.
- El caché de pruebas es `array` (`phpunit.xml:26`); el de producción, Redis. Sólo se guardan enteros, booleanos, nulos y nombres de tipo: ningún objeto (el cumplimiento mensual lleva `Carbon` y es un solo `GROUP BY`: no se cachea).

Qué falta y cubre este plan: el tramo «hasta el cierre», el caché, la advertencia de que la llegada es declarada, y el interruptor. Por sector, por turno, el mapa de concentración y el informe PDF dependen de decisiones de César y quedan fuera (ver el diseño).

Prototipo ya ejecutado fuera del repo (`/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-tablero-de-gestion`): el archivo de pruebas de este plan y los tests vecinos pasan con los cambios descritos; PHPStan nivel 8 y Pint, limpios sobre los archivos tocados.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una columna más en una agregación existente y un `Cache::remember`; el servicio estático actual alcanza.

## Tarea 1

**El servicio mide el tramo hasta el cierre.** Sólo `app/Services/Reportes/TableroDeGestion.php`; la página no cambia todavía.

Cambios en `tiempos()`:

1. A la consulta, después del `selectRaw` de `a_llegada`, sumar:

```php
            // Sólo `resuelto_en`: un aviso cancelado no se cerró atendido.
            ->selectRaw('CASE WHEN resuelto_en >= created_at THEN TIMESTAMPDIFF(SECOND, created_at, resuelto_en) END AS a_cierre')
```

2. `$vacio` pasa a `['asignacion' => [], 'llegada' => [], 'cierre' => []]`.
3. En el `foreach`, después del bloque de `a_llegada`, el bloque gemelo para `a_cierre` (si no es null, se agrega a `$total['cierre']`, `$porFranja[$franja]['cierre']` y `$porTipo[$tipo]['cierre']`, con `(int)`).
4. `$resumirAmbos` devuelve además `'cierre' => self::resumir($grupo['cierre'])`. Escribir las tres claves a mano (no `array_map` ni `array_fill_keys`): PHPStan nivel 8 pierde la forma del arreglo.
5. Actualizar el docblock de `tiempos()`: los tres tramos, que el cierre es `resuelto_en` y que un cancelado no tiene tiempo de cierre; sumar `cierre: array<string, mixed>` a `total`, `por_franja` y `por_tipo` en el `@return`.

Reglas: no se cambia el filtro (`asignado_en` no nulo, `created_at` en el rango, papelera fuera); las claves `asignacion` y `llegada` quedan igual (las leen `TableroDeGestionTest` y `PapeleraDeIncidentesTest`).

Test de aceptación: crear `tests/Feature/TableroDeGestionAmpliadoTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Services\Reportes\TableroDeGestion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;

uses(RefreshDatabase::class);

/**
 * Tablero de gestión ampliado (2026-11-18): el tramo que faltaba, del aviso al
 * cierre, detrás del interruptor `tablero-de-gestion-ampliado` (nace apagado),
 * y el caché del cálculo de percentiles (deuda T2-1).
 *
 * «Hoy» es el 15 de septiembre de 2026 a mediodía, como en TableroDeGestionTest.
 */
beforeEach(function () {
    Carbon::setTestNow('2026-09-15 12:00:00');
});

afterEach(function () {
    Carbon::setTestNow();
});

/**
 * Un aviso resuelto: segundos desde el aviso hasta la asignación, la llegada y
 * el cierre (null en el cierre: sigue abierto).
 */
function avisoConCierre(string $creado, int $aAsignacion, int $aLlegada, ?int $aCierre, ?TipoIncidente $tipo = null, array $extra = []): Incidente
{
    $creadoEn = Carbon::parse($creado);

    return Incidente::factory()->create([
        'created_at' => $creadoEn,
        'estado' => $aCierre === null ? EstadoIncidente::EnSitio : EstadoIncidente::Resuelto,
        'asignado_en' => $creadoEn->copy()->addSeconds($aAsignacion),
        'en_sitio_en' => $creadoEn->copy()->addSeconds($aLlegada),
        'resuelto_en' => $aCierre === null ? null : $creadoEn->copy()->addSeconds($aCierre),
        ...($tipo === null ? [] : ['tipo_incidente_id' => $tipo->id]),
        ...$extra,
    ]);
}

describe('el tramo hasta el cierre', function () {
    it('mide la mediana y el p90 desde el aviso hasta el cierre, por franja y por tipo', function () {
        $robo = TipoIncidente::factory()->create(['nombre' => 'Robo en vivienda']);

        // Cinco avisos de la tarde, cerrados a los 10, 20, 30, 40 y 90 minutos.
        foreach ([600, 1_200, 1_800, 2_400, 5_400] as $cierre) {
            avisoConCierre('2026-09-10 15:00:00', 60, 300, $cierre, $robo);
        }

        $tiempos = TableroDeGestion::tiempos(Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'));

        expect($tiempos['por_franja']['tarde']['cierre']['casos'])->toBe(5)
            ->and($tiempos['por_franja']['tarde']['cierre']['mediana_segundos'])->toBe(1_800)
            ->and($tiempos['por_franja']['tarde']['cierre']['p90_segundos'])->toBe(5_400)
            ->and($tiempos['total']['cierre']['mediana_segundos'])->toBe(1_800)
            ->and($tiempos['por_tipo'][0]['tipo'])->toBe('Robo en vivienda')
            ->and($tiempos['por_tipo'][0]['cierre']['p90_segundos'])->toBe(5_400)
            // Los tramos de antes no cambian.
            ->and($tiempos['por_franja']['tarde']['asignacion']['mediana_segundos'])->toBe(60)
            ->and($tiempos['por_franja']['tarde']['llegada']['mediana_segundos'])->toBe(300)
            // Una franja sin avisos trae el tramo igual, vacío.
            ->and($tiempos['por_franja']['noche']['cierre'])->toBe(['casos' => 0, 'suficiente' => false, 'mediana_segundos' => null, 'p90_segundos' => null]);
    });

    it('no cuenta como cierre el aviso abierto, el cancelado ni la marca al revés', function () {
        foreach ([600, 600, 600, 600, 600] as $cierre) {
            avisoConCierre('2026-09-10 08:00:00', 60, 300, $cierre);
        }
        // Sigue en el sitio: todavía no hay cierre.
        avisoConCierre('2026-09-10 08:00:00', 60, 300, null);
        // Cancelado después de asignado: se canceló, no se cerró atendido.
        avisoConCierre('2026-09-10 08:00:00', 60, 300, null, null, [
            'estado' => EstadoIncidente::Cancelado,
            'cancelado_en' => '2026-09-10 09:00:00',
        ]);
        // Cierre «antes» del aviso: un reloj corrido, no un tiempo.
        avisoConCierre('2026-09-10 08:00:00', 60, 300, -500);

        $manana = TableroDeGestion::tiempos(Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'))['por_franja']['manana'];

        expect($manana['asignacion']['casos'])->toBe(8)
            ->and($manana['cierre']['casos'])->toBe(5)
            ->and($manana['cierre']['p90_segundos'])->toBe(600);
    });

    it('no da cifra de cierre con menos casos que el mínimo', function () {
        foreach ([600, 600, 600, 600] as $cierre) {
            avisoConCierre('2026-09-10 21:00:00', 60, 300, $cierre);
        }
        avisoConCierre('2026-09-10 21:00:00', 60, 300, null);

        $noche = TableroDeGestion::tiempos(Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'))['por_franja']['noche'];

        // Cinco asignados, pero sólo cuatro cerrados: la asignación tiene cifra y el cierre no.
        expect($noche['asignacion']['suficiente'])->toBeTrue()
            ->and($noche['cierre']['casos'])->toBe(4)
            ->and($noche['cierre']['suficiente'])->toBeFalse()
            ->and($noche['cierre']['mediana_segundos'])->toBeNull();
    });
});
```

Verificación:

```
bash "$S/verificar.sh" tablero-de-gestion 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php'
bash "$S/verificar.sh" tablero-de-gestion 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php tests/Feature/TableroDeGestionTest.php tests/Feature/Papelera/PapeleraDeIncidentesTest.php'
```

Commit: `feat(tablero): el servicio mide el tiempo desde el aviso hasta el cierre`

## Tarea 2

**Caché de diez minutos para el cálculo de percentiles** (deuda T2-1).

`app/Services/Reportes/TableroDeGestion.php`:

- `use Illuminate\Support\Facades\Cache;`
- Constante nueva, junto a `MESES_POR_DEFECTO`:

```php
    /** Minutos que se guarda en caché el cálculo de los percentiles. */
    public const MINUTOS_EN_CACHE = 10;
```

- Método nuevo, después de `tiempos()`:

```php
    /**
     * Lo mismo que {@see self::tiempos()}, guardado {@see self::MINUTOS_EN_CACHE}
     * minutos por rango (deuda T2-1). Sólo se guardan enteros, booleanos, nulos y
     * nombres de tipo: ningún objeto y ningún dato de persona llega al caché.
     *
     * @return array<string, mixed>
     */
    public static function tiemposEnCache(Carbon $desde, Carbon $hasta): array
    {
        $clave = sprintf('tablero-de-gestion:tiempos:%s:%s', $desde->format('Ymd'), $hasta->format('Ymd'));

        /** @var array<string, mixed> */
        return Cache::remember($clave, now()->addMinutes(self::MINUTOS_EN_CACHE), fn (): array => self::tiempos($desde, $hasta));
    }
```

`app/Filament/Pages/TableroDeGestion.php`: `tiempos()` llama a `Tablero::tiemposEnCache(...$this->rango())`, y un método nuevo:

```php
    public function minutosEnCache(): int
    {
        return Tablero::MINUTOS_EN_CACHE;
    }
```

`resources/views/filament/pages/tablero-de-gestion.blade.php`: en el bloque de notas bajo el filtro, entre el párrafo «Período medido…» y el de «Mínimo de casos», un párrafo nuevo:

```blade
        <p>Las cifras de espera se recalculan cada {{ $this->minutosEnCache() }} minutos.</p>
```

Reglas: `cumplimientoMensual()` no se cachea (un solo `GROUP BY`, y devuelve `Carbon`). `tiempos()` sigue existiendo sin caché: lo usan los tests de servicio, que crean datos y vuelven a medir en el mismo test. El caché vale para todos, con el interruptor apagado también: es la corrección de una deuda, no la función nueva.

Test de aceptación: en `tests/Feature/TableroDeGestionAmpliadoTest.php`, dejar la lista de `use` así (orden alfabético, el que exige Pint; `Feature` se suma en la Tarea 3):

```php
use App\Enums\EstadoIncidente;
use App\Filament\Pages\TableroDeGestion as PaginaDelTablero;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\User;
use App\Services\Reportes\TableroDeGestion;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Livewire\Livewire;
```

y agregar al final del archivo:

```php
describe('el caché del cálculo', function () {
    it('guarda el resultado diez minutos y después recalcula', function () {
        $desde = Carbon::parse('2026-09-01');
        $hasta = Carbon::parse('2026-09-30')->endOfMonth();

        foreach ([600, 600, 600, 600, 600] as $cierre) {
            avisoConCierre('2026-09-10 15:00:00', 60, 300, $cierre);
        }

        expect(TableroDeGestion::tiemposEnCache($desde, $hasta)['total']['asignacion']['casos'])->toBe(5);

        avisoConCierre('2026-09-10 15:00:00', 60, 300, 600);

        // Dentro de los diez minutos: la cifra guardada. El cálculo directo ya ve el sexto.
        Carbon::setTestNow('2026-09-15 12:09:00');
        expect(TableroDeGestion::tiemposEnCache($desde, $hasta)['total']['asignacion']['casos'])->toBe(5)
            ->and(TableroDeGestion::tiempos($desde, $hasta)['total']['asignacion']['casos'])->toBe(6);

        // Pasados los diez minutos se recalcula.
        Carbon::setTestNow('2026-09-15 12:11:00');
        expect(TableroDeGestion::tiemposEnCache($desde, $hasta)['total']['asignacion']['casos'])->toBe(6);
    });

    it('guarda un resultado por rango de fechas', function () {
        foreach ([600, 600, 600, 600, 600] as $cierre) {
            avisoConCierre('2026-08-10 15:00:00', 60, 300, $cierre);
        }

        $septiembre = TableroDeGestion::tiemposEnCache(Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'));
        $agosto = TableroDeGestion::tiemposEnCache(Carbon::parse('2026-08-01'), Carbon::parse('2026-08-31'));

        expect($septiembre['total']['asignacion']['casos'])->toBe(0)
            ->and($agosto['total']['asignacion']['casos'])->toBe(5);
    });

    it('sólo guarda cifras y nombres de tipo: ningún objeto ni dato de persona', function () {
        $funcionario = User::factory()->create(['name' => 'Funcionario Identificable']);

        foreach ([600, 600, 600, 600, 600] as $cierre) {
            avisoConCierre('2026-09-10 15:00:00', 60, 300, $cierre, null, [
                'atendido_por_user_id' => $funcionario->id,
                'reportado_por' => 'Vecina Denunciante',
                'direccion' => 'Pasaje Reservado 123',
            ]);
        }

        TableroDeGestion::tiemposEnCache(Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'));

        $guardado = Cache::get('tablero-de-gestion:tiempos:20260901:20260930');

        expect($guardado)->toBeArray();

        $hojas = [];
        array_walk_recursive($guardado, function (mixed $valor) use (&$hojas): void {
            $hojas[] = $valor;
        });

        foreach ($hojas as $valor) {
            expect(is_int($valor) || is_bool($valor) || is_string($valor) || $valor === null)->toBeTrue();
        }

        $texto = (string) json_encode($guardado);

        expect($texto)->not->toContain('Funcionario Identificable')
            ->and($texto)->not->toContain('Vecina Denunciante')
            ->and($texto)->not->toContain('Pasaje Reservado');
    });

    it('la página lee del caché y dice cada cuánto se recalculan las cifras', function () {
        config()->set('muni-mfa.enabled', false);
        $this->seed(RolesSeeder::class);

        Livewire::actingAs(usuarioConRol(Roles::JEFATURA))
            ->test(PaginaDelTablero::class)
            ->assertOk()
            ->assertSee('se recalculan cada 10 minutos');

        // El rango con que abre la página: los últimos seis meses.
        expect(Cache::has('tablero-de-gestion:tiempos:20260401:20260930'))->toBeTrue();
    });
});
```

Verificación:

```
bash "$S/verificar.sh" tablero-de-gestion 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php --filter="el caché del cálculo"'
bash "$S/verificar.sh" tablero-de-gestion 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php tests/Feature/TableroDeGestionTest.php tests/Feature/Panel/TableroDeGestionLegibleTest.php tests/Feature/Panel/DisenoTableroYTendenciasA11yTest.php'
```

Commit: `perf(tablero): el cálculo de percentiles se guarda diez minutos en caché`

## Tarea 3

**Interruptor `tablero-de-gestion-ampliado` y las columnas «Hasta el cierre» en la página.**

`config/features.php`, al final del arreglo (después de `boton-de-emergencia`), con el estilo de comentarios `//` del archivo:

```php
    // Tablero de gestión ampliado (2026-11-18): suma a la página de Jefatura el
    // tramo «hasta el cierre» y la advertencia de que la llegada es declarada.
    // Nace APAGADO; apagado, la página queda como estaba. Las etapas siguientes
    // (concentración por zona, informe mensual) cuelgan de este mismo
    // interruptor. Se maneja con `php artisan feature tablero-de-gestion-ampliado encendida`.
    'tablero-de-gestion-ampliado' => false,
```

No se agrega a `InterruptoresAdministrables` (lista cerrada, con test que la fija).

`app/Filament/Pages/TableroDeGestion.php`: `use Laravel\Pennant\Feature;` y

```php
    /** Interruptor que suma el tramo «hasta el cierre» (nace apagado). */
    public const INTERRUPTOR_AMPLIADO = 'tablero-de-gestion-ampliado';

    public function ampliado(): bool
    {
        return Feature::active(self::INTERRUPTOR_AMPLIADO);
    }

    /**
     * Los tramos que muestran las tablas, con su título. «Hasta el cierre» sólo
     * con el interruptor encendido: apagado, la página queda como estaba.
     *
     * @return array<string, string>
     */
    public function tramos(): array
    {
        $tramos = ['asignacion' => 'Hasta la asignación', 'llegada' => 'Hasta la llegada'];

        if ($this->ampliado()) {
            $tramos['cierre'] = 'Hasta el cierre';
        }

        return $tramos;
    }
```

(La constante lleva el nombre literal entre comillas simples: es lo que busca `InterruptoresDeFeaturesTest`.)

`resources/views/filament/pages/tablero-de-gestion.blade.php`, en **las dos** tablas de espera (franja y tipo):

1. Junto a `@php($franjas = …)`: `@php($tramos = $this->tramos())`.
2. Bajo el párrafo «La mediana es lo habitual; el P90…» de la sección de franjas:

```blade
        @if ($this->ampliado())
            <p class="mt-1 text-xs text-gray-600 dark:text-gray-400">
                «Hasta el cierre» cuenta sólo los avisos resueltos; uno cancelado no tiene tiempo de cierre.
                La llegada es la hora en que la patrulla marcó «En sitio» en su teléfono (o la sala lo marcó por ella):
                es una hora declarada, no una comprobada con el GPS.
            </p>
        @endif
```

3. Fila de grupos de la cabecera: el primer `<th scope="colgroup">` («Hasta la asignación») queda igual; el segundo se reemplaza por:

```blade
                        @if ($this->ampliado())
                            <th scope="colgroup" colspan="3" class="py-1 pr-3 text-center font-medium">Hasta la llegada</th>
                        @endif
                        <th scope="colgroup" colspan="3" class="py-1 text-center font-medium">{{ $this->ampliado() ? 'Hasta el cierre' : 'Hasta la llegada' }}</th>
```

4. Fila de columnas de la cabecera: después de las tres primeras celdas (`Casos`, `Mediana`, `P90` de la asignación) y **antes** de las tres últimas, que quedan literales y sin tocar:

```blade
                        {{-- Encendido, un grupo más al medio. El último grupo queda literal y sin
                             `pr-3` en su P90, pegado a `</tr>`: lo mide TableroDeGestionLegibleTest. --}}
                        @if ($this->ampliado())
                            <th scope="col" class="whitespace-nowrap py-2 pr-3 text-right font-medium">Casos</th>
                            <th scope="col" class="whitespace-nowrap py-2 pr-3 text-right font-medium">Mediana</th>
                            <th scope="col" class="whitespace-nowrap py-2 pr-3 text-right font-medium">P90</th>
                        @endif
```

5. Cuerpo: `@foreach (['asignacion', 'llegada'] as $tramo)` pasa a `@foreach (array_keys($tramos) as $tramo)` (dos veces). Las celdas no cambian: `'pr-3' => ! $loop->last` ya deja sin relleno la última.
6. Ancho mínimo: `<table class="w-full min-w-[44rem] text-sm">` pasa a `<table @class(['w-full text-sm', 'min-w-[44rem]' => ! $this->ampliado(), 'min-w-[60rem]' => $this->ampliado()])>` (dos veces). La región con scroll, su `tabindex="0"`, `role="region"` y `aria-labelledby` no se tocan (`DisenoTableroYTendenciasA11yTest`).

Reglas: nada de `@foreach` para armar la cabecera (rompe `TableroDeGestionLegibleTest`, ver Diagnóstico). Sin gráficos ni color como único portador: son tablas con `caption`, `scope` y texto. Ningún nombre de persona, folio ni dirección. El permiso no cambia.

Test de aceptación: en `tests/Feature/TableroDeGestionAmpliadoTest.php`, sumar `use Laravel\Pennant\Feature;` (la lista final de `use` queda así):

```php
use App\Enums\EstadoIncidente;
use App\Filament\Pages\TableroDeGestion as PaginaDelTablero;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\User;
use App\Services\Reportes\TableroDeGestion;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Laravel\Pennant\Feature;
use Livewire\Livewire;
```

y agregar al final del archivo:

```php
describe('la página ampliada', function () {
    beforeEach(function () {
        config()->set('muni-mfa.enabled', false);
        $this->seed(RolesSeeder::class);

        foreach ([600, 1_200, 1_800, 2_400, 5_400] as $cierre) {
            avisoConCierre('2026-09-10 21:00:00', 60, 300, $cierre, null, ['reportado_por' => 'Vecina Denunciante']);
        }
    });

    it('el interruptor nace apagado y, apagado, la página queda como estaba', function () {
        expect(config('features.tablero-de-gestion-ampliado'))->toBeFalse()
            ->and(Feature::active(PaginaDelTablero::INTERRUPTOR_AMPLIADO))->toBeFalse();

        $html = Livewire::actingAs(usuarioConRol(Roles::JEFATURA))
            ->test(PaginaDelTablero::class)
            ->assertOk()
            ->assertSee('Hasta la asignación')
            ->assertSee('Hasta la llegada')
            ->assertDontSee('Hasta el cierre')
            ->assertDontSee('hora declarada')
            ->html();

        // Dos tablas de espera con dos grupos de columnas cada una.
        expect(substr_count($html, 'scope="colgroup"'))->toBe(4);
    });

    it('encendido, agrega las columnas del cierre y dice que la llegada es declarada', function () {
        Feature::activate(PaginaDelTablero::INTERRUPTOR_AMPLIADO);

        $html = Livewire::actingAs(usuarioConRol(Roles::JEFATURA))
            ->test(PaginaDelTablero::class)
            ->assertOk()
            ->assertSee('Hasta el cierre')
            ->assertSee('30 min')        // mediana al cierre
            ->assertSee('1 h 30 min')    // p90 al cierre
            ->assertSee('hora declarada, no una comprobada con el GPS')
            ->assertSee('uno cancelado no tiene tiempo de cierre')
            ->assertDontSee('Vecina Denunciante')
            ->html();

        // Tres grupos de columnas por tabla, y cada grupo con sus tres columnas.
        expect(substr_count($html, 'scope="colgroup"'))->toBe(6)
            ->and(substr_count($html, '>P90<'))->toBe(6);

        // La última columna sigue alineada: ni su cabecera ni sus celdas llevan `pr-3`
        // (el mismo candado de TableroDeGestionLegibleTest, ahora con tres tramos).
        preg_match_all('/<(?:th|td)\b[^>]*>\s*(?:P90|Menos de \d+ casos|Sin datos|\d[^<]*)\s*<\/(?:th|td)>\s*<\/tr>/u', $html, $ultimas);

        expect($ultimas[0])->not->toBeEmpty();

        foreach ($ultimas[0] as $celda) {
            expect($celda)->not->toMatch('/class="[^"]*\bpr-3\b/');
        }
    });

    it('encendido sigue sin abrirse ni verse en el menú sin el permiso', function (string $rol) {
        Feature::activate(PaginaDelTablero::INTERRUPTOR_AMPLIADO);

        $this->actingAs(usuarioConRol($rol));

        expect(PaginaDelTablero::canAccess())->toBeFalse()
            ->and(PaginaDelTablero::shouldRegisterNavigation())->toBeFalse();
    })->with([Roles::OPERADOR, Roles::PATRULLERO]);
});
```

Verificación:

```
bash "$S/verificar.sh" tablero-de-gestion 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php --filter="la página ampliada"'
bash "$S/verificar.sh" tablero-de-gestion 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TableroDeGestionAmpliadoTest.php tests/Feature/TableroDeGestionTest.php tests/Feature/Panel/TableroDeGestionLegibleTest.php tests/Feature/Panel/DisenoTableroYTendenciasA11yTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/CambiadorDeInterruptoresTest.php'
```

Commit: `feat(tablero): columnas «hasta el cierre» detrás del interruptor tablero-de-gestion-ampliado`

## Tarea 4

**Documentación.** Sin código.

- `CHANGELOG.md`, bajo `[Sin publicar]` → `Agregado`, una entrada: el Tablero de gestión mide el tiempo desde el aviso hasta el cierre (mediana y P90, por franja y por tipo) con el interruptor `tablero-de-gestion-ampliado`, que nace apagado; encendido, la página avisa que la llegada es una hora declarada por la patrulla. Y bajo `Cambiado`: las cifras de espera del tablero se recalculan cada 10 minutos (caché), ya no en cada carga.
- `docs/DESPLIEGUE.md`, sección nueva de segundo nivel al final, titulada «Encender el tablero de gestión ampliado (`tablero-de-gestion-ampliado`)»: sin migraciones ni variables nuevas; `php artisan feature tablero-de-gestion-ampliado encendida` / `apagada` / `por-defecto`; qué cambia en pantalla; que el caché de 10 minutos rige con el interruptor en cualquier estado; que tras el despliegue hay que reconstruir los assets del panel como en cualquier despliegue (la clase `min-w-[60rem]` es nueva); y que antes de encenderlo conviene avisar a Jefatura que la llegada es declarada.
- `docs/PENDIENTE.md:1212`: marcar T2-1 como resuelto con el estilo del archivo (tachado + «**RESUELTO**: caché de 10 minutos en `TableroDeGestion::tiemposEnCache()`»); el cumplimiento mensual sigue sin caché a propósito.
- `docs/superpowers/specs/2026-11-18-tablero-de-gestion-ampliado-design.md`: copiar tal cual el diseño desde `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-tablero-de-gestion.md` (si ese archivo ya no existe, no inventarlo: dejar la tarea sin este punto y decirlo en el informe).

No tocar el manual de Jefatura (`docs/manual/`): sus capturas se regeneran cuando el interruptor se encienda en producción.

Verificación:

```
bash "$S/verificar.sh" tablero-de-gestion 4 --rojo 'grep -q "tablero-de-gestion-ampliado" CHANGELOG.md'
bash "$S/verificar.sh" tablero-de-gestion 4 'grep -q "tablero-de-gestion-ampliado" CHANGELOG.md && grep -q "tablero-de-gestion-ampliado" docs/DESPLIEGUE.md && grep -q "tiemposEnCache" docs/PENDIENTE.md && /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php'
```

Commit: `docs(tablero): interruptor del tablero ampliado, caché y diseño de las etapas siguientes`

## Tarea final

```
bash "$S/verificar.sh" tablero-de-gestion final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" tablero-de-gestion final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" tablero-de-gestion final 'npm run test:js'
bash "$S/verificar.sh" tablero-de-gestion final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" tablero-de-gestion final 'npx tsc --noEmit'
bash "$S/verificar.sh" tablero-de-gestion final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" tablero-de-gestion final './vendor/bin/pint --test'
bash "$S/verificar.sh" tablero-de-gestion final 'red-team-fuzzer .'
bash "$S/verificar.sh" tablero-de-gestion final 'universal-pattern-detector --with-semgrep .'
```

El plan toca sólo una página del panel Filament: no hay specs de Playwright de UI pública ni de consola afectados (ninguno en `e2e/tests` abre el Tablero de gestión).

## Fuera de alcance

- Tiempos **por sector**: no existen sectores en los datos (`calles.sector` está vacía y el incidente no guarda sector). Depende de que la Dirección los defina.
- Tiempos **por turno**: falta decidir si es franja horaria (ya está), jornada o cada salida de patrulla; lo último mide a funcionarios identificables y pide el visto bueno de Jurídica.
- Mapa o tabla de **concentración de incidentes** (etapa 2) e **informe mensual en PDF** (etapa 3): descritos en el diseño, con decisiones abiertas (mapa en el panel o en la sala, quién lo ve, cómo se distribuye el informe, umbral por celda).
- Corregir la capa de calor actual de la sala, que envía coordenadas exactas sin agregación (`DatosDelMapa::calor()`): hallazgo anotado en el diseño, arreglo aparte.
- Llegada comprobada por GPS, hora del toque enviada por el teléfono, y hora de llegada de las patrullas de apoyo: no existen como dato.
- Separar de los tiempos las denuncias de hechos pasados (`cuando = otro`): decisión de César.
- Filtro por días, permisos nuevos de Shield, migraciones, cambios en `InterruptoresAdministrables`, en el Reporte de operación, en Tendencias y en el manual de Jefatura.
- Caché del cumplimiento mensual.

PLAN_LISTO
