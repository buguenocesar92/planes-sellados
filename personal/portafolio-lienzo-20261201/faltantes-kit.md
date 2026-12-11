# Faltantes de hefesto-laravel-ui según el lienzo del portafolio

Fecha: 2026-12-01. Para la sesión dueña del kit. Solo lectura: no se editó ningún repo.

**Qué NO se hizo.** Nada se verificó renderizado: no se abrió navegador, no se corrió ninguna suite, build ni docker. Todo lo "verificado" es lectura de código; las alturas y los contrastes son **calculados** a mano (fórmula WCAG 2.x de luminancia relativa) a partir de los hex de los tokens. Lo que no se pudo leer en código se marca «sin confirmar».

**Fuentes y convención de rutas**
- Lienzo (`L/`) = `/home/cesar/Dev/reports/personal/portafolio-lienzo-20261201/project/`. Hoja: `L/portafolio.css` (410 líneas). Pantallas: `L/*.dc.html`.
- Kit (`K/`) = contenido de `origin/develop` (commit 3100f62) leído con `git show`. Un `K/resources/...:N` es archivo:línea de develop, NO del checkout local (que está en otra rama).
- Sitio (`S/`) = `/home/cesar/ai-worktrees/portafolio-contenido-instantanea/` (commit c8af3f0).
- Rótulos: **[V]** verificado leyendo el código · **[L]** tomado del lienzo sin confirmar contra render · **[C]** calculado por mí desde el código · **[NC]** no confirmado.

## Resumen para quien lee solo esto

- A: **10 piezas pedidas + 2 extra** (encabezado de sección; cabecera de página pública) que el lienzo también construye sin kit. Ninguna existe en develop [V: `git ls-tree` de `resources/views/components`, 100+ componentes, ninguno equivalente].
- B: **6 piezas pedidas + 1 extra** (empty-state action).
- **Afirmaciones del lienzo que NO se confirman tal cual**: (1) «los enlaces del pie y la barra no dibujan foco» → el kit no declara regla, pero el foco nativo del navegador sigue existiendo; no se puede afirmar «sin foco visible» sin renderizar; (2) «objetivos de 32 a 40 px» → el breadcrumb mide 24 px, no 32-40; (3) ninguno de los objetivos medidos incumple WCAG 2.5.8 (24 px, nivel AA): lo que incumplen es la regla propia de 44 px (y 2.5.5 AAA); (4) la «opción elegida solo por fondo» es casi exacta: el kit también cambia el color del texto y añade sombra, pero no el peso ni ninguna marca; (5) la regla 2.5.8 sobre los enlaces de brand-bar/brand-footer probablemente se cumple por la excepción de espaciado.
- **Hallazgo propio del sitio**: ninguna página Astro monta una isla React hoy (ver C). Hero.tsx y Contador.tsx existen pero ningún `.astro` los importa [V].

---

## A) Piezas que NO existen en el kit

Tokens `--hf-*` en común a todas: familia `--hf-font-sans` / `--hf-font-mono`, `--hf-text`, `--hf-muted`, `--hf-accent`, `--hf-border`, `--hf-surface`. Solo se listan los específicos de cada una. Cada fila de cada tabla se verificó contra `L/portafolio.css` [V]; los ratios de contraste de A1 a A10 están en la sección B-bis al final.

### A1. Hero de sitio público — propuesto: `site-hero`

| Campo | Contenido |
|---|---|
| Dónde se usa | `L/Main.dc.html:25-55` (`section.px-hero`, `.px-hero__main` línea 26, título `.px-display` línea 28, bajada línea 29, acciones líneas 30-33, tarjeta de apoyo `hf-card` línea 35). CSS: `L/portafolio.css:317-318`; apila a 1 columna en `@container pf (max-width: 860px)` líneas 393-394. |
| Stack | Astro (estático) como envoltorio; sin interactividad propia. Blade para paridad con el kit. React no hace falta (no tiene estado). |
| Estados dibujados | Solo reposo. Dos botones `lg` dentro (sus estados son los de `button`). No hay vacío/carga/error [L]. |
| Tokens | `--hf-text`, `--hf-accent` (el `em` del titular, `portafolio.css:309`), `--hf-muted` (bajada), `--hf-bg`; gaps y `clamp()` fijos en px, no tokens. |
| Ejemplo real | Eyebrow «Ingeniero de software / Chile / Desde 2018»; titular «Construyo. Recupero. *Protejo.*» (la última palabra en acento); bajada «Del código al servidor. Desarrollo plataformas, recupero sistemas heredados y diseño controles de seguridad que se sostienen en producción.»; botones «Explorar trabajo →» (primary lg) y «Mi enfoque» (ghost lg); tarjeta «Un sistema es más que su interfaz» con 3 filas (Producto / Confianza / Operación). |
| Más cercano en el kit | `K/resources/views/components/page-header.blade.php:19-22` (eyebrow + h1 de 24 px + subtítulo 14 px, acciones a la derecha). No cubre: tamaño máximo 24 px (línea 21), no tiene columna de apoyo, `max-width:60ch`. También `pantalla-resultado` y `plantilla-pantalla` son para paneles autenticados [V solo por nombre/props; no se leyeron enteros]. |

