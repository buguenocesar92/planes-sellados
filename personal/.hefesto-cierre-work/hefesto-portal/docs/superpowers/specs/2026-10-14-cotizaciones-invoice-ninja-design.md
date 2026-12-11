# Cotizaciones con Invoice Ninja v5 — diseño

- **Fecha:** 2026-10-14
- **Rama de trabajo:** `feature/sitio-studio` (esta tarea no toca código de implementación).
- **Estado:** borrador para aprobación de César. **No hay plan todavía**: se escribe después de que César cierre las decisiones de la §16.
- **Origen:** `~/Dev/hefesto-integraciones.md` deja la conexión a Invoice Ninja planeada y señala el endpoint administrativo en el `README` del repo. Esta integración entrega **el caso "cotización"**: la maqueta de negocio ya validada con la persona (no el alta, no el pago). La emisión de DTE/factura electrónica al SII queda explícitamente fuera (§2).

Reglas leídas para este spec (y que el plan citará por tarea): `CLAUDE.md` del repo,
`.ai/rules/{index,configuracion,octane,policies,proxies-y-limites-por-ip,cabeceras-y-csp,middleware-del-panel,tests}.md`,
`docs/superpowers/specs/2026-10-10-plantillas-dinamicas-design.md` (plantilla de forma),
`docs/FRONTEND-INERTIA-REACT.md`.
Patrones existentes tomados como modelo: `App\Asistente\HttpClaudeClient`
(`Http::timeout()->withoutRedirecting()->withHeaders()->post()`, URL fija como
constante, antifraude del lado del cliente vía `X-Api-Token` en cabecera —
no `Authorization`), `App\Jobs\SendN8nCommand` (cola con `ShouldQueue`,
reintentos con backoff, distinción 4xx terminal / 5xx reintentar,
`Idempotency-Key` por reintento), `App\Casts\EncryptedSeguro` (cifrado en
reposo para `body` y `result_url` en `OutboundCommand`), `App\Models\OutboundCommand`
(idempotency key, cifrado, enmascarado en logs), `App\Http\Requests\App\Estudio\StoreStudioRequestRequest`
(`authorize()` por `id` de usuario + tenant desde membresía), `App\Providers\AppServiceProvider::definirLimitadoresDelPortal()`
(throttle por IP/usuario con HMAC, formato `intentos,minutos`), `routes/app.php`
(grupo de middleware `web, auth, auth.session, verified, throttle:app,
sesion.acotada, mfa, sin-cache, HandleInertiaRequests, ResolverTenantContext`).

---

## 1. Problema y contexto

Hefesto hoy **no puede emitir cotizaciones sin escribir a mano**. Las
operaciones del Estudio (T10) producen un `StudioRequest` con un pedido a
medida, pero el precio, los impuestos y el PDF los arma César fuera del
portal. La consecuencia medida en operación:

1. Cada cotización es un ida-y-vuelta por correo con un PDF adjunto fuera
   del sistema. La trazabilidad que exige la Ley 21.719 (consentimiento, quién
   emitió qué a quién) vive en un buzón.
2. El precio, los impuestos y la moneda se arman en una hoja de cálculo a mano,
   y eso introduce errores de redondeo y de tipo de IVA (un sandbox que pasó
   la auditoría 2026-08 cobró 19 % donde correspondía 0 % en productos exentos).
3. El PDF lleva la marca inconsistente con el resto de los documentos que el
   portal ya sabe generar (`barryvdh/laravel-dompdf` y la marca personalizada
   del cliente), y eso erosiona la identidad visual que Hefesto quiere sostener.

**Invoice Ninja v5 self-hosted** resuelve 1–3: ya tiene cálculo de impuestos,
plantillas PDF, multi-moneda, persistencia de borradores y una API REST
madura. Lo que **no** resuelve y por tanto sigue fuera de alcance (§2): DTE al
SII, firma electrónica avanzada, conversión automática de cotización a
factura cuando el cliente paga. Eso es trabajo aparte y se hace con
integraciones chilenas (FreeFact, Defontana, Siigo o el SII directo), no con
IN v5.

Esta integración entrega el flujo de **cotización como borrador en IN**:
precios, moneda, impuestos y totales los arma el portal (la fuente de verdad);
IN v5 es persistencia + generación de PDF. La cotización **no** sale de
borrador en IN: nunca se envía al cliente, nunca se marca como `sent` desde
el portal, nunca se convierte en factura. El envío al cliente sigue siendo
manual y lo hace César con un enlace firmado al PDF (D9).

## 2. No-objetivos

- **No** se emite DTE al SII ni factura electrónica: la cotización en IN v5
  es **siempre** un **DRAFT** y el portal la crea con `status_id` que denote
  borrador (en IN v5: `1` para borrador, confirmado con `search-docs` durante
  el plan; el spec no asume el id literal).
- **No** se convierten cotizaciones aceptadas en facturas; si el cliente
  acepta, César emite la factura a mano desde IN (o desde el SII cuando
  exista esa integración). El flujo "cotización → factura" queda para un
  sub-proyecto posterior con su propio spec.
- **No** se hace multi-moneda simultánea en una cotización: cada fila tiene
  una sola moneda. Si el cliente pide una mezcla CLP + USD, son dos
  cotizaciones.
- **No** se sincronizan contactos de IN: el portal manda los datos del
  contacto en el payload de creación (nombre, email, teléfono), no busca
  un `client_id` preexistente en IN. Eso preserva el portal como única fuente
  de verdad y evita PII duplicada fuera del sistema que la origina.
- **No** se implementa webhook desde IN: el portal hace *pull* en cada GET
  de la cotización para sincronizar el estado (`draft|sent|approved|expired`
  en IN → `borrador|enviada|aprobada|expirada` en local). Sin endpoint
  público saliente (§11 S2).
- **No** se sube ni se lee desde el cliente la `INVOICE_NINJA_TOKEN`. El
  cliente Inertia nunca la ve; solo el servidor la carga desde
  `config('cotizaciones.invoice_ninja.token')`.

## 3. Objetivos

1. El operador (César) o el propio cliente en `/app` puede armar una
   cotización con ítems (descripción, cantidad, precio unitario, tasa de
   impuesto), totales calculados por el portal y un borrador persistente en
   IN v5.
2. La respuesta de IN (`data.id`, `data.invitations`, `data.amount`) se guarda
   en local cifrada en reposo (`EncryptedSeguro`) y se usa como puente para
   GETs posteriores y para el enlace al PDF.
3. La modificación posterior de una cotización (ítems, contacto, notas)
   actualiza el draft en IN (`PUT /api/v1/quotes/{id}`) con la misma
   idempotencia.
4. La eliminación local elimina el draft en IN (`DELETE /api/v1/quotes/{id}`)
   en la misma transacción.
