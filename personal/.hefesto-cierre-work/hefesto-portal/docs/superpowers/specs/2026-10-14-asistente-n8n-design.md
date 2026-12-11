# Asistente con n8n (sub-proyecto 4 del reemplazo de hefesto-studio.cl): diseño

- **Fecha:** 2026-10-14
- **Rama:** `feature/asistente-n8n` (nueva, no basada en `feature/sitio-studio`).
- **Estado:** borrador para aprobación de César. No hay plan todavía.
- **Origen:** decisión de César del 2026-10-09 documentada en `HEFESTO-ESTADO-Y-PENDIENTES-2026-10-09.md`
  y en `hefesto-integraciones.md`. La integración con n8n ya tiene un camino
  firmado por HMAC (portal→n8n, comandos internos, `N8N_INTERNAL_URL` +
  `N8N_INTERNAL_HMAC_SECRET`); este spec cubre el camino **inverso**, con Bearer:
  el portal consulta al n8n de RAG público para responder preguntas sobre
  Hefesto. Es un sub-proyecto aparte del asistente local ya existente
  (`App\Asistente\*`, `ConsultaFaqController`, Anthropic con anonimizador
  interno, `asistente-ia` en `config/features.php`).

Reglas leídas para este spec (y que el plan tendrá que citar por tarea): `CLAUDE.md`,
`.ai/rules/{cabeceras-y-csp,frontend-y-assets,middleware-del-panel,proxies-y-limites-por-ip,octane,tests,configuracion,sitio-publico,policies}.md`,
skills `blade-livewire-design`, `auditoria-seguridad`, `docs/FRONTEND-INERTIA-REACT.md` (referencia).
Patrones existentes tomados como modelo: `app/Services/N8n/N8nClient` (cliente HTTP saliente con
configuración anti-SSRF, `config/n8n.php`), `App\Asistente\CupoDeLaSesion` (cupo por sesión,
`throttle:` por IP), `app/Http/Controllers/Asistente/ConsultaFaqController` (controlador
JSON o Blade, sin JavaScript, escapa la salida), `FeatureActiva` middleware (`feature:asistente-ia`),
`config/features.php` (Pennant con la feature declarada apagada), `routes/web.php` (grupo
`web` con sesión, CSRF, cabeceras, nonce, throttles por defecto).

---

## 1. Problema y contexto

### 1.1 Lo que hay hoy (2026-10-14, leído en el repo)

- **Asistente local con Claude** (`App\Asistente\*`, `ConsultaFaqController`,
  `PaginaDelAsistenteController`, `config/asistente/faq.yml`, `config/asistente.php`):
  responde preguntas de prospectos desde un **corpus curado en YAML** (preguntas escritas a
  mano por César). Usa la API de Anthropic directamente, con un anonimizador interno
  separado y un CostGuard con topes mensuales.
- **Webhooks internos hacia n8n** (`config/n8n.php`, `app/Services/N8n/N8nClient`,
  `Signer`): comandos firmados con HMAC que el portal **envía** a n8n para
  automatizaciones internas (registro, cambio de plan, marca, cobros de Estudio).
  El cliente es saliente y la URL vive en `N8N_INTERNAL_URL` (red Docker).
- **`N8N_CHAT_URL` y `N8N_CHAT_TOKEN`**: documentados en
  `~/Dev/hefesto-integraciones.md` (2026-09) como la pareja que se usará para el
  RAG público, pero **no están leídos por el portal todavía** (no aparecen en
  `config/n8n.php` ni en `.env.example`). La colección en n8n se llama
  `hefesto-public`.
- **Feature `asistente-ia`**: declarada en `config/features.php` y apagada por
  defecto. Se enciende con `php artisan feature asistente-ia encendida`. Hoy
  apaga el asistente local; **este spec hace que también apague el chat nuevo**
  (un solo interruptor para los dos caminos del asistente).

### 1.2 Qué hace falta y por qué

Céser quiere responder las preguntas de los prospectos sobre Hefesto **contra
documentos públicos** que él mismo selecciona y mantiene en n8n, sin meter
material de KraftDo ni datos privados en una colección pública. La pantalla
`/asistente` ya existe (Blade) y muestra el flujo con Claude; este sub-proyecto
le agrega un **camino paralelo** al mismo interruptor:

```
                                  feature Pennant
                                  `asistente-ia` (apagada → 404)
                                          │
                ┌─────────────────────────┴─────────────────────────┐
                │                                                   │
       Asistente local (existente)                      Chat con n8n (este spec)
       App\Asistente\* · Anthropic                       ConsultaChatN8nController
       Corpus curado en YAML                            RAG público en n8n
       Anonimizador interno                             Sin datos de otro usuario
```

El chat con n8n **no reemplaza** al asistente local: lo complementa. El local
atiende preguntas estables (planes, qué es Hefesto, cómo se contrata) sobre un
corpus fijo que César controla línea por línea; el de n8n atiende preguntas
sobre documentos que cambian (precios vivos, integraciones activas, casos
recientes) que viven como archivos autorizados en una colección de n8n. Las dos
rutas viven detrás de la misma feature para que apagar el asistente en
producción apague los dos sin tener que recordar dos interruptores.

### 1.3 Qué pasa si no se hace

`/asistente` sigue funcionando con el corpus YAML local, pero queda desfasado
respecto de cualquier cambio de precio, integración, mensaje o caso que César
agregue a los documentos públicos: el visitante que pregunta algo nuevo recibe
«no lo encuentro» o la respuesta vieja. La promesa de la landing («te
respondemos al tiro») deja de cumplirse en cuanto cambia la realidad.

---

## 2. Objetivos y no-objetivos

### 2.1 Objetivos (criterios verificables)

1. `POST /asistente/chat` con `{question, locale}` en el cuerpo responde JSON
   `{answer, sources:[{title, url}]}` cuando la feature `asistente-ia` está
   encendida y `N8N_CHAT_URL` configurada.
2. La pregunta es la única entrada del usuario; **no se envía PII, no se
   envía la URL de la página, no se envía el correo ni la sesión**. El
   payload es exactamente `{question: string, locale: 'es'|'en', collection: 'hefesto-public'}`.
3. `N8N_CHAT_TOKEN` va **solo** en la cabecera `Authorization: Bearer …` que el
   cliente HTTP del portal añade. Nunca aparece en logs, respuestas al
   cliente, ni HTML renderizado.
4. La URL de n8n a la que conecta el portal sale de `N8N_CHAT_URL` (config del
   servidor) y **nunca** de un dato del request (anti-SSRF, igual que
   `N8nClient` ya hace con `N8N_INTERNAL_URL`).
5. La respuesta del chat se sirve en pantalla con `aria-live="polite"`, foco
   visible, contraste 4.5:1 en claro y oscuro, y `prefers-reduced-motion`
   respetado.
6. Rate limit por IP vía `throttle:n8n-chat` (configurado en
   `AppServiceProvider::definirLimitadoresDelPortal`); tope por defecto
   prudente que se ajusta en `config/n8n.php`.
7. Si la feature Pennant está apagada, la ruta devuelve **404** (no 403: no se
   confirma que existe).
8. Si `N8N_CHAT_URL` está vacía, la ruta responde **503** con un mensaje
   genérico «intenta más tarde», **nunca** un 500 con stack trace ni un
   mensaje que mencione la variable.
9. Si n8n devuelve respuesta malformada o timeout, el portal responde
   **502** con el mismo mensaje genérico; el detalle va al log con el
   `request_id` que el middleware `AsignarIdDePeticion` ya reparte.

### 2.2 No-objetivos (de este sub-proyecto)

