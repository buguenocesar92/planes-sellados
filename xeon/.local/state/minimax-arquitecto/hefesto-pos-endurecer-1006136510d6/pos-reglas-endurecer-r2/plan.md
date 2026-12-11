# Plan: POS del núcleo, carril `pos-reglas-endurecer-r2` (objeciones de la crítica post hoc de Codex, 4-dic)

## Datos de cliente: no

Los datos son inventados: fixture `pos-stores-payload.json` («Cliente de demostración», RUT 11.111.111-1).

Origen: la crítica post hoc de Codex (4-dic, `CRITICA: OBJECIONES`) sobre `pos-reglas-r3` y `pos-reglas-endurecer`. Lo
que sigue abierto en la punta de `feature/pos-reglas-endurecer` se comprobó con una sonda PHP fuera del repo antes de
escribir este plan (salidas literales en cada tarea). Entidad Hefesto. Base `59bf69e0`. Rama
`feature/pos-reglas-endurecer`, worktree `~/ai-worktrees/hefesto-pos-endurecer`. Sin cambios de alcance funcional:
nada de tablas, operaciones ni pantallas.

Zona: dinero y pagos del POS → constructor sonnet (`claude-sub-construye.sh`), nunca MiniMax.

## Diagnóstico

Todo leído en `59bf69e0`. Las líneas son las de ese commit.

1. **`CuadraturaDeOrigen` acumula sin control de desborde.** `sumar`/`restar` (`:222-238`) existen, pero solo se usan
   en `totalVentas` (`:59`) y en el recálculo de la sesión (`:120`). Las demás acumulaciones usan `+`/`-`/`+=` crudos:
   `:37` (devuelto por venta), `:54` (`totalAnuladas`), `:65` (efectivo por sesión), `:71` (pendiente de una venta a
   crédito), `:72` (deuda por cliente), `:80` (abono a la deuda), `:82` (abonos por sesión), `:107` (devuelto en
   efectivo por sesión), `:117` (ajustes), `:136` (compras por proveedor), `:141` (pagos a proveedor), `:149`
   (movimientos por producto), `:160` (saldo inicial de stock). En PHP un `int` que desborda pasa a `float`: o
   revienta con `TypeError` (al entrar a `sumar`/`restar`/`InformeDeOrigen`) o deja **saldos `float` silenciosos**
   en el informe. Sonda en `59bf69e0` (PHP CLI, fuera del repo): según el caso, `TypeError`
   (`InformeDeOrigen::__construct(): Argument #4`, o al entrar a `sumar`/`restar`) o **ninguna excepción** con un
   saldo `float` corrupto (p. ej. `saldoPorCliente['c1'] = -1.844674407370955e+19`). El reparto exacto entre ambos
   desenlaces depende del caso y no importa: ninguno da `OrigenInvalido`.
   El plan anterior (`pos-reglas-endurecer`, «Fuera de alcance») lo difería a POS-7; la crítica muestra que corrompe
   saldos en silencio, así que se cierra aquí: son sustituciones mecánicas.
2. **`Fiado::comprobarVenta` desborda y acepta importes inválidos.** `presets/modulos/pos/src/Reglas/Fiado.php:25`:
   `$saldo + $total > $limite`. Con `(PHP_INT_MAX, PHP_INT_MAX, 1)` la suma pasa a `float` igual a `PHP_INT_MAX` y la
   venta se acepta. Tampoco rechaza `total <= 0` ni `saldo < 0`. Sonda: los cuatro casos de la Tarea 2 → sin excepción.
3. **`TopePorMedio::comprobar` acepta importes negativos.** `presets/modulos/pos/src/Reglas/TopePorMedio.php:25`:
   `$reembolso > $pagadoConElMedio - $devueltoConElMedio` con `devuelto = -100` amplía el tope; con ambos negativos
   también. Sonda: `(1, 0, -100)` y `(1, -5, -10)` → sin excepción; `(1, 100, 150)` → «El reembolso supera lo pagado
   con ese medio» (un devuelto mayor que lo pagado es un dato imposible, no un tope excedido).
