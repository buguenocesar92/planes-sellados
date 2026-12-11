## Diagnóstico

El punto de partida de esta corrección es `5e68f475d34fe6e96971dd42d769ec7a3bf96bd5`. Las seis tareas originales tienen código en la rama y la entrada de cierre ya existe en `CHANGELOG.md:8–10`. Conserva el trabajo entregado y aplica los cambios de este plan sobre ese código. El presupuesto de 20 KB se mide sobre el diff de esta corrección, desde `5e68f475`; la base histórica del carril sigue siendo `a62d497a`.

- `composer.json:15,22,43` declara PHP `^8.4`, Laravel `^13.0` y Pest `^4.7`. `composer show --direct` confirmó Laravel `13.42.0`, Pest `4.7.8`, Collision `8.9.5` y `hefesto/laravel-shared` `0.1.0` en este worktree. El CLI local es PHP `8.4.28` y el CI configura PHP `8.5` en `.github/workflows/ci.yml:87–92`.
- `presets/modulos/mantenciones/src/MantencionesServiceProvider.php:19` registra la configuración. Las máquinas declarativas, el dominio, las diez migraciones y el importador puro ya están implementados. `Calendario::esInstanteIso()` y las correcciones de fechas de `0315cfa8` forman parte de la base de la corrección.
- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php:26,45,74` abre la ruta antes de inspeccionarla y convierte los objetos JSON en arrays antes de comprobar la forma. `ValidadorDeEstado.php:105,239,263,281,339` conserva IDs ambiguos o inválidos como destinos, valida ventanas individualmente y omite validaciones de datos que consume el mapeo.
- `presets/modulos/mantenciones/src/Importacion/PlanDeImportacion.php:163,178,196,250,265–271` aplica a las visitas el tope de los enteros ordinarios, calcula mal el máximo sin visitas, recorta IDs después de validarlos y usa un filtro de filas que descarta entradas escalares de `history`. `desde()` ya convierte una `InvalidArgumentException` en `RespaldoInvalido('estado:invalido')` en `:99–107`. Ese resguardo no produce los códigos de campo que faltan en el validador.
- `tests/Generador/Modulos/Mantenciones/MigracionesDelModuloTest.php:29–50` omite los casos cuando MariaDB falta fuera de CI. `Arranque.php:61–79` trabaja con la conexión predeterminada. `tests/Feature/MigracionesPortablesTest.php:32–64,99–115` configura dos conexiones y revierte las migraciones del proyecto. La ejecución de `man_*` en PostgreSQL sigue sin cobertura.
- `.github/workflows/ci.yml:23–35,69–81,153–189` ya tiene el job `Pint + Pest`, ambos servicios de base y una corrida Pest con salida detallada. La revisión 1 rechazó los comandos de carpeta de tarea 6 y cierre. La revisión 2 registró luego `158 warnings` y `378 assertions` en esa carpeta, y un `gh pr checks` sin igualdad de SHA. Esa evidencia no acredita las 33 pruebas de migraciones. El rojo histórico de tarea 3 también es inválido porque terminó en `DatasetMissing`. `.superpowers/minimax/modulo-mantenciones/verificacion.txt:744,2373,2784,2837`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**. Las correcciones aplican contratos al único formato v1 y reutilizan la ventana de visita y el migrador existentes.

## Tarea 1: conservar el esqueleto y las máquinas

**Archivos a crear o modificar.** Ninguno. Conserva `presets/modulos/mantenciones/README.md`, `config/mantenciones.php`, `src/MantencionesServiceProvider.php`, `resources/statemachine/visita.machine.json`, `resources/statemachine/incidente.machine.json` y el arranque de pruebas entregados en `f8d8b602`.

**Test completo ya entregado.** Usa el archivo íntegro `tests/Generador/Modulos/Mantenciones/MaquinasTest.php`, que cubre carga, guardas, cierre, cancelación, autorización y transiciones del incidente.

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `MaquinasTest: 7 passed` en el SHA de entrega. Conserva los siete casos y la configuración `habilitado => false`.

## Tarea 2: cerrar la expresión de hora en el dominio

**Modificar.**

- `presets/modulos/mantenciones/src/Dominio/VentanaDeVisita.php`
- `tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php`

En `VentanaDeVisita::desde(string $hora, int $duracion): self`, sustituye únicamente el patrón por `'/\A(\d{2}):(\d{2})\z/'`. Conserva las capturas, el orden de validación, los códigos y la fórmula de traslape. Conserva el calendario de Santiago, la fecha a mediodía UTC, las reglas preventivas, `Normalizar::entero()` y las correcciones ISO de `0315cfa8`.

Añade al archivo existente este test completo. Usa los imports existentes de `VentanaDeVisita` y `VisitaInvalida`.

```php
it('rechaza una hora con salto de línea final', function (): void {
    expect(fn () => VentanaDeVisita::desde("09:00\n", 30))
        ->toThrow(VisitaInvalida::class, 'hora:formato');
});
```

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `ReglasDeFechaYVentanaTest: 32 passed`. El caso añadido falla con el patrón anterior porque no se lanza la excepción. Se conservan los 31 casos existentes.

## Tarea 3: conservar el dominio de cierre y reproducir su rojo

**Archivos del repositorio a crear o modificar.** Ninguno. Conserva las clases de cierre y sus enums de `2e5b028b`, incluido el rechazo `puntos:vacio`, y el test completo `tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php`. Su dataset `punto pendiente` entrega `ResultadoPunto::Pendiente` y construye el punto dentro del cuerpo de la prueba. `CierreYEstadoDeEquipoTest.php:17–33,56–71`.

El rojo histórico no se puede recuperar del registro existente. Reprodúcelo en un directorio temporal con el caso parametrizado y el enum disponible, sobre un árbol de dominio que carece de `PuntoDeChecklist`. El bloque es el comando completo, incluido el test. No inicializa Laravel.

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
tmp=$(mktemp -d) || exit 0
trap 'rm -rf -- "$tmp"' EXIT
src=presets/modulos/mantenciones/src/Dominio
if git cat-file -e "2e5b028b^:$src/PuntoDeChecklist.php" 2>/dev/null; then
    exit 0
fi
git show "2e5b028b:$src/Enums/ResultadoPunto.php" > "$tmp/ResultadoPunto.php" || exit 0
cat > "$tmp/RojoDeChecklistTest.php" <<'PHP'
<?php

declare(strict_types=1);

use Hefesto\Modulos\Mantenciones\Dominio\Enums\ResultadoPunto;
use Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist;

require __DIR__.'/ResultadoPunto.php';

it('construye el punto de checklist del dataset', function (ResultadoPunto $resultado): void {
    expect(new PuntoDeChecklist('Punto 1', $resultado, null))->toBeInstanceOf(PuntoDeChecklist::class);
})->with(['punto pendiente' => [ResultadoPunto::Pendiente]]);
PHP
directorio=$(realpath --relative-to="$PWD" "$tmp") || exit 0
salida=$(./vendor/bin/pest --no-configuration --do-not-cache-result --colors=never --test-directory="$directorio" "$tmp/RojoDeChecklistTest.php" 2>&1)
codigo=$?
if [[ "$codigo" == 2 && "$salida" != *DatasetMissing* && "$salida" == *'1 failed'* ]] &&
    grep -Fq 'Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found' <<<"$salida"; then
    printf '%s\n' 'punto pendiente: Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found' 'Tests: 1 failed'
    exit 2
fi
printf '%s\n' 'Rojo de checklist no acreditado'
exit 0
BASH
)
printf -v literal '%q' "$comando"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-mantenciones 3 --rojo "bash -c $literal"
```

**Aceptación.** El registro contiene `punto pendiente`, la clase ausente, `Tests: 1 failed` y `rojo=1 exit=2`. El comando de la tarea 7 debe acreditar `CierreYEstadoDeEquipoTest: 16 passed` para el test íntegro en la entrega.

## Tarea 4: probar las diez migraciones en MariaDB y PostgreSQL

**Crear** `tests/Generador/Modulos/Mantenciones/PortabilidadDeMigracionesTest.php`. Conserva las migraciones `0001`–`0010`, `Arranque.php`, `MigracionesEstaticasTest.php` y los 33 casos de `MigracionesDelModuloTest.php`.

Copia este archivo completo. Cada caso usa la base de portabilidad de su motor y prepara primero las tablas del proyecto. Una segunda llamada ejecuta las migraciones del módulo en su propio lote. El rollback revierte ese lote y comprueba que `users` sigue existiendo. Laravel fija la conexión predeterminada durante cada comando mediante `Migrator::usingConnection()`.

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Mantenciones\Arranque;

