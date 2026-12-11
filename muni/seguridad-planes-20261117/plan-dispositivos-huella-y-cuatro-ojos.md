# Plan: huella de firma inmutable desde el panel, auditoría de aplicaciones y cuatro ojos por origen de cuenta (dispositivos-graneros)

Slug: `huella-y-cuatro-ojos` · Base: `origin/develop` en `f5c8bd0` (2026-11-16) · Rama sugerida: `bugfix/huella-y-cuatro-ojos-20261117`
Repo: `/home/cesar/Dev/muni/dispositivos-graneros` (cuenta `muni-graneros`). Zona sensible (permisos, publicación de binarios): la aprobación del revisor queda provisional y la confirma otra casa.

BORRADOR: los tests y fragmentos se escribieron leyendo el código; **no se ejecutaron**. Antes de sellar, correr los comandos de verificación de cada tarea en el worktree (lección «ejecutar los comandos del plan antes de sellar»).

## Diagnóstico

Hallazgo ALTO: una sola sesión `super_admin` puede publicar un APK propio a los teléfonos que hagan su primera instalación por `/instalar`. Todo lo siguiente está verificado por lectura de `origin/develop` salvo donde dice «inferido».

**La huella se edita y nadie se entera**
- `app/Filament/Resources/AplicacionResource.php:53-61`: `TextInput::make('huella_certificado')` es editable en crear y en editar. El paquete sí se bloquea, pero solo en el formulario (`:50`, `->disabledOn('edit')`).
- `app/Models/Aplicacion.php:23-51`: sin `LogsActivity`, sin eventos; `huella_certificado` y `paquete` están en `$fillable` (`:30`). Ningún cambio de una aplicación queda en `activity_log`.
- `app/Policies/AplicacionPolicy.php:9-30`: solo `viewAny/view/create/update`; `super_admin` pasa todo por el `Gate::before` de Shield (`config/filament-shield.php:43-44`).
- `database/migrations/2026_10_01_000001_create_catalogo_tables.php:15-17`: `paquete` único, `huella_certificado char(64)`; `:24` `versiones_de_aplicacion.aplicacion_id` con `restrictOnDelete`; `:32-33` `subida_por` y `promovida_por` son FK a `users` sin cascada.
- `app/Services/Catalogo/PublicadorDeVersiones.php:37-43`: al subir se compara el paquete y, con `hash_equals`, la huella del APK contra `aplicaciones.huella_certificado`. Es la única reja de firma: quien cambia la fila cambia la reja.
- Otra ruta al mismo ataque: como el candado del paquete vive solo en el formulario, renombrar el paquete de la app real por una vía que no sea ese formulario liberaría `cl.graneros.seguridad.terreno` para crear una aplicación nueva con la huella del atacante (`/instalar` busca por paquete: `app/Http/Controllers/Catalogo/InstalarController.php:59`).

**Cuatro ojos compara solo dos ids**
- `app/Services/Catalogo/PublicadorDeVersiones.php:102-104`: `Feature::active('catalogo-cuatro-ojos') && $version->subida_por === $por->id`. Nada más.
- Se apaga solo por consola: `config/features.php:34-37` (`'catalogo-cuatro-ojos' => true`) y `app/Console/Commands/FeatureCommand.php:67-71` (`php artisan feature catalogo-cuatro-ojos apagada`); `config/catalogo.php:14-17` lo documenta. El comando no deja registro en `activity_log`.
- Audita con `activity('catalogo')`: publicar (`:86-90`) y promover (`:112-115`).
- `app/Models/VersionDeAplicacion.php:24-27,37-40`: `subida_por`, `promovida_por`, `promovida_en`, `canal` (`App\Enums\Canal`: `piloto`/`estable`).
- `app/Filament/Resources/VersionDeAplicacionResource.php:69-78`: la acción «Promover a estable» muestra el mensaje de `ApkRechazado` en un aviso «No se promovió».

**Cuentas: no se guarda quién las creó**
- `app/Filament/Resources/UserResource.php:102-128` y `app/Policies/UserPolicy.php:23-49`: un `super_admin` crea cuentas, les da cualquier rol y edita cualquier cuenta (también la contraseña, `:60-86`).
- `app/Support/GuardaDeRolAdministrador.php:40-59`: solo impide repartir `super_admin` a quien no lo tiene. No aplica al atacante.
- `app/Models/User.php:50-56`: `LogsActivity` con `logOnly(['name','email'])`; no hay columna de autoría (`tests/Feature/EsquemaDiagramaTest.php:12`). La creación sí queda en `activity_log` con su `causer`, pero la bitácora se poda a los 365 días (`routes/console.php:62`, `activitylog:clean`; `clean_after_days` del paquete, sin `config/activitylog.php` propio) y `env:clean-data --auditoria` la vacía (`app/Console/Commands/CleanData.php:23,42`): no sirve como dato de una regla de autorización.

**Lo que el manual promete** (`docs/manual/catalogo/administrador-del-catalogo.md`): `:13-14` «ninguna sola puede publicar una versión y además dejarla llegar a todos»; `:150-169` cuatro ojos = «otra persona distinta de la que la subió»; `:273-274` «cada acción … queda registrada»; `:67` el paquete «no se puede cambiar». Hoy las dos primeras no se cumplen frente a un `super_admin`.

**Tests existentes**: `tests/Feature/Catalogo/PublicadorDeVersionesTest.php:78-104` (cuatro ojos), `tests/Feature/Catalogo/PanelDeVersionesTest.php:68-114` (promover y alta de aplicación), `tests/Feature/EsquemaDiagramaTest.php:11-14` (columnas de `users`). Los APK de prueba (leídos con el `LectorDeApk` del repo): `terreno-10100.apk` y `terreno-10101.apk` con la huella A; `terreno-otra-clave.apk` = mismo paquete, versionCode 10103, no depurable, huella B.

**Requisitos del entorno (comprobados el 2026-11-17)**
- `tools/dev/test-aislado.sh` existe. Uso: `tools/dev/test-aislado.sh <nombre> [args de pest]`. El nombre solo admite `[a-z0-9_]` (`:48`): **`huella-y-cuatro-ojos` sale con código 2**; el nombre correcto es `huella_y_cuatro_ojos` (el slug del arquitecto sigue con guiones).
- Con `--rojo`, un código 1 o 2 por entorno cuenta como «rojo» falso. Hoy el script fallaría por entorno: no corren `dispositivos-graneros-app-frankenphp` ni `-mariadb` (`:74-77`), y el `vendor/` del checkout principal no coincide con el `composer.lock` de `origin/develop` (Laravel 13.30.1 contra 13.42.0), así que un worktree no puede tomarlo prestado (`:84-92`) y este plan no corre composer.
- Antes de la tarea 1: stack arriba y `vendor/` igual al lock de develop (lo resuelve quien dirige, fuera del constructor), y esta comprobación en verde: `tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/PublicadorDeVersionesTest.php`. Todo rojo se acepta solo si la salida muestra fallos de Pest de los tests nuevos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos invariantes en eventos de modelo (el mismo estilo de `GuardaDeRolAdministrador`), una función de comprobación en el servicio que ya existe y un comando. No hay tres variantes de un mismo algoritmo ni tres consumidores que justifiquen Strategy o Chain of Responsibility; las tres comprobaciones de cuatro ojos son tres `if` seguidos.

## Tarea 1

**Huella y paquete inmutables en el modelo, campo bloqueado en el panel, y bitácora de `Aplicacion`.**

Archivos: `tests/Feature/Catalogo/HuellaInmutableTest.php` (nuevo), `app/Models/Aplicacion.php`, `app/Filament/Resources/AplicacionResource.php`.

Nota para todos los tests de este plan: Pest carga todos los archivos en un mismo proceso, así que las funciones y constantes globales de un test no pueden repetir nombres de otro (`copiaDelApk` y `apkSubido` ya existen en `PublicadorDeVersionesTest.php:17` y `PanelDeVersionesTest.php:37`). Los nombres de abajo son nuevos; no renombrarlos a los existentes.

