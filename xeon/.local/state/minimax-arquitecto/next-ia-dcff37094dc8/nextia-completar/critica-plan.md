Revisé el plan v9 contra `verificar-visual.mjs`, `Hero.astro`, `SeccionCine.astro`, `video.ts`, `Arquitectura.astro`, `Encabezado.astro`, `PieDePagina.astro`, `FranjaMarca.astro`, `Cifras.astro`, `global.css` y `vitest.config.ts`. Las citas centrales son correctas: la clave `peticion.url` sin paréntesis en `:1200`, `clasificarUrl` en `:1167-1181`, `razonMedia ?? razonToken` en `:1093`, las capas del hero en `:21-44`, el `<script>` en `:193-200` y los umbrales en `:64-67`. Encontré estas objeciones:

## Objeciones

1. **La malla de `#arquitectura` es ambigua y puede romper la sección (Tarea 2, paso 6).**
   - `Arquitectura.astro:12` es `relative border-b … bg-hf-bg`, sin `isolate`. Una capa `-z-10` dentro de esa sección se pinta **debajo** del `bg-hf-bg` de la propia sección, así que la malla no se vería.
   - Si el constructor pone «opacidad baja» como clase de la `<section>`, se apaga también todo el texto.
   - Ningún test verifica nada de esto, salvo que la cadena aparezca en `dist`.
   - **Corrección:**
     - Añadir `isolate overflow-hidden` a la `<section id="arquitectura">`.
     - Como primer hijo, insertar exactamente `<div aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10 bg-[url('/fondos/malla.svg')] bg-repeat opacity-[0.15]"></div>`.
     - Prohibir `opacity` en la sección.
     - Añadir un test en `assetsLanding.test.ts`: en `dist/index.html`, el `#arquitectura` tiene las clases `isolate`, no tiene clase `opacity-*`, y su primer hijo es `[aria-hidden="true"]` con `-z-10`.
     - Exigir `PASS [3b] Contraste real · arquitectura` en la verificación de la Tarea 2.

2. **El diagnóstico «artefacto de `astro dev`» lo califica el mismo constructor (Tarea 1, paso 1 bis).**
   - El script `diagnostico-inp.mjs` lo escribe el constructor y decide la rama que relaja el arnés en todo el plan (regla 7).
   - Un script que mida otra cosa, o mal, sale con 0 y abre la tolerancia del FAIL de `[2c]`. Es un test que pasa aunque esté mal.
   - **Corrección:** el script mide **ambos** servidores con el mismo código, levantando él mismo `astro dev` y `astro preview`. Imprime las medianas de los dos y sale con 0 **solo si** se cumplen dos condiciones:
     - en dev reproduce el fallo: alguna mediana ≥ 200 ms, en la misma interacción que reporta el `por interacción` de `[2c]`;
     - en preview todas las medianas son < 200 ms.

     Si en dev no reproduce el valor del arnés, el instrumento no sirve: parar y reportar.

3. **Una premisa sobre el movimiento reducido es falsa, y el botón de pausa queda sin verificar de foco ni de tapado.**
   - La v9 afirma que «el arnés corre con `reducedMotion: "reduce"` (`:1616`)».
   - Pero `:1613-1617` es solo el contexto de la comprobación 6 (`comprobarMovimientoReducido`), no del arnés entero.
   - No se sabe si 5d/5e (`:1443-1461`) ven los botones de pausa.
   - El hero tiene cabecera `sticky top-0 z-50` (`Encabezado.astro:15`), y la posición alternativa `top-4 right-4` es justo la que puede quedar bajo ella.
   - **Corrección:**
     - Corregir la frase de la sección «Verificación de las críticas».
     - Exigir en la Tarea 2 que el reporte muestre que el número de «elementos enfocados por teclado» de `[5d]` subió en 2 respecto de la línea base de la Tarea 0. Hay que guardar esa línea en el paso 0.
     - Si no sube, ampliar `solape-pausa.mjs` para que tabule hasta cada botón y compruebe outline ≥ 2 px y que no se cruza con el `getBoundingClientRect()` del `header`.

