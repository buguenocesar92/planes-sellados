# Auditoría hefesto-studio-docker (1-dic-2026)

Rama y commit auditados: `origin/main` @ `f0e9596ef37ef7590a456b043fafa4d7c7b35b99` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-studio-docker`)
· Stack: Astro 7 + React 19 (SSG) + backend Node 24 sin framework (`portable/`, `pg` 8.16.3) + Postgres 17 en compose para Coolify; kit PHP/Laravel para el CMS
· Qué hace: sitio público de Hefesto Studio (portada, productos, 48 rubros, legales) con formulario de cotización, asistente vía n8n y panel admin por token que crea borradores en Invoice Ninja
· Toca: auth sí (token admin) / cobro indirecto (borrador de cotización en Invoice Ninja, montos en 0) / datos personales sí (correo, negocio y objetivo de quien cotiza)

Alcance leído: `portable/` completo (server, core, security, admin, auditoria, db, runtime.js, migraciones, scripts, Caddyfile), `compose.yaml`, `Dockerfile`, `.env.example`, `.github/workflows/docker.yml`, `scaffolding-kit/` completo, `src/lib/hefesto-scaffolding.ts` (fetch, legales), `src/pages/legal`, sumideros de HTML/URL en `src/pages` y `src/components`, `public/*.js` (sumideros DOM), `public/_headers`, muestreo de `dist/index.html` para a11y y rendimiento. `gitleaks git --log-opts=--all` sobre todas las refs (incluye `origin-prs/*`): sin hallazgos.
No se leyó: `dist/` (1096 archivos, generado y commiteado) más allá de `index.html` y legales; `modules/plantillas/` (1023 archivos: 998 son `dist` generado; `src/` y `scripts/` del generador no se auditaron); `scripts/*.py` de build; componentes React en detalle; ramas `coolify` y `feature/*`. Nada se verificó en navegador ni se ejecutó.

## Hallazgos

### [MEDIA] HSD-01 Límite de peticiones y bitácora dependen de un XFF cuya confianza no está fijada
- Categoría: seguridad
- Dónde: `portable/server.mjs:52-68` (`limited`), `portable/auditoria.mjs:65-79` (`ipDeCliente`), `portable/server.mjs:25-29` (Map `buckets` sin tope), `portable/server.mjs:263` (escucha en 0.0.0.0)
- Vector: `ipDeCliente` toma siempre el ÚLTIMO elemento de `X-Forwarded-For` y, si no hay, `X-Real-IP`, sin saber cuántos proxies hay delante. (a) Con Cloudflare Tunnel → Traefik (topología pública de Hefesto), el último salto es la IP del contenedor `cloudflared`/proxy: TODOS los visitantes comparten un cubo de 15 req/min, así que un solo cliente anónimo bloquea `/api/quotes`, `/api/chat` y el panel admin para todo el mundo, y la bitácora Ley 21.719 registra la IP del proxy, no la del titular. (b) Si el contenedor queda alcanzable sin proxy (override local con `ports:` o red compartida en Coolify), el cliente escribe XFF a voluntad: evade el límite y crea una entrada nueva del Map por petición durante 60 s (memoria sin tope).
- Test que lo reproduce (node:test, `portable/tests/ratelimit-proxy.test.mjs`):
  ```js
  import test from "node:test"; import assert from "node:assert/strict";
  import { ipDeCliente } from "../auditoria.mjs";
  test("dos visitantes distintos tras cloudflared+traefik no comparten cubo", () => {
    const a = { headers: { "x-forwarded-for": "203.0.113.5, 172.18.0.7" }, socket: { remoteAddress: "172.18.0.2" } };
    const b = { headers: { "x-forwarded-for": "198.51.100.9, 172.18.0.7" }, socket: { remoteAddress: "172.18.0.2" } };
    assert.notEqual(ipDeCliente(a), ipDeCliente(b)); // hoy ambos dan 172.18.0.7
  });
  test("sin proxy de confianza se ignora XFF del cliente", () => {
    const r = { headers: { "x-forwarded-for": "1.2.3.4" }, socket: { remoteAddress: "203.0.113.5" } };
    assert.equal(ipDeCliente(r), "203.0.113.5"); // hoy devuelve 1.2.3.4
  });
  ```
- Arreglo sugerido: `TRUSTED_PROXY_HOPS`/CIDR de proxies confiables por variable de entorno (contar saltos desde la derecha solo si `remoteAddress` es un proxy confiable; `CF-Connecting-IP` solo desde la red del túnel) y tope de tamaño del Map.

### [MEDIA] HSD-02 HTML y URLs del CMS se publican sin sanear, con CSP que permite script en línea
- Categoría: seguridad
- Dónde: `src/lib/hefesto-scaffolding.ts:506-526` (legal remoto con slug nuevo se acepta tal cual) → `src/pages/legal/[slug]/index.html.ts:14` (se sirve como `text/html` crudo); `href` sin validar esquema en `src/components/studio/EcosystemSection.astro:75`, `src/pages/casos/[slug].astro:55`, `src/components/studio/ProductPage.astro:102`; `portable/security.mjs:32` (`script-src 'self' 'unsafe-inline'`); `public/_headers` (Cloudflare Pages sin CSP ni HSTS); origen `scaffolding-kit/.../ScaffoldingCmsController.php:186` (`body_html`).
- Vector: quien tenga escritura en el panel Filament (o la API de build si se compromete) publica un documento legal con slug nuevo con `<script>` o un producto/caso con `url = javascript:…`; el build lo emite como página estática del dominio `hefesto-studio.cl` y la CSP no lo bloquea. XSS almacenado en el sitio público (robo de lo que se escriba en el cotizador, desfiguración, phishing con el dominio). Requiere acceso de escritura al CMS, por eso MEDIA.
- Test que lo reproduce (vitest, `tests/hefesto-scaffolding.test.ts`):
  ```ts
  it('no publica script ni URLs javascript: venidas del CMS', async () => {
    const fetcher = async (u: string) => new Response(JSON.stringify({ data: u.endsWith('legal')
      ? [{ slug: 'nueva', title: 'x', html: '<p>ok</p><script>alert(1)</script>' }]
      : [] }), { status: 200 });
    const docs = await getLegalDocuments({ apiUrl: 'https://cms.test/api/v1', fetcher } as any);
    expect(docs.find(d => d.slug === 'nueva')!.html).not.toMatch(/<script/i);
  });
  ```
  (y otro análogo para `getEcosystemSolutions` con `url: 'javascript:alert(1)'` esperando que se descarte).
- Arreglo sugerido: sanear `html` remoto con lista blanca (p. ej. `sanitize-html`) y aceptar solo `https:` en `url`/`live`; mover JS en línea a archivos y quitar `'unsafe-inline'` de `script-src` (hashes si hace falta); replicar CSP/HSTS en `public/_headers`.

### [MEDIA] HSD-03 Formulario público de cotización guarda PII arbitraria sin anti-bot, verificación ni plazo de conservación
- Categoría: seguridad (datos personales, Ley 21.719)
- Dónde: `portable/server.mjs:88-104`, `portable/core.mjs:10-34`, `portable/migrations/001_initial.sql:3`; propagación en `portable/core.mjs:104-110` (crea cliente en Invoice Ninja con ese correo)
- Vector: anónimo, sin cuenta: envía solicitudes con el correo de un tercero y texto libre; el único freno es 15/min por "IP" (ver HSD-01). Con IPs rotativas se llena `quote_requests` con datos de terceros que no consintieron; si el operador genera el borrador, el correo del tercero entra a Invoice Ninja. No hay plazo de conservación ni borrado de solicitudes (la tabla crece indefinidamente) y `consent_at` no guarda qué versión de la política se aceptó.
- Test que lo reproduce (node:test con `pg-falso.mjs`, integración):
  ```js
  test("cotización exige prueba anti-bot", async () => {
    const r = await fetch(base + "/api/quotes", { method: "POST", headers: { "content-type": "application/json" },
      body: JSON.stringify({ business: "x", email: "victima@example.com", goal: "x", modules: ["web"], consent: true }) });
    assert.equal(r.status, 422); // hoy 201
  });
  ```
- Arreglo sugerido: Turnstile (verificación servidor) en `/api/quotes` y `/api/chat`; doble opt-in o al menos no crear cliente externo sin correo confirmado; job de purga (p. ej. 12 meses) y columna `privacy_version`.

### [MEDIA] HSD-04 Servidor estático sin caché, sin compresión y leyendo archivos enteros a memoria
- Categoría: rendimiento
- Dónde: `portable/server.mjs:216-251`
- Vector: cada visita a `/` lee `dist/index.html` (1,9 MB con Three.js/GSAP en línea) y lo concatena con el runtime en cada petición; no hay `Cache-Control`, `ETag` ni `Last-Modified`, así que el navegador nunca recibe 304 y vuelve a bajar 1,9 MB (LCP/INP en móvil). No hay compresión en la app (Caddy la tenía, el compose de Coolify ya no lo usa). `readFile` carga entero `plantillas/downloads/hefesto-packs.zip` (9,4 MB): 50 descargas concurrentes ≈ 470 MB de RAM, un anónimo puede tumbar el contenedor. Además `.xml` (sitemap) y `.txt` salen como `application/octet-stream` (`server.mjs:226-237`).
- Test que lo reproduce (node:test, integración):
  ```js
  test("activos estáticos tienen validador de caché", async () => {
    const r = await fetch(base + "/");
    assert.ok(r.headers.get("etag") || r.headers.get("last-modified")); // hoy ninguno
    const s = await fetch(base + "/sitemap-index.xml");
    assert.match(s.headers.get("content-type"), /xml/);               // hoy octet-stream
  });
  ```
- Arreglo sugerido: servir con `createReadStream`, `ETag`/`Last-Modified` + `Cache-Control` (inmutable para `_astro/*`, corto para HTML), precomprimir `.br/.gz` en el build o activar compresión en Traefik; inyectar el `<script>` del runtime en el build, no por petición; completar el mapa MIME.

### [BAJA] HSD-05 Kit del CMS: token opcional (fail-open), caso KraftDo sin filtro de publicación, rutas sin throttle
- Categoría: seguridad
- Dónde: `scaffolding-kit/app/Http/Controllers/Api/V1/ScaffoldingCmsController.php:18-24` (si `api_token` vacío, no valida), `:118` (`kraftdoCase` no filtra `status`/borrador), `scaffolding-kit/routes/api.php:8` (sin `throttle`); el workflow (`.github/workflows/docker.yml:26-28`) no pasa `HEFESTO_API_TOKEN`, lo que empuja a dejar el token vacío.
- Vector: anónimo lee la API del CMS completa (hoy solo contenido publicado, salvo el caso KraftDo en borrador) y puede martillarla sin límite.
- Test que lo reproduce (Pest, en el repo donde se instale el kit):
  ```php
  it('rechaza sin token aunque no esté configurado', function () {
      config(['services.hefesto_astro.api_token' => '']);
      $this->getJson('/api/v1/products')->assertUnauthorized(); // hoy 200
  });
  ```
- Arreglo sugerido: fallar cerrado si el token no está configurado en producción, filtrar `status != draft` en `kraftdoCase` y `->middleware('throttle:60,1')`.

### [BAJA] HSD-06 Entradas inválidas responden 503 «servicio no disponible» y ensucian el log
- Categoría: seguridad (robustez/monitoreo)
- Dónde: `portable/server.mjs:106` (`body()` con JSON inválido en `/api/chat` lanza → `catch` general 503), `portable/server.mjs:220` (`decodeURIComponent` con `%E0%A4%A` o `%00` lanza → 503 + `console.error`)
- Vector: anónimo genera 503 y líneas `request_failed` a voluntad; enmascara caídas reales en alertas y confunde al usuario.
- Test que lo reproduce (node:test): `assert.equal((await fetch(base + "/%E0%A4%A")).status, 400)` y POST `/api/chat` con cuerpo `{` esperando 400; hoy ambos 503.
- Arreglo sugerido: capturar `SyntaxError`/`URIError`/`ERR_INVALID_ARG_VALUE` y responder 400.

### [BAJA] HSD-07 Endurecimiento de imagen y despliegue
- Categoría: seguridad
- Dónde: `Dockerfile:1` (`node:24-alpine` sin digest), `public/_headers` (sin CSP, HSTS ni `Permissions-Policy` equivalente al de Node; sí tiene la última), `compose.yaml` (no hay paso de migraciones para Coolify: `CMD` es solo `node server.mjs`, ver «Por confirmar»).
- Vector: build no reproducible ante una etiqueta reemplazada; la variante Cloudflare Pages queda sin CSP.
- Test que lo reproduce: `scripts/coolify-check.sh` podría exigir `FROM …@sha256:`; test de contrato que lea `public/_headers` y espere `Content-Security-Policy`.
- Arreglo sugerido: fijar digest (Dependabot ya está), duplicar las cabeceras de `security.mjs` en `_headers`.

### [BAJA] HSD-08 Formulario de cotización: errores no identifican el campo
- Categoría: accesibilidad (WCAG 3.3.1 / 3.3.3; por lectura, no verificado en navegador)
- Dónde: `portable/public/runtime.js:6-11` (input de correo sin `required`, `aria-invalid` ni `aria-describedby`), `:34-37` y `portable/server.mjs:93-96` (un único mensaje «Revisa negocio, correo, servicios, objetivo y consentimiento» sin decir cuál falla), `:21-24` (enlace dentro del `<label>` del checkbox: contenido interactivo en label).
- Vector: usuario de lector de pantalla recibe el error en `role=status` pero no sabe qué campo corregir ni el foco va al campo.
- Test que lo reproduce (Playwright): enviar con correo vacío y `expect(page.getByLabel('Correo para responder tu solicitud')).toHaveAttribute('aria-invalid', 'true')`.
- Arreglo sugerido: devolver el campo inválido en el 422, marcar `aria-invalid` + `aria-describedby` y mover el foco; sacar el enlace de privacidad del `<label>`.

## Por confirmar
- Topología real de producción (¿cloudflared → Traefik → app?) y si Coolify añade middleware gzip: define si HSD-01 es un DoS global hoy y cuánto pesa HSD-04.
- Migraciones en Coolify: el compose no corre `npm run migrate`; si nadie lo hizo a mano, `/api/quotes` responde 503 en producción.
- Inyección de instrucciones en el asistente: el repo solo reenvía `question` a n8n (`core.mjs:41-57`); el delimitado y la regla re-afirmada viven en el flujo n8n, no auditado. Tampoco hay tope global de gasto del LLM más allá de 15/min por IP.
- `goal` y `business` (texto libre público) van a `private_notes` y `name` de Invoice Ninja (`core.mjs:107-116`): confirmar que Invoice Ninja los escapa en su UI.
- Las 6 páginas legales (`src/data/legal/*.html`) publican un correo personal de Gmail como contacto del responsable: decisión de marca/privacidad, no defecto técnico.
- Ramas `coolify`, `feature/*` y PRs abiertos no auditados.
- Contraste de color y foco visible del sitio no verificados en navegador (hay `prefers-reduced-motion` en todos los CSS y `focus-visible` en varios).

## Lo que está bien (breve)
Token admin con `timingSafeEqual` y mínimo de 32 caracteres al arrancar; SQL siempre parametrizado; columnas explícitas en las consultas admin (minimización); bitácora de acceso a PII sin copiar datos ni token (huella SHA-256) y con ruta normalizada; guardia de path traversal en el estático; chequeo de `Origin` en POST; cuerpo limitado a 16 KB; integraciones solo HTTPS, sin credenciales en URL, `redirect: "error"` y timeouts (no hay SSRF: los hosts salen del entorno, nunca del cliente); idempotencia del borrador con `FOR UPDATE` + estado `invoice_pending` y montos fijos en 0 (el cliente no decide precio); contenedor no root, `read_only`, `no-new-privileges`, sin `ports:` y Postgres no expuesto; `gitleaks` sin hallazgos en todo el historial; el DOM del runtime y de `public/*.js` usa `textContent`/`createElement` y filtra fuentes a `https:`; acciones de GitHub fijadas por SHA con `permissions: contents: read`; diálogo del asistente cierra con Esc y devuelve el foco; imágenes con dimensiones.
