# Plan: módulo `inventario` del núcleo (piezas comunes §1.0, plan de P4)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` §8.4, anexo D (P-11) y anexo B (P10, sobre los movimientos importados).
Rama `feature/nucleo-piezas-comunes-spec` (worktree `~/ai-worktrees/hefesto-piezas-comunes`). Entidad Hefesto.
**Requisito de base:** los commits de `nucleo-comun` aprobados en esta misma rama (Tenancy, Dinero/Cantidad, Busqueda, Idempotencia y Outbox) y los de `nucleo-comun-secuencias` (`Secuencias::siguiente`, para numerar las compras). Se sella solo cuando los dos tengan salida 0.

## Diagnóstico

- **Fuentes de las reglas:**
  - **Costo promedio ponderado** (POS `/home/cesar/Dev/personal/hefesto-pos/lib/advanced.ts:23`): `cost = Math.round((stock*cost + qty*costLinea)/(stock+qty))`.
    - Caso real en `tests/advanced.test.mjs:7-8`: arroz con stock 48 y costo 1050 (seed `lib/pos.ts`, fila «Arroz grado 1» con `1590,1050,48`), compra de 12 a 1550, que se recibe. Resultado: stock 60 y costo 1150.
    - Una segunda recepción falla con «procesada» (`:9`). La misma referencia de documento para el mismo proveedor, en una compra no cancelada, falla con «ya está registrado» (`:10`, `advanced.ts:22`).
  - **Último costo y recepción parcial** (taller `/home/cesar/Dev/personal/mvp/hefesto-taller-v2.1-supabase-odoo/lib/workshop.ts:15-16`):
    - cada recepción debe ser ≤ lo pendiente por línea («La recepción supera lo pendiente»);
    - `cost = l.cost`;
    - el estado es `Recibida` si todas las líneas están completas y `Parcial` si no;
    - una compra `Recibida` no acepta más recepciones.
    - Caso en `tests/workshop.test.mjs:8`, con p1 en stock 8: recibir 2 de 5 deja 10 y `Parcial`; recibir 4 falla; recibir 3 deja 13; recibir 1 más falla («recibida»).
  - **Cancelación que restituye una sola vez** (`workshop.ts:26`, `tests/workshop.test.mjs:7`):
    - una línea de 1 baja el stock de 8 a 7;
    - cancelar lo devuelve a 8;
    - cancelar de nuevo no restituye otra vez;
    - un intento con stock insuficiente («Stock») no cambia nada.
  - **Reserva al confirmar y liberación al cancelar:** distribuidora (`.../hefesto-distribuidora/lib/domain.ts:22,26`).
- **Base en `comun`** (plan `nucleo-comun`):
  - Tenancy: `PerteneceATenant`, `ResolutorDeTenant`, `TenantNoResuelto`;
  - `Dinero` y `Cantidad` (milésimas en `bigint`, con sus casts);
  - `IndiceDeBusqueda` y `TieneCamposBuscables` (normalizador `rut`);
  - `Idempotencia::ejecutar(clave, entrada, closure): array`;
  - `Outbox::publicar(tipo, carga)`;
  - el `Arranque` de tests en `tests/Generador/Modulos/Comun/Arranque.php`.
- **Cifrado:** `Hefesto\Shared\Casts\CifradoCast` (`hefesto/laravel-shared`, instalado en la raíz). No usar `EncryptedSeguro`, que devuelve el texto crudo si no logra descifrar.
- **Trampa de bloqueo, ya vivida en `cumplimiento-abierto` C1 (MariaDB, REPEATABLE READ).** Un `SELECT … FOR UPDATE` sobre una fila que no existe toma un *gap lock*, y el `INSERT` siguiente provoca deadlock (1213). Patrón obligatorio para crear la fila de existencia: `exists()` sin bloqueo → `insertOrIgnore` → `lockForUpdate()->first()`.
- **Artículos todavía no existe** (`articulos` es otro plan). **Decisión:** `inventario` no tiene FK a artículos.
  - Guarda `articulo_id` como `string(26)`, indexado.
  - Pregunta por el artículo a través del contrato `CatalogoDeInventario`, que `articulos` enlazará con `bind` cuando exista.
  - Por omisión, el provider enlaza `CatalogoNoConfigurado`, que **lanza** `\LogicException('inventario necesita un CatalogoDeInventario')` en cualquier llamada. Falla cerrado: nunca acepta un id arbitrario.
  - En tests, un `CatalogoDePrueba` en memoria.
  - Así este plan se construye en paralelo con `articulos` sin acoplar las migraciones.