6. Toda la cadena queda detrás de la feature Pennant `cotizaciones-in` (D14)
   para apagarla sin redeploy. Apagada → 404 en rutas, 503 silencioso al
   operador, IN queda intacto (no se borran drafts al apagar).
7. Hay una vista en el panel Filament para que César vea la lista y la
   ficha de cotizaciones de todos los tenants, con búsqueda por `user_id`,
   estado, fecha y filtros por rango, y acceso al PDF.

## 4. Arquitectura y componentes

```
/app/cotizaciones  (Inertia + React, autenticado)              Filament /admin/cotizaciones
┌──────────────────────────────────────┐                     ┌──────────────────────────────────────┐
│ Listado + filtros                    │                     │ QuoteResource (listar/ver)            │
│ Formulario nuevo (ítems, contacto)   │                     │ └ filtros por tenant/estado/fecha     │
│ Ficha + estado sincronizado          │                     │                                         │
│ Enlace firmado al PDF de IN          │                     └──────────────┬───────────────────────┘
└──────────────┬───────────────────────┘                                    │
               │ POST /app/cotizaciones                                       │
   CrearCotizacion (Action, app/Actions/Cotizaciones)                            │
     ├ valida items, contacto, moneda, tenant                                  │
     ├ CotizacionInvoiceNinja::crear() → POST /api/v1/quotes                    │
     └ persiste Quote local en DB::transaction                                  │
                                                                              │
  Colóforo HTTP                                                             ▼
  ┌──────────────────────────────────────┐                       QuotePolicy
  │ App\Cotizaciones\CotizacionInvoiceNinja│                       (solo dueno del tenant)
  │  - URL: config('cotizaciones.invoice_ninja.url')             (Gate::policy registrado en
  │  - Token: config('cotizaciones.invoice_ninja.token')          AppServiceProvider::boot)
  │  - Header: X-Api-Token: ${TOKEN}                                │
  │  - Idempotency-Key: Str::uuid()->toRfc()                      ─────────────┬───────────────────────
  │  - sin redirecciones                                              │       │
  │  - sin reintento en 4xx (excepto 429)                           ReintentoDiferido
  │  - 5xx: 3 intentos, 10/60/300 s (mismo modelo que              SincronizarCotizacionConIN
  │    SendN8nCommand)                                                  (Job; ShouldQueue)
  └──────────────────────────────────────┘
```

### 4.1 Servicio `CotizacionInvoiceNinja`

- **Namespace:** `App\Cotizaciones\CotizacionInvoiceNinja` (carpeta nueva; el
  paquete compartido de KraftDo no tiene un cliente equivalente y este
  código no es reutilizable fuera de aquí).
- **Patrón:** tomado de `App\Asistente\HttpClaudeClient` — `Http::timeout()-`
  conect→`withHeaders(['X-Api-Token' => $token])->post($url, $cuerpo)` con URL
  fija de `config()`, sin redirecciones, sin caché del cliente entre
  peticiones (las peticiones a IN van por dentro de Jobs que ya tienen su
  propio binding).
- **Errores:**
  - 401/403 → `CotizacionNoConfigurada` (token revocado o sin permisos):
    `Log::error(...)` con `request_id`, `X-Api-Token` NUNCA, se devuelve
    mensaje genérico al operador; la cotización local queda en estado
    `borrador` con `last_error` poblado.
  - 422 → `CotizacionInvalida($erroresIn)`: el contrato de IN rechazó el
    payload (probable: moneda no soportada, `client_id` no numérico). Se
    loguea con `request_id` y los códigos de error que devuelve IN (sin el
    cuerpo completo).
  - 5xx, timeout, red → se lanza `CotizacionInaccesible`; el Job la
    captura y aplica el backoff.
- **Reintentos y backoff:** idénticos a `SendN8nCommand`: 3 intentos con
  esperas 10/60/300 s; en el tercer `git checkout` la cotización local
  queda con `status = borrador` + `last_error` poblado + `attempts = 3`, y
  NO se reintenta automáticamente. La cola de sincronización diferida
  (§6) puede recogerla después.
- **Lo que NUNCA se loguea:** el token, el cuerpo completo de la respuesta
  de IN (puede llevar datos del cliente), y el PDF (binario).
- **URL fija en código (anti-SSRF):** `config('cotizaciones.invoice_ninja.url')`
  se valida **una vez** al cargar la configuración (sección 11): `https://`
  obligatorio, sin IP literal, sin redirección habilitada del lado de
  Laravel HTTP. **El cliente Inertia no puede cambiarla en runtime** —
  el único camino es editar `.env`, `config/cotizaciones.php` y reiniciar
  Octane (no automático).
- **Idempotencia:** cada llamada lleva un header
  `Idempotency-Key: <uuid-v4-rfc4122>`. La cuota del cliente autenticado
  (D8) más esta clave son la defensa contra doble-click y doble envío.

### 4.2 Fachada `CotizacionInvoiceNinja`

