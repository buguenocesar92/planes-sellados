Revisé el plan contra el código real. Encontré 9 objeciones. La primera rompe el diseño en todas las páginas; las demás son ambigüedades o tests que no detectarían el error.

1. **El skip link deja una franja vacía de 44 px arriba de cada página, incluidas las de caso (Tarea 1, `plan.md:177-181`).** El plan le pone a `.hf-skip-link` `display:inline-flex; min-height:44px; padding:0 16px` y lo oculta solo con `clip-path: inset(50%)`. El `position: fixed` lo agrega recién en `:focus`. `clip-path` no saca el elemento del flujo, así que ocupa 44 px como primer hijo de `<body>`, en `/` y también en `CasePage`, que está fuera de alcance. Además se aparta del contrato que el plan dice copiar (`hefesto-laravel-ui/resources/views/components/skip-link.blade.php:44-69`). Ese contrato lo deja siempre en `position: fixed; top:0; left:0`, con `width:1px; height:1px; overflow:hidden; padding:0` y fondo `var(--hf-surface)`. En `:focus` le pone `width/height:auto`, el padding y `box-shadow`, todo con fondo.
   - **Corrección:** portar ese CSS tal cual, con `min-height: 44px; display:inline-flex` solo en `:focus`. Sumar al test de `tokens.test.ts` una aserción `toMatch(/\.hf-skip-link\s*\{[^}]*position:\s*fixed[^}]*width:\s*1px/)` y otra que exija `background: var(--hf-surface)`.

2. **La prueba de áreas táctiles fallará con el skip link (Tarea 6, punto 4, `plan.md:1447-1450`).** Para Playwright, una caja recortada de 1×1 cuenta como visible. Con la corrección 1, el `a.hf-skip-link` mide 1×1 y no llega a 24×24.
   - **Corrección:** excluir de la medición `a.hf-skip-link:not(:focus)`, y medirlo aparte ya enfocado: debe dar al menos 44 de alto.

3. **El plan no fija el apilamiento ni el encuadre del canvas (Tarea 3, `plan.md:635-640`, y Tarea 4, `:990-991`).** Faltan dos cosas:
   - No dice dónde va `.forja__pausa` respecto del canvas. Si el canvas lo tapa, el clic y la prueba de `elementFromPoint` de la Tarea 6 punto 2 fallan.
   - El póster es 4:3 y la escala del generador (118 px por unidad con `fov 35` y la cámara en z=16) solo calza si el canvas también es 4:3. Con otro aspecto, durante el fundido se ven dos lingotes desalineados.
   - **Corrección:** escribir el CSS literal en `portafolio.css`:
     - `.forja { position: relative; aspect-ratio: 4 / 3; }`
     - `.forja__poster, .forja__lienzo { position:absolute; inset:0; width:100%; height:100%; }`
     - `.forja__lienzo { pointer-events:none; }`
     - `.forja__pausa { position: relative; z-index: 1; }`, con el botón fuera de la caja del canvas (dentro del `figcaption`).
   - Agregar la aserción correspondiente en `portada.test.ts`.

4. **`destruir()` se puede ejecutar dos veces (Tarea 4, `plan.md:992-995`).** El plan conecta `webglcontextlost` a `destruir()`, y `destruir()` llama a `renderer.forceContextLoss()`, que vuelve a disparar `webglcontextlost`. Resultado: doble `dispose()` y un `alPerderContexto` espurio en cada limpieza normal.
   - **Corrección:** exigir que `destruir()` sea idempotente, con una bandera `destruida` que hace `return` si ya corrió. Además, que quite el listener de `webglcontextlost` antes de `forceContextLoss()`. Sumar a `check-motion` `assert.match(escena, /removeEventListener\('webglcontextlost'/)`.

5. **`three` puede colarse en la carga inicial por un import de tipo mal escrito (Tareas 4 y 5).** `tsconfig.json:2` extiende `astro/tsconfigs/strict`, que usa `verbatimModuleSyntax`. Si `montar.ts` escribe `import { type EstadoForja } from './escena'`, la línea se emite como `import {} from './escena'` y mete la escena y `three` en la carga inicial. `check-build` recién lo detecta en la Tarea 6.
   - **Corrección:** ordenar «desde `./escena` y `./linea-tiempo`, solo `import type …`» y agregar en `check-motion.mjs` `assert.doesNotMatch(montar, /^import\s+(?!type\b)[^;]*from '\.\/(escena|linea-tiempo)'/m)`.

6. **No hay ningún control de colores literales sobre `src/components/portafolio/*.astro` (Tarea 3, `plan.md:116-117`).** La regla «solo `var(--hf-*)`» se prueba en `src/components/hf/*` (`tokens.test.ts:292-302`) y en `portafolio.css` (`check-dossier`, nueva aserción). Un `<style>` con un `#feaf84` dentro de `Hero.astro` pasaría todos los tests.
   - **Corrección:** en `portada.test.ts`, recorrer los 8 componentes de `src/components/portafolio/` y aplicar `not.toMatch(/#[0-9a-f]{3,8}\b|rgba?\(/i)` sobre su bloque `<style>`.

7. **La verificación de la Tarea 3 no corre toda la suite (`plan.md:932-933`).** La Tarea 3 borra los dos `.md` de `src/content/cases/` (el directorio queda vacío y sin rastrear), edita `SEO.astro` y `ui.ts`, y hay tests intocables en `tests/contenido/**` y `tests/seo/**`. Una rotura ahí no aparece hasta la Tarea 6.
   - **Corrección:** agregar `npm test` a la verificación de la Tarea 3. Agregar también `npm run build` sin `CONTENIDO_DIR`, comprobando que termina con `getStaticPaths` vacío y sin error.

8. **El test de exclusión depende del tipo de comillas (`exclusion.test.ts`, `plan.md:801-802`).** Busca `"'Sector público'"` y `"'Public sector'"` con comilla simple literal. Si el constructor usa comillas dobles o template literal, falla aunque el contenido esté bien.
   - **Corrección:** decir explícitamente que `portafolio.ts` usa comillas simples (lo que vigila `check-dossier`), o cambiar la aserción a `toMatch(/['"\`]Sector público['"\`]/)`.

9. **Falta qué hacer si una captura supera su presupuesto de peso (Tarea 2, `plan.md:482-484`).** Los topes de `nextia-escritorio-1440.webp` (220 KB) y `nextia-movil-390.webp` (90 KB) no son pesos medidos, a diferencia del póster y los videos. Si los supera, el constructor no tiene instrucción y puede improvisar, por ejemplo subir el tope.
   - **Corrección:** agregar «si supera el tope con q82, reintentar con `quality=75, method=6`; si aun así lo supera, escribir `bloqueo.md`; prohibido subir el tope».

Una sugerencia que no bloquea: `montarVideos` debería respetar `navigator.connection?.saveData`, igual que `capacidad.ts`. Con ahorro de datos, no reproducir solo y mostrar «Reproducir video». Así no se descargan los 2,6 MB del MP4 en móvil sin que la persona lo pida.

CRITICA: OBJECIONES
