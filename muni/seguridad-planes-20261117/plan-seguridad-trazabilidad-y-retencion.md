# Plan

Unificar el registro de «quién abrió la ficha de un incidente» (panel Filament y sala de la consola) en un solo canal de la bitácora, con antirrebote y sin datos del denunciante, y agregar la purga por plazo —apagada mientras Jurídica no defina el plazo, con ensayo y constancia de cada corrida— para ese registro y, condicionada a otra rama, para los teléfonos de terreno.

## Diagnóstico

**El registro de lecturas ya existe a medias; lo que falta es que sea completo, uniforme y acotado.** (Líneas sobre `63c21b78`.)

- Fotos y audios: `app/Http/Controllers/FotoPrivadaController.php:103` (`activity('fotos')->causedBy()->withProperties(['ruta'])->log('vio una foto de terreno')`) y `app/Http/Controllers/AudioPrivadoController.php:42` y `:120` (`activity('audios')`). Es `spatie/laravel-activitylog` 5.1.5 sobre `activity_log` (índices en `log_name` y en `subject_type+subject_id`: `database/migrations/2026_06_02_124830_create_activity_log_table.php`). Ese es el mecanismo a seguir.
- Panel: `app/Filament/Resources/Incidentes/Pages/RegistraConsultaDelDenunciante.php:26-36` anota en el canal `personas`, **sólo si el incidente trae teléfono o RUT del reportante** (línea 28: un incidente de cámara o de patrulla no deja rastro), **sin sujeto** (el incidente va en `properties` junto con el folio, así que no se puede consultar por incidente con el índice), **sin decir la pantalla** y **sin antirrebote** (una fila por cada carga de la página). Lo usan `EditIncidente.php:31` y `:302`, y `ViewIncidente.php:24` y `:36`.
- Sala (consola React): `app/Http/Controllers/Consola/SalaController.php:72-75` anota en el canal `sala` con sujeto, **en cada petición** a `GET /consola/sala/incidentes/{id}/ficha` (cada vez que se abre el modal), sin pantalla ni antirrebote.
- Son dos canales y dos formatos distintos para el mismo hecho; ninguno se puede filtrar en «Auditoría» (`app/Filament/Resources/ActivityResource.php:142` sólo filtra por evento).
- Quién lo ve: `view_any_activity` / `view_activity` (jefatura, `database/seeders/RolesSeeder.php:210` y `:279`; el administrador por `Gate::before`). El visor del panel y `/consola/eventos` usan ese permiso. No hace falta permiso nuevo.

**Retención: el repo ya tiene un patrón y no usa `Prunable`.**

- Patrón propio: un comando `<cosa>:purgar` que lee su plazo de `config`, borra por lotes y se agenda de madrugada antes del respaldo con `monitorName` y `graceTimeInMinutes` (`app/Console/Commands/PurgarAvisos.php`, `PurgarNovedades.php`, `PurgarDatosDelVecino.php` —este con `--seco`—; `routes/console.php:65`, `:84`, `:99`, `:183`). `model:prune` sólo se usa para un modelo de un paquete (`routes/console.php:301`). `TareasVigiladasTest` exige nombre y gracia para toda tarea.
- La bitácora completa ya se purga: `routes/console.php:138` (`activitylog:clean --force`, 00:45) con `activitylog.clean_after_days` = 365 (valor del paquete; el repo no publica `config/activitylog.php`). **Hallazgo que condiciona el diseño:** las lecturas viven en `activity_log`, así que ese techo de 365 días ya las alcanza hoy, igual que a las de fotos y audios. Este plan no lo toca: agrega un plazo propio (apagado) que sirve para acortar; si Jurídica pide conservar las lecturas MÁS de 365 días hay que cambiar el techo general, y eso queda fuera de alcance.
- `activitylog:clean <canal> --days=N` (como el de `vecino`, `routes/console.php:199`) no sirve acá: no tiene ensayo, no deja constancia y exige N ≥ 1 fijo en el archivo de rutas.
- Todos los plazos existentes tienen un valor por defecto que borra. El de este plan no: sin valor, no borra.
- Teléfonos de terreno: la tabla `dispositivos_de_terreno` (modelo `App\Models\DispositivoDeTerreno`, su factory, `App\Support\Terreno\TelefonosDeTerreno`) **no existe en esta rama**: la introduce `feature/claude-telefono-vinculado-20261118`, que no trae ningún plazo ni purga. Allí `ultimo_uso_en` sólo se actualiza al ingresar (`TelefonosDeTerreno::registrar()`), la sesión dura 30 días y `personal_access_tokens.dispositivo_de_terreno_id` es `nullOnDelete`; una fila revocada (`revocado_en`) es lo que impide que ese aparato vuelva a entrar (`motivoDeBloqueo()`).

**Decisiones de diseño de este plan.**

1. Un solo canal nuevo, `lecturas`, en `activity_log`, con sujeto = el incidente, autor = la cuenta, `properties` = `pantalla` y `expuso_datos_del_denunciante` (booleano), y nada más: ni folio, ni nombre, ni teléfono, ni RUT, ni IP. Reemplaza las dos trazas anteriores (no se duplican).
2. Se anota toda apertura de ficha, tenga o no denunciante identificado (el relato y la dirección también son datos de terceros).
3. Antirrebote con `Cache::add()` por (cuenta, incidente, pantalla) y ventana configurable (10 minutos): una operación de caché por apertura y a lo más un INSERT por ventana. Si la caché falla, se anota igual (prima la trazabilidad).
4. Sin migración: no hay tabla nueva. Sin interruptor Pennant: es una corrección de una traza que ya existe, y la purga nace apagada por configuración.
5. La purga es un comando propio por tipo de dato, con `--dry-run` (y `--seco`, el nombre que ya usa el repo), que falla sin borrar ante un valor inválido y deja una fila en el canal `retencion` con conteos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un servicio sin estado, un enum y dos comandos que siguen el patrón de purga que el repo ya tiene; una jerarquía de «purgadores» para dos casos sería sobrediseño.

## Tarea 1

**El registro único de lecturas de fichas (núcleo, sin conectarlo todavía).**

Archivos nuevos: `config/trazabilidad.php`, `app/Enums/PantallaDeLectura.php`, `app/Support/Trazabilidad/RegistroDeLecturas.php`, `tests/Feature/Trazabilidad/RegistroDeLecturasTest.php`. Archivo modificado: `.env.example`.

`config/trazabilidad.php` (con un comentario que diga que `conservar_dias` no tiene valor por defecto a propósito: lo define Asesoría Jurídica; vacío = la purga no borra nada):

```php
<?php

declare(strict_types=1);

return [
    'lecturas' => [
        'antirrebote_minutos' => (int) env('LECTURAS_ANTIRREBOTE_MINUTOS', 10),
        'conservar_dias' => env('LECTURAS_CONSERVAR_DIAS'),
    ],
];
```

