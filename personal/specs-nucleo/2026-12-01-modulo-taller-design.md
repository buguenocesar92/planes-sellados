# Módulo `taller` del núcleo (§1.4 de la expansión Hefesto): órdenes de trabajo. Diseño

Estado: borrador para revisión (dev-8d y César). Fecha: 1-dic-2026. Entidad: **Hefesto**.
Cambios: 2026-12-01 — aplicada la decisión de César del 1-dic (el personal de la pyme trabaja en Inertia + React;
Filament queda tras la VPN solo para los agentes de Hefesto; pantallas nuevas con parada ante César): frentes, roles,
seguridad, fases, riesgo R-1 (cerrado) y pedidos PC-10 a PC-13.
Orden de origen: `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` §1, punto 4.
Insumos: `mvp-a-nucleo-inventario-20261201.md` (fila `taller-v2.1-supabase-odoo`, A; fila `taller-odoo`, D; §2.1 y §3),
`insumo-spec-nucleo-modulos-20261201.md`, `insumo-spec-cotizaciones-20261201.md` y el borrador de piezas comunes
`~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` (en adelante
**PC**). Este documento usa los nombres e interfaces de PC; lo que PC no ofrece va en §5.8 «Pedidos a piezas comunes».

Fuente MVP leída (solo lectura): `~/Dev/personal/mvp/hefesto-taller-v2.1-supabase-odoo` (abreviado **MVP**). Las citas
`archivo:línea` son de esa carpeta salvo que se diga otra cosa. Marcas: **[V]** verificado hoy en archivo · **[SV]** sin
verificar. No corrí suites, Docker ni git.

---

## 1. Intención y porqué

Un taller mecánico o un servicio técnico vive de la **orden de trabajo (OT)**: recibe un equipo o un vehículo, lo
diagnostica, presupuesta, espera la autorización del cliente, repara, cobra, entrega y responde por la garantía. Hoy
ese flujo existe en el MVP como un único documento JSON por taller, con un solo administrador por instancia y sin
enlace para el cliente. Se porta **completo** al núcleo como módulo activable, para que una pyme lo use con su
equipo (recepción, mecánicos, caja, dueño) y para que el cliente final siga su OT y apruebe el presupuesto desde el
teléfono.

El taller casi no inventa piezas: combina clientes, documentos, cotizaciones, caja, inventario y agenda (inventario §2.2
punto 5). Su valor propio son **las reglas de la OT**: la secuencia de estados, la autorización antes de reparar, el
cierre de tareas y el control de calidad antes de entregar, la garantía con plazo congelado y el enlace público.

### Metas
1. Paridad funcional con el MVP (todas las acciones de `lib/workshop-v1.ts:9-29` y `lib/workshop.ts:11-34`) sobre
   tablas normalizadas, con tenant, roles y auditoría por persona.
2. Presupuesto = **cotización** del módulo de cotizaciones, con presupuestos complementarios durante la reparación.
3. Enlace público de seguimiento y de aprobación (Inertia + React + TS), no enumerable, con vencimiento y evidencia.
4. Fotos de recepción y entrega en disco privado, re-codificadas sin EXIF ni GPS en el servidor.
5. PII cifrada, exportación y supresión por titular, registro de tratamiento y plazos de conservación declarados.
6. Importación del respaldo `hefesto-taller` v2 sin perder un peso ni un registro.
7. **App del personal del taller** (recepción, mecánicos, caja, dueño) en Inertia + React + TypeScript, fuera de la
   VPN, con guard de staff y MFA obligatoria; Filament solo como **consola de operador de Hefesto** tras VPN (§6.3,
   decisión de César del 2026-12-01).

### No-metas (v1)
- Emitir boletas o facturas: lo hace R2 (`ServicioDte`) a partir del evento de outbox (PC §3.5).
- Cobro en línea (pasarela): R1. Avisos por WhatsApp o correo: R7/U1. Courier: R9.
- Flotas, contratos de mantención preventiva, planes de servicio por kilometraje (es el módulo «mantenciones», §1.7).
- Catálogo de repuestos por compatibilidad de modelo (VIN/año) y consulta a catálogos externos.
- Firma electrónica avanzada (Ley 19.799) de la aprobación: la aprobación por enlace es evidencia simple (§7.3).
- Aprobación parcial por línea dentro de un mismo presupuesto (ver decisión D-6).

### Anti-metas
- Copiar código, esquemas o vistas de Odoo o de addons OCA (AGPL-3) — el addon `taller-odoo` fija OCA
  (`mvp/hefesto-taller-odoo/README.md`, sección Stack) **[V]**. Del módulo Odoo propio del MVP
  (`odoo/hefesto_taller/models/taller.py`) solo se toma la idea de unicidad `(source_id, company_id)`, que ya cubre
  `imp_origenes` de PC §7.
- Recalcular dinero en el front o en JS (PC §1). El MVP calcula `total` en el navegador con float (`workshop-v1.ts:3`).
- Un «ERP de taller» configurable por pantallas: estados y reglas son fijos por máquina declarativa.
- Vue, Svelte, jQuery; React dentro de una página Livewire/Filament.

---

## 2. Lo que hay hoy en el MVP (verificado)

### 2.1 Arquitectura
- Persistencia: **un documento JSON por taller** con bloqueo optimista por `revision`
  (`app/api/workshop/route.ts:8-10`; Supabase `supabase/migrations/202610130001_hefesto_taller.sql:4-9`, tablas
  `hefesto_taller_states` y `hefesto_taller_sessions`, RLS activa sin políticas y solo `service_role`) **[V]**.
- Toda mutación pasa por `mutate(state, action, actor)` (`lib/workshop.ts:11`), que delega en la v1
  (`lib/workshop-v1.ts:9`). Un error deja el estado intacto (test `tests/workshop.test.mjs:7`) **[V]**.
- Dos adaptadores: ChatGPT Sites (`route.ts`, identidad de Sites) y portable Node+SQLite con una contraseña de
  administrador por instancia (`portable/server.mjs:14-31`) **[V]**. «No es todavía SaaS multiempresa con usuarios
  internos y permisos por rol» (`docs/TRASPASO.md:12`) **[V]**.

### 2.2 Entidades (claves del estado; `workshop.ts:4`, `workshop-v1.ts:5`)
| Clave | Campos | Observación |
|---|---|---|
| `settings` | `name, phone, email, address, warranty` (días) | `warranty` por omisión 90 |
| `customers` | `id, name, email, phone, rut, notes` | RUT texto libre ≤30, sin validar (`workshop-v1.ts:10`) |
| `technicians` | lista de nombres (string) | no son cuentas (`README.md`, «Límites») |
| `inventory` | `id, name, sku, stock, min, price, cost?` | SKU único (`:15`); `cost` lo fija la última compra (`workshop.ts:16`) |
| `services` | `id, name, price, minutes, category` | catálogo de mano de obra (`workshop.ts:17`) |
| `appointments` | `id, title, customer (nombre), date, time, technician (nombre), duration` | cliente y técnico **por nombre**, no por id |
| `orders` | `id` numérico desde 1001, `customerId, device, type, status, technician, issue, priority, created, due, serial, accessories, diagnosis, checklist{}, lines[], payments[], approved, history[], photos[], tasks[], timeEntries[], deliveredAt, warrantyDays, cancelled…` | `type` ∈ Computador, Celular, Tablet, Vehículo (seed) |
| `suppliers`, `purchases` | proveedor; OC con `lines[{productId, qty, cost, received}]`, `receipts[]`, `status` | `workshop.ts:14-16` |
| `movements` | `productId, delta, balance, reason, reference, actor` | generado por diferencia de stock (`workshop.ts:32`) |
| `expenses` | gasto con `method` y `sessionId` | `workshop.ts:20` |
| `cashSessions` | `opening, openedBy, expected, counted, difference` | `workshop.ts:18-19` |
| `claims` | `orderId, reason, status, resolution` | garantía (`workshop.ts:21-22`) |
| `audit` | `actor, action, reference, detail` | `workshop.ts:33` |

### 2.3 Estados de la orden
`['Recibido','Diagnóstico','Por aprobar','En reparación','Listo','Entregado']` (`workshop-v1.ts:1`), más el
indicador `cancelled` (`workshop.ts:26`). Avance **estrictamente al siguiente** (`workshop-v1.ts:20`): no se salta ni
se retrocede.

### 2.4 Reglas reales
| Regla | Dónde |
|---|---|
| Pasar a «En reparación» exige autorización registrada | `workshop-v1.ts:20` |
| Autorizar exige líneas, estado «Por aprobar» y texto «quién autorizó y por qué medio»; la registra el taller, no el cliente | `workshop-v1.ts:23` |
| Con el presupuesto autorizado no se agregan ni quitan líneas | `workshop-v1.ts:24-25` |
| Agregar un repuesto al presupuesto **descuenta stock en ese momento** (antes de la autorización); quitarlo lo devuelve | `workshop-v1.ts:24-25` |
| La línea guarda el costo vigente del repuesto | `workshop.ts:30` |
| Total = `round(Σ qty·price × 1,19)` con float; los precios son netos | `workshop-v1.ts:3` |
| Pago: requiere autorización y no supera el saldo | `workshop-v1.ts:26` |
| Pago en efectivo: requiere caja abierta; el pago queda ligado a la sesión | `workshop.ts:30` |
| Entregar: saldo 0, control de calidad «Prueba de funcionamiento» y «Limpieza y revisión final» (2 de 4 ítems) y todas las tareas hechas | `workshop-v1.ts:20`, `workshop.ts:30` |
| Al entregar se congelan `deliveredAt` y `warrantyDays = settings.warranty` | `workshop-v1.ts:20` |
| Garantía: solo orden entregada, dentro de `deliveredAt + warrantyDays`, motivo obligatorio, una sola abierta por orden; cerrar exige resolución | `workshop.ts:21-22` |
| Tareas y tiempos: no en orden entregada ni cancelada; minutos > 0; el tiempo se imputa al **técnico de la orden**, no a quien lo registra | `workshop.ts:23-25` |
| Cancelar: no entregada, sin pagos, **no autorizada** («No se cancela automáticamente una reparación autorizada»), motivo; restituye stock una sola vez | `workshop.ts:26`; test `:7` |
| Citas: sin traslape por técnico considerando duración (≤ 480 min, dentro del día) | `workshop.ts:29`; test `:10` |
| Compras: proveedor existente, 1–99 líneas, cantidades enteras; recepción parcial ≤ pendiente, sin línea duplicada; estado `Pendiente → Parcial → Recibida` | `workshop.ts:15-16`; test `:8` |
| Caja: una sola abierta; esperado = apertura + pagos en efectivo − gastos en efectivo; cierre guarda contado y diferencia | `workshop.ts:10,18-19`; test `:9` |
| Gasto en efectivo exige caja abierta | `workshop.ts:20` |
| Ajuste de stock exige motivo; delta entero ≠ 0 y sin dejar negativo | `workshop.ts:30`, `workshop-v1.ts:16` |
| Fotos: máx. 8 por orden, `data:image/(jpeg|png|webp);base64`, < 450 000 caracteres, **guardadas dentro del JSON** | `workshop-v1.ts:28` |
| Impresión de la OT: `window.print()` del navegador | `app/page.tsx:46` |
| Portal del cliente: «Vista previa privada del cliente. No es un enlace público» | `app/page.tsx:40`; `README.md` |
| Respaldo `{format:'hefesto-taller', version:2, state}` validado (ids únicos, órdenes con cliente y estado válidos, fotos data-URL) | `lib/transfer.ts:2` |

