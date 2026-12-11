## Diagnóstico

- El PR 185 ya se fusionó. El commit `14b3c72d`, ancestro de `origin/develop`, registra ese merge y tiene `fc237b8d` como segundo padre. El worktree de corrección está en `480d21e7`. La igualdad con el head del PR 185 no puede acreditar una entrega nueva. La corrección necesita un PR de seguimiento.
- El árbol actual ya contiene el esqueleto, las máquinas, el dominio de cierre, las diez migraciones y el importador puro. También contiene las regresiones de lectura, referencias, numeración, severidad, minutos, historial y hora estricta de la revisión 2. El diff completo de `5e68f475` a `480d21e7` mide **40.309 bytes** y todavía falta `PortabilidadDeMigracionesTest.php`.
- La portabilidad existente migra y revierte el proyecto en ambas conexiones. `Arranque::migrarDesdeCero()` carga `man_*` en la conexión predeterminada. Por eso los 33 casos de `MigracionesDelModuloTest.php` no prueban PostgreSQL. Su guarda puede omitirlos fuera de CI. `tests/Feature/MigracionesPortablesTest.php:39,99`, `tests/Generador/Modulos/Mantenciones/Arranque.php:61–79`, `tests/Generador/Modulos/Mantenciones/MigracionesDelModuloTest.php:29–50`.
- `revisarId()` devuelve `null` en la segunda aparición de un ID. `visitas()` usa ese retorno para decidir si valida el formato. Además, `anotarVentana()` acepta la respuesta de `referenciaRota()` cuando falta el índice de técnicos, y `visitas()` mezcla los traslapes con todos los errores antes de ordenarlos. `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php:121,267,291–305,318–329,479–483`.
- `LectorDeRespaldo` ya hace la apertura no bloqueante, comprueba identidad y tipo, y decodifica conservando la distinción entre objetos y listas. Los métodos de inspección de ruta, enlace y colecciones repiten comprobaciones que pueden reducirse conservando su orden y sus códigos. `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php:46–137,142–291`.
- El rojo histórico terminó en `DatasetMissing`. El cierre posterior registró `175 warnings` y `423 assertions`, y volvió a lanzar verificaciones locales de carpeta y PHPStan. El archivo de cierre actual sí contiene el caso `punto pendiente`. `.superpowers/minimax/modulo-mantenciones/verificacion.txt:744,4152–4154`, `tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php:56–71`.
- El worktree tiene Laravel `13.42.0`, Pest `4.7.8` y Collision `8.9.5`. `origin/develop` en `66d9552c` fija Laravel `13.46.0` con las mismas versiones de Pest y Collision. Allí, `CI` ofrece `workflow_dispatch`, ambos motores y el paso `Pest` del job `Pint + Pest`. Su checkout usa el ref del evento. Una ejecución manual desde la rama publicada permite verificar el SHA exacto, además de los checks del PR. `composer.lock`, `origin/develop:.github/workflows/ci.yml:23–27,116–175,287–293`.

## Patrones de diseño (Refactoring Guru)

**No**. Las correcciones ajustan contratos existentes del respaldo v1, reutilizan `VentanaDeVisita` y ejercitan el migrador de Laravel directamente.

## Tarea 1: conservar el esqueleto y preparar el seguimiento

**Archivos a crear o modificar.** Ninguno en esta tarea. Conserva el árbol `presets/modulos/mantenciones` y sus pruebas a partir de `480d21e7`, incluido el módulo deshabilitado por defecto y el `CHANGELOG.md` ya fusionado.

El coordinador prepara el seguimiento desde `origin/develop`, usando un worktree aparte. Ejecuta desde el worktree original. El primer `git diff --exit-code` acredita que los archivos de partida del módulo coinciden con los de `develop`. Si falla, detén el traslado y revisa esos cambios con el arquitecto.

```bash
set -euo pipefail
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
git fetch origin develop
git diff --exit-code 5e68f475^ origin/develop -- \
  presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones
git worktree add -b fix/mantenciones-revision-3 \
  ../hefesto-scaffold-mantenciones-revision-3 origin/develop
git diff --binary 5e68f475^ 480d21e7 -- \
  presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones |
  git -C ../hefesto-scaffold-mantenciones-revision-3 apply --index
git -C ../hefesto-scaffold-mantenciones-revision-3 diff --cached --check
git -C ../hefesto-scaffold-mantenciones-revision-3 commit \
  -m 'fix(mantenciones): incorpora las correcciones del respaldo y la guarda de pruebas'
```

**Prueba y aceptación.** `git diff --exit-code` y `git diff --cached --check` salen con código `0` y sin salida. Usa el [test íntegro de máquinas](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/MaquinasTest.php). La tarea 7 acredita `MaquinasTest: 7 passed`. Mantén `habilitado => false`.

## Tarea 2: conservar la validación estricta de hora

**Archivos a crear o modificar.** Ninguno. `presets/modulos/mantenciones/src/Dominio/VentanaDeVisita.php` ya usa `'/\A(\d{2}):(\d{2})\z/'`. Conserva las capturas, códigos, límites y fórmula de traslape, además del calendario de Santiago y las fechas ISO.

**Prueba ya entregada.** Conserva este caso dentro de `tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php`.

```php
it('rechaza una hora con salto de línea final', function (): void {
    expect(fn () => VentanaDeVisita::desde("09:00\n", 30))
        ->toThrow(VisitaInvalida::class, 'hora:formato');
});
```

**Verificación y aceptación.** Ejecuta la comprobación de CI de la tarea 7. Su salida debe incluir `ReglasDeFechaYVentanaTest: 32 passed`.

## Tarea 3: reproducir el rojo de checklist con el dataset cargado

**Archivos versionados a crear o modificar.** Ninguno. Conserva el [test íntegro de cierre](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php:56) y las clases de `2e5b028b`. El siguiente bloque crea un solo archivo de test y una copia del enum, ambos temporales. Usa Pest sin la configuración de Laravel, registra el iterable en el mismo `it()` y comprueba la resolución del caso con `--list-tests` antes de ejecutar el cuerpo.

Ejecuta el bloque desde el worktree original. La última comprobación exige `exit=2` en el bloque anexado. `verificar.sh --rojo` por sí solo acepta cualquier salida distinta de cero.

```bash
set -euo pipefail
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
set -u
tmp=$(mktemp -d "$PWD/mant-checklist.XXXXXX") || exit 0
trap 'rm -rf -- "$tmp"' EXIT
src=presets/modulos/mantenciones/src/Dominio
git cat-file -e '2e5b028b^{commit}' || exit 0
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

it('construye un punto de checklist', function (ResultadoPunto $resultado): void {
    expect(new PuntoDeChecklist('Punto 1', $resultado, null))->toBeInstanceOf(PuntoDeChecklist::class);
})->with([
    'punto pendiente' => [ResultadoPunto::Pendiente],
]);
PHP

pest=(./vendor/bin/pest --no-configuration --do-not-cache-result --colors=never
      "--test-directory=${tmp##*/}" "$tmp/RojoDeChecklistTest.php")
lista=$("${pest[@]}" --list-tests 2>&1) || exit 0
if [[ "$lista" != *'punto pendiente'* || "$lista" == *DatasetMissing* ]]; then
    printf '%s\n' 'El listado de Pest no resolvió el dataset'
    exit 0
fi
printf '%s\n' 'Dataset cargado: punto pendiente'

salida=$("${pest[@]}" 2>&1)
codigo=$?
clase='Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found'
if [[ "$codigo" == 2 && "$salida" == *'punto pendiente'* && "$salida" != *DatasetMissing* ]] &&
    grep -Fq "$clase" <<<"$salida" &&
    grep -Eq 'Tests:[[:space:]]+1 failed([^[:digit:]]|$)' <<<"$salida"; then
    printf '%s\n' "$clase" 'Tests: 1 failed'
    exit 2
fi
printf '%s\n' 'El rojo aislado no cumple el contrato'
exit 0
BASH
)
printf -v literal '%q' "$comando"
bash "$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh" \
  modulo-mantenciones 3 --rojo "bash -c $literal"
tail -n 1 .superpowers/minimax/modulo-mantenciones/verificacion.txt |
  grep -F '### VERIFICAR fin tarea=3 rojo=1 exit=2'
```

**Aceptación.** El bloque contiene `Dataset cargado: punto pendiente`, la clase ausente, `Tests: 1 failed` y `tarea=3 rojo=1 exit=2`. El CI de la tarea 7 acredita `CierreYEstadoDeEquipoTest: 16 passed` para el archivo original.

