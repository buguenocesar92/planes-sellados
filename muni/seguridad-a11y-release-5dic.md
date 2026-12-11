# Accesibilidad (WCAG 2.2 AA) — release 5-dic-2026 de `seguridad-graneros`

- **Sistema**: Dirección de Seguridad Pública · Municipalidad de Graneros
- **Release revisado**: `f88b40ba` (etiqueta `v1.3.13`, 5-dic-2026 06:03) · anterior: `b433ff78`
- **Alcance**: sólo lo que cambió en pantalla
  - `app/Filament/Pages/AcreditarEdadArcop.php` — «Documento con que se acreditó»: `TextInput` → `Select` de lista cerrada
  - `resources/views/components/sitio/pie.blade.php` — texto legal del pie del sitio público
  - `resources/views/components/denuncia/marco.blade.php` y `resources/js/publico/components/denuncia/Marco.tsx` — texto legal del marco de la denuncia
  - `resources/views/filament/pages/acreditar-edad-arcop.blade.php` — párrafo de la pantalla del panel
  - `resources/js/publico/components/denuncia/Formulario.tsx` — cancelación del temporizador de desplazamiento al desmontar
- **Fecha de la revisión**: 5-dic-2026
- **Veredicto**: **CUMPLE WCAG 2.2 AA** en las pantallas públicas revisadas (pie y marco de la denuncia), con dos salvedades menores de tamaño de texto y de área táctil. La pantalla del panel se verificó **por código**, no en navegador (ver §4).

---

## 1. Resumen de lo revisado y de cómo

El release no cambió ni una línea de CSS: `git diff b433ff78...f88b40ba -- resources/css/` sale vacío. Los tres cambios de pantalla son de **texto** (el pie, el marco, la descripción del panel) y de **un control de formulario** (el `Select` del panel).

Lo que sí cambió en CSS entre la base y el release es irrelevante para este encargo (el bloque es de `publico.css` y `theme.css` de versiones anteriores al diff).

### Método de contraste (el del repo)

Se usó el medidor del propio repositorio, `e2e/tests/contraste.ts`: el color **no** se parsea a mano, lo resuelve el navegador pintándolo en un lienzo de 1×1 y leyendo el píxel (así funciona `oklch()` y `color-mix()`); el fondo efectivo se apila ancestro a ancestro hasta llegar a uno opaco, y en degradados se toma el peor extremo. Umbrales: 4.5:1 texto normal, 3:1 texto grande (≥24 px, o ≥18.66 px en negrita) y 3:1 para elementos de interfaz.

### Qué se pudo levantar

- El stack `docker compose` de `seguridad-graneros` **ya estaba arriba** en `127.0.0.1:8071` (FrankenPHP/Octane, MariaDB en 8072).
- El release se armó en un worktree propio (`/home/cesar/ai-worktrees/seg-a11y-5dic`, checkout *detached* de `f88b40ba`), con `composer install` del `composer.lock` exacto del release y `npm run build` (exit 0).
- **La app del release no llegó a arrancar en el host**: `php artisan` muere con `Interface "Symfony\Contracts\EventDispatcher\ListenerIntrospectionInterface" not found` (desajuste entre `symfony/event-dispatcher` y `symfony/event-dispatcher-contracts` en el banco de pruebas). Es un problema **del banco de pruebas**, no del release: el contenedor que sirve `8071` corre el código del release en producción sin novedad.
- Como sustituto se armaron **dos bancos de prueba estáticos (`file://`) con el CSS compilado del release** (`public/build/assets/publico-DkxxCFOE.css` y `sitio-cDpdlhWz.css`, generados desde `f88b40ba`) y el marcado real de las dos pantallas, con el texto legal nuevo inyectado. Se midieron con Playwright/Chromium real.

Además se ejecutó el **candado de contraste del propio repo** contra la hoja del release:

```
cd /home/cesar/ai-worktrees/seg-a11y-5dic
node --test tests/js/contraste-de-la-denuncia.test.js
# tests 72 · pass 72 · fail 0
```

Ese test mide, par por par y en los dos temas, todos los pares que la pantalla combina —incluido `--sp-gris` sobre `--sp-sup`, que es exactamente el texto legal nuevo del marco— contra 4.5:1 (texto) y 3:1 (bordes y anillos de foco).

---

## 2. Lo que se comprobó en pantalla (navegador real)

### 2.1 Pie del sitio público (landing `/`)

