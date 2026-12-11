# Catálogo funcional de 6 apps Hefesto (starter Next/vinext)

Fecha 2026-12-06. Solo lectura. Medido sobre `origin/main` (tras `git -C <copia> fetch -q`), no sobre las copias locales. Nada se ejecutó (sin builds, docker ni tests); lo afirmado sale de leer archivos. Datos personales: solo nombres de campo.

| App | Remoto | HEAD origin/main | Estado | Dominio |
|---|---|---|---|---|
| hefesto-arriendos-supabase-odoo | Hefesto-spa/... | 62babb5 | activo | arriendo de bienes, garantías, cobros |
| hefesto-cotizaciones-supabase-odoo | Hefesto-spa/... | 171c304 | activo | cotizaciones/propuestas comerciales |
| hefesto-reservas-supabase-odoo | Hefesto-spa/... | 4b7e862 | activo | agenda de servicios, abonos, lista de espera |
| hefesto-soporte-supabase-odoo | Hefesto-spa/... | 5807566 | activo | mesa de ayuda, SLA, bolsa de horas |
| hefesto-taller-v2.1-supabase-odoo | Hefesto-spa/... | 3715f69 | activo | taller (órdenes de trabajo) + módulo Odoo propio |
| hefesto-pos-source | Hefesto-spa/... | 9874d8d | ARCHIVADO | punto de venta demo (D1/Workers) |

Convención de lectura: `archivo:línea` cita `origin/main`. Gran parte del TypeScript está minificado en pocas líneas largas; en esos casos la cita es línea más nombre de función o constante.

---

## 1. Núcleo común (lo que hacen las 5 apps supabase-odoo igual; el POS difiere y se marca)

### 1.1 Arquitectura de datos (la decisión que más pesa en el IR)

Las cinco apps supabase-odoo **no tienen modelo relacional**: todo el negocio es **un único documento JSON por instancia** (`state`), con control de concurrencia optimista por `revision`. Las "entidades" (clientes, reservas, tickets...) son arreglos dentro de ese documento, con `id` string. Fuente (reservas; las otras son gemelas):

| Aspecto | Hoy | Archivo:línea (reservas) |
|---|---|---|
| Persistencia SQLite | tabla `workshop(id=1, data TEXT, revision INT)` + `sessions(token, expires)` | `portable/storage.mjs:2` |
| Persistencia Supabase | `hefesto_<kit>_states(workshop_id PK, state jsonb, revision bigint, updated_at)` + `hefesto_<kit>_sessions(workshop_id, token_hash, expires)` con RLS activada y `revoke` a `anon/authenticated`; solo `service_role` | `supabase/migrations/202610130001_hefesto_taller.sql:4-24` |
| Persistencia en Next (ruta no portable) | drizzle/SQLite, tabla `owner PK, data TEXT, revision INT` (nombre de tabla distinto por kit) | `db/schema.ts:2`, `app/api/service/route.ts:8-10` |
| Multi-instancia | `WORKSHOP_ID` (regex `^[a-zA-Z0-9_-]{1,80}$`); una instancia = un negocio; no hay multi-tenant dentro de la app | `portable/storage.mjs:3` |
| Concurrencia | `UPDATE ... WHERE revision=?`; el cliente manda `revision`; conflicto devuelve 409 "Hay cambios recientes. Recarga antes de continuar." | `portable/server.mjs:32`, `route.ts:10` |
| API | un solo endpoint `GET/POST /api/service`; el POST recibe `{revision, action:{type,...}}` y ejecuta `mutate(state, action, actor)` (patrón comando); tope 500 000 bytes (413) | `portable/server.mjs:32` |
| Auditoría | cada mutación hace `audit.unshift({id,date,actor,action,reference,detail})` en el mismo documento | `lib/domain.ts:32` |
| Historial por registro | `history[]` anidado en la reserva/ticket (texto libre con fecha) | `lib/domain.ts:17` |
| Dinero | enteros CLP sin decimales (`Number.isSafeInteger`), formato `Intl es-CL CLP` | `lib/domain.ts:2,12` |
| Fecha/zona | `America/Santiago` (`today()`), fechas `YYYY-MM-DD`, horas `HH:MM`, ISO para marcas de tiempo | `lib/domain.ts:1,13-14` |
| Validadores | `check(ok,msg)` lanza Error con mensaje en español; `str(v,max)` trunca; `num(v,min,max)` entero seguro | `lib/domain.ts:10-12` |
| IDs | `crypto.randomUUID()` salvo folios secuenciales (reservas: `Math.max(1000,...)+1`) | `lib/domain.ts:17,21` |
| Datos demo | `seed()` crea datos de ejemplo con `demo:true`; el servidor portable arranca con colecciones vacías y `demo:false` | `portable/server.mjs:18` |
| Formato de transferencia | `{format:'hefesto-<kit>', schemaVersion:1, ...colecciones}`; `validateTransfer` revisa ids únicos, referencias cruzadas, enteros, formato fecha/hora, saldo de pagos | `lib/transfer.ts:2` |

Consecuencia para Laravel: el IR v1 debe **normalizar** esos arreglos en tablas (`entities[]`), porque el JSON-blob no existe en el scaffold; `revision` pasa a ser `updated_at`/lock optimista o columna `revision` por registro; `audit` pasa a `auditable: true`; `history[]` a una tabla hija. Cada colección que hoy no tiene FK explícita (solo `customerId`, `serviceId`...) queda como `relations[]`.

### 1.2 Autenticación (cómo es hoy)

Dos mecanismos coexisten en el mismo repo; ninguno es de usuarios reales:

| Mecanismo | Detalle | Archivo:línea |
|---|---|---|
| Portable (producción prevista) | Una **contraseña única de administración** `ADMIN_PASSWORD` (mínimo 16 caracteres), comparada con `scrypt` + `timingSafeEqual`; el valor se borra de `process.env` tras arrancar | `portable/server.mjs:14,16,27,39` |
| Sesión portable | Cookie `hefesto_session`, `HttpOnly; SameSite=Strict; Path=/; Max-Age=43200` (12 h), `Secure` si `COOKIE_SECURE`; el token (32 bytes) se guarda solo como SHA-256; limpieza de expiradas en cada login | `portable/server.mjs:23,27` |
| Límite de intentos | 10 intentos por IP en 15 min, luego 429 "Demasiados intentos. Intenta en 15 minutos." (el mapa vive en memoria) | `portable/server.mjs:27` |
| CSRF | toda petición no GET exige cabecera `Origin` igual a `PUBLIC_ORIGIN` (403 "Origen no permitido") | `portable/server.mjs:26` |
| Cabeceras | CSP con nonce por petición, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, HSTS si seguro | `portable/server.mjs:21` |
| Pantalla de acceso | HTML inline propio con un solo campo "Contraseña"; título "Acceso · Hefesto <Kit>"; error en `role="alert"` | `portable/server.mjs:38` |
| Next (heredado del starter OpenAI Sites) | `getChatGPTUser()` lee cabeceras `oai-authenticated-user-id/-email/-full-name`; redirige a `/signin-with-chatgpt`; el actor de la auditoría es el correo de ese usuario | `app/chatgpt-auth.ts:11-40`, `route.ts:9-10` |
| Actor de auditoría en portable | texto fijo `'Administrador local'` | `portable/server.mjs:32` |

No hay usuarios, roles, permisos, MFA ni recuperación. `catalogo.yaml:37` declara `acceso_hefesto: pendiente`. En Laravel esto se reemplaza por el acceso del scaffold (usuarios + Filament Shield + MFA propios del árbol base, según `scaffold-generar.md` §3); **los roles no existen hoy**, hay que definirlos (propuesta en sección 5).

### 1.3 Flujos transversales (idénticos en los cinco)

| Flujo | Qué hace | Dónde |
|---|---|---|
| Carga y sincronía | `load()` pide `/api/service`; 401 con cabecera `X-Hefesto-Login` redirige a `/login`; 409 recarga | `app/page.tsx:9,14` |
| Enviar acción | `send(action)`: bloquea la UI (`busy`), manda `revision`, muestra toast de éxito o error del servidor | `app/page.tsx:14` |
| Navegación | menú lateral con páginas (Resumen/Agenda/etc. según app), cabecera "Espacio de trabajo > página", cajón de detalle (drawer) por registro, modales de alta | `app/page.tsx:25,39` |
| Cierre de sesión | `POST /api/logout` borra la sesión y la cookie | `portable/server.mjs:31` |
| Salud | `GET /health` devuelve `{status,version,uptime_s}` sin sesión | `portable/server.mjs:25` |
| Bitácora de peticiones | una línea JSON por petición: id, método, ruta, estado, ms; `X-Request-Id` propagado | `portable/server.mjs:36` |
| Página Portabilidad | tarjetas: Respaldo completo (JSON), CSV/auditoría, instrucciones de Odoo | `app/page.tsx:36` (reservas), `:33` arriendos, `:35` cotizaciones |
| Imprimir | `window.print()` sobre una vista imprimible (ficha, informe, propuesta) | `app/page.tsx` |

### 1.4 Exportaciones y respaldos comunes

| Exportación | Formato | Disponibilidad | Notas |
|---|---|---|---|
| "Exportar JSON" / "Respaldo completo" | `{format:'hefesto-<kit>', version:1, exportedAt, state}` descargado vía `Blob` (`download=name`) | las 5 | contiene datos personales completos |
| "Exportar auditoría" | descarga de `audit[]` | cotizaciones, reservas, soporte; **no aparece en arriendos** | confirmar en sección de cada app |
| "Imprimir ..." | PDF por impresión del navegador (ficha, informe, propuesta) | arriendos, cotizaciones, reservas ("Imprimir ficha"), soporte ("Imprimir informe") | no hay generación de PDF en servidor |
| `.ics` | archivo de calendario por cita | reservas (`docs/INSTALACION.md`, sección Flujo) | sin sincronización |
| CSV para Odoo | `python3 migration/prepare_odoo.py respaldo.json salida` | las 5 (cada una con sus columnas) | solo offline; test prohíbe cualquier conexión (`tests/odoo-csv.test.mjs`) |
| CLI de transferencia | `node portable/tools/transfer.mjs validate|import|export <archivo>`; import **rechaza sobrescribir** una instancia con datos | las 5 | `portable/tools/transfer.mjs:5-10` |
| Respaldo de infraestructura | `scripts/respaldar.sh` / `restaurar.sh`: `data.tar.gz` + `SHA256SUMS` + `manifest.json` (cinco claves, status completed), el `.env` solo viaja como nombres de variable; restauración rechaza manifiesto inválido y destino no vacío | las 5 | `tests/backup_restore.bats`, `tests/respaldo.test.mjs` |

### 1.5 Integración con Odoo: común

Ninguna app tiene integración viva. `prepare_odoo.py` es un exportador offline de CSV (`utf-8-sig`) + `respaldo_completo.json` + `LEEME.txt`, con IDs externos prefijados `hefesto_<entidad>_<id>` (para que Odoo reimporte sin duplicar). Los CSV se numeran (`01_clientes.csv`...) con "clientes primero". El único mapeo a modelos Odoo concretos está documentado para **soporte** (`docs/ODOO-MIGRACION.md`: `project.task`, `res.partner`, `account.analytic_*`, `mail.message`, módulo `hefesto_soporte.procedure`) y existe código real solo en **taller** (`odoo/hefesto_taller/**`). El addon/importador XML-RPC de soporte vive en otro repo privado (`hefesto-soporte-odoo`), sin PR ni `develop`.

### 1.6 Qué es idéntico y qué cambia (medido)

129 de 158 rutas comunes entre reservas y soporte tienen blob idéntico (diag-b2). Idéntico: `components/ui` (shadcn), `next.config`, `vite.config`, `package.json`, `portable/*` (salvo nombres), `scripts/*`, `lib/connector-*`, `app/chatgpt-auth.ts`, `hooks/`, tests de CI/contraste/imagen/despliegue/catálogo/respaldo/scripts. Cambian: `lib/domain.ts`, `app/page.tsx`, `db/schema.ts` (solo nombre de tabla), `drizzle/*`, `lib/transfer.ts` (validador), `migration/prepare_odoo.py`, `docs/`, `catalogo.yaml`, tests de dominio. Defecto compartido: servicio Coolify, migración y variable se llaman `taller` en todas (`catalogo.yaml:25`), y `package.json` name es `site-creator-vinext-starter`.

### 1.7 Tests comunes (se convierten en pruebas de plataforma, no de dominio)

| Test | Afirma | Equivalente Laravel |
|---|---|---|
| `tests/portable.test.mjs` "portable login, auth, mutation and revision" | login con contraseña, rechazo sin sesión, mutación incrementa `revision`, conflicto 409 | Pest: login OK/KO, ruta protegida 302, bloqueo optimista (`updated_at`/`revision`) |
| `tests/esquema-supabase.test.mjs` | migración crea 2 tablas, RLS activa, sin grants públicos | Pest: tablas con `tenant_key`, política sin acceso anónimo |
| `tests/contraste.test.mjs` | texto 4,5:1 y bordes/foco 3:1 | se cubre con el revisor a11y del scaffold |
| `tests/odoo-csv.test.mjs` | `prepare_odoo.py` sin conexión, declara offline, exporta >=4 CSV + JSON + LEEME, no imprime secretos | Pest sobre el exportador CSV Laravel (mismos nombres de archivo) |
| `tests/respaldo.test.mjs`, `backup_restore.bats` | contrato de respaldo (manifest, checksum, destino vacío) | ya lo cubre la infraestructura de respaldo de Hefesto; no reimplementar |
| `tests/catalogo.test.mjs`, `despliegue`, `ci`, `imagen`, `scripts` | contrato de repo/CI/despliegue del kit | no se portan (el scaffold trae su propio CI) |

---

## 2.1 Arriendos (hefesto-arriendos-supabase-odoo)

<!-- arriendos -->

Fuente: origin/main de Hefesto-spa/hefesto-arriendos-supabase-odoo. Abreviaturas: D = lib/domain.ts, P = app/page.tsx, T = lib/transfer.ts, S = app/api/service/route.ts, PY = migration/prepare_odoo.py. Casi toda la lógica está minificada en pocas líneas largas; se cita línea y función. Todas las acciones se ejecutan dentro de `mutate` (D:12-26), una cadena if/else por `a.type`.

### A. Resumen del dominio

Administración privada (un solo administrador por instancia, sin roles) de arriendo de equipos físicos individuales (herramientas, equipos de eventos): clientes, inventario por código único, disponibilidad por días completos, reservas, entrega con acta, devolución con condición, cargos acordados, cobros y devoluciones de dinero manuales (la app no procesa pagos), garantía separada del ingreso, ficha imprimible y respaldo JSON. Moneda CLP sin decimales, zona America/Santiago, sin impuestos ni boletas. Todo el estado (clientes, equipos, arriendos con pagos/cargos/historial embebidos, auditoría, ajustes) vive hoy en UN blob JSON por instancia con control de concurrencia optimista (`revision`); la validación de negocio corre en servidor dentro de `mutate`. Integración Odoo: solo exportación CSV offline; el módulo Odoo no existe.

### B. Entidades y campos

Persistencia hoy: una sola fila por instancia. Tabla `arriendos(owner text PK, data text NOT NULL, revision integer default 0)` en D1/SQLite (db/schema.ts:2, drizzle/0000_warm_prima.sql:1-5); `hefesto_arriendos_states(workshop_id text PK, state jsonb object, revision bigint>=0, updated_at timestamptz)` y `hefesto_arriendos_sessions(workshop_id FK cascade, token_hash, expires bigint, PK(workshop_id,token_hash))` en Supabase (supabase/migrations/202610130001_hefesto_taller.sql:4-16), RLS activado sin políticas, solo service_role. SQLite portable: tablas `workshop(id=1,data,revision)` y `sessions` (portable/storage.mjs:2). Raíz del estado (D:9, seed): `format='hefesto-arriendos'`, `schemaVersion=1`, `demo` bool, `settings`, `customers[]`, `assets[]`, `rentals[]`, `audit[]`. Todas las colecciones son arreglos dentro del JSON: no hay tablas SQL por entidad. IDs: clientes, equipos, pagos, cargos y auditoría usan `crypto.randomUUID()`; arriendos usan número secuencial como string (ver regla R12).

Convención de texto (D:10 `text`): trim y truncado al máximo indicado. Convención numérica (D:10 `num`): entero seguro, mínimo 0 (o el indicado), máximo 100.000.000, error "Número fuera de rango".

**Settings** (objeto único `settings`, D:25)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| name | string(150) | si | "Indica negocio" |
| email | string(150) | no | |
| phone | string(50) | no | |
| address | string(300) | no | |
| terms | string(6000) | no | condiciones por defecto; se copian a cada arriendo al crearlo (D:15) |

**Customer** (`customers[]`, D:13)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid string | auto | |
| name | string(150) | si | "Indica cliente" |
| contact | string(150) | no | persona de contacto |
| rut | string(30) | no | sin validación de dígito verificador ni unicidad |
| email | string(150) | no | sin validación de formato en servidor (solo `type=email` en el navegador, P:43) |
| phone | string(50) | no | |
| address | string(300) | no | |
| notes | string(2000) | no | |

No hay baja ni borrado de cliente. Sin unicidad (ni por nombre ni por RUT).

**Asset / equipo** (`assets[]`, D:14)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid string | auto | |
| code | string(50) | si | único entre equipos ("Código duplicado"); comparación exacta, sensible a mayúsculas |
| name | string(150) | si | |
| category | string(80) | no | solo la UI usa 'Herramientas' / 'Eventos' para el ícono (P:30) |
| brand | string(80) | no | |
| serial | string(100) | no | sin unicidad |
| dailyRate | int CLP | si (num) | 0..100.000.000 |
| deposit | int CLP | si (num) | garantía requerida por arriendo, 0..100.000.000 |
| status | enum | si | Disponible, Mantenimiento, Baja ("Estado inválido") |
| accessories | string(2000) | no | |
| notes | string(2000) | no | |

No hay borrado de equipo; "Baja" lo retira.

**Rental / arriendo** (`rentals[]`, D:15; un equipo por arriendo)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | string numérico | auto | `max(4000,...ids)+1`, secuencial; en T debe cumplir /^\d+$/ |
| customerId | uuid ref | si | referencia a Customer |
| customerSnapshot | objeto | auto | copia de name, contact, rut, email, phone, address, notes al crear (structuredClone); NO se actualiza si se edita el cliente |
| assetId | uuid ref | si | referencia a Asset |
| assetName, assetCode, accessories | string | auto | copia del equipo al crear |
| start, end | fecha ISO yyyy-mm-dd | si | inclusivas; validadas por `date()` (D:10) |
| dailyRate, deposit | int CLP | auto | precio y garantía fijados desde el equipo al crear |
| baseTotal | int CLP | auto | `days(start,end)*dailyRate` |
| status | enum | auto | Reservado, Entregado, Devuelto, Cerrado, Cancelado (D:5 `stages`); "Atrasado" es derivado, no se guarda |
| notes | string(2000) | no | |
| terms | string(6000) | auto | copia de settings.terms |
| payments[] | lista Payment | auto | embebida |
| charges[] | lista Charge | auto | embebida |
| history[] | lista HistoryEntry | auto | embebida, más reciente primero (`unshift`) |
| delivery | objeto | no | receiver, condition, date, recordedBy (D:19) |
| returnRecord | objeto | no | receiver, condition, conditionStatus, date, recordedBy (D:20) |
| closedAt | ISO datetime | no | al cerrar (D:22) |
| reason | string | no | motivo de cancelación (D:23) |

**Payment** (`rentals[].payments[]`, D:17-18; incluye devoluciones de dinero como monto negativo)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid | auto | |
| date | ISO datetime | auto | momento del registro (no editable) |
| kind | enum | si | Arriendo, Garantía |
| amount | int CLP | si | cobro: >=1; devolución de dinero se guarda negativa (`-amount`) |
| method | enum | si en cobro | Transferencia, Efectivo, Tarjeta externa; en devolución se fija 'Devolución manual' |
| reference | string(150) | si | comprobante |

**Charge / cargo acordado** (`rentals[].charges[]`, D:21)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid | auto | |
| amount | int CLP | si | >=1 |
| reason | string(2000) | si | |
| reference | string(2000) | si | referencia del acuerdo con el cliente (el texto no se trunca a 150: usa `text` por defecto) |
| date | ISO datetime | auto | |

**HistoryEntry** (`rentals[].history[]`, D:12 `log`): `date` ISO datetime, `text` string, `actor` string (la semilla no trae actor; la UI muestra 'Demostración' si falta, P:39).

**Delivery** (objeto `rental.delivery`, D:19): receiver string(150) obligatorio, condition string(4000) obligatorio, date auto, recordedBy auto; más el flag `confirmed=true` exigido en la acción pero no guardado.

**ReturnRecord** (objeto `rental.returnRecord`, D:20): receiver string(150) obligatorio, condition string(4000) obligatorio, conditionStatus enum Operativo | Requiere mantenimiento obligatorio, date auto, recordedBy auto.

**AuditEntry** (`audit[]`, D:26): id uuid, date ISO, actor, action (= `a.type`), reference (= `a.id` o ''), detail (`name` o `reason`, 200). Se antepone en cada mutación exitosa; sin límite ni rotación. Nota: las altas de cliente/equipo/arriendo registran reference '' porque `a.id` no viene en la acción.

**Session** (infra, no dominio): `hefesto_arriendos_sessions` (workshop_id, token_hash sha256, expires ms). Cookie `hefesto_session` HttpOnly SameSite=Strict, 12 h (portable/server.mjs:23). Un único ADMIN_PASSWORD (>=16 caracteres, scrypt) sin usuarios (portable/server.mjs:14,27).

Relaciones: Rental.customerId -> Customer.id; Rental.assetId -> Asset.id; Payment/Charge/History/Delivery/ReturnRecord pertenecen a un Rental (embebidos). Integridad referencial solo validada en importación (T:2).

### C. Estados y transiciones

Estados de Rental (D:5): Reservado, Entregado, Devuelto, Cerrado, Cancelado. "Atrasado" = Entregado con `end < today()` (D:8 `late`), solo derivado.

| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| (nuevo) | -> Reservado | acción `rental` (administrador) | D:15 |
| Reservado | -> Entregado (acción `deliver`); -> Cancelado (acción `cancel`, requiere motivo); reprogramar sin cambio de estado (`reschedule`, solo sin cobros) | administrador | D:19, D:23, D:16 |
| Entregado | -> Devuelto (acción `return`); no hay cancelación ni cierre directo | administrador | D:20 |
| Devuelto | -> Cerrado (acción `close`, exige arriendo pagado exacto y garantía en 0) | administrador | D:22 |
| Cerrado | terminal; no admite cobros, devoluciones de dinero ni cargos | n/a | D:17,18,21 |
| Cancelado | terminal; solo admite devoluciones de dinero (`refund`) y notas | n/a | D:18, D:23 |
| Entregado + end<today | "Atrasado" (derivado): bloquea nuevas reservas del equipo, aparece en filtro, resumen y badge rojo | calculado en cada lectura | D:8, D:11, P:21, P:29 |

Estados de Asset (D:14): Disponible, Mantenimiento, Baja.

| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| Disponible | -> Mantenimiento o Baja (editar equipo, solo si no hay arriendo Entregado del equipo) | administrador (`editAsset`) | D:14 |
| Disponible | -> Mantenimiento automático | devolución con `conditionStatus='Requiere mantenimiento'` | D:20 |
| Mantenimiento / Baja | -> cualquier estado, incluida Disponible (cualquier valor del enum al editar) | administrador (`editAsset`) | D:14 |
| Mantenimiento / Baja | no se puede reservar (`availability`: "Equipo no disponible: mantenimiento o baja") | regla | D:11 |

No hay transición automática de Mantenimiento a Disponible; hay que editar el equipo.

### D. Acciones del usuario

El mensaje de éxito es siempre el toast "Cambios guardados" (P:15, 2,5 s); los errores se muestran en un `div role=alert` con el mensaje literal del `Error` lanzado por `mutate` (P:27, P:41), salvo los de red/servidor de la última fila. Etiquetas de formulario: P:41.

| acción | pantalla/botón | efecto | mensaje de éxito/error literal | archivo:línea |
|---|---|---|---|---|
| Crear cliente | Clientes > "Nuevo cliente" | alta de Customer | exito: "Cambios guardados"; error: "Indica cliente" | D:13; P:31,43 |
| Editar cliente | Clientes > lápiz | actualiza Customer (no toca snapshots de arriendos) | error: "Indica cliente", "Cliente no encontrado" | D:13; P:31 |
| Crear equipo | Equipos > "Agregar equipo" | alta de Asset | error: "Indica equipo y código", "Código duplicado", "Estado inválido", "Número fuera de rango" | D:14; P:30,44 |
| Editar equipo | Equipos > lápiz | actualiza Asset | error: "Equipo no encontrado", "Primero registra la devolución" (cambiar a no Disponible con arriendo Entregado) y los de alta | D:14; P:30 |
| Consultar disponibilidad | Disponibilidad (rango Desde/Hasta) | marca cada equipo Disponible / No disponible usando `availability`; botón Reservar | texto: "Días completos, ambas fechas incluidas"; "Un equipo atrasado bloquea nuevas reservas futuras hasta registrar su retorno..." | D:11; P:21,30 |
| Crear arriendo | "Nuevo arriendo" (cabecera, Equipos, Clientes, Disponibilidad) | crea Rental Reservado con snapshots y precio fijado | error: "Selecciona cliente y equipo", "La reserva nueva no puede comenzar en el pasado" y los de disponibilidad | D:15; P:27,45,46,47 |
| Reprogramar | Drawer arriendo > Operación > "Reprogramar" (solo Reservado) | cambia start/end y recalcula baseTotal; historial "Reprogramado: A al B" | error: "Reprograma solo reservas sin cobros; devuelve los pagos antes", "Fecha de inicio pasada" y disponibilidad | D:16; P:37 |
| Registrar cobro | Drawer > Cobros > "Registrar cobro" (Reservado, Entregado, Devuelto) | agrega Payment; historial "Cobro {kind}: {monto}" | error: "No admite cobros", "Concepto inválido", "El cobro supera el saldo", "Garantía solo antes de entregar", "Indica método y comprobante"; ayuda: "Registra solo dinero recibido o devuelto fuera de la app." | D:17; P:38,48 |
| Registrar devolución de dinero | Drawer > Cobros > "Registrar devolución de dinero" (no Cerrado) | agrega Payment negativo, método 'Devolución manual'; historial "Devolución {kind}: {monto}" | error: "No admite devolución", "Arriendo solo se devuelve antes de entregar o al cancelar", "Devuelve primero el equipo", "Monto o referencia inválidos" | D:18; P:38,48 |
| Registrar entrega | Drawer > Operación > "Registrar entrega" (solo Reservado) | Rental -> Entregado, guarda `delivery`; historial "Entregado a {receptor}" | error: "Solo se entrega una reserva", "Entrega fuera de las fechas reservadas", "Equipo aún en poder de otro cliente", "Registra arriendo y garantía antes de entregar", "Registra receptor, estado y confirmación"; casilla: "Confirmo la entrega física y revisión con el cliente." | D:19; P:37,49 |
| Registrar devolución del equipo | Drawer > Operación > "Registrar devolución" (solo Entregado) | Rental -> Devuelto, guarda `returnRecord`; si 'Requiere mantenimiento' el equipo pasa a Mantenimiento; historial "Equipo recibido: {condición}" | error: "Equipo no entregado", "Registra recepción y condición" | D:20; P:37,49 |
| Cargo adicional acordado | Drawer > Operación > "Cargo adicional acordado" (Entregado, Devuelto) | agrega Charge; sube el total; historial "Cargo acordado: {monto} · {motivo}"; ayuda: "Aumenta el saldo del arriendo; no descuenta automáticamente de la garantía." | error: "Registra motivo y acuerdo en arriendo activo o devuelto" | D:21; P:37,50 |
| Cerrar arriendo | Drawer > Operación > "Cerrar arriendo" (solo Devuelto, sin formulario) | Rental -> Cerrado, `closedAt`; historial "Arriendo cerrado" | error: "Primero registra devolución del equipo", "Completa cobros y devolución de garantía antes de cerrar" | D:22; P:37 |
| Cancelar reserva | Drawer > Operación > "Cancelar" (solo Reservado) | Rental -> Cancelado con motivo; historial "Cancelado: {motivo} · Revisar devoluciones pendientes"; ayuda: "Libera las fechas, pero conserva los importes recibidos hasta registrar su devolución." | error: "Solo se cancela una reserva con motivo" | D:23; P:37,51 |
| Agregar nota | Drawer > Historial > "Agregar nota" | agrega entrada de historial (4000) | error: "Escribe nota" | D:24; P:39,51 |
| Guardar configuración | Configuración > "Guardar configuración" | reemplaza `settings` | error: "Indica negocio"; nota: "Las condiciones se copian al crear cada arriendo. Los precios son valores comerciales finales registrados; no se calcula impuesto adicional." | D:25; P:34 |
| Buscar / filtrar arriendos | Arriendos: caja "Buscar equipo, cliente o número…" y filtro Estado (Todos, estados, Atrasado) | filtra en el navegador por assetName + cliente + id | "Sin arriendos en esta vista." | P:29,23 |
| Imprimir ficha | Drawer > "Imprimir / PDF" | abre pestaña Ficha y llama `window.print()` | n/a | P:36,8 |
| Exportar movimientos | Cobros y garantías > "Exportar" | descarga `movimientos-arriendos.json` | n/a | P:32 |
| Exportar respaldo | Portabilidad > "Exportar JSON" | descarga `hefesto-arriendos.json` | n/a | P:33 |
| Reintentar carga / actualizar | Pantalla de carga y botón de refresco | recarga estado | "Preparando tu inventario…" | P:10,20,26 |
| (infra) errores de API | cualquier acción | 409 recarga y avisa; 400 con mensaje del dominio | "Hay cambios recientes. Recarga antes de continuar.", "Otro cambio se guardó primero. Recarga y vuelve a intentar.", "Solicitud demasiado grande" (413, >500000 bytes), "Origen no permitido" (403), "Acción desconocida" (D:26), "No se pudo cargar el arriendos. Intenta nuevamente." (500), "Inicia sesión para acceder" (401) | S:9,10; D:26 |
| (infra) acceso | /login | contraseña única; 10 intentos por IP cada 15 min | "Contraseña incorrecta", "Demasiados intentos. Intenta en 15 minutos." | portable/server.mjs:27 |

Nota de navegación: menú lateral Resumen, Arriendos, Equipos, Disponibilidad, Clientes, Cobros y garantías, Portabilidad, Configuración (P:5). Drawer de arriendo con pestañas Operación, Cobros, Ficha, Historial (P:36).

### E. Reglas de negocio

| regla | detalle con fórmulas/umbrales/constantes | archivo:línea EXACTO |
|---|---|---|
| R1 Zona horaria y "hoy" | `today()` = fecha de America/Santiago en formato en-CA (yyyy-mm-dd) | D:1 `today` |
| R2 Días inclusivos | `days(start,end) = round((end - start)/86400000) + 1`; ambas fechas se cobran; cálculo a las 12:00Z para evitar saltos de horario | D:3 `days`, D:2 `addDays` |
| R3 Precio calculado en servidor | `baseTotal = days(start,end) * asset.dailyRate`; el precio y la garantía quedan fijados en el arriendo; la UI no manda montos | D:15 (acción rental), D:16 (reschedule recalcula con `r.dailyRate`) |
| R4 Total del arriendo | `total(r) = baseTotal + suma(charges.amount)` | D:7 `total` |
| R5 Pagado por concepto | `paid(r,kind) = suma(payments de ese kind)`; las devoluciones de dinero son negativas y netean; por defecto kind='Arriendo' | D:6 `paid` |
| R6 Atraso | `late(r) = status==='Entregado' && end < today()` | D:8 `late` |
| R7 Fecha válida | regex yyyy-mm-dd, fecha parseable y que reconvertida coincida (rechaza 2026-02-30) -> "Fecha inválida" | D:10 `date` |
| R8 Período válido | `end >= start` y `days <= 365`; si no: "Período inválido o mayor a 365 días" | D:11 `availability` |
| R9 Disponibilidad | el equipo debe estar Disponible; no debe existir otro arriendo (distinto de `ignore`) del mismo equipo en Reservado o Entregado cuyo rango intersecte (`start <= fin_otro && end >= inicio_otro`); si el otro está atrasado su fin se trata como 9999-12-31 (bloquea todo el futuro); Cancelado/Devuelto/Cerrado no bloquean | D:11 `availability` |
| R10 Reserva no en pasado | `a.start >= today()` al crear y al reprogramar | D:15, D:16 |
| R11 Un equipo por arriendo | cada arriendo referencia un solo equipo | D:15 |
| R12 Numeración | `id = String(max(4000, ...ids existentes) + 1)`; primer arriendo real = 4001 (la semilla trae 4001 y 4002); se muestra como ARR-{id}; el máximo se calcula sobre `Number(r.id)` | D:15; P:8,23 |
| R13 Snapshot inmutable | nombre/cliente/equipo/accesorios/tarifa/condiciones se copian al arriendo; editar cliente/equipo/ajustes no cambia arriendos existentes | D:15 |
| R14 Código de equipo único | `x.code === text(a.code,50) && x.id !== a.id` -> "Código duplicado" | D:14 |
| R15 Cambio de estado del equipo | solo se permite estado distinto de Disponible si no hay arriendo Entregado de ese equipo ("Primero registra la devolución"). No revisa reservas futuras (la UI solo advierte: "Revisa las reservas futuras antes de cambiar el estado.", P:44) | D:14 |
| R16 Reprogramar | solo Reservado, sin cobros de Arriendo ni de Garantía (`paid(r)===0 && paid(r,'Garantía')===0`); revalida disponibilidad ignorando el propio arriendo | D:16 |
| R17 Cobro | solo en Reservado, Entregado o Devuelto; concepto Arriendo o Garantía; monto >= 1; límite: `paid(kind)+monto <= (Garantía ? r.deposit : total(r))` ("El cobro supera el saldo"); Garantía solo en Reservado; método en {Transferencia, Efectivo, Tarjeta externa} y referencia obligatoria | D:17 |
| R18 Devolución de dinero | no en Cerrado; Arriendo solo en Reservado o Cancelado; Garantía no mientras Entregado; monto <= pagado neto del concepto y referencia obligatoria | D:18 |
| R19 Entrega | solo Reservado; `start <= today <= end`; revalida disponibilidad; ningún otro arriendo del mismo equipo en Entregado; `paid(r) >= total(r)` y `paid(r,'Garantía') >= r.deposit`; receptor, estado y confirmación (`confirmed===true`) obligatorios | D:19 |
| R20 Devolución del equipo | solo Entregado; receptor, condición y conditionStatus en {Operativo, Requiere mantenimiento}; con mantenimiento el equipo pasa a 'Mantenimiento' | D:20 |
| R21 Cargo acordado | solo Entregado o Devuelto; monto >= 1, motivo y referencia obligatorios; aumenta `total` pero no usa la garantía (no hay compensación automática) | D:21 |
| R22 Cierre | solo Devuelto; `paid(r)===total(r)` exacto y `paid(r,'Garantía')===0` (garantía totalmente devuelta). Consecuencia: un cargo posterior a la entrega obliga a cobrarlo antes de cerrar; un sobrepago es imposible por R17 | D:22 |
| R23 Cancelación | solo Reservado y con motivo; libera fechas (Cancelado no bloquea R9); conserva los pagos hasta devolverlos; el historial avisa "Revisar devoluciones pendientes" | D:23 |
| R24 Auditoría y actor | cada mutación exitosa antepone un AuditEntry y, en acciones de arriendo, una línea de historial con `actor` (email del usuario en Sites, S:10; 'Administrador local' en portable, portable/server.mjs:32; por defecto 'Administración') | D:12, D:26 |
| R25 Concurrencia optimista | el cliente envía `revision`; si no coincide, 409; el UPDATE exige `revision = row.revision` y suma 1 | S:10; portable/server.mjs:32 |
| R26 Tamaño de solicitud | máximo 500000 bytes (413) | S:10 |
| R27 Origen | POST solo desde el mismo origin | S:10; portable/server.mjs:26 |
| R28 Importación segura | rechaza formato distinto de 'hefesto-arriendos' o schemaVersion != 1, colecciones no arreglo, IDs vacíos o duplicados, equipos con tarifa o garantía no entera >=0 o estado inválido, arriendos con id no numérico, cliente o equipo inexistente, estado fuera de `stages`, fechas mal formadas o start>end, cargos sin motivo o referencia, pagos con concepto inválido o sin referencia, `paid(r)` fuera de [0,total] o garantía fuera de [0,deposit]; la CLI no importa sobre una instancia con datos | T:2; portable/tools/transfer.mjs:7-10 |
| R29 Datos de demostración | la instancia Sites se siembra con `seed()` (3 clientes, 5 equipos, 2 arriendos, `demo=true`); la instancia portable arranca vacía (`demo=false`) | D:9; S:8; portable/server.mjs:18 |
| R30 Formato moneda | CLP sin decimales con `Intl.NumberFormat('es-CL')` | D:4 `money` |
| R31 Indicadores del resumen | Equipos arrendados = arriendos Entregado; Devoluciones atrasadas = `late`; Garantías en custodia = suma de `paid(r,'Garantía')` de todos los arriendos (incluidos Cerrado/Cancelado, que deberían ser 0 salvo Cancelado sin devolver); Arriendo cobrado neto = suma `paid(r)` de todos | P:21 |
| R32 Monto a devolver de cancelados | suma de `paid(r)+paid(r,'Garantía')` de arriendos Cancelado | P:32 |
| R33 Valores sin impuestos | los precios son finales; no se calcula IVA ni se emite boleta/factura | P:34, P:32; PY:17 |