`app/Enums/PantallaDeLectura.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum PantallaDeLectura: string
{
    case PanelEdicion = 'panel-edicion';
    case PanelLectura = 'panel-lectura';
    case Sala = 'sala';

    public function descripcion(): string
    {
        return match ($this) {
            self::PanelEdicion => 'abrió la ficha de un incidente en el panel (edición)',
            self::PanelLectura => 'abrió la ficha de un incidente en el panel (sólo lectura)',
            self::Sala => 'abrió la ficha de un incidente en la sala',
        };
    }

    public function muestraAlDenunciante(): bool
    {
        return $this !== self::Sala;
    }
}
```

`app/Support/Trazabilidad/RegistroDeLecturas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Trazabilidad;

use App\Enums\PantallaDeLectura;
use App\Models\Incidente;
use App\Models\User;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Support\Facades\Cache;
use Throwable;

final class RegistroDeLecturas
{
    public const CANAL = 'lecturas';

    /** @var array<string, string> canal => descripción */
    public const ANTERIORES = [
        'personas' => 'consultó la ficha de un incidente con datos de un denunciante',
        'sala' => 'abrió la ficha del incidente en la sala',
    ];

    public function anotar(?Authenticatable $quien, Incidente $incidente, PantallaDeLectura $pantalla): void
    {
        if (! $quien instanceof User) {
            return;
        }

        $llave = sprintf('lectura-de-ficha:%d:%d:%s', $quien->id, $incidente->id, $pantalla->value);

        if (! $this->tocaAnotar($llave)) {
            return;
        }

        try {
            activity(self::CANAL)
                ->causedBy($quien)
                ->performedOn($incidente)
                ->withProperties([
                    'pantalla' => $pantalla->value,
                    'expuso_datos_del_denunciante' => $pantalla->muestraAlDenunciante()
                        && ($incidente->reportante_telefono !== null || $incidente->reportante_rut_norm !== null),
                ])
                ->log($pantalla->descripcion());
        } catch (Throwable $error) {
            Cache::forget($llave);

            throw $error;
        }
    }

    private function tocaAnotar(string $llave): bool
    {
        $minutos = (int) config('trazabilidad.lecturas.antirrebote_minutos', 10);

        if ($minutos < 1) {
            return true;
        }

        try {
            return Cache::add($llave, true, now()->addMinutes($minutos));
        } catch (Throwable $error) {
            report($error);

            return true;
        }
    }
}
```

Reglas:

- El código de arriba pasó PHPStan nivel 8 y Pint en un prototipo; agregar los docblocks en español que expliquen el porqué (convención del repo), sin cambiar la lógica.
- `ANTERIORES` son las dos trazas que este plan reemplaza; la purga de la Tarea 4 las incluye. No renombrar esas cadenas.
- Si el INSERT falla se suelta la llave del antirrebote y se relanza: una lectura no registrada no debe quedar «tapada» por la ventana.
- `.env.example`: agregar al final, comentadas (lo exige `tests/Feature/DocumentacionAlDiaTest.php`):

  un comentario de cuatro líneas que diga «Trazabilidad de lecturas de fichas (Ley 21.719): minutos en que reabrir la misma ficha no suma otra fila, y días que se conserva ese registro. El plazo NO tiene valor por defecto: vacío, `lecturas:purgar` no borra nada. Lo define Asesoría Jurídica.», seguido de estas dos líneas, cada una comentada con `#` y un espacio delante (acá van sin el `#` para no confundir al validador del plan):

```
LECTURAS_ANTIRREBOTE_MINUTOS=10
LECTURAS_CONSERVAR_DIAS=
```

Tests de aceptación — `tests/Feature/Trazabilidad/RegistroDeLecturasTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\PantallaDeLectura;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Trazabilidad\RegistroDeLecturas;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

function lecturasAnotadas(): int
{
    return Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->count();
}

it('anota quién abrió qué incidente y desde qué pantalla, sin copiar nada del denunciante', function () {
    $quien = User::factory()->create();
    $incidente = Incidente::factory()->create([
        'reportado_por' => 'Juana Denunciante',
        'reportante_telefono' => '+56911112222',
        'reportante_rut_norm' => '11111111-1',
        'reportante_correo' => 'juana.denunciante@example.com',
    ]);

    app(RegistroDeLecturas::class)->anotar($quien, $incidente, PantallaDeLectura::PanelEdicion);

    $fila = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();

    expect($fila->causer_id)->toBe($quien->id)
        ->and($fila->subject_type)->toBe($incidente->getMorphClass())
        ->and($fila->subject_id)->toBe($incidente->id)
        ->and($fila->description)->toBe('abrió la ficha de un incidente en el panel (edición)')
        ->and($fila->properties->all())->toBe([
            'pantalla' => 'panel-edicion',
            'expuso_datos_del_denunciante' => true,
        ])
        ->and($fila->created_at)->not->toBeNull();

    $crudo = json_encode($fila->getAttributes(), JSON_UNESCAPED_UNICODE);

    expect($crudo)
        ->not->toContain('Juana')
        ->not->toContain('11112222')
        ->not->toContain('11111111')
        ->not->toContain('juana.denunciante')
        ->not->toContain($incidente->folio);
});

it('no anota otra fila si la misma persona reabre la misma ficha dentro de la ventana, y sí pasada la ventana', function () {
    config(['trazabilidad.lecturas.antirrebote_minutos' => 10]);
    $quien = User::factory()->create();
    $incidente = Incidente::factory()->create();
    $registro = app(RegistroDeLecturas::class);

    $registro->anotar($quien, $incidente, PantallaDeLectura::Sala);
    $registro->anotar($quien, $incidente, PantallaDeLectura::Sala);
    $this->travel(9)->minutes();
    $registro->anotar($quien, $incidente, PantallaDeLectura::Sala);

    expect(lecturasAnotadas())->toBe(1);

    $this->travel(2)->minutes();
    $registro->anotar($quien, $incidente, PantallaDeLectura::Sala);

    expect(lecturasAnotadas())->toBe(2);
});

it('el antirrebote es por persona, por incidente y por pantalla', function () {
    $ana = User::factory()->create();
    $luis = User::factory()->create();
    $uno = Incidente::factory()->create();
    $otro = Incidente::factory()->create();
    $registro = app(RegistroDeLecturas::class);

    $registro->anotar($ana, $uno, PantallaDeLectura::Sala);
    $registro->anotar($luis, $uno, PantallaDeLectura::Sala);
    $registro->anotar($ana, $otro, PantallaDeLectura::Sala);
    $registro->anotar($ana, $uno, PantallaDeLectura::PanelLectura);

    expect(lecturasAnotadas())->toBe(4);
});

it('con el antirrebote en cero anota cada apertura', function () {
    config(['trazabilidad.lecturas.antirrebote_minutos' => 0]);
    $quien = User::factory()->create();
    $incidente = Incidente::factory()->create();

    app(RegistroDeLecturas::class)->anotar($quien, $incidente, PantallaDeLectura::Sala);
    app(RegistroDeLecturas::class)->anotar($quien, $incidente, PantallaDeLectura::Sala);

    expect(lecturasAnotadas())->toBe(2);
});

it('si la caché del antirrebote falla, la lectura se anota igual', function () {
    $quien = User::factory()->create();
    $incidente = Incidente::factory()->create();

    Cache::shouldReceive('add')->once()->andThrow(new RuntimeException('sin caché'));

    app(RegistroDeLecturas::class)->anotar($quien, $incidente, PantallaDeLectura::Sala);

    expect(lecturasAnotadas())->toBe(1);
});

it('la sala nunca declara haber expuesto datos del denunciante: su ficha no los trae', function () {
    $quien = User::factory()->create();
    $incidente = Incidente::factory()->create([
        'reportante_telefono' => '+56911112222',
        'reportante_rut_norm' => '11111111-1',
    ]);

    app(RegistroDeLecturas::class)->anotar($quien, $incidente, PantallaDeLectura::Sala);

    expect(Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole()->properties['expuso_datos_del_denunciante'])->toBeFalse();
});

it('sin una cuenta del sistema no anota nada', function () {
    app(RegistroDeLecturas::class)->anotar(null, Incidente::factory()->create(), PantallaDeLectura::Sala);

    expect(lecturasAnotadas())->toBe(0);
});
```

