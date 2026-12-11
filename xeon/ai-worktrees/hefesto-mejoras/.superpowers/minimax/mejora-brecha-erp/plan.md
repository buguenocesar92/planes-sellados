# Plan: motor de conciliación bancaria (módulo `conciliacion`, fase 1)

Spec: `docs/superpowers/specs/2026-12-01-mejora-brecha-erp-design.md` §4.3 (fase 1), §4.6 y §5.
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/mejoras-nucleo-specs`, worktree `~/ai-worktrees/hefesto-mejoras`.

**Estado de la verificación: rojo sin confirmar.**
- Por orden de César (1-dic), seguridad-graneros tiene prioridad hasta las ~22:15. Por eso no se corrieron pest, phpstan ni composer.
- Este worktree no tiene `vendor/`. El constructor corre `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress` antes de la Tarea 1, y solo si ningún otro carril lo está corriendo.
- Rojo esperado en las 5 tareas: `Class "Hefesto\Modulos\Conciliacion\…" not found`. Ninguna clase del módulo existe; `presets/modulos/` no existe en develop.

## Diagnóstico

- **No hay conciliación en el núcleo.** `grep -riE 'concilia|cartola'` sobre `app/`, `config/`, `routes/` y `presets/` no encuentra nada. El escritorio solo trae widgets de actividad: `app/Filament/Widgets/MovimientoReciente.php:24`.
- **`presets/modulos/` no existe en develop.**
  - El molde de módulo es el de Piezas comunes §4: `presets/modulos/<slug>/{README.md, config/, src/}` y namespace `Hefesto\Modulos\<Nombre>\`.
  - El arranque de tests es el de `origin/feature/req-nucleo:tests/Generador/Modulos/Requerimientos/Arranque.php`: `addPsr4` en tiempo de ejecución sobre el `ClassLoader` que devuelve `require base_path('vendor/autoload.php')`, y luego `app()->register(Provider)`.
- **Esta fase 1 no tiene base de datos ni tenant.** Evita depender de `comun`, que tiene plan sellado pero no está construido: no hay rama `feature/nucleo-comun` con código. Los montos son `int` en CLP con signo, la misma convención que `Dinero::clp`. Persistencia, tenant, `CifradoCast` y `BlindIndex` quedan para la fase 2.
- **RUT.**
  - `packages/hefesto-php/src/Chile/Rut.php` expone `tryParse(string): ?self` en :38 y `canonical(): string` en :173, que devuelve `"{cuerpo}-{dv}"`, sin ceros a la izquierda y con la `K` en mayúscula.
  - `parse` exige entre 7 y 9 caracteres limpios (:20). Por eso un RUT con ceros a la izquierda se recorta antes de llamarlo.
  - Lanza `Hefesto\Core\NucleoException` (`packages/hefesto-php/src/Core/`).
- **`hefesto/php` no está en el `composer.json` raíz, a propósito.** Así lo dicen `phpstan.neon:84-90` y `PaqueteDelNucleoNoViajaTest`; la raíz solo tiene `hefesto/laravel-shared`, `laravel-ui` y `laravel-candados` en `composer.lock`. Por eso:
  - (a) en los tests, `Arranque` registra en tiempo de ejecución `Hefesto\Chile\` y `Hefesto\Core\`, apuntando a `packages/hefesto-php/src/{Chile,Core}/`;
  - (b) PHPStan analiza `presets` (`phpstan.neon:36`) y no ve `Hefesto\Chile\Rut`. Hay que agregar `scanDirectories` con **solo** `packages/hefesto-php/src/Chile` y `packages/hefesto-php/src/Core`, dentro de un bloque **nuevo** `# >>> sólo-en-el-scaffold … # <<< sólo-en-el-scaffold` de `parameters:` (texto literal en la Tarea 1; así `tools/quitar-lo-del-generador.php` lo borra del proyecto generado, donde `packages/` no viaja). No se escanea `packages/hefesto-php/src` entero: eso haría visible `Hefesto\Declarativo\` y dejaría sin uso el `ignoreErrors` de `phpstan.neon:91-94`, lo que rompe PHPStan con «ignored error pattern was not matched». Si `nucleo-comun` ya agregó `scanDirectories`, se suman las dos rutas a esa lista y no se duplica la clave;
  - (c) el provider lanza `\LogicException('conciliacion necesita hefesto/php')` si `class_exists(\Hefesto\Chile\Rut::class)` es falso.