- **No** se hace streaming (SSE, WebSocket). El usuario lo descartó: la CSP
  del sitio es `'self'` + nonce, e implementar SSE exigiría `'unsafe-inline'`
  en `connect-src` o un workaround con `EventSource` que se rompería con el
  nonce por mensaje. Polling cliente cada 4 s, máx 30 s. (Justificación en §11.)
- **No** se agregan dependencias. La llamada HTTP saliente usa
  `Illuminate\Support\Facades\Http`, ya en el framework. No se propone
  `webhook-client/mateusjunges/laravel-webhook-client` (es para recibir
  webhooks firmados por terceros, no para este caso).
- **No** se reescribe el asistente local. El
  `App\Asistente\*` sigue funcionando igual; este spec **no toca** sus
  archivos.
- **No** se hace Turnstile en el chat. El chat no envía datos a un sistema
  externo persistente y el rate limit por IP cubre el abuso. La regla global
  «sin CAPTCHA visual sin alternativa accesible» no aplica porque no hay
  CAPTCHA.
- **No** se introduce un CAPTCHA, ni un fingerprint, ni un honeypot en el
  chat. El límite por IP y el cupo por sesión bastan (decisión D3).
- **No** se guarda el contenido de los mensajes en base de datos. Ni la
  pregunta ni la respuesta se persisten. La trazabilidad que pide la
  Ley 21.719 se cubre con el `request_id` y el log del portal — no con
  almacenamiento del contenido.
- **No** se cambian los `routes/asistente.php` si no existen (la búsqueda
  reveló que no hay archivo de rutas dedicado al asistente todavía; este
  spec agrega las rutas al grupo `web` existente en `routes/web.php`).
- **No** se mueve la pantalla `/asistente` a Inertia. La página Blade
  existente con el asistente local queda como está; el chat es un bloque
  nuevo dentro del mismo Blade.

---

## 3. Arquitectura y componentes

### 3.1 Diagrama

```
Visitante                    Portal (Hefesto)                              n8n
   │                              │                                       │
   │ GET  /asistente              │                                       │
   ├─────────────────────────────▶│  (Blade, sirve la página con         │
   │                              │   el formulario del asistente local  │
   │                              │   Y el bloque nuevo del chat)        │
   │◀─────────────────────────────┤                                       │
   │                              │                                       │
   │ POST /asistente/chat         │                                       │
   │ {question, locale}           │                                       │
   ├─────────────────────────────▶│                                       │
   │                              │  ConsultaChatN8nController             │
   │                              │   1. FeatureActiva('asistente-ia')   │
   │                              │   2. lee config('n8n.chat.url')      │
   │                              │   3. Http::withToken(token)         │
   │                              │      ->timeout(20)                   │
   │                              │      ->post(url, body)               │
   │                              │                                       │
   │                              ├──────────────────────────────────────▶│
   │                              │   Bearer $N8N_CHAT_TOKEN              │
   │                              │   {question, locale, collection}     │
   │                              │                                       │
   │                              │◀──────────────────────────────────────┤
   │                              │   {answer, sources:[{title,url}]}    │
   │                              │   (≤ 12.000 chars, ≤ 20 s)           │
   │                              │                                       │
   │◀─────────────────────────────┤  JSON {answer, sources}               │
   │ (el JS hace polling cada 4 s │                                       │
   │  con AbortController)        │                                       │
```

### 3.2 Capas

| Capa | Clase / ruta | Responsabilidad |
|---|---|---|
| Ruta | `POST /asistente/chat` en `routes/web.php`, grupo `web` (ya lleva sesión, CSRF, cabeceras, nonce) | Único punto de entrada público |
| Middleware adicionales | `throttle:n8n-chat`, `feature:asistente-ia` | Tope por IP + interruptor Pennant |
| Controlador | `App\Http\Controllers\Asistente\ConsultaChatN8nController` | Valida request, llama al servicio, mapea respuesta, decide código HTTP |
| Servicio | `App\Services\N8n\ChatN8nClient` | Anti-SSRF, timeouts, cabeceras, mapeo de respuesta cruda a estructura de salida, log de errores |
| Configuración | `config/n8n.php` → nueva sección `chat` (URL, token, timeout, tope, max_response_bytes) | Una sola fuente de verdad; sops → entorno |
| Feature flag | `config/features.php` → `asistente-ia` | Apaga el chat **y** el asistente local al mismo tiempo |
| Vista | `resources/views/sitio/asistente.blade.php` (existente) + componente nuevo `<x-asistente.chat>` | Muestra el chat con WCAG 2.2 AA |

El controlador **no** habla con `Http::` directamente: delega en
`ChatN8nClient`, igual que el asistente local delega en `HttpClaudeClient`.
Razón: la anti-SSRF, la gestión de token, la validación de respuesta y los
timeouts son los mismos patrones que el `N8nClient` HMAC ya tiene. Reusar la
convención reduce el riesgo de divergencia entre los dos clientes HTTP
salientes del portal.

### 3.3 Flujo de un request

1. El visitante envía la pregunta desde el bloque de chat de `/asistente`
   (formulario HTML o `fetch` JS, indistinto: el servidor responde JSON o
   HTML según `Accept`, igual que `ConsultaFaqController` ya hace).
2. La ruta `web,throttle:n8n-chat,feature:asistente-ia` ejecuta el
   controlador. El throttle mira `request->ip()` (que `TrustProxies` en
   `AppServiceProvider::boot()` resuelve correctamente — no
   `trustProxies(at: '*')`).
3. El controlador llama a `ChatN8nClient::preguntar($texto, $locale)`.
4. `ChatN8nClient` valida:
   - `config('n8n.chat.url')` no está vacía y tiene esquema `http` o `https`
     (anti-SSRF, igual que `N8nClient`).
   - El cuerpo de la pregunta no excede 1.000 caracteres (defensa contra
     abuso: tope cliente es 500, pero el servidor vuelve a medir).
   - El locale es `es` o `en` (lista blanca; cualquier otro se rechaza).
5. `ChatN8nClient` arma la URL como `rtrim($base, '/').'/'.ltrim($ruta, '/')`
   con `ruta = 'webhook/chat'` (fijo, no configurable para que un atacante no
   pueda mover el destino). `Http::withToken($token)->timeout(20)->connectTimeout(5)->post(...)`.
6. Si n8n responde 2xx con JSON que pasa la validación (`answer` string ≤
   12.000, `sources` array con `{title, url}` donde `url` empieza con
   `https://` y `title` ≤ 200 chars), el servicio devuelve la estructura
   al controlador.
7. Si la respuesta no pasa, el servicio loguea con el `request_id` y lanza
   `RespuestaN8nInvalida` (excepción propia). El controlador la traduce a
   **502** con el mensaje genérico.
8. Si el timeout o la red cae, el servicio deja que `Http` lance
   `ConnectionException`; el controlador la traduce a **502** con el
   mismo mensaje genérico. No se reintenta en línea: el cliente JS hace
   su propio polling.

### 3.4 Lo que el cliente JS hace

El bloque nuevo `<x-asistente.chat>` en `/asistente` (Blade) carga un guion
pequeño, declarado como input propio en `vite.config.js` (regla
`sitio-publico.md`: los únicos dos entries del sitio son `sitio-tema.js` y
`sitio.js`; este guion NO se suma a esos, vive en un bundle propio
`asistente-chat.js` registrado en `vite.config.js` con la convención de
`frontend-y-assets.md`).

- Sin JavaScript: el formulario envía POST normal y la página se re-pinta
  con la respuesta del servidor (mismo patrón que
  `ConsultaFaqController` ya usa).
- Con JavaScript: el `fetch` hace POST a `/asistente/chat` con
  `Accept: application/json`. Polling cliente cada 4 s hasta 30 s, con
  `AbortController` para cancelar. (Justificación del polling en §11.)
- La región de respuesta lleva `aria-live="polite"` y `role="status"`; se
  anuncia con `sr-only` texto «Respuesta del asistente: …».
