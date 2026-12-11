## Datos de cliente: no

> Copia para la crítica post hoc con Gemini (3-dic). El plan sellado de `pos-reglas-r3` no se toca. Los datos son de prueba e inventados: el fixture usa «Cliente de demostración» y RUT 11.111.111-1.

# Plan: POS del núcleo, carril `pos-reglas` (lo que no depende de §1.0)

Spec: `docs/superpowers/specs/2026-12-01-modulo-pos-design.md` de la rama `feature/cotizaciones-pos-spec` @ `177d8be5` (antes 5b46e4be; §5 con `emitEvent: null` en `emitir` y `anular`)
(§4 reglas, §5 máquinas, §8 importador, §10 bitácora). Entidad Hefesto. Base `origin/develop` a62d497a.
Rama `feature/pos-reglas`, worktree `~/ai-worktrees/hefesto-pos-reglas`. Arquitecto: dev-30. La spec es de dev-f7.

## Diagnóstico

- §1.0 (piezas comunes) no está en develop: `presets/modulos/` no existe en `origin/develop`. `comun` está sellado y en
  construcción en otra rama (dev-a3), sin congelar; `caja`, `documentos`, `clientes` e `inventario` vienen después.
  Por eso este carril **no** crea tablas, modelos, ejecutor ni operaciones (eso es POS-1 y siguientes, que usan
  `PerteneceATenant`, `Dinero`, `SesionCaja`, etc.). Aquí va solo código puro, sin base de datos ni Eloquent.
- La aritmética ya existe y es la única permitida: `packages/hefesto-php/src/Chile/Checkout.php`
  (`lineTotal(int $unitPrice, int $quantityMilli): int` half-up exacto, `saleTotals`, `checkPayments`,
  `changeDue(int $total, int $received): int`, `portion(int $amount, int $partMilli, int $wholeMilli): int` half-up).
  Lanza `Hefesto\Core\NucleoException` con `NucleoError`. **Este carril no implementa redondeo propio**: toda
  multiplicación o proporción de dinero pasa por `Checkout`. El desglose de IVA no se toca aquí (es de
  `CalculadoraDeTotales`, pieza `documentos`).
