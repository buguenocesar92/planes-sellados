# Plan: en producción ferias-api-graneros no genera respaldos en claro

## Datos de cliente: no

Rama `feature/claude-respaldo-cifrado-obligatorio-20261206`, creada desde `graneros/develop` (`0cf0fae`; el remoto
`origin` de este clon apunta por https sin credenciales y no responde, `graneros` es el mismo repo
`Graneros-Municipalidad/ferias-api-graneros` por ssh), en el worktree
`/home/cesar/ai-worktrees/ferias-api-graneros-respaldo-cifrado`. Slug: `respaldo-cifrado-obligatorio`.
Zona sensible (respaldo de la base con datos personales, `.github/workflows/`): la aprobación del revisor queda
provisional hasta `confirmar`.

## Objetivo

spatie/laravel-backup (`backup:run --only-db`) genera zips **EN CLARO** en producción porque ahí
`BACKUP_ARCHIVE_PASSWORD` está vacía (`config/backup.php:187`; `BackupConfig` convierte `''` en `null` y `Zip` no
cifra). Los otros seis sistemas usan la clave de archivo de spatie y salen cifrados. Decisión de César: **cerrado ante
fallos**. En producción (`app()->environment('production')`):

1. si `config('backup.backup.password')` está vacía, o el cifrado efectivo no es AES-256, `backup:run` **falla antes de
   volcar la base** (no se crea ningún `.sql` temporal ni ningún zip) y avisa por la vía normal de spatie
   (`BackupHasFailed` → correo), tanto en el despliegue como en el respaldo nocturno de la 01:30 y desde cualquier otra
   llamada;
2. el paso del workflow que respalda antes de migrar aborta el despliegue con un mensaje claro que nombra
   `BACKUP_ARCHIVE_PASSWORD`, sin migrar y sin tocar el sitio;
3. el cifrado queda fijado a `aes256` (hoy `'default'`, que si la extensión zip no trae AES-256 **no cifra nada aunque
   haya clave**).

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
- `.github/workflows/desplegar.yml:389-397` (paso «Desplegar y verificar»): `if $COMPOSE ps --status running app … ;
  then $COMPOSE exec -T --user www-data app php artisan backup:run --only-db`. Corre en el contenedor **viejo**, con su
  `config:cache` del último arranque. `:399-401` `$COMPOSE pull`; `:403-434` preflight `arranque:comprobar` en un
  contenedor efímero de la imagen nueva que copia `/app/.env.host` a `/app/.env` (si falla: `trap - EXIT`, vuelve el
  checkout, `exit 1`, «el sitio no se tocó»); `:451` `$COMPOSE up -d --wait db redis`; después `migrate:status`.
- **Por qué el respaldo tiene que salir del contenedor viejo** (riesgo real, no teórico): la app recibe
  `BACKUP_ARCHIVE_PASSWORD` por el archivo `.env` (montado como `/app/.env.host` y copiado a `/app/.env` por
  `docker/docker-entrypoint.prod.sh:28-31` **solo al arrancar**, seguido de `config:cache` `:350`). Cuando César cargue
  la clave en `ferias/produccion.enc.env`, el despliegue siguiente materializa el `.env` nuevo pero el contenedor viejo
  sigue con la configuración cacheada sin clave (mismo defecto documentado el 15-nov con `FERIAS_QR_CLAVE`). Con el
  `exec` actual: (a) en el primer despliegue de este cambio el código viejo (sin candado) generaría el zip en claro;
  (b) en los siguientes, el candado nuevo bloquearía TODOS los despliegues hasta un reinicio manual, aunque la clave ya
  esté. Respaldando desde un contenedor efímero de la **imagen nueva** con el `.env` recién copiado (el mismo patrón del
  preflight, sin `config:cache`), el candado siempre es el nuevo y la clave siempre es la vigente.
