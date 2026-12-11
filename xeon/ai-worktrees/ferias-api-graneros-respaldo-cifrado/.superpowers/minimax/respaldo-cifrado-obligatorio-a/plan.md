# Plan A: en producción `backup:run` de ferias-api-graneros falla si el respaldo no sale cifrado con AES-256

## Datos de cliente: no

Slug: `respaldo-cifrado-obligatorio-a`. Primera mitad del plan `respaldo-cifrado-obligatorio` (partido en dos tras
tres rondas de crítica). La segunda mitad, `respaldo-cifrado-obligatorio-b` (el workflow de despliegue), **depende
del merge de este plan** y se sella aparte.

Rama `feature/claude-respaldo-cifrado-obligatorio-20261206`, creada desde `graneros/develop` (`0cf0fae`; el remoto
`origin` de este clon apunta por https sin credenciales y no responde, `graneros` es el mismo repo
`Graneros-Municipalidad/ferias-api-graneros` por ssh), en el worktree
`/home/cesar/ai-worktrees/ferias-api-graneros-respaldo-cifrado`. Zona sensible (respaldo de la base con datos
personales): la aprobación del revisor queda provisional hasta `confirmar`.

## Objetivo

spatie/laravel-backup (`backup:run --only-db`) genera zips **EN CLARO** en producción porque ahí
`BACKUP_ARCHIVE_PASSWORD` está vacía (`config/backup.php:187`; `BackupConfig` convierte `''` en `null` y `Zip` no
cifra). Los otros seis sistemas usan la clave de archivo de spatie y salen cifrados. Decisión de César: **cerrado ante
fallos**. En producción (`app()->environment('production')`):

1. si `config('backup.backup.password')` está vacía, o el cifrado efectivo no es AES-256, `backup:run` **falla antes de
   volcar la base** (no se crea ningún `.sql` temporal ni ningún zip) y avisa por la vía normal de spatie
   (`BackupHasFailed` → correo), en el respaldo nocturno de la 01:30, en el del despliegue y desde cualquier otra
   llamada, incluido `--only-files`. Lo hace el listener `ExigirRespaldoCifradoEnProduccion` sobre `DumpingDatabase`
   y `BackupManifestWasCreated`;
2. el cifrado queda fijado a `aes256` (hoy `'default'`, que si la extensión zip no trae AES-256 **no cifra nada aunque
   haya clave**);
3. `.env.example` explica la consecuencia de dejar la clave vacía.

Nada de esto puede romper el build de la imagen (`package:discover` corre sin `.env`, con `APP_ENV` sin definir y
Laravel asumiendo `production`) ni los entornos que no son producción.

## Diagnóstico (archivo:línea)

Líneas sobre `0cf0fae`.

- `composer.lock`: `spatie/laravel-backup` **10.3.3**. Eventos que existen en esa versión
  (`vendor/spatie/laravel-backup/src/Events/`): `BackupHasFailed`, `BackupManifestWasCreated`, `BackupWasSuccessful`,
  `BackupZipWasCreated`, `CleanupHasFailed`, `CleanupWasSuccessful`, `DumpingDatabase`, `HealthyBackupWasFound`,
  `UnhealthyBackupWasFound`. No hay un evento «antes de empezar».
- `vendor/spatie/laravel-backup/src/Tasks/Backup/BackupJob.php:331`: `event(new DumpingDatabase($dbDumper))` se emite
  **antes** de `$dbDumper->dumpToFile()` (`:333`), dentro del `try` de `run()` (`:186-204`): una excepción en un
  listener borra el directorio temporal, se relanza como `BackupFailed` y `BackupCommand::handle()` (`:104-125`) la
  atrapa (`catch (Exception)`), emite `BackupHasFailed` con la excepción original (`getPrevious()`) y devuelve
  `FAILURE` (1). `tries` es 1 (`config/backup.php:208`): no reintenta. Es el punto menos invasivo: no envuelve el
  comando, no toca el arranque y solo corre cuando de verdad se va a volcar una base.
- `BackupJob.php:215-228` (`createBackupManifest`): primero vuelca las bases (`DumpingDatabase`) y después emite
  `BackupManifestWasCreated` (`:225`), en TODO respaldo y antes del zip, dentro del mismo `try`. Un
  `backup:run --only-files` no emite `DumpingDatabase`, y sin clave ese zip saldría en claro (incluye `base_path()`,
  `config/backup.php:28-29`). Por eso el listener escucha los dos eventos (tipo unión en `handle`; el
  auto-descubrimiento usa `Reflector::getParameterClassNames`, `DiscoverEvents.php:93`, que acepta uniones).
- `BackupCommand.php:44-46`: `--disable-notifications` llama a `EventHandler::disable()`, un estático que nadie
  vuelve a encender. Los tests no usan esa bandera: ya simulan los eventos con `Event::fake`.
- `vendor/spatie/laravel-backup/src/Config/BackupConfig.php:47`: `password` `''` → `null`; `Tasks/Backup/Zip.php:25`
  solo cifra si `password !== null`. `src/Enums/Encryption.php`: `Default` y `Aes256` dan `ZipArchive::EM_AES_256`
  **solo si la constante existe**; si no, `null` = sin cifrar.
- `config/backup.php:187` `'password' => env('BACKUP_ARCHIVE_PASSWORD')`; `:197` `'encryption' => 'default'`.
- `routes/console.php:21-23`: `Schedule::command('backup:run', ['--only-db'])->dailyAt('01:30')`; el planificador
  corre en el contenedor `worker` (`docker/supervisord.conf:42-44`, `schedule:work`).
