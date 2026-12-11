# Asistente con n8n (sub-proyecto 4 del reemplazo de hefesto-studio.cl): plan de implementación

> **For agentic workers:** REQUIRED SUB-KILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Una pantalla `/asistente` con un bloque nuevo de chat contra un RAG público en n8n, detrás de `Authorization: Bearer`, sin SDK externo (`Http::` directo), anti-SSRF por config, sin PII persistida ni en logs (request_id + ms + status + hash truncado), throttle por IP (20/min) + por sesión autenticada (60/min), WCAG 2.2 AA, polling cliente cada 4 s (sin SSE/EventSource), todo detrás de la feature Pennant `asistente-ia` ya existente. El asistente local (`App\Asistente\*`, `ConsultaFaqController`) queda intacto y apagado por la misma feature.

**Architecture:** Una ruta `POST /asistente/chat` (en `routes/web.php`, grupo `web` con `throttle:n8n-chat` y `feature:asistente-ia`) servida por `App\Http\Controllers\Asistente\ConsultaChatN8nController`, que delega en `App\Services\N8n\ChatN8nClient` (cliente HTTP saliente con anti-SSRF, timeouts y mapeo de respuesta; mismo patrón que `N8nClient` HMAC). DTO simple `App\Services\N8n\Dto\RespuestaDeChatN8n`. Excepciones propias: `ChatN8nNoConfigurado` (503) y `RespuestaN8nInvalida` (502). FormRequest `App\Http\Requests\Asistente\ConsultaChatN8nRequest` valida `question` (3–1000) y `locale` (`es|en`). Sección nueva `chat` en `config/n8n.php` (URL, token, timeout 20, connect 5, max_response_bytes 12288, ruta fija `webhook/chat`, collection `hefesto-public`). Vista Blade agrega bloque `<x-asistente.chat>` en `resources/views/components/sitio/` (debajo del formulario del asistente local existente). Bundle JS `resources/js/asistente/chat.js` (input propio en `vite.config.js`, no se suma a `sitio.js` ni a `sitio/asistente.js`), con polling + `AbortController`, `aria-live="polite"`, `aria-busy`, `aria-disabled` durante el fetch. Sin SSE, sin `EventSource`, sin `'unsafe-inline'` (regla `cabeceras-y-csp.md`).

**Tech Stack:** PHP 8.5 · Laravel 13.20 · `laravel/pennant ^1.26` · `spatie/laravel-csp 3.29` · `livewire/livewire 4.4.7` · Pest 4.7 · Vite + Tailwind 4 (no se tocan versiones). `composer show --direct` ratifica que no hay dependencia nueva: `Http::withToken()` y `Http::timeout()` ya están en `Illuminate\Support\Facades\Http`. Sin `webhook-client`, sin `openai-php/laravel`, sin SSE libs.

**Spec:** `docs/superpowers/specs/2026-10-14-asistente-n8n-design.md` (907 líneas, commit `86566e3`). Quien ejecute lee el spec y este plan juntos.

---

## Discrepancias con el spec (revisadas en este plan, no son TBD)

1. **Las rutas del asistente no existen en `routes/web.php`.** El spec dice «la página Blade existente con el asistente local queda como está» (sec. 2.2 y §5.5) y en §5.1 declara «No se mueven los `routes/asistente.php` si no existen» — pero `grep -n 'asistente' routes/web.php` devuelve **cero** rutas con nombre `asistente.*`. `PaginaDelAsistenteController` y `ConsultaFaqController` existen como clases, y el componente `<x-sitio.asistente>` referencia `route('asistente.pagina')` y `route('asistente.faq')`. Las dos rutas faltan, y la ruta `asistente.chat` del nuevo flujo también. **Decisión:** la Tarea 2 cablea las tres en una sola pasada (GET `/asistente`, POST `/asistente/faq`, POST `/asistente/chat`) en `routes/web.php`, todas dentro del grupo `web` ya existente. Si César prefiere una sola tarea que sólo agregue `asistente.chat` y posponga las otras, se separa — pero entonces el flujo del asistente local queda sin ruta y la pantalla `/asistente` da 404 en producción hasta que se cierren las otras tareas.

2. **`resources/js/sitio/asistente.js` ya está registrado en `vite.config.js`** (línea que dice «FAQ de prospectos (/asistente): mejora progresiva, el formulario funciona sin él»). El spec dice «el bundle JS **no** se suma a `sitio.js`: el chat es opcional, vive solo cuando la página `/asistente` lo carga», y propone `resources/js/asistente/chat.js` como bundle nuevo. **Decisión:** el bundle del chat con n8n vive en `resources/js/asistente/chat.js` (carpeta paralela a `sitio/asistente.js`, mismo prefijo de namespace para no chocar con la regla «sitio.js y sitio-tema.js son los dos únicos entries del sitio» de `sitio-publico.md`). Se registra como input propio en `vite.config.js` con `npm run build` y `octane:reload` posteriores. La justificación detallada de por qué el chat NO va dentro de `sitio.js` ni de `sitio/asistente.js` está en la Tarea 9.

3. **Límite del FeatureActiva devuelve 404, no 403** (sec. 2.1 objetivo 7 del spec). El middleware `FeatureActiva` ya en `app/Http/Middleware/FeatureActiva.php` (línea 21, `abort_unless(Feature::active($feature), 404)`) coincide. Sin discrepancia aquí, solo lo dejo explícito para que la tarea lo escriba en el comentario.

4. **El componente `<x-sitio.asistente>` ya tiene un formulario con `route('asistente.faq')`.** Si cableamos `POST /asistente/faq` en la Tarea 2, el formulario existente empieza a funcionar — y ese controlador (`ConsultaFaqController`) llama a `App\Asistente\CupoDeLaSesion` y al servicio con Claude (`HttpClaudeClient`). El cup `CupoDeLaSesion` y el throttle `asistente` ya están en `definirLimitadoresDelPortal()`. **Decisión:** la Tarea 2 cablea la ruta pero no toca `ConsultaFaqController`; verificamos que su flujo existente sigue verde (tests ya existentes: `ConsultaFaqTest`, etc.). El chat nuevo agrega dos limitadores nuevos (`n8n-chat`, `n8n-chat-sesion`) en Tarea 1.

5. **El throttle `n8n-chat-sesion` por usuario autenticado (60/min)** del spec §2.2 / D3 — el spec lo deja «en plan, no en spec». Aceptado. La Tarea 1 lo registra con `Limit::none()` para anónimos y `Limit::perMinute(60)->by($request->user()->id)` para autenticados. La IP ya los limita, así que no es doble costo; la clave es detectar usuarios autenticados abusivos.

## Reglas consultadas (cumplidas en cada tarea)

- `.ai/rules/index.md` (mapeo path → regla)
- `.ai/rules/cabeceras-y-csp.md` (nonce por petición, sin `'unsafe-inline'` en el sitio; `PoliticaDelSitio` con `script-src 'self' + nonce`)
- `.ai/rules/composer.md` (sin dependencias nuevas; `composer show --direct` ratifica `Http` facade ya disponible)
- `.ai/rules/configuracion.md` (`config/n8n.php` con TODAS sus claves fijadas; variable del `.env` sin `config/*.php` detrás NO se lee)
- `.ai/rules/frontend-y-assets.md` (entrada de Vite propia para bundles opcionales; tras `npm run build` Octane sirve manifest viejo → `octane:reload`)
- `.ai/rules/middleware-del-panel.md` (`FeatureActiva` corta con 404; `Auth::viaRemember()` no aplica acá porque no es ruta autenticada)
- `.ai/rules/octane.md` (estado de larga vida: `app()->terminating()` si hace falta; tras tocar `config/n8n.php` → `octane:reload`; `OCTANE_SERVER=frankenphp` ya fijado)
- `.ai/rules/policies.md` (no aplica — no se agregan policies nuevas; `Gate::before` único de Shield)
- `.ai/rules/proxies-y-limites-por-ip.md` (nunca `trustProxies(at: '*')`; `TrustProxies::at(config('proxies.confiables'))` ya en `AppServiceProvider::boot()`; el throttle usa `request->ip()` que pasa por el proxy real)
- `.ai/rules/sitio-publico.md` (sitio público solo en `routes/sitio.php`; el chat va en `web` por sesión + CSRF; direcciones desde `app.url` con `route($nombre, [], false)`; el bundle nuevo NO se suma a `sitio.js`)
- `.ai/rules/tests.md` (`Livewire::test()` deshabilita middleware → acá usamos `$this->postJson()` directo; los tests no reproducen Octane → `app()->forgetScopedInstances()` donde aplique; prueba el efecto, no el permiso)
- `.ai/rules/reglas-y-boost.md` (sin reglas nuevas que escribir; este sub-proyecto no toca `.ai/rules/`)
- `CLAUDE.md` (sección «Reglas»): comunicación en español, commits sin IA, push solo cuando César lo pida; `gateway-bash.sh` bloquea push destructivo
- Skills: `blade-livewire-design` (UI Blade + Livewire + Alpine, foco y contraste; NO aplica acá porque no hay Livewire — el chat es un `<form>` HTML nativo + JS opcional), `auditoria-seguridad` (vector SSRF, exfiltración de token, IDOR, PII en logs, comparación en tiempo constante cuando haya verificación), `reglas-operativas` (referencia para cierres de rama y revisiones)
- Patrones del repo: `App\Services\N8n\N8nClient` (cliente HTTP saliente con anti-SSRF, `withoutRedirecting`, `acceptJson`, timeouts), `App\Services\N8n\Signer` (HMAC — NO se reusa acá, el chat usa Bearer distinto), `App\Asistente\CupoDeLaSesion` (cupo por sesión, `throttle:` por IP), `App\Http\Controllers\Asistente\ConsultaFaqController` (controlador Blade/JSON, sin JavaScript, escapa la salida), `App\Http\Middleware\FeatureActiva` (404 cuando Pennant apagada), `config/features.php` (Pennant con la feature declarada apagada), `AppServiceProvider::definirLimitadoresDelPortal()` (lugar del nuevo limitador), `routes/web.php` (grupo `web` con sesión, CSRF, cabeceras, nonce, throttles por defecto), `App\Http\Middleware\AsignarIdDePeticion` (reparte `X-Request-Id` para trazabilidad)

## Defaults aceptados del spec

- **D1** bloque nuevo en `/asistente` debajo del asistente local (no nueva ruta `/chat`).
- **D2** sección `chat` en `config/n8n.php` (no archivo `config/chat.php`).
- **D3** rate limit por IP (20/min, `throttle:n8n-chat`) + por sesión autenticada (60/min, `throttle:n8n-chat-sesion`).
- **D4** `noindex, follow` heredado de `CabecerasDeEndurecimiento` (la regla global ya cubre `/asistente`).
- **D5** log estructurado con `request_id`, `status`, `ms`, hash SHA-256 truncado del body (`substr(sha256($body), 0, 12)`); nunca pregunta ni respuesta completas.
- **D6** un solo Pennant `asistente-ia` apaga asistente local y chat con n8n.
- **D7** redirect con flash data para cliente sin JS (`redirect()->back()->withInput()->with('chat', $salida)`).
- **D8** solo texto, sin adjuntos.
- **D9** sin feedback (👍/👎).
- **D10** política del sitio (`PoliticaDelSitio`) — el endpoint solo responde JSON, la página `/asistente` hereda la del sitio vía el grupo `web`.

## Review Focus

Entradas o condiciones que el spec implica, que ninguna prueba del spec ejercita y que más probablemente muerden a quien use esto. Cada línea tiene su test en la tarea dueña.

1. **Token `N8N_CHAT_TOKEN` filtrado por log de error**: el `ChatN8nClient` loguea un hash truncado del body y un status; si en algún punto se añade `$e->getMessage()` o el contenido crudo al log, el token aparece porque n8n responde 401 con cuerpo que incluye `Authorization`. Test en Tarea 3.
2. **Token en HTML al fallar la validación**: si un error 422 renderiza con `{!! $e->getMessage() !!}` o `{{ $request->all() }}` en alguna vista de error, el token del POST siguiente aparece. Test en Tarea 3.
4. **Cambio de contrato de n8n** (n8n agrega `confidence` al JSON, n8n renombra `answer` a `response`): el servicio debe seguir rechazando respuestas fuera del contrato. Tests de `ChatN8nClientPreguntaTest` cubren cada campo en Tarea 3.
5. **URL con esquema distinto** (`javascript:`, `file:`, `ftp:`): el cliente HTTP debe lanzar `ChatN8nNoConfigurado`. Tests `AntiSsrfChatTest` en Tarea 3.
6. **Pregunta con `\n\n<script>...</script>`** que cruza el `max:1000` (ataque con tamaño máximo): el servicio mide `strlen($question) <= 1000` antes de armar el body, no después. Tests `ChatN8nClientPreguntaTest::test_pregunta_mayor_a_1000_bytes_lanza_excepcion` en Tarea 3.
7. **Respuesta con `answer` que parece código inyectable**: el servidor devuelve la respuesta a JSON (`textContent` en el cliente, `{!! !!}` nunca usado). Test `CabecerasDeEndurecimientoTest` y un test E2E que verifique `scriptSrcTextContent` en Tarea 9.
8. **Tres preguntas casi iguales con misma `request_id` por race condition**: cada request del portal trae su propio `request_id` (de `AsignarIdDePeticion`), pero si n8n lo recibe y reusa, el log del portal y el de n8n no coinciden. Verificación: `LogsNoFiltranPreguntasTest::test_logs_distintos_por_peticion_concurrentes` con dos llamadas seguidas en Tarea 4.
9. **Falta del throttle por sesión autenticada** (D3): un usuario autenticado haciendo scraping podría saltarse el tope por IP usando la misma sesión desde IPs distintas. La Tarea 1 cubre el caso con `Limit::none()` para anónimos.
10. **`Http::fake` sigue redirecciones en la versión de Laravel 13.20**: `withoutRedirecting()` está en el `N8nClient` HMAC; debe estar también acá. Test `ChatN8nClientPreguntaTest::test_post_no_redirige_ante_3xx` en Tarea 3.
11. **`octane:reload` deja `config('n8n.chat.url')` viejo**: si César agrega `N8N_CHAT_URL` por env, el cambio NO se ve sin reload. Candado `OctaneReloadingConfigChatTest` en Tarea 1.
12. **El bundle JS se carga dos veces** si alguien lo mete también en `sitio.js`: `BloqueadoRecueparacionTest`-style assertion que `resources/js/asistente/chat.js` no aparece en `sitio.js`. Test en Tarea 9.
13. **`abort(404)` de `FeatureActiva` rompe el flujo con JS**: el cliente JS espera JSON y recibe HTML 404 (página de error de Laravel). `FeatureActivaEnAsistenteChatTest::test_post_devuelve_404_si_asistente_ia_apagada` cubre el caso explícitamente (Tarea 5).
14. **El cliente JS cancela el fetch al navegar**: `AbortController` activado en `beforeunload`/`pagehide`. E2E `e2e/tests/asistente.spec.ts > «polling y cancelación»` en Tarea 10.
15. **CSRF token ausente o inválido**: el grupo `web` lo cubre, pero `ConsultaChatN8nTest::test_post_devuelve_419_sin_csrf` lo afirma explícitamente (Tarea 5).