- El botón de envío se deshabilita mientras hay un POST en vuelo y se
  rehabilita con `aria-disabled` (no `disabled` duro, para que el lector
  de pantalla siga viendo el control).

---

## 4. Modelo de datos

**No se agregan tablas.** Ni la pregunta ni la respuesta se guardan en
base de datos. La trazabilidad operativa se cubre con:

| Qué | Dónde | Quién lo escribe |
|---|---|---|
| `request_id` | Cabecera `X-Request-Id` de la respuesta, log estructurado | `AsignarIdDePeticion` (ya existe, `routes/web.php` grupo `web`) |
| Resultado de la llamada a n8n (status, ms, primer byte, hash del cuerpo) | Log estructurado, nivel `info` éxito / `warning` error | `ChatN8nClient` |
| Tope de rate limit | Redis, ventana móvil | `throttle:n8n-chat` |
| Evento de Pennant | Tabla `features` (fila global por nombre) | `php artisan feature asistente-ia …` |

**Justificación de no persistir:**

- **Ley 21.719 (datos personales).** La pregunta de un prospecto sobre
  «cuánto cuesta» no es dato personal, pero el texto libre puede contener
  nombre, correo o RUT sin que el visitante se dé cuenta. Persistirlo
  ampliaría la base de licitud sin necesidad.
- **El chat no es mensajería.** No hay estado entre el visitante y el
  asistente: cada pregunta es independiente. El corpus de n8n es la
  memoria.
- **El cache es una mala idea acá.** Cada pregunta es distinta; cachear
  respuestas anonimiza de forma falsa (preguntas casi iguales ≠ misma
  respuesta: depende del contexto que n8n arme).
- **El asistente local tampoco persiste** (`config/asistente/faq.yml` es
  curado a mano, no se llena de preguntas). El chat sigue la misma
  política.

Si más adelante hace falta recordar conversaciones (con consentimiento
explícito y base de licitud propia), es un cambio aparte que **no** entra
en este spec.

---

## 5. Interfaces

### 5.1 Rutas nuevas (en `routes/web.php`)

```php
// Asistente con n8n (RAG público). Apagado por la feature `asistente-ia`
// (config/features.php); apagado también si N8N_CHAT_URL está vacía (503).
Route::middleware(['throttle:n8n-chat', 'feature:asistente-ia'])
    ->post('/asistente/chat', ConsultaChatN8nController::class)
    ->name('asistente.chat');
```

Notas:
- `web` va por estar en `routes/web.php` (el archivo ya está cargado
  dentro del grupo `web` por `bootstrap/app.php`).
- El nombre `asistente.chat` se usa desde el formulario y desde el JS
  con `route('asistente.chat')` (no `url()` a secas: sitio-publico.md
  exige direcciones relativas para no depender del host).
- La página existente `/asistente` no se mueve: sigue siendo
  `PaginaDelAsistenteController` y carga el bloque nuevo por un include
  Blade (`@include('sitio._asistente-chat', …)`) o un componente
  `<x-asistente.chat>` registrado en `resources/views/components/asistente/`.

### 5.2 Controlador

`App\Http\Controllers\Asistente\ConsultaChatN8nController` (nuevo):

```php
final class ConsultaChatN8nController extends Controller
{
    public function __invoke(
        ConsultaChatN8nRequest $request,
        ChatN8nClient $cliente,
    ): JsonResponse {
        try {
            $salida = $cliente->preguntar(
                pregunta: $request->string('question')->trim()->toString(),
                locale: $request->string('locale')->trim()->toString(),
            );
        } catch (ChatN8nNoConfigurado) {
            // 503 genérico, nunca menciona N8N_CHAT_URL.
            return response()->json(['error' => 'asistente_no_disponible'], 503);
        } catch (RespuestaN8nInvalida|ConnectionException) {
            // 502 genérico, log con request_id, nunca stack trace al cliente.
            return response()->json(['error' => 'asistente_no_disponible'], 502);
        }

        return response()->json([
            'answer'  => $salida->respuesta,
            'sources' => $salida->fuentes,
        ]);
    }
}
```

### 5.3 FormRequest

`App\Http\Requests\Asistente\ConsultaChatN8nRequest` (nuevo, Pest feature
test contra este FormRequest):

| Regla | Mensaje | Justificación |
|---|---|---|
| `required` en `question` | «Escribe tu pregunta.» | El cliente JS ya lo exige; el servidor vuelve a medir |
| `string` en `question` | — | Defensa contra array/objeto |
| `min:3` en `question` | «La pregunta es muy corta.» | Evita envíos vacíos que gasten rate limit |
| `max:1000` en `question` | «La pregunta supera 1.000 caracteres.» | Tope servidor (cliente: 500) |
| `required` en `locale` | — | n8n necesita saber el idioma del corpus |
| `in:es,en` en `locale` | «Idioma no soportado.» | Lista blanca; rechaza `fr`, `pt`, etc. |

El FormRequest autoriza automáticamente por la sesión web (no se llama
`authorize()`: la ruta vive en `web` y el throttle ya limita). No pide
permiso Shield: el chat es público, no una acción de panel.

### 5.4 Servicio

`App\Services\N8n\ChatN8nClient` (nuevo):

| Método | Firma | Comportamiento |
|---|---|---|
| `preguntar(string $pregunta, string $locale): RespuestaDeChatN8n` | Llamada principal | Valida config, arma body, hace POST, valida respuesta |
| `__construct()` | — | Lee `config('n8n.chat.url')` y `config('n8n.chat.token')` en cada llamada (Octane cachea config pero `octane:reload` es el camino seguro) |
| Excepciones | `ChatN8nNoConfigurado` (URL o token vacíos), `RespuestaN8nInvalida` (JSON que no pasa la validación), `ConnectionException` (re-arrojada de `Http`) | Las tres se distinguen para que el controlador mapee a 503/502/502 |

`App\Services\N8n\Dto\RespuestaDeChatN8n` (nuevo, DTO simple de solo
lectura): `public string $respuesta;` y `public array $fuentes;` (lista de
`{title, url}`).

### 5.5 Vista (Blade, no Inertia)

El bloque nuevo se monta en la página `/asistente` existente
(`resources/views/sitio/asistente.blade.php`), **debajo** del formulario del
asistente local. Razón: un solo formulario por pantalla confunde; dos
bloques separados (el de Claude, el de n8n) con sus títulos y sus estados
vacíos son más claros. El bloque nuevo es un include:

```
<aside aria-labelledby="asistente-n8n-titulo" class="…">
  <h2 id="asistente-n8n-titulo">Asistente de Hefesto</h2>
  <p>Pregunta sobre planes, integraciones, cómo se contrata, …</p>
  <form method="post" action="{{ route('asistente.chat') }}">
    @csrf
    <label for="asistente-chat-question">Tu pregunta</label>
    <textarea id="asistente-chat-question"
              name="question"
              maxlength="500"
              required
              aria-describedby="asistente-chat-ayuda"></textarea>
    <p id="asistente-chat-ayuda">Máximo 500 caracteres.</p>
    <input type="hidden" name="locale" value="{{ app()->getLocale() }}">
    <button type="submit">Preguntar</button>
  </form>
  <div id="asistente-chat-respuesta"
       role="status"
       aria-live="polite"
       aria-busy="false">
    {{-- La respuesta se inyecta acá (server-side en el POST sin JS,         --}}
    {{-- client-side con el fetch en el bundle asistente-chat.js)              --}}
  </div>
</aside>
```

Convenciones de la skill `blade-livewire-design` (foco, contraste,
`prefers-reduced-motion`, área táctil 24×24) más la regla de
`sitio-publico.md` (etiquetas asociadas, mensajes de error en texto, sin
JavaScript obligatorio).

### 5.6 Bundle JS

