# Insumo para la spec: portar hefesto-pos como módulo del núcleo Laravel

Fecha: 2026-12-01. Fuente canónica: `~/Dev/personal/hefesto-pos` (HEAD `0766f32`). Solo lectura; nada se ejecutó.
Convención de citas: `pos.ts:N` = `lib/pos.ts`, `adv:N` = `lib/advanced.ts`, `ops:N` = `components/operations.tsx`,
`page:N` = `app/page.tsx`, `route:N` = `app/api/pos/route.ts`. Casi todo el código está minificado en pocas líneas
largas; una cita apunta a la línea que contiene la rama, no a una expresión aislada.

## 0. Hallazgos que cambian el planteamiento (leer primero)

1. **El estado NO está en `hefesto_<x>_states.state jsonb`.** Es `pos_stores(id text PK, version int, payload text)`
   (`db/schema.ts:3-7`, `drizzle/0000_little_ogun.sql`), una sola fila `id='main'` (`route:42`), el JSON va como `text`.
   Ese nombre no existe en el repo ni en `hefesto-scaffold` (grep de `_states` y `schemaVersion`: 0 resultados).
2. **El estado JSON no tiene `format` ni `schemaVersion`.** Solo existe `upgrade()` (`adv:2`), que rellena colecciones
   faltantes (`suppliers, purchases, returns, held, purchasePayments`). Los únicos `format` son: el respaldo descargable
   `{format:'hefesto-pos',version:2,exportedAt,state}` (`page:60`) y el borrador de pestaña `{format:1,...}` (`recovery.ts:9,17`).
   El importador debe aceptar el estado crudo y el sobre de respaldo.
3. **No existen roles ni usuarios.** Un único Bearer token compartido (`middleware.ts`, `POS_BEARER_TOKEN`); la UI
   muestra un avatar fijo «CB» (`page:51`). `settings` dice «Pendientes: roles de empleados» (`page:64`).
4. **No hay IVA, DTE ni boleta.** Precios finales, sin desglose (`GUIA-HEFESTO-ODOO.md:15`, `page:64`). Comprobante
   «interno · No tributario» (`page:61`, bloque receipt).
5. **`hefesto-chile` no está en el árbol local** (`vendor/hefesto/` solo trae `laravel-candados, laravel-shared, laravel-ui`;
   búsqueda en `~/Dev/personal`: nada). El mapa de la sección 9 usa lo que dijo la tarea sobre ese paquete, sin verificarlo.
6. Documentación obsoleta: README y la guía hablan de Cloudflare D1/Vinext; el código real es Next 16 + Postgres + Drizzle.

## 1. Entidades y campos

Todas viven dentro del agregado `State` (`pos.ts:170`). IDs: `crypto.randomUUID()` (`uid`, `pos.ts:171`), salvo seed
(`hefesto_product_N`, `hefesto_customer_1`). Montos: CLP enteros (`amount()`, `pos.ts:174`). Cantidades: hasta 3 decimales.
PII: S/N según el campo.

