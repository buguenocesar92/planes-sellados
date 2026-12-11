# Módulo `distribuidora` del núcleo hefesto-scaffold: diseño

Fecha: 2026-12-01 · Entidad: **Hefesto** · Estado: borrador para revisión (coordinador dev-8d y César).
Orden de origen: `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` §1, punto 7 («mantenciones y distribuidora»).
Inventario: `mvp-a-nucleo-inventario-20261201.md`, fila `distribuidora-y-mantenciones` (A), fila `distribuidora-odoo` (D),
nota «las rutas esperan a R9».
Contrato de piezas comunes: borrador `~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
(en adelante **PC**). Specs hermanas: `2026-12-01-modulo-reservas-design.md`, `2026-12-01-modulo-taller-design.md`,
`2026-12-01-modulo-mantenciones-design.md` (misma carpeta).

Fuentes leídas (solo lectura; no ejecuté suites, builds, Docker ni git):
- MVP A: `~/Dev/personal/mvp/hefesto-distribuidora-y-mantenciones/hefesto-distribuidora/` (en adelante **MVP**; rutas relativas a esa carpeta).
- D: `~/Dev/personal/mvp/hefesto-distribuidora-odoo/seed/distribuidora.state.json` (solo como fixture).

Marcas: **[V]** verificado hoy en archivo · **[SV]** sin verificar · **[D-n]** decisión tomada sin consultar (§12-bis).

---

## 1. Intención

Una distribuidora mayorista B2B (abarrotes, bebidas, aseo, cafetería) vende a almacenes, minimarkets y cafeterías con
precios según la lista del cliente, controla cupo de crédito y plazo de pago, prepara los pedidos en bodega, los
despacha, registra la entrega y cobra. Compra a proveedores con recepción parcial.

Por qué: el MVP cubre el ciclo, pero en un JSON por instancia, con una contraseña compartida, IVA calculado a mano
(`× 1.19`), stock mutado sin bodega ni costo promedio y PII en claro. En el núcleo, casi todo es combinación de piezas:
clientes con cupo, artículos con IVA, documentos numerados, caja, e inventario con reservas y compras.

### Metas
1. Portar **completo** el comportamiento del MVP salvo las rutas: cada regla de §2.3 con su test.
2. Módulo activable `presets/modulos/distribuidora/` en el molde de PC §4, encima de `comun`, `clientes`, `articulos`,
   `documentos`, `caja`, `inventario` e `importador`.
3. Listas de precio por cliente como **extensión propia** (PC §8.1 las deja fuera de `articulos`: «solo distribuidora,
   que lo agrega en su módulo»).
4. Precio, IVA y totales calculados solo en el servidor; el precio enviado por el cliente se ignora (test del MVP).
5. Cobranza con cupo de crédito, plazo y saldo vencido, visible solo para quien corresponde.
6. Ley 21.719 desde el día uno.
7. Importar sin pérdida el estado `format: 'hefesto-distribuidora', schemaVersion: 1`.

### No-metas (v1)
- **Rutas de despacho** (agrupar pedidos, conductor, vehículo, orden de visita, seguimiento): esperan a **R9**
  (multicourier). v1 despacha pedido por pedido y deja un punto de extensión (§4.8).
- Portal B2B para que el cliente haga pedidos o vea su saldo (requiere U7; spec aparte, con parada con César).
- Factura electrónica o guía de despacho (R2). Solo se publica el evento.
- Intereses por mora, cobranza automática por WhatsApp/correo, envío a boletines comerciales.
- Varias bodegas visibles en la operación (v1 usa la bodega «Principal»; el modelo de `inventario` las admite).
- Edición de líneas de un pedido confirmado (el MVP tampoco la tiene: se cancela y se rehace).
- Cuentas por pagar a proveedores (PC §8.4 lo deja fuera).

### Anti-metas
- Que un vendedor o un usuario vea pedidos, precios especiales o deuda de un cliente que no le corresponde.
- Que el precio, el descuento o el total salgan del navegador.
- Stock negativo por una carrera entre dos confirmaciones.
- Datos de deuda de un cliente en logs, colas, avisos o servicios externos.
- Tablas propias de stock, caja, numeración o cliente en `distribuidora`.
- Código o esquema de Odoo (`sale`, `stock`, `account`) en el núcleo.

---

## 2. Lo que hay hoy en el MVP (verificado)

### 2.1 Arquitectura
- Misma plantilla que mantenciones: Next de ChatGPT Sites + portable Node (`portable/server.mjs`). Estado JSON en
  `hefesto_distribuidora_states` (Supabase) o `distribuidora(owner, data, revision)` (D1, `db/schema.ts:2`) [V].
- API única `mutate(state, action, actor)` (`lib/domain.ts:17-35`) con `revision` optimista; ruta `/api/store`
  (`server.mjs:25`, `app/api/store/route.ts`).
- Una contraseña compartida (`server.mjs:10-12`), actor fijo `'Administrador local'` (`server.mjs:25`); en Sites el
  actor es `user.email` (`route.ts`, POST). Sin roles.
- La pantalla tiene una sección «Integraciones» con Odoo, SII, WhatsApp, pasarela y correo marcados «Sin conectar»
  (`app/page.tsx:30`): nada de eso existe.

### 2.2 Entidades (`lib/domain.ts:10`, respaldo validado en `lib/transfer.ts:2`)

| Colección | Campos | Notas |
|---|---|---|
| `settings` | `name, email, phone, address, discounts{Estándar:0, Mayorista:n, Preferente:n}` | descuentos 0–80 % (`domain.ts:34`) |
| `customers` | `id, name (razón social), contact, rut (texto libre, sin validar), email, phone, address, zone, tier, creditLimit, paymentTerm (Contado/Crédito), days` | `domain.ts:18` |
| `inventory` | `id, name, sku (único), category, unit (unidad de venta: «Caja de 12»), price (neto), cost, stock, min, color` | `domain.ts:19` |
| `suppliers` | `id, name, contact, email, phone` | `domain.ts:31` |
| `orders` | `id` (numérico ≥2001), `customerId, status, created, delivery, due, address, zone, paymentTerm, notes, lines[{id, productId, name, sku, unit, qty, price, cost, picked}], payments[{id, amount, method, reference, date}], history[], deliveredAt, receiver, deliveryReference` | `domain.ts:21-30` |
| `purchases` | `id, number (= cantidad + 1), supplierId, reference, created, status (Pendiente/Parcial/Recibida), lines[{id, productId, qty, cost, received}], receipts[]` | `domain.ts:32-33` |
| `routes` | `id, name, driver, vehicle, date, status (Planificada/En ruta/Completada), orderIds[], departedAt` | `domain.ts:28-30` |
| `movements` | `id, productId, date, delta, balance, reason, reference, actor` | `domain.ts:17` |
| `audit` | `id, date, actor, action, reference, detail` | `domain.ts:35` |

### 2.3 Reglas reales (cada una es test, §11)

| # | Regla | Dónde |
|---|---|---|
| D1 | Estados: `Borrador, Confirmado, Preparación, En ruta, Entregado, Cancelado` | `domain.ts:1` |
| D2 | **Listas = tres niveles fijos** (`Estándar, Mayorista, Preferente`) con un % de descuento global por nivel; precio de línea = `round(precio × (1 − %/100))` | `domain.ts:2,8` |
| D3 | Neto = Σ `qty × price`; **total = `round(neto × 1,19)`** (todo afecto, IVA sobre el total del pedido) | `domain.ts:4-5` |
| D4 | Pagado = Σ pagos; deuda del cliente = Σ `max(0, total − pagado)` de pedidos que no están en Borrador ni Cancelado | `domain.ts:6-7` |
| D5 | Crear pedido: cliente existente; 1–100 líneas; producto existente y no repetido; `qty` entero ≥1; **precio puesto por el servidor según la lista** (el precio enviado se ignora); costo copiado; fecha de entrega válida; vencimiento = entrega + `days` del cliente; dirección = la enviada o la del cliente; número `max(2000, ids)+1` | `domain.ts:21`, `tests/domain.test.mjs:3` |
| D6 | Confirmar: solo Borrador; si es a crédito, `deuda + total ≤ creditLimit`; descuenta stock de cada línea («Reserva de pedido») y falla entero si alguno queda negativo (atómico) | `domain.ts:22`, `tests/domain.test.mjs:4` |
| D7 | Preparar: solo Confirmado | `domain.ts:23` |
| D8 | Marcar línea preparada (`picked`): solo en Preparación | `domain.ts:24` |
| D9 | Pago: no en Borrador ni Cancelado (sí en Entregado: cobranza posterior); monto entero ≥1; `monto ≤ total − pagado`; método ∈ {Transferencia, Efectivo, Tarjeta}; referencia opcional | `domain.ts:25`, `tests/domain.test.mjs:5` |
| D10 | Cancelar: solo Borrador, Confirmado o Preparación; **sin pagos** («requiere conciliación»); motivo obligatorio; si no era Borrador, devuelve el stock; se saca de rutas planificadas | `domain.ts:26`, `tests/domain.test.mjs:4` |
| D11 | Despachar (por ruta): cada pedido en Preparación con **todas** las líneas preparadas; los de **contado deben estar pagados**; pasan a En ruta | `domain.ts:29`, `tests/domain.test.mjs:3,5` |
| D12 | Entregar: solo En ruta; receptor y comprobante obligatorios; la ruta se completa cuando todos sus pedidos están entregados | `domain.ts:30` |
| D13 | Ruta: nombre, conductor y vehículo; pedidos distintos, en Preparación y no asignados a otra ruta no completada | `domain.ts:28` |
| D14 | Producto: nombre, SKU y unidad; SKU único; precio, costo y mínimo enteros ≥0; stock inicial solo al crear | `domain.ts:19` |
| D15 | Ajuste de stock: producto y motivo; delta entero ≠0, `|delta| < 1 000 000`; nunca negativo | `domain.ts:17,20` |
| D16 | Compra: proveedor existente; líneas con producto existente no repetido, `qty ≥1`, costo ≥0; estado Pendiente | `domain.ts:32` |
| D17 | Recepción: compra no Recibida; al menos una cantidad >0; líneas no repetidas; cada recepción ≤ pendiente; suma stock («Recepción de compra») y **fija el costo del producto al de la línea** (último costo); estado Parcial o Recibida | `domain.ts:33`, `tests/domain.test.mjs:6` |
| D18 | Ajustes: descuentos Mayorista y Preferente ≤ 80 % | `domain.ts:34` |
| D19 | Saldo vencido = Σ saldos de pedidos confirmados con `due < hoy` (indicador de pantalla) | `app/page.tsx:27` |
| D20 | Toda acción deja auditoría; las de pedido, historial | `domain.ts:17,35` |
| D21 | Respaldo: formato y versión exactos, ids únicos, enteros seguros ≥0 en precios, stock y cupo, referencias válidas | `transfer.ts:2` |

### 2.4 Hallazgos de seguridad y datos en el MVP (no se arrastran)
1. Una contraseña para todos y actor fijo (`server.mjs:10-12,25`).
2. Throttle de login por `req.socket.remoteAddress` (`server.mjs:20,30`): detrás de Traefik se comparte entre todos
   (DoS de login) y el `Map` no tiene tope **[V por lectura; no probado]**.
3. El GET devuelve el estado completo: clientes con RUT, contactos, cupos, deudas y costos a cualquier sesión
   (`server.mjs:25`).
4. PII en auditoría e historial: `detail = name || reason || reference` (`domain.ts:35`) guarda razón social y nombres;
   el historial guarda el nombre de quien recibe (`domain.ts:30`); la ruta guarda el nombre del conductor
   (`domain.ts:28`); en Sites el actor es un correo.
5. RUT como texto libre sin validar (`domain.ts:18`); en el seed va vacío.
6. **IVA sobre el total redondeado** (`domain.ts:5`) sin distinguir exentos: correcto solo si todo es afecto.
7. Confirmar **mueve stock físico** como «reserva» (`domain.ts:22`): el stock del MVP es «disponible», no físico; el
   despacho no mueve nada. Al portar se separa reserva de salida (§4.6).
8. El seed trae en `settings` el correo de dominio comercial de Hefesto y un móvil que parece real **[SV]**; las
   personas son ficticias con `example.com` y móviles `+56 9 5555 02xx` **[SV que no existan]**.
9. `EMPEZAR-AQUI.txt:5` publica la URL de una demo en ChatGPT Sites **[SV si sigue viva]**; los datos son ficticios.

---

## 3. Enfoques considerados

| | Enfoque | A favor | En contra |
|---|---|---|---|
| A | **Distribuidora autónoma** (productos, stock, pedidos, pagos propios) | Rápido | Duplica artículos, inventario y caja; el POS y la distribuidora del mismo negocio verían dos stocks |
| B | **Vertical sobre piezas, pedido como `Documento` tipo `pedido`** (elegido) | Numeración sin huecos, inmutabilidad, PDF y cálculo de IVA de la pieza; cobros con `caja`; stock con `inventario` | El pedido no se puede editar después de emitido (ya era así en el MVP); la preparación por línea va en tabla aparte |
| C | **Pedido como entidad propia `dis_pedidos` con líneas propias** y `Cobrable` | Más libertad (editar en borrador, número al crear) | Reimplementa líneas, totales e IVA, que PC prohíbe duplicar («recalcular dinero» y «reinventar»); la nota de pedido no tendría hash |

**Elegido B.** Un borrador es un `Documento` sin número (ULID); `confirmar` lo **emite** (número `PED-n`, instantáneas,
totales, PDF de nota de pedido con hash). `distribuidora` aporta la máquina del pedido, las listas de precio, las
condiciones comerciales del cliente, la preparación y la entrega.

---

## 4. Diseño

### 4.1 Forma del módulo
- `presets/modulos/distribuidora/` con el molde de PC §4: `README.md`, `config/distribuidora.php`,
  `database/migrations/000N_create_dis_*`, `resources/statemachine/pedido.machine.json`,
  `resources/views/documentos/pedido.blade.php`, `src/` (namespace `Hefesto\Modulos\Distribuidora\`).
- Prefijo `dis_`. ULID. `tenant_id string(64)` con `PerteneceATenant`. Islas con `db: postgres` [D-1].
- Provider: config, policies, tipo de documento `pedido`, mapeador del importador, aportante ARCOP, tipos U1
  («stock bajo» lo da `inventario`; distribuidora agrega «pedido por confirmar» y «saldo vencido»).
- `schemas/catalogo-modulos/v1.json`: `requiere: [comun, clientes, articulos, documentos, caja, inventario]`, opcional
  `importador`. Encendido por el derecho `modulo.distribuidora`, respaldo `distribuidora.habilitado` [D-2].
- Tests en `tests/Generador/Modulos/Distribuidora/`.

### 4.2 Qué pone cada pieza y qué pone distribuidora

| Concepto del MVP | Pieza | Qué agrega `distribuidora` |
|---|---|---|
| `customers` | `Cliente` (`tipo=empresa` o `persona`, RUT validado o nulo) + `Contacto` (`contact`) + `limite_credito` | `dis_condiciones_cliente`: lista, condición, días, zona, dirección de despacho |
| niveles y `discounts` | — | `dis_listas_precio`, `dis_lista_precios_articulo` |
| `inventory` (catálogo) | `Articulo` (`tipo=producto`, `precio` neto, `precio_incluye_iva=false`, `afecto_iva=true`, `costo`, `stock_minimo`, `unidad`) | nada |
| `inventory.stock`, `movements` | `inventario` (bodega Principal, existencias, movimientos, costeo `ultimo`) | nada |
| `orders` | `Documento` tipo `pedido` + líneas | `dis_pedidos` (extensión 1:1), `dis_preparaciones`, `dis_entregas` |
| `payments` | `caja.Cobro` contra el `Documento` | guarda de estados |
| `suppliers`, `purchases` | `inventario.Proveedor`, `Compra` con recepción parcial | nada |
| `routes` | — (R9) | punto de extensión `PlanificadorDeDespacho` |
| `history`, `audit` | `com_transiciones`, `activity_log` | `dis_notas` cifradas |

### 4.3 Modelo de datos

**`dis_listas_precio`**: `id, tenant_id, nombre string(80), descuento_pct_milesimas int (0–80 000, es decir 0–80,000 %),
es_predeterminada bool, activa bool, timestamps`. `unique(tenant_id, nombre)`; una sola predeterminada (validada en la
Action con `lockForUpdate`). Al instalar se crean «Estándar» (0 %, predeterminada), «Mayorista» y «Preferente» con los
valores del ajuste (D2). Se pueden crear más [D-3].

**`dis_lista_precios_articulo`** (precio especial, opcional): `id, tenant_id, lista_id FK cascade, articulo_id FK
restrict, precio_clp bigint ≥0, timestamps`. `unique(lista_id, articulo_id)`. Si existe, manda sobre el descuento de la
lista [D-3]. El MVP no lo tiene: es la forma habitual de «lista por cliente» y la pide la orden.

**`dis_condiciones_cliente`** (1:1 con `cli_clientes`)

| Columna | Tipo | Regla |
|---|---|---|
| `id`, `tenant_id` | | |
| `cliente_id` | FK `cli_clientes` | `unique(tenant_id, cliente_id)` |
| `lista_id` | FK `dis_listas_precio` restrict | por omisión la predeterminada |
| `condicion_pago` | enum `contado, credito` | |
| `dias_credito` | int 0–180 | 0 si contado |
| `zona` | string(80) null | no es PII (comuna/sector comercial) |
| `direccion_despacho` | text cifrado null | si es nula, se usa `Cliente.direccion` |
| `vendedor_id` | FK users null | cartera del vendedor (§6) [D-6] |
| `bloqueado` | bool | coordinación puede bloquear nuevos pedidos (no existe en el MVP) [D-7] |

El **cupo** es `Cliente.limite_credito` (PC §6), no una columna propia.

**`dis_pedidos`** (1:1 con `doc_documentos` tipo `pedido`)

| Columna | Tipo | Regla |
|---|---|---|
| `id`, `tenant_id` | | |
| `documento_id` | FK `doc_documentos` unique restrict | |
| `cliente_id` | FK `cli_clientes` restrict | redundante con el documento, para filtros y policy |
| `estado` | string(20) | máquina §4.5; índice `(tenant_id, estado)` |
| `lista_id` | FK | instantánea de la lista usada |
| `condicion_pago`, `dias_credito` | | instantánea al crear |
| `fecha_entrega` | date | ≥ hoy al crear [D-8] |
| `vence_en` | date | `fecha_entrega + dias_credito` (D5); se recalcula al confirmar si cambió la fecha |
| `direccion_entrega` | text cifrado | instantánea |
| `zona` | string(80) null | instantánea |
| `vendedor_id` | FK users null | |
| `motivo_cancelacion` | text cifrado null | |
| `numero_origen` | bigint null | id del MVP al importar |
| timestamps | | |

Índices: `(tenant_id, cliente_id, estado)`, `(tenant_id, estado, vence_en)` (cobranza), `(tenant_id, fecha_entrega)`.

**`dis_preparaciones`**: `id, tenant_id, pedido_id FK cascade, linea_documento_id FK, preparada bool, preparado_por,
preparado_en`. `unique(pedido_id, linea_documento_id)`. Existe porque la línea del documento es inmutable tras emitir.

**`dis_entregas`**: `id, tenant_id, pedido_id FK unique, recibido_por text cifrado, comprobante string(100)` (número de
guía o vale; no PII), `entregado_en, registrado_por, despacho_ref string(100) null` (referencia futura de R9).

**`dis_notas`**: `id, tenant_id, pedido_id FK cascade, texto cifrado (≤2000), autor_id, creado_en`.

No hay tablas propias de productos, stock, movimientos, proveedores, compras ni pagos.

### 4.4 Precio y totales
- `PrecioPara::calcular(Articulo, Cliente): Dinero` (servidor): precio especial de la lista si existe; si no,
  `round_half_up(precio × (1 − pct))` con `pct` en milésimas (enteros; sin flotantes). Test con los valores del seed:
  24 900 en Mayorista (8 %) = 22 908 (D2) [verificar el redondeo exacto en el test contra `Math.round`].
- Las líneas del `Documento` reciben ese precio como `precio unitario` copiado, `precio_incluye_iva=false`, `afecto` del
  artículo. Cualquier precio en la petición se ignora (test del MVP `domain.test.mjs:3`).
- Totales con `CalculadoraDeTotales` de `documentos`. IVA por documento (PC §11-D1 por omisión) = mismo resultado que
  el `round(neto × 1,19)` del MVP cuando todo es afecto; con exentos, PC lo hace bien y el MVP no. El test de paridad
  usa solo afectos.
- Sin descuento global en v1 (el MVP no lo tiene).

### 4.5 Máquina `pedido.machine.json` (`hefesto.statemachine/v1`, campo `estado`)

Estados: `borrador` (inicial), `confirmado`, `en_preparacion`, `despachado` (= «En ruta» del MVP), `entregado`,
`cancelado`. Finales: `entregado` (para el flujo físico; sigue admitiendo cobros) y `cancelado`.

| Transición | De → A | Roles | Guarda (payload calculado) | Motivo | Efecto en la Action (una transacción) |
|---|---|---|---|---|---|
| `confirmar` | borrador → confirmado | vendedor (cartera), encargado, dueno | `cliente_habilitado eq true` y `cupo_suficiente eq true` | no | `Documento::emitir()` (número `PED-n`, PDF); `Inventario::reservar` por línea (falla entera si falta stock, D6); outbox `pedido.confirmado` |
| `preparar` | confirmado → en_preparacion | bodeguero, encargado, dueno | — | no | crea `dis_preparaciones` en falso |
| `despachar` | en_preparacion → despachado | bodeguero, encargado, dueno | `todo_preparado eq true` y `pago_contado_cubierto eq true` | no | `Inventario::consumirReserva` (salida física tipo `venta`, pedido P-3); outbox `pedido.despachado` |
| `entregar` | despachado → entregado | bodeguero, encargado, dueno (y en el futuro, el conductor vía R9) | — | no (pero exige receptor y comprobante en la Action, D12) | `dis_entregas`; outbox `pedido.entregado` (para R2: guía/factura) |
| `cancelar` | borrador, confirmado, en_preparacion → cancelado | vendedor (solo borrador propio), encargado, dueno | `sin_pagos eq true` | sí (D10) | `Inventario::liberar` si había reserva (idempotente, una sola vez); el documento emitido pasa a anulado por su propio camino (pedido P-4) |

- Payload calculado: `cupo_suficiente` (condición `contado`, o `deuda_cliente + total ≤ limite_credito`, D6),
  `cliente_habilitado` (no `bloqueado`), `todo_preparado`, `pago_contado_cubierto` (crédito, o `pagado ≥ total`, D11),
  `sin_pagos` (`Caja::pagado = 0`, D10).
- `deuda_cliente` = Σ (`total − pagado`) de sus pedidos en `confirmado..entregado` (D4), calculada con una consulta
  agregada (pedido P-5 para combinarla con el fiado de `clientes`).
- **Carrera de cupo**: dos confirmaciones del mismo cliente podrían pasar juntas. `confirmar` toma `lockForUpdate` sobre
  la fila del `Cliente` antes de calcular la deuda. Stock: lo serializa `inventario` (`lockForUpdate` en existencias).
  Orden de candados: cliente → existencias por `articulo_id` ascendente.
- «Despachado» reemplaza «En ruta» porque v1 no tiene rutas [D-4]; la etiqueta visible puede decir «En reparto».
- Motivo con mínimo 10 caracteres (crate), como las otras specs; importados más cortos se conservan.

### 4.6 Stock: reserva frente a salida
El MVP descuenta al confirmar y no mueve nada al despachar (§2.4-7). En el núcleo:
- `confirmar` → `Inventario::reservar(articulo, cantidad, ref=pedido)`: disponible = físico − reservado.
- `despachar` → `consumirReserva`: movimiento `venta` con signo negativo, costo unitario según costeo, y la reserva
  se apaga.
- `cancelar` antes de despachar → `liberar`. No hay cancelación después de despachar (D10).
- Costeo `ultimo` (PC §8.4, «taller y distribuidora»), que reproduce D17 (`product.cost = l.cost`) [V PC].
- Ajuste manual (D15): `inventario` tipo `ajuste` con motivo; negativo prohibido (`permitir_negativo=false`).
- Margen por línea: el costo se copia del artículo al crear la línea (como el MVP) **[SV si `LineaDocumento` admite
  costo]**: pedido P-6.

### 4.7 Cobranza
- Cobros con `caja.Cobro` contra el `Documento` del pedido; medios `Transferencia→transferencia`,
  `Efectivo→efectivo` (exige sesión de caja abierta, regla de PC), `Tarjeta→tarjeta_externa`. `credito_cliente`
  deshabilitado (el crédito de la distribuidora es el plazo del pedido, no el fiado del POS) [D-5].
- Admite cobro en `confirmado`, `en_preparacion`, `despachado`, `entregado` (D9); `pagado + monto ≤ total` (lo valida
  `caja`). Reembolso: solo encargado y dueño, con motivo y step-up MFA, y solo en pedidos cancelados… que por D10 no
  tienen pagos: en v1 **no hay reembolsos** salvo anulación de un cobro mal ingresado (PC Anexo B P10) [D-9].
- Vistas de cobranza (panel): por cliente, saldo total, saldo vencido (`vence_en < hoy`, D19) y cupo disponible; por
  pedido, total, pagado, saldo y vencimiento. Antigüedad 0–30 / 31–60 / > 60 días como columna calculada [D-10].
- Sin intereses ni recargos por mora (no-meta). La regla de César del 1-dic sobre mora (cobrar solo desde que vuelve)
  aplica a suscripciones de Hefesto, no a este módulo.

### 4.8 Despacho y punto de extensión de rutas (R9)
- v1: `despachar` y `entregar` por pedido desde el panel (lista «Listos para despacho»: en preparación con todo
  preparado). La hoja de despacho imprimible (pedidos del día por zona, con dirección y líneas) es una vista del panel.
- Interfaz para R9:

```php
interface PlanificadorDeDespacho {
    /** Recibe pedidos listos; devuelve una referencia externa por pedido o lanza. */
    public function planificar(array $pedidoIds, CarbonImmutable $fecha): array; // [pedidoId => despachoRef]
    public function estado(string $despachoRef): EstadoDeDespacho;              // entregado, fallido, en_curso
}
```

  - Implementación por omisión `DespachoManual` (no hace nada). R9 registra la suya.
  - Eventos que R9 consume: `pedido.listo_para_despacho`, `pedido.despachado`. R9 llama a la transición `entregar`
    con rol `sistema` y `dis_entregas.despacho_ref`.
  - Las rutas del MVP (`routes[]`) no tienen tabla en v1: el importador las deja como nota cifrada en cada pedido
    («Ruta <nombre> · vehículo <x>»), sin el nombre del conductor, y el informe las cuenta [D-11].

### 4.9 Panel privado (Filament + Livewire `->spa()`, tras VPN, MFA)
Recursos: Pedidos (lista por estado, cliente, fecha de entrega y zona; ficha con líneas, preparación, cobros, entrega,
notas e historial; acciones de la máquina), Clientes (pestaña «Condiciones comerciales» sobre el recurso de
`clientes`), Listas de precio, Artículos y Stock (de las piezas), Compras y Proveedores (de `inventario`), Cobranza
(página), Preparación del día (página para bodega, con casillas por línea de 44×44 porque se usa en tablet), Ajustes.
Shield en todo. Nota de pedido en PDF desde `documentos`.

### 4.10 Cara pública
**No hay en v1.** El MVP no la tenía. Un portal B2B (pedido en línea, saldo, documentos) queda para una spec aparte
sobre U7, en Inertia + React + TS con el kit de `hefesto-laravel-ui` y parada con César.

---

## 5. Contratos con piezas comunes

### 5.1 `comun` (PC §5) — bloquea F1
Tenant, `Dinero`, `Cantidad` (las cantidades del MVP son enteras: se guardan como milésimas ×1000), historial de
transiciones, reloj, `com_solicitudes` (confirmar, despachar, cobrar), `com_outbox` (`pedido.confirmado`,
`pedido.listo_para_despacho`, `pedido.despachado`, `pedido.entregado`, `pedido.cancelado`, sin PII: ulids y montos),
ARCOP compuesto.

### 5.2 `clientes` (PC §6) — bloquea F1
`Cliente` con `rut` validado (o nulo), `limite_credito`, `Contacto`; búsqueda exacta por RUT/correo/teléfono;
`PropagaSupresion`.

### 5.3 `articulos` (PC §8.1) — bloquea F1
`Articulo` (`sku` único, `unidad`, `precio`, `precio_incluye_iva=false`, `afecto_iva`, `costo`, `stock_minimo`,
`controla_stock=true`, `categoria`). El `color` del MVP (decorativo) no se porta.

### 5.4 `documentos` (PC §8.2) — bloquea F1
Tipo `pedido` registrado por el módulo; `CalculadoraDeTotales`; `emitir()` con numeración `PED-` sin huecos al
confirmar; PDF «Nota de pedido · No constituye documento tributario»; inmutabilidad; `Cobrable` implementado por
`Documento`; fijar `siguiente` al importar.

### 5.5 `caja` (PC §8.3 y Anexo B) — bloquea F2 (cobranza)
`Cobro` (`tipo abono`, `naturaleza ingreso`, medio, referencia, sesión si efectivo, idempotencia), anulación de cobro
(P10), cobros importados sin sesión (`origen=importado`). `Cobrable::admiteCobro` del `Documento` consulta la máquina
del pedido (la vertical declara los estados, PC §8.3).

### 5.6 `inventario` (PC §8.4) — bloquea F1
Bodega Principal, existencias con `lockForUpdate`, movimientos tipados, costeo `ultimo`, `Proveedor`, `Compra` con
recepción parcial (D16–D17), `Inventario::reservar/liberar`.

### 5.7 `importador` (PC §7) — bloquea F3
Fuentes, mapeadores comunes de `customers`, `inventory` (→ `Articulo`), `suppliers`, `movements`, `payments`;
`imp_origenes`, informe con cuadratura.

### 5.8 Pedidos a piezas comunes (lo que PC no ofrece hoy)

| # | Pieza | Pedido | Por qué |
|---|---|---|---|
| P-1 | `inventario` | Modelo de reserva definido: `reservado` por existencia, disponible = físico − reservado, idempotencia por `(ref, articulo)` (mismo PC-3 del taller) | PC nombra `reservar/liberar` sin modelo |
| P-2 | `inventario` | Reserva **multilínea atómica**: `reservarTodo([[articulo, cantidad]…], ref)` que falla entera con la lista de faltantes | D6: el MVP falla todo el pedido si falta una línea |
| P-3 | `inventario` | `consumirReserva(ref)`: convierte la reserva en movimiento `venta` sin doble descuento | Separar reserva de salida física (§4.6) |
| P-4 | `documentos` | Anular un documento emitido **sin cobros** por cambio de estado de la vertical (el pedido cancelado), sin exigir documento de anulación aparte, o confirmar que la anulación es un documento `anulacion` también para tipos no tributarios | PC dice «anular crea otro documento»; para una nota de pedido eso es ruido |
| P-5 | `clientes` | `ConsultaDeDeuda` extensible: las verticales aportan su deuda (distribuidora: saldos de pedidos a crédito) para que el cupo `limite_credito` sea uno solo para fiado y crédito comercial; con `lockForUpdate` sobre el cliente | Hoy `limite_credito` solo mira `cli_movimientos_cuenta` |
| P-6 | `documentos` | Costo unitario copiado en `LineaDocumento` (no se imprime) | Margen por pedido (el MVP copia `cost`) |
| P-7 | `articulos` / `documentos` | Hook de precio: `ResuelvePrecio` registrable que `documentos` llame al agregar una línea (distribuidora registra el de listas) | Evitar que la vertical arme líneas a mano |
| P-8 | `importador` | Fuente `FilaD1Sites` (`distribuidora(owner, data, revision)`) — mismo pedido de reservas y mantenciones | Dos variantes del MVP |
| P-9 | `comun` / `clientes` | `AportaDatosDelTitular` y `EvaluaSupresion` por vertical (mismo P-3 de reservas) | Exportar pedidos/deuda y vetar supresión con saldo |
| P-10 | `caja` | Permitir declarar medios permitidos por tipo de documento (`Cobrable::mediosPermitidos`, Anexo B P3) — se usa para quitar `credito_cliente` | D-5 |

---

## 6. Permisos, roles y tenant

Roles: Dueño, Encargado, Vendedor (U2) y un rol nuevo **`bodeguero`** [D-12].

| Permiso (`distribuidora.`) | Dueño | Encargado | Vendedor | Bodeguero |
|---|---|---|---|---|
| ver pedidos | ✓ | ✓ | su cartera (`vendedor_id`) [D-6] | en `confirmado..entregado`, sin precios ni cobros |
| crear / confirmar pedido | ✓ | ✓ | su cartera | — |
| cancelar | ✓ | ✓ | solo borrador propio | — |
| preparar, marcar líneas, despachar, entregar | ✓ | ✓ | — | ✓ |
| registrar cobro | ✓ | ✓ | su cartera | — |
| anular cobro (step-up MFA) | ✓ | ✓ | — | — |
| ver cobranza (deuda, vencidos, antigüedad) | ✓ | ✓ | su cartera: saldo y cupo disponible | — |
| listas de precio y precios especiales | ✓ | ✓ | ver la del cliente al vender | — |
| condiciones del cliente (cupo, plazo, bloqueo) | ✓ | ✓ | — | — |
| ver costos y margen | ✓ | ✓ | — | — |
| compras, recepción, ajustes de stock | ✓ | ✓ | — | recepción y ajustes |
| ajustes, exportar/suprimir (ARCOP) | ✓ | — | — | — |

- Si un tenant no usa carteras (todos los `vendedor_id` nulos), el vendedor ve todos los clientes: `config
  ('distribuidora.carteras')` por omisión `false` [D-6].
- Policy por consulta (`whereIn vendedor_id`), no solo en la vista.
- Tenant: isla = un tenant (`TenantFijo`); `tenant_id` en toda `dis_*`; RLS en Postgres como defensa adicional; el
  tenant nunca sale de la petición.

---

## 7. Seguridad

| Vector | Control (requisito del plan) |
|---|---|
| **IDOR de pedidos** | Rutas por ulid; `TenantScope` + policy por cartera y rol. `PED-n` nunca es clave de ruta. Tests: vendedor A pide pedido de la cartera B → 404; bodeguero pide la ficha con cobros → 403 sobre la sección |
| **IDOR de precios** | Los precios especiales de una lista solo se leen al resolver el precio de un cliente que el usuario puede ver; no hay endpoint «precios de la lista X» para vendedor. El PDF de la nota de pedido se sirve por policy del pedido |
| **Manipulación de precio** | Data class de entrada del pedido: `cliente`, `fecha_entrega`, `direccion?`, `lineas[{articulo, cantidad}]`, `notas?`, `clave_idempotencia`. Sin precio, descuento ni total |
| **Asignación masiva** | `$fillable` cerrados; nunca `request()->all()` |
| **Carreras** | Cupo con candado sobre el cliente; stock con candado de `inventario`; número con `doc_secuencias`; idempotencia en confirmar, despachar y cobrar |
| **Inyección** | Eloquent con bindings; búsqueda de cliente exacta por hash; filtros por enum/ulid validados; CSV de cobranza con prefijo `'` en celdas que empiezan con `= + - @` |
| **CSRF** | Filament/Livewire con token; ninguna mutación por GET |
| **PDF** | dompdf sin remotos ni PHP embebido (pedido PC-7 del taller) |
| **Subida de archivos** | v1 no sube archivos (la entrega guarda receptor y número de comprobante, como el MVP). Foto del vale firmado: fuera de v1; si se agrega, por la pieza `archivos` (pedido P-5 de mantenciones) |
| **SSRF** | Sin salidas HTTP; R9 tendrá su host fijo |
| **Logs y avisos** | Sin PII ni montos de deuda por cliente en logs; el aviso U1 «saldo vencido» lleva el ulid del cliente, no nombre ni monto |
| **Exposición** | Panel solo por VPN con MFA; sin superficie pública en v1 |

