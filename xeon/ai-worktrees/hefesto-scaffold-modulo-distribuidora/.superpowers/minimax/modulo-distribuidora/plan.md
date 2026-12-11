# Plan

> Crítica: Copilot ronda 1 con 8 objeciones, todas resueltas (ver sección al final). Gemini sin arnés; DeepSeek sin saldo.

**Módulo distribuidora, ola 1: dominio puro, máquina del pedido e importador sin escritura (carril `distribuidora-ola1`)**

Fuentes:
- Spec: `/home/cesar/Dev/reports/personal/specs-nucleo/2026-12-01-modulo-distribuidora-design.md` (§2.3, §4.4, §4.5, §4.6, §4.7, §10.1, §12 R7).
- Revisión: `revision-mantenciones-distribuidora-soporte-20261201.md` §4.2 (qué se puede construir ya).
- Pedidos a piezas comunes: `pedidos-a-piezas-comunes-20261201.md`.
- Anexos D y E de la spec de piezas comunes (PC): `/home/cesar/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md:437-463`.

Worktree: `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora`, rama `feature/modulo-distribuidora`.

## Diagnóstico

**Base y versiones**
- El worktree está en `a62d497a`, el mismo commit que `origin/develop` (`git log`). No hay `git fetch`, así que puede estar atrasado respecto de GitHub.
- `composer.json:15` exige `php ^8.4`; `:22` `laravel/framework ^13.0`; `:20` `hefesto/laravel-shared ^0.1`; `:36` `larastan/larastan ^3.10`; `:43` `pestphp/pest ^4.7`.
- `CLAUDE.md:417-427` confirma contra `composer.lock`: Laravel `v13.42.0`, Filament `v5.10.1`, laravel-shared `0.1.0`. `CLAUDE.md:82`: el runtime es PHP 8.5.
- `package.json:11-20`: ni React ni Inertia. Esta ola no toca JS.

**Piezas comunes: ninguna existe en develop**
- La búsqueda de `FuenteDeDatosDelCliente|CatalogoDeInventario|Cobrable|ArchivoEmitido|PerteneceATenant|metodoCosteo` en `app/ packages/ presets/ config/ database/` da 0 resultados.
- `presets/modulos/` no existe.
- `comun` vive solo en la rama `feature/nucleo-piezas-comunes-spec`, sin mergear: `35f8a89c` a `d1fed650`, con `presets/modulos/comun/src/Tenancy/PerteneceATenant.php` y `src/Dinero/Dinero.php`.
- `clientes`, `articulos`+`documentos`, `caja` e `inventario` solo tienen plan en `.superpowers/minimax/nucleo-*`. `importador` y `agenda` no tienen plan.
- Por eso `CatalogoDeInventario::metodoCosteo`, `Cobrable`, `FuenteDeDatosDelCliente` y `doc_archivos`/`ArchivoEmitido::delTitular()` (anexo E, `:457-462`) son **dependencias, no código de esta ola**.

**Por qué las migraciones `dis_*` no entran en esta ola**
- Todas llevan `tenant_id` con `PerteneceATenant` (spec §4.1).
- Casi todas llevan FK a `cli_clientes`, `art_articulos` o `doc_documentos`, y esas tablas no existen.
- La revisión llega a la misma conclusión (§4, «las migraciones `man_*`, `dis_*` y `sop_*` no entran»).

**Paquete `hefesto-php` (en develop, no viaja al proyecto generado)**
- `packages/hefesto-php/src/Chile/Iva.php:14-27`: `fromNet` redondea mitad hacia arriba con enteros.
- `Checkout.php:14`: `lineTotal(precio, cantidadMilesimas)`.
- `Rut.php:115`: `validateStrict`. `Rut.php:173`: `canonical()` da `cuerpo-dv`.
- `StateMachine/Machine.php:46`: `fromFile`. `:182-186`: prohíbe transiciones que salgan de un estado final.
- `TransitionValidator.php:13`: motivo mínimo de 10 caracteres. `:18-49`: orden de rechazo `invalid_from → role_denied → step_up → reason → guard_failed`.
- `GuardOp.php:9`: `eq`.

**Cómo cargan los tests y PHPStan**
- La app raíz no depende de `hefesto/php`. Ningún test raíz lo usa (`grep` en `tests/` → 0).
- `comun` resolvió esto con `tests/Generador/Modulos/Comun/Arranque.php` (registra prefijos PSR-4 en runtime) y un bloque `scanDirectories` en `phpstan.neon`. Ninguno de los dos está en develop.
- `phpstan.neon:5` fija nivel 8 y `:36` analiza `presets` entero. Sin `scanDirectories`, cualquier clase del módulo que use `Hefesto\Chile` falla el análisis.
- `tests/Pest.php:16-18`: `tests/Generador` usa `Tests\TestCase`.
- `generador/Registro/Registro.php:20` ignora carpetas sin `preset.json`, así que `presets/modulos/distribuidora` no aparece en el catálogo del generador.
- **El worktree tiene su propio `vendor/`**, copia del de develop. El `composer.lock` del checkout principal **no** coincide con develop, así que no se usa su `vendor/` ni para tests ni para PHPStan.
  - No se instala ni se actualiza nada: nada de `composer install`, `composer update` ni `composer require`.
  - `./vendor/bin/phpstan` existe en el worktree, pero **PHPStan ya no se corre en el Xeon**: lo corre el CI del PR (ver Reglas).
- **Regla del Xeon (César, 2-dic-2026): «nada de carga en este xeon nunca mas todo por github solo construccion de codigo».** `tools/dev/test-aislado.sh` y `carga-segura` ya no se usan en este plan (corren contenedores). En el Xeon solo se construye código. Pint, PHPStan nivel 8, la suite Pest completa y los candados del generador los corre el CI del PR (`.github/workflows/ci.yml`: Pint, PHPStan, migraciones y Pest completo con MariaDB). Localmente, por tarea, solo `./vendor/bin/pest <un archivo de tests/Generador/Modulos/Distribuidora>` (pruebas de dominio puras, sin base ni servicios; ninguna tarea de este plan usa base) y `php -l`.

**Forma de datos del origen (MVP `hefesto-distribuidora`)**
- Respaldo `{format:'hefesto-distribuidora', schemaVersion:1, ...}`, o envuelto en `{state}` (`lib/transfer.ts:2`).
- Colecciones: `settings`, `customers`, `inventory`, `suppliers`, `orders` (con `lines`, `payments` e `history` dentro), `purchases`, `routes`, `movements`, `audit`.
- Se guarda en la tabla `hefesto_distribuidora_states` (Supabase) o en `distribuidora(owner,data,revision)` en D1 (spec §2.1). Esta ola solo lee el archivo de respaldo ya decodificado.

**Reglas del MVP verificadas en archivo**
- `lib/domain.ts:1`: estados.
- `:4-5`: `net`, y `total = Math.round(net*1.19)`.
- `:6-7`: `paid` y `debt` (excluye Borrador y Cancelado, `max(0, …)`).
- `:8`: `priceFor = Math.round(price*(1-d/100))`.
- `:10`: el `seed()` trae en `settings` un correo de dominio comercial de Hefesto y un móvil que puede ser real. **No se copia.**
- `:21`: pedido nuevo con número `max(2000, ids)+1` y vencimiento = entrega + `days`.
- `:22`: confirmar descuenta stock como «reserva».
- `:25`: pagos. `:26`: cancelar. `:29`: despachar. `:30`: entregar (guarda el receptor en `history`).
- `:33`: recepción de compra fija el último costo. `:34`: descuentos ≤ 80. `:35`: `audit.detail` lleva el nombre.
- `app/page.tsx:15`: `confirmed` = no Borrador ni Cancelado. `:27`: saldo vencido = Σ(total − pagado) con `due < hoy`.
- `tests/domain.test.mjs:3-6`.

**Contradicción entre la spec y PC**
- Spec §10.1 manda `history[]` a `com_transiciones`.
- PC anexo D P-7 (`:447`) lo corrige: va a las notas de la vertical. Este plan sigue a PC.

**Redondeo**
- IVA: el `round_half_up(neto×19/100)` de `Iva::fromNet` coincide con `floor(neto×1,19+0,5)` (que es `Math.round` en positivos). El caso borde es cuando la fracción es exactamente .5. Para neto < 10¹³, el error de `fl(1,19)` (≈5,3e-17·neto) es menor que medio ulp del producto (≈6,6e-17·neto), así que el doble cae justo en `k,5`. La Tarea 2 lo comprueba de 0 a 200 000.
- Precio con descuento: no hay garantía equivalente. R7 queda abierto para precios que no son múltiplos exactos. El importador no recalcula precios (usa los del JSON), así que no le afecta.
- Con los topes de «Topes y aritmética» (neto de pedido ≤ 10¹²) el neto queda siempre por debajo de 10¹³, así que `delNucleo` y `delMvp` **coinciden en todo pedido admisible**. Por eso el mapeador nunca produce `cuadra = false` con un respaldo que pasó `validar()`: la rama de descuadratura se prueba con la función pura `Cuadratura::calcular` y totales fabricados (Tarea 5), no con un respaldo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No en esta ola.** Son funciones puras sobre enteros, una máquina declarativa y un mapeador «respaldo → plan» sin variantes. La política de RUT tiene dos casos y no justifica un Strategy.
- El **Adapter** aparece en la ola 2: el escritor que traduce `PlanDeImportacion` a llamadas de `clientes`, `articulos`, `documentos`, `caja` e `inventario`. Se decide cuando esas piezas existan.

## Reglas para el constructor (valen en todas las tareas)

**Dónde se trabaja**
- Solo en `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora`. No toques `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte` ni `hefesto-piezas-comunes`.
- No toques `.env*`, `.githooks`, `composer.json`, `composer.lock` ni `package.json`.

**Qué no se crea**
- Pantallas, Filament, Livewire, Blade, Inertia, rutas, migraciones, modelos ni `config/distribuidora.php`. Un config nuevo dispara `LosConfigDeLosPresetsEstanEnLaPlantillaTest` y esta ola no lo necesita.

**Tests**
- **Nada de carga en el Xeon: solo los comandos locales literales de este plan.** Sin contenedores, sin `test-aislado.sh`, sin `carga-segura`, sin Pint, sin PHPStan, sin suites ni escáneres. Un archivo de test por comando de `pest`.
- El worktree trae `vendor/` propio (copia del de develop). Si `./vendor/bin/pest` no existe, **no se instala ni se actualiza nada** (ni `composer install` ni `composer update`): se escribe `.superpowers/minimax/modulo-distribuidora/bloqueo.md` con el error literal y se para (única excepción a no escribir bajo `.superpowers/`).

