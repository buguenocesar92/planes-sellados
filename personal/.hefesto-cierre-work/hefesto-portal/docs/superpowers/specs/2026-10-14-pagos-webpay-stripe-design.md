# Pagos (Webpay Plus + Stripe): diseño

- **Fecha:** 2026-10-14
- **Rama:** `feature/pagos`
- **Estado:** borrador para aprobación de César. **No hay plan de implementación todavía**: se
  escribe después de que César apruebe este spec y cierre las decisiones de la §12.
- **Origen:** `~/Dev/hefesto-integraciones.md` lista Webpay Plus y Stripe como integraciones
  pendientes de portar al backend de Hefesto (HEFI-4 en `~/Dev/PENDIENTES-DEV-2026-10-14.md`).
  Hoy la pasarela del portal es Flow.cl a través de n8n (`config/flow.php`,
  `FlowReturnController`, `app/Support/PagoDelPedido.php`): el portal nunca toca la API
  de Flow, solo redirige al cliente a una URL que arma n8n, y la verdad del pago llega
  por el registro. Este sub-proyecto introduce un **camino directo** Webpay/Stripe para
  dos casos puntuales: cobros de planes y cobros del Estudio cuando n8n no
  participe, manteniendo intacta la integración existente con Flow.

Reglas leídas para este spec (y que el plan tendrá que citar por tarea): `CLAUDE.md`,
`.ai/rules/{index,cabeceras-y-csp,configuracion,composer,policies,octane,proxies-y-limites-por-ip,middleware-del-panel,frontend-y-assets,tests,reglas-y-boost}.md`,
skills `auditoria-seguridad`, `blade-livewire-design`, `inertia-react-design` (sólo si
alguna pantalla del flujo se hace en Inertia, ver §6).
Patrones existentes tomados como modelo: `FlowReturnController` (vuelta sin leer el
`status` del proveedor, verificación por canal de confianza), `OutboundCommand` (idempotencia
por `idempotency_key` UNIQUE, `body` cifrado, `body_redacted`/`response_redacted`,
`live_key` para impedir dos comandos vivos a la vez, `CommandStatus` como máquina de
estados), `portal_audit` (cadena encadenada por HMAC para trazabilidad Ley 21.719),
`EncryptedSeguro` (cast para datos personales), `Antibots`/`TurnstileVerifier` (protección
anti-bots accesible, fallo cerrado sin claves), `RateLimiter::for()` (techos por IP
y por usuario con `sha1` de la clave, sin guardar la IP en claro),
`config/proxies.php` + `ProxiesDeConfianza` (rangos acotados, nunca `*`), CSP
estricta del sitio + `PoliticaDelPanel` con `'unsafe-eval'`, middleware
`SinCacheParaAutenticados` (no-store en lo autenticado), y `SinCacheCompartidaConCookies`
para rutas públicas con `web`.

**Contexto del proyecto — resumen ejecutivo:**
- Laravel 13.20 + Filament 5.10 + Inertia 3 + React 19 + Octane 2 (FrankenPHP).
- Inertia 3 vive en `/consola`, `/app` y `routes/sitio-interactivo.php` (spec de plantillas
  dinámicas 2026-10-10, §9.3). Livewire + Blade mandan en todo lo demás; el panel
  Filament es Livewire.
- El portal **no** guarda datos de tarjeta del cliente (PCI scope: Hefesto nunca
  toca PAN/CVV). Stripe Elements / Stripe.js vive en el navegador del cliente;
  Webpay Plus redirige al usuario a Transbank. **El servidor recibe solo
  referencias, identificadores opacos y resultados.**
- Idempotencia obligatoria en todo intento de pago (no se duplican cargos).
- Webhooks firmados; firma se valida **antes** de loggear el body.
- El proyecto está desplegado en Docker (FrankenPHP detrás de Caddy, `proxies-y-limites-por-ip.md`).

---

## 1. Objetivo

Una **capa de pagos** sobre Webpay Plus (Transbank, CLP, Chile) y Stripe (USD, internacional),
detrás de una interfaz común y dos drivers intercambiables, que el portal pueda usar para
cobros directos sin pasar por n8n, manteniendo intacta la integración con Flow.cl cuando
sí participe (cobros del Estudio en su flujo actual, `app/Support/PagoDelPedido.php`).

1. **Cobros de planes y suscripciones** del portal (planes mensuales/anuales, en CLP vía
   Webpay, en USD vía Stripe). Comienza con un único plan cobrable y se extiende.
2. **Cobros del Estudio** que no pasan por el flujo de Flow (cotizaciones con Invoice
   Ninja, productos puntuales). En CLP, Webpay; en USD, Stripe.
3. **Reembolsos** totales y parciales, con auditoría encadenada y notificación al cliente
   por correo.
4. **Cero datos de tarjeta en el servidor**: ni en logs, ni en base, ni en respuestas
   que viajen al navegador.

## 2. No-objetivos

- **No** se sustituye Flow.cl: el camino del Estudio que ya funciona con Flow se
  mantiene (el sub-proyecto de cotizaciones con Invoice Ninja, `2026-10-13`, decide
  si un cobro puntual se va por Webpay, por Flow o por transferencia). El driver
  Flow queda como **futuro** sin abstracción común en este spec.
- **No** se implementa POS físico, datáfono, ni pagos en efectivo.
- **No** se hace captura manual de tarjeta, ni almacenamiento de tarjetas en vaults
  propios (Stripe Customer + SetupIntent será decisión D3).
- **No** se agregan suscripciones recurrentes a Webpay (Webpay Plus no las soporta
  nativamente; recurrencia se cubre solo con Stripe Subscriptions, ver D2).
- **No** se aceptan pagos con criptomonedas, ni con métodos locales (Khipu, Mach,
  Webpay OneClick/Mall) en este sub-proyecto. La capa de abstracción los deja
  enchufables como drivers a futuro (D5).
- **No** se modifica el portal público (Blade) más allá de, si se decide en
  §12 D1, una pantalla de «Resultado del pago» con URL firmada.
- **No** entra el modelo de IA, ni la generación de logos, ni el asistente n8n: este
  sub-proyecto es solo pagos.
- **No** se aplican migraciones automáticamente a producción
  (`MigracionesNoSeAplicanSolasEnProduccionTest`); se genera el SQL con
  `make migraciones-sql` y César lo aplica a mano.
- **No** se crea un canal de soporte nuevo ni un sub-equipo de billing: las
  operaciones de pago se gestionan desde Filament con Shield (`super_admin`
  exclusivamente, ver §8.3), y la atención al cliente usa el formulario
  `/contacto` ya existente.

## 3. Alcance del spec

| # | Subtema | Estado |
|---|---|---|
| 3.1 | Capa de abstracción `PaymentService` con interfaz común y dos drivers | en diseño |
| 3.2 | `WebpayDriver` (Transbank REST) | en diseño |
| 3.3 | `StripeDriver` (cliente HTTP, **no** el SDK oficial) | en diseño (justificado §11) |
| 3.4 | Webhooks firmados para ambos proveedores | en diseño |
| 3.5 | Tablas `payments` y `refunds` con invariantes y cifrado selectivo | en diseño |
| 3.6 | Integración con pedidos de Estudio (cuando aplique, ver D6) | en diseño |
| 3.7 | Reembolsos totales y parciales desde Filament | en diseño |
| 3.8 | UI cliente: inicio del pago, redirección a la pasarela, vuelta | en diseño |
| 3.9 | UI operador: listado, detalle, reembolso, reintento | en diseño |

