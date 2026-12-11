# Módulo `soporte` del núcleo hefesto-scaffold: diseño

Fecha: 2026-12-01 · Entidad: **Hefesto** · Estado: borrador para revisión (coordinador dev-8d y César).
Orden de origen: `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` §1, punto 8 (soporte).
Base: `hefesto-scaffold` `origin/develop` @ `a62d497a`. Contrato de piezas comunes: borrador
`~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` (en adelante
**PC**). Specs hermanas usadas como molde: `2026-12-01-modulo-reservas-design.md` y `2026-12-01-modulo-taller-design.md`.

Fuentes leídas (solo lectura, sin ejecutar nada):
- MVP A a portar: `~/Dev/personal/mvp/hefesto-soporte-supabase-odoo` (en adelante **MVP**). Reglas en `lib/domain.ts`
  (28 líneas muy densas; se cita por línea), API en `app/api/service/route.ts`, servidor portable en
  `portable/server.mjs`, validación de respaldo en `lib/transfer.ts`, pantallas en `app/page.tsx`, tests en
  `tests/domain.test.mjs` y `tests/sla-bolsa.test.mjs`.
- Referencia D: `~/Dev/personal/mvp/hefesto-soporte-odoo-impl/odoo/hefesto_soporte` (módulo Odoo, **LGPL-3**,
  `__manifest__.py:10`). Solo como modelo conceptual: **nada de su código ni de su esquema entra al núcleo**.
- Specs vecinas (ramas de `hefesto-scaffold`): U1 `feature/nucleo-notificaciones-inapp`
  (`2026-11-29-nucleo-notificaciones-inapp-design.md`), U7 `feature/cuenta-cliente-al-nucleo-spec`
  (`2026-11-29-cuenta-cliente-al-nucleo-design.md`), U2 `feature/nucleo-u2-u6-spec`
  (`2026-11-29-nucleo-equipo-e-invitaciones-design.md`).

Marcas: **[V]** verificado hoy en archivo o git · **[SV]** sin verificar · **[D-n]** decisión tomada sin consultar (§12).

---

## 1. Intención

Una mesa de ayuda donde una empresa de servicios atiende a sus clientes por tickets, con plazos comprometidos (SLA)
medidos en horario hábil chileno y contratos con una bolsa mensual de horas que se consume con tiempo registrado.

**Primer usuario: Hefesto**, para su propia mesa de ayuda a las pymes que le compran sistemas. Después, como módulo
vendible a pymes de servicios (agencias web, soporte informático, mantención de software).

Por qué ahora y así: el MVP ya resuelve el flujo interno, pero guarda todo en un JSON por instancia, con una sola
contraseña compartida, sin cara para el cliente, con la PII en claro y con un SLA de reloj corrido que castiga al
agente por el tiempo en que el cliente no contesta. El inventario lo marca como de poco valor de venta pero de uso
propio inmediato (inventario §2.2 punto 9).

### Metas
1. Portar **completo** lo que hace el MVP: tickets, responsables, prioridades, categorías, SLA de primera respuesta y de
   resolución, conversación, notas internas, contratos con bolsa mensual, registro y anulación de tiempo, procedimientos
   (base de conocimiento), informes e historial.
2. SLA en **minutos hábiles** de un calendario con feriados de Chile, zona `America/Santiago`, con pausa del reloj de
   resolución mientras se espera al cliente.
3. Bolsa de horas con **períodos que se cierran**: lo informado de un mes no cambia después.
4. Portal del cliente (Inertia + React + TS) para abrir y seguir tickets y ver el consumo de su bolsa.
5. Notas internas que **no pueden** llegar al cliente por construcción, con una prueba que lo vigila.
6. Ley 21.719 desde el primer día: cifrado, registro de tratamiento, exportación, supresión y conservación.

### No-metas (v1)
- Entrada de tickets por correo (va en F6, §5.5).
- Chat en vivo, WhatsApp, teléfono integrado. Un contacto telefónico se registra a mano.
- Colas, equipos, reglas de enrutamiento automático, macros, encuestas de satisfacción.
- Facturación de horas extra: el módulo publica el cierre del período; cobrar es de R1/R2.
- Búsqueda de texto libre sobre el contenido de los tickets (está cifrado, ver D-6).
- IA que resuma o responda tickets.

### Anti-metas (si pasan, el módulo fracasó aunque funcione)
- Una nota interna visible en cualquier respuesta, correo, PDF o exportación que llegue a un cliente.
- Un cliente que ve un ticket, un adjunto o el consumo de otro cliente.
- Contenido de tickets (con credenciales pegadas) en logs, `activity_log`, `com_outbox` o servicios externos.
- Consumo de un mes ya cerrado que cambia sin dejar rastro.
- Reglas de negocio dentro de un Resource de Filament o de un controlador Inertia.

---

## 2. Lo que hay hoy en el MVP (verificado)

### 2.1 Arquitectura
- Next 16 + React 19. Todo el negocio en un JSON por dueño: tabla `soporte(owner, data, revision)` en D1
  (`db/schema.ts:2`) o `hefesto_soporte_states(workshop_id, state jsonb, revision)` + sesiones en Supabase
  (`supabase/migrations/202610130001_hefesto_taller.sql:4-15`; el archivo arrastra el nombre de taller). [V]
- Una sola acción `mutate(state, action, actor)` (`lib/domain.ts:12-27`) con concurrencia optimista por `revision`
  (`route.ts`, `POST`). No hay roles: quien entra lo puede todo.
- Formato de respaldo `{format:'hefesto-soporte', schemaVersion:1}` validado en `lib/transfer.ts:2`.

### 2.2 Entidades (claves del estado, `lib/domain.ts:10`)
| Clave | Campos | Nota |
|---|---|---|
| `settings` | `name`, `email`, `phone`, `sla{prioridad:{response,resolution}}` en **horas** | por omisión Baja 24/120, Normal 8/48, Alta 4/24, Urgente 1/8 (`:10`) |
| `customers` | `name`, `contact`, `email`, `phone`, `notes` | una empresa con **una** persona de contacto, en claro (`:13`) |
| `agents` | `name`, `specialty`, `active` | son registros, no cuentas (`:14`) |
| `contracts` | `customerId`, `name`, `start`, `end`, `includedMinutes`, `monthlyFee`, `hourlyRate`, `notes` | sin solape por cliente (`:15`) |
| `tickets` | `id` numérico desde 2001, `customerId`, `contractId`, `title`, `description`, `category`, `priority`, `status`, `agentId`, `createdAt`, `responseDue`, `resolutionDue`, `firstResponseAt`, `resolvedAt`, `closedAt`, `reopenedAt`, `resolution`, `verification`, `messages[]`, `timeEntries[]`, `history[]` | `:16` |
| `messages[]` | `kind` ∈ `Nota interna` \| `Respuesta entregada` \| `Mensaje del cliente`, `body` ≤ 8000, `reference`, `actor` | **las tres clases en el mismo arreglo** (`:20`) |
| `timeEntries[]` | `agentId`, `date`, `minutes`, `billable`, `description`, `voided`, `originalMinutes`, `voidReason` | `:21-22` |
| `articles` | `title`, `category`, `body` ≤ 16000 | procedimientos (`:25`) |
| `audit[]` | `actor`, `action`, `reference`, `detail` | `detail` guarda título, nombre o motivo (`:27`) |

### 2.3 Estados y transiciones reales
- Estados: `Nuevo`, `En curso`, `Esperando cliente`, `Resuelto`, `Cerrado` (`:4`). Activo = no Resuelto ni Cerrado (`:6`).
- Acción `status` (`:19`): Nuevo → En curso | Esperando cliente; En curso → Esperando cliente; Esperando cliente → En
  curso; Resuelto → Cerrado. «En curso» exige responsable; «Esperando cliente» exige motivo.
- `resolve` (`:23`): desde cualquier activo, exige responsable, solución y verificación.
- `reopen` (`:24`): desde Resuelto o Cerrado a En curso, con motivo; **conserva los plazos originales**.
- No hay cierre automático ni anulación de tickets.

### 2.4 Cálculo real del SLA
- Plazos fijados al crear: `createdAt + horas × 3 600 000 ms` (`:16`). **Reloj corrido 24×7**: sin horario hábil, sin
  feriados, sin zona horaria en el cálculo.
- **Sin pausas.** «Esperando cliente» sigue contando (test `tests/sla-bolsa.test.mjs:35`, «sigue activo y cuenta»).
- Cambiar la prioridad **no** recalcula los plazos (`:18`, test `domain.test.mjs:3`).
- Primera respuesta = primer mensaje `Respuesta entregada`, que exige `confirmed === true` y una `reference`
  (`:20`): el agente responde por otro canal y lo registra. Una nota interna no cuenta (test `domain.test.mjs:4`).
- Vencido = activo y (sin primera respuesta y pasado el plazo, o pasado el plazo de resolución) (`:7`).
- Como reabrir conserva los plazos, un ticket reabierto suele nacer vencido.

### 2.5 Bolsa mensual y tiempo
- Consumo del mes (`contractUsage`, `:9`): suma los minutos **facturables** de los tickets del contrato cuyo
  `date.slice(0,7)` es el mes. `remaining = max(0, incluidos − usados)`, `extra = max(0, usados − incluidos)`,
  `estimate = round(extra × tarifa / 60)`.
- **Sin arrastre** de saldo entre meses, sin prorrateo del mes parcial, sin cierre de período.
- El contrato del ticket se fija al crearlo: el vigente hoy para ese cliente (`:16`).
- Registro de tiempo (`:21`): 1–1440 minutos; fecha entre la creación del ticket y hoy; si es facturable, dentro de la
  vigencia del contrato; tope de 24 h por agente y día sin contar anulados; prohibido en tickets cerrados.