- **No usar `env()` en `config/conciliacion.php`.** larastan marca `env()` fuera del `config/` de la app (`noEnvCallsOutsideOfConfig`), y por eso `phpstan.neon` excluye `presets/rust-wasm/archivos/config`. Este config solo trae valores literales.
- **PHP 8.4** (`composer.json:15`; local, 8.4.28). `str_getcsv` sin `$escape` explícito está deprecado: se llama `str_getcsv($linea, $sep, '"', '')`.
- **Pest.** `tests/Pest.php:16-17` extiende `Tests\TestCase` en `Feature` y `Generador`, así que los tests de `tests/Generador/Modulos/Conciliacion/` arrancan la app. No tocan la base, pero el prefijo SQLite se deja igual para que los comandos sean uniformes y no dependan de MariaDB.
- **Datos de prueba.** Los RUT con DV válido se calcularon con el algoritmo módulo 11: `12345678-5`, `7654321-6`, `76543210-3`, `11111111-1` y `10000013-K`. `12345678-4` tiene el DV inválido.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? Sí: Strategy en las reglas de calce. Son 3 reglas de negocio (exacto, agrupado, probable), y la regla de conveniencia pide 3 o más.
- **Strategy** (https://refactoring.guru/es/design-patterns/strategy), revisada con `claude-arquitecto.sh patron strategy`. Su regla de conveniencia dice: «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.» Aquí hay 3 reglas de calce, cada una con su forma de buscar candidatos y su puntaje. Por eso se usa la interfaz `ReglaDeCalce` con `ReglaExacta`, `ReglaAgrupada` y `ReglaProbable`. El `Conciliador` las recibe como lista ordenada y no sabe cuál es cuál. Una regla nueva, como «tolerancia por comisión» en la fase 2, se agrega sin tocar el `Conciliador`.
- **Chain of Responsibility**, revisada con `claude-arquitecto.sh patron chain-of-responsibility`. Su regla de conveniencia dice: «Conveniente cuando la complejidad ciclomática supera las 10 ramas». No aplica: el `Conciliador` recorre la lista de reglas, ninguna regla delega en la siguiente y ninguna pasa de 10 ramas.
- `PerfilDeCartola` es configuración (datos), no una jerarquía. Un perfil por banco es una entrada de `config`, no una clase, así que no hay Strategy ahí.

## Global

- Namespace `Hefesto\Modulos\Conciliacion\`, carpeta `presets/modulos/conciliacion/`. No crea tablas.
- Tests en `tests/Generador/Modulos/Conciliacion/` (namespace `Tests\Generador\Modulos\Conciliacion`).
- PHPStan nivel 8, sin baseline nuevo ni `@phpstan-ignore`. La única excepción es el `scanDirectories` del Diagnóstico (b).
- Commits en español, con `git commit --only -- <rutas>` y sin atribución a IA.
- **Otros carriles** escriben en este mismo worktree: `mejora-rendimiento-nucleo`, `mejora-phpstan-baseline`, `mejora-i18n-nucleo` y `mejora-primer-uso`.
  - Solo se tocan las rutas de este plan.
  - `phpstan.neon` se edita con un cambio mínimo, solo el bloque `scanDirectories`. Si `mejora-phpstan-baseline` lo modificó, se integra sobre su versión y no se revierte nada ajeno.
- **Carga:** todo lo pesado (composer, pest, phpstan) va por `~/bin/carga-segura <nombre> -- <cmd>`.
  - No subir `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`.
  - Nunca `pkill -f` ni `pgrep -f`. Nada de docker.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de Pest: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.
- **Datos personales.** Ningún mensaje de excepción, error por fila ni salida de comando puede contener el texto de la glosa ni un RUT. Los tests lo verifican.

## Tarea 1 — Esqueleto, perfil de cartola y montos CLP

**Archivos:**
- `presets/modulos/conciliacion/README.md`, con:
  - qué trae la fase 1;
  - la instalación manual: autoload PSR-4 `Hefesto\Modulos\Conciliacion\` → `src/`, registrar el provider y requerir `hefesto/php`;
  - cómo escribir un perfil;
  - la advertencia de que las glosas traen datos personales de terceros.
- `presets/modulos/conciliacion/config/conciliacion.php`, sin `env()`:
```php
<?php

return [
    'ventana_dias' => 5,
    'max_partidas_agrupadas' => 3,
    'max_partidas_por_rut' => 12,
    'max_filas' => 20000,
    'max_bytes' => 5 * 1024 * 1024,
    'max_bytes_partidas' => 1024 * 1024,
    'perfiles' => [
        'generico' => [
            'separador' => ';',
            'filas_encabezado' => 1,
            'formato_fecha' => 'd/m/Y',
            'columnas' => ['fecha' => 0, 'glosa' => 1, 'referencia' => 2, 'cargo' => 3, 'abono' => 4, 'saldo' => 5],
        ],
    ],
];
```
- `src/ConciliacionServiceProvider.php`:
  - `register()` hace `mergeConfigFrom(__DIR__.'/../config/conciliacion.php', 'conciliacion')` y el chequeo de `hefesto/php` (Diagnóstico c);
  - `boot()` no hace nada todavía; la Tarea 5 registra el comando.
- `src/Cartola/MontoInvalido.php` (`\InvalidArgumentException`), `PerfilInvalido.php` (`\InvalidArgumentException`) y `CartolaDemasiadoGrande.php` (`\DomainException`).
- `src/Cartola/ParserDeMonto.php`, `final`, con `public static function clp(string $texto): ?int`:
  1. Quita espacios (incluido el NBSP `\xC2\xA0`) y `$`. Si queda vacío, devuelve `null`.
  2. Aplica `/\A(-)?(\d{1,3}(?:\.\d{3})+|\d+)(?:,(0+))?\z/`; si no calza, lanza `MontoInvalido('monto inválido')`.
  3. Quita los puntos. Si quedan más de 18 dígitos, lanza `MontoInvalido`. Devuelve un `int` con signo.
  4. Sin float y sin `intval` sobre un texto con decimales.
- `src/Cartola/PerfilDeCartola.php`, `final readonly`:
  - propiedades `string $nombre`, `string $separador`, `int $filasEncabezado`, `string $formatoFecha` y `array<string,int> $columnas`;
  - `static desdeArray(string $nombre, array $def): self`. Valida lo siguiente y, si algo falla, lanza `PerfilInvalido` con un mensaje fijo:
    - `separador`: exactamente 1 carácter;
    - `filas_encabezado`: un `int` ≥ 0;
    - `formato_fecha` ∈ `['d/m/Y', 'd-m-Y', 'Y-m-d']`;
    - `columnas` exige `fecha` y `glosa`, y además **o** `monto` **o** `cargo` + `abono`, nunca las dos formas;
    - las columnas opcionales son `referencia` y `saldo`; las claves fuera de las 7 conocidas se rechazan;
    - índices `int` ≥ 0, sin repetir.
  - `static desdeConfig(string $nombre): self`: si `config("conciliacion.perfiles.$nombre")` no es un array, lanza `PerfilInvalido("perfil desconocido: $nombre")`;
  - `usaMontoConSigno(): bool`.
- `phpstan.neon`: bloque **nuevo**, con este texto literal, dentro de `parameters:`, justo después del bloque de `paths:` (tras su `# <<< sólo-en-el-scaffold`) y antes de `excludePaths:`. Indentación de 4 espacios, sin tabulaciones, y sin la cadena `presets/` en el texto (el test `GeneradorNoLlevaPresetsAPhpstanTest` exige que no quede ninguna en el neon del proyecto generado):
```neon
    # >>> sólo-en-el-scaffold (tools/quitar-lo-del-generador.php lo quita del proyecto generado)
    # El módulo conciliacion usa `Hefesto\Chile\Rut` y `Hefesto\Core\NucleoException`.
    # La app raíz no instala `hefesto/php` a propósito, así que PHPStan solo las
    # ve si se le indica dónde. Solo estas dos carpetas: escanear todo
    # `packages/hefesto-php/src` dejaría sin uso el ignoreErrors de
    # `Hefesto\Declarativo\` y PHPStan fallaría con «ignored error pattern».
    scanDirectories:
        - packages/hefesto-php/src/Chile
        - packages/hefesto-php/src/Core
    # <<< sólo-en-el-scaffold
```
  Si otro carril ya agregó una clave `scanDirectories` (por ejemplo `nucleo-comun`), no se duplica: se suman las dos rutas a esa lista, dentro de su bloque.
- `tests/Generador/Modulos/Conciliacion/Arranque.php`: el código está abajo y se copia tal cual.

### `tests/Generador/Modulos/Conciliacion/Arranque.php`

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Conciliacion;

use Composer\Autoload\ClassLoader;
use Hefesto\Modulos\Conciliacion\ConciliacionServiceProvider;

/**
 * Registra el módulo y las partes de hefesto/php que usa (Chile y Core),
 * que la app raíz no instala a propósito. La fase 1 no usa base de datos.
 */
final class Arranque
{
    public const RUTA_MODULO = 'presets/modulos/conciliacion';

    private static bool $autoload = false;

    public static function registrarAutoload(): void
    {
        if (self::$autoload) {
            return;
        }
        /** @var ClassLoader $loader */
        $loader = require base_path('vendor/autoload.php');
        $loader->addPsr4('Hefesto\\Modulos\\Conciliacion\\', base_path(self::RUTA_MODULO.'/src/'));
        $loader->addPsr4('Hefesto\\Chile\\', base_path('packages/hefesto-php/src/Chile/'));
        $loader->addPsr4('Hefesto\\Core\\', base_path('packages/hefesto-php/src/Core/'));
        self::$autoload = true;
    }

    public static function preparar(): void
    {
        self::registrarAutoload();
        app()->register(ConciliacionServiceProvider::class);
    }
}
```

### Test de aceptación — `tests/Generador/Modulos/Conciliacion/PerfilYMontoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Conciliacion\Cartola\MontoInvalido;
use Hefesto\Modulos\Conciliacion\Cartola\ParserDeMonto;
use Hefesto\Modulos\Conciliacion\Cartola\PerfilDeCartola;
use Hefesto\Modulos\Conciliacion\Cartola\PerfilInvalido;
use Tests\Generador\Modulos\Conciliacion\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

it('lee montos CLP enteros con miles, signo, $ y ,00', function (string $texto, ?int $esperado) {
    expect(ParserDeMonto::clp($texto))->toBe($esperado);
})->with([
    ['119.000', 119000],
    ['1234', 1234],
    ['$ 2.500', 2500],
    ["\u{00A0}2.500\u{00A0}", 2500],
    ['-1.500', -1500],
    ['3.000,00', 3000],
    ['1.119.000', 1119000],
    ['', null],
    ['   ', null],
]);

it('rechaza decimales, coma de miles, grupos mal formados y overflow', function (string $malo) {
    ParserDeMonto::clp($malo);
})->with(['1.234,50', '1,234', 'abc', '12.34', '1.2345', '9999999999999999999', '--5', '5-'])
    ->throws(MontoInvalido::class);

it('el mensaje de monto inválido no copia el texto recibido', function () {
    try {
        ParserDeMonto::clp('12.345.678-5');
        $this->fail('debió lanzar');
    } catch (MontoInvalido $e) {
        expect($e->getMessage())->toBe('monto inválido');
    }
});

it('carga el perfil generico desde la configuración del módulo', function () {
    $p = PerfilDeCartola::desdeConfig('generico');
    expect($p->nombre)->toBe('generico')
        ->and($p->separador)->toBe(';')
        ->and($p->filasEncabezado)->toBe(1)
        ->and($p->formatoFecha)->toBe('d/m/Y')
        ->and($p->columnas['abono'])->toBe(4)
        ->and($p->usaMontoConSigno())->toBeFalse();
});

it('acepta un perfil con monto con signo', function () {
    $p = PerfilDeCartola::desdeArray('banco-x', [
        'separador' => ',', 'filas_encabezado' => 0, 'formato_fecha' => 'Y-m-d',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2],
    ]);
    expect($p->usaMontoConSigno())->toBeTrue();
});

it('rechaza perfiles mal formados', function (array $def) {
    PerfilDeCartola::desdeArray('malo', $def);
})->with([
    'monto y cargo a la vez' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2, 'cargo' => 3, 'abono' => 4]]],
    'sin fecha' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['glosa' => 1, 'monto' => 2]]],
    'cargo sin abono' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'cargo' => 2]]],
    'formato de fecha no admitido' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'm/d/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2]]],
    'separador de dos caracteres' => [['separador' => ';;', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2]]],
    'índice repetido' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 0, 'monto' => 2]]],
    'índice negativo' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => -1, 'glosa' => 1, 'monto' => 2]]],
    'columna desconocida' => [['separador' => ';', 'filas_encabezado' => 1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2, 'rut' => 3]]],
    'encabezado negativo' => [['separador' => ';', 'filas_encabezado' => -1, 'formato_fecha' => 'd/m/Y',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2]]],
])->throws(PerfilInvalido::class);

