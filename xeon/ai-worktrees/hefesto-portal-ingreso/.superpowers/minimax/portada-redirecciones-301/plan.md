# Plan: lo comercial sale de hefesto-studio.cl con 301 uno a uno (matriz única en Astro y Blade) y la portada Blade pasa a la tesis

## Correcciones 11-dic

- Plan nuevo, nacido de partir `hefesto-portada-ingreso` en dos (crítica del 11-dic): esta es la parte «portada y 301». Trae la Tarea 4 del plan original; la parte «ingreso, MFA y 429» quedó en `hefesto-portada-ingreso`.
- Las correcciones 2, 3, 4, 5, 9 y 12 de la ronda 6 ya están escritas dentro de la tarea (no hay apéndice que «prevalezca»); las demás viven en los sub-planes 1 a 3.
- El sitemap, robots y canonical salen de aquí: los hace `portada-sitemap-canonical`, que se construye antes. Aquí solo se prueba que ninguna ruta del mapa vuelve al sitemap.
- Compuerta de los 301 como script versionado (`tools/dev/comprobar-destinos-301.sh`), probado con un `curl` falso y corrido a mano por César antes de publicar.
- `e2e/tests/asistente.spec.ts` ya no se borra entero: queda una prueba del `POST /asistente/faq` sin JavaScript.
- Dependencias abiertas a la vista: D7, D8, `hefesto-sso-oidc`, D9 y contenido real en los destinos.
- Líneas de `routes/web.php` y `PortadaController` re-verificadas en `develop` 92704f5 (el grupo del asistente está ahora en `:178-191` y el contacto en `:210-222`).

Sub-plan 4 de 4 de `hefesto-portada-ingreso` (ronda 6). Orden: `portada-marca-textos` → `portada-astro-tesis` → `portada-sitemap-canonical` → **`portada-redirecciones-301`**.

- Repo `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`.
- Requisitos de César (2026-12-10): en hefesto-studio.cl no hay precios, catálogo ni formularios de cotización. Herramientas e IA van a Next-IA (`next-ia.cl`); webs, MVPs y estudio, a Next-IA Sitios (`sitios.next-ia.cl`). Matriz 301 de una fila por ruta, con y sin `/` final, conservando la query y nunca en bloque a `/`.
- Matriz: `docs/matriz-ecosistema-hefesto.md` (este worktree). Fuente ejecutable: `resources/redirecciones-comerciales.json`.
- Regla del 15-nov: sitio público en Astro (`frontend-astro/`); ingreso en Laravel (Blade).

## Requisitos previos (se comprueban antes de la Tarea 1)

- `portada-marca-textos`, `portada-astro-tesis` y `portada-sitemap-canonical` construidos en esta rama (sus commits presentes en `git log`). Esta tarea usa las claves `corporativo.*` y `meta.descripcion` nuevas, la cabecera y el pie corporativos del Astro y el sitemap de cuatro páginas. Si falta alguno, `bloqueo.md` y no se sigue.
- La rama, rebasada sobre `origin/develop` (Paso 0 de `portada-astro-tesis`).

## Dependencias abiertas (deciden otros; no bloquean el build, sí la publicación)

- **D7** (texto legal sobre la Ley 21.719) y **D8** (`/registro`): los decide César. Este plan no toca `/registro` ni lo legal.
- **`hefesto-sso-oidc`**: el ingreso con SSO va en su plan; aquí `/ingresar` solo tiene que seguir respondiendo 200.
- **D9**: destino de `/precios` (`next-ia.cl/precios` hoy; el agente de Sitios propone `sitios.next-ia.cl/precios/`). Si cambia, se cambia SOLO el JSON.
- **Contenido en los destinos.** Un 301 queda en la caché de navegadores y buscadores. No se publica hasta que cada destino del mapa responda 200 con contenido real (compuerta de la Tarea 1).
  PENDIENTE DE CONFIRMAR: que next-ia.cl y sitios.next-ia.cl tengan publicadas las páginas destino (`/plataforma`, `/precios`, `/preguntas`, `/asistente`, `/estudio/`) antes del release. Lo confirma César con el script de la compuerta.

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia). Ningún otro uso de Docker; no se levantan ni reinician contenedores.

## Diagnóstico

1. Rutas comerciales:
   - Astro: `src/lib/rutas.ts` (`RUTAS`) y `src/pages/`.
   - Blade: `routes/sitio.php:42-44` y `:61-63`. Van por nombre `sitio.plataforma|estudio|precios`, que resuelve `app/Support/Sitio/Idioma.php:29,44-54` y usan `resources/views/components/sitio/cabecera.blade.php:23-27,62,71` y `resources/views/sitio/partials/hero.blade.php:23`.
   - Contacto Blade: `routes/web.php:210-222` en `develop` 92704f5 (el `foreach` de GET y POST, nombres `sitio.contacto*` y `sitio.en.contacto*`).
   - Página del asistente: `routes/web.php:178-191` en `develop` 92704f5 (el `Route::get('/', PaginaDelAsistenteController::class)` está en `:184`), dentro del grupo `feature:asistente-ia`.
   - Si en la rama las líneas se corrieron, se ubican por contenido.
