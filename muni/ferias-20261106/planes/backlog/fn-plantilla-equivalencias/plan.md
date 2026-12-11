# Plan: copiar `equivalenciasProcedencia` al crear una feria desde otra o desde una plantilla (P1-3)

## Diagnóstico
- `app/src/lib/plantillaFeria.js:155-171` (copia byte a byte en `app/functions/compartido/plantillaFeria.js`): `plantillaDesdeFeria` arma el contenido con una lista blanca que no incluye `equivalenciasProcedencia`.
- `app/src/lib/plantillaFeria.js:215-231`: `construirFeriaDesdePlantilla` arma la feria nueva con otra lista blanca, que tampoco la incluye.
- `app/functions/src/plantillas/crearFeriaDesdePlantilla.js:66-87`: el handler escribe `documento = { ...construccion.feria }`. Lo que salga del núcleo llega solo a Firestore, así que el handler no cambia.
- `app/functions/src/plantillas/guardarPlantilla.js:54`: guardar una plantilla usa el mismo `plantillaDesdeFeria`. Con el cambio, la plantilla también guarda las equivalencias y el origen «plantilla» las hereda.
- `app/src/lib/equivalenciasProcedencia.js:33-72`: `validarEquivalenciasProcedencia(entrada, feria)` devuelve `equivalencias` ya normalizada y solo con los pares válidos (cada error hace `continue`). Con más de `MAX_EQUIVALENCIAS` (`:39`) o con una entrada que no es tabla (`:37`) devuelve `{}`. Esto es justo el filtro «solo las equivalencias cuya categoría existe en la matriz».
- `app/functions/src/equivalencias/guardarEquivalencias.js:28`: el campo en Firestore se llama `equivalenciasProcedencia`.
- `app/functions/scripts/copiarCompartido.mjs:12`: `ENTRADAS` ya incluye `equivalenciasProcedencia.js` y `plantillaFeria.js`, y el cierre de imports no cambia. Hay que correr `npm run copiar-compartido`.
- `app/src/lib/configuracionFeria.js:24,165`: las categorías de la matriz (`residencia`, etc.) tienen que estar en `tiposProcedencia`. Los fixtures de los tests lo respetan.
- Tests existentes que fijan las claves exactas: `app/tests/unit/plantillaFeria.test.js:56-60,106-109` y `app/functions/tests/integracion/plantillas.test.js:9` (`CLAVES_FERIA`). Sus orígenes no traen equivalencias. Como la clave se agrega **solo si hay alguna válida**, esos tests no cambian.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: se agrega un campo a una lista blanca existente y se valida con un validador puro que ya existe. No hay tres variantes ni acoplamiento que resolver.

## Tarea 1: núcleo de la copia (`plantillaFeria.js`) y su copia compartida
Archivos: `app/src/lib/plantillaFeria.js`, luego `cd app/functions && npm run copiar-compartido`, que regenera `app/functions/compartido/plantillaFeria.js`. Test nuevo: `app/functions/tests/unit/plantillasEquivalencias.test.js`.

Contrato:
- `import { validarEquivalenciasProcedencia } from "./equivalenciasProcedencia.js";` (import relativo y puro, permitido por `copiarCompartido.mjs`).
- `export function equivalenciasCopiables(tabla, matriz)`: si `tabla` no es un objeto plano, devuelve `{}`. Si lo es, devuelve un objeto nuevo con `validarEquivalenciasProcedencia(tabla, { precios: matriz?.precios, preciosRubros: matriz?.preciosRubros, tiposProcedencia: matriz?.tiposProcedencia }).equivalencias`. Nunca lanza y nunca invalida la copia (falla segura: lo que no valida no se copia).
- En `plantillaDesdeFeria`, después de armar `contenido`: `const eq = equivalenciasCopiables(fuente.equivalenciasProcedencia, contenido); if (Object.keys(eq).length > 0) contenido.equivalenciasProcedencia = eq;`.
- En `construirFeriaDesdePlantilla`, después de armar `feria` y antes de `validarConfiguracionFeria`: lo mismo con `contenido.equivalenciasProcedencia` contra `feria`, que tiene la matriz **copiada**.
- Actualizar el JSDoc de la lista blanca (`:129-133`): «equivalenciasProcedencia (solo las válidas contra la matriz copiada; ausente si no queda ninguna)».

