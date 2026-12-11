# Pagos de Calify & Fit con Webpay (Transbank) y Stripe — diseño y primer plan

- **Fecha:** 2026-11-14 · **Entidad:** Hefesto / KraftDo SpA (cuenta `buguenocesar92`).
- **Repos:** `calify-fit` (PWA Astro + React) y `calify-fit-api` (Laravel 13, `composer.json:22`; Filament 5, `:20`; Sanctum 4, `:25`; spatie/laravel-data 4, `:32`).
- **Marco:** Especificación Maestra Motor Hefesto v2026.11: REST `/api/v1/*` sin estado, dinero en `BIGINT` (`:20`), falla cerrada, backoffice solo en Filament por VPN, sin sobreingeniería (un solo ingeniero).
- **Primer plan:** `/tmp/ai-worktrees/calify-fit-api-codex-pagos-1/.superpowers/minimax/pagos-1/plan.md` (rama `feature/codex-pagos-1`, base `feature/codex-sync-opaco` `ffe3128`). Sin sellar.

## 1. Qué se vende hoy según el código

**Nada. No hay ningún producto de pago definido.**

- **PWA** (`/tmp/ai-worktrees/calify-fit-codex-boveda-nucleo`, `13fc8c6`):
  - No hay planes, precios, suscripción, «premium», límites, prueba gratis, checkout ni pasarela en `src/`, `docs/` ni `README.md`.
  - La landing no existe como tal: `src/pages/index.astro` solo monta `<App client:only="react" />`.
  - Las únicas coincidencias de la búsqueda son falsos positivos: el «plan» de nutrición (`src/types/domain.ts:26`), `breadFree` y `free()` de Wasm.
  - Dos cabeceras bloquean un pago hoy (`public/_headers:5`):
    - `Permissions-Policy: payment=()` no afecta a una redirección, pero sí a la Payment Request API.
    - **`Content-Security-Policy: … form-action 'self'` bloquea el formulario POST que Webpay exige.** El plan de la PWA tiene que agregar el host de Transbank.
- **API** (`/tmp/ai-worktrees/calify-fit-api-codex-sync-opaco`, rama `feature/codex-sync-opaco`, `ffe3128`):
  - No hay tablas, modelos, rutas ni configuración de cobros en `app/`, `routes/` ni `database/`.
  - `config/calify.php` no tiene nada de cobros.
  - `composer.json` no trae ningún SDK de pago.
  - Todas las rutas de la PWA cuelgan de `routes/api.php:111-226`.

**Propuesta, marcada como decisión del dueño:**
- Una sola suscripción mensual en CLP.
- 14 días de prueba que se cuentan desde que se crea la cuenta, sin pedir tarjeta.
- El catálogo de planes se administra desde Filament.
- El plan 1 deja el catálogo vacío. Los precios los carga el dueño.
- Hoy no hay ninguna función de la PWA que dependa de pagar. Decidir qué queda detrás del pago es otra decisión del dueño, y el plan 1 no bloquea nada.

## 2. Hechos verificados en documentación oficial

Todas las fuentes se consultaron el 2026-11-14. Lo que no se pudo confirmar va marcado como **no verificado**.

### Stripe: una SpA chilena no puede abrir cuenta directa

Este es el hecho que más pesa en el diseño.