Casos de prueba del MVP que pasan a ser aceptación (§11): `tests/workshop.test.mjs:6-11` **[V]**.

### 2.5 Hallazgos de seguridad y legales en el MVP (no se portan)
1. **EXIF/GPS solo se quita en el navegador.** La UI re-codifica con `canvas` (`app/page.tsx:43`), pero el servidor
   acepta cualquier data-URL con el prefijo correcto (`workshop-v1.ts:28`). Una llamada directa a la API guarda la foto
   con metadatos (incluida la ubicación del taller o del cliente) o un archivo políglota.
2. **Auditoría no atribuible.** El adaptador portable registra siempre `'Administrador local'`
   (`portable/server.mjs:32`); con una sola contraseña compartida no se sabe quién hizo qué.
3. **PII en la auditoría.** `detail` toma `a.name` (`workshop.ts:33`): al crear un cliente o proveedor su nombre queda en
   `audit`. En Sites el actor es el **correo** del usuario (`route.ts:10`).
4. **PII en claro** en `state jsonb` (nombre, correo, teléfono, RUT, notas); RUT sin validar.
5. **Autorización sin evidencia del cliente**: texto libre escrito por el taller (`workshop-v1.ts:23`).
6. **Sin salida para una reparación autorizada que el cliente abandona** ni para el presupuesto rechazado: solo existe
   cancelar antes de autorizar.
7. **Totales con float** (`× 1.19`, `Math.round`) frente al cálculo entero de `hefesto-chile`: posible diferencia de
   $1 al importar (riesgo R-4).
8. **Throttle de login en memoria** por IP (`portable/server.mjs:19,27`): se pierde al reiniciar. Irrelevante en el
   núcleo (lo reemplaza la autenticación del núcleo), se anota.
9. **Datos del seed**: el `seed()` trae datos de contacto del taller demo (un teléfono móvil y un correo de dominio
   Hefesto) en `settings` (`workshop-v1.ts:5`); los clientes usan `example.com` y teléfonos `+56 9 5555 01xx`. Nada de
   eso se copia a la semilla del núcleo (§10.3).
10. `build/sites-vite-plugin.LICENSE` es MIT de un tercero (plugin de Sites): se descarta con el adaptador de Sites.

---

## 3. Enfoques considerados

**A. Módulo `taller` delgado sobre piezas comunes y cotizaciones (elegido).** La OT es un modelo propio
(`tal_ordenes`) con su máquina; el presupuesto es un `Documento` tipo `cotizacion` del módulo de cotizaciones, ligado por
una tabla puente; cobros contra la OT vía `caja`; stock vía `inventario`; citas vía `agenda`; comprobantes vía
`documentos`. Pro: cero duplicación de dinero, numeración, caja y stock; los mismos tests de PC cubren lo común. Contra:
el taller queda bloqueado hasta que existan esas piezas (§5.9) y obliga a cerrar pedidos a PC (§5.8).

**B. Módulo autocontenido (portar el MVP tal cual a tablas `tal_*`, con sus propias líneas, pagos y stock).** Pro:
se puede construir ya. Contra: reabre lo que la orden prohíbe (cada vertical reinventa caja y stock), duplica IVA,
numeración y ARCOP, y luego exige migrar datos a las piezas comunes. Descartado.

**C. OT como un `Documento` más (tipo `orden_trabajo`) sin tabla propia.** Pro: reutiliza emisión, PDF y cobro tal
cual. Contra: `Documento` es inmutable al emitir (PC §8.2) y la OT cambia durante semanas (diagnóstico, tareas, tiempos,
fotos, presupuestos complementarios); además necesita número visible **desde la recepción** y PC asigna número al
emitir. Forzarlo obliga a emitir al recibir y a romper la inmutabilidad. Descartado, pero se usa `documentos` para los
**comprobantes** de recepción y entrega, que sí son instantáneas inmutables.

Elegido **A** (sin cambios por la decisión del 2026-12-01: solo cambia el frente del personal, §6.3) porque es lo que fija la orden (módulo sobre piezas comunes) y porque separa bien lo mutable (la OT) de
lo inmutable (presupuesto emitido, comprobantes).

---

## 4. Modelo de datos y máquina de estados