it('un perfil desconocido se rechaza', function () {
    PerfilDeCartola::desdeConfig('no-existe');
})->throws(PerfilInvalido::class, 'perfil desconocido: no-existe');
```

### Pasos

1. Rojo: `bash $S/verificar.sh mejora-brecha-erp 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/PerfilYMontoTest.php'`
2. Implementar los archivos de la tarea y el `scanDirectories` de `phpstan.neon` (Diagnóstico b).
3. Verde: `bash $S/verificar.sh mejora-brecha-erp 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/PerfilYMontoTest.php'`
4. PHPStan completo: `bash $S/verificar.sh mejora-brecha-erp 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh mejora-brecha-erp 1 './vendor/bin/pint --test presets/modulos/conciliacion tests/Generador/Modulos/Conciliacion'`
6. El `phpstan.neon` editado no rompe al generador: `bash $S/verificar.sh mejora-brecha-erp 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php'`
7. Commit: `feat(conciliacion): esqueleto del módulo, perfiles de cartola y montos CLP sin float`.

## Tarea 2 — Lector de cartola CSV

**Archivos:**
- `src/Cartola/MovimientoBancario.php`, `final readonly`: `int $fila` (número de línea física, desde 1), `string $fecha` (`Y-m-d`), `int $montoClp` (abono positivo, cargo negativo, nunca 0), `string $glosa`, `?string $referencia` y `?int $saldoClp`.
- `src/Cartola/ErrorDeFila.php`, `final readonly`: `int $fila` y `string $motivo`.
  - Constantes: `FECHA_INVALIDA = 'fecha inválida'`, `MONTO_INVALIDO = 'monto inválido'`, `CARGO_Y_ABONO = 'fila con cargo y abono'`, `SIN_MONTO = 'fila sin monto'`, `COLUMNAS_FALTANTES = 'faltan columnas'`, `SALDO_INVALIDO = 'saldo inválido'` `CAMPO_MULTILINEA = 'campo con salto de línea'` y `COLUMNAS_DESCUADRADAS = 'columnas descuadradas'`.
  - El motivo es siempre una de esas constantes.
- `src/Cartola/ResultadoDeLectura.php`, `final readonly`: `list<MovimientoBancario> $movimientos`, `list<ErrorDeFila> $errores` y `sumaNeta(): int`, que es la Σ `montoClp`.
- `src/Cartola/LectorDeCartola.php`, `final`, con `leer(string $contenido, PerfilDeCartola $perfil): ResultadoDeLectura`:
  1. Si `strlen($contenido) > config('conciliacion.max_bytes')`, lanza `CartolaDemasiadoGrande('cartola demasiado grande')`.
  2. Quita el BOM `\xEF\xBB\xBF`. Si `! mb_check_encoding($c, 'UTF-8')`, convierte con `mb_convert_encoding($c, 'UTF-8', 'ISO-8859-1')`.
  3. Parte en líneas con `preg_split('/\r\n|\n|\r/', …)`. La línea N del archivo es `fila = N`. Salta las primeras `filasEncabezado` y las líneas vacías o solo con espacios y separadores.
     - **Campo entre comillas con salto de línea:** una línea con una cantidad impar de `"` deja un campo abierto. Se rechaza esa fila con `CAMPO_MULTILINEA`, con el número de la línea donde empieza. Las líneas siguientes hasta la que cierra la comilla (o el fin del archivo) se consumen sin generar más filas ni errores; la numeración física no cambia. Nunca se intenta rearmar el campo.
  4. Si las filas de datos (sin contar el encabezado, ni las líneas vacías) superan `config('conciliacion.max_filas')`, lanza `CartolaDemasiadoGrande` antes de procesar. Exactamente `max_filas` filas es válido.
  5. Cada fila se parte con `str_getcsv($linea, $perfil->separador, '"', '')`. Si falta un índice de columna obligatoria, el error es `COLUMNAS_FALTANTES`; una columna opcional ausente vale `''`.
     - **Cantidad de campos.** La cantidad esperada es la de campos de la última línea de encabezado (con `filasEncabezado` ≥ 1) o, sin encabezado, `max(columnas) + 1`. Primero se comprueba lo anterior (`COLUMNAS_FALTANTES`); si la fila tiene una cantidad de campos distinta de la esperada, se rechaza con `COLUMNAS_DESCUADRADAS`. Así `2026-11-04,X,1.234,50` (un campo de más, por la coma decimal sin comillas) nunca se lee como 1.234.
  6. Fecha: `DateTimeImmutable::createFromFormat('!'.$fmt, $v)`. Es válida solo si `$d !== false` y `$d->format($fmt) === $v`; si no, `FECHA_INVALIDA`.
  7. Monto. Todo `ParserDeMonto::clp` va dentro de `try`: un `MontoInvalido` se convierte en el error de la fila y **nunca escapa** de `leer()`.
     - con signo: `ParserDeMonto::clp(monto)`. `MontoInvalido` da `MONTO_INVALIDO`. Si da `null` o `0`, el error es `SIN_MONTO`;
     - con cargo y abono: se parsean los dos, en este orden de comprobación:
       1. `MontoInvalido` en cualquiera de los dos da `MONTO_INVALIDO`.
       2. **Un cargo o abono negativo da `MONTO_INVALIDO`** (el cargo se escribe en positivo; `-80.000` en la columna de cargo no es un abono de 80.000 ni un cargo válido).
       3. Si los dos son distintos de null y de 0, el error es `CARGO_Y_ABONO`.
       4. Si ninguno es distinto de null y de 0 (vacíos, o `0` y `0`), el error es `SIN_MONTO`.
       5. El monto es `abono` o `-cargo`.
  8. Glosa: `trim` y espacios colapsados a uno (`preg_replace('/\s+/u', ' ', …)`), cortada con `mb_substr` a 500 caracteres. La referencia es `trim`, y `null` si queda vacía.
  9. Saldo: si la columna existe y no está vacía, `ParserDeMonto::clp`. Si falla, el error es `SALDO_INVALIDO`.
  10. Los errores no abortan la lectura y nunca incluyen el contenido de la celda.

### Test de aceptación — `tests/Generador/Modulos/Conciliacion/LectorDeCartolaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Conciliacion\Cartola\CartolaDemasiadoGrande;
use Hefesto\Modulos\Conciliacion\Cartola\ErrorDeFila;
use Hefesto\Modulos\Conciliacion\Cartola\LectorDeCartola;
use Hefesto\Modulos\Conciliacion\Cartola\PerfilDeCartola;
use Tests\Generador\Modulos\Conciliacion\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

function cartolaGenerica(): string
{
    return implode("\n", [
        'Fecha;Descripción;N° Doc;Cargo;Abono;Saldo',
        '04/11/2026;TRANSF DE 12.345.678-5 PAGO FACT 1001;;;119.000;1.119.000',
        '06/11/2026;PAGO PROVEEDOR 11.111.111-1 FACTURA 555;8812;80.000;;1.039.000',
        '31/11/2026;FECHA MALA;;;1.000;',
        '07/11/2026;MONTO CON DECIMALES;;;1.234,50;',
        '07/11/2026;AMBOS LLENOS;;100;200;',
        '07/11/2026;NINGUNO;;;;',
        '08/11/2026;   ESPACIOS    MULTIPLES  ;;;$ 2.500;',
        '09/11/2026;CERO DECIMAL;;;3.000,00;',
        '10/11/2026;SALDO ROTO;;;1.000;abc',
        '11/11/2026;CARGO NEGATIVO;;-80.000;;',
        '12/11/2026;CARGO Y ABONO EN CERO;;0;0;',
        '',
    ]);
}

it('lee los movimientos válidos con fila, fecha ISO, signo y saldo', function () {
    $r = (new LectorDeCartola)->leer(cartolaGenerica(), PerfilDeCartola::desdeConfig('generico'));

    expect(array_map(fn ($m) => [$m->fila, $m->fecha, $m->montoClp, $m->referencia, $m->saldoClp], $r->movimientos))
        ->toBe([
            [2, '2026-11-04', 119000, null, 1119000],
            [3, '2026-11-06', -80000, '8812', 1039000],
            [8, '2026-11-08', 2500, null, null],
            [9, '2026-11-09', 3000, null, null],
        ])
        ->and($r->movimientos[0]->glosa)->toBe('TRANSF DE 12.345.678-5 PAGO FACT 1001')
        ->and($r->movimientos[2]->glosa)->toBe('ESPACIOS MULTIPLES')
        ->and($r->sumaNeta())->toBe(44500);
});