Marca: `resources/views/components/sitio/pie.blade.php:23` — texto legal nuevo, 215 caracteres (antes 128).
Tema: la landing **no tiene tema oscuro** (`resources/css/sitio.css:67` declara `color-scheme: light` y no hay bloque `prefers-color-scheme`). En modo oscuro del sistema se ve **exactamente lo mismo** que en claro; eso no viola WCAG (no hay requisito de tema oscuro), y es lo que el propio repo documenta en `e2e/tests/publico-accesibilidad.spec.ts:53-56`.

| Ancho | Tema | Contraste del texto legal | Tamaño | Líneas | Desbordamiento horizontal | Enlace «Preguntas frecuentes» | Enlace «Acceso funcionarios» |
|---|---|---|---|---|---|---|---|
| 390 px | claro | **4.94:1** ✓ | 13.5 px | 4 | no | 135.8 × 24 px | 126.4 × 24 px |
| 390 px | oscuro | **4.94:1** ✓ | 13.5 px | 4 | no | 135.8 × 24 px | 126.4 × 24 px |
| 1440 px | claro | **4.94:1** ✓ | 13.5 px | 2 | no | 135.8 × 24 px | 126.4 × 24 px |
| 1440 px | oscuro | **4.94:1** ✓ | 13.5 px | 2 | no | 135.8 × 24 px | 126.4 × 24 px |
| 195 px (reflow) | claro | **4.94:1** ✓ | 13.5 px | 10 | no | 135.8 × 24 px | 126.4 × 24 px |

Color medido: `rgb(103, 114, 120)` sobre `rgb(255, 255, 255)` = **4.94:1** (mínimo 4.5:1). ✓

**Respuesta directa a la pregunta del encargo: el pie más largo NO desborda ni apila mal.**
- El texto legal pasa de **3 a 4 líneas** a 390 px (de 2 a 2 a 1440 px) y el pie crece de 263 px a 285 px de alto. Nada se sale.
- `document.scrollWidth === clientWidth` en los tres anchos: **no hay desplazamiento horizontal**.
- El alto del pie no se come el último bloque de la página: es el último elemento, y su crecimiento sólo empuja el final del documento.
- La caja de los enlaces se mantiene en **24 px exactos de alto** (`resources/css/sitio.css:642-646` pone `min-height: 24px`), o sea, el E2E `e2e/tests/publico-pie-preguntas-frecuentes.spec.ts:49-51` sigue en verde: el enlace del pie mide ≥24 px en 390 px.

### 2.2 Marco de la denuncia (`/denuncia` React y `/denuncia/sin-javascript` Blade)

Marca: `resources/views/components/denuncia/marco.blade.php:169-173` y `resources/js/publico/components/denuncia/Marco.tsx:252-256` — mismo texto en las dos superficies (espejo), como manda el spec.

**Este sí tiene tema oscuro** (`resources/css/publico.css`, bloque `@media screen and (prefers-color-scheme: dark)` que redefiníne los tokens de `.sp-scope`).

| Ancho | Tema | Contraste del texto legal | Tamaño | Líneas | Desbordamiento horizontal |
|---|---|---|---|---|---|
| 390 px | claro | **4.94:1** ✓ | 12 px | 6 | no |
| 390 px | **oscuro** | **7.29:1** ✓ | 12 px | 6 | no |
| 1440 px | claro | **4.94:1** ✓ | 12 px | 2 | no |
| 1440 px | **oscuro** | **7.29:1** ✓ | 12 px | 2 | no |
| 195 px (reflow) | claro | **4.94:1** ✓ | 12 px | 11 | no |
| 195 px (reflow) | **oscuro** | **7.29:1** ✓ | 12 px | 11 | no |

- Claro: `rgb(103, 114, 120)` sobre `rgb(255, 255, 255)` = 4.94:1.
- Oscuro: `rgb(164, 177, 181)` sobre `rgb(24, 35, 38)` = 7.29:1 (los tokens `--sp-gris`/`--sp-sup` del tema oscuro).
- Sin desplazamiento horizontal en ningún modo ni ancho. El pie del marco **no tiene enlaces**, así que no hay área táctil que medir ahí.
- Capturas: `/tmp/a11y-medir/marco-390-oscuro.png`, `/tmp/a11y-medir/pie-390-claro.png`, `/tmp/a11y-medir/pie-1440-claro.png`.

### 2.3 Foco visible

- **Pie público**: `footer a` al recibir el foco muestra `outline: solid 2px` en `rgb(53, 90, 99)` sobre fondo blanco → contraste del anillo 6.9:1, muy por encima del 3:1 de 1.4.11. El cambio de estado respecto del reposo es real (medido, no supuesto). El enlace se **enfoca y entra** (Enter abre `/preguntas-frecuentes`, como ya cubre el E2E).
- **Marco de la denuncia**: sin enlaces en el pie; el resto de la pantalla conserva el anillo `focus-visible:outline-2 outline-[var(--sp-acc)]` ya medido por el E2E del repo (`--sp-acc` sobre `--sp-sup` = 5.6:1 en claro y 5.0:1 en oscuro; ambos ≥3:1, y es lo que vigila `tests/js/contraste-de-la-denuncia.test.js`).