4. **La cita de la exclusión `[aria-hidden]` está mal etiquetada (Diagnóstico y Tarea 0, paso 1b).**
   - `verificar-visual.mjs:1469` pertenece a «(e) área táctil mínima» (`:1463`), no a `5e`.
   - `5e` es «El foco no queda tapado por la cabecera sticky» (`:1455-1456`).
   - **Corrección:** citar `:1469` como la exclusión de la comprobación de área táctil, para que la tabla de auditoría compare el hunk correcto.

5. **Las clases del botón de pausa tienen «…» y el test 5 no define «clases de posición».**
   - Con `class="… bg-hf-surface … px-4 …"` el constructor inventa el resto, y el test 5 de la Tarea 2 no puede decidir qué cuenta como «de posición».
   - **Corrección:** fijar la cadena completa:

     ```text
     absolute bottom-4 right-4 z-10 inline-flex min-h-[44px] min-w-[44px] items-center justify-center rounded-[var(--hf-radius)] border border-hf-border-3 bg-hf-surface px-4 text-[13px] font-semibold text-hf-text
     ```

     o la misma con `top-4` en lugar de `bottom-4`. El test compara el conjunto exacto de clases.

6. **No está dicha la API común de `data-pausado` (Tarea 2, paso 5 y tests 9 y 12).**
   - `pausa-video.ts` «pone `data-pausado`» y `video.ts` lee `video.dataset.pausado`.
   - Sin jsdom, `setAttribute` no actualiza `dataset` en los objetos falsos de los tests. Los dos tests pueden pasar con implementaciones que en el navegador sí funcionan, o al revés, según qué API use cada objeto falso.
   - **Corrección:** las dos piezas usan solo `video.dataset.pausado = "true"` y `delete video.dataset.pausado`. Los objetos falsos tienen `dataset: {}` y los tests 9 y 12 leen y escriben `dataset`.

7. **`fixture-texto.mjs` no tiene guarda de script.**
   - El paso previo 3 de la Tarea 2 dice que el archivo «ejecutado como script» escribe la fixture, pero no dice cómo distingue ese caso del `import` del test 4 de la Tarea 3.
   - Si escribe al importarse, el test 4 regenera la fixture desde el `dist` nuevo y pasa siempre.
   - **Corrección:** exigir `if (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) { … }`.
   - Añadir al test 4 de la Tarea 3 una comprobación: el `mtime` y el contenido de `texto-antes.json` no cambian tras importar el módulo.

8. **Kpi se contradice (Tarea 3).**
   - El plan dice «del kit se toma la estructura (franja de acento a la izquierda, …)» y también «El aspecto actual de las cifras manda». `Cifras.astro:15-24` no tiene franja.
   - Además, `--hf-shadow` se define «con un valor de la paleta Next-IA», que no es un valor.
   - **Corrección:**
     - Decidir sin franja: `Kpi` no añade bordes, sombra ni padding nuevos, y conserva `mt-3` en la etiqueta y `mt-1.5` en el detalle.
     - Fijar el literal `--hf-shadow: 0 1px 2px 0 rgb(2 6 23 / 0.4);`.
     - Añadir al test 5 que `Kpi.astro` no contiene `border-l`, `shadow` ni `var(--hf-shadow)`.

9. **El test de contraste del hero mira un solo texto (Tarea 2, test 8).**
   - Solo comprueba `--hf-muted` sobre el peor píxel.
   - En el hero también hay `text-hf-ia` a 13 px (`Hero.astro:71`, «Powered by Hefesto») y `text-hf-text`, que quedan sobre el vídeo.
   - `--hf-ia` sobre un fondo aclarado por el vídeo puede bajar de 4,5:1 aunque `--hf-muted` pase.
   - **Corrección:** el test 8 exige ≥ 4,5:1 contra `--hf-muted`, `--hf-ia` y `--hf-text`, los tres leídos con regex del `:root` de `global.css`.

CRITICA: OBJECIONES