Decisiones:
- El candado va en `updating` del modelo y no en la policy: el `Gate::before` salta toda policy para `super_admin`, y un evento cubre Livewire, acciones masivas e importadores. Se lanza `ValidationException`, igual que `GuardaDeRolAdministrador.php:56` (Livewire la muestra sin error 500).
- La huella queda libre mientras no haya versiones (corregir un error de tipeo, caso que el manual contempla en `:125`). Con una versión, solo la cambia `rotarHuellaPorConsola()`, que usa la tarea 2. La marca es una propiedad privada de la instancia: no se alcanza por asignación masiva ni por Livewire.
- El paquete nunca se cambia después de crear (cierra la ruta alternativa del diagnóstico).
- Límite conocido: `Aplicacion::query()->update()` y SQL directo no disparan eventos. No hay ninguna ruta web que lo haga hoy (grep de `huella_certificado`).
- `log_name` `catalogo`, el mismo de `PublicadorDeVersiones.php:86`.

Test primero (`tests/Feature/Catalogo/HuellaInmutableTest.php`):

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\AplicacionResource\Pages\EditAplicacion;
use App\Models\Aplicacion;
use App\Models\User;
use App\Models\VersionDeAplicacion;
use Database\Seeders\CatalogoSeeder;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Validation\ValidationException;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->seed(CatalogoSeeder::class);
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    $this->oficial = hash('sha256', 'certificado-oficial');
    $this->ajena = hash('sha256', 'certificado-ajeno');
    $this->aplicacion = Aplicacion::factory()->create(['huella_certificado' => $this->oficial]);

    $this->jefatura = User::factory()->create();
    $this->jefatura->assignRole('super_admin');
});

/** @return Illuminate\Database\Eloquent\Builder<Activity> */
function bitacoraDeLaAplicacion(Aplicacion $aplicacion, string $evento): Illuminate\Database\Eloquent\Builder
{
    return Activity::query()
        ->where('log_name', 'catalogo')
        ->where('subject_type', $aplicacion->getMorphClass())
        ->where('subject_id', $aplicacion->id)
        ->where('event', $evento);
}

it('sin versiones, la huella todavía se corrige desde el panel', function () {
    Livewire::actingAs($this->jefatura)
        ->test(EditAplicacion::class, ['record' => $this->aplicacion->getKey()])
        ->fillForm(['huella_certificado' => $this->ajena])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->ajena);
});

it('con una versión subida, ni un super_admin cambia la huella desde el panel', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id]);

    Livewire::actingAs($this->jefatura)
        ->test(EditAplicacion::class, ['record' => $this->aplicacion->getKey()])
        ->set('data.huella_certificado', $this->ajena)
        ->set('data.nombre', 'Nombre nuevo')
        ->call('save');

    $this->aplicacion->refresh();
    expect($this->aplicacion->huella_certificado)->toBe($this->oficial, 'la huella cambió desde el panel')
        ->and($this->aplicacion->nombre)->toBe('Nombre nuevo');
});

it('con una versión subida, el modelo rechaza el cambio por cualquier otra vía', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id]);

    expect(fn () => $this->aplicacion->update(['huella_certificado' => $this->ajena]))
        ->toThrow(ValidationException::class, 'no se cambia desde el panel');
    expect(fn () => $this->aplicacion->fresh()?->forceFill(['huella_certificado' => $this->ajena])->save())
        ->toThrow(ValidationException::class, 'no se cambia desde el panel');

    expect($this->aplicacion->fresh()?->huella_certificado)->toBe($this->oficial);
});

it('el paquete no se cambia después de crear la aplicación, haya o no versiones', function () {
    expect(fn () => $this->aplicacion->update(['paquete' => 'cl.graneros.otra']))
        ->toThrow(ValidationException::class, 'El paquete de una aplicación no se cambia');

    expect($this->aplicacion->fresh()?->paquete)->toBe('cl.graneros.seguridad.terreno');
});

it('el nombre y el mínimo se siguen editando con versiones subidas', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id]);

    $this->aplicacion->update(['nombre' => 'Terreno', 'version_minima' => 10100]);

    expect($this->aplicacion->fresh()?->version_minima)->toBe(10100);
});

it('la rotación explícita cambia la huella aunque haya versiones', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id]);

    $this->aplicacion->rotarHuellaPorConsola($this->ajena);

    expect($this->aplicacion->fresh()?->huella_certificado)->toBe($this->ajena);
    // La marca no queda puesta: el siguiente cambio vuelve a rechazarse.
    expect(fn () => $this->aplicacion->update(['huella_certificado' => $this->oficial]))
        ->toThrow(ValidationException::class);
});

it('crear, editar y borrar una aplicación queda en la bitácora con quién y qué', function () {
    $this->actingAs($this->jefatura);

    $nueva = Aplicacion::factory()->create([
        'paquete' => 'cl.graneros.inspeccion',
        'huella_certificado' => $this->oficial,
    ]);
    $creada = bitacoraDeLaAplicacion($nueva, 'created')->sole();

    expect($creada->causer_id)->toEqual($this->jefatura->id)
        ->and($creada->attribute_changes['attributes']['paquete'] ?? null)->toBe('cl.graneros.inspeccion')
        ->and($creada->attribute_changes['attributes']['huella_certificado'] ?? null)->toBe($this->oficial);

    $nueva->update(['huella_certificado' => $this->ajena]);
    $editada = bitacoraDeLaAplicacion($nueva, 'updated')->sole();

    expect($editada->causer_id)->toEqual($this->jefatura->id)
        ->and($editada->attribute_changes['old']['huella_certificado'] ?? null)->toBe($this->oficial)
        ->and($editada->attribute_changes['attributes']['huella_certificado'] ?? null)->toBe($this->ajena);

    $nueva->delete();

    expect(bitacoraDeLaAplicacion($nueva, 'deleted')->sole()->causer_id)->toEqual($this->jefatura->id);
});

it('un intento rechazado no deja una edición en la bitácora', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id]);

    try {
        $this->aplicacion->update(['huella_certificado' => $this->ajena]);
    } catch (ValidationException) {
        // Es lo esperado.
    }

    expect(bitacoraDeLaAplicacion($this->aplicacion, 'updated')->count())->toBe(0);
});
```

Implementación, `app/Models/Aplicacion.php` (agregar los `use` de `Illuminate\Validation\ValidationException`, `Spatie\Activitylog\Models\Concerns\LogsActivity` y `Spatie\Activitylog\Support\LogOptions`, los mismos espacios de nombres de `User.php:18-19`):

```php
    /** @use HasFactory<AplicacionFactory> */
    use HasFactory;

    use LogsActivity;

    public const HUELLA_BLOQUEADA = 'La huella del certificado no se cambia desde el panel cuando la aplicación ya tiene versiones publicadas. Si cambió el certificado de firma, la rotación la hace quien administra el servidor con el comando catalogo:rotar-huella.';

    public const PAQUETE_BLOQUEADO = 'El paquete de una aplicación no se cambia después de crearla.';

    /** Solo la pone `rotarHuellaPorConsola()`. No es un atributo: no llega por asignación masiva ni por Livewire. */
    private bool $rotacionAutorizada = false;

    protected static function booted(): void
    {
        // En el modelo y no en la policy: el Gate::before de Shield salta toda
        // policy para super_admin, y esto cubre cualquier vía que guarde el modelo.
        static::updating(function (Aplicacion $aplicacion): void {
            if ($aplicacion->isDirty('paquete')) {
                throw ValidationException::withMessages(['paquete' => self::PAQUETE_BLOQUEADO]);
            }

            if ($aplicacion->isDirty('huella_certificado') && ! $aplicacion->rotacionAutorizada && $aplicacion->tieneVersiones()) {
                throw ValidationException::withMessages(['huella_certificado' => self::HUELLA_BLOQUEADA]);
            }
        });
    }

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->useLogName('catalogo')
            ->logOnly(['paquete', 'nombre', 'huella_certificado', 'version_minima'])
            ->logOnlyDirty()
            ->dontLogEmptyChanges();
    }

    public function tieneVersiones(): bool
    {
        return $this->versiones()->exists();
    }

    /** Rotación del certificado de firma. La única puerta es `catalogo:rotar-huella`. */
    public function rotarHuellaPorConsola(string $huella): void
    {
        $this->rotacionAutorizada = true;

        try {
            $this->forceFill(['huella_certificado' => $huella])->save();
        } finally {
            $this->rotacionAutorizada = false;
        }
    }
