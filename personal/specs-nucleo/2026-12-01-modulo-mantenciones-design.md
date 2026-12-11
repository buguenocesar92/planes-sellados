# Módulo `mantenciones` del núcleo hefesto-scaffold: diseño

Fecha: 2026-12-01 · Entidad: **Hefesto** · Estado: borrador para revisión (coordinador dev-8d y César).
Orden de origen: `~/Dev/reports/personal/orden-hefesto-expansion-20261201.md` §1, punto 7 («mantenciones y distribuidora»).
Inventario: `mvp-a-nucleo-inventario-20261201.md`, fila `distribuidora-y-mantenciones` (A) y fila `mantenciones-odoo` (D).
Contrato de piezas comunes: borrador `~/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
(en adelante **PC**). Specs hermanas usadas como forma y como fuente de pedidos ya hechos: `2026-12-01-modulo-reservas-design.md`,
`2026-12-01-modulo-taller-design.md` (misma carpeta) y `~/ai-worktrees/hefesto-spec-arriendos/docs/superpowers/specs/2026-12-01-modulo-arriendos-design.md`.

Fuentes leídas (solo lectura; no ejecuté suites, builds, Docker ni git):
- MVP A: `~/Dev/personal/mvp/hefesto-distribuidora-y-mantenciones/hefesto-mantenciones/` (en adelante **MVP**; rutas relativas a esa carpeta).
- D: `~/Dev/personal/mvp/hefesto-mantenciones-odoo/` (README y `seed/mantenciones.state.json`). Solo el seed sirve, como fixture.
- Preset `terreno` en `~/ai-worktrees/hefesto-piezas-comunes/presets/terreno/` (base `origin/develop`).

Marcas: **[V]** verificado hoy en archivo · **[SV]** sin verificar · **[D-n]** decisión tomada sin consultar (§12-bis).

---

## 1. Intención

Una empresa de servicios técnicos (climatización, electricidad, seguridad electrónica, ventilación, ascensores
livianos) lleva en Hefesto el parque de equipos de sus clientes, agenda visitas preventivas y correctivas a sus
técnicos, el técnico ejecuta la visita en terreno con checklist y fotos, y el cliente recibe un informe con QR
verificable. Cada equipo lleva una etiqueta QR que lleva a su ficha.

Por qué: el MVP ya tiene el flujo completo, pero guarda todo en un JSON por instancia, con una contraseña compartida,
fotos en base64 dentro del estado, PII en claro y sin trazabilidad por persona. Es el séptimo vertical del orden de César
y casi todo lo reutiliza: clientes, agenda (P5) y documento PDF con QR (P6).

### Metas
1. Portar **completo** el comportamiento del MVP: cada regla de §2.3 con su test.
2. Módulo activable `presets/modulos/mantenciones/` en el molde de PC §4, encima de `comun`, `clientes`, `agenda`,
   `documentos` e `importador`, sin redefinir ninguno.
3. Panel privado Filament (coordinación, tras VPN) y app de terreno para el técnico (Inertia + React + TS), con
   **parada con César** antes de integrar sus pantallas.
4. QR de equipo y QR de informe que no permitan enumerar ni exponer datos a quien escanea sin sesión.
5. Fotos de terreno en disco privado, re-codificadas sin EXIF/GPS.
6. Ley 21.719 desde el día uno: PII cifrada, exportación, supresión, conservación y registro de tratamiento.
7. Importar sin pérdida el estado `format: 'hefesto-mantenciones', schemaVersion: 1`.

### No-metas (v1)
- Uso sin conexión en terreno (el MVP no lo tenía; ver §9.2 y [D-9]). Queda para la fase F6 con el preset `terreno`.
- Consumo de inventario por los materiales de la visita (el MVP los registra como texto con costo; no descuenta stock).
- Generación automática de visitas preventivas: v1 calcula y avisa vencimientos, el coordinador agenda.
- Contratos de mantención con tarifa, facturación periódica o boleta/factura (R1/R2).
- Firma manuscrita o firma electrónica avanzada de la recepción (Ley 19.799). La recepción es evidencia simple (§7.4).
- Portal del cliente final (que la empresa cliente vea sus equipos e informes con cuenta). Va tras U7, en otra spec.
- Geolocalización del técnico (el MVP no la tiene; no se agrega).
- Reprogramar una visita (el MVP no lo tiene: se cancela y se agenda otra). Ver [D-12].

### Anti-metas
- Que escanear un QR sin sesión muestre cliente, dirección, ubicación, serie, informes o fotos.
- Que un id del QR sea adivinable o secuencial.
- Que una foto guardada conserve EXIF/GPS, o que el servidor acepte un archivo por su extensión o su prefijo `data:`.
- Que un técnico vea o cierre visitas de otro técnico.
- PII en claro en columnas, `activity_log`, `com_transiciones`, colas o logs.
- Agenda propia en `mantenciones` (debe ser `agenda` de PC).
- Código o esquema de Odoo (`maintenance`, `helpdesk`) en el núcleo.

---

## 2. Lo que hay hoy en el MVP (verificado)

### 2.1 Arquitectura
- Next generado por ChatGPT Sites (`app/chatgpt-auth.ts`, `build/sites-*`), más una versión portable Node
  (`portable/server.mjs`) con SQLite o Supabase. Todo el negocio es **un JSON**:
  - Supabase: `supabase/migrations/202610130001_hefesto_taller.sql:4-22` crea `hefesto_mantenciones_states` y
    `..._sessions`, RLS activada sin políticas y acceso solo `service_role` [V].
  - D1/Sites: `db/schema.ts:2`, tabla `mantenciones(owner, data, revision)`, un estado por usuario de ChatGPT [V].
- API única: `mutate(state, action, actor)` (`lib/domain.ts:9-26`) con control optimista por `revision`
  (`app/api/service/route.ts`, `portable/server.mjs:25`).
- Acceso: Sites usa la identidad de ChatGPT y pasa `user.email` como actor (`route.ts`, POST). La portable usa **una
  contraseña compartida** (`server.mjs:10-12`) y el actor fijo `'Administrador local'` (`server.mjs:25`). No hay roles:
  el técnico y el coordinador son la misma sesión.
- **Sin uso offline** [V]: no hay service worker, IndexedDB ni `manifest` (búsqueda sin resultados en `app/`, `lib/`,
  `portable/frontend/`). Todo requiere conexión.

### 2.2 Entidades (claves del estado, `lib/domain.ts:6`; validación de respaldo en `lib/transfer.ts:2`)

| Colección | Campos | Notas |
|---|---|---|
| `settings` | `name, email, phone, address` | datos del negocio (`domain.ts:25`) |
| `customers` | `id, name, contact, email, phone, address` | empresa cliente + persona de contacto; PII en claro; sin RUT (`domain.ts:10`) |
| `technicians` | `id, name, specialty, phone` | trabajador; teléfono en claro (`domain.ts:11`) |
| `templates` | `id, name, items[]` (1–40 textos) | plantillas de checklist (`domain.ts:12`) |
| `assets` | `id, code (único), name, category, brand, model, serial, customerId, location, status, criticality, interval (días ≥1), nextDue, lastService, templateId, notes` | equipos (`domain.ts:13`) |
| `visits` | `id` (numérico ≥3001), `assetId, technicianId, date, time, duration (1–480), type (Preventiva/Correctiva), priority (Normal/Urgente), status, checklist[{id,label,result,note}], photos[{id,name,data}], notes, work, materials[{id,name,qty,cost}], labor, startedAt, finishedAt, receiver, receiptNote, acceptanceRecordedBy, actualMinutes, history[]` | `domain.ts:14-22` |
| `incidents` | `id, assetId, visitId, title, severity (Alta/Normal), status (Abierta/Resuelta), created, resolution, closedAt` | `domain.ts:20,23-24` |
| `audit` | `id, date, actor, action, reference, detail` | `domain.ts:26` |

### 2.3 Reglas reales (cada una es test de aceptación, §11)

| # | Regla | Dónde |
|---|---|---|
| M1 | «Hoy» en `America/Santiago`; `addDays` a mediodía UTC para no correrse con el cambio de hora | `domain.ts:2-3` |
| M2 | Estados de visita: `Programada, En curso, Completada, Observada, Cancelada`; abiertas = Programada y En curso | `domain.ts:1,5` |
| M3 | Equipo: nombre y código obligatorios; código único; cliente y plantilla existentes; estado ∈ {Operativo, Requiere atención, Fuera de servicio}; criticidad Alta o Normal; intervalo entero ≥1; `nextDue` fecha válida | `domain.ts:13` |
| M4 | Plantilla: nombre y entre 1 y 40 puntos | `domain.ts:12` |
| M5 | Agendar: equipo y técnico existentes; hora `HH:MM`; duración 1–480; termina el mismo día (`inicio + duración ≤ 1440`); **sin traslape** con visitas abiertas del mismo técnico y día (`ini < fin2 && fin > ini2`, sin buffer). Las visitas cerradas o canceladas no ocupan | `domain.ts:14` |
| M6 | El checklist se **copia** de la plantilla del equipo al agendar (instantánea; editar la plantilla no cambia visitas) | `domain.ts:14` |
| M7 | Número de visita correlativo: `max(3000, ids) + 1` | `domain.ts:14` |
| M8 | `start`: solo desde Programada; guarda `startedAt` | `domain.ts:15` |
| M9 | Checklist, informe (`work`, `labor`), materiales y fotos: solo con la visita En curso | `domain.ts:16-19` |
| M10 | Fotos: máx. 8 por visita; `data:image/(jpeg|png|webp);base64`, < 450 000 caracteres. El navegador re-codifica a JPEG calidad 0,6 y lado máx. 1000 px y rechaza > 10 MB (`app/page.tsx:38`); el servidor **solo** mira el prefijo | `domain.ts:19` |
| M11 | Cerrar: todos los puntos distintos de Pendiente; todo «No cumple» con nota; informe no vacío; nombre de quien recibe y aceptación marcada. Si hay algún «No cumple» → **Observada**; si no → **Completada** | `domain.ts:20` |
| M12 | Al cerrar: si es Preventiva, `nextDue = hoy + intervalo`; siempre `lastService = hoy`; por cada «No cumple» se abre un incidente (severidad Alta si el equipo es crítico) y el equipo pasa a «Requiere atención» | `domain.ts:20`, `tests/domain.test.mjs:3-4` |
| M13 | Una correctiva no mueve la próxima preventiva | `tests/domain.test.mjs:4` |
| M14 | Cancelar: solo Programada y con motivo | `domain.ts:21` |
| M15 | Incidente manual: equipo y título; el equipo pasa a «Requiere atención» | `domain.ts:23` |
| M16 | Resolver: solo Abierta y con resolución; si no quedan incidentes abiertos del equipo y estaba en «Requiere atención», vuelve a «Operativo» («Fuera de servicio» no cambia) | `domain.ts:24` |
| M17 | Notas libres en la visita (historial) en cualquier estado | `domain.ts:22` |
| M18 | Toda acción deja una línea de auditoría; las de visita, historial | `domain.ts:9,26` |
| M19 | Textos truncados en silencio (2000 por omisión, 6000 informe) y números enteros 0–10 000 000 | `domain.ts:8` |
| M20 | Un cambio cerrado no se puede editar (informe tras completar falla) | `tests/domain.test.mjs:3` |

### 2.4 QR e informe en el MVP
- QR del equipo: `QRCode.toDataURL(location.origin + '/?equipo=' + id)` (`app/page.tsx:11`). En el seed, los ids son
  `eq1…eq5` (enumerables); los creados después son UUID (`domain.ts:9`). La pantalla dice «El QR abre esta ficha con
  acceso privado» (`page.tsx:42`): quien escanea sin sesión cae en el login (`server.mjs:23`). No hay vista pública.
- Informe: impresión del navegador (`window.print`, `page.tsx:40`) de una vista con datos del negocio, cliente,
  equipo, checklist, trabajo, mano de obra, fotos y recepción (`page.tsx:53`). No hay PDF de servidor, número de
  informe propio (usa `VT-<id>`) ni hash.

### 2.5 Hallazgos de seguridad y datos en el MVP (no se arrastran)
1. **Una contraseña para todos** y actor fijo: no hay trazabilidad por persona (`server.mjs:10-12,25`).
2. **Throttle de login por `req.socket.remoteAddress`** (`server.mjs:20,30`): detrás de Traefik, todos comparten la IP
   del proxy; 10 errores de cualquiera bloquean a todos 15 min, y el `Map` crece sin límite **[V por lectura; no probado]**.
3. **El GET entrega todo el estado** (clientes, contactos, teléfonos, fotos) a cualquier sesión (`server.mjs:25`).
4. **PII en auditoría e historial**: `detail = name || reason || title` guarda nombres de clientes y técnicos
   (`domain.ts:26`); el historial guarda el nombre de quien recibió (`domain.ts:20`); en Sites el actor es un correo.
5. **Fotos sin validación real en el servidor**: solo el prefijo `data:` (`domain.ts:19`, `transfer.ts:2`). Una llamada
   directa a la API guarda un archivo con EXIF/GPS o un políglota. Además viven dentro del JSON (cada guardado reescribe
   hasta ~3,6 MB por visita).
6. **Ids del seed enumerables** en el QR (`eq1…`).
7. El seed (`domain.ts:6`) trae en `settings` el correo de dominio comercial de Hefesto y un número móvil que parece
   real **[SV]**; las personas del seed son ficticias con `example.com` y móviles `+56 9 5555 03xx` **[SV que no
   existan]**. No se copian al núcleo.
8. `EMPEZAR-AQUI.txt` publica la URL de una demo en ChatGPT Sites de la app hermana; la de mantenciones «se entregó en el
   chat». Si siguen vivas, son demos con datos ficticios **[SV]**. El adaptador de Sites se descarta al portar.

---

## 3. Enfoques considerados

| | Enfoque | A favor | En contra |
|---|---|---|---|
| A | **Mantenciones autónomo** (técnicos, agenda e informe propios) | No espera piezas | Duplica `agenda` y `documentos`; un técnico que también atiende taller tendría dos agendas |
| B | **Vertical delgado sobre `clientes` + `agenda` + `documentos`** (elegido) | Traslape y numeración probados una vez; informe con PDF, hash y QR de la pieza; se suma a P5/P6 como pide el inventario | Depende de PC; obliga a pedir a `agenda` recursos sin jornada fija y a `documentos` un documento sin precio |
| C | **Servicio gestionado** (Snipe-IT para activos, AGPL) | Ya empaquetado | No trae visitas, checklist ni informe; AGPL impide copiar esquema; no se integra con clientes ni cifrado |

**Elegido B.** Es lo que fija la orden y el inventario (§2.2 punto 8: «Mantenciones reutiliza P5 y P6 (QR)»). Para la
agenda se sigue el **valor por omisión de PC §11-D4**: la agenda del núcleo es para las verticales integradas,
mantenciones incluida; Easy!Appointments queda como servicio gestionado aparte. No se reabre D4.

Equipos (activos serializados): PC §8.4 los deja fuera de `inventario` («son activos de arriendos y mantenciones, que
irán en sus módulos») y arriendos asume tabla propia `arr_equipos` (su pedido P7). Mantenciones también usa **tabla
propia** `man_equipos` [D-3]: un equipo del cliente no es un activo del negocio (no se arrienda ni tiene tarifa). Una
pieza `activos` común queda para una v2 si aparece un tercer consumidor.

---

## 4. Diseño

### 4.1 Forma del módulo
- `presets/modulos/mantenciones/` con el molde de PC §4: `README.md`, `config/mantenciones.php`,
  `database/migrations/000N_create_man_*`, `resources/statemachine/{visita,incidente}.machine.json`,
  `resources/views/documentos/informe_visita.blade.php`, `src/` (namespace `Hefesto\Modulos\Mantenciones\`).
- Prefijo `man_`. Ids ULID. `tenant_id string(64)` indexado en toda tabla con `PerteneceATenant` (PC §5).
  Migraciones portables MariaDB/Postgres; las islas de mantenciones se generan con `db: postgres` [D-1]
  (`presets/esquema.json` en develop aún dice `db.default = "mariadb"`, según la spec de reservas §4.5 **[SV hoy]**).
- Provider `MantencionesServiceProvider`: config, policies, comandos programados, mapeador del importador
  (`Importador::registrar`), aportante ARCOP, tipo de documento `informe_visita` y tipos de aviso U1.
- Declarado en `schemas/catalogo-modulos/v1.json` con `requiere: [comun, clientes, agenda, documentos]` y opcional
  `importador`. Encendido por el derecho `modulo.mantenciones` de la plataforma unificada, con respaldo
  `mantenciones.habilitado` en config [D-2]; la app de terreno, además, con `mantenciones.terreno.habilitado`.
- Tests en `tests/Generador/Modulos/Mantenciones/` con `Arranque` (molde `requerimientos`).

### 4.2 Qué pone cada pieza y qué pone mantenciones

| Concepto del MVP | Dónde vive | Qué agrega `mantenciones` |
|---|---|---|
| `customers` | `clientes.Cliente` (`tipo=empresa` por omisión) + `clientes.Contacto` (la persona de `contact`, `email`, `phone`) | nada propio |
| `technicians` | `agenda.Recurso` | `man_tecnicos`: especialidad, teléfono laboral cifrado, `user_id` |
| `templates` | — | `man_plantillas`, `man_plantilla_puntos` |
| `assets` | — | `man_equipos` (+ token QR) |
| `visits` | `agenda.Cita` (ocupación del técnico) | `man_visitas`, `man_visita_puntos`, `man_materiales`, `man_fotos` |
| informe impreso | `documentos.Documento` tipo `informe_visita` (número, PDF, sha256, QR) | vista Blade del informe |
| `incidents` | — | `man_incidentes` (máquina propia) |
| `history[]` | `com_transiciones` + `man_notas` | notas cifradas |
| `audit[]` | `activity_log` sin PII | — |
| `settings` | datos del emisor de `documentos` | `man_ajustes` |

### 4.3 Modelo de datos

**`man_tecnicos`** (1:1 con `age_recursos`): `id, tenant_id, recurso_id FK unique(tenant_id, recurso_id) restrict,
especialidad string(100) null, telefono text null (CifradoCast), user_id FK users null unique(tenant_id, user_id),
activo bool, timestamps`. El teléfono es dato laboral de contacto interno; solo lo ve coordinación.

**`man_plantillas`**: `id, tenant_id, nombre string(150), activa bool, timestamps`. `unique(tenant_id, nombre)`.
**`man_plantilla_puntos`**: `id, plantilla_id FK cascade, orden smallint, etiqueta string(300)`. 1–40 por plantilla
(validado en la Action).

**`man_equipos`**

| Columna | Tipo | Regla |
|---|---|---|
| `id`, `tenant_id` | ulid, string(64) | |
| `codigo` | string(50) | `unique(tenant_id, codigo)` (M3) |
| `nombre` | string(150) | |
| `categoria`, `marca` | string(80) null | |
| `modelo`, `serie` | string(100) null | la serie no es PII |
| `cliente_id` | FK `cli_clientes` restrict | |
| `ubicacion` | text (CifradoCast) null | puede revelar dirección o piso de una persona natural [D-6] |
| `estado` | enum `operativo, requiere_atencion, fuera_servicio` | regla derivada §4.6, no máquina |
| `criticidad` | enum `normal, alta` | |
| `intervalo_dias` | int ≥ 1 | |
| `proxima_preventiva` | date | |
| `ultima_mantencion` | date null | |
| `plantilla_id` | FK `man_plantillas` restrict | |
| `notas` | text (CifradoCast) null | |
| `qr_token_hash` | char(64) unique | sha256 de un token de 32 bytes aleatorios; el token solo existe en la etiqueta (§7.2) |
| `qr_emitido_en`, `qr_revocado_en` | timestamp null | |
| timestamps | | |

Índices: `(tenant_id, cliente_id)`, `(tenant_id, proxima_preventiva)`, `(tenant_id, estado)`.

**`man_visitas`** (1:1 con `age_citas`)

| Columna | Tipo | Regla |
|---|---|---|
| `id`, `tenant_id` | | |
| `numero` | bigint | correlativo humano por tenant `unique(tenant_id, numero)`, asignado **al agendar** con `Numerador` (pedido P-1); importado conserva el del MVP (≥3001) |
| `cita_id` | FK `age_citas` unique restrict | |
| `equipo_id` | FK `man_equipos` restrict | |
| `recurso_id` | FK `age_recursos` | copia de la cita para policy del técnico |
| `tipo` | enum `preventiva, correctiva` | |
| `prioridad` | enum `normal, urgente` | |
| `estado` | string(20) | máquina §4.5 |
| `instrucciones` | text cifrado null | `notes` del MVP |
| `trabajo_realizado` | text cifrado null | `work` (≤ 6000) |
| `mano_obra_clp` | bigint ≥ 0 | `labor` |
| `recibido_por` | text cifrado null | nombre de quien recibe (tercero) |
| `nota_recepcion` | text cifrado null | |
| `aceptacion_registrada_por` | FK users null | |
| `minutos_reales` | int null | |
| `iniciada_en`, `finalizada_en` | timestamp null | |
| `motivo_cancelacion` | text cifrado null | |
| `informe_documento_id` | FK `doc_documentos` null | se fija al cerrar |
| timestamps | | |

Índices: `(tenant_id, recurso_id, estado)`, `(tenant_id, equipo_id, finalizada_en)`, `(tenant_id, estado)`.

**`man_visita_puntos`**: `id, visita_id FK cascade, orden, etiqueta string(300)` (copiada de la plantilla, M6),
`resultado enum(pendiente, cumple, no_cumple, no_aplica)`, `nota text cifrado null`, `marcado_por, marcado_en`.
**`man_materiales`**: `id, visita_id FK cascade, nombre string(150), cantidad int ≥1, costo_unitario_clp bigint ≥0,
creado_por`. Sin `articulo_id` en v1 (no-meta).
**`man_fotos`**: ver §7.3 (misma forma que `tal_fotos` del taller): `id, tenant_id, visita_id, ruta, miniatura_ruta,
mime, bytes, ancho, alto, sha256, descripcion string(100) null, subida_por, eliminada_en null, eliminada_por null`.
Tope `config('mantenciones.fotos_max') = 8` (M10).
**`man_incidentes`**: `id, tenant_id, equipo_id FK restrict, visita_id FK null, punto_id FK man_visita_puntos null,
titulo text cifrado, severidad enum(normal, alta), estado string(20), resolucion text cifrado null, abierto_en,
abierto_por, cerrado_en null, cerrado_por null`. Índice `(tenant_id, equipo_id, estado)`.
**`man_notas`**: `id, tenant_id, visita_id FK cascade, texto text cifrado (≤ 2000), autor_id, creado_en`. Solo inserción.
**`man_ajustes`** (una fila por tenant): `aviso_preventiva_dias` (7), `fotos_max` (8), `terreno_ve_contacto` (true),
`ficha_publica_qr` (`minima` | `ninguna`, por omisión `minima`), `conservacion_informes_anios` (5).

### 4.4 Uso de `agenda`
- Cada técnico es un `Recurso`; cada visita, una `Cita` con `servicio` fijo por tipo (`Visita preventiva`,
  `Visita correctiva`, creados al instalar, `buffer = 0`) y `duracion` propia de la visita (1–480).
- **Jornada.** El MVP no valida jornada (M5 solo pide «mismo día»). PC §8.5 exige que la cita caiga dentro de la
  jornada. Pedido P-2: `Recurso.sin_jornada` (solo traslape y mismo día). Si no se acepta, el importador y el alta de
  técnico crean jornadas de 00:00 a 23:59 los 7 días [D-4].
- **Estados que ocupan**: `programada` y `en_curso` (M5). Al cerrar o cancelar, `Agenda::liberar(cita)`.
- Concurrencia: la que garantice `agenda` (candado por recurso y, en Postgres, exclusión: pedidos P-1/P-2 de reservas).
  Mantenciones no agrega nada propio; su test concurrente reusa el patrón.

### 4.5 Máquinas de estado (`hefesto.statemachine/v1`)

**`visita.machine.json`** (campo `estado`). Estados: `programada` (inicial), `en_curso`, `completada`, `observada`,
`cancelada`. Finales: los tres últimos.

| Transición | De → A | Roles | Guarda (payload calculado) | Motivo | Efecto en la Action (misma transacción) |
|---|---|---|---|---|---|
| `iniciar` | programada → en_curso | tecnico (propia), coordinador, dueno | `es_hoy_o_pasado eq true` [D-7] | no | `iniciada_en = now()` |
| `completar` | en_curso → completada | tecnico (propia), coordinador, dueno | `cierre_valido eq true` y `con_fallas eq false` | no | ver «cierre» |
| `observar` | en_curso → observada | tecnico (propia), coordinador, dueno | `cierre_valido eq true` y `con_fallas eq true` | no | ver «cierre» + incidentes |
| `cancelar` | programada → cancelada | coordinador, dueno | — | sí (M14) | `Agenda::liberar` |

- Las guardas comparan campo contra constante (`GuardOp.php`, según reservas §4.4), así que `Visita` sobrescribe
  `stateMachinePayload()` con: `cierre_valido` (ningún punto pendiente, todo `no_cumple` con nota, trabajo no vacío,
  `recibido_por` no vacío y aceptación marcada: M11), `con_fallas` (existe `no_cumple`) y `es_hoy_o_pasado`.
- El técnico no elige entre completar y observar: la Action `CerrarVisita` aplica la que corresponde (M11).
- **Cierre** (una transacción): transición; `finalizada_en`; `minutos_reales` (o la duración agendada); si es
  preventiva, `proxima_preventiva = hoy + intervalo_dias` (M12, también si es observada, como el MVP); siempre
  `ultima_mantencion = hoy`; un incidente por cada `no_cumple` (severidad alta si el equipo es crítico) y equipo en
  `requiere_atencion`; `Agenda::liberar`; emisión del informe (`documentos`, §4.7); outbox `visita.cerrada`.
- Edición de checklist, trabajo, materiales y fotos: Actions permitidas solo en `en_curso` (M9). Después de cerrar,
  cualquier cambio lanza `VisitaCerrada` (M20). Las notas (M17) se permiten siempre.
- `auditReasonRequired` con `MIN_REASON_CHARS = 10` del crate (como reservas D-21): cambio deliberado frente al MVP;
  los motivos importados más cortos se conservan.

**`incidente.machine.json`** (campo `estado`). Estados: `abierto` (inicial), `resuelto` (final), `descartado` (final).

| Transición | De → A | Roles | Guarda | Motivo | Efecto |
|---|---|---|---|---|---|
| `resolver` | abierto → resuelto | tecnico (si viene de su visita o lo asignan), coordinador, dueno | — | sí: la resolución (M16) | regla de equipo §4.6 |
| `descartar` | abierto → descartado | coordinador, dueno | — | sí | regla de equipo §4.6 |

`descartar` no existe en el MVP: cubre el incidente abierto por error sin inventar una «resolución» [D-8]. El alta
manual (M15) la hacen coordinador, dueño y técnico.

### 4.6 Estado del equipo (regla, no máquina)
- Abrir un incidente → `requiere_atencion` (salvo que esté `fuera_servicio`).
- Resolver o descartar el último incidente abierto → si estaba en `requiere_atencion`, vuelve a `operativo` (M16).
- `fuera_servicio` y `operativo` los fija a mano coordinación, con motivo en `activity_log` (sin PII).
- Vencimiento preventivo: comando `mantenciones:vencimientos` diario publica el aviso U1 «Preventiva vencida» y
  «Preventiva en N días» (`aviso_preventiva_dias`). No crea visitas (no-meta).

### 4.7 Informe de visita (documento)
- Al cerrar, `documentos` emite un `Documento` `tipo=informe_visita`, `cliente_id` del equipo, numeración propia
  (`INF-<n>`), instantáneas de cliente y emisor (PC §8.2). Líneas: mano de obra y materiales, **solo informativos**;
  el informe lleva la leyenda «No constituye documento tributario» (PC) y v1 no cobra (pedido P-4: documento sin cobro
  ni IVA, o `afecto=false` y sin totales impresos si el negocio lo desactiva).
- La vista Blade `informe_visita` muestra: emisor, número, fecha, cliente (nombre), equipo (código, nombre, marca,
  modelo, ubicación), técnico (nombre), checklist con resultados y notas, trabajo realizado, materiales, fotos
  (miniaturas, máx. 8), recepción (nombre y fecha) y **QR de verificación**.
- Inmutable tras emitir (`DocumentoEmitidoInmutable`); `pdf_sha256` guardado. Las fotos se incrustan desde el disco
  privado al generar (dompdf sin recursos remotos; pedido PC-7 del taller).
- Pedido P-3: QR de verificación con URL **no enumerable** (`/v/{token}`, 32 bytes aleatorios, hash en BD) en vez de
  solo URL firmada, para que la URL del PDF impreso no caduque.

### 4.8 Panel privado (Filament + Livewire `->spa()`, tras VPN, guard de staff, MFA)
- Recursos: Equipos (lista con filtros por cliente, estado, criticidad y vencimiento; ficha con historial de visitas,
  incidentes y QR imprimible), Visitas (lista y ficha con pestañas Información, Checklist, Informe, Evidencias,
  Historial, como el MVP), Incidentes, Técnicos, Plantillas, Ajustes. Página «Agenda técnica» (día/semana por técnico,
  con alternativa en lista). Acciones de estado con `StateMachineActions::for(...)`.
- Hoja de etiquetas QR imprimible por cliente (PDF con `documentos` sin numerar o vista de impresión).
- Shield en todo recurso y página (`HasPageShield`; CLAUDE.md del scaffold).

### 4.9 App de terreno del técnico (Inertia + React + TS) — **parada con César antes de integrar**
- Rutas bajo `/terreno`: «Mis visitas de hoy y próximas», ficha de visita (iniciar, checklist punto a punto, informe,
  materiales, fotos, recepción y cierre), ficha de equipo (al escanear su QR con sesión), alta de incidente.
- Acceso: no puede depender de la VPN del panel (el técnico está en la calle). Va por el túnel público con **guard de
  staff aparte**, MFA obligatoria (passkey o TOTP de la plataforma) y sesión corta; solo usuarios con rol `tecnico`
  [D-5]. Es la única superficie de staff fuera de la VPN; queda en el alcance del `/security-review` de la fase.
- Props con Data classes (`spatie/laravel-data`) y tipos generados con `typescript-transformer`, nunca a mano:
  `VisitaTerrenoData`, `PuntoChecklistData`, `FotoData` (ulid, miniatura firmada), `EquipoTerrenoData`. Ningún Data
  lleva datos de otras visitas ni contactos si `terreno_ve_contacto = false`.
- Kit: `hefesto/laravel-ui` no tiene componentes React (reservas §4.8 [V allí]); se usa lo del preset `inertia-react`
  y lo que se acuerde para el kit (pedido P-6, el mismo que reservas P-9). Diseño en Claude Code Design (sin v0).

---

## 5. Contratos con piezas comunes

Nombres de PC. «Bloquea» = la fase que no empieza sin la pieza.

### 5.1 `comun` (PC §5) — bloquea F1
`ResolutorDeTenant`, `PerteneceATenant`, `TenantScope`, `TenantNoResuelto`; `Dinero` (mano de obra y costos);
`com_transiciones` vía `StateTransitioned` ampliado; reloj (`now()` en `America/Santiago`, `travelTo` en tests);
`com_solicitudes` (idempotencia de cerrar visita, subir foto y marcar punto, porque el técnico reintenta con mala señal);
`com_outbox` con `visita.agendada`, `visita.cerrada`, `incidente.abierto`, `preventiva.vencida`, sin PII;
`BuscaTitularesCompuesto`.

### 5.2 `clientes` (PC §6) — bloquea F1
`Cliente` (`tipo=empresa` o `persona`; `rut` nullable: el MVP no lo tiene) y `Contacto` (nombre, correo, teléfono
cifrados, hashes). Búsqueda exacta por RUT, correo o teléfono. `PropagaSupresion` (PC Anexo B P5) para seudonimizar las
copias de mantenciones.

### 5.3 `agenda` (PC §8.5) — bloquea F1
`Recurso`, `Servicio` (dos fijos), `Cita`, reglas de traslape (sin buffer), `Disponibilidad::para` (para sugerir horas
al agendar), y la interfaz de escritura que reservas §5.5 ya pidió (`agendar`, `liberar`; `reprogramar` no se usa en v1).

### 5.4 `documentos` (PC §8.2) — bloquea F3 (informe)
Registro del tipo `informe_visita`, `doc_secuencias` (prefijo `INF-`), `emitir()` con PDF dompdf, `pdf_sha256`,
vista sobrescribible, disco privado `documentos/{tenant}/{ulid}.pdf` servido por ruta con política; `vistaPrevia()`
(PC Anexo B P4) para el borrador del informe antes de cerrar.

### 5.5 `importador` (PC §7) — bloquea F4
Fuentes `FilaSupabase` y `ArchivoDeRespaldo`; mapeador común de `customers` (aquí con `contact` → `Contacto`);
`imp_origenes`, `imp_corridas`, ensayo sin `--ejecutar`, `--aprobacion` o `--seudonimizar`.

### 5.6 No usa
`articulos`, `caja` e `inventario` (v1 no cobra ni descuenta stock). U7 y R7 no se usan en v1.

### 5.7 Pedidos a piezas comunes (lo que PC no ofrece hoy)

| # | Pieza | Pedido | Por qué |
|---|---|---|---|
| P-1 | `documentos` / `comun` | `Numerador::siguiente(tenant, tipo)` para numerar **al crear** (visita ≥ 3001), sin huecos y con `lockForUpdate` (mismo pedido PC-1 del taller) | PC numera solo al emitir |
| P-2 | `agenda` | `Recurso.sin_jornada` (o jornada opcional): valida solo traslape y mismo día | El MVP no tiene jornadas de técnico (M5) |
| P-3 | `documentos` | QR de verificación con token aleatorio no enumerable y sin caducidad (hash en BD), además de la URL firmada; página de verificación sin PII (§7.2) | Un informe impreso se escanea años después |
| P-4 | `documentos` | Tipo de documento **sin cobro** (no implementa `Cobrable`, o `admiteCobro=false`) y con opción de no imprimir totales | El informe no es venta |
| P-5 | `archivos` (nueva) | Extraer `tal_fotos` del taller a una pieza `archivos` con `DecodificadorAcotado` (re-codificación sin EXIF/GPS), disco privado, miniaturas, tope por dueño y URL temporal firmada. **Mantenciones es la segunda vertical que lo necesita** (taller lo dejó como su PC-4). Si no se extrae a tiempo, `man_fotos` copia el patrón de `tal_fotos` | Evitar dos implementaciones de subida de imágenes |
| P-6 | kit UI | Componentes React del kit para la app de terreno (botones de 44×44, lista de checklist con radios, cámara/subida) | `hefesto/laravel-ui` no tiene React |
| P-7 | `comun` / `clientes` | Punto de extensión ARCOP por vertical: `AportaDatosDelTitular` y `EvaluaSupresion` (veto) — mismo pedido P-3 de reservas | Exportar visitas/informes del titular y vetar supresión con visitas abiertas |
| P-8 | `importador` | Fuente `FilaD1Sites` (`mantenciones(owner, data, revision)`, `db/schema.ts:2`) — mismo pedido P-10 de reservas | El MVP existe en dos variantes |
| P-9 | `agenda` | Bypass de jornada y pasado solo para el importador (mismo P-4 de reservas) | Visitas históricas |
| P-10 | auth de plataforma | Guard de staff para superficie fuera de VPN con MFA obligatoria y sesión acotada | App de terreno (§4.9). Si la plataforma no lo da, la app de terreno queda tras VPN y se pierde su valor |

---

## 6. Permisos, roles y tenant

Roles: Dueño y Encargado (U2) más **`coordinador`** = Encargado (se reutiliza el rol, no se crea), y un rol nuevo
**`tecnico`** [D-5] (equivale al `profesional` de reservas y al `mecanico` del taller; se pide unificar como «rol
operativo ligado a `Recurso`» cuando haya tres).

| Permiso (`mantenciones.`) | Dueño | Encargado/coordinador | Técnico |
|---|---|---|---|
| ver equipos | ✓ | ✓ | solo los de sus visitas o por QR con sesión |
| crear/editar equipos, plantillas, técnicos | ✓ | ✓ | — |
| agendar / cancelar visita | ✓ | ✓ | — |
| iniciar, checklist, informe, materiales, fotos, cerrar | ✓ | ✓ | solo visitas propias (`recurso_id` ligado a su usuario) |
| ver contacto del cliente | ✓ | ✓ | según `terreno_ve_contacto` (dirección y teléfono del contacto para llegar) |
| abrir incidente | ✓ | ✓ | ✓ (en equipos que atiende) |
| resolver incidente | ✓ | ✓ | solo los de su visita o asignados |
| descartar incidente, cambiar estado de equipo | ✓ | ✓ | — |
| emitir/rotar QR, imprimir etiquetas | ✓ | ✓ | — |
| ajustes, exportar/suprimir (ARCOP) | ✓ | — | — |

- La policy del técnico filtra **en la consulta** (`recurso_id IN recursos del usuario`), no solo en la vista.
- Tenant: isla = un tenant (`TenantFijo`, PC §3.1). `tenant_id` en toda `man_*`, `TenantScope` y policies que comparan
  tenant. En Postgres, RLS como defensa adicional. El tenant nunca sale de la URL, el cuerpo ni una cabecera; tampoco del QR.

---

## 7. Seguridad

### 7.1 Tabla de vectores

| Vector | Control (requisito del plan) |
|---|---|
| IDOR staff | Rutas por ulid; policy + `TenantScope`; técnico solo lo propio por consulta. Test: técnico pide visita ajena → 404 |
| IDOR por número | `numero` de visita e `INF-n` nunca son clave de ruta |
| Enumeración por QR | Token de 32 bytes aleatorios (`random_bytes`, base64url), solo su sha256 en BD; búsqueda por hash; respuesta 404 uniforme para token inexistente o revocado; throttle `30/min` por IP en `/e/{token}` y `/v/{token}` |
| Inyección | Eloquent con bindings; búsquedas por hash; sin SQL crudo con entrada; textos escapados en Blade/React; nada en `dangerouslySetInnerHTML`; CSV con prefijo `'` en celdas que empiezan con `= + - @` |
| Asignación masiva | `$fillable` cerrados; Data classes de entrada por acción |
| CSRF | Token XSRF de Laravel en Inertia y Filament; ninguna mutación por GET |
| Carreras | Candado de `agenda` al agendar; `lockForUpdate` sobre la visita al cerrar; idempotencia en cerrar, foto y punto |
| PDF | dompdf sin recursos remotos ni PHP embebido (pedido PC-7 del taller); imágenes solo desde disco privado |
| SSRF | El módulo no hace salidas HTTP; ningún ajuste admite URL |
| Logs | Sin PII: ulids y números sí; nombres, teléfonos, receptor, notas y resolución nunca |