- **Correcciones de la respuesta a dev-6a** (`~/ai-worktrees/_planes/piezas-comunes/respuesta-dev6a.md`, §4 «nucleo-inventario»):
  - **Defecto del conteo** (#16): la reserva es un movimiento negativo (Tarea 4), así que `existencia` = disponible. `contar` calculaba `contado − existencia`: con una reserva pendiente, contar lo que hay físicamente registraba un ajuste falso. El conteo compara contra `fisico() = existencia + reservado()` (decisión 2 del arquitecto).
  - **H5:** el texto de `CatalogoNoConfigurado` decía «los 3 métodos», pero el contrato tiene 4 desde que entró `metodoCosteo`. Se corrige y se prueba en los 4.
  - **H4:** numerar compras con `max()+1 … lockForUpdate` sobre un tenant sin compras toma un *gap lock* (la trampa de arriba). Se numera con `Secuencias::siguiente('inv.compra')` de `nucleo-comun-secuencias`.
  - **#17 y #18** (decisión 9): reserva multilínea atómica con faltantes (`reservarTodo`) y `consumirReserva` al despachar, en la Tarea 4.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: el costeo tiene 2 políticas y la regla de Strategy pide 3 o más ramas.
- Strategy, revisada con `claude-arquitecto.sh patron strategy`. La regla de conveniencia dice: «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas… Con 2 ramas no conviene: un if basta». `promedio_ponderado | ultimo` se resuelve con un `match` de dos ramas en `Costeo`.
- `CatalogoDeInventario` es un contrato de inyección entre módulos, no un patrón del catálogo.

## Global

- Namespace `Hefesto\Modulos\Inventario\`, carpeta `presets/modulos/inventario/`. Tablas con prefijo `inv_`, ULID como PK y `tenant_id string(64)` indexado en todas. Todos los modelos usan `PerteneceATenant`.
- Cantidades: `Cantidad` (milésimas, `bigint`). Costos: `Dinero` (CLP entero, `bigint`). Nunca float.
- Tests en `tests/Generador/Modulos/Inventario/` (namespace `Tests\Generador\Modulos\Inventario`); fixtures en `Fixtures/`.
- Mensajes de error en español, iguales a los de los MVP cuando existen: «Stock insuficiente», «La recepción supera lo pendiente», «La compra ya fue recibida», «El documento ya está registrado para este proveedor». La excepción de dominio es `InventarioException` (`\DomainException`).
- Toda operación que mueve stock recibe `string $clave` y corre dentro de `Idempotencia::ejecutar`.
- PHPStan nivel 8, sin baseline ni `@phpstan-ignore`. Pint.
- Commits en español con `git commit --only -- <rutas>`, sin atribución a IA.
- Carga: composer, pest y phpstan solo por `~/bin/carga-segura`. No subir `CARGA_MAX_*`. Nunca `pkill -f`. Sin docker en local.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de los comandos de Pest locales: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. El CI corre MariaDB.
- Fuera de los tests no se lee ni se escribe `.env`.

## Tarea 1 — Esqueleto, bodegas, existencias y el contrato de catálogo

**Archivos:**
- `presets/modulos/inventario/README.md`: instalación (requiere `comun`), el contrato `CatalogoDeInventario` que debe enlazar quien instale, la configuración y las habilidades.
- `config/inventario.php`:
```php
return [
    'permitir_negativo' => (bool) env('INVENTARIO_PERMITIR_NEGATIVO', false),
    'costeo' => env('INVENTARIO_COSTEO', 'promedio_ponderado'), // promedio_ponderado | ultimo
];
```
- Migraciones (`database/migrations/`), en este orden:
  - `0001_create_inv_bodegas_table.php`: `ulid id`, `tenant_id`, `nombre string(120)`, `principal bool default false`, `activa bool default true`, timestamps, `unique(tenant_id, nombre)`.
  - `0002_create_inv_existencias_table.php`: `ulid id`, `tenant_id`, `articulo_id string(26)`, `bodega_id` (FK a `inv_bodegas`), `cantidad bigint default 0`, timestamps, `unique(tenant_id, articulo_id, bodega_id)`.
  - `0003_create_inv_movimientos_table.php`:
    - columnas: `ulid id`, `tenant_id`, `articulo_id`, `bodega_id` (FK), `tipo string(16)`, `cantidad bigint` (con signo), `saldo bigint`, `costo_unitario bigint nullable`, `motivo string(255) nullable`, `referencia_tipo string nullable`, `referencia_id string(64) nullable`, `traslado_id string(26) nullable`, `actor_id string(64) nullable`, `ocurrio_en timestamp`;
    - índices `(tenant_id, articulo_id, bodega_id)` y `(tenant_id, referencia_tipo, referencia_id)`.
  - `0004_create_inv_costos_table.php`: `tenant_id`, `articulo_id`, `costo bigint`, timestamps, `primary/unique(tenant_id, articulo_id)`. Es el costo por artículo, no por bodega.
- `src/InventarioServiceProvider.php`:
  - `mergeConfigFrom`;
  - `bindIf(CatalogoDeInventario::class, CatalogoNoConfigurado::class)`;
  - las Gates (Tarea 5);
  - lanza `\LogicException('inventario necesita el módulo comun')` si no existe `Hefesto\Modulos\Comun\Idempotencia\Idempotencia`.
- `src/Contratos/CatalogoDeInventario.php`:
```php
interface CatalogoDeInventario
{
    public function existe(string $articuloId): bool;
    public function controlaStock(string $articuloId): bool;
    public function stockMinimo(string $articuloId): ?Cantidad; // null = sin umbral
    public function metodoCosteo(string $articuloId): ?string; // 'promedio_ponderado' | 'ultimo'; null = config('inventario.costeo') (pedido de dev-6a: distribuidora usa «último» y el POS «promedio» en la misma instalación)
}
```
- `src/Contratos/CatalogoNoConfigurado.php`: lanza la `\LogicException` del Diagnóstico en los **4** métodos, incluido `metodoCosteo`.
- `src/Modelos/Bodega.php` y `Existencia.php`. La existencia usa `CantidadCast`.
- `src/Bodegas.php`:
  - `principal(): Bodega` hace `firstOrCreate` de «Principal» con `principal=true` para el tenant actual (el «al instalar» es perezoso, porque al migrar no se conoce el tenant);
  - `crear(string $nombre): Bodega`;
  - el comando `inventario:instalar` llama a `principal()` e imprime su id.
- `tests/Generador/Modulos/Inventario/Arranque.php`, en el mismo molde que el de `comun`:
  - `registrarAutoload()` llama primero a `Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()` y luego registra `Hefesto\Modulos\Inventario\` → `presets/modulos/inventario/src/`;
  - `preparar()` registra los providers de `comun` y de `inventario`;
  - `migrate:fresh` con `--path` = `database/migrations`, `presets/modulos/comun/database/migrations` y `presets/modulos/inventario/database/migrations`, si no existe `inv_existencias`;
  - abre la transacción y hace `app()->instance(CatalogoDeInventario::class, new CatalogoDePrueba)`;
  - `conTenant()` delega en el de `comun`.
- `tests/Generador/Modulos/Inventario/Fixtures/CatalogoDePrueba.php`:
  - artículos fijos: `P1` (controla stock, mínimo 5 unidades), `P2` (controla stock, sin mínimo) y `S1` (servicio, no controla);
  - `existe` es false para cualquier otro id;
  - `metodoCosteo` devuelve null para todos (manda `config('inventario.costeo')`).

### Test de aceptación — `tests/Generador/Modulos/Inventario/BodegasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Inventario\Bodegas;
use Hefesto\Modulos\Inventario\Contratos\CatalogoDeInventario;
use Hefesto\Modulos\Inventario\Contratos\CatalogoNoConfigurado;
use Hefesto\Modulos\Inventario\Modelos\Bodega;
use Tests\Generador\Modulos\Inventario\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('la bodega Principal se crea una sola vez por tenant', function () {
    $b1 = app(Bodegas::class)->principal();
    $b2 = app(Bodegas::class)->principal();
    expect($b1->id)->toBe($b2->id)->and($b1->nombre)->toBe('Principal')->and($b1->principal)->toBeTrue();
    Arranque::conTenant('B');
    expect(app(Bodegas::class)->principal()->id)->not->toBe($b1->id);
});

it('el comando de instalación deja la Principal', function () {
    $this->artisan('inventario:instalar')->assertExitCode(0);
    expect(Bodega::query()->where('principal', true)->count())->toBe(1);
});

it('dos bodegas con el mismo nombre en el tenant se rechazan', function () {
    app(Bodegas::class)->crear('Local Centro');
    app(Bodegas::class)->crear('Local Centro');
})->throws(Illuminate\Database\UniqueConstraintViolationException::class);

it('sin catálogo enlazado el módulo falla cerrado en los cuatro métodos', function (Closure $llamada) {
    app()->instance(CatalogoDeInventario::class, new CatalogoNoConfigurado);
    expect(fn () => $llamada(app(CatalogoDeInventario::class)))
        ->toThrow(LogicException::class, 'inventario necesita un CatalogoDeInventario');
})->with([
    'existe' => [fn (CatalogoDeInventario $c) => $c->existe('P1')],
    'controlaStock' => [fn (CatalogoDeInventario $c) => $c->controlaStock('P1')],
    'stockMinimo' => [fn (CatalogoDeInventario $c) => $c->stockMinimo('P1')],
    'metodoCosteo' => [fn (CatalogoDeInventario $c) => $c->metodoCosteo('P1')],
]);
```

### Pasos

1. Rojo: `bash $S/verificar.sh nucleo-inventario 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Inventario/BodegasTest.php'`
2. Implementar.
3. Verde: el mismo comando, sin `--rojo`.
4. `bash $S/verificar.sh nucleo-inventario 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh nucleo-inventario 1 './vendor/bin/pint --test presets/modulos/inventario tests/Generador/Modulos/Inventario'`
6. Commit: `feat(inventario): esqueleto, bodega Principal por tenant y contrato de catálogo que falla cerrado`.

## Tarea 2 — Movimientos con saldo, motivo y política de negativo

**Archivos:**
- `src/Modelos/Movimiento.php`: casts `cantidad`/`saldo` → `CantidadCast` y `costo_unitario` → `DineroCast`. Es inmutable: un `updating` lanza `InventarioException('Un movimiento no se edita')` y lo mismo un `deleting`.
- `src/TipoMovimiento.php`: enum string con `venta`, `devolucion`, `compra`, `ajuste`, `merma`, `traslado`, `conteo`, `reserva` y `liberacion` (los dos últimos los agrega este plan, Tarea 4).
- `src/Inventario.php`, servicio principal.
  - `mover(string $clave, string $articuloId, string $bodegaId, TipoMovimiento $tipo, Cantidad $delta, ?string $motivo = null, ?Dinero $costoUnitario = null, ?string $referenciaTipo = null, ?string $referenciaId = null): Movimiento`.
  - Valida que el artículo exista y controle stock; si no, `InventarioException('Artículo inexistente o sin control de stock')`.
  - Un `delta` de 0 da `InventarioException('La cantidad no puede ser cero')`.
  - `ajuste`, `merma` y `conteo` sin motivo dan `InventarioException('Indica el motivo')`.
  - `merma` y `venta` solo aceptan delta negativo; `compra` y `devolucion`, solo positivo. Si no, `InventarioException('Signo inválido para el tipo')`.
  - `reserva` y `liberacion` no entran por `mover`: solo por `reservar`, `reservarTodo`, `liberar` y `consumirReserva` (Tarea 4), que usan un método privado común. Por `mover` lanzan `InventarioException('Usa reservar o liberar')`, para que `reservado()` nunca quede descuadrado.
  - Dentro de `Idempotencia::ejecutar($clave, [...entrada], fn)` y de `DB::transaction`:
    - toma la existencia con el patrón del Diagnóstico (`exists` → `insertOrIgnore` → `lockForUpdate()->first()`);
    - `nuevo = actual + delta`; si `nuevo < 0` y `!config('inventario.permitir_negativo')`, lanza `StockInsuficiente` («Stock insuficiente») sin cambiar nada. `StockInsuficiente extends InventarioException` (`src/StockInsuficiente.php`) y lleva `faltantes(): list<array{articulo_id:string, bodega_id:string, pedido:int, disponible:int}>` en milésimas, solo con ids. Aquí la lista tiene un elemento;
    - guarda el movimiento con `saldo = nuevo` y `actor_id = auth()->id()`;
    - si el artículo tiene `stockMinimo` y el saldo **cruza** de mayor al mínimo a menor o igual, publica en el Outbox `stock.bajo` con `{articulo_id, bodega_id, saldo:{milesimas}}`. Si ya estaba bajo el mínimo, no vuelve a publicar.
  - La repetición idempotente devuelve el mismo `Movimiento`: el resultado guardado es `['movimiento_id' => …]` y se relee.
  - `existencia(string $articuloId, string $bodegaId): Cantidad` (= **disponible**) y `total(string $articuloId): Cantidad` (suma de bodegas).
  - `reservado(string $articuloId, string $bodegaId): Cantidad` = −Σ `cantidad` de los movimientos `reserva` y `liberacion` de esa existencia. Cada liberación anula su reserva, así que el resultado es lo reservado pendiente. Sin reservas, 0.
  - `fisico(string $articuloId, string $bodegaId): Cantidad` = `existencia + reservado`.
  - `contar(string $clave, string $articuloId, string $bodegaId, Cantidad $contado, string $motivo): ?Movimiento` registra un movimiento `conteo` con `delta = contado − fisico()`, calculado **con la existencia bloqueada** (mismo patrón de bloqueo). El conteo físico incluye lo reservado que todavía está en la bodega; comparar contra `existencia` registraría un ajuste falso por cada reserva pendiente. Si el delta es 0, devuelve null y no registra nada. El test con reservas está en la Tarea 4, donde existe `reservar`.

### Test de aceptación — `tests/Generador/Modulos/Inventario/MovimientosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Inventario\Bodegas;
use Hefesto\Modulos\Inventario\Inventario;
use Hefesto\Modulos\Inventario\InventarioException;
use Hefesto\Modulos\Inventario\Modelos\Movimiento;
use Hefesto\Modulos\Inventario\TipoMovimiento as T;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Tests\Generador\Modulos\Inventario\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Queue::fake();
    $this->bodega = app(Bodegas::class)->principal()->id;
    $this->inv = app(Inventario::class);
});

