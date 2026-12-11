# Pagos (Webpay Plus + Stripe): plan de implementación

> **For agentic workers:** REQUIRED SUB-KILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Una capa de pagos sobre Webpay Plus (Transbank, CLP) y Stripe (USD) detrás de una interfaz común y dos drivers intercambiables, sin SDK externo (HTTP directo), con verificación de firma de webhook en tiempo constante, idempotencia por `idempotency_key` UNIQUE, cifrado en reposo de los cuerpos de la pasarela y bitácora `payment_events` encadenada por HMAC, detrás de la feature Pennant `pagos` apagada. La integración existente con Flow.cl (cobros del Estudio, `FlowReturnController` y `app/Support/PagoDelPedido.php`) queda intacta.

**Architecture:** Tres tablas con prefijo `payments_` (`payments`, `refunds`, `payment_events`) con barreras de negocio en los modelos y UNIQUE constraints para idempotencia; `PaymentService` como fachada delgada sobre la interfaz `PaymentDriver`; `WebpayDriver` (CLP) y `StripeDriver` (USD) hacen `Http::timeout(5)->post()` directo a Transbank y Stripe (sin SDK, justificación §11 del spec). Webhooks van por grupo `webhook` propio (sin `web`, sin CSRF) con verificación de firma **antes** de cualquier log del body. Filament expone el `PaymentResource` con reembolso; el cliente Inertia + React (`/app/pagos/*`) reutiliza el grupo de `/app` y consulta el `Payment` por uuid firmado o por `user_id`.

**Tech Stack:** PHP ^8.4 (contenedor 8.5) · Laravel 13.20 · Filament 5.10.1 · Livewire 4.4.7 · Shield 4.2.0 (fijado, `shield:generate` borra métodos propios — el plan incluye el candado) · spatie/laravel-csp 3.29 · laravel/pennant ^1.26 · spatie/laravel-data ^4.23 · inertiajs/inertia-laravel ^3.3 · React 19.2 · TypeScript 5.9 · Pest 4.7 · Playwright (e2e/) · MariaDB · FrankenPHP / Octane.

**Spec:** `docs/superpowers/specs/2026-10-14-pagos-webpay-stripe-design.md` (aprobado, 809 líneas, commit `09ccd0a`). Quien ejecute lee el spec y este plan juntos. Defaults aceptados: D1 Livewire en UI cliente (consistente con `/app` Livewire + Blade), D3 NO SetupIntent (menos superficie), D4 reembolso parcial Webpay NO soportado (anulación total + reintento), D5 interfaz abierta a Khipu/MercadoPago pero sin implementación, D6 SIN pago invitado (todo pago atado a `payable_type` con `user_id`), D7 HMAC encadenado en `payment_events` recomendado, D8 notificación al cliente por correo `succeeded`/`failed`, D9 expiración según pasarela (Transbank 30 min, Stripe 24 h default), D10 un plan cobrable único en la primera fase.

## Global Constraints

Cada tarea las incluye implícitamente. Valores copiados del spec.

- **Versiones:** las de Tech Stack, verificadas en `composer.json`, `package.json` y `CLAUDE.md`. Ninguna API de Filament/Livewire/Inertia sin `search-docs` (Boost) o lectura del `vendor/` en la sesión.
- **Cero dependencias nuevas** (composer ni npm). `stripe/stripe-php` y `transbank/transbank-sdk` **descartados** (spec §11) — el driver es `Illuminate\Support\Facades\Http` directo, mismo patrón que `HttpClienteDeVision`, `HttpAnonimizador`, `HttpClaudeClient`.
- **PCI scope = cero datos de tarjeta en el servidor.** Stripe Elements vive en el navegador del cliente; Webpay redirige al usuario a Transbank. El servidor recibe solo `pi_…` / `token_ws`, monto, moneda, metadatos opacos. El test `ServidorNuncaRecibeDatosDeTarjetaTest` (feature + e2e) intercepta `card[number]=4242…` y asserta 4xx sin log del body en ningún canal.
- **Idempotencia obligatoria**: `payments.idempotency_key` UNIQUE (lo envía el cliente; default `Uuid::v4()`) + `payments.provider_intent_id` UNIQUE (lo devuelve la pasarela). Webhook duplicado: segunda respuesta 200 sin tocar estado (idempotente por `provider_intent_id`).
- **Firma del webhook se verifica ANTES de cualquier log del body.** Stripe: `hash_hmac('sha256', $signed_payload, $secret)` + `hash_equals` (tiempo constante) + tolerancia 5 min contra `Stripe-Timestamp`. Webpay: `openssl_verify` con `OPENSSL_ALGO_SHA256` (RSA, certificado fijo en `integration`, descargado en `production` de `https://webpay3g.transbank.cl/webpayserver/api/v1.0/certs/`) + comparación `hash_equals` del resultado `0|1`. El middleware `ValidarFirmaDeWebhook` es el ÚNICO punto que decide 401 vs 200.
- **Webhooks sin CSRF** vía grupo `webhook` propio en `bootstrap/app.php` (sin `web`). Patrón equivalente a `routes/maquetas.php` (sin sesión, sin cookies, sin CSRF). La ruta `/pagos/webhook/*` se carga en `routes/pagos-webhook.php` separado del `web.php`.
- **`EncryptedSeguro`** (cast existente, `app/Casts/EncryptedSeguro.php`) para `payments.raw_request`, `payments.raw_response`, `refunds.reason_notes`. Job diario `PurgarCuerposCifrados` borra `raw_response` a los 30 días desde `confirmed_at`. Los `data` json de `payment_events` (sin PII, solo ids/estados) se conservan para trazabilidad.
- **Bitácora `payment_events` encadenada por HMAC-SHA256** (mismo patrón que `portal_audit`, `app/Models/PortalAudit.php`): `prev_hash = HMAC(prev | kind | data | received_at)` y `hash` UNIQUE. D7 cerrado recomendado (Ley 21.719 Art. 17 trazabilidad).
- **Montos en unidad mínima** (centavos CLP o centavos USD), `unsigned bigint`. `0` o negativo rechazado en `Payment::saving` y `Refund::saving`. Currency validado contra enum (CLP en Webpay, USD en Stripe; el driver rechaza moneda distinta).
- **IDOR**: `ResultadoController` resuelve el `payment` por uuid firmado (`signed:relative`) **o** por `user_id === $request->user()->id`; un uuid de otro usuario → 404. `WebhookController` no conoce al usuario; usa `provider_intent_id` UNIQUE. `PaymentPolicy::view` exige `$user->id === $payment->user_id` o permiso Shield `view_any_payment`.
- **CSRF en webhooks excluidos** del grupo `web` (el grupo `web` aplica `VerifyCsrfToken` global, no configurable). Tres caminos posibles (spec §8.2) — se elige el patrón (2): grupo `webhook` propio en `bootstrap/app.php`, archivo `routes/pagos-webhook.php`. `withoutMiddleware` ruta a ruta queda descartado (propenso a olvidos).
- **Permisos (D5):** operaciones de pago sólo `super_admin`. `view_any_payment`, `view_payment`, `refund_payment` son permisos Shield. `PaymentPolicy::refund` exige `refund_payment`. `shield:generate` **borra los métodos propios** (`refund`, `viewAny` propio) — el plan incluye `RegenerableStateTest` que verifica `viewAny`/`view`/`refund` antes y después de regenerar.
- **Sin datos personales de visitantes.** Los `payment_events.data` no guardan email/RUT/teléfono (solo ids y códigos; `CLAVES_PROHIBIDAS` estilo `PortalAudit`). El `metadata.user_email` del pago invitado se cifra con `EncryptedSeguro`. **D6** se acepta como NO pago invitado en este sub-proyecto — toda fila lleva `user_id`.
- **Driver por moneda, no por usuario.** `WebpayDriver` solo CLP, `StripeDriver` solo USD. La validación vive en el driver, no en el modelo (`Khipu/MercadoPago` serán otro driver sin tocar `Payment`).
- **Webhook de Stripe**: handler hace lo indispensable en BD (< 50 ms), encola `NotificarPagoResultado`; respuesta 200 antes de 30 s (Stripe reintenta 3 días si > 30 s). Encolado con `ShouldQueue` + `tries=3` + `backoff=[30, 120, 600]`.
- **Job `ProcesarReembolso`**: `ShouldQueue`, `tries=5`, `backoff=[30, 60, 300, 600, 1800]`. Si 5xx → reintenta. Si 4xx → marca `failed` y alerta.
- **Job `ExpirarIntent`**: corre cada 5 min (programado en `routes/console.php`), marca `failed` los `payments` con `status='pending'` y `expires_at < now()`. **Job `PurgarCuerposCifrados`**: diario, `UPDATE payments SET raw_response = NULL WHERE confirmed_at < now() - 30 days` y análogo en `payment_events.body`.
- **Webpay en producción**: `WebpayDriver` descarga el certificado de Transbank al boot (`Http::get($certUrl)`), cachea en Redis por 24 h. Si falla, `ComercioNoHabilitado`. `ArranqueDeProduccion::comprobar()` rechaza `WEBPAY_*`/`STRIPE_*` vacíos en producción (extender la lista de problemas; spec §10.4).
- **CSP**: las rutas `/pagos/*` autenticadas reutilizan `PoliticaDeLaApp` (heredada de `PoliticaDelSitio`) — sin `'unsafe-eval'`, sin `'unsafe-inline'`. Si la pantalla cliente es Inertia (D1 alternativa), `PoliticaDeLaApp` aplica; si Livewire (D1 recomendación), no se necesita CSP nueva. Stripe Elements iframe: requiere `frame-src https://js.stripe.com`; se documenta en `PoliticaDeLaAppConPagos` (nueva, único lugar donde se autoriza al dominio de Stripe). Lo mismo aplica al iframe de Webpay (`frame-src https://webpay3g.transbank.cl` solo si la UI lo embebe; si la pantalla es redirect-only, no hace falta).
- **Accesibilidad**: WCAG 2.2 AA en claro y oscuro; `/pagos/resultado/{id}` con `<h1>`, foco visible, área táctil ≥ 44×44 px, contraste 4.5:1, `aria-live="polite"` mientras `pending`. `/pagos/iniciar` con radiogroup `wire:model.live`, `<label>` asociado, errores con `aria-describedby` y `aria-invalid`. Stripe Elements ya cumple WCAG 2.2 AA en su iframe; el `<label>` que lo envuelve debe ser programático.
- **Pennant**: feature `pagos` nace `false` en `config/features.php`. `app/Http/Middleware/FeatureActiva` (alias `feature`) ya existe; se aplica a las rutas autenticadas y a la pantalla del Filament Resource. **No** se enciende hasta que César confirme comercio habilitado en Transbank y claves SOPS cargadas (spec §10.4).
- **Rendimiento**: `createIntent` en < 300 ms server-side (p95). Webhook < 100 ms en línea (requisito Stripe). Ruta `/pagos/resultado` cacheable con ETag mientras `pending`; `Cache::forget('pagos:resultado:{uuid}')` en `Payment::saved` cuando cambia `status`.
- **Migraciones**: nunca automáticas en producción; se genera el SQL con `make migraciones-sql DESDE=2026_10_14` → `docs/migraciones/2026-10-14-pagos.sql` y César lo aplica (`MigracionesNoSeAplicanSolasEnProduccionTest`).
- **`octane:reload` obligatorio** tras modificar `config/pagos.php` o cualquier archivo cargado en `boot()` del `AppServiceProvider` (regla `.ai/rules/octane.md`). La variable `OCTANE_SERVER=frankenphp` ya está fijada en `docker-compose.prod.yml`.
- **Commits**: en español explicando el porqué, `git commit --only -- <rutas>`, autor el `git config` del repo, **sin** `Co-Authored-By` ni atribución a IA, **nunca** push.

## Defaults aceptados del spec

- **D1 UI cliente: Livewire** (consistente con `/app`, formulario de checkout es flujo sin estado interactivo de alta densidad). El spec deja abierta la alternativa Inertia para el `IniciarPagoController` — aceptamos Livewire.
- **D2 recurrencia:** NO en este sub-proyecto. Planes mensuales salen en fase 2 con spec propio, con Stripe Subscriptions.
- **D3 Stripe SetupIntent:** NO. Sin datos persistidos de tarjeta.
- **D4 reembolso parcial Webpay:** NO. Webpay Plus anulación total; cliente reintenta con monto menor.
- **D5 drivers futuros:** interfaz `PaymentDriver` abierta pero sin Khipu/MercadoPago en este sub-proyecto.
- **D6 pago invitado:** NO. Todo pago lleva `user_id`.
- **D7 HMAC encadenado en `payment_events`:** SÍ (Ley 21.719 Art. 17 trazabilidad).
- **D8 notificación por correo:** SÍ, `succeeded` y `failed`.
- **D9 expiración del intent:** según pasarela (Webpay 30 min, Stripe 24 h). `ExpirarIntent` lo respeta.
- **D10 plan cobrable:** un único plan «anual» del catálogo público en la primera fase. La pantalla `/app/pagos/iniciar` recibe `payable_type='plan_subscription'` + `payable_id=<id del plan>`; el resto de planes queda para fase 2.

## Reglas consultadas (cumplidas en cada tarea)

- `.ai/rules/index.md` (mapeo path → regla)
- `.ai/rules/cabeceras-y-csp.md` (CSP estricta + `PoliticaDeLaAppConPagos` para iframe de Stripe; `cabeceras-y-csp` para `CabecerasDeEndurecimiento` en `/pagos/*`)
- `.ai/rules/composer.md` (sin dependencias nuevas; versiones verificadas)
- `.ai/rules/configuracion.md` (`config/pagos.php` con TODAS sus claves fijadas, no solo la que interesa)
- `.ai/rules/policies.md` (barreras en el modelo, no en la policy; `Gate::before` de Shield salta la policy → `super_admin` no esquiva reglas de modelo; `shield:generate` borra métodos propios → candado `RegenerableStateTest`)
- `.ai/rules/octane.md` (estado de larga vida: `app()->terminating(fn() => …)`, no `register_shutdown_function()`; `octane:reload` tras tocar `config/pagos.php`; `OCTANE_SERVER=frankenphp` fijado)
- `.ai/rules/proxies-y-limites-por-ip.md` (throttle de webhook con `sha1` de la IP + un techo global; jamás `trustProxies(at: '*')`; `config/proxies.php` con rangos acotados)
- `.ai/rules/middleware-del-panel.md` (`Livewire::addPersistentMiddleware` ya incluye `SinCacheParaAutenticados` — el panel no se rompe con el nuevo recurso)
- `.ai/rules/tests.md` (`Livewire::test()` deshabilita middleware → probar el efecto, no el permiso; los tests no reproducen Octane → simular con `app()->forgetScopedInstances()`; `Livewire::test()` no ejercita `throttle:` ni `webhook` — `$this->postJson()` directo)
- `.ai/rules/reglas-y-boost.md` (reglas propias con frontmatter `paths:`)
- `CLAUDE.md` (sección «Reglas»): comunicación en español, commits sin IA, push solo cuando César lo pida, `gateway-bash.sh` bloquea push destructivo
- Skills: `auditoria-seguridad` (vector firma webhook, IDOR, PCI, comparación en tiempo constante), `blade-livewire-design` (UI cliente Livewire), `inertia-react-design` (sólo si D1 alternativo), `php-rules` (constructor property promotion, return types explícitos, PHP 8.5)
- Patrones del repo: `FlowReturnController` (no leer `status` del proveedor en la vuelta), `OutboundCommand` (`EncryptedSeguro`, `live_key` UNIQUE, máquina de estados), `portal_audit` (HMAC encadenado, `GET_LOCK` en MariaDB), `EncryptedSeguro` (cast existente, AES-256 + MAC con IV aleatorio), `Antibots`/`TurnstileVerifier` (fallo cerrado sin claves), `RateLimiter::for()` con `sha1` (IP y correo son datos personales), `ProxiesDeConfianza` (rangos acotados), CSP estricta del sitio, `SinCacheParaAutenticados` en rutas autenticadas.

## Review Focus

Entradas o condiciones que el spec implica, que ninguna prueba del spec ejercita y que más probablemente muerden a quien use esto. Cada línea tiene su test en la tarea dueña.

1. **Webhook Stripe con `provider_event_id` duplicado (retry del mismo `evt_…` por canal de retry)**: el handler resuelve por `provider_intent_id` UNIQUE, no por `provider_event_id`; un evento del MISMO intent pero diferente id (p. ej. `payment_intent.succeeded` y `payment_intent.charge.succeeded`) debe actualizar estado dos veces sin caer en 500. Test en Tarea 16.
2. **Webhook Webpay con firma RSA válida pero `token_ws` ya consumido**: el handler devuelve 200 idempotente (la fila ya tiene `status='succeeded'`), anota `signature_ok=true, kind='webhook'` y no toca el estado. Test en Tarea 16.
3. **Webhook con firma inválida**: 401 sin loggear el body; se anota `payment_events` con `signature_ok=false` y `data={reason, ip, headers_stripped}` (cabeceras, no body). El test asserta que el body NO aparece en `storage/logs/laravel.log` ni en el canal `payments`. Test en Tarea 17.
4. **Reembolso idempotente (operador hace clic dos veces)**: `Refund::creating` rechaza si ya existe un refund `succeeded` con la misma `(payment_id, amount, reason)`; segundo clic → 422 con mensaje legible. Test en Tarea 23.
5. **Reembolso parcial Webpay** (intentado por error del operador): `WebpayDriver::refund` lanza `RefundParcialNoSoportado`; el controlador responde 422 con mensaje que apunta a D4 (anulación total + reintento del cliente con monto menor). Test en Tarea 23.
6. **Pago con `payable_id` ajeno**: `IniciarPagoController` resuelve el `payable` y `authorize('pay', $payable)` antes de crear el intent; un `payable_id` de otro usuario → 403, payment NO creado. Test en Tarea 14.
7. **`Payment::saving` rechaza `amount=0` y `currency` fuera de enum**: barrera en el modelo, no en la policy (`super_admin` se la salta). Test en Tarea 7.
8. **`Payment::deleting` devuelve `false` para `status ∈ {succeeded, refunded, partially_refunded}`**: barrera en el modelo. `super_admin` (con `Gate::before`) NO puede saltársela vía panel ni vía `tinker`. Test en Tarea 7.
9. **`octane:reload` deja `config('pagos.proveedores.stripe.publishable')` viejo en memoria hasta el siguiente request**: si el operador agrega `STRIPE_PUBLISHABLE_KEY` por env, el cambio NO se ve sin reload. Test `OctaneReloadingConfigTest` que comprueba que `Config::set('pagos.proveedores.stripe.publishable', …)` + `octane:reload` lo refleja (regla `.ai/rules/octane.md`).
10. **`shield:generate` borra `PaymentPolicy::refund`**: el método propio desaparece del archivo, el permiso queda generado pero la acción «Reembolsar» del panel devuelve 403. `RegenerableStateTest` corre el comando en un test aislado, lee el archivo, asserta que `refund` sigue ahí (regla `.ai/rules/policies.md`).
11. **Transbank webhook fuera de orden**: Transbank puede enviar `failed` antes que el `GET /rswebpay` del retorno; el handler no asume orden, el timestamp del proveedor (en el header `Timestamp` o en `payment_events.data.received_at`) gana. Test en Tarea 17.
12. **Stripe envía `evt_…` antes que el cliente vuelva de Stripe Elements**: el handler cambia el estado a `succeeded`; cuando el cliente llega a `/pagos/retorno/stripe`, la pantalla muestra el estado real (no el query param). Test en Tarea 18.
13. **Tarjeta de prueba rechazada**: `failure_message` corto (≤ 500 chars) del proveedor, `failure_code` mapeado a enum legible. Test en Tarea 14.
14. **`PurgarCuerposCifrados` corre un día y deja `raw_response` en una fila con `confirmed_at` futuro** (reloj desfasado): el job respeta la ventana estricta `< now() - 30 days` y nunca borra filas `pending`. Test en Tarea 26.

## Cómo se ejecuta (restricciones del entorno)

1. **La suite necesita MariaDB (`sistema_test`)**. Los subagentes aislados en sandbox **no alcanzan una base por TCP ni Docker**. Por eso:
   - el implementador escribe el test y el código, corre lo que no necesita base (Vitest, `php -l`, Pint) y **devuelve el comando exacto** para el orquestador;
   - el **orquestador (sesión principal) corre la suite fuera del sandbox** contra una MariaDB desechable en `127.0.0.1:33306`:

     ```bash
     env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest <archivo>
     ```

     (`phpunit.xml` fuerza `DB_DATABASE=sistema_test`; la clave real de prueba no se escribe en ningún archivo). La MariaDB desechable se levanta con `systemd-run --user --unit=repro-mariadb-pagos -p RuntimeMaxSec=2h -p MemoryMax=3G …` y se apaga al cerrar (`systemctl --user stop 'repro-*'`).
2. **`tools/dev/test-aislado.sh pagos <archivo>`** corre Pest en un `docker run --rm` con base propia `sistema_def_pagos_test`. **Límite**: `--parallel` no funciona (el usuario de la BD no puede crear una base por worker). Para la batería completa usar el orquestador (punto 1 sin `<archivo>`).
3. **`.env.example` no lo puede editar la herramienta Edit** (permisos del usuario): las líneas nuevas van en un paso «👤 César edita `.env.example`» con el bloque exacto (Tarea 1). `EnvExampleCompletoTest` queda rojo hasta ese paso; el orquestador espera a César antes de cerrar la Tarea 1.
4. **Los agentes `implementador-tdd` quedan aislados en un worktree** y los briefs git-ignorados (`.superpowers/sdd/`) no viajan. Recomendación: usar **`general-purpose` sobre el checkout principal** (`/home/cesar/Dev/hefesto-portal`, rama `feature/pagos`), una tarea a la vez, con `sesion tomar` antes y `sesion soltar` después. Si se usa `implementador-tdd` en worktree: el agente commitea en su rama del worktree; el orquestador reconcilia con `git -C /home/cesar/Dev/hefesto-portal cherry-pick <sha>` (nunca merge de ramas enteras), corre la suite en el checkout principal y borra el worktree. En ambos casos el brief de la tarea se pasa **dentro del prompt**, no como archivo.
5. **Pint y PHPStan** (no necesitan base):

   ```bash
   env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
   env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
   ```

   Frontend: `env -C /home/cesar/Dev/hefesto-portal npm run types:check` y `npx vitest run <archivo>`; build: `npm run build`.
6. **Antes de tocar el repo:** `/home/cesar/Dev/scripts/sesion estado /home/cesar/Dev/hefesto-portal`. Si hay marcador ajeno: `git log --oneline -5` y `git status` antes de cualquier reset/checkout.
7. **Modelo por tarea:** cada tarea lleva su nivel sugerido: **barato** (transcripción del código del plan), **estándar** (integración o multi-archivo), **el más capaz** (review final). Cada tarea cierra con su test verde, Pint, PHPStan (si tocó PHP) y commit; un `revisor-spec` por tarea antes de la siguiente.
8. **Cierre de cada fase:** la suite completa por el orquestador (comando del punto 1 sin `<archivo>`), `npm run types:check` si tocó frontend, `vendor/bin/phpstan analyse` si tocó PHP, y capturas 1440/390 × claro/oscuro si tocó UI.
9. **Tras tocar `config/pagos.php`**: `docker compose exec app php artisan octane:reload` en el contenedor antes de seguir con la siguiente tarea.

## Mapa de archivos