```

`app/Filament/Resources/AplicacionResource.php`, en el campo de `:53-61`: agregar `->disabled(...)` y cambiar el `helperText` fijo por uno según el estado (un campo deshabilitado no se deshidrata, igual que `paquete` en `:50`):

```php
                ->disabled(fn (?Aplicacion $record): bool => $record?->tieneVersiones() ?? false)
                ->helperText(fn (?Aplicacion $record): string => ($record?->tieneVersiones() ?? false)
                    ? 'Bloqueada: esta aplicación ya tiene versiones publicadas. Si cambió el certificado de firma, la rotación se hace por consola (manual, 1.2).'
                    : 'La que imprime «apksigner verify --print-certs» del APK de release. Es pública.')
```

Verificación:

```bash
bash "$S/verificar.sh" huella-y-cuatro-ojos 1 --rojo 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/HuellaInmutableTest.php'
bash "$S/verificar.sh" huella-y-cuatro-ojos 1 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/HuellaInmutableTest.php tests/Feature/Catalogo/PanelDeVersionesTest.php'
```

Commit: `fix(catalogo): huella y paquete inmutables desde el panel y bitácora de aplicaciones`

## Tarea 2

**Comando `catalogo:rotar-huella`: la única puerta para cambiar la huella de una aplicación con versiones.**

Archivos: `tests/Feature/Catalogo/RotarHuellaTest.php` (nuevo), `app/Console/Commands/RotarHuellaDelCatalogo.php` (nuevo).

Decisiones:
- Confirmación escribiendo el paquete (no un «sí»): en modo no interactivo `ask()` devuelve `null`, no coincide y no se cambia nada; no hay `--force`.
- `--motivo` obligatorio: en consola no hay cuenta autenticada, así que el porqué y quién lo autorizó tienen que quedar escritos. Solo nombre y cargo de quien autoriza, sin otros datos personales (Ley 21.719).
- Quedan dos registros: el `updated` automático de la tarea 1 (antes y después) y uno explícito con el motivo.
- No toca las versiones ya publicadas ni las promueve.

Test primero (`tests/Feature/Catalogo/RotarHuellaTest.php`):

```php
<?php

declare(strict_types=1);

use App\Console\Commands\RotarHuellaDelCatalogo;
use App\Enums\Canal;
use App\Models\Aplicacion;
use App\Models\User;
use App\Models\VersionDeAplicacion;
use App\Services\Catalogo\ApkRechazado;
use App\Services\Catalogo\PublicadorDeVersiones;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

const MOTIVO_DE_ROTACION = 'Cambio de certificado autorizado por la Dirección de Seguridad Pública';

beforeEach(function () {
    Storage::fake('almacen');

    $this->huellaA = trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-a.txt')));
    $this->huellaB = trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-b.txt')));
    $this->aplicacion = Aplicacion::factory()->create(['huella_certificado' => $this->huellaA]);
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10100]);
});

function copiaDeApkParaRotar(string $nombre): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'apk');
    copy(base_path("tests/Fixtures/apk/{$nombre}"), $ruta);

    return $ruta;
}

it('rota la huella con confirmación explícita y queda en activity_log', function () {
    $this->artisan('catalogo:rotar-huella', [
        'paquete' => $this->aplicacion->paquete,
        'huella' => strtoupper(implode(':', str_split($this->huellaB, 2))),
        '--motivo' => MOTIVO_DE_ROTACION,
    ])
        ->expectsQuestion(RotarHuellaDelCatalogo::CONFIRMACION, $this->aplicacion->paquete)
        ->assertSuccessful();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaB);

    $registro = Activity::query()
        ->where('log_name', 'catalogo')
        ->where('description', 'huella del certificado rotada por consola')
        ->sole();

    expect($registro->subject_id)->toEqual($this->aplicacion->id)
        ->and($registro->causer_id)->toBeNull()
        ->and($registro->getProperty('antes'))->toBe($this->huellaA)
        ->and($registro->getProperty('despues'))->toBe($this->huellaB)
        ->and($registro->getProperty('motivo'))->toBe(MOTIVO_DE_ROTACION);

    $automatico = Activity::query()
        ->where('log_name', 'catalogo')
        ->where('subject_id', $this->aplicacion->id)
        ->where('event', 'updated')
        ->sole();

    expect($automatico->attribute_changes['old']['huella_certificado'] ?? null)->toBe($this->huellaA);
});

it('después de rotar, el catálogo acepta el APK del certificado nuevo y rechaza el del anterior', function () {
    $servicio = app(PublicadorDeVersiones::class);
    $publicador = User::factory()->create();

    expect(fn () => $servicio->publicar($this->aplicacion, copiaDeApkParaRotar('terreno-otra-clave.apk'), $publicador))
        ->toThrow(ApkRechazado::class, 'otra clave');

    $this->artisan('catalogo:rotar-huella', [
        'paquete' => $this->aplicacion->paquete, 'huella' => $this->huellaB, '--motivo' => MOTIVO_DE_ROTACION,
    ])
        ->expectsQuestion(RotarHuellaDelCatalogo::CONFIRMACION, $this->aplicacion->paquete)
        ->assertSuccessful();

    $version = $servicio->publicar($this->aplicacion->refresh(), copiaDeApkParaRotar('terreno-otra-clave.apk'), $publicador);

    expect($version->canal)->toBe(Canal::Piloto)->and($version->version_code)->toBe(10103);
    expect(fn () => $servicio->publicar($this->aplicacion, copiaDeApkParaRotar('terreno-10101.apk'), $publicador))
        ->toThrow(ApkRechazado::class);
});

it('no cambia nada si la confirmación no coincide', function () {
    $this->artisan('catalogo:rotar-huella', [
        'paquete' => $this->aplicacion->paquete, 'huella' => $this->huellaB, '--motivo' => MOTIVO_DE_ROTACION,
    ])
        ->expectsQuestion(RotarHuellaDelCatalogo::CONFIRMACION, 'si')
        ->expectsOutputToContain('no se cambió nada')
        ->assertFailed();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaA)
        ->and(Activity::query()->where('description', 'huella del certificado rotada por consola')->count())->toBe(0);
});

it('no cambia nada sin terminal interactiva', function () {
    $this->artisan('catalogo:rotar-huella', [
        'paquete' => $this->aplicacion->paquete, 'huella' => $this->huellaB,
        '--motivo' => MOTIVO_DE_ROTACION, '--no-interaction' => true,
    ])->assertFailed();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaA);
});