---

## 8. Ley 21.719

### 8.1 Inventario y base de licitud

| Dato | Titular | Dónde | Base | Cifrado |
|---|---|---|---|---|
| Razón social, RUT, dirección | cliente (muchos almacenes son persona natural con giro: su RUT es PII) | `cli_clientes` | ejecución de contrato | pieza |
| Contacto (nombre, correo, teléfono) | persona de contacto | `cli_contactos` | interés legítimo B2B | pieza |
| Dirección de despacho | cliente | `dis_condiciones_cliente`, `dis_pedidos` | contrato | `CifradoCast` |
| Cupo, plazo, lista de precio | cliente | `cli_clientes`, `dis_condiciones_cliente` | contrato (condiciones comerciales pactadas) | no (no es PII directa; se vincula por id) |
| **Deuda**: pedidos, saldos, vencimientos, cobros | cliente | `doc_documentos`, `caja` | contrato + obligación legal (respaldo contable) | montos no cifrados (se agregan en consultas); identificación vía `cliente_id` |
| Receptor de la entrega | tercero | `dis_entregas` | interés legítimo (prueba de entrega) | `CifradoCast` |
| Notas, motivos | cliente / staff | `dis_notas`, `dis_pedidos` | contrato | `CifradoCast` |
| Proveedor (RUT, contacto) | proveedor persona natural o su contacto | `inventario` | contrato | pieza |