it('un ajuste con motivo deja movimiento y saldo', function () {
    $m = $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inventario inicial');
    expect($m->saldo->milesimas)->toBe(8000)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000);
});

it('acepta milésimas: 5,25 kg', function () {
    $this->inv->mover('k1', 'P2', $this->bodega, T::Ajuste, Cantidad::desdeTexto('5,25'), 'Pesaje');
    expect($this->inv->existencia('P2', $this->bodega)->aTexto())->toBe('5,25');
});

it('rechaza delta cero, falta de motivo y signo inválido', function (Closure $op, string $mensaje) {
    expect(fn () => $op($this->inv, $this->bodega))->toThrow(InventarioException::class, $mensaje);
})->with([
    'cero' => [fn ($i, $b) => $i->mover('k', 'P1', $b, T::Ajuste, Cantidad::unidades(0), 'x'), 'La cantidad no puede ser cero'],
    'motivo' => [fn ($i, $b) => $i->mover('k', 'P1', $b, T::Merma, Cantidad::unidades(-1)), 'Indica el motivo'],
    'signo' => [fn ($i, $b) => $i->mover('k', 'P1', $b, T::Compra, Cantidad::unidades(-1)), 'Signo inválido para el tipo'],
    'servicio' => [fn ($i, $b) => $i->mover('k', 'S1', $b, T::Ajuste, Cantidad::unidades(1), 'x'), 'Artículo inexistente o sin control de stock'],
    'inexistente' => [fn ($i, $b) => $i->mover('k', 'ZZ', $b, T::Ajuste, Cantidad::unidades(1), 'x'), 'Artículo inexistente o sin control de stock'],
    'reserva directa' => [fn ($i, $b) => $i->mover('k', 'P1', $b, T::Reserva, Cantidad::unidades(-1)), 'Usa reservar o liberar'],
]);