2. Blade comercial: vistas `resources/views/sitio/{plataforma,estudio,precios,asistente}.blade.php`, partials de `resources/views/sitio/partials/` y controladores `app/Http/Controllers/Sitio/{Plataforma,Estudio,Precios}Controller.php` y `app/Http/Controllers/Asistente/PaginaDelAsistenteController.php`. La portada Blade (`resources/views/sitio/portada.blade.php:8-20`) tiene doce bloques comerciales.
3. Tests que fijan lo retirado:
   - Astro: `frontend-astro/tests/dist.test.ts:9-29` (`RUTAS_ESPERADAS`), `paginas.test.ts`, `rutas.test.ts`, `planes.test.ts`, `contacto.test.ts`, `formulario.test.tsx` y `e2e/rutas.ts`.
   - `frontend-astro/e2e/sitio.e2e.ts`: `:98-130` (usan `/precios`), `:132-140` (`/plataforma`), `:142-158` (pestañas), `:160-171` (sin JS en `/plataforma`, `/preguntas`, `/contacto`), `:193-218` (formulario de contacto). `astro preview` no aplica `_redirects`, así que en e2e una ruta retirada no se puede probar como 301.
   - Laravel: `tests/Feature/Sitio/*`, `tests/Feature/Contacto/*`, `tests/Feature/Landing/LandingTest.php`, `tests/Feature/Asistente/WidgetDelFaqTest.php` (asevera `/asistente` 404 en `:37`, 503 en `:44`, 200 en `:62` y `:76`, la tarjeta en `/` en `:50-53` y `from('/asistente')` en `:117` y `:140`).
   - `tests/Feature/Contacto/CupoDeContactoTest.php:86-123` hace `post('/contacto')`; el limitador `contacto` (`AppServiceProvider.php:514`) también lo usa la API (`routes/api-publica.php:31`), que se queda.
   - e2e Blade: `e2e/tests/sitio.spec.ts` y `e2e/tests/asistente.spec.ts` (proyecto `asistente` en `e2e/playwright.config.ts:61-62`; su prueba «funciona sin JavaScript» parte de `GET /asistente`, `:109-118`).
4. `PortadaController` (`app/Http/Controllers/Sitio/PortadaController.php:24-36`) pide `CatalogoPublico` y degrada la portada si no hay planes.
5. `ConsultaFaqController.php:36` renderiza `sitio.asistente`: la vista se conserva aunque se retire su `GET`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un mapa de redirecciones validado por una función pura, rutas y vistas; no hay tres variantes de un mismo comportamiento.

## Convenciones de verificación

- PHP: `tools/dev/test-aislado.sh portada-301 <rutas de test>`. Requisito: el stack del checkout principal corriendo (`<prefijo>-app-frankenphp` y `<prefijo>-app-mariadb`), comprobado con `docker inspect`. Si no corre, el constructor NO levanta contenedores: puede fijar `TEST_AISLADO_IMAGEN` a la imagen de `docker-compose.yml` si ya existe localmente; si tampoco, `PENDIENTE: stack sin levantar` en `bloqueo.md`. Eso es pendiente, nunca verde.
- Cada comando PHP termina en `2>&1 | tee /tmp/portada-redirecciones-301.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/portada-redirecciones-301.log && grep -qE "[0-9]+ passed" /tmp/portada-redirecciones-301.log`. Rojo PHP válido solo con `N failed`: `… 2>&1 | tee /tmp/portada-redirecciones-301.log; ! grep -qE "[0-9]+ failed" /tmp/portada-redirecciones-301.log` con `--rojo`.
- Astro: `cd frontend-astro && npm ci` si falta `node_modules`; todo build es `PUBLIC_API_MODE=mock npm run build` antes de `vitest`. Playwright corre en local; sin navegador, `PENDIENTE: e2e sin navegador` en `bloqueo.md`. «No tests found» es rojo.
- e2e Blade (`e2e/tests/*`): el stack monta el checkout PRINCIPAL, no este worktree. El constructor escribe los cambios, NO los cuenta como verde desde el worktree y anota `PENDIENTE: e2e Blade en CI tras publicar` en `bloqueo.md`.
- Formato PHP: `vendor/bin/pint --format agent` sobre los PHP cambiados respecto de `origin/develop`, seguido de `git diff --exit-code -- '*.php'` (la regla del repo prohíbe `pint --test`). PHPStan nivel 8 corre en GitHub con `ci-github.sh` cuando el coordinador publique.
- Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA.
- Tests existentes: se cambian SOLO las aserciones listadas, al valor indicado; un test de una página retirada se convierte en test de su 301, no se borra; solo se borran los archivos y los `it` que la tarea nombra.

## Tarea 1: retirar lo comercial con 301 (matriz única en Astro y Blade) y dejar la portada Blade con la tesis

Archivos nuevos:
- `resources/redirecciones-comerciales.json`: la ÚNICA fuente del mapa.
- `docs/matriz-ecosistema-hefesto.md` (hoy sin seguimiento): se commitea junto con el JSON en esta tarea, sin cambiar su contenido salvo que contradiga al plan (el plan manda).
- `app/Support/Sitio/RedireccionesComerciales.php`: `public static function validar(array $mapa): array` y `public static function cargar(): array` (lee el JSON y lo valida).
- `app/Http/Controllers/Sitio/RedireccionComercialController.php`: controlador invocable.
- `resources/views/sitio/partials/corporativo.blade.php`.
- Tests: `tests/Feature/Sitio/RedireccionesComercialesTest.php`, `tests/Feature/Sitio/ValidacionDeRedireccionesTest.php`, `tests/Feature/Sitio/PortadaSinCatalogoTest.php`, `frontend-astro/tests/redirecciones.test.ts` y `frontend-astro/tests/compuerta-301.test.ts`.
- `tools/dev/comprobar-destinos-301.sh`: la compuerta de publicación de los 301 (contrato abajo).