`resources/js/asistente/chat.js` (nuevo), registrado en `vite.config.js`
como input propio. **No** se suma a `sitio.js`: el chat es opcional, vive
solo cuando la página `/asistente` lo carga (su entrada Blade hace
`@vite('resources/js/asistente/chat.js')` con nonce).

```js
import './chat.css'; // pequeño, tokens del sitio, no un stylesheet global

const form = document.querySelector('[data-asistente-chat-form]');
if (form) {
  // fetch con polling cada 4 s, máx 30 s, AbortController.
  // role=status, aria-busy, anuncios con sr-only.
  // sin streaming, sin EventSource.
}
```

Sigue la regla `cabeceras-y-csp.md` (sin `'unsafe-inline'`, `'unsafe-eval'`,
nonce en cada `<script>` con `@cspNonce`/`Vite::cspNonce()`).

---

## 6. Configuración y claves

### 6.1 Nuevas variables de `.env.example`

```bash
# Chat con n8n (RAG público, asistente-ia). Vacías = el chat responde 503.
# N8N_CHAT_URL: webhook POST público de n8n (HTTPS en producción).
# N8N_CHAT_TOKEN: secreto elegido por César en la credencial Header Auth
# del nodo Webhook en n8n, valor "Bearer TU_SECRETO". Solo se guarda TU_SECRETO.
N8N_CHAT_URL=
N8N_CHAT_TOKEN=
```

Justificación de campos vacíos (no defaults):

- `N8N_CHAT_URL` vacía → el chat responde 503 y el resto del portal
  funciona. La regla `configuracion.md` advierte: una variable del
  `.env` sin su `config/*.php` detrás NO se lee. Por eso el spec mete
  ambas en `config/n8n.php` con `env('N8N_CHAT_URL', '')`.
- `N8N_CHAT_TOKEN` vacío → 503, mismo trato.

### 6.2 Nueva sección en `config/n8n.php`

```php
'chat' => [
    'url' => env('N8N_CHAT_URL', ''),
    'token' => env('N8N_CHAT_TOKEN', ''),
    // Contrato de respuesta de n8n (hefesto-integraciones.md).
    'timeout' => 20,
    'connect_timeout' => 5,
    'max_response_bytes' => 12288,   // 12 KB declarados en hefesto-integraciones.
    'max_question_bytes' => 1000,    // tope servidor (cliente: 500).
    'ruta' => 'webhook/chat',        // fijo, no configurable.
    'collection' => 'hefesto-public',
],
```

Una sola entrada por clave: el cliente HTTP las lee todas, no admite
nullables ni opcionales. Si se quiere más control, se parametriza en
plan; no en spec.

### 6.3 Limitador

`AppServiceProvider::definirLimitadoresDelPortal()` (método existente
mencionado en `templates-dinamicas` spec §10) agrega:

```php
RateLimiter::for('n8n-chat', function (Request $request) {
    return Limit::perMinute(20)->by($request->ip())
        ->response(fn () => response()->json(
            ['error' => 'demasiadas_preguntas'],
            429,
        ));
});
```

20 preguntas por minuto por IP es **prendente** (un humano hace 1-2
preguntas por minuto en una conversación real; un bot quemaría todo el
cupo). El ajuste fino se hace en plan, no en spec. Se documenta en
`config/n8n.php` como comentario para que quede visible.

### 6.4 IP allowlist de n8n en el firewall del servidor

**No** entra en este spec: es trabajo de `infra-contabo` (rol `islas`,
firewall perimetral del host, nftables). El spec lo **referencia** en
`docs/runbook-piloto.md` para que el runbook del despliegue lo cubra, y
repite aquí la regla: el portal acepta tráfico de cualquier IP, pero n8n
**solo** acepta tráfico del host del portal. Sin esa regla, un atacante
puede mandar preguntas al n8n de RAG directamente y saltarse el rate
limit del portal.

---

## 7. Casos de borde

| Escenario | Comportamiento esperado | HTTP | Mensaje |
|---|---|---|---|
| Feature Pennant apagada | Middleware `feature:asistente-ia` corta antes del controlador | 404 | (no llega al cliente) |
| `N8N_CHAT_URL` vacía | `ChatN8nNoConfigurado` desde el servicio | 503 | `{"error":"asistente_no_disponible"}` |
| `N8N_CHAT_TOKEN` vacío | Idem | 503 | Idem |
| URL configurada pero sin esquema http/https | `ChatN8nNoConfigurado` (anti-SSRF) | 503 | Idem |
| Pregunta vacía o < 3 chars | Validación del FormRequest | 422 | (errores de validación estándar) |
| Pregunta > 1000 chars | Validación del FormRequest | 422 | Idem |
| Locale fuera de `es,en` | Validación del FormRequest | 422 | Idem |
| Sesión web expirada, visitante anónimo | Funciona (la ruta está en `web` pero no requiere auth) | normal | (mensaje normal) |
| Visitante autenticado | Funciona igual; el `throttle:` por IP es independiente de la sesión | normal | Idem |
| IP supera 20/min | `Limit::perMinute(20)` corta | 429 | `{"error":"demasiadas_preguntas"}` |
| n8n devuelve timeout (> 20 s) | `ConnectionException` → 502 | 502 | `{"error":"asistente_no_disponible"}` |
| n8n devuelve 5xx | `Http` no lanza; el servicio valida y lanza `RespuestaN8nInvalida` | 502 | Idem |
| n8n devuelve 2xx con JSON sin `answer` | `RespuestaN8nInvalida` | 502 | Idem |
| n8n devuelve 2xx con `answer` > 12.000 chars | `RespuestaN8nInvalida` | 502 | Idem |
| n8n devuelve `sources[]` con `url` que NO es `https://` | `RespuestaN8nInvalida` (defensa contra XSS en el render del cliente) | 502 | Idem |
| n8n devuelve `answer` con `<script>` o `javascript:` | El servidor lo devuelve como texto plano; el cliente lo inserta con `textContent`, nunca con `innerHTML` | 200 | (la respuesta se ve, no ejecuta) |
| CSRF token ausente o inválido | `web` rechaza con 419 | 419 | (estándar) |
| Cabecera `Accept: text/html` (formulario sin JS) | El controlador **no** distingue por `Accept` en este spec: la ruta solo se monta con `POST` y devuelve JSON. El cliente sin JS hace un POST normal y la **página Blade** se re-pinta (vía `redirect()->back()->withInput()->with('chat', $salida)`) | 302 | (redirect a `/asistente#chat`) |

(El último caso es una simplificación: en el spec actual, el cliente sin
JavaScript recibe JSON igual — un POST `fetch`-style con
`Accept: text/html` también responde JSON, y el navegador lo muestra como
descarga. La forma de servir HTML al cliente sin JS se decide en plan; lo
que **sí** está cerrado en el spec es que el cliente JS usa `Accept:
application/json` y el cliente sin JS sigue funcionando con el
asistente local, que ya maneja el flujo sin JS.)

---

## 8. Seguridad