it('informa cada fila mala con su número y un motivo fijo, sin abortar', function () {
    $r = (new LectorDeCartola)->leer(cartolaGenerica(), PerfilDeCartola::desdeConfig('generico'));

    expect(array_map(fn ($e) => [$e->fila, $e->motivo], $r->errores))->toBe([
        [4, ErrorDeFila::FECHA_INVALIDA],
        [5, ErrorDeFila::MONTO_INVALIDO],
        [6, ErrorDeFila::CARGO_Y_ABONO],
        [7, ErrorDeFila::SIN_MONTO],
        [10, ErrorDeFila::SALDO_INVALIDO],
        [11, ErrorDeFila::MONTO_INVALIDO],
        [12, ErrorDeFila::SIN_MONTO],
    ]);
});

it('ningún motivo de error copia el contenido de la fila', function () {
    $r = (new LectorDeCartola)->leer(cartolaGenerica(), PerfilDeCartola::desdeConfig('generico'));
    $motivos = implode('|', array_map(fn ($e) => $e->motivo, $r->errores));

    foreach (['FECHA MALA', 'AMBOS', 'NINGUNO', '1.234,50', '31/11', 'abc', 'SALDO ROTO', 'CARGO NEGATIVO', '-80.000'] as $dato) {
        expect($motivos)->not->toContain($dato);
    }
});

it('acepta BOM, CRLF y archivos en ISO-8859-1', function () {
    $utf8 = "\xEF\xBB\xBF"."Fecha;Glosa;Doc;Cargo;Abono;Saldo\r\n04/11/2026;ABONO ÑANDÚ;;;1.000;\r\n";
    $latin1 = mb_convert_encoding("Fecha;Glosa;Doc;Cargo;Abono;Saldo\n04/11/2026;ABONO ÑANDÚ;;;1.000;\n", 'ISO-8859-1', 'UTF-8');
    $perfil = PerfilDeCartola::desdeConfig('generico');

    foreach ([$utf8, $latin1] as $contenido) {
        $r = (new LectorDeCartola)->leer($contenido, $perfil);
        expect($r->errores)->toBe([])
            ->and($r->movimientos)->toHaveCount(1)
            ->and($r->movimientos[0]->glosa)->toBe('ABONO ÑANDÚ')
            ->and($r->movimientos[0]->montoClp)->toBe(1000);
    }
});

it('lee un perfil con monto con signo, coma como separador y glosa entre comillas', function () {
    $perfil = PerfilDeCartola::desdeArray('banco-x', [
        'separador' => ',', 'filas_encabezado' => 0, 'formato_fecha' => 'Y-m-d',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2],
    ]);
    $r = (new LectorDeCartola)->leer("2026-11-04,\"ABONO, CLIENTE\",-1.500\n2026-11-05,CERO,0\n2026-11-06,CORTA", $perfil);

    expect($r->movimientos)->toHaveCount(1)
        ->and($r->movimientos[0]->glosa)->toBe('ABONO, CLIENTE')
        ->and($r->movimientos[0]->montoClp)->toBe(-1500)
        ->and(array_map(fn ($e) => [$e->fila, $e->motivo], $r->errores))->toBe([
            [2, ErrorDeFila::SIN_MONTO],
            [3, ErrorDeFila::COLUMNAS_FALTANTES],
        ]);
});

it('un monto con signo y decimales es una fila inválida y nunca una excepción', function () {
    $perfil = PerfilDeCartola::desdeArray('banco-x', [
        'separador' => ',', 'filas_encabezado' => 0, 'formato_fecha' => 'Y-m-d',
        'columnas' => ['fecha' => 0, 'glosa' => 1, 'monto' => 2],
    ]);
    $r = (new LectorDeCartola)->leer("2026-11-04,X,1.234,50\n2026-11-05,Y,\"1.234,50\"\n2026-11-06,Z,1.234", $perfil);

    expect(array_map(fn ($e) => [$e->fila, $e->motivo], $r->errores))->toBe([
        [1, ErrorDeFila::COLUMNAS_DESCUADRADAS],
        [2, ErrorDeFila::MONTO_INVALIDO],
    ])
        ->and(array_map(fn ($m) => [$m->fila, $m->montoClp], $r->movimientos))->toBe([[3, 1234]]);
});

it('rechaza la fila con un campo entre comillas que trae un salto de línea', function () {
    $r = (new LectorDeCartola)->leer("Fecha;Glosa;Doc;Cargo;Abono;Saldo\n04/11/2026;\"UNA\nGLOSA\";;;1.000;\n05/11/2026;OK;;;2.000;", PerfilDeCartola::desdeConfig('generico'));

    expect(array_map(fn ($e) => [$e->fila, $e->motivo], $r->errores))->toBe([[2, ErrorDeFila::CAMPO_MULTILINEA]])
        ->and(array_map(fn ($m) => [$m->fila, $m->montoClp], $r->movimientos))->toBe([[4, 2000]])
        ->and(implode('|', array_map(fn ($e) => $e->motivo, $r->errores)))->not->toContain('GLOSA');
});

it('corta la glosa a 500 caracteres', function () {
    $r = (new LectorDeCartola)->leer("Fecha;Glosa;Doc;Cargo;Abono;Saldo\n04/11/2026;".str_repeat('A', 800).";;;1.000;", PerfilDeCartola::desdeConfig('generico'));
    expect(mb_strlen($r->movimientos[0]->glosa))->toBe(500);
});

it('rechaza cartolas que pasan el máximo de filas', function () {
    config(['conciliacion.max_filas' => 2]);
    (new LectorDeCartola)->leer("Fecha;Glosa;Doc;Cargo;Abono;Saldo\n04/11/2026;A;;;1;\n04/11/2026;B;;;1;\n04/11/2026;C;;;1;", PerfilDeCartola::desdeConfig('generico'));
})->throws(CartolaDemasiadoGrande::class);

it('acepta exactamente max_filas filas de datos: el encabezado no cuenta', function () {
    config(['conciliacion.max_filas' => 3]);
    $r = (new LectorDeCartola)->leer("Fecha;Glosa;Doc;Cargo;Abono;Saldo\n04/11/2026;A;;;1;\n04/11/2026;B;;;1;\n04/11/2026;C;;;1;\n", PerfilDeCartola::desdeConfig('generico'));

    expect($r->movimientos)->toHaveCount(3)->and($r->errores)->toBe([]);
});

it('rechaza cartolas que pasan el máximo de bytes', function () {
    config(['conciliacion.max_bytes' => 10]);
    (new LectorDeCartola)->leer(cartolaGenerica(), PerfilDeCartola::desdeConfig('generico'));
})->throws(CartolaDemasiadoGrande::class);
```

### Pasos

Rojo, verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-brecha-erp 2` sobre `tests/Generador/Modulos/Conciliacion/LectorDeCartolaTest.php`:
- `bash $S/verificar.sh mejora-brecha-erp 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/LectorDeCartolaTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/LectorDeCartolaTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-brecha-erp 2 './vendor/bin/pint --test presets/modulos/conciliacion tests/Generador/Modulos/Conciliacion'`

Commit: `feat(conciliacion): lector de cartola CSV con errores por fila que no copian datos`.

## Tarea 3 — Extractor de RUT y número de documento desde la glosa

**Archivos:**
- `src/Glosa/ExtractorDeGlosa.php`, `final`.
  - `rut(string $glosa): ?string`:
    1. Busca candidatos con `/(?<![\d.])(\d{1,2}\.\d{3}\.\d{3}|0*\d{7,8})-([\dkK])(?![\dA-Za-z])/`.
    2. A cada uno le quita los puntos y los ceros a la izquierda del cuerpo.
    3. Lo valida con `\Hefesto\Chile\Rut::tryParse("$cuerpo-$dv")` y devuelve el `canonical()` del **primero válido**. Si no hay ninguno, `null`.
    4. El guion es obligatorio: un número de cuenta sin guion no es RUT.
  - `referencias(string $glosa): list<string>`:
    - regex `/\b(?:FACTURA|FACT|FAC|FV|BOLETA|BOL|DOC|NRO\.?|N[°º])\s*[-#:]?\s*(\d{1,10})\b/iu`;
    - por cada calce, los dígitos sin ceros a la izquierda;
    - **regla exacta:** solo se conserva la referencia con **3 o más dígitos significativos** (después de quitar los ceros a la izquierda). Con 0, 1 o 2 se descarta: `DOC 1`, `FACT 9` o `BOL-77` no producen referencia, porque un número tan corto calza con cualquier cosa;
    - sin repetidos, en orden de aparición.
  - `static normalizarReferencia(?string $ref): ?string`: `ltrim(preg_replace('/\D+/', '', $ref), '0')`. Si era null, o queda con menos de 3 dígitos (vacío, 1 o 2), devuelve `null`. Es la misma regla de 3 o más dígitos, aplicada a las partidas y a la columna de referencia (Tarea 4). Consecuencia buscada: una partida con referencia `F-0001` (queda `1`) no calza como `exacto` con una glosa `DOC 1`; si coinciden monto y fecha, baja a `probable`.

