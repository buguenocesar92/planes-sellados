# Plan: Seguridad — la evidencia de terreno (audio, fotos y procedimientos) se ve en el panel

Slug: `evidencia-en-el-panel`. Repo `seguridad-graneros` (Laravel 13, Filament 5.11, Livewire 4.4). Base: `b655c70c`. Sólo panel; sin migraciones ni permisos nuevos.

## Diagnóstico

### El caso (producción, 17-nov)

Un patrullero abrió desde la app el procedimiento `P2026-000001` (`incidente_id = NULL`, ronda 3) con 1 foto y 1 audio de 3,6 s ya transcrito, y después apretó pánico (incidente `2026-000004`). En el panel «no hay nada registrado»:

- **Ficha del incidente, fotos.** `app/Filament/Resources/Incidentes/RelationManagers/FotosAdjuntasRelationManager.php:28` usa la relación `fotosAdjuntas` (`IncidenteFoto`, `app/Models/Incidente.php:497`) y en `:63` dice «Sin fotos adjuntas». Las fotos de la patrulla son `ProcedimientoFoto` y no pasan por ahí.
- **Ficha del incidente, audio.** `app/Filament/Widgets/CronologiaDeAudio.php:96` filtra `->where('incidente_id', $this->record->id)`; el texto «Este incidente no tiene audio grabado.» está en `resources/views/filament/widgets/cronologia-de-audio.blade.php:7`. El audio del caso tiene sólo `procedimiento_id`.
- **Ficha del procedimiento.** `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:144-148` muestra las fotos, pero `app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php` no monta ningún widget y `Procedimiento` no tiene relación con sus audios (`app/Models/Procedimiento.php:376-398` declara `pasos`, `derivaciones`, `infracciones` y `fotos`). El widget tipa `public ?Incidente $record` (`CronologiaDeAudio.php:56`) y sólo cuelga de `EditIncidente.php:141-146` y `ViewIncidente.php:52-57`. **El audio de un procedimiento sin incidente no se ve en ninguna pantalla.**
- **Nada lleva de la ficha del incidente ni de la del turno a los procedimientos.** `IncidenteResource.php:107-113` registra sólo `FotosAdjuntasRelationManager`; `TurnoResource.php:55-60` no registra ninguno (y `Turno` no tiene relación `procedimientos`).

### El vínculo real incidente ↔ ronda ↔ procedimiento (verificado en el esquema)

- `procedimientos.ronda_id` (obligatorio) → `rondas.turno_id` → `turnos`. `procedimientos.incidente_id` es opcional (`Procedimiento::abrir()`, `app/Models/Procedimiento.php:93-125`). `Procedimiento::turno()` ya existe como `hasOneThrough` (`:334`).
- `audios_de_terreno` tiene `incidente_id` y `procedimiento_id` opcionales y `turno_id` obligatorio (`database/migrations/2026_09_21_200000_crear_audios_de_terreno_y_transcripciones.php:35-39`, con índice en `procedimiento_id`, `:62`). La API guarda el audio de un procedimiento con el `incidente_id` **del procedimiento** (`app/Http/Controllers/Api/AudioController.php:65-88`): si el procedimiento no tiene incidente, el audio queda sólo con `procedimiento_id`.
- **El incidente de pánico NO guarda ronda, móvil ni vehículo.** Guarda el turno que lo pidió: `incidentes.turno_origen_id` (migración `2026_10_29_210000_agregar_turno_origen_id_a_incidentes.php`), que escribe únicamente `App\Services\Despacho\RegistroDePanico::registrar()` (`:95`), junto con `registrado_por_user_id`. «El móvil» en este sistema es el turno (la dotación en la calle); el vehículo sale del tramo vigente del turno.
- **Decisión:** la ronda del pánico se **deduce**, sin columna nueva: es la ronda de `turno_origen_id` que estaba abierta cuando nació el incidente (`iniciada_en <= incidentes.created_at` y `finalizada_en` nulo o `>= created_at`; desempate por `id`, como `Turno::rondaVigente()`, `app/Models/Turno.php:850`). Si el pánico se pidió entre dos rondas, o el incidente no es un pánico de patrulla (`turno_origen_id` nulo), la sección se limita a los procedimientos ligados por `incidente_id`. **No hay migración.**

### Autorización que ya existe (y lo que se ajusta)

- El audio se sirve por `GET /audios/{ruta}` (`routes/web.php:240`, middleware `auth` + `mfa`) en `AudioPrivadoController::ver()`, que corre `AudioDeTerrenoPolicy::view` y deja rastro en `activity('audios')` (`app/Http/Controllers/AudioPrivadoController.php:33-74`). La descarga va por URL firmada de un minuto (`routes/web.php:245`). **No se agrega ninguna ruta.**
- `AudioDeTerrenoPolicy::view` (`app/Policies/AudioDeTerrenoPolicy.php:26-42`) concede con `escuchar_audio_de_terreno`, a quien grabó y a la dotación del turno. Hoy NO mira si quien escucha puede ver el procedimiento: con la ficha del procedimiento como nuevo punto de entrada, un usuario con `escuchar_audio_de_terreno` y sin `view_procedimiento` oiría el audio de un procedimiento que no puede abrir con sólo conocer la ruta. Se cierra en la policy (Tarea 1): para un audio que cuelga **sólo** de un procedimiento, la rama del permiso exige además `view_procedimiento`. Las ramas de quien grabó y de la dotación no cambian (es un derecho del funcionario, ver el docblock de la policy), y el audio de un incidente queda exactamente como está.
- Ningún rol sembrado pierde nada: `RolesSeeder.php:62-85` da `view_procedimiento` y `widget_cronologia_de_audio` a todo rol del panel (`$lectura`), y `escuchar_audio_de_terreno` sólo a supervisor y jefatura.
- `PoliciesCubrenTodoTest` lee los permisos de la policy con una regex sobre `can('…')` literales: el nuevo va como literal `can('view_procedimiento')`.
- El proyecto tiene el lazy loading deshabilitado fuera de producción (`app/Providers/AppServiceProvider.php:841`): toda relación que se lea tiene que venir cargada.

### Comprobado antes de sellar

Los fragmentos y los tres archivos de test de este plan se aplicaron sobre una copia desechable del worktree (fuera del repo, sin tocar la rama) y se corrieron con `seg-test.sh`:

- Los tres archivos nuevos en verde (30 pruebas). Contra el código de `b655c70c`, el de la Tarea 1 falla en 13 de 15 (las 2 que pasan son guardas de regresión: quien grabó sigue oyendo, y el audio de un incidente no cambia).
- Las dos pruebas «sin N+1» detectan de verdad el defecto: cambiando `counts('fotos')` por un conteo por fila, fallan (14 consultas contra 8).
- 85 archivos de test que tocan incidentes, turnos, procedimientos, audio, policies y arquitectura del panel (759 pruebas) siguen en verde sin modificarse. PHPStan nivel 8 sin errores y Pint sin cambios.
- La suite COMPLETA no se corrió hasta el final en la copia: es la compuerta `final` del constructor.

El constructor aplica los fragmentos TAL CUAL; no hay nada que diseñar.

### Reglas de ejecución para el constructor (valen para todas las tareas)

1. Definir una vez, en la raíz del worktree:
   ```bash
   S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
   ```
2. Los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" …` (stack efímero propio). Nunca `php artisan test` ni `./vendor/bin/pest` directo.
3. Cada comando de verificación se corre con `verificar.sh`, UNO POR UNO, en primer plano, copiado tal cual. Nada en segundo plano ni en paralelo.
4. TDD estricto: primero el archivo de test (literal, como está acá), se corre en rojo con `--rojo`, después el código, después en verde.
5. Los diffs de este plan se aplican a mano o con `git apply`; el resultado tiene que ser idéntico al diff. No «mejorar» nombres, textos ni firmas: los tests comparan textos exactos.
6. No se lee ni se modifica `.env`. No se crean migraciones, permisos, rutas ni seeders. No se toca nada fuera de los archivos que cada tarea nombra, ni la skill del arquitecto.
7. Commits: uno por tarea, en español, Conventional Commits, sin ninguna línea de atribución a una IA (ni `Co-Authored-By` ni enlaces de sesión). Los archivos nuevos se agregan con `git add -- <ruta>` y se commitea con `git commit --only -- <rutas>`.
8. Si un comando que debería dar verde da rojo dos veces seguidas con el código de este plan aplicado tal cual, escribir `bloqueo.md` con la salida y detenerse: no reescribir el test para que pase.

## Patrones de diseño (Refactoring Guru)

**No**. Es generalizar un widget que ya existe para que acepte otro dueño, dos tablas de sólo lectura que comparten una misma configuración de columnas (una clase `configure()`, el patrón que el repo ya usa en `Tables/`) y una condición más en una policy: no hay jerarquía ni variación que justifique un patrón.

Razón: reutilización directa de piezas existentes; introducir Strategy o un «dueño polimórfico» para dos casos sería sobre-ingeniería.

## Tarea 1: la ficha del procedimiento muestra su audio (la cronología acepta un procedimiento)

**Archivos**

- Nuevo: `tests/Feature/AudioEnLaFichaDelProcedimientoTest.php`
- Modificados: `app/Models/Procedimiento.php`, `app/Policies/AudioDeTerrenoPolicy.php`, `app/Filament/Widgets/CronologiaDeAudio.php`, `resources/views/filament/widgets/cronologia-de-audio.blade.php`, `app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php`, `app/Http/Controllers/AudioPrivadoController.php`

**Contrato**