- `tests/Feature/HigieneDeDespliegueTest.php:131-155` (candado de la contraseña de plantilla de respaldos, de
  `Muni\Shared\Seguridad\CredencialesDePlantilla`), `:157-174` (`.env.example` con `BACKUP_ARCHIVE_PASSWORD=` vacía),
  `:176-193` «el candado no tumba el build de la imagen». Este plan **no toca** ese archivo; sigue su estilo en un
  archivo nuevo.
- **Por qué no hay un test de `package:discover` en subproceso** (crítica, ronda 3): en GitHub el job de Pest hace
  `cp .env.example .env` y `php artisan key:generate` (`.github/workflows/ci.yml:148-149`). Un subproceso con
  `APP_ENV=production` leería ese `.env` con `APP_KEY` cargada, `ArranqueDeProduccion::comprobar()` ya no saldría por
  el atajo de «sin clave» (`app/Support/Seguridad/ArranqueDeProduccion.php:106-108`) y lanzaría desde
  `AppServiceProvider.php:192` por el `.env` de desarrollo: fallaría por algo ajeno. Y no probaría el candado:
  `package:discover` no emite eventos de spatie. En su lugar, un test estático fija que ningún proveedor,
  `bootstrap/app.php` ni `routes/console.php` nombra al candado.
- `.env.example:216-218`: el comentario dice «NO aborta si queda vacia» y cita `App\Support\CredencialesDePlantilla`,
  una clase que no existe (la real es `Muni\Shared\Seguridad\CredencialesDePlantilla`, de `laravel-muni-shared`);
  se corrigen las dos cosas (el test `HigieneDeDespliegueTest.php:157` sigue exigiendo la variable vacía).
- `phpunit.xml:38`: `QUEUE_CONNECTION=sync`. Si el listener implementara `ShouldQueue`, en los tests la excepción se
  seguiría propagando y todo quedaría en verde, pero en producción (Redis) el candado correría en otro proceso y el
  zip saldría en claro igual. El test «nunca en cola» lo fija.
- `docker/docker-entrypoint.prod.sh:28-32`: el `.env` se copia **solo al arrancar** el contenedor. El respaldo nocturno
  corre en `worker`, y `up -d` (`desplegar.yml:500`) solo lo recrea si cambia la imagen: un `workflow_dispatch` del
  mismo SHA no lo recrea.
- `app/Listeners/`: los listeners con `handle(<Evento>)` se registran por auto-descubrimiento de Laravel 13
  (`RegistrarFalloDeVoucher` no está en ningún `Event::listen`); los de método con otro nombre van en
  `AppServiceProvider` (`:378-379`). El listener nuevo usa `handle` y **no** se registra a mano (quedaría doble).

- **Otros tests que dependen de lo que se cambia** (crítica -a, objeción 3). Búsqueda del arquitecto en `tests/`:
  `'encryption'`, `NO aborta`, `App\Support\CredencialesDePlantilla`, `backup.backup.encryption|password`,
  `config_path('backup` y `BACKUP_ARCHIVE_PASSWORD` solo aparecen en `HigieneDeDespliegueTest.php` (`:142`, `:150`,
  `:168-172`, `:188`, `:277`); ninguno fija `'default'` ni el comentario viejo. Leen `.env.example`:
  `EnvExampleCompletoTest`, `ConfiguracionPresenteTest`, `ColaConfiguracionTest`, `ProxiesDeConfianzaTest`,
  `CandadoDeCredencialesDePlantillaTest`, `ArranqueDeProduccionTest`, `MfaCodigoEnPantallaTest` y
  `CandadosDelEcosistemaTest`. Línea base local en `0cf0fae` (2026-12-06, `carga-segura`, JUnit): pasan enteros los
  cinco primeros; `ArranqueDeProduccionTest` pasa salvo «en producción, con problemas, comprobar() detiene el
  arranque» (`RuntimeException`, ajeno: no lee `.env.example` ni respaldos); `CandadosDelEcosistemaTest` (38 casos) y
  `MfaCodigoEnPantallaTest` (3) fallan enteros por `no such function: REGEXP_REPLACE` en la migración
  `2026_08_18_120000_create_personas_table.php:58` con el SQLite del host (41 fallos de ese tipo). Los que pasan van
  al verde y a la final; los otros corren en GitHub.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: no se introduce un patrón propio; se usa el Observer que ya trae spatie, y el candado es un suscriptor más de
  `DumpingDatabase` y `BackupManifestWasCreated`, sin heredar ni envolver `BackupCommand` (un comando envoltorio
  duplicaría el registro del comando y se saltaría si alguien llama `backup:run` directo; una validación en un
  ServiceProvider correría en cada arranque, incluido el build). Ningún otro patrón aporta.

## Tarea 1: `backup:run` falla en producción sin clave de archivo o sin AES-256

Archivos que se tocan: `app/Listeners/ExigirRespaldoCifradoEnProduccion.php` (nuevo), `config/backup.php`,
`.env.example`, `tests/Feature/RespaldoCifradoObligatorioTest.php` (nuevo). Nada más.

Preparación: **ya hecha por el arquitecto**. `vendor/` es copia real (no enlace) del de
`/home/cesar/ai-worktrees/shared1273-ferias-api-graneros` (mismo `laravel-muni-shared` v1.27.3; difiere solo en
parches de `filament/*` 5.12.1 frente a 5.12.3 y `league/csv`, ajenos a esto). El host no tiene un PHP 8.5 con las
extensiones de la suite, así que en ESA copia `vendor/composer/platform_check.php` quedó vacío y se corre con el
`php` 8.4 por omisión. `vendor/` está en `.gitignore`. Correr tests de Feature crea `sistema_test` (SQLite) en la
raíz: no se commitea y se borra al final.

