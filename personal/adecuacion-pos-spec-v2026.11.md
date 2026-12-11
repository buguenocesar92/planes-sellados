# Adecuación de `hefesto-pos` a la Especificación Maestra Motor Hefesto v2026.11

Fecha: 2026-11-14 · Entidad: Hefesto / KraftDo SpA · Estado: diseño, sin código, sin commits.

**Base leída.** Especificación maestra completa, incluida la actualización del mismo día (principio 4 y sección 3:
Docker Rootless e islas de red). `hefesto-pos` en `origin/main` (`81d6749`), exportado con `git archive` a un
directorio temporal; el checkout no se tocó (está en otra rama). `hefesto-scaffold` en `origin/develop` (`354c6ee`).
Worktree del PR #4 (`feature/codex-astro-etapa-1`, `0bffccd`; tiene 5 commits locales sin publicar). Diseño anterior
(`2026-11-14-migracion-astro-react-design.md`) e informe del puente PHP (`puente-laravel-nucleo-20261114.md`).

**Convenciones.** Las citas `archivo:línea` sin prefijo son de `hefesto-pos` `origin/main`; `scaffold:` es
`hefesto-scaffold` `origin/develop`; `pr4:` es el worktree del PR #4. No se ejecutó ningún test, build ni contenedor:
todo sale de leer código. Lo que no se pudo confirmar dice **no verificado**. Los nombres de API de Laravel, Filament
y Docker de las secciones 5 y 8 están escritos de memoria y hay que contrastarlos con el `vendor/` instalado y la
documentación antes de sellar cada plan; los marco donde importa.

## Resumen para decidir

- El diseño anterior (Astro SSR conservando el servidor TypeScript) **queda descartado**: la especificación pone el
  backend en Laravel y prohíbe REST para lo administrativo. Su radiografía del código sí se usa aquí.
- De las 13 pestañas actuales, **1 completa y partes de 4 son caja** (Astro + React + Wasm por REST); el resto es
  backoffice Filament. La API actual de dos rutas genéricas desaparece entera y la reemplazan 20 rutas de caja.
- **Costo: 14 planes sellados propios del POS más 3 compartidos (núcleo PHP, vectores, gateway) = 17.** El camino
  anterior eran 3 (5 con núcleo). Es entre 3 y 6 veces más caro, y es una reescritura de la lógica monetaria y del
  conector Odoo, no una migración.
- No hay apagón en horario de caja, pero **el corte es una puerta de un solo sentido**: después de la primera venta
  en el sistema nuevo no hay vuelta atrás sin perder ventas.
- La «firma HMAC por petición» desde un navegador se resuelve con claves derivadas por dispositivo y por turno. Sirve
  contra repetición, robo de token y CSRF; **no sirve contra XSS ni contra un equipo comprometido** (sección 5).
- La especificación tiene dos contradicciones internas que este diseño tuvo que resolver en un sentido (sección 8.5):
  el gateway «con Redis» frente a un `net-data-vault` «invisible para el gateway», y cinco redes todas internas que
  no dejan entrar a nadie al backoffice ni salir al worker hacia un Odoo externo.

---

## 1. Clasificación de frontera

La aplicación es una sola página cliente con 13 pestañas en un arreglo (`app/page.tsx:12`), cambiadas con
`useState`; cuatro de ellas las dibuja `Operations` (`app/page.tsx:53`). Toda escritura pasa por `run()`
(`app/page.tsx:23`) hacia `POST /api/pos`, y toda lectura es el estado completo de `GET /api/pos`
(`app/page.tsx:22`).

**(a)** = Astro + React + Wasm por REST pública autenticada. **(b)** = Filament + Livewire privado.

| # | Pantalla o flujo actual | Dónde está | Acción de servidor | Destino |
|---|---|---|---|---|
| 1 | Punto de venta: catálogo, búsqueda y escáner, categorías, carrito, descuento, cliente | `app/page.tsx:54`; `add()` `app/page.tsx:48`; totales `app/page.tsx:46` | — | **(a)** |
| 2 | Cobro: efectivo y vuelto, combinado, fiado, tarjeta, transferencia | `app/page.tsx:74` | `sale`, `lib/pos.ts:194` | **(a)** |
| 3 | Comprobante interno e impresión | `app/page.tsx:65` | — | **(a)** |
| 4 | Ventas en espera: guardar, retomar, eliminar | `app/page.tsx:54`, `:65`, `:66` | `hold`, `removeHold`, `lib/advanced.ts:26-27` | **(a)** |
| 5 | Caja: abrir turno, cerrar con conteo, entrada o salida de efectivo | `app/page.tsx:58`, `:69-71` | `open`, `close`, `cash`, `lib/pos.ts:191-193` | **(a)** |
| 6 | Abono de fiado en efectivo a la caja abierta | botón en `app/page.tsx:59`, modal `:72` | `payment`, `lib/pos.ts:199` | **(a)** |
| 7 | Devolución (total o parcial, reposición o dañado) | `components/operations.tsx:25`, `:31` | `return`, `lib/advanced.ts:28` | **(a)** |
| 8 | Anulación de una venta del turno abierto | `app/page.tsx:65`, `:73` | `void`, `lib/pos.ts:195` | **(a)** |
| 9 | Ventas del turno: buscar por número, ver detalle | `app/page.tsx:60` | — | **(a)**, solo turno propio y búsqueda exacta por número |
| 10 | Recuperación de pestaña, aviso sin conexión, atajos F2/F4 | `app/page.tsx:16-21`, `lib/recovery.ts:2` | — | **(a)**, solo cliente |
| 11 | Resumen: ventas netas, por cobrar, valor del inventario al costo, stock bajo | `app/page.tsx:51`, `:55` | — | **(b)** |
| 12 | Productos: catálogo, precios, costos, alta y edición | `app/page.tsx:56`, `:66` | `product`, `lib/pos.ts:197` | **(b)** |
| 13 | Inventario: ajuste manual, conteo físico, historial de movimientos | `app/page.tsx:57`, `:68` | `stock`, `lib/pos.ts:196`; `stocktake`, `lib/advanced.ts:21` | **(b)** |
| 14 | Clientes y fiados: ficha (RUT, correo, límite), deudas, abonos recibidos | `app/page.tsx:59`, `:67` | `customer`, `lib/pos.ts:198` | **(b)** |
| 15 | Histórico de ventas y exportación CSV | `app/page.tsx:60` | — | **(b)** |
| 16 | Histórico de sesiones de caja (cierres y diferencias) | tabla en `app/page.tsx:58` | — | **(b)** |
| 17 | Compras: orden, recepción con costo promedio, cancelación | `components/operations.tsx:24`, `:30` | `purchase`, `receivePurchase`, `cancelPurchase`, `lib/advanced.ts:23-24` | **(b)** |
| 18 | Proveedores y pagos a proveedores | `components/operations.tsx:23`, `:28-29` | `supplier`, `supplierPayment`, `lib/advanced.ts:22`, `:25` | **(b)** |
| 19 | Reportes por período, medio de pago y producto | `components/operations.tsx:17`, `:26` | — | **(b)** |
| 20 | «Migración a Odoo»: respaldo JSON completo y CSV de productos y contactos | `app/page.tsx:61` | — | **(b)** como exportaciones auditadas; el respaldo JSON desaparece |
| 21 | Configuración: nombre comercial | `app/page.tsx:62` | `settings`, `lib/pos.ts:200` | **(b)** |
| 22 | Bitácora de operaciones y estado de sincronización con Odoo | `app/page.tsx:62` | entradas `odoo_sync*`, `lib/pos.ts:165` | **(b)**; la caja solo ve un contador (sección 2) |
| 23 | Usuarios, cajeros, cajas y dispositivos | no existe hoy | — | **(b)**, nuevo |

Cambios funcionales que esta frontera impone, para que no aparezcan como sorpresa:

1. **El cajero ya no crea ni edita clientes.** Hoy cualquiera con el token lo hace (`lib/pos.ts:198`). En la caja
   queda una búsqueda mínima para fiar y abonar (sección 2); el alta va por Filament.
2. **El cajero deja de recibir costos, límites de crédito, correos y proveedores.** Hoy el navegador calcula el
   valor del inventario al costo con datos que recibió completos (`app/page.tsx:51`).
3. **La caja deja de calcular saldos.** Hoy importa `balance`, `expected`, `netSale`, `supplierBalance`, `tenders` y
   `lineRefund` del mismo TypeScript que el servidor (`app/page.tsx:5`, `:8`; `components/operations.tsx:5`). Con el
   servidor en PHP, esos derivados los entrega la API; el navegador solo calcula el carrito, con Wasm.
4. El texto «No hay conexión directa con Odoo ni sincronización automática» de la pestaña 20 ya es falso hoy
   (`app/api/pos/route.ts:143-146` sincroniza cada venta): se elimina.

---

## 2. Contrato REST público mínimo

Prefijo `/api/v1/pos`. Mismo origen que el frontend estático (un solo host; sin CORS). Sin cookies ni sesión de
servidor: cada petición va firmada (sección 5). JSON en `snake_case`.

**Enteros.** Dinero en pesos (`amount`, `price`, `total`…) y cantidades en milésimas (`qty_milli`: 0,35 kg = 350),
siempre enteros JSON, nunca cadenas con decimales ni `float`. Tope `0 … 999 999 999 999` por monto y `1 … 99 999 000`
por cantidad (el tope actual es 99 999 unidades, `lib/pos.ts:194`): quedan bajo 2⁵³, así que un número JSON no pierde
precisión, y en base de datos son `BIGINT`. Hoy la cantidad es un `float` con tres decimales validado con una
tolerancia (`lib/pos.ts:194`, `lib/advanced.ts:14`) y el stock también (`lib/pos.ts:4`).

**El servidor recalcula todo.** El navegador calcula con `saleLineTotal`, `saleTotals`, `saleCheckPayments` y
`saleChangeDue` (`scaffold:core-rs/crates/hefesto-wasm-bindings/src/checkout.rs:52-83`) y envía su total como
`expected_total`. Laravel lo recalcula con `Hefesto\Chile` y, si difiere, rechaza con `total_mismatch`: nunca
persiste un total que vino del cliente.

### 2.1 Rutas