## Tarea 4: acreditar las diez migraciones en los dos motores

**Crear** `tests/Generador/Modulos/Mantenciones/PortabilidadDeMigracionesTest.php`. Conserva `Arranque.php`, las diez migraciones y los archivos de pruebas existentes. La conexión de cada dataset usa el servicio de portabilidad del CI y una base distinta de la base predeterminada. Laravel fija temporalmente la conexión predeterminada del migrador mediante `usingConnection()`. Usa `--path` para que el rollback solo considere el directorio del módulo.

**Test completo.**

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Mantenciones\Arranque;

it('crea y revierte las diez tablas de mantenciones', function (string $motor, string $driver, string $prefijo, string $puerto): void {
    $leer = static fn (string $clave, string $defecto): string => (string) (getenv($prefijo.'_'.$clave) ?: $defecto);
    $host = $leer('HOST', '');
    if (seOmitePorHerramientaAusente($host === '' ? $prefijo.'_HOST' : null)) {
        test()->markTestSkipped('Falta el host de portabilidad.');
    }

    $base = $leer('DATABASE', 'sistema_portabilidad_test');
    expect(str_ends_with($base, '_test'))->toBeTrue()
        ->and($base)->not->toBe(DB::connection()->getDatabaseName());

    $conexion = 'mant_portabilidad_'.$driver;
    config()->set("database.connections.{$conexion}", [
        'driver' => $driver,
        'host' => $host,
        'port' => $leer('PORT', $puerto),
        'database' => $base,
        'username' => $leer('USERNAME', 'sistema'),
        'password' => $leer('PASSWORD', ''),
        'charset' => $driver === 'pgsql' ? 'utf8' : 'utf8mb4',
        'prefix' => '',
        ...($driver === 'pgsql' ? ['search_path' => 'public'] : ['collation' => 'utf8mb4_unicode_ci']),
    ]);

    $opciones = ['--database' => $conexion, '--force' => true, '--no-interaction' => true];
    $modulo = $opciones + ['--path' => [Arranque::RUTA_MIGRACIONES]];

    try {
        expect(Artisan::call('migrate:fresh', $opciones))->toBe(0);
        $esquema = Schema::connection($conexion);
        $tablas = fn (): array => array_values(array_filter(Arranque::TABLAS, $esquema->hasTable(...)));
        expect($esquema->hasTable('users'))->toBeTrue();
        expect($tablas())->toBe([]);

        expect(Artisan::call('migrate', $modulo))->toBe(0);
        $presentes = $tablas();
        expect($presentes)->toBe(Arranque::TABLAS, 'Portabilidad '.$motor.' presentes='.json_encode($presentes).' esperadas=10');

        expect(Artisan::call('migrate:rollback', $modulo))->toBe(0);
        expect($tablas())->toBe([]);
        expect($esquema->hasTable('users'))->toBeTrue();
    } finally {
        DB::purge($conexion);
    }
})->with([
    'MariaDB' => ['MariaDB', 'mariadb', 'PORTABILIDAD_MARIADB', '3306'],
    'PostgreSQL' => ['PostgreSQL', 'pgsql', 'PORTABILIDAD_PGSQL', '5432'],
]);
```

**Secuencia obligatoria del rojo y verde.**

1. Guarda el archivo completo. Quita temporalmente **solo** `expect(Artisan::call('migrate', $modulo))->toBe(0);`. Deja la expectativa de las diez tablas y el rollback tal como están. Crea un commit con esa versión. Publícalo por avance rápido en `fix/mantenciones-revision-3`, antes de abrir el PR. Ejecuta la fase `rojo` de la tarea 7 desde el carril original.
2. Exige `Portabilidad MariaDB presentes=[] esperadas=10` y `Portabilidad PostgreSQL presentes=[] esperadas=10`, en el paso `Pest` fallido de ese SHA, y `tarea=4 rojo=1 exit=2`. Esos mensajes solo se alcanzan después de crear el esquema del proyecto, verificar `users` y comprobar que `man_*` empieza vacío.
3. Restituye exactamente la línea retirada en un commit posterior. En CI exige `MigracionesEstaticasTest: 5 passed`, `MigracionesDelModuloTest: 33 passed`, `PortabilidadDeMigracionesTest: 2 passed` y un caso aprobado por motor. Cada caso comprueba las diez tablas tras `migrate`, cero tras `rollback` y `users` antes y después. Conserva la cobertura existente de columnas, índices, FK compuestas, aislamiento y esquema parcial.

## Tarea 5: corregir los tres bordes del validador y reducir el lector

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php`
- `tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php`

**TDD.** Sustituye únicamente los dos bloques `it()` homónimos por los siguientes. Se conservan los cinco datasets de M5 y el caso de referencia a visita inválida, con sus expectativas originales. Las tres nuevas expectativas se ejecutan dentro de esos casos, de modo que el conteo de 64 se conserva.

```php
it('rechaza la referencia del incidente a un id de visita inválido', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '03002';
    $estado['incidents'][0]['visitId'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'incidents[0].visitId:referencia',
    ]);

    $estado['visits'][2]['id'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'visits[2].id:duplicado',
        'visits[2].id:formato',
        'incidents[0].visitId:referencia',
    ]);
});

it('aplica M5 a ventanas del respaldo', function (string $hora, string $tecnico, string $fecha, string $estadoVisita, array $errores): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][] = array_replace($estado['visits'][2], [
        'id' => '3004', 'time' => $hora, 'technicianId' => $tecnico,
        'date' => $fecha, 'status' => $estadoVisita, 'duration' => 30,
    ]);

    expect(ValidadorDeEstado::validar($estado))->toBe($errores);
    if ($errores === []) {
        return;
    }

    $sinTecnicos = $estado;
    unset($sinTecnicos['technicians']);
    expect(ValidadorDeEstado::validar($sinTecnicos))->toBe(['technicians:no_es_lista']);

    $estado['visits'][] = array_replace($estado['visits'][0], ['id' => '3005', 'priority' => 'Otra']);
    $estado['incidents'][0]['severity'] = 'Otra';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[4].priority:valor',
        'visits[3].time:traslape',
        'incidents[0].severity:valor',
    ]);
})->with([
    'traslape' => ['16:30', 't1', '2026-12-05', 'En curso', ['visits[3].time:traslape']],
    'contiguas' => ['17:00', 't1', '2026-12-05', 'En curso', []],
    'otro técnico' => ['16:30', 't2', '2026-12-05', 'En curso', []],
    'otro día' => ['16:30', 't1', '2026-12-06', 'En curso', []],
    'cerrada' => ['16:30', 't1', '2026-12-05', 'Completada', []],
]);
```

**Cambios en el validador.**

1. En `revisarId(...): ?string`, dentro de `if (isset($ids[$id]))`, conserva el código `.id:duplicado` y `$ids[$id] = false`. Cambia `return null;` por `return $id;`. La primera aparición sigue asignando `true`. Los únicos retornos `null` son IDs no textuales o vacíos según su normalización. Conserva en `visitas()` la comprobación `preg_match('/\A[1-9]\d{0,8}\z/', $id) !== 1` y `$ids[$id] = false`. Así se evalúa el formato en todas las apariciones y se preserva la exclusión del índice referenciable.
2. En `anotarVentana()`, cambia la guarda de técnico a `if ($tecnicos === null || self::referenciaRota($visita['technicianId'] ?? null, $tecnicos)) { return; }`. Conserva la supresión de errores de referencia en `referenciaRota()`, la fecha válida, los estados abiertos, la clave normalizada y el barrido de la ventana que termina más tarde.
3. En `visitas()`, elimina `$erroresDeVisita` y `$codigos`. Pasa `$errores` directamente a `revisarId()` y `detalleDeVisita()` y añade a `$errores` cada código de fila en el lugar donde se generaba. Elimina el `usort()` de errores y sus dos bucles de recolección. Después del `foreach` de visitas y antes de devolver el índice, deja solo:

```php
foreach (self::traslapes($ventanas) as $codigo) {
    $errores[] = $codigo;
}
```

Conserva `ksort($traslapes)` dentro de `traslapes()`. `validar()` llama después a `incidentes()`.

**Recorte del lector.**