it('migra y revierte man_*', function (string $conexion, string $motor, string $prefijo, string $puerto): void {
    $leer = static function (string $clave, string $defecto): string {
        $valor = getenv($clave);

        return is_string($valor) && $valor !== '' ? $valor : $defecto;
    };

    $host = $leer($prefijo.'_HOST', '');
    if (seOmitePorHerramientaAusente($host === '' ? $prefijo.'_HOST' : null)) {
        test()->markTestSkipped('Falta la conexión de portabilidad de mantenciones.');
    }

    $base = $leer($prefijo.'_DATABASE', 'sistema_portabilidad_test');
    expect(str_ends_with($base, '_test'))->toBeTrue()
        ->and($base)->not->toBe(DB::connection()->getDatabaseName());

    config()->set("database.connections.{$conexion}", [
        'driver' => $motor,
        'host' => $host,
        'port' => $leer($prefijo.'_PORT', $puerto),
        'database' => $base,
        'username' => $leer($prefijo.'_USERNAME', 'sistema'),
        'password' => $leer($prefijo.'_PASSWORD', ''),
        'charset' => $motor === 'pgsql' ? 'utf8' : 'utf8mb4',
        'prefix' => '',
        ...($motor === 'pgsql' ? ['search_path' => 'public'] : ['collation' => 'utf8mb4_unicode_ci']),
    ]);

    $opciones = ['--database' => $conexion, '--force' => true, '--no-interaction' => true];
    $modulo = $opciones + ['--path' => [Arranque::RUTA_MIGRACIONES]];
    $esquema = Schema::connection($conexion);
    $tablasDelModulo = fn (): array => array_values(array_filter(Arranque::TABLAS, $esquema->hasTable(...)));

    try {
        expect(Artisan::call('migrate:fresh', $opciones))->toBe(0);
        expect($tablasDelModulo())->toBe([]);

        expect(Artisan::call('migrate', $modulo))->toBe(0);
        expect($tablasDelModulo())->toBe(Arranque::TABLAS);

        expect(Artisan::call('migrate:rollback', $modulo))->toBe(0);
        expect($tablasDelModulo())->toBe([]);
        expect($esquema->hasTable('users'))->toBeTrue();
    } finally {
        DB::purge($conexion);
    }
})->with([
    'MariaDB' => ['mant_portabilidad_mariadb', 'mariadb', 'PORTABILIDAD_MARIADB', '3306'],
    'PostgreSQL' => ['mant_portabilidad_pgsql', 'pgsql', 'PORTABILIDAD_PGSQL', '5432'],
]);
```

**TDD.** Para el rojo de cobertura, ejecuta primero el test sin la llamada `Artisan::call('migrate', $modulo)`. Tras `migrate:fresh`, la expectativa de las diez tablas debe recibir `[]` en ambos motores. Restituye la llamada para el verde. Un fallo por host ausente no cuenta como rojo funcional.

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `MigracionesEstaticasTest: 5 passed`, `MigracionesDelModuloTest: 33 passed` y `PortabilidadDeMigracionesTest: 2 passed`, con un caso por motor. Ambas conexiones crean y revierten las diez tablas y conservan `users`. Los 33 casos conservan su cobertura de columnas críticas, únicos, FK compuestas, aislamiento por tenant, borrado y esquema parcial.

## Tarea 5: endurecer la lectura y validar referencias y ventanas

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php`
- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php`

**Crear** `tests/Generador/Modulos/Mantenciones/Fixtures/AperturaVigilada.php`.

### Contratos y cambios

1. En `LectorDeRespaldo::leer()`, antes de `lstat()`, rechaza ruta vacía, NUL y `preg_match('/\A[a-zA-Z][a-zA-Z0-9+.-]*:\/\//', $ruta) === 1` con `archivo:no_legible`. Ejecuta `clearstatcache(true, $ruta)` y luego `@lstat($ruta)`. Solo permite tipo `(mode & 0170000) === 0100000`. Abre una sola vez con `@fopen($ruta, 'rbn')`. Compara tipo regular, `dev` e `ino` de `fstat()` con el `lstat()` previo antes de leer. Conserva `fclose()` en `finally`, el rechazo por `size > $maximoBytes` y el hash de los bytes originales. El modo `n` permite que la apertura no quede bloqueada si se sustituye la entrada por una FIFO después de `lstat()`. [Manual de `fopen`](https://www.php.net/manual/es/function.fopen.php)
2. Extrae `private static function tomarBytes($descriptor, int $maximoBytes): string`, con `@param resource $descriptor`. Mueve allí el bloque actual desde `stream_get_contents($descriptor, $maximoBytes + 1)` hasta el retorno. Conserva los dos códigos de error y el tope inclusivo. Llámalo solo tras comprobar el descriptor.
3. En `estadoDe()`, usa `json_decode($bytes, false, 64, JSON_THROW_ON_ERROR)`. Exige raíz `\stdClass`. Si existe la propiedad `state`, exige que sea `\stdClass`, incluyendo cuando el valor recibido sea `null`. Mantén los códigos y el orden de comprobación del sobre y de las versiones actuales. Antes de convertir a arrays, comprueba las listas presentes en los siete campos `customers`, `technicians`, `templates`, `assets`, `visits`, `incidents`, `audit`, en `templates[i].items` y en `visits[i].checklist`, `photos`, `materials`, `history`. Si un valor presente no es un array JSON, lanza `RespaldoInvalido($ruta.':no_es_lista')`. Dentro de `history`, rechaza una fila JSON que sea lista con `visits[i].history[j]:no_es_objeto`. Los campos ausentes siguen a cargo del validador. Convierte el estado a arrays con un recorrido recursivo de arrays y `get_object_vars()` de `\stdClass`. `RespaldoLeido::$estado` sigue siendo array.
4. En `ValidadorDeEstado`, `revisarId()` recibe un índice `array<string|int,bool>`. Acepta solo strings. Para todas las colecciones salvo `visits`, usa `Normalizar::texto($id)` antes de verificar vacío y duplicidad. `visits` usa el string original y mantiene `'/\A[1-9]\d{0,8}\z/'`. La primera aparición asigna `true`. Toda aparición siguiente emite `.id:duplicado` y asigna `false`, usando `isset()` para reconocer también una entrada previamente marcada `false`. Una visita con formato inválido emite `.id:formato` y marca la entrada `false`. Al devolver índices referenciables de `soloIds()`, `plantillas()`, `equipos()` y `visitas()`, filtra con `array_filter($ids)`. `referenciaRota()` normaliza los strings con `Normalizar::texto()` para clientes, plantillas, equipos y técnicos. Para `visitId`, usa el string original, pasando un parámetro `bool $normalizar = true` con `false` en esa llamada. Conserva la referencia opcional a visita y la supresión de errores en cascada cuando `$ids === null`.
5. Sustituye `errorDeVentana()` por `ventanaOError(mixed $hora, mixed $duracion): VentanaDeVisita|string`. Conserva el orden y los códigos actuales. En la rama exitosa, retorna el objeto de `VentanaDeVisita::desde()`. En `visitas()`, agrupa las ventanas válidas por técnico normalizado y fecha válida, solo con `EstadoVisita::Programada` o `EstadoVisita::EnCurso` y referencia de técnico válida. Usa `EstadoVisita::desdeMvp()` tras verificar que la traducción sea válida. Guarda el índice de origen con cada ventana. Al terminar el recorrido, ordena cada grupo por `inicioMinutos` y luego por índice de origen. Conserva la ventana previa con el mayor `finMinutos`. Si la actual `traslapaCon()` esa ventana, registra `visits[i].time:traslape`; actualiza de todos modos la ventana de mayor fin si corresponde. Añade estos códigos en orden de índice de origen, antes de validar incidentes. Las ventanas contiguas, otros técnicos, otras fechas y visitas terminales quedan libres de este código.

### Pruebas completas de la corrección

Contenido íntegro de `Fixtures/AperturaVigilada.php`. Cárgalo con `require_once __DIR__.'/Fixtures/AperturaVigilada.php';` después de los imports del test. Añade `use Hefesto\Modulos\Mantenciones\Importacion\AperturaVigilada;`. La función intercepta únicamente las rutas armadas en el caso y delega todas las demás al `fopen` real.

```php
<?php

declare(strict_types=1);

namespace Hefesto\Modulos\Mantenciones\Importacion;

final class AperturaVigilada
{
    /** @var list<string> */
    public static array $rutas = [];
}

/** @return resource|false */
function fopen(string $ruta, string $modo)
{
    if (in_array($ruta, AperturaVigilada::$rutas, true)) {
        throw new \LogicException('La ruta se abrió antes de validarse.');
    }

    return \fopen($ruta, $modo);
}
```

En el archivo de pruebas existente, sustituye el caso de `/dev/zero` por el segundo bloque `it()` de abajo. Mantén los demás casos y añade los otros bloques. Cambia el valor esperado del dataset existente `id duplicado (y su cliente original deja de existir)` a `['customers[1].id:duplicado', 'assets[0].customerId:referencia', 'assets[1].customerId:referencia', 'assets[2].customerId:referencia']`.

```php
it('rechaza esquema, FIFO y enlace antes de abrir', function (): void {
    $base = mantArchivo('{}');
    $fifo = $base.'.fifo';
    $enlace = $base.'.enlace';

    try {
        expect(posix_mkfifo($fifo, 0600))->toBeTrue();
        expect(symlink($fifo, $enlace))->toBeTrue();
        AperturaVigilada::$rutas = ['https://respaldo.demo.invalid/estado', $fifo, $enlace];

        foreach (AperturaVigilada::$rutas as $ruta) {
            expect(fn () => LectorDeRespaldo::leer($ruta))
                ->toThrow(RespaldoInvalido::class, 'archivo:no_legible');
        }
    } finally {
        AperturaVigilada::$rutas = [];
        @unlink($enlace);
        @unlink($fifo);
    }
});