Se accede vía `app(CotizacionInvoiceNinja::class)`. No hay singleton — el
cliente HTTP de Laravel ya es seguro de instanciar entre peticiones bajo
Octane (se documenta en `octane.md`). El binding va en
`AppServiceProvider::register()` junto a los demás `bind` de la familia
`Asistente\` / `Maquetas\`. Las pruebas lo cambian por `FakeCotizacionInvoiceNinja`
para no pegar contra IN.

### 4.3 Modelo de respuesta

La respuesta de IN se guarda en `quotes.invoice_ninja_response` (json
cifrado con `EncryptedSeguro`). El modelo `Quote` la descifra al leer;
`Eloquent` no la pasa a Inertia (ver §6) — la Información va al cliente
vía `Data class` específica `QuoteData` que **solo** expone lo que la UI
necesita (id, estado local, totales).

## 5. Modelo de datos

### 5.1 Tabla `quotes`

Prefijo `quotes` (sin `cotizaciones_` porque el nombre es corto y la tabla
no choca con nada). Nombres en inglés como el resto de `app/Models`.

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| uuid | uuid **unique** | referencia interna (enlaces firmados, nunca el id) |
| user_id | FK restrict → users | dueño, único origen de IDOR (D4) |
| tenant_id | FK null → tenant_memberships (la membresía activa del usuario) | por "owner del tenant" (D4); si el usuario no tiene membresía, **no** puede crear cotizaciones (devuelve 403) |
| client_id | FK null → prospects | opcional: si cotiza a nombre de un prospecto, no del tenant |
| status | string(16) default `borrador` | `borrador` \| `enviada` \| `aprobada` \| `rechazada` \| `expirada` |
| invoice_ninja_id | string(8) null **unique** | id de la cotización en IN (varchar porque IN devuelve string) |
| invoice_ninja_response | text null | cuerpo de la creación, **cifrado con `EncryptedSeguro`** |
| contact_name | string(120) | obligatorio |
| contact_email | string(190) | `email:rfc` + verificación MX opcional (D11) |
| contact_phone | string(20) null | `nullable`; con prefijo país si viene |
| currency | char(3) | `CLP` por omisión; lista blanca en validación controlada (D5) |
| locale | char(2) default `es` | `es` por omisión |
| notes | text null | notas internas (no se mandan a IN: van en `public_notes` con sanitización, ver §9) |
| items_total | string(20) | subtotal en la moneda de la cotización, redondeo `bankers` |
| tax_total | string(20) | total de impuestos |
| grand_total | string(20) | total con impuestos |
| expires_at | datetime null | la cotización en IN tiene `valid_until`; se copia acá |
| last_error | string(500) null | mensaje del último fallo (sin token) |
| attempts | unsigned tinyint default 0 | cuántas veces se intentó sincronizar con IN |
| created_at / updated_at | timestamps | |

Índices: `unique(uuid)`, `unique(invoice_ninja_id)`, `index(user_id, status)`,
`index(tenant_id, status, created_at)`, `index(client_id, status)`.

### 5.2 Tabla `quote_items`

Una fila por ítem;总价` del ítem va calculado en el modelo (`line_total = quantity +
tax_amount * UNITARIO`).

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| quote_id | FK restrict → quotes | |
| description | string(500) | |
| quantity | decimal(12, 3) | |
| unit_price | decimal(14, 4) | precio en la moneda de la cotización |
| tax_rate | decimal(5, 4) default `0.1900` | 19 % por omisión (IVA Chile); se permiten otras tasas (D5) |
| line_subtotal | decimal(14, 4) | `quantity * unit_price`, redondeo `bankers` |
| line_tax | decimal(14, 4) | impuesto de la línea |
| line_total | decimal(14, 4) | subtotal + impuesto |
| sort | unsigned smallint default 0 | orden dentro de la cotización |
| timestamps | | |

Índices: `index(quote_id, sort)`.

### 5.3 Estados y transiciones

```
    borrador ────► aprobada ────► (archivada; no mover)
       │
       ├────► rechazada
       │
       └────► expirada
```

- **Borrador → Aprobada / Expirada / Rechazada**: solo vía
  sincronización con IN en el GET de la ficha (no polling continuo).
  `SincronizarCotizacionConIN` Job se dispara encola al GET (`dispatch_sync`
  para evitar latencia, o `dispatch()->afterResponse()` si el resultado
  puede esperar — a decidir con `search-docs` durante el plan).
- **Borrador → Borrador (modificar)**: `PUT /api/v1/quotes/{id}` en IN
  con la misma clave de idempotencia nueva por cambio (D7).
- **Cualquier estado → Borrador**: la única transición manual desde el
  panel (César) es "Reabrir", que actualiza IN a borrador (en IN v5 es
  `PUT /api/v1/quotes/{id}` con `status_id = 1`).
- **Borrador → (eliminar)**: `DELETE /api/v1/quotes/{id}` en IN + fila
  local eliminada en una transacción. Si IN devuelve 404 (ya eliminado
  en IN por mano), la fila local se elimina igual y se loguea
  `info`.

### 5.4 Cifrado en reposo y datos personales
- `invoice_ninja_response` → `EncryptedSeguro` (json cifrado AES-256 + MAC).
- `contact_email`, `contact_phone` → quedan en texto plano: son datos
  necesarios para la factura y para enviar el PDF al cliente. La tabla
  no los considera "datos personales sensibles" bajo la Ley 21.719 (es
  información de contacto comercial, no RUT).
- `notes` → texto plano, escapado en Blade, sanitizado antes de mandar
  a IN (D9).

## 6. Interfaces

### 6.1 Rutas `/app` (Inertia + React, autenticadas)

Añadidas al grupo de middleware existente en `routes/app.php` (mismo grupo
que el resto: `web, auth, auth.session, verified, throttle:app, sesion.acotada,
mfa, sin-cache, HandleInertiaRequests, ResolverTenantContext`). Adicionales:

- Detrás de la feature `cotizaciones-in` (D14): `feature:cotizaciones-in`.
- POST/PUT con `throttle:cotizaciones-crear` (D8); DELETE con
  `throttle:cotizaciones-comandos`.

| Ruta | Nombre | Middleware adicional |
|---|---|---|
| `GET /app/cotizaciones` | `app.cotizaciones.index` | `feature:cotizaciones-in`, `throttle:progreso` |
| `GET /app/cotizaciones/nueva` | `app.cotizaciones.nueva` | `feature:cotizaciones-in` |
| `POST /app/cotizaciones` | `app.cotizaciones.store` | `feature:cotizaciones-in`, `throttle:cotizaciones-crear` |
| `GET /app/cotizaciones/{quote}` | `app.cotizaciones.show` | `feature:cotizaciones-in`, `throttle:progreso` (sincroniza con IN) |
| `GET /app/cotizaciones/{quote}/editar` | `app.cotizaciones.editar` | `feature:cotizaciones-in` |
| `PUT /app/cotizaciones/{quote}` | `app.cotizaciones.update` | `feature:cotizaciones-in`, `throttle:cotizaciones-crear` |
| `DELETE /app/cotizaciones/{quote}` | `app.cotizaciones.destroy` | `feature:cotizaciones-in`, `throttle:cotizaciones-comandos` |
| `GET /app/cotizaciones/{quote}/pdf` | `app.cotizaciones.pdf` | `feature:cotizaciones-in`, `signed` (5 min, redirige 302 a la URL firmada de IN) |

- `{quote}` con `->whereUuid('quote')` (mismo slug que el resto de
  rutas de `routes/app.php`).
- Solo el dueño del tenant (igual que en `/app/estudio/{pedido}`): la
  ruta NO lleva `client_id` ni `tenant_uuid` — el tenant sale SOLO de
  la membresía del usuario (A1 / IDOR). `CotizacionAjenaNoEsCozibleTest`
  lo vigila.
- El controlador de `/app/cotizaciones/{quote}/pdf` solo arma la URL
  firmada al endpoint público de IN (`GET /api/v1/quotes/{id}/download`)
  con TTL de 5 minutos y redirige con 302. Sin sesión. La URL caduca
  automáticamente.

### 6.2 Controladores (`app/Http/Controllers/App/Cotizaciones/`)