**Registro de verificaciones**
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora <N|final> [--rojo] '<comando>'`, con el comando literal.
- No renombres ni borres los tests de este plan.

**PHPStan y Pint**
- Los corre el CI del PR (nivel 8 completo, sin baseline nuevo ni `@phpstan-ignore`). Escribe el código con tipos completos y con el estilo de los archivos vecinos (`declare(strict_types=1)`, comillas simples, imports ordenados y usados).
- Si el CI del PR falla por el autoload o por `scanDirectories`, se corrige en una ronda posterior; el constructor no edita `phpstan.neon` más allá del bloque descrito en la Tarea 1.

**Topes y aritmética (valen para el validador, los cálculos y los tests)**
- Constantes en `src/Limites.php` (la crea la Tarea 2): `MONTO = 10¹²` (precios, costos, límites de crédito y pagos), `CANTIDAD = 10⁶` (qty, stock, mínimo, recibido), `ID_PEDIDO = 10⁹`, `NETO_PEDIDO = 10¹²`, `TOTAL_PEDIDO = 2·10¹²`, `SUMA_MAX = 10¹⁸`, `DIAS_CREDITO = 3650`. El exceso sale como código `:rango` en el validador y como `\InvalidArgumentException` en las clases de cálculo.
- `Limites::sumar(int $acumulado, int $sumando): int` suma solo no negativos ≤ `SUMA_MAX` y lanza `\InvalidArgumentException` si el resultado pasa de `SUMA_MAX`. Todo acumulador del módulo la usa.
- Con esos topes ninguna operación desborda int64 (máx. 9,22·10¹⁸): subtotal de línea = qty × precio ≤ 10⁶·10¹² = 10¹⁸; `PrecioPara` = precio × (10⁵ − dto) ≤ 10¹²·10⁵ = 10¹⁷; el subtotal de línea se compara con `NETO_PEDIDO` **antes** de llamar a `Checkout::lineTotal` (que multiplica por 1000: ≤ 10¹⁵); IVA = neto × 19 ≤ 1,9·10¹³; toda suma acumulada ≤ `SUMA_MAX` + 10¹⁸ = 2·10¹⁸; `deuda + total ≤ límite` se escribe `total <= limite && deuda <= limite - total` (resta de no negativos, sin suma); `max(ids) + 1 ≤ 10⁹ + 1`.
- Máquina y autorización: roles, estado y guardas de la máquina del pedido **se derivan del actor autenticado y del tenant**, nunca del cliente. La máquina no comprueba identidad ni veracidad de esos datos; su resultado no es una autorización suficiente por sí solo. Esto va en el README y en el PHPDoc de `EstadoPedido` (Tarea 1).

**Código**
- Namespace `Hefesto\Modulos\Distribuidora\` bajo `presets/modulos/distribuidora/src/`.
- `declare(strict_types=1)`, `final`, tipos de retorno explícitos y shapes en PHPDoc.
- Dinero en `int` CLP, porcentajes en milésimas, sin `float` salvo en `TotalesDePedido::delMvp`, que reproduce el MVP a propósito.
- Las funciones globales de los tests llevan el prefijo `distribuidora` para no chocar con otros archivos de Pest.

**Commits**
- Uno por tarea con `git commit --only -- <rutas>`, Conventional Commits en español, **sin Co-Authored-By ni atribución a IA** (convención del plan modelo).
- Sin push ni PR.

## Tarea 1: soporte de test, máquina del pedido y estados

**Orden TDD de esta tarea:** primero se crea el **soporte de test** (`Arranque`, el fixture sintético y el bloque de `phpstan.neon`), que queda **fuera del rojo**. Después se escribe el test y se corre: el rojo registrado es la ausencia de lo que la tarea implementa (`pedido.machine.json` y `EstadoPedido`), nunca la falta de `Arranque` o del fixture. Con el soporte hecho, el test del fixture (`FixtureSinteticoTest.php`) ya pasa en verde desde el principio; es esperado.

**Archivos de soporte (se crean primero)**
- `tests/Generador/Modulos/Distribuidora/Arranque.php`, `tests/Generador/Modulos/Distribuidora/fixtures/distribuidora-sintetico.json` y el bloque de `phpstan.neon`, descritos más abajo en esta misma tarea.

- `tests/Generador/Modulos/Distribuidora/fixtures/distribuidora-sintetico.json`, **tal cual**. Es sintético: correos `@demo.invalid` y teléfonos vacíos. No trae el correo ni el teléfono de `settings` del seed del MVP. Los precios de las líneas son los de la Tarea 2.

```json
{
  "format": "hefesto-distribuidora",
  "schemaVersion": 1,
  "demo": true,
  "settings": {"name": "Distribuidora Demo", "email": "ventas@demo.invalid", "phone": "", "address": "Bodega demo",
    "discounts": {"Estándar": 0, "Mayorista": 8, "Preferente": 15}},
  "customers": [
    {"id": "c1", "name": "Almacén Demo Uno", "contact": "Contacto Demo Uno", "rut": "11.111.111-1", "email": "contacto1@demo.invalid", "phone": "", "address": "Calle Demo 100", "zone": "Zona Oriente", "tier": "Mayorista", "creditLimit": 600000, "paymentTerm": "Crédito", "days": 15},
    {"id": "c2", "name": "Minimarket Demo Dos", "contact": "Contacto Demo Dos", "rut": "", "email": "contacto2@demo.invalid", "phone": "", "address": "Calle Demo 200", "zone": "Zona Poniente", "tier": "Preferente", "creditLimit": 1200000, "paymentTerm": "Crédito", "days": 30},
    {"id": "c3", "name": "Cafetería Demo Tres", "contact": "Contacto Demo Tres", "rut": "", "email": "contacto3@demo.invalid", "phone": "", "address": "Calle Demo 300", "zone": "Zona Centro", "tier": "Estándar", "creditLimit": 0, "paymentTerm": "Contado", "days": 0},
    {"id": "c4", "name": "Comercial Demo Cuatro", "contact": "Contacto Demo Cuatro", "rut": "", "email": "contacto4@demo.invalid", "phone": "", "address": "Calle Demo 400", "zone": "Zona Sur", "tier": "Mayorista", "creditLimit": 800000, "paymentTerm": "Crédito", "days": 15}
  ],
  "inventory": [
    {"id": "p1", "name": "Aceite vegetal 1 L", "sku": "AB-001", "category": "Abarrotes", "unit": "Caja de 12", "price": 24900, "cost": 17900, "stock": 48, "min": 12, "color": "gold"},
    {"id": "p2", "name": "Arroz grano largo 1 kg", "sku": "AB-002", "category": "Abarrotes", "unit": "Saco de 10", "price": 13900, "cost": 9800, "stock": 75, "min": 20, "color": "sand"},
    {"id": "p3", "name": "Agua mineral sin gas 600 ml", "sku": "BE-001", "category": "Bebidas", "unit": "Pack de 24", "price": 11900, "cost": 7900, "stock": 96, "min": 24, "color": "blue"},
    {"id": "p4", "name": "Detergente líquido 3 L", "sku": "AS-001", "category": "Aseo", "unit": "Caja de 4", "price": 28900, "cost": 19200, "stock": 8, "min": 12, "color": "purple"},
    {"id": "p5", "name": "Café molido selección 250 g", "sku": "CA-001", "category": "Cafetería", "unit": "Caja de 6", "price": 32900, "cost": 22500, "stock": 34, "min": 10, "color": "brown"},
    {"id": "p6", "name": "Toalla de papel doble hoja", "sku": "AS-002", "category": "Aseo", "unit": "Pack de 12", "price": 16900, "cost": 11500, "stock": 11, "min": 15, "color": "mint"},
    {"id": "p7", "name": "Bebida cola 1,5 L", "sku": "BE-002", "category": "Bebidas", "unit": "Pack de 6", "price": 8900, "cost": 6200, "stock": 64, "min": 18, "color": "red"},
    {"id": "p8", "name": "Azúcar blanca 1 kg", "sku": "AB-003", "category": "Abarrotes", "unit": "Saco de 10", "price": 11900, "cost": 8400, "stock": 52, "min": 15, "color": "sand"}
  ],
  "suppliers": [
    {"id": "s1", "name": "Proveedor Demo", "contact": "Contacto Demo Proveedor", "email": "proveedor@demo.invalid", "phone": ""}
  ],
  "orders": [
    {"id": "2058", "customerId": "c1", "status": "Preparación", "created": "2026-11-20", "delivery": "2026-11-21", "due": "2026-12-06", "address": "Calle Demo 100", "zone": "Zona Oriente", "paymentTerm": "Crédito", "notes": "Registro de demostración",
     "lines": [
       {"id": "l-2058-1", "productId": "p1", "name": "Aceite vegetal 1 L", "sku": "AB-001", "unit": "Caja de 12", "qty": 4, "price": 22908, "cost": 17900, "picked": true},
       {"id": "l-2058-2", "productId": "p2", "name": "Arroz grano largo 1 kg", "sku": "AB-002", "unit": "Saco de 10", "qty": 6, "price": 12788, "cost": 9800, "picked": false},
       {"id": "l-2058-3", "productId": "p3", "name": "Agua mineral sin gas 600 ml", "sku": "BE-001", "unit": "Pack de 24", "qty": 4, "price": 10948, "cost": 7900, "picked": false}],
     "payments": [{"id": "pg-2058-1", "amount": 50000, "method": "Efectivo", "reference": "", "date": "2026-11-20T15:00:00.000Z"}],
     "history": [{"date": "2026-11-20T12:00:00.000Z", "text": "Pedido de ejemplo creado"}]},
    {"id": "2057", "customerId": "c2", "status": "Confirmado", "created": "2026-11-20", "delivery": "2026-11-21", "due": "2026-12-21", "address": "Calle Demo 200", "zone": "Zona Poniente", "paymentTerm": "Crédito", "notes": "Registro de demostración",
     "lines": [
       {"id": "l-2057-1", "productId": "p4", "name": "Detergente líquido 3 L", "sku": "AS-001", "unit": "Caja de 4", "qty": 2, "price": 24565, "cost": 19200, "picked": false},
       {"id": "l-2057-2", "productId": "p6", "name": "Toalla de papel doble hoja", "sku": "AS-002", "unit": "Pack de 12", "qty": 3, "price": 14365, "cost": 11500, "picked": false},
       {"id": "l-2057-3", "productId": "p7", "name": "Bebida cola 1,5 L", "sku": "BE-002", "unit": "Pack de 6", "qty": 8, "price": 7565, "cost": 6200, "picked": false}],
     "payments": [],
     "history": [{"date": "2026-11-20T12:00:00.000Z", "text": "Pedido de ejemplo creado"}]},
    {"id": "2056", "customerId": "c3", "status": "Borrador", "created": "2026-11-20", "delivery": "2026-11-21", "due": "2026-11-21", "address": "Calle Demo 300", "zone": "Zona Centro", "paymentTerm": "Contado", "notes": "Registro de demostración",
     "lines": [
       {"id": "l-2056-1", "productId": "p5", "name": "Café molido selección 250 g", "sku": "CA-001", "unit": "Caja de 6", "qty": 2, "price": 32900, "cost": 22500, "picked": false},
       {"id": "l-2056-2", "productId": "p8", "name": "Azúcar blanca 1 kg", "sku": "AB-003", "unit": "Saco de 10", "qty": 2, "price": 11900, "cost": 8400, "picked": false}],
     "payments": [],
     "history": [{"date": "2026-11-20T12:00:00.000Z", "text": "Pedido de ejemplo creado"}]},
    {"id": "2055", "customerId": "c4", "status": "En ruta", "created": "2026-11-20", "delivery": "2026-11-21", "due": "2026-12-06", "address": "Calle Demo 400", "zone": "Zona Sur", "paymentTerm": "Crédito", "notes": "Registro de demostración",
     "lines": [
       {"id": "l-2055-1", "productId": "p1", "name": "Aceite vegetal 1 L", "sku": "AB-001", "unit": "Caja de 12", "qty": 3, "price": 22908, "cost": 17900, "picked": true},
       {"id": "l-2055-2", "productId": "p3", "name": "Agua mineral sin gas 600 ml", "sku": "BE-001", "unit": "Pack de 24", "qty": 6, "price": 10948, "cost": 7900, "picked": true}],
     "payments": [],
     "history": [{"date": "2026-11-20T12:00:00.000Z", "text": "Pedido de ejemplo creado"}]},
    {"id": "2054", "customerId": "c2", "status": "Entregado", "created": "2026-11-20", "delivery": "2026-11-21", "due": "2026-12-21", "address": "Calle Demo 200", "zone": "Zona Poniente", "paymentTerm": "Crédito", "notes": "Registro de demostración",
     "lines": [
       {"id": "l-2054-1", "productId": "p2", "name": "Arroz grano largo 1 kg", "sku": "AB-002", "unit": "Saco de 10", "qty": 5, "price": 11815, "cost": 9800, "picked": true},
       {"id": "l-2054-2", "productId": "p8", "name": "Azúcar blanca 1 kg", "sku": "AB-003", "unit": "Saco de 10", "qty": 4, "price": 10115, "cost": 8400, "picked": true}],
     "payments": [{"id": "pg-2054-1", "amount": 118447, "method": "Transferencia", "reference": "Pago de ejemplo", "date": "2026-11-21T18:00:00.000Z"}],
     "history": [{"date": "2026-11-21T17:00:00.000Z", "text": "Entrega recibida por Receptor Demo · GD-1001"}, {"date": "2026-11-20T12:00:00.000Z", "text": "Pedido de ejemplo creado"}],
     "deliveredAt": "2026-11-21T17:00:00.000Z", "receiver": "Receptor Demo", "deliveryReference": "GD-1001"}
  ],
  "purchases": [
    {"id": "pu1", "number": 1, "supplierId": "s1", "reference": "OC-1", "created": "2026-11-19T10:00:00.000Z", "status": "Parcial",
     "lines": [{"id": "pl1", "productId": "p4", "qty": 4, "cost": 19000, "received": 2}],
     "receipts": [{"date": "2026-11-19T16:00:00.000Z", "reference": "", "lines": [{"id": "pl1", "qty": 2}]}]}
  ],
  "routes": [
    {"id": "r1", "name": "Sur 01", "driver": "Conductor Demo", "vehicle": "Furgón 01", "date": "2026-11-21", "status": "En ruta", "orderIds": ["2055"]}
  ],
  "movements": [],
  "audit": [
    {"id": "a1", "date": "2026-11-20T12:00:00.000Z", "actor": "Administración", "action": "order", "reference": "2058", "detail": "Almacén Demo Uno"}
  ]
}
```


**Archivos**
- `presets/modulos/distribuidora/README.md`: qué trae la ola 1 (clases puras, máquina, importador sin escritura), qué falta (migraciones, Actions y escritor, bloqueados por `comun`, `clientes`, `articulos`, `documentos`, `caja` e `inventario`), y que el panel del personal se hará en Inertia + React en otra ola. Debe contener, literal, la frase «Los roles, el estado y las guardas de la máquina se derivan del actor autenticado y del tenant, nunca del cliente; el resultado de la máquina no es una autorización por sí solo.»
- `presets/modulos/distribuidora/resources/statemachine/pedido.machine.json`:

```json
{
  "format": "hefesto.statemachine/v1",
  "machine": "Pedido",
  "field": "estado",
  "initial": "borrador",
  "states": ["borrador", "confirmado", "en_preparacion", "despachado", "entregado", "cancelado"],
  "final": ["entregado", "cancelado"],
  "transitions": [
    {"name": "confirmar", "from": ["borrador"], "to": "confirmado", "allowedRoles": ["vendedor", "encargado", "dueno"],
     "guard": [{"field": "cliente_habilitado", "op": "eq", "value": true}, {"field": "cupo_suficiente", "op": "eq", "value": true}],
     "emitEvent": "pedido.confirmado"},
    {"name": "preparar", "from": ["confirmado"], "to": "en_preparacion", "allowedRoles": ["bodeguero", "encargado", "dueno"]},
    {"name": "despachar", "from": ["en_preparacion"], "to": "despachado", "allowedRoles": ["bodeguero", "encargado", "dueno"],
     "guard": [{"field": "todo_preparado", "op": "eq", "value": true}, {"field": "pago_contado_cubierto", "op": "eq", "value": true}],
     "emitEvent": "pedido.despachado"},
    {"name": "entregar", "from": ["despachado"], "to": "entregado", "allowedRoles": ["bodeguero", "encargado", "dueno"],
     "emitEvent": "pedido.entregado"},
    {"name": "cancelar", "from": ["borrador", "confirmado", "en_preparacion"], "to": "cancelado", "allowedRoles": ["vendedor", "encargado", "dueno"],
     "auditReasonRequired": true, "guard": [{"field": "sin_pagos", "op": "eq", "value": true}], "emitEvent": "pedido.cancelado"}
  ]
}
```

- `presets/modulos/distribuidora/src/Pedidos/EstadoPedido.php`: enum string.
  - Casos: `Borrador='borrador'`, `Confirmado='confirmado'`, `EnPreparacion='en_preparacion'`, `Despachado='despachado'`, `Entregado='entregado'`, `Cancelado='cancelado'`.
  - PHPDoc de la clase: debe incluir la misma frase del README («Los roles, el estado y las guardas de la máquina se derivan del actor autenticado y del tenant, nunca del cliente…»).
  - `public static function desdeMvp(string $estado): self`: `Borrador`, `Confirmado`, `Preparación`, `En ruta`, `Entregado`, `Cancelado`. Cualquier otro valor lanza `\InvalidArgumentException` con un mensaje fijo que **no contiene el valor recibido** (se prueba con `'Pagado'`).
  - `public function reserva(): string`: `ninguna`, `activa` o `consumida`.
  - `public function cuentaParaDeuda(): bool`: falso solo para borrador y cancelado (D4).
- `tests/Generador/Modulos/Distribuidora/Arranque.php`, namespace `Tests\Generador\Modulos\Distribuidora`:
  - `RUTA_MODULO = 'presets/modulos/distribuidora'`.
  - `RUTA_FIXTURE = 'tests/Generador/Modulos/Distribuidora/fixtures/distribuidora-sintetico.json'`.
  - `registrarAutoload()`: igual que el `Arranque` de `comun`. Registra `Hefesto\Modulos\Distribuidora\` → `RUTA_MODULO/src/` y `Hefesto\{Chile,Core,StateMachine}\` → `packages/hefesto-php/src/<X>/`, una sola vez.
  - `fixture(): array<string, mixed>`: `json_decode(…, true, 512, JSON_THROW_ON_ERROR)`. Lanza `RuntimeException` si el resultado no es un arreglo.
- `phpstan.neon`: si todavía no hay `scanDirectories`, agrega el bloque dentro de un marcador `# >>> sólo-en-el-scaffold … # <<< sólo-en-el-scaffold`, con `packages/hefesto-php/src/Chile`, `packages/hefesto-php/src/Core` y `packages/hefesto-php/src/StateMachine`. Es el mismo bloque que trae `comun` en su rama. **Si ya existe** porque `comun` se mergeó antes, no se duplica: se agrega solo la línea que falte.