Verificación:

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/RegistroDeLecturasTest.php'
bash "$S/verificar.sh" trazabilidad-y-retencion 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/RegistroDeLecturasTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Commit: `feat(trazabilidad): registro único de lecturas de fichas con antirrebote y sin datos del denunciante`

## Tarea 2

**El panel anota toda apertura de ficha (edición y sólo lectura) en el registro único.**

Archivos: `app/Filament/Resources/Incidentes/Pages/EditIncidente.php`, `app/Filament/Resources/Incidentes/Pages/ViewIncidente.php`, se **borra** `app/Filament/Resources/Incidentes/Pages/RegistraConsultaDelDenunciante.php`, test nuevo `tests/Feature/Trazabilidad/LecturaDeFichaEnElPanelTest.php`, y `tests/Feature/AccesoDatosPersonasTest.php`.

- `EditIncidente`: quitar `use RegistraConsultaDelDenunciante;` (línea 31) y en `mount()` (línea 302) reemplazar la llamada por:

```php
app(RegistroDeLecturas::class)->anotar(auth()->user(), $this->incidente(), PantallaDeLectura::PanelEdicion);
```

- `ViewIncidente`: lo mismo (líneas 24 y 36) con `$incidente` y `PantallaDeLectura::PanelLectura`.
- En los dos: importar `App\Enums\PantallaDeLectura` y `App\Support\Trazabilidad\RegistroDeLecturas` con `use` (Pint rechaza el nombre completo en línea) y corregir los docblocks que citan el trait borrado para que citen `RegistroDeLecturas`. La llamada va DESPUÉS de `parent::mount($record)`: ahí Filament ya autorizó, y a quien se le niega la ficha no se le anota nada.
- El trait queda sin uso: borrarlo. La traza `personas` de la ficha deja de escribirse (las otras dos del canal `personas` —recorrido GPS y geocodificador— no se tocan).
- `tests/Feature/AccesoDatosPersonasTest.php`: borrar los cuatro tests de la ficha (los `it(...)` de las líneas 46, 65, 85 y 108, con el comentario de bloque que precede al tercero) porque fijan el comportamiento que cambia (dos de ellos exigen que un incidente sin denunciante NO deje rastro). Los reemplaza el archivo nuevo. Conservar el `beforeEach`, el test del recorrido GPS (línea 133) y los `use` que éste necesite; actualizar el comentario de cabecera para que diga que la traza de la ficha vive en `tests/Feature/Trazabilidad/`.

Tests de aceptación — `tests/Feature/Trazabilidad/LecturaDeFichaEnElPanelTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\OrigenIncidente;
use App\Filament\Resources\Incidentes\IncidenteResource;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Roles;
use App\Support\Trazabilidad\RegistroDeLecturas;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->jefatura = User::factory()->create();
    $this->jefatura->assignRole(Roles::JEFATURA);
});

function incidenteConDenunciante(): Incidente
{
    return Incidente::factory()->create([
        'origen' => OrigenIncidente::Ciudadano,
        'reportante_telefono' => '+56911112222',
        'reportante_rut_norm' => '11111111-1',
    ]);
}

it('la ficha de edición deja anotado quién la abrió, sin el teléfono ni el RUT', function () {
    $incidente = incidenteConDenunciante();

    $this->actingAs($this->operador)
        ->get(IncidenteResource::getUrl('edit', ['record' => $incidente]))
        ->assertOk();

    $fila = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();

    expect($fila->causer_id)->toBe($this->operador->id)
        ->and($fila->subject_id)->toBe($incidente->id)
        ->and($fila->properties['pantalla'])->toBe('panel-edicion')
        ->and($fila->properties['expuso_datos_del_denunciante'])->toBeTrue()
        ->and($fila->properties->toJson())->not->toContain('+56911112222')
        ->and($fila->properties->toJson())->not->toContain('11111111-1');
});

it('la ficha de sólo lectura deja anotado quién la abrió, como otra pantalla', function () {
    $incidente = incidenteConDenunciante();

    $this->actingAs($this->jefatura)
        ->get(IncidenteResource::getUrl('view', ['record' => $incidente]))
        ->assertOk();

    $fila = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();

    expect($fila->causer_id)->toBe($this->jefatura->id)
        ->and($fila->subject_id)->toBe($incidente->id)
        ->and($fila->properties['pantalla'])->toBe('panel-lectura')
        ->and($fila->description)->toBe('abrió la ficha de un incidente en el panel (sólo lectura)');
});

it('abrir un incidente sin denunciante identificado también queda anotado, y dice que no expuso sus datos', function () {
    $incidente = Incidente::factory()->create([
        'origen' => OrigenIncidente::Camara,
        'reportante_telefono' => null,
        'reportante_rut_norm' => null,
    ]);

    $this->actingAs($this->operador)
        ->get(IncidenteResource::getUrl('edit', ['record' => $incidente]))
        ->assertOk();

    $fila = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();

    expect($fila->subject_id)->toBe($incidente->id)
        ->and($fila->properties['expuso_datos_del_denunciante'])->toBeFalse();
});

it('recargar la ficha del panel no suma filas', function () {
    $incidente = incidenteConDenunciante();
    $url = IncidenteResource::getUrl('edit', ['record' => $incidente]);

    $this->actingAs($this->operador)->get($url)->assertOk();
    $this->actingAs($this->operador)->get($url)->assertOk();
    $this->actingAs($this->operador)->get($url)->assertOk();

    expect(Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->count())->toBe(1);
});

it('ya no escribe la traza anterior en el canal personas', function () {
    $incidente = incidenteConDenunciante();

    $this->actingAs($this->operador)
        ->get(IncidenteResource::getUrl('edit', ['record' => $incidente]))
        ->assertOk();

    expect(Activity::query()->where('log_name', 'personas')->count())->toBe(0);
});

it('a quien no puede abrir la ficha no se le anota una lectura', function () {
    $incidente = incidenteConDenunciante();
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->actingAs($sinPermiso)
        ->get(IncidenteResource::getUrl('edit', ['record' => $incidente]))
        ->assertForbidden();

    expect(Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->count())->toBe(0);
});
```

