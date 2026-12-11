# hefesto-laravel-ui: inventario de la reescritura (PR #9, cerrado)

Fecha: 2026-12-01. Solo lectura. Refs: reescritura = `origin/feature/reescritura-limpia` (9094abe); base = `origin/develop` (3a36de6, 0.2.1).
Spec de referencia: `origin/feature/docs-claude-kit-multistack-spec:docs/superpowers/specs/2026-12-01-kit-multistack-design.md`.
No ejecuté pruebas ni PHPStan en ninguna rama: todo es lectura de fuente (marcado abajo lo no verificado).

## 1. Qué es la reescritura

**El porqué no está en README/CHANGELOG/DESIGN** (el CHANGELOG solo dice «Reescritura desde cero»; no hay DESIGN.md). Está en los mensajes de commit:
- `e4d2882`: «Retirar la implementación anterior, **derivada de código ajeno**, antes de la reescritura limpia... sin mirar el código anterior. Se conservan solo los hooks».
- `9094abe`: «Construida en un repositorio sin historia, en una caja aislada que no veía el código anterior ni el ajeno, a partir de lo que usan calify-fit-api, hefesto-scaffold, hefesto-cotizador, hefesto-laravel-acceso y hefesto-laravel-mfa. Solo se reescribió lo que se usa (12 de 90 componentes...). Control de similitud con jscpd».
- Es decir: es una limpieza de procedencia/licencia (Ley 17.336), no una mejora de diseño. Ver sorpresa 1.

**Historial:** 25 commits (`git log origin/develop..origin/feature/reescritura-limpia`), todos del 23-nov, el último borra y rehace. Merge-base 521dbca (anterior a develop actual: develop avanzó con 0.2.0/0.2.1, botón con estados, Filament 5.12.2, etc. que la rama no tiene).

**Diff contra develop:** 295 archivos, +3.756 / -70.401. 223 borrados, 35 modificados, 31 añadidos, 1 renombrado. 72 archivos en el árbol (develop: 269).

**Estructura que deja:** `config/`, `resources/{css,images,js,views/components,views/filament}`, `src/` (provider, `Filament/HefestoPanel`, `Filament/Privacidad/*`), `tests/`, `.githooks`, `.github/workflows/ci.yml`. Sin `DESIGN.md`, `SKILL.md`, `package.json`, `scripts/`, `workbench/`, `docs/`, `testbench.yaml`, `.gitleaks.toml`, `.gitattributes`, `src/Support/Nonce.php`.

**Componentes que deja: 12** (alert, badge, button, chart-bar, empty-state, kpi, otp-input, progress, ring, skeleton, stat, stepper). Develop tiene 90.

**Qué elimina (conteos del diff, borrados):**
| Categoría | Borrados |
|---|---|
| Vistas de componente (`resources/views/components`) | 78 (de 90; quedan 12) |
| Pruebas en `tests/` (incluye 29 bancos de navegador `tests/navegador/*.py|php`, 6 fixtures, 4 helpers) | 80 + 29 + 6 + 4 (cifras por carpeta del diff; en total ~119 archivos de prueba/soporte) |
| JS (`_leaflet-global`, `echo`, `mapa-personas`, `README`) | 4 |
| Workbench/vitrina (vistas, rutas, provider, Livewire, `ejemplos.php`, `testbench.yaml`) | ~8 |
| Docs y gobierno (`DESIGN.md`, `SKILL.md`, `docs/INSPIRATION.md`, `docs/THIRD_PARTY_NOTICES.md`, `.gitleaks.toml`, `.gitattributes`) | 6 |
| Herramientas (`scripts/a11y-check.py`, `scripts/gen-registry.py`, `package.json`, `package-lock.json`) | 4 |
| PHP: `Nonce.php`, contrato `BuscaTitulares`, y SolicitudResource pasa de 1.107 a 161 líneas | 2 + recorte |

**Los 12 componentes comparados en tamaño (R / D líneas):** button 11/103, alert 14/112, badge 3/29, skeleton 7/24, stat 16/109, empty-state 8/91, kpi 10/37, progress 13/50, ring 20/76, chart-bar 30/62, stepper 16/225, otp-input 36/54. El recorte viene de quitar funcionalidad, no solo CSS (ver §3).

