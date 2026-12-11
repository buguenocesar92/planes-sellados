# Plan pos-reglas-endurecer-r6 (r3, r4 y r5 corregidos): ítems 5 a 9 de la revisión de integración de #196

- **Repo y rama:** `hefesto-scaffold`, `feature/pos-reglas-endurecer` (PR #224, borrador), worktree `~/ai-worktrees/hefesto-pos-endurecer`. Base del slug: HEAD `bc7eabc7`.
- **Origen:** la revisión de integración de Codex sobre #196 (slug `pos-reglas-integ`, `revision-1.md`) pidió CAMBIOS. Un contraste en solo lectura de Codex contra #224 dio los ítems 3 y 4 cubiertos, 6 y 8 parciales, y 5, 7 y 9 sin cubrir. dev-8e (4-dic) ordenó este carril con:
  - ítems 5 a 9;
  - el ítem 7 con hash de cola en el sello de cierre de caja, un test que borre la última fila y otro que borre una del medio, más la documentación exacta;
  - el alcance corregido para que no vuelvan los ítems 1 y 2.
- **Roles:** zona sensible. Construye Codex y revisa Opus. «Copilot 402 cuota mensual + Gemini sin cuota; excepción autorizada por César 4-dic; confirmación pendiente con Gemini al volver».
- **Crítica del plan:** agy sin sesión. Se sella con `ARQ_CRITICA_PLAN=0`, porque la revisión de Codex que origina este carril ya hace de crítica de otra casa.
- **Xeon sin carga (César, 2-dic):** en local solo corren los tests del módulo, `pint` acotado, PHPStan sobre los archivos tocados y los escáneres. PHPStan completo y la suite `Generador` corren en el CI del PR. Prohibido en local: `phpstan` completo, `pest` sin ruta o con `--testsuite`, docker, E2E y builds.

- **Por qué r6:** `pos-reglas-endurecer-r5` terminó las cinco tareas: `e011c3b3`, `20833256`, `303e15ec`, `1ef9647e` y `05ea0fa6`. Paró en la final 3 por un error del plan: `phpstan analyse presets/modulos/pos/src` con ruta reporta como no usado el patrón `ignoreErrors` de `presets/inertia-react/archivos/app/*` de `phpstan.neon`, y eso da exit 1. r6 cambia ese comando por PHPStan sobre los cinco archivos tocados. El arquitecto lo probó: `[OK] No errors`. No cambia nada más.
- **Estado al sellar r6:**
  - El código está completo.
  - Los rojos válidos están en `.superpowers/minimax/pos-reglas-endurecer-r3/verificacion.txt` (Tareas 1 a 3) y en `.superpowers/minimax/pos-reglas-endurecer-r5/verificacion.txt` (Tarea 4). La Tarea 5 es un test de caracterización y no lleva rojo.
- **El constructor de r6 no cambia código ni hace commits.** Con el slug r6, corre en orden:
  - los comandos sin `--rojo` de las Tareas 1 a 5 (verde, lo existente y PHPStan acotado);
  - las cinco verificaciones finales.

  Si alguno falla, escribe `bloqueo.md` y para.
- **Por qué r5:** `pos-reglas-endurecer-r4` hizo la Tarea 3 (`303e15ec`) y paró en la Tarea 4 con `bloqueo.md`, otra vez por un error del plan. El dataset «un sello mal formado» usaba `CadenaDeBitacora::GENESIS`. Pest evalúa los datasets al cargar el archivo, antes del `beforeEach` que registra el autoload del módulo, y sale `DatasetMissing`. r5 cambia ese valor por `str_repeat('0', 64)` y no cambia nada más.
- **Estado al sellar r5:**
  - Tareas 1, 2 y 3 hechas en `e011c3b3`, `20833256` y `303e15ec`.
  - Sus rojos válidos están en `.superpowers/minimax/pos-reglas-endurecer-r3/verificacion.txt`. El rojo de la Tarea 3 en r4 dio exit 0 porque el código ya estaba en el árbol; el rojo que vale es el de r3.
  - La Tarea 4 no tiene commit.
- **El constructor de r5:**
  - no rehace las Tareas 1 a 3. Corre con el slug r5 sus comandos de verde, lo existente y PHPStan (sin rojo);
  - en la Tarea 4, deja el test igual al bloque de este plan, corre su rojo y su verde, y hace el commit;
  - después hace la Tarea 5 y las cinco verificaciones finales.
- **Por qué r4:** `pos-reglas-endurecer-r3` paró en la Tarea 3 con `bloqueo.md`, por un error del plan. El caso «límite de crédito decimal» usaba `50000.0`, que `json_encode` serializa como `50000` (entero), así que no se puede rechazar. r4 lo cambia a `50000.5` y no cambia nada más.
- **Estado al sellar r4:**
  - Tarea 1 hecha en `e011c3b3`.
  - Tarea 2 hecha en `20833256`.
  - Sus rojos están en `.superpowers/minimax/pos-reglas-endurecer-r3/verificacion.txt`.
  - La Tarea 3 quedó sin commit: `CuadraturaDeOrigen.php` modificado y `CuadraturaMontosNoEnterosTest.php` sin seguimiento.
- **El constructor de r4:**
  - **no rehace** las Tareas 1 y 2. Corre con el slug r4 sus comandos de verde, lo existente y PHPStan;
  - en la Tarea 3, deja el test igual al bloque de este plan, corre su rojo y su verde, y hace el commit;
  - después hace las Tareas 4 y 5 y las cinco verificaciones finales.

## Alcance (corrige los ítems 1 y 2 de `pos-reglas-integ`)

- El diff de esta rama contra `develop` incluye lo de #196: `presets/modulos/pos/**`, `tests/Generador/Modulos/Pos/**`, `CHANGELOG.md` (la entrada del carril POS) y `phpstan.neon` (el `scanDirectories` de `packages/hefesto-php/src/Chile` y `Core` que el módulo necesita). Esos dos archivos de raíz son legítimos y **no** son hallazgo.
- Este carril puede tocar solo:
  - `presets/modulos/pos/src/**`;
  - `presets/modulos/pos/README.md`;
  - `tests/Generador/Modulos/Pos/**`;
  - una viñeta nueva en `CHANGELOG.md` bajo la sección POS ya existente.

## Variables de hook y evidencia

- **Prohibido:** `--no-verify`, `-c core.hooksPath=…` y cualquier variable `*_OMITIR`, `SKIP_*`, `STRIX_GUARD_*` o `HUMAN_OVERRIDE`.
- Este worktree tiene `vendor/`, así que el pre-commit corre Pint y PHPStan sobre lo staged. Si PHPStan marca algo, se corrige el código; no se salta el hook.
- La salida completa del constructor queda en `.superpowers/minimax/pos-reglas-endurecer-r6/construccion.log`. La revisión hace grep de ese log: cualquier aparición de esas variables o banderas es CAMBIOS.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- **Ítem 9.** `presets/modulos/pos/src/Reglas/Pagos.php:89-93` y `:112-130` acceden a `$pago['medio']`, `$pago['monto']` y `$pago['referencia']` sin validar forma ni tipo. Con un payload mal formado salen warnings o `TypeError` en vez de `ReglaDePosIncumplida`. Además, el phpdoc `list<array{medio: string, monto: int, referencia?: ?string}>` (`:31`, `:81`, `:103`) le dice a PHPStan que la forma ya es segura, y una validación en tiempo de ejecución quedaría marcada como «siempre verdadera».
- **Ítem 5.** `presets/modulos/pos/src/Importacion/Origen/LectorPosStores.php`:
  - en `:44-47`, `??=` convierte en `[]` una colección opcional presente como `null`;
  - ningún elemento de las colecciones se valida como registro (objeto JSON).

  El MVP (`hefesto-pos/lib/pos.ts`, `seed()`) omite las colecciones opcionales; no las escribe como `null`. El test vigente `OrigenConFormasInvalidasTest.php`, `it('una colección opcional nula sigue contando como vacía')`, fija el comportamiento que se corrige y se reemplaza.
- **Ítem 6.** `presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php`:
  - `:62-67` solo pasa por `monto()` los `tenders` en efectivo;
  - `received`, `change` (venta), `limit` (cliente) y `lines[*].total` de compras y devoluciones no se validan.

  En el MVP esos campos son `number` (`pos.ts:33-34`, `Customer.limit`). Los datos viejos pueden no traer `received`, `change` ni `limit`, así que **ausente se acepta**; presente, debe ser entero.
- **Ítem 7.** `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php`:
  - `:9-12` promete que «alterar, borrar o reordenar una fila rompe la cadena»;
  - `primeraRota()` (`:51-85`) devuelve `null` si se borran las últimas filas, porque nada fija la cola.

  dev-8e decidió fijarla con un hash de cola guardado en el sello de cierre de caja. La persistencia del sello es de POS-1; aquí va la pieza pura.
- **Ítem 8.** `tests/Generador/Modulos/Pos/MaquinasPosTest.php` revisa conteos y propiedades. `MixtoYRolesDeCajaTest.php:25-41` pasa por `TransitionValidator` solo 5 transiciones y solo los roles. Falta la matriz de las 12: estados de origen válidos e inválidos, roles, motivo y cada guard.

## Fuera de alcance

- Persistir el sello de cola (tablas, la acción de cierre de POS-1) y el ancla externa (issue #210).
- Montos negativos del origen: siguen fuera, como se decidió en r2 (POS-7).
- Cambios en `packages/hefesto-php`, `core-rs`, `schemas/`, las máquinas `*.machine.json` y el repo `hefesto-pos`.
- `CHANGELOG.md`, salvo la viñeta nueva, y `phpstan.neon`.
- Push y PR: los hace el arquitecto.

## Patrones de diseño (Refactoring Guru)

**No.** Son validaciones de borde y un valor inmutable (`SelloDeCola`). Ninguna regla de conveniencia de un patrón GoF se cumple: no hay familias de algoritmos ni construcción compleja.

## Tarea 1: pagos mal formados dan un error de regla controlado (ítem 9)

**Test de aceptación:** archivo nuevo `tests/Generador/Modulos/Pos/PagosMalFormadosTest.php`.

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\Pagos;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('un pago mal formado se rechaza con un error de regla y sin warnings', function (string $metodo, array $pagos, string $mensaje) {
    set_error_handler(function (int $nivel, string $texto): never {
        throw new ErrorException($texto, 0, $nivel);
    });

    try {
        expect(fn () => Pagos::validar($metodo, 4000, null, $pagos))
            ->toThrow(ReglaDePosIncumplida::class, $mensaje);
    } finally {
        restore_error_handler();
    }
})->with([
    'tarjeta sin medio' => ['tarjeta_externa', [['monto' => 4000, 'referencia' => 'AB1234']], 'Medio de pago inválido'],
    'tarjeta con medio numérico' => ['tarjeta_externa', [['medio' => 7, 'monto' => 4000, 'referencia' => 'AB1234']], 'Medio de pago inválido'],
    'tarjeta sin monto' => ['tarjeta_externa', [['medio' => 'tarjeta_externa', 'referencia' => 'AB1234']], 'Importe inválido'],
    'tarjeta con monto en texto' => ['tarjeta_externa', [['medio' => 'tarjeta_externa', 'monto' => '4000', 'referencia' => 'AB1234']], 'Importe inválido'],
    'tarjeta con monto decimal' => ['tarjeta_externa', [['medio' => 'tarjeta_externa', 'monto' => 4000.0, 'referencia' => 'AB1234']], 'Importe inválido'],
    'transferencia con referencia numérica' => ['transferencia', [['medio' => 'transferencia', 'monto' => 4000, 'referencia' => 123456]], 'Referencia inválida'],
    'pago que no es arreglo' => ['tarjeta_externa', ['AB1234'], 'Medio de pago inválido'],
    'pagos con claves' => ['tarjeta_externa', ['uno' => ['medio' => 'tarjeta_externa', 'monto' => 4000, 'referencia' => 'AB1234']], 'Medio de pago inválido'],
    'mixto con medio arreglo' => ['mixto', [['medio' => ['efectivo'], 'monto' => 4000]], 'Medio de pago inválido'],
    'mixto con un pago sin monto' => ['mixto', [['medio' => 'efectivo', 'monto' => 2000], ['medio' => 'transferencia', 'referencia' => 'AB1234']], 'Importe inválido'],
    'mixto con referencia arreglo' => ['mixto', [['medio' => 'efectivo', 'monto' => 2000], ['medio' => 'transferencia', 'monto' => 2000, 'referencia' => ['AB1234']]], 'Referencia inválida'],
]);

it('los pagos bien formados siguen pasando', function () {
    expect(Pagos::validar('tarjeta_externa', 4000, null, [['medio' => 'tarjeta_externa', 'monto' => 4000, 'referencia' => 'AB-1234']])->pagos[0]['referencia'])->toBe('AB1234')
        ->and(Pagos::validar('mixto', 4000, null, [['medio' => 'efectivo', 'monto' => 1000], ['medio' => 'transferencia', 'monto' => 3000, 'referencia' => 'TR9876']])->pagos)->toHaveCount(2)
        ->and(Pagos::validar('efectivo', 4000, 5000, [])->vuelto)->toBe(1000);
});
```

Antes de escribir el código, comprueba los nombres de propiedad de `ResumenDePago` (`pagos`, `vuelto`). Si son otros, ajusta **solo** esos nombres en el segundo `it` y deja la razón en el commit.

**Código.** Al comienzo de `Pagos::validar`, después de validar `$metodo` y `$total`, va una validación de forma de `$pagos` que corre para **todo** método. En orden:
1. `$pagos` debe ser lista (`array_is_list`); si no, «Medio de pago inválido».
2. Cada elemento debe ser `array`; si no, «Medio de pago inválido».
3. `medio` debe existir y ser `string`; si no, «Medio de pago inválido».
4. `monto` debe existir y ser `int`; si no, «Importe inválido».
5. `referencia`, si existe, debe ser `null` o `string`; si no, «Referencia inválida».

Cambia los phpdoc de `validar`, `conReferencia` y `mixto` a `array<array-key, mixed>` en la entrada. Lo que ya se validó puede pasar a los privados con su forma precisa, por ejemplo con un `@param list<array{medio: string, monto: int, referencia?: ?string}>` documentado después de la validación. El objetivo es que PHPStan nivel 8 no marque ningún chequeo como siempre verdadero o siempre falso. Los mensajes son los de la spec §4 que el código ya usa: no inventes otros.

**Verificación** (`P='DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped'`; escribe los comandos expandidos, sin la variable):

- Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r6 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/PagosMalFormadosTest.php'`
- Verde: el mismo comando sin `--rojo`.
- Lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r6 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/TotalesYPagosTest.php tests/Generador/Modulos/Pos/ReferenciaDePagoTest.php tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php tests/Generador/Modulos/Pos/MixtoYRolesDeCajaTest.php'`
- PHPStan acotado: `bash $S/verificar.sh pos-reglas-endurecer-r6 1 '~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/pos/src/Reglas/Pagos.php'`

**Commit** en español, solo con las rutas de la tarea.

## Tarea 2: el lector rechaza colecciones nulas y registros que no son objetos (ítem 5)

**Test de aceptación:** archivo nuevo `tests/Generador/Modulos/Pos/OrigenRegistrosInvalidosTest.php`.

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Importacion\Origen\LectorPosStores;
use Hefesto\Modulos\Pos\Importacion\Origen\OrigenInvalido;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function registrosInvalidos_estado(): array
{
    return json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
}

it('una colección opcional presente como null se rechaza', function (string $coleccion) {
    $estado = registrosInvalidos_estado();
    $estado[$coleccion] = null;

    expect(fn () => (new LectorPosStores)->leer(json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE)))
        ->toThrow(OrigenInvalido::class, "La colección {$coleccion} no es una lista");
})->with(['suppliers', 'purchases', 'returns', 'held', 'purchasePayments', 'audit', 'processed']);

it('una colección opcional ausente cuenta como vacía', function () {
    $estado = registrosInvalidos_estado();
    unset($estado['held'], $estado['purchasePayments']);

    $leido = (new LectorPosStores)->leer(json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE));

    expect($leido->estado['held'])->toBe([])
        ->and($leido->estado['purchasePayments'])->toBe([]);
});