## 4. Arquitectura en una pantalla

```
                Cliente (navegador)
                       │
       ┌───────────────┼──────────────────────────────────┐
       │ /pagos/iniciar                                │
       │ (Livewire o Inertia)                           │
       │                                               │
       │ POST /pagos/iniciar {provider, amount,         │
       │                       currency, intent_type,   │
       │                       idempotency_key}         │
       │            │                                  │
       │            ▼                                  │
       │   PaymentService::createIntent()              │
       │            │                                  │
       │            ├──► WebpayDriver ──► Transbank     │
       │            │   initTransaction(amount,         │
       │            │     buyOrder, returnUrl)          │
       │            │   ◄── token + redirectUrl          │
       │            │                                  │
       │            └──► StripeDriver ──► Stripe        │
       │                PaymentIntents.create()         │
       │                ◄── client_secret                │
       │            │                                  │
       │            ▼                                  │
       │   payment row {status=pending,                 │
       │                  provider_intent_id,           │
       │                  idempotency_key}              │
       │            │                                  │
       │            ▼                                  │
       │   201 {redirect_url?, client_secret?,           │
       │        payment_id}                             │
       │                                               │
       │ Si Webpay: cliente redirigido a                │
       │   https://webpay3g.transbank.cl/...token       │
       │   Paga fuera de Hefesto (PCI).                 │
       │ Si Stripe: Stripe Elements en el cliente       │
       │   confirma con client_secret.                  │
       │                                               │
       │ Webpay retorna a /pagos/retorno/webpay?token=… │
       │   (Lee token, no amount/status: el              │
       │    webhook es la verdad.)                       │
       │ Stripe vuelve a /pagos/retorno/stripe?…         │
       │   (Lectura ligera: redirect a                   │
       │    /pagos/resultado/{id}.)                      │
       │                                               │
       │  Pasarela notifica por webhook                  │
       │            │                                  │
       │            ▼                                  │
       │   POST /pagos/webhook/webpay   (sin sesión,     │
       │        o                          sin CSRF,     │
       │   POST /pagos/webhook/stripe    firma validada)│
       │            │                                  │
       │            ▼                                  │
       │   WebhookController (por proveedor)             │
       │      Verificar firma primero (401 si falla)     │
       │      Confirmar en BD (idempotente por           │
       │        provider_intent_id)                      │
       │      Cambiar estado del payment                 │
       │      Anexar a portal_audit (cadena)             │
       │      200 OK                                    │
       └───────────────────────────────────────────────┘
```

### 4.1 Componentes

| Pieza | Trabajo | Dónde |
|---|---|---|
| `App\Payments\PaymentService` | Fachada: `createIntent`, `confirm`, `cancel`, `refund`, `getStatus`; delega al driver por `provider`; garantiza idempotencia | nuevo, `app/Payments/PaymentService.php` |
| `App\Payments\Contracts\PaymentDriver` | Interfaz común: `createIntent`, `capture`, `refund`, `getStatus`, `verifyWebhook` | nuevo, `app/Payments/Contracts/PaymentDriver.php` |
| `App\Payments\Drivers\WebpayDriver` | Driver Webpay Plus vía `Http::post` directo a Transbank (sin SDK, ver §11) | nuevo |
| `App\Payments\Drivers\StripeDriver` | Driver Stripe vía `Http::post`/`Http::get` directo (sin SDK, ver §11) | nuevo |
| `App\Payments\WebhookController` | Punto de entrada de webhooks: verifica firma primero, idempotente por `provider_intent_id`, registra en `portal_audit` | nuevo, `app/Http/Controllers/Pagos/WebhookController.php` |
| `App\Payments\IniciadorDePago` | Job/colada que crea el intent y devuelve la URL de redirección o el `client_secret` (si Transbank se demora, el job lo absorbe) | nuevo |
| `App\Payments\RefundService` | Reembolsos totales y parciales; regla de negocio en el modelo (§7.2) | nuevo |
| `App\Models\Payment` | Eloquent: invariantes (no borrar `succeeded`, idempotencia), `casts`, scopes | nuevo |
| `App\Models\Refund` | Eloquent: invariantes (no refund sin payment válido) | nuevo |
| `App\Policies\PaymentPolicy` | Shield 4.2 + métodos propios (`viewAny`, `view`, `refund`) | nuevo, `app/Policies/PaymentPolicy.php` |
| `App\Filament\Resources\PaymentResource` | Listado + detalle para `super_admin`; reembolso desde la ficha | nuevo |
| `App\Http\Middleware\ValidarFirmaDeWebhook` | Componente común a los dos endpoints: valida firma por proveedor, aborta 401 sin log | nuevo |
| `config/pagos.php` | Configuración por driver (URL base, llaves, modo) | nuevo |

## 5. Modelo de datos

### 5.1 `payments` (un intento de pago)

Prefijo `payments_` para no chocar. **Sin datos personales del cliente más allá del
id de la cuenta** (cualquier `user_id` se resuelve a `User`, no a un nombre/email en
la fila). El `client_id` que devuelve Transbank o el `customer_id` de Stripe se
guardan como referencia opaca.

| columna | tipo | notas |
|---|---|---|
| `id` | bigint PK | |
| `uuid` | char(36) **unique** | referencia interna, nunca el id (idem patrón plantillas) |
| `user_id` | FK null → users, **restrict** (no `cascade`) | puede ser null en pagos invitados (D6) |
| `payable_type` | string(60) | polimórfica: `studio_request`, `plan_subscription`, `other` (futuro) |
| `payable_id` | bigint null | el id del modelo al que se aplica el pago |
| `provider` | string(16) | enum PHP `ProveedorDePago` (`webpay`, `stripe`) |
| `provider_intent_id` | string(80) **unique** | `token_ws` (Transbank) o `pi_…` (Stripe) |
| `status` | string(16) default `pending` | enum PHP `EstadoDePago` (`pending`, `succeeded`, `failed`, `refunded`, `cancelled`, `partially_refunded`) |
| `amount` | unsigned bigint | **en la unidad mínima** (centavos CLP o centavos USD) — sin decimales, sin float, sin errores de redondeo |
| `currency` | string(3) | `CLP` o `USD` |
| `idempotency_key` | char(36) **unique** | la que envía el cliente; nuestro `Uuid::v4()` por defecto |
| `raw_request` | text null | cuerpo EXACTO enviado a la pasarela, cifrado (cast `EncryptedSeguro`) |
| `raw_response` | text null | cuerpo EXACTO recibido, cifrado; **se borra tras 30 días** (job) |
| `failure_code` | string(40) null | código de la pasarela (ej. Transbank `-1`, Stripe `card_declined`) |
| `failure_message` | string(500) null | mensaje **de la pasarela** (corto y literal, lo que muestra la pantalla `/pagos/resultado`); nunca texto nuestro. Tope 500 por longitud máxima de Stripe `decline_code` + `message` y por el equivalente en español de Transbank |
| `created_at` | timestamp | |
| `confirmed_at` | timestamp null | momento del webhook que confirma |
| `expires_at` | timestamp null | límite de la pasarela (Transbank 30 min) |

Índices: `unique(uuid)`, `unique(provider_intent_id)`, `unique(idempotency_key)`,
`index(user_id, created_at)`, `index(payable_type, payable_id)`, `index(status, created_at)`.