Verificación:

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/LecturaDeFichaEnElPanelTest.php'
bash "$S/verificar.sh" trazabilidad-y-retencion 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/LecturaDeFichaEnElPanelTest.php tests/Feature/AccesoDatosPersonasTest.php tests/Feature/IncidenteFormDatosDelReportanteTest.php tests/Feature/Papelera/PapeleraDeIncidentesTest.php'
```

Commit: `feat(panel): abrir la ficha de un incidente queda anotado siempre, una vez por ventana`

## Tarea 3

**La sala anota en el registro único, y la jefatura puede filtrar las lecturas en Auditoría.**

Archivos: `app/Http/Controllers/Consola/SalaController.php`, `app/Filament/Resources/ActivityResource.php`, test nuevo `tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php`, y `tests/Feature/Consola/FichaDeIncidenteTest.php`.

- `SalaController::ficha()` (líneas 72-75): reemplazar el bloque `activity('sala')…->log(...)` por

```php
app(RegistroDeLecturas::class)->anotar(auth()->user(), $incidente, PantallaDeLectura::Sala);
```

  después del `Gate::authorize('view', $incidente)`, con sus dos `use`. No cambia la respuesta JSON ni nada del lado React (no hay cambios en `resources/js`).
- `ActivityResource`: agregar la constante

```php
/** Canales que se pueden filtrar por nombre en la tabla. */
public const REGISTROS = [
    RegistroDeLecturas::CANAL => 'Lecturas de fichas',
    'retencion' => 'Purgas por plazo',
];
```

  (con `use App\Support\Trazabilidad\RegistroDeLecturas;`) y, en `->filters([...])` (línea 142), después del filtro de evento: `SelectFilter::make('log_name')->label('Registro')->options(self::REGISTROS),`. (El canal `retencion` lo escribe la Tarea 4; `'retencion'` va literal acá para no depender de ella.) La columna «Acción» ya muestra la descripción con mayúscula inicial y «Entidad» ya traduce `Incidente`: no se agregan columnas.
- `tests/Feature/Consola/FichaDeIncidenteTest.php`: borrar el test `deja registrado quién abrió la ficha` (líneas 66-73; lo reemplaza el archivo nuevo) y el `use Spatie\Activitylog\Models\Activity;` si queda sin uso.
- Accesibilidad: el filtro es un `SelectFilter` estándar de Filament con etiqueta visible; no se agrega marcado propio.

Tests de aceptación — `tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\ActivityResource;
use App\Filament\Resources\ActivityResource\Pages\ListActivities;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Roles;
use App\Support\Trazabilidad\RegistroDeLecturas;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
});

it('abrir la ficha en la sala deja anotado quién, qué incidente y que fue la sala', function () {
    $incidente = Incidente::factory()->create([
        'reportante_telefono' => '+56911112222',
        'reportante_rut_norm' => '11111111-1',
    ]);

    $this->actingAs($this->operador)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();

    $fila = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();

    expect($fila->causer_id)->toBe($this->operador->id)
        ->and($fila->subject_id)->toBe($incidente->id)
        ->and($fila->description)->toBe('abrió la ficha de un incidente en la sala')
        ->and($fila->properties->all())->toBe(['pantalla' => 'sala', 'expuso_datos_del_denunciante' => false]);
});

it('reabrir la ficha en la sala dentro de la ventana no suma filas', function () {
    $incidente = Incidente::factory()->create();

    foreach (range(1, 4) as $vez) {
        $this->actingAs($this->operador)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();
    }

    expect(Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->count())->toBe(1)
        ->and(Activity::query()->where('log_name', 'sala')->count())->toBe(0);
});

it('una ficha negada no deja lectura', function () {
    $incidente = Incidente::factory()->create();
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->actingAs($sinPermiso)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertForbidden();

    expect(Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->count())->toBe(0);
});

it('la jefatura filtra las lecturas de fichas en Auditoría y las lee en español', function () {
    $jefatura = User::factory()->create();
    $jefatura->assignRole(Roles::JEFATURA);
    $incidente = Incidente::factory()->create();

    $this->actingAs($this->operador)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();

    $lectura = Activity::query()->where('log_name', RegistroDeLecturas::CANAL)->sole();
    $otra = Activity::query()->create(['log_name' => 'despacho', 'description' => 'transicion']);

    Livewire::actingAs($jefatura)
        ->test(ListActivities::class)
        ->filterTable('log_name', RegistroDeLecturas::CANAL)
        ->assertCanSeeTableRecords([$lectura])
        ->assertCanNotSeeTableRecords([$otra])
        ->assertTableColumnFormattedStateSet('description', 'Abrió la ficha de un incidente en la sala', $lectura)
        ->assertTableColumnFormattedStateSet('subject_type', 'Incidente', $lectura);
});

it('quien no tiene el permiso de la bitácora no ve las lecturas', function () {
    $this->actingAs($this->operador)
        ->get(ActivityResource::getUrl('index'))
        ->assertForbidden();
});
```

Verificación:

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php'
bash "$S/verificar.sh" trazabilidad-y-retencion 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php tests/Feature/Consola/FichaDeIncidenteTest.php tests/Feature/Panel/AuditoriaEnEspanolTest.php tests/Feature/Papelera/AuditoriaParaJefaturaTest.php tests/Feature/Consola/BitacoraLegibleTest.php'
```

Commit: `feat(sala): la ficha de la sala anota la lectura una vez por ventana y Auditoría filtra las lecturas`

## Tarea 4

**Purga por plazo del registro de lecturas: apagada sin plazo, con ensayo y con constancia.**

Archivos nuevos: `app/Support/Trazabilidad/PlazoDeRetencion.php`, `app/Support/Trazabilidad/ConstanciaDePurga.php`, `app/Console/Commands/PurgarLecturas.php`, `tests/Feature/Trazabilidad/PurgaDeLecturasTest.php`. Modificados: `routes/console.php`, `CHANGELOG.md`, `docs/DESPLIEGUE.md`, `docs/privacidad/decisiones-del-municipio.md`.

`app/Support/Trazabilidad/PlazoDeRetencion.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Trazabilidad;

final class PlazoDeRetencion
{
    private function __construct(public readonly ?int $dias, public readonly bool $valido) {}

    public static function deConfig(string $clave): self
    {
        $valor = config($clave);

        if ($valor === null || $valor === '') {
            return new self(null, true);
        }

        if (filter_var($valor, FILTER_VALIDATE_INT) === false || (int) $valor < 1) {
            return new self(null, false);
        }

        return new self((int) $valor, true);
    }
}
```

