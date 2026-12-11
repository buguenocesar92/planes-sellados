# Plan: calidad-onboarding

Zona sensible (permisos, migración de datos): criticado antes de sellar por un subagente Opus de solo lectura (1-dic),
5 objeciones incorporadas (respaldo y down() de la migración, rojo sin fatal, publicación verificada con
pathsToPublish, criterio de escrituras, edición de pasos heredados). Sellado con ARQ_CRITICA_PLAN=0 porque la crítica
de la skill es solo DeepSeek, sin saldo. Segunda crítica: Copilot (orden de César), 6 de 7 puntos incorporados;
descartado el de adjuntos (el constructor trabaja en el worktree completo).

Repo `hefesto-laravel-onboarding` (entidad Hefesto, cuenta `buguenocesar92`). Rama `feature/claude-calidad-mundial`,
base `origin/main` @ `507b072`. Informe de origen: `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-onboarding-20261201.md`.

Stack real (composer.json + `vendor/composer/installed.json` del checkout principal): PHP `^8.3` (CI 8.3/8.4/8.5),
`illuminate/* ^11|^12|^13` (instalado laravel/framework 13.38.0), Filament `^5.10.1` (5.10.2) y
spatie/laravel-permission `^6|^7` (7.4.2) solo en `require-dev`, Livewire 4.4.8 (transitivo de Filament), Testbench
`^9|^10|^11` (11.3.0), Pest `^3|^4` (4.7.8), Larastan `^3` (3.12.2), PHPStan `^2` (2.2.17) **nivel 8 sobre `src`, sin
baseline**, Pint preset `laravel`.

Comandos del CI (`.github/workflows/ci.yml`), en este orden: `./vendor/bin/pint --test`,
`./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`, `composer audit --format=plain`, `./vendor/bin/pest`
(el `Makefile` los repite con `XDEBUG_MODE=off`).

## Preparación (no es tarea)

- El worktree no tiene `vendor/` ni `composer.lock` (ambos en `.gitignore`). Una sola vez:
  `~/bin/carga-segura calidad-onboarding-deps -- composer install --no-interaction --prefer-dist --no-progress`.
  No correr `composer update` ni subir versiones.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- En TODAS las tareas: prohibido definir o exportar `CARGA_MAX*`; toda suite, PHPStan o Pint va con
  `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez.
- Estilo de tests del repo: Pest con `it(...)`, `declare(strict_types=1)`, `tests/Pest.php` asigna
  `TestCase` + `RefreshDatabase` a las carpetas `Http`, `Filament` y `Modelos` (esta última todavía no existe y ya está
  declarada) y `TestCase` sin base a `Policies`. Usuarios con `Hefesto\Onboarding\Tests\Fixtures\Usuario` (`HasRoles`).
- Los tests nuevos NO usan `usuario()` ni `tourDePanel()`: están declaradas dentro de
  `tests/Http/OnboardingControllerTest.php` y no se cargan al correr otro archivo solo. No tocar `tests/Pest.php` ni
  `tests/TestCase.php` (los modifica la rama ajena `plan/hefesto-laravel-onboarding`).


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

Verificado contra el worktree hoy (`507b072`):

- **M-1 (MEDIA) — vigente.** `src/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:51-55`:
  `pre_action_selector` es un `TextInput` con solo `maxLength(255)`; el `helperText` (`:55`) declara que «el tour
  pulsará» ese selector. `src/Models/OnboardingStep.php:37-45`: el campo es `fillable` sin ninguna regla.
  `src/Http/Controllers/OnboardingController.php:114`: se entrega tal cual. El paquete no trae JS ni vistas (no existe
  `resources/`), así que hoy no hay ningún punto del lado del cliente donde re-validar. El consumidor que sí está a
  la vista confirma el clic sin filtro: `hefesto-scaffold/public/js/onboarding.js:110-112`
  (`document.querySelector(step.pre_action_selector).click()`); ese repo tiene su propia copia del módulo y no
  consume este paquete.
  Vector: quien tiene `update_onboarding_tour` (permiso de contenido) pone en el tour del rol administrador un paso
  cuya pre-acción apunta al botón de una acción destructiva y otro que apunta al botón de confirmar del modal; el
  tour del panel arranca solo (`OnboardingController.php:104-105`) y hace los clics con la sesión del administrador.
- **B-2 (BAJA) — vigente.** `OnboardingController.php:166` decide quién resetea el progreso de OTRO usuario con
  `puedeAdministrar()` (`:191-200`), que por omisión es `view_any_onboarding_tour` (`config/onboarding.php:55`): un
  permiso de lectura autoriza una escritura. La policy ya trae la regla correcta:
  `src/Policies/OnboardingProgressPolicy.php:47-50` (`deleteAny` → `update_onboarding_tour`). Es el mismo criterio que
  otra sesión está aplicando en la copia de `hefesto-scaffold` (rama `fix/onboarding-reset-permiso`, otro repo).
- Las migraciones del paquete se PUBLICAN, no se cargan (`src/HefestoOnboardingServiceProvider.php:42-53`): un saneo
  por migración solo llega a quien la publique. Por eso el filtro que cierra el vector es el del controlador.
- B-1, B-3 y B-4 quedan fuera: cambian a quién se le sirve un tour o qué ve el panel, y merecen su propio plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una lista blanca con una sola fuente de verdad (una constante
  y un método estático en el modelo) aplicada en cuatro bordes; sin 3 variantes ni acoplamiento probado.

## Decisión de contrato (válida para las tareas 1 a 5)

- Única forma admitida de `pre_action_selector`: `[data-tour-accion="<id>"]` con `<id>` = `^[a-z0-9-]{1,64}$`.
  En PHP, anclado con `\A…\z` (un `$` acepta un salto de línea final):
  `'/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/'`.
- `data-tour-accion` es un atributo DISTINTO de `data-tour`: `data-tour` marca lo que se puede resaltar (puede estar
  sobre un botón peligroso); `data-tour-accion` es el permiso explícito, puesto por quien escribe la vista, de que el
  tour lo pulse. Quien edita pasos no puede poner atributos en el HTML.
- `element_selector` NO se restringe en este plan: solo se resalta, nunca se pulsa.
- Consecuencia para los sistemas que ya tienen pasos: sus `[data-tour="x"]` de pre-acción se convierten a
  `[data-tour-accion="x"]` (Tarea 4) y dejan de pulsar hasta que la vista lleve `data-tour-accion="x"`. Falla hacia
  lo seguro. Va en CHANGELOG como cambio incompatible.

## Tarea 1 — M-1: lista blanca en el modelo, validada al guardar

**Archivos:** `src/Models/OnboardingStep.php`, `tests/Modelos/PreAccionDelPasoTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto** (el modelo no puede nombrar Filament ni Spatie: `tests/Filament/DependenciasOpcionalesTest.php`).
El modelo vive en `namespace Hefesto\Onboarding\Models;` y hoy no importa `InvalidArgumentException`: sin el `use`, el
nombre se resolvería a `Hefesto\Onboarding\Models\InvalidArgumentException` y el `throw` daría `Error: Class not
found`. Se agrega a los imports del archivo:

```php
use InvalidArgumentException;
```

```php
public const PATRON_PRE_ACCION = '/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/';

/** El selector si cumple la lista blanca; si no, null. Única fuente de verdad. */
public static function preAccionPermitida(?string $selector): ?string
{
    return is_string($selector) && preg_match(self::PATRON_PRE_ACCION, $selector) === 1 ? $selector : null;
}

protected static function booted(): void
{
    static::saving(function (self $paso): void {
        if ($paso->isDirty('pre_action_selector')
            && $paso->pre_action_selector !== null
            && self::preAccionPermitida($paso->pre_action_selector) === null) {
            throw new InvalidArgumentException(
                'pre_action_selector solo admite la forma [data-tour-accion="identificador"].',
            );
        }
    });
}
```

Solo se valida cuando el campo cambia: una fila heredada con un valor viejo se puede seguir editando en lo demás. El
formulario del panel aplica la misma regla (Tarea 3): valida solo si el estado difiere del valor guardado.

**Test de aceptación (hoy fallan todos: no existen ni la constante ni la guarda).** `tests/Modelos/PreAccionDelPasoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\Models\OnboardingStep;
use Hefesto\Onboarding\Models\OnboardingTour;
use Illuminate\Support\Facades\DB;

dataset('selectores_prohibidos', [
    'botón por wire:click' => ['button[wire\\:click*="delete"]'],
    'confirmar de un modal' => ['.fi-modal button[type="submit"]'],
    'data-tour de resaltado' => ['[data-tour="nav-registro"]'],
    'lista con coma' => ['[data-tour-accion="nav"], button'],
    'descendiente' => ['[data-tour-accion="nav"] button'],
    'mayúsculas' => ['[data-tour-accion="Nav"]'],
    'guion bajo' => ['[data-tour-accion="nav_registro"]'],
    'vacío' => ['[data-tour-accion=""]'],
    'sesenta y cinco caracteres' => ['[data-tour-accion="'.str_repeat('a', 65).'"]'],
    'salto de línea final' => ["[data-tour-accion=\"nav\"]\n"],
    'cadena vacía' => [''],
]);

function tourParaPreAccion(): OnboardingTour
{
    return OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);
}

it('reconoce como permitida solo la forma data-tour-accion', function () {
    expect(OnboardingStep::preAccionPermitida('[data-tour-accion="nav-registro"]'))->toBe('[data-tour-accion="nav-registro"]')
        ->and(OnboardingStep::preAccionPermitida('[data-tour-accion="'.str_repeat('a', 64).'"]'))->not->toBeNull()
        ->and(OnboardingStep::preAccionPermitida(null))->toBeNull();
});

it('no reconoce como permitido ningún otro selector', function (string $selector) {
    expect(OnboardingStep::preAccionPermitida($selector))->toBeNull();
})->with('selectores_prohibidos');

it('se niega a guardar un paso con una pre-acción fuera de la lista blanca', function (string $selector) {
    $tour = tourParaPreAccion();

    expect(fn () => $tour->steps()->create([
        'order' => 1, 'title' => 'Paso', 'description' => 'x', 'pre_action_selector' => $selector, 'position' => 'bottom',
    ]))->toThrow(InvalidArgumentException::class, 'pre_action_selector solo admite la forma');

    expect(OnboardingStep::count())->toBe(0);
})->with('selectores_prohibidos');

it('lanza exactamente InvalidArgumentException global, no un Error de clase inexistente', function () {
    $tour = tourParaPreAccion();

    try {
        $tour->steps()->create([
            'order' => 1, 'title' => 'Paso', 'description' => 'x', 'pre_action_selector' => '#x', 'position' => 'bottom',
        ]);
        $lanzada = null;
    } catch (Throwable $e) {
        $lanzada = $e;
    }

    expect($lanzada)->not->toBeNull()
        ->and($lanzada::class)->toBe(InvalidArgumentException::class);
});

it('guarda la pre-acción permitida y el paso sin pre-acción', function () {
    $tour = tourParaPreAccion();

    $tour->steps()->create([
        'order' => 1, 'title' => 'Con', 'description' => 'x',
        'pre_action_selector' => '[data-tour-accion="nav-registro"]', 'position' => 'bottom',
    ]);
    $tour->steps()->create(['order' => 2, 'title' => 'Sin', 'description' => 'x', 'position' => 'bottom']);

    expect(OnboardingStep::count())->toBe(2);
});

it('deja editar el título de un paso heredado sin tocar su pre-acción vieja', function () {
    $tour = tourParaPreAccion();

    DB::table('onboarding_steps')->insert([
        'tour_id' => $tour->id, 'order' => 1, 'title' => 'Viejo', 'description' => 'x',
        'pre_action_selector' => '.fi-modal button', 'position' => 'bottom',
        'created_at' => now(), 'updated_at' => now(),
    ]);

    OnboardingStep::sole()->update(['title' => 'Nuevo']);

    expect(OnboardingStep::sole()->title)->toBe('Nuevo');
});
```

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 1 --rojo '~/bin/carga-segura calidad-onboarding-t1 -- ./vendor/bin/pest tests/Modelos/PreAccionDelPasoTest.php'
bash $S/verificar.sh calidad-onboarding 1 '~/bin/carga-segura calidad-onboarding-t1 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding 1 '~/bin/carga-segura calidad-onboarding-t1 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Salida esperada: rojo (método `preAccionPermitida` inexistente y pasos guardados sin excepción; el último caso ya
pasa hoy); luego suite completa verde y `[OK] No errors` de PHPStan nivel 8.

**Criterios de aceptación.** Ningún create/save/update de una instancia del modelo `OnboardingStep` deja un selector
fuera de la lista blanca (el evento `saving` solo corre en escrituras por instancia). Las escrituras masivas
(`OnboardingStep::query()->update(...)`, `insert`, `upsert`, `DB::table(...)`) no disparan eventos y NO las cubre esta
tarea: las cubre el filtro de salida del controlador (Tarea 2), que es el borde por el que pasa todo consumidor.
`DependenciasOpcionalesTest` sigue verde. Prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`.

## Tarea 2 — M-1: el API no entrega una pre-acción fuera de la lista blanca

**Archivos:** `src/Http/Controllers/OnboardingController.php`, `tests/Http/PreAccionEnElApiTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto.** `OnboardingController.php:114` pasa a
`'pre_action_selector' => OnboardingStep::preAccionPermitida($s->pre_action_selector),` con un comentario del porqué
(las migraciones se publican, así que una base heredada puede traer valores viejos; este es el borde por el que pasa
todo consumidor). La forma de la respuesta no cambia: la clave sigue existiendo, con el selector o `null`.