it('un registro que no es un objeto se rechaza', function (string $coleccion, mixed $registro) {
    $estado = registrosInvalidos_estado();
    $estado[$coleccion][0] = $registro;

    expect(fn () => (new LectorPosStores)->leer(json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE)))
        ->toThrow(OrigenInvalido::class, "La colección {$coleccion} tiene un registro inválido");
})->with([
    'producto número' => ['products', 5],
    'venta texto' => ['sales', 'x'],
    'cliente lista' => ['customers', [1, 2]],
    'movimiento null' => ['movements', null],
    'abono booleano' => ['payments', true],
    'devolución null' => ['returns', null],
    'espera booleano' => ['held', true],
    'compra lista' => ['purchases', ['pu1']],
    'proveedor número' => ['suppliers', 3],
    'pago a proveedor texto' => ['purchasePayments', 'pp1'],
    'auditoría lista' => ['audit', ['au1']],
    'procesado arreglo' => ['processed', ['req-000001']],
    'procesado vacío' => ['processed', ''],
]);
```

**Además:** en `tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php` borra el `it('una colección opcional nula sigue contando como vacía', …)` completo. Su reemplazo, con el comportamiento corregido, son los dos primeros `it` de arriba. No toques los demás tests del archivo.

**Código** en `LectorPosStores::leer`:
- Una colección opcional **ausente** (`! array_key_exists`) vale `[]`. Una presente debe ser lista, aunque sea `null`; si no, se rechaza con el mensaje vigente «La colección {c} no es una lista».
- Después de las validaciones actuales, incluida la de `sessions`, y antes del `return`, cada elemento de toda colección obligatoria y opcional, salvo `processed`, debe ser un objeto JSON: un `array` que sea `[]` o no sea lista. Cada elemento de `processed` debe ser `string` no vacío. Si no, «La colección {c} tiene un registro inválido».

**Verificación:**
- Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r6 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OrigenRegistrosInvalidosTest.php'`
- Verde: el mismo sin `--rojo`.
- Lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r6 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OrigenDelMvpTest.php tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php tests/Generador/Modulos/Pos/CuadraturaSinDesbordeTest.php'`
- PHPStan acotado: `bash $S/verificar.sh pos-reglas-endurecer-r6 2 '~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/pos/src/Importacion/Origen/LectorPosStores.php'`