| # | Método y ruta | Para qué | Cuerpo (escrituras llevan `request_id`) | Respuesta |
|---|---|---|---|---|
| 1 | `GET /health` | Vida | — | `{ok}`; fuera de la firma |
| 2 | `POST /devices/enroll` | Enrolar el equipo de caja, una vez | `{code}` | `{device_id, device_key, register}` |
| 3 | `POST /sessions` | Ingreso del cajero | `{username, pin}` | `{session_id, session_key, expires_at, cashier, register, shift}` |
| 4 | `DELETE /sessions/current` | Salida del cajero | — | `204` |
| 5 | `GET /shift` | Turno abierto de esta caja | — | `{shift}` o `null` |
| 6 | `POST /shifts` | Abrir turno | `{opening_cash}` | `201 {shift}` |
| 7 | `POST /shifts/current/close` | Cerrar turno | `{counted_cash}` | `{expected_cash, counted_cash, difference}` |
| 8 | `POST /shifts/current/cash-movements` | Entrada o salida de efectivo | `{direction: in\|out, amount, reason}` | `201` |
| 9 | `GET /catalog?since=` | Catálogo para vender | — | `{products:[{id, name, sku, barcode, category, unit, price, stock_milli}], cursor}` |
| 10 | `GET /customers?q=` | Buscar cliente para fiar o abonar | — | hasta 10 `{id, name, rut_masked, credit_available, debt}` |
| 11 | `POST /sales` | Crear venta | ver 2.2 | `201 {sale, sync}` |
| 12 | `GET /sales?number=` · `GET /sales?shift=current` | Reimprimir, anular, devolver | — | ventas con líneas y lo ya devuelto |
| 13 | `POST /sales/{id}/void` | Anular venta del turno | `{reason}` | `{sale}` |
| 14 | `POST /sales/{id}/returns` | Devolución | `{reason, method, disposition, lines:[{product_id, qty_milli}]}` | `201 {return}` |
| 15 | `GET /sales/{id}/refund-quote` | Monto a devolver antes de confirmar | query con las líneas | `{lines:[{product_id, total}], total}` |
| 16 | `POST /customers/{id}/payments` | Abono en efectivo | `{amount}` | `201 {debt}` |
| 17 | `GET /holds` | Ventas en espera | — | lista |
| 18 | `POST /holds` | Guardar en espera | `{name, lines, customer_id, discount}` | `201` |
| 19 | `DELETE /holds/{id}` | Retirar | — | `204` |
| 20 | `GET /sync-status` | Estado de la sincronización con Odoo | — | `{pending, failed, oldest_pending_at}` |

La ruta 15 existe porque el navegador ya no tiene `lineRefund` (`components/operations.tsx:5`): el monto lo calcula
el servidor. La ruta 10 no devuelve correo, teléfono ni RUT completo; exige 3 caracteres, busca por prefijo de nombre
o por RUT exacto (índice ciego) y deja registro de acceso. La ruta 9 no devuelve `cost` ni `min`. La ruta 20 no
devuelve detalle ni errores: eso es backoffice.

### 2.2 Crear venta

```json
POST /api/v1/pos/sales
{
  "request_id": "0195c1f0-7b1e-7c3a-9d2e-5f6a7b8c9d0e",
  "lines": [
    {"product_id": "…", "qty_milli": 350, "unit_price": 1290},
    {"product_id": "…", "qty_milli": 2000, "unit_price": 990}
  ],
  "discount": 0,
  "customer_id": null,
  "method": "mixed",
  "tenders": [{"method": "cash", "amount": 1432}, {"method": "card", "amount": 1000}],
  "received": null,
  "hold_id": null,
  "expected_total": 2432
}
```

Reglas, todas ya vigentes en `lib/pos.ts:194` salvo donde se indica: turno abierto; carrito no vacío y sin producto
repetido; producto activo; stock suficiente; descuento ≤ subtotal; total > 0; con `credit`, cliente obligatorio y
saldo + total ≤ límite; los pagos suman el total exacto y no repiten medio; en efectivo `received` ≥ total.
**Nuevo:** `unit_price` es el precio que el cajero vio; si el servidor tiene otro, responde `price_changed` con los
precios vigentes en vez de cobrar en silencio un precio distinto al mostrado (hoy usa `p.price` sin avisar,
`lib/pos.ts:194`). El número de venta sale de un contador por tenant con bloqueo de fila, no de
`s.sales.length+1` (`lib/pos.ts:194`).

Respuesta `201`: `{"sale": {"id", "number", "created_at", "lines":[…, "subtotal"], "subtotal", "discount", "total",
"tenders", "received", "change"}, "sync": {"state": "pending"}}`.

### 2.3 Idempotencia

- Toda escritura lleva `request_id`, **UUID** generado en el navegador (hoy basta una cadena de más de 5
  caracteres, `lib/pos.ts:189`; el cliente ya usa `crypto.randomUUID()`, `app/page.tsx:23`).
- Tabla `idempotency_keys` con único `(tenant_id, request_id)`, escrita **en la misma transacción** que la operación.
- Repetición con el mismo cuerpo: misma respuesta y mismo código, con cabecera `Idempotent-Replay: true`. Mismo
  `request_id` con otro cuerpo (se compara un hash): `409 idempotency_conflict`.
- Retención de 30 días. Hoy la lista `processed` crece sin límite dentro de la fila (`lib/pos.ts:201`).
- El navegador conserva el `request_id` de la operación pendiente en `sessionStorage` como hoy
  (`lib/recovery.ts:2-3`, `app/page.tsx:16`), pero **ya no guarda la versión**: el bloqueo optimista global
  (`app/api/pos/route.ts:99-107`, `:130-141`) desaparece. La concurrencia se resuelve con transacciones y
  `SELECT … FOR UPDATE` sobre el turno, los productos (ordenados por id) y el cliente. Dos cajas dejan de chocar.

### 2.4 Autorización

- `tenant_id`, `device_id` y `session_id` salen de la clave de firma verificada (sección 5), **nunca del cuerpo ni
  de la URL**. Sin tenant resuelto la petición muere con `403 tenant_missing` antes de tocar un modelo.
- El cajero solo opera el turno de **su** caja; anula solo ventas del turno abierto (regla actual,
  `lib/pos.ts:195`); un `id` de otro tenant responde `404`, no `403` (RLS no lo deja ver).
- Permisos por rol con políticas de Laravel compartidas con Filament: `vender`, `anular`, `devolver`, `abonar`,
  `cerrar_turno`. No se construye un motor de permisos nuevo.

### 2.5 Errores

Forma única: `{"error": {"code": "…", "message": "texto para el cajero", "details": {…}}}`. El `code` es el
contrato; el mensaje puede cambiar. Hoy todo error de validación es `400` con un texto en español y nada más
(`app/api/pos/route.ts:153-158`), y la interfaz depende de ese texto.

| HTTP | `code` | Mensaje actual que reemplaza |
|---|---|---|
| 401 | `unauthorized` (gateway), `session_expired`, `session_revoked` | `Unauthorized`, `middleware.ts:137-172` |
| 403 | `forbidden`, `tenant_missing`, `device_revoked` | — |
| 404 | `not_found` | «Venta no disponible», `lib/pos.ts:195` |
| 409 | `shift_not_open`, `shift_already_open` | «Abre la caja antes de vender», «Ya hay una caja abierta», `lib/pos.ts:191`, `:194` |
| 409 | `product_unavailable`, `insufficient_stock`, `price_changed`, `total_mismatch` | `lib/pos.ts:194` (los dos últimos son nuevos) |
| 409 | `credit_limit_exceeded`, `payment_exceeds_debt` | `lib/pos.ts:194`, `:199` |
| 409 | `sale_voided`, `sale_has_returns`, `sale_not_in_shift`, `customer_has_payments` | `lib/pos.ts:195` |
| 409 | `return_exceeds_pending`, `refund_exceeds_tender`, `credit_needs_reconciliation` | `lib/advanced.ts:28` |
| 409 | `hold_not_found`, `holds_limit`, `idempotency_conflict` | `lib/advanced.ts:26-27` |
| 413 | `payload_too_large` | `app/api/pos/route.ts:83-85` |
| 422 | `validation_failed` con `details.fields`; `cart_empty`, `quantity_invalid`, `amount_out_of_range`, `discount_exceeds_subtotal`, `payment_mismatch`, `payment_insufficient`, `customer_required`, `reason_required` | `lib/pos.ts:180`, `:193-195` |
| 429 | `rate_limited` con `Retry-After` | `middleware.ts:80-99` |
| 500 | `internal` (sin detalle) | — |

Los tipos TypeScript de peticiones, respuestas y códigos se generan desde las Data classes de Laravel; no se
escriben a mano.

### 2.6 Lo que DESAPARECE de la API actual

| Qué | Dónde | Por qué |
|---|---|---|
| `GET /api/pos`, que devuelve **todo** el estado: clientes con RUT, correo y límite; proveedores con RUT, correo y teléfono; costos; auditoría | `app/api/pos/route.ts:57-75`, `lib/pos.ts:176` | Entrega datos personales y de negocio que la caja no necesita. Lo reemplazan las rutas 5, 9, 10, 12, 17 y 20 |
| `POST /api/pos` como despachador genérico de 19 acciones sin esquema (`any`) | `app/api/pos/route.ts:77-159`, `lib/pos.ts:183-189` | Cada operación de caja pasa a ser una ruta tipada |
| Acciones administrativas por REST: `product`, `customer`, `stock`, `stocktake`, `supplier`, `purchase`, `receivePurchase`, `cancelPurchase`, `supplierPayment`, `settings` | `lib/pos.ts:196-200`, `lib/advanced.ts:21-25` | Pasan a acciones Filament; **no** tienen ruta REST |
| Token Bearer compartido y la extensión del navegador que lo inyecta | `middleware.ts:162`, `docs/runbook-piloto.md:176` | Lo reemplaza la firma por dispositivo y turno |
| Control de versión global y `409` por carrera | `app/api/pos/route.ts:99-107` | Transacciones por fila |
| Respaldo JSON completo y CSV de contactos generados en el navegador | `app/page.tsx:61`, `:14` | Exportaciones Filament con registro de quién exportó |
| Comprobación de `Origin` contra `Host` | `app/api/pos/route.ts:26-38` | Sin credenciales ambientales no hay CSRF que frenar |
| Bitácora de acceso por huella de token | `lib/auditoria.ts:27-55` | La auditoría registra persona, dispositivo y tenant |

---

## 3. Modelo de datos PostgreSQL

Hoy: una tabla `pos_stores(id, version, payload text)` (`db/schema.ts:3-7`) con una fila `main` que contiene la
tienda entera (`app/api/pos/route.ts:40-55`).

### 3.1 Tablas

Todas llevan `tenant_id uuid NOT NULL`, `id uuid` (clave primaria), `created_at`, y RLS forzada. Todo monto es
`BIGINT` en pesos; toda cantidad es `BIGINT` en milésimas. Sin `numeric`, sin `float`.