| Entidad (colección) | Campo: tipo (req.) [PII] |
|---|---|
| **Product** `products` (`pos.ts:2`) | id: str; name: str ≤150 (req); sku: str ≤60 (req, único); barcode: str ≤60 (opcional, único si no vacío); category: str ≤60 (def. «Otros»); price: int >0 (req); cost: int ≥0; stock: decimal(3) ≥0, **solo cambia por movimientos** (`pos.ts:191`: `stock:old?.stock\|\|0`); min: int ≥0; unit: `'un'\|'kg'`; active: bool (archivado = false). PII: no |
| **Customer** `customers` (`pos.ts:3`) | id; name ≤150 (req) [S]; email ≤150 [S]; rut ≤30, texto libre sin validar en el POS [S]; limit: int ≥0 (tope de fiado) [S, dato financiero] |
| **Supplier** `suppliers` (`pos.ts:127-134`) | id; name ≤150 (req); rut ≤30; email ≤150; phone ≤40; contact ≤150. Personas naturales posibles → PII [S] (nombre, rut, email, phone, contact) |
| **Sale** `sales` (`pos.ts:25-42`) | id; requestId (idempotencia, único lógico); number: int correlativo = `sales.length+1`; date ISO; session: FK sesión; lines[]; subtotal; discount; total; tenders[]; received; change; method: `cash\|card\|transfer\|credit\|mixed`; customer: FK\|null [vinculo a PII]; void: bool; voidAt?; voidReason? |
| **SaleLine** | product FK; name y price y cost (**congelados al vender**); qty decimal(3); subtotal=`Math.round(qty*price)` |
| **SaleTender** | method: `cash\|card\|transfer\|credit`; amount int |
| **Movement** `movements` (`pos.ts:44-53`) | id; date; product FK; qty firmada decimal; reason: str ≤200; reference: id de venta/compra/devolución o `'manual'`/`'count'`; previous?; counted? (solo conteo) |
| **Session** `sessions` (`pos.ts:62-81`) | id; opened; closed?; opening int ≥0; expected?; counted?; difference?; adjustments[]. Abierta = sin `closed` |
| **CashAdjustment** | id; date; amount int (negativo = salida); reason ≤200 (req.) |
| **Payment** (abono de fiado) `payments` (`pos.ts:83-90`) | id; date; customer FK; amount int>0; session FK; method fijo `'cash'` |
| **Return** `returns` (`pos.ts:99-111`) | id; number=`returns.length+1`; date; sale FK; session FK; customer FK\|null (copiado de la venta); reason ≤150; method `cash\|card\|transfer\|credit`; disposition `restock\|damaged`; lines[] (product,name,qty,cost,total); total |
| **Purchase** `purchases` (`pos.ts:121-131`) | id; number=`purchases.length+1`; date; supplier FK; reference ≤150 (req., única por proveedor entre no canceladas); lines[]; total; status `draft\|received\|cancelled`; receivedAt? |
| **PurchaseLine** | product FK; name; qty decimal(3)>0; cost int ≥0; total=`Math.round(qty*cost)` |
| **PurchasePayment** `purchasePayments` (`pos.ts:132-139`) | id; date; supplier FK; amount int>0; reference ≤150 (req.); method fijo `'transfer'` |
| **HeldSale** `held` (`pos.ts:143-151`) | id; date; name ≤150 (req.); lines[{id,qty}]; customer: FK\|''; discount int≥0. Máx. 50 |
| **AuditEntry** `audit` (`pos.ts:153-160`) | id; date; action (enum de 21 valores, incluye `odoo_sync_pending`, `odoo_sync`); detail: str libre (contiene nombres de producto/proveedor/cliente → PII potencial) |
| **Settings** | name ≤100 (req.); currency fijo `'CLP'` |
| **processed** | `string[]` de requestId ya aplicados. **Crece sin límite** (nunca se poda) |

Derivados (no se guardan): saldo de cliente, saldo de proveedor, efectivo esperado, neto de venta, reembolsado.

## 2. Reglas de negocio (fórmulas exactas)

**Operación única `act(state, action)`** (`pos.ts:183`): clona el estado (`structuredClone`), `upgrade`, exige
`requestId` string de largo >5; **si ya está en `processed` devuelve el estado sin cambios** (idempotente); delega
primero a `advanced()` (`pos.ts:184`); al final `audit.push` + `processed.push` (`pos.ts:194`). Atómica: si algo lanza,
el original no se toca (`Object.assign(original,s)` solo al final).

**Redondeo y cantidades**
- Línea: `subtotal: Math.round(q*p.price)` (`pos.ts:188`). Test: 0,125 × 1590 = 198,75 → 199 (`tests/pos.test.mjs:23`).
- Cantidad válida: `Number.isFinite(q)&&q>0&&q<=99999&&Math.abs(q*1000-Math.round(q*1000))<0.00001` (`pos.ts:188`; `quantity()` en `adv:13`).
- Stock tras mover: `Math.round((p.stock-l.qty)*1000)/1000` (3 decimales).
- Importes: `Number.isSafeInteger(n)&&(zero?n>=0:n>0)`, «Importe inválido: utiliza pesos enteros» (`pos.ts:174`).

**Venta** (`pos.ts:188`)
- `subtotal = Σ line.subtotal`; `discount = amount(a.discount||0,true)`; `check(discount<=subtotal)`; **`total = subtotal - discount`**; `total>0`.
- Descuento: un único monto global en pesos (no porcentaje, no por línea).
- Caja abierta obligatoria («Abre la caja antes de vender»). Producto debe existir y estar `active`. Stock suficiente por línea
  (`p.stock>=q`); líneas duplicadas rechazadas.
- `method='cash'`: `received=amount(a.received,true)`, `received>=total` («Pago insuficiente»), `change=received-total`.
  Otros métodos: `received=total`, `change=0`.
- `mixed`: `tenders` de `cash|card|transfer` (sin `credit`), métodos sin repetir, `Σ amount === total` exacto, sin vuelto.
- `credit`: cliente obligatorio; **`balance(s,c.id)+total<=c.limit`** («Se excede el límite de crédito»).
- `number=s.sales.length+1`. Si trae `holdId`, esa venta en espera debe existir y se elimina.
- Efectos: stock − qty y un `Movement` «Venta» por línea. Precio y costo se congelan en la línea.
- IVA: **no existe**. El precio es final.