Barreras en el modelo (no en la policy; el `Gate::before` de Shield se la salta —
`.ai/rules/policies.md`):

- `deleting` devuelve `false` si `status ∈ {succeeded, refunded, partially_refunded}`.
- `updated_at` no se modifica nunca: el modelo tiene `const UPDATED_AT = null` y
  `saving` lo ignora; los cambios de estado se anotan por `confirmed_at`/`refunded_at`.
- `saving` rechaza `amount <= 0` y `currency` fuera del enum.
- `provider_intent_id` inmutable una vez fijado.

### 5.2 `refunds` (un reembolso, total o parcial)

| columna | tipo | notas |
|---|---|---|
| `id` | bigint PK | |
| `uuid` | char(36) **unique** | |
| `payment_id` | FK restrict | la FK es **restrict**: no se borra el payment con refunds pendientes (barrera) |
| `amount` | unsigned bigint | en la unidad mínima; suma de refunds por payment ≤ `payment.amount` (verificado en `saving`) |
| `currency` | string(3) | igual a la del payment (verificado en `saving`) |
| `status` | string(16) default `pending` | `pending`, `succeeded`, `failed` |
| `provider_refund_id` | string(80) null **unique** | `null` mientras no se envía a la pasarela |
| `reason` | string(40) | `requested_by_customer`, `duplicate`, `fraudulent` (enum de Stripe); en Webpay se traduce a un texto libre (Transbank no tiene enum) |
| `reason_notes` | text null | notas internas; cifradas (`EncryptedSeguro`) si contienen PII |
| `actor_user_id` | FK null → users | quién pidió el reembolso; `null` para reembolsos automáticos (webhook) |
| `created_at` | timestamp | |
| `processed_at` | timestamp null | |

Índices: `unique(uuid)`, `unique(provider_refund_id)`,
`index(payment_id, created_at)`, `index(status, created_at)`.

Regla de invariante en `Refund::saving`: la suma de `amount` de refunds `succeeded`
de un mismo `payment_id` no puede superar `payment.amount` (DB-level: trigger o
comprobación en `saving` + `RefundSumTest`). Si se intenta, lanza
`SumaDeRefundsExcedeElPago`.

### 5.3 `payment_events` (bitácora append-only de la pasarela, no datos de la persona)

Una fila por cada `webhook` recibido o por cada respuesta del driver. Cifrada en
cuerpo si trae PII; `data` json con identificadores opacos. Igual patrón que
`portal_audit` (HMAC encadenado) cuando se decida en §12 D7.

| columna | tipo | notas |
|---|---|---|
| `id` | bigint PK | |
| `payment_id` | FK restrict | |
| `kind` | string(32) | `webhook`, `intent_creation`, `refund_creation`, `status_check` |
| `provider_event_id` | string(80) null | `id` del webhook (Stripe) o `token_ws` repetido (Transbank) |
| `signature_ok` | bool | si la firma del webhook pasó (false = posible intento de fraude) |
| `data` | json | lo que se puede mirar sin exponer a nadie (ids, estados, montos) |
| `body` | text null | cuerpo EXACTO, cifrado (`EncryptedSeguro`); se borra tras 30 días |
| `received_at` | timestamp(6) | |
| `prev_hash` | char(64) null | encadenado (mismo patrón que `portal_audit`, `prev_hash = HMAC(prev | kind | data | received_at)`) |
| `hash` | char(64) **unique** | |

Índices: `unique(hash)`, `index(payment_id, received_at)`, `index(provider_event_id)`.

## 6. Interfaces (rutas, controladores, jobs)

### 6.1 Rutas

| Ruta | Middleware | Nombre |
|---|---|---|
| `POST /pagos/iniciar` | `web`, `auth`, `throttle:pagos-iniciar`, `verified` (mismo requisito que `/app`), CSRF (vía `web`) | `pagos.iniciar` |
| `GET /pagos/retorno/webpay` | `web` sin sesión, throttle, sin-cache | `pagos.retorno.webpay` |
| `GET /pagos/retorno/stripe` | `web` sin sesión, throttle, sin-cache | `pagos.retorno.stripe` |
| `GET /pagos/resultado/{payment}` | `web` con `auth`, `signed:relative` (alternativa), throttle, sin-cache | `pagos.resultado` |
| `POST /pagos/webhook/webpay` | **fuera de `web`** (ver §8.2), `throttle:pagos-webhook`, `ValidarFirmaDeWebhook:webpay` | `pagos.webhook.webpay` |
| `POST /pagos/webhook/stripe` | **fuera de `web`**, `throttle:pagos-webhook`, `ValidarFirmaDeWebhook:stripe` | `pagos.webhook.stripe` |
| `POST /pagos/{payment}/reembolsar` | `web`, `auth`, `throttle:pagos-reembolso`, `policy:refund,Payment`, CSRF | `pagos.reembolsar` |

Las rutas `/pagos/webhook/*` **no** pasan por `VerifyCsrfToken` (el grupo `web` lo
incluye) — van en un archivo `routes/pagos-webhook.php` cargado desde
`bootstrap/app.php` con su propio grupo `webhook` que monta solo lo necesario
(ver §8.2). Esto es el mismo patrón que `routes/maquetas.php`, que tampoco va en
`web`.

### 6.2 Controladores

| Controlador | Trabajo |
|---|---|
| `Pagos\IniciarPagoController` | Recibe `{provider, amount, currency, payable_type, payable_id, idempotency_key?}`, valida con `IniciarPagoRequest` (FormRequest), llama `PaymentService::createIntent()`, persiste el payment en `pending`, devuelve `{redirect_url, client_secret?, payment_id}` (Inertia/Filament, JSON) |
| `Pagos\RetornoWebpayController` | Recibe `?token=…`, NO lee `status`/`amount` del query, llama `PaymentService::getStatus(provider_intent_id=token)` (un `GET` a Transbank), muestra pantalla «Estamos confirmando tu pago con Transbank…» y deja que el webhook cambie el estado (patrón `FlowReturnController::volver`) |
| `Pagos\RetornoStripeController` | Recibe los parámetros de retorno de Stripe, no lee `payment_intent`/`status` (los lee la pasarela, no el cliente), redirige a `/pagos/resultado/{payment}` con sesión |
| `Pagos\ResultadoController` | Muestra estado final: `pending` → «esperando…», `succeeded` → éxito, `failed` → fracaso con `failure_message` |
| `Pagos\WebhookController` | Único punto de entrada; elige driver por parámetro de ruta; verifica firma, actualiza payment, registra evento (cifrado si trae PII), encola job de notificación al cliente |
| `Pagos\ReembolsoController` | Recibe `{amount?, reason, reason_notes?}`, llama `RefundService::create()`, despacha `ProcesarReembolso` (ShouldQueue) |

### 6.3 Jobs

- `App\Jobs\Pagos\ProcesarReembolso` (ShouldQueue, `tries=5`, `backoff=[30, 60, 300, 600, 1800]`):
  llama al driver; si falla con 5xx, reintenta; si es 4xx, marca `failed` y notifica a César.
- `App\Jobs\Pagos\NotificarPagoResultado` (ShouldQueue, `tries=3`): envía correo al
  cliente cuando el estado pasa a `succeeded` o `failed`; usa `Mail\PlantillaPagoResultado`
  y el `MAIL_FROM` existente; **nunca** muestra el número de tarjeta (no lo tenemos).