`app/Support/Trazabilidad/ConstanciaDePurga.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Trazabilidad;

use Carbon\CarbonInterface;

final class ConstanciaDePurga
{
    public const CANAL = 'retencion';

    public const DESCRIPCION = 'purga por plazo de retención';

    public static function dejar(string $que, int $borradas, int $dias, CarbonInterface $corte): void
    {
        activity(self::CANAL)
            ->withProperties([
                'que' => $que,
                'borradas' => $borradas,
                'dias' => $dias,
                'corte' => $corte->toDateString(),
            ])
            ->log(self::DESCRIPCION);
    }
}
```

`app/Console/Commands/PurgarLecturas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Support\Trazabilidad\ConstanciaDePurga;
use App\Support\Trazabilidad\PlazoDeRetencion;
use App\Support\Trazabilidad\RegistroDeLecturas;
use Carbon\CarbonInterface;
use Illuminate\Console\Command;
use Illuminate\Database\Eloquent\Builder;
use Spatie\Activitylog\Models\Activity;

class PurgarLecturas extends Command
{
    public const CLAVE = 'trazabilidad.lecturas.conservar_dias';

    protected $signature = 'lecturas:purgar
        {--seco : Ensayo: dice cuántas filas borraría y no borra nada}
        {--dry-run : Lo mismo que --seco}';

    protected $description = 'Borra el registro de lecturas de fichas más viejo que el plazo definido (apagada si no hay plazo)';

    public function handle(): int
    {
        $plazo = PlazoDeRetencion::deConfig(self::CLAVE);

        if (! $plazo->valido) {
            $this->error('LECTURAS_CONSERVAR_DIAS no es un número entero de días mayor que cero. No se borró nada.');

            return self::FAILURE;
        }

        if ($plazo->dias === null) {
            $this->info('Purga de lecturas de fichas APAGADA: no hay plazo definido (LECTURAS_CONSERVAR_DIAS). No se borró nada.');

            return self::SUCCESS;
        }

        $dias = $plazo->dias;
        $corte = now()->subDays($dias);
        $techo = (int) config('activitylog.clean_after_days');

        if ($techo > 0 && $dias > $techo) {
            $this->warn("El plazo ({$dias} días) supera el de toda la bitácora ({$techo} días): la purga general borra antes.");
        }

        if ($this->option('seco') || $this->option('dry-run')) {
            $porBorrar = $this->fueraDePlazo($corte)->count();
            $this->info("Ensayo: se borrarían {$porBorrar} lecturas de fichas anteriores a {$corte->toDateString()} ({$dias} días). No se borró nada.");

            return self::SUCCESS;
        }

        $borradas = 0;

        do {
            $lote = $this->fueraDePlazo($corte)->limit(2000)->delete();
            $borradas += $lote;
        } while ($lote > 0);

        ConstanciaDePurga::dejar('lecturas-de-fichas', $borradas, $dias, $corte);

        $this->info("Lecturas de fichas purgadas: {$borradas} anteriores a {$corte->toDateString()} ({$dias} días).");

        return self::SUCCESS;
    }

    /** @return Builder<Activity> */
    private function fueraDePlazo(CarbonInterface $corte): Builder
    {
        return Activity::query()
            ->where('created_at', '<', $corte)
            ->where(function (Builder $consulta): void {
                $consulta->where('log_name', RegistroDeLecturas::CANAL);

                foreach (RegistroDeLecturas::ANTERIORES as $canal => $descripcion) {
                    $consulta->orWhere(fn (Builder $anterior) => $anterior
                        ->where('log_name', $canal)
                        ->where('description', $descripcion));
                }
            });
    }
}
```

`routes/console.php`: después del bloque de `activitylog:clean --force` (línea 138-142) y antes del de `queue:prune-failed`, con un comentario de bloque que diga que sin plazo definido la corrida termina bien sin borrar nada, y por qué va a las 00:50 (después de la purga general de las 00:45 y antes del respaldo de la 01:30):

```php
Schedule::command('lecturas:purgar')
    ->dailyAt('00:50')
    ->withoutOverlapping()
    ->monitorName('purga-lecturas-de-fichas')
    ->graceTimeInMinutes(60);
```

Reglas:

- Sin plazo (`null` o vacío): sale con éxito, dice «APAGADA», no borra y no deja constancia. Con un valor que no es un entero ≥ 1: falla (código ≠ 0, para que el vigilante de tareas lo avise) y no borra.
- La constancia (`activity('retencion')`) lleva sólo qué se purgó, cuántas filas, los días y la fecha de corte. Nunca ids de cuentas ni de incidentes. Se deja también con cero filas (prueba de que corrió). El ensayo no deja constancia.
- Nada va a `Log::` ni a Telegram.
- Docs:
  - `CHANGELOG.md`, en «Sin publicar» → «Agregado», una entrada que diga, en lenguaje de quien opera: toda apertura de la ficha de un incidente (panel, edición y sólo lectura; sala) queda en Auditoría con quién, qué incidente, cuándo y desde qué pantalla, sin datos del denunciante; reabrir dentro de 10 minutos no suma filas; filtro «Registro» → «Lecturas de fichas»; las trazas anteriores (`personas` de la ficha y `sala`) dejan de escribirse; comando `lecturas:purgar` con `--dry-run`, **apagado** hasta definir `LECTURAS_CONSERVAR_DIAS`; **al desplegar: sin migraciones; variables opcionales `LECTURAS_ANTIRREBOTE_MINUTOS` y `LECTURAS_CONSERVAR_DIAS`; no definir el plazo sin la respuesta de Asesoría Jurídica**; candados `tests/Feature/Trazabilidad/`.
  - `docs/DESPLIEGUE.md`: sección nueva «Lecturas de fichas y purga por plazo» con: qué se registra y dónde se ve; que la purga general de la bitácora (365 días) sigue alcanzando a este canal; el procedimiento para encender la purga (definir la variable, `php artisan config:cache`, correr `php artisan lecturas:purgar --dry-run`, revisar el número, y recién entonces dejar que corra a las 00:50); cómo apagarla (vaciar la variable); y dónde queda la constancia (Auditoría → Registro → «Purgas por plazo»).
  - `docs/privacidad/decisiones-del-municipio.md`: sección nueva «14. Registro de lecturas de fichas y su plazo (2026-11-18)» que describa el tratamiento (quién, qué incidente, cuándo, pantalla; sin datos del denunciante; lo lee quien tiene `view_any_activity`) y deje **como preguntas abiertas, sin responderlas**: plazo de conservación del registro de lecturas; si debe poder superar los 365 días de la bitácora general; base de licitud del registro (es dato personal de los funcionarios); quién puede consultarlo y si la consulta debe quedar registrada también en el panel; si el funcionario debe ser informado de que sus lecturas se registran.