## Tarea 3: la cuadratura valida como enteros todos los montos del origen (ítem 6)

**Test de aceptación:** archivo nuevo `tests/Generador/Modulos/Pos/CuadraturaMontosNoEnterosTest.php`.

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Importacion\Origen\CuadraturaDeOrigen;
use Hefesto\Modulos\Pos\Importacion\Origen\InformeDeOrigen;
use Hefesto\Modulos\Pos\Importacion\Origen\LectorPosStores;
use Hefesto\Modulos\Pos\Importacion\Origen\OrigenInvalido;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function montosNoEnteros_cuadrar(array $estado): InformeDeOrigen
{
    return (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE)));
}

function montosNoEnteros_estado(): array
{
    return json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
}

it('un monto presente que no es entero se rechaza', function (Closure $cambio, string $mensaje) {
    expect(fn () => montosNoEnteros_cuadrar($cambio(montosNoEnteros_estado())))
        ->toThrow(OrigenInvalido::class, $mensaje);
})->with([
    'tender con tarjeta en texto' => [function (array $e) {
        $e['sales'][0]['tenders'] = [['method' => 'card', 'amount' => '4000']];

        return $e;
    }, 'Monto no entero en el origen'],
    'tender de transferencia decimal' => [function (array $e) {
        $e['sales'][0]['tenders'] = [['method' => 'transfer', 'amount' => 4000.5]];

        return $e;
    }, 'Monto no entero en el origen'],
    'recibido decimal' => [function (array $e) {
        $e['sales'][0]['received'] = 5000.5;

        return $e;
    }, 'Monto no entero en el origen'],
    'vuelto en texto' => [function (array $e) {
        $e['sales'][0]['change'] = '1000';

        return $e;
    }, 'Monto no entero en el origen'],
    'recibido decimal en una venta anulada' => [function (array $e) {
        $e['sales'][0]['void'] = true;
        $e['sales'][0]['received'] = 1.5;

        return $e;
    }, 'Monto no entero en el origen'],
    'límite de crédito decimal' => [function (array $e) {
        $e['customers'][0]['limit'] = 50000.5;

        return $e;
    }, 'Monto no entero en el origen'],
    'total de línea de compra decimal' => [function (array $e) {
        $e['purchases'][0]['lines'][0]['total'] = 18600.5;

        return $e;
    }, 'Monto no entero en el origen'],
    'total de línea de devolución en texto' => [function (array $e) {
        $e['returns'][0]['lines'][0]['total'] = '957';

        return $e;
    }, 'Monto no entero en el origen'],
    'líneas de compra que no son lista' => [function (array $e) {
        $e['purchases'][0]['lines'] = 'x';

        return $e;
    }, 'El campo lines no es una lista en el origen'],
    'línea de devolución que no es objeto' => [function (array $e) {
        $e['returns'][0]['lines'][0] = 957;

        return $e;
    }, 'Línea inválida en el origen'],
]);

