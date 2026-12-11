# Bloqueo — Tarea 5, una aserción del test de aceptación

Test: `app/tests/unit/dialogoAgregarPuestoExtra.test.js`, caso «sin permiso para editar la feria los precios van
de solo lectura; con permiso, no», línea 43:

```js
for (const input of inputs(sinPermiso)) expect(input).toMatch(/\sreadonly=""/);
```

Motivo exacto: con `react`/`react-dom` 19.3.1 (`app/package.json`), `renderToStaticMarkup` serializa la prop
`readOnly` en camelCase:

```
$ node -e '…renderToStaticMarkup(React.createElement("input",{readOnly:true,value:"1",onChange(){}}))'
<input readOnly="" value="1"/>
```

La regex distingue mayúsculas, así que no calza con un `<input readOnly>` correcto. Solo pasa si el componente
manda la prop en minúscula (`readonly: ""`), que React rechaza:

```
Invalid DOM property `readonly`. Did you mean `readOnly`?
<input readonly="" value="1"/>
```

El componente usa `readOnly={!puedeEditarPrecio}` (lo correcto). Resultado: 47/48 en verde y falla solo esa
aserción (registrada en `verificacion.txt`, tarea 5). El resto de la Tarea 5 está implementado.

Para destrabarlo hay dos salidas, y la decide el arquitecto:
1. Corregir la aserción en el plan a `/\sreadonly=""/i` (o `/\sreadOnly=""/`). Es lo que recomiendo: la otra
   aserción del mismo caso (`not.toMatch(/readonly/)`) ya pasa, y en el diálogo montado
   (`agregarPuestoExtraPanel`) el input sí es de solo lectura según `readOnly`.
2. Aceptar la prop inválida en minúscula: deja un error de React en la consola cada vez que se abre el
   diálogo sin `editar_matriz`.

No toqué la aserción (el plan exige copiar los tests tal cual).

# Bloqueo 2 — Tarea 5, test preexistente que exige la rama que el plan quita

`app/tests/unit/gestionPuestosTicketVendedor.test.js:27-29` (preexistente, `c7bc73fe`/`c4d82985`, no está en el
plan):

```js
it("agregar un puesto no cambia (crear no exige ticket)", () => {
  expect(cuerpo("handleAgregarPuesto")).toContain('if (rol === "admin") {');
});
```

El plan (Tarea 5) manda quitar de `handleAgregarPuesto` la rama `rol === "admin"` con código de autorización,
muerta desde #152, y `agregarPuestoSoloServidor.test.js` lo exige. Las dos cosas no pueden cumplirse a la vez: con
el código del plan este test falla (`expected 'const handleAgregarPuesto = async () …' to contain 'if (rol ===
"admin") {'`), y la suite unitaria completa de la Tarea 5 queda en rojo por él.

Cambio propuesto para el plan (como el de `s1PorFeria.rules.test.js:138` en la Tarea 4): en esas líneas,
título «agregar un puesto no pide código: solo Superadmin agrega (#152) y lo crea la función» y
`expect(cuerpo("handleAgregarPuesto")).not.toMatch(/if \(rol ===/);`. No lo apliqué: el plan no lista ese archivo.

# Bloqueo 3 — Tarea 6 contra `uiSoloSuperadmin.test.js:166` (test que el plan corre en la Tarea 5)

`app/tests/unit/uiSoloSuperadmin.test.js:165-166` (preexistente, de #152):

```js
it("GestionPuestos no usa editar_feria y solo muestra agregar o quitar puestos con su permiso", () => {
  expect(puestos).not.toContain("editar_feria");
```

La Tarea 6 manda, en `GestionPuestos.jsx`, pintar `AvisoPreciosFaltantes` «solo si `puede(perfil, "editar_feria")`»
y suscribirse a `avisos_admin` «con `puede(perfil, "editar_feria")`». Con el código del plan ese test falla. El
permiso es el correcto para los avisos (coincide con `gestionaAvisos()` de las reglas: `devs` o admin con
`gestion_ferias` de la feria), así que lo dejé como dice el plan. No lo disfracé (por ejemplo con una constante
para que el texto `editar_feria` no aparezca): eso esquivaría el test sin cumplir su intención.

Decisión del arquitecto: (a) ajustar ese test para que admita `editar_feria` solo en los avisos (p. ej. que el
literal aparezca únicamente en `const gestionaFeria = puede(perfil, "editar_feria");`), o (b) elegir otro
permiso para los avisos y cambiar el plan.

# Bloqueo 4 — Tarea 6 contra `preciosSinRespaldo.test.js:176-183` (test de fuente preexistente, S26 `0c268ef9`)

```js
const f = fuente("components/GestionFerias.jsx");
it("hay un aviso con la función de la librería, en la tarjeta y en el formulario", () => {
  expect(f).toMatch(/tramosSinPrecio\(/);
  expect(f).toMatch(/describirTramo\(/);
  …
  expect(f).toContain("No se podrán vender hasta cargar su precio.");
  expect(f).toMatch(/const AvisoPreciosFaltantes[\s\S]{0,900}role="status"/);
```

La Tarea 6 manda extraer `AvisoPreciosFaltantes` de `GestionFerias.jsx` a `AvisoPreciosFaltantes.jsx` (el test
nuevo `avisoPreciosFaltantesExtras` lo importa de ahí). Con el componente fuera, `GestionFerias.jsx` ya no contiene
`tramosSinPrecio(`, `describirTramo(`, el texto final ni `const AvisoPreciosFaltantes`, y este test falla. Los dos
usos (`<AvisoPreciosFaltantes feria={feria}` y `feria={formData}`) siguen en `GestionFerias.jsx`.

Cambio propuesto para el plan: que el test lea la definición en `components/AvisoPreciosFaltantes.jsx` (las cuatro
aserciones de `tramosSinPrecio(`, `describirTramo(`, el texto y `const AvisoPreciosFaltantes…role="status"`) y
mantenga en `GestionFerias.jsx` las dos de uso. No lo apliqué: el plan no lista ese archivo.

## Estado al cerrar esta corrida
Suite unitaria completa tras la Tarea 6: 4 fallos, exactamente los de los bloqueos 1-4
(`dialogoAgregarPuestoExtra`, `gestionPuestosTicketVendedor`, `uiSoloSuperadmin`, `preciosSinRespaldo`);
6112 verdes.
