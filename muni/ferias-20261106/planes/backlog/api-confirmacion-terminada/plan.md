# Plan: el enlace de confirmación rechaza una feria que ya terminó (P2-2)

Base: `origin/develop` (e23f387, incluye #44). El `origin/main` local está desactualizado.

## Diagnóstico
- `app/Http/Controllers/Ferias/ConfirmacionController.php:133-151`: lee la inscripción y valida estado, plazo y testigo. `:153-170` escribe la confirmación (`estado = 'pendiente'` + número, o lista de espera con cupo). Nunca mira la fecha de la feria; solo `confirmarAntesDe` (`:272-288`) acota la ventana.
- `app/Ferias/FechaFeria.php:119-130`: `FechaFeria::terminada(array $documento, ?CarbonInterface $ahora = null)` compara por **día** en Santiago. Sin `fechaFin` o con una fecha ilegible devuelve `false`, así que los formularios sinFeria sin `fechaFin` quedan fuera solos.
- Precedente: `InscripcionController.php:262-266` aplica la regla sobre `$this->repo->feria($feriaId)` (el documento de la feria, no el espejo).
- `ConfirmacionController.php:115-131`: un formulario sinFeria vinculado confirma en la feria destino (`$feriaId = $destino`). La regla tiene que mirar **esa** feria.
- `ConfirmacionController.php:42-45`: política de «misma página para todos los fallos». Por eso la página propia se muestra **solo después** de validar el testigo, así que no revela nada a quien no tiene el enlace.
- `tests/Feature/Ferias/ConfirmacionControllerTest.php:93-101`: una feria **inactiva** sigue confirmando. La nueva regla no lee `activa`.
- Doble: `tests/Fakes/RepositorioFeriasEnMemoria.php:398-414` (`definirFeria`, `feria()`, `lanzarEnFeria` en `:320`). Vistas: `resources/views/ferias/lista-espera.blade.php` (modelo con `<x-ferias.pagina>`).
- Fechas: en producción `fechaFin` es el mediodía de Chile (`…T15:00:00.000Z`) o un día `YYYY-MM-DD`. Ojo: `T03:00Z` en invierno es el día anterior en Santiago.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es una guarda más en el controlador que reutiliza una regla que ya existe (`FechaFeria::terminada`).

## Tarea 1: guarda de feria terminada y página propia
Archivos:
- `app/Http/Controllers/Ferias/ConfirmacionController.php`: `use App\Ferias\FechaFeria;`. Entre el bloque de validez (`:143-151`) y `$numero = …` (`:153`):
```php
try {
    $feria = $this->repo->feria($feriaId);
} catch (Throwable) {
    $this->registrar('error', $feriaId);

    return $this->enlaceInvalido();
}

if (is_array($feria) && FechaFeria::terminada($feria)) {
    $this->registrar('terminada', $feriaId);

    return $this->pagina('ferias.feria-terminada');
}
```
  Agregar un comentario de por qué va después del testigo y antes de escribir, y actualizar el docblock de clase (`:42-45`): la única página distinta es la de «feria terminada», y solo la ve quien trae el testigo correcto.
- Vista nueva `resources/views/ferias/feria-terminada.blade.php`:
```blade
{{--
    La feria del enlace ya terminó: la inscripción NO se confirma (queda «por
    confirmar» y la purga la retira). Solo la ve quien trae el testigo correcto.
--}}
<x-ferias.pagina titulo="Esta feria ya terminó">
    <p class="caja">
        Tu inscripción no se confirmó porque la feria ya terminó. Revisa las próximas ferias en el sitio de la Municipalidad de Graneros.
    </p>
</x-ferias.pagina>
```

Test (escrito primero, completo): `tests/Feature/Ferias/ConfirmacionFeriaTerminadaTest.php`
```php
<?php

declare(strict_types=1);

// Aceptación api-confirmacion-terminada T1; no modificar sin el arquitecto.

use App\Ferias\Contratos\RepositorioFerias;
use App\Notifications\InscripcionRecibida;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Illuminate\Testing\TestResponse;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

const ID_CONF_TERMINADA = 'cccccccccccccccccccc';
const FORM_CONF_TERMINADA = 'formularioTerminado1';

beforeEach(function () {
    Cache::flush();
    Notification::fake();
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []]];
    app()->instance(RepositorioFerias::class, $this->repo);
    $this->token = str_repeat('c', 40);
});

/**
 * Por confirmar, con el plazo vigente en el momento de llamarla (después de viajar en el tiempo).
 *
 * @return array<string, mixed>
 */
function porConfirmarEnFeriaTerminada(string $token): array
{
    return [
        'nombrePersona' => 'Ana Prueba Soto',
        'email' => 'ana@correo.cl',
        'estado' => 'por_confirmar',
        'tokenHash' => hash('sha256', $token),
        'confirmarAntesDe' => now()->addDay()->toIso8601String(),
    ];
}

function postConfirmacionTerminada(string $feriaId, string $token): TestResponse
{
    return test()->post('/api/v1/inscripciones/confirmar', ['f' => $feriaId, 'i' => ID_CONF_TERMINADA, 't' => $token]);
}

it('no confirma si el último día de la feria ya pasó en Chile: página propia y nada cambia', function (string $fechaFin) {
    $this->travelTo(CarbonImmutable::parse('2026-08-10 00:30', 'America/Santiago'));
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => $fechaFin]);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    $respuesta = postConfirmacionTerminada('f1', $this->token)
        ->assertOk()
        ->assertViewIs('ferias.feria-terminada')
        ->assertSee('Esta feria ya terminó')
        ->assertDontSee('no es válido o venció')
        ->assertHeader('Referrer-Policy', 'no-referrer');

    expect($respuesta->headers->get('Cache-Control'))->toContain('no-store')
        ->and($this->repo->inscripciones['f1'][ID_CONF_TERMINADA]['estado'])->toBe('por_confirmar')
        ->and($this->repo->inscripciones['f1'][ID_CONF_TERMINADA])->not->toHaveKey('numero');

    Notification::assertNotSentOnDemand(InscripcionRecibida::class);
})->with(['día' => '2026-08-09', 'mediodía UTC' => '2026-08-09T15:00:00.000Z']);

it('el último día de la feria todavía confirma', function () {
    $this->travelTo(CarbonImmutable::parse('2026-08-09 23:59', 'America/Santiago'));
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => '2026-08-09']);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', $this->token)->assertOk()->assertViewIs('ferias.confirmada');

    expect($this->repo->inscripciones['f1'][ID_CONF_TERMINADA]['estado'])->toBe('pendiente');
});

it('con cupo, una feria terminada no cobra un lugar ni deja en lista de espera', function () {
    $this->travelTo(CarbonImmutable::parse('2026-08-10 00:30', 'America/Santiago'));
    $this->repo->espejos['f1']['maxInscripciones'] = 5;
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => '2026-08-09']);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', $this->token)->assertOk()->assertViewIs('ferias.feria-terminada');

    expect($this->repo->contadorDeInscripciones('f1'))->toBe(0)
        ->and($this->repo->inscripciones['f1'][ID_CONF_TERMINADA]['estado'])->toBe('por_confirmar');
});

it('un formulario sin feria, sin fecha de fin, sigue confirmando', function () {
    $this->travelTo(CarbonImmutable::parse('2030-01-01 12:00', 'America/Santiago'));
    $this->repo->espejos[FORM_CONF_TERMINADA] = ['nombre' => 'Formulario', 'abierta' => true, 'sinFeria' => true];
    $this->repo->inscripciones[FORM_CONF_TERMINADA][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada(FORM_CONF_TERMINADA, $this->token)->assertOk()->assertViewIs('ferias.confirmada');

    expect($this->repo->inscripciones[FORM_CONF_TERMINADA][ID_CONF_TERMINADA]['estado'])->toBe('pendiente');
});

it('un formulario vinculado a una feria que ya terminó no confirma la copia del destino', function () {
    $this->travelTo(CarbonImmutable::parse('2026-08-10 00:30', 'America/Santiago'));
    $this->repo->espejos[FORM_CONF_TERMINADA] = ['nombre' => 'Formulario', 'abierta' => false, 'sinFeria' => true, 'vinculadoA' => 'feria-destino'];
    $this->repo->definirFeria('feria-destino', ['activa' => true, 'fechaFin' => '2026-08-09']);
    $this->repo->inscripciones[FORM_CONF_TERMINADA][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);
    $this->repo->inscripciones['feria-destino'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada(FORM_CONF_TERMINADA, $this->token)->assertOk()->assertViewIs('ferias.feria-terminada');

    expect($this->repo->inscripciones['feria-destino'][ID_CONF_TERMINADA]['estado'])->toBe('por_confirmar');
    Notification::assertNotSentOnDemand(InscripcionRecibida::class);
});

it('con un testigo equivocado la página sigue siendo la genérica, aunque la feria haya terminado', function () {
    $this->travelTo(CarbonImmutable::parse('2026-08-10 00:30', 'America/Santiago'));
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => '2026-08-09']);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', str_repeat('d', 40))->assertOk()->assertViewIs('ferias.enlace-invalido');
});

it('si la feria no se puede leer, la página es la genérica y nada cambia', function () {
    $this->repo->definirFeria('f1', ['activa' => true]);
    $this->repo->lanzarEnFeria = true;
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', $this->token)->assertOk()->assertViewIs('ferias.enlace-invalido');

    expect($this->repo->inscripciones['f1'][ID_CONF_TERMINADA]['estado'])->toBe('por_confirmar');
    Notification::assertNotSentOnDemand(InscripcionRecibida::class);
});

it('una fecha de fin que no se puede leer no bloquea la confirmación', function () {
    $this->travelTo(CarbonImmutable::parse('2030-01-01 12:00', 'America/Santiago'));
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => 'pronto']);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', $this->token)->assertOk()->assertViewIs('ferias.confirmada');
});

it('el registro del rechazo por feria terminada no lleva datos de nadie', function () {
    Log::spy();
    $this->travelTo(CarbonImmutable::parse('2026-08-10 00:30', 'America/Santiago'));
    $this->repo->definirFeria('f1', ['activa' => true, 'fechaFin' => '2026-08-09']);
    $this->repo->inscripciones['f1'][ID_CONF_TERMINADA] = porConfirmarEnFeriaTerminada($this->token);

    postConfirmacionTerminada('f1', $this->token)->assertOk();

    Log::shouldHaveReceived('info')
        ->withArgs(fn (string $mensaje, array $contexto): bool => $mensaje === 'ferias.confirmacion'
            && $contexto === ['feria' => 'f1', 'resultado' => 'terminada'])
        ->once();
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-confirmacion-terminada 1 --rojo 'php vendor/bin/pest tests/Feature/Ferias/ConfirmacionFeriaTerminadaTest.php'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-confirmacion-terminada 1 'php vendor/bin/pest tests/Feature/Ferias/ConfirmacionFeriaTerminadaTest.php tests/Feature/Ferias/ConfirmacionControllerTest.php tests/Feature/Ferias/FormularioSinFeriaConfirmacionTest.php tests/Feature/Ferias/PaginaDeConfirmacionTest.php tests/Feature/Ferias/DobleOptInTest.php tests/Feature/Ferias/CupoInscripcionesApiTest.php'`

Criterios de aceptación:
- Una feria terminada no pasa la inscripción a `pendiente`, no le pone número, no cobra cupo y no manda correo.
- Las ferias inactivas no terminadas siguen confirmando (`ConfirmacionControllerTest.php:93`).
- El registro lleva solo `feria` y `resultado`.
- `mostrar()` (GET) no cambia.

## Tarea final
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-confirmacion-terminada final 'php vendor/bin/pest tests/Feature/Ferias tests/Unit/Ferias'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-confirmacion-terminada final 'vendor/bin/pint --test app/Http/Controllers/Ferias/ConfirmacionController.php tests/Feature/Ferias/ConfirmacionFeriaTerminadaTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-confirmacion-terminada final 'php vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Http/Controllers/Ferias/ConfirmacionController.php'`

## Fuera de alcance
- Usar el `fechaFin` del espejo cuando no hay documento de la feria (un formulario sinFeria sin vincular no tiene fecha de fin).
- Purgar antes de tiempo las inscripciones «por confirmar» de una feria terminada (la purga actual ya las retira al vencer `confirmarAntesDe`).
- El GET de la página de confirmación y el guion `public/js/confirmar-inscripcion.js`.
- Riesgo que viene de antes y no se corrige aquí: `VoucherCorreoTest.php:48` fija `fechaFin` 2026-12-09 sin viajar en el tiempo; después de esa fecha la regla de #44 (y ahora esta) puede ponerlo en rojo. Conviene un ítem aparte para fijar el reloj en esos tests.
- La carrera entre confirmar y vincular (P2-16).

PLAN_LISTO