### 7.2 QR: qué ve quien escanea
- **QR del equipo** (etiqueta física): `https://<isla>/e/{token}`.
  - **Con sesión de staff** con permiso sobre el equipo: redirige a la ficha (panel o `/terreno`).
  - **Sin sesión**, con `ficha_publica_qr = minima` (omisión): página estática sin PII con nombre comercial del emisor,
    código y nombre genérico del equipo (`codigo`, `categoria`), estado operativo en texto y fecha de la última
    mantención, más el botón «Soy técnico: ingresar». **No** muestra cliente, ubicación, marca, modelo, serie,
    incidentes, informes ni fotos [D-10]. Con `ninguna`: solo el botón de ingreso.
  - Rotar el token (etiqueta perdida o equipo cambia de dueño) revoca el anterior.
- **QR del informe** (en el PDF): `https://<isla>/v/{token}` (pedido P-3). Sin sesión muestra: número `INF-n`, fecha
  de emisión, código del equipo, resultado (completada/observada) y el **sha256 del PDF** para comparar con el papel.
  No muestra nombres, cliente, checklist ni fotos, y no descarga el PDF. Con sesión de staff, enlaza al documento.
- El MVP no tenía vista pública: esta ficha mínima es nueva y apagable.

### 7.3 Fotos de terreno
- Subida por multipart (no `data:` base64 en JSON). Validación en el servidor, nunca en el cliente:
  `DecodificadorAcotado::preparar($bytes, maximoPixeles: 16_000_000, maximoBytes: 8 MiB)` de `hefesto/laravel-shared`
  (MIME por contenido: JPEG, PNG, WebP; sin SVG/HEIC; re-codifica y **quita EXIF/GPS**; devuelve sha256). Según la
  spec del taller está en la rama `plan/hefesto-laravel-shared` **[SV en tag publicado]**.