| Vector | Dónde | Cobertura |
|---|---|---|
| **SSRF** (el cliente HTTP se conecta a un host controlado por un dato del request) | `ChatN8nClient` | URL sale SOLO de `config('n8n.chat.url')`; `parse_url(..., PHP_URL_SCHEME)` exige `http`/`https`; la ruta es fija (`webhook/chat`), no viene del request. Mismo patrón que `N8nClient` actual |
| **Exfiltración del token** | `ChatN8nClient` | El token solo se pasa a `Http::withToken()`, no a `Log`, no al `response()`, no a la vista. `BearerNuncaEnLogsTest` lo verifica (test nuevo, ver §15) |
| **IDOR / fuga entre usuarios** | `ConsultaChatN8nController` | El endpoint no recibe identificador de usuario ni de sesión en el payload hacia n8n. La pregunta es la única entrada |
| **Prompt injection** | `ChatN8nClient`, vista | n8n recibe `{question}`; el `question` se valida con `min:3, max:1000, string`. La vista inserta la respuesta con `textContent`/`{{ }}`, nunca `innerHTML` ni `{!! !!}`. La regla global «regla re-afirmada después» no aplica porque la respuesta no se usa para re-prompting del asistente local |
| **PII en logs** | `AsignarIdDePeticion`, `ChatN8nClient` | El log del servicio incluye `request_id`, `status`, `ms`, `hash` SHA-256 truncado del body (`substr(sha256($body), 0, 12)`), **nunca** el `question` ni la `answer` completas. `LogsNoFiltranPreguntasTest` lo cubre |
| **Token en `git`** | `.env.example` | Vacío por defecto; `.env` ignorado por `.gitignore` (regla del ecosistema) |
| **CSP** | Cabeceras, `cabeceras-y-csp.md` | La política del sitio (`script-src 'self' + nonce`) sigue valiendo. El bundle nuevo va con nonce. Sin SSE, sin `'unsafe-inline'`, sin `EventSource` |
| **CSRF** | Grupo `web` | Ya cubierto por el middleware del grupo `web` |
| **Rate limit por IP** | `throttle:n8n-chat` | 20/min por IP, devuelve 429 con mensaje genérico |
| **Rate limit por sesión autenticada** | `throttle:n8n-chat` + futuro | El limitador actual es por IP. La regla «por sesión autenticada» se aplica con un **segundo** throttle en plan (no en spec): `RateLimiter::for('n8n-chat-sesion', fn (Request $r) => $r->user() ? Limit::perMinute(60)->by($r->user()->id) : Limit::none())`. Sin clave de sesión para anónimos (la IP ya los limita). |
| **CORS** | No aplica | El endpoint solo lo consume el mismo origen (formulario y fetch desde `/asistente`); no es API pública cross-origin |
| **Cookies / sesión** | `web` | El chat no escribe cookies nuevas; la sesión que ya existe no se modifica. `CabecerasDeEndurecimientoTest` y `SinCacheCompartidaConCookiesTest` siguen en verde |
| **Caché compartida** | Cabeceras, `cabeceras-y-csp.md` | El endpoint lleva `Cache-Control: no-store` vía el middleware del grupo `web` (que ya añade `cache.headers:private,no_cache` para autenticados); la regla de sitio no aplica porque la ruta no está en el grupo `sitio` |
| **Reproducción de respuestas** | — | El endpoint no es idempotente para el cliente: dos preguntas iguales pueden dar respuestas distintas (n8n actualiza su colección). No se firma ni se cachea |

---

## 9. Accesibilidad WCAG 2.2 AA

- **Foco visible:** `:focus-visible` de 2 px, color de la paleta del sitio
  (`--hs-foco`, ya definido en `sitio.css`).
- **Recorrido por teclado:** el formulario es HTML nativo, el botón es
  `<button>`, la textarea es `<textarea>`; el JS añade `aria-busy` y
  `aria-disabled` al botón durante el fetch, no captura foco.
- **`aria-live="polite"`** en la región de respuesta; anuncia el texto
  recibido sin interrumpir al lector. Se duplica con un `<span
  class="sr-only">` que dice «Respuesta del asistente: …» para que el
  lector de pantalla lo lea completo.
- **`prefers-reduced-motion`:** el JS no anima; la única animación
  posible es un `aria-busy` con un spinner CSS, que se desactiva con
  `@media (prefers-reduced-motion: reduce) { … display: none; }`.
- **Contraste 4.5:1:** texto principal y secundario medidos en claro y
  oscuro; el botón de envío usa `--hs-acento` con `text-sobre-acento`
  (regla de `sitio-publico.md`).
- **Área táctil 24×24:** la textarea y el botón cumplen; en móvil el
  padding del `<form>` da al menos 44 px de altura al botón.
- **Errores en texto:** el `<p id="asistente-chat-error">` (escondido
  visualmente, visible para lectores) anuncia «No pudimos responder.
  Intenta más tarde.» cuando el servidor responde 502/503/429; se
  anuncia con `aria-describedby` en la región de respuesta.
- **Sin CAPTCHA visual** (no hay CAPTCHA en este flujo; ver §2.2).
- **Verificación con Playwright:** `e2e/tests/asistente.spec.ts` (nuevo)
  corre axe en claro y oscuro, recorrido por teclado completo,
  `Enter` envía, `Esc` no rompe nada, foco vuelve al textarea tras la
  respuesta. `bypassCSP` en el navegador de pruebas (lección de la
  consola, `cabeceras-y-csp.md`).

---

## 10. Rendimiento

- **Polling cada 4 s, máximo 30 s de espera.** Justificación del polling
  vs SSE: la CSP del sitio es `script-src 'self' + nonce`, sin
  `'strict-dynamic'` (regla de `sitio-publico.md` y `cabeceras-y-csp.md`).
  Un SSE con `EventSource` no necesita nonce, pero la primera conexión
  la abre el navegador sin nonce y n8n tendría que leer la CSP del
  portal para confiar en la conexión — el acoplamiento es feo. Con
  polling, cada `fetch` lleva la cookie de sesión y el CSRF, y no se
  introduce un protocolo nuevo. Cuatro segundos es suficiente para que
  n8n responda (medido en `hefesto-integraciones.md`: ≤ 20 s); treinta
  segundos cubre el peor caso más el triple de holgura.
- **Cancelación con `AbortController`.** El JS cancela el fetch si el
  usuario envía otra pregunta o navega fuera; el servidor no nota
  nada, pero el navegador deja de gastar la conexión.
- **Sin ETag.** El endpoint no es cacheable: cada pregunta es única.
- **Sin compresión de respuesta en el server.** `Http` ya negocia
  `Accept-Encoding: gzip`; n8n decide.
- **Cliente JS < 5 KB minificado** (solo el fetch con polling, sin
  librerías). El CSS del bloque va en `resources/js/asistente/chat.css`
  y se compila junto al JS en el mismo bundle.
- **LCP de `/asistente`:** el LCP es el `<h1>` de la página, no el
  bloque del chat. La inclusión del chat no empeora el LCP.
- **INP < 200 ms:** el JS no bloquea el hilo principal: el fetch es
  asíncrono, la actualización del DOM es una sola operación
  (`textContent` + `aria-busy`).
- **CLS = 0:** el bloque de chat tiene altura reservada (la textarea +
  el botón + la región de respuesta vacía suman alto fijo).

---

## 11. Despliegue

| Pieza | Dónde / cómo |
|---|---|
| Variables `.env` | `N8N_CHAT_URL`, `N8N_CHAT_TOKEN` (vacías por defecto, en `.env.example` con campos vacíos) |
| Sops | `N8N_CHAT_TOKEN` se cifra con SOPS en el archivo de secretos del proyecto. `N8N_CHAT_URL` puede ir en `sops` también (es URL, no secreto, pero el ecosistema la cifra junto) |
| IP allowlist de n8n | `infra-contabo` (referencia, no en este spec) — n8n solo acepta tráfico del host del portal. Sin esto, un atacante externo puede saltarse el rate limit del portal |
| Feature Pennant | `php artisan feature asistente-ia encendida` (apagada por defecto). Apaga también el asistente local |
| Reload de Octane | Si se cambia el valor de Pennant por SQL, no necesita reload (regla de `config/features.php` + `InterruptoresDeFeaturesTest`). Si se cambia `N8N_*` por env, sí necesita `octane:reload` (regla de `octane.md`) |
| Sitemap / SEO | `/asistente` no se anuncia en el sitemap (es formulario interactivo, no contenido indexable). `noindex` opcional vía `CabecerasDeEndurecimiento` (ya cubre `/asistente` si la regla global se aplica) |
| `robots.txt` | No tocar: el portal ya no indexa `/asistente` por la regla existente |
| Backups | El chat no guarda estado; no requiere backup nuevo |
| Documentación para César | `docs/runbook-piloto.md` agrega un párrafo: «Chat con n8n: requiere n8n público con colección `hefesto-public` indexada. Documentación: `docs/superpowers/specs/2026-10-14-asistente-n8n-design.md`» |