Rutas y vistas en Laravel:
- `routes/sitio.php`: salen las rutas de `:42-44` y `:61-63` y se registra el mapa.
- `routes/web.php:178-191` (`develop` 92704f5; en el plan original, `:170-178`): se borra `Route::get('/', PaginaDelAsistenteController::class)` del grupo. `POST /asistente/faq` no se toca, y la vista `resources/views/sitio/asistente.blade.php` se CONSERVA porque la renderiza `ConsultaFaqController.php:36`.
- Efecto conocido (va al informe para César): sin JavaScript, el error de validación de `POST /asistente/faq` redirige a `/asistente#…`, que ahora rebota a next-ia.cl. Retirar también `POST /asistente/faq` lo decide César; este plan no lo hace.
- `routes/web.php:210-222` (`develop` 92704f5; en el plan original, `:202-214`): salen los GET y POST públicos de contacto y sus nombres.
- `app/Http/Controllers/Sitio/PortadaController.php` (corrección 5 de la ronda 6): se quitan `CatalogoPublico` y `$planes` (`:24-36`) y la rama `RespuestaPublica::degradada`; se conserva `conEtag`. La portada ya no depende del catálogo.
- Enlaces fuera del sitio público (corrección 9 de la ronda 6): cada uso de una ruta retirada fuera del sitio público (correos, vistas del portal, JS) se reemplaza por la URL absoluta del destino leída con `RedireccionesComerciales::cargar()[$desde]`, nunca escrita a mano.
- `app/Support/Sitio/Idioma.php:29`: `PAGINAS_BILINGUES = ['portada']`. `ruta()` (`:44-54`) NO se toca: también resuelve `legal.*`, y una página retirada ya falla sola con `RouteNotFoundException` (lo vigila el `git grep` de esta tarea).
- `resources/views/components/sitio/cabecera.blade.php` y `pie.blade.php`: la misma navegación y el mismo pie corporativos que dejó el Astro en `portada-astro-tesis` (Tarea 2 de ese plan). El botón de movimiento (hoy en `resources/views/sitio/partials/hero.blade.php:38-39`, que se retira) pasa a la cabecera, dentro de `.header-actions`, uno solo: `<button type="button" data-movimiento hidden data-texto-pausar="{{ __('sitio.corporativo.pausar') }}" data-texto-activar="{{ __('sitio.corporativo.reanudar') }}">`, sin `aria-pressed` (contrato de `resources/js/sitio.js:23-53`).
- `resources/views/sitio/portada.blade.php`: incluye SOLO `sitio.partials.corporativo`, y su descripción usa `__('sitio.meta.descripcion')` en los dos idiomas (hoy `:7` usa `config('sitio.descripcion')` en español, que por defecto es comercial, `config/sitio.php:43`).
- `resources/views/sitio/partials/corporativo.blade.php`:
  - pinta Hero, QueEs, Lineas y Confianza con las claves `corporativo.*`, con el mismo orden e ids que la portada Astro de `portada-astro-tesis`;
  - usa el mismo marcado del Hero que Astro: `<section id="inicio" class="hero">`, `<div class="scene" id="forge-scene" …>` con `img.scene-fallback`, `#forge-canvas` y `#fire-background`, que ya estilan `resources/css/sitio/studio.css:322-416` (`.hero`, `.scene`, `.fire-shade`, `.scene canvas`) y `forja.js`;
  - tiene un solo `<h1>`.
- El sitemap de Laravel (`AppServiceProvider.php:197-210`) ya quedó en cuatro páginas en `portada-sitemap-canonical`: aquí NO se toca.

Astro:
- `frontend-astro/scripts/escribir-estaticos.mjs`:
  - lee el JSON de `process.env.REDIRECCIONES_JSON` o, por defecto, de `../../resources/redirecciones-comerciales.json` resuelto relativo al propio script (`new URL(…, import.meta.url)`), nunca relativo al `cwd`;
  - lo valida igual que `RedireccionesComerciales::validar` (mismas reglas, incluidos los prefijos protegidos con semántica de segmento, ver Contrato); si falla, `process.exit(1)` ANTES de escribir nada en `dist/`;
  - escribe `dist/_redirects`;
  - la CSP que escribe (`:67,72`) deja de autorizar `challenges.cloudflare.com`: sin el formulario de contacto, Turnstile ya no se usa en el Astro. `tests/estaticos.test.ts:61` pasa de exigirlo a prohibirlo;
  - `PAGINAS` ya quedó en cuatro páginas en `portada-sitemap-canonical`: no se toca.
- Se borran de Laravel, después de confirmar con `git grep` que nada más los usa:
  - las vistas `resources/views/sitio/{plataforma,estudio,precios}.blade.php` (NO `asistente.blade.php`);
  - los controladores `app/Http/Controllers/Sitio/{Plataforma,Estudio,Precios}Controller.php` y `app/Http/Controllers/Asistente/PaginaDelAsistenteController.php`;
  - cada partial de `resources/views/sitio/partials/` que, tras el cambio, ningún `@include` ni componente nombre (`git grep` vacío), salvo `corporativo.blade.php`;
  - `resources/views/contacto/formulario.blade.php` si queda sin uso.
  - Se conservan `RateLimiter::for('contacto')` (lo usa `routes/api-publica.php:31`), `resources/catalog/estudio.json` y todo lo de «Fuera de alcance».
- Se borran del Astro:
  - las páginas `src/pages/{plataforma,estudio,precios,como-trabajamos,preguntas,contacto}.astro`, `src/pages/contacto/enviado.astro`, `src/pages/en/{platform,studio,pricing,how-we-work,faq,contact}.astro` y `src/pages/en/contact/sent.astro`;
  - en `src/lib/rutas.ts`, todas las entradas de `RUTAS` salvo `portada`;
  - los componentes que queden sin uso (`git grep` vacío), entre ellos `FormularioContacto.tsx`, `CatalogoEstudio.astro`, `Planes.astro` y las secciones viejas.

Tests existentes del Astro:
- `tests/dist.test.ts:9-29`: `RUTAS_ESPERADAS` queda con `/`, `/en`, `/legal/terminos`, `/legal/privacidad` y `/legal/terminos/v1`.
- `tests/dist.test.ts`: salen los `it` de páginas retiradas (`:137-153`), los tres `it` de `:193-214` (el `describe('páginas interiores')` de `:192-232` SE QUEDA con `:216-231`: legal, el `aria-current` reescrito en `portada-astro-tesis` y el 404) y el `describe('contacto')`.
- `tests/estaticos.test.ts`: caso nuevo «rechaza un mapa inválido sin escribir _redirects». Por cada destino malo (`https://next-ia.cl.evil.com/x`, `http://next-ia.cl/x`, `https://next-ia.cl:8443/x`, `https://next-ia.cl/`, `https://next-ia.cl/x?a=1`) y por el `desde` `/ingresar`, escribe un JSON temporal, ejecuta el script con el mismo arnés del archivo (`DIST_DIR` temporal, `:37-40`) más `REDIRECCIONES_JSON`, y espera código distinto de 0 y que `<DIST_DIR>/_redirects` no exista. Con la misma regla de segmento que PHP (corrección 12): `/up/x` como `desde` sale distinto de 0 y `/upx` sale 0 y escribe `_redirects`.
- `tests/estaticos.test.ts:87-99` (el `it` de peso; la lista del sitemap de `:79-85` ya la cambió `portada-sitemap-canonical`):
  - `paginas.length` debe ser ≥ 5;
  - el chequeo de peso deja de exceptuar contacto: todas las páginas pesan menos de 20 KiB de JS inicial.