**Test de aceptación (hoy falla el dataset completo; el caso permitido ya pasa).** `tests/Http/PreAccionEnElApiTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\Models\OnboardingTour;
use Hefesto\Onboarding\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Permission;

/**
 * La fila se inserta por debajo del modelo: simula el paso que ya estaba en la
 * base de un sistema antes de que existiera la lista blanca.
 */
function respuestaDelTourConPreAccion(?string $selector): Illuminate\Testing\TestResponse
{
    Permission::create(['name' => 'view_any_onboarding_tour']);

    $admin = Usuario::create(['name' => 'Admin', 'email' => 'admin@example.com', 'password' => bcrypt('irrelevante')]);
    $admin->givePermissionTo('view_any_onboarding_tour');

    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    DB::table('onboarding_steps')->insert([
        'tour_id' => $tour->id, 'order' => 1, 'title' => 'Paso', 'description' => 'x',
        'element_selector' => '.fi-sidebar', 'pre_action_selector' => $selector, 'position' => 'bottom',
        'created_at' => now(), 'updated_at' => now(),
    ]);

    return test()->actingAs($admin)->getJson('/api/onboarding/tour?tour_id='.$tour->id)->assertOk();
}

it('no entrega una pre-acción heredada que no sea un ancla data-tour-accion', function (string $selector) {
    respuestaDelTourConPreAccion($selector)
        ->assertJsonPath('steps.0.pre_action_selector', null) // hoy: el selector arbitrario
        ->assertJsonPath('steps.0.element_selector', '.fi-sidebar');
})->with([
    'botón por wire:click' => ['button[wire\\:click*="delete"]'],
    'confirmar de un modal' => ['.fi-modal button[type="submit"]'],
    'data-tour de resaltado' => ['[data-tour="nav-registro"]'],
    'lista con coma' => ['[data-tour-accion="nav"], button'],
    'salto de línea final' => ["[data-tour-accion=\"nav\"]\n"],
]);

it('entrega la pre-acción que cumple la lista blanca', function () {
    respuestaDelTourConPreAccion('[data-tour-accion="nav-registro"]')
        ->assertJsonPath('steps.0.pre_action_selector', '[data-tour-accion="nav-registro"]');
});

it('entrega null cuando el paso no tiene pre-acción', function () {
    respuestaDelTourConPreAccion(null)->assertJsonPath('steps.0.pre_action_selector', null);
});
```

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 2 --rojo '~/bin/carga-segura calidad-onboarding-t2 -- ./vendor/bin/pest tests/Http/PreAccionEnElApiTest.php'
bash $S/verificar.sh calidad-onboarding 2 '~/bin/carga-segura calidad-onboarding-t2 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding 2 '~/bin/carga-segura calidad-onboarding-t2 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Salida esperada: rojo con 5 fallos (los cinco selectores salen tal cual); luego suite completa verde y PHPStan sin errores.

**Criterios de aceptación.** El controlador no usa otra expresión que la del modelo; `title`/`description` siguen
escapados; `element_selector` no cambia. Prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`.

## Tarea 3 — M-1: el formulario del panel valida y explica la lista blanca

**Archivos:** `src/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`,
`tests/Filament/FormularioDePasosTest.php` (nuevo), `README.md`.

**Contrato exacto.** La regex se aplica SOLO si el estado cambió respecto del registro (misma regla que la guarda del
modelo, Tarea 1): editar el título de un paso heredado con un selector viejo no debe fallar la validación. La regla
vive en un método estático público del RelationManager, para poder probarla sin arnés de panel:

```php
/**
 * Reglas de la pre-acción: solo se valida si cambió respecto de lo guardado, igual
 * que la guarda del modelo. Un paso heredado con un selector viejo se sigue
 * pudiendo editar en lo demás; cambiarlo a otro valor exige la lista blanca.
 *
 * @return list<string>
 */
public static function reglasDePreAccion(?OnboardingStep $record, mixed $state): array
{
    return $state === $record?->pre_action_selector
        ? []
        : ['nullable', 'regex:'.OnboardingStep::PATRON_PRE_ACCION];
}
```

Y en el `TextInput::make('pre_action_selector')` (`:51-55`):

```php
TextInput::make('pre_action_selector')
    ->label('Pre-acción: clic antes del paso (opcional)')
    ->maxLength(255)
    ->rules(fn (?OnboardingStep $record, mixed $state): array => self::reglasDePreAccion($record, $state))
    ->validationMessages([
        'regex' => 'Solo se admite la forma [data-tour-accion="identificador"], con minúsculas, cifras y guiones.',
    ])
    ->placeholder('[data-tour-accion="nav-registro"]')
    ->helperText('El tour solo pulsa elementos que la vista marcó con data-tour-accion="…". Escribe [data-tour-accion="identificador"]; cualquier otro selector se rechaza.'),
