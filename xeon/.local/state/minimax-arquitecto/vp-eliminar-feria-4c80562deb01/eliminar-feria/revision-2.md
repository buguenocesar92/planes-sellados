Revisé el diff contra cada tarea del plan sellado y contrasté `verificacion.txt` con los commits. Todo lo que pide el plan está; el único rojo del log final viene de un test ajeno a esta feature y su re-ejecución está en verde.

**Tarea 1 (`adminEliminarFeria`):**
- `nucleo.js` y `eliminarFeria.js` son idénticos a la implementación de referencia.
- La función revisa en este orden: sesión, App Check y MFA; luego la forma de la solicitud; luego el permiso y el municipio antes de mirar si la feria existe. Después vienen la historia, releída dentro de la transacción, y al final la limpieza.
- Los cambios en `index.js`, `guardiaEmulador.test.js` e `indexFunciones.test.js` coinciden con el plan, incluida la línea de cabecera pedida.
- Verificación: funciones 457/457 e integración 21/21, que es el total del plan (12 casos del `it.each` más 9 tests).

**Tarea 2 (reglas):**
- `allow delete: if false` está en `app/firestore.rules:1303`.
- Los cinco tests preexistentes se ajustaron tal como el plan lo indica.
- El test nuevo de reglas está, con un rojo registrado (3 de 4 fallan antes del cambio). Las reglas pasan 155/155 en los 6 archivos.

**Tarea 3 (panel):**
- El panel usa `ConfirmModal`, llama a `llamarFuncion("adminEliminarFeria", …)` y muestra el rechazo en un aviso `role="alert"` que no se va solo y tiene botón «Cerrar aviso».
- `deleteDoc` ya no está en el componente, y el navegador ya no escribe `feria_eliminada` en la bitácora.
- `gestionFeriasNormas` cuenta ahora 1 `confirm(` en vez de 4.
- Los 9 archivos de tests de la pantalla pasan.

**Tarea 4 (documentación):** están la sección 16 de `deploy-produccion.md` (orden en dos releases, tabla de códigos, reversa), la sección «Eliminar feria» de `PERMISOS-POR-ROL.md` sin tocar la tabla, y el cambio en `personas-por-feria.md`. Sus tests y los `grep` del plan salen con código 0.

**Verificación final:**
- El primer `npm run test:unit` salió con código 1 por dos fallos en `gestionFormulariosFaltantes.test.jsx`. No tienen que ver con esta feature: el test usaba el reloj real y la fecha de cierre de su fixture venció el 27-nov a las 13:00.
- Ese test se arregló en otra rama (commit 4a703f87, solo fija `Date`), que se fusionó aquí. Con el mismo comando, `test:unit` volvió a correr en verde: 6133 tests, es decir los 6130 de antes, los 2 que fallaban y 1 nuevo.
- El build pasa, `copiarCompartido --verificar` no da diferencias, `red-team-fuzzer` da 0 hallazgos altos y 0 medios, el detector de patrones sale con código 0 y `git status` queda limpio.

**Seguridad:**
- No veo IDOR: el municipio se valida con `autorizar(perfil, "eliminar_feria", { feria, feriaId })` y otra vez dentro de la transacción.
- `feriaId` se valida con un patrón estricto, así que no se pueden inyectar rutas.
- Ningún mensaje ni log lleva datos de personas, y el test lo comprueba.
- No hay SSRF ni secretos en el código.

**Lo único fuera de alcance:** `app/tests/unit/gestionFormulariosFaltantes.test.jsx` no está en la lista de archivos del plan. Lo dejo pasar porque solo toca un test y destraba un fallo que ya existía. Al cerrar la rama conviene llevar `bugfix/claude-test-fecha-formularios-20261127` a develop por separado, para que no dependa del merge de esta.

VEREDICTO: APROBADO