- `e2e/rutas.ts`: quedan solo portada, en-portada y las legales.
- Se **borran** `tests/planes.test.ts`, `tests/contacto.test.ts` y `tests/formulario.test.tsx`, que solo prueban lo retirado.
- `tests/paginas.test.ts` y `tests/rutas.test.ts` se ajustan a las páginas que quedan.

Tests existentes de Laravel, archivo por archivo:
- `tests/Feature/Contacto/ContactoTest.php`: cada `it` que hace GET a `/contacto` o `/en/contact` pasa a comprobar el 301 con el `Location` del mapa; cada `it` que hace POST al formulario web se borra. Se agrega uno: `post('/contacto', [...])` responde 405 y no crea ningún mensaje de contacto.
- `tests/Feature/Contacto/CupoDeContactoTest.php`:
  - `:83-93` y `:95-113` (los dos `it` del formulario Blade): se BORRAN. Solo prueban el controlador retirado; pasados a la API, uno repetiría `:52-64` y el otro pasaría en vacío porque la API encola el correo y el `beforeEach` hace `Queue::fake()`.
  - `:115-127`: dos `postJson('/api/v1/publico/contacto', …)` completos, el primero 202 y el segundo 429, con `Mail::assertNothingSent()`. Si la API responde otro estado de éxito, se usa el que asevera `tests/Feature/ApiPublica/ContactoPorLaApiTest.php`.
  - Los demás `it` no cambian.
- El controlador del formulario web de contacto (el de `routes/web.php:210-222`) queda sin rutas y se borra, salvo que `git grep` muestre otro uso.
- `tests/Feature/Asistente/WidgetDelFaqTest.php` (corrección 4 de la ronda 6):
  - `:37` y `:44` (`/asistente` 404 y 503 con la feature apagada o caída): pasan a 301 con `Location` `https://next-ia.cl/asistente`, porque la redirección vive fuera del grupo de la feature.
  - `:62` (`/asistente` 200): se reescribe completo. Hace `post('/asistente/faq', ['pregunta' => '¿Hay periodo de prueba gratis?', 'cf-turnstile-response' => 'x'])->assertOk()` y conserva sobre esa respuesta las aserciones del formulario que hoy hace sobre el GET.
  - `:76` (`/asistente` 200): se reescribe completo y comprueba `no-store` y `challenges.cloudflare.com` en la CSP de esa misma respuesta POST.
  - El 301 de `GET /asistente` (con y sin la feature encendida) va en un `it` aparte, con `Location` `https://next-ia.cl/asistente`.
  - `:50-53` (tarjeta del asistente en `/`): pasa a comprobar que la portada NO trae la tarjeta.
  - `:117` y `:140` (`from('/asistente')`): no cambian.
  - `:144` (`get('/asistente')->assertSee('Error:', false)`): pasa a `assertStatus(301)` con `Location` `https://next-ia.cl/asistente`. Se pierde el error en texto sin JavaScript (mismo efecto ya declarado para César).
- `tests/Feature/Contacto/BordeDeLosCamposTest.php`: se borra el `it` de `:11-25` (lee la vista retirada); el de `:27` se queda.
- `tests/Feature/Sitio/PortadaTest.php`: se reescribe contra la portada nueva (`<h1>` «La empresa detrás de Next-IA.», ids `inicio`, `hefesto`, `lineas` y `confianza`, sin enlaces a rutas retiradas).
- `tests/Feature/Sitio/SitioStudioTest.php`: el dataset de `:54-63` queda en `['/', '/en']` más las páginas legales (los 301 los cubre `RedireccionesComercialesTest`).
- `tests/Feature/Sitio/SitioStudioTest.php` y `SitioRedisenoTest.php`: se borran SOLO los `it` que aseveran bloques retirados (plataforma, estudio, planes, proyectos, proceso, preguntas, contacto, integraciones, experiencia). Se quedan los de forja, `scene-fallback`, botón de movimiento, paleta, CSP y cabeceras, ajustando solo literales de marca («Hefesto Studio» → «Hefesto»).
- `tests/Feature/Sitio/CacheDeLaPortadaTest.php` y `PaletaHefestoStudioTest.php`: no cambian, salvo literales de marca o de texto de la portada. Única excepción (corrección 5): si `CacheDeLaPortadaTest` asevera la degradación de `/` cuando falla el catálogo, esa aserción pasa a «`/` responde con `Cache-Control` público y `ETag`».
- Test nuevo `tests/Feature/Sitio/PortadaSinCatalogoTest.php` (corrección 5): con `app()->instance(RegistryReader::class, (new FakeRegistryReader)->fallarCon(new RuntimeException('caído')))` (mismo patrón que `tests/Feature/App/VueltaDeFlowTest.php:267`; el doble es `App\Registry\FakeRegistryReader`), `get('/')` responde 200 con `Cache-Control` público y `ETag`, sin la respuesta degradada.
- `tests/Feature/Landing/LandingTest.php` (corrección 2 de la ronda 6, autorizado): el `it` de `:41-50` se reescribe contra la portada nueva (`<h1>` y enlaces legales); los `it` de `:68-128` se borran (sus 301 los cubre `RedireccionesComercialesTest`); los datasets de `:52-66`, `:130-138` y `:140-144` quedan en `['sitio.portada', 'sitio.legal.terminos', 'sitio.legal.privacidad']`.
- Regla general (corrección 2): todo test fuera de las carpetas listadas que asevere contenido viejo de `/` se reescribe contra la portada nueva. Barrido obligatorio, debe quedar vacío: `git grep -nE "Forjamos tu|Quiero mi sistema|#planes|\.dashboard" -- tests e2e`.
- e2e Blade (corrección 3 de la ronda 6, con el ajuste de la crítica del 11-dic):
  - `e2e/tests/sitio.spec.ts`: `:64` queda solo `['portada','/']`; `:119-133` se reescribe con «La empresa detrás de Next-IA.», `dl`, `#lineas`, `#confianza` y `.scene-fallback`; `:135-140` busca el enlace «Ingresar»; `:158-167` se borra; `:45` cambia `/plataforma` por `/legal/privacidad`.
  - `e2e/tests/asistente.spec.ts` NO se borra entero (quitaría toda la cobertura e2e del FAQ). Todas sus pruebas actuales parten de `GET /asistente` o de la tarjeta de la landing, que se retiran: se borran (y los ayudantes que queden sin uso), y queda UNA prueba nueva, «el POST /asistente/faq sin JavaScript responde la pantalla con el texto del servidor»: en un contexto con `javaScriptEnabled: false`, abre `/ingresar` solo para obtener la sesión y el `_token` (`input[name="_token"]`), hace `page.request.post('/asistente/faq', { form: { _token, pregunta: '¿Qué planes hay?' } })` con los mismos campos que envía el formulario de `resources/views/sitio/asistente.blade.php`, y asevera 200, `Cache-Control` con `no-store` y que el cuerpo trae `data-asistente-salida` con texto. El proyecto `asistente` de `e2e/playwright.config.ts:61-62` se queda.
  - Todo esto sigue como `PENDIENTE: e2e Blade en CI tras publicar`.
