# Insumo para la spec: portar «cotizaciones» como módulo del núcleo Laravel (hefesto-scaffold)

Fecha: 2026-12-01. Entidad: Hefesto (personal). Solo lectura; nada se ejecutó ni se tocó.
Rutas: `MVP` = `/home/cesar/Dev/personal/mvp/hefesto-cotizaciones-supabase-odoo`;
`COT` = `/home/cesar/Dev/personal/hefesto-cotizador`. El código del MVP está minificado
(una línea = muchas reglas), así que las citas son `archivo:línea` de la línea lógica.

## 1. Qué es cada fuente y cuál es la canónica

### (a) MVP `hefesto-cotizaciones-supabase-odoo` (también existe `mvp/hefesto-cotizaciones-odoo`)
- Next.js (App Router) + cliente portable Vite; tipos `any` en todo el dominio. 139 archivos, 5 commits,
  mucho es shadcn/ui. El dominio real son **31 líneas** (`MVP/lib/domain.ts`) y la UI **55 líneas** (`MVP/app/page.tsx`).
- Persistencia: un único JSON por instancia, `hefesto_cotizaciones_states.state jsonb` + `revision bigint`
  (bloqueo optimista) y `hefesto_cotizaciones_sessions` (`MVP/supabase/migrations/202610130001_hefesto_taller.sql:4-16`).
  Otras variantes: SQLite (`MVP/portable/storage.mjs:2`) y D1 (`MVP/db/schema.ts:2`).
- Madurez: MVP funcional, 7 archivos de test (domain 8 líneas = 6 casos de negocio, más esquema, CSV Odoo,
  respaldo, scripts, CI). Los docs lo dicen: «QA visual y paginación PDF pendientes» (`MVP/docs/INSTALACION.md`, sección Alcance).
- Despliegue: **Coolify**, rama `coolify`, `compose.supabase.yaml` (`MVP/README.md`, sección Coolify). **No hay isla**
  (las islas son de los sistemas Laravel generados con el scaffold). Solo hay `ci.yml` (test+typecheck), ningún workflow de deploy.
  No verifiqué si está corriendo hoy.
- Integración Odoo: solo CSV de preparación (`MVP/migration/prepare_odoo.py`); sin addon, sin XML-RPC. La carpeta
  `odoo/` que cita el README **no existe** en el árbol del MVP (`ls odoo` falla); `hefesto-cotizaciones-odoo/odoo/` y `mappings/` están vacíos.
- Alcance declarado: una sola administración con contraseña, sin roles, sin portal de cliente, sin correo ni firma
  electrónica, sin SII (`MVP/docs/INSTALACION.md`, sección Alcance).