it('rechaza sin preguntar', function (array $argumentos, string $aviso) {
    // Los juegos de datos se arman antes de que exista la aplicación de Laravel:
    // no pueden leer archivos con base_path(). «la-actual» se resuelve acá.
    if (($argumentos['huella'] ?? null) === 'la-actual') {
        $argumentos['huella'] = $this->huellaA;
    }

    $this->artisan('catalogo:rotar-huella', $argumentos + [
        'paquete' => $this->aplicacion->paquete,
        'huella' => $this->huellaB,
        '--motivo' => MOTIVO_DE_ROTACION,
    ])
        ->expectsOutputToContain($aviso)
        ->assertFailed();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaA);
})->with([
    'sin motivo' => [['--motivo' => ' '], 'Falta --motivo'],
    'paquete que no existe' => [['paquete' => 'cl.graneros.no.existe'], 'No hay ninguna aplicación'],
    'huella mal escrita' => [['huella' => 'no-es-una-huella'], '64 caracteres hexadecimales'],
    'la misma huella' => [['huella' => 'la-actual'], 'ya es la de esta aplicación'],
]);
```

Implementación (`app/Console/Commands/RotarHuellaDelCatalogo.php`, con las anotaciones `@var` de `FeatureCommand.php:38-49` para PHPStan):

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Filament\Resources\AplicacionResource;
use App\Models\Aplicacion;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;

/**
 * Rota la huella del certificado de firma de una aplicación del catálogo.
 *
 *   php artisan catalogo:rotar-huella cl.graneros.seguridad.terreno <huella nueva> --motivo="…"
 *
 * Es la ÚNICA forma de cambiar la huella de una aplicación que ya tiene
 * versiones: el panel no puede (ver Aplicacion::booted()). Va por consola a
 * propósito: quien solo tiene una sesión del panel, por más rol que tenga, no
 * puede cambiar con qué clave se aceptan los APK. Queda en la bitácora.
 */
class RotarHuellaDelCatalogo extends Command
{
    public const CONFIRMACION = 'Para confirmar, escribe el paquete de la aplicación';

    protected $signature = 'catalogo:rotar-huella
        {paquete : El paquete de la aplicación, por ejemplo cl.graneros.seguridad.terreno}
        {huella : La huella SHA-256 del certificado NUEVO (64 hexadecimales, con o sin dos puntos)}
        {--motivo= : Por qué se rota y quién lo autorizó. Obligatorio: queda en la bitácora}';

    protected $description = 'Rota la huella del certificado de firma de una aplicación del catálogo, con confirmación y registro.';

    public function handle(): int
    {
        /** @var array<array-key, mixed>|string|float|int|bool|null $paquete */
        $paquete = $this->argument('paquete');
        /** @var array<array-key, mixed>|string|float|int|bool|null $huella */
        $huella = $this->argument('huella');
        /** @var array<array-key, mixed>|string|float|int|bool|null $motivo */
        $motivo = $this->option('motivo');

        if (! is_string($paquete) || ! is_string($huella)) {
            $this->error('Uso: catalogo:rotar-huella <paquete> <huella> --motivo="…".');

            return self::FAILURE;
        }

        $motivo = is_string($motivo) ? trim($motivo) : '';

        if ($motivo === '') {
            $this->error('Falta --motivo: por qué se rota la huella y quién lo autorizó.');

            return self::FAILURE;
        }

        $aplicacion = Aplicacion::query()->where('paquete', $paquete)->first();

        if ($aplicacion === null) {
            $this->error("No hay ninguna aplicación con el paquete «{$paquete}».");

            return self::FAILURE;
        }

        $nueva = AplicacionResource::normalizarHuella($huella);

        if (preg_match('/^[0-9a-f]{64}$/', $nueva) !== 1) {
            $this->error('La huella son 64 caracteres hexadecimales (se aceptan con dos puntos).');

            return self::FAILURE;
        }

        $anterior = $aplicacion->huella_certificado;

        if (hash_equals($anterior, $nueva)) {
            $this->error('Esa huella ya es la de esta aplicación: no hay nada que rotar.');

            return self::FAILURE;
        }

        $this->warn("Vas a cambiar con qué certificado se aceptan los APK de «{$aplicacion->nombre}» ({$aplicacion->paquete}).");
        $this->line("  Huella actual: {$anterior}");
        $this->line("  Huella nueva:  {$nueva}");
        $this->line('  Versiones ya publicadas: '.$aplicacion->versiones()->count().' (no se tocan).');
        $this->line('  Los teléfonos que ya tienen la app solo aceptan una actualización firmada con otro certificado si');
        $this->line('  el APK trae la prueba de rotación de firma de Android; si no, hay que desinstalar y volver a instalar.');

        if ($this->ask(self::CONFIRMACION) !== $aplicacion->paquete) {
            $this->error('La confirmación no coincide: no se cambió nada.');

            return self::FAILURE;
        }

        DB::transaction(function () use ($aplicacion, $anterior, $nueva, $motivo): void {
            $aplicacion->rotarHuellaPorConsola($nueva);

            activity('catalogo')
                ->performedOn($aplicacion)
                ->withProperties(['antes' => $anterior, 'despues' => $nueva, 'motivo' => $motivo])
                ->log('huella del certificado rotada por consola');
        });

        $this->info("Huella rotada. Desde ahora «{$aplicacion->paquete}» solo acepta APK firmados con el certificado nuevo.");

        return self::SUCCESS;
    }
}
```

Verificación:

```bash
bash "$S/verificar.sh" huella-y-cuatro-ojos 2 --rojo 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/RotarHuellaTest.php'
bash "$S/verificar.sh" huella-y-cuatro-ojos 2 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/RotarHuellaTest.php tests/Feature/Catalogo/HuellaInmutableTest.php'
```

Commit: `feat(catalogo): rotación de la huella de firma solo por consola, confirmada y registrada`

## Tarea 3

**`users.creada_por` y cuatro ojos por origen de cuenta; el ataque completo como test de punta a punta.**

Archivos: `tests/Feature/Catalogo/CuatroOjosReforzadoTest.php` (nuevo), `tests/Feature/Catalogo/AtaqueDeUnaSolaSesionTest.php` (nuevo), `database/migrations/2026_11_17_120000_agregar_creada_por_a_users.php` (nuevo), `docs/migraciones/2026-11-17-agregar-creada-por-a-users.sql.txt` (nuevo), `app/Models/User.php`, `app/Services/Catalogo/PublicadorDeVersiones.php`, `tests/Feature/EsquemaDiagramaTest.php`.

La regla (con el interruptor `catalogo-cuatro-ojos` encendido, quien promueve tiene que cumplir las tres):
1. No es quien subió la versión (ya existía; mismo mensaje).
2. Su cuenta ya existía cuando se subió la versión (`users.created_at` no posterior a `versiones_de_aplicacion.created_at`; dato que ya se guarda).
3. Su cuenta y la de quien subió no comparten origen. El «linaje» de una cuenta es ella misma más la cadena de quienes la crearon (`creada_por`); si los dos linajes se tocan, se rechaza. Una sola comparación cubre: cuenta creada por quien subió, cadena con cuenta intermedia (A crea B, B crea C), el caso inverso (quien promueve creó a quien subió) y dos cuentas creadas por la misma persona.

Por qué una columna y no la bitácora: ver diagnóstico (poda a 365 días y comando que la vacía). Por qué sin llave foránea: con `nullOnDelete` bastaría borrar la cuenta intermedia para cortar la cadena, y con `restrict` no se podría dar de baja a nadie que haya creado cuentas. Al borrar una cuenta, sus creadas pasan a colgar de quien la creó a ella (evento `deleted`, que solo corre si el borrado ocurrió).

Con solo tres administradores: las cuentas que existen al migrar quedan con `creada_por = NULL` y cada una es su propio origen, así que las tres siguen pudiendo subir y promover entre sí. Las cuentas que se creen desde el panel heredan el origen de quien las creó: solo hacen cuatro ojos con cuentas de otro origen. No se rellena `creada_por` desde `activity_log`: si una de las tres creó a las otras dos, el relleno las dejaría sin poder promoverse. La salida de emergencia sigue siendo la que ya existe y es solo de consola: `php artisan feature catalogo-cuatro-ojos apagada`.