### 4.1 Convenciones (heredadas de PC §4)
- Módulo `presets/modulos/taller/`, namespace `Hefesto\Modulos\Taller\`, prefijo `tal_`, ids ULID, `tenant_id
  string(64)` indexado con `PerteneceATenant` (PC §5) en **todas** las tablas.
- Dinero `bigint` CLP vía `Dinero`; nunca columnas de total en la OT: el total se **deriva** de los presupuestos
  aceptados (§4.4).
- PII con `CifradoCast` (PC §2: no `EncryptedSeguro`, que devuelve el crudo si no descifra) y `<campo>_hash` con
  `IndiceDeBusqueda`/`TieneCamposBuscables` (PC §5).
- Migraciones `NNNN_create_tal_<tabla>_table.php`, portables **PostgreSQL y MariaDB**. Hefesto usa Postgres por
  omisión (decisión del 28-nov); ojo: `presets/esquema.json` del checkout revisado (rama
  `feature/headless-api-openapi-contract`) aún dice `"default": "mariadb"` **[V]**. Las pruebas de portabilidad corren
  en ambos motores (PC §9).
- Fechas y horas en `America/Santiago` vía `now()` (PC §5, Reloj).

### 4.2 Tablas

**`tal_equipos`** — el bien que entra al taller (vehículo o equipo), reutilizable entre OT.
| Columna | Tipo | Notas |
|---|---|---|
| `id` | ulid PK | |
| `tenant_id` | string(64) | índice |
| `cliente_id` | ulid FK `cli_clientes.id` | restrict on delete (la supresión anonimiza, no borra en cascada) |
| `tipo` | string(20) | `vehiculo|computador|celular|tablet|electrodomestico|otro` (lista en `config/taller.php`) |
| `marca`, `modelo` | string(80) null | no PII |
| `anio` | smallint null | |
| `color` | string(40) null | |
| `identificador` | text null, **cifrado** | patente, número de serie, IMEI o VIN |
| `identificador_tipo` | string(10) null | `patente|serie|imei|vin|otro` |
| `identificador_hash` | string(80) null | `IndiceDeBusqueda` con normalizador propio (mayúsculas, sin espacios ni guiones) |
| `notas` | text null, cifrado | |
| `activo` | bool | |
| timestamps, `deleted_at` | | |

Índices: `(tenant_id, cliente_id)`; `unique(tenant_id, identificador_tipo, identificador_hash)` (nulls permitidos en
ambos motores).

**`tal_ordenes`** — la OT.
| Columna | Tipo | Notas |
|---|---|---|
| `id` | ulid PK | |
| `tenant_id` | string(64) | |
| `numero` | string(20) | `OT-001001`; asignado **al crear** (pedido PC-1) |
| `cliente_id` | ulid FK `cli_clientes` | |
| `equipo_id` | ulid FK `tal_equipos` | |
| `estado` | string(20) | campo de la máquina (§4.3) |
| `resultado` | string(15) null | `reparada|sin_reparar|cancelada`; se fija al pasar a `lista` o `cancelada` |
| `prioridad` | string(10) | `normal|alta` |
| `tecnico_id` | FK `users.id` null | responsable; las cuentas vienen de U2 |
| `recurso_id` | ulid FK `age_recursos` null | para la agenda (pedido PC-5) |
| `falla_reportada` | text, **cifrado** | lo que dice el cliente; puede traer PII |
| `accesorios` | text null | lo que se recibe con el equipo |
| `estado_exterior` | text null | rayas, golpes |
| `kilometraje` | integer null | solo vehículos |
| `nivel_combustible` | smallint null | 0–100, solo vehículos |
| `diagnostico` | text null | técnico; se advierte en pantalla no escribir datos personales |
| `prometida_para` | date | fecha comprometida |
| `recibida_en`, `lista_en`, `entregada_en`, `cancelada_en` | timestamptz null | |
| `garantia_dias` | smallint null | copia de `config('taller.garantia_dias')` al entregar |
| `garantia_hasta` | date null | `entregada_en + garantia_dias`; solo si `resultado = reparada` |
| `orden_origen_id` | ulid FK self null | OT de garantía → OT original |
| `es_garantia` | bool | |
| `documento_recepcion_id` | ulid FK `doc_documentos` null | comprobante de recepción |
| `documento_entrega_id` | ulid FK `doc_documentos` null | comprobante de entrega o devolución |
| `cita_id` | ulid FK `age_citas` null | |
| `creado_por` | FK `users.id` | |
| `version` | integer | bloqueo optimista en la app del personal y en la consola de operador (viaja en la Data class y vuelve en cada mutación) |
| timestamps | | sin `deleted_at`: una OT no se borra, se cancela |

Índices: `unique(tenant_id, numero)`; `(tenant_id, estado, prometida_para)`; `(tenant_id, cliente_id)`;
`(tenant_id, tecnico_id, estado)`; `(tenant_id, equipo_id)`; `(tenant_id, garantia_hasta)`.

**`tal_presupuestos`** — puente OT ↔ cotización.
| Columna | Tipo | Notas |
|---|---|---|
| `id` | ulid PK | |
| `tenant_id`, `orden_id` (FK cascade restrict) | | |
| `documento_id` | ulid FK `doc_documentos`, **unique** | `Documento` tipo `cotizacion` |
| `secuencia` | smallint | 1 = inicial; 2+ = complementario; `unique(orden_id, secuencia)` |
| `canal_aceptacion` | string(12) null | `presencial|telefono|correo|whatsapp|enlace` |
| `aceptado_por_nombre` | text null, cifrado | quien autorizó, declarado |
| `evidencia_referencia` | text null, cifrado | p. ej. «llamada 10:42» |
| `evidencia_documento_sha256` | char(64) null | sha256 del PDF que se aprobó (debe igualar `pdf_sha256` del documento) |
| `decidido_en` | timestamptz null | |
| `decidido_por` | FK `users.id` null | null si fue por enlace |
| `enlace_evento_id` | ulid FK `tal_eventos_enlace` null | |

El **estado** del presupuesto (enviada, aceptada, rechazada, vencida, anulada) vive en la máquina de cotizaciones; aquí no
se duplica.

**`tal_tareas`**: `id, tenant_id, orden_id, titulo string(200), posicion smallint, minutos_estimados int null,
articulo_id ulid null (servicio estándar), hecha bool, hecha_en, hecha_por FK users null`. Índice `(orden_id, posicion)`.

**`tal_registros_tiempo`**: `id, tenant_id, orden_id, tarea_id null, usuario_id FK users, minutos int (1–720),
inicio timestamptz null, descripcion text (≤2000), anulado_en null, anulado_por null, motivo_anulacion text null`.
Un registro no se edita: se anula con motivo y se crea otro. Índices `(orden_id)`, `(tenant_id, usuario_id, inicio)`.

**`tal_controles`**: `id, tenant_id, orden_id, codigo string(40), cumplido bool, marcado_por, marcado_en`.
`unique(orden_id, codigo)`. Códigos de `config('taller.controles')`; obligatorios para entregar en
`config('taller.controles_obligatorios')` (por omisión los 2 del MVP: `prueba_funcionamiento`, `limpieza_final`).

**`tal_fotos`**: `id, tenant_id, orden_id, etapa (recepcion|diagnostico|reparacion|entrega|garantia), ruta,
miniatura_ruta, mime, bytes int, ancho, alto, sha256 char(64), descripcion string(200) null, visible_cliente bool
default false, subida_por FK users, eliminada_en null, eliminada_por null`. Índice `(orden_id, etapa)`. Tope por OT:
`config('taller.fotos_max')` = 30.

**`tal_garantias`** (reclamos): `id, tenant_id, orden_id, motivo text cifrado, estado (abierta|en_revision|cerrada),
resolucion (procede|no_procede|parcial) null, detalle_resolucion text null, orden_garantia_id FK tal_ordenes null,
abierta_en, abierta_por, cerrada_en, cerrada_por`. Una no cerrada por OT: índice único parcial en Postgres; en MariaDB,
`lockForUpdate` sobre la OT en la transacción (no hay índices parciales).

**`tal_enlaces`**: `id, tenant_id, orden_id, proposito (seguimiento|aprobacion), presupuesto_id null, token_hash
char(64) unique, expira_en, revocado_en null, consumido_en null, creado_por, ultimo_acceso_en null, accesos int`.

**`tal_eventos_enlace`**: `id, tenant_id, enlace_id, tipo (visto|aprobado|rechazado|rechazo_acceso), ip_hash char(64),
ua_hash char(64), nombre_declarado text null cifrado, texto_consentimiento_version string(20) null,
documento_sha256 char(64) null, ocurrio_en`. Solo inserción (sin `updated_at`).

Configuración: `config/taller.php` (`garantia_dias` 90, `tipos_equipo`, `controles`, `controles_obligatorios`,
`fotos_max` 30, `foto_max_bytes` 8 MiB, `foto_max_pixeles` 16 000 000, `enlace_seguimiento_dias_post_entrega` 30,
`enlace_aprobacion_horas` 72, `mecanico_ve_contacto_cliente` false, `aviso_retiro_dias` 30). Una isla = un tenant
(PC §3.1), así que la configuración por instalación basta en v1.

### 4.3 Máquina `orden_trabajo.machine.json` (`hefesto.statemachine/v1`, campo `estado`)

Estados: `recibida` (inicial), `en_diagnostico`, `por_aprobar`, `en_reparacion`, `lista`, `entregada`, `cancelada`.
Finales: `entregada`, `cancelada`. Las guardas usan los operadores del esquema (`eq, ne, gt, gte, lt, lte, in,
present`, `schemas/statemachine/statemachine.schema.json:44` **[V]**) sobre un **payload que calcula el servidor**
(`OrdenTransiciones::contexto()`), nunca sobre datos del cliente.

| # | Transición | Desde → hacia | Guardas (payload) | Roles | Efecto / documento |
|---|---|---|---|---|---|
| 0 | (alta) | — → `recibida` | cliente y equipo existen | recepcion, dueno | número OT; **comprobante de recepción** (`Documento` tipo `recepcion_ot`, PDF, sin montos) |
| 1 | `diagnosticar` | recibida → en_diagnostico | — | mecanico, recepcion, dueno | — |
| 2 | `solicitar_aprobacion` | en_diagnostico → por_aprobar | `presupuestos_pendientes gte 1` | mecanico, recepcion, dueno | el presupuesto ya está **emitido** por cotizaciones (PDF); **reserva** stock de sus repuestos |
| 3 | `iniciar_reparacion` | por_aprobar → en_reparacion | `presupuestos_pendientes eq 0`, `presupuestos_aceptados gte 1` | mecanico, recepcion, dueno | — |
| 4 | `pedir_aprobacion_adicional` | en_reparacion → por_aprobar | `presupuestos_pendientes gte 1` | mecanico, recepcion, dueno | presupuesto complementario emitido; reserva su stock |
| 5 | `devolver_sin_reparar` | en_diagnostico, por_aprobar → lista | `presupuestos_pendientes eq 0`, `trabajo_iniciado eq false` | recepcion, dueno | `auditReasonRequired`; `resultado = sin_reparar`; libera reservas de presupuestos no aceptados |
| 6 | `terminar` | en_reparacion → lista | `tareas_pendientes eq 0`, `presupuestos_pendientes eq 0` | mecanico, dueno | `resultado = reparada`, `lista_en` |
| 7 | `entregar` | lista → entregada | `saldo eq 0`, `controles_obligatorios_pendientes eq 0` (solo si `resultado = reparada`) | recepcion, caja, dueno | consume stock reservado; fija garantía; **comprobante de entrega** (`Documento` tipo `entrega_ot` con líneas aceptadas, totales y garantía, leyenda «No constituye documento tributario»); outbox `documento.emitido` → R2 |
| 8 | `cancelar` | recibida, en_diagnostico, por_aprobar → cancelada | `pagado eq 0` | recepcion, dueno | `auditReasonRequired`; anula presupuestos pendientes (cotizaciones); libera reservas; **constancia de devolución** (`entrega_ot` con `resultado = cancelada`) |
| 9 | `cancelar_autorizada` | en_reparacion, lista → cancelada | `pagado eq 0` | dueno | `requiresStepUpMfa`, `auditReasonRequired`; igual que 8; el stock ya consumido en la reparación se regulariza con ajuste manual explícito (no automático) |

Notas:
- `saldo = total_aceptado − pagado`, con `total_aceptado = Σ total` de presupuestos aceptados y `pagado` según `caja`.
  En `sin_reparar` el saldo puede ser > 0 si el cliente aceptó un presupuesto de diagnóstico (D-6).
- El avance lineal del MVP se mantiene (1→2→3→6→7); 4 y 5 son las salidas que faltaban (hallazgo 6).
- Las tareas solo se crean, marcan o desmarcan en `recibida…en_reparacion`; los tiempos, hasta `lista`.
- Las fotos se suben en cualquier estado no final, y en `entregada` solo con etapa `garantia`.
- Cada transición escribe `com_transiciones` (motivo cifrado) y `activity_log` sin PII (PC §5).
- Rol `sistema`: no transiciona la OT en v1. Los vencimientos de cotización los hace cotizaciones; los enlaces vencen por
  fecha (no hace falta transición); el aviso de equipo no retirado (`lista` > `aviso_retiro_dias`) es una notificación U1.

**Máquina de garantía `garantia.machine.json`** (campo `estado`): `abrir` (OT `entregada`, `hoy lte garantia_hasta`,
sin otra abierta; roles recepcion, dueno) → `abierta`; `revisar` → `en_revision` (mecanico, dueno); `cerrar` →
`cerrada` con `resolucion` y `detalle` obligatorios (dueno, recepcion). Si `resolucion = procede` se puede crear una OT
de garantía (`es_garantia = true`, `orden_origen_id`), cuyos presupuestos nacen con total 0 por omisión.

### 4.4 Dinero
- Cada presupuesto calcula sus totales con `CalculadoraDeTotales` de `documentos` (PC §8.2), incluido el IVA según
  `config('documentos.iva_redondeo')` (decisión PC D1). El taller **solo suma** totales ya calculados (`Dinero::sumar`).
- El MVP trata los precios como netos (`workshop-v1.ts:3`): las líneas se crean con `precio_incluye_iva = false`.

---

## 5. Contratos con piezas comunes y cotizaciones

### 5.1 `clientes` (PC §6)
- Usa `Cliente` tal cual; el taller no guarda nombre, RUT ni contacto propios. Alta rápida de prospecto sin RUT
  permitida (PC §6).
- Registra `tal_equipos` como datos asociados al titular para ARCOP (§8): pedido PC-6.

### 5.2 `documentos` (PC §8.2)
- Registra los tipos `recepcion_ot` y `entrega_ot` con sus vistas Blade
  (`resources/views/documentos/recepcion_ot.blade.php`, `entrega_ot.blade.php`) y prefijos `REC-`, `ENT-`.
- Usa `emitir()`, la instantánea del cliente, el PDF privado con `pdf_sha256` y el QR opcional a URL firmada.
- `recepcion_ot`: sin líneas de dinero; incluye equipo (identificador **enmascarado**), falla reportada, accesorios,
  estado exterior, kilometraje, fecha prometida, condiciones del servicio y espacio de firma en papel.
- `entrega_ot`: copia de las líneas de los presupuestos aceptados, totales, pagado, garantía (días y fecha) y resultado.

### 5.3 Cotizaciones (§1.1; spec aún no escrita)
Lo que el taller necesita, como contrato:
1. Crear una cotización en borrador **con origen** (`origen_tipo = tal_ordenes`, `origen_id`) y cliente de la OT.
2. Emitirla (número, PDF, inmutable) y conocer su estado: `pendiente` (enviada y vigente), `aceptada`, `rechazada`,
   `vencida`, `anulada`.
3. `aceptar(cotizacion, EvidenciaDeAceptacion{canal, nombre, referencia, documento_sha256, actor|enlace})` y
   `rechazar(...)`, invocables desde la app del personal (actor) y desde el enlace público (actor nulo, evento de
   enlace).
   El MVP de cotizaciones exige receptor, referencia y confirmación (`insumo-spec-cotizaciones` §3, `domain.ts:21`):
   se respeta.
4. `anular(cotizacion, motivo)` para pendientes al cancelar la OT.
5. Evento de outbox `cotizacion.aceptada|rechazada|vencida {cotizacion_id, origen_tipo, origen_id}` para que el taller
   reaccione (liberar reservas) sin acoplarse a su máquina.
Si cotizaciones no ofrece origen ni evidencia estructurada, es **pedido PC-8** (va a esa spec).

### 5.4 `caja` (PC §8.3)
- Los cobros se registran contra la **OT** (`documento_tipo = tal_ordenes`). Requiere que `caja` acepte un modelo no
  `Documento` que implemente un contrato `Cobrable` (`total(): Dinero`, `admiteCobro(): bool`): **pedido PC-2**.
- `admiteCobro()` = `presupuestos_aceptados ≥ 1` y estado ∉ {`entregada`, `cancelada`} (regla del MVP: pago solo con
  autorización, `workshop-v1.ts:26`). Abono ≤ saldo y reembolso ≤ pagado los valida `caja`.
- Efectivo exige sesión abierta (`caja`). Gastos del taller = movimientos manuales de caja (`caj_movimientos`, retiro);
  los gastos no efectivos del MVP (transferencia) no son caja: se importan como movimiento informativo o se descartan
  (decisión D-9).

### 5.5 `inventario` (PC §8.4)
- `Inventario::reservar(articulo, bodega, cantidad, documento_ref, clave)` al **emitir** un presupuesto con repuestos
  (el MVP descuenta al agregar la línea, `workshop-v1.ts:24`); `liberar` si se rechaza, vence o anula; consumo
  (movimiento `venta` con `documento_tipo = tal_ordenes`) al **entregar**.
- Semántica de reserva (disponible vs. físico) no está definida en PC: **pedido PC-3**.
- Costeo `ultimo` (PC §8.4; el MVP fija `product.cost = l.cost` al recibir, `workshop.ts:16`).
- Compras parciales y proveedores: los da `inventario` sin cambios. El taller solo agrega en la OT el atajo «pedir
  repuesto faltante», que crea la `Compra` con `referencia = número de OT`.

### 5.6 `agenda` (PC §8.5; decisión PC D4 por omisión: la agenda del núcleo es para las verticales integradas)
- `Recurso` = técnico o puesto/elevador. Citas de **recepción** y de **entrega** con servicio y duración; sin traslape
  (regla del MVP, `workshop.ts:29`, ya cubierta por PC).
- Alta de OT desde una cita: `tal_ordenes.cita_id`. La cita queda en estado «atendida» (estado que declara el taller).
- Necesita ligar `Recurso` a una cuenta de usuario: **pedido PC-5**.

### 5.7 Archivos y PDF
- PDF: `documentos` (dompdf). Requisito de seguridad que el taller da por hecho y pide verificar en PC: dompdf con
  recursos remotos y PHP embebido **apagados** y `chroot` a las vistas (**pedido PC-7**; config de PC sin verificar).
- Fotos: PC no trae pieza de archivos. El taller implementa `tal_fotos` con
  `Hefesto\Shared\Imagen\DecodificadorAcotado::preparar($bytes, maximoPixeles:, maximoBytes:)` de
  `hefesto/laravel-shared`, que valida MIME por contenido (JPEG, PNG, WebP; nada de SVG), acota píxeles antes de
  decodificar y **re-codifica sin EXIF/GPS** devolviendo `ImagenPreparada{binario, extension, mime, sha256}`
  (`hefesto-laravel-shared/src/Imagen/DecodificadorAcotado.php:10-40`, `ImagenPreparada.php:8-19` **[V]** en la rama
  `plan/hefesto-laravel-shared`). **[SV]** en qué tag publicado está (el `CHANGELOG.md` no lo menciona; tags locales
  `v0.1.0`, `v0.2.0`; el scaffold pide `^0.1`). Si no está publicado, es prerrequisito (bloqueo B-6).
  Pedido PC-4: extraer `tal_fotos` a una pieza `archivos` cuando la necesite una segunda vertical.

### 5.8 Pedidos a piezas comunes (no están en PC)
| # | Pedido | Por qué |
|---|---|---|
| PC-1 | `Numerador::siguiente(tenant, tipo)` público sobre `doc_secuencias`, para entidades que numeran **al crear** (OT) | PC numera solo al emitir |
| PC-2 | `caja` acepta cobros contra un modelo que implemente `Cobrable` (no solo `Documento`) | la OT no es `Documento` (§3 C) |
| PC-3 | Definir la reserva: tabla o columna `reservado` en `inv_existencias`, disponible = físico − reservado, idempotencia por `clave` | PC nombra `reservar/liberar` sin modelo |
| PC-4 | Pieza `archivos` (subida privada, re-codificación, miniatura, servido por política) cuando haya 2 consumidores | taller, veterinaria y mantenciones suben fotos |
| PC-5 | `Recurso.usuario_id` nullable | imputar tiempos y citas a una cuenta |
| PC-6 | Registro de «datos asociados al titular» en `BuscaTitularesCompuesto`/ARCOP, para que exportar y suprimir un `Cliente` incluya `tal_equipos`, fotos y textos cifrados del taller | ARCOP por titular completo |
| PC-7 | dompdf endurecido (remoto y PHP apagados, chroot) y test que lo fije | PDF con texto de usuarios |
| PC-8 | (a cotizaciones) origen polimórfico, `EvidenciaDeAceptacion` estructurada y eventos de outbox de decisión | §5.3 |
| PC-9 | `documentos` admite un tipo sin líneas de dinero (`recepcion_ot`) | comprobante de recepción |
| PC-10 | (a U2/`comun`) **Guard de staff de la pyme fuera de la VPN**: guard y proveedor de usuarios propios del personal del tenant, distintos del guard de los operadores de Hefesto (Filament) y del `customer` de U7; MFA **obligatoria** (no opcional) con `sesion.acotada`, throttle de login por cuenta + `ip_hash`, y step-up MFA reutilizable desde Inertia (`requiresStepUpMfa` de la transición 9) | el mecánico y la recepción no están en la VPN (decisión 2026-12-01). **[SV]** nombre del guard y si U2 ya lo define: la consola `/consola` del preset `inertia-react` usa hoy `auth`, `sesion.acotada` y `mfa` sobre el guard por omisión (`presets/inertia-react/archivos/routes/consola.php:160-169` **[V]**), pensada para operador, no para personal de pyme expuesto |
| PC-11 | **Shell de la app Inertia del personal** (prefijo propio, p. ej. `/app`, distinto de `/consola`): layout, navegación por permisos, props compartidas mínimas (usuario: id, nombre visible, permisos; tenant: nombre de fantasía; sin correo, RUT ni teléfono), CSP con nonce, sin caché para autenticados, `throttle` por grupo y la batería de tests de frontera del preset (`PropsCompartidasSinPiiTest`, `PropsDeLaConsolaSonDataTest`, `TiposGeneradosAlDiaTest`, `ZiggyListaBlancaTest`, `InertiaVaSoloEnLaConsolaTest` adaptado) | hoy el preset solo monta `/consola` (`presets/inertia-react/preset.json` **[V]**); cada vertical no debe armar su propio shell |
| PC-12 | Componentes React del kit para la operación: tablero por estado con alternativa «Mover a…», diálogo de transición con motivo y error de guarda en texto, subida de fotos con redimensión en el navegador y progreso, galería con miniaturas de tamaño fijo, cronómetro de tiempos, lista filtrable paginada, botones 44×44 | el preset trae solo `Boton, Campo, Marco, Modal, Tabla, SelectorDeTema` (`resources/js/consola/components/ui/` **[V]**) y `hefesto-laravel-ui` no tiene React (§12.3) |
| PC-13 | (a `hefesto-php`) Equivalente Inertia de `StateMachineActions`: las transiciones permitidas para el `Actor` y la OT, calculadas en el servidor y entregadas como Data class (`TransicionDisponibleData{accion, etiqueta, requiere_motivo, requiere_step_up}`), con el mismo endpoint de ejecución para todas las máquinas | `StateMachineActions::for` es de Filament; sin esto cada vertical repite la lógica de qué botón mostrar |

### 5.9 Qué queda bloqueado hasta que existan
| Bloqueo | Depende de | Bloquea |
|---|---|---|
| B-1 | `comun` + `clientes` | todo el módulo |
| B-2 | `documentos` (+ PC-1, PC-9) | alta de OT con número y comprobantes (F1) |
| B-3 | módulo cotizaciones (+ PC-8) | presupuestos y aprobación (F2) |
| B-4 | `inventario` (+ PC-3) | reserva y consumo de repuestos (F2) |
| B-5 | `caja` (+ PC-2) | cobros y entrega con saldo 0 (F3) |
| B-6 | `DecodificadorAcotado` publicado en un tag de `laravel-shared` que el scaffold pueda pedir | fotos (F1) |
| B-7 | `agenda` (+ PC-5) | citas (F4) |
| B-8 | U2 (cuentas y roles del tenant) | roles reales por persona; hasta entonces, roles (`spatie/laravel-permission`) sembrados por el módulo |
| B-9 | `importador` | importación (F6) |
| B-10 | R2 | boleta/factura del servicio (fuera de v1; riesgo legal R-2) |
| B-11 | PC-10 + PC-11 (guard de staff fuera de VPN con MFA y shell Inertia del personal) | **pantallas** de F1–F4; el dominio (Actions, Policies, Data classes y sus tests) sí avanza |
| B-12 | PC-12, PC-13 y la parada con César sobre cada pantalla nueva | integración de cada pantalla de la app del personal |

---

## 6. Permisos y roles

### 6.1 Tenant
`PerteneceATenant` + `TenantScope` en todos los modelos `tal_*`; `TenantFijo` por omisión (una isla = un tenant). El
tenant nunca sale de la petición (PC §3.1). La ruta pública resuelve el tenant **desde el enlace** (fila de
`tal_enlaces` buscada por hash, sin scope), y a partir de ahí todas las consultas van con ese tenant.

### 6.2 Roles del módulo (plantillas; los nombres finales los fija U2)
| Permiso | dueno | recepcion | mecanico | caja |
|---|---|---|---|---|
| Ver lista y ficha de OT | ✓ | ✓ | ✓ (sin contacto del cliente, §8.2) | ✓ |
| Crear OT, editar recepción, subir fotos de recepción | ✓ | ✓ | — | — |
| Diagnóstico, tareas, tiempos, controles, fotos técnicas | ✓ | — | ✓ | — |
| Armar y emitir presupuesto | ✓ | ✓ | ✓ (borrador; emitir: dueno/recepcion) | — |
| Registrar aceptación o rechazo (canal no-enlace) | ✓ | ✓ | — | — |
| Generar/revocar enlace público | ✓ | ✓ | — | — |
| Cobros, reembolsos (vía `caja`) | ✓ | — | — | ✓ |
| Entregar | ✓ | ✓ | — | ✓ |
| Cancelar (8) | ✓ | ✓ | — | — |
| Cancelar autorizada (9), anular tiempo ajeno, eliminar foto | ✓ (step-up MFA en 9) | — | — | — |
| Garantías: abrir / cerrar | ✓ | ✓ | revisar | — |
| Exportar datos del taller | ✓ | — | — | — |

Mapeo propuesto a U2: Dueño → dueno; Encargado → recepcion + caja; Vendedor → recepcion. «Mecánico» no existe en U2:
**[SV]** si U2 admite roles adicionales por módulo; si no, pregunta abierta (R-9).

Estos cuatro roles son del **guard de staff de la pyme** (PC-10) y se usan solo en la app Inertia del personal. Los
permisos son de `spatie/laravel-permission` (dependencia de Shield, que el scaffold fija en `composer.json:18` **[V]**)
con prefijo `taller.`; **[SV]** que el guard de staff de la pyme pueda tener sus propios roles sin chocar con los del
guard de Filament. Aparte existe el rol **`operador_hefesto`** (guard de Filament, tras VPN), que no es de la pyme:
ver §6.3.2.

### 6.3 Frentes: app del personal (Inertia) y consola de operador (Filament)

*(Versión anterior, reemplazada el 2026-12-01 por decisión de César: «El personal de la pyme trabaja en Inertia +
React; Filament queda tras la VPN solo para los agentes de Hefesto». Decía: panel Filament + Livewire `->spa()` con
`OrdenResource`, `EquipoResource` y `GarantiaResource` para el personal del taller, transiciones con
`StateMachineActions::for(Orden::class, …)` y Shield en páginas y widgets.)*

#### 6.3.1 Reglas únicas, dos frentes
Todas las reglas viven en Actions (`Hefesto\Modulos\Taller\Acciones\*`) y Policies (`…\Politicas\*`). Las Actions
reciben un `Actor` inmutable (`id`, `guard`, `tipo` ∈ `personal|operador|enlace|sistema`, `tenant_id`, roles) que
**arma cada frente** desde el usuario autenticado de su guard, nunca desde la petición (mismo patrón que soporte §4.2).
La app del personal, la consola de operador, el enlace público, la API futura y los comandos solo llaman Actions. Test
de arquitectura (Pest `arch()`): nada bajo `…\Http\`, `…\Filament\` ni `…\Publico\` escribe modelos `tal_*` directo.

#### 6.3.2 App del personal del taller (Inertia + React + TypeScript), fuera de la VPN
- Prefijo propio del shell del personal (PC-11), guard de staff de la pyme (PC-10), MFA obligatoria, `sesion.acotada`.
- Páginas: **Órdenes** (lista por estado, paginada, filtros por estado, técnico y fecha prometida); **Tablero** por
  estado con «Mover a…» (sin arrastre); **Ficha de OT** con pestañas Recepción · Diagnóstico · Presupuestos · Tareas y
  tiempos · Fotos · Cobros · Historial; **Alta de OT** (cliente, equipo, recepción, fotos); **Equipos**; **Garantías**;
  **Mis tareas** del mecánico (vista de foso, 44×44).
- Props **siempre** como Data classes de `spatie/laravel-data` con tipos TS generados por `typescript-transformer`,
  nunca a mano; ningún modelo Eloquent viaja a Inertia sin Data class (el preset fija `spatie/laravel-data` ^4.23 y
  `spatie/laravel-typescript-transformer` ^3.3 y lo vigila con `PropsDeLaConsolaSonDataTest`/`TiposGeneradosAlDiaTest`,
  `presets/inertia-react/preset.json` **[V]**). Data por rol, no una sola con campos ocultos en la vista:
  `OrdenListaData`, `OrdenFichaRecepcionData` (con contacto del cliente), `OrdenFichaMecanicoData` (**sin** RUT,
  teléfono, correo ni dirección; ver §8.2), `PresupuestoData`, `TareaData`, `RegistroTiempoData`, `FotoData` (URL
  firmada corta, `ancho`, `alto`), `GarantiaData`, `TransicionDisponibleData` (PC-13).
- Transiciones: el servidor calcula las permitidas para el `Actor` (PC-13) y la página solo pinta botones; ejecutar
  siempre re-autoriza en la Action.
- Nunca React dentro de una página Filament/Livewire, ni Livewire dentro de esta app: cada página es Inertia completa.
- **Toda pantalla nueva** se diseña en lienzo (Claude Code Design, sin v0) y pasa por **parada con César** antes de
  integrarse (B-12).

#### 6.3.3 Consola de operador de Hefesto (Filament + Livewire `->spa()`, tras VPN)
Solo para agentes de Hefesto (soporte, corrección de datos, auditoría), guard de Filament, MFA, Shield. Mínimo de
recursos: `OrdenResource` de **solo lectura** con historial (`com_transiciones`) y eventos de enlace; acción
«corregir dato» que llama la misma Action que la app del personal, con motivo obligatorio y auditoría con el operador
como actor; revocar un enlace público; ver el informe del importador. Sin alta de OT, cobros ni entregas: eso es
operación de la pyme. Policies por Resource y `HasPageShield`/`HasWidgetShield` (CLAUDE.md del scaffold: sin policy
Filament permite todo **[V]**). El acceso de un operador a datos de un tenant cliente queda en `activity_log` (sin PII).

---

## 7. Seguridad

### 7.1 IDOR en la app del personal y en la consola
*(Antes «IDOR en el panel», centrado en Livewire; ajustado el 2026-12-01 al nuevo frente Inertia.)*
- `TenantScope` (falla cerrado) + Policy por registro en **cada** endpoint Inertia (GET de página y cada POST/PUT/
  DELETE), con `authorize` en el controlador **y** re-autorización en la Action. Las rutas usan ULID; el número
  `OT-…` es solo texto, nunca clave de ruta.
- Hijos (tareas, tiempos, fotos, presupuestos, controles) se resuelven **siempre** a través de la OT ya autorizada
  (`$orden->fotos()->findOrFail($id)`), nunca por id suelto; un id ajeno da 404.
- Data classes de entrada con lista cerrada de campos (nunca `request()->all()`); el `tenant_id`, el actor, los montos
  y el técnico imputado los pone el servidor.
- En la consola de operador (Filament) sigue valiendo: acciones Livewire re-autorizadas en el método y propiedades con
  ids marcadas `#[Locked]`.