### F. Reportes y exportaciones propios del dominio

| reporte/exportación | contenido | cómo se genera | archivo:línea |
|---|---|---|---|
| Resumen (dashboard) | 4 tarjetas: equipos arrendados, devoluciones atrasadas, garantías en custodia, arriendo cobrado neto; conteo de equipos por estado; "Próximos movimientos" (arriendos Reservado o Entregado) | pantalla Resumen | P:28, P:21 |
| Lista de arriendos | arriendo/equipo, cliente, período y días, total, estado (con Atrasado); filtro y búsqueda | pantalla Arriendos | P:23,29 |
| Disponibilidad por rango | estado Disponible/No disponible por equipo para un rango | pantalla Disponibilidad | P:21,30 |
| Cobros y garantías | cobrado por arriendos, garantías en custodia, devolver de cancelados; tabla de movimientos (fecha, arriendo, concepto, método, referencia, monto) ordenada por fecha desc. | pantalla | P:32 |
| Exportar movimientos (JSON) | todos los pagos con `rentalId`; archivo `movimientos-arriendos.json` | botón "Exportar" | P:19,32 |
| Respaldo completo (JSON) | `{format, version:1, exportedAt, state}`; archivo `hefesto-arriendos.json` | Portabilidad > "Exportar JSON" y CLI `portable/tools/transfer.mjs export` | P:33; portable/tools/transfer.mjs:8 |
| Ficha de arriendo imprimible | "FICHA DE ARRIENDO": negocio, ARR-{id}, equipo, cliente, equipo (código), período, estado, contacto, accesorios, valores CLP (días x tarifa = base; cargos; total; pagado; garantía requerida y en custodia), lista de cargos, condiciones, entrega registrada, devolución registrada, pie "Registro administrativo. No constituye firma electrónica, factura ni boleta. Revisar antes de compartir." | pestaña Ficha + `window.print()` (PDF por el navegador) | P:8,36 |
| Historial por arriendo | línea de tiempo con fecha (es-CL, Santiago) y actor | pestaña Historial | P:39 |
| Paquete CSV para Odoo | 5 CSV + JSON completo + LEEME.txt (sección G) | `python3 migration/prepare_odoo.py respaldo.json salida` | PY:11-17 |
| Respaldos de datos | `data.tar.gz`, `SHA256SUMS`, `manifest.json` | scripts/respaldar.sh / restaurar.sh (infra, fuera de alcance del dominio) | README.md |

No existen: reporte de rentabilidad/utilización por equipo, morosidad, calendario/Gantt, contrato PDF generado en servidor, notificaciones o recordatorios de devolución, exportación CSV propia desde la UI.

### G. Integración con Odoo

Lo que existe: solo `migration/prepare_odoo.py`, script offline (docstring: "Prepara CSV para mapear en Odoo; no conecta ni escribe en el ERP", PY:1). Uso: `python3 migration/prepare_odoo.py respaldo.json salida` (PY:4). Lee el respaldo (acepta `{state:...}` o el estado directo), exige `format=='hefesto-arriendos'` (PY:6), crea la carpeta de salida y escribe CSV UTF-8 con BOM (`utf-8-sig`) (PY:9).

| archivo | columnas (en orden) | origen / mapeo | línea |
|---|---|---|---|
| 01_contactos.csv | ID externo, Nombre, Contacto, RUT referencia, Correo, Teléfono, Dirección | `hefesto_customer_`+id; name, contact, rut, email, phone, address (no incluye notes) | PY:11 |
| 02_equipos_revision.csv | ID externo, Código, Nombre, Categoría, Marca, Serie, Precio día CLP, Garantía CLP, Estado, Accesorios | `hefesto_asset_`+id; code, name, category, brand, serial, dailyRate, deposit, status, accessories (no incluye notes) | PY:12 |
| 03_arriendos_revision.csv | ID externo, Cliente referencia, Equipo referencia, Inicio incluido, Fin incluido, Estado, Precio día fijado, Base CLP, Garantía requerida CLP, Condiciones | `hefesto_rental_`+id; referencias `hefesto_customer_`/`hefesto_asset_`; start, end, status, dailyRate, baseTotal, deposit, terms (no incluye cargos, entrega, devolución, notas) | PY:13 |
| 04_movimientos_conciliacion.csv | ID, Arriendo referencia, Fecha ISO, Concepto, Monto CLP, Método, Referencia | uno por pago (incluye devoluciones negativas) | PY:14 |
| 05_cargos_revision.csv | ID, Arriendo referencia, Monto CLP, Motivo, Acuerdo referencia | uno por cargo | PY:15 |
| respaldo_completo.json | estado completo | `json.dumps(ensure_ascii=False, indent=2)` | PY:16 |
| LEEME.txt | advertencias: mapear campos, estados, productos/equipos físicos y relaciones según edición y módulos de Odoo; sin addon ni sincronización; precios = valores comerciales finales sin desglose tributario; garantías separadas de ingreso; movimientos solo para conciliación, no crean asientos; un equipo físico por arriendo, fechas inclusivas, adaptar horarios; validar en base de ensayo | texto fijo | PY:17 |

Modelos Odoo asumidos: ninguno de forma explícita en el código. Solo el texto (docs/ODOO-MIGRACION.md, LEEME) habla de contactos (res.partner de facto), equipos/productos físicos, arriendos y cobros sin fijar modelos ni campos. La especificación propone un módulo Odoo 19 CE `hefesto_arriendos` con PostgreSQL 16 en una isla Contabo, importador XML-RPC idempotente con IDs `hefesto_arriendos_data.<kind>_<source_id>` (docs/ODOO-MIGRACION.md:8-22); es solo especificación y "César debe decidir si esta migración Odoo sigue vigente" (docs/ODOO-MIGRACION.md:29-31).

Qué NO existe: cliente Odoo, XML-RPC/JSON-RPC, job de sincronización, host de Odoo configurado, addon `hefesto_arriendos`, importador, compose de Odoo (docs/ODOO-MIGRACION.md:19-22; README.md "Alcance de la integracion Odoo"; docs/SUPABASE.md:37-41). El README afirma que el módulo `odoo/` es código fuente a instalar a mano, pero NO hay directorio `odoo/` en origin/main (contradicción documental). Tampoco existen los archivos `hefesto-arriendos-odoo/docs/SPEC.md` ni `INSTALACION.md` que cita docs/ODOO-MIGRACION.md. Un test garantiza que el script no tiene mecanismo de conexión (tests/odoo-csv.test.mjs:8-11).

### H. Datos personales

Solo nombres de campo. Persisten dentro del blob JSON sin cifrado a nivel de campo (Supabase protege con RLS + service_role; SQLite en volumen).

| entidad.campo | finalidad probable | dónde más viaja |
|---|---|---|
| Customer.name (razón social o persona) | identificar al arrendatario | snapshot en Rental, ficha, CSV 01 |
| Customer.contact | persona de contacto para retiro/devolución | snapshot, ficha, CSV 01 |
| Customer.rut | identificación tributaria/legal del cliente (puede ser dato personal de persona natural) | snapshot, CSV 01 ("RUT referencia") |
| Customer.email | contacto/comunicación | snapshot, ficha, CSV 01 |
| Customer.phone | coordinación de retiro/devolución | snapshot, ficha, CSV 01 |
| Customer.address | datos de retiro/ubicación | snapshot, CSV 01 |
| Customer.notes | observaciones libres (riesgo de datos sensibles) | snapshot |
| Delivery.receiver, ReturnRecord.receiver | persona que retira o recibe (acta de entrega) | ficha, JSON |
| Delivery.condition, ReturnRecord.condition, History.text, Rental.notes, Charge.reason | texto libre, puede contener datos personales | historial, ficha |
| Payment.reference | comprobante bancario (puede identificar transferencias) | pestaña Cobros, CSV 04 |
| History.actor, Audit.actor, Delivery.recordedBy, ReturnRecord.recordedBy | email del usuario administrador (identidad del operador) | historial, auditoría |
| Settings.email, phone, address | datos del negocio del arrendador | ficha |
| Session.token_hash | autenticación del administrador (hash sha256, no el token) | tabla de sesiones |

Aspectos legales (Ley 21.719): no hay base de licitud registrada, ni retención, ni anonimización, ni derecho de supresión de clientes (no hay borrado de Customer); el respaldo JSON y los CSV de Odoo exportan los datos personales en claro. Los datos de demostración usan correos y teléfonos ficticios.

### I. Tests que describen comportamiento

Ejecución: `node --test tests/*.test.mjs` (README.md). Todos los tests de dominio comparten helpers: `reserve` (arriendo del equipo a2, hoy a hoy+1 = 50000), `collect` (cobra 50000 Arriendo y 100000 Garantía), `deliver` (receptor Ana, confirmed) (tests/domain.test.mjs:2-4).

| archivo | nombre del test | comportamiento que afirma | aceptación Pest propuesta |
|---|---|---|---|
| tests/domain.test.mjs:5 | período inclusivo, precio servidor y conflictos de disponibilidad | 2 días para hoy..hoy+1; baseTotal 50000 (tarifa 25000); reservar el último día del arriendo falla "reservado"; el día siguiente es libre; equipo en Mantenimiento falla "mantenimiento" | crear arriendo de 2 días del equipo de 25000 da base_total 50000, un traslape lanza ValidationException y un equipo en mantenimiento no se puede reservar |
| tests/domain.test.mjs:6 | entrega requiere arriendo y garantía completos | entregar sin cobros falla con "garantía"; con cobros pasa a Entregado; la garantía queda en 100000; devolver garantía con equipo Entregado falla con "equipo" | entregar sin cobro completo devuelve 422; con arriendo y garantía pagados cambia a Entregado; refund de Garantía en Entregado falla |
| tests/domain.test.mjs:7 | retorno con daño bloquea equipo y cierre exige devolver garantía | devolver con 'Requiere mantenimiento' pone el equipo en Mantenimiento; cerrar sin devolver garantía falla "garantía"; tras refund de 100000 el cierre pasa a Cerrado | registrar devolución con mantenimiento deja el equipo en Mantenimiento; cerrar con garantía en custodia falla; tras reembolsar la garantía el arriendo queda Cerrado |
| tests/domain.test.mjs:8 | cargo acordado incrementa saldo sin usar garantía | cargo de 10000 sube total a 60000; la garantía sigue en 100000; cobro de 10001 sobre saldo de 10000 falla "saldo" | un cargo de 10000 sube el total a 60000 sin tocar la garantía y un cobro mayor al saldo falla |
| tests/domain.test.mjs:9 | cancelación libera fechas y conserva cobros hasta devolución | reprogramar con cobros falla "cobros"; cancelar libera el período (availability true); el pagado sigue 50000 hasta el refund; tras refund queda 0 | cancelar libera la disponibilidad pero conserva los pagos; el reembolso de Arriendo en Cancelado deja el neto en 0 |
| tests/domain.test.mjs:10 | equipo atrasado bloquea futuras reservas y respaldo mantiene IDs | arriendo Entregado vencido bloquea una reserva 30 días después ("devolución"); `validateTransfer` devuelve el estado idéntico; con assetId inexistente falla "Arriendo" | un equipo con arriendo Entregado atrasado no admite reservas futuras; importar un respaldo válido conserva IDs y uno con referencia rota se rechaza |
| tests/odoo-csv.test.mjs:8 | la preparación Odoo no tiene ningún mecanismo de conexión | el script no contiene xmlrpc, jsonrpc, 8069, requests, urllib, socket ni http | el comando de exportación Odoo no abre conexiones de red (Http::fake sin llamadas) |
| tests/odoo-csv.test.mjs:12 | la preparación Odoo se declara offline | el script declara no conectar ni escribir en el ERP | el comando documenta y se comporta como exportación offline |
| tests/odoo-csv.test.mjs:16 | exporta CSV, JSON completo y LEEME | al menos 4 CSV (hay 5 vía `save(...)`), `respaldo_completo.json` y `LEEME.txt` | `exportar:odoo` genera 5 CSV con las cabeceras de la sección G, el JSON completo y un LEEME |
| tests/odoo-csv.test.mjs:22 | no publica datos personales en crudo fuera del LEEME | el script no imprime contraseñas ni claves | la salida del comando solo muestra la ruta de salida |

Otros tests del repo (catalogo, ci, contraste, despliegue, esquema-supabase, imagen, portable, respaldo, scripts, backup_restore.bats) son de infraestructura y no se catalogan. Cobertura de dominio notablemente ausente: no hay tests de reschedule, notas, settings, edición de cliente/equipo ni de límites numéricos.

### J. Para el IR v1 (borrador)

Hoy no hay tablas por entidad ni borrado (soft delete) ni multi-tenant por RLS en la app: un tenant por instancia (`owner`/`workshop_id`). Se propone `rls_isolated` = true (aislado por tenant/instancia) para todo; `auditable` = true para lo mutable; `soft_deletes` = false porque hoy ninguna entidad se elimina (se desactivan por estado).

| name | table | soft_deletes? | auditable? | rls_isolated? | fields[name:type] | relations[] | state_machine | business_rules[] |
|---|---|---|---|---|---|---|---|---|
| Setting | settings | no | si | si | name:string150*, email:string150, phone:string50, address:string300, terms:text6000 | tenant 1-1 | no existe | R13 (terms se copian al arriendo) |
| Customer | customers | no (hoy no se borra) | si | si | name:string150*, contact:string150, rut:string30, email:string150, phone:string50, address:string300, notes:text | hasMany Rental | no existe | R13 snapshot al crear arriendo |
| Asset | assets | no | si | si | code:string50* unique, name:string150*, category:string80, brand:string80, serial:string100, daily_rate:int*, deposit:int*, status:enum*, accessories:text, notes:text | hasMany Rental | Disponible -> Mantenimiento/Baja; Mantenimiento/Baja -> cualquiera; auto -> Mantenimiento al devolver con daño | R14, R15 |
| Rental | rentals | no | si | si | number:int unique (inicia en 4001), customer_id*, asset_id*, customer_snapshot:json, asset_name, asset_code, accessories, start:date*, end:date*, daily_rate:int, deposit:int, base_total:int, status:enum, notes, terms, closed_at:datetime, cancel_reason | belongsTo Customer, belongsTo Asset, hasMany Payment, hasMany Charge, hasMany RentalEvent, hasOne Delivery, hasOne ReturnRecord | Reservado -> Entregado, Cancelado; Entregado -> Devuelto; Devuelto -> Cerrado; Cancelado y Cerrado terminales; Atrasado derivado (Entregado y end<hoy) | R2, R3, R4, R6, R8, R9, R10, R11, R12, R16, R19, R20, R22, R23 |
| Payment | rental_payments | no (anexar contrapartidas negativas) | si | si | rental_id*, kind:enum(Arriendo,Garantía)*, amount:int* (negativo=devolución), method:enum, reference:string150*, paid_at:datetime | belongsTo Rental | no existe | R5, R17, R18 |
| Charge | rental_charges | no | si | si | rental_id*, amount:int>=1*, reason:text*, reference:text*, charged_at:datetime | belongsTo Rental | no existe | R21 |
| Delivery | rental_deliveries | no | si | si | rental_id* unique, receiver:string150*, condition:text4000*, delivered_at, recorded_by | belongsTo Rental | no existe | R19 (confirmed=true exigido, no persistido) |
| ReturnRecord | rental_returns | no | si | si | rental_id* unique, receiver:string150*, condition:text4000*, condition_status:enum(Operativo,Requiere mantenimiento)*, returned_at, recorded_by | belongsTo Rental | no existe | R20 |
| RentalEvent (history) | rental_events | no | n/a (es el log) | si | rental_id*, text:text4000*, actor:string, occurred_at | belongsTo Rental | no existe | notas manuales (acción note) y eventos automáticos |
| AuditEntry | audit_logs | no | n/a | si | actor, action, reference, detail:string200, occurred_at | polimórfica opcional | no existe | R24 |

Acciones del IR (equivalente a `a.type`): customer, editCustomer, asset, editAsset, rental, reschedule, payment, refund, deliver, return, charge, close, cancel, note, settings. Autenticación: un solo administrador por instancia (sin roles); throttle de login 10 intentos por 15 min por IP; sesión 12 h. Concurrencia optimista (`revision`) a mantener como `lock_version` o `updated_at` check (R25).


---

## 2.3 Reservas (hefesto-reservas-supabase-odoo)

### A. Resumen del dominio

Agenda privada de administracion (un solo negocio por instancia, un solo administrador) para empresas de servicios: clientes, servicios (duracion, margen de preparacion, precio, abono), profesionales (jornada, dias, servicios habilitados), reservas con disponibilidad calculada en servidor, bloqueos de horario, lista de espera y registro MANUAL de pagos/reembolsos. Todo el estado es un unico documento JSON versionado por `revision` (bloqueo optimista) y toda escritura pasa por una sola funcion `mutate(estado, accion, actor)` (lib/domain.ts:17-32). Horarios en America/Santiago, moneda CLP entera. No existe portal publico, roles por profesional, recordatorios, pasarela de pago ni sincronizacion con Odoo (app/page.tsx:36, :37; README.md "Oferta comercial").

Fuente medida: origin/main. Los numeros de linea de lib/domain.ts y lib/transfer.ts son de lineas minificadas (una linea = una rama de `mutate`).

### B. Entidades y campos

Persistencia HOY: no hay tablas por entidad. Todo vive en un blob JSON `state` (seed en lib/domain.ts:8). Contenedor: Next/D1 `reservas(owner text PK, data text NOT NULL, revision int default 0)` (db/schema.ts:2, drizzle/0000_shiny_lilith.sql:1-5); portable Supabase `hefesto_reservas_states(workshop_id text PK, state jsonb CHECK object, revision bigint default 0 CHECK >=0, updated_at timestamptz)` y `hefesto_reservas_sessions(workshop_id FK cascade, token_hash, expires bigint, PK(workshop_id,token_hash))` con RLS activado y solo `service_role` (supabase/migrations/202610130001_hefesto_taller.sql:4-22). Documento raiz: `{format:'hefesto-reservas', schemaVersion:1, demo:boolean, settings, customers[], services[], professionals[], bookings[], blocks[], waitlist[], audit[]}`. Todos los `id` son strings; salvo `booking.id` (numerico secuencial como string) el resto es `crypto.randomUUID()` (domain.ts:17).

**Settings** (objeto unico, blob; domain.ts:8, :31)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| name | string(150) | si | `check(str(a.name),'Indica nombre')`; validateTransfer exige `settings.name` |
| address | string(300) | no | |
| phone | string(50) | no | |
| email | string(150) | no | input type=email solo en cliente, sin validacion en servidor |
| currency | string | si (seed) | fija 'CLP'; no editable por accion `settings` |

**Customer** (blob `customers[]`; domain.ts:18)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid string | si | unico (validateTransfer) |
| name | string(150) | si | no vacio tras trim |
| phone | string(50) | no | sin formato |
| email | string(150) | no | sin validacion servidor; UI muestra "Sin correo" |
| notes | string(2000) | no | |

No existe editar ni eliminar cliente (no hay accion).

**Service** (blob `services[]`; domain.ts:19)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid | si | |
| name | string(150) | si | "Indica servicio" |
| category | string(80) | no en servidor (UI `required`) | |
| duration | int minutos | si | 15..480 (`num(a.duration,15,480)`) |
| buffer | int minutos | si | 0..120 (margen de preparacion) |
| price | int CLP | si | 0..100000000, entero seguro |
| deposit | int CLP | si | 0..100000000 y `deposit<=price` |
| active | bool | si | siempre true al crear; ninguna accion lo cambia (no existe desactivar) |

Relacion: M:N con Professional por `professional.serviceIds`.

**Professional** (blob `professionals[]`; domain.ts:20)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid | si | |
| name | string(150) | si | |
| specialty | string(100) | no | |
| start | "HH:MM" | si | `validTime`; `end>start` por comparacion de strings |
| end | "HH:MM" | si | |
| days | int[] 0..6 (0=domingo) | si | no vacio, enteros 0..6 |
| serviceIds | uuid[] -> services | si | no vacio, todos existentes |
| color | string hex | si | fijo '#9d7354' al crear (no editable) |
| active | bool | si | true al crear; sin accion para cambiarlo |

**Booking** (blob `bookings[]`; domain.ts:21)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | string numerico | si | `String(max(1000,...ids)+1)`; UI lo muestra como "RE-<id>"; validateTransfer exige `/^\d+$/` |
| customerId | -> customers | si | "Selecciona cliente" |
| serviceId | -> services | si | servicio activo y habilitado al profesional |
| professionalId | -> professionals | si | |
| date | "YYYY-MM-DD" | si | `validDay` (round-trip a ISO); se aceptan fechas pasadas (docs/INSTALACION.md:39) |
| time | "HH:MM" | si | `validTime` |
| duration | int | si | COPIA de service.duration al crear (snapshot) |
| buffer | int | si | copia de service.buffer |
| serviceName | string | si | copia del nombre |
| price | int CLP | si | copia de service.price; el cliente no lo decide (test domain.test.mjs:3) |
| deposit | int CLP | si | copia de service.deposit |
| status | enum stages | si | ver C |
| notes | string(2000) | no | |
| reason | string(2000) | solo al cancelar/no asistio | se agrega dinamicamente (domain.ts:23) |
| payments[] | Payment | si | embebido |
| history[] | HistoryEntry | si | embebido, `unshift` (mas reciente primero) |

**Payment** (embebido en `booking.payments[]`; domain.ts:24-25)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid | si | |
| amount | int CLP | si | pago: >=1 y `paid+amount<=price`; reembolso se guarda NEGATIVO (`-amount`) |
| method | enum | si | 'Transferencia','Efectivo','Tarjeta externa'; reembolso fuerza 'Reembolso manual' |
| reference | string(150) | si | "Indica referencia del comprobante" |
| date | ISO UTC timestamp | si | `now` del servidor |

**HistoryEntry** (embebido `booking.history[]`; domain.ts:17, :30)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| date | ISO UTC | si | |
| text | string | si | texto libre o automatico ('Reserva creada por <actor>', 'Reprogramada desde <fecha> <hora>', 'Estado: X · motivo', 'Pago manual registrado: $', 'Reembolso manual registrado: $'); nota manual sin tope de largo (str default 2000) |

**Block** (blob `blocks[]`; domain.ts:26)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid | si | |
| professionalId | -> professionals | si | |
| date | "YYYY-MM-DD" | si | validDay |
| start / end | "HH:MM" | si | `end>start` (string); se eliminan con accion `unblock` (borrado fisico) |
| reason | string(2000) | si | "Completa el bloqueo" |

**WaitlistRequest** (blob `waitlist[]`; domain.ts:28)

| campo | tipo | obligatorio | notas/validacion |
|---|---|---|---|
| id | uuid | si | |
| customerId | -> customers | si | |
| serviceId | -> services | si | |
| date | "YYYY-MM-DD" | si | fecha deseada |
| notes | string | no | |
| status | enum | si | 'Pendiente' -> 'Agendada' o 'Cerrada' |

**AuditEntry** (blob `audit[]`; domain.ts:32)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| date | ISO UTC | si | |
| actor | string | si | Next: email del usuario ChatGPT (route.ts:10); portable: 'Administrador local' (portable/server.mjs:32); default 'Administracion' |
| action | string | si | valor de `a.type` |
| reference | string | no | `a.id` o '' |
| detail | string(200) | no | `a.name || a.reason` |

Se inserta en TODA mutacion exitosa, sin tope de crecimiento.

**Session** (solo portable, tabla SQL real `hefesto_reservas_sessions`): token_hash, expires, workshop_id; infraestructura de acceso, no dominio (login por contrasena unica ADMIN_PASSWORD, portable/server.mjs:14,27).

Unicidad/relaciones: ids unicos por coleccion; no hay unicidad por nombre/email; FKs solo validadas en importacion (lib/transfer.ts:1). Multi-tenencia: una fila por `owner` (usuario Next) o por `WORKSHOP_ID` (portable, default 'main'); un negocio por fila.

### C. Estados y transiciones

Estados de reserva: `stages=['Pendiente','Confirmada','En atención','Completada','No asistió','Cancelada']` (domain.ts:3). "Activa" = Pendiente, Confirmada, En atención (domain.ts:4). Matriz `allowed` en domain.ts:23.

| estado | transiciones posibles | quien/que las dispara | archivo:linea |
|---|---|---|---|
| (creacion) | -> Pendiente | accion `booking` (administrador) | domain.ts:21 |
| Pendiente | -> Confirmada (exige `paid>=deposit`); -> Cancelada (exige motivo); -> No asistió (exige motivo) | boton "Confirmar reserva" / "Cancelar" / "No asistió" en drawer | domain.ts:23; page.tsx:39 |
| Confirmada | -> En atención; -> Cancelada (motivo); -> No asistió (motivo) | "Iniciar atención" / "Cancelar" / "No asistió" | domain.ts:23; page.tsx:39 |
| En atención | -> Completada (exige `paid>=price`) | "Completar atención" | domain.ts:23; page.tsx:39 |
| Completada | ninguna (terminal) | - | domain.ts:23 (sin clave en `allowed`) |
| Cancelada | ninguna (terminal); admite reembolso | "Registrar reembolso" | domain.ts:23, :25 |
| No asistió | ninguna (terminal); admite reembolso | idem | domain.ts:23, :25 |

Estado de lista de espera (domain.ts:28, :21, :29): Pendiente -> Agendada (al crear reserva con `waitId`, atomico en la misma mutacion); Pendiente -> Cerrada (accion `closeWait`, boton "Cerrar", page.tsx:34). Agendada y Cerrada terminales. Nota: `status` de espera no valida `Pendiente` al agendar si `w` no existe: `check(w&&w.status==='Pendiente'&&w.customerId===a.customerId&&w.serviceId===a.serviceId,'Solicitud de espera incompatible')`.

Servicio/profesional `active`: no existe maquina de estados (siempre true).

### D. Acciones del usuario

Cada accion es un POST `/api/service` con `{revision, action:{type,...}}` (page.tsx:14; route.ts:10). Exito generico: toast "Cambios guardados" (page.tsx:14) y cierre del modal. Error: se muestra `e.message` en banner `role="alert"` (page.tsx:27) o dentro del modal/drawer (page.tsx:39-40).

| accion | pantalla/boton | efecto | mensaje de exito/error literal | archivo:linea |
|---|---|---|---|---|
| Cargar estado | al abrir / icono Actualizar | GET `/api/service`; siembra seed demo si no hay fila (Next) | error 401 "Inicia sesión para acceder"; 500 "No se pudo cargar el reservas. Intenta nuevamente."; pantalla "Preparando tu agenda…" + "Reintentar" | route.ts:8-9; page.tsx:9,18 |
| Nuevo cliente | Clientes > "Nuevo cliente" (`customer`) | agrega cliente | ok "Cambios guardados"; error "Indica nombre" | domain.ts:18; page.tsx:31,41-42 |
| Nuevo servicio | Servicios > "Nuevo servicio" (`service`) | agrega servicio activo | "Indica servicio"; "Número fuera de rango"; "El abono no puede superar el precio" | domain.ts:19; page.tsx:32,43 |
| Agregar profesional | Profesionales > "Agregar profesional" (`professional`) | agrega profesional con color fijo | "Nombre y jornada válidos requeridos"; "Selecciona días laborales"; "Selecciona servicios" | domain.ts:20; page.tsx:33,44 |
| Nueva reserva | boton primario "Nueva reserva", "Buscar horario disponible", "Reservar" desde cliente/servicio/espera (`booking`) | crea reserva Pendiente con snapshot de precio/duracion; si trae `waitId` marca espera Agendada | "Servicio no habilitado para el profesional"; "Selecciona cliente"; errores de disponibilidad (ver E); "Solicitud de espera incompatible" | domain.ts:21; page.tsx:26,29,31,32,34,45-48 |
| Reprogramar | drawer > "Reprogramar" (`reschedule`; solo Pendiente/Confirmada) | cambia fecha/hora/profesional, conserva precio; historial 'Reprogramada desde <fecha> <hora>' | "Solo se reprograman reservas pendientes o confirmadas"; "Profesional no habilitado"; disponibilidad (el propio id se ignora) | domain.ts:22; page.tsx:39,46-49 |
| Confirmar reserva | drawer (Pendiente) | status -> Confirmada | "Registra el abono mínimo para confirmar"; "Transición no permitida" | domain.ts:23; page.tsx:39 |
| Iniciar atención | drawer (Confirmada) | -> En atención | "Transición no permitida" | domain.ts:23 |
| Completar atención | drawer (En atención) | -> Completada | "Registra el saldo antes de completar" | domain.ts:23 |
| Cancelar / No asistió | drawer (Pendiente/Confirmada) > modal con motivo (`cancel`) | status y `reason`; abonos se conservan; modal dice "Los abonos se conservan. Registra un reembolso por separado si corresponde." | "Indica un motivo" | domain.ts:23; page.tsx:39,40,53 |
| Registrar pago | drawer "Registrar pago" (Pendiente/Confirmada/En atencion con saldo>0) (`payment`) | agrega pago positivo | "Reserva no admite abonos"; "Número fuera de rango"; "El pago supera el saldo"; "Método inválido"; "Indica referencia del comprobante"; aviso UI "Registro manual: confirma que el dinero fue recibido o devuelto antes de guardar." | domain.ts:24; page.tsx:39,52 |
| Registrar reembolso | drawer "Registrar reembolso" (Cancelada/No asistió con pagado>0) (`refund`) | agrega pago negativo, metodo 'Reembolso manual' | "Reembolso solo en reservas canceladas o inasistencias"; "Monto o referencia inválidos" | domain.ts:25; page.tsx:39,52 |
| Agregar nota | drawer > Historial > "Agregar nota" (`note`) | entrada en historial | "Escribe una nota" | domain.ts:30; page.tsx:39,53 |
| Bloquear horario | Agenda > "Bloquear horario" (`block`) | crea bloqueo | "Completa el bloqueo"; "Reprograma las reservas antes de bloquear" | domain.ts:26; page.tsx:29,50 |
| Quitar bloqueo | Agenda, tarjeta de bloqueo | borra bloqueo | "Bloqueo inexistente" | domain.ts:27; page.tsx:29 |
| Agregar solicitud de espera | Lista de espera > "Agregar solicitud" (`wait`) | crea espera Pendiente | "Completa la solicitud" | domain.ts:28; page.tsx:34 |
| Buscar cupo | Lista de espera > "Buscar cupo" | abre modal de reserva prellenado con `waitId` | (ver reserva) | page.tsx:34 |
| Cerrar solicitud | Lista de espera > "Cerrar" (`closeWait`) | espera -> Cerrada | "Solicitud no disponible" | domain.ts:29; page.tsx:34 |
| Guardar configuracion | Configuracion (`settings`) | actualiza name/phone/email/address | "Indica nombre" | domain.ts:31; page.tsx:37 |
| Buscar / filtrar | Reservas: texto (cliente+servicio+id) y filtro por estado ('Todas' + 6 estados); Clientes: por nombre | filtro en cliente | vacio: "No hay reservas en esta vista. Crea una para empezar." / "Sin solicitudes pendientes." | page.tsx:21,22,30,31,34 |
| Cambiar dia de agenda | selector de fecha en Resumen/Agenda | filtra reservas del dia, ordenadas por hora | - | page.tsx:20,28,29 |
| Imprimir ficha | drawer "Imprimir ficha" | `window.print()` (no es documento tributario) | - | page.tsx:39 |
| Descargar .ics | drawer "Descargar .ics" | ver F | - | page.tsx:39 |
| Exportar pagos / JSON / auditoria | Caja y abonos > Exportar; Portabilidad | ver F | - | page.tsx:35,36 |
| Acciones de transporte (servidor) | rechazos HTTP | 401 "Acceso no autorizado"; 403 "Origen no permitido"; 413 "Solicitud demasiado grande" (>500000); 409 "Hay cambios recientes. Recarga antes de continuar." y 409 "Otro cambio se guardó primero. Recarga y vuelve a intentar."; 400 con mensaje de la excepcion o "No se pudo guardar"; "Acción desconocida" | route.ts:10; domain.ts:32; page.tsx:14 (409 recarga estado) |