Test primero, `tests/Feature/Catalogo/CuatroOjosReforzadoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\Canal;
use App\Models\Aplicacion;
use App\Models\User;
use App\Services\Catalogo\ApkRechazado;
use App\Services\Catalogo\PublicadorDeVersiones;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\ValidationException;
use Laravel\Pennant\Feature;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    // Reloj detenido: «antes» y «después» de la subida los decide cada prueba.
    $this->freezeTime();
    Storage::fake('almacen');

    $this->aplicacion = Aplicacion::factory()->create([
        'huella_certificado' => trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-a.txt'))),
    ]);
    // Cuentas que ya existían, creadas sin sesión (consola): cada una es su propio origen.
    $this->hugo = User::factory()->create();
    $this->diego = User::factory()->create();
    $this->marta = User::factory()->create();
    $this->servicio = app(PublicadorDeVersiones::class);
});

function subirParaCuatroOjos(User $por, string $apk = 'terreno-10100.apk'): App\Models\VersionDeAplicacion
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'apk');
    copy(base_path("tests/Fixtures/apk/{$apk}"), $ruta);

    return app(PublicadorDeVersiones::class)->publicar(Aplicacion::query()->sole(), $ruta, $por);
}

it('una cuenta guarda quién la creó; por consola queda sin origen', function () {
    expect($this->hugo->fresh()?->creada_por)->toBeNull();

    $this->actingAs($this->hugo);
    $nueva = User::factory()->create();

    expect($nueva->fresh()?->creada_por)->toBe($this->hugo->id);
});

it('quién creó la cuenta no se elige ni se cambia', function () {
    $this->actingAs($this->hugo);
    $nueva = User::factory()->create(['creada_por' => $this->diego->id]);

    expect($nueva->fresh()?->creada_por)->toBe($this->hugo->id, 'se pudo declarar otro creador al dar de alta');

    expect(fn () => $nueva->forceFill(['creada_por' => null])->save())
        ->toThrow(ValidationException::class, 'no se modifica');
    expect($nueva->fresh()?->creada_por)->toBe($this->hugo->id);
});

it('dos personas que ya existían: una sube y la otra promueve', function () {
    $version = subirParaCuatroOjos($this->hugo);

    $this->servicio->promover($version, $this->diego);

    expect($version->refresh()->canal)->toBe(Canal::Estable)
        ->and($version->promovida_por)->toBe($this->diego->id);
});

it('quien subió sigue sin poder promover', function () {
    $version = subirParaCuatroOjos($this->hugo);

    expect(fn () => $this->servicio->promover($version, $this->hugo))
        ->toThrow(ApkRechazado::class, 'otra persona');
});

it('una cuenta creada por quien subió no promueve, aunque exista desde antes de la subida', function () {
    $this->actingAs($this->hugo);
    $titere = User::factory()->create();
    $version = subirParaCuatroOjos($this->hugo);

    expect(fn () => $this->servicio->promover($version, $titere))
        ->toThrow(ApkRechazado::class, 'mismo origen');
    expect($version->refresh()->canal)->toBe(Canal::Piloto);
});

it('una cuenta creada después de la subida no promueve, la haya creado quien la haya creado', function () {
    $version = subirParaCuatroOjos($this->hugo);
    $this->travel(1)->hours();

    $deConsola = User::factory()->create();
    $this->actingAs($this->marta);
    $deOtraPersona = User::factory()->create();

    expect(fn () => $this->servicio->promover($version, $deConsola))
        ->toThrow(ApkRechazado::class, 'se creó después');
    expect(fn () => $this->servicio->promover($version, $deOtraPersona))
        ->toThrow(ApkRechazado::class, 'se creó después');
    expect($version->refresh()->canal)->toBe(Canal::Piloto);
});

it('la cadena con una cuenta intermedia tampoco sirve', function () {
    $this->actingAs($this->hugo);
    $intermedia = User::factory()->create();
    $this->actingAs($intermedia);
    $final = User::factory()->create();
    $version = subirParaCuatroOjos($this->hugo);

    expect(fn () => $this->servicio->promover($version, $final))
        ->toThrow(ApkRechazado::class, 'mismo origen');
});

it('borrar la cuenta intermedia no corta la cadena', function () {
    $this->actingAs($this->hugo);
    $intermedia = User::factory()->create();
    $this->actingAs($intermedia);
    $final = User::factory()->create();
    $this->actingAs($this->hugo);

    $intermedia->delete();
    $version = subirParaCuatroOjos($this->hugo);

    expect($final->fresh()?->creada_por)->toBe($this->hugo->id);
    expect(fn () => $this->servicio->promover($version, $final))
        ->toThrow(ApkRechazado::class, 'mismo origen');
});

it('tampoco al revés: quien promueve creó la cuenta que subió', function () {
    $this->actingAs($this->diego);
    $subidora = User::factory()->create();
    $version = subirParaCuatroOjos($subidora);

    expect(fn () => $this->servicio->promover($version, $this->diego))
        ->toThrow(ApkRechazado::class, 'mismo origen');
});

it('dos cuentas creadas por la misma persona no hacen cuatro ojos entre sí', function () {
    $this->actingAs($this->marta);
    $una = User::factory()->create();
    $otra = User::factory()->create();
    $version = subirParaCuatroOjos($una);

    expect(fn () => $this->servicio->promover($version, $otra))
        ->toThrow(ApkRechazado::class, 'mismo origen');

    // Sí la promueve alguien de otro origen: el sistema no se queda sin promotor.
    $this->servicio->promover($version, $this->diego);
    expect($version->refresh()->canal)->toBe(Canal::Estable);
});

it('con tres administradores que ya existían, cualquiera promueve lo que subió otro', function () {
    $primera = subirParaCuatroOjos($this->hugo, 'terreno-10100.apk');
    $this->servicio->promover($primera, $this->marta);

    $segunda = subirParaCuatroOjos($this->diego, 'terreno-10101.apk');
    $this->servicio->promover($segunda, $this->hugo);

    expect($primera->refresh()->canal)->toBe(Canal::Estable)
        ->and($segunda->refresh()->canal)->toBe(Canal::Estable);
});

it('un rechazo no deja la promoción en la bitácora', function () {
    $this->actingAs($this->hugo);
    $titere = User::factory()->create();
    $version = subirParaCuatroOjos($this->hugo);

    try {
        $this->servicio->promover($version, $titere);
    } catch (ApkRechazado) {
        // Es lo esperado.
    }

    expect(Activity::query()->where('description', 'versión promovida a estable')->count())->toBe(0);
});

it('con el interruptor apagado por consola, las reglas nuevas tampoco aplican', function () {
    $this->actingAs($this->hugo);
    $titere = User::factory()->create();
    $version = subirParaCuatroOjos($this->hugo);
    Feature::deactivate('catalogo-cuatro-ojos');

    $this->servicio->promover($version, $titere);

    expect($version->refresh()->canal)->toBe(Canal::Estable);
});
```

Test primero, `tests/Feature/Catalogo/AtaqueDeUnaSolaSesionTest.php` (el ataque del hallazgo, de punta a punta por el panel, y los caminos legítimos):