it('los montos opcionales ausentes se aceptan y la cuadratura del fixture no cambia', function () {
    $base = montosNoEnteros_cuadrar(montosNoEnteros_estado());

    $estado = montosNoEnteros_estado();
    unset($estado['sales'][0]['received'], $estado['sales'][0]['change'], $estado['customers'][0]['limit'], $estado['purchases'][0]['lines'], $estado['returns'][0]['lines']);

    expect(montosNoEnteros_cuadrar($estado))->toEqual($base);
});
```

**Código** en `CuadraturaDeOrigen::calcular`:
- **Ventas** (todas, anuladas incluidas): `received` y `change` pasan por `monto()` si la clave existe. Cada `tender` de la lista pasa su `amount` por `monto()`, sea cual sea su `method`. La suma de efectivo por sesión sigue sumando solo los `cash` de ventas no anuladas, como hoy.
- **Clientes:** `limit` pasa por `monto()` si existe.
- **Compras y devoluciones:** si existe `lines`, debe ser lista (`lista(…, 'lines')`). Cada línea debe ser un objeto (`array`); si no, «Línea inválida en el origen». Su `total`, si existe, pasa por `monto()`.
- Ningún valor nuevo entra a los totales del informe: solo se valida. Por eso el informe del fixture no cambia (`toEqual($base)`).

**Verificación:**
- Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r6 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CuadraturaMontosNoEnterosTest.php'`
- Verde: el mismo sin `--rojo`.
- Lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r6 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OrigenDelMvpTest.php tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php tests/Generador/Modulos/Pos/CuadraturaSinDesbordeTest.php'`
- PHPStan acotado: `bash $S/verificar.sh pos-reglas-endurecer-r6 3 '~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php'`