### 8.2 Deuda: qué se guarda y quién la ve
- Se guarda solo lo necesario para cobrar: por pedido, total, pagado, saldo, fecha de vencimiento y cobros (monto,
  medio, referencia, fecha). No se guarda historial crediticio externo, puntaje ni motivo de mora.
- La ven: dueño y encargado completa; vendedor solo saldo, cupo disponible y vencidos de su cartera; bodeguero nada.
- No sale del sistema: ni boletines comerciales, ni servicios externos, ni avisos con monto. Comunicar deudas a
  terceros está fuera de alcance (y regulado aparte) [D-13].
- La exportación al titular la incluye completa (es su dato).

### 8.3 Minimización
RUT opcional salvo que el negocio lo exija para facturar (R2); `zona` y `color` no son PII; listas paginadas; sin el
GET de todo el estado; el conductor no se registra en v1.

### 8.4 Exportación y supresión
- Exportación (P-9): condiciones comerciales, pedidos (número, fechas, líneas, totales, estado), cobros, entregas
  (receptor descifrado) y notas.
- Supresión: **veto** si tiene pedidos no finales o saldo pendiente («El cliente tiene saldo pendiente o pedidos en
  curso») [D-14]. Sin veto: dirección de despacho, receptor, notas y motivos → nulos; pedidos y cobros se conservan
  con la instantánea seudonimizada del documento (PC §6, D2) por el plazo contable.