Test (escribirlo primero, tal cual) en `tests/Generador/Modulos/Distribuidora/MaquinaDelPedidoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Distribuidora\Pedidos\EstadoPedido;
use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Hefesto\StateMachine\TransitionResult;
use Hefesto\StateMachine\TransitionValidator;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
    $this->maquina = Machine::fromFile(base_path(Arranque::RUTA_MODULO.'/resources/statemachine/pedido.machine.json'));
});

/**
 * @param  list<string>  $roles
 * @param  array<string, bool>  $payload
 */
function distribuidoraIntentar(Machine $maquina, string $desde, string $accion, array $roles, array $payload = [], ?string $motivo = null): TransitionResult
{
    return TransitionValidator::validate($maquina, $desde, $accion, $payload, new TransitionContext($roles, false, $motivo));
}

it('es una máquina válida con los estados del MVP traducidos', function (): void {
    expect($this->maquina->machine)->toBe('Pedido')
        ->and($this->maquina->field)->toBe('estado')
        ->and($this->maquina->initial)->toBe('borrador')
        ->and($this->maquina->states)->toBe(['borrador', 'confirmado', 'en_preparacion', 'despachado', 'entregado', 'cancelado'])
        ->and($this->maquina->final)->toBe(['entregado', 'cancelado'])
        ->and($this->maquina->states)->toBe(array_map(fn (EstadoPedido $e): string => $e->value, EstadoPedido::cases()));
});

it('recorre el camino feliz con los roles y guardas del spec', function (string $desde, string $accion, array $roles, array $payload, string $hacia, ?string $evento): void {
    $resultado = distribuidoraIntentar($this->maquina, $desde, $accion, $roles, $payload);

    expect($resultado->ok)->toBeTrue()
        ->and($resultado->to)->toBe($hacia)
        ->and($resultado->emitEvent)->toBe($evento);
})->with([
    'confirmar' => ['borrador', 'confirmar', ['vendedor'], ['cliente_habilitado' => true, 'cupo_suficiente' => true], 'confirmado', 'pedido.confirmado'],
    'preparar' => ['confirmado', 'preparar', ['bodeguero'], [], 'en_preparacion', null],
    'despachar' => ['en_preparacion', 'despachar', ['bodeguero'], ['todo_preparado' => true, 'pago_contado_cubierto' => true], 'despachado', 'pedido.despachado'],
    'entregar' => ['despachado', 'entregar', ['encargado'], [], 'entregado', 'pedido.entregado'],
]);

it('no confirma sin cupo o con el cliente bloqueado y nombra la guarda', function (array $payload, string $guarda): void {
    $resultado = distribuidoraIntentar($this->maquina, 'borrador', 'confirmar', ['encargado'], $payload);

    expect($resultado->ok)->toBeFalse()
        ->and($resultado->code)->toBe(TransitionErrorCode::GuardFailed)
        ->and($resultado->detail)->toBe($guarda);
})->with([
    'cupo excedido' => [['cliente_habilitado' => true, 'cupo_suficiente' => false], 'cupo_suficiente'],
    'cliente bloqueado' => [['cliente_habilitado' => false, 'cupo_suficiente' => true], 'cliente_habilitado'],
    'sin payload' => [[], 'cliente_habilitado'],
]);

it('no despacha sin preparar todo o con un contado impago', function (array $payload, string $guarda): void {
    $resultado = distribuidoraIntentar($this->maquina, 'en_preparacion', 'despachar', ['bodeguero'], $payload);

    expect($resultado->code)->toBe(TransitionErrorCode::GuardFailed)
        ->and($resultado->detail)->toBe($guarda);
})->with([
    'sin preparar' => [['todo_preparado' => false, 'pago_contado_cubierto' => true], 'todo_preparado'],
    'contado impago' => [['todo_preparado' => true, 'pago_contado_cubierto' => false], 'pago_contado_cubierto'],
    'sin payload' => [[], 'todo_preparado'],
]);

it('cancelar exige motivo de diez caracteres y que no haya pagos', function (): void {
    $corto = distribuidoraIntentar($this->maquina, 'confirmado', 'cancelar', ['encargado'], ['sin_pagos' => true], 'Desiste');
    $conPagos = distribuidoraIntentar($this->maquina, 'confirmado', 'cancelar', ['encargado'], ['sin_pagos' => false], 'El cliente desiste del pedido');
    $valido = distribuidoraIntentar($this->maquina, 'en_preparacion', 'cancelar', ['dueno'], ['sin_pagos' => true], 'El cliente desiste del pedido');

    expect($corto->code)->toBe(TransitionErrorCode::ReasonRequired)
        ->and($conPagos->code)->toBe(TransitionErrorCode::GuardFailed)
        ->and($conPagos->detail)->toBe('sin_pagos')
        ->and($valido->ok)->toBeTrue()
        ->and($valido->to)->toBe('cancelado')
        ->and($valido->emitEvent)->toBe('pedido.cancelado');
});

it('no cancela un pedido despachado ni entregado', function (string $estado): void {
    $resultado = distribuidoraIntentar($this->maquina, $estado, 'cancelar', ['dueno'], ['sin_pagos' => true], 'El cliente desiste del pedido');

    expect($resultado->code)->toBe(TransitionErrorCode::InvalidFrom);
})->with(['despachado', 'entregado']);

it('cada rol hace solo lo suyo', function (): void {
    $completo = ['cliente_habilitado' => true, 'cupo_suficiente' => true, 'todo_preparado' => true, 'pago_contado_cubierto' => true];

    expect(distribuidoraIntentar($this->maquina, 'borrador', 'confirmar', ['bodeguero'], $completo)->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(distribuidoraIntentar($this->maquina, 'confirmado', 'preparar', ['vendedor'])->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(distribuidoraIntentar($this->maquina, 'en_preparacion', 'despachar', ['vendedor'], $completo)->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(distribuidoraIntentar($this->maquina, 'despachado', 'entregar', ['vendedor'])->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(distribuidoraIntentar($this->maquina, 'borrador', 'cancelar', ['bodeguero'], ['sin_pagos' => true], 'El cliente desiste del pedido')->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(distribuidoraIntentar($this->maquina, 'borrador', 'confirmar', [], $completo)->code)->toBe(TransitionErrorCode::RoleDenied);
});

it('ninguna transición sale de un estado final ni vuelve a borrador', function (): void {
    foreach ($this->maquina->transitions as $transicion) {
        expect(array_intersect($transicion->from, ['entregado', 'cancelado']))->toBe([])
            ->and($transicion->to)->not->toBe('borrador');
    }

    expect(array_keys($this->maquina->transitions))->toBe(['confirmar', 'preparar', 'despachar', 'entregar', 'cancelar']);
});

it('traduce los estados del MVP y rechaza los desconocidos', function (): void {
    expect(EstadoPedido::desdeMvp('Borrador'))->toBe(EstadoPedido::Borrador)
        ->and(EstadoPedido::desdeMvp('Confirmado'))->toBe(EstadoPedido::Confirmado)
        ->and(EstadoPedido::desdeMvp('Preparación'))->toBe(EstadoPedido::EnPreparacion)
        ->and(EstadoPedido::desdeMvp('En ruta'))->toBe(EstadoPedido::Despachado)
        ->and(EstadoPedido::desdeMvp('Entregado'))->toBe(EstadoPedido::Entregado)
        ->and(EstadoPedido::desdeMvp('Cancelado'))->toBe(EstadoPedido::Cancelado)
        ->and(fn () => EstadoPedido::desdeMvp('Pagado'))->toThrow(InvalidArgumentException::class);
});

it('el mensaje del rechazo de un estado desconocido no repite el valor recibido', function (): void {
    try {
        EstadoPedido::desdeMvp('Pagado');
        $this->fail('Debió lanzar InvalidArgumentException');
    } catch (InvalidArgumentException $e) {
        expect($e->getMessage())->not->toBe('')->not->toContain('Pagado');
    }
});

it('el README y el PHPDoc dicen que roles, estado y guardas vienen del actor autenticado y del tenant', function (): void {
    $frase = 'se derivan del actor autenticado y del tenant, nunca del cliente';

    expect((string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/README.md')))->toContain($frase)
        ->and((string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/src/Pedidos/EstadoPedido.php')))->toContain($frase);
});

it('sabe qué estados reservan stock y cuáles cuentan como deuda', function (): void {
    $reservas = [];
    $deuda = [];
    foreach (EstadoPedido::cases() as $estado) {
        $reservas[$estado->value] = $estado->reserva();
        $deuda[$estado->value] = $estado->cuentaParaDeuda();
    }

    expect($reservas)->toBe([
        'borrador' => 'ninguna', 'confirmado' => 'activa', 'en_preparacion' => 'activa',
        'despachado' => 'consumida', 'entregado' => 'consumida', 'cancelado' => 'ninguna',
    ])->and($deuda)->toBe([
        'borrador' => false, 'confirmado' => true, 'en_preparacion' => true,
        'despachado' => true, 'entregado' => true, 'cancelado' => false,
    ]);
});
```

Test del fixture (soporte, verde desde el inicio) en `tests/Generador/Modulos/Distribuidora/FixtureSinteticoTest.php`:

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Distribuidora\Arranque;

it('el respaldo sintético no trae datos de contacto reales ni nombres que no sean de demostración', function (): void {
    $estado = Arranque::fixture();
    $correos = [$estado['settings']['email'], ...array_column($estado['customers'], 'email'), ...array_column($estado['suppliers'], 'email')];
    $telefonos = [$estado['settings']['phone'], ...array_column($estado['customers'], 'phone'), ...array_column($estado['suppliers'], 'phone')];
    $nombres = [$estado['settings']['name'], ...array_column($estado['customers'], 'name'), ...array_column($estado['customers'], 'contact'),
        ...array_column($estado['suppliers'], 'name'), ...array_column($estado['suppliers'], 'contact')];
    $direcciones = [...array_column($estado['customers'], 'address'), ...array_column($estado['orders'], 'address')];

    expect($correos)->each->toEndWith('@demo.invalid')
        ->and(array_values(array_unique($telefonos)))->toBe([''])
        ->and($nombres)->each->toContain('Demo')
        ->and($direcciones)->each->toStartWith('Calle Demo')
        ->and($estado['settings']['address'])->toBe('Bodega demo')
        ->and($estado['routes'][0]['driver'])->toContain('Demo')
        ->and($estado['orders'][4]['receiver'])->toContain('Demo')
        ->and((string) json_encode($estado))->not->toContain('hefesto-studio');
});
```

**Rojo esperado** (con el soporte ya creado): `MaquinaDelPedidoTest` falla en el `beforeEach` porque `resources/statemachine/pedido.machine.json` no existe (error de `Machine::fromFile`) y, en los tests de `EstadoPedido`, con `Error: Class "Hefesto\Modulos\Distribuidora\Pedidos\EstadoPedido" not found`. Un error por `Arranque` o por el fixture **no** es un rojo válido: se corrige el soporte y se vuelve a correr.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR). Un archivo de test por comando de `pest`:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/MaquinaDelPedidoTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/FixtureSinteticoTest.php'` (si el fixture ya existe por ser soporte fuera del rojo, este comando sale en verde y se registra sin `--rojo`).
- Verde → `MaquinaDelPedidoTest`: `Tests:    20 passed`; `FixtureSinteticoTest`: `Tests:    1 passed` (21 en total), sin fallos.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 1 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && find presets/modulos/distribuidora tests/Generador/Modulos/Distribuidora -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

## Tarea 2: topes, precio por lista y totales con paridad del MVP

**Archivos**
- `src/Limites.php`: `final class Limites` con las constantes y `sumar()` de «Topes y aritmética» (Reglas). `sumar` lanza `\InvalidArgumentException` si algún operando es negativo o mayor que `SUMA_MAX`, o si el resultado pasa de `SUMA_MAX`.
- `src/Precios/PrecioPara.php`: `public static function calcular(int $precioNetoClp, int $descuentoMilesimas, ?int $precioEspecialClp = null): int`.
  - Valida `0 ≤ precio ≤ Limites::MONTO`, `0 ≤ descuento ≤ 80 000` (D18) y `0 ≤ especial ≤ Limites::MONTO`. Si no, `\InvalidArgumentException`.
  - Si hay precio especial, lo devuelve (D-3).
  - Si no, `intdiv(precio × (100 000 − descuento) + 50 000, 100 000)`. Con el tope el producto es ≤ 10¹⁷: no hay overflow ni aritmética especial.
- `src/Precios/TotalesDePedido.php`, ambos métodos sobre `list<array{cantidad: int, precio_clp: int}>`, con `1 ≤ cantidad ≤ Limites::CANTIDAD` y `0 ≤ precio_clp ≤ Limites::MONTO` (si no, `\InvalidArgumentException`). El subtotal de cada línea (`cantidad × precio`, ≤ 10¹⁸) se calcula **antes** de llamar a `Checkout`; el neto se acumula con `Limites::sumar` y, si pasa de `Limites::NETO_PEDIDO`, lanza `\InvalidArgumentException`:
  - `delNucleo(array $lineas): \Hefesto\Chile\Breakdown`: neto = Σ `Checkout::lineTotal(precio, cantidad × 1000)`, después `Iva::fromNet(neto)`.
  - `delMvp(array $lineas): int`: neto = Σ `cantidad × precio`; devuelve `(int) floor($neto * 1.19 + 0.5)`. Es el `Math.round(net*1.19)` de `domain.ts:5`, a propósito en flotante y solo para la cuadratura del importador.