it('sin permitir negativo, una salida mayor al stock falla y no cambia nada (taller: Stock)', function () {
    $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inicial');
    expect(fn () => $this->inv->mover('k2', 'P1', $this->bodega, T::Venta, Cantidad::unidades(-100)))
        ->toThrow(InventarioException::class, 'Stock insuficiente');
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000)
        ->and(Movimiento::query()->count())->toBe(1);
});

it('con permitir_negativo la salida deja saldo negativo', function () {
    config(['inventario.permitir_negativo' => true]);
    $m = $this->inv->mover('k1', 'P2', $this->bodega, T::Venta, Cantidad::unidades(-2));
    expect($m->saldo->milesimas)->toBe(-2000);
});

it('la misma clave no duplica el movimiento', function () {
    $a = $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(3), 'Inicial');
    $b = $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(3), 'Inicial');
    expect($b->id)->toBe($a->id)->and(Movimiento::query()->count())->toBe(1)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(3000);
});

it('un movimiento no se edita ni se borra', function () {
    $m = $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(3), 'Inicial');
    expect(fn () => $m->update(['motivo' => 'otro']))->toThrow(InventarioException::class, 'Un movimiento no se edita')
        ->and(fn () => $m->delete())->toThrow(InventarioException::class);
});

it('publica stock.bajo solo al cruzar el mínimo (P1 mínimo 5)', function () {
    $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inicial');
    $this->inv->mover('k2', 'P1', $this->bodega, T::Venta, Cantidad::unidades(-2)); // 6
    expect(DB::table('com_outbox')->where('tipo', 'stock.bajo')->count())->toBe(0);
    $this->inv->mover('k3', 'P1', $this->bodega, T::Venta, Cantidad::unidades(-1)); // 5: cruza
    $this->inv->mover('k4', 'P1', $this->bodega, T::Venta, Cantidad::unidades(-1)); // 4: ya bajo
    expect(DB::table('com_outbox')->where('tipo', 'stock.bajo')->count())->toBe(1);
});

it('el conteo registra la diferencia y no registra nada si cuadra', function () {
    $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(10), 'Inicial');
    $m = $this->inv->contar('k2', 'P1', $this->bodega, Cantidad::unidades(9), 'Conteo mensual');
    expect($m->cantidad->milesimas)->toBe(-1000)->and($m->tipo)->toBe(T::Conteo);
    expect($this->inv->contar('k3', 'P1', $this->bodega, Cantidad::unidades(9), 'Conteo mensual'))->toBeNull();
});

it('sin reservas, físico y disponible coinciden', function () {
    $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(10), 'Inicial');
    expect($this->inv->reservado('P1', $this->bodega)->milesimas)->toBe(0)
        ->and($this->inv->fisico('P1', $this->bodega)->milesimas)->toBe(10000);
});