Tests de aceptación — `tests/Feature/Trazabilidad/PurgaDeLecturasTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Trazabilidad\ConstanciaDePurga;
use App\Support\Trazabilidad\RegistroDeLecturas;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

function filaDeBitacoraDeHace(int $dias, string $canal, string $descripcion): Activity
{
    $fila = Activity::query()->create(['log_name' => $canal, 'description' => $descripcion]);
    Activity::query()->whereKey($fila->id)->update(['created_at' => now()->subDays($dias)]);

    return $fila;
}

function lecturaDeHace(int $dias): Activity
{
    return filaDeBitacoraDeHace($dias, RegistroDeLecturas::CANAL, 'abrió la ficha de un incidente en la sala');
}

function existeEnLaBitacora(Activity $fila): bool
{
    return Activity::query()->whereKey($fila->id)->exists();
}

it('nace apagada: sin plazo definido no borra nada ni deja constancia', function () {
    expect(config('trazabilidad.lecturas.conservar_dias'))->toBeNull();

    $antigua = lecturaDeHace(4000);

    $this->artisan('lecturas:purgar')
        ->expectsOutputToContain('APAGADA')
        ->assertSuccessful();

    expect(existeEnLaBitacora($antigua))->toBeTrue()
        ->and(Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->count())->toBe(0);
});

it('un plazo que no es un entero positivo falla y no borra nada', function (mixed $valor) {
    config(['trazabilidad.lecturas.conservar_dias' => $valor]);
    $antigua = lecturaDeHace(4000);

    $this->artisan('lecturas:purgar')->assertFailed();

    expect(existeEnLaBitacora($antigua))->toBeTrue();
})->with(['0', '-5', 'abc', '12.5', 0]);

it('el ensayo dice cuántas borraría y no borra nada', function (string $opcion) {
    config(['trazabilidad.lecturas.conservar_dias' => '90']);
    $antiguas = [lecturaDeHace(91), lecturaDeHace(200)];
    lecturaDeHace(10);

    $this->artisan('lecturas:purgar', [$opcion => true])
        ->expectsOutputToContain('se borrarían 2 lecturas')
        ->assertSuccessful();

    expect(existeEnLaBitacora($antiguas[0]))->toBeTrue()
        ->and(existeEnLaBitacora($antiguas[1]))->toBeTrue()
        ->and(Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->count())->toBe(0);
})->with(['--dry-run', '--seco']);

it('con plazo borra las lecturas fuera de plazo, también las del formato anterior, y nada más', function () {
    config(['trazabilidad.lecturas.conservar_dias' => 90]);

    $vieja = lecturaDeHace(91);
    $viejaDelPanel = filaDeBitacoraDeHace(91, 'personas', 'consultó la ficha de un incidente con datos de un denunciante');
    $viejaDeLaSala = filaDeBitacoraDeHace(91, 'sala', 'abrió la ficha del incidente en la sala');
    $reciente = lecturaDeHace(89);
    $recorridoGps = filaDeBitacoraDeHace(91, 'personas', 'consultó el recorrido GPS de un turno');
    $foto = filaDeBitacoraDeHace(91, 'fotos', 'vio una foto de terreno');

    $this->artisan('lecturas:purgar')
        ->expectsOutputToContain('purgadas: 3')
        ->assertSuccessful();

    expect(existeEnLaBitacora($vieja))->toBeFalse()
        ->and(existeEnLaBitacora($viejaDelPanel))->toBeFalse()
        ->and(existeEnLaBitacora($viejaDeLaSala))->toBeFalse()
        ->and(existeEnLaBitacora($reciente))->toBeTrue()
        ->and(existeEnLaBitacora($recorridoGps))->toBeTrue()
        ->and(existeEnLaBitacora($foto))->toBeTrue();
});

it('cada purga deja constancia con conteos y sin datos de nadie', function () {
    config(['trazabilidad.lecturas.conservar_dias' => 90]);
    $this->travelTo('2026-11-18 00:50:00');
    lecturaDeHace(91);
    lecturaDeHace(120);

    $this->artisan('lecturas:purgar')->assertSuccessful();

    $constancia = Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->sole();

    expect($constancia->description)->toBe('purga por plazo de retención')
        ->and($constancia->causer_id)->toBeNull()
        ->and($constancia->subject_id)->toBeNull()
        ->and($constancia->properties->all())->toBe([
            'que' => 'lecturas-de-fichas',
            'borradas' => 2,
            'dias' => 90,
            'corte' => '2026-08-20',
        ]);
});

it('una purga que no encontró nada deja igual su constancia en cero', function () {
    config(['trazabilidad.lecturas.conservar_dias' => 90]);

    $this->artisan('lecturas:purgar')->assertSuccessful();

    expect(Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->sole()->properties['borradas'])->toBe(0);
});

it('avisa cuando el plazo supera el de toda la bitácora', function () {
    config(['trazabilidad.lecturas.conservar_dias' => 730, 'activitylog.clean_after_days' => 365]);

    $this->artisan('lecturas:purgar', ['--dry-run' => true])
        ->expectsOutputToContain('supera el de toda la bitácora')
        ->assertSuccessful();
});

it('se agenda de madrugada, después de la purga general de la bitácora y antes del respaldo', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($evento): bool => str_contains((string) $evento->command, 'lecturas:purgar'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('50 0 * * *');
});
```

Verificación:

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/PurgaDeLecturasTest.php'
bash "$S/verificar.sh" trazabilidad-y-retencion 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/PurgaDeLecturasTest.php tests/Feature/TareasVigiladasTest.php tests/Feature/PurgaDeAuditoriaTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/LarastanVeLosComandosDeLaAppTest.php'
```

Commit: `feat(retencion): purga por plazo del registro de lecturas, apagada sin plazo, con ensayo y constancia`

## Tarea 5

**CONDICIONADA — Purga por plazo de los teléfonos de terreno.**

**Precondición, que se comprueba antes de empezar:** `feature/claude-telefono-vinculado-20261118` está fusionada en la base de esta rama, es decir, existen `app/Models/DispositivoDeTerreno.php`, `database/factories/DispositivoDeTerrenoFactory.php`, `app/Support/Terreno/TelefonosDeTerreno.php` y la migración `2026_11_18_150000_crear_dispositivos_de_terreno.php`. **Si no existen, esta tarea NO se construye ni se simula** (no copiar esos archivos de la otra rama, no crear la tabla): se detiene acá y se reporta; las Tareas 1 a 4 son entregables por sí solas. Al sellar el plan con esa rama todavía sin fusionar, esta tarea se saca entera y pasa a un segundo plan (`retencion-telefonos`) con este mismo texto. Nada de las Tareas 1 a 4 depende de ésta.

Archivos nuevos: `app/Console/Commands/PurgarTelefonosDeTerreno.php`, `tests/Feature/Trazabilidad/PurgaDeTelefonosDeTerrenoTest.php`. Modificados: `config/trazabilidad.php`, `routes/console.php`, `.env.example`, `CHANGELOG.md`, `docs/DESPLIEGUE.md`, `docs/privacidad/decisiones-del-municipio.md`.

`config/trazabilidad.php`: agregar, al mismo nivel que `lecturas`:

```php
'telefonos_de_terreno' => [
    'conservar_dias' => env('TELEFONOS_DE_TERRENO_CONSERVAR_DIAS'),
],
```

`.env.example`: agregar la variable `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS=` (comentada con `#`, sin valor) bajo las dos líneas de la Tarea 1, con una línea de comentario que diga que vacío no borra nada.

