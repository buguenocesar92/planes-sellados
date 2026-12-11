## Diagnóstico

- `sesion` no está instalado. El repositorio está en `bugfix/minimax-cve-2026-10-27` y tiene cambios locales en `GestionPuestos.jsx`, `precioPuesto.js`, `asignacionMonto.test.js` y `seed/fixtures/matrizPreciosOficial.mjs`; deben conservarse.
- La matriz oficial ya está cargada en `seed/fixtures/matrizPreciosOficial.mjs:18-88` y se incorpora al seed en `seed/seed.mjs:274-286`.
- El contrato vigente conserva tres procedencias independientes: `Residentes Compañía`, `Residentes Graneros` y `Público General`. `seed/tests/matrizPreciosOficial.test.mjs:50-166` pasa actualmente: 19 pruebas.
- La matriz completa del motor ya está cubierta en `app/tests/unit/matrizPreciosOficialCompleta.test.js:51-104`.
- `reglasParaMatriz` ya elimina claves vacías mediante `sinClavesVacias` en `app/src/lib/precioDinamicoFeria.js:306-367`; `GestionFerias.jsx:923,2528` usa esa validación. No volver a implementar esta corrección.
- El drawer bloquea puestos sin precio en `GestionPuestos.jsx:318-352` y muestra `No aplica` mediante `precioPuesto.js:84-121`.
- El guardado real todavía calcula montos con `precioPuestoConfigurado`, que convierte `precio:null` en `0`, en `GestionPuestos.jsx:1449-1524`. Por tanto, una llamada directa a `handleSaveVenta` aún puede llegar a `updatePuesto` o `registrarVentasConCupo` con una venta gratuita.
- La prueba de procedencia en `app/tests/unit/gestionPuestosRender.test.js:96-139` solo renderiza dos estados separados; no pulsa el botón, no comprueba actualización de estado y no comprueba el objeto enviado a `onSave`.
- `seed/lib/espejosPublicos.mjs:17-50` contiene cambios de publicación legacy ajenos a esta tarea. Debe quedar fuera del diff.
- El demo está en el worktree existente `/home/cesar/Dev/muni/.worktrees/vp-s57-20261102`. `demo/guiones/c03-precios.mjs:1-227` ya existe, pero:
  - muestra dos procedencias, no las tres;
  - afirma un descuento incorrecto de `$107.000`; la diferencia real es `$17.000`;
  - muestra `$0` para el hueco;
  - solo espera controles de CSV, agenda y métricas, pero no pulsa exportación ni confirma `Verificar Pagos`/`Aprobar`;
  - `demo/entorno/guiones.test.mjs:160-187` solo verifica texto fuente.
- El repositorio no contiene proveedor, endpoint ni SDK de pago externo. El flujo de pago existente es agenda de pagos, venta pendiente y `Verificar Pagos` → `Aprobar` en `Dashboard.jsx:2492-2528`.

## Patrones de diseño (Refactoring Guru)

**No**. Es configuración de datos, validación de un contrato existente y pruebas de UI; introducir un patrón no resuelve una complejidad presente.

## Cambios al plan

- Se corrige el plan anterior de dos procedencias a tres, porque el fixture actual conserva las tres columnas de la imagen y ya existen pruebas separadas para Compañía y Graneros.
- “Pago online” se concreta como el flujo existente y verificable de agenda, venta pendiente y aprobación desde `Verificar Pagos`. No se inventará una integración con proveedor externo ni se leerán credenciales inexistentes.

## Tarea 1: Conservar y verificar la matriz oficial

Archivos exactos:

- `seed/fixtures/matrizPreciosOficial.mjs`
- `seed/seed.mjs`
- `seed/tests/matrizPreciosOficial.test.mjs`
- `app/tests/unit/matrizPreciosOficialCompleta.test.js`

Qué cambiar:

- Conservar las tres constantes exactas:

```js
export const PROCEDENCIA_COMPANIA = "Residentes Compañía";
export const PROCEDENCIA_GRANEROS = "Residentes Graneros";
export const PROCEDENCIA_PUBLICO = "Público General";
```

- Cada fila debe producir tres reglas con `residencia` y `precio`; `precio: null` solo para Estacionamientos/Público General.
- No rellenar los huecos 158, 298, 568, 225, 381 ni 707.
- No modificar `seed/seed.mjs` salvo para mantener `datosMatrizOficial()` como fuente de la feria `Feria de precios oficial`.

Prueba TDD ya existente, que debe conservarse:

```js
it("en estacionamientos el público general no aplica: la regla existe y lo dice", () => {
  const resultado = precio("ESTACIONAMIENTOS", 1, PROCEDENCIA_PUBLICO);

  expect(resultado.aplica).toBe(false);
  expect(resultado.precio).toBe(null);
  expect(resultado.regla).toBeTruthy();
  expect(resultado.regla.residencia).toBe(PROCEDENCIA_PUBLICO);
});

it("los puestos que la imagen deja en hueco no tienen precio", () => {
  for (const [sector, numero] of [
    ["MOLINO SUR", 158],
    ["MOLINO SUR", 298],
    ["MOLINO SUR", 568],
    ["MOLINO NORTE", 225],
    ["MOLINO NORTE", 381],
    ["MOLINO NORTE", 707],
  ]) {
    for (const procedencia of [
      PROCEDENCIA_COMPANIA,
      PROCEDENCIA_GRANEROS,
      PROCEDENCIA_PUBLICO,
    ]) {
      const resultado = precio(sector, numero, procedencia);
      expect(resultado.aplica).toBe(false);
      expect(resultado.precio).toBe(0);
    }
  }
});
```

