# Plan

Simulacro mensual de restauración del respaldo, EN el servidor de producción y sin tocar su base: restaurar el último respaldo de `backup:run` en una MariaDB efímera sin red, comparar migraciones y conteos de tablas clave con la base viva, destruirla y dejar una constancia con conteos (nunca datos); alerta por la revisión de salud que ya alimenta a las alertas técnicas.

## Diagnóstico

Lo que existe (líneas sobre `f9ff646a`, `develop`):

- **Respaldo diario** con `spatie/laravel-backup` 10.4.0: `routes/console.php:16-26` (`backup:clean` 01:00, `backup:run --only-db` 01:30) y vigilante de edad `backup:monitor` 08:30 (`routes/console.php:50-54`). Configuración: discos `BACKUP_DISKS` (por omisión `local`, `config/backup.php:21-24`), ZIP cifrado con `BACKUP_ARCHIVE_PASSWORD` y `encryption => 'default'` (AES-256, `config/backup.php:205,215`), volcado sin compresor (`config/backup.php:130`), así que dentro del ZIP va `db-dumps/mariadb-<base>.sql` (`vendor/spatie/laravel-backup/src/Tasks/Backup/BackupJob.php:300-338`). El disco `local` es `storage/app/private` (`config/filesystems.php:25-29`), en el volumen `seguridad-graneros_storage` que comparten app, worker y reverb (`docker-compose.prod.yml:51-56,93-95,133-135`). Candado de la clave: `app/Support/RespaldoConfigurado.php`.
- **Nadie comprueba que se pueda restaurar.** La última restauración registrada es manual y anterior a producción (`docs/PENDIENTE.md:293-300`, 2026-08-01). El procedimiento manual de `docs/DESPLIEGUE-POST-MAIN.md:323-341` restaura **dentro del contenedor `db` de producción** (misma instancia, misma memoria, con `MARIADB_ROOT_PASSWORD` en la línea de comandos) y sólo cuenta `incidentes`: es lo que este plan reemplaza por algo aislado y programable.
- **Producción**: isla con Docker sin root del usuario `app-seguridad` (uid 1008, `loginctl enable-linger`), repo en `/srv/app-seguridad/repo`, `docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml` (`docs/DESPLIEGUE.md:289-315`). La base es `mariadb:11` (`docker-compose.yml:179`). El VPS son 12 vCPU y 15 GB para seis islas (`docs/DESPLIEGUE.md:1747-1752`): la base efímera va con tope de 1 GB y el guion exige 2 GB libres.
- **Canal de alertas técnicas**: toda revisión registrada en `Health::clearChecks()->checks([...])` (`app/Providers/AppServiceProvider.php:1020-1086`) pasa por el avisador (bitácora `alertas-tecnicas`, correo a `HEALTH_TO_ADDRESS`, franja del panel, «Salud del sistema»; `docs/ALERTAS-TECNICAS.md:7-45`), con apertura/cierre confirmados en 2 corridas. Patrón de revisión propia: `app/Support/Salud/DestinatarioDeAlertasCheck.php`, `VisionCheck.php` (`ok` y no `skipped` cuando está apagada). **Ojo:** `HEALTH_TO_ADDRESS` todavía no está decidida en producción (`docs/ALERTAS-TECNICAS.md:49-56`): hasta entonces la alerta llega al panel y a la bitácora, no a un correo.
- **Candados que el plan debe respetar**: `tests/Feature/DocumentacionAlDiaTest.php:176-198` exige que `.env.example` nombre toda variable que el sistema lee (comprobado: sin declararlas, `RESPALDO_SIMULACRO_VIGILAR` y `RESPALDO_SIMULACRO_DIAS_MAXIMOS` lo dejan en rojo); `tests/Feature/SaludComprobadaTest.php:102-110` corre todas las revisiones registradas (comprobado: en verde con la nueva).

Diseño (decidido en este plan):

1. **La contraseña del ZIP no sale de la aplicación.** `php artisan respaldos:volcar-ultimo` (oculto) abre el ZIP más nuevo de un disco `local` con `config('backup.backup.password')` y entrega el SQL por la salida estándar en trozos (`ZipArchive::getStream`, comprobado con AES-256 en la imagen de la app: con clave abre, sin clave o con otra devuelve `false`). Se niega a escribir en una terminal. `--metadatos` describe archivo/fecha/bytes/disco sin abrirlo.
2. **El guion del host** (`tools/respaldos/simulacro-restauracion.sh`) crea `docker run --network none` con la MISMA imagen que el servicio `db` (lee sólo `docker inspect -f {{.Image}}` de ese contenedor), `MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1` (sin red no hay quién se conecte: no hace falta ninguna credencial), `--memory 1g`; comprueba `NetworkMode=none` antes de cargar; restaura con `worker … respaldos:volcar-ultimo | docker exec -i <efímera> mariadb -uroot simulacro`; lee nombres de migraciones y `COUNT(*)` de las tablas que le dice la app; destruye con `docker rm -f -v`; y registra. Comprobado con `mariadb:11` real: arranca en ~9 s sin red, restaura por `docker exec -i`, cuenta, y una tabla ausente da código 1. El SQL en claro sólo existe en la tubería y en el directorio de datos de la efímera (volumen anónimo, borrado con ella).
3. **El veredicto lo da la app** (`respaldos:registrar-simulacro --archivo=-`): falla si el guion falló (etapa de lista cerrada), si no hay migraciones, si la restaurada trae migraciones que la viva no conoce, si falta una tabla clave o si `users`/`roles`/`tipos_incidente` quedaron vacías con la viva con filas; aviso si faltan migraciones aplicadas después del respaldo. Constancia JSON en `storage/app/private/simulacros-respaldo/` con conteos (respaldo y vivo), nombres de tabla y migración, nombre del ZIP, fechas; se conservan 24.
4. **Alerta** = `SimulacroDeRespaldoCheck` (falla con el último simulacro fallido; aviso si nunca se hizo, si tiene más de `RESPALDO_SIMULACRO_DIAS_MAXIMOS` = 35 días o salió con observaciones). Nace sin vigilar (`RESPALDO_SIMULACRO_VIGILAR=false` → «sin vigilar», ok) para no abrir una alerta antes de instalar el temporizador. No es una función de riesgo para el usuario (no cambia nada de la operación): por eso un interruptor de configuración y no de Pennant.
5. **Programación**: temporizador systemd de USUARIO del dueño de la isla, día 1 de cada mes 04:00 (`Persistent=true`), en `deploy/simulacro-respaldo/`. Sin migraciones.

Prototipado y probado fuera del repo (copiado temporalmente al worktree y borrado después): Tareas 1-3 (26 casos Pest en verde, PHPStan nivel 8 y Pint limpios), Tarea 4 (7 casos `node --test` con `docker` falso, `shellcheck` limpio) y el tramo real `mariadb:11 --network none` + restauración + conteo. **No** se corrió nada en producción.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Dos comandos, una clase de veredicto y una revisión de salud siguiendo las existentes; el guion de host es lineal por etapas.

## Tarea 1

**Localizar y volcar el último respaldo.** Archivos nuevos: `config/respaldos.php`, `app/Support/Respaldos/SimulacroImposible.php`, `app/Support/Respaldos/UltimoRespaldo.php`, `app/Support/Respaldos/VolcadoDelRespaldo.php`, `app/Console/Commands/VolcarUltimoRespaldo.php`, `tests/Feature/Respaldos/VolcarUltimoRespaldoTest.php`. En `.env.example`, justo después de `BACKUP_ARCHIVE_PASSWORD=` (línea 227), agregar comentadas y con su comentario:

```
# Simulacro mensual de restauración del respaldo (docs/RESPALDOS.md). Encender
# la vigilancia SÓLO después de instalar el temporizador en el servidor.
# RESPALDO_SIMULACRO_VIGILAR=false
# RESPALDO_SIMULACRO_DIAS_MAXIMOS=35
```

Reglas: sólo discos con driver `local` (un respaldo que sólo está en un disco remoto no se baja: error que lo dice); exactamente un `db-dumps/*.sql` plano en el ZIP; los mensajes de error nombran variables y archivos, nunca la clave, el contenido ni la ruta absoluta; errores a la salida de errores (la estándar es la tubería); `Log::notice` con el nombre del ZIP al entregar.

`config/respaldos.php`:

```php
<?php

/*
 * Simulacro de restauración del respaldo (docs/RESPALDOS.md).
 *
 * El respaldo diario (`backup:run --only-db`, routes/console.php) se hace y se
 * vigila por edad (`backup:monitor`), pero nunca se había comprobado que se
 * pudiera RESTAURAR. El simulacro lo restaura una vez al mes en una MariaDB
 * efímera y sin red, en el mismo servidor, y deja una constancia con conteos.
 */
return [

    'simulacro' => [
        // Apagado hasta que el temporizador del servidor esté instalado: con la
        // vigilancia encendida y sin ninguna constancia, la revisión de salud
        // queda en aviso («nunca se ha hecho»).
        'vigilar' => (bool) env('RESPALDO_SIMULACRO_VIGILAR', false),

        // Mensual + margen: un simulacro más viejo que esto es un aviso.
        'dias_maximos' => (int) env('RESPALDO_SIMULACRO_DIAS_MAXIMOS', 35),

        // Disco y carpeta de las constancias: el disco local vive en el volumen
        // de storage que comparten app, worker y reverb.
        'disco' => 'local',
        'carpeta' => 'simulacros-respaldo',
        'constancias_conservadas' => 24,

        // Tablas que se cuentan en la base restaurada y en la viva. Sólo
        // nombres: la constancia guarda conteos, nunca filas.
        'tablas_clave' => [
            'users',
            'roles',
            'tipos_incidente',
            'vehiculos',
            'incidentes',
            'turnos',
            'posiciones_vehiculo',
            'procedimientos',
            'activity_log',
        ],

        // De las anteriores, las que una base de producción sana nunca tiene
        // vacías: si la viva tiene filas y la restaurada no, el respaldo no sirve.
        'tablas_no_vacias' => ['users', 'roles', 'tipos_incidente'],
    ],

];
```

`app/Support/Respaldos/SimulacroImposible.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Respaldos;

use RuntimeException;

/**
 * El simulacro no puede seguir. El mensaje es para quien mantiene el servidor:
 * nombra archivos y variables, nunca muestra contenido del respaldo ni secretos.
 */
final class SimulacroImposible extends RuntimeException {}
```

`app/Support/Respaldos/UltimoRespaldo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Respaldos;

use Spatie\Backup\BackupDestination\BackupDestination;

/**
 * El respaldo más nuevo que `backup:run` dejó en un disco LOCAL del servidor.
 *
 * Sólo discos de driver `local`: el simulacro corre en el mismo servidor y el
 * respaldo no se baja de ninguna parte (Ley 21.719: los datos no salen). Un
 * respaldo que sólo existe en un disco remoto no se simula; se avisa.
 */
final class UltimoRespaldo
{
    /**
     * @return array{disco: string, ruta: string, archivo: string, fecha: string, bytes: int}
     */
    public static function localizar(): array
    {
        $nombre = (string) config('backup.backup.name');

        /** @var array<int, string> $discos */
        $discos = (array) config('backup.backup.destination.disks', []);

        foreach ($discos as $disco) {
            if (config("filesystems.disks.{$disco}.driver") !== 'local') {
                continue;
            }

            $destino = BackupDestination::create($disco, $nombre);
            $respaldo = $destino->newestBackup();

            if ($respaldo === null) {
                continue;
            }

            return [
                'disco' => $disco,
                'ruta' => $destino->disk()->path($respaldo->path()),
                'archivo' => basename($respaldo->path()),
                'fecha' => $respaldo->date()->toIso8601String(),
                'bytes' => (int) $respaldo->sizeInBytes(),
            ];
        }

        throw new SimulacroImposible('No hay ningún respaldo en un disco local del servidor (BACKUP_DISKS). El simulacro sólo restaura lo que está en este servidor.');
    }
}
```

`app/Support/Respaldos/VolcadoDelRespaldo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Respaldos;

use Generator;
use ZipArchive;

/**
 * El volcado SQL que va dentro del ZIP del respaldo, leído como flujo.
 *
 * Nunca se extrae a disco: se lee por trozos y se entrega a quien lo pida (la
 * tubería del simulacro hacia la MariaDB efímera). Guarda el `ZipArchive`
 * mientras viva el flujo: si el archivo se cerrara antes, el flujo quedaría
 * apuntando a nada.
 */
final class VolcadoDelRespaldo
{
    private const TROZO_BYTES = 1_048_576;

    private ZipArchive $zip;

    /** @var resource */
    private $flujo;

    public function __construct(string $rutaDelZip, ?string $clave)
    {
        $this->zip = new ZipArchive;

        if ($this->zip->open($rutaDelZip, ZipArchive::RDONLY) !== true) {
            throw new SimulacroImposible('El respaldo no se pudo abrir como ZIP: el archivo está dañado o no es un respaldo.');
        }

        $volcados = [];

        for ($i = 0; $i < $this->zip->numFiles; $i++) {
            $nombre = (string) $this->zip->getNameIndex($i);

            if (str_starts_with($nombre, 'db-dumps/')) {
                $volcados[] = $nombre;
            }
        }

        if (count($volcados) !== 1) {
            throw new SimulacroImposible(sprintf('El respaldo trae %d volcados de base en db-dumps/; el simulacro espera exactamente uno.', count($volcados)));
        }

        if (! str_ends_with($volcados[0], '.sql')) {
            throw new SimulacroImposible('El volcado del respaldo no es un .sql plano (¿se configuró un compresor en config/backup.php?): el simulacro no sabe restaurarlo.');
        }

        if ($clave !== null && $clave !== '') {
            $this->zip->setPassword($clave);
        }

        $flujo = $this->zip->getStream($volcados[0]);

        if ($flujo === false) {
            throw new SimulacroImposible('No se pudo leer el volcado: la contraseña del respaldo (BACKUP_ARCHIVE_PASSWORD) no lo abre, o el archivo está dañado.');
        }

        $this->flujo = $flujo;
    }

    /** @return Generator<int, string> */
    public function trozos(): Generator
    {
        while (! feof($this->flujo)) {
            $trozo = fread($this->flujo, self::TROZO_BYTES);

            if ($trozo === false) {
                throw new SimulacroImposible('La lectura del volcado se cortó a mitad: el respaldo está dañado.');
            }

            if ($trozo !== '') {
                yield $trozo;
            }
        }
    }
}
```

`app/Console/Commands/VolcarUltimoRespaldo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Support\Respaldos\SimulacroImposible;
use App\Support\Respaldos\UltimoRespaldo;
use App\Support\Respaldos\VolcadoDelRespaldo;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Output\StreamOutput;

/**
 * Entrega por la salida estándar el volcado SQL del respaldo más nuevo, para
 * que `tools/respaldos/simulacro-restauracion.sh` lo restaure en una MariaDB
 * efímera y sin red del mismo servidor. Nada más lo usa.
 *
 * La contraseña del ZIP no sale de la aplicación: el ZIP se abre acá, con
 * `config('backup.backup.password')`, y sólo viaja el SQL por la tubería.
 * Se niega a escribir en una terminal: el volcado lleva la base completa y
 * no debe quedar en el historial de una consola.
 */
class VolcarUltimoRespaldo extends Command
{
    protected $signature = 'respaldos:volcar-ultimo
        {--metadatos : Sólo describe el respaldo más nuevo (archivo, fecha, tamaño) en JSON, sin abrirlo}';

    protected $description = 'Simulacro de restauración: entrega el volcado del último respaldo por una tubería (uso interno).';

    protected $hidden = true;

    public function handle(): int
    {
        try {
            $ultimo = UltimoRespaldo::localizar();

            if ($this->option('metadatos')) {
                $this->line(json_encode([
                    'archivo' => $ultimo['archivo'],
                    'fecha' => $ultimo['fecha'],
                    'bytes' => $ultimo['bytes'],
                    'disco' => $ultimo['disco'],
                ], JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));

                return self::SUCCESS;
            }

            if ($this->salidaEsTerminal()) {
                $this->aviso('El volcado lleva la base completa: sólo se entrega por una tubería hacia el simulacro, nunca a una terminal.');

                return self::FAILURE;
            }

            $clave = config('backup.backup.password');
            $volcado = new VolcadoDelRespaldo($ultimo['ruta'], is_string($clave) ? $clave : null);

            foreach ($volcado->trozos() as $trozo) {
                $this->output->write($trozo, false, OutputInterface::OUTPUT_RAW);
            }

            Log::notice('Simulacro de restauración: se entregó el volcado del respaldo '.$ultimo['archivo'].'.');

            return self::SUCCESS;
        } catch (SimulacroImposible $e) {
            $this->aviso($e->getMessage());

            return self::FAILURE;
        }
    }

    private function salidaEsTerminal(): bool
    {
        $salida = $this->output->getOutput();

        return $salida instanceof StreamOutput && stream_isatty($salida->getStream());
    }

    /** A la salida de errores: la estándar es la tubería del volcado. */
    private function aviso(string $mensaje): void
    {
        $this->output->getErrorStyle()->writeln($mensaje);
    }
}
```

Test de aceptación:

`tests/Feature/Respaldos/VolcarUltimoRespaldoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Storage;

/*
 * `respaldos:volcar-ultimo` entrega el SQL del respaldo más nuevo por una
 * tubería, para el simulacro de restauración (docs/RESPALDOS.md). El ZIP se
 * abre DENTRO de la aplicación, con su contraseña: la clave nunca viaja.
 */
const CLAVE_DE_PRUEBA_DEL_RESPALDO = 'clave-de-prueba-del-respaldo-0123456789';

beforeEach(function () {
    Storage::fake('local');
    config([
        'backup.backup.name' => 'seguridad-prueba',
        'backup.backup.destination.disks' => ['local'],
        'backup.backup.password' => CLAVE_DE_PRUEBA_DEL_RESPALDO,
    ]);
});

/** Un ZIP como el de `backup:run`: un volcado en db-dumps/, cifrado con AES-256. */
function respaldoDePrueba(string $nombre, array $entradas, ?string $clave = CLAVE_DE_PRUEBA_DEL_RESPALDO): string
{
    $relativa = 'seguridad-prueba/'.$nombre;
    Storage::disk('local')->put($relativa, '');
    $ruta = Storage::disk('local')->path($relativa);

    $zip = new ZipArchive;
    $zip->open($ruta, ZipArchive::CREATE | ZipArchive::OVERWRITE);

    foreach ($entradas as $entrada => $contenido) {
        $zip->addFromString($entrada, $contenido);

        if ($clave !== null) {
            $zip->setPassword($clave);
            $zip->setEncryptionName($entrada, ZipArchive::EM_AES_256);
        }
    }

    $zip->close();

    return $ruta;
}

it('entrega el SQL del respaldo más nuevo, descifrado con la clave de la aplicación', function () {
    respaldoDePrueba('2026-11-17-01-30-00.zip', ['db-dumps/mariadb-sistema.sql' => "-- viejo\n"]);
    respaldoDePrueba('2026-11-18-01-30-00.zip', ['db-dumps/mariadb-sistema.sql' => "CREATE TABLE t (id INT);\n-- nuevo\n"]);

    $codigo = Artisan::call('respaldos:volcar-ultimo');

    expect($codigo)->toBe(0)
        ->and(Artisan::output())->toBe("CREATE TABLE t (id INT);\n-- nuevo\n");
});

it('describe el respaldo sin abrirlo y sin mostrar la ruta del servidor', function () {
    respaldoDePrueba('2026-11-18-01-30-00.zip', ['db-dumps/mariadb-sistema.sql' => 'SELECT 1;']);

    Artisan::call('respaldos:volcar-ultimo --metadatos');
    $datos = json_decode(trim(Artisan::output()), true, flags: JSON_THROW_ON_ERROR);

    expect($datos)->toHaveKeys(['archivo', 'fecha', 'bytes', 'disco'])
        ->and($datos['archivo'])->toBe('2026-11-18-01-30-00.zip')
        ->and($datos['bytes'])->toBeGreaterThan(0)
        ->and(json_encode($datos))->not->toContain('framework/testing')
        ->and(json_encode($datos))->not->toContain('SELECT');
});

it('con una clave que no abre el ZIP falla sin entregar nada', function () {
    respaldoDePrueba('2026-11-18-01-30-00.zip', ['db-dumps/mariadb-sistema.sql' => 'SELECT 1;'], 'otra-clave-que-no-es-la-de-la-app-000');

    $codigo = Artisan::call('respaldos:volcar-ultimo');

    expect($codigo)->toBe(1)
        ->and(Artisan::output())->toContain('BACKUP_ARCHIVE_PASSWORD')
        ->and(Artisan::output())->not->toContain('SELECT 1;')
        ->and(Artisan::output())->not->toContain(CLAVE_DE_PRUEBA_DEL_RESPALDO);
});

it('falla si no hay ningún respaldo en un disco local', function () {
    expect(Artisan::call('respaldos:volcar-ultimo'))->toBe(1)
        ->and(Artisan::output())->toContain('No hay ningún respaldo');
});

it('no restaura desde un disco que no sea local', function () {
    config([
        'filesystems.disks.remoto' => ['driver' => 's3', 'bucket' => 'x', 'region' => 'x', 'key' => 'x', 'secret' => 'x'],
        'backup.backup.destination.disks' => ['remoto'],
    ]);

    expect(Artisan::call('respaldos:volcar-ultimo --metadatos'))->toBe(1)
        ->and(Artisan::output())->toContain('disco local');
});

it('exige exactamente un volcado .sql plano dentro del ZIP', function (array $entradas, string $mensaje) {
    respaldoDePrueba('2026-11-18-01-30-00.zip', $entradas);

    expect(Artisan::call('respaldos:volcar-ultimo'))->toBe(1)
        ->and(Artisan::output())->toContain($mensaje);
})->with([
    'sin volcado' => [['otra/cosa.txt' => 'x'], '0 volcados'],
    'dos volcados' => [['db-dumps/a.sql' => 'x', 'db-dumps/b.sql' => 'y'], '2 volcados'],
    'comprimido' => [['db-dumps/mariadb-sistema.sql.gz' => 'x'], 'no es un .sql plano'],
]);

it('es un comando oculto', function () {
    Artisan::call('list');

    expect(Artisan::output())->not->toContain('respaldos:volcar-ultimo');
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos/VolcarUltimoRespaldoTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos/VolcarUltimoRespaldoTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/RespaldoClaveDePlantillaTest.php tests/Unit/RespaldoConfiguradoTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 1 './vendor/bin/phpstan analyse --memory-limit=2G app/Support/Respaldos app/Console/Commands/VolcarUltimoRespaldo.php'
```

Commit: `feat(respaldos): comando oculto que entrega el volcado del último respaldo por una tubería`

## Tarea 2

**Veredicto y constancia.** Archivos nuevos: `app/Support/Respaldos/ConstanciaDeSimulacro.php`, `app/Console/Commands/RegistrarSimulacroDeRespaldo.php`, `tests/Feature/Respaldos/RegistrarSimulacroDeRespaldoTest.php`. Reglas en la descripción del diseño (punto 3). La constancia nunca guarda texto libre del informe: etapa de una lista cerrada, migraciones filtradas por formato, conteos sólo enteros, nombre del ZIP por `^[\w.-]{1,80}$`. Informe ilegible = falla en etapa «lectura». Código de salida 1 sólo si el resultado es «falla». `--tablas` imprime las tablas clave (el guion no repite la lista).

`app/Support/Respaldos/ConstanciaDeSimulacro.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Respaldos;

use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

/**
 * El veredicto de un simulacro de restauración y su constancia.
 *
 * Recibe lo que el guion leyó de la base RESTAURADA (nombres de migraciones y
 * conteos de las tablas clave) y lo compara con la base VIVA. La constancia
 * guarda conteos, nombres de tabla y de migración, fechas y el nombre del
 * archivo del respaldo: nunca una fila, un valor ni una ruta del servidor.
 */
final class ConstanciaDeSimulacro
{
    /** Las etapas en que el guion puede fallar. Lista cerrada: el texto libre no entra a la constancia. */
    public const ETAPAS = ['preparacion', 'memoria', 'disco', 'base-efimera', 'aislamiento', 'volcado', 'lectura'];

    private const MIGRACION = '/^\d{4}_\d{2}_\d{2}_\d{6}_[a-z0-9_]+$/';

    /**
     * @param  array<string, mixed>  $informe  Lo que entrega el guion (JSON ya decodificado).
     * @param  list<string>  $migracionesVivas
     * @param  array<string, int|null>  $conteosVivos
     * @return array{fecha: string, resultado: string, motivos: list<string>, respaldo: array{archivo: string|null, fecha: string|null, bytes: int|null}, migraciones: array{en_respaldo: int, en_vivo: int, faltan_en_respaldo: list<string>, sobran_en_respaldo: list<string>}, conteos: array<string, array{respaldo: int|null, vivo: int|null}>, duracion_segundos: int|null}
     */
    public static function evaluar(array $informe, array $migracionesVivas, array $conteosVivos): array
    {
        $fallas = [];
        $avisos = [];

        $etapa = $informe['etapa_fallida'] ?? null;

        if ($etapa !== null) {
            $fallas[] = in_array($etapa, self::ETAPAS, true)
                ? "El simulacro falló en la etapa «{$etapa}»."
                : 'El simulacro falló en una etapa desconocida.';
        }

        $migraciones = array_values(array_filter(
            is_array($informe['migraciones'] ?? null) ? $informe['migraciones'] : [],
            fn (mixed $m): bool => is_string($m) && preg_match(self::MIGRACION, $m) === 1,
        ));

        $faltan = array_values(array_diff($migracionesVivas, $migraciones));
        $sobran = array_values(array_diff($migraciones, $migracionesVivas));

        if ($etapa === null && $migraciones === []) {
            $fallas[] = 'La base restaurada no trae migraciones: el respaldo no tiene el esquema.';
        } elseif ($sobran !== []) {
            $fallas[] = sprintf('La base restaurada trae %d migraciones que la base viva no conoce: el respaldo no es de esta base.', count($sobran));
        }

        if ($etapa === null && $migraciones !== [] && $faltan !== []) {
            $avisos[] = sprintf('Faltan %d migraciones en el respaldo (aplicadas después de que se hizo).', count($faltan));
        }

        $conteos = [];
        $recibidos = is_array($informe['conteos'] ?? null) ? $informe['conteos'] : [];

        foreach ((array) config('respaldos.simulacro.tablas_clave', []) as $tabla) {
            $enRespaldo = $recibidos[$tabla] ?? null;
            $enRespaldo = is_int($enRespaldo) && $enRespaldo >= 0 ? $enRespaldo : null;
            $vivo = $conteosVivos[$tabla] ?? null;

            $conteos[$tabla] = ['respaldo' => $enRespaldo, 'vivo' => $vivo];

            if ($etapa !== null) {
                continue;
            }

            if ($enRespaldo === null) {
                $fallas[] = "La tabla «{$tabla}» no está en la base restaurada.";
            } elseif ($enRespaldo === 0 && ($vivo ?? 0) > 0 && in_array($tabla, (array) config('respaldos.simulacro.tablas_no_vacias', []), true)) {
                $fallas[] = "La tabla «{$tabla}» quedó vacía en la base restaurada y la viva tiene filas.";
            }
        }

        $respaldo = is_array($informe['respaldo'] ?? null) ? $informe['respaldo'] : [];

        return [
            'fecha' => now()->toIso8601String(),
            'resultado' => $fallas !== [] ? 'falla' : ($avisos !== [] ? 'aviso' : 'ok'),
            'motivos' => [...$fallas, ...$avisos],
            'respaldo' => [
                'archivo' => is_string($respaldo['archivo'] ?? null) && preg_match('/^[\w.-]{1,80}$/', $respaldo['archivo']) === 1 ? $respaldo['archivo'] : null,
                'fecha' => is_string($respaldo['fecha'] ?? null) && strlen($respaldo['fecha']) <= 40 ? $respaldo['fecha'] : null,
                'bytes' => is_int($respaldo['bytes'] ?? null) ? $respaldo['bytes'] : null,
            ],
            'migraciones' => [
                'en_respaldo' => count($migraciones),
                'en_vivo' => count($migracionesVivas),
                'faltan_en_respaldo' => $faltan,
                'sobran_en_respaldo' => $sobran,
            ],
            'conteos' => $conteos,
            'duracion_segundos' => is_int($informe['duracion_segundos'] ?? null) ? $informe['duracion_segundos'] : null,
        ];
    }

    /** @param  array<string, mixed>  $constancia */
    public static function guardar(array $constancia): string
    {
        $disco = self::disco();
        $carpeta = (string) config('respaldos.simulacro.carpeta');
        $ruta = $carpeta.'/'.now()->format('Y-m-d-His').'.json';

        $disco->put($ruta, json_encode($constancia, JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));

        $conservadas = max(1, (int) config('respaldos.simulacro.constancias_conservadas', 24));
        $todas = self::archivos();

        foreach (array_slice($todas, 0, max(0, count($todas) - $conservadas)) as $vieja) {
            $disco->delete($vieja);
        }

        return $ruta;
    }

    /** @return array<string, mixed>|null */
    public static function ultima(): ?array
    {
        $archivos = self::archivos();
        $ultima = end($archivos);

        if ($ultima === false) {
            return null;
        }

        $datos = json_decode((string) self::disco()->get($ultima), true);

        return is_array($datos) ? $datos : null;
    }

    /** @return list<string> Ordenadas de la más vieja a la más nueva (el nombre es la fecha). */
    private static function archivos(): array
    {
        $archivos = array_values(array_filter(
            self::disco()->files((string) config('respaldos.simulacro.carpeta')),
            fn (string $ruta): bool => str_ends_with($ruta, '.json'),
        ));
        sort($archivos);

        return $archivos;
    }

    private static function disco(): Filesystem
    {
        return Storage::disk((string) config('respaldos.simulacro.disco', 'local'));
    }
}
```