- Integra `revisarRuta()` en `leer()` antes de `fopen`. Agrupa los patrones de esquema en `'/\A(?:[a-z][a-z0-9+.-]*:\/\/|data:)/i'`. Conserva el rechazo de ruta vacía y NUL, `clearstatcache(true, $ruta)` y la condición de archivo regular con `($enlace['mode'] & 0170000) === 0100000`. Conserva la única apertura `@fopen($ruta, 'rbn')`, `leerAcotado()` con comparación de tipo, `dev` e `ino`, `tomarBytes()` y el `finally`. Quita el método `revisarRuta()` y los dos patrones constantes previos.
- Deja `estadoDelSobre()` a cargo de sus tres controles del sobre y con retorno `void`. En `estadoDe()` usa `$estado = $datos` cuando no hay `state`; cuando la propiedad existe, exige `\stdClass`, llama a `estadoDelSobre($datos, $estado)` y continúa por el mismo camino que el estado suelto. Ese camino ejecuta `exigirFormatoYVersion($estado)`, `exigirFormaDeListas($estado)` y `return self::aArrays($estado);`. Conserva `json_decode($bytes, false, 64, JSON_THROW_ON_ERROR)` y todos los códigos.
- En `exigirFormaDeListas()`, conserva primero el recorrido de colecciones raíz. Después de ese recorrido, sustituye `self::elementos($estado, 'templates')` y `self::elementos($estado, 'visits')` por `($estado->templates ?? [])` y `($estado->visits ?? [])`. Elimina `elementos()`. Después de validar los cuatro campos de cada visita, recorre `$visita->history ?? []` directamente. Todo campo presente y distinto de una lista ya habría lanzado su error de forma. Conserva la comprobación `is_array($entrada)` con `.history[j]:no_es_objeto`. Conserva la conversión recursiva de `\stdClass` y arrays, el hash de los bytes originales y las demás formas de error.
- Conserva íntegros `Fixtures/AperturaVigilada.php` y los tests existentes de apertura, lectura acotada, forma JSON, fotos y centinelas.

**Verificación y aceptación.** Para el rojo de los dos bloques modificados, los únicos comandos locales de esta tarea son los siguientes. Espera `exit=1` o `exit=2` con diferencias en las listas esperadas. Antes de corregir, el ID repetido carece de `visits[2].id:formato` y el caso sin técnicos incluye un traslape extra. Tras corregir la guarda, ejecuta de nuevo el filtro de M5 antes de corregir el orden para observar la diferencia de secuencia.

```bash
./vendor/bin/pest tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php --filter='referencia del incidente a un id de visita inválido'
./vendor/bin/pest tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php --filter='aplica M5 a ventanas del respaldo'
```

El CI de la tarea 7 acredita `LectorYValidadorDeRespaldoTest: 64 passed`.

## Tarea 6: conservar el mapeo y acreditar las migraciones junto al importador

**Archivos a crear o modificar.** Ninguno. `PlanDeImportacion.php:163,265–271` ya usa `max([3000, ...$numeros]) + 1` y convierte el ID de visita validado con `(int) $id`. Conserva la cuadratura, los DTO, los 16 campos personales, el procesamiento de fotos y `RespaldoInvalido('estado:invalido')`.

**Prueba íntegra ya entregada.** Usa [PlanDeImportacionTest.php](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php:125), incluidos `3001` con visitas vacías, `1000000000` con el máximo ID, la normalización de referencias, los tres rechazos con código exacto y la opcionalidad de los minutos.

**Verificación y aceptación.** Ejecuta la fase `verde` de la tarea 7. En el mismo bloque `tarea=6 rojo=0 exit=0` exige `PlanDeImportacionTest: 18 passed` y `MigracionesDelModuloTest: 33 passed`, junto a los demás conteos y los tres SHA iguales.

## Tarea 7: vincular CI y evidencia al SHA de entrega

**Archivos a crear o modificar.** Ninguno versionado. `verificar.sh` anexa al registro y espejo existentes. Ejecuta los comandos de evidencia desde el worktree original para conservar el ID del carril. El `HEAD` comprobado es el del worktree de seguimiento.

**Preparación.**

- Para `rojo`, publica el commit descrito en la tarea 4. Para `verde`, publica el commit verde después de completar las tareas 4 y 5 y comprobar el presupuesto. Usa `git push -u origin HEAD:refs/heads/fix/mantenciones-revision-3` desde el seguimiento, sin forzar. Abre un PR nuevo hacia `develop` para el verde. El coordinador anota el número que asigna GitHub.
- Desde el seguimiento, ejecuta la compuerta de tamaño. La primera cifra mide esta unidad sobre el árbol revisado. La segunda aplica el criterio acumulado de la revisión 3. La lista autorizada de archivos del PR se limita a los dos directorios del módulo indicados, y se comprueba con `git diff --name-only origin/develop...HEAD`.

```bash
set -euo pipefail
git diff --check origin/develop...HEAD
test -z "$(git status --porcelain)"
for base in 480d21e7 5e68f475; do
    bytes=$(git diff --no-ext-diff --no-textconv --no-color "$base" HEAD -- \
      presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones | wc -c)
    printf '%s: %s bytes\n' "$base" "$bytes"
    test "$bytes" -lt 20000
done
```

Si el acumulado sigue en 20.000 bytes o más, conserva el rojo y usa la fase `parcial` para acreditar los tests de esta unidad. El cierre queda pendiente de la reducción acumulada. Reserva `verde` y `tarea=final` para el SHA que cumple ambas compuertas.