- Disco privado `mantenciones/{tenant}/{visita}/{ulid}.{ext}`, nombre generado (el nombre original solo como
  descripción, truncado y escapado). Miniatura generada en el servidor. Se sirve por ruta con policy y URL temporal.
- Tope 8 por visita (M10), solo en `en_curso`. Borrar = marca `eliminada_en` con actor (evidencia), y el archivo se
  borra a los 30 días o al cerrar si la foto no quedó en el informe [D-11].
- Escaneo antivirus: fuera de v1 (re-codificar ya destruye políglotas). Anotado como riesgo.

### 7.4 Recepción del cliente
El MVP registra nombre de quien recibe y una casilla marcada por el propio técnico (`domain.ts:20`). Se mantiene igual
(evidencia simple), con `aceptacion_registrada_por` = usuario técnico, fecha y sha256 del borrador del informe que se
mostró (`vistaPrevia`). No es firma electrónica (no-meta). En pantalla: «Registro de recepción, no firma».

---

## 8. Ley 21.719

### 8.1 Inventario y base de licitud

| Dato | Titular | Dónde | Base de licitud | Cifrado |
|---|---|---|---|---|
| Nombre/razón social, RUT, dirección del cliente | cliente (persona natural o contacto de empresa) | `cli_clientes` | ejecución de contrato | pieza (`CifradoCast` + hash) |
| Contacto: nombre, correo, teléfono | persona de contacto de la empresa cliente | `cli_contactos` | interés legítimo del contrato B2B (coordinar visitas) | pieza |
| Ubicación del equipo, notas | cliente | `man_equipos` | ejecución de contrato | `CifradoCast` |
| Nombre de quien recibe y nota | tercero (conserje, encargado) | `man_visitas` | interés legítimo (prueba de la prestación) | `CifradoCast` |
| Fotos de terreno | puede captar personas, patentes, interiores | `man_fotos` | ejecución de contrato (evidencia del trabajo) | archivo privado; sin EXIF/GPS |
| Instrucciones, trabajo, notas, motivos, resolución de incidentes | cliente / técnico | `man_*` | ejecución de contrato | `CifradoCast` |
| Nombre, especialidad, teléfono, usuario del técnico | trabajador | `age_recursos`, `man_tecnicos` | contrato de trabajo | teléfono cifrado |
| Actor de cada transición | trabajador | `com_transiciones` | interés legítimo (trazabilidad) | ids, sin nombre |