- Test candado: un usuario de otro tenant recibe 404 en cada ruta de la app (recorrido de todas las rutas con ULID
  ajeno); un mecánico recibe `OrdenFichaMecanicoData` y el JSON de la respuesta `X-Inertia` no contiene teléfono,
  correo, RUT ni dirección del cliente (búsqueda de los valores demo en el cuerpo); sin permiso no aparece el ítem en la
  navegación **y** la ruta responde 403/404.

### 7.1-bis Superficie nueva: la app del personal fuera de la VPN
Antes el personal entraba por un panel tras VPN; ahora su app es alcanzable desde internet. Controles obligatorios:
- **MFA obligatoria** para todo el guard de staff de la pyme (no se puede desactivar por usuario) y step-up MFA en
  `cancelar_autorizada`, anular tiempo ajeno y eliminar foto (PC-10).
- **Throttle**: login por cuenta y por `ip_hash`; grupo de rutas con limitador propio (como `throttle:consola`);
  subida de fotos con tope por usuario y minuto.
- **CSRF** con el token XSRF de Laravel en toda mutación Inertia; ninguna mutación por GET.
- **Props compartidas** (`HandleInertiaRequests::share`) mínimas: id y nombre visible del usuario, permisos, nombre de
  fantasía del taller; nunca correo, RUT, teléfono ni datos del cliente. Test `PropsCompartidasSinPiiTest` del preset
  aplicado al shell del personal (PC-11).