## 2. Archivos que existen en la reescritura y no en develop

`git diff --name-status` da 31 «A» + 1 «R». Comparación directa de árboles coincide.

| Archivo / grupo | Qué es | ¿Vale? |
|---|---|---|
| `resources/images/hefesto-marca.svg` + tag `hefesto-ui-images` + `tests/Feature/PublicacionImagenesTest.php` | Marca neutra (yunque, 64x64, `role=img` con `<title>`) publicable | Poco. Develop ya dibuja un yunque neutro dentro de `brand-logo` (SVG por trazos). Solo útil si se quiere un SVG estático para `/design-sync` o Astro. |
| `resources/views/filament/franja.blade.php`, `pie-de-barra.blade.php` | Franja de marca y pie de sidebar como vistas incluidas con `Blade::render('@include')` | No: develop ya los tiene en `HefestoPanel` (hooks `TOPBAR_BEFORE`, `SIDEBAR_FOOTER`) y con tests `FranjaDeMarcaTest`. |
| `src/Filament/Privacidad/SolicitudResource/Pages/ViewSolicitud.php` + `infolist()` + `canView/canEdit/canDelete` | Página de ficha de solo lectura con acciones Tomar/Resolver en la cabecera | No/baja. Develop ya tiene Tomar, Resolver, **Rectificar, Suprimir, Exportar** en la tabla (SolicitudResource 1.107 líneas). Lo único que no tiene es la página de vista con infolist; si se quiere ficha, se haría sobre el recurso de develop, no portando esto. |
| `tests/Fixtures/Filament/*` (5), `tests/Filament/*` (7 pruebas), `tests/Fixtures/migrations/2026_01_01_*` | Arnés Filament nuevo (panel, usuario, persona de prueba) y pruebas ARCOP | No: develop tiene su propio arnés (`PanelArcopDePruebaProvider`, `Vecino`, etc.) y más pruebas ARCOP. |
| `tests/Support/Css.php` | Helper: lee la hoja, extrae tokens por bloque, calcula contraste WCAG | **Sí, idea útil** (S): es la prueba «los cuatro bloques de tema coinciden y cumplen AA» sin navegador. Develop mide contraste con Playwright/`a11y-check.py` y con `tests/Helpers/ReglasCss.php`; esta es una prueba rápida de Pest para CI sin navegador. |
| `tests/Feature/TokensTest.php` | Comprueba que cada token temático existe en los 4 bloques (claro, oscuro-media, `.dark`/`data-theme`, forzado claro), que claro==forzado claro y oscuro==oscuro, y contraste >=4,5 / >=3 | **Sí** (S/M). Develop tiene 105 tokens y múltiples bloques; hay que adaptar la lista. Encaja en cimientos (CI sin navegador, mientras el runner no los tenga). |
| `tests/Componentes/EstilosDelMuestrarioTest.php` («bloque idéntico en ambas hojas») | Prueba que un bloque CSS entre marcadores es byte a byte igual en `hefesto-ui.css` y `hefesto-ui-filament.css` | **Idea sí, código no**: es el mismo patrón que la spec pide para la hoja concatenada derivada («prueba que falla si está desactualizada»). Reaprovechar el patrón de marcadores `/* === ... === */`. |
| `tests/Feature/PublicacionFilamentTest.php` | Prueba que `vendor:publish --tag=hefesto-ui-filament` publica exactamente 3 archivos | Baja. Develop cubre publicación en otras pruebas (no verifiqué cuáles). |
| `tests/Feature/PaqueteTest.php`, `tests/Pest.php`, `tests/TestCase.php` | Arnés del paquete | No. |
| `.githooks/pre-push.xeon-*`, `strix-guard.sha256` | Hooks locales (también en develop, salvo variantes) | No (ajeno al kit). |

## 3. Componentes en ambos: primera ola de la spec

**Resumen: de los 13 componentes que cita la tarea (más Icon, que no existe en ninguna rama), la reescritura solo trae 6** (button, badge, alert, skeleton, stat, empty-state). **No trae** card, app-shell, sidebar, nav-item, topbar, page-header ni brand-logo. Esos 7 los borra y no los reescribe: para ellos no hay nada que rescatar.