### (b) `hefesto-cotizador` (repo Laravel)
- **Es un producto distinto, no el mismo dominio.** Es un *cotizador público de hardware (BOM)*: el visitante anónimo
  pide una lista de piezas (plantilla `esp32-s3`, etc.), el motor `hefesto-bom` (binario de `core-rs`) busca ofertas
  en tiendas (`BomOffer`) y la API devuelve una estimación. La spec de PR #9 lo dice textual:
  «`hefesto-cotizaciones-odoo`/`-supabase-odoo` siguen siendo otro producto»
  (`docs/superpowers/specs/2026-11-22-cotizacion-hardware-y-servicios-design.md:23`, en la rama del PR #9).
- Stack: Laravel 13, Filament 5.10, PHP 8.4, Shield, activitylog, dompdf, `hefesto/laravel-shared` ^0.1 (`COT/composer.json`),
  frontend Astro+React (`frontend-astro/`), PostgreSQL, deploy a isla (`COT/README-despliegue.md`, `.github/workflows/desplegar.yml`).
- Estado: **`main` es el scaffold pelado** (`app/Models`: solo Persona/User/Onboarding/Headless; `COT/README.md` es el del scaffold).
  El cotizador vive en `origin/develop` (`Quote`, `QuoteSetting`, `BomOffer`; último merge #4, 2026-11-22) y en el PR #9 (DRAFT).
- PR abiertos: #17 deps (Filament 5.12.2 por avisos de seguridad) y #18 CI (quita `check-toolchain-pins`); ninguno toca cotizaciones.
  El PR #9 (hardware + servicios, DRAFT, espera que César vea capturas) es el único con modelo de cotización útil:
  `Quote` con estados `estimated|requested|approved|rejected|expired` (`app/Cotizador/Enums/QuoteStatus.php`), `QuoteLine`,
  `ServiceOffering`, `QuoteContact` cifrado, `QuoteResource`, `Precios`, poda de contactos a 180 días. Suite 991 tests verdes según el PR.
- Desplegado: tiene workflow `desplegar.yml` y es «isla», pero el PR #9 menciona que `/cotizar` «sigue sin enlazarse»; no verifiqué si está en producción.

### Recomendación
1. **Canónica para reglas de negocio: el MVP (a).** Es el único que tiene el dominio «propuesta comercial a un cliente»
   (clientes, catálogo, descuentos por línea, IVA configurable, vigencia, duplicar, aceptación, tareas, cobros, PDF, export Odoo).
   `hefesto-cotizador` (b) no tiene clientes ni descuentos ni cobros ni tareas ni duplicación.
2. **No hacer del cotizador de hardware el módulo del núcleo.** Es una app aparte con un motor de precios de proveedores
   y API pública anónima; mezclarla con «cotizaciones» del MVP forzaría un modelo con dos mundos. Pero de (b) conviene **reusar patrones**:
   montos en `BIGINT` CLP enteros, `Precios` con `intdiv` (sin float), snapshot de parámetros en la cotización, contacto en tabla
   separada cifrada con `delete_after`, policy que congela fuera de estado editable, poda diaria.
3. **Forma sugerida:** módulo del núcleo (`Cotizaciones`, tablas normalizadas, Filament tras VPN) con el dominio del MVP.
   `hefesto-cotizador` podría consumirlo después para su «solicitud formal», pero eso es otra spec. Decisión final: César (ver §11).

## 2. Entidades y campos (PII marcada con **[PII]**)

Todo vive dentro del JSON (`MVP/lib/domain.ts:8`, semilla). Formato raíz: `format:'hefesto-cotizaciones'`, `schemaVersion:1`, `demo`.

| Entidad | Campos | PII |
|---|---|---|
| `settings` (emisor, 1 por instancia) | `name, rut, email, phone, address, taxRate(0-100), validDays(1-365), terms` (`domain.ts:30`) | `rut`, `email`, `phone`, `address` **[PII]** si el emisor es persona natural; en general datos de empresa |
| `customers[]` | `id(uuid), name, contact, rut, email, phone, address, notes` (`domain.ts:13`) | **[PII]** `name` (si persona natural), `contact`, `rut`, `email`, `phone`, `address`, `notes` (texto libre: puede contener cualquier dato) |
| `catalog[]` | `id, name, sku, category, unit, price(int CLP neto), taxable, description, active` (`domain.ts:14`) | no |
| `quotes[]` | `id(string numérico), title, customerId, customerSnapshot{copia del cliente}, issuer{copia de settings}, date, validUntil, taxRate, terms, status, lines[], payments[], history[], sourceId?, sentAt?, sentReference?, acceptance?{receiver, reference, recordedBy, date}, reason?` (`domain.ts:15,20,21,24`) | `customerSnapshot` **[PII]** (duplica PII por cada cotización); `acceptance.receiver` **[PII]**; `sentReference` y `acceptance.reference` (texto libre: «correo a Paula…») **[PII]**; `history[].text` (puede contener nombres) |
| `quotes[].lines[]` | `id, productId, name, description, unit, qty(1-10000), price, discount(0-100), taxable` (`domain.ts:17`) | no |
| `quotes[].payments[]` | `id, date, amount(int, negativo = reembolso), method('Transferencia'\|'Efectivo'\|'Tarjeta externa'\|'Reembolso manual'), reference` (`domain.ts:25-26`) | `reference` **[PII]** posible (n.º de transferencia, nombre) |
| `tasks[]` | `id, quoteId, title, due(YYYY-MM-DD), notes, status('Pendiente'\|'Completada'), completedAt?` (`domain.ts:27-28`) | `notes` texto libre |
| `audit[]` | `id, date, actor, action, reference, detail(<=200)` (`domain.ts:31`) | `actor` = email del usuario (ChatGPT auth) **[PII]**; `detail` toma título/nombre/motivo |
| sesiones | `workshop_id, token_hash, expires` (tabla aparte, `…sql:10-15`) | no (hash) |

Límites de cadena (`str(v,max)`, `domain.ts:10`): nombre 150, email 150, phone 50, rut 30, address 300, title 200, terms 6000, notes/description 2000 por omisión.
`rut` **no se valida** (solo `str`); el README dice «no valida RUT ante fuentes externas».

## 3. Reglas, con archivo:línea (MVP)

Todas en `MVP/lib/domain.ts` salvo que se indique. Una función `mutate(state, action, actor)` pura: clona, valida con `check()`, devuelve nuevo estado y agrega fila a `audit` (`domain.ts:12,31`).

- **Cálculo por línea** (`domain.ts:6`): `gross = qty*price`; `discount = Math.round(gross*l.discount/100)`; `net = gross-discount`;
  `tax = l.taxable ? Math.round(net*q.taxRate/100) : 0`; `total = net+tax`. Totales del documento = **suma de las líneas ya redondeadas**
  (el impuesto se redondea **por línea**, no sobre el neto total; el pie del PDF lo declara: `page.tsx:8`).
- **Descuento**: solo porcentual por línea, entero 0-100 (`domain.ts:17,18`, `num()` exige entero seguro, `domain.ts:10`). No hay descuento global.
- **IVA/impuesto configurable**: `settings.taxRate` entero 0-100 (default 19, `domain.ts:8,30`); cada cotización guarda **su copia** `taxRate`
  al crearse (`domain.ts:15`) y es editable en borrador (`domain.ts:16`, 0-100). Cada línea tiene `taxable` (afecta o no). Tasa única por cotización.
- **Vigencia**: la cotización nueva toma `validUntil` del formulario (`day()` valida fecha real, `domain.ts:11,15`). `settings.validDays` (1-365)
  solo se usa al **duplicar**: `validUntil = addDays(today(), validDays)` (`domain.ts:24`). `expired(q)` = `status==='Enviada' && validUntil < today()`
  (`domain.ts:5`): **«Vencida» no es un estado guardado**, es derivado y solo aplica a Enviada. `today()` usa zona `America/Santiago` (`domain.ts:1`).
- **Enviar** (`domain.ts:20`): solo Borrador; exige ≥1 línea y `total > 0`; `validUntil >= today()`; `reference` obligatoria (cómo y a quién se entregó). Es un **registro manual**, no envía correo.
- **Aceptación manual** (`domain.ts:21`): solo Enviada **y no vencida**; exige `receiver`, `reference` y `confirmed === true`; guarda `acceptance{receiver, reference, recordedBy:actor, date}`. No es firma electrónica (`INSTALACION.md`, Operación).
- **Rechazo** (`domain.ts:22`): solo Enviada, con motivo. (No comprueba vigencia.)
- **Anulación** (`domain.ts:23`): cualquier estado salvo Anulada, con motivo, y `paid(q)===0` («registra la devolución antes de anular»).
- **Duplicar** (`domain.ts:24`): desde cualquier estado. Copia profunda; nuevo `id`, `sourceId`, estado Borrador, `date=today`, vigencia nueva, `payments=[]`, historial reiniciado
  («Duplicada desde COT-n»), borra `acceptance, sentAt, sentReference, reason`, regenera ids de línea. **Conserva** `customerSnapshot`, `issuer`, `taxRate`, `terms` y precios del original (no refresca contra catálogo/ajustes actuales; test `domain.test.mjs` lo cubre en precios).
- **Numeración**: `String(Math.max(1000, ...ids.map(Number)) + 1)`: correlativo global por instancia, empieza en 1001, mostrado «COT-1001» (`domain.ts:15,24`; `page.tsx:8`). No es folio fiscal. No hay reinicio anual ni prefijo. Sin borrado de cotizaciones, así que no hay huecos.
- **Snapshots**: la cotización copia cliente y emisor al crear y al guardar datos de un borrador (`domain.ts:15,16`); la línea copia nombre/descr./unidad/precio/taxable del producto al agregar (`domain.ts:17`). Editar catálogo o cliente **no** altera cotizaciones previas (test `domain.test.mjs:4`).
- **Edición**: solo en Borrador (`draft()`, `domain.ts:12`) para datos, líneas (máx. 100, `domain.ts:17`), edición y borrado de línea. Una enviada no se edita; se duplica. Agregar línea exige producto activo (`domain.ts:17`); `qty` entero 1-10000.
- **Catálogo**: `sku` único (`domain.ts:14`); precio entero neto CLP 0-100.000.000; sin stock; sin borrado (solo `active=false`).
- **Cobros** (`domain.ts:25`): solo en Aceptada; `amount >= 1`; `paid + amount <= total`; método en lista cerrada; referencia obligatoria. `paid(q)` = suma con signo (`domain.ts:7`).
- **Reembolso** (`domain.ts:26`): solo Aceptada; `amount <= paid(q)`; referencia; se guarda como pago negativo método «Reembolso manual».
- **Tareas** (`domain.ts:27-28`): título y `quoteId` válidos, `due` fecha real; `finishTask` solo si Pendiente. «Para hoy» = pendientes con `due <= today()` (`page.tsx:17`). Sin notificaciones automáticas (`INSTALACION.md`).
- **Nota** (`domain.ts:29`): cualquier cotización, cualquier estado, agrega al historial.
- **Concurrencia**: POST con `revision`; si no coincide → 409 y recarga (`MVP/portable/server.mjs:32`, `MVP/app/api/service/route.ts:10`); tope de cuerpo 500.000 bytes → 413.
- **Fórmulas del PDF/pantalla** (`page.tsx:8`): subtotal sin descuento = Σgross; descuentos = Σ; neto = Σnet; IVA = Σtax; total = Σtotal. Moneda `Intl es-CL CLP, 0 decimales` (`domain.ts:3`).

### Divergencia a decidir contra `hefesto-cotizador`
`COT` PR #9 redondea el IVA **sobre el neto total** con half-up entero: `vat = intdiv(net*vat_bp + 5000, 10000)`
(`app/Cotizador/Precios.php:100-110` en la rama del PR #9; spec §3). El MVP lo redondea **por línea** con `Math.round`. Pueden dar centavos de peso distintos.
La spec debe fijar una sola regla (propuesta: la del MVP para no alterar documentos ya emitidos del MVP, o por total si se quiere alinear con el núcleo/SII; lo decide César).

## 4. Estados, transiciones y guardas

Estados guardados (`domain.ts:4`): Borrador, Enviada, Aceptada, Rechazada, Anulada. «Vencida» se **deriva** (`domain.ts:5`).

| Desde | Acción | A | Guardas |
|---|---|---|---|
| (nuevo) | `quote` | Borrador | cliente existe, título (`domain.ts:15`) |
| Borrador | `send` | Enviada | ≥1 línea, total>0, vigencia no vencida, referencia (`:20`) |
| Enviada | `accept` | Aceptada | no vencida, receptor+referencia+confirmación (`:21`) |
| Enviada | `reject` | Rechazada | motivo (`:22`) |
| cualquiera ≠ Anulada | `void` | Anulada | motivo, `paid==0` (`:23`) |
| cualquiera | `duplicate` | (nueva) Borrador | existe (`:24`) |

Observaciones para la spec: Rechazada y Anulada son terminales salvo duplicar. No existe «reabrir». Una Enviada vencida solo admite rechazar, anular o duplicar.
Una Aceptada con pagos netos 0 se puede anular; con pagos hay que reembolsar primero. Borrador puede anularse (sin motivo de negocio claro) y también Rechazada. El hist/auditoría registra cada transición.
`hefesto-cotizador` usa otro ciclo (estimated→requested→approved/rejected/expired, `QuoteStatus.php`) con vencimiento **programado** (poda diaria) y no derivado; ver §10.

## 5. PDF/impresión y exportación CSV a Odoo

- **PDF**: no existe generación en servidor. Es el botón «Imprimir / PDF» del navegador (el usuario elige «Guardar como PDF»), CSS `@media print` A4 margen 14mm
  (`MVP/app/globals.css:8`, y `:4`). El componente `Document` (`page.tsx:8`) contiene: emisor (nombre, RUT, dirección, correo, teléfono), «COT-n», estado/«Vencida»,
  «Preparada para» (cliente snapshot), fechas de emisión y vigencia, título, tabla (descripción, cant., precio neto, dto., total neto, «Afecto 19% / Sin impuesto aplicado · unidad»),
  totales (subtotal, descuentos, neto, IVA, total CLP), «Alcance y condiciones», bloque «Aceptación registrada manualmente», pie «No es factura, boleta ni documento tributario. Impuesto calculado y redondeado por línea».
  En el núcleo Laravel: `barryvdh/laravel-dompdf` ya está en el scaffold (`COT/composer.json`); un PDF servidor reemplaza el «imprimir».
- **CSV Odoo** (`MVP/migration/prepare_odoo.py:11-19`): script Python offline, CSV `utf-8-sig`, **no** escribe a Odoo. Genera `01_contactos.csv` (ID externo `hefesto_customer_<id>`, Nombre, Contacto, RUT, Correo, Teléfono, Dirección),
  `02_catalogo.csv` (…, Precio neto CLP, Afecto impuesto, Activo), `03_cotizaciones_revision.csv` (…, Estado origen, Impuesto %, Condiciones), `04_lineas_revision.csv` (nombre fijado, cantidad, precio, descuento, afecto),
  `05_cobros_conciliacion.csv`, `06_seguimientos_revision.csv`, `respaldo_completo.json` y `LEEME.txt` (importar contactos y catálogo primero; cobros solo conciliación; no crean asientos). El campo `Estado origen` y `ID externo` son los puntos de mapeo.
  Hay 24 asserts en `MVP/tests/odoo-csv.test.mjs` (el contrato de columnas). Esto es lo que habría que portar como comando/exportación del módulo.
- Respaldo/restauración: `scripts/respaldar.sh` y `restaurar.sh` (contrato de respaldo de Hefesto Studio): en Laravel lo cubre `spatie/laravel-backup`.

## 6. Pantallas, flujos y roles

Roles: **uno solo**, administrador con contraseña única (≥16 caracteres, scrypt; sesión 12 h; 10 intentos/15 min por IP) en `MVP/portable/server.mjs:14,27`.
En el sitio con ChatGPT auth el actor es el email (`MVP/app/api/service/route.ts:10`). No hay roles comerciales (`INSTALACION.md`). Todo es backoffice.

Pantallas (`page.tsx:5`): Resumen (KPI: en negociación = enviadas vigentes, aceptadas, saldo por cobrar, seguimientos de hoy) · Cotizaciones (barra por estado, filtro incl. «Vencida», buscador cliente/título/n.º) ·
Clientes · Catálogo · Seguimiento (tareas, orden por fecha) · Cobros (cobrado neto, saldo de aceptadas) · Portabilidad (exportar JSON, auditoría) · Configuración (emisor, taxRate, validDays, términos).
Cajón de cotización con pestañas Propuesta (documento + editor si Borrador), Gestión (saldos, «siguiente paso», tareas, movimientos) e Historial (notas). Modales por acción (`page.tsx:39-54`). Login en `/login` (HTML embebido).

**Pantallas públicas: ninguna.** No hay enlace para que el cliente acepte (el README y la pantalla Portabilidad dicen: «No hay… portal de aceptación pública»). La aceptación es un registro hecho por el administrador tras recibir evidencia fuera de la app.
Si se quisiera un enlace público de aceptación sería **feature nueva** (token firmado, vencimiento, consentimiento, rate limit, Turnstile) y entraría por la capa pública (Inertia/Astro) del stack; en el patrón de `COT` PR #9 ya existe un modelo equivalente («solicitud formal» con consentimiento y 404 genérico). No está en el MVP; marcarlo fuera de alcance de la primera spec o pedir decisión (§11).
Filament (backoffice): Resources `Cliente`, `Producto`, `Cotizacion` (con acciones Enviar/Aceptar/Rechazar/Anular/Duplicar/Cobro/Reembolso), `Tarea`, páginas Resumen y Configuración; `HasPageShield`/policies obligatorias según `COT/CLAUDE.md`.

## 7. Formato del estado JSON (para el importador)

Validador existente: `validateTransfer` (`MVP/lib/transfer.ts:2`); importa con `format`, `schemaVersion===1`; rechaza ids no-string/duplicados por colección, `taxRate` y `validDays` fuera de rango,
catálogo con `price` no entero o `taxable` no booleano, cotización con id no numérico, cliente inexistente, estado fuera de `stages`, línea con `productId` ausente del catálogo, `qty/price/discount` inválidos, pago sin referencia, `paid<0` o `paid>total`, tarea con `quoteId` inexistente.
Envoltorio de exportación: `{format:'hefesto-cotizaciones', version:1, exportedAt, state:{…}}`; `validateTransfer` acepta con o sin envoltorio (`payload.state ?? payload`).

```json
{
  "format": "hefesto-cotizaciones", "schemaVersion": 1, "demo": false,
  "settings": {"name":"Hefesto Studio","rut":"","email":"","phone":"","address":"Santiago, Chile","taxRate":19,"validDays":15,"terms":"50% de anticipo…"},
  "customers": [{"id":"c1","name":"Café Bosque","contact":"Paula Muñoz","rut":"","email":"paula@example.com","phone":"+56 9 5555 0501","address":"Providencia, Santiago","notes":""}],
  "catalog":   [{"id":"p1","name":"Sitio web corporativo","sku":"WEB-001","category":"Desarrollo","unit":"proyecto","price":480000,"taxable":true,"description":"…","active":true}],
  "quotes": [{
    "id":"1003","title":"Sitio web corporativo","customerId":"c1",
    "customerSnapshot":{"id":"c1","name":"Café Bosque","contact":"…","rut":"","email":"…","phone":"…","address":"…","notes":""},
    "issuer":{"name":"Hefesto Studio","rut":"","email":"","phone":"","address":"…","taxRate":19,"validDays":15,"terms":"…"},
    "date":"2026-12-01","validUntil":"2026-12-16","taxRate":19,"terms":"…","status":"Enviada",
    "lines":[{"id":"l1003","productId":"p1","name":"…","description":"…","unit":"proyecto","qty":1,"price":480000,"discount":0,"taxable":true}],
    "payments":[{"id":"…","date":"2026-12-01T…Z","amount":50000,"method":"Transferencia","reference":"…"}],
    "history":[{"date":"…Z","text":"Cotización creada","actor":"Administración"}],
    "sentAt":"…Z","sentReference":"PDF por correo a Paula",
    "acceptance":{"receiver":"Ana","reference":"OC 123","recordedBy":"…","date":"…Z"},
    "sourceId":"1001","reason":"…"
  }],
  "tasks": [{"id":"t1","quoteId":"1003","title":"…","due":"2026-12-01","status":"Pendiente","notes":"","completedAt":"…Z"}],
  "audit": [{"id":"…","date":"…Z","actor":"…","action":"send","reference":"1003","detail":"…"}]
}
```
Notas del importador: ids de cliente/producto/línea/tarea son uuid string, el de cotización string numérico (≥1001); las fechas `date`/`validUntil`/`due` son `YYYY-MM-DD`, las demás ISO UTC;
`history` va del más nuevo al más viejo (`unshift`); `customerSnapshot` e `issuer` pueden diferir de `customers`/`settings` actuales (hay que conservar el snapshot, no re-resolver); `status` en español;
los pagos de reembolso son `amount` negativo con `method:'Reembolso manual'`; `productId` puede apuntar a un ítem inactivo; `settings.demo` y `schemaVersion` van en la raíz. Cada cotización guarda su `taxRate`.
La importación existente rechaza sobrescribir instancias con datos (`MVP/portable/tools/transfer.mjs`): replicar ese guard (importar solo a base vacía o con `--workshop` nuevo, transacción única, dry-run que valida y cuenta).

## 8. Casos borde que pasan a ser tests

1. Redondeo por línea: `qty=3, price=333, discount=10, taxRate=19` → bruto 999, dto `round(99.9)=100`, neto 899, IVA `round(170.81)=171`. Casos `.5` exactos y errores de coma flotante en `gross*discount/100` (JS `Math.round`) frente a aritmética entera en PHP: fijar half-up entero para que no difiera el valor.
2. Vector del test existente: 2×480000, 10 % → bruto 960000, dto 96000, neto 864000, IVA 164160, total 1028160; `taxable=false` → IVA 0 (`MVP/tests/domain.test.mjs:3`).
3. Cotización con líneas mixtas afectas/exentas y `taxRate=0` y `taxRate=100`.
4. Inmutabilidad por snapshot: editar producto/cliente/ajustes no cambia cotizaciones previas (`domain.test.mjs:4`).
5. Enviar: sin líneas, total 0 (precio 0 o dto 100 %), vigencia vencida, sin referencia → todos rechazados. Enviada bloquea agregar/editar/borrar línea y editar datos.
6. Aceptar: sin confirmación, sin receptor, sin referencia, vencida (ayer), borrador, ya aceptada, rechazada → rechazados; en el día de vencimiento (`validUntil = hoy`) **sí** acepta (comparación `<`, no `<=`).
7. Cambio de día en zona `America/Santiago` (UTC vs Chile en el borde de medianoche) para `today()`/vigencia, y horario de verano.
8. Vencida es derivada: solo Enviada; una Aceptada con `validUntil` pasado no aparece vencida; filtro «Vencida» (`page.tsx:26`).
9. Rechazo sin motivo; rechazo de borrador; rechazo de Enviada vencida (hoy se permite).
10. Pagos: primer pago > total; suma exacta = total (permitido, saldo 0); pago 0 o negativo; método no listado; sin referencia; pago en Enviada/Borrador; reembolso > pagado; reembolso sin pagos; pago→reembolso total→anular (`domain.test.mjs:5`).
11. Anular con pagos netos >0 rechazado, con pagos y reembolso total ok; anular Borrador/Rechazada; anular dos veces.
12. Duplicar desde Aceptada con pagos: borrador nuevo, sin pagos ni aceptación ni `sentAt`, `sourceId`, historial reiniciado, ids de línea nuevos, original intacto (`domain.test.mjs:6`); duplicar conserva `taxRate`/`terms`/snapshot **antiguos** (decidir si se mantiene).
13. Numeración: primera = 1001; correlativa tras duplicar; sin huecos ni colisión con dos usuarios a la vez (en SQL: secuencia/`lockForUpdate`, ya que el MVP se apoya en el bloqueo por `revision`).
14. Conflicto de revisión: dos usuarios, segundo recibe 409 (en Laravel: bloqueo optimista o `lockForUpdate`).
15. Límites: 100 líneas máximo (101 falla), qty 1-10000, precio ≤ 100.000.000, `taxRate` 0-100, `validDays` 1-365, campos de texto truncados a su máximo (`str` recorta en silencio; decidir si ahora valida).
16. SKU duplicado en alta y en edición (el propio producto no cuenta), producto inactivo no agregable, ítem inactivo ya cotizado se conserva.
17. Importador: formato incorrecto, id duplicado, línea con `productId` ausente, tarea huérfana, `paid>total` o `paid<0`, base con datos (rechaza), round-trip export→import idéntico (`MVP/tests/respaldo.test.mjs`).
18. CSV Odoo: columnas exactas, BOM `utf-8-sig`, IDs externos `hefesto_*`, comas/comillas/saltos de línea en `terms`, importes de reembolso negativos.
19. Tarea: «para hoy» incluye vencidas; completar dos veces falla; tarea para cotización inexistente falla.
20. Auditoría: cada acción deja fila (acción desconocida lanza error y no deja fila).

## 9. Ley 21.719: datos personales y dónde viven

- **Dónde**: dentro del `state jsonb` (clientes, snapshots por cotización, aceptación, historial, referencias de envío y de cobro, notas de tarea, `audit.actor`); por cotización se **duplica** el cliente completo. Hoy **no hay cifrado por campo**: Supabase guarda el JSON en claro (RLS cerrada y clave solo de servidor: `…sql:17-22`). Respaldos `data.tar.gz` sin cifrar (`MVP/README.md`, Respaldos).
- **Sin minimización ni retención**: no hay borrado de clientes ni de cotizaciones, no hay política de retención, no hay base de licitud registrada, no hay derechos ARCOP, ni anonimización. Texto libre (`notes`, `terms`, `reference`, `history.text`) puede contener datos sensibles sin control. Los CSV de Odoo salen con PII en claro.
- **Qué exige el núcleo** (`hefesto-laravel-shared/src/Privacidad/*` y `Casts/EncryptedSeguro.php` existen en el repo: `BaseLicitud`, `CategoriaDato`, `Consentimientos`, `AplicarRetencion`, `Bitacora`, `ExportacionDeDatos`, `PropagacionDeSupresion`, `Rectificaciones`, `TitularDeDatos`): cliente como `TitularDeDatos` (o ligado a `Persona`), `rut/email/phone/address/notes` cifrados con `EncryptedSeguro`, base de licitud = ejecución de contrato/medidas precontractuales (cotización), retención definida (proponer p. ej. N años por obligación contable; la fija el negocio), derecho de supresión que **anonimiza el snapshot** pero conserva la cifra comercial/cobros, ejecución de rectificación sobre snapshots, exportación del titular.
- **Cuidado con la minimización de `COT`** (PR #9): contacto separado y cifrado, huella del texto de privacidad aceptado, 180 días y poda diaria. Aquí el cliente es un tercero ya ingresado por el administrador (no hay consentimiento del propio titular), así que la licitud es otra: dejarla explícita en la spec.
- Pseudonimización antes de enviar a servicios externos: el export CSV a Odoo es un traspaso a un sistema del cliente final, no a un tercero; documentar quién lo ejecuta y con qué rol (permiso Shield dedicado, bitácora de cada exportación).
- No hay IP/user-agent ni telemetría del cliente en el MVP (no hay pantalla pública). Si se añade enlace público, registrar IP solo como `ip_hash`.

## 10. Mapa a las piezas del núcleo vs. lo específico de cotizaciones

**Aviso de verificación**: busqué en `~/Dev` y **no existen** paquetes/repos `hefesto-chile` ni `hefesto-statemachine` (ni referencias en `hefesto-scaffold/docs` o `presets`).
Lo que sí existe: `RutHelper` y `RutValido` en `hefesto-laravel-shared/src/` (`clean/normalize/format/validate/calcularDv`) y copias en `hefesto-scaffold/app/{Helpers,Rules}`;
`Persona` (`hefesto-scaffold/app/Models/Persona.php`: nombre, tipo/nro documento y su versión normalizada, teléfono, email, dirección); `Privacidad/*`; `Auditoria/Bitacora*` y `spatie/laravel-activitylog` en `composer.json`. No hay IVA como paquete.
La spec debe tratar `hefesto-chile` e `hefesto-statemachine` como **dependencias por crear o por confirmar**, no como existentes.

| Pieza | Núcleo (existe / por confirmar) | Específico de cotizaciones |
|---|---|---|
| RUT del cliente/emisor | `RutValido` + `RutHelper::normalize/format` (shared). El MVP no valida: nuevo comportamiento (validar solo si viene, formato) | RUT opcional en el cliente |
| IVA | por confirmar `hefesto-chile`; mientras tanto `vat_bp` entero (patrón `COT`) | tasa por cotización, línea `taxable`, redondeo por línea (regla propia, ver §3) |
| Estados | por confirmar `hefesto-statemachine` (el MVP trae una tabla de transiciones simple, §4; `COT` dice que no hace falta más que un enum) | enum, guardas (vigencia, pagos), «Vencida» derivada |
| Persona/Cliente | `Persona` (+ `TitularDeDatos`) para persona natural; el cliente del MVP tiene `contact` y empresa, que `Persona` no modela | `Cliente` (empresa+contacto) ligado a `Persona` o propio |
| Auditoría | `activitylog` + `Bitacora`; reemplaza `audit[]` y `history[]` | textos del historial («Entrega registrada manualmente: …») |
| Cifrado | `EncryptedSeguro` | campos a cifrar (§9) |
| Retención/ARCOP | `AplicarRetencion`, `ExportacionDeDatos`, `PropagacionDeSupresion` | definir plazos y qué se anonimiza en snapshot |
| Permisos | Shield + Policies (obligatorio por `COT/CLAUDE.md`) | permisos: ver/crear/enviar/aceptar/anular/registrar cobro/exportar Odoo |
| PDF | `dompdf` en el scaffold | plantilla del documento (§5) |
| Respaldo | `spatie/laravel-backup` | – |
| Producto/Catálogo, Cobros, Tareas, Numeración COT-n, Duplicar, Exportador CSV Odoo, Importador JSON | – | **todo propio del módulo** |
| Resumen/KPI | Widgets Filament | queries propias (en negociación, aceptadas, saldo, tareas de hoy) |

Modelo normalizado sugerido: `clientes`, `productos`, `cotizaciones` (snapshot de cliente/emisor como columnas o JSON cifrado, `tax_rate`, `valid_until`, `status`, `numero` único), `cotizacion_lineas`, `cobros` (monto con signo), `tareas`, `ajustes`; montos `BIGINT` CLP.
El patrón `Precios` de `COT` (un servicio de dominio, `intdiv`, sin float) es el modelo a copiar.

## 11. Preguntas abiertas (para César / el arquitecto)

1. ¿Confirmas que el módulo parte del **MVP** (proposiciones a clientes) y que `hefesto-cotizador` (cotizador público de hardware) queda como producto aparte? ¿O se quiere unificar ambos con el PR #9 como base?
2. Redondeo del IVA: ¿por línea (MVP) o sobre el neto (COT PR #9)? Afecta a documentos ya emitidos y a la importación.
3. ¿`hefesto-chile` (iva/rut) y `hefesto-statemachine` se van a crear antes de esta spec o se usan `RutHelper` y un enum por ahora?
4. ¿Habrá enlace público para que el cliente acepte? Hoy no existe; si sí, es otra rebanada (capa pública Inertia/Astro, token, consentimiento).
5. Roles: el MVP tiene un solo administrador. ¿Se mantienen permisos finos (vendedor vs. administrador, quién anula, quién registra cobros)?
6. «Vencida»: ¿derivada (MVP) o estado guardado con vencimiento programado (COT)? ¿Se permite aceptar el día del vencimiento (hoy sí)?
7. Duplicar: ¿debe refrescar emisor, tasa y condiciones, o conservar los antiguos (comportamiento actual)? ¿Y precios del catálogo?
8. Cliente: ¿entidad propia (empresa+contacto) o `Persona`? ¿Se agrega borrado/anonimización de cliente y cotizaciones, y con qué plazo de retención?
9. Numeración: ¿un único correlativo global COT-1001… o por año/serie? ¿Por instancia o por entidad?
10. ¿Se genera PDF en servidor (dompdf) o se mantiene «imprimir desde el navegador»? ¿Se necesita enviar por correo desde el sistema (hoy es manual)?
11. Cobros: ¿se quedan como registro manual (sin pasarela) y se exportan a Odoo solo para conciliación, como ahora?
12. Odoo: ¿sigue siendo CSV de preparación (`prepare_odoo.py`) o se pretende sincronización real? El addon `odoo/` que cita el README no existe en el repo.
13. Migración de datos: ¿existen instancias reales del MVP en Supabase (hoy el README solo habla de datos demo)? Si no las hay, el importador es de bajo riesgo.
14. Presencia del MVP en producción y su estado en Coolify: no verificado; no se tocó nada.