**Anulación (`void`)** (`pos.ts:189`)
- Solo ventas no anuladas, **sin devoluciones**, **de la caja abierta actual** (`sale.session===session.id`), con motivo.
- Una venta a crédito no se anula si el cliente tiene **cualquier** abono (`payments.some(x=>x.customer===sale.customer)`),
  aunque el abono sea de otra venta: «requiere conciliación manual».
- Efecto: `void=true`, `voidAt`, `voidReason`; stock + qty; `Movement` «Anulación». No hay registro de reembolso: la
  UI dice que si el pago fue externo se devuelve por ese medio (`page:61`).

**Caja** (`pos.ts:185-187,175-176`)
- `open`: solo si no hay otra abierta; `opening ≥ 0`. Una sola caja a la vez (no hay multicaja).
- `cash`: `direction in|out`, `amount>0`, motivo obligatorio; se guarda con signo (`out` → negativo).
- **Efectivo esperado** (`pos.ts:176`), literal:
  `c.opening + Σ(ventas no anuladas de la sesión: tenders con method==='cash'.amount) − Σ(returns de la sesión con method==='cash'.total) + Σ(payments de la sesión.amount) + Σ(adjustments.amount)`
- `close`: `expected=expected(s,session)`; `counted=amount(a.counted,true)`; **`difference = counted − expected`** (negativo = faltante);
  `closed=now`. Test: esperado 9500, contado 9400 → −100 (`tests/pos.test.mjs:19`). Un cierre guarda `expected` congelado;
  devoluciones posteriores no lo alteran (cuentan en la sesión donde se registran).
- Compras y pagos a proveedores **no** mueven la caja (`GUIA:19`).

**Stock** (`pos.ts:190`, `adv:20`)
- Movimiento manual: `qty≠0`, 3 decimales, `p.stock+q>=0`, motivo obligatorio (≤200). Referencia `'manual'`.
- Conteo físico `stocktake`: `delta=Math.round((n-p.stock)*1000)/1000`; guarda `previous`, `counted`; **fija `p.stock=n`**;
  requiere referencia/motivo; `0<=n<=99999`.
- Stock bajo = `active && stock<=min`. Sugerido de reposición CSV: `Math.max(0,p.min*2-p.stock)` (`page:57`). Valor inventario = `Σ stock*cost`.

**Fiado** (`pos.ts:175,193`, `adv:5`)
- `balance(cliente) = Σ netSale(ventas credit no anuladas del cliente) − Σ payments(cliente).amount`
  con `netSale = void ? 0 : total − refunded(sale)` y `refunded = Σ returns.total de esa venta`.
- Abono (`payment`): caja abierta; cliente existe; `n=amount(a.amount)`; **`n<=balance`** («El abono supera la deuda»); siempre efectivo y entra a la caja.
- Los abonos no se imputan a una venta concreta (saldo agregado por cliente).

**Compras y proveedores** (`adv:21-24`)
- Orden `purchase`: proveedor válido; referencia obligatoria; **referencia única por proveedor entre no canceladas**
  («El documento ya está registrado»); ≥1 línea; sin productos duplicados; `qty` 3 decimales, `cost` entero ≥0 (acepta costo 0);
  **acepta productos inactivos** (a diferencia de la venta). Nace `draft`, sin efectos.
- Recepción (`receivePurchase`, solo `draft`, completa y única): por línea
  `stock' = prod.stock + l.qty; prod.cost = Math.round((prod.stock*prod.cost + l.qty*l.cost)/stock'); prod.stock = Math.round(stock'*1000)/1000`
  (costo promedio ponderado; ojo: usa el stock **previo**), `Movement` «Recepción compra #N». `status='received'`, `receivedAt`.
- Cancelación: solo `draft`. No hay recepción parcial ni devolución a proveedor.
- **`supplierBalance = Σ total(compras received del proveedor) − Σ purchasePayments.amount`** (`adv:6`).
- `supplierPayment`: `0<n<=supplierBalance`, referencia bancaria obligatoria, método fijo transferencia; no toca caja.

**Devoluciones (`return`)** (`adv:10,27`)
- Caja abierta (puede ser otra distinta a la de la venta); venta existente y no anulada; motivo; ≥1 línea; método ∈ `cash|card|transfer|credit`.
- Cantidad: `Math.round((qty+prev)*1000)<=Math.round(l.qty*1000)` donde `prev` = ya devuelto de esa línea.
- **Prorrateo del descuento** (`lineRefund`, `adv:10`), literal:
  `budget = Math.round(after*sale.total/sale.subtotal) − Math.round(before*sale.total/sale.subtotal)` (acumulados por posición de línea);
  `return Math.round(budget*qty/l.qty)`. El total de la devolución de una línea = `lineRefund(qty+prev) − lineRefund(prev)`, de modo que devolver todo suma exactamente `sale.total`.