Test en `tests/Generador/Modulos/Distribuidora/PrecioYTotalesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Distribuidora\Limites;
use Hefesto\Modulos\Distribuidora\Precios\PrecioPara;
use Hefesto\Modulos\Distribuidora\Precios\TotalesDePedido;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

/**
 * @param  list<array{int, int}>  $pares
 * @return list<array{cantidad: int, precio_clp: int}>
 */
function distribuidoraLineas(array $pares): array
{
    return array_map(fn (array $par): array => ['cantidad' => $par[0], 'precio_clp' => $par[1]], $pares);
}

it('aplica el descuento de cada lista del seed al peso', function (int $precio, int $milesimas, int $esperado): void {
    expect(PrecioPara::calcular($precio, $milesimas))->toBe($esperado);
})->with([
    'AB-001 Mayorista 8 %' => [24900, 8000, 22908],
    'AB-002 Mayorista' => [13900, 8000, 12788],
    'BE-001 Mayorista' => [11900, 8000, 10948],
    'AB-002 Preferente 15 %' => [13900, 15000, 11815],
    'AS-001 Preferente' => [28900, 15000, 24565],
    'AS-002 Preferente' => [16900, 15000, 14365],
    'BE-002 Preferente' => [8900, 15000, 7565],
    'AB-003 Preferente' => [11900, 15000, 10115],
    'CA-001 Estándar 0 %' => [32900, 0, 32900],
]);

it('coincide con Math.round del MVP en los ocho artículos y las tres listas', function (): void {
    foreach ([24900, 13900, 11900, 28900, 32900, 16900, 8900, 11900] as $precio) {
        foreach ([0, 8, 15] as $porcentaje) {
            $mvp = (int) floor($precio * (1 - $porcentaje / 100) + 0.5);
            expect(PrecioPara::calcular($precio, $porcentaje * 1000))->toBe($mvp);
        }
    }
});

it('redondea mitad hacia arriba con enteros', function (): void {
    expect(PrecioPara::calcular(50, 1000))->toBe(50)
        ->and(PrecioPara::calcular(10, 5000))->toBe(10)
        ->and(PrecioPara::calcular(3, 50000))->toBe(2)
        ->and(PrecioPara::calcular(1, 80000))->toBe(0)
        ->and(PrecioPara::calcular(99, 80000))->toBe(20);
});

it('el precio especial de la lista manda sobre el descuento', function (): void {
    expect(PrecioPara::calcular(24900, 8000, 20000))->toBe(20000)
        ->and(PrecioPara::calcular(24900, 8000, 0))->toBe(0);
});

it('rechaza descuentos fuera de 0 a 80 % y montos negativos', function (int $precio, int $milesimas, ?int $especial): void {
    expect(fn () => PrecioPara::calcular($precio, $milesimas, $especial))->toThrow(InvalidArgumentException::class);
})->with([
    'descuento negativo' => [24900, -1, null],
    'descuento sobre 80 %' => [24900, 80001, null],
    'precio negativo' => [-1, 0, null],
    'precio especial negativo' => [24900, 0, -5],
    'precio sobre el tope' => [1_000_000_000_001, 0, null],
    'precio especial sobre el tope' => [24900, 0, 1_000_000_000_001],
]);

it('acepta justo el tope de precio sin desbordar', function (): void {
    expect(PrecioPara::calcular(1_000_000_000_000, 0))->toBe(1_000_000_000_000)
        ->and(PrecioPara::calcular(1_000_000_000_000, 80000))->toBe(200_000_000_000)
        ->and(PrecioPara::calcular(24900, 0, 1_000_000_000_000))->toBe(1_000_000_000_000);
});

it('calcula neto, IVA y total de los cinco pedidos del seed', function (array $pares, int $neto, int $iva, int $total): void {
    $lineas = distribuidoraLineas($pares);
    $desglose = TotalesDePedido::delNucleo($lineas);

    expect($desglose->net)->toBe($neto)
        ->and($desglose->vat)->toBe($iva)
        ->and($desglose->total)->toBe($total)
        ->and(TotalesDePedido::delMvp($lineas))->toBe($total);
})->with([
    'PED-2058 Mayorista' => [[[4, 22908], [6, 12788], [4, 10948]], 212152, 40309, 252461],
    'PED-2057 Preferente' => [[[2, 24565], [3, 14365], [8, 7565]], 152745, 29022, 181767],
    'PED-2056 Estándar' => [[[2, 32900], [2, 11900]], 89600, 17024, 106624],
    'PED-2055 Mayorista' => [[[3, 22908], [6, 10948]], 134412, 25538, 159950],
    'PED-2054 Preferente' => [[[5, 11815], [4, 10115]], 99535, 18912, 118447],
]);

it('el IVA del núcleo coincide con round(neto × 1,19) del MVP en todo neto de 0 a 200 000', function (): void {
    $distintos = [];
    for ($neto = 0; $neto <= 200_000; $neto++) {
        $linea = [['cantidad' => 1, 'precio_clp' => $neto]];
        if (TotalesDePedido::delNucleo($linea)->total !== TotalesDePedido::delMvp($linea)) {
            $distintos[] = $neto;
        }
    }

    expect($distintos)->toBe([]);
});

it('no calcula totales con cantidades menores a uno ni precios negativos', function (): void {
    expect(fn () => TotalesDePedido::delNucleo([['cantidad' => 0, 'precio_clp' => 100]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => TotalesDePedido::delNucleo([['cantidad' => 1, 'precio_clp' => -1]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => TotalesDePedido::delMvp([['cantidad' => 0, 'precio_clp' => 100]]))->toThrow(InvalidArgumentException::class);
});

it('respeta los topes de cantidad, precio y neto sin desbordar', function (): void {
    $tope = [['cantidad' => 1, 'precio_clp' => 1_000_000_000_000]];

    expect(TotalesDePedido::delNucleo([['cantidad' => 1_000_000, 'precio_clp' => 1]])->net)->toBe(1_000_000)
        ->and(fn () => TotalesDePedido::delNucleo([['cantidad' => 1_000_001, 'precio_clp' => 1]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => TotalesDePedido::delNucleo([['cantidad' => 1, 'precio_clp' => 1_000_000_000_001]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => TotalesDePedido::delNucleo([['cantidad' => 1_000_000, 'precio_clp' => 1_000_000_000_000]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => TotalesDePedido::delMvp([['cantidad' => 1, 'precio_clp' => 1_000_000_000_000], ['cantidad' => 1, 'precio_clp' => 1]]))->toThrow(InvalidArgumentException::class)
        ->and(TotalesDePedido::delNucleo($tope)->total)->toBe(1_190_000_000_000)
        ->and(TotalesDePedido::delMvp($tope))->toBe(1_190_000_000_000);
});

it('la suma acotada rechaza operandos y resultados fuera del tope', function (): void {
    expect(Limites::sumar(5, 6))->toBe(11)
        ->and(Limites::sumar(Limites::SUMA_MAX - 1, 1))->toBe(Limites::SUMA_MAX)
        ->and(fn () => Limites::sumar(Limites::SUMA_MAX, 1))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Limites::sumar(-1, 1))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Limites::sumar(0, Limites::SUMA_MAX + 1))->toThrow(InvalidArgumentException::class);
});
```

**Rojo esperado:** `Error: Class "Hefesto\Modulos\Distribuidora\Precios\PrecioPara" not found` (el soporte de la Tarea 1 ya existe).

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR). Un archivo de test por comando de `pest`:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 2 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/PrecioYTotalesTest.php'`
- Verde → `Tests:    28 passed` (23 anteriores + 2 casos de tope en el dataset de rechazos + tope de precio, topes de totales y suma acotada).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && find presets/modulos/distribuidora tests/Generador/Modulos/Distribuidora -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

Si el bucle de 0 a 200 000 devuelve algún neto distinto, **no se ajusta el test ni la fórmula**: se escribe `bloqueo.md` con los primeros 10 valores. Sería un hallazgo de paridad (R7) que decide el arquitecto.

## Tarea 3: cupo de crédito, saldo vencido y antigüedad

**Archivos**
- `src/Credito/CupoDeCredito.php`:
  - `public static function deuda(array $pedidos): int`, con pedidos `list<array{estado: EstadoPedido, total_clp: int, pagado_clp: int}>`. Devuelve Σ `max(0, total − pagado)` de los pedidos con `cuentaParaDeuda()` (D4, `domain.ts:7`). `0 ≤ total_clp, pagado_clp ≤ Limites::TOTAL_PEDIDO` (si no, `\InvalidArgumentException`); la suma usa `Limites::sumar`.
  - `public static function alcanza(string $condicionPago, int $deudaClp, int $totalClp, int $limiteCreditoClp): bool`.
    - `contado` → `true`. `credito` → `deuda + total ≤ límite` (D6), escrito como `total <= limite && deuda <= limite - total` para que ninguna suma desborde, ni siquiera con `PHP_INT_MAX`.
    - Otra condición o un monto negativo → `\InvalidArgumentException`.
    - El límite es el **único** `limite_credito` del cliente (anexo E): esta clase no tiene cupo propio.
- `src/Credito/Cobranza.php`:
  - `public static function diasDeAtraso(string $venceEn, CarbonImmutable $hoy): int`:
    - Toma la fecha de hoy en `America/Santiago` (`$hoy->setTimezone('America/Santiago')->format('Y-m-d')`).
    - Parsea las dos fechas como medianoche **UTC** con `createFromFormat('!Y-m-d', …, 'UTC')` y comprueba que `format('Y-m-d')` devuelva el texto original; si no, `\InvalidArgumentException` (rechaza `2026-02-31`).
    - Devuelve `max(0, días)`. Contar en UTC evita el día de 23 o 25 horas del cambio de hora.
  - `public static function tramo(string $venceEn, CarbonImmutable $hoy): string`: `vigente` (0 días), `1_30`, `31_60` o `mas_de_60` (D-10).
  - `public static function saldoVencido(array $pedidos, CarbonImmutable $hoy): int`, con pedidos que además traen `vence_en: string`. Suma `max(0, total − pagado)` de los que tienen `cuentaParaDeuda()` y `diasDeAtraso > 0` (D19, `page.tsx:15,27`). Mismos topes y `Limites::sumar` que `deuda`.

Test en `tests/Generador/Modulos/Distribuidora/CupoYCobranzaTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Distribuidora\Credito\Cobranza;
use Hefesto\Modulos\Distribuidora\Credito\CupoDeCredito;
use Hefesto\Modulos\Distribuidora\Pedidos\EstadoPedido;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

it('la deuda del cliente suma saldos de pedidos que no son borrador ni cancelado', function (): void {
    $pedidosDeC2 = [
        ['estado' => EstadoPedido::Confirmado, 'total_clp' => 181767, 'pagado_clp' => 0],
        ['estado' => EstadoPedido::Entregado, 'total_clp' => 118447, 'pagado_clp' => 118447],
        ['estado' => EstadoPedido::Borrador, 'total_clp' => 106624, 'pagado_clp' => 0],
        ['estado' => EstadoPedido::Cancelado, 'total_clp' => 50000, 'pagado_clp' => 0],
        ['estado' => EstadoPedido::Despachado, 'total_clp' => 20000, 'pagado_clp' => 5000],
    ];

    expect(CupoDeCredito::deuda($pedidosDeC2))->toBe(196767);
});

it('un pedido sobrepagado no resta deuda de los demás', function (): void {
    expect(CupoDeCredito::deuda([
        ['estado' => EstadoPedido::Confirmado, 'total_clp' => 1000, 'pagado_clp' => 1500],
        ['estado' => EstadoPedido::EnPreparacion, 'total_clp' => 2000, 'pagado_clp' => 0],
    ]))->toBe(2000);
});

it('el cupo alcanza justo hasta el límite y el contado no lo mira', function (): void {
    expect(CupoDeCredito::alcanza('credito', 252461, 347539, 600000))->toBeTrue()
        ->and(CupoDeCredito::alcanza('credito', 252461, 347540, 600000))->toBeFalse()
        ->and(CupoDeCredito::alcanza('credito', 0, 1, 0))->toBeFalse()
        ->and(CupoDeCredito::alcanza('contado', 999999, 999999, 0))->toBeTrue();
});

it('el cupo no desborda con enteros enormes y la deuda rechaza montos sobre el tope', function (): void {
    $sobre = 2_000_000_000_001;
    $pedido = fn (int $total, int $pagado): array => ['estado' => EstadoPedido::Confirmado, 'total_clp' => $total, 'pagado_clp' => $pagado, 'vence_en' => '2026-11-30'];
    $hoy = CarbonImmutable::parse('2026-12-01 12:00:00', 'America/Santiago');

    expect(CupoDeCredito::alcanza('credito', PHP_INT_MAX, PHP_INT_MAX, PHP_INT_MAX))->toBeFalse()
        ->and(CupoDeCredito::alcanza('credito', 0, PHP_INT_MAX, PHP_INT_MAX))->toBeTrue()
        ->and(CupoDeCredito::alcanza('credito', 10, 5, PHP_INT_MAX))->toBeTrue()
        ->and(CupoDeCredito::deuda([$pedido(2_000_000_000_000, 0)]))->toBe(2_000_000_000_000)
        ->and(fn () => CupoDeCredito::deuda([$pedido($sobre, 0)]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => CupoDeCredito::deuda([$pedido(1000, $sobre)]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Cobranza::saldoVencido([$pedido($sobre, 0)], $hoy))->toThrow(InvalidArgumentException::class);
});

it('no acepta otra condición de pago ni montos negativos', function (): void {
    expect(fn () => CupoDeCredito::alcanza('fiado', 0, 1, 10))->toThrow(InvalidArgumentException::class)
        ->and(fn () => CupoDeCredito::alcanza('credito', -1, 1, 10))->toThrow(InvalidArgumentException::class);
});

it('el saldo vencido suma lo pendiente de pedidos con vencimiento anterior a hoy', function (): void {
    $hoy = CarbonImmutable::parse('2026-12-01 00:00:01', 'America/Santiago');
    $pedidos = [
        ['estado' => EstadoPedido::Confirmado, 'total_clp' => 181767, 'pagado_clp' => 0, 'vence_en' => '2026-11-30'],
        ['estado' => EstadoPedido::EnPreparacion, 'total_clp' => 252461, 'pagado_clp' => 50000, 'vence_en' => '2026-12-01'],
        ['estado' => EstadoPedido::Entregado, 'total_clp' => 118447, 'pagado_clp' => 18447, 'vence_en' => '2026-10-15'],
        ['estado' => EstadoPedido::Borrador, 'total_clp' => 106624, 'pagado_clp' => 0, 'vence_en' => '2026-11-01'],
        ['estado' => EstadoPedido::Cancelado, 'total_clp' => 9000, 'pagado_clp' => 0, 'vence_en' => '2026-11-01'],
    ];

    expect(Cobranza::saldoVencido($pedidos, $hoy))->toBe(281767);
});

it('clasifica la antigüedad por días de atraso en Santiago, a cualquier hora del día', function (string $venceEn, string $tramo, string $hora): void {
    $hoy = CarbonImmutable::parse('2026-12-01 '.$hora, 'America/Santiago');

    expect(Cobranza::tramo($venceEn, $hoy))->toBe($tramo);
})->with([
    'vence hoy' => ['2026-12-01', 'vigente'],
    'un día' => ['2026-11-30', '1_30'],
    'treinta días' => ['2026-11-01', '1_30'],
    'treinta y un días' => ['2026-10-31', '31_60'],
    'sesenta días' => ['2026-10-02', '31_60'],
    'sesenta y un días' => ['2026-10-01', 'mas_de_60'],
])->with(['00:00:01', '23:59:59']);

it('cuenta días calendario aunque cambie la hora y usa la fecha de Santiago', function (): void {
    expect(Cobranza::diasDeAtraso('2026-09-05', CarbonImmutable::parse('2026-09-07 08:00:00', 'America/Santiago')))->toBe(2)
        ->and(Cobranza::diasDeAtraso('2026-12-05', CarbonImmutable::parse('2026-12-01 08:00:00', 'America/Santiago')))->toBe(0)
        ->and(Cobranza::tramo('2026-11-30', CarbonImmutable::parse('2026-12-01 02:00:00', 'UTC')))->toBe('vigente');
});

it('rechaza fechas de vencimiento imposibles o con otro formato', function (): void {
    $hoy = CarbonImmutable::parse('2026-12-01 12:00:00', 'America/Santiago');

    expect(fn () => Cobranza::tramo('2026-02-31', $hoy))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Cobranza::tramo('30-11-2026', $hoy))->toThrow(InvalidArgumentException::class);
});
```