## Tarea 4: hash de cola en el sello de cierre y documentación exacta (ítem 7)

**Test de aceptación:** archivo nuevo `tests/Generador/Modulos/Pos/CadenaDeBitacoraSelloDeColaTest.php`.

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Hefesto\Modulos\Pos\Seguridad\SelloDeCola;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

/**
 * @return list<array<string, mixed>>
 */
function selloDeCola_cadena(int $filas, int $montoBase = 1000): array
{
    $cadena = new CadenaDeBitacora;
    $anterior = CadenaDeBitacora::GENESIS;
    $salida = [];
    for ($i = 0; $i < $filas; $i++) {
        $fila = [
            'tenant_id' => 'T1',
            'caja_id' => 'CAJA-A',
            'sesion_caja_id' => 'S1',
            'operacion' => 'venta',
            'actor_id' => 7,
            'autorizador_id' => null,
            'clave_idempotencia' => sprintf('01JABCDEFGHJKMNPQRSTVWX%03d', $i),
            'objeto_tipo' => 'venta',
            'objeto_id' => (string) ($i + 1),
            'monto' => $montoBase + $i,
            'resultado' => 'ok',
            'codigo_error' => null,
            'ip_hash' => str_repeat('a', 64),
            'ocurrio_en' => sprintf('2026-12-01T15:%02d:00Z', $i),
        ];
        $hash = $cadena->hash($anterior, $fila);
        $salida[] = $fila + ['hash_anterior' => $anterior, 'hash' => $hash];
        $anterior = $hash;
    }

    return $salida;
}