`app/Console/Commands/RegistrarSimulacroDeRespaldo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Support\Respaldos\ConstanciaDeSimulacro;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use JsonException;

/**
 * Cierra un simulacro de restauración: compara lo que el guion leyó de la base
 * restaurada con la base viva y deja la constancia (docs/RESPALDOS.md).
 *
 * Lo llama `tools/respaldos/simulacro-restauracion.sh` con el informe por la
 * entrada estándar (`--archivo=-`). `--tablas` imprime las tablas clave, una
 * por línea, para que el guion sepa qué contar sin repetir la lista.
 */
class RegistrarSimulacroDeRespaldo extends Command
{
    protected $signature = 'respaldos:registrar-simulacro
        {--archivo= : Informe JSON del guion; «-» lo lee de la entrada estándar}
        {--tablas : Sólo imprime las tablas clave que el guion debe contar, una por línea}';

    protected $description = 'Simulacro de restauración: compara la base restaurada con la viva y deja la constancia (uso interno).';

    protected $hidden = true;

    private const LARGO_MAXIMO_INFORME = 1_048_576;

    public function handle(): int
    {
        if ($this->option('tablas')) {
            foreach ((array) config('respaldos.simulacro.tablas_clave', []) as $tabla) {
                $this->line((string) $tabla);
            }

            return self::SUCCESS;
        }

        $archivo = (string) $this->option('archivo');

        if ($archivo === '') {
            $this->error('Falta --archivo (la ruta del informe, o «-» para leerlo de la entrada estándar).');

            return self::FAILURE;
        }

        $crudo = $archivo === '-'
            ? stream_get_contents(STDIN, self::LARGO_MAXIMO_INFORME)
            : @file_get_contents($archivo, length: self::LARGO_MAXIMO_INFORME);

        try {
            $informe = json_decode((string) $crudo, true, 8, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            $informe = null;
        }

        if (! is_array($informe)) {
            $informe = ['etapa_fallida' => 'lectura'];
        }

        $constancia = ConstanciaDeSimulacro::evaluar($informe, $this->migracionesVivas(), $this->conteosVivos());
        ConstanciaDeSimulacro::guardar($constancia);

        $this->line(sprintf(
            'Simulacro de restauración: %s. %d migraciones en el respaldo, %d tablas contadas.',
            $constancia['resultado'],
            $constancia['migraciones']['en_respaldo'],
            count($constancia['conteos']),
        ));

        foreach ($constancia['motivos'] as $motivo) {
            $this->line('- '.$motivo);
        }

        return $constancia['resultado'] === 'falla' ? self::FAILURE : self::SUCCESS;
    }

    /** @return list<string> */
    private function migracionesVivas(): array
    {
        return array_values(DB::table('migrations')->orderBy('id')->pluck('migration')->map(fn ($m): string => (string) $m)->all());
    }

    /** @return array<string, int|null> */
    private function conteosVivos(): array
    {
        $conteos = [];

        foreach ((array) config('respaldos.simulacro.tablas_clave', []) as $tabla) {
            $conteos[(string) $tabla] = Schema::hasTable((string) $tabla) ? DB::table((string) $tabla)->count() : null;
        }

        return $conteos;
    }
}
```

Test de aceptación:

`tests/Feature/Respaldos/RegistrarSimulacroDeRespaldoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Respaldos\ConstanciaDeSimulacro;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

/*
 * `respaldos:registrar-simulacro` cierra el simulacro: compara lo que el guion
 * leyó de la base RESTAURADA con la VIVA y deja una constancia con conteos,
 * nunca con datos (Ley 21.719).
 */
beforeEach(function () {
    Storage::fake('local');
    $this->freezeSecond();
});

/** El informe que arma el guion, con la base restaurada idéntica a la viva. */
function informeDeSimulacro(array $cambios = []): array
{
    $conteos = [];

    foreach (config('respaldos.simulacro.tablas_clave') as $tabla) {
        $conteos[$tabla] = DB::table($tabla)->count();
    }

    return array_replace([
        'respaldo' => ['archivo' => '2026-11-18-01-30-00.zip', 'fecha' => '2026-11-18T01:30:00-03:00', 'bytes' => 123456],
        'migraciones' => DB::table('migrations')->orderBy('id')->pluck('migration')->all(),
        'conteos' => $conteos,
        'etapa_fallida' => null,
        'duracion_segundos' => 42,
    ], $cambios);
}

function registrarSimulacro(array $informe): int
{
    $ruta = tempnam(sys_get_temp_dir(), 'informe-simulacro-');
    file_put_contents($ruta, json_encode($informe, JSON_THROW_ON_ERROR));

    try {
        return Artisan::call('respaldos:registrar-simulacro', ['--archivo' => $ruta]);
    } finally {
        @unlink($ruta);
    }
}

it('una restauración idéntica a la base viva queda en ok, con conteos y sin datos', function () {
    $persona = User::factory()->create(['name' => 'Nombre Que No Debe Salir', 'email' => 'no.debe.salir@seguridad.test']);

    expect(registrarSimulacro(informeDeSimulacro()))->toBe(0);

    $constancia = ConstanciaDeSimulacro::ultima();
    $texto = json_encode($constancia, JSON_THROW_ON_ERROR);

    expect($constancia['resultado'])->toBe('ok')
        ->and($constancia['motivos'])->toBe([])
        ->and($constancia['conteos']['users'])->toBe(['respaldo' => 1, 'vivo' => 1])
        ->and($constancia['respaldo']['archivo'])->toBe('2026-11-18-01-30-00.zip')
        ->and($texto)->not->toContain($persona->name)
        ->and($texto)->not->toContain($persona->email);
});

it('falla si la base restaurada no trae migraciones', function () {
    expect(registrarSimulacro(informeDeSimulacro(['migraciones' => []])))->toBe(1)
        ->and(ConstanciaDeSimulacro::ultima()['resultado'])->toBe('falla');
});

it('falla si la restaurada trae migraciones que la viva no conoce', function () {
    $informe = informeDeSimulacro();
    $informe['migraciones'][] = '2099_01_01_000000_de_otra_base';

    expect(registrarSimulacro($informe))->toBe(1)
        ->and(ConstanciaDeSimulacro::ultima()['migraciones']['sobran_en_respaldo'])->toBe(['2099_01_01_000000_de_otra_base']);
});

it('migraciones aplicadas después del respaldo son un aviso, no una falla', function () {
    $informe = informeDeSimulacro();
    array_pop($informe['migraciones']);

    expect(registrarSimulacro($informe))->toBe(0)
        ->and(ConstanciaDeSimulacro::ultima()['resultado'])->toBe('aviso');
});

it('falla si falta una tabla clave o si una que no puede estar vacía quedó vacía', function () {
    User::factory()->create();
    $informe = informeDeSimulacro();
    $informe['conteos']['incidentes'] = null;
    $informe['conteos']['users'] = 0;

    expect(registrarSimulacro($informe))->toBe(1);

    $motivos = implode("\n", ConstanciaDeSimulacro::ultima()['motivos']);

    expect($motivos)->toContain('«incidentes» no está')
        ->and($motivos)->toContain('«users» quedó vacía');
});

it('una etapa fallida del guion queda como falla con su nombre, y un texto libre no entra', function () {
    expect(registrarSimulacro(informeDeSimulacro(['etapa_fallida' => 'volcado'])))->toBe(1)
        ->and(ConstanciaDeSimulacro::ultima()['motivos'])->toBe(['El simulacro falló en la etapa «volcado».']);

    $this->travel(1)->seconds();
    registrarSimulacro(informeDeSimulacro(['etapa_fallida' => 'RUT 12.345.678-5']));

    expect(json_encode(ConstanciaDeSimulacro::ultima()))->not->toContain('12.345.678');
});

it('un informe ilegible queda como falla de lectura', function () {
    $ruta = tempnam(sys_get_temp_dir(), 'informe-simulacro-');
    file_put_contents($ruta, 'esto no es JSON');

    expect(Artisan::call('respaldos:registrar-simulacro', ['--archivo' => $ruta]))->toBe(1)
        ->and(ConstanciaDeSimulacro::ultima()['motivos'])->toBe(['El simulacro falló en la etapa «lectura».']);

    @unlink($ruta);
});

it('conserva sólo las últimas constancias', function () {
    config(['respaldos.simulacro.constancias_conservadas' => 2]);

    foreach (range(1, 4) as $_) {
        registrarSimulacro(informeDeSimulacro());
        $this->travel(1)->days();
    }

    expect(Storage::disk('local')->files('simulacros-respaldo'))->toHaveCount(2);
});

it('--tablas imprime la lista de tablas clave para el guion', function () {
    Artisan::call('respaldos:registrar-simulacro --tablas');

    expect(array_values(array_filter(explode("\n", trim(Artisan::output())))))
        ->toBe(config('respaldos.simulacro.tablas_clave'));
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos/RegistrarSimulacroDeRespaldoTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 2 './vendor/bin/phpstan analyse --memory-limit=2G app/Support/Respaldos app/Console/Commands/RegistrarSimulacroDeRespaldo.php'
```

Commit: `feat(respaldos): veredicto del simulacro de restauración con constancia de conteos`

## Tarea 3

**La alerta.** `app/Support/Salud/SimulacroDeRespaldoCheck.php` (nuevo) y su registro en `AppServiceProvider::comprobacionesDeSalud()` justo después de `DestinatarioDeAlertasCheck::new()->label(...)` (línea 1085), con un comentario de una línea como los vecinos:

```
            // Que el respaldo se pueda RESTAURAR, no sólo que exista (docs/RESPALDOS.md).
            SimulacroDeRespaldoCheck::new()->label('Simulacro de restauración del respaldo'),
```

(y su `use App\Support\Salud\SimulacroDeRespaldoCheck;`). Los mensajes no llevan conteos, tablas ni nombre del ZIP.

`app/Support/Salud/SimulacroDeRespaldoCheck.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use App\Support\Respaldos\ConstanciaDeSimulacro;
use Carbon\CarbonImmutable;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;
use Throwable;

/**
 * ¿El último simulacro de restauración del respaldo salió bien, y es reciente?
 *
 * Lee la constancia más nueva (docs/RESPALDOS.md). Falla si el último
 * simulacro falló; avisa si nunca se hizo, si es más viejo que el plazo o si
 * salió con observaciones. Por esta revisión pasa la alerta: el avisador de
 * las alertas técnicas manda el correo, como con cualquier otra revisión.
 *
 * Nunca muestra conteos ni nombres de archivo: sólo el estado y la antigüedad.
 */
class SimulacroDeRespaldoCheck extends Check
{
    public function run(): Result
    {
        $resultado = Result::make();

        // `ok` y no `skipped`: spatie trata `skipped` como falla (VisionCheck).
        if (! (bool) config('respaldos.simulacro.vigilar')) {
            return $resultado->shortSummary('sin vigilar')->ok();
        }

        try {
            $ultima = ConstanciaDeSimulacro::ultima();
        } catch (Throwable) {
            return $resultado->shortSummary('ilegible')
                ->failed('No se pudo leer la constancia del último simulacro de restauración.');
        }

        if ($ultima === null) {
            return $resultado->shortSummary('nunca se ha hecho')
                ->warning('Nunca se ha comprobado que el respaldo se pueda restaurar: falta el primer simulacro.');
        }

        try {
            $fecha = CarbonImmutable::parse((string) ($ultima['fecha'] ?? ''));
        } catch (Throwable) {
            return $resultado->shortSummary('ilegible')
                ->failed('La constancia del último simulacro de restauración no tiene una fecha válida.');
        }

        $dias = (int) $fecha->diffInDays(now(), true);
        $plazo = (int) config('respaldos.simulacro.dias_maximos', 35);

        if (($ultima['resultado'] ?? null) === 'falla') {
            return $resultado->shortSummary("falló hace {$dias} días")
                ->failed('El último simulacro de restauración del respaldo falló: el respaldo podría no servir el día que haga falta.');
        }

        if ($dias > $plazo) {
            return $resultado->shortSummary("hace {$dias} días")
                ->warning("El último simulacro de restauración tiene {$dias} días (el plazo es {$plazo}).");
        }

        if (($ultima['resultado'] ?? null) === 'aviso') {
            return $resultado->shortSummary("con observaciones, hace {$dias} días")
                ->warning('El último simulacro de restauración salió con observaciones: revisar la constancia.');
        }

        return $resultado->shortSummary("ok, hace {$dias} días")->ok();
    }
}
```

Test de aceptación:

`tests/Feature/Respaldos/SimulacroDeRespaldoCheckTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Respaldos\ConstanciaDeSimulacro;
use App\Support\Salud\SimulacroDeRespaldoCheck;
use Carbon\CarbonImmutable;
use Illuminate\Support\Facades\Storage;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

/*
 * La alerta del simulacro de restauración pasa por Spatie Health: el avisador
 * de las alertas técnicas manda el correo como con cualquier otra revisión
 * (docs/ALERTAS-TECNICAS.md).
 */
beforeEach(function () {
    Storage::fake('local');
    $this->travelTo(CarbonImmutable::parse('2026-12-01 09:00:00'));
    config(['respaldos.simulacro.vigilar' => true, 'respaldos.simulacro.dias_maximos' => 35]);
});

function constanciaDeSimulacro(string $resultado, string $hace): void
{
    Storage::disk('local')->put(
        'simulacros-respaldo/'.CarbonImmutable::parse($hace)->format('Y-m-d-His').'.json',
        json_encode(['fecha' => CarbonImmutable::parse($hace)->toIso8601String(), 'resultado' => $resultado, 'motivos' => []]),
    );
}

it('está registrada en las revisiones de salud', function () {
    expect(Health::registeredChecks()->map(fn ($check) => $check::class))->toContain(SimulacroDeRespaldoCheck::class);
});

it('sin vigilancia encendida queda en ok y no lee nada', function () {
    config(['respaldos.simulacro.vigilar' => false]);

    $resultado = SimulacroDeRespaldoCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('sin vigilar');
});

it('avisa si nunca se ha hecho un simulacro', function () {
    $resultado = SimulacroDeRespaldoCheck::new()->run();

    expect($resultado->status)->toBe(Status::warning())
        ->and($resultado->getShortSummary())->toBe('nunca se ha hecho');
});

it('un simulacro reciente y sano queda en ok', function () {
    constanciaDeSimulacro('ok', '2026-11-20 03:30:00');

    $resultado = SimulacroDeRespaldoCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('ok, hace 11 días');
});

it('el último simulacro fallido es una falla, aunque uno anterior haya salido bien', function () {
    constanciaDeSimulacro('ok', '2026-10-20 03:30:00');
    constanciaDeSimulacro('falla', '2026-11-20 03:30:00');

    expect(SimulacroDeRespaldoCheck::new()->run()->status)->toBe(Status::failed());
});

it('un simulacro más viejo que el plazo es un aviso', function () {
    constanciaDeSimulacro('ok', '2026-10-20 03:30:00');

    $resultado = SimulacroDeRespaldoCheck::new()->run();

    expect($resultado->status)->toBe(Status::warning())
        ->and($resultado->getShortSummary())->toBe('hace 42 días');
});

it('un simulacro con observaciones es un aviso', function () {
    constanciaDeSimulacro('aviso', '2026-11-20 03:30:00');

    expect(SimulacroDeRespaldoCheck::new()->run()->status)->toBe(Status::warning());
});

it('el mensaje nunca lleva conteos ni el nombre del respaldo', function () {
    ConstanciaDeSimulacro::guardar([
        'fecha' => now()->subDay()->toIso8601String(), 'resultado' => 'falla', 'motivos' => ['La tabla «users» quedó vacía'],
        'respaldo' => ['archivo' => '2026-11-30-01-30-00.zip'], 'conteos' => ['users' => ['respaldo' => 0, 'vivo' => 7]],
    ]);

    $resultado = SimulacroDeRespaldoCheck::new()->run();

    expect($resultado->getNotificationMessage().$resultado->getShortSummary())
        ->not->toContain('2026-11-30-01-30-00.zip')
        ->not->toContain('users');
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos/SimulacroDeRespaldoCheckTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Respaldos tests/Feature/SaludComprobadaTest.php tests/Feature/SaludDelSistemaTest.php tests/Feature/EndpointDeSaludTest.php tests/Feature/AlertasTecnicas'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 3 './vendor/bin/phpstan analyse --memory-limit=2G app/Support/Salud/SimulacroDeRespaldoCheck.php app/Providers/AppServiceProvider.php'
```

