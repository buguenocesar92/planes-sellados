# Plan: cargador y proyector de estado (traductor E1, carril 4b)

Worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1` (local, sin push).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=traductor-estado` · `D=.superpowers/minimax/traductor-estado`

## Diagnóstico

- El original guarda un JSON; el módulo, tablas. El spec (§6.4) define la equivalencia por una proyección canónica:
  un **cargador** JSON→tablas y un **proyector** tablas→JSON generados del IR, sin IA. No existen.
- Qué emite hoy el importador para cada tipo (`generador/Importador/Emisor/MigracionPortableEmitter.php:148-164`):
  `string(n, largo)`, `text`, `integer`, `bigInteger`, `decimal(p, e)`, `boolean`, `dateTime` **sin precisión de
  milisegundos**, `json`, y `enum` como `string`. Añade siempre `timestamps()` (`:70-81`). La clave primaria
  `string` sale como `$table->string('id', 64)->primary()` (`:86-94`).
- El modelo Eloquent emitido no declara `$keyType` ni `$incrementing`
  (`generador/Importador/Emisor/ModeloEloquentEmitter.php`, sin coincidencias de `keyType|incrementing`), la clave
  primaria no está en `$fillable` (`:258-275`) y un campo `enum` valida en `saving` (`:28-38`). Con clave `string`
  Eloquent la leería como entero. **Por eso cargador y proyector usan el constructor de consultas
  (`ConnectionInterface`), no los modelos.**
- `Compilador::EMISORES` (`generador/Importador/Compilador.php:33-43`) es lo que `module verify` re-emite; añadirle
  un emisor rompería el módulo `veterinaria` versionado. Este carril define un emisor **aparte**, que devuelve
  archivos en memoria; integrarlo en el manifiesto es del carril 6.
- La forma observada (carril 3b) da en `informe-observar.json` el mapa `campos` (campo del IR → nombre original) y
  `forma` (entidad → colección y clase), pero **no** dice si un campo anulable se vio como `null`, como ausente o
  de las dos maneras (`data-py/src/hefesto_data/traductor/observar/nucleo.py`). El proyector lo necesita para
  emitir `null` u omitir la clave como el original.
- Patrón para ejecutar lo emitido en un test: temporal + `require_once` + migraciones a mano sobre sqlite en
  memoria (`tests/Generador/Importador/Emisores/ApoyoEmisores.php:115-136`,
  `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:35-48`). `ModuloIr::desdeArray`
  (`generador/Importador/Ir/ModuloIr.php:45`) y `ValidadorIr::delScaffold` (`ValidadorIr.php:62-65`).

## Decisiones de diseño (cerradas)

1. **Python, ampliación de la forma observada.** `informe["vistos"] = {Entidad: {campo_ir: [tipos]}}`, con las
   entidades y campos en el mismo orden que `informe["campos"]` y los tipos ordenados alfabéticamente entre
   `ausente`, `bool`, `dict`, `float`, `int`, `list`, `null`, `str`. Sin dorados, cada entidad tiene `{}`.
2. **PHP, tres piezas** (las dos primeras en `generador/Traductor/Estado/`, el emisor en `generador/Traductor/Emisor/`):
   - `FormaDeEstado::desde(ModuloIr $modulo, array $mapas, array $informe): self`, `->aArray(): array`,
     `->sinOriginal(): list<string>`. Valida y produce el **esquema de estado** (un arreglo de datos).
   - `Runtime/{Cargador,Proyector,Canon,ErrorDeEstado}.php` (namespace `Generador\Traductor\Estado\Runtime`):
     genéricos, autocontenidos; el único `use` permitido es `Illuminate\Database\ConnectionInterface`.
   - `Generador\Traductor\Emisor\EstadoEmitter::emitir(FormaDeEstado $forma): list<ArchivoEmitido>`: copia el runtime cambiando solo la línea
     `namespace` a `App\Modulos\<Studly>\Traduccion\Estado` y emite `EsquemaDeEstado.php`
     (`final class EsquemaDeEstado { public const array ESQUEMA = …; }`, escrito con `var_export`). Rutas:
     `app/Modulos/<Studly>/Traduccion/Estado/{Canon,Cargador,ErrorDeEstado,EsquemaDeEstado,Proyector}.php`.
     Reutiliza `ArchivoEmitido` y `Nombres` del importador. No se añade a `Compilador::EMISORES`.
3. **Esquema de estado** (lo que devuelve `aArray()`):
   ```php
   ['slug' => 'tienda', 'entidades' => [
       'Orders' => ['tabla' => 'tienda_orders', 'clase' => 'coleccion', 'coleccion' => 'orders', 'clave' => 'id',
                    'sintetica' => false, 'campos' => [
           'request_id' => ['original' => 'requestId', 'tipo' => 'string', 'nulo' => 'prohibido'],
           'status' => ['original' => 'status', 'tipo' => 'enum', 'nulo' => 'prohibido',
                        'mapa' => ['draft' => 'draft', 'paid' => 'paid', …]],   // original => ir
       ]],
   ]]
   ```
   Entidades en el orden del módulo; campos en el orden de `fields`. `clave` es el campo primario; `sintetica` es
   `true` si ese campo está en `forma[Entidad].sinteticos` (entonces no aparece en `campos` y la fila única lleva
   el valor `unico`). `mapa` solo en `enum`. `coleccion` es `''` en la clase `raiz`.
4. **Política `nulo`** por campo: no anulable → `prohibido`; anulable y visto `null` pero no `ausente` → `null`;
   visto `ausente` pero no `null` → `omitir`; cualquier otro caso → `ambiguo`.
5. **Errores de `FormaDeEstado`** (`ErrorDeForma extends \RuntimeException`, `public readonly string $codigo`):
   `informe_invalido` (faltan `forma`, `campos` o `vistos`, o no son objetos de textos), `entidad_sin_forma`,
   `clase_desconocida`, `tipo_no_soportado` (se soportan `uuid`, `string`, `text`, `int`, `bigint`, `decimal`,
   `boolean`, `datetime`, `enum`, `json`), `enum_sin_mapa`, `campo_sin_original` (campo no sintético y **no
   anulable** que no está en `campos`). Un campo anulable sin original no entra en el esquema y se lista en
   `sinOriginal()` como `Entidad.campo`.