| Dato | Fuente | Estado |
|---|---|---|
| **Chile no figura** entre los 51 países donde una empresa puede abrir cuenta, ni siquiera en «Preview». Sí figuran México y Brasil. | https://stripe.com/global | Verificado (lo releí yo) |
| CLP es una moneda *zero-decimal*: el monto va en pesos enteros, sin nota especial. | https://docs.stripe.com/currencies | Verificado |
| Que una cuenta de otro país pueda cobrar en CLP depende del país de esa cuenta. | — | **No verificado** |
| Checkout en modo `subscription` admite `subscription_data.trial_period_days`, con un máximo de 730 días. | https://docs.stripe.com/payments/checkout/free-trials | Verificado |
| Webhooks: firma en la cabecera `Stripe-Signature` (HMAC-SHA256, esquema `v1`), verificada sobre el cuerpo crudo con `Webhook::constructEvent`. La tolerancia por defecto es de 300 s. | https://docs.stripe.com/webhooks | Verificado |
| Webhooks: hasta 3 días de reintentos en live, puede haber duplicados (deduplicar por `event.id`) y el orden no está garantizado. | https://docs.stripe.com/webhooks | Verificado |
| `Idempotency-Key` de hasta 255 caracteres. Las claves pueden purgarse a partir de las 24 h. Reusar una clave con otros parámetros da error. | https://docs.stripe.com/api/idempotent_requests | Verificado |
| SDK `stripe/stripe-php` v23.0.0 (2026-11-11), PHP ≥ 7.4. Versión de API de los ejemplos: `2026-10-28.endive`. | https://packagist.org/packages/stripe/stripe-php · https://docs.stripe.com/upgrades | Verificado |
| Customer Portal | https://docs.stripe.com/customer-management | Solo referenciado, **no leído a fondo** |

**Laravel Cashier**

- **No conviene en este sistema.** Las razones:
  - Es una API sin estado que necesita dos pasarelas.
  - Cashier solo cubre Stripe: no menciona Transbank.
  - Fija el SDK de Stripe por debajo de la versión vigente.
  - Impone columnas en `users`, el trait `Billable` y una ruta de webhook propia.
- Datos verificados:
  - `laravel/cashier` v16.10.0 (2026-11-10) acepta `illuminate/* ^10…^13`: es compatible con Laravel 13.
  - Exige `stripe/stripe-php ^17.4…^21.0`, así que **no acepta la v23 actual**.
  - Fuentes: https://packagist.org/packages/laravel/cashier y https://laravel.com/docs/13.x/billing.
  - Los nombres exactos de las columnas de Cashier quedan **sin verificar**.

### Transbank

| Dato | Fuente | Estado |
|---|---|---|
| **Webpay Plus, flujo:** `create` devuelve token y URL; el navegador hace POST con `token_ws`; vuelve por GET; el servidor hace `commit(token_ws)`. | https://www.transbankdevelopers.cl/documentacion/webpay-plus | Verificado |
| El token de `create` vive 5 min. El formulario se aborta a los 4 min en producción (10 min en integración). | ídem | Verificado |
| **Plazo para hacer `commit` después del retorno, y qué pasa si no se hace.** | ídem | **No verificado** |
| Formas del retorno: `token_ws` = flujo normal; `TBK_ID_SESION` + `TBK_ORDEN_COMPRA` = timeout; `TBK_TOKEN` + `TBK_*` = abortado; los cuatro juntos = error. | ídem | Verificado |
| **Resultado del lado del servidor:** el pago está aprobado solo si `response_code === 0` **y** `status === 'AUTHORIZED'`. `status(token)` se puede consultar hasta 7 días. | ídem | Verificado |
| Estados: INITIALIZED, AUTHORIZED, REVERSED, FAILED, NULLIFIED, PARTIALLY_NULLIFIED, CAPTURED. | https://www.transbankdevelopers.cl/referencia/webpay | Verificado |
| **Anulación:** dentro de 3 h y por el total es REVERSED; después es NULLIFIED, con un plazo de 90 días por servicio web. En crédito, la anulación parcial tiene restricciones. | https://www.transbankdevelopers.cl/producto/webpay | Verificado |
| `buy_order` de hasta 26 caracteres (sin acentos ni símbolos), único por transacción. `session_id` de hasta 61 y `return_url` de hasta 256. | https://www.transbankdevelopers.cl/referencia/webpay | Verificado |
| `amount` admite 2 decimales solo en USD. **Que el CLP sea entero se deduce de eso; la página no lo dice explícito.** | ídem | Deducido |
| **Oneclick Mall, inscripción:** `start(username, email, response_url)`; retorno con `TBK_TOKEN`; **`finish` dentro de 60 s o la inscripción se elimina**; devuelve `tbk_user`. Un username tiene una sola tarjeta. | https://www.transbankdevelopers.cl/documentacion/oneclick | Verificado |
| **Oneclick Mall, operación:** `authorize` con detalles por comercio hijo (cada detalle debe venir con código 0 y AUTHORIZED); `status`, `refund` y `delete` (responde 204). | ídem | Verificado |
| **Transbank no cobra solo de forma recurrente: el comercio dispara cada `authorize`.** | ídem | Verificado por ausencia |
| Plazos de reversa y anulación propios de Oneclick. | — | **No verificado** |
| Ambientes: integración `https://webpay3gint.transbank.cl` y producción `https://webpay3g.transbank.cl`. Cabeceras `Tbk-Api-Key-Id` (código de comercio) y `Tbk-Api-Key-Secret`. API REST v1.2. | https://www.transbankdevelopers.cl/referencia/webpay · https://github.com/TransbankDevelopers/transbank-sdk-php/releases | Verificado |
| Códigos de comercio de integración publicados: Webpay Plus `597055555532`; Oneclick Mall padre `597055555541` (hijos `…542` y `…543`). | https://www.transbankdevelopers.cl/documentacion/como_empezar | Verificado |
| **Paso a producción:**<br>1. Código de comercio productivo.<br>2. Formulario en `validador.transbankdevelopers.cl`, con evidencias y logo de 130×59.<br>3. Transbank revisa las evidencias.<br>4. Llega la llave secreta de producción por correo.<br>5. Una compra real de prueba. | ídem | Verificado |
| SDK oficial `transbank/transbank-sdk` 5.1.0 (2025-06-17), PHP ≥ 8.2. | https://packagist.org/packages/transbank/transbank-sdk | Verificado |

