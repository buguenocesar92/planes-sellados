# Plan: delegado de protección de datos «por designar» (laravel-muni-shared 1.28.0)

Rama: `feature/claude-delegado-por-designar-r2-20261206` (worktree `/home/cesar/ai-worktrees/shared-delegado-r2`, desde `origin/develop` = `a27c91c`). No usar el worktree `shared-delegado` ni su rama: están abandonados.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

## Objetivo

Decisión de César (2026-12-06): el delegado de protección de datos (`PRIVACIDAD_DELEGADO`) lo designa la
Municipalidad por decreto. Mientras no exista, los documentos que el módulo Privacidad entrega —la copia de datos
al titular (`ExportacionDeDatos`) y el RAT en JSON (`privacidad:rat --json`)— muestran «por designar» en vez de
un campo vacío. El diagnóstico (`privacidad:diagnostico`) y la advertencia del RAT SIGUEN contándolo como
pendiente (FAILURE / advertencia), con un texto que dice que está pendiente de designación por decreto. Un valor
vacío, nulo, solo espacios o el literal «por designar» (sin distinguir mayúsculas) son lo mismo: pendiente.
La regla vive en UN solo lugar: la clase nueva `Muni\Shared\Privacidad\DelegadoDeProteccion`.

## Diagnóstico (archivo:línea)

Lectores del delegado (corrido por el arquitecto sobre `a27c91c`, `grep -rlw delegado src resources config`): `src/Privacidad/Console/ExportarRatCommand.php`, `src/Privacidad/Console/DiagnosticoCommand.php`, `src/Privacidad/ExportacionDeDatos.php` y `config/privacidad.php`. No hay ninguno en `resources/`. El grep literal de `responsable.delegado` solo encuentra `ExportacionDeDatos.php:84`, porque los otros dos leen el arreglo `responsable` y lo indexan por clave. Por eso la comprobación de la Tarea 2 usa la palabra `delegado` y no esa ruta.

Verificado sobre `origin/develop` (`a27c91c`):

- `config/privacidad.php:149` — `'delegado' => env('PRIVACIDAD_DELEGADO', ''),` (el bloque `responsable` está en
  `:146-150`; la instrucción citaba `:145`, que es el comentario anterior). Con `PRIVACIDAD_DELEGADO=` presente y
  vacía, `env()` devuelve `''`; con ausente, el default `''`. Se deja como está: la normalización va en la clase
  nueva, no en la config, para que el diagnóstico pueda seguir distinguiendo «pendiente» de «designado».
- `src/Privacidad/ExportacionDeDatos.php:84` — `'delegado' => (string) config('privacidad.responsable.delegado'),`
  → la copia al titular sale con `"delegado": ""`.
- `src/Privacidad/Console/ExportarRatCommand.php:62` — `'responsable' => config('privacidad.responsable'),` vuelca
  el responsable crudo al JSON del RAT (`""` o `null`).
- `src/Privacidad/Console/ExportarRatCommand.php:228-257` — `responsableIncompleto()`: el campo `delegado`
  (`:244`) se da por faltante con `blank()` (`:248`). Con «por designar» literal `blank()` es falso y la
  advertencia desaparece: ese es el defecto que hay que evitar.
- `src/Privacidad/Console/DiagnosticoCommand.php:112-142` — `revisarResponsable()`: `blank(config(...))` (`:119`)
  decide el faltante; el texto de «solo falta el delegado» está en `:134`, el `arreglo` en `:141`. `handle()`
  devuelve `self::FAILURE` (`:72`) si hay algún hallazgo. Con «por designar» literal el diagnóstico saldría
  APROBADO: es el otro defecto a evitar.
- Tests existentes que tocan el delegado (verificados; NINGUNO cambia con este plan, porque los textos nuevos
  conservan las subcadenas que esos tests afirman):
  - `tests/Privacidad/DiagnosticoAdopcionTest.php:83-100` afirma `PRIVACIDAD_DELEGADO`, `es una persona y no un
    buzón` y `not->toContain('contacto en blanco')`.
  - `tests/Privacidad/ExportarRatTest.php:167-185` afirma `contacto para ejercer derechos` y `delegado de
    protección de datos`; `:187-200` afirma `advertencias === []` con delegado real; `:202-206` la tabla.
  - `tests/Privacidad/ResolucionSolicitudTest.php:108-114` solo afirma `toHaveKey('nombre')` en `responsable`.