```

`'nullable'` va explícito para que vaciar la pre-acción de un paso heredado sea válido también fuera de Filament
(Filament ya añade `nullable` a un campo no requerido, `CanBeValidated.php:772`; repetirlo no cambia nada). No se usa
`->regex(...)`: aplicaría siempre, también al estado sin cambios. Se agrega `use Hefesto\Onboarding\Models\OnboardingStep;`.

Firmas comprobadas en `vendor/filament/forms/src/Components/Concerns/CanBeValidated.php` (Filament 5.10.2):
`rules(string|array|Closure $rules, bool|Closure $condition = true)` `:494` (el Closure recibe `$record` y `$state` por
inyección de nombre) y `validationMessages(array $messages)` `:740`. El README documenta el atributo y que se pone en
la vista.

**Test de aceptación (hoy falla).** El repo no tiene arnés de panel para montar un RelationManager (lo está agregando
la rama ajena `plan/hefesto-laravel-onboarding`): el cableado del campo se fija leyendo el código, como ya hace
`DependenciasOpcionalesTest`, y la regla se ejercita con el validador de Laravel sobre filas reales. Ninguno de estos
tests monta el formulario: no prueban el comportamiento en el panel, solo el código del campo y la regla.
`tests/Filament/FormularioDePasosTest.php` (carpeta con `TestCase` + `RefreshDatabase`):

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\Filament\Resources\OnboardingTourResource\RelationManagers\StepsRelationManager;
use Hefesto\Onboarding\Models\OnboardingStep;
use Hefesto\Onboarding\Models\OnboardingTour;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Validator;

/** Paso insertado por debajo del modelo: ya estaba en la base antes de la lista blanca. */
function pasoHeredadoConSelectorViejo(): OnboardingStep
{
    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    DB::table('onboarding_steps')->insert([
        'tour_id' => $tour->id, 'order' => 1, 'title' => 'Viejo', 'description' => 'x',
        'pre_action_selector' => '.fi-modal button', 'position' => 'bottom',
        'created_at' => now(), 'updated_at' => now(),
    ]);

    return OnboardingStep::sole();
}

function preAccionPasaLaValidacion(?OnboardingStep $paso, ?string $estado): bool
{
    return Validator::make(
        ['pre_action_selector' => $estado],
        ['pre_action_selector' => StepsRelationManager::reglasDePreAccion($paso, $estado)],
    )->passes();
}

it('el campo de pre-acción valida con la regla del RelationManager y ya no sugiere data-tour', function () {
    $codigo = (string) file_get_contents((string) (new ReflectionClass(StepsRelationManager::class))->getFileName());

    $desde = (int) strpos($codigo, "TextInput::make('pre_action_selector')");
    $campo = substr($codigo, $desde, (int) strpos($codigo, "Select::make('position')") - $desde);

    expect($campo)->toContain('self::reglasDePreAccion($record, $state)')
        ->and($campo)->not->toContain('->regex(')
        ->and($campo)->toContain("'regex' =>")
        ->and($campo)->toContain('[data-tour-accion="nav-registro"]')
        ->and($campo)->not->toContain('[data-tour="nav-registro"]');
});

it('deja guardar el título de un paso heredado sin tocar su pre-acción vieja', function () {
    $paso = pasoHeredadoConSelectorViejo();

    expect(preAccionPasaLaValidacion($paso, '.fi-modal button'))->toBeTrue();

    // Lo que guarda EditAction: el formulario completo, con la pre-acción sin cambios.
    $paso->update(['title' => 'Nuevo', 'pre_action_selector' => '.fi-modal button']);

    expect($paso->fresh()?->title)->toBe('Nuevo');
});

it('rechaza cambiar la pre-acción de un paso heredado a un selector inválido', function () {
    $paso = pasoHeredadoConSelectorViejo();

    expect(preAccionPasaLaValidacion($paso, 'button[type="submit"]'))->toBeFalse()
        ->and(preAccionPasaLaValidacion($paso, '[data-tour="nav-registro"]'))->toBeFalse()
        ->and(preAccionPasaLaValidacion($paso, '[data-tour-accion="nav-registro"]'))->toBeTrue()
        ->and(preAccionPasaLaValidacion($paso, null))->toBeTrue();
});

it('en un paso nuevo exige la lista blanca y admite dejarla vacía', function () {
    expect(preAccionPasaLaValidacion(null, '[data-tour="nav-registro"]'))->toBeFalse()
        ->and(preAccionPasaLaValidacion(null, "[data-tour-accion=\"nav\"]\n"))->toBeFalse()
        ->and(preAccionPasaLaValidacion(null, '[data-tour-accion="nav-registro"]'))->toBeTrue()
        ->and(preAccionPasaLaValidacion(null, null))->toBeTrue();
});
```

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 3 --rojo '~/bin/carga-segura calidad-onboarding-t3 -- ./vendor/bin/pest tests/Filament/FormularioDePasosTest.php'
bash $S/verificar.sh calidad-onboarding 3 '~/bin/carga-segura calidad-onboarding-t3 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding 3 '~/bin/carga-segura calidad-onboarding-t3 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Salida esperada: rojo con 4 fallos (el primero por aserción sobre el código; los otros tres con
`Error: Call to undefined method` porque `StepsRelationManager::reglasDePreAccion` no existe); luego suite completa verde
y PHPStan sin errores.

**Criterios de aceptación.** Alcance de la evidencia, sin afirmar más: el repo no tiene arnés de Filament/Livewire, así
que la integración del campo se verifica SOLO (a) leyendo el código del `TextInput` (cablea
`self::reglasDePreAccion($record, $state)`, mensaje `regex` en texto, placeholder y ayuda con `data-tour-accion`) y
(b) ejercitando `reglasDePreAccion()` con el validador de Laravel. Que Filament inyecte `$record`/`$state` en el
Closure y muestre el mensaje junto al campo se apoya en las firmas citadas de `CanBeValidated.php`, no en un test de
panel. Lo que sí queda probado: el formulario no define un patrón propio (usa `OnboardingStep::PATRON_PRE_ACCION`); la
regla deja pasar el selector heredado sin cambios y rechaza cambiarlo a uno fuera de la lista blanca. La defensa
efectiva no depende de este formulario: la guarda del modelo (Tarea 1) y el filtro del API (Tarea 2). Prohibido
`CARGA_MAX*`; lo pesado con `~/bin/carga-segura`.

## Tarea 4 — M-1: saneo de los valores que ya existen

**Archivos:** `database/migrations/2026_12_01_000001_sanear_pre_action_selector_de_onboarding.php` (nuevo),
`src/HefestoOnboardingServiceProvider.php` (agregar el archivo al `publishes` del tag `onboarding-migrations`, `:49-53`),
`tests/Http/SaneoDePreAccionTest.php` (nuevo), `README.md`, `CHANGELOG.md`.

**Contrato exacto.** Migración autocontenida (no importa clases del paquete: se publica en el sistema anfitrión),
guardada por `Schema::hasTable('onboarding_steps')`. La migración NO pierde datos:

- `up()`:
  1. Si no existe, crea `onboarding_steps_pre_accion_respaldo` con `id` (`unsignedBigInteger`, clave primaria; el id
     del paso, sin clave foránea para que borrar un paso no se lleve su respaldo) y `valor_original` (`string(255)`).
     El DDL va ANTES y fuera de la transacción (en MariaDB el DDL hace commit implícito).
  2. En `DB::transaction(...)`, recorre `DB::table('onboarding_steps')->whereNotNull('pre_action_selector')->lazyById()`
     y por cada fila calcula el valor nuevo:
     - Cumple `/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/` → se deja (no se respalda).
     - Cumple `/\A\[data-tour="([a-z0-9-]{1,64})"\]\z/` → pasa a `[data-tour-accion="$1"]` (conserva la intención; no
       pulsa nada hasta que la vista lleve el atributo).
     - Cualquier otro valor → `null`.
  3. Si el valor cambia, PRIMERO `DB::table('onboarding_steps_pre_accion_respaldo')->insertOrIgnore(['id' => …,
     'valor_original' => …])` y DESPUÉS el `update` de esa fila. `insertOrIgnore` conserva el original de la primera
     corrida si la migración se corre de nuevo (idempotente). Se respaldan todas las filas que cambian (anuladas y
     convertidas), así `down()` es el inverso exacto.
- `down()`: si existe la tabla de respaldo, por cada fila recalcula con la MISMA función privada de `up()` el valor
  que la migración dejó a partir de `valor_original` (`$dejado`: el `[data-tour-accion="x"]` convertido, o `null`) y
  restaura SOLO si el valor actual sigue siendo ese:
  `$consulta = DB::table('onboarding_steps')->where('id', $id);`
  `$dejado === null ? $consulta->whereNull('pre_action_selector') : $consulta->where('pre_action_selector', $dejado);`
  `$consulta->update(['pre_action_selector' => $valorOriginal]);`
  Si alguien cambió la pre-acción después del saneo, la fila no coincide y no se sobrescribe (una decisión humana
  posterior manda sobre el valor viejo e inseguro). Un paso borrado entretanto tampoco coincide. Luego
  `Schema::dropIfExists('onboarding_steps_pre_accion_respaldo')`.