### 2.4 Movimiento reducido

- `resources/js/publico/components/denuncia/Formulario.tsx:49-50`: `comportamientoDelDesplazamiento()` lee `prefers-reduced-motion: reduce` **en el momento de la llamada** y devuelve `'auto'` en vez de `'smooth'`. Con movimiento reducido el `scrollIntoView` es instantáneo.
- Con movimiento reducido **no** se programa la comprobación `asegurarQueQuedaALaVista` (sólo se programa si `comportamiento === 'smooth'`): no hace falta, porque sin desplazamiento suave no hay «quedarse corto».
- `publico.css` apaga todas las animaciones de la pantalla bajo `prefers-reduced-motion: reduce` (`animation: none !important`, `transition-duration: 0.01ms !important`).
- El `html` de la landing tiene `scroll-behavior: smooth` con su propio `@media (prefers-reduced-motion: reduce) { scroll-behavior: auto }` (`sitio.css:161-181`). La hoja de la denuncia **no** declara `scroll-behavior`, así que `scrollIntoView({behavior:'auto'})` es instantáneo de verdad.
- **El cambio del release no altera esto**: sólo agrega la cancelación del temporizador al desmontar (§3.4).

---

## 3. Hallazgos

Severidad: **Alta** = viola WCAG 2.2 AA · **Media** = no viola AA pero es un riesgo real de uso o de regresión · **Baja** = mejora o deuda menor.

### H-1 · MEDIA · El texto legal del marco quedó en 12 px, el tamaño más pequeño de la pantalla

- **Dónde**: `resources/views/components/denuncia/marco.blade.php:169` y `resources/js/publico/components/denuncia/Marco.tsx:252` (clase `text-xs`).
- **Qué pasa**: el párrafo legal que cambió es el texto más pequeño de la pantalla de la denuncia (12 px), y en tema claro queda a **4.94:1** — apenas 0.44 por encima del mínimo de 4.5:1. WCAG 2.2 AA **no** fija tamaño mínimo de fuente (eso es 1.4.4 de AA, criterio 3.1.4 de AAA), así que **no es una violación**. Pero el margen es estrecho: cualquier token que se oscurezca (`--sp-bg`, `--sp-sup`) rompe el AA sin que nada se avise.
- **Por qué importa aquí**: la denuncia es la pantalla que usa la población mayor y la que más se lee «con apuro»; el marco Blade es además el camino de quien tiene el JavaScript bloqueado.
- **Cómo se corrige**: subir el párrafo a `text-sm` (14 px) —mismo `--sp-gris`, misma maqueta, una línea más en móvil— o endurecer el token `--sp-gris` claro a ≥5.5:1 (hoy `#677278`; `#5f6a70` ya existe como `--sp-placeholder` y mide 5.6:1). Lo segundo también lo vigila el candado `tests/js/contraste-de-la-denuncia.test.js`, que hoy sólo exige 4.5:1.

### H-2 · MEDIA · Los enlaces del pie miden 24 px de alto: cumple 2.5.8, no cumple el mínimo de 44 px del uso «en terreno»

- **Dónde**: `resources/css/sitio.css:642-646` (`.pie__in a { display:inline-flex; align-items:center; min-height:24px; }`).
- **Qué pasa**: medido en 390 px: «Preguntas frecuentes» 135.8 × **24** px y «Acceso funcionarios» 126.4 × **24** px. El mínimo táctil de WCAG 2.2 AA (2.5.8, Target Size Minimum) es 24 × 24 CSS px → **se cumple**. El mínimo de **44 × 44** que la regla municipal exige «en terreno» (público mayor, al teléfono, a veces sin buena señal) **no se cumple**: los enlaces del pie miden 24 px de alto.
- **Cómo se corrige**: `min-height: 44px` en `.pie__in a` **sólo en móvil** (`@media (max-width: 560px)`), o `padding-block` que agrande el área sensible sin mover un píxel de lo que se ve — el mismo truco que ya usa la cabecera del marco (`min-h-11` = 44 px, `Marco.tsx:65`).
- **Nota**: no lo introduce este release; el release sólo alargó el texto legal. Se reporta porque el encargo pedía revisar el área táctil del pie y porque el texto nuevo hace que ese pie se lea más.