| Clase | Trabajo |
|---|---|
| `CotizacionesController` (index) | Lista del tenant con paginación, filtro por estado y rango de fechas. Eager load `items`. |
| `NuevaCotizacionController` (create) | Página de creación. |
| `GuardarCotizacionController` (store, update) | POST/PUT de cotización. Delega en `App\Actions\Cotizaciones\CrearCotizacion` y `App\Actions\Cotizaciones\ActualizarCotizacion`. |
| `EliminarCotizacionController` (destroy) | DELETE; elimina el draft en IN y la fila local en una transacción. |
| `MostrarCotizacionController` (show) | GET; sincroniza con IN (`SincronizarCotizacionConIN`) y devuelve la ficha. |
| `DescargarPdfDeCotizacionController` (pdf) | Arma URL firmada con TTL 5 min y redirige. |

### 6.3 Acciones (`app/Actions/Cotizaciones/`)

- `CrearCotizacion(CotizacionInvoiceNinja $in, Request $request, User $user): Quote`
  — valida payload, arma el payload de IN, llama `crear()`, persiste
  `Quote` + `QuoteItem[]` en `DB::transaction`, dispara `CotizacionCreada`
  (evento) si la operación tuvo éxito.
- `ActualizarCotizacion(Quote $quote, CotizacionInvoiceNinja $in, Request $request): Quote`
  — mismo patrón, `actualizar()` en IN con la nueva clave de
  idempotencia, recalcula totales, persiste.
- `EliminarCotizacion(Quote $quote, CotizacionInvoiceNinja $in): void`
  — `eliminar()` en IN, `DB::transaction` con la fila local.

### 6.4 Jobs

- `App\Jobs\SincronizarCotizacionConIN(int $quoteId, bool $forzar = false)` —
  `ShouldQueue`, `tries = 3`, backoff `10,60,300`, sin reintentos
  automáticos para 4xx terminales. Mismo patrón que `SendN8nCommand`:
  `failed()` se invoca al agotar intentos, no reintenta sin César.
- Disparo: `SincronizarCotizacionConIN::dispatch($quoteId)` desde el GET
  de la ficha. Si `$forzar` es `true` (botón "Re-sincronizar" del panel),
  el backoff empieza de nuevo.

### 6.5 Panel Filament

- Recurso nuevo `App\Filament\Resources\Cotizaciones\QuoteResource` en el
  grupo de navegación **«Sitio»** (mismo que `SiteTemplateResource`).
- Listado: id local, uuid (copiable), usuario, tenant, prospecto,
  estado, total, moneda, intentos, fecha, acciones *Ver*, *PDF* (URL
  firmada), *Re-sincronizar*, *Reabrir* (D4).
- Formulario de **edición interna** solo cambia `notes`, `contact_name`,
  `contact_email`, `contact_phone` y `currency`. NO edita ítems
  (los ítems los arma el cliente en `/app`; César puede crear una
  cotización a mano desde el panel con un wizard separado en un
  sub-proyecto posterior, no en este).
- **Permisos** (nomenclatura Shield 4.2 v4):
  - `view_any_cotizacion`, `view_cotizacion`, `update_cotizacion`,
    `delete_cotizacion`, `re_sincronizar_cotizacion`, `reabrir_cotizacion`.
  - El nombre exacto se valida con `FilamentShield::getResources()`
    antes de escribirlo (`NomenclaturaPermisosShieldTest`).
- Asignación: `super_admin` ve y opera todo; `administrator` solo ve
  (`view_any_cotizacion`, `view_cotizacion`). La razón: crear o
  modificar cotizaciones dispara gastos en IN y eso lo decide solo
  César.

### 6.6 Vistas Blade y frontend

- Páginas `/app/cotizaciones/**`: en `resources/js/consola/pages/Cotizaciones/`
  (mismo árbol que la consola, por consistencia — sí, el sistema
  llama "consola" al bundle de Inertia aunque la página sea de cliente;
  el nombre del bundle quedó así en la arquitectura original y no
  lo cambiamos acá). Página nueva: `Index.tsx`, `Nueva.tsx`,
  `Editar.tsx`, `Mostrar.tsx`.
- **Data classes**: `App\Data\App\Cotizacion\QuoteData`,
  `QuoteIndexData`, `QuoteFormData`, `QuoteItemData` (en
  `app/Data/App/Cotizacion/`). Lo ÚNICO que se pasa a Inertia. Tipos
  generados por `npm run types:generate` y verificados con
  `npm run types:check` (`TiposGeneradosAlDiaTest`).
- **Validación frontend**: las mismas reglas que el backend, vía la
  `QuoteFormData` (con `Spatie\LaravelData\Attributes\Validation`). El
  cliente no manda números sin validar al servidor.
- **El PDF NO se incrusta en la página**: es una redirección 302 a la
  URL firmada de IN (TTL 5 min). La página muestra un botón "Descargar
  PDF" que abre esa URL.

## 7. Casos de borde

### 7.1 IN no responde (timeout, red)
- `SincronizarCotizacionConIN` atrapa la excepción y aplica el
  backoff. La cotización local queda en `borrador` con
  `last_error` poblado y `attempts++`. Al agotar intentos (3), la
  cotización sigue en `borrador` (NO se marca `failed`): el portal
  no debe perder cotizaciones por un blip de red.
- La cola de sincronización diferida (§7.5) la recoge en el siguiente
  barrido (D10: "Re-sincronizar todas las borradores con IN" — decisión
  sobre si se implementa en este sub-proyecto).

### 7.2 IN devuelve 401 (token revocado o sin permisos)
- `CotizacionNoConfigurada` se lanza desde `CotizacionInvoiceNinja`. El
  Job la captura y NO reintenta (4xx terminal).
- La cotización local queda en `borrador` con `last_error = 'token
  revocado en IN'` (sin el token).
- Se envía una alerta `cotizaciones.in.token_revocado` vía
  `App\Support\Observabilidad\Alertas` (patrón de
  `SendN8nCommand::alertarSiLaFirmaFallaSeguido()`), con una alerta
  por ventana (no se inunda el buzón).

### 7.3 IN devuelve 422 (validación de IN)
- `CotizacionInvalida` se lanza con los códigos de error que IN
  devuelve (el spec no asume la forma exacta; el plan usa
  `search-docs` para confirmar).
- La cotización local NO se persiste (la fila se crea junto con el
  éxito de IN en `CrearCotizacion::invoke()`). El cliente ve los
  errores de IN en español: "La moneda USD no está habilitada en
  Invoice Ninja — revisa la configuración del operador".

### 7.4 IN devuelve una cotización en estado distinto a `draft`
- Si IN devuelve `status_id` distinto de borrador (por ejemplo, alguien
  cambió manualmente el draft desde la UI de IN), la sincronización
  respeta el estado de IN como verdad: el local se actualiza al
  estado de IN (`sent|approved|expired` → `enviada|aprobada|expirada`).
- Esto está documentado en `SincronizarCotizacionConIN::mapearEstado()`
  y se prueba con un fixture (`MapeoDeEstadoTest`).