```php
<?php

declare(strict_types=1);

use App\Console\Commands\RotarHuellaDelCatalogo;
use App\Enums\Canal;
use App\Filament\Resources\AplicacionResource\Pages\EditAplicacion;
use App\Filament\Resources\UserResource\Pages\CreateUser;
use App\Filament\Resources\VersionDeAplicacionResource\Pages\ListVersionesDeAplicacion;
use App\Models\Aplicacion;
use App\Models\User;
use App\Models\VersionDeAplicacion;
use App\Services\Catalogo\ApkRechazado;
use App\Services\Catalogo\PublicadorDeVersiones;
use Database\Seeders\CatalogoSeeder;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\ValidationException;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->freezeTime();
    $this->seed(RolesSeeder::class);
    $this->seed(CatalogoSeeder::class);
    Storage::fake('local');
    Storage::fake('almacen');
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    $this->huellaA = trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-a.txt')));
    $this->huellaB = trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-b.txt')));
    $this->aplicacion = Aplicacion::factory()->create(['huella_certificado' => $this->huellaA]);

    // Las cuentas reales de hoy: nacieron por consola, cada una con su origen.
    $this->hugo = User::factory()->create();
    $this->hugo->assignRole('publicador');
    $this->diego = User::factory()->create();
    $this->diego->assignRole('promotor');
    $this->atacante = User::factory()->create();
    $this->atacante->assignRole('super_admin');
});

function apkDelAtaque(string $nombre): UploadedFile
{
    return UploadedFile::fake()->createWithContent('terreno.apk', (string) file_get_contents(base_path("tests/Fixtures/apk/{$nombre}")));
}

it('una sola sesión super_admin ya no publica un APK propio', function () {
    // La app real ya tiene una versión oficial en estable.
    Livewire::actingAs($this->hugo)
        ->test(ListVersionesDeAplicacion::class)
        ->callAction('subir', ['aplicacion_id' => $this->aplicacion->id, 'apk' => apkDelAtaque('terreno-10100.apk')])
        ->assertNotified('Versión 1.1.0 publicada en piloto');
    $oficial = VersionDeAplicacion::query()->sole();
    Livewire::actingAs($this->diego)
        ->test(ListVersionesDeAplicacion::class)
        ->callTableAction('promover', $oficial);
    expect($oficial->refresh()->canal)->toBe(Canal::Estable);

    // Paso 1: cambiar la huella por la de su propio certificado → rechazado.
    Livewire::actingAs($this->atacante)
        ->test(EditAplicacion::class, ['record' => $this->aplicacion->getKey()])
        ->set('data.huella_certificado', $this->huellaB)
        ->call('save');
    expect(fn () => $this->aplicacion->fresh()?->update(['huella_certificado' => $this->huellaB]))
        ->toThrow(ValidationException::class, 'no se cambia desde el panel');
    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaA);

    // Paso 2: subir el APK firmado con su certificado → rechazado por la huella.
    Livewire::actingAs($this->atacante)
        ->test(ListVersionesDeAplicacion::class)
        ->callAction('subir', ['aplicacion_id' => $this->aplicacion->id, 'apk' => apkDelAtaque('terreno-otra-clave.apk')])
        ->assertNotified('El APK no se publicó');
    expect(VersionDeAplicacion::query()->count())->toBe(1);

    // Paso 3: con lo único que sí puede subir (una versión en piloto), crear una
    // segunda cuenta y promover con ella → rechazado.
    Livewire::actingAs($this->atacante)
        ->test(ListVersionesDeAplicacion::class)
        ->callAction('subir', ['aplicacion_id' => $this->aplicacion->id, 'apk' => apkDelAtaque('terreno-10101.apk')])
        ->assertNotified('Versión 1.1.1 publicada en piloto');
    $suya = VersionDeAplicacion::query()->where('version_code', 10101)->sole();

    Livewire::actingAs($this->atacante)
        ->test(CreateUser::class)
        ->fillForm([
            'name' => 'Segunda Cuenta',
            'email' => 'segunda.cuenta@ejemplo.test',
            'password' => 'ClaveSegura2026xyz',
            'roles' => [Role::findByName('super_admin', 'web')->getKey()],
        ])
        ->call('create')
        ->assertHasNoFormErrors();
    $segunda = User::query()->where('email', 'segunda.cuenta@ejemplo.test')->sole();
    expect($segunda->creada_por)->toBe($this->atacante->id);

    Livewire::actingAs($segunda)
        ->test(ListVersionesDeAplicacion::class)
        ->callTableAction('promover', $suya)
        ->assertNotified('No se promovió');
    expect(fn () => app(PublicadorDeVersiones::class)->promover($suya, $segunda))
        ->toThrow(ApkRechazado::class, 'mismo origen');
    expect(fn () => app(PublicadorDeVersiones::class)->promover($suya, $this->atacante))
        ->toThrow(ApkRechazado::class, 'otra persona');

    expect($suya->refresh()->canal)->toBe(Canal::Piloto)
        ->and($suya->promovida_por)->toBeNull()
        // Lo que ofrece /instalar a un teléfono del canal estable sigue siendo la versión oficial.
        ->and($this->aplicacion->versionVigentePara(Canal::Estable)?->is($oficial))->toBeTrue();
});

it('el camino legítimo sigue igual: una persona sube, otra que ya existía promueve', function () {
    Livewire::actingAs($this->hugo)
        ->test(ListVersionesDeAplicacion::class)
        ->callAction('subir', ['aplicacion_id' => $this->aplicacion->id, 'apk' => apkDelAtaque('terreno-10100.apk')])
        ->assertNotified('Versión 1.1.0 publicada en piloto');
    $version = VersionDeAplicacion::query()->sole();

    Livewire::actingAs($this->diego)
        ->test(ListVersionesDeAplicacion::class)
        ->callTableAction('promover', $version)
        ->assertNotified('Versión 1.1.0 promovida a estable');

    expect($version->refresh()->canal)->toBe(Canal::Estable)
        ->and($version->promovida_por)->toBe($this->diego->id);
});

it('la rotación legítima va por consola, funciona y queda en activity_log', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10100]);

    $this->artisan('catalogo:rotar-huella', [
        'paquete' => $this->aplicacion->paquete,
        'huella' => $this->huellaB,
        '--motivo' => 'Cambio de certificado autorizado por la Dirección',
    ])
        ->expectsQuestion(RotarHuellaDelCatalogo::CONFIRMACION, $this->aplicacion->paquete)
        ->assertSuccessful();

    expect($this->aplicacion->refresh()->huella_certificado)->toBe($this->huellaB)
        ->and(Activity::query()->where('description', 'huella del certificado rotada por consola')->sole()->getProperty('despues'))
        ->toBe($this->huellaB);

    Livewire::actingAs($this->hugo)
        ->test(ListVersionesDeAplicacion::class)
        ->callAction('subir', ['aplicacion_id' => $this->aplicacion->id, 'apk' => apkDelAtaque('terreno-otra-clave.apk')])
        ->assertHasNoActionErrors();

    expect(VersionDeAplicacion::query()->where('version_code', 10103)->sole()->canal)->toBe(Canal::Piloto);
});
```

Migración (`database/migrations/2026_11_17_120000_agregar_creada_por_a_users.php`, con las guardas de `2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php`):

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Quién creó cada cuenta (cuatro ojos del catálogo, 2026-11-17).
 *
 * Nulo = la cuenta nació sin sesión (consola, seeder) o existía antes de esta
 * migración: es su propio origen. Sin relleno a propósito.
 *
 * Sin llave foránea a propósito: con nullOnDelete, borrar la cuenta intermedia
 * cortaría la cadena de origen; con restrict no se podría dar de baja a quien
 * haya creado cuentas. User::booted() mantiene la cadena al borrar.
 */
return new class extends Migration
{
    public function up(): void
    {
        if (Schema::hasColumn('users', 'creada_por')) {
            return;
        }

        Schema::table('users', function (Blueprint $tabla): void {
            $tabla->unsignedBigInteger('creada_por')->nullable()->index();
        });
    }

    public function down(): void
    {
        if (! Schema::hasColumn('users', 'creada_por')) {
            return;
        }

        Schema::table('users', function (Blueprint $tabla): void {
            $tabla->dropIndex(['creada_por']);
            $tabla->dropColumn('creada_por');
        });
    }
};
```

SQL de texto (`docs/migraciones/2026-11-17-agregar-creada-por-a-users.sql.txt`, con el formato de `docs/migraciones/2026-10-08-agregar-sesiones-validas-desde-a-users.sql.txt`). Las dos sentencias de abajo son las esperadas; el constructor las reemplaza por la salida real de `php artisan migrate --pretend` si difieren:

```sql
-- Migración: 2026_11_17_120000_agregar_creada_por_a_users
-- Propósito: columna `users.creada_por`, quién creó cada cuenta. La usa el cuatro ojos del
-- catálogo: quien promueve una versión no puede compartir origen con quien la subió.
-- null = cuenta nacida por consola o anterior a esta migración (es su propio origen).
--
-- NO ES IDEMPOTENTE: el ALTER falla con «Duplicate column name» si la columna ya existe. Antes:
--   select count(*) from information_schema.columns
--   where table_schema = database() and table_name = 'users' and column_name = 'creada_por';
-- (debe dar 0).
--
-- RIESGO: bajo. ADD COLUMN nullable al final más un índice sobre una tabla de pocas filas.
-- Orden: ANTES de desplegar el código nuevo (lo escribe al crear cada cuenta y lo lee al promover).
--
-- Rollback (`down()`):
--   alter table `users` drop index `users_creada_por_index`;
--   alter table `users` drop `creada_por`;
--   delete from migrations where migration = '2026_11_17_120000_agregar_creada_por_a_users';

alter table `users` add `creada_por` bigint unsigned null;
alter table `users` add index `users_creada_por_index`(`creada_por`);

-- Registrar la migración SOLO si se aplicó a mano lo de arriba. NO correr si el despliegue
-- migra (APLICAR_MIGRACIONES=true): `migrate` la registra solo y quedaría duplicada.
INSERT INTO migrations (migration, batch) SELECT '2026_11_17_120000_agregar_creada_por_a_users', COALESCE(MAX(batch),0)+1 FROM migrations;
```

`tests/Feature/EsquemaDiagramaTest.php:12`: agregar `'creada_por'` al final de la lista de `users`. `LLAVES_FORANEAS` no cambia (no hay llave).

`app/Models/User.php` (agregar `use Illuminate\Support\Facades\DB;` y `use Illuminate\Validation\ValidationException;`; `creada_por` NO entra en `$fillable`; agregar `'creada_por' => 'integer'` a `casts()`):

```php
    /**
     * Quién creó la cuenta (`creada_por`), para el cuatro ojos del catálogo.
     *
     * Lo decide el sistema con la sesión de quien da de alta, nunca el
     * formulario; no se cambia después; y al borrar una cuenta, las que ella
     * creó pasan a colgar de quien la creó a ella, para que borrar la cuenta
     * intermedia no corte la cadena de origen.
     */
    protected static function booted(): void
    {
        static::creating(function (User $cuenta): void {
            $quien = auth()->user();
            $cuenta->setAttribute('creada_por', $quien instanceof User ? $quien->getKey() : null);
        });

        static::updating(function (User $cuenta): void {
            if ($cuenta->isDirty('creada_por')) {
                throw ValidationException::withMessages(['creada_por' => 'El origen de una cuenta no se modifica.']);
            }
        });

        static::deleted(function (User $cuenta): void {
            DB::table('users')->where('creada_por', $cuenta->getKey())->update(['creada_por' => $cuenta->getAttribute('creada_por')]);
        });
    }