AES-256 en el PHP local, comprobado por el arquitecto el 2026-12-06 con el mismo `php` que usa el constructor
(`PHP 8.4.28 (cli) (NTS)`): `php -r 'var_dump(defined("ZipArchive::EM_AES_256"));'` → `bool(true)`. Los dos casos
con `->skip` por AES-256 corren, y el verde con `--fail-on-skipped` no debería saltarlos; si los salta, el `php` del
constructor no es ese: detenerse y reportarlo.

Pint, comprobado por el arquitecto el 2026-12-06: el repo no tiene `pint.json` (preset `laravel` por omisión) y
`./vendor/bin/pint --test --preset=laravel` sobre el test y el listener **tal cual están en este plan** (copiados a un
archivo suelto) da `{"result":"passed"}`, salida 0. Si el `pint --test` final falla en esos archivos, es porque el
constructor no los copió tal cual: detenerse y reportarlo.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/RespaldoCifradoObligatorioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Listeners\ExigirRespaldoCifradoEnProduccion;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Storage;
use Spatie\Backup\Events\BackupHasFailed;
use Spatie\Backup\Events\BackupManifestWasCreated;
use Spatie\Backup\Events\BackupWasSuccessful;
use Spatie\Backup\Events\BackupZipWasCreated;
use Spatie\Backup\Events\DumpingDatabase;
use Spatie\DbDumper\Databases\Sqlite;

/**
 * En producción no sale ningún respaldo en claro.
 *
 * El respaldo es la base completa, con datos personales de quienes se inscriben
 * en las ferias (Ley 21.719), y se descarga desde el panel. spatie/laravel-backup
 * solo cifra el zip si BACKUP_ARCHIVE_PASSWORD trae algo: vacía, el zip sale en
 * claro sin ningún aviso. El candado escucha «DumpingDatabase», que spatie emite
 * justo ANTES de volcar: falla ahí, sin .sql temporal ni zip, y el respaldo
 * termina como cualquier respaldo fallido (código 1 y BackupHasFailed, que
 * avisa por correo).
 */
function respaldoCifradoEnProduccion(?string $clave, string $cifrado = 'aes256'): void
{
    app()->detectEnvironment(fn (): string => 'production');
    config()->set('backup.backup.password', $clave);
    config()->set('backup.backup.encryption', $cifrado);
}

function respaldoCifradoCorrerBackup(): int
{
    Storage::fake('local');
    config()->set('backup.backup.destination.disks', ['local']);

    return Artisan::call('backup:run', ['--only-db' => true]);
}

it('en producción sin clave de archivo, backup:run falla antes de volcar y no deja zip', function (?string $clave) {
    Event::fake([BackupHasFailed::class, BackupZipWasCreated::class, BackupWasSuccessful::class]);
    respaldoCifradoEnProduccion($clave);

    $codigo = respaldoCifradoCorrerBackup();

    expect($codigo)->toBe(1);
    Event::assertDispatched(
        BackupHasFailed::class,
        fn (BackupHasFailed $e): bool => str_contains($e->exception->getMessage(), 'BACKUP_ARCHIVE_PASSWORD'),
    );
    Event::assertNotDispatched(BackupZipWasCreated::class);
    Event::assertNotDispatched(BackupWasSuccessful::class);
    expect(Storage::disk('local')->allFiles())->toBe([]);
})->with([
    'vacía' => [''],
    'nula' => [null],
    'solo espacios' => ['   '],
]);

it('en producción sin clave, un respaldo solo de archivos tampoco sale en claro', function () {
    // --only-files no vuelca ninguna base: DumpingDatabase no se emite. El
    // candado escucha también BackupManifestWasCreated, que spatie emite en
    // todo respaldo antes de armar el zip (BackupJob::createBackupManifest).
    Event::fake([BackupHasFailed::class, BackupZipWasCreated::class, BackupWasSuccessful::class]);
    respaldoCifradoEnProduccion('');
    config()->set('backup.backup.source.files.include', [base_path('composer.json')]);
    Storage::fake('local');
    config()->set('backup.backup.destination.disks', ['local']);

    $codigo = Artisan::call('backup:run', ['--only-files' => true]);

    expect($codigo)->toBe(1);
    Event::assertDispatched(
        BackupHasFailed::class,
        fn (BackupHasFailed $e): bool => str_contains($e->exception->getMessage(), 'BACKUP_ARCHIVE_PASSWORD'),
    );
    Event::assertNotDispatched(BackupZipWasCreated::class);
    expect(Storage::disk('local')->allFiles())->toBe([]);
});

it('en producción con un cifrado que no es AES-256, backup:run falla igual', function (string $cifrado) {
    Event::fake([BackupHasFailed::class, BackupZipWasCreated::class, BackupWasSuccessful::class]);
    respaldoCifradoEnProduccion('una-clave-de-prueba-larga-y-aleatoria', $cifrado);

    $codigo = respaldoCifradoCorrerBackup();

    expect($codigo)->toBe(1);
    Event::assertDispatched(
        BackupHasFailed::class,
        fn (BackupHasFailed $e): bool => str_contains($e->exception->getMessage(), 'AES-256'),
    );
    Event::assertNotDispatched(BackupZipWasCreated::class);
    expect(Storage::disk('local')->allFiles())->toBe([]);
})->with([
    'sin cifrado' => ['none'],
    'AES-128' => ['aes128'],
]);