it('el stock de otro tenant no se ve', function () {
    $this->inv->mover('k1', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inicial');
    Arranque::conTenant('B');
    expect(Movimiento::query()->count())->toBe(0);
});
```

### Pasos
Rojo, verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh nucleo-inventario 2` sobre `MovimientosTest.php`. Commit: `feat(inventario): movimientos tipados con saldo, motivo, política de negativo y aviso de stock bajo`.

## Tarea 3 — Costeo, proveedores y compras con recepción parcial

**Archivos:**
- Migraciones:
  - `0005_create_inv_proveedores_table.php`: `ulid id`, `tenant_id`, `nombre string(160)`, `rut text nullable`, `rut_hash string(80) nullable`, `correo text nullable`, `correo_hash string(80) nullable`, `telefono text nullable`, `contacto text nullable`, `notas text nullable`, timestamps, `unique(tenant_id, rut_hash)`.
  - `0006_create_inv_compras_table.php`: `ulid id`, `tenant_id`, `numero unsignedInteger`, `proveedor_id` (FK), `referencia string(100)`, `estado string(16)`, timestamps, `unique(tenant_id, numero)`.
  - `0007_create_inv_compra_lineas_table.php`: `ulid id`, `compra_id` (FK), `articulo_id`, `cantidad bigint`, `recibido bigint default 0`, `costo bigint`.
  - `0008_create_inv_recepciones_table.php`: `ulid id`, `tenant_id`, `compra_id`, `bodega_id`, `referencia string(100) nullable`, `ocurrio_en`.
- `src/Modelos/Proveedor.php`: `rut`, `correo`, `telefono`, `contacto` y `notas` con `CifradoCast`; `nombre` en claro (razón social de la empresa); `TieneCamposBuscables` con `['rut' => 'rut', 'correo' => 'correo']`.
- `src/Modelos/Compra.php` y `CompraLinea.php`. `Compra.estado` ∈ `pendiente|parcial|recibida|cancelada`. Lo **deriva el servicio**, sin máquina declarativa: la recepción parcial depende de sumas que las guardas v1 no pueden calcular.
- `src/Costeo.php`: `nuevoCosto(?Dinero $costoActual, Cantidad $saldoTotalPrevio, Cantidad $entrada, Dinero $costoEntrada): Dinero`, con un `match ($metodo)`, donde `$metodo = $catalogo->metodoCosteo($articuloId) ?? config('inventario.costeo')`; la firma recibe además `string $metodo` desde el servicio de compras:
  - `ultimo` → `$costoEntrada`;
  - `promedio_ponderado` → si `$costoActual` es null o `saldoTotalPrevio <= 0`, `$costoEntrada`; si no, `redondeoMitadArriba((saldo*costoActual + entrada*costoEntrada) / (saldo+entrada))` con enteros y `intdiv`, sin float;
  - cualquier otro valor → `\LogicException`.
- `src/Compras.php`:
  - `crear(string $proveedorId, string $referencia, array $lineas): Compra`. Las líneas son `[articulo_id, Cantidad, Dinero costo]`.
    - Exige al menos una línea y ningún artículo duplicado («Producto inválido o duplicado»).
    - Exige referencia no vacía.
    - Si existe otra compra no cancelada del mismo proveedor con la misma referencia: `InventarioException('El documento ya está registrado para este proveedor')`.
    - El número es correlativo por tenant: `app(Secuencias::class)->siguiente('inv.compra')`, dentro de la transacción de `crear` (respuesta a dev-6a H4). Nada de `max()+1` con `lockForUpdate`, que sobre un tenant sin compras toma un *gap lock*.
    - Estado inicial `pendiente`.
  - `recibir(string $clave, string $compraId, string $bodegaId, array $cantidadesPorLinea, ?string $referencia = null): Compra`, idempotente. Si la compra está `recibida`, `InventarioException('La compra ya fue recibida')`; si está `cancelada`, `InventarioException('La compra está cancelada')`. Por cada línea:
    - si la cantidad supera `cantidad − recibido`, `InventarioException('La recepción supera lo pendiente')`, y **nada** se aplica, tampoco las otras líneas;
    - `Inventario::mover(T::Compra, +cantidad, costo de la línea, referencia Compra)` (con clave derivada `"{$clave}:{$lineaId}"`);
    - actualiza `inv_costos` con `Costeo::nuevoCosto`, usando como saldo previo el `total()` **antes** de mover;
    - `recibido += cantidad`.
    - El estado queda `recibida` si todas las líneas están completas y `parcial` si no.
  - `cancelar(string $compraId): Compra`: solo si está `pendiente`, sin nada recibido. Si no, `InventarioException('No se puede cancelar una compra con recepciones')`.
  - `costo(string $articuloId): ?Dinero`.

### Test de aceptación — `tests/Generador/Modulos/Inventario/ComprasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Inventario\Bodegas;
use Hefesto\Modulos\Inventario\Compras;
use Hefesto\Modulos\Inventario\Inventario;
use Hefesto\Modulos\Inventario\InventarioException;
use Hefesto\Modulos\Inventario\Modelos\Proveedor;
use Hefesto\Modulos\Inventario\TipoMovimiento as T;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Tests\Generador\Modulos\Inventario\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Queue::fake();
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('k', 32))]]);
    $this->bodega = app(Bodegas::class)->principal()->id;
    $this->inv = app(Inventario::class);
    $this->compras = app(Compras::class);
    $this->proveedor = Proveedor::create(['nombre' => 'Distribuidora de prueba', 'rut' => '76.086.428-5', 'correo' => 'test@example.com'])->id;
});

it('POS: 48 a 1050 más 12 a 1550 dejan 60 a costo promedio 1150', function () {
    config(['inventario.costeo' => 'promedio_ponderado']);
    $this->inv->mover('ini', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(48), 'Inicial');
    DB::table('inv_costos')->insert(['tenant_id' => 'A', 'articulo_id' => 'P1', 'costo' => 1050]);
    $c = $this->compras->crear($this->proveedor, 'OC-001', [['P1', Cantidad::unidades(12), Dinero::clp(1550)]]);
    $c = $this->compras->recibir('r1', $c->id, $this->bodega, [$c->lineas->first()->id => Cantidad::unidades(12)]);
    expect($c->estado)->toBe('recibida')
        ->and($this->inv->total('P1')->milesimas)->toBe(60000)
        ->and($this->compras->costo('P1')->clp)->toBe(1150);
    expect(fn () => $this->compras->recibir('r2', $c->id, $this->bodega, [$c->lineas->first()->id => Cantidad::unidades(1)]))
        ->toThrow(InventarioException::class, 'La compra ya fue recibida');
});

it('POS: la misma referencia del mismo proveedor se rechaza', function () {
    $this->compras->crear($this->proveedor, 'OC-001', [['P1', Cantidad::unidades(12), Dinero::clp(1550)]]);
    $this->compras->crear($this->proveedor, 'OC-001', [['P1', Cantidad::unidades(1), Dinero::clp(100)]]);
})->throws(InventarioException::class, 'El documento ya está registrado para este proveedor');

