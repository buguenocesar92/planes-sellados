# Plan sm-filament: acciones Filament 5 generadas desde una máquina `hefesto.statemachine/v1`

Worktree: `/home/cesar/ai-worktrees/hefesto-sm-filament`, rama `feature/sm-filament` (HEAD `656b8ac`, desde
`feature/cierres-aceleracion`). Todos los comandos se corren desde la raíz del worktree. Antes de empezar:

- Si falta `vendor/`: `composer install --no-interaction --no-scripts`.
- **No crear `.env`** (corrección del arquitecto): la protección de archivos de entorno lo impide a propósito. Sin
  él, cada test que arranca la aplicación emite un warning de PHPUnit (`file_get_contents(.env)`), igual que el resto
  de los tests del repo en un worktree. Ese warning es de entorno, no cambia el código de salida y **se acepta** como
  evidencia válida: «N warnings, M passed» con salida 0 cumple. Cualquier otro warning sí es un defecto.
- No se necesita Docker ni base de datos: los tests usan SQLite en memoria (`pdo_sqlite` del PHP del host).

Contrato: `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md` (incluida la «Enmienda 1»). Este carril es
el «botones Filament generados … se hacen después, consumiendo este contrato» que el spec dejó fuera (líneas 26-27):
**no crea ninguna pantalla** (sin v0), solo la fábrica de acciones, su test y su documentación. No se toca el spec ni
`schemas/statemachine/fixtures/` (se LEE `remate_cierre.machine.json`).

Todo el código de este plan se escribió y se ejecutó en una copia aislada del mismo commit (rojo y verde de cada tarea,
suite completa del paquete 988 verdes, PHPStan 8 y Pint limpios, los dos escáneres con salida 0). Los bloques de código
son exactos: copiarlos tal cual.

## Diagnóstico