- `App\Jobs\Pagos\PurgarCuerposCifrados` (ShouldQueue, diario): `UPDATE payments SET raw_response = NULL WHERE confirmed_at < now() - 30 days` y análogo en `payment_events.body`. Conserva los `data` json (sin PII) para trazabilidad.
- `App\Jobs\Pagos\ExpirarIntent` (ShouldQueue, cada 5 min): marca `failed` los
  `payments` con `status = 'pending'` y `expires_at < now()` (Transbank caduca a
  30 min; Stripe, a 24 h por defecto).

### 6.4 Interfaz del driver (PHP)

```php
namespace App\Payments\Contracts;

use App\Models\Payment;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\DTOs\StatusResult;
use App\Payments\Exceptions\PaymentException;

interface PaymentDriver
{
    public function provider(): string; // 'webpay' | 'stripe'

    /**
     * Crea un intent. Driver debe:
     * - aceptar CreateIntentRequest con amount (en unidad mínima), currency,
     *   buyOrder/idempotencyKey, returnUrls, metadata
     * - POST a la pasarela
     * - devolver CreateIntentResult con providerIntentId y (según proveedor)
     *   redirectUrl o clientSecret
     * - lanzar PaymentException con código legible al cliente si la pasarela
     *   rechaza con 4xx
     */
    public function createIntent(CreateIntentRequest $request): CreateIntentResult;

    /**
     * Captura (Transbank: la confirmación llega por webhook, este método puede
     * no hacer nada; Stripe: capturar PaymentIntent autorizado).
     */
    public function capture(Payment $payment, ?int $amount = null): StatusResult;

    /**
     * Reembolso total o parcial. Si el driver no soporta parcial, lanzar
     * RefundNoSoportado.
     */
    public function refund(Payment $payment, RefundRequest $request): RefundResult;

    /**
     * Consulta el estado en la pasarela (no en nuestra BD). Útil para el
     * endpoint de retorno y para reconciliación.
     */
    public function getStatus(Payment $payment): StatusResult;

    /**
     * Verifica la firma del webhook entrante. Devuelve el payload ya validado
     * (array) o lanza WebhookFirmaInvalida (que el middleware traduce a 401).
     */
    public function verifyWebhook(string $rawBody, array $headers): array;
}
```

## 7. Reglas de negocio y casos de borde

### 7.1 Reglas del modelo

- `Payment::succeeded()` es **terminal** (no se modifica a `refunded`/`cancelled`; un
  pago exitoso se reabre con un `Refund`).
- `Payment::refund()` total (`amount == payment.amount`) → `status = 'refunded'`.
  Parcial → `status = 'partially_refunded'`. Cancelación antes de confirmación → `cancelled`.
- `Refund::saving` rechaza: amount ≤ 0, currency distinto al del payment, suma de
  refunds `succeeded` del mismo `payment_id` > `payment.amount` (con
  `DB::transaction` para validar contra la suma real, no la cacheada).
- `Payment::creating` rechaza: provider fuera del enum, currency ∉ {CLP, USD}, o
  un payment con el mismo `payable_type`+`payable_id`+`provider` ya `succeeded`
  para ese `user_id` (un plan no se cobra dos veces por accidente — esta
  verificación es por `EXISTS`, no por UNIQUE, porque un mismo pedido del Estudio
  puede generar varios intentos `failed` antes del bueno).

### 7.2 Casos de borde

| Caso | Comportamiento |
|---|---|
| **Webhook duplicado** | Mismo `provider_event_id` o mismo `provider_intent_id`: idempotente por `payments.provider_intent_id` UNIQUE. Se procesa una vez; el segundo responde 200 sin tocar nada y se cuenta en `payment_events` con `signature_ok=true, kind='webhook'`. |
| **Webhook fuera de orden** (Transbank envía `failed` antes que el `GET /rswebpay` del retorno) | El estado más reciente por timestamp del proveedor gana; en la práctica ambos caen al mismo `failed`. Se anota cada uno en `payment_events`. |
| **Timeout del redirect** (el usuario cierra la pestaña) | El payment queda `pending` con `expires_at`. `ExpirarIntent` lo marca `failed` tras el límite. No se muestra error al usuario (no hay nadie mirando). |
| **Usuario cierra la pestaña antes del redirect** | Idem; `pending` → `failed` por expiración; idempotente con el caso anterior. |
| **Reembolso idempotente** (operador hace clic dos veces) | `Refund::creating` rechaza si ya existe un refund `succeeded` con la misma `(payment_id, amount, reason)`; segundo clic → 422 con mensaje. |
| **Cambio de moneda** | El driver rechaza: `WebpayDriver` solo CLP, `StripeDriver` solo USD. La validación vive en el driver, no en el modelo, para que un día Khipu (CLP) o Mercado Pago (USD/CLP/MXN) sea otro driver sin tocar `Payment`. |
| **Webhook con firma inválida** | 401 sin loggear el body; se anota `payment_events` con `signature_ok=false` y `data={reason:'invalid_signature'}` para detectar intentos. |
| **Webhook con firma válida pero evento duplicado** (Stripe reenvía el mismo `evt_…` por canal de retry) | 200 sin tocar estado (idempotente por `provider_event_id`). |
| **Pasarela caída al crear intent** | `PaymentService::createIntent` lanza `PasarelaNoDisponible`; el controller devuelve 503 con mensaje. El payment NO se crea (la fila es la evidencia del intento: si la pasarela aceptó, hay fila; si no, no). |
| **Cliente sin verificar correo** | Mismo requisito que `/app`: el middleware `verified` ya está en la pila. Sin verificar, no hay `/pagos/iniciar`. |
| **Pago invitado** (D6) | `user_id` queda null; el driver recibe `metadata.user_email` (cifrado) y Stripe manda el recibo a esa dirección. El webhook debe resolver el payment sin `user_id` (busca por `provider_intent_id` UNIQUE, no por sesión). |

## 8. Seguridad

### 8.1 Verificación de firma de webhooks

**Primero la firma, después cualquier log del body.** El middleware
`ValidarFirmaDeWebhook` envuelve el controlador, llama a
`$driver->verifyWebhook($rawBody, $headers)`, y si lanza, responde 401 con
`WWW-Authenticate: Signature` y registra `payment_events` con `signature_ok=false`
y `data={reason, ip, headers_stripped}` (cabeceras, **no body**).

| Proveedor | Algoritmo | Cabecera |
|---|---|---|
| **Stripe** | HMAC-SHA256 con `STRIPE_WEBHOOK_SECRET`; comparación con `hash_equals` (tiempo constante); tolerancia de 5 minutos contra `Stripe-Timestamp` (replay) | `Stripe-Signature: t=…,v1=…` |
| **Webpay Plus** | RSA-SHA256 sobre `token_ws`; Transbank publica el certificado de prueba y producción; la firma se valida con `openssl_verify`; en **integración** el certificado es fijo (publicado por Transbank); en **producción** se descarga de `https://webpay3g.transbank.cl/webpayserver/api/v1.0/certs/`. Mismo `openssl_verify`. | Firma en el cuerpo XML, no en cabecera |

Comparación con tiempo constante en **ambos** drivers: `hash_equals` para Stripe,
un wrapper propio de `hash_equals` que opera sobre el resultado de
`openssl_verify($data, $signature, $pubkey, OPENSSL_ALGO_SHA256)` y compara con
`0|1` con `hash_equals` para que la rama no leake timing.