- **Sesión**: `sesion.acotada` (caducidad por inactividad), rotación de contraseña cierra sesiones, cookies `Secure`,
  `HttpOnly`, `SameSite=Lax`; sin caché para autenticados; CSP con nonce heredada.
- **Exposición**: túnel/WAF igual que la cara pública del núcleo **[SV]** (lo define la plataforma); la consola de
  operador (Filament) sigue solo por VPN y su guard no se acepta en las rutas de la app del personal ni al revés.
- Ziggy con lista blanca: la app del personal no publica rutas de la consola ni del enlace público.

### 7.2 Enlace público (seguimiento y aprobación)
- Token: 32 bytes de `random_bytes`, base64url (43 caracteres). En base solo `sha256(token)` (`token_hash` único); la
  búsqueda es por hash exacto, sin ids ni números de OT en la URL (`/t/{token}`). No enumerable.
- Expiración: seguimiento hasta `entregada_en + enlace_seguimiento_dias_post_entrega` (30) o la cancelación; aprobación
  `enlace_aprobacion_horas` (72) o `vigente_hasta` de la cotización, lo que ocurra antes. **Un solo uso** para decidir:
  tras aprobar o rechazar, `consumido_en` y el enlace queda de solo lectura.
- Generar uno nuevo revoca los anteriores del mismo propósito. Revocación manual en la app del personal (y, para
  soporte, en la consola de operador).