### 8.2 Minimización
- RUT opcional (el MVP no lo pide). Sin geolocalización del técnico.
- El técnico ve solo sus visitas; el contacto del cliente solo si `terreno_ve_contacto`.
- Aviso fijo en la pantalla de fotos: «No fotografíe personas ni documentos; encuadre solo el equipo».
- Listas paginadas (25); no existe el «dame todo el estado» del MVP.
- QR sin PII (§7.2).

### 8.3 Cifrado y seudonimización
`CifradoCast` (no `EncryptedSeguro`, que devuelve el crudo si no descifra; PC §2). `com_transiciones.motivo` cifrado
(PC). `activity_log` sin PII. No hay servicios externos en v1: nada sale de la isla. Si en el futuro se envía el
informe por WhatsApp (R7), viaja el enlace de verificación, nunca el PDF ni nombres.

### 8.4 Exportación y supresión (ARCOP)
- Exportación (P-7): por cliente, sus equipos, visitas (fecha, tipo, estado, checklist, trabajo, recepción), incidentes
  y los PDF de informes emitidos. Para un **contacto**, solo sus datos de `cli_contactos` y las visitas donde figure como
  receptor (búsqueda por nombre exacto no es posible cifrado: se exporta lo enlazado por id).
- Supresión del cliente: veto mientras tenga visitas `programada` o `en_curso` [D-13]. Sin veto, `PropagaSupresion`:
  ubicación, notas, instrucciones y `recibido_por` → nulos; fotos borradas; equipos quedan con `cliente_id` hacia el
  cliente anonimizado por la pieza. Los informes emitidos conservan la instantánea **seudonimizada** (PC §6, D2).