### E. Reglas de negocio

| regla | detalle | archivo:linea |
|---|---|---|
| Zona horaria y "hoy" | `today()` = fecha `en-CA` en `America/Santiago`; cabecera y historial formatean con `es-CL` y esa zona. Fechas y horas de reserva se guardan "naive" (date + HH:MM), sin tz | domain.ts:1; page.tsx:25,39 |
| Dia de la semana | `new Date(date+'T12:00:00Z').getUTCDay()` (mediodia UTC) para que los cambios de hora de Chile (abril/septiembre) no corran el dia; 0=domingo | domain.ts:15; tests/zona-horaria.test.mjs:5-8 |
| Validacion de fecha/hora | fecha `^\d{4}-\d{2}-\d{2}$` con round-trip ISO (rechaza 2026-02-30); hora `^([01]\d|2[0-3]):[0-5]\d$` | domain.ts:13-14 |
| Disponibilidad (`availability`) | profesional existente y `active` ("Profesional no disponible"); fecha/hora validas ("Fecha u hora inválida"); dia laboral en `p.days` ("Profesional no trabaja ese día"); `start>=minutes(p.start)` y `end<=minutes(p.end)` con `end = inicio + duracion + margen` ("Horario fuera de jornada, incluido margen de preparación") | domain.ts:15 |
| Solape con reservas | conflicto si mismo profesional, misma fecha, id distinto de `ignore`, estado distinto de Cancelada y No asistió, y `start < b.inicio+b.duration+b.buffer && end > b.inicio`. Intervalos semiabiertos, margen incluido a ambos lados (la reserva existente aporta su margen; la nueva aporta el suyo) -> "El horario se superpone con otra reserva". Completada SI ocupa cupo ("conservan su espacio historico") | domain.ts:15; docs/INSTALACION.md:39 |
| Solape con bloqueos | `start < minutes(b.end) && end > minutes(b.start)` -> "Horario bloqueado" (incluye margen de la nueva reserva) | domain.ts:15 |
| Slots ofrecidos | cada 15 min desde `p.start` hasta antes de `p.end`; vacio si servicio inactivo o profesional no lo presta; usa `availability` en try/catch; se calcula tambien en cliente para el selector "Horario disponible" | domain.ts:16; page.tsx:48 |
| Servicio habilitado | profesional debe tener `serviceId` en `serviceIds` y el servicio estar activo | domain.ts:21, :22 |
| Snapshot de precio | precio, abono, duracion, margen y nombre se copian a la reserva; ignorar cualquier `price` del cliente; reprogramar conserva precio original | domain.ts:21-22; domain.test.mjs:3; page.tsx:49 |
| Numeracion de reservas | `max(1000, ids...)+1` (el seed usa 1001 y 1002); visible como `RE-<id>` | domain.ts:21; page.tsx:22 |
| Abono para confirmar | `paid(b)>=b.deposit` ("Registra el abono mínimo para confirmar"); `paid` = suma de `payments.amount` (reembolsos restan) | domain.ts:5, :23 |
| Saldo para completar | `paid(b)>=b.price` | domain.ts:23 |
| Motivo obligatorio | Cancelada / No asistió exigen `reason` no vacio, guardado en `b.reason` | domain.ts:23 |
| Reprogramacion | solo Pendiente/Confirmada; se verifica disponibilidad ignorando la propia reserva; se registra historial; puede cambiar de profesional si presta el servicio | domain.ts:22 |
| Pagos | rechazados en Cancelada/No asistió; entero >=1 y <=100000000; total pagado <= precio; metodo en lista cerrada; referencia obligatoria; fecha = servidor | domain.ts:12, :24 |
| Reembolsos | solo Cancelada/No asistió; monto <= pagado actual; referencia obligatoria; los abonos NO se devuelven automaticamente al cancelar | domain.ts:25; page.tsx:53 |
| Bloqueo vs reservas | no se puede bloquear si hay reserva ACTIVA (Pendiente/Confirmada/En atención) traslapada (con su margen) -> "Reprograma las reservas antes de bloquear"; el bloqueo NO valida dia laboral ni jornada ni que `end>start` sea el mismo dia mas alla de comparar strings | domain.ts:26 |
| Lista de espera | agendar exige espera Pendiente con mismo cliente y servicio que la reserva; se marca Agendada en la misma mutacion (atomico) | domain.ts:21; domain.test.mjs:7 |
| Rangos de entrada | name <=150, phone <=50, email <=150, notes <=2000, category <=80, specialty <=100, address <=300, detail audit <=200, referencia pago <=150; `str()` hace trim y corta silenciosamente | domain.ts:11 |
| Bloqueo optimista | cada POST debe traer `revision` igual a la actual; UPDATE condicionado `WHERE revision=row.revision`; si falla, 409 | route.ts:10; page.tsx:14 |
| Limite de cuerpo y origen | 500000 caracteres; POST con `Origin` distinto -> 403 | route.ts:10; portable/server.mjs:26,32 |
| Auditoria | cada mutacion exitosa antepone un AuditEntry | domain.ts:32 |
| Fechas pasadas | permitidas (regularizacion administrativa); no hay anticipacion minima ni maxima, ni aforo, ni limite por dia | docs/INSTALACION.md:39; domain.ts:15 (no hay chequeo) |
| Importacion (validateTransfer) | formato 'hefesto-reservas' y `schemaVersion===1`; 7 colecciones arreglo con ids string unicos no vacios; settings.name; servicios: precio/abono/duracion>=1/margen enteros y `deposit<=price`; profesionales con serviceIds existentes, days arreglo, start/end `\d{2}:\d{2}`; reservas con FKs existentes, status en `stages`, id numerico, fecha/hora con formato, pagos con `amount` entero y `reference`, `0<=pagado<=price` ("Saldo inválido"); bloqueos y esperas con FKs | lib/transfer.ts:2 |
| Contrasena y acceso (portable) | ADMIN_PASSWORD >=16 chars; scrypt+timingSafeEqual; max 10 intentos por IP en 15 min (429 "Demasiados intentos. Intenta en 15 minutos."); 401 "Contraseña incorrecta"; sesion cookie HttpOnly SameSite=Strict 43200 s (12 h) | portable/server.mjs:14,23,27 |
| Aforo / anticipacion / cancelacion con plazo / depositos automaticos | no existe | - |

### F. Reportes y exportaciones propios del dominio