**Rojo esperado:** `Error: Class "Hefesto\Modulos\Distribuidora\Credito\CupoDeCredito" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR). Un archivo de test por comando de `pest`:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 3 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/CupoYCobranzaTest.php'`
- Verde → `Tests:    20 passed` (19 anteriores + 1 de desbordes y topes).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && find presets/modulos/distribuidora tests/Generador/Modulos/Distribuidora -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

## Tarea 4: validador del formato `hefesto-distribuidora` v1

**Archivos**
- El respaldo sintético `tests/Generador/Modulos/Distribuidora/fixtures/distribuidora-sintetico.json` **ya existe** (se crea en la Tarea 1 como soporte; su contenido literal está allí).

- `src/Importacion/ValidadorDeRespaldo.php`: `public function validar(array $payload): array`. Devuelve una lista de códigos `ruta:motivo`, vacía si el respaldo es válido.
  - **Nunca** incluye valores del respaldo en los códigos ni lanza por datos malos.
  - **Contrato con el mapeador:** el validador exige presencia, tipo y rango de **cada campo que lee el mapeador** (Tarea 5). Un respaldo que devuelve `[]` jamás debe llevar al mapeador a `\LogicException`. Los campos que el mapeador no lee (`color`, `created`, `driver`, `actor`, `detail`, `receipts`, nombres y `sku` de las líneas, `status` de compras, `routes.<i>.status`) no se validan.
  - **Vocabulario de códigos:** `:falta` (ausente o `null`), `:tipo` (tipo distinto del esperado), `:vacio` (texto vacío donde no se admite), `:entero` (no es `int` o es menor que el mínimo), `:rango` (mayor que el tope de `Limites`), `:valor` (fuera de una lista cerrada), `:fecha` (formato inválido), `:referencia` (id inexistente), `:duplicado`, `:no_es_lista`, `:no_es_objeto`, `:invalido`, `:excede_total`.
  - Reglas portadas de `lib/transfer.ts:2`:
    - **Formato:** si `payload.format` existe y no es `hefesto-distribuidora`, o `state.format`/`schemaVersion` no son exactos (`state = payload['state'] ?? payload`), devuelve **solo** `['formato:incompatible']`.
    - **Colecciones:** cada una de `customers, inventory, orders, suppliers, purchases, routes, movements, audit` debe ser lista (`<col>:no_es_lista`). Cada elemento debe ser objeto (`<col>.<i>:no_es_objeto`). Los `id` deben ser string (`<col>.<i>.id:invalido`) y únicos (`:duplicado`).
  - **Textos obligatorios** (deben existir y ser `string`, vacío permitido salvo `sku`; ausente → `:falta`, otro tipo → `:tipo`):
    - `settings.{name,email,phone,address}`.
    - `customers.<i>.{name,contact,rut,email,phone,address,zone}`.
    - `inventory.<i>.{name,sku,category,unit}`.
    - `suppliers.<i>.{name,contact,email,phone}`.
    - `orders.<i>.{address,zone}`; `orders.<i>.payments.<k>.method`; `orders.<i>.history.<h>.text`.
    - `routes.<i>.{name,vehicle}`; `purchases.<i>.reference`; `audit.<i>.{action,reference}`.
  - **Textos opcionales** (si existen deben ser `string`, `:tipo`; ausentes valen `''`/`null`): `orders.<i>.notes`, `orders.<i>.receiver`, `orders.<i>.deliveryReference`, `orders.<i>.payments.<k>.reference`.
  - **SKU:** `inventory.<i>.sku` no vacío (`:vacio`) y único (`inventory.<i>.sku:duplicado`), porque `ReconstruccionDeStock` indexa por SKU.
  - **Enteros y topes** (`:entero` si no es `int` o es negativo; `:rango` si pasa del tope; ningún entero se redondea ni se convierte):
    - `inventory.<i>.{price,cost}` ≤ `Limites::MONTO`; `inventory.<i>.{stock,min}` ≤ `Limites::CANTIDAD`.
    - `customers.<i>.creditLimit` ≤ `Limites::MONTO`; `customers.<i>.days` ≤ `Limites::DIAS_CREDITO`.
    - `orders.<i>.lines.<j>.qty` entero ≥ 1 y ≤ `Limites::CANTIDAD`; `price` y `cost` ≤ `Limites::MONTO`.
    - `orders.<i>.payments.<k>.amount` entero ≥ 1 y ≤ `Limites::MONTO`.
    - `purchases.<i>.lines.<j>.qty` ≥ 1 y ≤ `Limites::CANTIDAD`; `cost` ≤ `Limites::MONTO`; `received` entre 0 y `qty` (fuera de ese rango → `:entero`).
    - `orders.<i>.id`, si es numérico (solo dígitos), ≤ `Limites::ID_PEDIDO` (`orders.<i>.id:rango`; más de 10 dígitos también). Un id no numérico **no** es error del validador: el mapeador lo rechaza (`orders.<i>.id:no_numerico`).
    - Neto del pedido: cada subtotal de línea `qty × price` (≤ 10¹⁸, sin overflow) se acumula con `Limites::sumar`; si el neto pasa de `Limites::NETO_PEDIDO` → `orders.<i>.lines:rango`.
  - **Fechas:** `:fecha` si el formato no es exacto. «Y-m-d» = `DateTimeImmutable::createFromFormat('!Y-m-d', $s, UTC)` con `format('Y-m-d') === $s` (rechaza `2026-02-31`). «ISO» = `createFromFormat('Y-m-d\TH:i:s.v\Z', $s, UTC)` con `format('Y-m-d\TH:i:s.v\Z') === $s` (salida de `toISOString`). Campos:
    - Y-m-d: `orders.<i>.delivery`, `orders.<i>.due`, `routes.<i>.date`.
    - ISO: `orders.<i>.payments.<k>.date`, `orders.<i>.history.<h>.date`, `audit.<i>.date`, y `orders.<i>.deliveredAt` cuando existe.
  - **Settings:** `settings.discounts` es objeto (`settings.discounts:falta`); `Estándar`, `Mayorista` y `Preferente` son enteros entre 0 y 80 (`settings.discounts:rango`, también si la clave falta).
  - **Clientes:** `tier` ∈ claves de `settings.discounts` (`customers.<i>.tier:valor`); `paymentTerm` ∈ {`Crédito`, `Contado`} (`:valor`).
  - **Pedidos:** `customerId` existe (`:referencia`); `status` ∈ estados del MVP (`:valor`); `paymentTerm` ∈ {`Crédito`, `Contado`} (`:valor`); `lines`, `payments` e `history` son listas (`:no_es_lista`). En cada línea, `productId` existe (`:referencia`) y `picked` es `bool` (`orders.<i>.lines.<j>.picked:tipo`).
  - **Pagos:** Σ pagos (acumulada con `Limites::sumar`, deteniéndose en cuanto supera el total) ≤ `TotalesDePedido::delMvp` del pedido (`orders.<i>.payments:excede_total`). Si las líneas del pedido ya tienen errores, no se calcula el total ni esta regla.
  - **Rutas:** `routes.<i>.orderIds` son listas de pedidos existentes (`:referencia`).
  - **Compras:** `purchases.<i>.supplierId` existe (`:referencia`); `purchases.<i>.lines.<j>.productId` existe (`:referencia`).
  - **Aritmética:** ninguna operación del validador desborda int64 con estos topes (ver «Topes y aritmética»).