### 8.2 Exclusión de CSRF (decisión clave)

El grupo `web` de Laravel aplica `VerifyCsrfToken` a **toda** ruta que registre, y
esa verificación no se desactiva por middleware (es un guardia, no un middleware
configurable). Hay tres caminos:

1. **`ValidateCsrfToken::except(['pagos/webhook/*'])`** — funciona pero abre un
   boquete **global** en `app/Http/Middleware/VerifyCsrfToken.php` (que hoy no
   existe en este repo, ver `bootstrap/app.php`).
2. **Ruta sin `web`**, con su propio grupo (`webhook`): `EncabezadosPorWebhook`,
   `ValidarFirmaDeWebhook`, `throttle:pagos-webhook`, sin sesión, sin CSRF. **Este
   es el patrón que se elige**: mismo que `routes/maquetas.php` y `routes/sitio.php`
   (que tampoco van en `web` por motivos equivalentes).
3. **Middleware `withoutMiddleware(['web'])` ruta a ruta** — explícito pero
   propenso a olvidos en un proyecto donde las rutas nacen del molde.

Se elige (2). El grupo `webhook` se declara en `bootstrap/app.php`:

```php
$middleware->group('webhook', [
    EncabezadosPorWebhook::class,
    ValidarFirmaDeWebhook::class, // resuelve el driver por la ruta
    'throttle:pagos-webhook',
]);
```

Y `routes/pagos-webhook.php` (cargado en `bootstrap/app.php` con
`Route::group([], base_path('routes/pagos-webhook.php'))` como `maquetas.php`):

```php
Route::middleware('webhook')->group(function (): void {
    Route::post('/pagos/webhook/webpay', [WebhookController::class, 'webpay'])
        ->name('pagos.webhook.webpay');
    Route::post('/pagos/webhook/stripe', [WebhookController::class, 'stripe'])
        ->name('pagos.webhook.stripe');
});
```

`ValidarFirmaDeWebhook` recibe el nombre de la ruta y resuelve el driver por
inyección en el container (`Route::currentRouteName()` → `PaymentService::driverFor($provider)`).

### 8.3 PCI: lo que NUNCA entra al servidor

| Dato | Quién lo tiene |
|---|---|
| PAN (número de tarjeta) | Solo Stripe.js (cliente) o Transbank (Webpay redirige) |
| CVV | Solo Stripe.js o Transbank |
| Fecha de expiración | Solo Stripe.js o Transbank |
| Nombre del titular | Solo Stripe.js o Transbank (Stripe Elements lo pide) |
| `payment_method` completo de Stripe | Solo Stripe.js; el servidor recibe `pm_…` (id) o el `payment_intent` que lo usa |

**Lo que el servidor recibe y guarda**: id del intent (`pi_…` / `token_ws`), monto,
moneda, estado, metadatos (email cifrado si es invitado, `payable_type`+`payable_id`).
**Lo que el servidor NUNCA hace**: recibir el `payment_method.card`, almacenarlo,
loggearlo, devolverlo en JSON, o pasarlo al navegador. Un test E2E de seguridad
intenta enviar `card[number]=4242424242424242` a `/pagos/iniciar` y a
`/pagos/webhook/stripe`; ambos deben rechazarlo con 4xx sin loggear el body
(`ServidorNuncaRecibeDatosDeTarjetaTest`).

### 8.4 IDOR (un usuario solo ve sus pagos)

- `Pagos\ResultadoController` resuelve `{payment}` con la **firma** (`signed:relative`)
  o con `user_id === $request->user()->id`; un uuid de otro usuario → 404.
- `Pagos\ReembolsoController` exige el permiso `refund_payment` (Shield), no un
  IDOR por recurso.
- `Pagos\WebhookController` no conoce al usuario (es un webhook); usa
  `payments.provider_intent_id` (UNIQUE) como única clave.
- `PaymentPolicy::view` exige `$user->id === $payment->user_id` o el permiso
  `view_any_payment` (operador). Lo mismo para `Refund`.

### 8.5 Rate-limit en webhook

| Clave | Techo | Razón |
|---|---|---|
| `pagos-webhook` global | 60/min | frena abuso desde una IP desconocida |
| `pagos-webhook` por IP | 60/min | frena martilleo |
| IPs en allowlist | Webpay desde rangos de Transbank; Stripe desde rangos documentados | se documenta en §10, no se usa para rate-limit (falsos negativos rompen la integración); se usa para **logging** de la IP de origen (no se permite, ver §8.6) |

### 8.6 Log sin secretos

- Los `PaymentService::*` y los drivers usan `Log::info('pagos.intent.created', ['payment_id' => …])`.
  Nunca `['body' => $rawRequest]`.
- `Log::channel('payments')` es un canal dedicado en `config/logging.php` con
  formato sin payloads (formato: `{timestamp, level, message, context: {payment_id, provider, kind}}`).
- Las variables de entorno (`STRIPE_WEBHOOK_SECRET`, `WEBPAY_API_KEY`) no se
  loggean ni en caso de error: la excepción captura el mensaje de la pasarela,
  no la clave.

### 8.7 `raw_response` cifrado y con TTL

`raw_response` lleva el cuerpo **EXACTO** que devolvió la pasarela, que puede
contener PII (dirección de email, último dígito de tarjeta, nombre de la
pasarela en el `metadata`). Cifrado en reposo con `EncryptedSeguro`; **borrado
tras 30 días** por el job `PurgarCuerposCifrados`. Los `data` json del
`payment_events` (sin PII) se conservan indefinidamente como trazabilidad
técnica.

## 9. Accesibilidad (WCAG 2.2 AA)

- **`/pagos/resultado/{id}`**: pantalla de Blade con un único `<h1>`, foco visible
  (skill `blade-livewire-design` y `.ai/rules/cabeceras-y-csp.md`), área táctil
  ≥ 44×44 px, contraste 4,5:1 en claro y oscuro, sin CAPTCHA visual sin
  alternativa (no usamos CAPTCHA en este flujo). Estados: `pending` (cargando,
  `aria-live="polite"` con texto «Estamos confirmando tu pago con Transbank /
  Stripe…»), `succeeded` («Pago confirmado · ID: … · Monto: …», enlace a
  `/app/mi-sistema` o a la ruta del `payable_type`), `failed` (con el
  `failure_message` de la pasarela, enlace a reintentar, **nunca** con tono
  culpabilizante).
- **`/pagos/iniciar`**: si es Livewire, radiogroup con `wire:model.live` para
  provider; campo `amount` con `<label>` asociado; errores con `aria-describedby`
  y `aria-invalid`. Si es Inertia (D1), mismas reglas con `inertia-react-design`.
- **Stripe Elements**: la librería ya cumple WCAG 2.2 AA en el iframe (anunciado
  como tal por Stripe); el `<label>` que lo envuelve debe ser programático.
- **Webpay (redirect)**: la pantalla de retorno es la única que Hefesto pinta en
  ese momento, y es de «esperando…» (no un formulario); no hay requisitos
  adicionales de a11y.
- **Verificación**: axe (`wcag2a`→`wcag22aa`) en claro y oscuro en
  `/pagos/iniciar`, `/pagos/resultado/{id}` y la pantalla de retorno; recorrido
  por teclado completo (tab, shift+tab, enter, escape).