it('taller: recibir 2 de 5 queda parcial; 4 supera lo pendiente; 3 completa; 1 más falla', function () {
    config(['inventario.costeo' => 'ultimo']);
    $this->inv->mover('ini', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inicial');
    $c = $this->compras->crear($this->proveedor, 'F-77', [['P1', Cantidad::unidades(5), Dinero::clp(20000)]]);
    $linea = $c->lineas->first()->id;

    $c = $this->compras->recibir('r1', $c->id, $this->bodega, [$linea => Cantidad::unidades(2)]);
    expect($this->inv->total('P1')->milesimas)->toBe(10000)->and($c->estado)->toBe('parcial')
        ->and($this->compras->costo('P1')->clp)->toBe(20000);

    expect(fn () => $this->compras->recibir('r2', $c->id, $this->bodega, [$linea => Cantidad::unidades(4)]))
        ->toThrow(InventarioException::class, 'La recepción supera lo pendiente');
    expect($this->inv->total('P1')->milesimas)->toBe(10000);

    $c = $this->compras->recibir('r3', $c->id, $this->bodega, [$linea => Cantidad::unidades(3)]);
    expect($this->inv->total('P1')->milesimas)->toBe(13000)->and($c->estado)->toBe('recibida');

    expect(fn () => $this->compras->recibir('r4', $c->id, $this->bodega, [$linea => Cantidad::unidades(1)]))
        ->toThrow(InventarioException::class, 'La compra ya fue recibida');
});

it('si una línea supera lo pendiente no se aplica ninguna', function () {
    $c = $this->compras->crear($this->proveedor, 'F-78', [['P1', Cantidad::unidades(2), Dinero::clp(100)], ['P2', Cantidad::unidades(2), Dinero::clp(100)]]);
    [$l1, $l2] = $c->lineas->pluck('id')->all();
    expect(fn () => $this->compras->recibir('r1', $c->id, $this->bodega, [$l1 => Cantidad::unidades(1), $l2 => Cantidad::unidades(3)]))
        ->toThrow(InventarioException::class, 'La recepción supera lo pendiente');
    expect($this->inv->total('P1')->milesimas)->toBe(0)->and($this->inv->total('P2')->milesimas)->toBe(0);
});

it('cancelar solo sin recepciones', function () {
    $c = $this->compras->crear($this->proveedor, 'F-79', [['P1', Cantidad::unidades(2), Dinero::clp(100)]]);
    $this->compras->recibir('r1', $c->id, $this->bodega, [$c->lineas->first()->id => Cantidad::unidades(1)]);
    $this->compras->cancelar($c->id);
})->throws(InventarioException::class, 'No se puede cancelar una compra con recepciones');

it('el RUT del proveedor queda cifrado y se busca por hash', function () {
    $crudo = DB::table('inv_proveedores')->where('id', $this->proveedor)->value('rut');
    expect($crudo)->not->toContain('76')
        ->and(Proveedor::query()->buscarPor('rut', '760864285')->pluck('id')->all())->toBe([$this->proveedor]);
});

it('numera las compras con la secuencia del tenant', function () {
    $a = $this->compras->crear($this->proveedor, 'N-1', [['P1', Cantidad::unidades(1), Dinero::clp(100)]]);
    $b = $this->compras->crear($this->proveedor, 'N-2', [['P1', Cantidad::unidades(1), Dinero::clp(100)]]);
    expect([$a->numero, $b->numero])->toBe([1, 2])
        ->and(DB::table('com_secuencias')->where('tenant_id', 'A')->where('clave', 'inv.compra')->value('siguiente'))->toEqual(3);
    Arranque::conTenant('B');
    $otro = Proveedor::create(['nombre' => 'Otro proveedor']);
    expect($this->compras->crear($otro->id, 'N-1', [['P1', Cantidad::unidades(1), Dinero::clp(100)]])->numero)->toBe(1);
});

it('el costeo promedio con saldo previo cero toma el costo de entrada', function () {
    config(['inventario.costeo' => 'promedio_ponderado']);
    $c = $this->compras->crear($this->proveedor, 'F-80', [['P2', Cantidad::desdeTexto('0,5'), Dinero::clp(3000)]]);
    $this->compras->recibir('r1', $c->id, $this->bodega, [$c->lineas->first()->id => Cantidad::desdeTexto('0,5')]);
    expect($this->compras->costo('P2')->clp)->toBe(3000);
});
```

El RUT 76.086.428-5 debe ser válido según `Hefesto\Chile\Rut::validateStrict`. Si no lo es, el constructor lo reemplaza por otro RUT de empresa válido y lo anota en `reporte.md`.

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-inventario 3` sobre `ComprasTest.php`. Commit: `feat(inventario): proveedores cifrados, compras con recepción parcial y costeo promedio o último`.

## Tarea 4 — Reservar (una o varias líneas), liberar, consumir la reserva y trasladar entre bodegas

**Archivos:**
- `Inventario::reservar(string $clave, string $articuloId, string $bodegaId, Cantidad $cantidad, string $referenciaTipo, string $referenciaId): Movimiento`. Es un movimiento `reserva` con delta negativo; aplica la política de negativo («Stock insuficiente»).
- **Pendiente de una referencia**, regla común de `liberar` y `consumirReserva`: por cada `(articulo_id, bodega_id)` de la referencia, `pendiente = −Σ cantidad` de sus movimientos `reserva` y `liberacion`. Solo cuentan los pares con `pendiente > 0`, en orden ascendente de `(articulo_id, bodega_id)`. La búsqueda toma `lockForUpdate` sobre esos movimientos y bloquea las existencias en ese mismo orden.
- `Inventario::liberar(string $clave, string $referenciaTipo, string $referenciaId): int`:
  - por cada par con pendiente, crea una `liberacion` positiva por `pendiente`, en la misma bodega;
  - devuelve cuántas liberó; **una segunda llamada devuelve 0 y no mueve nada**. Lo mismo pasa después de `consumirReserva`.
- `Inventario::reservarTodo(string $clave, list<array{articulo_id:string, bodega_id:string, cantidad:Cantidad}> $lineas, string $referenciaTipo, string $referenciaId): list<Movimiento>` (respuesta a dev-6a #17; decisión 9):
  - lista vacía o una cantidad ≤ 0: `\InvalidArgumentException`. Cada artículo debe existir y controlar stock, igual que en `mover`;
  - **suma** las líneas repetidas por `(articulo_id, bodega_id)` y las **ordena** ascendente por ese par. El orden de los candados lo fija la pieza, no la vertical, para evitar deadlocks entre dos pedidos;
  - todo dentro de **una** `Idempotencia::ejecutar($clave, …)` y una transacción. Toma las existencias, una por una en ese orden, con el patrón del Diagnóstico. **Ninguna** lectura de `inv_existencias` se hace en el orden de entrada;
  - calcula **todos** los faltantes antes de escribir (sin `permitir_negativo`: `disponible < pedido`). Si hay alguno, lanza `StockInsuficiente` («Stock insuficiente») con `faltantes()` = la lista completa (`articulo_id`, `bodega_id`, `pedido` y `disponible` en milésimas), sin crear ningún movimiento;
  - si no hay faltantes, crea un movimiento `reserva` negativo por par y los devuelve en ese orden. La repetición idempotente devuelve los mismos movimientos (el resultado guardado es la lista de ids, que se relee).
- `Inventario::consumirReserva(string $clave, string $referenciaTipo, string $referenciaId): list<Movimiento>` (respuesta a dev-6a #18; decisión 9):
  - dentro de `Idempotencia::ejecutar` y una transacción, por cada par con pendiente crea:
    - una `liberacion` (+pendiente);
    - una `venta` (−pendiente) con `costo_unitario` = el costo vigente de `inv_costos` del artículo (null si no hay), y la misma referencia.
  - El neto sobre la existencia es 0, así que no hay doble descuento, y el kardex muestra la venta con su costo.
  - Devuelve `[liberacion, venta, …]` por par; sin pendientes, `[]`.
  - El consumo parcial queda fuera hasta que una vertical lo pida.
- `TipoMovimiento` no cambia.
- `Inventario::trasladar(string $clave, string $articuloId, string $origenId, string $destinoId, Cantidad $cantidad, ?string $motivo = null): array{0:Movimiento,1:Movimiento}`:
  - origen igual a destino: `InventarioException('Origen y destino son la misma bodega')`;
  - cantidad ≤ 0: `InventarioException('La cantidad no puede ser cero')`;
  - en una sola transacción bloquea las dos existencias **en orden ascendente de `bodega_id`**, para evitar deadlocks;
  - crea dos movimientos `traslado`: −cantidad en el origen y +cantidad en el destino, con el mismo `traslado_id` (ULID nuevo);
  - el origen respeta la política de negativo.

### Test de aceptación — `tests/Generador/Modulos/Inventario/ReservasYTrasladosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Inventario\Bodegas;
use Hefesto\Modulos\Inventario\Inventario;
use Hefesto\Modulos\Inventario\InventarioException;
use Hefesto\Modulos\Inventario\Modelos\Movimiento;
use Hefesto\Modulos\Inventario\StockInsuficiente;
use Hefesto\Modulos\Inventario\TipoMovimiento as T;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Tests\Generador\Modulos\Inventario\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Queue::fake();
    $this->bodega = app(Bodegas::class)->principal()->id;
    $this->inv = app(Inventario::class);
    $this->inv->mover('ini', 'P1', $this->bodega, T::Ajuste, Cantidad::unidades(8), 'Inicial');
});

function lineaReserva(string $articulo, string $bodega, int $unidades): array
{
    return ['articulo_id' => $articulo, 'bodega_id' => $bodega, 'cantidad' => Cantidad::unidades($unidades)];
}

it('taller: reservar 1 deja 7, liberar devuelve 8 y liberar de nuevo no restituye', function () {
    $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(1), 'orden', 'O-1');
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(7000);
    expect($this->inv->liberar('l1', 'orden', 'O-1'))->toBe(1);
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000);
    expect($this->inv->liberar('l2', 'orden', 'O-1'))->toBe(0);
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000)
        ->and(Movimiento::query()->count())->toBe(3);
});

