# Calidad mundial: mejoras y funcionalidades priorizadas (dev-30 [5200ef], 1-dic-2026)

Fuente: lectura de código de los subagentes de diagnóstico (sin ejecutar nada salvo el test legal). Cada ítem cita
evidencia; nada de esto está planificado salvo lo marcado como carril. Lo que amplía alcance o es pantalla nueva de
app pública lleva parada con César.

## Carriles abiertos

| Repo | Slug | Contenido | Estado |
|---|---|---|---|
| hefesto-studio-docker | legal-vigencia-2027 | Ley 21.719 «entra en vigencia el 15-oct-2027» (Ley 21.855) en privacidad, protección de datos y portada; prueba guardiana | construido (6467d69), 18/18 verde, en revisión |
| hefesto-studio-docker | calidad-studio-estaticos | HSD-06 (un `GET //` tumba el proceso), HSD-04 caché/compresión/flujo | sellado; espera levante de carga |
| hefesto-studio-docker | calidad-studio-seguridad | HSD-01 IP de confianza y tope de cubos | escrito; se sella tras el anterior |
| calify-fit | calidad-calify-fit | CF-6, CF-7 (carga diferida, tope LCP) sobre la rama del PR #10 | sellado; espera carga |
| ordenia | calidad-ordenia | ORD-01, ORD-02, ORD-05 `<dialog>`, textos «KraftDo»/«Supabase» | sellado; espera carga |
| ordenia | linea-hefesto-ordenia | tokens `var(--hf-*)` + contraste ORD-04 | espera tokens del kit (dev-2c) |
| hefesto-laravel-centinela | calidad-centinela | C-1, C-2 (cambio incompatible: middleware persistente), C-5 | sellado; espera carga |
| hefesto-laravel-onboarding | calidad-onboarding | M-1 lista blanca de selectores, B-2 reset con permiso de lectura | sellado; espera carga |
| hefesto-laravel-panel-base | calidad-panel-base | P1–P6 (contraste, urgencia en texto, N+1 y falso vacío, reintento con tope) | sellado; espera carga |

## Hallazgos nuevos para otros dueños

- hefesto-scaffold `public/js/onboarding.js:110-112`: mismo M-1 vivo (`querySelector(step.pre_action_selector).click()`). Dueño del scaffold.
- calify-fit: el servicio de cobro Webpay (`src/services/billing.ts`, 16 tests) no lo usa ningún componente: no hay pantalla de planes, checkout ni retorno. Sin límite de error global: una excepción de render deja la app en blanco.
- hefesto-studio-docker: `dist/index.html` pesa 1,9 MB (Three.js en línea, favicon en base64); sin Open Graph, canonical, JSON-LD, `robots.txt` ni página 404; el formulario no existe sin JavaScript.
- ordenia: sin `error.tsx`/`loading.tsx`; `connections-panel` queda en «Cargando…» para siempre si falla; fuentes por `@import` que bloquea el render; sin modo oscuro ni `prefers-reduced-motion`.

- hefesto-studio-docker (barrido de dev-cc, 1-dic, solo lectura; inventario en `hefesto-studio-estatico-urls-20261201.md`):
  botón «Ingresar» (`dist/index.html:128`, `:132` móvil) abre `#login-dialog` con Google/GitHub/demo de un portal que
  no existe al público (el portal sale en portal.hefesto-studio.cl solo por VPN); el asistente dice «La autenticación
  real aún no está conectada» (`:645`); «Visitar plataforma» enlaza `https://app.kraftdo.cl/` (`dist/index.html:176`,
  `dist/proyectos/kraftdo/index.html:442`, `content/kraftdo.json:10`), que hoy responde 307 y es un dominio
  personalizado de chatgpt.site (otro preview, nombre KraftDo); `/robots.txt` y `/sitemap.xml` devuelven el HTML de la
  portada (Pages sirve el home ante rutas desconocidas); `sitemap-0.xml` tiene 63 URLs sin `/legal/*` ni `/plantillas/*`.
  Decisiones visibles (login, enlace KraftDo) → César; robots/sitemap → carril propio sin cambio visual.

## Brecha frente a los mejores del rubro (priorizada, sin planificar)

**calify-fit** (MyFitnessPal, Cronometer, Lose It!, Fitia, Yazio): 1) base de alimentos con búsqueda y porciones; 2) calorías y macros diarios con objetivo; 3) pantalla de suscripción y pago; 4) escáner de código de barras; 5) favoritos, recetas, «copiar de ayer»; 6) recordatorios push; 7) agua; 8) Health Connect / Apple Health; 9) informes semanales exportables.

**ordenia** (Notion, Todoist, Mem, Capacities, Tana): 1) editar una entrada guardada; 2) recordatorios y recurrencia reales; 3) búsqueda en todo el contenido y semántica; 4) preguntar a tus notas con IA; 5) calendario bidireccional; 6) deshacer y papelera; 7) paleta de comandos y atajos; 8) enlaces, etiquetas múltiples y adjuntos; 9) PWA sin conexión y compartir desde el móvil; 10) exportar/importar y resumen diario.

**hefesto-studio-docker** (sitios de estudio top): portada liviana, SEO social y datos estructurados, 404 de marca, formulario sin JS con validación por campo, imágenes adaptables, analítica respetuosa, view transitions, `hreflang`.

**hefesto-laravel-centinela** (Sentry Feedback, LogRocket, Hotjar): panel propio de avisos, señales de cliente (clics de frustración, errores JS), conteo de afectados sin identificarlos, muestreo, resumen diario, botón «reportar un problema».

**hefesto-laravel-onboarding** (Appcues, Userpilot, Driver.js): JS oficial accesible (foco, Esc, reduced-motion), progreso y abandono por paso, borrador/publicado con versión, segmentación y checklists, selector visual, embudo por tour.

**hefesto-laravel-panel-base** (Linear, Stripe Dashboard): enlace de cada fila y «ver todo», filtros y paginación, posponer avisos y urgentes primero, refresco con anuncio accesible, chequeos extensibles con historial, tarjetas personalizables.