- Cualquier otro test de `tests/Feature/Sitio/*` que visite una ruta retirada pasa a comprobar su 301.
- Barrido obligatorio: `git grep -nE "/(plataforma|estudio|precios|contacto|preguntas|como-trabajamos|asistente)['\"/?]|en/(platform|studio|pricing|contact|faq|how-we-work)|sitio\.(en\.)?(plataforma|estudio|precios|contacto)" -- tests e2e frontend-astro/e2e frontend-astro/tests`. Cada coincidencia que haga GET a una ruta retirada pasa a probar su 301 (PHP) o se reescribe sobre `/` (e2e, donde no hay `_redirects`); `POST /asistente/faq` y `/api/v1/publico/contacto` no cuentan. En particular, `e2e/tests/sitio.spec.ts:45` cambia `/plataforma` por `/legal/privacidad`.
- No cambian los tests del backend de mensajes: `MensajesDeContactoTest`, `ExportarMensajesDeContactoTest`, `SuprimirMensajesDeContactoTest`, `IndiceDeCorreo*` y `Admin/MensajesDeContactoPanelTest`. El modelo, el panel y la exportación se quedan.

Contrato:

`resources/redirecciones-comerciales.json`, literal (igual a `docs/matriz-ecosistema-hefesto.md`):

```json
{
    "/plataforma": "https://next-ia.cl/plataforma",
    "/en/platform": "https://next-ia.cl/plataforma",
    "/precios": "https://next-ia.cl/precios",
    "/en/pricing": "https://next-ia.cl/precios",
    "/preguntas": "https://next-ia.cl/preguntas",
    "/en/faq": "https://next-ia.cl/preguntas",
    "/asistente": "https://next-ia.cl/asistente",
    "/estudio": "https://sitios.next-ia.cl/estudio/",
    "/en/studio": "https://sitios.next-ia.cl/estudio/",
    "/como-trabajamos": "https://sitios.next-ia.cl/estudio/",
    "/en/how-we-work": "https://sitios.next-ia.cl/estudio/",
    "/contacto": "https://sitios.next-ia.cl/estudio/",
    "/contacto/enviado": "https://sitios.next-ia.cl/estudio/",
    "/en/contact": "https://sitios.next-ia.cl/estudio/",
    "/en/contact/sent": "https://sitios.next-ia.cl/estudio/"
}
```

- Destinos conciliados con `~/ai-worktrees/hefesto-express/docs/matriz-ecosistema-sitios.md` (agente de Next-IA Sitios): Sitios usa canónica con `/` final y solo planifica `/`, `/estudio/` (branding, MVP, etapas y formulario de alcance) y `/precios/`; por eso `/como-trabajamos` y `/contacto` van a `/estudio/`. `/precios` sigue a `https://next-ia.cl/precios` (su contenido principal son los planes de la plataforma); el agente de Sitios propone `https://sitios.next-ia.cl/precios/`: lo decide César (D9) y, si cambia, se cambia SOLO el JSON.
- `validar` acepta una entrada solo si se cumple todo esto; si no, lanza `InvalidArgumentException`:
  - `desde` casa con `#^/[a-z0-9/-]+$#` y no termina en `/`;
  - `desde` no cae en un prefijo protegido (corrección 12 de la ronda 6, semántica de segmento): para cada `$p` de la lista `['/en', '/ingresar', '/recuperar-clave', '/registro', '/app', '/api', '/admin', '/consola', '/legal', '/.well-known', '/oauth', '/herramientas', '/verificar-mfa', '/livewire', '/correo', '/cuenta', '/logout', '/up', '/internal', '/webhooks', '/maquetas', '/storage', '/build']` (sin barras finales), se rechaza si `$desde === $p || str_starts_with($desde, $p.'/')`. `/asistente` NO está en la lista (su página sí se redirige); aparte se rechaza `str_starts_with($desde, '/asistente/')`, que protege `POST /asistente/faq`. Así `/upx` se acepta y `/up/x` se rechaza. `escribir-estaticos.mjs` copia la misma regla y la misma lista (no puede desviar el ingreso, la API ni lo legal);
  - `parse_url($hacia)` tiene `scheme === 'https'` y `host` exactamente `next-ia.cl` o `sitios.next-ia.cl`;
  - no trae `user`, `pass`, `port`, `query` ni `fragment`;
  - `path` no es vacío ni `/`.