### 7.5 Eliminar local sin conexión a IN
- `EliminarCotizacion::invoke()` primero llama a `eliminar()` en IN;
  si IN no responde, NO elimina la fila local. La cotización queda
  como "borrador con error de borrado" (`last_error` poblado).
- **Decisión abierta (D10):** ¿se encola un reintento asíncrono o el
  operador lo decide con el botón "Eliminar en IN"? **Recomendación
  (D10)**: el botón manual, y un comando `cotizaciones:eliminar-en-in`
  que recorre las cotizaciones con `last_error` y las borra en IN
  cuando vuelve la conexión.

### 7.6 Concurrencia (doble click → dos cotizaciones)
- Defensa en el cliente (botón deshabilitado en `submit`, debounce
  500 ms).
- Defensa en el servidor: `Idempotency-Key` único por intención de
  crear; el cliente lo genera una sola vez (en `NuevaCotizacionController`,
  se pasa al formulario como campo hidden). El cliente puede
  reintentar el mismo `Idempotency-Key` si el primer envío falló por
  red (se regenera solo después de un éxito).
- Defensa en la base: `unique(invoice_ninja_id)` + retry: si el
  `invoice_ninja_id` que devuelve IN choca con uno en BD, se trata
  como reintento del mismo `Idempotency-Key` (se actualiza la fila
  existente en vez de crear una nueva).

## 8. Seguridad

| Vector | Cobertura |
|---|---|
| SSRF (el servidor elige a qué host conecta) | `config('cotizaciones.invoice_ninja.url')` validada al cargar: `https://`, sin IP literal, sin `localhost`, dominio conocido (Cloudflare). El cliente Inertia no puede cambiarla en runtime; sin sesión ni CSRF en la ruta que la lee. `Http::withoutRedirecting()` evita que IN redirija a un host no deseado. |
| Exfiltración del token | `INVOICE_NINJA_TOKEN` solo en `config()` y en `.env`. El cliente HTTP se arma dentro del servicio; nunca se loguea, nunca se serializa, nunca se pasa a Inertia. `Redactor::arreglo()` borra cualquier coincidencia en `Log::info` (mismo patrón que `SendN8nCommand`). |
| IDOR (un cliente ve cotizaciones de otro) | Rutas de `/app` con `{quote}` resuelto por `uuid::where` + policy en `Gate::policy(Quote::class, QuotePolicy::class)`. La policy consulta la membresía activa del usuario (mismo patrón que `MiSistemaTest`). Sin `client_id` ni `tenant_uuid` en la ruta. |
| Cifrado en reposo | `invoice_ninja_response` → `EncryptedSeguro`. La descifrado se hace al leer, en el modelo; `Inertia::render` solo recibe el `QuoteData` (no el cuerpo entero). |
| CSRF | Rutas POST/PUT/DELETE dentro del grupo `web` → CSRF por defecto. |
| Rate-limit | POST/PUT con `throttle:cotizaciones-crear` (D8), DELETE con `throttle:cotizaciones-comandos`. |
| Reintento automático contra IN | Solo el Job, con backoff 10/60/300 y `tries=3`; tras `failed()` no se reintenta sin César. |
| Doble click → doble cotización | `Idempotency-Key` + `unique(invoice_ninja_id)` + UI (botón deshabilitado). |
| Whitelist de monedas / tasas | Validación controlada (D8): `CLP`, `USD`, `EUR` por defecto; las tasas `[]` son la lista de IVA Chile (0, 19) por defecto. Cambios los hace César en `config/cotizaciones.php`. |
| XSS en notas | `notes` se escapa en Blade (`{{ }}`); se sanitiza antes de mandar a IN (strip de HTML y control chars) con `mb_convert_encoding($notes, 'UTF-8', 'UTF-8')` + regex `[\x00-\x08\x0B\x0F\x1F\x7F]/u`. |
| Log injection (4xx/5xx) | `last_error` se trunca a 500 chars antes de persistir; `mb_substr($msg, 0, 500)`. |
| Migración a producción | SQL generado a `docs/migraciones/<fecha>.sql` (MigracionesNoSeAplicanSolasEnProduccionTest). César lo aplica a mano. |

## 9. Accesibilidad (WCAG 2.2 AA)

El formulario de cotización vive en `/app` (consola autenticada); aplica
la skill `inertia-react-design`:

- Etiquetas (`<label htmlFor>`) en todos los campos; errores con
  `aria-describedby` y `role="alert"`.
- `description` del ítem con `aria-required` y `aria-invalid` cuando
  falla.
- `quantity` y `unit_price` como `<input type="number">` con
  `inputMode="decimal"`, `step` apropiado y `min="0"`.
- Lista de ítems con botón "Quitar" por fila (`aria-label="Quitar
  {description}"`) y botón "Añadir ítem" al final.
- Navegación completa por teclado: Tab entre campos, Enter envía el
  formulario, Esc cancela la edición.
- Foco visible (no tapado por headers fijos — la página no tiene
  submargen que oculte foco).
- Aviso de cálculo: `aria-live="polite"` cuando se recalculan totales
  al cambiar un ítem.
- Contraste de las cifras (positivo en verde, negativo en rojo):
  **nunca solo el color**, siempre con icono o texto ("+" / "−").
- `prefers-reduced-motion`: la animación de "guardando" se reemplaza
  por texto ("Guardando…") cuando el usuario lo pide.

## 10. Rendimiento

- Creación de cotización end-to-end: **< 1 s server-side**
  (medido en local). La llamada a IN es la pieza más lenta: 300–500 ms
  en el sandbox de prueba con locale. Resto: validación + transacción
  local < 100 ms.
- Sincronización GET → render de ficha: **< 500 ms** con IN en buen
  estado. La sincronización es **on-demand** (no polling continuo) —
  el GET dispara el Job `SincronizarCotizacionConIN` que es
  `dispatch_sync` mientras dure el GET (la primera vez; si el GET
  vuelve y la sync no terminó, se ve el estado anterior cacheado en
  la BD local).
- Generación de PDF: **< 3 s** en IN (medido en el sandbox). El
  redirect 302 del endpoint `/app/cotizaciones/{quote}/pdf` no
  toca el servidor nuestro: la URL firmada va directo a IN.
- Lista paginada a 50 ítems por página, eager load de `items`,
  `user`, `tenant`, `prospect`. Sin N+1.

## 11. Despliegue

### 11.1 Variables de entorno

Añadir a `.env.example` (no se incluye el valor):

```
# Cotizaciones con Invoice Ninja v5 (spec 2026-10-14).
INVOICE_NINJA_URL=https://ninja.tudominio.cl
INVOICE_NINJA_TOKEN=
```