| Tabla | Columnas propias relevantes | Sale de |
|---|---|---|
| `tenants` | `name`, `rubro`, `settings jsonb` | `settings`, `lib/pos.ts:176` |
| `users` | la de Laravel, con rol y `pos_pin_hash` (Argon2id) para cajeros | nuevo |
| `pos_registers` | `name`, `active` | nuevo (hoy hay una caja implícita) |
| `pos_devices` | `register_id`, `enroll_code_hash`, `enroll_expires_at`, `enrolled_at`, `revoked_at`, `key_version` | nuevo |
| `pos_sessions` | `device_id`, `user_id`, `expires_at`, `revoked_at` | nuevo |
| `pos_shifts` | `register_id`, `opened_by`, `closed_by`, `opened_at`, `closed_at`, `opening_cash`, `expected_cash`, `counted_cash`, `difference` | `Session`, `lib/pos.ts:62-82` |
| `pos_cash_movements` | `shift_id`, `amount` (con signo), `reason`, `user_id` | `CashAdjustment`, `lib/pos.ts:56-61` |
| `products` | `name`, `sku`, `barcode`, `category`, `unit`, `price`, `cost`, `stock_milli`, `min_milli`, `active`, `odoo_product_id` | `Product`, `lib/pos.ts:4` |
| `stock_movements` | `product_id`, `qty_milli` (con signo), `reason`, `ref_type`, `ref_id`, `previous_milli`, `counted_milli`, `user_id` | `Movement`, `lib/pos.ts:45-54` |
| `customers` | `name`, `rut_enc`, `rut_bidx`, `email_enc`, `email_bidx`, `phone_enc`, `phone_bidx`, `credit_limit`, `odoo_partner_id` | `Customer`, `lib/pos.ts:5` (hoy no tiene teléfono) |
| `suppliers` | `name`, `contact`, `rut_enc`, `rut_bidx`, `email_enc`, `email_bidx`, `phone_enc`, `phone_bidx` | `Supplier`, `lib/pos.ts:140-147` |
| `sales` | `request_id text`, `number`, `shift_id`, `register_id`, `cashier_id`, `customer_id`, `subtotal`, `discount`, `total`, `received`, `change`, `method`, `voided_at`, `void_reason`, `voided_by` | `Sale`, `lib/pos.ts:25-43` |
| `sale_lines` | `sale_id`, `line_no`, `product_id`, `name`, `qty_milli`, `unit_price`, `unit_cost`, `subtotal`, `net_total` | `SaleLine`, `lib/pos.ts:13-20` |
| `sale_tenders` | `sale_id`, `method`, `amount` | `SaleTender`, `lib/pos.ts:21-24` |
| `returns`, `return_lines` | `number`, `sale_id`, `shift_id`, `reason`, `method`, `disposition`, `total`, `request_id`; por línea `sale_line_id`, `qty_milli`, `unit_cost`, `total` | `Return`, `lib/pos.ts:93-112` |
| `customer_payments` | `customer_id`, `shift_id`, `amount`, `method`, `request_id` | `Payment`, `lib/pos.ts:84-91` |
| `held_sales` | `register_id`, `name`, `customer_id`, `discount`, `lines jsonb` | `HeldSale`, `lib/pos.ts:149-157` |
| `purchases`, `purchase_lines`, `supplier_payments` | `number`, `supplier_id`, `reference`, `status`, `total`, `received_at`; `qty_milli`, `cost`, `total` | `lib/pos.ts:114-139` |
| `pos_counters` | `name`, `value` | reemplaza `length+1`, `lib/pos.ts:194`, `lib/advanced.ts:23`, `:28` |
| `idempotency_keys` | `request_id uuid`, `route`, `payload_hash`, `status`, `response jsonb` | `processed`, `lib/pos.ts:176` |
| `odoo_sync_outbox` | sección 4 | entradas `odoo_sync*`, `lib/pos.ts:165-167` |
| `audit_log` | `actor_id`, `device_id`, `action`, `subject_type`, `subject_id`, `detail`, `ip_hmac` | `AuditEntry`, `lib/pos.ts:168-174`; `lib/auditoria.ts:38-55` |

Decisiones que conviene leer:

- **`sale_lines.net_total`** es el importe de la línea después de repartir el descuento. Hoy ese reparto se
  recalcula en cada devolución con `Math.round` sobre coma flotante (`lib/advanced.ts:11`). Guardarlo al vender hace
  que la devolución sea `porción(net_total, devuelto_acumulado, qty) − ya_devuelto_de_la_línea`, que suma exacto
  aunque el algoritmo cambie entre ventas viejas y nuevas (ver 3.4).
- **`held_sales.lines` es `jsonb` a propósito**: es un borrador sin efecto en dinero ni stock
  (`lib/advanced.ts:26`). Es el único JSON que queda.
- **Saldos sin columna caché.** La deuda del cliente y el efectivo esperado se calculan con `SUM` indexado en el
  momento, bajo bloqueo de la fila del cliente o del turno. A esta escala es más barato que mantener un saldo
  materializado correcto.
- **`sales.request_id` es `text`**, no `uuid`: las ventas migradas pueden traer cadenas que no son UUID y esa cadena
  es la clave de idempotencia en Odoo (sección 4).
- Restricciones: `CHECK (subtotal - discount = total)`, `CHECK (total > 0)`, montos `>= 0`, único
  `(tenant_id, number)`, único `(tenant_id, request_id)`, único `(tenant_id, sku)`, único parcial de `barcode` no
  vacío (regla de `lib/pos.ts:197`), único parcial `(tenant_id, register_id) WHERE closed_at IS NULL` (una caja, un
  turno abierto: regla de `lib/pos.ts:191`), único `(tenant_id, supplier_id, reference)` no cancelado
  (`lib/advanced.ts:23`).
- `audit_log` es de solo inserción: al rol de la aplicación se le revocan `UPDATE` y `DELETE`.

### 3.2 RLS

```sql
ALTER TABLE sales ENABLE ROW LEVEL SECURITY;
ALTER TABLE sales FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON sales
  USING      (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
```

- Sin variable, `current_setting(…, true)` da `NULL`, la comparación da `NULL` y no se ve ni se escribe ninguna
  fila; con cadena vacía el `::uuid` lanza error. **Falla cerrado en los dos casos.**
- Cada petición, cada acción Filament y cada job abre una transacción y ejecuta
  `SELECT set_config('app.current_tenant_id', ?, true)` (equivale a `SET LOCAL`, que no admite parámetros
  enlazados). Al ser local a la transacción no se filtra entre peticiones en un worker de Octane ni en una conexión
  reutilizada.
- Dos roles de base: el **dueño** corre migraciones; el de la **aplicación** no es dueño de las tablas ni tiene
  `BYPASSRLS`. Si la aplicación se conecta como dueño, `FORCE` es lo único que la detiene; por eso van los dos.
- `TenantScope` de Eloquent además de RLS, como pide la especificación (§2, capa 3). Son dos barreras: RLS protege
  de una consulta cruda mal escrita; el scope da el error temprano y legible.
- Un job sin `tenant_id` en su carga falla, no «corre para todos».
- **No verificado / por construir:** el árbol base del scaffold no trae RLS ni `TenantScope`; la búsqueda de
  `row level security`, `current_tenant` y `TenantScope` en `app/`, `database/`, `generador/`, `presets/` y `config/`
  solo encuentra el preset `mvp-supabase` (`scaffold:presets/mvp-supabase/archivos/database/migrations/001_init.sql:28-33`).
  El POS sería el primer sistema Laravel del ecosistema con RLS: es trabajo nuevo, no reutilización.

### 3.3 Datos personales: cifrado e índices ciegos

- `rut_enc`, `email_enc`, `phone_enc`: cifrado autenticado en reposo con el cast que ya use `hefesto-laravel-shared`
  (existe el directorio `Casts/`; **no verificado** que contenga `EncryptedSeguro`).
- `rut_bidx`, `email_bidx`, `phone_bidx`: índice ciego `v<n>:<hex>` de HMAC-SHA256, con contexto por columna
  (`pos.customers.rut`, `pos.suppliers.email`…) y **clave dedicada**, nunca `APP_KEY`
  (`puente-laravel-nucleo-20261114.md` §6). Índice B-tree `(tenant_id, rut_bidx)`.
- Entrada del índice de RUT: la forma canónica del núcleo (`scaffold:core-rs/crates/hefesto-chile/src/rut.rs:201`).
- **Pendiente que bloquea dos de los tres índices:** el núcleo no define normalización de correo ni de teléfono
  (`puente-laravel-nucleo-20261114.md` §9.3). Si el POS inventa una, nace una regla que Rust y Wasm no tienen. El
  índice de RUT puede salir ya; los de correo y teléfono esperan a que la normalización entre al crate con vectores.
  Las columnas se crean desde el inicio, nulas.
- El nombre queda en claro: la caja busca por nombre para fiar. Es el mínimo; decirlo es mejor que disimularlo.
- El índice ciego es determinista y el espacio de RUT es pequeño: quien obtenga la clave los enumera todos.
- El RUT de un cliente migrado puede ser inválido (`lib/rut.ts:34-38` existe para listarlos, y la validación actual
  acepta formas que el núcleo rechaza). Se migra tal cual cifrado, con `rut_bidx` nulo y una marca para corregir en
  Filament; no se descarta ni se «arregla» en la migración.

### 3.4 Migración de la fila JSON sin perder ventas

No hay doble escritura ni convivencia de formatos: son dos modelos distintos y mantenerlos sincronizados costaría
más que el corte. Es un **importador de una pasada, idempotente y conciliado**.

1. **Importador** `php artisan pos:importar-estado <archivo>`: lee el JSON de la fila `main`, dentro de una sola
   transacción con el tenant fijado. Cada tabla lleva `legacy_id text` con único `(tenant_id, legacy_id)`; los ids
   actuales no son todos UUID (`hefesto_product_1`, `hefesto_customer_1`, `lib/pos.ts:178`). Re-ejecutarlo no
   duplica.
2. **Conversiones**, todas con verificación y sin redondeo silencioso:
   - cantidades y stock: `round(x × 1000)`; si `|x × 1000 − round| ≥ 0,00001` el importador **aborta** y nombra el
     registro (es la misma tolerancia de `lib/pos.ts:194`);
   - `sale_lines.net_total`: se calcula **con la fórmula vieja** (`lib/advanced.ts:11`) para las ventas migradas;
   - `request_id` de cada venta: se conserva literal;
   - entradas `odoo_sync_pending`, `odoo_sync`, `odoo_sync_failed` de la bitácora → filas de `odoo_sync_outbox` con
     sus `attempts`, `nextAt` y `lastError` (`lib/pos.ts:167`); una venta sin ninguna entrada se importa como
     `pending` (el envío es idempotente, sección 4);
   - contadores: `max(number) + 1` por tipo;
   - RUT, correo y teléfono: cifrados; índice ciego si el RUT valida.