- Supresión de un técnico (ex trabajador): se anonimiza `man_tecnicos` y el nombre del recurso; las transiciones
  conservan el id.
- Rectificación: la hace `clientes`; mantenciones no copia PII de cliente fuera del snapshot del informe.

### 8.5 Conservación (comando `mantenciones:retencion`, diario) [D-11]

| Dato | Plazo | Acción |
|---|---|---|
| Visitas cerradas, informes y sus fotos | 5 años desde `finalizada_en` (`conservacion_informes_anios`), como evidencia de servicio y garantía | anonimizar textos y receptor, borrar fotos; el PDF se conserva seudonimizado |
| Fotos eliminadas o no incluidas en informe | 30 días | borrar archivo |
| Visitas canceladas | 24 meses | anonimizar motivo |
| Incidentes cerrados | igual que la visita de origen; los manuales, 5 años | anonimizar textos |

El plazo de 5 años es decisión de producto, no obligación legal verificada **[SV]**.

### 8.6 Registro de tratamiento
Finalidad: «Gestionar el parque de equipos de clientes, programar y ejecutar visitas técnicas y emitir informes de
servicio». Mecanismo: el que adopte `clientes`/Cumplimiento (`privacidad:rat` de `laravel-shared` o `#[Tratamiento]`
de `feature/registro-21719`). Criterio de F4: el registro lista los campos cifrados de `man_*` con base y plazo, sin `FALTA`.