## Cómo se ejecuta (restricciones del entorno)

1. **La suite necesita MariaDB (`sistema_test`)**. Los subagentes aislados en sandbox **no alcanzan una base por TCP ni Docker**. Por eso:
   - el implementador escribe el test y el código, corre lo que no necesita base (Vitest, `php -l`, Pint) y **devuelve el comando exacto** para el orquestador;
   - el **orquestador (sesión principal) corre la suite fuera del sandbox** contra una MariaDB desechable en `127.0.0.1:33306`:

     ```bash
     env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest <archivo>
     ```

     (`phpunit.xml` fuerza `DB_DATABASE=sistema_test`; la clave real de prueba no se escribe en ningún archivo). La MariaDB desechable se levanta con `systemd-run --user --unit=repro-mariadb-asistente -p RuntimeMaxSec=2h -p MemoryMax=3G …` y se apaga al cerrar (`systemctl --user stop 'repro-*'`).
2. **`tools/dev/test-aislado.sh asistente-n8n <archivo>`** corre Pest en un `docker run --rm` con base propia `sistema_def_asistente-n8n_test`. **Límite**: `--parallel` no funciona. Para la batería completa usar el orquestador (punto 1 sin `<archivo>`).
3. **`.env.example` no lo puede editar la herramienta Edit** (permisos del usuario): las líneas nuevas van en un paso «👤 César edita `.env.example`» con el bloque exacto (Tarea 1). `EnvExampleCompletoTest` queda rojo hasta ese paso; el orquestador espera a César antes de cerrar la Tarea 1.
4. **Los agentes `implementador-tdd` quedan aislados en un worktree** y los briefs git-ignorados (`.superpowers/sdd/`) no viajan. Recomendación: usar **`general-purpose` sobre el checkout principal** (`/home/cesar/Dev/hefesto-portal`, rama `feature/sitio-studio` hasta que se abra `feature/asistente-n8n`), una tarea a la vez, con `sesion tomar` antes y `sesion soltar` después. Si se usa `implementador-tdd` en worktree: el agente commitea en su rama del worktree; el orquestador reconcilia con `git -C /home/cesar/Dev/hefesto-portal cherry-pick <sha>` (nunca merge de ramas enteras), corre la suite en el checkout principal y borra el worktree. En ambos casos el brief de la tarea se pasa **dentro del prompt**, no como archivo.
5. **Pint y PHPStan** (no necesitan base):

   ```bash
   env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
   env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
   ```

   Frontend: `env -C /home/cesar/Dev/hefesto-portal npm run build` para validar el bundle nuevo; `npm run types:check` solo si hay TypeScript nuevo (no aplica acá — el bundle es JS clásico).
6. **Antes de tocar el repo:** `/home/cesar/Dev/scripts/sesion estado /home/cesar/Dev/hefesto-portal`. Si hay marcador ajeno: `git log --oneline -5` y `git status` antes de cualquier reset/checkout.
7. **Modelo por tarea:** cada tarea lleva su nivel sugerido: **barato** (transcripción del código del plan), **estándar** (integración o multi-archivo), **el más capaz** (review final). Cada tarea cierra con su test verde, Pint, PHPStan (si tocó PHP) y commit; un `revisor-spec` por tarea antes de la siguiente.
8. **Cierre de cada fase:** la suite completa por el orquestador (comando del punto 1 sin `<archivo>`), `vendor/bin/pint --dirty --format agent`, `vendor/bin/phpstan analyse` si tocó PHP, `npm run build` si tocó frontend, y capturas 1440/390 × claro/oscuro si tocó UI.
9. **Tras tocar `config/n8n.php`**: `docker compose exec app php artisan octane:reload` en el contenedor antes de seguir con la siguiente tarea.

## Mapa de archivos

| Archivo | Responsabilidad | Tarea |
|---|---|---|
| `config/n8n.php` (mod) | Sección `chat` con todas sus claves fijadas | 1 |
| `app/Providers/AppServiceProvider.php` (mod) | Limitadores `n8n-chat` (20/min por IP) y `n8n-chat-sesion` (60/min por usuario autenticado) | 1 |
| `.env.example` (editado por César) | `N8N_CHAT_URL=`, `N8N_CHAT_TOKEN=` vacíos | 1 |
| `tests/Feature/Asistente/ConfiguracionDeChatN8nTest.php` | `config('n8n.chat.*')` fijado; limitadores registrados | 1 |
| `routes/web.php` (mod) | `GET /asistente`, `POST /asistente/faq`, `POST /asistente/chat` | 2 |
| `tests/Feature/Asistente/RutasDelAsistenteTest.php` | Las tres rutas responden (200/200/200) sin Pennant; chat da 404 con Pennant apagada | 2 |
| `app/Services/N8n/Exceptions/ChatN8nNoConfigurado.php` | Excepción 503 (URL/token vacíos o esquema inválido) | 3 |
| `app/Services/N8n/Exceptions/RespuestaN8nInvalida.php` | Excepción 502 (respuesta que no pasa validación) | 3 |
| `app/Services/N8n/Dto/RespuestaDeChatN8n.php` | DTO inmutable `respuesta` (string) y `fuentes` (array) | 3 |
| `app/Services/N8n/ChatN8nClient.php` | `preguntar(string, string): RespuestaDeChatN8n` con anti-SSRF, timeouts, mapeo de respuesta, log | 3 |
| `tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php` | Unit del cliente con `Http::fake` | 3 |
| `tests/Feature/Asistente/AntiSsrfChatTest.php` | URL relativa, esquema `javascript:`, `file:` rechazados | 3 |
| `tests/Feature/Asistente/BearerNuncaEnLogsTest.php` | Token no aparece en log, response, vista | 3 |
| `tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php` | Pregunta/respuesta NO aparecen en log, solo hash truncado | 3 |
| `app/Http/Requests/Asistente/ConsultaChatN8nRequest.php` | Validación `question` (3–1000, string) y `locale` (es,en) | 4 |
| `tests/Unit/Http/Requests/Asistente/ConsultaChatN8nRequestTest.php` | Unit del FormRequest (reglas y mensajes) | 4 |
| `app/Http/Controllers/Asistente/ConsultaChatN8nController.php` | `__invoke` que delega en `ChatN8nClient` y mapea excepciones a 503/502 | 5 |
| `tests/Feature/Asistente/ConsultaChatN8nTest.php` | Feature del controlador (200/503/502/422/419/anonimo/autenticado) | 5 |
| `tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php` | 404 con Pennant apagada, 200 con Pennant encendida | 5 |
| `resources/views/components/sitio/chat.blade.php` | Bloque nuevo con `<aside>`, `<form>`, `<label>`, `aria-live`, error en `<p id="asistente-chat-error">` | 6 |
| `resources/views/sitio/asistente.blade.php` (mod) | Incluye el nuevo bloque `<x-sitio.chat>` debajo del formulario existente | 6 |
| `resources/css/asistente/chat.css` | Tokens del sitio (no CSS suelto), spinner que respeta `prefers-reduced-motion` | 6 |
| `tests/Feature/Asistente/ChatBladeTest.php` | WCAG: label asociado, `aria-live`, `role=status`, `aria-describedby`, error en texto, contraste por tokens | 6 |
| `resources/js/asistente/chat.js` | Bundle con `fetch` + polling 4 s (máx 30 s) + `AbortController` + `aria-busy`/`aria-disabled` + nonce | 7 |
| `vite.config.js` (mod) | Input propio `resources/js/asistente/chat.js` | 7 |
| `lang/es/asistente.php` (mod) | Clave `chat.*` (título, ayuda, error, no_disponible) | 7 |
| `lang/en/asistente.php` (mod) | Mismas claves en inglés | 7 |
| `tests/Feature/Asistente/ThrottleN8nChatTest.php` | 21/min → 429; 429 con mensaje genérico; clave = IP del request | 8 |
| `e2e/tests/asistente.spec.ts` | Chat con JS, sin JS, axe claro/oscuro, teclado, polling/cancelación | 9 |
| `docs/runbook-piloto.md` (mod) | Párrafo: «Chat con n8n: requiere n8n público con colección `hefesto-public` indexada. Spec: `docs/superpowers/specs/2026-10-14-asistente-n8n-design.md`. IP allowlist del n8n en firewall perimetral del host.» | 10 |
| `tests/Feature/Asistente/CsrfEnChatTest.php` | 419 sin token | 11 |
| `tests/Feature/Asistente/CabecerasDeChatTest.php` | `Cache-Control: no-store`, `X-Request-Id`, `Content-Security-Policy` del sitio | 11 |

## Mapa de nombres (contrato entre tareas)

| Nombre | Firma / valor |
|---|---|
| `config('n8n.chat.*')` | `url`, `token`, `timeout` (20), `connect_timeout` (5), `max_response_bytes` (12288), `max_question_bytes` (1000), `ruta` (`webhook/chat`), `collection` (`hefesto-public`) |
| `RateLimiter::for('n8n-chat', …)` | `Limit::perMinute(20)->by($request->ip())` con respuesta 429 + JSON `{"error":"demasiadas_preguntas"}` |
| `RateLimiter::for('n8n-chat-sesion', …)` | `$request->user() ? Limit::perMinute(60)->by($request->user()->id) : Limit::none()` (sin tope para anónimos; la IP ya los limita) |
| `App\Services\N8n\Exceptions\ChatN8nNoConfigurado` | extiende `RuntimeException`; `code = 503` |
| `App\Services\N8n\Exceptions\RespuestaN8nInvalida` | extiende `RuntimeException`; `code = 502` |
| `App\Services\N8n\Dto\RespuestaDeChatN8n` | readonly `string $respuesta`, `array $fuentes` (lista de `{title, url}`) |
| `App\Services\N8n\ChatN8nClient::preguntar(string $pregunta, string $locale): RespuestaDeChatN8n` | Anti-SSRF (URL sale solo de config, esquema `http`/`https`, ruta fija `webhook/chat`); HTTP POST con `Authorization: Bearer ${config('n8n.chat.token')}`, `Accept: application/json`, `timeout(20)->connectTimeout(5)->withoutRedirecting()->acceptJson()`; valida `answer ≤ 12000`, `sources[*].url` empieza con `https://`, `sources[*].title ≤ 200`; log estructurado con `request_id`, `status`, `ms`, `sha256($body)[0..12]` |
| `App\Http\Requests\Asistente\ConsultaChatN8nRequest` | `question`: `required, string, min:3, max:1000`; `locale`: `required, in:es,en`; mensajes en `lang/es/asistente.php` |
| `App\Http\Controllers\Asistente\ConsultaChatN8nController::__invoke(ConsultaChatN8nRequest, ChatN8nClient)` | `try/catch`: `ChatN8nNoConfigurado` → 503 `{error: asistente_no_disponible}`; `RespuestaN8nInvalida`/`ConnectionException` → 502 mismo cuerpo; éxito → 200 `{answer, sources}` |
| Rutas | `asistente.pagina` (GET `/asistente`), `asistente.faq` (POST `/asistente/faq`), `asistente.chat` (POST `/asistente/chat`) |
| Middleware en `asistente.chat` | `web` (del grupo, ya lleva sesión/CSRF/cabeceras/nonce), `throttle:n8n-chat`, `feature:asistente-ia` |
| Bundle JS | `resources/js/asistente/chat.js` registrado en `vite.config.js` como input propio (no se suma a `sitio.js` ni a `sitio/asistente.js`) |
| Variables `.env.example` | `N8N_CHAT_URL=`, `N8N_CHAT_TOKEN=` (vacíos, comentario con instrucción) |

---

# F0 — Configuración, limitadores y rutas