- **Dónde va la clase (decisión del arquitecto).** `hefesto/php` no está instalado en el scaffold ni viaja a los
  proyectos generados: `composer.json` de la raíz no lo requiere, `generador/Operaciones/Exclusiones.php:114` excluye
  `/packages` y `tests/Generador/PaqueteDelNucleoNoViajaTest.php` lo prohíbe. Una clase en `app/Filament/` que use
  `Hefesto\StateMachine\*` rompería el PHPStan de `app` acá y en cada proyecto generado. Por eso la fábrica va DENTRO
  del paquete: `packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php`, namespace
  `Hefesto\StateMachine\Filament` (lo cubre el PSR-4 existente `Hefesto\StateMachine\` → `src/StateMachine/`), con
  `filament/filament` en `suggest` (mismo trato que `fakerphp/faker`: `packages/hefesto-php/composer.json:26-28`).
- `packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:30` (`canTransition`, pura) y `:48`
  (`transition`, atómica, lanza `TransitionDenied`): es la única API del modelo que usa la fábrica. El trait no tiene
  interfaz: la fábrica comprueba el trait con `class_uses_recursive` y llama a los métodos tras `method_exists`
  (PHPStan 8 no deja llamar métodos de un trait sobre `Model`).
- `packages/hefesto-php/src/StateMachine/TransitionValidator.php:26-45`: el orden de rechazo es `invalid_from` (:27),
  `role_denied` (:31), `step_up_required` (:35), `reason_required` (:39), `guard_failed` (:44). Como el step-up y el
  motivo se comprueban ANTES que el guard, «visible salvo por motivo o step-up» no se puede leer del código de rechazo:
  hay que sondear con un contexto que ya los cumple (`mfaFresh: true` y un motivo de relleno de 16 caracteres) y mirar
  solo `ok`. El motivo se mide con `trim()` + `mb_strlen` ≥ 10 (:54): el formulario valida con la misma medida.
- `packages/hefesto-php/src/StateMachine/Machine.php:43` (`$transitions`, por nombre y en el orden del archivo) y `:99`
  (`isFinal`).
- `packages/hefesto-php/README.md:57`: «`TransitionContext` lo arma la aplicación … nunca desde la request». La fábrica
  recibe un `Closure(Model): TransitionContext` y no lee petición ni sesión.
- API de Filament verificada en `vendor/` (filament v5.11.0, livewire v4.4.8):
  - `Action::visible()/disabled()/tooltip()/schema()/requiresConfirmation()/modalHeading()/modalDescription()/
    modalSubmitActionLabel()/record()/call()` (`vendor/filament/actions/src/Concerns/*`, `Action.php:677`).
  - Una acción oculta o deshabilitada **no monta ni ejecuta**: `vendor/filament/actions/src/Concerns/
    InteractsWithActions.php:263` (mount) y `:390` (call). `isDisabled()` incluye `isHidden()` (`CanBeDisabled.php:18`).
    Consecuencia: si la transición deja de ser posible entre abrir el modal y confirmar, Filament no hace nada (ni
    aviso); el aviso de `TransitionDenied` solo se alcanza en la carrera validar→guardar. Se documenta, no se rodea.
  - Un botón deshabilitado CON tooltip se dibuja con `aria-disabled="true"` y sin el atributo `disabled`
    (`vendor/filament/support/resources/views/components/button/index.blade.php:128-131`): recibe foco y el tooltip
    aparece también con teclado. Por eso el tooltip sirve como explicación accesible.
  - El modal de acción trae `aria-modal="true"`, `x-trap` (foco atrapado), cierre con `Esc`, `label for`, y el error
    del campo en `<p id="…-error">` enlazado con `aria-describedby` y `aria-invalid="true"` (comprobado volcando el
    HTML del modal). `Textarea::autofocus()/required()/rule()/validationMessages()` existen
    (`vendor/filament/forms/src/Components/Concerns/`).
  - Helpers de test: `callAction`, `mountAction`, `callMountedAction`, `fillForm`, `assertActionVisible/Hidden/
    Enabled/Disabled/Mounted/NotMounted`, `assertHasActionErrors`, `assertMountedActionModalSee/SeeHtml`,
    `assertNotified` (`vendor/filament/actions/src/Testing/TestsActions.php`). El HTML del modal llega como parcial
    de Livewire: `assertSee` NO lo ve, hay que usar `assertMountedActionModalSee*`. Tras una acción que termina,
    `assertHasNoActionErrors()` lanza `TypeError` (ya no hay esquema montado): se usa `assertActionNotMounted()`.
  - `{{ $action }}` dibuja también las acciones ocultas (como botón deshabilitado): quien las dibuja a mano filtra con
    `isVisible()`; `getHeaderActions()` y `recordActions()` ya lo hacen.
- Tests: `packages/hefesto-php/tests/Pest.php:10-31` solo registra el PSR-4 (los tests actuales no arrancan Laravel).
  Las acciones se prueban montadas en Livewire, así que el directorio `tests/StateMachine/Filament` se ata a
  `Tests\TestCase` del scaffold (arranca la aplicación con Filament; verificado: arranca sin base de datos). El modelo
  de prueba es el fixture existente `tests/StateMachine/Fixtures/RemateDePrueba.php` sobre la máquina canónica
  `schemas/statemachine/fixtures/remate_cierre.machine.json` (publicar: guard + roles; agotar y vencer: finales;
  cancelar: final + step-up + motivo). No se tocan migraciones: la tabla `remates` se crea en una conexión SQLite en
  memoria que el test pone como conexión por omisión.
- `packages/hefesto-php/phpstan.neon` analiza `src`, `config` y `tests/StateMachine/Fixtures` con el `vendor/` de la
  raíz (que trae Filament): el anfitrión Livewire de prueba va en `Fixtures/` y queda analizado a nivel 8.
- CI: `.github/workflows/ci.yml:157-163` ya corre la suite y el PHPStan del paquete; no hay que tocar workflows.

## Patrones de diseño (Refactoring Guru)

**No.** Es una fábrica estática de un solo archivo. `universal-pattern-detector` deja dos avisos BAJO (salida 0) que no
se siguen: (1) Strategy para el `match` de `message()` (6 ramas): es una tabla de traducción exhaustiva sobre el enum
cerrado `TransitionErrorCode` del contrato; con Strategy serían seis clases para seis textos, y el `match` sin `default`
ya obliga a traducir un código nuevo (PHPStan lo marca). (2) Parameter Object para `run()` (6 parámetros): es un
método privado con un único llamador; un DTO solo movería los seis valores de sitio. Menos de 3 casos reales de
variación en ambos.

## Tarea 1: fábrica de acciones con visibilidad, step-up, ejecución y avisos

Archivos:
- crear `packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php`
- crear `packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php`
- crear `packages/hefesto-php/tests/StateMachine/Fixtures/AnfitrionDeAcciones.php`
- modificar `packages/hefesto-php/tests/Pest.php`, `packages/hefesto-php/tests/EsqueletoTest.php`,
  `packages/hefesto-php/composer.json`

Contratos:
- `StateMachineActions::for(string $modelClass, Closure $contextResolver): array` → `list<Filament\Actions\Action>`,
  una por transición, en el orden de la máquina. `$contextResolver` es `Closure(Model): TransitionContext`. Un modelo
  que no extiende `Model` o no usa `HasDeclarativeStateMachine` lanza `InvalidArgumentException` con mensaje
  `state_machine_model_required`.
- Nombre de la acción: `StateMachineActions::NAME_PREFIX` (`transition_`) + nombre de la transición;
  `StateMachineActions::actionName('cancelar')` → `transition_cancelar`. Etiqueta: `ucfirst(str_replace('_', ' ', $name))`.
- `visible()`: el registro es del modelo Y `canTransition($name, new TransitionContext($roles, mfaFresh: true,
  reason: 'visibility-probe'))->ok`. Sin registro (o registro de otro tipo): oculta.
- `requiresStepUpMfa`: `disabled()` cuando el resolver dice `mfaFresh = false`, con `tooltip()` = el mensaje de
  step-up; con `mfaFresh = true`, habilitada y sin tooltip.
- Al ejecutar: resuelve el contexto DE NUEVO, toma `$data['reason']` (recortado; `null` si no es texto), llama
  `$record->transition()`. Éxito → `Notification` `success` con título `«{Etiqueta}» se aplicó correctamente`.
  `TransitionDenied` → `Notification` `danger` con título `No se pudo aplicar «{Etiqueta}»` y cuerpo
  `StateMachineActions::message($code)`. Otras excepciones (`state_machine_not_saved`) no se capturan.
- `StateMachineActions::message(?TransitionErrorCode): string`: un texto en español distinto por código, sin el código
  crudo; `null` = el de `unknown_transition`.
- La clase no contiene `request(`, `Request`, `$_` ni `session(`.

### 1.1 Tests primero

`packages/hefesto-php/composer.json` NO se toca todavía. Añadir al final del primer `it(...)` de
`packages/hefesto-php/tests/EsqueletoTest.php` (justo después de la línea
`->and($composer['suggest'])->toHaveKey('fakerphp/faker');`, antes del `});` que cierra ese test):

```php

    // Filament es opcional: solo lo usa Hefesto\StateMachine\Filament y lo pone el sistema que tiene panel.
    expect($composer['require'])->not->toHaveKey('filament/filament')
        ->and($composer['require-dev'])->not->toHaveKey('filament/filament')
        ->and($composer['suggest'])->toHaveKey('filament/filament');
```

`packages/hefesto-php/tests/Pest.php`: añadir `use Tests\TestCase;` tras `declare(strict_types=1);` (con una línea en
blanco antes y otra después) y, al final del archivo:

```php

// Las acciones Filament se prueban montadas en Livewire: hace falta una aplicación
// con Filament registrado, y dentro del monorepo esa es la del scaffold.
pest()->extend(TestCase::class)->in('StateMachine/Filament');
```

Crear `packages/hefesto-php/tests/StateMachine/Fixtures/AnfitrionDeAcciones.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\StateMachine\Fixtures;

use Filament\Actions\Action;
use Filament\Actions\Concerns\InteractsWithActions;
use Filament\Actions\Contracts\HasActions;
use Filament\Schemas\Concerns\InteractsWithSchemas;
use Filament\Schemas\Contracts\HasSchemas;
use Hefesto\StateMachine\Filament\StateMachineActions;
use Hefesto\StateMachine\TransitionContext;
use Livewire\Attributes\Locked;
use Livewire\Component;

/**
 * Componente Livewire mínimo que hospeda las acciones de un remate, como lo haría
 * una página de recurso. El contexto sale de estáticos que fija cada test: hace
 * de «usuario autenticado» sin leer nada de la request.
 */
final class AnfitrionDeAcciones extends Component implements HasActions, HasSchemas
{
    use InteractsWithActions;
    use InteractsWithSchemas;

    /** @var list<string> */
    public static array $roles = [];

    public static bool $mfaFresh = false;

    #[Locked]
    public int $remateId;

    /** @var list<Action> */
    protected array $acciones = [];

    public function mount(int $remateId): void
    {
        $this->remateId = $remateId;
    }

    public function boot(): void
    {
        $this->acciones = StateMachineActions::for(
            RemateDePrueba::class,
            static fn (): TransitionContext => new TransitionContext(self::$roles, self::$mfaFresh),
        );

        foreach ($this->acciones as $accion) {
            $this->cacheAction($accion->record(fn (): RemateDePrueba => RemateDePrueba::query()->findOrFail($this->remateId)));
        }
    }

    /** @return list<Action> */
    public function acciones(): array
    {
        return $this->acciones;
    }

    public function render(): string
    {
        return <<<'BLADE'
        <div>
            @foreach ($this->acciones() as $accion)
                @if ($accion->isVisible())
                    {{ $accion }}
                @endif
            @endforeach

            <x-filament-actions::modals />
        </div>
        BLADE;
    }
}
```

Crear `packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Filament\Actions\Action;
use Filament\Notifications\Notification;
use Hefesto\Php\Tests\StateMachine\Fixtures\AnfitrionDeAcciones;
use Hefesto\Php\Tests\StateMachine\Fixtures\RemateDePrueba;
use Hefesto\StateMachine\Filament\StateMachineActions;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Livewire\Features\SupportTesting\Testable;
use Livewire\Livewire;

/** Conexión SQLite en memoria propia del test: no toca la base ni las migraciones de la aplicación. */
const CONEXION_DE_PRUEBA = 'sm_filament_test';

beforeEach(function () {
    config([
        'app.key' => 'base64:'.base64_encode(random_bytes(32)),
        'database.connections.'.CONEXION_DE_PRUEBA => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => ''],
        'database.default' => CONEXION_DE_PRUEBA,
    ]);

    Schema::connection(CONEXION_DE_PRUEBA)->create('remates', function (Blueprint $tabla): void {
        $tabla->id();
        $tabla->string('estado');
        $tabla->integer('stock')->default(0);
        $tabla->integer('precio_clp')->default(0);
        $tabla->string('canal')->nullable();
        $tabla->string('vencido_en')->nullable();
    });

    AnfitrionDeAcciones::$roles = [];
    AnfitrionDeAcciones::$mfaFresh = false;
});

