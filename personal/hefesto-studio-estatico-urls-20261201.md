# Hefesto Studio estático: inventario de URLs públicas (2026-12-01)

Repo: `/home/cesar/Dev/personal/hefesto-studio-docker` (rama `main`, un cambio ajeno sin commitear en `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`).
Fuente: `dist/` (Astro; el HTML del home viene de `src/data/studio-fragments.json`). Existen copias del mismo sitio en
`/home/cesar/Dev/personal/mvp/hefesto-studio/dist` y `mvp/hefesto-studio-codigo/dist` (el primero difiere del docker; no auditadas).
Solo lectura: no se modificó el repo.

## Configuración de servicio

| Archivo | Contenido |
|---|---|
| `dist/_redirects` | Solo un comentario (Cloudflare Pages). Cero redirecciones definidas. |
| `dist/_headers` | `/*`: nosniff, X-Frame-Options SAMEORIGIN, Referrer-Policy strict-origin-when-cross-origin, Permissions-Policy cerrado. `/_astro/*`: cache 1 año immutable. `/plantillas/packs/*`: cache 1 día. |
| `portable/Caddyfile` | `{$SITE_ADDRESS}` encode zstd gzip, reverse_proxy `app:3000`, X-Frame-Options SAMEORIGIN. |
| `portable/server.mjs` | Node que sirve `dist/` y expone API: `/api/health`, `POST /api/quotes`, `POST /api/chat`, `/api/admin/*` (ver `portable/server.mjs:73-160`). Es la variante "portable"/Docker; el sitio live no parece usarla (ver abajo). |
| `Dockerfile` | node:24-alpine, `portable/` + `content/` + `dist/`, puerto 3000. |
| `vercel.json`, `netlify.toml`, nginx | No existen. |
| `robots.txt` | No existe en el repo (ni en `public/`, ni en `dist/`). |
| `dist/sitemap-index.xml` | Apunta a `https://hefesto-studio.cl/sitemap-0.xml`. |
| `dist/sitemap-0.xml` | 63 `<loc>`: `/`, `/casos/{kraftdo,ordenia,public-lead-finder}/`, `/proyectos/{kraftdo,ordenia,public-lead-finder}/`, 48 `/rubros/<slug>/` y 8 `/soluciones/<slug>/`. No incluye `/legal/*` ni `/plantillas/*`. |

## Verificación en vivo (un request cada uno)

- `https://hefesto-studio.cl/sitemap.xml` devuelve el HTML del home (200 con `<!DOCTYPE html>...`), no XML.
- `https://hefesto-studio.cl/robots.txt` devuelve también el HTML del home.
- Conclusión: el hosting aplica fallback SPA/home a cualquier ruta desconocida. Hoy no hay robots ni sitemap real publicados
  (el repo solo genera `sitemap-index.xml` y `sitemap-0.xml`). Un 301 por ruta no existente no se puede probar con códigos 404.

## Rutas públicas (215 páginas HTML + activos)

Enlace "home" = enlazada desde `dist/index.html`. El home no tiene `<nav>` con rutas internas: su nav usa anclas
(`#planes`, `#proyectos`...) y el footer enlaza a `/legal/*`.

| Ruta | Archivo | Título | Nav/footer del home | Enlazada desde el home |
|---|---|---|---|---|
| `/` | `dist/index.html` | Hefesto Studio — Sistemas para avanzar. Ideas para construir. | n/a | n/a |
| `/legal/accesibilidad/` | `dist/legal/accesibilidad/index.html` | Accesibilidad · Hefesto Studio | footer | si |
| `/legal/aviso-legal/` | `dist/legal/aviso-legal/index.html` | Aviso legal · Hefesto Studio | footer | si |
| `/legal/cookies/` | `dist/legal/cookies/index.html` | Cookies y almacenamiento · Hefesto Studio | footer | si |
| `/legal/privacidad/` | `dist/legal/privacidad/index.html` | Política de privacidad · Hefesto Studio | footer | si |
| `/legal/proteccion-datos/` | `dist/legal/proteccion-datos/index.html` | Protección de datos desde el diseño · Hefesto Studio | footer | si |
| `/legal/terminos/` | `dist/legal/terminos/index.html` | Términos de uso · Hefesto Studio | footer | si |
| `/proyectos/kraftdo/` | `dist/proyectos/kraftdo/index.html` | (KraftDo, proyecto) | no | si (sección Proyectos, también `#integraciones`) |
| `/proyectos/ordenia/` | `dist/proyectos/ordenia/index.html` | (Ordenia, proyecto) | no | si |
| `/proyectos/public-lead-finder/` | `dist/proyectos/public-lead-finder/index.html` | (Public Lead Finder, proyecto) | no | si |
| `/casos/kraftdo/` | `dist/casos/kraftdo/index.html` | KraftDo · Casos Hefesto Studio | no | no (solo sitemap) |
| `/casos/ordenia/` | `dist/casos/ordenia/index.html` | Ordenia · Casos Hefesto Studio | no | no (solo sitemap) |
| `/casos/public-lead-finder/` | `dist/casos/public-lead-finder/index.html` | Public Lead Finder · Casos Hefesto Studio | no | no (solo sitemap) |
| `/soluciones/{dolibarr,erpnext,keycloak,mautic,moodle,nextcloud,openproject,strapi}/` (8) | `dist/soluciones/<slug>/index.html` | (por solución) | no | si (las 8) |
| `/rubros/<slug>/` (48: abogados, academia, agencia, alojamiento, arquitectura, arriendos-eventos, barberia, cabana, cafeteria, calzado, carpinteria, consultoria, contabilidad, electricidad, estetica, eventos, ferreteria, floreria, fotografia, fruteria, gasfiteria, gimnasio, idiomas, imprenta, inmobiliaria, jardineria, joyeria, lavanderia, libreria, limpieza, maquillaje, mascotas, minimarket, musica, nutricion, panaderia, pasteleria, peluqueria, reparacion-tech, restaurante, ropa, spa, taller-mecanico, tecnologia, tours, unas, viajes, yoga) | `dist/rubros/<slug>/index.html` | (por rubro) | no | no directo; el home enlaza `plantillas/index.html?pack=arquitectura|cafeteria|tecnologia` |
| `/plantillas/index.html` (y `/plantillas/`) | `dist/plantillas/index.html` | Hefesto · Biblioteca de plantillas | no | si (con `?pack=<slug>`) |
| `/plantillas/demo.html` | `dist/plantillas/demo.html` | Hefesto · Demo | no | no |
| `/plantillas/thumbs/<rubro>-<estilo>.html` (144) | `dist/plantillas/thumbs/*.html` | p. ej. "Criterio legal · Estudio jurídico" | no | no (iframes de la biblioteca) |
| `/plantillas/packs/<rubro>/preview-<estilo>.html` (288 = 48 x 6) | `dist/plantillas/packs/<rubro>/preview-*.html` | (por pack) | no | no |