### A2. Escala tipográfica de sitio — propuesto: tokens `--hf-text-*` + clases `.hf-display/.hf-h1/.hf-h2/.hf-h3/.hf-lead/.hf-body` (o componente `heading`)

| Campo | Contenido |
|---|---|
| Dónde se usa | CSS `L/portafolio.css:306-314`. Uso: eyebrow `Main.dc.html:27,60,74,95`; display `Main.dc.html:28`; h1 `CV.dc.html:27`, `Caso.dc.html:29`, `Proyectos.dc.html:25`, `Publicaciones.dc.html:25`; h2 `Main.dc.html:61,96,124`, `Pie.dc.html:25`; h3 `Main.dc.html:75,103,108,113`, `Proyectos.dc.html:52`; lead 6 pantallas; text `Main.dc.html:62,77,97`… |
| Stack | Los tres: Blade (clases), Astro (clases), React (componente `Heading`/`Text` o solo las clases). Es CSS: debe vivir en `hefesto-ui.css`, no en un componente. |
| Valores del lienzo [V en CSS] | display `clamp(44px, 9cqi, 104px)`, 800, `-.045em`, lh .95 · h1 `clamp(32px, 5cqi, 54px)`, 800, `-.03em`, lh 1.06 · h2 `clamp(26px, 3.6cqi, 38px)`, 800, lh 1.1 · h3 `clamp(19px, 2.2cqi, 23px)`, 700, lh 1.22 · lead `clamp(16px, 1.6cqi, 19px)`, lh 1.5, `max-width:58ch` · text 15 px, lh 1.55, 62ch · eyebrow 11 px mono 600 `.08em` mayúsculas. |
| Estados | No aplica. |
| Tokens | Usa `--hf-text`, `--hf-muted`, `--hf-accent`, `--hf-font-mono`. Los tamaños NO son tokens hoy: son literales en el CSS. |
| Ejemplo real | «El trabajo habla.» (h2) · «Arquitectura es decidir qué no arriesgar.» (h2) · «Entender antes de intervenir.» (h3). |
| Más cercano en el kit | `page-header.blade.php:21` (24 px/800/-.02em, en estilo en línea) y `:19` (eyebrow). **El eyebrow del lienzo es idéntico al del kit** (11 px mono 600, `.08em`, mayúsculas, acento) [V comparando `page-header.blade.php:19` con `portafolio.css:306`]: solo falta exponerlo como pieza. Nota: el lienzo usa unidades `cqi` (contenedor); el kit usa `@media`; decidir cuál. |

### A3. Tarjeta de proyecto — propuesto: `project-card` (variantes `compacta` y `ancha`)

| Campo | Contenido |
|---|---|
| Dónde se usa | Compacta: `Main.dc.html:69-84`. Ancha con ficha lateral (`hf-dl`): `Proyectos.dc.html:45-~72`. Cargando: `EstadosLista.dc.html:31`. CSS `portafolio.css:322-329` (colapsa a 1 columna línea 393). Se apoya en `hf-card` (`portafolio.css:113`). |
| Stack | Astro (lista estática de contenido) y React si el filtro de «Proyectos» filtra en cliente (hoy `Proyectos.dc.html:35` usa `onChange`, es interacción de lienzo). |
| Estados dibujados | Reposo; hover solo el de `hf-card` (sombra, `portafolio.css:115`); cargando = esqueleto con `role="status" aria-busy` (`EstadosLista.dc.html:31`); la lista vacía y el error se dibujan a nivel de lista, no de tarjeta (`EstadosLista.dc.html:29,33`). La tarjeta no es enlazable entera: el foco lo reciben sus acciones. No dibuja deshabilitado [L]. |
| Tokens | `--hf-font-mono`, `--hf-muted`, `--hf-text` (número `b` de 20 px, `portafolio.css:324-325`), `--hf-surface`, `--hf-border`, `--hf-radius-lg`, `--hf-shadow(-md)` (vía `hf-card`). |
| Ejemplo real | Número «02» · año «2026» · rubro «Aplicación / Privacidad» · título «Seguridad integrada al código.» · resumen «Componentes Laravel para tokenización de datos personales y gestión auditable de derechos de los titulares.» · herramientas (etiquetas): PHP, Laravel, Criptografía, ARCOP · acción «Ver decisiones de ingeniería →». Ancha añade `dl`: Contexto / Aporte / Decisiones, y un segundo botón «Explorar repositorio» cuando hay repo. |
| Más cercano en el kit | `card.blade.php` (contenedor, `hf-card` en línea 9) + `record-item.blade.php` (título como enlace, tono de estado; pensado para registros de panel) + `description-list`. Ninguno tiene número/año/rubro, lista de etiquetas ni acciones al pie. |