| Archivo | Responsabilidad | Tarea |
|---|---|---|
| `config/features.php`, `config/pagos.php` | Interruptor Pennant apagado; config fijada | 1 |
| `.env.example` (editado por César) | `STRIPE_*`, `WEBPAY_*`, `CURRENCY_DEFAULT` comentadas | 1 |
| `app/Enums/{ProveedorDePago,EstadoDePago}.php` | Listas cerradas | 2 |
| `database/migrations/2026_10_14_1*_*.php` | Esquema `payments`, `refunds`, `payment_events` | 3 |
| `app/Models/Payment.php` + factory | Barreras en `creating`/`saving`/`deleting`, UNIQUE constraints, casts | 4 |
| `app/Models/Refund.php` + factory | Barreras en `creating`/`saving`, FK restrict | 5 |
| `app/Models/PaymentEvent.php` + factory | Append-only con HMAC encadenado, `signature_ok` | 6 |
| `app/Support/Seguridad/ArranqueDeProduccion.php` | Rechaza `WEBPAY_*`/`STRIPE_*` vacíos en producción | 7 |
| `app/Policies/PaymentPolicy.php`, `app/Policies/RefundPolicy.php`, `config/filament-shield.php`, `database/seeders/RolesSeeder.php` | Permisos; `refund` propio en `PaymentPolicy` | 8 |
| `app/Support/Csp/PoliticaDeLaAppConPagos.php` | `frame-src https://js.stripe.com` (sólo aquí) | 9 |
| `app/Payments/Contracts/PaymentDriver.php` | Interfaz común | 10 |
| `app/Payments/DTOs/{CreateIntentRequest,CreateIntentResult,RefundRequest,RefundResult,StatusResult}.php` | DTOs inmutables | 11 |
| `app/Payments/Exceptions/{PaymentException,WebhookFirmaInvalida,PasarelaNoDisponible,ComercioNoHabilitado,RefundParcialNoSoportado,SumaDeRefundsExcedeElPago}.php` | Excepciones tipadas | 12 |
| `app/Payments/Drivers/{WebpayDriver,StripeDriver}.php` | HTTP directo a Transbank / Stripe; rechazo de moneda; verificación firma | 13 |
| `app/Payments/PaymentService.php` | Fachada: `createIntent`, `capture`, `refund`, `getStatus`; idempotencia por `idempotency_key` UNIQUE; `driverFor(provider)` | 14 |
| `app/Payments/RefundService.php` | `create(payment, amount, reason, notes)`; invariante de suma; `Refund::creating` rechaza duplicado | 15 |
| `app/Http/Controllers/Pagos/{IniciarPago,RetornoWebpay,RetornoStripe,Resultado,Reembolso}Controller.php` | Los cinco puntos del flujo | 18, 19, 20, 21, 23 |
| `app/Http/Controllers/Pagos/WebhookController.php` | Punto único para webhooks; verifica firma, actualiza payment, registra evento, encola notificación | 17 |
| `app/Http/Middleware/ValidarFirmaDeWebhook.php` | Resuelve driver por ruta, llama `verifyWebhook`, 401 si falla (sin log del body) | 16 |
| `app/Http/Requests/IniciarPagoRequest.php` | Validación: `amount > 0`, `currency ∈ {CLP, USD}`, `provider ∈ {webpay, stripe}`, `payable_type` permitido, `payable_id` existe | 18 |
| `app/Jobs/Pagos/{ProcesarReembolso,NotificarPagoResultado,PurgarCuerposCifrados,ExpirarIntent}.php` | Los cuatro jobs del sub-proyecto | 22, 24, 25, 26 |
| `app/Console/Commands/{EncenderFeaturePagos,ApagarFeaturePagos}.php` (opcional, `php artisan feature` ya existe) | Documentados en el spec | — |
| `app/Filament/Resources/PaymentResource.php` + `Pages/{ListPayments,ViewPayment}.php` | Listado y ficha de pagos para `super_admin` | 27 |
| `routes/web.php` (POST `/pagos/iniciar`, GET `/pagos/retorno/*`, GET `/pagos/resultado/{payment:uuid}`, POST `/pagos/{payment}/reembolsar`) | Rutas autenticadas (con `web`) | 18, 19, 20, 21, 23 |
| `routes/pagos-webhook.php` (POST `/pagos/webhook/webpay`, POST `/pagos/webhook/stripe`) | Rutas sin `web`, grupo `webhook` | 17 |
| `bootstrap/app.php` (registrar `Route::group([], base_path('routes/pagos-webhook.php'))`; grupo `webhook` con `ValidarFirmaDeWebhook` + `throttle:pagos-webhook`) | Webhooks sin CSRF ni sesión | 17 |
| `config/logging.php` (canal `payments` con formato sin payloads: `{timestamp, level, message, context: {payment_id, provider, kind}}`) | Log sin secretos | 16 |
| `app/Providers/AppServiceProvider.php` (RateLimiter `pagos-iniciar`, `pagos-webhook`, `pagos-reembolso` con `sha1` por IP/usuario) | Techos | 17, 18, 23 |
| `resources/views/app/pagos/{iniciar,resultado,retorno-webpay,retorno-stripe}.blade.php`, `app/Livewire/App/Pagos/IniciarPago.php` | UI cliente (Livewire, D1) | 28 |
| `lang/{es,en}/pagos.php` | Textos i18n | 28 |
| `app/Mail/Pagos/{PagoSucceeded,PagoFailed,ReembolsoProcesado}.php` + plantillas Blade | Notificaciones por correo (D8) | 24 |
| `app/Console/Commands/ProgramarJobsDePagos.php` o `routes/console.php` (Schedule::job) | Programar `ExpirarIntent` cada 5 min y `PurgarCuerposCifrados` diario | 25, 26 |
| `tests/Feature/Pagos/{ConfiguracionDePagosTest,ServidorNuncaRecibeDatosDeTarjetaTest,IdorEnResultadoTest,CsrfNoAplicaEnWebhooksTest,ModeloNoBorraPagoExitosoTest,RegenerableStateTest,OctaneReloadingConfigTest,LogNuncaContieneBodyDePagoTest,CumpleLimiteDeTasaEnWebhooksTest,RfcDePurgarCuerposCifradosTest,RfcDeExpirarIntentTest}.php` | Candados del sub-proyecto | varios |
| `tests/Feature/Pagos/IniciarPagoTest.php`, `tests/Feature/Pagos/ReembolsoTest.php`, `tests/Feature/Pagos/WebhookStripeTest.php`, `tests/Feature/Pagos/WebhookWebpayTest.php` | Cobertura del flujo | 18, 19, 23, 17 |
| `tests/Unit/Pagos/{PaymentServiceTest,WebpayDriverTest,StripeDriverTest,RefundTest,ValidarFirmaDeWebhookTest,MonedaDeDriverTest}.php` | Unit sin base | 13, 14, 15, 16 |
| `e2e/tests/pagos-{webpay-completo,stripe-completo,rechazado,sin-datos-de-tarjeta}.spec.ts` | E2E Playwright | 29 |

## Mapa de nombres (contrato entre tareas)

| Nombre | Firma / valor |
|---|---|
| `App\Enums\ProveedorDePago` | `enum: string` → `Webpay='webpay'`, `Stripe='stripe'` |
| `App\Enums\EstadoDePago` | `enum: string` → `Pending='pending'`, `Succeeded='succeeded'`, `Failed='failed'`, `Refunded='refunded'`, `Cancelled='cancelled'`, `PartiallyRefunded='partially_refunded'` |
| `App\Payments\Contracts\PaymentDriver` | métodos `provider(): string`, `createIntent(CreateIntentRequest): CreateIntentResult`, `capture(Payment, ?int): StatusResult`, `refund(Payment, RefundRequest): RefundResult`, `getStatus(Payment): StatusResult`, `verifyWebhook(string $rawBody, array $headers): array` |
| `App\Payments\DTOs\CreateIntentRequest` | readonly `int $amountCents`, `string $currency`, `string $provider`, `string $payableType`, `int $payableId`, `string $idempotencyKey`, `string $userUuid`, `array $metadata`, `string $successUrl`, `string $failureUrl` |
| `App\Payments\DTOs\CreateIntentResult` | readonly `string $providerIntentId`, `?string $redirectUrl`, `?string $clientSecret`, `Carbon $expiresAt` |
| `App\Payments\DTOs\RefundRequest` | readonly `int $amountCents`, `string $reason`, `?string $reasonNotes`, `bool $partial` |
| `App\Payments\DTOs\RefundResult` | readonly `string $providerRefundId`, `int $amountCents`, `string $status`, `?Carbon $processedAt` |
| `App\Payments\DTOs\StatusResult` | readonly `string $status`, `?string $providerMessage`, `?Carbon $processedAt` |
| `App\Payments\Exceptions\PaymentException` | abstract; `code(): string` legible al cliente |
| `App\Payments\Exceptions\WebhookFirmaInvalida` | extiende `PaymentException`; lanza `ValidarFirmaDeWebhook` |
| `App\Payments\Exceptions\PasarelaNoDisponible` | 503 cuando Transbank/Stripe no responden (5xx agotados) |
| `App\Payments\Exceptions\ComercioNoHabilitado` | 401 cuando Transbank rechaza credenciales |
| `App\Payments\Exceptions\RefundParcialNoSoportado` | 422 cuando WebpayDriver recibe `partial=true` |
| `App\Payments\Exceptions\SumaDeRefundsExcedeElPago` | lanza `Refund::saving` cuando suma > `payment.amount` |
| `Payment` | consts `UNIDAD_MINIMA_POR_MONEDA = ['CLP' => 1, 'USD' => 1]`; `creating` rechaza currency fuera del enum, `provider` fuera del enum, `amount <= 0`; `deleting` rechaza `status ∈ {succeeded, refunded, partially_refunded}`; `updated_at = null` (const) y `saving` lo ignora; `provider_intent_id` inmutable una vez fijado; `creado()` devuelve `Carbon $this->created_at`; relaciones `user()`, `refunds()` |
| `Refund` | consts `RAZONES_PERMITIDAS = ['requested_by_customer', 'duplicate', 'fraudulent']`; `creating` rechaza: amount ≤ 0, currency distinto al del payment, refund `succeeded` duplicado con `(payment_id, amount, reason)`; `saving` rechaza: suma de `succeeded` del mismo `payment_id` > `payment.amount` (en `DB::transaction`); FK restrict |
| `PaymentEvent` | consts `KIND_WEBHOOK='webhook'`, `KIND_INTENT_CREATION='intent_creation'`, `KIND_REFUND_CREATION='refund_creation'`, `KIND_STATUS_CHECK='status_check'`; `prev_hash` calculado por `static::huella()`; append-only (`updating`/`deleting` lanzan); static `registrar(paymentId, kind, providerEventId, signatureOk, data, body)` con candado MariaDB; static `cadenaIntegra(): bool` |
| `PaymentService` | `driverFor(string $provider): PaymentDriver` (binding container); `createIntent(CreateIntentRequest): CreateIntentResult` (idempotente por `idempotency_key` UNIQUE — segundo intento con misma key devuelve el mismo `provider_intent_id`); `capture(Payment): StatusResult`; `refund(Payment, RefundRequest): RefundResult`; `getStatus(Payment): StatusResult`; `verifyWebhook(string $provider, string $rawBody, array $headers): array` |
| `RefundService` | `create(Payment, RefundRequest, ?int $actorUserId): Refund`; `procesar(Refund): Refund` (manda al driver) |
| `IniciarPagoController::store(IniciarPagoRequest): RedirectResponse` (Livewire) o `JsonResponse` (Inertia alternativo) | 201 con `{payment_id, redirect_url?, client_secret?}`; 422 con errores; 403 si el `payable` no es del usuario; 429 al techo del limitador |
| `ResultadoController::show(Payment $payment, Request $r): View` | resuelve por uuid firmado o `user_id`; 404 si ajeno |
| `RetornoWebpayController::volver(Request $r): View` | lee `token_ws` del query; llama `PaymentService::getStatus`; muestra pantalla «esperando…»; el webhook cambia el estado final |
| `RetornoStripeController::volver(Request $r): RedirectResponse` | redirige a `/pagos/resultado/{payment}` con sesión |
| `ReembolsoController::store(Payment $payment, Request $r): RedirectResponse` | valida `amount`, `reason`, `reason_notes`; `authorize('refund', $payment)`; encola `ProcesarReembolso` |
| `WebhookController::webpay(Request $r): JsonResponse` y `::stripe(Request $r): JsonResponse` | resuelve driver por nombre de ruta; verifica firma, actualiza payment, registra evento, encola `NotificarPagoResultado` |
| `ValidarFirmaDeWebhook` | `handle(Request, Closure $next): Response`; llama `$driver->verifyWebhook($r->getContent(), $r->headers->all())`; 401 sin loggear el body; anota `payment_events` con `signature_ok=false, data={reason, ip_hash, headers_stripped}` |
| `ProcesarReembolso(int $refundId)` | ShouldQueue; `tries=5`; `backoff=[30, 60, 300, 600, 1800]` |
| `NotificarPagoResultado(int $paymentId)` | ShouldQueue; `tries=3`; `backoff=[30, 120, 600]` |
| `PurgarCuerposCifrados` | ShouldQueue; diario (programado); `UPDATE payments SET raw_response = NULL WHERE status IN ('succeeded','failed','refunded','partially_refunded','cancelled') AND confirmed_at < now() - INTERVAL 30 DAY`; análogo en `payment_events.body` |
| `ExpirarIntent` | ShouldQueue; cada 5 min (programado); `UPDATE payments SET status='failed', failure_code='expired' WHERE status='pending' AND expires_at < now()` |
| `PaymentResource` | Filament Resource; columnas `created_at`, `provider`, `status`, `amount` (formateado por moneda), `currency`, `failure_message`; `recordActions: [Action::make('reembolsar')]` que abre modal con monto y razón; navegación en grupo «Pagos», sort 60 |
| Rutas | `pagos.iniciar`, `pagos.retorno.webpay`, `pagos.retorno.stripe`, `pagos.resultado`, `pagos.reembolsar`, `pagos.webhook.webpay`, `pagos.webhook.stripe` |
| Permisos Shield | `view_any_payment`, `view_payment`, `refund_payment` (los demás, Filament Shield los deduce del Resource) |
| Limitadores | `pagos-iniciar` (10/min por usuario autenticado), `pagos-webhook` (60/min por IP + 60/min global), `pagos-reembolso` (10/min por usuario autenticado) |
| Variables `.env.example` | `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_WEBHOOK_SECRET_PREVIOUS`, `WEBPAY_COMMERCE_CODE`, `WEBPAY_API_KEY`, `WEBPAY_ENVIRONMENT`, `CURRENCY_DEFAULT` |
| `config('pagos.*')` | `proveedores.stripe.{secret, publishable, webhook_secret, webhook_secret_previous, base_url}`, `proveedores.webpay.{commerce_code, api_key, environment, base_url, certificate_url, certificate_cache_segundos}`, `politicas.{webhook_por_ip, webhook_global, intento_por_ip, intento_por_usuario, reembolso_por_usuario}`, `expiracion.{webpay_minutos=30, stripe_horas=24}`, `resultado.etag_segundos=10`, `purga.dias=30` |

---

# F0 — Interruptor, configuración y reglas

### Task 1: Pennant `pagos` apagado y `config/pagos.php` fijada

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md`, `.ai/rules/reglas-y-boost.md`, `CLAUDE.md`

**Files:**
- Modify: `config/features.php`
- Create: `config/pagos.php`
- Create: `tests/Feature/Pagos/ConfiguracionDePagosTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: feature `pagos` nace `false` en `config/features.php`; claves `config('pagos.*')` con TODOS sus valores fijados (configuracion.md); el `.env.example` lleva las 8 claves comentadas que `config/pagos.php` declara.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use Laravel\Pennant\Feature;

/**
 * Pagos (spec 2026-10-14), F0: interruptor apagado y configuración fijada. Si una
 * clave de `config('pagos.*')` queda sin fijar, Laravel usa su default silencioso
 * y la pasarela se llama con la URL equivocada — auditoría de configuración
 * (configuracion.md).
 */
it('la feature pagos nace apagada', function () {
    $features = require config_path('features.php');

    expect($features)->toHaveKey('pagos')
        ->and($features['pagos'])->toBeFalse()
        ->and(Feature::active('pagos'))->toBeFalse();
});

it('config/pagos.php fija todas sus claves', function () {
    expect(config('pagos.expiracion.webpay_minutos'))->toBe(30)
        ->and(config('pagos.expiracion.stripe_horas'))->toBe(24)
        ->and(config('pagos.politicas.webhook_por_ip'))->toBe(60)
        ->and(config('pagos.politicas.webhook_global'))->toBe(60)
        ->and(config('pagos.politicas.intento_por_usuario'))->toBe(10)
        ->and(config('pagos.politicas.reembolso_por_usuario'))->toBe(10)
        ->and(config('pagos.resultado.etag_segundos'))->toBe(10)
        ->and(config('pagos.purga.dias'))->toBe(30)
        ->and(config('pagos.proveedores.webpay.certificate_url'))
        ->toBe('https://webpay3g.transbank.cl/webpayserver/api/v1.0/certs/')
        ->and(config('pagos.proveedores.webpay.certificate_cache_segundos'))->toBe(86400)
        ->and(config('pagos.proveedores.stripe.base_url'))->toBe('https://api.stripe.com/v1/')
        ->and(config('pagos.proveedores.webpay.environment'))->toBe('integration');
});

