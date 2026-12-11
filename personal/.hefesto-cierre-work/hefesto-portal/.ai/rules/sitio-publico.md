---
paths:
  - 'routes/sitio.php'
  - 'routes/sitio-interactivo.php'
  - 'routes/plantillas.php'
  - 'app/Http/Controllers/Sitio/**'
  - 'app/Http/Controllers/Plantillas/**'
  - 'app/Support/Sitio/**'
  - 'app/Support/Plantillas/**'
  - 'resources/views/sitio/**'
  - 'resources/views/sitio-interactivo.blade.php'
  - 'resources/views/components/sitio/**'
  - 'resources/css/sitio.css'
  - 'resources/js/sitio-interactivo/**'
  - 'resources/js/plantillas/**'
  - 'tools/paletas-de-entidad.php'
---

# El sitio público (landing)

Aplica a `routes/sitio.php`, `app/Http/Controllers/Sitio/**`, `app/Support/Sitio/**`,
`resources/views/sitio/**`, `resources/views/components/sitio/**`, `resources/css/sitio.css`
y `tools/paletas-de-entidad.php`.

- **Vigencia: hasta el corte a Astro** (spec `docs/superpowers/specs/2026-12-01-studio-a-portal-astro-design.md`,
  aprobada el 1-dic-2026). Estas reglas rigen mientras Blade sirva el sitio. Desde el corte, lo indexable lo
  sirve `frontend-astro/` con datos de `/api/v1/publico`; cada URL se conserva o lleva su 301, y la ruta Blade
  equivalente se retira o redirige en el mismo corte. Los orígenes del sitio van en `API_PUBLICA_ORIGENES`
  (CORS y hosts de Turnstile). Mientras tanto, nada de esto autoriza a tocar las vistas Blade del sitio.

- **Completo sin JavaScript; JavaScript solo como mejora (excepción del 2026-10-04, diseño
  «Hefesto Studio» aprobado por César).** Todo el contenido, la navegación, los planes, los
  legales y el idioma se dibujan en el servidor y funcionan con JS apagado
  (`e2e/tests/sitio.spec.ts` › «sin JavaScript»). En las páginas del grupo `sitio` el ÚNICO JS
  permitido son dos entries aislados declarados como `input` propio en `vite.config.js`, que no
  cargan Livewire ni Alpine (el tercero, `resources/js/sitio/asistente.js`, vive solo en
  `GET /asistente`, ver la excepción del FAQ más abajo):
  `resources/js/sitio-tema.js` (guion CLÁSICO en el `<head>`: aplica el tema elegido antes del
  primer pintado; `AppServiceProvider` le quita el `type="module"`) y `resources/js/sitio.js`
  (módulo: tema, pestañas, menú, progreso). Ningún `<script>` EN LÍNEA salvo el JSON-LD con
  `@cspNonce`, ningún `on*=` en atributos; los entries los autoriza `script-src 'self'` (la
  política del sitio no lleva `'strict-dynamic'`, y por eso un 304 con nonce viejo sigue sirviendo).
  `PortadaTest`, `SitioStudioTest` y `LandingTest` lo vigilan.
- **three.js solo en un fragmento diferido.** `resources/js/sitio/forja.js` se pide con
  `import()` desde `sitio.js` después del `load` y en tiempo ocioso, y solo si pasan las cuatro
  guardas de `resources/js/sitio/guardas.js` (sin `prefers-reduced-motion`, sin `saveData`,
  `deviceMemory` ≥ 4, `hardwareConcurrency` > 2) y hay WebGL. Debajo siempre queda el logo en
  imagen y el degradado CSS. Nunca se importa `three` desde el entry. WebKit tiene su proyecto
  acotado (`webkit-sitio` en `e2e/playwright.config.ts`).
- **Sin GSAP en el sitio.** Las entradas al hacer scroll del diseño original (GSAP
  ScrollTrigger) se portaron a `animation-timeline: view()` dentro de `@supports` y de
  `prefers-reduced-motion: no-preference`, con `animation-range` en px. Nada de la portada entra
  desde opacidad 0 (el `<h1>` y el logo son el LCP).
- **localStorage solo para la preferencia de tema** (`hefesto-tema`), siempre en try/catch. El
  idioma NO va en almacenamiento ni cookie: va en la URL.
- **Sin sesión.** Las rutas van en el grupo `sitio` (bootstrap/app.php), no en `web`: no hay
  cookies, no hay CSRF. Un formulario público NO va acá: va al portal (`/portal`).
- **Direcciones desde `app.url`.** Canonical, Open Graph y sitemap usan
  `App\Support\Sitio\Direccion`; nunca `url()->current()` ni el host de la petición. Los
  assets de `@vite` salen igual: `Vite::createAssetPathsUsing()` en `AppServiceProvider::boot()`
  fuerza que toda URL de asset sea relativa a la raíz (`/build/…`), no absoluta con el host
  de la petición (`asset()` de fábrica) ni con `app.url`. La portada se sirve con
  `Cache-Control: public, s-maxage=300`: un `Host` forjado en una petición cacheada, sin
  este resolver, quedaría escrito en el `<link>`/`<script>` servido a todo el mundo durante
  esos 300 s.
- **Enlaces internos relativos.** `route($nombre, [], false)`; nunca `route()` a secas ni
  `url()->current()`: el HTML no puede depender del host de la petición (lo vigila
  `PortadaTest`).
