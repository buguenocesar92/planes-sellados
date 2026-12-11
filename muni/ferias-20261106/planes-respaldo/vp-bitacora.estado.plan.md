# Plan `vp-bitacora` v5

## Diagnóstico

El worktree está limpio en `4b411e3`. La funcionalidad de bitácora ya está implementada; el defecto pendiente está concentrado en la estructura de tests.

- Catálogo compartido y tipos reservados: `app/src/lib/tiposEvento.js:41-97`, copia en `app/functions/compartido/tiposEvento.js` y verificación en `app/functions/scripts/copiarCompartido.mjs:12-75`.
- Validación, permisos, aislamiento y proyección: `app/functions/src/bitacora/nucleo.js:64-405`.
- IDs seguros antes de construir rutas: `nucleo.js:234-245` y `app/functions/src/bitacora/lectura.js:104-129`.
- Cursor y comprobación de frontera: `lectura.js:56-95`.
- Callables y límites: `app/functions/src/bitacora/consultar.js:16-55`, `exportar.js:18-61`, `index.js:44-57`.
- Cliente y exclusión mutua: `app/src/components/ConsultaBitacora.jsx:45-143`, `:244-318`.
- Exportador legado apagado con la bandera: `app/src/components/Historial.jsx:201-208`, `:479-500`.
- Índices y despliegue condicionado: `app/firestore.indexes.json:84-143`, `.github/workflows/ci-cd.yml:425-438`.
- Las reglas ya rechazan `origen`, `municipioId` y tipos reservados desde el navegador: `app/firestore.rules:1600-1624`.

Defecto actual:

- `app/functions/tests/unit/bitacora.test.js:37-43`, `:121-131` usa tres bloques `it.each`.
- El archivo tiene 22 declaraciones `it(`, pero sus casos parametrizados inflan la ejecución; la revisión reporta 53 tests en esa suite.
- El commit padre `09916cf` contiene la estructura correcta: 25 tests declarados, sin `it.each`, y 73 tests unitarios totales de Functions junto con `nucleo.test.js`.
- La integración real del repo tiene 22 tests: 14 en `bitacora.test.js`, 2 en `http.test.js` y 6 en `registrarVenta.test.js`.

No se deben modificar credenciales, archivos `.env`, llaves, certificados ni archivos sops.

## Patrones de diseño (Refactoring Guru)

**No**. La solución ya separa núcleo puro, lectura Firestore, handlers y cliente callable; introducir Strategy, Facade o Builder no agrega una variabilidad real ni reduce complejidad.

## Cambios al plan

- Se corrige el punto `[REPETIDO]` de `it.each`: la instrucción ahora exige reemplazos literales por bloques `it(...)`, divide explícitamente el test de claves inválidas y verifica ausencia de `it.each`.
- Se corrige el punto `[REPETIDO]` de conteos: el estado real del repo permite 73 unitarios y 22 de integración, no 73/39. Exigir 39 requeriría inventar 17 tests fuera del objetivo.
- Se corrige el punto de la revisión 3 sobre Tarea 4: se conserva el comando exacto del plan y se fija su salida esperada en 1 archivo/4 tests y 2 archivos/16 tests.
- Se conservan las regresiones de IDs con `/` y de paginación exacta.
- No cambian los criterios funcionales de aceptación.

## Tarea 1: conservar el catálogo compartido

Archivos exactos:

- `app/src/lib/tiposEvento.js`
- `app/functions/compartido/tiposEvento.js`
- `app/functions/scripts/copiarCompartido.mjs`
- `app/src/components/Historial.jsx`
- `app/tests/unit/tiposEvento.test.js`
- `app/tests/unit/historialCatalogo.test.js`
- `app/tests/unit/historialPantalla.test.js`
- `app/tests/unit/historialTipos.test.js`
- `app/tests/unit/compartidoFunciones.test.js`

Qué cambiar:

- No cambiar etiquetas, orden, grupos ni exports existentes.
- Mantener `Object.freeze`.
- Los únicos tipos con `escritor: "servidor"` deben ser:

```js
[
  "agenda_modificada",
  "sectores_modificados",
  "usuario_permisos_cambiados",
  "codigo_autorizacion_emitido",
]
```

- Mantener en `copiarCompartido.mjs`:

```js
const ESPECIFICADOR_VALIDO = /^\.\/[A-Za-z0-9_-]+\.js$/;
```

Test TDD completo:

```js
it("los tipos nuevos los escribe solo el servidor y la regla no los acepta", () => {
  const reservados = [
    "agenda_modificada",
    "sectores_modificados",
    "usuario_permisos_cambiados",
    "codigo_autorizacion_emitido",
  ];

  for (const tipo of reservados) {
    expect(TIPOS_EVENTO[tipo].escritor).toBe("servidor");
    expect(tiposEscritosPorCliente()).not.toContain(tipo);
  }
});
```

Verificación exacta:

```bash
cd app
npx vitest run \
  tests/unit/tiposEvento.test.js \
  tests/unit/historialCatalogo.test.js \
  tests/unit/historialPantalla.test.js \
  tests/unit/historialTipos.test.js \
  tests/unit/compartidoFunciones.test.js
npm --prefix functions run verificar-compartido
```

Salida esperada:

```text
Test Files 5 passed (5)
Tests 44 passed (44)
functions/compartido coincide con src/lib.
```

Criterios de aceptación:

- La copia compartida coincide byte a byte.
- Los cuatro tipos reservados no aparecen en `tiposEscritosPorCliente()`.
- No cambia `app/firestore.rules`.
- No se agregan tipos nuevos.

## Tarea 2: corregir la estructura TDD del núcleo

Archivos exactos:

- `app/functions/src/bitacora/nucleo.js`
- `app/functions/tests/unit/bitacora.test.js`

Qué cambiar, paso a paso:

1. No modificar `nucleo.js` si conserva estos contratos:

```js
const RE_FERIA_ID = /^[A-Za-z0-9_-]{1,128}$/;
const RE_UID = /^[A-Za-z0-9]{1,128}$/;
const RE_CURSOR = /^[A-Za-z0-9_-]{1,128}$/;
const RE_FECHA = /^\d{4}-\d{2}-\d{2}$/;
```

```js
export function errorFiltro(campo) {
  const nombre = typeof campo === "string" ? campo : "";
  return new ErrorBitacora(
    "validacion",
    `Revisa los filtros de la bitácora: ${nombre || "consulta"} no es válido.`,
  );
}
```

```js
tipo: typeof d.tipo === "string" ? d.tipo : null,
usuarioNombre: textoExportacion(d.usuarioNombre, 120),
usuarioEmail: textoExportacion(d.usuarioEmail, 120),
```

2. En `bitacora.test.js`, reemplazar completamente las líneas `37-43` por un único test sin parametrización:

```js
it("rechaza con validacion las consultas inválidas", () => {
  const casos = [
    { x: 1 }, { tipo: "tipo_inventado" }, { tipo: "constructor" }, { grupo: "nada" }, { grupo: "toString" },
    { tipo: "venta_registrada", grupo: "ventas" }, { feriaId: "a/b" }, { usuarioUid: "a b" }, { cursor: "../x" },
    { tamano: 0 }, { tamano: 101 }, { tamano: 2.5 }, { tamano: "5" }, { desde: "2026-13-01" }, { desde: "2026-02-30" },
    { hasta: "06-11-2026" }, { desde: "2026-11-07", hasta: "2026-11-06" }, { conOpciones: "si" }, [], "texto",
  ];
  const codigos = casos.map((data) => codigo(() => B.validarConsulta(data)));
  expect(codigos).toEqual(casos.map(() => "validacion"));
});
```

3. Sustituir el test actual de claves inválidas por estos dos tests separados:

```js
it("nombra la clave completa, incluso larga y con caracteres especiales", () => {
  const clave = `clave-${"x".repeat(80)}.y/[]ñ`;

  expect(() => B.validarConsulta({ [clave]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${clave} no es válido.`,
  );
});