Commit: `feat(respaldos): revisión de salud que alerta si el simulacro de restauración falla o vence`

## Tarea 4

**El guion del servidor**: `tools/respaldos/simulacro-restauracion.sh` (ejecutable). Etapas `preparacion → memoria → disco → base-efimera → aislamiento → volcado → lectura`; ante cualquier falla destruye la efímera y registra la etapa (si el worker contesta); sin `.env`/`docker-compose.prod.yml` o como root sale con 2 sin llamar a Docker; nunca lee el `.env`; del servicio `db` sólo `docker inspect -f {{.Image}}`; la efímera sin `-p`, `-v` ni `--env-file`; nombres de tabla validados `^[a-z_]+$` y de migración por formato antes de armar el JSON; `REGISTRADO` se marca fuera de la tubería (en una tubería la función corre en un subshell). Mínimos por variable: `SIMULACRO_MIN_GB` (2) y `SIMULACRO_MIN_DISCO_GB` (5; además pide 10× el tamaño del ZIP).

`tools/respaldos/simulacro-restauracion.sh`:

```bash
#!/usr/bin/env bash
# Simulacro de restauración del respaldo (docs/RESPALDOS.md).
#
# Corre EN EL SERVIDOR de producción, como el usuario de la isla, desde el
# checkout del repo (el mismo directorio del `.env` y de los docker-compose).
# Restaura el respaldo más nuevo en una MariaDB EFÍMERA y SIN RED, cuenta
# migraciones y tablas clave, registra la constancia en la aplicación y la
# destruye. Nunca toca la base de producción: del servicio `db` sólo lee qué
# imagen usa, para restaurar con la misma versión de MariaDB.
#
# Los datos no salen del servidor (Ley 21.719): el ZIP lo abre la aplicación
# con su contraseña y el SQL viaja por una tubería del worker a la base
# efímera. En disco del host no queda nada en claro salvo el directorio de
# datos de la base efímera, que se borra con ella (`docker rm -v`). La
# constancia lleva conteos, nunca filas.
#
# Este guion no lee el `.env`: sólo comprueba que exista, porque `docker
# compose --env-file .env` lo necesita para hablar con el worker.
set -euo pipefail

RAIZ="$(cd "$(dirname "$0")/../.." && pwd)"
cd "$RAIZ"

COMPOSE=(docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml)
BD="simulacro-respaldo-$(date +%Y%m%d%H%M%S)-$$"
ETIQUETA="cl.graneros.seguridad.simulacro-respaldo"
MIN_MEMORIA_GB="${SIMULACRO_MIN_GB:-2}"
MIN_DISCO_GB="${SIMULACRO_MIN_DISCO_GB:-5}"
INICIO="$(date +%s)"
ETAPA=preparacion
REGISTRADO=0
CREADA=0

artisan() {
  "${COMPOSE[@]}" exec -T --user www-data worker php artisan "$@"
}

# Ojo: en una tubería corre en un subshell; REGISTRADO se marca antes, afuera.
registrar() {
  artisan respaldos:registrar-simulacro --archivo=-
}

limpiar() {
  local codigo=$?
  if [ "$CREADA" = 1 ]; then docker rm -f -v "$BD" >/dev/null 2>&1 || true; fi
  if [ "$codigo" -ne 0 ] && [ "$REGISTRADO" = 0 ]; then
    echo "El simulacro falló en la etapa «${ETAPA}»." >&2
    printf '{"etapa_fallida":"%s","duracion_segundos":%d}' "$ETAPA" "$(( $(date +%s) - INICIO ))" \
      | registrar >/dev/null 2>&1 \
      || echo "Tampoco se pudo registrar la falla en la aplicación: la revisión de salud lo verá como simulacro vencido." >&2
  fi
  exit "$codigo"
}
trap limpiar EXIT

# --- Guardas, antes de crear nada -------------------------------------------
if [ ! -f .env ] || [ ! -f docker-compose.prod.yml ]; then
  echo "Corre desde el checkout de producción (el directorio con .env y docker-compose.prod.yml)." >&2
  REGISTRADO=1; exit 2
fi
if [ "$(id -u)" = 0 ]; then
  echo "No como root: corre como el usuario de la isla, el dueño del Docker sin root." >&2
  REGISTRADO=1; exit 2
fi

ETAPA=memoria
libre="$(awk '/MemAvailable/ {print int($2/1048576)}' /proc/meminfo)"
[ "$libre" -ge "$MIN_MEMORIA_GB" ] || { echo "Sólo ${libre} GB de memoria disponibles (mínimo ${MIN_MEMORIA_GB})." >&2; exit 1; }

ETAPA=preparacion
[ -n "$("${COMPOSE[@]}" ps -q worker)" ] || { echo "El worker no está arriba." >&2; REGISTRADO=1; exit 1; }
DB_PRODUCCION="$("${COMPOSE[@]}" ps -q db)"
[ -n "$DB_PRODUCCION" ] || { echo "No se encontró el contenedor de la base." >&2; exit 1; }
IMAGEN="$(docker inspect -f '{{.Image}}' "$DB_PRODUCCION")"
META="$(artisan respaldos:volcar-ultimo --metadatos)"
BYTES="$(printf '%s' "$META" | grep -o '"bytes":[0-9]*' | cut -d: -f2)"
[ -n "$BYTES" ] || { echo "No se pudo describir el último respaldo." >&2; exit 1; }

ETAPA=disco
RAIZ_DOCKER="$(docker info -f '{{.DockerRootDir}}')"
libre_kb="$(df -Pk "$RAIZ_DOCKER" | awk 'NR==2 {print $4}')"
necesario_kb=$(( BYTES * 10 / 1024 ))
minimo_kb=$(( MIN_DISCO_GB * 1048576 ))
[ "$necesario_kb" -ge "$minimo_kb" ] || necesario_kb="$minimo_kb"
[ "$libre_kb" -ge "$necesario_kb" ] || { echo "Poco disco libre para restaurar (${libre_kb} KB, se piden ${necesario_kb} KB)." >&2; exit 1; }

# --- La base efímera: sin red, con la misma imagen que producción -----------
ETAPA=base-efimera
docker run -d --name "$BD" --label "${ETIQUETA}=1" --network none \
  --memory 1g --memory-swap 1g \
  -e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 -e MARIADB_DATABASE=simulacro \
  "$IMAGEN" >/dev/null
CREADA=1
lista=0
for _ in $(seq 1 120); do
  if docker exec "$BD" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; then lista=1; break; fi
  sleep 1
done
[ "$lista" = 1 ] || { echo "La base efímera no arrancó." >&2; exit 1; }

ETAPA=aislamiento
[ "$(docker inspect -f '{{.HostConfig.NetworkMode}}' "$BD")" = none ] || { echo "La base efímera quedó con red: se aborta antes de cargar datos." >&2; exit 1; }

# --- Restaurar ----------------------------------------------------------------
ETAPA=volcado
artisan respaldos:volcar-ultimo | docker exec -i "$BD" mariadb -uroot simulacro

# --- Leer: nombres de migraciones y conteos, nada más ------------------------
ETAPA=lectura
migraciones=""
while IFS= read -r m; do
  [[ "$m" =~ ^[0-9]{4}_[0-9]{2}_[0-9]{2}_[0-9]{6}_[a-z0-9_]+$ ]] || continue
  migraciones+="${migraciones:+,}\"$m\""
done < <(docker exec "$BD" mariadb -uroot -N -B simulacro -e 'SELECT migration FROM migrations ORDER BY id' 2>/dev/null || true)