`app/Console/Commands/PurgarTelefonosDeTerreno.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\DispositivoDeTerreno;
use App\Support\Trazabilidad\ConstanciaDePurga;
use App\Support\Trazabilidad\PlazoDeRetencion;
use Carbon\CarbonInterface;
use Illuminate\Console\Command;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Query\Builder as ConsultaBase;

class PurgarTelefonosDeTerreno extends Command
{
    public const CLAVE = 'trazabilidad.telefonos_de_terreno.conservar_dias';

    protected $signature = 'terreno:purgar-telefonos
        {--seco : Ensayo: dice cuántas filas borraría y no borra nada}
        {--dry-run : Lo mismo que --seco}';

    protected $description = 'Borra los teléfonos de terreno sin uso desde hace más que el plazo definido (apagada si no hay plazo)';

    public function handle(): int
    {
        $plazo = PlazoDeRetencion::deConfig(self::CLAVE);

        if (! $plazo->valido) {
            $this->error('TELEFONOS_DE_TERRENO_CONSERVAR_DIAS no es un número entero de días mayor que cero. No se borró nada.');

            return self::FAILURE;
        }

        if ($plazo->dias === null) {
            $this->info('Purga de teléfonos de terreno APAGADA: no hay plazo definido (TELEFONOS_DE_TERRENO_CONSERVAR_DIAS). No se borró nada.');

            return self::SUCCESS;
        }

        $dias = $plazo->dias;
        $corte = now()->subDays($dias);
        $revocados = $this->sinUsoDesde($corte)->whereNotNull('revocado_en')->count();

        if ($this->option('seco') || $this->option('dry-run')) {
            $porBorrar = $this->purgables($corte)->count();
            $this->info("Ensayo: se borrarían {$porBorrar} teléfonos de terreno sin uso desde antes de {$corte->toDateString()} ({$dias} días). No se borró nada. Revocados fuera de plazo que se conservan: {$revocados}.");

            return self::SUCCESS;
        }

        $borrados = 0;

        do {
            $lote = $this->purgables($corte)->limit(500)->delete();
            $borrados += $lote;
        } while ($lote > 0);

        ConstanciaDePurga::dejar('telefonos-de-terreno', $borrados, $dias, $corte);

        $this->info("Teléfonos de terreno purgados: {$borrados} sin uso desde antes de {$corte->toDateString()} ({$dias} días). Revocados fuera de plazo que se conservan: {$revocados}.");

        return self::SUCCESS;
    }

    /** @return Builder<DispositivoDeTerreno> */
    private function sinUsoDesde(CarbonInterface $corte): Builder
    {
        return DispositivoDeTerreno::query()->where(function (Builder $consulta) use ($corte): void {
            $consulta->where('ultimo_uso_en', '<', $corte)
                ->orWhere(fn (Builder $sinFecha) => $sinFecha->whereNull('ultimo_uso_en')->where('created_at', '<', $corte));
        });
    }

    /** @return Builder<DispositivoDeTerreno> */
    private function purgables(CarbonInterface $corte): Builder
    {
        return $this->sinUsoDesde($corte)
            ->whereNull('revocado_en')
            ->whereNotExists(fn (ConsultaBase $sesiones) => $sesiones
                ->selectRaw('1')
                ->from('personal_access_tokens')
                ->whereColumn('personal_access_tokens.dispositivo_de_terreno_id', 'dispositivos_de_terreno.id'));
    }
}
```

`routes/console.php`, a continuación del bloque de `lecturas:purgar`:

```php
Schedule::command('terreno:purgar-telefonos')
    ->dailyAt('00:55')
    ->withoutOverlapping()
    ->monitorName('purga-telefonos-de-terreno')
    ->graceTimeInMinutes(60);
```

Reglas:

- Se borra una fila sólo si lleva sin uso más que el plazo (`ultimo_uso_en`, o `created_at` si nunca se anotó uso), **no está revocada** y **no tiene ninguna sesión ligada** en `personal_access_tokens`.
- **Un teléfono revocado nunca se borra con este comando**: su fila es lo que le impide volver a entrar; borrarla lo rehabilitaría en silencio. El comando informa cuántos revocados fuera de plazo conserva. Qué plazo les corresponde es una decisión pendiente (fuera de alcance).
- La fila «sin identificar» sigue la misma regla que las demás.
- Misma semántica que la Tarea 4: sin plazo = apagada; valor inválido = falla sin borrar; `--dry-run`/`--seco`; constancia en `retencion` sólo con conteos (nunca la huella, la etiqueta ni la cuenta).
- Docs: `CHANGELOG.md` (entrada: comando `terreno:purgar-telefonos`, apagado hasta definir `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS`; no borra revocados ni teléfonos con sesión abierta; sin migraciones); `docs/DESPLIEGUE.md` (en «Teléfonos de la app de terreno», un apartado «Purga por plazo» con el mismo procedimiento de ensayo de la Tarea 4); `docs/privacidad/decisiones-del-municipio.md` §14 (agregar las preguntas abiertas: plazo de los teléfonos sin uso; plazo o conservación indefinida de los revocados).