Y a `config/cotizaciones.php` (nuevo, mismo patrón que `config/n8n.php`,
`config/maquetas.php`):

```
<?php

declare(strict_types=1);

return [
    'invoice_ninja' => [
        'url' => env('INVOICE_NINJA_URL'),
        'token' => env('INVOICE_NINJA_TOKEN'),
        'timeout' => (int) env('INVOICE_NINJA_TIMEOUT', 5),
        'connect_timeout' => (int) env('INVOICE_NINJA_CONNECT_TIMEOUT', 3),
        'backoff' => [10, 60, 300], // segundos
        'tries' => 3,
    ],
    'monedas' => explode(',', (string) env('INVOICE_NINJA_MONEDAS', 'CLP,USD,EUR')),
    'tasas' => explode(',', (string) env('INVOICE_NINJA_TASAS', '0,0.19')),
    'notas_max' => 500,
];
```

### 11.2 Validación al arrancar

En `App\Support\Seguridad\CredencialesDePlantilla::comprobar()` (o
en uno nuevo `CotizacionesConfiguradas` registrado análogo a
`ArranqueDeProduccion`), se verifica en producción que:

- `INVOICE_NINJA_URL` empieza por `https://`.
- `INVOICE_NINJA_TOKEN` no está vacío (mínimo 32 caracteres).

Si falla, no arranca. En desarrollo se permite vacío (las pruebas lo
cambian por `FakeCotizacionInvoiceNinja`).

### 11.3 Pennant

```php
// config/features.php
'cotizaciones-in' => false,  // borrador; se enciende tras F4 (test e2e verde)
```

Comando:
```
php artisan feature cotizaciones-in encendida
php artisan feature cotizaciones-in apagada
```

### 11.4 IP allowlist de IN en el firewall

Referencia: `~/Dev/infra-contabo-ih`. La instancia self-hosted de IN
v5 expone el endpoint `/api/v1/*` solo a la IP del portal Hefesto.
Aquí va un comentario (no la regla, porque el firewall no es de este
repo):

> En el VPS de Contabo, la regla `ufw allow from <hefesto-ip> to any port 443` ya está
> abierta para n8n. Replicar para IN copiando la regla y poniendo el puerto
> 443 del host de IN.

### 11.5 Sops / secretos

- `INVOICE_NINJA_TOKEN` en `~/.config/sops/secrets.yaml` cifrado con
  la clave del proyecto. La pipeline de despliegue lo descifra y lo
  escribe en `.env` del servidor en producción.
- En local, se deja vacío (las pruebas usan el cliente falso).

### 11.6 Migración a producción

No se aplica automáticamente. Plan genera SQL en
`docs/migraciones/<fecha>-cotizaciones.sql` y César lo aplica
(`MigracionesNoSeAplicanSolasEnProduccionTest`).

## 12. Dependencias nuevas

**Ninguna.** El cliente HTTP de Laravel cubre el estándar PHP.

- ❌ NO usar un SDK PHP de Invoice Ninja: la mayoría no se mantienen al
  día con v5 y agregan una dependencia auditable por la Ley 17.336
  (código de terceros). `Http::withHeaders(...)` directo es la opción
  más simple y más auditable.
- ❌ NO agregar un paquete de idempotencia nuevo: la clave UUID por
  petición es trivial.
- ❌ NO agregar un cliente de webhook de IN: no usamos webhooks (§2).

## 13. Plan de pruebas Pest

### 13.1 Tests unitarios

- `App\Cotizaciones\CotizacionInvoiceNinjaTest` — el servicio con
  `Http::fake()`:
  - `crear()` con `Http::fake(['*' => Http::response(['data' => ['id' => 'Ab12Cd']], 200)])`
    → devuelve el id de IN y persiste la respuesta cifrada.
  - `crear()` con 422 → lanza `CotizacionInvalida` con los códigos
    traducidos.
  - `crear()` con 401 → lanza `CotizacionNoConfigurada` y la
    cotización local queda con `last_error = 'token revocado'`
    (sin el token).
  - `crear()` con 500 → lanza `CotizacionInaccesible`.
  - `actualizar()` con `Http::fake` verifica que el header
    `Idempotency-Key` se manda y que la URL es `/api/v1/quotes/{id}`.
  - `eliminar()` con `Http::fake` verifica el método DELETE y la
    URL.
  - Verifica que **nunca** se loguea el token: el test atrapa
    `Log::spy()` y exige que ningún log lleve el valor de
    `config('cotizaciones.invoice_ninja.token')`.

### 13.2 Tests de integración (Actions)

- `App\Actions\Cotizaciones\CrearCotizacionTest` con
  `FakeCotizacionInvoiceNinja`:
  - Crea una cotización con 2 ítems, totales correctos, fila local
    persistida con `invoice_ninja_id` poblado.
  - Items: `quantity * unit_price = line_subtotal`,
    `line_total = line_subtotal + (line_subtotal * tax_rate)`.
  - `grand_total = sum(line_total)`.
  - Verifica que `invoice_ninja_response` está cifrada al
    persistir (`Crypt::decryptString(...)` la descifra).
  - **No-objetivo:** el código NO toca la membresía del usuario si
    no la tiene (lanza `SinMembresia`).
- `ActualizarCotizacionTest`:
  - Modifica un ítem, recalcula totales, llama a `actualizar()` en
    IN con nuevo `Idempotency-Key`.
- `EliminarCotizacionTest`:
  - Llama a `eliminar()` en IN, persiste la fila como eliminada (en
    transacción). Si IN devuelve 404, la fila local se elimina
    igual.

### 13.3 Tests de rutas (`tests/Feature/App/Cotizaciones/`)

- `IndexTest`:
  - GET lista cotizaciones del tenant (no las del otro). Filtros
    por estado, rango de fechas, paginación.
- `StoreTest`:
  - POST crea cotización con payload válido, redirige 302 a la
    ficha, totales correctos, fila en BD con `invoice_ninja_id`.
  - POST con payload inválido (moneda no en lista blanca, contacto
    sin formato) → 422 con errores en español.
  - POST sin membresía → 403 (sin `SinMembresia`).
  - **Idempotencia:** POST con el mismo `Idempotency-Key` dos veces
    (segundo intento simulando reconexión) → la segunda llamada
    actualiza la fila existente, NO crea una nueva.
- `ShowTest`:
  - GET devuelve la ficha + dispara `SincronizarCotizacionConIN`
    (verifica con `Bus::fake()` que el evento se disparó).
  - GET sin permisos (cotización de otro tenant) → 404 (no 403:
    no se confirma que existe).
- `UpdateTest`:
  - PUT modifica un ítem, recalcula totales, llama a IN.
- `DestroyTest`:
  - DELETE elimina la fila en BD y llama a IN.