### Test de aceptación — `tests/Generador/Modulos/Conciliacion/ExtractorDeGlosaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Conciliacion\Glosa\ExtractorDeGlosa;
use Tests\Generador\Modulos\Conciliacion\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

it('extrae el primer RUT válido de la glosa en forma canónica', function (string $glosa, ?string $rut) {
    expect((new ExtractorDeGlosa)->rut($glosa))->toBe($rut);
})->with([
    'con puntos y guion' => ['TRANSF DE 12.345.678-5 PAGO', '12345678-5'],
    'sin puntos' => ['TEF 7654321-6 COMERCIAL', '7654321-6'],
    'ceros a la izquierda' => ['TRASPASO 0076543210-3', '76543210-3'],
    'dv k minúscula' => ['ABONO 10.000.013-k', '10000013-K'],
    'dv inválido' => ['ABONO 12.345.678-4', null],
    'cuenta sin guion' => ['CTA 000123456789 DEPOSITO', null],
    'primero inválido, segundo válido' => ['DE 12.345.678-4 A 11.111.111-1', '11111111-1'],
    'dos válidos, gana el primero' => ['PAGO 11.111.111-1 Y 12.345.678-5', '11111111-1'],
    'pegado a más dígitos' => ['REF 12345678-55', null],
    'sin RUT' => ['DEPOSITO EN EFECTIVO', null],
]);

it('extrae números de documento sin ceros a la izquierda y sin repetir', function (string $glosa, array $refs) {
    expect((new ExtractorDeGlosa)->referencias($glosa))->toBe($refs);
})->with([
    ['PAGO FACT 1001', ['1001']],
    ['FACTURA N° 00555 Y FACT 556', ['555', '556']],
    ['FACT 100 Y FACTURA 100', ['100']],
    ['BOL-77 DEPOSITO', []],
    ['nro. 42', []],
    ['FACT 9 Y FACTURA 9', []],
    ['DOC 1', []],
    ['FACT 0099', []],
    ['TRANSFERENCIA 12.345.678-5', []],
    ['FACT 000', []],
]);

it('normaliza referencias de partidas y de la columna del banco', function (?string $ref, ?string $esperado) {
    expect(ExtractorDeGlosa::normalizarReferencia($ref))->toBe($esperado);
})->with([
    ['F-1001', '1001'],
    ['F-0100', '100'],
    ['COT-0042', null],
    ['F-0001', null],
    ['000', null],
    ['', null],
    [null, null],
    ['8812', '8812'],
]);
```

### Pasos

- `bash $S/verificar.sh mejora-brecha-erp 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/ExtractorDeGlosaTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/ExtractorDeGlosaTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-brecha-erp 3 './vendor/bin/pint --test presets/modulos/conciliacion tests/Generador/Modulos/Conciliacion'`

Commit: `feat(conciliacion): extractor de RUT con DV y de números de documento desde la glosa`.

## Tarea 4 — Conciliador con tres reglas (Strategy)

**Archivos** (todos en `src/Calce/`):
- `PartidaEsperada.php`, `final readonly`: `string $id`, `string $fecha` (`Y-m-d`), `int $montoClp` (cobro positivo, pago negativo), `?string $rut` y `?string $referencia`.
  - El constructor valida y, si algo falla, lanza `\InvalidArgumentException` con un mensaje fijo **sin el valor**:
    - `id` no vacío;
    - `montoClp !== 0`;
    - fecha estricta, `Y-m-d`, con la misma comprobación de ida y vuelta de la Tarea 2;
    - `rut`: si no es null, pasa por `Rut::tryParse`; si es inválido, lanza, y si es válido se guarda `canonical()`;
    - `referencia` se guarda tal cual; la regla la normaliza con `ExtractorDeGlosa::normalizarReferencia` (3 o más dígitos significativos: `F-0001` queda sin referencia y no puede dar `exacto`).
  - El constructor **no** deja pasar la excepción de `Rut` ni ningún mensaje con el valor: usa solo `Rut::tryParse` (devuelve `null`, no lanza).
- `ContextoDeMovimiento.php`, `final readonly`: `MovimientoBancario $movimiento`, `?string $rut` y `list<string> $referencias`. Las referencias son las de la glosa más `normalizarReferencia($movimiento->referencia)`, sin repetir.
- `Candidato.php`, `final readonly`: `list<string> $partidas` (ids ordenados con `sort`), `int $puntaje` y `list<string> $razones`.
- `ReglaDeCalce.php`, la interface:
  - `nivel(): string`;
  - `candidatos(ContextoDeMovimiento $m, array $libres, int $ventanaDias): list<Candidato>`, con `@param array<string, PartidaEsperada> $libres`.
- `Fechas.php`, `final`: `static diferenciaEnDias(string $a, string $b): int`, en valor absoluto, con `DateTimeImmutable` en UTC para no depender del horario de verano.
  - **«Dentro de la ventana» significa `diferenciaEnDias(...) <= $ventanaDias`** (inclusive), en las tres reglas. Con ventana 5, una diferencia de exactamente 5 días califica y una de 6 no.
- `ReglaExacta.php` (nivel `exacto`):
  - candidatos: las partidas con el mismo monto, dentro de la ventana, y cuyo `rut` sea igual al de la glosa (ambos no null) **o** cuya referencia normalizada esté en `referencias`;
  - puntaje 100 si coinciden RUT y referencia, 90 si coincide uno;
  - razones `['monto', 'fecha']`, más `'rut'` y/o `'referencia'`, en ese orden.
- `ReglaAgrupada.php` (nivel `agrupado`), constructor `(int $maxPartidas, int $maxPorRut)`:
  - si la glosa no trae RUT, no hay candidatos;
  - pool: las partidas libres con ese RUT, del mismo signo que el movimiento y dentro de la ventana. Si el pool pasa `maxPorRut`, no hay candidatos;
  - candidatos: cada combinación de 2 a `maxPartidas` ids (ordenados) cuya suma es igual al monto;
  - puntaje 80, razones `['suma', 'fecha', 'rut']`.
- `ReglaProbable.php` (nivel `probable`):
  - candidatos: las partidas con el mismo monto y dentro de la ventana, **salvo** que la partida y la glosa traigan los dos RUT y sean distintos;
  - puntaje `max(50, 70 - 5 * días)`, razones `['monto', 'fecha']`.
- `Sugerencia.php`, `final readonly`: `int $fila`, `list<string> $partidas`, `string $nivel`, `int $puntaje` y `list<string> $razones`. `aArray()` devuelve `['fila', 'partidas', 'nivel', 'puntaje', 'razones']`, en ese orden.
- `ResultadoDeConciliacion.php`, `final readonly`: `list<Sugerencia> $sugerencias`, `list<int> $ambiguas`, `list<int> $movimientosSinCalce` y `list<string> $partidasSinCalce`. `aArray()` devuelve `['sugerencias' => list<array>, 'ambiguas', 'movimientos_sin_calce', 'partidas_sin_calce']`.
- `Conciliador.php`, `final`:
  - constructor `(list<ReglaDeCalce> $reglas, int $ventanaDias, ExtractorDeGlosa $extractor)`;
  - `static desdeConfig(): self`, que arma `[ReglaExacta, ReglaAgrupada(config max_partidas_agrupadas, max_partidas_por_rut), ReglaProbable]` con `config('conciliacion.ventana_dias')`.
    - **Valida rangos antes de armar nada.** `max_partidas_agrupadas` debe ser un `int` entre 2 y 3, y `max_partidas_por_rut` un `int` entre 2 y 15. Si no, lanza `\InvalidArgumentException('configuración de conciliación inválida')`, sin el valor. Motivo: son los topes que acotan el coste combinatorio (C(15,3) = 455 combinaciones por movimiento); una config con 40 lo haría explotar;
  - `conciliar(list<MovimientoBancario> $movimientos, list<PartidaEsperada> $partidas): ResultadoDeConciliacion`:
    1. Si hay `fila` o `id` repetidos, lanza `\InvalidArgumentException` con mensaje fijo, sin el id.
    2. Indexa por fila y por id, con `ksort`.
    3. Por cada regla, en orden:
       - calcula los candidatos de **todos** los pendientes contra las partidas libres de ese momento;
       - más de 1 candidato: la fila queda en `ambiguas` y sale de pendientes;
       - exactamente 1: es una propuesta.
    4. Después, si alguna partida aparece en más de una propuesta, todas esas filas quedan en `ambiguas` y salen de pendientes. El resto se asigna: se crea la `Sugerencia`, se sacan sus partidas de las libres y la fila de los pendientes.
    5. Al final ordena las sugerencias por fila y las listas en forma ascendente. El resultado no depende del orden de entrada.

### Test de aceptación — `tests/Generador/Modulos/Conciliacion/ConciliadorTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Conciliacion\Calce\Conciliador;
use Hefesto\Modulos\Conciliacion\Calce\PartidaEsperada;
use Hefesto\Modulos\Conciliacion\Calce\ReglaAgrupada;
use Hefesto\Modulos\Conciliacion\Calce\ReglaExacta;
use Hefesto\Modulos\Conciliacion\Calce\ReglaProbable;
use Hefesto\Modulos\Conciliacion\Cartola\MovimientoBancario;
use Hefesto\Modulos\Conciliacion\Glosa\ExtractorDeGlosa;
use Tests\Generador\Modulos\Conciliacion\Arranque;