afterEach(function () {
    DB::purge(CONEXION_DE_PRUEBA);
});

/**
 * @param  array<string, mixed>  $atributos
 */
function remate(array $atributos = []): RemateDePrueba
{
    return RemateDePrueba::query()->create($atributos + ['estado' => 'borrador', 'stock' => 5, 'precio_clp' => 15000, 'canal' => 'online']);
}

/**
 * @param  list<string>  $roles
 */
function anfitrion(RemateDePrueba $remate, array $roles, bool $mfaFresh = false): Testable
{
    AnfitrionDeAcciones::$roles = $roles;
    AnfitrionDeAcciones::$mfaFresh = $mfaFresh;

    return Livewire::test(AnfitrionDeAcciones::class, ['remateId' => $remate->id]);
}

function accion(string $transicion): string
{
    return StateMachineActions::actionName($transicion);
}

it('genera una acción por transición, en el orden de la máquina y con etiqueta legible', function () {
    $acciones = StateMachineActions::for(RemateDePrueba::class, static fn (): TransitionContext => new TransitionContext);

    expect(array_map(static fn (Action $a): ?string => $a->getName(), $acciones))
        ->toBe(['transition_publicar', 'transition_agotar', 'transition_vencer', 'transition_cancelar'])
        ->and(array_map(static fn (Action $a): mixed => $a->getLabel(), $acciones))
        ->toBe(['Publicar', 'Agotar', 'Vencer', 'Cancelar']);
});

it('rechaza un modelo que no usa HasDeclarativeStateMachine', function () {
    StateMachineActions::for(User::class, static fn (): TransitionContext => new TransitionContext);
})->throws(InvalidArgumentException::class, 'state_machine_model_required');

it('muestra solo las transiciones posibles desde el estado actual, con el rol del usuario y el guard cumplido', function () {
    // Borrador, operador: puede publicar; cancelar es de admin; agotar y vencer salen de «activo».
    anfitrion(remate(), ['operador'])
        ->assertActionVisible(accion('publicar'))
        ->assertActionHidden(accion('cancelar'))
        ->assertActionHidden(accion('agotar'))
        ->assertActionHidden(accion('vencer'));

    // Guard que falla (sin stock): publicar no se ofrece.
    anfitrion(remate(['stock' => 0]), ['operador'])
        ->assertActionHidden(accion('publicar'));

    // Sin ningún rol: nada que exija rol se ofrece.
    anfitrion(remate(), [])
        ->assertActionHidden(accion('publicar'))
        ->assertActionHidden(accion('cancelar'));
});

it('una transición que solo espera motivo o step-up sigue visible', function () {
    // cancelar exige motivo y MFA reciente: sin ninguno de los dos, se ve igual.
    anfitrion(remate(), ['admin'], mfaFresh: false)
        ->assertActionVisible(accion('cancelar'));
});

it('sin MFA reciente la acción con step-up queda deshabilitada, explica por qué y no se ejecuta', function () {
    $remate = remate();

    $componente = anfitrion($remate, ['admin'], mfaFresh: false)
        ->assertActionDisabled(accion('cancelar'))
        ->assertSeeHtml('aria-disabled="true"')
        ->assertSee('Requiere una verificación reciente de tu segundo factor (MFA)');

    // Aunque el cliente fuerce la llamada, la acción deshabilitada no monta ni ejecuta.
    $componente
        ->call('mountAction', accion('cancelar'))
        ->assertActionNotMounted();

    expect($remate->refresh()->estado)->toBe('borrador');
});

it('con MFA reciente la acción con step-up queda habilitada y sin tooltip', function () {
    anfitrion(remate(), ['admin'], mfaFresh: true)
        ->assertActionEnabled(accion('cancelar'))
        ->assertDontSee('Requiere una verificación reciente');
});