- No hay test de documentación que exija `## [Sin publicar]` (buscado `Sin publicar|CHANGELOG|docs/` en
  `tests/`: solo una referencia en comentario de `NnaTest.php:119`). El `CLAUDE.md` del repo pide lo contrario:
  cerrar la sección con versión y fecha ANTES de taguear. Última versión: `## [1.27.4] - 2026-12-05`
  (`CHANGELOG.md:10`) → la siguiente menor es **1.28.0** (API pública nueva: la clase `DelegadoDeProteccion`).
- `docs/privacidad/modulo.md:144-153` ya lista `PRIVACIDAD_DELEGADO=` en el bloque `.env` de adopción, sin
  explicar qué significa vacío.
- PHPStan del repo: `phpstan.neon` nivel 5. PHP `^8.3` (`composer.json:25`): el spread de arreglos con claves
  string es válido.

Comprobado por el arquitecto en una copia aparte (no en el worktree), con `vendor/` copiado del clon:
- Tests de la Tarea 1 sin la clase: `Class "Muni\Shared\Privacidad\DelegadoDeProteccion" not found`, salida 2.
  Con la clase: `10 passed`.
- Tests de la Tarea 2 con la clase pero sin cablear: `10 failed, 3 passed` (los 3 que pasan son los casos de
  delegado real/«por designar» que ya funcionaban por casualidad: quedan como guarda de regresión). Con el cambio:
  `13 passed`.