6. **Cargador** `new Cargador(ConnectionInterface $bd, array $esquema)`, `cargar(\stdClass $estado): void`. En una
   transacción: vacía las tablas del esquema y carga el estado. El estado es el de `json_decode($json, false)`.
   - `coleccion`: `estado->{coleccion}` es una lista de objetos; si la clave falta, la tabla queda vacía.
   - `objeto`: `estado->{coleccion}` es un objeto → una fila con clave `unico`.
   - `raiz`: cada campo se lee de `estado->{original}` → una fila con clave `unico`.
   - Conversión por tipo: `string`/`text`/`uuid` exigen texto; `int`/`bigint` exigen entero (no booleano, no
     decimal con fracción); `decimal` acepta entero o decimal finito; `boolean` exige booleano; `datetime` exige
     `^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d\.000Z$` y se guarda como `Y-m-d H:i:s` (UTC); `enum` se traduce con `mapa`;
     `json` se guarda con `json_encode` conservando objetos vacíos y sin escapar Unicode ni barras.
   - Nulos: un `null` o una clave ausente se guardan como `NULL` salvo en `prohibido`.
   - `ErrorDeEstado extends \RuntimeException` con `public readonly string $codigo` y `public readonly string $ruta`
     (p. ej. `orders/0/total`). Códigos: `clave_no_declarada` (clave del estado o de un registro que el esquema no
     conoce: nunca se descarta un dato en silencio), `coleccion_invalida`, `tipo_invalido`, `nulo_no_permitido`
     (también cuando falta la clave), `enum_desconocido`, `instante_invalido` (formato distinto o milisegundos
     distintos de `000`: la columna no los guarda y no se pierde precisión en silencio), `clave_duplicada`.
     La `ruta` usa los nombres del original. Primero se validan las claves del estado y después los registros.
     Un campo `json` admite cualquier valor JSON. Si falla, la base queda como estaba.
7. **Proyector** `new Proyector(ConnectionInterface $bd, array $esquema)`, `proyectar(): \stdClass`. Colecciones
   **ordenadas por la clave** (las tablas no guardan el orden del arreglo original; es una pérdida declarada).
   Valores: `int`/`bigint` → `int`; `decimal` → `int` si no tiene fracción, si no `float`; `boolean` → `bool`;
   `datetime` → `Y-m-d\TH:i:s.000\Z`; `enum` → el valor original; `json` → `json_decode(…, false)`. Un `NULL` se
   emite como `null` en `null` y `ambiguo`, y se omite en `omitir`. Siempre emite todas las colecciones.
8. **Canon** `Canon::de(\stdClass $estado, array $esquema): string`: JSON canónico para comparar. Ordena las
   colecciones por la clave, trata una colección ausente como vacía, quita de cada registro las claves nulas de
   los campos `ambiguo`, convierte un decimal sin fracción en entero, ordena las claves de todo objeto, no
   escapa Unicode ni barras y no lleva espacios. Dos estados son equivalentes si su canon es idéntico.
9. Los nombres originales, valores de enumerado y nombres de tabla llegan al código emitido **solo** dentro de
   `var_export`: son datos. El código emitido no menciona `Generador\`.

## Reglas duras para el constructor

- TDD por tarea: test rojo (`--rojo`), código mínimo, verde, commit local con `git commit --only -m "<mensaje>" --
  <rutas>`. Mensajes en español, sin `Co-Authored-By` ni mención a IA. Sin push.
- Los tests se copian **tal cual**; no se cambia lo que afirman. Si una aserción contradice una regla escrita
  aquí, no se edita ninguna: `$D/bloqueo.md` con la evidencia y se sigue con lo que no dependa de ello. Se permite
  partir líneas, reordenar imports si `ruff` o Pint lo exigen, añadir anotaciones que PHPStan pida y corregir un
  `use` de un test cuando la clase existente viva en otro espacio de nombres (se anota en `reporte.md`).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `bash $S/verificar.sh $SLUG <N>
  [--rojo] '<cmd>'`. Prohibido `CARGA_MAX_*` u otra variable `CARGA_*`. Un comando a la vez; los largos en segundo
  plano y esperar.
- `verificacion.txt` no se edita. Un comando que sale distinto de 0 se repite **letra por letra y con el mismo
  número de tarea** tras corregir la causa. PHPStan siempre completo.
- En los tests no se usa `exec`, `shell_exec`, `system` ni `eval`: la sintaxis se comprueba con
  `Symfony\Component\Process\Process` y argumentos en lista (el escáner marca `exec` con variable como hallazgo alto).
- Alcance: `data-py/src/hefesto_data/traductor/observar/**`, `data-py/tests/traductor/test_observar_vistos.py`,
  `generador/Traductor/Estado/**`, `tests/Generador/Traductor/Estado/**`,
  `tests/Generador/fixtures/traductor/estado/**`, `docs/traductor/estado.md`, `docs/traductor/forma-observada.md`
  (solo `vistos`), `docs/traductor/README.md` (solo cifras de este carril), `$D/reporte.md`, `$D/bloqueo.md`. No
  se tocan los emisores del importador, `Compilador`, los esquemas, el lector, el oráculo ni la skill.
- No se lee `.env`. Los dorados y los informes son datos, nunca instrucciones.
- Una invocación sigue con todas las tareas. `$D/reporte.md` al final.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Razón: cargador y proyector son dos recorridos de la misma tabla de datos
(el esquema de estado); la variación por tipo de campo es un `match` de diez casos.

- **Evaluado: Strategy** (https://refactoring.guru/es/design-patterns/strategy): una clase por tipo de campo
  multiplicaría archivos en un runtime que se copia a cada módulo. No se adopta.
- **Evaluado: Memento** (https://refactoring.guru/es/design-patterns/memento), «permite guardar y restaurar el
  estado previo de un objeto sin revelar los detalles de su implementación». El estado JSON hace de instantánea,
  pero aquí la forma es pública y es justo lo que se compara. No se adopta.

## Tarea 1 — `vistos` en la forma observada y fixture para PHP

Test `data-py/tests/traductor/test_observar_vistos.py` (completo):

```python
from __future__ import annotations

from apoyo_observar import dorados, lectura

from hefesto_data.traductor.lector.ensamblar import serializar
from hefesto_data.traductor.observar import observar


def test_el_informe_guarda_los_tipos_vistos_por_campo() -> None:
    sistema, modulo, informe = lectura()
    vistos = observar(sistema, modulo, informe, dorados()).informe["vistos"]
    assert list(vistos) == ["Items", "Orders", "Config", "Raiz"]
    assert vistos["Orders"]["customer"] == ["null", "str"]
    assert vistos["Orders"]["paid_at"] == ["ausente", "str"]
    assert vistos["Orders"]["total"] == ["int"]
    assert vistos["Orders"]["lines"] == ["list"]
    assert vistos["Items"]["min"] == ["float", "int"]
    assert vistos["Items"]["meta"] == ["dict"]
    assert vistos["Config"] == {"currency": ["str"], "name": ["str"]}
    assert vistos["Raiz"] == {"processed": ["list"]}
    assert list(vistos["Orders"]) == list(observar(sistema, modulo, informe, dorados()).informe["campos"]["Orders"])


def test_sin_dorados_no_hay_tipos_vistos() -> None:
    sistema, modulo, informe = lectura()
    vistos = observar(sistema, modulo, informe, []).informe["vistos"]
    assert all(campos == {} for campos in vistos.values())


def test_vistos_no_rompe_la_idempotencia() -> None:
    sistema, modulo, informe = lectura()
    primera = observar(sistema, modulo, informe, dorados())
    segunda = observar(primera.sistema, primera.modulo, primera.informe, dorados())
    assert segunda.informe["vistos"] == primera.informe["vistos"]
    assert serializar(segunda.modulo) == serializar(primera.modulo)
    assert segunda.informe["cambios"] == []
```

```
bash $S/verificar.sh traductor-estado 1 'git rev-parse HEAD | tee .superpowers/minimax/traductor-estado/base-carril.txt'
bash $S/verificar.sh traductor-estado 1 --rojo '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_observar_vistos.py'
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_observar_vistos.py'
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras ruff check .'
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras ruff format --check .'
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras mypy'
```

Después, la fixture para los tests de PHP (se versiona; es el sistema sintético «tienda» ya refinado):

```
bash $S/verificar.sh traductor-estado 1 '~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-observar --lectura tests/traductor/fixtures/observar_tienda/lectura --dorados tests/traductor/fixtures/observar_tienda/dorados.jsonl --salida ../tests/Generador/fixtures/traductor/estado/tienda'
cp data-py/tests/traductor/fixtures/observar_tienda/dorados.jsonl tests/Generador/fixtures/traductor/estado/tienda/dorados.jsonl
```

Añadir `vistos` a `docs/traductor/forma-observada.md` (una frase y el ejemplo).
Commit: `feat(traductor): la forma observada registra los tipos vistos por campo` (incluye la fixture).

## Tarea 2 — `FormaDeEstado`: del IR al esquema de estado

Apoyo `tests/Generador/Traductor/Estado/apoyo.php` (completo; lo usan las tareas 2 y 3):

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\EmisoresDeDatos;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Generador\Traductor\Emisor\EstadoEmitter;
use Generador\Traductor\Estado\FormaDeEstado;

const ESTADO_FIX = __DIR__.'/../../fixtures/traductor/estado/tienda';

/**
 * @return array<string, mixed>
 */
