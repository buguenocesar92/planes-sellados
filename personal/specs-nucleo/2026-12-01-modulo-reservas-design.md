# Módulo `reservas` del núcleo hefesto-scaffold: diseño

Fecha: 2026-12-01 · Entidad: **Hefesto** · Estado: borrador para revisión (coordinador dev-8d y César).
Cambios: 2026-12-01 — aplicada la decisión de César del 1-dic (el personal de la pyme trabaja en Inertia + React;
Filament queda tras la VPN solo para los agentes de Hefesto; pantallas nuevas con parada ante César): el panel de staff
pasa a app Inertia del personal (§4.7), seguridad y minimización por Data class, fases, riesgos, D-23 y pedidos P-11 a P-13.
Orden de origen: `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` §1, punto 3 (reservas).
Base: `hefesto-scaffold` `origin/develop` @ `a62d497a`. Contrato de piezas comunes: borrador
`feature/nucleo-piezas-comunes-spec` @ `dff1aa31`, archivo
`docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` (en adelante **PC**).
Fuentes leídas (solo lectura, sin ejecutar nada):
- MVP A a portar: `~/Dev/personal/mvp/hefesto-reservas-supabase-odoo` @ `48921a9` (en adelante **MVP**).
- Referencia de esquema D: `~/Dev/personal/mvp/hefesto-reservas-odoo` (sin git; en adelante **ODOO**). Solo como modelo:
  nada de su código entra al núcleo.
- Specs vecinas: U7 `feature/cuenta-cliente-al-nucleo-spec:…/2026-11-29-cuenta-cliente-al-nucleo-design.md`; R7
  `feature/r7-whatsapp-spec:…/2026-11-29-r7-whatsapp-transaccional-design.md`; molde de módulo
  `feature/req-nucleo:…/2026-11-26-modulo-requerimientos-design.md`; insumo `insumo-spec-nucleo-modulos-20261201.md`.

Marcas: **[V]** verificado hoy en archivo o git · **[SV]** sin verificar · **[D-n]** decisión tomada sin consultar (§12).

---

## 1. Intención

Un negocio de servicios con hora agendada (peluquería, estética, masoterapia, taller de bicicletas, asesorías)
administra en Hefesto su agenda de profesionales, sus reservas con abono y los avisos a su cliente. Y, cuando el
negocio lo active, su cliente final reserva hora solo, desde el teléfono.

Por qué ahora: el MVP ya vende la parte interna, pero guarda todo el negocio en un JSON por instancia, sin roles, sin
PII cifrada, sin cara pública y sin avisos. Reservas es el tercer vertical del orden de César. Casi todo lo
reutiliza de las piezas comunes (la agenda P5 la consolida este módulo), y el WhatsApp R7 le da su mayor valor de venta:
menos inasistencias.

### Metas
1. Portar **completo** el comportamiento del MVP (cada regla de §2.3 con su test).
2. Ser un módulo activable `presets/modulos/reservas/` en el molde de `requerimientos` (PC §4), encima de `comun`,
   `clientes`, `articulos`, `caja`, `agenda` e `importador`, sin redefinir ninguno de ellos.
3. Impedir de verdad dos reservas en la misma hora del mismo profesional, también bajo concurrencia (§4.5).
4. ~~Panel privado Filament (staff, tras VPN) con roles y una agenda usable en mostrador.~~ (reemplazada el 2026-12-01
   por decisión de César: el personal de la pyme trabaja en Inertia + React; Filament queda tras la VPN solo para los
   agentes de Hefesto.) **App del personal** (dueño, encargado, vendedor, profesional) en Inertia + React + TS, fuera
   de la VPN, con guard de staff y MFA, roles y una agenda usable en mostrador; Filament solo como consola de operador
   de Hefesto tras VPN (§4.7).
5. App pública de reserva (Inertia + React + TS) con cuenta de cliente U7, cuando U7 exista, y con parada con César.
6. Recordatorios por WhatsApp (R7) con consentimiento demostrable y correo como respaldo.
7. Ley 21.719 desde el día uno: PII cifrada, exportación, supresión, retención y registro de tratamiento.
8. Importar sin pérdida el estado JSON del MVP (`format: 'hefesto-reservas', schemaVersion: 1`).

### No-metas (v1)
- Pago en línea del abono (no hay pasarela de pago único; R1 es cobro recurrente). El abono sigue siendo manual.
- Emisión de boleta al completar (R2). Solo se publica el evento para cuando R2 exista.
- Recursos que no son personas (salas, equipos) como reservables públicos. El modelo de `agenda` los admite, pero v1
  solo expone profesionales.
- Reservas de varios servicios encadenados en una visita, reservas grupales, cupos por clase, recurrencias.
- Sincronización con Google Calendar u otros calendarios externos.
- Ficha clínica o datos de salud (eso es veterinaria o un vertical de salud aparte).

### Anti-metas (si pasan, el módulo fracasó aunque funcione)
- Que dos reservas activas del mismo profesional se traslapen en la base, aunque sea por una carrera de milisegundos.
- Que el endpoint público permita saber quién reservó, enumerar clientes, o que el precio o la duración salgan del navegador.
- PII en claro en columnas, `activity_log`, `com_transiciones`, colas o logs.
- Que el tenant salga de la petición.
- Reglas de agenda, cobro o cliente copiadas en `reservas` en vez de usar la pieza común.
- Código o esquema copiado de Easy!Appointments (GPL) u Odoo.

---

## 2. Lo que hay hoy en el MVP (verificado)

### 2.1 Arquitectura
- Next (generado por ChatGPT Sites). Todo el estado es **un JSON por instancia** [V]:
  - Supabase: `supabase/migrations/202610130001_hefesto_taller.sql` (tablas `hefesto_reservas_states(workshop_id, state jsonb, revision)` y `hefesto_reservas_sessions`, RLS sin políticas, solo `service_role`).
  - D1/Sites: `db/schema.ts:2` (`reservas(owner, data, revision)`, un estado por usuario de ChatGPT).
- Las reglas viven en un archivo: `lib/domain.ts` (33 líneas muy densas). La API es un único `mutate(state, action, actor)`
  con control optimista por `revision` (`app/api/service/route.ts:10`, `portable/server.mjs:32`).
- Acceso: Sites usa la identidad de ChatGPT (`app/chatgpt-auth.ts`). La versión portable usa **una sola contraseña
  compartida** de administración (`portable/server.mjs:13,27`). No hay roles ni cara pública (README:12: «un portal
  público y roles por profesional requieren desarrollo adicional»).

### 2.2 Entidades (claves del estado, `lib/domain.ts:8`, validadas en `lib/transfer.ts:2`)

| Colección | Campos | Notas |
|---|---|---|
| `settings` | `name, address, phone, email, currency:'CLP'` | datos del negocio |
| `customers` | `id, name, phone, email, notes` | sin RUT; PII en claro |
| `services` | `id, name, category, duration (15–480), buffer (0–120), price, deposit, active` | `domain.ts:19`; `deposit ≤ price` |
| `professionals` | `id, name, specialty, serviceIds[], start, end, days[0–6], color, active` | una jornada única por persona (`domain.ts:20`) |
| `bookings` | `id` (numérico correlativo ≥1001), `customerId, serviceId, professionalId, date, time, duration, buffer, serviceName, price, deposit, status, notes, reason, payments[], history[]` | precio, duración y buffer **copiados** del servicio al crear (`domain.ts:21`) |
| `payments[]` (dentro de booking) | `id, amount (negativo = reembolso), method, reference, date` | `domain.ts:24-25` |
| `blocks` | `id, professionalId, date, start, end, reason` | `domain.ts:26` |
| `waitlist` | `id, customerId, serviceId, date, notes, status Pendiente/Agendada/Cerrada` | `domain.ts:28-29` |
| `audit` | `id, date, actor, action, reference, detail` | `domain.ts:32` |

### 2.3 Reglas de negocio reales (cada una se vuelve test de aceptación, §11)

| # | Regla | Dónde |
|---|---|---|
| R1 | Zona `America/Santiago` para «hoy»; moneda CLP entera, sin decimales | `domain.ts:1-2` |
| R2 | Estados: `Pendiente, Confirmada, En atención, Completada, No asistió, Cancelada`; activos = los tres primeros | `domain.ts:3-4` |
| R3 | Ocupación = `[inicio, inicio + duración + buffer)`; traslape si `ini < finB && fin > iniB`, contra reservas del mismo profesional y día que **no** estén Cancelada ni No asistió (o sea, Completada también ocupa) | `domain.ts:15` |
| R4 | La reserva completa (con buffer) cabe dentro de la jornada del profesional; el día de la semana debe estar habilitado; el día se calcula a **mediodía UTC** para no correrse con el cambio de hora | `domain.ts:15`, `tests/zona-horaria.test.mjs:5-8` |
| R5 | Un bloqueo del profesional que se traslapa impide reservar | `domain.ts:15` |
| R6 | Horas ofrecidas: cada **15 min** desde el inicio de jornada, solo si pasan R3–R5; servicio activo y habilitado para el profesional | `domain.ts:16` |
| R7 | Crear: servicio activo y habilitado, cliente existente; precio/abono/duración/buffer los pone el servidor (el precio del cliente se ignora) | `domain.ts:21`, `tests/domain.test.mjs:3` |
| R8 | Crear desde lista de espera es atómico: la espera debe estar Pendiente, ser del mismo cliente y servicio, y pasa a Agendada | `domain.ts:21`, `domain.test.mjs:7` |
| R9 | Reprogramar solo Pendiente o Confirmada; el profesional nuevo debe prestar el servicio; se ignora a sí misma en el traslape; conserva precio | `domain.ts:22`, `domain.test.mjs:6` |
| R10 | Transiciones: Pendiente→{Confirmada, Cancelada, No asistió}; Confirmada→{En atención, Cancelada, No asistió}; En atención→{Completada}; el resto es final | `domain.ts:23` |
| R11 | Confirmar exige `pagado ≥ abono`; completar exige `pagado ≥ precio`; cancelar o no asistió exige motivo | `domain.ts:23`, `domain.test.mjs:4` |
| R12 | Pago manual: no en Cancelada/No asistió; monto entero ≥1; `pagado + monto ≤ precio`; método ∈ {Transferencia, Efectivo, Tarjeta externa}; referencia obligatoria | `domain.ts:24` |
| R13 | Reembolso manual: solo en Cancelada/No asistió; `monto ≤ pagado`; referencia obligatoria; se registra como pago negativo | `domain.ts:25`, `domain.test.mjs:5` |
| R14 | Cancelar conserva lo pagado y libera el cupo | `domain.test.mjs:5` |
| R15 | Bloquear exige profesional, fecha, rango válido y motivo, y **no** puede pisar reservas activas («Reprograma las reservas antes de bloquear») | `domain.ts:26`, `domain.test.mjs:6` |
| R16 | Espera: cliente, servicio y fecha válidos; cerrar solo si está Pendiente | `domain.ts:28-29` |
| R17 | Toda acción deja historial en la reserva y una línea de auditoría | `domain.ts:17,32` |
| R18 | Fechas inválidas (p. ej. 30-feb) y horas fuera de `HH:MM` se rechazan | `domain.ts:13-14` |