**Verificación ejecutable.** Ejecuta este bloque una vez para preparar la función en Bash. Las llamadas del final indican qué ejecutar en cada fase. Los logs de GitHub pasan directamente al analizador. El registro recibe solo metadatos, conteos y mensajes sintéticos del test. [GitHub CLI para seleccionar runs y ver logs](https://cli.github.com/manual/gh_run_list), [formato de las líneas de log](https://github.com/cli/cli/blob/v2.106.0/pkg/cmd/run/view/view.go#L537).

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones

mant_ci() (
    set -euo pipefail
    modo=$1
    pr=${2:-0}
    repo=Hefesto-spa/hefesto-scaffold
    rama=fix/mantenciones-revision-3
    checkout=$(realpath ../hefesto-scaffold-mantenciones-revision-3)
    sha=$(git -C "$checkout" rev-parse HEAD)
    test -z "$(git -C "$checkout" status --porcelain)"
    remoto=$(git -C "$checkout" ls-remote --exit-code origin "refs/heads/$rama" | cut -f1)
    test "$remoto" = "$sha"

    if [[ "$modo" == verde ]]; then
        [[ "$pr" =~ ^[0-9]+$ && "$pr" != 0 && "$pr" != 185 ]]
        for base in 480d21e7 5e68f475; do
            bytes=$(git -C "$checkout" diff --no-ext-diff --no-textconv --no-color "$base" "$sha" -- \
              presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones | wc -c)
            test "$bytes" -lt 20000
        done
        gh pr view "$pr" -R "$repo" --json headRefOid,headRefName,baseRefName,state |
            jq -e --arg sha "$sha" --arg rama "$rama" \
                '.state=="OPEN" and .baseRefName=="develop" and .headRefName==$rama and .headRefOid==$sha' >/dev/null
        gh pr checks "$pr" -R "$repo" --watch --fail-fast >/dev/null
    fi

    gh workflow run ci.yml -R "$repo" --ref "$rama" >/dev/null
    run=
    for intento in {1..30}; do
        run=$(gh run list -R "$repo" --workflow ci.yml --event workflow_dispatch \
            --branch "$rama" --commit "$sha" --limit 1 --json databaseId |
            jq -r '.[0].databaseId // empty')
        [[ "$run" =~ ^[0-9]+$ ]] && break
        sleep 5
    done
    [[ "$run" =~ ^[0-9]+$ ]]
    gh run watch "$run" -R "$repo" --interval 15 >/dev/null

    comprobacion=$(cat <<'BASH'
set -euo pipefail
modo=$1
pr=$2
repo=$3
rama=$4
checkout=$5
sha=$6
run=$7
head=$(git -C "$checkout" rev-parse HEAD)
test "$head" = "$sha"
if [[ "$modo" == verde ]]; then
    ref=$(gh pr view "$pr" -R "$repo" --json headRefOid,headRefName,baseRefName,state |
        jq -er --arg rama "$rama" \
            'select(.state=="OPEN" and .baseRefName=="develop" and .headRefName==$rama) | .headRefOid')
    test "$ref" = "$head"
fi
resultado=success
[[ "$modo" != rojo ]] || resultado=failure
info=$(gh run view "$run" -R "$repo" --json headSha,event,workflowName,status,conclusion,jobs)
ci_sha=$(jq -er --arg sha "$sha" --arg resultado "$resultado" '
    select(.headSha==$sha and .event=="workflow_dispatch" and .workflowName=="CI"
        and .status=="completed" and .conclusion==$resultado) | .headSha' <<<"$info")
job=$(jq -er --arg resultado "$resultado" '
    [.jobs[] | select(.name=="Pint + Pest" and .conclusion==$resultado
        and any(.steps[]; .name=="Pest" and .conclusion==$resultado)) | .databaseId] |
    select(length==1) | .[0]' <<<"$info")

analizador=$(cat <<'PY'
import collections
import re
import sys

modo = sys.argv[1]
esperados = {
    "MaquinasTest": 7, "ReglasDeFechaYVentanaTest": 32,
    "CierreYEstadoDeEquipoTest": 16, "MigracionesEstaticasTest": 5,
    "MigracionesDelModuloTest": 33, "PortabilidadDeMigracionesTest": 2,
    "LectorYValidadorDeRespaldoTest": 64, "PlanDeImportacionTest": 18,
}
motores = ("MariaDB", "PostgreSQL")
rojos = {f"Portabilidad {m} presentes=[] esperadas=10" for m in motores}
vistos_rojos = set()
cuentas = collections.Counter()
aprobados = collections.Counter()
vistos = set()
actual = None
for linea in sys.stdin:
    campos = linea.rstrip("\r\n").split("\t", 2)
    if len(campos) != 3 or campos[:2] != ["Pint + Pest", "Pest"]:
        continue
    linea = re.sub(r"\x1b\[[0-9;]*m", "", campos[2])
    linea = re.sub(r"^\d{4}-\d\d-\d\dT\S+\s+", "", linea).strip()
    if modo == "rojo":
        vistos_rojos.update(m for m in rojos if m in linea)
        continue
    encabezado = re.match(r"^(PASS|WARN|FAIL|NOTI|DEPR|TODO)\s+(\S+)", linea)
    if encabezado:
        nombre = re.fullmatch(r"(?:P\\)?Tests\\Generador\\Modulos\\Mantenciones\\(\w+)", encabezado[2])
        actual = nombre[1] if nombre and nombre[1] in esperados else None
        if actual:
            if encabezado[1] != "PASS" or actual in vistos:
                sys.exit(f"Clase sin PASS único: {actual}")
            vistos.add(actual)
        continue
    if actual is None or not linea:
        continue
    if linea.startswith("✓ "):
        cuentas[actual] += 1
        if actual == "PortabilidadDeMigracionesTest":
            aprobados.update(m for m in motores if m in linea)
    elif linea[0] in "!⨯✗×↷-":
        sys.exit(f"Caso sin aprobación en {actual}")

if modo == "rojo":
    if vistos_rojos != rojos:
        sys.exit("Falta el rojo funcional de algún motor")
    for mensaje in sorted(rojos):
        print(mensaje)
else:
    if vistos != set(esperados) or cuentas != esperados:
        print("Conteos por clase incompletos", file=sys.stderr)
        sys.exit(1)
    if aprobados != {"MariaDB": 1, "PostgreSQL": 1}:
        sys.exit("Falta el PASS individual de algún motor")
    for nombre, cantidad in esperados.items():
        print(f"{nombre}: {cantidad} passed")
    print("Portabilidad: MariaDB passed; PostgreSQL passed")
    print(f"Mantenciones: {sum(cuentas.values())} passed")
PY
)
gh run view "$run" -R "$repo" --job "$job" --log | python3 -c "$analizador" "$modo"
test "$(git -C "$checkout" rev-parse HEAD)" = "$head"
if [[ "$modo" == verde ]]; then
    test "$(gh pr view "$pr" -R "$repo" --json headRefOid -q .headRefOid)" = "$head"
    printf 'HEAD=%s headRefOid=%s CI.headSha=%s run=%s job=%s PR=%s\n' "$head" "$ref" "$ci_sha" "$run" "$job" "$pr"
    printf 'CI acreditado para %s\n' "$head"
else
    printf 'fase=%s HEAD=%s CI.headSha=%s run=%s job=%s\n' "$modo" "$head" "$ci_sha" "$run" "$job"
fi
BASH
)
    printf -v invocacion 'bash -c %q _ %q %q %q %q %q %q %q' \
        "$comprobacion" "$modo" "$pr" "$repo" "$rama" "$checkout" "$sha" "$run"
    verificador="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh"
    registro=.superpowers/minimax/modulo-mantenciones/verificacion.txt
    case "$modo" in
        rojo)
            bash "$verificador" modulo-mantenciones 4 --rojo \
                "if $invocacion; then exit 2; else exit 0; fi"
            tail -n 1 "$registro" | grep -F '### VERIFICAR fin tarea=4 rojo=1 exit=2'
            ;;
        parcial)
            bash "$verificador" modulo-mantenciones 4 "$invocacion"
            ;;
        verde)
            for tarea in 1 2 3 4 5 6 7 final; do
                bash "$verificador" modulo-mantenciones "$tarea" "$invocacion"
            done
            ;;
        *) exit 64 ;;
    esac
)
```

Ejecuta `mant_ci rojo` con el commit rojo publicado. Ejecuta `mant_ci parcial` con el verde publicado si queda pendiente el presupuesto acumulado. Una vez cumplido el presupuesto, lee el número del PR nuevo y ejecuta `read -r pr_entrega` seguido de `mant_ci verde "$pr_entrega"`.

**Aceptación de entrega.** Los ocho bloques verdes identifican el mismo SHA, PR, run y job. Cada bloque contiene los ocho conteos definidos en `esperados`, los dos motores aprobados, `Mantenciones: 177 passed`, `CI acreditado para <SHA>` y `exit=0`. En particular, `tarea=6` y `tarea=final` contienen `MigracionesDelModuloTest: 33 passed`. Conserva los checks existentes del PR y el historial del registro. Si cambia el SHA, ejecuta de nuevo la acreditación para ese SHA.

## Cambios al plan

- El destino cambia a un PR de seguimiento porque el PR 185 ya se fusionó. La igualdad exigida entre `HEAD`, `headRefOid` y `CI.headSha` se conserva. El run manual del SHA publicado se suma a los checks normales del nuevo PR.
- El rojo de portabilidad usa un commit de prueba separado, con una sola línea retirada. El rojo de checklist exige listado previo del dataset y el código de salida exacto. Así se distinguen los fallos funcionales de los fallos de preparación.
- La primera unidad mantiene los conteos sellados y reduce la expansión del lector y del validador. Como el delta heredado ya mide 40.309 bytes, la reducción acumulada adicional queda para una segunda unidad si el recorte indicado resulta insuficiente. Se mantienen las dos mediciones y el límite de 20.000 bytes desde `5e68f475`. En ese caso, `parcial` acredita el avance y el cierre queda pendiente.
- Los fallos de carpeta de la revisión 1 y el punto 9 de la revisión 2 se comprueban con la tarea 7. La tarea 4 cubre la portabilidad pendiente de ambas revisiones. Las tareas 2, 5 y 6 conservan las regresiones de la revisión 2. Las tareas 3 y 7 corrigen la evidencia. La revisión 3 queda cubierta por las tareas 3, 4, 5 y 7 y por la compuerta acumulada.
- La investigación fue de solo lectura. El historial Git confirma el merge del PR anterior. La ejecución nueva de CI y los rojos quedan por acreditar. El CLI de este entorno carece de sesión para consultar el PR remoto.

## Fuera de alcance

- La compactación acumulada adicional, si la primera unidad supera el límite desde `5e68f475`, requiere un plan separado antes del cierre.
- Pantallas, Filament, Inertia, app de terreno, fichas públicas, QR, informes, fotos persistidas, agenda, ARCOP, Eloquent, escrituras del importador, secuencia persistida y FK externas pendientes.
- Cambios a migraciones existentes, dependencias, configuración de CI, generador, otros módulos y pruebas generales. Conserva `CHANGELOG.md` ya fusionado.
- Pest de carpeta o de suite en local, contenedores, `test-aislado.sh`, `carga-segura`, Pint, PHPStan y escáneres locales. Las ejecuciones locales de Pest quedan limitadas al caso aislado de la tarea 3 y a los dos filtros de la tarea 5. CI ejecuta los controles del proyecto.
- Lectura o modificación de `.env`, archivos de credenciales, llaves y archivos SOPS descifrados. La evidencia se anexa únicamente con `verificar.sh`.

PLAN_LISTO
## Diagnóstico

- El PR 185 ya se fusionó. El commit `14b3c72d`, ancestro de `origin/develop`, registra ese merge y tiene `fc237b8d` como segundo padre. El worktree de corrección está en `480d21e7`. La igualdad con el head del PR 185 no puede acreditar una entrega nueva. La corrección necesita un PR de seguimiento.
- El árbol actual ya contiene el esqueleto, las máquinas, el dominio de cierre, las diez migraciones y el importador puro. También contiene las regresiones de lectura, referencias, numeración, severidad, minutos, historial y hora estricta de la revisión 2. El diff completo de `5e68f475` a `480d21e7` mide **40.309 bytes** y todavía falta `PortabilidadDeMigracionesTest.php`.
- La portabilidad existente migra y revierte el proyecto en ambas conexiones. `Arranque::migrarDesdeCero()` carga `man_*` en la conexión predeterminada. Por eso los 33 casos de `MigracionesDelModuloTest.php` no prueban PostgreSQL. Su guarda puede omitirlos fuera de CI. `tests/Feature/MigracionesPortablesTest.php:39,99`, `tests/Generador/Modulos/Mantenciones/Arranque.php:61–79`, `tests/Generador/Modulos/Mantenciones/MigracionesDelModuloTest.php:29–50`.
- `revisarId()` devuelve `null` en la segunda aparición de un ID. `visitas()` usa ese retorno para decidir si valida el formato. Además, `anotarVentana()` acepta la respuesta de `referenciaRota()` cuando falta el índice de técnicos, y `visitas()` mezcla los traslapes con todos los errores antes de ordenarlos. `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php:121,267,291–305,318–329,479–483`.
- `LectorDeRespaldo` ya hace la apertura no bloqueante, comprueba identidad y tipo, y decodifica conservando la distinción entre objetos y listas. Los métodos de inspección de ruta, enlace y colecciones repiten comprobaciones que pueden reducirse conservando su orden y sus códigos. `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php:46–137,142–291`.
- El rojo histórico terminó en `DatasetMissing`. El cierre posterior registró `175 warnings` y `423 assertions`, y volvió a lanzar verificaciones locales de carpeta y PHPStan. El archivo de cierre actual sí contiene el caso `punto pendiente`. `.superpowers/minimax/modulo-mantenciones/verificacion.txt:744,4152–4154`, `tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php:56–71`.
- El worktree tiene Laravel `13.42.0`, Pest `4.7.8` y Collision `8.9.5`. `origin/develop` en `66d9552c` fija Laravel `13.46.0` con las mismas versiones de Pest y Collision. Allí, `CI` ofrece `workflow_dispatch`, ambos motores y el paso `Pest` del job `Pint + Pest`. Su checkout usa el ref del evento. Una ejecución manual desde la rama publicada permite verificar el SHA exacto, además de los checks del PR. `composer.lock`, `origin/develop:.github/workflows/ci.yml:23–27,116–175,287–293`.

## Patrones de diseño (Refactoring Guru)

**No**. Las correcciones ajustan contratos existentes del respaldo v1, reutilizan `VentanaDeVisita` y ejercitan el migrador de Laravel directamente.

## Tarea 1: conservar el esqueleto y preparar el seguimiento

**Archivos a crear o modificar.** Ninguno en esta tarea. Conserva el árbol `presets/modulos/mantenciones` y sus pruebas a partir de `480d21e7`, incluido el módulo deshabilitado por defecto y el `CHANGELOG.md` ya fusionado.

El coordinador prepara el seguimiento desde `origin/develop`, usando un worktree aparte. Ejecuta desde el worktree original. El primer `git diff --exit-code` acredita que los archivos de partida del módulo coinciden con los de `develop`. Si falla, detén el traslado y revisa esos cambios con el arquitecto.

```bash
set -euo pipefail
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
git fetch origin develop
git diff --exit-code 5e68f475^ origin/develop -- \
  presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones
git worktree add -b fix/mantenciones-revision-3 \
  ../hefesto-scaffold-mantenciones-revision-3 origin/develop
git diff --binary 5e68f475^ 480d21e7 -- \
  presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones |
  git -C ../hefesto-scaffold-mantenciones-revision-3 apply --index
git -C ../hefesto-scaffold-mantenciones-revision-3 diff --cached --check
git -C ../hefesto-scaffold-mantenciones-revision-3 commit \
  -m 'fix(mantenciones): incorpora las correcciones del respaldo y la guarda de pruebas'
```

**Prueba y aceptación.** `git diff --exit-code` y `git diff --cached --check` salen con código `0` y sin salida. Usa el [test íntegro de máquinas](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/MaquinasTest.php). La tarea 7 acredita `MaquinasTest: 7 passed`. Mantén `habilitado => false`.

## Tarea 2: conservar la validación estricta de hora

**Archivos a crear o modificar.** Ninguno. `presets/modulos/mantenciones/src/Dominio/VentanaDeVisita.php` ya usa `'/\A(\d{2}):(\d{2})\z/'`. Conserva las capturas, códigos, límites y fórmula de traslape, además del calendario de Santiago y las fechas ISO.

**Prueba ya entregada.** Conserva este caso dentro de `tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php`.

```php
it('rechaza una hora con salto de línea final', function (): void {
    expect(fn () => VentanaDeVisita::desde("09:00\n", 30))
        ->toThrow(VisitaInvalida::class, 'hora:formato');
});
```

**Verificación y aceptación.** Ejecuta la comprobación de CI de la tarea 7. Su salida debe incluir `ReglasDeFechaYVentanaTest: 32 passed`.

## Tarea 3: reproducir el rojo de checklist con el dataset cargado

**Archivos versionados a crear o modificar.** Ninguno. Conserva el [test íntegro de cierre](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php:56) y las clases de `2e5b028b`. El siguiente bloque crea un solo archivo de test y una copia del enum, ambos temporales. Usa Pest sin la configuración de Laravel, registra el iterable en el mismo `it()` y comprueba la resolución del caso con `--list-tests` antes de ejecutar el cuerpo.

Ejecuta el bloque desde el worktree original. La última comprobación exige `exit=2` en el bloque anexado. `verificar.sh --rojo` por sí solo acepta cualquier salida distinta de cero.

```bash
set -euo pipefail
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones
comando=$(cat <<'BASH'
set -u
tmp=$(mktemp -d "$PWD/mant-checklist.XXXXXX") || exit 0
trap 'rm -rf -- "$tmp"' EXIT
src=presets/modulos/mantenciones/src/Dominio
git cat-file -e '2e5b028b^{commit}' || exit 0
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

it('construye un punto de checklist', function (ResultadoPunto $resultado): void {
    expect(new PuntoDeChecklist('Punto 1', $resultado, null))->toBeInstanceOf(PuntoDeChecklist::class);
})->with([
    'punto pendiente' => [ResultadoPunto::Pendiente],
]);
PHP

pest=(./vendor/bin/pest --no-configuration --do-not-cache-result --colors=never
      "--test-directory=${tmp##*/}" "$tmp/RojoDeChecklistTest.php")
lista=$("${pest[@]}" --list-tests 2>&1) || exit 0
if [[ "$lista" != *'punto pendiente'* || "$lista" == *DatasetMissing* ]]; then
    printf '%s\n' 'El listado de Pest no resolvió el dataset'
    exit 0
fi
printf '%s\n' 'Dataset cargado: punto pendiente'

salida=$("${pest[@]}" 2>&1)
codigo=$?
clase='Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found'
if [[ "$codigo" == 2 && "$salida" == *'punto pendiente'* && "$salida" != *DatasetMissing* ]] &&
    grep -Fq "$clase" <<<"$salida" &&
    grep -Eq 'Tests:[[:space:]]+1 failed([^[:digit:]]|$)' <<<"$salida"; then
    printf '%s\n' "$clase" 'Tests: 1 failed'
    exit 2
fi
printf '%s\n' 'El rojo aislado no cumple el contrato'
exit 0
BASH
)
printf -v literal '%q' "$comando"
bash "$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh" \
  modulo-mantenciones 3 --rojo "bash -c $literal"
tail -n 1 .superpowers/minimax/modulo-mantenciones/verificacion.txt |
  grep -F '### VERIFICAR fin tarea=3 rojo=1 exit=2'