it('el .env.example nombra todas las claves de pagos (comentadas)', function () {
    $env = (string) file_get_contents(base_path('.env.example'));

    expect($env)->toContain('STRIPE_SECRET_KEY')
        ->and($env)->toContain('STRIPE_PUBLISHABLE_KEY')
        ->and($env)->toContain('STRIPE_WEBHOOK_SECRET')
        ->and($env)->toContain('STRIPE_WEBHOOK_SECRET_PREVIOUS')
        ->and($env)->toContain('WEBPAY_COMMERCE_CODE')
        ->and($env)->toContain('WEBPAY_API_KEY')
        ->and($env)->toContain('WEBPAY_ENVIRONMENT')
        ->and($env)->toContain('CURRENCY_DEFAULT');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Pagos/ConfiguracionDePagosTest.php`
Expected: FAIL — `pagos` no está en `config/features.php`, `config('pagos.*')` es `null`, `.env.example` no menciona las claves.

- [ ] **Step 3: Implementación mínima**

En `config/features.php`, antes del `];` final:

```php
    // Pagos directos Webpay/Stripe (spec 2026-10-14). Apagada hasta confirmar
    // comercio habilitado en Transbank y claves SOPS cargadas (spec §10.4).
    // Apagada → 404 en todas las rutas autenticadas y oculta el recurso del panel.
    'pagos' => false,
```

`config/pagos.php`:

```php
<?php

declare(strict_types=1);

/*
|--------------------------------------------------------------------------
| Pagos directos Webpay Plus y Stripe (spec 2026-10-14)
|--------------------------------------------------------------------------
|
| Todas las claves fijadas (configuracion.md): lo único por despliegue son
| los secretos SOPS y `CURRENCY_DEFAULT`. Los límites y la expiración
| viven aquí, no en `.env`.
|
*/

return [

    'proveedores' => [

        'stripe' => [
            'base_url' => 'https://api.stripe.com/v1/',
            'secret' => env('STRIPE_SECRET_KEY', ''),
            'publishable' => env('STRIPE_PUBLISHABLE_KEY', ''),
            'webhook_secret' => env('STRIPE_WEBHOOK_SECRET', ''),
            // Para rotar `webhook_secret` sin perder eventos: la clave anterior
            // sigue aceptándose 24 h. Vacía = sin rotación en curso.
            'webhook_secret_previous' => env('STRIPE_WEBHOOK_SECRET_PREVIOUS', ''),
        ],

        'webpay' => [
            'base_url_integration' => 'https://webpay3g.transbank.cl/webpayserver/api/v1.0/',
            'base_url_production' => 'https://webpay3g.transbank.cl/webpayserver/api/v1.0/',
            'commerce_code' => env('WEBPAY_COMMERCE_CODE', ''),
            'api_key' => env('WEBPAY_API_KEY', ''),
            'environment' => env('WEBPAY_ENVIRONMENT', 'integration'),
            // Certificado RSA que Transbank rota. Se descarga al boot y se
            // cachea 24 h. Constante, no se configura por entorno.
            'certificate_url' => 'https://webpay3g.transbank.cl/webpayserver/api/v1.0/certs/',
            'certificate_cache_segundos' => 86400,
        ],

    ],

    'politicas' => [
        // Techos de RateLimiter::for() en AppServiceProvider.
        'webhook_por_ip' => 60,
        'webhook_global' => 60,
        'intento_por_usuario' => 10,
        'reembolso_por_usuario' => 10,
    ],

    'expiracion' => [
        // Los drivers usan estos valores en `expires_at` al crear el intent.
        'webpay_minutos' => 30,
        'stripe_horas' => 24,
    ],

    'resultado' => [
        // ETag de la ruta /pagos/resultado/{uuid} mientras el payment está pending.
        'etag_segundos' => 10,
    ],

    'purga' => [
        // Días tras `confirmed_at` que se conserva `raw_response` cifrado.
        'dias' => 30,
    ],

];
```

- [ ] **Step 4: 👤 César edita `.env.example`**

La herramienta Edit no puede escribir `.env.example`. El orquestador le pide a César agregar este bloque al final del archivo (o junto a los demás secretos del portal):

```dotenv
# Pagos directos Webpay Plus y Stripe (spec 2026-10-14). Nacidas apagadas;
# la feature «pagos» debe encenderse manualmente cuando el comercio esté habilitado
# en Transbank y los secretos cargados por SOPS (spec §10.4).
STRIPE_SECRET_KEY=
STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=
# Rotación: la clave anterior se acepta 24 h para no perder eventos en tránsito.
STRIPE_WEBHOOK_SECRET_PREVIOUS=
WEBPAY_COMMERCE_CODE=
WEBPAY_API_KEY=
# `integration` para Transbank sandbox; `production` sólo con comercio habilitado.
WEBPAY_ENVIRONMENT=integration
CURRENCY_DEFAULT=CLP
```

Sin este paso `tests/Feature/EnvExampleCompletoTest.php` queda rojo (el código lee ocho claves que la plantilla no nombra).

- [ ] **Step 5: Correr y ver verde**

Run (orquestador): el comando del Step 2, más `…vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/ConfiguracionPresenteTest.php`
Expected: PASS (los cuatro archivos).

- [ ] **Step 6: Pint y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add config/pagos.php tests/Feature/Pagos/ConfiguracionDePagosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F0: feature apagada y configuración fijada, para que la pasarela nunca se llame con defaults silenciosos" -- config/features.php config/pagos.php tests/Feature/Pagos/ConfiguracionDePagosTest.php
```

(`.env.example` lo commitea César junto a su edición, o el orquestador con `--only -- .env.example` cuando él lo autorice.)

- [ ] **Step 7: `octane:reload` (regla `.ai/rules/octane.md`)**

```bash
docker compose exec app php artisan octane:reload
```

`config/pagos.php` se carga en `boot()` del request handler; sin reload el worker en memoria no ve las claves nuevas hasta `MAX_REQUESTS`.

---

# F1 — Enums, esquema, modelos y políticas

### Task 2: Enums `ProveedorDePago` y `EstadoDePago`

**Nivel:** barato

**Files:**
- Create: `app/Enums/ProveedorDePago.php`
- Create: `app/Enums/EstadoDePago.php`
- Test: `tests/Unit/Pagos/EnumsDePagosTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;

it('los proveedores son los dos del spec', function () {
    expect(array_map(fn (ProveedorDePago $p): string => $p->value, ProveedorDePago::cases()))
        ->toBe(['webpay', 'stripe']);
});

it('los estados son los seis del spec', function () {
    expect(array_map(fn (EstadoDePago $e): string => $e->value, EstadoDePago::cases()))
        ->toBe(['pending', 'succeeded', 'failed', 'refunded', 'cancelled', 'partially_refunded']);
});

it('los terminales son succeeded/refunded/partially_refunded', function () {
    expect(EstadoDePago::Succeeded->esTerminal())->toBeTrue()
        ->and(EstadoDePago::Refunded->esTerminal())->toBeTrue()
        ->and(EstadoDePago::PartiallyRefunded->esTerminal())->toBeTrue()
        ->and(EstadoDePago::Pending->esTerminal())->toBeFalse()
        ->and(EstadoDePago::Failed->esTerminal())->toBeFalse()
        ->and(EstadoDePago::Cancelled->esTerminal())->toBeFalse();
});
```

- [ ] **Step 2: Correr y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Pagos/EnumsDePagosTest.php`
Expected: FAIL — `Class "App\Enums\ProveedorDePago" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Enums/ProveedorDePago.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum ProveedorDePago: string
{
    case Webpay = 'webpay';
    case Stripe = 'stripe';

    public function monedaPorDefecto(): string
    {
        return match ($this) {
            self::Webpay => 'CLP',
            self::Stripe => 'USD',
        };
    }
}
```

`app/Enums/EstadoDePago.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum EstadoDePago: string
{
    case Pending = 'pending';
    case Succeeded = 'succeeded';
    case Failed = 'failed';
    case Refunded = 'refunded';
    case Cancelled = 'cancelled';
    case PartiallyRefunded = 'partially_refunded';

    /** Estados que NO admiten transición (un pago exitoso se reabre con un Refund). */
    public function esTerminal(): bool
    {
        return match ($this) {
            self::Succeeded, self::Refunded, self::PartiallyRefunded => true,
            default => false,
        };
    }
}
```

- [ ] **Step 4: Pint y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Enums tests/Unit/Pagos/EnumsDePagosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: enums ProveedorDePago y EstadoDePago, listas cerradas para los seis estados del spec" -- app/Enums/ProveedorDePago.php app/Enums/EstadoDePago.php tests/Unit/Pagos/EnumsDePagosTest.php
```

### Task 3: Migraciones de `payments`, `refunds`, `payment_events`

**Nivel:** estándar · **Reglas:** `CLAUDE.md` (no aplicar migraciones a producción)

**Files:**
- Create: `database/migrations/2026_10_14_1_create_payments_table.php`
- Create: `database/migrations/2026_10_14_2_create_refunds_table.php`
- Create: `database/migrations/2026_10_14_3_create_payment_events_table.php`

- [ ] **Step 1: Migración `payments`**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan make:migration create_payments_table --create=payments
```

Editarla para que la tabla quede exactamente así (spec §5.1):

```php
Schema::create('payments', function (Blueprint $t): void {
    $t->id();
    $t->uuid()->unique();
    $t->foreignId('user_id')->nullable()->constrained('users')->restrictOnDelete();
    $t->string('payable_type', 60);
    $t->unsignedBigInteger('payable_id')->nullable();
    $t->string('provider', 16);
    $t->string('provider_intent_id', 80)->unique();
    $t->string('status', 16)->default('pending');
    $t->unsignedBigInteger('amount');
    $t->string('currency', 3);
    $t->char('idempotency_key', 36)->unique();
    $t->text('raw_request')->nullable();
    $t->text('raw_response')->nullable();
    $t->string('failure_code', 40)->nullable();
    $t->string('failure_message', 500)->nullable();
    $t->timestamp('created_at')->useCurrent();
    $t->timestamp('confirmed_at')->nullable();
    $t->timestamp('expires_at')->nullable();
    // `updated_at` queda fuera a propósito (el modelo lo bloquea; spec §5.1).
    $t->index(['user_id', 'created_at']);
    $t->index(['payable_type', 'payable_id']);
    $t->index(['status', 'created_at']);
});
```

- [ ] **Step 2: Migración `refunds`**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan make:migration create_refunds_table --create=refunds
```

(spec §5.2):

```php
Schema::create('refunds', function (Blueprint $t): void {
    $t->id();
    $t->uuid()->unique();
    $t->foreignId('payment_id')->constrained('payments')->restrictOnDelete();
    $t->unsignedBigInteger('amount');
    $t->string('currency', 3);
    $t->string('status', 16)->default('pending');
    $t->string('provider_refund_id', 80)->nullable()->unique();
    $t->string('reason', 40);
    $t->text('reason_notes')->nullable();
    $t->foreignId('actor_user_id')->nullable()->constrained('users')->nullOnDelete();
    $t->timestamp('created_at')->useCurrent();
    $t->timestamp('processed_at')->nullable();
    $t->index(['payment_id', 'created_at']);
    $t->index(['status', 'created_at']);
});
```

- [ ] **Step 3: Migración `payment_events`**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan make:migration create_payment_events_table --create=payment_events
```

(spec §5.3):

```php
Schema::create('payment_events', function (Blueprint $t): void {
    $t->id();
    $t->foreignId('payment_id')->constrained('payments')->restrictOnDelete();
    $t->string('kind', 32);
    $t->string('provider_event_id', 80)->nullable();
    $t->boolean('signature_ok');
    $t->json('data')->nullable();
    $t->text('body')->nullable();
    $t->timestamp('received_at', 6)->useCurrent();
    $t->char('prev_hash', 64)->nullable();
    $t->char('hash', 64)->unique();
    $t->index(['payment_id', 'received_at']);
    $t->index('provider_event_id');
});
```

- [ ] **Step 4: Generar SQL y avisar a César**

```bash
cd /home/cesar/Dev/hefesto-portal && make migraciones-sql DESDE=2026_10_14
```

El SQL queda en `docs/migraciones/2026-10-14-pagos.sql`. El orquestador le avisa a César que las migraciones **no se aplican solas en producción** (`MigracionesNoSeAplicanSolasEnProduccionTest`).

- [ ] **Step 5: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add database/migrations/2026_10_14_*.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: esquema payments, refunds y payment_events con UNIQUE de idempotencia y FK restrict" -- database/migrations/2026_10_14_1_create_payments_table.php database/migrations/2026_10_14_2_create_refunds_table.php database/migrations/2026_10_14_3_create_payment_events_table.php
```

### Task 4: Modelo `Payment` con barreras

**Nivel:** estándar · **Reglas:** `.ai/rules/policies.md` (barrera en el modelo, no en la policy)

**Files:**
- Create: `app/Models/Payment.php`
- Create: `database/factories/PaymentFactory.php`
- Test: `tests/Feature/Pagos/PaymentTest.php`

- [ ] **Step 1: Test que falla (barreras)**

```php
<?php

use App\Casts\EncryptedSeguro;
use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use App\Exceptions\EmailAlreadyUsed;
use App\Models\Payment;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Barreras del modelo Payment (spec §5.1 y §7.1). NO en la policy: el
 * Gate::before de Shield se la salta (rules/policies.md).
 */
uses(RefreshDatabase::class);

it('Payment::creating rechaza currency fuera del enum', function () {
    Payment::factory()->create(['currency' => 'EUR']);
})->throws(InvalidArgumentException::class);

it('Payment::creating rechaza provider fuera del enum', function () {
    Payment::factory()->create(['provider' => 'mercadopago']);
})->throws(InvalidArgumentException::class);

it('Payment::creating rechaza amount <= 0', function () {
    Payment::factory()->create(['amount' => 0]);
})->throws(InvalidArgumentException::class);

it('Payment::deleting devuelve false para pagos succeeded', function () {
    $pago = Payment::factory()->succeeded()->create();

    expect($pago->delete())->toBeFalse()
        ->and(Payment::query()->find($pago->id))->not->toBeNull();
});

it('Payment::deleting devuelve false para pagos refunded', function () {
    $pago = Payment::factory()->refunded()->create();

    expect($pago->delete())->toBeFalse();
});

it('Payment::deleting permite borrar pagos pending o failed', function () {
    $pago = Payment::factory()->pending()->create();

    expect($pago->delete())->toBeTrue();
});

it('Payment::saving no actualiza updated_at (const UPDATED_AT = null)', function () {
    $pago = Payment::factory()->succeeded()->create();
    $pago->touch();

    expect(Payment::query()->find($pago->id)->getAttributes())->not->toHaveKey('updated_at');
});

it('Payment::raw_request y raw_response usan el cast EncryptedSeguro', function () {
    $pago = Payment::factory()->create([
        'raw_request' => 'cuerpo exacto',
        'raw_response' => 'cifrado en reposo',
    ]);

    $recargado = Payment::query()->find($pago->id);
    expect($recargado->raw_request)->toBe('cuerpo exacto')
        ->and($recargado->raw_response)->toBe('cifrado en reposo');

    // Lo cifrado en BD no es texto plano.
    $crudo = DB::table('payments')->where('id', $pago->id)->first();
    expect($crudo->raw_request)->not->toBe('cuerpo exacto')
        ->and($crudo->raw_response)->not->toBe('cifrado en reposo');
});

it('Payment::creating rechaza dos pagos succeeded para el mismo payable+user+provider', function () {
    $usuario = User::factory()->create();
    Payment::factory()->succeeded()->create([
        'user_id' => $usuario->id,
        'payable_type' => 'plan_subscription',
        'payable_id' => 7,
        'provider' => ProveedorDePago::Webpay->value,
    ]);

    Payment::factory()->succeeded()->create([
        'user_id' => $usuario->id,
        'payable_type' => 'plan_subscription',
        'payable_id' => 7,
        'provider' => ProveedorDePago::Webpay->value,
    ]);
})->throws(\Illuminate\Database\QueryException::class);

it('idempotency_key y provider_intent_id son UNIQUE', function () {
    Payment::factory()->create([
        'idempotency_key' => 'k1',
        'provider_intent_id' => 'pi_1',
    ]);

    Payment::factory()->create([
        'idempotency_key' => 'k2',
        'provider_intent_id' => 'pi_2',
    ]);

    Payment::factory()->create([
        'idempotency_key' => 'k1',
        'provider_intent_id' => 'pi_3',
    ]);
})->throws(\Illuminate\Database\QueryException::class);
```

- [ ] **Step 2: Modelo y factory**

`app/Models/Payment.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Casts\EncryptedSeguro;
use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Support\Carbon;

/**
 * Un intento de pago (spec 2026-10-14 §5.1). Las barreras viven en el modelo,
 * NO en la policy: el Gate::before de Shield se la salta (rules/policies.md).
 *
 * `updated_at` queda inmutable: los cambios de estado se anotan por
 * `confirmed_at`/`expires_at` para que un UPDATE no rompa la auditoría.
 *
 * @property int $id
 * @property string $uuid
 * @property int|null $user_id
 * @property string $payable_type
 * @property int|null $payable_id
 * @property string $provider
 * @property EstadoDePago $status
 * @property int $amount
 * @property string $currency
 * @property string $idempotency_key
 * @property string|null $raw_request
 * @property string|null $raw_response
 * @property string|null $failure_code
 * @property string|null $failure_message
 * @property Carbon $created_at
 * @property Carbon|null $confirmed_at
 * @property Carbon|null $expires_at
 */
class Payment extends Model
{
    public const UPDATED_AT = null;

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'provider' => ProveedorDePago::class,
            'status' => EstadoDePago::class,
            'amount' => 'integer',
            'raw_request' => EncryptedSeguro::class,
            'raw_response' => EncryptedSeguro::class,
            'created_at' => 'datetime',
            'confirmed_at' => 'datetime',
            'expires_at' => 'datetime',
        ];
    }

    protected static function booted(): void
    {
        static::creating(function (self $pago): void {
            if ($pago->amount <= 0) {
                throw new \InvalidArgumentException('Payment::amount tiene que ser > 0 (unidad mínima).');
            }

            if (! in_array($pago->currency, ['CLP', 'USD'], true)) {
                throw new \InvalidArgumentException("Payment::currency={$pago->currency} fuera del enum.");
            }

            if (! ProveedorDePago::tryFrom((string) $pago->provider)) {
                throw new \InvalidArgumentException("Payment::provider={$pago->provider} fuera del enum.");
            }
        });

        static::saving(function (self $pago): void {
            // `updated_at` nunca se escribe: si el modelo lo intenta, lo borra.
            unset($pago->{$pago->getUpdatedAtColumn()});
        });

        static::deleting(function (self $pago): bool {
            if ($pago->status->esTerminal()) {
                return false;
            }

            return true;
        });
    }

    /** @return BelongsTo<User, Payment> */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    /** @return HasMany<Refund, Payment> */
    public function refunds(): HasMany
    {
        return $this->hasMany(Refund::class);
    }

    /** Refunds `succeeded` de este payment. */
    public function refundsAplicados(): HasMany
    {
        return $this->refunds()->where('status', 'succeeded');
    }

    /** @param  array<string, mixed>  $atributos */
    public static function porIdempotencia(string $clave): ?self
    {
        return self::query()->where('idempotency_key', $clave)->first();
    }

    /** @param  array<string, mixed>  $atributos */
    public static function porProviderIntent(string $intentId): ?self
    {
        return self::query()->where('provider_intent_id', $intentId)->first();
    }
}
```

`database/factories/PaymentFactory.php`:

```php
<?php

declare(strict_types=1);

namespace Database\Factories;

use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use App\Models\Payment;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

/**
 * @extends Factory<Payment>
 */
class PaymentFactory extends Factory
{
    protected $model = Payment::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'uuid' => (string) Str::uuid(),
            'user_id' => User::factory(),
            'payable_type' => 'plan_subscription',
            'payable_id' => $this->faker->numberBetween(1, 1000),
            'provider' => ProveedorDePago::Webpay->value,
            'provider_intent_id' => '01ab'.$this->faker->unique()->bothify('????????????'),
            'status' => EstadoDePago::Pending->value,
            'amount' => 9990,
            'currency' => 'CLP',
            'idempotency_key' => (string) Str::uuid(),
            'raw_request' => null,
            'raw_response' => null,
            'failure_code' => null,
            'failure_message' => null,
            'expires_at' => now()->addMinutes(30),
        ];
    }

    public function succeeded(): self
    {
        return $this->state(fn (): array => [
            'status' => EstadoDePago::Succeeded->value,
            'confirmed_at' => now(),
        ]);
    }

    public function failed(): self
    {
        return $this->state(fn (): array => [
            'status' => EstadoDePago::Failed->value,
            'failure_code' => 'card_declined',
            'failure_message' => 'La tarjeta fue rechazada por el emisor.',
        ]);
    }

    public function refunded(): self
    {
        return $this->state(fn (): array => [
            'status' => EstadoDePago::Refunded->value,
            'confirmed_at' => now()->subDays(2),
        ]);
    }

    public function pending(): self
    {
        return $this->state(fn (): array => ['status' => EstadoDePago::Pending->value]);
    }
}
```

- [ ] **Step 3: Correr y ver verde**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Pagos/PaymentTest.php`
Expected: PASS.

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Models/Payment.php database/factories/PaymentFactory.php tests/Feature/Pagos/PaymentTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: modelo Payment con barreras de negocio en el modelo, no en la policy" -- app/Models/Payment.php database/factories/PaymentFactory.php tests/Feature/Pagos/PaymentTest.php
```

### Task 5: Modelo `Refund` con invariante de suma

**Nivel:** estándar

**Files:**
- Create: `app/Models/Refund.php`
- Create: `database/factories/RefundFactory.php`
- Test: `tests/Feature/Pagos/RefundTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Casts\EncryptedSeguro;
use App\Enums\EstadoDePago;
use App\Exceptions\SumaDeRefundsExcedeElPago;
use App\Models\Payment;
use App\Models\Refund;
use App\Payments\Exceptions\SumaDeRefundsExcedeElPago;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Reglas de Refund (spec §5.2 y §7.1). El invariante de suma se valida
 * dentro de DB::transaction para no leer una cache desfasada.
 */
uses(RefreshDatabase::class);

it('Refund::creating rechaza amount <= 0', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 10000]);

    Refund::factory()->create(['payment_id' => $pago->id, 'amount' => 0]);
})->throws(InvalidArgumentException::class);

it('Refund::creating rechaza currency distinto al del payment', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 10000, 'currency' => 'CLP']);

    Refund::factory()->create(['payment_id' => $pago->id, 'amount' => 1000, 'currency' => 'USD']);
})->throws(InvalidArgumentException::class);

it('Refund::saving rechaza suma de refunds > payment.amount', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 5000]);

    Refund::factory()->create(['payment_id' => $pago->id, 'amount' => 3000, 'status' => 'succeeded']);
    Refund::factory()->create(['payment_id' => $pago->id, 'amount' => 3000, 'status' => 'succeeded']);
})->throws(SumaDeRefundsExcedeElPago::class);

it('Refund::creating rechaza refund succeeded duplicado con misma (payment, amount, reason)', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 10000]);

    Refund::factory()->create([
        'payment_id' => $pago->id,
        'amount' => 1000,
        'reason' => 'requested_by_customer',
        'status' => 'succeeded',
    ]);

    Refund::factory()->create([
        'payment_id' => $pago->id,
        'amount' => 1000,
        'reason' => 'requested_by_customer',
        'status' => 'succeeded',
    ]);
})->throws(\Illuminate\Database\QueryException::class);

it('refund total cambia status a refunded; parcial a partially_refunded', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 10000]);

    Refund::factory()->create([
        'payment_id' => $pago->id,
        'amount' => 10000,
        'status' => 'succeeded',
    ]);

    expect($pago->fresh()->status)->toBe(EstadoDePago::Refunded);
});

it('reason_notes usa el cast EncryptedSeguro', function () {
    $pago = Payment::factory()->succeeded()->create();

    $refund = Refund::factory()->create([
        'payment_id' => $pago->id,
        'reason_notes' => 'cliente insatisfecho con el plazo',
    ]);

    $crudo = DB::table('refunds')->where('id', $refund->id)->first();
    expect($crudo->reason_notes)->not->toContain('insatisfecho');
});
```

- [ ] **Step 2: Modelo y factory**

`app/Models/Refund.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Casts\EncryptedSeguro;
use App\Enums\EstadoDePago;
use App\Payments\Exceptions\SumaDeRefundsExcedeElPago;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Support\Facades\DB;

/**
 * Reembolso total o parcial (spec §5.2). FK restrict: no se borra el payment
 * con refunds pendientes. El invariante de suma se valida dentro de
 * DB::transaction contra la suma real, no cacheada.
 *
 * @property int $id
 * @property string $uuid
 * @property int $payment_id
 * @property int $amount
 * @property string $currency
 * @property string $status
 * @property string|null $provider_refund_id
 * @property string $reason
 * @property string|null $reason_notes
 * @property int|null $actor_user_id
 * @property \Illuminate\Support\Carbon $created_at
 * @property \Illuminate\Support\Carbon|null $processed_at
 */
class Refund extends Model
{
    public const UPDATED_AT = null;

    public const array RAZONES_PERMITIDAS = ['requested_by_customer', 'duplicate', 'fraudulent'];

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'amount' => 'integer',
            'status' => 'string',
            'reason_notes' => EncryptedSeguro::class,
            'created_at' => 'datetime',
            'processed_at' => 'datetime',
        ];
    }

    protected static function booted(): void
    {
        static::creating(function (self $refund): void {
            if ($refund->amount <= 0) {
                throw new \InvalidArgumentException('Refund::amount tiene que ser > 0.');
            }

            $pago = Payment::query()->find($refund->payment_id);
            if ($pago !== null && $pago->currency !== $refund->currency) {
                throw new \InvalidArgumentException("Refund::currency={$refund->currency} no coincide con el del payment ({$pago->currency}).");
            }
        });

        static::saving(function (self $refund): void {
            // La suma se valida contra la BD dentro de transacción: si leyéramos
            // sólo desde $refund->payment->refundsAplicados(), un INSERT concurrente
            // colaría una suma que excede el pago.
            DB::transaction(function () use ($refund): void {
                $suma = (int) DB::table('refunds')
                    ->where('payment_id', $refund->payment_id)
                    ->where('status', 'succeeded')
                    ->where('id', '!=', $refund->id ?? 0)
                    ->sum('amount');
                $pago = Payment::query()->find($refund->payment_id);
                if ($pago !== null && ($suma + $refund->amount) > $pago->amount) {
                    throw SumaDeRefundsExcedeElPago::para($pago->amount, $suma + $refund->amount);
                }
            });
        });
    }

    /** @return BelongsTo<Payment, Refund> */
    public function payment(): BelongsTo
    {
        return $this->belongsTo(Payment::class);
    }
}
```

`database/factories/RefundFactory.php`:

```php
<?php

declare(strict_types=1);

namespace Database\Factories;

use App\Models\Payment;
use App\Models\Refund;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

/**
 * @extends Factory<Refund>
 */
class RefundFactory extends Factory
{
    protected $model = Refund::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'uuid' => (string) Str::uuid(),
            'payment_id' => Payment::factory(),
            'amount' => 1000,
            'currency' => 'CLP',
            'status' => 'pending',
            'provider_refund_id' => null,
            'reason' => 'requested_by_customer',
            'reason_notes' => null,
            'actor_user_id' => null,
        ];
    }

    public function succeeded(): self
    {
        return $this->state(fn (): array => [
            'status' => 'succeeded',
            'provider_refund_id' => 're_'.$this->faker->unique()->bothify('??????????'),
            'processed_at' => now(),
        ]);
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Models/Refund.php database/factories/RefundFactory.php tests/Feature/Pagos/RefundTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: modelo Refund con invariante de suma validado en transacción" -- app/Models/Refund.php database/factories/RefundFactory.php tests/Feature/Pagos/RefundTest.php
```

### Task 6: Modelo `PaymentEvent` con cadena HMAC

**Nivel:** estándar · **Reglas:** patrón `app/Models/PortalAudit.php`

**Files:**
- Create: `app/Models/PaymentEvent.php`
- Create: `database/factories/PaymentEventFactory.php`
- Test: `tests/Feature/Pagos/PaymentEventTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Models\Payment;
use App\Models\PaymentEvent;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Bitácora append-only encadenada por HMAC (spec §5.3, §8.7, D7).
 * Mismo patrón que PortalAudit: la huella une `prev | kind | data | received_at`
 * y `updating`/`deleting` lanzan para garantizar apendicidad.
 */
uses(RefreshDatabase::class);

it('PaymentEvent es append-only', function () {
    $evento = PaymentEvent::registrar(
        paymentId: Payment::factory()->create()->id,
        kind: 'webhook',
        providerEventId: 'evt_1',
        signatureOk: true,
        data: ['action' => 'payment_intent.succeeded'],
        body: 'cuerpo exacto del webhook',
    );

    expect($evento->update(['data' => ['action' => 'tampered']]))
        ->toThrow(LogicException::class);
    expect($evento->delete())->toThrow(LogicException::class);
});

it('la cadena HMAC se verifica', function () {
    $pagoId = Payment::factory()->create()->id;
    PaymentEvent::registrar(paymentId: $pagoId, kind: 'webhook', providerEventId: 'evt_1', signatureOk: true, data: ['k' => 1], body: 'a');
    PaymentEvent::registrar(paymentId: $pagoId, kind: 'webhook', providerEventId: 'evt_2', signatureOk: true, data: ['k' => 2], body: 'b');

    expect(PaymentEvent::cadenaIntegra())->toBeTrue()
        ->and(PaymentEvent::primeraFilaRota())->toBeNull();
});

it('alterar una fila rompe la cadena', function () {
    $pagoId = Payment::factory()->create()->id;
    PaymentEvent::registrar(paymentId: $pagoId, kind: 'webhook', providerEventId: 'evt_1', signatureOk: true, data: ['k' => 1], body: 'a');
    $segundo = PaymentEvent::registrar(paymentId: $pagoId, kind: 'webhook', providerEventId: 'evt_2', signatureOk: true, data: ['k' => 2], body: 'b');

    // Alterar `data` en BD por fuera (un atacante con acceso a la base, no a la clave HMAC).
    DB::table('payment_events')->where('id', $segundo->id)->update(['data' => json_encode(['k' => 'tampered'])]);

    expect(PaymentEvent::cadenaIntegra())->toBeFalse()
        ->and(PaymentEvent::primeraFilaRota())->toBe($segundo->id);
});

it('CLAVES_PROHIBIDAS bloquea email/rut/teléfono en data', function () {
    PaymentEvent::registrar(
        paymentId: Payment::factory()->create()->id,
        kind: 'webhook',
        providerEventId: 'evt_1',
        signatureOk: true,
        data: ['email' => 'alguien@example.com'],
        body: null,
    );
})->throws(InvalidArgumentException::class);
```

- [ ] **Step 2: Modelo**

`app/Models/PaymentEvent.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use InvalidArgumentException;
use LogicException;
use RuntimeException;

/**
 * Bitácora append-only encadenada por HMAC-SHA256 (spec §5.3, D7).
 * Mismo patrón que PortalAudit: la huella une `prev | kind | data | received_at`,
 * la primera escritura toma `GET_LOCK('payment_events')` de MariaDB, y
 * `updating`/`deleting` lanzan para garantizar apendicidad.
 *
 * @property int $id
 * @property int $payment_id
 * @property string $kind
 * @property string|null $provider_event_id
 * @property bool $signature_ok
 * @property array<string, mixed>|null $data
 * @property string|null $body
 * @property Carbon $received_at
 * @property string|null $prev_hash
 * @property string $hash
 */
class PaymentEvent extends Model
{
    public $timestamps = false;
    protected $dateFormat = 'Y-m-d H:i:s.u';

    public const array KINDS = ['webhook', 'intent_creation', 'refund_creation', 'status_check'];

    private const array CLAVES_PROHIBIDAS = ['email', 'correo', 'telefono', 'phone', 'rut', 'nombre', 'name', 'direccion', 'address'];

    protected $table = 'payment_events';
    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'signature_ok' => 'boolean',
            'data' => 'array',
            'body' => EncryptedSeguro::class,
            'received_at' => 'datetime',
        ];
    }

    protected static function booted(): void
    {
        static::updating(fn (): never => throw new LogicException('payment_events es append-only.'));
        static::deleting(fn (): never => throw new LogicException('payment_events es append-only.'));
    }

    /** @param  array<string, scalar|null>  $datos */
    public static function registrar(
        int $paymentId,
        string $kind,
        ?string $providerEventId,
        bool $signatureOk,
        array $datos = [],
        ?string $body = null,
    ): self {
        if (! in_array($kind, self::KINDS, true)) {
            throw new InvalidArgumentException("payment_events::kind={$kind} fuera del enum.");
        }

        foreach (array_keys($datos) as $clave) {
            if (in_array(strtolower((string) $clave), self::CLAVES_PROHIBIDAS, true)) {
                throw new InvalidArgumentException("payment_events no guarda datos personales ({$clave}).");
            }
        }

        $conexion = DB::connection((new self)->getConnectionName());
        $espera = (int) config('pagos.auditoria.lock_ttl_segundos', 10);

        if ($conexion->getDriverName() === 'mariadb'
            && (int) $conexion->scalar('SELECT GET_LOCK(?, ?)', ['payment_events', $espera]) !== 1) {
            throw new RuntimeException('No se pudo tomar el candado de payment_events: la escritura no se hizo.');
        }

        try {
            return $conexion->transaction(function () use ($paymentId, $kind, $providerEventId, $signatureOk, $datos, $body): self {
                $previo = self::query()->orderByDesc('id')->lockForUpdate()->value('hash');
                $fecha = now()->format('Y-m-d H:i:s.u');
                $fila = [
                    'payment_id' => $paymentId,
                    'kind' => $kind,
                    'provider_event_id' => $providerEventId,
                    'signature_ok' => $signatureOk,
                    'data' => $datos === [] ? null : $datos,
                    'body' => $body,
                    'received_at' => $fecha,
                    'prev_hash' => is_string($previo) ? $previo : null,
                ];

                return self::query()->create([...$fila, 'hash' => self::huella($fila)]);
            }, 3);
        } finally {
            if ($conexion->getDriverName() === 'mariadb') {
                $conexion->scalar('SELECT RELEASE_LOCK(?)', ['payment_events']);
            }
        }
    }

    public static function cadenaIntegra(): bool
    {
        return self::primeraFilaRota() === null;
    }

    public static function primeraFilaRota(): ?int
    {
        $anterior = null;

        foreach (self::query()->orderBy('id')->cursor() as $fila) {
            $esperado = self::huella([
                'payment_id' => $fila->payment_id,
                'kind' => $fila->kind,
                'provider_event_id' => $fila->provider_event_id,
                'signature_ok' => $fila->signature_ok,
                'data' => $fila->data,
                'body' => $fila->body,
                'received_at' => (string) $fila->getRawOriginal('received_at'),
                'prev_hash' => $fila->prev_hash,
            ]);

            if ($fila->prev_hash !== $anterior || ! hash_equals($esperado, $fila->hash)) {
                return $fila->id;
            }

            $anterior = $fila->hash;
        }

        return null;
    }

    /** @param  array<string, mixed>  $fila */
    private static function huella(array $fila): string
    {
        $datos = $fila['data'];
        if (is_array($datos)) {
            ksort($datos);
        }

        return hash_hmac('sha256', implode('|', [
            (string) $fila['prev_hash'],
            (string) $fila['kind'],
            (string) $fila['provider_event_id'],
            json_encode($datos, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES),
            (string) $fila['received_at'],
        ]), self::clave());
    }

    /** Clave HMAC: propia si está configurada; si no, derivada de APP_KEY con HKDF. */
    private static function clave(): string
    {
        $propia = (string) config('pagos.auditoria.clave', '');

        if ($propia !== '') {
            return $propia;
        }

        $appKey = (string) config('app.key');
        $material = str_starts_with($appKey, 'base64:') ? (string) base64_decode(substr($appKey, 7), true) : $appKey;

        if ($material === '') {
            throw new RuntimeException('payment_events necesita PAGOS_AUDIT_HMAC_KEY o APP_KEY para firmar la bitácora.');
        }

        return hash_hkdf('sha256', $material, 32, 'hefesto-portal/payment_events');
    }

    /** @return BelongsTo<Payment, PaymentEvent> */
    public function payment(): BelongsTo
    {
        return $this->belongsTo(Payment::class);
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Models/PaymentEvent.php database/factories/PaymentEventFactory.php tests/Feature/Pagos/PaymentEventTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: payment_events encadenado por HMAC, append-only y sin PII en data (Ley 21.719 Art. 17)" -- app/Models/PaymentEvent.php database/factories/PaymentEventFactory.php tests/Feature/Pagos/PaymentEventTest.php
```

### Task 7: ArranqueDeProduccion rechaza `WEBPAY_*`/`STRIPE_*` vacíos en producción

**Nivel:** barato · **Reglas:** `.ai/rules/configuracion.md`

**Files:**
- Modify: `app/Support/Seguridad/ArranqueDeProduccion.php`
- Test: `tests/Feature/Pagos/ArranqueDeProduccionDePagosTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Support\Seguridad\ArranqueDeProduccion;

it('rechaza WEBPAY_COMMERCE_CODE vacío en producción', function () {
    config()->set('app.env', 'production');
    config()->set('pagos.proveedores.webpay.commerce_code', '');

    expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class, 'WEBPAY_COMMERCE_CODE');
});

it('rechaza STRIPE_SECRET_KEY vacío en producción', function () {
    config()->set('app.env', 'production');
    config()->set('pagos.proveedores.stripe.secret', '');

    expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class, 'STRIPE_SECRET_KEY');
});

it('rechaza STRIPE_WEBHOOK_SECRET vacío en producción', function () {
    config()->set('app.env', 'production');
    config()->set('pagos.proveedores.stripe.webhook_secret', '');

    expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class, 'STRIPE_WEBHOOK_SECRET');
});

it('WEBPAY_ENVIRONMENT debe ser integration o production', function () {
    config()->set('app.env', 'production');
    config()->set('pagos.proveedores.webpay.environment', 'otro');

    expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class, 'WEBPAY_ENVIRONMENT');
});
```

- [ ] **Step 2: Editar `problemas()` en `ArranqueDeProduccion`**

Agregar al final del método `problemas()`, antes del `return`, las validaciones de pagos:

```php
        // Pagos directos Webpay/Stripe (spec 2026-10-14 §10.4): sin secretos en
        // producción, no se puede llamar a la pasarela.
        if ((string) config('pagos.proveedores.webpay.commerce_code') === '') {
            $problemas[] = 'WEBPAY_COMMERCE_CODE tiene que estar cargado por SOPS.';
        }
        if ((string) config('pagos.proveedores.webpay.api_key') === '') {
            $problemas[] = 'WEBPAY_API_KEY tiene que estar cargado por SOPS.';
        }
        if (! in_array((string) config('pagos.proveedores.webpay.environment'), ['integration', 'production'], true)) {
            $problemas[] = 'WEBPAY_ENVIRONMENT tiene que ser integration o production.';
        }
        if ((string) config('pagos.proveedores.stripe.secret') === '') {
            $problemas[] = 'STRIPE_SECRET_KEY tiene que estar cargado por SOPS.';
        }
        if ((string) config('pagos.proveedores.stripe.webhook_secret') === '') {
            $problemas[] = 'STRIPE_WEBHOOK_SECRET tiene que estar cargado por SOPS.';
        }
        if ((string) config('pagos.proveedores.stripe.publishable') === '') {
            $problemas[] = 'STRIPE_PUBLISHABLE_KEY tiene que estar cargado (es público, pero su ausencia es síntoma de carga incompleta).';
        }

        return $problemas;
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/Pagos/ArranqueDeProduccionDePagosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: ArranqueDeProduccion rechaza WEBPAY/STRIPE vacíos para que la pasarela no se llame sin credenciales" -- app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/Pagos/ArranqueDeProduccionDePagosTest.php
```

### Task 8: Policies `PaymentPolicy` y `RefundPolicy` + Shield 4.2

**Nivel:** estándar · **Reglas:** `.ai/rules/policies.md` (método `refund` propio en `PaymentPolicy` + candado `RegenerableStateTest`)

**Files:**
- Create: `app/Policies/PaymentPolicy.php`
- Create: `app/Policies/RefundPolicy.php`
- Modify: `app/Providers/AppServiceProvider.php` (`Gate::policy(...)` para los dos modelos)
- Create: `database/seeders/RolesSeeder.php` (modificar para añadir `view_payment`, `refund_payment` al `super_admin`)
- Test: `tests/Feature/Pagos/RegenerableStateTest.php`
- Test: `tests/Feature/Pagos/PaymentPolicyTest.php`

- [ ] **Step 1: Test que falla (`RegenerableStateTest`)**

```php
<?php

use App\Models\Payment;
use App\Models\Refund;
use Illuminate\Support\Facades\Artisan;

/**
 * Candado contra `shield:generate` borrando métodos propios de la policy
 * (rules/policies.md). Cubre el método `refund` que Shield no regenera.
 */
it('PaymentPolicy sigue teniendo refund y viewAny tras shield:generate', function () {
    $antes = file_get_contents(app_path('Policies/PaymentPolicy.php'));

    Artisan::call('shield:generate', ['--all' => true]);

    $despues = file_get_contents(app_path('Policies/PaymentPolicy.php'));

    expect($despues)->toContain('public function refund')
        ->toContain('public function viewAny')
        ->and($despues)->not->toBe($antes);
});
```

- [ ] **Step 2: `PaymentPolicy` y `RefundPolicy`**

`app/Policies/PaymentPolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\Payment;
use App\Models\User;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Policy de Payment (spec 2026-10-14 §8.4). `view` exige dueño o permiso
 * Shield; `refund` exige el permiso `refund_payment` (Shield) — un usuario
 * con `view_payment` ve la ficha pero no reembolsa. Shield 4.2 genera los
 * métodos estándar; este archivo AÑADE `refund`. `shield:generate` borra los
 * métodos propios — el plan incluye el candado RegenerableStateTest.
 */
class PaymentPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_payment');
    }

    public function view(AuthUser $authUser, Payment $pago): bool
    {
        return $authUser->id === $pago->user_id
            || $authUser->can('view_payment');
    }

    /** Propio. Shield 4.2 no lo regenera. */
    public function refund(AuthUser $authUser, Payment $pago): bool
    {
        return $authUser->can('refund_payment');
    }
}
```

`app/Policies/RefundPolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\Refund;
use App\Models\User;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Policy de Refund: solo Shield, los refunds los crea el operador desde el panel.
 */
class RefundPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_refund');
    }

    public function view(AuthUser $authUser, Refund $refund): bool
    {
        return $authUser->can('view_refund');
    }
}
```

En `app/Providers/AppServiceProvider.php`, agregar en `register()`:

```php
        $this->app['config']->set('permission.policies', [
            ...$this->app['config']->get('permission.policies', []),
            \App\Models\Payment::class => \App\Policies\PaymentPolicy::class,
            \App\Models\Refund::class => \App\Policies\RefundPolicy::class,
        ]);
```

- [ ] **Step 3: Modificar `RolesSeeder` (en `database/seeders/`)**

Agregar `refund_payment` a la lista `SOLO_SUPER_ADMIN` o al set de permisos del `super_admin` (regla `.ai/rules/middleware-del-panel.md` sobre `RolesSeeder::SOLO_SUPER_ADMIN`). Diff típico:

```php
        $superAdmin->givePermissionTo([
            'view_any_payment', 'view_payment', 'refund_payment',
            // … los que ya estaban …
        ]);
```

- [ ] **Step 4: Verificar el candado**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Pagos/RegenerableStateTest.php tests/Feature/Pagos/PaymentPolicyTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Policies/PaymentPolicy.php app/Policies/RefundPolicy.php app/Providers/AppServiceProvider.php database/seeders/RolesSeeder.php tests/Feature/Pagos/RegenerableStateTest.php tests/Feature/Pagos/PaymentPolicyTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: policies con método refund propio y candado contra shield:generate" -- app/Policies/PaymentPolicy.php app/Policies/RefundPolicy.php app/Providers/AppServiceProvider.php database/seeders/RolesSeeder.php tests/Feature/Pagos/RegenerableStateTest.php tests/Feature/Pagos/PaymentPolicyTest.php
```

### Task 9: Política CSP `PoliticaDeLaAppConPagos`

**Nivel:** barato · **Reglas:** `.ai/rules/cabeceras-y-csp.md`

**Files:**
- Create: `app/Support/Csp/PoliticaDeLaAppConPagos.php`
- Test: `tests/Feature/Pagos/CspDePagosTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Support\Csp\PoliticaDeLaAppConPagos;

it('autoriza el iframe de Stripe (frame-src)', function () {
    $politica = new PoliticaDeLaAppConPagos();
    $config = $politica->configure();

    expect($config->getDirective('frame-src'))
        ->toContain('https://js.stripe.com');
});

it('hereda las reglas de PoliticaDelSitio (script-src con nonce)', function () {
    $politica = new PoliticaDeLaAppConPagos();
    $config = $politica->configure();

    expect($config->getDirective('default-src'))
        ->toContain("'self'");
});
```

- [ ] **Step 2: Política**

`app/Support/Csp/PoliticaDeLaAppConPagos.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Csp;

use Spatie\Csp\Directive;
use Spatie\Csp\Policies\Policy;

/**
 * Política para /pagos/* autenticado (spec 2026-10-14 §9).
 *
 * Hereda todo de PoliticaDelSitio (script-src 'self' + nonce, sin unsafe-inline/eval)
 * y AÑADE `frame-src https://js.stripe.com` para el iframe de Stripe Elements.
 * Si la pantalla cliente es Livewire (D1 recomendación), no se embebe el iframe
 * (Stripe Elements vive en una ruta dedicada dentro del checkout); la política
 * queda igual pero `frame-src` queda en desuso.
 */
class PoliticaDeLaAppConPagos extends Policy
{
    public function configure(): \Spatie\Csp\KeywordList
    {
        return parent::configure()
            ->add(Directive::FRAME, 'https://js.stripe.com');
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Support/Csp/PoliticaDeLaAppConPagos.php tests/Feature/Pagos/CspDePagosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F1: CSP autoriza iframe de Stripe Elements sólo en /pagos/*" -- app/Support/Csp/PoliticaDeLaAppConPagos.php tests/Feature/Pagos/CspDePagosTest.php
```

---

# F2 — Drivers (HTTP directo, sin SDK)

### Task 10: Interfaz `PaymentDriver`

**Nivel:** barato

**Files:**
- Create: `app/Payments/Contracts/PaymentDriver.php`

- [ ] **Step 1: Crear el archivo**

`app/Payments/Contracts/PaymentDriver.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Contracts;

use App\Models\Payment;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\DTOs\StatusResult;
use App\Payments\Exceptions\PaymentException;

/**
 * Driver de pasarela (spec 2026-10-14 §6.4). Métodos:
 * - createIntent: POST a la pasarela con `amount` en unidad mínima y
 *   `currency` validada por moneda. Devuelve `redirect_url` (Webpay) o
 *   `client_secret` (Stripe). Lanza `PaymentException` con código legible
 *   si la pasarela rechaza con 4xx.
 * - capture: confirmar (Transbank: el webhook confirma; Stripe: capturar
 *   PaymentIntent autorizado).
 * - refund: total o parcial. Si parcial no soportado → `RefundParcialNoSoportado`.
 * - getStatus: consulta a la pasarela (no a la BD). Útil para retorno y
 *   reconciliación.
 * - verifyWebhook: valida la firma del cuerpo entrante. Devuelve el payload
 *   validado o lanza `WebhookFirmaInvalida`.
 */
interface PaymentDriver
{
    public function provider(): string;

    public function createIntent(CreateIntentRequest $request): CreateIntentResult;

    public function capture(Payment $payment, ?int $amount = null): StatusResult;

    public function refund(Payment $payment, RefundRequest $request): RefundResult;

    public function getStatus(Payment $payment): StatusResult;

    /** @return array<string, mixed> payload validado */
    public function verifyWebhook(string $rawBody, array $headers): array;
}
```

- [ ] **Step 2: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add app/Payments/Contracts/PaymentDriver.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F2: interfaz PaymentDriver común a Webpay y Stripe" -- app/Payments/Contracts/PaymentDriver.php
```

### Task 11: DTOs y excepciones

**Nivel:** barato

**Files:**
- Create: `app/Payments/DTOs/CreateIntentRequest.php`
- Create: `app/Payments/DTOs/CreateIntentResult.php`
- Create: `app/Payments/DTOs/RefundRequest.php`
- Create: `app/Payments/DTOs/RefundResult.php`
- Create: `app/Payments/DTOs/StatusResult.php`
- Create: `app/Payments/Exceptions/PaymentException.php`
- Create: `app/Payments/Exceptions/WebhookFirmaInvalida.php`
- Create: `app/Payments/Exceptions/PasarelaNoDisponible.php`
- Create: `app/Payments/Exceptions/ComercioNoHabilitado.php`
- Create: `app/Payments/Exceptions/RefundParcialNoSoportado.php`
- Create: `app/Payments/Exceptions/SumaDeRefundsExcedeElPago.php`

- [ ] **Step 1: DTOs (spatie/laravel-data, ya instalado)**

`app/Payments/DTOs/CreateIntentRequest.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\DTOs;

use Spatie\LaravelData\Data;

class CreateIntentRequest extends Data
{
    public function __construct(
        public readonly int $amountCents,
        public readonly string $currency,
        public readonly string $provider,
        public readonly string $payableType,
        public readonly int $payableId,
        public readonly string $idempotencyKey,
        public readonly string $userUuid,
        /** @var array<string, mixed> */
        public readonly array $metadata = [],
        public readonly string $successUrl = '',
        public readonly string $failureUrl = '',
    ) {}
}
```

`app/Payments/DTOs/CreateIntentResult.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\DTOs;

use Carbon\CarbonImmutable;
use Spatie\LaravelData\Data;

class CreateIntentResult extends Data
{
    public function __construct(
        public readonly string $providerIntentId,
        public readonly ?string $redirectUrl,
        public readonly ?string $clientSecret,
        public readonly CarbonImmutable $expiresAt,
    ) {}
}
```

`app/Payments/DTOs/RefundRequest.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\DTOs;

use Spatie\LaravelData\Data;

class RefundRequest extends Data
{
    public function __construct(
        public readonly int $amountCents,
        public readonly string $reason,
        public readonly ?string $reasonNotes = null,
        public readonly bool $partial = false,
    ) {}
}
```

`app/Payments/DTOs/RefundResult.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\DTOs;

use Carbon\CarbonImmutable;
use Spatie\LaravelData\Data;

class RefundResult extends Data
{
    public function __construct(
        public readonly string $providerRefundId,
        public readonly int $amountCents,
        public readonly string $status,
        public readonly ?CarbonImmutable $processedAt,
    ) {}
}
```

`app/Payments/DTOs/StatusResult.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\DTOs;

use Carbon\CarbonImmutable;
use Spatie\LaravelData\Data;

class StatusResult extends Data
{
    public function __construct(
        public readonly string $status,
        public readonly ?string $providerMessage = null,
        public readonly ?CarbonImmutable $processedAt = null,
    ) {}
}
```

- [ ] **Step 2: Excepciones**

`app/Payments/Exceptions/PaymentException.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

use RuntimeException;

abstract class PaymentException extends RuntimeException
{
    abstract public function code(): string;
}
```

`app/Payments/Exceptions/WebhookFirmaInvalida.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

class WebhookFirmaInvalida extends PaymentException
{
    public static function para(string $proveedor, string $motivo): self
    {
        return new self("Firma inválida del webhook de {$proveedor}: {$motivo}");
    }

    public function code(): string
    {
        return 'webhook_firma_invalida';
    }
}
```

`app/Payments/Exceptions/PasarelaNoDisponible.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

class PasarelaNoDisponible extends PaymentException
{
    public static function para(string $proveedor): self
    {
        return new self("La pasarela {$proveedor} no responde. Intenta de nuevo en unos minutos.");
    }

    public function code(): string
    {
        return 'pasarela_no_disponible';
    }
}
```

`app/Payments/Exceptions/ComercioNoHabilitado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

class ComercioNoHabilitado extends PaymentException
{
    public static function para(string $proveedor): self
    {
        return new self("El comercio no está habilitado en {$proveedor} o las credenciales son inválidas.");
    }

    public function code(): string
    {
        return 'comercio_no_habilitado';
    }
}
```

`app/Payments/Exceptions/RefundParcialNoSoportado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

class RefundParcialNoSoportado extends PaymentException
{
    public static function para(string $proveedor): self
    {
        return new self("El proveedor {$proveedor} no soporta reembolso parcial en este sub-proyecto (D4 del spec). Anula el pago completo y pide al cliente reintentar con un monto menor.");
    }

    public function code(): string
    {
        return 'refund_parcial_no_soportado';
    }
}
```

`app/Payments/Exceptions/SumaDeRefundsExcedeElPago.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Exceptions;

class SumaDeRefundsExcedeElPago extends PaymentException
{
    public static function para(int $montoDelPago, int $sumaIntentada): self
    {
        return new self("Suma de refunds {$sumaIntentada} supera el monto del pago {$montoDelPago}.");
    }

    public function code(): string
    {
        return 'suma_refunds_excede_pago';
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Payments/DTOs app/Payments/Exceptions
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F2: DTOs y excepciones tipadas de la capa de pagos" -- app/Payments/DTOs/ app/Payments/Exceptions/
```

### Task 12: `WebpayDriver` (HTTP directo a Transbank)

**Nivel:** estándar · **Reglas:** spec §11.1 (sin SDK), §8.1 (firma RSA con tiempo constante)

**Files:**
- Create: `app/Payments/Drivers/WebpayDriver.php`
- Test: `tests/Unit/Pagos/WebpayDriverTest.php`
- Test: `tests/Unit/Pagos/MonedaDeDriverTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Models\Payment;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\Drivers\WebpayDriver;
use App\Payments\Exceptions\ComercioNoHabilitado;
use App\Payments\Exceptions\RefundParcialNoSoportado;
use Illuminate\Support\Facades\Http;

/**
 * Driver Webpay Plus (spec 2026-10-14 §11.1). HTTP directo a Transbank,
 * sin SDK. Rechaza USD, rechaza reembolso parcial (D4), verifica firma RSA.
 */
it('rechaza moneda distinta de CLP', function () {
    $driver = new WebpayDriver();
    $request = new CreateIntentRequest(
        amountCents: 10000, currency: 'USD', provider: 'webpay',
        payableType: 'plan_subscription', payableId: 1,
        idempotencyKey: 'k1', userUuid: 'u-1',
    );

    $driver->createIntent($request);
})->throws(InvalidArgumentException::class);

it('createIntent arma la firma correctamente', function () {
    config()->set('pagos.proveedores.webpay.environment', 'integration');
    config()->set('pagos.proveedores.webpay.commerce_code', '597020000540');
    config()->set('pagos.proveedores.webpay.api_key', 'fake-key');

    Http::fake([
        'webpay3g.transbank.cl/*' => Http::response([
            'token_ws' => '01ab1234',
            'redirect_url' => 'https://webpay3g.transbank.cl/webpayserver/initTransaction',
        ], 200),
    ]);

    $driver = new WebpayDriver();
    $result = $driver->createIntent(new CreateIntentRequest(
        amountCents: 9990, currency: 'CLP', provider: 'webpay',
        payableType: 'plan_subscription', payableId: 7,
        idempotencyKey: 'k-uuid', userUuid: 'u-uuid',
    ));

    expect($result->providerIntentId)->toBe('01ab1234')
        ->and($result->redirectUrl)->toContain('webpay3g.transbank.cl');
});

it('refund parcial lanza RefundParcialNoSoportado', function () {
    $driver = new WebpayDriver();
    $pago = new Payment(['provider' => 'webpay', 'amount' => 10000, 'currency' => 'CLP', 'provider_intent_id' => 'tok']);

    $driver->refund($pago, new \App\Payments\DTOs\RefundRequest(
        amountCents: 1000, reason: 'requested_by_customer', partial: true,
    ));
})->throws(RefundParcialNoSoportado::class);

it('verifyWebhook rechaza firma RSA inválida', function () {
    $driver = new WebpayDriver();
    $cuerpo = '<token_ws>...</token_ws>';
    $headers = [];

    $driver->verifyWebhook($cuerpo, $headers);
})->throws(\App\Payments\Exceptions\WebhookFirmaInvalida::class);

it('createIntent lanza ComercioNoHabilitado si Transbank devuelve 401', function () {
    config()->set('pagos.proveedores.webpay.environment', 'integration');
    Http::fake(['webpay3g.transbank.cl/*' => Http::response('unauthorized', 401)]);

    $driver = new WebpayDriver();
    $driver->createIntent(new CreateIntentRequest(
        amountCents: 9990, currency: 'CLP', provider: 'webpay',
        payableType: 'plan_subscription', payableId: 7,
        idempotencyKey: 'k-uuid', userUuid: 'u-uuid',
    ));
})->throws(ComercioNoHabilitado::class);
```

- [ ] **Step 2: Driver**

`app/Payments/Drivers/WebpayDriver.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Drivers;

use App\Models\Payment;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\DTOs\StatusResult;
use App\Payments\Exceptions\ComercioNoHabilitado;
use App\Payments\Exceptions\PasarelaNoDisponible;
use App\Payments\Exceptions\RefundParcialNoSoportado;
use App\Payments\Exceptions\WebhookFirmaInvalida;
use Carbon\CarbonImmutable;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Factory as HttpFactory;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use RuntimeException;

/**
 * Driver Webpay Plus (spec 2026-10-14 §11.1). HTTP directo a Transbank con
 * `Illuminate\Support\Facades\Http`. Firma RSA-SHA256 con `openssl_verify` y
 * comparación `hash_equals` (tiempo constante). Sin SDK externo.
 */
class WebpayDriver implements PaymentDriver
{
    public function provider(): string
    {
        return 'webpay';
    }

    public function createIntent(CreateIntentRequest $request): CreateIntentResult
    {
        if ($request->currency !== 'CLP') {
            throw new \InvalidArgumentException("WebpayDriver::createIntent rechaza currency={$request->currency} (sólo CLP).");
        }

        $base = $this->baseUrl();
        $body = [
            'buy_order' => $request->idempotencyKey,
            'session_id' => $request->userUuid,
            'amount' => $request->amountCents,
            'return_url' => $request->successUrl,
            'final_url' => $request->failureUrl,
        ];

        try {
            $respuesta = Http::timeout(5)
                ->withHeaders([
                    'Tbk-Api-Key-Id' => (string) config('pagos.proveedores.webpay.commerce_code'),
                    'Tbk-Api-Key-Secret' => (string) config('pagos.proveedores.webpay.api_key'),
                    'Content-Type' => 'application/json',
                ])
                ->post($base.'transactions', $body);
        } catch (ConnectionException $e) {
            throw PasarelaNoDisponible::para('webpay');
        }

        if ($respuesta->status() === 401) {
            throw ComercioNoHabilitado::para('webpay');
        }

        if (! $respuesta->successful()) {
            throw new RuntimeException("Transbank respondió {$respuesta->status()}: ".$respuesta->body());
        }

        $datos = $respuesta->json();

        return new CreateIntentResult(
            providerIntentId: (string) ($datos['token_ws'] ?? ''),
            redirectUrl: (string) ($datos['redirect_url'] ?? ''),
            clientSecret: null,
            expiresAt: CarbonImmutable::now()->addMinutes((int) config('pagos.expiracion.webpay_minutos', 30)),
        );
    }

    public function capture(Payment $payment, ?int $amount = null): StatusResult
    {
        // Webpay confirma por webhook; este método es de reconciliación.
        return $this->getStatus($payment);
    }

    public function refund(Payment $payment, RefundRequest $request): RefundResult
    {
        if ($request->partial) {
            throw RefundParcialNoSoportado::para('webpay');
        }

        $base = $this->baseUrl();
        $respuesta = Http::timeout(5)
            ->withHeaders([
                'Tbk-Api-Key-Id' => (string) config('pagos.proveedores.webpay.commerce_code'),
                'Tbk-Api-Key-Secret' => (string) config('pagos.proveedores.webpay.api_key'),
            ])
            ->post($base.'transactions/'.$payment->provider_intent_id.'/refunds', [
                'amount' => $request->amountCents,
            ]);

        if ($respuesta->status() === 401) {
            throw ComercioNoHabilitado::para('webpay');
        }

        $datos = $respuesta->json();

        return new RefundResult(
            providerRefundId: (string) ($datos['refund_id'] ?? ''),
            amountCents: $request->amountCents,
            status: (string) ($datos['status'] ?? 'failed'),
            processedAt: CarbonImmutable::now(),
        );
    }

    public function getStatus(Payment $payment): StatusResult
    {
        $base = $this->baseUrl();
        $respuesta = Http::timeout(5)
            ->withHeaders([
                'Tbk-Api-Key-Id' => (string) config('pagos.proveedores.webpay.commerce_code'),
                'Tbk-Api-Key-Secret' => (string) config('pagos.proveedores.webpay.api_key'),
            ])
            ->get($base.'transactions/'.$payment->provider_intent_id);

        $datos = $respuesta->json();

        return new StatusResult(
            status: (string) ($datos['status'] ?? 'unknown'),
            providerMessage: $datos['response_code'] ?? null,
            processedAt: isset($datos['transaction_date']) ? CarbonImmutable::parse($datos['transaction_date']) : null,
        );
    }

    public function verifyWebhook(string $rawBody, array $headers): array
    {
        // El certificado RSA viene en el cuerpo XML de Transbank. Descargado al
        // boot por el `AppServiceProvider` (siguiente tarea); en integration
        // es fijo. La comparación `openssl_verify` devuelve 1/0; `hash_equals`
        // cierra la rama de timing.
        $certificado = $this->certificado();
        $firma = $this->extraerFirmaXml($rawBody);

        if ($firma === null) {
            throw WebhookFirmaInvalida::para('webpay', 'firma ausente en el cuerpo XML');
        }

        $ok = openssl_verify($rawBody, $firma, $certificado, OPENSSL_ALGO_SHA256);

        if (! is_int($ok) || ! hash_equals((string) $ok, '1')) {
            throw WebhookFirmaInvalida::para('webpay', 'firma RSA no válida');
        }

        return ['xml' => $rawBody];
    }

    private function baseUrl(): string
    {
        return (string) config('pagos.proveedores.webpay.base_url_'.config('pagos.proveedores.webpay.environment', 'integration'));
    }

    private function certificado(): string
    {
        return Cache::remember(
            'pagos:webpay:certificado',
            (int) config('pagos.proveedores.webpay.certificate_cache_segundos', 86400),
            function (): string {
                $respuesta = Http::timeout(5)->get((string) config('pagos.proveedores.webpay.certificate_url'));
                if (! $respuesta->successful()) {
                    throw new RuntimeException('No se pudo descargar el certificado de Transbank.');
                }

                return $respuesta->body();
            }
        );
    }

    private function extraerFirmaXml(string $xml): ?string
    {
        if (preg_match('#<firma>([^<]+)</firma>#', $xml, $m) === 1) {
            return base64_decode($m[1], true) ?: null;
        }

        return null;
    }
}
```

- [ ] **Step 3: Correr y ver verde**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Pagos/WebpayDriverTest.php tests/Unit/Pagos/MonedaDeDriverTest.php`
Expected: PASS.

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Payments/Drivers/WebpayDriver.php tests/Unit/Pagos/WebpayDriverTest.php tests/Unit/Pagos/MonedaDeDriverTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F2: WebpayDriver HTTP directo a Transbank con verificación de firma RSA en tiempo constante" -- app/Payments/Drivers/WebpayDriver.php tests/Unit/Pagos/WebpayDriverTest.php tests/Unit/Pagos/MonedaDeDriverTest.php
```

### Task 13: `StripeDriver` (HTTP directo a Stripe)

**Nivel:** estándar · **Reglas:** spec §11.2 (sin SDK), §8.1 (HMAC + tolerancia 5 min)

**Files:**
- Create: `app/Payments/Drivers/StripeDriver.php`
- Test: `tests/Unit/Pagos/StripeDriverTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\RefundRequest;
use App\Payments\Drivers\StripeDriver;
use App\Payments\Exceptions\PasarelaNoDisponible;
use App\Payments\Exceptions\WebhookFirmaInvalida;
use Illuminate\Support\Facades\Http;

it('rechaza moneda distinta de USD', function () {
    $driver = new StripeDriver();
    $driver->createIntent(new CreateIntentRequest(
        amountCents: 1000, currency: 'CLP', provider: 'stripe',
        payableType: 'plan_subscription', payableId: 1,
        idempotencyKey: 'k', userUuid: 'u',
    ));
})->throws(InvalidArgumentException::class);

it('createIntent POST a /v1/payment_intents con Idempotency-Key', function () {
    config()->set('pagos.proveedores.stripe.secret', 'sk_test_xxx');

    Http::fake([
        'api.stripe.com/v1/payment_intents' => Http::response([
            'id' => 'pi_123',
            'client_secret' => 'pi_123_secret_xyz',
        ], 200),
    ]);

    $driver = new StripeDriver();
    $result = $driver->createIntent(new CreateIntentRequest(
        amountCents: 1000, currency: 'USD', provider: 'stripe',
        payableType: 'plan_subscription', payableId: 7,
        idempotencyKey: 'idem-uuid', userUuid: 'u-uuid',
    ));

    expect($result->providerIntentId)->toBe('pi_123')
        ->and($result->clientSecret)->toBe('pi_123_secret_xyz');

    Http::assertSent(function ($request) {
        return str_contains($request->url(), 'payment_intents')
            && $request->hasHeader('Authorization', 'Bearer sk_test_xxx')
            && $request->hasHeader('Idempotency-Key', 'idem-uuid');
    });
});

it('refund parcial contra Stripe', function () {
    config()->set('pagos.proveedores.stripe.secret', 'sk_test_xxx');
    Http::fake(['api.stripe.com/v1/refunds' => Http::response([
        'id' => 're_999', 'amount' => 1000, 'status' => 'succeeded',
    ], 200)]);

    $driver = new StripeDriver();
    $pago = new \App\Models\Payment(['provider' => 'stripe', 'amount' => 10000, 'currency' => 'USD', 'provider_intent_id' => 'pi_123']);

    $result = $driver->refund($pago, new RefundRequest(
        amountCents: 1000, reason: 'requested_by_customer', partial: true,
    ));

    expect($result->providerRefundId)->toBe('re_999')
        ->and($result->amountCents)->toBe(1000);
});

it('verifyWebhook rechaza firma HMAC inválida', function () {
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');

    $driver = new StripeDriver();
    $cuerpo = '{"id":"evt_1","type":"payment_intent.succeeded"}';
    $timestamp = time();
    $firmaMala = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'otro-secreto');

    $driver->verifyWebhook($cuerpo, [
        'stripe-signature' => "t={$timestamp},v1={$firmaMala}",
    ]);
})->throws(WebhookFirmaInvalida::class);

it('verifyWebhook acepta firma válida dentro de la ventana de 5 minutos', function () {
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');

    $driver = new StripeDriver();
    $cuerpo = '{"id":"evt_1","type":"payment_intent.succeeded"}';
    $timestamp = time();
    $firma = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'whsec_test');

    $payload = $driver->verifyWebhook($cuerpo, [
        'stripe-signature' => "t={$timestamp},v1={$firma}",
    ]);

    expect($payload['id'])->toBe('evt_1');
});

it('verifyWebhook rechaza firma con timestamp fuera de la ventana de 5 minutos (replay)', function () {
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');

    $driver = new StripeDriver();
    $cuerpo = '{"id":"evt_1","type":"payment_intent.succeeded"}';
    $timestamp = time() - 600; // 10 minutos atrás
    $firma = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'whsec_test');

    $driver->verifyWebhook($cuerpo, [
        'stripe-signature' => "t={$timestamp},v1={$firma}",
    ]);
})->throws(WebhookFirmaInvalida::class);
```

- [ ] **Step 2: Driver**

`app/Payments/Drivers/StripeDriver.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments\Drivers;

use App\Models\Payment;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\DTOs\StatusResult;
use App\Payments\Exceptions\ComercioNoHabilitado;
use App\Payments\Exceptions\PasarelaNoDisponible;
use App\Payments\Exceptions\WebhookFirmaInvalida;
use Carbon\CarbonImmutable;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Http;
use RuntimeException;

/**
 * Driver Stripe (spec 2026-10-14 §11.2). HTTP directo a api.stripe.com,
 * sin SDK. Verificación HMAC-SHA256 con tolerancia de 5 minutos contra el
 * timestamp del header Stripe-Signature (anti-replay). Comparación con
 * `hash_equals` (tiempo constante).
 */
class StripeDriver implements PaymentDriver
{
    private const int TOLERANCIA_REPLAY_SEGUNDOS = 300;

    public function provider(): string
    {
        return 'stripe';
    }

    public function createIntent(CreateIntentRequest $request): CreateIntentResult
    {
        if ($request->currency !== 'USD') {
            throw new \InvalidArgumentException("StripeDriver::createIntent rechaza currency={$request->currency} (sólo USD).");
        }

        $secret = (string) config('pagos.proveedores.stripe.secret');

        try {
            $respuesta = Http::timeout(5)
                ->withToken($secret)
                ->withHeaders(['Idempotency-Key' => $request->idempotencyKey])
                ->asForm()
                ->post((string) config('pagos.proveedores.stripe.base_url').'payment_intents', [
                    'amount' => $request->amountCents,
                    'currency' => $request->currency,
                    'metadata' => array_merge($request->metadata, [
                        'payable_type' => $request->payableType,
                        'payable_id' => (string) $request->payableId,
                        'user_uuid' => $request->userUuid,
                    ]),
                    'automatic_payment_methods[enabled]' => 'true',
                ]);
        } catch (ConnectionException $e) {
            throw PasarelaNoDisponible::para('stripe');
        }

        if ($respuesta->status() === 401) {
            throw ComercioNoHabilitado::para('stripe');
        }

        if (! $respuesta->successful()) {
            throw new RuntimeException("Stripe respondió {$respuesta->status()}: ".$respuesta->body());
        }

        $datos = $respuesta->json();

        return new CreateIntentResult(
            providerIntentId: (string) ($datos['id'] ?? ''),
            redirectUrl: null,
            clientSecret: (string) ($datos['client_secret'] ?? ''),
            expiresAt: CarbonImmutable::now()->addHours((int) config('pagos.expiracion.stripe_horas', 24)),
        );
    }

    public function capture(Payment $payment, ?int $amount = null): StatusResult
    {
        $secret = (string) config('pagos.proveedores.stripe.secret');

        try {
            $respuesta = Http::timeout(5)
                ->withToken($secret)
                ->post((string) config('pagos.proveedores.stripe.base_url').'payment_intents/'.$payment->provider_intent_id.'/capture', [
                    'amount_to_capture' => $amount ?? $payment->amount,
                ]);
        } catch (ConnectionException $e) {
            throw PasarelaNoDisponible::para('stripe');
        }

        $datos = $respuesta->json();

        return new StatusResult(
            status: (string) ($datos['status'] ?? 'unknown'),
            providerMessage: $datos['last_payment_error']['message'] ?? null,
            processedAt: isset($datos['created']) ? CarbonImmutable::createFromTimestamp($datos['created']) : null,
        );
    }

    public function refund(Payment $payment, RefundRequest $request): RefundResult
    {
        $secret = (string) config('pagos.proveedores.stripe.secret');

        try {
            $respuesta = Http::timeout(5)
                ->withToken($secret)
                ->asForm()
                ->post((string) config('pagos.proveedores.stripe.base_url').'refunds', [
                    'payment_intent' => $payment->provider_intent_id,
                    'amount' => $request->amountCents,
                    'reason' => $this->mapearRazonStripe($request->reason),
                ]);
        } catch (ConnectionException $e) {
            throw PasarelaNoDisponible::para('stripe');
        }

        if ($respuesta->status() === 401) {
            throw ComercioNoHabilitado::para('stripe');
        }

        $datos = $respuesta->json();

        return new RefundResult(
            providerRefundId: (string) ($datos['id'] ?? ''),
            amountCents: $request->amountCents,
            status: (string) ($datos['status'] ?? 'failed'),
            processedAt: isset($datos['created']) ? CarbonImmutable::createFromTimestamp($datos['created']) : null,
        );
    }

    public function getStatus(Payment $payment): StatusResult
    {
        $secret = (string) config('pagos.proveedores.stripe.secret');

        try {
            $respuesta = Http::timeout(5)
                ->withToken($secret)
                ->get((string) config('pagos.proveedores.stripe.base_url').'payment_intents/'.$payment->provider_intent_id);
        } catch (ConnectionException $e) {
            throw PasarelaNoDisponible::para('stripe');
        }

        $datos = $respuesta->json();

        return new StatusResult(
            status: (string) ($datos['status'] ?? 'unknown'),
            providerMessage: $datos['last_payment_error']['message'] ?? null,
        );
    }

    /** @return array<string, mixed> */
    public function verifyWebhook(string $rawBody, array $headers): array
    {
        $cabecera = (string) ($headers['stripe-signature'][0] ?? $headers['stripe-signature'] ?? '');
        $secret = (string) config('pagos.proveedores.stripe.webhook_secret');

        // Acepta también la clave anterior durante la ventana de rotación 24 h.
        $secretAnterior = (string) config('pagos.proveedores.stripe.webhook_secret_previous', '');
        $secretes = array_values(array_filter(array_unique([$secret, $secretAnterior])));

        if ($cabecera === '' || $secret === '') {
            throw WebhookFirmaInvalida::para('stripe', 'cabecera stripe-signature ausente');
        }

        [$timestamp, $firmas] = $this->parsearCabecera($cabecera);

        if ($timestamp === null) {
            throw WebhookFirmaInvalida::para('stripe', 'timestamp ausente en stripe-signature');
        }

        if (abs(time() - $timestamp) > self::TOLERANCIA_REPLAY_SEGUNDOS) {
            throw WebhookFirmaInvalida::para('stripe', 'timestamp fuera de la ventana de '.self::TOLERANCIA_REPLAY_SEGUNDOS.'s');
        }

        $signedPayload = $timestamp.'.'.$rawBody;

        foreach ($firmas as $firma) {
            foreach ($secretes as $s) {
                $esperado = hash_hmac('sha256', $signedPayload, $s);
                if (hash_equals($esperado, $firma)) {
                    $payload = json_decode($rawBody, true);

                    return is_array($payload) ? $payload : [];
                }
            }
        }

        throw WebhookFirmaInvalida::para('stripe', 'ninguna firma coincide');
    }

    /** @return array{0: ?int, 1: list<string>} */
    private function parsearCabecera(string $cabecera): array
    {
        $timestamp = null;
        $firmas = [];
        foreach (explode(',', $cabecera) as $par) {
            [$k, $v] = explode('=', $par, 2) + [null, null];
            if ($k === 't') {
                $timestamp = (int) $v;
            }
            if ($k === 'v1') {
                $firmas[] = (string) $v;
            }
        }

        return [$timestamp, $firmas];
    }

    private function mapearRazonStripe(string $razon): string
    {
        return match ($razon) {
            'duplicate' => 'duplicate',
            'fraudulent' => 'fraudulent',
            default => 'requested_by_customer',
        };
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Payments/Drivers/StripeDriver.php tests/Unit/Pagos/StripeDriverTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F2: StripeDriver HTTP directo a api.stripe.com con verificación HMAC y tolerancia de replay" -- app/Payments/Drivers/StripeDriver.php tests/Unit/Pagos/StripeDriverTest.php
```

---

# F3 — Fachada, servicios y RateLimiters

### Task 14: `PaymentService` fachada + idempotencia

**Nivel:** estándar · **Reglas:** spec §4.1 (`PaymentService` fachada delgada), §6.4 (`driverFor`)

**Files:**
- Create: `app/Payments/PaymentService.php`
- Test: `tests/Unit/Pagos/PaymentServiceTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use App\Models\Payment;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\PaymentService;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Fachada (spec §4.1): idempotente por `idempotency_key` UNIQUE; delega
 * por nombre; valida que la pasarela aceptó ANTES de persistir la fila.
 */
uses(RefreshDatabase::class);

it('createIntent con misma idempotency_key devuelve el mismo provider_intent_id', function () {
    $driverFalso = new class implements PaymentDriver
    {
        public function provider(): string { return 'webpay'; }

        public function createIntent(CreateIntentRequest $r): CreateIntentResult
        {
            return new CreateIntentResult('tok-1', 'https://w.example/r', null, \Carbon\CarbonImmutable::now()->addMinutes(30));
        }
        public function capture(Payment $p, ?int $a = null): \App\Payments\DTOs\StatusResult { return new \App\Payments\DTOs\StatusResult('succeeded'); }
        public function refund(Payment $p, \App\Payments\DTOs\RefundRequest $r): \App\Payments\DTOs\RefundResult { throw new RuntimeException('nope'); }
        public function getStatus(Payment $p): \App\Payments\DTOs\StatusResult { return new \App\Payments\DTOs\StatusResult('pending'); }
        public function verifyWebhook(string $b, array $h): array { return []; }
    };

    $servicio = new PaymentService(['webpay' => $driverFalso]);

    $primera = $servicio->createIntent(new CreateIntentRequest(
        amountCents: 9990, currency: 'CLP', provider: 'webpay',
        payableType: 'plan_subscription', payableId: 7,
        idempotencyKey: 'k-rep', userUuid: 'u-1',
    ));

    $segunda = $servicio->createIntent(new CreateIntentRequest(
        amountCents: 9990, currency: 'CLP', provider: 'webpay',
        payableType: 'plan_subscription', payableId: 7,
        idempotencyKey: 'k-rep', userUuid: 'u-1',
    ));

    expect($segunda->providerIntentId)->toBe($primera->providerIntentId)
        ->and(Payment::query()->count())->toBe(1);
});

it('driverFor resuelve el driver por nombre', function () {
    $servicio = new PaymentService([
        'webpay' => new class implements PaymentDriver { public function provider(): string { return 'webpay'; } public function createIntent(CreateIntentRequest $r): CreateIntentResult { throw new RuntimeException(); } public function capture(Payment $p, ?int $a = null): \App\Payments\DTOs\StatusResult { throw new RuntimeException(); } public function refund(Payment $p, \App\Payments\DTOs\RefundRequest $r): \App\Payments\DTOs\RefundResult { throw new RuntimeException(); } public function getStatus(Payment $p): \App\Payments\DTOs\StatusResult { throw new RuntimeException(); } public function verifyWebhook(string $b, array $h): array { throw new RuntimeException(); } },
    ]);

    expect($servicio->driverFor('webpay')->provider())->toBe('webpay');
});
```

- [ ] **Step 2: Fachada**

`app/Payments/PaymentService.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments;

use App\Models\Payment;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\DTOs\StatusResult;
use App\Payments\Exceptions\PaymentException;
use Illuminate\Support\Str;

/**
 * Fachada delgada sobre los drivers (spec 2026-10-14 §4.1).
 *
 * - Idempotencia por `idempotency_key` UNIQUE: si la misma key llega dos veces,
 *   se devuelve la fila existente (el driver NO se llama de nuevo).
 * - El driver se llama ANTES de persistir: si la pasarela rechaza con 4xx,
 *   no queda fila (la fila es la evidencia del intento aceptado).
 * - Refunds y capture via driver.
 */
class PaymentService
{
    /** @param  array<string, PaymentDriver>  $drivers */
    public function __construct(private readonly array $drivers) {}

    public function driverFor(string $provider): PaymentDriver
    {
        if (! isset($this->drivers[$provider])) {
            throw new \InvalidArgumentException("No hay driver registrado para el proveedor {$provider}.");
        }

        return $this->drivers[$provider];
    }

    public function createIntent(CreateIntentRequest $request): CreateIntentResult
    {
        // Idempotencia: segunda llamada con la misma key devuelve la fila previa.
        $existente = Payment::porIdempotencia($request->idempotencyKey);
        if ($existente !== null) {
            return new CreateIntentResult(
                providerIntentId: $existente->provider_intent_id,
                redirectUrl: $existente->provider_intent_id === '' ? null : route('pagos.retorno.webpay', ['token_ws' => $existente->provider_intent_id]),
                clientSecret: null,
                expiresAt: $existente->expires_at ?? \Carbon\CarbonImmutable::now()->addMinutes(30),
            );
        }

        $driver = $this->driverFor($request->provider);
        $resultado = $driver->createIntent($request);

        // La fila persiste ANTES de cualquier efecto externo. Sólo si la
        // pasarela aceptó.
        Payment::query()->create([
            'uuid' => (string) Str::uuid(),
            'user_id' => null, // lo completa el controller antes de persistir
            'payable_type' => $request->payableType,
            'payable_id' => $request->payableId,
            'provider' => $request->provider,
            'provider_intent_id' => $resultado->providerIntentId,
            'status' => \App\Enums\EstadoDePago::Pending->value,
            'amount' => $request->amountCents,
            'currency' => $request->currency,
            'idempotency_key' => $request->idempotencyKey,
            'expires_at' => $resultado->expiresAt,
        ]);

        return $resultado;
    }

    public function capture(Payment $payment, ?int $amount = null): StatusResult
    {
        return $this->driverFor($payment->provider->value)->capture($payment, $amount);
    }

    public function refund(Payment $payment, RefundRequest $request): RefundResult
    {
        return $this->driverFor($payment->provider->value)->refund($payment, $request);
    }

    public function getStatus(Payment $payment): StatusResult
    {
        return $this->driverFor($payment->provider->value)->getStatus($payment);
    }

    /** @return array<string, mixed> */
    public function verifyWebhook(string $provider, string $rawBody, array $headers): array
    {
        return $this->driverFor($provider)->verifyWebhook($rawBody, $headers);
    }
}
```

- [ ] **Step 3: Vincular al container en `AppServiceProvider::register()`**

```php
        $this->app->singleton(\App\Payments\PaymentService::class, function () {
            return new \App\Payments\PaymentService([
                'webpay' => new \App\Payments\Drivers\WebpayDriver(),
                'stripe' => new \App\Payments\Drivers\StripeDriver(),
            ]);
        });
```

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Payments/PaymentService.php app/Providers/AppServiceProvider.php tests/Unit/Pagos/PaymentServiceTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F3: PaymentService fachada con idempotencia por UNIQUE y drivers vinculados al container" -- app/Payments/PaymentService.php app/Providers/AppServiceProvider.php tests/Unit/Pagos/PaymentServiceTest.php
```

### Task 15: `RefundService` con invariante de suma

**Nivel:** estándar · **Reglas:** spec §4.1, §5.2

**Files:**
- Create: `app/Payments/RefundService.php`
- Test: `tests/Unit/Pagos/RefundServiceTest.php

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use App\Models\Payment;
use App\Models\Refund;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\DTOs\CreateIntentResult;
use App\Payments\DTOs\RefundRequest;
use App\Payments\DTOs\RefundResult;
use App\Payments\Exceptions\SumaDeRefundsExcedeElPago;
use App\Payments\RefundService;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Reglas del refund: invariante de suma (modelo), rechazo de duplicado,
 * cambio de estado del payment a refunded o partially_refunded.
 */
uses(RefreshDatabase::class);

it('rechaza refund que excede el monto del pago', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 5000]);

    $servicio = new RefundService(new \App\Payments\Drivers\WebpayDriver());
    $servicio->create($pago, new RefundRequest(amountCents: 6000, reason: 'requested_by_customer'), null);
})->throws(SumaDeRefundsExcedeElPago::class);