3. **Conciliación obligatoria**, que decide si el corte procede. Un script Node usa las funciones actuales sobre el
   mismo JSON como oráculo, y un comando PHP calcula lo mismo desde las tablas:
   - cantidad de ventas, devoluciones, abonos, compras, movimientos y sesiones;
   - suma de totales de venta y de devolución;
   - deuda por cliente (`balance`, `lib/pos.ts:181`) y saldo por proveedor (`supplierBalance`, `lib/advanced.ts:7`);
   - efectivo esperado por sesión (`expected`, `lib/pos.ts:182`);
   - stock por producto en milésimas;
   - neto de cada venta (`netSale`, `lib/advanced.ts:6`).
   Una sola diferencia aborta el corte.
4. **Ensayos antes del corte**, sobre copias de la fila real, **dentro del servidor de producción** (lleva RUT y
   correos: la copia no sale de ahí ni va a CI; en CI se usan datos de `seed()`, `lib/pos.ts:178`).
5. **Corte** (sección 6, etapa 6): caja cerrada, sincronización del proceso viejo apagada, exportar, importar,
   conciliar, encender.
6. **La fila `pos_stores` no se borra**: queda congelada con el contenedor viejo detenido durante el período de
   observación, como evidencia y como base para reconciliar a mano.

Lo que **no** se construye: un exportador inverso de tablas a JSON. Por eso la vuelta atrás después de la primera
venta nueva significa perder esas ventas o reingresarlas a mano. Es el costo de no mantener dos modelos.

---

## 4. Sincronización con Odoo

### 4.1 Lo que hay hoy

- Solo se sincroniza la **venta**: `app/api/pos/route.ts:114` marca pendiente solo si `type === 'sale'`.
  Anulaciones, devoluciones, abonos, compras y ajustes de stock no llegan a Odoo. Una venta anulada antes de
  sincronizar queda como `odoo_sync_failed` y no se envía (`lib/odoo/sweep.ts:78-87`); una anulada después de
  sincronizar no se revierte en Odoo.
- Secuencia por venta: contacto → productos → `sale.order` → pagos → movimientos de stock (`lib/odoo/sync.ts:126-193`).
- Claves de idempotencia: `client_order_ref = requestId` (`lib/odoo/sync.ts:162`, `lib/odoo/sales.ts:43-52`); pago
  `ref = ${requestId}-${método}` (`lib/odoo/sync.ts:179`); stock `${requestId}-stock-${i}` (`lib/odoo/sync.ts:191`).
- La idempotencia es **buscar y luego crear** (`lib/odoo/sales.ts:43-74`). El comentario habla de una restricción
  única en Odoo (`lib/odoo/sales.ts:40-42`); **no verificado** que exista en la instancia.
- Un `create` no se reintenta dentro del mismo intento (`lib/odoo/client.ts:43-45`).
- Primer intento con `after()` (`app/api/pos/route.ts:143-146`) y barrido cada 60 s arrancado por
  `instrumentation.ts:6-11` (`lib/odoo/sweep-db.ts:28-30`): lotes de 5, hasta 8 intentos, espera `60 s × 2^(n−1)` con
  tope de 1 hora (`lib/odoo/sweep.ts:5-9`, `:20-22`).
- El candado contra doble envío es un `Set` en memoria del proceso (`lib/odoo/sweep.ts:51-62`).
- Cada cambio de estado de sincronización reescribe **toda la tienda** con comparar-e-intercambiar, compitiendo
  con las ventas (`lib/odoo/sweep.ts:39-49`).
- **Posible defecto, no verificado contra los tests:** `toPaymentMethod` solo acepta `cash`, `bank` y `transfer`
  (`lib/odoo/sync.ts:77-80`), y el POS registra las tarjetas como `card` (`lib/pos.ts:9`). Por lectura, los pagos
  con tarjeta se saltan (`lib/odoo/sync.ts:173-174`) y la venta queda en Odoo sin su pago. Hay que confirmarlo antes
  de portar: reproducir el comportamiento actual sería reproducir el defecto.

### 4.2 Diseño

**Un solo job, una sola cola, un solo proceso.** `SincronizarConOdoo` en la cola `odoo-sync`, con un supervisor de
Horizon de **un proceso**. La garantía de «un único dueño» es esa: no hay dos workers que puedan tomar la misma
venta. No hace falta candado distribuido.

**Bandeja de salida transaccional.** `odoo_sync_outbox`:

| Columna | Uso |
|---|---|
| `kind` | `sale` (único valor en el primer corte) |
| `subject_id` | la venta; único `(tenant_id, kind, subject_id)` |
| `idempotency_key` | `sales.request_id`, literal |
| `state` | `pending`, `processing`, `synced`, `failed` |
| `progress jsonb` | ids ya obtenidos en Odoo: contacto, productos, pedido, pagos hechos, movimientos hechos |
| `attempts`, `next_at`, `locked_at`, `last_error` | reintentos; `last_error` redactado |

1. La fila se inserta **en la misma transacción que la venta**. No existe venta sin su fila; ya no depende de un
   `after()` que puede no correr.
2. Tras el commit se despacha el job. Si el despacho se pierde, un comando agendado cada minuto
   (`odoo:relevar`, sin solaparse) vuelve a despachar las `pending` vencidas y las `processing` abandonadas. Es el
   mismo patrón del relevo de reconstrucción que ya existe en el scaffold (`scaffold:docs/superpowers/arquitectura/nucleo-v6.md:108-129`);
   se reutiliza el patrón, no la tabla.
3. El job toma la fila con `SELECT … FOR UPDATE SKIP LOCKED`, ejecuta los pasos que falten según `progress`,
   y guarda el avance paso a paso. Un reintento no repite lo que ya quedó hecho.
4. **Las claves de idempotencia en Odoo no cambian de formato**: `request_id`, `request_id-método`,
   `request_id-stock-i`. Es lo que permite que una venta que el proceso viejo dejó a medias la termine el nuevo sin
   duplicar. Cambiar el formato en la migración duplicaría pedidos.
5. Reintentos: la cola no reintenta (`tries = 1`); los administra la bandeja con la política actual (8 intentos,
   `60 s × 2^(n−1)`, tope 1 hora). Al agotarse: `failed`, visible en Filament con una acción «reintentar» que deja
   registro.
6. Se conserva la regla de no reenviar un `create` dentro del mismo intento, y la redacción de RUT, correos y
   montos en los errores (`lib/odoo/sync.ts:63-75`).
7. Dinero hacia Odoo: hoy se multiplica por 100 y se divide por 100 (`lib/odoo/sync.ts:138`, `:154`, `:166`;
   `lib/odoo/sales.ts:62`). En PHP se envía el entero de pesos directo y la cantidad como milésimas convertidas a
   cadena decimal exacta (`"0.350"`), sin pasar por `float`.
8. El host de Odoo sale solo de la configuración del servidor, como hoy (`lib/odoo/config.ts:46`); nada del cliente
   ni de la fila decide a qué URL se conecta.

**Riesgo residual, sin maquillar.** Con un solo worker la carrera entre dos procesos desaparece. Queda el caso en
que Odoo crea el registro y la respuesta se pierde: el reintento busca primero y lo encuentra. Lo que no queda
cubierto es que alguien levante un segundo Horizon por error: sin restricción única en Odoo, eso duplica. El compose
fija un solo contenedor de worker y el runbook lo prohíbe; no hay defensa técnica más allá.

### 4.3 Qué pasa con el barrido en Node

- Mientras Next siga en producción, **es el único dueño**. Laravel arranca con la cola `odoo-sync` detenida.
- En el corte: se apaga la sincronización del proceso viejo (`ODOO_SYNC_OWNER=none`, del PR #4:
  `pr4:lib/odoo/owner.ts:18-22`, que apaga el barrido en `pr4:instrumentation.ts:11` y el primer intento en
  `pr4:app/api/pos/route.ts:149`), se espera a que no haya intentos en vuelo, se importa, y recién entonces se
  enciende Horizon. **Nunca los dos a la vez.**
- Al retirar Next se borran `instrumentation.ts`, `lib/odoo/sweep.ts`, `lib/odoo/sweep-db.ts` y el resto de
  `lib/odoo/` con él. No queda ningún proceso Node hablando con Odoo.

### 4.4 Brecha con la especificación que este diseño no cierra

La especificación declara a Odoo «único sistema maestro de inventario, contabilidad y DTE». El POS lleva su propio
stock y solo informa ventas; devoluciones, anulaciones, compras y ajustes hacen divergir el stock entre ambos. El
primer corte **mantiene la paridad con lo de hoy** (solo ventas) para no mezclar una reescritura con un cambio de
alcance. `kind` deja espacio para `return` y `void`. Enviarlos es **1 plan más, fuera de la cuenta**, y necesita una
decisión del dueño sobre qué sistema manda en el stock.

---

## 5. Firma HMAC desde un navegador

### 5.1 El problema

La especificación pide que el gateway verifique una firma HMAC por petición. HMAC exige un secreto compartido, y un
navegador no puede traer uno de fábrica: todo lo que viaja en el JavaScript es público. El gateway que existe usa
**un único secreto estático** leído de un archivo (`scaffold:gateway-go/internal/config/config.go:101-111`,
`scaffold:gateway-go/internal/auth/hmac.go:27-37`): sirve para un servidor que llama a otro, no para una caja.
Además, su cadena firmada no lleva nonce (`scaffold:gateway-go/internal/auth/hmac.go:117`) y recuerda las firmas por
`t + firma` (`:127`): dos peticiones idénticas en el mismo segundo, por ejemplo dos lecturas del catálogo, la segunda
se rechazaría como repetición.

### 5.2 Esquema: claves derivadas, por dispositivo y por turno

Una clave maestra `K_gw` (32 bytes o más, en un archivo de secreto) que conocen **solo** el gateway y Laravel. De
ella se derivan claves que sí pueden entregarse a un navegador, porque cada una vale para un solo equipo o un solo
turno:

```
clave_dispositivo = HMAC-SHA256(K_gw, "dev|v1|" tenant "|" device_id)
clave_sesion      = HMAC-SHA256(K_gw, "ses|v1|" tenant "|" device_id "|" session_id "|" exp)
```

El gateway **no guarda nada por dispositivo ni por sesión**: recalcula la clave a partir del identificador que
viene en la petición. No necesita Redis ni base de datos.