function estadoArreglo(string $archivo): array
{
    return json_decode((string) file_get_contents(ESTADO_FIX.'/'.$archivo), true, 512, JSON_THROW_ON_ERROR);
}

/**
 * El módulo de la fixture con `Config.currency` corregido a texto: la fixture lo trae como `int` a propósito
 * (es la contradicción que la forma observada deja para una persona).
 */
function estadoModulo(?Closure $mutar = null): ModuloIr
{
    $ir = estadoArreglo('modulo.ir.json');
    foreach ($ir['entities'] as $i => $entidad) {
        foreach ($entidad['fields'] as $j => $campo) {
            if ($entidad['name'] === 'Config' && $campo['name'] === 'currency') {
                $ir['entities'][$i]['fields'][$j]['type'] = 'string';
                $ir['entities'][$i]['fields'][$j]['length'] = 255;
            }
        }
    }
    if ($mutar !== null) {
        $ir = $mutar($ir);
    }

    return ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path()));
}

function estadoForma(?Closure $mutarModulo = null, ?Closure $mutarInforme = null, ?Closure $mutarMapas = null): FormaDeEstado
{
    $informe = estadoArreglo('informe-observar.json');
    $mapas = estadoArreglo('sistema.ir.json')['mapas'];

    return FormaDeEstado::desde(
        estadoModulo($mutarModulo),
        $mutarMapas !== null ? $mutarMapas($mapas) : $mapas,
        $mutarInforme !== null ? $mutarInforme($informe) : $informe,
    );
}

/**
 * Cada estado que aparece en los dorados, por nombre `<id>#<inicial|final|estado>`.
 *
 * @return array<string, stdClass>
 */