### A4. Fila de publicación — propuesto: `post-row`

| Campo | Contenido |
|---|---|
| Dónde se usa | `Publicaciones.dc.html:45-54` (normal), `:56-65` y `:67-76` (pendiente/marcador), `EstadosLista.dc.html:39` (cargando). CSS `portafolio.css:332-339`; 1 columna ≤860 px (línea 396). |
| Stack | Astro + enlace; React solo si hay búsqueda en cliente (hoy `Publicaciones.dc.html:39` es un `input` sin lógica). |
| Estados dibujados | Reposo; enlace del título hover (subrayado 2 px en acento, `portafolio.css:336`) y foco (outline 3 px `--hf-focus`, línea 337); `--pendiente` = borde punteado `--hf-field-border`, sin sombra (338-339), con insignia «Por redactar»; cargando (esqueleto); vacío «Sin coincidencias» (`EstadosLista.dc.html:37`); error (`:41`). Sin deshabilitado. |
| Tokens | `--hf-muted`, `--hf-field-border`, `--hf-focus`, `--hf-accent`, `--hf-radius-sm`. |
| Ejemplo real | `<time>` «28 oct 2026» · insignia «Caso» (info) + etiqueta «Arquitectura» · título enlazado «Islas Docker Rootless: aislamiento multi-tenant sin privilegios» · resumen «Por qué cada sistema vive en su propio UID POSIX con un dockerd rootless, y qué superficie de ataque elimina.» · «Leer →». |
| Más cercano en el kit | `record-item.blade.php` / `record-list` (título enlace + estado). No cubre rejilla de 132 px para fecha ni acción a la derecha. No hay `time` semántico en ninguno. |

### A5. Prosa de artículo — propuesto: `prose`

| Campo | Contenido |
|---|---|
| Dónde se usa | `Caso.dc.html:33-~42` (`article.px-prose`: h2, p, y 3 `hf-alert` de nota). CSS `portafolio.css:342-345`. |
| Stack | Astro (el contenido sale de Markdown: `S/package.json` trae `markdown-it`; casos en `S/src/content/cases/*.md`). Necesita Blade solo si el panel previsualiza. React no. |
| Estados | No aplica. |
| Tokens | `--hf-text`; 17 px/1.65, `max-width:68ch`, gap 18 px. |
| Cobertura real | **Solo `h2` y `p` están estilados** [V `portafolio.css:343-345`]. Faltan `h3`, `ul/ol`, `code/pre`, `blockquote`, `a`, `img/figure`, `table`, `hr`: un Markdown real los necesita (sin confirmar cuáles usan los dos casos de `S/src/content/cases/`). |
| Ejemplo real | h2 «Contexto» + «Varios sistemas institucionales conviven en la misma estación. El riesgo principal es que el compromiso de uno escale al host o a los demás.» |
| Más cercano | Ninguno. `hoja.blade.php` es documento imprimible institucional; no es prosa web. |

### A6. Tabla de contenidos — propuesto: `toc`

| Campo | Contenido |
|---|---|
| Dónde se usa | `Caso.dc.html:57-66` (dentro de un `hf-card`, `nav aria-labelledby`, `ol.px-toc`). CSS `portafolio.css:348-352`; contenedor pegajoso `.pf-aside` línea 353 (`top:64px`), estático ≤860 px (línea 397). |
| Stack | Astro (anclas). Resaltar la sección activa al desplazarse necesitaría JS: React o un script mínimo. El lienzo **no dibuja** ítem activo [L]. |
| Estados dibujados | Reposo, hover (subrayado + `--hf-text`), foco (outline 3 px, offset -3). Sin `aria-current`, sin deshabilitado, sin vacío (con 0 encabezados no debería emitirse). |
| Tokens | `--hf-muted`, `--hf-text`, `--hf-border` (separador), `--hf-focus`, `--hf-topbar-h` no se usa (el `top:64px` es literal: riesgo de tapar el foco, 2.4.11 [NC]). |
| Ejemplo real | «En este caso»: Contexto · Decisión · Resultado. Ítems de 44 px de alto (`portafolio.css:349`). |
| Más cercano | `nav-menu.blade.php` (árbol de navegación del panel, `aria-current` por clave) y `stepper`. Ninguno es lista de anclas intra-página. |

### A7. Enlace de texto con flecha — propuesto: `link-arrow` (o `button` variante `link`)