it('lee como máximo el tope más un byte aunque la fuente no tenga fin', function (): void {
    $tomar = new ReflectionMethod(LectorDeRespaldo::class, 'tomarBytes');
    $finita = fopen('php://temp', 'w+b');
    $infinita = fopen('/dev/zero', 'rb');

    try {
        fwrite($finita, str_repeat('a', 16));
        rewind($finita);
        expect(fn () => $tomar->invoke(null, $finita, 4))
            ->toThrow(RespaldoInvalido::class, 'archivo:tamano');
        expect(ftell($finita))->toBe(5);
        expect(fn () => $tomar->invoke(null, $infinita, 100))
            ->toThrow(RespaldoInvalido::class, 'archivo:tamano');
    } finally {
        fclose($finita);
        fclose($infinita);
    }
});

it('distingue objetos JSON de listas antes de convertir el estado', function (): void {
    $cabecera = '{"format":"hefesto-mantenciones","schemaVersion":1,';
    expect(LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":[]}'))->estado['visits'])->toBe([]);
    expect(fn () => LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":{}}')))
        ->toThrow(RespaldoInvalido::class, 'visits:no_es_lista');
    expect(fn () => LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":[{"photos":{}}]}')))
        ->toThrow(RespaldoInvalido::class, 'visits[0].photos:no_es_lista');
    expect(fn () => LectorDeRespaldo::leer(mantArchivo('{"format":"hefesto-mantenciones","version":1,"state":[]}')))
        ->toThrow(RespaldoInvalido::class, 'formato:incompatible');
});

it('rechaza la referencia del incidente a un id de visita inválido', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '03002';
    $estado['incidents'][0]['visitId'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'incidents[0].visitId:referencia',
    ]);
});

it('detecta una colisión de ids después de recortar espacios', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['customers'][1]['id'] = ' c1 ';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'customers[1].id:duplicado',
        'assets[0].customerId:referencia',
        'assets[1].customerId:referencia',
        'assets[2].customerId:referencia',
    ]);
});

it('aplica M5 a ventanas del respaldo', function (string $hora, string $tecnico, string $fecha, string $estadoVisita, array $errores): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][] = array_replace($estado['visits'][2], [
        'id' => '3004', 'time' => $hora, 'technicianId' => $tecnico,
        'date' => $fecha, 'status' => $estadoVisita, 'duration' => 30,
    ]);

    expect(ValidadorDeEstado::validar($estado))->toBe($errores);
})->with([
    'traslape' => ['16:30', 't1', '2026-12-05', 'En curso', ['visits[3].time:traslape']],
    'contiguas' => ['17:00', 't1', '2026-12-05', 'En curso', []],
    'otro técnico' => ['16:30', 't2', '2026-12-05', 'En curso', []],
    'otro día' => ['16:30', 't1', '2026-12-06', 'En curso', []],
    'cerrada' => ['16:30', 't1', '2026-12-05', 'Completada', []],
]);
```

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `LectorYValidadorDeRespaldoTest: 64 passed`. El rojo del primer caso es la `LogicException` emitida por el doble antes de cualquier acceso de red o bloqueo. Los rojos de forma, referencias y M5 son las diferencias exactas de código o lista que expresan los tests. Los errores contienen solo ruta y motivo. Conserva todos los límites de fotos, validación de sobre y pruebas con centinelas.

## Tarea 6: alinear el importador con la validación y acreditar su carpeta en CI

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `presets/modulos/mantenciones/src/Importacion/PlanDeImportacion.php`
- `tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php`

En `detalleDeVisita()` valida `enteroValido($visita['actualMinutes'] ?? 0, 0)` y agrega `.actualMinutes:rango` si falla. Así se conservan ausencia, `null` y cero como minutos sin registrar. Recorre `$listas['history'] ?? []` y emite `.history[j]:no_es_objeto` si la fila es escalar o una lista PHP no vacía. El array vacío conserva su interpretación de objeto vacío para llamadas PHP directas. En `incidentes()`, agrega `Severidad` a los imports y verifica `self::traduce($datos['severity'] ?? null, Severidad::desdeMvp(...))`, con `.severity:valor` si falla.

En el mapeo conserva `self::texto()` para IDs y referencias que la tarea 5 normaliza con `Normalizar::texto()`. En `visita()`, toma `$id = self::texto($v, 'id')` tras la validación general. Los dos primeros argumentos de `VisitaImportada` son `$id` y `(int) $id`. La expresión exacta en `construir()` es `max([3000, ...$numeros]) + 1`. Conserva `Normalizar::entero()` para minutos y demás magnitudes. Conserva los DTO, la cuadratura, el mapa de 16 campos personales, el tratamiento de fotos y el `catch` de `desde()`. Actualiza el comentario del `catch` para eliminar el ejemplo de severidad.

Añade el import de `ValidadorDeEstado` al test existente, y agrega estos tests completos.

```php
it('da 3001 cuando el respaldo no tiene visitas', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'] = [];
    $estado['incidents'][0]['visitId'] = '';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas)->toBe([])
        ->and($plan->siguienteNumeroVisita)->toBe(3001);
});

it('acepta el mayor id de visita de nueve dígitos', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '999999999';
    $estado['incidents'][0]['visitId'] = '999999999';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas[1]->numero)->toBe(999999999)
        ->and($plan->incidentes[0]->visitaExterna)->toBe('999999999')
        ->and($plan->siguienteNumeroVisita)->toBe(1000000000);
});

it('mapea los ids y referencias con la misma forma que valida', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['customers'][0]['id'] = ' c1 ';
    $estado['assets'][0]['customerId'] = '  c1';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->clientes[0]->idExterno)->toBe('c1')
        ->and($plan->equipos[0]->clienteExterno)->toBe('c1');
});

it('rechaza un campo inválido antes del mapeo', function (string $coleccion, string $campo, mixed $valor, string $codigo): void {
    $estado = RespaldoSintetico::estado();
    $estado[$coleccion][0][$campo] = $valor;

    expect(ValidadorDeEstado::validar($estado))->toBe([$codigo]);
    expect(fn () => PlanDeImportacion::desde($estado))
        ->toThrow(RespaldoInvalido::class, 'estado:invalido');
})->with([
    'severidad desconocida' => ['incidents', 'severity', 'Otra', 'incidents[0].severity:valor'],
    'minutos inválidos' => ['visits', 'actualMinutes', 12.7, 'visits[0].actualMinutes:rango'],
    'historial escalar' => ['visits', 'history', ['entrada'], 'visits[0].history[0]:no_es_objeto'],
]);