```

`app/Services/Catalogo/PublicadorDeVersiones.php`: reemplazar `:102-104` y agregar las constantes y los dos métodos privados.

```php
    public const CUENTA_POSTERIOR = 'Tu cuenta se creó después de que se subió esta versión: la promueve una persona cuya cuenta ya existía cuando se subió.';

    public const MISMO_ORIGEN = 'Tu cuenta y la de quien subió la versión tienen el mismo origen (una creó a la otra, o a las dos las creó la misma persona): la promueve una persona cuya cuenta venga de otro origen.';
```

```php
        if (Feature::active('catalogo-cuatro-ojos')) {
            $this->exigirCuatroOjos($version, $por);
        }
```

```php
    /**
     * Cuatro ojos de verdad: dos personas, no dos cuentas de la misma mano.
     * Comparar solo los ids se saltaba creando una segunda cuenta.
     */
    private function exigirCuatroOjos(VersionDeAplicacion $version, User $por): void
    {
        if ($version->subida_por === $por->id) {
            throw new ApkRechazado('Quien subió la versión no puede promoverla: la promueve otra persona.');
        }

        $creada = $por->created_at;

        if ($creada === null || $creada->greaterThan($version->created_at)) {
            throw new ApkRechazado(self::CUENTA_POSTERIOR);
        }

        if (array_intersect(self::linaje($por->id), self::linaje($version->subida_por)) !== []) {
            throw new ApkRechazado(self::MISMO_ORIGEN);
        }
    }

    /**
     * La cuenta y la cadena de quienes la crearon. Termina siempre: se corta en
     * la primera cuenta sin creador o ya vista.
     *
     * @return list<int>
     */
    private static function linaje(int $cuenta): array
    {
        $linaje = [];
        $actual = $cuenta;

        while ($actual !== null && ! in_array($actual, $linaje, true)) {
            $linaje[] = $actual;
            $creadora = DB::table('users')->where('id', $actual)->value('creada_por');
            $actual = is_numeric($creadora) ? (int) $creadora : null;
        }

        return $linaje;
    }
```

Verificación:

```bash
bash "$S/verificar.sh" huella-y-cuatro-ojos 3 --rojo 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/CuatroOjosReforzadoTest.php tests/Feature/Catalogo/AtaqueDeUnaSolaSesionTest.php'
bash "$S/verificar.sh" huella-y-cuatro-ojos 3 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo tests/Feature/EsquemaDiagramaTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/CandadoDeRolAdministradorTest.php'
```

Commit: `fix(catalogo): cuatro ojos por origen de cuenta y registro de quién crea cada usuario`

## Tarea 4

**Manual del administrador al día y contrato entre los mensajes del código y el manual.**

Archivos: `tests/Feature/Catalogo/ManualDelCatalogoTest.php` (nuevo), `docs/manual/catalogo/administrador-del-catalogo.md`.

Test primero (el repo ya tiene tests que leen `docs/`: `tests/Feature/PurgaDeCodigosEnClaroTest.php:11`):

```php
<?php

declare(strict_types=1);

use App\Models\Aplicacion;
use App\Services\Catalogo\PublicadorDeVersiones;

/*
 * El manual cita los mensajes de rechazo para que quien los vea sepa qué hacer.
 * Si el código cambia un mensaje y el manual no, el manual manda a buscar un
 * texto que ya no existe.
 */

function manualDelAdministradorEnUnaLinea(): string
{
    $manual = (string) file_get_contents(base_path('docs/manual/catalogo/administrador-del-catalogo.md'));

    return (string) preg_replace('/\s+/', ' ', $manual);
}

it('el manual cita tal cual cada rechazo nuevo', function (string $mensaje) {
    expect(manualDelAdministradorEnUnaLinea())->toContain($mensaje);
})->with([
    'huella bloqueada' => [Aplicacion::HUELLA_BLOQUEADA],
    'paquete bloqueado' => [Aplicacion::PAQUETE_BLOQUEADO],
    'cuenta posterior a la subida' => [PublicadorDeVersiones::CUENTA_POSTERIOR],
    'mismo origen' => [PublicadorDeVersiones::MISMO_ORIGEN],
    'quien subió' => ['Quien subió la versión no puede promoverla: la promueve otra persona.'],
]);

it('el manual explica la rotación por consola y que queda registrada', function () {
    expect(manualDelAdministradorEnUnaLinea())
        ->toContain('catalogo:rotar-huella')
        ->toContain('--motivo')
        ->toContain('feature catalogo-cuatro-ojos apagada');
});
```

Cambios en `docs/manual/catalogo/administrador-del-catalogo.md` (texto literal; respetar el ancho de línea del archivo, el test compara sin saltos):

En 1.2, agregar a «Mensajes de error posibles» (después de `:76-77`):

```markdown
  - «La huella del certificado no se cambia desde el panel cuando la aplicación ya tiene versiones publicadas.
    Si cambió el certificado de firma, la rotación la hace quien administra el servidor con el comando
    catalogo:rotar-huella.» → la huella solo se corrige en el panel **antes** de subir la primera versión.
    Después queda bloqueada para todos los roles, también para quien administra el sistema.
  - «El paquete de una aplicación no se cambia después de crearla.» → si el paquete quedó mal, da de alta la
    aplicación de nuevo con el paquete correcto (solo si todavía no tiene versiones).
```

En 1.2, después del bloque «Cuidado, dos cosas distintas» (`:87-89`), un bloque nuevo:

```markdown
**Si la Municipalidad cambia el certificado de firma (rotación).** Es raro y delicado: desde ese momento el
catálogo deja de aceptar los APK firmados con el certificado anterior. No se hace en el panel. Lo hace quien
administra el servidor, por consola, con una orden escrita de la jefatura:
`php artisan catalogo:rotar-huella <paquete> <huella nueva> --motivo="por qué y quién lo autorizó"`. El comando
muestra la huella actual y la nueva, pide escribir el paquete para confirmar y deja en el registro de auditoría
la huella anterior, la nueva y el motivo. Los teléfonos que ya tienen la app solo aceptan una actualización
firmada con otro certificado si el APK trae la prueba de rotación de firma de Android; si no, hay que
desinstalar la app y volver a instalarla. Coordínalo con quien desarrolla antes de rotar.
```

En 1.7, reemplazar «Qué es» (`:152-153`) por:

```markdown
- **Qué es:** dejar que una versión llegue a **todos** los teléfonos. Se llama «cuatro ojos» porque **la
  promueve otra persona distinta de la que la subió**: dos personas miran antes de que llegue a toda la flota.
  Para que sean de verdad dos personas y no dos cuentas de la misma mano, el sistema exige tres cosas a quien
  promueve: (1) no es quien subió la versión; (2) su cuenta ya existía cuando se subió; (3) su cuenta y la de
  quien subió no tienen el mismo origen, es decir, ninguna creó a la otra (ni directamente ni a través de otra
  cuenta) y no las creó la misma persona.
```

En 1.7, en «Si algo falla» (después de `:163-164`), agregar:

```markdown
  - «Tu cuenta se creó después de que se subió esta versión: la promueve una persona cuya cuenta ya existía
    cuando se subió.» → pide que la promueva otra persona con rol de Promotor que ya tuviera cuenta ese día.
  - «Tu cuenta y la de quien subió la versión tienen el mismo origen (una creó a la otra, o a las dos las creó
    la misma persona): la promueve una persona cuya cuenta venga de otro origen.» → la promueve alguien cuya
    cuenta no haya sido creada por quien subió ni por la misma persona que creó la tuya.