## 10. Despliegue

### 10.1 Variables de entorno

| Variable | Origen | Uso |
|---|---|---|
| `STRIPE_SECRET_KEY` | SOPS | `StripeDriver` (`Authorization: Bearer sk_…`); **nunca** `STRIPE_SECRET_KEY` en `VITE_*` ni en el cliente |
| `STRIPE_PUBLISHABLE_KEY` | `.env` | va al cliente (es pública por diseño) |
| `STRIPE_WEBHOOK_SECRET` | SOPS (rotada con `STRIPE_WEBHOOK_SECRET_PREVIOUS` durante la transición) | `StripeDriver::verifyWebhook` |
| `WEBPAY_COMMERCE_CODE` | SOPS | `WebpayDriver` (lo da Transbank al comercio habilitado) |
| `WEBPAY_API_KEY` | SOPS | `WebpayDriver` (secret compartido con Transbank) |
| `WEBPAY_ENVIRONMENT` | `.env` | `integration` (certificado fijo) o `production` (cert descargado) |
| `WEBPAY_CERTIFICATE_URL` | constante en código (no se configura) | `https://webpay3g.transbank.cl/webpayserver/api/v1.0/certs/` |
| `CURRENCY_DEFAULT` | `.env` | `CLP` por defecto; un driver explícito por moneda |

En `.env.example` aparecen **comentadas** (regla del repo, §8.7). La generación
del `.env` real se hace con `make env` y SOPS; ningún valor de plantilla en
versionado.

### 10.2 sops y rotación

- Las claves viven cifradas con SOPS en `secretos/hefesto-portal.sops.yaml` (mismo
  flujo que el resto del proyecto; sin claves en `.env` versionado).
- Rotación: `STRIPE_WEBHOOK_SECRET_PREVIOUS` mantiene la clave anterior 24 h
  durante una rotación; `StripeDriver::verifyWebhook` acepta cualquiera de las
  dos. Pasada la ventana, la anterior se descarta.

### 10.3 IPs en allowlist (solo para observabilidad)

Stripe publica los rangos de IP de sus webhooks en
`https://stripe.com/docs/ips`. Webpay no publica rangos exactos, pero la IP de
origen **no se usa para nada** que rompa la integración; queda solo en
`payment_events.data.observed_ip_hash` (HMAC con `app.key`) para detectar
anomalías, no como filtro.

### 10.4 Claves de Transbank (producción)

El comercio **debe** estar habilitado por Transbank para producción (`WEBPAY_ENVIRONMENT=production`):
sin esa habilitación, `WebpayDriver::createIntent` falla con `ComercioNoHabilitado`
(401 desde Transbank). El arranque de producción (`AppServiceProvider::boot` →
`ArranqueDeProduccion::comprobar()`) rechaza la variable vacía o con el valor
de plantilla.

## 11. Dependencias nuevas

### 11.1 `transbank/transbank-sdk` — **DESCARTADO**

El SDK oficial de Transbank para PHP existe pero **no se mantiene activamente**
(última release estable: 1.x, sin commits frecuentes; comunidad reporta
problemas de compatibilidad con PHP 8.4 y Laravel 13). La API REST de Transbank
es estable y está bien documentada
(`https://transbankdevelopers.cl/documentacion/webpay-plus`), y la firma se
valida con `openssl_verify` (incluido en PHP). **Decisión**: **no** agregar
`transbank/transbank-sdk`; el driver es HTTP directo con
`Illuminate\Support\Facades\Http`.

### 11.2 `stripe/stripe-php` — **DESCARTADO**

El SDK oficial de Stripe para PHP está bien mantenido y soporta Laravel.
**Pero**: este proyecto ya tiene `Http` con `Guzzle` debajo; agregar el SDK es
otra capa que mantener y otro sitio donde las claves pueden filtrarse (el SDK
tiene su propia configuración). El driver Stripe es **HTTP directo** contra
`https://api.stripe.com/v1/`. Justificación: el endpoint de creación de
PaymentIntent son 4–5 líneas, y el de reembolso otras 4–5; el código que se
escribe es trivial y se audita línea por línea, mientras que el SDK es opaco.

Si en el futuro hay webhooks que crezcan en complejidad (múltiples eventos
`invoice.*`, `customer.*`, `payout.*`), se reevalúa. Por ahora, **no**.

### 11.3 `spatie/laravel-data`

Ya está en `composer.json` (`spatie/laravel-data` ^4.23). Se usa para los DTOs
de la capa de pagos: `CreateIntentRequest`, `CreateIntentResult`, etc.
Tipos generados por `npm run types:generate` (no hay DTOs en JS en este
spec, pero si alguna pantalla del flujo se hace en Inertia en D1, los
tipos deben venir del transformer, nunca a mano — `.ai/rules/frontend-y-assets.md` y
`CLAUDE.md`).

## 12. Decisiones abiertas para César

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D1 | UI cliente: ¿Livewire o Inertia? | (a) Livewire + Blade (coherente con `/app`, sin React); (b) Inertia + React (consistente con el resto de `/app`); (c) mixto: Iniciar Inertia, Resultado Blade | **(c)**: el retorno y el resultado son páginas de estado (Blade, sin estado complejo); el Iniciar sí puede ser Inertia para reutilizar el formulario de planes. **Pendiente de la enmienda de reglas del spec 2026-10-10** |
| D2 | Recurrencia | (a) Stripe Subscriptions para planes mensuales; (b) solo pagos puntuales; (c) Webpay OneClick (futuro driver) | **(b) en este sub-proyecto**, (a) en fase 2 con un spec propio. Webpay OneClick requiere Mall y no entra acá |
| D3 | Guardar método de pago (Stripe SetupIntent) | (a) sí, para que el cliente no reescriba su tarjeta; (b) no, siempre se pide la tarjeta | **(b)**: menos superficie, sin datos persistidos que auditar. Si (a), el `customer_id` de Stripe se guarda cifrado |
| D4 | Reembolso parcial en Webpay | (a) no (Webpay Plus no soporta parcial nativo, hay que hacer `refund` por monto + reversa del resto); (b) sí, vía anulación parcial de Transbank | **(a)**: la API de reembolso parcial de Webpay Plus no es estable; anulación total + reintento del cliente con monto menor. Documentado como limitación |
| D5 | Drivers futuros | (a) dejar la interfaz `PaymentDriver` lista para Khipu, Mercado Pago, etc.; (b) cerrar la interfaz a estos dos | **(a)**: el coste es bajo y la abstracción es lo único que evita reescribir el controller |
| D6 | Pago invitado | (a) solo usuarios autenticados; (b) también invitados (con `payable_type` que no requiera `user_id`) | **(a) en este sub-proyecto**: todo pago va contra un pedido de Estudio o una suscripción, ambos con `user_id` (la suscripción todavía no existe, D2) |
| D7 | Encadenar `payment_events` con HMAC | (a) sí, mismo patrón que `portal_audit`; (b) no, sin cadena | **(a)**: trazabilidad de pagos a lo largo del tiempo es Ley 21.719 (Art. 17, «registro de actividades de tratamiento»). El HMAC lo añade `Pagos\CadenaDeEventos` |
| D8 | Notificar al cliente por correo | (a) sí, `succeeded` y `failed`; (b) no (lo ve en la pantalla) | **(a)**: una copia en el correo sirve de resguardo si el usuario cierra el navegador |
| D9 | Política de expiración de intent | (a) usar la de la pasarela; (b) propio | **(a)**: Transbank 30 min, Stripe 24 h (configurable). El job `ExpirarIntent` lo respeta |
| D10 | Plan cobrable (primera fase) | (a) el plan actual del catálogo público; (b) un plan único de «alto nivel» | **(b)**: empezar con un único plan cobrable (el plan «anual» del catálogo, o un plan «único» para fines del piloto) reduce la superficie y permite verificar el camino completo antes de multiplicar |