| reporte/exportacion | contenido | donde | archivo:linea |
|---|---|---|---|
| Resumen (KPIs) | Reservas de hoy activas (`date===today()` y `active`); Recaudacion registrada = suma historica de `paid` de todas las reservas (neta de reembolsos); Saldo por cobrar = suma `price-paid` de reservas no Cancelada/No asistió; N de clientes; equipo con citas activas de hoy por profesional | pantalla Resumen | page.tsx:20,28 |
| Jornada / Agenda por profesional | reservas del dia ordenadas por hora, por profesional, mas bloqueos del dia; "N atenciones activas" | Agenda | page.tsx:20,29 |
| Listado de reservas | busqueda texto + filtro estado; columnas cliente/reserva, servicio (duracion+margen), profesional, fecha y hora inicio-fin (`time + duration`, sin margen), estado, saldo | Reservas | page.tsx:22,30 |
| Caja y abonos | tabla de movimientos (fecha UTC `slice(0,10)`, reserva/cliente, metodo, referencia, monto), ordenada por fecha desc; aviso "No procesa tarjetas, emite boletas ni abre una caja fiscal." | Caja y abonos | page.tsx:35 |
| Exportar pagos | `pagos-reservas.json`: lista plana de pagos con `bookingId` | boton "Exportar" | page.tsx:35 |
| Respaldo completo JSON | `hefesto-reservas.json` = `{format, version:1, exportedAt, state}` | Portabilidad > "Exportar JSON" | page.tsx:36 |
| Exportar auditoria | `auditoria-reservas.json` = `s.audit` | Portabilidad | page.tsx:36 |
| Ficha imprimible | impresion del drawer del navegador | drawer | page.tsx:39 |
| iCalendar (.ics) por reserva | VEVENT con `UID:<id>@hefesto-reservas`, `DTSTAMP`, `DTSTART/DTEND;TZID=America/Santiago`, `SUMMARY` = serviceName, `DESCRIPTION` = "Reserva RE-<id> · <profesional>"; escapa `\`, salto de linea, `,` y `;`; DTEND = inicio + duration (sin margen); archivo `reserva-<id>.ics`; sin bloque VTIMEZONE; sin sincronizacion | drawer "Descargar .ics" | page.tsx:39 |
| Transferencia por CLI | `portable/tools/transfer.mjs validate/import/export` (importador conserva ids y rechaza sobrescribir instancias con datos) | CLI de servidor | docs/INSTALACION.md:19-24 |
| Respaldo operativo | scripts/respaldar.sh / restaurar.sh (infra; fuera de alcance del dominio) | CLI | README.md "Respaldos" |
| Reporte por periodo, por profesional, ocupacion, cohortes, PDF, Excel | no existe | - | - |

### G. Integracion con Odoo

- Naturaleza: SOLO preparacion offline de CSV; no hay cliente Odoo, ni XML-RPC/JSON-RPC, ni sincronizacion, ni host de Odoo (README.md "Alcance de la integracion Odoo"; docs/SUPABASE.md seccion 3). El test lo impone: el script no puede contener `xmlrpc|jsonrpc|8069|import requests|urllib|socket|http` y debe declararse offline (tests/odoo-csv.test.mjs:9-14,22-24). El README menciona un modulo `odoo/` como "codigo fuente para instalar a mano", pero ese directorio NO existe en origin/main (no aparece en el arbol).
- Uso: `python3 migration/prepare_odoo.py respaldo.json salida` (prepare_odoo.py:4; docs/INSTALACION.md:27). Acepta el JSON de respaldo (`p.get('state',p)`); aborta con 'Formato incompatible' si `format!='hefesto-reservas'` (prepare_odoo.py:5-6). No usa `validateTransfer`.
- Salidas (CSV UTF-8 con BOM `utf-8-sig`; separador coma por defecto del modulo csv):

| archivo | columnas | linea |
|---|---|---|
| 01_contactos.csv | ID externo (`hefesto_customer_<id>`), Nombre, Correo, Teléfono (no exporta notes) | prepare_odoo.py:11 |
| 02_servicios.csv | ID externo (`hefesto_service_<id>`), Nombre, Categoría, Precio CLP, Duración min, Margen min, Abono CLP | :12 |
| 03_profesionales_revision.csv | ID externo (`hefesto_professional_<id>`), Nombre, Especialidad, Servicios referencia (ids unidos por `;`), Inicio, Fin, Días 0 domingo (`;`) | :13 |
| 04_reservas_revision.csv | ID externo (`hefesto_booking_<id>`), Cliente referencia, Servicio referencia, Profesional referencia, Fecha Santiago, Hora Santiago, Duración min, Estado, Precio CLP, Pagado neto CLP (no exporta buffer, notas, motivo, historial) | :14 |
| 05_pagos_conciliacion.csv | ID, Reserva referencia, Fecha ISO, Monto CLP, Método, Referencia | :15 |
| respaldo_completo.json | estado completo (incluye bloqueos, espera, historial, auditoria) | :16 |
| LEEME.txt | "Archivos de preparación, no sincronización ni addon. Mapear campos y relaciones en la versión y módulos de Odoo del destino. Probar primero en una base de ensayo. Pagos solo para conciliación: no crean asientos. Días 0=domingo. Fechas y horas de reservas en America/Santiago: convertir con la zona horaria, no usar desfase UTC fijo. Bloqueos, lista de espera e historial completos en JSON." | :17 |

- Modelos Odoo asumidos (implicitos, nunca nombrados en el codigo): contactos (res.partner), servicios (producto/servicio), profesionales y reservas "para revision" (el LEEME pide mapear en destino; ningun modelo ni modulo de citas esta fijado). Pagos NO generan asientos contables. El "ID externo" con prefijo `hefesto_<entidad>_` sirve para idempotencia al importar.
- Que NO existe: sincronizacion bidireccional, credenciales Odoo, mapeo automatico a res.partner/product/calendar, facturacion/boleta, asientos, importacion desde Odoo, test de contenido de los CSV (los tests solo miran el codigo fuente).

### H. Datos personales (solo nombres de campo)

| campo | entidad | finalidad probable |
|---|---|---|
| name, phone, email, notes | Customer | identificar y contactar al cliente; notas libres (posible dato sensible: salud, preferencias) |
| notes | Booking, WaitlistRequest | observaciones de la atencion (posible dato sensible) |
| reason | Booking | motivo de cancelacion / inasistencia (texto libre) |
| text | HistoryEntry | historial de gestion, notas libres |
| reference, method, amount | Payment | conciliacion de pagos (referencia de comprobante bancario) |
| name, specialty | Professional | datos de personal/trabajadores |
| actor | AuditEntry | trazabilidad (en la variante Next es el email del usuario administrador) |
| name, address, phone, email | Settings | datos del negocio (no personales salvo persona natural) |
| owner / workshop_id | tabla `reservas` | identificador de tenant (en Next: userId de ChatGPT) |
| token_hash | Session | autenticacion (hash sha256, no el token) |

Observaciones: los datos van en claro dentro del blob JSON (no hay cifrado por campo); los CSV de Odoo y el JSON de respaldo exportan contactos completos; no hay consentimiento, base de licitud, retencion ni derecho de eliminacion/supresion de cliente (no existe borrar cliente).

### I. Tests que describen comportamiento

| archivo | nombre del test | comportamiento que afirma | aceptacion Pest propuesta |
|---|---|---|---|
| tests/domain.test.mjs:3 | reservas calculan precio y margen en servidor, sin solapamientos | precio sale del servicio (aunque el cliente mande `price:1`); 10:00 (45+15) ocupa hasta 11:00; 10:45 -> /superpone/; 11:00 ok; domingo -> /trabaja/; 18:30 -> /jornada/ | `it` crea reserva con price manipulado y espera 22000; 422 en solape, domingo y fuera de jornada |
| tests/domain.test.mjs:4 | abonos, atención, saldo y transición final | confirmar sin abono -> /abono/; con 5000 confirma; En atención; completar sin saldo -> /saldo/; con 17000 completa; pagado=22000; Completada->Cancelada -> /Transición/ | flujo feature de transiciones con pagos manuales y rechazo de transicion desde estado terminal |
| tests/domain.test.mjs:5 | cancelación conserva pago, reembolso no excede recibido y libera cupo | cancelar conserva pago (5000); reembolso 5001 falla; 5000 deja neto 0; el mismo horario vuelve a estar libre | cancelar, reembolsar mas de lo pagado falla, neto cero y mismo slot reservable otra vez |
| tests/domain.test.mjs:6 | bloqueo y reprogramación conservan integridad | no se bloquea sobre reserva activa (/Reprograma/); bloqueo 12:00-13:00 impide reprogramar a 12:00 (/bloqueado/) y desaparece de `slots`; reprogramar a 11:00 conserva precio 22000 | bloqueo sobre reserva activa 422; reprogramacion a bloqueo 422; slot no listado; precio inmutable |
| tests/domain.test.mjs:7 | lista de espera se agenda atómicamente y respaldo preserva IDs | reservar con `waitId` marca 'Agendada'; `validateTransfer` devuelve el mismo estado; FK rota -> /Reserva/ | reserva con waitlist_id cambia estado en una transaccion; import/export round-trip conserva ids; FK invalida rechaza |
| tests/zona-horaria.test.mjs:13 | los helpers de hora y turno son coherentes | `minutes('09:30')=570`, `clock(570)='09:30'`, `clock(1439)='23:59'` | test unitario del helper de minutos/hora (HH:MM <-> minutos) |
| tests/zona-horaria.test.mjs:21 | el domingo se rechaza aunque sea el dia del cambio de hora de abril | 2026-04-05 rechazado | dataset con fechas 2026-04-05 y 2026-09-06 (domingo) -> rechazo con tz America/Santiago |
| tests/zona-horaria.test.mjs:26 | el domingo se rechaza el dia del cambio de hora de septiembre | 2026-09-06 rechazado | idem |
| tests/zona-horaria.test.mjs:31 | el sabado sigue disponible en los dias de cambio de hora | 2026-04-04 y 2026-09-05 10:00 permitidos | sabados DST aceptados |
| tests/zona-horaria.test.mjs:36 | la semana laboral no se corre un dia alrededor de los cambios de hora | domingos (03-01, 04-05, 09-06, 11-01) rechazados y `slots=[]`; laborales con slots | dataset de domingos sin slots y laborales con slots |
| tests/zona-horaria.test.mjs:49 | la disponibilidad respeta la jornada, el margen y las reservas existentes | 08:00 y 19:00 fuera de jornada; con reserva 10:00 (45+15), 10:30 solapa y 11:15 NO (nota: 11:00 seria el limite; el test usa 11:15 con duracion 45 mas margen 15 -> fin 12:15 <= 19:00) | limites exactos de jornada y de margen |
| tests/zona-horaria.test.mjs:57 | una reserva cancelada no bloquea el horario | Cancelada libera el slot | estado Cancelada excluido del chequeo de solape |
| tests/zona-horaria.test.mjs:62 | slots no ofrece un servicio que el profesional no presta | `slots` vacio si el profesional no presta el servicio o no existe | `GET slots` devuelve [] para combinacion no habilitada |
| tests/zona-horaria.test.mjs:67 | los estados de la reserva son los que la UI documenta | `stages` exactos y orden; `active` solo true en Pendiente/Confirmada/En atención; 'No asistio' (sin tilde) no es activo | enum de estados con los 6 valores exactos (con acentos) y scope `active` |
| tests/odoo-csv.test.mjs:8 | la preparacion Odoo no tiene ningun mecanismo de conexion | el script no contiene xmlrpc/jsonrpc/8069/requests/urllib/socket/http | (no portable a Pest; test de arquitectura: el exportador Odoo no hace llamadas HTTP, `Http::fake()` + `Http::assertNothingSent()`) |
| tests/odoo-csv.test.mjs:12 | la preparacion Odoo se declara offline | el script se declara preparacion/offline ("mapear y validar en Odoo") | Pest: salida/README declara exportacion offline |
| tests/odoo-csv.test.mjs:16 | exporta CSV, el JSON completo y su LEEME | >=4 CSV (hay 5), `respaldo_completo.json`, `LEEME.txt` | comando artisan genera 5 CSV + JSON + LEEME en directorio de salida |
| tests/odoo-csv.test.mjs:22 | no publica datos personales en crudo ni imprime secretos | ningun `print(...password|clave|secret)` | el comando no imprime secretos |

Otros tests (tests/portable.test.mjs, esquema-supabase.test.mjs, catalogo, ci, despliegue, contraste, imagen, scripts, respaldo, backup_restore.bats) son de infraestructura/despliegue/accesibilidad y no se catalogaron como dominio.

Huecos de cobertura (comportamiento SIN test): matriz completa de transiciones invalidas, `deposit<=price`, rango `duracion 15..480`, `validDay` (30 de febrero), pago > saldo, metodo invalido, reembolso en estado activo, nota, settings, `closeWait`, `unblock`, auditoria, conflicto de revision 409.

### J. Para el IR v1 (borrador)

Convencion: `soft_deletes` = el dominio hoy no borra salvo `Block` (borrado fisico) y `Waitlist` (cierra por estado); `auditable` = ya hay AuditEntry global; `rls_isolated` = aislamiento por tenant (hoy: una fila por `owner`/`workshop_id`; en Laravel: `business_id`/scope global).

| name | table | soft_deletes? | auditable? | rls_isolated? | fields[name:type] | relations[] | state_machine | business_rules[] |
|---|---|---|---|---|---|---|---|---|
| Business (Settings) | businesses | no | si | tenant raiz | name:string150, address:string300, phone:string50, email:string150, currency:string(CLP), demo:bool, revision:uint | hasMany todas | - | name obligatorio; revision para bloqueo optimista |
| Customer | customers | recomendable si (Ley 21.719; hoy no existe borrar) | si | si | name:string150, phone:string50, email:string150, notes:text | hasMany Booking, hasMany WaitlistRequest | - | name obligatorio |
| Service | services | si (en vez de eliminar, `active`) | si | si | name:string150, category:string80, duration:int(15..480), buffer:int(0..120), price:int CLP, deposit:int CLP, active:bool | belongsToMany Professional | - | deposit<=price; enteros seguros <=100000000 |
| Professional | professionals | si (`active`) | si | si | name:string150, specialty:string100, start:time, end:time, days:json[int 0..6], color:string, active:bool | belongsToMany Service (pivot professional_service), hasMany Booking, hasMany Block | - | end>start; days no vacio; >=1 servicio; color fijo #9d7354 |
| Booking | bookings | no (estados terminales) | si | si | number:int(unico por negocio, desde 1001), customer_id, service_id, professional_id, date:date, time:time, duration:int, buffer:int, service_name:string, price:int, deposit:int, status:enum, notes:text, reason:text | belongsTo Customer/Service/Professional; hasMany Payment; hasMany BookingHistory; hasOne WaitlistRequest (origen) | Pendiente->{Confirmada,Cancelada,No asistió}; Confirmada->{En atención,Cancelada,No asistió}; En atención->{Completada}; terminales: Completada, Cancelada, No asistió | disponibilidad (jornada, dia, solape con margen, bloqueos, estados Cancelada/No asistió liberan); snapshot de precio/duracion; confirmar exige pagado>=abono; completar exige pagado>=precio; motivo en cancelar/no asistió; reprogramar solo Pendiente/Confirmada |
| Payment | payments | no (inmutable; reembolso = monto negativo) | si | si | booking_id, amount:int (signo), method:enum(Transferencia,Efectivo,Tarjeta externa,Reembolso manual), reference:string150, paid_at:datetime(UTC) | belongsTo Booking | - | pago: >=1, total<=precio, no en Cancelada/No asistió, referencia obligatoria; reembolso: solo Cancelada/No asistió, <=pagado |
| BookingHistory | booking_histories | no | (es el propio historial) | si | booking_id, text:text, created_at:datetime | belongsTo Booking | - | orden mas reciente primero; entradas automaticas por cada cambio |
| Block | blocks | no (borrado fisico) | si | si | professional_id, date:date, start:time, end:time, reason:string | belongsTo Professional | - | end>start; no sobre reservas activas; bloquea slots con margen |
| WaitlistRequest | waitlist_requests | no | si | si | customer_id, service_id, date:date, notes:text, status:enum | belongsTo Customer, Service | Pendiente->{Agendada,Cerrada}; Agendada y Cerrada terminales | agendar exige Pendiente + mismo cliente y servicio; se marca Agendada en la misma transaccion |
| AuditEntry | audit_entries | no | n/a | si | actor:string, action:string, reference:string, detail:string200, created_at:datetime | - | - | una fila por mutacion exitosa |

Reglas transversales a modelar: zona horaria America/Santiago (day-of-week calculado a mediodia UTC; `date` + `time` locales sin tz); slots cada 15 min; unica accion por transaccion con control de `revision` (409 si desfasada); `Booking.number` correlativo por negocio; exportaciones JSON respaldo/pagos/auditoria, .ics y 5 CSV Odoo offline.

Hallazgos sorprendentes del analisis: (1) No hay entidades en tablas: todo es un blob JSON por tenant, sin editar ni eliminar clientes/servicios/profesionales, y `active` nunca cambia. (2) El README promete un modulo `odoo/` que no existe en origin/main; la "integracion Odoo" es solo 5 CSV. (3) El test zona-horaria "respeta jornada/margen" usa 11:15 como hora libre cuando el limite real seria 11:00 (la afirmacion es mas debil que la regla). (4) Las fechas de pago se muestran como `date.slice(0,10)` en UTC, no en Santiago, y puede desfasar un dia vs la reserva. (5) El bloqueo no valida dia laboral ni jornada del profesional. (6) Cancelar no devuelve abonos; el reembolso es una accion manual separada. (7) `active()`/`stages` y el test de 'No asistio' sin tilde: el test pasa por no coincidir, no por regla. (8) Next usa `owner`=userId de ChatGPT, portable usa `WORKSHOP_ID` y contrasena unica: dos modelos de identidad distintos para el mismo dominio.


---

## 2.2 Cotizaciones (hefesto-cotizaciones-supabase-odoo)

### A. Resumen del dominio

Aplicación privada, de un solo administrador, para preparar propuestas comerciales (cotizaciones) en CLP: clientes, catálogo de productos/servicios, cotizaciones con líneas, descuento por línea e impuesto (IVA) configurable, vigencia, duplicación, registro manual de entrega/aceptación/rechazo/anulación, tareas de seguimiento y registro manual de cobros y devoluciones. El documento imprimible (Imprimir / PDF del navegador) NO es documento tributario. No envía correos, no tiene portal de aceptación, no procesa pagos y no sincroniza con Odoo (solo exporta CSV de preparación).
Todo el estado de una instancia es UN blob JSON (`format:'hefesto-cotizaciones'`, `schemaVersion:1`) mutado por una única función `mutate(state, action, actor)` en `lib/domain.ts:12-31`, con control de concurrencia optimista por `revision`. Fuente medida: `origin/main`. Dominio puro en `lib/domain.ts` (31 líneas minificadas), UI monolítica en `app/page.tsx` (59 líneas).

### B. Entidades y campos

Persistencia HOY (todas las entidades de negocio van dentro de un único blob JSON por instancia; no existen tablas SQL por entidad):
- Variante Sites/D1 (SQLite, drizzle): tabla `cotizaciones` (`owner` text PK, `data` text NOT NULL con JSON, `revision` integer NOT NULL default 0) en `db/schema.ts:2`, `drizzle/0000_nasty_dreadnoughts.sql:1-5`. `owner` = userId de ChatGPT (`app/api/service/route.ts:8-10`).
- Variante portable (la que se despliega): SQLite `workshop` (id=1, data, revision) o Supabase `hefesto_cotizaciones_states` (`workshop_id` text PK, `state` jsonb CHECK objeto, `revision` bigint >=0, `updated_at` timestamptz) y `hefesto_cotizaciones_sessions` (`workshop_id` FK ON DELETE CASCADE, `token_hash`, `expires` bigint; PK compuesta; índice por `expires`) en `supabase/migrations/202610130001_hefesto_taller.sql:4-16`. RLS activado, sin políticas, solo `service_role` (`:17-23`). `portable/storage.mjs:2-3`.

Tabla de "ámbito instancia" (la instancia = 1 `workshop_id`/owner; equivale a un tenant):

| Entidad | Persistencia | Clave | Relaciones | Unicidad |
|---|---|---|---|---|
| settings (emisor) | objeto único en blob (`s.settings`) | ninguna (1 por instancia) | se copia a `quote.issuer` | n/a |
| customers | array en blob | `id` string (uuid; seed `c1..c3`) | referenciado por `quote.customerId` | solo id (validateTransfer `lib/transfer.ts:2`); NO hay unicidad de nombre/RUT/correo |
| catalog (productos/servicios) | array en blob | `id` string (uuid; seed `p1..p5`) | referenciado por `line.productId` | `sku` único (`domain.ts:14` "Código duplicado") |
| quotes | array en blob (`unshift`, más nueva primero) | `id` string numérico correlativo (`max(1000,...)+1`, `domain.ts:15`; seed 1001-1003); se muestra `COT-<id>` | `customerId`; contiene lines, payments, history | id único; correlativo global de la instancia |
| quote.lines | array embebido en quote | `id` uuid (seed `l<quoteId>`) | `productId` -> catalog | id único por cotización (`transfer.ts:2`) |
| quote.payments | array embebido | `id` uuid | pertenece a quote | id |
| quote.history | array embebido (`unshift`) | sin id | pertenece a quote | n/a |
| tasks | array en blob | `id` uuid (seed `t1`) | `quoteId` -> quotes | id |
| audit | array en blob (`unshift`, sin tope) | `id` uuid | `reference` = `a.id` libre (sin FK) | id |
| sessions (solo portable) | tabla SQL | (`workshop_id`,`token_hash`) | -> states | PK compuesta |

**settings** (`domain.ts:30`; seed `domain.ts:8`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| name | string(150) | si | `check(str(a.name),'Indica nombre')`; seed 'Hefesto Studio' |
| rut | string(30) | no | referencia, sin validar dígito verificador |
| email | string(150) | no | `type=email` solo en UI |
| phone | string(50) | no | |
| address | string(300) | no | |
| taxRate | int 0-100 | si | `num(...,0,100)`; seed 19 |
| validDays | int 1-365 | si | días de vigencia al duplicar; seed 15 |
| terms | string(6000) | no | condiciones por defecto; seed '50% de anticipo para iniciar. Saldo contra entrega. Plazos sujetos a recepción de contenidos y aprobación del cliente.' |

**customers** (`domain.ts:13`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string uuid | auto | |
| name | string(150) | si | 'Indica cliente' |
| contact | string(150) | no | |
| rut | string(30) | no | |
| email | string(150) | no | |
| phone | string(50) | no | |
| address | string(300) | no | |
| notes | string(2000) | no | |

No existe borrado ni desactivación de clientes.

**catalog** (`domain.ts:14`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string uuid | auto | |
| name | string(150) | si | |
| sku | string(50) | si | único en catálogo |
| category | string(80) | no | |
| unit | string(30) | no | default 'unidad' (en UI default 'servicio') |
| price | int 0-100.000.000 | si | CLP neto, entero (`num`) |
| taxable | boolean | si | `a.taxable===true` |
| description | string(2000) | no | |
| active | boolean | si | `a.active!==false` (default true); inactivo no se puede agregar a líneas |

No existe borrado de ítems; no hay stock ("Sin control de stock", `page.tsx:32`).

**quotes** (`domain.ts:15-16,20-24`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string numérico | auto | correlativo `max(1000,...ids)+1`; regex `^\d+$` en validateTransfer |
| title | string(200) | si | 'Indica cliente y título' |
| customerId | string -> customers.id | si | |
| customerSnapshot | objeto (copia completa del cliente, incluye id y notes) | auto | se refresca solo con `editQuote` en borrador |
| issuer | objeto (copia de settings) | auto | idem |
| date | YYYY-MM-DD (zona America/Santiago) | auto | `today()` |
| validUntil | YYYY-MM-DD válido | si | `day()`: formato y fecha real; en creación no se exige >= hoy |
| taxRate | int 0-100 | auto/edit | se copia de settings al crear; editable en borrador |
| terms | string(6000) | auto/edit | copia de settings.terms |
| status | enum Borrador/Enviada/Aceptada/Rechazada/Anulada | auto | `stages` `domain.ts:4`; "Vencida" es derivado, no almacenado (`domain.ts:5`) |
| lines | array line | auto | máx 100 |
| payments | array payment | auto | |
| history | array {date ISO, text, actor?} | auto | |
| sentAt | ISO datetime | opcional | al enviar |
| sentReference | string(2000) | opcional | canal/destinatario de entrega |
| acceptance | objeto {receiver(150), reference(2000), recordedBy, date ISO} | opcional | al aceptar |
| reason | string(2000) | opcional | motivo de rechazo o anulación (mismo campo) |
| sourceId | string | opcional | id de la cotización origen al duplicar |

**quote.lines** (`domain.ts:17-18`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string uuid | auto | |
| productId | string -> catalog.id | si | validateTransfer exige que exista |
| name | string(150) | si | copia fijada del ítem; editable por línea |
| description | string(2000) | no | copia fijada |
| unit | string | auto | copia fijada del ítem; NO editable en `editLine` |
| qty | int 1-10000 | si | |
| price | int 0-100.000.000 | si | neto unitario; al agregar viene del catálogo (no del formulario); editable por línea |
| discount | int 0-100 | si | porcentaje |
| taxable | boolean | si | al agregar viene del ítem; editable por línea |

**quote.payments** (`domain.ts:25-26`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | auto | |
| date | ISO datetime | auto | momento del registro (no editable) |
| amount | int | si | positivo = cobro (>=1); negativo = reembolso |
| method | enum 'Transferencia','Efectivo','Tarjeta externa','Reembolso manual' | si | 'Reembolso manual' solo lo asigna el refund |
| reference | string(150) | si | comprobante |

**tasks** (`domain.ts:27-28`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | auto | |
| quoteId | string -> quotes.id | si | |
| title | string(200) | si | |
| due | YYYY-MM-DD | si | |
| notes | string(2000) | no | |
| status | enum 'Pendiente','Completada' | auto | |
| completedAt | ISO datetime | opcional | |

**audit** (`domain.ts:31`): id uuid, date ISO, actor, action (= `a.type`), reference (`a.id||''`), detail (`str(a.title||a.name||a.reason,200)`). Se antepone en TODA mutación exitosa; sin tope.

**Envoltorio del estado**: `format:'hefesto-cotizaciones'`, `schemaVersion:1`, `demo:boolean` (solo seed), settings, customers, catalog, quotes, tasks, audit (`domain.ts:8`). Sesión de acceso: `token_hash`, `expires` (12 h; `portable/server.mjs:23`).

### C. Estados y transiciones

Máquina de la cotización (campo `status`; `stages` = Borrador, Enviada, Aceptada, Rechazada, Anulada, `domain.ts:4`). "Vencida" no es estado: `expired(q)` = `status==='Enviada' && validUntil < today()` (`domain.ts:5`), solo se calcula y se muestra (`page.tsx:7,25,30`).

| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| (inicio) | -> Borrador | acción `quote` (Nueva cotización) y `duplicate` | `domain.ts:15`, `domain.ts:24` |
| Borrador | -> Enviada (`send`); -> Anulada (`void`) | administrador; `send` exige >=1 línea, total>0, vigencia no vencida y referencia de entrega | `domain.ts:20`, `domain.ts:23` |
| Enviada | -> Aceptada (`accept`, solo si vigente); -> Rechazada (`reject`, aunque esté vencida); -> Anulada (`void`) | administrador, registra tras hecho externo | `domain.ts:21,22,23` |
| Aceptada | -> Anulada (`void`, solo si neto pagado = 0); admite `payment`/`refund` sin cambiar estado | administrador | `domain.ts:23,25,26` |
| Rechazada | -> Anulada (`void`) (único movimiento; no hay reapertura; se puede `duplicate`) | administrador | `domain.ts:23` |
| Anulada | terminal (void bloqueado: `status!=='Anulada'`); `duplicate` sigue disponible | n/a | `domain.ts:23`, botón oculto `page.tsx:40` |
| Vencida (derivada) | no almacenado; bloquea `accept` ('vigente') y oculta botón "Registrar aceptación"; sigue permitiendo reject/void/duplicate | cálculo por fecha | `domain.ts:5,21`; `page.tsx:40` |

Máquina de la tarea (`status`):

| estado | transiciones | disparador | archivo:línea |
|---|---|---|---|
| (inicio) | -> Pendiente | acción `task` | `domain.ts:27` |
| Pendiente | -> Completada (`finishTask`, setea `completedAt`) | administrador (check en Seguimiento o "Marcar completada") | `domain.ts:28`; `page.tsx:33,40` |
| Completada | terminal (no reabrir, no editar, no borrar) | n/a | `domain.ts:28` ('Tarea no disponible') |

Observación: `void` se permite también desde Borrador (no hay "eliminar borrador"); un borrador solo se "anula".

### D. Acciones del usuario

Todas las mutaciones van por `POST /api/service` con `{revision, action}`; éxito = toast 'Cambios guardados' (`page.tsx:15`, 2,5 s); error = mensaje del `Error` mostrado en banner `role="alert"` (`page.tsx:28`) o en el modal (`page.tsx:43`). Si 409 la UI recarga el estado. Los mensajes de error son los del `check(...)` citados.

| acción (`type`) | pantalla/botón | efecto | mensaje de error literal | archivo:línea |
|---|---|---|---|---|
| customer | Clientes > "Nuevo cliente" (modal 'Nuevo cliente') | agrega cliente | 'Indica cliente' | `domain.ts:13`; `page.tsx:31,43-45` |
| editCustomer | Clientes > lápiz (modal 'Editar cliente') | actualiza cliente (NO toca snapshots de cotizaciones) | 'Indica cliente'; 'Cliente no encontrado' | `domain.ts:13`; `page.tsx:31` |
| product | Catálogo > "Nuevo ítem" | agrega ítem | 'Indica nombre y código'; 'Código duplicado'; 'Número fuera de rango' | `domain.ts:14`; `page.tsx:32,46-47` |
| editProduct | Catálogo > lápiz (modal 'Editar ítem'; casilla "Disponible para nuevas cotizaciones") | actualiza ítem (no toca líneas existentes) | idem + 'Ítem no encontrado' | `domain.ts:14` |
| quote | "Nueva cotización" (cabecera, Resumen, "Cotizar" en cliente) | crea Borrador con snapshot cliente/emisor, tasa y condiciones de settings; abre el drawer de la nueva | 'Indica cliente y título'; 'Fecha inválida' | `domain.ts:15`; `page.tsx:15,28,48` |
| editQuote | Drawer > Propuesta > "Datos y condiciones" (solo Borrador) | edita título, cliente, vigencia, impuesto %, condiciones; refresca snapshot cliente y emisor; historial 'Datos y condiciones actualizados' | 'Solo se modifica una cotización en borrador'; 'Indica título'; 'Cliente no encontrado'; 'Fecha inválida' | `domain.ts:16`; `page.tsx:39,48-49` |
| line | Drawer > "Agregar ítem" (solo Borrador) | agrega línea con precio/unidad/impuesto del catálogo; historial 'Ítem agregado: <nombre>' | 'Máximo 100 líneas'; 'Selecciona un ítem activo'; 'Número fuera de rango' | `domain.ts:17`; `page.tsx:39,50-51` |
| editLine | Drawer > "Editar ítems del borrador" > lápiz | edita nombre, descripción, cantidad, precio, descuento, taxable; historial 'Línea actualizada: <nombre>' | 'Línea inválida' | `domain.ts:18`; `page.tsx:39,47,51` |
| removeLine | misma lista > papelera | elimina la línea (sin confirmación); historial 'Línea eliminada' | 'Línea no encontrada' | `domain.ts:19`; `page.tsx:39` |
| send | Gestión > "Registrar entrega" | Borrador->Enviada; guarda `sentAt`, `sentReference`; historial 'Entrega registrada manualmente: <ref>' | 'Agrega ítems con total mayor a cero'; 'La vigencia ya terminó'; 'Indica cómo y a quién entregaste la propuesta' | `domain.ts:20`; `page.tsx:40,52` |
| accept | Gestión > "Registrar aceptación" (solo Enviada vigente) | Enviada->Aceptada; guarda `acceptance`; historial 'Aceptación registrada: <receptor>' | 'Solo se acepta una propuesta enviada y vigente'; 'Registra nombre, referencia y confirmación del cliente' | `domain.ts:21`; `page.tsx:40,53` |
| reject | Gestión > "Registrar rechazo" (Enviada) | Enviada->Rechazada; `reason`; historial 'Rechazo: <motivo>' | 'Indica motivo en una propuesta enviada' | `domain.ts:22`; `page.tsx:40,54` |
| void | Gestión > "Anular propuesta" (cualquier estado salvo Anulada) | ->Anulada; `reason`; historial 'Anulada: <motivo>' | 'Indica motivo'; 'Registra la devolución del dinero antes de anular' | `domain.ts:23`; `page.tsx:40,54` |
| duplicate | Drawer > "Duplicar" (cualquier estado) | nueva Borrador con id nuevo, `sourceId`, fecha hoy, vigencia = hoy + `settings.validDays`, sin pagos, líneas con ids nuevos, borra acceptance/sentAt/sentReference/reason; historial 'Duplicada desde COT-<id>'; conserva snapshot, emisor, taxRate y terms de la original | 'Cotización no encontrada' | `domain.ts:24`; `page.tsx:15,38` |
| payment | Gestión > "Registrar cobro" (Aceptada con saldo) | agrega pago; historial 'Cobro manual registrado: <monto CLP>' | 'Registra pagos solo en propuestas aceptadas'; 'El pago supera el saldo'; 'Indica método y referencia'; 'Número fuera de rango' | `domain.ts:25`; `page.tsx:40,55` |
| refund | Gestión > "Registrar devolución" (Aceptada con pagado>0) | agrega pago negativo, método 'Reembolso manual'; historial 'Reembolso manual registrado: <monto>' | 'Reembolso requiere propuesta aceptada'; 'Monto o referencia inválidos' | `domain.ts:26`; `page.tsx:40,55` |
| task | Seguimiento > "Nueva tarea" / Gestión > "Agregar tarea" | agrega tarea Pendiente (no deja historial) | 'Indica cotización y tarea'; 'Fecha inválida' | `domain.ts:27`; `page.tsx:33,40,56` |
| finishTask | Seguimiento (check) / Gestión "Marcar completada" | Pendiente->Completada | 'Tarea no disponible' | `domain.ts:28`; `page.tsx:33,40` |
| note | Drawer > Historial > "Agregar nota" | antepone entrada al historial (sin importar estado) | 'Escribe una nota' | `domain.ts:29`; `page.tsx:41,57` |
| settings | Configuración > "Guardar configuración" | reemplaza settings; NO modifica cotizaciones existentes | 'Indica nombre'; 'Número fuera de rango' | `domain.ts:30`; `page.tsx:36` |
| (desconocida) | n/a | | 'Acción desconocida' | `domain.ts:31` |
| imprimir PDF | Drawer > "Imprimir / PDF" | `window.print()` del documento | n/a | `page.tsx:38` |
| exportar cobros | Cobros > "Exportar" | descarga `cobros-cotizaciones.json` | n/a | `page.tsx:34` |
| exportar respaldo | Portabilidad > "Exportar JSON" | descarga `hefesto-cotizaciones.json` | n/a | `page.tsx:35` |
| exportar auditoría | Portabilidad > "Exportar auditoría" | descarga `auditoria-cotizaciones.json` | n/a | `page.tsx:35` |
| buscar / filtrar | Cotizaciones: búsqueda por cliente+título+número, filtro por estado incl. 'Vencida', barra de conteos por estado (clic alterna) | cliente-lado | n/a | `page.tsx:23,30` |
| login / logout | /login (contraseña única), botón Salir (solo portable) | sesión 12 h | 'Contraseña incorrecta'; 'Demasiados intentos. Intenta en 15 minutos.'; 'Inicia sesión' | `portable/server.mjs:27,30,31`; `page.tsx:27` |
| recargar | botón Actualizar | GET estado | 'No se pudo cargar el cotizaciones. Intenta nuevamente.' (variante Sites) | `route.ts:9`; `page.tsx:10,27` |

Errores de concurrencia/transporte (`route.ts:10`, `server.mjs:32`): 'Hay cambios recientes. Recarga antes de continuar.' (409), 'Otro cambio se guardó primero. Recarga y vuelve a intentar.' (409), 'Conflicto de revisión', 'Solicitud demasiado grande' (413 > 500000 bytes), 'Origen no permitido' (403), 'Acceso no autorizado' / 'Inicia sesión para acceder' (401).

Navegación: Resumen, Cotizaciones, Clientes, Catálogo, Seguimiento (insignia con n° de tareas vencidas/hoy), Cobros, Portabilidad, Configuración (`page.tsx:5`). Vista de detalle de cotización = drawer con pestañas 'Propuesta', 'Gestión', 'Historial' (`page.tsx:38`).

### E. Reglas de negocio

| regla | detalle con fórmulas/umbrales/constantes | archivo:línea |
|---|---|---|
| Cálculo por línea | `gross=qty*price`; `discount=Math.round(gross*discount/100)`; `net=gross-discount`; `tax = taxable ? Math.round(net*q.taxRate/100) : 0`; `total=net+tax`. Redondeo por línea (no por documento) | `domain.ts:6` (función `totals`) |
| Totales documento | suma de líneas: gross, discount, net, tax, total | `domain.ts:6` |
| Ejemplo verificado | 2 x 480000 con 10% y 19%: gross 960000, descuento 96000, neto 864000, IVA 164160, total 1028160 | `tests/domain.test.mjs:3` |
| Saldo | `paid(q)=sum(payments.amount)` (reembolsos negativos restan); saldo = total - paid | `domain.ts:7`; `page.tsx:40` |
| Todo en enteros CLP | `num()` exige `Number.isSafeInteger` y rango; fuera de rango -> 'Número fuera de rango'. Sin decimales; moneda 'es-CL' CLP 0 decimales | `domain.ts:3,10` |
| Rangos | price 0-100.000.000; qty 1-10000; discount 0-100; taxRate 0-100; validDays 1-365; payment amount >=1; máx 100 líneas | `domain.ts:10,17,18,25,30` |
| Truncado de texto | `str(v,max=2000)`: trim y corte; nombres 150, título 200, sku 50, categoría 80, unidad 30, terms 6000, dirección 300, referencia de pago 150 | `domain.ts:10-30` |
| Fechas | formato YYYY-MM-DD, fecha real (round-trip) | `domain.ts:11` |
| Zona horaria | "hoy" en America/Santiago | `domain.ts:1` |
| Numeración | `String(max(1000,...ids numéricos)+1)`, mostrado `COT-<id>` | `domain.ts:15,24` |
| Vencida | `Enviada && validUntil < today` (derivado) | `domain.ts:5` |
| Edición solo en borrador | editQuote, line, editLine, removeLine exigen status 'Borrador' ('Solo se modifica una cotización en borrador') | `domain.ts:12` (`draft`) |
| Enviar | >=1 línea, total>0, `validUntil>=today`, referencia de entrega obligatoria | `domain.ts:20` |
| Aceptar | Enviada y no vencida; receptor, referencia y confirmación `true` obligatorios; guarda `recordedBy=actor` | `domain.ts:21` |
| Rechazar | Enviada + motivo (aunque esté vencida) | `domain.ts:22` |
| Anular | no Anulada + motivo; exige neto pagado = 0 | `domain.ts:23` |
| Pagos | solo en Aceptada; `paid+amount<=total`; método en lista cerrada; referencia obligatoria | `domain.ts:25` |
| Reembolsos | solo en Aceptada; `amount<=paid`; referencia obligatoria; método 'Reembolso manual' | `domain.ts:26` |
| Snapshots | cliente e emisor se copian al crear; cambios posteriores a cliente/ítem/settings no afectan cotizaciones; solo `editQuote` en borrador refresca cliente y emisor | `domain.ts:15,16`; `tests/domain.test.mjs:4` |
| Precio de línea del catálogo | `line` toma name/description/unit/price/taxable del ítem (no del formulario); solo `qty` y `discount` vienen del input; ítem debe estar `active` | `domain.ts:17` |
| SKU único | `!catalog.some(p=>p.sku===str(sku,50)&&p.id!==a.id)` | `domain.ts:14` |
| Duplicar | vigencia = hoy + `settings.validDays`; resetea estado, pagos, historial; borra acceptance/sentAt/sentReference/reason | `domain.ts:24` |
| Tareas | tarea requiere cotización existente; "para hoy" = Pendiente con `due<=today` (incluye vencidas); vencida en lista si `due<today` | `domain.ts:27`; `page.tsx:21,33` |
| Auditoría | toda mutación antepone registro audit con actor | `domain.ts:31` |
| Actor | email del usuario (Sites), 'Administrador local' (portable), 'Administración' por defecto | `route.ts:10`; `server.mjs:32`; `domain.ts:12` |
| Concurrencia optimista | `body.revision !== row.revision` -> 409; update condicionado por revisión; revisión +1 | `route.ts:10`; `server.mjs:32` |
| Límite de solicitud | cuerpo > 500000 bytes -> 413 | `route.ts:10`; `server.mjs:32` |
| Mismo origen | POST con `Origin` distinto -> 403 | `route.ts:10`; `server.mjs:26` |
| Throttle de login | >10 intentos por IP en ventana de 15 min -> 429; contraseña >=16 caracteres; scrypt; sesión 12 h, cookie HttpOnly, SameSite=Strict | `server.mjs:14,23,27` |
| Validación de importación | formato, ids únicos por colección, settings válidos, catálogo (price entero, taxable boolean), cotizaciones (id numérico, cliente existente, snapshot, emisor, status válido, taxRate, validUntil), líneas (productId existente, rangos), pagos (amount entero, reference), `0<=paid<=total`, tareas con quote existente | `lib/transfer.ts:2` |
| Importación solo a instancia vacía | la CLI rechaza importar si la instancia ya tiene datos ('La instancia tiene datos...') | `portable/tools/transfer.mjs` (línea de `import`) |
| Edición de líneas sin límite al catálogo | `editLine` permite cambiar precio y nombre libremente (no re-valida contra catálogo) | `domain.ts:18` |
| Discrepancia doc/código | la UI de Configuración afirma "Guardar datos de un borrador actualiza su emisor y cliente; las enviadas quedan fijas"; el código de `settings` NO toca cotizaciones (solo `editQuote` refresca) | `page.tsx:36` vs `domain.ts:30` |

Textos fijos del documento: pie 'Propuesta comercial · No es factura, boleta ni documento tributario. Importes en pesos chilenos. Impuesto calculado y redondeado por línea.' (`page.tsx:8`); 'Aceptación registrada manualmente' (`page.tsx:8`); info de Cobros 'Registro manual de cobros y devoluciones. No procesa pagos ni emite documentos tributarios.' (`page.tsx:34`); 'No hay sincronización con Odoo, envío automático de correo ni portal de aceptación pública. Las acciones comerciales externas se registran manualmente.' (`page.tsx:35`).

### F. Reportes y exportaciones propios del dominio

| reporte/exportación | contenido | cómo se genera | archivo:línea |
|---|---|---|---|
| Resumen: En negociación | suma de totales de cotizaciones Enviada no vencidas + conteo | cálculo en cliente | `page.tsx:21-22,29` |
| Resumen: Aceptadas | suma histórica de totales (Aceptada) + conteo | idem | `page.tsx:21-22,29` |
| Resumen: Saldo por cobrar | sum(total - paid) de Aceptadas | idem | `page.tsx:22,29` |
| Resumen: Seguimientos para hoy | tareas Pendiente con `due<=today` | idem | `page.tsx:21,29` |
| Resumen: Próximas acciones / Últimas cotizaciones | 3 tareas pendientes más próximas; 5 cotizaciones más recientes | idem | `page.tsx:29` |
| Barra por etapa | conteo por estado, clic filtra; filtro extra 'Vencida' | idem | `page.tsx:30` |
| Cobros: Cobrado neto / Saldo de aceptadas | `cash`= suma de pagos netos de todas las cotizaciones; saldo de aceptadas | idem | `page.tsx:22,34` |
| Cobros: Movimientos | tabla Fecha, Cliente/cotización, Método, Referencia, Monto, orden por fecha descendente | idem | `page.tsx:34` |
| Exportar cobros | JSON `cobros-cotizaciones.json`: pagos con `quoteId` | `download()` | `page.tsx:19,34` |
| Documento de cotización imprimible | emisor, cliente (snapshot), fechas, título, tabla Descripción/Cant./Precio neto/Dto./Total neto, Subtotal sin descuento, Descuentos, Neto, IVA (n%), Total CLP, "Alcance y condiciones", aceptación | componente `Document` + `window.print()` (PDF vía navegador) | `page.tsx:8,38` |
| Respaldo JSON | `{format,version:1,exportedAt,state}` | botón Exportar JSON / CLI `transfer.mjs export` | `page.tsx:35`; `portable/tools/transfer.mjs` |
| Auditoría JSON | arreglo `audit` | botón | `page.tsx:35` |
| CSV para Odoo | 6 CSV + JSON completo + LEEME (ver G) | `migration/prepare_odoo.py` | `prepare_odoo.py:11-18` |
| Respaldo/restauración de datos | `data.tar.gz`, `SHA256SUMS`, `manifest.json` | `scripts/respaldar.sh`, `restaurar.sh` (infra, fuera del dominio) | `README.md:28-43` |

No existen: reporte por cliente, por período, de conversión, de antigüedad, ni exportación CSV desde la app.

### G. Integración con Odoo

Estado real: SOLO preparación offline de CSV. `migration/prepare_odoo.py:1` ("Exportación de preparación; no escribe a Odoo ni crea asientos"). No hay cliente Odoo, ni XML-RPC, ni sincronización, ni host configurado (`README.md:45-51`, `docs/SUPABASE.md:37-40`). El test `tests/odoo-csv.test.mjs:8-11` prohíbe xmlrpc/jsonrpc/8069/requests/urllib/socket/http en el script.

Qué hace `prepare_odoo.py` (`python3 migration/prepare_odoo.py respaldo.json carpeta-salida`, `:4`): lee el respaldo (acepta `{state}` o estado plano, `:5`), exige `format=='hefesto-cotizaciones'` ('Formato incompatible', `:6`), escribe CSV UTF-8 con BOM (`utf-8-sig`, `:9`) y `respaldo_completo.json` y `LEEME.txt` (`:17-18`).

| archivo CSV | columnas | origen / ID externo | línea |
|---|---|---|---|
| 01_contactos.csv | ID externo, Nombre, Contacto, RUT referencia, Correo, Teléfono, Dirección | customers; `hefesto_customer_<id>` (no exporta notes) | `:11` |
| 02_catalogo.csv | ID externo, Nombre, Código, Categoría, Unidad referencia, Precio neto CLP, Afecto impuesto, Activo | catalog; `hefesto_product_<id>` (no exporta description) | `:12` |
| 03_cotizaciones_revision.csv | ID externo, Cliente referencia, Título, Fecha, Vigencia, Estado origen, Impuesto porcentaje, Condiciones | quotes; `hefesto_quote_<id>`, cliente `hefesto_customer_<customerId>` | `:13` |
| 04_lineas_revision.csv | ID externo, Cotización referencia, Producto referencia, Nombre fijado, Descripción, Unidad, Cantidad, Precio neto CLP, Descuento porcentaje, Afecto impuesto | lines; `hefesto_line_<id>`, `hefesto_quote_<id>`, `hefesto_product_<productId>` | `:14` |
| 05_cobros_conciliacion.csv | ID, Cotización referencia, Fecha, Monto CLP, Método, Referencia | payments (id sin prefijo) | `:15` |
| 06_seguimientos_revision.csv | ID, Cotización referencia, Título, Vencimiento, Estado, Notas | tasks (id sin prefijo) | `:16` |

Detalles de formato: booleanos salen como `True`/`False` (str de Python); montos enteros CLP; estado de origen en texto español; no se exportan settings/emisor, snapshots de cliente, acceptance, history, audit, sentReference ni reason (quedan solo en `respaldo_completo.json`). LEEME (`:18`): "CSV de preparación, no importación automática. Mapear columnas, impuestos, unidades, relaciones y estados según versión y módulos Odoo. Importar primero contactos y catálogo. Cotizaciones y líneas requieren adaptación conjunta. Cobros solo para conciliación; no crean asientos... Probar en base de ensayo y comparar totales y redondeo. No incluye addon."

Modelos Odoo asumidos: el script no nombra ningún modelo Odoo. La spec en `docs/ODOO-MIGRACION.md` (`:1-30`) describe un FUTURO módulo `hefesto_cotizaciones` para Odoo 19 Community con PostgreSQL 16 (isla Contabo): siete modelos propios (sin nombrarlos), mapeo a `res.partner` (contactos), PDF QWeb, importación XML-RPC idempotente con `hefesto_cotizaciones_data.<kind>_<source_id>`. Esa spec vive fuera de este repo (`hefesto-cotizaciones-odoo/docs/SPEC.md:1-25`) y está pendiente de decisión de César (`:29-30`).

Qué NO existe: módulo/addon Odoo (el README `:51` menciona un directorio `odoo/`, pero NO existe en `origin/main`), cliente XML-RPC, sincronización, mapeo de impuestos/unidades/estados a objetos Odoo (`sale.order`, `account.*`, `product.template` no aparecen en el repo), asientos contables, DTE/factura (el documento es explícitamente no tributario), envío de correo, portal de aceptación pública, firma electrónica, procesamiento de pagos.

### H. Datos personales

Nombres de campo (valores no incluidos). El seed usa ejemplos ficticios (`@example.com`).

| campo | entidad | finalidad probable |
|---|---|---|
| name, contact | customers (y `quote.customerSnapshot`) | identificar al cliente / persona de contacto en la propuesta |
| rut | customers, settings (emisor), snapshots | identificación tributaria (puede ser persona natural: dato personal Ley 21.719) |
| email, phone, address | customers, settings, snapshots | contacto y dirección en el documento |
| notes | customers | notas internas libres (riesgo: dato sensible escrito libremente) |
| acceptance.receiver | quotes | persona que aceptó la propuesta |
| acceptance.reference, sentReference | quotes | evidencia de entrega/aceptación (puede contener correos, nombres) |
| payments.reference | quotes | comprobante de pago (puede contener datos bancarios) |
| history.text, history.actor, audit.actor | quotes, audit | trazabilidad; actor = email del usuario administrador |
| tasks.title, tasks.notes | tasks | texto libre con posible referencia a personas |
| token_hash | sessions | sesión del administrador (hash, sin dato personal en claro) |

Los snapshots duplican PII por diseño (conservar lo emitido). No hay base de licitud, retención ni anonimización en el código; no existe borrado de clientes. Las exportaciones (JSON, CSV Odoo) incluyen PII en claro.

### I. Tests que describen comportamiento

| archivo | nombre del test | comportamiento que afirma | aceptación Pest propuesta |
|---|---|---|---|
| tests/domain.test.mjs:3 | cálculo de neto, descuento e impuesto por línea | 2 x 480000, 10%, 19%: gross 960000, discount 96000, net 864000, tax 164160, total 1028160; línea no afecta -> tax 0 | Pest unitario del servicio de totales con esos valores exactos y caso `taxable=false` |
| tests/domain.test.mjs:4 | precio y snapshots no cambian al editar catálogo o cliente | editar ítem (precio 999) y cliente no altera la cotización existente | Feature: tras editar Product y Customer, `quote`, `lines` y `customer_snapshot` quedan idénticos |
| tests/domain.test.mjs:5 | envío bloquea edición, aceptación exige evidencia y vigencia | tras `send`, agregar línea falla (/borrador/); aceptar sin `confirmed` falla (/confirmación/); aceptar con datos pasa a Aceptada; aceptar con vigencia vencida falla (/vigente/) | Feature: transiciones send/accept con 4 casos (422 o excepción con esos mensajes) |
| tests/domain.test.mjs:6 | pagos y devolución antes de anular, sin exceder saldo | pago > saldo falla (/saldo/); anular con pago neto > 0 falla (/devolución/); refund > pagado falla; tras refund total, void OK, paid=0, status Anulada | Feature: flujo payment/refund/void con saldo y mensajes |
| tests/domain.test.mjs:7 | duplicación conserva contenido pero reinicia estado y dinero | duplicar 1001 (con pago 10000): nuevo Borrador, `sourceId`='1001', paid=0, línea precio 45000; original conserva su pago | Feature: duplicate crea Borrador nuevo sin pagos y con source_id, original intacto |
| tests/domain.test.mjs:8 | respaldo preserva propuestas y rechaza referencias rotas | validateTransfer devuelve el mismo estado; tarea con quoteId inexistente lanza /Tarea/ | Feature: import de respaldo válido idéntico; tarea con quote inexistente rechazada con error de validación |
| tests/odoo-csv.test.mjs:8 | la preparación Odoo no tiene ningún mecanismo de conexión | el script no contiene xmlrpc/jsonrpc/8069/requests/urllib/socket/http | Pest arquitectura: el exportador Odoo no usa Http/curl/xmlrpc (`expect()->not->toUse`) |
| tests/odoo-csv.test.mjs:12 | la preparación Odoo se declara offline | el script declara no escribir a Odoo | Pest: el comando/exportador documenta modo offline (cadena en salida/LEEME) |
| tests/odoo-csv.test.mjs:16 | exporta CSV, JSON completo y LEEME | >=4 CSV (hay 6), `respaldo_completo.json`, `LEEME.txt` | Feature: el export genera 6 CSV con cabeceras exactas + JSON + LEEME en carpeta de salida |
| tests/odoo-csv.test.mjs:22 | no imprime secretos | sin print de password/clave/secret | Pest: salida del comando no contiene secretos |
| tests/esquema-supabase.test.mjs:9,15,19 | migración crea dos tablas, RLS, revoca anon/authenticated | tablas states y sessions con RLS y sin grants públicos | Feature: tablas con aislamiento por instancia; endpoint requiere sesión (infra, baja prioridad en Laravel) |
| tests/portable.test.mjs:2 | portable login, auth, mutation and revision | login, 401 sin sesión, mutación OK, 409 con revisión vieja | Feature: login throttled, 401 sin sesión, 409 al versionar con `revision` obsoleta |

### J. Para el IR v1 (borrador)

Convención: tipos IR `string`, `text`, `int`, `date`, `datetime`, `bool`, `enum(...)`, `json`, `fk(entidad)`. Ninguna entidad usa hoy SQL propio: todas viven en un blob JSON, así que `table` es el nombre propuesto. Multi-inquilino: una instancia = un `workshop_id`/owner; en Laravel `rls_isolated` equivale a scope por tenant/owner.

| entidad (name) | table | soft_deletes? | auditable? | rls_isolated? | fields[name:type] | relations[] | state_machine | business_rules[] |
|---|---|---|---|---|---|---|---|---|
| Setting | settings | no | si (audit) | si | name:string150!, rut:string30, email:string150, phone:string50, address:string300, tax_rate:int0-100!, valid_days:int1-365!, terms:text6000 | belongsTo Workshop (1:1) | no | tax_rate/valid_days rangos; se copia a quote.issuer |
| Customer | customers | no (hoy sin borrado; sugerido si) | si | si | name:string150!, contact:string150, rut:string30, email:string150, phone:string50, address:string300, notes:text | hasMany Quote | no | name obligatorio; edición no afecta snapshots |
| Product | products | no (usa `active`) | si | si | name:string150!, sku:string50!, category:string80, unit:string30 (def 'unidad'), price:int0-1e8!, taxable:bool, description:text, active:bool | hasMany QuoteLine | no (flag active) | sku único por instancia; inactivo no se puede agregar a líneas |
| Quote | quotes | no (se anula, no se borra) | si (history + audit) | si | number:int (correlativo >=1001, único)!, title:string200!, customer_id:fk(Customer)!, customer_snapshot:json, issuer:json, date:date, valid_until:date!, tax_rate:int0-100!, terms:text6000, status:enum(Borrador,Enviada,Aceptada,Rechazada,Anulada), sent_at:datetime, sent_reference:text, acceptance_receiver:string150, acceptance_reference:text, accepted_recorded_by:string, accepted_at:datetime, reason:text, source_id:fk(Quote) | belongsTo Customer; hasMany QuoteLine, Payment, QuoteHistory, Task; self source | Borrador->Enviada(send), Enviada->Aceptada(accept, vigente), Enviada->Rechazada(reject), {Borrador,Enviada,Aceptada,Rechazada}->Anulada(void, neto pagado=0); Vencida derivada | edición solo en Borrador; send exige líneas, total>0, vigencia>=hoy, referencia; accept exige receptor, referencia, confirmación; void exige motivo y pagado=0; duplicate (vigencia=hoy+valid_days, sin pagos); totals por línea con redondeo; correlativo max(1000)+1; máx 100 líneas |
| QuoteLine | quote_lines | no (se elimina en borrador) | via history | si (por quote) | quote_id:fk!, product_id:fk(Product)!, name:string150!, description:text, unit:string, qty:int1-10000!, price:int0-1e8!, discount:int0-100!, taxable:bool | belongsTo Quote, Product | no | precio/unidad/taxable copiados del catálogo al agregar; gross=qty*price; discount=round(gross*d/100); tax=taxable?round(net*rate/100):0 |
| Payment | payments | no (inmutable; reembolso = fila negativa) | si | si | quote_id:fk!, date:datetime, amount:int (!=0), method:enum(Transferencia,Efectivo,Tarjeta externa,Reembolso manual)!, reference:string150! | belongsTo Quote | no | solo en Aceptada; sum(amount)<=total; refund<=pagado; 0<=pagado<=total |
| QuoteHistory | quote_histories | no | es la traza | si | quote_id:fk!, date:datetime, text:text, actor:string | belongsTo Quote | no | se antepone en cada acción; nota libre (`note`) |
| Task | tasks | no | si | si | quote_id:fk(Quote)!, title:string200!, due:date!, notes:text, status:enum(Pendiente,Completada), completed_at:datetime | belongsTo Quote | Pendiente->Completada (terminal) | requiere quote existente; "para hoy" = Pendiente con due<=hoy |
| AuditLog | audit_logs | no (append-only) | es la traza | si | date:datetime, actor:string, action:string, reference:string, detail:string200 | sin FK (reference libre) | no | se registra en toda mutación; exportable JSON |
| Workshop/Tenant (infra) | workshops (revision) | no | no | n/a | workshop_id:string pk, revision:int, updated_at | hasMany todo | no | control optimista por revision (409); en Laravel puede resolverse con `updated_at`/lock |
| Session (infra) | admin_sessions | no | no | n/a | token_hash, expires | belongsTo Workshop | no | 12 h; throttle login 10/15 min por IP; contraseña >=16 |

Notas para el IR: (1) `customer_snapshot`/`issuer` conviene mantenerlos como JSON (snapshot inmutable); (2) payments con `amount` negativo = reembolso, conservar semántica o separar tipo; (3) `Vencida` debe ser accesor, no estado; (4) hoy no hay borrado de clientes/ítems/tareas ni "reabrir"; (5) moneda siempre CLP entero (sin decimales).


---

## 2.4 Soporte (hefesto-soporte-supabase-odoo)

### A. Resumen del dominio

Mesa de ayuda privada de un solo administrador (sin cuentas por responsable) para un proveedor de soporte: gestiona clientes, tickets con SLA de primera respuesta y resolución (corridos 24/7), conversaciones registradas a mano (no envía correos), contratos con bolsa mensual de minutos y estimación de excedente en CLP, registro/anulación de tiempo, base de conocimiento e informe imprimible por ticket. Todo el estado de una instancia vive en UN documento JSON versionado por `revision` (bloqueo optimista); toda la lógica está en `mutate()` de `lib/domain.ts`. Exporta/importa JSON (`hefesto-soporte` v1) y prepara CSV para Odoo (solo offline). Zona horaria fija America/Santiago, moneda CLP sin decimales. Fuente: `origin/main`; el módulo `odoo/` citado en el README NO existe en el árbol.

### B. Entidades y campos

Persistencia hoy: NO hay tablas por entidad. Una sola fila por instancia con el estado completo como blob JSON: Sites/D1 `soporte(owner text PK, data text NOT NULL, revision integer NOT NULL default 0)` (`db/schema.ts:2`, `drizzle/0000_*.sql:1-5`); portable Supabase `hefesto_soporte_states(workshop_id text PK, state jsonb NOT NULL check object, revision bigint default 0 check >=0, updated_at timestamptz)` y `hefesto_soporte_sessions(workshop_id FK cascade, token_hash text, expires bigint, PK(workshop_id,token_hash))` con RLS y solo `service_role` (`supabase/migrations/202610130001_hefesto_taller.sql:4-22`); portable SQLite `workshop(id=1,data,revision)` y `sessions(token,expires)` (`portable/storage.mjs:2`). Los ids de entidad (excepto ticket) son `crypto.randomUUID()` dentro del JSON (`domain.ts:12`); no hay claves foráneas reales, solo validación en `validateTransfer` (`lib/transfer.ts:2`). Todos los textos se recortan en silencio (`text(v,max)`, `domain.ts:11`), no se rechazan por largo.

Raíz del estado (`seed()`, `domain.ts:10`): `format='hefesto-soporte'`, `schemaVersion=1`, `demo:boolean`, `settings`, `customers[]`, `contracts[]`, `agents[]`, `tickets[]`, `articles[]`, `audit[]`.

**settings** (objeto único, `domain.ts:26`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| name | string(150) | si | `check(text(a.name),'Indica nombre')`; por defecto 'Hefesto Soporte' |
| email | string(150) | no | sin validación de formato en servidor (input type=email en UI, `page.tsx:37`) |
| phone | string(50) | no | libre |
| sla | map prioridad -> {response:int h, resolution:int h} | si, las 4 prioridades | cada valor entero 1..8760 (`num(...,1,8760)`); resolution >= response |

**customers[]** (`domain.ts:13`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid string | si | generado |
| name | string(150) | si | 'Indica nombre'; sin unicidad |
| contact | string(150) | no | |
| email | string(150) | no | sin validar formato en servidor |
| phone | string(50) | no | |
| notes | string(2000) | no | max por defecto 2000 |

Sin borrado ni archivado. Relaciones: 1 cliente -> N contratos, N tickets.

**agents[]** ("Responsables": registros de asignación, no usuarios; `domain.ts:14`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid string | si | |
| name | string(150) | si | 'Indica nombre' |
| specialty | string(100) | no | |
| active | bool | si | `a.active!==false`; no se puede poner false si tiene tickets activos asignados |

Sin borrado.

**contracts[]** (`domain.ts:15`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | uuid string | si | |
| customerId | ref customers | si | debe existir |
| name | string(150) | si | |
| start / end | date YYYY-MM-DD | si | fecha real válida; end >= start; sin solape con otro contrato del mismo cliente (`start<=c.end && end>=c.start`) |
| includedMinutes | int 0..100000 | si | minutos incluidos POR MES |
| monthlyFee | int CLP >=0 (max 100000000) | si | valor referencial, no se cobra |
| hourlyRate | int CLP >=0 | si | tarifa de hora adicional |
| notes | string(6000) | no | alcance y condiciones |

Inmutable: no existe editar ni borrar contrato ("Sus condiciones quedan fijas; crea el siguiente período al renovar", `page.tsx:54`).

**tickets[]** (`domain.ts:16`)

| campo | tipo | obligatorio | notas/validación |
|---|---|---|---|
| id | string numérico | si | `max(2000,...ids)+1`; se muestra "TK-<id>"; `/^\d+$/` en importación |
| customerId | ref customers | si | |
| contractId | ref contracts o '' | no | contrato vigente hoy del cliente al crear; no se recalcula nunca |
| title | string(200) | si | |
| description | string(8000) | si | |
| category | string(80) | no | por defecto 'General' (seed usa 'Sitio web') |
| priority | enum Baja/Normal/Alta/Urgente | si | |
| status | enum stages | si | ver C |
| agentId | ref agents o '' | no | solo responsables activos al crear/asignar |
| createdAt | ISO datetime | si | |
| responseDue / resolutionDue | ISO datetime | si | createdAt + horas SLA de la prioridad inicial; fijos de por vida |
| firstResponseAt | ISO datetime | no | se fija una vez con la primera 'Respuesta entregada' |
| resolvedAt, resolution(8000), verification(4000) | datetime/text | no | al resolver; resolvedAt se borra al reabrir (resolution/verification quedan) |
| closedAt | ISO | no | al cerrar; se borra al reabrir |
| reopenedAt | ISO | no | al reabrir |
| messages[] | embebido | si | ver abajo |
| timeEntries[] | embebido | si | ver abajo |
| history[] | embebido {date,text,actor?} | si | nuevos al inicio (unshift); seed sin actor |

**tickets[].messages[]** (`domain.ts:20`): `id` uuid; `body` string(8000) obligatorio; `kind` enum {'Nota interna','Respuesta entregada','Mensaje del cliente'}; `reference` string(2000) (obligatoria si 'Respuesta entregada'); `date` ISO; `actor` string. Solo se agregan; no se editan ni borran.

**tickets[].timeEntries[]** (`domain.ts:21-22`): `id` uuid; `agentId` ref agents (cualquier responsable, incluso inactivo); `date` YYYY-MM-DD; `minutes` int 1..1440 (se pone 0 al anular); `billable` bool; `description` string(2000) obligatoria; `createdAt` ISO; si se anula: `voided:true`, `originalMinutes`, `voidReason`.

**articles[]** (`domain.ts:25`): `id` uuid; `title` string(200) oblig.; `category` string(80) por defecto 'General'; `body` string(16000) oblig.; `updatedAt` ISO (se actualiza en cada edición). Sin borrado.

**audit[]** (`domain.ts:27`): `id` uuid; `date` ISO; `actor` string; `action` (= a.type); `reference` (= a.id o ''); `detail` string(200) = `title||name||reason`. Se agrega al inicio en CADA mutación; sin tope ni rotación. Exportable como JSON.

**sessions** (solo instalación portable, `portable/server.mjs:23,27`): token aleatorio 32 bytes hex, se guarda su hash; expira 12 h (Max-Age 43200); cookie `hefesto_session` HttpOnly SameSite=Strict; login con `ADMIN_PASSWORD` (min 16 caracteres, scrypt + timingSafeEqual); throttle 10 intentos/15 min por IP (error 'Demasiados intentos. Intenta en 15 minutos.', 429). En Sites la identidad viene de `getChatGPTUser()` (`route.ts:9-10`), con `owner=user.userId`.

### C. Estados y transiciones

Estados (`domain.ts:4`): Nuevo, En curso, Esperando cliente, Resuelto, Cerrado. `active(t)` = status no es Resuelto ni Cerrado (`domain.ts:6`). El mapa de la acción `status` permite SOLO: Nuevo->En curso|Esperando cliente; En curso->Esperando cliente; Esperando cliente->En curso; Resuelto->Cerrado (`domain.ts:19`). Resuelto solo se alcanza con la acción `resolve`; En curso desde Resuelto/Cerrado solo con `reopen`. Disparador siempre: el administrador (único rol).

| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| (creación) | -> Nuevo | acción `ticket` (botón "Nuevo ticket") | domain.ts:16 |
| Nuevo | -> En curso (exige responsable asignado); -> Esperando cliente (exige motivo); -> Resuelto (vía resolve, exige responsable) | status / resolve | domain.ts:19, 23; page.tsx:41 |
| En curso | -> Esperando cliente (exige motivo); -> Resuelto (resolve) | status / resolve | domain.ts:19, 23 |
| Esperando cliente | -> En curso (exige responsable); -> Resuelto (resolve) | "Iniciar / retomar" / resolve | domain.ts:19, 23 |
| Resuelto | -> Cerrado (fija closedAt); -> En curso (reopen, exige motivo) | "Cerrar ticket" / "Reabrir ticket" | domain.ts:19, 24; page.tsx:41 |
| Cerrado | -> En curso (reopen); estado terminal para todo lo demás: no admite mensajes, tiempo ni anulación | "Reabrir ticket" | domain.ts:20-22, 24 |

Notas: reabrir siempre deja En curso (no valida que haya responsable); borra resolvedAt y closedAt, conserva firstResponseAt, resolution y verification, y conserva responseDue/resolutionDue. Resolver no exige haber pasado por En curso. No existe cancelación ni estado de eliminación. El campo `priority` no es máquina de estados: cualquier valor a cualquier valor en tickets activos (`domain.ts:18`).

### D. Acciones del usuario

Todas viajan como `POST /api/service` con `{revision, action:{type,...}}`; éxito = toast "Cambios guardados" (2,5 s) (`page.tsx:16`). Los errores se muestran en banner `role=alert` (`page.tsx:28`) o dentro del modal. Resultado HTTP: 401 'Acceso no autorizado'/'Inicia sesión para acceder', 403 'Origen no permitido', 413 'Solicitud demasiado grande' (>500000 bytes), 409 'Hay cambios recientes. Recarga antes de continuar.' (revisión distinta) o 'Otro cambio se guardó primero. Recarga y vuelve a intentar.' (carrera), 400 con el mensaje de validación, 500 'No se pudo cargar el soporte. Intenta nuevamente.' (`route.ts:9-10`). En el cliente un 409 recarga el estado automáticamente (`page.tsx:16`).

| acción | pantalla/botón | efecto | mensaje de error literal (éxito: "Cambios guardados") | archivo:línea |
|---|---|---|---|---|
| customer / editCustomer | Clientes > "Nuevo cliente" / lápiz | alta o edición | 'Indica nombre'; 'Cliente no encontrado' | domain.ts:13; page.tsx:31,48 |
| agent / editAgent | Responsables > "Nuevo responsable" / lápiz (casilla "Responsable activo" solo al editar) | alta o edición | 'Indica nombre'; 'Responsable no encontrado'; 'Reasigna los tickets activos antes de desactivar' | domain.ts:14; page.tsx:32,49 |
| contract | Contratos > "Nuevo contrato" | alta (sin edición) | 'Selecciona cliente y nombre'; 'Fecha inválida'; 'El fin debe ser posterior al inicio'; 'Ya existe un contrato en ese período para el cliente'; 'Número fuera de rango' | domain.ts:15; page.tsx:33,54 |
| ticket | botón global "Nuevo ticket" o "Crear ticket" en tarjeta de cliente | crea ticket Nuevo, asocia contrato vigente, calcula plazos, abre el cajón del ticket en pestaña Conversación | 'Completa cliente, título y descripción'; 'Prioridad inválida'; 'Responsable no disponible' | domain.ts:16; page.tsx:16,53 |
| assign | ticket > Gestión > "Asignar responsable" | cambia agentId; historial 'Asignado a <nombre>' | 'Solo se asignan tickets activos'; 'Selecciona responsable activo' | domain.ts:17; page.tsx:41,56 |
| priority | Gestión > "Cambiar prioridad" | cambia prioridad sin recalcular plazos; historial 'Prioridad: X · motivo · Plazos originales conservados' | 'Indica prioridad y motivo' | domain.ts:18; page.tsx:57 |
| status -> En curso | Gestión > "Iniciar / retomar" | transición | 'Transición no permitida'; 'Ticket no encontrado'; 'Asigna un responsable' | domain.ts:19; page.tsx:41 |
| status -> Esperando cliente (modal "waiting") | Gestión > "Esperando cliente" | transición con motivo | 'Indica qué información falta' | domain.ts:19; page.tsx:17,58 |
| status -> Cerrado | Gestión > "Cerrar ticket" | cierra, fija closedAt | 'Transición no permitida' | domain.ts:19; page.tsx:41 |
| message | Conversación > "Registrar mensaje o nota" | agrega mensaje; si es 'Respuesta entregada' y no hay firstResponseAt, lo fija | 'Escribe un mensaje en un ticket no cerrado'; 'Tipo inválido'; 'Confirma que entregaste la respuesta e indica referencia' | domain.ts:20; page.tsx:40,59 |
| time | Horas > "Registrar tiempo" | agrega registro de tiempo | 'Ticket cerrado o inexistente'; 'Describe el trabajo'; 'La fecha debe estar entre la creación y hoy'; 'Selecciona responsable'; 'Fecha fuera del contrato asociado'; 'Número fuera de rango'; 'El registro supera 24 horas para ese responsable y día' | domain.ts:21; page.tsx:42,60 |
| voidTime | Horas > "Anular registro" | minutes=0, voided, conserva originalMinutes y motivo | 'Indica motivo en ticket no cerrado'; 'Registro no disponible' | domain.ts:22; page.tsx:42 |
| resolve | Gestión > "Registrar solución" | Resuelto, resolvedAt | 'Completa responsable, solución y verificación' | domain.ts:23; page.tsx:41,61 |
| reopen | Gestión > "Reabrir ticket" | En curso | 'Indica motivo para reabrir' | domain.ts:24; page.tsx:41 |
| article / editArticle | Conocimiento > "Nuevo artículo" / lápiz | alta o edición | 'Completa título y contenido'; 'Artículo no encontrado' | domain.ts:25; page.tsx:35,55 |
| settings | Configuración > "Guardar configuración" | reemplaza settings (afecta solo tickets nuevos) | 'Indica nombre'; 'La resolución no puede vencer antes de la primera respuesta'; 'Número fuera de rango' | domain.ts:26; page.tsx:37 |
| (cualquier otra) | n/a | n/a | 'Acción desconocida' | domain.ts:27 |
| cargar | al abrir / botón actualizar | GET estado + revisión; reintento en pantalla de carga 'Preparando tu mesa de ayuda…' | 'Inicia sesión para acceder' (401 + cabecera redirige a /login) | page.tsx:11,21 |
| imprimir informe | cajón > "Imprimir informe" | abre pestaña Informe y `window.print()` | n/a | page.tsx:39 |
| exportar horas del mes | Horas > "Exportar" | descarga `horas-AAAA-MM.json` | n/a | page.tsx:34 |
| exportar respaldo | Portabilidad > "Exportar JSON" | descarga `hefesto-soporte.json` | n/a | page.tsx:36 |
| exportar auditoría | Portabilidad > "Exportar auditoría" | descarga `auditoria-soporte.json` | n/a | page.tsx:36 |
| login / logout | /login (portable); icono salir | sesión 12 h | 'Contraseña incorrecta' (401); 'Solicitud inválida' (400); 'Demasiados intentos. Intenta en 15 minutos.' (429) | portable/server.mjs:27,31 |
| importar / validar / exportar CLI | `node portable/tools/transfer.mjs validate|import|export <archivo>` | importa a una instancia vacía | 'Uso: ...'; 'La instancia tiene datos. Importa con un WORKSHOP_ID nu...' | portable/tools/transfer.mjs |

Pantallas: Resumen, Tickets (filtros Todos/Activos/Sin asignar/Fuera de plazo + los 5 estados, búsqueda por cliente+título+id), Clientes, Responsables, Contratos, Horas, Conocimiento, Portabilidad, Configuración (`page.tsx:5,29-37`). No hay eliminaciones en ninguna pantalla.

### E. Reglas de negocio

| regla | detalle | archivo:línea |
|---|---|---|
| Zona horaria y formato | `today()` = fecha YYYY-MM-DD en America/Santiago; `money` es es-CL CLP sin decimales; `duration(n)` = "Xh Ymin" como `floor(n/60)+' h '+(n%60)+' min'` | domain.ts:1-3 |
| Prioridades y estados | priorities=[Baja,Normal,Alta,Urgente]; stages=[Nuevo,En curso,Esperando cliente,Resuelto,Cerrado] | domain.ts:4-5 |
| Ticket activo | status no es Resuelto ni Cerrado | domain.ts:6 |
| SLA por defecto (horas respuesta / resolución) | Baja 24/120, Normal 8/48, Alta 4/24, Urgente 1/8; editables con rango 1..8760 y resolución >= respuesta | domain.ts:10 (settings), 26 |
| Plazos al crear | responseDue = ahora + response h; resolutionDue = ahora + resolution h de la prioridad inicial; horas corridas 24/7, sin festivos ni pausa por 'Esperando cliente' | domain.ts:16; page.tsx:37 |
| Cambios de SLA | solo afectan tickets nuevos; cambiar prioridad o reabrir NO recalcula vencimientos | domain.ts:18, 24, 26; page.tsx:41 |
| Fórmula SLA | `responseLate = (firstResponseAt ?? ahora) > responseDue`; `resolutionLate = (resolvedAt ?? ahora) > resolutionDue`; `overdue = activo && ((!firstResponseAt && responseLate) || resolutionLate)` (precedencia `&&` sobre `||`). Un ticket resuelto tarde deja de estar overdue; uno reabierto vuelve a contar contra el plazo original | domain.ts:7 |
| Primera respuesta | solo 'Respuesta entregada' (con casilla confirmed y referencia) fija firstResponseAt, una sola vez; 'Nota interna' y 'Mensaje del cliente' no cuentan | domain.ts:20; page.tsx:59 |
| Tiempo total del ticket | suma de `minutes` de todas las entradas (anuladas valen 0) | domain.ts:8 |
| Bolsa de horas (por contrato y mes calendario) | entradas de tickets con contractId = contrato, `billable===true` y `date.slice(0,7)===mes`; `used`=suma minutos; `remaining=max(0,included-used)`; `extra=max(0,used-included)`; `estimate=round(extra*hourlyRate/60)`; sin arrastre ni prorrateo; solo referencia, sin facturar | domain.ts:9; page.tsx:33 |
| Contrato asociado al ticket | contrato del cliente con start<=hoy<=end al crear el ticket; si no hay, contractId=''; nunca se reasigna | domain.ts:16 |
| Estado visual de contrato | Vigente si start<=hoy<=end; Finalizado si end<hoy; si no, Próximo | page.tsx:33 |
| No solape de contratos | por cliente, rechazo si `start<=c.end && end>=c.start` | domain.ts:15 |
| Registro de tiempo | minutos entero 1..1440; fecha entre fecha de creación del ticket (Santiago) y hoy; si billable y hay contrato, fecha dentro del contrato; tope 1440 min por responsable y día sumando todos los tickets no anulados; ticket no cerrado; sin contrato un billable no calcula tarifa | domain.ts:21; page.tsx:60 |
| Anulación de tiempo | minutes->0, `originalMinutes` conserva el valor; no se borra; exige motivo; ticket no cerrado | domain.ts:22 |
| Desactivar responsable | prohibido si tiene tickets activos asignados | domain.ts:14 |
| Asignar | solo tickets activos y responsables activos | domain.ts:17 |
| Iniciar/retomar | exige responsable; Esperando cliente exige motivo | domain.ts:19 |
| Resolver | ticket activo con responsable, solución (8000) y verificación (4000) | domain.ts:23 |
| Reabrir | desde Resuelto o Cerrado con motivo; borra resolvedAt/closedAt | domain.ts:24 |
| Numeración de tickets | `max(2000, ids)+1`; demo siembra 2001-2003 | domain.ts:10,16 |
| Concurrencia | `revision` debe coincidir (409) y la escritura es condicional (`WHERE revision=?`) | route.ts:10; server.mjs:32 |
| Origen y tamaño | rechaza Origin distinto del propio (403) y cuerpo >500000 bytes (413) | route.ts:10 |
| Historial y auditoría | cada mutación de ticket agrega entrada a history (actor); toda mutación agrega a audit | domain.ts:12,27 |
| Actor | en Sites el correo del usuario ChatGPT; en portable 'Administrador local'; por defecto 'Administración' | route.ts:10; server.mjs:32; domain.ts:12 |
| Datos demo | `seed()` crea 3 clientes, 2 contratos (año en curso, enero-diciembre), 3 responsables, 3 tickets, 2 artículos, `demo:true` | domain.ts:10 |
| Validación de importación | formato y schemaVersion, ids únicos no vacíos por colección, SLA enteros >=1, contratos con cliente existente y fechas/montos válidos, tickets con estado/prioridad válidos y referencias existentes, tiempos <=1440 con booleano billable, mensajes con kind válido | lib/transfer.ts:2 |
| Informe imprimible | incluye cliente, responsable, creado, estado, solicitud, solución, verificación y tiempo no anulado; excluye notas internas; leyenda 'Informe administrativo de atención. No es una factura ni una certificación. Las notas internas no se incluyen.' | page.tsx:9 |

### F. Reportes y exportaciones propios del dominio

| reporte/exportación | contenido | formato | archivo:línea |
|---|---|---|---|
| Panel Resumen | contadores: tickets abiertos, sin asignar, fuera de plazo, resueltos y cerrados; carga por responsable activo; lista "Necesitan tu atención" (6 primeros activos ordenados por overdue desc y prioridad desc) | pantalla | page.tsx:22,29 |
| Listado de tickets con filtros | filtros Todos/Activos/Sin asignar/Fuera de plazo/estado; búsqueda texto; columna Plazos con 'Plazo excedido'/'Dentro de plazo'/'Finalizado' | pantalla | page.tsx:25,30 |
| Consumo de contratos por mes | barra de uso, usado de incluido, excedente y estimación CLP, mes seleccionable | pantalla | page.tsx:33 |
| Horas del mes | tabla fecha/ticket, responsable, trabajo, tiempo, clasificación (Bolsa / facturable, No facturable, Anulado) y total del mes (incluye todo minuto, facturable o no) | pantalla | page.tsx:22,34 |
| Exportar horas del mes | arreglo JSON de entradas con ticketId y customerId | `horas-AAAA-MM.json` | page.tsx:34 |
| Informe de atención por ticket | ver regla anterior | impresión del navegador (pestaña Informe) | page.tsx:9,39 |
| Respaldo completo | `{format,version:1,exportedAt,state}` | `hefesto-soporte.json` | page.tsx:36 |
| Auditoría | arreglo `audit` | `auditoria-soporte.json` | page.tsx:36 |
| Preparación Odoo | 6 CSV + JSON + LEEME (ver G) | CSV UTF-8 con BOM | migration/prepare_odoo.py:11-18 |
| Respaldo de instancia | `scripts/respaldar.sh` / `restaurar.sh`: data.tar.gz, SHA256SUMS, manifest.json | tar | README.md:47-62 |
| Facturas, DTE, cobros, dashboards de SLA históricos, correo | no existe | n/a | README.md:45; page.tsx:36 |

### G. Integración con Odoo

- Estado real: solo preparación CSV offline. No hay cliente Odoo, XML-RPC, JSON-RPC, sincronización, host ni credenciales (`README.md:64-70`; `tests/odoo-csv.test.mjs:8-11` lo vigila por regex). El módulo `odoo/` que menciona el README no existe en el árbol de `origin/main`. El addon y el importador viven en otro repo privado `hefesto-soporte-odoo`, sin PR ni `develop` (`docs/ODOO-MIGRACION.md:1-8,37-44`); este kit no lo opera. La UI declara: "Validación en destino pendiente" (`page.tsx:36`).
- Modelos Odoo asumidos (solo en la documentación, Odoo 19 CE + PostgreSQL 16): `project.task` (tickets), `res.partner` (clientes y responsables), `account.analytic_account` y `account.analytic_line` (contratos y horas), `mail.message` (conversación e historial), modelo propio `hefesto_soporte.procedure` (conocimiento) (`docs/ODOO-MIGRACION.md:16-20`). Identificador estable `hefesto_soporte_data.<kind>_<safe_id>`, importación idempotente (líneas 30-33).
- `prepare_odoo.py respaldo.json salida` (`prepare_odoo.py:4-19`): lee `state` del JSON, exige `format=='hefesto-soporte'` ('Formato incompatible'), crea el directorio y escribe:

| archivo | columnas | origen |
|---|---|---|
| 01_clientes.csv | ID externo (`hefesto_customer_<id>`), Nombre, Contacto, Correo, Teléfono | customers (sin notes) |
| 02_responsables_revision.csv | ID referencia, Nombre, Especialidad, Activo | agents |
| 03_contratos_revision.csv | ID externo (`hefesto_contract_<id>`), Cliente referencia, Nombre, Inicio, Fin, Minutos mensuales, Valor mensual CLP, Hora extra CLP, Notas | contracts |
| 04_tickets_revision.csv | ID externo (`hefesto_ticket_<id>`), Cliente referencia, Título, Descripción, Categoría, Prioridad, Estado, Responsable referencia, Contrato referencia, Creado ISO, Límite respuesta ISO, Límite resolución ISO, Solución, Verificación | tickets |
| 05_horas_revision.csv | ID, Ticket referencia, Responsable referencia, Fecha Santiago, Minutos, Bolsa o facturable, Descripción, Anulado, Motivo anulación | timeEntries |
| 06_conocimiento.csv | ID, Título, Categoría, Contenido, Actualizado ISO | articles |
| respaldo_completo.json | estado completo (incluye mensajes, notas internas, audit, history) | `ensure_ascii=False`, indent 2 |
| LEEME.txt | clientes primero; responsables no son cuentas; minutos, no horas; no crea facturas, asientos ni suscripciones; probar en base de ensayo | texto |

- Formato CSV: `utf-8-sig`, cabecera en español, minutos sin convertir, booleanos como True/False de Python. No mapea estados/prioridades a las etapas de Odoo, no exporta mensajes, no genera facturas ni suscripciones, no conecta. Sin preparar en CSV: settings/SLA, notas de cliente, mensajes, historial, firstResponseAt/resolvedAt/closedAt.
- Importación de entrada a Hefesto: `validateTransfer` y `transfer.mjs` solo leen el JSON propio; no existe importador desde Odoo.

### H. Datos personales

| campo | entidad | finalidad probable |
|---|---|---|
| contact, email, phone | customers | contacto del cliente final de soporte |
| notes | customers | notas libres, puede contener datos personales |
| name | customers | razón social o nombre del cliente |
| name, specialty | agents | personal que atiende (asignación y carga) |
| email, phone | settings | contacto de la mesa de ayuda |
| actor (correo del usuario ChatGPT en Sites) | history, messages, audit | trazabilidad del administrador |
| title, description, resolution, verification, body, reference | tickets, messages | texto libre del caso; puede contener datos personales o evidencias |
| description | timeEntries | trabajo realizado |
| token_hash, expires | sessions | sesión del administrador (hash, nunca el token) |
| ADMIN_PASSWORD | entorno | credencial del único administrador (no se persiste) |

Los CSV de Odoo exportan contact, email, phone de clientes en claro; el JSON de respaldo incluye todo en claro (LEEME pide conservar privacidad). No hay cifrado a nivel de campo.

### I. Tests que describen comportamiento

| archivo | nombre del test | comportamiento que afirma | aceptación Pest propuesta |
|---|---|---|---|
| tests/domain.test.mjs:3 | ticket asocia contrato, fija plazos y prioridad no los reinicia | tras crear ticket Alta para c1: contractId='co1', resolución - respuesta = 20 h; cambiar a Urgente no cambia resolutionDue; en due+1 ms está overdue | crear ticket Alta, assert contrato vigente y diferencia 20 h; cambiar prioridad y assert resolution_due intacto y overdue a los +1 ms |
| tests/domain.test.mjs:4 | nota interna no es respuesta y respuesta exige confirmación | nota interna no fija firstResponseAt; 'Respuesta entregada' sin confirmed lanza error; con confirmed y referencia fija firstResponseAt | postear nota -> first_response_at null; respuesta sin confirmar -> 422; confirmada -> fecha seteada |
| tests/domain.test.mjs:5 | tiempo facturable consume bolsa, anulación conserva evidencia | 360 min billable + 30 no billable: used 360, extra 60, estimate 25000; tras anular, used 0, originalMinutes 360; 1440 min extra el mismo día falla con /24 horas/ | registrar tiempos y assert uso de bolsa; anular y assert used 0 y original_minutes 360; 1440 más -> error 'supera 24 horas' |
| tests/domain.test.mjs:6 | resolución, cierre y reapertura mantienen plazos e historial | resolver sin verificación falla; resolver y cerrar OK; tiempo en cerrado falla; reabrir -> En curso, resolutionDue igual, resolvedAt indefinido | flujo resolve/close/reopen; assert estados, 422 al registrar tiempo en cerrado, resolution_due y resolved_at null |
| tests/domain.test.mjs:7 | contratos no se superponen y agentes activos no se desactivan | contrato solapado del mismo cliente falla (/contrato/); desactivar responsable con tickets activos falla (/Reasigna/) | POST contrato solapado -> 422; desactivar responsable con ticket activo -> 422 |
| tests/domain.test.mjs:8 | transferencia conserva datos y detecta referencias rotas | validateTransfer devuelve estado idéntico; customerId inexistente lanza /Ticket/ | exportar e importar JSON y comparar; importar con cliente huérfano -> error 'Ticket inválido' |
| tests/sla-bolsa.test.mjs:10 | sin respuesta y plazo vencido queda vencido | responseLate true, resolutionLate false, overdue true | feature test de scope 'vencidos' con ticket sin respuesta pasada la hora |
| tests/sla-bolsa.test.mjs:18 | respondido y resuelto a tiempo no vencido | ambos false | ticket con respuesta y resolución a tiempo no aparece en vencidos |
| tests/sla-bolsa.test.mjs:26 | resuelto con retraso marcado tarde pero no overdue | resolutionLate true, active false, overdue false | ticket Resuelto tarde: resolution_late true, no en vencidos |
| tests/sla-bolsa.test.mjs:35 | en espera de cliente sigue activo | active true; overdue false con respuesta a tiempo | Esperando cliente cuenta como activo |
| tests/sla-bolsa.test.mjs:41 | estados y prioridades documentados | arreglos exactos de stages y priorities | enum Estado y Prioridad con casos exactos y orden |
| tests/sla-bolsa.test.mjs:46 | minutesUsed suma | 30+45+15=90; vacío 0 | suma de minutos de un ticket |
| tests/sla-bolsa.test.mjs:52 | bolsa resta sin excedente | 120 de 300: used 120, remaining 180, extra 0, estimate 0 | uso de bolsa dentro de lo incluido |
| tests/sla-bolsa.test.mjs:62 | excedente y estimación CLP | 360 de 300 a 25000/h: remaining 0, extra 60, estimate 25000 | excedente = max(0,usado-incluido), estimate = round(extra*tarifa/60) |
| tests/sla-bolsa.test.mjs:72 | ignora no facturable y otros meses | solo billable del mes pedido cuenta (60) | solo billable y del mes consultado |
| tests/sla-bolsa.test.mjs:83 | separa contratos | uso independiente por contrato (400 y 100) | bolsa calculada por contrato |
| tests/odoo-csv.test.mjs:8 | sin mecanismo de conexión | el script no contiene xmlrpc, jsonrpc, 8069, requests, urllib, socket, http | en Laravel, comando de exportación Odoo sin Http::/clientes de red (test arquitectónico) |
| tests/odoo-csv.test.mjs:12 | se declara offline | texto contiene 'sin escrituras externas' (u otras) | el comando declara en su ayuda que es offline |
| tests/odoo-csv.test.mjs:16 | exporta CSV, JSON y LEEME | al menos 4 CSV, respaldo_completo.json y LEEME.txt | ejecutar comando y assert 6 CSV + respaldo + LEEME |
| tests/odoo-csv.test.mjs:22 | no imprime secretos | sin print de password/clave/secret | salida del comando sin secretos |
| tests/esquema-supabase.test.mjs | crea 2 tablas, RLS, revoke anon/authenticated | infraestructura Supabase (no dominio) | no aplica en Laravel (usar policies/auth) |

### J. Para el IR v1 (borrador)

Sugerencia de normalización: pasar el blob JSON a tablas relacionales; `owner/workshop_id` -> tenant (`rls_isolated` = aislado por tenant). `auditable?` = el dominio ya audita cada mutación en `audit[]`. `soft_deletes?` = no (no existe borrado en ninguna entidad; se desactiva o se anula).

| entity name | table | soft_deletes | auditable | rls_isolated | fields[name:type] | relations | state_machine | business_rules |
|---|---|---|---|---|---|---|---|---|
| Workshop (settings) | workshops | no | si | tenant raíz | name:string150, email:string150?, phone:string50?, revision:bigint, demo:bool, schema_version:int | hasMany todo | no | revision optimista; SLA por defecto |
| SlaPolicy | sla_policies | no | si | si | priority:enum, response_hours:int(1-8760), resolution_hours:int(1-8760) | belongsTo Workshop | no | resolution>=response; solo tickets nuevos |
| Customer | customers | no | si | si | name:string150, contact:string150?, email:string150?, phone:string50?, notes:text? | hasMany Contract, Ticket | no | name obligatorio |
| Agent | agents | no | si | si | name:string150, specialty:string100?, active:bool | hasMany Ticket, TimeEntry | no | no desactivar con tickets activos |
| Contract | contracts | no | si | si | customer_id:fk, name:string150, start:date, end:date, included_minutes:int, monthly_fee:int, hourly_rate:int, notes:text | belongsTo Customer; hasMany Ticket | derivado Vigente/Finalizado/Próximo | sin solape por cliente; inmutable |
| Ticket | tickets | no | si | si | id:int (desde 2001), customer_id:fk, contract_id:fk?, agent_id:fk?, title:string200, description:text8000, category:string80, priority:enum, status:enum, created_at, response_due, resolution_due, first_response_at?, resolved_at?, closed_at?, reopened_at?, resolution:text?, verification:text? | belongsTo Customer, Contract, Agent; hasMany Message, TimeEntry, TicketEvent | Nuevo, En curso, Esperando cliente, Resuelto, Cerrado (ver C) | SLA 24/7, plazos fijos, overdue, contrato vigente al crear |
| TicketMessage | ticket_messages | no | si | si | ticket_id:fk, kind:enum(3), body:text8000, reference:string?, actor:string, date | belongsTo Ticket | no | Respuesta entregada exige confirmación y referencia; fija first_response_at; no en Cerrado |
| TimeEntry | time_entries | no (se anula) | si | si | ticket_id:fk, agent_id:fk, date:date, minutes:int(0-1440), billable:bool, description:text, voided:bool, original_minutes:int?, void_reason:text? | belongsTo Ticket, Agent | activo -> anulado | tope 1440 por responsable/día; fecha entre creación y hoy; dentro de contrato si billable; no en Cerrado |
| TicketEvent (history) | ticket_events | no | es el log | si | ticket_id:fk, date, text:string, actor:string? | belongsTo Ticket | no | solo se agrega |
| Article | articles | no | si | si | title:string200, category:string80, body:text16000, updated_at | no | no | categoría por defecto 'General' |
| AuditLog | audit_logs | no | es el log | si | date, actor, action:string, reference:string?, detail:string200 | no | no | un registro por mutación |
| AdminSession (solo si se mantiene acceso propio) | sessions | no | no | si | workshop_id, token_hash, expires:bigint | belongsTo Workshop | no | 12 h; throttle 10/15 min/IP; contraseña >=16; en Laravel sustituible por auth estándar |

Reglas derivadas clave para `business_rules[]`: BR-SLA (domain.ts:7), BR-BOLSA (domain.ts:9), BR-TRANS (domain.ts:19), BR-PRIMERA-RESP (domain.ts:20), BR-TIEMPO (domain.ts:21), BR-ANULA (domain.ts:22), BR-RESOLVER (domain.ts:23), BR-REABRIR (domain.ts:24), BR-CONTRATO-SIN-SOLAPE (domain.ts:15), BR-DESACTIVAR-AGENTE (domain.ts:14), BR-PLAZOS-FIJOS (domain.ts:16,18,24,26).


---

## 2.5 Taller v2.1 (hefesto-taller-v2.1-supabase-odoo)

Fuente: origin/main de Hefesto-spa/hefesto-taller-v2.1-supabase-odoo. Convenciones: `W` = lib/workshop.ts (capa v2), `V1` = lib/workshop-v1.ts, `P` = app/page.tsx, `A` = app/advanced.tsx, `R` = app/api/workshop/route.ts. Toda la lógica está minificada en pocas líneas largas: se cita línea y nombre de rama (`a.type===...`).

Diferencia workshop.ts vs workshop-v1.ts: V1 es la capa original (estados, `total`, `paid`, `money`, seed demo y `mutate` con las acciones de clientes, órdenes, presupuesto, pagos, checklist, fotos, citas simples, repuestos, ajustes y técnicos). W es la capa v2 que envuelve a V1: importa `mutate as legacy` (W:1), reexporta `money,total,paid,statuses` (W:2), añade colecciones nuevas (`normalize`, W:4), las acciones nuevas (proveedores, compras, servicios, caja, gastos, garantías, tareas, tiempos, cancelación) y endurece algunas de V1 antes de delegar con `legacy(s,a)` (W:29-30: cita con solapamiento por duración, motivo obligatorio en `stock`, caja abierta para pago en efectivo, tareas hechas para entregar, `sessionId` en pagos, costo en líneas). Además W añade el libro de movimientos de stock y la auditoría (W:32-33). La UI, la API y el portable importan siempre W; V1 solo se usa vía W. Para Laravel hay que portar ambas como una sola máquina de reglas (v2 prevalece).

### A. Resumen del dominio
Gestión de un taller de reparación (equipos informáticos, celulares, tablets, vehículos). Flujo: recepción de la orden de trabajo (OT) con fotos y accesorios, diagnóstico, presupuesto con mano de obra y repuestos (IVA 19% sobre neto, CLP), autorización registrada del cliente, reparación con tareas y tiempos, control de calidad, cobro manual y entrega con garantía. Incluye inventario de repuestos con libro de movimientos, compras con recepción parcial a proveedores, caja con arqueo y gastos, casos de garantía, catálogo de servicios, agenda de citas por técnico, auditoría y exportación/importación JSON v2. Un taller por instalación (un documento JSON por propietario/`workshop_id`), sin multiusuario, sin facturación tributaria ni conexión a Odoo.

### B. Entidades y campos
Persistencia hoy: NO hay tablas por entidad. Todo el estado es UN blob JSON por taller: D1/SQLite `workshops(owner PK text, data text NOT NULL, revision integer NOT NULL default 0)` (db/schema.ts:2, drizzle/0000_flat_christian_walker.sql:1-5) o Supabase `hefesto_taller_states(workshop_id text PK, state jsonb NOT NULL check object, revision bigint default 0 check >=0, updated_at timestamptz default now())` más `hefesto_taller_sessions(workshop_id FK cascade, token_hash, expires bigint, PK(workshop_id, token_hash))` con índice por `expires` (supabase/migrations/202610130001_hefesto_taller.sql:4-16), RLS activado, sin políticas, solo `service_role`. Control de concurrencia optimista por `revision` (R:10; 409 si difiere). Todos los IDs son `crypto.randomUUID()` (W:9) salvo seed (`c1`,`p1`,`a1`, órdenes numéricas como string) y el ID de orden. Los tipos son inferidos (el código usa `any`); "obligatorio" refleja la validación del servidor.

**Workshop (documento raíz)** - blob JSON; `schemaVersion=2` (W:4), `demo:boolean` (V1:5, `false` en portable, server.mjs:18).
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| settings | objeto | si | ver Settings |
| technicians | string[] | si | lista de nombres únicos; no son cuentas (P:42) |
| customers, inventory, orders, appointments | arreglos | si | validateTransfer exige arreglo (lib/transfer.ts:1) |
| suppliers, purchases, movements, expenses, cashSessions, claims, services, audit | arreglos | no (se rellenan `[]` en `normalize`, W:4) | |
| demo | bool | no | marca datos de ejemplo |

**Settings** (embebido; V1:17)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| name | string<=100 | si | error 'Indica el nombre del taller' |
| phone | string<=50 | no | |
| email | string<=150 | no | |
| address | string<=200 | no | |
| warranty | entero >=0 (<=1e8) | si | días; default seed 90 (V1:5); se congela en la orden al entregar |

**Technician**: solo `string` único (V1:18, max 100); no tiene ID ni baja. Se referencia por nombre desde orders/appointments/timeEntries.

**Customer** (V1:10-11) `id`
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| name | string<=150 | si | 'Indica el nombre' |
| email | string<=150 | no | |
| phone | string<=50 | no | |
| rut | string<=30 | no | sin validación de dígito verificador |
| notes | string<=2000 | no | |
Relaciones: 1-N Order (`orders.customerId`). No se puede borrar.

**Order (orden de trabajo, OT)** (V1:12) `id` = string numérico: `max(1000, ids)+1` (V1:12), seed 1042-1048
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string numérico | si | correlativo; clave de migración |
| customerId | FK Customer | si | 'Selecciona un cliente' |
| device | string<=150 | si | |
| type | enum Computador/Celular/Tablet/Vehículo/Otro | no | llega como `deviceType`, <=30 sin validar enum en servidor (P:53 lista las 5) |
| status | enum | si | ver C; inicial 'Recibido' |
| technician | string | si | si no está en la lista usa `technicians[0]` (V1:12) |
| issue | string<=2000 | si | no editable luego |
| priority | 'Normal'/'Alta' | si | cualquier otro valor -> 'Normal' |
| created | date YYYY-MM-DD (UTC) | si | |
| due | string<=10 | si | no se valida formato |
| serial | string<=100 | no | serie o patente |
| accessories | string<=2000 | no | default seed 'Equipo sin accesorios' |
| diagnosis | string | no | |
| checklist | mapa label->bool | si | claves fijas: 'Accesorios verificados','Estado exterior registrado','Prueba de funcionamiento','Limpieza y revisión final' (V1:27) |
| approved | bool | si | autorización de presupuesto |
| deliveredAt | ISO datetime | no | se fija al pasar a Entregado (V1:20) |
| warrantyDays | int | no | copia de `settings.warranty` al entregar |
| cancelled, cancelledAt, cancelReason | bool, ISO, string | no | W:26 |
| lines, payments, history, photos, tasks, timeEntries | arreglos embebidos | si | `tasks`,`timeEntries` se normalizan a `[]` (W:4) |
Calculados: `total(o)=round(sum(qty*price)*1.19)`, `paid(o)=sum(payments.amount)`.

**OrderLine (concepto de presupuesto)** (V1:24, embebida en Order.lines)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| description | string<=200 | si* | si hay repuesto toma `product.name`; 'Indica el servicio' |
| qty | entero 1..1000 | si | 'Cantidad inválida' |
| price | número 0..1e8 | si | precio neto; con repuesto toma `product.price` |
| productId | FK Product | no | si existe descuenta stock |
| cost | número/null | no | snapshot de `product.cost` (W:30), no se muestra en la UI |

**Payment** (V1:26, embebida en Order.payments)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| amount | número >0 y <= saldo | si | |
| method | string<=50 | si | UI ofrece Transferencia/Efectivo/Tarjeta; servidor no valida enum |
| date | ISO datetime | si | |
| sessionId | FK CashSession | no | sesión de caja abierta al pagar (W:30) |

**OrderPhoto** (V1:28): `id` uuid, `data` data URL base64 jpeg/png/webp (<450000 caracteres), `name` string<=100. Máximo 8 por orden.

**HistoryEntry** (embebida): `date` ISO, `text` string. Se antepone (`unshift`); no tiene id. Sirve de bitácora por orden.

**Task (plan de trabajo)** (W:23): `id` uuid, `title` string<=200 obligatorio, `done` bool (default false).

**TimeEntry** (W:25): `id` uuid, `date` ISO, `minutes` entero-numérico >=1, `description` obligatoria (<=2000), `technician` = técnico de la orden.

**Product / Repuesto (inventory)** (V1:15) 
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| name | string<=150 | si | |
| sku | string<=50 | si | UNICO (comparación sobre `a.sku` crudo, V1:15) 'El SKU ya existe' |
| stock | entero >=0 | si | `Math.floor(amount())` |
| min | entero >=0 | si | umbral de alerta |
| price | número >=0 | si | precio neto de venta |
| cost | número | no | último costo de compra recibida (W:16) |

**Appointment (cita)** (V1:13, W:29)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| title | string<=150 | si | 'Completa la cita' |
| customer | string (NOMBRE, no FK) | no | <=150 |
| date | YYYY-MM-DD | si | regex W:29 |
| time | HH:MM | si | |
| duration | minutos 1..480, default 30 | si | `start+duration<=1440` |
| technician | string<=100 | si | |
Regla de unicidad: sin solapamiento por técnico y fecha.

**Supplier** (W:14): `id`, `name`<=150 (obligatorio, 'Indica nombre del proveedor'), `rut`<=30, `email`<=150, `phone`<=50, `notes`.

**Purchase (orden de compra)** (W:15)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| number | entero correlativo | si | `purchases.length+1`; se muestra `OC-0001` (A:11) |
| supplierId | FK Supplier | si | 'Selecciona proveedor' |
| lines | PurchaseLine[] (1..99) | si | 'Agrega repuestos' |
| status | 'Pendiente'/'Parcial'/'Recibida' | si | ver C |
| created | ISO | si | |
| reference | string<=100 | no | factura |
| receipts | PurchaseReceipt[] | si | |

**PurchaseLine**: `id` uuid, `productId` FK ('Repuesto inexistente'), `qty` entero >=1, `cost` >=0 (neto), `received` entero (default 0, <= qty).
**PurchaseReceipt**: `date` ISO, `reference`<=100, `lines` (copia cruda de `[{id,qty}]` enviados).

**StockMovement (libro de inventario)** (W:32): `id`, `productId`, `date`, `delta` int, `balance` int, `reason` (texto o tipo de acción), `reference` (id de la acción), `actor`. Se genera automáticamente para todo producto cuyo stock cambió en la acción.

**Expense** (W:20): `id`, `date`, `description`<=200 (obligatorio), `category`<=50, `amount` >=1, `method`<=50, `sessionId` (caja abierta o undefined), `reference`<=100.

**CashSession (sesión de caja)** (W:18-19)
| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| openedAt, openedBy | ISO, actor | si | |
| opening | número >=0 | si | fondo inicial |
| closedAt | ISO | no | abierta si falta |
| expected, counted, difference | números | al cerrar | difference=counted-expected |
| notes | string | no | |
Unicidad lógica: una sola sesión abierta a la vez.

**WarrantyClaim (caso de garantía)** (W:21-22): `id`, `orderId` FK, `reason` (obligatorio), `created`, `status` 'Abierta'/'Cerrada', `resolution` (obligatoria al cerrar), `closedAt`.

**Service (catálogo)** (W:17): `id`, `name`<=150 (obligatorio 'Indica el servicio'), `price` >=0, `minutes` >=0, `category`<=60.

**AuditEntry** (W:33): `id`, `date`, `actor`, `action` (= tipo de acción), `reference` (a.id), `detail`<=200 (`reason||reference||description||name`).

**Sesiones (infra del portable)**: `hefesto_taller_sessions` (workshop_id, token_hash, expires) - cookie HttpOnly 12 h (docs/API.md:7); no es dominio.

### C. Estados y transiciones
| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| Orden: Recibido | -> Diagnóstico | acción `status` con `a.status===statuses[i+1]`; botón del drawer con el nombre del siguiente estado | V1:20; P:51 |
| Orden: Diagnóstico | -> Por aprobar | idem | V1:20 |
| Orden: Por aprobar | -> En reparación solo si `approved` ('Registra la autorización del presupuesto'). `approve` solo en este estado y con >=1 línea | `approve` (V1:23) y luego `status` | V1:20, V1:23 |
| Orden: En reparación | -> Listo | `status` | V1:20 |
| Orden: Listo | -> Entregado si `paid>=total` ('Existe un saldo pendiente'), checklist 'Prueba de funcionamiento' y 'Limpieza y revisión final' ('Completa el control de calidad') y todas las tareas `done` ('Quedan tareas pendientes') | `status` | V1:20; W:30 |
| Orden: Entregado | terminal; fija `deliveredAt` y `warrantyDays`; permite abrir garantías; bloquea edición, líneas, tareas, tiempos y cancelación | - | V1:20; W:21,23-26 |
| Orden: cualquier salto distinto al siguiente (saltar o retroceder) | prohibido: 'Avanza al siguiente estado' | | V1:20 |
| Orden: cancelada (flag `cancelled`, el `status` no cambia) | desde cualquier estado distinto de Entregado, sin pagos, sin `approved`, con motivo; restituye stock de líneas con producto; terminal (cualquier acción posterior: 'La orden está cancelada') | `cancelOrder` | W:26, W:28 |
| Compra: Pendiente | -> Parcial / Recibida | `receivePurchase` | W:15-16 |
| Compra: Parcial | -> Parcial / Recibida | `receivePurchase`; Recibida = todas las líneas `qty===received` | W:16 |
| Compra: Recibida | terminal ('Compra inválida o ya recibida') | | W:16 |
| Caja: sin sesión abierta | -> Abierta | `cashOpen` ('Ya hay una caja abierta' si existe) | W:18 |
| Caja: Abierta | -> Cerrada con arqueo | `cashClose` ('No hay caja abierta') | W:19 |
| Garantía: Abierta | -> Cerrada con resolución | `closeClaim` ('Indica una resolución para el caso abierto') | W:22 |
| Garantía: (sin caso) | -> Abierta si la orden está Entregada con `deliveredAt`, dentro de plazo, sin otra abierta | `claim` | W:21 |
| Cita | creada / eliminada (no hay estado) | `appointment` / `cancelAppointment` | W:29; V1:14 |
| Tarea | done false <-> true | `toggleTask` (solo órdenes no entregadas ni canceladas) | W:24 |
Estado inicial al crear: 'Recibido' (V1:12). Los estados válidos están duplicados en `statuses` (V1:1), `validateTransfer` (lib/transfer.ts:1), el módulo Odoo (taller.py:14, import_wizard.py:30).

### D. Acciones del usuario
Mensaje de éxito común: toast 'Cambios guardados' (P:18, visible 3500 ms, P:17); durante la llamada se muestra 'Guardando…' (P:67). El error se muestra en un banner `role="alert"` con el mensaje del servidor (P:31, P:18). Conflicto 409: recarga y muestra 'Hay cambios recientes. Recarga antes de continuar.' (R:10) u 'Otro cambio se guardó primero. Recarga y vuelve a intentar.' (R:10). Solo se manda un POST a la vez (`busy`).
| acción | pantalla/botón | efecto | mensaje error literal | archivo:línea |
|---|---|---|---|---|
| Crear cliente | Clientes > 'Nuevo cliente' > 'Guardar cliente' | agrega Customer | 'Indica el nombre' | P:56; V1:10 |
| Editar cliente | Clientes > tarjeta > 'Editar cliente' > 'Guardar cambios' | reemplaza name, email, phone, rut, notes | 'Cliente o nombre inválido' | P:65,55; V1:11 |
| Crear orden | 'Nueva orden' > 'Crear orden de trabajo' | Order 'Recibido', historial 'Recepción registrada' | 'Selecciona un cliente'; 'Completa equipo, problema y fecha' | P:53; V1:12 |
| Editar orden | drawer Resumen > 'Editar datos y asignación' > 'Guardar cambios' | actualiza device, technician, due, serial, accessories, priority; historial 'Datos de la orden actualizados' | 'La orden ya fue entregada'; 'Completa los datos'; 'Orden no encontrada' | P:45,54; V1:19 |
| Avanzar estado | drawer: botón con el nombre del siguiente estado | cambia estado; historial 'Estado: X' | 'Avanza al siguiente estado'; 'Registra la autorización del presupuesto'; 'Existe un saldo pendiente'; 'Completa el control de calidad'; 'Quedan tareas pendientes' | P:51; V1:20; W:30 |
| Guardar diagnóstico | drawer Resumen > 'Guardar diagnóstico' | diagnosis (<=2000); historial 'Diagnóstico actualizado' | - | P:45; V1:21 |
| Nota interna | drawer Historial > 'Guardar nota' | antepone nota al historial | 'Escribe una nota' | P:50; V1:22 |
| Control de calidad | drawer Resumen: 4 casillas | checklist[label]=bool | 'Control inválido' | P:45; V1:27 |
| Agregar mano de obra | drawer Presupuesto > 'Mano de obra' > 'Agregar al presupuesto' (o botón de servicio del catálogo) | línea; historial 'Concepto agregado al presupuesto' | 'Presupuesto autorizado: no se puede modificar'; 'Cantidad inválida'; 'Indica el servicio'; 'Monto inválido' | P:59; V1:24 |
| Agregar repuesto | drawer Presupuesto > 'Repuesto' > 'Agregar y descontar stock' | línea con productId; descuenta stock; movimiento 'line' | 'Stock insuficiente' | P:60; V1:24; W:30,32 |
| Quitar concepto | drawer Presupuesto > icono papelera | quita línea y restituye stock | 'Presupuesto autorizado'; 'Concepto no encontrado' | P:46; V1:25 |
| Registrar autorización | drawer Presupuesto > 'Registrar autorización del cliente' (habilitado solo en 'Por aprobar') | approved=true; historial 'Autorización registrada por el taller: <ref>' | 'Debe existir un presupuesto pendiente'; 'Indica quién autorizó y por qué medio' | P:46,62; V1:23 |
| Registrar pago | drawer Pagos > 'Registrar pago' (requiere approved y saldo) | agrega Payment con sessionId; historial 'Pago registrado: $X' | 'El pago requiere presupuesto autorizado y no puede exceder el saldo'; 'Abre caja antes de recibir efectivo' | P:47,61; V1:26; W:30 |
| Adjuntar foto | drawer Fotos > 'Agregar fotografía' (cliente redimensiona a 1000 px JPEG calidad 0.6; rechaza >10 MB) | Photo; historial 'Fotografía de recepción adjunta' | 'Imagen inválida o límite de 8 fotos alcanzado'; cliente: 'La imagen supera 10 MB', 'No se pudo leer la fotografía' | P:48; V1:28 |
| Agregar tarea | drawer Trabajo > 'Agregar tarea' | Task; historial 'Tarea agregada: X' | 'Orden no editable'; 'Indica una tarea' | A:20; W:23 |
| Marcar tarea | drawer Trabajo: casilla | done | 'Orden inválida'; 'Tarea no encontrada' | A:20; W:24 |
| Registrar tiempo | drawer Trabajo > 'Registrar tiempo' | TimeEntry; historial 'Tiempo de trabajo registrado' | 'Orden no editable'; 'Describe el trabajo'; 'Cantidad o monto inválido' | A:20; W:25 |
| Cancelar orden | drawer Trabajo > 'Cancelar esta orden' > 'Confirmar cancelación' (solo si no aprobada) | cancelled, restituye stock; historial 'Orden cancelada: motivo' | 'No se puede cancelar esta orden'; 'La orden tiene pagos; requiere conciliación antes de cancelar'; 'No se cancela automáticamente una reparación autorizada'; 'Indica motivo' | A:22; W:26 |
| Abrir garantía | drawer Trabajo (orden Entregada) > 'Abrir caso de garantía' | Claim 'Abierta'; historial 'Caso de garantía abierto' | 'Requiere una entrega con fecha registrada'; 'El plazo de garantía registrado venció'; 'Indica el motivo'; 'Ya existe una garantía abierta' | A:21; W:21 |
| Cerrar garantía | Garantías > 'Cerrar caso' | Claim 'Cerrada' | 'Indica una resolución para el caso abierto' | A:14; W:22 |
| Crear repuesto | Repuestos > 'Nuevo repuesto' > 'Guardar repuesto' | Product | 'Nombre y SKU son obligatorios'; 'El SKU ya existe'; 'Monto inválido' | P:57; V1:15 |
| Ajustar stock | Repuestos > 'Ajustar stock' > 'Guardar movimiento' | stock += delta; movimiento con motivo | 'Indica el motivo del ajuste'; 'Repuesto no encontrado'; 'Movimiento de stock inválido' | P:63; W:30; V1:16 |
| Agendar cita | Agenda > 'Agendar cita' > 'Agendar' | Appointment con duración | 'Fecha u hora inválida'; 'Duración inválida'; 'La cita se superpone con otra del técnico'; 'Completa la cita' | P:58; W:29; V1:13 |
| Cancelar cita | Agenda > X > 'Confirmar cancelación' | elimina cita (sin estado ni historial) | - | P:64; V1:14 |
| Crear proveedor | Compras y proveedores > 'Agregar proveedor' > 'Guardar proveedor' | Supplier | 'Indica nombre del proveedor' | A:9; W:14 |
| Crear compra | 'Nueva compra' > líneas > 'Crear compra' | Purchase 'Pendiente' | 'Selecciona proveedor'; 'Agrega repuestos'; 'Repuesto inexistente'; 'Cantidad entera requerida'; 'Cantidad o monto inválido'; UI: 'Crea un repuesto antes de comprar' | A:10; W:15 |
| Recibir compra | tarjeta de compra > 'Confirmar recepción' | suma stock, `cost`=costo de línea, estado Parcial/Recibida | 'Compra inválida o ya recibida'; 'Indica cantidades recibidas'; 'Línea duplicada'; 'La recepción supera lo pendiente' | A:11; W:16 |
| Crear servicio | Catálogo de servicios > 'Nuevo servicio' > 'Guardar servicio' | Service | 'Indica el servicio' | A:15; W:17 |
| Abrir caja | Caja y gastos > 'Abrir caja' | CashSession | 'Ya hay una caja abierta' | A:13; W:18 |
| Cerrar caja | 'Realizar cierre de caja' | expected, counted, difference | 'No hay caja abierta' | A:13; W:19 |
| Registrar gasto | 'Registrar gasto' | Expense | 'Indica el concepto'; 'Abre caja para registrar una salida en efectivo' | A:13; W:20 |
| Guardar configuración | Configuración > 'Guardar configuración' | settings | 'Indica el nombre del taller' | P:42; V1:17 |
| Agregar técnico | Configuración > 'Agregar' | technicians.push | 'Nombre vacío o duplicado' | P:42; V1:18 |
| Vista cliente | drawer > 'Vista cliente' | solo lectura: línea de tiempo + total, saldo y garantía; 'Vista previa privada del cliente. No es un enlace público de seguimiento.' | - | P:45 |
| Imprimir orden | drawer > icono impresora | `window.print()` del documento de servicio | - | P:44,51 |
| Buscar / filtrar | barra de búsqueda; filtro estado (Todas/estados/Canceladas); vista Lista/Tablero | filtrado cliente por id, equipo, cliente, técnico | 'No hay órdenes con estos filtros.' | P:25,35 |
| Ver pendientes | campana | lista presupuestos 'Por aprobar' y stock bajo mínimo | 'No hay autorizaciones pendientes.' | P:66 |
| Error de autenticación/validación genérico | - | 401 'Inicia sesión para acceder' (GET) / 'Acceso no autorizado' (POST); 403 'Origen no permitido'; 413 'Solicitud demasiado grande'; 500 'No se pudo cargar el taller. Intenta nuevamente.'; 400 mensaje de la regla o 'No se pudo guardar'; acción desconocida 'Acción desconocida' | | R:9-10; V1:29 |

### E. Reglas de negocio
| regla | detalle con fórmulas/umbrales/constantes | archivo:línea |
|---|---|---|
| IVA y total | `total(o)=Math.round(sum(qty*price)*1.19)`; precios y costos son netos; moneda CLP sin decimales (`maximumFractionDigits:0`) | V1:2-3 |
| Pagado y saldo | `paid=sum(payments.amount)`; saldo=`total-paid` | V1:4; P:47 |
| Estados secuenciales | lista fija de 6; solo se avanza al inmediato siguiente | V1:1, V1:20 |
| Autorización antes de reparar | pasar a 'En reparación' exige `approved`; `approve` solo en 'Por aprobar' con >=1 línea y referencia de quién/qué medio | V1:20, V1:23 |
| Presupuesto congelado | tras `approved` o 'Entregado' no se agregan ni quitan líneas | V1:24, V1:25 |
| Cantidad de línea | entero 1..1000 | V1:24 |
| Stock por línea | línea de repuesto exige `stock>=qty`, descuenta; `removeLine` y `cancelOrder` restituyen; precio del repuesto = `product.price` | V1:24-25; W:26 |
| Costo en línea | al agregar línea guarda `cost` = costo vigente del producto o null | W:30 |
| Pago | `0 < monto <= total-paid` y orden `approved`; método Efectivo exige caja abierta; el pago guarda `sessionId` de la caja abierta | V1:26; W:30 |
| Entrega | `paid>=total`, checklist 'Prueba de funcionamiento' y 'Limpieza y revisión final' verdaderos, todas las tareas `done`; al entregar `deliveredAt=ahora`, `warrantyDays=settings.warranty` | V1:20; W:30 |
| Garantía | solo orden 'Entregado' con `deliveredAt`; vence si `Date.now() > deliveredAt + (warrantyDays ?? settings.warranty)*86400000`; un solo caso abierto por orden; órdenes antiguas sin fecha no inventan plazo | W:21; A:21 |
| Cancelación | no Entregado, no cancelada, sin pagos (`!paid`), sin `approved`, con motivo; restituye stock; después la orden queda inmutable | W:26, W:28 |
| Edición congelada | `updateOrder` prohibido en Entregado; tareas/tiempos prohibidos en Entregado o cancelada | V1:19; W:23-25 |
| Cantidad/monto genérico (v2) | número finito `>=0` (o `>=1` si `positive`) y `<=1e8`; 'Cantidad o monto inválido' | W:8 |
| Monto genérico (v1) | `0<=n<=100000000`; 'Monto inválido' | V1:8 |
| Truncado de textos | `text(v,n=2000)` trim + slice; límites por campo (150/50/30/100/200/60) | W:7; V1:7 |
| SKU único | no se repite SKU entre productos | V1:15 |
| Ajuste de stock | delta entero distinto de 0 y `stock+delta>=0`; motivo obligatorio (v2) | V1:16; W:30 |
| Libro de movimientos | tras cada acción, por cada producto con stock distinto se crea movimiento `{delta,balance,reason=a.reason||a.type,reference=a.id,actor}` | W:12, W:32 |
| Auditoría | toda acción exitosa crea AuditEntry (no se registra si falla: la mutación es sobre copia `structuredClone`) | W:12, W:33 |
| Mutación atómica | `mutate` trabaja sobre `structuredClone(input)`; si lanza error no hay cambios | W:12 |
| Compras | proveedor existente; 1..99 líneas; qty entera >=1; cost >=0; número correlativo `length+1` | W:15 |
| Recepción de compras | admite parciales; por línea `qty_recibida<=pendiente`; sin líneas duplicadas; al menos una qty>0; suma al stock y fija `product.cost` = costo de la línea (último costo, no promedio); estado Recibida cuando todas completas, si no Parcial; no registra pago | W:16 |
| Efectivo esperado | `opening + sum(pagos Efectivo de la sesión) - sum(gastos Efectivo de la sesión)` | W:10 |
| Arqueo | `difference=counted-expected`; una sola caja abierta | W:18-19 |
| Gastos | concepto obligatorio; monto >=1; gasto en Efectivo exige caja abierta | W:20 |
| Cita | fecha `^\d{4}-\d{2}-\d{2}$`, hora `^\d{2}:\d{2}$`; duración default 30, 1..480, `inicio+duración<=1440`; sin solape con otra cita del mismo técnico y fecha: `start < otroInicio+(otraDuración||30) && start+dur > otroInicio` (v1 además rechaza misma hora exacta) | W:29; V1:13 |
| Fotos | máx 8 por orden; data URL `^data:image/(jpeg|png|webp);base64,`; <450000 caracteres; cuerpo POST <500000 | V1:28; R:10 |
| Técnico por defecto | si el técnico enviado no está en la lista usa el primero | V1:12 |
| Control de concurrencia | `body.revision` debe ser igual a la actual; UPDATE condicionado `WHERE revision=?` | R:10 |
| Origen | si hay cabecera Origin distinta del origen de la URL: 403 | R:10 |
| Hoy / vencimiento | zona 'America/Santiago'; entrega vencida en rojo si `due<hoy` y no Entregado | P:10, P:26 |
| Stock bajo | `stock<=min` | P:25 |
| Saldo por cobrar | suma de `total-paid` solo de órdenes `approved` (incluye canceladas aprobadas: no se pueden cancelar aprobadas) | P:40 |
| Orden activa | `!cancelled && status!=='Entregado'` | P:25 |
| Validación de respaldo | formato 'hefesto-taller', versión 2, IDs únicos y no vacíos por colección, cliente existente, estado válido, líneas qty>=1/price>=0, productId existente, pago >=0, foto data URL | lib/transfer.ts:1 |

### F. Reportes y exportaciones propios del dominio
| reporte/exportación | contenido | archivo:línea |
|---|---|---|
| Panel Resumen | 4 métricas (activas, por aprobar, listas, pagos acumulados), pulso por etapa, agenda de hoy (3 primeras), 5 órdenes recientes, repuestos bajo mínimo | P:32-34 |
| Tablero Kanban | columnas por estado con total por tarjeta | P:35 |
| Caja y pagos | pagos recibidos, saldo por cobrar, nº transacciones, historial de pagos | P:40 |
| Reportes | barras de carga por técnico (órdenes activas) y distribución por tipo de equipo | P:41 |
| CSV de órdenes | `hefesto-ordenes.csv`, `;` UTF-8 con BOM, columnas Orden, Cliente, Equipo, Estado, Total CLP, Pagado CLP; neutraliza fórmulas (`^[=+@-]` -> `'`) | P:23 |
| Respaldo JSON | `hefesto-taller-respaldo.json` (estado completo) y `hefesto-taller-v2.json` con envoltorio `{format:'hefesto-taller',version:2,exportedAt,state}` | P:41; A:17 |
| Libro de inventario | tabla y export `movimientos-inventario.json` | A:12 |
| Auditoría | tabla filtrable por fecha, export `auditoria-hefesto.json` | A:16 |
| Caja y gastos | estado de caja, efectivo esperado, gastos acumulados, tabla de gastos, historial de cierres | A:13 |
| Documento de servicio imprimible | cabecera del taller, datos de OT, cliente, líneas, total con IVA 19%, pagado, saldo, garantía, firmas; leyenda 'Documento comercial de servicio. No constituye boleta ni factura tributaria.' | P:44 |
| Vista cliente | línea de tiempo y total/saldo/garantía | P:45 |
| CSV Odoo offline | `01_clientes.csv`, `02_proveedores.csv`, `03_productos.csv`, `04_stock_conciliar.csv`, `05_ordenes_conciliar.csv`, `06_pagos_conciliar.csv`, `hefesto-completo.json`, `manifest.json` (sha256 de origen y conteos) | migration/prepare_odoo.py:14-22 |
| CLI de traspaso | `validate|import|export` del JSON v2; import rechaza instancias con datos | portable/tools/transfer.mjs:5-10 |