```

**Aceptación.** El bloque contiene `Dataset cargado: punto pendiente`, la clase ausente, `Tests: 1 failed` y `tarea=3 rojo=1 exit=2`. El CI de la tarea 7 acredita `CierreYEstadoDeEquipoTest: 16 passed` para el archivo original.

## Tarea 4: acreditar las diez migraciones en los dos motores

**Crear** `tests/Generador/Modulos/Mantenciones/PortabilidadDeMigracionesTest.php`. Conserva `Arranque.php`, las diez migraciones y los archivos de pruebas existentes. La conexión de cada dataset usa el servicio de portabilidad del CI y una base distinta de la base predeterminada. Laravel fija temporalmente la conexión predeterminada del migrador mediante `usingConnection()`. Usa `--path` para que el rollback solo considere el directorio del módulo.

**Test completo.**

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Mantenciones\Arranque;

it('crea y revierte las diez tablas de mantenciones', function (string $motor, string $driver, string $prefijo, string $puerto): void {
    $leer = static fn (string $clave, string $defecto): string => (string) (getenv($prefijo.'_'.$clave) ?: $defecto);
    $host = $leer('HOST', '');
    if (seOmitePorHerramientaAusente($host === '' ? $prefijo.'_HOST' : null)) {
        test()->markTestSkipped('Falta el host de portabilidad.');
    }

    $base = $leer('DATABASE', 'sistema_portabilidad_test');
    expect(str_ends_with($base, '_test'))->toBeTrue()
        ->and($base)->not->toBe(DB::connection()->getDatabaseName());

    $conexion = 'mant_portabilidad_'.$driver;
    config()->set("database.connections.{$conexion}", [
        'driver' => $driver,
        'host' => $host,
        'port' => $leer('PORT', $puerto),
        'database' => $base,
        'username' => $leer('USERNAME', 'sistema'),
        'password' => $leer('PASSWORD', ''),
        'charset' => $driver === 'pgsql' ? 'utf8' : 'utf8mb4',
        'prefix' => '',
        ...($driver === 'pgsql' ? ['search_path' => 'public'] : ['collation' => 'utf8mb4_unicode_ci']),
    ]);

    $opciones = ['--database' => $conexion, '--force' => true, '--no-interaction' => true];
    $modulo = $opciones + ['--path' => [Arranque::RUTA_MIGRACIONES]];

    try {
        expect(Artisan::call('migrate:fresh', $opciones))->toBe(0);
        $esquema = Schema::connection($conexion);
        $tablas = fn (): array => array_values(array_filter(Arranque::TABLAS, $esquema->hasTable(...)));
        expect($esquema->hasTable('users'))->toBeTrue();
        expect($tablas())->toBe([]);

        expect(Artisan::call('migrate', $modulo))->toBe(0);
        $presentes = $tablas();
        expect($presentes)->toBe(Arranque::TABLAS, 'Portabilidad '.$motor.' presentes='.json_encode($presentes).' esperadas=10');

        expect(Artisan::call('migrate:rollback', $modulo))->toBe(0);
        expect($tablas())->toBe([]);
        expect($esquema->hasTable('users'))->toBeTrue();
    } finally {
        DB::purge($conexion);
    }
})->with([
    'MariaDB' => ['MariaDB', 'mariadb', 'PORTABILIDAD_MARIADB', '3306'],
    'PostgreSQL' => ['PostgreSQL', 'pgsql', 'PORTABILIDAD_PGSQL', '5432'],
]);
```

**Secuencia obligatoria del rojo y verde.**

1. Guarda el archivo completo. Quita temporalmente **solo** `expect(Artisan::call('migrate', $modulo))->toBe(0);`. Deja la expectativa de las diez tablas y el rollback tal como están. Crea un commit con esa versión. Publícalo por avance rápido en `fix/mantenciones-revision-3`, antes de abrir el PR. Ejecuta la fase `rojo` de la tarea 7 desde el carril original.
2. Exige `Portabilidad MariaDB presentes=[] esperadas=10` y `Portabilidad PostgreSQL presentes=[] esperadas=10`, en el paso `Pest` fallido de ese SHA, y `tarea=4 rojo=1 exit=2`. Esos mensajes solo se alcanzan después de crear el esquema del proyecto, verificar `users` y comprobar que `man_*` empieza vacío.
3. Restituye exactamente la línea retirada en un commit posterior. En CI exige `MigracionesEstaticasTest: 5 passed`, `MigracionesDelModuloTest: 33 passed`, `PortabilidadDeMigracionesTest: 2 passed` y un caso aprobado por motor. Cada caso comprueba las diez tablas tras `migrate`, cero tras `rollback` y `users` antes y después. Conserva la cobertura existente de columnas, índices, FK compuestas, aislamiento y esquema parcial.

## Tarea 5: corregir los tres bordes del validador y reducir el lector

**Modificar.**

- `presets/modulos/mantenciones/src/Importacion/ValidadorDeEstado.php`
- `presets/modulos/mantenciones/src/Importacion/LectorDeRespaldo.php`
- `tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php`

**TDD.** Sustituye únicamente los dos bloques `it()` homónimos por los siguientes. Se conservan los cinco datasets de M5 y el caso de referencia a visita inválida, con sus expectativas originales. Las tres nuevas expectativas se ejecutan dentro de esos casos, de modo que el conteo de 64 se conserva.

```php
it('rechaza la referencia del incidente a un id de visita inválido', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['id'] = '03002';
    $estado['incidents'][0]['visitId'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'incidents[0].visitId:referencia',
    ]);

    $estado['visits'][2]['id'] = '03002';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[1].id:formato',
        'visits[2].id:duplicado',
        'visits[2].id:formato',
        'incidents[0].visitId:referencia',
    ]);
});

it('aplica M5 a ventanas del respaldo', function (string $hora, string $tecnico, string $fecha, string $estadoVisita, array $errores): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][] = array_replace($estado['visits'][2], [
        'id' => '3004', 'time' => $hora, 'technicianId' => $tecnico,
        'date' => $fecha, 'status' => $estadoVisita, 'duration' => 30,
    ]);

    expect(ValidadorDeEstado::validar($estado))->toBe($errores);
    if ($errores === []) {
        return;
    }

    $sinTecnicos = $estado;
    unset($sinTecnicos['technicians']);
    expect(ValidadorDeEstado::validar($sinTecnicos))->toBe(['technicians:no_es_lista']);

    $estado['visits'][] = array_replace($estado['visits'][0], ['id' => '3005', 'priority' => 'Otra']);
    $estado['incidents'][0]['severity'] = 'Otra';

    expect(ValidadorDeEstado::validar($estado))->toBe([
        'visits[4].priority:valor',
        'visits[3].time:traslape',
        'incidents[0].severity:valor',
    ]);
})->with([
    'traslape' => ['16:30', 't1', '2026-12-05', 'En curso', ['visits[3].time:traslape']],
    'contiguas' => ['17:00', 't1', '2026-12-05', 'En curso', []],
    'otro técnico' => ['16:30', 't2', '2026-12-05', 'En curso', []],
    'otro día' => ['16:30', 't1', '2026-12-06', 'En curso', []],
    'cerrada' => ['16:30', 't1', '2026-12-05', 'Completada', []],
]);
```

**Cambios en el validador.**

1. En `revisarId(...): ?string`, dentro de `if (isset($ids[$id]))`, conserva el código `.id:duplicado` y `$ids[$id] = false`. Cambia `return null;` por `return $id;`. La primera aparición sigue asignando `true`. Los únicos retornos `null` son IDs no textuales o vacíos según su normalización. Conserva en `visitas()` la comprobación `preg_match('/\A[1-9]\d{0,8}\z/', $id) !== 1` y `$ids[$id] = false`. Así se evalúa el formato en todas las apariciones y se preserva la exclusión del índice referenciable.
2. En `anotarVentana()`, cambia la guarda de técnico a `if ($tecnicos === null || self::referenciaRota($visita['technicianId'] ?? null, $tecnicos)) { return; }`. Conserva la supresión de errores de referencia en `referenciaRota()`, la fecha válida, los estados abiertos, la clave normalizada y el barrido de la ventana que termina más tarde.
3. En `visitas()`, elimina `$erroresDeVisita` y `$codigos`. Pasa `$errores` directamente a `revisarId()` y `detalleDeVisita()` y añade a `$errores` cada código de fila en el lugar donde se generaba. Elimina el `usort()` de errores y sus dos bucles de recolección. Después del `foreach` de visitas y antes de devolver el índice, deja solo:

```php
foreach (self::traslapes($ventanas) as $codigo) {
    $errores[] = $codigo;
}
```

Conserva `ksort($traslapes)` dentro de `traslapes()`. `validar()` llama después a `incidentes()`.

**Recorte del lector.**