it('una transición sin motivo ni confirmación se aplica directo', function () {
    $remate = remate();

    anfitrion($remate, ['operador'])
        ->callAction(accion('publicar'))
        ->assertNotified(Notification::make()->title('«Publicar» se aplicó correctamente')->success());

    expect($remate->refresh()->estado)->toBe('activo');
});

/**
 * Ejecuta el cierre de la acción sin pasar por las compuertas de Filament
 * (visible/disabled): es lo que quedaría si alguien las quitara o las saltara.
 *
 * @param  list<string>  $roles
 * @param  array<string, mixed>  $data
 */
function forzar(string $transicion, RemateDePrueba $remate, array $roles, bool $mfaFresh, array $data = []): void
{
    $acciones = StateMachineActions::for(RemateDePrueba::class, static fn (): TransitionContext => new TransitionContext($roles, $mfaFresh));

    foreach ($acciones as $a) {
        if ($a->getName() === accion($transicion)) {
            $a->record($remate)->call(['data' => $data]);

            return;
        }
    }

    throw new LogicException("sin acción para {$transicion}");
}

it('aunque se salten las compuertas del botón, el modelo rechaza y el aviso traduce el código', function (string $transicion, array $atributos, array $roles, bool $mfaFresh, array $data, TransitionErrorCode $codigo) {
    $remate = remate($atributos);
    $estado = $remate->estado;

    forzar($transicion, $remate, $roles, $mfaFresh, $data);

    Notification::assertNotified(
        Notification::make()
            ->title('No se pudo aplicar «'.ucfirst($transicion).'»')
            ->body(StateMachineActions::message($codigo))
            ->danger(),
    );

    expect($remate->refresh()->estado)->toBe($estado);
})->with([
    'estado de origen equivocado' => ['agotar', ['estado' => 'borrador', 'stock' => 0], [], false, [], TransitionErrorCode::InvalidFrom],
    'rol ajeno' => ['cancelar', [], ['operador'], true, ['reason' => 'Lote dañado en bodega'], TransitionErrorCode::RoleDenied],
    'sin MFA reciente' => ['cancelar', [], ['admin'], false, ['reason' => 'Lote dañado en bodega'], TransitionErrorCode::StepUpRequired],
    'motivo corto' => ['cancelar', [], ['admin'], true, ['reason' => '   corto   '], TransitionErrorCode::ReasonRequired],
    'sin motivo' => ['cancelar', [], ['admin'], true, [], TransitionErrorCode::ReasonRequired],
    'guard que falla' => ['publicar', ['stock' => 0], ['operador'], false, [], TransitionErrorCode::GuardFailed],
]);

it('si otra petición cambió el estado después de cargar el registro, avisa del conflicto y no pisa el cambio', function () {
    $remate = remate(['estado' => 'activo', 'stock' => 0]);

    // El registro en memoria sigue «activo»; en la base ya está «vencido».
    RemateDePrueba::query()->whereKey($remate->id)->update(['estado' => 'vencido']);

    forzar('agotar', $remate, [], false);

    Notification::assertNotified(
        Notification::make()
            ->title('No se pudo aplicar «Agotar»')
            ->body('El registro ya no está en un estado que permita esta acción. Recarga la página y vuelve a intentarlo.')
            ->danger(),
    );

    expect($remate->refresh()->estado)->toBe('vencido');
});

it('traduce cada código de rechazo del contrato a un mensaje en español', function () {
    $mensajes = array_map(StateMachineActions::message(...), TransitionErrorCode::cases());

    expect($mensajes)->each->toBeString()->not->toBeEmpty()
        ->and(count(array_unique($mensajes)))->toBe(count(TransitionErrorCode::cases()))
        ->and(StateMachineActions::message(null))->toBe(StateMachineActions::message(TransitionErrorCode::UnknownTransition));

    foreach (TransitionErrorCode::cases() as $codigo) {
        // El código crudo del contrato nunca llega a la pantalla.
        expect(StateMachineActions::message($codigo))->not->toContain($codigo->value);
    }
});

it('el contexto sale del resolver de la aplicación, nunca de la request', function () {
    $remate = remate();

    // Un cliente que mande roles y mfaFresh por la request no gana nada.
    request()->merge(['roles' => ['admin'], 'mfaFresh' => true]);

    anfitrion($remate, ['operador'], mfaFresh: false)
        ->assertActionHidden(accion('cancelar'))
        ->call('mountAction', accion('cancelar'), ['roles' => ['admin'], 'mfaFresh' => true])
        ->assertActionNotMounted();

    expect($remate->refresh()->estado)->toBe('borrador');

    $fuente = (string) file_get_contents(dirname(__DIR__, 3).'/src/StateMachine/Filament/StateMachineActions.php');

    expect($fuente)->not->toContain('request(')
        ->not->toContain('Request')
        ->not->toContain('$_')
        ->not->toContain('session(');
});
```

Rojo (registrarlo ANTES de escribir la clase):

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 1 --rojo './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php packages/hefesto-php/tests/EsqueletoTest.php'`

Esperado: salida ≠ 0; `Class "Hefesto\StateMachine\Filament\StateMachineActions" not found` en los 16 tests del
archivo nuevo y 1 fallo en `EsqueletoTest` (falta `filament/filament` en `suggest`).

### 1.2 Implementación

`packages/hefesto-php/composer.json`, bloque `suggest` (queda así; ojo con la coma tras la primera entrada):

```json
    "suggest": {
        "fakerphp/faker": "Requerido por Hefesto\\Testing\\Faker\\ChileProvider (datos de prueba chilenos deterministas).",
        "filament/filament": "Requerido por Hefesto\\StateMachine\\Filament\\StateMachineActions (acciones de panel generadas desde la máquina de estados); probado con ^5.10.1."
    },
```