it("el mensaje nombra la clave recibida tal cual, aunque no sea un filtro conocido", () => {
  expect(() => B.validarConsulta({ "x.y": 1 })).toThrow(
    "Revisa los filtros de la bitácora: x.y no es válido.",
  );
  expect(() => B.validarConsulta({ "clave con espacios": 1 })).toThrow(
    "Revisa los filtros de la bitácora: clave con espacios no es válido.",
  );
  const larga = "k".repeat(120);
  expect(() => B.validarConsulta({ [larga]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${larga} no es válido.`,
  );
  const especial = "clave<>&\"'ñ";
  expect(() => B.validarConsulta({ [especial]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${especial} no es válido.`,
  );
});
```

4. Sustituir las líneas `121-131` por dos tests normales:

```js
it("cada rol que puede leer ve lo que le toca", () => {
  const casos = [
    [{ rol: "devs", activo: true }, { rol: "devs", esDevs: true, municipio: "", puedeExportar: true }],
    [{ rol: "alcalde" }, { rol: "alcalde", esDevs: false, municipio: "", puedeExportar: false }],
    [{ rol: "admin", permisos: ["historial"], municipioId: "graneros" }, { rol: "admin", esDevs: false, municipio: "graneros", puedeExportar: true }],
    [{ rol: "admin", permisos: ["ventas", "historial"], tenantId: "rancagua" }, { rol: "admin", esDevs: false, municipio: "rancagua", puedeExportar: true }],
  ];
  expect(casos.map(([perfil]) => B.verificarLector(perfil))).toEqual(
    casos.map(([, esperado]) => esperado),
  );
});

it("nadie más puede leer la bitácora", () => {
  const casos = [
    null, { rol: "vendedor", permisos: ["historial"] }, { rol: "admin", permisos: [] }, { rol: "admin" },
    { rol: "admin", permisos: "historial" }, { rol: "devs", activo: false }, { rol: "otro" },
  ];
  const codigos = casos.map((perfil) => codigo(() => B.verificarLector(perfil)));
  expect(codigos).toEqual(casos.map(() => "sin_permiso"));
});
```

5. No usar `it.each` ni `test.each` en ningún punto del archivo.
6. El conteo textual debe quedar exactamente en 25 declaraciones `it(`.

Test TDD adicional completo:

```js
it("lo ausente en la exportación es null", () => {
  expect(B.proyectarParaExportar("h9", { detalles: { feriaId: "f1" } })).toEqual({
    id: "h9",
    tipo: null,
    usuarioNombre: null,
    usuarioEmail: null,
    timestamp: null,
    detalles: {
      feriaId: "f1",
      feriaNombre: null,
      sector: null,
      puestoNumero: null,
      montoVenta: null,
      filas: null,
      fecha: null,
      archivo: null,
    },
  });
});
```

Verificación exacta:

```bash
cd app/functions
test "$(rg -c '^[[:space:]]*it\\(' tests/unit/bitacora.test.js)" = 25
! rg -n 'it\\.each|test\\.each' tests/unit/bitacora.test.js
npx vitest run tests/unit/bitacora.test.js
```

Salida esperada:

```text
Test Files 1 passed (1)
Tests 25 passed (25)
```

Criterios de aceptación:

- `bitacora.test.js` contiene exactamente 25 declaraciones `it(`.
- No contiene `it.each` ni `test.each`.
- Se conservan todos los casos inválidos y todas las aserciones.
- Las claves inválidas se muestran completas.
- Los campos ausentes de exportación son `null`.

## Tarea 3: preservar aislamiento, paginación y auditoría

Archivos exactos:

- `app/functions/src/bitacora/nucleo.js`
- `app/functions/src/bitacora/lectura.js`
- `app/functions/src/bitacora/consultar.js`
- `app/functions/src/bitacora/exportar.js`
- `app/functions/src/index.js`
- `app/functions/src/venta/nucleo.js`
- `app/functions/tests/unit/bitacora.test.js`
- `app/functions/tests/integracion/bitacora.test.js`
- `app/functions/tests/integracion/registrarVenta.test.js`

Qué cambiar o conservar:

- Mantener:

```js
orderBy("timestamp", "desc")
MAX_ESCANEO_PAGINA = 1000
MAX_EXPORTACION = 5000
MAX_ESCANEO_EXPORTACION = 20000
origen: "funcion"
```

- `recorrerBitacora()` debe devolver exactamente:

```js
{
  docs,
  siguienteCursor,
  escaneados,
  parcial,
}
```

- Los IDs persistidos nunca se interpolan directamente. Antes de `db.doc(...)` usar:

```js
const feriaId = idFeriasSeguro(datos?.detalles?.feriaId);
const uid = idUsuariosSeguro(datos?.usuarioUid);
```

- Las funciones deben conservar:

```js
export function idFeriasSeguro(valor) {
  return typeof valor === "string" && RE_FERIA_ID.test(valor) ? valor : null;
}

export function idUsuariosSeguro(valor) {
  return typeof valor === "string" && RE_UID.test(valor) ? valor : null;
}
```

- Al llenar una página, comprobar si existe otro documento:

```js
if (!sinMas && documentos.length >= max && ultimo) {
  const siguiente = await consulta.startAfter(ultimo).limit(1).get();
  if (siguiente.empty) sinMas = true;
}
```

Test TDD completo para IDs inválidos:

```js
it("un id de feria o de usuario que no es una ruta válida no rompe la consulta", async () => {
  await sembrarTodo();
  await db.collection("historial").doc("h99").set({
    tipo: "venta_registrada",
    descripcion: "Evento con id inválido",
    usuarioEmail: "x@prueba.invalid",
    usuarioNombre: "Op",
    usuarioUid: "uR/mal",
    timestamp: new Date(T0 - 90 * 60000),
    detalles: { feriaId: "fG/mal" },
  });

  const paraDevs = await pedir("dev", {});
  expect(ids(paraDevs)).toContain("h99");

  const paraAdmin = await pedir("adminG", {});
  expect(ids(paraAdmin)).not.toContain("h99");
});
```

Test TDD completo para el límite:

```js
it("con exactamente el tope de registros no inventa una página siguiente", async () => {
  await limpiarFirestore();
  const lote = {};
  for (let i = 1; i <= 100; i += 1) {
    lote[`historial/h${String(i).padStart(3, "0")}`] = h(i);
  }
  await sembrar(lote);

  const justo = await recorrerBitacora({
    db,
    plan,
    cursor: null,
    lector: { esDevs: true, municipio: "" },
    maxItems: 100,
    maxEscaneo: 1000,
  });

  expect(justo.docs).toHaveLength(100);
  expect(justo.siguienteCursor).toBeNull();
  expect(justo.parcial).toBe(false);

  const conMas = await recorrerBitacora({
    db,
    plan,
    cursor: null,
    lector: { esDevs: true, municipio: "" },
    maxItems: 99,
    maxEscaneo: 1000,
  });

  expect(conMas.docs).toHaveLength(99);
  expect(conMas.siguienteCursor).not.toBeNull();
});
```

Verificación exacta:

```bash
bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh
```

Salida esperada:

```text
Test Files 2 passed (2)
Tests 73 passed (73)
Test Files 3 passed (3)
Tests 22 passed (22)
```

Criterios de aceptación:

- `devs` ve todo.
- `alcalde` puede leer, pero no exportar.
- `admin` requiere el permiso `historial`.
- El cursor identifica el último documento revisado.
- Una página exactamente llena sin documento posterior devuelve `siguienteCursor: null`.
- IDs con `/` no rompen la consulta ni generan rutas inválidas.
- La exportación audita antes de responder.
- No se exponen PII en respuesta ni logs.
- Se conservan región, App Check, MFA, límites y timeouts actuales.

## Tarea 4: preservar reglas, índices, pipeline y documentación

Archivos exactos:

- `.github/workflows/ci-cd.yml`
- `app/firestore.indexes.json`
- `app/firestore.rules`
- `docs/bitacora.md`
- `app/tests/reglas/historial.rules.test.js`
- `app/tests/reglas/historialOrigen.rules.test.js`
- `app/tests/unit/bitacoraDespliegue.test.js`

Qué cambiar o conservar:

- No modificar `app/firestore.rules`.
- Mantener exactamente:

```yaml
if: vars.DEPLOY_INDEXES == 'true'
```

```bash
npx --yes firebase-tools@15.34.0 deploy --only firestore:indexes \
  --project "$FIREBASE_PROJECT_ID" \
  --non-interactive
```

- No agregar `--force`, `continue-on-error` ni `|| true`.
- Mantener los siete índices compuestos de `historial`.
- Mantener `PUBLIC_FUNCIONES_ACTIVAS` en `false` durante pull requests.

Test TDD completo:

```js
it("el navegador no puede escribir origen ni tipos reservados", async () => {
  await e.limpiar();

  await assertFails(escribir({ origen: "funcion" }));
  await assertFails(escribir({ origen: "cliente" }));

  for (const tipo of SOLO_SERVIDOR) {
    await assertFails(escribir({ tipo }));
  }

  await assertFails(escribir({ municipioId: "graneros" }));
});
```

Verificación exacta:

```bash
cd app
npx vitest run tests/unit/bitacoraDespliegue.test.js
bash /tmp/claude-1000/vp-bitacora/emu-exec.sh firestore \
  "vitest run tests/reglas/historial.rules.test.js tests/reglas/historialOrigen.rules.test.js --no-file-parallelism"
```

Salida esperada:

```text
Test Files 1 passed (1)
Tests 4 passed (4)
Test Files 2 passed (2)
Tests 16 passed (16)
```

Criterios de aceptación:

- Las reglas rechazan `origen`, `municipioId` y los cuatro tipos reservados desde el navegador.
- Los siete índices permanecen declarados.
- El pipeline solo publica índices con `DEPLOY_INDEXES=true`.
- `app/firebase.test.json` y `app/firestore.rules` no cambian.

## Tarea 5: preservar el cliente callable y la exclusión mutua

Archivos exactos:

- `app/src/lib/funcionesCliente.js`
- `app/src/lib/bitacoraConsulta.js`
- `app/src/components/ConsultaBitacora.jsx`
- `app/src/components/Historial.jsx`
- `app/tests/unit/funcionesCliente.test.js`
- `app/tests/unit/consultaBitacora.test.js`
- `app/tests/unit/historialPantalla.test.js`

Qué cambiar o conservar:

```js
export async function llamarFuncion(nombre, datos, { timeout = 30000 } = {})
```

```js
const ocupada = cargando || exportando;
```

```js
if (ocupada) return;
if (!cursor || ocupada) return;
```

```jsx
disabled={ocupada}
disabled={!habilitada || ocupada}
```

- La consulta usa timeout `30000`.
- La exportación usa timeout `120000`.
- Con `PUBLIC_FUNCIONES_ACTIVAS=false`, no se llama al servidor.
- Con la bandera activa, `Historial.jsx` no debe mostrar el exportador legado.

Test TDD completo:

```js
it("una llamada a la vez: con una consulta pendiente no se busca ni se exporta", async () => {
  let resolver;
  const pendiente = new Promise((r) => { resolver = r; });
  const llamar = vi.fn(() => pendiente);

  render(h(ConsultaBitacora, {
    habilitada: true,
    puedeExportar: true,
    llamar,
    descargar: vi.fn(),
  }));

  await waitFor(() => expect(llamar).toHaveBeenCalledTimes(1));
  expect(screen.getByRole("button", { name: "Buscar" }).disabled).toBe(true);
  expect(screen.getByRole("button", { name: "Limpiar filtros" }).disabled).toBe(true);
  expect(screen.getByRole("button", { name: "Exportar CSV" }).disabled).toBe(true);

  resolver({ registros: [], siguienteCursor: null, parcial: false });

  await waitFor(() =>
    expect(screen.getByRole("button", { name: "Buscar" }).disabled).toBe(false),
  );
  expect(screen.getByRole("button", { name: "Exportar CSV" }).disabled).toBe(false);
});
```

Verificación exacta:

```bash
cd app
npx vitest run \
  tests/unit/funcionesCliente.test.js \
  tests/unit/consultaBitacora.test.js
```

Salida esperada:

```text
Test Files 2 passed (2)
Tests 16 passed (16)
```

Criterios de aceptación:

- Consulta, limpieza, paginación y exportación tienen guardas internas.
- No se inicia una segunda llamada mientras exista una operación pendiente.
- Se conserva la accesibilidad y la descarga CSV.
- La bandera apagada no llama a Functions.
- La bandera activa oculta el exportador legado.

## Tarea 6: compuerta final de regresión

Archivos exactos:

- No crear ni modificar archivos de producto.
- No modificar `app/firebase.test.json`.
- Usar únicamente:
  - `/tmp/claude-1000/vp-bitacora/emu-exec.sh`
  - `/tmp/claude-1000/vp-bitacora/funciones-emu.sh`
  - `/tmp/claude-1000/vp-bitacora/comparar-reglas.sh`

Verificación exacta:

```bash
salida="$(bash /tmp/claude-1000/vp-bitacora/comparar-reglas.sh)"
printf '%s\n' "$salida" | grep -Fx 'IDENTICAS'
printf '%s\n' "$salida" | grep -Fx 'fallos base: 83  fallos actuales: 83'
```

Salida esperada:

```text
fallos base: 83  fallos actuales: 83
IDENTICAS
```

Batería final exacta:

```bash
cd app
npm run test:unit
npm --prefix functions run verificar-compartido
bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh
bash /tmp/claude-1000/vp-bitacora/comparar-reglas.sh
npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff --check
git diff --no-ext-diff --binary | wc -c
```

Salidas mínimas esperadas:

```text
Test Files 222 passed (222)
Tests 1,921 passed (1,921)
functions/compartido coincide con src/lib.
Test Files 2 passed (2)
Tests 73 passed (73)
Test Files 3 passed (3)
Tests 22 passed (22)
IDENTICAS
8 page(s) built
0 ALTO, 0 MEDIO
0 ALTO, 0 MEDIO
0
0
```

Criterios de aceptación:

- Los fallos heredados de reglas son exactamente 83 y coinciden con la base.
- No aparece ningún fallo nuevo.
- El diff total es menor que `20.480` bytes.
- `git diff --check` no produce salida.
- No se agregan secretos, credenciales, llaves, certificados, `.env`, sops ni configuración temporal.

## Fuera de alcance

- Modificar `app/firestore.rules`.
- Resolver los 83 fallos heredados.
- Cambiar `app/firebase.test.json` o sus puertos.
- Inflar conteos agregando tests no relacionados.
- Reescribir tests para ocultar fallos.
- Migrar todas las escrituras antiguas del navegador a Functions.
- Retirar `useHistorial()` u `obtenerHistorialCompleto()`.
- Emitir desde el navegador tipos reservados al servidor.
- Implementar hash encadenado o sello externo.
- Hacer backfill de `municipioId` u `origen`.
- Asignar automáticamente el permiso `historial`.
- Publicar índices, Functions o activar Blaze en producción.
- Modificar `app/src/lib/ventaServidorCliente.js`.
- Leer, restaurar, imprimir o alterar credenciales, llaves, certificados, archivos `.env` o archivos sops.

PLAN_LISTO
# Plan `vp-bitacora` v5

## Diagnóstico

El worktree está limpio en `4b411e3`. La funcionalidad de bitácora ya está implementada; el defecto pendiente está concentrado en la estructura de tests.

- Catálogo compartido y tipos reservados: `app/src/lib/tiposEvento.js:41-97`, copia en `app/functions/compartido/tiposEvento.js` y verificación en `app/functions/scripts/copiarCompartido.mjs:12-75`.
- Validación, permisos, aislamiento y proyección: `app/functions/src/bitacora/nucleo.js:64-405`.
- IDs seguros antes de construir rutas: `nucleo.js:234-245` y `app/functions/src/bitacora/lectura.js:104-129`.
- Cursor y comprobación de frontera: `lectura.js:56-95`.
- Callables y límites: `app/functions/src/bitacora/consultar.js:16-55`, `exportar.js:18-61`, `index.js:44-57`.
- Cliente y exclusión mutua: `app/src/components/ConsultaBitacora.jsx:45-143`, `:244-318`.
- Exportador legado apagado con la bandera: `app/src/components/Historial.jsx:201-208`, `:479-500`.
- Índices y despliegue condicionado: `app/firestore.indexes.json:84-143`, `.github/workflows/ci-cd.yml:425-438`.
- Las reglas ya rechazan `origen`, `municipioId` y tipos reservados desde el navegador: `app/firestore.rules:1600-1624`.

Defecto actual:

- `app/functions/tests/unit/bitacora.test.js:37-43`, `:121-131` usa tres bloques `it.each`.
- El archivo tiene 22 declaraciones `it(`, pero sus casos parametrizados inflan la ejecución; la revisión reporta 53 tests en esa suite.
- El commit padre `09916cf` contiene la estructura correcta: 25 tests declarados, sin `it.each`, y 73 tests unitarios totales de Functions junto con `nucleo.test.js`.
- La integración real del repo tiene 22 tests: 14 en `bitacora.test.js`, 2 en `http.test.js` y 6 en `registrarVenta.test.js`.

No se deben modificar credenciales, archivos `.env`, llaves, certificados ni archivos sops.

## Patrones de diseño (Refactoring Guru)

**No**. La solución ya separa núcleo puro, lectura Firestore, handlers y cliente callable; introducir Strategy, Facade o Builder no agrega una variabilidad real ni reduce complejidad.

## Cambios al plan

- Se corrige el punto `[REPETIDO]` de `it.each`: la instrucción ahora exige reemplazos literales por bloques `it(...)`, divide explícitamente el test de claves inválidas y verifica ausencia de `it.each`.
- Se corrige el punto `[REPETIDO]` de conteos: el estado real del repo permite 73 unitarios y 22 de integración, no 73/39. Exigir 39 requeriría inventar 17 tests fuera del objetivo.
- Se corrige el punto de la revisión 3 sobre Tarea 4: se conserva el comando exacto del plan y se fija su salida esperada en 1 archivo/4 tests y 2 archivos/16 tests.
- Se conservan las regresiones de IDs con `/` y de paginación exacta.
- No cambian los criterios funcionales de aceptación.

## Tarea 1: conservar el catálogo compartido

Archivos exactos:

- `app/src/lib/tiposEvento.js`
- `app/functions/compartido/tiposEvento.js`
- `app/functions/scripts/copiarCompartido.mjs`
- `app/src/components/Historial.jsx`
- `app/tests/unit/tiposEvento.test.js`
- `app/tests/unit/historialCatalogo.test.js`
- `app/tests/unit/historialPantalla.test.js`
- `app/tests/unit/historialTipos.test.js`
- `app/tests/unit/compartidoFunciones.test.js`

Qué cambiar:

- No cambiar etiquetas, orden, grupos ni exports existentes.
- Mantener `Object.freeze`.
- Los únicos tipos con `escritor: "servidor"` deben ser:

```js
[
  "agenda_modificada",
  "sectores_modificados",
  "usuario_permisos_cambiados",
  "codigo_autorizacion_emitido",
]
```

- Mantener en `copiarCompartido.mjs`:

```js
const ESPECIFICADOR_VALIDO = /^\.\/[A-Za-z0-9_-]+\.js$/;
```

Test TDD completo:

```js
it("los tipos nuevos los escribe solo el servidor y la regla no los acepta", () => {
  const reservados = [
    "agenda_modificada",
    "sectores_modificados",
    "usuario_permisos_cambiados",
    "codigo_autorizacion_emitido",
  ];

  for (const tipo of reservados) {
    expect(TIPOS_EVENTO[tipo].escritor).toBe("servidor");
    expect(tiposEscritosPorCliente()).not.toContain(tipo);
  }
});
```

Verificación exacta:

```bash
cd app
npx vitest run \
  tests/unit/tiposEvento.test.js \
  tests/unit/historialCatalogo.test.js \
  tests/unit/historialPantalla.test.js \
  tests/unit/historialTipos.test.js \
  tests/unit/compartidoFunciones.test.js
npm --prefix functions run verificar-compartido
```

Salida esperada:

```text
Test Files 5 passed (5)
Tests 44 passed (44)
functions/compartido coincide con src/lib.
```

Criterios de aceptación:

- La copia compartida coincide byte a byte.
- Los cuatro tipos reservados no aparecen en `tiposEscritosPorCliente()`.
- No cambia `app/firestore.rules`.
- No se agregan tipos nuevos.

## Tarea 2: corregir la estructura TDD del núcleo

Archivos exactos:

- `app/functions/src/bitacora/nucleo.js`
- `app/functions/tests/unit/bitacora.test.js`

Qué cambiar, paso a paso:

1. No modificar `nucleo.js` si conserva estos contratos:

```js
const RE_FERIA_ID = /^[A-Za-z0-9_-]{1,128}$/;
const RE_UID = /^[A-Za-z0-9]{1,128}$/;
const RE_CURSOR = /^[A-Za-z0-9_-]{1,128}$/;
const RE_FECHA = /^\d{4}-\d{2}-\d{2}$/;
```

```js
export function errorFiltro(campo) {
  const nombre = typeof campo === "string" ? campo : "";
  return new ErrorBitacora(
    "validacion",
    `Revisa los filtros de la bitácora: ${nombre || "consulta"} no es válido.`,
  );
}
```

```js
tipo: typeof d.tipo === "string" ? d.tipo : null,
usuarioNombre: textoExportacion(d.usuarioNombre, 120),
usuarioEmail: textoExportacion(d.usuarioEmail, 120),
```

2. En `bitacora.test.js`, reemplazar completamente las líneas `37-43` por un único test sin parametrización:

```js
it("rechaza con validacion las consultas inválidas", () => {
  const casos = [
    { x: 1 }, { tipo: "tipo_inventado" }, { tipo: "constructor" }, { grupo: "nada" }, { grupo: "toString" },
    { tipo: "venta_registrada", grupo: "ventas" }, { feriaId: "a/b" }, { usuarioUid: "a b" }, { cursor: "../x" },
    { tamano: 0 }, { tamano: 101 }, { tamano: 2.5 }, { tamano: "5" }, { desde: "2026-13-01" }, { desde: "2026-02-30" },
    { hasta: "06-11-2026" }, { desde: "2026-11-07", hasta: "2026-11-06" }, { conOpciones: "si" }, [], "texto",
  ];
  const codigos = casos.map((data) => codigo(() => B.validarConsulta(data)));
  expect(codigos).toEqual(casos.map(() => "validacion"));
});
```

3. Sustituir el test actual de claves inválidas por estos dos tests separados:

```js
it("nombra la clave completa, incluso larga y con caracteres especiales", () => {
  const clave = `clave-${"x".repeat(80)}.y/[]ñ`;

  expect(() => B.validarConsulta({ [clave]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${clave} no es válido.`,
  );
});

it("el mensaje nombra la clave recibida tal cual, aunque no sea un filtro conocido", () => {
  expect(() => B.validarConsulta({ "x.y": 1 })).toThrow(
    "Revisa los filtros de la bitácora: x.y no es válido.",
  );
  expect(() => B.validarConsulta({ "clave con espacios": 1 })).toThrow(
    "Revisa los filtros de la bitácora: clave con espacios no es válido.",
  );
  const larga = "k".repeat(120);
  expect(() => B.validarConsulta({ [larga]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${larga} no es válido.`,
  );
  const especial = "clave<>&\"'ñ";
  expect(() => B.validarConsulta({ [especial]: 1 })).toThrow(
    `Revisa los filtros de la bitácora: ${especial} no es válido.`,
  );
});
```

4. Sustituir las líneas `121-131` por dos tests normales:

```js
it("cada rol que puede leer ve lo que le toca", () => {
  const casos = [
    [{ rol: "devs", activo: true }, { rol: "devs", esDevs: true, municipio: "", puedeExportar: true }],
    [{ rol: "alcalde" }, { rol: "alcalde", esDevs: false, municipio: "", puedeExportar: false }],
    [{ rol: "admin", permisos: ["historial"], municipioId: "graneros" }, { rol: "admin", esDevs: false, municipio: "graneros", puedeExportar: true }],
    [{ rol: "admin", permisos: ["ventas", "historial"], tenantId: "rancagua" }, { rol: "admin", esDevs: false, municipio: "rancagua", puedeExportar: true }],
  ];
  expect(casos.map(([perfil]) => B.verificarLector(perfil))).toEqual(
    casos.map(([, esperado]) => esperado),
  );
});

it("nadie más puede leer la bitácora", () => {
  const casos = [
    null, { rol: "vendedor", permisos: ["historial"] }, { rol: "admin", permisos: [] }, { rol: "admin" },
    { rol: "admin", permisos: "historial" }, { rol: "devs", activo: false }, { rol: "otro" },
  ];
  const codigos = casos.map((perfil) => codigo(() => B.verificarLector(perfil)));
  expect(codigos).toEqual(casos.map(() => "sin_permiso"));
});
```

5. No usar `it.each` ni `test.each` en ningún punto del archivo.
6. El conteo textual debe quedar exactamente en 25 declaraciones `it(`.

Test TDD adicional completo:

```js
it("lo ausente en la exportación es null", () => {
  expect(B.proyectarParaExportar("h9", { detalles: { feriaId: "f1" } })).toEqual({
    id: "h9",
    tipo: null,
    usuarioNombre: null,
    usuarioEmail: null,
    timestamp: null,
    detalles: {
      feriaId: "f1",
      feriaNombre: null,
      sector: null,
      puestoNumero: null,
      montoVenta: null,
      filas: null,
      fecha: null,
      archivo: null,
    },
  });
});
```

Verificación exacta:

```bash
cd app/functions
test "$(rg -c '^[[:space:]]*it\\(' tests/unit/bitacora.test.js)" = 25
! rg -n 'it\\.each|test\\.each' tests/unit/bitacora.test.js
npx vitest run tests/unit/bitacora.test.js
```

Salida esperada:

```text
Test Files 1 passed (1)
Tests 25 passed (25)
```

Criterios de aceptación:

- `bitacora.test.js` contiene exactamente 25 declaraciones `it(`.
- No contiene `it.each` ni `test.each`.
- Se conservan todos los casos inválidos y todas las aserciones.
- Las claves inválidas se muestran completas.
- Los campos ausentes de exportación son `null`.

## Tarea 3: preservar aislamiento, paginación y auditoría

Archivos exactos:

- `app/functions/src/bitacora/nucleo.js`
- `app/functions/src/bitacora/lectura.js`
- `app/functions/src/bitacora/consultar.js`
- `app/functions/src/bitacora/exportar.js`
- `app/functions/src/index.js`
- `app/functions/src/venta/nucleo.js`
- `app/functions/tests/unit/bitacora.test.js`
- `app/functions/tests/integracion/bitacora.test.js`
- `app/functions/tests/integracion/registrarVenta.test.js`

Qué cambiar o conservar:

- Mantener:

```js
orderBy("timestamp", "desc")
MAX_ESCANEO_PAGINA = 1000
MAX_EXPORTACION = 5000
MAX_ESCANEO_EXPORTACION = 20000
origen: "funcion"
```

- `recorrerBitacora()` debe devolver exactamente:

```js
{
  docs,
  siguienteCursor,
  escaneados,
  parcial,
}
```

- Los IDs persistidos nunca se interpolan directamente. Antes de `db.doc(...)` usar:

```js
const feriaId = idFeriasSeguro(datos?.detalles?.feriaId);
const uid = idUsuariosSeguro(datos?.usuarioUid);
```

- Las funciones deben conservar:

```js
export function idFeriasSeguro(valor) {
  return typeof valor === "string" && RE_FERIA_ID.test(valor) ? valor : null;
}

export function idUsuariosSeguro(valor) {
  return typeof valor === "string" && RE_UID.test(valor) ? valor : null;
}
```

- Al llenar una página, comprobar si existe otro documento:

```js
if (!sinMas && documentos.length >= max && ultimo) {
  const siguiente = await consulta.startAfter(ultimo).limit(1).get();
  if (siguiente.empty) sinMas = true;
}
```

Test TDD completo para IDs inválidos:

```js
it("un id de feria o de usuario que no es una ruta válida no rompe la consulta", async () => {
  await sembrarTodo();
  await db.collection("historial").doc("h99").set({
    tipo: "venta_registrada",
    descripcion: "Evento con id inválido",
    usuarioEmail: "x@prueba.invalid",
    usuarioNombre: "Op",
    usuarioUid: "uR/mal",
    timestamp: new Date(T0 - 90 * 60000),
    detalles: { feriaId: "fG/mal" },
  });

  const paraDevs = await pedir("dev", {});
  expect(ids(paraDevs)).toContain("h99");

  const paraAdmin = await pedir("adminG", {});
  expect(ids(paraAdmin)).not.toContain("h99");
});
```

Test TDD completo para el límite:

```js
it("con exactamente el tope de registros no inventa una página siguiente", async () => {
  await limpiarFirestore();
  const lote = {};
  for (let i = 1; i <= 100; i += 1) {
    lote[`historial/h${String(i).padStart(3, "0")}`] = h(i);
  }
  await sembrar(lote);

  const justo = await recorrerBitacora({
    db,
    plan,
    cursor: null,
    lector: { esDevs: true, municipio: "" },
    maxItems: 100,
    maxEscaneo: 1000,
  });

  expect(justo.docs).toHaveLength(100);
  expect(justo.siguienteCursor).toBeNull();
  expect(justo.parcial).toBe(false);

  const conMas = await recorrerBitacora({
    db,
    plan,
    cursor: null,
    lector: { esDevs: true, municipio: "" },
    maxItems: 99,
    maxEscaneo: 1000,
  });

  expect(conMas.docs).toHaveLength(99);
  expect(conMas.siguienteCursor).not.toBeNull();
});
```

Verificación exacta:

```bash
bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh
```

Salida esperada:

```text
Test Files 2 passed (2)
Tests 73 passed (73)
Test Files 3 passed (3)
Tests 22 passed (22)
```

Criterios de aceptación:

- `devs` ve todo.
- `alcalde` puede leer, pero no exportar.
- `admin` requiere el permiso `historial`.
- El cursor identifica el último documento revisado.
- Una página exactamente llena sin documento posterior devuelve `siguienteCursor: null`.
- IDs con `/` no rompen la consulta ni generan rutas inválidas.
- La exportación audita antes de responder.
- No se exponen PII en respuesta ni logs.
- Se conservan región, App Check, MFA, límites y timeouts actuales.

## Tarea 4: preservar reglas, índices, pipeline y documentación

Archivos exactos:

- `.github/workflows/ci-cd.yml`
- `app/firestore.indexes.json`
- `app/firestore.rules`
- `docs/bitacora.md`
- `app/tests/reglas/historial.rules.test.js`
- `app/tests/reglas/historialOrigen.rules.test.js`
- `app/tests/unit/bitacoraDespliegue.test.js`

Qué cambiar o conservar:

- No modificar `app/firestore.rules`.
- Mantener exactamente:

```yaml
if: vars.DEPLOY_INDEXES == 'true'
```

```bash
npx --yes firebase-tools@15.34.0 deploy --only firestore:indexes \
  --project "$FIREBASE_PROJECT_ID" \
  --non-interactive
```

- No agregar `--force`, `continue-on-error` ni `|| true`.
- Mantener los siete índices compuestos de `historial`.
- Mantener `PUBLIC_FUNCIONES_ACTIVAS` en `false` durante pull requests.

Test TDD completo:

```js
it("el navegador no puede escribir origen ni tipos reservados", async () => {
  await e.limpiar();

  await assertFails(escribir({ origen: "funcion" }));
  await assertFails(escribir({ origen: "cliente" }));

  for (const tipo of SOLO_SERVIDOR) {
    await assertFails(escribir({ tipo }));
  }

  await assertFails(escribir({ municipioId: "graneros" }));
});
```

Verificación exacta:

```bash
cd app
npx vitest run tests/unit/bitacoraDespliegue.test.js
bash /tmp/claude-1000/vp-bitacora/emu-exec.sh firestore \
  "vitest run tests/reglas/historial.rules.test.js tests/reglas/historialOrigen.rules.test.js --no-file-parallelism"
```

Salida esperada:

```text
Test Files 1 passed (1)
Tests 4 passed (4)
Test Files 2 passed (2)
Tests 16 passed (16)
```

Criterios de aceptación:

- Las reglas rechazan `origen`, `municipioId` y los cuatro tipos reservados desde el navegador.
- Los siete índices permanecen declarados.
- El pipeline solo publica índices con `DEPLOY_INDEXES=true`.
- `app/firebase.test.json` y `app/firestore.rules` no cambian.

## Tarea 5: preservar el cliente callable y la exclusión mutua

Archivos exactos:

- `app/src/lib/funcionesCliente.js`
- `app/src/lib/bitacoraConsulta.js`
- `app/src/components/ConsultaBitacora.jsx`
- `app/src/components/Historial.jsx`
- `app/tests/unit/funcionesCliente.test.js`
- `app/tests/unit/consultaBitacora.test.js`
- `app/tests/unit/historialPantalla.test.js`

Qué cambiar o conservar:

```js
export async function llamarFuncion(nombre, datos, { timeout = 30000 } = {})
```

```js
const ocupada = cargando || exportando;
```

```js
if (ocupada) return;
if (!cursor || ocupada) return;
```

```jsx
disabled={ocupada}
disabled={!habilitada || ocupada}
```

- La consulta usa timeout `30000`.
- La exportación usa timeout `120000`.
- Con `PUBLIC_FUNCIONES_ACTIVAS=false`, no se llama al servidor.
- Con la bandera activa, `Historial.jsx` no debe mostrar el exportador legado.

Test TDD completo:

```js
it("una llamada a la vez: con una consulta pendiente no se busca ni se exporta", async () => {
  let resolver;
  const pendiente = new Promise((r) => { resolver = r; });
  const llamar = vi.fn(() => pendiente);

  render(h(ConsultaBitacora, {
    habilitada: true,
    puedeExportar: true,
    llamar,
    descargar: vi.fn(),
  }));

  await waitFor(() => expect(llamar).toHaveBeenCalledTimes(1));
  expect(screen.getByRole("button", { name: "Buscar" }).disabled).toBe(true);
  expect(screen.getByRole("button", { name: "Limpiar filtros" }).disabled).toBe(true);
  expect(screen.getByRole("button", { name: "Exportar CSV" }).disabled).toBe(true);

  resolver({ registros: [], siguienteCursor: null, parcial: false });

  await waitFor(() =>
    expect(screen.getByRole("button", { name: "Buscar" }).disabled).toBe(false),
  );
  expect(screen.getByRole("button", { name: "Exportar CSV" }).disabled).toBe(false);
});
```

Verificación exacta:

```bash
cd app
npx vitest run \
  tests/unit/funcionesCliente.test.js \
  tests/unit/consultaBitacora.test.js
```

Salida esperada:

```text
Test Files 2 passed (2)
Tests 16 passed (16)
```

Criterios de aceptación:

- Consulta, limpieza, paginación y exportación tienen guardas internas.
- No se inicia una segunda llamada mientras exista una operación pendiente.
- Se conserva la accesibilidad y la descarga CSV.
- La bandera apagada no llama a Functions.
- La bandera activa oculta el exportador legado.

## Tarea 6: compuerta final de regresión

Archivos exactos:

- No crear ni modificar archivos de producto.
- No modificar `app/firebase.test.json`.
- Usar únicamente:
  - `/tmp/claude-1000/vp-bitacora/emu-exec.sh`
  - `/tmp/claude-1000/vp-bitacora/funciones-emu.sh`
  - `/tmp/claude-1000/vp-bitacora/comparar-reglas.sh`

Verificación exacta:

```bash
salida="$(bash /tmp/claude-1000/vp-bitacora/comparar-reglas.sh)"
printf '%s\n' "$salida" | grep -Fx 'IDENTICAS'
printf '%s\n' "$salida" | grep -Fx 'fallos base: 83  fallos actuales: 83'
```

Salida esperada:

```text
fallos base: 83  fallos actuales: 83
IDENTICAS
```

Batería final exacta:

```bash
cd app
npm run test:unit
npm --prefix functions run verificar-compartido
bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh
bash /tmp/claude-1000/vp-bitacora/comparar-reglas.sh
npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff --check
git diff --no-ext-diff --binary | wc -c
```

Salidas mínimas esperadas:

```text
Test Files 222 passed (222)
Tests 1,921 passed (1,921)
functions/compartido coincide con src/lib.
Test Files 2 passed (2)
Tests 73 passed (73)
Test Files 3 passed (3)
Tests 22 passed (22)
IDENTICAS
8 page(s) built
0 ALTO, 0 MEDIO
0 ALTO, 0 MEDIO
0
0
```

Criterios de aceptación:

- Los fallos heredados de reglas son exactamente 83 y coinciden con la base.
- No aparece ningún fallo nuevo.
- El diff total es menor que `20.480` bytes.
- `git diff --check` no produce salida.
- No se agregan secretos, credenciales, llaves, certificados, `.env`, sops ni configuración temporal.

## Fuera de alcance

- Modificar `app/firestore.rules`.
- Resolver los 83 fallos heredados.
- Cambiar `app/firebase.test.json` o sus puertos.
- Inflar conteos agregando tests no relacionados.
- Reescribir tests para ocultar fallos.
- Migrar todas las escrituras antiguas del navegador a Functions.
- Retirar `useHistorial()` u `obtenerHistorialCompleto()`.
- Emitir desde el navegador tipos reservados al servidor.
- Implementar hash encadenado o sello externo.
- Hacer backfill de `municipioId` u `origen`.
- Asignar automáticamente el permiso `historial`.
- Publicar índices, Functions o activar Blaze en producción.
- Modificar `app/src/lib/ventaServidorCliente.js`.
- Leer, restaurar, imprimir o alterar credenciales, llaves, certificados, archivos `.env` o archivos sops.

PLAN_LISTO