- Bug de origen que motiva la urgencia: hasta el 14-nov `hefesto-pos/lib/pos.ts:188` calculaba
  `subtotal:Math.round(q*p.price)` en coma flotante (0,350 × 1290 = 451,5 → 451; lo exacto es 452). La rama canónica
  del MVP es `origin/main` (81d6749), que ya usa `lib/money.ts` (`lineTotal` en milésimas enteras, PR #3); la forma del
  estado (`State`, `pos.ts:2-170`) no cambió. Las ventas guardadas **antes** de ese arreglo conservan su subtotal de
  origen: por eso la Tarea 6 las cuenta sin corregirlas. `lineRefund` y el costo promedio del MVP los pasa a enteros
  otra sesión (dev-86): **no se toca el repo hefesto-pos**.
- Prorrateo de origen: `lib/advanced.ts:10` (`lineRefund`), tope por medio y cantidad pendiente en `advanced.ts:27`.
- Esperado de caja de origen: `lib/pos.ts:176`; saldo de fiado `pos.ts:175`; saldo de proveedor `advanced.ts:6`;
  `tenders()` de respaldo `advanced.ts:3`; `upgrade()` `advanced.ts:2`. Tipos del estado: `pos.ts:2-170`.
- Eventos: `documento.emitido` y `documento.anulado` los publica **solo** la pieza `documentos` por `com_outbox`; las
  máquinas del POS llevan `emitEvent: null` en `emitir` y `anular` para no emitir dos veces el mismo hecho (decisión de
  dev-f7 en la spec, 1-dic noche). `caja.cerrada` se mantiene en la máquina de sesión.
- Máquinas: formato `hefesto.statemachine/v1` (`schemas/statemachine/statemachine.schema.json`); el validador PHP es
  `Hefesto\StateMachine\Machine::fromFile(string $path): self` (lanza `InvalidMachine`), con `->transitions`
  (`array<string, Transition>`, cada una con `from`, `to`, `guard`, `allowedRoles`, `auditReasonRequired`, `emitEvent`).
- La app raíz no depende de `hefesto/php` (`PaqueteDelNucleoNoViajaTest`). El molde de módulo es el de
  `origin/feature/req-nucleo` (`tests/Generador/Modulos/Requerimientos/Arranque.php`): `addPsr4` en runtime.
  PHPStan raíz analiza `presets` a nivel 8 y no ve `Hefesto\Chile|Core|StateMachine` (`phpstan.neon`, bloque `paths`).
  El plan `nucleo-comun` (otra rama) resuelve lo mismo agregando `scanDirectories: [packages/hefesto-php/src]`
  dentro de un bloque `# >>> sólo-en-el-scaffold … # <<< sólo-en-el-scaffold`; aquí se usa el mismo mecanismo, acotado
  a `Chile` y `Core` (ver Tarea 1). Al fusionar con `comun` la lista se une; es un conflicto trivial.
- RUT: `Hefesto\Chile\Rut::parse(string): self` lanza `NucleoException` si el RUT no es válido.

**Decisiones de la spec §14 que este carril aplica (César las aprobó el 1-dic con su recomendación; lo comunicó el
coordinador dev-8a):** D4 (el modelo no fija número de cajas), D7 (`pos.autoautorizacion=false`), umbrales por
omisión de §3.1 (descuento 1000 bps, diferencia 1000, devolución 20000, retiro 0), D10 (el RUT inválido se cuenta y
nunca se muestra). El README las lista en la sección «Decisiones aplicadas».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones puras de validación y cálculo sobre enteros y un
  lector de JSON; no hay 3 casos concretos de variación ni acoplamiento probado que justifique una jerarquía.

## Global

- Namespace `Hefesto\Modulos\Pos\`, carpeta `presets/modulos/pos/`. Tests en `tests/Generador/Modulos/Pos/`
  (namespace `Tests\Generador\Modulos\Pos` para las clases de soporte).
- Todo `final`, `declare(strict_types=1)`, PHP ^8.4. Dinero en `int` CLP y cantidades en `int` milésimas. Cuando
  `comun` entre a develop, POS-1 envuelve estos enteros en `Dinero`/`Cantidad`; aquí no se definen esos tipos.
- Mensajes de error en español, exactos como en este plan (los tests comparan el texto).
- `Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida`: `final class … extends \DomainException`.
- Prohibido: tablas, migraciones, modelos, rutas, controladores, pantallas; `float` en cálculo de dinero (solo se
  admite leer un `float` del JSON de origen y convertirlo con `(int) round($x * 1000)` para cantidades);
  tocar `packages/`, `core-rs/`, otros módulos o el repo `hefesto-pos`.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`. Pint en verde.
- Commits en español, uno por tarea, `git commit --only -- <rutas>`, sin atribución a IA.
- Carga: todo lo pesado va por `~/bin/carga-segura` (ya está en los comandos). **No definir ni subir
  `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable `CARGA_*`.** Nada de docker. Nunca `pkill -f`.
- Si falta `vendor/`: `~/bin/carga-segura pos-reglas-r3 -- composer install --no-interaction --no-progress` antes de la Tarea 1 (no
  cuenta como tarea). No copiar `vendor/` de otro worktree.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los tests de cada tarea son **copia literal** de este
  plan; no se renombran ni se cambian valores.
- No editar nada bajo `~/.claude`, `~/.config-claude` ni el estado del arquitecto.
- **Enmienda de seguridad del entorno (regla del coordinador para todo plan sellado, 1-dic, tras un incidente):**
  - prohibido usar `docker`, `podman`, `docker inspect`, `docker exec` o cualquier inspección de contenedores, y
    prohibido inspeccionar procesos ajenos (`ps e`, `/proc/<pid>/environ`, `/proc/<pid>/cmdline` de otros procesos);
  - prohibido leer el entorno o las credenciales de otros: `.env` de cualquier repo, `~/.config/*` con claves,
    `auth.json`, `*.key`, `env`/`printenv` volcados a archivos o logs;
  - prohibido editar `verificacion.txt` a mano: solo lo escribe `bash $S/verificar.sh`;
  - **motor de pruebas fijo:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), exactamente como
    en los comandos de este plan. Ninguna tarea necesita MariaDB, Postgres, Redis ni otro servicio. Si algo parece
    exigirlos, se detiene y se escribe `.superpowers/minimax/pos-reglas-r3/bloqueo.md` con el error literal; no se busca
    una base, un contenedor ni una credencial alternativa.
- Toda propiedad, parámetro o retorno `array` lleva su forma en PHPDoc (`@var list<int>`, `@param list<array{…}>`,
  `@return array<string, int>`…), con las formas que este plan da entre paréntesis: PHPStan nivel 8 lo exige.

## Tarea 1 — Esqueleto del módulo, roles y máquinas

**Archivos:**
- `presets/modulos/pos/README.md`: qué trae este carril (reglas puras, máquinas, bitácora encadenada, lector del
  estado del MVP), qué **no** trae todavía (tablas, ejecutor, operaciones, terminal, boleta), dependencia de
  `hefesto/php`, y la sección «Decisiones aplicadas» con las cuatro decisiones del Diagnóstico.
- `presets/modulos/pos/config/pos.php`:
```php
return [
    'autoautorizacion' => false,
    'umbrales' => [
        'descuento_bps' => 1000,
        'diferencia' => 1000,
        'devolucion' => 20000,
        'retiro' => 0,
    ],
    'espera_maximo_por_caja' => 50,
    'lineas_maximo' => 1000,
];
```
  El archivo **no** llama a `env()`: larastan lo prohíbe fuera de `config/` de la app
  (`noEnvCallsOutsideOfConfig`) y `LosConfigDeLosPresetsEstanEnLaPlantillaTest` exigiría la clave en `.env.example`.
  El comercio de una sola persona cambia `autoautorizacion` en su config publicada.
- `presets/modulos/pos/src/PosServiceProvider.php`: `register()` hace `mergeConfigFrom(__DIR__.'/../config/pos.php', 'pos')`
  y lanza `\LogicException('pos necesita hefesto/php')` si `! class_exists(\Hefesto\Chile\Checkout::class)`.
- `presets/modulos/pos/src/Enums/RolCaja.php`: `enum RolCaja: string { Cajero='cajero'; Supervisor='supervisor'; Administrador='administrador' }`
  con `nivel(): int` (1, 2, 3), `alMenos(self $otro): bool` e `inferior(): ?self` (Cajero → null).
- `presets/modulos/pos/src/Excepciones/ReglaDePosIncumplida.php`.
- `presets/modulos/pos/resources/statemachine/sesion-caja-pos.machine.json`:
```json
{
  "format": "hefesto.statemachine/v1",
  "machine": "SesionCajaPos",
  "field": "estado",
  "initial": "abierta",
  "states": ["abierta", "en_cierre", "cerrada"],
  "final": ["cerrada"],
  "transitions": [
    { "name": "solicitar_cierre", "from": ["abierta"], "to": "en_cierre", "allowedRoles": ["cajero", "supervisor", "administrador"] },
    { "name": "cerrar", "from": ["en_cierre"], "to": "cerrada", "guard": [{ "field": "fuera_de_umbral", "op": "eq", "value": false }], "allowedRoles": ["cajero", "supervisor", "administrador"], "emitEvent": "caja.cerrada" },
    { "name": "cerrar_con_diferencia", "from": ["en_cierre"], "to": "cerrada", "guard": [{ "field": "fuera_de_umbral", "op": "eq", "value": true }], "allowedRoles": ["supervisor", "administrador"], "auditReasonRequired": true, "emitEvent": "caja.cerrada" },
    { "name": "recontar", "from": ["en_cierre"], "to": "abierta", "allowedRoles": ["supervisor", "administrador"], "auditReasonRequired": true }
  ]
}
```
- `presets/modulos/pos/resources/statemachine/venta-pos.machine.json`:
```json
{
  "format": "hefesto.statemachine/v1",
  "machine": "VentaPos",
  "field": "estado",
  "initial": "borrador",
  "states": ["borrador", "emitida", "devuelta_parcial", "devuelta", "anulada"],
  "final": ["anulada", "devuelta"],
  "transitions": [
    { "name": "emitir", "from": ["borrador"], "to": "emitida", "guard": [{ "field": "total", "op": "gt", "value": 0 }], "allowedRoles": ["cajero", "supervisor", "administrador"], "emitEvent": null },
    { "name": "anular", "from": ["emitida"], "to": "anulada", "guard": [{ "field": "misma_sesion", "op": "eq", "value": true }, { "field": "con_autorizacion", "op": "eq", "value": true }], "allowedRoles": ["supervisor", "administrador"], "auditReasonRequired": true, "emitEvent": null },
    { "name": "devolver_parcial", "from": ["emitida", "devuelta_parcial"], "to": "devuelta_parcial", "guard": [{ "field": "queda_pendiente", "op": "eq", "value": true }], "allowedRoles": ["cajero", "supervisor", "administrador"] },
    { "name": "devolver_total", "from": ["emitida", "devuelta_parcial"], "to": "devuelta", "guard": [{ "field": "queda_pendiente", "op": "eq", "value": false }], "allowedRoles": ["cajero", "supervisor", "administrador"] }
  ]
}
```
- `presets/modulos/pos/resources/statemachine/devolucion-pos.machine.json`:
```json
{
  "format": "hefesto.statemachine/v1",
  "machine": "DevolucionPos",
  "field": "estado",
  "initial": "borrador",
  "states": ["borrador", "pendiente_autorizacion", "emitida", "rechazada"],
  "final": ["emitida", "rechazada"],
  "transitions": [
    { "name": "emitir", "from": ["borrador"], "to": "emitida", "guard": [{ "field": "sobre_umbral", "op": "eq", "value": false }], "allowedRoles": ["cajero", "supervisor", "administrador"], "auditReasonRequired": true },
    { "name": "solicitar_autorizacion", "from": ["borrador"], "to": "pendiente_autorizacion", "guard": [{ "field": "sobre_umbral", "op": "eq", "value": true }], "allowedRoles": ["cajero", "supervisor", "administrador"], "auditReasonRequired": true },
    { "name": "autorizar", "from": ["pendiente_autorizacion"], "to": "emitida", "guard": [{ "field": "con_autorizacion", "op": "eq", "value": true }], "allowedRoles": ["supervisor", "administrador"] },
    { "name": "rechazar", "from": ["pendiente_autorizacion"], "to": "rechazada", "allowedRoles": ["supervisor", "administrador"], "auditReasonRequired": true }
  ]
}
```
- `tests/Generador/Modulos/Pos/Arranque.php` (`final class Arranque`, namespace `Tests\Generador\Modulos\Pos`):
  - `public const RUTA_MODULO = 'presets/modulos/pos';`
  - `registrarAutoload(): void` (una sola vez): con `require base_path('vendor/autoload.php')` obtiene el `ClassLoader`
    y hace `addPsr4` de `Hefesto\Modulos\Pos\` → `presets/modulos/pos/src/` y de `Hefesto\Chile\`, `Hefesto\Core\`,
    `Hefesto\Crypto\`, `Hefesto\StateMachine\` → `packages/hefesto-php/src/{Chile,Core,Crypto,StateMachine}/`;
  - `preparar(): void`: `registrarAutoload()` y `app()->register(\Hefesto\Modulos\Pos\PosServiceProvider::class)`.
    Sin migraciones ni transacción (este carril no tiene tablas).
- `phpstan.neon` raíz: agregar, dentro de `parameters:` y **entre marcas** `# >>> sólo-en-el-scaffold (tools/quitar-lo-del-generador.php lo quita del proyecto generado)`
  y `# <<< sólo-en-el-scaffold`, la clave `scanDirectories:` con dos elementos: `packages/hefesto-php/src/Chile` y
  `packages/hefesto-php/src/Core` (lo único que usa `src/` del módulo). **No** escanear `packages/hefesto-php/src`
  entero: haría existir `Hefesto\Declarativo\*` y el `ignoreErrors` de `tools/motor-declarativo/runtime-php.php`
  quedaría sin uso, lo que PHPStan reporta como error. Si un
  test del generador (p. ej. `GeneradorNoLlevaPresetsAPhpstanTest`) exige algo sobre ese bloque, se respeta el test.
- `CHANGELOG.md`: una entrada en la sección sin publicar, con el formato que ya usa el archivo.

### Test de aceptación — `tests/Generador/Modulos/Pos/MaquinasPosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\StateMachine\Machine;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function maquinaPos(string $nombre): Machine
{
    return Machine::fromFile(base_path(Arranque::RUTA_MODULO."/resources/statemachine/{$nombre}.machine.json"));
}

it('las tres maquinas validan y suman doce transiciones', function () {
    $nombres = [];
    foreach (['sesion-caja-pos' => 'SesionCajaPos', 'venta-pos' => 'VentaPos', 'devolucion-pos' => 'DevolucionPos'] as $archivo => $maquina) {
        $m = maquinaPos($archivo);
        expect($m->machine)->toBe($maquina)->and($m->field)->toBe('estado');
        foreach (array_keys($m->transitions) as $t) {
            $nombres[] = "{$archivo}.{$t}";
        }
    }

    expect($nombres)->toHaveCount(12);
    expect(glob(base_path(Arranque::RUTA_MODULO.'/resources/statemachine/*.machine.json')))->toHaveCount(3);
});

it('toda transicion declara roles de caja validos', function () {
    $validos = array_map(fn (RolCaja $r) => $r->value, RolCaja::cases());
    foreach (['sesion-caja-pos', 'venta-pos', 'devolucion-pos'] as $archivo) {
        foreach (maquinaPos($archivo)->transitions as $t) {
            expect($t->allowedRoles)->not->toBeEmpty();
            expect(array_diff($t->allowedRoles, $validos))->toBe([]);
        }
    }
});

it('lo que exige supervisor no lo puede hacer un cajero', function () {
    $sesion = maquinaPos('sesion-caja-pos');
    $venta = maquinaPos('venta-pos');
    $devolucion = maquinaPos('devolucion-pos');

    foreach ([$sesion->transitions['cerrar_con_diferencia'], $sesion->transitions['recontar'], $venta->transitions['anular'],
        $devolucion->transitions['autorizar'], $devolucion->transitions['rechazar']] as $t) {
        expect($t->allowedRoles)->toBe(['supervisor', 'administrador']);
    }
    expect($sesion->transitions['cerrar_con_diferencia']->auditReasonRequired)->toBeTrue()
        ->and($venta->transitions['anular']->auditReasonRequired)->toBeTrue()
        ->and($venta->transitions['anular']->guard)->toHaveCount(2);
});

it('los estados finales y los eventos son los de la spec; documento.emitido lo publica solo documentos', function () {
    expect(maquinaPos('sesion-caja-pos')->final)->toBe(['cerrada'])
        ->and(maquinaPos('venta-pos')->final)->toBe(['anulada', 'devuelta'])
        ->and(maquinaPos('devolucion-pos')->final)->toBe(['emitida', 'rechazada'])
        ->and(maquinaPos('venta-pos')->transitions['emitir']->emitEvent)->toBeNull()
        ->and(maquinaPos('venta-pos')->transitions['anular']->emitEvent)->toBeNull()
        ->and(maquinaPos('sesion-caja-pos')->transitions['cerrar']->emitEvent)->toBe('caja.cerrada')
        ->and(maquinaPos('venta-pos')->transitions['devolver_parcial']->from)->toBe(['emitida', 'devuelta_parcial']);
});

it('los roles de caja se ordenan cajero, supervisor, administrador', function () {
    expect(RolCaja::Cajero->inferior())->toBeNull()
        ->and(RolCaja::Supervisor->inferior())->toBe(RolCaja::Cajero)
        ->and(RolCaja::Administrador->inferior())->toBe(RolCaja::Supervisor)
        ->and(RolCaja::Supervisor->alMenos(RolCaja::Cajero))->toBeTrue()
        ->and(RolCaja::Supervisor->alMenos(RolCaja::Supervisor))->toBeTrue()
        ->and(RolCaja::Cajero->alMenos(RolCaja::Supervisor))->toBeFalse();
});

it('la configuracion trae los umbrales por omision y la autoautorizacion apagada', function () {
    expect(config('pos.umbrales'))->toBe(['descuento_bps' => 1000, 'diferencia' => 1000, 'devolucion' => 20000, 'retiro' => 0])
        ->and(config('pos.autoautorizacion'))->toBeFalse()
        ->and(config('pos.espera_maximo_por_caja'))->toBe(50);
});
```

### Pasos

1. Rojo: **no se corre en r2** (el código ya está commiteado; ver «Por qué r2»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/MaquinasPosTest.php'`
4. Commit: `feat(pos): esqueleto del módulo, roles de caja y las tres máquinas de estado`.

**Criterios:** los 6 tests en verde; los JSON son los de este plan sin cambios.

## Tarea 2 — Totales, descuento y pagos de la venta (R-TOT, R-DES, R-PAG)

**Archivos (todos en `presets/modulos/pos/src/Reglas/`):**
- `Cantidades.php`: `public static function aMilesimas(string $decimal): int`. Acepta solo `/^\d{1,5}(\.\d{1,3})?\z/` (con `\z`, para que un salto de línea final no pase);
  el resultado debe ser > 0 y ≤ 99 999 000; si no, `ReglaDePosIncumplida('Cantidad inválida')`. Conversión con
  aritmética de cadenas y enteros, sin `float`. `public static function validar(int $milesimas): void` (mismo rango y mensaje).
- `ResumenDeVenta.php`: `final readonly class` con `public array $totalesDeLinea` (`list<int>`), `public int $subtotal`,
  `public int $descuento`, `public int $total`.
- `TotalesDeVenta.php`: `public static function calcular(array $lineas, int $descuento, int $lineasMaximo = 1000): ResumenDeVenta`.
  `$lineas` es `list<array{articulo: string, precio: int, cantidad_milesimas: int}>`. Orden de comprobaciones y mensajes:
  1. lista vacía → `El carrito está vacío`; más de `$lineasMaximo` → `Demasiadas líneas`;
  2. artículo repetido → `Línea duplicada`;
  3. cantidad fuera de rango → `Cantidad inválida` (`Cantidades::validar`); `precio < 0` → `Importe inválido`;
  4. total de línea = `Checkout::lineTotal($precio, $cantidad_milesimas)`;
  5. `descuento < 0` → `Importe inválido`; `descuento > subtotal` → `El descuento supera el subtotal`;
  6. `total = subtotal − descuento`; `total ≤ 0` → `El total debe ser mayor que cero`.
- `Descuento.php`: `public static function requiereAutorizacion(int $descuento, int $subtotal, int $umbralBps): bool`
  = `$descuento > 0 && $descuento * 10000 > $subtotal * $umbralBps`.
- `ResumenDePago.php`: `final readonly class` con `public string $metodo`, `public array $pagos`
  (`list<array{medio: string, monto: int, referencia: ?string}>`), `public int $recibido`, `public int $vuelto`.
- `Pagos.php`: `public static function validar(string $metodo, int $total, ?int $recibido, array $pagos = []): ResumenDePago`.
  `$pagos` es `list<array{medio: string, monto: int, referencia?: ?string}>`. Reglas y mensajes:
  - método fuera de `efectivo|tarjeta_externa|transferencia|credito_cliente|mixto` → `Medio de pago inválido`;
  - **efectivo:** `$recibido` null o `< $total` → `Pago insuficiente`; `vuelto = Checkout::changeDue($total, $recibido)`;
    pagos = `[[efectivo, $total, null]]`;
  - **credito_cliente:** `recibido = total`, vuelto 0, pagos = `[[credito_cliente, $total, null]]` (la referencia la pone la operación);
  - **tarjeta_externa / transferencia:** exactamente un pago en `$pagos`, con ese medio y `monto === total`
    (si no, `La suma de los pagos debe ser igual al total`); referencia obligatoria (regla de referencia abajo);
    `recibido = total`, vuelto 0;
  - **mixto:** lista vacía o medios repetidos → `Medios de pago duplicados o vacíos`; un medio fuera de
    `efectivo|tarjeta_externa|transferencia` → `Medio combinado inválido`; `monto ≤ 0` → `Importe inválido`;
    suma ≠ total → `La suma de los pagos debe ser igual al total` (con `Checkout::checkPayments`, traduciendo
    `NucleoException`); tarjeta y transferencia exigen referencia; `recibido = total`, vuelto 0;
  - **regla de referencia** (tarjeta y transferencia), en este orden: se quitan espacios y guiones; si queda una
    cadena de 13 a 19 dígitos que pasa Luhn → `No ingrese el número de la tarjeta`; ausente o vacía →
    `Falta la referencia del pago`; si no cumple `/^[A-Za-z0-9]{4,12}\z/` → `Referencia inválida`. Se guarda la
    referencia ya normalizada (sin espacios ni guiones). El efectivo guarda referencia `null` siempre.

### Test de aceptación — `tests/Generador/Modulos/Pos/TotalesYPagosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\Cantidades;
use Hefesto\Modulos\Pos\Reglas\Descuento;
use Hefesto\Modulos\Pos\Reglas\Pagos;
use Hefesto\Modulos\Pos\Reglas\TotalesDeVenta;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function lineaPos(string $articulo, int $precio, int $milesimas): array
{
    return ['articulo' => $articulo, 'precio' => $precio, 'cantidad_milesimas' => $milesimas];
}

it('R-TOT: 0,125 por 1590 es 199 y 0,350 por 1290 es 452, no 451', function () {
    expect(TotalesDeVenta::calcular([lineaPos('arroz', 1590, 125)], 0)->total)->toBe(199)
        ->and(TotalesDeVenta::calcular([lineaPos('azucar', 1290, 350)], 0)->total)->toBe(452);
});

it('R-TOT: arroz 2 y aceite 1 con descuento 170 dan 5500', function () {
    $r = TotalesDeVenta::calcular([lineaPos('arroz', 1590, 2000), lineaPos('aceite', 2490, 1000)], 170);

    expect($r->totalesDeLinea)->toBe([3180, 2490])
        ->and($r->subtotal)->toBe(5670)
        ->and($r->descuento)->toBe(170)
        ->and($r->total)->toBe(5500);
});

it('R-TOT: rechaza con el mensaje de la regla', function (array $lineas, int $descuento, string $mensaje) {
    expect(fn () => TotalesDeVenta::calcular($lineas, $descuento))->toThrow(ReglaDePosIncumplida::class, $mensaje);
})->with([
    'total cero' => [[lineaPos('arroz', 1590, 2000), lineaPos('aceite', 2490, 1000)], 5670, 'El total debe ser mayor que cero'],
    'descuento mayor' => [[lineaPos('arroz', 1590, 2000)], 6000, 'El descuento supera el subtotal'],
    'descuento negativo' => [[lineaPos('arroz', 1590, 2000)], -1, 'Importe inválido'],
    'linea duplicada' => [[lineaPos('arroz', 1590, 1000), lineaPos('arroz', 1590, 1000)], 0, 'Línea duplicada'],
    'carrito vacio' => [[], 0, 'El carrito está vacío'],
    'cantidad cero' => [[lineaPos('arroz', 1590, 0)], 0, 'Cantidad inválida'],
    'cantidad sobre el maximo' => [[lineaPos('arroz', 1590, 99_999_001)], 0, 'Cantidad inválida'],
    'precio negativo' => [[lineaPos('arroz', -1, 1000)], 0, 'Importe inválido'],
]);

it('R-TOT: mas de 1000 lineas se rechaza', function () {
    $lineas = array_map(fn (int $i) => lineaPos("a{$i}", 1, 1000), range(1, 1001));

    expect(fn () => TotalesDeVenta::calcular($lineas, 0))->toThrow(ReglaDePosIncumplida::class, 'Demasiadas líneas');
    expect(TotalesDeVenta::calcular(array_slice($lineas, 0, 1000), 0)->total)->toBe(1000);
});

it('las cantidades entran como texto con hasta tres decimales', function () {
    expect(Cantidades::aMilesimas('0.125'))->toBe(125)
        ->and(Cantidades::aMilesimas('2'))->toBe(2000)
        ->and(Cantidades::aMilesimas('1.5'))->toBe(1500)
        ->and(Cantidades::aMilesimas('99999'))->toBe(99_999_000);

    foreach (['0.1255', '100000', '0', '0.000', '-1', '1,5', '', 'abc', '1e3', ' 1', "1\n"] as $mala) {
        expect(fn () => Cantidades::aMilesimas($mala))->toThrow(ReglaDePosIncumplida::class, 'Cantidad inválida');
    }
});

it('R-DES: 567 lo aplica el cajero y 568 exige supervisor', function () {
    expect(Descuento::requiereAutorizacion(567, 5670, 1000))->toBeFalse()
        ->and(Descuento::requiereAutorizacion(568, 5670, 1000))->toBeTrue()
        ->and(Descuento::requiereAutorizacion(1, 5670, 0))->toBeTrue()
        ->and(Descuento::requiereAutorizacion(0, 5670, 0))->toBeFalse();
});

it('R-PAG: efectivo entrega vuelto y rechaza el pago insuficiente', function () {
    $r = Pagos::validar('efectivo', 5500, 6000);

    expect($r->vuelto)->toBe(500)
        ->and($r->recibido)->toBe(6000)
        ->and($r->pagos)->toBe([['medio' => 'efectivo', 'monto' => 5500, 'referencia' => null]]);
    expect(fn () => Pagos::validar('efectivo', 5500, 5000))->toThrow(ReglaDePosIncumplida::class, 'Pago insuficiente');
    expect(fn () => Pagos::validar('efectivo', 5500, null))->toThrow(ReglaDePosIncumplida::class, 'Pago insuficiente');
});

it('R-PAG: el mixto exige suma exacta, medios distintos y sin fiado', function () {
    $ok = Pagos::validar('mixto', 5500, null, [
        ['medio' => 'efectivo', 'monto' => 2000],
        ['medio' => 'tarjeta_externa', 'monto' => 3500, 'referencia' => 'AUT123'],
    ]);
    expect($ok->vuelto)->toBe(0)->and($ok->recibido)->toBe(5500)->and($ok->pagos)->toBe([
        ['medio' => 'efectivo', 'monto' => 2000, 'referencia' => null],
        ['medio' => 'tarjeta_externa', 'monto' => 3500, 'referencia' => 'AUT123'],
    ]);

    expect(fn () => Pagos::validar('mixto', 5500, null, [['medio' => 'efectivo', 'monto' => 2000], ['medio' => 'tarjeta_externa', 'monto' => 3000, 'referencia' => 'AUT123']]))
        ->toThrow(ReglaDePosIncumplida::class, 'La suma de los pagos debe ser igual al total');
    expect(fn () => Pagos::validar('mixto', 5500, null, [['medio' => 'efectivo', 'monto' => 2000], ['medio' => 'efectivo', 'monto' => 3500]]))
        ->toThrow(ReglaDePosIncumplida::class, 'Medios de pago duplicados o vacíos');
    expect(fn () => Pagos::validar('mixto', 5500, null, []))
        ->toThrow(ReglaDePosIncumplida::class, 'Medios de pago duplicados o vacíos');
    expect(fn () => Pagos::validar('mixto', 5500, null, [['medio' => 'efectivo', 'monto' => 2000], ['medio' => 'credito_cliente', 'monto' => 3500]]))
        ->toThrow(ReglaDePosIncumplida::class, 'Medio combinado inválido');
    expect(fn () => Pagos::validar('mixto', 5500, null, [['medio' => 'efectivo', 'monto' => 0], ['medio' => 'transferencia', 'monto' => 5500, 'referencia' => 'TRX0001']]))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('R-PAG: la referencia de tarjeta nunca es el numero de la tarjeta', function (string $referencia) {
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, [['medio' => 'tarjeta_externa', 'monto' => 1590, 'referencia' => $referencia]]))
        ->toThrow(ReglaDePosIncumplida::class, 'No ingrese el número de la tarjeta');
})->with(['4111111111111111', '4111 1111 1111 1111', '4111-1111-1111-1111', '5500005555555559']);

it('R-PAG: tarjeta y transferencia exigen referencia de 4 a 12 alfanumericos', function () {
    $pago = fn (?string $ref) => [['medio' => 'tarjeta_externa', 'monto' => 1590, 'referencia' => $ref]];

    expect(Pagos::validar('tarjeta_externa', 1590, null, $pago('AUT123'))->pagos[0]['referencia'])->toBe('AUT123')
        ->and(Pagos::validar('tarjeta_externa', 1590, null, $pago('AUT-12 3'))->pagos[0]['referencia'])->toBe('AUT123');
    expect(Pagos::validar('transferencia', 1590, null, [['medio' => 'transferencia', 'monto' => 1590, 'referencia' => 'TRX0001']])->recibido)->toBe(1590);
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, $pago(null)))->toThrow(ReglaDePosIncumplida::class, 'Falta la referencia del pago');
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, $pago('')))->toThrow(ReglaDePosIncumplida::class, 'Falta la referencia del pago');
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, $pago('A1')))->toThrow(ReglaDePosIncumplida::class, 'Referencia inválida');
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, $pago('1234567890123')))->toThrow(ReglaDePosIncumplida::class, 'Referencia inválida');
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, [['medio' => 'tarjeta_externa', 'monto' => 1000, 'referencia' => 'AUT123']]))
        ->toThrow(ReglaDePosIncumplida::class, 'La suma de los pagos debe ser igual al total');
    expect(fn () => Pagos::validar('tarjeta_externa', 1590, null, []))
        ->toThrow(ReglaDePosIncumplida::class, 'La suma de los pagos debe ser igual al total');
});

it('R-PAG: el fiado no lleva vuelto y un medio desconocido se rechaza', function () {
    $r = Pagos::validar('credito_cliente', 4000, null);

    expect($r->pagos)->toBe([['medio' => 'credito_cliente', 'monto' => 4000, 'referencia' => null]])
        ->and($r->vuelto)->toBe(0)->and($r->recibido)->toBe(4000);
    expect(fn () => Pagos::validar('cheque', 4000, 4000))->toThrow(ReglaDePosIncumplida::class, 'Medio de pago inválido');
});
```

### Pasos

1. Rojo: **no se corre en r2** (el código ya está commiteado; ver «Por qué r2»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/TotalesYPagosTest.php'`
4. Commit: `feat(pos): totales exactos por línea, umbral de descuento y validación de pagos`.

**Criterios:** tests en verde; `grep -rnE 'round\(|floor\(|ceil\(|\(float\)|floatval' presets/modulos/pos/src/Reglas` no devuelve nada.

## Tarea 3 — Prorrateo de devoluciones y tope por medio (R-DEV)

**Archivos (`presets/modulos/pos/src/Reglas/`):**
- `ProrrateoDeDevolucion.php`:
  - `public static function presupuestos(array $totalesDeLinea, int $total): array` (`list<int>` → `list<int>`).
    `subtotal = Σ líneas`; exige líneas ≥ 0, `subtotal > 0` y `0 < total ≤ subtotal` (si no, `Importe inválido`).
    Con `acum_i` = suma de las líneas hasta la i inclusive:
    `presupuesto_i = Checkout::portion($total, acum_i, $subtotal) − Checkout::portion($total, acum_{i−1}, $subtotal)`.
    La suma de los presupuestos es exactamente `$total`.
  - `public static function reembolso(int $presupuesto, int $cantidadLinea, int $yaDevuelto, int $aDevolver): int`
    (cantidades en milésimas). `aDevolver ≤ 0` → `Cantidad inválida`; `yaDevuelto + aDevolver > cantidadLinea` →
    `Cantidad mayor que la pendiente`. Resultado:
    `Checkout::portion($presupuesto, $yaDevuelto + $aDevolver, $cantidadLinea) − Checkout::portion($presupuesto, $yaDevuelto, $cantidadLinea)`.
- `TopePorMedio.php`: `public static function comprobar(int $reembolso, int $pagadoConElMedio, int $devueltoConElMedio, ?int $saldoDelCliente = null): void`.
  `reembolso ≤ 0` → `La devolución debe tener un valor positivo`; `reembolso > pagado − devuelto` →
  `El reembolso supera lo pagado con ese medio`; si `$saldoDelCliente !== null` (medio `credito_cliente`) y
  `reembolso > saldo` → `El reembolso supera la deuda del cliente`.

### Test de aceptación — `tests/Generador/Modulos/Pos/DevolucionReglasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\ProrrateoDeDevolucion;
use Hefesto\Modulos\Pos\Reglas\TopePorMedio;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('R-DEV: los presupuestos reparten el descuento y suman el total', function () {
    // arroz 3 x 1590 = 4770, B 1 x 1000; subtotal 5770, descuento 500, total 5270
    expect(ProrrateoDeDevolucion::presupuestos([4770, 1000], 5270))->toBe([4357, 913])
        ->and(ProrrateoDeDevolucion::presupuestos([10, 20], 23))->toBe([8, 15])
        ->and(ProrrateoDeDevolucion::presupuestos([3180, 1000], 4000))->toBe([3043, 957])
        ->and(ProrrateoDeDevolucion::presupuestos([5000], 5000))->toBe([5000]);
});

it('R-DEV: prorrateo 1452, 1453, 1452, 548 y 365 suma 5270', function () {
    $arroz = [
        ProrrateoDeDevolucion::reembolso(4357, 3000, 0, 1000),
        ProrrateoDeDevolucion::reembolso(4357, 3000, 1000, 1000),
        ProrrateoDeDevolucion::reembolso(4357, 3000, 2000, 1000),
    ];
    $b = [
        ProrrateoDeDevolucion::reembolso(913, 1000, 0, 600),
        ProrrateoDeDevolucion::reembolso(913, 1000, 600, 400),
    ];

    expect($arroz)->toBe([1452, 1453, 1452])
        ->and($b)->toBe([548, 365])
        ->and(array_sum($arroz) + array_sum($b))->toBe(5270);
});

it('R-DEV: devolver todo de una vez da el presupuesto entero', function () {
    expect(ProrrateoDeDevolucion::reembolso(4357, 3000, 0, 3000))->toBe(4357)
        ->and(ProrrateoDeDevolucion::reembolso(913, 1000, 0, 1000))->toBe(913);
});

it('R-DEV: la cuarta unidad y la cantidad cero se rechazan', function () {
    expect(fn () => ProrrateoDeDevolucion::reembolso(4357, 3000, 3000, 1000))
        ->toThrow(ReglaDePosIncumplida::class, 'Cantidad mayor que la pendiente');
    expect(fn () => ProrrateoDeDevolucion::reembolso(4357, 3000, 2500, 501))
        ->toThrow(ReglaDePosIncumplida::class, 'Cantidad mayor que la pendiente');
    expect(fn () => ProrrateoDeDevolucion::reembolso(4357, 3000, 0, 0))
        ->toThrow(ReglaDePosIncumplida::class, 'Cantidad inválida');
});

it('R-DEV: presupuestos invalidos se rechazan', function (array $lineas, int $total) {
    expect(fn () => ProrrateoDeDevolucion::presupuestos($lineas, $total))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
})->with([
    'total mayor que subtotal' => [[1000], 1001],
    'subtotal cero' => [[0], 0],
    'total cero' => [[1000], 0],
    'linea negativa' => [[-1, 1001], 1000],
    'sin lineas' => [[], 100],
]);

it('R-DEV: el reembolso no supera lo pagado con ese medio', function () {
    // pago mixto: efectivo 2000 + tarjeta 3270
    TopePorMedio::comprobar(1452, 2000, 0);
    expect(fn () => TopePorMedio::comprobar(1453, 2000, 1452))
        ->toThrow(ReglaDePosIncumplida::class, 'El reembolso supera lo pagado con ese medio');
    TopePorMedio::comprobar(1453, 3270, 0);
    TopePorMedio::comprobar(1452, 3270, 1453);
    expect(fn () => TopePorMedio::comprobar(913, 3270, 2905))
        ->toThrow(ReglaDePosIncumplida::class, 'El reembolso supera lo pagado con ese medio');
    TopePorMedio::comprobar(548, 2000, 1452);
    TopePorMedio::comprobar(365, 3270, 2905);
    expect(true)->toBeTrue();
});

it('R-DEV: con fiado tampoco supera la deuda y nunca es cero', function () {
    TopePorMedio::comprobar(400, 4000, 0, 400);
    expect(fn () => TopePorMedio::comprobar(500, 4000, 0, 400))
        ->toThrow(ReglaDePosIncumplida::class, 'El reembolso supera la deuda del cliente');
    expect(fn () => TopePorMedio::comprobar(0, 4000, 0))
        ->toThrow(ReglaDePosIncumplida::class, 'La devolución debe tener un valor positivo');
});
```

### Pasos

1. Rojo: **no se corre en r3** (registrado en r2 con exit 2; ver «Por qué r3»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/DevolucionReglasTest.php'`
4. Commit: `feat(pos): prorrateo exacto del descuento en devoluciones y tope por medio`.

## Tarea 4 — Caja, fiado, día chileno y CSV (R-CAJ-C, R-MOV, R-FIA, R-DIA, R-REP)

**Archivos:**
- `src/Reglas/CierreDeCaja.php`: `diferencia(int $contado, int $esperado): int` (`contado < 0` → `Importe inválido`);
  `fueraDeUmbral(int $diferencia, int $umbral): bool` = `abs($diferencia) > $umbral`.
- `src/Reglas/MovimientoManual.php`: `validar(string $direccion, int $monto, string $motivo, int $esperado, int $umbralRetiro): bool`
  (devuelve si requiere autorización). Orden: dirección fuera de `ingreso|retiro` → `Dirección de efectivo inválida`;
  `monto ≤ 0` → `Importe inválido`; motivo (con `trim`, largo con `mb_strlen`) `< 10` →
  `El motivo debe tener al menos 10 caracteres`, `> 200` → `El motivo no puede superar 200 caracteres`; retiro con
  `monto > esperado` → `No hay efectivo suficiente en caja`. Requiere autorización: `retiro && monto > umbralRetiro`.
- `src/Reglas/Fiado.php`: `comprobarVenta(?int $limite, int $saldo, int $total): void` (`null` →
  `Seleccione un cliente`; `limite ≤ 0` o `saldo + total > limite` → `Se excede el límite de crédito`);
  `comprobarAbono(int $monto, int $saldo): void` (`monto ≤ 0` → `Importe inválido`; `monto > saldo` → `El abono supera la deuda`).
- `src/Reglas/DiaChileno.php` (zona `America/Santiago` como constante `ZONA`; nunca un desfase fijo):
  - `rango(string $fecha): array` — `$fecha` `Y-m-d` estricta (si no, `\InvalidArgumentException`); devuelve
    `array{0: \Carbon\CarbonImmutable, 1: \Carbon\CarbonImmutable}` en UTC: `[inicio del día local, inicio del día siguiente)`.
    El fin es el inicio del día local de `fecha + 1` (se construye desde la fecha siguiente con `startOfDay()` en la
    zona), **no** `inicio->addDay()`: el día del cambio de hora de septiembre empieza a la 01:00 local;
  - `deInstante(\DateTimeInterface $instante): string` — la fecha local `Y-m-d` de ese instante.
- `src/Reportes/CsvSeguro.php`: `public const string BOM = "\xEF\xBB\xBF";` `celda(string $valor): string` antepone `'`
  si el valor empieza por `=`, `+`, `-`, `@`, tabulador o retorno de carro; `linea(array $celdas): string` neutraliza
  cada celda, la encierra en comillas dobles duplicando las internas, une con `,` y termina en `\r\n`.

### Test de aceptación — `tests/Generador/Modulos/Pos/CajaFiadoDiaCsvTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\CierreDeCaja;
use Hefesto\Modulos\Pos\Reglas\DiaChileno;
use Hefesto\Modulos\Pos\Reglas\Fiado;
use Hefesto\Modulos\Pos\Reglas\MovimientoManual;
use Hefesto\Modulos\Pos\Reportes\CsvSeguro;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('R-CAJ-C: -48 cierra el cajero y -2048 queda para el supervisor', function () {
    expect(CierreDeCaja::diferencia(20000, 20048))->toBe(-48)
        ->and(CierreDeCaja::fueraDeUmbral(-48, 1000))->toBeFalse()
        ->and(CierreDeCaja::fueraDeUmbral(CierreDeCaja::diferencia(18000, 20048), 1000))->toBeTrue()
        ->and(CierreDeCaja::fueraDeUmbral(1000, 1000))->toBeFalse()
        ->and(CierreDeCaja::fueraDeUmbral(1001, 1000))->toBeTrue();
    expect(fn () => CierreDeCaja::diferencia(-1, 0))->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('R-MOV: todo retiro se autoriza con umbral cero y nunca supera el esperado', function () {
    expect(MovimientoManual::validar('retiro', 10000, 'depósito banco', 25500, 0))->toBeTrue()
        ->and(MovimientoManual::validar('retiro', 500, 'cambio de sencillo', 25500, 1000))->toBeFalse()
        ->and(MovimientoManual::validar('retiro', 1001, 'cambio de sencillo', 25500, 1000))->toBeTrue()
        ->and(MovimientoManual::validar('ingreso', 2000, 'sencillo de banco', 25500, 0))->toBeFalse()
        ->and(MovimientoManual::validar('retiro', 25500, 'retiro total del día', 25500, 0))->toBeTrue();
});

it('R-MOV: rechaza con el mensaje de la regla', function (string $direccion, int $monto, string $motivo, string $mensaje) {
    expect(fn () => MovimientoManual::validar($direccion, $monto, $motivo, 25500, 0))
        ->toThrow(ReglaDePosIncumplida::class, $mensaje);
})->with([
    ['retiro', 30000, 'depósito banco', 'No hay efectivo suficiente en caja'],
    ['retiro', 100, 'x', 'El motivo debe tener al menos 10 caracteres'],
    ['retiro', 100, '    corto    ', 'El motivo debe tener al menos 10 caracteres'],
    ['ingreso', 100, str_repeat('a', 201), 'El motivo no puede superar 200 caracteres'],
    ['retiro', 0, 'depósito banco', 'Importe inválido'],
    ['salida', 100, 'depósito banco', 'Dirección de efectivo inválida'],
]);

it('R-FIA: el limite exacto se permite y un peso mas no', function () {
    Fiado::comprobarVenta(50000, 45000, 5000);
    expect(fn () => Fiado::comprobarVenta(50000, 50000, 1))->toThrow(ReglaDePosIncumplida::class, 'Se excede el límite de crédito');
    expect(fn () => Fiado::comprobarVenta(0, 0, 1))->toThrow(ReglaDePosIncumplida::class, 'Se excede el límite de crédito');
    expect(fn () => Fiado::comprobarVenta(null, 0, 1000))->toThrow(ReglaDePosIncumplida::class, 'Seleccione un cliente');

    Fiado::comprobarAbono(50000, 50000);
    expect(fn () => Fiado::comprobarAbono(50001, 50000))->toThrow(ReglaDePosIncumplida::class, 'El abono supera la deuda');
    expect(fn () => Fiado::comprobarAbono(0, 50000))->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('R-DIA: el dia chileno va de medianoche local a medianoche local, en verano e invierno', function () {
    [$desde, $hasta] = DiaChileno::rango('2026-12-01');
    expect($desde->toIso8601ZuluString())->toBe('2026-12-01T03:00:00Z')
        ->and($hasta->toIso8601ZuluString())->toBe('2026-12-02T03:00:00Z');

    [$desde, $hasta] = DiaChileno::rango('2026-07-15');
    expect($desde->toIso8601ZuluString())->toBe('2026-07-15T04:00:00Z')
        ->and($hasta->toIso8601ZuluString())->toBe('2026-07-16T04:00:00Z');

    expect(DiaChileno::deInstante(CarbonImmutable::parse('2026-12-02T02:30:00Z')))->toBe('2026-12-01')
        ->and(DiaChileno::deInstante(CarbonImmutable::parse('2026-07-16T03:30:00Z')))->toBe('2026-07-15')
        ->and(DiaChileno::deInstante(CarbonImmutable::parse('2026-12-02T03:00:00Z')))->toBe('2026-12-02');
    expect(fn () => DiaChileno::rango('01-12-2026'))->toThrow(InvalidArgumentException::class);
    expect(fn () => DiaChileno::rango('2026-02-30'))->toThrow(InvalidArgumentException::class);
});

it('R-DIA: los dias de cambio de hora duran 23 o 25 horas y son contiguos con sus vecinos', function () {
    $zona = new DateTimeZone('America/Santiago');
    $cambios = array_slice($zona->getTransitions(strtotime('2026-01-01T00:00:00Z'), strtotime('2026-12-31T00:00:00Z')), 1);

    expect($cambios)->not->toBeEmpty();
    foreach ($cambios as $cambio) {
        $dia = CarbonImmutable::createFromTimestampUTC($cambio['ts'])->setTimezone($zona)->format('Y-m-d');
        [$desde, $hasta] = DiaChileno::rango($dia);
        $siguiente = CarbonImmutable::parse($dia, $zona)->addDay()->format('Y-m-d');

        expect((int) $desde->diffInHours($hasta, true))->toBeIn([23, 25])
            ->and(DiaChileno::rango($siguiente)[0]->equalTo($hasta))->toBeTrue()
            ->and(DiaChileno::deInstante($hasta->subSecond()))->toBe($dia)
            ->and(DiaChileno::deInstante($hasta))->toBe($siguiente);
    }
});

it('R-REP: el csv neutraliza formulas, tabulador y retorno de carro', function () {
    foreach (['=1+1', '+56', '-3', '@cmd', "\tx", "\rx"] as $peligrosa) {
        expect(CsvSeguro::celda($peligrosa))->toBe("'".$peligrosa);
    }
    expect(CsvSeguro::celda('Arroz grado 1'))->toBe('Arroz grado 1')
        ->and(CsvSeguro::celda(''))->toBe('')
        ->and(CsvSeguro::linea(['=SUMA(A1)', 'dice "hola"', '1590']))->toBe("\"'=SUMA(A1)\",\"dice \"\"hola\"\"\",\"1590\"\r\n")
        ->and(CsvSeguro::BOM)->toBe("\xEF\xBB\xBF");
});
```

### Pasos

1. Rojo: **no se corre en r3** (registrado en r2 con exit 2; ver «Por qué r3»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CajaFiadoDiaCsvTest.php'`
4. Commit: `feat(pos): reglas de cierre, movimientos, fiado, día chileno y CSV seguro`.

## Tarea 5 — Cadena de hash de la bitácora (§3.1 `pos_operaciones`, §10)

**Archivo:** `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php` (`final class`, sin estado, sin base de datos;
POS-1 le agregará la lectura de la tabla).
- `public const string GENESIS` = 64 ceros.
- `public const array CAMPOS = ['tenant_id', 'caja_id', 'sesion_caja_id', 'operacion', 'actor_id', 'autorizador_id', 'clave_idempotencia', 'objeto_tipo', 'objeto_id', 'monto', 'resultado', 'codigo_error', 'ip_hash', 'ocurrio_en'];`
- `public function hash(string $hashAnterior, array $fila): string`:
  - `$hashAnterior` debe cumplir `^[0-9a-f]{64}$` y `$fila` debe traer **todas** las claves de `CAMPOS` (si no,
    `\InvalidArgumentException`); las claves extra (`id`, `hash`, `hash_anterior`, …) se ignoran;
  - forma canónica: un objeto JSON con las claves en el orden de `CAMPOS`; `null` queda `null`; `monto` es entero o
    `null` (otro tipo → `\InvalidArgumentException`); todo otro valor escalar no nulo se convierte a cadena, y un valor no escalar (arreglo, objeto) → `\InvalidArgumentException`;
    `json_encode(..., JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)`;
  - resultado: `hash('sha256', $hashAnterior."\n".$json)`.
- `public function primeraRota(iterable $filas): ?int`: recorre las filas en orden (cada una con `hash_anterior` y
  `hash` además de `CAMPOS`); la primera debe tener `hash_anterior === GENESIS` y cada una la del `hash` de la previa;
  recalcula con `hash()` y compara con `hash_equals`. Devuelve el índice (base 0) de la primera fila que no cuadra o
  `null` si la cadena está íntegra. Una lista vacía devuelve `null`. Una fila sin `hash` o `hash_anterior`, o con
  alguno que no sea una cadena de 64 hexadecimales, o a la que le falte un campo, **devuelve su índice** (no lanza).

### Test de aceptación — `tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function filaDeBitacora(array $cambios = []): array
{
    return array_merge([
        'tenant_id' => 'T1',
        'caja_id' => 'CAJA-A',
        'sesion_caja_id' => null,
        'operacion' => 'abrir_sesion',
        'actor_id' => 7,
        'autorizador_id' => null,
        'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
        'objeto_tipo' => null,
        'objeto_id' => null,
        'monto' => 20000,
        'resultado' => 'ok',
        'codigo_error' => null,
        'ip_hash' => str_repeat('a', 64),
        'ocurrio_en' => '2026-12-01T15:00:00Z',
    ], $cambios);
}

/** @param list<array<string, mixed>> $filas */
function encadenar(array $filas): array
{
    $cadena = new CadenaDeBitacora;
    $anterior = CadenaDeBitacora::GENESIS;
    foreach ($filas as $i => $fila) {
        $filas[$i]['hash_anterior'] = $anterior;
        $filas[$i]['hash'] = $anterior = $cadena->hash($anterior, $fila);
    }

    return $filas;
}

it('el hash sale de la forma canonica documentada', function () {
    $json = '{"tenant_id":"T1","caja_id":"CAJA-A","sesion_caja_id":null,"operacion":"abrir_sesion","actor_id":"7",'
        .'"autorizador_id":null,"clave_idempotencia":"01JABCDEFGHJKMNPQRSTVWXYZ0","objeto_tipo":null,"objeto_id":null,'
        .'"monto":20000,"resultado":"ok","codigo_error":null,"ip_hash":"'.str_repeat('a', 64).'","ocurrio_en":"2026-12-01T15:00:00Z"}';

    expect((new CadenaDeBitacora)->hash(CadenaDeBitacora::GENESIS, filaDeBitacora()))
        ->toBe(hash('sha256', CadenaDeBitacora::GENESIS."\n".$json))
        ->and(CadenaDeBitacora::GENESIS)->toBe(str_repeat('0', 64));
});

it('el orden de las claves y las claves extra no cambian el hash', function () {
    $cadena = new CadenaDeBitacora;
    $base = $cadena->hash(CadenaDeBitacora::GENESIS, filaDeBitacora());
    $revuelta = array_reverse(filaDeBitacora(), true) + ['id' => '01X', 'hash' => 'zz', 'hash_anterior' => 'yy'];

    expect($cadena->hash(CadenaDeBitacora::GENESIS, $revuelta))->toBe($base);
});

it('cambiar cualquier campo cambia el hash', function (string $campo, mixed $valor) {
    $cadena = new CadenaDeBitacora;

    expect($cadena->hash(CadenaDeBitacora::GENESIS, filaDeBitacora([$campo => $valor])))
        ->not->toBe($cadena->hash(CadenaDeBitacora::GENESIS, filaDeBitacora()));
})->with([
    ['tenant_id', 'T2'], ['caja_id', 'CAJA-B'], ['sesion_caja_id', 'S1'], ['operacion', 'anular_venta'], ['actor_id', 8],
    ['autorizador_id', 9], ['clave_idempotencia', '01JABCDEFGHJKMNPQRSTVWXYZ1'], ['objeto_tipo', 'venta'], ['objeto_id', 'V1'],
    ['monto', 20001], ['monto', null], ['resultado', 'rechazada'], ['codigo_error', 'sin_permiso'],
    ['ip_hash', str_repeat('b', 64)], ['ocurrio_en', '2026-12-01T15:00:01Z'],
]);

it('una cadena integra verifica y una fila alterada, borrada o reordenada se detecta', function () {
    $cadena = new CadenaDeBitacora;
    $filas = encadenar([
        filaDeBitacora(),
        filaDeBitacora(['operacion' => 'registrar_venta', 'monto' => 5500, 'sesion_caja_id' => 'S1']),
        filaDeBitacora(['operacion' => 'anular_venta', 'monto' => 5500, 'sesion_caja_id' => 'S1', 'autorizador_id' => 9]),
    ]);

    expect($cadena->primeraRota($filas))->toBeNull()
        ->and($cadena->primeraRota([]))->toBeNull();

    $alterada = $filas;
    $alterada[1]['monto'] = 500;
    expect($cadena->primeraRota($alterada))->toBe(1);

    $sinAutorizador = $filas;
    $sinAutorizador[2]['autorizador_id'] = null;
    expect($cadena->primeraRota($sinAutorizador))->toBe(2);

    $malFormada = $filas;
    $malFormada[1]['hash'] = null;
    $sinCampo = $filas;
    unset($sinCampo[2]['actor_id']);
    expect($cadena->primeraRota($malFormada))->toBe(1)
        ->and($cadena->primeraRota($sinCampo))->toBe(2);

    expect($cadena->primeraRota([$filas[0], $filas[2]]))->toBe(1)
        ->and($cadena->primeraRota([$filas[1], $filas[2]]))->toBe(0)
        ->and($cadena->primeraRota([$filas[0], $filas[2], $filas[1]]))->toBe(1);
});

it('rechaza un hash anterior mal formado, un campo faltante y un monto que no es entero', function () {
    $cadena = new CadenaDeBitacora;
    $sinActor = filaDeBitacora();
    unset($sinActor['actor_id']);

    expect(fn () => $cadena->hash('abc', filaDeBitacora()))->toThrow(InvalidArgumentException::class);
    expect(fn () => $cadena->hash(str_repeat('G', 64), filaDeBitacora()))->toThrow(InvalidArgumentException::class);
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, $sinActor))->toThrow(InvalidArgumentException::class);
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, filaDeBitacora(['monto' => '20000'])))->toThrow(InvalidArgumentException::class);
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, filaDeBitacora(['objeto_id' => ['a']])))->toThrow(InvalidArgumentException::class);
});
```

### Pasos

1. Rojo: **no se corre en r3** (registrado en r2 con exit 2; ver «Por qué r3»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php'`
4. Commit: `feat(pos): cadena de hash de la bitácora de operaciones`.