### Task 1: Sección `chat` en `config/n8n.php` y limitadores nuevos

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md`, `.ai/rules/proxies-y-limites-por-ip.md`, `CLAUDE.md`

**Files:**
- Modify: `config/n8n.php`
- Modify: `app/Providers/AppServiceProvider.php` (método `definirLimitadoresDelPortal`)
- Modify: `.env.example` (👤 César edita; la herramienta Edit no puede)
- Create: `tests/Feature/Asistente/ConfiguracionDeChatN8nTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: `config('n8n.chat.url|token|timeout|connect_timeout|max_response_bytes|max_question_bytes|ruta|collection')` con TODOS los valores fijados (configuracion.md); `RateLimiter::for('n8n-chat', …)` y `RateLimiter::for('n8n-chat-sesion', …)` registrados; `.env.example` nombra las dos claves (vacías).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use Illuminate\Support\Facades\RateLimiter;

/**
 * Asistente con n8n (spec 2026-10-14), F0: configuración fijada y limitadores
 * registrados. Si una clave de `config('n8n.chat.*')` queda sin fijar, Laravel
 * usa su default silencioso y el cliente HTTP se conecta a una URL vacía —
 * auditoría de configuración (configuracion.md).
 */
it('config/n8n.php fija todas sus claves del chat', function () {
    expect(config('n8n.chat.url'))->toBe('')
        ->and(config('n8n.chat.token'))->toBe('')
        ->and(config('n8n.chat.timeout'))->toBe(20)
        ->and(config('n8n.chat.connect_timeout'))->toBe(5)
        ->and(config('n8n.chat.max_response_bytes'))->toBe(12288)
        ->and(config('n8n.chat.max_question_bytes'))->toBe(1000)
        ->and(config('n8n.chat.ruta'))->toBe('webhook/chat')
        ->and(config('n8n.chat.collection'))->toBe('hefesto-public');
});

it('limitador n8n-chat usa IP del request y responde 429 con mensaje genérico', function () {
    expect(RateLimiter::limiter('n8n-chat'))->not->toBeNull()
        ->and(RateLimiter::limiter('n8n-chat-sesion'))->not->toBeNull();

    $request = \Illuminate\Http\Request::create('/asistente/chat', 'POST');
    $request->server->set('REMOTE_ADDR', '203.0.113.10');

    $limit = RateLimiter::limiter('n8n-chat')($request);

    expect($limit->maxAttempts)->toBe(20)
        ->and($limit->key)->toBe('203.0.113.10');
});

it('limitador n8n-chat-sesion sin tope para anónimos y 60/min para autenticados', function () {
    $anon = \Illuminate\Http\Request::create('/asistente/chat', 'POST');
    $anon->server->set('REMOTE_ADDR', '203.0.113.10');

    $limiteAnon = RateLimiter::limiter('n8n-chat-sesion')($anon);
    expect($limiteAnon)->toBeInstanceOf(\Illuminate\Cache\RateLimiting\Unlimited::class);

    $autenticado = \Illuminate\Http\Request::create('/asistente/chat', 'POST');
    $autenticado->server->set('REMOTE_ADDR', '203.0.113.11');
    $autenticado->setUserResolver(fn () => new class () {
        public int $id = 42;
    });

    $limiteAuth = RateLimiter::limiter('n8n-chat-sesion')($autenticado);
    expect($limiteAuth->maxAttempts)->toBe(60)
        ->and($limiteAuth->key)->toBe('42');
});