### 8.5 Conservación (comando `distribuidora:retencion`, diario)

| Dato | Plazo | Acción |
|---|---|---|
| Pedidos entregados o cancelados, cobros | 6 años desde el cierre del ejercicio (respaldo contable/tributario habitual en Chile **[SV]**, el mismo de `caja`) | seudonimizar textos al cumplir 24 meses; borrar lo no contable al final del plazo |
| Receptor de entrega | 24 meses | nulo |
| Borradores sin confirmar | 90 días | borrar el documento borrador |
| Condiciones de un cliente inactivo | mientras exista el cliente | — |

### 8.6 Servicios externos y registro
- v1 no envía nada fuera de la isla. Cuando exista R2, el envío al emisor DTE de RUT y razón social es necesario y se
  declara como encargado; cuando exista R9, el courier recibe dirección y nombre de quien recibe, **no** montos ni
  deuda (seudónimo de pedido, no `PED-n`) [D-15].
- Finalidad declarada: «Vender a clientes mayoristas con condiciones comerciales pactadas, preparar y entregar pedidos,
  y cobrar». Criterio de F3: registro de tratamiento sin `FALTA` para `dis_*`.

---

## 9. Accesibilidad y rendimiento

### 9.1 WCAG 2.2 AA (panel)
- Estados del pedido con texto, no solo color (el MVP usa insignias con texto, se mantiene).
- Página «Preparación del día» pensada para tablet en bodega: casillas por línea de **44×44**, grupo por pedido con
  `fieldset`/`legend` («Pedido PED-2058 · 3 líneas»), progreso anunciado con `aria-live` («2 de 3 preparadas»).
