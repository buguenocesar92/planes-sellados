La verificación reportada coincide con el plan y no detecté secretos, SSRF ni un IDOR nuevo. Sí hay cambios necesarios:

1. `portal/src/components/pasos/PasoClarificar.tsx:57-64,168`: al editar una respuesta existente, nunca se elimina el ID de `editando`; después de guardar sigue mostrando el formulario en vez de la respuesta y «Cambiar». Hacer `alResponder` asíncrono, esperar la actualización exitosa y quitar ese ID. Agregar un test de cambiar y guardar.

2. `portal/src/lib/api.ts:160-163` y `portal/src/components/MisRequerimientos.tsx:55-66`: `listar()` descarta `links/meta`, aunque la API usa `paginate(20)` (`RequerimientosController.php:33`); usuarios con más de 20 requerimientos no pueden verlos. Conservar la metadata e implementar paginación o cargar todas las páginas. Probar explícitamente una segunda página.

3. `portal/src/components/pasos/PasoClarificar.tsx:93-149` y `PasoAprobar.tsx:160-180`: los errores de validación no están asociados mediante `aria-invalid`/`aria-describedby` al radio group, textarea ni checkbox. Vincular cada control con su mensaje y agregar tests de validación accesible.

4. `portal/src/components/pasos/PasoDescribir.tsx:127-137`: falta el atributo `pattern` exigido para `sistema` (`^[a-z0-9][a-z0-9-]{0,62}$`). Añadir `pattern={SISTEMA_RE.source}` y un test que verifique la restricción.

5. `portal/src/components/MisRequerimientos.tsx:126`, `Seguimiento.tsx:257` y `PasoFinal.tsx:45`: se construyen URLs con `codigo` recibido sin validarlo ni codificarlo. Centralizar una función que exija `CODIGO_RE` y use `encodeURIComponent`; si no es válido, no generar enlace. Añadir tests con códigos manipulados.

6. `portal/src/styles/portal.css:113-116`: Tailwind puede quitar el subrayado de los enlaces de contenido; los enlaces de código y PR no tienen una distinción que no dependa solo del color. Añadir una regla de subrayado para `#contenido-principal a` y cubrirla con la prueba de accesibilidad correspondiente.

VEREDICTO: CAMBIOS
La verificación reportada coincide con el plan y no detecté secretos, SSRF ni un IDOR nuevo. Sí hay cambios necesarios:

1. `portal/src/components/pasos/PasoClarificar.tsx:57-64,168`: al editar una respuesta existente, nunca se elimina el ID de `editando`; después de guardar sigue mostrando el formulario en vez de la respuesta y «Cambiar». Hacer `alResponder` asíncrono, esperar la actualización exitosa y quitar ese ID. Agregar un test de cambiar y guardar.

2. `portal/src/lib/api.ts:160-163` y `portal/src/components/MisRequerimientos.tsx:55-66`: `listar()` descarta `links/meta`, aunque la API usa `paginate(20)` (`RequerimientosController.php:33`); usuarios con más de 20 requerimientos no pueden verlos. Conservar la metadata e implementar paginación o cargar todas las páginas. Probar explícitamente una segunda página.

3. `portal/src/components/pasos/PasoClarificar.tsx:93-149` y `PasoAprobar.tsx:160-180`: los errores de validación no están asociados mediante `aria-invalid`/`aria-describedby` al radio group, textarea ni checkbox. Vincular cada control con su mensaje y agregar tests de validación accesible.

4. `portal/src/components/pasos/PasoDescribir.tsx:127-137`: falta el atributo `pattern` exigido para `sistema` (`^[a-z0-9][a-z0-9-]{0,62}$`). Añadir `pattern={SISTEMA_RE.source}` y un test que verifique la restricción.

5. `portal/src/components/MisRequerimientos.tsx:126`, `Seguimiento.tsx:257` y `PasoFinal.tsx:45`: se construyen URLs con `codigo` recibido sin validarlo ni codificarlo. Centralizar una función que exija `CODIGO_RE` y use `encodeURIComponent`; si no es válido, no generar enlace. Añadir tests con códigos manipulados.

6. `portal/src/styles/portal.css:113-116`: Tailwind puede quitar el subrayado de los enlaces de contenido; los enlaces de código y PR no tienen una distinción que no dependa solo del color. Añadir una regla de subrayado para `#contenido-principal a` y cubrirla con la prueba de accesibilidad correspondiente.

VEREDICTO: CAMBIOS