| Campo | Contenido |
|---|---|
| Dónde se usa | `Main.dc.html:82`, `Publicaciones.dc.html:52`, fila de estados `Estados.dc.html:27` («Enlace de texto · pendiente del kit»). CSS `portafolio.css:356-362`. |
| Stack | Blade, Astro y React (es un `<a>` con icono; en React es una línea). |
| Estados dibujados (los cuatro) | Reposo (subrayado 1 px, offset 4 px), hover (`.is-hover`, subrayado 2 px), foco (`.is-focus`: outline 3 px `--hf-focus` offset 2 + `--hf-ring`), deshabilitado (`aria-disabled="true"` con `role="link"`, `--hf-muted`, sin subrayado, cursor no permitido). Sin cargando/error. |
| Tokens | Color: `--hf-accent-strong` en claro, `--hf-accent` en oscuro (`portafolio.css:356,358`); `--hf-focus`, `--hf-ring`, `--hf-radius-sm`, `--hf-muted`. Alto 44 px fijo (`min-height`, línea 356). |
| Ejemplo real | «Ver decisiones de ingeniería →», «Leer →». Con `aria-label` más largo para distinguir enlaces repetidos («Leer «Islas Docker Rootless»»). |
| Más cercano | `button.blade.php`, variante `ghost`/`subtle` (K línea 76-77): tienen caja, relleno y borde; no hay variante sin caja. `a.hf-crumb` (`breadcrumb.blade.php:155-158`) es un enlace subrayado pero a 12.5 px/24 px. |

### A8. Banda de llamada a la acción — propuesto: `cta-band`

| Campo | Contenido |
|---|---|
| Dónde se usa | `Pie.dc.html:21-33` (justo sobre `brand-footer`), repetida al cierre de todas las pantallas. CSS `portafolio.css:365-367`. |
| Stack | Astro (+ Blade). Sin estado. |
| Estados | Solo reposo; botones `lg` dentro. |
| Tokens | `--hf-surface`, `--hf-border` (borde superior), `--hf-text`, `--hf-muted`. |
| Ejemplo real | Eyebrow «Contacto» · «¿Construimos algo que resista?» · «Para colaborar en ingeniería de plataformas, desarrollo y seguridad de aplicaciones.» · botones «Conversar sobre un proyecto →» (primary lg) y «Código en GitHub ↗» (ghost lg). |
| Más cercano | `alert.blade.php` (tiene `hf-alert__acciones`, pero es un aviso con tono, no una sección) y `empty-state`. Ninguno. |

### A9. Conmutador de tema sin servidor — propuesto: `theme-toggle`

| Campo | Contenido |
|---|---|
| Dónde se usa | **No está dibujado en el lienzo** (`L/Pendientes.dc.html:30`: «Por eso el lienzo no lo dibuja»). Ubicación prevista: la barra (`Barra.dc.html`). |
| Stack | Astro estático + una isla mínima (React o JS plano). Hoy el sitio fija `<html class="dark">` [V `S/src/layouts/BaseLayout.astro:23`] y no tiene conmutador. |
| Por qué el kit no sirve [V] | `K/resources/views/components/selector-tema.blade.php:1-8` exige `action` (POST); líneas 12-18 y 37-44: la elección se guarda en **cookie escrita por una ruta del anfitrión**, "nunca en localStorage", y se aplica con Alpine + `fetch` (línea 72 de la vista). Un sitio estático no tiene esa ruta ni Alpine. |
| Variantes necesarias [C, a partir del kit] | sistema / claro / oscuro (las tres del kit), persistencia en `localStorage`, script inline en `<head>` anti-parpadeo (el kit advierte que bajo CSP con nonce ese script cuesta), activar `data-hf-theme` (el kit lo acepta: `hefesto-ui.css:231-233` agrupa `[data-hf-theme="dark"]`, `[data-theme="dark"]`, `.dark`). Nota: el sitio usa `.dark` (`S/src/styles/global.css:7`), compatible. |
| Estados | Los de `segmented` (reposo, hover, foco, elegido) + `role="status"` con el estado en texto; el kit ya lo dice (líneas 24-35). |
| Más cercano | `selector-tema.blade.php` (envuelve `segmented`). Confirmado que no cubre el caso sin servidor. |

### A10. Navegación pública plegable para teléfono — propuesto: `nav-colapsable` (o `site-nav`)

| Campo | Contenido |
|---|---|
| Dónde se usa | `Barra.dc.html:38-47` usa `tabs-ruta` con 5 enlaces (Inicio, Proyectos, Casos, Publicaciones, CV). `Pendientes.dc.html:30`: «en 390 px parte en dos filas. Falta una variante con menú.» CSS: `.pf-navband` `portafolio.css:155-156` (pegajosa). |
| Stack | Astro + isla React (botón, estado abierto, Esc, trampa de foco) o `<details>`/CSS sin JS. |
| Estados dibujados | **Ninguno de menú**: el lienzo no dibuja el estado plegado ni el abierto. Solo dibuja `tabs-ruta` envolviendo [V `tabs-ruta.blade.php:252-255`: `flex-wrap:wrap` deliberado por 1.4.10]. |
| Requisitos del proyecto [C] | Atrapa foco y cierra con Esc; botón de 44×44; funciona sin JS si se puede; `aria-expanded`; foco no tapado por la barra pegajosa. |
| Más cercano | `tabs-ruta.blade.php` (landmark `nav` + `aria-current`, **se reutiliza el marcado**), `drawer.blade.php:21-37` (Alpine + `x-trap.inert.noscroll`, Esc, `role="dialog"`: depende de Alpine/plugin Focus), `nav-menu`, `topbar`. Ninguno es un `nav` público que se pliega; el drawer es de panel y requiere Alpine (no existe en el sitio Astro). |