### G. Integración con Odoo
Módulo propio `odoo/hefesto_taller` (Odoo 18, LGPL-3, `depends: base, product`, `application: True`, manifest versión 18.0.2.0.0; __manifest__.py:1-10). Es receptor de datos, no sincroniza.
| elemento | detalle | archivo:línea |
|---|---|---|
| Modelo `hefesto.taller.order` | name (req), source_id (req, index), company_id (req), partner_id (req), device (req), serial, stage (Selection de los 6 estados, req), cancelled, technician (Char), issue, diagnosis, due (Date), currency_id, line_ids, payment_ids, source_json (Text, solo `base.group_system`), total y paid calculados; `_order='id desc'`; unicidad SQL `(source_id, company_id)` | models/taller.py:4-32 |
| Cálculo total Odoo | `floor(sum(qty*price)*1.19+0.5)` (equivale a `round` del TS para positivos) | models/taller.py:31 |
| Modelo `hefesto.taller.line` | order_id (cascade), company_id related, name, quantity (Float), price (Float). Sin link a producto | models/taller.py:34-41 |
| Modelo `hefesto.taller.payment` | order_id (cascade), company_id related, reference, date_text (Char), method, amount | models/taller.py:43-51 |
| Modelo `hefesto.taller.snapshot` | name, company_id, checksum (sha256, index, req), payload (Binary attachment), report | models/taller.py:53-60 |
| Wizard `hefesto.taller.import` (Transient) | payload, filename, update_existing (default False), dry_run (default True), report | wizard/import_wizard.py:5-12 |
| Reglas del wizard | solo `base.group_system`; límite 100 MB; valida listas customers/inventory/orders, id de orden único, cliente existente, estado válido, línea qty>0 y price>=0 ('Respaldo inválido. Exporta JSON v2 desde Hefesto.'); empresa en moneda CLP; dry-run solo cuenta | import_wizard.py:14-41, 74 |
| Mapeo | customers y suppliers -> `res.partner` (name, email, phone, comment='RUT origen: <rut>\n<notes>', company_id); inventory -> `product.template` (name, default_code=sku, list_price=price, company_id); orders -> `hefesto.taller.order` (name='OT-'+id, source_id, partner, device, serial, stage=status, cancelled, technician, issue, diagnosis, due, source_json=JSON completo de la orden); lines -> line (description->name, qty->quantity, price); payments -> payment (id->reference, date->date_text, method, amount) | import_wizard.py:53-69 |
| Idempotencia | xmlid `hefesto_taller_data.c<empresa>_<tipo>_<id>` en `ir.model.data` (noupdate); sin `update_existing` las existentes se omiten; con él se reescriben líneas y pagos; snapshot del archivo guardado una vez por checksum y empresa | import_wizard.py:43-51, 61-72 |
| Vistas | list y form de órdenes (pestañas Diagnóstico, Presupuesto con líneas editables, Pagos históricos de solo lectura con aviso 'No son asientos contables ni comprobantes bancarios.', Registro original solo sistema), form del wizard con botón 'Validar / importar'; menú raíz 'Hefesto Taller' > 'Órdenes' e 'Importar respaldo' (solo `base.group_system`) | views/taller.xml:2-9 |
| Permisos (ACL) | `base.group_user`: order R/W/C (sin borrar), line R/W/C/D, payment solo R; `base.group_system`: CRUD en order, payment, snapshot y wizard | security/ir.model.access.csv:2-8 |
| Reglas de registro | 4 `ir.rule` por `company_id in company_ids` (order, line, payment, snapshot) | security/rules.xml:2-5 |
| CSV offline | ver F; usa IDs `hefesto_taller_data.<tipo>_<id>`; sin prefijo de empresa; total bruto `int(sum*1.19+.5)` | prepare_odoo.py:10-19 |
| Qué NO existe | conexión viva a Odoo (XML-RPC/JSON-RPC), cliente Odoo, job de sincronización, host configurado (README.md:59-65); asientos `account.move`, facturas, boletas, conciliación bancaria, movimientos físicos de stock (manifest summary; TRASPASO:71); `sale.order` (TRASPASO:85 dice que no se adivinan IDs); importación de compras, caja, gastos, garantías, tareas, tiempos, auditoría, movimientos y fotos a modelos nativos (solo viajan en `source_json` y snapshot; TRASPASO:70); usuarios/técnicos como `res.users`; no se ha instalado en una instancia Odoo real (README.md:22, TRASPASO:56) |