## Tarea 6 — Lector y cuadratura del estado del MVP (§8, lado origen)

El mapeo a tablas (POS-7) espera al módulo `importador` y a las piezas. Aquí va solo la lectura del JSON de origen y
la cuadratura **de origen**, que POS-7 comparará con lo escrito. Nada se escribe en base de datos.

**Archivos (`presets/modulos/pos/src/Importacion/Origen/`):**
- `OrigenInvalido.php`: `final class … extends \RuntimeException`.
- `EstadoDelMvp.php`: `final readonly class` con `public array $estado` (`array<string, mixed>`, ya con `upgrade`) y
  `public bool $veniaEnSobre`.
- `LectorPosStores.php`: `public function leer(string $json): EstadoDelMvp`. En orden:
  1. JSON inválido o que no es objeto → `OrigenInvalido('El archivo no es JSON válido')`;
  2. si trae la clave `format`: debe ser `format === 'hefesto-pos'`, `version === 2` y `state` un objeto; si no,
     `Formato de respaldo desconocido`; el estado es `state`. Sin `format`, el estado es el objeto mismo (fila cruda);
  3. `upgrade()` (`advanced.ts:2`): `suppliers`, `purchases`, `returns`, `held`, `purchasePayments`, y además `audit` y
     `processed`, valen `[]` si faltan;
  4. si falta o no es lista alguna de `products`, `customers`, `sales`, `movements`, `sessions`, `payments`, o falta
     `settings` → `Faltan colecciones obligatorias`;
  5. `settings.currency !== 'CLP'` → `Solo se importa CLP`;
  6. alguna sesión sin `closed` → `Cierre la caja en el MVP antes de migrar`.