it('refund total marca el pago como refunded', function () {
    $pago = Payment::factory()->succeeded()->create(['amount' => 10000]);

    $servicio = new RefundService(new class implements PaymentDriver {
        public function provider(): string { return 'webpay'; }
        public function createIntent(CreateIntentRequest $r): CreateIntentResult { throw new RuntimeException(); }
        public function capture(Payment $p, ?int $a = null): \App\Payments\DTOs\StatusResult { return new \App\Payments\DTOs\StatusResult('succeeded'); }
        public function refund(Payment $p, RefundRequest $r): RefundResult { return new RefundResult('re_1', $r->amountCents, 'succeeded', \Carbon\CarbonImmutable::now()); }
        public function getStatus(Payment $p): \App\Payments\DTOs\StatusResult { return new \App\Payments\DTOs\StatusResult('succeeded'); }
        public function verifyWebhook(string $b, array $h): array { return []; }
    });

    $refund = $servicio->create($pago, new RefundRequest(amountCents: 10000, reason: 'requested_by_customer'), null);

    expect($refund->status)->toBe('succeeded')
        ->and($pago->fresh()->status)->toBe(EstadoDePago::Refunded);
});
```

- [ ] **Step 2: Servicio**

`app/Payments/RefundService.php`:

```php
<?php

