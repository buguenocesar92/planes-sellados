# Capturas del sitio público Astro + React — hefesto-portal PR #31 (marca «Hefesto Studio»)

- **Commit:** `3f8340af70226cf2f947344c5b58b42cccdad0e4` (`feature/claude-sitio-astro`, con `origin/develop` fusionado en 17f21a6). Worktree `/tmp/ai-worktrees/hefesto-portal-sitio-marca`.
- **Build:** `frontend-astro/`, Node 22.23.4, `npm ci` + `npm run build` (Astro 7, salida estática, 20 páginas + `escribir-estaticos.mjs`). Sin `.env`: modo `mock`, contenido de `src/fixtures/*.json` generados desde `lang/{es,en}/sitio.php` y `resources/catalog/estudio.json`. Sin red ni contenedores.
- **Capturas:** Playwright 1.65 chromium con `astro preview`, `fullPage: true`, 1440×900 y 390×844 (DPR 2), tema por `colorScheme` del contexto, conmutador en «Sistema». 90 capturas. Luminancia del fondo comprobada en todas: claro ≥ 0,9 y oscuro ≤ 0,05. Ninguna desborda en horizontal (scrollWidth = clientWidth). Sin errores de consola salvo el 404 del propio documento en `404-*`.
- **Script:** `/tmp/claude-1000/-home-cesar-Dev/3089918d-df8a-4096-aaec-d12897179bc1/scratchpad/capturas-portal.mjs` (fuera del repo). Métricas por captura en `informe-capturas.json`. `00-hoja-resumen.png`: parte superior de cada captura.
- **Las capturas anteriores** (commit 0ccb1ee) están en `anterior/`.

## Páginas
ES: portada, plataforma, estudio, precios, **como-trabajamos** (nueva), **preguntas** (nueva), contacto, contacto-error, contacto-enviado, legal-terminos, legal-privacidad, legal-terminos-v1. EN: en-portada, en-platform, en-studio, en-pricing, **en-how-we-work** (nueva), **en-faq** (nueva), en-contact, en-contact-error, en-contact-sent. Además 404 y portada-menu (menú móvil abierto).

## Qué cambió respecto de `anterior/`
1. **Sin datos personales:** el pie dice «Hefesto Studio · Diseño y desarrollo de software / Hecho en Chile». Fuera el nombre, el título, «servicios profesionales independientes», los empleadores, la formación, el GitHub personal, «8+ años» y las cifras 40/50/60 %/380+. La sección «La persona detrás…» pasa a «El equipo detrás de la herramienta» y vive en «Cómo trabajamos».
2. **Voz en plural:** «Cuéntanos tu idea», «Cuéntanos qué necesitas», «Tell us your idea»…
3. **Portada corta:** solo qué hace Hefesto Studio, servicios (Estudio), casos (Proyectos) y contacto. Pasó de 13 159 px a 3 713 px en escritorio y de ~21 000 a ~5 500 px CSS en móvil. Plataforma e integraciones → `/plataforma`; planes → `/precios`; proceso, equipo/herramientas/IA y novedades → `/como-trabajamos`; preguntas → `/preguntas`. La cabecera enlaza las páginas nuevas; con siete enlaces la barra completa aparece desde 1320 px y por debajo se usa el menú.
4. **«Versión 1 · publicada el…»** con su espacio en los legales.
5. **Sección «03 Hefesto Estudio» en oscuro:** ahora es oscura (#1d2019) con texto claro, contraste AA.

## Detalles que quedan para mirar
- Los rótulos numéricos de sección quedaron fuera de orden en la portada («03 Hefesto Estudio» antes de «02 Del problema a la pantalla») porque Estudio va antes que Proyectos. Cosmético; decidir si se renumeran.
- Entre 1001 y 1319 px se ve el menú «Menú +» en vez de la barra, con los selectores de idioma y tema visibles.
- Textos de relleno esperados en `mock` (legales de ejemplo, planes «(demo)», «Datos de demostración»).