Crear `packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\StateMachine\Filament;

use Closure;
use Filament\Actions\Action;
use Filament\Notifications\Notification;
use Hefesto\StateMachine\HasDeclarativeStateMachine;
use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\Transition;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionDenied;
use Hefesto\StateMachine\TransitionErrorCode;
use Hefesto\StateMachine\TransitionResult;
use Illuminate\Database\Eloquent\Model;
use InvalidArgumentException;

/**
 * Una `Filament\Actions\Action` por transición de la máquina `hefesto.statemachine/v1`
 * de un modelo que usa `HasDeclarativeStateMachine`.
 *
 * La acción solo dibuja y delega: quien decide es `transition()` del modelo, con el
 * contexto que arma la aplicación en `$contextResolver`. Ni los roles ni el MFA se
 * leen del formulario o de la petición; del modal solo sale el motivo.
 *
 * Filament es opcional para el paquete (`suggest`): esta clase solo se carga en un
 * sistema que tiene panel.
 */
final class StateMachineActions
{
    /** Prefijo del nombre de cada acción: evita chocar con `edit`, `delete` o `view` de la página. */
    public const string NAME_PREFIX = 'transition_';

    /** Igual que `TransitionValidator`: caracteres tras `trim()`. */
    public const int REASON_MIN_CHARS = 10;

    private const string REASON_FIELD = 'reason';

    /** Motivo de relleno para sondear la visibilidad: nunca se guarda ni se muestra. */
    private const string PROBE_REASON = 'visibility-probe';

    private const string REASON_MESSAGE = 'Escribe un motivo de al menos 10 caracteres.';

    private const string STEP_UP_MESSAGE = 'Requiere una verificación reciente de tu segundo factor (MFA). Verifica tu identidad y vuelve a intentarlo.';

    /**
     * @param  class-string<Model>  $modelClass  modelo que usa `HasDeclarativeStateMachine`
     * @param  Closure(Model): TransitionContext  $contextResolver  roles y `mfaFresh` del usuario autenticado, armados por la aplicación
     * @return list<Action>
     *
     * @throws InvalidArgumentException si el modelo no usa el trait (`state_machine_model_required`)
     */
    public static function for(string $modelClass, Closure $contextResolver): array
    {
        $machine = self::machineOf($modelClass);
        $actions = [];

        foreach ($machine->transitions as $transition) {
            $actions[] = self::actionFor($modelClass, $machine, $transition, $contextResolver);
        }

        return $actions;
    }

    public static function actionName(string $transition): string
    {
        return self::NAME_PREFIX.$transition;
    }

    /** El código de rechazo del contrato, en español y sin datos del registro. */
    public static function message(?TransitionErrorCode $code): string
    {
        return match ($code) {
            TransitionErrorCode::InvalidFrom => 'El registro ya no está en un estado que permita esta acción. Recarga la página y vuelve a intentarlo.',
            TransitionErrorCode::RoleDenied => 'Tu rol no permite realizar esta acción.',
            TransitionErrorCode::StepUpRequired => self::STEP_UP_MESSAGE,
            TransitionErrorCode::ReasonRequired => self::REASON_MESSAGE,
            TransitionErrorCode::GuardFailed => 'El registro no cumple las condiciones para esta acción.',
            TransitionErrorCode::UnknownTransition, null => 'Esta acción no existe para este registro.',
        };
    }

    /**
     * @param  class-string<Model>  $modelClass
     * @param  Closure(Model): TransitionContext  $contextResolver
     */
    private static function actionFor(string $modelClass, Machine $machine, Transition $transition, Closure $contextResolver): Action
    {
        $name = $transition->name;
        $label = ucfirst(str_replace('_', ' ', $name));

        $action = Action::make(self::actionName($name))
            ->label($label)
            ->visible(static fn (Action $action): bool => self::isOffered($action, $modelClass, $name, $contextResolver))
            ->action(static function (Action $action, array $data) use ($modelClass, $name, $label, $contextResolver): void {
                self::run($action, $data, $modelClass, $name, $label, $contextResolver);
            });

        if ($transition->requiresStepUpMfa) {
            self::explainStepUp($action, $modelClass, $contextResolver);
        }

        return $action;
    }

    /**
     * ¿Pasaría la transición si el motivo y el step-up estuvieran en regla? Lo demás
     * (estado de origen, rol, guard) no lo arregla el usuario desde el botón.
     *
     * @param  class-string<Model>  $modelClass
     * @param  Closure(Model): TransitionContext  $contextResolver
     */
    private static function isOffered(Action $action, string $modelClass, string $name, Closure $contextResolver): bool
    {
        $record = self::recordOf($action, $modelClass);

        if ($record === null) {
            return false;
        }

        $probe = new TransitionContext($contextResolver($record)->roles, mfaFresh: true, reason: self::PROBE_REASON);
        $result = method_exists($record, 'canTransition') ? $record->canTransition($name, $probe) : null;

        return $result instanceof TransitionResult && $result->ok;
    }

    /**
     * Aplica la transición y avisa del resultado. El contexto se arma de nuevo acá:
     * lo que valía al dibujar el botón (rol, MFA reciente) puede haber cambiado.
     *
     * @param  array<array-key, mixed>  $data
     * @param  class-string<Model>  $modelClass
     * @param  Closure(Model): TransitionContext  $contextResolver
     */
    private static function run(Action $action, array $data, string $modelClass, string $name, string $label, Closure $contextResolver): void
    {
        $record = self::recordOf($action, $modelClass);

        if ($record === null || ! method_exists($record, 'transition')) {
            self::notifyDenied($label, TransitionErrorCode::UnknownTransition);

            return;
        }

        $resolved = $contextResolver($record);
        $reason = $data[self::REASON_FIELD] ?? null;
        $context = new TransitionContext($resolved->roles, $resolved->mfaFresh, is_string($reason) ? trim($reason) : null);

        try {
            $record->transition($name, $context);
        } catch (TransitionDenied $denied) {
            self::notifyDenied($label, $denied->result->code);

            return;
        }

        Notification::make()
            ->title("«{$label}» se aplicó correctamente")
            ->success()
            ->send();
    }

    /**
     * Sin MFA reciente la acción queda deshabilitada y dice por qué. Filament la
     * dibuja con `aria-disabled` (no `disabled`), así que recibe foco y el tooltip
     * también aparece con teclado.
     *
     * @param  class-string<Model>  $modelClass
     * @param  Closure(Model): TransitionContext  $contextResolver
     */
    private static function explainStepUp(Action $action, string $modelClass, Closure $contextResolver): void
    {
        $needsStepUp = static function (Action $action) use ($modelClass, $contextResolver): bool {
            $record = self::recordOf($action, $modelClass);

            return $record !== null && ! $contextResolver($record)->mfaFresh;
        };

        $action
            ->disabled($needsStepUp)
            ->tooltip(static fn (Action $action): ?string => $needsStepUp($action) ? self::STEP_UP_MESSAGE : null);
    }

    private static function notifyDenied(string $label, ?TransitionErrorCode $code): void
    {
        Notification::make()
            ->title("No se pudo aplicar «{$label}»")
            ->body(self::message($code))
            ->danger()
            ->send();
    }

    /**
     * @param  class-string<Model>  $modelClass
     */
    private static function machineOf(string $modelClass): Machine
    {
        if (! is_subclass_of($modelClass, Model::class) || ! in_array(HasDeclarativeStateMachine::class, class_uses_recursive($modelClass), true)) {
            throw new InvalidArgumentException('state_machine_model_required');
        }

        $loader = [$modelClass, 'stateMachine'];
        $machine = is_callable($loader) ? $loader() : null;

        if (! $machine instanceof Machine) {
            throw new InvalidArgumentException('state_machine_model_required');
        }

        return $machine;
    }

    /**
     * El registro de la acción, solo si es del modelo de la máquina (una tabla con
     * registros en arreglo o de otro modelo no ofrece nada).
     *
     * @param  class-string<Model>  $modelClass
     */
    private static function recordOf(Action $action, string $modelClass): ?Model
    {
        $record = $action->getRecord();

        return $record instanceof $modelClass ? $record : null;
    }
}
```