4. **Huecos de test (sin defecto de código).**
   - `tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php:13` se llama «en cualquier medio» y omite `mixto`
     (el código ya lo rechaza: `Pagos.php:41`; sonda → «Importe inválido»).
   - `MaquinasPosTest.php:40-52` solo compara `allowedRoles`; ningún test pasa un cajero por
     `Hefesto\StateMachine\TransitionValidator::validate` para ver el rechazo `role_denied`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son guardas de validación y el reemplazo de operadores por los
  dos ayudantes privados que ya existen. No hay variación de comportamiento que una jerarquía resuelva.

## Global

- Namespace `Hefesto\Modulos\Pos\`, carpeta `presets/modulos/pos/`. Tests en `tests/Generador/Modulos/Pos/`, cada uno
  con `require_once __DIR__.'/Arranque.php';` y `beforeEach(fn () => Arranque::preparar());`.
- **Un archivo de test nuevo por tarea, copia literal de este plan.** No se tocan los tests existentes ni el fixture.
  Los tests nuevos **no declaran funciones globales** (chocarían con `maquinaPos`, `lineaPos`, etc.).
- Todo `final`, `declare(strict_types=1)`, PHP ^8.4. Dinero en `int` CLP y cantidades en `int` milésimas.
- Mensajes de error en español, exactos como en este plan (los tests comparan el texto).
- Prohibido: tablas, migraciones, modelos, rutas, controladores, pantallas; `float` en cálculo de dinero; tocar
  `packages/`, `core-rs/`, otros módulos o el repo `hefesto-pos`; cambiar firmas públicas.
- Después de modificar PHP, en cada tarea y antes del commit: `./vendor/bin/pint --dirty --format agent` (regla del
  repo); el final verifica con `pint --test`.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore` (prohibido siempre). Pint en verde. **PHPStan solo lo
  valida el CI del PR; correrlo en local está prohibido.**
- Commits en español, uno por tarea, `git -c core.fsmonitor=false commit --only -- <rutas>`, **sin atribución a IA**
  (ni `Co-Authored-By`). Nunca `-c core.hooksPath=/dev/null`, `--no-verify`, `HUMAN_OVERRIDE` ni
  `SKIP_PREPUSH_TESTS`. Si un hook pide Docker, se para y se escribe `bloqueo.md` (no se salta).