- Integra `revisarRuta()` en `leer()` antes de `fopen`. Agrupa los patrones de esquema en `'/\A(?:[a-z][a-z0-9+.-]*:\/\/|data:)/i'`. Conserva el rechazo de ruta vacía y NUL, `clearstatcache(true, $ruta)` y la condición de archivo regular con `($enlace['mode'] & 0170000) === 0100000`. Conserva la única apertura `@fopen($ruta, 'rbn')`, `leerAcotado()` con comparación de tipo, `dev` e `ino`, `tomarBytes()` y el `finally`. Quita el método `revisarRuta()` y los dos patrones constantes previos.
- Deja `estadoDelSobre()` a cargo de sus tres controles del sobre y con retorno `void`. En `estadoDe()` usa `$estado = $datos` cuando no hay `state`; cuando la propiedad existe, exige `\stdClass`, llama a `estadoDelSobre($datos, $estado)` y continúa por el mismo camino que el estado suelto. Ese camino ejecuta `exigirFormatoYVersion($estado)`, `exigirFormaDeListas($estado)` y `return self::aArrays($estado);`. Conserva `json_decode($bytes, false, 64, JSON_THROW_ON_ERROR)` y todos los códigos.
- En `exigirFormaDeListas()`, conserva primero el recorrido de colecciones raíz. Después de ese recorrido, sustituye `self::elementos($estado, 'templates')` y `self::elementos($estado, 'visits')` por `($estado->templates ?? [])` y `($estado->visits ?? [])`. Elimina `elementos()`. Después de validar los cuatro campos de cada visita, recorre `$visita->history ?? []` directamente. Todo campo presente y distinto de una lista ya habría lanzado su error de forma. Conserva la comprobación `is_array($entrada)` con `.history[j]:no_es_objeto`. Conserva la conversión recursiva de `\stdClass` y arrays, el hash de los bytes originales y las demás formas de error.
- Conserva íntegros `Fixtures/AperturaVigilada.php` y los tests existentes de apertura, lectura acotada, forma JSON, fotos y centinelas.

**Verificación y aceptación.** Para el rojo de los dos bloques modificados, los únicos comandos locales de esta tarea son los siguientes. Espera `exit=1` o `exit=2` con diferencias en las listas esperadas. Antes de corregir, el ID repetido carece de `visits[2].id:formato` y el caso sin técnicos incluye un traslape extra. Tras corregir la guarda, ejecuta de nuevo el filtro de M5 antes de corregir el orden para observar la diferencia de secuencia.

```bash
./vendor/bin/pest tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php --filter='referencia del incidente a un id de visita inválido'
./vendor/bin/pest tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php --filter='aplica M5 a ventanas del respaldo'
```

El CI de la tarea 7 acredita `LectorYValidadorDeRespaldoTest: 64 passed`.

## Tarea 6: conservar el mapeo y acreditar las migraciones junto al importador

**Archivos a crear o modificar.** Ninguno. `PlanDeImportacion.php:163,265–271` ya usa `max([3000, ...$numeros]) + 1` y convierte el ID de visita validado con `(int) $id`. Conserva la cuadratura, los DTO, los 16 campos personales, el procesamiento de fotos y `RespaldoInvalido('estado:invalido')`.

**Prueba íntegra ya entregada.** Usa [PlanDeImportacionTest.php](/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones/tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php:125), incluidos `3001` con visitas vacías, `1000000000` con el máximo ID, la normalización de referencias, los tres rechazos con código exacto y la opcionalidad de los minutos.

**Verificación y aceptación.** Ejecuta la fase `verde` de la tarea 7. En el mismo bloque `tarea=6 rojo=0 exit=0` exige `PlanDeImportacionTest: 18 passed` y `MigracionesDelModuloTest: 33 passed`, junto a los demás conteos y los tres SHA iguales.

## Tarea 7: vincular CI y evidencia al SHA de entrega

**Archivos a crear o modificar.** Ninguno versionado. `verificar.sh` anexa al registro y espejo existentes. Ejecuta los comandos de evidencia desde el worktree original para conservar el ID del carril. El `HEAD` comprobado es el del worktree de seguimiento.

**Preparación.**

- Para `rojo`, publica el commit descrito en la tarea 4. Para `verde`, publica el commit verde después de completar las tareas 4 y 5 y comprobar el presupuesto. Usa `git push -u origin HEAD:refs/heads/fix/mantenciones-revision-3` desde el seguimiento, sin forzar. Abre un PR nuevo hacia `develop` para el verde. El coordinador anota el número que asigna GitHub.
- Desde el seguimiento, ejecuta la compuerta de tamaño. La primera cifra mide esta unidad sobre el árbol revisado. La segunda aplica el criterio acumulado de la revisión 3. La lista autorizada de archivos del PR se limita a los dos directorios del módulo indicados, y se comprueba con `git diff --name-only origin/develop...HEAD`.

```bash
set -euo pipefail
git diff --check origin/develop...HEAD
test -z "$(git status --porcelain)"
for base in 480d21e7 5e68f475; do
    bytes=$(git diff --no-ext-diff --no-textconv --no-color "$base" HEAD -- \
      presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones | wc -c)
    printf '%s: %s bytes\n' "$base" "$bytes"
    test "$bytes" -lt 20000
done
```

Si el acumulado sigue en 20.000 bytes o más, conserva el rojo y usa la fase `parcial` para acreditar los tests de esta unidad. El cierre queda pendiente de la reducción acumulada. Reserva `verde` y `tarea=final` para el SHA que cumple ambas compuertas.