### Para el contador y el abogado

Todo lo de esta sección queda **no verificado**: no es asesoría.

- **Boleta electrónica al cobrar:**
  - No encontré fuente oficial que diga que Stripe emite boletas del SII.
  - Sobre el voucher de pago como boleta, solo según la modalidad declarada: https://www.sii.cl/destacados/boleta_electronica_voucher/index.html
  - Sobre la boleta nominativa en servicios periódicos (Res. 74/2020): https://www.sii.cl/normativa_legislacion/resoluciones/2020/reso74.pdf
- **Retracto (art. 3 bis de la Ley 19.496):**
  - Fuente: https://www.sernac.cl/portal/609/w3-propertyvalue-58897.html
  - En un resumen sin leer completo aparecen 10 días (90 si no hay confirmación escrita), y que en servicios el proveedor puede excluir el retracto si lo informa antes.
- **Reembolsos y plazo de retención de las órdenes:** quedan para el contador.

## 3. Diseño

### 3.1 Decisión de pasarelas

1. **Webpay Plus primero.** Es la pasarela nativa para una SpA chilena.
   - Se cobra por periodos prepagados: cada pago da N meses y renovar es pagar otra vez.
   - No hay cobro automático ni se guarda ninguna tarjeta.
   - Es lo mínimo que funciona con un código de comercio.
2. **Oneclick Mall: solo si el dueño quiere renovación automática.**
   - Exige un job que dispare cada `authorize` y la custodia cifrada de `tbk_user`.
   - También exige cubrir los estados de mora (`past_due`).
   - Va en un plan aparte, posterior.
3. **Stripe: solo si el dueño tiene o crea una entidad en un país soportado** (por ejemplo, EE. UU.).
   - Si no la tiene, no se construye.
   - El diseño no lo impide: es un tercer adaptador de la misma interfaz.

### 3.2 Interfaz mínima, sí; framework de pagos, no

**Decisión:** una interfaz `PaymentGateway` con dos métodos, nada más:
- `start(BillingOrder $order, string $returnUrl): GatewayCheckout`
- `verify(BillingOrder $order): GatewayVerdict`

**Por qué:**
- Desde el plan 1 existen **dos implementaciones reales**: el doble determinista de los tests y Webpay Plus (plan 2). El servicio no puede probarse sin esa costura.
- Las dos pasarelas candidatas tienen la misma forma: abrir un cobro, redirigir, volver y verificar desde el servidor.

**Qué no hay:**
- Ni registro dinámico de plugins, ni eventos de dominio, ni estrategia por moneda.
- Hay un mapa inmutable `nombre → pasarela`, vacío por defecto: falla cerrada.