- Formulario de pedido: selector de artículo con búsqueda accesible (combobox de Filament), cantidad con `label` y
  error en texto; el precio y el total se muestran tras la respuesta del servidor (`aria-live`), nunca calculados en el
  navegador.
- Modales de confirmar/cancelar atrapan foco y cierran con `Esc`; foco visible no tapado; `prefers-reduced-motion`.
- Contraste en claro y oscuro; tabla de cobranza con encabezados asociados y montos alineados con texto («vencido» en
  palabra, no solo en rojo).
- Uso sin conexión: el MVP no lo tenía y v1 tampoco (panel interno, no hay terreno sin R9) [D-16].
- Verificación: `revisor-a11y` y capturas de escritorio y tablet, claro y oscuro, con los cuatro estados interactivos.

### 9.2 Rendimiento
- INP < 200 ms en el formulario de pedido: agregar línea pide el precio al servidor con debounce y sin re-render de toda
  la página (componente Livewire aislado por línea o acción única de recálculo).
- Cobranza: deuda por cliente con una consulta agregada por índice `(tenant_id, cliente_id, estado)`; nada de N+1 en
  la lista (eager loading de cliente y condiciones).
- Lista de pedidos paginada (25); conteos por estado con una consulta `GROUP BY`.
- Confirmar un pedido de 100 líneas: un solo `SELECT … FOR UPDATE` por lote de existencias, no 100 viajes.