Test en `tests/Generador/Modulos/Distribuidora/ValidadorDeRespaldoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Distribuidora\Importacion\ValidadorDeRespaldo;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

it('acepta el respaldo sintético tal cual y envuelto en state', function (): void {
    $estado = Arranque::fixture();

    expect((new ValidadorDeRespaldo)->validar($estado))->toBe([])
        ->and((new ValidadorDeRespaldo)->validar(['format' => 'hefesto-distribuidora', 'state' => $estado]))->toBe([]);
});

it('rechaza otro formato u otra versión', function (): void {
    $estado = Arranque::fixture();
    $validador = new ValidadorDeRespaldo;

    expect($validador->validar(['format' => 'hefesto-taller', 'state' => $estado]))->toBe(['formato:incompatible'])
        ->and($validador->validar(array_replace($estado, ['schemaVersion' => 2])))->toBe(['formato:incompatible'])
        ->and($validador->validar(array_replace($estado, ['format' => 'hefesto-soporte'])))->toBe(['formato:incompatible']);
});

it('informa cada defecto con su ruta', function (string $ruta, mixed $valor, string $codigo): void {
    $estado = Arranque::fixture();
    if ($valor === '__quitar__') {
        data_forget($estado, $ruta);
    } else {
        data_set($estado, $ruta, $valor);
    }

    expect((new ValidadorDeRespaldo)->validar($estado))->toContain($codigo);
})->with([
    'id duplicado' => ['inventory.1.id', 'p1', 'inventory.1.id:duplicado'],
    'id numérico' => ['customers.0.id', 1, 'customers.0.id:invalido'],
    'colección ausente' => ['routes', '__quitar__', 'routes:no_es_lista'],
    'precio con decimales' => ['inventory.0.price', 249.5, 'inventory.0.price:entero'],
    'stock negativo' => ['inventory.3.stock', -1, 'inventory.3.stock:entero'],
    'cupo como texto' => ['customers.1.creditLimit', '1200000', 'customers.1.creditLimit:entero'],
    'cliente inexistente' => ['orders.0.customerId', 'c9', 'orders.0.customerId:referencia'],
    'estado desconocido' => ['orders.0.status', 'Pagado', 'orders.0.status:valor'],
    'producto inexistente' => ['orders.1.lines.0.productId', 'p9', 'orders.1.lines.0.productId:referencia'],
    'cantidad cero' => ['orders.1.lines.0.qty', 0, 'orders.1.lines.0.qty:entero'],
    'pago con decimales' => ['orders.4.payments.0.amount', 10.5, 'orders.4.payments.0.amount:entero'],
    'pagos sobre el total' => ['orders.4.payments.0.amount', 118448, 'orders.4.payments:excede_total'],
    'ruta a pedido inexistente' => ['routes.0.orderIds', ['9999'], 'routes.0.orderIds:referencia'],
    'descuento sobre 80 %' => ['settings.discounts.Mayorista', 81, 'settings.discounts:rango'],
    'sin descuentos' => ['settings.discounts', '__quitar__', 'settings.discounts:falta'],
    'costo sobre el tope' => ['inventory.0.cost', 1_000_000_000_001, 'inventory.0.cost:rango'],
    'compra a proveedor inexistente' => ['purchases.0.supplierId', 's9', 'purchases.0.supplierId:referencia'],
    // Emisor y descuentos
    'sin nombre de emisor' => ['settings.name', '__quitar__', 'settings.name:falta'],
    'correo del emisor numérico' => ['settings.email', 5, 'settings.email:tipo'],
    'sin teléfono del emisor' => ['settings.phone', '__quitar__', 'settings.phone:falta'],
    'dirección del emisor nula' => ['settings.address', null, 'settings.address:falta'],
    'lista Estándar sin descuento' => ['settings.discounts.Estándar', '__quitar__', 'settings.discounts:rango'],
    // Clientes
    'cliente sin nombre' => ['customers.0.name', '__quitar__', 'customers.0.name:falta'],
    'contacto numérico' => ['customers.0.contact', 7, 'customers.0.contact:tipo'],
    'rut numérico' => ['customers.0.rut', 5, 'customers.0.rut:tipo'],
    'cliente sin correo' => ['customers.1.email', '__quitar__', 'customers.1.email:falta'],
    'teléfono numérico' => ['customers.1.phone', 5, 'customers.1.phone:tipo'],
    'cliente sin dirección' => ['customers.0.address', '__quitar__', 'customers.0.address:falta'],
    'zona booleana' => ['customers.0.zone', false, 'customers.0.zone:tipo'],
    'lista inexistente' => ['customers.0.tier', 'Platino', 'customers.0.tier:valor'],
    'condición de pago desconocida' => ['customers.0.paymentTerm', 'Fiado', 'customers.0.paymentTerm:valor'],
    'días negativos' => ['customers.0.days', -1, 'customers.0.days:entero'],
    'días sobre el tope' => ['customers.0.days', 3651, 'customers.0.days:rango'],
    'cupo sobre el tope' => ['customers.0.creditLimit', 1_000_000_000_001, 'customers.0.creditLimit:rango'],
    // Inventario
    'artículo sin nombre' => ['inventory.0.name', '__quitar__', 'inventory.0.name:falta'],
    'artículo sin sku' => ['inventory.0.sku', '__quitar__', 'inventory.0.sku:falta'],
    'sku vacío' => ['inventory.0.sku', '', 'inventory.0.sku:vacio'],
    'sku duplicado' => ['inventory.1.sku', 'AB-001', 'inventory.1.sku:duplicado'],
    'categoría numérica' => ['inventory.0.category', 3, 'inventory.0.category:tipo'],
    'artículo sin unidad' => ['inventory.0.unit', '__quitar__', 'inventory.0.unit:falta'],
    'precio sobre el tope' => ['inventory.0.price', 1_000_000_000_001, 'inventory.0.price:rango'],
    'stock sobre el tope' => ['inventory.0.stock', 1_000_001, 'inventory.0.stock:rango'],
    'mínimo sobre el tope' => ['inventory.0.min', 1_000_001, 'inventory.0.min:rango'],
    // Proveedores
    'proveedor sin nombre' => ['suppliers.0.name', '__quitar__', 'suppliers.0.name:falta'],
    'correo del proveedor numérico' => ['suppliers.0.email', 5, 'suppliers.0.email:tipo'],
    // Pedidos
    'entrega imposible' => ['orders.0.delivery', '2026-02-31', 'orders.0.delivery:fecha'],
    'vencimiento con otro formato' => ['orders.0.due', '21-12-2026', 'orders.0.due:fecha'],
    'pedido sin vencimiento' => ['orders.0.due', '__quitar__', 'orders.0.due:fecha'],
    'dirección de pedido numérica' => ['orders.0.address', 3, 'orders.0.address:tipo'],
    'pedido sin zona' => ['orders.0.zone', '__quitar__', 'orders.0.zone:falta'],
    'condición de pago del pedido desconocida' => ['orders.0.paymentTerm', 'Fiado', 'orders.0.paymentTerm:valor'],
    'número de pedido sobre el tope' => ['orders.0.id', '1000000001', 'orders.0.id:rango'],
    'notas numéricas' => ['orders.0.notes', 5, 'orders.0.notes:tipo'],
    'pedido sin lista de líneas' => ['orders.0.lines', '__quitar__', 'orders.0.lines:no_es_lista'],
    'neto de pedido sobre el tope' => ['orders.1.lines.0.price', 1_000_000_000_000, 'orders.1.lines:rango'],
    // Líneas
    'costo de línea negativo' => ['orders.0.lines.0.cost', -1, 'orders.0.lines.0.cost:entero'],
    'preparada como texto' => ['orders.0.lines.0.picked', 'si', 'orders.0.lines.0.picked:tipo'],
    'cantidad sobre el tope' => ['orders.0.lines.0.qty', 1_000_001, 'orders.0.lines.0.qty:rango'],
    'precio de línea sobre el tope' => ['orders.0.lines.0.price', 1_000_000_000_001, 'orders.0.lines.0.price:rango'],
    'línea sin producto' => ['orders.0.lines.0.productId', '__quitar__', 'orders.0.lines.0.productId:referencia'],
    // Pagos
    'medio de pago numérico' => ['orders.4.payments.0.method', 5, 'orders.4.payments.0.method:tipo'],
    'pago sin medio' => ['orders.4.payments.0.method', '__quitar__', 'orders.4.payments.0.method:falta'],
    'fecha de pago sin hora' => ['orders.4.payments.0.date', '2026-11-21', 'orders.4.payments.0.date:fecha'],
    'referencia de pago numérica' => ['orders.4.payments.0.reference', 3, 'orders.4.payments.0.reference:tipo'],
    'pago sobre el tope' => ['orders.4.payments.0.amount', 1_000_000_000_001, 'orders.4.payments.0.amount:rango'],
    // Historial y entrega
    'historial sin texto' => ['orders.4.history.0.text', '__quitar__', 'orders.4.history.0.text:falta'],
    'historial con fecha inválida' => ['orders.4.history.0.date', 'ayer', 'orders.4.history.0.date:fecha'],
    'entrega con fecha sin hora' => ['orders.4.deliveredAt', '2026-11-21', 'orders.4.deliveredAt:fecha'],
    'receptor numérico' => ['orders.4.receiver', 5, 'orders.4.receiver:tipo'],
    'comprobante numérico' => ['orders.4.deliveryReference', 5, 'orders.4.deliveryReference:tipo'],
    // Rutas
    'ruta sin nombre' => ['routes.0.name', '__quitar__', 'routes.0.name:falta'],
    'vehículo numérico' => ['routes.0.vehicle', 1, 'routes.0.vehicle:tipo'],
    'fecha de ruta con otro formato' => ['routes.0.date', '21/11/2026', 'routes.0.date:fecha'],
    // Compras
    'referencia de compra numérica' => ['purchases.0.reference', 5, 'purchases.0.reference:tipo'],
    'cantidad de compra sobre el tope' => ['purchases.0.lines.0.qty', 1_000_001, 'purchases.0.lines.0.qty:rango'],
    'costo de compra sobre el tope' => ['purchases.0.lines.0.cost', 1_000_000_000_001, 'purchases.0.lines.0.cost:rango'],
    'recibido sobre lo pedido' => ['purchases.0.lines.0.received', 5, 'purchases.0.lines.0.received:entero'],
    // Bitácora
    'auditoría sin acción' => ['audit.0.action', '__quitar__', 'audit.0.action:falta'],
    'auditoría con fecha inválida' => ['audit.0.date', 'x', 'audit.0.date:fecha'],
    'referencia de auditoría numérica' => ['audit.0.reference', 5, 'audit.0.reference:tipo'],
]);

it('acepta justo los topes de cada campo', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'inventory.0.price', 1_000_000_000_000);
    data_set($estado, 'inventory.0.cost', 1_000_000_000_000);
    data_set($estado, 'inventory.0.stock', 1_000_000);
    data_set($estado, 'inventory.0.min', 1_000_000);
    data_set($estado, 'customers.0.creditLimit', 1_000_000_000_000);
    data_set($estado, 'customers.0.days', 3650);
    data_set($estado, 'orders.0.id', '1000000000');
    data_set($estado, 'orders.2.lines', [['id' => 'l-x', 'productId' => 'p5', 'qty' => 1, 'price' => 1_000_000_000_000, 'cost' => 1_000_000_000_000, 'picked' => false]]);
    data_set($estado, 'orders.1.lines.0.qty', 1_000_000);
    data_set($estado, 'orders.1.lines.0.price', 1);
    data_set($estado, 'purchases.0.lines.0.qty', 1_000_000);
    data_set($estado, 'purchases.0.lines.0.cost', 1_000_000_000_000);

    expect((new ValidadorDeRespaldo)->validar($estado))->toBe([]);
});

it('una suma de pagos enorme se rechaza sin desbordar ni lanzar', function (): void {
    $estado = Arranque::fixture();
    $pago = ['id' => 'pg-x', 'amount' => 1_000_000_000_000, 'method' => 'Efectivo', 'reference' => '', 'date' => '2026-11-21T18:00:00.000Z'];
    data_set($estado, 'orders.4.payments', [$pago, $pago, $pago]);

    expect((new ValidadorDeRespaldo)->validar($estado))->toContain('orders.4.payments:excede_total');
});

it('ningún código de error lleva datos del respaldo', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'customers.0.creditLimit', 'Almacén Demo Uno');
    data_set($estado, 'orders.0.customerId', 'contacto1@demo.invalid');
    data_set($estado, 'customers.1.tier', 'Platino-secreto');
    data_set($estado, 'orders.1.due', 'Calle Demo 200');
    data_set($estado, 'inventory.1.sku', 'AB-001');

    $errores = implode('|', (new ValidadorDeRespaldo)->validar($estado));

    expect($errores)->toContain('customers.0.creditLimit:entero')
        ->and($errores)->toContain('orders.0.customerId:referencia')
        ->and($errores)->toContain('customers.1.tier:valor')
        ->and($errores)->toContain('orders.1.due:fecha')
        ->and($errores)->not->toContain('Almacén')->not->toContain('@')->not->toContain('Platino')->not->toContain('Calle')->not->toContain('AB-001');
});

it('no revienta con tipos inesperados', function (): void {
    $errores = (new ValidadorDeRespaldo)->validar([
        'format' => 'hefesto-distribuidora', 'schemaVersion' => 1, 'settings' => 'x',
        'customers' => 'x', 'inventory' => [null], 'orders' => [5, ['lines' => 'x']],
    ]);

    expect($errores)->not->toBe([])
        ->and($errores)->toContain('customers:no_es_lista')
        ->and($errores)->toContain('orders.0:no_es_objeto');
});
```

**Rojo esperado:** `Error: Class "Hefesto\Modulos\Distribuidora\Importacion\ValidadorDeRespaldo" not found` (el fixture y `Arranque` ya existen desde la Tarea 1).

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR). Un archivo de test por comando de `pest`:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 4 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/ValidadorDeRespaldoTest.php'`
- Verde → `Tests:    86 passed` (aceptación 1 + formato 1 + 80 casos del dataset de defectos + topes exactos 1 + pagos enormes 1 + sin datos 1 + tipos inesperados 1).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && find presets/modulos/distribuidora tests/Generador/Modulos/Distribuidora -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

## Tarea 5: mapeador puro del respaldo a un plan de importación con cuadratura

Sin base de datos ni escritura. El plan queda en **unidades del MVP**: cantidades enteras, dinero en CLP. La conversión a `Cantidad` (milésimas) y a las piezas la hace el escritor de la ola 2.

**Archivos**
- `src/Importacion/RespaldoInvalido.php`: `final class RespaldoInvalido extends \DomainException`, con `public readonly array $errores` (`list<string>`) y el mensaje fijo `Respaldo inválido: N errores`, sin valores.
- `src/Importacion/ReconstruccionDeStock.php`: `public static function calcular(array $inventario, array $pedidos): array<string, array{fisico: int, reservado: int, disponible: int}>`, con clave SKU. Regla D-18: `disponible = stock` del MVP, `reservado = Σ qty` de los pedidos con `EstadoPedido::desdeMvp(status)->reserva() === 'activa'`, y `fisico = disponible + reservado`. Acumula con `Limites::sumar`. El SKU es único y no vacío (lo garantiza el validador), así que las claves no se pisan.
- `src/Importacion/Cuadratura.php`: `final class Cuadratura`, función pura y sin estado: `public static function calcular(array $pedidos, array $pagos): array`, con `$pedidos` `list<array{id_externo: string, total_mvp_clp: int, total_nucleo_clp: int}>` y `$pagos` `list<int>` (montos). Devuelve `array{total_pedidos_mvp_clp: int, total_pedidos_nucleo_clp: int, pagos_clp: int, cuadra: bool, pedidos_descuadrados: list<string>}`. `cuadra` es falso si algún pedido tiene `total_mvp_clp !== total_nucleo_clp`, y ese `id_externo` entra en `pedidos_descuadrados` (en orden). Valida `0 ≤ total ≤ Limites::TOTAL_PEDIDO` y `0 ≤ pago ≤ Limites::MONTO` (si no, `\InvalidArgumentException`) y acumula con `Limites::sumar`.
- `src/Importacion/PlanDeImportacion.php`: `final readonly class`.
  - Propiedades públicas (shapes en PHPDoc, iguales a las de los tests): `emisor`, `listas`, `clientes`, `condiciones`, `articulos`, `existencias`, `proveedores`, `compras`, `pedidos` (lista en el orden del respaldo), `cobros`, `notas`, `bitacora`, `conteos`, `cuadratura`, `rechazos` (`list<string>`), `rutsInvalidosComoProspecto` (`int`), `siguienteNumero` (`int`).
  - `public function pedido(string $idExterno): array`: lanza `\OutOfBoundsException` si no existe.
  - `public function esEjecutable(): bool`: `rechazos === [] && cuadratura['cuadra']`.
  - `public function conCuadratura(array $cuadratura): self`: copia del plan con otra cuadratura (mismo shape). Sirve para probar que una cuadratura falsa deja el plan no ejecutable; el mapeador no la usa.
- `src/Importacion/MapeadorDistribuidora.php`: `public function planificar(array $payload, string $politicaRut = 'rechazar'): PlanDeImportacion`.
  - **Entrada:** `politicaRut` ∈ `rechazar|prospecto`; otro valor lanza `\InvalidArgumentException`. Primero llama a `ValidadorDeRespaldo` y, si hay errores, lanza `RespaldoInvalido`. Lee de `payload['state'] ?? payload`.
  - **Emisor y listas:** `settings` → `emisor{razon_social, correo, telefono, direccion}`, con `''` → `null`. `discounts` → tres `listas` en el orden Estándar, Mayorista, Preferente, con `descuento_milesimas = % × 1000` y Estándar como predeterminada.
  - **Clientes:**
    - `customers` → `clientes{id_externo, tipo:'empresa', nombre, rut, direccion, limite_credito_clp, contacto{nombre, correo, telefono}}`.
    - RUT: `''` → `null`; válido con `Rut::validateStrict` → `Rut::parse(...)->canonical()`.
    - RUT inválido con `rechazar` → rechazo `customers.<i>.rut:invalido`, **sin el valor**. Con `prospecto` → `null` y suma a `rutsInvalidosComoProspecto`.
    - `condiciones{cliente_externo, lista:tier, condicion_pago:'credito'|'contado', dias_credito:days, zona}`, **sin** límite de crédito: el límite es único y vive en el cliente (anexo E).
  - **Artículos y existencias:** `inventory` → `articulos{id_externo, sku, nombre, unidad, categoria, precio_clp, costo_clp, stock_minimo, afecto_iva:true, precio_incluye_iva:false}`, sin `color`. `existencias` sale de `ReconstruccionDeStock`.
  - **Proveedores:** `proveedores{id_externo, nombre, contacto, correo, telefono}`.
  - **Compras:** `compras{id_externo, proveedor_externo, referencia, estado:'pendiente'|'parcial'|'recibida', lineas[{articulo_externo, cantidad, costo_clp, recibido}]}`. El `estado` se **deriva de las líneas** (no se lee `status`): `recibida` si todas tienen `recibido = cantidad`, `parcial` si alguna tiene `recibido > 0`, si no `pendiente`.
  - **Pedidos:**
    - Campos: `id_externo`, `numero_origen` (`(int) id`; si el id no es numérico, rechazo `orders.<i>.id:no_numerico`), `numero` (`null` si es borrador, si no `'PED-'.id`), `estado`, `reserva`, `cliente_externo`, `condicion_pago`, `dias_credito` (del cliente), `fecha_entrega` (`delivery`), `vence_en` (`due`, sin recalcular), `direccion_entrega`, `zona`.
    - `lineas[{articulo_externo, cantidad, precio_clp, costo_clp, preparada}]`, con el **precio y el costo del JSON**, sin recalcular.
    - `total_mvp_clp` (`TotalesDePedido::delMvp`) y `total_nucleo_clp` (`TotalesDePedido::delNucleo(...)->total`).
    - `entrega{recibido_por, comprobante, entregado_en}` o `null`.
  - **Cobros:** `payments` → `cobros{pedido_externo, monto_clp, medio, referencia, fecha, origen:'importado'}`. Medios: `Transferencia→transferencia`, `Efectivo→efectivo`, `Tarjeta→tarjeta_externa`. Otro medio → rechazo `orders.<i>.payments.<k>.method:valor`. Referencia `''` → `null`.
  - **Notas** (PC anexo D P-7, no `com_transiciones`): por pedido y en este orden, `notes` (si no está vacío, `fecha:null`), cada `history[].text` con su `date`, y por cada ruta que lo contenga `"Ruta <name> · vehículo <vehicle>"` con `fecha = route.date`. **Nunca `driver`.**
  - **Bitácora:** `audit` → `bitacora{accion, referencia, fecha}`, sin `actor` ni `detail`. `movements` solo se cuentan.
  - **Conteos de lectura:** `customers, inventory, suppliers, orders, payments, purchases, routes, movements, audit, history`.
  - **Cuadratura:** `Cuadratura::calcular(pedidos, pagos)` con los `id_externo`, `total_mvp_clp` y `total_nucleo_clp` de cada pedido y los montos de todos los cobros. Con los topes del validador ambos totales **siempre coinciden** (neto ≤ 10¹² < 10¹³, ver Diagnóstico «Redondeo»), por lo que desde un respaldo válido `cuadra` es siempre `true`; la rama `false` se prueba con la función pura y con `conCuadratura`.
  - **Numeración:** `siguienteNumero = max(2000, max(ids numéricos)) + 1` (`domain.ts:21`); con `id ≤ 10⁹` no desborda.
  - **Tipos (PHPStan nivel 8):** el mapeador lee `mixed` con ayudantes privados (`texto`, `entero`, `lista`) que lanzan `\LogicException` solo ante una violación del contrato del validador (rama inalcanzable con un respaldo que pasó `validar()`; un test lo comprueba con variantes válidas). Sin `@phpstan-ignore`.
  - **Campos opcionales:** `notes` ausente → sin nota de pedido; `receiver`/`deliveryReference` ausentes → `null`; `payments.<k>.reference` ausente o `''` → `null`; `deliveredAt` ausente → `entrega = null`.