---

## 9. Accesibilidad y rendimiento

### 9.1 WCAG 2.2 AA
- **Terreno**: áreas táctiles **44×44** (regla de terreno); botones de resultado del checklist como grupo de radios
  nativos (`fieldset`/`legend` con la etiqueta del punto) con texto «Cumple / No cumple / No aplica», nunca solo color;
  el campo de nota del «No cumple» aparece enlazado con `aria-describedby` y su error en texto.
- Foco al `h1` en cada cambio de pantalla; `aria-live="polite"` para «Foto subida», «Punto guardado» y errores de red
  («Sin conexión: no se guardó. Reintentar»). Foco visible no tapado por la cabecera fija (`scroll-margin-top`).
- Subida de fotos con `<input type="file" accept="image/*" capture="environment">` etiquetado; alternativa sin cámara.
- Modales (confirmar cierre, cancelar) atrapan foco y cierran con `Esc`. `prefers-reduced-motion` sin transiciones.
- Contraste 4.5:1 y 3:1 en claro y oscuro (sol directo: modo claro de alto contraste por omisión en terreno).
- Panel: agenda con alternativa en lista; sin arrastrar y soltar (no hay reprogramación).
- QR público: página de una columna, texto ≥16 px, legible con lector de pantalla.
- Verificación: Playwright + axe en ambos modos, recorrido por teclado de cierre de visita, capturas escritorio y móvil.