### A11 (extra). Encabezado de sección — propuesto: `section-head`
`L/portafolio.css:51-52` (`.pf-headrow`, es de familia `pf-`, composición, pero se repite): `Main.dc.html:58,93`, `CV.dc.html:25`, con eyebrow + h2 + texto + acción a la derecha. Más cercano: `page-header.blade.php` (solo h1; título de página, no de sección). [V]

### A12 (extra). Cabecera de página pública — propuesto: `site-pagehead`
`.px-pagehead` `portafolio.css:319`, usada en `CV.dc.html:23`, `Caso.dc.html:23`, `Proyectos.dc.html:23`, `Publicaciones.dc.html:23`: eyebrow + h1 grande + lead, con padding `clamp(28px,5cqi,64px)`. Más cercano: `page-header.blade.php` (24 px, pensado para panel). Se resuelve junto con A2.

### Otras clases `px-*` encontradas (todas cubiertas arriba)
`px-eyebrow(--muted)`, `px-display`, `px-h1/h2/h3`, `px-lead`, `px-text` → A2. `px-hero*` → A1. `px-pagehead` → A12. `px-proj*` → A3. `px-post*` → A4. `px-prose` → A5. `px-toc` → A6. `px-link` → A7. `px-cta*` → A8. No hay más `px-*` sin cubrir [V: lista por conteo de clases en los `.dc.html`].

### Etiqueta de tecnología (`hf-badge` sin punto)
Se trata en B porque usa un componente existente, pero implica que falte una pieza «tag/lista de etiquetas» (`ul.pf-badges`, `portafolio.css:110`, lista de `<li class="hf-badge">`). El kit no emite la `ul`: el consumidor la compone.

---

## B) Piezas del kit que existen y hubo que ajustar

Criterios WCAG 2.2: **2.5.8** Target Size (Minimum) AA = 24×24 px (con excepciones de espaciado/en línea); **2.5.5** Target Size (Enhanced) AAA = 44×44; la regla propia del proyecto exige 44×44 en terreno (`/home/cesar/.claude/CLAUDE.md`). **2.4.7** Focus Visible AA; **1.4.11** Non-text Contrast 3:1; **1.4.1** Use of Color; **1.4.3** Contrast 4.5:1.

### B1. button

| Campo | Contenido |
|---|---|
| Dónde en el kit | `K/resources/views/components/button.blade.php:14-18` (tamaños), `:51-55` (base: `line-height:1`, `border:1px`). Sin `min-height`; sin `@media (pointer: coarse)` en esta vista [V: `git grep 'pointer: *coarse'` solo da bulk-bar, data-table, segmented, sortable-table]. |
| Medición [C] | `line-height:1` → altura = font-size + padding vertical×2 + 2 de borde. **sm** 12.5+12+2 = **26.5 px** · **md** 13.5+18+2 = **33.5 px** · **lg** 15+22+2 = **39 px**. Con ícono (svg 15 px, `button.blade.php:73`): sm 29, md 35, lg 39. |
| Criterio | 2.5.8 AA: **cumple** (todos ≥ 24). Incumple solo 44 px (2.5.5 AAA y regla propia). |
| Ajuste del lienzo | `L/portafolio.css:99-100` `min-height:44px` sobre `.pf .hf-btn` en todos los anchos. Decisión (d) en `Decisiones.dc.html`: «lg mide 39 px y md 34 px». |
| ¿Confirmado? | **Sí**: lg 39 y md 33.5 (≈34), tal como dice el lienzo. **NO se confirma** que lg «llegue a 44»: no llega. |
| Plan existente | `K/docs/PENDIENTE.md:19`, `ui-tacto-y-movil`: «área táctil de 44 px», plan escrito, sin empezar. |

### B2. segmented

