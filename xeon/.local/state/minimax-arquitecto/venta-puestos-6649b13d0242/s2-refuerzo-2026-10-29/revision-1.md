**Revisión, ronda 1: refuerzo S2 (H1, H3, H4, H2 y 1-bis)**

Contrasté el diff, los commits y `verificacion.txt` con el plan. No encontré ítems que bloqueen.

**Cumplimiento por tarea**

- **Tarea 1 y 1-bis (reglas):**
  - Los cambios a–f están aplicados tal como dice el plan.
  - Ya no queda ninguna referencia a `operaConTicket(`.
  - `seguimientoBienFormado` solo valida los subcampos que cambian.
  - El código lleva `feriaId` con forma de id y una feria que quien lo genera opera (`operaFeria`).
  - El ticket exige la misma feria que el código y una lista `puestos` de 1 a 50 elementos.
  - Para validar la forma de cada id, la regla une la lista y le aplica la expresión regular. Agrega además `puestos == join(',').split(',')`, que rechaza elementos que no son texto y ids con coma. Es una mejora correcta sobre el plan.
  - El test nuevo falló antes del cambio de reglas: 14 de 20, incluidos los cinco "(ataque)". El test de 1-bis también falló primero.
  - La suite final da 169/169: los 168 previstos más el test de 1-bis.
  - `inscripciones.rules.test.js` solo cambia en las dos líneas que autorizó 1-bis A.
  - `firestore.rules.test.js` y `tests/helpers/cierre.js` no se tocaron.
- **Tarea 2:** las firmas, el tope de 50 antes de consumir el código y el `feriaId` condicional en el código coinciden con el plan. El rojo muestra los 6 fallos esperados. Un ticket sin puestos sigue siendo `{ codigo, creado[, feriaId] }`.
- **Tarea 3:** el selector de feria está en GestionFerias y se mantiene el literal `const { codigo, segundosRestantes, error } = useCodigoAutorizacion(`.
- **Tarea 4:** hay 5 `catch (error)` con `pedirAutorizacion`. `togglePagado` quedó intacto. El modal de código va dentro del contenedor `z-[60]` y `CodigoDinamicoDisplay` recibe `feriaId={feriaIdActual}`.
- **Tarea 5:** el reintento por H4 solo actúa en la rama de sobrescritura (`esSobrescritura`), no en la venta nueva, así que no cambia el flujo de `registrarVentasConCupo`. Revisé `puestosDeLaAccion` contra todas las acciones que piden código (`sobrescribir`, `eliminar`, `eliminar_puestos_seleccionados`, `eliminar_puesto`). En todas, la acción pendiente lleva objetos de puesto, así que `.id` es válido. `agregar_puesto` no necesita puestos.
- **Tarea 6 y doc 1-bis C:** el residual (los puestos los elige quien consume el código) quedó documentado en un commit `docs:` aparte, `959c3ff`.
- **Tarea 7:**
  - Unitarios: 346/346.
  - Build: termina con código 0.
  - `git status`: solo aparece `?? .worktrees/`, así que `app/tests/audit` ya no existe.
  - Tabla adversarial: B2a, B2b, B2c, B3b y B3c salen DENEGADOS.
  - No se hizo push.
- **Seguridad:** no hay secretos, ni inyección, ni SSRF. Ningún cambio queda fuera del alcance del plan.

**Observaciones que no bloquean**

- **B3c en `s2bypass` no prueba H2.** Su emisión se rechaza por H3, porque el código que siembra esa prueba no lleva feria. Al ataque B3c le aplica en cambio el test dedicado de `strixRefuerzoS2.rules.test.js:796-802`, que sí pasa. Fallan también L1, L2 y L4, que son operaciones legítimas. El motivo es el mismo: esa prueba es anterior a los campos `feriaId` y `puestos`. El plan no fijaba expectativas para ellas.
- **MiniMax creó un `tests/audit/entorno.js` provisional** para poder correr `s2bypass`, que no venía con ese archivo. Después lo borró, y `git status` lo confirma.
- **Los tests del cliente solo verifican el texto del código fuente** (`toContain`), sin ejecutarlo. Es lo que el plan pedía al pie de la letra, pero no prueban el flujo de reintento en ejecución. La prueba manual pendiente que está documentada lo cubre.

VEREDICTO: APROBADO