Verificación exacta:

```bash
cd seed && npx vitest run tests/matrizPreciosOficial.test.mjs
```

Salida esperada:

```text
Test Files  1 passed
Tests       19 passed
```

Criterios de aceptación:

- Las tres procedencias tienen pruebas independientes.
- `precio:null` conserva `regla` y devuelve `aplica:false`.
- Los huecos devuelven `regla:null`.
- `seed/lib/espejosPublicos.mjs` no aparece en `git diff`.

## Tarea 2: Conservar la matriz editable sin claves vacías

Archivos exactos:

- `app/src/lib/precioDinamicoFeria.js`
- `app/src/components/GestionFerias.jsx`
- `app/tests/unit/precioDinamicoFeria.test.js`

Qué cambiar:

- No introducir otra representación de reglas.
- `reglasParaMatriz` debe seguir produciendo una fila sin las claves `residencia` y `rubro` cuando ambas están vacías.
- El fragmento crítico debe conservar esta condición:

```js
if (valor === null || valor === undefined ||
    (typeof valor === "string" && valor.trim() === "")) {
  delete copia[propiedad];
}
```

- Una fila sin procedencia debe ser válida; una fila con `residencia: ""` o `rubro: ""` debe quedar normalizada antes de validar.

Prueba completa a conservar:

```js
it("la proyección a la matriz no deja categorías ni rubros vacíos", () => {
  const filas = reglasParaMatriz(
    [{ sector: "Molino", desde: 1, hasta: 50, precio: 40000 }],
    [],
  );

  expect(filas).toHaveLength(1);
  expect("residencia" in filas[0]).toBe(false);
  expect("rubro" in filas[0]).toBe(false);
  expect(validarReglasPrecios(filas)).toEqual({
    valido: true,
    errores: [],
  });
});

it("conserva el precio nulo de la regla que no aplica", () => {
  const filas = reglasParaMatriz(
    [{
      sector: "Estacionamientos",
      desde: 1,
      hasta: 1,
      residencia: "Público General",
      precio: null,
    }],
    [],
  );

  expect(filas[0].precio).toBe(null);
  expect(validarReglasPrecios(filas).valido).toBe(true);
});
```

Verificación exacta:

```bash
cd app && npx vitest run tests/unit/precioDinamicoFeria.test.js
```

Salida esperada:

```text
Test Files  1 passed
Tests       ... passed
```

Criterios de aceptación:

- El botón Guardar no queda deshabilitado por una clave vacía.
- `precio:null` no se transforma en `0`.
- No se modifica `GestionFerias` fuera de la preparación/validación de reglas.

## Tarea 3: Probar interacción real del selector de procedencia

Archivos exactos:

- `app/package.json`
- `app/package-lock.json`
- `app/tests/unit/gestionPuestosRender.test.js`

Qué cambiar:

- Añadir únicamente `react-test-renderer` en versión `19.2.0`, igual a la versión instalada de React.
- No añadir jsdom ni Testing Library.
- Sustituir la prueba estática que cuenta `{selectorProcedencia}` por una prueba con `react-test-renderer`.
- Montar `VentaDrawer` con `rubros: []`, dos reglas y `initialData.tipoProcedencia = "Residentes Compañía"`.
- Pulsar el botón `Público General`.
- Comprobar que el árbol actualizado contiene `$130.000`.
- Enviar el formulario y comprobar que `onSave` recibe `tipoProcedencia: "Público General"`.

Test completo:

```js
import { act, create } from "react-test-renderer";

const textoDelArbol = (nodo) => {
  if (nodo == null) return "";
  if (typeof nodo === "string" || typeof nodo === "number") return String(nodo);
  if (Array.isArray(nodo)) return nodo.map(textoDelArbol).join("");
  return textoDelArbol(nodo.children || []);
};

it("pulsa Público General, actualiza el precio y envía la procedencia", async () => {
  const onSave = vi.fn().mockResolvedValue(undefined);
  const feria = {
    tiposProcedencia: ["Residentes Compañía", "Residentes Graneros", "Público General"],
    rubros: [],
    precios: [
      {
        sector: "MOLINO SUR",
        desde: 1,
        hasta: 157,
        paridad: "todos",
        residencia: "Residentes Compañía",
        precio: 113000,
      },
      {
        sector: "MOLINO SUR",
        desde: 1,
        hasta: 157,
        paridad: "todos",
        residencia: "Público General",
        precio: 130000,
      },
    ],
    preciosRubros: [],
  };
  const puesto = {
    id: "molino_sur_1",
    numero: 1,
    sector: "MOLINO SUR",
    fila: 1,
    columna: 1,
    estado: "disponible",
  };

  let renderer;
  await act(async () => {
    renderer = create(React.createElement(VentaDrawer, {
      puestos: [puesto],
      onClose: vi.fn(),
      onSave,
      onRemovePuesto: vi.fn(),
      initialData: { tipoProcedencia: "Residentes Compañía" },
      esSobrescritura: false,
      preciosRango: feria.precios,
      rubros: [],
      tiposProcedencia: feria.tiposProcedencia,
      preciosRubros: [],
      sectores: ["MOLINO SUR"],
      feria,
      feriaId: "f1",
    }));
  });

  const publico = renderer.root.findAll(
    (nodo) => nodo.type === "button" &&
      nodo.props.children === "Público General",
  )[0];

  await act(async () => {
    publico.props.onClick();
  });

  expect(textoDelArbol(renderer.toJSON())).toContain("$130.000");

  const formulario = renderer.root.findByType("form");
  await act(async () => {
    await formulario.props.onSubmit({ preventDefault: vi.fn() });
  });

  expect(onSave).toHaveBeenCalledTimes(1);
  expect(onSave.mock.calls[0][1]).toMatchObject({
    tipoProcedencia: "Público General",
  });
});
```