### H. Datos personales
| campo | entidad | finalidad probable |
|---|---|---|
| name, email, phone, rut, notes | Customer | identificar y contactar al cliente; RUT para documentos |
| customer (nombre en texto libre) | Appointment | agenda de recepciones y entregas |
| name, rut, email, phone, notes | Supplier | contacto comercial (personas naturales posibles) |
| serial (serie o patente), accessories, issue, diagnosis | Order | identificar el bien; la patente es dato vinculable a una persona |
| data, name (nombre del archivo) | OrderPhoto | evidencia de recepción; puede mostrar rostros, patentes o documentos |
| reference de `approve` (en historial: 'quién autorizó y por qué medio') | Order.history | prueba de autorización del cliente |
| text de notas | Order.history | bitácora; puede contener datos libres |
| technician, technicians[] | Order, TimeEntry, Appointment | asignación y productividad del personal |
| actor (correo del usuario autenticado o 'Administrador local') | AuditEntry, StockMovement, CashSession.openedBy | trazabilidad |
| phone, email, address | Settings | datos de contacto del taller (impresos en documentos) |
| owner (id de usuario de la plataforma) | workshops.owner | aislamiento por propietario (infra Sites) |
| token_hash | hefesto_taller_sessions | sesión del administrador (hash, no el token) |
| comment 'RUT origen' y source_json | Odoo | réplica en destino; el propio TRASPASO pide definir permisos y retención (TRASPASO:73) |
Los respaldos JSON y CSV contienen todos estos campos y fotos (A:17 lo advierte). No existe campo de consentimiento, base de licitud, retención ni derecho de supresión; los clientes no se pueden borrar.