Tests de aceptación — `tests/Feature/Trazabilidad/PurgaDeTelefonosDeTerrenoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\DispositivoDeTerreno;
use App\Models\User;
use App\Support\Terreno\TelefonosDeTerreno;
use App\Support\Trazabilidad\ConstanciaDePurga;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

function telefonoSinUsoHace(int $dias, array $datos = []): DispositivoDeTerreno
{
    return DispositivoDeTerreno::factory()->create([
        'primer_uso_en' => now()->subDays($dias + 30),
        'ultimo_uso_en' => now()->subDays($dias),
        ...$datos,
    ]);
}

function sigueElTelefono(DispositivoDeTerreno $telefono): bool
{
    return DispositivoDeTerreno::query()->whereKey($telefono->id)->exists();
}

it('nace apagada: sin plazo definido no borra ningún teléfono ni deja constancia', function () {
    expect(config('trazabilidad.telefonos_de_terreno.conservar_dias'))->toBeNull();

    $antiguo = telefonoSinUsoHace(4000);

    $this->artisan('terreno:purgar-telefonos')
        ->expectsOutputToContain('APAGADA')
        ->assertSuccessful();

    expect(sigueElTelefono($antiguo))->toBeTrue()
        ->and(Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->count())->toBe(0);
});

it('un plazo que no es un entero positivo falla y no borra ningún teléfono', function (mixed $valor) {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => $valor]);
    $antiguo = telefonoSinUsoHace(4000);

    $this->artisan('terreno:purgar-telefonos')->assertFailed();

    expect(sigueElTelefono($antiguo))->toBeTrue();
})->with(['0', '-5', 'abc']);

it('el ensayo dice cuántos teléfonos borraría y no borra nada', function (string $opcion) {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => '180']);
    $antiguo = telefonoSinUsoHace(181);
    telefonoSinUsoHace(10);

    $this->artisan('terreno:purgar-telefonos', [$opcion => true])
        ->expectsOutputToContain('se borrarían 1 teléfonos')
        ->assertSuccessful();

    expect(sigueElTelefono($antiguo))->toBeTrue()
        ->and(Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->count())->toBe(0);
})->with(['--dry-run', '--seco']);

it('borra los teléfonos sin uso fuera de plazo y respeta los recientes', function () {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => 180]);

    $antiguo = telefonoSinUsoHace(181);
    $sinIdentificar = telefonoSinUsoHace(181, ['identificador_hash' => TelefonosDeTerreno::SIN_IDENTIFICAR, 'etiqueta' => null]);
    $reciente = telefonoSinUsoHace(179);
    $sinFechaDeUso = DispositivoDeTerreno::factory()->create(['ultimo_uso_en' => null]);
    DispositivoDeTerreno::query()->whereKey($sinFechaDeUso->id)->update(['created_at' => now()->subDays(181)]);

    $this->artisan('terreno:purgar-telefonos')
        ->expectsOutputToContain('purgados: 3')
        ->assertSuccessful();

    expect(sigueElTelefono($antiguo))->toBeFalse()
        ->and(sigueElTelefono($sinIdentificar))->toBeFalse()
        ->and(sigueElTelefono($sinFechaDeUso))->toBeFalse()
        ->and(sigueElTelefono($reciente))->toBeTrue();
});

it('nunca borra un teléfono revocado: su fila es lo que le impide volver a entrar', function () {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => 180]);

    $revocado = telefonoSinUsoHace(4000);
    $revocado->forceFill(['revocado_en' => now()->subDays(3000)])->save();

    $this->artisan('terreno:purgar-telefonos')
        ->expectsOutputToContain('Revocados fuera de plazo que se conservan: 1')
        ->assertSuccessful();

    expect(sigueElTelefono($revocado))->toBeTrue()
        ->and(app(TelefonosDeTerreno::class)->quedoRevocado($revocado->refresh()))->toBeTrue();
});

it('no borra un teléfono que todavía tiene una sesión abierta', function () {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => 180]);

    $conSesion = telefonoSinUsoHace(181);
    $cuenta = User::query()->findOrFail($conSesion->user_id);
    $cuenta->createToken('app-terreno', ['terreno'])->accessToken
        ->forceFill(['dispositivo_de_terreno_id' => $conSesion->id])
        ->save();

    $this->artisan('terreno:purgar-telefonos')->assertSuccessful();

    expect(sigueElTelefono($conSesion))->toBeTrue()
        ->and($cuenta->tokens()->count())->toBe(1);
});

it('deja constancia de la purga con conteos y sin la huella ni la cuenta', function () {
    config(['trazabilidad.telefonos_de_terreno.conservar_dias' => 180]);
    $this->travelTo('2026-11-18 00:55:00');
    $antiguo = telefonoSinUsoHace(181);

    $this->artisan('terreno:purgar-telefonos')->assertSuccessful();

    $constancia = Activity::query()->where('log_name', ConstanciaDePurga::CANAL)->sole();

    expect($constancia->causer_id)->toBeNull()
        ->and($constancia->subject_id)->toBeNull()
        ->and($constancia->properties->all())->toBe([
            'que' => 'telefonos-de-terreno',
            'borradas' => 1,
            'dias' => 180,
            'corte' => '2026-05-22',
        ])
        ->and(json_encode($constancia->getAttributes()))->not->toContain($antiguo->identificador_hash);
});

it('se agenda de madrugada, antes del respaldo', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($evento): bool => str_contains((string) $evento->command, 'terreno:purgar-telefonos'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('55 0 * * *');
});
```

Verificación:

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/PurgaDeTelefonosDeTerrenoTest.php'
bash "$S/verificar.sh" trazabilidad-y-retencion 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad/PurgaDeTelefonosDeTerrenoTest.php tests/Feature/TareasVigiladasTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/TelefonoVinculado'
```

Commit: `feat(retencion): purga por plazo de los teléfonos de terreno sin uso, apagada sin plazo y sin tocar los revocados`

## Tarea final

```bash
bash "$S/verificar.sh" trazabilidad-y-retencion final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" trazabilidad-y-retencion final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" trazabilidad-y-retencion final 'npm run test:js'
bash "$S/verificar.sh" trazabilidad-y-retencion final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" trazabilidad-y-retencion final 'npx tsc --noEmit'
bash "$S/verificar.sh" trazabilidad-y-retencion final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" trazabilidad-y-retencion final './vendor/bin/pint --test'
bash "$S/verificar.sh" trazabilidad-y-retencion final 'red-team-fuzzer .'
bash "$S/verificar.sh" trazabilidad-y-retencion final 'universal-pattern-detector --with-semgrep .'
```

No se corren specs de Playwright: el plan no cambia ninguna pantalla pública ni de la consola (la respuesta de la ficha de la sala es la misma; el único cambio visible es un filtro estándar en «Auditoría» del panel, cubierto por Pest).

## Fuera de alcance

- Fijar cualquier plazo: `LECTURAS_CONSERVAR_DIAS` y `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS` quedan sin valor hasta la respuesta de Asesoría Jurídica.
- Cambiar el techo general de la bitácora (`activitylog:clean --force`, 365 días) o excluir de él el canal `lecturas`. Si Jurídica pide conservar las lecturas más de 365 días, es otro plan (tabla propia o purga general por canal).
- Plazo o purga de los teléfonos revocados.
- Renombrar o migrar las filas ya escritas en los canales `personas` y `sala` (la purga las alcanza por su descripción; no se reescriben).
- Registrar lecturas en otras pantallas: listados y tablero, reproducción de un incidente cerrado (ya deja su traza en `personas`), ficha del procedimiento, mapa, app de terreno, PWA del vecino. Fotos y audios conservan sus canales.
- Sacar las lecturas del listado de `/consola/eventos` o agregarles una vista por incidente («quién abrió este caso») dentro de la ficha.
- Aplicar la migración de `dispositivos_de_terreno` o fusionar la rama `feature/claude-telefono-vinculado-20261118`.
- Cambios en `resources/js`, en el APK o en permisos y roles.
- Publicar, desplegar o encender la purga en producción.

PLAN_LISTO