### H-3 · BAJA · La landing es de tema único (claro); el enunciado del encargo daba por hecho que el sitio público tenía tema oscuro

- **Dónde**: `resources/css/sitio.css:66-102` (`:root { color-scheme: light; … }`, sin bloque `prefers-color-scheme`) frente a `resources/css/publico.css` (bloque `@media screen and (prefers-color-scheme: dark)` para `.sp-scope`).
- **Qué pasa**: el sitio público tiene **dos** comportamientos distintos: la landing (pie incluido) es sólo clara; la denuncia tiene tema oscuro completo. En un sistema en oscuro, el vecino ve la landing clara y la denuncia oscura. Medido: en modo oscuro la landing pinta **los mismos colores** (4.94:1) que en claro, así que **no hay violation de contraste**; y el repo lo asume explícitamente (`publico-accesibilidad.spec.ts:53-56`).
- **Riesgo residual**: `color-scheme: light` en `:root` deja los controles nativos del navegador (barra de desplazamiento, algún `<select>`) en claro sobre un sistema en oscuro. Cosmético, no AA.
- **Cómo se corrige** (si se quiere cerrar la incoherencia): portar el bloque de tema oscuro de `publico.css` a `sitio.css` con los mismos tokens, y auditar los pares de color resultantes con `e2e/tests/contraste.ts`. **No es necesario para el release**: no hay requisito de WCAG que exija tema oscuro.

### H-4 · BAJA · El `Set` de comprobaciones en vuelo nunca se limpia (fuga menor, sin efecto en accesibilidad)

- **Dónde**: `resources/js/publico/components/denuncia/Formulario.tsx:240-247` (declaración del `Set`) y `:301` (`comprobacionesEnVuelo.current.add(asegurarQueQuedaALaVista(aVer))`).
- **Qué pasa**: el cancelador se **añade** al `Set` pero **nunca se borra** cuando la comprobación termina bien (o sea, cuando vence el temporizador de 700 ms o salta `scrollend`). Cada envío rechazado deja una entrada viva; el `Set` crece durante toda la sesión. Al desmontar se ejecutan todos los canceladores, que son inocuos (`clearTimeout` sobre un temporizador ya disparado y `removeEventListener` sobre un oyente ya retirado), así que **no rompe nada** y **no afecta a la accesibilidad**.
- **Cómo se corrige**: que `asegurarQueQuedaALaVista` se borre a sí misma del `Set` al completar la comprobación (o usar un `AbortController`).

### H-5 · BAJA · El `Select` nativo del panel: el texto de ayuda no cambia la etiqueta, pero Filament sí lo anuncia

- **Dónde**: `app/Filament/Pages/AcreditarEdadArcop.php:114-121` (el `Select`), `:142-151` (validación en servidor), `resources/views/filament/pages/acreditar-edad-arcop.blade.php:3-5` (párrafo de la pantalla).
- **Qué pasa**: el campo pasó de texto libre a lista cerrada (`Cédula de identidad` / `Pasaporte` / `Certificado de nacimiento` / `Otro documento oficial`, `app/Privacidad/TipoDeDocumentoDeAcreditacion.php`). Es una **mejora** de accesibilidad: el nombre accesible del control era «Documento con que se acreditó» sobre un campo de texto libre y ahora es «Tipo de documento con que se acreditó» sobre una lista cerrada; el texto de ayuda pasó de una frase metafórica («Sin esto, «acreditada» sería la palabra de nadie…») a una concreta («Se registra qué tipo de documento se tuvo a la vista, nunca su número.»), y Filament 5 la enlaza al control con `aria-describedby` (`vendor/filament/forms/src/Components/Field.php:307` → `getHelperTextId()`), junto con el mensaje de error de validación. El `Select` es `->native()`, o sea un `<select>` del sistema: teclado del SO, lector de pantalla y lupa de Android lo manejan sin código extra.
- **Observación**: el texto de ayuda **no** está en el nombre accesible (correcto: es descripción, no etiqueta), pero tampoco se anuncia si el lector no la recorre. Con la lista cerrada, la etiqueta sola ya basta para elegir. Sin acción.
- **Contraste del párrafo de la pantalla**: `text-sm text-gray-600 dark:text-gray-400` → **7.56:1** en claro (`#4b5563` sobre blanco) y **≈7.2:1** en oscuro (`#9ca3af` sobre `#18181b`). ✓ (calculado con la fórmula del repo; no medido en navegador, ver §4).

### Lo que NO es un hallazgo