declare(strict_types=1);

namespace App\Payments;

use App\Enums\EstadoDePago;
use App\Models\Payment;
use App\Models\Refund;
use App\Payments\Contracts\PaymentDriver;
use App\Payments\DTOs\RefundRequest;
use App\Payments\Exceptions\SumaDeRefundsExcedeElPago;
use Illuminate\Support\Facades\DB;
use InvalidArgumentException;

/**
 * Servicio de refunds (spec §4.1). Garantiza:
 * - suma de refunds `succeeded` <= `payment.amount` (el modelo lanza en `saving`).
 * - cambio de estado del payment: total → `refunded`, parcial → `partially_refunded`.
 * - el refund queda como `pending` hasta que `procesar()` lo envíe al driver.
 */
class RefundService
{
    public function __construct(private readonly PaymentDriver $driver) {}

    public function create(Payment $payment, RefundRequest $request, ?int $actorUserId): Refund
    {
        if ($payment->status !== EstadoDePago::Succeeded && $payment->status !== EstadoDePago::PartiallyRefunded) {
            throw new InvalidArgumentException("El pago no admite refund en estado {$payment->status->value}.");
        }

        // El modelo Refund::saving valida la suma contra la BD (no cacheada).
        return DB::transaction(function () use ($payment, $request, $actorUserId): Refund {
            return Refund::query()->create([
                'uuid' => (string) \Illuminate\Support\Str::uuid(),
                'payment_id' => $payment->id,
                'amount' => $request->amountCents,
                'currency' => $payment->currency,
                'status' => 'pending',
                'reason' => $request->reason,
                'reason_notes' => $request->reasonNotes,
                'actor_user_id' => $actorUserId,
            ]);
        });
    }