- Compose (aviso del coordinador: «los compose no pasan `BACKUP_ARCHIVE_PASSWORD`»): es cierto que no la declaran,
  pero **no hace falta y no se agrega**. `docker-compose.prod.yml` monta `./.env:/app/.env.host:ro` en `app` y en
  `worker`, y Laravel lee `/app/.env`. La prueba de que ese camino funciona en producción: `FIREBASE_PROJECT_ID`,
  `FIREBASE_APPCHECK_APP_IDS`, `FERIAS_CORS_ORIGENES` y todo `MAIL_*` tampoco están en ningún compose, y
  `ArranqueDeProduccion` corta el arranque si faltan; el sitio arranca. Las otras `BACKUP_*` que lee `config/backup.php`
  (`BACKUP_DISKS` `:170`/`:316`, `BACKUP_NOTIFICATION_EMAIL` `:252`) llegan igual. Declararla en `environment:` pondría
  la clave en `docker inspect` (`Config.Env`) y, con `${BACKUP_ARCHIVE_PASSWORD:-}`, un vacío del entorno ganaría al
  `.env` (phpdotenv no pisa variables ya definidas). El test de la Tarea 1 lo deja fijado.
- `tests/Feature/HigieneDeDespliegueTest.php:131-155` (candado de la contraseña de plantilla de respaldos, de
  `Muni\Shared\Seguridad\CredencialesDePlantilla`), `:157-174` (`.env.example` con `BACKUP_ARCHIVE_PASSWORD=` vacía),
  `:176-193` «el candado no tumba el build de la imagen». Este plan **no toca** ese archivo; sigue su estilo en un
  archivo nuevo y agrega un test que corre `package:discover` de verdad en un subproceso con `APP_ENV=production` y la
  clave vacía.
- `tests/Feature/WorkflowDeDespliegueTest.php:146-169` exige UNA sola línea de código con `backup:run`, con
  `backup:run --only-db` y sin `--force`: sigue valiendo con el cambio.
- `tests/Feature/DespliegueVuelveAtrasTest.php`: su `docker` falso no devuelve id en `ps -q app`, así que la rama del
  respaldo nunca corre ahí; sigue valiendo sin cambios.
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

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Observer**, el que ya trae spatie: el candado es un suscriptor más del
  evento `DumpingDatabase`, sin heredar ni envolver `BackupCommand` (un comando envoltorio duplicaría el registro del
  comando y se saltaría si alguien llama `backup:run` directo; una validación en un ServiceProvider correría en cada
  arranque, incluido el build). Ningún otro patrón aporta.

## Tarea 1: `backup:run` falla en producción sin clave de archivo o sin AES-256

Archivos que se tocan: `app/Listeners/ExigirRespaldoCifradoEnProduccion.php` (nuevo), `config/backup.php`,
`.env.example`, `tests/Feature/RespaldoCifradoObligatorioTest.php` (nuevo). Nada más.

Preparación: **ya hecha por el arquitecto**. `vendor/` es copia real (no enlace) del de
`/home/cesar/ai-worktrees/shared1273-ferias-api-graneros` (mismo `laravel-muni-shared` v1.27.3; difiere solo en
parches de `filament/*` 5.12.1 frente a 5.12.3 y `league/csv`, ajenos a esto). El host no tiene un PHP 8.5 con las
extensiones de la suite, así que en ESA copia `vendor/composer/platform_check.php` quedó vacío y se corre con el
`php` 8.4 por omisión. `vendor/` está en `.gitignore`. Correr tests de Feature crea `sistema_test` (SQLite) en la
raíz: no se commitea y se borra al final.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/RespaldoCifradoObligatorioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Listeners\ExigirRespaldoCifradoEnProduccion;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Storage;
use Spatie\Backup\Events\BackupHasFailed;
use Spatie\Backup\Events\BackupManifestWasCreated;
use Spatie\Backup\Events\BackupWasSuccessful;
use Spatie\Backup\Events\BackupZipWasCreated;
use Spatie\Backup\Events\DumpingDatabase;
use Spatie\DbDumper\Databases\Sqlite;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Tag\TaggedValue;
use Symfony\Component\Yaml\Yaml;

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