Ojo: la reescritura **no usa `@once` ni `Estilos`**: pone todo el CSS de componentes en `resources/css/hefesto-ui.css` (874 líneas, de las cuales ~740 son componentes) y copia el mismo bloque a `hefesto-ui-filament.css` (con prueba de igualdad). Es justo el patrón que `DESIGN.md` §7 de develop prohíbe y que la spec rechaza (enfoque B / «dos copias»). Su virtud es otra: **el marcado** es corto y limpio.

| Componente | Reescritura (R) | Develop (D) | Qué hace mejor R | Qué hace peor R |
|---|---|---|---|---|
| **button** | `R:resources/views/components/button.blade.php:1-11`; CSS en `R:resources/css/hefesto-ui.css:136-170` | `D:.../button.blade.php:1-103`; sizes y base como `style` inline (líneas 14-18, 51-55); resto de CSS en `@once` (67-102) | Marcado de 11 líneas; **tamaño por clases** `hf-btn--sm/md/lg` en vez de `padding:...` inline; variantes por lista blanca (`in_array`) con respaldo seguro; `min-width:44px` y `min-height` 32/40/44 (D no fija alto mínimo: ~32 px en md, contra la regla de 44 px táctil); no emite `style=` (su prueba `ButtonTest` lo exige). Es exactamente la migración «inline a clases» que pide la spec. | No tiene `disabled`, `loading`, `aria-busy`, spinner, protección de doble envío con Livewire/Alpine, `role=link` en `<a>` inactivo, `forced-colors`, ni `prefers-reduced-motion` propio del botón, ni `hover: hover`, ni `--hf-surface-3`. Variantes: primary/secondary/danger/ghost (D: primary/ghost/subtle/danger; `subtle` se perdería). Foco sí es `outline` 3px. **Portar tal cual regresiona 0.2.0/0.2.1.** |
| **badge** | `R:.../badge.blade.php:1-3`; CSS `R:css:249-356` | `D:.../badge.blade.php:1-29`, 1 `style` inline con tokens (pill con punto, mono 11 px) | Marcado de 3 líneas, clases modificadoras `hf-badge--ok`, lista blanca de tonos, sin `style` (D tiene uno de 7 declaraciones). Añade tono `accent`. | CSS con **colores literales de respaldo** (`#334155`, `#dcfce7`...) y triple copia de oscuro (`.dark`, `[data-theme]`, media query): rompe la regla de la spec «solo `var(--hf-*)`, nunca un color literal». Pierde el punto (`dot`), el borde, el `--hf-glow` y la tipografía mono de la firma de `DESIGN.md` §9. Los tokens `--hf-badge-*` no existen en ninguna hoja. |
| **alert** | `R:.../alert.blade.php:1-14`; CSS `R:css:197-225` | `D:.../alert.blade.php:1-112`, 4 `style` | Marcado de 14 líneas con clases `hf-alert--ok/warn/danger/info` y borde de 4 px; sin `role` por omisión (igual que D 0.19). `data-hf-tone` para estado. | Glifos son texto Unicode (`✓ ! × i`) en vez de los 4 SVG distintos de D (que dan forma distinta por tono: triángulo, octógono...). Pierde `role` opt-in (`role="status|alert|note"`), slot `icon`, y el catálogo de glifos. En D `icon` acepta nombre del catálogo (no HTML); en R `icon` se imprime escapado (seguro, pero sin SVG). |
| **skeleton** | `R:.../skeleton.blade.php:1-7`; CSS `R:css:358-384` | `D:.../skeleton.blade.php:1-24` | **Validación del ancho/alto** con regex `^\d+(\.\d+)?(px|%|rem|em)?$` (R:3-5). En D, `$width/$height/$rounded` se interpolan crudos dentro de `style="display:block;width:{$width};..."` (D:11): si algún sistema le pasa dato de usuario hay inyección de CSS. SVG con `aria-hidden` y `focusable=false`; animación que se apaga con movimiento reducido. | Shimmer es solo parpadeo de opacidad; pierde el degradado con `color-mix`. `rounded` es booleano (D acepta cualquier radio CSS). Tiene `--hf-surface-2` literal de respaldo `#e5e7eb`. |
| **stat** | `R:.../stat.blade.php:1-16`; CSS `R:css:386-470` (mezclado con kpi) | `D:.../stat.blade.php:1-109`, 7 `style` | Marcado de 16 líneas, **0 estilos inline**, `role=group` + `aria-labelledby` (misma idea que D), delta con clases `--sube/--baja/--igual` y texto oculto «subió/bajó» + flecha `aria-hidden` (misma regla que D, más corta). Tests propios (`CifrasYVacioTest`) cubren delta oscuro AA. | Sin `spark` (minigráfico), sin `hint`; id derivado solo de `Str::slug($label)` (D añade respaldo `sha1` cuando el slug sale vacío, ej. rótulo solo con símbolos: en R queda `hf-stat--rotulo` duplicable). Tono `accent` extra. |
| **empty-state** | `R:.../empty-state.blade.php:1-8`; CSS `R:css:449-475` aprox. | `D:.../empty-state.blade.php:1-91`, 7 `style` | Marcado de 8 líneas, 0 inline, **nivel de título configurable** (`level` 2-6, `<h2>..<h6>`; D usa `<div>` sin semántica de título), acciones por slot. | Pierde `mode` (`no-data` vs `no-matches`), `filter`, `actionHref/actionLabel`, `announce`, íconos por modo. Ese diseño (dos vacíos opuestos para el funcionario) es funcional, no cosmético: no se pierde. |