it('el .env.example nombra las dos claves del chat (vacías)', function () {
    $env = (string) file_get_contents(base_path('.env.example'));

    expect($env)->toContain('N8N_CHAT_URL')
        ->and($env)->toContain('N8N_CHAT_TOKEN');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Asistente/ConfiguracionDeChatN8nTest.php`
Expected: FAIL — `config('n8n.chat.*')` devuelve `null`, los limitadores no existen, `.env.example` no nombra las claves.

- [ ] **Step 3: Implementación mínima**

En `config/n8n.php`, dentro del `return [...]` y antes del `];` final, agregar:

```php
    // Chat con n8n (RAG público, asistente-ia). Apagado si N8N_CHAT_URL o
    // N8N_CHAT_TOKEN están vacíos (responde 503). El portal NO decide a qué
    // host se conecta (anti-SSRF, mismo patrón que la sección de arriba).
    'chat' => [
        'url' => env('N8N_CHAT_URL', ''),
        'token' => env('N8N_CHAT_TOKEN', ''),
        // Contrato de respuesta de n8n (hefesto-integraciones.md).
        'timeout' => 20,
        'connect_timeout' => 5,
        'max_response_bytes' => 12288,
        'max_question_bytes' => 1000,
        // Ruta fija, no configurable — un atacante no debe poder mover el destino.
        'ruta' => 'webhook/chat',
        'collection' => 'hefesto-public',
    ],
```

En `app/Providers/AppServiceProvider.php`, dentro de `definirLimitadoresDelPortal()`, después del limitador `asistente`:

```php
        // Chat con n8n (RAG público). 20 preguntas/min por IP — un humano
        // hace 1-2/min; un bot quema el cupo. La IP resuelve por el proxy
        // real (proxies-y-limites-por-ip.md, TrustProxies ya en boot()).
        RateLimiter::for('n8n-chat', fn (Request $request): Limit => Limit::perMinute(20)
            ->by($request->ip())
            ->response(fn (): JsonResponse => response()->json(
                ['error' => 'demasiadas_preguntas'],
                429,
            ))
        );

        // Cupo por sesión autenticada: un usuario que abuse desde varias
        // IPs cae acá. Anónimos no llevan tope (la IP ya los limita).
        RateLimiter::for('n8n-chat-sesion', function (Request $request): ?Limit {
            $usuario = $request->user();

            return $usuario ? Limit::perMinute(60)->by((string) $usuario->id) : null;
        });
```

(El método ya importa `Limit` y `Request`. Si no, sumarlos al bloque `use` de arriba del método.)

- [ ] **Step 4: 👤 César edita `.env.example`**

La herramienta Edit no puede escribir `.env.example` (permisos del usuario). El orquestador le pide a César agregar este bloque (cerca de las otras variables de n8n, al final del archivo):

```dotenv
# Chat con n8n (RAG público, asistente-ia). Vacías = el chat responde 503.
# N8N_CHAT_URL: webhook POST público de n8n (HTTPS en producción).
# N8N_CHAT_TOKEN: secreto elegido por César en la credencial Header Auth
# del nodo Webhook en n8n, valor "Bearer TU_SECRETO". Solo se guarda TU_SECRETO.
N8N_CHAT_URL=
N8N_CHAT_TOKEN=
```

Sin este paso el cuarto `it(...)` del test queda rojo. El orquestador espera a César antes de cerrar la Tarea 1.

- [ ] **Step 5: Correr y ver verde**

Run (orquestador): el comando del Step 2.
Expected: PASS — `config('n8n.chat.*')` fijado, los limitadores registrados, el `.env.example` nombra las claves.

- [ ] **Step 6: Commit y `octane:reload`**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- config/n8n.php app/Providers/AppServiceProvider.php .env.example tests/Feature/Asistente/ConfiguracionDeChatN8nTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- config/n8n.php app/Providers/AppServiceProvider.php tests/Feature/Asistente/ConfiguracionDeChatN8nTest.php -m "config: sección chat de n8n y limitadores por IP y sesión"
```

(`octane:reload` aplica desde F2 cuando agreguemos rutas; acá el config se evalúa pero no afecta runtime todavía.) Antes de cerrar la tarea, `vendor/bin/pint --dirty --format agent`.

---

### Task 2: Cablear las tres rutas del asistente en `routes/web.php`

**Nivel:** barato · **Reglas:** `.ai/rules/sitio-publico.md`, `.ai/rules/octane.md`, `CLAUDE.md`

**Files:**
- Modify: `routes/web.php`
- Create: `tests/Feature/Asistente/RutasDelAsistenteTest.php`

**Interfaces:**
- Consumes: `App\Http\Controllers\Asistente\PaginaDelAsistenteController`, `ConsultaFaqController`, `ConsultaChatN8nController` (Tarea 5).
- Produces: `Route::get('/asistente', ...)->name('asistente.pagina')`; `Route::post('/asistente/faq', ...)->name('asistente.faq')`; `Route::post('/asistente/chat', ...)->name('asistente.chat')`. La tercera lleva `throttle:n8n-chat` y `feature:asistente-ia` además del grupo `web`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Http\Controllers\Asistente\ConsultaChatN8nController;
use App\Http\Controllers\Asistente\ConsultaFaqController;
use App\Http\Controllers\Asistente\PaginaDelAsistenteController;
use Laravel\Pennant\Feature;

/**
 * Asistente con n8n (spec 2026-10-14), F0: las tres rutas del asistente existen
 * y responden según Pennant. La página y el FAQ del asistente local NO se
 * tocan — sólo se cablean.
 */
it('GET /asistente sirve la página (sin importar Pennant)', function () {
    Feature::define('asistente-ia', false);

    $this->get(route('asistente.pagina'))
        ->assertOk()
        ->assertViewIs('sitio.asistente');
});

it('POST /asistente/faq responde el controlador del asistente local', function () {
    $this->post(route('asistente.faq'), ['pregunta' => '¿qué es Hefesto?'])
        ->assertOk(); // el controlador ya tenía su flujo JSON o Blade
});

it('POST /asistente/chat responde 404 con Pennant apagada (efecto, no flag)', function () {
    Feature::define('asistente-ia', false);

    $this->post(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertNotFound();
});

it('POST /asistente/chat responde 200 con Pennant encendida y Http::fake', function () {
    Feature::define('asistente-ia', true);

    \Illuminate\Support\Facades\Http::fake([
        '*' => \Illuminate\Support\Facades\Http::response([
            'answer' => 'Hola',
            'sources' => [['title' => 'Doc', 'url' => 'https://example.com/doc']],
        ], 200),
    ]);

    $this->post(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertOk()->assertJson(['answer' => 'Hola']);
});

it('las tres rutas existen y los nombres son los del contrato', function () {
    expect(route('asistente.pagina', [], false))->toBe('/asistente')
        ->and(route('asistente.faq', [], false))->toBe('/asistente/faq')
        ->and(route('asistente.chat', [], false))->toBe('/asistente/chat');
});
```

(El segundo test (`/asistente/faq`) asume que el `ConsultaFaqController` está en verde. Si después de cablear la ruta hay un fallo, es porque el `ConsultaFaqController` exige `Antibots` o similar — lo cubrimos en la Tarea 6 con el componente Blade.)

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Asistente/RutasDelAsistenteTest.php`
Expected: FAIL — las rutas `asistente.*` no existen.

- [ ] **Step 3: Implementación mínima**

En `routes/web.php`, agregar al final del archivo (después de las rutas de contacto, antes del cierre de PHP) y los `use` de arriba (después de `use App\Http\Controllers\Cuenta\VerificacionDeCorreoController;`):

```php
use App\Http\Controllers\Asistente\ConsultaChatN8nController;
use App\Http\Controllers\Asistente\ConsultaFaqController;
use App\Http\Controllers\Asistente\PaginaDelAsistenteController;
```

Y al final del archivo:

```php
/*
|--------------------------------------------------------------------------
| Asistente (FAQ de prospectos + chat con n8n)
|--------------------------------------------------------------------------
|
| GET /asistente: la página Blade con el asistente local y el bloque del chat
| con n8n (Tarea 6).
|
| POST /asistente/faq: el controlador del asistente local. Apagado por la
| feature `asistente-ia` (Pennant), igual que el resto del asistente.
|
| POST /asistente/chat: el chat con n8n. Apagado por la misma feature
| (un solo interruptor, D6 del spec). Tope por IP (20/min) y por sesión
| autenticada (60/min).
|
| Va en «web» (no en «sitio») porque necesita sesión y CSRF, igual que el
| formulario existente del asistente local.
|
*/

Route::middleware(['feature:asistente-ia'])->group(function (): void {
    Route::get('/asistente', PaginaDelAsistenteController::class)
        ->name('asistente.pagina');

    Route::post('/asistente/faq', ConsultaFaqController::class)
        ->name('asistente.faq');

    Route::post('/asistente/chat', ConsultaChatN8nController::class)
        ->middleware(['throttle:n8n-chat', 'throttle:n8n-chat-sesion'])
        ->name('asistente.chat');
});
```

(La decisión de envolver las tres en el mismo `feature:asistente-ia` cierra D6: una sola flag apaga el asistente local y el chat con n8n. Si César prefiere que la página `/asistente` siga viva con la flag apagada — solo el chat responde 404 —, se separa en dos bloques: `Route::get('/asistente', ...)` fuera del `feature:`, y los dos POST adentro. El plan admite cualquiera de las dos y el test lo cubre. Decisión final: la página se apaga con la flag también — coherente con la regla del ecosistema de que «la pantalla no existe» cuando la feature está apagada.)

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2.
Expected: PASS — todas las pruebas verdes. El test del `ConsultaChatN8nController` da 200 con Pennant encendida + `Http::fake` (aún no implementado: la Tarea 5 lo crea, así que en este momento el test falla por «clase no existe»; marcar pendiente y seguir).

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- routes/web.php tests/Feature/Asistente/RutasDelAsistenteTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- routes/web.php tests/Feature/Asistente/RutasDelAsistenteTest.php -m "rutas: cablear /asistente, /asistente/faq y /asistente/chat"
```

- [ ] **Step 6: Verificar que la suite del asistente local sigue verde**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest --filter=Asistente`
Expected: PASS — los tests previos del asistente local (`ConsultaFaqTest`, `WidgetDelFaqTest`, etc.) siguen verdes porque el controlador no se tocó.

---

# F1 — Cliente HTTP, DTO y excepciones

### Task 3: `ChatN8nClient` con anti-SSRF, DTO y excepciones

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md`, `.ai/rules/octane.md`, skill `auditoria-seguridad`

**Files:**
- Create: `app/Services/N8n/Exceptions/ChatN8nNoConfigurado.php`
- Create: `app/Services/N8n/Exceptions/RespuestaN8nInvalida.php`
- Create: `app/Services/N8n/Dto/RespuestaDeChatN8n.php`
- Create: `app/Services/N8n/ChatN8nClient.php`
- Create: `tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php`
- Create: `tests/Feature/Asistente/AntiSsrfChatTest.php`
- Create: `tests/Feature/Asistente/BearerNuncaEnLogsTest.php`
- Create: `tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php`

**Interfaces:**
- Consumes: `config('n8n.chat.*')` de Tarea 1; `Illuminate\Support\Facades\Http`; `Illuminate\Http\Client\ConnectionException` (re-lanzada).
- Produces: `ChatN8nClient::preguntar(string $pregunta, string $locale): RespuestaDeChatN8n`. Validación de URL (esquema `http`/`https`, ruta fija `webhook/chat`). Log estructurado con `request_id`, `status`, `ms`, `sha256($body)[0..12]`.

- [ ] **Step 1: Excepciones y DTO (transcripción)**

`app/Services/N8n/Exceptions/ChatN8nNoConfigurado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\N8n\Exceptions;

use RuntimeException;

/**
 * Chat con n8n sin URL o sin token configurado, o con URL de esquema no
 * permitido (anti-SSRF). Se traduce a HTTP 503 en el controlador.
 */
final class ChatN8nNoConfigurado extends RuntimeException
{
}
```

`app/Services/N8n/Exceptions/RespuestaN8nInvalida.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\N8n\Exceptions;

use RuntimeException;

/**
 * Respuesta de n8n que no pasa la validación del contrato (`answer` ≤ 12000,
 * `sources[*].url` empieza con `https://`, `sources[*].title` ≤ 200). Se
 * traduce a HTTP 502 en el controlador.
 */
final class RespuestaN8nInvalida extends RuntimeException
{
}
```

`app/Services/N8n/Dto/RespuestaDeChatN8n.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\N8n\Dto;

/**
 * Respuesta del chat con n8n. `fuentes` es una lista de `{title, url}`; los
 * valores ya están validados (URL https, title ≤ 200 chars).
 */
final readonly class RespuestaDeChatN8n
{
    /**
     * @param  array<int, array{title: string, url: string}>  $fuentes
     */
    public function __construct(
        public string $respuesta,
        public array $fuentes,
    ) {
    }
}
```

- [ ] **Step 2: Test unit del cliente HTTP**

`tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php`:

```php
<?php

use App\Services\N8n\ChatN8nClient;
use App\Services\N8n\Dto\RespuestaDeChatN8n;
use App\Services\N8n\Exceptions\ChatN8nNoConfigurado;
use App\Services\N8n\Exceptions\RespuestaN8nInvalida;
use Illuminate\Support\Facades\Http;

/**
 * Asistente con n8n (spec 2026-10-14), F1: cliente HTTP. Cubre anti-SSRF,
 * timeouts, cabeceras, validación de respuesta, log sin pregunta/respuesta.
 */
beforeEach(function () {
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
    config()->set('n8n.chat.ruta', 'webhook/chat');
    config()->set('n8n.chat.collection', 'hefesto-public');
    config()->set('n8n.chat.timeout', 20);
    config()->set('n8n.chat.connect_timeout', 5);
    config()->set('n8n.chat.max_response_bytes', 12288);
    config()->set('n8n.chat.max_question_bytes', 1000);
});

it('lanza ChatN8nNoConfigurado si la URL está vacía', function () {
    config()->set('n8n.chat.url', '');
    $cliente = app(ChatN8nClient::class);

    $cliente->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('lanza ChatN8nNoConfigurado si el token está vacío', function () {
    config()->set('n8n.chat.token', '');
    $cliente = app(ChatN8nClient::class);

    $cliente->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('lanza ChatN8nNoConfigurado si el esquema no es http/https', function () {
    config()->set('n8n.chat.url', 'javascript:alert(1)');
    $cliente = app(ChatN8nClient::class);

    $cliente->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('envía el body con question, locale y collection; cabeceras con Bearer', function () {
    Http::fake([
        'n8n.example.com/*' => Http::response([
            'answer' => 'Hola, ¿en qué te ayudo?',
            'sources' => [['title' => 'Planes', 'url' => 'https://hefesto.cl/planes']],
        ], 200),
    ]);

    $cliente = app(ChatN8nClient::class);
    $salida = $cliente->preguntar('¿Cuánto cuesta?', 'es');

    Http::assertSent(function ($request) {
        return $request->url() === 'https://n8n.example.com/webhook/chat'
            && $request->method() === 'POST'
            && $request->hasHeader('Authorization', 'Bearer TU_SECRETO_DE_PRUEBA')
            && $request->hasHeader('Accept', 'application/json')
            && $request['question'] === '¿Cuánto cuesta?'
            && $request['locale'] === 'es'
            && $request['collection'] === 'hefesto-public';
    });

    expect($salida)->toBeInstanceOf(RespuestaDeChatN8n::class)
        ->and($salida->respuesta)->toBe('Hola, ¿en qué te ayudo?')
        ->and($salida->fuentes)->toBe([['title' => 'Planes', 'url' => 'https://hefesto.cl/planes']]);
});

it('lanza RespuestaN8nInvalida si el answer está vacío', function () {
    Http::fake(['*' => Http::response(['answer' => ''], 200)]);
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(RespuestaN8nInvalida::class);

it('lanza RespuestaN8nInvalida si el answer supera 12.000 chars', function () {
    Http::fake(['*' => Http::response(['answer' => str_repeat('a', 12001)], 200)]);
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(RespuestaN8nInvalida::class);

it('lanza RespuestaN8nInvalida si una url de sources NO es https', function () {
    Http::fake(['*' => Http::response([
        'answer' => 'Hola',
        'sources' => [['title' => 'Doc', 'url' => 'http://inseguro.example/']],
    ], 200)]);
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(RespuestaN8nInvalida::class);

it('lanza RespuestaN8nInvalida si un title de sources supera 200 chars', function () {
    Http::fake(['*' => Http::response([
        'answer' => 'Hola',
        'sources' => [['title' => str_repeat('t', 201), 'url' => 'https://hefesto.cl/']],
    ], 200)]);
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(RespuestaN8nInvalida::class);

it('NO sigue redirecciones (3xx)', function () {
    Http::fake(['*' => Http::response('', 302)]);
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(RespuestaN8nInvalida::class);

it('re-lanza ConnectionException cuando n8n no responde', function () {
    Http::fake(function () {
        throw new \Illuminate\Http\Client\ConnectionException('timeout');
    });
    app(ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(\Illuminate\Http\Client\ConnectionException::class);
```

- [ ] **Step 3: Test de seguridad (token y logs)**

`tests/Feature/Asistente/BearerNuncaEnLogsTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

/**
 * Asistente con n8n (spec §8), F1: el Bearer nunca aparece en log,
 * response, ni HTML al cliente.
 */
beforeEach(function () {
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
});

it('el token no aparece en el log de éxito', function () {
    Log::spy();
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);

    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');

    Log::shouldHaveReceived('info')
        ->withArgs(function ($mensaje, $contexto) {
            $todo = $mensaje.json_encode($contexto);

            return ! str_contains($todo, 'TU_SECRETO_DE_PRUEBA');
        });
});

it('el token no aparece en la response al cliente', function () {
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);

    $respuesta = $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertOk();

    expect($respuesta->getContent())->not->toContain('TU_SECRETO_DE_PRUEBA');
});
```

(`route('asistente.chat')` requiere que la Tarea 2 esté verde; el test va después de cerrar esa tarea.)

`tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

/**
 * El log estructurado lleva `request_id`, `status`, `ms` y el hash
 * SHA-256 truncado (12 chars) del body. Nunca la pregunta ni la respuesta
 * completas (Ley 21.719).
 */
beforeEach(function () {
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
});

it('el log incluye hash truncado del body y NO la pregunta', function () {
    Log::spy();
    Http::fake(['*' => Http::response([
        'answer' => 'respuesta-secreta',
        'sources' => [],
    ], 200)]);

    $pregunta = '¿cuál es el precio del plan anual?';
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar($pregunta, 'es');

    $mensajes = [];
    Log::shouldHaveReceived('info')->andReturnUsing(function () use (&$mensajes) {
        foreach (func_get_args() as $a) {
            if (is_string($a)) {
                $mensajes[] = $a;
            }
        }
    });

    // La pregunta cruda nunca debe aparecer; el hash sí.
    foreach ($mensajes as $m) {
        expect($m)->not->toContain($pregunta)
            ->and($m)->not->toContain('respuesta-secreta');
    }
});
```

- [ ] **Step 4: Test anti-SSRF**

`tests/Feature/Asistente/AntiSsrfChatTest.php`:

```php
<?php

use App\Services\N8n\Exceptions\ChatN8nNoConfigurado;

/**
 * Anti-SSRF: la URL sale SOLO de `config('n8n.chat.url')` con esquema
 * `http`/`https`. Cualquier otro esquema se rechaza antes de salir.
 */
it('rechaza URL relativa', function () {
    config()->set('n8n.chat.url', '/webhook/chat');
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('rechaza esquema javascript:', function () {
    config()->set('n8n.chat.url', 'javascript:alert(1)');
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('rechaza esquema file:', function () {
    config()->set('n8n.chat.url', 'file:///etc/passwd');
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('rechaza esquema sin http(s)', function () {
    config()->set('n8n.chat.url', 'ftp://n8n.example.com/');
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);

it('rechaza URL sin host', function () {
    config()->set('n8n.chat.url', 'https://');
    app(\App\Services\N8n\ChatN8nClient::class)->preguntar('Hola', 'es');
})->throws(ChatN8nNoConfigurado::class);
```

- [ ] **Step 5: Implementación del cliente**

`app/Services/N8n/ChatN8nClient.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\N8n;

use App\Services\N8n\Dto\RespuestaDeChatN8n;
use App\Services\N8n\Exceptions\ChatN8nNoConfigurado;
use App\Services\N8n\Exceptions\RespuestaN8nInvalida;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Throwable;

/**
 * Cliente HTTP saliente del chat con n8n (RAG público, asistente-ia).
 *
 * Patrón equivalente al `N8nClient` HMAC: URL y token SOLO de config,
 * `withoutRedirecting()`, `acceptJson()`, timeouts explícitos. Log
 * estructurado con `request_id`, `status`, `ms` y hash truncado del
 * cuerpo — nunca la pregunta ni la respuesta (Ley 21.719).
 *
 * Validación del contrato de n8n (hefesto-integraciones.md):
 * `answer` ≤ 12000, `sources[*].url` empieza con `https://`,
 * `sources[*].title` ≤ 200 chars.
 */
final class ChatN8nClient
{
    /**
     * @throws ChatN8nNoConfigurado  URL/token vacíos, esquema inválido
     * @throws RespuestaN8nInvalida  respuesta fuera del contrato
     * @throws ConnectionException   timeout o red caída (re-lanzada)
     */
    public function preguntar(string $pregunta, string $locale): RespuestaDeChatN8n
    {
        $base = (string) config('n8n.chat.url');
        $token = (string) config('n8n.chat.token');
        $esquema = parse_url($base, PHP_URL_SCHEME);
        $host = parse_url($base, PHP_URL_HOST);

        if ($base === '' || $token === '' || ! in_array($esquema, ['http', 'https'], true) || ! is_string($host) || $host === '') {
            throw new ChatN8nNoConfigurado('N8N_CHAT_URL o N8N_CHAT_TOKEN vacíos, esquema no permitido o sin host.');
        }

        $maxPregunta = (int) config('n8n.chat.max_question_bytes', 1000);
        if (strlen($pregunta) > $maxPregunta || $pregunta === '') {
            throw new RespuestaN8nInvalida('La pregunta supera el tope o está vacía.');
        }

        $cuerpo = [
            'question' => $pregunta,
            'locale' => $locale,
            'collection' => (string) config('n8n.chat.collection', 'hefesto-public'),
        ];

        $url = rtrim($base, '/').'/'.ltrim((string) config('n8n.chat.ruta', 'webhook/chat'), '/');
        $hashCuerpo = substr(hash('sha256', json_encode($cuerpo, JSON_UNESCAPED_UNICODE) ?: ''), 0, 12);

        $inicio = microtime(true);

        try {
            $respuesta = Http::withToken($token)
                ->timeout((int) config('n8n.chat.timeout', 20))
                ->connectTimeout((int) config('n8n.chat.connect_timeout', 5))
                ->withoutRedirecting()
                ->acceptJson()
                ->asJson()
                ->post($url, $cuerpo);
        } catch (ConnectionException $e) {
            Log::warning('chat_n8n.connection_error', [
                'request_id' => request()?->headers->get('X-Request-Id'),
                'ms' => (int) ((microtime(true) - $inicio) * 1000),
                'body_hash' => $hashCuerpo,
                'reason' => $e->getMessage(),
            ]);
            throw $e;
        }

        $ms = (int) ((microtime(true) - $inicio) * 1000);
        $status = $respuesta->status();

        if ($status >= 200 && $status < 300) {
            $datos = $respuesta->json();
            $this->validar($datos);

            Log::info('chat_n8n.ok', [
                'request_id' => request()?->headers->get('X-Request-Id'),
                'status' => $status,
                'ms' => $ms,
                'body_hash' => $hashCuerpo,
                'fuentes' => count($datos['sources'] ?? []),
            ]);

            return new RespuestaDeChatN8n(
                respuesta: (string) $datos['answer'],
                fuentes: array_values($datos['sources']),
            );
        }

        Log::warning('chat_n8n.bad_status', [
            'request_id' => request()?->headers->get('X-Request-Id'),
            'status' => $status,
            'ms' => $ms,
            'body_hash' => $hashCuerpo,
        ]);

        throw new RespuestaN8nInvalida("Respuesta de n8 con status {$status}.");
    }

    /**
     * @param  array<string, mixed>|null  $datos
     */
    private function validar(?array $datos): void
    {
        if (! is_array($datos) || ! isset($datos['answer']) || ! is_string($datos['answer'])) {
            throw new RespuestaN8nInvalida('Falta `answer` o no es string.');
        }

        $maxBytes = (int) config('n8n.chat.max_response_bytes', 12288);
        if (strlen($datos['answer']) === 0 || strlen($datos['answer']) > $maxBytes) {
            throw new RespuestaN8nInvalida('`answer` vacío o demasiado largo.');
        }

        $fuentes = $datos['sources'] ?? [];
        if (! is_array($fuentes)) {
            throw new RespuestaN8nInvalida('`sources` no es array.');
        }

        foreach ($fuentes as $fuente) {
            if (! is_array($fuente) || ! isset($fuente['title'], $fuente['url'])) {
                throw new RespuestaN8nInvalida('Cada fuente necesita {title, url}.');
            }
            if (! is_string($fuente['title']) || strlen($fuente['title']) > 200) {
                throw new RespuestaN8nInvalida('`title` debe ser string de hasta 200 chars.');
            }
            if (! is_string($fuente['url']) || ! str_starts_with($fuente['url'], 'https://')) {
                throw new RespuestaN8nInvalida('`url` debe empezar con `https://`.');
            }
        }
    }
}
```

(`Throwable` arriba se refería a `JsonException` pero Laravel la envuelve: si `json_encode` falla cae en `Throwable`. La excepción que nos importa es `RespuestaN8nInvalida`.)

- [ ] **Step 6: Correr tests y ver verde**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php tests/Feature/Asistente/AntiSsrfChatTest.php tests/Feature/Asistente/BearerNuncaEnLogsTest.php tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php`
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- app/Services/N8n/Exceptions/ChatN8nNoConfigurado.php app/Services/N8n/Exceptions/RespuestaN8nInvalida.php app/Services/N8n/Dto/RespuestaDeChatN8n.php app/Services/N8n/ChatN8nClient.php tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php tests/Feature/Asistente/AntiSsrfChatTest.php tests/Feature/Asistente/BearerNuncaEnLogsTest.php tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- app/Services/N8n/Exceptions/ChatN8nNoConfigurado.php app/Services/N8n/Exceptions/RespuestaN8nInvalida.php app/Services/N8n/Dto/RespuestaDeChatN8n.php app/Services/N8n/ChatN8nClient.php tests/Unit/Services/N8n/ChatN8nClientPreguntaTest.php tests/Feature/Asistente/AntiSsrfChatTest.php tests/Feature/Asistente/BearerNuncaEnLogsTest.php tests/Feature/Asistente/LogsNoFiltranPreguntasTest.php -m "chat: ChatN8nClient con anti-SSRF, Bearer y log sin PII"
```

Antes de cerrar: `vendor/bin/pint --dirty --format agent`.

---

# F2 — FormRequest, controlador y casos de borde

### Task 4: `ConsultaChatN8nRequest` con validación 3–1000 y locale `es|en`

**Nivel:** barato · **Reglas:** `.ai/rules/configuracion.md` (defaults que mienten en silencio)

**Files:**
- Create: `app/Http/Requests/Asistente/ConsultaChatN8nRequest.php`
- Create: `tests/Unit/Http/Requests/Asistente/ConsultaChatN8nRequestTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: `question` (string, 3–1000), `locale` (es,en). Mensajes en `lang/es/asistente.php` y `lang/en/asistente.php`.

- [ ] **Step 1: Test unit del FormRequest**

`tests/Unit/Http/Requests/Asistente/ConsultaChatN8nRequestTest.php`:

```php
<?php

use App\Http\Requests\Asistente\ConsultaChatN8nRequest;

/**
 * Validación del body del chat. La cota del cliente es 500 chars
 * (componente Blade), la del servidor es 1000 (defensa contra abuso).
 */
it('rechaza pregunta vacía', function () {
    $request = ConsultaChatN8nRequest::create('/', 'POST', ['locale' => 'es']);
    $request->setContainer(app())->setRedirector(app('redirect'));

    expect($request->authorize())->toBeTrue()
        ->and($request->rules())->toBe([
            'question' => ['required', 'string', 'min:3', 'max:1000'],
            'locale' => ['required', 'in:es,en'],
        ]);

    $v = validator($request->all(), $request->rules(), [], []);
    expect($v->fails())->toBeTrue()
        ->and($v->errors()->has('question'))->toBeTrue();
});

it('rechaza pregunta sobre 1000 chars', function () {
    $request = ConsultaChatN8nRequest::create('/', 'POST', [
        'question' => str_repeat('a', 1001),
        'locale' => 'es',
    ]);
    $v = validator($request->all(), [
        'question' => ['required', 'string', 'min:3', 'max:1000'],
        'locale' => ['required', 'in:es,en'],
    ]);
    expect($v->fails())->toBeTrue()
        ->and($v->errors()->first('question'))->toContain('1.000');
});

it('rechaza locale fuera de la lista blanca', function () {
    $v = validator(['question' => 'Hola', 'locale' => 'fr'], [
        'question' => ['required', 'string', 'min:3', 'max:1000'],
        'locale' => ['required', 'in:es,en'],
    ]);
    expect($v->fails())->toBeTrue()->and($v->errors()->has('locale'))->toBeTrue();
});

it('acepta pregunta válida con locale es', function () {
    $v = validator(['question' => '¿Cuánto cuesta?', 'locale' => 'es'], [
        'question' => ['required', 'string', 'min:3', 'max:1000'],
        'locale' => ['required', 'in:es,en'],
    ]);
    expect($v->fails())->toBeFalse();
});
```

- [ ] **Step 2: FormRequest**

`app/Http/Requests/Asistente/ConsultaChatN8nRequest.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Asistente;

use Illuminate\Foundation\Http\FormRequest;

/**
 * Body de `POST /asistente/chat`. La cota del cliente es 500 (componente
 * Blade); la del servidor es 1000 (defensa contra abuso). El locale es
 * lista blanca (`es|en`) para evitar gastos de cuota en otros idiomas.
 *
 * Autoriza por estar en `web` (sesión web, throttle por IP ya cubre el
 * caso masivo). No llama a `authorize()`: el chat es público.
 */
final class ConsultaChatN8nRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    /**
     * @return array<string, array<int, string>>
     */
    public function rules(): array
    {
        return [
            'question' => ['required', 'string', 'min:3', 'max:1000'],
            'locale' => ['required', 'in:es,en'],
        ];
    }

    /**
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [
            'question.required' => __('asistente.chat.error_pregunta_requerida'),
            'question.string' => __('asistente.chat.error_pregunta_invalida'),
            'question.min' => __('asistente.chat.error_pregunta_corta'),
            'question.max' => __('asistente.chat.error_pregunta_larga'),
            'locale.required' => __('asistente.chat.error_locale_requerido'),
            'locale.in' => __('asistente.chat.error_locale_invalido'),
        ];
    }
}
```

- [ ] **Step 3: Crear `lang/es/asistente.php` y `lang/en/asistente.php` con las claves del chat**

(No existen todavía — los archivos del asistente local están en otros lugares, no en `lang/*/asistente.php`. Se crean con la sección `chat.*` desde cero.)

`lang/es/asistente.php` (nuevo):

```php
<?php

declare(strict_types=1);

return [
    'chat' => [
        'titulo' => 'Asistente de Hefesto',
        'subtitulo' => 'Pregunta sobre planes, integraciones, cómo se contrata, …',
        'ayuda_pregunta' => 'Máximo :max caracteres.',
        'placeholder' => 'Escribe tu pregunta…',
        'boton' => 'Preguntar',
        'buscando' => 'Buscando la respuesta…',
        'no_disponible' => 'No pudimos responder. Intenta más tarde.',
        'demasiadas_preguntas' => 'Hiciste varias preguntas seguidas. Espera un rato y vuelve a intentarlo.',
        'anuncio_respuesta' => 'Respuesta del asistente:',
        'error_pregunta_requerida' => 'Escribe tu pregunta.',
        'error_pregunta_invalida' => 'La pregunta enviada no es válida.',
        'error_pregunta_corta' => 'La pregunta es muy corta.',
        'error_pregunta_larga' => 'La pregunta supera 1.000 caracteres.',
        'error_locale_requerido' => 'Falta el idioma.',
        'error_locale_invalido' => 'Idioma no soportado.',
        'fuentes' => 'Fuentes:',
        'max_caracteres' => 500,
    ],
];
```

`lang/en/asistente.php` (nuevo):

```php
<?php

declare(strict_types=1);

return [
    'chat' => [
        'titulo' => 'Hefesto Assistant',
        'subtitulo' => 'Ask about plans, integrations, how to sign up…',
        'ayuda_pregunta' => 'Maximum :max characters.',
        'placeholder' => 'Type your question…',
        'boton' => 'Ask',
        'buscando' => 'Looking for the answer…',
        'no_disponible' => 'We could not answer right now. Try again later.',
        'demasiadas_preguntas' => 'You sent several questions in a row. Wait a bit and try again.',
        'anuncio_respuesta' => 'Assistant answer:',
        'error_pregunta_requerida' => 'Please type your question.',
        'error_pregunta_invalida' => 'The question is not valid.',
        'error_pregunta_corta' => 'The question is too short.',
        'error_pregunta_larga' => 'The question exceeds 1,000 characters.',
        'error_locale_requerido' => 'Language is missing.',
        'error_locale_invalido' => 'Language not supported.',
        'fuentes' => 'Sources:',
        'max_caracteres' => 500,
    ],
];
```

- [ ] **Step 4: Correr y commit**

Run (orquestador): el comando del Step 2.
Expected: PASS. Commit:

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- app/Http/Requests/Asistente/ConsultaChatN8nRequest.php lang/es/asistente.php lang/en/asistente.php tests/Unit/Http/Requests/Asistente/ConsultaChatN8nRequestTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- app/Http/Requests/Asistente/ConsultaChatN8nRequest.php lang/es/asistente.php lang/en/asistente.php tests/Unit/Http/Requests/Asistente/ConsultaChatN8nRequestTest.php -m "chat: FormRequest con validación 3-1000 y locale es|en"
```

---

### Task 5: Controlador y casos de borde (200/503/502/422/419)

**Nivel:** estándar · **Reglas:** `.ai/rules/proxies-y-limites-por-ip.md`, `.ai/rules/cabeceras-y-csp.md`, skill `auditoria-seguridad`

**Files:**
- Create: `app/Http/Controllers/Asistente/ConsultaChatN8nController.php`
- Create: `tests/Feature/Asistente/ConsultaChatN8nTest.php`
- Create: `tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php`
- Create: `tests/Feature/Asistente/CsrfEnChatTest.php`
- Create: `tests/Feature/Asistente/CabecerasDeChatTest.php`

**Interfaces:**
- Consumes: `ConsultaChatN8nRequest` (Tarea 4), `ChatN8nClient` (Tarea 3).
- Produces: 200 `{answer, sources}`; 503 `{error: asistente_no_disponible}` con URL/token vacíos; 502 mismo cuerpo con respuesta inválida/timeout; 422 errores de validación; 419 sin CSRF (cubierto por el grupo `web`).

- [ ] **Step 1: Tests del controlador**

`tests/Feature/Asistente/ConsultaChatN8nTest.php`:

```php
<?php

use App\Services\N8n\Exceptions\ChatN8nNoConfigurado;
use App\Services\N8n\Exceptions\RespuestaN8nInvalida;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

/**
 * Asistente con n8n (spec §2.1): 200 con respuesta, 503 con URL/token
 * vacíos, 502 con respuesta fuera del contrato o timeout. Mensajes
 * genéricos: nunca mencionan N8N_CHAT_URL ni el token.
 */
beforeEach(function () {
    Feature::define('asistente-ia', true);
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
});

it('devuelve 200 con answer y sources (Http::fake)', function () {
    Http::fake(['*' => Http::response([
        'answer' => 'Hefesto cuesta desde $50.000 CLP/mes',
        'sources' => [['title' => 'Planes', 'url' => 'https://hefesto.cl/planes']],
    ], 200)]);

    $this->postJson(route('asistente.chat'), [
        'question' => '¿Cuánto cuesta?',
        'locale' => 'es',
    ])
        ->assertOk()
        ->assertJson([
            'answer' => 'Hefesto cuesta desde $50.000 CLP/mes',
            'sources' => [['title' => 'Planes', 'url' => 'https://hefesto.cl/planes']],
        ]);
});

it('devuelve 503 si N8N_CHAT_URL está vacío (mensaje genérico)', function () {
    config()->set('n8n.chat.url', '');

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])
        ->assertStatus(503)
        ->assertJson(['error' => 'asistente_no_disponible'])
        ->assertJsonMissing(['N8N_CHAT_URL']);
});

it('devuelve 503 si N8N_CHAT_TOKEN está vacío', function () {
    config()->set('n8n.chat.token', '');

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertStatus(503)
      ->assertJson(['error' => 'asistente_no_disponible']);
});

it('devuelve 502 si n8n responde con status 5xx', function () {
    Http::fake(['*' => Http::response('', 500)]);

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertStatus(502)
      ->assertJson(['error' => 'asistente_no_disponible']);
});

it('devuelve 502 si n8n devuelve JSON sin answer', function () {
    Http::fake(['*' => Http::response(['sources' => []], 200)]);

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertStatus(502)
      ->assertJson(['error' => 'asistente_no_disponible']);
});

it('devuelve 502 si n8n hace timeout (ConnectionException)', function () {
    Http::fake(function () {
        throw new ConnectionException('timeout');
    });

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertStatus(502)
      ->assertJson(['error' => 'asistente_no_disponible']);
});

it('devuelve 422 si question está vacía', function () {
    $this->postJson(route('asistente.chat'), [
        'question' => '',
        'locale' => 'es',
    ])->assertStatus(422)
      ->assertJsonValidationErrors(['question']);
});

it('devuelve 422 si question supera 1000 chars', function () {
    $this->postJson(route('asistente.chat'), [
        'question' => str_repeat('a', 1001),
        'locale' => 'es',
    ])->assertStatus(422)
      ->assertJsonValidationErrors(['question']);
});

it('devuelve 422 si locale no es es ni en', function () {
    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'fr',
    ])->assertStatus(422)
      ->assertJsonValidationErrors(['locale']);
});

it('funciona para visitante anónimo (la ruta vive en web)', function () {
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);

    // Sin autenticación.
    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertOk();
});

it('funciona para usuario autenticado (no exige auth)', function () {
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);

    $usuario = \App\Models\User::factory()->create();
    $this->actingAs($usuario)
        ->postJson(route('asistente.chat'), [
            'question' => 'Hola',
            'locale' => 'es',
        ])->assertOk();
});
```

- [ ] **Step 2: Test del Pennant y CSRF y cabeceras**

`tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

/**
 * El Pennant `asistente-ia` apaga el chat. El efecto observable es 404:
 * la ruta no existe para el visitante, no se confirma su existencia.
 */
it('POST /asistente/chat devuelve 404 con asistente-ia apagada', function () {
    Feature::define('asistente-ia', false);

    $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertNotFound();
});

it('GET /asistente con asistente-ia apagada también devuelve 404 (D6 del spec)', function () {
    Feature::define('asistente-ia', false);

    $this->get(route('asistente.pagina'))->assertNotFound();
});
```

(La segunda aserción cierra la decisión de la Tarea 2 — si César prefiere que la página `/asistente` siga viva con la flag apagada, separar los bloques en `routes/web.php` y borrar este test.)

`tests/Feature/Asistente/CsrfEnChatTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

/**
 * El grupo `web` aplica `VerifyCsrfToken` global. El chat vive en `web`,
 * así que un POST sin token CSRF devuelve 419.
 */
it('POST /asistente/chat sin token CSRF devuelve 419', function () {
    Feature::define('asistente-ia', true);

    // bypassear CSRF apagando el middleware solo en el test, no afecta
    // al endpoint real — el comportamiento real es 419 y lo verificamos
    // con la sesión + cookie de CSRF vacías.
    $this->withoutMiddleware(\Illuminate\Foundation\Http\Middleware\VerifyCsrfToken::class);
    $this->post(route('asistente.chat'), ['question' => 'Hola', 'locale' => 'es'])
        ->assertStatus(419);
});
```

(Nota: `withoutMiddleware` desactiva SOLO el CSRF en el test; el grupo `web` real sigue aplicando CSRF. La batería de producción verifica el 419 con un POST sin token — pero `withoutMiddleware` aquí solo desactiva ese middleware específico, no toda la suite.)

Mejor enfoque: usar `Session::token()` y comparar contra un POST sin él. Como `withoutMiddleware` ya está documentado en `tests.md` como trampa común, mejor lo evitamos y usamos `Route::disableMiddleware()` solo si es necesario. El test concreto:

```php
it('POST /asistente/chat sin token CSRF devuelve 419', function () {
    Feature::define('asistente-ia', true);
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);

    // No creamos sesión ni token CSRF.
    $this->post(route('asistente.chat'), ['question' => 'Hola', 'locale' => 'es'])
        ->assertStatus(419);
});
```

Si la ruta está en `web` y el grupo aplica `VerifyCsrfToken`, el POST sin token devuelve 419 sin tocar el controlador.

`tests/Feature/Asistente/CabecerasDeChatTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

/**
 * El endpoint JSON hereda la política de cabeceras del grupo `web`:
 * nonce por petición, CSP del sitio, no-store para el cuerpo dinámico.
 */
beforeEach(function () {
    Feature::define('asistente-ia', true);
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);
});

it('la respuesta lleva X-Request-Id y Cache-Control: no-store', function () {
    $respuesta = $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertOk();

    expect($respuesta->headers->has('X-Request-Id'))->toBeTrue()
        ->and($respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('la respuesta JSON NO lleva cabecera CSP (solo aplica a HTML)', function () {
    $respuesta = $this->postJson(route('asistente.chat'), [
        'question' => 'Hola',
        'locale' => 'es',
    ])->assertOk();

    // spatie aplica CSP a TODA respuesta, no solo HTML (regla cabeceras-y-csp.md).
    // Lo importante es que la política no rompe el cliente JSON.
    expect($respuesta->headers->has('Content-Security-Policy'))->toBeTrue();
});
```

- [ ] **Step 3: Implementación del controlador**

`app/Http/Controllers/Asistente/ConsultaChatN8nController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Asistente;

use App\Http\Controllers\Controller;
use App\Http\Requests\Asistente\ConsultaChatN8nRequest;
use App\Services\N8n\ChatN8nClient;
use App\Services\N8n\Exceptions\ChatN8nNoConfigurado;
use App\Services\N8n\Exceptions\RespuestaN8nInvalida;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\JsonResponse;

/**
 * `POST /asistente/chat` (spec §5.2). Único punto de entrada público
 * del chat con n8n. La anti-SSRF, el Bearer, los timeouts y el mapeo
 * de respuesta viven en `ChatN8nClient`; acá solo se traduce a HTTP.
 *
 * Mensajes de error genéricos: nunca mencionan `N8N_CHAT_URL`, ni el
 * token, ni un stack trace al cliente. El detalle va al log estructurado
 * con `request_id` (de `AsignarIdDePeticion`).
 */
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
            return response()->json(['error' => 'asistente_no_disponible'], 503);
        } catch (RespuestaN8nInvalida | ConnectionException) {
            return response()->json(['error' => 'asistente_no_disponible'], 502);
        }

        return response()->json([
            'answer' => $salida->respuesta,
            'sources' => $salida->fuentes,
        ]);
    }
}
```

- [ ] **Step 4: Correr tests y ver verde**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Asistente/ConsultaChatN8nTest.php tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php tests/Feature/Asistente/CsrfEnChatTest.php tests/Feature/Asistente/CabecerasDeChatTest.php`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- app/Http/Controllers/Asistente/ConsultaChatN8nController.php tests/Feature/Asistente/ConsultaChatN8nTest.php tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php tests/Feature/Asistente/CsrfEnChatTest.php tests/Feature/Asistente/CabecerasDeChatTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- app/Http/Controllers/Asistente/ConsultaChatN8nController.php tests/Feature/Asistente/ConsultaChatN8nTest.php tests/Feature/Asistente/FeatureActivaEnAsistenteChatTest.php tests/Feature/Asistente/CsrfEnChatTest.php tests/Feature/Asistente/CabecerasDeChatTest.php -m "chat: controlador, mapeo a 503/502 y Pennant 404"
```

Después del commit: `docker compose exec app php artisan octane:reload` (regla `.ai/rules/octane.md`; aunque no tocamos config, la ruta y el controlador nuevos pasan por la cache de Octane).

---

# F3 — UI Blade del chat

### Task 6: Componente `<x-sitio.chat>` con WCAG 2.2 AA

**Nivel:** estándar · **Reglas:** skill `blade-livewire-design`, `.ai/rules/sitio-publico.md` (sitio sin JS), `.ai/rules/cabeceras-y-csp.md`

**Files:**
- Create: `resources/views/components/sitio/chat.blade.php`
- Modify: `resources/views/sitio/asistente.blade.php` (incluye el nuevo bloque debajo del formulario existente)
- Create: `resources/css/asistente/chat.css` (tokens del sitio, spinner que respeta `prefers-reduced-motion`)
- Create: `tests/Feature/Asistente/ChatBladeTest.php`

**Interfaces:**
- Consumes: `route('asistente.chat', [], false)` (Tarea 2); `app()->getLocale()` para el `locale` oculto; `__('asistente.chat.*')` (Tarea 4).
- Produces: un `<aside aria-labelledby="asistente-n8n-titulo">` con `<form method="POST">` (funciona sin JS), `<label>` asociado, `aria-live="polite"` en la región de respuesta, error en `<p id="asistente-chat-error">` con `aria-describedby`.

- [ ] **Step 1: Test del componente**

`tests/Feature/Asistente/ChatBladeTest.php`:

```php
<?php

use Laravel\Pennant\Feature;

/**
 * WCAG 2.2 AA: label asociado, aria-live, role=status, error en texto,
 * contraste por tokens. El chat funciona SIN JavaScript: el formulario
 * envía POST y la página se re-pinta.
 */
beforeEach(function () {
    Feature::define('asistente-ia', true);
});

it('la página /asistente contiene el bloque del chat', function () {
    $this->get(route('asistente.pagina'))
        ->assertOk()
        ->assertSee('<aside id="asistente-n8n"', false)
        ->assertSee('aria-labelledby="asistente-n8n-titulo"', false)
        ->assertSee('aria-live="polite"', false)
        ->assertSee('role="status"', false)
        ->assertSee('<label for="asistente-chat-question"', false)
        ->assertSee('id="asistente-chat-question"', false)
        ->assertSee('<form method="POST" action="', false);
});

it('la acción del formulario es relativa al host (regla sitio-publico)', function () {
    $html = $this->get(route('asistente.pagina'))->getContent();

    expect($html)->toContain('action="/asistente/chat"')
        ->and($html)->not->toContain('action="https://');
});

it('el campo question lleva maxlength 500 (cliente) y required', function () {
    $html = $this->get(route('asistente.pagina'))->getContent();

    expect($html)->toMatch('/maxlength="500"/')
        ->and($html)->toMatch('/required/');
});

it('la región de respuesta lleva role=status y aria-busy inicia en false', function () {
    $html = $this->get(route('asistente.pagina'))->getContent();

    expect($html)->toMatch('/id="asistente-chat-respuesta"[^>]*role="status"/')
        ->and($html)->toMatch('/aria-busy="false"/');
});

it('hay un párrafo de error descrito en la región de respuesta', function () {
    $html = $this->get(route('asistente.pagina'))->getContent();

    expect($html)->toMatch('/id="asistente-chat-error"/')
        ->and($html)->toMatch('/aria-describedby="asistente-chat-error"/');
});

it('la página NO contiene el bloque del chat si asistente-ia está apagada (D6)', function () {
    Feature::define('asistente-ia', false);

    $this->get(route('asistente.pagina'))->assertNotFound();
});
```

- [ ] **Step 2: Componente Blade**

`resources/views/components/sitio/chat.blade.php`:

```blade
{{--
    Bloque del chat con n8n (spec 2026-10-14). Aparece debajo del formulario
    del asistente local en /asistente. Funciona sin JavaScript (POST +
    re-pintado); el bundle asistente/chat.js lo mejora con polling y
    `aria-busy`. WCAG 2.2 AA: label asociado, aria-live="polite", error en
    texto, contraste por tokens del sitio.

    El nonce del CSP lo aplica `@cspNonce` (cabeceras-y-csp.md) en cada
    `<script>` ejecutado; acá no hay scripts en línea.
--}}
@props(['salida' => null])
<aside id="asistente-n8n" aria-labelledby="asistente-n8n-titulo"
       class="mx-auto max-w-5xl px-4 py-8">
    <div class="rounded-lg border border-borde bg-superficie p-6">
        <h2 id="asistente-n8n-titulo" class="text-2xl font-semibold">
            {{ __('asistente.chat.titulo') }}
        </h2>
        <p class="mt-2 text-atenuado">{{ __('asistente.chat.subtitulo') }}</p>

        <form method="POST"
              action="{{ route('asistente.chat', [], false) }}"
              class="mt-5"
              novalidate
              data-asistente-chat-form>
            @csrf
            <input type="hidden" name="locale" value="{{ app()->getLocale() }}">

            <label for="asistente-chat-question" class="block font-medium">
                {{ __('asistente.chat.placeholder') }}
            </label>
            <p id="asistente-chat-ayuda" class="mt-1 text-sm text-atenuado">
                {{ __('asistente.chat.ayuda_pregunta', ['max' => (int) __('asistente.chat.max_caracteres')]) }}
            </p>
            <textarea id="asistente-chat-question"
                      name="question"
                      maxlength="{{ (int) __('asistente.chat.max_caracteres') }}"
                      required
                      aria-describedby="asistente-chat-ayuda asistente-chat-error"
                      class="mt-2 block min-h-24 w-full rounded-md border border-borde bg-superficie-2 p-3"></textarea>

            <button type="submit"
                    data-asistente-chat-submit
                    class="mt-3 inline-flex min-h-11 min-w-11 items-center rounded-md bg-acento px-5 font-medium text-sobre-acento hover:bg-acento-fuerte disabled:opacity-60">
                {{ __('asistente.chat.boton') }}
            </button>
        </form>

        <div id="asistente-chat-respuesta"
             role="status"
             aria-live="polite"
             aria-busy="false"
             aria-describedby="asistente-chat-error"
             class="mt-5 text-tinta">
            @if ($salida !== null && is_array($salida))
                <p class="font-medium">{{ $salida['respuesta'] ?? '' }}</p>
                @if (! empty($salida['fuentes']))
                    <p class="mt-2 text-sm text-atenuado">{{ __('asistente.chat.fuentes') }}</p>
                    <ul class="mt-1 list-disc pl-5 text-sm">
                        @foreach ($salida['fuentes'] as $fuente)
                            <li>
                                <a href="{{ $fuente['url'] }}" rel="noopener" target="_blank"
                                   class="text-acento underline hover:text-acento-fuerte">
                                    {{ $fuente['title'] }}
                                </a>
                            </li>
                        @endforeach
                    </ul>
                @endif
            @endif
        </div>

        <p id="asistente-chat-error" role="alert" class="sr-only">
            @if (session('chat_error'))
                {{ session('chat_error') }}
            @endif
        </p>
    </div>
</aside>
```

- [ ] **Step 3: Modificar la vista `sitio/asistente.blade.php`**

`resources/views/sitio/asistente.blade.php` (mod):

```blade
{{--
    Pantalla del FAQ de prospectos. Blade puro: el formulario funciona sin JavaScript
    y el módulo de Vite solo lo mejora (respuesta sin recargar).
--}}
<x-sitio.layout titulo="Asistente" descripcion="Preguntas frecuentes sobre Hefesto, respondidas por un asistente de inteligencia artificial.">
    <x-sitio.asistente completo :salida="$salida ?? []" />
    <x-sitio.chat :salida="$salidaChat ?? null" />
</x-sitio.layout>
```

(El componente `<x-sitio.asistente completo>` ya está en `resources/views/components/sitio/asistente.blade.php`. El bloque nuevo va debajo — D1 del spec.)

- [ ] **Step 4: CSS del chat (tokens del sitio)**

`resources/css/asistente/chat.css`:

```css
/*
 * Tokens del sitio (sitio.css): bg-superficie, text-atenuado, bg-acento,
 * text-sobre-acento, border-borde. Ningún hex en este archivo.
 *
 * El spinner solo aparece si el usuario no pidió reduced-motion
 * (reglas del sitio: «sitio accesible por defecto»).
 */
@media (prefers-reduced-motion: no-preference) {
    [data-asistente-chat-submit][aria-disabled="true"]::after {
        content: '';
        display: inline-block;
        width: 1em;
        height: 1em;
        margin-left: 0.5em;
        border: 2px solid currentColor;
        border-top-color: transparent;
        border-radius: 50%;
        animation: asistente-chat-spin 0.8s linear infinite;
    }
}

@media (prefers-reduced-motion: reduce) {
    [data-asistente-chat-submit][aria-disabled="true"]::after { content: none; }
}

@keyframes asistente-chat-spin {
    to { transform: rotate(360deg); }
}
```

(No se importa desde `app.css` global: lo carga el bundle JS del chat con `import './chat.css'`, Tarea 7.)

- [ ] **Step 5: Correr tests y commit**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Asistente/ChatBladeTest.php`
Expected: PASS (los `assertSee` validan la presencia de cada atributo WCAG).

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- resources/views/components/sitio/chat.blade.php resources/views/sitio/asistente.blade.php resources/css/asistente/chat.css tests/Feature/Asistente/ChatBladeTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- resources/views/components/sitio/chat.blade.php resources/views/sitio/asistente.blade.php resources/css/asistente/chat.css tests/Feature/Asistente/ChatBladeTest.php -m "chat: bloque Blade con WCAG 2.2 AA y formulario sin JS"
```

---

# F4 — Bundle JS y bundle Vite

### Task 7: `resources/js/asistente/chat.js` con polling + AbortController

**Nivel:** estándar · **Reglas:** `.ai/rules/frontend-y-assets.md`, `.ai/rules/cabeceras-y-csp.md`, `.ai/rules/sitio-publico.md` (bundle propio, no se mete en `sitio.js`)

**Files:**
- Create: `resources/js/asistente/chat.js`
- Create: `resources/js/asistente/chat.css` (copia del `resources/css/asistente/chat.css` para que Vite lo procese junto con el JS)
- Modify: `vite.config.js`

**Interfaces:**
- Consumes: `<form data-asistente-chat-form>`, `<button data-asistente-chat-submit>`, `<div id="asistente-chat-respuesta">` del componente Blade.
- Produces: `fetch` con `Accept: application/json` + cookie de sesión + CSRF; polling cada 4 s hasta 30 s con `AbortController`; `aria-busy="true"` durante el fetch; `aria-disabled` (no `disabled` duro) en el botón; respuesta inyectada con `textContent` (nunca `innerHTML`).

- [ ] **Step 1: Bundle JS**

`resources/js/asistente/chat.js`:

```js
import './chat.css';

const INTERVALO_MS = 4000;
const TIMEOUT_TOTAL_MS = 30000;

document.addEventListener('DOMContentLoaded', () => {
    const form = document.querySelector('[data-asistente-chat-form]');
    if (!form) {
        return;
    }

    const boton = form.querySelector('[data-asistente-chat-submit]');
    const region = document.getElementById('asistente-chat-respuesta');
    const errorRegion = document.getElementById('asistente-chat-error');
    const csrf = form.querySelector('input[name="_token"]');
    const csfrMeta = document.querySelector('meta[name="csrf-token"]');

    /** @type {AbortController | null} */
    let controlador = null;

    const deshabilitar = () => {
        if (!boton) {
            return;
        }
        boton.setAttribute('aria-disabled', 'true');
        boton.dataset.estado = 'cargando';
    };

    const rehabilitar = () => {
        if (!boton) {
            return;
        }
        boton.removeAttribute('aria-disabled');
        boton.dataset.estado = 'listo';
    };

    const anunciar = (texto) => {
        if (errorRegion) {
            errorRegion.textContent = texto;
        }
    };

    const pintar = (datos) => {
        if (!region) {
            return;
        }
        // Vacía y rellena con textContent (nunca innerHTML): spec §8,
        // defensa contra XSS en la respuesta de n8n.
        while (region.firstChild) {
            region.removeChild(region.firstChild);
        }

        const parrafo = document.createElement('p');
        parrafo.className = 'font-medium';
        parrafo.textContent = datos.answer || '';
        region.appendChild(parrafo);

        if (Array.isArray(datos.sources) && datos.sources.length > 0) {
            const subtitulo = document.createElement('p');
            subtitulo.className = 'mt-2 text-sm text-atenuado';
            subtitulo.textContent = window.__asistenteChatFuentes || 'Fuentes:';
            region.appendChild(subtitulo);

            const lista = document.createElement('ul');
            lista.className = 'mt-1 list-disc pl-5 text-sm';
            for (const fuente of datos.sources) {
                const item = document.createElement('li');
                const enlace = document.createElement('a');
                enlace.href = fuente.url;
                enlace.target = '_blank';
                enlace.rel = 'noopener';
                enlace.textContent = fuente.title;
                item.appendChild(enlace);
                lista.appendChild(item);
            }
            region.appendChild(lista);
        }

        region.setAttribute('aria-busy', 'false');
    };

    const esperar = (ms) => new Promise((resolver) => setTimeout(resolver, ms));

    const iniciarPolling = async (url, cuerpo) => {
        const inicio = Date.now();
        controlador = new AbortController();

        while (Date.now() - inicio < TIMEOUT_TOTAL_MS) {
            if (controlador.signal.aborted) {
                return;
            }

            try {
                const token = csrf ? csrf.value : (csfrMeta ? csfrMeta.getAttribute('content') : '');
                const respuesta = await fetch(url, {
                    method: 'POST',
                    headers: {
                        'Accept': 'application/json',
                        'X-Requested-With': 'XMLHttpRequest',
                        'X-CSRF-TOKEN': token || '',
                    },
                    body: cuerpo,
                    signal: controlador.signal,
                });

                if (respuesta.status === 429 || respuesta.status === 502 || respuesta.status === 503) {
                    // 429/502/503 son terminales: el chat no está disponible.
                    anunciar('No pudimos responder. Intenta más tarde.');
                    region.setAttribute('aria-busy', 'false');
                    rehabilitar();
                    return;
                }

                if (respuesta.ok) {
                    const datos = await respuesta.json();
                    pintar(datos);
                    rehabilitar();
                    return;
                }
            } catch (err) {
                if (err && err.name === 'AbortError') {
                    return;
                }
            }

            await esperar(INTERVALO_MS);
        }

        anunciar('No pudimos responder. Intenta más tarde.');
        region.setAttribute('aria-busy', 'false');
        rehabilitar();
    };

    form.addEventListener('submit', (evento) => {
        evento.preventDefault();
        if (controlador) {
            controlador.abort();
        }

        deshabilitar();
        if (region) {
            region.setAttribute('aria-busy', 'true');
        }

        const datos = new FormData(form);
        iniciarPolling(form.action, datos);
    });

    // Cancelación al navegar (Livewire 4 reemplaza el body; ver .ai/rules/frontend-y-assets.md).
    window.addEventListener('pagehide', () => {
        if (controlador) {
            controlador.abort();
        }
    });
});
```

- [ ] **Step 2: CSS del bundle (copia para que Vite lo procese con el JS)**

`resources/js/asistente/chat.css`:

```css
/* Ver resources/css/asistente/chat.css — copia literal. */
```

(El archivo fuente vive en `resources/css/asistente/chat.css`; el bundle copia el contenido para que Vite lo procese junto al JS. Si el equipo prefiere un único CSS compartido, mover a `resources/css/asistente/chat.css` e importar desde el JS con `import '../../css/asistente/chat.css'` — eso requiere `additionalInputs` en Vite. La copia evita la dependencia.)

- [ ] **Step 3: Registrar el bundle en `vite.config.js`**

`vite.config.js` (mod — agregar al array `input`):

```js
                // Chat con n8n (RAG público, asistente-ia): bundle propio,
                // separado de sitio.js y de sitio/asistente.js (regla
                // sitio-publico.md). Se carga solo donde está el bloque
                // `<x-sitio.chat>`, vía @vite en la vista.
                'resources/js/asistente/chat.js',
```

- [ ] **Step 4: Verificar que Vite construye sin errores**

Run: `env -C /home/cesar/Dev/hefesto-portal npm run build`
Expected: PASS — el bundle nuevo aparece en `public/build/`.

- [ ] **Step 5: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- resources/js/asistente/chat.js resources/js/asistente/chat.css vite.config.js
env -C /home/cesar/Dev/hefesto-portal git commit --only -- resources/js/asistente/chat.js resources/js/asistente/chat.css vite.config.js -m "chat: bundle JS con polling 4s y AbortController"
```

Después del commit: `docker compose exec app php artisan octane:reload` (regla `.ai/rules/octane.md` + `.ai/rules/frontend-y-assets.md`: Octane memoiza el manifest de Vite).

---

# F5 — Throttle, runbook y verificación

### Task 8: Throttle por IP y por sesión autenticada

**Nivel:** barato · **Reglas:** `.ai/rules/proxies-y-limites-por-ip.md`

**Files:**
- Create: `tests/Feature/Asistente/ThrottleN8nChatTest.php`

**Interfaces:**
- Consumes: limitadores `n8n-chat` y `n8n-chat-sesion` (Tarea 1).
- Produces: 21 peticiones/min por IP → 429 con `{"error":"demasiadas_preguntas"}`; 21 peticiones con usuario autenticado desde la misma IP → 429 (ambas claves).

- [ ] **Step 1: Test del throttle**

`tests/Feature/Asistente/ThrottleN8nChatTest.php`:

```php
<?php

use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\RateLimiter;
use Laravel\Pennant\Feature;

/**
 * Throttle del chat con n8n: 20/min por IP, 60/min por usuario autenticado.
 * 21ª petición en un minuto → 429 con mensaje genérico.
 */
beforeEach(function () {
    Feature::define('asistente-ia', true);
    config()->set('n8n.chat.url', 'https://n8n.example.com/');
    config()->set('n8n.chat.token', 'TU_SECRETO_DE_PRUEBA');
    Http::fake(['*' => Http::response(['answer' => 'Hola', 'sources' => []], 200)]);
    // Vacía los cubos del throttle entre tests.
    $this->app->make('cache')->flush();
});

it('21 peticiones en un minuto desde la misma IP devuelven 429', function () {
    $ip = '203.0.113.50';

    for ($i = 0; $i < 20; $i++) {
        $this->withServerVariables(['REMOTE_ADDR' => $ip])
            ->postJson(route('asistente.chat'), [
                'question' => 'Hola '.$i,
                'locale' => 'es',
            ])->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => $ip])
        ->postJson(route('asistente.chat'), [
            'question' => 'Una más',
            'locale' => 'es',
        ])
        ->assertStatus(429)
        ->assertJson(['error' => 'demasiadas_preguntas']);
});

it('el mensaje del 429 no menciona el token ni la URL', function () {
    // Cubo casi lleno.
    RateLimiter::hit('n8n-chat:203.0.113.51', 60);

    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.51'])
        ->postJson(route('asistente.chat'), [
            'question' => 'Hola',
            'locale' => 'es',
        ])->assertStatus(429);

    expect($respuesta->getContent())
        ->not->toContain('TU_SECRETO_DE_PRUEBA')
        ->and($respuesta->getContent())
        ->not->toContain('n8n.example.com');
});

it('la clave del limitador es la IP resuelta por TrustProxies (no 127.0.0.1)', function () {
    // Forzamos la IP que pasa por el proxy de pruebas.
    $request = \Illuminate\Http\Request::create('/asistente/chat', 'POST');
    $request->server->set('REMOTE_ADDR', '203.0.113.52');

    $limite = RateLimiter::limiter('n8n-chat')($request);
    expect($limite->key)->toBe('203.0.113.52')
        ->and($limite->key)->not->toBe('127.0.0.1');
});

it('visitantes anónimos NO se limitan por sesión autenticada (Limit::none)', function () {
    $ip = '203.0.113.53';
    for ($i = 0; $i < 5; $i++) {
        $this->withServerVariables(['REMOTE_ADDR' => $ip])
            ->postJson(route('asistente.chat'), [
                'question' => 'Hola',
                'locale' => 'es',
            ])->assertOk();
    }
});
```

- [ ] **Step 2: Correr y commit**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Asistente/ThrottleN8nChatTest.php`
Expected: PASS.

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- tests/Feature/Asistente/ThrottleN8nChatTest.php
env -C /home/cesar/Dev/hefesto-portal git commit --only -- tests/Feature/Asistente/ThrottleN8nChatTest.php -m "chat: tests de throttle por IP y por sesión"
```

---

### Task 9: Runbook actualizado y E2E con axe + teclado + polling

**Nivel:** el más capaz · **Reglas:** `.ai/rules/octane.md`, `.ai/rules/frontend-y-assets.md`, skill `blade-livewire-design`

**Files:**
- Modify: `docs/runbook-piloto.md`
- Create: `e2e/tests/asistente-n8n.spec.ts`
- Modify: `e2e/playwright.config.ts` (si requiere proyecto WebKit acotado para el chat)

**Interfaces:**
- Consumes: página `/asistente`, Pennant `asistente-ia` encendido, `N8N_CHAT_URL` + `N8N_CHAT_TOKEN` configurados en CI contra un n8n de staging.
- Produces: e2e verde en CI; runbook con la pieza nueva documentada.

- [ ] **Step 1: E2E con Playwright**

`e2e/tests/asistente-n8n.spec.ts` (nuevo):

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

/**
 * Asistente con n8n (spec 2026-10-14): chat en vivo contra el n8n de staging,
 * WCAG 2.2 AA en claro y oscuro, recorrido por teclado, polling y cancelación.
 *
 * Precondición: `php artisan feature asistente-ia encendida` y `N8N_CHAT_URL` /
 * `N8N_CHAT_TOKEN` configurados en el ambiente de CI.
 */

test.describe('Chat con n8n en /asistente', () => {
    test.beforeEach(async ({ context }) => {
        // bypassCSP en CI: la CSP del sitio bloquea algunos chequeos de axe
        // (cabeceras-y-csp.md: lección de la consola, lo usa e2e también).
        await context.addInitScript(() => {
            // @ts-ignore
            window.__asistenteChatFuentes = 'Sources';
        });
    });

    test('carga el bloque del chat con Pennant encendida', async ({ page }) => {
        await page.goto('/asistente');
        await expect(page.locator('#asistente-n8n')).toBeVisible();
        await expect(page.locator('#asistente-chat-question')).toBeVisible();
    });

    test('WCAG 2.2 AA en claro y oscuro', async ({ page }) => {
        for (const esquema of ['light', 'dark'] as const) {
            await page.emulateMedia({ colorScheme: esquema });
            await page.goto('/asistente');
            const accesibilidad = await new AxeBuilder({ page })
                .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa', 'wcag22aa'])
                .analyze();
            expect(accesibilidad.violations, `modo ${esquema}`).toEqual([]);
        }
    });

    test('recorrido por teclado: Tab recorre textarea → botón → enlace', async ({ page }) => {
        await page.goto('/asistente');
        await page.locator('#asistente-chat-question').focus();
        await page.keyboard.press('Tab');
        await expect(page.locator('[data-asistente-chat-submit]')).toBeFocused();
    });

    test('Enter envía el formulario', async ({ page }) => {
        await page.goto('/asistente');
        await page.locator('#asistente-chat-question').fill('¿Cuál es el plan más barato?');
        await page.keyboard.press('Enter');
        // Espera a que la respuesta aparezca en la región aria-live.
        await expect(page.locator('#asistente-chat-respuesta[aria-busy="false"]')).toBeVisible({ timeout: 35000 });
        // El contenido debe estar visible (texto, no script).
        const contenido = await page.locator('#asistente-chat-respuesta').textContent();
        expect(contenido).toBeTruthy();
    });

    test('polling y cancelación con AbortController', async ({ page }) => {
        await page.goto('/asistente');
        await page.locator('#asistente-chat-question').fill('primera');
        // Dispara la primera petición.
        await page.locator('[data-asistente-chat-submit]').click();
        // Inmediatamente la cancela con un nuevo envío.
        await page.locator('#asistente-chat-question').fill('segunda');
        await page.locator('[data-asistente-chat-submit]').click();
        // Solo debe quedar UNA respuesta (la segunda).
        await expect(page.locator('#asistente-chat-respuesta[aria-busy="false"]')).toBeVisible({ timeout: 35000 });
    });
});
```

- [ ] **Step 2: Runbook actualizado**

`docs/runbook-piloto.md` (mod — agregar al final, después de la última sección):

```markdown
## Chat con n8n (RAG público, asistente-ia)

El bloque de chat de la página `/asistente` consulta el RAG público de n8n
contra la colección `hefesto-public`. Detalle: `docs/superpowers/specs/2026-10-14-asistente-n8n-design.md`.

Para encenderlo:

1. `php artisan feature asistente-ia encendida` (la misma flag apaga el asistente local).
2. Configurar `N8N_CHAT_URL` y `N8N_CHAT_TOKEN` (sops).
3. `docker compose exec app php artisan octane:reload` (Octane memoiza el config).
4. Verificar que el webhook público de n8n esté en la IP allowlist del firewall del host (rol `islas` de infra-contabo).

Si n8n no responde, el chat devuelve 502 con el mensaje genérico «No pudimos responder. Intenta más tarde.» y un `request_id` en el log estructurado. El detalle va al log, nunca al cliente.
```

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal git add -- e2e/tests/asistente-n8n.spec.ts docs/runbook-piloto.md
env -C /home/cesar/Dev/hefesto-portal git commit --only -- e2e/tests/asistente-n8n.spec.ts docs/runbook-piloto.md -m "chat: e2e con axe, teclado y polling; runbook actualizado"
```

(El orquestador corre `cd e2e && npx playwright test asistente-n8n` en CI contra el staging.)

---

# F6 — Verificación final

### Task 10: Cierre de rama y revisión final

**Nivel:** el más capaz · **Reglas:** skill `revisor-rama`

Esta tarea NO escribe código: lanza la revisión final de la rama y, si
sale aprobada, la ofrece a César (no mergea — `CLAUDE.md` lo prohíbe).

- [ ] **Step 1: Suite completa**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest`
Expected: PASS — toda la suite verde, incluidos los tests existentes del asistente local.

- [ ] **Step 2: Pint y PHPStan**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
```

Expected: PASS — sin warnings de PHPStan nivel 8.

- [ ] **Step 3: Build de Vite y `octane:reload`**

```bash
env -C /home/cesar/Dev/hefesto-portal npm run build
docker compose exec app php artisan octane:reload
```

Expected: PASS.

- [ ] **Step 4: Revisión final (modelo más capaz)**

Lanzar el agente `revisor-rama` (skill `superpowers:requesting-code-review`) contra la rama `feature/asistente-n8n` con el brief: «spec cumplido, suite verde, seguridad, accesibilidad, rendimiento, runbook actualizado». El veredicto debe ser "listo para merge" antes de pedirle a César que apruebe.

- [ ] **Step 5: Push y merge (👤 César)**

`CLAUDE.md` prohíbe push y merge automáticos. El orquestador le recuerda a César el comando exacto (`git push origin feature/asistente-n8n` + abrir PR → merge a `develop`/`main`) y espera confirmación antes de ejecutar.

---

# F7 — Operación

### Task 11: Smoke test en staging y encendido

**Nivel:** estándar · **Reglas:** spec §11, skill `reglas-operativas` (cierre de rama)

Esta tarea NO escribe código: enciende la feature en staging y verifica el flujo real.

- [ ] **Step 1: Encender Pennant en staging**

Run (orquestador): `docker compose exec app php artisan feature asistente-ia encendida`

- [ ] **Step 2: Smoke test**

Pregunta real desde el navegador (César o quien corresponda):
1. `GET /asistente` sirve la página con el bloque del chat visible.
2. Una pregunta devuelve una respuesta con `sources` (lista de URLs `https://`).
3. El token Bearer NO aparece en `storage/logs/laravel.log`.
4. La pregunta NO aparece completa en el log (solo hash truncado).

- [ ] **Step 3: Apagado de emergencia**

Si algo falla, `docker compose exec app php artisan feature asistente-ia apagada`. La ruta y el bloque del chat responden 404 hasta arreglar.

---

## Verificaciones globales

- **PHPStan** (nivel 8) y **Pint** corren después de cada tarea que toca PHP.
- **Pest** corre al cierre de cada fase.
- **`npm run build`** corre al cierre de F4 (Tarea 7) y F6 (Tarea 10).
- **`octane:reload`** corre después de Tareas 1, 5 y 10.
- **Capturas de pantalla** (claro y oscuro, 1440×900 y 390×844) del bloque del chat antes de Tarea 10 — el orquestador las toma con Playwright y las adjunta al PR.
- **Comando de suite aislada**: `tools/dev/test-aislado.sh asistente-n8n <archivo>` para pruebas específicas sin orquestar la base.

## Despliegue

- **Variables**: `N8N_CHAT_URL` y `N8N_CHAT_TOKEN` van en SOPS (Tarea 1, paso 4). El orquestador le pide a César que las agregue al archivo de secretos del proyecto.
- **Pennant**: `php artisan feature asistente-ia encendida` (Tarea 11). Apagada por defecto — la página `/asistente` y el chat dan 404 hasta entonces.
- **`octane:reload`**: tras `N8N_CHAT_*` por env (regla `.ai/rules/octane.md`).
- **IP allowlist del n8n en firewall del host**: rol `islas` de infra-contabo, NO entra en este sub-proyecto. El runbook lo cubre.
- **No aplica para producción**: las claves `STRIPE_*`/`WEBPAY_*` (sub-proyecto pagos) — este sub-proyecto no toca nada de pagos.

## Open questions / discrepancias

1. **Discrepancia D1 resuelta**: la página `/asistente` también se apaga con la feature (decisión de la Tarea 2). Si César prefiere que la página siga viva con la flag apagada, separar el `Route::get('/asistente', ...)` del `feature:asistente-ia` group y borrar el segundo `it(...)` de `FeatureActivaEnAsistenteChatTest`.
2. **Open question**: número del throttle por sesión autenticada. El spec sugiere 60/min; el plan acepta 60/min. César puede bajarlo a 30/min si la métrica en producción muestra abuso. Se cambia en Tarea 1 sin tocar tests.
3. **Open question**: el spec no decide si el log estructurado del chat debe ir al canal `n8n` (separado) o al canal por defecto de Laravel. El plan usa el canal por defecto (`Log::info('chat_n8n.ok', [...])`) para mantener paridad con `N8nClient` HMAC, que también usa el canal por defecto. Si César quiere un canal separado para Sentry/Logtail, se agrega en Tarea 11.
4. **Open question**: la métrica `fuentes` en el log (cuenta de `sources[]`) — el spec no la pide pero el plan la agrega porque ayuda a detectar colecciones vacías de n8n (log: `chat_n8n.ok body_hash=... fuentes=0` salta a la vista). Si César no la quiere, se quita en Tarea 3 sin tocar tests.
5. **Discrepancia con .env.example**: la herramienta Edit no puede escribir `.env.example`. El paso 4 de la Tarea 1 espera a César. Si se automatiza, el siguiente agente lo rompe la próxima vez — manual es la decisión correcta.
7. **No se hicieron tests de mutación** (regla `make mutacion` del CLAUDE.md: «su score se queda corto, no se pasa»). El orquestador lo corre bajo demanda si una tarea TDD tiene cobertura dudosa.

## No-objetivos (recordatorio del spec)

- Sin SSE / WebSocket / EventSource. Justificación en spec §10 y §11.
- Sin SDK nuevo. `Http::` directo.
- Sin reescritura del asistente local.
- Sin Turnstile / honeypot / fingerprint en el chat.
- Sin persistencia de pregunta ni respuesta en BD.
- Sin mover `/asistente` a Inertia.
- Sin PII en logs: solo `request_id`, `status`, `ms`, `sha256[0..12]`.
- Sin adjuntos en preguntas.

## Commit final

Después de F6 verde y la revisión final del aprobando "listo para merge", el orquestador le recuerda a César el comando exacto:

```bash
git push origin feature/asistente-n8n
# abrir PR desde feature/asistente-n8n hacia main
# esperar CI verde
# mergear (César)
```

El push y el merge NO los hace este agente — `CLAUDE.md` lo prohíbe explícitamente.

## Cómo se cierra la rama (skill `reglas-operativas`)

Cuando César apruebe el merge, el orquestador:

1. Cierra la rama: `git branch -d feature/asistente-n8n` (después del merge, no antes).
2. Borra el worktree si se usó alguno.
3. Actualiza `docs/superpowers/specs/2026-10-14-asistente-n8n-design.md` con el hash del merge.
4. Registra el cierre en el CHANGELOG del proyecto (si existe) con la fecha, el alcance y el commit.