- `total>0`. **Tope por medio:** `total <= (Σ tenders de ese método) − (Σ devoluciones previas por ese método)`.
- Si `method==='credit'`: `total <= deuda neta del cliente` (si ya abonó, «requiere conciliación»). `credit` solo es posible para ventas credit (único tender credit).
- `disposition`: `restock` (def.) suma stock y mueve `+qty`; `damaged` no repone, `Movement` con `qty:0` y la cantidad física en el texto del motivo.
- Una devolución en efectivo resta del esperado de **su** sesión (`pos.ts:176`).

**Reportes** (`ops:15,25`)
- Filtro por día calendario de `America/Santiago` (`day()`: `Intl.DateTimeFormat('en-CA',{timeZone:'America/Santiago'})`, `ops:8`).
- `gross = Σ total (ventas no anuladas en rango)`; `refund = Σ returns.total en rango`; **`revenue = gross − refund`**.
- **`cost = Σ(qty*cost de líneas vendidas) − Σ(qty*cost de líneas devueltas con disposition≠'damaged')`**; **margen = revenue − cost**.
- Ticket promedio = `gross / sales.length` (venta original). Ingresos por medio: `Σ tenders del método − Σ returns del método`.
- Serie de 7 días: base `T12:00:00-03:00` fija (mediodía evita el cambio de hora) y valor = ventas − devoluciones de la fecha.
- Dashboard: ventas netas `Σ netSale`, por cobrar `Σ balance`, inventario al costo, stock bajo (`page:50`).
- CSV: escapa fórmulas con `^[=+@\-]` → prefijo `'` y BOM UTF-8 (`page:13`).

## 3. Transiciones de estado

| Entidad | Estados y transiciones |
|---|---|
| Session | `abierta` →(`close`)→ `cerrada` (terminal). Solo una abierta. Al abrir otra: error |
| Sale | `completada` →(`void`)→ `anulada` (terminal). Derivado: `devolución parcial` (`net<total`), `devuelta` (`net==0`) (`page:58`). Anular exige sin devoluciones + misma caja abierta |
| Purchase | `draft` →(`receivePurchase`)→ `received`; `draft` →(`cancelPurchase`)→ `cancelled`. `received` y `cancelled` terminales |
| HeldSale | creada (`hold`) →(`removeHold` o venta con `holdId`)→ eliminada |
| Product | `active` ⇄ archivado (`active:false`); no se borra |
| Return, Payment, PurchasePayment, Movement, AuditEntry | inmutables (solo se crean) |
| Sync Odoo (audit) | `odoo_sync_pending` →(sync ok, 2º UPDATE best-effort)→ `odoo_sync`; si falla, queda `pending` (`route:99-165`) |
| Operación cliente | `sin pendiente` →(persistPending)→ `pendiente` →(200/409-retry)→ resuelta; 400/403/413 la descartan, 409 (hasta 2 reintentos) y 5xx la conservan (`page:23-38`) |

## 4. Pantallas y flujos

Navegación (`page:11`): Punto de venta, Resumen, Productos, Inventario, Caja, Clientes y fiados, Ventas, Compras,
Proveedores, Devoluciones, Reportes, Migración a Odoo, Configuración.
**Roles: ninguno** (un operador/propietario con token único; sin PIN de cajero, sin permisos por acción, sin aprobación de
anulaciones/descuentos). Esto es un hueco funcional que el módulo del núcleo debe resolver con Spatie/Filament.
- **POS (F2 busca, F4 cobra)**: catálogo con categorías y buscador por nombre/SKU/código; Enter con un solo resultado lo agrega;
  carrito con cantidades decimales (kg paso máx. 1 limitado por stock); cliente opcional; descuento en $; «En espera» (guardar/retomar/eliminar);
  cobro: efectivo (vuelto), tarjeta/transferencia (confirmación manual), fiado, combinado (3 campos que deben sumar el total); comprobante imprimible (`window.print()`).
- **Caja**: abrir con fondo, entrada/salida con motivo, cerrar y cuadrar (muestra esperado, pide contado), historial de sesiones.
- **Clientes y fiados**: CRUD, saldo, abonar (efectivo), historial de abonos.
- **Ventas**: lista por número, detalle/comprobante, anular, exportar CSV.
- **Inventario**: movimiento manual, conteo físico, historial, lista de reposición CSV.
- **Compras / Proveedores**: ficha, orden, detalle, recibir/cancelar, pago externo con saldo.
- **Devoluciones**: elegir venta con neto pendiente, cantidades máximas, medio (solo los usados en la venta), destino, reembolso estimado.
- **Reportes**: rango de fechas, KPIs, por medio, 7 días, rendimiento por producto, CSV.
- **Migración a Odoo**: JSON de respaldo + CSV (productos, contactos con `External ID hefesto.<id>`, existencias, saldos clientes/proveedores, cierres de caja).
- **Configuración**: nombre comercial; bitácora completa.
- Resiliencia: borrador del carrito + operación pendiente en `sessionStorage` (`recovery.ts`), `beforeunload`, banner sin conexión (no hay cola offline).

