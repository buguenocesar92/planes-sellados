## Revisión de seg-tel-f5b-r8, ronda 1

Los dos commits del plan cumplen casi todo lo pedido:
- **Columna del 1511:** crece a `lg:flex-[2]` cuando hay transcripción, las tres columnas llevan `min-w-0`, la transición va solo bajo `motion-safe:` y el dato sale del store.
- **Región de transcripción:** tiene `border border-borde-control`. El desvanecido es una clase en `consola.css` dentro de `@layer components`, sin `style` inline y sin hex nuevo en TSX.
- **Botón:** se llama «Ir a lo último» y al pulsarlo el foco pasa a la región. Con la región pausada, un fragmento nuevo no mueve el scroll.
- **Contraste:** el test del borde contra la superficie cubre claro y oscuro.
- **`verificacion.txt`:** coincide con el diff. Cada tarea tiene su rojo y su verde, y la final tiene Vitest, tsc, build y los dos escáneres, todos con exit 0. Los 3 MEDIO de `red-team-fuzzer` son el `withoutMiddleware('throttle:consola')`, que es intencional (r6), y dos textos de planes.
- **Seguridad:** no hay nada nuevo. La transcripción se sigue pintando como texto (está el test del `<script>`).

Quedan dos problemas:

1. **`resources/js/consola/components/sala/Tablero.tsx:77` y `:84`: el desborde del punto 5 no se reprodujo y el "arreglo" no cambia nada a 1440 px.**
   - **Qué está mal:**
     - Antes, la sección tenía `min-h-0` en todos los anchos. Ahora tiene `xl:min-h-0`. A 1440 px estamos en `xl`, así que el comportamiento es el mismo.
     - El `min-h-0` agregado al `ul` tampoco hace nada: un `ul` con `overflow-y-auto` ya tiene un tamaño mínimo automático de 0.
     - La "causa más probable" de `reporte.md` es, por eso, incorrecta. El plan exigía reproducir el desborde y corregirlo en su causa, no suponerlo.
     - `reporte.md` dice que falta infraestructura, pero ya existe `php artisan telefonia:demo-transcripcion` (`app/Console/Commands/DemoTranscripcionDeLlamada.php`, commit 72e49ab de F5b). Ese comando crea una llamada contestada con fragmentos en local o testing. No hace falta inventar fixtures.
   - **Corrección esperada:**
     - Levantar el stack y correr `telefonia:demo-transcripcion`.
     - Reproducir el desborde a 1440×900 y anotar en `reporte.md` la causa real medida: qué elemento se pasa y por qué.
     - Corregirla en su origen, sin poner `overflow-hidden` encima.
     - Escribir el E2E del plan en `e2e/tests/consola-sala-*.spec.ts`. Debe usar ese comando vía `enLaAplicacion()` y comprobar dos cosas:
       - `document.documentElement.scrollWidth <= innerWidth`;
       - el `getBoundingClientRect().bottom` de la tarjeta `[data-llamada]` no supera el `bottom` de su `ul` con scroll.
     - Registrar ese E2E con `verificar.sh … 1` (primero `--rojo` sin el arreglo, luego verde).

2. **`resources/js/consola/components/sala/Tablero.test.tsx:198-209`: el test se llama «…y vuelve a lg:flex-1 sin ellos», pero no lo comprueba.**
   - **Qué está mal:** hace `rerender(<Tablero llamadas={[]} />)` y solo aserta que la columna desaparece. Nunca verifica que una columna visible sin transcripción vuelva a `lg:flex-1`, que es la decisión (1) de César.
   - **Corrección esperada:**
     - Despachar `llamada1511/aviso` de una segunda llamada `l2` sin fragmentos.
     - Hacer `rerender(<Tablero llamadas={[l2]} />)`.
     - Asertar que `columna1511()` tiene `lg:flex-1` y no tiene `lg:flex-[2]`.
     - Conservar aparte, si se quiere, la aserción de que la columna desaparece con `[]`.

VEREDICTO: CAMBIOS