---

## 10. Importación y semilla demo

### 10.1 Mapeador `hefesto-distribuidora` v1
Fuentes: `FilaSupabase`, `ArchivoDeRespaldo`, `FilaD1Sites` (P-8). Antes, las validaciones de `validateTransfer`
(D21) más: `Number.isSafeInteger` en montos de pagos y `Σ pagos ≤ total` por pedido.

| Origen | Destino | Detalle |
|---|---|---|
| `settings` | emisor de `documentos`; `discounts` → `pct` de las listas «Estándar», «Mayorista», «Preferente» | |
| `customers[]` | `Cliente` (`tipo=empresa`; `rut` validado con `Rut::validateStrict`; inválido → rechazo, o prospecto con `--rut-invalido=prospecto`, PC Anexo B P6; vacío → nulo), `Contacto` (`contact`, `email`, `phone`), `limite_credito=creditLimit` + `dis_condiciones_cliente` (`lista=tier`, `condicion`, `dias`, `zona`) | |
| `inventory[]` | `Articulo` (`sku, nombre, unidad, categoria, precio` neto, `costo`, `stock_minimo=min`, `afecto=true`) + existencia inicial por movimiento `conteo` con motivo «Importado» | `color` se descarta |
| `suppliers[]` | `inventario.Proveedor` | |
| `orders[]` | `Documento` `pedido` + `dis_pedidos`; estado `Borrador→borrador` (sin número), resto emitidos con `numero_origen=id` y número `PED-<id>`; `En ruta→despachado`; líneas con **precio y costo del JSON** (no se recalcula); reservas según estado: `confirmado`/`en_preparacion` → reserva activa; `despachado`/`entregado` → reserva consumida; `picked` → `dis_preparaciones`; entrega → `dis_entregas` | stock: ver abajo |
| `payments[]` | `caja.Cobro` `origen=importado`, sin sesión | |
| `purchases[]` | `inventario.Compra` con líneas, `recibido` y recepciones | |
| `movements[]` | **no** se reproducen como movimientos (el stock ya los refleja); se guardan en el informe como conteo y en `activity_log` `importado` sin actor | |
| `routes[]` | nota cifrada en cada pedido sin nombre del conductor (§4.8) | |
| `history[]` | `com_transiciones` `actor_rol='importado'` | |
| `audit[]` | `activity_log` sin `detail` ni `actor` | |