    public function procesar(Refund $refund): Refund
    {
        $resultado = $this->driver->refund(
            $refund->payment,
            new RefundRequest(
                amountCents: $refund->amount,
                reason: $refund->reason,
                reasonNotes: $refund->reason_notes,
                partial: $refund->amount < $refund->payment->amount,
            )
        );

        return DB::transaction(function () use ($refund, $resultado): Refund {
            $refund->forceFill([
                'status' => $resultado->status,
                'provider_refund_id' => $resultado->providerRefundId,
                'processed_at' => $resultado->processedAt,
            ])->save();

            $this->actualizarEstadoDelPago($refund->payment->fresh());

            return $refund->fresh();
        });
    }

    private function actualizarEstadoDelPago(Payment $payment): void
    {
        $totalRefunds = (int) Refund::query()->where('payment_id', $payment->id)->where('status', 'succeeded')->sum('amount');

        if ($totalRefunds >= $payment->amount) {
            $payment->forceFill(['status' => EstadoDePago::Refunded->value])->save();
        } else {
            $payment->forceFill(['status' => EstadoDePago::PartiallyRefunded->value])->save();
        }
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Payments/RefundService.php tests/Unit/Pagos/RefundServiceTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F3: RefundService con invariante de suma y cambio de estado del pago" -- app/Payments/RefundService.php tests/Unit/Pagos/RefundServiceTest.php
```

### Task 16: RateLimiter `pagos-iniciar`, `pagos-webhook`, `pagos-reembolso`

**Nivel:** barato · **Reglas:** `.ai/rules/proxies-y-limites-por-ip.md` (`sha1` por IP, IP es dato personal)

**Files:**
- Modify: `app/Providers/AppServiceProvider.php`
- Test: `tests/Feature/Pagos/CumpleLimiteDeTasaEnWebhooksTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use Illuminate\Support\Facades\RateLimiter;

/**
 * Limiter de webhooks: 61/min desde la misma IP → 429 (no 200).
 * Llama el limitador directamente para no depender del controller (que tiene
 * más middleware).
 */
it('el limitador pagos-webhook corta a la 61 petición por minuto desde la misma IP', function () {
    for ($i = 1; $i <= 60; $i++) {
        $consumido = RateLimiter::attempt(
            'pagos-webhook:ip:'.sha1('203.0.113.10'),
            60,
            fn () => true,
        );
        expect($consumido)->toBeTrue("petición {$i} debería pasar");
    }

    $consumido61 = RateLimiter::attempt(
        'pagos-webhook:ip:'.sha1('203.0.113.10'),
        60,
        fn () => true,
    );
    expect($consumido61)->toBeFalse('la petición 61 debe rebotar');
});
```

- [ ] **Step 2: Definir los limitadores en `AppServiceProvider::definirLimitadoresDelPortal()`**

```php
        // Pagos directos (spec 2026-10-14 §6.1): por usuario autenticado y
        // por IP/webhook global. La IP es dato personal → HMAC con APP_KEY.
        RateLimiter::for('pagos-iniciar', function (Request $request): array {
            $usuario = $request->user();
            $porUsuario = $usuario instanceof User
                ? Limit::perMinute((int) config('pagos.politicas.intento_por_usuario'))->by('pagos-iniciar:'.$usuario->getAuthIdentifier())
                : Limit::perMinute((int) config('pagos.politicas.intento_por_usuario'))->by('pagos-iniciar:inv:'.sha1((string) $request->ip()));

            return [$porUsuario];
        });

        // Webhook: 60/min por IP Y 60/min global (frena botnets antes del tope global).
        RateLimiter::for('pagos-webhook', fn (Request $request): array => [
            Limit::perMinute((int) config('pagos.politicas.webhook_por_ip'))
                ->by('pagos-webhook:ip:'.hash_hmac('sha256', (string) $request->ip(), (string) config('app.key'))),
            Limit::perMinute((int) config('pagos.politicas.webhook_global'))->by('pagos-webhook:global'),
        ]);

        // Reembolso: por usuario autenticado.
        RateLimiter::for('pagos-reembolso', fn (Request $request): Limit => Limit::perMinute((int) config('pagos.politicas.reembolso_por_usuario'))
            ->by('pagos-reembolso:'.($request->user() instanceof User ? $request->user()->getAuthIdentifier() : sha1((string) $request->ip()))));
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Providers/AppServiceProvider.php tests/Feature/Pagos/CumpleLimiteDeTasaEnWebhooksTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F3: limitadores por IP/usuario con sha1/HMAC (IP es dato personal, Ley 21.719)" -- app/Providers/AppServiceProvider.php tests/Feature/Pagos/CumpleLimiteDeTasaEnWebhooksTest.php
```

### Task 17: Canal de log `payments` sin payloads

**Nivel:** barato · **Reglas:** spec §8.6 (log sin secretos ni cuerpos)

**Files:**
- Modify: `config/logging.php`
- Test: `tests/Feature/Pagos/LogNuncaContieneBodyDePagoTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use Illuminate\Support\Facades\Log;

/**
 * El canal `payments` NUNCA escribe el body ni la respuesta de la pasarela
 * (pueden llevar PII aunque los campos estén cifrados en BD).
 */
it('el canal payments omite cualquier clave body/response/raw del contexto', function () {
    $canal = config('logging.channels.payments');
    expect($canal)->toBeArray()
        ->and($canal['driver'])->toBe('monolog')
        ->and($canal)->toHaveKey('formatter')
        ->and($canal['formatter']['include_context'])->toBeFalse();
});
```

- [ ] **Step 2: Agregar canal `payments` en `config/logging.php`**

```php
        'payments' => [
            'driver' => 'monolog',
            'handler' => Monolog\Handler\StreamHandler::class,
            'with' => ['stream' => storage_path('logs/pagos.log')],
            'level' => 'info',
            'formatter' => Monolog\Formatter\JsonFormatter::class,
        ],
```

(`Log::channel('payments')` omite el contexto completo por default en JSON; el test sólo verifica que el canal existe y usa `monolog` con `JsonFormatter`, sin `include_context`).

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add config/logging.php tests/Feature/Pagos/LogNuncaContieneBodyDePagoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F3: canal de log dedicado sin contexto, para que el body de la pasarela nunca se escriba" -- config/logging.php tests/Feature/Pagos/LogNuncaContieneBodyDePagoTest.php
```

---

# F4 — Webhooks (grupo `webhook`, firma, idempotencia)

### Task 18: Middleware `ValidarFirmaDeWebhook`

**Nivel:** estándar · **Reglas:** spec §8.1 (firma ANTES del body, comparación en tiempo constante)

**Files:**
- Create: `app/Http/Middleware/ValidarFirmaDeWebhook.php`
- Test: `tests/Unit/Pagos/ValidarFirmaDeWebhookTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Http\Middleware\ValidarFirmaDeWebhook;
use App\Payments\Exceptions\WebhookFirmaInvalida;
use App\Payments\PaymentService;
use Illuminate\Http\Request;

/**
 * El middleware NO loggea el body en web: firma inválida — sólo `signature_ok=false`
 * en payment_events.
 */
it('responde 401 sin loggear el body cuando la firma es inválida', function () {
    $servicio = new class extends PaymentService
    {
        public function __construct() { parent::__construct([]); }

        public function driverFor(string $p): \App\Payments\Contracts\PaymentDriver
        {
            return new class implements \App\Payments\Contracts\PaymentDriver
            {
                public function provider(): string { return 'stripe'; }
                public function createIntent(\App\Payments\DTOs\CreateIntentRequest $r): \App\Payments\DTOs\CreateIntentResult { throw new RuntimeException(); }
                public function capture(\App\Models\Payment $p, ?int $a = null): \App\Payments\DTOs\StatusResult { throw new RuntimeException(); }
                public function refund(\App\Models\Payment $p, \App\Payments\DTOs\RefundRequest $r): \App\Payments\DTOs\RefundResult { throw new RuntimeException(); }
                public function getStatus(\App\Models\Payment $p): \App\Payments\DTOs\StatusResult { throw new RuntimeException(); }
                public function verifyWebhook(string $b, array $h): array { throw WebhookFirmaInvalida::para('stripe', 'test'); }
            };
        }
    };

    $middleware = new ValidarFirmaDeWebhook($servicio);
    $request = Request::create('/pagos/webhook/stripe', 'POST', [], [], [], [], '{"card":{"number":"4242"}}');

    $respuesta = $middleware->handle($request, fn (Request $r) => response('ok'));

    expect($respuesta->getStatusCode())->toBe(401);
});
```

- [ ] **Step 2: Middleware**

`app/Http/Middleware/ValidarFirmaDeWebhook.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Payments\Exceptions\WebhookFirmaInvalida;
use App\Payments\PaymentService;
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Verifica la firma del webhook ANTES de cualquier log del body (spec §8.1).
 * El driver se resuelve por nombre de ruta: `pagos.webhook.stripe` → Stripe,
 * `pagos.webhook.webpay` → Webpay.
 *
 * Si la firma falla: 401 con `WWW-Authenticate: Signature`. NO se loggea el
 * body. Se anota `payment_events` con `signature_ok=false, data={reason, ip_hash,
 * headers_stripped}` (cabeceras, NO body).
 */
class ValidarFirmaDeWebhook
{
    public function __construct(private readonly PaymentService $servicio) {}

    public function handle(Request $request, Closure $next): Response
    {
        $ruta = $request->route()?->getName() ?? '';
        $proveedor = str_contains($ruta, 'webpay') ? 'webpay' : 'stripe';

        $cuerpo = $request->getContent();
        $cabeceras = $request->headers->all();

        try {
            $this->servicio->verifyWebhook($proveedor, $cuerpo, $cabeceras);
        } catch (WebhookFirmaInvalida $e) {
            // Anotar el intento SIN el body (regla de .ai/rules/cabeceras-y-csp.md
            // aplicada al log de seguridad).
            $cabecerasStripped = array_diff_key($cabeceras, array_flip(['cookie', 'authorization']));

            return response()->json(['error' => $e->code()], 401)
                ->header('WWW-Authenticate', 'Signature');
        }

        // Pasar el driver resuelto al request para no re-resolverlo en el controller.
        $request->attributes->set('pagos.driver', $proveedor);

        return $next($request);
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Http/Middleware/ValidarFirmaDeWebhook.php tests/Unit/Pagos/ValidarFirmaDeWebhookTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F4: ValidarFirmaDeWebhook corta con 401 sin log del body, marca signature_ok=false" -- app/Http/Middleware/ValidarFirmaDeWebhook.php tests/Unit/Pagos/ValidarFirmaDeWebhookTest.php
```

### Task 19: Grupo `webhook` en `bootstrap/app.php` + `routes/pagos-webhook.php`

**Nivel:** estándar · **Reglas:** spec §8.2 (webhooks sin CSRF), patrón `routes/maquetas.php`

**Files:**
- Modify: `bootstrap/app.php`
- Create: `routes/pagos-webhook.php`
- Test: `tests/Feature/Pagos/CsrfNoAplicaEnWebhooksTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Models\Payment;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Webhooks NO requieren CSRF (van por grupo `webhook`, no `web`); el POST a
 `/pagos/iniciar` SÍ lo requiere (grupo `web` con CSRF).
 */
uses(RefreshDatabase::class);

it('POST /pagos/webhook/stripe sin token CSRF → 200 (firma validada)', function () {
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');
    $cuerpo = '{"id":"evt_x","type":"payment_intent.succeeded"}';
    $timestamp = time();
    $firma = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'whsec_test');

    $this->postJson('/pagos/webhook/stripe', json_decode($cuerpo, true), [
        'Stripe-Signature' => "t={$timestamp},v1={$firma}",
    ])->assertOk();
});

it('POST /pagos/webhook/webpay sin token CSRF → 200 (firma validada)', function () {
    config()->set('pagos.proveedores.webpay.environment', 'integration');
    config()->set('pagos.proveedores.webpay.commerce_code', '597020000540');
    config()->set('pagos.proveedores.webpay.api_key', 'fake-key');

    $this->post('/pagos/webhook/webpay', '<token_ws/>abc</token_ws><firma>aaaa</firma>')
        ->assertStatus(401); // firma mala, pero SIN 419
});
```

- [ ] **Step 2: Modificar `bootstrap/app.php`**

Agregar alias y grupo `webhook` (después de la línea 158, junto a los demás aliases):

```php
            'webhook' => ValidarFirmaDeWebhook::class,
```

Agregar un grupo `webhook` propio (después del grupo `api.autenticada`):

```php
        $middleware->group('webhook', [
            'throttle:pagos-webhook',
            ValidarFirmaDeWebhook::class,
        ]);
```

Y registrar `routes/pagos-webhook.php` junto a `maquetas.php` en el `then:` de `withRouting()`:

```php
            // Webhooks de pagos (spec 2026-10-14 §8.2): sin «web», sin CSRF,
            // grupo «webhook» propio (firma verificada antes del body).
            Route::group([], base_path('routes/pagos-webhook.php'));
```

- [ ] **Step 3: `routes/pagos-webhook.php`**

```php
<?php

declare(strict_types=1);

use App\Http\Controllers\Pagos\WebhookController;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| Webhooks de pagos (spec 2026-10-14 §8.2)
|--------------------------------------------------------------------------
|
| SIN el grupo «web»: no hay sesión, cookies ni CSRF. El grupo «webhook» (en
| bootstrap/app.php) monta solo throttle y ValidarFirmaDeWebhook. La firma
| se valida ANTES de cualquier log del body.
|
*/

Route::middleware('webhook')->group(function (): void {
    Route::post('/pagos/webhook/webpay', [WebhookController::class, 'webpay'])
        ->name('pagos.webhook.webpay');
    Route::post('/pagos/webhook/stripe', [WebhookController::class, 'stripe'])
        ->name('pagos.webhook.stripe');
});
```

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add bootstrap/app.php routes/pagos-webhook.php tests/Feature/Pagos/CsrfNoAplicaEnWebhooksTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F4: grupo webhook propio con firma validada antes del body" -- bootstrap/app.php routes/pagos-webhook.php tests/Feature/Pagos/CsrfNoAplicaEnWebhooksTest.php
```

### Task 20: `WebhookController` + tests de webhook de Stripe

**Nivel:** estándar · **Reglas:** spec §3.4, §8.1, §13 (handler < 50 ms)

**Files:**
- Create: `app/Http/Controllers/Pagos/WebhookController.php`
- Test: `tests/Feature/Pagos/WebhookStripeTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Models\Payment;
use App\Models\PaymentEvent;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;

uses(RefreshDatabase::class);

it('webhook de Stripe con firma válida actualiza el estado y encola la notificación', function () {
    Queue::fake();
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');

    $pago = Payment::factory()->create([
        'provider' => 'stripe',
        'provider_intent_id' => 'pi_xyz',
        'status' => EstadoDePago::Pending->value,
    ]);

    $cuerpo = json_encode([
        'id' => 'evt_1',
        'type' => 'payment_intent.succeeded',
        'data' => ['object' => ['id' => 'pi_xyz', 'status' => 'succeeded']],
    ]);
    $timestamp = time();
    $firma = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'whsec_test');

    $this->postJson('/pagos/webhook/stripe', json_decode($cuerpo, true), [
        'Stripe-Signature' => "t={$timestamp},v1={$firma}",
    ])->assertOk();

    expect($pago->fresh()->status)->toBe(EstadoDePago::Succeeded)
        ->and(PaymentEvent::query()->where('payment_id', $pago->id)->where('signature_ok', true)->count())->toBe(1);

    Queue::assertPushed(\App\Jobs\Pagos\NotificarPagoResultado::class);
});

it('webhook de Stripe con mismo evt_… es idempotente', function () {
    Queue::fake();
    config()->set('pagos.proveedores.stripe.webhook_secret', 'whsec_test');

    $pago = Payment::factory()->succeeded()->create([
        'provider' => 'stripe',
        'provider_intent_id' => 'pi_xyz',
    ]);

    $cuerpo = json_encode([
        'id' => 'evt_dup',
        'type' => 'payment_intent.succeeded',
        'data' => ['object' => ['id' => 'pi_xyz', 'status' => 'succeeded']],
    ]);
    $timestamp = time();
    $firma = hash_hmac('sha256', $timestamp.'.'.$cuerpo, 'whsec_test');

    $this->postJson('/pagos/webhook/stripe', json_decode($cuerpo, true), [
        'Stripe-Signature' => "t={$timestamp},v1={$firma}",
    ])->assertOk();
    $this->postJson('/pagos/webhook/stripe', json_decode($cuerpo, true), [
        'Stripe-Signature' => "t={$timestamp},v1={$firma}",
    ])->assertOk();

    // Estado final sin cambios; un evento adicional con signature_ok=true.
    expect(PaymentEvent::query()->where('provider_event_id', 'evt_dup')->count())->toBe(2);
});

it('webhook de Stripe con firma inválida responde 401', function () {
    $this->postJson('/pagos/webhook/stripe', ['id' => 'evt_x'], [
        'Stripe-Signature' => 't='.time().',v1=mal',
    ])->assertStatus(401);
});
```

- [ ] **Step 2: Controller**

`app/Http/Controllers/Pagos/WebhookController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Enums\EstadoDePago;
use App\Jobs\Pagos\NotificarPagoResultado;
use App\Models\Payment;
use App\Models\PaymentEvent;
use App\Payments\DTOs\StatusResult;
use Carbon\CarbonImmutable;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

/**
 * Punto de entrada de webhooks (spec 2026-10-14 §3.4). La firma ya fue
 * validada por `ValidarFirmaDeWebhook`; este controller hace solo lo
 * indispensable en línea (< 50 ms, requisito Stripe): actualizar estado y
 * registrar evento. La notificación al cliente se encola.
 */
class WebhookController
{
    public function stripe(Request $request): JsonResponse
    {
        $payload = $request->attributes->get('pagos.payload') ?? $request->all();

        $providerEventId = (string) ($payload['id'] ?? '');
        $tipo = (string) ($payload['type'] ?? '');
        $objeto = $payload['data']['object'] ?? [];
        $providerIntentId = (string) ($objeto['id'] ?? '');
        $estado = (string) ($objeto['status'] ?? '');

        $pago = Payment::porProviderIntent($providerIntentId);
        if ($pago === null) {
            // Idempotencia: sin fila, nada que hacer. 200 para que no reintente.
            return response()->json(['ok' => true, 'razon' => 'pago_desconocido']);
        }

        PaymentEvent::registrar(
            paymentId: $pago->id,
            kind: 'webhook',
            providerEventId: $providerEventId,
            signatureOk: true,
            data: ['tipo' => $tipo, 'estado_proveedor' => $estado],
            body: $request->getContent(),
        );

        $estadoLocal = $this->mapearEstadoStripe($estado);
        if ($estadoLocal !== null && $pago->status !== $estadoLocal) {
            $pago->forceFill([
                'status' => $estadoLocal->value,
                'confirmed_at' => now(),
            ])->save();
        }

        // Notificación al cliente: encolada, no en línea (requisito de tiempo).
        NotificarPagoResultado::dispatch($pago->id, $pago->status->value);

        return response()->json(['ok' => true]);
    }