---

## 12. Dependencias nuevas

**Ninguna.** La llamada HTTP saliente usa
`Illuminate\Support\Facades\Http` (Laravel 13, ya en `composer.json`).
El bundle JS no usa librerías nuevas: `fetch`, `AbortController`,
`FormData` son APIs del navegador.

Se descarta explícitamente:

- `webhook-client/mateusjunges/laravel-webhook-client`: es para
  **recibir** webhooks firmados, no para este caso (el portal
  consulta, no recibe).
- `openai-php/laravel`: la API de OpenAI no se usa (la conversación es
  con n8n).
- `spatie/laravel-data-transformer`: las respuestas de n8n se mapean
  en un DTO simple de solo lectura, no justifica un paquete nuevo.
- Cualquier librería de SSE/WebSocket: la decisión del usuario es
  polling.

---

## 13. Open questions / decisiones pendientes

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| **D1** | ¿Reusar la página `/asistente` existente o crear `/chat`? | (a) bloque nuevo en `/asistente` debajo del asistente local; (b) nueva ruta `/chat` con su propio Blade; (c) reemplazar el asistente local por el chat de n8n | **(a)**: un solo lugar para «preguntale a Hefesto», pero dos caminos distinguibles (corpus YAML vs RAG vivo). Reemplazar el local es trabajo del sub-proyecto 1 o 2 (decisión política) |
| **D2** | ¿Dónde declarar las claves `N8N_CHAT_*`? | (a) sección nueva `chat` en `config/n8n.php`; (b) archivo nuevo `config/chat.php` | **(a)**: el cliente HTTP ya está en `app/Services/N8n/`, su config también. Un solo `config/n8n.php` con dos secciones (interno HMAC, chat Bearer) es más fácil de razonar |
| **D3** | ¿Cómo limitar el abuso si no hay CAPTCHA? | (a) `throttle:n8n-chat` por IP (20/min) + `throttle:n8n-chat-sesion` por usuario autenticado (60/min); (b) honeypot de campo oculto; (c) requerir sesión para chatear | **(a)**: el rate limit por IP cubre el caso masivo; el de sesión evita que un usuario autenticado abuse del endpoint sin que cuente contra la IP. El plan ajusta los números |
| **D4** | ¿El chat debe ser `noindex`? | (a) `noindex, follow` por cabecera; (b) indexable; (c) solo el chat, no la página | **(a)**: la página `/asistente` ya tiene la regla; el chat hereda. El contenido del chat es dinámico, no aporta SEO, y la página principal `/asistente` sí se anuncia. El test `NoindexDelAsistenteChatTest` lo cubre |
| **D5** | ¿Logs del chat para auditoría? | (a) log estructurado con `request_id`, status, ms, hash truncado; (b) log completo con pregunta y respuesta; (c) sin log | **(a)**: trazabilidad operativa (latencia, errores) sin guardar PII potencial. La regla global de IA features (input del usuario **delimitado**) lo apoya. Si César quiere ver qué se pregunta, un comando `asistente:reporte-chats` que lea los logs está fuera de scope |
| **D6** | ¿El chat debe hablar con n8n aunque la feature esté apagada (solo para el chat)? | (a) un solo interruptor `asistente-ia` apaga los dos; (b) dos interruptores | **(a)**: menos interruptores, menos riesgo de olvidarse uno. La consecuencia de apagar la feature es que `/asistente` no muestra nada (404), lo que es aceptable |
| **D7** | ¿Cómo se renderiza la respuesta al cliente sin JavaScript? | (a) redirect con flash data; (b) el endpoint acepta `Accept: text/html` y responde Blade; (c) el cliente sin JS no ve el chat (solo el asistente local) | **(a)**: `redirect()->back()->withInput()->with('chat', $salida)`, la página re-pinta con la respuesta en la región. Mismo patrón que `ConsultaFaqController` ya hace. La opción (c) sería la más simple pero rompe la promesa «el chat funciona sin JS» |
| **D8** | ¿Soporte de preguntas con adjuntos (imágenes, archivos)? | (a) no, solo texto; (b) sí, vía multipart | **(a)**: n8n no se configura para multimodales; el contrato de hefesto-integraciones.md dice `{"question":"…","locale":"es","collection":"hefesto-public"}`. Si César quiere multimodal, es un cambio aparte |
| **D9** | ¿Se persiste el feedback del visitante (👍/👎)? | (a) no; (b) sí, anónimo, para mejorar el corpus de n8n | **(a)**: complica la pantalla y abre un canal de PII (el visitante podría escribir su nombre al dar feedback). Si se quiere medir satisfacción, un comando que cuente respuestas servidas vs 502/503/429 alcanza |
| **D10** | ¿CSP del endpoint — la del sitio o una política especial? | (a) la del sitio (igual que `/asistente`); (b) `PoliticaDeLaAppConTurnstile` | **(a)**: el endpoint solo responde JSON, no se renderiza HTML. La CSP aplica a la página `/asistente` (que la sirve el grupo `web` con la política del sitio, no la del panel) |

---

## 14. Plan de pruebas Pest

> Las pruebas se listan, no se escriben en este spec. La escritura es trabajo
> del plan, una tarea por test o grupo de tests.

### 14.1 Unit / Feature del servicio

- `ChatN8nClientPreguntaTest::test_url_vacia_lanza_chat_no_configurado`
- `ChatN8nClientPreguntaTest::test_token_vacio_lanza_chat_no_configurado`
- `ChatN8nClientPreguntaTest::test_url_sin_esquema_lanza_chat_no_configurado`
- `ChatN8nClientPreguntaTest::test_url_sin_host_lanza_chat_no_configurado`
- `ChatN8nClientPreguntaTest::test_pregunta_mayor_a_1000_bytes_lanza_excepcion`
- `ChatN8nClientPreguntaTest::test_locale_fuera_de_lista_lanza_excepcion`
- `ChatN8nClientPreguntaTest::test_respuesta_sin_answer_lanza_respuesta_invalida`
- `ChatN8nClientPreguntaTest::test_respuesta_con_answer_mayor_a_12000_lanza_respuesta_invalida`
- `ChatN8nClientPreguntaTest::test_sources_con_url_no_https_lanza_respuesta_invalida`
- `ChatN8nClientPreguntaTest::test_sources_con_title_mayor_a_200_lanza_respuesta_invalida`
- `ChatN8nClientPreguntaTest::test_respuesta_valeda_devuelve_dto_con_fuentes` (con `Http::fake`)
- `ChatN8nClientPreguntaTest::test_post_envia_cabecera_authorization_bearer_con_token_de_config`
- `ChatN8nClientPreguntaTest::test_post_envia_body_con_question_locale_collection`
- `ChatN8nClientPreguntaTest::test_post_aplica_timeout_20_y_connect_timeout_5`
- `ChatN8nClientPreguntaTest::test_post_no_redirige_ante_3xx` (Http::fake debe
  no seguir redirección y el servicio debe rechazar)

### 14.2 Feature del controlador