- Laravel:
  - `RedireccionesComerciales::cargar()` se registra en `routes/sitio.php`, dentro del grupo `sitio` (sin sesión) y **fuera** de cualquier middleware de feature. Cada entrada se registra con `Route::get($desde, RedireccionComercialController::class)->defaults('hacia', $hacia)`.
  - El controlador responde `redirect()->away($hacia.($q !== '' ? '?'.$q : ''), 301)` con `$q = (string) $request->server->get('QUERY_STRING', '')`: la query cruda, en su orden. `getQueryString()` no sirve porque normaliza y ordena las claves; el test usa el orden `utm_source, utm_medium, x`, que el ordenamiento alteraría.
  - Con y sin `/` final, el router resuelve igual; el test lo prueba.
- Astro:
  - `dist/_redirects` lleva dos líneas por entrada, `<desde> <hacia> 301` y `<desde>/ <hacia> 301`, en el orden del JSON.
  - Según la documentación de Pages (context7), las redirecciones se aplican aunque exista un asset, y el destino puede ser absoluto.
  - Que Pages reenvíe la query no está en su documentación: se verifica con `curl` tras desplegar (pendiente de César, ver la matriz).
- SEO: sitemap de cuatro páginas, robots y canonical ya quedaron fijados por test en `portada-sitemap-canonical` (`SitemapCorporativoTest`, `sitemap-corporativo.test.ts`). Aquí solo se prueba que ninguna ruta del mapa vuelve al sitemap y que lo corporativo sigue respondiendo.
- Compuerta de los 301, `tools/dev/comprobar-destinos-301.sh [mapa.json]` (por defecto `resources/redirecciones-comerciales.json`):
  - lee el mapa con `node` (sin `jq`) y toma los destinos SIN repetir;
  - por cada destino hace `curl -sS -o /dev/null --max-redirs 0 --max-time 15 -w '%{http_code}' "$destino"` (el binario se puede cambiar con `CURL_BIN`, para la prueba);
  - imprime una línea `<código> <destino>` por destino y sale 1 si alguno no es exactamente `200` (un 30x tampoco vale: el destino final debe ser el del mapa); sale 0 e imprime «todos los destinos responden 200» si no;
  - no lleva credenciales ni lee `.env`.
  - Test `frontend-astro/tests/compuerta-301.test.ts`: con un `CURL_BIN` falso (script temporal que responde `200` o `404` según la URL), comprueba que sale 0 cuando todos dan 200, que sale distinto de 0 y nombra el destino cuando uno da 404, y que cada destino repetido del mapa se consulta una sola vez. No sale a internet.
  - La corrida real la hace César antes de publicar (ver «Fuera de alcance»).
- `git grep -nE "Idioma::ruta\('(plataforma|estudio|precios|contacto)'|sitio\.(en\.)?(plataforma|estudio|precios|contacto)|asistente\.pagina"` sobre `app resources routes` queda vacío.
- Barrido de la corrección 9, debe quedar vacío: `git grep -nE "['\"](/plataforma|/precios|/estudio|/contacto)['\"]" -- app resources/views resources/js`.

Tests (primero).

`tests/Feature/Sitio/ValidacionDeRedireccionesTest.php` (en `Feature`, porque `tests/Pest.php:20-22` solo arranca Laravel ahí y `cargar()` usa `resource_path()`):

```php
<?php

use App\Support\Sitio\RedireccionesComerciales;

it('acepta el mapa versionado', function () {
    expect(RedireccionesComerciales::cargar())->toHaveCount(15);
});

it('rechaza destinos que abrirían una redirección abierta', function (string $hacia) {
    RedireccionesComerciales::validar(['/plataforma' => $hacia]);
})->throws(InvalidArgumentException::class)->with([
    'https://next-ia.cl.evil.com/x',
    'https://next-ia.cl@evil.com/x',
    '//evil.com/x',
    'http://next-ia.cl/x',
    'https://next-ia.cl:8443/x',
    'https://next-ia.cl/',
    'https://next-ia.cl',
    'https://next-ia.cl/x?a=1',
    'javascript:alert(1)',
]);

it('rechaza orígenes mal formados', function (string $desde) {
    RedireccionesComerciales::validar([$desde => 'https://next-ia.cl/x']);
})->throws(InvalidArgumentException::class)->with(['plataforma', '/plataforma/', '/../x', '/PLATAFORMA', '']);

it('ninguna entrada del mapa pisa otra ruta GET del portal', function () {
    $rutas = collect(app('router')->getRoutes()->getRoutes());
    foreach (array_keys(RedireccionesComerciales::cargar()) as $desde) {
        $mismas = $rutas->filter(fn ($r) => in_array('GET', $r->methods(), true) && '/'.ltrim($r->uri(), '/') === $desde);
        expect($mismas)->toHaveCount(1, $desde)
            ->and($mismas->first()->getActionName())->toContain('RedireccionComercialController');
    }
});

it('los prefijos protegidos se comparan por segmento', function () {
    expect(RedireccionesComerciales::validar(['/upx' => 'https://next-ia.cl/x']))->toHaveKey('/upx');
    expect(fn () => RedireccionesComerciales::validar(['/up/x' => 'https://next-ia.cl/x']))->toThrow(InvalidArgumentException::class);
});

it('no deja que el mapa pise rutas vivas', function (string $desde) {
    RedireccionesComerciales::validar([$desde => 'https://next-ia.cl/x']);
})->throws(InvalidArgumentException::class)->with([
    '/en', '/ingresar', '/recuperar-clave', '/registro', '/app', '/app/mi-sistema', '/api/v1/publico/contacto',
    '/admin', '/consola', '/legal/privacidad', '/oauth/authorize', '/herramientas', '/asistente/faq',
    '/correo', '/cuenta', '/logout', '/up', '/internal/health', '/webhooks/flow', '/maquetas',
]);
```