## 5. Integraciones

**Odoo 19 JSON-2** (`lib/odoo/*`, ~600 LOC, 8 test files). Post-commit, no bloquea (`after()` en `route:134`). Secuencia `sync.ts:75-181`:
1. `res.partner` si el cliente tiene RUT: valida módulo 11 (`partners.ts:29-45`), `vat`=RUT normalizado, `customer_rank:1`, `credit_limit`. **RUT inválido lanza y aborta toda la sincronización de la venta.**
2. `product.product` upsert por `default_code`=sku (`products.ts`). `list_price` = price. Sincroniza precio, no stock ni costo.
3. `sale.order` idempotente por `client_order_ref=requestId` (`sales.ts:35-50`); `order_line` `[0,0,{...}]`. **No confirma el pedido ni factura.**
4. `account.payment` por tender, `ref=<requestId>-<method>`, journal cash/bank (`payments.ts`). **`toPaymentMethod` (`sync.ts:70`) solo acepta `cash|bank|transfer`: los pagos con `card` (y `credit`) NO se sincronizan**; no se concilian con el pedido.
5. `stock.move` salida por línea, `quantity=-qty` (`stock.ts`). **Exige entero (`stock.ts:202`): una venta de 0,125 kg lanza error** y deja `odoo_sync_pending`. Usa picking tipo `internal` (el comentario admite que debería ser `outgoing`).
- Cliente HTTP (`client.ts`): bearer, `X-Odoo-Database`, sin seguir 3xx, reintentos 1/2/4 s en 429/5xx, timeout 60 s. CSP exige `https` (`csp.ts`). Secretos por `*_FILE` (`secrets.ts`). `safeLog` redacta RUT/montos/hex en logs (`sync.ts:62`).
- Solo sincroniza ventas. No sincroniza anulaciones, devoluciones, compras, abonos ni cierres: la sección «Migración a Odoo» aún los ofrece como CSV/JSON.
- Mezcla de unidades: se multiplica por 100 y se divide por 100 (CLP «centavos» ficticios); neto = mismo valor.
- Config requerida: `ODOO_BASE_URL, DB, TENANT_ID, API_KEY, COMPANY_ID, CASH/BANK/SALE_JOURNAL_ID` (`config.ts`). `SALE_JOURNAL_ID` no se usa.

**Pagos**: ninguno procesado. Tarjeta/transferencia se registran a mano (`page:64`). **Impresión**: `window.print()` sobre el comprobante HTML; sin ESC/POS ni cajón. **DTE/boleta/SII**: no existe («No emite documentos SII», README:27).

**`lib/auditoria.ts`** (Ley 21.719 arts. 12 y 13): `registroDeAcceso(ip, huella, estado)` produce una línea JSON
`{evento:'acceso_datos_personales',recurso:'GET /api/pos',ip,huella_token,registros:{clientes,proveedores,ventas},categorias:['rut','email','telefono','limite_credito']}`
que `GET` escribe a stdout (`route:57-63`). `huellaDeToken` = SHA-256 truncado a 12 hex del Bearer (correlaciona sin ser credencial).
No copia datos. Solo registra lecturas del estado completo, **no** las escrituras ni exportaciones CSV/JSON del cliente. Es log de consola, no tabla (no inmutable ni consultable).
**`lib/ip.ts`**: `clientIp()` toma el **último** elemento de `X-Forwarded-For` (el que añade Caddy; el primero lo controla el cliente), fallback `x-real-ip`, si no `'unknown'`. Alimenta el rate limit (50 req/min/IP, store en memoria acotado a 4096 entradas, `middleware.ts`) y la bitácora.
Otros controles: Origin vs Host en POST (`route:24-36`), tope 100000 caracteres → 413, `Cache-Control: no-store`, comparación de token en tiempo constante.

## 6. Formato del estado JSON (para el importador «estado → tablas»)

Fila origen: `pos_stores {id:'main', version:int, payload:text(JSON de State)}`. `version` = contador CAS (se incrementa +1 por operación y +1 extra por el flip de sync; `route:121,150`). Crear con `seed()` si no existe (`route:42`).