- **Stock**: en el MVP, `stock` ya tiene descontado lo reservado por pedidos confirmados (§2.4-7). El físico a
  importar = `stock` + Σ cantidades de pedidos en `Confirmado`/`Preparación`; luego se crean sus reservas. Así el
  disponible queda igual al del MVP (test de paridad).
- Cuadratura: Σ totales de pedidos (con el cálculo del MVP) = Σ totales emitidos, al peso; Σ pagos; Σ stock disponible
  por SKU; conteos por colección. Si el IVA de PC difiere del `round(neto×1,19)` en algún pedido, la corrida falla y lo
  lista (no debería, todo es afecto).
- Segunda corrida: 0 creados. `doc_secuencias(pedido).siguiente = max(id) + 1`.
- Fixture: `distribuidora-odoo/seed/distribuidora.state.json` tiene el mismo formato [V: `hefesto-distribuidora`,
  `schemaVersion` 1; 4 clientes, 8 productos, 1 proveedor, 5 pedidos, 1 ruta].

### 10.2 Semilla demo (`distribuidora:demo`)
Forma de `seed()`: 3 listas, 4 clientes (dos a crédito con cupo, uno contado, uno mayorista), 8 artículos (dos bajo el
mínimo), 1 proveedor, 5 pedidos en estados distintos (uno entregado y pagado). Nombres con Faker `ChileProvider`, RUT
generados válidos y marcados demo, correos `@demo.invalid`, teléfonos nulos; sin el correo ni el teléfono comercial del
seed del MVP. Se niega a correr en `production` salvo `--forzar-demo` sobre tenant demo.

---

## 11. Fases de entrega

Cada fase: plan sellado `.superpowers/minimax/distribuidora-<fase>/plan.md`, TDD, PHPStan nivel 8,
`vendor/bin/pest tests/Generador/Modulos/Distribuidora`, `verificar.sh`, `red-team-fuzzer` y
`universal-pattern-detector --with-semgrep`. Dinero y concurrencia en MariaDB y Postgres.

