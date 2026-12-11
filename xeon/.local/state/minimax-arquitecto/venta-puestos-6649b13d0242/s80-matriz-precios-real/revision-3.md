1. [REPETIDO] `seed/lib/espejosPublicos.mjs:17-34`: cambio fuera de alcance que altera la publicación de ferias legacy. Eliminarlo del diff o moverlo a una tarea aprobada independiente.

2. [REPETIDO] `app/tests/unit/gestionPuestosRender.test.js:98-138`: la prueba renderiza estados iniciales, pero nunca pulsa el selector ni demuestra que el precio cambie por interacción. Debe simular la selección de “Público General” y verificar el nuevo precio y el dato enviado a `onSave`.

3. [REPETIDO] `app/src/components/GestionPuestos.jsx:1449-1523`: la ruta que efectivamente guarda calcula con `precioPuestoConfigurado`, que convierte una regla `precio: null` en `0`; solo el drawer hace la comprobación previa. Debe validar `resultadoPrecioPuesto` antes de `updatePuesto`/`registrarVentasConCupo` y abortar toda escritura si algún puesto no aplica, con una prueba que confirme que no se llama al guardado.

4. [REPETIDO] `diff.patch:1-795` y `verificacion.txt:275-421`: no hay cambios del capítulo demo ni evidencia específica de descuento efectivo, exportación CSV, estadísticas/exportaciones y pago en línea. El test genérico solo acredita matriz, hueco y ubicaciones especiales. Debe incluir esas escenas y pruebas explícitas, incluyendo el pago online.

No observé nuevos secretos, inyección, IDOR ni SSRF en el diff revisado.

VEREDICTO: CAMBIOS
1. [REPETIDO] `seed/lib/espejosPublicos.mjs:17-34`: cambio fuera de alcance que altera la publicación de ferias legacy. Eliminarlo del diff o moverlo a una tarea aprobada independiente.

2. [REPETIDO] `app/tests/unit/gestionPuestosRender.test.js:98-138`: la prueba renderiza estados iniciales, pero nunca pulsa el selector ni demuestra que el precio cambie por interacción. Debe simular la selección de “Público General” y verificar el nuevo precio y el dato enviado a `onSave`.

3. [REPETIDO] `app/src/components/GestionPuestos.jsx:1449-1523`: la ruta que efectivamente guarda calcula con `precioPuestoConfigurado`, que convierte una regla `precio: null` en `0`; solo el drawer hace la comprobación previa. Debe validar `resultadoPrecioPuesto` antes de `updatePuesto`/`registrarVentasConCupo` y abortar toda escritura si algún puesto no aplica, con una prueba que confirme que no se llama al guardado.

4. [REPETIDO] `diff.patch:1-795` y `verificacion.txt:275-421`: no hay cambios del capítulo demo ni evidencia específica de descuento efectivo, exportación CSV, estadísticas/exportaciones y pago en línea. El test genérico solo acredita matriz, hueco y ubicaciones especiales. Debe incluir esas escenas y pruebas explícitas, incluyendo el pago online.

No observé nuevos secretos, inyección, IDOR ni SSRF en el diff revisado.

VEREDICTO: CAMBIOS