it('el mensaje del candado nunca lleva la clave', function (string $clave, string $cifrado, string $nombra) {
    respaldoCifradoEnProduccion($clave, $cifrado);

    try {
        (new ExigirRespaldoCifradoEnProduccion)->handle(new DumpingDatabase(Sqlite::create()));
        $mensaje = '';
    } catch (RuntimeException $e) {
        $mensaje = $e->getMessage();
    }

    expect($mensaje)->not->toBe('')
        ->and($mensaje)->not->toContain($clave)
        ->and($mensaje)->toContain($nombra);
})->with([
    'rama AES-256' => ['clave-que-no-debe-salir', 'none', 'AES-256'],
    'rama clave solo espacios' => ['   ', 'aes256', 'BACKUP_ARCHIVE_PASSWORD'],
]);

it('en producción con clave y AES-256 el candado deja pasar', function () {
    respaldoCifradoEnProduccion('una-clave-de-prueba-larga-y-aleatoria', 'aes256');

    (new ExigirRespaldoCifradoEnProduccion)->handle(new DumpingDatabase(Sqlite::create()));

    expect(true)->toBeTrue();
})->skip(fn (): bool => ! defined(ZipArchive::class.'::EM_AES_256'), 'la extensión zip de este PHP no trae AES-256');

it('fuera de producción el candado no molesta', function (string $entorno) {
    app()->detectEnvironment(fn (): string => $entorno);
    config()->set('backup.backup.password', '');
    config()->set('backup.backup.encryption', 'none');

    (new ExigirRespaldoCifradoEnProduccion)->handle(new DumpingDatabase(Sqlite::create()));

    expect(true)->toBeTrue();
})->with(['local', 'testing', 'staging']);

it('el candado está suscrito al volcado y al manifiesto, una sola vez en cada uno', function () {
    foreach ([DumpingDatabase::class, BackupManifestWasCreated::class] as $evento) {
        $suscritos = array_filter(
            Event::getRawListeners()[$evento] ?? [],
            fn ($l): bool => (is_string($l) && str_starts_with($l, ExigirRespaldoCifradoEnProduccion::class))
                || (is_array($l) && ($l[0] ?? null) === ExigirRespaldoCifradoEnProduccion::class),
        );

        expect($suscritos)->toHaveCount(1, "suscripciones a $evento");
    }
});

it('el candado corre en el mismo proceso del respaldo, nunca en cola', function () {
    // En cola, la excepción no llega a BackupJob: en producción (Redis) el zip
    // saldría en claro igual. En los tests la cola es «sync» y no se notaría.
    expect(class_exists(ExigirRespaldoCifradoEnProduccion::class))->toBeTrue()
        ->and(is_subclass_of(ExigirRespaldoCifradoEnProduccion::class, ShouldQueue::class))->toBeFalse();
});

it('ningún arranque registra ni llama al candado: solo lo dispara spatie', function () {
    // El build (package:discover sin .env, Laravel asume production) no puede
    // caer por la clave del respaldo: el candado vive en eventos de spatie, que
    // el arranque nunca emite. Si alguien lo registra a mano o lo llama desde un
    // proveedor, bootstrap/app.php o routes/console.php, correría en cada
    // arranque (y el test «una sola vez» también fallaría si lo duplica).
    $archivos = array_merge(
        array_map(fn ($f): string => $f->getPathname(), File::allFiles(app_path('Providers'))),
        [base_path('bootstrap/app.php'), base_path('routes/console.php')],
    );

    foreach ($archivos as $archivo) {
        // En Pest 4 toContain es variádico: un segundo argumento sería otra
        // aguja, no un mensaje, y not->toContain pasaría siempre.
        expect(str_contains((string) file_get_contents($archivo), 'ExigirRespaldoCifradoEnProduccion'))
            ->toBeFalse("{$archivo} nombra el candado");
    }
});

it('en producción con clave, backup:run deja un zip cifrado con AES-256 en cada entrada', function () {
    // El camino verde de punta a punta: con clave y el cifrado REAL de
    // config/backup.php (no forzado), el candado deja pasar y el zip que queda
    // en el disco tiene cada entrada cifrada con AES-256.
    Event::fake([BackupHasFailed::class, BackupWasSuccessful::class]);
    respaldoCifradoEnProduccion('una-clave-de-prueba-larga-y-aleatoria', (string) config('backup.backup.encryption'));
    config()->set('backup.backup.source.files.include', [base_path('composer.json')]);
    Storage::fake('local');
    config()->set('backup.backup.destination.disks', ['local']);

    $codigo = Artisan::call('backup:run', ['--only-files' => true]);

    expect($codigo)->toBe(0);
    Event::assertNotDispatched(BackupHasFailed::class);
    $archivos = Storage::disk('local')->allFiles();
    expect($archivos)->toHaveCount(1);
    $zip = new ZipArchive;
    expect($zip->open(Storage::disk('local')->path($archivos[0])))->toBeTrue();
    expect($zip->numFiles)->toBeGreaterThan(0);
    for ($i = 0; $i < $zip->numFiles; $i++) {
        expect($zip->statIndex($i)['encryption_method'])->toBe(ZipArchive::EM_AES_256);
    }
    $zip->close();
})->skip(fn (): bool => ! defined(ZipArchive::class.'::EM_AES_256'), 'la extensión zip de este PHP no trae AES-256');