Verificación exacta:

```bash
cd app && npm install --package-lock-only && npx vitest run tests/unit/gestionPuestosRender.test.js
```

Salida esperada:

```text
Test Files  1 passed
Tests       ... passed
```

Criterios de aceptación:

- La prueba falla si el selector solo aparece en el HTML pero no cambia estado.
- La prueba falla si el precio permanece en `$113.000`.
- La prueba falla si `onSave` recibe una procedencia distinta de `Público General`.
- Las tres opciones aparecen en la feria sin rubros.

## Tarea 4: Impedir cualquier guardado sin precio aplicable

Archivos exactos:

- `app/src/lib/precioPuesto.js`
- `app/src/components/GestionPuestos.jsx`
- `app/tests/unit/ventaSinPrecioGuardado.test.js` nuevo

Qué cambiar:

1. Añadir en `precioPuesto.js` una función pura con este contrato:

```js
export async function guardarVentaConPrecio({
  puestos = [],
  feria = {},
  venta = {},
  guardar,
}) {
  const resultados = puestos.map((puesto) =>
    resultadoPrecioPuesto(puesto, feria, venta)
  );

  if (resultados.some((resultado) => !resultado.aplica)) {
    return { guardado: false, resultados, precios: [] };
  }

  const precios = resultados.map((resultado) => resultado.precio);
  await guardar(precios, resultados);
  return { guardado: true, resultados, precios };
}
```

2. En `handleSaveVenta`, ejecutar esta validación antes de construir `ventaParaInterfaz`, `puestosVendidos`, `updatePuesto` o `registrarVentasConCupo`.

3. Mover el bloque de escritura existente al callback `guardar`.

4. Si `guardado:false`, mostrar el mensaje de precio no aplicable y retornar sin ejecutar ninguna escritura.

5. Usar `resultado.precios` en lugar de recalcular con `precioPuestoConfigurado`.

Test completo:

```js
import { describe, expect, it, vi } from "vitest";
import { guardarVentaConPrecio } from "../../src/lib/precioPuesto.js";

const FERIA = {
  precios: [
    {
      sector: "MOLINO SUR",
      desde: 1,
      hasta: 157,
      residencia: "Residentes Compañía",
      precio: 113000,
    },
    {
      sector: "ESTACIONAMIENTOS",
      desde: 1,
      hasta: 1,
      residencia: "Público General",
      precio: null,
    },
  ],
  preciosRubros: [],
};

describe("guardado de venta con precio aplicable", () => {
  it("no llama al guardado para un hueco", async () => {
    const guardar = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "p158", sector: "MOLINO SUR", numero: 158 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Residentes Compañía" },
      guardar,
    });

    expect(resultado.guardado).toBe(false);
    expect(resultado.resultados).toEqual([
      { aplica: false, precio: null, regla: null },
    ]);
    expect(guardar).not.toHaveBeenCalled();
  });

  it("no llama al guardado para una regla precio:null", async () => {
    const updatePuesto = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "e1", sector: "ESTACIONAMIENTOS", numero: 1 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Público General" },
      guardar: updatePuesto,
    });

    expect(resultado.guardado).toBe(false);
    expect(resultado.resultados[0]).toMatchObject({
      aplica: false,
      precio: null,
    });
    expect(updatePuesto).not.toHaveBeenCalled();
  });

  it("solo permite guardar cuando todos los puestos tienen precio", async () => {
    const guardar = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "p1", sector: "MOLINO SUR", numero: 1 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Residentes Compañía" },
      guardar,
    });

    expect(resultado.guardado).toBe(true);
    expect(resultado.precios).toEqual([113000]);
    expect(guardar).toHaveBeenCalledOnce();
    expect(guardar).toHaveBeenCalledWith(
      [113000],
      [{ aplica: true, precio: 113000, regla: expect.any(Object), reglaIndex: expect.any(Number) }],
    );
  });
});
```

Añadir además una comprobación estructural en el mismo archivo:

```js
it("valida antes de las dos rutas de escritura", () => {
  const fuente = readFileSync(
    new URL("../../src/components/GestionPuestos.jsx", import.meta.url),
    "utf8",
  );
  const bloque = fuente.slice(
    fuente.indexOf("const handleSaveVenta"),
    fuente.indexOf("const handleSobrescribir"),
  );

  expect(bloque.indexOf("guardarVentaConPrecio")).toBeGreaterThanOrEqual(0);
  expect(bloque.indexOf("guardarVentaConPrecio"))
    .toBeLessThan(bloque.indexOf("await updatePuesto"));
  expect(bloque.indexOf("guardarVentaConPrecio"))
    .toBeLessThan(bloque.indexOf("await registrarVentasConCupo"));
});
```

Verificación exacta:

```bash
cd app && npx vitest run tests/unit/ventaSinPrecioGuardado.test.js tests/unit/ventaSinPrecioBloqueada.test.js
```