### 3.3 Frontera

| Superficie | Quién la usa | Autenticación | Rutas |
|---|---|---|---|
| Pantallas de la PWA (precios, pagar, resultado, estado) | Persona | Sesión Sanctum (cookie host-only + CSRF) | — (plan de la PWA) |
| API pública | PWA | `auth:sanctum`, `throttle` propio, `sin-cache`; **sin** `calify.consent` (cobrar no es tratar datos de salud) | `GET /api/v1/billing/plans`, `GET /api/v1/billing/subscription`, `GET /api/v1/billing/orders/{id}`, `POST /api/v1/billing/orders` |
| Retorno de Webpay | Navegador que vuelve de Transbank | Pública por necesidad. **No confía en nada de la petición:** solo usa el token para buscar la orden y llama a `commit`/`status` desde el servidor. Throttle estrecho y respuesta 302 a la PWA. | `GET\|POST /api/v1/billing/return/webpay` (plan 2) |
| Webhook de Stripe | Stripe | Pública por necesidad. Firma `Stripe-Signature` sobre el cuerpo crudo y tolerancia de 300 s. Deduplicación por `event.id` en `billing_gateway_events`. Re-consulta el objeto a la API. | `POST /api/v1/billing/webhooks/stripe` (solo si hay Stripe) |
| Backoffice | Dueño | Filament por VPN (`EnsureVpnOrTunnelAccess`) + MFA | Catálogo de planes, órdenes, conciliación y anulaciones (plan 3) |

**Las dos rutas públicas rompen dos candados del repo**, que hay que ajustar con una excepción estrecha y con su porqué:
- Todo `calify.*` exige sesión (`tests/Feature/Calify/AuthTest.php:128-151`).
- Toda ruta `api/` que no sea `calify.*` exige `mfa` (`tests/Feature/ApiExigeSegundoFactorTest.php:55-67`).

### 3.4 Contrato REST

**Forma de las respuestas:**
- Sobre `{success, data, message}`; los errores llevan además `code` (`app/Support/ApiResponse.php:14-35`).
- El dinero va en enteros (`amount`) con la moneda aparte (`currency`, hoy siempre `CLP`).
- El identificador público de una orden es un ULID de 26 caracteres. Sirve también como `buy_order` de Webpay, que admite hasta 26.

**Endpoints:**
- `GET /billing/plans` → `[{code, name, amount, currency, intervalMonths}]`, solo los planes activos y del más barato al más caro.
- `GET /billing/subscription` → `{status: 'trial'|'active'|'none', endsAt, planCode}`.
- `GET /billing/orders/{id}` → `{id, planCode, amount, currency, gateway, status, createdAt, paidAt}`. Una orden ajena, inexistente o mal formada responde **el mismo** 404 `order_not_found`.
- `POST /billing/orders`:
  - Recibe el cuerpo `{planCode, gateway}` y la cabecera **`Idempotency-Key` obligatoria**, de 16 a 64 caracteres `[A-Za-z0-9-]`.
  - Responde 201 con `{order, checkout: {url, method: 'GET'|'POST', field, token}}`.
  - Con la misma clave y el mismo cuerpo responde 200 con la misma orden y no abre otro cobro.
  - **Se ignora todo monto, moneda o URL que mande el cliente.**

**Códigos de error estables:**

| Código | HTTP |
|---|---|
| `idempotency_key_required` | 428 |
| `idempotency_key_reused` | 409 |
| `plan_not_found` | 404 |
| `gateway_unavailable` | 503 |
| `too_many_pending_orders` | 429 |
| `gateway_error` | 502 |
| `order_not_found` | 404 |
| Validación de Laravel | 422 |

### 3.5 Modelo de datos

La migración es portable: no tiene SQL propio de ningún motor.

- **`billing_plans`**:
  - `code` (único), `name`, `amount` BIGINT sin signo, `currency` char(3), `interval_months` y `active`.
  - Un plan con órdenes no se borra (`restrictOnDelete`): se desactiva.