it('el respaldo se cifra con AES-256 explícito, no con el «default» que puede no cifrar', function () {
    $config = (string) file_get_contents(config_path('backup.php'));

    expect(config('backup.backup.encryption'))->toBe('aes256')
        ->and($config)->toContain("'encryption' => 'aes256'")
        ->and($config)->not->toContain("'encryption' => 'default'")
        ->and($config)->toContain("'password' => env('BACKUP_ARCHIVE_PASSWORD')");
});

it('el .env de ejemplo dice que sin la clave el respaldo falla en producción', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toContain('ExigirRespaldoCifradoEnProduccion')
        ->and($ejemplo)->not->toContain('NO aborta si queda vacia');
});
```

Nota sobre «el candado está suscrito…»: `Event::getRawListeners()` devuelve, para listeners auto-descubiertos, la
cadena `'App\Listeners\ExigirRespaldoCifradoEnProduccion@handle'`; el filtro acepta también la forma de arreglo.
Evidencia (crítica -a ronda 3, objeción 5): `Application::configure()` llama `->withEvents()` sin argumentos
(`vendor/laravel/framework/src/Illuminate/Foundation/Application.php:251`), que registra el `EventServiceProvider` con
descubrimiento activo (`Foundation/Configuration/ApplicationBuilder.php:97-112`); `DiscoverEvents.php:87-93` registra
cada `handle*` como `Clase@método`. El arquitecto lo comprobó el 2026-12-06 en este worktree con el listener
auto-descubierto que ya existe: `getRawListeners()[NotificationFailed::class]` →
`['App\\Listeners\\RegistrarFalloDeVoucher@handle']` (y `php artisan event:list --event=NotificationFailed` lo
muestra). Si aun así el constructor encuentra otra forma, **se detiene y lo reporta**; no cambia el test.

Nota sobre «ningún arranque registra…»: en Pest 4 `toContain`/`not->toContain` no aceptan mensaje
(`vendor/pestphp/pest/src/Mixins/Expectation.php:184`, `toContain(mixed ...$needles)`): el segundo argumento es otra
aguja, y `OppositeExpectation::__call` (`src/Expectations/OppositeExpectation.php:770-784`) da por buena la negación en
cuanto falla una. Por eso el test usa `str_contains(...)` + `toBeFalse($mensaje)`; no volver a la forma con
`not->toContain(..., $mensaje)`.

Rojo antes de implementar:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 --rojo './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php'
```

Rojo esperado: **fallan 16 de 18 casos**. Pasan desde antes «ningún arranque registra ni llama al candado» (ningún
archivo nombra todavía al candado) y «en producción con clave, backup:run deja un zip cifrado con AES-256…» (con
`'default'` y una extensión zip con AES-256 ya cifra): son regresiones de lo que ya está bien. Otra cifra: detenerse y
reportarla.

En el rojo, los casos `--only-db` fallan porque spatie intenta el volcado real: `config/backup.php:92-94` toma
`env('DB_CONNECTION', 'mysql')` y `phpunit.xml` no define `DB_CONNECTION`, así que en local el dumper es el de MySQL
y sale un error de `mysqldump` o de conexión en `BackupHasFailed` (no hay candado que corte antes). Es lo esperado: el
test falla porque el mensaje no nombra `BACKUP_ARCHIVE_PASSWORD`/`AES-256` y porque falta la clase. **No tocar
`DB_CONNECTION`, `phpunit.xml` ni la sección `databases` de `config/backup.php` para evitarlo**: en el verde el
candado lanza en `DumpingDatabase`, antes de `dumpToFile` (`BackupJob.php:331-333`), y el dumper nunca corre.

### Implementación exigida

1. `app/Listeners/ExigirRespaldoCifradoEnProduccion.php`, con esta forma:

```php
<?php

declare(strict_types=1);

namespace App\Listeners;

use RuntimeException;
use Spatie\Backup\Enums\Encryption;
use Spatie\Backup\Events\BackupManifestWasCreated;
use Spatie\Backup\Events\DumpingDatabase;
use ZipArchive;

/**
 * En producción, un respaldo sin cifrar no se genera.
 *
 * El respaldo es la base completa con datos personales (Ley 21.719) y se
 * descarga desde el panel. spatie/laravel-backup solo cifra si
 * BACKUP_ARCHIVE_PASSWORD trae algo, y el cifrado «default» no cifra si la
 * extensión zip no trae AES-256. «DumpingDatabase» se emite justo antes de
 * volcar la base: fallar acá no deja ni el .sql temporal ni el zip, y spatie lo
 * trata como cualquier respaldo fallido (código 1, BackupHasFailed y correo).
 *
 * Solo en producción, y solo cuando de verdad se va a respaldar: nunca en el
 * arranque, para no tumbar el build (package:discover corre sin .env y Laravel
 * asume production). El mensaje nombra la variable, nunca su valor.
 *
 * También escucha «BackupManifestWasCreated», que spatie emite en TODO
 * respaldo antes del zip: un «backup:run --only-files» no vuelca ninguna base
 * y sin esto saldría en claro. En un respaldo con base, el corte ocurre antes,
 * en «DumpingDatabase».
 *
 * NUNCA en cola (no implementar ShouldQueue): tiene que correr en el mismo
 * proceso que BackupJob para que su excepción corte el respaldo.
 */
final class ExigirRespaldoCifradoEnProduccion
{
    public function handle(DumpingDatabase|BackupManifestWasCreated $evento): void
    {
        if (! app()->environment('production')) {
            return;
        }

        $clave = config('backup.backup.password');

        if (! is_string($clave) || trim($clave) === '') {
            throw new RuntimeException(
                'BACKUP_ARCHIVE_PASSWORD está vacía en producción: el respaldo saldría EN CLARO y no se genera. '
                .'Cargarla en ferias/produccion.enc.env (secretos-graneros) y desplegar un commit nuevo o recrear '
                .'el worker (docker compose ... up -d --force-recreate worker): solo lee el .env al arrancar.'
            );
        }

        $cifrado = config('backup.backup.encryption');
        $cifrado = $cifrado instanceof Encryption ? $cifrado : Encryption::tryFrom(is_string($cifrado) ? $cifrado : '');

        if (! defined(ZipArchive::class.'::EM_AES_256') || $cifrado?->algorithm() !== ZipArchive::EM_AES_256) {
            throw new RuntimeException(
                'El respaldo de producción tiene que cifrarse con AES-256 (backup.backup.encryption = aes256 y la '
                .'extensión zip con AES-256): con otro valor saldría débil o EN CLARO y no se genera.'
            );
        }
    }
}
```

   No registrarlo con `Event::listen`: lo registra el auto-descubrimiento de `app/Listeners` (si además se registrara
   a mano, el test «una sola vez» falla).