Salida esperada:

```text
Test Files  2 passed
Tests       ... passed
```

Criterios de aceptación:

- Un hueco nunca produce `montoVenta: 0`.
- Estacionamientos/Público General muestra `No aplica`.
- `updatePuesto` y `registrarVentasConCupo` no son llamados si un solo puesto no aplica.
- La ruta válida conserva los montos exactos de la matriz.
- No se cambia el contrato de autorización, cupo o reservas.

## Tarea 5: Corregir y probar el capítulo de demostración

Worktree exacto:

`/home/cesar/Dev/muni/.worktrees/vp-s57-20261102`

Archivos exactos:

- `demo/guiones/c03-precios.mjs`
- `demo/entorno/guiones.test.mjs`
- `demo/guiones/curso.mjs`
- `seed/fixtures/matrizPreciosOficial.mjs` solo si el worktree del demo no tiene las tres procedencias

Qué cambiar:

- Mantener el capítulo como `03`, inmediatamente después de `c02-cambios`.
- Usar las tres columnas: `Residentes Compañía`, `Residentes Graneros`, `Público General`.
- Cambiar la escena de descuento a la operación exacta:

```text
Descuento efectivo: $130.000 - $113.000 = $17.000
```

- Pulsar realmente `Residentes Compañía` y `Público General`, comprobando `$113.000` y `$130.000`.
- Para MOLINO SUR 158 comprobar `No aplica` y comprobar que no aparece `$0`.
- Mostrar MOLINO, ESTACIONAMIENTOS y AMBULANTES con `$43.000`, `$150.000` y `$12.000`.
- Ejecutar exportación real:
  - abrir Historial;
  - pulsar `Exportar CSV`;
  - esperar `Registrando exportación...` o el registro exitoso.
- Ejecutar exportación de datos:
  - abrir `Exportar Datos`;
  - pulsar el enlace `CSV`;
  - comprobar URL con `export=csv`.
- Ejecutar estadísticas:
  - abrir Dashboard;
  - comprobar `Métricas Generales`.
- Ejecutar pago existente:
  - abrir `Verificar Pagos`;
  - seleccionar `Pendientes`;
  - pulsar `Aprobar`;
  - seleccionar `Pagados`.

Pruebas completas que deben añadirse a `demo/entorno/guiones.test.mjs`:

```js
test("el capítulo de precios verifica interacción, descuento, exportaciones, métricas y pago", () => {
  const fuente = readFileSync(`${dirGuiones}c03-precios.mjs`, "utf8");

  assert.match(fuente, /Público General/);
  assert.match(fuente, /Residentes Compañía/);
  assert.match(fuente, /Residentes Graneros/);

  assert.match(fuente, /113\\\.000/);
  assert.match(fuente, /130\\\.000/);
  assert.match(fuente, /130\\\.000.*113\\\.000.*17\\\.000/s);

  assert.match(fuente, /158/);
  assert.match(fuente, /No aplica/);
  assert.doesNotMatch(fuente, /El sistema no le pone precio:[\\s\\S]*?\\$0/);

  assert.match(fuente, /Exportar CSV/);
  assert.match(fuente, /export=csv/);
  assert.match(fuente, /Métricas Generales/);
  assert.match(fuente, /Verificar Pagos/);
  assert.match(fuente, /Pendientes/);
  assert.match(fuente, /Aprobar/);
  assert.match(fuente, /Pagados/);
});
```

Verificación exacta:

```bash
cd /home/cesar/Dev/muni/.worktrees/vp-s57-20261102
node --test demo/entorno/guiones.test.mjs
```

Salida esperada:

```text
# tests ... 
# pass ...
# fail 0
```

Criterios de aceptación:

- El capítulo pulsa controles reales; no solo espera que existan.
- El descuento mostrado es `$17.000`.
- El hueco se distingue de `precio:null`.
- CSV, exportación de datos, métricas y aprobación de pago tienen comprobaciones explícitas.
- No se leen ni se imprimen credenciales del demo.

## Tarea 6: Verificación final

Ejecutar desde el worktree de implementación:

```bash
npm --prefix app run test:unit
npm --prefix app run test:reglas
npm --prefix app run build
npm --prefix seed test
cd /home/cesar/Dev/muni/.worktrees/vp-s57-20261102 && node --test demo/entorno/guiones.test.mjs
git diff --check
git status --short --untracked-files=all
```

Salida esperada:

- Todas las suites terminan con código `0`.
- El build informa 8 páginas generadas.
- Las pruebas del seed incluyen la matriz oficial y terminan sin fallos.
- Las pruebas del demo terminan con `fail 0`.
- `git diff --check` no imprime errores.
- El estado final contiene únicamente archivos de esta tarea y los cambios locales preexistentes conservados.

## Fuera de alcance