| Campo | Contenido |
|---|---|
| Dónde en el kit | `K/.../segmented.blade.php:188-191` (`.hf-seg`, 12.5 px/600, padding 6×14), `:208-218` (`:has(input:checked)` y `.hf-seg--on`: `background:--hf-surface; color:--hf-text; box-shadow:--hf-shadow`). Radio real 0×0 y transparente (`:142`). |
| Medición [C] | Contenedor `--hf-surface-2`; opción elegida `--hf-surface`. Contraste fondo elegido vs contenedor: **claro #ffffff/#f5f6f8 = 1.08:1; oscuro #111620/#181e2a = 1.08:1**. Contra el borde del contenedor (`--hf-border`): 1.28 claro, 1.43 oscuro. Texto elegido vs no elegido: elegido `--hf-text` 16.87:1 (claro) / 14.73:1 (oscuro) sobre `--hf-surface`; no elegido `--hf-muted` sobre `--hf-surface-2` 5.81:1 / 4.84:1. Peso: **600 en ambos estados** (`:189`). Altura [C]: 12.5 px × lh heredada (≈1.3-1.55 → 16-19) + 12 = **≈28-31 px**. |
| Criterio | **1.4.1** (el estado se distingue por fondo y tono de texto, ambos color/luminosidad) y **1.4.11** (el indicador de estado 1.08:1, bajo 3:1; la sombra no cuenta). 2.5.8 cumple (≥ 24). |
| Ajuste del lienzo | `L/portafolio.css:187-189`: punto de 6 px en acento antes del texto cuando está elegido (`::before`), con comentario «Hallazgo A3 del kit». Móvil ≤860: `min-height:44px` (línea 403). |
| ¿Confirmado? | **Parcial.** «Solo por el fondo» es impreciso: cambian fondo, color de texto y sombra; no peso ni forma. La falta de un portador no cromático y los 1.08:1 sí se confirman. |

### B3. brand-bar y brand-footer