No toca `element_selector`. No registra en log el valor descartado (es texto escrito por una persona; queda solo en
la tabla de respaldo de la misma base); sí puede informar cuántas filas cambió.

**Test de aceptación (hoy falla: el archivo no existe).** Los dos tests que cargan la migración empiezan con
`expect(is_file(MIGRACION_DE_SANEO))->toBeTrue();` ANTES del `require`: un `require` de un archivo inexistente es un
fatal no capturable que tumbaría el proceso de Pest sin reportar los fallos. `tests/Http/SaneoDePreAccionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\HefestoOnboardingServiceProvider;
use Hefesto\Onboarding\Models\OnboardingStep;
use Hefesto\Onboarding\Models\OnboardingTour;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\ServiceProvider;

const MIGRACION_DE_SANEO = __DIR__.'/../../database/migrations/2026_12_01_000001_sanear_pre_action_selector_de_onboarding.php';

it('convierte los data-tour, conserva los válidos, anula el resto con respaldo y down() lo devuelve', function () {
    expect(is_file(MIGRACION_DE_SANEO))->toBeTrue();

    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    $heredados = [
        1 => '[data-tour-accion="ya-valido"]',
        2 => '[data-tour="nav-registro"]',
        3 => 'button[wire\\:click*="delete"]',
        4 => '.fi-modal button[type="submit"]',
        5 => '[data-tour="Con_Mayusculas"]',
        6 => null,
    ];

    foreach ($heredados as $orden => $selector) {
        DB::table('onboarding_steps')->insert([
            'tour_id' => $tour->id, 'order' => $orden, 'title' => 'Paso '.$orden, 'description' => 'x',
            'element_selector' => '.fi-sidebar', 'pre_action_selector' => $selector, 'position' => 'bottom',
            'created_at' => now(), 'updated_at' => now(),
        ]);
    }

    $ids = DB::table('onboarding_steps')->pluck('id', 'order')->all();
    $migracion = require MIGRACION_DE_SANEO;

    $migracion->up();

    expect(DB::table('onboarding_steps')->orderBy('order')->pluck('pre_action_selector', 'order')->all())->toBe([
        1 => '[data-tour-accion="ya-valido"]',
        2 => '[data-tour-accion="nav-registro"]',
        3 => null,
        4 => null,
        5 => null,
        6 => null,
    ])->and(DB::table('onboarding_steps')->where('element_selector', '.fi-sidebar')->count())->toBe(6);

    // El respaldo guarda los 3 valores descartados (y el original del convertido).
    $respaldo = DB::table('onboarding_steps_pre_accion_respaldo')->orderBy('id')->pluck('valor_original', 'id')->all();

    expect($respaldo)->toBe([
        $ids[2] => '[data-tour="nav-registro"]',
        $ids[3] => 'button[wire\\:click*="delete"]',
        $ids[4] => '.fi-modal button[type="submit"]',
        $ids[5] => '[data-tour="Con_Mayusculas"]',
    ]);

    // Idempotente: una segunda corrida no cambia nada ni pisa el respaldo.
    $migracion->up();

    expect(DB::table('onboarding_steps_pre_accion_respaldo')->orderBy('id')->pluck('valor_original', 'id')->all())
        ->toBe($respaldo);

    $migracion->down();

    expect(DB::table('onboarding_steps')->orderBy('order')->pluck('pre_action_selector', 'order')->all())
        ->toBe($heredados)
        ->and(Schema::hasTable('onboarding_steps_pre_accion_respaldo'))->toBeFalse()
        ->and(DB::table('onboarding_steps')->where('element_selector', '.fi-sidebar')->count())->toBe(6);
});

it('down() no pisa una pre-acción que alguien cambió después del saneo', function () {
    expect(is_file(MIGRACION_DE_SANEO))->toBeTrue();

    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    $originales = [1 => '[data-tour="nav-registro"]', 2 => '.fi-modal button', 3 => '#sin-cambios-posteriores'];

    foreach ($originales as $orden => $selector) {
        DB::table('onboarding_steps')->insert([
            'tour_id' => $tour->id, 'order' => $orden, 'title' => 'Paso', 'description' => 'x',
            'pre_action_selector' => $selector, 'position' => 'bottom', 'created_at' => now(), 'updated_at' => now(),
        ]);
    }

    $migracion = require MIGRACION_DE_SANEO;
    $migracion->up();

    // Después del saneo, alguien edita dos pasos: uno convertido y uno anulado.
    DB::table('onboarding_steps')->where('order', 1)->update(['pre_action_selector' => '[data-tour-accion="otro"]']);
    DB::table('onboarding_steps')->where('order', 2)->update(['pre_action_selector' => '[data-tour-accion="nuevo"]']);

    $migracion->down();

    expect(DB::table('onboarding_steps')->orderBy('order')->pluck('pre_action_selector', 'order')->all())->toBe([
        1 => '[data-tour-accion="otro"]',   // cambiado después: se respeta
        2 => '[data-tour-accion="nuevo"]',  // cambiado después: se respeta
        3 => '#sin-cambios-posteriores',    // sigue como lo dejó la migración (null): se restaura
    ])->and(Schema::hasTable('onboarding_steps_pre_accion_respaldo'))->toBeFalse();
});

it('después del saneo no queda ninguna pre-acción fuera de la lista blanca del modelo', function () {
    expect(is_file(MIGRACION_DE_SANEO))->toBeTrue();

    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    foreach (['[data-tour="uno"]', '#cualquiera', '[data-tour-accion="dos"]'] as $orden => $selector) {
        DB::table('onboarding_steps')->insert([
            'tour_id' => $tour->id, 'order' => $orden + 1, 'title' => 'Paso', 'description' => 'x',
            'pre_action_selector' => $selector, 'position' => 'bottom', 'created_at' => now(), 'updated_at' => now(),
        ]);
    }

    (require MIGRACION_DE_SANEO)->up();

    DB::table('onboarding_steps')->whereNotNull('pre_action_selector')->pluck('pre_action_selector')
        ->each(fn (string $selector) => expect(OnboardingStep::preAccionPermitida($selector))->toBe($selector));
});

it('el saneo se publica con el mismo tag que la migración de tablas', function () {
    $archivo = '2026_12_01_000001_sanear_pre_action_selector_de_onboarding.php';
    $publicaciones = ServiceProvider::pathsToPublish(HefestoOnboardingServiceProvider::class, 'onboarding-migrations');

    $origen = collect(array_keys($publicaciones))->first(fn (string $ruta): bool => str_ends_with($ruta, '/'.$archivo));

    expect($origen)->not->toBeNull()
        ->and(is_file((string) $origen))->toBeTrue()
        ->and($publicaciones[$origen])->toBe(database_path('migrations/'.$archivo));
});
```