- `seed/lib/espejosPublicos.mjs` y sus pruebas.
- Cambios en ferias legacy.
- Proveedores externos de pago, SDKs, endpoints, webhooks o credenciales.
- Reglas Firestore, autenticación, autorizaciones, reservas y cupo diario.
- Cambios de despliegue, Coolify, ramas troncales o configuración de emuladores.
- Inventar precios para huecos de la imagen.
- Convertir `precio:null` en precio cero.
- Reescribir los cambios locales ajenos ya presentes en el worktree.
- Leer, imprimir, copiar o resumir secretos, `.env`, llaves, certificados o archivos de credenciales.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. El repositorio está en `bugfix/minimax-cve-2026-10-27` y tiene cambios locales en `GestionPuestos.jsx`, `precioPuesto.js`, `asignacionMonto.test.js` y `seed/fixtures/matrizPreciosOficial.mjs`; deben conservarse.
- La matriz oficial ya está cargada en `seed/fixtures/matrizPreciosOficial.mjs:18-88` y se incorpora al seed en `seed/seed.mjs:274-286`.
- El contrato vigente conserva tres procedencias independientes: `Residentes Compañía`, `Residentes Graneros` y `Público General`. `seed/tests/matrizPreciosOficial.test.mjs:50-166` pasa actualmente: 19 pruebas.
- La matriz completa del motor ya está cubierta en `app/tests/unit/matrizPreciosOficialCompleta.test.js:51-104`.
- `reglasParaMatriz` ya elimina claves vacías mediante `sinClavesVacias` en `app/src/lib/precioDinamicoFeria.js:306-367`; `GestionFerias.jsx:923,2528` usa esa validación. No volver a implementar esta corrección.
- El drawer bloquea puestos sin precio en `GestionPuestos.jsx:318-352` y muestra `No aplica` mediante `precioPuesto.js:84-121`.
- El guardado real todavía calcula montos con `precioPuestoConfigurado`, que convierte `precio:null` en `0`, en `GestionPuestos.jsx:1449-1524`. Por tanto, una llamada directa a `handleSaveVenta` aún puede llegar a `updatePuesto` o `registrarVentasConCupo` con una venta gratuita.
- La prueba de procedencia en `app/tests/unit/gestionPuestosRender.test.js:96-139` solo renderiza dos estados separados; no pulsa el botón, no comprueba actualización de estado y no comprueba el objeto enviado a `onSave`.
- `seed/lib/espejosPublicos.mjs:17-50` contiene cambios de publicación legacy ajenos a esta tarea. Debe quedar fuera del diff.
- El demo está en el worktree existente `/home/cesar/Dev/muni/.worktrees/vp-s57-20261102`. `demo/guiones/c03-precios.mjs:1-227` ya existe, pero:
  - muestra dos procedencias, no las tres;
  - afirma un descuento incorrecto de `$107.000`; la diferencia real es `$17.000`;
  - muestra `$0` para el hueco;
  - solo espera controles de CSV, agenda y métricas, pero no pulsa exportación ni confirma `Verificar Pagos`/`Aprobar`;
  - `demo/entorno/guiones.test.mjs:160-187` solo verifica texto fuente.
- El repositorio no contiene proveedor, endpoint ni SDK de pago externo. El flujo de pago existente es agenda de pagos, venta pendiente y `Verificar Pagos` → `Aprobar` en `Dashboard.jsx:2492-2528`.

## Patrones de diseño (Refactoring Guru)

**No**. Es configuración de datos, validación de un contrato existente y pruebas de UI; introducir un patrón no resuelve una complejidad presente.

## Cambios al plan

- Se corrige el plan anterior de dos procedencias a tres, porque el fixture actual conserva las tres columnas de la imagen y ya existen pruebas separadas para Compañía y Graneros.
- “Pago online” se concreta como el flujo existente y verificable de agenda, venta pendiente y aprobación desde `Verificar Pagos`. No se inventará una integración con proveedor externo ni se leerán credenciales inexistentes.

## Tarea 1: Conservar y verificar la matriz oficial

Archivos exactos:

- `seed/fixtures/matrizPreciosOficial.mjs`
- `seed/seed.mjs`
- `seed/tests/matrizPreciosOficial.test.mjs`
- `app/tests/unit/matrizPreciosOficialCompleta.test.js`

Qué cambiar:

- Conservar las tres constantes exactas:

```js
export const PROCEDENCIA_COMPANIA = "Residentes Compañía";
export const PROCEDENCIA_GRANEROS = "Residentes Graneros";
export const PROCEDENCIA_PUBLICO = "Público General";
```

- Cada fila debe producir tres reglas con `residencia` y `precio`; `precio: null` solo para Estacionamientos/Público General.
- No rellenar los huecos 158, 298, 568, 225, 381 ni 707.
- No modificar `seed/seed.mjs` salvo para mantener `datosMatrizOficial()` como fuente de la feria `Feria de precios oficial`.

Prueba TDD ya existente, que debe conservarse:

```js
it("en estacionamientos el público general no aplica: la regla existe y lo dice", () => {
  const resultado = precio("ESTACIONAMIENTOS", 1, PROCEDENCIA_PUBLICO);

  expect(resultado.aplica).toBe(false);
  expect(resultado.precio).toBe(null);
  expect(resultado.regla).toBeTruthy();
  expect(resultado.regla.residencia).toBe(PROCEDENCIA_PUBLICO);
});

it("los puestos que la imagen deja en hueco no tienen precio", () => {
  for (const [sector, numero] of [
    ["MOLINO SUR", 158],
    ["MOLINO SUR", 298],
    ["MOLINO SUR", 568],
    ["MOLINO NORTE", 225],
    ["MOLINO NORTE", 381],
    ["MOLINO NORTE", 707],
  ]) {
    for (const procedencia of [
      PROCEDENCIA_COMPANIA,
      PROCEDENCIA_GRANEROS,
      PROCEDENCIA_PUBLICO,
    ]) {
      const resultado = precio(sector, numero, procedencia);
      expect(resultado.aplica).toBe(false);
      expect(resultado.precio).toBe(0);
    }
  }
});
```