it('permite omitir minutos reales o declararlos nulos', function (): void {
    $estado = RespaldoSintetico::estado();
    unset($estado['visits'][0]['actualMinutes']);
    $estado['visits'][1]['actualMinutes'] = null;

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas[0]->minutosReales)->toBeNull()
        ->and($plan->visitas[1]->minutosReales)->toBeNull();
});
```

**Verificación y aceptación [REPETIDO].** La verificación de carpeta de esta tarea es el bloque de CI de la tarea 7, registrado con `tarea=6`. Exige `PlanDeImportacionTest: 18 passed` y `MigracionesDelModuloTest: 33 passed` en el mismo job y SHA, además de los otros archivos del módulo. El rojo de las visitas vacías es el `TypeError` en `max()`. El ID máximo falla antes del cambio por el límite de `Normalizar::entero()`. En campos inválidos, el rojo se acredita en la primera expectativa, que exige el código exacto del validador.

## Tarea 7: cerrar con evidencia del SHA de entrega

**Archivos a crear o modificar.** Ninguno. La entrada de `CHANGELOG.md:8–10` ya cumple. El coordinador usa el PR `185` contra `develop` en `Hefesto-spa/hefesto-scaffold`, publica el commit de entrega ya revisado y ejecuta el bloque siguiente desde el worktree indicado. Si el PR tiene otro head, detén el cierre. Cualquier commit posterior exige repetir la comprobación sobre el nuevo SHA.

**Pruebas de esta tarea.** El test de aceptación es la comprobación de evidencia completa del bloque. Comprueba primero que `HEAD` corresponde al head abierto del PR. Elige el job mediante el enlace devuelto por los checks de ese PR. Comprueba el SHA y el resultado de ese run, el resultado del paso `Pest` y la salida por archivo. Un test omitido, un warning, un conteo incompleto y un SHA distinto producen un error. Cuenta los marcadores `✓` de Collision del paso `Pest` del scaffold. El Pest del paquete usa otro nombre de paso.

Copia y ejecuta el bloque completo. `verificar.sh` recibe cada comando con su código incluido en el registro. La descarga de logs se consume por tubería y solo se imprimen los contadores de pruebas objetivo y metadatos del CI. [GitHub CLI `pr checks`](https://cli.github.com/manual/gh_pr_checks), [GitHub CLI `run view`](https://cli.github.com/manual/gh_run_view), [formato de los prefijos del log](https://github.com/cli/cli/blob/trunk/pkg/cmd/run/view/view.go#L538)

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=185
sha=$(git rev-parse HEAD)
comprobar_head() {
    gh pr view "$pr" -R "$repo" --json headRefOid,baseRefName,state |
        jq -e --arg sha "$sha" \
            '.headRefOid == $sha and .baseRefName == "develop" and .state == "OPEN"' >/dev/null
}
comprobar_head
gh pr checks "$pr" -R "$repo" --watch --fail-fast >/dev/null
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket,link)
jq -e 'length > 0 and all(.[]; .bucket == "pass" or .bucket == "skipping")' <<<"$checks" >/dev/null
link=$(jq -er '[.[] | select(.name == "Pint + Pest" and .bucket == "pass") | .link] |
    if length == 1 then .[0] else error("Job de pruebas ausente o ambiguo") end' <<<"$checks")
[[ "$link" =~ ^https://github\.com/Hefesto-spa/hefesto-scaffold/actions/runs/([0-9]+)/job/([0-9]+)$ ]]
run=${BASH_REMATCH[1]}
job=${BASH_REMATCH[2]}
gh run view "$run" -R "$repo" --json headSha,event,status,conclusion,workflowName,jobs |
    jq -e --arg sha "$sha" --argjson job "$job" '
        .headSha == $sha and .event == "pull_request" and .workflowName == "CI"
        and .status == "completed" and .conclusion == "success"
        and any(.jobs[];
            .databaseId == $job and .name == "Pint + Pest" and .conclusion == "success"
            and any(.steps[]; .name == "Pest" and .conclusion == "success")
        )' >/dev/null
printf 'HEAD=%s headRefOid=%s CI.headSha=%s run=%s job=%s\n' "$sha" "$sha" "$sha" "$run" "$job"

analizador=$(cat <<'PY'
import collections
import re
import sys

esperados = {
    "MaquinasTest": 7,
    "ReglasDeFechaYVentanaTest": 32,
    "CierreYEstadoDeEquipoTest": 16,
    "MigracionesEstaticasTest": 5,
    "MigracionesDelModuloTest": 33,
    "PortabilidadDeMigracionesTest": 2,
    "LectorYValidadorDeRespaldoTest": 64,
    "PlanDeImportacionTest": 18,
}
cabecera = re.compile(r"^(PASS|WARN|FAIL)\s+(.+)$")
clase = re.compile(r"^Tests\\Generador\\Modulos\\Mantenciones\\(\w+)$")
cuentas = collections.Counter()
vistos = set()
motores = collections.Counter()
actual = None

for linea in sys.stdin:
    campos = linea.rstrip("\r\n").split("\t", 2)
    if len(campos) != 3 or campos[:2] != ["Pint + Pest", "Pest"]:
        continue
    mensaje = re.sub(r"\x1b\[[0-9;]*m", "", campos[2])
    mensaje = re.sub(r"^\d{4}-\d\d-\d\dT\S+\s+", "", mensaje).strip()
    encabezado = cabecera.fullmatch(mensaje)
    if encabezado:
        coincidencia = clase.fullmatch(encabezado[2])
        actual = coincidencia[1] if coincidencia else None
        if actual in esperados:
            if encabezado[1] != "PASS" or actual in vistos:
                sys.exit(f"Clase sin PASS único: {actual}")
            vistos.add(actual)
        continue
    if actual not in esperados or not mensaje:
        continue
    if mensaje.startswith("✓ "):
        cuentas[actual] += 1
        if actual == "PortabilidadDeMigracionesTest":
            for motor in ("MariaDB", "PostgreSQL"):
                if motor in mensaje:
                    motores[motor] += 1
    elif mensaje[0] in "!⨯✗×↷-":
        sys.exit(f"Caso sin aprobación en {actual}")

for nombre, cantidad in esperados.items():
    if nombre not in vistos or cuentas[nombre] != cantidad:
        sys.exit(f"{nombre}: observados {cuentas[nombre]}; esperados {cantidad}")
    print(f"{nombre}: {cantidad} passed")

if motores != {"MariaDB": 1, "PostgreSQL": 1}:
    sys.exit("Falta el PASS individual de MariaDB o PostgreSQL")
print("Portabilidad: MariaDB passed; PostgreSQL passed")
print(f"Mantenciones: {sum(cuentas.values())} passed")
PY
)
gh run view "$run" -R "$repo" --job "$job" --log | python3 -c "$analizador"
comprobar_head
test "$(git rev-parse HEAD)" = "$sha"
printf 'CI acreditado para %s\n' "$sha"
BASH
)
printf -v literal '%q' "$comando"
verificador="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh"
for tarea in 1 2 3 4 5 6 7 final; do
    bash "$verificador" modulo-mantenciones "$tarea" "bash -c $literal" || break
done
```

**Salida esperada de cada bloque verde.** Una línea con los tres SHA idénticos y los IDs reales de run y job, las ocho líneas `Clase: N passed`, `Portabilidad: MariaDB passed; PostgreSQL passed`, `Mantenciones: 177 passed` y `CI acreditado para <SHA>`. En particular, exige `MigracionesDelModuloTest: 33 passed` tanto bajo `tarea=6` como bajo `tarea=final`, con `exit=0` en ambos. Un `exit=0` previo, `gh pr checks` aislado, una suma de aserciones o una corrida local de carpeta no sustituyen esos bloques.

**Aceptación.** Conserva las verificaciones existentes de Pint, PHPStan nivel 8, `composer audit`, migraciones, candados del generador, Trivy y gitleaks en el CI. El árbol entregado queda limpio. El constructor conserva los bloques históricos y anexa la evidencia por `verificar.sh`. El coordinador decide el cierre solo cuando coinciden los SHA, los 33 casos de migraciones y los dos casos de portabilidad. Este plan no registra una ejecución nueva como aprobada.

## Cambios al plan

- El cierre original fijaba `155 passed`. Ese total ya no puede conservarse como cifra exacta manteniendo las regresiones de `0315cfa8` y añadiendo las pedidas en revisión. El total proyectado es `177 passed`. Se conservan los 33 casos de migraciones, se añaden dos de portabilidad y cada archivo debe acreditar su propio conteo.
- El requisito histórico de lectura acotada de una fuente infinita se conserva probando `tomarBytes()` sobre `/dev/zero`. Pasar el dispositivo por la entrada pública contradice el requisito de abrir solo archivos locales regulares. La prueba adicional verifica que el descriptor finito avanzó exactamente `límite + 1` bytes.
- Los seis verdes requeridos se acreditan desde el CI del SHA de entrega para evitar aceptar como `passed` las ejecuciones locales con `warnings`. El rojo de la tarea 3 se reproduce como un caso parametrizado aislado porque el bloque histórico registró `DatasetMissing`. El test de cierre original sigue íntegro.
- La revisión 2 queda trazada así. Tareas 2 y 5 resuelven el ítem 7. Tarea 5 resuelve 1, 3, 4 y 6. Tarea 6 resuelve 2 y 5. Tareas 3 y 7 resuelven 8. Tareas 6 y 7 resuelven **[REPETIDO] 9** y los dos fallos de carpeta de la revisión 1. Tareas 4 y 7 resuelven 10. Se conservan las decisiones de la crítica Copilot sobre FK por tenant, sobre completo, enteros, fotos, checklist vacío, esquema comprobado, errores exactos, campos personales y ejecución de controles en CI.

## Fuera de alcance

- Pantallas, Filament, Inertia, app de terreno, fichas públicas, QR, informes, fotos persistidas, agenda, ARCOP, modelos Eloquent y escrituras del importador. También quedan fuera las piezas comunes, la secuencia de numeración y las FK externas pendientes.
- Cambios a dependencias, configuración de CI, generador, otros módulos, migraciones ya creadas y pruebas generales ajenas a la carpeta del módulo. Si el diff de la corrección supera 20 KB, retira cambios accesorios antes de entregar.
- Corridas locales de carpeta o de suite, contenedores, `test-aislado.sh`, `carga-segura`, Pint, PHPStan y escáneres en el Xeon. Se conserva el registro histórico sin repetir esos comandos. Los datos de prueba son sintéticos. Los archivos de credenciales, llaves y `.env` quedan fuera de toda lectura o edición. La evidencia del carril se escribe únicamente con `verificar.sh`.

PLAN_LISTO
## Diagnóstico