(`$machine` queda sin usar en `actionFor` hasta la tarea 2; no quitarlo.)

### 1.3 Verificación

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 1 './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php packages/hefesto-php/tests/EsqueletoTest.php && ./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=2G --no-progress && ./vendor/bin/pint --test packages/hefesto-php'`

Esperado: `Tests: 37 passed` en el commit de esta tarea; re-ejecutado después en HEAD da 44 (la Tarea 2 suma 7 tests al mismo archivo) y también cumple (corrección del arquitecto); `[OK] No errors`, `{"tool":"pint","result":"passed"}`, salida 0.

Criterios de aceptación: los 16 tests nuevos y los 21 de `EsqueletoTest` en verde; PHPStan 8 y Pint limpios;
`composer.json` de la RAÍZ sin cambios.

Commit: `git commit --only -- packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php packages/hefesto-php/tests/StateMachine/Fixtures/AnfitrionDeAcciones.php packages/hefesto-php/tests/Pest.php packages/hefesto-php/tests/EsqueletoTest.php packages/hefesto-php/composer.json`
(`git add` antes los tres archivos nuevos), mensaje sugerido: «Acciones Filament generadas desde la máquina de
estados: solo se ofrecen las transiciones posibles y el modelo decide».

## Tarea 2: modal de motivo y confirmación en estados finales

Archivos: modificar `packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php` y `packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php`.

Contratos:
- `auditReasonRequired`: la acción abre un modal (`modalHeading` = etiqueta, `modalSubmitActionLabel` = etiqueta) con
  UN campo `Textarea::make('reason')`: `label('Motivo')`, `helperText('Queda en el registro de auditoría. Mínimo 10
  caracteres.')`, `rows(3)`, `autofocus()`, `required()`, mensaje de `required` y regla propia con el mismo texto:
  `Escribe un motivo de al menos 10 caracteres.` La regla mide `mb_strlen(trim($value), 'UTF-8') >= 10`.
- `Machine::isFinal($transition->to)`: `requiresConfirmation()`, `modalHeading("¿{Etiqueta}?")`,
  `modalDescription('Es un estado final: después de confirmar no hay otra transición que lo revierta.')`. Se aplica
  DESPUÉS del bloque de motivo (en `cancelar` el encabezado final es `¿Cancelar?`).

### 2.1 Tests primero

En `packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php` añadir dos imports, cada uno en su lugar alfabético:
- `use Hefesto\StateMachine\StateTransitioned;` justo después de `use Hefesto\StateMachine\Filament\StateMachineActions;`
- `use Illuminate\Support\Facades\Event;` justo después de `use Illuminate\Support\Facades\DB;`

y añadir AL FINAL del archivo (tras una línea en blanco):

```php
it('si la transición deja de ser posible entre abrir el modal y confirmar, no se ejecuta', function () {
    $remate = remate();
    $componente = anfitrion($remate, ['admin'], mfaFresh: true)->mountAction(accion('cancelar'));

    // El MFA dejó de estar fresco entre abrir el modal y confirmar.
    AnfitrionDeAcciones::$mfaFresh = false;

    $componente
        ->fillForm(['reason' => 'Lote dañado en bodega'])
        ->callMountedAction();

    expect($remate->refresh()->estado)->toBe('borrador');
});

it('pide el motivo en un modal accesible: diálogo con foco atrapado, textarea etiquetado, obligatorio y con el foco', function () {
    anfitrion(remate(), ['admin'], mfaFresh: true)
        ->mountAction(accion('cancelar'))
        ->assertActionMounted(accion('cancelar'))
        ->assertMountedActionModalSee('Motivo')
        ->assertMountedActionModalSee('Queda en el registro de auditoría. Mínimo 10 caracteres.')
        ->assertMountedActionModalSeeHtml('aria-modal="true"')
        ->assertMountedActionModalSeeHtml('x-trap')
        ->assertMountedActionModalSeeHtml('keydown.window.escape')
        ->assertMountedActionModalSeeHtml('for="mountedActionSchema0.reason"')
        ->assertMountedActionModalSeeHtml('<textarea')
        ->assertMountedActionModalSeeHtml('autofocus="autofocus"')
        ->assertMountedActionModalSeeHtml('required="required"');
});

it('rechaza un motivo vacío o de menos de 10 caracteres tras recortar, con el error en texto', function (string $motivo) {
    $remate = remate();

    anfitrion($remate, ['admin'], mfaFresh: true)
        ->callAction(accion('cancelar'), ['reason' => $motivo])
        ->assertHasActionErrors(['reason'])
        ->assertActionMounted(accion('cancelar'))
        ->assertMountedActionModalSee('Escribe un motivo de al menos 10 caracteres.')
        // El error va en texto y enlazado al campo, no solo como color.
        ->assertMountedActionModalSeeHtml('aria-invalid="true"')
        ->assertMountedActionModalSeeHtml('id="mountedActionSchema0.reason-error"');

    expect($remate->refresh()->estado)->toBe('borrador');
})->with([
    'vacío' => [''],
    'solo espacios' => ['              '],
    'nueve con relleno' => ['   123456789   '],
]);

it('con motivo válido aplica la transición, lleva el motivo recortado al contexto y avisa del éxito', function () {
    Event::fake([StateTransitioned::class]);
    $remate = remate();

    anfitrion($remate, ['admin'], mfaFresh: true)
        ->callAction(accion('cancelar'), ['reason' => '  Lote dañado en bodega  '])
        ->assertActionNotMounted()
        ->assertNotified(Notification::make()->title('«Cancelar» se aplicó correctamente')->success());

    expect($remate->refresh()->estado)->toBe('cancelado');

    Event::assertDispatched(StateTransitioned::class, static fn (StateTransitioned $evento): bool => $evento->action === 'cancelar'
        && $evento->to === 'cancelado'
        && $evento->reason === 'Lote dañado en bodega');
});

it('pide confirmación solo en las transiciones a un estado final', function () {
    $confirmacion = [];

    foreach (StateMachineActions::for(RemateDePrueba::class, static fn (): TransitionContext => new TransitionContext) as $a) {
        $confirmacion[(string) $a->getName()] = $a->isConfirmationRequired();
    }

    expect($confirmacion)->toBe([
        'transition_publicar' => false,
        'transition_agotar' => true,
        'transition_vencer' => true,
        'transition_cancelar' => true,
    ]);

    anfitrion(remate(['estado' => 'activo', 'stock' => 0]), [])
        ->mountAction(accion('agotar'))
        ->assertMountedActionModalSee('¿Agotar?')
        ->assertMountedActionModalSee('Es un estado final');
});
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 2 --rojo './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php'`

Esperado: salida ≠ 0, `Tests: 7 failed, 16 passed`.

### 2.2 Implementación

En `StateMachineActions.php`:

1. Añadir `use Filament\Forms\Components\Textarea;` justo después de `use Filament\Actions\Action;`.
2. En `actionFor`, entre el `if ($transition->requiresStepUpMfa) { … }` y `return $action;`:

```php
        if ($transition->auditReasonRequired) {
            self::askReason($action, $label);
        }

        if ($machine->isFinal($transition->to)) {
            self::confirm($action, $label);
        }

```

3. Añadir estos dos métodos justo antes de `private static function notifyDenied`:

```php
    /** Modal con el motivo de auditoría: obligatorio, etiquetado, con el foco y el error en texto. */
    private static function askReason(Action $action, string $label): void
    {
        $action
            ->modalHeading($label)
            ->modalSubmitActionLabel($label)
            ->schema([
                Textarea::make(self::REASON_FIELD)
                    ->label('Motivo')
                    ->helperText('Queda en el registro de auditoría. Mínimo 10 caracteres.')
                    ->rows(3)
                    ->autofocus()
                    ->required()
                    ->validationMessages(['required' => self::REASON_MESSAGE])
                    ->rule(static fn (): Closure => static function (string $attribute, mixed $value, Closure $fail): void {
                        // Misma medida que TransitionValidator: trim() y mb_strlen.
                        if (! is_string($value) || mb_strlen(trim($value), 'UTF-8') < self::REASON_MIN_CHARS) {
                            $fail(self::REASON_MESSAGE);
                        }
                    }),
            ]);
    }

    /** Un estado final no tiene vuelta: se confirma antes. */
    private static function confirm(Action $action, string $label): void
    {
        $action
            ->requiresConfirmation()
            ->modalHeading("¿{$label}?")
            ->modalDescription('Es un estado final: después de confirmar no hay otra transición que lo revierta.');
    }
```

### 2.3 Verificación

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 2 './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php && ./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=2G --no-progress && ./vendor/bin/pint --test packages/hefesto-php'`

Esperado: `Tests: 23 passed`, `[OK] No errors`, Pint `passed`, salida 0.

Criterios de aceptación: el modal de `cancelar` muestra «Motivo», el texto de ayuda, `aria-modal="true"`, `x-trap`,
`for="mountedActionSchema0.reason"`, `autofocus` y `required`; un motivo vacío, de solo espacios o de 9 caracteres con
relleno deja el modal abierto con el error en texto (`aria-invalid="true"` y `id="mountedActionSchema0.reason-error"`)
y el registro intacto; un motivo válido llega recortado a `StateTransitioned::$reason`; `agotar`, `vencer` y
`cancelar` piden confirmación y `publicar` no.

Commit: `git commit --only -- packages/hefesto-php/src/StateMachine/Filament/StateMachineActions.php packages/hefesto-php/tests/StateMachine/Filament/StateMachineActionsTest.php`, mensaje
sugerido: «Acciones de la máquina de estados: el motivo se pide en un modal accesible y los estados finales se confirman».

## Tarea 3: documentación y ejemplo de uso en el README del paquete

Archivos: modificar `packages/hefesto-php/README.md` y `packages/hefesto-php/tests/StateMachine/DocumentacionTest.php`.

### 3.1 Test primero

Añadir AL FINAL de `packages/hefesto-php/tests/StateMachine/DocumentacionTest.php` (tras una línea en blanco):

```php
it('el README documenta las acciones Filament, su ejemplo de uso y sus límites', function () {
    $readme = (string) file_get_contents(dirname(__DIR__, 2).'/README.md');

    foreach ([
        '### Acciones Filament', 'Hefesto\StateMachine\Filament\StateMachineActions', 'StateMachineActions::for(',
        'getHeaderActions()', 'recordActions()', '`suggest`', 'transition_', 'StateMachineActions::message()',
        'requiresConfirmation()', 'aria-disabled', 'este paquete no implementa MFA', 'nunca desde la request',
        'tests/StateMachine/Filament', 'orchestra/testbench',
    ] as $esperado) {
        expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona {$esperado}");
    }

    // El ejemplo arma el contexto desde el usuario autenticado, no desde la request.
    $inicio = (int) strpos($readme, '### Acciones Filament');
    $seccion = substr($readme, $inicio, (int) strpos($readme, '## Dónde vive y cómo se consume') - $inicio);

    expect($seccion)->toContain('auth()->user()')
        ->not->toContain('request(')
        ->not->toContain('$request');
});
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 3 --rojo './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/DocumentacionTest.php'`

Esperado: salida ≠ 0, `Tests: 1 failed, 1 passed`, «El README no menciona ### Acciones Filament».

### 3.2 Implementación

En `packages/hefesto-php/README.md`, insertar esta sección justo ANTES de la línea `## Dónde vive y cómo se consume`
(dejando una línea en blanco antes y otra después). Es todo lo que hay entre las dos líneas de cuatro tildes:

~~~~markdown
### Acciones Filament (`Hefesto\StateMachine\Filament\StateMachineActions`)

Para un panel Filament 5: una `Filament\Actions\Action` por transición de la máquina, lista para `getHeaderActions()` o
`recordActions()`. `filament/filament` va en `suggest`, no en `require`: lo pone el sistema que tiene panel (probado con
`^5.10.1`). Quien no usa Filament nunca carga esta clase.

```php
use Hefesto\StateMachine\Filament\StateMachineActions;
use Hefesto\StateMachine\TransitionContext;
use Illuminate\Database\Eloquent\Model;

// En una página de recurso (EditRecord / ViewRecord) o en la tabla del recurso.
protected function getHeaderActions(): array
{
    return StateMachineActions::for(Remate::class, function (Model $record): TransitionContext {
        $user = auth()->user();

        return new TransitionContext(
            roles: $user?->getRoleNames()->all() ?? [],          // spatie/laravel-permission
            mfaFresh: app(StepUpMfa::class)->isFresh($user),     // lo calcula TU aplicación
        );
    });
}
```

`StepUpMfa` es de la aplicación: este paquete no implementa MFA. El resolver se llama al dibujar y de nuevo al ejecutar,
varias veces por registro: debe ser barato (sin consultas por llamada).

| Regla de la máquina | Qué hace la acción |
|---|---|
| Estado de origen, rol o guard no se cumplen | No se muestra (`visible()`): no se ofrecen transiciones imposibles |
| Solo falta el motivo o el step-up | Se muestra igual: eso lo resuelve el usuario |
| `requiresStepUpMfa` y `mfaFresh = false` | Deshabilitada (`aria-disabled`, sigue recibiendo foco) con un tooltip que explica por qué |
| `auditReasonRequired` | Modal con un `Textarea` «Motivo» obligatorio, mínimo 10 caracteres tras recortar, con el error en texto; el motivo recortado va al contexto |
| `to` es un estado final | `requiresConfirmation()` |
| Éxito / `TransitionDenied` | Notificación; el código de rechazo se traduce a español (`StateMachineActions::message()`), nunca se muestra crudo |

- **El contexto sale del resolver, nunca desde la request.** La clase no lee la request ni la sesión; del modal solo toma
  el motivo. Los botones son una comodidad: quien autoriza es `transition()` del modelo, que valida otra vez con el
  contexto recién resuelto al ejecutar.
- El nombre de cada acción lleva el prefijo `transition_` (`StateMachineActions::actionName('cancelar')` →
  `transition_cancelar`) para no chocar con `edit`, `delete` o `view`. La etiqueta sale del nombre de la transición
  (`marcar_pagado` → «Marcar pagado»); se cambia como en cualquier acción: `$action->label('…')->icon('…')->color('…')`.
- Fuera de una página de recurso o de una tabla, dale el registro a cada acción: `$action->record($remate)`.
- Si la transición deja de ser posible entre abrir el modal y confirmar (otro usuario cambió el estado, el MFA dejó de
  estar fresco), Filament no ejecuta una acción oculta o deshabilitada: no pasa nada y el registro no cambia. La carrera
  que queda —el estado cambia entre validar y guardar— la corta el UPDATE condicionado y se avisa con `invalid_from`
  traducido.
- Las pruebas de esta clase (`tests/StateMachine/Filament`) montan las acciones en Livewire con la aplicación del
  scaffold (`Tests\TestCase`) y una base SQLite en memoria. Al extraer el paquete, pasan a `orchestra/testbench`.
~~~~

### 3.3 Verificación

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament 3 './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/StateMachine/DocumentacionTest.php && ./vendor/bin/pint --test packages/hefesto-php'`

Esperado: `Tests: 2 passed`, Pint `passed`, salida 0.

Commit: `git commit --only -- packages/hefesto-php/README.md packages/hefesto-php/tests/StateMachine/DocumentacionTest.php`,
mensaje sugerido: «README de hefesto/php: cómo usar las acciones Filament de la máquina de estados y qué no hacen».

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sm-filament final './vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests && ./vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=2G --no-progress && ./vendor/bin/pint --test packages/hefesto-php && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Esperado: `Tests: 988 passed`, `[OK] No errors`, Pint `passed`, `red-team-fuzzer` «0 ALTO, 0 MEDIO»,
`universal-pattern-detector` «0 ALTO, 0 MEDIO, 2 BAJO» (los dos de «Patrones de diseño»), salida 0.

Después de construir, comprobar que no se tocó nada fuera de `packages/hefesto-php/` (`git status --short` y
`git diff --stat 656b8ac..HEAD`): ni `composer.json`/`composer.lock` de la raíz, ni `app/`, ni `schemas/`, ni
`.github/`, ni `.githooks/`, ni la skill del arquitecto.

## Fuera de alcance

- Implementar o verificar MFA: `mfaFresh` lo calcula la aplicación en su resolver.
- Cualquier pantalla, recurso o página Filament nueva, y `<HefestoActionBar />` de Astro (pasan por el flujo v0 con
  parada para César). Tampoco una verificación en navegador: no hay pantalla que abrir; la accesibilidad se comprueba
  sobre el HTML que emite Filament.
- Conectar `hefesto/php` al `composer.json` del scaffold, un preset que lleve la fábrica a los proyectos generados y la
  extracción del paquete (con `orchestra/testbench`): plan `paridad-nucleo-ci` u otro carril.
- Avisar al usuario cuando Filament descarta una acción que se volvió oculta o deshabilitada entre abrir el modal y
  confirmar (conducta de Filament, `InteractsWithActions.php:263/:390`); queda documentado en el README.
- Etiquetas, iconos y colores por transición declarados en la máquina: el contrato `hefesto.statemachine/v1` no los
  tiene; la aplicación los ajusta sobre las acciones devueltas.
- Memorizar el resolver por petición: se documenta que debe ser barato.
- Workflows de CI (ya corren la suite y el PHPStan del paquete), el spec, los fixtures compartidos, `.githooks/`.

PLAN_LISTO