- `ConsultaChatN8nTest::test_post_devuelve_json_200_con_answer_y_sources` (con `Http::fake`)
- `ConsultaChatN8nTest::test_post_devuelve_503_si_url_vacia`
- `ConsultaChatN8nTest::test_post_devuelve_502_si_n8n_5xx`
- `ConsultaChatN8nTest::test_post_devuelve_502_si_n8n_timeout`
- `ConsultaChatN8nTest::test_post_devuelve_502_si_respuesta_sin_answer`
- `ConsultaChatN8nTest::test_post_devuelve_422_si_question_vacia`
- `ConsultaChatN8nTest::test_post_devuelve_422_si_question_mayor_a_1000`
- `ConsultaChatN8nTest::test_post_devuelve_422_si_locale_invalido`
- `ConsultaChatN8nTest::test_post_devuelve_419_sin_csrf` (sanity: el grupo `web` lo cubre)
- `ConsultaChatN8nTest::test_post_acepta_usuario_autenticado` (la sesión no es requerida, pero no molesta)
- `ConsultaChatN8nTest::test_post_visitante_anonimo_funciona`
- `ConsultaChatN8nTest::test_post_anuncia_503_con_error_generico_sin_mencionar_n8n_chat_url` (el log sí lo menciona con `request_id`)

### 14.3 Feature del throttle

- `ThrottleN8nChatTest::test_21_peticion_en_un_minuto_devuelve_429` (con `Http::fake`)
- `ThrottleN8nChatTest::test_429_no_menciona_el_tope_en_el_mensaje` (mensaje genérico)
- `ThrottleN8nChatTest::test_clave_del_limitador_es_ip_del_request` (verifica
  que el `by($request->ip())` se usa, no otro identificador)
- `ThrottleN8nChatTest::test_ip_resuelta_via_trustproxies_no_es_127_0_0_1` (la
  regla `proxies-y-limites-por-ip.md` lo cubre, este test lo afirma para el
  chat)

### 14.4 Feature de la feature Pennant

- `FeatureActivaEnAsistenteChatTest::test_post_devuelve_404_si_asistente_ia_apagada`
- `FeatureActivaEnAsistenteChatTest::test_get_asistente_sigue_disponible_con_asistente_ia_apagada` (la página Blade siempre se sirve; es el POST el que da 404)
- `InterruptoresDeFeaturesTest` ya existente sigue en verde (la Pennant ya cubre el caso)

### 14.5 Seguridad

- `BearerNuncaEnLogsTest::test_token_no_aparece_en_log_de_exito`
- `BearerNuncaEnLogsTest::test_token_no_aparece_en_log_de_error`
- `BearerNuncaEnLogsTest::test_token_no_aparece_en_response_al_cliente`
- `BearerNuncaEnLogsTest::test_token_no_aparece_en_vista_blade`
- `LogsNoFiltranPreguntasTest::test_pregunta_no_aparece_en_log_completa`
- `LogsNoFiltranPreguntasTest::test_respuesta_no_aparece_en_log_completa`
- `AntiSsrfChatTest::test_url_relativa_se_rechaza`
- `AntiSsrfChatTest::test_url_con_esquema_javascript_se_rechaza`
- `AntiSsrfChatTest::test_url_con_esquema_file_se_rechaza`
- `CabecerasDeEndurecimientoTest` ya existente sigue en verde
- `PoliticaDeContenidoTest` ya existente sigue en verde
- `SinCacheCompartidaConCookiesTest` ya existente sigue en verde
- `AcotarVidaDeSesionTest` (regla `middleware-del-panel.md`) sigue en verde
  (no aplica al chat directamente, pero el `web` sí carga el middleware)

### 14.6 E2E (Playwright)

- `e2e/tests/asistente.spec.ts > «chat con n8n en vivo»`: feature encendida,
  `Http::fake` no se usa, `n8n` real (en CI contra el ambiente de staging)
- `e2e/tests/asistente.spec.ts > «chat sin JavaScript»`: Playwright con
  `javaScriptEnabled: false`; el formulario envía POST normal y la página
  re-pinta con la respuesta (D7 opción a)
- `e2e/tests/asistente.spec.ts > «WCAG 2.2 AA en claro y oscuro»`: axe
  sobre la página con el bloque del chat visible
- `e2e/tests/asistente.spec.ts > «polling y cancelación»`: enviar pregunta,
  cancelar con `AbortController` antes de los 30 s, verificar que no
  aparece respuesta; enviar otra, esperar la respuesta
- `e2e/tests/asistente.spec.ts > «foco y teclado»`: `Tab` recorre
  textarea → botón → enlace «Volver»; `Enter` envía; `Esc` no rompe

---

## 15. Checklist de seguridad y reglas de `.ai/rules/` consultadas

| Regla / fuente | Aplicación a este spec |
|---|---|
| `cabeceras-y-csp.md` → nonce por petición, sin `'unsafe-inline'` en el sitio | El bundle JS va con nonce; el endpoint devuelve JSON, no HTML; la política del sitio se aplica al Blade |
| `cabeceras-y-csp.md` → `Spatie\Csp\AddCspHeaders` con `PoliticaDelSitio` | El grupo `web` ya lo aplica a la página `/asistente`; el endpoint hereda |
| `cabeceras-y-csp.md` → `X-Robots-Tag` para no indexar | La regla de cabeceras endurecimiento lo aplica al chat si la ruta está en el grupo adecuado; D4 lo confirma |
| `configuracion.md` → variable del `.env` sin `config/*.php` no se lee | Las dos variables nuevas se leen **solo** desde `config/n8n.php → chat` |
| `configuracion.md` → defaults que mienten en silencio | Cada clave de `n8n.chat` está fijada en el config (no defaults que oculten un fallo) |
| `frontend-y-assets.md` → entrada de Vite propia para bundles opcionales | `resources/js/asistente/chat.js` se registra como input propio en `vite.config.js` |
| `frontend-y-assets.md` → Octane memoiza el manifest de Vite | `octane:reload` después de `npm run build` |
| `middleware-del-panel.md` → middleware propio va en `Livewire::addPersistentMiddleware` | No aplica (no es middleware de panel) |
| `middleware-del-panel.md` → `Auth::viaRemember()` rechazado | No aplica al chat; el grupo `web` ya lleva `IgnorarCookieDeRecordar` |
| `octane.md` → `register_shutdown_function` no corre por petición | El servicio no usa shutdown; usa `app()->terminating()` si necesita limpiar |
| `octane.md` → `Spatie\Permission\PermissionRegistrar` singleton en `octane.flush` | No aplica; el chat no usa permisos |
| `octane.md` → `OCTANE_SERVER=frankenphp` en `environment` | Ya está en `docker-compose.prod.yml`; no se toca |
| `policies.md` → regla de negocio en el modelo, no en la policy | No aplica (no hay modelo nuevo) |
| `policies.md` → un solo `Gate::before` (el de Shield) | No se agrega otro |
| `proxies-y-limites-por-ip.md` → nunca `trustProxies(at: '*')` | El `TrustProxies` ya está en `AppServiceProvider::boot()` con `config('proxies.confiables')`; el throttle usa `request->ip()` que pasa por ahí |
| `proxies-y-limites-por-ip.md` → IP resuelta por el proxy real | El test `ThrottleN8nChatTest::test_ip_resuelta_via_trustproxies_no_es_127_0_0_1` lo afirma |
| `sitio-publico.md` → sitio público solo en `routes/sitio.php` con grupo `sitio` (sin sesión) | El chat **no** va en el grupo `sitio`: usa `web` para tener sesión (rate limit por sesión autenticada) y CSRF. La página `/asistente` ya está en `web` |
| `sitio-publico.md` → entradas JS aisladas en `vite.config.js` | El bundle del chat se registra como input propio |
| `sitio-publico.md` → direcciones desde `app.url` | `route('asistente.chat', [], false)` en la vista; nunca `url()` ni `route()` sin `false` |
| `sitio-publico.md` → ETag sin nonce | El endpoint no lleva ETag (no es cacheable) |
| `sitio-publico.md` → accessible por defecto | El bloque de chat cumple WCAG 2.2 AA (§9) |
| `tests.md` → `Livewire::test()` deshabilita middleware | El test del endpoint usa `postJson` directamente (no `Livewire::test`) |
| `tests.md` → los tests no reproducen Octane | Donde aplique, se simula con `app()->forgetScopedInstances()` |
| `tests.md` → prueba el efecto, no el permiso | El test de Pennant prueba 404 (efecto), no la flag en sí |
| `tests.md` → datos sembrados que no delatan el defecto | Los tests usan preguntas en bordes (vacía, máxima, con caracteres especiales) |
| Regla global del proyecto → Bearer token nunca en código, commits, logs | Cubierto por `BearerNuncaEnLogsTest`; `.env.example` con campos vacíos |
| Regla global → sin PII en prompts de LLM | El payload a n8n no incluye PII (ver §1.2 y §2.1) |
| Regla global → IA: regla re-afirmada después | No aplica: n8n responde, no re-prompting en el portal |
| Regla global → autenticación con códigos | El chat no autentica al visitante (es público); no MFA |
| Regla global → Ley 21.719 (no PII) | No se persiste nada; el log es `request_id` + status + ms + hash truncado |
| Regla global → sin `Co-Authored-By: Claude` en commits | Aplica al commit del spec y a los commits del plan |
| Regla global → Push y merge solo cuando César lo pida | El spec se commitea; push y merge esperan a César |