- **`billing_orders`** — la orden es la foto del precio al crearla:
  - `public_id` ULID único y `user_id` nulable con `nullOnDelete`.
  - `plan_id`, `amount`, `currency`, `interval_months`, `gateway` y `status`.
  - `idempotency_key`, único por cuenta.
  - Datos de pasarela: `gateway_ref`, único por pasarela; `checkout_url` y `checkout_field`.
  - `failure_reason` y `paid_at`.
- **`billing_subscriptions`**:
  - Una fila por cuenta, con `cascadeOnDelete`.
  - `plan_id`, `last_order_id` y `current_period_starts_at`/`current_period_ends_at`.
  - El acceso **se deriva de la fecha**: no se guarda ningún estado que un job tenga que mantener.
- **`billing_gateway_events`**:
  - `(gateway, event_id)` único y `received_at`.
  - Es la tabla de idempotencia de webhooks. **No guarda el cuerpo del evento**, por minimización.
- **Ningún dato de tarjeta**: ni PAN, ni últimos 4 dígitos, ni vencimiento, ni BIN. Hay un test que lo vigila.
- **Al borrar la cuenta:**
  - El periodo pagado se borra con ella.
  - Las órdenes quedan como traza contable sin dueño: monto, fecha, pasarela y referencia, sin datos personales.
  - El plazo de retención queda para el contador.

### 3.6 Máquina de estados de la orden

```
pending ──► paid ──► refunded
   │  ╲
   │   ╲──► failed
   ▼
expired ──► paid      (la pasarela confirmó tarde un cobro real: se honra)
   └─────► failed
```

**Transiciones:**
- `canTransitionTo()` es la única fuente de las transiciones.
- Cualquier otra transición es un error de programación (`LogicException`).
- `failed` y `refunded` son estados finales.

**Expiración:**
- Una orden `pending` expira a los 15 minutos. El formulario de Webpay muere a los 4 min y el token a los 5.
- La expiración se aplica sin job: al crear la siguiente orden de la misma cuenta.

**`confirm(order)`, que comparten el retorno y el webhook:**
1. Si la orden ya no espera a la pasarela, no hace nada y no consulta.
2. Consulta a la pasarela **fuera** de la transacción (es una llamada de red).
3. Bloquea la fila de la orden y vuelve a mirar el estado. Esto resuelve la carrera entre retorno y webhook, y el doble clic.
4. Aplica el veredicto:
   - Si viene aprobado **con otro monto u otra moneda**, la orden queda `failed` con `amount_mismatch`. Falla cerrada: no da acceso y se concilia a mano.
   - Si viene aprobado con el monto correcto, pasa a `paid` y alarga el periodo pagado bajo el bloqueo de la fila del usuario.
5. Cómo se alarga el periodo:
   - Si está vigente, desde su fin.
   - Si está vencido, desde ahora.
   - En los dos casos suma `interval_months` sin desbordar el mes.

### 3.7 Al vencer el periodo

- `status` pasa a `none`. Lo único que cambia es lo que el dueño decida dejar detrás del pago; hoy no hay nada.
- **Los datos de salud son de la persona** y están cifrados en su dispositivo (la bóveda).
- **Nunca se le niega a nadie exportar** (`GET /me/export`, `routes/api.php:131-133`) **ni borrar** (`DELETE /me`, `:128-130`) **por no haber pagado.**
- Las rutas de cobros quedan fuera de la compuerta de consentimiento, y la compuerta de pago futura no podrá tocar esas dos rutas. El plan que agregue la compuerta tiene que llevar un candado igual a `HealthConsentGateTest`.

### 3.8 Seguridad

- **Precio:** sale siempre del catálogo del servidor, con una foto del precio en la orden. Hay un test que manda `amount: 1` y `returnUrl` de un atacante.
- **Resultado del pago:**
  - Se verifica **siempre desde el servidor** (`verify`).
  - Lo que trae el navegador al volver solo sirve para encontrar la orden.
  - El monto y la moneda aprobados se comparan con la orden.