El punto de partida de esta corrección es `5e68f475d34fe6e96971dd42d769ec7a3bf96bd5`. Las seis tareas originales tienen código en la rama y la entrada de cierre ya existe en `CHANGELOG.md:8–10`. Conserva el trabajo entregado y aplica los cambios de este plan sobre ese código. El presupuesto de 20 KB se mide sobre el diff de esta corrección, desde `5e68f475`; la base histórica del carril sigue siendo `a62d497a`.

- `composer.json:15,22,43` declara PHP `^8.4`, Laravel `^13.0` y Pest `^4.7`. `composer show --direct` confirmó Laravel `13.42.0`, Pest `4.7.8`, Collision `8.9.5` y `hefesto/laravel-shared` `0.1.0` en este worktree. El CLI local es PHP `8.4.28` y el CI configura PHP `8.5` en `.github/workflows/ci.yml:87–92`.
- `presets/modulos/mantenciones/src/MantencionesServiceProvider.php:19` registra la configuración. Las máquinas declarativas, el dominio, las diez migraciones y el importador puro ya están implementados. `Calendario::esInstanteIso()` y las correcciones de fechas de `0315cfa8` forman parte de la base de la corrección.
- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php:26,45,74` abre la ruta antes de inspeccionarla y convierte los objetos JSON en arrays antes de comprobar la forma. `ValidadorDeEstado.php:105,239,263,281,339` conserva IDs ambiguos o inválidos como destinos, valida ventanas individualmente y omite validaciones de datos que consume el mapeo.
- `presets/modulos/mantenciones/src/Importacion/PlanDeImportacion.php:163,178,196,250,265–271` aplica a las visitas el tope de los enteros ordinarios, calcula mal el máximo sin visitas, recorta IDs después de validarlos y usa un filtro de filas que descarta entradas escalares de `history`. `desde()` ya convierte una `InvalidArgumentException` en `RespaldoInvalido('estado:invalido')` en `:99–107`. Ese resguardo no produce los códigos de campo que faltan en el validador.
- `tests/Generador/Modulos/Mantenciones/MigracionesDelModuloTest.php:29–50` omite los casos cuando MariaDB falta fuera de CI. `Arranque.php:61–79` trabaja con la conexión predeterminada. `tests/Feature/MigracionesPortablesTest.php:32–64,99–115` configura dos conexiones y revierte las migraciones del proyecto. La ejecución de `man_*` en PostgreSQL sigue sin cobertura.
- `.github/workflows/ci.yml:23–35,69–81,153–189` ya tiene el job `Pint + Pest`, ambos servicios de base y una corrida Pest con salida detallada. La revisión 1 rechazó los comandos de carpeta de tarea 6 y cierre. La revisión 2 registró luego `158 warnings` y `378 assertions` en esa carpeta, y un `gh pr checks` sin igualdad de SHA. Esa evidencia no acredita las 33 pruebas de migraciones. El rojo histórico de tarea 3 también es inválido porque terminó en `DatasetMissing`. `.superpowers/minimax/modulo-mantenciones/verificacion.txt:744,2373,2784,2837`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**. Las correcciones aplican contratos al único formato v1 y reutilizan la ventana de visita y el migrador existentes.

## Tarea 1: conservar el esqueleto y las máquinas

**Archivos a crear o modificar.** Ninguno. Conserva `presets/modulos/mantenciones/README.md`, `config/mantenciones.php`, `src/MantencionesServiceProvider.php`, `resources/statemachine/visita.machine.json`, `resources/statemachine/incidente.machine.json` y el arranque de pruebas entregados en `f8d8b602`.

**Test completo ya entregado.** Usa el archivo íntegro `tests/Generador/Modulos/Mantenciones/MaquinasTest.php`, que cubre carga, guardas, cierre, cancelación, autorización y transiciones del incidente.

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `MaquinasTest: 7 passed` en el SHA de entrega. Conserva los siete casos y la configuración `habilitado => false`.

## Tarea 2: cerrar la expresión de hora en el dominio

**Modificar.**

- `presets/modulos/mantenciones/src/Dominio/VentanaDeVisita.php`
- `tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php`

En `VentanaDeVisita::desde(string $hora, int $duracion): self`, sustituye únicamente el patrón por `'/\A(\d{2}):(\d{2})\z/'`. Conserva las capturas, el orden de validación, los códigos y la fórmula de traslape. Conserva el calendario de Santiago, la fecha a mediodía UTC, las reglas preventivas, `Normalizar::entero()` y las correcciones ISO de `0315cfa8`.

Añade al archivo existente este test completo. Usa los imports existentes de `VentanaDeVisita` y `VisitaInvalida`.

```php
it('rechaza una hora con salto de línea final', function (): void {
    expect(fn () => VentanaDeVisita::desde("09:00\n", 30))
        ->toThrow(VisitaInvalida::class, 'hora:formato');
});
```

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `ReglasDeFechaYVentanaTest: 32 passed`. El caso añadido falla con el patrón anterior porque no se lanza la excepción. Se conservan los 31 casos existentes.

## Tarea 3: conservar el dominio de cierre y reproducir su rojo

**Archivos del repositorio a crear o modificar.** Ninguno. Conserva las clases de cierre y sus enums de `2e5b028b`, incluido el rechazo `puntos:vacio`, y el test completo `tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php`. Su dataset `punto pendiente` entrega `ResultadoPunto::Pendiente` y construye el punto dentro del cuerpo de la prueba. `CierreYEstadoDeEquipoTest.php:17–33,56–71`.

El rojo histórico no se puede recuperar del registro existente. Reprodúcelo en un directorio temporal con el caso parametrizado y el enum disponible, sobre un árbol de dominio que carece de `PuntoDeChecklist`. El bloque es el comando completo, incluido el test. No inicializa Laravel.

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
tmp=$(mktemp -d) || exit 0
trap 'rm -rf -- "$tmp"' EXIT
src=presets/modulos/mantenciones/src/Dominio
if git cat-file -e "2e5b028b^:$src/PuntoDeChecklist.php" 2>/dev/null; then
    exit 0
fi
git show "2e5b028b:$src/Enums/ResultadoPunto.php" > "$tmp/ResultadoPunto.php" || exit 0
cat > "$tmp/RojoDeChecklistTest.php" <<'PHP'
<?php

declare(strict_types=1);

use Hefesto\Modulos\Mantenciones\Dominio\Enums\ResultadoPunto;
use Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist;

require __DIR__.'/ResultadoPunto.php';

it('construye el punto de checklist del dataset', function (ResultadoPunto $resultado): void {
    expect(new PuntoDeChecklist('Punto 1', $resultado, null))->toBeInstanceOf(PuntoDeChecklist::class);
})->with(['punto pendiente' => [ResultadoPunto::Pendiente]]);
PHP
directorio=$(realpath --relative-to="$PWD" "$tmp") || exit 0
salida=$(./vendor/bin/pest --no-configuration --do-not-cache-result --colors=never --test-directory="$directorio" "$tmp/RojoDeChecklistTest.php" 2>&1)
codigo=$?
if [[ "$codigo" == 2 && "$salida" != *DatasetMissing* && "$salida" == *'1 failed'* ]] &&
    grep -Fq 'Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found' <<<"$salida"; then
    printf '%s\n' 'punto pendiente: Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found' 'Tests: 1 failed'
    exit 2
fi
printf '%s\n' 'Rojo de checklist no acreditado'
exit 0
BASH
)
printf -v literal '%q' "$comando"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-mantenciones 3 --rojo "bash -c $literal"
```

**Aceptación.** El registro contiene `punto pendiente`, la clase ausente, `Tests: 1 failed` y `rojo=1 exit=2`. El comando de la tarea 7 debe acreditar `CierreYEstadoDeEquipoTest: 16 passed` para el test íntegro en la entrega.

## Tarea 4: probar las diez migraciones en MariaDB y PostgreSQL

**Crear** `tests/Generador/Modulos/Mantenciones/PortabilidadDeMigracionesTest.php`. Conserva las migraciones `0001`–`0010`, `Arranque.php`, `MigracionesEstaticasTest.php` y los 33 casos de `MigracionesDelModuloTest.php`.

Copia este archivo completo. Cada caso usa la base de portabilidad de su motor y prepara primero las tablas del proyecto. Una segunda llamada ejecuta las migraciones del módulo en su propio lote. El rollback revierte ese lote y comprueba que `users` sigue existiendo. Laravel fija la conexión predeterminada durante cada comando mediante `Migrator::usingConnection()`.

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Mantenciones\Arranque;