**Flujo.**

1. **Enrolamiento (una vez por equipo).** En Filament, un administrador crea la caja y genera un código de un solo
   uso que vence en 10 minutos. En el equipo, `POST /devices/enroll {code}` (única ruta sin firma, con límite de
   tasa estricto) devuelve `device_id` y `clave_dispositivo`. El navegador la importa con WebCrypto como clave HMAC
   **no extraíble**, la guarda en IndexedDB y descarta los bytes.
2. **Ingreso del cajero.** `POST /sessions {username, pin}`, firmado con la clave del dispositivo. Laravel verifica
   el PIN (Argon2id) y devuelve `session_id`, `exp` (12 horas como máximo) y `clave_sesion`, importada también como
   no extraíble, solo en memoria de la pestaña.
3. **Cada petición.**

   ```
   X-Hefesto-Key: s.v1.<tenant>.<device>.<session>.<exp>          (todo público)
   X-Hefesto-Gateway-Signature: t=<unix>,n=<nonce 128 bits>,v2=<hex>
   firma = HMAC-SHA256(clave, t "." n "." key_id "." MÉTODO "." RequestURI "." hex(sha256(cuerpo)))
   ```

**Quién verifica qué.**

| Verifica | Gateway Go | Laravel |
|---|---|---|
| Forma de la cabecera, `exp` no vencido | Sí | — |
| Deriva la clave y compara la firma en tiempo constante | Sí | **No** (una sola implementación) |
| Reloj dentro de ±300 s (`scaffold:docs/superpowers/arquitectura/nucleo-v6.md:394`) | Sí | — |
| Repetición: `(key_id, nonce)` visto en la ventana | Sí, en memoria | — |
| Límite de tasa por IP y `/64` (`scaffold:gateway-go/internal/ratelimit/ratelimit.go:45-46`), y además por `device_id` | Sí | — |
| Tamaño del cuerpo | Sí | — |
| Borra `X-Hefesto-Tenant/Device/Session` entrantes y las escribe él | Sí | — |
| La petición vino del gateway (secreto de salto en una cabecera, comparado en tiempo constante) | — | Sí |
| La sesión existe, no venció ni fue revocada; dispositivo y cajero activos | — | Sí |
| El tenant de la sesión coincide con el de la cabecera; fija el tenant en la transacción | — | Sí |
| Permisos, reglas de negocio, idempotencia, recálculo de totales | — | Sí |

El gateway no sabe si un turno se cerró: acepta la firma hasta `exp`. Laravel sí lo sabe y rechaza. Ese reparto es
deliberado: el gateway queda sin estado.

«Sin estado» aquí significa sin cookie ni sesión de servidor web. La fila de `pos_sessions` es estado de
autorización y existe; decir lo contrario sería falso.

### 5.3 Qué protege

- **Robo de credencial reutilizable.** No viaja ningún token que sirva dos veces. Copiar una petición desde las
  herramientas del navegador, un log o un proxy da una firma que vale para esa petición, una vez, durante minutos.
- **Repetición y alteración** de una petición capturada.
- **CSRF.** No hay credencial ambiental; otro sitio no puede firmar.
- **Uso de las credenciales del cajero desde otro equipo.** El PIN solo no alcanza: hace falta la clave del
  dispositivo, que no se puede leer desde JavaScript.
- **Fuerza bruta y ruido**, frenados antes de llegar a PHP.
- **Identidad en la auditoría**: cada operación queda atada a persona, equipo y tenant, no a una huella de token
  (`lib/auditoria.ts:27-31`).

### 5.4 Qué NO protege

- **XSS en el origen de la caja.** Un script inyectado no puede extraer la clave, pero puede **usarla** para firmar
  lo que quiera mientras la pestaña esté abierta. La defensa real es otra: CSP estricta, cero scripts de terceros y
  fuentes servidas desde el propio host (hoy `app/globals.css:1` importa fuentes de Google).
- **El momento de la entrega.** Las dos claves viajan una vez dentro de una respuesta TLS. Quien termine TLS
  (Cloudflare, Caddy) o una extensión instalada en ese navegador las ve en ese instante.
- **Un equipo comprometido, una extensión maliciosa o el propio cajero.**
- **No autentica «la aplicación oficial».** Cualquier programa que complete el enrolamiento firma igual que la caja.
- **Fuga de `K_gw`.** Quien la tenga fabrica firmas de cualquier tenant; le falta un `session_id` vivo para pasar
  Laravel, y esos identificadores viajan en claro en cada petición. `K_gw` es la llave del sistema. Rotarla es
  pasar a `v2` y reenrolar los equipos.
- **Borrado de datos del navegador**: se pierde la clave del dispositivo y hay que reenrolar.

### 5.5 Alternativa que se descarta, y cuándo reconsiderarla

Par de claves ECDSA P-256 generado en el navegador como no extraíble, registrando solo la pública (al estilo DPoP).
Elimina la entrega del secreto, que es la debilidad más seria del esquema. Se descarta ahora porque la
especificación dice HMAC, el gateway ya lo implementa y la verificación asimétrica obliga a que el gateway consulte
una clave pública por equipo, es decir, a darle estado. Si el POS pasa del piloto a varios locales, vale reabrirlo.

### 5.6 Cambios que esto exige en `hefesto-gw`

Modo de clave derivada, formato `v2` con nonce y `key_id` en la cadena firmada, límite por dispositivo, lista de
rutas sin firma, cabeceras de identidad hacia el upstream y secreto de salto. El proxy ya borra las cabeceras
`X-Forwarded-*` entrantes (`scaffold:gateway-go/internal/proxy/proxy.go:24-28`), pero no las `X-Hefesto-*`. Es 1
plan en `hefesto-scaffold`. Además, el gateway **no está cableado en ningún despliegue**
(`scaffold:docs/superpowers/arquitectura/nucleo-v6.md:10`): el POS sería su primer uso real.

---

## 6. Plan por etapas, sin apagón

Unidad: planes sellados de 6 tareas o menos.

### 6.1 Planes compartidos (sirven a todos los sistemas Laravel; los tres son prerrequisito)

| Plan | Repo | Contenido |
|---|---|---|
| C1 `nucleo-vectores-canonicos` | `hefesto-scaffold` | El plan 1 del informe del puente, ampliado con la suite de caja: línea, totales, cuadratura de pagos, vuelto, porción y prorrateo. Parte de los vectores que ya usa el Wasm (`scaffold:core-rs/npm/core-wasm/test/vectores-venta.mjs`) |
| C2 `hefesto-chile-php` | repo del paquete PHP | El plan 2 del informe del puente (RUT, IVA, índice ciego) más la aritmética de caja. Atención: el crate usa `i128` como intermedio (`scaffold:core-rs/crates/hefesto-chile/src/checkout.rs:4-6`) y la imagen de producción no trae `bcmath` ni `gmp` (`puente-laravel-nucleo-20261114.md` §2). `porción(monto, parte, total)` desborda 64 bits con montos y cantidades grandes: hay que acotar las entradas y descomponer la división, con vectores en los bordes |
| C3 `gateway-claves-derivadas` | `hefesto-scaffold` | Sección 5.6 |

Nombre por resolver antes de C2: la especificación dice `Hefesto\Chile` y paquete `hefesto-php`; el informe del
puente propuso `hefesto/laravel-nucleo` con `Hefesto\Nucleo\Chile`. **Ninguno existe**: no hay repositorio del
paquete en `~/Dev/personal` ni aparece el espacio de nombres en `hefesto-scaffold`. Este documento usa el de la
especificación.

### 6.2 Planes del POS, en orden

| # | Plan | Contenido (≤ 6 tareas) | Depende de |
|---|---|---|---|
| P1 | Esqueleto y tenant | Proyecto Laravel generado con el scaffold (`--db=postgres`, `scaffold:generador/Consola/ComandoNew.php:124`); Next se mueve intacto a `legacy-next/` y sigue construyendo su imagen; tenant en transacción, rol de base sin `BYPASSRLS`, test de fallo cerrado; separación de superficies `api`/`admin`/`worker` (sección 8.3); CI | — |
| P2 | Modelo y venta | Migraciones con RLS y restricciones; turnos y movimientos de efectivo; `RegistrarVenta` con bloqueos por fila; contadores; guion dorado diferencial contra `act()` | P1, C2 |
| P3 | Resto de la caja | Devolución con `net_total`, anulación, fiado y abonos, ventas en espera, auditoría | P2 |
| P4 | Dominio de backoffice | Ajuste y conteo de stock, compras, recepción con costo promedio en enteros (hoy `Math.round` sobre flotantes, `lib/advanced.ts:24`), pagos a proveedor | P2 |
| P5 | API pública | Las 20 rutas, Data classes y tipos generados, enrolamiento, sesiones, idempotencia, códigos de error, verificación del salto del gateway, tests de contrato nuevos | P3, C3 |
| P6 | Conector Odoo en PHP | Cliente JSON-2 (`lib/odoo/client.ts:33`), contactos, productos, pedido, pagos, stock; Odoo falso portado de `tests/odoo/_fake-odoo.mjs`; resolver el caso de la tarjeta (4.1) | P2 |
| P7 | Bandeja y job | `odoo_sync_outbox`, job único, relevo agendado, reintentos, redacción de errores, Horizon con un proceso | P6 |
| P8 | Filament: maestros | Productos, clientes (con cifrado e índice ciego), proveedores, usuarios y roles, cajas y dispositivos | P4 |
| P9 | Filament: operación | Ventas, cierres, inventario, compras, reportes, auditoría, sincronización con Odoo, exportaciones auditadas | P8, P7 |
| P10 | Caja, parte 1 | Astro estático con isla React; cliente HTTP firmado con WebCrypto; Wasm; enrolamiento, ingreso, turno, venta, cobro, comprobante | P5 |
| P11 | Caja, parte 2 | Devolución, anulación, abonos, en espera, recuperación de pestaña, estado de sincronización, accesibilidad y teclado, CSP | P10 |
| P12 | Migración de datos | Importador, oráculo Node, conciliación, ensayo con copia real en el servidor | P3, P4, P7 |
| P13 | Infraestructura | Imágenes, compose endurecido con las islas de red (sección 8), secretos, entradas, prueba de humo, runbook | P7, P11 |
| P14 | Ensayo, corte y retiro | Jornada simulada completa, ensayo general de migración, corte, observación, borrado de `legacy-next/` | P12, P13 |

**Total: 14 planes del POS + 3 compartidos = 17.**

Carriles que pueden ir en paralelo una vez cerrado P2: {P3 → P5 → P10 → P11}, {P4 → P8 → P9}, {P6 → P7}.