2. `config/backup.php`: reemplazar las líneas **189-197 completas** — desde el `/*` que abre el comentario
   `The encryption algorithm to be used…` hasta la línea `'encryption' => 'default',`, **ambas incluidas** (el `*/`
   de `:196` también se va) — por exactamente este bloque (sangría de 8 espacios):

```php
        /*
         * Algoritmo de cifrado del zip. Fijo en AES-256: «default» cae a SIN
         * cifrar si la extensión zip no trae AES-256. En producción
         * App\Listeners\ExigirRespaldoCifradoEnProduccion corta el respaldo si
         * la clave está vacía o el algoritmo no es AES-256.
         */
        'encryption' => 'aes256',
```

   Tiene que quedar un solo `/*` y un solo `*/` en ese bloque; `php -l config/backup.php` debe salir 0 (lo cubre el
   verde, que carga la configuración).

3. `.env.example`: reemplazar las tres líneas (`:216-218`)

```
# El arranque en produccion aborta si esta variable trae el valor viejo de
# plantilla que este .env.example tuvo antes (ver App\Support\CredencialesDePlantilla);
# NO aborta si queda vacia, asi que no basta con copiar este archivo sin completarla.
```

por

```
# El arranque en produccion aborta si esta variable trae el valor viejo de
# plantilla que este .env.example tuvo antes (ver Muni\Shared\Seguridad\CredencialesDePlantilla).
# Si queda vacia en produccion el sitio arranca, pero "backup:run" falla antes de
# volcar la base (App\Listeners\ExigirRespaldoCifradoEnProduccion) y el despliegue
# se detiene: sin esta clave el respaldo saldria EN CLARO.
```

   `BACKUP_ARCHIVE_PASSWORD=` sigue vacía.

Verde (cada comando por separado, los cinco deben salir 0):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest tests/Feature/RespaldoVigiladoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest tests/Feature/HigieneDeDespliegueTest.php --exclude-filter="la contraseña de plantilla( de los respaldos)? no puede llegar a producción"'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/ColaConfiguracionTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/CandadoDeCredencialesDePlantillaTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest tests/Feature/ArranqueDeProduccionTest.php --exclude-filter="en producción, con problemas, comprobar\(\) detiene el arranque"'
```

- Los dos últimos son los tests que leen `.env.example` o la configuración y pasan en local en `0cf0fae` (ver
  Diagnóstico, «Otros tests que dependen de lo que se cambia»).

- El primero va con `--fail-on-skipped` y solo: el caso «con clave y AES-256 el candado deja pasar» es el único que
  prueba que el candado no bloquea siempre, y se salta si el zip del PHP local no trae AES-256. Si se salta, el
  comando sale distinto de 0: **detenerse y reportarlo**, no quitar la bandera.
- `HigieneDeDespliegueTest.php` vigila `.env.example` (`:157-174`, `:195+`). Con este `vendor` trae 2 fallos en
  `0cf0fae` ajenos a este cambio: «la contraseña de plantilla no puede llegar a producción» (`:96`) y «la contraseña
  de plantilla de los respaldos no puede llegar a producción» (`:131`). El filtro excluye esos dos y nada más; el
  resto tiene que pasar.
- `RespaldosTest.php` no se corre en local: prueba la pantalla de Filament (`:31-102`), no ejecuta `backup:run` ni
  el listener ni `encryption`, y en local sus 7 casos fallan por el entorno. Corre en GitHub con la suite completa.
- Salen «warnings» de PHPUnit por la falta de `.env` en el worktree: es igual en `develop` y no cambia el código de
  salida.

Commit (los dos archivos nuevos se dan de alta primero: `git commit --only -- <ruta>` rechaza una ruta no rastreada
con `error: pathspec '…' did not match any file(s) known to git`):

```bash
git -c core.fsmonitor=false add -- app/Listeners/ExigirRespaldoCifradoEnProduccion.php tests/Feature/RespaldoCifradoObligatorioTest.php
git -c core.fsmonitor=false commit --only -m 'security(respaldo): en producción backup:run falla antes de volcar si no hay clave o no es AES-256' -- app/Listeners/ExigirRespaldoCifradoEnProduccion.php config/backup.php .env.example tests/Feature/RespaldoCifradoObligatorioTest.php
```

(mensaje exacto: Conventional Commits, `CLAUDE.md` §5).

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest tests/Feature/RespaldoVigiladoTest.php tests/Feature/WorkflowDeDespliegueTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest tests/Feature/HigieneDeDespliegueTest.php --exclude-filter="la contraseña de plantilla( de los respaldos)? no puede llegar a producción"'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/ColaConfiguracionTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/CandadoDeCredencialesDePlantillaTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest tests/Feature/ArranqueDeProduccionTest.php --exclude-filter="en producción, con problemas, comprobar\(\) detiene el arranque"'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pint --test app/Listeners/ExigirRespaldoCifradoEnProduccion.php config/backup.php tests/Feature/RespaldoCifradoObligatorioTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'red-team-fuzzer .'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'universal-pattern-detector --with-semgrep .'
```