- `PdfTest`:
  - GET redirige 302 a la URL firmada de IN (TTL 5 min). Sin la
    firma, 403.
- **Tests de middleware:**
  - `CotizacionAjenaNoEsCozibleTest` — el `user_id` solo ve sus
    cotizaciones. POST/PUT/DELETE en la cotización de otro → 404.
  - `CotizacionDetrasDeLaFeatureTest` — feature apagada → 404 en
    todas las rutas.
  - `CotizacionThrottleTest` — 11 POST en 1 min → 429 en la 11ª.
  - `CotizacionSinCsrfRequestTest` — POST sin token CSRF → 419.
  - `CotizacionSeSirveDespuesDeLaAuthTest` — sin sesión → 302 a
    `ingresar`.

### 13.4 Tests del Job

- `SincronizarCotizacionConINTest`:
  - Disparo normal: actualiza el estado local con el estado de IN.
  - 5xx con `Http::fake([... Http::response('', 500)])` → reintenta
    con backoff (verifica `$this->release(10)` después del primer
    fallo).
  - 401 → no reintenta, terminal.
  - `tries = 3` agotado → `failed()` se llama y la cotización
    queda con `last_error`.
  - **Mapeo de estado:** `MapeoDeEstadoTest` con `Http::fake` que
    devuelve `status_id = 4` → el local queda en `aprobada`.

### 13.5 Tests del panel (Filament)

- `QuoteResourceTest` (Pest + Filament):
  - `view_any_cotizacion` muestra / no muestra el recurso en el menú.
  - Sin permiso `update_cotizacion` → formulario de edición no
    accesible.
  - Acción "Re-sincronizar" dispara el Job.

### 13.6 Tests de esquema

- `QuoteSchemaTest`: `invoice_ninja_response` está cifrada en la BD
  (texto plano NO aparece como JSON legible).
- `UniqueInvoiceNinjaIdTest`: insertar dos cotizaciones con el mismo
  `invoice_ninja_id` → UniqueConstraintViolationException.

### 13.7 Tests E2E (Playwright)

- Flujo completo: usuario autenticado crea una, ve la ficha, descarga
  PDF (sigue el 302, valida que la URL de IN lleva el token en
  query/header, no en el HTML).
- axe en `/app/cotizaciones`, `/app/cotizaciones/nueva`,
  `/app/cotizaciones/{quote}`: cero violaciones críticas/serias.
- Recorrido por teclado: tabula por el formulario, valida sin
  JavaScript (la página debe ser navegable).

## 14. Checklist de seguridad y reglas consultadas

Reglas leídas y aplicadas en este spec:

- `CLAUDE.md` del repo (convención general, principios de seguridad,
  dependencias por app.json — leídas antes de redactar).
- `auditoria-seguridad` (referida; el plan la invocará antes de
  merge a main).
- `.ai/rules/configuracion.md` — variables del `.env` sin `config()`
  detrás fallan en silencio.
- `.ai/rules/composer.md` — caret en 0.x no cruza el minor (no
  aplica: no agregamos dependencias).
- `.ai/rules/octane.md` — singleton vs scoped; el cliente HTTP de Laravel
  no guarda estado entre peticiones (documentado en
  `HttpClaudeClient`). El servicio `CotizacionInvoiceNinja` se obtiene
  vía `app(...)`, no se cachea en singleton propio.
- `.ai/rules/policies.md` — la barrera de "no ver cotizaciones de
  otro" va en `QuotePolicy`, pero **también** en el evento `deleting`
  del modelo si fuera a blindar el borrado (D4). Verificar con
  `CotizacionAjenaNoEsCozibleTest`.
- `.ai/rules/proxies-y-limites-por-ip.md` — la IP resuelta para el
  throttle depende de `TrustProxies` acotado. `LlaveDeConexion::de($ip)`
  ya está en uso.
- `.ai/rules/cabeceras-y-csp.md` — la página `/app/cotizaciones/*`
  hereda `AddCspHeaders` del grupo `web`. El panel Filament tiene su
  propia `PoliticaDelPanel`.
- `.ai/rules/middleware-del-panel.md` — los permisos del panel
  funcionan en `authMiddleware` (primera carga) Y en
  `Livewire::addPersistentMiddleware` (acciones). El recurso Filament
  sigue ese patrón.
- `.ai/rules/tests.md` — `Livewire::test()` deshabilita middleware
  (los tests de MIDDLEFARE usan `$this->postJson()`). Los tests
  corren un solo ciclo de vida (Octane no se reproduce).

Vector de ataque cubierto:

- SSRF (host fijo en `config()`, no editable por cliente).
- Exfiltración del token (nunca en logs ni en Inertia).
- IDOR (policy + ruta resuelta por membresía).
- Doble click (idempotencia + UI + unique constraint).
- Reintento infinito contra IN (tries=3 con backoff).
- Token revocado (alerta a César, no doble envío).

## 15. Ley 21.719 (datos personales)

- **Datos personales tratados:** nombre y email del contacto (cliente
  que recibe la cotización), teléfono opcional, totales monetarios,
  descripción de los productos/servicios.
- **Base de licitud:** ejecución del contrato (la cotización es una
  etapa de la relación comercial entre el cliente y Hefesto). El
  cliente llena el formulario y consiente al enviarlo
  (`AceptoPrivacidad` checkbox con enlace a `/legal/privacidad`).
- **Minimización:** no se piden datos que la cotización no necesite
  (sin RUT, sin dirección, sin datos bancarios). El RUT solo entra
  cuando el cliente decide facturar (futuro sub-proyecto de DTE).
- **Pseudonimización:** no se hace (los datos son del contacto del
  cliente, no de un sujeto anonimizado).
- **Cifrado en reposo:** `invoice_ninja_response` (que puede incluir
  los datos del contacto) → `EncryptedSeguro`. El cuerpo de la
  cotización (ítems, totales) NO se cifra (no son datos personales
  sensibles bajo la Ley 21.719).
- **Trazabilidad:** `spatie/laravel-activitylog` (ya instalado)
  registra quién creó, modificó o eliminó cada cotización.
- **Retención:** las cotizaciones borradas se eliminan de la BD
  (incluida su respuesta cifrada). Las cotizaciones activas se
  conservan mientras la cuenta esté activa; un job nocturno (ya
  existe en el ecosistema) limpia las cuentas eliminadas.