### 6.3 Etapas y por qué no hay apagón

| Etapa | Planes | Qué corre en producción |
|---|---|---|
| 0 | Arreglos mínimos a Next (6.5) | Next, como hoy |
| 1 | C1, C2, C3, P1 | Next |
| 2 | P2 a P9 | Next. Laravel solo existe en CI y en un entorno de ensayo con datos sintéticos |
| 3 | P10, P11 | Next. La caja nueva se usa contra el entorno de ensayo |
| 4 | P12, P13 | Next. Ensayos de migración con copias reales dentro del servidor |
| 5 | P14, primera mitad | Next. Jornada simulada en el sistema nuevo; ensayo general |
| 6 | P14, corte | Entre turnos, con la caja cerrada: `ODOO_SYNC_OWNER=none` → esperar → exportar → importar → conciliar → encender Horizon → apuntar Caddy → enrolar equipos → abrir turno |
| 7 | P14, retiro | Laravel. El contenedor Next queda detenido y su fila congelada durante la observación |

Durante las etapas 0 a 5 el negocio opera sobre Next sin ningún cambio. No hay convivencia de dos sistemas
escribiendo: por eso no hace falta sincronizarlos.

**La parte que no es bonita.** El corte necesita la caja cerrada (minutos, entre turnos) y es de **un solo
sentido**. Hasta el paso «abrir turno» se puede abortar sin daño: se vuelve a encender la sincronización de Next y
nadie se enteró. Después de la primera venta nueva, volver a Next es perder o reingresar a mano lo vendido. La
mitigación no es técnica: son los ensayos de la etapa 4 y la jornada simulada de la etapa 5. Propuesta de criterio
de observación, que el dueño ajusta: dos semanas o 200 ventas, sin ventas en `failed` atribuibles al cambio, sin
duplicados en Odoo por `client_order_ref`, cierres sin diferencias nuevas.

### 6.4 Qué se reutiliza

| Qué | Cómo sirve |
|---|---|
| `act()` y sus funciones derivadas (`lib/pos.ts:181-201`, `lib/advanced.ts:3-28`) | **Oráculo.** Un guion fijo de acciones se ejecuta en Node y en PHP y se comparan los estados normalizados. Es la reutilización más valiosa: convierte 19 ramas sin especificación en una prueba ejecutable. Las diferencias esperadas se declaran una a una (redondeos en los empates, `scaffold:core-rs/crates/hefesto-chile/src/sale.rs:4-10`) |
| Tests de dominio (`tests/pos.test.mjs`, `advanced.test.mjs`, `money.test.mjs`, `rut.test.mjs`) | Lista de casos a portar a Pest; no corren tal cual |
| Aritmética de `lib/money.ts:12-24` | Ya es entera y mitad hacia arriba: misma regla que `saleLineTotal`. El caso 0,35 kg × $1.290 = 452 ya está como vector en el núcleo (`scaffold:core-rs/npm/core-wasm/test/venta-paridad.test.mjs`) |
| Binding Wasm de caja | Hecho y fusionado en `develop` (`354c6ee`): `saleLineTotal`, `saleTotals`, `saleCheckPayments`, `saleChangeDue`, `saleAllocate`, `salePortion` (`scaffold:core-rs/crates/hefesto-wasm-bindings/src/checkout.rs:52-101`). El plan A4 del diseño anterior ya no hace falta |
| Tests del conector (`tests/odoo/`, 15 archivos) y `_fake-odoo.mjs` | Especificación del comportamiento frente a Odoo; el Odoo falso se porta |
| Tests de contrato del PR #4 (`pr4:tests/contract/contrato.mjs:94-321`) | **Caracterización, no red de seguridad.** Hablan con `GET`/`POST /api/pos`, que desaparece: no pueden correr contra Laravel. Sirven como lista de comportamientos a conservar: venta deja pendiente la sincronización (`:230`), las demás acciones no (`:262`), repetir `request_id` no duplica (`:272`), límite de tasa antes de autenticar (`:321`) |
| `ODOO_SYNC_OWNER` (`pr4:lib/odoo/owner.ts`) | Imprescindible para el corte (4.3) |
| Interfaz: `app/globals.css` y el marcado de la pestaña de venta | Base visual de la isla. El componente no se reutiliza entero: mezcla caja y backoffice y calcula saldos |
| `lib/recovery.ts` | La idea y la clave de `sessionStorage`; pierde el campo `version` |
| Patrón de relevo del scaffold | Para `odoo:relevar` |

### 6.5 Qué del PR #4 se conserva y qué se descarta

**Se conserva**, llevado a `main` como arreglo de Next (son 3 piezas, 1 plan chico que ya está escrito):

- `ODOO_SYNC_OWNER`: `pr4:lib/odoo/owner.ts`, su test `pr4:tests/odoo/owner.test.mjs`, y las dos compuertas
  (`pr4:instrumentation.ts:11`, `pr4:app/api/pos/route.ts:149`), **quitando el valor `astro`**.
- Endurecimiento de autenticación: `pr4:lib/auth.ts:38-48` y los commits `7cc88c7` y `c2afe17`. Next sigue en
  producción durante toda la reescritura; cerrar variantes de ruta sin token no puede esperar 17 planes.
- `tests/contract/contrato.mjs` y `_impl-next.mjs`, corriendo contra Next en CI, junto con `tests/integration/`.

**Se descarta:**

- `pr4:astro.config.mjs`, `pr4:astro/` completo (endpoint SSR `pages/api/pos.ts`, `middleware.ts`, `server/after.ts`,
  `server/sweep-start.ts`, `server/methods.ts`).
- `pr4:tests/contract/_impl-astro.mjs`, `astro.test.mjs`, `paridad.test.mjs`, `arranque.test.mjs`;
  `pr4:tests/http/astro.test.mjs`; `pr4:tests/astro-after.test.mjs`.
- Las dependencias de Astro en `package.json` y las 2.266 líneas de `pnpm-lock.yaml`.
- La sección de convivencia Next/Astro del runbook.
- `pr4:lib/security-headers.ts` solo vale si Next lo sigue usando; como módulo compartido con Astro, no.

El PR #4 no se fusiona como está: se cierra y se abre uno reducido con lo conservado.

### 6.6 Comparación de costo, sin maquillar

| | Camino anterior (Astro SSR + servidor TypeScript) | Este camino (especificación v2026.11) |
|---|---|---|
| Planes para dejar Next | 3 | 17 (14 + 3 compartidos) |
| Con núcleo conectado | 5 | 17 (ya incluido) |
| Lógica de dinero | No se toca | Se reescribe en PHP |
| Conector Odoo (1.173 líneas, 2.903 de tests) | No se toca | Se reescribe |
| Tests que siguen corriendo | 164 de 167 | Ninguno tal cual; todos sirven de especificación |
| Vuelta atrás | Cambiar la etiqueta de imagen | Ninguna tras la primera venta |
| Riesgo sobre el dinero | Bajo | Alto |
| Contenedores residentes | 2 | 8, más Odoo (sección 8) |

Es **entre 3,4 y 5,7 veces** el número de planes, y con la línea base de 27 % de planes aprobados a la primera, cada
plan son varias rondas. El diseño anterior había estimado esta opción en 14 a 18; la cifra se mantiene, con el
gateway, la firma, RLS y las islas de red incluidos y el binding Wasm ya descontado.

Lo que se compra con ese costo, que el camino barato no daba: identidad por cajero y por equipo; fin del token
compartido y de la entrega de todos los datos personales a quien lo tenga (Ley 21.719); más de una caja sin
bloqueo global; backoffice con roles; modelo de datos consultable; sincronización que no reescribe la tienda entera
en cada intento. El camino de 3 planes no resolvía ninguno de esos y dejaba al POS como excepción permanente.

Los 3 planes compartidos se pagan una vez: el siguiente sistema Laravel no los repite.

---

## 7. Lo que NO se debe construir

1. **Ningún endpoint REST para backoffice**: productos, precios, clientes, proveedores, compras, usuarios, reportes,
   cierres, auditoría, configuración. Solo Filament.
2. **Ninguna pantalla React para administración**, ni isla React dentro de Filament.
3. **Ningún microservicio de sincronización.** Un job, una cola, un proceso de Horizon.
4. **Ni Kafka, ni bus de eventos, ni event sourcing, ni CQRS.** Una tabla de bandeja de salida.
5. **Ningún candado distribuido** para Odoo: lo reemplaza tener un solo worker.
6. **Ningún modo sin conexión** con cola local y resolución de conflictos (ni CRDT; el propio núcleo lo dejó
   pendiente de decisión, `scaffold:docs/superpowers/arquitectura/nucleo-v6.md` §6). Se conserva la recuperación de
   pestaña. Hoy sin conexión no se opera (`app/page.tsx:23`) y así sigue.
7. **Ningún FFI, extensión nativa, Wasm en PHP ni daemon del núcleo.** PHP nativo con vectores.
8. **Ninguna doble escritura** entre la fila JSON y las tablas, **ni exportador inverso**.
9. **Ningún Redis para el gateway** mientras haya una sola instancia: límite de tasa y anti-repetición en memoria,
   como ya están.
10. **Ni OAuth, ni OIDC, ni JWT con refresco, ni servidor de identidad.** Enrolamiento, PIN y clave derivada.
11. **Ni GraphQL, ni WebSockets, ni SSE.** El estado de sincronización se consulta.
12. **Ningún saldo materializado** de clientes, proveedores o caja: se suman al consultar.
13. **Ningún motor de permisos propio**: políticas de Laravel y los roles del scaffold.
14. **Ningún SDK publicado de la API**: tipos generados y un cliente `fetch` de un archivo.
15. **Ni DTE, ni boleta electrónica, ni desglose de IVA** en esta migración. Hoy los precios son finales y el
    comprobante es interno (`app/page.tsx:62`, `:65`). La tolerancia de ±1 peso no tiene respaldo normativo
    (`scaffold:docs/superpowers/arquitectura/nucleo-v6.md:497-508`).
16. **Ni multi-sucursal, ni traspasos, ni listas de precio por local.** El `tenant_id` y `pos_registers` dejan el
    espacio; no se construye nada encima.
17. **Ningún repositorio nuevo para el POS**: mismo repo, con Next en `legacy-next/` hasta el retiro.
18. **Ni Kubernetes, ni Swarm, ni malla de servicios, ni proxy de salida genérico.** Un `docker-compose.yml`.
19. **Ninguna reescritura de `components/ui/`**: son 61 archivos sin uso (radiografía del diseño anterior, §1.1); se
    borran.