`tests/Feature/Sitio/RedireccionesComercialesTest.php`:

```php
<?php

use App\Support\Sitio\RedireccionesComerciales;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\File;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.dominios_indexables', ['sistema.ejemplo.cl']);
    Cache::forget('sitio:sitemap');
});

dataset('rutas comerciales', fn () => collect(json_decode(
    (string) file_get_contents(dirname(__DIR__, 3).'/resources/redirecciones-comerciales.json'), true, flags: JSON_THROW_ON_ERROR,
))
    ->flatMap(fn ($hacia, $desde) => [
        "$desde" => [$desde, $hacia],
        "$desde/" => [$desde.'/', $hacia],
    ])->all());

it('el dataset es el mismo mapa que carga la aplicación', function () {
    expect(json_decode((string) file_get_contents(base_path('resources/redirecciones-comerciales.json')), true))
        ->toBe(RedireccionesComerciales::cargar());
});

it('responde 301 con Location exacto', function (string $desde, string $hacia) {
    // $this->get() recorta la barra final (prepareUrlForRequest); la variante con barra pasa por el kernel directo.
    $r = str_ends_with($desde, '/')
        ? \Illuminate\Testing\TestResponse::fromBaseResponse($this->app->make(\Illuminate\Contracts\Http\Kernel::class)->handle(\Illuminate\Http\Request::create('http://localhost'.$desde)))
        : $this->get($desde);
    $r->assertStatus(301);
    expect($r->headers->get('Location'))->toBe($hacia);
})->with('rutas comerciales');

it('conserva la query string y las UTM', function (string $desde, string $hacia) {
    $r = $this->get($desde.'?utm_source=boletin&utm_medium=correo&x=1');
    $r->assertStatus(301);
    expect($r->headers->get('Location'))->toBe($hacia.'?utm_source=boletin&utm_medium=correo&x=1');
})->with('rutas comerciales');

it('no hay bucles ni redirección a la raíz', function () {
    $propio = parse_url((string) config('app.url'), PHP_URL_HOST);
    foreach (RedireccionesComerciales::cargar() as $desde => $hacia) {
        $host = parse_url($hacia, PHP_URL_HOST);
        $camino = (string) parse_url($hacia, PHP_URL_PATH);
        expect($host, $desde)->toBeIn(['next-ia.cl', 'sitios.next-ia.cl'])
            ->and($host, $desde)->not->toBe($propio)
            ->and($camino, $desde)->not->toBeIn(['', '/']);
    }
});

it('lo corporativo sigue en pie', function (string $ruta) {
    $this->get('https://sistema.ejemplo.cl'.$ruta)->assertOk();
})->with(['/', '/en', '/legal/terminos', '/legal/privacidad', '/ingresar', '/robots.txt', '/sitemap.xml']);

it('la portada Blade es la tesis, sin nada comercial', function () {
    $html = $this->get('/')->assertOk()->getContent();

    expect($html)->toContain('La empresa detrás de Next-IA.')
        ->toContain('>Gobernanza</dt>')
        ->toContain('https://sitios.next-ia.cl')
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and(substr_count($html, 'data-movimiento'))->toBe(1)
        ->and($html)->toContain('<meta name="description" content="Hefesto es la empresa de software detrás de Next-IA');
    foreach (['/plataforma', '/estudio', '/precios', '/contacto', '/preguntas', '/como-trabajamos'] as $viejo) {
        expect($html, $viejo)->not->toContain('href="'.$viejo.'"')->not->toContain('href="https://sistema.ejemplo.cl'.$viejo.'"');
    }
    expect($html)->not->toMatch('/<form\b[^>]*action="[^"]*contact/i');
});

it('ninguna ruta del mapa vuelve al sitemap', function () {
    $xml = (string) $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()->getContent();
    foreach (array_keys(RedireccionesComerciales::cargar()) as $desde) {
        expect($xml, $desde)->not->toMatch('#<loc>https://sistema\.ejemplo\.cl'.preg_quote($desde, '#').'/?</loc>#');
    }
});

it('el backend vivo no se tocó', function () {
    expect(route('asistente.faq', absolute: false))->toBe('/asistente/faq')
        ->and(File::exists(resource_path('catalog/estudio.json')))->toBeTrue()
        ->and(app('router')->getRoutes()->getByName('asistente.pagina'))->toBeNull();
});
```

Sin ajustes condicionales: sitemap, robots y canonical ya los fija `portada-sitemap-canonical`; si un test de este archivo choca con ellos, va a `bloqueo.md`.

`frontend-astro/tests/redirecciones.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { archivoDe, DIST } from './ayuda-dist';

const MAPA = JSON.parse(
    readFileSync(fileURLToPath(new URL('../../resources/redirecciones-comerciales.json', import.meta.url)), 'utf8'),
) as Record<string, string>;
const lineas = (): string[] => readFileSync(`${DIST}_redirects`, 'utf8').split('\n').map((l) => l.trim()).filter(Boolean);

describe('redirecciones comerciales del sitio Astro', () => {
    for (const [desde, hacia] of Object.entries(MAPA)) {
        it(`${desde} → ${hacia} con 301, con y sin barra final`, () => {
            expect(lineas()).toContain(`${desde} ${hacia} 301`);
            expect(lineas()).toContain(`${desde}/ ${hacia} 301`);
        });
        it(`${desde} ya no es una página del build`, () => {
            expect(archivoDe(desde)).toBeNull();
        });
    }

    it('cada línea va a un dominio de Next-IA, nunca a la raíz ni al propio sitio', () => {
        for (const linea of lineas()) {
            expect(linea).toMatch(/^\/[a-z0-9/-]+\/? https:\/\/(sitios\.)?next-ia\.cl\/[a-z0-9-]+[a-z0-9/-]* 301$/u);
            expect(new URL(linea.split(' ')[1] ?? '').host).not.toMatch(/hefesto-studio\.cl$/u);
        }
    });

    it('el sitemap no lista ninguna ruta del mapa', () => {
        const xml = readFileSync(`${DIST}sitemap.xml`, 'utf8');
        for (const desde of Object.keys(MAPA)) expect(xml).not.toMatch(new RegExp(`<loc>[^<]*${desde.replace(/[/-]/g, '\\$&')}/?</loc>`));
    });

    it('la portada y las páginas legales siguen en el build', () => {
        for (const ruta of ['/', '/en', '/legal/privacidad', '/legal/terminos']) expect(archivoDe(ruta), ruta).not.toBeNull();
    });
});
```