```jsonc
// State (pos.ts:170). Sin format/schemaVersion.
{
  "products":  [{ "id":"hefesto_product_1","name":"Arroz grado 1","sku":"HF-001","barcode":"7800000000001","category":"Abarrotes","price":1590,"cost":1050,"stock":48,"min":10,"unit":"kg","active":true }],
  "customers": [{ "id":"hefesto_customer_1","name":"Cliente de demostración","email":"","rut":"","limit":50000 }],
  "sales": [{ "id":"uuid","requestId":"uuid","number":1,"date":"2026-..Z","session":"uuid",
              "lines":[{"product":"id","name":"..","qty":2,"price":1590,"cost":1050,"subtotal":3180}],
              "subtotal":3180,"discount":180,"total":3000,
              "tenders":[{"method":"cash","amount":3000}],"received":4000,"change":1000,
              "method":"cash","customer":null,"void":false }],
  "movements":[{"id":"..","date":"..","product":"id","qty":-2,"reason":"Venta","reference":"<saleId>|manual|count"}],
  "sessions": [{"id":"..","opened":"..","opening":10000,"adjustments":[{"id":"","date":"","amount":-1000,"reason":""}],
                "closed":"..","expected":9500,"counted":9400,"difference":-100}],
  "payments": [{"id":"","date":"","customer":"id","amount":500,"session":"id","method":"cash"}],
  "audit":    [{"id":"","date":"","action":"sale","detail":"Venta #1"}],
  "settings": {"name":"Almacén Hefesto","currency":"CLP"},
  "processed":["requestId", "..."],
  // opcionales (upgrade() las crea vacías): suppliers, purchases, returns, held, purchasePayments
}
// Respaldo descargable (page:60): { "format":"hefesto-pos","version":2,"exportedAt":"..","state":{...} }
```

`seed()` (`pos.ts:172`): 12 productos de almacén (arroz, aceite, leche, pan, huevos, café, agua, cola, detergente, azúcar, pasta, jabón; `min:10`, SKU `HF-001..012`, barcode `780000000NNNN`), 1 cliente demo (límite 50000), todo lo demás vacío, tienda «Almacén Hefesto», `CLP`.

Notas de importación:
- `tenders` puede faltar en ventas antiguas: usar `tenders()` (`adv:3`) = `[{method, amount: total}]`.
- Referencias por UUID texto entre colecciones; `Sale.customer` puede ser `null`; `HeldSale.customer` es `''`.
- `Session` cerrada trae `expected/counted/difference`; abierta no (unión discriminada).
- Las fechas son ISO UTC; los reportes agrupan por día de `America/Santiago`.
- `number` de ventas/compras/devoluciones es posicional (`length+1`): al migrar a tablas con secuencia, preservar el valor, no recalcular.
- `processed` es solo idempotencia: en tablas pasa a una columna `request_id` única, no se migra como lista.
- Integridad a verificar al importar: `Σ total` ventas credit no anuladas − `Σ payments` = saldo por cliente; esperado de caja recomputable.

## 7. Casos de borde ya manejados (candidatos a test)

Cubiertos hoy por tests (`tests/pos.test.mjs` 23 líneas, `advanced.test.mjs` 29, `recovery.test.mjs`, `auditoria.test.mjs`, `middleware.test.mjs`, `integration/route.test.mjs`): venta sin caja; venta con descuento y vuelto; idempotencia por requestId; stock insuficiente; pago insuficiente; descuento > subtotal; anulación restituye stock y esperado; fiado y abono; abono > deuda; anulación con abonos; movimiento de caja; cierre con diferencia −100; anulación de otra caja; stock decimal 5,25; stock negativo; 0,125 → 199; CAS/409; 400 body inválido; 403 por Origin.
**Sin test visible en `pos`/`advanced` (existen en código; escribirlos en el módulo):**
1. `lineRefund` con descuento: devolver todo en dos tandas suma exactamente `total`; redondeo acumulado por posición.
2. Devolución > pendiente por línea; devolución duplicada de la misma línea en el mismo request.
3. Reembolso > pagado por ese medio; venta mixta (cash+card) devolver por medio; `credit` tras abono del cliente.
4. Devolución `damaged`: movimiento `qty:0`; margen conserva costo; stock no sube.
5. Anular venta con devoluciones → rechazado; devolución de venta anulada → rechazada.
6. Compra: referencia duplicada permitida si la anterior está cancelada; recibir dos veces; cancelar recibida; promedio ponderado con stock 0 y con decimales.
7. Pago a proveedor > saldo; saldo solo cuenta compras recibidas.
8. SKU/barcode duplicado (barcode vacío no choca); edición no cambia stock.
9. Venta: producto inactivo, línea duplicada, qty 4 decimales / 100000, cliente inexistente, fiado sin cliente, límite exacto (`=` permitido), mixed con suma ≠ total, mixed con método repetido o con `credit`, total 0.
10. `hold`: máximo 50; retomar y cobrar elimina el hold; cobrar con `holdId` ya retirado → error; `hold` sin `discount` lanza (`cash(undefined)` = NaN, `adv:25`): probable bug de borde.
11. Dedupe por requestId se comprueba **antes** del CAS (`route:84-92`); requestId ≤5 caracteres.
12. Cierre de caja ignora devoluciones posteriores; esperado incluye abonos y ajustes; segunda apertura con una abierta.
13. Conteo físico: delta negativo/positivo, `previous/counted`.
14. Reportes: rango por día Chile (venta a las 23:30 −03 / 00:30 UTC del día siguiente), devoluciones en fecha de devolución.
15. Recuperación de pestaña: pendiente ya procesado no duplica; carrito con `qty:0`; >1000 líneas rechazado (`recovery.ts`).
16. Odoo (ya tiene suite en `tests/odoo/*`, ~2000 LOC): idempotencia, race UNIQUE, picking huérfano limpiado, 3xx rechazado, RUT módulo 11, redacción de logs.
**Bugs/huecos observados a decidir en la spec:** `card` y cantidades decimales no sincronizan a Odoo (sección 5); `processed[]` crece sin límite; una venta anulada o devuelta no se sincroniza a Odoo; los usuarios de GET reciben **todo** el estado (incluida PII) en cada carga.