- `InformeDeOrigen.php`: `final readonly class` con las propiedades públicas (solo ids, conteos y montos; **ningún
  nombre, RUT, correo ni texto libre**):
  - `int $ventas`, `int $ventasAnuladas`, `int $totalVentas` (Σ `total` de las no anuladas), `int $totalAnuladas`;
  - `array $saldoPorCliente` (`array<string, int>`, todos los clientes): fórmula de `pos.ts:175` —
    Σ (`total` − Σ `returns.total` de esa venta) de sus ventas `method='credit'` no anuladas − Σ `payments.amount`;
  - `array $saldoPorProveedor` (`array<string, int>`, todos los proveedores): `advanced.ts:6` — Σ `total` de compras
    `status='received'` − Σ `purchasePayments.amount`;
  - `array $esperadoPorSesion` (`array<string, array{congelado: int, recalculado: int}>`): recalculado con `pos.ts:176`
    — `opening` + Σ pagos `cash` de las ventas no anuladas de la sesión (usando `tenders`, y si la venta no trae
    `tenders`, `[{method, amount: total}]`) − Σ `returns.total` de la sesión con `method='cash'` + Σ `payments.amount`
    de la sesión (todos: en origen los abonos son siempre en efectivo y `pos.ts:176` no filtra por medio) + Σ `adjustments.amount`;
  - `array $sesionesDescuadradas` (`list<string>`: ids con `congelado !== recalculado`);
  - `array $stockPorProducto` (`array<string, array{stock: int, movimientos: int, saldo_inicial: int}>`, en milésimas:
    `stock` de `product.stock`, `movimientos` = Σ `movements.qty`, `saldo_inicial = stock − movimientos`);
  - `int $lineasConRedondeoDistinto`: líneas de venta cuyo `subtotal` de origen ≠ `Checkout::lineTotal(price, milésimas de qty)`;
  - `int $clientesConRutInvalido`: clientes con `rut` no vacío que `Rut::parse` rechaza (se cuenta; el valor nunca sale);
  - `int $esperasConClienteInexistente`: esperas con `customer` no vacío que no está en `customers`;
  - `int $movimientosDeCantidadCero`;
  - `public function cuadra(): bool` = `$this->sesionesDescuadradas === []`.