Activos y datos sin valor de redirección: `/_astro/*`, `/plantillas/assets/*`, `/plantillas/downloads/*.zip` (50), `/plantillas/packs/<rubro>/{pack.json,LEEME.md,*/blueprint.json,...}`,
`/plantillas/catalog.{js,json}`, `/plantillas/integration/*`, `/*.css`, `/*.js` (`ecosystem`, `unified`, `solutions`, `kraftdo-feature`, `assistant-knowledge`).

Nota: los títulos de proyectos/rubros/soluciones quedaron sin transcribir por página; se extraen con
`grep -o '<title>.*</title>' dist/<ruta>/index.html`.

## Enlaces a funcionalidad de portal (tabla pedida)

| repo | archivo:línea | texto / URL | categoría | sugerencia |
|---|---|---|---|---|
| hefesto-studio-docker | `dist/index.html:128` | nav "Ingresar" (`button.login-open`) abre `#login-dialog` | static site | "próximamente" o quitar el botón |
| hefesto-studio-docker | `dist/index.html:132` | menú móvil "Ingresar a la plataforma" (`login-open`) | static site | igual |
| hefesto-studio-docker | `dist/index.html` (`<dialog id="login-dialog">`) | "Tu espacio en Hefesto", "Continuar con Google/GitHub", campo correo "Consultar acceso", "Ver demostración del portal" (`#open-client-demo`) | static site | ya dice "Vista previa... disponible al conectar el portal"; rotular "próximamente" o quitar el diálogo. Sin URL real: son botones JS, no 404 |
| hefesto-studio-docker | `dist/index.html:645` | respuesta del asistente: "En «Ingresar» puedes explorar una demostración del portal. La autenticación real aún no está conectada." | static site | revisar el texto al decidir el login |
| hefesto-studio-docker | `dist/index.html:176` y `dist/proyectos/kraftdo/index.html:442` | `https://app.kraftdo.cl/` ("Visitar plataforma") | static site | no es subdominio Hefesto y es nombre antiguo (KraftDo); verificar si resuelve y si debe ir a Hefesto o quitarse |
| hefesto-studio-docker | `content/kraftdo.json:10` | `"platform": "https://app.kraftdo.cl/"` | static site (origen del enlace) | idem |
| hefesto-studio-docker | `src/data/studio-fragments.json:2` | comentario "No incluye backend, pagos, registro ni envío de datos" | static site | ninguna |
| hefesto-studio-docker | `portable/server.mjs:77-160` | `/api/quotes`, `/api/chat`, `/api/admin/*` | static site (variante portable) | no es enlace público; si el live no usa `portable/`, no hay riesgo |

No se encontraron en el sitio estático: `/login`, `/registro`, `/app`, `/consola`, `/cuenta`, `/admin`, `app.|portal.|cliente.hefesto-studio.cl`, restablecer contraseña, ARCOP self-service ni URLs de documentación de API (grep sobre `dist/*.html`, `*.js`, `src`, `public`, `content`).

## Categorías 2 y 3 (email / docs)

Email (hefesto-portal): `app/Notifications/Auth/*` solo usa `route()` del propio portal (`ingresar`, `cuenta.recuperar`, `cuenta.restablecer`,
`filament.admin.auth.login`), sin URLs absolutas a hefesto-studio.cl; `resources/views/emails` y `app/Mail` sin `http(s)://` ni `href`. Esos correos
se envían solo desde el portal (hoy sin desplegar), así que no apuntan a nada roto en el sitio estático. Excluidos por alcance.
Docs: los greps de `hefesto-studio.cl|app.|portal.|cliente.hefesto` en portal, registro, cotizador, signudoc, lead-finder, onboarding y arcop-panel solo
hallaron specs/planes internos (`hefesto-portal/docs/superpowers/**`, `portal.hefesto.cl` como zona de despliegue), runbooks de signudoc
(`firma(-staging).hefesto-studio.cl`, `https://portal.hefesto-studio.cl/webhooks/signudoc` en `hefesto-signudoc/docs/hefesto/api-puente.md:147`) y un doc de
lead-finder (`leads.hefesto-studio.cl`). Todos internos, no públicos. No revisé n8n exports ni la rama de la PR #31 Astro (no hallada localmente
con los comandos permitidos); el hook bloqueó varios comandos compuestos.