| Fase | Contenido | Depende de | Criterio de aceptación verificable |
|---|---|---|---|
| **F0** | `comun`, `clientes`, `articulos`, `documentos`, `caja`, `inventario` en develop; P-1, P-2, P-3, P-5 resueltos | PC 1–6 | Checklist con commits; si falta, F1 no se sella |
| **F1** Dominio | Migraciones `dis_*`, `pedido.machine.json`, listas y `PrecioPara`, Actions (`CrearPedido`, `ConfirmarPedido`, `IniciarPreparacion`, `MarcarLinea`, `DespacharPedido`, `EntregarPedido`, `CancelarPedido`, `AgregarNota`), policies, outbox, `PlanificadorDeDespacho` + `DespachoManual` | F0 | D1–D21 (salvo D11-ruta y D12-ruta, que pasan a por pedido) como tests Pest con valores del seed: precio Mayorista de AB-001 con 8 %; precio enviado ignorado; cupo excedido no cambia nada (estado idéntico antes/después); stock insuficiente falla todo; cancelar confirmado restituye una sola vez; cancelar con pago falla; despachar sin preparar o contado impago falla; pago > saldo falla; recepción 2 de 4 → parcial, luego 3 falla; costo pasa a último. **Concurrencia**: 10 confirmaciones del mismo cliente que juntas exceden el cupo → solo las que caben; 10 pedidos por el último stock → exactamente las que alcanzan, sin negativo; números `PED-n` consecutivos sin repetir. IDOR entre carteras → 404; sin tenant → 0 filas |
| **F2** Panel y cobranza | Recursos Filament, preparación del día, cobranza, Shield, rol `bodeguero`, carteras | F1, `caja` | Tests Livewire por rol (bodeguero no ve precios ni cobros; vendedor solo su cartera); cobro en efectivo sin sesión → error de `caja`; anular cobro pide step-up; CSV con celda `=1+1` sale con `'`; capturas escritorio/tablet claro/oscuro; `revisor-a11y` sin hallazgos AA; sin PII ni montos por cliente en `activity_log` |
| **F3** Datos | Mapeador, `distribuidora:demo`, ARCOP (P-9), `PropagaSupresion`, `distribuidora:retencion`, registro de tratamiento | F1, `importador` | Seed del MVP y del `-odoo` importados: conteos exactos, totales y pagos cuadrados al peso, disponible por SKU igual al MVP; 2.ª corrida 0 creados; RUT inválido rechazado sin mostrar el valor; export trae pedidos y deuda; supresión con saldo → veto; retención con `travelTo` |
| **F4** (después) | Rutas con R9; portal B2B (U7) con parada con César; guía/factura con R2 | R9, U7, R2 | spec aparte |

---

## 12. Riesgos abiertos

- **R1** Dependencia total de PC y de cuatro pedidos a `inventario`/`clientes` (P-1, P-2, P-3, P-5).
- **R2** Cupo único (P-5): si `clientes` no lo acepta, un cliente con fiado en POS y crédito en distribuidora tendría
  dos cupos independientes.
- **R3** Sin rutas en v1, la operación de despacho pierde el agrupamiento que el MVP sí tenía: retroceso visible para
  quien ya lo usa. Mitigación: hoja de despacho por zona.
- **R4** Sin documento tributario: la distribuidora sigue obligada a emitir factura o guía. Hasta R2, decirlo en
  pantalla y en la venta.
- **R5** Efectivo con sesión de caja: el cobro contra entrega en terreno no tiene caja abierta; v1 lo registra quien
  rinde en oficina.
- **R6** Datos de deuda: aunque no salen del sistema, son sensibles comercialmente; un error de policy expone la
  cartera completa. Tests por rol obligatorios.
- **R7** Redondeo del precio con descuento: el MVP usa `Math.round` (half-up en positivos) sobre flotante; el núcleo
  usa milésimas enteras. Pueden diferir en ±1 peso en casos límite **[SV]**: el test de paridad con el seed lo decide.

## 12-bis. Decisiones tomadas sin consultar (César puede revertirlas)

1. **D-1** Islas de distribuidora con `db: postgres`.
2. **D-2** Encendido por el derecho `modulo.distribuidora`, con respaldo `distribuidora.habilitado`.
3. **D-3** Listas de precio en tabla (no tres niveles fijos), con descuento global y **precio especial por artículo**
   opcional que manda sobre el descuento; se crean las tres del MVP al instalar.
4. **D-4** El estado «En ruta» pasa a `despachado`, y el despacho es por pedido hasta R9.
5. **D-5** La distribuidora no acepta `credito_cliente` (fiado) como medio de pago.
6. **D-6** Carteras de vendedor (`vendedor_id`) opcionales, apagadas por omisión.
7. **D-7** Coordinación puede bloquear a un cliente para nuevos pedidos (nuevo).
8. **D-8** La fecha de entrega no puede estar en el pasado al crear (el MVP lo permitía); el importador lo omite.
9. **D-9** Sin reembolsos en v1 (un pedido con pagos no se cancela); solo anulación de cobro mal ingresado.
10. **D-10** Cobranza con columna de antigüedad (0–30, 31–60, > 60 días), sin intereses.
11. **D-11** Las rutas del MVP se importan como nota cifrada por pedido, sin nombre del conductor.
12. **D-12** Rol nuevo `bodeguero` (prepara, despacha, entrega, recibe compras, ajusta stock; no ve precios ni cobros).
13. **D-13** Los datos de deuda no se comunican a terceros ni viajan en avisos.
14. **D-14** No se suprime un cliente con saldo o pedidos en curso.
15. **D-15** Con R9, el courier recibe un seudónimo de pedido, dirección y receptor, nunca montos.
16. **D-16** Sin uso offline (el MVP tampoco; no hay terreno en v1).
17. **D-17** El pedido es un `Documento` que se emite (y numera) al confirmar; los borradores no tienen número. Los
    importados conservan su número del MVP.
18. **D-18** El stock importado se reconstruye como físico = disponible del MVP + reservado de pedidos abiertos.
19. **D-19** Motivo de cancelación con mínimo de 10 caracteres (crate).

## 13. Sin verificar
- Que `LineaDocumento` acepte costo (P-6) y que `documentos` permita anular sin documento aparte (P-4).
- Plazo legal exacto de conservación de respaldos contables (6 años citado como habitual).
- Paridad de redondeo del precio con descuento entre `Math.round` y milésimas enteras.
- Que el móvil del `settings` del seed sea real y que los `+56 9 5555 02xx` no existan; si la demo de Sites sigue viva.
- `presets/esquema.json` de develop (cito la spec de reservas).
- Throttle de login compartido detrás de Traefik: deducido del código, no probado.
- Firmas finales de `inventario`, `caja`, `documentos` y ARCOP: PC es borrador.
- No ejecuté suites, builds ni Docker; no hice `git fetch`.