Test (escrito primero, completo):
```js
// app/functions/tests/unit/plantillasEquivalencias.test.js — aceptación fn-plantilla-equivalencias T1; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { plantillaDesdeFeria, construirFeriaDesdePlantilla, equivalenciasCopiables } from "../../compartido/plantillaFeria.js";
import { MAX_EQUIVALENCIAS } from "../../compartido/equivalenciasProcedencia.js";

const MATRIZ = {
  tiposProcedencia: ["Residentes Graneros", "Público General", "Otra Comuna"],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 10, residencia: "Residentes Graneros", precio: 5000 },
    { sector: "Sector Molino", desde: 1, hasta: 10, residencia: "Público General", precio: 8000 },
  ],
  preciosRubros: [],
};
const FERIA = {
  nombre: "Feria 8 de Diciembre 2026", ubicacion: "Plaza", limiteDiario: 50, activa: true, municipioId: "graneros",
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }], rubros: ["Bazar"], agendaPagos: [],
  ...MATRIZ,
  equivalenciasProcedencia: { "Otra Comuna": "Público General" },
};
const FECHAS = { fechaInicio: "2026-12-07", fechaFin: "2026-12-10" };
const OPCIONES = { nombre: "Feria de Verano", fechaInicio: "2027-03-07" };
const CLAVES_SIN_EQUIVALENCIAS = [
  "activa", "agendaPagos", "descripcion", "fechaFin", "fechaInicio", "fechaLlegada", "limiteDiario", "nombre",
  "normasComprobante", "precios", "preciosRubros", "rubros", "sectores", "tiposProcedencia", "ubicacion",
];

describe("equivalenciasCopiables", () => {
  it("deja solo las equivalencias cuya categoría existe en la matriz, normalizadas", () => {
    expect(equivalenciasCopiables({
      " Otra Comuna ": "público general",
      Forastero: "Categoría Borrada",
      "Residentes Graneros": "Público General",
      "<script>": "Público General",
      Vecino: 42,
    }, MATRIZ)).toEqual({ "Otra Comuna": "Público General" });
  });
  it("sin tabla, con algo que no es tabla o con una matriz sin categorías: ninguna", () => {
    for (const tabla of [undefined, null, "Otra Comuna", ["Otra Comuna"], {}]) {
      expect(equivalenciasCopiables(tabla, MATRIZ), JSON.stringify(tabla)).toEqual({});
    }
    const sinCategorias = { ...MATRIZ, precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }] };
    expect(equivalenciasCopiables({ "Otra Comuna": "Público General" }, sinCategorias)).toEqual({});
  });
  it(`más de ${MAX_EQUIVALENCIAS} equivalencias: ninguna (falla segura)`, () => {
    const muchas = Object.fromEntries(Array.from({ length: MAX_EQUIVALENCIAS + 1 }, (_, i) => [`Comuna ${i + 1}`, "Público General"]));
    expect(equivalenciasCopiables(muchas, MATRIZ)).toEqual({});
  });
  it("no comparte referencias con la tabla de origen", () => {
    const tabla = { "Otra Comuna": "Público General" };
    const copia = equivalenciasCopiables(tabla, MATRIZ);
    copia["Otra Comuna"] = "Residentes Graneros";
    expect(tabla["Otra Comuna"]).toBe("Público General");
  });
});

describe("plantillaDesdeFeria", () => {
  it("la plantilla lleva las equivalencias válidas contra la matriz de la feria de origen", () => {
    const r = plantillaDesdeFeria({ ...FERIA, equivalenciasProcedencia: { "Otra Comuna": "Público General", Forastero: "Inexistente" } }, FECHAS);
    expect(r.valido).toBe(true);
    expect(r.contenido.equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
  });
  it("sin equivalencias válidas la plantilla no lleva la clave (formato anterior intacto)", () => {
    for (const equivalenciasProcedencia of [undefined, {}, { Forastero: "Inexistente" }]) {
      const { contenido } = plantillaDesdeFeria({ ...FERIA, equivalenciasProcedencia }, FECHAS);
      expect(Object.hasOwn(contenido, "equivalenciasProcedencia"), JSON.stringify(equivalenciasProcedencia)).toBe(false);
    }
  });
});

describe("construirFeriaDesdePlantilla", () => {
  it("la feria nueva copia las equivalencias de la plantilla, sin compartir referencias", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, FECHAS);
    const r = construirFeriaDesdePlantilla(contenido, OPCIONES);
    expect(r.valido).toBe(true);
    expect(r.feria.equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
    r.feria.equivalenciasProcedencia["Otra Comuna"] = "X";
    expect(contenido.equivalenciasProcedencia["Otra Comuna"]).toBe("Público General");
  });
  it("vuelve a validar contra la matriz COPIADA: una categoría que ya no está pierde su equivalencia", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, FECHAS);
    const soloResidentes = {
      ...contenido,
      precios: [contenido.precios[0]],
      equivalenciasProcedencia: { "Otra Comuna": "Público General", Forastero: "Residentes Graneros" },
    };
    const r = construirFeriaDesdePlantilla(soloResidentes, OPCIONES);
    expect(r.valido).toBe(true);
    expect(r.feria.equivalenciasProcedencia).toEqual({ Forastero: "Residentes Graneros" });
  });
  it("una tabla dañada en la plantilla no impide la copia: la feria nace sin equivalencias", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, FECHAS);
    for (const equivalenciasProcedencia of ["texto", ["Otra Comuna"], { "Otra Comuna": "Inexistente" }]) {
      const r = construirFeriaDesdePlantilla({ ...contenido, equivalenciasProcedencia }, OPCIONES);
      expect(r.valido, JSON.stringify(equivalenciasProcedencia)).toBe(true);
      expect(Object.hasOwn(r.feria, "equivalenciasProcedencia")).toBe(false);
    }
  });
  it("una plantilla anterior, sin equivalencias, crea la feria con las mismas claves de siempre", () => {
    const { contenido } = plantillaDesdeFeria({ ...FERIA, equivalenciasProcedencia: undefined }, FECHAS);
    const r = construirFeriaDesdePlantilla(contenido, OPCIONES);
    expect(r.valido).toBe(true);
    expect(Object.keys(r.feria).sort()).toEqual(CLAVES_SIN_EQUIVALENCIAS);
  });
});
```

