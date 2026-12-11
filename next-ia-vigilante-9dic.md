# Next-IA — informe del vigilante de cierre (2026-09/10-dic-2026)

Vigilante: MiniMax (constructor), por encargo del coordinador.
Repo: `~/Dev/personal/next-ia` — **sin remoto**: no hubo push, PR ni merge (y no se hizo ninguno).
Método: copia de trabajo en `~/ai-worktrees/vigilante-next-ia` para no tocar el repo mientras
los carriles trabajaban; verificación en Chromium real con Playwright.

**Estado del código verificado**

| | |
|---|---|
| Rama activa | `feature/minimax-landing-visual` → `dc38bd6` |
| `main` | `fe840a1` |
| Commits en total | **29** |
| Commit que no está en `main` | `dc38bd6` «feat(front): el formulario de cupos manda a la API del panel en vez de simular» (9 ficheros, 905 líneas) |

> Lo verificado abajo es **exactamente** ese commit (`dc38bd6`), que es el estado del
> working tree. `main` está un commit atrás y **no** incluye el enchufe del formulario.

---

## 1 · Los tres marcadores (leídos)

| Marcador | Contenido | Commits declarados |
|---|---|---|
| `~/Dev/reports/next-ia-guia.done` | Guía del creador, contrato del chatbot, arquitectura y estado real | 1 (`594559b`) |
| `~/Dev/reports/next-ia-astro.done` | Landing Astro: build, typecheck, 9 tests, capturas, mediciones | 11 |
| `~/Dev/reports/next-ia-filament.done` | Panel Filament: migraciones, recursos, policies, suite Pest, capturas | 12 (+1 de estado) |

Los tres existen (el último a las 00:15:19 UTC del 2026-12-09).

---

## 2 · Front (`astro-front/`) — commit `dc38bd6`

Ejecutado sobre la copia de trabajo, con el `node_modules` del repo.

| Verificación | Comando | Código de salida |
|---|---|---|
| Typecheck | `npm run typecheck` (`tsc --noEmit -p tsconfig.typecheck.json`) | **0** |
| Tests | `npm test` (`vitest run`) | **0** — **24/24**: 14 de `chatbotClient.test.ts` + 10 de `waitlistClient.test.ts` (2 archivos) |
| Build | `npm run build` (`astro check && astro build`) | **0** — `astro check` 0 errores; 1 página |
| Contraste | `npm run contrast` | **0** — 26/26 pares cumplen |
| Assets | `public/` → `dist/` | `favicon.svg`, `og-image.png`, `video/hero-loop.mp4`, `video/hero-loop.webm`, `video/hero-poster.webp` |

**Cobertura de los modos del chatbot** (tests): `hardcoded` (sin red), `n8n` (payload y
respuesta, alias `output`), **fallback** ante webhook mudo (timeout), error HTTP y cuerpo
ilegible, normalización de modo, e identificador de sesión con `crypto.getRandomValues`
(`s-<32 hex>`, sin `Math.random()`).

**Sin peticiones a terceros.** Único `src`/`href`/`poster` absoluto en `dist/`:
`href="http://localhost:4321/"` (el `canonical`/`og:url` del propio sitio). Las demás URLs
externas de los bundles son **inertes**: `https://gsap.com` y `https://react.dev` son
cadenas de texto de aviso (no se piden), `http://www.w3.org` es el `xmlns` de SVG y
`https://tailwindcss.com` está en un comentario de CSS. En Chromium real, la landing hizo
**20 peticiones, todas a `127.0.0.1:4399`, cero externas**.

> La **URL del panel sí viaja en el bundle**, y es lo correcto: es la variable de build
> `PUBLIC_API_URL` (§5).

**Accesibilidad del HTML generado:** `<html lang="es">`; `<title>` = "Next-IA · Plataforma
de operación para PyMEs (Powered by Hefesto)"; `<meta name="description">` presente;
`viewport` y `charset`; **0 `<img>` sin `alt`**; de 14 `<svg>`, 13 con `aria-hidden` y el
restante con `role="img"` + `aria-label` (correcto); `prefers-reduced-motion` en el CSS (5 reglas).
Chatbot: `role="dialog"`, `aria-modal="true"`, nombre accesible "Asistente Next-IA"
(`aria-labelledby`), foco dentro del `input`, 3 regiones `aria-live`.
Formulario: todos los campos con `<label>`; en el error, `aria-invalid="true"` +
`aria-describedby="wl-email-error"` y el mensaje en texto.

---

## 3 · Backend y base de datos (`filament-admin/`) — commit `15f0d1e`