it('el mensaje del candado nunca lleva la clave', function () {
    respaldoCifradoEnProduccion('clave-que-no-debe-salir', 'none');

    try {
        (new ExigirRespaldoCifradoEnProduccion)->handle(new DumpingDatabase(Sqlite::create()));
        $mensaje = '';
    } catch (RuntimeException $e) {
        $mensaje = $e->getMessage();
    }

    expect($mensaje)->not->toBe('')
        ->and($mensaje)->not->toContain('clave-que-no-debe-salir');
});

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
    expect(is_subclass_of(ExigirRespaldoCifradoEnProduccion::class, ShouldQueue::class))->toBeFalse();
});

it('el candado del respaldo no tumba el build de la imagen', function () {
    // Durante «composer install» corre «package:discover» SIN .env: APP_ENV sin
    // definir y Laravel asume «production». El candado vive en un evento del
    // respaldo, no en el arranque: el build tiene que pasar con la clave vacía.
    $proceso = new Process(['php', 'artisan', 'package:discover', '--no-ansi'], base_path(), [
        'APP_ENV' => 'production',
        'BACKUP_ARCHIVE_PASSWORD' => '',
    ]);
    $proceso->setTimeout(120)->run();

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput())
        ->and($proceso->getOutput().$proceso->getErrorOutput())->not->toContain('BACKUP_ARCHIVE_PASSWORD');
});

it('el respaldo se cifra con AES-256 explícito, no con el «default» que puede no cifrar', function () {
    $config = (string) file_get_contents(config_path('backup.php'));

    expect(config('backup.backup.encryption'))->toBe('aes256')
        ->and($config)->toContain("'encryption' => 'aes256'")
        ->and($config)->not->toContain("'encryption' => 'default'")
        ->and($config)->toContain("'password' => env('BACKUP_ARCHIVE_PASSWORD')");
});

it('los compose no pisan las BACKUP_* del .env ni las dejan en docker inspect', function () {
    // app y worker leen BACKUP_ARCHIVE_PASSWORD del .env montado como
    // /app/.env.host (lo copia el entrypoint), igual que FIREBASE_PROJECT_ID o
    // MAIL_*. Declararla en «environment:» la pondría en `docker inspect` y un
    // valor vacío del entorno ganaría al .env.
    // `!override` llega como TaggedValue: se desenvuelve antes de mirar.
    $valor = fn (mixed $v): mixed => $v instanceof TaggedValue ? $v->getValue() : $v;

    foreach (['docker-compose.yml', 'docker-compose.prod.yml'] as $archivo) {
        $yaml = Yaml::parse((string) file_get_contents(base_path($archivo)), Yaml::PARSE_CUSTOM_TAGS);

        foreach ($yaml['services'] as $servicio => $definicion) {
            $entorno = (string) json_encode($valor($definicion['environment'] ?? []));
            expect(str_contains($entorno, 'BACKUP_'))->toBeFalse("$archivo: el servicio $servicio declara BACKUP_* en environment");
        }
    }

    $prod = Yaml::parse((string) file_get_contents(base_path('docker-compose.prod.yml')), Yaml::PARSE_CUSTOM_TAGS);
    foreach (['app', 'worker'] as $servicio) {
        expect($valor($prod['services'][$servicio]['volumes'] ?? []))->toContain('./.env:/app/.env.host:ro');
    }
});