it('migra y revierte man_*', function (string $conexion, string $motor, string $prefijo, string $puerto): void {
    $leer = static function (string $clave, string $defecto): string {
        $valor = getenv($clave);

        return is_string($valor) && $valor !== '' ? $valor : $defecto;
    };

    $host = $leer($prefijo.'_HOST', '');
    if (seOmitePorHerramientaAusente($host === '' ? $prefijo.'_HOST' : null)) {
        test()->markTestSkipped('Falta la conexión de portabilidad de mantenciones.');
    }

    $base = $leer($prefijo.'_DATABASE', 'sistema_portabilidad_test');
    expect(str_ends_with($base, '_test'))->toBeTrue()
        ->and($base)->not->toBe(DB::connection()->getDatabaseName());

    config()->set("database.connections.{$conexion}", [
        'driver' => $motor,
        'host' => $host,
        'port' => $leer($prefijo.'_PORT', $puerto),
        'database' => $base,
        'username' => $leer($prefijo.'_USERNAME', 'sistema'),
        'password' => $leer($prefijo.'_PASSWORD', ''),
        'charset' => $motor === 'pgsql' ? 'utf8' : 'utf8mb4',
        'prefix' => '',
        ...($motor === 'pgsql' ? ['search_path' => 'public'] : ['collation' => 'utf8mb4_unicode_ci']),
    ]);

    $opciones = ['--database' => $conexion, '--force' => true, '--no-interaction' => true];
    $modulo = $opciones + ['--path' => [Arranque::RUTA_MIGRACIONES]];
    $esquema = Schema::connection($conexion);
    $tablasDelModulo = fn (): array => array_values(array_filter(Arranque::TABLAS, $esquema->hasTable(...)));

    try {
        expect(Artisan::call('migrate:fresh', $opciones))->toBe(0);
        expect($tablasDelModulo())->toBe([]);

        expect(Artisan::call('migrate', $modulo))->toBe(0);
        expect($tablasDelModulo())->toBe(Arranque::TABLAS);

        expect(Artisan::call('migrate:rollback', $modulo))->toBe(0);
        expect($tablasDelModulo())->toBe([]);
        expect($esquema->hasTable('users'))->toBeTrue();
    } finally {
        DB::purge($conexion);
    }
})->with([
    'MariaDB' => ['mant_portabilidad_mariadb', 'mariadb', 'PORTABILIDAD_MARIADB', '3306'],
    'PostgreSQL' => ['mant_portabilidad_pgsql', 'pgsql', 'PORTABILIDAD_PGSQL', '5432'],
]);
```

**TDD.** Para el rojo de cobertura, ejecuta primero el test sin la llamada `Artisan::call('migrate', $modulo)`. Tras `migrate:fresh`, la expectativa de las diez tablas debe recibir `[]` en ambos motores. Restituye la llamada para el verde. Un fallo por host ausente no cuenta como rojo funcional.

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `MigracionesEstaticasTest: 5 passed`, `MigracionesDelModuloTest: 33 passed` y `PortabilidadDeMigracionesTest: 2 passed`, con un caso por motor. Ambas conexiones crean y revierten las diez tablas y conservan `users`. Los 33 casos conservan su cobertura de columnas críticas, únicos, FK compuestas, aislamiento por tenant, borrado y esquema parcial.

## Tarea 5: endurecer la lectura y validar referencias y ventanas

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php`
- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php`

**Crear** `tests/Generador/Modulos/Mantenciones/Fixtures/AperturaVigilada.php`.

### Contratos y cambios

1. En `LectorDeRespaldo::leer()`, antes de `lstat()`, rechaza ruta vacía, NUL y `preg_match('/\A[a-zA-Z][a-zA-Z0-9+.-]*:\/\//', $ruta) === 1` con `archivo:no_legible`. Ejecuta `clearstatcache(true, $ruta)` y luego `@lstat($ruta)`. Solo permite tipo `(mode & 0170000) === 0100000`. Abre una sola vez con `@fopen($ruta, 'rbn')`. Compara tipo regular, `dev` e `ino` de `fstat()` con el `lstat()` previo antes de leer. Conserva `fclose()` en `finally`, el rechazo por `size > $maximoBytes` y el hash de los bytes originales. El modo `n` permite que la apertura no quede bloqueada si se sustituye la entrada por una FIFO después de `lstat()`. [Manual de `fopen`](https://www.php.net/manual/es/function.fopen.php)
2. Extrae `private static function tomarBytes($descriptor, int $maximoBytes): string`, con `@param resource $descriptor`. Mueve allí el bloque actual desde `stream_get_contents($descriptor, $maximoBytes + 1)` hasta el retorno. Conserva los dos códigos de error y el tope inclusivo. Llámalo solo tras comprobar el descriptor.
3. En `estadoDe()`, usa `json_decode($bytes, false, 64, JSON_THROW_ON_ERROR)`. Exige raíz `\stdClass`. Si existe la propiedad `state`, exige que sea `\stdClass`, incluyendo cuando el valor recibido sea `null`. Mantén los códigos y el orden de comprobación del sobre y de las versiones actuales. Antes de convertir a arrays, comprueba las listas presentes en los siete campos `customers`, `technicians`, `templates`, `assets`, `visits`, `incidents`, `audit`, en `templates[i].items` y en `visits[i].checklist`, `photos`, `materials`, `history`. Si un valor presente no es un array JSON, lanza `RespaldoInvalido($ruta.':no_es_lista')`. Dentro de `history`, rechaza una fila JSON que sea lista con `visits[i].history[j]:no_es_objeto`. Los campos ausentes siguen a cargo del validador. Convierte el estado a arrays con un recorrido recursivo de arrays y `get_object_vars()` de `\stdClass`. `RespaldoLeido::$estado` sigue siendo array.
4. En `ValidadorDeEstado`, `revisarId()` recibe un índice `array<string|int,bool>`. Acepta solo strings. Para todas las colecciones salvo `visits`, usa `Normalizar::texto($id)` antes de verificar vacío y duplicidad. `visits` usa el string original y mantiene `'/\A[1-9]\d{0,8}\z/'`. La primera aparición asigna `true`. Toda aparición siguiente emite `.id:duplicado` y asigna `false`, usando `isset()` para reconocer también una entrada previamente marcada `false`. Una visita con formato inválido emite `.id:formato` y marca la entrada `false`. Al devolver índices referenciables de `soloIds()`, `plantillas()`, `equipos()` y `visitas()`, filtra con `array_filter($ids)`. `referenciaRota()` normaliza los strings con `Normalizar::texto()` para clientes, plantillas, equipos y técnicos. Para `visitId`, usa el string original, pasando un parámetro `bool $normalizar = true` con `false` en esa llamada. Conserva la referencia opcional a visita y la supresión de errores en cascada cuando `$ids === null`.
5. Sustituye `errorDeVentana()` por `ventanaOError(mixed $hora, mixed $duracion): VentanaDeVisita|string`. Conserva el orden y los códigos actuales. En la rama exitosa, retorna el objeto de `VentanaDeVisita::desde()`. En `visitas()`, agrupa las ventanas válidas por técnico normalizado y fecha válida, solo con `EstadoVisita::Programada` o `EstadoVisita::EnCurso` y referencia de técnico válida. Usa `EstadoVisita::desdeMvp()` tras verificar que la traducción sea válida. Guarda el índice de origen con cada ventana. Al terminar el recorrido, ordena cada grupo por `inicioMinutos` y luego por índice de origen. Conserva la ventana previa con el mayor `finMinutos`. Si la actual `traslapaCon()` esa ventana, registra `visits[i].time:traslape`; actualiza de todos modos la ventana de mayor fin si corresponde. Añade estos códigos en orden de índice de origen, antes de validar incidentes. Las ventanas contiguas, otros técnicos, otras fechas y visitas terminales quedan libres de este código.

### Pruebas completas de la corrección

Contenido íntegro de `Fixtures/AperturaVigilada.php`. Cárgalo con `require_once __DIR__.'/Fixtures/AperturaVigilada.php';` después de los imports del test. Añade `use Hefesto\Modulos\Mantenciones\Importacion\AperturaVigilada;`. La función intercepta únicamente las rutas armadas en el caso y delega todas las demás al `fopen` real.

```php
<?php

declare(strict_types=1);

namespace Hefesto\Modulos\Mantenciones\Importacion;

final class AperturaVigilada
{
    /** @var list<string> */
    public static array $rutas = [];
}

/** @return resource|false */
function fopen(string $ruta, string $modo)
{
    if (in_array($ruta, AperturaVigilada::$rutas, true)) {
        throw new \LogicException('La ruta se abrió antes de validarse.');
    }

    return \fopen($ruta, $modo);
}
```

En el archivo de pruebas existente, sustituye el caso de `/dev/zero` por el segundo bloque `it()` de abajo. Mantén los demás casos y añade los otros bloques. Cambia el valor esperado del dataset existente `id duplicado (y su cliente original deja de existir)` a `['customers[1].id:duplicado', 'assets[0].customerId:referencia', 'assets[1].customerId:referencia', 'assets[2].customerId:referencia']`.

```php
it('rechaza esquema, FIFO y enlace antes de abrir', function (): void {
    $base = mantArchivo('{}');
    $fifo = $base.'.fifo';
    $enlace = $base.'.enlace';

    try {
        expect(posix_mkfifo($fifo, 0600))->toBeTrue();
        expect(symlink($fifo, $enlace))->toBeTrue();
        AperturaVigilada::$rutas = ['https://respaldo.demo.invalid/estado', $fifo, $enlace];

        foreach (AperturaVigilada::$rutas as $ruta) {
            expect(fn () => LectorDeRespaldo::leer($ruta))
                ->toThrow(RespaldoInvalido::class, 'archivo:no_legible');
        }
    } finally {
        AperturaVigilada::$rutas = [];
        @unlink($enlace);
        @unlink($fifo);
    }
});