- Respuesta uniforme para no encontrado, vencido o revocado: misma página «Este enlace ya no está disponible», mismo
  código (404) y tiempo similar; se registra `rechazo_acceso` solo si el hash existe.
- Throttle por `ip_hash` (60/min lectura, 5/min decisiones) y por enlace (10 decisiones fallidas → revocado).
- Cabeceras: `Referrer-Policy: no-referrer`, `Cache-Control: no-store`, `X-Robots-Tag: noindex`, CSP con nonce del
  núcleo. El token **no se registra en logs**: middleware que reescribe la ruta en el contexto de log y en
  `activity_log` solo guarda `enlace_id`.
- Aprobación: POST con CSRF (sesión anónima de la página Inertia), casilla de conformidad con texto versionado
  («Autorizo el presupuesto N° … por $…»), nombre declarado y sha256 del PDF que se mostró; el servidor rechaza si el
  sha256 no coincide con `pdf_sha256` emitido (el presupuesto cambió). Clave de idempotencia por enlace.
- Qué muestra (minimización): nombre de fantasía del taller, número de OT, tipo/marca/modelo del equipo con identificador
  enmascarado (últimos 3), estado y fechas, presupuesto (líneas y totales) y fotos marcadas `visible_cliente`. **No**
  muestra RUT, teléfono, correo ni dirección del cliente, ni diagnóstico interno, ni tiempos.
- Riesgo residual: quien tenga el enlace (reenviado) puede aprobar. Se mitiga con vencimiento corto, un solo uso y
  aviso al taller; una verificación por código al teléfono del cliente queda para cuando exista R7/U1 (D-11).

### 7.3 Valor de la aprobación
Es evidencia simple (registro con hora, `ip_hash`, `ua_hash`, nombre declarado y sha256 del documento), no firma
electrónica avanzada. **[SV]** su suficiencia probatoria frente a la Ley 19.496 y la Ley 19.799: revisar con un
abogado antes de venderlo como «aprobación firmada».

### 7.4 Subida de fotos
- *(Reemplazado el 2026-12-01 por decisión de César: decía Filament `FileUpload` con FilePond.)* Subida desde la app
  del personal: formulario Inertia multipart (`useForm` con archivo) **[SV]** (confirmar con context7 la API de
  subida de archivos de Inertia 3 antes del plan) hacia un endpoint autenticado con Policy sobre la OT; Data class de
  entrada con `etapa`, `descripcion` y el archivo; tipos `image/jpeg|png|webp`, tope `foto_max_bytes`; disco privado.
  Redimensión en el navegador antes de subir (componente PC-12) como comodidad, nunca como control: el servidor no
  confía en ella.
- Servidor: `DecodificadorAcotado::preparar(..., maximoPixeles: 16_000_000, maximoBytes: 8 MiB)` → se guarda **solo**
  el binario re-codificado (sin EXIF, GPS ni miniaturas incrustadas) y su sha256; se genera miniatura (≤ 480 px de lado)
  con la misma vía; se borra el temporal de la petición en el acto. MIME por contenido, nunca por extensión.
- Ruta de almacenamiento `taller/{tenant}/{orden}/{ulid}.{ext}`, nombre del cliente descartado. Se sirve por una ruta
  autenticada con Policy (o URL firmada de 5 minutos para el enlace público, solo fotos `visible_cliente`), con
  `Content-Type` fijo, `X-Content-Type-Options: nosniff` y `Content-Disposition: inline`.
- Bomba de descompresión y SVG cubiertos por el decodificador. Trabajo pesado (miniatura) en un job `ShouldQueue` si el
  p95 de la subida supera 1 s (medir en F1).
- Fotos de vehículos muestran patentes y a veces personas: se advierte en la UI y se excluyen del enlace salvo marca.

### 7.5 Inyección y otros
- Eloquent con bindings; sin SQL crudo con entrada de usuario. Búsqueda por patente/serie/RUT exacta por hash.
- PDF: Blade con `{{ }}` (escapado) y dompdf endurecido (PC-7); ningún HTML de usuario.
- Exportaciones CSV/XLSX: neutralizar fórmulas (prefijo `'` en celdas que empiezan con `= + - @`).
- SSRF: el módulo no hace peticiones salientes. El QR apunta a una URL propia firmada.
- Mensajes de error de dominio en español sin datos internos; excepciones no controladas → página genérica.

---

## 8. Ley 21.719

### 8.1 Base de licitud por dato
| Dato | Titular | Base de licitud | Finalidad |
|---|---|---|---|
| Cliente (nombre, RUT, contacto, dirección) | cliente | ejecución del contrato de servicio y medidas precontractuales (presupuesto) | gestionar la OT, contactar por el servicio, cobrar |
| Equipo/vehículo (patente, serie, IMEI, VIN, marca, modelo) | cliente (dato indirectamente identificable) | ejecución del contrato | identificar el bien recibido y devuelto |
| Falla reportada, notas | cliente | ejecución del contrato | diagnóstico |
| Fotos de recepción/entrega | cliente y terceros que aparezcan | ejecución del contrato e interés legítimo del taller (prueba del estado del bien ante reclamos) | evidencia de estado |
| Tiempos, tareas, autoría de acciones | personal del taller | ejecución del contrato de trabajo e interés legítimo (trazabilidad) | control de trabajo y auditoría |
| Evento de aprobación (`ip_hash`, `ua_hash`, nombre declarado) | cliente | ejecución del contrato e interés legítimo (prueba de autorización) | evidencia |
| Documentos de entrega y cobros | cliente | obligación legal (tributaria) y contrato | respaldo contable |

**[SV]** los artículos exactos de la Ley 21.719 que corresponden a cada base: citarlos en el RAT tras revisión legal.

### 8.2 Minimización
- El taller no duplica datos del cliente: los lee de `clientes`.
- El mecánico no ve contacto ni RUT del cliente (`mecanico_ve_contacto_cliente = false`). Con el frente Inertia
  (2026-12-01) esto se garantiza **en la Data class, no en la vista**: el controlador elige `OrdenFichaMecanicoData`,
  que **no tiene** campos de RUT, teléfono, correo ni dirección; ocultarlos en React no cuenta, porque las props viajan
  completas al navegador. Test: la respuesta JSON `X-Inertia` para un mecánico no contiene esos valores, y falla si se
  agrega a propósito un campo de contacto a `OrdenFichaMecanicoData` (revertir después).
- Lo mismo para listas y tablero: `OrdenListaData` lleva nombre del cliente e identificador enmascarado, nada más.
- Identificador del equipo enmascarado en PDF de recepción, enlace y listas; completo solo en la ficha.
- `ip_hash`/`ua_hash` (HMAC con clave del índice ciego), nunca IP en claro.
- Sin geolocalización: el decodificador elimina GPS.

### 8.3 Cifrado
`CifradoCast` en `tal_equipos.identificador`, `notas`; `tal_ordenes.falla_reportada`; `tal_presupuestos.aceptado_por_nombre`,
`evidencia_referencia`; `tal_garantias.motivo`; `tal_eventos_enlace.nombre_declarado`. Hash de búsqueda en
`identificador_hash`. Las fotos van en disco privado; cifrado en reposo del disco **[SV]** (depende del volumen de la
isla en Contabo: anotar en RAT).

### 8.4 Registro de tratamiento
El módulo declara su `Finalidad` («Gestión de órdenes de trabajo de taller»), categorías de dato, bases (8.1), encargados
(hosting de la isla) y plazos (8.6) para `privacidad:rat --estricto`. Test: `privacidad:rat` lista la finalidad del
taller con todos sus campos.

### 8.5 Exportación y supresión
- Exportar un `Cliente` (ARCOP vía PC-6) incluye sus equipos, OT (número, fechas, estados, falla, diagnóstico), presupuestos
  (PDF), cobros, garantías y fotos (como archivos), en JSON + ZIP.