Lo que el MVP **no** hace y v1 agrega, cada cosa con su decisión: impedir reservas en el pasado [D-6], vencer
reservas públicas sin abono [D-9], política de cancelación por el cliente [D-10] y avisos al cliente.

### 2.4 Diferencias con la referencia Odoo (no se adoptan)
- ODOO `models/reservas.py:24-31` permite Confirmada→Completada directo y En curso→Cancelada/No asistió; no permite
  Pendiente→No asistió. **Manda el MVP** (R10): es el código A que se porta.
- ODOO `disponibilidad()` (`reservas.py:164-180`) ignora el buffer y las reservas existentes: no sirve como referencia
  de reglas. De ODOO solo se toma: la normalización en 7 modelos (servicio, profesional, bloqueo, reserva, pago,
  espera, snapshot), `source_id` para reimportar (`reservas.py:61`), el aislamiento por empresa en cada tabla y la
  política de datos (`docs/POLITICA-DATOS-PERSONALES.md`).
- El seed de ODOO (`seed/reservas.state.json`, claves `version, generated_at, timezone…`) **no** es el formato del MVP;
  el importador v1 no lo soporta.

### 2.5 Hallazgos de seguridad y datos en el MVP (no se arrastran)
1. **PII en la auditoría**: `detail: str(a.name || a.reason)` guarda el nombre del cliente al crearlo
   (`domain.ts:32`). En Sites, el actor es el correo del usuario y queda en el historial de cada reserva
   (`'Reserva creada por ' + actor`, `domain.ts:21`; `route.ts:10` pasa `user.email`).
2. **Throttle de login compartido detrás del proxy**: el contador usa `req.socket.remoteAddress` (`server.mjs:39`,
   consumido en `:27`). Detrás de Traefik, todas las peticiones llegan con la IP del proxy: 10 contraseñas erradas de
   cualquiera bloquean el acceso de todos por 15 minutos (DoS de login) **[V por lectura; no probado]**. Además, el
   `Map` de intentos crece sin límite.
3. **Una contraseña para todos** y auditoría con actor fijo «Administrador local» (`server.mjs:32`): no hay
   trazabilidad por persona.
4. **El GET entrega todo el estado** (todos los clientes con teléfono y correo) a cualquier sesión válida
   (`route.ts:9`, `server.mjs:32`): no hay minimización ni paginación.
5. Reservas en el pasado permitidas (R4 no lo revisa).
6. PII en claro en `jsonb` y en los respaldos `data.tar.gz`.
7. Un log de construcción del MVP (`.superpowers/minimax/coolify/verificacion.txt`) contiene una dirección de correo
   personal (@gmail). No se copia al núcleo y conviene limpiarlo del MVP.
8. Adaptador de identidad de ChatGPT Sites (`app/chatgpt-auth.ts`, `.openai/hosting.json`): se descarta al portar.

---

## 3. Enfoques considerados

| | Enfoque | A favor | En contra |
|---|---|---|---|
| A | **Reservas autónomo**: tablas propias de profesionales, jornadas, bloqueos, citas y pagos | Rápido de construir sin esperar a las piezas | Duplica `agenda` y `caja`; veterinaria y taller tendrían otra agenda; dos profesionales «iguales» en dos módulos no se protegen entre sí del traslape |
| B | **Vertical delgado sobre `agenda` + `caja` + `clientes` + `articulos`** (elegido) | Una sola fuente de verdad para ocupación del recurso; reglas de traslape probadas una vez; cobros y caja cuadran con el POS | Depende de que PC se construya primero; obliga a pedir a `agenda` garantías de concurrencia que su borrador no fija (§5.7) |
| C | **Servicio gestionado** (Easy!Appointments 1.6.0, `agenda-easyappointments-mariadb`) | Ya empaquetado | GPL (no se puede embeber ni copiar esquema); sin CLP, abono, RUT, R7 ni cifrado; MariaDB propia; no se integra con caja ni clientes |

**Elegido B.** Es lo que pide la orden («se construye SOBRE las piezas comunes») y lo que fija PC §8.5: la agenda es
común y reservas aporta su máquina, su dinero, su cara pública y sus avisos. Sobre la decisión abierta **PC §11-D4**
(agenda del núcleo o Easy!Appointments), este módulo **sigue el valor por omisión de PC**: la agenda del núcleo
atiende a las verticales integradas, reservas incluido, y Easy!Appointments queda en servicios gestionados para quien
solo quiere reservas sueltas sin el resto de Hefesto. Este documento no reabre D4.

---

## 4. Diseño