(`publishes()` solo registra con `runningInConsole()`, que en Testbench es `true`; las claves son
`__DIR__.'/../database/migrations/…'` sin normalizar, por eso se compara el final de la ruta.)

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 4 --rojo '~/bin/carga-segura calidad-onboarding-t4 -- ./vendor/bin/pest tests/Http/SaneoDePreAccionTest.php'
bash $S/verificar.sh calidad-onboarding 4 '~/bin/carga-segura calidad-onboarding-t4 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding 4 '~/bin/carga-segura calidad-onboarding-t4 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Salida esperada: rojo con 4 fallos y el proceso de Pest termina normal (sin fatal): los tres primeros con
`Failed asserting that false is true` en `is_file(MIGRACION_DE_SANEO)`, el cuarto con
`Failed asserting that null is not null` (la clave no está en `pathsToPublish`). Luego suite completa verde (la
migración nueva también corre en el arranque de cada test, sobre la tabla vacía, y crea la tabla de respaldo vacía;
`RefreshDatabase` revierte el `down()` del test porque SQLite hace el DDL dentro de la transacción) y PHPStan sin
errores.

**Criterios de aceptación.** La migración es idempotente (correrla dos veces da lo mismo y no pisa el respaldo), no
pierde datos (todo valor cambiado queda en `onboarding_steps_pre_accion_respaldo` y `down()` lo restaura y elimina la
tabla), `down()` solo restaura las filas cuyo valor sigue siendo el que dejó la migración, no toca `element_selector` y no depende de clases del paquete. El README dice que se publica con
`--tag=onboarding-migrations`, NO recomienda `migrate --pretend` (en pretend los `SELECT` devuelven `[]` y `lazyById`
no recorre ninguna fila, así que no muestra nada útil) y da en su lugar esta consulta de conteo previa, para correr en
`php artisan tinker` antes de migrar:

```php
DB::table('onboarding_steps')->whereNotNull('pre_action_selector')->pluck('pre_action_selector')
    ->reject(fn (string $s): bool => preg_match('/\A\[data-tour-accion="[a-z0-9-]{1,64}"\]\z/', $s) === 1)
    ->count();
```

(cuántas filas cambiará la migración). El README también explica que la tabla de respaldo contiene texto escrito por
personas, que `migrate:rollback` la usa para restaurar y que se elimina a mano solo cuando el saneo esté revisado.
Y advierte en texto explícito: revertir esta migración REINTRODUCE en la base los selectores que se anularon por
inseguros (salvo los que alguien cambió después, que se respetan); el filtro del API (Tarea 2) los sigue sin entregar,
pero quedan en la base y la guarda del modelo no los revisa mientras nadie los edite.
Prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`.

## Tarea 5 — M-1: re-validación en el cliente antes de pulsar (módulo JS de referencia)

**Archivos:** `resources/js/onboarding-pre-accion.js` (nuevo), `src/HefestoOnboardingServiceProvider.php` (tag
`onboarding-js` → `resource_path('js/vendor/onboarding/pre-accion.js')`), `tests/Http/ContratoDelClienteTest.php`
(nuevo), `tests/js/pre-accion.test.mjs` (nuevo), `README.md`, `CHANGELOG.md`.

**Qué defiende y qué no.** La defensa efectiva de M-1 está en el servidor: la guarda al guardar (Tarea 1) y el filtro
del API (Tarea 2), que aplican a todo consumidor sin que haga nada. Este módulo JS es una capa EXTRA, opcional: el
paquete no lo carga en ninguna página; cada sistema consumidor lo publica (`--tag=onboarding-js`) y reemplaza su
propio `.click()` por su cuenta. Un consumidor que no lo adopte sigue protegido por el filtro del API. README y
CHANGELOG lo dicen así y dan el paso de adopción (publicar el tag, importar `pulsarPreAccion`, reemplazar
`document.querySelector(step.pre_action_selector).click()`, marcar en la vista con `data-tour-accion` solo pestañas y
enlaces de navegación).

**Contrato exacto** (JS plano, sin dependencias ni empaquetador; el paquete no tiene `package.json` y no se agrega).
El patrón termina con `(?![\s\S])` (fin absoluto de la cadena), no con `$`: así no depende de banderas (`m`) ni de
que quien lo copie a otro motor sepa cómo trata ese motor un salto de línea final.

```js
// Mismo patrón que OnboardingStep::PATRON_PRE_ACCION. La defensa efectiva es la
// del servidor (validación al guardar + filtro del API); esto es una capa extra
// que cada consumidor adopta por su cuenta.
export const PATRON_PRE_ACCION = /^\[data-tour-accion="[a-z0-9-]{1,64}"\](?![\s\S])/;

/**
 * Pulsa la pre-acción de un paso solo si es un ancla permitida. Devuelve true
 * si pulsó. Nunca pulsa dentro de un diálogo ni un control de envío.
 */
export function pulsarPreAccion(selector, raiz = document) {
    if (typeof selector !== 'string' || !PATRON_PRE_ACCION.test(selector)) {
        return false;
    }

    const destino = raiz.querySelector(selector);

    if (!destino || !destino.hasAttribute('data-tour-accion')) {
        return false;
    }

    if (destino.closest('dialog, [role="dialog"], [role="alertdialog"], .fi-modal')) {
        return false;
    }

    // `type === 'submit'` cubre también un <button> sin atributo type (su tipo
    // por omisión es submit) y un <input type="submit">.
    if (destino.type === 'submit' || destino.matches('[type="submit"], [disabled], [aria-disabled="true"]')) {
        return false;
    }

    destino.click();

    return true;
}
```

**Comportamiento según el elemento marcado con `data-tour-accion`:**
- Enlace (`<a>`) o pestaña (`<button type="button">`, `role="tab"`): se pulsa. Es el uso previsto (navegar o abrir
  una sección antes del paso). Un enlace navega con la sesión del usuario: por eso solo lo marca quien escribe la
  vista, nunca quien edita pasos.
- Control de envío (`<button>` sin `type`, `type="submit"`, `<input type="submit">`): no se pulsa (devuelve `false`).
- Cualquier elemento dentro de `<dialog>`, `role="dialog"`, `role="alertdialog"` o `.fi-modal`: no se pulsa, aunque
  lleve el atributo (cubre el botón de confirmar de un modal de acción destructiva).
- Deshabilitado (`disabled`, `aria-disabled="true"`): no se pulsa.

**Test de aceptación (hoy fallan ambos: el archivo no existe).** Dos capas: el test PHP fija la igualdad del patrón
con el del modelo y la publicación; el test de Node EJECUTA `pulsarPreAccion` con un DOM falso mínimo (sin navegador
ni dependencias, `node:test` + `node:assert` nativos; Node local v22.23, que detecta la sintaxis ESM de un `.js` sin
`package.json`). `tests/Http/ContratoDelClienteTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\HefestoOnboardingServiceProvider;
use Hefesto\Onboarding\Models\OnboardingStep;
use Illuminate\Support\ServiceProvider;