- Suprimir: `EvaluacionDeSupresion` responde **no procede en parte** mientras haya (a) garantía vigente o reclamo
  abierto, (b) saldo o cobro en disputa, (c) documentos bajo conservación tributaria. Lo que sí procede se aplica ya:
  fotos sin reclamo abierto se borran, `notas` y `falla_reportada` se purgan, identificador del equipo se reemplaza por
  seudónimo HMAC. Los documentos emitidos quedan con la instantánea seudonimizada (PC §6, decisión PC D2).
- Supresión de un usuario del taller (personal): sus registros de tiempo y autoría quedan con el id de usuario
  anonimizado por U2 **[SV]** (U2 define el destino de la cuenta).

### 8.6 Conservación
| Dato | Plazo propuesto | Fundamento |
|---|---|---|
| Documentos de entrega y cobros | 6 años desde el cierre del ejercicio **[SV]** | conservación tributaria (Código Tributario); confirmar con contador |
| OT, presupuestos, evidencias de aprobación | hasta el fin de la garantía + 2 años **[SV]** | prueba ante reclamos de consumo; confirmar plazo de prescripción de la Ley 19.496 |
| Fotos | fin de la garantía + 90 días, o cierre del último reclamo | minimización |
| Enlaces y eventos de enlace | 1 año desde el vencimiento | evidencia de aprobación |
| Registros de tiempo | igual que la OT | |

Comando programado `taller:retencion` (rol `sistema`) que aplica los plazos y deja constancia en `activity_log`.

### 8.7 Seudonimización antes de servicios externos
v1 no envía datos a terceros. El outbox (`documento.emitido`, eventos de cotización) lleva solo ids y montos (PC §5). El
botón «compartir por WhatsApp» abre `wa.me` en el dispositivo del usuario con un texto que contiene **solo** el enlace y
el número de OT, sin nombre ni patente. Si un plan futuro usa un LLM o servicio externo (diagnóstico asistido), entra con
seudonimización previa y su propia evaluación.

---

## 9. Accesibilidad y rendimiento

### 9.1 WCAG 2.2 AA (uso en terreno)
- Área táctil **44×44** en todo lo que se usa en el foso o el mesón: botones de transición, casillas de control y de
  tareas, cámara/subida, cronómetro de tiempos. La densidad compacta del kit (orden de César: solo tablas, listas y
  formularios, con piso táctil) no aplica a esas acciones.
- Contraste 4.5:1 texto y 3:1 UI en claro y oscuro; estado de la OT con texto + ícono, nunca solo color (insignias del
  tablero).
- Tablero por estado: alternativa sin arrastre (botón «Mover a…» con la transición), porque el arrastre no es accesible
  y además saltaría guardas.
- Diálogos de transición atrapan el foco y cierran con `Esc`; errores de guarda descritos en texto («Quedan 2 tareas
  pendientes»).
- Página pública: lector de pantalla (totales con `aria-describedby` del desglose IVA), zoom 200 %, `prefers-reduced-motion`,
  formulario de aprobación con label y error en texto, sin CAPTCHA visual (si se agrega Turnstile, en modo no
  interactivo).

### 9.2 Rendimiento
- Lista de OT paginada (25), eager loading de cliente y equipo; descifrado solo de lo visible. Sin sondeo en el
  tablero (recarga parcial de Inertia con `only:` al volver el foco o con botón «Actualizar»).
- App del personal: INP < 200 ms (meta 150) en el tablero y la ficha; code splitting por página.
- Miniaturas para listas y galería; `width`/`height` desde el primer render (`ancho`/`alto` en `tal_fotos`) → CLS < 0.1.
- Índices de §4.2 cubren las consultas del tablero (`tenant_id, estado, prometida_para`) y del técnico.
- Página pública: LCP < 2,5 s en 4G (sin imágenes grandes arriba del pliegue; fotos con `loading="lazy"`), INP < 200 ms.
- Medición: `e2e` de rendimiento e interacción del scaffold sobre la ficha de OT y la página pública.

---

## 10. Importación y semilla

### 10.1 Importación del MVP (mapeador `TallerV2` sobre el importador de PC §7)
| Origen | Destino | Regla |
|---|---|---|
| `settings.warranty` | `config` / informe | se informa; no se escribe config desde el import |
| `customers` | `Cliente` (mapeador común) | |
| `technicians` (nombres) | `age_recursos` (técnicos); cuentas de usuario **no** se crean | resolución por nombre normalizado; ambigüedad = rechazo (PC §7) |
| `inventory`, `services` | `Articulo` producto/servicio (común); `services.minutes` → duración del servicio en agenda | |
| `orders` | `tal_equipos` (de `device`, `type`, `serial`) + `tal_ordenes` | `id` → `numero OT-00{id}`; estado mapeado (Recibido→recibida, Diagnóstico→en_diagnostico, Por aprobar→por_aprobar, En reparación→en_reparacion, Listo→lista, Entregado→entregada, `cancelled`→cancelada); `due`→`prometida_para`; `warrantyDays`/`deliveredAt` → garantía |
| `orders.lines` | una cotización por OT (secuencia 1), emitida; `approved` → aceptada con canal `presencial` y referencia «importado»; si no, pendiente | numeración de cotizaciones: siguiente = máx + 1 |
| `orders.payments` | `Cobro` contra la OT, con `sesion_caja_id` resuelto por `sessionId` | |
| `orders.history` | `com_transiciones` con `actor_rol = importado` | |
| `orders.checklist`, `tasks`, `timeEntries` | `tal_controles`, `tal_tareas`, `tal_registros_tiempo` (usuario = cuenta técnica «importado», técnico original en descripción) | |
| `orders.photos` (base64) | `tal_fotos` pasando por `DecodificadorAcotado` | fotos rechazadas se listan en el informe, no frenan la corrida |
| `claims` | `tal_garantias` | |
| `appointments` | `age_citas` | cliente por nombre → `Cliente` si es único; si no, cita sin cliente y aviso |
| `suppliers`, `purchases`, `movements`, `cashSessions`, `expenses` | mapeadores de `inventario` y `caja` | `expenses` no efectivo: D-9 |
| `audit` | `activity_log` (`log_name = importado`) **sin** `detail` (puede traer nombres, §2.5-3) | |

**Stock**: el MVP ya descontó los repuestos de OT abiertas (`workshop-v1.ts:24`). Al importar: físico =
`stock + Σ qty` de líneas con `productId` en OT no entregadas ni canceladas; esas cantidades entran como reserva. En OT
entregadas, el consumo ya está en `stock` y se registra un movimiento histórico sin efecto.

**Dinero**: el informe compara, por OT, `round(Σ qty·price × 1,19)` del MVP contra el total recalculado por
`CalculadoraDeTotales`. Cualquier diferencia rechaza la corrida y la lista (R-4).

Modo: `php artisan importar:estado <archivo> --formato=hefesto-taller` (ensayo) y `--ejecutar --aprobacion=<ruta>`
(PC §7).

### 10.2 Aceptación del importador
El `seed()` del MVP importa sin errores; segunda corrida 0 creados; Σ cobros y Σ totales cuadran al peso; stock físico
y reservado según la regla de arriba; una foto con EXIF entra sin EXIF (sha256 distinto del original); un técnico
duplicado por nombre rechaza la corrida sin escribir.

### 10.3 Semilla demo (ficticia)
`TallerDemoSeeder`: 1 taller de fantasía, 6 clientes con `ChileProvider` de Faker (RUT válidos generados) y correos
`@demo.invalid`, teléfonos de la serie `+56 9 0000 xxxx`, 8 equipos (3 vehículos con patentes de formato válido
generadas al azar y marcadas demo, 5 equipos con series `DEMO-…`), 10 OT repartidas en todos los estados (incluida una
con presupuesto complementario, una devuelta sin reparar, una cancelada y una con garantía abierta), fotos generadas
(rectángulos con texto, sin personas ni patentes reales). Nada del `seed()` del MVP ni de sus datos de contacto.
Los datos demo se marcan como demo (acuerdo C1 de graduar, inventario §3.2).

---

## 11. Fases de entrega

Cada fase: plan sellado → TDD (MiniMax construye) → PHPStan 8, Pest, Pint, escáneres → revisión. Tests en
`tests/Generador/Modulos/Taller/` con `Arranque` (patrón `requerimientos`).

*(Ajuste del 2026-12-01: F1–F4 entregan dominio + pantallas de la **app Inertia del personal**, no recursos
Filament. El dominio de cada fase —Actions, Policies, Data classes y sus tests— puede avanzar antes que el shell
(B-11); cada pantalla se integra recién tras la **parada con César** sobre su diseño en lienzo (B-12). La consola de
operador Filament es la fase F0-b.)*