- `Procedimiento::audios(): HasMany<AudioDeTerreno>`.
- `CronologiaDeAudio::$record` pasa a `Incidente|Procedimiento|null`. Todas sus consultas y acciones (listar, descargar, retener, levantar retención) se acotan con `columnaDelExpediente()`: `procedimiento_id` si el registro es un procedimiento, `incidente_id` si no. No se duplica el componente ni la vista.
- En la ficha del procedimiento la sección se titula «Audio» y el vacío dice «Este procedimiento no tiene audio grabado.»; en la del incidente sigue «Cronología de audio» y «Este incidente no tiene audio grabado.».
- `AudioDeTerrenoPolicy::view` y `::download`: para un audio con `procedimiento_id` y sin `incidente_id`, la rama del permiso exige además `can('view_procedimiento')`. Quien grabó y la dotación siguen igual. El widget replica la regla en `tienePermisoDeEscucha()` (no una consulta por tramo).
- `ViewProcedimiento::getFooterWidgets()` devuelve `[CronologiaDeAudio::class]`. El widget conserva `HasWidgetShield` (`widget_cronologia_de_audio`).
- La bitácora de reproducción y de entrega agrega `procedimiento_id` (un id, no un dato personal).

**Paso 1 — el test, primero.** Crear `tests/Feature/AudioEnLaFichaDelProcedimientoTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Filament\Resources\Procedimientos\Pages\ViewProcedimiento;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Widgets\CronologiaDeAudio;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\TipoProcedimiento;
use App\Models\Transcripcion;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * El audio de un procedimiento SIN incidente (caso real del 17-nov: P2026-000001,
 * una foto y un tramo de 3,6 s ya transcrito) no se veía en ninguna pantalla del
 * panel: la cronología filtraba por `incidente_id` y sólo colgaba de la ficha
 * del incidente. Ahora el mismo widget cuelga también de la ficha del
 * procedimiento, acotado a ese procedimiento.
 *
 * Quién lo oye: `escuchar_audio_de_terreno` Y poder ver el procedimiento; o
 * haberlo grabado; o haber ido en la dotación de ese turno. Nunca por adivinar
 * la URL.
 */
beforeEach(function () {
    Storage::fake('privado');
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = usuarioConRol(Roles::OPERADOR);
    $this->patrullero = User::factory()->create(['name' => 'Patrullero Soto']);

    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->procedimiento = Procedimiento::abrir($this->turno->iniciarRonda(), TipoProcedimiento::factory()->create(), $this->patrullero);
    $this->procedimiento->fotos()->create(['ruta' => 'procedimientos/p1.jpg']);

    $this->tramo = AudioDeTerreno::factory()->create([
        'incidente_id' => null,
        'procedimiento_id' => $this->procedimiento->id,
        'turno_id' => $this->turno->id,
        'grabado_por_user_id' => $this->patrullero->id,
        'ruta' => 'audios/p1.ogg',
        'capturado_en' => now()->setTime(14, 3, 11),
        'recibido_en' => now()->setTime(14, 3, 20),
        'duracion_ms' => 3_600,
    ]);
    Storage::disk('privado')->put('audios/p1.ogg', 'OggS'.str_repeat("\x00", 40));
    Transcripcion::factory()->lista('Control preventivo en la plaza, sin novedad.')->create(['audio_de_terreno_id' => $this->tramo->id]);
});

/** Oye audio y ve la sección, pero NO puede ver procedimientos. */
function oyenteSinProcedimientos(): User
{
    $usuario = User::factory()->create();
    $usuario->givePermissionTo(['escuchar_audio_de_terreno', 'descargar_audio_de_terreno', 'widget_cronologia_de_audio']);

    return $usuario;
}

it('la ficha de un procedimiento sin incidente muestra su foto y su audio', function () {
    expect($this->procedimiento->incidente_id)->toBeNull();

    $this->actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->get(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]))
        ->assertOk()
        ->assertSee($this->procedimiento->folio)
        ->assertSee('Ver foto')
        ->assertSeeLivewire(CronologiaDeAudio::class)
        ->assertSee('14:03')
        ->assertSee('3 s')
        ->assertSee('Patrullero Soto')
        ->assertSee('Control preventivo en la plaza, sin novedad.')
        ->assertSee('<audio', false)
        ->assertSee(route('audios.ver', ['ruta' => 'audios/p1.ogg']), false);
});

it('la cronología cuelga del pie de la ficha del procedimiento', function () {
    $pagina = new ViewProcedimiento;
    $metodo = new ReflectionMethod($pagina, 'getFooterWidgets');

    expect($metodo->invoke($pagina))->toContain(CronologiaDeAudio::class);
});

it('en la ficha del procedimiento la sección se llama Audio y sólo trae los tramos de ESE procedimiento', function () {
    $otro = Procedimiento::factory()->create();
    AudioDeTerreno::factory()->create([
        'procedimiento_id' => $otro->id,
        'capturado_en' => now()->setTime(16, 45, 0),
        'recibido_en' => now()->setTime(16, 45, 5),
    ]);

    Livewire::actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->assertSee('Audio')
        ->assertDontSee('Cronología de audio')
        ->assertSee('14:03')
        ->assertSee('Transcripción automática — el audio es el registro')
        ->assertDontSee('16:45')
        ->assertDontSee('<textarea', false)
        ->assertDontSee('wire:model', false);
});

it('un procedimiento sin audio lo dice con todas sus letras', function () {
    $sinAudio = Procedimiento::factory()->create();

    Livewire::actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->test(CronologiaDeAudio::class, ['record' => $sinAudio])
        ->assertSee('Este procedimiento no tiene audio grabado.')
        ->assertDontSee('<audio', false);
});

it('un tramo todavía sin transcribir muestra su estado, no un texto vacío', function () {
    $pendiente = Procedimiento::factory()->create();
    $tramo = AudioDeTerreno::factory()->create(['procedimiento_id' => $pendiente->id]);
    Transcripcion::factory()->create(['audio_de_terreno_id' => $tramo->id]);

    Livewire::actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->test(CronologiaDeAudio::class, ['record' => $pendiente])
        ->assertSee('Pendiente de transcribir');
});

it('el operador ve que el procedimiento tiene audio, pero no lo oye ni lo lee', function () {
    Livewire::actingAs($this->operador)
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->assertSee('14:03')
        ->assertSee('3 s')
        ->assertDontSee('Control preventivo en la plaza')
        ->assertDontSee('<audio', false)
        ->assertSee('Solo supervisores y jefatura pueden escuchar este audio');
});

it('quien no puede ver procedimientos no abre la ficha ni oye el audio pidiendo la URL', function () {
    $oyente = oyenteSinProcedimientos();
    expect($oyente->can('view_procedimiento'))->toBeFalse();

    $this->actingAs($oyente)
        ->get(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]))
        ->assertForbidden();

    $this->actingAs($oyente)
        ->get('/audios/audios/p1.ogg')
        ->assertForbidden();

    expect($oyente->can('view', $this->tramo))->toBeFalse()
        ->and($oyente->can('download', $this->tramo))->toBeFalse()
        ->and(Activity::query()->where('log_name', 'audios')->count())->toBe(0);
});

it('quien no puede ver procedimientos tampoco saca el audio montando el widget a mano', function () {
    Livewire::actingAs(oyenteSinProcedimientos())
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->assertDontSee('Control preventivo en la plaza')
        ->assertDontSee('<audio', false)
        ->assertDontSee('audios/p1.ogg');
});

it('el supervisor oye el audio del procedimiento y la reproducción queda en la bitácora con el procedimiento', function () {
    $supervisor = usuarioConRol(Roles::SUPERVISOR);

    $respuesta = $this->actingAs($supervisor)->get('/audios/audios/p1.ogg')->assertOk();

    expect($respuesta->headers->get('Cache-Control'))->toContain('no-store');

    $rastro = Activity::query()->where('log_name', 'audios')->latest('id')->firstOrFail();

    expect($rastro->description)->toBe('escuchó un audio de terreno')
        ->and($rastro->causer_id)->toBe($supervisor->id)
        ->and($rastro->properties['procedimiento_id'])->toBe($this->procedimiento->id)
        ->and($rastro->properties['incidente_id'])->toBeNull();
});

it('quien grabó oye su audio aunque no entre al panel de procedimientos', function () {
    expect($this->patrullero->can('view_procedimiento'))->toBeFalse()
        ->and($this->patrullero->can('escuchar_audio_de_terreno'))->toBeFalse();

    $this->actingAs($this->patrullero)
        ->get('/audios/audios/p1.ogg')
        ->assertOk();
});

it('el audio de un incidente sigue como estaba: no exige ver procedimientos', function () {
    $oyente = oyenteSinProcedimientos();
    $incidente = Incidente::factory()->create();

    $soloIncidente = AudioDeTerreno::factory()->create(['incidente_id' => $incidente->id, 'ruta' => 'audios/i1.ogg']);
    $deAmbos = AudioDeTerreno::factory()->create([
        'incidente_id' => $incidente->id,
        'procedimiento_id' => Procedimiento::factory()->create(['incidente_id' => $incidente->id])->id,
        'ruta' => 'audios/i2.ogg',
    ]);
    Storage::disk('privado')->put('audios/i1.ogg', 'OggS');
    Storage::disk('privado')->put('audios/i2.ogg', 'OggS');

    expect($oyente->can('view', $soloIncidente))->toBeTrue()
        ->and($oyente->can('view', $deAmbos))->toBeTrue()
        ->and($oyente->can('download', $soloIncidente))->toBeTrue();

    $this->actingAs($oyente)->get('/audios/audios/i1.ogg')->assertOk();
    $this->actingAs($oyente)->get('/audios/audios/i2.ogg')->assertOk();
});

it('descargar un tramo de OTRO procedimiento no se puede aunque se adivine el id', function () {
    $ajeno = AudioDeTerreno::factory()->create(['procedimiento_id' => Procedimiento::factory()->create()->id]);

    Livewire::actingAs(usuarioConRol(Roles::JEFATURA))
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->callAction('descargar', ['motivo' => 'Oficio 123', 'destinatario' => 'Fiscalía Local de Rancagua'], ['audio' => $ajeno->id])
        ->assertNotified('Ese audio no es de este procedimiento.')
        ->assertNoRedirect();
});

it('la jefatura entrega una copia del audio del procedimiento por la URL firmada', function () {
    Livewire::actingAs(usuarioConRol(Roles::JEFATURA))
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->callAction('descargar', ['motivo' => 'Oficio 123', 'destinatario' => 'Fiscalía Local de Rancagua'], ['audio' => $this->tramo->id])
        ->assertHasNoErrors()
        ->assertRedirect();
});

it('retener la grabación de un procedimiento toca sólo sus tramos y deja rastro', function () {
    $supervisor = usuarioConRol(Roles::SUPERVISOR);
    $ajeno = AudioDeTerreno::factory()->create([
        'procedimiento_id' => Procedimiento::factory()->create()->id,
        'grabacion_id' => $this->tramo->grabacion_id,
        'orden' => 2,
    ]);

    Livewire::actingAs($supervisor)
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->callAction('retener', ['motivo' => 'Sumario 45', 'revisar_el' => now()->addMonth()->toDateString()], ['grabacion' => $this->tramo->grabacion_id])
        ->assertHasNoErrors()
        ->assertNotified('Grabación retenida');

    expect($this->tramo->refresh()->estaRetenido())->toBeTrue()
        ->and($ajeno->refresh()->estaRetenido())->toBeFalse();

    $rastro = Activity::query()->where('log_name', 'audios')->where('description', 'retuvo una grabación de terreno')->firstOrFail();

    expect($rastro->properties['procedimiento_id'])->toBe($this->procedimiento->id)
        ->and($rastro->properties->has('incidente_id'))->toBeFalse();
});

it('la cronología de un procedimiento con 10 tramos no dispara una consulta por tramo', function () {
    for ($orden = 2; $orden <= 11; $orden++) {
        AudioDeTerreno::factory()->create([
            'procedimiento_id' => $this->procedimiento->id,
            'turno_id' => $this->turno->id,
            'grabado_por_user_id' => $this->patrullero->id,
            'grabacion_id' => $this->tramo->grabacion_id,
            'orden' => $orden,
        ]);
    }

    $operador = $this->operador;

    DB::enableQueryLog();

    Livewire::actingAs($operador)
        ->test(CronologiaDeAudio::class, ['record' => $this->procedimiento])
        ->assertOk();

    expect(count(DB::getQueryLog()))->toBeLessThan(10);
});
```