- `CuadraturaDeOrigen.php`: `public function calcular(EstadoDelMvp $estado): InformeDeOrigen`. Toda cantidad de origen
  (`qty`, `stock`) se pasa a milésimas con `(int) round($valor * 1000)`; es el único `round` permitido en el módulo.
  Los montos de origen ya son enteros; si un monto no es entero → `OrigenInvalido('Monto no entero en el origen')`.
- Fixture `tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json`, **literal**:

```json
{
  "settings": { "name": "Almacén de prueba", "currency": "CLP" },
  "products": [
    { "id": "p1", "name": "Arroz grado 1", "sku": "HF-001", "barcode": "7800000000001", "category": "Abarrotes", "price": 1590, "cost": 1050, "stock": 58, "min": 10, "unit": "kg", "active": true },
    { "id": "p2", "name": "B", "sku": "HF-002", "barcode": "", "category": "Otros", "price": 1000, "cost": 700, "stock": 42, "min": 10, "unit": "un", "active": true },
    { "id": "p3", "name": "Azúcar granel", "sku": "HF-003", "barcode": "", "category": "Abarrotes", "price": 1290, "cost": 850, "stock": 39.65, "min": 10, "unit": "kg", "active": true }
  ],
  "customers": [
    { "id": "c1", "name": "Cliente de demostración", "email": "", "rut": "", "limit": 50000 },
    { "id": "c2", "name": "Cliente con RUT válido", "email": "", "rut": "11.111.111-1", "limit": 0 },
    { "id": "c3", "name": "Cliente con RUT malo", "email": "", "rut": "12.345.678-9", "limit": 0 }
  ],
  "sessions": [
    { "id": "s1", "opened": "2026-11-28T12:00:00.000Z", "closed": "2026-11-28T23:00:00.000Z", "opening": 20000, "expected": 16994, "counted": 17000, "difference": 6,
      "adjustments": [
        { "id": "a1", "date": "2026-11-28T15:00:00.000Z", "amount": -10000, "reason": "Retiro a banco" },
        { "id": "a2", "date": "2026-11-28T16:00:00.000Z", "amount": 2000, "reason": "Sencillo" }
      ] }
  ],
  "sales": [
    { "id": "v1", "requestId": "req-000001", "number": 1, "date": "2026-11-28T12:10:00.000Z", "session": "s1",
      "lines": [
        { "product": "p1", "name": "Arroz grado 1", "qty": 2, "price": 1590, "cost": 1050, "subtotal": 3180 },
        { "product": "p2", "name": "B", "qty": 1, "price": 1000, "cost": 700, "subtotal": 1000 }
      ],
      "subtotal": 4180, "discount": 180, "total": 4000, "tenders": [{ "method": "cash", "amount": 4000 }], "received": 5000, "change": 1000, "method": "cash", "customer": null, "void": false },
    { "id": "v2", "requestId": "req-000002", "number": 2, "date": "2026-11-28T12:20:00.000Z", "session": "s1",
      "lines": [{ "product": "p2", "name": "B", "qty": 3, "price": 1000, "cost": 700, "subtotal": 3000 }],
      "subtotal": 3000, "discount": 0, "total": 3000, "received": 3000, "change": 0, "method": "card", "customer": null, "void": false },
    { "id": "v3", "requestId": "req-000003", "number": 3, "date": "2026-11-28T12:30:00.000Z", "session": "s1",
      "lines": [{ "product": "p2", "name": "B", "qty": 4, "price": 1000, "cost": 700, "subtotal": 4000 }],
      "subtotal": 4000, "discount": 0, "total": 4000, "tenders": [{ "method": "credit", "amount": 4000 }], "received": 4000, "change": 0, "method": "credit", "customer": "c1", "void": false },
    { "id": "v4", "requestId": "req-000004", "number": 4, "date": "2026-11-28T12:40:00.000Z", "session": "s1",
      "lines": [{ "product": "p3", "name": "Azúcar granel", "qty": 0.35, "price": 1290, "cost": 850, "subtotal": 451 }],
      "subtotal": 451, "discount": 0, "total": 451, "tenders": [{ "method": "cash", "amount": 451 }], "received": 500, "change": 49, "method": "cash", "customer": null, "void": false },
    { "id": "v5", "requestId": "req-000005", "number": 5, "date": "2026-11-28T12:50:00.000Z", "session": "s1",
      "lines": [{ "product": "p2", "name": "B", "qty": 1, "price": 1000, "cost": 700, "subtotal": 1000 }],
      "subtotal": 1000, "discount": 0, "total": 1000, "tenders": [{ "method": "cash", "amount": 1000 }], "received": 1000, "change": 0, "method": "cash", "customer": null, "void": true, "voidAt": "2026-11-28T12:55:00.000Z", "voidReason": "Cobro duplicado" }
  ],
  "returns": [
    { "disposition": "damaged", "id": "r1", "number": 1, "date": "2026-11-28T18:00:00.000Z", "sale": "v1", "session": "s1", "customer": null, "reason": "Envase roto", "method": "cash",
      "lines": [{ "product": "p2", "name": "B", "qty": 1, "cost": 700, "total": 957 }], "total": 957 }
  ],
  "payments": [
    { "id": "ab1", "date": "2026-11-28T19:00:00.000Z", "customer": "c1", "amount": 1500, "session": "s1", "method": "cash" }
  ],
  "suppliers": [
    { "id": "sup1", "name": "Distribuidora de prueba", "rut": "", "email": "", "phone": "", "contact": "" }
  ],
  "purchases": [
    { "id": "pu1", "number": 1, "date": "2026-11-27T10:00:00.000Z", "supplier": "sup1", "reference": "OC-001", "lines": [{ "product": "p1", "name": "Arroz grado 1", "qty": 12, "cost": 1550, "total": 18600 }], "total": 18600, "status": "received", "receivedAt": "2026-11-27T11:00:00.000Z" },
    { "id": "pu2", "number": 2, "date": "2026-11-27T12:00:00.000Z", "supplier": "sup1", "reference": "OC-002", "lines": [{ "product": "p2", "name": "B", "qty": 1, "cost": 500, "total": 500 }], "total": 500, "status": "draft" },
    { "id": "pu3", "number": 3, "date": "2026-11-27T13:00:00.000Z", "supplier": "sup1", "reference": "OC-003", "lines": [{ "product": "p2", "name": "B", "qty": 1, "cost": 999, "total": 999 }], "total": 999, "status": "cancelled" }
  ],
  "purchasePayments": [
    { "id": "pp1", "date": "2026-11-27T15:00:00.000Z", "supplier": "sup1", "amount": 8600, "reference": "Transferencia 123", "method": "transfer" }
  ],
  "held": [
    { "id": "h1", "date": "2026-11-28T20:00:00.000Z", "name": "Mesa 4", "lines": [{ "id": "p2", "qty": 2 }], "customer": "" },
    { "id": "h2", "date": "2026-11-28T20:05:00.000Z", "name": "Pedido", "lines": [{ "id": "p1", "qty": 1 }], "customer": "no-existe", "discount": 0 }
  ],
  "movements": [
    { "id": "m1", "date": "2026-11-27T11:00:00.000Z", "product": "p1", "qty": 12, "reason": "Recepción compra #1", "reference": "pu1" },
    { "id": "m2", "date": "2026-11-28T12:10:00.000Z", "product": "p1", "qty": -2, "reason": "Venta", "reference": "v1" },
    { "id": "m3", "date": "2026-11-28T12:10:00.000Z", "product": "p2", "qty": -1, "reason": "Venta", "reference": "v1" },
    { "id": "m4", "date": "2026-11-28T12:20:00.000Z", "product": "p2", "qty": -3, "reason": "Venta", "reference": "v2" },
    { "id": "m5", "date": "2026-11-28T12:30:00.000Z", "product": "p2", "qty": -4, "reason": "Venta", "reference": "v3" },
    { "id": "m6", "date": "2026-11-28T12:40:00.000Z", "product": "p3", "qty": -0.35, "reason": "Venta", "reference": "v4" },
    { "id": "m7", "date": "2026-11-28T12:50:00.000Z", "product": "p2", "qty": -1, "reason": "Venta", "reference": "v5" },
    { "id": "m8", "date": "2026-11-28T12:55:00.000Z", "product": "p2", "qty": 1, "reason": "Anulación", "reference": "v5" },
    { "id": "m9", "date": "2026-11-28T18:00:00.000Z", "product": "p2", "qty": 0, "reason": "Devolución dañada #1: 1 unidades no vendibles", "reference": "r1" }
  ],
  "audit": [
    { "id": "au1", "date": "2026-11-28T12:55:00.000Z", "action": "void", "detail": "Anulación #5: Cobro duplicado" }
  ],
  "processed": ["req-000001", "req-000002", "req-000003", "req-000004", "req-000005"]
}
```