## 13. Rendimiento

- **Creación de intent en < 300 ms server-side** (p95): un `Http::timeout(5)->post()`
  a Transbank (~80–150 ms) o Stripe (~100–200 ms), más la escritura en BD
  (~5 ms). Sin `ShouldQueue` en `createIntent` (la vuelta al cliente debe ser
  inmediata para que Stripe Elements abra o para que la redirección a Transbank
  salga ya). El job `IniciadorDePago` existe solo como **escape** si la pasarela
  se demora: tras 2 s, el controller encola el job y devuelve 202 con un
  `polling_url` (mismo patrón que `AltaEnvioController`).
- **Webhook encolado**: el handler de webhook actualiza el estado en BD
  directamente (transacción corta, < 50 ms), y encola `NotificarPagoResultado`
  y cualquier efecto colateral. La pasarela recibe 200 en menos de 100 ms
  (requisito de Stripe: si no, reintenta).
- **Ruta de resultado**: cacheable con ETag mientras el payment esté en `pending`
  (mismo `RespuestaPublica::conEtag` que el resto del sitio); al pasar a
  terminal, se invalida. `Cache::forget('pagos:resultado:{uuid}')` en
  `Payment::saved` cuando cambia `status`.

## 14. Estrategia de pruebas (Pest)

- **Unit (DTOs, drivers, servicios):**
  - `WebpayDriverTest`: `createIntent` arma la firma correctamente, `verifyWebhook` rechaza firma inválida con tiempo constante, `getStatus` mapea los códigos de Transbank.
  - `StripeDriverTest`: `createIntent` POST a `/v1/payment_intents` con `Idempotency-Key`, `verifyWebhook` rechaza firma inválida, `refund` con parcial.
  - `PaymentServiceTest`: la fachada respeta el driver por `provider`, idempotencia por `idempotency_key` (segundo intento con misma key → mismo `provider_intent_id`).
  - `RefundTest`: invariante de suma (`SumaDeRefundsExcedeElPago` cuando suma > `payment.amount`); moneda distinta al payment → rechazo.
  - `ValidarFirmaDeWebhookTest`: body firmado por Transbank pasa, body alterado falla, body sin firma falla, comparación de tiempo constante.

- **Feature (rutas + DB):**
  - `IniciarPagoTest`: 201 con `redirect_url` para Webpay, 201 con `client_secret` para Stripe; 422 sin verificar correo; 422 con `amount <= 0`; 429 al pasar el límite.
  - `WebhookStripeTest`: 200 con firma válida y estado actualizado; 200 idempotente con mismo `evt_…`; 401 con firma inválida; **NO se loggea el body** (assert sobre el log).
  - `WebhookWebpayTest`: 200 con firma RSA válida; 401 con firma alterada; 401 sin certificado.
  - `ReembolsoTest`: 201 con `amount == payment.amount` → `status = 'refunded'`; parcial → `partially_refunded`; idempotente; suma > payment.amount → 422.
  - `ServidorNuncaRecibeDatosDeTarjetaTest`: POST a `/pagos/iniciar` con `card[number]=4242…` → 422 sin tocar `raw_request` (no se guarda) y sin escribir el número en `payment_events.data`.
  - `IdorEnResultadoTest`: payment de otro usuario → 404.
  - `CsrfNoAplicaEnWebhooksTest`: POST a `/pagos/webhook/stripe` sin token CSRF → 200 (porque va por grupo `webhook`, no por `web`); POST a `/pagos/iniciar` sin token CSRF → 419.
  - `RfcDePurgarCuerposCifradosTest`: jobs viejos tienen `raw_response = NULL`; los nuevos, cifrado.
  - `RfcDeExpirarIntentTest`: payment con `expires_at` vencido → `failed`; `ExpirarIntent` corre cada 5 min.
  - `ModeloNoBorraPagoExitosoTest`: por efecto con `super_admin` (no por `can()`), `deleting` devuelve `false`.
  - `CumpleLimiteDeTasaEnWebhooksTest`: 61 requests/min desde la misma IP → 429.
  - `A11yTest` (Vitest + Playwright): foco visible, contraste, `aria-live` en el estado `pending`, recorrido por teclado.

- **E2E (Playwright, contra Docker local):**
  - Pago completo Webpay (con tarjeta de prueba Transbank `4051 8856 0044 6623`):
    redirige, paga en el iframe de Transbank, webhook cambia estado, resultado
    «Pago confirmado» visible.
  - Pago completo Stripe (con tarjeta de prueba `4242 4242 4242 4242`): Stripe
    Elements abre, confirma, webhook cambia estado, resultado «Pago confirmado».
  - Pago rechazado: tarjeta de prueba rechazada en Transbank / Stripe, resultado
    «Pago rechazado» con `failure_message` legible.
  - **ServidorNuncaRecibeDatosDeTarjetaTest E2E**: interceptar la petición al
    servidor (con `page.route`); intentar meter el número de tarjeta; el
    servidor no lo recibe (la respuesta es 4xx) y el número no aparece en
    ningún log de Caddy ni en `storage/logs/laravel.log`.

- **Frontend (Vitest):**
  - El formulario de inicio envía los campos correctos.
  - El estado `pending` actualiza el texto de `aria-live` cuando llega el webhook.

## 15. Plan de entrega (fases chicas, todo detrás de `feature:pagos` apagada)

| Fase | Entrega | Se puede mergear sola porque |
|---|---|---|
| F0 | Decisiones de la §12 cerradas; feature `pagos` en `config/features.php`; `config/pagos.php` con TODAS sus claves fijadas; `WEBPAY_*` y `STRIPE_*` comentadas en `.env.example` | no hay rutas nuevas |
| F1 | Migraciones (`payments`, `refunds`, `payment_events`), modelos con invariantes, factories, policies, Shield 4.2, `PaymentResource` en Filament (solo listado, sin acciones todavía), candados | panel solamente, feature apagada |
| F2 | `PaymentService`, `PaymentDriver`, `WebpayDriver` con su DTO y `Http` directo; `StripeDriver` con su DTO y `Http` directo; `PaymentServiceTest`, `WebpayDriverTest`, `StripeDriverTest` | sin superficie pública |
| F3 | `ValidarFirmaDeWebhook` + middleware, grupo `webhook` en `bootstrap/app.php`, `routes/pagos-webhook.php`, `WebhookController`; tests de firma y de idempotencia | sin superficie cliente |
| F4 | `IniciarPagoController` + `IniciarPagoRequest`, `ResultadoController` + `RetornoWebpayController` + `RetornoStripeController`, ruta `pagos.iniciar` y `pagos.resultado`; tests de feature | sin UI todavía |
| F5 | UI cliente (Blade o Inertia según D1); axe y recorrido por teclado; Vitest | idem F4 con la UX validada |
| F6 | `ReembolsoController` + `RefundService` + `ProcesarReembolso`, `NotificarPagoResultado`, `PurgarCuerposCifrados`, `ExpirarIntent`; tests de invariantes y de cola | idem F4 con el camino de reembolso |
| F7 | Integración con el primer flujo real (Estudio o plan único, D10), `payable_type` polimórfica; en producción, la `feature:pagos` se enciende con un comando artisan solo cuando el operador confirme comercio habilitado + claves | operación, no código |