Verificación exacta:

```bash
cd seed && npx vitest run tests/matrizPreciosOficial.test.mjs
```

Salida esperada:

```text
Test Files  1 passed
Tests       19 passed
```

Criterios de aceptación:

- Las tres procedencias tienen pruebas independientes.
- `precio:null` conserva `regla` y devuelve `aplica:false`.
- Los huecos devuelven `regla:null`.
- `seed/lib/espejosPublicos.mjs` no aparece en `git diff`.

## Tarea 2: Conservar la matriz editable sin claves vacías

Archivos exactos:

- `app/src/lib/precioDinamicoFeria.js`
- `app/src/components/GestionFerias.jsx`
- `app/tests/unit/precioDinamicoFeria.test.js`

Qué cambiar:

- No introducir otra representación de reglas.
- `reglasParaMatriz` debe seguir produciendo una fila sin las claves `residencia` y `rubro` cuando ambas están vacías.
- El fragmento crítico debe conservar esta condición:

```js
if (valor === null || valor === undefined ||
    (typeof valor === "string" && valor.trim() === "")) {
  delete copia[propiedad];
}
```

- Una fila sin procedencia debe ser válida; una fila con `residencia: ""` o `rubro: ""` debe quedar normalizada antes de validar.

Prueba completa a conservar:

```js
it("la proyección a la matriz no deja categorías ni rubros vacíos", () => {
  const filas = reglasParaMatriz(
    [{ sector: "Molino", desde: 1, hasta: 50, precio: 40000 }],
    [],
  );

  expect(filas).toHaveLength(1);
  expect("residencia" in filas[0]).toBe(false);
  expect("rubro" in filas[0]).toBe(false);
  expect(validarReglasPrecios(filas)).toEqual({
    valido: true,
    errores: [],
  });
});

it("conserva el precio nulo de la regla que no aplica", () => {
  const filas = reglasParaMatriz(
    [{
      sector: "Estacionamientos",
      desde: 1,
      hasta: 1,
      residencia: "Público General",
      precio: null,
    }],
    [],
  );

  expect(filas[0].precio).toBe(null);
  expect(validarReglasPrecios(filas).valido).toBe(true);
});
```

Verificación exacta:

```bash
cd app && npx vitest run tests/unit/precioDinamicoFeria.test.js
```

Salida esperada:

```text
Test Files  1 passed
Tests       ... passed
```

Criterios de aceptación:

- El botón Guardar no queda deshabilitado por una clave vacía.
- `precio:null` no se transforma en `0`.
- No se modifica `GestionFerias` fuera de la preparación/validación de reglas.

## Tarea 3: Probar interacción real del selector de procedencia

Archivos exactos:

- `app/package.json`
- `app/package-lock.json`
- `app/tests/unit/gestionPuestosRender.test.js`

Qué cambiar:

- Añadir únicamente `react-test-renderer` en versión `19.2.0`, igual a la versión instalada de React.
- No añadir jsdom ni Testing Library.
- Sustituir la prueba estática que cuenta `{selectorProcedencia}` por una prueba con `react-test-renderer`.
- Montar `VentaDrawer` con `rubros: []`, dos reglas y `initialData.tipoProcedencia = "Residentes Compañía"`.
- Pulsar el botón `Público General`.
- Comprobar que el árbol actualizado contiene `$130.000`.
- Enviar el formulario y comprobar que `onSave` recibe `tipoProcedencia: "Público General"`.

Test completo:

```js
import { act, create } from "react-test-renderer";

const textoDelArbol = (nodo) => {
  if (nodo == null) return "";
  if (typeof nodo === "string" || typeof nodo === "number") return String(nodo);
  if (Array.isArray(nodo)) return nodo.map(textoDelArbol).join("");
  return textoDelArbol(nodo.children || []);
};

it("pulsa Público General, actualiza el precio y envía la procedencia", async () => {
  const onSave = vi.fn().mockResolvedValue(undefined);
  const feria = {
    tiposProcedencia: ["Residentes Compañía", "Residentes Graneros", "Público General"],
    rubros: [],
    precios: [
      {
        sector: "MOLINO SUR",
        desde: 1,
        hasta: 157,
        paridad: "todos",
        residencia: "Residentes Compañía",
        precio: 113000,
      },
      {
        sector: "MOLINO SUR",
        desde: 1,
        hasta: 157,
        paridad: "todos",
        residencia: "Público General",
        precio: 130000,
      },
    ],
    preciosRubros: [],
  };
  const puesto = {
    id: "molino_sur_1",
    numero: 1,
    sector: "MOLINO SUR",
    fila: 1,
    columna: 1,
    estado: "disponible",
  };

  let renderer;
  await act(async () => {
    renderer = create(React.createElement(VentaDrawer, {
      puestos: [puesto],
      onClose: vi.fn(),
      onSave,
      onRemovePuesto: vi.fn(),
      initialData: { tipoProcedencia: "Residentes Compañía" },
      esSobrescritura: false,
      preciosRango: feria.precios,
      rubros: [],
      tiposProcedencia: feria.tiposProcedencia,
      preciosRubros: [],
      sectores: ["MOLINO SUR"],
      feria,
      feriaId: "f1",
    }));
  });

  const publico = renderer.root.findAll(
    (nodo) => nodo.type === "button" &&
      nodo.props.children === "Público General",
  )[0];

  await act(async () => {
    publico.props.onClick();
  });

  expect(textoDelArbol(renderer.toJSON())).toContain("$130.000");

  const formulario = renderer.root.findByType("form");
  await act(async () => {
    await formulario.props.onSubmit({ preventDefault: vi.fn() });
  });

  expect(onSave).toHaveBeenCalledTimes(1);
  expect(onSave.mock.calls[0][1]).toMatchObject({
    tipoProcedencia: "Público General",
  });
});
```