20. **Ninguna sincronización de devoluciones, anulaciones o compras con Odoo** dentro de esta cuenta (4.4).
21. **Ninguna normalización propia de correo o teléfono** para los índices ciegos: entra primero al núcleo.

---

## 8. Implementación: despliegue endurecido (especificación §3)

Hoy son 2 servicios en 2 redes planas, sin `read_only`, sin `cap_drop` y sin usuario explícito en el compose
(`docker/docker-compose.yml:1-60`), con una `DATABASE_URL` que usa `$(cat …)` que Compose no ejecuta (`:29`).

### 8.1 Qué servicio va en cada red

| Servicio | Imagen | `net-public-edge` | `net-api-core` | `net-private-admin` | `net-data-vault` | `net-workers` |
|---|---|---|---|---|---|---|
| `edge` (Caddy + Astro estático dentro) | Caddy con `dist/` copiado | ● | | | | |
| `gateway` (`hefesto-gw`) | `distroless/static`, `nonroot` (`scaffold:gateway-go/Dockerfile:11-15`) | ● | ● | | | |
| `pos-api` (Laravel, superficie `api`) | imagen única del POS | | ● | | ● | |
| `pos-admin` (Laravel, superficie `admin`) | la misma | | | ● | ● | |
| `odoo` | fuera de este compose si ya existe | | | ● | | |
| `pos-worker` (Horizon, superficie `worker`) | la misma | | | ● (solo para llegar a Odoo) | ● | ● |
| `pos-scheduler` (relevo agendado) | la misma | | | | ● | ● |
| `postgres` | `postgres:16-alpine` (la actual, `docker/docker-compose.yml:3`) | | | | ● | |
| `redis` | por fijar | | | | ● | |
| `pos-migrate` (perfil `ops`, no residente) | la misma | | | | ● | |

Lo que este reparto garantiza: Astro y Caddy no alcanzan a Laravel sin pasar por el gateway; el gateway no ve
Postgres ni Redis; `pos-api` no ve Odoo ni Filament; `pos-admin` no es alcanzable desde la red pública; los workers
no publican puertos.

Astro no es un servicio: el POS es una isla estática y sus archivos van dentro de la imagen de `edge`. Un
contenedor Node para servir HTML estático sería un proceso más que endurecer sin ganar nada.

### 8.2 `docker-compose.yml`

Etiquetas y digests **por fijar** al sellar el plan; no invento versiones. Las claves son de Compose v2 y hay que
validarlas con `docker compose config` en el host rootless.

```yaml
x-endurecido: &endurecido
  restart: unless-stopped
  read_only: true
  cap_drop: ["ALL"]
  security_opt: ["no-new-privileges:true"]
  pids_limit: 256

x-tmp: &tmp "/tmp:rw,noexec,nosuid,nodev,size=64m,mode=1777"

x-laravel: &laravel
  <<: *endurecido
  image: ghcr.io/buguenocesar92/hefesto-pos-app@sha256:POR_FIJAR
  user: "1000:1000"
  environment: &laravel-env
    APP_ENV: production
    LOG_CHANNEL: stderr
    DB_HOST: postgres
    DB_USERNAME: pos_app
    DB_PASSWORD_FILE: /run/secrets/db_app_password
    REDIS_HOST: redis
    REDIS_PASSWORD_FILE: /run/secrets/redis_password
    APP_KEY_FILE: /run/secrets/app_key
    APP_CONFIG_CACHE: /app/bootstrap/cache/config.php
    APP_ROUTES_CACHE: /app/bootstrap/cache/routes.php
    VIEW_COMPILED_PATH: /app/storage/framework/views
  tmpfs: &laravel-tmpfs
    - *tmp
    - "/run:rw,noexec,nosuid,nodev,size=1m"
    - "/app/bootstrap/cache:rw,noexec,nosuid,nodev,size=16m,uid=1000,gid=1000,mode=0700"
    - "/app/storage/framework:rw,noexec,nosuid,nodev,size=64m,uid=1000,gid=1000,mode=0700"
    - "/app/storage/logs:rw,noexec,nosuid,nodev,size=8m,uid=1000,gid=1000,mode=0700"
    - "/config:rw,noexec,nosuid,nodev,size=1m,uid=1000,gid=1000"
    - "/data:rw,noexec,nosuid,nodev,size=8m,uid=1000,gid=1000"

services:
  edge:
    <<: *endurecido
    image: ghcr.io/buguenocesar92/hefesto-pos-edge@sha256:POR_FIJAR   # Caddy + dist/ de Astro
    user: "1000:1000"
    ports: ["8443:8443"]                 # rootless: puerto alto; el 443 lo entrega el túnel o una regla del host
    tmpfs: [*tmp, "/config:rw,noexec,nosuid,nodev,size=1m,uid=1000,gid=1000"]
    volumes: ["edge_data:/data"]         # certificados; tmpfs si TLS termina antes
    networks: [net-public-edge]
    depends_on: [gateway]

  gateway:
    <<: *endurecido
    image: ghcr.io/buguenocesar92/hefesto-gw@sha256:POR_FIJAR
    user: "65532:65532"
    environment:
      HEFESTO_GW_LISTEN: ":8080"
      HEFESTO_GW_UPSTREAM: "http://pos-api:8080"
      HEFESTO_GW_MASTER_KEY_FILE: /run/secrets/gw_master_key      # variable nueva del plan C3
      HEFESTO_GW_HOP_SECRET_FILE: /run/secrets/gw_hop_secret      # variable nueva del plan C3
      HEFESTO_GW_TRUSTED_PROXIES: "POR_FIJAR"                     # subred de net-public-edge
    secrets: [gw_master_key, gw_hop_secret]
    networks: [net-public-edge, net-api-core]

  pos-api:
    <<: *laravel
    environment:
      <<: *laravel-env
      HEFESTO_SUPERFICIE: api
      GW_MASTER_KEY_FILE: /run/secrets/gw_master_key
      GW_HOP_SECRET_FILE: /run/secrets/gw_hop_secret
      BLIND_INDEX_KEY_FILE: /run/secrets/blind_index_key
    secrets: [app_key, db_app_password, redis_password, gw_master_key, gw_hop_secret, blind_index_key]
    networks: [net-api-core, net-data-vault]
    depends_on: {postgres: {condition: service_healthy}, redis: {condition: service_started}}

  pos-admin:
    <<: *laravel
    environment:
      <<: *laravel-env
      HEFESTO_SUPERFICIE: admin
      BLIND_INDEX_KEY_FILE: /run/secrets/blind_index_key
    tmpfs:
      - *tmp
      - "/run:rw,noexec,nosuid,nodev,size=1m"
      - "/app/bootstrap/cache:rw,noexec,nosuid,nodev,size=16m,uid=1000,gid=1000,mode=0700"
      - "/app/storage/framework:rw,noexec,nosuid,nodev,size=64m,uid=1000,gid=1000,mode=0700"
      - "/app/storage/logs:rw,noexec,nosuid,nodev,size=8m,uid=1000,gid=1000,mode=0700"
      - "/app/storage/app:rw,noexec,nosuid,nodev,size=128m,uid=1000,gid=1000,mode=0700"   # exportaciones y livewire-tmp
      - "/config:rw,noexec,nosuid,nodev,size=1m,uid=1000,gid=1000"
      - "/data:rw,noexec,nosuid,nodev,size=8m,uid=1000,gid=1000"
    secrets: [app_key, db_app_password, redis_password, blind_index_key]
    networks: [net-private-admin, net-data-vault]
    depends_on: {postgres: {condition: service_healthy}}

  pos-worker:
    <<: *laravel
    command: ["php", "artisan", "horizon"]
    environment:
      <<: *laravel-env
      HEFESTO_SUPERFICIE: worker
      ODOO_BASE_URL: "http://odoo:8069"
      ODOO_API_KEY_FILE: /run/secrets/odoo_api_key
    secrets: [app_key, db_app_password, redis_password, odoo_api_key]
    networks: [net-workers, net-data-vault, net-private-admin]
    deploy: {replicas: 1}                # un solo dueño de Odoo; nunca escalar
    depends_on: {postgres: {condition: service_healthy}, redis: {condition: service_started}}

  pos-scheduler:
    <<: *laravel
    command: ["php", "artisan", "schedule:work"]
    environment: {<<: *laravel-env, HEFESTO_SUPERFICIE: worker}
    secrets: [app_key, db_app_password, redis_password]
    networks: [net-workers, net-data-vault]

  pos-migrate:
    <<: *laravel
    profiles: ["ops"]
    restart: "no"
    command: ["php", "artisan", "migrate", "--force"]
    environment: {<<: *laravel-env, HEFESTO_SUPERFICIE: worker, DB_USERNAME: pos_owner,
                  DB_PASSWORD_FILE: /run/secrets/db_owner_password}
    secrets: [app_key, db_owner_password]
    networks: [net-data-vault]

  postgres:
    <<: *endurecido
    image: postgres:16-alpine@sha256:POR_FIJAR
    user: "70:70"
    environment:
      POSTGRES_DB: hefesto_pos
      POSTGRES_USER: pos_owner
      POSTGRES_PASSWORD_FILE: /run/secrets/db_owner_password
    tmpfs: [*tmp, "/var/run/postgresql:rw,noexec,nosuid,nodev,size=1m,uid=70,gid=70"]
    volumes: ["pg_data:/var/lib/postgresql/data"]
    secrets: [db_owner_password]
    healthcheck: {test: ["CMD-SHELL", "pg_isready -U pos_owner -d hefesto_pos"], interval: 10s, timeout: 5s, retries: 5}
    networks: [net-data-vault]

  redis:
    <<: *endurecido
    image: redis@sha256:POR_FIJAR
    user: "999:999"
    command: ["redis-server", "/run/secrets/redis_conf"]     # requirepass, sin persistencia
    tmpfs: [*tmp, "/data:rw,noexec,nosuid,nodev,size=256m,uid=999,gid=999"]
    secrets: [redis_conf]
    networks: [net-data-vault]

networks:
  net-public-edge: {}
  net-api-core: {internal: true}
  net-private-admin: {internal: true}
  net-data-vault: {internal: true}
  net-workers: {internal: true}

volumes:
  pg_data: {}
  edge_data: {}

secrets:
  app_key:           {file: /etc/hefesto-pos/secrets/app_key}
  db_owner_password: {file: /etc/hefesto-pos/secrets/db_owner_password}
  db_app_password:   {file: /etc/hefesto-pos/secrets/db_app_password}
  redis_password:    {file: /etc/hefesto-pos/secrets/redis_password}
  redis_conf:        {file: /etc/hefesto-pos/secrets/redis.conf}
  gw_master_key:     {file: /etc/hefesto-pos/secrets/gw_master_key}
  gw_hop_secret:     {file: /etc/hefesto-pos/secrets/gw_hop_secret}
  blind_index_key:   {file: /etc/hefesto-pos/secrets/blind_index_key}
  odoo_api_key:      {file: /etc/hefesto-pos/secrets/odoo_api_key}
```