it('el módulo JS usa el mismo patrón que el modelo y no pulsa a ciegas', function () {
    $js = (string) file_get_contents(__DIR__.'/../../resources/js/onboarding-pre-accion.js');

    // '/\A…\z/' de PHP ↔ /^…(?![\s\S])/ de JavaScript: fin absoluto, sin `$`.
    $patronEnJs = str_replace(['\A', '\z'], ['^', '(?![\s\S])'], OnboardingStep::PATRON_PRE_ACCION);

    expect($js)->toContain('export const PATRON_PRE_ACCION = '.$patronEnJs.';')
        ->and($js)->not->toContain('"]$/')
        ->and($js)->toContain('export function pulsarPreAccion(')
        ->and($js)->toContain('PATRON_PRE_ACCION.test(selector)')
        ->and($js)->toContain("hasAttribute('data-tour-accion')")
        ->and($js)->toContain('[role="alertdialog"]')
        ->and($js)->toContain("destino.type === 'submit'")
        ->and(substr_count($js, '.click()'))->toBe(1);
});

it('el módulo JS se publica con su propio tag', function () {
    $publicaciones = ServiceProvider::pathsToPublish(HefestoOnboardingServiceProvider::class, 'onboarding-js');

    $origen = collect(array_keys($publicaciones))
        ->first(fn (string $ruta): bool => str_ends_with($ruta, '/resources/js/onboarding-pre-accion.js'));

    expect($origen)->not->toBeNull()
        ->and(is_file((string) $origen))->toBeTrue()
        ->and($publicaciones[$origen])->toBe(resource_path('js/vendor/onboarding/pre-accion.js'));
});
```

(El `publishes([...], 'onboarding-js')` va dentro del mismo `if ($this->app->runningInConsole())` que los otros dos.)

`tests/js/pre-accion.test.mjs` (importa el MISMO archivo que se publica; `pathsToPublish` del test PHP comprueba que
el origen publicado es ese archivo):

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PATRON_PRE_ACCION, pulsarPreAccion } from '../../resources/js/onboarding-pre-accion.js';

/** Elemento falso: solo lo que pulsarPreAccion consulta. */
function elemento({ atributos = { 'data-tour-accion': 'nav' }, type, enDialogo = false, deshabilitado = false } = {}) {
    return {
        clics: 0,
        type,
        hasAttribute: (nombre) => Object.hasOwn(atributos, nombre),
        closest: () => (enDialogo ? {} : null),
        matches: () => deshabilitado,
        click() { this.clics++; },
    };
}

function raizCon(destino) {
    const raiz = { consultas: 0, querySelector: () => { raiz.consultas++; return destino; } };
    return raiz;
}

test('rechaza un selector con salto de línea final sin consultar el DOM', () => {
    const destino = elemento();
    const raiz = raizCon(destino);

    assert.equal(PATRON_PRE_ACCION.test('[data-tour-accion="nav"]\n'), false);
    assert.equal(pulsarPreAccion('[data-tour-accion="nav"]\n', raiz), false);
    assert.equal(raiz.consultas, 0);
    assert.equal(destino.clics, 0);
});

test('rechaza selectores fuera de la lista blanca', () => {
    for (const selector of ['[data-tour="nav"]', '.fi-modal button', '[data-tour-accion="nav"], button', '', null]) {
        const destino = elemento();
        assert.equal(pulsarPreAccion(selector, raizCon(destino)), false, String(selector));
        assert.equal(destino.clics, 0);
    }
});

test('pulsa un enlace o pestaña marcados con data-tour-accion', () => {
    const enlace = elemento({ type: undefined });
    assert.equal(pulsarPreAccion('[data-tour-accion="nav"]', raizCon(enlace)), true);
    assert.equal(enlace.clics, 1);

    const pestana = elemento({ type: 'button' });
    assert.equal(pulsarPreAccion('[data-tour-accion="nav"]', raizCon(pestana)), true);
    assert.equal(pestana.clics, 1);
});

test('no pulsa un control de envío, aunque esté marcado', () => {
    const envio = elemento({ type: 'submit' }); // <button> sin type o type="submit"
    assert.equal(pulsarPreAccion('[data-tour-accion="nav"]', raizCon(envio)), false);
    assert.equal(envio.clics, 0);
});

test('no pulsa dentro de un diálogo ni deshabilitado ni sin el atributo', () => {
    for (const destino of [
        elemento({ enDialogo: true }),
        elemento({ deshabilitado: true }),
        elemento({ atributos: {} }),
    ]) {
        assert.equal(pulsarPreAccion('[data-tour-accion="nav"]', raizCon(destino)), false);
        assert.equal(destino.clics, 0);
    }

    assert.equal(pulsarPreAccion('[data-tour-accion="nav"]', raizCon(null)), false);
});
```

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 5 --rojo '~/bin/carga-segura calidad-onboarding-t5 -- ./vendor/bin/pest tests/Http/ContratoDelClienteTest.php'
bash $S/verificar.sh calidad-onboarding 5 --rojo '~/bin/carga-segura calidad-onboarding-t5 -- node --test tests/js/pre-accion.test.mjs'
bash $S/verificar.sh calidad-onboarding 5 '~/bin/carga-segura calidad-onboarding-t5 -- node --test tests/js/pre-accion.test.mjs'
bash $S/verificar.sh calidad-onboarding 5 '~/bin/carga-segura calidad-onboarding-t5 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding 5 '~/bin/carga-segura calidad-onboarding-t5 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
```

Salida esperada: rojo de Pest con 2 fallos; rojo de Node con `ERR_MODULE_NOT_FOUND` (el módulo no existe) y salida
distinta de 0; luego Node con 5 tests `ok` y salida 0, suite Pest completa verde y PHPStan sin errores.

**Criterios de aceptación.** Un solo `.click()` en el archivo, detrás de las comprobaciones; patrón con fin absoluto
`(?![\s\S])`, sin `$`; un valor con `\n` final se rechaza EJECUTANDO la función en Node; sin `package.json`, sin
navegador, sin dependencias npm. README y CHANGELOG dejan explícito que la defensa efectiva es la del servidor y que
el módulo es opcional, con el paso de adopción. Límite declarado: el CI de GitHub (`ci.yml`) no corre el test de Node
(no se toca el workflow en este plan); corre en la verificación local. Prohibido `CARGA_MAX*`; lo pesado con
`~/bin/carga-segura`.

## Tarea 6 — B-2: resetear el progreso de otro exige el permiso de edición

**Archivos:** `src/Http/Controllers/OnboardingController.php`, `tests/Http/ResetDeTercerosTest.php` (nuevo),
`tests/Http/OnboardingControllerTest.php` (solo el caso de `:119-140`), `config/onboarding.php` (comentario de
`permiso_administrar`), `CHANGELOG.md`.

**Contrato exacto.** En `reset()` (`:166`), `$this->puedeAdministrar($user)` se reemplaza por:

```php
private function puedeResetearAOtros(Authenticatable $user): bool
{
    // Borrar el progreso de otra persona es una escritura: manda la misma regla
    // que en el panel (OnboardingProgressPolicy::deleteAny).
    return $user instanceof Authorizable && $user->can('deleteAny', OnboardingProgress::class);
}
```

Sin ese permiso el comportamiento no cambia: `user_id` se ignora y se resetea el progreso propio (200). `tour()` y
`puedeCompletar()` siguen usando `puedeAdministrar()`. En el test existente «deja resetear el progreso de otro usuario
a quien sí tiene el permiso» (`:119`), el admin recibe ADEMÁS `update_onboarding_tour` (crear ambos permisos); no se
cambia ninguna otra aserción.

**Test de aceptación (hoy falla el 1.º).** `tests/Http/ResetDeTercerosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Onboarding\Models\OnboardingProgress;
use Hefesto\Onboarding\Models\OnboardingTour;
use Hefesto\Onboarding\Tests\Fixtures\Usuario;
use Spatie\Permission\Models\Permission;

