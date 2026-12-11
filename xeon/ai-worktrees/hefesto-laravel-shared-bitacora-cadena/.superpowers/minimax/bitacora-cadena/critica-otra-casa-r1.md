cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T17:59:50-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Carrera al confirmar filas pendientes — `.superpowers/minimax/bitacora-cadena/plan.md:355-363` (también 810-818).** Se conserva y compara el conjunto de `id`, no el contenido de cada fila. Entre la vista y la segunda consulta, una fila podría borrarse y reemplazarse con el mismo `id` y otros datos; el conjunto coincide y el comando encadena una fila que el operador no revisó. **Corrección:** conservar una huella de todos los campos que entran al hash por cada `id`, compararla dentro de la transacción y mantener esa correspondencia hasta la escritura; bloquear las filas o usar actualizaciones condicionales que aborten si cambiaron.

- **[FONDO] La corrida «roja» omite un test exigido — líneas 689-695 y 717-719.** T1.25 añade la prueba de creación y eliminación del trigger en `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php`, pero el comando rojo solo ejecuta tres archivos nuevos. Por tanto, esa prueba no demuestra que falle antes de implementar el cambio, contra la regla del plan. **Corrección:** incluir `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` en el comando rojo y cualquier otro archivo existente al que T1 agregue criterios.

- **[FONDO] La verificación documental no cubre los criterios que afirma — líneas 974-993 y 995-998.** El comando no comprueba, por ejemplo, que `modulo.md` documente los códigos de salida ni que los ejemplos de programación periódica indiquen avisar ante una salida distinta de cero; tampoco verifica varios riesgos requeridos en el CHANGELOG. Se puede omitir esa información y pasar todos los `grep`. **Corrección:** añadir comprobaciones para cada requisito documental obligatorio —incluidos códigos, aviso, riesgos y límites— y definir los literales verificables correspondientes.

CRITICA: OBJECIONES
--- rc=0