**Los 7 que R no tiene:** `card` (D 29 líneas, 6 `style`), `app-shell` (53, 1 `style`, sin `@once`), `sidebar` (214, 0 `style`, `@once`), `nav-item` (35), `topbar` (63, 6 `style`), `page-header` (25, 6 `style`), `brand-logo` (44). Para estos, la reescritura no aporta nada, ni siquiera referencia.

**Segunda ola (informativo):** R trae `progress` (`<progress>` nativo con rótulo `aria-labelledby`, 13 líneas, R:progress:1-13; D usa `div role=progressbar` con relleno inline), `chart-bar` (**SVG decorativo con `aria-hidden` + `<table class="hf-sr-only">` con `<caption>` como alternativa textual**, R:chart-bar:17-29; D no tiene alternativa en tabla, solo `title`), `ring` y `stepper` (R 16 líneas contra D 225: D es mucho más completo, no rescatar). Los de progress/chart-bar/ring encajan en «segunda ola» (Progress, ChartBar de la spec).

## 4. Pruebas, accesibilidad, CI, documentación

- **Pruebas de la reescritura (28 archivos):** 6 de componentes + 3 de feature de componentes (`ButtonTest`, `AlertTest`, `OtpInputTest`), 4 de paquete/tokens/publicación, 7 de Filament, fixtures. Son pruebas de render con `Blade::render` que **no leen el fuente con regex** (solo `ButtonTest` lee la hoja para comprobar clases `hf-btn--*`/foco). Esa es una virtud respecto del punto 5 de «Restricciones» de la spec (pruebas que leen el fuente Blade con regex). La mayoría de ellas prueba cosas que develop ya prueba con otras pruebas más amplias (128 archivos en `tests/`).
- **Accesibilidad:** la reescritura **no trae herramientas**. Borra `scripts/a11y-check.py` (axe + contraste real en claro/oscuro, 4 páginas), la vitrina y los 29 bancos de navegador de develop. Lo único que aporta es el chequeo de contraste por cálculo en PHP (`tests/Support/Css.php` + `TokensTest`), sin navegador. Valioso como complemento barato para CI.
- **CI:** R `ci.yml` es un solo job `calidad`: pint --test + phpstan + pest, con `runs-on` condicional (`vars.RUNNER_CI == 'xeon'` y no-fork), `permissions: contents: read`, `persist-credentials:false`, checkout del paquete compartido por `HEFESTO_READ_TOKEN`. Develop también corre Pint+PHPStan+Pest (1 job «Pint + PHPStan + Pest») y, por la spec, instala Node 22 y `npm ci`. La selección de runner Xeon con rechazo de forks es un patrón aprovechable; **no pude comparar el `ci.yml` de develop completo**: la salida se recortó (113 líneas omitidas); no verificado si develop ya lo tiene. `composer.json` de R usa repositorio `path` a `../hefesto-laravel-shared` con versión forzada 1.0.0; develop usa VCS con `no-api`. No rescatar.
- **Documentación:** README de R (tabla de tokens, configuración de marca, etiquetas de publicación, garantías) es corto y correcto. README de develop: no lo leí; develop tiene además DESIGN.md (11 secciones) y SKILL.md que R borra. Nada que rescatar salvo, quizá, la tabla de etiquetas de publicación como punto de partida del «alias para Inertia/Astro» (publicación), y es menor.
- **Tokens (`hefesto-ui.css`):** R tiene 64 tokens contra 105 de develop. Faltan en R: `--hf-surface-3`, `--hf-dur*`, `--hf-ease`, `--hf-glow`, `--hf-on-danger`, `--hf-panel`, `--hf-scrim`, `--hf-shadow-md/lg`, `--hf-topbar-h`, `--hf-logo-plate*`, `--hf-field-border-error`, `--hf-accent-soft`, `--hf-brand-*` parcial. Solo añade `--hf-medidor`. **Los tokens de R son un subconjunto: no rescatar.**