beforeEach(function () {
    Arranque::preparar();
});

function mov(int $fila, string $fecha, int $monto, string $glosa, ?string $ref = null): MovimientoBancario
{
    return new MovimientoBancario($fila, $fecha, $monto, $glosa, $ref, null);
}

function conciliador(int $ventana = 5): Conciliador
{
    return new Conciliador([new ReglaExacta, new ReglaAgrupada(3, 12), new ReglaProbable], $ventana, new ExtractorDeGlosa);
}

/** @return array{0: list<MovimientoBancario>, 1: list<PartidaEsperada>} */
function escenarioBase(): array
{
    return [
        [
            mov(2, '2026-11-04', 119000, 'TRANSF DE 12.345.678-5 PAGO FACT 1001'),
            mov(3, '2026-11-06', 50000, 'TEF 7654321-6 COMERCIAL'),
            mov(4, '2026-11-07', 50000, 'TRASPASO 76543210-3'),
            mov(5, '2026-11-03', 45000, 'DEPOSITO EN EFECTIVO'),
            mov(6, '2026-11-06', -80000, 'PAGO PROVEEDOR 11.111.111-1 FACTURA 555', '8812'),
            mov(7, '2026-11-20', 45000, 'DEPOSITO'),
        ],
        [
            new PartidaEsperada('cob-1', '2026-11-03', 119000, '12.345.678-5', 'F-1001'),
            new PartidaEsperada('cob-2', '2026-11-04', 50000, '7654321-6', null),
            new PartidaEsperada('cob-3', '2026-11-04', 30000, '76543210-3', null),
            new PartidaEsperada('cob-4', '2026-11-05', 20000, '76543210-3', null),
            new PartidaEsperada('cob-5', '2026-11-01', 45000, null, null),
            new PartidaEsperada('pag-1', '2026-11-06', -80000, '11111111-1', '555'),
        ],
    ];
}

it('propone exacto, agrupado y probable con su puntaje y razones', function () {
    [$movs, $partidas] = escenarioBase();
    $r = conciliador()->conciliar($movs, $partidas)->aArray();

    expect($r['sugerencias'])->toBe([
        ['fila' => 2, 'partidas' => ['cob-1'], 'nivel' => 'exacto', 'puntaje' => 100, 'razones' => ['monto', 'fecha', 'rut', 'referencia']],
        ['fila' => 3, 'partidas' => ['cob-2'], 'nivel' => 'exacto', 'puntaje' => 90, 'razones' => ['monto', 'fecha', 'rut']],
        ['fila' => 4, 'partidas' => ['cob-3', 'cob-4'], 'nivel' => 'agrupado', 'puntaje' => 80, 'razones' => ['suma', 'fecha', 'rut']],
        ['fila' => 5, 'partidas' => ['cob-5'], 'nivel' => 'probable', 'puntaje' => 60, 'razones' => ['monto', 'fecha']],
        ['fila' => 6, 'partidas' => ['pag-1'], 'nivel' => 'exacto', 'puntaje' => 100, 'razones' => ['monto', 'fecha', 'rut', 'referencia']],
    ])
        ->and($r['ambiguas'])->toBe([])
        ->and($r['movimientos_sin_calce'])->toBe([7])
        ->and($r['partidas_sin_calce'])->toBe([]);
});

it('el resultado no depende del orden de entrada', function () {
    [$movs, $partidas] = escenarioBase();
    expect(conciliador()->conciliar(array_reverse($movs), array_reverse($partidas))->aArray())
        ->toBe(conciliador()->conciliar($movs, $partidas)->aArray());
});

it('nunca usa una partida en dos sugerencias', function () {
    [$movs, $partidas] = escenarioBase();
    $ids = array_merge(...array_map(fn ($s) => $s->partidas, conciliador()->conciliar($movs, $partidas)->sugerencias));
    expect($ids)->toBe(array_values(array_unique($ids)));
});

it('dos partidas posibles para un movimiento lo dejan ambiguo', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 10000, 'DEPOSITO')],
        [new PartidaEsperada('a', '2026-11-10', 10000, null, null), new PartidaEsperada('b', '2026-11-11', 10000, null, null)],
    )->aArray();

    expect($r['sugerencias'])->toBe([])
        ->and($r['ambiguas'])->toBe([2])
        ->and($r['partidas_sin_calce'])->toBe(['a', 'b']);
});

it('dos movimientos que compiten por la misma partida quedan ambiguos los dos', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 10000, 'DEPOSITO'), mov(3, '2026-11-10', 10000, 'DEPOSITO')],
        [new PartidaEsperada('a', '2026-11-10', 10000, null, null)],
    )->aArray();

    expect($r['sugerencias'])->toBe([])
        ->and($r['ambiguas'])->toBe([2, 3])
        ->and($r['partidas_sin_calce'])->toBe(['a']);
});

it('un RUT contradictorio impide el calce probable', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 9000, 'ABONO 12.345.678-5')],
        [new PartidaEsperada('a', '2026-11-10', 9000, '7654321-6', null)],
    )->aArray();

    expect($r['sugerencias'])->toBe([])->and($r['movimientos_sin_calce'])->toBe([2]);
});

it('respeta la ventana de días y su puntaje mínimo', function () {
    $movs = [mov(2, '2026-11-09', 10000, 'DEPOSITO')];
    $partidas = [new PartidaEsperada('a', '2026-11-01', 10000, null, null)];

    expect(conciliador(5)->conciliar($movs, $partidas)->aArray()['movimientos_sin_calce'])->toBe([2])
        ->and(conciliador(10)->conciliar($movs, $partidas)->aArray()['sugerencias'][0]['puntaje'])->toBe(50);
});

it('la ventana es inclusive: exactamente 5 días califica y 6 no', function () {
    $partidas = [new PartidaEsperada('a', '2026-11-01', 10000, null, null)];

    $en5 = conciliador(5)->conciliar([mov(2, '2026-11-06', 10000, 'DEPOSITO')], $partidas)->aArray();
    $en6 = conciliador(5)->conciliar([mov(2, '2026-11-07', 10000, 'DEPOSITO')], $partidas)->aArray();

    expect($en5['sugerencias'][0]['nivel'])->toBe('probable')
        ->and($en5['sugerencias'][0]['puntaje'])->toBe(50)
        ->and($en6['sugerencias'])->toBe([])
        ->and($en6['movimientos_sin_calce'])->toBe([2]);
});

it('la agrupada de signo mixto no calza', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 50000, 'TEF 7654321-6')],
        [
            new PartidaEsperada('a', '2026-11-10', 70000, '7654321-6', null),
            new PartidaEsperada('b', '2026-11-10', -20000, '7654321-6', null),
        ],
    )->aArray();

    expect($r['sugerencias'])->toBe([])
        ->and($r['ambiguas'])->toBe([])
        ->and($r['movimientos_sin_calce'])->toBe([2])
        ->and($r['partidas_sin_calce'])->toBe(['a', 'b']);
});

it('una referencia de 1 o 2 dígitos no da exacto: DOC 1 contra F-0001 baja a probable', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 10000, 'PAGO DOC 1')],
        [new PartidaEsperada('a', '2026-11-10', 10000, null, 'F-0001')],
    )->aArray();

    expect($r['sugerencias'])->toBe([
        ['fila' => 2, 'partidas' => ['a'], 'nivel' => 'probable', 'puntaje' => 70, 'razones' => ['monto', 'fecha']],
    ]);
});