it('lee como máximo el tope más un byte aunque la fuente no tenga fin', function (): void {
    $tomar = new ReflectionMethod(LectorDeRespaldo::class, 'tomarBytes');
    $finita = fopen('php://temp', 'w+b');
    $infinita = fopen('/dev/zero', 'rb');

    try {
        fwrite($finita, str_repeat('a', 16));
        rewind($finita);
        expect(fn () => $tomar->invoke(null, $finita, 4))
            ->toThrow(RespaldoInvalido::class, 'archivo:tamano');
        expect(ftell($finita))->toBe(5);
        expect(fn () => $tomar->invoke(null, $infinita, 100))
            ->toThrow(RespaldoInvalido::class, 'archivo:tamano');
    } finally {
        fclose($finita);
        fclose($infinita);
    }
});

it('distingue objetos JSON de listas antes de convertir el estado', function (): void {
    $cabecera = '{"format":"hefesto-mantenciones","schemaVersion":1,';
    expect(LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":[]}'))->estado['visits'])->toBe([]);
    expect(fn () => LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":{}}')))
        ->toThrow(RespaldoInvalido::class, 'visits:no_es_lista');
    expect(fn () => LectorDeRespaldo::leer(mantArchivo($cabecera.'"visits":[{"photos":{}}]}')))
        ->toThrow(RespaldoInvalido::class, 'visits[0].photos:no_es_lista');
    expect(fn () => LectorDeRespaldo::leer(mantArchivo('{"format":"hefesto-mantenciones","version":1,"state":[]}')))
        ->toThrow(RespaldoInvalido::class, 'formato:incompatible');
});

it('rechaza la referencia del incidente a un id de visita inválido', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '03002';
    $estado['incidents'][0]['visitId'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'incidents[0].visitId:referencia',
    ]);
});

it('detecta una colisión de ids después de recortar espacios', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['customers'][1]['id'] = ' c1 ';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'customers[1].id:duplicado',
        'assets[0].customerId:referencia',
        'assets[1].customerId:referencia',
        'assets[2].customerId:referencia',
    ]);
});

it('aplica M5 a ventanas del respaldo', function (string $hora, string $tecnico, string $fecha, string $estadoVisita, array $errores): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][] = array_replace($estado['visits'][2], [
        'id' => '3004', 'time' => $hora, 'technicianId' => $tecnico,
        'date' => $fecha, 'status' => $estadoVisita, 'duration' => 30,
    ]);

    expect(ValidadorDeEstado::validar($estado))->toBe($errores);
})->with([
    'traslape' => ['16:30', 't1', '2026-12-05', 'En curso', ['visits[3].time:traslape']],
    'contiguas' => ['17:00', 't1', '2026-12-05', 'En curso', []],
    'otro técnico' => ['16:30', 't2', '2026-12-05', 'En curso', []],
    'otro día' => ['16:30', 't1', '2026-12-06', 'En curso', []],
    'cerrada' => ['16:30', 't1', '2026-12-05', 'Completada', []],
]);
```

**Verificación y aceptación.** El comando de la tarea 7 debe acreditar `LectorYValidadorDeRespaldoTest: 64 passed`. El rojo del primer caso es la `LogicException` emitida por el doble antes de cualquier acceso de red o bloqueo. Los rojos de forma, referencias y M5 son las diferencias exactas de código o lista que expresan los tests. Los errores contienen solo ruta y motivo. Conserva todos los límites de fotos, validación de sobre y pruebas con centinelas.

## Tarea 6: alinear el importador con la validación y acreditar su carpeta en CI

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `presets/modulos/mantenciones/src/Importacion/PlanDeImportacion.php`
- `tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php`

En `detalleDeVisita()` valida `enteroValido($visita['actualMinutes'] ?? 0, 0)` y agrega `.actualMinutes:rango` si falla. Así se conservan ausencia, `null` y cero como minutos sin registrar. Recorre `$listas['history'] ?? []` y emite `.history[j]:no_es_objeto` si la fila es escalar o una lista PHP no vacía. El array vacío conserva su interpretación de objeto vacío para llamadas PHP directas. En `incidentes()`, agrega `Severidad` a los imports y verifica `self::traduce($datos['severity'] ?? null, Severidad::desdeMvp(...))`, con `.severity:valor` si falla.

En el mapeo conserva `self::texto()` para IDs y referencias que la tarea 5 normaliza con `Normalizar::texto()`. En `visita()`, toma `$id = self::texto($v, 'id')` tras la validación general. Los dos primeros argumentos de `VisitaImportada` son `$id` y `(int) $id`. La expresión exacta en `construir()` es `max([3000, ...$numeros]) + 1`. Conserva `Normalizar::entero()` para minutos y demás magnitudes. Conserva los DTO, la cuadratura, el mapa de 16 campos personales, el tratamiento de fotos y el `catch` de `desde()`. Actualiza el comentario del `catch` para eliminar el ejemplo de severidad.

Añade el import de `ValidadorDeEstado` al test existente, y agrega estos tests completos.

```php
it('da 3001 cuando el respaldo no tiene visitas', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'] = [];
    $estado['incidents'][0]['visitId'] = '';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas)->toBe([])
        ->and($plan->siguienteNumeroVisita)->toBe(3001);
});

it('acepta el mayor id de visita de nueve dígitos', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '999999999';
    $estado['incidents'][0]['visitId'] = '999999999';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas[1]->numero)->toBe(999999999)
        ->and($plan->incidentes[0]->visitaExterna)->toBe('999999999')
        ->and($plan->siguienteNumeroVisita)->toBe(1000000000);
});

it('mapea los ids y referencias con la misma forma que valida', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['customers'][0]['id'] = ' c1 ';
    $estado['assets'][0]['customerId'] = '  c1';

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->clientes[0]->idExterno)->toBe('c1')
        ->and($plan->equipos[0]->clienteExterno)->toBe('c1');
});

it('rechaza un campo inválido antes del mapeo', function (string $coleccion, string $campo, mixed $valor, string $codigo): void {
    $estado = RespaldoSintetico::estado();
    $estado[$coleccion][0][$campo] = $valor;

    expect(ValidadorDeEstado::validar($estado))->toBe([$codigo]);
    expect(fn () => PlanDeImportacion::desde($estado))
        ->toThrow(RespaldoInvalido::class, 'estado:invalido');
})->with([
    'severidad desconocida' => ['incidents', 'severity', 'Otra', 'incidents[0].severity:valor'],
    'minutos inválidos' => ['visits', 'actualMinutes', 12.7, 'visits[0].actualMinutes:rango'],
    'historial escalar' => ['visits', 'history', ['entrada'], 'visits[0].history[0]:no_es_objeto'],
]);