- **URL de retorno:** la fija el servidor (`APP_URL` + `/api/v1/billing/return/<pasarela>`). La pasarela solo puede ser una de las registradas; el cliente nunca elige el host.
- **IDOR:** el identificador es un ULID y toda búsqueda parte de la cuenta autenticada. Una orden ajena responde lo mismo que una inexistente.
- **Doble clic:** la clave de idempotencia es única por cuenta. Si dos peticiones llegan a la vez, gana la primera (la violación de unicidad se resuelve como repetición).
- **Webhooks repetidos:** se registran una sola vez en `billing_gateway_events` (`insertOrIgnore`) y además `confirm` es idempotente.
- **Abuso:**
  - Máximo 3 órdenes pendientes por cuenta.
  - Throttle de 10 por minuto para crear y de 30 por minuto para leer.
- **Secretos** (llave de Transbank, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET`):
  - Se montan como archivos de solo lectura (`secrets:` de compose en tiempo de ejecución) y la configuración guarda solo la ruta.
  - Es un patrón nuevo para esta isla. Hoy los secretos de ejecución llegan por `env_file` fuera del repo (`docker-compose.prod.yml:44-45`) y `secrets:` solo se usa en el build (`:37-38`).
  - Nunca van en `.env` versionado ni en logs.
- **Logs:**
  - Sin token, sin `tbk_user`, sin cuerpo de webhook y sin correo.
  - Solo `public_id`, estado y código de error.
  - Los mensajes de `BillingRejected` son fijos.

### 3.9 Pruebas

- Todo el plan 1 corre contra `FakeGateway` (`tests/Support/Billing/`), un doble determinista:
  - Registra cada `start`.
  - Puede programarse para fallar.
  - Devuelve el veredicto que se le programa.
- **Ningún plan llama a una pasarela real en los tests.**
- Webpay se probará con su SDK detrás de un cliente HTTP falso (`Http::fake`), sin ir a la red.

### 3.10 Planes en orden

1. **`pagos-1`** (este):
   - Modelo de datos, catálogo y máquina de estados.
   - Servicio `Billing` y doble de pasarela.
   - API de lectura y creación de orden.
   - Sin ninguna pasarela real.
2. **`pagos-2` — Webpay Plus en el servidor:**
   - Adaptador con `transbank/transbank-sdk` 5.1.x.
   - Secretos como archivos.
   - Retorno `GET|POST /api/v1/billing/return/webpay` con sus cuatro formas, que redirige a la PWA.
   - Comando de conciliación con `status` (ventana de 7 días) y ajuste de los candados de rutas públicas.
3. **`pagos-3` — Filament por VPN:**
   - CRUD del catálogo y listado de órdenes.
   - Conciliación manual de `amount_mismatch`.
   - Anulación con `refund` y la transición `paid → refunded`, con aviso de que dentro de 3 h la anulación es REVERSED.
   - Los cobros entran en `GET /me/export` (derecho de acceso).
4. **`pagos-4` — PWA:**
   - Pantallas de precios, pago, resultado y estado.
   - CSP con `form-action` hacia `webpay3g.transbank.cl` (y `webpay3gint` en staging).
   - Mostrar a César antes de integrar.
5. **`pagos-5` (opcional) — Oneclick Mall:** inscripción, renovación automática en cola, `past_due` y borrar la inscripción al borrar la cuenta.
6. **`pagos-6` (opcional) — Stripe**, solo con una entidad en un país soportado:
   - Checkout en modo `subscription` y webhook firmado.
   - `stripe/stripe-php` directo, sin Cashier.

## 4. Lo que solo puede hacer el dueño

- **Producto y precios:**
  - Fijar el precio, el o los planes y los días de prueba (la propuesta es 14).
  - Decidir qué queda detrás del pago.
- **Transbank:**
  - Contratar Webpay Plus, y Oneclick Mall si quiere renovación automática.
  - Obtener el código de comercio productivo y hacer el proceso de validación (formulario, evidencias, logo y compra real de prueba).
- **Stripe:** decidir si crea una entidad en un país soportado. Sin eso, Stripe no se construye.
- **Con el contador:** boleta electrónica (modalidad con el SII y voucher frente a boleta nominativa), plazo de retención de las órdenes y emisión en anulaciones.
- **Con el abogado:** texto de retracto y su exclusión en servicios digitales, términos de la suscripción y política de reembolsos.