Notas sobre el archivo:

- Ningún servicio monta `docker.sock` ni usa `privileged`. Ninguna contraseña va en variables: todo es `*_FILE`.
  Laravel no lee `*_FILE` por sí solo: lo resuelve un cargador en `config/` que falla al arrancar si el archivo
  falta o está vacío (falla cerrado), igual que ya hace el POS con `readSecret` (`middleware.ts:162`).
- **Redis sin persistencia es correcto aquí**: la verdad de la sincronización está en `odoo_sync_outbox` en
  Postgres. Si Redis se reinicia, el relevo agendado vuelve a despachar. Un volumen menos que respaldar.
- El rol `pos_app` (sin `BYPASSRLS`) lo crea una migración inicial ejecutada como `pos_owner`.
- `pos-worker` con `replicas: 1` es la garantía del dueño único de Odoo (sección 4.2).
- Octane o FrankenPHP clásico se decide en P13; con Octane hay que confirmar que su archivo de estado cae en
  `storage/logs` (**no verificado**; por eso esa ruta va en tmpfs).

### 8.3 El mismo proyecto Laravel como dos servicios, sin duplicar código

Una imagen, un repositorio, un solo árbol `app/`. Lo que cambia entre contenedores es una variable:
`HEFESTO_SUPERFICIE = api | admin | worker`.

| | `api` | `admin` | `worker` |
|---|---|---|---|
| Rutas `/api/v1/*` | registradas | **no existen** | no |
| Panel Filament, Livewire, sesión web, CSRF | **no se registran** | registrados | no |
| Middleware de firma del gateway | sí | no | no |
| Horizon y planificador | no | no | sí |
| Modelos, políticas, acciones de dominio, `Hefesto\Chile`, RLS | compartidos | compartidos | compartidos |

- El registro condicional vive en un solo lugar (el proveedor de rutas y la lista de proveedores). Un valor
  ausente o desconocido **aborta el arranque**: nunca «registra todo por si acaso».
- Las reglas de negocio son clases de acción (`RegistrarVenta`, `RegistrarDevolucion`, `RecibirCompra`…) que
  llaman tanto el controlador REST como la acción de Filament. Ahí está la no-duplicación: el controlador y el
  recurso Filament son adaptadores delgados.
- Dos pruebas obligatorias en CI: con `api`, `GET /admin` da 404 y no hay ruta de Livewire; con `admin`,
  `POST /api/v1/pos/sales` da 404.
- Son **dos barreras independientes**: aunque la red se configure mal, `pos-api` no tiene el panel cargado; aunque
  la variable se configure mal, `pos-admin` no es alcanzable desde la red pública.
- Las cachés de configuración y rutas **no pueden ir horneadas en la imagen**, porque difieren por superficie: se
  generan al arrancar dentro del tmpfs de `bootstrap/cache`. Cuesta unos segundos por arranque.

### 8.4 Rutas temporales con raíz de solo lectura

| Ruta | Quién escribe | Montaje |
|---|---|---|
| `/tmp` | PHP (`sys_get_temp_dir`, subidas), Composer no aplica en ejecución | tmpfs |
| `/run` | archivos de PID y sockets, si el runtime los usa | tmpfs mínimo |
| `/app/bootstrap/cache` | `config.php`, `routes.php`, `services.php`, `packages.php`, eventos | tmpfs, generado al arrancar |
| `/app/storage/framework/views` | Blade compilado (Filament y Livewire lo usan intensamente) | tmpfs |
| `/app/storage/framework/cache`, `/sessions` | solo si algo cae al driver de archivos; caché y sesión van a Redis | tmpfs (cubierto por `storage/framework`) |
| `/app/storage/logs` | nada en régimen normal (`LOG_CHANNEL=stderr`); estado de Octane si se usa | tmpfs pequeño |
| `/app/storage/app` | exportaciones de Filament y `livewire-tmp` | tmpfs **solo en `pos-admin`**. Los archivos con datos personales viven en RAM y mueren con el contenedor |
| `/config`, `/data` | Caddy embebido en FrankenPHP (configuración autoguardada, bloqueos) | tmpfs; sin certificados porque escucha HTTP interno |
| `/var/run/postgresql` | socket de Postgres | tmpfs |
| `/data` de Redis | nada con persistencia apagada | tmpfs |
| `/data` de `edge` | certificados TLS de Caddy | **volumen**, no tmpfs, salvo que TLS termine antes |

`noexec` no rompe PHP: los `.php` compilados en tmpfs se leen con `include`, no se ejecutan como binarios. Sí
rompería cualquier herramienta que descargue y ejecute un binario en `/tmp`: no debe haber ninguna en ejecución.

Los nombres `APP_CONFIG_CACHE`, `APP_ROUTES_CACHE` y `VIEW_COMPILED_PATH` son de memoria: confirmarlos en el
`vendor/` de Laravel 13 (`scaffold:composer.json:22`) antes de sellar P13.

### 8.5 Donde la especificación choca consigo misma o con Docker

No lo escondo: cuatro puntos donde seguir la especificación al pie de la letra no funciona.

1. **Gateway y Redis.** §2 dice que el gateway limita «en Redis»; §3 dice que `net-data-vault` es «invisible para el
   gateway». No se pueden cumplir las dos. El gateway real limita en memoria
   (`scaffold:gateway-go/internal/ratelimit/ratelimit.go:28`) y no trae cliente Redis
   (`scaffold:gateway-go/go.mod`). Este diseño sigue a §3: sin Redis en el gateway. Con una sola instancia no se
   pierde nada.
2. **El backoffice no tiene por dónde entrar.** Un contenedor que solo está en redes `internal: true` no puede
   publicar un puerto ni abrir un túnel saliente. Para que Tailscale o `cloudflared` lleguen a `pos-admin` hace
   falta un contenedor puente con una pata en `net-private-admin` y otra en una red **no interna** de salida. Es una
   sexta red (`net-admin-tunnel`) que la especificación no nombra. No la puse en el compose porque es una
   desviación que debe aprobar el dueño; sin ella, Filament no es alcanzable.
3. **El worker y un Odoo externo.** Puse `pos-worker` también en `net-private-admin` porque es la única forma de
   llegar a Odoo si corre en el mismo host. Si Odoo está en otra máquina (**no verificado**: la URL sale del
   entorno, `lib/odoo/config.ts:46`), un worker en redes internas no tiene salida y hace falta la misma red de
   túnel del punto 2. `net-workers`, tal como está definida, no transporta nada: los workers no hablan entre sí;
   funciona como etiqueta.
4. **Secretos `0400` en modo rootless.** En Docker rootless el usuario del host se ve como `root` **dentro** del
   contenedor. Un archivo `0400` de ese usuario no lo puede leer el UID 1000 del contenedor. Hay que dejar los
   archivos con el UID subordinado que corresponde a cada servicio, una vez, en la instalación. **No verificado en
   el host de Contabo**; es la trampa más probable del primer despliegue.

Además: en rootless no se publica el puerto 443 sin un ajuste del host o un túnel delante; el compose publica 8443.

---

## 9. Riesgos y decisiones pendientes

| # | Riesgo | Nota |
|---|---|---|
| 1 | Regresión en dinero al reescribir `act()` en PHP | Mitigación: oráculo diferencial y vectores. No es absoluta: protege lo que el guion y los vectores cubren |
| 2 | Corte sin vuelta atrás | Sección 6.3 |
| 3 | Duplicados en Odoo | Dueño único en el corte; mismo formato de claves; un solo worker. Sin restricción única en Odoo, un segundo worker por error duplica |
| 4 | La firma no protege de XSS ni de un equipo comprometido | Sección 5.4 |
| 5 | `K_gw` compartida entre gateway y Laravel | Un solo secreto del que depende todo |
| 6 | Primer uso real de tres piezas a la vez: gateway, RLS en Laravel y paquete PHP del núcleo | Ninguna tiene hoy un consumidor en producción |
| 7 | Aritmética de 64 bits sin `bcmath` | Plan C2 |
| 8 | Pagos con tarjeta que hoy no llegarían a Odoo | Sección 4.1, por confirmar |
| 9 | Datos personales en los ensayos de migración | Solo dentro del servidor de producción |
| 10 | 8 contenedores residentes para un solo ingeniero | Es lo que pide §3; no se puede bajar sin incumplirla |
| 11 | Criptografía del núcleo sin revisión humana | Este diseño usa de ella solo HMAC para el índice ciego, replicado en PHP nativo |
| 12 | Durante 17 planes sigue en producción el token compartido y `GET /api/pos` con todos los datos | Por eso el endurecimiento del PR #4 va primero |

Decisiones que necesita el dueño antes de sellar P1:

1. Confirmar el costo: 17 planes y corte de un solo sentido.
2. La red de túnel para el backoffice (8.5, punto 2) y dónde corre Odoo (punto 3).
3. Si el cajero puede crear clientes en la caja (hoy sí; aquí no).
4. Si al cerrar turno se muestra el efectivo esperado antes de contar (hoy sí, `app/page.tsx:70`; aquí se mantiene).
5. Nombre del paquete PHP del núcleo (6.1).
6. Quién manda en el stock, POS u Odoo (4.4).
7. Umbrales del período de observación.

## 10. Lo que no quedó verificado

- No se ejecutó nada: ni tests del POS, ni el Wasm, ni el gateway, ni un contenedor.
- Los números de línea de `app/page.tsx` y `components/operations.tsx` apuntan a líneas de miles de caracteres: una
  cita identifica la línea, no la posición dentro de ella.
- Las líneas de `middleware.ts` (salvo `:6`, `:17-19`, `:80`, `:137`, `:162`, que comprobé) y la radiografía de
  tamaños vienen del diseño anterior.
- Que el endurecimiento del PR #4 esté completo: leí `lib/auth.ts`, `lib/odoo/owner.ts` y los títulos de los tests
  de contrato, no cada test.
- La existencia de una restricción única en Odoo sobre `client_order_ref`, el defecto de la tarjeta, la ubicación de
  Odoo, y el comportamiento de los secretos en el host rootless.
- Nombres de variables y claves de Laravel, Filament, Horizon, Octane y Compose de la sección 8.
- Si el scaffold trae roles y permisos reutilizables para cajeros, y si `hefesto-laravel-shared` trae el cast de
  cifrado.