it('el .env de ejemplo dice que sin la clave el respaldo falla en producción', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toContain('ExigirRespaldoCifradoEnProduccion')
        ->and($ejemplo)->not->toContain('NO aborta si queda vacia');
});
```

Nota sobre «el candado está suscrito…»: `Event::getRawListeners()` devuelve, para listeners auto-descubiertos, la
cadena `'App\Listeners\ExigirRespaldoCifradoEnProduccion@handle'`; el filtro acepta también la forma de arreglo. Si
el constructor encuentra que Laravel 13 lo devuelve con otra forma, **se detiene y lo reporta**; no cambia el test.

Rojo antes de implementar:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 --rojo './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php'
```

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

        if (! is_string($clave) || $clave === '') {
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

Rojo esperado: **fallan 13 de 16 casos**. Pasan desde antes, porque son candados de lo que ya está bien o de lo que
aún no existe: «el candado del respaldo no tumba el build de la imagen», «los compose no pisan las BACKUP_*…» y «el
candado corre en el mismo proceso del respaldo, nunca en cola». Otra cifra: detenerse y reportarla.

Verde (cada comando por separado, los tres deben salir 0):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 './vendor/bin/pest tests/Feature/RespaldoVigiladoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 './vendor/bin/pest tests/Feature/HigieneDeDespliegueTest.php --exclude-filter="la contraseña de plantilla( de los respaldos)? no puede llegar a producción"'
```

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

Commit: `git -c core.fsmonitor=false commit --only -m 'security(respaldo): en producción backup:run falla antes de volcar si no hay clave o no es AES-256' -- app/Listeners/ExigirRespaldoCifradoEnProduccion.php config/backup.php .env.example tests/Feature/RespaldoCifradoObligatorioTest.php`
(mensaje exacto: Conventional Commits, `CLAUDE.md` §5).

## Tarea 2: el despliegue respalda desde la imagen nueva con el .env vigente y aborta claro si falla

Archivos que se tocan: `.github/workflows/desplegar.yml`, `tests/Feature/DespliegueRespaldaCifradoTest.php` (nuevo).
Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/DespliegueRespaldaCifradoTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * El respaldo previo a migrar sale de un contenedor efímero de la imagen NUEVA,
 * con el .env del servidor recién copiado (como el preflight), y si falla el
 * despliegue se detiene sin migrar ni tocar el sitio.
 *
 * Antes corría con `exec` en el contenedor VIEJO, cuya configuración cacheada es
 * la de su último arranque: una BACKUP_ARCHIVE_PASSWORD recién cargada no la
 * veía, y el código viejo no trae el candado que corta el respaldo en claro.
 *
 * Se ejecuta el bash real del paso con `docker`, `git`, `curl` y `sleep` falsos.
 */
const RESPALDO_DESPLIEGUE_SHA_NUEVO = 'cccccccccccccccccccccccccccccccccccccccc';

const RESPALDO_DESPLIEGUE_SHA_VIEJO = 'dddddddddddddddddddddddddddddddddddddddd';

function respaldoDespliegueGuion(): string
{
    $flujo = Yaml::parseFile(base_path('.github/workflows/desplegar.yml'));

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

/** @return list<string> líneas de código (sin comentarios ni líneas vacías) */
function respaldoDespliegueLineas(): array
{
    return array_values(array_filter(
        explode("\n", respaldoDespliegueGuion()),
        fn (string $l): bool => trim($l) !== '' && preg_match('/^\s*#/', $l) !== 1,
    ));
}

/** @return array{codigo: int, bitacora: list<string>, salida: string, marca: string} */
function respaldoDespliegueCorrer(bool $fallaRespaldo): array
{
    $dir = sys_get_temp_dir().'/respaldo-despliegue-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    mkdir("$dir/trabajo/.git", 0777, true);
    mkdir($bin);
    touch("$dir/trabajo/.env.host");
    file_put_contents("$dir/trabajo/.ultimo-sha-desplegado", RESPALDO_DESPLIEGUE_SHA_VIEJO."\n");
    $bitacora = "$dir/bitacora";
    $respaldo = $fallaRespaldo ? 'echo "BACKUP_ARCHIVE_PASSWORD está vacía en producción" >&2; exit 1' : 'exit 0';

    // El contenedor previo está de pie (ps -q app devuelve un id): la rama del
    // respaldo corre. El backup:run falla o no según el caso.
    file_put_contents("$bin/docker", <<<SH
#!/bin/bash
echo "docker \$*" >> '$bitacora'
case "\$*" in
  *"backup:run"*) $respaldo ;;
  *"ps -q app"*) echo cafe0001 ;;
  *"migrate:status --no-ansi"*) echo '[1] Ran' ;;
esac
exit 0
SH);
    file_put_contents("$bin/git", "#!/bin/bash\necho \"git \$*\" >> '$bitacora'\nexit 0\n");
    file_put_contents("$bin/sleep", "#!/bin/bash\n");
    file_put_contents("$bin/curl", "#!/bin/bash\necho curl >> '$bitacora'\nexit 0\n");
    foreach (['docker', 'git', 'sleep', 'curl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }

    $proceso = new Process(['bash', '-c', respaldoDespliegueGuion()], "$dir/trabajo", [
        'PATH' => "$bin:".getenv('PATH'),
        'IMAGEN' => 'ghcr.io/ejemplo/sistema',
        'SHA' => RESPALDO_DESPLIEGUE_SHA_NUEVO,
        'URL_SALUD' => 'http://127.0.0.1/up',
        'APLICAR_MIGRACIONES' => '',
        'EVENTO' => 'workflow_dispatch',
    ]);
    $proceso->setTimeout(60)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'bitacora' => array_values(array_filter(explode("\n", (string) @file_get_contents($bitacora)))),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'marca' => trim((string) @file_get_contents("$dir/trabajo/.ultimo-sha-desplegado")),
    ];
    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

/** Índice de la primera línea de la bitácora que contiene $texto (-1 si no está). */
function respaldoDesplieguePosicion(array $bitacora, string $texto): int
{
    foreach ($bitacora as $i => $linea) {
        if (str_contains($linea, $texto)) {
            return $i;
        }
    }

    return -1;
}

function respaldoDespliegueSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash']))->run() !== 0;
}

it('el respaldo corre en un contenedor efímero que copia el .env vigente, no con exec en el viejo', function () {
    $conRespaldo = array_values(array_filter(
        respaldoDespliegueLineas(),
        fn (string $l): bool => str_contains($l, 'backup:run'),
    ));

    expect($conRespaldo)->toHaveCount(1);
    $linea = $conRespaldo[0];

    expect($linea)->toContain('cp /app/.env.host /app/.env')
        ->and($linea)->toContain('su-exec www-data php artisan backup:run --only-db')
        ->and($linea)->not->toContain('--force')
        ->and($linea)->not->toContain('config:cache');

    // La línea anterior abre el `run --rm` efímero de la imagen nueva dentro de un `if !`.
    $lineas = respaldoDespliegueLineas();
    $indice = array_search($linea, $lineas, true);
    expect($lineas[$indice - 1])->toMatch('/if ! \$COMPOSE run --rm --no-deps -T --entrypoint sh app -c \\\\$/');

    expect(implode("\n", $lineas))->not->toMatch('/\$COMPOSE exec[^\n]*backup:run/');
});

it('si el respaldo falla, el error nombra BACKUP_ARCHIVE_PASSWORD y no se migra', function () {
    $guion = respaldoDespliegueGuion();

    expect($guion)->toMatch('/::error::[^\n]*respaldo[^\n]*BACKUP_ARCHIVE_PASSWORD/i');
});

it('un despliegue sano respalda después del preflight de la imagen nueva y antes de mirar las migraciones', function () {
    $r = respaldoDespliegueCorrer(fallaRespaldo: false);

    $pull = respaldoDesplieguePosicion($r['bitacora'], ' pull');
    $preflight = respaldoDesplieguePosicion($r['bitacora'], 'arranque:comprobar');
    $respaldo = respaldoDesplieguePosicion($r['bitacora'], 'backup:run');
    $migraciones = respaldoDesplieguePosicion($r['bitacora'], 'migrate:status');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($pull)->toBeGreaterThan(-1)
        ->and($preflight)->toBeGreaterThan($pull)
        ->and($respaldo)->toBeGreaterThan($preflight)
        ->and($migraciones)->toBeGreaterThan($respaldo)
        ->and($r['bitacora'][$respaldo])->toContain('run --rm --no-deps -T --entrypoint sh app')
        ->and($r['marca'])->toBe(RESPALDO_DESPLIEGUE_SHA_NUEVO);
})->skip(fn (): bool => respaldoDespliegueSinBash(), 'sin bash en este entorno');

it('si el respaldo falla, el despliegue se detiene sin migrar ni levantar nada y vuelve el checkout', function () {
    $r = respaldoDespliegueCorrer(fallaRespaldo: true);
    $todo = implode("\n", $r['bitacora']);

    expect($r['codigo'])->not->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::error::')
        ->and($r['salida'])->toContain('BACKUP_ARCHIVE_PASSWORD')
        ->and($todo)->not->toContain('migrate:status')
        ->and($todo)->not->toContain('migrate --force')
        ->and($todo)->not->toContain('up -d --wait db redis')
        ->and($todo)->not->toContain('up -d --wait --wait-timeout')
        ->and($todo)->toContain('git reset --hard '.RESPALDO_DESPLIEGUE_SHA_VIEJO)
        ->and($r['marca'])->toBe(RESPALDO_DESPLIEGUE_SHA_VIEJO);
})->skip(fn (): bool => respaldoDespliegueSinBash(), 'sin bash en este entorno');
```

Rojo (probado: fallan los 4):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 2 --rojo './vendor/bin/pest tests/Feature/DespliegueRespaldaCifradoTest.php'
```

### Implementación exigida

En `.github/workflows/desplegar.yml`, paso «Desplegar y verificar»:

1. **Borrar** el bloque de `:389-397`, desde `# 2. Respaldo antes de tocar nada. Si el contenedor de antes no está`
   hasta el `fi` de `echo "⚠️  No hay contenedor previo corriendo; se omite el respaldo."` (inclusive), más la línea
   vacía que lo sigue. **No renumerar** `# 3. Trae la imagen nueva.` ni los siguientes (`# 4.` en `:502` y en
   adelante): renumerar uno solo deja un hueco y renumerar todos agranda el diff sin razón.

2. **Insertar** justo después del `fi` que cierra el preflight (el de
   `echo "::error::La imagen ${IMAGEN}:${SHA} no arrancaría con el .env del servidor …"`), y antes del comentario
   `# ── Migraciones: nunca solas ───…`, este bloque tal cual (sangría de 10 espacios):

```bash
          # ── Respaldo ANTES de migrar: cifrado o nada ────────────────────────
          # Desde un contenedor efímero de la imagen NUEVA y con el .env del
          # servidor recién copiado, como el preflight, y no con `exec` en el
          # contenedor viejo: ese tiene la configuración cacheada de su último
          # arranque (una BACKUP_ARCHIVE_PASSWORD recién cargada no la ve) y su
          # código no trae el candado que corta el respaldo en claro
          # (App\Listeners\ExigirRespaldoCifradoEnProduccion). Sin config:cache:
          # Laravel lee el .env copiado. El zip queda en el volumen de storage.
          # Si el contenedor de antes no está de pie (primera vez tras el
          # bootstrap manual), no hay nada que respaldar todavía.
          if $COMPOSE ps --status running app >/dev/null 2>&1 && [ -n "$($COMPOSE ps -q app)" ]; then
              echo "📦 Respaldando la base de datos (zip cifrado con AES-256)..."
              if ! $COMPOSE run --rm --no-deps -T --entrypoint sh app -c \
                  'cp /app/.env.host /app/.env && chmod 600 /app/.env && chown www-data:www-data /app/.env || exit 1; exec su-exec www-data php artisan backup:run --only-db --no-ansi'; then
                  # Como el preflight: nada se tocó todavía (ni base, ni app, ni
                  # worker). Sin vuelta atrás; solo se restaura el checkout.
                  trap - EXIT
                  echo "::error::El respaldo previo a migrar falló: NO se migró y el sitio no se tocó. Si arriba dice BACKUP_ARCHIVE_PASSWORD, falta la clave de archivo de los respaldos en ferias/produccion.enc.env (secretos-graneros): sin ella el respaldo saldría EN CLARO y no se genera."
                  if [ -n "$SHA_ANTERIOR" ]; then
                      git reset --hard "$SHA_ANTERIOR" || true
                  fi
                  exit 1
              fi
          else
              echo "⚠️  No hay contenedor previo corriendo; se omite el respaldo."
          fi
```

3. En el comentario `# ── Migraciones: nunca solas ──…`, la frase «con el respaldo de arriba ya hecho» sigue siendo
   cierta: no se toca.

Reglas: una sola línea de código con `backup:run` en todo el paso (lo exige también
`tests/Feature/WorkflowDeDespliegueTest.php:146`); nada de `config:cache` en ese contenedor; no tocar el preflight,
la trampa `volver_atras` ni el resto del paso.

Verde (los dos deben salir 0):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 2 './vendor/bin/pest tests/Feature/DespliegueRespaldaCifradoTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio 2 './vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeWorkflowsTest.php'
```

(`--fail-on-skipped` en el primero: sus dos casos que corren el bash real se saltan sin `bash`, y entonces nada
probaría el orden ni el corte. Si se saltan, detenerse y reportarlo.)

Commit: `git -c core.fsmonitor=false commit --only -m 'security(despliegue): el respaldo previo a migrar sale de la imagen nueva con el .env vigente' -- .github/workflows/desplegar.yml tests/Feature/DespliegueRespaldaCifradoTest.php`
(mensaje exacto: Conventional Commits, `CLAUDE.md` §5).

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pest tests/Feature/RespaldoCifradoObligatorioTest.php tests/Feature/DespliegueRespaldaCifradoTest.php --fail-on-skipped'
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/RespaldoVigiladoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pest tests/Feature/HigieneDeDespliegueTest.php --exclude-filter="la contraseña de plantilla( de los respaldos)? no puede llegar a producción"'
bash $S/verificar.sh respaldo-cifrado-obligatorio final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/desplegar.yml'
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pint --test app/Listeners/ExigirRespaldoCifradoEnProduccion.php config/backup.php tests/Feature/RespaldoCifradoObligatorioTest.php tests/Feature/DespliegueRespaldaCifradoTest.php'
```

- PHPStan nivel 8 y la suite completa corren en GitHub sobre el commit publicado (`ci-github.sh`): en local no hay PHP
  8.5 con las extensiones y el `vendor` es prestado. `HigieneDeDespliegueTest.php` y `RespaldosTest.php` traen fallos
  en `0cf0fae` con este entorno local (2 y 7): el primero corre sin esos dos casos; el segundo no cubre este cambio
  (es la pantalla de Filament) y no se corre en local. En GitHub corren completos.
- `actionlint` va con `-shellcheck=` (con shellcheck integrado se cuelga en el Xeon de 72 núcleos).

## Fuera de alcance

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
- Declarar `BACKUP_*` en los compose: decidido que no (ver Diagnóstico); el test de la Tarea 1 lo fija.
- Mover el candado a `ArranqueDeProduccion`: cortaría el arranque del sitio entero por falta de una clave de respaldo.
- Push, PR y merge: los hace el coordinador.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill. No tocar `vendor/`.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -m '<mensaje exacto del plan>' -- <rutas>`
  (Conventional Commits, en español), sin atribución a IA ni `Co-Authored-By`. Sin push.
- No commitear `sistema_test`.
- No quitar `--fail-on-skipped` ni ampliar el `--exclude-filter`: si un verde falla por eso, detenerse y reportarlo.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en cada tarea. No registrar el listener a mano.

## Objeciones descartadas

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

PLAN_LISTO