Correrlo en rojo (tiene que fallar: el widget no acepta un procedimiento y la policy todavía concede; fallan 13 de las 15 pruebas):

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AudioEnLaFichaDelProcedimientoTest.php'
```

**Paso 2 — `app/Models/Procedimiento.php`.** Agregar, justo antes del docblock `/** @param Builder<self> $consulta */` de `scopeAbiertos()` (al final de la clase):

```php
    /**
     * Los tramos de audio grabados en este procedimiento. Los muestra la
     * ficha (`CronologiaDeAudio`) con sus propios permisos; los listados sólo
     * los cuentan (`withCount`).
     *
     * @return HasMany<AudioDeTerreno, $this>
     */
    public function audios(): HasMany
    {
        return $this->hasMany(AudioDeTerreno::class);
    }
```

**Paso 3 — `app/Policies/AudioDeTerrenoPolicy.php`.**

```diff
--- a/app/Policies/AudioDeTerrenoPolicy.php
+++ b/app/Policies/AudioDeTerrenoPolicy.php
@@ -25,7 +25,7 @@
 
     public function view(AuthUser $authUser, AudioDeTerreno $audio): bool
     {
-        if ($authUser->can('escuchar_audio_de_terreno')) {
+        if ($authUser->can('escuchar_audio_de_terreno') && $this->alcanzaElExpediente($authUser, $audio)) {
             return true;
         }
 
@@ -43,11 +43,27 @@
 
     public function download(AuthUser $authUser, AudioDeTerreno $audio): bool
     {
-        return $authUser->can('descargar_audio_de_terreno');
+        return $authUser->can('descargar_audio_de_terreno') && $this->alcanzaElExpediente($authUser, $audio);
     }
 
     public function retain(AuthUser $authUser, AudioDeTerreno $audio): bool
     {
         return $authUser->can('retener_audio_de_terreno');
     }
+
+    /**
+     * Un audio que cuelga SÓLO de un procedimiento se escucha desde la ficha de
+     * ese procedimiento: quien no puede abrirla tampoco lo oye ni se lo lleva
+     * pidiendo la URL a mano. El de un incidente sigue como estaba. No toca el
+     * derecho de quien grabó ni de la dotación: esas dos ramas de `view` no
+     * pasan por acá.
+     */
+    private function alcanzaElExpediente(AuthUser $authUser, AudioDeTerreno $audio): bool
+    {
+        if ($audio->procedimiento_id === null || $audio->incidente_id !== null) {
+            return true;
+        }
+
+        return $authUser->can('view_procedimiento');
+    }
 }
```

**Paso 4 — `app/Filament/Widgets/CronologiaDeAudio.php`.** Son reemplazos mecánicos de `incidente_id` por la columna del expediente, más cuatro métodos chicos. No cambia ninguna acción ni ningún permiso de las acciones.

```diff
--- a/app/Filament/Widgets/CronologiaDeAudio.php
+++ b/app/Filament/Widgets/CronologiaDeAudio.php
@@ -7,6 +7,7 @@
 use App\Enums\EstadoDeTranscripcion;
 use App\Models\AudioDeTerreno;
 use App\Models\Incidente;
+use App\Models\Procedimiento;
 use App\Models\Transcripcion;
 use App\Support\ObligatorioSinBurbujaNativa;
 use BezhanSalleh\FilamentShield\Traits\HasWidgetShield;
@@ -25,8 +26,8 @@
 use Illuminate\Support\Facades\URL;
 
 /**
- * La cronología de audio de un incidente (spec §3.1): una tarjeta por
- * grabación, una línea por tramo.
+ * La cronología de audio de un incidente o de un procedimiento (spec §3.1):
+ * una tarjeta por grabación, una línea por tramo.
  *
  * `HasWidgetShield` es obligatorio: sin el trait el widget se muestra SIEMPRE,
  * ignorando el permiso que Shield genera para él (`widget_cronologia_de_audio`).
@@ -52,8 +53,12 @@
     /** Con la página, no en diferido: es una lista corta y evita el salto de layout. */
     protected static bool $isLazy = false;
 
-    /** Lo monta `EditIncidente::getWidgetData()` (`['record' => $this->getRecord()]`). */
-    public ?Incidente $record = null;
+    /**
+     * El expediente dueño del audio: un incidente o un procedimiento. Lo monta la
+     * ficha (`getWidgetData()` → `['record' => $this->getRecord()]`). Todas las
+     * consultas del widget se acotan a él con `columnaDelExpediente()`.
+     */
+    public Incidente|Procedimiento|null $record = null;
 
     /**
      * Se rehace cuando llega un tramo o termina una transcripción: los dos
@@ -71,6 +76,39 @@
         ];
     }
 
+    /** La columna de `audios_de_terreno` que apunta al expediente de esta ficha. */
+    private function columnaDelExpediente(): string
+    {
+        return $this->record instanceof Procedimiento ? 'procedimiento_id' : 'incidente_id';
+    }
+
+    /** Cómo se nombra el expediente en los textos: «incidente» o «procedimiento». */
+    public function expediente(): string
+    {
+        return $this->record instanceof Procedimiento ? 'procedimiento' : 'incidente';
+    }
+
+    /** El título de la sección: en la ficha del procedimiento es «Audio». */
+    public function titulo(): string
+    {
+        return $this->record instanceof Procedimiento ? 'Audio' : 'Cronología de audio';
+    }
+
+    /**
+     * `escuchar_audio_de_terreno` alcanza en la ficha del incidente. En la del
+     * procedimiento exige además poder ver ESE procedimiento: es la misma regla
+     * de `AudioDeTerrenoPolicy::view` para un audio que cuelga sólo de un
+     * procedimiento.
+     */
+    private function tienePermisoDeEscucha(mixed $usuario): bool
+    {
+        if ($usuario === null || ! $usuario->can('escuchar_audio_de_terreno')) {
+            return false;
+        }
+
+        return ! $this->record instanceof Procedimiento || $usuario->can('view', $this->record);
+    }
+
     /** La marca, tal cual va en pantalla, en el PDF y en cualquier exportación. */
     public function marca(): string
     {
@@ -93,7 +131,7 @@
 
         $audios = AudioDeTerreno::query()
             ->with(['transcripcion', 'grabadoPor', 'turno.ocupantes'])
-            ->where('incidente_id', $this->record->id)
+            ->where($this->columnaDelExpediente(), $this->record->id)
             ->orderBy('capturado_en')
             ->orderBy('orden')
             ->get();
@@ -101,7 +139,7 @@
         // Resuelve permisos de escucha una sola vez, sin una consulta por tramo.
         // Replica `AudioDeTerrenoPolicy::view` para no pagar una query por tramo.
         // `PoliciesCubrenTodoTest` y `PermisosDeAudioTest` siguen cubriendo la policy.
-        $tienePermiso = $usuario !== null && $usuario->can('escuchar_audio_de_terreno');
+        $tienePermiso = $this->tienePermisoDeEscucha($usuario);
         $turnoIdsDelUsuario = [];
         if ($usuario !== null) {
             $turnoIdsDelUsuario = $audios
@@ -244,10 +282,10 @@
                     ->helperText('Obligatorio: queda en el registro de entregas.'),
             ])
             ->action(function (array $data, array $arguments): void {
-                $audio = $this->tramoDeEsteIncidente((int) ($arguments['audio'] ?? 0));
+                $audio = $this->tramoDeEsteExpediente((int) ($arguments['audio'] ?? 0));
 
                 if ($audio === null || ! (auth()->user()?->can('download', $audio) ?? false)) {
-                    Notification::make()->title('Ese audio no es de este incidente.')->danger()->send();
+                    Notification::make()->title("Ese audio no es de este {$this->expediente()}.")->danger()->send();
 
                     return;
                 }
@@ -309,14 +347,14 @@
                 $primero = $this->primerTramoDe($grabacionId);
 
                 if ($primero === null || ! (auth()->user()?->can('retain', $primero) ?? false)) {
-                    Notification::make()->title('Esa grabación no es de este incidente.')->danger()->send();
+                    Notification::make()->title("Esa grabación no es de este {$this->expediente()}.")->danger()->send();
 
                     return;
                 }
 
                 AudioDeTerreno::query()
                     ->where('grabacion_id', $grabacionId)
-                    ->where('incidente_id', $this->record?->id)
+                    ->where($this->columnaDelExpediente(), $this->record?->id)
                     ->update([
                         'retenido_hasta' => $data['revisar_el'],
                         'retenido_por_user_id' => auth()->id(),
@@ -326,7 +364,7 @@
                 activity('audios')
                     ->causedBy(auth()->user())
                     ->performedOn($primero)
-                    ->withProperties(['grabacion_id' => $grabacionId, 'incidente_id' => $this->record?->id, 'motivo' => $data['motivo'], 'revisar_el' => $data['revisar_el']])
+                    ->withProperties(['grabacion_id' => $grabacionId, $this->columnaDelExpediente() => $this->record?->id, 'motivo' => $data['motivo'], 'revisar_el' => $data['revisar_el']])
                     ->log('retuvo una grabación de terreno');
 
                 Notification::make()->title('Grabación retenida')->success()->send();
@@ -368,27 +406,27 @@
 
                 AudioDeTerreno::query()
                     ->where('grabacion_id', $grabacionId)
-                    ->where('incidente_id', $this->record?->id)
+                    ->where($this->columnaDelExpediente(), $this->record?->id)
                     ->update(['retenido_hasta' => null, 'retenido_por_user_id' => null, 'retenido_motivo' => null]);
 
                 activity('audios')
                     ->causedBy(auth()->user())
                     ->performedOn($primero)
-                    ->withProperties(['grabacion_id' => $grabacionId, 'incidente_id' => $this->record?->id, 'motivo' => $data['motivo']])
+                    ->withProperties(['grabacion_id' => $grabacionId, $this->columnaDelExpediente() => $this->record?->id, 'motivo' => $data['motivo']])
                     ->log('levantó la retención de una grabación de terreno');
 
                 Notification::make()->title('Retención levantada')->success()->send();
             });
     }
 
-    /** Un tramo, SOLO si es de este incidente: un id adivinado de otra ficha no cuenta. */
-    private function tramoDeEsteIncidente(int $id): ?AudioDeTerreno
+    /** Un tramo, SOLO si es de este expediente: un id adivinado de otra ficha no cuenta. */
+    private function tramoDeEsteExpediente(int $id): ?AudioDeTerreno
     {
         if ($this->record === null) {
             return null;
         }
 
-        return AudioDeTerreno::query()->where('incidente_id', $this->record->id)->find($id);
+        return AudioDeTerreno::query()->where($this->columnaDelExpediente(), $this->record->id)->find($id);
     }
 
     private function primerTramoDe(string $grabacionId): ?AudioDeTerreno
@@ -398,7 +436,7 @@
         }
 
         return AudioDeTerreno::query()
-            ->where('incidente_id', $this->record->id)
+            ->where($this->columnaDelExpediente(), $this->record->id)
             ->where('grabacion_id', $grabacionId)
             ->orderBy('orden')
             ->first();
```

Después del cambio no puede quedar ningún `'incidente_id'` literal en el widget, salvo el de `columnaDelExpediente()`:

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 1 'test "$(grep -c "incidente_id" app/Filament/Widgets/CronologiaDeAudio.php)" = 1'
```

**Paso 5 — `resources/views/filament/widgets/cronologia-de-audio.blade.php`.**

```diff
--- a/resources/views/filament/widgets/cronologia-de-audio.blade.php
+++ b/resources/views/filament/widgets/cronologia-de-audio.blade.php
@@ -1,10 +1,10 @@
 <x-filament-widgets::widget>
-    <x-filament::section heading="Cronología de audio">
+    <x-filament::section :heading="$this->titulo()">
         @php($grabaciones = $this->grabaciones())
         @php($puedeDescargar = auth()->user()?->can('descargar_audio_de_terreno') ?? false)
 
         @if (count($grabaciones) === 0)
-            <p class="text-sm text-gray-500 dark:text-gray-400">Este incidente no tiene audio grabado.</p>
+            <p class="text-sm text-gray-500 dark:text-gray-400">Este {{ $this->expediente() }} no tiene audio grabado.</p>
         @else
             {{-- La marca va en cada texto, no además arriba: es lo que impide que una
                  transcripción automática se lea como declaración (spec §3.1), y
```

**Paso 6 — `app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php`.**

```diff
--- a/app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php
+++ b/app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php
@@ -5,6 +5,7 @@
 namespace App\Filament\Resources\Procedimientos\Pages;
 
 use App\Filament\Resources\Procedimientos\ProcedimientoResource;
+use App\Filament\Widgets\CronologiaDeAudio;
 use Filament\Resources\Pages\ViewRecord;
 use Illuminate\Database\Eloquent\Model;
 
@@ -40,4 +41,18 @@
             ])
             ->findOrFail($key);
     }
+
+    /**
+     * El audio del procedimiento, al pie de la ficha: el mismo widget de la
+     * ficha del incidente, acotado a este procedimiento. Sin esto, el audio de
+     * un procedimiento sin incidente no se veía en ninguna pantalla del panel.
+     *
+     * @return array<class-string>
+     */
+    protected function getFooterWidgets(): array
+    {
+        return [
+            CronologiaDeAudio::class,
+        ];
+    }
 }
```

**Paso 7 — `app/Http/Controllers/AudioPrivadoController.php`** (las dos bitácoras: `ver()` y `descargar()`).

```diff
--- a/app/Http/Controllers/AudioPrivadoController.php
+++ b/app/Http/Controllers/AudioPrivadoController.php
@@ -45,6 +45,7 @@
             ->withProperties([
                 'audio_id' => $audio->id,
                 'incidente_id' => $audio->incidente_id,
+                'procedimiento_id' => $audio->procedimiento_id,
                 // Desde dónde: nunca la IP en claro en la bitácora (Ley 21.719);
                 // el HMAC permite correlacionar sin identificar.
                 'desde' => hash_hmac('sha256', (string) $request->ip(), (string) config('app.key')),
@@ -122,6 +123,7 @@
             ->withProperties([
                 'audio_id' => $audio->id,
                 'incidente_id' => $audio->incidente_id,
+                'procedimiento_id' => $audio->procedimiento_id,
                 'motivo' => $datos['motivo'],
                 'destinatario' => $datos['destinatario'],
             ])
```

**Verificación** (cada una tiene que terminar en `exit=0`):

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AudioEnLaFichaDelProcedimientoTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CronologiaDeAudioTest.php tests/Feature/CronologiaDeAudioSoloEnLaFichaTest.php tests/Feature/DescargaYRetencionDeAudioTest.php tests/Feature/AudioPrivadoTest.php tests/Feature/PermisosDeAudioTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PurgaDeAudioTest.php tests/Feature/ProcedimientoResourceTest.php tests/Feature/ModalesSinBurbujaNativaTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" evidencia-en-el-panel 1 './vendor/bin/pint --test app/Models/Procedimiento.php app/Policies/AudioDeTerrenoPolicy.php app/Filament/Widgets/CronologiaDeAudio.php app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php app/Http/Controllers/AudioPrivadoController.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php'
```

- Salida esperada del primer comando: 15 pruebas, ninguna `FAILED`.
- El segundo son las pruebas que ya existían del audio, de las policies y de la ficha del procedimiento: tienen que seguir en verde SIN tocarlas.

**Commit**

```bash
git add -- tests/Feature/AudioEnLaFichaDelProcedimientoTest.php
git commit --only -- app/Models/Procedimiento.php app/Policies/AudioDeTerrenoPolicy.php app/Filament/Widgets/CronologiaDeAudio.php resources/views/filament/widgets/cronologia-de-audio.blade.php app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php app/Http/Controllers/AudioPrivadoController.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php -m "feat(panel): la ficha del procedimiento muestra su audio y sólo lo oye quien puede verla"
```

**Aceptación**

- La ficha de un procedimiento sin incidente con 1 foto y 1 audio muestra los dos: «Ver foto», y en «Audio» la hora, la duración, quién grabó, el reproductor y la transcripción con su marca (o el estado, si no está lista).
- Un usuario con `escuchar_audio_de_terreno` pero sin `view_procedimiento` recibe 403 en la ficha y 403 en `GET /audios/…` de ese audio, y no queda rastro de reproducción.
- El audio de un incidente se comporta igual que antes (las pruebas existentes pasan sin modificarse).
- No hay rutas nuevas (`git diff b655c70c -- routes` vacío).

## Tarea 2: la ficha del incidente lista los procedimientos del móvil en esa ronda

Depende de la Tarea 1 (`Procedimiento::audios()`).

**Archivos**

- Nuevos: `tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php`, `app/Filament/Resources/Procedimientos/Tables/ProcedimientosConEvidenciaTable.php`, `app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php`
- Modificados: `app/Models/Incidente.php`, `app/Models/Procedimiento.php`, `app/Filament/Resources/Incidentes/IncidenteResource.php`

**Contrato**

- `Incidente::rondaDeOrigen(): ?Ronda` — la ronda de `turno_origen_id` abierta cuando nació el incidente; `null` si no es un pánico de patrulla o si se pidió entre dos rondas.
- `Procedimiento::scopeDeLaFichaDe(Builder, Incidente)` — `incidente_id = X` **o** `ronda_id = rondaDeOrigen()`.
- `ProcedimientosConEvidenciaTable::configure(Table): Table` — columnas Folio, Procedimiento, Estado (insignia con texto), Ronda iniciada, Fotos (`counts('fotos')`), Tramos de audio (`counts('audios')`), Inició; acción `verFicha` con URL a la ficha, visible sólo con `view` sobre ese procedimiento; sin acciones de escritura. La comparte la Tarea 3.
- `ProcedimientosDelMovilRelationManager` — sólo lectura; visible con `view_any_procedimiento`; título «Procedimientos del móvil en esta ronda»; la pestaña lleva la cantidad cuando es mayor que cero. Va DESPUÉS de `FotosAdjuntasRelationManager` en `getRelations()` (la pestaña por defecto de la ficha no cambia).
- Sin N+1: los conteos salen de `withCount` (vía `counts()`), y `tipo` y `ronda` los carga Filament por las columnas con punto.

**Paso 1 — el test, primero.** Crear `tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Filament\Resources\Incidentes\IncidenteResource;
use App\Filament\Resources\Incidentes\Pages\ViewIncidente;
use App\Filament\Resources\Incidentes\RelationManagers\ProcedimientosDelMovilRelationManager;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TipoProcedimiento;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Services\Despacho\RegistroDePanico;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Livewire\Features\SupportTesting\Testable;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Caso real del 17-nov: el patrullero abrió un procedimiento SIN incidente
 * (una foto, un audio) y después apretó pánico. La ficha del pánico no llevaba
 * a ese procedimiento. Ahora lista los ligados al incidente y, si nació de un
 * pánico de patrulla, los que el mismo móvil abrió en la ronda en que lo pidió.
 *
 * El vínculo sale de lo que el esquema guarda de verdad: `incidentes.turno_origen_id`
 * (el turno que pidió el pánico) y la hora en que nació el incidente, contra
 * `rondas.turno_id` y el intervalo `iniciada_en`–`finalizada_en`.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = usuarioConRol(Roles::OPERADOR);
    $this->supervisor = usuarioConRol(Roles::SUPERVISOR);
    $this->tipo = TipoProcedimiento::factory()->create();

    // El móvil que va a pedir el pánico: dos rondas, un procedimiento en cada una.
    $this->patrullero = User::factory()->create();
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    $this->deLaRondaAnterior = Procedimiento::abrir($this->turno->iniciarRonda(), $this->tipo, $this->patrullero);

    $this->travel(30)->minutes();

    $this->ronda = $this->turno->iniciarRonda();
    $this->deLaRonda = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $this->deLaRonda->id]);
    AudioDeTerreno::factory()->create([
        'procedimiento_id' => $this->deLaRonda->id,
        'turno_id' => $this->turno->id,
        'grabado_por_user_id' => $this->patrullero->id,
        'duracion_ms' => 3_600,
    ]);

    // Otro móvil, en la calle a la misma hora.
    $otroPatrullero = User::factory()->create();
    $this->otroTurno = Turno::abrir([[$otroPatrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->deOtroMovil = Procedimiento::abrir($this->otroTurno->iniciarRonda(), $this->tipo, $otroPatrullero);

    $this->travel(5)->minutes();

    [$this->panico] = app(RegistroDePanico::class)->registrar($this->turno, $this->patrullero, null, null, 'Pánico de prueba', []);
});

/** La sección montada como la monta la ficha del incidente. */
function seccionDeProcedimientosDe(Incidente $incidente, User $usuario): Testable
{
    return Livewire::actingAs($usuario)->test(ProcedimientosDelMovilRelationManager::class, [
        'ownerRecord' => $incidente,
        'pageClass' => ViewIncidente::class,
    ]);
}

it('el pánico guarda el turno que lo pidió, y de ahí sale la ronda', function () {
    expect($this->panico->turno_origen_id)->toBe($this->turno->id)
        ->and($this->panico->rondaDeOrigen()?->id)->toBe($this->ronda->id)
        ->and($this->deLaRonda->incidente_id)->toBeNull();
});

it('la ficha de un pánico lista el procedimiento de la misma ronda, con sus fotos y sus audios contados', function () {
    seccionDeProcedimientosDe($this->panico, $this->supervisor)
        ->assertCanSeeTableRecords([$this->deLaRonda])
        ->assertCountTableRecords(1)
        ->assertTableColumnStateSet('fotos_count', 1, $this->deLaRonda)
        ->assertTableColumnStateSet('audios_count', 1, $this->deLaRonda)
        ->assertTableActionHasUrl(
            'verFicha',
            ProcedimientoResource::getUrl('view', ['record' => $this->deLaRonda]),
            $this->deLaRonda,
        )
        ->assertSee("Ver ficha de {$this->deLaRonda->folio}");
});

it('no lista los procedimientos de otro móvil ni los de otra ronda del mismo turno', function () {
    seccionDeProcedimientosDe($this->panico, $this->supervisor)
        ->assertCanNotSeeTableRecords([$this->deOtroMovil, $this->deLaRondaAnterior])
        ->assertDontSee($this->deOtroMovil->folio)
        ->assertDontSee($this->deLaRondaAnterior->folio);
});

it('también lista el procedimiento ligado al incidente aunque sea de otro móvil', function () {
    // La patrulla de apoyo abre SU procedimiento sobre el pánico.
    $delApoyo = Procedimiento::abrir($this->otroTurno->rondaVigente(), $this->tipo, $this->supervisor, $this->panico);

    seccionDeProcedimientosDe($this->panico, $this->supervisor)
        ->assertCanSeeTableRecords([$this->deLaRonda, $delApoyo])
        ->assertCountTableRecords(2)
        ->assertTableColumnStateSet('fotos_count', 0, $delApoyo)
        ->assertTableColumnStateSet('audios_count', 0, $delApoyo);
});

it('un incidente que no nació de un pánico sólo lista los procedimientos ligados a él', function () {
    $aviso = Incidente::factory()->create(['turno_id' => $this->turno->id]);
    $ligado = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero, $aviso);

    expect($aviso->rondaDeOrigen())->toBeNull();

    seccionDeProcedimientosDe($aviso, $this->supervisor)
        ->assertCanSeeTableRecords([$ligado])
        ->assertCountTableRecords(1)
        ->assertCanNotSeeTableRecords([$this->deLaRonda]);
});