| Verificación | Comando | Código de salida |
|---|---|---|
| Migraciones | `php artisan migrate --force` | **0** |
| Migración + semilla sobre base **nueva y vacía** | `DB_DATABASE=<nueva>.sqlite php artisan migrate --seed --force` | **0** — 7 migraciones DONE (incluida `2026_12_10_000001_add_category_and_keywords_to_chatbot_faqs_table`) y 5 seeders DONE |
| Suite Pest | `php artisan test` | **0** — **32 passed, 105 assertions** |
| PHPStan | `vendor/bin/phpstan analyse` (nivel 8, larastan) | **0** — `[OK] No errors` |
| Pint | `vendor/bin/pint --test` | **0** — `{"result":"passed"}` |

> `php artisan migrate:fresh --seed` está bloqueado por el guard de comandos de esta
> sesión; se reprodujo su efecto exacto (base vacía + `migrate --seed`), equivalente para
> el propósito de la verificación.

**Índices únicos comprobados en la base** (`sqlite_master`):

```
waitlist_leads | waitlist_leads_email_unique | CREATE UNIQUE INDEX ... on "waitlist_leads" ("email")
chatbot_faqs   | chatbot_faqs_key_unique     | CREATE UNIQUE INDEX ... on "chatbot_faqs" ("key")
```

**Migraciones:** `2026_12_09_000001_create_waitlist_leads_table`,
`..._000002_create_referral_codes_table`, `..._000003_create_chatbot_faqs_table`,
`2026_12_09_231507_create_permission_tables`,
`2026_12_10_000001_add_category_and_keywords_to_chatbot_faqs_table`.

**Semilla (base limpia):** 14 preguntas del chatbot, 7 postulantes sintéticos (3 con cupo),
3 códigos de referido, 1 cuenta de administración, 2 roles.

---

## 4 · Extremo a extremo

Panel con `php artisan serve --port 8322` y front con `astro preview --port 4399`, ambos
sobre la copia de trabajo. **Apagados al terminar por PID** (4399 y 8322 libres).

| # | Prueba | Resultado |
|---|---|---|
| a | La landing responde **200** y su HTML trae `Next-IA` y `Powered by Hefesto` | **OK** — 200 (115 022 B), `Next-IA` ×7, `Powered by Hefesto` ×4 |
| b | **El formulario de la whitelist envía un lead y el panel lo muestra** | **OK** — desde el navegador: `POST /api/waitlist` → **201 Created**, la landing muestra "Solicitud registrada: tus datos se enviaron al sitio de Hefesto…" y el lead aparece **como primera fila** de la whitelist del panel |
| c | Un correo repetido se rechaza | **OK** — **409 Conflict**, la landing muestra "Ya existe una postulación con ese correo." en el campo del correo, con `aria-invalid="true"` |
| d | El chatbot responde en modo `hardcoded` sin red | **OK** — respondió con el catálogo local; **cero peticiones** a webhook o n8n |
| e | El endpoint de alta de `docs/CONTRATO-WAITLIST.md` funciona con un lead sintético | **OK** — **201** `{"data":{"id":8,"status":"new","slot_type":"founder",...}}` |

Extras verificados:

- **Repetido con distinta capitalización** (`FORMULARIO.E2E@…` vs `formulario.e2e@…`) → **409**
  (normalización a minúsculas, tal como documenta el contrato).
- **Trampa anti-bot** (`website` con contenido) → **422** con mensaje por campo.
- **Validación** de payload incompleto → **422** con `errors` en español por campo.
- `GET /api/waitlist/cupos` → **200** `{"total":15,"used":3,"available":12}`; **cero PII**.
- `GET /api/chatbot/faqs` → **200**, **14 preguntas**, y **coinciden 14/14** (clave y texto)
  con la lista base de la landing (`astro-front/src/data/preguntas.ts`).
- **CORS real**: preflight `OPTIONS` desde el origen de la landing → **204** con
  `Access-Control-Allow-Origin: *`; el `POST` responde 201 con la misma cabecera.
- **Panel**: login OK; lead sintético visible en la whitelist; el Escritorio muestra
  **"Cupos usados 3 de 15 · 12 disponibles"**.

**Datos sintéticos: creados y borrados.** El panel de prueba corrió sobre una base
**copia** (`~/ai-worktrees/.../db-fresh.sqlite`); la base real del repo quedó intacta
(0 leads sintéticos en ella). Al terminar borré los 3 leads sintéticos que había creado.
No queda ningún servidor ni proceso mío vivo.

---

## 5 · Dato de despliegue (dejar dicho)