- Como la fecha puede ser cualquiera desde la creación, **registrar hoy un tiempo con fecha de un mes pasado cambia
  el consumo de un mes ya informado** al cliente.
- Anulación (`:22`): pone `minutes = 0`, guarda `originalMinutes`, `voided` y `voidReason`; exige motivo; prohibida en
  tickets cerrados. Queda una línea en `history`.
- La referencia Odoo modela lo mismo: contrato en la cuenta analítica (`analytic_account.py:7-13`) y el tiempo como
  línea analítica con `x_billable`, `x_voided`, `x_void_reason`, `x_original_minutes` (`:24-30`). No agrega reglas.

### 2.6 Otras reglas que pasan a test
- No se desactiva un agente con tickets activos (`:14`); solo se asignan tickets activos a agentes activos (`:17`).
- Contratos sin solape para el mismo cliente; fin ≥ inicio (`:15`).
- En los ajustes, resolución ≥ respuesta por prioridad, ambos entre 1 y 8760 horas (`:26`).
- Informe de atención imprimible que **excluye las notas internas** y los tiempos anulados (`app/page.tsx:9`).

### 2.7 Hallazgos de seguridad y datos en el MVP (no se arrastran)
1. Notas internas y respuestas comparten arreglo y solo las separa `kind` (`domain.ts:20`). Basta un filtro olvidado
   para exponerlas. Hoy no salen porque no hay portal; el informe las filtra en la UI (`page.tsx:9`) y el respaldo
   JSON las incluye completas (`page.tsx:32`).
2. PII en claro: empresa, contacto, correo y teléfono (`domain.ts:13`); sin exportación ni supresión.
3. `audit.detail` guarda título, nombre o motivo (`domain.ts:27`), y el actor de `history` es el **correo** del usuario
   (`route.ts`, `mutate(..., user.email)`): PII en la bitácora.
4. Sin cuentas por agente: el portable usa una sola contraseña de administración (`portable/server.mjs:13-16`) con
   límite de intentos en memoria por IP (`:27`). Cookie `HttpOnly; SameSite=Strict` (`:23`), eso sí está bien.
5. La API devuelve `e.message` de cualquier excepción al cliente (`route.ts`, `catch` del `POST`).
6. Bolsa retroactiva (§2.5) y reapertura con plazos viejos (§2.4).
7. La semilla trae nombres de personas plausibles con correos `example.com` y teléfonos `+56 9 5555 06xx`
   (`domain.ts:10`). No se reutilizan: la semilla del núcleo se genera de nuevo (§10.2).
8. El artículo de procedimiento pide «registrar evidencias sin contraseñas» (`domain.ts:10`), pero nada lo hace cumplir.
9. El módulo Odoo de referencia es LGPL-3 (`__manifest__.py:10`).

---

## 3. Enfoques considerados

| | Enfoque | A favor | En contra |
|---|---|---|---|
| A | **Módulo propio del núcleo** `presets/modulos/soporte`, sobre `comun` + `clientes`, máquina declarativa, panel Filament y portal Inertia | Reutiliza clientes, cifrado, ARCOP, auditoría, outbox y U1/U7; reglas testeadas en PHP; sin copyleft | Hay que escribir el SLA hábil y la bolsa |
| B | Servicio gestionado de mesa de ayuda libre (p. ej. Zammad, AGPL-3 [SV]) integrado por API, como la categoría B | Funcionalidad amplia de inmediato | La bolsa de horas chilena y el portal propio quedan fuera; datos de clientes en otro sistema; AGPL obliga a separar; doble cuenta de cliente |
| C | Ticket como `Documento` de `documentos` (PC §8.2) | Reutiliza numeración y PDF | Un ticket no es un documento comercial inmutable: cambia de estado, conversa y se reabre. Forzarlo rompe la regla de inmutabilidad de PC |

**Elegido: A.** Es la única opción que cumple el portado completo, mantiene los datos dentro del tenant y deja las
reglas como código propio sin licencias ajenas. De C se toma solo el PDF y la numeración, como pedidos (§5.6).

---

## 4. Diseño