it('un pánico pedido entre dos rondas no arrastra procedimientos de ninguna', function () {
    $this->panico->forceFill(['estado' => EstadoIncidente::Resuelto])->saveQuietly();
    $this->ronda->finalizar();
    $this->travel(10)->minutes();

    [$entreRondas] = app(RegistroDePanico::class)->registrar($this->turno, $this->patrullero, null, null, 'Pánico entre rondas', []);

    expect($entreRondas->id)->not->toBe($this->panico->id)
        ->and($entreRondas->rondaDeOrigen())->toBeNull();

    seccionDeProcedimientosDe($entreRondas, $this->supervisor)
        ->assertCountTableRecords(0)
        ->assertSee('Sin procedimientos relacionados');
});

it('la ficha del incidente trae la sección, con la cantidad en la pestaña', function () {
    $this->actingAs($this->supervisor)
        ->get(IncidenteResource::getUrl('view', ['record' => $this->panico]))
        ->assertOk()
        ->assertSee('Procedimientos del móvil en esta ronda')
        ->assertSee('Fotos adjuntas');

    expect(ProcedimientosDelMovilRelationManager::getBadge($this->panico, ViewIncidente::class))->toBe('1')
        ->and(ProcedimientosDelMovilRelationManager::getBadge(Incidente::factory()->create(), ViewIncidente::class))->toBeNull();
});