it('taller: reservar más que el stock falla sin cambiar nada', function () {
    expect(fn () => $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(100), 'orden', 'O-2'))
        ->toThrow(InventarioException::class, 'Stock insuficiente');
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000)
        ->and(Movimiento::query()->count())->toBe(1);
});

it('traslada entre bodegas con dos movimientos enlazados', function () {
    $local = app(Bodegas::class)->crear('Local Centro')->id;
    [$sale, $entra] = $this->inv->trasladar('t1', 'P1', $this->bodega, $local, Cantidad::unidades(3), 'Reposición');
    expect($sale->traslado_id)->toBe($entra->traslado_id)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(5000)
        ->and($this->inv->existencia('P1', $local)->milesimas)->toBe(3000)
        ->and($this->inv->total('P1')->milesimas)->toBe(8000);
});

it('no traslada a la misma bodega ni más que el stock', function () {
    expect(fn () => $this->inv->trasladar('t1', 'P1', $this->bodega, $this->bodega, Cantidad::unidades(1)))
        ->toThrow(InventarioException::class, 'Origen y destino son la misma bodega');
    $local = app(Bodegas::class)->crear('Local Centro')->id;
    expect(fn () => $this->inv->trasladar('t2', 'P1', $this->bodega, $local, Cantidad::unidades(9)))
        ->toThrow(InventarioException::class, 'Stock insuficiente');
    expect($this->inv->existencia('P1', $local)->milesimas)->toBe(0);
});

it('la reserva baja lo disponible pero no lo físico', function () {
    $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(3), 'pedido', 'PED-1');
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(5000)
        ->and($this->inv->reservado('P1', $this->bodega)->milesimas)->toBe(3000)
        ->and($this->inv->fisico('P1', $this->bodega)->milesimas)->toBe(8000);
});

it('con una reserva pendiente, contar lo mismo que hay físicamente no genera ajuste', function () {
    $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(3), 'pedido', 'PED-1');
    expect($this->inv->contar('c1', 'P1', $this->bodega, Cantidad::unidades(8), 'Conteo mensual'))->toBeNull()
        ->and(Movimiento::query()->where('tipo', T::Conteo->value)->count())->toBe(0)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(5000);
    $m = $this->inv->contar('c2', 'P1', $this->bodega, Cantidad::unidades(7), 'Conteo mensual');
    expect($m->cantidad->milesimas)->toBe(-1000)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(4000)
        ->and($this->inv->reservado('P1', $this->bodega)->milesimas)->toBe(3000);
});

it('reservarTodo: si una línea no alcanza no reserva nada y lista ese faltante', function () {
    $this->inv->mover('ini2', 'P2', $this->bodega, T::Ajuste, Cantidad::unidades(1), 'Inicial');
    try {
        $this->inv->reservarTodo('rt1', [lineaReserva('P1', $this->bodega, 2), lineaReserva('P2', $this->bodega, 5)], 'pedido', 'PED-2');
        $this->fail('debió lanzar StockInsuficiente');
    } catch (StockInsuficiente $e) {
        expect($e->getMessage())->toBe('Stock insuficiente')
            ->and($e)->toBeInstanceOf(InventarioException::class)
            ->and($e->faltantes())->toBe([['articulo_id' => 'P2', 'bodega_id' => $this->bodega, 'pedido' => 5000, 'disponible' => 1000]]);
    }
    expect($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(8000)
        ->and(Movimiento::query()->where('tipo', T::Reserva->value)->count())->toBe(0);
});

it('reservarTodo suma líneas repetidas y es idempotente', function () {
    $lineas = [lineaReserva('P1', $this->bodega, 2), lineaReserva('P1', $this->bodega, 1)];
    $a = $this->inv->reservarTodo('rt1', $lineas, 'pedido', 'PED-3');
    $b = $this->inv->reservarTodo('rt1', $lineas, 'pedido', 'PED-3');
    expect($a)->toHaveCount(1)
        ->and($a[0]->cantidad->milesimas)->toBe(-3000)
        ->and(array_map(fn (Movimiento $m) => $m->id, $b))->toBe(array_map(fn (Movimiento $m) => $m->id, $a))
        ->and($this->inv->reservado('P1', $this->bodega)->milesimas)->toBe(3000);
});

it('reservarTodo toma los candados en orden de artículo sin importar el orden de entrada', function () {
    $this->inv->mover('ini2', 'P2', $this->bodega, T::Ajuste, Cantidad::unidades(5), 'Inicial');
    $orden = function (array $lineas, string $clave, string $ref): array {
        DB::flushQueryLog();
        DB::enableQueryLog();
        $this->inv->reservarTodo($clave, $lineas, 'pedido', $ref);
        DB::disableQueryLog();
        $vistos = [];
        foreach (DB::getQueryLog() as $q) {
            if (str_starts_with(strtolower(ltrim($q['query'])), 'select') && str_contains($q['query'], 'inv_existencias')) {
                foreach ($q['bindings'] as $valor) {
                    if (in_array($valor, ['P1', 'P2'], true) && ! in_array($valor, $vistos, true)) {
                        $vistos[] = $valor;
                    }
                }
            }
        }

        return $vistos;
    };
    expect($orden([lineaReserva('P2', $this->bodega, 1), lineaReserva('P1', $this->bodega, 1)], 'o1', 'PED-4'))->toBe(['P1', 'P2'])
        ->and($orden([lineaReserva('P1', $this->bodega, 1), lineaReserva('P2', $this->bodega, 1)], 'o2', 'PED-5'))->toBe(['P1', 'P2']);
});

it('consumirReserva convierte la reserva en venta con el costo vigente sin descontar dos veces', function () {
    DB::table('inv_costos')->insert(['tenant_id' => 'A', 'articulo_id' => 'P1', 'costo' => 1050]);
    $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(3), 'pedido', 'PED-6');
    $movs = $this->inv->consumirReserva('k1', 'pedido', 'PED-6');
    expect($movs)->toHaveCount(2)
        ->and($movs[0]->tipo)->toBe(T::Liberacion)->and($movs[0]->cantidad->milesimas)->toBe(3000)
        ->and($movs[1]->tipo)->toBe(T::Venta)->and($movs[1]->cantidad->milesimas)->toBe(-3000)
        ->and($movs[1]->costo_unitario?->clp)->toBe(1050)
        ->and($movs[1]->referencia_id)->toBe('PED-6')
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(5000)
        ->and($this->inv->reservado('P1', $this->bodega)->milesimas)->toBe(0)
        ->and($this->inv->fisico('P1', $this->bodega)->milesimas)->toBe(5000);
    expect($this->inv->liberar('l1', 'pedido', 'PED-6'))->toBe(0);
});