Cada fase cierra con `tools/dev/test-aislado.sh pagos` (o `make test` cuando se
opere solo), `vendor/bin/pint --dirty --format agent`, `phpstan analyse` nivel 8,
`npm run types:check` si toca Inertia, y captura de pantalla del resultado de
pago en claro y oscuro cuando toque UI.

## 16. Riesgos

- **PCI scope creep**: cualquier camino que reciba datos de tarjeta del cliente
  requiere un AOC (Attestation of Compliance) y un SAQ. El test
  `ServidorNuncaRecibeDatosDeTarjetaTest` (unit + E2E) es la red de seguridad
  principal; un PR que lo rompa debe justificarse.
- **Certificado de Transbank vencido**: la firma de Transbank se valida contra
  un certificado que Transbank rota. `WebpayDriver` lo descarga al boot
  (`Http::get($certUrl)`) y lo cachea en Redis por 24 h. Si la descarga
  falla, `ComercioNoHabilitado` y alerta.
- **Stripe reintenta webhooks hasta 3 días**: si nuestro handler tarda > 30 s
  (por ejemplo, porque la cola de mail está atascada), Stripe reintenta y
  duplicamos. El handler hace solo lo indispensable en línea (BD, encolar
  `NotificarPagoResultado`); el resto va por job.
- **Transbank y el orden de eventos**: Transbank puede enviar el webhook de
  `failed` antes que el `GET /rswebpay` del usuario regrese; el estado final
  lo determina el timestamp del proveedor, no el orden en que llegan.
- **IDOR por `payable_type`+`payable_id`**: si el `payable` (ej. `StudioRequest`)
  no valida que su dueño sea el `user_id` del payment, un usuario puede pagar
  el pedido de otro. La validación se hace en el controller (`authorize('pay', $payable)`)
  antes de crear el intent; un test verifica que `IniciarPagoTest` con
  `payable_id` ajeno da 403.
- **Log de body por error**: la excepción de `Http` puede capturar el body de
  la respuesta. El canal `payments` está configurado sin body (formato
  explícito en `config/logging.php`); un test `LogNuncaContieneBodyDePagoTest`
  lo verifica.
- **Idempotencia rota por cambio de pasarela**: si el driver cambia (p. ej. de
  Stripe a un Webpay en CLP), el `provider` es distinto y la fila no
  choca, pero la decisión de cuál pasarela se ofrece al cliente vive en
  la UI (D1, D5). El test `DriverIncorrectoParaMonedaTest` cubre el caso.
- **Alcance de Shield**: `shield:generate` borra los métodos propios de la
  policy. El plan (F1) deja un test que verifica `viewAny`/`view`/`refund` en
  `PaymentPolicy` antes y después de cualquier `shield:generate` (regla
  `.ai/rules/policies.md`).
- **`octane:reload` después de tocar `config/pagos.php`**: el plan
  documenta el reload obligatorio (regla `.ai/rules/frontend-y-assets.md` y
  `.ai/rules/octane.md`).

## 17. Autochequeo del spec (2026-10-14)

- **Placeholders:** sin «TBD». Lo que depende de verificar una API concreta
  está señalado como tal y con la herramienta para hacerlo (`search-docs`,
  `Hash::equals`/`openssl_verify` con tiempo constante, prueba de
  `Http::timeout(5)->post()` en sandbox de Transbank): rangos de Stripe
  (documentados en su sitio), tiempo de respuesta de Stripe Elements, tasa
  de reintento de webhooks de Transbank, contrato exacto del XML de
  retorno de Webpay.
- **Contradicciones revisadas:** (1) `web` con CSRF vs webhooks sin CSRF →
  resuelto en §8.2 con grupo `webhook` propio. (2) `routes/sitio.php` sin
  `web` vs `routes/web.php` con `web` → ya existe ese patrón; este
  spec añade `routes/pagos-webhook.php` al mismo lado que `routes/maquetas.php`.
  (3) `EncryptedSeguro` cifra pero el `raw_response` se borra a 30 días →
  la combinación está justificada en §8.7: cifrado en reposo para
  incidentes de backup / log de DB; borrado por minimización Ley 21.719.
  (4) `Payment::deleting` devuelve `false` vs policy de Shield → la barrera
  va en el modelo, regla `.ai/rules/policies.md`. (5) `stripe/stripe-php` vs
  HTTP directo → justificado en §11.2. (6) Enmienda de `CLAUDE.md` sobre
  Inertia en `/pagos` (D1) → abierto, no asumido.
- **Alcance:** un solo sub-proyecto (pagos); Flow y cotizaciones con Invoice
  Ninja quedan en sus specs sin tocarse. No se escribe plan de
  implementación.
- **Ambigüedades resueltas en el texto:** driver por moneda (no por
  usuario); `raw_response` se borra, `data` se queda; `payable_type` es
  polimórfica desde el día uno para no migrar después; el `payable_id` no
  tiene FK (cambia con el tiempo); `payment_events` lleva HMAC para
  Ley 21.719 (D7 abierto, recomendación a favor).

## 18. Checklist de seguridad y reglas consultadas

- [x] `CLAUDE.md` (proyecto): semilla, REST, lazy-loading, IDs.
- [x] `.ai/rules/index.md` y todos los `.ai/rules/*.md` cuyos globs cubren
      rutas/middleware/config/servicios/migrations (`cabeceras-y-csp`,
      `composer`, `configuracion`, `policies`, `octane`,
      `proxies-y-limites-por-ip`, `middleware-del-panel`,
      `frontend-y-assets`, `tests`, `reglas-y-boost`).
- [x] Patrones del repo: `FlowReturnController` (no leer `status` del
      proveedor en la vuelta), `OutboundCommand` (idempotencia, cifrado,
      `live_key`), `portal_audit` (HMAC encadenado), `EncryptedSeguro`,
      `Antibots` (fallo cerrado), `RateLimiter::for()` con `sha1` por
      usuario, `ProxiesDeConfianza` (rangos acotados), CSP del sitio
      estricta, `SinCacheParaAutenticados`.
- [x] Skills llamadas: `auditoria-seguridad` (vector de firma de
      webhook, IDOR, PCI, `openssl_verify` con tiempo constante),
      `blade-livewire-design` (UI cliente), `inertia-react-design` (UI si
      D1 va por Inertia).
- [x] PCI scope: definido en §8.3; test `ServidorNuncaRecibeDatosDeTarjetaTest`.
- [x] Ley 21.719: minimización (sin body de la pasarela, sin PII en
      `data`), base de licitud (consentimiento de la pantalla `/pagos/iniciar`
      vía `verified` ya cubre correo verificado), trazabilidad
      (`payment_events` HMAC, D7), seudonimización antes de cualquier
      servicio externo (no se contratan servicios externos en este
      sub-proyecto).
- [x] Reglas de IA: no aplica (este sub-proyecto no usa LLM).
- [x] Migraciones: el SQL se genera con `make migraciones-sql` y César lo
      aplica a mano (`MigracionesNoSeAplicanSolasEnProduccionTest`).