it('quien no puede ver procedimientos no ve la sección ni el enlace a la ficha', function () {
    $sinProcedimientos = User::factory()->create();
    $sinProcedimientos->givePermissionTo(['view_any_incidente', 'view_incidente']);

    $this->actingAs($sinProcedimientos);
    expect(ProcedimientosDelMovilRelationManager::canViewForRecord($this->panico, ViewIncidente::class))->toBeFalse();

    $this->actingAs($this->operador);
    expect(ProcedimientosDelMovilRelationManager::canViewForRecord($this->panico, ViewIncidente::class))->toBeTrue();

    // Con el listado pero sin `view_procedimiento`: ve la fila, no el enlace.
    $soloListado = User::factory()->create();
    $soloListado->givePermissionTo(['view_any_incidente', 'view_incidente', 'view_any_procedimiento']);

    seccionDeProcedimientosDe($this->panico, $soloListado)
        ->assertCanSeeTableRecords([$this->deLaRonda])
        ->assertTableActionHidden('verFicha', $this->deLaRonda);
});

it('es de sólo lectura: no ofrece crear, editar ni borrar', function () {
    $seccion = seccionDeProcedimientosDe($this->panico, $this->supervisor);

    expect($seccion->instance()->isReadOnly())->toBeTrue();

    $seccion->assertTableActionDoesNotExist('create')
        ->assertTableActionDoesNotExist('edit')
        ->assertTableActionDoesNotExist('delete');
});