Verificación exacta:

```bash
cd app && npm install --package-lock-only && npx vitest run tests/unit/gestionPuestosRender.test.js
```

Salida esperada:

```text
Test Files  1 passed
Tests       ... passed
```

Criterios de aceptación:

- La prueba falla si el selector solo aparece en el HTML pero no cambia estado.
- La prueba falla si el precio permanece en `$113.000`.
- La prueba falla si `onSave` recibe una procedencia distinta de `Público General`.
- Las tres opciones aparecen en la feria sin rubros.

## Tarea 4: Impedir cualquier guardado sin precio aplicable

Archivos exactos:

- `app/src/lib/precioPuesto.js`
- `app/src/components/GestionPuestos.jsx`
- `app/tests/unit/ventaSinPrecioGuardado.test.js` nuevo

Qué cambiar:

1. Añadir en `precioPuesto.js` una función pura con este contrato:

```js
export async function guardarVentaConPrecio({
  puestos = [],
  feria = {},
  venta = {},
  guardar,
}) {
  const resultados = puestos.map((puesto) =>
    resultadoPrecioPuesto(puesto, feria, venta)
  );

  if (resultados.some((resultado) => !resultado.aplica)) {
    return { guardado: false, resultados, precios: [] };
  }

  const precios = resultados.map((resultado) => resultado.precio);
  await guardar(precios, resultados);
  return { guardado: true, resultados, precios };
}
```

2. En `handleSaveVenta`, ejecutar esta validación antes de construir `ventaParaInterfaz`, `puestosVendidos`, `updatePuesto` o `registrarVentasConCupo`.

3. Mover el bloque de escritura existente al callback `guardar`.

4. Si `guardado:false`, mostrar el mensaje de precio no aplicable y retornar sin ejecutar ninguna escritura.

5. Usar `resultado.precios` en lugar de recalcular con `precioPuestoConfigurado`.

Test completo:

```js
import { describe, expect, it, vi } from "vitest";
import { guardarVentaConPrecio } from "../../src/lib/precioPuesto.js";

const FERIA = {
  precios: [
    {
      sector: "MOLINO SUR",
      desde: 1,
      hasta: 157,
      residencia: "Residentes Compañía",
      precio: 113000,
    },
    {
      sector: "ESTACIONAMIENTOS",
      desde: 1,
      hasta: 1,
      residencia: "Público General",
      precio: null,
    },
  ],
  preciosRubros: [],
};

describe("guardado de venta con precio aplicable", () => {
  it("no llama al guardado para un hueco", async () => {
    const guardar = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "p158", sector: "MOLINO SUR", numero: 158 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Residentes Compañía" },
      guardar,
    });

    expect(resultado.guardado).toBe(false);
    expect(resultado.resultados).toEqual([
      { aplica: false, precio: null, regla: null },
    ]);
    expect(guardar).not.toHaveBeenCalled();
  });

  it("no llama al guardado para una regla precio:null", async () => {
    const updatePuesto = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "e1", sector: "ESTACIONAMIENTOS", numero: 1 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Público General" },
      guardar: updatePuesto,
    });

    expect(resultado.guardado).toBe(false);
    expect(resultado.resultados[0]).toMatchObject({
      aplica: false,
      precio: null,
    });
    expect(updatePuesto).not.toHaveBeenCalled();
  });

  it("solo permite guardar cuando todos los puestos tienen precio", async () => {
    const guardar = vi.fn();

    const resultado = await guardarVentaConPrecio({
      puestos: [{ id: "p1", sector: "MOLINO SUR", numero: 1 }],
      feria: FERIA,
      venta: { tipoProcedencia: "Residentes Compañía" },
      guardar,
    });

    expect(resultado.guardado).toBe(true);
    expect(resultado.precios).toEqual([113000]);
    expect(guardar).toHaveBeenCalledOnce();
    expect(guardar).toHaveBeenCalledWith(
      [113000],
      [{ aplica: true, precio: 113000, regla: expect.any(Object), reglaIndex: expect.any(Number) }],
    );
  });
});
```

Añadir además una comprobación estructural en el mismo archivo:

```js
it("valida antes de las dos rutas de escritura", () => {
  const fuente = readFileSync(
    new URL("../../src/components/GestionPuestos.jsx", import.meta.url),
    "utf8",
  );
  const bloque = fuente.slice(
    fuente.indexOf("const handleSaveVenta"),
    fuente.indexOf("const handleSobrescribir"),
  );

  expect(bloque.indexOf("guardarVentaConPrecio")).toBeGreaterThanOrEqual(0);
  expect(bloque.indexOf("guardarVentaConPrecio"))
    .toBeLessThan(bloque.indexOf("await updatePuesto"));
  expect(bloque.indexOf("guardarVentaConPrecio"))
    .toBeLessThan(bloque.indexOf("await registrarVentasConCupo"));
});
```

Verificación exacta:

```bash
cd app && npx vitest run tests/unit/ventaSinPrecioGuardado.test.js tests/unit/ventaSinPrecioBloqueada.test.js
```