- **Idioma en la URL.** Español sin prefijo (nombres `sitio.*` de siempre), inglés bajo `/en`
  (`sitio.en.*`), fijado por `App\Http\Middleware\IdiomaDelSitio` en CADA petición (Octane).
  Textos en `lang/{es,en}/sitio.php` con las mismas claves (`SitioStudioTest`). Enlaces con
  `App\Support\Sitio\Idioma::ruta()`; `hreflang` + `x-default` en el `<head>`. Las legales
  existen solo en español (textos aprobados por el abogado).
- **Colores desde tokens.** La identidad de producto de Hefesto Studio son los `--hs-*` de
  `resources/css/hefesto-identidad.css` (importada por `sitio.css` y por `consola.css`: fuente única; bloques `IDENTIDAD-HEFESTO-CLARO/OSCURO`, contraste medido por
  `PaletaHefestoStudioTest`); las vistas usan clases de `resources/css/sitio/studio.css` o las
  utilidades semánticas. El bloque `--marca-*` sigue siendo el contrato del scaffold. Ningún hex en vistas ni en utilidades. La paleta neutra del
  scaffold vive entre los marcadores de `sitio.css` y el generador la reemplaza; las paletas
  están en `tools/paletas-de-entidad.php` y `PaletaDelSitioSigueLaEntidadTest` mide el contraste.
  Utilidades: `bg-lienzo`, `text-tinta`, `text-atenuado`, `bg-acento`, `text-sobre-acento`, `border-borde`, `bg-acento-fuerte` (hover de botones: contrasta en los dos modos).
- **Cacheable.** `Cache-Control: public` + ETag. Lo que se muestre tiene que ser igual para
  todo el mundo: nada que dependa de sesión, usuario o petición.
- **ETag sin nonce.** La portada calcula su ETag sobre el HTML con el nonce de CSP quitado
  (`PortadaController`): el nonce cambia por petición y un ETag automático nunca daría 304; un
  ETag desde configuración no cambiaría en un deploy. Si se agrega otra página pública
  cacheable, se copia ese patrón, nunca el «marcador de nonce» que prohíbe
  `cabeceras-y-csp.md`. Si alguna vez la portada lleva un `<script @cspNonce>` ejecutable,
  deja de poder llevar ETag: un 304 reusa el cuerpo con el nonce viejo bajo una cabecera con
  nonce nuevo.
- **Accesible por defecto.** Skip link primero, landmarks con nombre, un solo `<h1>`,
  `:focus-visible` de 2 px, área táctil ≥ 44 px, movimiento solo con
  `prefers-reduced-motion: no-preference` y pausable. `e2e/tests/sitio.spec.ts` lo mide con axe
  en claro y oscuro (las entradas por scroll solo se desplazan: nada queda atenuado por estar
  fuera del visor).
- **Nada simulado.** Ni formularios ni `<dialog>` en la landing: los pedidos van al flujo real
  del portal (`x-sitio.consulta` → `/app/estudio/nuevo` o `/registro`) y, con el candado L19
  cerrado, se dice en texto. Los montos de maqueta llevan `data-ejemplo` y rótulo «ejemplo».
- **Nuevas URLs públicas** se registran en el sitemap con `Sitemap::agregar()` desde un
  service provider, y se prueban en `SitemapTest`.
- **Excepción: el FAQ del asistente (`<x-sitio.asistente />`).** En la LANDING es solo una
  tarjeta estática (texto con el aviso de IA y un enlace a `/asistente`): sin formulario, sin
  `@vite` propio, sin sesión, y oculta si la feature `asistente-ia` está apagada o L19 cerrado
  (`WidgetDelFaq`; es igual para todos, así que sigue siendo cacheable). Se enchufa en UN solo
  lugar: el punto de enchufe del parcial `sitio/partials/faq.blade.php` (`<x-dynamic-component>`
  con guarda `view()->exists`), no en `portada.blade.php`. El formulario
  (`<x-sitio.asistente completo />`) vive en `GET /asistente`, que está en el grupo `web`
  (sesión + CSRF + Turnstile, `sin-cache`) y funciona sin JS; `resources/js/sitio/asistente.js`
  solo lo mejora y es el único entry que esa página agrega a los dos del sitio. No agregar ese
  `@vite` a ninguna página del grupo `sitio`. `e2e/tests/asistente.spec.ts` lo vigila.
- **Pantallas públicas interactivas (D1, plantillas).** Inertia + React público vive SOLO en
  `routes/sitio-interactivo.php` (grupo sin `web`: `NoncePorPeticion`, `AddCspHeaders` con la
  política del sitio, `CabecerasDeEndurecimiento`, `HandleInertiaDelSitio`, `feature:…`).
  Sin sesión, cookies ni CSRF; `Cache-Control: no-cache`; `<meta name="robots"
  content="noindex,follow">` y canonical a la ficha Blade; props solo Data classes
  (`PropsDelSitioSonDataTest`); `share()` solo `app.nombre` e `idioma`. Ninguna ruta del grupo
  `sitio` renderiza Inertia (`FronteraDeLaConsolaTest`).
- **Vista previa de plantillas = documento en sandbox.** `routes/plantillas.php` sirve el HTML
  saneado con `PoliticaDeVistaPrevia` (`default-src 'none'`, `sandbox allow-scripts`, sin
  `allow-same-origin`/`allow-forms`/`allow-popups`/`allow-downloads`, `frame-ancestors
  'self'`) y `X-Robots-Tag: noindex`. El runtime (`resources/js/plantillas/vista-previa.js`)
  es un guion CLÁSICO sin `import`/`export`: un módulo pedido desde un origen opaco viaja en
  modo CORS y `/build/*` no manda `Access-Control-Allow-Origin`. Sin GSAP, nunca.