## 8. Ley 21.719: PII y dónde

| Dato | Dónde vive | Dónde viaja o se copia |
|---|---|---|
| Cliente: nombre, RUT/referencia, email, límite de crédito | `state.customers` (`pos_stores.payload`, **texto plano**, sin cifrar) | `GET /api/pos` (estado entero, `route:55-72`); CSV «contactos Odoo» y «saldos clientes» (`page:60`); respaldo JSON completo; Odoo `res.partner` (`vat`, `name`, `credit_limit`) |
| Proveedor: nombre, RUT, email, teléfono, contacto | `state.suppliers` | `GET /api/pos`; CSV saldos proveedores (nombre, RUT, email); respaldo JSON |
| Saldo/deuda por persona (dato financiero) | derivado de `sales`+`payments` | pantalla, CSV saldos |
| Historial de compra por cliente | `sales[].customer` | `GET`, CSV ventas (`cliente` = id), respaldo |
| Nombres en `audit.detail` y `movements.reason` | texto libre | `GET`; bitácora visible |
| IP + huella del token | stdout del contenedor (`auditoria.ts`) | logs del host |
| Borrador de carrito (id producto, cliente id) | `sessionStorage` (`recovery.ts`, sin catálogo ni credenciales) | solo navegador |

Brechas frente a la ley (para la spec): cifrado de campos sensibles ausente (el núcleo tiene `CifradoCast`); sin base de licitud ni
finalidad registradas; sin consentimiento; sin retención ni supresión (la guía dice «no hay restauración»; el núcleo ya tiene `Privacidad/Supresiones`, `AplicarRetencion`, `ExportacionDeDatos`);
**sin derecho de acceso/rectificación/supresión por titular** (los clientes del almacén son titulares); exportación masiva sin trazabilidad;
RUT sin validar en el POS; el sync a Odoo envía RUT y nombre a un tercero (encargado) sin pseudonimizar; `GET` devuelve toda la PII a cualquiera con el token;
la bitácora de acceso es un log, no tabla inmutable. Requiere un registro de actividades y contrato con el encargado Odoo.

## 9. Mapa contra las piezas del núcleo

No pude verificar `hefesto-chile` (no está en el árbol). Verificado en `laravel-shared/src`: `RutHelper.php`, `RutValido.php`,
`Auditoria/` (Bitácora, BitacoraInmutable, BitacoraEnBaseDeDatos), `Privacidad/` (CategoriaDato, BaseLicitud, Consentimientos, Solicitudes,
Supresiones, AplicarRetencion, ExportacionDeDatos, Brechas, CifradoCast). No vi ningún modelo `Persona` bajo ese nombre en `laravel-shared`
(buscar en el núcleo antes de asumirlo).