| Fase | Contenido | Bloqueos | Criterio de aceptación verificable |
|---|---|---|---|
| F0 | Esqueleto del módulo: provider, config, migraciones, modelos con tenant, máquina JSON validada, Policies, `Actor`, roles sembrados | B-1 | migra en Postgres y MariaDB; `Machine::fromFile` carga la máquina; tenant ajeno 404 / sin tenant 0 filas; `NingunPermisoHuerfanoTest` verde; test `arch()` de §6.3.1 |
| F0-b | Consola de operador Hefesto (Filament tras VPN): `OrdenResource` de solo lectura, corrección con motivo vía Action, revocar enlace, Shield | F0 | el guard de staff de la pyme no entra a la consola y el de Filament no entra a la app del personal (ambos sentidos, 403/redirect); corrección deja auditoría con el operador como actor; sin acciones de alta/cobro/entrega en la consola |
| F1 | Equipos, alta de OT con número, comprobante de recepción PDF, diagnóstico, tareas, tiempos, controles, fotos; pantallas Inertia Órdenes, Alta, Ficha (Recepción, Diagnóstico, Tareas y tiempos, Fotos), Mis tareas | B-2, B-6; pantallas: B-11, B-12 | test MVP `:6` hasta «Diagnóstico»; foto con GPS guardada sin GPS; SVG y bomba rechazados; tiempo imputado al usuario que lo registra; mecánico sin contacto del cliente **en el JSON `X-Inertia`** (§8.2); MFA exigida al personal; throttle 429; `tsc --noEmit`; `TiposGeneradosAlDiaTest` y `PropsCompartidasSinPiiTest` sobre el shell |
| F2 | Presupuestos vía cotizaciones (inicial y complementario), aceptación/rechazo en la app del personal con evidencia, reserva y liberación de stock, `devolver_sin_reparar`; pestaña Presupuestos | B-3, B-4; pantallas: B-11, B-12 | «En reparación» sin aceptación falla con «autorización»; presupuesto aceptado inmutable; rechazado libera reserva una sola vez; sha256 de evidencia = `pdf_sha256` |
| F3 | Cobros contra OT, entrega con comprobante, consumo de stock, garantía y reclamos, cancelaciones 8 y 9; pestaña Cobros, Tablero, Garantías | B-5; pantallas: B-11, B-12 | test MVP `:6` completo (efectivo sin caja falla; calidad pendiente falla; garantía 90 días; segunda garantía abierta falla); test `:7` (cancelar restituye una vez; con pagos falla); 9 exige step-up MFA **desde Inertia** (PC-10) |
| F4 | Agenda: citas de recepción/entrega, OT desde cita; pantalla de citas en la app del personal | B-7; pantallas: B-11, B-12 | test MVP `:10` (traslape 10:45 falla, 11:00 cabe) |
| F5 | Página pública Inertia (seguimiento + aprobación) | F2, F3; **parada con César** antes de integrar | token 256 bits; vencido/revocado/inexistente dan la misma respuesta; segundo uso de aprobación falla; throttle 429; sin PII del cliente en props (`PropsCompartidasSinPiiTest` del preset); tipos TS generados (`TiposGeneradosAlDiaTest`); token ausente de logs |
| F6 | Importador `hefesto-taller` v2 + semilla demo | B-9 | §10.2 |
| F7 | ARCOP, RAT, retención, e2e a11y/rendimiento/móvil | F1–F6 | exportar/suprimir según §8.5; `privacidad:rat --estricto` lista el taller; Playwright accesibilidad y móvil (44×44) verdes en claro y oscuro; LCP/INP en rango |

Pruebas transversales obligatorias: paridad de reglas con `tests/workshop.test.mjs:6-11` traducidas a Pest; concurrencia
(dos `entregar` simultáneos → uno falla por estado; dos cobros con la misma clave → uno); sin PII en `activity_log` ni
`com_transiciones` (búsqueda de nombre, RUT y patente demo en esas tablas = 0); IDOR entre tenants recorriendo **todas**
las rutas Inertia de la app del personal con ULID ajeno (404); separación de guards personal ↔ operador; capturas
escritorio y móvil, claro y oscuro, de cada pantalla aprobada por César.

---

## 12. Riesgos abiertos y decisiones

### 12.1 Riesgos abiertos
- ~~**R-1. Panel Filament vs. U2.**~~ **Resuelto el 2026-12-01 por decisión de César:** «El personal de la pyme
  trabaja en Inertia + React; Filament queda tras la VPN solo para los agentes de Hefesto. Las pantallas nuevas pasan
  por César (parada obligatoria) antes de integrarse.» Aplicado en §6.3, §7.1-bis, §8.2 y §11 (D-18). Texto original:
  la spec U2 (rama `hefesto-u2-u6-spec`, `2026-11-29-nucleo-equipo-e-invitaciones-design.md:19-27` **[V]**) pone a
  staff de Hefesto en Filament tras VPN y al dueño de la pyme y su gente en la app Inertia; el panel del taller en
  Filament chocaba con eso, porque un mecánico en el taller no está en la VPN.
- **R-2. Documento tributario.** Sin R2 el taller entrega un comprobante no tributario; la prestación del servicio exige
  boleta o factura **[SV]** plazo y forma. No vender sin R2 o sin que el cliente emita por fuera.
- **R-3. Dependencias en cascada.** El módulo necesita 7 piezas + cotizaciones + 13 pedidos a PC (9 originales + PC-10 a PC-13 del 2026-12-01); cualquier cambio de
  nombre en PC obliga a re-sellar planes.
- **R-4. Redondeo.** Float del MVP vs. entero del núcleo; y la regla IVA por documento/por línea (PC D1) cambia totales.
- **R-5. Aprobación por enlace reenviado** (§7.2) y su valor probatorio (§7.3).
- **R-6. Equipos abandonados.** No hay regla para equipos no retirados (bodegaje, aviso legal, disposición) **[SV]**
  normativa aplicable; v1 solo avisa.
- **R-7. `DecodificadorAcotado`** no publicado en un tag (B-6) y memoria de GD con fotos grandes bajo Octane.
- **R-8. Default de base** `mariadb` en `presets/esquema.json` frente a «Hefesto usa Postgres»: definir en el plan.
- **R-9. «Mecánico» no es rol de U2** (§6.2).
- **R-10. Shell y guard del personal aún no existen** (PC-10, PC-11). Hasta que U2/`comun` los den, el taller puede
  construir dominio pero no pantallas; si cada vertical arma su propio shell, se multiplica la superficie pública.
- **R-11. Superficie pública nueva.** Todo endpoint de la app del personal queda expuesto a internet (antes tras VPN):
  un olvido de Policy o una Data class con PII de más ya no lo frena la red. Mitigación: §7.1, §7.1-bis y el recorrido
  IDOR de todas las rutas en §11; `/security-review` en el cierre de cada fase con pantallas.

### 12.2 Decisiones tomadas sin consultar (César puede revertirlas)
1. **D-1.** Enfoque A: OT propia (`tal_ordenes`) + presupuesto = cotización + comprobantes = `Documento`.
2. **D-2.** Número de OT al crear, desde `doc_secuencias` (pedido PC-1), formato `OT-001001`.
3. **D-3.** Se mantienen los 6 estados del MVP y su avance lineal; se agregan `pedir_aprobacion_adicional`,
   `devolver_sin_reparar` y `cancelar_autorizada` (solo dueño, step-up MFA).
4. **D-4.** Tareas pendientes bloquean `terminar` (paso a `lista`), no solo `entregar` como en el MVP.
5. **D-5.** Stock: reserva al **emitir** el presupuesto, consumo al **entregar**, liberación al rechazar/vencer/anular
   (el MVP descontaba al agregar la línea).
6. **D-6.** Aprobación todo-o-nada por presupuesto; la aprobación parcial se hace partiendo el presupuesto (p. ej.
   «diagnóstico» y «reparación» por separado).
7. **D-7.** Controles obligatorios para entregar: los 2 del MVP; lista configurable.
8. **D-8.** Tiempos imputados a quien los registra (el MVP los imputaba al técnico de la OT); corrección por anulación.
9. **D-9.** Gastos no efectivos del MVP: se importan solo al informe, no a caja.
10. **D-10.** Enlace de seguimiento 30 días post-entrega; de aprobación 72 h, un solo uso; respuesta uniforme 404.
11. **D-11.** Sin verificación por código al teléfono en v1 (espera R7/U1).
12. **D-12.** Fotos: hasta 30 por OT, 8 MiB y 16 MP, re-codificadas en servidor; ocultas al cliente salvo marca.
13. **D-13.** El mecánico no ve contacto ni RUT del cliente.
14. **D-14.** Garantía por omisión 90 días, congelada al entregar y solo para `resultado = reparada`; OT de garantía
    con total 0 por omisión.
15. **D-15.** Plazos de conservación de §8.6 como valores por omisión hasta revisión legal y contable.
16. **D-16.** Fotos implementadas en el módulo con `DecodificadorAcotado` hasta que exista la pieza `archivos` (PC-4).
17. **D-17.** Configuración por instalación (`config/taller.php`), sin pantalla de ajustes por tenant en v1.
18. **D-18. (Decisión de César, 2026-12-01; no es «sin consultar».)** El personal del taller usa la app Inertia +
    React + TS fuera de la VPN, con guard de staff y MFA; Filament queda como consola de operador de Hefesto tras VPN
    con recursos mínimos; reglas solo en Actions y Policies con un `Actor` por frente; minimización por rol en Data
    classes; toda pantalla nueva pasa por lienzo y parada con César. Reemplaza el panel Filament del personal que
    describía §6.3 (sin número de decisión en la versión anterior).

### 12.3 No verificado
- Tag publicado de `laravel-shared` con `Hefesto\Shared\Imagen\*`.
- ~~API de redimensión de `FileUpload` en Filament 5 (FilePond).~~ (reemplazado el 2026-12-01: las fotos se suben
  desde Inertia) → API de subida de archivos de Inertia 3 (`useForm` multipart) y redimensión en el navegador.
- Nombre y existencia del guard de staff de la pyme fuera de VPN en U2 (PC-10); si los roles del personal y los de
  Filament conviven en `spatie/laravel-permission` por guard sin choques.
- Exposición de la app del personal (túnel/WAF) que define la plataforma.
- Configuración de dompdf en PC (remoto/PHP apagados).
- Si U2 admite roles por módulo («mecánico»).
- Plazos legales (tributario, Ley 19.496, equipos abandonados) y artículos de la Ley 21.719 por base de licitud.
- Kit React: `hefesto-laravel-ui` entrega **solo tokens** a React («This sync carries tokens only… `window.HefestoUi` is
  empty», `hefesto-laravel-ui/ds-bundle/README.md:3-5` **[V]**); los componentes React salen del preset `inertia-react`
  (`components/ui/{Boton,Campo,Marco,Modal,Tabla,SelectorDeTema}.tsx`, según el insumo de núcleo §3.1; **[V]** el
  2026-12-01 que esos seis archivos existen en `presets/inertia-react/archivos/resources/js/consola/components/ui/` del
  checkout `feature/headless-api-openapi-contract`). Lo que falta para el taller va en PC-12.
- Estado de la spec de cotizaciones (no existe todavía en `hefesto-cotizaciones-pos-spec`).
