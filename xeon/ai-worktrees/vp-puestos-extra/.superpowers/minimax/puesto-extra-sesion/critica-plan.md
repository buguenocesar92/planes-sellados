Ya revisé el plan contra `agregarPuestoExtra.js`, `sesion.js`, la guardia unitaria, `sesionRevocadaAdmin.test.js`, `entorno.js` y `package.json`. Esta es la crítica.

## Objeciones

1. **La premisa sobre una ficha inexistente es falsa** (plan:63-64). `sesionVigente(null, token)` usa `valorO0`, que devuelve 0 para `sesion_valida_desde` (`src/sesion.js:15-16`). `peticion()` no pone `auth_time` en el token (`tests/integracion/entorno.js:86`), así que también vale 0. Como 0 <= 0, la sesión queda vigente y una ficha ausente sigue cayendo en `sin_permiso` por `autorizar`.
   **Corrección:** reemplazar el párrafo por: «con la ficha inexistente o sin `sesion_valida_desde`, y con un token sin `auth_time`, `sesionVigente` da `true`. Los tests de `adminAgregarPuestoExtra.test.js` no cambian de resultado». Hay que quitar la instrucción de crear `bloqueo.md` y detenerse, porque la condición que la dispara no ocurre.

2. **`sol()` no se puede reutilizar** (plan:48). Es una función local que consume un contador del módulo (`adminAgregarPuestoExtra.test.js:11-13`) y no se exporta. Si se copia, un implementador literal podría importarla.
   **Corrección:** escribir el literal exacto en `CASOS`. Ver el punto 3.

3. **Con el sector Tranque, los casos "positivos" no prueban nada, y sembrarlo rompe el aislamiento** (plan:49-50). `FERIA_BASE.precios` solo trae reglas de Molino (`entorno.js:35-39`). Con Tranque, toda llamada con sesión vigente termina en `sin_precio_base`. Los `it` de `sesionRevocadaAdmin.test.js:87-99` solo comprueban que el rechazo no sea `no_autorizado`, así que pasarían igual. Por eso el plan también se equivoca al decir que esos tests «esperan que la llamada pase» (plan:52-53). Además, sembrar precios en el `beforeEach` común (`sembrarConMapa`, :67) cambia la feria de los 12 casos restantes.
   **Corrección:** usar el sector Molino, que no requiere ninguna siembra. Sus 20 puestos más la regla `21..final = 7000` dejan el número 21 cubierto, y la callable responde `estado: "creado"` con `reglaCreada: false`. El caso queda así: `["adminAgregarPuestoExtra", crearAdminAgregarPuestoExtra(deps), { feriaId: FERIA, sector: "Sector Molino", motivo: "Puesto adicional pedido en terreno", idempotencyKey: "clave-extra-sesion-000001" }]`. No hay que tocar `sembrarConMapa` ni el `beforeEach`.

4. **Falta una aserción de éxito real.** Sin ella, nada demuestra que la guarda no rechace una sesión vigente por otro motivo.
   **Corrección:** en `sesionRevocadaAdmin.test.js:105-112`, agregar `expect(await porNombre.adminAgregarPuestoExtra()).toMatchObject({ estado: "creado", puestoId: "molino_21", reglaCreada: false });`. Esto agrega una aserción sin quitar ninguna, y actualiza el título del `it` para que nombre el puesto extra.

5. **La instantánea no mira las colecciones que escribe esta callable.** `instantanea()` (:68-71) no cuenta `ferias/f1/puestos_extra` ni `ferias/f1/avisos_admin`. Hoy una escritura indebida se notaría solo de forma indirecta, por `historial` y `operaciones_admin`.
   **Corrección:** agregar `await contar(\`ferias/${FERIA}/puestos_extra\`), await contar(\`ferias/${FERIA}/avisos_admin\`)` al arreglo de `instantanea`. Solo se suma, no se debilita nada.

6. **El rojo no demuestra el test nuevo** (plan:69-70). El plan mismo reconoce (:19-20) que `sesionGuardia.test.js` ya falla sobre 703225cb. Si se corre `--rojo` antes de editar el test, el rojo no se debe a la aserción nueva.
   **Corrección:** fijar el orden: (a) agregar la entrada a `COMPROBACIONES`; (b) correr `--rojo` y confirmar que lo que falla es `puestos/agregarPuestoExtra.js llama a exigirSesionVigente` (falta el import o hay 0 llamadas), no la prueba de la lista; (c) cambiar `src/`; (d) correr el verde.

7. **El paso de lint es ambiguo** (plan:78). `app/functions/package.json:9-15` no tiene script `lint`.
   **Corrección:** borrar la línea o escribir «no hay lint en functions; no registrar nada».

8. **La instrucción sobre `request` sobra y abre la puerta a un desvío** (plan:61-62). `request` está en el ámbito: es el parámetro de `adminAgregarPuestoExtra(request)` (`agregarPuestoExtra.js:151`). Además, la guardia exige el literal `exigirSesionVigente(\w+, request, …);` (`sesionGuardia.test.js:50`), así que otro nombre la rompería.
   **Corrección:** «la línea exacta es `exigirSesionVigente(perfil, request, ErrorPuestoExtra);`, insertada entre `agregarPuestoExtra.js:168` y `:169` (antes de leer `feria`) o entre `:170` y `:171`; ninguna otra forma».

9. **El criterio de CI no lo puede cumplir el constructor** (plan:89-91). El plan prohíbe el push (:31), y el log de vitest normal no lista cada caso de `describe.each` por nombre si todo pasa.
   **Corrección:** dejar explícito que el push lo hace el arquitecto después de `revisar`. Para la evidencia, exigir en el CI el reporter verbose (`--reporter=verbose`) o comprobar el conteo de tests del archivo `sesionRevocadaAdmin.test.js`: tres más por el caso nuevo, más el `it` del punto 4.

10. **El comentario de cabecera queda vago** (plan:51).
    **Corrección:** dar el texto exacto de las líneas 2-3, por ejemplo: «…bloqueo, grilla, eliminar feria, puesto extra y verificarCorreoPropio…».

Comprobé lo siguiente y está bien: `exigirSesionVigente` y su firma existen (`sesion.js:27`); `ErrorPuestoExtra(codigo, mensaje)` también (`agregarPuestoExtra.js:62-68`). `no_autorizado` se traduce a `unauthenticated` (:22), y los detalles traen `{ codigo }` (:145), que es lo que esperan los `it` (:81-83). `node --check` funciona porque el paquete es `"type": "module"`. `dev` tiene `rol: "devs"` (`entorno.js:49`).

CRITICA: OBJECIONES