it('una referencia de 3 o más dígitos sí da exacto', function () {
    $r = conciliador()->conciliar(
        [mov(2, '2026-11-10', 10000, 'PAGO DOC 100')],
        [new PartidaEsperada('a', '2026-11-10', 10000, null, 'F-0100')],
    )->aArray();

    expect($r['sugerencias'][0]['nivel'])->toBe('exacto')->and($r['sugerencias'][0]['puntaje'])->toBe(90);
});

it('desdeConfig rechaza topes fuera de rango y acepta los máximos', function (string $clave, mixed $valor) {
    config(["conciliacion.$clave" => $valor]);
    Conciliador::desdeConfig();
})->with([
    'agrupadas 4' => ['max_partidas_agrupadas', 4],
    'agrupadas 1' => ['max_partidas_agrupadas', 1],
    'agrupadas texto' => ['max_partidas_agrupadas', '3'],
    'por rut 16' => ['max_partidas_por_rut', 16],
    'por rut 40' => ['max_partidas_por_rut', 40],
    'por rut texto' => ['max_partidas_por_rut', '12'],
])->throws(InvalidArgumentException::class, 'configuración de conciliación inválida');

it('desdeConfig acepta los topes máximos permitidos', function () {
    config(['conciliacion.max_partidas_agrupadas' => 3, 'conciliacion.max_partidas_por_rut' => 15]);

    expect(Conciliador::desdeConfig())->toBeInstanceOf(Conciliador::class);
});

it('acota la búsqueda agrupada por RUT', function () {
    $doce = array_map(fn ($i) => new PartidaEsperada(sprintf('p%02d', $i), '2026-11-10', 1000, '7654321-6', null), range(1, 12));
    $trece = [...$doce, new PartidaEsperada('p13', '2026-11-10', 1000, '7654321-6', null)];
    $m = [mov(2, '2026-11-10', 2000, 'TEF 7654321-6')];

    expect(conciliador()->conciliar($m, $doce)->aArray()['ambiguas'])->toBe([2])
        ->and(conciliador()->conciliar($m, $trece)->aArray()['movimientos_sin_calce'])->toBe([2]);
});

it('desdeConfig arma las tres reglas con la ventana configurada', function () {
    config(['conciliacion.ventana_dias' => 10]);
    $r = Conciliador::desdeConfig()->conciliar(
        [mov(2, '2026-11-09', 10000, 'DEPOSITO')],
        [new PartidaEsperada('a', '2026-11-01', 10000, null, null)],
    )->aArray();

    expect($r['sugerencias'][0]['nivel'])->toBe('probable');
});

it('rechaza ids de partida repetidos', function () {
    conciliador()->conciliar([], [
        new PartidaEsperada('a', '2026-11-10', 1, null, null),
        new PartidaEsperada('a', '2026-11-10', 2, null, null),
    ]);
})->throws(InvalidArgumentException::class);

it('valida la partida sin copiar el valor en el mensaje', function (array $args) {
    try {
        new PartidaEsperada(...$args);
        $this->fail('debió lanzar');
    } catch (InvalidArgumentException $e) {
        foreach (['12.345.678-4', '12345678-4', '123456784', '2026-02-30', 'ID-SECRETO-77'] as $dato) {
            expect($e->getMessage())->not->toContain($dato);
        }
    }
})->with([
    'id vacío' => [['', '2026-11-10', 1, null, null]],
    'monto cero' => [['ID-SECRETO-77', '2026-11-10', 0, null, null]],
    'fecha imposible' => [['ID-SECRETO-77', '2026-02-30', 1, null, null]],
    'rut inválido con puntos' => [['ID-SECRETO-77', '2026-11-10', 1, '12.345.678-4', null]],
    'rut inválido sin puntos' => [['ID-SECRETO-77', '2026-11-10', 1, '12345678-4', null]],
]);
```

### Pasos

- `bash $S/verificar.sh mejora-brecha-erp 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/ConciliadorTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/ConciliadorTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-brecha-erp 4 './vendor/bin/pint --test presets/modulos/conciliacion tests/Generador/Modulos/Conciliacion'`

Commit: `feat(conciliacion): conciliador con reglas exacta, agrupada y probable, sin asignaciones en disputa`.

## Tarea 5 — Comando de ensayo `conciliacion:ensayar`

**Archivos:**
- `src/Console/EnsayarConciliacionCommand.php`, con firma `conciliacion:ensayar {cartola} {--perfil=generico} {--partidas=}`.
  1. **Cartola.**
     - Si la ruta no es un archivo regular legible (`is_file` && `is_readable`), escribe `no se puede leer la cartola` y sale con 1, sin repetir la ruta.
     - Si su tamaño pasa `max_bytes`, escribe `cartola demasiado grande` y sale con 1, antes de leerla.
  2. **Perfil.** `PerfilDeCartola::desdeConfig($perfil)`. Ante `PerfilInvalido`, escribe su mensaje y sale con 1.
  3. **Partidas.**
     - Opcional. Sin `--partidas`, la lista va vacía.
     - Con `--partidas`, el archivo debe ser un archivo regular legible (si no, `partidas inválidas`) y su contenido un JSON `list<{id:string, fecha:string, monto:int, rut?:string|null, referencia?:string|null}>`.
     - **Tope de tamaño antes de leer.** `filesize($ruta)` mayor que `config('conciliacion.max_bytes_partidas')` (1 MiB por omisión) escribe `partidas demasiado grandes` y sale con 1, sin leer el archivo. Como `filesize` puede mentir en archivos especiales o crecer entre la comprobación y la lectura, la lectura también es acotada: `file_get_contents($ruta, false, null, 0, $max + 1)`; si devuelve más de `$max` bytes, el mismo mensaje y salida 1.
     - **Validación manual, antes de construir la partida.** Se usa `json_decode(..., associative: true, flags: JSON_THROW_ON_ERROR)`. El resultado debe ser una lista (`array_is_list`) y cada ítem un objeto (un `array` que no es lista; `5`, `"x"` o `[1,2]` no lo son). Por ítem:
       - claves obligatorias `id` (`is_string`), `fecha` (`is_string`) y `monto` (`is_int`; `10.5`, `"10"` y `null` no valen). Una clave ausente es inválida (`array_key_exists`);
       - claves opcionales `rut` y `referencia`: si están, `is_string` o `null`;
       - las claves desconocidas se ignoran.
     - Cualquier falla escribe `partidas inválidas` y sale con 1: `\JsonException`, `\InvalidArgumentException` de `PartidaEsperada` **y `\TypeError`** (se capturan los tres; ninguna excepción escapa del comando ni su mensaje se imprime).
  4. **Ejecución.**
     - Lee con `LectorDeCartola`. Ante `CartolaDemasiadoGrande`, escribe `cartola demasiado grande` y sale con 1.
     - Concilia con `Conciliador::desdeConfig()`.
  5. **Salida.**
     - Escribe una sola línea JSON (`JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE`) con las claves, en orden: `movimientos` (cantidad), `suma_neta`, `errores` (`list<{fila, motivo}>`) y las 4 claves de `ResultadoDeConciliacion::aArray()`. Sale con 0.
     - **Nunca imprime la glosa, la referencia ni el RUT.**
- `ConciliacionServiceProvider::boot()`: `if ($this->app->runningInConsole()) { $this->commands([EnsayarConciliacionCommand::class]); }`.
- README: una sección de uso del comando.

### Test de aceptación — `tests/Generador/Modulos/Conciliacion/EnsayarConciliacionTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Tests\Generador\Modulos\Conciliacion\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->dir = sys_get_temp_dir().'/conciliacion-'.bin2hex(random_bytes(6));
    mkdir($this->dir);
    file_put_contents($this->dir.'/cartola.csv', implode("\n", [
        'Fecha;Descripción;N° Doc;Cargo;Abono;Saldo',
        '04/11/2026;TRANSF DE 12.345.678-5 PAGO FACT 1001;;;119.000;1.119.000',
        '06/11/2026;PAGO PROVEEDOR 11.111.111-1 FACTURA 555;8812;80.000;;1.039.000',
        '31/11/2026;FECHA MALA JUAN PEREZ;;;1.000;',
        '20/11/2026;DEPOSITO;;;45.000;',
    ]));
    file_put_contents($this->dir.'/partidas.json', json_encode([
        ['id' => 'cob-1', 'fecha' => '2026-11-03', 'monto' => 119000, 'rut' => '12.345.678-5', 'referencia' => 'F-1001'],
        ['id' => 'pag-1', 'fecha' => '2026-11-06', 'monto' => -80000, 'rut' => '11111111-1', 'referencia' => '555'],
        ['id' => 'cob-9', 'fecha' => '2026-11-02', 'monto' => 7000],
    ]));
});