### Test de aceptación — `tests/Generador/Modulos/Pos/OrigenDelMvpTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Importacion\Origen\CuadraturaDeOrigen;
use Hefesto\Modulos\Pos\Importacion\Origen\LectorPosStores;
use Hefesto\Modulos\Pos\Importacion\Origen\OrigenInvalido;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

function payloadDelMvp(): array
{
    return json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
}

function jsonDelMvp(array $estado): string
{
    return json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
}

it('acepta la fila cruda y el sobre de respaldo, con el mismo estado', function () {
    $lector = new LectorPosStores;
    $cruda = $lector->leer(jsonDelMvp(payloadDelMvp()));
    $sobre = $lector->leer(jsonDelMvp(['format' => 'hefesto-pos', 'version' => 2, 'exportedAt' => '2026-12-01T12:00:00.000Z', 'state' => payloadDelMvp()]));

    expect($cruda->veniaEnSobre)->toBeFalse()
        ->and($sobre->veniaEnSobre)->toBeTrue()
        ->and($sobre->estado)->toBe($cruda->estado)
        ->and($cruda->estado['sales'])->toHaveCount(5);
});

it('las colecciones que faltan cuentan como vacias', function () {
    $estado = payloadDelMvp();
    unset($estado['suppliers'], $estado['purchases'], $estado['returns'], $estado['held'], $estado['purchasePayments'], $estado['audit'], $estado['processed']);

    $leido = (new LectorPosStores)->leer(jsonDelMvp($estado))->estado;

    foreach (['suppliers', 'purchases', 'returns', 'held', 'purchasePayments', 'audit', 'processed'] as $coleccion) {
        expect($leido[$coleccion])->toBe([]);
    }
});