### I. Tests que describen comportamiento
| archivo | nombre del test | comportamiento que afirma | aceptación Pest propuesta |
|---|---|---|---|
| tests/workshop.test.mjs:6 | complete service with authorization, cash, tasks and quality | repuesto descuenta stock; 'En reparación' exige autorización; entrega exige tareas, caja abierta para efectivo, pago total y control de calidad; fija `deliveredAt` y `warrantyDays=90`; garantía única abierta | `it('lleva una orden de Recibido a Entregado respetando autorización, caja, tareas y calidad')` con cada rechazo y mensaje |
| tests/workshop.test.mjs:7 | failed mutations do not change source and cancellation restores stock once | acción fallida no altera estado; cancelar restituye stock una vez; segunda cancelación y línea posterior fallan; quedan 2 movimientos | `it('cancelar restituye stock una sola vez y bloquea la orden')` |
| tests/workshop.test.mjs:8 | partial purchases and duplicate receipt rejection | recepción parcial 2 de 5 -> 'Parcial' stock 10; recibir más de lo pendiente falla; completar -> 'Recibida' stock 13; recibir de nuevo falla | `it('recibe compras parcialmente sin superar lo pendiente')` |
| tests/workshop.test.mjs:9 | cash counted difference and noncash expenses excluded | esperado=10000-2000 (gasto en efectivo) = 8000; transferencia no cuenta; contado 7500 -> diferencia -500; gasto en efectivo sin caja falla 'Abre caja' | `it('calcula efectivo esperado y diferencia de arqueo')` |
| tests/workshop.test.mjs:10 | appointments prevent overlapping durations | cita 10:45 de 30 min se superpone con una de 10:30; 11:00 funciona; duración queda 30 | `it('rechaza citas solapadas del mismo técnico')` |
| tests/workshop.test.mjs:11 | transfer retains ids photos and rejects orphan orders | importación v2 conserva el estado idéntico; cliente inexistente falla ('cliente') | `it('importa un respaldo v2 conservando IDs y rechaza órdenes huérfanas')` |
| tests/supabase.test.mjs:8 | Supabase adapter scopes workshop and session queries, and enforces compare-and-swap | inicialización idempotente, `save` con revisión vieja devuelve false, aislamiento por workshop (infra) | `it('rechaza un guardado con revision obsoleta')` (409 al actualizar con revision vieja) |
| tests/supabase.test.mjs:9 | Supabase-backed login and business mutations work through the same server contract | login 200, POST customer con revision 0 crea cliente, GET devuelve revision 1 | `it('crea un cliente vía API y sube la revision')` |
| tests/supabase.test.mjs:10-12 | rechaza claves públicas; solo tablas vigentes; migración y docs consistentes | infra de Supabase; no dominio | no aplica a Laravel (omitir) |
| tests/odoo-modulo.test.mjs:10-12 | manifiesto, cabecera ACL, modelos referenciados existen | estructura estática del addon | no aplica a Laravel (solo si se conserva el addon) |
| tests/odoo-modulo.test.mjs:13 | la preparacion Odoo es offline y con contrato de columnas estable | columnas de `05_ordenes_conciliar.csv` y `06_pagos_conciliar.csv`, `manifest.json` | `it('exporta CSV de conciliación con las columnas contratadas')` |
| tests/odoo-csv.test.mjs:8-23 | sin conexión Odoo; se declara offline; >=4 CSV + JSON completo + manifest; sin imprimir secretos | contrato del conversor | `it('el exportador a Odoo no abre conexiones y genera los CSV')` |
No hay tests de: reglas de V1 aisladas (checklist, fotos, SKU, settings, técnicos, citas exactas), `validateTransfer` más allá del caso huérfano, permisos de la UI, ni del wizard Odoo en ejecución.

### J. Para el IR v1 (borrador)
Hoy todo es un blob JSON; para Laravel se normaliza en tablas. `rls_isolated?` = aislado por taller/inquilino (`workshop_id`). `auditable?` = el dominio ya tiene AuditEntry global para toda acción. Convención propuesta: `soft_deletes?` si hoy no existe borrado y conviene conservar historia.
| entidad (name) | table | soft_deletes? | auditable? | rls_isolated? | fields[name:type] | relations[] | state_machine | business_rules[] |
|---|---|---|---|---|---|---|---|---|
| Workshop | workshops | no | si | n/a (raíz) | id:string, revision:int, demo:bool | hasOne Settings; hasMany todo | - | control optimista por revision (409) |
| Settings | workshop_settings | no | si | si | name:string100, phone:string50, email:string150, address:string200, warranty_days:int | belongsTo Workshop | - | name obligatorio; warranty>=0 |
| Technician | technicians | si (no hay baja hoy) | si | si | name:string100 unique | belongsTo Workshop; hasMany Order | - | nombre único |
| Customer | customers | si | si | si | name:string150, email:string150, phone:string50, rut:string30, notes:text | hasMany Order | - | name obligatorio; sin borrado |
| Order | work_orders | si (cancelled hoy) | si | si | number:string, customer_id:fk, device:string150, type:enum5, status:enum6, technician:string, issue:text, priority:enum2, created:date, due:date, serial:string100, accessories:text, diagnosis:text, approved:bool, delivered_at:datetime, warranty_days:int, cancelled:bool, cancelled_at:datetime, cancel_reason:text, checklist:json(4 claves) | belongsTo Customer; hasMany Line, Payment, Photo, HistoryEntry, Task, TimeEntry, Claim | Recibido>Diagnóstico>Por aprobar>En reparación>Listo>Entregado; cancelada transversal | secuencial; autorización; saldo cero; checklist; tareas hechas; cancelación sin pagos ni aprobación; IVA 19% |
| OrderLine | work_order_lines | no | si | si | order_id:fk, description:string200, qty:int(1..1000), price:decimal, product_id:fk?, cost:decimal? | belongsTo Order, Product | - | congelada tras aprobación; descuenta/restituye stock |
| Payment | order_payments | no | si | si | order_id:fk, amount:decimal, method:string50, date:datetime, cash_session_id:fk? | belongsTo Order, CashSession | - | <= saldo; requiere aprobada; efectivo exige caja abierta |
| OrderPhoto | order_photos | no | no | si | order_id:fk, data:blob/file, name:string100 | belongsTo Order | - | máx 8; jpeg/png/webp; <450000 chars (mover a storage) |
| OrderHistory | order_history | no | si (es bitácora) | si | order_id:fk, date:datetime, text:text | belongsTo Order | - | solo anexar |
| Task | order_tasks | no | si | si | order_id:fk, title:string200, done:bool | belongsTo Order | done false<->true | solo órdenes no entregadas/canceladas |
| TimeEntry | order_time_entries | no | si | si | order_id:fk, date:datetime, minutes:int>=1, description:text, technician:string | belongsTo Order | - | solo órdenes no entregadas/canceladas |
| Product | products | si | si | si | name:string150, sku:string50 unique, stock:int, min:int, price:decimal, cost:decimal? | hasMany Line, PurchaseLine, StockMovement | - | SKU único; stock>=0; bajo mínimo si stock<=min |
| StockMovement | stock_movements | no | no (es libro) | si | product_id:fk, date:datetime, delta:int, balance:int, reason:string, reference:string, actor:string | belongsTo Product | - | generado por todo cambio de stock |
| Appointment | appointments | no | si | si | title:string150, customer_name:string150, date:date, time:time, duration:int(1..480), technician:string | (técnico por nombre) | - | sin solape por técnico y día; dentro del mismo día |
| Supplier | suppliers | si | si | si | name:string150, rut:string30, email:string150, phone:string50, notes:text | hasMany Purchase | - | name obligatorio |
| Purchase | purchases | no | si | si | number:int, supplier_id:fk, status:enum3, created:datetime, reference:string100 | hasMany PurchaseLine, PurchaseReceipt | Pendiente>Parcial>Recibida | recepción <= pendiente; costo = último costo |
| PurchaseLine | purchase_lines | no | si | si | purchase_id:fk, product_id:fk, qty:int>=1, cost:decimal, received:int | belongsTo Purchase, Product | - | received<=qty |
| PurchaseReceipt | purchase_receipts | no | si | si | purchase_id:fk, date:datetime, reference:string100, lines:json | belongsTo Purchase | - | solo anexar |
| Expense | expenses | no | si | si | date:datetime, description:string200, category:string50, amount:decimal>=1, method:string50, cash_session_id:fk?, reference:string100 | belongsTo CashSession | - | efectivo exige caja abierta |
| CashSession | cash_sessions | no | si | si | opened_at:datetime, opened_by:string, opening:decimal, closed_at:datetime?, expected:decimal?, counted:decimal?, difference:decimal?, notes:text | hasMany Payment, Expense | abierta>cerrada | una sola abierta; expected=opening+pagos efectivo-gastos efectivo |
| WarrantyClaim | warranty_claims | no | si | si | order_id:fk, reason:text, created:datetime, status:enum2, resolution:text, closed_at:datetime? | belongsTo Order | Abierta>Cerrada | plazo = delivered_at + warranty_days; una abierta por orden |
| Service | services | si | si | si | name:string150, price:decimal, minutes:int, category:string60 | - | - | name obligatorio |
| AuditEntry | audit_log | no | n/a (es la bitácora) | si | date:datetime, actor:string, action:string, reference:string, detail:string200 | - | - | una fila por acción exitosa; no registra fotos |


---

## 2.6 POS, archivado (hefesto-pos-source)

Fuente medida: `origin/main` de hefesto-pos-source (Hefesto POS 2.1, `package.json` version 0.1.0 en `lib/version.ts:7`). Todos los archivos citados son rutas en origin/main. Los archivos `lib/pos.ts`, `lib/advanced.ts`, `app/page.tsx`, `components/operations.tsx` y `app/api/pos/route.ts` están minificados en pocas líneas largas: se cita línea más nombre de rama (`a.type===...`) o función.

### A. Resumen del dominio

Punto de venta de almacén chileno (CLP, pesos enteros, precios finales sin desglose de IVA) para una sola tienda y una sola caja a la vez. Cubre ventas (efectivo con vuelto, tarjeta, transferencia, fiado y pago combinado), ventas en espera, apertura/cierre de caja con cuadratura, catálogo y stock con conteos físicos, clientes con límite de crédito y abonos, proveedores, órdenes de compra con costo promedio ponderado, pagos a proveedores y devoluciones parciales con prorrateo del descuento. Todo el estado es UN agregado JSON en una fila D1 (`pos_stores`, id `main`) con control optimista de versión e idempotencia por `requestId`. Es una demo privada: sin SII, sin roles, sin usuarios, sin conector Odoo (solo CSV/JSON de exportación).

### B. Entidades y campos

Persistencia hoy: una única tabla SQL `pos_stores(id text PK, version integer NOT NULL, payload text NOT NULL)` (`db/schema.ts:2`, `drizzle/0000_uneven_shiva.sql:1-5`). Todas las entidades de abajo viven DENTRO de `payload` (JSON del tipo `State`, `lib/pos.ts:197`); no existe ninguna otra tabla. Identificadores: UUID v4 generado por `crypto.randomUUID()` (`lib/pos.ts:198`), salvo la semilla (`hefesto_product_N`, `hefesto_customer_1`, `lib/pos.ts:199`). Los "números" correlativos (venta, devolución, compra) son `array.length+1` (sin secuencia atómica).

**pos_stores (fila del agregado)**

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | text PK | si | siempre `'main'` (`app/api/pos/route.ts:4`) |
| version | integer | si | compare-and-swap: `UPDATE ... WHERE id=? AND version=?`, +1 por operación (`route.ts:6`) |
| payload | text (JSON) | si | `State` completo; `INSERT OR IGNORE` de `seed()` al primer GET (`route.ts:4`) |

**Settings (`State.settings`)**

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| name | string | si | no vacío tras trim, máx 100 (`pos.ts:215`); semilla "Almacén Hefesto" |
| currency | string | si | fijo `CLP`; la UI lo muestra deshabilitado (`page.tsx:43`); no editable por acción |