it('borrar la última fila sellada se detecta contra el sello de cierre', function () {
    $filas = selloDeCola_cadena(5);
    $sello = (new CadenaDeBitacora)->sellar($filas);
    array_pop($filas);

    expect((new CadenaDeBitacora)->primeraRota($filas))->toBeNull()
        ->and((new CadenaDeBitacora)->primeraRotaConSello($filas, $sello))->toBe(4);
});

it('borrar una fila del medio se detecta en esa posición', function () {
    $filas = selloDeCola_cadena(5);
    $sello = (new CadenaDeBitacora)->sellar($filas);
    unset($filas[2]);

    expect((new CadenaDeBitacora)->primeraRotaConSello(array_values($filas), $sello))->toBe(2);
});

it('la cadena íntegra con filas posteriores al sello pasa', function () {
    $filas = selloDeCola_cadena(5);
    $sello = (new CadenaDeBitacora)->sellar(array_slice($filas, 0, 3));

    expect($sello->filas)->toBe(3)
        ->and($sello->hash)->toBe($filas[2]['hash'])
        ->and((new CadenaDeBitacora)->primeraRotaConSello($filas, $sello))->toBeNull();
});

it('un truncado posterior al último sello no se detecta hasta el cierre siguiente', function () {
    $filas = selloDeCola_cadena(5);
    $sello = (new CadenaDeBitacora)->sellar(array_slice($filas, 0, 3));
    array_pop($filas);

    expect((new CadenaDeBitacora)->primeraRotaConSello($filas, $sello))->toBeNull();
});

it('una cadena reescrita entera desde el génesis no calza con el sello', function () {
    $sello = (new CadenaDeBitacora)->sellar(selloDeCola_cadena(3));
    $falsa = selloDeCola_cadena(5, 9000);

    expect((new CadenaDeBitacora)->primeraRota($falsa))->toBeNull()
        ->and((new CadenaDeBitacora)->primeraRotaConSello($falsa, $sello))->toBe(2);
});

it('no se sella una cadena rota y el sello vacío es el génesis', function () {
    $filas = selloDeCola_cadena(3);
    $filas[1]['monto'] = 1;

    expect(fn () => (new CadenaDeBitacora)->sellar($filas))
        ->toThrow(InvalidArgumentException::class, 'La cadena está rota en la fila 1');

    $vacio = (new CadenaDeBitacora)->sellar([]);
    expect($vacio->filas)->toBe(0)
        ->and($vacio->hash)->toBe(CadenaDeBitacora::GENESIS)
        ->and((new CadenaDeBitacora)->primeraRotaConSello([], $vacio))->toBeNull();
});

it('un sello mal formado se rechaza', function (int $filas, string $hash) {
    expect(fn () => new SelloDeCola($filas, $hash))->toThrow(InvalidArgumentException::class);
})->with([
    'filas negativas' => [-1, str_repeat('0', 64)],
    'hash corto' => [1, 'abc'],
    'hash en mayúsculas' => [1, strtoupper(str_repeat('a', 64))],
]);

it('la documentación dice exactamente qué detecta', function () {
    $clase = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/src/Seguridad/CadenaDeBitacora.php'));
    $readme = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/README.md'));

    foreach ([$clase, $readme] as $texto) {
        expect($texto)->toContain('no se detecta hasta el cierre siguiente')
            ->and($texto)->toContain('sello de cierre');
    }
    expect($clase)->not->toContain('alterar, borrar o reordenar una fila rompe la cadena.');
});
```

**Código:**
- Clase nueva `presets/modulos/pos/src/Seguridad/SelloDeCola.php`: `final readonly class SelloDeCola` con `public int $filas` y `public string $hash`. El constructor lanza `InvalidArgumentException` si `$filas < 0` o si `$hash` no es sha256 hexadecimal en minúsculas (`/^[0-9a-f]{64}\z/`).
- En `CadenaDeBitacora`:
  - `sellar(iterable $filas): SelloDeCola` recorre con `primeraRota`. Si la cadena está rota, lanza `InvalidArgumentException("La cadena está rota en la fila {$n}")`. Si no, devuelve la cantidad de filas y el `hash` de la última, o `GENESIS` con 0 filas.
  - `primeraRotaConSello(iterable $filas, SelloDeCola $sello): ?int`:
    1. Si `primeraRota` devuelve un índice, devuelve ese índice.
    2. Si hay menos filas que `$sello->filas`, devuelve la cantidad de filas, que es el índice de la primera fila que falta.
    3. Si `$sello->filas > 0` y el `hash` de la fila `$sello->filas - 1` no es `hash_equals` con `$sello->hash`, devuelve `$sello->filas - 1`.
    4. Si no, devuelve `null`.
  - Materializa el `iterable` una sola vez: no lo recorras dos veces si es un generador.
- **Documentación:** el docblock de la clase y la viñeta del README del módulo (`README.md:9`) dicen, con estas palabras o equivalentes que contengan las dos frases del test:
  - la cadena detecta la alteración, el borrado o el reordenamiento de cualquier fila que tenga otra después;
  - el borrado de las últimas filas se detecta contra el **sello de cierre** de caja (`SelloDeCola`, guardado por la acción de cierre en POS-1);
  - entre dos cierres, un truncado de las filas posteriores al último sello **no se detecta hasta el cierre siguiente**.

**Verificación:**
- Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r6 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CadenaDeBitacoraSelloDeColaTest.php'`
- Verde: el mismo sin `--rojo`.
- Lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r6 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php'`
- PHPStan acotado: `bash $S/verificar.sh pos-reglas-endurecer-r6 4 '~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php presets/modulos/pos/src/Seguridad/SelloDeCola.php'`