- Suite completa con el cambio: `781 passed, 7 skipped`; `pint --test` passed; `phpstan` `[OK] No errors`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una regla de normalización de un solo valor usada en
  cuatro puntos; basta una refactorización, no un patrón: **Extract Class** (la regla «¿está designado?» sale de
  los dos comandos y la exportación a `DelegadoDeProteccion`, https://refactoring.guru/extract-class) y
  **Replace Magic Number with Symbolic Constant** para la leyenda (`POR_DESIGNAR`,
  https://refactoring.guru/replace-magic-number-with-symbolic-constant). Nada de Strategy ni Null Object: no hay
  variantes de comportamiento que intercambiar.

## Por qué existe esta r2
El plan `delegado-por-designar` (sellado sobre `a27c91c`) traía dos comandos de verificación defectuosos, que detectó su constructor:
- **Regla única (Tarea 2):** `grep` sin `-r` sobre un directorio sale 2, y el `!` lo volvía 0. Era un falso verde.
- **Tarea 3:** `grep "Sin publicar"` chocaba con texto histórico de `CHANGELOG.md:378`. Era un falso rojo.

Esta r2 es el mismo plan con esos dos comandos corregidos (la regla única exige ahora grep con salida 1 exacta, y la Tarea 3 busca la **sección** `## [Sin publicar]` y comprueba que el CHANGELOG solo agrega líneas). Se construye desde cero sobre `a27c91c`, en la rama `feature/claude-delegado-por-designar-r2-20261206`, para que la revisión vea el diff completo. La rama anterior se abandona.

## Tarea 1 — Clase `DelegadoDeProteccion` (la regla única)

Archivos:
- crear `src/Privacidad/DelegadoDeProteccion.php`
- crear `tests/Privacidad/DelegadoDeProteccionTest.php`

Contrato exacto (`final class`, métodos estáticos, sin estado):

```php
<?php

declare(strict_types=1);

namespace Muni\Shared\Privacidad;

/**
 * Qué cuenta como delegado de protección de datos DESIGNADO.
 *
 * Lo designa la Municipalidad por decreto. Mientras ese decreto no exista,
 * `PRIVACIDAD_DELEGADO` queda vacía (o alguien escribe «por designar») y los
 * documentos que salen del módulo —la copia al titular y el RAT— dicen
 * «por designar» en vez de un campo en blanco. El diagnóstico y la advertencia
 * del RAT siguen contándolo como pendiente: la leyenda no resuelve la
 * obligación.
 */
final class DelegadoDeProteccion
{
    public const POR_DESIGNAR = 'por designar';

    /**
     * El nombre del delegado, recortado, o null si está pendiente: ausente,
     * vacío, en blanco, no es texto, o dice «por designar» (sin distinguir
     * mayúsculas).
     */
    public static function designado(mixed $valor): ?string
    {
        if (! is_string($valor)) {
            return null;
        }

        $limpio = trim($valor);

        if ($limpio === '' || mb_strtolower($limpio) === self::POR_DESIGNAR) {
            return null;
        }

        return $limpio;
    }

    /** Lo que va impreso en un documento: el nombre, o «por designar». */
    public static function paraDocumento(mixed $valor): string
    {
        return self::designado($valor) ?? self::POR_DESIGNAR;
    }
}
```

Test completo (escribirlo primero, tal cual):

```php
<?php

declare(strict_types=1);

use Muni\Shared\Privacidad\DelegadoDeProteccion;

/**
 * El delegado de protección de datos lo designa la Municipalidad por decreto.
 * Mientras ese decreto no exista, los documentos que salen del módulo dicen
 * «por designar» en vez de un campo en blanco, y el diagnóstico lo sigue
 * contando como pendiente. Esta clase es el ÚNICO lugar que decide qué cuenta
 * como «designado»: la exportación al titular, el RAT, su advertencia y el
 * diagnóstico la consultan a ella.
 */
it('expone la leyenda «por designar» como constante', function (): void {
    expect(DelegadoDeProteccion::POR_DESIGNAR)->toBe('por designar');
});

it('no da por designado un valor vacío, nulo, en blanco o que dice «por designar»', function (mixed $valor): void {
    expect(DelegadoDeProteccion::designado($valor))->toBeNull()
        ->and(DelegadoDeProteccion::paraDocumento($valor))->toBe('por designar');
})->with([
    'vacío' => [''],
    'nulo' => [null],
    'solo espacios' => ['   '],
    'tabulador y salto' => ["\t\n"],
    '«por designar» literal' => ['por designar'],
    '«por designar» con mayúsculas y espacios' => ['  Por Designar  '],
    'no es texto' => [['Ana']],
]);

it('devuelve el nombre del delegado designado, recortado', function (): void {
    expect(DelegadoDeProteccion::designado('  Ana Pérez Rojas  '))->toBe('Ana Pérez Rojas')
        ->and(DelegadoDeProteccion::paraDocumento('  Ana Pérez Rojas  '))->toBe('Ana Pérez Rojas');
});

it('config/privacidad.php entrega PRIVACIDAD_DELEGADO crudo y la clase lo recorta; vacía queda pendiente', function (): void {
    // env() lee $_SERVER, $_ENV y getenv(): se fijan los tres y se restauran,
    // para que el entorno real del proceso no se cuele en el test.
    $variable = 'PRIVACIDAD_DELEGADO';
    $previos = [$_SERVER[$variable] ?? null, $_ENV[$variable] ?? null, getenv($variable)];

    $fijar = function (string $valor) use ($variable): array {
        $_SERVER[$variable] = $valor;
        $_ENV[$variable] = $valor;
        putenv($variable.'='.$valor);

        return require dirname(__DIR__, 2).'/config/privacidad.php';
    };

    try {
        $conNombre = $fijar('  Ana  ');
        $vacia = $fijar('');
    } finally {
        [$server, $env, $getenv] = $previos;
        if ($server === null) {
            unset($_SERVER[$variable]);
        } else {
            $_SERVER[$variable] = $server;
        }
        if ($env === null) {
            unset($_ENV[$variable]);
        } else {
            $_ENV[$variable] = $env;
        }
        putenv($getenv === false ? $variable : $variable.'='.$getenv);
    }

    expect($conNombre['responsable']['delegado'])->toBe('  Ana  ')
        ->and($vacia['responsable']['delegado'])->toBe('')
        ->and(DelegadoDeProteccion::designado($conNombre['responsable']['delegado']))->toBe('Ana')
        ->and(DelegadoDeProteccion::designado($vacia['responsable']['delegado']))->toBeNull()
        ->and(DelegadoDeProteccion::paraDocumento($vacia['responsable']['delegado']))->toBe('por designar');
});
```

Verificación:
- Rojo (antes de crear la clase): `bash $S/verificar.sh delegado-por-designar-r2 1 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Privacidad/DelegadoDeProteccionTest.php'`
  — esperado: falla con `Class "Muni\Shared\Privacidad\DelegadoDeProteccion" not found`.
- Verde: `bash $S/verificar.sh delegado-por-designar-r2 1 'XDEBUG_MODE=off vendor/bin/pest tests/Privacidad/DelegadoDeProteccionTest.php'`
  — esperado: `10 passed`.

Criterios de aceptación:
- Fuera de comentarios, la cadena `'por designar'` aparece UNA sola vez en `src/`: la constante `POR_DESIGNAR`.
- `config/privacidad.php` NO se modifica.

Commit: `git add -- src/Privacidad/DelegadoDeProteccion.php tests/Privacidad/DelegadoDeProteccionTest.php && git -c core.fsmonitor=false commit --only -- src/Privacidad/DelegadoDeProteccion.php tests/Privacidad/DelegadoDeProteccionTest.php`
(mensaje sugerido: «privacidad: DelegadoDeProteccion decide cuándo el delegado está designado, para que vacío y "por designar" valgan lo mismo»).

## Tarea 2 — Exportación, RAT y diagnóstico usan la regla única

Archivos:
- `src/Privacidad/ExportacionDeDatos.php`
- `src/Privacidad/Console/ExportarRatCommand.php`
- `src/Privacidad/Console/DiagnosticoCommand.php`
- crear `tests/Privacidad/DelegadoPorDesignarTest.php`

Cambios exactos (validados por el arquitecto en una copia; aplicar estos fragmentos):

1. `ExportacionDeDatos.php:84` (mismo namespace, sin `use`):
   ```php
   'delegado' => DelegadoDeProteccion::paraDocumento(config('privacidad.responsable.delegado')),
   ```
2. `ExportarRatCommand.php`:
   - agregar `use Muni\Shared\Privacidad\DelegadoDeProteccion;` después de `use Illuminate\Support\Collection;`;
   - `:62` pasa a:
     ```php
     'responsable' => [
         ...(array) config('privacidad.responsable', []),
         'delegado' => DelegadoDeProteccion::paraDocumento(config('privacidad.responsable.delegado')),
     ],
     ```
   - en `responsableIncompleto()`, la etiqueta del delegado y el filtro:
     ```php
     'delegado' => 'delegado de protección de datos (pendiente de designación por decreto municipal; mientras tanto los documentos dicen «'.DelegadoDeProteccion::POR_DESIGNAR.'»)',
     ```
     ```php
     ->filter(fn (string $etiqueta, string $clave): bool => $clave === 'delegado'
         ? DelegadoDeProteccion::designado($responsable[$clave] ?? null) === null
         : blank($responsable[$clave] ?? null))
     ```
     En el docblock de `responsableIncompleto()`, después de la línea `     * resuelto, no si la variable existe.`
     (`ExportarRatCommand.php:235`) y antes de `     */`, agregar exactamente estas dos líneas:
     Las dos líneas llevan **exactamente 5 espacios** antes del `*`, igual que `ExportarRatCommand.php:235` (la sangría de abajo es solo de markdown):
     ```php
     *
     * El delegado se evalúa con DelegadoDeProteccion::designado(): vacío o «por designar» siguen contando como faltante.
     ```
3. `DiagnosticoCommand.php`:
   - agregar `use Muni\Shared\Privacidad\DelegadoDeProteccion;` después de `use Muni\Shared\Privacidad\Contratos\ResuelveTitularesVencidos;`;
   - filtro de `revisarResponsable()` (`:119`):
     ```php
     ])->filter(fn (string $var, string $clave): bool => $clave === 'delegado'
         ? DelegadoDeProteccion::designado(config('privacidad.responsable.delegado')) === null
         : blank(config("privacidad.responsable.{$clave}")));
     ```
   - consecuencia de `$faltaSoloDelegado` (`:134`):
     ```php
     $faltaSoloDelegado => 'El delegado de protección de datos está pendiente de designación por decreto: la copia que se entrega al titular y el RAT en JSON dicen «'.DelegadoDeProteccion::POR_DESIGNAR.'». La ley pide saber a QUIÉN responde el tratamiento, y designarlo es un acto del municipio: no se resuelve poniendo el mismo correo de contacto, porque es una persona y no un buzón.',
     ```
   - `arreglo` (`:141`):
     ```php
     'arreglo' => 'Definir esas variables en el .env. Qué correo y qué persona van ahí lo decide el municipio.'
         .($faltantes->has('delegado')
             ? ' El delegado lo designa la Municipalidad por decreto; escribir «'.DelegadoDeProteccion::POR_DESIGNAR.'» en PRIVACIDAD_DELEGADO no lo da por designado.'
             : ''),
     ```

Test completo (escribirlo primero, tal cual):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Muni\Shared\Privacidad\BaseLicitud;
use Muni\Shared\Privacidad\Contratos\PropagaSupresion;
use Muni\Shared\Privacidad\Contratos\ResuelveTitularesVencidos;
use Muni\Shared\Privacidad\ExportacionDeDatos;
use Muni\Shared\Privacidad\Modelos\Finalidad;
use Muni\Shared\Privacidad\SupresionSoloLocal;
use Muni\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;

/**
 * Decisión de la Municipalidad (2026-12-06): el delegado de protección de datos
 * se designa por decreto. Mientras no exista, la copia que se le entrega al
 * titular y el RAT dicen «por designar» —no un campo en blanco—, y el
 * diagnóstico y la advertencia del RAT lo siguen contando como PENDIENTE: la
 * leyenda no resuelve la obligación, solo deja de entregar un documento con un
 * hueco.
 */
beforeEach(function (): void {
    // Mismo patrón que ExportarRatTest: se fija el ancho y se restaura después,
    // para que el resultado de otros tests no dependa del orden.
    $this->anchoOriginal = getenv('COLUMNS');
    putenv('COLUMNS=200');

    config([
        'privacidad.sistema' => 'demo',
        'privacidad.responsable.nombre' => 'I. Municipalidad de Prueba',
        'privacidad.responsable.contacto' => 'privacidad@example.cl',
        'privacidad.responsable.delegado' => null,
        'privacidad.disco_evidencia' => 'local',
    ]);

    Finalidad::create([
        'sistema' => 'demo',
        'codigo' => 'registro',
        'nombre' => 'Registro',
        'descripcion' => 'Registro de prueba',
        'base_licitud' => BaseLicitud::FuncionLegal,
        'norma_habilitante' => 'Ley de prueba, art. 1',
        'plazo_retencion_meses' => 12,
        'activa' => true,
    ]);

    app()->bind(ResuelveTitularesVencidos::class, fn () => new class implements ResuelveTitularesVencidos
    {
        public function vencidos(Finalidad $finalidad): iterable
        {
            return [];
        }
    });
    app()->bind(PropagaSupresion::class, SupresionSoloLocal::class);
});

afterEach(fn () => putenv($this->anchoOriginal === false ? 'COLUMNS' : "COLUMNS={$this->anchoOriginal}"));

dataset('delegado pendiente', [
    'vacío' => [''],
    'nulo' => [null],
    'solo espacios' => ['   '],
    '«por designar» literal' => ['por designar'],
]);

it('la copia para el titular dice «por designar» mientras el delegado está pendiente', function (mixed $delegado): void {
    config(['privacidad.responsable.delegado' => $delegado]);
    $titular = PersonaDePrueba::create(['nombre' => 'Rocío Paredes', 'documento' => '11.111.111-1']);

    $datos = app(ExportacionDeDatos::class)->paraTitular($titular);

    expect($datos['responsable']['delegado'])->toBe('por designar')
        ->and($datos['responsable']['nombre'])->toBe('I. Municipalidad de Prueba')
        ->and($datos['responsable']['contacto'])->toBe('privacidad@example.cl');

    $json = json_decode(app(ExportacionDeDatos::class)->comoJson($titular), true, flags: JSON_THROW_ON_ERROR);
    expect($json['responsable']['delegado'])->toBe('por designar');
})->with('delegado pendiente');

it('la copia para el titular nombra al delegado designado', function (): void {
    config(['privacidad.responsable.delegado' => '  Ana Pérez Rojas  ']);
    $titular = PersonaDePrueba::create(['nombre' => 'Rocío Paredes', 'documento' => '11.111.111-1']);

    $datos = app(ExportacionDeDatos::class)->paraTitular($titular);

    expect($datos['responsable']['delegado'])->toBe('Ana Pérez Rojas');
});

it('el RAT en json dice «por designar» y sigue advirtiendo que el delegado está pendiente', function (mixed $delegado): void {
    config(['privacidad.responsable.delegado' => $delegado]);

    $codigo = Artisan::call('privacidad:rat', ['--json' => true]);
    $rat = json_decode(Artisan::output(), true, flags: JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(0)
        ->and($rat['responsable'])->toBe([
            'nombre' => 'I. Municipalidad de Prueba',
            'contacto' => 'privacidad@example.cl',
            'delegado' => 'por designar',
        ]);

    $advertencia = collect($rat['advertencias'])
        ->first(fn (string $a): bool => str_contains($a, 'responsable del tratamiento está incompleto'));

    expect($advertencia)
        ->not->toBeNull()
        ->toContain('delegado de protección de datos')
        ->toContain('pendiente de designación por decreto')
        ->not->toContain('contacto para ejercer derechos')
        ->not->toContain('nombre del responsable');
})->with('delegado pendiente');

it('el RAT en json nombra al delegado designado y no advierte nada del responsable', function (): void {
    config(['privacidad.responsable.delegado' => 'Ana Pérez Rojas']);

    $codigo = Artisan::call('privacidad:rat', ['--json' => true]);
    $rat = json_decode(Artisan::output(), true, flags: JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(0)
        ->and($rat['responsable']['delegado'])->toBe('Ana Pérez Rojas')
        ->and($rat['advertencias'])->toBe([]);
});

it('el diagnóstico sigue reprobando con el delegado vacío o «por designar» y dice que se designa por decreto', function (mixed $delegado): void {
    config(['privacidad.responsable.delegado' => $delegado]);

    $salida = Artisan::call('privacidad:diagnostico');
    $texto = Artisan::output();

    // Es lo único que falta: si «por designar» contara como designado, el
    // diagnóstico saldría aprobado.
    expect($salida)->toBe(1)
        ->and($texto)->toContain('Falta 1 cosa para')
        ->and($texto)->toContain('PRIVACIDAD_DELEGADO')
        ->and($texto)->toContain('pendiente de designación por decreto')
        ->and($texto)->toContain('es una persona y no un buzón')
        ->and($texto)->not->toContain('contacto en blanco');
})->with([
    'vacío' => [''],
    '«por designar» literal' => ['por designar'],
]);

it('el diagnóstico aprueba cuando el delegado está designado', function (): void {
    config(['privacidad.responsable.delegado' => 'Ana Pérez Rojas']);

    $salida = Artisan::call('privacidad:diagnostico');

    expect($salida)->toBe(0)
        ->and(Artisan::output())->not->toContain('PRIVACIDAD_DELEGADO');
});
```

Verificación:
- Rojo (con la Tarea 1 hecha, antes de cablear): `bash $S/verificar.sh delegado-por-designar-r2 2 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Privacidad/DelegadoPorDesignarTest.php'`
  — esperado: `10 failed, 3 passed`.
- Verde: `bash $S/verificar.sh delegado-por-designar-r2 2 'XDEBUG_MODE=off vendor/bin/pest tests/Privacidad/DelegadoPorDesignarTest.php tests/Privacidad/DiagnosticoAdopcionTest.php tests/Privacidad/ExportarRatTest.php tests/Privacidad/ResolucionSolicitudTest.php'`
  — esperado: todo verde; los tres archivos existentes pasan SIN modificarlos.
- Regla única: `bash $S/verificar.sh delegado-por-designar-r2 2 'test "$(command grep -rniP "\x27por designar\x27" src | wc -l)" = 1; a=$?; command grep -rnE "(blank|trim)\(.*delegado" src/Privacidad/Console src/Privacidad/ExportacionDeDatos.php; b=$?; test $a -eq 0 -a $b -eq 1'`
  — esperado: salida 0. El primer grep busca la cadena entre comillas simples de PHP (`'por designar'`, sin
  distinguir mayúsculas; los comentarios usan «» y no cuentan) y debe hallar UNA línea: la constante. El segundo
  no debe hallar ningún `blank(`/`trim(` sobre el delegado en los comandos ni en la exportación.

Criterios de aceptación:
- `DiagnosticoAdopcionTest.php`, `ExportarRatTest.php` y `ResolucionSolicitudTest.php` no se editan.
- En `src/` no aparece la cadena `'por designar'` fuera de la constante; los textos usan `DelegadoDeProteccion::POR_DESIGNAR`.
- La regla «¿designado?» solo vive en `DelegadoDeProteccion::designado()`: ni `blank()` ni `trim()` ad hoc para el delegado en los comandos.

- Lectores únicos: todo archivo de `src/` o `resources/` que nombre `delegado` es uno de los tres cableados o la clase misma, y cada uno de los tres usa la clase:
  `bash $S/verificar.sh delegado-por-designar-r2 2 'test "$(command grep -rlw delegado src resources | sort | tr "\n" " ")" = "src/Privacidad/Console/DiagnosticoCommand.php src/Privacidad/Console/ExportarRatCommand.php src/Privacidad/DelegadoDeProteccion.php src/Privacidad/ExportacionDeDatos.php " && for f in src/Privacidad/Console/DiagnosticoCommand.php src/Privacidad/Console/ExportarRatCommand.php src/Privacidad/ExportacionDeDatos.php; do command grep -q "DelegadoDeProteccion::" "$f" || exit 1; done'`

Commit: `git add -- tests/Privacidad/DelegadoPorDesignarTest.php && git -c core.fsmonitor=false commit --only -- src/Privacidad/ExportacionDeDatos.php src/Privacidad/Console/ExportarRatCommand.php src/Privacidad/Console/DiagnosticoCommand.php tests/Privacidad/DelegadoPorDesignarTest.php`
(mensaje sugerido: «privacidad: la copia al titular y el RAT dicen "por designar" sin dar al delegado por designado»).

## Tarea 3 — CHANGELOG 1.28.0 y documentación del módulo

Archivos:
- `CHANGELOG.md`
- `docs/privacidad/modulo.md`

1. `CHANGELOG.md`: insertar, justo antes de `## [1.27.4] - 2026-12-05` (línea 10), esta entrada (formato del repo:
   Keep a Changelog en español, líneas ≤ 115 columnas, secciones `### Añadido` / `### Cambiado` / `### Qué se rompe al subir` / `### Qué hacer al subir`).
   No crear `## [Sin publicar]`: el repo cierra la sección con versión y fecha antes del tag (CLAUDE.md, «Cómo se publica»).

   ```markdown
   ## [1.28.0] - 2026-12-06

   Menor: sin migraciones ni configuración nueva.

   ### Añadido

   - `Muni\Shared\Privacidad\DelegadoDeProteccion`: decide en un solo lugar si el delegado de protección de datos
     está designado. `designado($valor)` devuelve el nombre recortado, o `null` si `PRIVACIDAD_DELEGADO` está
     ausente, vacía, en blanco o dice «por designar» (sin distinguir mayúsculas); `paraDocumento($valor)` devuelve
     el nombre o la leyenda `DelegadoDeProteccion::POR_DESIGNAR`.

   ### Cambiado

   - El delegado lo designa la Municipalidad por decreto. Mientras no exista, la copia de datos que se le entrega
     al titular (`ExportacionDeDatos`) y el RAT en JSON (`privacidad:rat --json`) dicen «por designar» en
     `responsable.delegado`, en vez de `""` o `null`.
   - `privacidad:diagnostico` y la advertencia del RAT siguen contando al delegado como pendiente —también si el
     `.env` dice literalmente «por designar»— y ahora lo explican como pendiente de designación por decreto.

   ### Qué se rompe al subir

   - `responsable.delegado` ya no viene `""` ni `null` en la copia al titular ni en el RAT en JSON: viene
     «por designar». Quien decida «falta el delegado» con `blank()` o `=== ''` sobre esos documentos lo dará por
     designado; debe usar `DelegadoDeProteccion::designado()`. El 2026-12-06 se revisaron `laravel-arcop-panel` y
     `laravel-muni-ui` en clones locales de `develop` del 2026-10-24, que pueden estar desfasados, y ninguno leía
     el delegado. Los demás consumidores no se revisaron. Como sus constraints `^1.x` ya admiten la 1.28.0, el
     cambio les llega con el próximo `composer update`: hay que revisarlos antes de publicar el tag.

   ### Qué hacer al subir

   - Cuando exista el decreto, poner el nombre en `PRIVACIDAD_DELEGADO`. Escribir «por designar» ahí no lo da por
     designado: el diagnóstico sigue reprobando.
   ```

2. `docs/privacidad/modulo.md`: justo después del bloque ```` ``` ```` del `.env` de adopción que termina en
   `PRIVACIDAD_RETENCION_HORA=03:30` (línea 152), después de la valla de cierre del bloque (línea 153), y antes del párrafo que empieza con
   `` `PRIVACIDAD_RETENCION_HORA` es **paso obligatorio de adopción** ``, insertar este párrafo (separado por una
   línea en blanco antes y después):

   ```markdown
   `PRIVACIDAD_DELEGADO=` vacía es lo correcto mientras la Municipalidad no designe al delegado de protección de
   datos: lo designa por decreto. Hasta entonces la copia que se le entrega al titular y el RAT en JSON dicen
   «por designar» en `responsable.delegado`, y `privacidad:diagnostico` y la advertencia del RAT lo siguen
   contando como pendiente de designación por decreto (el diagnóstico no sale aprobado). Escribir
   `PRIVACIDAD_DELEGADO="por designar"` vale lo mismo que dejarla vacía: no lo da por designado. Cuando exista el
   decreto, va el nombre de la persona designada —no un correo: es una persona, no un buzón—. La regla vive en
   `Muni\Shared\Privacidad\DelegadoDeProteccion`.
   ```

Verificación:
- `bash $S/verificar.sh delegado-por-designar-r2 3 'command grep -q "^## \[1.28.0\] - 2026-12-06$" CHANGELOG.md && test "$(command grep -n "^## \[" CHANGELOG.md | head -1)" = "10:## [1.28.0] - 2026-12-06" && command grep -q "PRIVACIDAD_DELEGADO=. vacía es lo correcto" docs/privacidad/modulo.md && command grep -n "PRIVACIDAD_DELEGADO=. vacía es lo correcto" docs/privacidad/modulo.md | command grep -q "^155:" && ! command grep -qE "^## \[Sin publicar\]" CHANGELOG.md && test "$(git diff --numstat a27c91c -- CHANGELOG.md | cut -f2)" = 0 && test -z "$(git diff -U0 a27c91c -- CHANGELOG.md | command grep -E "^\+[^+]" | awk "length > 116")"'`
  — esperado: salida 0.

Criterios de aceptación:
- La entrada 1.28.0 queda primera entre las versiones, con fecha 2026-12-06, y la 1.27.4 intacta.
- No se cambia la versión en ningún otro archivo (el paquete no declara `version` en `composer.json`; el tag lo crea
  y lo empuja César).

Commit: `git -c core.fsmonitor=false commit --only -- CHANGELOG.md docs/privacidad/modulo.md`
(mensaje sugerido: «docs: 1.28.0 documenta el delegado "por designar" mientras no haya decreto»).

## Verificación final

```bash
bash $S/verificar.sh delegado-por-designar-r2 final 'XDEBUG_MODE=off vendor/bin/pest'
bash $S/verificar.sh delegado-por-designar-r2 final 'git diff --quiet a27c91c -- config/privacidad.php'
bash $S/verificar.sh delegado-por-designar-r2 final 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash $S/verificar.sh delegado-por-designar-r2 final './vendor/bin/pint --test'
bash $S/verificar.sh delegado-por-designar-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh delegado-por-designar-r2 final 'universal-pattern-detector --with-semgrep .'
```

Esperado: Pest todo verde (referencia del arquitecto: `781 passed, 7 skipped`; los skips son los de MariaDB,
preexistentes), PHPStan `[OK] No errors`, Pint `passed`, escáneres con salida 0.
`composer test:mariadb` no corre aquí (requiere Docker): lo exige el CLAUDE.md del repo antes de PUBLICAR, y la
publicación queda fuera de alcance. El cambio no toca SQL ni migraciones.

## Fuera de alcance

- Publicar el tag `v1.28.0` y empujarlo (lo hace César), push de la rama, PR y merge.
- Subir el constraint de `laravel-muni-shared` en seguridad-graneros, inventario u otros consumidores (va aparte).
- `composer test:mariadb`.
- Cambiar `config/privacidad.php` o `VariableDeEntorno`: la config sigue entregando el valor crudo.
- Cambiar la salida en tabla de `privacidad:rat` (no imprime el delegado) o cualquier vista de `laravel-muni-ui`.
- Modificar los tests existentes `DiagnosticoAdopcionTest.php`, `ExportarRatTest.php`, `ResolucionSolicitudTest.php`.
- Revisar si los consumidores distintos de `laravel-arcop-panel` y `laravel-muni-ui` deciden «falta el delegado»
  con `blank()`/`=== ''` sobre la copia o el RAT: riesgo pendiente ANTES de publicar la 1.28.0 (el arquitecto
  revisó esos dos, en sus clones locales de `develop` del 2026-10-24, y ninguno menciona el delegado).
- Actualizar el `CLAUDE.md` del repo (su «Versión vigente» ya está desfasada; no es parte de esta tarea).

## Objeciones descartadas

Ninguna. Las seis objeciones de la crítica (`critica-plan.md`) se aceptaron:
1. verificación mecánica de la regla única (Tarea 2, «Regla única»; se usó `'por designar'` entre comillas simples
   en vez de la cadena suelta, porque los docblocks nuevos la mencionan entre «» y el conteo exacto fallaría);
2. «Qué se rompe al subir» con la búsqueda en arcop-panel y muni-ui, y el resto como riesgo en «Fuera de alcance»;
3. texto del diagnóstico sin afirmar de más sobre la tabla del RAT;
4. restauración de `COLUMNS` en el test nuevo;
5. texto y posición exactos del docblock;
6. referencia de línea de `modulo.md`.

## Reglas para el constructor

- Sin Docker y sin red (nada de `composer install/update`, `gh`, `git fetch/push`). `vendor/` ya está en el worktree.
- No leer `.env` ni `.env.*` (salvo `.env.example`).
- No editar `verificacion.txt` (solo lo escribe `verificar.sh`, de solo anexar), este plan ni la skill.
- TDD por tarea: test primero, `verificar.sh … --rojo`, código mínimo, `verificar.sh` verde.
- Los archivos nuevos se agregan con `git add -- <ruta exacta>` antes del commit; nunca `-A` ni `.`.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español con el porqué,
  sin `Co-Authored-By` ni ninguna atribución a IA. Sin `git add -A`, sin `reset`, sin push.
- No relajar aserciones: los tests de este plan van tal cual; si uno no pasa, se corrige el código, no el test.
  Si el plan está mal, escribir `bloqueo.md` con la evidencia y parar.
- Los hooks no se rodean (`--no-verify`, `core.hooksPath`, variables `_OMITIR`): si un hook falla, se reporta.

PLAN_LISTO