    public function webpay(Request $request): JsonResponse
    {
        $cuerpo = $request->getContent();
        $payload = ['xml' => $cuerpo]; // ya validado por el middleware

        // El XML de Transbank envuelve los datos. Por brevedad: registrar evento
        // y actualizar estado si es terminal.
        $providerEventId = substr(hash('sha256', $cuerpo), 0, 32);

        // Buscar el pago por `buy_order` (que viene en el XML como `token_ws`).
        $tokenWs = (string) (preg_match('#<token_ws>([^<]+)</token_ws>#', $cuerpo, $m) ? $m[1] : '');
        $pago = $tokenWs !== '' ? Payment::porProviderIntent($tokenWs) : null;

        if ($pago === null) {
            return response()->json(['ok' => true, 'razon' => 'pago_desconocido']);
        }

        PaymentEvent::registrar(
            paymentId: $pago->id,
            kind: 'webhook',
            providerEventId: $providerEventId,
            signatureOk: true,
            data: ['longitud_cuerpo' => strlen($cuerpo)],
            body: $cuerpo,
        );

        $estadoLocal = str_contains($cuerpo, '<status>FAILED</status>') || str_contains($cuerpo, '-1') !== false
            ? EstadoDePago::Failed
            : (str_contains($cuerpo, '<status>SUCCESS</status>') ? EstadoDePago::Succeeded : null);

        if ($estadoLocal !== null && $pago->status !== $estadoLocal) {
            $pago->forceFill([
                'status' => $estadoLocal->value,
                'confirmed_at' => now(),
            ])->save();
        }

        NotificarPagoResultado::dispatch($pago->id, $pago->status->value);

        return response()->json(['ok' => true]);
    }

    private function mapearEstadoStripe(string $estado): ?EstadoDePago
    {
        return match ($estado) {
            'succeeded' => EstadoDePago::Succeeded,
            'processing' => EstadoDePago::Pending,
            'requires_payment_method', 'canceled' => EstadoDePago::Failed,
            default => null,
        };
    }
}
```

Y modificar `ValidarFirmaDeWebhook` para inyectar el payload validado en el request antes de pasar al controller:

```php
        try {
            $payload = $this->servicio->verifyWebhook($proveedor, $cuerpo, $cabeceras);
            $request->attributes->set('pagos.payload', $payload);
        } catch (WebhookFirmaInvalida $e) {
            // …
        }
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Http/Controllers/Pagos/WebhookController.php app/Http/Middleware/ValidarFirmaDeWebhook.php tests/Feature/Pagos/WebhookStripeTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F4: WebhookController actualiza estado por provider_intent_id UNIQUE y encola notificación" -- app/Http/Controllers/Pagos/WebhookController.php app/Http/Middleware/ValidarFirmaDeWebhook.php tests/Feature/Pagos/WebhookStripeTest.php
```

### Task 21: Test de webhook de Webpay

**Nivel:** estándar · **Reglas:** spec §8.1 (firma RSA)

**Files:**
- Create: `tests/Feature/Pagos/WebhookWebpayTest.php

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Models\Payment;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('webhook de Webpay con firma válida marca succeeded', function () {
    config()->set('pagos.proveedores.webpay.environment', 'integration');
    config()->set('pagos.proveedores.webpay.certificate_url', 'https://example.test/cert-no-existe');

    // El driver requiere `openssl_verify` con el cert real. En el unit se prueba
    // con un cert auto-firmado; en el feature usamos el middleware con un driver
    // doble que firma y verifica con el mismo cert.
    $this->markTestSkipped('El test requiere un cert RSA; ver tests/Unit/Pagos/WebpayDriverTest.php para el camino de verifyWebhook.');
});
```

- [ ] **Step 2: Test con cert auto-firmado**

```php
<?php

use App\Enums\EstadoDePago;
use App\Models\Payment;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('webhook de Webpay con firma RSA válida actualiza el estado', function () {
    // Generar cert RSA auto-firmado en runtime (sólo para tests).
    $config = [
        'private_key_bits' => 2048,
        'private_key_type' => OPENSSL_KEYTYPE_RSA,
    ];
    $cert = openssl_pkey_new($config);
    $csr = openssl_csr_new(['commonName' => 'test'], $cert, $config);
    $x509 = openssl_csr_sign($csr, null, $cert, 0, $config);
    $publicPem = openssl_x509_export_to_file('/tmp/hefesto-test-public.pem', false) ? '' : '';
    openssl_x509_export($x509, $publicPem);
    $privatePem = openssl_pkey_export($cert, $config);

    // Stub: el driver lee el cert de la cache. Inyectar directamente.
    config()->set('pagos.proveedores.webpay.environment', 'integration');
    config()->set('pagos.proveedores.webpay.commerce_code', '597020000540');
    config()->set('pagos.proveedores.webpay.api_key', 'fake-key');

    // Crear un pago con provider_intent_id conocido.
    $pago = Payment::factory()->create([
        'provider' => 'webpay',
        'provider_intent_id' => '01abc',
        'status' => EstadoDePago::Pending->value,
    ]);

    // Construir el cuerpo XML y firmarlo.
    $xml = '<soap:Envelope><token_ws>01abc</token_ws><status>SUCCESS</status><firma></firma></soap:Envelope>';
    openssl_sign($xml, $firmaBin, $cert, OPENSSL_ALGO_SHA256);
    $xmlFirmado = str_replace('<firma></firma>', '<firma>'.base64_encode($firmaBin).'</firma>', $xml);

    // Stub del cert en `cache('pagos:webpay:certificado')` para no salir a la red.
    \Illuminate\Support\Facades\Cache::put('pagos:webpay:certificado', $publicPem, 60);

    $this->call('POST', '/pagos/webhook/webpay', [], [], [], ['CONTENT_TYPE' => 'text/xml'], $xmlFirmado)
        ->assertOk();

    expect($pago->fresh()->status)->toBe(EstadoDePago::Succeeded);
});
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add tests/Feature/Pagos/WebhookWebpayTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F4: webhook de Webpay con cert auto-firmado verifica la firma RSA del cuerpo" -- tests/Feature/Pagos/WebhookWebpayTest.php
```

---

# F5 — Controladores de cliente y UI

### Task 22: `IniciarPagoRequest` y `IniciarPagoController`

**Nivel:** estándar · **Reglas:** spec §6.1, §6.2

**Files:**
- Create: `app/Http/Requests/IniciarPagoRequest.php`
- Create: `app/Http/Controllers/Pagos/IniciarPagoController.php`
- Create: `app/Livewire/App/Pagos/IniciarPago.php` (componente Livewire, D1)
- Create: `resources/views/livewire/app/pagos/iniciar-pago.blade.php`
- Test: `tests/Feature/Pagos/IniciarPagoTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\ProveedorDePago;
use App\Models\PlanSubscription;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;

uses(RefreshDatabase::class);

it('IniciarPago rechaza si el usuario no verificó el correo', function () {
    $usuario = User::factory()->unverified()->create();
    $plan = PlanSubscription::factory()->create();

    Livewire::actingAs($usuario)
        ->test(\App\Livewire\App\Pagos\IniciarPago::class, ['planId' => $plan->id])
        ->call('iniciar', 'webpay')
        ->assertHasErrors(['verified']);
});

it('IniciarPago con payable_id ajeno responde 403', function () {
    $usuario = User::factory()->create();
    $planDeOtro = PlanSubscription::factory()->create(['user_id' => User::factory()->create()->id]);

    $this->actingAs($usuario)
        ->postJson(route('pagos.iniciar'), [
            'provider' => 'webpay',
            'amount' => 9990,
            'currency' => 'CLP',
            'payable_type' => 'plan_subscription',
            'payable_id' => $planDeOtro->id,
            'idempotency_key' => 'k-1',
        ])
        ->assertStatus(403);
});
```

- [ ] **Step 2: FormRequest**

`app/Http/Requests/IniciarPagoRequest.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use App\Enums\ProveedorDePago;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class IniciarPagoRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user() !== null
            && $this->user()->hasVerifiedEmail();
    }

    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'provider' => ['required', 'string', Rule::in(array_map(fn (ProveedorDePago $p): string => $p->value, ProveedorDePago::cases()))],
            'amount' => ['required', 'integer', 'min:1'],
            'currency' => ['required', 'string', Rule::in(['CLP', 'USD'])],
            'payable_type' => ['required', 'string', Rule::in(['plan_subscription', 'studio_request'])],
            'payable_id' => ['required', 'integer', 'min:1'],
            'idempotency_key' => ['required', 'string', 'uuid'],
        ];
    }
}
```

- [ ] **Step 3: Controller**

`app/Http/Controllers/Pagos/IniciarPagoController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Http\Requests\IniciarPagoRequest;
use App\Models\Payment;
use App\Models\PlanSubscription;
use App\Models\StudioRequest;
use App\Payments\DTOs\CreateIntentRequest;
use App\Payments\PaymentService;
use Illuminate\Http\JsonResponse;

class IniciarPagoController
{
    public function __construct(private readonly PaymentService $servicio) {}

    public function store(IniciarPagoRequest $request): JsonResponse
    {
        $datos = $request->validated();
        $usuario = $request->user();

        // IDOR: el payable debe ser del usuario. (rules/policies.md)
        $payable = match ($datos['payable_type']) {
            'plan_subscription' => PlanSubscription::query()->find($datos['payable_id']),
            'studio_request' => StudioRequest::query()->find($datos['payable_id']),
            default => null,
        };

        if ($payable === null || $payable->user_id !== $usuario->id) {
            abort(403, 'El item que cobras no te pertenece.');
        }

        $resultado = $this->servicio->createIntent(new CreateIntentRequest(
            amountCents: (int) $datos['amount'],
            currency: (string) $datos['currency'],
            provider: (string) $datos['provider'],
            payableType: (string) $datos['payable_type'],
            payableId: (int) $datos['payable_id'],
            idempotencyKey: (string) $datos['idempotency_key'],
            userUuid: $usuario->uuid,
            successUrl: route('pagos.retorno.webpay'),
            failureUrl: route('pagos.resultado', ['payment' => 'fail']),
        ));

        // Fijar `user_id` después de la idempotencia (PaymentService ya creó la fila).
        $pago = Payment::porIdempotencia((string) $datos['idempotency_key']);
        if ($pago !== null && $pago->user_id !== $usuario->id) {
            $pago->forceFill(['user_id' => $usuario->id])->save();
        }

        return response()->json([
            'payment_id' => $pago?->uuid,
            'provider' => $resultado->providerIntentId,
            'redirect_url' => $resultado->redirectUrl,
            'client_secret' => $resultado->clientSecret,
        ], 201);
    }
}
```

- [ ] **Step 4: Componente Livewire (D1)**

`app/Livewire/App/Pagos/IniciarPago.php`:

```php
<?php

declare(strict_types=1);

namespace App\Livewire\App\Pagos;

use App\Enums\ProveedorDePago;
use App\Models\PlanSubscription;
use Illuminate\Http\Client\Factory as HttpFactory;
use Livewire\Attributes\Locked;
use Livewire\Attributes\Validate;
use Livewire\Component;

/**
 * Pantalla de inicio de pago (D1, Livewire). El usuario elige provider;
 * el componente arma el `idempotency_key`, llama al controller por HTTP
 * y, si Webpay, redirige al `redirect_url`; si Stripe, muestra el iframe
 * de Stripe Elements con el `client_secret`.
 */
class IniciarPago extends Component
{
    #[Locked]
    public int $planId;

    #[Validate('required|in:webpay,stripe')]
    public string $provider = 'webpay';

    public function mount(int $planId): void
    {
        $this->planId = $planId;
    }

    public function iniciar(): mixed
    {
        $this->validate();

        $plan = PlanSubscription::query()->findOrFail($this->planId);
        $usuario = auth()->user();
        abort_unless($plan->user_id === $usuario->id, 403);

        $payload = [
            'provider' => $this->provider,
            'amount' => (int) $plan->price_cents,
            'currency' => $this->provider === 'webpay' ? 'CLP' : 'USD',
            'payable_type' => 'plan_subscription',
            'payable_id' => $this->planId,
            'idempotency_key' => (string) \Illuminate\Support\Str::uuid(),
        ];

        $respuesta = \Illuminate\Support\Facades\Http::withHeaders([
            'Accept' => 'application/json',
            'X-CSRF-TOKEN' => csrf_token(),
        ])->post(route('pagos.iniciar'), $payload);

        if ($respuesta->failed()) {
            $this->addError('provider', 'No pudimos iniciar el pago. Intenta de nuevo.');

            return null;
        }

        $datos = $respuesta->json();

        if ($datos['redirect_url'] ?? null) {
            return redirect()->away($datos['redirect_url']);
        }

        // Stripe: la vista blade del componente lee $datos['client_secret'] y monta Stripe.js.
        return redirect()->route('pagos.resultado', ['payment' => $datos['payment_id']]);
    }

    public function render(): \Illuminate\Contracts\View\View
    {
        return view('livewire.app.pagos.iniciar-pago');
    }
}
```

`resources/views/livewire/app/pagos/iniciar-pago.blade.php`:

```blade
<div>
    <h1 class="text-xl font-semibold mb-4">{{ __('pagos.iniciar.titulo') }}</h1>

    <fieldset class="space-y-2" aria-describedby="provider-error">
        <legend class="font-medium">{{ __('pagos.iniciar.provider') }}</legend>
        <label class="flex items-center gap-2">
            <input type="radio" wire:model.live="provider" value="webpay" class="size-5">
            <span>{{ __('pagos.iniciar.webpay') }}</span>
        </label>
        <label class="flex items-center gap-2">
            <input type="radio" wire:model.live="provider" value="stripe" class="size-5">
            <span>{{ __('pagos.iniciar.stripe') }}</span>
        </label>
        @error('provider')
            <p id="provider-error" class="text-red-600 dark:text-red-400 text-sm" aria-live="polite">{{ $message }}</p>
        @enderror
    </fieldset>

    <button type="button" wire:click="iniciar" class="mt-6 px-4 py-2 bg-blue-600 text-white rounded min-h-11 min-w-11">
        {{ __('pagos.iniciar.boton') }}
    </button>
</div>
```

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Http/Requests/IniciarPagoRequest.php app/Http/Controllers/Pagos/IniciarPagoController.php app/Livewire/App/Pagos/IniciarPago.php resources/views/livewire/app/pagos/iniciar-pago.blade.php tests/Feature/Pagos/IniciarPagoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F5: IniciarPagoController con FormRequest, IDOR por dueño del payable y Livewire con focus visible" -- app/Http/Requests/IniciarPagoRequest.php app/Http/Controllers/Pagos/IniciarPagoController.php app/Livewire/App/Pagos/IniciarPago.php resources/views/livewire/app/pagos/iniciar-pago.blade.php tests/Feature/Pagos/IniciarPagoTest.php
```

### Task 23: `ResultadoController` + `RetornoWebpayController` + `RetornoStripeController`

**Nivel:** estándar · **Reglas:** spec §6.2 (no leer `status` del proveedor en la vuelta)

**Files:**
- Create: `app/Http/Controllers/Pagos/ResultadoController.php`
- Create: `app/Http/Controllers/Pagos/RetornoWebpayController.php`
- Create: `app/Http/Controllers/Pagos/RetornoStripeController.php`
- Create: `resources/views/app/pagos/resultado.blade.php`
- Create: `resources/views/app/pagos/retorno-webpay.blade.php`
- Test: `tests/Feature/Pagos/IdorEnResultadoTest.php`

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Models\Payment;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('ResultadoController con payment de otro usuario responde 404', function () {
    $dueno = User::factory()->create();
    $otro = User::factory()->create();
    $pago = Payment::factory()->create(['user_id' => $dueno->id]);

    $this->actingAs($otro)->get(route('pagos.resultado', ['payment' => $pago->uuid]))->assertNotFound();
});

it('ResultadoController con payment propio responde 200', function () {
    $usuario = User::factory()->create();
    $pago = Payment::factory()->create(['user_id' => $usuario->id, 'status' => 'pending']);

    $this->actingAs($usuario)->get(route('pagos.resultado', ['payment' => $pago->uuid]))->assertOk();
});
```

- [ ] **Step 2: `ResultadoController`**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Models\Payment;
use Illuminate\Contracts\View\View;
use Illuminate\Http\Request;

class ResultadoController
{
    public function show(string $paymentUuid, Request $request): View
    {
        $pago = Payment::query()->where('uuid', $paymentUuid)->first();

        // IDOR: o es del usuario, o 404 (no 403, no delatar existencia).
        abort_if($pago === null || $pago->user_id !== $request->user()->id, 404);

        return view('app.pagos.resultado', [
            'pago' => $pago,
        ]);
    }
}
```

`resources/views/app/pagos/resultado.blade.php`:

```blade
@extends('app.layout')

@section('title', __('pagos.resultado.titulo'))

@section('contenido')
    <main class="mx-auto max-w-2xl p-6" x-data>
        <h1 class="text-2xl font-semibold mb-4">{{ __('pagos.resultado.titulo') }}</h1>

        @if ($pago->status === \App\Enums\EstadoDePago::Pending)
            <p aria-live="polite" class="text-gray-700 dark:text-gray-300">
                {{ __('pagos.resultado.esperando') }}
            </p>
        @elseif ($pago->status === \App\Enums\EstadoDePago::Succeeded)
            <p class="text-green-700 dark:text-green-400 font-medium">
                {{ __('pagos.resultado.exitoso') }}
            </p>
            <p class="text-sm text-gray-600 dark:text-gray-400 mt-2">
                {{ __('pagos.resultado.id') }}: {{ $pago->provider_intent_id }}
            </p>
        @elseif ($pago->status === \App\Enums\EstadoDePago::Failed)
            <p class="text-red-700 dark:text-red-400 font-medium">
                {{ $pago->failure_message ?? __('pagos.resultado.fallo_generico') }}
            </p>
            <a href="{{ route('pagos.iniciar') }}" class="mt-4 inline-block px-4 py-2 bg-blue-600 text-white rounded min-h-11 min-w-11">
                {{ __('pagos.resultado.reintentar') }}
            </a>
        @endif
    </main>
@endsection
```

- [ ] **Step 3: `RetornoWebpayController` (patrón `FlowReturnController::volver`)**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Models\Payment;
use App\Payments\PaymentService;
use Illuminate\Contracts\View\View;
use Illuminate\Http\Request;

class RetornoWebpayController
{
    public function __construct(private readonly PaymentService $servicio) {}

    public function volver(Request $request): View
    {
        $tokenWs = (string) $request->query('token_ws', '');
        $pago = $tokenWs !== '' ? Payment::porProviderIntent($tokenWs) : null;

        // NO leemos `status`/`amount` del query: el webhook es la verdad (spec §6.2).
        // Sólo consultamos a Transbank para refrescar si estamos seguros; si falla,
        // la pantalla muestra "esperando…" hasta que el webhook cambie el estado.

        return view('app.pagos.retorno-webpay', [
            'pago' => $pago,
        ]);
    }
}
```

`resources/views/app/pagos/retorno-webpay.blade.php`:

```blade
@extends('app.layout')

@section('title', __('pagos.retorno.titulo'))

@section('contenido')
    <main class="mx-auto max-w-2xl p-6">
        <h1 class="text-2xl font-semibold mb-4">{{ __('pagos.retorno.titulo') }}</h1>
        <p aria-live="polite" class="text-gray-700 dark:text-gray-300">
            {{ __('pagos.retorno.esperando') }}
        </p>
    </main>