/** @return array{0: OnboardingTour, 1: Usuario} */
function tourConProgresoDeUnaVictima(): array
{
    Permission::create(['name' => 'view_any_onboarding_tour']);
    Permission::create(['name' => 'update_onboarding_tour']);

    $tour = OnboardingTour::create([
        'name' => 'Recorrido', 'system' => 'default', 'role' => 'administrador', 'surface' => 'panel', 'active' => true,
    ]);

    $victima = Usuario::create(['name' => 'Víctima', 'email' => 'victima@example.com', 'password' => bcrypt('x')]);

    OnboardingProgress::create([
        'user_id' => $victima->id, 'tour_id' => $tour->id, 'completed' => true, 'completed_at' => now(),
    ]);

    return [$tour, $victima];
}

it('quien solo puede listar tours resetea su propio progreso, no el de otra persona', function () {
    [$tour, $victima] = tourConProgresoDeUnaVictima();

    $lector = Usuario::create(['name' => 'Lector', 'email' => 'lector@example.com', 'password' => bcrypt('x')]);
    $lector->givePermissionTo('view_any_onboarding_tour');

    OnboardingProgress::create([
        'user_id' => $lector->id, 'tour_id' => $tour->id, 'completed' => true, 'completed_at' => now(),
    ]);

    $this->actingAs($lector)
        ->postJson('/api/onboarding/reset', ['tour_id' => $tour->id, 'user_id' => $victima->id])
        ->assertOk();

    expect(OnboardingProgress::where('user_id', $lector->id)->exists())->toBeFalse()   // user_id ignorado: se borra el propio
        ->and(OnboardingProgress::where('user_id', $victima->id)->exists())->toBeTrue(); // hoy: false
});

it('quien puede editar tours sí resetea el progreso de otra persona', function () {
    [$tour, $victima] = tourConProgresoDeUnaVictima();

    $editor = Usuario::create(['name' => 'Editor', 'email' => 'editor@example.com', 'password' => bcrypt('x')]);
    $editor->givePermissionTo(['view_any_onboarding_tour', 'update_onboarding_tour']);

    $this->actingAs($editor)
        ->postJson('/api/onboarding/reset', ['tour_id' => $tour->id, 'user_id' => $victima->id])
        ->assertOk();

    expect(OnboardingProgress::where('user_id', $victima->id)->exists())->toBeFalse();
});
```

**Verificación.**

```bash
bash $S/verificar.sh calidad-onboarding 6 --rojo '~/bin/carga-segura calidad-onboarding-t6 -- ./vendor/bin/pest tests/Http/ResetDeTercerosTest.php'
bash $S/verificar.sh calidad-onboarding 6 '~/bin/carga-segura calidad-onboarding-t6 -- ./vendor/bin/pest'
bash $S/verificar.sh calidad-onboarding final '~/bin/carga-segura calidad-onboarding-final -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash $S/verificar.sh calidad-onboarding final '~/bin/carga-segura calidad-onboarding-final -- ./vendor/bin/pint --test'
bash $S/verificar.sh calidad-onboarding final '~/bin/carga-segura calidad-onboarding-final -- ./vendor/bin/pest'
```

Salida esperada: rojo con 1 fallo (hoy se borra el progreso de la víctima y el del lector queda); al final, suite completa verde, PHPStan
nivel 8 sin errores y Pint limpio.

**Criterios de aceptación.** El controlador no escribe el nombre del permiso: delega en la policy registrada por el
provider; el controlador sigue sin nombrar Filament ni Spatie. Prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`.

## Fuera de alcance

- B-1 (tours de superficie nula), B-3 (oráculo por validación) y B-4 (correo en el listado de progreso).
- Restringir `element_selector`.
- XSS por `tour.name`: en ESTE paquete no hay sink. Comprobado el 1-dic en el worktree: no existen `public/` ni
  `resources/` (ni JS ni vistas Blade), y `grep -rnE "innerHTML|\{!!|HtmlString|->html\(" src` no da ningún uso
  (las dos coincidencias de `innerHTML` son comentarios en `OnboardingController.php:101` y `OnboardingStep.php:16`).
  `tour.name` sale solo como dato JSON en `OnboardingController.php:94`; el panel lo muestra con columnas/inputs de
  Filament, que escapan. El módulo JS de la Tarea 5 no toca `tour.name`. Si un consumidor lo pinta con `innerHTML`,
  el sink está en su repo (p. ej. `hefesto-scaffold/public/js/onboarding.js`) y se trata allí.
- Adoptar el módulo JS en los sistemas consumidores y la copia del módulo en `hefesto-scaffold` (otro repo; allí
  trabaja otra sesión en `fix/onboarding-reset-permiso`). Aquí solo se entrega el módulo de referencia, opcional: la
  defensa efectiva es la validación al guardar (Tarea 1) más el filtro del API (Tarea 2), ambas en el servidor.
- Agregar el test de Node al `ci.yml` o al `Makefile` (corre solo en la verificación local de la Tarea 5).
- Arnés de panel para probar el RelationManager con Livewire (lo trae la rama ajena `plan/hefesto-laravel-onboarding`).
- Subir versiones de Filament, Laravel, Spatie o de cualquier dependencia; `composer update`; `package.json`.
- Archivos `.env`, pantallas nuevas, tags, releases, push y PR.

PLAN_LISTO