### 4.1 Forma del módulo
- Ruta: `presets/modulos/reservas/` con el molde de PC §4: `README.md`, `config/reservas.php`,
  `database/migrations/000N_create_res_*_table.php`, `resources/statemachine/reserva.machine.json`,
  `resources/views/` (correos y vistas de la consola de operador que hagan falta), `resources/js/` (páginas Inertia de
  la app del personal y de la app pública), `src/` (namespace `Hefesto\Modulos\Reservas\`).
- Prefijo de tabla `res_`. Ids ULID. Cada tabla tiene `tenant_id string(64)` indexado y usa el trait
  `PerteneceATenant` de `comun` (PC §5). Migraciones portables MariaDB y PostgreSQL. Lo que sea solo de Postgres va en
  una migración propia que no corre en MariaDB (§4.5).
- Provider `ReservasServiceProvider`: `mergeConfigFrom`, policies, comandos programados, registro del mapeador en
  `Importador::registrar` (PC §7), del aportante ARCOP (§8) y de los tipos de aviso U1 (PC §3.6).
- Declarado en `schemas/catalogo-modulos/v1.json` (PC §4) con `requiere: [comun, clientes, articulos, caja, agenda]`
  y opcionales `cuenta-cliente` (U7), `whatsapp` (R7) e `importador`.
- **Activable**: instalado por `module add` (aún pendiente, PC §10) o copia documentada en el README. Encendido en
  tiempo de ejecución por el contrato de **Derechos** de la plataforma unificada (derecho `modulo.reservas`; si es
  `Unavailable`, rutas públicas y de la app del personal 404 y recursos de la consola de operador ocultos) [D-1]. La app pública tiene además su propio
  interruptor `reservas.publico.habilitado` (por omisión `false`).
- Los tests del módulo viven en `tests/Generador/Modulos/Reservas/` con `Arranque` (molde `requerimientos`) y no viajan al proyecto.

### 4.2 Qué pone cada pieza y qué pone reservas

| Concepto del MVP | Dónde vive en el núcleo | Qué agrega `reservas` |
|---|---|---|
| `customers` | `clientes.Cliente` (`tipo=persona`, RUT nulo permitido, PII con `CifradoCast` + hashes) | nada propio; solo referencia `cliente_id` |
| `services` | `agenda.Servicio` (duración 15–480, buffer 0–120, `articulo_id`) + `articulos.Articulo` (precio, IVA) | `res_servicios`: abono, visibilidad pública, nombre en mensajes |
| `professionals` | `agenda.Recurso` + `agenda.Jornada` (una por día) + habilitación recurso↔servicio | `res_profesionales`: especialidad, color, nombre público, usuario vinculado |
| `bookings` | `agenda.Cita` (ocupación del recurso) | `res_reservas`: estado de negocio (máquina), dinero copiado, código, canal, motivos |
| `payments[]` | `caja.Cobro` (`documento_tipo='reserva'`, tipo `abono`/`reembolso`) | solo la guarda de cuándo admite cobro |
| `blocks` | `agenda.Bloqueo` | nada |
| `waitlist` | `agenda.EsperaCita` | la acción «agendar desde la espera» con reglas de R8 |
| `history[]` | `comun.com_transiciones` + `res_notas` | notas libres cifradas |
| `audit[]` | `activity_log` sin PII | — |
| `settings` | datos del emisor/negocio (los que usa `documentos`, PC §8.2) | `res_ajustes`: política de reserva |

### 4.3 Modelo de datos de `reservas`

**`res_servicios`** (extensión 1:1 de `age_servicios`)

| Columna | Tipo | Regla |
|---|---|---|
| `id` | ulid PK | |
| `tenant_id` | string(64) | índice |
| `servicio_id` | ulid FK → `age_servicios.id` | `unique(tenant_id, servicio_id)`, `restrict` |
| `abono_clp` | bigint | `0 ≤ abono ≤ precio del artículo` (validado en la Action; el precio vive en `articulos`) |
| `visible_publico` | bool | por omisión `false` |
| `nombre_en_mensajes` | string(80) nullable | texto que sale en WhatsApp/correo; nulo = nombre del servicio |
| `ocultar_en_mensajes` | bool | por omisión `false`; si es `true`, los avisos dicen «tu hora» (§8.6) |
| timestamps | | |

**`res_profesionales`** (extensión 1:1 de `age_recursos`)

| Columna | Tipo | Regla |
|---|---|---|
| `id`, `tenant_id` | | |
| `recurso_id` | ulid FK → `age_recursos.id` | `unique(tenant_id, recurso_id)` |
| `especialidad` | string(100) nullable | |
| `color` | char(7) | `^#[0-9a-f]{6}$` |
| `nombre_publico` | string(80) nullable | alias que ve el cliente final; nulo = no se muestra el nombre (§8.2) |
| `visible_publico` | bool | por omisión `false` |
| `user_id` | FK nullable → `users.id` | `unique(tenant_id, user_id)`; vincula la cuenta de staff del profesional (rol `profesional`, §6) |

**`res_reservas`** (el agregado de negocio; 1:1 con `age_citas`)

| Columna | Tipo | Regla |
|---|---|---|
| `id` | ulid PK | es el identificador de toda URL, interna o pública |
| `tenant_id` | string(64) | |
| `codigo` | bigint | correlativo humano por tenant (`unique(tenant_id, codigo)`), asignado con `lockForUpdate` sobre `res_correlativos`; el importado conserva el número del MVP; **nunca** se usa para buscar en rutas públicas |
| `cita_id` | ulid FK → `age_citas.id` | `unique`; `restrict` |
| `cliente_id` | ulid FK nullable → `cli_clientes.id` | nulo solo tras anonimizar (§8.4) |
| `servicio_id` | ulid FK → `age_servicios.id` | `restrict` |
| `recurso_id` | ulid FK → `age_recursos.id` | copia de la cita, para filtros y la policy del profesional |
| `estado` | string(20) | máquina §4.4; índice `(tenant_id, estado)` |
| `canal` | enum `panel, publico, importado` | `panel` = creada por el personal en su app Inertia (nombre conservado del borrador anterior; el plan puede renombrarlo a `personal` antes de la primera migración) |
| `servicio_nombre` | string(150) | instantánea, no es PII |
| `precio_clp` | bigint ≥ 0 | instantánea del artículo al crear (R7) |
| `abono_clp` | bigint, `0 ≤ abono ≤ precio` | instantánea |
| `precio_incluye_iva`, `afecto_iva` | bool | instantánea del artículo, para R2 futuro |
| `inicio_en` | timestamptz / datetime(UTC) | redundante con la cita para ordenar y para avisos; lo escribe la Action en la misma transacción |
| `motivo` | text cifrado (`CifradoCast`) nullable | motivo de cancelación o inasistencia |
| `vence_en` | timestamp nullable | solo reservas públicas pendientes con abono > 0 (§4.4, [D-9]) |
| `recordatorio_enviado_en` | timestamp nullable | idempotencia de avisos |
| `cliente_cancelo` | bool | auditoría de política |
| `ip_hash` | char(64) nullable | HMAC de la IP de la reserva pública; se purga a 90 días (§8.5) |
| timestamps | | sin `SoftDeletes`: la supresión anonimiza (§8.4) |

Índices: `(tenant_id, recurso_id, inicio_en)`, `(tenant_id, cliente_id, inicio_en)`, `(tenant_id, estado, vence_en)`,
`(tenant_id, estado, inicio_en)` (recordatorios).

**`res_notas`**: `id, tenant_id, reserva_id FK cascade, texto (CifradoCast, ≤ 2000), autor_id, creado_en`. Solo se agrega.
**`res_correlativos`**: `tenant_id PK, siguiente bigint` (≥ 1001 si se importa; nunca por debajo del máximo usado).
**`res_ajustes`** (una fila por tenant):

| Columna | Por omisión | Uso |
|---|---|---|
| `horizonte_dias` | 60 | hasta cuántos días adelante se reserva en público |
| `antelacion_minima_min` | 60 | no se reserva en público con menos de esto |
| `cancelacion_cliente_horas` | 12 | el cliente cancela solo hasta X horas antes [D-10] |
| `vencimiento_pendiente_horas` | 24 | plazo para pagar el abono de una reserva pública [D-9] |
| `max_pendientes_por_cliente` | 2 | tope de reservas públicas pendientes simultáneas |
| `recordatorio_horas` | 24 | anticipación del recordatorio |
| `instrucciones_abono` | texto | datos de transferencia del negocio (no es PII del cliente; puede serlo del dueño si es persona natural, §8) |
| `zona_horaria` | `America/Santiago` | permite `America/Punta_Arenas` para Magallanes [D-11] |

No hay tabla propia de pagos ni de espera: van en `caja` y `agenda`.

### 4.4 Máquina de estados `reserva.machine.json` (`hefesto.statemachine/v1`, campo `estado`)

Estados: `pendiente` (inicial), `confirmada`, `en_atencion`, `completada`, `no_asistio`, `cancelada`.
Finales: `completada`, `no_asistio`, `cancelada`. Activos (ocupan horario y admiten cobro): `pendiente`, `confirmada`,
`en_atencion`; `completada` **también ocupa** (R3).

| Transición | De → A | Roles (`allowedRoles`) | Guarda | Motivo | Evento |
|---|---|---|---|---|---|
| `confirmar` | pendiente → confirmada | dueno, encargado, vendedor | `abono_cubierto eq true` | no | `reserva.confirmada` |
| `iniciar_atencion` | confirmada → en_atencion | dueno, encargado, vendedor, profesional | `es_hoy eq true` | no | `reserva.en_atencion` |
| `completar` | en_atencion → completada | dueno, encargado, vendedor, profesional | `saldo_cubierto eq true` | no | `reserva.completada` |
| `marcar_no_asistio` | pendiente, confirmada → no_asistio | dueno, encargado, vendedor, profesional | `inicio_pasado eq true` [D-7] | sí | `reserva.no_asistio` |
| `cancelar` | pendiente, confirmada → cancelada | dueno, encargado, vendedor | — | sí | `reserva.cancelada` |
| `cancelar_cliente` | pendiente, confirmada → cancelada | cliente | `cancelable_por_cliente eq true` | sí (texto fijo elegido de una lista) | `reserva.cancelada` |
| `vencer` | pendiente → cancelada | sistema | `vencida eq true` | sí (texto fijo «Sin abono dentro del plazo») | `reserva.vencida` |

- Ningún `requiresStepUpMfa` en transiciones (la app del personal y la consola ya exigen MFA al entrar). El **reembolso** (§4.6) sí pide step-up [D-8].
- `auditReasonRequired` usa `MIN_REASON_CHARS = 10` del crate [V insumo §2.2]. El MVP acepta cualquier motivo no
  vacío: es un cambio de comportamiento deliberado; el importador conserva motivos más cortos tal cual.
- Las guardas comparan campo contra constante (operadores `eq, gt, gte, lt, lte, in, present`; `GuardOp.php` [V]).
  No comparan dos campos, así que `Reserva` sobrescribe `stateMachinePayload()` y agrega campos calculados:
  `abono_cubierto` (`Caja::pagado(reserva) ≥ abono_clp`), `saldo_cubierto` (`pagado ≥ precio_clp`), `inicio_pasado`
  (`now() ≥ inicio_en`), `es_hoy` (fecha local de `inicio_en` = hoy en la zona del negocio), `vencida`
  (`vence_en` no nulo y `now() ≥ vence_en` y `abono_cubierto = false`) y `cancelable_por_cliente`
  (`now() ≤ inicio_en − cancelacion_cliente_horas`).
- La transición se ejecuta con `HasDeclarativeStateMachine::transition()` (UPDATE condicionado al estado de origen,
  `TransitionDenied` si otro cambió primero; `StateTransitioned` después del commit [V
  `HasDeclarativeStateMachine.php:48-89`]). La Action envuelve en **una** transacción: la transición, la
  sincronización con la cita (`Agenda::liberar` al cancelar o al pasar a no asistió) y la fila de outbox.
- Reprogramar no es transición: es la Action `ReprogramarReserva`, permitida solo en `pendiente|confirmada` (R9).
- `vencer` lo corre `comun:vencimientos` (PC §5, reloj) cada 5 min. Al vencer, `vence_en` se mantiene como evidencia.
- Las reservas con abono 0 no reciben `vence_en`: quedan pendientes hasta que el staff confirme, como en el MVP. La
  confirmación automática queda fuera de v1.

### 4.5 Solapamiento y concurrencia: cómo se impide de verdad

El MVP lo resuelve serializando todo el JSON con `revision` (`route.ts:10`). En tablas eso desaparece. Hay dos
carreras: reserva contra reserva, y reserva contra bloqueo.

**Capa 1, portable (MariaDB y Postgres): candado por recurso.** Toda operación que crea, mueve o reactiva ocupación
(agendar, reprogramar, bloquear y agendar desde la espera) abre una transacción y hace primero
`SELECT … FROM age_recursos WHERE id = ? FOR UPDATE` (`lockForUpdate`). Al reprogramar entre dos profesionales, toma
ambos candados en orden de id para no provocar interbloqueo. Recién con el candado tomado relee las citas activas y los
bloqueos del día, aplica R3–R5 e inserta. Dos peticiones para el mismo profesional quedan en fila; para profesionales
distintos no se esperan.

**Capa 2, solo Postgres: restricción de exclusión** (la última línea de defensa, por si un camino olvida el candado):

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE age_citas ADD COLUMN ocupa tstzrange
  GENERATED ALWAYS AS (tstzrange(inicio_en, fin_ocupado_en, '[)')) STORED;
ALTER TABLE age_citas ADD CONSTRAINT age_citas_sin_traslape
  EXCLUDE USING gist (tenant_id WITH =, recurso_id WITH =, ocupa WITH &&) WHERE (bloquea);
```

- `inicio_en` y `fin_ocupado_en` (= inicio + duración + buffer) son `timestamptz` calculados en PHP desde la fecha y
  la hora locales en la zona del negocio. `bloquea` es un booleano que la vertical mantiene: `true` en los estados que
  ocupan, `false` tras `Agenda::liberar` (pedido a `agenda`, §5.7).
- La violación llega como SQLSTATE `23P01`. La Action la traduce a `HorarioOcupado` («El horario se superpone con otra
  reserva»), el mismo texto del MVP. En la app pública, eso se muestra como «Esa hora se acaba de tomar; elige otra».
- `btree_gist` debe poder instalarse en la base de la isla. **[SV]**: que la extensión venga disponible y se pueda crear
  con el rol de migración en la imagen de Postgres de Hefesto (es una extensión *trusted* desde Postgres 13, según
  recuerdo; confirmarlo contra la versión fijada). Si no se puede, la migración falla con un mensaje claro y la isla
  queda solo con la capa 1. Eso no es aceptable en producción Postgres: es el criterio de la Fase 1.
- Los bloqueos viven en otra tabla y no entran en la restricción: el traslape bloqueo↔reserva lo garantiza solo la
  capa 1, y su test concurrente es obligatorio (§11).
- **MariaDB**: solo capa 1. Se documenta como «garantía por candado de aplicación». `presets/esquema.json` en
  develop todavía dice `db.default = "mariadb"` [V]; la regla «Hefesto usa Postgres por omisión» (memoria 28-nov,
  cadena MVP→producción) no está reflejada en ese esquema. La isla de reservas se genera con `db: postgres` [D-3].

**Doble clic e idempotencia.** Crear reserva (app del personal y público), registrar abono y reembolso aceptan
`clave_idempotencia` y pasan por `com_solicitudes` (PC §5). En la app pública, la clave la genera el servidor al
mostrar el paso de confirmación y viaja en el formulario.

**Cambio de hora (Chile, abril y septiembre).** Las horas se iteran como hora de pared en la zona del negocio y
se convierten a instante. Una hora local que **no existe** (salto hacia adelante) no se ofrece. Una hora **repetida**
(salto hacia atrás) se resuelve a la primera ocurrencia [D-12]. El día de la semana se calcula sobre la fecha local,
nunca sobre medianoche UTC (equivale a la regla de mediodía UTC del MVP, R4). Los tests de `zona-horaria.test.mjs`
pasan a Pest con las mismas fechas. **[SV]**: cómo resuelve Carbon una hora ambigua; el test lo fija.

### 4.6 Dinero
- Precio y abono se copian del artículo y de `res_servicios` al crear (R7). Editar el catálogo no cambia reservas existentes.
- Cobros con `caja.Cobro` (`documento_tipo = 'reserva'`, alias de morph estable). Medios del MVP:
  `Transferencia→transferencia`, `Efectivo→efectivo`, `Tarjeta externa→tarjeta_externa`. `credito_cliente`
  (fiado) queda **deshabilitado** en reservas v1 [D-13].
- Abono permitido si el estado ∈ {pendiente, confirmada, en_atencion, completada} (R12) y `pagado + monto ≤ precio`
  (lo valida `caja`). Reembolso permitido si el estado ∈ {cancelada, no_asistio} y `monto ≤ pagado` (R13).
- Reembolso: permiso `reservas.reembolsar` (dueño y encargado), motivo obligatorio y step-up MFA [D-8].
- Efectivo exige sesión de caja abierta (regla de `caja`, PC §8.3). Es una fricción nueva respecto del MVP. Se
  mantiene porque cuadrar la caja es el punto de usar la pieza.
- Tras pasar a `completada`, outbox `reserva.completada {reserva_id, total:{cantidad, unidad:"clp"}}` sin PII, para que
  R2 emita boleta cuando exista. Mientras no exista, la pantalla dice «Este registro no constituye documento tributario».

### 4.7 Frentes del staff: app del personal (Inertia) y consola de operador (Filament)

*(Versión anterior, reemplazada el 2026-12-01 por decisión de César: «El personal de la pyme trabaja en Inertia +
React; Filament queda tras la VPN solo para los agentes de Hefesto. Las pantallas nuevas pasan por César (parada
obligatoria) antes de integrarse». Decía: «Panel privado (Filament + Livewire, tras VPN, guard de staff, MFA)» con la
agenda como página Filament con `HasPageShield`, `<x-hefesto::agenda-horas>` en formularios Filament, recursos
Reservas, Servicios, Profesionales, Bloqueos, Espera y Ajustes, y acciones de `StateMachineActions::for(Reserva::class, …)`.)*

#### 4.7.1 Reglas únicas, dos frentes
Todas las reglas viven en las Actions de §11-F1 (`CrearReserva`, `ReprogramarReserva`, `TransicionarReserva`,
`RegistrarAbono`, `RegistrarReembolso`, `AgregarNota`, `AgendarDesdeEspera`, más las de catálogo) y en Policies. Las
Actions reciben un `Actor` inmutable (`id`, `guard`, `tipo` ∈ `personal|operador|cliente|sistema`, `tenant_id`,
roles y, si es profesional, sus `recurso_id`) que **arma cada frente** desde el usuario autenticado de su guard, nunca
desde la petición (mismo patrón que soporte §4.2). Test `arch()`: nada bajo `…\Http\`, `…\Filament\` ni `…\Publico\`
escribe modelos `res_*` ni `age_citas` directo.

#### 4.7.2 App del personal (Inertia + React + TS), fuera de la VPN, guard de staff, MFA
- Montada en el shell del personal (P-12) con el guard de staff de la pyme (P-11), MFA obligatoria y `sesion.acotada`.
- **Agenda del día/semana**: columnas por profesional, bloques coloreados por estado. El color nunca es el único
  portador: cada bloque lleva el texto del estado. Acciones desde el bloque. Alternativa en lista para teclado y lector
  de pantalla. No hay arrastrar para reprogramar en v1: reprogramar es un formulario (alternativa a drag-and-drop de
  WCAG 2.2). Componente React del kit (P-9).
- Selector de día y hora: el port React de `agenda-horas` (P-9), el mismo que usa la app pública. `<x-hefesto::agenda-horas>`
  (`hefesto/laravel-ui`, `resources/views/components/agenda-horas.blade.php` [V]) **no** se puede usar aquí: es
  Blade/Alpine y una página es Inertia completa o Blade/Livewire completa.
- Páginas: Agenda, Reservas (lista con filtros por estado, profesional y fecha; ficha con cobros, notas e historial),
  Servicios de reserva, Profesionales y jornadas, Bloqueos, Lista de espera y Ajustes de reserva.
- Transiciones: el servidor entrega las permitidas para el `Actor` como Data class (P-13, equivalente Inertia de
  `StateMachineActions`); la página solo pinta botones y la Action re-autoriza al ejecutar.
- Props **siempre** como Data classes (`spatie/laravel-data`) con tipos TS generados por `typescript-transformer`,
  nunca a mano; Eloquent nunca viaja a Inertia sin Data class. Data **por rol**: `ReservaAgendaData` (bloque de
  agenda: ulid, hora, duración, estado, servicio, nombre del cliente), `ReservaFichaData` (con teléfono y correo, solo
  para dueño, encargado y vendedor), `ReservaFichaProfesionalData` (**sin** teléfono, correo ni RUT; §8.2),
  `CobroData`, `NotaData`, `TransicionDisponibleData`. El preset `inertia-react` fija `spatie/laravel-data` ^4.23 y
  `spatie/laravel-typescript-transformer` ^3.3 (`presets/inertia-react/preset.json` [V]).
- La búsqueda de cliente es exacta por RUT, correo o teléfono (PC §10, D3) y responde con una Data mínima (ulid y
  nombre); crear un cliente nuevo desde la reserva usa la Action de `clientes`.
- Nunca React dentro de una página Filament/Livewire, ni Livewire dentro de esta app.
- **Toda pantalla nueva** se diseña en lienzo (Claude Code Design, sin v0) y pasa por **parada con César** antes de
  integrarse.

#### 4.7.3 Consola de operador de Hefesto (Filament + Livewire `->spa()`, tras VPN)
Solo agentes de Hefesto (soporte, corrección de datos, auditoría), guard de Filament, MFA, Shield (todo recurso y
página registrado, CLAUDE.md del scaffold). Mínimo de recursos: `ReservaResource` de **solo lectura** con historial
(`com_transiciones`) y cobros; acción «corregir» con motivo obligatorio que llama la misma Action con el operador como
actor; ver informes del importador y de retención. Sin agenda de mostrador, alta de reservas, cobros ni reembolsos:
eso es operación de la pyme. Para las acciones de estado que sí tenga, `StateMachineActions::for(Reserva::class, …)`
[V existe en `hefesto-php`]. El acceso de un operador a datos de un tenant cliente queda en `activity_log` sin PII.

### 4.8 App pública (Inertia + React + TS) — **parada con César antes de integrar**
Rutas bajo `/reservar` (prefijo configurable), solo si el derecho y `reservas.publico.habilitado` están encendidos:

1. **Servicio**: lista de `res_servicios.visible_publico` con nombre, duración y precio (el precio sale formateado del servidor).
2. **Profesional**: los `visible_publico` que prestan el servicio, más «Sin preferencia» [D-14].
3. **Día y hora**: días del horizonte con disponibilidad; horas libres del día elegido.
4. **Confirmar**: exige cuenta de cliente U7 con el correo verificado. Si no hay sesión, la selección se guarda en la
   sesión del servidor (no en la URL) y se vuelve tras ingresar. Pide teléfono, opcional salvo que el negocio lo exija,
   y el consentimiento de WhatsApp como casilla aparte, sin marcar (§8.6).
5. **Resultado**: código de la reserva, estado y, si hay abono, `instrucciones_abono` y el plazo (`vence_en`).
6. **Mis reservas**: lista de las propias; cancelar si `cancelable_por_cliente`.

- Props siempre como Data classes (`spatie/laravel-data`) con tipos TS generados por `typescript-transformer`, nunca a
  mano. Data de la app pública: `ServicioPublicoData`, `ProfesionalPublicoData` (ulid y `nombre_publico`, nada más),
  `HorasDisponiblesData` (fecha, lista `HH:MM`), `MiReservaData` (ulid, código, servicio, profesional público,
  inicio, estado, abono, pagado y cancelable). Ningún Data público lleva `cliente_id`, notas, motivo ni datos de
  otros clientes.
- **Kit UI.** `hefesto/laravel-ui` en `origin/develop` (`3100f62`) **no tiene componentes React** [V]: solo
  Blade/Alpine (incluido `agenda-horas`). El preset `inertia-react` trae `Boton, Campo, Marco, Modal, Tabla, SelectorDeTema`
  (insumo §3.1). El selector de hora pública se construye en React **portando el comportamiento** de `agenda-horas`
  (grupo de radios, mes con ‹ ›, validación cerrada), dentro del kit React que se acuerde. Es un pedido abierto (§5.8).
  El diseño pasa por Claude Code Design con parada ante César (memoria 27-nov: sin v0).
- El preset `inertia-react` hoy monta solo la consola `/consola` con `auth`, `sesion.acotada` y `mfa`
  (`presets/inertia-react/archivos/routes/consola.php:160-169` [V]). El shell de la app del personal es otro pedido
  (P-12), con otro guard (P-11). La cara pública del cliente la monta U7 (`cuenta.pantallas = inertia-react`, guard `customer`). Reservas cuelga sus páginas
  de esa base: **bloqueado hasta U7**.

---

## 5. Contratos con piezas comunes y transversales

Los nombres son los de PC; lo que PC no ofrece va en §5.7. «Bloquea» indica qué fase no puede empezar sin la pieza.

### 5.1 `comun` (PC §5) — bloquea F1
- `ResolutorDeTenant::tenantActual(): ?string`, trait `PerteneceATenant`, `TenantScope` (falla cerrado), `TenantNoResuelto`.
- `Dinero` (bigint CLP) y el JSON `{cantidad, unidad:"clp"}`.
- Historial: `com_transiciones` vía listener de `StateTransitioned` ampliado con `morph` y actor (PC §5, cambio en `hefesto/php`).
- Reloj: `now()` en la zona configurada; `comun:vencimientos` llama a `vencer` con rol `sistema`.
- Idempotencia: `com_solicitudes(tenant_id, clave, huella, resultado_json)`.
- Outbox: `com_outbox` con handlers por `tipo`; reservas publica `reserva.creada`, `reserva.confirmada`,
  `reserva.cancelada`, `reserva.vencida`, `reserva.completada` y `reserva.recordatorio_debido`, todos sin PII
  (solo ulids, fechas y montos).
- ARCOP compuesto: `BuscaTitularesCompuesto` y fuentes de titulares (ver pedido P-3).

### 5.2 `clientes` (PC §6) — bloquea F1
- `Cliente` (`tipo=persona`, `rut` nullable, `nombre/correo/telefono/notas` con `CifradoCast`, `*_hash` vía
  `IndiceDeBusqueda`), `customer_id` nullable hacia la cuenta U7.
- Búsqueda exacta por hash (RUT, correo, teléfono). Alta desde la reserva con el formulario y la Action de `clientes`.
- `TitularDeDatos` lo implementa `Cliente`; reservas **aporta** datos y veta supresión (P-3).

### 5.3 `articulos` (PC §8.1) — bloquea F1
- `Articulo` `tipo=servicio`: `precio` (`Dinero`), `precio_incluye_iva`, `afecto_iva`, `categoria`, `activo`.
  `agenda.Servicio.articulo_id` lo enlaza. En reservas, un servicio sin artículo no se puede reservar: precio
  obligatorio [D-15].

### 5.4 `caja` (PC §8.3) — bloquea F1 (cobros)
- `Cobro` polimórfico (`documento_tipo='reserva'`, `documento_id` = ulid de `res_reservas`), `tipo abono|reembolso`,
  `medio`, `referencia` (obligatoria salvo efectivo, como en PC; el MVP la exigía siempre: reservas la exige siempre
  [D-16]), `sesion_caja_id` si es efectivo y `clave_idempotencia`.
- PC dice: «si el documento admite un cobro o reembolso lo decide su máquina, con la guarda `estado` que la vertical
  declara». Reservas declara: abono en {pendiente, confirmada, en_atencion, completada}; reembolso en {cancelada,
  no_asistio}. La forma exacta de declararlo es el pedido P-5.
- Lectura: `pagado` por documento (PC lo nombra como calculado en `Documento`; para un pagable que no es `Documento`, ver P-5).

### 5.5 `agenda` (PC §8.5) — bloquea F1
Uso: `Recurso`, `Jornada`, `Servicio` + habilitación, `Bloqueo`, `Cita`, `EsperaCita`, `Disponibilidad::para(recurso,
servicio, fecha)` (paso 15 min), reglas de traslape, «no bloquear sobre citas activas», «reprogramar ignora la propia»
y «agendar desde la espera cierra la espera en la misma transacción». La interfaz de escritura que reservas espera (los
nombres los fija el plan de `agenda`):

```php
interface Agenda {
    /** Toma lockForUpdate del recurso, valida jornada/bloqueos/traslape y crea la cita. */
    public function agendar(SolicitudDeCita $s): Cita;              // lanza HorarioOcupado, FueraDeJornada, DiaNoLaboral, HorarioBloqueado, EnElPasado
    public function reprogramar(Cita $c, string $recursoId, CarbonImmutable $inicioLocal): Cita;
    public function liberar(Cita $c): void;                         // idempotente; la cita deja de ocupar
    public function bloquear(string $recursoId, CarbonImmutable $desde, CarbonImmutable $hasta, string $motivo): Bloqueo;
    public function agendarDesdeEspera(EsperaCita $e, SolicitudDeCita $s): Cita;
}
```

### 5.6 Transversales

| Pieza | Estado hoy | Lo que reservas usa | Si no existe |
|---|---|---|---|
| **U7** cuenta de cliente (`feature/cuenta-cliente-al-nucleo-spec`, solo spec) | sin código | guard `customer`, `ResolvesTenant` (`FixedTenant` en isla), `Customer` ↔ `Cliente.customer_id`, `ExportCustomerData`, `CloseCustomerAccount` | **Bloquea F5** (app pública). Sin U7 no hay cara pública |
| **R7** WhatsApp (`feature/r7-whatsapp-spec`, solo spec) | sin código | `WhatsAppNotifier::send(PhoneNumber, TemplateMessage, $idempotencyKey)` o una `Notification` con `WhatsAppChannel`; plantillas `appointment_confirmation` y `appointment_reminder` (`customer_name, service_name, appointment_at`); `ConsentRegistry::grant/revoke` con `source = web_form \| in_person \| operator` | **Bloquea F4-b**. F4-a sale con correo |
| **U1** notificaciones in-app (`feature/nucleo-notificaciones-inapp`) | sin código | tipos: «nueva reserva pública», «reserva vencida», «abono registrado» para staff | F4 sale sin avisos in-app; nada se rompe |
| **R2** DTE | sin código | consumirá `reserva.completada` | fuera de alcance |
| **Derechos** (plataforma unificada) | spec | `modulo.reservas` | sin el contrato, el módulo se enciende por config (`reservas.habilitado`) |

### 5.7 Pedidos a piezas comunes (lo que PC no ofrece hoy)

| # | Pieza | Pedido | Por qué |
|---|---|---|---|
| P-1 | `agenda` | Columnas `inicio_en` y `fin_ocupado_en` (`timestamptz`) en `age_citas`, además de fecha y hora locales, más un booleano `bloquea` que mantenga la vertical | Sin instantes no hay restricción de exclusión, y la hora local sola es ambigua en el cambio de hora |
| P-2 | `agenda` | Garantía de concurrencia: `lockForUpdate` del recurso en toda escritura, más `EXCLUDE USING gist` en Postgres (§4.5), con test de procesos paralelos | PC §8.5 define la regla de traslape pero no cómo se sostiene bajo carrera |
| P-3 | `comun` / `clientes` | Punto de extensión ARCOP por vertical: `AportaDatosDelTitular` (sección de exportación) y `EvaluaSupresion` (veto con motivo, p. ej. «tiene reservas activas futuras») registrables por módulo | `BuscaTitularesCompuesto` cubre la búsqueda; la exportación y el veto de una vertical no están definidos |
| P-4 | `agenda` | Validación de pasado configurable (`EnElPasado`) con bypass explícito solo para el importador | El MVP no lo revisaba; las reservas importadas son históricas |
| P-5 | `caja` | Contrato `Pagable` para cobrar contra algo que no es `Documento`: `montoTotal(): Dinero`, `admiteAbono(): bool`, `admiteReembolso(): bool`, y `Caja::pagado(Pagable): Dinero` | PC dice «contra cualquier documento (polimórfico)», pero `pagado` solo está definido en `Documento` |
| P-6 | `caja` | Aceptar cobros importados sin `sesion_caja_id` (`origen = importado`) y fuera de sesión | Los pagos en efectivo del MVP no tienen sesión |
| P-7 | `agenda` | Disponibilidad que excluya horas anteriores a `ahora + antelación` y que acepte «cualquier recurso habilitado» (unión de horas) | Reserva pública y «Sin preferencia» |
| P-8 | `agenda` | `Disponibilidad` y `agendar` en la zona del negocio (configurable), no fija en `config('app.timezone')` | Magallanes [D-11] |
| P-9 | kit UI | Componentes React del kit Hefesto para la app pública (o la decisión de que viven en el preset U7) y un port React de `agenda-horas`. **Ampliado el 2026-12-01:** también para la app del personal: agenda multi-columna por profesional con alternativa en lista, diálogo de transición con motivo, formulario de cobro, lista filtrable paginada | `hefesto/laravel-ui` no tiene React [V]; el preset trae solo `Boton, Campo, Marco, Modal, Tabla, SelectorDeTema` (`presets/inertia-react/archivos/resources/js/consola/components/ui/` [V]) |
| P-10 | `importador` | Fuente `FilaD1Sites` (tabla `reservas(owner, data, revision)`, `db/schema.ts:2`) además de `FilaSupabase` y `ArchivoDeRespaldo` | El MVP existe en las dos variantes |
| P-11 | U2 / `comun` | **Guard de staff de la pyme fuera de la VPN**, distinto del guard de Filament (operadores Hefesto) y del `customer` de U7; MFA **obligatoria**, `sesion.acotada`, throttle de login por cuenta e `ip_hash`, step-up MFA invocable desde Inertia (reembolso, [D-8]) | Decisión del 2026-12-01: el personal ya no entra por VPN. [SV] nombre del guard y si U2 ya lo define |
| P-12 | preset `inertia-react` / U2 | **Shell de la app Inertia del personal** (prefijo propio, distinto de `/consola`): layout, navegación por permisos, props compartidas mínimas sin PII (id y nombre visible del usuario, permisos, nombre del negocio), CSP con nonce, sin caché para autenticados, limitador propio y los tests de frontera del preset (`PropsCompartidasSinPiiTest`, `PropsDeLaConsolaSonDataTest`, `TiposGeneradosAlDiaTest`, `ZiggyListaBlancaTest`) aplicados a ese shell | Hoy el preset monta solo `/consola` [V]; no debe armarlo cada vertical |
| P-13 | `hefesto-php` | Equivalente Inertia de `StateMachineActions`: transiciones permitidas para el `Actor` como Data class (`TransicionDisponibleData{accion, etiqueta, requiere_motivo, requiere_step_up}`) y un endpoint de ejecución común | `StateMachineActions::for` es de Filament; mismo pedido que taller PC-13 |

---

## 6. Permisos, roles y tenant

- Roles de staff de la pyme (guard de staff, P-11; app del personal): los de U2 (Dueño, Encargado, Vendedor), más un
  rol nuevo **`profesional`** que crea el módulo [D-5]. Permisos de `spatie/laravel-permission` (dependencia de Shield,
  `composer.json:18` del scaffold [V]) con prefijo `reservas.` *(antes «permisos Shield»; Shield queda solo para los
  recursos de la consola de operador, ajuste del 2026-12-01)*. Aparte, el rol **`operador_hefesto`** del guard de
  Filament (consola tras VPN, §4.7.3) no es de la pyme ni opera reservas:

| Permiso | Dueño | Encargado | Vendedor | Profesional |
|---|---|---|---|---|
| ver agenda completa | ✓ | ✓ | ✓ | solo la propia (`res_profesionales.user_id`) |
| crear / reprogramar / cancelar | ✓ | ✓ | ✓ | — |
| confirmar | ✓ | ✓ | ✓ | — |
| iniciar / completar / no asistió | ✓ | ✓ | ✓ | solo las propias |
| registrar abono | ✓ | ✓ | ✓ | — |
| reembolsar (step-up MFA) | ✓ | ✓ | — | — |
| ver teléfono y correo del cliente | ✓ | ✓ | ✓ | — (ve nombre, servicio y notas de la reserva) |
| servicios, profesionales, jornadas, bloqueos | ✓ | ✓ | bloqueos | bloqueos propios |
| ajustes y política pública | ✓ | — | — | — |
| exportar / suprimir (ARCOP) | ✓ | — | — | — |

- Los roles de la máquina (`allowedRoles`) se resuelven desde el `Actor` (rol del usuario en el guard de staff de la
  pyme) en el `TransitionContext`; `cliente` sale del guard `customer`; `sistema`, de comandos; el operador de Hefesto
  solo ejecuta la corrección con motivo (§4.7.3). [SV] que roles de dos guards convivan en `spatie/laravel-permission`
  sin choques de nombre.
- **Tenant**: isla = un tenant (`TenantFijo`, PC §5; plataforma unificada §5.3). `tenant_id` en toda tabla `res_*`, con
  `TenantScope` y policies que comparan tenant además del scope. En Postgres, RLS como defensa adicional (PC §4: «no
  sustituto»), con `current_setting('app.tenant_id')` fijado por middleware, igual que el formato de import. El
  tenant nunca sale de la URL, el cuerpo ni una cabecera.
- Profesional: la policy filtra por `recurso_id IN (recursos del user)` **en la consulta**, no solo al mostrar, y el
  controlador le entrega `ReservaFichaProfesionalData` (sin contacto del cliente), nunca la Data completa.

---

## 7. Seguridad

| Vector | Control (requisito del plan) |
|---|---|
| **IDOR (staff)** | *(Antes «Rutas Filament por ulid»; ajustado el 2026-12-01.)* Rutas Inertia de la app del personal por ulid; `authorize` con Policy + `TenantScope` en **cada** endpoint (GET de página y cada mutación) y re-autorización en la Action; hijos (cobros, notas) resueltos a través de la reserva autorizada; el profesional solo ve lo suyo por consulta. Tests: un profesional pide la reserva de otro → 404; recorrido de **todas** las rutas de la app del personal con ulid de otro tenant → 404. En la consola de operador, acciones Livewire re-autorizadas e ids `#[Locked]` |
| **Superficie pública del personal** | Nueva el 2026-12-01: la app del personal ya no está tras VPN. MFA **obligatoria** para todo el guard de staff (P-11) y step-up en reembolso [D-8]; throttle de login por cuenta e `ip_hash` y limitador propio del grupo de rutas; `sesion.acotada`, rotación de contraseña cierra sesiones, sin caché para autenticados, CSP con nonce; props compartidas mínimas sin PII (`PropsCompartidasSinPiiTest` sobre el shell, P-12); Ziggy con lista blanca (no publica rutas de la consola); el guard de staff no entra a la consola ni el de Filament a la app del personal (test en ambos sentidos). Exposición por túnel/WAF [SV: lo define la plataforma] |
| **IDOR (público)** | `MiReserva` se busca por `ulid` **y** `cliente.customer_id = auth('customer')->id()`; otra cosa da 404 (U7 §5.3). El `codigo` correlativo nunca es clave de ruta pública |
| **Enumeración de horas** | `GET /reservar/horas?servicio=&profesional=&fecha=` es anónimo (hay que poder mirar antes de crear cuenta), pero devuelve solo `HH:MM` libres: ni motivo de bloqueo, ni ocupante, ni conteos. Fecha dentro de `[hoy, hoy + horizonte]` y solo servicios y profesionales `visible_publico`; lo demás da 404 uniforme. Throttle `60/min` por IP y `600/día` por IP; caché de 30 s por `(servicio, profesional, fecha)` (la verificación real ocurre al reservar) |
| **Enumeración de clientes** | El flujo público nunca busca un cliente por dato ingresado: el `Cliente` se resuelve desde el `Customer` autenticado (correo verificado por U7). Si no existe, se crea; si existe uno con el mismo `correo_hash` sin `customer_id`, se enlaza, porque U7 ya demostró la propiedad del correo [D-4]. Las respuestas no revelan si el correo o el teléfono ya estaban |
| **Acaparamiento de horas** | `max_pendientes_por_cliente` (2), vencimiento de las pendientes con abono [D-9], throttle de creación `5/min` y `20/día` por cuenta, y `10/día` por `ip_hash` |
| **CSRF** | Inertia con el token XSRF de Laravel en toda mutación, en la app pública **y** en la app del personal; la consola de operador lo trae de Filament. Ninguna mutación por GET |
| **Manipulación de precio/duración** | Data class de entrada solo con `servicio`, `profesional`, `fecha`, `hora`, `telefono?`, `consentimiento_whatsapp`, `clave_idempotencia`. El precio, la duración, el buffer y el abono los pone el servidor (R7, test del MVP portado) |
| **Asignación masiva** | `$fillable` cerrados; nunca `request()->all()`; Data classes de entrada con lista cerrada de campos también en la app del personal (precio, abono, tenant y actor los pone el servidor) |
| **Carreras** | §4.5 (candado + exclusión) e idempotencia |
| **SSRF** | El módulo no hace salidas HTTP. R7 tiene host constante (`graph.facebook.com`, R7 §4). Ningún ajuste admite URL (las instrucciones de abono son texto plano, escapado) |
| **Inyección / XSS** | Textos libres (notas, motivo, instrucciones) se escapan; React y Blade escapan por defecto; nada en `dangerouslySetInnerHTML` ni en expresiones Alpine (lección de `agenda-horas`). Exportaciones CSV de la app del personal y de la consola anteponen `'` a celdas que empiezan con `= + - @` |
| **Exposición de los frentes** | *(Antes «Exposición del panel»: Filament solo por VPN para el staff; ajustado el 2026-12-01.)* Consola de operador Filament solo por VPN, guard de Filament y MFA obligatoria (U7 §1.1), solo agentes de Hefesto. App del personal fuera de la VPN con guard de staff y MFA (fila «Superficie pública del personal»). App pública por túnel/WAF y guard `customer` aparte. Tres guards que no se aceptan entre sí |
| **Logs** | Sin PII: ulids y códigos sí; nombre, teléfono, correo, notas y motivo nunca. `activity_log` solo con ids y la acción |
| **Antibots** | El punto de U7 (registro). La reserva en sí exige cuenta verificada; sin CAPTCHA visual |

---

## 8. Ley 21.719 en concreto

### 8.1 Inventario de datos y base de licitud

| Dato | Titular | Dónde | Base de licitud | Cifrado |
|---|---|---|---|---|
| Nombre, correo, teléfono, RUT (opcional) | cliente final | `cli_clientes` (pieza) | ejecución de contrato / medidas precontractuales (agendar y prestar el servicio) | `CifradoCast` + hash (pieza) |
| Fecha, hora, servicio, profesional, estado de la reserva | cliente final | `res_reservas`, `age_citas` | ejecución de contrato | no es PII directa; se vincula por `cliente_id` |
| Notas de la reserva y motivo de cancelación | cliente final | `res_notas`, `res_reservas.motivo` | ejecución de contrato / interés legítimo (operación) | `CifradoCast` |
| Pagos (monto, medio, referencia) | cliente final | `caja` | obligación legal (respaldo contable/tributario) + contrato | según `caja` |
| Teléfono para WhatsApp y consentimiento | cliente final | `whatsapp_consents` (R7) | **consentimiento** (R7 §3) | `EncryptedSeguro` en R7 (ver riesgo §12-R4) |
| Correo para avisos de la reserva | cliente final | `cli_clientes` | ejecución de contrato (el aviso es parte del servicio reservado) | pieza |
| Hash de IP de la reserva pública | cliente final | `res_reservas.ip_hash` | interés legítimo (antiabuso) | HMAC, sin IP en claro |
| Nombre, especialidad y usuario del profesional | trabajador del negocio | `age_recursos`, `res_profesionales` | contrato de trabajo; **publicar** `nombre_publico` requiere su consentimiento (por eso es alias opcional y por omisión no se publica) | no (dato laboral no sensible) |

### 8.2 Minimización
- El RUT **no** se pide para reservar (el MVP tampoco lo tenía). Solo lo carga el staff si lo necesita.
- En público: correo (de U7), nombre y teléfono opcional. Nada más.
- El profesional no ve teléfono ni correo del cliente (§6). Con el frente Inertia (2026-12-01) esto se garantiza **en
  la Data class, no en la vista**: `ReservaFichaProfesionalData` y `ReservaAgendaData` no tienen campos de teléfono,
  correo ni RUT, porque las props viajan completas al navegador y ocultarlas en React no protege nada. Test: la
  respuesta JSON `X-Inertia` de la agenda y la ficha para un profesional no contiene los valores demo de contacto, y
  falla si se agrega a propósito un campo de contacto (revertir después).
- Props compartidas de la app del personal sin PII del cliente ni del usuario más allá de id, nombre visible y permisos.
- **Datos de salud**: varios rubros (masoterapia, kinesiología, podología, estética) pueden revelar salud en el nombre
  del servicio o en las notas. Reservas **no** es ficha clínica: el campo de notas lleva el aviso fijo «No registre
  diagnósticos ni datos de salud» y el servicio tiene `ocultar_en_mensajes`. Un rubro que necesite ficha va a un
  vertical de salud aparte (riesgo §12-R5).
- Las listas de la app del personal paginan (25 por página). No existe el «dame todo el estado» del MVP (§2.5-4).

### 8.3 Cifrado y seudonimización
- PII propia del módulo (`res_notas.texto`, `res_reservas.motivo`) con `CifradoCast`, como PC §2 (no `EncryptedSeguro`,
  que devuelve el texto crudo si no logra descifrar).
- `com_transiciones.motivo` va cifrado (PC §5); `activity_log` sin PII.
- Respaldos: los que defina la plataforma (`spatie/laravel-backup`); los campos ya van cifrados en la base.

### 8.4 Exportación y supresión (ARCOP)
- **Exportación**: reservas aporta (P-3) la sección `reservas` al export del `Cliente`: por reserva, código, fecha y
  hora local, servicio, profesional (`nombre_publico` o «Profesional»), estado, precio, abono, cobros (monto, medio,
  fecha), notas y motivo descifrados, y si hubo consentimiento de WhatsApp (R7 exporta su propio registro). Por U7, el
  cliente también la ve en «Exportar mis datos».
- **Supresión**:
  - Veto (P-3) mientras tenga reservas **activas futuras**: «Cancele primero las reservas pendientes o confirmadas».
    El sistema no las cancela solo [D-17].
  - Sin veto, reservas **anonimiza**: `cliente_id = null`, borra `res_notas` y `motivo`, y deja `ip_hash = null`.
    Conserva estado, fechas, servicio y montos (estadística y respaldo contable).
  - Los cobros siguen la regla de `caja`/`clientes` (seudónimo, PC §11-D2). Las reservas de un cliente suprimido se
    muestran como «Cliente suprimido».
- **Rectificación**: la hace `clientes`; reservas no copia PII, así que no hay nada que propagar.

### 8.5 Plazos de conservación (comando `reservas:retencion`, diario) [D-18]

| Dato | Plazo | Acción |
|---|---|---|
| Reservas en estado final | 24 meses desde `inicio_en` | anonimizar como en §8.4 (sin borrar fila) |
| `ip_hash` | 90 días | poner en null |
| Espera `agendada`/`cerrada` | 90 días | borrar (vía `agenda`) |
| Cobros | plazo tributario que fije `caja` (6 años es lo habitual para respaldos contables en Chile, **[SV]**: confirmar con contador) | retener; seudonimizar al suprimir |
| Mensajes WhatsApp | 180 días (R7 §6) | lo hace R7 |
| Selección pública en sesión | duración de la sesión | — |

### 8.6 Servicios externos (WhatsApp/Meta) y pseudonimización
- El número de teléfono **tiene** que viajar a Meta: no es seudonimizable. Lo que sí se minimiza son los parámetros:
  - `customer_name` → **solo el nombre de pila** (primera palabra del nombre descifrado) [D-19];
  - `service_name` → `nombre_en_mensajes`, o «tu hora» si `ocultar_en_mensajes`;
  - `appointment_at` → «lun 14-dic 10:00» en la zona del negocio.
  - Nunca viajan RUT, correo, notas, monto pagado ni nombre completo.
- Clave de idempotencia: `reserva:<ulid>:confirmacion` y `reserva:<ulid>:recordatorio:<horas>`.
- **Consentimiento**:
  - Público: casilla aparte, sin marcar, con el texto de R7 que nombra al negocio, menciona que Meta procesa fuera
    de Chile y explica la baja (`ConsentRegistry::grant(source='web_form')`).
  - App del personal: el staff registra `in_person`/`operator` solo con la casilla «El cliente lo autorizó» y se audita quién lo marcó.
  - Sin consentimiento vigente, el aviso va por correo, o no sale. Nunca por WhatsApp.
- Transferencia internacional declarada en el registro (R7 §7).

### 8.7 Registro de tratamiento
- Reservas declara su finalidad: «Agendar, confirmar y prestar servicios con hora; cobrar abonos; avisar al cliente».
  Lo hace con el mecanismo que adopte `clientes`/Cumplimiento: `privacidad:rat` de `laravel-shared` o el atributo
  `#[Tratamiento]` de `feature/registro-21719`, que no está en develop [V R7 §«Lo que ya existe»]. Declara campos,
  categoría, base, conservación (§8.5) y destinatarios (Meta como encargado si R7 está activo).
- Criterio de F3: `registro:tratamiento --estricto` (o `privacidad:rat --json`) lista los campos cifrados de `res_*`
  con base y plazo, sin `FALTA`.

---

## 9. Accesibilidad (WCAG 2.2 AA) y rendimiento de la reserva pública

### 9.1 Accesibilidad
- Selector de hora: grupo de radios nativos con `<fieldset>`/`<legend>` («Horas disponibles el lunes 14 de
  diciembre»), recorrible con flechas; los días también son radios. Alternativa `<input type="date">` para quien
  prefiera escribir la fecha.
- Áreas táctiles de **44×44** (la app pública es para teléfono; la regla global pide 44 en terreno y 24 como mínimo).
- Contraste 4.5:1 (texto) y 3:1 (bordes, foco) en claro y oscuro. La hora seleccionada se distingue por borde, ícono
  y texto («seleccionada»), no solo por color. Las horas no disponibles no se dibujan (no hay «deshabilitadas grises»).
- Cada paso mueve el foco al encabezado `h1` del paso; un `aria-live="polite"` anuncia «12 horas disponibles» al
  cambiar de día y «Esa hora se acaba de tomar» en conflicto. Errores en texto junto al campo y en un resumen enlazado.
- Foco visible y no tapado por la cabecera fija (`scroll-margin-top`). Si hay modal (confirmar cancelación), atrapa el
  foco y cierra con `Esc`.
- `prefers-reduced-motion`: sin transiciones entre pasos.
- Etiquetas `label` en todo campo; `autocomplete="tel"`, `inputmode="tel"`.
- Sin CAPTCHA visual.
- Verificación: `e2e` Playwright `accesibilidad` (axe en ambos modos + recorrido por teclado de punta a punta del
  flujo) y capturas de escritorio y móvil, en claro y oscuro, con los estados de foco, hover, activo y deshabilitado.

### 9.2 Rendimiento (medido en campo; el plan agrega la medición)
- **LCP < 2,5 s**: el paso 1 llega con los servicios en las props iniciales (sin fetch extra); sin imágenes grandes
  arriba; tipografía del sistema o la del kit con `font-display: swap`. Si el preset tiene SSR de Inertia, se usa;
  **[SV]** que lo tenga.
- **INP < 200 ms (meta 150)**: elegir día pide horas con una recarga parcial de Inertia (`only: ['horas']`) o una
  petición JSON, cancelable si el usuario cambia de día. Elegir hora es estado local, sin ir al servidor. Nada de
  librerías de calendario pesadas (se usa `Intl.DateTimeFormat`).
- **CLS < 0,1**: la lista de horas reserva su alto con un esqueleto de tamaño fijo mientras carga.
- Presupuesto JS de la ruta `/reservar`: ≤ 120 KB gz propios de la ruta, con code splitting por página [D-20].
- Servidor: horas del día calculadas en una consulta por recurso (citas + bloqueos del día con índice
  `(tenant_id, recurso_id, inicio_en)`); sin N+1 en «Sin preferencia» (carga por lote de recursos).

### 9.3 App del personal (agregado el 2026-12-01)
- Las mismas reglas WCAG 2.2 AA: agenda con alternativa en lista, bloques con texto de estado, diálogos que atrapan el
  foco y cierran con `Esc`, errores de guarda en texto, áreas táctiles 44×44 en mostrador.
- INP < 200 ms (meta 150) al cambiar de día o de profesional en la agenda: recarga parcial de Inertia (`only:`), sin
  sondeo; code splitting por página. Capturas escritorio y móvil, claro y oscuro, de cada pantalla aprobada por César.

---

## 10. Migración desde el MVP y semilla demo

### 10.1 Mapeador `hefesto-reservas` v1 (registrado en `Importador`, PC §7)
Fuentes: `FilaSupabase` (`hefesto_reservas_states.state`), `ArchivoDeRespaldo` (`payload.state ?? payload`,
`lib/transfer.ts:2`) y `FilaD1Sites` (P-10). Antes de mapear, el normalizador repite las validaciones de
`validateTransfer` (`transfer.ts:2`): ids únicos, montos enteros seguros, `deposit ≤ price` y `Σpagos ∈ [0, price]`.

| Origen | Destino | Detalle |
|---|---|---|
| `settings` | datos del emisor (`documentos`) + `res_ajustes` | `currency` debe ser `CLP` o la corrida falla |
| `customers[]` | `Cliente` (`tipo=persona`, `rut=null`) | mapeador común de `clientes`; `notes` → `Cliente.notas` |
| `services[]` | `Articulo` (`tipo=servicio`, `precio=price`, `precio_incluye_iva=true`, `afecto_iva=true` [D-15], `categoria=category`, `activo=active`) + `agenda.Servicio` (`duracion, buffer`) + `res_servicios` (`abono_clp=deposit`, `visible_publico=false`) | |
| `professionals[]` | `Recurso` + una `Jornada` por cada día en `days` con `start/end` + habilitaciones `serviceIds` + `res_profesionales` (`especialidad, color`) | `active=false` → recurso inactivo |
| `bookings[]` | `age_citas` (con instantes calculados en `America/Santiago`; `bloquea` según el estado) + `res_reservas` (`codigo = id` numérico, `canal=importado`, `estado` mapeado, `servicio_nombre, precio, abono, duracion, buffer` copiados, `motivo = reason`) | estados: `Pendiente→pendiente`, `Confirmada→confirmada`, `En atención→en_atencion`, `Completada→completada`, `No asistió→no_asistio`, `Cancelada→cancelada` |
| `payments[]` | `caja.Cobro` (`amount > 0` → abono con su medio; `amount < 0` → reembolso de `|amount|` con medio `transferencia` y nota «medio no registrado en origen» en el informe) | sin sesión de caja (P-6) |
| `history[]` | `com_transiciones` con `actor_rol='importado'` (texto cifrado como motivo) | |
| `blocks[]` | `agenda.Bloqueo` | |
| `waitlist[]` | `agenda.EsperaCita` (`preferencias={fecha}`, notas cifradas; estado igual) | |
| `audit[]` | `activity_log` `log_name='importado'` con `action` y `reference`; **sin `detail`** ni `actor` (pueden traer nombre o correo, §2.5-1) | |

- Reservas históricas: se omite la validación de jornada y pasado (P-4), pero **no** la de traslape. Si el JSON trae
  un traslape entre reservas que ocupan, la corrida falla en el informe y no escribe nada.
- `res_correlativos.siguiente = max(codigo) + 1`.
- Cuadratura exigida en el informe: Σ`price`, Σ`deposit` y Σ`payments.amount` antes = después, al peso, y conteos por
  colección. Segunda corrida: 0 creados.
- Datos reales: solo con `--aprobacion` (`hefesto.aceptacion/v1`) o `--seudonimizar` (PC §7). Hoy no hay datos reales
  de clientes en el MVP [V inventario §3.3].
- El seed de `reservas-odoo` no se importa (otro formato; D archivado).

### 10.2 Semilla demo (solo ficticia)
- Tomar la forma de `seed()` del MVP (`domain.ts:8`): 4 servicios, 3 profesionales, 3 clientes, 2 reservas de hoy y una
  con abono. Los nombres de persona del seed son ficticios; aun así se reemplazan por nombres generados con el Faker
  `ChileProvider` del núcleo.
- Correos `@demo.invalid` (acuerdo C1 de graduar; el MVP usa `example.com`).
- Teléfonos: **nulos** en la demo. Los `+56 9 5555 04xx` del MVP podrían ser números reales asignables **[SV]**.
- La isla demo fuerza `WHATSAPP_DRIVER=fake`.
- Comando `reservas:demo` que se niega a correr si `app.env = production`, salvo con `--forzar-demo` sobre un tenant
  marcado demo.

---

## 11. Fases de entrega

Cada fase: plan sellado en `.superpowers/minimax/reservas-<fase>/plan.md`, TDD rojo→verde, PHPStan nivel 8 en
verde, `vendor/bin/pest tests/Generador/Modulos/Reservas` y la verificación con `verificar.sh`. Toda fase que toca
dinero o concurrencia corre en **MariaDB y Postgres** (`PORTABILIDAD_MARIADB_*`, `PORTABILIDAD_PGSQL_*`).

| Fase | Contenido | Depende de | Criterio de aceptación verificable |
|---|---|---|---|
| **F0** Prerrequisitos | Confirmar que `comun`, `clientes`, `articulos`, `caja` y `agenda` están en develop con P-1, P-2, P-4, P-5 y P-8 resueltos | PC planes 1–7 | Checklist en el plan con el commit de cada pieza; si falta una, F1 no se sella |
| **F1** Dominio | Migraciones `res_*`, `reserva.machine.json` (valida con `hefesto_statemachine_check`), modelo `Reserva` con `HasDeclarativeStateMachine` y payload calculado, Actions (`CrearReserva`, `ReprogramarReserva`, `TransicionarReserva`, `RegistrarAbono`, `RegistrarReembolso`, `AgregarNota`, `AgendarDesdeEspera`), policies, tenant, outbox, `comun:vencimientos` (`vencer`) | F0 | Las 18 reglas R1–R18 como tests Pest con los valores del MVP (10:45 traslapa, 11:00 cabe, domingo y 18:30 fallan; abono 5000; saldo 17000; reembolso 5001 falla; bloqueo 10–11 falla y 12–13 pasa; espera atómica); los 9 tests de `zona-horaria.test.mjs` con las mismas fechas; **test concurrente**: 20 procesos reservan la misma hora → exactamente 1 éxito y 19 `HorarioOcupado`, en Postgres y en MariaDB; otro concurrente de bloqueo contra reserva; el constraint `23P01` se ejercita con un insert directo sin candado (solo Postgres); IDOR entre tenants → 404; sin tenant → 0 filas; `vencer` en pendiente vencida y no en una con abono; transición con motivo de 9 caracteres falla |
| ~~**F2** Panel~~ | (reemplazada el 2026-12-01 por decisión de César: decía «Recursos y página de agenda Filament, Shield, rol `profesional`, `StateMachineActions`» con tests Livewire) | | |
| **F2** App del personal | Páginas Inertia de §4.7.2 (agenda, reservas, catálogo, bloqueos, espera, ajustes), Data classes por rol, tipos generados, rol `profesional`, transiciones vía P-13. Cada pantalla: diseño en lienzo y **parada con César** antes de integrar | F1, P-11, P-12, P-13, P-9 | Tests Feature por acción y rol (el vendedor no reembolsa; el profesional no ve teléfono ni la reserva de otro, comprobado en el JSON `X-Inertia`); reembolso pide step-up MFA desde Inertia; MFA exigida a todo el staff; throttle 429; IDOR entre tenants en todas las rutas → 404; guards personal ↔ operador separados en ambos sentidos; `PropsCompartidasSinPiiTest`, `TiposGeneradosAlDiaTest` y `tsc --noEmit`; capturas con `chrome-devtools` de escritorio y móvil, en claro y oscuro; `revisor-a11y` sin hallazgos AA; ninguna PII en `activity_log` (test que lo recorre) |
| **F2-b** Consola de operador | `ReservaResource` de solo lectura y corrección con motivo en Filament tras VPN, Shield | F1 | sin acciones de alta, cobro ni reembolso en la consola; corrección auditada con el operador como actor |
| **F3** Datos | Mapeador del importador, `reservas:demo`, aportes ARCOP (P-3), `reservas:retencion`, registro de tratamiento | F1, `importador` | `seed()` del MVP importado: conteos exactos, dinero cuadrado al peso, segunda corrida 0 creados; JSON con traslape → corrida rechazada sin escribir; export de un cliente trae sus reservas descifradas; supresión con reserva futura → veto con mensaje; sin ella → anonimizada y montos intactos; retención con `travelTo` + 24 meses; `registro:tratamiento --estricto` sin `FALTA` |
| **F4-a** Avisos por correo | Confirmación y recordatorio por correo (`ShouldQueue`), tipos U1 si existe | F1 | Notificación en cola con solo el ulid; recordatorio idempotente (dos corridas = un correo); no se envía a reservas canceladas; texto sin datos de salud cuando `ocultar_en_mensajes` |
| **F4-b** WhatsApp | Canal R7 con parámetros minimizados y consentimiento | R7 en develop | Sin consentimiento → `blocked_no_consent` y cae a correo; `customer_name` = nombre de pila; idempotencia por clave; con revocación entre encolado y envío no sale (lo cubre R7, con test de integración) |
| **F5** App pública | Páginas Inertia, Data classes, tipos generados, throttles, política del cliente | U7 en develop, P-7, P-9, **parada con César** sobre el diseño | Tests Feature: precio del cliente ignorado; horas fuera del horizonte → 404; servicio no visible → 404; `MiReserva` ajena → 404; tope de pendientes; throttle 429; cancelación fuera de plazo rechazada; `PropsDeLaConsolaSonDataTest`/`TiposGeneradosAlDiaTest` equivalentes para `/reservar`; `tsc --noEmit`; Playwright E2E del flujo completo + `accesibilidad`; medición LCP/INP/CLS en la ruta |
| **F6** (después) | Boleta al completar (R2), pago en línea del abono | R2, pasarela | fuera de este documento |

Escáneres por fase: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff. En F5 además
`/security-review` (endpoint público y datos personales); desde el 2026-12-01 también en F2, porque la app del
personal queda fuera de la VPN.

---

## 12. Riesgos abiertos

- **R1. Dependencia total de PC.** Nada de F1 empieza sin `comun`…`agenda`. Si PC cambia nombres, este documento se
  ajusta (contratos §5), no al revés.
- **R2. `btree_gist` no disponible** en el Postgres de la isla → solo queda la capa 1. Verificar en F0.
- **R3. MariaDB sin exclusión.** Si alguna isla de reservas queda en MariaDB, la garantía depende de que todo camino
  pase por `Agenda`. Mitigación: test de arquitectura que prohíbe `Cita::create` fuera de `agenda`.
- **R4. Cifrado mixto.** R7 usa `EncryptedSeguro` (devuelve el crudo si no descifra) y PC eligió `CifradoCast`.
  Alinear en R7 antes de F4-b.
- **R5. Datos de salud por rubro.** Un cliente de kinesiología o psicología que use notas libres convierte el módulo
  en tratamiento de datos sensibles. El aviso en pantalla no lo impide. La decisión comercial de vender o no reservas a
  rubros de salud es de César.
- **R6. Boleta.** El MVP registra pagos sin documento tributario, y el negocio sigue obligado a emitir. Hasta R2 hay
  que decirlo en la venta y en pantalla.
- **R7. Efectivo con sesión de caja** cambia el uso respecto del MVP (antes se registraba sin abrir caja).
- **R8. U7 no tiene fecha**: sin U7 no hay app pública, que es el diferenciador comercial frente a Easy!Appointments.
- **R9. Kit React inexistente** en `hefesto/laravel-ui`: la app pública **y, desde el 2026-12-01, la app del
  personal** (agenda multi-columna incluida) pueden terminar con componentes propios si P-9 no se resuelve.
- **R11. Superficie pública nueva** (2026-12-01): la app del personal sale de la VPN; un olvido de Policy o una Data
  class con contacto de más ya no lo frena la red. Mitigación: §7 (filas IDOR y superficie), §8.2 y `/security-review` en F2.
- **R12. Shell y guard del personal sin dueño ni fecha** (P-11, P-12): F2 no empieza sin ellos; el dominio F1 sí.
- **R10. `presets/esquema.json` con `db.default = mariadb`**: contradice «Postgres por omisión» para Hefesto. Lo
  resuelve quien sea dueño del esquema; reservas fuerza `postgres` [D-3].

## 12-bis. Decisiones tomadas sin consultar (César puede revertirlas)

1. **D-1** El módulo se enciende por el derecho `modulo.reservas` de la plataforma unificada (con respaldo
   `reservas.habilitado` en config); la app pública, además, con `reservas.publico.habilitado`, apagado por omisión.
2. **D-2** Reservas sigue el valor por omisión de PC §11-D4: agenda del núcleo para reservas integradas;
   Easy!Appointments queda como servicio gestionado aparte. No se porta nada de él.
3. **D-3** Las islas de reservas se generan con `db: postgres`, para tener la restricción de exclusión.
4. **D-4** En público, un `Customer` U7 verificado se enlaza al `Cliente` existente con el mismo correo (por hash);
   si no existe, se crea.
5. **D-5** Se crea el rol de staff `profesional` (además de Dueño, Encargado y Vendedor de U2), limitado a su agenda
   y sin teléfono ni correo del cliente.
6. **D-6** No se puede reservar en el pasado (el MVP lo permitía), salvo en la importación.
7. **D-7** «No asistió» solo se marca después de la hora de inicio (el MVP lo permitía en cualquier momento).
8. **D-8** El reembolso exige el permiso `reservas.reembolsar` (Dueño y Encargado), motivo y step-up MFA.
9. **D-9** Una reserva pública pendiente con abono > 0 vence a las 24 h si no se registra el abono (pasa a cancelada
   por `vencer`). Las creadas por el personal (`canal = panel`) no vencen.
10. **D-10** El cliente final puede cancelar en línea hasta 12 h antes. Después, solo el negocio. El reembolso sigue
    siendo manual.
11. **D-11** La zona horaria es un ajuste del negocio (`America/Santiago` por omisión; admite `America/Punta_Arenas`).
12. **D-12** En el cambio de hora, una hora local inexistente no se ofrece y una repetida se toma en su primera ocurrencia.
13. **D-13** Reservas v1 no acepta fiado (`credito_cliente`) como medio de pago.
14. **D-14** La app pública ofrece «Sin preferencia» de profesional. El servidor asigna el primer profesional
    disponible a esa hora, en orden estable por id.
15. **D-15** Todo servicio reservable necesita un artículo con precio. Los precios importados del MVP se tratan como
    IVA incluido y afectos.
16. **D-16** La referencia del pago es obligatoria en todos los medios, también en efectivo (como en el MVP), aunque `caja` la permita vacía.
17. **D-17** La supresión de un cliente con reservas activas futuras se rechaza hasta que el staff las cancele. No
    hay cancelación automática.
18. **D-18** Conservación: reservas finales se anonimizan a los 24 meses, `ip_hash` a los 90 días y la espera cerrada a los 90 días.
19. **D-19** WhatsApp lleva solo el nombre de pila y, si el servicio lo marca, «tu hora» en vez del nombre del servicio.
20. **D-20** Presupuesto de JS de la ruta pública: ≤ 120 KB gz propios.
21. **D-21** Motivo de cancelación con mínimo de 10 caracteres (lo impone `hefesto-statemachine`). Los motivos importados más cortos se conservan.
22. **D-22** El precio, el abono, la duración y el buffer quedan copiados en la reserva. Editar el servicio no los cambia (igual que el MVP).
23. **D-23 (decisión de César, 2026-12-01; no es «sin consultar»)** El personal de la pyme (dueño, encargado,
    vendedor, profesional) usa la app Inertia + React + TS fuera de la VPN, con guard de staff y MFA; Filament queda
    como consola de operador de Hefesto tras VPN con recursos mínimos; reglas solo en Actions y Policies con un `Actor`
    por frente; minimización por rol en Data classes; toda pantalla nueva pasa por lienzo y parada con César.
    Reemplaza la meta 4 y el panel Filament de §4.7 y F2 de la versión anterior.

## 13. Sin verificar
- Disponibilidad y privilegios de `btree_gist` en la imagen de Postgres de Hefesto.
- Comportamiento de Carbon ante horas locales ambiguas en `America/Santiago`.
- SSR de Inertia en el preset (afecta LCP).
- Plazo tributario exacto de conservación de respaldos de pagos.
- Que los teléfonos `+56 9 5555 04xx` del seed sean inexistentes.
- Que el throttle de login del MVP portable se comparta de verdad detrás de Traefik (deducido del código, no probado).
- Firmas finales de `agenda`, `caja` y ARCOP: PC es un borrador y los nombres de §5.5 son la interfaz esperada, no la construida.
- Nombre y existencia en U2 del guard de staff de la pyme fuera de VPN (P-11); convivencia de roles de dos guards en
  `spatie/laravel-permission`; exposición (túnel/WAF) de la app del personal.
- Que `ReservaFichaData` deba mostrar teléfono y correo al vendedor (§6) ahora que la app está fuera de VPN: se mantuvo
  como estaba; revisar si conviene restringirlo a dueño y encargado.
- No ejecuté ninguna suite, build ni Docker; no hice `git fetch` (las ramas citadas pueden estar atrasadas respecto de GitHub).