| Pieza POS | Cubre hefesto-chile / núcleo | Es propio del POS |
|---|---|---|
| Validar RUT (módulo 11, `partners.ts:29`) | `RutHelper`/`RutValido` (shared). Reemplazar | |
| Cliente y proveedor como personas (nombre, RUT, email, teléfono) | Persona (según la tarea) con PII cifrada | Límite de crédito, saldo, vínculo cliente/proveedor como roles |
| IVA y desglose neto/IVA | `iva` de hefesto-chile: **hoy el POS no lo usa**; la spec debe decidir si precio final con IVA incluido y calcular neto = round(total/1,19) | Decisión de redondeo línea vs documento |
| Venta y checkout (`sale`, `checkout`) | Contrato genérico de venta/checkout | Caja (sesión), vuelto, fiado, pagos mixtos, ventas en espera, número correlativo |
| DTE/boleta | `dte` de hefesto-chile (emisión SII); **hoy no hay nada** | Vincular boleta a venta, anulación/devolución → nota de crédito (hoy `void`/`return` no emiten nada) |
| Auditoría (`audit[]`, `auditoria.ts`) | `Auditoria/BitacoraInmutable` + `BitacoraEnBaseDeDatos`; reemplazar ambas | Catálogo de acciones POS; huella de token pasa a usuario real |
| Privacidad/Ley 21.719 | `Privacidad/*` (acceso, supresión, retención, exportación) | — |
| Roles/permisos, MFA | Filament + Spatie + `laravel-mfa`/`acceso` | Definir permisos POS: vender, anular, descuento, cerrar caja, ver costos/márgenes |
| Rate limit, Origin, token único | Se descarta: auth de sesión del núcleo | — |
| Idempotencia (`requestId`) + CAS (`version`) | Patrón de infraestructura; en Laravel: columna única + `lockForUpdate` por tienda | Semántica 409 y reintento del cliente |
| Reglas de `act()` (venta, void, return, compra, caja, stock, fiado, conteo, hold) | | **Todo lo anterior es POS**: Actions/Services + modelos, ver sección 2 |
| Costo promedio ponderado, margen, reposición | | POS/inventario |
| Odoo JSON-2 (`lib/odoo/*`) | Probable adaptador/outbox genérico del núcleo (hay outbox en V6) | Mapeos de modelos y journals; corregir `card` y decimales |
| UI (Next/React) | Se reescribe: Filament (panel) + Inertia/React solo si hay pantalla pública | Pantalla POS táctil (F2/F4, teclado, lector de código): decidir Livewire vs Inertia (regla: no mezclar en una página) |

## 10. Tamaño y preguntas abiertas

**Tamaño** (`git ls-files`, sin lockfiles, `.md`, `.superpowers`, `drizzle/`, `vendor/`): 6484 LOC en total, de las cuales ~4200 son
`components/ui/*` (61 archivos shadcn, descartables). Núcleo propio:
`lib/pos.ts` 195 + `lib/advanced.ts` 29 + `lib/recovery.ts` 18 + `lib/auditoria.ts` 55 + `lib/ip.ts` 23 (**320 LOC de reglas**, muy densas),
`app/page.tsx` 74 + `components/operations.tsx` 32 (**~106 líneas de UI, ~85 KB** porque están minificadas),
`app/api/pos/route.ts` 198, `middleware.ts` 172, `lib/odoo/*` ~830, `db/*` 27. Tests: `pos`+`advanced`+`recovery`+`auditoria`+`middleware`+`integration` ≈ 800 LOC; `tests/odoo/*` ≈ 2000 LOC.
Las reglas son pocas pero cada línea concentra varias ramas; para portar conviene leerlas con formato (`prettier`) y escribir primero los tests de la sección 7.

**Preguntas abiertas para César**
1. ¿«estado JSON → tablas» parte de `pos_stores.payload` (real) o de otra fuente `hefesto_<x>_states` que no vi? ¿Hay datos reales en producción (piloto de botillería) o solo demostración?
2. IVA: ¿precios con IVA incluido y desglose en el comprobante/DTE? ¿Boleta electrónica obligatoria desde la primera versión del módulo o fase 2?
3. ¿Roles mínimos (cajero, supervisor, dueño) y qué exige supervisor (anular, descuento, cierre con diferencia, ver costos)?
4. ¿Una caja por tienda o multicaja/multisucursal desde ya? El modelo actual asume una sola sesión abierta y una tienda.
5. Fiado: ¿los abonos pueden ser con tarjeta/transferencia (hoy solo efectivo)? ¿Imputar a ventas concretas?
6. Anulación hoy exige misma caja abierta y no cuadra reembolsos externos: ¿se mantiene o pasa a nota de crédito/devolución obligatoria?
7. ¿Se mantiene el sync a Odoo en el módulo (y con qué alcance: devoluciones, compras), o el núcleo reemplaza a Odoo? Corregir `card` y cantidades decimales.
8. Descuento: ¿solo global en $, o por línea y porcentaje?
9. Compras: ¿recepción parcial, devolución a proveedor, pago imputado a documento (hoy no)?
10. Venta por peso: ¿lector/balanza? (hoy cantidades manuales con 3 decimales).
11. PII del cliente del almacén: ¿base de licitud (contrato de venta/fiado) y retención de ventas con RUT?
12. ¿Se reutiliza `hefesto-pos` Next como front temporal contra la API del núcleo, o se reescribe todo en Filament/Inertia?