Test en `tests/Generador/Modulos/Distribuidora/MapeadorDistribuidoraTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Distribuidora\Importacion\Cuadratura;
use Hefesto\Modulos\Distribuidora\Importacion\MapeadorDistribuidora;
use Hefesto\Modulos\Distribuidora\Importacion\PlanDeImportacion;
use Hefesto\Modulos\Distribuidora\Importacion\RespaldoInvalido;
use Hefesto\Modulos\Distribuidora\Importacion\ValidadorDeRespaldo;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

/** @param array<string, mixed>|null $estado */
function distribuidoraPlan(?array $estado = null, string $politicaRut = 'rechazar'): PlanDeImportacion
{
    return (new MapeadorDistribuidora)->planificar($estado ?? Arranque::fixture(), $politicaRut);
}

it('cuenta cada colección leída', function (): void {
    expect(distribuidoraPlan()->conteos)->toEqual([
        'customers' => 4, 'inventory' => 8, 'suppliers' => 1, 'orders' => 5, 'payments' => 2,
        'purchases' => 1, 'routes' => 1, 'movements' => 0, 'audit' => 1, 'history' => 6,
    ]);
});

it('reconstruye el stock físico como disponible del MVP más lo reservado por pedidos abiertos', function (): void {
    $plan = distribuidoraPlan();

    expect($plan->existencias)->toEqual([
        'AB-001' => ['fisico' => 52, 'reservado' => 4, 'disponible' => 48],
        'AB-002' => ['fisico' => 81, 'reservado' => 6, 'disponible' => 75],
        'BE-001' => ['fisico' => 100, 'reservado' => 4, 'disponible' => 96],
        'AS-001' => ['fisico' => 10, 'reservado' => 2, 'disponible' => 8],
        'CA-001' => ['fisico' => 34, 'reservado' => 0, 'disponible' => 34],
        'AS-002' => ['fisico' => 14, 'reservado' => 3, 'disponible' => 11],
        'BE-002' => ['fisico' => 72, 'reservado' => 8, 'disponible' => 64],
        'AB-003' => ['fisico' => 52, 'reservado' => 0, 'disponible' => 52],
    ]);

    foreach (Arranque::fixture()['inventory'] as $producto) {
        expect($plan->existencias[$producto['sku']]['disponible'])->toBe($producto['stock']);
    }
});

it('traduce número, estado, reserva y vencimiento de cada pedido', function (): void {
    $plan = distribuidoraPlan();

    expect(array_column($plan->pedidos, 'id_externo'))->toBe(['2058', '2057', '2056', '2055', '2054'])
        ->and($plan->pedido('2058'))->toMatchArray([
            'numero' => 'PED-2058', 'numero_origen' => 2058, 'estado' => 'en_preparacion', 'reserva' => 'activa',
            'cliente_externo' => 'c1', 'condicion_pago' => 'credito', 'fecha_entrega' => '2026-11-21', 'vence_en' => '2026-12-06',
            'direccion_entrega' => 'Calle Demo 100', 'zona' => 'Zona Oriente', 'total_mvp_clp' => 252461, 'total_nucleo_clp' => 252461,
        ])
        ->and($plan->pedido('2056'))->toMatchArray(['numero' => null, 'estado' => 'borrador', 'reserva' => 'ninguna'])
        ->and($plan->pedido('2055'))->toMatchArray(['numero' => 'PED-2055', 'estado' => 'despachado', 'reserva' => 'consumida'])
        ->and($plan->pedido('2054'))->toMatchArray(['estado' => 'entregado', 'reserva' => 'consumida', 'total_mvp_clp' => 118447]);
});

it('conserva precio y costo de las líneas del respaldo sin recalcular', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'orders.1.lines.0.price', 20000);
    $pedido = distribuidoraPlan($estado)->pedido('2057');

    expect($pedido['lineas'][0])->toEqual(['articulo_externo' => 'p4', 'cantidad' => 2, 'precio_clp' => 20000, 'costo_clp' => 19200, 'preparada' => false])
        ->and($pedido['total_mvp_clp'])->toBe(170902)
        ->and($pedido['total_nucleo_clp'])->toBe(170902);
});

it('cuadra totales y pagos al peso', function (): void {
    $plan = distribuidoraPlan();

    expect($plan->cuadratura)->toEqual([
        'total_pedidos_mvp_clp' => 819249, 'total_pedidos_nucleo_clp' => 819249,
        'pagos_clp' => 168447, 'cuadra' => true, 'pedidos_descuadrados' => [],
    ])->and($plan->esEjecutable())->toBeTrue();
});

it('mapea los pagos como cobros importados con el medio del núcleo', function (): void {
    expect(distribuidoraPlan()->cobros)->toEqual([
        ['pedido_externo' => '2058', 'monto_clp' => 50000, 'medio' => 'efectivo', 'referencia' => null, 'fecha' => '2026-11-20T15:00:00.000Z', 'origen' => 'importado'],
        ['pedido_externo' => '2054', 'monto_clp' => 118447, 'medio' => 'transferencia', 'referencia' => 'Pago de ejemplo', 'fecha' => '2026-11-21T18:00:00.000Z', 'origen' => 'importado'],
    ]);
});

it('un medio de pago desconocido deja el plan sin ejecutar', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'orders.4.payments.0.method', 'Cheque');
    $plan = distribuidoraPlan($estado);

    expect($plan->rechazos)->toBe(['orders.4.payments.0.method:valor'])
        ->and($plan->esEjecutable())->toBeFalse();
});

it('separa la preparación por línea y la entrega', function (): void {
    $plan = distribuidoraPlan();

    expect(array_column($plan->pedido('2058')['lineas'], 'preparada'))->toBe([true, false, false])
        ->and($plan->pedido('2054')['entrega'])->toEqual(['recibido_por' => 'Receptor Demo', 'comprobante' => 'GD-1001', 'entregado_en' => '2026-11-21T17:00:00.000Z'])
        ->and($plan->pedido('2058')['entrega'])->toBeNull();
});

it('lleva notas, historial y rutas a notas del pedido, sin el nombre del conductor', function (): void {
    $plan = distribuidoraPlan();
    $notasDe = fn (string $id): array => array_values(array_filter($plan->notas, fn (array $n): bool => $n['pedido_externo'] === $id));

    expect($notasDe('2055'))->toEqual([
        ['pedido_externo' => '2055', 'texto' => 'Registro de demostración', 'fecha' => null],
        ['pedido_externo' => '2055', 'texto' => 'Pedido de ejemplo creado', 'fecha' => '2026-11-20T12:00:00.000Z'],
        ['pedido_externo' => '2055', 'texto' => 'Ruta Sur 01 · vehículo Furgón 01', 'fecha' => '2026-11-21'],
    ])
        ->and(count($plan->notas))->toBe(12)
        ->and((string) json_encode($plan, JSON_UNESCAPED_UNICODE))->not->toContain('Conductor Demo')
        ->and($plan->bitacora)->toEqual([['accion' => 'order', 'referencia' => '2058', 'fecha' => '2026-11-20T12:00:00.000Z']]);
});

it('mapea clientes con RUT canónico, un solo cupo y condiciones comerciales aparte', function (): void {
    $plan = distribuidoraPlan();

    expect($plan->clientes[0])->toEqual([
        'id_externo' => 'c1', 'tipo' => 'empresa', 'nombre' => 'Almacén Demo Uno', 'rut' => '11111111-1',
        'direccion' => 'Calle Demo 100', 'limite_credito_clp' => 600000,
        'contacto' => ['nombre' => 'Contacto Demo Uno', 'correo' => 'contacto1@demo.invalid', 'telefono' => null],
    ])
        ->and($plan->clientes[1]['rut'])->toBeNull()
        ->and($plan->condiciones[0])->toEqual(['cliente_externo' => 'c1', 'lista' => 'Mayorista', 'condicion_pago' => 'credito', 'dias_credito' => 15, 'zona' => 'Zona Oriente'])
        ->and($plan->condiciones[2])->toEqual(['cliente_externo' => 'c3', 'lista' => 'Estándar', 'condicion_pago' => 'contado', 'dias_credito' => 0, 'zona' => 'Zona Centro'])
        ->and($plan->listas)->toEqual([
            ['nombre' => 'Estándar', 'descuento_milesimas' => 0, 'es_predeterminada' => true],
            ['nombre' => 'Mayorista', 'descuento_milesimas' => 8000, 'es_predeterminada' => false],
            ['nombre' => 'Preferente', 'descuento_milesimas' => 15000, 'es_predeterminada' => false],
        ]);
});

it('mapea artículos sin el color, proveedores, emisor y compras', function (): void {
    $plan = distribuidoraPlan();

    expect($plan->articulos[0])->toEqual([
        'id_externo' => 'p1', 'sku' => 'AB-001', 'nombre' => 'Aceite vegetal 1 L', 'unidad' => 'Caja de 12', 'categoria' => 'Abarrotes',
        'precio_clp' => 24900, 'costo_clp' => 17900, 'stock_minimo' => 12, 'afecto_iva' => true, 'precio_incluye_iva' => false,
    ])
        ->and($plan->proveedores)->toEqual([['id_externo' => 's1', 'nombre' => 'Proveedor Demo', 'contacto' => 'Contacto Demo Proveedor', 'correo' => 'proveedor@demo.invalid', 'telefono' => null]])
        ->and($plan->emisor)->toEqual(['razon_social' => 'Distribuidora Demo', 'correo' => 'ventas@demo.invalid', 'telefono' => null, 'direccion' => 'Bodega demo'])
        ->and($plan->compras)->toEqual([[
            'id_externo' => 'pu1', 'proveedor_externo' => 's1', 'referencia' => 'OC-1', 'estado' => 'parcial',
            'lineas' => [['articulo_externo' => 'p4', 'cantidad' => 4, 'costo_clp' => 19000, 'recibido' => 2]],
        ]]);
});

it('rechaza un RUT inválido sin mostrarlo, o lo deja como prospecto si se pide', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'customers.1.rut', '11.111.111-2');

    $estricto = distribuidoraPlan($estado);
    $prospecto = distribuidoraPlan($estado, 'prospecto');

    expect($estricto->rechazos)->toBe(['customers.1.rut:invalido'])
        ->and($estricto->esEjecutable())->toBeFalse()
        ->and((string) json_encode($estricto->rechazos))->not->toContain('11.111.111-2')
        ->and($prospecto->rechazos)->toBe([])
        ->and($prospecto->clientes[1]['rut'])->toBeNull()
        ->and($prospecto->rutsInvalidosComoProspecto)->toBe(1);
});

it('no acepta una política de RUT desconocida', function (): void {
    expect(fn () => distribuidoraPlan(null, 'ignorar'))->toThrow(InvalidArgumentException::class);
});

it('fija la numeración siguiente después del mayor pedido importado', function (): void {
    expect(distribuidoraPlan()->siguienteNumero)->toBe(2059);
});

it('planificar dos veces el mismo respaldo da exactamente el mismo plan', function (): void {
    expect(json_encode(distribuidoraPlan()))->toBe(json_encode(distribuidoraPlan()));
});

it('un respaldo inválido no produce plan y el error no lleva datos', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'customers.0.creditLimit', 'Almacén Demo Uno');

    try {
        distribuidoraPlan($estado);
        $this->fail('Debió lanzar RespaldoInvalido');
    } catch (RespaldoInvalido $e) {
        expect($e->errores)->toContain('customers.0.creditLimit:entero')
            ->and($e->getMessage())->not->toContain('Almacén');
    }
});

it('un sku duplicado se rechaza antes de mapear', function (): void {
    $estado = Arranque::fixture();
    data_set($estado, 'inventory.1.sku', 'AB-001');

    try {
        distribuidoraPlan($estado);
        $this->fail('Debió lanzar RespaldoInvalido');
    } catch (RespaldoInvalido $e) {
        expect($e->errores)->toContain('inventory.1.sku:duplicado');
    }
});

it('un plan con la cuadratura descuadrada no es ejecutable y nombra el pedido', function (): void {
    $plan = distribuidoraPlan();
    $descuadrada = Cuadratura::calcular([
        ['id_externo' => '2058', 'total_mvp_clp' => 252461, 'total_nucleo_clp' => 252461],
        ['id_externo' => '2057', 'total_mvp_clp' => 181767, 'total_nucleo_clp' => 181768],
    ], [50000]);
    $otro = $plan->conCuadratura($descuadrada);

    expect($plan->esEjecutable())->toBeTrue()
        ->and($otro->cuadratura['cuadra'])->toBeFalse()
        ->and($otro->cuadratura['pedidos_descuadrados'])->toBe(['2057'])
        ->and($otro->rechazos)->toBe([])
        ->and($otro->esEjecutable())->toBeFalse();
});

it('todo respaldo que pasa el validador se planifica sin excepciones', function (array $cambios): void {
    $estado = Arranque::fixture();
    foreach ($cambios as $ruta => $valor) {
        if ($valor === '__quitar__') {
            data_forget($estado, $ruta);
        } else {
            data_set($estado, $ruta, $valor);
        }
    }

    expect((new ValidadorDeRespaldo)->validar($estado))->toBe([])
        ->and(fn () => (new MapeadorDistribuidora)->planificar($estado))->not->toThrow(Throwable::class);
})->with([
    'sin receptor ni comprobante' => [['orders.4.receiver' => '__quitar__', 'orders.4.deliveryReference' => '__quitar__']],
    'sin fecha de entrega efectiva' => [['orders.4.deliveredAt' => '__quitar__', 'orders.4.receiver' => '__quitar__', 'orders.4.deliveryReference' => '__quitar__']],
    'sin notas' => [['orders.0.notes' => '__quitar__']],
    'pago sin referencia' => [['orders.4.payments.0.reference' => '__quitar__']],
    'ruta sin pedidos' => [['routes.0.orderIds' => []]],
    'pedido sin líneas ni historial' => [['orders.2.lines' => [], 'orders.2.history' => []]],
    'colecciones opcionales vacías' => [['purchases' => [], 'routes' => [], 'movements' => [], 'audit' => [], 'suppliers' => []]],
    'id de pedido no numérico' => [['orders.2.id' => 'A-2056']],
    'id de pedido en el tope' => [['orders.2.id' => '1000000000']],
]);
```