---

## 16. Riesgos

- **Cambio de contrato de n8n.** El spec congela el contrato
  `{question, locale, collection}` y la respuesta
  `{answer, sources:[{title, url}]}`. Si n8n cambia el esquema
  (renombra `answer` a `response`, agrega `confidence`, etc.), el
  cliente se rompe silenciosamente. Mitigado por la validación estricta
  del servicio (`RespuestaN8nInvalida` → 502) y por el plan de pruebas
  que cubre cada campo. Si n8n quiere evolucionar el contrato, hay
  que cambiar el spec y la implementación juntos.
- **Logs de n8n.** El portal no sabe qué loguea n8n del lado de allá.
  Si n8n loguea la pregunta cruda, la PII que el visitante haya escrito
  llega al log de n8n. El portal no puede evitarlo, pero sí puede
  documentar la regla en `docs/runbook-piloto.md` (rotación de
  retención en n8n, redacción de PII antes de re-enviar a modelos).
- **Rate limit por sesión autenticada.** El spec lo deja en plan (D3).
  Si se hace con un segundo limitador, hay que recordar que un usuario
  autenticado en la app del cliente (`/app`) usa una sesión distinta
  a un visitante de `/asistente`: las dos sesiones no se mezclan.
- **Colección de n8n contaminada.** Si alguien sube a `hefesto-public`
  un PDF con datos de un cliente, el RAG lo cita. La defensa no es del
  portal: es de n8n (permisos de la colección) y de César (qué
  autoriza). El spec lo documenta en `docs/runbook-piloto.md` y lo
  referencia en §1.2.
- **Cancelación del fetch.** Si el usuario cierra la pestaña mientras
  el fetch está en vuelo, el navegador manda `AbortController` y el
  servidor no se entera (la conexión se cierra a nivel TCP). El log
  del servicio puede mostrar el status como `0` (cancelado) o
  `ConnectionException`; el test del servicio cubre el caso
  `Http::fake` que no aborta, pero el comportamiento en vivo depende
  del navegador.
- **Carga inesperada.** Si el portal se vuelve popular y 100 personas
  preguntan al mismo tiempo, n8n recibe 100 requests simultáneos.
  El portal no puede controlar la concurrencia de n8n. La mitigación
  es del lado de n8n (autoscaling, rate limit por IP allowlist).
- **Falsa sensación de «ya está respondiendo»** con el polling de 4 s.
  Un usuario impaciente puede enviar otra pregunta antes de que la
  primera llegue, y el JS maneja el caso (cancela el primer fetch
  con `AbortController`). El spec lo cubre en §3.4.

---

## 17. Plan de entrega (fases chicas)

| Fase | Entrega | Justificación para mergear sola |
|---|---|---|
| F0 | Decisiones D1-D10 cerradas; `N8N_CHAT_URL` y `N8N_CHAT_TOKEN` en `.env.example` (vacíos); sección `chat` en `config/n8n.php`; `throttle:n8n-chat` registrado en `AppServiceProvider::definirLimitadoresDelPortal()` | No hay rutas nuevas todavía; la feature sigue apagada |
| F1 | `ChatN8nClient` + DTO + excepciones; tests del servicio | Sin superficie HTTP nueva |
| F2 | `ConsultaChatN8nRequest` + `ConsultaChatN8nController` + ruta en `routes/web.php`; tests del controlador | Endpoint funcional, sin UI nueva |
| F3 | Bloque Blade del chat en `/asistente`; bundle JS con polling; estilos del sitio; tests Pest del feature flag y del throttle | UI visible, sin tocar el asistente local |
| F4 | `runbook-pileto.md` actualizado; `e2e/tests/asistente.spec.ts` con axe, teclado y polling; verificación contra un n8n de staging (César) | E2E verde en CI |
| F5 | `php artisan feature asistente-ia encendida` en staging; smoke test con pregunta real; César valida y decide producción | Operación, no código |

Cada fase cierra con `make test` (o el script aislado, `tools/dev/test-aislado.sh asistente-n8n`),
Pint, PHPStan nivel 8, y `npm run types:check` cuando toque frontend.

---

## 18. Autochequeo del spec (2026-10-14)

- **Placeholders:** sin «TBD». Lo que depende de verificar una API concreta
  está señalado: el contrato de respuesta de n8n está en
  `hefesto-integraciones.md` y se re-confirma con el cliente real en F4.
- **Contradicciones revisadas:**
  1. **Asistente local vs chat con n8n:** son dos caminos paralelos bajo
     la misma feature Pennant. El spec lo deja escrito en §1.1 y §1.2;
     no asume que el chat reemplaza al local (D1 lo confirma).
  2. **Polling vs SSE:** la regla de `cabeceras-y-csp.md` y
     `sitio-publico.md` prohíbe `'unsafe-inline'`, lo que hace SSE
     poco práctico sin un workaround feo. El spec justifica el polling
     en §10.
  3. **CSRF en endpoint público:** el chat es público (visitantes
     anónimos), pero el grupo `web` aplica CSRF. El spec lo deja
     claro: el visitante usa la sesión que `web` crea, sin requerir
     autenticación. El test de CSRF (419 sin token) lo confirma.
  4. **`asistente-ia` Pennant apagando dos cosas a la vez:** el spec
     lo dice en §1.2 y D6; un solo interruptor es la decisión.
  5. **Logs sin pregunta:** el spec lo deja escrito en §8 y lo prueba
     con `LogsNoFiltranPreguntasTest`. La regla global de IA
     features (input delimitado) lo apoya.
  6. **`Http::withToken()` vs `Http::withHeaders()`:** el spec usa
     `withToken($token)` que el framework traduce a
     `Authorization: Bearer …` exactamente. La forma de inyectar el
     token es la del framework, no a mano.
- **Alcance:** un solo sub-proyecto (asistente con n8n); el asistente
  local, las plantillas dinámicas, los proyectos del zip y el cutover
  del apex quedan listados como dependencias en §1.1 y §13 (D1) sin
  diseño aquí.
- **Ambigüedades resueltas en el texto:** D1 (reusar `/asistente`),
  D2 (sección `chat` en `config/n8n.php`), D3 (rate limit por IP +
  sesión autenticada), D4 (`noindex`), D5 (log con hash truncado), D6
  (un solo Pennant), D7 (redirect con flash data para cliente sin
  JS), D8 (solo texto), D9 (sin feedback), D10 (política del sitio).