### 4.1 Forma del módulo
- Ruta `presets/modulos/soporte/` con el molde de PC §4: `README.md`, `config/soporte.php`,
  `database/migrations/000N_create_sop_*_table.php`, `resources/statemachine/ticket.machine.json`,
  `resources/views/` (PDF y correos), `src/` con namespace `Hefesto\Modulos\Soporte\`.
- Prefijo de tabla `sop_`. Ids ULID. Toda tabla lleva `tenant_id string(64)` indexado y el trait `PerteneceATenant`
  (PC §5). Migraciones portables PostgreSQL y MariaDB: Hefesto usa Postgres por omisión (decisión del 28-nov), aunque
  `config/database.php:26` de `origin/develop` todavía tiene `mariadb` como valor por omisión [V]. Los tests del
  módulo corren en ambos motores.
- `SoporteServiceProvider`: config, policies, comandos programados, mapeador del importador (PC §7), aportante ARCOP
  (§8), tipos de aviso U1 (§5.4) y handlers de outbox.
- Declarado en `schemas/catalogo-modulos/v1.json` con `requiere: [comun, clientes]` y opcionales `cuenta-cliente`
  (U7), `notificaciones` (U1), `importador`, `documentos` (PDF).
- Encendido por el derecho `modulo.soporte` de la plataforma unificada; mientras ese contrato no exista, por
  `soporte.habilitado` [D-1]. El portal tiene su propio interruptor `soporte.portal.habilitado` (por omisión `false`).
- Tests en `tests/Generador/Modulos/Soporte/` con `Arranque` (molde `requerimientos`).

### 4.2 Capas: Actions y Policies únicas, dos frentes

Todas las reglas viven en `src/Acciones/*` (una clase por operación, `__invoke` o `ejecutar`) y en
`src/Politicas/*`. Las Actions reciben un `Actor` (valor inmutable: `id`, `guard`, `tipo` ∈ `agente|supervisor|
solicitante|sistema`, `tenant_id`, y si es solicitante, `cliente_id`, `contacto_id`, `puede_ver_todos`,
`puede_ver_consumo`). El `Actor` lo construye el frente a partir del usuario autenticado del guard, **nunca** de la
petición. Filament, Inertia, la API futura y los comandos programados solo llaman Actions; un test de arquitectura
(Pest `arch()`) prohíbe que `Filament\`, `Http\` o `Portal\` escriban modelos `sop_*` directamente.

Lista de Actions: `CrearTicket`, `AsignarTicket`, `CambiarPrioridad`, `CambiarCategoria`, `ResponderAlCliente`,
`RegistrarRespuestaPorOtroCanal`, `AgregarNotaInterna`, `MensajeDelSolicitante`, `TransicionarTicket` (envuelve la
máquina), `ResolverTicket`, `ReabrirTicket`, `RegistrarTiempo`, `AnularTiempo`, `AjustarBolsa`, `CerrarPeriodo`,
`AdjuntarArchivo`, `RedactarContenido`, `GuardarContrato`, `GuardarPoliticaSla`, `GuardarArticulo`,
`PublicarArticulo`.

### 4.3 Qué frente usa cada quien (respuesta al riesgo de U2)

U2 fija: personal de Hefesto en Filament tras VPN con MFA; la gente de una pyme en Inertia, sin VPN
(`2026-11-29-nucleo-equipo-e-invitaciones-design.md:19-24`) [V]. En soporte los agentes pueden ser de los dos mundos.

Decisión [D-2]:
- **Hefesto atiende su propia mesa** (primer uso): sus agentes son staff de Hefesto → **panel Filament** tras VPN,
  guard de staff, MFA, permisos Shield. Sus clientes (pymes y sus contactos) → **portal Inertia** con el guard de
  cliente de U7.
- **Una pyme que compra el módulo para su propia mesa**: sus agentes son «gente de la pyme» → según U2 van en
  Inertia. Esa **consola de agente en Inertia** no entra en v1: es la fase F7, después de U2 y U7, y reutiliza las
  mismas Actions y Policies. Hasta entonces **el módulo no se vende a pymes**; solo lo usa Hefesto.
- Por qué no abrir Filament a la pyme: rompe la frontera VPN de U2/U7 y mezcla el guard de staff con cuentas de
  clientes, que es exactamente lo que U2 prohíbe.
- Por qué no hacer v1 solo en Inertia: Hefesto necesita la mesa ya, sus agentes ya viven en Filament y el panel sale
  mucho más barato. Como las reglas están en Actions, F7 es solo pantallas.

### 4.4 Modelo de datos

Convenciones: `id` ULID PK; `tenant_id string(64)` con índice; `created_at/updated_at`; columnas marcadas «cifr.»
usan `CifradoCast` (PC §2, falla ruidoso; **no** `EncryptedSeguro`, que devuelve el crudo si no descifra). Dinero
en `bigint` CLP vía `Dinero` (PC §5). Instantes en `timestamptz` (Postgres) / `datetime` UTC (MariaDB).

**`sop_calendarios`** (solo si PC no acepta el pedido PCS-1; ver §5.6)
| Columna | Tipo | Regla |
|---|---|---|
| `nombre` | string(80) | |
| `zona` | string(40) | `America/Santiago` por omisión |
| `continuo` | bool | `true` = 24×7, ignora horario y feriados |
| `horario` | json | lista `{dia 1-7 ISO, inicio "HH:MM", fin "HH:MM"}`; por omisión lunes a viernes 09:00–18:00 [D-3] |
| `es_omision` | bool | uno por tenant (índice único parcial en Postgres; en MariaDB, verificado por la Action) |

**`sop_feriados`**: `calendario_id` FK, `fecha` date, `nombre` string(120), `origen` ∈ `semilla|manual`;
único `(tenant_id, calendario_id, fecha)`.

**`sop_categorias`**: `nombre` string(80), `activo` bool; único `(tenant_id, nombre)`.

**`sop_agentes`**: `user_id` (FK a `users`, guard de staff; nullable solo para agentes importados sin cuenta),
`nombre_visible` string(80) (lo que ve el cliente; puede ser solo el nombre de pila), `especialidad`, `activo`.
Único `(tenant_id, user_id)`.

**`sop_politicas_sla`**
| Columna | Tipo | Regla |
|---|---|---|
| `contrato_id` | FK nullable | null = política general del tenant |
| `prioridad` | enum `baja,normal,alta,urgente` | |
| `respuesta_min` | int | 1–525 600, en minutos **del calendario** |
| `resolucion_min` | int | ≥ `respuesta_min` (regla del MVP `:26`) |
| `calendario_id` | FK | |
Único `(tenant_id, contrato_id, prioridad)` (en MariaDB, null en `contrato_id` se cubre con la Action).

**`sop_contratos`**
| Columna | Tipo | Regla |
|---|---|---|
| `cliente_id` | FK `cli_clientes` | |
| `nombre` | string(150) | |
| `inicio`, `fin` | date | `fin ≥ inicio`; sin solape con otro contrato del mismo cliente (MVP `:15`) |
| `minutos_incluidos_mes` | int | 0–100 000 |
| `cuota_mensual` | bigint | `Dinero` |
| `tarifa_hora_extra` | bigint | `Dinero` |
| `arrastre` | bool | por omisión `false` (como el MVP) [D-4] |
| `notas` | text cifr. | |
| `ver_consumo_portal` | bool | por omisión `true` |
Índice `(tenant_id, cliente_id, inicio, fin)`.

**`sop_periodos_bolsa`**
| Columna | Tipo | Regla |
|---|---|---|
| `contrato_id` | FK | |
| `periodo` | char(7) `YYYY-MM` | único `(tenant_id, contrato_id, periodo)` |
| `minutos_incluidos` | int | copia del contrato al abrir el período (cambiar el contrato no altera meses pasados) |
| `minutos_arrastrados` | int | 0 salvo `arrastre` (§4.7) |
| `estado` | enum `abierto,cerrado` | |
| `consumido_min`, `extra_min` | int | se fijan al cerrar; mientras está abierto se calculan |
| `monto_extra` | bigint | `Dinero`, se fija al cerrar |
| `cerrado_en`, `cerrado_por` | | |

**`sop_tickets`**
| Columna | Tipo | Regla |
|---|---|---|
| `numero` | string(20) | `TK-<n>`, único `(tenant_id, numero)`; secuencia por tenant (pedido PCS-2) |
| `cliente_id` | FK `cli_clientes` | obligatorio |
| `contacto_id` | FK `cli_contactos` nullable | quién lo pidió dentro de una empresa |
| `contrato_id` | FK nullable | vigente para el cliente a la fecha de creación (MVP `:16`) |
| `categoria_id` | FK nullable | |
| `titulo` | text cifr. | ≤ 200 al validar |
| `descripcion` | text cifr. | ≤ 8000 |
| `prioridad` | enum | |
| `estado` | string(30) | de la máquina |
| `agente_id` | FK nullable | |
| `canal` | enum `portal,panel,telefono,correo,importado` | |
| `politica_sla_id` | FK | la que regía al crear o al último cambio de prioridad |
| `sla_respuesta_objetivo_min`, `sla_resolucion_objetivo_min` | int | copiados de la política |
| `sla_respuesta_consumido_min`, `sla_resolucion_consumido_min` | int | acumulado de tramos cerrados |
| `sla_respuesta_vence_en`, `sla_resolucion_vence_en` | instante nullable | proyección; null si el reloj está detenido |
| `sla_respuesta_incumplido`, `sla_resolucion_incumplido` | bool | se fijan una vez y no se desmarcan |
| `primera_respuesta_en`, `resuelto_en`, `cerrado_en` | instante nullable | |
| `reaperturas` | smallint | |
| `resolucion`, `verificacion` | text cifr. nullable | obligatorias al resolver (MVP `:23`) |
| `creado_por_tipo`, `creado_por_id` | | agente o solicitante |
Índices: `(tenant_id, estado, prioridad)`, `(tenant_id, agente_id, estado)`, `(tenant_id, cliente_id, created_at)`,
`(tenant_id, sla_resolucion_vence_en)` y `(tenant_id, sla_respuesta_vence_en)` (para el barrido del comando).

**`sop_mensajes`** (solo contenido **visible para el cliente**)
| Columna | Tipo | Regla |
|---|---|---|
| `ticket_id` | FK | |
| `autor_tipo` | enum `agente,solicitante,sistema` | |
| `autor_id` | string nullable | |
| `canal` | enum `portal,panel,telefono,correo,otro,importado` | |
| `cuerpo` | text cifr. | ≤ 8000, texto plano |
| `referencia` | string(120) nullable | obligatoria si un agente registra una respuesta dada por otro canal (MVP `:20`) |
| `redactado_en`, `redactado_por`, `motivo_redaccion` | nullable | §7.6 |
Índice `(tenant_id, ticket_id, created_at)`. Inmutable salvo redacción.

**`sop_notas_internas`** (tabla **separada**; nunca un `kind` en la misma tabla) [D-5]
`ticket_id`, `agente_id`, `cuerpo` cifr. ≤ 8000, campos de redacción. Índice `(tenant_id, ticket_id, created_at)`.

**`sop_adjuntos`**
| Columna | Tipo | Regla |
|---|---|---|
| `ticket_id` | FK | |
| `mensaje_id` | FK nullable | |
| `nota_interna_id` | FK nullable | exactamente uno de los dos (CHECK en Postgres; Action en MariaDB) |
| `nombre_original` | text cifr. | |
| `mime_detectado` | string(80) | por contenido, no por extensión |
| `bytes` | int | |
| `sha256` | char(64) | |
| `ruta` | string | `soporte/{tenant}/{ulid}` en disco privado |
| `estado_escaneo` | enum `sin_escanear,limpio,infectado,error` | |
| `subido_por_tipo`, `subido_por_id` | | |

**`sop_registros_tiempo`**
| Columna | Tipo | Regla |
|---|---|---|
| `ticket_id` | FK | |
| `agente_id` | FK | |
| `contrato_id` | FK nullable | copiado del ticket |
| `periodo_id` | FK `sop_periodos_bolsa` nullable | solo si es facturable con contrato |
| `fecha` | date | local `America/Santiago` |
| `minutos` | int | 1–1440 en `registro`; con signo en `ajuste` |
| `tipo` | enum `registro,ajuste` | |
| `facturable` | bool | |
| `descripcion` | text cifr. | obligatoria |
| `ajusta_a_id` | FK nullable | ajuste que corrige un registro de un período cerrado |
| `anulado_en`, `anulado_por`, `motivo_anulacion` (cifr.) | nullable | escribir una vez |
Índices: `(tenant_id, periodo_id, facturable)`, `(tenant_id, agente_id, fecha)`, `(tenant_id, ticket_id)`.
**Nunca se sobrescriben los minutos** (el MVP los ponía en 0, `:22`): la anulación marca la fila y el consumo la
excluye. Un guardia del modelo lanza `RegistroDeTiempoInmutable` ante cualquier cambio de `minutos`, `fecha`,
`facturable` o de los campos de anulación ya escritos.

**`sop_sla_tramos`**: `ticket_id`, `reloj` enum `respuesta,resolucion`, `inicio`, `fin` nullable, `calendario_id`.
Un tramo abierto por ticket y reloj como máximo. Índice `(tenant_id, ticket_id, reloj)`.

**`sop_articulos`** (procedimientos / KB): `titulo`, `categoria`, `cuerpo` (texto plano ≤ 16 000, en claro: no debe
llevar PII y la UI lo advierte), `visibilidad` enum `interno,clientes` (por omisión `interno`), `publicado_en`,
`actualizado_por`.

**`sop_accesos_portal`** (qué ve cada contacto de una empresa): `cliente_id`, `contacto_id`, `puede_ver_todos` bool
(por omisión `false`), `puede_ver_consumo` bool (por omisión `false`). Único `(tenant_id, contacto_id)`.

Historial: las transiciones van a `com_transiciones` (PC §5) con motivo cifrado. Los cambios de prioridad,
asignación y categoría se registran como entradas en `com_transiciones` con `accion` propia y `desde = hacia` igual al
estado, o en `activity_log` sin PII (el plan elige uno y lo documenta; preferencia: `com_transiciones`, que ya cifra
el motivo).

### 4.5 Máquina de estados `ticket.machine.json` (`hefesto.statemachine/v1`)

Estados: `nuevo` (inicial), `en_curso`, `esperando_cliente`, `resuelto`, `cerrado` (final salvo `reabrir`).

| Acción | Desde | Hacia | Roles | Guardas |
|---|---|---|---|---|
| `tomar` | nuevo | en_curso | agente, supervisor | ticket con agente asignado (MVP `:19`) |
| `pedir_informacion` | nuevo, en_curso | esperando_cliente | agente, supervisor | motivo + **mensaje público en la misma operación** (por eso el reloj de respuesta ya se detuvo) |
| `cliente_responde` | esperando_cliente | en_curso | solicitante, sistema | la dispara `MensajeDelSolicitante` |
| `retomar` | esperando_cliente | en_curso | agente, supervisor | motivo |
| `resolver` | nuevo, en_curso, esperando_cliente | resuelto | agente asignado, supervisor | agente asignado, `resolucion` y `verificacion` (MVP `:23`), mensaje público de solución |
| `cerrar` | resuelto | cerrado | agente, supervisor, solicitante, sistema | `sistema`: cierre automático tras `soporte.cierre_automatico_dias_habiles` (5) sin respuesta [D-7] |
| `reabrir` | resuelto | en_curso | solicitante (dentro de 7 días corridos desde `resuelto_en`), agente, supervisor | motivo |
| `reabrir_cerrado` | cerrado | en_curso | supervisor | motivo; el solicitante abre un ticket nuevo que referencia al anterior |
| `descartar` | nuevo | cerrado | supervisor | motivo ∈ `duplicado,spam,fuera_de_alcance` |

Reglas de borde:
- Asignar y cambiar prioridad solo en estados activos (MVP `:17-18`).
- No se agrega ni se edita tiempo en `cerrado` (MVP `:21-22`); en `resuelto` sí, para registrar el trabajo final.
- `MensajeDelSolicitante` en `resuelto` no reabre: el portal ofrece «Reabrir» explícito; el mensaje queda y avisa al
  agente.
- Ningún vencimiento es transición: el incumplimiento de SLA es una marca, no un estado (PC §3.8: la v1 de la máquina
  no tiene plazos).

### 4.6 Reglas exactas de SLA

**Calendario.** El de la política aplicada (la del contrato del ticket para su prioridad; si no hay, la general del
tenant). Zona `America/Santiago`. Un minuto es hábil si cae en un tramo del `horario` de su día de semana **en hora
local** y la fecha local no está en `sop_feriados`. Con `continuo = true`, todo minuto es hábil.

**Funciones** (`MinutosHabiles`, pura, sin base de datos; recibe el calendario ya cargado):
- `entre(CarbonImmutable $a, CarbonImmutable $b): int` — minutos hábiles en `[a, b)`.
- `sumar(CarbonImmutable $desde, int $minutos): CarbonImmutable` — instante en que se completan.
- Se itera por día local, intersectando el día con los tramos del horario; los instantes se convierten a hora local
  con la base de zonas de PHP. Cambio de hora: un día de 23 o 25 h se trata por intervalos reales, no por «día × 24».
  Los tests de cambio de hora toman las fechas de transición de la propia base de zonas (`DateTimeZone::getTransitions`),
  no fechas escritas a mano.

**Relojes.**
- *Respuesta*: tramo abierto al crear. Se cierra con el primer mensaje público de un agente (`ResponderAlCliente`,
  `RegistrarRespuestaPorOtroCanal` o el mensaje de `pedir_informacion`/`resolver`). Una nota interna **no** lo cierra
  (MVP, test `domain.test.mjs:4`). No se pausa.
- *Resolución*: corre en `nuevo` y `en_curso`. Se **pausa** en `esperando_cliente`; se **detiene** en `resuelto` y
  `cerrado`. Al reabrir se abre un tramo nuevo y **se conserva lo consumido** (corrige el MVP, que dejaba los plazos
  originales, §2.4) [D-8].
- Consumido = Σ `entre(inicio, fin)` de los tramos cerrados + el tramo abierto hasta `now()`.
- `vence_en` = `sumar(now(), objetivo − consumido)` con el reloj corriendo; `null` con el reloj detenido.
- Incumplido = consumido > objetivo. La marca se fija al detectarlo y no se borra aunque cambie la prioridad.

**Cambio de prioridad.** Copia los objetivos de la política de la nueva prioridad; lo consumido no cambia; queda en el
historial el antes y el después. El MVP conservaba los plazos (`:18`); aquí se recalcula porque una baja de prioridad
legítima no debe dejar el ticket vencido para siempre, y una subida debe apretar el plazo [D-9]. Si la prioridad baja
después de un incumplimiento, la marca de incumplido se mantiene.

**Valores por omisión de la política general** [D-3]: las cifras del MVP (Baja 24/120, Normal 8/48, Alta 4/24,
Urgente 1/8 horas) pasan a **horas hábiles**, en el calendario hábil, salvo `urgente`, que usa un calendario
`continuo`. Son editables por el supervisor.

**Barrido.** `soporte:sla`, programado cada 5 minutos (`ShouldQueue` por lotes de 500 tickets activos, `withoutOverlapping`):
recalcula `vence_en`, fija las marcas de incumplido y emite avisos al 80 % y al 100 % del objetivo, una sola vez por
ticket, reloj y umbral (idempotencia por `com_solicitudes` con clave `sla:{ticket}:{reloj}:{umbral}`).

### 4.7 Reglas exactas de la bolsa de horas

- **Período** = mes calendario local (`YYYY-MM` en `America/Santiago`). Se abre al primer registro facturable del
  mes o por el comando `soporte:periodos` el día 1, copiando `minutos_incluidos_mes` del contrato.
- **Consumo** del período = Σ `minutos` de `sop_registros_tiempo` con `periodo_id` = el período, `facturable = true` y
  `anulado_en is null` (incluye ajustes con signo). Mismo criterio que el MVP (`:9`), con la anulación como exclusión
  explícita.
- **Disponible** = `minutos_incluidos + minutos_arrastrados − consumo`; **extra** = `max(0, consumo − incluidos −
  arrastrados)`.
- **Monto extra** = `extra × tarifa_hora_extra / 60` redondeado mitad hacia arriba en enteros (equivale a
  `Math.round` del MVP para positivos). Se calcula con aritmética entera, no flotantes.
- **Sobreconsumo**: permitido (como el MVP). Avisos al 80 % y al 100 % a supervisores y a los contactos con
  `puede_ver_consumo`. No bloquea el registro [D-10].
- **Fecha del registro**: entre la creación del ticket y hoy (MVP `:21`) **y** su período debe estar abierto. Si el
  período ya cerró, el agente no puede registrar con esa fecha: un supervisor crea un `ajuste` en el período abierto
  con `ajusta_a_id` y motivo.
- **Facturable con contrato**: la fecha debe caer en la vigencia del contrato (MVP `:21`); sin contrato, el registro
  queda sin `periodo_id` y no consume bolsa.
- **Tope diario**: Σ minutos no anulados del agente en la fecha + nuevo ≤ 1440 (MVP `:21`).
- **Anulación**: solo con período abierto (o sin período), motivo obligatorio, ticket no cerrado (MVP `:22`). El
  agente anula sus propios registros; el supervisor, cualquiera. Queda `anulado_en/por/motivo` y una línea en
  `activity_log` sin PII. En período cerrado no se anula: se ajusta.
- **Cierre**: `soporte:periodos` cierra el período el día hábil `soporte.cierre_bolsa_dias_habiles` (3) del mes
  siguiente [D-11]; el supervisor puede cerrarlo antes. Al cerrar se fijan `consumido_min`, `extra_min` y
  `monto_extra`, y se publica `soporte.periodo_cerrado` en `com_outbox` (`{contrato_id, periodo, extra_min,
  monto_extra:{cantidad,unidad:"clp"}}`, sin PII) para que R1/R2 decidan si cobran.
- **Arrastre** (`arrastre = true`): el saldo no usado de un período cerrado pasa al siguiente como
  `minutos_arrastrados`, solo un mes, nunca acumulado [D-4].
- **Mes parcial**: sin prorrateo; el contrato que parte el día 20 trae la bolsa completa de ese mes (como el MVP).
  Queda como parámetro `soporte.prorrateo` = `false`.

### 4.8 Panel privado (Filament + Livewire `->spa()`, tras VPN, guard de staff, MFA)
- Recursos: Tickets (lista con filtros por estado, prioridad, agente, cliente, SLA en riesgo; búsqueda por número y
  por cliente con la búsqueda exacta de `clientes`), Contratos (con su tabla de períodos y consumo), Políticas SLA,
  Calendarios y feriados, Categorías, Agentes, Procedimientos.
- Ficha del ticket: encabezado con estado, prioridad, agente y dos indicadores de SLA con texto («Respuesta: vence en
  2 h hábiles», «Resolución: pausado») y no solo color. Pestañas: **Conversación** (mensajes públicos), **Notas
  internas**, **Tiempo**, **Historial**. Las notas internas viven en otra pestaña y otro formulario, con el rótulo
  «Nota interna: el cliente no la ve» y un fondo distinto; el botón dice «Guardar nota interna», el de la conversación
  «Enviar al cliente». No hay un selector de tipo que se pueda equivocar [D-5].
- Acciones de estado con `StateMachineActions::for(Ticket::class, …)` (`hefesto-php`, PC §2) [V existe].
- Todo recurso y página se registra en Shield (`CLAUDE.md` del scaffold: un Resource sin Policy permite todo) [V].
- Widgets de tablero (con `HasWidgetShield`): tickets por estado, en riesgo de SLA, consumo de bolsas del mes.

### 4.9 Portal del cliente (Inertia + React + TS) — **parada con César antes de integrar**
Rutas bajo `/soporte` (prefijo configurable), con el guard de cliente de U7, solo si el derecho y
`soporte.portal.habilitado` están encendidos.

1. **Mis tickets**: lista paginada de 20 con número, título, estado y última actividad. Filtro abiertos/cerrados.
2. **Nuevo ticket**: título, descripción, categoría (si hay), adjuntos. La prioridad la propone el cliente entre baja,
   normal y alta; `urgente` solo la pone un agente [D-12]. Aviso visible antes de enviar: «No escribas contraseñas
   ni datos de tarjetas».
3. **Ticket**: conversación pública en orden, adjuntos descargables, estado y, si aplica, «Reabrir» o «Confirmar
   cierre».
4. **Consumo de la bolsa**: período actual y los 12 anteriores con incluidos, consumido, disponible y extra en minutos
   y horas; detalle de registros facturables con fecha, minutos y descripción. Solo si `ver_consumo_portal` del
   contrato y `puede_ver_consumo` del contacto (o si el solicitante es el cliente persona).
5. **Procedimientos públicos**: artículos con `visibilidad = clientes`.

- Props siempre como Data classes (`spatie/laravel-data`) con tipos TS generados por `typescript-transformer`, nunca
  a mano: `TicketResumenPortalData`, `TicketPortalData`, `MensajePortalData`, `AdjuntoPortalData`,
  `ConsumoBolsaPortalData`, `RegistroTiempoPortalData`, `ArticuloPortalData`. Ninguno tiene campo para notas internas,
  `agente_id`, `user_id`, `cliente_id` de otro, ni la descripción de tiempos anulados. El agente aparece con
  `nombre_visible`. [SV: que `spatie/laravel-data` y `typescript-transformer` estén en el preset `inertia-react`;
  no figuran en `composer.json` de `origin/develop`.]
- Kit UI: `hefesto/laravel-ui` en `origin/develop` no tiene componentes React (verificado por la spec de reservas
  §4.8); el preset `inertia-react` trae `Boton, Campo, Marco, Modal, Tabla, SelectorDeTema` (insumo de reservas). Lo
  que falte se pide al kit, no se inventa en el módulo. Diseño en Claude Code Design con parada ante César (sin v0).
- Sin tiempo real en v1: la página del ticket se recarga con `router.reload` al volver el foco a la pestaña y con un
  botón «Actualizar» [D-13].
- **Bloqueado hasta U7** (guard de cliente, `Customer`, `ResolvesTenant`).

---

## 5. Contratos con piezas comunes y transversales

### 5.1 `comun` (PC §5) — bloquea F1
- `ResolutorDeTenant::tenantActual()`, `PerteneceATenant`, `TenantScope` (falla cerrado), `TenantNoResuelto`.
- `Dinero` (`cuota_mensual`, `tarifa_hora_extra`, `monto_extra`) y JSON `{cantidad, unidad:"clp"}`.
- Historial `com_transiciones` vía `StateTransitioned` ampliado con `morph` y actor (cambio en `hefesto/php`).
- Reloj: `now()` en `America/Santiago`; tests con `travelTo`.
- Idempotencia `com_solicitudes` (avisos de SLA, creación de ticket desde el portal con `clave_idempotencia` del
  formulario para evitar dobles envíos).
- Outbox `com_outbox`: `soporte.ticket_creado`, `soporte.ticket_resuelto`, `soporte.sla_en_riesgo`,
  `soporte.sla_incumplido`, `soporte.periodo_cerrado`. Solo ulids, números, fechas, minutos y montos; nunca títulos ni
  cuerpos.
- ARCOP compuesto: `BuscaTitularesCompuesto` + fuentes de titulares de `clientes`.

### 5.2 `clientes` (PC §6) — bloquea F1
- `Cliente` (`persona|empresa`, `rut` nullable, PII con `CifradoCast` + hashes) y `Contacto` (empresa → personas,
  cifrado salvo `cargo`). Un ticket siempre tiene `cliente_id`; si el cliente es empresa, `contacto_id` dice quién lo
  pidió.
- Búsqueda exacta por RUT, correo o teléfono (PC §10, D3).
- `Cliente.customer_id` (enlace a la cuenta U7) cubre a la persona natural. Para el contacto de una empresa hace falta
  el pedido PCS-3.
- `PropagaSupresion` (PC Anexo B P5): soporte registra la suya.

### 5.3 `importador` (PC §7) — bloquea F5
Soporte registra `MapeadorSoporteV1` para `format = 'hefesto-soporte'`, `schemaVersion = 1` (§10.1).

### 5.4 Transversales

| Pieza | Estado hoy | Lo que soporte usa | Si no existe |
|---|---|---|---|
| **U7** cuenta de cliente | solo spec [V] | guard de cliente, `Customer`, `ResolvesTenant` (`fijo` en isla), `ExportCustomerData`, `CloseCustomerAccount`; MFA opcional, throttle y verificación de correo de U7 | **bloquea F4** (portal) |
| **U1** notificaciones in-app | solo spec [V] | `CatalogoDeTipos` en `config/notificaciones.php`, `SystemNotification::tipo()`, `Canal::Correo`/`Canal::EnApp`, `Destinatario::de($persona)`, preferencias por tipo y canal | F1–F3 salen sin avisos in-app; el correo transaccional mínimo va igual con `SystemNotification` |
| **U2** equipo e invitaciones | solo spec [V] | roles de staff (agente, supervisor) con etiquetas; en F7, roles del tenant para agentes de pyme | F1 usa roles Shield sembrados por el módulo |
| **Derechos** (plataforma unificada) | spec | `modulo.soporte` | se enciende por `soporte.habilitado` |
| **R1/R2** | solo spec | consumen `soporte.periodo_cerrado` | nadie cobra; el informe mensual lo dice |

Tipos de aviso que soporte suma al catálogo U1:

| Tipo | Para | Canales | Por omisión | Crítica |
|---|---|---|---|---|
| `soporte.ticket_nuevo` | agentes | bandeja, correo | bandeja | no |
| `soporte.ticket_asignado` | agente | bandeja, correo | los dos | no |
| `soporte.respuesta_cliente` | agente asignado | bandeja, correo | bandeja | no |
| `soporte.sla_en_riesgo` / `soporte.sla_incumplido` | agente asignado y supervisores | bandeja, correo | los dos | no |
| `soporte.bolsa_umbral` | supervisores y contactos con consumo | bandeja, correo | correo | no |
| `soporte.respuesta_agente` | solicitante | correo, bandeja | correo | no |
| `soporte.ticket_resuelto` | solicitante | correo, bandeja | correo | no |

**Los correos al cliente no llevan el cuerpo del mensaje** [D-14]: dicen «Hay una respuesta en tu ticket TK-123» con
un enlace al portal. Así ninguna nota interna ni credencial pegada viaja por correo, y el proveedor de correo no
recibe el contenido. [SV: que U1 acepte un `Customer` de U7 como notificable; U1 define `Destinatario` como persona +
tenant.]

### 5.5 Entrada de tickets por correo: **no entra en la primera entrega** [D-15]
Razones: el núcleo no tiene hoy recepción de correo [V: no hay nada en `app/` ni `config/` de `origin/develop`]; los
servicios de correo de la categoría B (Mailu, rspamd) son de otra spec; y los tres riesgos piden diseño propio.

Diseño para F6, para no volver a preguntar:
- **Suplantación**: solo se acepta correo cuyo remitente coincide (por hash) con un `Contacto` o `Cliente` que tiene
  cuenta U7 verificada **y** cuyo mensaje pasó DMARC alineado (resultado leído de la cabecera `Authentication-Results`
  que agrega el propio servidor receptor, nunca la del remitente). Si falla, el correo no crea nada: se responde una
  vez al remitente con «abre tu ticket en el portal» y se descarta.
- **Respuestas a un ticket**: la dirección de respuesta lleva un token HMAC por (ticket, contacto)
  (`soporte+<token>@dominio`). Sin token válido, no se adjunta a un ticket existente.
- **Bucles**: se ignoran mensajes con `Auto-Submitted` distinto de `no`, `Precedence: bulk|list|junk`,
  `X-Autoreply`, `List-Id`, remitentes `MAILER-DAEMON`/`noreply`; tope de 10 mensajes por remitente por hora; los
  correos que envía la mesa llevan `Auto-Submitted: auto-generated`.
- **Adjuntos**: mismo canal que el portal (§7.4), con el mismo tope y escaneo; el cuerpo HTML se convierte a texto
  plano y se descarta el HTML original.
- Mecanismo de recepción (IMAP o webhook del servidor de correo): **[SV]**, lo fija F6.

### 5.6 Pedidos a piezas comunes (lo que PC no ofrece hoy)

| # | Pieza | Pedido | Por qué | Si PC no lo acepta |
|---|---|---|---|---|
| PCS-1 | `comun` | `CalendarioHabil`: horario semanal, feriados por tenant y `MinutosHabiles::entre/sumar` con cambio de hora | El SLA lo necesita; agenda (jornadas) y taller (plazos de garantía) lo pueden reutilizar | soporte lo implementa en `Hefesto\Modulos\Soporte\Calendario` con las tablas `sop_calendarios`/`sop_feriados` y se promueve después |
| PCS-2 | `comun` | Secuencia correlativa por tenant y tipo **fuera** de `documentos` (`Secuencia::siguiente(tipo)` con `lockForUpdate`, fijar `siguiente` al importar) | PC la tiene solo en `doc_secuencias`, atada a `Documento`; un ticket no es documento (§3 C) | soporte depende de `documentos` solo por `doc_secuencias` |
| PCS-3 | `clientes` | `Contacto.customer_id` nullable (cuenta U7 de un contacto de empresa) y un resolutor `SolicitanteDelPortal` (`Customer` → `Cliente` o `Contacto`) | El portal B2B necesita saber a qué empresa pertenece quien entra | bloquea F4 para clientes empresa |
| PCS-4 | `comun`/`clientes` | `AportaDatosDelTitular` y `EvaluaSupresion` registrables por módulo (mismo pedido P-3 de reservas) | exportación y veto de soporte (§8) | soporte no puede responder ARCOP completo |
| PCS-5 | `comun` | `AlmacenDeAdjuntos`: disco privado, detección de MIME por contenido, sha256, descarga por ruta autorizada con URL firmada corta, gancho `EscanerDeAdjuntos` (implementación nula = `sin_escanear`) y cifrado en reposo opcional | taller (fotos), mantenciones e inventario de evidencias también suben archivos | soporte lo implementa en su namespace |
| PCS-6 | `documentos` | Impreso PDF **sin** `Documento` (`Impreso::pdf(vista, datos)` con marca del tenant y leyenda), para el informe de atención y el informe mensual de bolsa | PC §8.2 ata el PDF a `emitir()` de un `Documento` | soporte usa dompdf directo con su propia vista (paquete ya en `composer.json:17` [V]) |

---

## 6. Permisos, roles y tenant

### 6.1 Tenant
- Isla de Hefesto = un tenant (`TenantFijo`, PC §5). Los clientes de Hefesto son filas `cli_clientes` de ese tenant;
  sus contactos entran al portal con el guard de cliente de U7 en modo `fijo`.
- El modo `membresia` de U7 (una persona en varios tenants) no cambia nada en soporte: el tenant sale de la sesión
  que arma U7, nunca de la petición.
- Toda consulta del portal se filtra por `tenant_id` (scope global) **y** por el alcance del solicitante (§6.3).

### 6.2 Roles

| Rol | Guard / frente | Puede |
|---|---|---|
| `soporte_agente` | staff, Filament | ver los tickets del tenant (`soporte.visibilidad_agente` = `todos` por omisión, o `asignados`) [D-16]; responder; notas internas; tomar, pedir información, resolver; registrar tiempo propio; anular su tiempo en período abierto; adjuntar; leer procedimientos |
| `soporte_supervisor` | staff, Filament | todo lo del agente + asignar, cambiar prioridad, descartar, reabrir cerrado, anular cualquier tiempo, ajustes de bolsa, cerrar período, contratos, políticas, calendarios, categorías, agentes, publicar procedimientos, redactar contenido, informes |
| `solicitante` (cliente persona) | cliente U7, Inertia | crear y ver **sus** tickets, responder, adjuntar, reabrir resuelto (7 días), confirmar cierre, ver consumo de su contrato si `ver_consumo_portal` |
| `solicitante` (contacto de empresa) | cliente U7, Inertia | lo mismo sobre los tickets que **él** abrió; con `puede_ver_todos`, todos los de su empresa; con `puede_ver_consumo`, el consumo de su empresa |
| `sistema` | comandos | `cerrar` automático, marcas de SLA, cierre de período |

Permisos Shield con el separador vigente del scaffold (`CLAUDE.md`: no tocar `permissions.separator` ni `case`);
los nombres exactos los genera Shield y el plan los verifica con `FilamentShield::getPages()` y las policies.

### 6.3 Alcance del solicitante
`AlcanceDelSolicitante::para(Actor)` devuelve un query scope: `cliente_id = actor.cliente_id` y, si no
`puede_ver_todos`, `contacto_id = actor.contacto_id`. Todas las Policies del portal y todas las consultas del portal
pasan por él. Un ticket fuera del alcance responde **404**, no 403, para no confirmar que existe.

---

## 7. Seguridad

### 7.1 IDOR entre clientes
- Ids ULID (no enumerables) y número `TK-n` solo como texto: el portal busca por ULID, nunca por número.
- Tickets, mensajes, adjuntos, registros de tiempo y períodos se cargan **siempre** a través del ticket o contrato ya
  filtrado por el alcance (§6.3). Un adjunto se resuelve por `(ticket_id del alcance, adjunto_id)`, nunca solo por
  `adjunto_id`.
- El consumo se resuelve por el contrato del `cliente_id` del actor; el `contrato_id` de la URL se ignora si no
  pertenece al actor (404).
- Prueba obligatoria: dos clientes del mismo tenant y uno de otro tenant; cada ruta del portal se recorre con el
  ULID ajeno y debe dar 404 (ver §11).

### 7.2 Notas internas: cómo se garantiza que nunca salen
1. **Tabla separada** (`sop_notas_internas`): ninguna consulta de mensajes las trae por accidente.
2. **Data classes del portal sin campo** para ellas: aunque un controlador cargue la relación, no hay dónde
   serializarla.
3. **Test de arquitectura** (Pest `arch()`): nada bajo `Hefesto\Modulos\Soporte\Portal\`, `…\Data\Portal\`,
   `…\Notificaciones\Cliente\` ni las vistas PDF para el cliente usa `NotaInterna` ni la relación `notasInternas`.
4. **El modelo `Ticket` no expone `notasInternas` en `toArray`/`toJson`** (`$hidden` + la relación no se carga por
   omisión); el test lo verifica serializando un ticket con notas cargadas.
5. **Correo sin cuerpo** (§5.4) y PDF del cliente con vista propia sin acceso a notas (como `page.tsx:9`).
6. **Prueba canario** (§11, F1 y F4): se crea una nota interna con un texto único y se buscan sus bytes en **todas**
   las respuestas al cliente: cada ruta del portal (HTML e Inertia JSON con `X-Inertia`), cada correo y notificación
   generados en el flujo (con `Notification::fake`/`Mail::fake` renderizando el contenido), el PDF del informe de
   atención, la exportación ARCOP automática del titular y `com_outbox`. Debe fallar si aparece en cualquiera. Se
   verifica que el test falla al introducir a propósito la nota en `TicketPortalData` (revertir después).

### 7.3 XSS en los mensajes
- Cuerpos, títulos, descripciones y procedimientos son **texto plano** en v1. Se muestran escapados (Blade `{{ }}`,
  React con texto, nunca `dangerouslySetInnerHTML` ni `{!! !!}`), con `white-space: pre-wrap`. Los enlaces no se
  convierten en anclas en v1 [D-17].
- Un test de arquitectura prohíbe `dangerouslySetInnerHTML` en `resources/js/**/soporte/**` y `{!!` en las vistas del
  módulo.
- El scaffold ya trae `spatie/laravel-csp` (`composer.json:30`) [V]; el portal usa su política con nonce.
- Si en el futuro se quiere Markdown, va con un sanitizador por lista permitida; hoy no hay ninguno instalado
  (no figura en `composer.json`) [V].

### 7.4 Adjuntos
- Tipos permitidos por **MIME detectado** (no por extensión ni por la cabecera del navegador): `application/pdf`,
  `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `text/csv`. Fuera: ZIP y comprimidos, ejecutables, HTML, SVG,
  documentos de Office con macros [D-18].
- Tope: 10 MB por archivo, 5 por mensaje, 50 MB por ticket.
- Almacenamiento en disco privado (`soporte/{tenant}/{ulid}`), nunca bajo `public/`. Nombre original cifrado en base;
  el nombre en disco es el ULID.
- Descarga: ruta autorizada por Policy (alcance §6.3 o permiso de staff) que entrega una URL firmada de 5 minutos;
  la ruta firmada **vuelve a comprobar** la Policy. Respuesta con `Content-Disposition: attachment`,
  `X-Content-Type-Options: nosniff` y el `Content-Type` detectado. Sin vista previa en línea en v1.
- **Antivirus: sin verificar / no existe.** No hay ClamAV ni otro escáner en `app/`, `config/` ni `packages/` de
  `origin/develop` [V]. Se define el gancho `EscanerDeAdjuntos` (PCS-5); sin escáner configurado, todo adjunto queda
  `sin_escanear` y el panel lo muestra con el texto «Archivo no analizado por antivirus». Un `infectado` no se puede
  descargar.
- sha256 guardado al subir y verificado al servir.

### 7.5 Throttle
- Portal (por `Customer` y por IP hasheada): crear ticket 10/hora; mensajes 30 cada 10 min; adjuntos 20/hora;
  reabrir 5/hora. Respuesta 429 con mensaje en texto.
- Panel: el del scaffold (sesión acotada, MFA).
- Login, verificación y recuperación: los de U7.

### 7.6 Credenciales y datos sensibles pegados
- `DetectorDeSecretos` (clase pura del módulo, promovible a `comun`) revisa título, descripción, mensajes y notas al
  guardar: bloques de clave privada, cadenas con forma de token de API conocidas, pares «contraseña/clave/password:
  valor», cadenas de conexión con usuario y clave, y números de tarjeta que pasan Luhn.
- Portal: si detecta algo, **no envía** y muestra «Parece que incluiste una contraseña o un dato de tarjeta. Quítalo;
  si el agente lo necesita, te lo pedirá por un canal seguro». Una casilla «No es un secreto, enviar igual» permite
  seguir salvo con tarjetas, que siempre se bloquean [D-19].
- Panel: advierte igual y deja seguir; el supervisor tiene `RedactarContenido`, que reemplaza el cuerpo por
  «[contenido redactado]» y guarda quién, cuándo y por qué (sin el contenido original).
- Nunca se registran cuerpos en logs: el handler de excepciones del módulo no incluye atributos del modelo; un test
  provoca un error en `ResponderAlCliente` y busca el canario en `storage/logs`.

### 7.7 Otros vectores
- **SSRF**: el módulo no hace peticiones salientes en v1 (no hay vista previa de enlaces ni webhooks).
- **CSRF**: rutas web del portal con el middleware estándar; formularios Inertia con el token de Laravel.
- **Asignación masiva**: las Actions reciben DTOs validados, no `$request->all()`.
- **Mensajes de error**: el portal muestra mensajes de dominio en español; nunca `e.getMessage()` de excepciones
  inesperadas (corrige `route.ts`, §2.7-5).

---

## 8. Ley 21.719

### 8.1 Roles de responsable y encargado
- **Hefesto es responsable** de los datos de sus clientes y contactos (identificación, contacto, contrato, historial
  de atención) y de los datos de sus agentes.
- **Hefesto es encargado** del contenido que un cliente empresa sube sobre **terceros** (sus propios clientes o
  trabajadores) al describir un problema: lo trata por cuenta de la pyme. Requiere una cláusula de encargo en el
  contrato de soporte (finalidad única, confidencialidad, devolución o borrado al terminar, subencargados). Texto
  legal: **sin redactar; requiere abogado** (riesgo R-4).
- Cuando una pyme use el módulo en su propia isla (F7), la pyme es responsable y Hefesto encargado (hospedaje y
  operación).

### 8.2 Base de licitud por dato

| Dato | Titular | Base | Minimización |
|---|---|---|---|
| Nombre, RUT, correo, teléfono del cliente/contacto | cliente, contacto | ejecución del contrato de soporte | lo de `clientes`; soporte no agrega campos de identidad |
| Título, descripción, mensajes, adjuntos | solicitante y terceros mencionados | ejecución del contrato (Hefesto responsable) / encargo (terceros) | aviso anti-secretos, detector, redacción, conservación acotada |
| Notas internas | terceros mencionados | interés legítimo en prestar el servicio | mismas reglas; nunca salen |
| Registros de tiempo | agente | relación contractual con el agente | solo `agente_id`, fecha, minutos, descripción del trabajo |
| Métricas de SLA | — | interés legítimo | agregadas, sin contenido |
| Avisos por correo | solicitante | ejecución del contrato | sin cuerpo (D-14) |

### 8.3 Cifrado
`CifradoCast` en: `titulo`, `descripcion`, `resolucion`, `verificacion`, cuerpos de mensajes y notas, motivos de
anulación y redacción, descripción de registros de tiempo, `notas` de contratos, `nombre_original` de adjuntos. En
claro solo lo necesario para filtrar y medir: estados, prioridades, fechas, minutos, montos, ids. El contenido de
los adjuntos queda en disco privado **sin cifrado de aplicación en v1** (R-2).

### 8.4 Registro de actividades de tratamiento
El módulo agrega la actividad «Mesa de ayuda y bolsa de horas» al registro que produce `privacidad:rat` (PC §2):
finalidad, categorías de titulares y datos de §8.2, destinatarios (ninguno externo en v1; proveedor de correo solo
con avisos sin contenido), plazos de §8.6 y medidas de §7.

### 8.5 Exportación y supresión
- **Exportación** (`AportaDatosDelTitular`, PCS-4): por titular, sus tickets con título, descripción, mensajes
  públicos, nombres de adjuntos y consumo si es el titular del contrato. **Las notas internas no van en la
  exportación automática**; si mencionan al titular, el supervisor las revisa y decide su entrega dentro del plazo
  legal (R-5).
- **Veto de supresión** (`EvaluaSupresion`): con tickets activos o contrato vigente, la supresión se rechaza con
  motivo («tiene tickets abiertos» / «tiene un contrato vigente»).
- **Supresión** (`PropagaSupresion`): los mensajes del titular pasan a «[suprimido por solicitud del titular]»; sus
  adjuntos se borran del disco; los títulos y descripciones de sus tickets se reemplazan por seudónimo; los
  registros de tiempo y los períodos **se conservan** (minutos y montos, sin datos del titular) porque respaldan
  cobros; las descripciones de tiempo se seudonimizan.

### 8.6 Conservación
Comando `soporte:conservacion` (diario) [D-20]:
- Adjuntos: se borran 12 meses después del cierre del ticket.
- Cuerpos de mensajes, notas, títulos y descripciones: se purgan 24 meses después del cierre; quedan número,
  fechas, estados, prioridad, métricas de SLA y tiempos.
- Registros de tiempo y períodos: se conservan mientras lo exija la conservación tributaria del cobro asociado (se
  alinea con PC §11-D2; hoy sin plazo).
- Los plazos son `config` por tenant y figuran en el registro de tratamiento.

---

## 9. Accesibilidad (WCAG 2.2 AA) y rendimiento

### 9.1 Portal
- Formularios con `<label>` visible, errores en texto junto al campo y resumen enlazado arriba; el foco va al primer
  error tras enviar.
- Conversación como lista ordenada con encabezado por mensaje (autor y `<time datetime>`); quién habla se dice en
  texto («Tú», «Agente: …»), no solo con color o alineación.
- Estado y prioridad con texto e ícono, nunca solo color; contraste 4.5:1 en texto y 3:1 en controles, en claro y
  oscuro.
- Al enviar un mensaje: región `aria-live="polite"` que anuncia «Mensaje enviado» y foco de vuelta al campo.
- Adjuntar archivos: botón con teclado (sin depender de arrastrar), lista de archivos elegidos con botón «Quitar»
  por archivo.
- Área táctil ≥ 24×24 (botones principales 44×44); foco visible no tapado por la cabecera fija; `Esc` cierra el modal
  de confirmación, que atrapa el foco; `prefers-reduced-motion` respetado.
- Barra de consumo: número y porcentaje en texto además de la barra.

### 9.2 Panel
- Pestañas de la ficha con rol de pestañas accesible de Filament; la de notas internas tiene su rótulo en texto.
- Indicadores de SLA con texto. Tablas con encabezados.

### 9.3 Rendimiento
- Portal: LCP < 2,5 s, INP < 200 ms (apuntar a 150), CLS < 0,1. Listas paginadas (20); conversación paginada de a 50
  mensajes; división de código por página Inertia; sin bibliotecas de editor enriquecido; avatares sin imágenes.
- Consultas con carga anticipada (`with`) y sin N+1 en listas (test con `preventLazyLoading`).
- El consumo del período abierto se calcula con una sola agregación indexada (`periodo_id, facturable`); los
  cerrados se leen de las columnas fijadas.
- `soporte:sla` por lotes y en cola (`ShouldQueue`); el reparto de colas con Redis/Horizon es el del scaffold.
  [SV: `laravel/horizon` no figura en `composer.json` de `origin/develop`; el plan revisa qué driver de cola usa la
  isla.]

---

## 10. Importación y semilla

### 10.1 Importación desde el estado JSON del MVP (`MapeadorSoporteV1`)
Entrada: los adaptadores de PC §7 (`FilaSupabase`, `ArchivoDeRespaldo`; este último acepta `payload.state ?? payload`
como `lib/transfer.ts:2`). Validaciones previas: las de `validateTransfer` (`transfer.ts:2`) más las del normalizador
de PC.

| Origen | Destino | Regla |
|---|---|---|
| `settings.name/email/phone` | ajustes del emisor del tenant | sin PII de personas |
| `settings.sla` | `sop_politicas_sla` generales | **calendario continuo**, horas × 60, para no cambiar los plazos de lo importado [D-21] |
| `customers` | `cli_clientes` `tipo=empresa` + `cli_contactos` si hay `contact` | por el mapeador de clientes de PC; `notes` → notas cifradas |
| `agents` | `sop_agentes` con `user_id` null | el supervisor vincula cada uno a una cuenta de staff después; sin vínculo no pueden operar |
| `contracts` | `sop_contratos` (`arrastre=false`) | montos a `Dinero` |
| `tickets` | `sop_tickets` (`numero = 'TK-' + id`, `canal = importado`) | estados por nombre (`Nuevo` → `nuevo`…); `responseDue/resolutionDue` → objetivos en minutos continuos desde `createdAt`; consumido reconstruido como reloj continuo hasta `firstResponseAt`/`resolvedAt`/ahora |
| `messages` `Nota interna` | `sop_notas_internas` | |
| `messages` `Respuesta entregada` | `sop_mensajes` `autor_tipo=agente`, `canal=otro`, `referencia` | |
| `messages` `Mensaje del cliente` | `sop_mensajes` `autor_tipo=solicitante`, `canal=otro` | |
| `timeEntries` | `sop_registros_tiempo` | `voided` → `anulado_en` con `minutos = originalMinutes` (se recupera el valor que el MVP borró) y `motivo_anulacion = voidReason` |
| `history` | `com_transiciones` `actor_rol='importado'` | el `actor` (puede ser un correo) **no** se copia: queda `importado` |
| `articles` | `sop_articulos` `visibilidad=interno` | |
| `audit` | `activity_log` `log_name='importado'` | solo `action` y `date`; `detail` y `actor` se descartan (PII, §2.7-3) |

- Períodos: se crea uno por (contrato, mes con registros facturables); todos `cerrado` salvo el mes en curso.
- Secuencia de tickets: `siguiente = max(id) + 1` (PCS-2).
- Cuadratura: por contrato y mes, Σ minutos facturables no anulados antes = después, y Σ minutos originales de
  anulados antes = después. Si no cuadra, la corrida se rechaza (PC §7).
- Idempotencia por `imp_origenes`: una segunda corrida crea 0 filas.

### 10.2 Semilla demo ficticia
- Generada con Faker `es_CL` y una semilla fija: 3 clientes empresa con nombres de fantasía inventados, 1 cliente
  persona, contactos con correos `@example.test` y teléfonos de rango ficticio; 3 agentes ficticios; 2 contratos; 12
  tickets repartidos en todos los estados, con SLA en tiempo, en riesgo e incumplido; una nota interna con un
  **canario** que la prueba de §7.2 busca; registros de tiempo con un anulado y un ajuste; un período cerrado.
- Feriados de la semilla: cargados desde un archivo del módulo (`resources/semillas/feriados-cl-<año>.json`) que una
  persona revisa contra la fuente oficial antes de cada año. **La lista de feriados no se escribe de memoria** [SV:
  fuente oficial y forma de mantenerla, R-3].
- No se reutiliza la semilla del MVP (§2.7-7).

---

## 11. Fases de entrega

Cada fase: plan sellado → TDD → PHPStan nivel 8 → Pest (Postgres y MariaDB) → revisión. Las pruebas citadas son de
aceptación y van en el plan con su código.

**F0. Pedidos (sin código en soporte).** PCS-1…PCS-6 respondidos por la sesión de piezas comunes, con decisión
«acepta» o «soporte lo hace».
*Aceptación:* tabla de §5.6 con estado por pedido en la spec de PC.

**F1. Tickets en el panel.** Migraciones, modelos, máquina, Actions y Policies, recursos Filament (tickets,
categorías, agentes, procedimientos internos), mensajes públicos y notas internas, asignación, prioridad, historial.
Bloqueado por `comun` y `clientes`.
Pruebas:
- máquina: cada transición permitida de §4.5 pasa y cada una no permitida falla (incluye las del MVP `:19`);
- `tomar` sin agente falla; `pedir_informacion` sin mensaje falla; `resolver` sin resolución o verificación falla;
- desactivar un agente con tickets activos falla (MVP `:14`);
- nota interna no cuenta como primera respuesta (MVP `domain.test.mjs:4`);
- serializar un ticket con notas cargadas no incluye notas; test de arquitectura de §7.2-3 y §7.3;
- tenant: ticket de otro tenant da 404; consulta sin tenant da 0 filas;
- sin PII en `activity_log` ni en `com_transiciones` (busca nombre, correo y título de la semilla).

**F2. SLA hábil.** Calendarios, feriados, políticas, tramos, `soporte:sla`, avisos.
Pruebas:
- ticket creado viernes 17:30 con 1 h hábil vence lunes 09:30; con un feriado el lunes, martes 09:30;
- creado sábado: el reloj parte el lunes 09:00;
- `continuo`: 1 h después exacta;
- `esperando_cliente` pausa resolución y no la respuesta (que ya se detuvo); al volver a `en_curso` continúa;
- reabrir conserva lo consumido (no los plazos absolutos);
- subir prioridad acorta `vence_en`; bajarla no borra un incumplido;
- días de cambio de hora (fechas sacadas de `getTransitions`): consumo correcto;
- aviso del 80 % se emite una sola vez aunque el comando corra dos veces;
- resolución < respuesta en una política falla (MVP `:26`).

**F3. Contratos y bolsa.** Contratos, períodos, tiempo, anulación, ajustes, cierre, outbox, informe mensual en PDF
e informe de atención en PDF.
Pruebas (valores del MVP, `tests/sla-bolsa.test.mjs:52-91`):
- 300 incluidos, 120 usados → disponible 180, extra 0;
- excedente y estimación en CLP con la tarifa del contrato (redondeo mitad hacia arriba, entero);
- lo no facturable y los otros meses no consumen; contratos separados no se mezclan;
- anular conserva los minutos originales y deja de consumir; anular en período cerrado falla; el ajuste en período
  abierto con `ajusta_a_id` sí;
- registrar con fecha de un período cerrado falla;
- tope de 24 h por agente y día sin contar anulados (MVP `:21`);
- contratos solapados para el mismo cliente fallan (MVP `:15`);
- cerrar período fija los valores y publica `soporte.periodo_cerrado` sin PII; cambiar después el contrato no altera
  el período cerrado;
- arrastre de un solo mes cuando `arrastre = true`;
- el PDF del informe de atención no contiene el canario de la nota interna ni tiempos anulados (MVP `page.tsx:9`).

**F4. Portal del cliente (parada con César antes de integrar).** Bloqueado por U7 y PCS-3/PCS-5.
Pruebas:
- **canario de notas internas** (§7.2-6) sobre todas las rutas del portal, correos, notificaciones, PDF del cliente,
  exportación ARCOP automática y `com_outbox`; se comprueba que el test falla al meter la nota en
  `TicketPortalData`;
- IDOR: para cada ruta, ULID de ticket/adjunto/contrato de otro cliente del mismo tenant y de otro tenant → 404;
- contacto sin `puede_ver_todos` no ve tickets de otro contacto de su empresa; con el permiso, sí;
- consumo invisible sin `ver_consumo_portal` o sin `puede_ver_consumo`;
- adjuntos: MIME falso (ejecutable renombrado a `.pdf`) rechazado; > 10 MB rechazado; URL firmada vencida → 403;
  URL firmada válida de otro cliente → 404;
- detector de secretos bloquea una tarjeta que pasa Luhn y advierte una contraseña;
- throttle: el mensaje 31 en 10 min da 429;
- XSS: un cuerpo `<img src=x onerror=…>` se ve como texto en HTML e Inertia;
- E2E Playwright del flujo crear → responder → resolver → reabrir, con teclado completo, capturas escritorio y móvil
  en claro y oscuro, y medición de LCP/INP/CLS.

**F5. Importador.** `MapeadorSoporteV1`. Bloqueado por `importador` (PC §7).
Pruebas: el `seed()` del MVP importa con cuadratura de minutos por contrato y mes; segunda corrida 0 creados; un
`timeEntry` anulado vuelve con sus minutos originales; `audit.detail` y `history.actor` no aparecen en la base; una
nota interna importada no aparece en el portal (canario).

**F6. Entrada por correo** (opcional, §5.5). Pruebas: remitente sin DMARC alineado no crea ticket; autorrespuesta
ignorada; token HMAC inválido no adjunta; tope por remitente.

**F7. Consola de agente para pymes en Inertia** (después de U2/U7). Mismas Actions y Policies; pruebas de paridad:
cada Action probada desde Filament se prueba desde Inertia con el mismo resultado.

---

## 12. Riesgos abiertos y decisiones

### 12.1 Riesgos abiertos
- **R-1. Frente de agentes de pyme.** Hasta F7 el módulo no sirve a una pyme cuyos agentes no son staff de Hefesto.
- **R-2. Adjuntos sin antivirus ni cifrado de aplicación.** No hay escáner en el núcleo [V]; el disco privado
  depende del cifrado del volumen de la isla [SV].
- **R-3. Feriados.** No hay fuente de feriados en el núcleo [V]. Mantener la lista anual es trabajo humano; un
  feriado nuevo decretado en el año exige carga manual.
- **R-4. Cláusula de encargo** con clientes empresa: sin redactar; requiere abogado.
- **R-5. ARCOP y notas internas.** Si una nota contiene datos del titular, el derecho de acceso podría alcanzarla;
  v1 lo resuelve con revisión manual del supervisor. Requiere opinión legal.
- **R-6. Base por omisión.** `config/database.php:26` dice `mariadb` [V] y Hefesto usa Postgres por omisión: los
  tests corren en ambos; los CHECK y los índices únicos parciales solo existen en Postgres.
- **R-7. Colas.** `laravel/horizon` no está en `composer.json` de `origin/develop` [V]; `soporte:sla` cada 5
  minutos necesita un worker vivo.
- **R-8. Dependencias sin código.** U1, U7, U2, Derechos y todo `comun`/`clientes` son specs. F1 no arranca hasta
  `comun` y `clientes`; F4 hasta U7.
- **R-9. Búsqueda.** Con el contenido cifrado, el agente no busca por texto («el ticket del formulario»); solo por
  número, cliente, estado, agente y fechas.
- **R-10. `spatie/laravel-data` y `typescript-transformer`** no figuran en `composer.json` de `origin/develop` [V];
  el preset `inertia-react` debe traerlos [SV].

### 12.2 Decisiones tomadas sin consultar (César puede revertirlas)
1. **D-1.** Encendido por `soporte.habilitado` mientras no exista el contrato de Derechos.
2. **D-2.** Agentes de Hefesto en Filament tras VPN; clientes en Inertia; consola de agente de pyme en Inertia en F7;
   el módulo no se vende a pymes antes de F7.
3. **D-3.** Calendario hábil por omisión lunes a viernes 09:00–18:00 `America/Santiago` con feriados; las cifras del
   MVP pasan a horas hábiles y `urgente` usa calendario continuo.
4. **D-4.** Sin arrastre por omisión; si se activa, solo un mes y sin acumular.
5. **D-5.** Notas internas en tabla separada y en pestaña y formulario separados, sin selector de tipo.
6. **D-6.** Título y descripción cifrados: sin búsqueda de texto libre.
7. **D-7.** Cierre automático de resueltos a los 5 días hábiles sin respuesta.
8. **D-8.** Reabrir conserva el tiempo consumido en vez de los plazos absolutos del MVP.
9. **D-9.** Cambiar la prioridad recalcula los objetivos (el MVP los conservaba); el incumplido no se borra.
10. **D-10.** El sobreconsumo no bloquea; avisa al 80 % y 100 %.
11. **D-11.** Cierre de período el 3.er día hábil del mes siguiente; correcciones posteriores solo como ajuste.
12. **D-12.** El cliente elige prioridad baja, normal o alta; urgente solo un agente.
13. **D-13.** Portal sin tiempo real: se recarga al volver el foco y con un botón.
14. **D-14.** Los correos al cliente no llevan el cuerpo del mensaje, solo aviso y enlace.
15. **D-15.** Entrada por correo fuera de la primera entrega (F6), con el diseño de §5.5.
16. **D-16.** Los agentes ven todos los tickets del tenant por omisión (`soporte.visibilidad_agente`).
17. **D-17.** Mensajes y procedimientos en texto plano; sin Markdown ni enlaces automáticos en v1.
18. **D-18.** Adjuntos: PDF, PNG, JPEG, WebP, TXT y CSV; 10 MB por archivo, 5 por mensaje, 50 MB por ticket; sin ZIP.
19. **D-19.** El portal bloquea números de tarjeta y advierte las contraseñas; el panel solo advierte.
20. **D-20.** Conservación: adjuntos 12 meses tras el cierre; contenido 24 meses; tiempos y períodos mientras haya
    obligación tributaria.
21. **D-21.** Lo importado conserva el SLA continuo del MVP; el calendario hábil rige solo para tickets nuevos.