**Verificación ejecutable.** Ejecuta este bloque una vez para preparar la función en Bash. Las llamadas del final indican qué ejecutar en cada fase. Los logs de GitHub pasan directamente al analizador. El registro recibe solo metadatos, conteos y mensajes sintéticos del test. [GitHub CLI para seleccionar runs y ver logs](https://cli.github.com/manual/gh_run_list), [formato de las líneas de log](https://github.com/cli/cli/blob/v2.106.0/pkg/cmd/run/view/view.go#L537).

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones

mant_ci() (
    set -euo pipefail
    modo=$1
    pr=${2:-0}
    repo=Hefesto-spa/hefesto-scaffold
    rama=fix/mantenciones-revision-3
    checkout=$(realpath ../hefesto-scaffold-mantenciones-revision-3)
    sha=$(git -C "$checkout" rev-parse HEAD)
    test -z "$(git -C "$checkout" status --porcelain)"
    remoto=$(git -C "$checkout" ls-remote --exit-code origin "refs/heads/$rama" | cut -f1)
    test "$remoto" = "$sha"

    if [[ "$modo" == verde ]]; then
        [[ "$pr" =~ ^[0-9]+$ && "$pr" != 0 && "$pr" != 185 ]]
        for base in 480d21e7 5e68f475; do
            bytes=$(git -C "$checkout" diff --no-ext-diff --no-textconv --no-color "$base" "$sha" -- \
              presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones | wc -c)
            test "$bytes" -lt 20000
        done
        gh pr view "$pr" -R "$repo" --json headRefOid,headRefName,baseRefName,state |
            jq -e --arg sha "$sha" --arg rama "$rama" \
                '.state=="OPEN" and .baseRefName=="develop" and .headRefName==$rama and .headRefOid==$sha' >/dev/null
        gh pr checks "$pr" -R "$repo" --watch --fail-fast >/dev/null
    fi

    gh workflow run ci.yml -R "$repo" --ref "$rama" >/dev/null
    run=
    for intento in {1..30}; do
        run=$(gh run list -R "$repo" --workflow ci.yml --event workflow_dispatch \
            --branch "$rama" --commit "$sha" --limit 1 --json databaseId |
            jq -r '.[0].databaseId // empty')
        [[ "$run" =~ ^[0-9]+$ ]] && break
        sleep 5
    done
    [[ "$run" =~ ^[0-9]+$ ]]
    gh run watch "$run" -R "$repo" --interval 15 >/dev/null

    comprobacion=$(cat <<'BASH'
set -euo pipefail
modo=$1
pr=$2
repo=$3
rama=$4
checkout=$5
sha=$6
run=$7
head=$(git -C "$checkout" rev-parse HEAD)
test "$head" = "$sha"
if [[ "$modo" == verde ]]; then
    ref=$(gh pr view "$pr" -R "$repo" --json headRefOid,headRefName,baseRefName,state |
        jq -er --arg rama "$rama" \
            'select(.state=="OPEN" and .baseRefName=="develop" and .headRefName==$rama) | .headRefOid')
    test "$ref" = "$head"
fi
resultado=success
[[ "$modo" != rojo ]] || resultado=failure
info=$(gh run view "$run" -R "$repo" --json headSha,event,workflowName,status,conclusion,jobs)
ci_sha=$(jq -er --arg sha "$sha" --arg resultado "$resultado" '
    select(.headSha==$sha and .event=="workflow_dispatch" and .workflowName=="CI"
        and .status=="completed" and .conclusion==$resultado) | .headSha' <<<"$info")
job=$(jq -er --arg resultado "$resultado" '
    [.jobs[] | select(.name=="Pint + Pest" and .conclusion==$resultado
        and any(.steps[]; .name=="Pest" and .conclusion==$resultado)) | .databaseId] |
    select(length==1) | .[0]' <<<"$info")

analizador=$(cat <<'PY'
import collections
import re
import sys

modo = sys.argv[1]
esperados = {
    "MaquinasTest": 7, "ReglasDeFechaYVentanaTest": 32,
    "CierreYEstadoDeEquipoTest": 16, "MigracionesEstaticasTest": 5,
    "MigracionesDelModuloTest": 33, "PortabilidadDeMigracionesTest": 2,
    "LectorYValidadorDeRespaldoTest": 64, "PlanDeImportacionTest": 18,
}
motores = ("MariaDB", "PostgreSQL")
rojos = {f"Portabilidad {m} presentes=[] esperadas=10" for m in motores}
vistos_rojos = set()
cuentas = collections.Counter()
aprobados = collections.Counter()
vistos = set()
actual = None
for linea in sys.stdin:
    campos = linea.rstrip("\r\n").split("\t", 2)
    if len(campos) != 3 or campos[:2] != ["Pint + Pest", "Pest"]:
        continue
    linea = re.sub(r"\x1b\[[0-9;]*m", "", campos[2])
    linea = re.sub(r"^\d{4}-\d\d-\d\dT\S+\s+", "", linea).strip()
    if modo == "rojo":
        vistos_rojos.update(m for m in rojos if m in linea)
        continue
    encabezado = re.match(r"^(PASS|WARN|FAIL|NOTI|DEPR|TODO)\s+(\S+)", linea)
    if encabezado:
        nombre = re.fullmatch(r"(?:P\\)?Tests\\Generador\\Modulos\\Mantenciones\\(\w+)", encabezado[2])
        actual = nombre[1] if nombre and nombre[1] in esperados else None
        if actual:
            if encabezado[1] != "PASS" or actual in vistos:
                sys.exit(f"Clase sin PASS único: {actual}")
            vistos.add(actual)
        continue
    if actual is None or not linea:
        continue
    if linea.startswith("✓ "):
        cuentas[actual] += 1
        if actual == "PortabilidadDeMigracionesTest":
            aprobados.update(m for m in motores if m in linea)
    elif linea[0] in "!⨯✗×↷-":
        sys.exit(f"Caso sin aprobación en {actual}")

if modo == "rojo":
    if vistos_rojos != rojos:
        sys.exit("Falta el rojo funcional de algún motor")
    for mensaje in sorted(rojos):
        print(mensaje)
else:
    if vistos != set(esperados) or cuentas != esperados:
        print("Conteos por clase incompletos", file=sys.stderr)
        sys.exit(1)
    if aprobados != {"MariaDB": 1, "PostgreSQL": 1}:
        sys.exit("Falta el PASS individual de algún motor")
    for nombre, cantidad in esperados.items():
        print(f"{nombre}: {cantidad} passed")
    print("Portabilidad: MariaDB passed; PostgreSQL passed")
    print(f"Mantenciones: {sum(cuentas.values())} passed")
PY
)
gh run view "$run" -R "$repo" --job "$job" --log | python3 -c "$analizador" "$modo"
test "$(git -C "$checkout" rev-parse HEAD)" = "$head"
if [[ "$modo" == verde ]]; then
    test "$(gh pr view "$pr" -R "$repo" --json headRefOid -q .headRefOid)" = "$head"
    printf 'HEAD=%s headRefOid=%s CI.headSha=%s run=%s job=%s PR=%s\n' "$head" "$ref" "$ci_sha" "$run" "$job" "$pr"
    printf 'CI acreditado para %s\n' "$head"
else
    printf 'fase=%s HEAD=%s CI.headSha=%s run=%s job=%s\n' "$modo" "$head" "$ci_sha" "$run" "$job"
fi
BASH
)
    printf -v invocacion 'bash -c %q _ %q %q %q %q %q %q %q' \
        "$comprobacion" "$modo" "$pr" "$repo" "$rama" "$checkout" "$sha" "$run"
    verificador="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh"
    registro=.superpowers/minimax/modulo-mantenciones/verificacion.txt
    case "$modo" in
        rojo)
            bash "$verificador" modulo-mantenciones 4 --rojo \
                "if $invocacion; then exit 2; else exit 0; fi"
            tail -n 1 "$registro" | grep -F '### VERIFICAR fin tarea=4 rojo=1 exit=2'
            ;;
        parcial)
            bash "$verificador" modulo-mantenciones 4 "$invocacion"
            ;;
        verde)
            for tarea in 1 2 3 4 5 6 7 final; do
                bash "$verificador" modulo-mantenciones "$tarea" "$invocacion"
            done
            ;;
        *) exit 64 ;;
    esac
)
```

Ejecuta `mant_ci rojo` con el commit rojo publicado. Ejecuta `mant_ci parcial` con el verde publicado si queda pendiente el presupuesto acumulado. Una vez cumplido el presupuesto, lee el número del PR nuevo y ejecuta `read -r pr_entrega` seguido de `mant_ci verde "$pr_entrega"`.

**Aceptación de entrega.** Los ocho bloques verdes identifican el mismo SHA, PR, run y job. Cada bloque contiene los ocho conteos definidos en `esperados`, los dos motores aprobados, `Mantenciones: 177 passed`, `CI acreditado para <SHA>` y `exit=0`. En particular, `tarea=6` y `tarea=final` contienen `MigracionesDelModuloTest: 33 passed`. Conserva los checks existentes del PR y el historial del registro. Si cambia el SHA, ejecuta de nuevo la acreditación para ese SHA.

## Cambios al plan

- El destino cambia a un PR de seguimiento porque el PR 185 ya se fusionó. La igualdad exigida entre `HEAD`, `headRefOid` y `CI.headSha` se conserva. El run manual del SHA publicado se suma a los checks normales del nuevo PR.
- El rojo de portabilidad usa un commit de prueba separado, con una sola línea retirada. El rojo de checklist exige listado previo del dataset y el código de salida exacto. Así se distinguen los fallos funcionales de los fallos de preparación.
- La primera unidad mantiene los conteos sellados y reduce la expansión del lector y del validador. Como el delta heredado ya mide 40.309 bytes, la reducción acumulada adicional queda para una segunda unidad si el recorte indicado resulta insuficiente. Se mantienen las dos mediciones y el límite de 20.000 bytes desde `5e68f475`. En ese caso, `parcial` acredita el avance y el cierre queda pendiente.
- Los fallos de carpeta de la revisión 1 y el punto 9 de la revisión 2 se comprueban con la tarea 7. La tarea 4 cubre la portabilidad pendiente de ambas revisiones. Las tareas 2, 5 y 6 conservan las regresiones de la revisión 2. Las tareas 3 y 7 corrigen la evidencia. La revisión 3 queda cubierta por las tareas 3, 4, 5 y 7 y por la compuerta acumulada.
- La investigación fue de solo lectura. El historial Git confirma el merge del PR anterior. La ejecución nueva de CI y los rojos quedan por acreditar. El CLI de este entorno carece de sesión para consultar el PR remoto.

## Fuera de alcance

- La compactación acumulada adicional, si la primera unidad supera el límite desde `5e68f475`, requiere un plan separado antes del cierre.
- Pantallas, Filament, Inertia, app de terreno, fichas públicas, QR, informes, fotos persistidas, agenda, ARCOP, Eloquent, escrituras del importador, secuencia persistida y FK externas pendientes.
- Cambios a migraciones existentes, dependencias, configuración de CI, generador, otros módulos y pruebas generales. Conserva `CHANGELOG.md` ya fusionado.
- Pest de carpeta o de suite en local, contenedores, `test-aislado.sh`, `carga-segura`, Pint, PHPStan y escáneres locales. Las ejecuciones locales de Pest quedan limitadas al caso aislado de la tarea 3 y a los dos filtros de la tarea 5. CI ejecuta los controles del proyecto.
- Lectura o modificación de `.env`, archivos de credenciales, llaves y archivos SOPS descifrados. La evidencia se anexa únicamente con `verificar.sh`.

PLAN_LISTO