### 9.2 Uso sin conexión (decisión)
El MVP **no** funcionaba sin conexión [V §2.1]. v1 tampoco: la app de terreno es en línea, con tolerancia a cortes
(cada acción es idempotente por `clave_idempotencia`; el formulario conserva lo escrito en memoria y ofrece
reintentar; las fotos se suben de a una y se reintentan) [D-9]. Offline real va en F6 con el preset `terreno` [V
existe en develop: cola IndexedDB cifrada AES-GCM, service worker que no cachea API ni PII,
`presets/terreno/archivos/frontend-terreno/README.md`], con estas condiciones: requiere `aegis-control-plane` (según
su `preset.json`), está en TS sin React (adaptarlo a Inertia es trabajo **[SV]**), y la resolución de conflictos
(dos técnicos o coordinador editando la misma visita) debe especificarse antes.

### 9.3 Rendimiento
- LCP < 2,5 s en `/terreno`: la lista del día llega en props iniciales; miniaturas con `width/height`; sin librerías de
  calendario. INP < 200 ms: marcar un punto es una petición pequeña con actualización optimista revertible.
- CLS < 0,1: miniaturas y QR con dimensiones fijas.
- Fotos: el cliente reduce a lado 1600 px antes de subir (ahorra datos móviles; el servidor igual re-codifica).
- Servidor: ficha de equipo con eager loading de visitas e incidentes; vencimientos por índice `(tenant_id, proxima_preventiva)`.
- Presupuesto JS de `/terreno`: ≤ 150 KB gz propios [D-14].

---

## 10. Importación y semilla demo

### 10.1 Mapeador `hefesto-mantenciones` v1
Fuentes: `FilaSupabase` (`hefesto_mantenciones_states.state`), `ArchivoDeRespaldo` (`payload.state ?? payload`,
`transfer.ts:2`) y `FilaD1Sites` (P-8). Antes de mapear se repiten las validaciones de `validateTransfer`: formato y
versión, ids únicos por colección, referencias de equipo a cliente y plantilla, visitas con equipo, técnico, estado,
`id` numérico, duración y hora válidas, resultados de checklist válidos y fotos `data:image/(jpeg|png|webp)`.

| Origen | Destino | Detalle |
|---|---|---|
| `settings` | emisor de `documentos` | |
| `customers[]` | `Cliente` (`tipo=empresa`, `rut=null`, `nombre=name`, `direccion=address`) + `Contacto` (`contact`, `email`, `phone`) | mapeador común; si `contact` vacío, sin contacto |
| `technicians[]` | `Recurso` + `man_tecnicos` (`especialidad`, `telefono`) | sin `user_id`; jornada según P-2/[D-4] |
| `templates[]` | `man_plantillas` + puntos en orden | |
| `assets[]` | `man_equipos`; estado `Operativo→operativo`, `Requiere atención→requiere_atencion`, `Fuera de servicio→fuera_servicio`; criticidad; `interval→intervalo_dias`; `nextDue`, `lastService` | **token QR nuevo** para todos (los QR impresos del MVP dejan de servir; el informe de la corrida lo advierte) |
| `visits[]` | `Cita` (bypass de jornada y pasado, P-9; traslape **sí** se valida entre abiertas) + `man_visitas` (`numero=id`, estado mapeado `Programada→programada`, `En curso→en_curso`, `Completada→completada`, `Observada→observada`, `Cancelada→cancelada`) + puntos + materiales | |
| `photos[]` | `man_fotos`: decodificar base64, pasar por `DecodificadorAcotado` (re-codifica y quita EXIF); la que falle se **rechaza** en el informe con índice, nunca el contenido | |
| visitas cerradas | **no** se emite informe retroactivo por omisión; `--emitir-informes` los emite con fecha de `finishedAt` [D-15] | |
| `history[]` | `com_transiciones` (`actor_rol='importado'`, texto cifrado como motivo) | |
| `incidents[]` | `man_incidentes` (`Abierta→abierto`, `Resuelta→resuelto`) | |
| `audit[]` | `activity_log` `log_name='importado'` con `action` y `reference`, **sin** `detail` ni `actor` (§2.5-4) | |

- Numerador de visitas = `max(numero) + 1`. Segunda corrida: 0 creados. Cuadratura: conteos por colección y Σ`labor` y
  Σ`materials.qty×cost` antes = después, al peso.
- El seed de `mantenciones-odoo/seed/mantenciones.state.json` tiene el mismo formato y versión que el MVP [V: `format`
  `hefesto-mantenciones`, `schemaVersion` 1; 3 clientes, 3 técnicos, 3 plantillas, 5 equipos, 2 visitas, 1 incidente]:
  sirve como fixture del test del importador.
- Datos reales: solo con `--aprobacion` o `--seudonimizar` (PC §7). Hoy no hay datos reales en el MVP [V inventario §3.3].

### 10.2 Semilla demo (`mantenciones:demo`)
Forma de `seed()`: 3 clientes empresa, 3 técnicos, 3 plantillas (climatización, CCTV, general), 5 equipos con
vencimientos repartidos (vencido, hoy, en 3, 7 y 12 días), una visita programada hoy y una en curso urgente con un
incidente. Nombres con el Faker `ChileProvider` del núcleo, correos `@demo.invalid`, teléfonos nulos, sin el correo ni
el teléfono comercial del seed del MVP. Se niega a correr en `production` salvo `--forzar-demo` sobre tenant demo.

---

## 11. Fases de entrega

Cada fase: plan sellado en `.superpowers/minimax/mantenciones-<fase>/plan.md`, TDD, PHPStan nivel 8,
`vendor/bin/pest tests/Generador/Modulos/Mantenciones`, verificación con `verificar.sh`, `red-team-fuzzer` y
`universal-pattern-detector --with-semgrep` sobre el diff. Lo que toca concurrencia corre en MariaDB y Postgres.