- Los dos escáneres son los del paso 4 del flujo (zona sensible). Línea base del arquitecto en este worktree
  (2026-12-06, sobre `0cf0fae` sin cambios de código): los dos salen 0. Solo la salida 1 (hallazgo ALTO) obliga a
  corregir; los MEDIO/BAJO de base (SSRF en tests del emulador, bundles de Filament) son ruido conocido. No prueban
  ausencia de vulnerabilidades.

- PHPStan nivel 8 y la suite completa corren en GitHub sobre el commit publicado (`ci-github.sh`): en local no hay PHP
  8.5 con las extensiones y el `vendor` es prestado. `HigieneDeDespliegueTest.php` y `RespaldosTest.php` traen fallos
  en `0cf0fae` con este entorno local (2 y 7): el primero corre sin esos dos casos; el segundo no cubre este cambio
  (es la pantalla de Filament) y no se corre en local. `CandadosDelEcosistemaTest.php` y `MfaCodigoEnPantallaTest.php`
  tampoco: fallan enteros en local por `REGEXP_REPLACE` en SQLite (ver Diagnóstico). En GitHub corren completos.

## Fuera de alcance

- **El workflow de despliegue** (respaldar desde un contenedor efímero de la imagen nueva, la clave fuera de
  `environment:` de los compose y su test, el `::error::` que nombra la variable): plan `respaldo-cifrado-obligatorio-b`,
  que se construye después del merge de este. Mientras tanto el despliegue sigue respaldando con `exec` en el
  contenedor viejo (`desplegar.yml:389-397`): el primer despliegue de este cambio respalda con el código viejo, y los
  siguientes fallan en el respaldo hasta que el contenedor `app` se haya recreado con la clave. Por eso -b debe ir
  pronto detrás.
- Cargar `BACKUP_ARCHIVE_PASSWORD` en `ferias/produccion.enc.env`: la carga César. **Hasta que la cargue, todo
  despliegue de ferias se detiene en el respaldo** (es lo pedido: cerrado ante fallos) y el respaldo nocturno de la
  01:30 falla con correo de `BackupHasFailed`. Prerrequisito del merge a `main` (lo verifica el coordinador): la clave
  cargada **antes** del merge.
- Tras cargarla, el respaldo nocturno (contenedor `worker`) no la ve hasta que el worker se recree: `up -d`
  (`desplegar.yml:500`) solo lo recrea si cambia la imagen, así que hace falta **desplegar un commit nuevo** o correr
  `docker compose … up -d --force-recreate worker`; relanzar el workflow con el mismo SHA no basta. No se automatiza
  aquí el reinicio por cambio solo de secretos.
- **Prerrequisito del merge (coordinador; aquí no hay Docker):** comprobar que la imagen de producción trae AES-256
  en la extensión zip. Con el cierre ante fallos, sin `ZipArchive::EM_AES_256` fallarían todos los despliegues y los
  respaldos nocturnos aunque la clave esté cargada. Comando, sobre la imagen del PR:
  `docker run --rm --entrypoint php ghcr.io/graneros-municipalidad/ferias-api-graneros:<sha-del-PR> -r 'exit(defined("ZipArchive::EM_AES_256") ? 0 : 1);'`
  con salida 0. Una guarda permanente en el `Dockerfile` (como la de `:204`) iría en otro slug.
- Rotar credenciales y excluir `.env` y otros secretos del contenido del respaldo: los cubre el plan
  `rotar-credenciales-h1` (otro slug, en paralelo). Este plan no toca nada de eso.