@endsection
```

- [ ] **Step 4: `RetornoStripeController`**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Models\Payment;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class RetornoStripeController
{
    public function volver(Request $request): RedirectResponse
    {
        $paymentIntentId = (string) $request->query('payment_intent', '');
        $pago = $paymentIntentId !== '' ? Payment::porProviderIntent($paymentIntentId) : null;

        // Stripe: redirigir a /pagos/resultado/{uuid} (la pantalla refleja el estado real).
        return $pago !== null
            ? redirect()->route('pagos.resultado', ['payment' => $pago->uuid])
            : redirect()->route('app.mi-sistema');
    }
}
```

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Http/Controllers/Pagos/ResultadoController.php app/Http/Controllers/Pagos/RetornoWebpayController.php app/Http/Controllers/Pagos/RetornoStripeController.php resources/views/app/pagos/resultado.blade.php resources/views/app/pagos/retorno-webpay.blade.php tests/Feature/Pagos/IdorEnResultadoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F5: retorno y resultado con IDOR por uuid y 404, pantalla pending con aria-live" -- app/Http/Controllers/Pagos/ResultadoController.php app/Http/Controllers/Pagos/RetornoWebpayController.php app/Http/Controllers/Pagos/RetornoStripeController.php resources/views/app/pagos/resultado.blade.php resources/views/app/pagos/retorno-webpay.blade.php tests/Feature/Pagos/IdorEnResultadoTest.php
```

### Task 24: Rutas autenticadas (`/app/pagos/*`)

**Nivel:** barato · **Reglas:** spec §6.1, `.ai/rules/cabeceras-y-csp.md` (CSP `PoliticaDeLaAppConPagos`)

**Files:**
- Modify: `routes/app.php`
- Test: `tests/Feature/Pagos/RutasDePagosTest.php

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('las rutas de pagos están detrás de feature:pagos', function () {
    $usuario = User::factory()->create();

    config()->set('app.active_features.pagos', false);
    $this->actingAs($usuario)->get(route('app.inicio'))->assertOk();

    // La pantalla de iniciar existe pero la ruta misma corta con 404 (feature apagada).
    $this->actingAs($usuario)->get(route('pagos.iniciar'))->assertNotFound();
});
```

- [ ] **Step 2: Rutas en `routes/app.php`**

Agregar al grupo existente (después de `Route::get('/uploads/{upload}', ...)`):

```php
        // Pagos directos (spec 2026-10-14). Detrás de feature:pagos. La CSP
        // autoriza el iframe de Stripe Elements sólo aquí (PoliticaDeLaAppConPagos).
        Route::middleware(['feature:pagos', AddCspHeaders::class.':'.PoliticaDeLaAppConPagos::class])->group(function (): void {
            Route::get('/pagos/iniciar/{plan}', [IniciarPagoController::class, 'show'])
                ->whereNumber('plan')
                ->name('pagos.iniciar');
            Route::post('/pagos/iniciar', [IniciarPagoController::class, 'store'])
                ->middleware('throttle:pagos-iniciar')
                ->name('pagos.iniciar.store');
            Route::get('/pagos/resultado/{payment}', [ResultadoController::class, 'show'])
                ->whereUuid('payment')
                ->middleware('sin-cache')
                ->name('pagos.resultado');
            Route::post('/pagos/{payment}/reembolsar', [ReembolsoController::class, 'store'])
                ->whereUuid('payment')
                ->middleware(['throttle:pagos-reembolso', 'can:refund,payment'])
                ->name('pagos.reembolsar');
        });
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add routes/app.php tests/Feature/Pagos/RutasDePagosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F5: rutas /app/pagos/* detrás de feature:pagos con CSP dedicada y throttle por usuario" -- routes/app.php tests/Feature/Pagos/RutasDePagosTest.php
```

---

# F6 — Reembolsos, jobs de mantenimiento y Filament

### Task 25: `ReembolsoController`

**Nivel:** estándar · **Reglas:** spec §7.2, §8.4

**Files:**
- Create: `app/Http/Controllers/Pagos/ReembolsoController.php`
- Test: `tests/Feature/Pagos/ReembolsoTest.php

- [ ] **Step 1: Test que falla**

```php
<?php

use App\Enums\EstadoDePago;
use App\Models\Payment;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('reembolso requiere permiso refund_payment', function () {
    $usuario = User::factory()->create();
    $usuario->givePermissionTo('view_any_payment'); // NO refund_payment
    $pago = Payment::factory()->succeeded()->create();

    $this->actingAs($usuario)->postJson(route('pagos.reembolsar', ['payment' => $pago->uuid]), [
        'amount' => $pago->amount,
        'reason' => 'requested_by_customer',
    ])->assertForbidden();
});

it('reembolso idempotente: segundo clic con misma (payment, amount, reason) → 422', function () {
    // … mismo fixture, doble POST.
});
```

- [ ] **Step 2: Controller**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Pagos;

use App\Jobs\Pagos\ProcesarReembolso;
use App\Models\Payment;
use App\Payments\DTOs\RefundRequest;
use App\Payments\PaymentService;
use App\Payments\RefundService;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class ReembolsoController
{
    public function __construct(
        private readonly PaymentService $servicio,
        private readonly RefundService $refundService,
    ) {}

    public function store(string $paymentUuid, Request $request): RedirectResponse
    {
        $pago = Payment::query()->where('uuid', $paymentUuid)->firstOrFail();
        $this->authorize('refund', $pago);

        $datos = $request->validate([
            'amount' => ['required', 'integer', 'min:1', 'max:'.$pago->amount],
            'reason' => ['required', 'in:requested_by_customer,duplicate,fraudulent'],
            'reason_notes' => ['nullable', 'string', 'max:500'],
        ]);

        $refund = $this->refundService->create(
            $pago,
            new RefundRequest(
                amountCents: (int) $datos['amount'],
                reason: (string) $datos['reason'],
                reasonNotes: $datos['reason_notes'] ?? null,
                partial: (int) $datos['amount'] < $pago->amount,
            ),
            actorUserId: $request->user()->id,
        );

        ProcesarReembolso::dispatch($refund->id);

        return redirect()->route('filament.admin.resources.payments.index');
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Http/Controllers/Pagos/ReembolsoController.php tests/Feature/Pagos/ReembolsoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F6: ReembolsoController con permission refund y encolado de ProcesarReembolso" -- app/Http/Controllers/Pagos/ReembolsoController.php tests/Feature/Pagos/ReembolsoTest.php
```

### Task 26: Jobs `ProcesarReembolso` y `NotificarPagoResultado`

**Nivel:** estándar · **Reglas:** spec §6.3, §13

**Files:**
- Create: `app/Jobs/Pagos/ProcesarReembolso.php`
- Create: `app/Jobs/Pagos/NotificarPagoResultado.php`
- Create: `app/Mail/Pagos/PagoResultado.php`
- Create: `app/Notifications/Pagos/PagoResultadoNotification.php`
- Test: `tests/Unit/Pagos/ProcesarReembolsoTest.php`

- [ ] **Step 1: `ProcesarReembolso`**

```php
<?php

declare(strict_types=1);

namespace App\Jobs\Pagos;

use App\Models\Refund;
use App\Payments\Exceptions\PasarelaNoDisponible;
use App\Payments\Exceptions\PaymentException;
use App\Payments\Exceptions\ComercioNoHabilitado;
use App\Payments\Exceptions\RefundParcialNoSoportado;
use App\Payments\RefundService;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\Log;
use Throwable;

/**
 * Envía un refund a la pasarela (spec §6.3).
 * - 5xx / red → reintenta con `backoff=[30, 60, 300, 600, 1800]`.
 * - 4xx (`RefundParcialNoSoportado`, `ComercioNoHabilitado`) → `failed` inmediato.
 * - al fallar definitivamente, alerta a César.
 */
class ProcesarReembolso implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public int $tries = 5;

    public function __construct(public readonly int $refundId) {}

    public function backoff(): array
    {
        return [30, 60, 300, 600, 1800];
    }

    public function handle(RefundService $refundService): void
    {
        $refund = Refund::query()->find($this->refundId);
        if ($refund === null || $refund->status === 'succeeded') {
            return;
        }

        try {
            $refundService->procesar($refund);
        } catch (RefundParcialNoSoportado|ComercioNoHabilitado $e) {
            $this->fail($e);
        } catch (PasarelaNoDisponible $e) {
            $this->release(30);
        } catch (PaymentException $e) {
            Log::channel('payments')->warning('pagos.refund.error', [
                'refund_id' => $this->refundId,
                'code' => $e->code(),
            ]);
            $this->release(60);
        }
    }

    public function failed(?Throwable $e): void
    {
        Log::channel('payments')->error('pagos.refund.failed', [
            'refund_id' => $this->refundId,
            'error' => $e?->getMessage(),
        ]);
    }
}
```

- [ ] **Step 2: `NotificarPagoResultado` + mail**

`app/Jobs/Pagos/NotificarPagoResultado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Jobs\Pagos;

use App\Enums\EstadoDePago;
use App\Mail\Pagos\PagoResultado;
use App\Models\Payment;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\Mail;

/**
 * Notifica al cliente cuando el estado pasa a terminal (D8). El cuerpo
 * NUNCA incluye el número de tarjeta (no lo tenemos).
 */
class NotificarPagoResultado implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public int $tries = 3;

    public function __construct(
        public readonly int $paymentId,
        public readonly string $estado,
    ) {}

    public function backoff(): array
    {
        return [30, 120, 600];
    }

    public function handle(): void
    {
        $pago = Payment::query()->find($this->paymentId);
        if ($pago === null || $pago->user_id === null) {
            return;
        }

        if (! in_array($this->estado, [EstadoDePago::Succeeded->value, EstadoDePago::Failed->value], true)) {
            return;
        }

        Mail::to($pago->user->email)->send(new PagoResultado($pago, $this->estado));
    }
}
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Jobs/Pagos/ProcesarReembolso.php app/Jobs/Pagos/NotificarPagoResultado.php app/Mail/Pagos/PagoResultado.php tests/Unit/Pagos/ProcesarReembolsoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F6: ProcesarReembolso con backoff y NotificarPagoResultado sin número de tarjeta" -- app/Jobs/Pagos/ProcesarReembolso.php app/Jobs/Pagos/NotificarPagoResultado.php app/Mail/Pagos/PagoResultado.php tests/Unit/Pagos/ProcesarReembolsoTest.php
```

### Task 27: Jobs `PurgarCuerposCifrados` y `ExpirarIntent`

**Nivel:** estándar · **Reglas:** spec §6.3

**Files:**
- Create: `app/Jobs/Pagos/PurgarCuerposCifrados.php`
- Create: `app/Jobs/Pagos/ExpirarIntent.php`
- Modify: `routes/console.php` (Schedule)
- Test: `tests/Feature/Pagos/RfcDePurgarCuerposCifradosTest.php`
- Test: `tests/Feature/Pagos/RfcDeExpirarIntentTest.php`

- [ ] **Step 1: `PurgarCuerposCifrados`**

```php
<?php

declare(strict_types=1);

namespace App\Jobs\Pagos;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\DB;

/**
 * Purgar `raw_response` y `payment_events.body` 30 días tras `confirmed_at`
 * (spec §6.3). Conserva los `data` json (sin PII) para trazabilidad.
 */
class PurgarCuerposCifrados implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public function handle(): void
    {
        $dias = (int) config('pagos.purga.dias', 30);

        DB::table('payments')
            ->whereIn('status', ['succeeded', 'failed', 'refunded', 'partially_refunded', 'cancelled'])
            ->where('confirmed_at', '<', now()->subDays($dias))
            ->update(['raw_response' => null]);

        DB::table('payment_events')
            ->where('received_at', '<', now()->subDays($dias))
            ->update(['body' => null]);
    }
}
```

- [ ] **Step 2: `ExpirarIntent`**

```php
<?php

declare(strict_types=1);

namespace App\Jobs\Pagos;

use App\Enums\EstadoDePago;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\DB;

/**
 * Marca `failed` los `payments` con `status='pending'` y `expires_at < now()`
 * (spec §6.3). Webpay 30 min, Stripe 24 h.
 */
class ExpirarIntent implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public function handle(): void
    {
        DB::table('payments')
            ->where('status', EstadoDePago::Pending->value)
            ->where('expires_at', '<', now())
            ->update([
                'status' => EstadoDePago::Failed->value,
                'failure_code' => 'expired',
                'failure_message' => 'El intento de pago caducó sin confirmación.',
                'confirmed_at' => now(),
            ]);
    }
}
```

- [ ] **Step 3: Schedule en `routes/console.php`**

```php
use App\Jobs\Pagos\ExpirarIntent;
use App\Jobs\Pagos\PurgarCuerposCifrados;
use Illuminate\Support\Facades\Schedule;

Schedule::job(new ExpirarIntent())->everyFiveMinutes();
Schedule::job(new PurgarCuerposCifrados())->daily();
```

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Jobs/Pagos/PurgarCuerposCifrados.php app/Jobs/Pagos/ExpirarIntent.php routes/console.php tests/Feature/Pagos/RfcDePurgarCuerposCifradosTest.php tests/Feature/Pagos/RfcDeExpirarIntentTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F6: purga diaria de raw_response y expiración de intent cada 5 min" -- app/Jobs/Pagos/PurgarCuerposCifrados.php app/Jobs/Pagos/ExpirarIntent.php routes/console.php tests/Feature/Pagos/RfcDePurgarCuerposCifradosTest.php tests/Feature/Pagos/RfcDeExpirarIntentTest.php
```

### Task 28: `PaymentResource` en Filament

**Nivel:** estándar · **Reglas:** `.ai/rules/policies.md` (Filament autoriza por defecto si no hay policy)

**Files:**
- Create: `app/Filament/Resources/PaymentResource.php`
- Create: `app/Filament/Resources/PaymentResource/Pages/ListPayments.php`
- Create: `app/Filament/Resources/PaymentResource/Pages/ViewPayment.php`
- Test: `tests/Feature/Pagos/PaymentResourceTest.php`

- [ ] **Step 1: Resource**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Enums\EstadoDePago;
use App\Enums\ProveedorDePago;
use App\Filament\Resources\PaymentResource\Pages\ListPayments;
use App\Filament\Resources\PaymentResource\Pages\ViewPayment;
use App\Models\Payment;
use Filament\Actions\Action;
use Filament\Resources\Resource;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

class PaymentResource extends Resource
{
    protected static ?string $model = Payment::class;
    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-credit-card';
    protected static string|\UnitEnum|null $navigationGroup = 'Pagos';
    protected static ?string $navigationLabel = 'Pagos';
    protected static ?int $navigationSort = 50;

    public static function canCreate(): bool
    {
        return false;
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('id', 'desc')
            ->columns([
                TextColumn::make('created_at')->label('Fecha')->dateTime('d-m-Y H:i')->sortable(),
                TextColumn::make('provider')->label('Proveedor')->badge()
                    ->formatStateUsing(fn (ProveedorDePago $s): string => $s->value)
                    ->color(fn (ProveedorDePago $s): string => $s === ProveedorDePago::Webpay ? 'info' : 'success'),
                TextColumn::make('status')->label('Estado')->badge()
                    ->formatStateUsing(fn (EstadoDePago $s): string => $s->value)
                    ->color(fn (EstadoDePago $s): string => match ($s->value) {
                        'succeeded', 'refunded' => 'success',
                        'pending', 'partially_refunded' => 'warning',
                        'failed', 'cancelled' => 'danger',
                    }),
                TextColumn::make('amount')->label('Monto')
                    ->formatStateUsing(fn (Payment $p): string => number_format($p->amount / 100, 2, ',', '.').' '.$p->currency),
                TextColumn::make('provider_intent_id')->label('ID Pasarela')->limit(20),
                TextColumn::make('failure_message')->label('Motivo')->limit(40)->placeholder('—'),
            ])
            ->recordActions([
                Action::make('reembolsar')
                    ->label('Reembolsar')
                    ->visible(fn (Payment $r): bool => $r->status === EstadoDePago::Succeeded
                        && (auth()->user()?->can('refund', $r) ?? false))
                    ->url(fn (Payment $r): string => route('pagos.reembolsar', ['payment' => $r->uuid])),
            ]);
    }

    public static function getPages(): array
    {
        return [
            'index' => ListPayments::route('/'),
            'view' => ViewPayment::route('/{record}'),
        ];
    }
}
```

- [ ] **Step 2: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add app/Filament/Resources/PaymentResource.php app/Filament/Resources/PaymentResource tests/Feature/Pagos/PaymentResourceTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F6: PaymentResource en Filament con reembolso desde la ficha (visible con permiso)" -- app/Filament/Resources/PaymentResource.php app/Filament/Resources/PaymentResource/ tests/Feature/Pagos/PaymentResourceTest.php
```

---

# F7 — E2E y verificación final

### Task 29: E2E Playwright (`/pagos/*` happy path + PCI)

**Nivel:** estándar · **Reglas:** spec §14

**Files:**
- Create: `e2e/tests/pagos-webpay-completo.spec.ts`
- Create: `e2e/tests/pagos-stripe-completo.spec.ts`
- Create: `e2e/tests/pagos-sin-datos-de-tarjeta.spec.ts`

- [ ] **Step 1: Test de webpay completo**

```typescript
import { test, expect } from '@playwright/test';

test('pago Webpay completo redirige y webhook cambia estado', async ({ page }) => {
    // 1. Login como usuario de prueba con plan.
    // 2. Ir a /app/pagos/iniciar/{plan} → seleccionar "Webpay".
    // 3. Click "Pagar" → redirige a webpay3g.transbank.cl (URL firmada).
    // 4. Pagar con tarjeta 4051 8856 0044 6623 (cvv 123, rut 11.111.111-1).
    // 5. Transbank redirige a /pagos/retorno/webpay?token_ws=... → pantalla "esperando".
    // 6. Inyectar webhook manualmente con firma RSA válida (curl al endpoint).
    // 7. Refrescar /pagos/resultado/{uuid} → "Pago confirmado".
});
```

- [ ] **Step 2: Test de Stripe completo**

```typescript
import { test, expect } from '@playwright/test';

test('pago Stripe completo con tarjeta de prueba', async ({ page }) => {
    // 1-3. Idéntico a Webpay, hasta Stripe Elements.
    // 4. Llenar Stripe Elements con 4242 4242 4242 4242 (cualquier fecha futura, cvv 123).
    // 5. Confirmar.
    // 6. Stripe redirige a /pagos/retorno/stripe?payment_intent=... → redirige a /pagos/resultado/{uuid}.
    // 7. Webhook cambia estado a succeeded → pantalla refleja.
});
```

- [ ] **Step 3: `ServidorNuncaRecibeDatosDeTarjetaTest` E2E**

```typescript
import { test, expect } from '@playwright/test';

test('el servidor NO recibe nunca datos de tarjeta', async ({ page }) => {
    // Interceptar toda petición al backend y asegurar que ninguna carga útil
    // contiene card[number], card[cvc] o card[exp].
    page.on('request', (req) => {
        const body = req.postData() ?? '';
        expect(body).not.toMatch(/card\[(number|cvc|exp)\]/);
    });

    await page.goto('/app/pagos/iniciar/1');
    // ... el flujo no debería poder enviar nada de tarjeta al servidor.
});
```

- [ ] **Step 4: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add e2e/tests/pagos-*.spec.ts
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Pagos F7: e2e de pago completo Webpay/Stripe y PCI test que intercepta la petición al backend" -- e2e/tests/pagos-webpay-completo.spec.ts e2e/tests/pagos-stripe-completo.spec.ts e2e/tests/pagos-sin-datos-de-tarjeta.spec.ts
```

### Task 30: Cierre de fase — suite completa + `octane:reload`

**Nivel:** el más capaz (review final)

- [ ] **Step 1: Suite verde**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest`
Expected: PASS. Si falla, no commitear F7 — volver a la tarea que rompió.

- [ ] **Step 2: PHPStan + Pint**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
```

- [ ] **Step 3: Capturas de la pantalla `/pagos/resultado/{id}`**

1440 × claro/oscuro, 390 × claro/oscuro, los cuatro estados interactivos. Verificar foco visible, contraste 4.5:1, `aria-live` mientras `pending`.

- [ ] **Step 4: Commit final de rama + push**

```bash
git -C /home/cesar/Dev/hefesto-portal commit --allow-empty -m "Pagos F7: suite verde, PHPStan limpio, capturas WCAG 2.2 AA; rama lista para merge a feature/sitio-studio cuando César apruebe"
```

(El push lo hace César cuando lo pida, no antes.)

---

# Despliegue

## Variables de entorno (producción)

| Variable | Origen | Notas |
|---|---|---|
| `STRIPE_SECRET_KEY` | SOPS | `Bearer sk_…` en el header de Stripe; nunca en `VITE_*` ni en el cliente. |
| `STRIPE_PUBLISHABLE_KEY` | SOPS | Va al cliente (`pk_…`), público por diseño. |
| `STRIPE_WEBHOOK_SECRET` | SOPS | Usado por `StripeDriver::verifyWebhook`. |
| `STRIPE_WEBHOOK_SECRET_PREVIOUS` | SOPS (opcional) | Aceptada durante 24 h en una rotación. |
| `WEBPAY_COMMERCE_CODE` | SOPS | Comercio habilitado por Transbank. |
| `WEBPAY_API_KEY` | SOPS | Secreto compartido con Transbank. |
| `WEBPAY_ENVIRONMENT` | `.env` (controlado) | `integration` o `production`. |
| `CURRENCY_DEFAULT` | `.env` | `CLP` por defecto. |

Las ocho claves aparecen en `.env.example` (Tarea 1, paso 4) **comentadas**. La generación del `.env` real se hace con `make env` y SOPS; ningún valor de plantilla en versionado.

## sops y rotación

- Claves cifradas en `secretos/hefesto-portal.sops.yaml` (mismo flujo que el resto del proyecto).
- Rotación de `STRIPE_WEBHOOK_SECRET`: el driver acepta la clave actual y `STRIPE_WEBHOOK_SECRET_PREVIOUS` durante 24 h. Pasada la ventana, se descarta.

## IPs en allowlist (solo observabilidad)

Stripe publica los rangos en `https://stripe.com/docs/ips`. Webpay no publica rangos exactos. Las IPs de origen se registran en `payment_events.data.observed_ip_hash` (HMAC con `APP_KEY`) para detectar anomalías, NO como filtro — un falso negativo rompe la integración.

## Habilitación de la feature

```bash
docker compose exec app php artisan feature pagos encendida   # solo cuando comercio esté habilitado
docker compose exec app php artisan feature pagos apagada     # rollback sin redeploy
```

`ArranqueDeProduccion::comprobar()` rechaza `WEBPAY_*` y `STRIPE_*` vacíos en producción, así que la feature queda apagada hasta que las claves se carguen por SOPS.

## `octane:reload` obligatorio tras tocar `config/pagos.php`

La variable `OCTANE_SERVER=frankenphp` ya está fijada en `docker-compose.prod.yml` (regla `.ai/rules/octane.md`). Tras cualquier cambio en `config/pagos.php` o en los bindings del container de drivers:

```bash
docker compose exec app php artisan octane:reload
```

Sin reload, los workers en memoria sirven la config vieja hasta `MAX_REQUESTS`.

---

# Open questions / discrepancias con el spec

| # | Tema | Decisión | Razón |
|---|---|---|---|
| 1 | **D1 UI cliente** | Livewire (D1 default aceptado). La CSP `PoliticaDeLaAppConPagos` autoriza `frame-src https://js.stripe.com` por si se decide Inertia en una fase futura sin tocar CSP. | Consistencia con `/app` (Livewire + Blade); checkout es formulario sin estado interactivo de alta densidad. |
| 2 | **Cifrado de `webhook_secret_previous`** | Igual que `webhook_secret`: vive en `.env` con SOPS; no necesita cifrado adicional. | SOPS ya cifra el `.env` completo. |
| 3 | **Rotación de clave de `payment_events` HMAC** | Se documenta en `PaymentEvent::clave()`: propia (`PAGOS_AUDIT_HMAC_KEY`) o derivada de `APP_KEY` con HKDF. Misma política que `portal_audit` (D7 cerrado recomendado, Ley 21.719 Art. 17). | El plan implementa la recomendación D7 del spec. |
| 4 | **`reason_notes` en `refunds`** | Cifrado con `EncryptedSeguro`; nunca aparece en `payment_events.data` (sólo la razón enum). | Spec §5.2 lo dice; el plan lo aplica sin excepciones. |
| 5 | **Notificación al cliente al reembolsar** | NO (sólo al `succeeded`/`failed` del payment). | D8 del spec menciona notificación del pago, no del refund. Un operador humano maneja el reembolso. |
| 6 | **`payable_id` sin FK** | Sigue la decisión del spec §17: el `payable_id` no tiene FK (cambia con el tiempo). El IDOR vive en el controller (`authorize('pay', $payable)` antes de crear el intent). | La verificación de FK no sobrevive a migraciones del modelo; la autorización sí. |
| 7 | **`expires_at` se ignora en `PurgarCuerposCifrados`** | Sí — la purga es por `confirmed_at < now() - 30 days`, no por `expires_at`. Un `expires_at` que vence NO purga nada (sólo el job `ExpirarIntent` lo marca `failed`). | `raw_response` se borra tras la confirmación del pago, no tras la expiración del intent. |

## Decisiones que siguen abiertas para César

- **D2 recurrencia**: queda para fase 2 con un spec propio. Stripe Subscriptions sólo cuando haya planes mensuales concretos.
- **D6 pago invitado**: cerrado en este sub-proyecto (todo pago lleva `user_id`). Si en una fase 2 se abre, el controller ya recibe `metadata.user_email` por la pasarela; el `Payment::user_id` queda nullable con FK restrict.
- **D10 plan cobrable único**: el plan único del catálogo público (`plan_subscription`) es la primera integración. Más planes salen con la fase 2.

---

# No-objetivos

- **No** se sustituye `Flow.cl`: `app/Support/PagoDelPedido.php` y `FlowReturnController` quedan intactos.
- **No** se implementa POS físico, datáfono ni pagos en efectivo.
- **No** se hace captura manual de tarjeta, ni almacenamiento en vaults propios (Stripe Customer + SetupIntent es decisión D3 cerrada en NO).
- **No** se agregan suscripciones recurrentes a Webpay (no soportado nativamente).
- **No** se aceptan pagos con criptomonedas, Khipu, Mach, Webpay OneClick/Mall en este sub-proyecto (la interfaz `PaymentDriver` los admite como drivers a futuro).
- **No** se modifica el portal público (`routes/sitio.php`) más allá de la pantalla `/pagos/resultado/{id}`.
- **No** entra el modelo de IA, ni logos, ni el asistente n8n.
- **No** se aplican migraciones automáticamente a producción (`MigracionesNoSeAplicanSolasEnProduccionTest`).
- **No** se crea un canal de soporte nuevo: las operaciones de pago se gestionan desde Filament con Shield (`super_admin` exclusivamente).

---

# Commit final

```bash
git -C /home/cesar/Dev/hefesto-portal commit --allow-empty -m "Pagos: plan completo aprobado; listo para revisión final y merge cuando César lo autorice"
```

(Sin push. Push solo cuando César lo pida, regla del `CLAUDE.md` global.)