**Product** (`lib/pos.ts:2`; alta/edición `pos.ts:212`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string uuid | si | generado; en edición se conserva |
| name | string | si | trim no vacío, máx 150 |
| sku | string | si | trim, máx 60; único (`p.sku===v.sku`) |
| barcode | string | no | trim, máx 60; único solo si no vacío |
| category | string | no | defecto `'Otros'`, máx 60 (texto libre, no hay tabla de categorías) |
| unit | `'un'`\|`'kg'` | si | cualquier otro valor se fuerza a `'un'` |
| price | int CLP | si | `amount()` entero seguro > 0 |
| cost | int CLP | si | entero >= 0 |
| min | number | si | entero >= 0 (stock mínimo) |
| stock | number | si | al crear = 0; en edición NO se toca (solo por movimientos); 3 decimales |
| active | boolean | si | `v.active!==false`; "archivado" = false, no hay borrado |

**Customer** (`lib/pos.ts:3`; `pos.ts:213`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | string uuid | si | |
| name | string | si | trim no vacío, máx 150 |
| email | string | no | máx 150; sin validación de formato en servidor (el input HTML es type=email) |
| rut | string | no | máx 30; sin validación de dígito verificador ni unicidad |
| limit | int CLP | si | entero >= 0; límite de crédito (fiado) |

El saldo NO se guarda: se deriva (`balance`, `pos.ts:202`).

**Supplier** (`lib/pos.ts:136`; `advanced.ts:15`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| name | string | si | máx 150 |
| rut | string | no | máx 30 |
| email | string | no | máx 150 |
| phone | string | no | máx 40 |
| contact | string | no | máx 150 |

Saldo por pagar derivado (`supplierBalance`, `advanced.ts:6`).

**Sale** (`lib/pos.ts:21-39`; creación `pos.ts:209`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| requestId | string | si | clave de idempotencia de la operación que la creó |
| number | int | si | `sales.length+1`; la UI lo muestra `#00001` (`page.tsx:41`) |
| date | ISO datetime | si | instante del servidor |
| session | uuid (FK CashSession) | si | caja abierta al vender |
| lines | SaleLine[] | si | >= 1 |
| subtotal | int | si | suma de subtotales de línea |
| discount | int | si | descuento global en pesos, 0..subtotal |
| total | int | si | subtotal - discount, > 0 |
| tenders | SaleTender[] | si | desglose de pagos; ventas antiguas pueden no tenerlo (`tenders()` cae a `[{method,total}]`, `advanced.ts:3`) |
| received | int | si | efectivo recibido (solo método cash); en otros = total |
| change | int | si | received - total |
| method | `cash`\|`card`\|`transfer`\|`credit`\|`mixed` | si | |
| customer | uuid\|null | no | obligatorio si method=credit |
| void | boolean | si | anulada |
| voidAt | ISO | no | |
| voidReason | string | no | |

**SaleLine**: product (FK), name (snapshot), qty (number, > 0, <= 99999, 3 decimales), price (snapshot), cost (snapshot, para margen histórico), subtotal = `Math.round(qty*price)`.

**SaleTender**: method (`cash`\|`card`\|`transfer`; `credit` si la venta es fiado, `mixed` nunca), amount (int > 0). Dentro de una venta no se repite el método.

**HeldSale** (venta en espera, `lib/pos.ts:146`; `advanced.ts:19`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| date | ISO | si | |
| name | string | si | trim no vacío, máx 150 |
| lines | {id (producto), qty}[] | si | >= 1, sin duplicados, qty 3 decimales; no reserva stock |
| customer | string | no | `''` si no hay; no se valida contra clientes |
| discount | int | si | `cash()` entero >= 0 (ver hallazgo: `undefined` falla) |

Límite: máximo 50 en espera (`advanced.ts:19`).

**CashSession (caja)** (`lib/pos.ts:58-78`; `pos.ts:206-207`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| opened | ISO | si | |
| opening | int >= 0 | si | fondo inicial |
| adjustments | CashAdjustment[] | si | entradas/salidas manuales |
| closed | ISO | no | presente = cerrada |
| expected | int | no | calculado al cerrar (`expected()`) |
| counted | int >= 0 | no | lo digita el cajero |
| difference | int | no | counted - expected |

Unicidad lógica: solo UNA sesión sin `closed` a la vez.

**CashAdjustment**: id, date, amount (int con signo: negativo = salida), reason (obligatorio, máx 200).

**CustomerPayment (abono)** (`lib/pos.ts:80`; `pos.ts:214`): id, date, customer (FK), amount (int > 0, <= deuda), session (FK, la caja abierta), method (fijo `'cash'`).

**Movement (kardex)** (`lib/pos.ts:41`): id, date, product (FK), qty (con signo, 3 decimales), reason (texto; motivos automáticos "Venta", "Anulación", "Recepción compra #N", "Devolución #N", "Conteo físico: ..."), reference (id de la venta/compra/devolución, o `'manual'`, o `'count'`), previous? y counted? (solo conteo físico).

**Return (devolución)** (`lib/pos.ts:96`; `advanced.ts:21`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| number | int | si | `returns.length+1` |
| date | ISO | si | |
| sale | FK Sale | si | venta no anulada |
| session | FK CashSession | si | caja ABIERTA ahora (no la original) |
| customer | uuid\|null | no | copiado de la venta |
| reason | string | si | trim, máx 150 |
| method | `cash`\|`card`\|`transfer`\|`credit` | si | medio del reembolso |
| disposition | `restock`\|`damaged` | si | defecto `restock` |
| lines | ReturnLine[] | si | >= 1 |
| total | int | si | > 0 |

**ReturnLine**: product, name, qty (<= pendiente de devolver), cost (snapshot de la línea de venta), total (prorrateado con `lineRefund`).

**Supplier PurchaseOrder (Purchase)** (`lib/pos.ts:117`; `advanced.ts:16-17`)

| campo | tipo | obligatorio | notas |
|---|---|---|---|
| id | uuid | si | |
| number | int | si | `purchases.length+1` |
| date | ISO | si | |
| supplier | FK | si | |
| reference | string | si | documento del proveedor; único por proveedor entre no canceladas |
| lines | PurchaseLine[] | si | >= 1; sin duplicados |
| total | int | si | suma de líneas |
| status | `draft`\|`received`\|`cancelled` | si | nace `draft` |
| receivedAt | ISO | no | |

**PurchaseLine**: product, name, qty (3 decimales, > 0), cost (int >= 0), total = `Math.round(qty*cost)`.

**PurchasePayment (SupplierPayment)** (`lib/pos.ts:128`; `advanced.ts:18`): id, date, supplier (FK), amount (int > 0, <= saldo), reference (obligatoria, máx 150), method (fijo `'transfer'`).

**AuditEntry (bitácora)** (`lib/pos.ts:161`): id, date, action (uno de 19 tipos: open, close, cash, sale, void, stock, product, customer, payment, settings, stocktake, supplier, purchase, receivePurchase, cancelPurchase, supplierPayment, hold, removeHold, return), detail (texto). No guarda quién (no hay usuarios; `docs/LIMITES.md:31-32`).

**processed (idempotencia)**: `string[]` de `requestId` ya aplicados, crece sin límite (`pos.ts:204,216`).

Relaciones: Sale 1-N SaleLine; Sale 1-N SaleTender; Sale N-1 CashSession; Sale N-1 Customer (null); Return N-1 Sale; Return N-1 CashSession; CustomerPayment N-1 Customer y N-1 CashSession; Purchase N-1 Supplier; PurchasePayment N-1 Supplier; Movement N-1 Product (reference polimórfica); HeldSale N-1 Product (por línea). No hay FK reales: son ids dentro del JSON.

### C. Estados y transiciones

| estado | transiciones posibles | quién/qué las dispara | archivo:línea |
|---|---|---|---|
| Caja: sin sesión abierta | -> abierta | acción `open` (requiere que no haya otra abierta, fondo >= 0) | `lib/pos.ts:206` |
| Caja: abierta | -> cerrada (`closed` seteado, calcula expected/counted/difference) | acción `close` (requiere sesión abierta, counted >= 0) | `lib/pos.ts:207` |
| Caja: cerrada | ninguna (terminal; los cierres previos no cambian con devoluciones posteriores) | - | `lib/pos.ts:203` (expected filtra por sesión); guía línea 19 |
| Venta: completada (`void=false`) | -> anulada; -> con devolución parcial; -> devuelta | `void` solo en la caja abierta que la creó y sin devoluciones; `return` | `lib/pos.ts:210`, `lib/advanced.ts:21` |
| Venta: devolución parcial / devuelta | derivados, no persistidos: parcial si `netSale<total`, devuelta si `netSale===0`; ya no se puede anular | cálculo `netSale`/`refunded` | `lib/advanced.ts:4-5`; etiqueta UI `app/page.tsx:41` |
| Venta: anulada (`void=true`) | ninguna (terminal); restituye stock con movimiento "Anulación" | - | `lib/pos.ts:210` |
| Fiado (saldo del cliente) | sube con venta `credit`; baja con abono (`payment`) y con devolución de venta crédito; no hay estado explícito (deuda = derivado) | `sale` credit, `payment`, `return` method credit | `lib/pos.ts:202,209,214`; `lib/advanced.ts:21` |
| Compra: `draft` | -> `received` (suma stock, recalcula costo, genera saldo por pagar); -> `cancelled` | `receivePurchase` / `cancelPurchase` (ambas exigen `status==='draft'`, error "La compra ya fue procesada") | `lib/advanced.ts:17` |
| Compra: `received` / `cancelled` | ninguna (terminales; no hay recepción parcial) | - | `lib/advanced.ts:17`; guía línea 21 |
| Venta en espera | creada -> retirada (`removeHold`) o completada (`sale` con `holdId` la elimina) | `hold`, `removeHold`, `sale` | `lib/advanced.ts:19-20`; `lib/pos.ts:209` |
| Devolución | sin máquina de estados; solo `disposition` `restock`/`damaged` al crear; inmutable | `return` | `lib/advanced.ts:21` |
| Producto: activo / archivado | activo <-> archivado editando `active` | acción `product` | `lib/pos.ts:212` |
| Operación pendiente del cliente (sessionStorage) | sin pendiente -> pendiente (antes del POST) -> limpia en éxito o en 400/403/409/413; en error de red/5xx queda pendiente para reintento con el mismo id y versión | `run()` y `reload()` | `app/page.tsx:17,23,24`; `lib/recovery.ts:18` |
| Concurrencia servidor | 409 si `version` difiere o el UPDATE no cambia filas | `POST /api/pos` | `app/api/pos/route.ts:6` |

### D. Acciones del usuario

Todas las acciones del dominio llegan por `POST /api/pos` con `{version, action:{type,requestId,...}}` y se aplican en `act()` sobre copia (`structuredClone`) con rollback implícito si lanza (`lib/pos.ts:204,216`). Mensaje de éxito común: toast "Operación guardada" (`app/page.tsx:24`, se limpia a 3,5 s); el detalle de cada acción va a la bitácora. Mensajes de error = texto literal de `check()`/`requireValue()`, que la UI muestra en un alert (`page.tsx:33`) y en el modal (`page.tsx:45`).

| acción | pantalla/botón | efecto | mensaje de éxito / error literal | archivo:línea |
|---|---|---|---|---|
| open | Caja > "Abrir caja" (modal "Abrir caja") | crea sesión con fondo | éxito: bitácora "Apertura de caja". Error: "Ya hay una caja abierta"; "Importe inválido: utiliza pesos enteros." | `pos.ts:206`; UI `page.tsx:39,50` |
| close | Caja > "Cerrar y cuadrar caja" (modal "Cerrar y cuadrar caja") | calcula esperado, guarda contado y diferencia, cierra | bitácora "Cierre de caja". Error: "Abre una caja primero" | `pos.ts:207`; `page.tsx:51` |
| cash | Caja > "Entrada / salida de efectivo" | agrega ajuste con signo | bitácora "Movimiento de caja". Errores: "Abre una caja primero"; "Indica un motivo"; "Dirección de efectivo inválida" | `pos.ts:208`; `page.tsx:52` |
| sale | Punto de venta > "Cobrar $X" (F4) > "Confirmar venta" | crea venta, descuenta stock, mueve kardex "Venta", retira la espera si `holdId`, muestra comprobante | bitácora "Venta #N". Errores: "Abre la caja antes de vender"; "El carrito está vacío"; "Medio de pago inválido"; "Producto duplicado"; "Producto no disponible"; "Cantidad inválida (máximo 3 decimales)"; "Stock insuficiente: <nombre>"; "El descuento supera el subtotal"; "El total debe ser mayor a cero"; "Cliente inválido"; "Selecciona un cliente para fiar"; "Se excede el límite de crédito"; "Medio combinado inválido"; "Medios de pago duplicados o vacíos"; "Los pagos deben sumar el total exacto"; "Pago insuficiente"; "La venta en espera ya fue completada o retirada" | `pos.ts:209`; `page.tsx:35,55` |
| void | Comprobante > "Anular venta" (solo si caja original abierta y sin devoluciones) | marca anulada, restituye stock, movimiento "Anulación" | bitácora "Anulación #N: <motivo>". Errores: "Venta no disponible"; "Una venta con devoluciones no se puede anular; devuelve el saldo restante"; "Solo se anulan ventas de la caja abierta"; "Indica el motivo"; "El cliente tiene abonos: requiere conciliación manual antes de anular" | `pos.ts:210`; `page.tsx:46,54` |
| stock | Inventario > "Registrar movimiento" | ajuste manual +/- de stock | bitácora "Stock: <nombre>". Errores: "Producto inválido"; "Movimiento inválido o stock negativo"; "Indica un motivo" | `pos.ts:211`; `page.tsx:38,49` |
| stocktake | Inventario > fila > "Registrar conteo" | fija stock al contado; kardex con `previous` y `counted` | bitácora "Conteo físico: <nombre>". Errores: "Producto inválido"; "Conteo inválido"; "Indica la referencia del conteo" | `advanced.ts:14`; `page.tsx:49` |
| product | Productos > "Nuevo producto" / "Editar" | alta o edición (upsert por id); archivar con `active` | bitácora "Producto: <nombre>". Errores: "Nombre y SKU obligatorios"; "SKU o código de barras duplicado"; "Importe inválido: utiliza pesos enteros." | `pos.ts:212`; `page.tsx:37,47` |
| customer | Clientes y fiados > "Nuevo cliente" / "Editar" | upsert | bitácora "Cliente: <nombre>". Errores: "Nombre obligatorio" | `pos.ts:213`; `page.tsx:40,48` |
| payment (abono) | Clientes y fiados > "Abonar" | registra abono en efectivo en la caja abierta | bitácora "Abono en efectivo". Errores: "Abre una caja primero"; "Cliente inválido"; "El abono supera la deuda" | `pos.ts:214`; `page.tsx:40,53` |
| settings | Configuración > "Guardar cambios" | renombra el negocio | bitácora "Configuración actualizada". Error: "Nombre obligatorio" | `pos.ts:215`; `page.tsx:43` |
| supplier | Proveedores > "Nuevo proveedor" / "Editar ficha" | upsert | bitácora "Proveedor: <nombre>". Error: "Nombre obligatorio" | `advanced.ts:15`; `operations.tsx:25,30` |
| purchase | Compras > "Nueva compra" | crea orden en `draft` | bitácora "Orden de compra creada". Errores: "Selecciona un proveedor"; "Referencia del documento obligatoria"; "El documento ya está registrado para este proveedor"; "Añade productos a la compra"; "Producto inválido o duplicado"; "Cantidad inválida (hasta 3 decimales)"; "Importe inválido" | `advanced.ts:16`; `operations.tsx:26,32` |
| receivePurchase | Compras > "Ver detalle" > "Confirmar recepción completa" | suma stock, costo promedio ponderado, status received, kardex "Recepción compra #N" | bitácora "Compra #N recibida". Error: "La compra ya fue procesada" | `advanced.ts:17`; `operations.tsx:29` |
| cancelPurchase | Compras > detalle > "Cancelar orden" | status cancelled | bitácora "Compra #N cancelada". Error: "La compra ya fue procesada" | `advanced.ts:17`; `operations.tsx:29` |
| supplierPayment | Proveedores > "Registrar pago" | registra transferencia externa (no toca caja) | bitácora "Pago externo a proveedor registrado". Errores: "Proveedor inválido"; "El pago debe ser mayor a cero y no superar el saldo"; "Indica la referencia bancaria" | `advanced.ts:18`; `operations.tsx:31` |
| hold | Punto de venta > "Dejar venta en espera" | guarda carrito en servidor, sin reservar stock | bitácora "Venta guardada en espera". Errores: "La venta está vacía"; "Pon un nombre a esta venta"; "Máximo 50 ventas en espera"; "Producto inválido o duplicado" | `advanced.ts:19`; `page.tsx:35,47` |
| removeHold | "En espera" > X (confirm: "¿Eliminar esta venta en espera? No afecta stock ni caja.") | borra la espera | bitácora "Venta en espera retirada". Error: "La venta en espera ya fue retirada" | `advanced.ts:20`; `page.tsx:46` |
| return | Devoluciones > "Nueva devolución" | crea devolución, repone stock o no según destino, reembolso por medio | bitácora "Devolución #N registrada". Errores: "Abre caja para registrar la devolución"; "Venta no disponible"; "Indica el motivo"; "Selecciona cantidades a devolver"; "Selecciona el medio de devolución"; "Línea inválida o duplicada"; "La cantidad supera lo pendiente de devolución"; "La devolución debe tener un valor positivo"; "El reembolso supera lo pagado por ese medio; divide la devolución o usa el medio original"; "El cliente ya abonó parte del crédito: requiere conciliación antes de devolver"; "Destino de devolución inválido" | `advanced.ts:21`; `operations.tsx:27,33` |
| (cualquiera) sin requestId | API | rechazo | "Falta identificador de operación" (requestId string de más de 5 caracteres); "Operación desconocida" | `pos.ts:204,216` |
| Retomar espera | "En espera" > "Retomar" | copia líneas/cliente/descuento al carrito (solo si el carrito está vacío) | sin acción de servidor; precios y stock se validan al cobrar | `page.tsx:46` |
| Reintentar pendiente / Comprobar estado | banner "Operación pendiente de confirmar" | reenvía con mismo id y versión original, o recarga y detecta si ya se procesó | "La operación pendiente ya estaba guardada. No se duplicó." | `page.tsx:23,33` |
| Errores de sesión del navegador | cualquier envío | | "Sin conexión. El borrador se conserva en esta pestaña; reconecta para registrar la operación."; "Hay una operación sin confirmación. Comprueba o reintenta esa operación antes de registrar otra."; "No hay más stock disponible" (agregar al carrito); "No se pudo confirmar la operación" | `page.tsx:24,28` |
| Atajos | teclado | F2 foco en búsqueda; F4 abre cobro (si hay carrito y caja abierta); Esc cierra modal; Enter con 1 resultado agrega producto | | `page.tsx:22,35` |

### E. Reglas de negocio

| regla | detalle con fórmulas/umbrales/constantes | archivo:línea |
|---|---|---|
| Moneda y precios | CLP, pesos enteros. Importe válido = `Number.isSafeInteger` y > 0 (o >= 0 con `zero=true`); error "Importe inválido: utiliza pesos enteros." | `lib/pos.ts:201` (`amount`); guía línea 15 |
| IVA | NO existe. "Los precios son finales; no se desglosan impuestos." Sin SII ni boleta; comprobantes "internos, no tributarios" | `public/GUIA-HEFESTO-ODOO.md:15`; `docs/LIMITES.md:8-9`; `app/page.tsx:35,43,46` |
| Redondeo de línea | `subtotal = Math.round(qty*price)` (ej. 0,125 x 1590 = 198,75 -> 199) | `lib/pos.ts:209`; test `tests/pos.test.mjs:22` |
| Cantidades | > 0, <= 99999, máximo 3 decimales: `Math.abs(q*1000-Math.round(q*1000))<0.00001`; stock se normaliza `Math.round(x*1000)/1000` | `lib/pos.ts:209,211`; `lib/advanced.ts:10` (`quantity`) |
| Idempotencia | `requestId` obligatorio (string, largo > 5). Si ya está en `processed` se devuelve el estado sin cambios; se agrega a `processed` al final. El route lo comprueba ANTES de validar versión | `lib/pos.ts:204,216`; `app/api/pos/route.ts:6` |
| Atomicidad | `act()` trabaja sobre `structuredClone` y solo copia con `Object.assign(original,s)` al terminar sin error | `lib/pos.ts:204,216` |
| Concurrencia | Cuerpo máx 100000 caracteres (413); `Origin` debe coincidir (403 "Origen no permitido"); versión distinta -> 409; UPDATE con `WHERE version=?` sin cambios -> 409; errores de dominio -> 400 | `app/api/pos/route.ts:6` |
| Auth API | `/api/pos` y subrutas exigen `Authorization: Bearer <POS_ADMIN_TOKEN>`; sin token configurado o < 16 caracteres -> 503 "Servicio no configurado"; token ausente/malo -> 401 "Token ausente o inválido"; comparación en tiempo constante (corta si difiere el largo) | `middleware.js:23,59-76` |
| Venta requiere caja | "Abre la caja antes de vender" | `lib/pos.ts:209` |
| Stock negativo | Prohibido en venta (`p.stock>=q`, "Stock insuficiente: <nombre>") y en movimientos manuales (`p.stock+q>=0`) | `lib/pos.ts:209,211` |
| Descuento | Global, en pesos enteros, `0 <= descuento <= subtotal`; total = subtotal - descuento y debe ser > 0 | `lib/pos.ts:209` |
| Medios de pago | `cash`,`card`,`transfer`,`credit`,`mixed`. Efectivo: `received` obligatorio (entero >= 0) y `>= total`; vuelto = received - total. Otros medios: `received=total`, vuelto 0 | `lib/pos.ts:209` |
| Pago combinado (`mixed`) | Solo `cash`/`card`/`transfer` (no fiado), sin repetir método, cada importe > 0, suma EXACTA = total (sin vuelto) | `lib/pos.ts:209` |
| Fiado | Requiere cliente. Condición: `balance(cliente)+total <= limit` ("Se excede el límite de crédito"). Saldo = suma de `netSale` de ventas credit no anuladas - suma de abonos | `lib/pos.ts:202,209` |
| Abonos | Solo efectivo; requiere caja abierta; `0 < monto <= saldo`; ingresa a la caja de la sesión actual | `lib/pos.ts:214` |
| Efectivo esperado | `fondo + efectivo de ventas no anuladas de la sesión (tenders cash) - devoluciones en efectivo de la sesión + abonos de la sesión + ajustes (con signo)`. Tarjeta, transferencia y fiado no entran | `lib/pos.ts:203` (`expected`) |
| Cierre | `expected` se congela al cerrar; `difference = counted - expected` (puede ser negativa) | `lib/pos.ts:207` |
| Neto de venta | `netSale = void ? 0 : total - sum(devoluciones de esa venta)` | `lib/advanced.ts:4-5` |
| Anulación | Solo venta no anulada, de la caja abierta actual, sin devoluciones, con motivo; bloqueada si venta es crédito y el cliente tiene CUALQUIER abono. Repone todas las líneas al stock | `lib/pos.ts:210` |
| Devolución: tope por línea | `qty + ya devuelto <= qty vendida` comparado en milésimas | `lib/advanced.ts:21` |
| Devolución: prorrateo de descuento | `lineRefund`: presupuesto de la línea = `round(acum_despues*total/subtotal) - round(acum_antes*total/subtotal)`; reembolso = `round(presupuesto*qty/qty_línea)`. Incremental = `lineRefund(acum) - lineRefund(previo)`, así devolver todo suma el total exacto | `lib/advanced.ts:7`; test `tests/advanced.test.mjs:26` |
| Devolución: tope por medio | `total <= pagado por ese medio - ya reembolsado por ese medio` (en venta combinada hay que dividir) | `lib/advanced.ts:21` |
| Devolución a fiado | `total <= deuda neta del cliente` (si ya abonó, "requiere conciliación") | `lib/advanced.ts:21` |
| Devolución y stock/margen | `restock` suma stock y kardex "Devolución #N"; `damaged` no repone, kardex con qty 0 y texto "Devolución dañada #N: X unidades no vendibles"; costo histórico se conserva | `lib/advanced.ts:21`; guía línea 17 |
| Devolución usa caja actual | Debe haber caja abierta; los cierres previos no se alteran | `lib/advanced.ts:21`; guía línea 19 |
| Compra: unicidad | `reference` única por proveedor entre compras no canceladas | `lib/advanced.ts:16` |
| Compra: costo promedio ponderado | Al recibir: `nuevo_costo = Math.round((stock*costo + qty*costoLínea)/(stock+qty))`; stock suma qty. Ej. test: 48 a 1050 + 12 a 1550 -> 1150 | `lib/advanced.ts:17`; test `tests/advanced.test.mjs:8` |
| Saldo a proveedor | `sum(total compras received) - sum(pagos al proveedor)`; el pago no mueve caja; `0 < pago <= saldo` | `lib/advanced.ts:6,18` |
| Ventas en espera | Máx 50; no reservan stock; al cobrar se revalidan precios/stock; el cobro con `holdId` la elimina o falla si ya no existe | `lib/advanced.ts:19`; `lib/pos.ts:209` |
| Producto: unicidad | SKU único; código de barras único solo si no vacío; SKU/barcode con trim antes de comparar | `lib/pos.ts:212`; test `tests/recovery.test.mjs:34` |
| Unidad de producto | `un` o `kg`; paso de agregado en UI: 1 (un) o hasta 1 kg limitado por stock (kg) | `lib/pos.ts:212`; `app/page.tsx:28` |
| Stock bajo | `stock <= min` (productos activos) | `app/page.tsx:26,38` |
| Sugerido de reposición | `max(0, min*2 - stock)` en el CSV de reposición | `app/page.tsx:38`; guía línea 6 |
| Conteo físico | `0 <= contado <= 99999`, 3 decimales, referencia obligatoria; delta = contado - stock | `lib/advanced.ts:14` |
| Textos | `text(v,max)` = trim y recorte; motivos de caja/stock a 200 caracteres | `lib/advanced.ts:11`; `lib/pos.ts:208,211` |
| Zona horaria de informes | `America/Santiago`, formato `en-CA` para comparar fechas | `components/operations.tsx:10` |
| CSV seguro | Celdas que empiezan con `= + @ -` se prefijan con `'` (anti inyección de fórmulas); BOM UTF-8 | `app/page.tsx:15` |
| Seed | 12 productos de demostración (categorías Abarrotes, Lácteos, Panadería, Bebidas, Limpieza), 1 cliente de demostración con límite 50000, mínimo 10, SKU `HF-NNN` | `lib/pos.ts:199` |
| Recuperación en pestaña | `sessionStorage` `hefesto-pos:tab-recovery:v1`; formato 1; carrito <= 1000 líneas; pendiente con id >= 6 caracteres | `lib/recovery.ts:2,6-15` |

### F. Reportes y exportaciones propios del dominio

| reporte/exportación | contenido | archivo:línea |
|---|---|---|
| Resumen (dashboard) | KPIs: ventas netas (`netSale` de no anuladas) y nº de operaciones, por cobrar (suma de saldos), valor del inventario (`stock*cost`), stock bajo; actividad reciente (últimas 8 de bitácora); lista de reposición | `app/page.tsx:26,31,36` |
| Informes por período | Filtro Desde/Hasta (Chile), botón Hoy/Todo. KPIs: ventas netas (= ventas - devoluciones), devoluciones, margen bruto (= ventas netas - costo; costo = sum(qty*cost) de líneas vendidas - costo de líneas devueltas NO dañadas), ticket promedio (= bruto/nº ventas) | `components/operations.tsx:17-18,28` |
| Ingresos por medio de pago | Por medio: suma de tenders - devoluciones por ese medio, barra relativa al bruto | `components/operations.tsx:28` |
| Últimos 7 días del período | Ventas menos devoluciones por día | `components/operations.tsx:28` |
| Rendimiento por producto | Vendidos, devueltos, stock actual, "Reponer/Disponible" | `components/operations.tsx:28` |
| CSV `hefesto-reporte-periodo.csv` | sku, producto, vendidos, devueltos, stock_actual, costo_actual, desde, hasta | `components/operations.tsx:28` |
| CSV `hefesto-reposicion.csv` | sku, producto, stock, minimo, sugerido, unidad (productos con stock bajo) | `app/page.tsx:38` |
| CSV `hefesto-ventas.csv` | id, numero, fecha, total, medio, anulada, cliente | `app/page.tsx:41` |
| Tabla de ventas | Estado calculado: Anulada / Devuelta / Devolución parcial / Completada; búsqueda por número | `app/page.tsx:41` |
| Caja | Fondo, efectivo esperado, ventas de la caja; tabla de sesiones | `app/page.tsx:39` |
| Comprobante interno imprimible | Marca, número, líneas, descuento, total, medios, recibido, vuelto, nota de devoluciones; `window.print()`; "Comprobante interno · No tributario" | `app/page.tsx:46` |
| Respaldo JSON v2 | `{format:'hefesto-pos',version:2,exportedAt,state}` (todo el estado; no hay restauración desde la UI) | `app/page.tsx:42` |
| CSV Odoo productos | External ID `hefesto.<id>`, Name, Internal Reference, Barcode, Sales Price, Cost, Active | `app/page.tsx:42` |
| CSV Odoo contactos | External ID, Name, Email, Reference (RUT) | `app/page.tsx:42` |
| CSV corte existencias | id_externo, sku, producto, unidad, cantidad, costo_unitario | `app/page.tsx:42` |
| CSV saldos clientes | id_externo, nombre, referencia, saldo_por_cobrar, moneda | `app/page.tsx:42` |
| CSV saldos proveedores | id_externo, nombre, referencia, email, saldo_por_pagar, moneda | `app/page.tsx:42` |
| CSV cierres de caja | id, apertura, cierre, fondo, esperado, contado, diferencia, estado | `app/page.tsx:42` |
| Respaldo/restauración de base | `scripts/backup.sh` (wrangler d1 export, exit 69 si falta wrangler) y `scripts/restore.sh` (exit 64 sin archivo) | `scripts/backup.sh:13-24`; `tests/backup.test.mjs:28-41` |
| Healthcheck | `GET /api/health` -> `{ok:true,service:'hefesto-pos-source',version,ts}`, `Cache-Control: no-store`, sin tocar la base | `app/api/health/route.ts:10-19` |
| Informe de caja `kpis three` | Fondo inicial, efectivo esperado, ventas de la caja | `app/page.tsx:39` |

### G. Integración con Odoo

No existe integración. Confirmado en `docs/LIMITES.md:13-15` ("No es un módulo de Odoo... no sincroniza ventas... no es bidireccional"), `README.md:34`, `public/GUIA-HEFESTO-ODOO.md:51` ("No hay conector activo en esta entrega") y la pantalla de migración (`app/page.tsx:42`: "No hay conexión directa con Odoo ni sincronización automática").

Lo que sí hay: (1) exportaciones CSV con IDs externos estables `hefesto.<uuid con _>` para productos, contactos, existencias, saldos de clientes y proveedores y cierres de caja (`app/page.tsx:42`); (2) respaldo JSON; (3) guía de migración en 8 pasos (`public/GUIA-HEFESTO-ODOO.md:44-51`) y un mapa conceptual Hefesto -> Odoo (`app/page.tsx:42`). No hay llamadas HTTP a servicios externos desde el dominio; no hay SII, pasarela de pago ni correo. Plataforma: Cloudflare Workers + D1 (Vinext); `app/chatgpt-auth.ts` y `lib/connector*` son andamiaje del host "Sites" (cabeceras `oai-authenticated-user-*`), no dominio POS.

### H. Datos personales

| dato (nombre de campo) | entidad | finalidad probable |
|---|---|---|
| rut | Customer | identificar al cliente que compra a crédito (fiado) |
| email | Customer | contacto del cliente |
| name | Customer | identificación del deudor / comprobante |
| limit, saldo derivado | Customer | historial financiero personal (deuda por fiado) |
| customer (id) | Sale, Return, HeldSale | vincula compras y devoluciones a una persona |
| rut | Supplier | identificación tributaria del proveedor (puede ser persona natural) |
| email, phone, contact | Supplier | contacto comercial |
| name | Supplier | razón social o persona |
| reference | PurchasePayment | referencia bancaria de la transferencia |
| detail | AuditEntry | texto libre con nombres de producto/cliente |
| oai-authenticated-user-email / -full-name / -id (cabeceras) | andamiaje `chatgpt-auth.ts` | identidad del propietario en el host (no del dominio) |

Observaciones: `GET /api/pos` devuelve TODO el estado, incluidos rut/email de clientes (`app/api/pos/route.ts:5`, `middleware.js:4-6`); los datos no se cifran; la guía no menciona Ley 21.719. En Laravel: cifrar rut/email, minimizar, y no exponer el agregado completo.

### I. Tests que describen comportamiento

Los tests de dominio son scripts `assert` (no usan `test()`); los de middleware usan `node:test`.

| archivo | nombre del test | comportamiento que afirma | aceptación Pest propuesta |
|---|---|---|---|
| tests/pos.test.mjs:4 | (venta sin caja) | vender sin caja lanza /Abre la caja/ | `it('rechaza vender sin caja abierta')` |
| tests/pos.test.mjs:6 | (venta efectivo con descuento) | 2 x 1590 - 180 = 3000, vuelto 1000 con 4000, stock 48 -> 46, efectivo esperado 13000 | `it('calcula total, vuelto, stock y efectivo esperado')` |
| tests/pos.test.mjs:7 | (idempotencia) | repetir mismo requestId no duplica venta ni stock | `it('ignora un requestId repetido')` |
| tests/pos.test.mjs:8-10 | (validaciones de venta) | /Stock insuficiente/, /Pago insuficiente/, /descuento/ | `it('valida stock, pago y descuento')` con dataset |
| tests/pos.test.mjs:11 | (anulación) | anular restituye stock a 48 y caja a 10000 | `it('anular restituye stock y efectivo')` |
| tests/pos.test.mjs:12-15 | (fiado y abonos) | fiado sube saldo a 1590 sin tocar efectivo; abono 500 -> saldo 1090 y efectivo 10500; abono 2000 falla /supera la deuda/; anular fiado con abonos falla /abonos/ | `it('maneja fiado, abono y bloqueo de anulación con abonos')` |
| tests/pos.test.mjs:16-17 | (movimiento y cierre) | salida de 1000 deja esperado 9500; cierre contado 9400 -> diferencia -100 | `it('cuadra la caja con diferencia negativa')` |
| tests/pos.test.mjs:19 | (anular en caja ajena) | /caja abierta/ al anular venta de otra sesión | `it('solo anula ventas de la caja abierta')` |
| tests/pos.test.mjs:20-22 | (stock manual y redondeo) | entrada 5.25; salida mayor falla /stock negativo/; 0.125 x 1590 = 199 | `it('redondea la línea al peso y bloquea stock negativo')` |
| tests/advanced.test.mjs:7-8 | (compra y recepción) | borrador no cambia stock ni saldo; recibir -> stock 60, costo promedio 1150, saldo 18600 | `it('recibe la compra con costo promedio ponderado')` |
| tests/advanced.test.mjs:9-10 | (recepción única, documento duplicado) | recibir dos veces falla /procesada/; mismo documento falla /ya está registrado/ | `it('impide doble recepción y documento duplicado')` |
| tests/advanced.test.mjs:11-12 | (pago a proveedor) | pago 8600 -> saldo 10000; pago 11000 falla /saldo/ | `it('limita el pago al saldo del proveedor')` |
| tests/advanced.test.mjs:14-16 | (espera y pago combinado) | hold no cambia stock; venta mixed efectivo 1000 + tarjeta 2000, retira la espera, esperado 21000; reusar holdId falla /ya fue completada/ | `it('completa una venta en espera con pago combinado')` |
| tests/advanced.test.mjs:17-21 | (devoluciones por medio) | efectivo > pagado falla /supera lo pagado/; devolver 1 por tarjeta = 1500, neto 1500, stock 59, efectivo intacto; anular con devolución falla /devoluciones/; 0,5 por efectivo = 750; exceso falla /cantidad supera/ | `it('limita la devolución por medio y cantidad')` |
| tests/advanced.test.mjs:22-23 | (devolución a fiado) | con abono previo, devolver todo falla /conciliación/; parcial 0,1 deja saldo 431 | `it('bloquea devolución a crédito que dejaría saldo negativo')` |
| tests/advanced.test.mjs:24-25 | (sesiones) | cierre diferencia 0; devolución en caja nueva no cambia el cierre anterior ni suma a esperado previo | `it('las devoluciones posteriores no alteran cierres anteriores')` |
| tests/advanced.test.mjs:26 | (prorrateo) | subtotal 30 total 23: devolver todas las líneas suma 23 | `it('el prorrateo del descuento suma el total exacto')` |
| tests/advanced.test.mjs:28 | (conteo físico) | contado 40.125 fija stock, movimiento con delta y `previous`; contado -1 falla /Conteo inválido/ | `it('registra conteo físico con rastro del saldo anterior')` |
| tests/recovery.test.mjs:7-17 | (reintento persistido) | serializar/parsear recuperación; reaplicar la misma acción con el mismo id no duplica venta ni movimiento | `it('un reintento con el mismo requestId no duplica')` |
| tests/recovery.test.mjs:18-19 | (anulación fraccionaria) | 0.3 vendido y anulado deja stock 48 sin error de coma flotante | `it('anular una venta fraccionaria restituye el stock exacto')` |
| tests/recovery.test.mjs:21-28 | (devolución dañada) | dañada: stock 46, esperado baja 1590, movimiento qty 0; reponer: stock 47 | `it('devolución dañada no repone stock y la repuesta sí')` |
| tests/recovery.test.mjs:29-33 | (rechazo atómico) | cierre con -1 y dirección inválida lanzan y no mutan el estado | `it('una acción rechazada no deja cambios parciales')` |
| tests/recovery.test.mjs:34 | (SKU normalizado) | SKU con espacios coincide con duplicado /duplicado/ | `it('detecta SKU duplicado tras normalizar')` |
| tests/recovery.test.mjs:35-37 | (recuperación inválida) | `parseRecovery(null)` es null; JSON malo y versión negativa lanzan | (solo cliente; no aplica en Laravel) |
| tests/middleware.test.mjs:13 | config matcher | matcher `/api/pos` y `/api/pos/:path*` | `it('protege /api/pos y subrutas')` |
| tests/middleware.test.mjs:17 | otras rutas | rutas fuera de /api/pos pasan | `it('no protege rutas ajenas')` |
| tests/middleware.test.mjs:30-55 | 401 | sin cabecera, token malo, esquema Basic/Token/Bearer vacío -> 401 | `it('responde 401 sin token válido')` |
| tests/middleware.test.mjs:74-88 | 503 fail-closed | sin POS_ADMIN_TOKEN o con < 16 caracteres -> 503 | `it('responde 503 si el token no está configurado')` |
| tests/middleware.test.mjs:101-113 | token correcto | pasa con token y en subruta; mismo largo pero distinto rechaza | `it('acepta el token correcto')` |
| tests/middleware.test.mjs:127 | .env.example | documenta `POS_ADMIN_TOKEN` | no aplica en Laravel |
| tests/backup.test.mjs:10-41 | scripts | backup/restore existen, ejecutables; sin wrangler salen con error nombrando la herramienta; restore sin archivo sale 64 | `it('el respaldo falla con mensaje claro sin credenciales')` (operativo) |
| tests/limites.test.mjs:7-29 | límites | `docs/LIMITES.md` existe, menciona límites y backup/restore y código 69; README lo enlaza | no aplica (documentación) |
| tests/health.test.mjs:10-40 | health | 200, `no-store`, `ok:true`, `service:'hefesto-pos-source'`, version no vacía y igual a package.json, `ts` string, CSP con directivas | `it('GET /up responde ok sin tocar la base')` |

### J. Para el IR v1 (borrador)

Convención: todas las entidades son tenant-less hoy (una sola tienda, `id='main'`); `rls_isolated` propuesto = si (por tienda/tenant) si el Laravel final es multi-tienda; hoy "no existe". `auditable` = si porque todo cambio escribe bitácora. Dinero en CLP como `integer` sin decimales; cantidades `decimal(12,3)`.

| name | table | soft_deletes? | auditable? | rls_isolated? | fields[name:type] | relations[] | state_machine | business_rules[] |
|---|---|---|---|---|---|---|---|---|
| Product | products | no (archivado con `active`) | si | propuesto si | name:string150, sku:string60 unique, barcode:string60 null unique, category:string60, unit:enum(un,kg), price:int, cost:int, min:decimal, stock:decimal(12,3), active:bool | hasMany SaleLine, PurchaseLine, Movement | activo <-> archivado | SKU y barcode únicos; stock solo por movimientos; precio > 0 |
| Customer | customers | no | si | propuesto si | name:string150, email:string150 null, rut:string30 null (cifrar), limit:int | hasMany Sale, CustomerPayment | - | límite de crédito >= 0; saldo derivado |
| Supplier | suppliers | no | si | propuesto si | name, rut null, email null, phone null, contact null | hasMany Purchase, SupplierPayment | - | saldo = recibidas - pagos |
| Sale | sales | no (anulación lógica `void`) | si | propuesto si | number:int unique, request_id:string unique, date:datetime, cash_session_id, subtotal:int, discount:int, total:int, received:int, change:int, method:enum(cash,card,transfer,credit,mixed), customer_id null, void:bool, void_at null, void_reason null | belongsTo CashSession, Customer; hasMany SaleLine, SaleTender, Return | completada -> parcial/devuelta (derivado); completada -> anulada (terminal) | idempotencia; total > 0; fiado <= límite; pagos suman total; anular solo en caja abierta original y sin devoluciones |
| SaleLine | sale_lines | no | no | hereda | sale_id, product_id, name, qty:decimal(12,3), price:int, cost:int, subtotal:int | belongsTo Sale, Product | - | subtotal = round(qty*price); stock suficiente |
| SaleTender | sale_tenders | no | no | hereda | sale_id, method:enum(cash,card,transfer,credit), amount:int | belongsTo Sale | - | sin métodos repetidos; suma = total |
| HeldSale | held_sales | no (se borra) | si | propuesto si | name:string150, customer_id null, discount:int, date:datetime; líneas product_id+qty | hasMany líneas | creada -> retirada o completada | máx 50; sin reserva de stock; revalidar al cobrar |
| CashSession | cash_sessions | no | si | propuesto si | opened:datetime, closed:datetime null, opening:int, expected:int null, counted:int null, difference:int null | hasMany CashAdjustment, Sale, CustomerPayment, Return | cerrada(inexistente) -> abierta -> cerrada | una sola abierta; esperado = fondo + efectivo ventas - reembolsos efectivo + abonos + ajustes |
| CashAdjustment | cash_adjustments | no | si | hereda | cash_session_id, date, amount:int con signo, reason:string200 | belongsTo CashSession | - | motivo obligatorio |
| CustomerPayment | customer_payments | no | si | propuesto si | customer_id, cash_session_id, date, amount:int, method:enum(cash) | belongsTo Customer, CashSession | - | 0 < monto <= deuda; requiere caja abierta |
| Movement | stock_movements | no | no (es el kardex) | propuesto si | product_id, date, qty:decimal(12,3) con signo, reason:string, reference:string, previous:decimal null, counted:decimal null | belongsTo Product | - | todo cambio de stock genera movimiento |
| Return | returns | no | si | propuesto si | number:int, sale_id, cash_session_id, customer_id null, date, reason:string150, method:enum(cash,card,transfer,credit), disposition:enum(restock,damaged), total:int | belongsTo Sale, CashSession; hasMany ReturnLine | sin estados | tope por línea, por medio y por deuda; prorrateo de descuento; requiere caja abierta |
| ReturnLine | return_lines | no | no | hereda | return_id, product_id, name, qty:decimal(12,3), cost:int, total:int | belongsTo Return | - | total por `lineRefund` |
| Purchase | purchases | no | si | propuesto si | number:int, date, supplier_id, reference:string150, total:int, status:enum(draft,received,cancelled), received_at null | belongsTo Supplier; hasMany PurchaseLine | draft -> received / cancelled (terminales) | referencia única por proveedor si no cancelada; costo promedio ponderado al recibir |
| PurchaseLine | purchase_lines | no | no | hereda | purchase_id, product_id, name, qty:decimal(12,3), cost:int, total:int | belongsTo Purchase, Product | - | total = round(qty*cost) |
| SupplierPayment | supplier_payments | no | si | propuesto si | supplier_id, date, amount:int, reference:string150, method:enum(transfer) | belongsTo Supplier | - | 0 < monto <= saldo; no mueve caja |
| AuditEntry | audit_log (usar spatie/activitylog o equivalente) | no | n/a (es la bitácora) | propuesto si | date, action:enum(19 tipos), detail:text; falta `user_id` (hoy no existe) | - | - | un asiento por operación |
| Setting | settings | no | si | propuesto si | name:string100, currency:string(CLP) | - | - | nombre no vacío |
| ProcessedRequest | processed_requests | no | no | propuesto si | request_id:string unique | - | - | reemplaza el arreglo `processed`; en Laravel preferible columna `request_id` única por operación |

Reglas transversales para el IR: (1) idempotencia por `request_id` en toda mutación; (2) lock optimista -> en Laravel bastan transacciones con `lockForUpdate` sobre caja/producto, la versión global ya no se necesita; (3) token Bearer único -> reemplazar por usuarios, roles y Policies (hoy no existen, `docs/LIMITES.md:10-12`); (4) numeración correlativa por tienda con secuencia atómica; (5) pendientes declarados por el propio repo: SII, roles, multi-caja, recepción parcial de compras, conciliación bancaria, offline.

Hallazgos adicionales a tener presentes (con evidencia):
- La UI no envía `Authorization`: `fetch('/api/pos')` (`app/page.tsx:23`) y el POST (`app/page.tsx:24`) no llevan cabecera Bearer, pero `middleware.js:23` exige el token en esas rutas. Tal como está, la interfaz no podría hablar con la API protegida (solo un proxy que inyecte el token lo resolvería).
- `hold` sin `discount` falla: `cash(undefined)` -> `Number(undefined)=NaN` -> "Importe inválido" (`advanced.ts:9,19`); la UI siempre manda un número, una API directa no.
- `hold` no valida que `customer` exista (`advanced.ts:19`), a diferencia de `sale` (`pos.ts:209`).
- Anular una venta a crédito se bloquea si el cliente tiene CUALQUIER abono, aunque sea de otra venta (`pos.ts:210`).
- Los números correlativos usan `length+1` y `processed` crece sin tope (`pos.ts:204,209`); a alto volumen el JSON único se degrada (`docs/LIMITES.md:21-26`).
- No hay validación de RUT ni de formato de email en servidor (`pos.ts:213`).
- Producto `unit` distinto de `kg` se convierte silenciosamente en `un` (`pos.ts:212`).
- El cobro en efectivo exige `received >= total`; en tarjeta/transferencia/fiado `received` se ignora y se fija igual al total (`pos.ts:209`).
- `expected()` solo resta devoluciones en efectivo; las de tarjeta/transferencia no afectan la caja y las de crédito reducen deuda (`pos.ts:203`).


---

## 3. Datos personales por app (solo nombres de campo; detalle y finalidad en la subsección H de cada app)

| App | Campos con datos personales | Observaciones comunes |
|---|---|---|
| Arriendos | Customer.name, contact, rut, email, phone, address, notes; Delivery.receiver, ReturnRecord.receiver; Payment.reference; History.actor, Audit.actor, recordedBy; texto libre (condition, notes, Charge.reason) | sin base de licitud, retención ni supresión; no hay borrado de Customer |
| Cotizaciones | Customer.name, contact, rut, email, phone, address, notes; acceptance.receiver, acceptance.reference; sentReference; payments.reference; history.text/actor; audit.actor; tasks.title/notes | idem |
| Reservas | Customer.name, phone, email, notes; Booking.notes, reason; Payment.reference; Professional.name, specialty; Settings.name, address, phone, email; History.text; audit.actor | idem; no hay edición ni borrado de cliente |
| Soporte | Customer.contact, email, phone, notes; Agent.name, specialty, email, phone; Ticket.title, description, resolution, verification; Message.body; TimeEntry.description; audit.actor | texto libre de tickets puede contener cualquier dato |
| Taller | Customer.name, email, phone, rut, notes; Appointment.customer (nombre en texto libre, sin FK); Order.serial (serie/patente), accessories, issue, diagnosis; OrderPhoto.data, name; Order.approve.reference; Technician.name, rut, email, phone; Supplier.name, rut, email, phone; Settings.phone, email, address; owner; audit.actor | las fotos (`data`) son binario embebido en el JSON; el audit guarda el nombre de archivo |
| POS | Customer.rut, email, name, limit, saldo; Supplier.rut, email, phone, contact; Sale.customer; reference; detail; cabeceras `oai-authenticated-user-*` | crédito (fiado) liga deuda a persona identificable |

Transversal: `Session.token_hash`/`ADMIN_PASSWORD` son credenciales, no datos de titulares. Ninguna app cifra campos (el scaffold exige `EncryptedSeguro` para sensibles) ni valida el RUT en servidor (arriendos lo confirma; el resto no lo valida o solo lo guarda). El respaldo JSON y los CSV de Odoo exportan todo en claro. Ley 21.719: en Laravel cada entidad persona debe implementar `TitularDeDatos` y entrar al `BuscadorDePersonas` (ver 5.3).

## 4. Tests existentes convertibles en Pest de aceptación

Conteo de tests de dominio descritos con aceptación Pest propuesta (tabla completa en la subsección I de cada app):

| App | Archivos de test de dominio | Tests descritos | Qué cubren |
|---|---|---|---|
| Arriendos | `tests/domain.test.mjs`, `tests/odoo-csv.test.mjs` | 11 | ver subsección I de arriendos (no cubren reprogramar, notas, settings ni edición, según el análisis) |
| Cotizaciones | `tests/domain.test.mjs`, `tests/odoo-csv.test.mjs` | 13 | ver subsección I de cotizaciones |
| Reservas | `tests/domain.test.mjs`, `tests/zona-horaria.test.mjs`, `tests/odoo-csv.test.mjs` | 19 | ver subsección I de reservas (incluye zona horaria Santiago) |
| Soporte | `tests/domain.test.mjs`, `tests/sla-bolsa.test.mjs`, `tests/odoo-csv.test.mjs` | 22 | ver subsección I de soporte (incluye SLA y bolsa de horas) |
| Taller | `tests/workshop.test.mjs`, `tests/supabase.test.mjs`, `tests/odoo-modulo.test.mjs`, `tests/odoo-csv.test.mjs` | 13 | ver subsección I de taller (incluye módulo Odoo) |
| POS | `tests/pos.test.mjs`, `advanced`, `recovery`, `middleware`, `backup`, `limites`, `health` | 34 | ver subsección I del POS (incluye middleware Bearer) |

Regla de conversión: cada test `node --test` pasa a un test Pest de la misma intención que llama a la acción del dominio (servicio/Action Laravel) con `RefreshDatabase`; los de infraestructura (CI, catálogo, imagen, despliegue, scripts, contraste, respaldo) NO se convierten (ver 1.7). Los tests que hoy verifican `prepare_odoo.py` se convierten en pruebas del exportador CSV. Los huecos que cada agente anotó (p. ej. reprogramar en arriendos, edición de clientes) deben escribirse como tests nuevos solo si César decide implementar esa función.

## 5. Propuesta: núcleo común frente a módulo de vertical

### 5.1 Qué va en el núcleo (se genera una vez desde el scaffold)

| Pieza | Fuente en las apps | Aporte del scaffold |
|---|---|---|
| Acceso con usuarios, roles, MFA | contraseña única hoy (`portable/server.mjs:14-39`) | Filament + Shield + MFA del árbol base |
| Auditoría (`audit[]`) | `lib/domain.ts:32` en todas | `auditable: true` en el IR para cada entidad |
| Historial por registro (`history[]`) | reservas, arriendos, cotizaciones, soporte, taller | tabla hija de eventos por entidad (patrón repetido) |
| Clientes (name, contact, rut, email, phone, address, notes) | las 5 supabase-odoo y POS (con menos campos) | un solo modelo `Persona`/Cliente que implementa `TitularDeDatos` y alimenta `BuscadorDePersonas` |
| Pagos manuales y reembolsos (método, referencia, monto, saldo) | arriendos, cotizaciones, reservas, taller, POS | modelo `Pago` polimórfico (pagable) |
| Configuración del negocio (nombre, dirección, teléfono, correo, moneda CLP) | `settings` en todas | tabla `ajustes` por instancia |
| Bloqueo optimista | `revision` | `updated_at` / columna `revision` por registro |
| Exportaciones | JSON de respaldo, auditoría, imprimir, CSV Odoo | un exportador común (CSV con IDs externos `hefesto_<entidad>_<id>`) y vista imprimible |
| Zona horaria y dinero | America/Santiago, CLP entero | configuración de la app; `money` como entero |
| Privacidad | ausente | módulo ARCOP del scaffold |

### 5.2 Qué es módulo de vertical (un `IR v1` por app)

| App | Entidades propias (IR) | Máquina de estados propia | Reglas clave (ver E de cada app) |
|---|---|---|---|
| Arriendos | Asset, Rental, Charge, Delivery, ReturnRecord | ver subsección C de arriendos | ver subsección E de arriendos (la UI declara que la garantía no es ingreso) |
| Cotizaciones | Product, Quote, QuoteLine, Task | ver subsección C de cotizaciones | ver subsección E de cotizaciones |
| Reservas | Service, Professional, Booking, Block, WaitlistRequest | Pendiente > Confirmada > En atención > Completada; Cancelada / No asistió | disponibilidad con margen, abono mínimo para confirmar, saldo para completar |
| Soporte | SlaPolicy, Agent, Contract, Ticket, TicketMessage, TimeEntry, Article | ver subsección C de soporte | ver subsección E de soporte |
| Taller | Technician, Order, OrderLine, OrderPhoto, Product, StockMovement, Appointment, Supplier, Purchase(+Line/Receipt), Expense, CashSession, WarrantyClaim, Service, Task, TimeEntry | ver subsección C de taller | stock, caja, garantías (portar `workshop.ts` y `workshop-v1.ts` como una sola máquina) |
| POS | Product, Sale(+Line/Tender), HeldSale, CashSession, CashAdjustment, CustomerPayment, Movement, Return(+Line), Purchase, SupplierPayment, ProcessedRequest | venta, caja, fiado | efectivo exige recibido >= total; esperado de caja; idempotencia |

### 5.3 Orden de trabajo sugerido

1. Generar con `./scaffold new ... --shared=hefesto` una sola base y definir los roles (administrador, operador/técnico, solo lectura), que hoy no existen.
2. Modelar el núcleo 5.1 una vez (cliente, pago, ajustes, historial, exportadores) como módulo reutilizable; el IR v1 de cada vertical solo referencia esas entidades.
3. Empezar por **reservas** (la más acotada, 19 tests) y **soporte** (22 tests, SLA) para validar el patrón; arriendos y cotizaciones comparten forma con reservas (cliente + documento + pagos); taller es el módulo grande (23 entidades) y POS el segundo más grande (20), este último archivado y con defectos (la UI no envía el Bearer que exige `middleware.js`; `hold` sin `discount` falla).
4. Escribir cada IR con las tablas J de cada app como borrador, y fijar `multi_tenant_key` pensando que hoy una instancia es un negocio (`WORKSHOP_ID`).

### 5.4 Riesgos y decisiones abiertas para César

- `scaffold import --desde-ir` no se ejecutó: no se sabe si el IR producido pasa `module verify` sin retoques (`scaffold-generar.md`, no verificado).
- Existen módulos precompilados en `presets/modulos/` (cotizaciones, soporte, pos, caja, comun); conviene compararlos con este catálogo antes de escribir IR nuevos para no duplicar.
- Las cinco apps supabase-odoo citan un módulo `odoo/` que no existe en origin/main (solo taller lo tiene); la integración real con Odoo es un trabajo nuevo, no un port.
- Defectos funcionales detectados al leer (decidir si se replican o se corrigen): bloqueo de reservas sin validar jornada ni día laboral; fechas de pago de reservas en UTC y no Santiago; soporte reabre contra plazo original y nunca recalcula; cotizaciones: Configuración dice actualizar borradores pero no lo hace; arriendos: `rut` y `email` sin validar en servidor; en todas no hay baja de clientes.
- Taller guarda fotos como binario dentro del JSON: en Laravel deben ir a almacenamiento de archivos.