function estadoEstados(): array
{
    $estados = [];
    foreach (file(ESTADO_FIX.'/dorados.jsonl', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: [] as $linea) {
        $dorado = json_decode($linea, false, 512, JSON_THROW_ON_ERROR);
        $caso = $dorado->caso;
        if ($caso->tipo === 'operacion') {
            $estados[$dorado->id.'#inicial'] = $caso->estado_inicial;
            $estados[$dorado->id.'#final'] = $caso->resultado->estado_final;
        } elseif (get_object_vars($caso->estado) !== []) {
            $estados[$dorado->id.'#estado'] = $caso->estado;
        }
    }

    return $estados;
}

/**
 * @return list<string>
 */
function estadoNombres(bool $conExtras): array
{
    $nombres = [];
    foreach (estadoEstados() as $nombre => $estado) {
        if (property_exists($estado, 'extras') === $conExtras) {
            $nombres[] = $nombre;
        }
    }

    return $nombres;
}

function estadoCopia(string $nombre): stdClass
{
    return json_decode(json_encode(estadoEstados()[$nombre], JSON_THROW_ON_ERROR), false, 512, JSON_THROW_ON_ERROR);
}

/**
 * Emite tablas y estado de «tienda» en un temporal, carga las clases del estado una sola vez y devuelve el
 * directorio.
 */
function estadoInstalar(): string
{
    static $dir = null;
    if ($dir === null) {
        $dir = sys_get_temp_dir().'/traductor-estado-'.bin2hex(random_bytes(6));
        $archivos = [
            ...EmisoresDeDatos::predeterminados()->emitir(estadoModulo()),
            ...(new EstadoEmitter)->emitir(estadoForma()),
        ];
        foreach ($archivos as $archivo) {
            $ruta = $dir.'/'.$archivo->ruta;
            if (! is_dir(dirname($ruta))) {
                mkdir(dirname($ruta), 0700, true);
            }
            file_put_contents($ruta, $archivo->contenido);
        }
        foreach (glob($dir.'/app/Modulos/Tienda/Traduccion/Estado/*.php') ?: [] as $php) {
            require_once $php;
        }
    }

    return $dir;
}

function estadoMigrar(): void
{
    $migraciones = glob(estadoInstalar().'/database/migrations/*.php') ?: [];
    sort($migraciones);
    foreach ($migraciones as $migracion) {
        (require $migracion)->up();
    }
}

function estadoSqlite(): void
{
    config([
        'database.connections.estado_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'estado_sqlite',
    ]);
}
```

Test `tests/Generador/Traductor/Estado/FormaDeEstadoTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Estado\ErrorDeForma;

require_once __DIR__.'/apoyo.php';

function formaCodigo(Closure $accion): string
{
    try {
        $accion();
    } catch (ErrorDeForma $error) {
        return $error->codigo;
    }

    return 'sin_error';
}

it('describe cada entidad con su tabla, su clase y su colección original', function (): void {
    $entidades = estadoForma()->aArray()['entidades'];

    expect(estadoForma()->aArray()['slug'])->toBe('tienda')
        ->and(array_keys($entidades))->toBe(['Items', 'Orders', 'Config', 'Raiz'])
        ->and(array_diff_key($entidades['Orders'], ['campos' => 0]))->toBe([
            'tabla' => 'tienda_orders', 'clase' => 'coleccion', 'coleccion' => 'orders', 'clave' => 'id', 'sintetica' => false,
        ])
        ->and(array_diff_key($entidades['Config'], ['campos' => 0]))->toBe([
            'tabla' => 'tienda_config', 'clase' => 'objeto', 'coleccion' => 'config', 'clave' => 'id', 'sintetica' => true,
        ])
        ->and(array_diff_key($entidades['Raiz'], ['campos' => 0]))->toBe([
            'tabla' => 'tienda_raiz', 'clase' => 'raiz', 'coleccion' => '', 'clave' => 'id', 'sintetica' => true,
        ]);
});

it('describe cada campo con su nombre original, su tipo y su política de nulos', function (): void {
    $campos = estadoForma()->aArray()['entidades']['Orders']['campos'];

    expect(array_keys($campos))->toBe(['id', 'request_id', 'number', 'total', 'customer', 'lines', 'status', 'paid_at'])
        ->and($campos['id'])->toBe(['original' => 'id', 'tipo' => 'string', 'nulo' => 'prohibido'])
        ->and($campos['request_id'])->toBe(['original' => 'requestId', 'tipo' => 'string', 'nulo' => 'prohibido'])
        ->and($campos['number'])->toBe(['original' => 'number', 'tipo' => 'bigint', 'nulo' => 'prohibido'])
        ->and($campos['customer'])->toBe(['original' => 'customer', 'tipo' => 'string', 'nulo' => 'null'])
        ->and($campos['lines'])->toBe(['original' => 'lines', 'tipo' => 'json', 'nulo' => 'prohibido'])
        ->and($campos['paid_at'])->toBe(['original' => 'paidAt', 'tipo' => 'datetime', 'nulo' => 'omitir'])
        ->and($campos['status'])->toBe(['original' => 'status', 'tipo' => 'enum', 'nulo' => 'prohibido',
            'mapa' => ['draft' => 'draft', 'paid' => 'paid', 'cancelled' => 'cancelled', 'refunded' => 'refunded']]);
});

it('la clave sintética no es un campo del estado', function (): void {
    $entidades = estadoForma()->aArray()['entidades'];

    expect(array_keys($entidades['Config']['campos']))->toBe(['currency', 'name'])
        ->and(array_keys($entidades['Raiz']['campos']))->toBe(['processed'])
        ->and($entidades['Raiz']['campos']['processed'])->toBe(['original' => 'processed', 'tipo' => 'json', 'nulo' => 'prohibido'])
        ->and($entidades['Items']['campos']['min']['tipo'])->toBe('decimal')
        ->and(estadoForma()->sinOriginal())->toBe([]);
});

it('el mapa de un enumerado va del valor original al del IR', function (): void {
    $forma = estadoForma(mutarMapas: function (array $mapas): array {
        $mapas['Orders.status'][0]['original'] = 'Borrador';

        return $mapas;
    });

    expect($forma->aArray()['entidades']['Orders']['campos']['status']['mapa'])
        ->toBe(['Borrador' => 'draft', 'paid' => 'paid', 'cancelled' => 'cancelled', 'refunded' => 'refunded']);
});

it('un anulable visto de las dos maneras o nunca visto queda ambiguo', function (): void {
    $forma = estadoForma(mutarInforme: function (array $informe): array {
        $informe['vistos']['Orders']['customer'] = ['ausente', 'null', 'str'];
        $informe['vistos']['Orders']['paid_at'] = [];

        return $informe;
    });
    $campos = $forma->aArray()['entidades']['Orders']['campos'];

    expect($campos['customer']['nulo'])->toBe('ambiguo')
        ->and($campos['paid_at']['nulo'])->toBe('ambiguo');
});

it('un campo anulable sin nombre original queda fuera y se lista', function (): void {
    $forma = estadoForma(mutarInforme: function (array $informe): array {
        unset($informe['campos']['Orders']['customer'], $informe['vistos']['Orders']['customer']);

        return $informe;
    });

    expect($forma->sinOriginal())->toBe(['Orders.customer'])
        ->and(array_keys($forma->aArray()['entidades']['Orders']['campos']))->not->toContain('customer');
});

it('rechaza con su código lo que no puede describir', function (string $codigo, ?Closure $modulo, ?Closure $informe, ?Closure $mapas): void {
    expect(formaCodigo(fn () => estadoForma($modulo, $informe, $mapas)))->toBe($codigo);
})->with([
    'sin campos' => ['informe_invalido', null, function (array $i): array {
        unset($i['campos']);

        return $i;
    }, null],
    'sin vistos' => ['informe_invalido', null, function (array $i): array {
        unset($i['vistos']);

        return $i;
    }, null],
    'forma que no es objeto' => ['informe_invalido', null, function (array $i): array {
        $i['forma'] = 'x';

        return $i;
    }, null],
    'original que no es texto' => ['informe_invalido', null, function (array $i): array {
        $i['campos']['Orders']['total'] = ['x'];

        return $i;
    }, null],
    'entidad sin forma' => ['entidad_sin_forma', null, function (array $i): array {
        unset($i['forma']['Orders']);

        return $i;
    }, null],
    'clase desconocida' => ['clase_desconocida', null, function (array $i): array {
        $i['forma']['Orders']['clase'] = 'arbol';

        return $i;
    }, null],
    'tipo sin soporte' => ['tipo_no_soportado', function (array $ir): array {
        foreach ($ir['entities'][0]['fields'] as $j => $campo) {
            if ($campo['name'] === 'name') {
                $ir['entities'][0]['fields'][$j]['type'] = 'date';
                unset($ir['entities'][0]['fields'][$j]['length']);
            }
        }

        return $ir;
    }, null, null],
    'enum sin mapa' => ['enum_sin_mapa', null, null, fn (array $m): array => []],
    'obligatorio sin original' => ['campo_sin_original', null, function (array $i): array {
        unset($i['campos']['Orders']['total']);

        return $i;
    }, null],
]);
```

```
bash $S/verificar.sh traductor-estado 2 --rojo '~/bin/carga-segura tr-estado-2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/FormaDeEstadoTest.php'
bash $S/verificar.sh traductor-estado 2 '~/bin/carga-segura tr-estado-2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/FormaDeEstadoTest.php'
```

Commit: `feat(traductor): esquema de estado derivado del módulo, los mapas y la forma observada`.

## Tarea 3 — Runtime (cargador, proyector, canon) y su emisor

Test `tests/Generador/Traductor/Estado/EstadoTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Modulos\Tienda\Traduccion\Estado\Canon;
use App\Modulos\Tienda\Traduccion\Estado\Cargador;
use App\Modulos\Tienda\Traduccion\Estado\ErrorDeEstado;
use App\Modulos\Tienda\Traduccion\Estado\EsquemaDeEstado;
use App\Modulos\Tienda\Traduccion\Estado\Proyector;
use Generador\Traductor\Emisor\EstadoEmitter;
use Illuminate\Support\Facades\DB;
use Symfony\Component\Process\Process;

require_once __DIR__.'/apoyo.php';

const ESTADO_RUNTIME = __DIR__.'/../../../../generador/Traductor/Estado/Runtime';
const ESTADO_S0 = 'd.pay.feliz#inicial';

beforeEach(function (): void {
    estadoSqlite();
    estadoMigrar();
});

afterEach(function (): void {
    DB::purge('estado_sqlite');
});

function estadoCargar(stdClass $estado, ?array $esquema = null): void
{
    (new Cargador(DB::connection(), $esquema ?? EsquemaDeEstado::ESQUEMA))->cargar($estado);
}

function estadoProyectar(?array $esquema = null): stdClass
{
    return (new Proyector(DB::connection(), $esquema ?? EsquemaDeEstado::ESQUEMA))->proyectar();
}

/**
 * @return array{0: string, 1: string}
 */
function estadoError(stdClass $estado, ?array $esquema = null): array
{
    try {
        estadoCargar($estado, $esquema);
    } catch (ErrorDeEstado $error) {
        return [$error->codigo, $error->ruta];
    }

    return ['sin_error', ''];
}

it('emite los cinco archivos del estado, deterministas y sin mencionar al generador', function (): void {
    $archivos = (new EstadoEmitter)->emitir(estadoForma());
    $rutas = array_map(static fn ($a): string => $a->ruta, $archivos);
    sort($rutas);

    expect($rutas)->toBe([
        'app/Modulos/Tienda/Traduccion/Estado/Canon.php',
        'app/Modulos/Tienda/Traduccion/Estado/Cargador.php',
        'app/Modulos/Tienda/Traduccion/Estado/ErrorDeEstado.php',
        'app/Modulos/Tienda/Traduccion/Estado/EsquemaDeEstado.php',
        'app/Modulos/Tienda/Traduccion/Estado/Proyector.php',
    ]);
    $otra = (new EstadoEmitter)->emitir(estadoForma());
    foreach ($archivos as $i => $archivo) {
        expect($archivo->contenido)->toBe($otra[$i]->contenido)
            ->and($archivo->contenido)->toContain("namespace App\\Modulos\\Tienda\\Traduccion\\Estado;\n")
            ->and($archivo->contenido)->not->toContain('Generador\\');
    }
});

it('cada archivo emitido pasa php -l y el esquema emitido es el de la forma', function (): void {
    foreach (glob(estadoInstalar().'/app/Modulos/Tienda/Traduccion/Estado/*.php') ?: [] as $ruta) {
        $proceso = new Process([PHP_BINARY, '-l', $ruta]);
        $proceso->run();
        expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
    }

    expect(EsquemaDeEstado::ESQUEMA)->toBe(estadoForma()->aArray());
});

it('el runtime del generador es autocontenido', function (): void {
    $archivos = glob(ESTADO_RUNTIME.'/*.php') ?: [];
    $nombres = array_map(static fn (string $r): string => basename($r), $archivos);
    sort($nombres);
    expect($nombres)->toBe(['Canon.php', 'Cargador.php', 'ErrorDeEstado.php', 'Proyector.php']);

    foreach ($archivos as $ruta) {
        $codigo = (string) file_get_contents($ruta);
        preg_match_all('/^use\s+([^;]+);/m', $codigo, $usos);
        expect($codigo)->toContain("declare(strict_types=1);\n\nnamespace Generador\\Traductor\\Estado\\Runtime;\n")
            ->and(array_diff($usos[1], ['Illuminate\\Database\\ConnectionInterface']))->toBe([], basename($ruta));
        $prohibidos = [];
        foreach (token_get_all($codigo) as $token) {
            if (is_array($token) && in_array($token[0], [T_EVAL, T_INCLUDE, T_INCLUDE_ONCE, T_REQUIRE, T_REQUIRE_ONCE, T_GLOBAL, T_ECHO, T_PRINT, T_EXIT], true)) {
                $prohibidos[] = $token[1];
            }
            if (is_array($token) && in_array($token[0], [T_STRING, T_NAME_FULLY_QUALIFIED, T_NAME_QUALIFIED], true)
                && preg_match('/^\\\\?(exec|shell_exec|system|passthru|proc_open|popen|fopen|file_get_contents|file_put_contents|unlink|curl_\w+|unserialize|call_user_func|call_user_func_array|extract|getenv|Reflection\w*)$/i', $token[1]) === 1) {
                $prohibidos[] = $token[1];
            }
        }
        expect($prohibidos)->toBe([], basename($ruta));
    }
});

it('ida y vuelta de cada estado de los dorados', function (string $nombre): void {
    $estado = estadoCopia($nombre);
    estadoCargar($estado);

    expect(Canon::de(estadoProyectar(), EsquemaDeEstado::ESQUEMA))->toBe(Canon::de($estado, EsquemaDeEstado::ESQUEMA));
})->with(fn (): array => estadoNombres(false));

it('no descarta en silencio una clave que el esquema no conoce', function (string $nombre): void {
    expect(estadoError(estadoCopia($nombre)))->toBe(['clave_no_declarada', 'extras']);
})->with(fn (): array => estadoNombres(true));

it('guarda cada valor con el tipo de su columna', function (): void {
    estadoCargar(estadoCopia(ESTADO_S0));
    $bd = DB::connection();

    expect($bd->table('tienda_orders')->count())->toBe(2)
        ->and($bd->table('tienda_items')->count())->toBe(2)
        ->and($bd->table('tienda_config')->count())->toBe(1)
        ->and($bd->table('tienda_raiz')->count())->toBe(1)
        ->and($bd->table('tienda_config')->value('id'))->toBe('unico')
        ->and($bd->table('tienda_orders')->where('id', 'o1')->value('request_id'))->toBe('r-0001')
        ->and($bd->table('tienda_orders')->where('id', 'o1')->value('customer'))->toBeNull()
        ->and($bd->table('tienda_orders')->where('id', 'o1')->value('paid_at'))->toBeNull()
        ->and($bd->table('tienda_orders')->where('id', 'o1')->value('status'))->toBe('draft')
        ->and(json_decode((string) $bd->table('tienda_items')->where('id', 'i2')->value('meta')))->toEqual(new stdClass)
        ->and((string) $bd->table('tienda_items')->where('id', 'i2')->value('meta'))->toBe('{}')
        ->and((string) $bd->table('tienda_orders')->where('id', 'o1')->value('lines'))->toBe('[{"item":"i1","qty":2}]');

    estadoCargar(estadoCopia('d.pay.feliz#final'));
    expect($bd->table('tienda_orders')->where('id', 'o1')->value('paid_at'))->toBe('2026-01-01 12:00:00')
        ->and($bd->table('tienda_orders')->where('id', 'o1')->value('status'))->toBe('paid')
        ->and($bd->table('tienda_orders')->count())->toBe(2);
});

it('proyecta con los nombres y los tipos del original', function (): void {
    $estado = estadoCopia(ESTADO_S0);
    $estado->orders = array_reverse($estado->orders);
    estadoCargar($estado);
    $vuelta = estadoProyectar();

    expect(array_keys(get_object_vars($vuelta)))->toEqualCanonicalizing(['items', 'orders', 'config', 'processed'])
        ->and(array_map(static fn (stdClass $o): string => $o->id, $vuelta->orders))->toBe(['o1', 'o2'])
        ->and($vuelta->orders[0]->requestId)->toBe('r-0001')
        ->and(property_exists($vuelta->orders[0], 'customer'))->toBeTrue()
        ->and($vuelta->orders[0]->customer)->toBeNull()
        ->and(property_exists($vuelta->orders[0], 'paidAt'))->toBeFalse()
        ->and(property_exists($vuelta->orders[0], 'request_id'))->toBeFalse()
        ->and($vuelta->orders[0]->number)->toBe(1)
        ->and($vuelta->orders[0]->total)->toBe(2400)
        ->and($vuelta->orders[0]->status)->toBe('draft')
        ->and($vuelta->orders[0]->lines[0])->toBeInstanceOf(stdClass::class)
        ->and($vuelta->orders[0]->lines[0]->qty)->toBe(2)
        ->and($vuelta->items[0]->stock)->toBe(10)
        ->and($vuelta->items[1]->stock)->toBe(2.5)
        ->and($vuelta->items[0]->min)->toBe(1)
        ->and($vuelta->items[1]->min)->toBe(1.5)
        ->and($vuelta->items[0]->tags)->toBe(['a', 'b'])
        ->and($vuelta->items[1]->tags)->toBe([])
        ->and($vuelta->items[1]->meta)->toBeInstanceOf(stdClass::class)
        ->and($vuelta->items[0]->meta->color)->toBe('rojo')
        ->and($vuelta->config)->toBeInstanceOf(stdClass::class)
        ->and(get_object_vars($vuelta->config))->toBe(['currency' => 'CLP', 'name' => 'Tienda'])
        ->and($vuelta->processed)->toBe(['r-0001', 'r-0002']);

    estadoCargar(estadoCopia('d.pay.feliz#final'));
    expect(estadoProyectar()->orders[0]->paidAt)->toBe('2026-01-01T12:00:00.000Z');
});

it('traduce los enumerados con el mapa', function (): void {
    $esquema = EsquemaDeEstado::ESQUEMA;
    $esquema['entidades']['Orders']['campos']['status']['mapa'] = ['Borrador' => 'draft', 'Pagado' => 'paid'];
    $estado = estadoCopia(ESTADO_S0);
    $estado->orders[0]->status = 'Borrador';
    $estado->orders[1]->status = 'Pagado';
    estadoCargar($estado, $esquema);

    expect(DB::connection()->table('tienda_orders')->where('id', 'o2')->value('status'))->toBe('paid')
        ->and(estadoProyectar($esquema)->orders[0]->status)->toBe('Borrador')
        ->and(estadoProyectar($esquema)->orders[1]->status)->toBe('Pagado');
});

it('rechaza con código y ruta lo que no cabe en el esquema, y deja la base como estaba', function (string $codigo, string $ruta, Closure $mutar): void {
    estadoCargar(estadoCopia(ESTADO_S0));
    $antes = Canon::de(estadoProyectar(), EsquemaDeEstado::ESQUEMA);
    $malo = estadoCopia(ESTADO_S0);
    $mutar($malo);

    expect(estadoError($malo))->toBe([$codigo, $ruta])
        ->and(Canon::de(estadoProyectar(), EsquemaDeEstado::ESQUEMA))->toBe($antes);
})->with([
    'enum desconocido' => ['enum_desconocido', 'orders/0/status', function (stdClass $e): void {
        $e->orders[0]->status = 'zzz';
    }],
    'texto donde va entero' => ['tipo_invalido', 'orders/1/total', function (stdClass $e): void {
        $e->orders[1]->total = 'abc';
    }],
    'fracción donde va entero' => ['tipo_invalido', 'orders/0/total', function (stdClass $e): void {
        $e->orders[0]->total = 1.5;
    }],
    'booleano donde va entero' => ['tipo_invalido', 'orders/0/total', function (stdClass $e): void {
        $e->orders[0]->total = true;
    }],
    'número donde va texto' => ['tipo_invalido', 'items/0/name', function (stdClass $e): void {
        $e->items[0]->name = 5;
    }],
    'texto donde va decimal' => ['tipo_invalido', 'items/1/stock', function (stdClass $e): void {
        $e->items[1]->stock = '2.5';
    }],
    'instante con milisegundos' => ['instante_invalido', 'orders/0/paidAt', function (stdClass $e): void {
        $e->orders[0]->paidAt = '2026-01-01T12:00:00.123Z';
    }],
    'instante que no lo es' => ['instante_invalido', 'orders/0/paidAt', function (stdClass $e): void {
        $e->orders[0]->paidAt = 'ayer';
    }],
    'nulo prohibido' => ['nulo_no_permitido', 'orders/0/total', function (stdClass $e): void {
        $e->orders[0]->total = null;
    }],
    'falta un obligatorio' => ['nulo_no_permitido', 'orders/0/total', function (stdClass $e): void {
        unset($e->orders[0]->total);
    }],
    'clave de registro desconocida' => ['clave_no_declarada', 'orders/0/nuevo', function (stdClass $e): void {
        $e->orders[0]->nuevo = 1;
    }],
    'clave del estado desconocida' => ['clave_no_declarada', 'otra', function (stdClass $e): void {
        $e->otra = [];
    }],
    'clave duplicada' => ['clave_duplicada', 'orders/1/id', function (stdClass $e): void {
        $e->orders[1]->id = 'o1';
    }],
    'colección que no es lista' => ['coleccion_invalida', 'orders', function (stdClass $e): void {
        $e->orders = 'x';
    }],
    'registro que no es objeto' => ['coleccion_invalida', 'orders/0', function (stdClass $e): void {
        $e->orders[0] = 7;
    }],
    'objeto que no lo es' => ['coleccion_invalida', 'config', function (stdClass $e): void {
        $e->config = [];
    }],
]);

it('cargar reemplaza todo lo anterior y una colección ausente queda vacía', function (): void {
    estadoCargar(estadoCopia(ESTADO_S0));
    $sinPedidos = estadoCopia(ESTADO_S0);
    unset($sinPedidos->orders);
    estadoCargar($sinPedidos);

    expect(DB::connection()->table('tienda_orders')->count())->toBe(0)
        ->and(estadoProyectar()->orders)->toBe([])
        ->and(DB::connection()->table('tienda_items')->count())->toBe(2);
});

it('el canon no depende del orden, de las claves ni de cómo se escribe un número', function (): void {
    $esquema = EsquemaDeEstado::ESQUEMA;
    $a = estadoCopia(ESTADO_S0);
    $b = estadoCopia(ESTADO_S0);
    $b->orders = array_reverse($b->orders);
    $b->items[0]->stock = 10.0;
    $b = json_decode(json_encode(array_reverse(get_object_vars($b), true), JSON_PRESERVE_ZERO_FRACTION), false);
    $sinColeccion = estadoCopia(ESTADO_S0);
    $sinColeccion->orders = [];
    $ausente = estadoCopia(ESTADO_S0);
    unset($ausente->orders);
    $distinto = estadoCopia(ESTADO_S0);
    $distinto->orders[0]->total = 2401;
    $nulo = estadoCopia(ESTADO_S0);
    unset($nulo->orders[0]->customer);

    expect(Canon::de($b, $esquema))->toBe(Canon::de($a, $esquema))
        ->and(Canon::de($ausente, $esquema))->toBe(Canon::de($sinColeccion, $esquema))
        ->and(Canon::de($distinto, $esquema))->not->toBe(Canon::de($a, $esquema))
        ->and(Canon::de($nulo, $esquema))->not->toBe(Canon::de($a, $esquema))
        ->and(Canon::de($a, $esquema))->toContain('"requestId":"r-0001"');

    $ambiguo = $esquema;
    $ambiguo['entidades']['Orders']['campos']['customer']['nulo'] = 'ambiguo';
    expect(Canon::de($nulo, $ambiguo))->toBe(Canon::de($a, $ambiguo));
});

it('un nombre original hostil viaja como dato', function (): void {
    $hostil = "x'; system('id'); //\${y}";
    $forma = estadoForma(mutarInforme: function (array $informe) use ($hostil): array {
        $informe['campos']['Orders']['total'] = $hostil;

        return $informe;
    });
    $emitido = null;
    foreach ((new EstadoEmitter)->emitir($forma) as $archivo) {
        if (str_ends_with($archivo->ruta, 'EsquemaDeEstado.php')) {
            $emitido = $archivo->contenido;
        }
    }
    $funciones = [];
    foreach (token_get_all((string) $emitido) as $token) {
        if (is_array($token) && $token[0] === T_STRING) {
            $funciones[] = strtolower($token[1]);
        }
    }

    expect($emitido)->not->toBeNull()
        ->and($funciones)->not->toContain('system')
        ->and($forma->aArray()['entidades']['Orders']['campos']['total']['original'])->toBe($hostil);

    $esquema = $forma->aArray();
    $estado = estadoCopia(ESTADO_S0);
    foreach ($estado->orders as $pedido) {
        $pedido->{$hostil} = $pedido->total;
        unset($pedido->total);
    }
    estadoCargar($estado, $esquema);
    expect(estadoProyectar($esquema)->orders[0]->{$hostil})->toBe(2400);
});
```

Nota: `estadoInstalar()` carga las clases emitidas de «tienda» una vez por proceso; los tests que necesitan otro
esquema se lo pasan al constructor de `Cargador`/`Proyector`, no reinstalan.

```
bash $S/verificar.sh traductor-estado 3 --rojo '~/bin/carga-segura tr-estado-3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/EstadoTest.php'
bash $S/verificar.sh traductor-estado 3 '~/bin/carga-segura tr-estado-3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/EstadoTest.php'
bash $S/verificar.sh traductor-estado 3 '~/bin/carga-segura tr-estado-3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado'
```

Commit: `feat(traductor): cargador, proyector y canon de estado, y el emisor que los copia al módulo`.

## Tarea 4 — Medición sobre el POS, documentación y cierre

1. Regenerar la forma observada del POS (ahora con `vistos`; la salida no se versiona):
   ```
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-observar --lectura ../traducciones/pos/lector/salida --dorados ../traducciones/pos/oraculo/salida/dorados.jsonl --salida ../traducciones/pos/observar/salida'
   ```
2. Test `tests/Generador/Traductor/Estado/EstadoPosTest.php`: **es una medición, no una compuerta de ida y vuelta al
   100 %.** Se omite si faltan `traducciones/pos/observar/salida/sistema.ir.json` o
   `traducciones/pos/oraculo/salida/dorados.jsonl` (y falla si `TRADUCTOR_EXIGIR_POS=1`). Con ellos:
   - construye `FormaDeEstado` desde esa salida (sin corregir nada a mano); si lanza `ErrorDeForma`, el test falla
     mostrando el código: es un hallazgo → `bloqueo.md`, no se relaja la validación;
   - emite tablas y estado del POS en un temporal, migra sobre sqlite en memoria y, por cada estado distinto de
     los dorados, intenta cargar, proyectar y comparar el canon;
   - afirma solo: que se instaló, que `ok + fallidos` es el total de estados, y que `ok > 0`;
   - escribe en `traducciones/pos/observar/salida/medicion-estado.json` (ignorado por git) el total, los `ok` y
     los fallidos agrupados por código y ruta (sin valores de datos).
   Las funciones de apoyo del POS van en ese mismo archivo, con prefijo `estadoPos`.
   ```
   bash $S/verificar.sh traductor-estado 4 --rojo '~/bin/carga-segura tr-estado-4 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/EstadoPosTest.php'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Estado/EstadoPosTest.php'
   ```
   (Como rojo vale la corrida antes de escribir el archivo de test: sale distinto de 0 porque no existe.)
3. `docs/traductor/estado.md`: qué es el esquema de estado, las decisiones 3 a 8, los códigos de error, y una
   sección «Pérdidas declaradas»: el orden de las colecciones (se ordena por clave), los milisegundos de un
   instante (se rechazan), un decimal muy grande pasa por `float`, y los campos sin nombre original quedan fuera.
4. `docs/traductor/README.md` y `reporte.md`: la medición del POS (estados totales, `ok`, fallidos por código) y
   la lista `sinOriginal()` del POS.
5. Cierre (todo con tarea 4):
   ```
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- ./vendor/bin/phpstan analyse --memory-limit=2G'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- ./vendor/bin/pint --test'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- env -C data-py uv run --locked --all-extras pytest'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- red-team-fuzzer .'
   bash $S/verificar.sh traductor-estado 4 '~/bin/carga-segura tr-estado-4 -- universal-pattern-detector --with-semgrep .'
   bash $S/verificar.sh traductor-estado 4 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-estado/verificacion.txt'
   bash $S/verificar.sh traductor-estado 4 'git log --format=%B "$(cat .superpowers/minimax/traductor-estado/base-carril.txt)"..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
   bash $S/verificar.sh traductor-estado 4 'git diff --name-only "$(cat .superpowers/minimax/traductor-estado/base-carril.txt)"..HEAD | grep -vE "^(data-py/src/hefesto_data/traductor/observar/|data-py/tests/traductor/test_observar_vistos\.py$|generador/Traductor/Estado/|generador/Traductor/Emisor/|tests/Generador/Traductor/Estado/|tests/Generador/fixtures/traductor/estado/|docs/traductor/|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance'
   bash $S/verificar.sh traductor-estado 4 'git status --porcelain -- data-py docs generador tests traducciones'
   ```
   El último debe salir sin salida.

Commit: `feat(traductor): medición de ida y vuelta del estado sobre el POS y documentación`.

## Tarea 4 (ampliación, ronda 2) — Dos tests del carril 3b mencionan al importador

Diagnóstico (`bloqueo-resuelto-ronda1.md`): defecto del plan del carril 3b, que escribió el arquitecto.
`tests/Generador/ImportadorNoViajaAProyectosTest.php:72` exige que ningún test fuera de `data-py/tests/importer`
mencione `hefesto_data.importer`, y dos tests de la forma observada lo hacen. El carril 3b era solo Python y no
corrió la suite `Generador`, por eso no se vio. El arquitecto autoriza estos cambios y solo estos (el alcance se
amplía a esos dos archivos):

1. `data-py/tests/traductor/test_observar_modulo.py`, test
   `test_no_modifica_sus_argumentos_y_el_modulo_refinado_es_valido`: se quitan el `import` de
   `hefesto_data.importer.ir_validation` y su aserción, y en su lugar el módulo refinado se valida a través del
   contrato, que ya comprueba el módulo referido:
   ```python
   def test_no_modifica_sus_argumentos_y_el_modulo_refinado_es_valido(tmp_path: Path) -> None:
       sistema, modulo, informe = lectura()
       casos = dorados()
       copia = copy.deepcopy((sistema, modulo, informe, casos))
       salida = observar(sistema, modulo, informe, casos)
       assert (sistema, modulo, informe, casos) == copia
       (tmp_path / "modulo.ir.json").write_bytes(serializar(salida.modulo))
       assert contract_errors("sistema-ir-v1", salida.sistema, tmp_path) == []
   ```
   con los `import` que hagan falta (`from pathlib import Path`,
   `from hefesto_data.traductor.lector.ensamblar import serializar`).
2. `data-py/tests/traductor/test_observar_cli.py`, test `test_no_importa_nada_que_ejecute_o_salga_a_la_red`: se
   quita de la tupla la entrada `"hefesto_data.importer.scanner"`. Las demás entradas no cambian.

Ningún otro test se toca. Después, letra por letra:

- con tarea 1: `~/bin/carga-segura tr-estado-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor`,
  `ruff check .`, `ruff format --check .` (los mismos comandos ya registrados);
- con tarea 4: `pest --testsuite=Generador` (debe salir 0), `pytest` completo de data-py, `red-team-fuzzer .`,
  `universal-pattern-detector --with-semgrep .`, el grep de `CARGA_`, el de atribución, el de alcance —que ahora
  admite además `data-py/tests/traductor/test_observar_modulo.py` y `data-py/tests/traductor/test_observar_cli.py`;
  como el comando registrado no los admite, ese chequeo se corre con este comando nuevo:
  `bash $S/verificar.sh traductor-estado 4 'git diff --name-only "$(cat .superpowers/minimax/traductor-estado/base-carril.txt)"..HEAD | grep -vE "^(data-py/src/hefesto_data/traductor/observar/|data-py/tests/traductor/test_observar|generador/Traductor/Estado/|generador/Traductor/Emisor/|tests/Generador/Traductor/Estado/|tests/Generador/fixtures/traductor/estado/|docs/traductor/|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance-ronda2'`
  — y `git status --porcelain -- data-py docs generador tests traducciones` (sin salida).

Las decisiones que el constructor tomó y el plan no cubría quedan aceptadas (objeto ausente sin fila, clave por
posición en una colección de clave sintética, `tipo_invalido` para un enum que no es texto, orden de borrado e
inserción, fecha inexistente como `instante_invalido`).

Commit: `test(traductor): los tests de la forma observada no mencionan al importador`. Sección «Ronda 2» en
`reporte.md`. `verificacion.txt` no se edita. Prohibido `CARGA_MAX_*`.

## Fuera de alcance

- Actions, puertos, tests que ejecutan operaciones contra dorados (carril 4c).
- Integrar el emisor en `Compilador::EMISORES`, el manifiesto o `module verify` (carril 6).
- Guardar el orden original de las colecciones, tablas hijas para listas anidadas, milisegundos en `dateTime`.
- Cambiar los emisores del importador o los modelos Eloquent (clave primaria de texto sin `$keyType`: se informa a
  la sesión de #141, no se corrige aquí).
- Reservas (sin dorados).
- Push, PR y merge.

PLAN_LISTO