| Campo | Contenido |
|---|---|
| Dónde en el kit | brand-bar `K/.../brand-bar.blade.php:37-47`; brand-footer `K/.../brand-footer.blade.php:68-81`. **Ninguna regla `:focus-visible`** en ninguno de los dos ni en `hefesto-ui.css` [V: `git grep focus-visible origin/develop -- resources/css` sin resultados]. brand-bar: enlace de vuelta sin subrayado en reposo (`:45`); footer: `text-decoration:none` (`:77`), solo hover subraya (`:78`). |
| Medición [C] | Contraste efectivo sobre `--hf-brand-dark #223b59`: bar texto #e8f1f2 **9.95:1**; separador con opacidad .55 → **4.21:1** (decorativo, aria-hidden; el comentario del kit «más de 4:1» se confirma); enlace de vuelta (.8) 7.03:1; footer enlaces #d9e6e8 8.94:1; legal (.7) 5.29:1; h4 `--hf-brand-accent` 6.35:1. Foco con `--hf-focus` sobre ese azul: claro `#0f766e` **2.09:1** (bajo 3:1), oscuro `#f59e0b` 5.32:1; el lienzo usa `--hf-brand-accent #feaf84` = **6.35:1**. Objetivos: enlace de marca inline-flex con logo de 26 px → **≈26 px** de alto; enlace de vuelta a 11.5 px sin altura propia (flex item bloqueado, alto = line-height heredada ≈ 14-18 px); enlaces del footer inline a 12.5 px, lh 1.55 → ≈19 px. |
| Criterio | **2.4.7** AA (foco visible) y, por contraste del foco, 1.4.11 (3:1; el `--hf-focus` claro sobre el azul de marca da 2.09:1 si se reutilizara). Objetivos: 2.5.8 sería fallo en el enlace de vuelta solo si falla la excepción de espaciado; por estar aislado (spacer a la izquierda) y los del footer separados ≥ 25 px de paso vertical, la excepción probablemente se cumple [NC]. |
| Ajuste del lienzo | `portafolio.css:137-138` (min-height 30 px + outline 3 px `--hf-brand-accent`), `:298-299` (footer: subrayado + foco), móvil `:406-407` (44 px). |
| ¿Confirmado? | **Confirmado**: el kit no declara foco ni subrayado en reposo. **NO confirmado**: que «no dibujan foco visible» — sin regla propia el navegador aplica su anillo por defecto (no se renderizó, y su contraste sobre #223b59 no se midió). Sí se confirma que si el sistema anfitrión usa un `*{outline:none}` o un reset, no queda foco. Lo seguro: el foco de los demás componentes es un outline propio de 3 px; estos dos son la excepción. |

### B4. tabs-ruta, pagination, breadcrumb

| Pieza | Código en develop | Medición [C] | Criterio | Ajuste del lienzo |
|---|---|---|---|---|
| tabs-ruta | `tabs-ruta.blade.php:257-263` `min-height:40px; padding:9px 13px; font-size:13.5px; line-height:1.25` | Altura **40 px** (el contenido da 34.9; manda el mínimo). Ancho = texto + 26 px (+ badge). | 2.5.8 cumple; 44 px no | `portafolio.css:403` (`min-height:44px` ≤860). Sin `pointer: coarse` en la vista [V]. |
| pagination | `pagination.blade.php:129-135` `.hf-page{min-width:32px;height:32px;padding:0 9px}` | **32×32 px** mínimo | 2.5.8 cumple; 44 px no | `portafolio.css:403-404` (44×44 ≤860). `--off` usa `--hf-hint` (4.89:1 claro, 5.72 oscuro sobre `--hf-bg`) [C], correcto. |
| breadcrumb | `breadcrumb.blade.php:153` `.hf-crumb{min-height:24px;padding:0 2px}` | Alto **24 px** = justo el umbral; ancho = texto + 4 px (un rótulo de 1-2 caracteres quedaría bajo 24 de ancho [C]) | 2.5.8: **en el límite** | `portafolio.css:405` (44 ≤860). |

¿Confirmado? **Confirmado** que son pequeños frente a 44 px. **Corrección al lienzo**: `Pendientes.dc.html` dice «objetivos de 32 a 40 px»; el breadcrumb mide **24 px**, no 32-40.

### B5. badge (uso como etiqueta de tecnología)

| Campo | Contenido |
|---|---|
| Código | `K/.../badge.blade.php:3` ya tiene `'dot' => true` (se puede apagar con `dot=false`) [V]; estilo `:19-22` (11 px mono 600, padding 3×9, `line-height:1`). |
| Medición [C] | Alto 11+6+2 = **19 px**; no interactivo (2.5.8 no aplica). Tono `neutral`: `--hf-muted` sobre `--hf-surface-3`: **5.41:1 claro, 4.55:1 oscuro** (pasa 4.5:1 por 0.05; margen casi nulo en oscuro). Borde `--hf-border` 1.11/1.24:1 (no requerido, no interactivo). |
| Criterio | 1.4.3 cumple en ambos temas por poco en oscuro. |
| Ajuste del lienzo | Sin punto, dentro de `ul.pf-badges` (`portafolio.css:110`; `Main.dc.html:78-80`, `Caso.dc.html:52`, `Proyectos.dc.html:56`). Sin CSS nuevo: es solo el uso. |
| ¿Confirmado? | **Sí**: el kit ya permite el uso sin punto; lo que falta es documentarlo (o crear `tag`) y la `ul`. El lienzo lo plantea como duda; no es un hueco técnico. |

### B6. Componentes React (ajuste de stack, no de CSS)
`L/Pendientes.dc.html`: «El kit es Blade. El sitio es Astro + React.» Confirmado en C.

### B7 (extra). empty-state: acción
`K/.../empty-state.blade.php:86`: `.hf-empty__action{min-height:36px}`. Lienzo: `portafolio.css:262` lo sube a 44. [V] 2.5.8 cumple.

### B-bis. Contraste de piezas de A (todos [C], de `hefesto-ui.css` develop)
| Par | Claro | Oscuro |
|---|---|---|
| `.px-link` (accent-strong / acento) sobre `--hf-surface` | #115e59/#fff **7.58** | #f59e0b/#111620 **8.43** |
| `.px-link` sobre `--hf-bg` | **7.01** | **8.95** |
| Foco `--hf-focus` sobre `--hf-surface` | #0f766e/#fff **5.47** | **8.43** |
| Foco sobre `--hf-surface-3` | **4.71** | **7.31** |
| Botón primario (`--hf-on-accent` sobre `--hf-accent`) | **5.47** | **8.95** |
| Botón deshabilitado (muted sobre surface-3) | **5.41** | **4.55** |
| tabs-ruta activo (acento sobre `--hf-bg`) | **5.06** | **8.95** |
| TOC reposo (`--hf-muted` sobre `--hf-surface`) | **6.28** | **5.25** |

---

## C) Port a React: componentes `hf-*` que el lienzo usa

Conteo = ocurrencias de la clase raíz en el marcado fuente de los `.dc.html` (las listas que se repiten por `sc-for` cuentan una vez). «Prod» = pantallas del sitio (Main, Barra, Pie, Proyectos, Publicaciones, Caso, CV); «Docs» = tableros de documentación (Estados, EstadosLista, Decisiones, Pendientes).

| Componente del kit | Clase raíz | Prod | Docs | Equivalente React hoy |
|---|---|---|---|---|
| badge | `hf-badge` | 32 | 42 | **Parcial**: `S/src/components/ui/badge.tsx` (shadcn, otra API/estilo, no `--hf-*`) |
| card | `hf-card` | 16 | 16 | **Parcial**: `S/src/components/ui/card.tsx` (shadcn) |
| button | `hf-btn` | 12 | 17 | **Parcial**: `S/src/components/ui/button.tsx` (shadcn, cva) |
| description-list | `hf-dl` | 5 | 2 | No |
| alert | `hf-alert` | 4 | 2 | No |
| brand-stripe | `hf-brand-stripe` | 2 | 0 | No |
| segmented | `hf-segmented` | 2 | 4 | No |
| timeline | `hf-timeline` | 2 | 0 | No |
| brand-bar | `hf-brand-bar` | 1 | 0 | No |
| brand-footer | `hf-brand-footer` | 1 | 0 | No |
| skip-link | `hf-skip-link` | 1 | 0 | No (`.hf-skip-link` en `portafolio.css:64-68`) |
| tabs-ruta | `hf-tabr` | 1 | 0 | No |
| pagination | `hf-pagination` | 1 | 0 | No |
| breadcrumb | `hf-crumbs` | 1 | 4 | No |
| input (+ `hf-field`) | `hf-input` | 1 | 5 | No |
| empty-state | `hf-empty` | 0 | 2 | No |
| skeleton | `hf-skel` | 0 | 36 | No |
| brand-logo | SVG en línea (`Barra.dc.html:25`, `Pie.dc.html:38`), sin clase | 2 | 0 | No (el SVG se copia a mano) |

Utilidades `hf-num` (21 usos) y `hf-sr` (2) también se usan: en el kit viven dentro de otros componentes (`data-table.blade.php:334`, `announcer.blade.php:131`), no como utilidades exportadas [V].

**Estado del lado del kit**: develop **no tiene ninguna fuente React** (`resources/js` solo trae `echo.js`, `filepond-video.js`, `mapa-personas.js`, `nombre-accesible-select.js`, `_leaflet-global.js`) [V `git ls-tree`]. Equivalente React en el kit: **0 de 18**.

**Estado del lado del sitio (`S/`)** [V]:
- Stack real: Astro `^7.4.4` + `@astrojs/react ^7.1.0` + React `^19.3.1` + Tailwind `^4.3.3` + shadcn (radix-ui, cva, lucide) + gsap + three.
- Páginas: `src/pages/index.astro`, `src/pages/en/index.astro`, `src/pages/cases/[slug].astro`, `src/pages/en/cases/[slug].astro` → todas Astro.
- **Ninguna usa una isla React**: `grep client:` solo da el README de `infrastructure`; `Landing.astro` solo importa Astro/CSS/datos. `Hero.tsx` (18 líneas) y `Contador.tsx` (7) no los importa ningún `.astro`; `InfrastructureExperience.tsx` tampoco. Los `ui/*.tsx` solo los usan esos dos.
- Tema: `<html class="dark">` fijo (`BaseLayout.astro:23`), Tailwind con `@custom-variant dark` (`global.css:7`). No usa `--hf-*` ni sus clases (`grep 'hf-'` sin resultados).
- Conclusión: el sitio está en Astro puro; «port a React» solo se justifica donde haya estado (filtro de proyectos, búsqueda de publicaciones, conmutador de tema, menú plegable, TOC activo). El resto (A1, A2, A4, A5, A8) puede ser Astro/CSS; si el kit quiere un único origen, el camino es **CSS compartido + marcado**, no componentes React.
- Dependencia a notar: `drawer` y `selector-tema` del kit dependen de Alpine/Livewire; el sitio no los tiene.

---

## D) Tokens añadidos por el lienzo sobre `ds/hefesto/tokens.css`

`L/ds/hefesto/tokens.css` (generado de `tokens.json`) trae los colores y radios, pero **no** los de abajo; `L/portafolio.css:14-39` los reintroduce con los valores de `K/resources/css/hefesto-ui.css` [V: comparados uno a uno]:

| Token | Claro | Oscuro | Motivo | Línea lienzo |
|---|---|---|---|---|
| `--hf-font-sans` | 'DM Sans' … | 'IBM Plex Sans' … | `tokens.css` solo define `--font-sans`/`--font-mono` (sin prefijo `hf-`); los componentes usan `--hf-font-*` | 16, 27 |
| `--hf-font-mono` | 'DM Mono' … | 'IBM Plex Mono' … | idem | 17, 28 |
| `--hf-ease` | cubic-bezier(.22,1,.36,1) | igual | transiciones | 18 |
| `--hf-dur` / `--hf-dur-slow` | 160 ms / 600 ms | igual; 0 con `prefers-reduced-motion` | transiciones | 19-20, 36-38 |
| `--hf-ring` | color-mix 30% acento | 35% | anillo de foco | 21, 29 |
| `--hf-glow` | none | `0 0 6px currentColor` | punto del badge | 22, 30 |
| `--hf-on-danger` | #fff | #0b0f14 | hover de `button danger` | 23, 31 |
| `--hf-topbar-h` | 56px | 52px | `scroll-margin` del foco | 24, 32 |
| `--hf-logo-plate-fg` (oscuro) | (heredado) | #0b0f14 | tokens.css solo lo declara en claro | 33 |

`tokens.css` además solo conoce `[data-theme="dark"]`; el kit acepta también `[data-hf-theme]` y `.dark` (`hefesto-ui.css:231-233`), y por eso el lienzo escribe los dos atributos en `.pf`.

**No añadió tokens para lo nuevo (px-\*)**: tamaños de texto, anchos de lectura (58/62/68 ch), alto de objetivo 44 px, `top:64px` del aside, `132px` de la fecha de publicación son **literales** en `portafolio.css`. Propuesta: `--hf-text-display/h1/h2/h3/lead/body`, `--hf-measure`, `--hf-target` (44px) y `--hf-sticky-top`. [C]

Además el lienzo simula estados con clases `.is-hover` / `.is-focus` (p. ej. `portafolio.css:90-92, 77`) que **no existen** en el kit; son un recurso de documentación, no se portan.