## 5. Rescatar

| Ítem | Dónde está | Por qué sirve | Ola / carril de la spec | Esfuerzo |
|---|---|---|---|---|
| Validación de `width`/`height` del skeleton por regex (cierra inyección de CSS) | `origin/feature/reescritura-limpia:resources/views/components/skeleton.blade.php:3-5` | En develop `$width/$height/$rounded` van crudos dentro de `style` (`D:skeleton.blade.php:11`). Es una mejora de seguridad real; se aplica a develop en 3 líneas. | Básicos (Skeleton), o antes como arreglo suelto | S |
| `TokensTest` + `Css` helper: tokens presentes en los 4 bloques de tema, claro==forzado claro, oscuro==oscuro, contraste AA por cálculo | `R:tests/Feature/TokensTest.php`, `R:tests/Support/Css.php` | Prueba rápida de Pest, sin navegador, que corre en CI hoy; la spec admite que el CI no tiene navegadores y la paridad es deuda. Hay que adaptar lista de tokens (105) y no copiar los hex fijos. | Cimientos (pruebas / CI) | M |
| Patrón «bloque entre marcadores idéntico en dos hojas» como prueba de hoja derivada | `R:tests/Componentes/EstilosDelMuestrarioTest.php:1-40` | La spec pide una hoja concatenada derivada con prueba que falle si está desactualizada; esto es un esqueleto del mismo mecanismo (leer por marcadores, `toBe`). Solo se toma la idea, no el código. | Cimientos (hoja concatenada) | S |
| Marcado corto con **tamaño y variante por clases** + lista blanca (`in_array`) y sin `style` | `R:resources/views/components/button.blade.php:1-11` y `R:resources/css/hefesto-ui.css:136-170` | Es la forma que la spec quiere para `Estilos`/`resources/css/components/button.css`. Referencia para sacar `$sizes`/`$base` de `D:button.blade.php:14-18,51-55`. **Sin tocar** la lógica de estados de D (líneas 19-49, 62). Aprovechar los tamaños táctiles `min-height 32/40/44`, `min-width 44`. | Cimientos (piloto Button) | S |
| Prueba «no emite `<style`, `<script` ni `style=`, ni con nonce» | `R:tests/Feature/Componentes/ButtonTest.php:~38-47` | Cumple la regla de la spec («sin estilos en línea salvo valores dinámicos»); se adapta a «sin `style=`» una vez migrado cada componente. | Cimientos / Básicos (por componente) | S |
| `chart-bar` con tabla `sr-only` como alternativa textual | `R:resources/views/components/chart-bar.blade.php:17-29` | D no da alternativa de lectura al gráfico (WCAG 1.1.1 / datos). Idea directa para ChartBar. | Segunda ola | S |
| `progress` con `<progress>` nativo + `aria-labelledby` | `R:resources/views/components/progress.blade.php:1-13` | Semántica nativa en vez de `role=progressbar` manual; valor y máximo saneados. Evaluar: D ya cumple, mejora marginal. | Segunda ola | S |
| `empty-state` con nivel de título (`<h2..h6>`) | `R:resources/views/components/empty-state.blade.php:2,5` | D usa `<div>` para el título; encabezado real mejora navegación por lector. Sumar la prop `level` sin perder `mode`. | Básicos (EmptyState) | S |
| Tabla de etiquetas de publicación del README | `R:README.md` (sección «Publicación») | Punto de partida del texto de alias Inertia/`exports` Astro. Menor. | Publicación | S |
| Selección de runner Xeon con exclusión de forks en `ci.yml` | `R:.github/workflows/ci.yml` (`runs-on`) | Posible si develop no lo tiene. **No verificado** (ver §4). | Cimientos (CI) | S |