it('contar la evidencia no cuesta una consulta por procedimiento', function () {
    $consultasDe = function (): int {
        DB::flushQueryLog();
        DB::enableQueryLog();

        seccionDeProcedimientosDe($this->panico, $this->supervisor)->assertOk();

        $cuantas = count(DB::getQueryLog());
        DB::disableQueryLog();

        return $cuantas;
    };

    // La primera pasada carga la caché de permisos: se descarta, para comparar
    // dos pasadas en las mismas condiciones.
    $consultasDe();

    $conUno = $consultasDe();

    foreach (range(1, 6) as $i) {
        $otro = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero);
        ProcedimientoFoto::factory()->count(2)->create(['procedimiento_id' => $otro->id]);
        AudioDeTerreno::factory()->create(['procedimiento_id' => $otro->id, 'turno_id' => $this->turno->id]);
    }

    $conSiete = $consultasDe();

    expect($conSiete)->toBe($conUno);

    seccionDeProcedimientosDe($this->panico, $this->supervisor)->assertCountTableRecords(7);
});
```

En rojo (la clase todavía no existe):

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php'
```

**Paso 2 — `app/Models/Incidente.php`.**

```diff
--- a/app/Models/Incidente.php
+++ b/app/Models/Incidente.php
@@ -549,6 +549,36 @@
         return $this->hasOne(ColaDeTurno::class);
     }
 
+    /**
+     * La ronda en que iba el móvil que pidió el pánico, cuando lo pidió.
+     *
+     * El incidente no guarda la ronda: guarda el turno que pidió el pánico
+     * (`turno_origen_id`, que sólo escribe `RegistroDePanico`). La ronda se
+     * deduce de ese turno y de la hora en que nació el incidente: la que estaba
+     * abierta en ese instante. Null si no es un pánico de patrulla o si el
+     * móvil lo pidió entre dos rondas.
+     *
+     * Desempata por `latest('id')`, como `Turno::rondaVigente()`: una ronda
+     * que cierra y la que abre comparten el segundo.
+     */
+    public function rondaDeOrigen(): ?Ronda
+    {
+        if ($this->turno_origen_id === null) {
+            return null;
+        }
+
+        $cuando = $this->created_at;
+
+        return Ronda::query()
+            ->where('turno_id', $this->turno_origen_id)
+            ->where('iniciada_en', '<=', $cuando)
+            ->where(fn (Builder $consulta) => $consulta
+                ->whereNull('finalizada_en')
+                ->orWhere('finalizada_en', '>=', $cuando))
+            ->latest('id')
+            ->first();
+    }
+
     /** @param Builder<self> $consulta */
     public function scopeAbiertos(Builder $consulta): void
     {
```

**Paso 3 — `app/Models/Procedimiento.php`.** Agregar, justo antes del docblock `/** @param Builder<self> $consulta */` de `scopeAbiertos()` (después de `audios()` de la Tarea 1):

```php
    /**
     * Los procedimientos que muestra la ficha de un incidente: los ligados a
     * él (`incidente_id`) y, si nació de un pánico de patrulla, los que el
     * mismo móvil abrió en la ronda en que lo pidió (`Incidente::rondaDeOrigen`).
     *
     * Ni los de otro móvil ni los de otra ronda del mismo turno: la pregunta
     * de la ficha es «qué estaba haciendo esa patrulla cuando pidió ayuda».
     *
     * @param  Builder<self>  $consulta
     */
    public function scopeDeLaFichaDe(Builder $consulta, Incidente $incidente): void
    {
        $rondaId = $incidente->rondaDeOrigen()?->id;

        $consulta->where(function (Builder $grupo) use ($incidente, $rondaId): void {
            $grupo->where('procedimientos.incidente_id', $incidente->id);

            if ($rondaId !== null) {
                $grupo->orWhere('procedimientos.ronda_id', $rondaId);
            }
        });
    }
```

**Paso 4 — crear `app/Filament/Resources/Procedimientos/Tables/ProcedimientosConEvidenciaTable.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Procedimientos\Tables;

use App\Enums\EstadoProcedimiento;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Models\Procedimiento;
use Filament\Actions\Action;
use Filament\Support\Icons\Heroicon;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/**
 * La tabla de sólo lectura que lista procedimientos con su evidencia: cuántas
 * fotos y cuántos tramos de audio tiene cada uno, y el enlace a su ficha.
 *
 * La usan la ficha del incidente y la del turno. Va aparte de
 * `ProcedimientosTable` (el listado del recurso) porque acá no hay filtros,
 * búsqueda ni dotación: es la respuesta corta a «¿quedó algo registrado?».
 *
 * Los conteos salen con `counts()` (un `withCount` en la misma consulta), no
 * con una consulta por fila. El audio y las fotos NO se muestran acá: se ven en
 * la ficha del procedimiento, con sus permisos y su bitácora.
 */
class ProcedimientosConEvidenciaTable
{
    public static function configure(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('folio')->label('Folio'),

                TextColumn::make('tipo.nombre')->label('Procedimiento')->wrap(),

                TextColumn::make('estado')
                    ->label('Estado')
                    ->badge()
                    ->formatStateUsing(fn (EstadoProcedimiento $state): string => $state->label())
                    ->color(fn (EstadoProcedimiento $state): string => $state->color()),

                TextColumn::make('ronda.iniciada_en')
                    ->label('Ronda iniciada')
                    ->dateTime('d-m-Y H:i'),

                TextColumn::make('fotos_count')->label('Fotos')->counts('fotos'),

                TextColumn::make('audios_count')->label('Tramos de audio')->counts('audios'),

                TextColumn::make('iniciado_en')->label('Inició')->dateTime('d-m-Y H:i'),
            ])
            ->recordActions([
                // El folio va en el nombre del enlace: con un «Ver ficha» por
                // fila, un lector de pantalla oía la misma frase repetida.
                Action::make('verFicha')
                    ->label(fn (Procedimiento $record): string => "Ver ficha de {$record->folio}")
                    ->icon(Heroicon::OutlinedArrowTopRightOnSquare)
                    ->url(fn (Procedimiento $record): string => ProcedimientoResource::getUrl('view', ['record' => $record]))
                    ->visible(fn (Procedimiento $record): bool => auth()->user()?->can('view', $record) === true),
            ])
            ->defaultSort('iniciado_en', 'desc')
            ->paginated([10, 25, 50]);
    }
}
```

**Paso 5 — crear `app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Incidentes\RelationManagers;

use App\Filament\Resources\Procedimientos\Tables\ProcedimientosConEvidenciaTable;
use App\Models\Incidente;
use App\Models\Procedimiento;
use Filament\Resources\RelationManagers\RelationManager;
use Filament\Tables\Table;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

/**
 * Lo que la patrulla dejó registrado alrededor de este incidente: los
 * procedimientos ligados a él y, si nació de un pánico de patrulla, los que el
 * mismo móvil abrió en la ronda en que lo pidió (`Procedimiento::scopeDeLaFichaDe`).
 *
 * Existe por el caso del 17-nov: un patrullero abrió un procedimiento sin
 * incidente (con foto y audio) y después apretó pánico; la ficha del pánico
 * decía «Sin fotos adjuntas» y «no tiene audio grabado», y nada llevaba al
 * procedimiento. Sólo lectura: acá se cuenta la evidencia y se enlaza la ficha;
 * verla y oírla es en la ficha del procedimiento, con sus permisos.
 */
class ProcedimientosDelMovilRelationManager extends RelationManager
{
    protected static string $relationship = 'procedimientos';

    protected static ?string $title = 'Procedimientos del móvil en esta ronda';

    public function isReadOnly(): bool
    {
        return true;
    }

    public static function canViewForRecord(Model $ownerRecord, string $pageClass): bool
    {
        return auth()->user()?->can('view_any_procedimiento') === true;
    }

    /** Cuántos hay, en la pestaña: sin el número nadie sabe que vale la pena abrirla. */
    public static function getBadge(Model $ownerRecord, string $pageClass): ?string
    {
        if (! $ownerRecord instanceof Incidente) {
            return null;
        }

        $cuantos = Procedimiento::query()->deLaFichaDe($ownerRecord)->count();

        return $cuantos > 0 ? (string) $cuantos : null;
    }

    public function table(Table $table): Table
    {
        return ProcedimientosConEvidenciaTable::configure($table)
            // La relación `procedimientos` sólo trae los ligados por
            // `incidente_id`; la ficha muestra además los de la ronda del pánico.
            ->query(function (): Builder {
                /** @var Incidente $incidente */
                $incidente = $this->getOwnerRecord();

                return Procedimiento::query()->deLaFichaDe($incidente);
            })
            ->description('Los ligados a este incidente y, si nació de un pánico de patrulla, los que el mismo móvil abrió en esa ronda.')
            ->emptyStateHeading('Sin procedimientos relacionados')
            ->emptyStateDescription('Ningún procedimiento quedó ligado a este incidente ni se abrió en la ronda del móvil que pidió el pánico.');
    }
}
```

Nota de API (comprobada en `vendor/filament/tables/src/Table/Concerns/HasQuery.php`): `Table::query()` tiene precedencia sobre la consulta de la relación, por eso el relation manager puede mostrar también los de la ronda sin dejar de colgar de `procedimientos`.

**Paso 6 — `app/Filament/Resources/Incidentes/IncidenteResource.php`.**

