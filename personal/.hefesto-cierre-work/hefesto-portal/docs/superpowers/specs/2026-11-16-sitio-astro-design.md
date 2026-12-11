# Sitio público de Hefesto en Astro + React — diseño

Fecha: 2026-11-16 · Rama: `feature/claude-sitio-astro` (base `feature/claude-api-contacto`, PR #26) · Slug: `sitio-astro`

## 1. Por qué

Regla de César (15-nov-2026) y Especificación Motor Hefesto v2026.11: lo público es **Astro + React** estático
(Cloudflare Pages) que habla con la API por túnel de Cloudflare; el backoffice Filament queda tras la VPN.
`hefesto-portal` no la cumple: su sitio público lo dibuja Laravel.

**Corrección al encargo:** el sitio público actual **no es Inertia, es Blade** (`routes/sitio.php`,
`resources/views/sitio/**`); Inertia vive solo en `/app` y `/consola`. Lo que se reemplaza a futuro son esas vistas Blade.

Esta etapa **construye el sitio nuevo al lado** del actual. No borra vistas, no cambia rutas ni código PHP.
El corte (apagar Blade, DNS, Pages) es otra etapa y exige que César vea antes las pantallas (**parada obligatoria**).

## 2. Dónde vive

**Directorio `frontend-astro/` dentro de este repo.** Razones:

- Es lo que genera el preset `--frontend=astro-react` de `hefesto-scaffold` (`frontend-astro/` en el repo del proyecto).
- La spec maestra pide consolidar: «no crear repos aislados»; API y sitio comparten contrato y se versionan juntos.
- `calify-fit` tiene Astro en la raíz porque no lleva backend Laravel propio: no es comparable.
- El repo ya tiene un subproyecto Node aislado (`e2e/`, con `package.json` propio, ignorado en git y en Docker).

No hace falta crear ningún repositorio remoto.

## 3. Inventario de lo que existe hoy (Blade) y su equivalente

| Hoy (Blade) | Sitio Astro | Idioma | Datos |
|---|---|---|---|
| `/` | `/` | es | `contenido-es` (portada, comun), `planes`, `faq-es`, `legal` |
| `/en` | `/en` | en | `contenido-en`, `planes`, `faq-en`, `legal` |
| `/plataforma` · `/en/platform` | igual | es · en | contenido, `planes` |
| `/estudio` · `/en/studio` | igual | es · en | contenido, `estudio` |
| `/precios` · `/en/pricing` | igual | es · en | contenido, `planes`, `estudio` |
| `/contacto` · `/en/contact` | igual | es · en | `POST /contacto` |
| `/contacto/enviado` · `/en/contact/sent` | igual | es · en | — |
| `/legal/terminos` · `/legal/privacidad` | igual | es | `legal` |
| `/legal/{terminos,privacidad}/vN` | igual (una por versión publicada) | es | `legal` |
| `/robots.txt` · `/sitemap.xml` | igual (estáticos del build) | — | rutas del build |
| `/asistente` | **fuera** (función apagada, sin API pública) | — | — |

Las direcciones se conservan idénticas, sin barra final (`build.format: 'file'`, `trailingSlash: 'never'`).

Secciones de la portada, en orden: hero · plataforma (maqueta con 3 pestañas) · proyectos (3 tarjetas con `<details>`) ·
estudio · proceso · experiencia · integraciones · novedades · planes · preguntas frecuentes · contacto.

## 4. Arquitectura

```
frontend-astro/
  astro.config.mjs        output static, react(), tailwind (vite), build.format file
  src/pages/              rutas es en la raíz, inglesas bajo en/
  src/layouts/Base.astro  salto al contenido, cabecera, <main id="contenido">, pie, SEO
  src/components/         .astro: Cabecera, Pie, Seo, Planes, CatalogoEstudio, Consulta, secciones/*
  src/components/FormularioContacto.tsx   ÚNICA isla React
  src/lib/api.ts          cliente de la API (simulado | real)
  src/lib/contenido.ts    reconstrucción de listas, marcadores, formato de precio
  src/lib/rutas.ts        tabla de rutas es/en (enlaces, hreflang, sitemap)
  src/i18n/formulario.ts  textos del formulario (no están en la API)
  src/fixtures/*.json     respuestas simuladas, con la forma exacta de la API
  src/styles/sitio.css    Tailwind 4 + tokens + componentes
  public/                 logo, favicon, sprite de tecnologías, tema.js, _headers
  tests/  e2e/  scripts/
```

**Sin React donde baste Astro.** Todo el contenido es HTML del build. JavaScript en el navegador:

- `public/tema.js`: guion clásico bloqueante en `<head>`; aplica `data-tema` antes del primer pintado.
- Un módulo pequeño de Astro: selector de tema, pestañas ARIA de la maqueta, cierre del menú con `Esc`.
- `FormularioContacto.tsx` (`client:load`): validación, Turnstile, envío y errores. Es lo único con estado real.

Sin `three.js`: la forja 3D es decorativa; queda el logo en imagen con el degradado CSS. Se evalúa después de la parada.

### Datos y modo simulado

Variables (patrón `PUBLIC_API_MODE` de `calify-fit`, valor por omisión seguro):

| Variable | Uso | Omisión |
|---|---|---|
| `PUBLIC_API_MODE` | `mock` \| `live` | `mock` |
| `PUBLIC_API_BASE_URL` | origen de la API, sin ruta (`https://api.…`) | — (obligatoria en `live`) |
| `PUBLIC_SITE_URL` | origen del sitio para canonical, hreflang y sitemap | `http://localhost:4321` |
| `PUBLIC_APP_URL` | origen del portal para «Ingresar» y registro | igual a `PUBLIC_SITE_URL` |
| `PUBLIC_TURNSTILE_SITE_KEY` | llave pública del widget | — (obligatoria en `live`) |

El prefijo `/api/v1/publico` es una constante del cliente (diferencia documentada con el contrato del scaffold).

- **`live`:** el build lee la API. Cualquier respuesta que no sea 2xx **rompe el build** (Pages conserva el deploy
  anterior). `planes` con 503 no rompe: la página muestra `planes.no_disponibles`, como hoy.
- **`mock`:** el build lee `src/fixtures/*.json`. Para que nunca se publique por error con datos de ejemplo, toda página
  lleva `<meta name="robots" content="noindex">`, `robots.txt` dice `Disallow: /` y el pie muestra «Datos de demostración».
  El formulario no carga Turnstile ni llama a la red: simula el 202.
- Los fixtures se **generan** desde las fuentes del repo (`lang/*/sitio.php`, catálogo del Estudio) con
  `scripts/generar-fixtures.php`, no se escriben a mano. Los planes de ejemplo son ficticios y lo dicen.
- El contenido llega aplanado (`plataforma.paneles.gestion.datos.0.1`): `contenido.ts` reconstruye objetos y listas.
  Una clave ausente falla el build en `live` con el nombre de la clave; nunca pinta la clave cruda.
- `texto` es texto plano: se pinta escapado, **nunca `set:html`**. La única excepción es `legal.cuerpo_html`, que el
  backend ya sanea (`MarkdownLegal`).
- Candado L19 (pedidos y registro): se deriva de `legal`. Si términos y privacidad vigentes están aprobados, los CTA
  enlazan a `${PUBLIC_APP_URL}/registro`; si no, muestran el texto `consulta.cerrada`. Un legal sin aprobar
  (`cuerpo_html: null`) muestra el aviso de borrador y `noindex`.

### Contacto

`POST {PUBLIC_API_BASE_URL}/api/v1/publico/contacto`, JSON, sin credenciales. Campos: `nombre`, `email`, `mensaje`,
`idioma`, `acepta_privacidad`, `cf-turnstile-response`, `web_url` (señuelo, vacío). Los campos `asunto` y `empresa` del
formulario Blade **no existen en la API** y se retiran.

| Respuesta | Pantalla |
|---|---|
| 202 | navega a `/contacto/enviado` (o `/en/contact/sent`) |
| 422 con `fields` | error junto a cada campo + resumen con `role="alert"`; foco al resumen |
| 403 | «formulario cerrado» (candado L19) |
| 429 | «demasiados mensajes» |
| red caída / 5xx | «no pudimos enviar… no se perdió lo que escribiste» |

Validación en el cliente con las mismas reglas del servidor (2–100, correo, 10–3000, casilla). Turnstile:
`data-action="contacto"`, `data-theme="auto"`, idioma de la página. Sin JavaScript el formulario no puede enviarse:
un `<noscript>` lo dice y ofrece el correo de contacto si está configurado.

### Diseño

Mismo sistema visual aprobado («Hefesto Studio»). `src/styles/sitio.css` **importa** `resources/css/hefesto-identidad.css`
(tokens `--hs-*`, fuente única compartida con la consola) y `resources/css/sitio/studio.css` (componentes): no se
duplican. Las vistas Blade se portan a componentes Astro conservando sus clases. Tema: `html[data-tema]`, `localStorage`
`hefesto-tema`, sin atributo sigue al sistema. Tipografía del sistema; ninguna fuente ni recurso de terceros salvo
Turnstile en la página de contacto.

### Accesibilidad (WCAG 2.2 AA) y rendimiento

Un `h1` por página, `lang` correcto, enlace de salto, foco visible, pestañas con patrón ARIA y flechas, menú móvil
`<details>` que cierra con `Esc`, áreas táctiles ≥ 24×24, `prefers-reduced-motion`, errores en texto asociados al campo,
el color nunca solo. Se verifica con axe en cada ruta, en claro y oscuro. Imágenes con dimensiones. Presupuesto:
≤ 120 KiB de JS por página (perfil «institucional» del scaffold).

### Seguridad

- `dist/_headers` (lo escribe el build, porque `connect-src` depende del origen de la API): una sola CSP para todo el
  sitio, `default-src 'self'`; `script-src 'self' https://challenges.cloudflare.com`; `style-src 'self'`; `connect-src`
  el origen de la API; `frame-src` Turnstile; `frame-ancestors 'none'`; más nosniff, Referrer-Policy y Permissions-Policy.
  Una sola política y no una por página: Cloudflare Pages suma las reglas que coinciden y dos CSP se intersectan.
  Ningún guion ni estilo en línea salvo el JSON-LD (que es un bloque de datos).
- XSS: texto de la API siempre escapado. SSRF: el navegador solo habla con un origen fijado en el build.
- Ningún secreto en el sitio: todas las variables son públicas. La llave secreta de Turnstile vive solo en el backend.
- Sin cookies, sin sesión, sin almacenamiento salvo `hefesto-tema`.

## 5. Verificación

- `npm run check` (`astro check` + `tsc --noEmit`), `npm test` (vitest: cliente, contenido, formulario, y el HTML de `dist/`).
- `npm run build` en modo simulado.
- `npm run test:e2e` (Playwright + axe sobre `astro preview`): cada ruta en claro y oscuro, teclado, tema, idioma, contacto.
- `npm run capturas`: cada pantalla en escritorio (1440×900) y móvil (390×844), claro y oscuro, página completa.

## 6. Qué queda fuera y qué bloquea el corte

Fuera de esta etapa: borrar o tocar vistas Blade, rutas o PHP; despliegue a Cloudflare Pages y su workflow; túnel;
webhook de reconstrucción; `/asistente`; forja 3D.

Bloqueantes conocidos del corte (trabajo de backend, no de este carril):

1. **Turnstile rechaza otro host.** `HttpTurnstileVerifier` exige que el `hostname` del token sea el de `APP_URL`.
   Con el sitio en otro dominio el contacto falla hasta admitir el host del sitio.
2. **Los textos del formulario y de «enviado» no están en la API** (`SiteContentSeeder` no copia `formulario_contacto`):
   van en `src/i18n/formulario.ts` y no se editan desde el panel.
3. **Las FAQ del sitio**: Blade las lee de `lang/`, la API de la tabla `faqs`. El sitio nuevo usa la API.
4. `CLAUDE.md` y `.ai/rules/sitio-publico.md` dicen que toda URL indexable es Blade: se enmiendan en el corte, no ahora
   (mientras Blade siga sirviendo el sitio, la regla sigue siendo cierta).
5. `API_PUBLICA_ORIGENES` debe incluir el origen del sitio (CORS del `POST`).