## No rescatar

- **Los 7 componentes de estructura (card, app-shell, sidebar, nav-item, topbar, page-header, brand-logo):** R no los tiene.
- **Todo el CSS de componentes en `hefesto-ui.css`:** duplica el bloque en dos hojas, usa colores literales de respaldo y viola `DESIGN.md` §7 y el enfoque A de la spec.
- **button (lógica):** R pierde disabled/loading/Livewire; develop 0.2.1 es estrictamente mejor.
- **alert, stat, empty-state (funcionalidad):** R pierde glifos distintos por tono, `role` opt-in, `spark`, `mode no-data/no-matches`.
- **`ring`, `stepper`, `kpi`:** R más simple pero menos completo (stepper 16 contra 225 líneas).
- **`otp-input`:** R 36 contra D 54; no comparado en detalle (no verificado).
- **Todo lo de Filament/ARCOP:** develop tiene Tomar, Resolver, Rectificar, Suprimir, Exportar y un recurso de 1.107 líneas; R es un recorte de 161. `ViewSolicitud` solo si César quiere ficha de solo lectura, sobre el recurso de develop.
- **JS (`filepond-video.js` 49→21 líneas, `nombre-accesible-select.js` 78→22):** R los recorta y quita la documentación del porqué (fix WCAG 4.1.2 en el campo del titular ARCOP).
- **Tokens (64 contra 105), composer.json, README, LICENSE (cambia el titular de «César Bugueño» a «Hefesto»):** subconjunto o neutral.
- **Archivos de hooks y arnés Filament:** duplican lo existente.

## Sorpresas y riesgos

1. **El motivo del PR #9 es de procedencia, no de diseño, y sigue abierto.** El commit dice que la implementación de develop está «derivada de código ajeno»; `docs/THIRD_PARTY_NOTICES.md` de develop afirma lo contrario («ningún archivo contiene código, markup ni CSS copiado» de 33 repos MIT) y `docs/INSPIRATION.md` registra productos de pago solo vistos en navegador. La reescritura nació de un control de similitud con jscpd que **no está en el repo** ni sus resultados. Al seguir con develop, esa duda (Ley 17.336, el paquete se redistribuye bajo licencia privada) queda sin cerrar: conviene que César decida si basta el aviso de terceros o si hay que correr un control equivalente sobre develop. No verifiqué cuál de las dos afirmaciones es cierta.
2. **La reescritura elimina 7 de los 13 componentes que la spec necesita** (card, app-shell, sidebar, nav-item, topbar, page-header, brand-logo) y ni siquiera nombra Icon. Fusionarla habría roto el carril de estructura.
3. **Es el patrón que la spec rechaza** (CSS global en `hefesto-ui.css` copiado a la hoja del panel). Aun así, su prueba de igualdad entre hojas es una buena idea para la hoja derivada.
4. **Regresiones de seguridad/a11y en R:** pierde el fix de nombre accesible en selects con buscador (ARCOP) y el atributo `role` de alert/estado deshabilitado/anti doble envío del botón.
5. Mejora real que sí está solo en R: el skeleton valida ancho/alto (develop tiene inyección de CSS potencial si recibe dato de usuario).

## No verificado
- Ninguna prueba ejecutada (ni Pint/PHPStan) en ninguna de las dos ramas.
- Contenido completo del `ci.yml` de develop (salida recortada).
- Si develop ya prueba `vendor:publish` de forma equivalente a `PublicacionFilamentTest`.
- Detalle de `otp-input`, `kpi`, `ring` entre ramas; README de develop.
- Las 29 vs 32 pruebas de `tests/navegador`: conté 32 en develop por ruta y 29 borrados en el diff (el resto son `.php` auxiliares que podrían tener otro conteo).
- Cifras de «pruebas borradas» por carpeta son aproximadas: el diff las muestra por carpeta, no sumé duplicados.