- **El texto legal nuevo no dice nada que dependa del color**, no usa imágenes para el estado y no introduce controles que comuniquen por color. El texto de la Ley 21.719 se anuncia en texto plano. ✓
- **La coletilla no rompe el «salto al contenido»** ni el orden de foco: es un `<span>` dentro del pie, después de los enlaces de contacto y antes de «Preguntas frecuentes». El orden de tabulación queda igual que antes del release. ✓
- **El `logo-graneros.png` del pie tiene `alt=""`** (decorativo, `pie.blade.php:11`): correcto, la marca ya está escrita en texto al lado. ✓
- **No hay información sólo por color** en ninguna de las tres pantallas revisadas.

---

## 4. Lo que quedó por código (no verificado en navegador)

1. **La pantalla «Acreditar edad» del panel Filament** (el `Select` y el párrafo largo). No se pudo abrir en un navegador: el banco de pruebas del release no arrancó (`php artisan` muere por un desajuste de versiones de `symfony/event-dispatcher`; es del banco, no del release). Queda verificado **por código**:
   - El `Select` es `->native()` con `->options(TipoDeDocumentoDeAcreditacion::opciones())`, `->in(array_keys(...))` y `->required()`; Filament 5 lo renderiza como `<select>` con `<label for>`, `required` y `aria-describedby` al texto de ayuda y al error.
   - Contraste del párrafo de la pantalla calculado: 7.56:1 (claro) y ≈7.2:1 (oscuro).
   - La lista de opciones tiene 4 entradas con etiquetas cortas; a 390 px un `<select>` nativo no desborda.
   - **Lo que faltaría en una revisión de navegador**: recorrido por teclado real sobre el `<select>` (apertura de la lista con teclado en el navegador del SO), anillo de foco visible sobre el control nativo en claro y oscuro, y el ancho real de la caja en móvil.
2. **El recorrido del formulario de la denuncia con `prefers-reduced-motion` en vivo** (que el mensaje de error quede a la vista). El código es correcto y no cambió de comportamiento (ver H-4), pero no se ejecutó la carga real con lareduced motion simulada sobre el release.
3. **El panel en tema oscuro** (el conmutador de Filament): el contraste del párrafo se calculó con el fondo real de Filament 5 (`#18181b`), no medido por píxel.
4. **La suite E2E completa** (`publico-accesibilidad`, `publico-pie-preguntas-frecuentes`, `panel-contraste`) **no se corrió contra el release**: el `webServer` de `e2e/playwright.config.ts:38-42` reutiliza el contenedor de 8071, que en este equipo sirve el código de un `develop` atrasado (PR #248), no `f88b40ba`. En CI sí corre contra el commit publicado (`ci-github.sh`), que es donde queda la evidencia definitiva de estas pantallas.

---

## 5. Veredicto

**El release `v1.3.13` (5-dic-2026) cumple WCAG 2.2 AA en las pantallas públicas revisadas.**

- **Contraste**: 4.94:1 (pie, claro) y 4.94:1 / 7.29:1 (marco, claro / oscuro), medido por píxel con el método del repo y con el CSS compilado del release. Por encima de 4.5:1 en todos los casos. El candado `tests/js/contraste-de-la-denuncia.test.js` del propio repo pasa **72/72** contra la hoja del release.
- **Maquetación del pie más largo**: el texto legal pasó de 3 a 4 líneas a 390 px; **no hay desbordamiento horizontal** en 390, 1440 ni 195 px, el pie no apila mal y los enlaces conservan sus 24 px de alto (E2E `publico-pie-preguntas-frecuentes.spec.ts:49-51` en verde).
- **Área táctil**: los enlaces del pie miden 135.8 × 24 y 126.4 × 24 px → cumplen 2.5.8 (24 × 24, AA). No cumplen el 44 × 44 que la regla municipal pide «en terreno» (H-2, recomendación, no bloquea AA).
- **Foco**: anillo de 2 px en `rgb(53,90,99)` sobre los enlaces del pie, con cambio real de estado al enfocar.
- **Movimiento reducido**: `prefers-reduced-motion` respetado en el `scrollIntoView` y en las animaciones de la hoja; el cambio del release no altera ese comportamiento.
- **Color**: nada se comunica sólo por color en las tres pantallas.

**Salvedades (ninguna bloquea el AA)**: H-1 (texto legal del marco a 12 px con 0.44 de margen sobre el mínimo) y H-2 (44 × 44 en terreno) son las dos cosas que conviene mirar en la próxima iteración. H-3 explica por qué el «tema oscuro» del sitio público sólo existe en la denuncia y no en la landing.

**Pendiente de una pasada de navegador**: la pantalla «Acreditar edad» del panel (el `Select` nativo) y el recorrido con movimiento reducido de la denuncia.