Verificación:
- Rojo: `bash $S/verificar.sh portada-redirecciones-301 1 --rojo 'tools/dev/test-aislado.sh portada-301 tests/Feature/Sitio/ValidacionDeRedireccionesTest.php tests/Feature/Sitio/RedireccionesComercialesTest.php tests/Feature/Sitio/PortadaSinCatalogoTest.php 2>&1 | tee /tmp/portada-redirecciones-301.log; ! grep -qE "[0-9]+ failed" /tmp/portada-redirecciones-301.log'`
- Suite PHP completa, no solo Sitio (esta tarea borra rutas y controladores, así que se necesita): `bash $S/verificar.sh portada-redirecciones-301 1 'tools/dev/test-aislado.sh portada-301 2>&1 | tee /tmp/portada-redirecciones-301.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/portada-redirecciones-301.log && grep -qE "[0-9]+ passed" /tmp/portada-redirecciones-301.log'`
- Astro: `bash $S/verificar.sh portada-redirecciones-301 1 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check'`
- Sin referencias a lo retirado: `bash $S/verificar.sh portada-redirecciones-301 1 '! git grep -nE "Idioma::ruta\((\x27|\")(plataforma|estudio|precios|contacto)|sitio\.(en\.)?(plataforma|estudio|precios|contacto)|asistente\.pagina" -- app resources routes && ! git grep -nE "[\x27\"](/plataforma|/precios|/estudio|/contacto)[\x27\"]" -- app resources/views resources/js && ! git grep -nE "Forjamos tu|Quiero mi sistema|#planes|\.dashboard" -- tests e2e'`
- `bash $S/verificar.sh portada-redirecciones-301 1 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts'`, después de estos cambios en `e2e/sitio.e2e.ts` (los únicos permitidos):
  - `:98-130`: `/precios` y `/en/pricing` pasan a `/` y `/en`; el cambio de idioma se prueba entre `/` y `/en`.
  - `:132-140`: `/plataforma` pasa a `/`.
  - `:142-158` (pestañas) y `:193-218` (formulario de contacto): se borran.
  - `:160-171`: se reescribe sobre `/`: sin JavaScript se ven el `<h1>`, la tesis (`<dl>`), las dos líneas y la ruta de confianza.
  - (`:80-96`, la cabecera de 4 enlaces, ya la cambió `portada-astro-tesis`; aquí no se toca.)
- Compuerta de los 301 (script): `bash $S/verificar.sh portada-redirecciones-301 1 'bash -n tools/dev/comprobar-destinos-301.sh && cd frontend-astro && npx vitest run tests/compuerta-301.test.ts'`. La corrida real contra next-ia.cl y sitios.next-ia.cl NO la hace el constructor: es la parada antes de publicar (ver «Fuera de alcance»).

## Tarea final

- `bash $S/verificar.sh portada-redirecciones-301 final 'tools/dev/test-aislado.sh portada-301 2>&1 | tee /tmp/portada-redirecciones-301.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/portada-redirecciones-301.log && grep -qE "[0-9]+ passed" /tmp/portada-redirecciones-301.log'`
- `bash $S/verificar.sh portada-redirecciones-301 final 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check && node scripts/comprobar-bundle-inicial.mjs dist'`
- `bash $S/verificar.sh portada-redirecciones-301 final 'vendor/bin/pint --format agent $(git diff --name-only --diff-filter=AM origin/develop -- "*.php") && git diff --exit-code -- "*.php"'`
- PHPStan nivel 8 y las suites en GitHub (incluidos los e2e Blade pendientes) los corre el coordinador con `ci-github.sh` después de publicar, no el constructor.
- `bash $S/verificar.sh portada-redirecciones-301 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh portada-redirecciones-301 final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Fuera de alcance

- Textos `corporativo.*`, portada Astro, forja y botón de pausa: `portada-astro-tesis`. Marca en `meta.*`, `nav.*`, `pie.derechos`: `portada-marca-textos`.
- Sitemap, robots y canonical: `portada-sitemap-canonical` (aquí solo se prueba que el mapa no vuelve al sitemap).
- Pantallas de ingreso, MFA en tuteo y 429: `hefesto-portada-ingreso`.
- OIDC/SSO: plan `hefesto-sso-oidc`. `/registro` (D8) y el texto legal sobre la Ley 21.719 (D7): los decide César.
- Escribir el contenido comercial en Next-IA o Next-IA Sitios: lo hacen sus repos (spec §7).
- Borrar backend:
  - el que usan pedidos o Flow: `resources/catalog/estudio.json`, `routes/app.php:83-160` y `routes/api-cliente.php:72-79`;
  - la API pública `routes/api-publica.php`, incluido `POST /api/v1/publico/contacto`;
  - `POST /asistente/faq` y sus controladores (retirarlo lo decide César);
  - el modelo, el panel y la exportación de mensajes de contacto;
  - las claves viejas de `lang/{es,en}/sitio.php`.
- Push, PR, merge y despliegue (los hace el arquitecto).
- **Parada antes de publicar (la hace César, no el constructor).** Desde una máquina con salida a internet: `bash tools/dev/comprobar-destinos-301.sh resources/redirecciones-comerciales.json` debe terminar en 0 (cada destino del mapa responde 200). César exigió 301, no 302: un 301 queda guardado en navegadores y buscadores, así que sin ese 0 no se publica. Después de desplegar, `curl -sI` a una ruta con query confirma que Pages y Laravel reenvían la query.

PLAN_LISTO