- Re-cifrar o borrar los zips en claro que ya existen en `storage/app/private` del VPS (los cifró el coordinador hoy).
- Mover el candado a `ArranqueDeProduccion`: cortaría el arranque del sitio entero por falta de una clave de respaldo.
- Push, PR y merge: los hace el coordinador.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill. No tocar `vendor/`.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -m '<mensaje exacto del plan>' -- <rutas>`
  (Conventional Commits, en español), sin atribución a IA ni `Co-Authored-By`. Sin push. Los archivos nuevos se dan
  de alta antes con `git -c core.fsmonitor=false add -- <solo los archivos nuevos>`; nunca `git add -A` ni `git add .`.
- No commitear `sistema_test`.
- No quitar `--fail-on-skipped` ni ampliar el `--exclude-filter`: si un verde falla por eso, detenerse y reportarlo.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en cada tarea. No registrar el listener a mano.

## Objeciones descartadas

Historia: rondas 1 y 2 sobre el plan original `respaldo-cifrado-obligatorio`.

### Ronda 1

Ninguna se descarta entera (crítica de Opus, 8 objeciones). Se aplicaron ajustadas:

- **Objeción 7, filtro de `HigieneDeDespliegueTest.php`.** El filtro propuesto excluía solo «…de los respaldos…»
  (`:131`), pero los fallos locales ajenos son dos: también `:96` («la contraseña de plantilla no puede llegar a
  producción»). Con ese filtro el comando saldría 1 en la base y el constructor se detendría por un fallo ajeno. Se
  usa el regex `la contraseña de plantilla( de los respaldos)? no puede llegar a producción`, que excluye esos dos y
  nada más.
- **Objeción 7, `RespaldosTest.php`.** Se había resuelto con una línea base en JUnit; la ronda 2 (objeción 3)
  mostró que esa comparación no podía fallar y se quitó.
- **Nota de numeración del workflow.** Se acepta: no se renumera.

### Ronda 2

Se aplican la 1, 2, 3, 4, 6 y 7. Se descarta una:

- **Objeción 5 (`pint --test config/backup.php` podría fallar en la base): falso positivo.** El arquitecto lo corrió
  sobre `0cf0fae` (`vendor/bin/pint --test config/backup.php`): `{"result":"passed"}`, código 0. No hace falta el
  paso previo; si el `pint` final falla en ese archivo, es por el bloque nuevo y el constructor lo corrige.

### Ronda 3 (plan original, ya partido)

Se aplican las dos objeciones, sin descartes:
- **1:** se quita el test de `package:discover` en subproceso (fallaría en GitHub por `ci.yml:148-149` y no probaba el
  candado) y se reemplaza por el test estático que propuso la crítica.
- **2:** el test «nunca en cola» exige además `class_exists`. Rojo: 14 de 15.

### Plan -a, ronda 1

Se aplican las cuatro objeciones, sin descartes:
- **1:** caso «en producción con clave, backup:run deja un zip cifrado con AES-256 en cada entrada» (corre
  `backup:run --only-files` con el cifrado real de `config/backup.php` y abre el zip). Pasa desde antes: regresión.
- **2:** el listener rechaza una clave hecha solo de espacios (`trim`), con el caso `'solo espacios'` en el dataset.
  Rojo esperado: 15 de 17.
- **3:** búsqueda y línea base local en el Diagnóstico; los cinco lectores de `.env.example` que pasan y
  `ArranqueDeProduccionTest` (sin el caso ajeno) entran al verde y a la final.
- **4:** comprobado en la Preparación: `php` 8.4.28 → `bool(true)` para `ZipArchive::EM_AES_256`.

## Respuesta a la crítica ronda 3

Crítica del plan -a, ronda 3 (6 objeciones). Se aplican 1, 3, 4, 5 y 6; la 2 es falso positivo en su premisa.

- **1 (aceptada).** Confirmado: `vendor/pestphp/pest/src/Mixins/Expectation.php:184` (`toContain(mixed ...$needles)`) y
  `src/Expectations/OppositeExpectation.php:770-784`. El caso «ningún arranque…» usa ahora
  `expect(str_contains(...))->toBeFalse("{$archivo} nombra el candado")`; nota en el test y bajo el bloque.
- **2 (falso positivo, sin cambio).** El preset `laravel` de Pint **no** exige `{$var}`: el arquitecto corrió
  `vendor/bin/pint --test --preset=laravel` sobre `echo "suscripciones a $evento";` → `passed`, salida 0 (control:
  `$x=array( 1 );` → `fail`, salida 1). Se deja `"suscripciones a $evento"` como estaba; el `"{$archivo} …"` nuevo viene
  de la objeción 1. Aun así se añadió a la Preparación la comprobación de `pint --test` sobre el test y el listener
  tal cual: salida 0.
- **3 (aceptada).** `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` en la verificación final, con
  línea base 0/0 en este worktree.
- **4 (aceptada).** «el mensaje del candado nunca lleva la clave» es dataset con la rama AES-256 y la de clave solo
  espacios, y además exige que el mensaje nombre `AES-256` o `BACKUP_ARCHIVE_PASSWORD`. Rojo: 16 de 18.
- **5 (aceptada).** Evidencia citada (`Application.php:251`, `ApplicationBuilder.php:97-112`, `DiscoverEvents.php:87-93`)
  y comprobación real con `RegistrarFalloDeVoucher@handle` en este worktree.
- **6 (aceptada).** Nota en «Rojo esperado» sobre `mysqldump`/conexión en los casos `--only-db` y prohibición de tocar
  `DB_CONNECTION`, `phpunit.xml` o `config/backup.php` (`databases`) para evitarlo.

Decisiones pendientes de César: ninguna nueva en esta ronda.

## Respuesta a la crítica ronda 4

Crítica del plan -a, ronda 4: 0 de fondo, 1 de forma. Se aplica.

- **1 (forma, aceptada).** `app/Listeners/ExigirRespaldoCifradoEnProduccion.php` y
  `tests/Feature/RespaldoCifradoObligatorioTest.php` no existen en el worktree (`app/Listeners/` solo tiene
  `ContarFallosDeCola.php`, `RegistrarAcceso.php` y `RegistrarFalloDeVoucher.php`), y `git commit --only -- <ruta>`
  exige rutas conocidas por git. El commit de la Tarea 1 antepone ahora
  `git -c core.fsmonitor=false add -- <los dos archivos nuevos>`, y la regla del constructor lo recoge sin abrir la
  puerta a `git add -A`.

Decisiones pendientes de César: ninguna.

PLAN_LISTO