afterEach(function () {
    array_map('unlink', glob($this->dir.'/*') ?: []);
    rmdir($this->dir);
});

it('ensaya la conciliación y entrega un JSON con conteos y sugerencias', function () {
    $codigo = Artisan::call('conciliacion:ensayar', ['cartola' => $this->dir.'/cartola.csv', '--partidas' => $this->dir.'/partidas.json']);
    $salida = Artisan::output();
    $json = json_decode(trim($salida), true, flags: JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(0)
        ->and(array_keys($json))->toBe(['movimientos', 'suma_neta', 'errores', 'sugerencias', 'ambiguas', 'movimientos_sin_calce', 'partidas_sin_calce'])
        ->and($json['movimientos'])->toBe(3)
        ->and($json['suma_neta'])->toBe(84000)
        ->and($json['errores'])->toBe([['fila' => 4, 'motivo' => 'fecha inválida']])
        ->and(array_column($json['sugerencias'], 'partidas', 'fila'))->toBe([2 => ['cob-1'], 3 => ['pag-1']])
        ->and($json['movimientos_sin_calce'])->toBe([5])
        ->and($json['partidas_sin_calce'])->toBe(['cob-9']);
});

it('la salida no contiene glosas, referencias ni RUT', function () {
    Artisan::call('conciliacion:ensayar', ['cartola' => $this->dir.'/cartola.csv', '--partidas' => $this->dir.'/partidas.json']);
    $salida = Artisan::output();

    foreach (['12.345.678', '12345678', '11.111.111', '11111111', 'TRANSF', 'PROVEEDOR', 'JUAN PEREZ', '8812', 'F-1001'] as $dato) {
        expect($salida)->not->toContain($dato);
    }
});

it('sin partidas deja todos los movimientos sin calce', function () {
    Artisan::call('conciliacion:ensayar', ['cartola' => $this->dir.'/cartola.csv']);
    $json = json_decode(trim(Artisan::output()), true, flags: JSON_THROW_ON_ERROR);

    expect($json['sugerencias'])->toBe([])->and($json['movimientos_sin_calce'])->toBe([2, 3, 5]);
});

it('falla con 1 y un mensaje fijo ante entradas inválidas', function (string $caso, string $mensaje) {
    $args = ['cartola' => $this->dir.'/cartola.csv'];
    match ($caso) {
        'sin cartola' => $args['cartola'] = $this->dir.'/no-existe.csv',
        'directorio' => $args['cartola'] = $this->dir,
        'perfil' => $args['--perfil'] = 'banco-inexistente',
        'partidas json' => [file_put_contents($this->dir.'/malas.json', '{no es json'), $args['--partidas'] = $this->dir.'/malas.json'],
        'monto float' => [file_put_contents($this->dir.'/malas.json', '[{"id":"a","fecha":"2026-11-01","monto":10.5}]'), $args['--partidas'] = $this->dir.'/malas.json'],
        'rut inválido' => [file_put_contents($this->dir.'/malas.json', '[{"id":"a","fecha":"2026-11-01","monto":10,"rut":"12.345.678-4"}]'), $args['--partidas'] = $this->dir.'/malas.json'],
        'fecha entera' => [file_put_contents($this->dir.'/malas.json', '[{"id":"a","fecha":20261101,"monto":10}]'), $args['--partidas'] = $this->dir.'/malas.json'],
        'falta clave' => [file_put_contents($this->dir.'/malas.json', '[{"id":"a","monto":10}]'), $args['--partidas'] = $this->dir.'/malas.json'],
        'ítem que no es objeto' => [file_put_contents($this->dir.'/malas.json', '[5, "x", [1,2]]'), $args['--partidas'] = $this->dir.'/malas.json'],
        'partidas grandes' => [config(['conciliacion.max_bytes_partidas' => 10]), $args['--partidas'] = $this->dir.'/partidas.json'],
        'grande' => config(['conciliacion.max_bytes' => 10]),
    };

    $codigo = Artisan::call('conciliacion:ensayar', $args);
    $salida = Artisan::output();

    expect($codigo)->toBe(1)
        ->and($salida)->toContain($mensaje)
        ->and($salida)->not->toContain($this->dir)
        ->and($salida)->not->toContain('12.345.678')
        ->and($salida)->not->toContain('12345678')
        ->and($salida)->not->toContain('20261101');
})->with([
    ['sin cartola', 'no se puede leer la cartola'],
    ['directorio', 'no se puede leer la cartola'],
    ['perfil', 'perfil desconocido: banco-inexistente'],
    ['partidas json', 'partidas inválidas'],
    ['monto float', 'partidas inválidas'],
    ['rut inválido', 'partidas inválidas'],
    ['fecha entera', 'partidas inválidas'],
    ['falta clave', 'partidas inválidas'],
    ['ítem que no es objeto', 'partidas inválidas'],
    ['partidas grandes', 'partidas demasiado grandes'],
    ['grande', 'cartola demasiado grande'],
]);
```

### Pasos

- `bash $S/verificar.sh mejora-brecha-erp 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/EnsayarConciliacionTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion/EnsayarConciliacionTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-brecha-erp 5 './vendor/bin/pint --test presets/modulos/conciliacion tests/Generador/Modulos/Conciliacion'`

Commit: `feat(conciliacion): comando de ensayo que no escribe ni imprime datos personales`.

## Verificación final

- `bash $S/verificar.sh mejora-brecha-erp final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Conciliacion tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Generador/Nucleo/ExclusionesTest.php'`
- `bash $S/verificar.sh mejora-brecha-erp final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- Escáneres acotados a las rutas del plan (las dos herramientas reciben una sola `ruta`, así que se corre una por cada una; `--todo` analiza esa ruta completa y no solo el diff):
  - `bash $S/verificar.sh mejora-brecha-erp final 'red-team-fuzzer --todo presets/modulos/conciliacion'`
  - `bash $S/verificar.sh mejora-brecha-erp final 'red-team-fuzzer --todo tests/Generador/Modulos/Conciliacion'`
  - `bash $S/verificar.sh mejora-brecha-erp final 'universal-pattern-detector --with-semgrep --todo presets/modulos/conciliacion'`
  - `bash $S/verificar.sh mejora-brecha-erp final 'universal-pattern-detector --with-semgrep --todo tests/Generador/Modulos/Conciliacion'`
  - Salida 1 = hallazgo alto: se corrige. Nunca se corre sobre `.`: reportaría código de otros carriles.

## Fuera de alcance

- **Fase 2:**
  - tablas (`conc_cuentas`, `conc_cartolas`, `conc_movimientos`, `conc_calces`);
  - tenant con `PerteneceATenant` de `comun`;
  - glosa con `CifradoCast`, y `rut_hash` y `huella` con `BlindIndex`;
  - adaptadores `FuenteDePartidas` de `caja` y `documentos`;
  - panel Filament con confirmar, descartar y calce manual;
  - outbox `conciliacion.calzado`;
  - ARCOP `FuenteDeDatosDelCliente`.
  Depende de que se construyan `nucleo-comun` y `caja`.
- **Fase 3:** conexión bancaria por API (decisión D3 de la spec).
- **Perfiles por banco** (BancoEstado, Santander, Chile, BCI): necesitan cartolas reales de muestra (D2). Este plan trae solo `generico`.
- XLS/XLSX/OFX, verificación de la cadena de saldos, tolerancia de monto por comisiones y montos con decimales o en otra moneda.
- Cualquier pantalla pública o de panel, y cualquier cambio en `app/`, `composer.json` o los módulos de Piezas comunes.
- Archivos de los carriles `mejora-rendimiento-nucleo`, `mejora-phpstan-baseline`, `mejora-i18n-nucleo` y `mejora-primer-uso`.
- Las exigencias de la fase 2 de la spec §4.4 (unicidad de calces confirmados, `lockForUpdate`, idempotencia del outbox, trazabilidad, escape de fórmulas en CSV, XXE en OFX, huella con ordinal): se escriben en la spec y se construyen en el plan de la fase 2, no aquí.

## Crítica Opus (solo lectura)

1-dic, subagente Opus de solo lectura: CAMBIOS (14 objeciones: signo del dinero, agrupada de signo mixto, validación de entrada y topes, referencias cortas, exigencias de fase 2 en la spec); aplicadas.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

> Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0): el plan ya trae la crítica Opus de solo lectura anotada arriba.


## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final` con el comando literal acordado por coordinación: `gh pr checks <N> -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks <N> -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.

PLAN_LISTO