Test de la función pura en `tests/Generador/Modulos/Distribuidora/CuadraturaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Distribuidora\Importacion\Cuadratura;
use Tests\Generador\Modulos\Distribuidora\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

it('cuadra cuando los dos totales coinciden en todos los pedidos', function (): void {
    expect(Cuadratura::calcular([
        ['id_externo' => 'A', 'total_mvp_clp' => 1000, 'total_nucleo_clp' => 1000],
        ['id_externo' => 'B', 'total_mvp_clp' => 2000, 'total_nucleo_clp' => 2000],
    ], [500, 700]))->toEqual([
        'total_pedidos_mvp_clp' => 3000, 'total_pedidos_nucleo_clp' => 3000,
        'pagos_clp' => 1200, 'cuadra' => true, 'pedidos_descuadrados' => [],
    ]);
});

it('descuadra y lista cada pedido con totales distintos, en orden', function (): void {
    expect(Cuadratura::calcular([
        ['id_externo' => 'A', 'total_mvp_clp' => 1000, 'total_nucleo_clp' => 1000],
        ['id_externo' => 'B', 'total_mvp_clp' => 2000, 'total_nucleo_clp' => 2001],
        ['id_externo' => 'C', 'total_mvp_clp' => 5000, 'total_nucleo_clp' => 4999],
    ], [500]))->toEqual([
        'total_pedidos_mvp_clp' => 8000, 'total_pedidos_nucleo_clp' => 8000,
        'pagos_clp' => 500, 'cuadra' => false, 'pedidos_descuadrados' => ['B', 'C'],
    ]);
});

it('sin pedidos ni pagos cuadra en cero', function (): void {
    expect(Cuadratura::calcular([], []))->toEqual([
        'total_pedidos_mvp_clp' => 0, 'total_pedidos_nucleo_clp' => 0,
        'pagos_clp' => 0, 'cuadra' => true, 'pedidos_descuadrados' => [],
    ]);
});

it('rechaza totales y pagos fuera de tope o negativos sin desbordar', function (): void {
    $pedido = fn (int $mvp, int $nucleo): array => [['id_externo' => 'A', 'total_mvp_clp' => $mvp, 'total_nucleo_clp' => $nucleo]];

    expect(Cuadratura::calcular($pedido(2_000_000_000_000, 2_000_000_000_000), [1_000_000_000_000])['cuadra'])->toBeTrue()
        ->and(fn () => Cuadratura::calcular($pedido(2_000_000_000_001, 1), []))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Cuadratura::calcular($pedido(-1, -1), []))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Cuadratura::calcular([], [1_000_000_000_001]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Cuadratura::calcular([], [-1]))->toThrow(InvalidArgumentException::class);
});
```

**Rojo esperado** (el soporte de la Tarea 1 ya existe): `Error: Class "Hefesto\Modulos\Distribuidora\Importacion\MapeadorDistribuidora" not found` en el mapeador y `Class "...\Importacion\Cuadratura" not found` en `CuadraturaTest`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR). Un archivo de test por comando de `pest`:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/MapeadorDistribuidoraTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && ./vendor/bin/pest tests/Generador/Modulos/Distribuidora/CuadraturaTest.php'`
- Verde → `MapeadorDistribuidoraTest`: `Tests:    27 passed` (16 anteriores + sku duplicado 1 + cuadratura descuadrada 1 + 9 variantes válidas); `CuadraturaTest`: `Tests:    4 passed` (31 en total).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-distribuidora && find presets/modulos/distribuidora tests/Generador/Modulos/Distribuidora -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

## Cierre (tarea final) — sin carga en el Xeon

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`, un commit por tarea (`git log --oneline origin/develop..HEAD`), **sin `git push` y sin suites**: no corre PHPStan, Pint, la suite completa, `red-team-fuzzer` ni `universal-pattern-detector`.
2. Luego el coordinador hace push, abre el PR a `develop` y registra: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-distribuidora final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold'`, con todos los checks `pass`/`skipping` y `headRefOid` = HEAD local.
3. Lo que verifica el CI del PR (`ci.yml`): Pint (`pint --test`), PHPStan nivel 8 completo sin baseline ni `@phpstan-ignore` (`[OK] No errors`), `composer audit`, migraciones sobre MariaDB, la suite Pest completa (incluye `tests/Generador/Modulos/Distribuidora`: `Tests:    186 passed` = 21 + 28 + 20 + 86 + 31, y los candados `GeneradorNoLlevaPresetsAPhpstanTest`, `PaqueteDelNucleoNoViajaTest`, `ElGeneradorNoViajaNiContaminaTest` y `LosConfigDeLosPresetsEstanEnLaPlantillaTest`), Trivy y gitleaks. **Ese CI tiene que estar en verde antes de fusionar.**

Además:
- Una entrada en `CHANGELOG.md`: «Módulo distribuidora, ola 1: máquina del pedido, precio por lista, cupo y cobranza, y validador y mapeador del respaldo del MVP, sin escritura».
- En `presets/modulos/distribuidora/README.md`, la lista de dependencias de la ola 2 (sección «Fuera de alcance» de este plan).

## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores, procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos: `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`. Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan, sin cambiar argumentos ni variables. No se definen `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN` ni otra variable que elija contenedor, imagen o base. Si el script del plan usa docker por dentro, se llama tal cual; el constructor no replica ni depura esos pasos a mano.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas (stack caído, contenedor que no existe, credencial que falta), **no se improvisa**: se escribe `.superpowers/minimax/modulo-distribuidora/bloqueo.md` con el error literal y se para (única excepción a no escribir bajo `.superpowers/`).

## Fuera de alcance

**Ola 2, bloqueada por piezas comunes que no están en develop** (orden del anexo E: comun → clientes → importador → caja → inventario → agenda):
- Migraciones `dis_listas_precio`, `dis_lista_precios_articulo`, `dis_condiciones_cliente`, `dis_pedidos`, `dis_preparaciones`, `dis_entregas` y `dis_notas`, con sus modelos.
  - Necesitan `PerteneceATenant`, `TenantScope` y `Dinero` de `comun`, `cli_clientes` de `clientes`, `art_articulos` de `articulos` y `doc_documentos` de `documentos`.
  - Cuando lleguen, se prueban con un `Arranque::preparar()` al estilo de `comun` y `migrate --path`, en MariaDB y Postgres.
- Actions (`CrearPedido`, `ConfirmarPedido`, `DespacharPedido`, `CancelarPedido`, …), policies, outbox, `PlanificadorDeDespacho` y `DespachoManual`. Necesitan:
  - de `inventario`: `reservarTodo`, `consumirReserva` y `liberar` (DIS P-1, P-2, P-3), y `CatalogoDeInventario::metodoCosteo(articuloId)` para el costeo `ultimo` por artículo;
  - de `documentos`: `emitir` y `registrarTipo('pedido', anulacion='transicion')`;
  - de `caja`: `Cobrable::mediosPermitidos()` sin `credito_cliente`, y `Caja::pagadoNeto`.
- El escritor del importador sobre `PlanDeImportacion`: `imp_origenes`, `imp_corridas`, aprobación, `fijarSiguiente('pedido', 2059)`, y las fuentes `FilaSupabase` y `FilaD1Sites` (DIS P-8). Depende de la pieza `importador`, que no tiene plan.
- Exportación y supresión mediante `FuenteDeDatosDelCliente` (contrato vigente, anexo E), aplicando la Ley 19.628 hoy y la 21.719 desde el 15-10-2027:
  - veto con saldo o pedidos en curso: falta `puedeSuprimir` en el contrato;
  - PDF de la nota de pedido mediante `doc_archivos` (`titular_tipo`/`titular_id`) y `ArchivoEmitido::delTitular()`.
- `distribuidora:retencion` y `distribuidora:demo`.

**Dependencias compartidas con el módulo soporte**
- Registro de autoload de `hefesto-php` en tests y bloque `scanDirectories` de `phpstan.neon`, que también trae la rama de `comun`. Hay que unificarlos al mergear para no duplicar.
- Pieza `importador`: fuentes, `imp_*` y aprobación. Soporte tampoco pide `FilaD1Sites`.
- Veto de supresión en `FuenteDeDatosDelCliente`.
- Slugs de rol de U2 frente a `vendedor`/`encargado`/`dueno`/`bodeguero` de la máquina. Si U2 fija otros nombres, se renombran en la máquina (revisión §5.2-3).

**Otras exclusiones**
- Pantallas: el panel Filament del personal de la spec §4.9 (Pedidos, Cobranza, Preparación del día, Listas de precio, Ajustes) **se rehace en Inertia + React en otra ola**, con parada de diseño con César (PC anexo G). Filament queda solo para agentes de Hefesto tras la VPN. Esta ola no crea Inertia, Filament ni Blade.
- Rutas de despacho (R9), portal B2B (U7), factura y guía (R2), intereses por mora.
- Reglas que dependen de la Action, no de la máquina: «el vendedor solo cancela su borrador», carteras (D-6), fecha de entrega no pasada (D-8), 1 a 100 líneas no repetidas (D5).
- Cambiar dependencias, `.env`, `.githooks`, CI o cualquier archivo fuera de los listados.
- **Pendiente anotado, no se agrega al Xeon:** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no corren en el CI del repo (`ci.yml` tiene Trivy y gitleaks). Quien fusiona decide si hace falta correrlos en otro lugar o agregarlos al CI en otro plan.

## Crítica Copilot ronda 1

1. Validador incompleto: resuelta. El validador exige presencia, tipo y rango de cada campo que lee el mapeador (textos, contactos, `tier` ∈ listas del settings, `paymentTerm` ∈ {Crédito, Contado}, `days`, `sku`, `unit`, `category`, `cost`, `picked` bool, fechas Y-m-d o ISO estrictas, `receiver`/`deliveryReference` opcionales, `method` string). El dataset de defectos pasa de 17 a 80 casos y un test comprueba que 9 variantes válidas no lanzan en el mapeador.
2. Desbordamientos: resuelta acotando rangos (monto/precio/costo/límite ≤ 10¹², cantidad ≤ 10⁶, id de pedido ≤ 10⁹, neto de pedido ≤ 10¹²) con código `:rango`, `Limites::sumar` y la resta en `alcanza`; se documenta en «Topes y aritmética» que ningún producto ni suma desborda int64; hay tests de límite en las Tareas 2, 3, 4 y 5.
3. SKU duplicado: resuelta. `sku` no vacío y único (`inventory.<i>.sku:duplicado`), con casos en el dataset y un test del mapeador que lo rechaza antes de mapear.
4. Cuadratura sin rama falsa: resuelta. `Importacion\Cuadratura::calcular` es función pura con `CuadraturaTest` (totales fabricados distintos, pedido listado) y un test de `PlanDeImportacion::conCuadratura` que muestra `esEjecutable() === false`; con los topes ambos totales siempre coinciden en un respaldo válido, y eso queda documentado en el Diagnóstico y en la Tarea 5.
5. La máquina no es frontera de autorización: resuelta. README y PHPDoc de `EstadoPedido` dicen que roles, estado y guardas se derivan del actor autenticado y del tenant, nunca del cliente; un test lo comprueba en ambos archivos.
6. Rojo previo a la funcionalidad: resuelta. `Arranque`, el fixture y `phpstan.neon` se crean primero en la Tarea 1 como soporte fuera del rojo; los «Rojo esperado» de las Tareas 1 a 5 son la ausencia de la clase o archivo de dominio.
7. Privacidad y mensajes de error: resuelta. Un test comprueba que el mensaje de `desdeMvp('Pagado')` no contiene `Pagado`; `FixtureSinteticoTest` exige `Demo` en nombres y contactos, direcciones `Calle Demo…` o `Bodega demo`, y se corrigió el contacto del proveedor del fixture.
8. Herramientas finales: resuelta. El cierre comprueba `command -v` de cada escáner (ruta registrada) y los corre bajo `~/bin/carga-segura distrib-escaneo`; si no existen, `bloqueo.md`.
10. (Copilot, plan mantenciones, aplica a los tres): resuelta. El worktree tiene `vendor/` propio copiado de develop (el `composer.lock` del checkout principal no coincide con develop); PHPStan corre como `~/bin/carga-segura phpstan-distrib -- ./vendor/bin/phpstan analyse --memory-limit=2G` desde la raíz del worktree, no se instala ni actualiza nada, y si `test-aislado.sh` no encuentra un `vendor/` utilizable se escribe `bloqueo.md`. Se quitó toda mención al `vendor/` del checkout principal.

PLAN_LISTO
