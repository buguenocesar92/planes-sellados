1. `GestionPuestos.jsx:438-451` y `app/src/lib/precioPuesto.js:32-49`: una regla `precio: null` termina convertida en `0`, por lo que estacionamientos para público general se muestran como `$0` y pueden guardarse como venta gratuita. Debe conservarse `{aplica:false, precio:null, regla}` hasta la UI y el guardado; mostrar `No aplica` y bloquear la venta.

2. `seed/lib/espejosPublicos.mjs:24-32`: cambia comportamiento público fuera del alcance, marcando activas ferias legacy sin `activa`. Debe eliminarse este cambio del diff o separarse en otra tarea aprobada.

3. `app/tests/unit/gestionPuestosRender.test.js:98-101`: la prueba sólo cuenta texto fuente; no demuestra que el selector funcione en una feria sin rubros ni que cambie el precio. Debe renderizar el flujo con `tiposProcedencia`, comprobar los botones y verificar los precios resultantes.

4. `diff.patch` y `log.txt` no reflejan los cambios actuales en `GestionPuestos.jsx:195-213` ni `gestionPuestosRender.test.js:98-101`; además, `verificacion.txt:275-421` no prueba la integración del pago en línea exigida por `plan.md:186-190`. Debe regenerarse el artefacto desde `3bc38d19…` y añadir una prueba explícita del pago online en el capítulo demo.

No observé secretos, SSRF ni IDOR nuevos en los cambios revisados.

VEREDICTO: CAMBIOS
1. `GestionPuestos.jsx:438-451` y `app/src/lib/precioPuesto.js:32-49`: una regla `precio: null` termina convertida en `0`, por lo que estacionamientos para público general se muestran como `$0` y pueden guardarse como venta gratuita. Debe conservarse `{aplica:false, precio:null, regla}` hasta la UI y el guardado; mostrar `No aplica` y bloquear la venta.

2. `seed/lib/espejosPublicos.mjs:24-32`: cambia comportamiento público fuera del alcance, marcando activas ferias legacy sin `activa`. Debe eliminarse este cambio del diff o separarse en otra tarea aprobada.

3. `app/tests/unit/gestionPuestosRender.test.js:98-101`: la prueba sólo cuenta texto fuente; no demuestra que el selector funcione en una feria sin rubros ni que cambie el precio. Debe renderizar el flujo con `tiposProcedencia`, comprobar los botones y verificar los precios resultantes.

4. `diff.patch` y `log.txt` no reflejan los cambios actuales en `GestionPuestos.jsx:195-213` ni `gestionPuestosRender.test.js:98-101`; además, `verificacion.txt:275-421` no prueba la integración del pago en línea exigida por `plan.md:186-190`. Debe regenerarse el artefacto desde `3bc38d19…` y añadir una prueba explícita del pago online en el capítulo demo.

No observé secretos, SSRF ni IDOR nuevos en los cambios revisados.

VEREDICTO: CAMBIOS