## Tarea 5: matriz completa de las 12 transiciones por el validador (ítem 8)

Solo es un test: las máquinas no cambian. Si algún caso falla, la máquina contradice la spec §5. En ese caso escribe `bloqueo.md` con el caso y PARA; no cambies el JSON ni el test.

**Test de aceptación:** archivo nuevo `tests/Generador/Modulos/Pos/MaquinasPosMatrizTest.php`.

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Hefesto\StateMachine\TransitionValidator;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

const MATRIZ_POS_MOTIVO = 'Motivo de auditoría suficiente';
const MATRIZ_POS_ROLES = ['cajero', 'supervisor', 'administrador'];

it('cada transición cumple estados, roles, motivo, guards y evento', function (string $archivo, string $accion, array $desde, string $hacia, ?string $evento, array $payload, array $rolesQuePasan, bool $exigeMotivo, string $estadoInvalido, array $guardsRotos) {
    $maquina = Machine::fromFile(base_path(Arranque::RUTA_MODULO."/resources/statemachine/{$archivo}.machine.json"));
    $pedir = fn (string $estado, array $datos, string $rol, ?string $motivo = MATRIZ_POS_MOTIVO) => TransitionValidator::validate($maquina, $estado, $accion, $datos, new TransitionContext([$rol], true, $motivo));

    foreach ($desde as $estado) {
        foreach ($rolesQuePasan as $rol) {
            $r = $pedir($estado, $payload, $rol);
            expect($r->ok)->toBeTrue()
                ->and($r->to)->toBe($hacia)
                ->and($r->emitEvent)->toBe($evento);
        }
    }

    foreach (array_values(array_diff(MATRIZ_POS_ROLES, $rolesQuePasan)) as $rol) {
        expect($pedir($desde[0], $payload, $rol)->code)->toBe(TransitionErrorCode::RoleDenied);
    }

    expect($pedir($estadoInvalido, $payload, $rolesQuePasan[0])->code)->toBe(TransitionErrorCode::InvalidFrom);

    $sinMotivo = $pedir($desde[0], $payload, $rolesQuePasan[0], null);
    if ($exigeMotivo) {
        expect($sinMotivo->code)->toBe(TransitionErrorCode::ReasonRequired);
    } else {
        expect($sinMotivo->ok)->toBeTrue();
    }

    foreach ($guardsRotos as [$roto, $campo]) {
        $r = $pedir($desde[0], $roto, $rolesQuePasan[0]);
        expect($r->code)->toBe(TransitionErrorCode::GuardFailed)
            ->and($r->detail)->toBe($campo);
    }
})->with([
    'devolución emitir' => ['devolucion-pos', 'emitir', ['borrador'], 'emitida', null, ['sobre_umbral' => false], MATRIZ_POS_ROLES, true, 'pendiente_autorizacion', [[['sobre_umbral' => true], 'sobre_umbral'], [[], 'sobre_umbral']]],
    'devolución solicitar autorización' => ['devolucion-pos', 'solicitar_autorizacion', ['borrador'], 'pendiente_autorizacion', null, ['sobre_umbral' => true], MATRIZ_POS_ROLES, true, 'emitida', [[['sobre_umbral' => false], 'sobre_umbral']]],
    'devolución autorizar' => ['devolucion-pos', 'autorizar', ['pendiente_autorizacion'], 'emitida', null, ['con_autorizacion' => true], ['supervisor', 'administrador'], false, 'borrador', [[['con_autorizacion' => false], 'con_autorizacion']]],
    'devolución rechazar' => ['devolucion-pos', 'rechazar', ['pendiente_autorizacion'], 'rechazada', null, [], ['supervisor', 'administrador'], true, 'borrador', []],
    'caja solicitar cierre' => ['sesion-caja-pos', 'solicitar_cierre', ['abierta'], 'en_cierre', null, [], MATRIZ_POS_ROLES, false, 'cerrada', []],
    'caja cerrar' => ['sesion-caja-pos', 'cerrar', ['en_cierre'], 'cerrada', 'caja.cerrada', ['fuera_de_umbral' => false], MATRIZ_POS_ROLES, false, 'abierta', [[['fuera_de_umbral' => true], 'fuera_de_umbral']]],
    'caja cerrar con diferencia' => ['sesion-caja-pos', 'cerrar_con_diferencia', ['en_cierre'], 'cerrada', 'caja.cerrada', ['fuera_de_umbral' => true], ['supervisor', 'administrador'], true, 'abierta', [[['fuera_de_umbral' => false], 'fuera_de_umbral']]],
    'caja recontar' => ['sesion-caja-pos', 'recontar', ['en_cierre'], 'abierta', null, [], ['supervisor', 'administrador'], true, 'cerrada', []],
    'venta emitir' => ['venta-pos', 'emitir', ['borrador'], 'emitida', null, ['total' => 1], MATRIZ_POS_ROLES, false, 'emitida', [[['total' => 0], 'total']]],
    'venta anular' => ['venta-pos', 'anular', ['emitida'], 'anulada', null, ['misma_sesion' => true, 'con_autorizacion' => true], ['supervisor', 'administrador'], true, 'borrador', [[['misma_sesion' => false, 'con_autorizacion' => true], 'misma_sesion'], [['misma_sesion' => true, 'con_autorizacion' => false], 'con_autorizacion']]],
    'venta devolver parcial' => ['venta-pos', 'devolver_parcial', ['emitida', 'devuelta_parcial'], 'devuelta_parcial', null, ['queda_pendiente' => true], MATRIZ_POS_ROLES, false, 'devuelta', [[['queda_pendiente' => false], 'queda_pendiente']]],
    'venta devolver total' => ['venta-pos', 'devolver_total', ['emitida', 'devuelta_parcial'], 'devuelta', null, ['queda_pendiente' => false], MATRIZ_POS_ROLES, false, 'anulada', [[['queda_pendiente' => true], 'queda_pendiente']]],
]);