conteos=""
while IFS= read -r t; do
  t="${t%$'\r'}"
  [[ "$t" =~ ^[a-z_]+$ ]] || continue
  if n="$(docker exec "$BD" mariadb -uroot -N -B simulacro -e "SELECT COUNT(*) FROM \`$t\`" 2>/dev/null)" && [[ "$n" =~ ^[0-9]+$ ]]; then
    conteos+="${conteos:+,}\"$t\":$n"
  else
    conteos+="${conteos:+,}\"$t\":null"
  fi
done < <(artisan respaldos:registrar-simulacro --tablas)

docker rm -f -v "$BD" >/dev/null 2>&1 && CREADA=0

# Desde acá el resultado lo decide la aplicación: si dice «falla», el guion
# sale con 1 y no se registra una segunda constancia.
REGISTRADO=1
printf '{"respaldo":%s,"migraciones":[%s],"conteos":{%s},"etapa_fallida":null,"duracion_segundos":%d}' \
  "$META" "$migraciones" "$conteos" "$(( $(date +%s) - INICIO ))" | registrar
```

Test de aceptación (un `docker` falso en el PATH):

`tests/js/simulacro-restauracion.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { spawnSync } from 'node:child_process';
import { chmodSync, copyFileSync, existsSync, mkdirSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

/*
 * El guion del simulacro de restauración (tools/respaldos/simulacro-restauracion.sh)
 * se prueba con un `docker` falso en el PATH: anota cada llamada y contesta lo
 * que contestaría el servidor. Lo que se fija: la base efímera nace SIN RED,
 * siempre se destruye, nunca se toca la base de producción y cada falla queda
 * registrada con su etapa.
 */
const GUION = new URL('../../tools/respaldos/simulacro-restauracion.sh', import.meta.url).pathname;
const BD_PRODUCCION = 'id-de-la-base-de-produccion';

const DOCKER_FALSO = `#!/usr/bin/env bash
printf '%s\\n' "$*" >> "$LLAMADAS"
falla() { [ "\${FALLAR_EN:-}" = "$1" ]; }
case "$*" in
  *"ps -q worker"*) echo id-del-worker ;;
  *"ps -q db"*) echo ${BD_PRODUCCION} ;;
  "inspect -f {{.Image}} ${BD_PRODUCCION}") echo sha256:imagen-de-produccion ;;
  *"respaldos:volcar-ultimo --metadatos"*) echo '{"archivo":"2026-11-18-01-30-00.zip","fecha":"2026-11-18T01:30:00-03:00","bytes":1000,"disco":"local"}' ;;
  *"respaldos:volcar-ultimo"*) falla volcado && exit 1; echo 'CREATE TABLE users (id INT);' ;;
  *"respaldos:registrar-simulacro --tablas"*) printf 'users\\nroles\\n' ;;
  *"respaldos:registrar-simulacro --archivo=-"*) cat > "$INFORME"; exit "\${CODIGO_REGISTRO:-0}" ;;
  "info -f {{.DockerRootDir}}") echo /tmp ;;
  "run -d "*) falla base-efimera && exit 1; echo id-efimera ;;
  "inspect -f {{.HostConfig.NetworkMode}} "*) echo "\${RED_EFIMERA:-none}" ;;
  "exec -i "*) cat > /dev/null ;;
  *"SELECT migration"*) echo 2026_01_01_000000_crear_users ;;
  *"COUNT(*)"*) echo 3 ;;
  *) exit 0 ;;
esac
`;

function correr({ conEnv = true, entorno = {} } = {}) {
    const raiz = mkdtempSync(join(tmpdir(), 'simulacro-'));
    const bin = join(raiz, 'bin');
    mkdirSync(join(raiz, 'tools/respaldos'), { recursive: true });
    mkdirSync(bin);
    copyFileSync(GUION, join(raiz, 'tools/respaldos/simulacro-restauracion.sh'));
    writeFileSync(join(raiz, 'docker-compose.prod.yml'), '');
    if (conEnv) {
        writeFileSync(join(raiz, '.env'), '');
    }
    writeFileSync(join(bin, 'docker'), DOCKER_FALSO);
    chmodSync(join(bin, 'docker'), 0o755);

    const llamadas = join(raiz, 'llamadas.txt');
    const informe = join(raiz, 'informe.json');
    writeFileSync(llamadas, '');

    const r = spawnSync('bash', [join(raiz, 'tools/respaldos/simulacro-restauracion.sh')], {
        encoding: 'utf8',
        env: {
            PATH: `${bin}:${process.env.PATH}`,
            LLAMADAS: llamadas,
            INFORME: informe,
            SIMULACRO_MIN_GB: '0',
            SIMULACRO_MIN_DISCO_GB: '0',
            ...entorno,
        },
    });

    const resultado = {
        codigo: r.status,
        stderr: r.stderr,
        llamadas: readFileSync(llamadas, 'utf8').trim().split('\n').filter(Boolean),
        informe: existsSync(informe) ? JSON.parse(readFileSync(informe, 'utf8')) : null,
    };
    rmSync(raiz, { recursive: true, force: true });

    return resultado;
}

test('restaura en una base sin red, cuenta, registra y la destruye', () => {
    const r = correr();

    assert.equal(r.codigo, 0, r.stderr);
    const creacion = r.llamadas.find((l) => l.startsWith('run -d '));
    assert.match(creacion, /--network none/);
    assert.match(creacion, /sha256:imagen-de-produccion$/);
    assert.doesNotMatch(creacion, /(^| )(-p|--publish|-v|--volume|--env-file)( |$)/);
    assert.ok(r.llamadas.some((l) => /^rm -f -v simulacro-respaldo-/.test(l)), 'no destruyó la base efímera');
    assert.deepEqual(r.informe.migraciones, ['2026_01_01_000000_crear_users']);
    assert.deepEqual(r.informe.conteos, { users: 3, roles: 3 });
    assert.equal(r.informe.respaldo.archivo, '2026-11-18-01-30-00.zip');
    assert.equal(r.informe.etapa_fallida, null);
});

test('de la base de producción sólo lee qué imagen usa', () => {
    const r = correr();

    const conProduccion = r.llamadas.filter((l) => l.includes(BD_PRODUCCION));
    assert.deepEqual(conProduccion, [`inspect -f {{.Image}} ${BD_PRODUCCION}`]);
    assert.ok(!r.llamadas.some((l) => / exec .* db /.test(` ${l} `)), 'ejecutó algo en el servicio db');
});

test('si el volcado falla, destruye la base y registra la etapa', () => {
    const r = correr({ entorno: { FALLAR_EN: 'volcado' } });

    assert.notEqual(r.codigo, 0);
    assert.ok(r.llamadas.some((l) => /^rm -f -v simulacro-respaldo-/.test(l)));
    assert.equal(r.informe.etapa_fallida, 'volcado');
});

test('si la base efímera quedara con red, aborta antes de cargar datos', () => {
    const r = correr({ entorno: { RED_EFIMERA: 'bridge' } });

    assert.notEqual(r.codigo, 0);
    assert.ok(!r.llamadas.some((l) => l.includes('respaldos:volcar-ultimo') && !l.includes('--metadatos')), 'cargó datos en una base con red');
    assert.equal(r.informe.etapa_fallida, 'aislamiento');
    assert.ok(r.llamadas.some((l) => /^rm -f -v simulacro-respaldo-/.test(l)));
});

test('si la aplicación declara la restauración fallida, sale con error y no registra dos veces', () => {
    const r = correr({ entorno: { CODIGO_REGISTRO: '1' } });

    assert.notEqual(r.codigo, 0);
    assert.equal(r.llamadas.filter((l) => l.includes('--archivo=-')).length, 1);
});

test('sin .env (fuera del checkout de producción) no llama a docker', () => {
    const r = correr({ conEnv: false });

    assert.equal(r.codigo, 2);
    assert.deepEqual(r.llamadas, []);
});

test('el guion nunca lee el .env ni imprime variables', () => {
    const texto = readFileSync(GUION, 'utf8');

    assert.doesNotMatch(texto, /(source|\.|cat|grep|sed|awk|head|tail|less)\s+(\S*\/)?\.env\b/);
    assert.doesNotMatch(texto, /\bprint(env)\b|\bset -x\b|^\s*env\s/m);
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 4 --rojo 'node --test tests/js/simulacro-restauracion.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 4 'node --test tests/js/simulacro-restauracion.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 4 'shellcheck tools/respaldos/simulacro-restauracion.sh && test -x tools/respaldos/simulacro-restauracion.sh'
```

Commit: `feat(respaldos): guion que restaura el último respaldo en una base efímera sin red y la destruye`

## Tarea 5

**Programación y documentación.**

- `deploy/simulacro-respaldo/simulacro-respaldo.service` y `.timer` (nuevos):

`deploy/simulacro-respaldo/simulacro-respaldo.service`:

```ini
# Simulacro de restauración del respaldo (docs/RESPALDOS.md).
# Unidad de USUARIO del dueño de la isla (Docker sin root):
#   ~/.config/systemd/user/simulacro-respaldo.service
# Sin secretos: el guion no lee el .env y la contraseña del respaldo no sale
# de la aplicación.
[Unit]
Description=Simulacro de restauración del respaldo de seguridad-graneros

[Service]
Type=oneshot
WorkingDirectory=/srv/app-seguridad/repo
Environment=DOCKER_HOST=unix://%t/docker.sock
ExecStart=/srv/app-seguridad/repo/tools/respaldos/simulacro-restauracion.sh
TimeoutStartSec=2h
Nice=10
IOSchedulingClass=idle
```

`deploy/simulacro-respaldo/simulacro-respaldo.timer`:

```ini
# Una vez al mes, el día 1 a las 04:00: después del respaldo de la 01:30 y
# antes del vigilante de las 08:30. Persistent: si el servidor estaba apagado,
# corre al volver.
[Unit]
Description=Simulacro mensual de restauración del respaldo de seguridad-graneros

[Timer]
OnCalendar=*-*-01 04:00:00
RandomizedDelaySec=20m
Persistent=true

[Install]
WantedBy=timers.target
```

- Test `tests/js/simulacro-respaldo-unidades.test.js` (nuevo):

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';

const unidad = (nombre) => readFileSync(new URL(`../../deploy/simulacro-respaldo/${nombre}`, import.meta.url), 'utf8');

test('el temporizador es mensual, persistente y después del respaldo de la 01:30', () => {
    const t = unidad('simulacro-respaldo.timer');
    assert.match(t, /^OnCalendar=\*-\*-01 04:00:00$/m);
    assert.match(t, /^Persistent=true$/m);
    assert.match(t, /^WantedBy=timers\.target$/m);
});

test('el servicio corre el guion del repo, sin secretos ni variables de la app', () => {
    const s = unidad('simulacro-respaldo.service');
    assert.match(s, /^Type=oneshot$/m);
    assert.match(s, /^ExecStart=\/srv\/app-seguridad\/repo\/tools\/respaldos\/simulacro-restauracion\.sh$/m);
    assert.match(s, /^WorkingDirectory=\/srv\/app-seguridad\/repo$/m);
    const variables = s.match(/^Environment=.*$/gm) ?? [];
    assert.deepEqual(variables, ['Environment=DOCKER_HOST=unix://%t/docker.sock']);
    const directivas = s.split('\n').filter((linea) => !linea.startsWith('#')).join('\n');
    assert.doesNotMatch(directivas, /PASSWORD|TOKEN|SECRET|KEY=|EnvironmentFile/i);
});
```

- `docs/RESPALDOS.md` (nuevo): qué hace el simulacro y qué no; diagrama en texto de la tubería (worker → base efímera sin red); qué queda en la constancia y dónde (`storage/app/private/simulacros-respaldo/`, 24 últimas, sólo conteos); cómo leerla (`docker compose … exec -T --user www-data app sh -c 'ls -t storage/app/private/simulacros-respaldo | head -1'` y luego leer ese archivo); **instalación en producción** (los pasos «EN PRODUCCIÓN» de abajo, marcados como tales); correr uno a mano; qué hacer si falla cada etapa; requisitos (2 GB de memoria libre, disco ≥ 10× el ZIP y ≥ 5 GB); Ley 21.719 (los datos no salen del servidor; nada se baja al Xeon; el SQL en claro sólo en la tubería y en el volumen anónimo de la efímera, que se borra; el borrado no es seguro a nivel de bloque, igual que el de cualquier archivo del disco); y que el procedimiento manual de `docs/DESPLIEGUE-POST-MAIN.md:323-341` queda reemplazado (agregar allí una línea que lo diga y apunte a `docs/RESPALDOS.md`, sin borrarlo).
- `docs/ALERTAS-TECNICAS.md`: fila nueva en la tabla «Qué se revisa» (después de `DestinatarioDeAlertas`, línea 15): `SimulacroDeRespaldo` | la constancia más nueva del simulacro | nunca se hizo, más de 35 días u observaciones | el último simulacro falló. Y en «Variables (sólo nombres)», opcionales: `RESPALDO_SIMULACRO_VIGILAR`, `RESPALDO_SIMULACRO_DIAS_MAXIMOS`.
- `docs/DESPLIEGUE.md`, en «Operación diaria» (línea ~1715), una línea: simulacro de restauración mensual (temporizador de usuario, `docs/RESPALDOS.md`).
- `CHANGELOG.md`, `[Sin publicar]` → `Agregado`: «**Simulacro mensual de restauración del respaldo.** …» (qué hace, que no toca la base de producción ni saca datos del servidor, la revisión «Simulacro de restauración del respaldo» en «Salud del sistema»). «**Al desplegar:** no hay migraciones. Nace sin vigilar: instalar el temporizador del usuario de la isla y correr el primer simulacro a mano (`docs/RESPALDOS.md`), y recién entonces `RESPALDO_SIMULACRO_VIGILAR=true` en `secretos-graneros`.»

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 5 --rojo 'node --test tests/js/simulacro-respaldo-unidades.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 5 'node --test tests/js/simulacro-respaldo-unidades.test.js tests/js/simulacro-restauracion.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 5 'systemd-analyze calendar "*-*-01 04:00:00" >/dev/null'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos 5 'grep -q "RESPALDO_SIMULACRO_VIGILAR" CHANGELOG.md && grep -q "SimulacroDeRespaldo" docs/ALERTAS-TECNICAS.md && grep -q "docs/RESPALDOS.md" docs/DESPLIEGUE.md && grep -q "docs/RESPALDOS.md" docs/DESPLIEGUE-POST-MAIN.md && grep -q "EN PRODUCCIÓN" docs/RESPALDOS.md && /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Commit: `docs(respaldos): temporizador mensual del simulacro y runbook de restauración`

## Tarea final

Cada comando con `bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final '<cmd>'`:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final 'npm run test:js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final 'npx tsc --noEmit'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final './vendor/bin/pint --test'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final 'red-team-fuzzer .'
bash "$S/verificar.sh" operacion-carga-y-respaldos-respaldos final 'universal-pattern-detector --with-semgrep .'
```

No toca UI pública ni de consola: no hay specs de Playwright afectados.

## Pasos EN PRODUCCIÓN (los hace el arquitecto, con autorización; ninguno es del constructor)

1. Desplegar por el flujo normal (merge a `main`; no hay migraciones, `APLICAR_MIGRACIONES` no aplica). Nada cambia en la operación: la revisión nace «sin vigilar».
2. En el VPS, como `app-seguridad`, en `/srv/app-seguridad/repo`: `free -g` (≥ 2 GB disponibles) y `docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml exec -T --user www-data worker php artisan respaldos:volcar-ultimo --metadatos` — debe mostrar un ZIP de esta madrugada en el disco `local`. Si dice que no hay respaldo en un disco local, **detenerse**: o `BACKUP_DISKS` no incluye `local` o el respaldo no corre (revisar `schedule-monitor:list`); no se lee ni imprime el `.env` para averiguarlo, se pregunta a la tarea programada.
3. Primer simulacro a mano: `tools/respaldos/simulacro-restauracion.sh`. Imprime una línea (`ok`/`aviso`/`falla` y conteos agregados) y, si hay, los motivos. Revisar que no quedó ningún contenedor: `docker ps -a --filter label=cl.graneros.seguridad.simulacro-respaldo`.
4. Instalar el temporizador: copiar `deploy/simulacro-respaldo/simulacro-respaldo.{service,timer}` a `~/.config/systemd/user/`, `systemctl --user daemon-reload`, `systemctl --user enable --now simulacro-respaldo.timer`, `systemctl --user list-timers simulacro-respaldo.timer`.
5. Con un primer simulacro en ok/aviso: `RESPALDO_SIMULACRO_VIGILAR=true` en `secretos-graneros` y redesplegar (o el próximo despliegue). Confirmar la fila en «Salud del sistema».

Credenciales y accesos: el guion no necesita ninguna credencial propia. La contraseña del ZIP (`BACKUP_ARCHIVE_PASSWORD`) la usa la aplicación dentro del worker; la base efímera no tiene red ni contraseña; el acceso es el del usuario de la isla a su Docker sin root. Nadie lee ni imprime el `.env`.

## Fuera de alcance

- Restaurar los volcados del despliegue (`respaldos/seguridad-graneros-<fecha>.sql` en `RUTA_DESPLIEGUE`, `docs/DESPLIEGUE.md:252-266`): son otro respaldo, en claro en el host; se puede sumar después como segunda fuente.
- Respaldos en discos remotos (`BACKUP_DISKS` con un disco que no sea `local`): por diseño no se bajan.
- Restaurar archivos (`storage/`, fotos y audios): `backup:run` corre con `--only-db`.
- Canal de mensajería de las alertas (Telegram u otro) y el destinatario de correo `HEALTH_TO_ADDRESS`: decisiones pendientes de César (`docs/ALERTAS-TECNICAS.md:47-75`).
- Medir tiempos de recuperación (RTO) o hacer un ensayo de recuperación completo con la app levantada sobre la base restaurada.
- Cambiar la retención de respaldos (37 días, `docs/privacidad/decisiones-del-municipio.md`).

PLAN_LISTO