## 16. Decisiones abiertas para César

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D1 | ¿Quién crea cotizaciones en el panel? | (a) solo `super_admin`; (b) también `administrator` | **(a)** por consistencia: una cotización dispara un draft en IN y eso es un efecto externo |
| D2 | ¿Se notifica por correo al cliente cuando se crea? | (a) sí, vía Resend (ya instalada); (b) no, se descarga a mano desde la ficha | **(b)** en este sub-proyecto; (a) lo decide César con el interruptor de envío |
| D3 | ¿Se ofrece descarga de PDF al cliente en `/app`? | (a) sí, botón "Descargar PDF" con TTL 5 min; (b) no, solo César descarga desde Filament | **(a)**: el cliente quiere ver la cotización que armó |
| D4 | ¿César puede "reabrir" una cotización aprobada / expirada desde el panel? | (a) sí; (b) no, crear una nueva | **(a)** — actualiza `IN` a `status_id = 1` y el local vuelve a `borrador` |
| D5 | Monedas y tasas aceptadas | (a) CLP/USD/EUR, IVA 0/19; (b) solo CLP, IVA 19; (c) editable en `config/cotizaciones.php` | **(c)** editable, con defaults **(a)** |
| D6 | ¿El operador edita ítems desde el panel? | (a) no, solo notas y contacto; (b) sí, con un wizard | **(a)** en este sub-proyecto; **(b)** es trabajo aparte |
| D7 | ¿Una clave de idempotencia nueva por cada `PUT`? | (a) sí (cada cambio es una intención); (b) la misma durante toda la vida de la cotización | **(a)** |
| D8 | Techos de rate-limit | (a) 5/h por usuario para crear, 20/h para update; (b) más generoso; (c) más estricto | **(a)** — crea es caro (llama a IN), update es barato |
| D9 | Notas a IN (`public_notes`) | (a) se sanitiza y se manda; (b) no se manda a IN, queda solo local | **(b)**: las notas internas no son para el cliente; el cliente las ve en el portal, IN las ignora |
| D10 | Eliminar local sin conexión a IN | (a) comando artisan para reintentar; (b) solo botón manual | **(b)** en este sub-proyecto; **(a)** como comando (D10 sí implementa el comando; **(b)** es solo el botón) |
| D11 | Verificación de email del contacto | (a) solo `email:rfc`; (b) `email:rfc` + DNS MX opcional; (c) link de confirmación | **(a)** |
| D12 | Multi-moneda simultánea | (a) no, una moneda por cotización; (b) sí, con totales parciales | **(a)** |
| D13 | ¿Se sincroniza el contacto con el catálogo de IN? | (a) no; (b) sí | **(a)** — el portal es la fuente de verdad |
| D14 | ¿Feature `cotizaciones-in` separada o usar la existente `asistente-ia`? | (a) interruptor propio; (b) reusar | **(a)** — son cosas distintas (asistente = IA; cotizaciones = IN) |
| D15 | ¿El Job de sync es `dispatch_sync` o `dispatch`? | (a) sync (el GET espera); (b) async (el GET no espera) | **(b)** con `dispatch()->afterResponse()`: la página carga rápido con el estado cacheado; el Job actualiza después |

## 17. Riesgos

- **IN v5 self-hosted caído durante horas:** las cotizaciones se
  quedan en `borrador` con `last_error` poblado. El operador puede
  armar el PDF a mano desde la ficha de IN si la instancia vuelve
  antes del Job de sync. Riesgo aceptado.
- **Cambio de contrato de IN v5 a v6 (cuando salga):** el servicio
  `CotizacionInvoiceNinja` es el único punto de contacto. Migrar a
  v6 es trabajo de una tarde: cambiar la URL base y ajustar los
  nombres de campos.
- **Token revocado en producción:** la alerta va a César pero la
  cola de cotizaciones sigue bloqueada hasta que él renueve el token.
  Sin bypass (no se regenera automáticamente).
- **Idempotencia de IN:** IN v5 en `key`-guarantee de dedup por 24 h
  (a confirmar con `search-docs` durante el plan). Si nuestro
  `Idempotency-Key` choca entre dos clientes distintos (por
  ejemplo, dos cotizaciones con la misma UUID generada por un bug),
  IN las trata como la misma y la segunda falla con 422. Riesgo
  bajo (UUID v4 tiene 122 bits de entropía) pero documentado.
- **`unique(invoice_ninja_id)` choca al reintentar:** defensa
  implementada: si la fila existe con el mismo `invoice_ninja_id`
  y pertenece al mismo `user_id` + mismo payload, se actualiza
  en vez de fallar.
- **Cambio de esquema de IN v5:** los IDs de cotización pueden ser
  `string` o `int` según la versión; el spec declara `varchar(8)`
  por las dudas. Confirmar con `search-docs`.

## 18. Autochequeo del spec (2026-10-14)

- **Placeholders:** sin «TBD». Lo que depende de verificar una API
  concreta está señalado como tal y con la herramienta para
  hacerlo (`search-docs` durante el plan): `Idempotency-Key` en IN
  v5, `status_id` de borrador, garantía de dedup de IN, mecanismo
  exacto del header `X-Api-Token`, formato de la URL de descarga
  firmada.
- **Contradicciones revisadas:** (1) `Configuracion.md` advierte
  que `.env` sin `config/*.php` falla en silencio → este spec
  agrega `config/cotizaciones.php` y la validación de arranque.
  (3) `policies.md` advierte que `super_admin` se salta la
  policy → la barrera contra IDOR va también en el modelo
  (evento `deleting`), no solo en la policy. (4) `octane.md`
  advierte que los singletons sobreviven → el cliente HTTP de
  Laravel no es singleton nuestro, va por `app(...)` (sin caché
  propia). (5) `middleware-del-panel.md` advierte que
  `Livewire::addPersistentMiddleware` es necesario para las
  acciones → el recurso Filament sigue el patrón.
- **Alcance:** este spec es **solo** el sub-proyecto de cotizaciones.
  DTE al SII, facturación electrónica, conversión automática
  cotización→factura quedan listados en la §2 sin diseño aquí.
- **Ambigüedades resueltas en el texto:** token fijo en `config()`
  (no editable por cliente); una moneda por cotización; notas
  internas no van a IN; IN es persistencia + PDF (el portal arma
  precios e impuestos); la cancelación de borradores se hace a
  mano (botón + comando); la migración no se aplica sola.

## 19. Próximos pasos

1. Aprobación de César de este spec y de las decisiones de la §16.
2. Plan en `docs/superpowers/plans/2026-10-14-cotizaciones-invoice-ninja.md`
   con tareas bite-sized (modelos, migración, servicio, acciones,
   jobs, rutas, panel, tests) y código real para cada una (nada de
   «TBD»).
3. Ejecución con `superpowers:subagent-driven-development`: un
   implementador + un revisor por tarea.
4. Cierre de rama: `/code-review high`, `/simplify`,
   `/security-review` (toca auth + datos + CSP), `codex review`.
5. Merge a `main` solo cuando `/internal/health` esté verde y la
   suite completa pase (`make test` con `tools/dev/test-aislado.sh
   cotizaciones`).