it('permite omitir minutos reales o declararlos nulos', function (): void {
    $estado = RespaldoSintetico::estado();
    unset($estado['visits'][0]['actualMinutes']);
    $estado['visits'][1]['actualMinutes'] = null;

    $plan = PlanDeImportacion::desde($estado);

    expect($plan->visitas[0]->minutosReales)->toBeNull()
        ->and($plan->visitas[1]->minutosReales)->toBeNull();
});
```

**Verificación y aceptación [REPETIDO].** La verificación de carpeta de esta tarea es el bloque de CI de la tarea 7, registrado con `tarea=6`. Exige `PlanDeImportacionTest: 18 passed` y `MigracionesDelModuloTest: 33 passed` en el mismo job y SHA, además de los otros archivos del módulo. El rojo de las visitas vacías es el `TypeError` en `max()`. El ID máximo falla antes del cambio por el límite de `Normalizar::entero()`. En campos inválidos, el rojo se acredita en la primera expectativa, que exige el código exacto del validador.

## Tarea 7: cerrar con evidencia del SHA de entrega

**Archivos a crear o modificar.** Ninguno. La entrada de `CHANGELOG.md:8–10` ya cumple. El coordinador usa el PR `185` contra `develop` en `Hefesto-spa/hefesto-scaffold`, publica el commit de entrega ya revisado y ejecuta el bloque siguiente desde el worktree indicado. Si el PR tiene otro head, detén el cierre. Cualquier commit posterior exige repetir la comprobación sobre el nuevo SHA.

**Pruebas de esta tarea.** El test de aceptación es la comprobación de evidencia completa del bloque. Comprueba primero que `HEAD` corresponde al head abierto del PR. Elige el job mediante el enlace devuelto por los checks de ese PR. Comprueba el SHA y el resultado de ese run, el resultado del paso `Pest` y la salida por archivo. Un test omitido, un warning, un conteo incompleto y un SHA distinto producen un error. Cuenta los marcadores `✓` de Collision del paso `Pest` del scaffold. El Pest del paquete usa otro nombre de paso.

Copia y ejecuta el bloque completo. `verificar.sh` recibe cada comando con su código incluido en el registro. La descarga de logs se consume por tubería y solo se imprimen los contadores de pruebas objetivo y metadatos del CI. [GitHub CLI `pr checks`](https://cli.github.com/manual/gh_pr_checks), [GitHub CLI `run view`](https://cli.github.com/manual/gh_run_view), [formato de los prefijos del log](https://github.com/cli/cli/blob/trunk/pkg/cmd/run/view/view.go#L538)

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
pr=185
sha=$(git rev-parse HEAD)
comprobar_head() {
    gh pr view "$pr" -R "$repo" --json headRefOid,baseRefName,state |
        jq -e --arg sha "$sha" \
            '.headRefOid == $sha and .baseRefName == "develop" and .state == "OPEN"' >/dev/null
}
comprobar_head
gh pr checks "$pr" -R "$repo" --watch --fail-fast >/dev/null
checks=$(gh pr checks "$pr" -R "$repo" --json name,bucket,link)
jq -e 'length > 0 and all(.[]; .bucket == "pass" or .bucket == "skipping")' <<<"$checks" >/dev/null
link=$(jq -er '[.[] | select(.name == "Pint + Pest" and .bucket == "pass") | .link] |
    if length == 1 then .[0] else error("Job de pruebas ausente o ambiguo") end' <<<"$checks")
[[ "$link" =~ ^https://github\.com/Hefesto-spa/hefesto-scaffold/actions/runs/([0-9]+)/job/([0-9]+)$ ]]
run=${BASH_REMATCH[1]}
job=${BASH_REMATCH[2]}
gh run view "$run" -R "$repo" --json headSha,event,status,conclusion,workflowName,jobs |
    jq -e --arg sha "$sha" --argjson job "$job" '
        .headSha == $sha and .event == "pull_request" and .workflowName == "CI"
        and .status == "completed" and .conclusion == "success"
        and any(.jobs[];
            .databaseId == $job and .name == "Pint + Pest" and .conclusion == "success"
            and any(.steps[]; .name == "Pest" and .conclusion == "success")
        )' >/dev/null
printf 'HEAD=%s headRefOid=%s CI.headSha=%s run=%s job=%s\n' "$sha" "$sha" "$sha" "$run" "$job"

analizador=$(cat <<'PY'
import collections
import re
import sys

esperados = {
    "MaquinasTest": 7,
    "ReglasDeFechaYVentanaTest": 32,
    "CierreYEstadoDeEquipoTest": 16,
    "MigracionesEstaticasTest": 5,
    "MigracionesDelModuloTest": 33,
    "PortabilidadDeMigracionesTest": 2,
    "LectorYValidadorDeRespaldoTest": 64,
    "PlanDeImportacionTest": 18,
}
cabecera = re.compile(r"^(PASS|WARN|FAIL)\s+(.+)$")
clase = re.compile(r"^Tests\\Generador\\Modulos\\Mantenciones\\(\w+)$")
cuentas = collections.Counter()
vistos = set()
motores = collections.Counter()
actual = None

for linea in sys.stdin:
    campos = linea.rstrip("\r\n").split("\t", 2)
    if len(campos) != 3 or campos[:2] != ["Pint + Pest", "Pest"]:
        continue
    mensaje = re.sub(r"\x1b\[[0-9;]*m", "", campos[2])
    mensaje = re.sub(r"^\d{4}-\d\d-\d\dT\S+\s+", "", mensaje).strip()
    encabezado = cabecera.fullmatch(mensaje)
    if encabezado:
        coincidencia = clase.fullmatch(encabezado[2])
        actual = coincidencia[1] if coincidencia else None
        if actual in esperados:
            if encabezado[1] != "PASS" or actual in vistos:
                sys.exit(f"Clase sin PASS único: {actual}")
            vistos.add(actual)
        continue
    if actual not in esperados or not mensaje:
        continue
    if mensaje.startswith("✓ "):
        cuentas[actual] += 1
        if actual == "PortabilidadDeMigracionesTest":
            for motor in ("MariaDB", "PostgreSQL"):
                if motor in mensaje:
                    motores[motor] += 1
    elif mensaje[0] in "!⨯✗×↷-":
        sys.exit(f"Caso sin aprobación en {actual}")

for nombre, cantidad in esperados.items():
    if nombre not in vistos or cuentas[nombre] != cantidad:
        sys.exit(f"{nombre}: observados {cuentas[nombre]}; esperados {cantidad}")
    print(f"{nombre}: {cantidad} passed")

if motores != {"MariaDB": 1, "PostgreSQL": 1}:
    sys.exit("Falta el PASS individual de MariaDB o PostgreSQL")
print("Portabilidad: MariaDB passed; PostgreSQL passed")
print(f"Mantenciones: {sum(cuentas.values())} passed")
PY
)
gh run view "$run" -R "$repo" --job "$job" --log | python3 -c "$analizador"
comprobar_head
test "$(git rev-parse HEAD)" = "$sha"
printf 'CI acreditado para %s\n' "$sha"
BASH
)
printf -v literal '%q' "$comando"
verificador="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh"
for tarea in 1 2 3 4 5 6 7 final; do
    bash "$verificador" modulo-mantenciones "$tarea" "bash -c $literal" || break
done
```

**Salida esperada de cada bloque verde.** Una línea con los tres SHA idénticos y los IDs reales de run y job, las ocho líneas `Clase: N passed`, `Portabilidad: MariaDB passed; PostgreSQL passed`, `Mantenciones: 177 passed` y `CI acreditado para <SHA>`. En particular, exige `MigracionesDelModuloTest: 33 passed` tanto bajo `tarea=6` como bajo `tarea=final`, con `exit=0` en ambos. Un `exit=0` previo, `gh pr checks` aislado, una suma de aserciones o una corrida local de carpeta no sustituyen esos bloques.

**Aceptación.** Conserva las verificaciones existentes de Pint, PHPStan nivel 8, `composer audit`, migraciones, candados del generador, Trivy y gitleaks en el CI. El árbol entregado queda limpio. El constructor conserva los bloques históricos y anexa la evidencia por `verificar.sh`. El coordinador decide el cierre solo cuando coinciden los SHA, los 33 casos de migraciones y los dos casos de portabilidad. Este plan no registra una ejecución nueva como aprobada.

## Cambios al plan

- El cierre original fijaba `155 passed`. Ese total ya no puede conservarse como cifra exacta manteniendo las regresiones de `0315cfa8` y añadiendo las pedidas en revisión. El total proyectado es `177 passed`. Se conservan los 33 casos de migraciones, se añaden dos de portabilidad y cada archivo debe acreditar su propio conteo.
- El requisito histórico de lectura acotada de una fuente infinita se conserva probando `tomarBytes()` sobre `/dev/zero`. Pasar el dispositivo por la entrada pública contradice el requisito de abrir solo archivos locales regulares. La prueba adicional verifica que el descriptor finito avanzó exactamente `límite + 1` bytes.
- Los seis verdes requeridos se acreditan desde el CI del SHA de entrega para evitar aceptar como `passed` las ejecuciones locales con `warnings`. El rojo de la tarea 3 se reproduce como un caso parametrizado aislado porque el bloque histórico registró `DatasetMissing`. El test de cierre original sigue íntegro.
- La revisión 2 queda trazada así. Tareas 2 y 5 resuelven el ítem 7. Tarea 5 resuelve 1, 3, 4 y 6. Tarea 6 resuelve 2 y 5. Tareas 3 y 7 resuelven 8. Tareas 6 y 7 resuelven **[REPETIDO] 9** y los dos fallos de carpeta de la revisión 1. Tareas 4 y 7 resuelven 10. Se conservan las decisiones de la crítica Copilot sobre FK por tenant, sobre completo, enteros, fotos, checklist vacío, esquema comprobado, errores exactos, campos personales y ejecución de controles en CI.

## Fuera de alcance

- Pantallas, Filament, Inertia, app de terreno, fichas públicas, QR, informes, fotos persistidas, agenda, ARCOP, modelos Eloquent y escrituras del importador. También quedan fuera las piezas comunes, la secuencia de numeración y las FK externas pendientes.
- Cambios a dependencias, configuración de CI, generador, otros módulos, migraciones ya creadas y pruebas generales ajenas a la carpeta del módulo. Si el diff de la corrección supera 20 KB, retira cambios accesorios antes de entregar.
- Corridas locales de carpeta o de suite, contenedores, `test-aislado.sh`, `carga-segura`, Pint, PHPStan y escáneres en el Xeon. Se conserva el registro histórico sin repetir esos comandos. Los datos de prueba son sintéticos. Los archivos de credenciales, llaves y `.env` quedan fuera de toda lectura o edición. La evidencia del carril se escribe únicamente con `verificar.sh`.

PLAN_LISTO