```

En 1.7, reemplazar la nota final (`:167-169`) por:

```markdown
- **Quién:** Promotor. **Con pocas personas:** conviene que las cuentas de Publicador y de Promotor las cree
  gente distinta; si una sola persona crea todas las cuentas, ninguna de ellas podrá promover lo que suba otra
  de ellas. Las cuentas que ya existían antes de esta regla no tienen esa limitación entre sí. **Nota:** la
  Dirección puede apagar la exigencia de cuatro ojos; no hay botón en el panel, lo hace quien administra el
  servidor con `php artisan feature catalogo-cuatro-ojos apagada`. En ese caso quien subió también puede
  promover. Mientras no se haya decidido otra cosa, está **encendida**.
```

En la Parte 2, reemplazar `:273-274` por:

```markdown
- Cada acción (dar de alta o editar una aplicación, publicar, promover, emitir un código, inscribir un
  teléfono, dar de baja, rotar la huella por consola) **queda registrada** con quién y cuándo; de una
  aplicación queda además qué cambió (paquete, nombre, huella y mínimo). De cada cuenta queda quién la creó.
```

En la Parte 3, reemplazar la nota de `:292-293` por:

```markdown
(«—» = sin acceso con ese rol. Una persona puede tener más de un rol, **salvo** que para cuatro ojos quien sube y
quien promueve deben ser personas distintas, con cuentas de distinto origen: ver 1.7.)
```

El PDF (`docs/manual/catalogo/administrador-del-catalogo.pdf`) no se regenera en esta tarea: ver «Fuera de alcance».

Verificación:

```bash
bash "$S/verificar.sh" huella-y-cuatro-ojos 4 --rojo 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/ManualDelCatalogoTest.php'
bash "$S/verificar.sh" huella-y-cuatro-ojos 4 'tools/dev/test-aislado.sh huella_y_cuatro_ojos tests/Feature/Catalogo/ManualDelCatalogoTest.php'
```

Commit: `docs(catalogo): manual con la huella bloqueada, la rotación por consola y el cuatro ojos por origen`

## Verificación final

```bash
bash "$S/verificar.sh" huella-y-cuatro-ojos final 'tools/dev/test-aislado.sh huella_y_cuatro_ojos'
bash "$S/verificar.sh" huella-y-cuatro-ojos final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" huella-y-cuatro-ojos final './vendor/bin/pint --test'
bash "$S/verificar.sh" huella-y-cuatro-ojos final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" huella-y-cuatro-ojos final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

Además, confirmar que cada test detecta su fallo: revertir a mano el `updating` de `Aplicacion` y el `exigirCuatroOjos` (sin commitear) y ver `AtaqueDeUnaSolaSesionTest` en rojo; restaurar.

## Lo que nunca se afloja

- Con una versión subida, la huella no cambia por ninguna vía web, tampoco para `super_admin`. La única puerta es `catalogo:rotar-huella`, con confirmación escrita y registro. Sin `--force`, sin acción en el panel, sin permiso de Shield que la abra.
- El paquete de una aplicación no cambia después de crearla.
- `PublicadorDeVersiones::publicar()` sigue comparando paquete y huella con `hash_equals` y rechazando APK de depuración y versionCode no creciente (`:37-59`).
- `creada_por` lo fija el sistema con la sesión: nunca entra en `$fillable`, en un formulario ni en un importador, y no se modifica después.
- El cuatro ojos se apaga solo con `php artisan feature catalogo-cuatro-ojos apagada`; ningún interruptor nuevo en el panel, en `.env` ni en un rol.
- Los rechazos lanzan `ApkRechazado` o `ValidationException` con mensaje en español; ninguno se convierte en un `return` silencioso.
- Los tests existentes de `PublicadorDeVersionesTest` y `PanelDeVersionesTest` pasan sin tocarlos. Si alguno falla, se corrige el código, no el test. El único test existente que se edita es `EsquemaDiagramaTest` (una columna).
- El constructor no edita la skill ni los scripts de verificación, no corre composer y no toca `.env`.

## Nota de despliegue

- Hay una migración (`2026_11_17_120000_agregar_creada_por_a_users`). El despliegue se detiene si hay migraciones pendientes y `APLICAR_MIGRACIONES` no está en `true` (`.github/workflows/desplegar.yml:605-657`); la base no se toca y sigue sirviendo la versión anterior. Para este despliegue: poner `APLICAR_MIGRACIONES=true`, desplegar, comprobar la columna y volver a `false`. Alternativa manual: el SQL de `docs/migraciones/2026-11-17-agregar-creada-por-a-users.sql.txt`, antes del código.
- El código nuevo escribe `creada_por` al crear cuentas y la lee al promover: sin la columna, las dos cosas fallan. La columna va antes o en el mismo despliegue; nunca después.
- Es aditiva y nullable: la versión anterior sigue funcionando con la columna puesta.
- Tras desplegar: las cuentas existentes quedan con `creada_por = NULL`. Comprobar con una promoción real entre dos de las tres cuentas actuales.
- No hay nada que rotar ni reiniciar aparte del despliegue normal.

## Criterios de aceptación

1. Con una versión subida, un `super_admin` no cambia la huella desde el panel (campo deshabilitado y valor forzado ignorado) ni por el modelo (`ValidationException` con el mensaje de `Aplicacion::HUELLA_BLOQUEADA`).
2. Sin versiones, la huella se corrige en el panel como hoy; nombre y mínimo se editan siempre.
3. Crear, editar y borrar una aplicación deja un registro `catalogo` en `activity_log` con el autor y los valores anterior y nuevo de paquete, nombre, huella y mínimo.
4. `catalogo:rotar-huella` cambia la huella solo con el paquete escrito como confirmación y con `--motivo`; deja la huella anterior, la nueva y el motivo en `activity_log`; sin terminal interactiva no cambia nada.
5. Promover se rechaza, con su mensaje, cuando quien promueve es quien subió, cuando su cuenta es posterior a la subida y cuando comparte origen con quien subió (directo, en cadena, inverso o misma creadora), también tras borrar la cuenta intermedia.
6. Dos cuentas preexistentes siguen subiendo y promoviendo entre sí; con el interruptor apagado por consola no aplica ninguna regla.
7. `AtaqueDeUnaSolaSesionTest` reproduce el ataque del hallazgo completo y los tres pasos quedan rechazados.
8. El manual cita literalmente cada mensaje nuevo y explica la rotación y el origen de las cuentas.
9. Suite completa, PHPStan nivel 8 y Pint en verde; los dos escáneres sin hallazgo alto.

## Commits

- Uno por tarea, con `git commit --only -- <rutas>`, mensaje en español en formato Conventional Commits (los cuatro de arriba), con el porqué en el cuerpo.
- Sin `Co-Authored-By` ni ninguna atribución a una IA, en commits ni en el PR.
- No correr composer. No hacer push ni PR desde el constructor.

## Fuera de alcance

- Toma de una cuenta preexistente por un `super_admin` (cambiarle la contraseña o el correo desde `UserResource` y entrar como ella). El cuatro ojos por origen no lo cubre; depende del segundo factor de la cuenta tomada. Merece su propio hallazgo y plan.
- Canal piloto: `/instalar` entrega versiones de piloto a quien trae un código de canal piloto (`InstalarController.php:60`, `Canal::visibles()`), sin cuatro ojos. Hoy lo contiene la huella bloqueada; exigir revisión también para piloto es otra decisión.
- Registrar en `activity_log` el uso de `php artisan feature` (hoy no deja rastro).
- Rellenar `creada_por` de las cuentas existentes desde `activity_log`.
- Un mecanismo para «avalar» por consola una cuenta creada desde el panel como origen independiente.
- Regenerar `docs/manual/catalogo/administrador-del-catalogo.pdf` y actualizar el manual del funcionario.
- Borrado de aplicaciones o de versiones desde el panel (no existe y no se agrega).
- Cambios a `LectorDeApk` (por ejemplo, leer la prueba de rotación de firma v3).
- Otros sistemas municipales y el paquete compartido.

PLAN_LISTO