it('la matriz cubre exactamente las doce transiciones de las máquinas', function () {
    $nombres = [];
    foreach (['devolucion-pos', 'sesion-caja-pos', 'venta-pos'] as $archivo) {
        foreach (Machine::fromFile(base_path(Arranque::RUTA_MODULO."/resources/statemachine/{$archivo}.machine.json"))->transitions as $nombre => $t) {
            $nombres[] = "{$archivo}.{$nombre}";
        }
    }
    sort($nombres);

    expect($nombres)->toBe([
        'devolucion-pos.autorizar', 'devolucion-pos.emitir', 'devolucion-pos.rechazar', 'devolucion-pos.solicitar_autorizacion',
        'sesion-caja-pos.cerrar', 'sesion-caja-pos.cerrar_con_diferencia', 'sesion-caja-pos.recontar', 'sesion-caja-pos.solicitar_cierre',
        'venta-pos.anular', 'venta-pos.devolver_parcial', 'venta-pos.devolver_total', 'venta-pos.emitir',
    ]);
});
```

Si `Machine::transitions` no está indexado por nombre (`MaquinasPosTest.php:21` usa `array_keys($m->transitions)`, así que debería estarlo), ajusta solo la forma de leer el nombre y deja la razón en el commit.

**Verificación** (sin rojo: es un test de caracterización sobre código que no cambia):
- `bash $S/verificar.sh pos-reglas-endurecer-r6 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/MaquinasPosMatrizTest.php tests/Generador/Modulos/Pos/MaquinasPosTest.php tests/Generador/Modulos/Pos/MixtoYRolesDeCajaTest.php'`

**CHANGELOG:** en el último commit, una viñeta bajo la sección POS que ya existe. Debe nombrar la validación de pagos y de origen, el sello de cola y la matriz de transiciones.

## Verificación final

Cada una con `bash $S/verificar.sh pos-reglas-endurecer-r6 final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
3. `~/bin/carga-segura pos-reglas-endurecer-r6 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/pos/src/Reglas/Pagos.php presets/modulos/pos/src/Importacion/Origen/LectorPosStores.php presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php presets/modulos/pos/src/Seguridad/SelloDeCola.php` (archivos tocados; PHPStan completo con `phpstan.neon` corre en el CI)
4. `{ git diff --name-only --no-renames bc7eabc7..HEAD; git status --porcelain --untracked-files=all --no-renames | cut -c4-; } | sort -u | grep -v -E "^(presets/modulos/pos/(src/|README\.md$)|tests/Generador/Modulos/Pos/|CHANGELOG\.md$|\.superpowers/)" | wc -l | grep -qx 0`
5. `~/bin/carga-segura pos-reglas-endurecer-r6 -- red-team-fuzzer --base bc7eabc7 . ; ~/bin/carga-segura pos-reglas-endurecer-r6 -- universal-pattern-detector --base bc7eabc7 --with-semgrep .`

Después, el **arquitecto** (el constructor nunca hace push):
1. Empuja `feature/pos-reglas-endurecer`.
2. Registra el final remoto de #224 con `gh pr checks`: `headRefOid` = HEAD, todos los buckets en `pass` o `skipping`, y en `pass` por nombre los mismos seis jobs de r2.
3. Abre la revisión de integración de Codex sobre el diff combinado #196+#224 contra `develop`.

PLAN_LISTO