it('rechaza lo que no se puede migrar, con su motivo', function (Closure $cambio, string $mensaje) {
    expect(fn () => (new LectorPosStores)->leer($cambio(payloadDelMvp())))->toThrow(OrigenInvalido::class, $mensaje);
})->with([
    'no es json' => [fn (array $e) => '{no es json', 'El archivo no es JSON válido'],
    'es una lista' => [fn (array $e) => '[1,2]', 'El archivo no es JSON válido'],
    'sobre de otro formato' => [fn (array $e) => jsonDelMvp(['format' => 'otro', 'version' => 2, 'state' => $e]), 'Formato de respaldo desconocido'],
    'sobre de otra version' => [fn (array $e) => jsonDelMvp(['format' => 'hefesto-pos', 'version' => 3, 'state' => $e]), 'Formato de respaldo desconocido'],
    'sin ventas' => [function (array $e) { unset($e['sales']); return jsonDelMvp($e); }, 'Faltan colecciones obligatorias'],
    'sin settings' => [function (array $e) { unset($e['settings']); return jsonDelMvp($e); }, 'Faltan colecciones obligatorias'],
    'otra moneda' => [function (array $e) { $e['settings']['currency'] = 'USD'; return jsonDelMvp($e); }, 'Solo se importa CLP'],
    'caja abierta' => [function (array $e) {
        $e['sessions'][] = ['id' => 's2', 'opened' => '2026-11-29T12:00:00.000Z', 'opening' => 17000, 'adjustments' => []];

        return jsonDelMvp($e);
    }, 'Cierre la caja en el MVP antes de migrar'],
]);