| Fase | Contenido | Depende de | Criterio de aceptación verificable |
|---|---|---|---|
| **F0** | Confirmar `comun`, `clientes`, `agenda`, `documentos` en develop y P-1, P-2 resueltos | PC 1–7 | Checklist con commit de cada pieza; sin eso F1 no se sella |
| **F1** Dominio | Migraciones `man_*`, dos máquinas (validan con `hefesto_statemachine_check`), modelos, Actions (`AgendarVisita`, `IniciarVisita`, `MarcarPunto`, `GuardarInforme`, `AgregarMaterial`, `CerrarVisita`, `CancelarVisita`, `AbrirIncidente`, `ResolverIncidente`, `DescartarIncidente`, `AgregarNota`), policies, outbox, `mantenciones:vencimientos` | F0 | M1–M20 como tests Pest con valores del MVP: 09:30 traslapa con la de 09:00 (90 min) y 10:30 cabe; 480 máx.; preventiva cerrada mueve `proxima` a hoy+90; correctiva no la mueve; «No cumple» abre incidente y pasa a observada; cerrar sin recepción falla; editar informe tras cerrar falla; resolver último incidente devuelve a operativo y `fuera_servicio` no cambia; test concurrente: 10 procesos agendan al mismo técnico a la misma hora → 1 éxito; técnico sobre visita ajena → 404; sin tenant → 0 filas; idempotencia de `CerrarVisita` (dos llamadas = un cierre, un juego de incidentes) |
| **F2** Panel | Recursos y agenda Filament, Shield, rol `tecnico`, QR de equipo (emitir, rotar, hoja de etiquetas), ficha pública mínima `/e/{token}` | F1 | Tests Livewire por acción y rol; `/e/{token}` sin sesión no contiene cliente, ubicación ni serie (test que busca esos valores en el HTML); token inexistente y revocado → 404 idéntico; throttle 429; capturas claro/oscuro, escritorio y móvil; `revisor-a11y` sin hallazgos AA; sin PII en `activity_log` (test que recorre) |
| **F3** Informe y fotos | Tipo `informe_visita`, vista Blade, emisión al cerrar, `/v/{token}`, `man_fotos` o pieza `archivos` | F1, `documentos`, P-3, P-5 | PDF emitido con `pdf_sha256` que coincide al servir; `/v/{token}` muestra hash y no nombres; foto con EXIF GPS sale sin EXIF (test con fixture); PNG con PHP incrustado / SVG / HEIC rechazados; novena foto rechazada; foto ajena → 404 |
| **F4** Datos | Mapeador, `mantenciones:demo`, aportes ARCOP (P-7), `PropagaSupresion`, `mantenciones:retencion`, registro de tratamiento | F1, F3, `importador` | Seed del MVP y del `-odoo` importados con conteos exactos y cuadratura; 2.ª corrida 0 creados; foto inválida rechazada en el informe sin escribir su contenido; export de cliente trae visitas e informes; supresión con visita abierta → veto; sin ella → textos nulos y fotos borradas; retención con `travelTo` + 5 años; registro sin `FALTA` |
| **F5** Terreno | App Inertia `/terreno`, Data classes y tipos generados, guard fuera de VPN con MFA (P-10), cámara, reintentos | F1–F3, P-6, P-10, **parada con César** | Feature: técnico no ve visitas ajenas; Data sin campos de otros; `tsc --noEmit`; Playwright E2E del cierre completo en viewport móvil + axe; prueba de corte de red (petición abortada y reintento no duplica); LCP/INP/CLS medidos; `/security-review` |
| **F6** (después) | Offline con preset `terreno`; portal del cliente (U7); materiales desde inventario | spec aparte | fuera de este documento |

---

## 12. Riesgos abiertos

- **R1** Dependencia total de PC; si cambian nombres, se ajusta §5.
- **R2** La app de terreno fuera de VPN (P-10) es una superficie de staff expuesta. Sin guard dedicado con MFA, queda
  tras VPN y pierde valor.
- **R3** Sin offline en v1: sótanos y salas técnicas sin señal son el caso normal del rubro. Puede ser bloqueante
  comercial; F6 lo resuelve.
- **R4** `DecodificadorAcotado` sin tag publicado **[SV]**: bloquea F3.
- **R5** Fotos pueden contener datos de terceros (personas, documentos sobre un escritorio). El aviso no lo impide.
- **R6** Re-etiquetar todos los equipos tras importar (tokens nuevos) es trabajo en terreno para el cliente.
- **R7** Tres roles operativos parecidos (`tecnico`, `profesional`, `mecanico`) en tres specs: unificar antes de que
  existan dos en develop.
- **R8** `presets/esquema.json` con `mariadb` por omisión contra «Hefesto usa Postgres» **[SV hoy]**.

## 12-bis. Decisiones tomadas sin consultar (César puede revertirlas)

1. **D-1** Islas de mantenciones con `db: postgres`.
2. **D-2** Encendido por el derecho `modulo.mantenciones`, con respaldo `mantenciones.habilitado`; la app de terreno con
   `mantenciones.terreno.habilitado`.
3. **D-3** Equipos en tabla propia `man_equipos`, no compartida con `arr_equipos`.
4. **D-4** Si `agenda` no acepta recursos sin jornada, los técnicos reciben jornada 00:00–23:59 los 7 días.
5. **D-5** Rol nuevo `tecnico`; la app de terreno va por el túnel público con guard de staff, MFA obligatoria y solo ese rol.
6. **D-6** La ubicación del equipo se cifra (puede revelar domicilio de una persona natural).
7. **D-7** Una visita solo se inicia el día agendado o después (el MVP permitía iniciarla cualquier día).
8. **D-8** Se agrega `descartar` a los incidentes (el MVP solo resuelve).
9. **D-9** v1 sin uso offline, con idempotencia y reintentos; offline en F6 con el preset `terreno`.
10. **D-10** El QR del equipo sin sesión muestra una ficha mínima sin PII (apagable con `ficha_publica_qr = ninguna`).
11. **D-11** Conservación: informes y fotos 5 años; fotos descartadas 30 días; canceladas 24 meses.
12. **D-12** Sin reprogramación en v1 (como el MVP): cancelar y agendar otra.
13. **D-13** No se suprime un cliente con visitas programadas o en curso.
14. **D-14** Presupuesto JS de `/terreno` ≤ 150 KB gz propios.
15. **D-15** El importador no emite informes retroactivos salvo con `--emitir-informes`.
16. **D-16** Motivo de cancelación y resolución con mínimo de 10 caracteres (crate); los importados más cortos se conservan.
17. **D-17** La recepción sigue siendo nombre + casilla registrada por el técnico (evidencia simple), con hash del borrador mostrado.
18. **D-18** Los QR impresos del MVP no se migran: todos los equipos importados reciben token nuevo.

## 13. Sin verificar
- `presets/esquema.json` de develop hoy (lo cito de la spec de reservas).
- Tag publicado de `DecodificadorAcotado` en `hefesto/laravel-shared`.
- Que el número móvil del `settings` del seed sea real y que los `+56 9 5555 03xx` no existan.
- Que las demos de ChatGPT Sites sigan publicadas.
- Integración del preset `terreno` (TS sin React, requiere `aegis-control-plane`) con Inertia.
- Plazo legal aplicable a informes de servicio (5 años es decisión de producto).
- El throttle de login compartido detrás de Traefik: deducido del código, no probado.
- Firmas finales de `agenda`, `documentos` y ARCOP: PC es borrador.
- No ejecuté suites, builds ni Docker; no hice `git fetch`.