- Carga: todo lo pesado va por `~/bin/carga-segura` (ya está en los comandos). **No definir ni subir
  `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable `CARGA_*`.** Nada de docker. Nunca `pkill -f`.
- `vendor/` ya existe en el worktree. No correr `composer` (el `vendor/` comparte enlaces duros con `pos-reglas` y
  `ancla`). No copiar `vendor/` de otro worktree.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Pest siempre con `--fail-on-incomplete
  --fail-on-skipped` (ya está en los comandos). **Saltos esperados: ninguno.** Un verde que diga «0 assertions» no es
  verde.
- No editar nada bajo `~/.claude`, `~/.config-claude` ni el estado del arquitecto. Sin push: lo hace el arquitecto.
- **Enmienda de seguridad del entorno (regla del coordinador para todo plan sellado, 1-dic):**
  - prohibido usar `docker`, `podman`, `docker inspect`, `docker exec` o cualquier inspección de contenedores, y
    prohibido inspeccionar procesos ajenos (`ps e`, `/proc/<pid>/environ`, `/proc/<pid>/cmdline` de otros procesos);
  - prohibido leer el entorno o las credenciales de otros: `.env` de cualquier repo, `~/.config/*` con claves,
    `auth.json`, `*.key`, `env`/`printenv` volcados a archivos o logs;
  - prohibido editar `verificacion.txt` a mano: solo lo escribe `bash $S/verificar.sh`;
  - **motor de pruebas fijo:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), exactamente como
    en los comandos de este plan. Si algo parece exigir otro servicio, se detiene y se escribe
    `.superpowers/minimax/pos-reglas-endurecer-r2/bloqueo.md` con el error literal.
- Si una verificación se corta, se repite y se deja la interrupción como está. Prohibido anteponer a una marca
  cualquier texto («RETIRADO» u otro).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Tarea 1 — `CuadraturaDeOrigen` acumula solo con `sumar`/`restar`

**Archivo:** `presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php`. Cada acumulación de `:37`, `:54`,
`:65`, `:71`, `:72`, `:80`, `:82`, `:107`, `:117`, `:136`, `:141`, `:149` y `:160` pasa a `self::sumar(...)` o
`self::restar(...)` con los mismos operandos (p. ej. `:54` → `$totalAnuladas = self::sumar($totalAnuladas, $total);`,
`:80` → `self::restar($deudaPorCliente[$cliente] ?? 0, $monto)`, `:160` → `'saldo_inicial' => self::restar($stock,
$movido)`). `sumar`/`restar` no cambian; el mensaje sigue siendo «Monto fuera de rango en el origen». El orden de
las demás validaciones no cambia.

**Cada caso aísla una acumulación** (los importes de los demás puntos no desbordan), así que dejar una sola sin
proteger deja su caso en rojo: `:54` anuladas, `:37` devuelto de una venta, `:65` efectivo, `:71` pendiente de una
venta a crédito, `:72` deuda por ventas a crédito, `:80` abonos a la deuda (sesiones distintas), `:82` abonos por
sesión (clientes distintos), `:117` ajustes, `:107` devuelto en efectivo (ventas distintas, así `:37` no desborda),
`:136` compras, `:141` pagos a proveedor, `:149` movimientos, `:160` saldo inicial.

**Por qué el rojo falla hoy:** cada caso termina sin excepción (Pest: «Exception not thrown») o con `TypeError` en vez
de `OrigenInvalido` (la excepción no es la esperada). Todos fallan por aserción, no por arranque.

### Test de aceptación — `tests/Generador/Modulos/Pos/CuadraturaSinDesbordeTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Importacion\Origen\CuadraturaDeOrigen;
use Hefesto\Modulos\Pos\Importacion\Origen\LectorPosStores;
use Hefesto\Modulos\Pos\Importacion\Origen\OrigenInvalido;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('toda acumulación de la cuadratura que desborda da OrigenInvalido en vez de un float', function (Closure $cambio) {
    $estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
    $json = json_encode($cambio($estado), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect(fn () => (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer($json)))
        ->toThrow(OrigenInvalido::class, 'Monto fuera de rango en el origen');
})->with([
    'total de anuladas' => [function (array $e) {
        $e['sales'][0]['void'] = true;
        $e['sales'][0]['total'] = PHP_INT_MAX;
        $e['sales'][1]['void'] = true;

        return $e;
    }],
    'devuelto de una venta' => [function (array $e) {
        $e['returns'][] = ['id' => 'r8', 'sale' => 'v1', 'session' => 's1', 'method' => 'card', 'total' => PHP_INT_MAX];

        return $e;
    }],
    'efectivo de una sesión' => [function (array $e) {
        $e['sales'][0]['tenders'] = [['method' => 'cash', 'amount' => PHP_INT_MAX], ['method' => 'cash', 'amount' => 1]];

        return $e;
    }],
    'pendiente de una venta a crédito' => [function (array $e) {
        $e['returns'][] = ['id' => 'r8', 'sale' => 'v3', 'session' => 's1', 'method' => 'card', 'total' => PHP_INT_MIN];

        return $e;
    }],
    'deuda por ventas a crédito' => [function (array $e) {
        foreach (['v10', 'v11'] as $id) {
            $e['sales'][] = ['id' => $id, 'session' => 's1', 'total' => 100, 'tenders' => [['method' => 'credit', 'amount' => 100]], 'method' => 'credit', 'customer' => 'c1', 'void' => false, 'lines' => []];
            $e['returns'][] = ['id' => "r-{$id}", 'sale' => $id, 'session' => 's1', 'method' => 'card', 'total' => PHP_INT_MAX];
        }

        return $e;
    }],
    'abonos a la deuda de un cliente' => [function (array $e) {
        $e['payments'][] = ['id' => 'ab8', 'customer' => 'c1', 'session' => 's8', 'method' => 'cash', 'amount' => PHP_INT_MAX];
        $e['payments'][] = ['id' => 'ab9', 'customer' => 'c1', 'session' => 's9', 'method' => 'cash', 'amount' => PHP_INT_MAX];

        return $e;
    }],
    'abonos de una sesión' => [function (array $e) {
        $e['payments'][] = ['id' => 'ab8', 'customer' => 'c8', 'session' => 's9', 'method' => 'cash', 'amount' => PHP_INT_MAX];
        $e['payments'][] = ['id' => 'ab9', 'customer' => 'c9', 'session' => 's9', 'method' => 'cash', 'amount' => PHP_INT_MAX];

        return $e;
    }],
    'ajustes de una sesión' => [function (array $e) {
        $e['sessions'][0]['adjustments'] = [['id' => 'a8', 'amount' => PHP_INT_MAX], ['id' => 'a9', 'amount' => PHP_INT_MAX]];

        return $e;
    }],
    'devuelto en efectivo de una sesión' => [function (array $e) {
        $e['returns'][] = ['id' => 'r8', 'sale' => 'v8', 'session' => 's1', 'method' => 'cash', 'total' => PHP_INT_MAX];
        $e['returns'][] = ['id' => 'r9', 'sale' => 'v9', 'session' => 's1', 'method' => 'cash', 'total' => PHP_INT_MAX];

        return $e;
    }],
    'compras recibidas de un proveedor' => [function (array $e) {
        $e['purchases'][] = ['id' => 'pu9', 'supplier' => 'sup1', 'status' => 'received', 'total' => PHP_INT_MAX];

        return $e;
    }],
    'pagos a un proveedor' => [function (array $e) {
        $e['purchasePayments'][] = ['id' => 'pp8', 'supplier' => 'sup1', 'amount' => PHP_INT_MAX];
        $e['purchasePayments'][] = ['id' => 'pp9', 'supplier' => 'sup1', 'amount' => PHP_INT_MAX];

        return $e;
    }],
    'movimientos de un producto' => [function (array $e) {
        $e['movements'][] = ['id' => 'm98', 'product' => 'p9', 'qty' => 9.0e15];
        $e['movements'][] = ['id' => 'm99', 'product' => 'p9', 'qty' => 9.0e15];

        return $e;
    }],
    'saldo inicial de un producto' => [function (array $e) {
        $e['products'][] = ['id' => 'p9', 'stock' => -9.0e15];
        $e['movements'][] = ['id' => 'm99', 'product' => 'p9', 'qty' => 9.0e15];

        return $e;
    }],
]);

it('el fixture sin desbordes sigue cuadrando igual', function () {
    $json = (string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json'));
    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer($json));

    foreach ($informe->saldoPorCliente as $saldo) {
        expect($saldo)->toBeInt();
    }
    foreach ($informe->saldoPorProveedor as $saldo) {
        expect($saldo)->toBeInt();
    }
    foreach ($informe->stockPorProducto as $fila) {
        expect($fila['saldo_inicial'])->toBeInt();
    }
    expect($informe->totalAnuladas)->toBeInt()
        ->and($informe->cuadra())->toBeTrue();
});
```

(El segundo test pasa hoy y después: protege el comportamiento sin desborde. Si `cuadra()` del fixture no es `true`
hoy, el constructor no cambia el test: escribe `bloqueo.md` con la salida y para.)

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r2 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CuadraturaSinDesbordeTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer-r2 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CuadraturaSinDesbordeTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r2 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/OrigenDelMvpTest.php tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php'`
5. Commit: `fix(pos): la cuadratura del origen rechaza todo desborde de importes en vez de dejar saldos float`.

**Criterios:** los tres comandos verdes; `grep -nE '\+=|\?\? 0\) [+-] |\$total - \(|\$stock - \$movido' presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php`
no devuelve nada.

## Tarea 2 — `Fiado` y `TopePorMedio` sin desborde ni importes negativos

**Archivos:**
- `presets/modulos/pos/src/Reglas/Fiado.php`, `comprobarVenta`: orden de comprobación
  1. `$limite === null` → «Seleccione un cliente» (igual que hoy);
  2. `$total <= 0 || $saldo < 0` → «Importe inválido»;
  3. `$limite <= 0 || $total > $limite - $saldo` → «Se excede el límite de crédito» (con `limite > 0` y
     `saldo >= 0`, la resta no desborda).
  `comprobarAbono` no cambia.
- `presets/modulos/pos/src/Reglas/TopePorMedio.php`, `comprobar`: orden
  1. `$reembolso <= 0` → «La devolución debe tener un valor positivo» (igual que hoy);
  2. `$pagadoConElMedio < 0 || $devueltoConElMedio < 0 || $devueltoConElMedio > $pagadoConElMedio` →
     «Importe inválido»;
  3. el tope y el saldo del cliente, igual que hoy (`pagado - devuelto` ya no desborda).

**Por qué el rojo falla hoy:** los casos de fiado y los dos de tope con negativos terminan sin excepción; el de
devuelto mayor que lo pagado da «El reembolso supera lo pagado con ese medio» en vez de «Importe inválido». Todos
fallan por aserción. Los tests existentes (`CajaFiadoDiaCsvTest.php:46-53`, `DevolucionReglasTest.php:63-79`) siguen
verdes con este orden (`Fiado::comprobarVenta(0, 0, 1)` sigue dando «Se excede el límite de crédito»).

### Test de aceptación — `tests/Generador/Modulos/Pos/FiadoYTopeSinDesbordeTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\Fiado;
use Hefesto\Modulos\Pos\Reglas\TopePorMedio;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('el fiado no se acepta por desborde del saldo', function () {
    expect(fn () => Fiado::comprobarVenta(PHP_INT_MAX, PHP_INT_MAX, 1))
        ->toThrow(ReglaDePosIncumplida::class, 'Se excede el límite de crédito');

    Fiado::comprobarVenta(PHP_INT_MAX, PHP_INT_MAX - 1, 1);
    expect(true)->toBeTrue();
});

it('el fiado rechaza un total o un saldo inválido', function (int $saldo, int $total) {
    expect(fn () => Fiado::comprobarVenta(50000, $saldo, $total))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
})->with([
    'total cero' => [0, 0],
    'total negativo' => [0, -5],
    'saldo negativo' => [-100, 1000],
]);

it('el fiado sin cliente sigue pidiendo cliente antes que el importe', function () {
    expect(fn () => Fiado::comprobarVenta(null, -1, 0))
        ->toThrow(ReglaDePosIncumplida::class, 'Seleccione un cliente');
});

it('el tope por medio rechaza pagado o devuelto imposibles', function (int $pagado, int $devuelto) {
    expect(fn () => TopePorMedio::comprobar(1, $pagado, $devuelto))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
})->with([
    'devuelto negativo' => [0, -100],
    'ambos negativos' => [-5, -10],
    'devuelto mayor que lo pagado' => [100, 150],
    'devuelto negativo con pagado máximo' => [PHP_INT_MAX, -1],
]);

it('el tope por medio sigue informando primero un reembolso no positivo', function () {
    expect(fn () => TopePorMedio::comprobar(0, -5, -10))
        ->toThrow(ReglaDePosIncumplida::class, 'La devolución debe tener un valor positivo');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer-r2 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/FiadoYTopeSinDesbordeTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer-r2 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/FiadoYTopeSinDesbordeTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer-r2 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/CajaFiadoDiaCsvTest.php tests/Generador/Modulos/Pos/DevolucionReglasTest.php'`
5. Commit: `fix(pos): el fiado y el tope por medio rechazan importes negativos y no se aceptan por desborde`.

**Criterios:** los tres comandos verdes; `grep -n '\$saldo + \$total' presets/modulos/pos/src/Reglas/Fiado.php` no
devuelve nada.

## Tarea 3 — Tests de caracterización: `mixto` y rechazo de cajero por el validador

Solo test; ningún archivo de `presets/` cambia. **Sin rojo**: el comportamiento ya es el correcto (sonda: `mixto` con
total cero → «Importe inválido»); el test cierra el hueco de cobertura que señaló la crítica. Si alguna aserción
falla, el constructor no toca código: escribe `bloqueo.md` con la salida y para.

### Test de aceptación — `tests/Generador/Modulos/Pos/MixtoYRolesDeCajaTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\Pagos;
use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Hefesto\StateMachine\TransitionValidator;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('el pago mixto con total cero o negativo se rechaza', function (int $total) {
    expect(fn () => Pagos::validar('mixto', $total, null, [['medio' => 'efectivo', 'monto' => $total]]))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
})->with([
    'cero' => [0],
    'negativo' => [-100],
]);

it('el validador rechaza a un cajero en cada transición de supervisor y deja pasar a supervisor y administrador', function (string $archivo, string $accion, array $payload) {
    $maquina = Machine::fromFile(base_path(Arranque::RUTA_MODULO."/resources/statemachine/{$archivo}.machine.json"));
    $desde = $maquina->transitions[$accion]->from[0];
    $pedir = fn (string $rol) => TransitionValidator::validate($maquina, $desde, $accion, $payload, new TransitionContext([$rol], true, 'Motivo de auditoría suficiente'));

    $cajero = $pedir('cajero');
    expect($cajero->ok)->toBeFalse()
        ->and($cajero->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and($pedir('supervisor')->ok)->toBeTrue()
        ->and($pedir('administrador')->ok)->toBeTrue();
})->with([
    'cerrar con diferencia' => ['sesion-caja-pos', 'cerrar_con_diferencia', ['fuera_de_umbral' => true]],
    'recontar' => ['sesion-caja-pos', 'recontar', []],
    'anular venta' => ['venta-pos', 'anular', ['misma_sesion' => true, 'con_autorizacion' => true]],
    'autorizar devolución' => ['devolucion-pos', 'autorizar', ['con_autorizacion' => true]],
    'rechazar devolución' => ['devolucion-pos', 'rechazar', []],
]);
```

### Pasos

1. Verde: `bash $S/verificar.sh pos-reglas-endurecer-r2 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos/MixtoYRolesDeCajaTest.php'`
2. Commit: `test(pos): cubre el pago mixto sin importe y el rechazo de un cajero por el validador de transiciones`.

**Criterios:** el comando verde con 7 tests y sin «0 assertions»; `git diff --stat 59bf69e0 -- presets` solo muestra
los archivos de las Tareas 1 y 2.

## Verificación final

**Enmienda 2-dic (orden de César vía el coordinador: «nada de carga en este Xeon, todo por GitHub, solo construcción
de código»).** En el Xeon solo corren los tests del módulo, `pint` acotado y los dos escáneres estáticos. PHPStan
completo y la suite `Generador` los corre el CI del PR en GitHub Actions. Prohibido correr en local `phpstan`
completo, `pest --testsuite=Generador`, `pest` sin ruta, docker, E2E o builds.

El constructor corre, cada una con `bash $S/verificar.sh pos-reglas-endurecer-r2 final '<comando>'`, en este orden y
en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer-r2 -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Modulos/Pos`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
3. `~/bin/carga-segura pos-reglas-endurecer-r2 -- red-team-fuzzer --base 59bf69e0 .`
4. `~/bin/carga-segura pos-reglas-endurecer-r2 -- universal-pattern-detector --base 59bf69e0 --with-semgrep .`

Después, cuando GitHub Actions vuelva, el **arquitecto** (no el constructor, que nunca hace push) empuja
`feature/pos-reglas-endurecer`, abre el PR y registra el final remoto con el comando vigente del coordinador
(`gh pr checks … --watch --interval 300`, `headRefOid` = HEAD, todos los buckets `pass|skipping` y `pass` por nombre en
«Pint + Pest», «Proyecto generado (mariadb, stan + test)», «Proyecto generado (postgres, stan + test)», «Secretos
(gitleaks)», «Trivy (vulnerabilidades)» y «Política de workflows»). Ese paso no es del constructor.

## Fuera de alcance

- Rechazar montos negativos en el origen del MVP (devoluciones, abonos, compras, pagos a proveedor): su semántica
  (¿reverso?, ¿error?) no está definida en el MVP; se decide con el importador de POS-7. Aquí solo se impide el
  desborde. La crítica de Codex lo señala como superficie de abuso; respuesta: hoy no hay entrada externa (no hay
  comando ni ruta que lea un origen), así que no es explotable hasta POS-7, que lo debe cerrar antes de exponerlo.
- Límite de tamaño del JSON de origen: misma razón; lo fija el comando de importación de POS-7 (archivo del operador).
- `InformeDeOrigen::cuadra()` significa «no hay sesiones descuadradas» (`InformeDeOrigen.php:37-39`); el resto de
  las diferencias se exponen en sus propios campos. Renombrarlo cambia una API pública: fuera.
- El ancla externa de la bitácora (issue #210) y todo POS-1.
- Cambios en `packages/hefesto-php`, `core-rs`, `schemas/` o en el repo `hefesto-pos`.

## Crítica antes de sellar

agy sin sesión, 4-dic. Excepción de Brain vía dev-8e (4-dic): crítica de Codex registrada + `ARQ_CRITICA_PLAN=0`,
con el veredicto literal anexado y las objeciones incorporadas antes de sellar.

### Veredicto literal de Codex (4-dic, `codex exec -s read-only`, gpt-5.6-luna)

```text
Veredicto: hay objeciones. No modifiqué nada; `HEAD` coincide exactamente con `59bf69e0`.

Comprobaciones:

- Todas las referencias citadas existen y las líneas coinciden: [`CuadraturaDeOrigen.php`]( /home/cesar/ai-worktrees/hefesto-pos-endurecer/presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php:37), helpers `222–238`, [`Fiado.php`]( /home/cesar/ai-worktrees/hefesto-pos-endurecer/presets/modulos/pos/src/Reglas/Fiado.php:25), [`TopePorMedio.php`]( /home/cesar/ai-worktrees/hefesto-pos-endurecer/presets/modulos/pos/src/Reglas/TopePorMedio.php:25), `Pagos.php:41`, y los rangos de tests indicados.
- Los tests de Tarea 2 fallan hoy por aserción en los casos nuevos; los casos de “sin cliente” y reembolso no positivo pasan hoy intencionadamente. Los tests existentes afectados permanecen verdes con el orden propuesto.
- La Tarea 1 falla por aserción, no por sintaxis/arranque, pero el diagnóstico cuantitativo es incorrecto: con el fixture real hay cinco casos sin excepción y cinco con `TypeError`, no seis/cuatro. `abonos` acaba en `TypeError` durante el recálculo de sesión.
- La cobertura de Tarea 1 no aísla todas las acumulaciones: el caso de devolución en efectivo aborta antes en la línea 37, y ningún caso ejercita específicamente las líneas 71, 72 o 80. La implementación podría dejar alguna de esas rutas sin proteger y los tests seguirían pasando.
- El test de roles de Tarea 3 no demuestra que el supervisor “deja pasar”: usando `payload=[]`, el supervisor obtiene `guard_failed` en `cerrar_con_diferencia`, `anular` y `autorizar`. Solo se comprueba que no obtiene `role_denied`; debe usar payloads válidos y afirmar `ok === true`.
- El plan deja fuera riesgos de integridad relevantes: montos negativos dentro del JSON importado y ausencia de límite de tamaño del JSON. Son exclusiones explícitas, pero siguen siendo superficies de abuso.
- Los escáneres finales no fijan `--base 59bf69e0`; por defecto comparan contra `origin/develop`/`origin/main`, incluyendo cambios previos de la rama. Deben fijar la base si pretenden validar solo este plan.
- `pint --test` es correcto como chequeo CI, pero no sustituye la obligación del repo de ejecutar `vendor/bin/pint --dirty --format agent` después de modificar PHP.

La corrida local de los tests existentes no produjo fallos, aunque Pest emitió advertencias porque el entorno de solo lectura no permite escribir su caché.

CRITICA: OBJECIONES
```

### Cómo se incorporó (antes de sellar)

- Diagnóstico sin conteo de desenlaces (el reparto TypeError / sin excepción no importa: ninguno es `OrigenInvalido`).
- Tarea 1: un caso aislado por acumulación, incluidos `:71`, `:72`, `:80` y `:82`; los cuatro nuevos comprobados con
  sonda (sin excepción hoy, saldo `float`). `devuelto en efectivo` usa ventas distintas (`v8`, `v9`), así que `:37`
  no desborda: la objeción de que aborta en `:37` no aplica.
- Tarea 3: payloads válidos por guard; supervisor y administrador deben dar `ok === true` (sonda: los diez `ok`).
- Escáneres con `--base 59bf69e0`; `pint --dirty --format agent` tras cada cambio PHP.
- Montos negativos y tamaño del JSON: respuesta en «Fuera de alcance» (sin entrada externa hasta POS-7).

PLAN_LISTO