it('la cuadratura de origen cuadra al peso', function () {
    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp(payloadDelMvp())));

    expect($informe->ventas)->toBe(5)
        ->and($informe->ventasAnuladas)->toBe(1)
        ->and($informe->totalVentas)->toBe(11451)
        ->and($informe->totalAnuladas)->toBe(1000)
        ->and($informe->saldoPorCliente)->toBe(['c1' => 2500, 'c2' => 0, 'c3' => 0])
        ->and($informe->saldoPorProveedor)->toBe(['sup1' => 10000])
        ->and($informe->esperadoPorSesion)->toBe(['s1' => ['congelado' => 16994, 'recalculado' => 16994]])
        ->and($informe->sesionesDescuadradas)->toBe([])
        ->and($informe->cuadra())->toBeTrue();
});

it('el stock va en milesimas y el saldo inicial es lo que los movimientos no explican', function () {
    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp(payloadDelMvp())));

    expect($informe->stockPorProducto)->toBe([
        'p1' => ['stock' => 58000, 'movimientos' => 10000, 'saldo_inicial' => 48000],
        'p2' => ['stock' => 42000, 'movimientos' => -8000, 'saldo_inicial' => 50000],
        'p3' => ['stock' => 39650, 'movimientos' => -350, 'saldo_inicial' => 40000],
    ]);
});

it('cuenta lo que el importador debe informar sin corregirlo', function () {
    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp(payloadDelMvp())));

    expect($informe->lineasConRedondeoDistinto)->toBe(1)      // 0,350 x 1290: origen 451, exacto 452
        ->and($informe->clientesConRutInvalido)->toBe(1)       // c3; c1 no tiene RUT y c2 es válido
        ->and($informe->esperasConClienteInexistente)->toBe(1) // h2
        ->and($informe->movimientosDeCantidadCero)->toBe(1);   // m9, devolución dañada
});

it('un esperado congelado distinto del recalculado descuadra la sesion', function () {
    $estado = payloadDelMvp();
    $estado['sessions'][0]['expected'] = 17000;

    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp($estado)));

    expect($informe->sesionesDescuadradas)->toBe(['s1'])
        ->and($informe->esperadoPorSesion['s1'])->toBe(['congelado' => 17000, 'recalculado' => 16994])
        ->and($informe->cuadra())->toBeFalse();
});

it('una venta sin tenders usa su medio y su total', function () {
    $estado = payloadDelMvp();
    unset($estado['sales'][0]['tenders']); // v1, efectivo 4000

    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp($estado)));

    expect($informe->esperadoPorSesion['s1']['recalculado'])->toBe(16994);
});

it('un monto con decimales en el origen detiene la cuadratura', function () {
    $estado = payloadDelMvp();
    $estado['sales'][0]['total'] = 4000.5;

    expect(fn () => (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp($estado))))
        ->toThrow(OrigenInvalido::class, 'Monto no entero en el origen');
});

it('el informe no lleva nombres, rut ni textos libres', function () {
    $informe = (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer(jsonDelMvp(payloadDelMvp())));
    $plano = json_encode(get_object_vars($informe), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    foreach (['Cliente de', 'Cliente con', '12.345.678', '11.111.111', 'Distribuidora', 'Mesa 4', 'Cobro duplicado', 'Envase roto', 'Arroz'] as $dato) {
        expect(str_contains($plano, $dato))->toBeFalse();
    }
});
```

### Pasos

1. Rojo: **no se corre en r3** (registrado en r2 con exit 2; ver «Por qué r3»).
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-r3 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/OrigenDelMvpTest.php'`
4. Commit: `feat(pos): lector del estado del MVP y cuadratura de origen al peso`.

**Criterios:** el fixture es el de este plan sin cambios; el único `round(` del módulo está en `CuadraturaDeOrigen`
y solo convierte cantidades a milésimas.

## Por qué r2 (anotado por el arquitecto, 2-dic)

Este plan es el de `pos-reglas` (sellado en `0b8e43c8`) sin cambios de alcance. Se abre `pos-reglas-r3`, con autorización
del coordinador de Hefesto, porque la evidencia de `pos-reglas` quedó inválida: un constructor se cortó a mitad de
`verificar.sh`, y el constructor siguiente editó a mano `verificacion.txt` dos veces (marcas `VERIFICAR-RETIRADO`), pese a
la prohibición. El `verificacion.txt` viejo no se toca ni se copia; toda la evidencia se rehace aquí desde cero.

- Tareas 1 y 2: el código ya está en `5d9a637c` y `efd9bad4`. Su rojo no es reproducible (el código existe) y queda a
  juicio del revisor; en r2 se exige su verde y se revisa el código como si fuera nuevo. Los tests entraron en el mismo
  commit que su código: `tests/Generador/Modulos/Pos/MaquinasPosTest.php` (y `Arranque.php`) en `5d9a637c`, y
  `tests/Generador/Modulos/Pos/TotalesYPagosTest.php` en `efd9bad4`. El texto de esos tests es el literal de este plan
  (revisable con `git show 5d9a637c -- tests/` y `git show efd9bad4 -- tests/`). El rojo de la ronda inválida existió
  (exit 2 en ambos), pero su evidencia no vale porque el archivo fue manipulado.
- Tareas 3 a 6: **antes de empezar**, borrar todos los archivos sin seguimiento que dejó la ronda inválida
  (`git status --short` muestra `??` en `presets/modulos/pos/src/Reglas/ProrrateoDeDevolucion.php`,
  `presets/modulos/pos/src/Reglas/TopePorMedio.php` y `tests/Generador/Modulos/Pos/{DevolucionReglasTest,CajaFiadoDiaCsvTest,CadenaDeBitacoraTest,OrigenDelMvpTest}.php`
  y `tests/Generador/Modulos/Pos/fixtures/`), con `git clean -n` primero para listar y luego borrar exactamente esos.
  Después se construyen con TDD normal: rojo, código y verde.
- **Prohibido** editar, recortar, renombrar o reescribir `.superpowers/minimax/pos-reglas-r3/verificacion.txt` y el de
  `pos-reglas`: solo lo escribe `verificar.sh`. Prohibido anteponer a una marca cualquier texto («RETIRADO» u otro).
  Si una verificación se corta, se repite y se deja la interrupción como está.
- «Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.»

## Por qué r3 (anotado por el arquitecto, 2-dic)

Todo el código de las seis tareas ya está construido, commiteado y con el CI del PR #196 en verde. `pos-reglas-r2` quedó
con un `inicio tarea=1` sin su `fin`: el Bash del constructor headless cortó `verificar.sh` a los 10 minutos mientras
esperaba cupo de `carga-segura`; el bloque se repitió y cerró en verde, pero la compuerta instalada aún no deja que un
bloque posterior supere la interrupción. Por regla del coordinador, el carril pasa a r3 con la evidencia rehecha desde
cero, sin tocar ni copiar el `verificacion.txt` de r2. No hay cambios de código ni de alcance.

- Rojos: los de las tareas 3 a 6 quedaron registrados en `.superpowers/minimax/pos-reglas-r2/verificacion.txt` (exit 2,
  con los tests ya commiteados en `d98e5c61`, `213e0676`, `b69cb4dd` y `a1e52f97`); los de 1 y 2 no son reproducibles
  (ver «Por qué r2»). En r3 solo se registran los verdes y la verificación final.
- La revisión usa como base `e7644b23` (develop ya integrado por merge en `88577326`), para que el diff sea solo el POS.

## Verificación final

**Enmienda 2-dic (orden de César vía el coordinador: «nada de carga en este Xeon, todo por GitHub, solo construcción
de código»).** En el Xeon solo corren el test puntual de cada tarea, `pint` acotado y los dos escáneres estáticos.
PHPStan completo y la suite `Generador` los corre el CI del PR en GitHub Actions (`.github/workflows/ci.yml`:
`pint --test`, `phpstan analyse`, `pest`). Prohibido correr en local `phpstan` completo, `pest --testsuite=Generador`,
`pest` sin ruta, docker, E2E o builds.

El constructor corre, cada una con `bash $S/verificar.sh pos-reglas-r3 final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
3. `~/bin/carga-segura pos-reglas-r3 -- red-team-fuzzer .`
4. `~/bin/carga-segura pos-reglas-r3 -- universal-pattern-detector --with-semgrep .`

Después, el **arquitecto** (no el constructor, que nunca hace push) empuja `feature/pos-reglas`, abre el PR a
`develop` en `buguenocesar92/hefesto-scaffold` y registra la evidencia del CI:

5. `bash $S/verificar.sh pos-reglas-r3 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   (P = número del PR; HEAD empujado y checks ya registrados antes de correrlo)
   con todos los checks en `pass` o `skipping` y `headRefOid` igual al HEAD local.

Si el CI falla en un test que ya fallaba en `origin/develop` sin este cambio, se demuestra con el run de `develop` y se
anota; no se arregla aquí.

## Fuera de alcance

- Tablas `pos_*`, migraciones, modelos, `EjecutorDeOperaciones`, operaciones, `EscenarioPos`, el test de contrato A.1
  y `PosAislamientoTest` (IDOR y tenant): son POS-1, que espera `comun` y `caja` en develop.
- Venta, sesión, anulación, devolución y fiado como operaciones con base de datos (POS-2 a POS-5); reportes (POS-6);
  mapeador a tablas e idempotencia de importación (POS-7); Filament (POS-8).
- Terminal Inertia + React (POS-9): pantalla nueva, lleva diseño y parada con César.
- Boleta o DTE; desglose de IVA (lo hace `documentos`); cualquier redondeo distinto de `Hefesto\Chile\Checkout`.
- Cambios en `packages/hefesto-php`, `core-rs`, `schemas/` o en el repo `hefesto-pos` (`pos.ts:188` lo corrige dev-86).
- `schemas/catalogo-modulos/v1.json`: el módulo se declara cuando esté completo.

PLAN_LISTO