```diff
--- a/app/Filament/Resources/Incidentes/IncidenteResource.php
+++ b/app/Filament/Resources/Incidentes/IncidenteResource.php
@@ -10,6 +10,7 @@
 use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
 use App\Filament\Resources\Incidentes\Pages\ViewIncidente;
 use App\Filament\Resources\Incidentes\RelationManagers\FotosAdjuntasRelationManager;
+use App\Filament\Resources\Incidentes\RelationManagers\ProcedimientosDelMovilRelationManager;
 use App\Filament\Resources\Incidentes\Schemas\IncidenteForm;
 use App\Filament\Resources\Incidentes\Tables\IncidentesTable;
 use App\Models\Incidente;
@@ -109,6 +110,8 @@
         return [
             // Fotos del vecino y recibidas por otro canal (spec 2026-09-30), sólo lectura.
             FotosAdjuntasRelationManager::class,
+            // Lo que la patrulla registró alrededor del incidente, con su evidencia contada.
+            ProcedimientosDelMovilRelationManager::class,
         ];
     }
 
```

**Verificación**

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VerFotoEnModalAdjuntasTest.php tests/Feature/Panel/AdjuntarFotosAlIncidenteTest.php tests/Feature/CronologiaDeAudioSoloEnLaFichaTest.php tests/Feature/FormulariosDelPanelSinBurbujaNativaTest.php tests/Feature/ProcedimientoResourceTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" evidencia-en-el-panel 2 './vendor/bin/pint --test app/Filament/Resources/Procedimientos/Tables/ProcedimientosConEvidenciaTable.php app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php app/Models/Incidente.php app/Models/Procedimiento.php app/Filament/Resources/Incidentes/IncidenteResource.php tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php'
```

- Salida esperada del primer comando: 10 pruebas, ninguna `FAILED`.

**Commit**

```bash
git add -- tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php app/Filament/Resources/Procedimientos/Tables/ProcedimientosConEvidenciaTable.php app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php
git commit --only -- app/Models/Incidente.php app/Models/Procedimiento.php app/Filament/Resources/Incidentes/IncidenteResource.php app/Filament/Resources/Procedimientos/Tables/ProcedimientosConEvidenciaTable.php app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php -m "feat(panel): la ficha del incidente lista los procedimientos del móvil en esa ronda con su evidencia"
```

**Aceptación**

- La ficha de un pánico lista el procedimiento que el mismo turno abrió en la ronda en que lo pidió, con 1 foto y 1 tramo de audio contados y el enlace a su ficha.
- No lista los de otro móvil ni los de otra ronda del mismo turno; sí los ligados por `incidente_id`, sean de quien sean.
- Un incidente que no es pánico lista sólo los ligados.
- La cantidad de consultas no crece con la cantidad de procedimientos (la prueba compara 1 contra 7).

## Tarea 3: la ficha del turno lista sus procedimientos con la evidencia contada

Depende de la Tarea 2 (`ProcedimientosConEvidenciaTable`). Hoy no existe ningún acceso desde el turno: `TurnoInfolist` muestra las rondas, no lo que se hizo en ellas.

**Archivos**

- Nuevos: `tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php`, `app/Filament/Resources/Turnos/RelationManagers/ProcedimientosRelationManager.php`
- Modificados: `app/Models/Turno.php`, `app/Filament/Resources/Turnos/TurnoResource.php`

**Contrato**

- `Turno::procedimientos(): HasManyThrough<Procedimiento, Ronda>` (claves por convención: `rondas.turno_id`, `procedimientos.ronda_id`).
- `Turnos\RelationManagers\ProcedimientosRelationManager` — sólo lectura, visible con `view_any_procedimiento`, título «Procedimientos del turno», misma tabla de la Tarea 2, vacío explicado.

**Paso 1 — el test, primero.** Crear `tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Resources\Turnos\Pages\ViewTurno;
use App\Filament\Resources\Turnos\RelationManagers\ProcedimientosRelationManager;
use App\Filament\Resources\Turnos\TurnoResource;
use App\Models\AudioDeTerreno;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TipoProcedimiento;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Livewire\Features\SupportTesting\Testable;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * La ficha del turno mostraba las rondas pero no lo que se hizo en ellas: para
 * saber si un turno dejó procedimientos (y con qué evidencia) había que ir al
 * listado general y buscar por móvil. Ahora los lista, con las fotos y los
 * tramos de audio contados y el enlace a cada ficha.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = usuarioConRol(Roles::OPERADOR);
    $this->tipo = TipoProcedimiento::factory()->create();

    $this->patrullero = User::factory()->create();
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    $this->primero = Procedimiento::abrir($this->turno->iniciarRonda(), $this->tipo, $this->patrullero);
    ProcedimientoFoto::factory()->count(2)->create(['procedimiento_id' => $this->primero->id]);
    AudioDeTerreno::factory()->create(['procedimiento_id' => $this->primero->id, 'turno_id' => $this->turno->id]);

    $this->travel(30)->minutes();
    $this->segundo = Procedimiento::abrir($this->turno->iniciarRonda(), $this->tipo, $this->patrullero);

    $otroPatrullero = User::factory()->create();
    $otroTurno = Turno::abrir([[$otroPatrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->deOtroTurno = Procedimiento::abrir($otroTurno->iniciarRonda(), $this->tipo, $otroPatrullero);
});

/** La sección montada como la monta la ficha del turno. */
function seccionDeProcedimientosDelTurno(Turno $turno, User $usuario): Testable
{
    return Livewire::actingAs($usuario)->test(ProcedimientosRelationManager::class, [
        'ownerRecord' => $turno,
        'pageClass' => ViewTurno::class,
    ]);
}

it('el turno conoce sus procedimientos a través de sus rondas', function () {
    expect($this->turno->procedimientos()->pluck('procedimientos.id')->all())
        ->toEqualCanonicalizing([$this->primero->id, $this->segundo->id]);
});

it('la ficha del turno lista sus procedimientos de todas las rondas, con la evidencia contada', function () {
    seccionDeProcedimientosDelTurno($this->turno, $this->operador)
        ->assertCanSeeTableRecords([$this->primero, $this->segundo])
        ->assertCountTableRecords(2)
        ->assertCanNotSeeTableRecords([$this->deOtroTurno])
        ->assertTableColumnStateSet('fotos_count', 2, $this->primero)
        ->assertTableColumnStateSet('audios_count', 1, $this->primero)
        ->assertTableColumnStateSet('fotos_count', 0, $this->segundo)
        ->assertTableColumnStateSet('audios_count', 0, $this->segundo)
        ->assertTableActionHasUrl(
            'verFicha',
            ProcedimientoResource::getUrl('view', ['record' => $this->primero]),
            $this->primero,
        );
});

it('la ficha del turno se abre con la sección, también sin procedimientos', function () {
    $this->actingAs($this->operador)
        ->get(TurnoResource::getUrl('view', ['record' => $this->turno]))
        ->assertOk()
        ->assertSee('Procedimientos del turno')
        ->assertSee($this->primero->folio)
        ->assertDontSee($this->deOtroTurno->folio);

    $vacio = Turno::abrir([[User::factory()->create(), RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    $this->actingAs($this->operador)
        ->get(TurnoResource::getUrl('view', ['record' => $vacio]))
        ->assertOk()
        ->assertSee('Este turno no tiene procedimientos registrados');
});

it('quien no puede ver procedimientos no ve la sección en el turno', function () {
    $soloTurnos = User::factory()->create();
    $soloTurnos->givePermissionTo(['view_any_turno', 'view_turno']);

    $this->actingAs($soloTurnos);
    expect(ProcedimientosRelationManager::canViewForRecord($this->turno, ViewTurno::class))->toBeFalse();

    $this->actingAs($this->operador);
    expect(ProcedimientosRelationManager::canViewForRecord($this->turno, ViewTurno::class))->toBeTrue();
});

it('es de sólo lectura y no cuesta una consulta por procedimiento', function () {
    expect(seccionDeProcedimientosDelTurno($this->turno, $this->operador)->instance()->isReadOnly())->toBeTrue();

    $consultasDe = function (): int {
        DB::flushQueryLog();
        DB::enableQueryLog();

        seccionDeProcedimientosDelTurno($this->turno, $this->operador)->assertOk();

        $cuantas = count(DB::getQueryLog());
        DB::disableQueryLog();

        return $cuantas;
    };

    // La primera pasada carga la caché de permisos: se descarta.
    $consultasDe();

    $conDos = $consultasDe();

    $ronda = $this->turno->rondaVigente();
    foreach (range(1, 6) as $i) {
        $otro = Procedimiento::abrir($ronda, $this->tipo, $this->patrullero);
        ProcedimientoFoto::factory()->create(['procedimiento_id' => $otro->id]);
        AudioDeTerreno::factory()->create(['procedimiento_id' => $otro->id, 'turno_id' => $this->turno->id]);
    }

    expect($consultasDe())->toBe($conDos);
});
```

En rojo:

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php'
```

**Paso 2 — `app/Models/Turno.php`.**

```diff
--- a/app/Models/Turno.php
+++ b/app/Models/Turno.php
@@ -17,6 +17,7 @@
 use Illuminate\Database\Eloquent\Factories\HasFactory;
 use Illuminate\Database\Eloquent\Model;
 use Illuminate\Database\Eloquent\Relations\HasMany;
+use Illuminate\Database\Eloquent\Relations\HasManyThrough;
 use Illuminate\Support\Carbon;
 use Illuminate\Support\Collection;
 use Illuminate\Support\Facades\DB;
@@ -306,6 +307,18 @@
         return $this->hasMany(PosicionVehiculo::class);
     }
 
+    /**
+     * Los procedimientos del turno, a través de sus rondas
+     * (procedimientos.ronda_id → rondas.turno_id): el inverso de
+     * `Procedimiento::turno()`.
+     *
+     * @return HasManyThrough<Procedimiento, Ronda, $this>
+     */
+    public function procedimientos(): HasManyThrough
+    {
+        return $this->hasManyThrough(Procedimiento::class, Ronda::class);
+    }
+
     /** @return HasMany<VerificacionInventario, $this> */
     public function verificaciones(): HasMany
     {
```

**Paso 3 — crear `app/Filament/Resources/Turnos/RelationManagers/ProcedimientosRelationManager.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Turnos\RelationManagers;

use App\Filament\Resources\Procedimientos\Tables\ProcedimientosConEvidenciaTable;
use Filament\Resources\RelationManagers\RelationManager;
use Filament\Tables\Table;
use Illuminate\Database\Eloquent\Model;

/**
 * Los procedimientos que la patrulla registró en este turno, ronda por ronda,
 * con su evidencia contada y el enlace a cada ficha. Sólo lectura: se
 * registran desde la app de terreno o desde el recurso Procedimientos.
 */
class ProcedimientosRelationManager extends RelationManager
{
    protected static string $relationship = 'procedimientos';

    protected static ?string $title = 'Procedimientos del turno';

    /**
     * Sin carga diferida, igual que las fotos adjuntas del incidente: la tabla
     * queda bajo el detalle y Livewire sólo la pedía al entrar en pantalla.
     */
    protected static bool $isLazy = false;

    public function isReadOnly(): bool
    {
        return true;
    }

    public static function canViewForRecord(Model $ownerRecord, string $pageClass): bool
    {
        return auth()->user()?->can('view_any_procedimiento') === true;
    }

    public function table(Table $table): Table
    {
        return ProcedimientosConEvidenciaTable::configure($table)
            ->emptyStateHeading('Este turno no tiene procedimientos registrados')
            ->emptyStateDescription('Los registra la patrulla desde su teléfono, dentro de una ronda.');
    }
}
```

**Paso 4 — `app/Filament/Resources/Turnos/TurnoResource.php`.**

```diff
--- a/app/Filament/Resources/Turnos/TurnoResource.php
+++ b/app/Filament/Resources/Turnos/TurnoResource.php
@@ -9,6 +9,7 @@
 use App\Filament\Resources\Turnos\Pages\EditTurno;
 use App\Filament\Resources\Turnos\Pages\ListTurnos;
 use App\Filament\Resources\Turnos\Pages\ViewTurno;
+use App\Filament\Resources\Turnos\RelationManagers\ProcedimientosRelationManager;
 use App\Filament\Resources\Turnos\Schemas\TurnoForm;
 use App\Filament\Resources\Turnos\Schemas\TurnoInfolist;
 use App\Filament\Resources\Turnos\Tables\TurnosTable;
@@ -55,7 +56,8 @@
     public static function getRelations(): array
     {
         return [
-            //
+            // Lo que la patrulla registró en el turno, con su evidencia contada.
+            ProcedimientosRelationManager::class,
         ];
     }
 
```

**Verificación**

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AperturaDeTurnoDesdeElPanelTest.php tests/Feature/ProcedimientoTest.php tests/Feature/FormulariosDelPanelSinBurbujaNativaTest.php'
bash "$S/verificar.sh" evidencia-en-el-panel 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" evidencia-en-el-panel 3 './vendor/bin/pint --test app/Filament/Resources/Turnos/RelationManagers/ProcedimientosRelationManager.php app/Models/Turno.php app/Filament/Resources/Turnos/TurnoResource.php tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php'
```

- Salida esperada del primer comando: 5 pruebas, ninguna `FAILED`.

**Commit**

```bash
git add -- tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php app/Filament/Resources/Turnos/RelationManagers/ProcedimientosRelationManager.php
git commit --only -- app/Models/Turno.php app/Filament/Resources/Turnos/TurnoResource.php app/Filament/Resources/Turnos/RelationManagers/ProcedimientosRelationManager.php tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php -m "feat(panel): la ficha del turno lista sus procedimientos con fotos y audios contados"
```

**Aceptación**

- La ficha del turno muestra «Procedimientos del turno» con los de todas sus rondas, sin los de otros turnos, con fotos y tramos de audio contados y enlace a cada ficha.
- Un turno sin procedimientos lo dice: «Este turno no tiene procedimientos registrados».

## Tarea 4: registro de cambios

**Archivo:** `CHANGELOG.md`.

En la sección `## [Sin publicar]`, bajo el PRIMER encabezado `### Corregido` (hoy `CHANGELOG.md:18`), agregar como primera viñeta (una línea en blanco antes y otra después, igual que las demás):

```markdown
- **El panel muestra lo que la patrulla dejó registrado en un procedimiento.** La ficha del procedimiento trae la sección «Audio» (la misma cronología de la ficha del incidente, acotada a ese procedimiento): antes, el audio de un procedimiento sin incidente no se veía en ninguna pantalla. La ficha del incidente lista los procedimientos ligados a él y, si nació de un pánico de patrulla, los que el mismo móvil abrió en esa ronda; la ficha del turno lista los procedimientos del turno. Las dos tablas cuentan fotos y tramos de audio y enlazan la ficha. El audio que cuelga sólo de un procedimiento exige, además de `escuchar_audio_de_terreno`, poder ver el procedimiento (`view_procedimiento`); quien lo grabó y la dotación de ese turno lo siguen oyendo como antes. Sin migraciones ni permisos nuevos. Pruebas: `AudioEnLaFichaDelProcedimientoTest`, `ProcedimientosEnLaFichaDelIncidenteTest` y `ProcedimientosEnLaFichaDelTurnoTest`.
```

**Verificación**

```bash
bash "$S/verificar.sh" evidencia-en-el-panel 4 'grep -q "AudioEnLaFichaDelProcedimientoTest" CHANGELOG.md && grep -q "ProcedimientosEnLaFichaDelIncidenteTest" CHANGELOG.md && grep -q "ProcedimientosEnLaFichaDelTurnoTest" CHANGELOG.md'
bash "$S/verificar.sh" evidencia-en-el-panel 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

**Commit**

```bash
git commit --only -- CHANGELOG.md -m "docs(changelog): la evidencia de terreno se ve en el panel"
```

## Verificación final

Después de la Tarea 4, uno por uno y en este orden (todos con `exit=0`):

```bash
bash "$S/verificar.sh" evidencia-en-el-panel final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia'
bash "$S/verificar.sh" evidencia-en-el-panel final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" evidencia-en-el-panel final './vendor/bin/pint --test'
bash "$S/verificar.sh" evidencia-en-el-panel final 'red-team-fuzzer --base b655c70c .'
bash "$S/verificar.sh" evidencia-en-el-panel final 'universal-pattern-detector --with-semgrep --base b655c70c .'
```

- La suite completa va con `--exclude-group=concurrencia`, igual que en los planes anteriores de este repo, y tarda bastante (más de 15 minutos con la máquina cargada): esperar a que termine, sin lanzar nada más mientras corre (comparte la base efímera del worktree).
- `red-team-fuzzer` y `universal-pattern-detector` con salida 1 = hallazgo alto: se corrige y se vuelve a correr; no se silencia.
- Comprobar al cierre que no se creó ninguna migración, ruta ni permiso: `git diff --stat b655c70c -- database routes` no debe listar nada.
- La revisión en navegador (claro y oscuro, 390 px y 1440 px, recorrido por teclado de las dos tablas y del reproductor) NO es compuerta del constructor: la hace el arquitecto antes del PR. Todo el marcado nuevo son componentes de Filament (tabla, insignia, acción con URL); la vista Blade sólo cambia un título y un texto.

## Lo que nunca se afloja

- **El audio y las fotos sólo los ve quien puede ver el procedimiento o el incidente.** El audio de un procedimiento: `escuchar_audio_de_terreno` Y `view_procedimiento`, o haberlo grabado, o haber ido en la dotación de ese turno. Las fotos siguen saliendo por `fotos.ver` con su permiso. Las tablas nuevas sólo CUENTAN evidencia: nunca muestran miniaturas, rutas de archivo, reproductores ni texto transcrito.
- **Sin rutas públicas ni rutas nuevas.** El audio sale únicamente por `audios.ver` (`auth` + `mfa` + policy + bitácora) y la descarga por la URL firmada de un minuto. Nada de URLs directas al disco.
- **Cada tramo se resuelve acotado a SU expediente** (`columnaDelExpediente()`): un id de tramo o de grabación de otra ficha no se descarga ni se retiene.
- **Sin datos personales en logs.** La bitácora lleva ids (`audio_id`, `incidente_id`, `procedimiento_id`) y el HMAC de la IP; nunca nombres, RUT, texto transcrito, rutas de archivo ni la IP en claro.
- **La transcripción sigue siendo de sólo lectura** y con su marca; el texto sólo para quien puede escuchar y nunca el de un audio purgado.
- **No se relaja ninguna prueba existente** para que pase, ni se cambia `RolesSeeder`, ni se toca el arnés de revisión.

## Fuera de alcance

- La app de terreno: encolar procedimientos sin señal, el audio del pánico (hoy el pánico no graba ni liga audio), y cualquier cambio en `resources/app-terreno` o en la API de terreno (`routes/api.php`, `AudioController`).
- Los cupos y topes de la API.
- Guardar la ronda o el vehículo en el incidente (columna nueva): se deduce; si más adelante se quiere exacto, es otra tarea con su migración.
- Mostrar las fotos de los procedimientos dentro de la ficha del incidente, o el audio de un procedimiento dentro de la cronología del incidente: la ficha enlaza al procedimiento, donde se ven con sus permisos y su bitácora.
- Contar «grabaciones» en vez de tramos, filtros o búsqueda en las tablas nuevas.
- Push, PR, merge, despliegue y cualquier cambio de datos en producción.

PLAN_LISTO