La URL de la API sale de **`PUBLIC_API_URL`**, una **variable de build** (Astro la inyecta
en el bundle; la landing es estática y no la elige el visitante).

- **Si `PUBLIC_API_URL` está vacía, la landing no hace ninguna petición**: el formulario
  avisa que no está configurado y los cupos quedan en «—». Es un estado **degradado pero
  honesto**, no un fallo silencioso.
- **CORS**: el `HandleCors` de Laravel cubre `api/*` con **cualquier origen**
  (preflight real verificado: 204 + `Access-Control-Allow-Origin: *`).
  **Pendiente, y NO aplicado** (es decisión de César): restringir `allowed_origins` al
  dominio de la landing en `filament-admin/config/cors.php`, que hoy no existe y usa el
  valor por defecto del framework. Con `allowed_origins: ['*']` el panel sirve el avatar
  por defecto de Filament desde `https://ui-avatars.com` (tercero); conviene revisar
  ambos puntos juntos.

---

## 6 · Capturas

Front — `/home/cesar/Dev/reports/personal/capturas/`:

```
next-ia-hero-claro.png        next-ia-hero-oscuro.png      next-ia-hero-scroll.png
next-ia-3d.png                next-ia-capas.png            next-ia-antes-despues.png
next-ia-cupos.png             next-ia-formulario-errores.png
next-ia-chatbot.png           next-ia-movil-390.png        next-ia-oscuro-completo.png
```

Panel:

```
next-ia-panel-escritorio-claro.png   next-ia-panel-escritorio-oscuro.png
next-ia-panel-whitelist-claro.png     next-ia-panel-whitelist-oscuro.png
next-ia-panel-formulario-errores.png  next-ia-panel-acciones-fila.png
next-ia-panel-preguntas-chatbot.png   next-ia-panel-foco-input.png
```

Aportadas por el vigilante (mismo directorio):

```
next-ia-vigilante-chatbot-foco.png          (chatbot abierto con el anillo de foco visible)
next-ia-vigilante-panel-whitelist-lead.png   (whitelist del panel con el lead sintético)
next-ia-vigilante-panel-cupos.png            (Escritorio con los 15 cupos: 3 usados, 12 libres)
next-ia-vigilante-formulario-duplicado.png   (formulario con el error de correo repetido)
```

Observaciones:
- `next-ia-hero-claro.png` y `next-ia-hero-oscuro.png` son **byte a byte idénticos**
  (mismo md5 `fabec6bb…`). La landing es **solo tema oscuro por diseño**:
  `<html class="dark">`, `<meta name="color-scheme" content="dark">`, `:root { color-scheme: dark }`
  y **cero** selectores `.light` o `prefers-color-scheme`. No hay versión clara que capturar.
- `next-ia-3d.png` sí muestra la escena 3D real (núcleo Rust/WASM con Go, PHP, Python y
  Astro alrededor), no el fallback SVG.
- El panel sí tiene modo claro y oscuro.

---

## 7 · Telegram

**Enviado**: `Next-IA: landing + panel + BD listos (front Astro, back Filament, base migrada, 29 commits, 56 tests)`

Números contados, no inventados: 29 commits (`git rev-list --count HEAD`) y 56 tests
(24 de vitest en el front + 32 de Pest en el panel, 105 aserciones).

---

## 8 · Pendientes (ninguno bloquea el cierre)

1. **`dc38bd6` no está en `main`.** El enchufe del formulario vive en
   `feature/minimax-landing-visual`; `main` está en `fe840a1`. Merge pendiente (no lo
   hago yo: nada de push, PR ni merge).
2. `PUBLIC_API_URL` vacía ⇒ la landing no manda nada. Hay que definirla en el despliegue.
3. Restringir `allowed_origins` de CORS al dominio de la landing: **decisión de César, no aplicado**.
4. `GET /api/waitlist/cupos` y `GET /api/chatbot/faqs`: la landing ya consume los cupos;
   el catálogo del chatbot sigue siendo el local (`src/data/preguntas.ts`), que **coincide
   14/14** con la lista base del panel.
5. `PUBLIC_N8N_CHAT_WEBHOOK_URL` vacío: el chatbot queda en `hardcoded`.
6. `PUBLIC_SITE_URL` vacío: `canonical` y `og:image` se resuelven a `http://localhost:4321/`.
7. El kit no cubre el foco de los inputs de texto del panel (sigue el anillo de Filament).
8. Sin correo al postulante al aceptarlo/rechazarlo y sin export CSV: no pedido.
9. La landing es solo tema oscuro: no hay versión clara que capturar ni que desplegar.