Verificación:
- Rojo antes del código: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fn-plantilla-equivalencias 1 --rojo 'cd app/functions && npx vitest run tests/unit/plantillasEquivalencias.test.js'` (falla porque `equivalenciasCopiables` no existe).
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fn-plantilla-equivalencias 1 'cd app/functions && npm run verificar-compartido && npx vitest run tests/unit && cd .. && npx vitest run tests/unit/plantillaFeria.test.js tests/unit/equivalenciasProcedencia.test.js'`. Salida esperada: «functions/compartido coincide con src/lib.» y todos los tests en verde.

Criterios de aceptación: `src/lib` y `functions/compartido` quedan idénticos (sha256). La clave aparece solo si queda al menos una equivalencia válida. `app/tests/unit/plantillaFeria.test.js` pasa sin tocarlo. `crearFeriaDesdePlantilla.js` y `guardarPlantilla.js` no se modifican.

## Tarea 2: integración con el emulador (handler real, Admin SDK)
Archivo nuevo: `app/functions/tests/integracion/plantillasEquivalencias.test.js`. No hay código de producción nuevo: esta tarea prueba que el handler escribe lo que construye el núcleo.

```js
// app/functions/tests/integracion/plantillasEquivalencias.test.js — aceptación fn-plantilla-equivalencias T2; no modificar sin el arquitecto.
import { describe, it, expect, beforeEach } from "vitest";
import { Timestamp, FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, limpiarFirestore, sembrar, leer, peticion } from "./entorno.js";
import { crearGuardarPlantilla } from "../../src/plantillas/guardarPlantilla.js";
import { crearCrearFeriaDesdePlantilla } from "../../src/plantillas/crearFeriaDesdePlantilla.js";

const dia = (a, m, d) => Timestamp.fromDate(new Date(Date.UTC(a, m - 1, d, 15)));
const ORIGEN = {
  nombre: "Feria 8 de Diciembre 2026", descripcion: "", ubicacion: "Plaza", limiteDiario: 50, activa: true, municipioId: "graneros",
  fechaInicio: dia(2026, 12, 7), fechaFin: dia(2026, 12, 10), fechaLlegada: null, tarifaVersion: 5,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }], rubros: ["Bazar"],
  tiposProcedencia: ["Residentes Graneros", "Público General", "Otra Comuna"],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 10, residencia: "Residentes Graneros", precio: 5000 },
    { sector: "Sector Molino", desde: 1, hasta: 10, residencia: "Público General", precio: 8000 },
  ],
  preciosRubros: [], agendaPagos: [], normasComprobante: "",
  equivalenciasProcedencia: { "Otra Comuna": "Público General", Forastero: "Categoría Borrada" },
};
const GESTOR = { uid: "gestor", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "graneros", nombre: "Gestora", email: "gestor@prueba.invalid" };
function manejadores() {
  const log = { info() {}, warn() {}, error() {} };
  const deps = { db, FieldValue, HttpsError, log, opciones: () => ({ exigirMfa: true, exigirAppCheck: true }) };
  return { guardar: crearGuardarPlantilla(deps), crear: crearCrearFeriaDesdePlantilla(deps) };
}
const crearDesde = (origen, idempotencyKey) => ({ origen, nombre: "Feria de Verano", fechaInicio: "2027-03-07", idempotencyKey });

describe("equivalencias de procedencia al copiar una feria (emulador)", () => {
  beforeEach(async () => {
    await limpiarFirestore();
    await sembrar({ "ferias/origen": ORIGEN, "usuarios/gestor": GESTOR });
  });

  it("duplicar una feria copia solo las equivalencias cuya categoría está en la matriz copiada", async () => {
    const r = await manejadores().crear(peticion({ uid: "gestor", data: crearDesde({ tipo: "feria", id: "origen" }, "clave-equiv-000000000001") }));
    const nueva = await leer(`ferias/${r.feriaId}`);
    expect(nueva.equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
    expect(nueva.precios).toEqual(ORIGEN.precios);
    expect((await leer("ferias/origen")).equivalenciasProcedencia).toEqual(ORIGEN.equivalenciasProcedencia);
  });

  it("la plantilla guarda las equivalencias válidas y la feria creada desde ella las hereda", async () => {
    const { guardar, crear } = manejadores();
    const g = await guardar(peticion({ uid: "gestor", data: { feriaId: "origen", nombre: "Base diciembre", idempotencyKey: "clave-equiv-guardar-0001" } }));
    expect((await leer(`plantillas_feria/${g.plantillaId}`)).contenido.equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
    const r = await crear(peticion({ uid: "gestor", data: crearDesde({ tipo: "plantilla", id: g.plantillaId }, "clave-equiv-000000000002") }));
    expect((await leer(`ferias/${r.feriaId}`)).equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
  });

  it("una plantilla con una equivalencia a una categoría ausente de su matriz no la traspasa", async () => {
    const { guardar, crear } = manejadores();
    const g = await guardar(peticion({ uid: "gestor", data: { feriaId: "origen", nombre: "Base", idempotencyKey: "clave-equiv-guardar-0002" } }));
    const ruta = `plantillas_feria/${g.plantillaId}`;
    const p = await leer(ruta);
    await db.doc(ruta).update({
      "contenido.precios": [p.contenido.precios[0]],
      "contenido.equivalenciasProcedencia": { "Otra Comuna": "Público General", Forastero: "Residentes Graneros" },
    });
    const r = await crear(peticion({ uid: "gestor", data: crearDesde({ tipo: "plantilla", id: g.plantillaId }, "clave-equiv-000000000003") }));
    expect((await leer(`ferias/${r.feriaId}`)).equivalenciasProcedencia).toEqual({ Forastero: "Residentes Graneros" });
  });

  it("una feria de origen sin equivalencias crea la nueva sin la clave", async () => {
    await db.doc("ferias/origen").update({ equivalenciasProcedencia: FieldValue.delete() });
    const r = await manejadores().crear(peticion({ uid: "gestor", data: crearDesde({ tipo: "feria", id: "origen" }, "clave-equiv-000000000004") }));
    expect(Object.hasOwn(await leer(`ferias/${r.feriaId}`), "equivalenciasProcedencia")).toBe(false);
  });
});
```

Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fn-plantilla-equivalencias 2 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "cd functions && npx vitest run tests/integracion/plantillas --no-file-parallelism"'`. Ese filtro corre `plantillas.test.js` y `plantillasEquivalencias.test.js`, y se esperan los dos en verde.
- Si el 8385 (u otro puerto) está ocupado: desde `app/` correr `node ../scripts/ci/puertosLibres.mjs` antes del comando y `git checkout -- firebase.test.json` al terminar. **Ese JSON reescrito no se commitea.**

Criterios de aceptación: los 4 casos pasan contra el emulador. El primer test de `plantillas.test.js` (`CLAVES_FERIA`) sigue en verde sin cambios.

## Tarea final
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fn-plantilla-equivalencias final 'cd app/functions && npm run verificar-compartido && npm run test:unit && cd .. && npm run test:unit'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fn-plantilla-equivalencias final 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "npm --prefix functions run test:integracion"'` (misma nota de `puertosLibres.mjs`).
- `git status --porcelain` vacío al terminar: `app/firebase.test.json` restaurado.

## Fuera de alcance
- Mostrar las equivalencias en la vista previa de `CopiarFeria.jsx` / `resumenCopia` (el test `resumenCopia` usa `toEqual`).
- Registrar en la bitácora cuántas equivalencias se copiaron.
- Copiar `citasPago` (P2-1) y cambiar las reglas de Firestore (todo se escribe con Admin SDK).
- Rellenar las ferias ya creadas sin equivalencias: se hace con «Equivalencias» en Gestión de ferias.

PLAN_LISTO
