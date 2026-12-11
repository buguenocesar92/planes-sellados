# Capturas del sitio público Astro + React — hefesto-portal PR #31

- **Commit:** `0ccb1ee3b8e2d172496e4a902ab1d2c1c813e850` (`feature/claude-sitio-astro`, «fix(sitio): el build lee el entorno de producción, como los estáticos»). Worktree temporal `/tmp/ai-worktrees/hefesto-portal-astro-capturas`, sin cambios de código.
- **Build:** `frontend-astro/`, Node 22.23.4, `npm ci` + `npm run build` (Astro 7, salida estática, 16 páginas + `escribir-estaticos.mjs`). Sin `.env`: modo por omisión.
- **Contenido:** modo `mock` (`PUBLIC_API_MODE` por omisión): lee `frontend-astro/src/fixtures/*.json`, que se generan desde `lang/{es,en}/sitio.php` y `resources/catalog/estudio.json` del repo. No se llamó a la API, no hubo red, no hubo contenedores. Planes y precios son ficticios y llevan «(demo)».
- **Capturas:** Playwright 1.65 chromium, servidas con `astro preview`, `fullPage: true`, 1440×900 y 390×844 (DPR 2), tema por `colorScheme` del contexto (= `emulateMedia`), sin tocar `localStorage` (el conmutador queda en «Sistema»). Luminancia del fondo comprobada en las 74: claro = 1.000, oscuro = 0.005. Ninguna página desborda en horizontal (scrollWidth = clientWidth). Sin errores de consola salvo el 404 del propio documento en `404-*`.
- **Script:** `/tmp/claude-1000/-home-cesar-Dev/3089918d-df8a-4096-aaec-d12897179bc1/scratchpad/capturas-portal.mjs` (fuera del repo). Métricas por captura en `informe-capturas.json`. Cuadrícula en `00-hoja-resumen.png` (solo la parte superior de cada página).

## Páginas
ES: portada, plataforma, estudio, precios, contacto (vacío), contacto-error (enviado vacío), contacto-enviado, legal-terminos, legal-privacidad, legal-terminos-v1 (borrador). EN: en-portada, en-platform, en-studio, en-pricing, en-contact, en-contact-error, en-contact-sent. Además 404 y portada-menu (menú móvil abierto, solo móvil).
No existen página de FAQ (las preguntas son una sección de la portada) ni chat.

## Defectos y dudas vistos
1. **El pie lleva el nombre de César:** «César Bugueño · Ingeniero en informática / Servicios profesionales independientes · Chile» en todas las páginas, junto a «© 2026 Hefesto Studio». La portada (sección 04) dice «Soy César Bugueño…» y nombra empleadores anteriores (Europa Press, Gux, Babel) con cifras (40 %, 50 %, 60 %, 380+). Decisión de César: ¿solo Hefesto, o persona natural? También ver si el nombre comercial es «Hefesto Studio» o «Hefesto».
2. **Sección «03 Hefesto Estudio» de la portada queda crema en modo oscuro** (texto oscuro sobre fondo claro en medio de una página negra). Se lee bien, pero parece un tema no aplicado; confirmar si es intencional.
3. **«Versión 1· publicada el…»** sin espacio antes del «·» en las tres páginas legales (`src/components/Legal.astro:33-34`).
4. **Voz inconsistente:** «Cuéntame tu idea» / «Cuéntame qué necesitas» (singular) frente a «Escríbenos» / «Cuéntanos qué necesitas» (plural).
5. **Portada muy larga:** 13 159 px en escritorio y unos 21 000 px CSS en móvil (≈25 pantallas).
6. **Textos de relleno (esperados en mock):** legales con «Texto de ejemplo para la vista previa. No es el documento legal.»; «Actividad de ejemplo»; planes «Inicial/Gestión/Completo (demo)»; pie «Datos de demostración» / «Demo data»; «Verificación omitida en la demostración» en el formulario. No se encontró «Lorem» ni nombres de otras entidades (Graneros, municipalidad, KraftDo, Codelco, muni-kit).
7. **Artefacto de captura, no defecto:** en `contacto-error-*` el foco salta al resumen de errores y la cabecera fija aparece desplazada tapando la etiqueta «§ CONTACTO» en la imagen de página completa.

El error de validación se ve bien: resumen con lista + mensaje bajo cada campo, en ES y EN, claro y oscuro.
