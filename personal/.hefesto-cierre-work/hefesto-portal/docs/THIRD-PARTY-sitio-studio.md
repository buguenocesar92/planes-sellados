# Código y recursos de terceros del sitio público (diseño «Hefesto Studio»)

Registro de licencias de lo que entró al repositorio con el port del diseño aprobado el
2026-10-04 (export estático `hefesto-studio-codigo.zip`, auditado antes de integrarlo: sin
cargas de red externas, sin `eval`; el único `fetch` era interno de Three.js).

| Pieza | Dónde queda | Licencia | Notas |
|---|---|---|---|
| **three.js** `0.186.1` (npm, versión exacta) | `package.json` → fragmento diferido `resources/js/sitio/forja.js` | MIT — © 2010-2026 three.js authors | El export traía r160 (0.160.1) inline. Se usa la versión npm vigente; las APIs usadas (WebGLRenderer, ExtrudeGeometry, MeshStandardMaterial, ShaderMaterial, Points) no cambiaron de forma incompatible entre r160 y r186. Peso del fragmento: 591 kB min / 152,5 kB gzip; se descarga solo tras las cuatro guardas. |
| **GSAP** `3.12.5` | **No se incluye** | Standard «no charge» License de GreenSock (no es MIT ni OSI) | El export lo usaba solo para entradas al hacer scroll (ScrollTrigger). Se reemplazó por CSS `animation-timeline: view()`: las reglas del repo vetan GSAP en este sitio y ScrollTrigger para ese caso. Nada de GSAP queda en `package.json` ni en el bundle. |
| Contornos del logo de Hefesto | `resources/js/sitio/logo-contornos.js` | Propiedad de César Bugueño / Hefesto (marca propia) | Trazado vectorial del logo, del export. |
| Logo de Hefesto (PNG del export → WebP) | `public/imagenes/sitio/hefesto-logo*.webp`, `favicon-32.png`, `apple-touch-icon.png` | Propiedad de César Bugueño / Hefesto | Antes iba cuatro veces como base64 de 203 kB dentro del HTML. La app del cliente (`MarcoDelCliente`) usa el mismo `hefesto-logo-128.webp`: el `hefesto-logo.png` (447 px, 152 kB) de la entrega de identidad del portal del 2026-10-05 es la misma imagen (RMSE 0,96 %) y no se agregó. |
| Iconos de marcas (Laravel, PHP, Docker, Stripe…) | `public/imagenes/sitio/tecnologias.svg` (sprite) | Trazados de estilo Simple Icons (CC0-1.0) — **origen exacto NO VERIFICADO** | Las marcas pertenecen a sus dueños; se usan para identificar tecnologías (uso nominativo) y la página lo dice: «no implican afiliación». Si alguna marca exige otra cosa en sus guías, se quita del sprite. |

Lo que **no** se trajo del export: los seis textos legales de demostración (`legal/*`), el
diccionario bilingüe del navegador, el chatbot guiado, los modales simulados (acceso, portal,
configurador, agenda, formulario que descargaba un `.txt`) y Tailwind 3.4 compilado inline.