Salida esperada:

```text
Test Files  2 passed
Tests       ... passed
```

Criterios de aceptación:

- Un hueco nunca produce `montoVenta: 0`.
- Estacionamientos/Público General muestra `No aplica`.
- `updatePuesto` y `registrarVentasConCupo` no son llamados si un solo puesto no aplica.
- La ruta válida conserva los montos exactos de la matriz.
- No se cambia el contrato de autorización, cupo o reservas.

## Tarea 5: Corregir y probar el capítulo de demostración

Worktree exacto:

`/home/cesar/Dev/muni/.worktrees/vp-s57-20261102`

Archivos exactos:

- `demo/guiones/c03-precios.mjs`
- `demo/entorno/guiones.test.mjs`
- `demo/guiones/curso.mjs`
- `seed/fixtures/matrizPreciosOficial.mjs` solo si el worktree del demo no tiene las tres procedencias

Qué cambiar:

- Mantener el capítulo como `03`, inmediatamente después de `c02-cambios`.
- Usar las tres columnas: `Residentes Compañía`, `Residentes Graneros`, `Público General`.
- Cambiar la escena de descuento a la operación exacta:

```text
Descuento efectivo: $130.000 - $113.000 = $17.000
```

- Pulsar realmente `Residentes Compañía` y `Público General`, comprobando `$113.000` y `$130.000`.
- Para MOLINO SUR 158 comprobar `No aplica` y comprobar que no aparece `$0`.
- Mostrar MOLINO, ESTACIONAMIENTOS y AMBULANTES con `$43.000`, `$150.000` y `$12.000`.
- Ejecutar exportación real:
  - abrir Historial;
  - pulsar `Exportar CSV`;
  - esperar `Registrando exportación...` o el registro exitoso.
- Ejecutar exportación de datos:
  - abrir `Exportar Datos`;
  - pulsar el enlace `CSV`;
  - comprobar URL con `export=csv`.
- Ejecutar estadísticas:
  - abrir Dashboard;
  - comprobar `Métricas Generales`.
- Ejecutar pago existente:
  - abrir `Verificar Pagos`;
  - seleccionar `Pendientes`;
  - pulsar `Aprobar`;
  - seleccionar `Pagados`.

Pruebas completas que deben añadirse a `demo/entorno/guiones.test.mjs`:

```js
test("el capítulo de precios verifica interacción, descuento, exportaciones, métricas y pago", () => {
  const fuente = readFileSync(`${dirGuiones}c03-precios.mjs`, "utf8");

  assert.match(fuente, /Público General/);
  assert.match(fuente, /Residentes Compañía/);
  assert.match(fuente, /Residentes Graneros/);

  assert.match(fuente, /113\\\.000/);
  assert.match(fuente, /130\\\.000/);
  assert.match(fuente, /130\\\.000.*113\\\.000.*17\\\.000/s);

  assert.match(fuente, /158/);
  assert.match(fuente, /No aplica/);
  assert.doesNotMatch(fuente, /El sistema no le pone precio:[\\s\\S]*?\\$0/);

  assert.match(fuente, /Exportar CSV/);
  assert.match(fuente, /export=csv/);
  assert.match(fuente, /Métricas Generales/);
  assert.match(fuente, /Verificar Pagos/);
  assert.match(fuente, /Pendientes/);
  assert.match(fuente, /Aprobar/);
  assert.match(fuente, /Pagados/);
});
```

Verificación exacta:

```bash
cd /home/cesar/Dev/muni/.worktrees/vp-s57-20261102
node --test demo/entorno/guiones.test.mjs
```

Salida esperada:

```text
# tests ... 
# pass ...
# fail 0
```

Criterios de aceptación:

- El capítulo pulsa controles reales; no solo espera que existan.
- El descuento mostrado es `$17.000`.
- El hueco se distingue de `precio:null`.
- CSV, exportación de datos, métricas y aprobación de pago tienen comprobaciones explícitas.
- No se leen ni se imprimen credenciales del demo.

## Tarea 6: Verificación final

Ejecutar desde el worktree de implementación:

```bash
npm --prefix app run test:unit
npm --prefix app run test:reglas
npm --prefix app run build
npm --prefix seed test
cd /home/cesar/Dev/muni/.worktrees/vp-s57-20261102 && node --test demo/entorno/guiones.test.mjs
git diff --check
git status --short --untracked-files=all
```

Salida esperada:

- Todas las suites terminan con código `0`.
- El build informa 8 páginas generadas.
- Las pruebas del seed incluyen la matriz oficial y terminan sin fallos.
- Las pruebas del demo terminan con `fail 0`.
- `git diff --check` no imprime errores.
- El estado final contiene únicamente archivos de esta tarea y los cambios locales preexistentes conservados.

## Fuera de alcance

- `seed/lib/espejosPublicos.mjs` y sus pruebas.
- Cambios en ferias legacy.
- Proveedores externos de pago, SDKs, endpoints, webhooks o credenciales.
- Reglas Firestore, autenticación, autorizaciones, reservas y cupo diario.
- Cambios de despliegue, Coolify, ramas troncales o configuración de emuladores.
- Inventar precios para huecos de la imagen.
- Convertir `precio:null` en precio cero.
- Reescribir los cambios locales ajenos ya presentes en el worktree.
- Leer, imprimir, copiar o resumir secretos, `.env`, llaves, certificados o archivos de credenciales.

PLAN_LISTO