it('consumir dos veces no mueve nada', function () {
    $this->inv->reservar('r1', 'P1', $this->bodega, Cantidad::unidades(2), 'pedido', 'PED-7');
    $this->inv->consumirReserva('k1', 'pedido', 'PED-7');
    $total = Movimiento::query()->count();
    expect($this->inv->consumirReserva('k2', 'pedido', 'PED-7'))->toBe([])
        ->and(Movimiento::query()->count())->toBe($total)
        ->and($this->inv->existencia('P1', $this->bodega)->milesimas)->toBe(6000);
});
```

> El orden de los candados se comprueba por el orden de las consultas registradas, porque SQLite no ejecuta `FOR UPDATE`. El deadlock real entre dos pedidos con líneas cruzadas lo cubre el CI con MariaDB.

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-inventario 4` sobre `ReservasYTrasladosTest.php`. Commit: `feat(inventario): reservas multilínea con faltantes, consumo de la reserva al despachar y traslado entre bodegas`.

## Tarea 5 — Habilidades (Gates) de inventario

**Archivos:**
- `src/Autorizacion/ResuelveHabilidades.php`: interface `permite(Authenticatable $usuario, string $habilidad): bool`.
- `src/Autorizacion/DenegarTodo.php`: devuelve siempre `false`. Es el enlace por omisión (`bindIf`), para fallar cerrado.
- El provider define con `Gate::define` cada habilidad de `Inventario::HABILIDADES = ['inventario.ver', 'inventario.ajustar', 'inventario.recibir', 'inventario.trasladar', 'inventario.comprar']`, y cada una delega en `ResuelveHabilidades`. La vertical enlaza su implementación (mapeo a los roles `owner`/`manager` de U2).
- Los servicios **no** chequean Gates (los llama la vertical o un recurso Filament, que sí autorizan); el README lo dice.

### Test de aceptación — `tests/Generador/Modulos/Inventario/HabilidadesTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Inventario\Autorizacion\ResuelveHabilidades;
use Hefesto\Modulos\Inventario\Inventario;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\Gate;
use Tests\Generador\Modulos\Inventario\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->usuario = (new User)->forceFill(['id' => 1]);
});

it('declara las cinco habilidades y por omisión las niega todas', function () {
    expect(Inventario::HABILIDADES)->toBe(['inventario.ver', 'inventario.ajustar', 'inventario.recibir', 'inventario.trasladar', 'inventario.comprar']);
    foreach (Inventario::HABILIDADES as $h) {
        expect(Gate::has($h))->toBeTrue()
            ->and(Gate::forUser($this->usuario)->allows($h))->toBeFalse();
    }
});

it('delega en el resolutor que enlace la vertical', function () {
    app()->instance(ResuelveHabilidades::class, new class implements ResuelveHabilidades {
        public function permite(Authenticatable $usuario, string $habilidad): bool
        {
            return $habilidad === 'inventario.recibir';
        }
    });
    expect(Gate::forUser($this->usuario)->allows('inventario.recibir'))->toBeTrue()
        ->and(Gate::forUser($this->usuario)->allows('inventario.ajustar'))->toBeFalse();
});
```

### Pasos
Igual que en la Tarea 2, con `verificar.sh nucleo-inventario 5` sobre `HabilidadesTest.php`. Commit: `feat(inventario): habilidades declaradas como Gates, negadas por omisión`.

## Verificación final

- `bash $S/verificar.sh nucleo-inventario final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Inventario tests/Generador/Modulos/Comun'`
- `bash $S/verificar.sh nucleo-inventario final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-inventario final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-inventario final 'universal-pattern-detector --with-semgrep .'`

La concurrencia real (dos procesos que mueven la misma existencia) la cubre el CI con MariaDB y Postgres en el plan de integración de las piezas. En local no hay docker por la regla de carga.

## Fuera de alcance

- Ítems serializados como stock, cuentas por pagar y pagos a proveedores (POS `advanced.ts:24`), y listas de precio.
- Recursos Filament de inventario: van con la primera vertical que los muestre, sobre `ExtensionesDeRecurso`.
- FK y migraciones de `articulos`: el enlace es por el contrato `CatalogoDeInventario`.
- El mapeador del importador (`inventory|movements|suppliers|purchases`) y la existencia inicial como `conteo`: entran con el plan de `importador`.
- Consumo parcial de una reserva y costo copiado en la línea del documento (respuesta a dev-6a #14: el costo de lo vendido sale del movimiento `venta`).
- Módulo `archivos` (pedido #3 de dev-6a): plan aparte.
- Docker, navegador, subir el cupo de carga-segura, `pkill -f` y `.env`.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
