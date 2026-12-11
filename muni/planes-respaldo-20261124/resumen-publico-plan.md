# Plan — resumen-publico: bajar las lecturas del resumen público sin cambiar lo publicado

Repo: venta-puestos (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/vp-resumen-publico`, rama
`bugfix/claude-resumen-publico-20261127` (base develop 83a742a5 + 4a703f87). Todos los comandos se corren desde la raíz
del worktree. Toca Cloud Functions: el despliegue requiere `DEPLOY_FUNCTIONS=true` (`.github/workflows/ci-cd.yml:794-795`).

## Diagnóstico

- `app/functions/src/publico/resumen.js:142-150`: `recalcularResumen` lee siempre la feria, el espejo, TODOS los puestos
  vendidos (`where estado==vendido`), TODOS los extras y el contador, y luego 2 documentos en la transacción
  (`:198`). Costo = `6 + vendidos + max(1, extras)` lecturas facturables.
- `app/functions/src/index.js:230-236` (`recalcularPorCambio`) y `:239-259` (`resumenPorPuesto/Extra/Feria/Espejo/Contador`):
  cada documento escrito que toca `estado|sector|venta.giro` recalcula entero. `registrarVenta`
  (`app/functions/src/venta/registrarVenta.js:100-101,165`) escribe los N puestos de una venta en UN commit, así que
  una venta de N puestos = N recálculos completos.
- `app/functions/src/index.js:261-269` (`resumenProgramado`): cada 10 minutos recalcula entera TODA feria activa,
  cambie o no.

**Medido (reproducido):**
1. Firestore falso que cuenta lecturas (`node` sobre `recalcularResumen`, script de medición del arquitecto):
   500 vendidos → 506 lecturas por recálculo; venta de 10 puestos = 5.060; programado = 72.864/día por feria
   (144 pasadas). Con 20 extras: 525 / 5.250 / 75.600. Confirma la estimación de la auditoría (~72.000/día).
2. Emulador de Firestore con un `db` contador (los tests de este plan, corridos con una implementación de
   referencia y luego revertidos): 310 vendidos, venta de 10 puestos → **hoy 3.160 lecturas, con el reclamo 354-356**
   (4 corridas, estable); pasada del programado con 300 vendidos → **hoy 306, sin cambios 8**.

**Elección del arreglo** (orden de menor riesgo; (c) descartado porque (a)+(b) bastan y no tocan la venta):
- **(b) coalescer los disparadores con un reclamo** (Tarea 1). El evento trae la marca exacta del commit
  (`evento.data.after.updateTime`). Un cambio está *cubierto* si el resumen publicado tiene `calculadoDesde` (el
  `readTime` más antiguo de sus lecturas) **posterior** a esa marca, o si hay un reclamo (`reclamadoEn`, serverTimestamp
  del commit del reclamo) **posterior** a esa marca: quien reclamó lee después de reclamar, así que ve el cambio.
  Si no está cubierto, el disparador toma el reclamo y recalcula. Exacto (solo se omite lo que otro cálculo ya ve) e
  idempotente (el recálculo es el mismo de hoy). Un borrado no trae marca → recalcula siempre. Si la transacción del
  reclamo falla → recalcula igual (de más es seguro). Ganancia: venta de N puestos = 1 recálculo + (N-1)×2 lecturas.
- **(a) el programado salta ferias sin cambios** (Tarea 2). El recálculo deja en un control privado la *huella* de lo
  leído (conteos y existencia de espejo/contador, y su `calculadoDesde`). El programado lee 5 documentos (resumen,
  control, feria, espejo, contador) + 3 conteos por agregación (1 lectura c/u hasta 1.000 entradas) y recalcula si:
  no hay resumen, cambió `VERSION_RESUMEN`, no hay huella o está desfasada, hay un reclamo posterior al cálculo (el que
  reclamó falló), feria/espejo/contador tienen `updateTime` ≥ `calculadoDesde` o aparecieron/desaparecieron, algún
  conteo difiere, o pasó `PERIODO_COMPLETO_MS` (60 min) desde el cálculo. Si no, solo refresca `actualizadoEn`
  (`update`, que nunca resucita un resumen borrado): la web municipal (paginaweb-graneros, `feria-en-vivo.js:567-585`)
  muestra «Actualizado hace…» con ese campo y hoy nunca pasa de ~10 min.
- Estimación por feria con 500 vendidos: programado 72.900/día → ~13.300/día (144×8 + 24 completos×~507, −82 %);
  venta de 10 puestos 5.060 → ~545 (−89 %).

**Lo que NO detecta la huella** (lo cubre el recálculo completo cada 60 min): un disparador PERDIDO de un cambio de
`venta.giro` o `sector` en un puesto ya vendido, o una venta y una anulación perdidas que se compensan en el conteo.
Hoy ese caso se corrige en ≤10 min; con el plan, en ≤60 min. Decisión de César (ver «Fuera de alcance»).

**Control privado:** `ferias/{feriaId}/internos/resumen` (`reclamadoEn`, `huella`, `calculadoDesde`). No está bajo
`publico/` y no tiene regla propia: lo cierra `match /{document=**} { allow read, write: if false; }`
(`app/firestore.rules:2161`). Solo agregados, ningún dato de personas.

**Tests preexistentes que fijan este comportamiento (grep hecho; NINGUNO cambia):**
- `app/functions/tests/unit/resumenDisparadores.test.js`: mockea `recalcularResumen` y llama
  `resumenPorContador.run/resumenPorEspejo.run` con eventos SIN `updateTime` → con el plan no hay marca, no se reclama
  (no se toca Firestore) y se recalcula igual: sigue verde sin cambios. Importa `debeRecalcular` de `resumen.js`
  (se mantiene exportado). Fija `retry:false`, `maxInstances:10`, regiones y `every 10 minutes`: no se tocan.
- `app/functions/tests/unit/resumenRecalculo.test.js`: Firestore falso; el test 2 consume 5 marcas en las 5 lecturas
  del `Promise.all` → NO agregar lecturas antes de la transacción. El `tx.set` extra al control usa `ref.ruta` del
  falso: compatible. Sin cambios.
- `app/functions/tests/integracion/resumenPublico.test.js` (incl. `dbEnElPasado`, 5b y 7 con `db` envuelto que solo
  expone `doc/collection/runTransaction`): `recalcularResumen` no usa `db.getAll` ni `count()` → compatible. Sin cambios.
- `app/tests/reglas/resumenPublico.rules.test.js`: sin cambios (no se tocan reglas).
- `app/tests/unit/indexFunciones.test.js:24` prohíbe `retry: true` en `index.js`; `app/functions/tests/unit/autorizacionGuardia.test.js:11`
  exige `autorizar()` a todo archivo con `export function crear[A-Z]…`: **no nombrar nada `crear*` en `resumen.js`**;
  `guardiaEmulador.test.js:50` lee `index.js` (sin impacto).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son dos guardas (`atenderCambio` delante del recálculo en los
disparadores y `revisarResumen` en el programado) con un solo cliente cada una; se evaluó Proxy
(https://refactoring.guru/es/design-patterns/proxy) y su regla de conveniencia dice «Aplica Proxy sólo si se cumple
alguna de las 6 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama
condicional basta (introducir el patrón sin casos reales es sobreingeniería).» Funciones con dependencias inyectadas
(`recalcular`) bastan.

## Tarea 1 — Un recálculo por venta: el reclamo en los disparadores

Constructor: sonnet

**Archivos a tocar:** `app/functions/src/publico/resumen.js`, `app/functions/src/index.js`; tests nuevos
`app/functions/tests/unit/resumenReclamo.test.js`, `app/functions/tests/integracion/lecturasContadas.js` (helper, no es
test), `app/functions/tests/integracion/resumenCostoDisparadores.test.js`, `app/tests/reglas/resumenControl.rules.test.js`.

**Qué construir** (la referencia exacta está en el Anexo, hunks marcados «Tarea 1»):
1. En `resumen.js`: `export const rutaControl = (feriaId) => "ferias/" + feriaId + "/internos/resumen"` (o template literal, como `rutaResumen`);
   `export function marcaDelCambio(evento)` → `evento.data.after.updateTime` si el documento existe y la marca tiene
   `toMillis`, si no `null`; `export async function reclamarRecalculo(db, feriaId, marcaCambio)` → transacción con
   `tx.getAll(resumen, control)`: `false` si `compararMarcas(resumen.calculadoDesde, marca) > 0` o
   `compararMarcas(control.reclamadoEn, marca) > 0`; si no, `tx.set(control, { reclamadoEn: FieldValue.serverTimestamp() }, { merge: true })`
   y `true`; cualquier error de la transacción → `true`. `export async function atenderCambio({ db, evento, campos, recalcular })`
   → `{accion:"sin_cambio"}` si `debeRecalcular` dice que no (sin tocar `db`); `{accion:"cubierto"}` si hay marca y
   `reclamarRecalculo` devuelve `false`; si no `{accion:"recalculado", resultado: await recalcular(feriaId)}`.
   Usar el `compararMarcas` existente (precisión de nanosegundos) y comparación ESTRICTA (`> 0`).
2. En `index.js`: `recalcularPorCambio(campos)` pasa a `atenderCambio({ db, evento, campos, recalcular: recalcularYRegistrar })`.
   `recalcular` se inyecta (NO llamar a `recalcularResumen` desde dentro de `resumen.js` en `atenderCambio`): así
   `resumenDisparadores.test.js`, que mockea el export `recalcularResumen`, sigue viendo la llamada. Quitar `datosDe` y el
   import de `debeRecalcular` de `index.js` si quedan sin uso (siguen exportados en `resumen.js`). Actualizar el
   comentario de bloque `index.js:200-207` (los disparadores coalescen por reclamo).
3. Reglas: NO se tocan; el test de reglas es un guardia de regresión (pasa ya hoy por el `match /{document=**}` final).

**Tests de aceptación (completos):**

`app/functions/tests/unit/resumenReclamo.test.js`
```js
// app/functions/tests/unit/resumenReclamo.test.js — cuándo un disparador del resumen recalcula.
//
// Sin emulador: la marca del cambio, las decisiones de `atenderCambio` que no
// tocan Firestore y la regla «si el reclamo falla, se recalcula» (recalcular
// de más es seguro; de menos, no). El ahorro medido está en
// tests/integracion/resumenCostoDisparadores.test.js.
import { describe, it, expect, vi } from "vitest";
import { Timestamp } from "firebase-admin/firestore";
import {
  marcaDelCambio, atenderCambio, reclamarRecalculo, CAMPOS_PUESTO,
} from "../../src/publico/resumen.js";

const vendido = { estado: "vendido", sector: "A", venta: { giro: "Bazar" } };
const snap = (datos, updateTime) => ({ exists: datos !== null, data: () => datos ?? undefined, updateTime });
const evento = (antes, despues, updateTime) => ({
  params: { feriaId: "f1" },
  data: { before: snap(antes), after: snap(despues, updateTime) },
});
/** Un `db` que falla si alguien lo toca. */
const dbIntocable = new Proxy({}, { get: (_o, clave) => { throw new Error(`db.${String(clave)} no debía usarse`); } });

describe("la marca del cambio", () => {
  it("es el updateTime del documento escrito", () => {
    const marca = Timestamp.fromMillis(1234);
    expect(marcaDelCambio(evento(null, vendido, marca))).toBe(marca);
  });

  it("un borrado no trae marca", () => {
    expect(marcaDelCambio(evento(vendido, null, undefined))).toBeNull();
  });

  it("sin updateTime (o uno que no es Timestamp) no hay marca", () => {
    expect(marcaDelCambio(evento(null, vendido, undefined))).toBeNull();
    expect(marcaDelCambio(evento(null, vendido, "2026-11-27T12:00:00Z"))).toBeNull();
    expect(marcaDelCambio(undefined)).toBeNull();
  });
});

describe("atenderCambio sin tocar Firestore", () => {
  it("un cambio ajeno al resumen no recalcula ni lee", async () => {
    const recalcular = vi.fn();
    const despues = { ...vendido, venta: { giro: "Bazar", montoVenta: 9 } };
    const r = await atenderCambio({ db: dbIntocable, evento: evento(vendido, despues, Timestamp.fromMillis(1)), campos: CAMPOS_PUESTO, recalcular });
    expect(r.accion).toBe("sin_cambio");
    expect(recalcular).not.toHaveBeenCalled();
  });

  it("sin marca (un borrado) recalcula directo, sin reclamo", async () => {
    const recalcular = vi.fn(async () => "hecho");
    const r = await atenderCambio({ db: dbIntocable, evento: evento(vendido, null, undefined), campos: CAMPOS_PUESTO, recalcular });
    expect(r).toEqual({ accion: "recalculado", resultado: "hecho" });
    expect(recalcular).toHaveBeenCalledTimes(1);
    expect(recalcular).toHaveBeenCalledWith("f1");
  });
});

describe("el reclamo", () => {
  it("si la transacción del reclamo falla, recalcula igual", async () => {
    const db = {
      doc: (ruta) => ({ ruta }),
      runTransaction: async () => { throw new Error("contención"); },
    };
    expect(await reclamarRecalculo(db, "f1", Timestamp.fromMillis(1))).toBe(true);
  });

  it("si el reclamo falla, atenderCambio recalcula", async () => {
    const db = { doc: (ruta) => ({ ruta }), runTransaction: async () => { throw new Error("contención"); } };
    const recalcular = vi.fn(async () => null);
    const r = await atenderCambio({ db, evento: evento(null, vendido, Timestamp.fromMillis(1)), campos: CAMPOS_PUESTO, recalcular });
    expect(r.accion).toBe("recalculado");
    expect(recalcular).toHaveBeenCalledTimes(1);
  });
});
```

`app/functions/tests/integracion/lecturasContadas.js` (helper compartido con la Tarea 2)
```js
// app/functions/tests/integracion/lecturasContadas.js — lo común de los tests de costo del resumen.
//
// Un `db` que CUENTA las lecturas facturables de Firestore (1 por documento
// devuelto, mínimo 1 por consulta, 1 por agregación) y la feria sembrada con
// la que se miden: `PREVIOS` puestos vendidos, un extra libre, espejo y contador.
import { db, FERIA, sembrar } from "./entorno.js";
import { recalcularResumen, rutaControl } from "../../src/publico/resumen.js";

export const RUTA = `ferias/${FERIA}`;
export const RESUMEN = `${RUTA}/publico/resumen`;
export const CONTROL = rutaControl(FERIA);
export const ESPEJO = `inscripciones_publicas/${FERIA}`;
export const CONTADOR = `${RUTA}/contadores/inscripciones`;
export const PREVIOS = 300;

export const puestoVendido = (sector = "A") => ({ sector, estado: "vendido", venta: { giro: "Bazar", rut: "12.345.678-5" } });
export const sinMarcasDeTiempo = (doc) => {
  const { calculadoDesde: _c, actualizadoEn: _a, ...resto } = doc ?? {};
  return resto;
};

/** Un `db` que cuenta lecturas facturables y los escaneos completos de `puestos`. */
export function contado(real = db) {
  const c = { lecturas: 0, escaneosPuestos: 0 };
  const consulta = (q, coleccion) => ({
    where: (...a) => consulta(q.where(...a), coleccion),
    select: (...a) => consulta(q.select(...a), coleccion),
    count: () => ({ get: async () => { c.lecturas += 1; return q.count().get(); } }),
    get: async () => {
      const snap = await q.get();
      c.lecturas += Math.max(1, snap.size);
      if (coleccion.endsWith("/puestos")) c.escaneosPuestos += 1;
      return snap;
    },
  });
  const doc = (ruta) => {
    const ref = real.doc(ruta);
    const leerReal = ref.get.bind(ref);
    ref.get = async () => { c.lecturas += 1; return leerReal(); };
    return ref;
  };
  c.db = {
    doc,
    collection: (coleccion) => consulta(real.collection(coleccion), coleccion),
    getAll: async (...refs) => { c.lecturas += refs.length; return real.getAll(...refs); },
    runTransaction: (fn, opciones) => real.runTransaction((tx) => fn({
      get: async (ref) => { c.lecturas += 1; return tx.get(ref); },
      getAll: async (...refs) => { c.lecturas += refs.length; return tx.getAll(...refs); },
      set: (...a) => tx.set(...a),
      update: (...a) => tx.update(...a),
      delete: (...a) => tx.delete(...a),
    }), opciones),
  };
  return c;
}

/** La feria con `PREVIOS` puestos vendidos, un extra libre, espejo y contador. */
export async function sembrarFeria() {
  const docs = {
    [RUTA]: { nombre: "Feria de prueba", activa: true, sectores: [{ nombre: "A", totalPuestos: 400 }, { nombre: "B", totalPuestos: 50 }] },
    [ESPEJO]: { abierta: true, maxInscripciones: 1000 },
    [CONTADOR]: { total: 664 },
    [`${RUTA}/puestos_extra/e0`]: { sector: "A", estado: "libre" },
  };
  for (let i = 0; i < PREVIOS; i++) docs[`${RUTA}/puestos/p_${i}`] = puestoVendido();
  await sembrar(docs);
}

/** Una venta de `n` puestos en un solo commit, y los eventos que dispara (todos con la misma marca). */
export async function venderLote(n, prefijo = "v") {
  const lote = db.batch();
  const datos = [];
  for (let i = 0; i < n; i++) {
    datos.push(puestoVendido());
    lote.set(db.doc(`${RUTA}/puestos/${prefijo}_${i}`), datos[i]);
  }
  const escrituras = await lote.commit();
  return escrituras.map((escritura, i) => ({
    params: { feriaId: FERIA },
    data: {
      before: { exists: false, data: () => undefined },
      after: { exists: true, data: () => datos[i], updateTime: escritura.writeTime },
    },
  }));
}

export const recalcularCon = (c) => (feriaId) => recalcularResumen(c.db, feriaId);
```

`app/functions/tests/integracion/resumenCostoDisparadores.test.js`
```js
// app/functions/tests/integracion/resumenCostoDisparadores.test.js — una venta de N puestos, UN recálculo.
//
// Una venta de N puestos escribe N documentos en un commit y dispara N eventos.
// Con el reclamo, el primero recalcula y los demás quedan cubiertos (el que
// reclamó lee DESPUÉS de reclamar, así que ve la venta). Lo publicado es
// idéntico al de un recálculo directo.
import { describe, it, expect, beforeEach } from "vitest";
import { db, FERIA, limpiarFirestore, leer } from "./entorno.js";
import { recalcularResumen, atenderCambio, CAMPOS_PUESTO } from "../../src/publico/resumen.js";
import {
  RUTA, RESUMEN, PREVIOS, puestoVendido, sinMarcasDeTiempo, contado, sembrarFeria, venderLote, recalcularCon,
} from "./lecturasContadas.js";

beforeEach(async () => {
  await limpiarFirestore();
  await sembrarFeria();
  await recalcularResumen(db, FERIA);
});

describe("los disparadores: una venta de N puestos, UN recálculo", () => {
  it("1. diez eventos de la misma venta hacen un solo recálculo completo y publican lo mismo que hoy", async () => {
    const eventos = await venderLote(10);
    const ahora = contado();
    const resultados = await Promise.all(eventos.map((evento) =>
      atenderCambio({ db: ahora.db, evento, campos: CAMPOS_PUESTO, recalcular: recalcularCon(ahora) })));

    const acciones = resultados.map((r) => r.accion);
    expect(acciones.filter((a) => a === "recalculado")).toHaveLength(1);
    expect(acciones.filter((a) => a === "cubierto")).toHaveLength(9);
    expect(ahora.escaneosPuestos).toBe(1);
    const publicado = await leer(RESUMEN);
    expect(publicado.puestos.vendidos).toBe(PREVIOS + 10);

    // Lo de hoy: un recálculo completo por evento.
    const hoy = contado();
    for (let i = 0; i < eventos.length; i++) await recalcularResumen(hoy.db, FERIA);
    console.info(`[medición] venta de 10 puestos con ${PREVIOS + 10} vendidos: hoy ${hoy.lecturas} lecturas, con el reclamo ${ahora.lecturas}`);
    expect(ahora.lecturas).toBeLessThan(hoy.lecturas / 5);

    // El contenido es idéntico al de un recálculo directo.
    expect(sinMarcasDeTiempo(await leer(RESUMEN))).toEqual(sinMarcasDeTiempo(publicado));
  });

  it("2. una venta POSTERIOR al último recálculo vuelve a recalcular", async () => {
    const [primera] = await venderLote(1, "x");
    await atenderCambio({ db, evento: primera, campos: CAMPOS_PUESTO, recalcular: (id) => recalcularResumen(db, id) });
    const [segunda] = await venderLote(1, "y");
    const resultado = await atenderCambio({ db, evento: segunda, campos: CAMPOS_PUESTO, recalcular: (id) => recalcularResumen(db, id) });
    expect(resultado.accion).toBe("recalculado");
    expect((await leer(RESUMEN)).puestos.vendidos).toBe(PREVIOS + 2);
  });

  it("3. un cambio que el resumen publicado ya refleja no relee nada más que el resumen y el control", async () => {
    const [evento] = await venderLote(1);
    await recalcularResumen(db, FERIA);
    const c = contado();
    const resultado = await atenderCambio({ db: c.db, evento, campos: CAMPOS_PUESTO, recalcular: recalcularCon(c) });
    expect(resultado.accion).toBe("cubierto");
    expect(c.escaneosPuestos).toBe(0);
    expect(c.lecturas).toBe(2);
  });

  it("4. un borrado (sin marca de commit) recalcula siempre", async () => {
    await db.doc(`${RUTA}/puestos/p_0`).delete();
    const evento = {
      params: { feriaId: FERIA },
      data: { before: { exists: true, data: () => puestoVendido() }, after: { exists: false, data: () => undefined } },
    };
    const resultado = await atenderCambio({ db, evento, campos: CAMPOS_PUESTO, recalcular: (id) => recalcularResumen(db, id) });
    expect(resultado.accion).toBe("recalculado");
    expect((await leer(RESUMEN)).puestos.vendidos).toBe(PREVIOS - 1);
  });

  it("5. un cambio que no toca el resumen no lee nada", async () => {
    const c = contado();
    const antes = { ...puestoVendido(), venta: { giro: "Bazar", montoVenta: 1 } };
    const despues = { ...puestoVendido(), venta: { giro: "Bazar", montoVenta: 2 } };
    const evento = { params: { feriaId: FERIA }, data: { before: { exists: true, data: () => antes }, after: { exists: true, data: () => despues } } };
    const resultado = await atenderCambio({ db: c.db, evento, campos: CAMPOS_PUESTO, recalcular: recalcularCon(c) });
    expect(resultado.accion).toBe("sin_cambio");
    expect(c.lecturas).toBe(0);
  });
});
```

`app/tests/reglas/resumenControl.rules.test.js`
```js
// app/tests/reglas/resumenControl.rules.test.js — el control privado del resumen público.
//
// `ferias/{feriaId}/internos/resumen` guarda el último reclamo de recálculo y
// la huella del último cálculo (conteos). Lo usan solo las Cloud Functions con
// Admin SDK: ningún cliente, con o sin sesión, lo lee ni lo escribe.
import { describe, it, beforeAll, afterAll, beforeEach } from "vitest";
import { assertFails } from "@firebase/rules-unit-testing";
import { doc, getDoc, getDocs, collection, setDoc, deleteDoc } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";

const RUTA = "ferias/f1/internos";
const CONTROL = { huella: { puestosVendidos: 3, extras: 0, extrasVendidos: 0, espejo: true, contador: true } };

let e;

beforeAll(async () => {
  e = await crearEntorno("resumen-control");
});
afterAll(async () => {
  await e?.env.cleanup();
});
beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({ [`${RUTA}/resumen`]: CONTROL });
});

describe("el control del resumen es solo del servidor", () => {
  it("sin sesión no se lee, no se lista ni se escribe", async () => {
    const db = e.env.unauthenticatedContext().firestore();
    await assertFails(getDoc(doc(db, RUTA, "resumen")));
    await assertFails(getDocs(collection(db, RUTA)));
    await assertFails(setDoc(doc(db, RUTA, "resumen"), CONTROL));
  });

  it.each(["admin", "dev", "vend"])("con sesión %s tampoco se lee ni se escribe", async (uid) => {
    const db = e.db(uid);
    await assertFails(getDoc(doc(db, RUTA, "resumen")));
    await assertFails(setDoc(doc(db, RUTA, "resumen"), CONTROL));
    await assertFails(deleteDoc(doc(db, RUTA, "resumen")));
  });
});
```

**Rojo esperado (comprobado):** unit → `TypeError: marcaDelCambio is not a function` (8 fallos); integración →
`TypeError: rutaControl is not a function` al cargar el helper. El de reglas pasa ya (guardia, documentarlo en el commit).

**Verificación:**
```bash
env -C app/functions npx vitest run tests/unit/resumenReclamo.test.js tests/unit/resumenDisparadores.test.js tests/unit/resumenRecalculo.test.js tests/unit/autorizacionGuardia.test.js tests/unit/guardiaEmulador.test.js
env -C app npx vitest run tests/unit/indexFunciones.test.js
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/resumenCostoDisparadores.test.js tests/integracion/resumenPublico.test.js --no-file-parallelism"'
flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:reglas -- tests/reglas/resumenControl.rules.test.js tests/reglas/resumenPublico.rules.test.js
```
(Con la referencia: los 5 archivos unit verdes + indexFunciones 5/5; integración 2 archivos verdes; reglas 4/4.)

## Tarea 2 — El programado no relee una feria sin cambios

Constructor: sonnet

**Archivos a tocar:** `app/functions/src/publico/resumen.js`, `app/functions/src/index.js`; tests nuevos
`app/functions/tests/unit/resumenPeriodo.test.js`, `app/functions/tests/integracion/resumenCostoProgramado.test.js`.

**Qué construir** (referencia en el Anexo, hunks marcados «Tarea 2»):
1. `resumen.js`: importar `VERSION_RESUMEN` de `../../compartido/resumenPublico.js` (ya exportado, línea 16; NO tocar
   `compartido/` ni `src/lib/`). `export const PERIODO_COMPLETO_MS = 60 * 60 * 1000`.
2. En `recalcularResumen`, DESPUÉS del `Promise.all` (no agregar lecturas antes de la transacción), calcular
   `huella = { puestosVendidos: vendidosSnap.docs.length, extras: extrasSnap.docs.length, extrasVendidos: <extras con estado "vendido">, espejo: espejoSnap.exists === true, contador: contadorSnap.exists === true }`
   y, en la MISMA transacción y solo en la rama que hace `tx.set(ref, …)`, agregar
   `tx.set(db.doc(rutaControl(feriaId)), { huella, calculadoDesde }, { merge: true })`. Un recálculo viejo que no publica
   tampoco toca la huella.
3. `export async function resumenAlDia(db, feriaId, { periodoMaximoMs = PERIODO_COMPLETO_MS } = {})` → `{alDia, motivo}`
   con `db.getAll(resumen, control, feria, espejo, contador)` y, solo si todo lo anterior pasa, 3 `count()`:
   `puestos where estado==vendido`, `puestos_extra`, `puestos_extra where estado==vendido`. Motivos, en este orden:
   `sin_resumen`, `feria_borrada`, `version`, `sin_huella`, `huella_desfasada` (control.calculadoDesde ≠ resumen.calculadoDesde),
   `reclamo_pendiente` (reclamadoEn > calculadoDesde), `fuente_cambiada` (feria/espejo/contador con existencia distinta a la
   huella o `updateTime` ≥ calculadoDesde), `vencido` (`resumen.readTime − calculadoDesde > periodoMaximoMs`; reloj del
   SERVIDOR, nunca `Date.now()`), `conteo_cambiado`, y si nada: `al_dia`.
4. `export async function revisarResumen({ db, feriaId, recalcular, periodoMaximoMs = PERIODO_COMPLETO_MS })`: si no está
   al día → `{ omitido: false, motivo, resultado: await recalcular(feriaId) }`; si está al día →
   `db.doc(rutaResumen).update({ actualizadoEn: FieldValue.serverTimestamp() })` ignorando SOLO el código gRPC 5
   (NOT_FOUND: el resumen se borró entretanto; `update` nunca lo resucita) → `{ omitido: true, motivo: "al_dia" }`.
   Nunca toca `calculadoDesde`.
5. `index.js` `resumenProgramado`: el bucle llama `revisarResumen({ db, feriaId: doc.id, recalcular: recalcularYRegistrar })`.
   Sin cambiar `schedule`, `timeZone` ni región. Actualizar el comentario «Red de seguridad…».

**Tests de aceptación (completos):**

`app/functions/tests/unit/resumenPeriodo.test.js`
```js
// app/functions/tests/unit/resumenPeriodo.test.js — el período completo del programado.
//
// Aunque no detecte cambios, el programado recalcula entero cada
// PERIODO_COMPLETO_MS: cubre lo que la huella no ve (un giro o un sector
// editado en un puesto ya vendido cuyo disparador se perdió).
import { describe, it, expect } from "vitest";
import { PERIODO_COMPLETO_MS } from "../../src/publico/resumen.js";

describe("el período completo del programado", () => {
  it("es de una hora", () => {
    expect(PERIODO_COMPLETO_MS).toBe(60 * 60 * 1000);
  });
});
```

`app/functions/tests/integracion/resumenCostoProgramado.test.js` (usa el helper de la Tarea 1)
```js
// app/functions/tests/integracion/resumenCostoProgramado.test.js — el programado no relee una feria sin cambios.
//
// Cada 10 minutos el programado revisa las ferias activas: si nada cambió desde
// el último cálculo (huella, reclamos, documentos sueltos y conteos), no relee
// los puestos y solo refresca `actualizadoEn`. Si algo cambió, recalcula y lo
// publicado es idéntico al de un recálculo directo.
import { describe, it, expect, beforeEach } from "vitest";
import { db, FERIA, limpiarFirestore, leer } from "./entorno.js";
import { recalcularResumen, revisarResumen, reclamarRecalculo } from "../../src/publico/resumen.js";
import {
  RUTA, RESUMEN, CONTROL, ESPEJO, CONTADOR, PREVIOS, puestoVendido, sinMarcasDeTiempo, contado, sembrarFeria, venderLote, recalcularCon,
} from "./lecturasContadas.js";

beforeEach(async () => {
  await limpiarFirestore();
  await sembrarFeria();
  await recalcularResumen(db, FERIA);
});

describe("el programado: una feria sin cambios no se relee entera", () => {
  it("1. sin cambios: no recalcula, lee a lo más 8, deja el contenido y la marca, y refresca actualizadoEn", async () => {
    const antes = await leer(RESUMEN);
    const c = contado();
    const resultado = await revisarResumen({ db: c.db, feriaId: FERIA, recalcular: recalcularCon(c) });

    expect(resultado).toMatchObject({ omitido: true, motivo: "al_dia" });
    expect(c.escaneosPuestos).toBe(0);
    expect(c.lecturas).toBeLessThanOrEqual(8);
    const completo = contado();
    await recalcularResumen(completo.db, FERIA);
    console.info(`[medición] pasada del programado con ${PREVIOS} vendidos: hoy ${completo.lecturas} lecturas, sin cambios ${c.lecturas}`);

    const despues = await leer(RESUMEN);
    expect(sinMarcasDeTiempo(despues)).toEqual(sinMarcasDeTiempo(antes));
  });

  it("2. el refresco no cambia la marca del cálculo y sí actualizadoEn", async () => {
    const antes = await leer(RESUMEN);
    await revisarResumen({ db, feriaId: FERIA, recalcular: (id) => recalcularResumen(db, id) });
    const despues = await leer(RESUMEN);
    expect(despues.calculadoDesde.isEqual(antes.calculadoDesde)).toBe(true);
    expect(despues.actualizadoEn.isEqual(antes.actualizadoEn)).toBe(false);
  });

  it("3. el recálculo deja en el control la huella de lo que leyó", async () => {
    const control = await leer(CONTROL);
    expect(control.huella).toEqual({ puestosVendidos: PREVIOS, extras: 1, extrasVendidos: 0, espejo: true, contador: true });
    expect(control.calculadoDesde.isEqual((await leer(RESUMEN)).calculadoDesde)).toBe(true);
  });

  const CAMBIOS = [
    { caso: "una venta sin disparador", motivo: "conteo_cambiado", cambiar: () => db.doc(`${RUTA}/puestos/nuevo`).set(puestoVendido()) },
    { caso: "una anulación sin disparador", motivo: "conteo_cambiado", cambiar: () => db.doc(`${RUTA}/puestos/p_1`).update({ estado: "anulado" }) },
    { caso: "un extra nuevo", motivo: "conteo_cambiado", cambiar: () => db.doc(`${RUTA}/puestos_extra/e1`).set({ sector: "B", estado: "libre" }) },
    { caso: "un extra vendido", motivo: "conteo_cambiado", cambiar: () => db.doc(`${RUTA}/puestos_extra/e0`).update({ estado: "vendido", venta: { giro: "Comida" } }) },
    { caso: "un cambio en la feria", motivo: "fuente_cambiada", cambiar: () => db.doc(RUTA).update({ nombre: "Feria renombrada" }) },
    { caso: "un cambio en el espejo", motivo: "fuente_cambiada", cambiar: () => db.doc(ESPEJO).update({ maxInscripciones: 1200 }) },
    { caso: "el espejo borrado", motivo: "fuente_cambiada", cambiar: () => db.doc(ESPEJO).delete() },
    { caso: "una inscripción más", motivo: "fuente_cambiada", cambiar: () => db.doc(CONTADOR).update({ total: 665 }) },
    { caso: "el resumen borrado", motivo: "sin_resumen", cambiar: () => db.doc(RESUMEN).delete() },
    { caso: "un resumen de otra versión", motivo: "version", cambiar: () => db.doc(RESUMEN).update({ version: 0 }) },
    { caso: "el control borrado", motivo: "sin_huella", cambiar: () => db.doc(CONTROL).delete() },
    { caso: "un reclamo sin recálculo (el que reclamó falló)", motivo: "reclamo_pendiente", cambiar: async () => {
      const [evento] = await venderLote(1, "falla");
      expect(await reclamarRecalculo(db, FERIA, evento.data.after.updateTime)).toBe(true);
    } },
  ];

  it.each(CAMBIOS)("4. $caso: recalcula ($motivo) y publica lo mismo que un recálculo directo", async ({ motivo, cambiar }) => {
    await cambiar();
    const resultado = await revisarResumen({ db, feriaId: FERIA, recalcular: (id) => recalcularResumen(db, id) });
    expect(resultado).toMatchObject({ omitido: false, motivo });
    const publicado = await leer(RESUMEN);
    await recalcularResumen(db, FERIA);
    expect(sinMarcasDeTiempo(await leer(RESUMEN))).toEqual(sinMarcasDeTiempo(publicado));
  });

  it("5. pasado el período completo, recalcula aunque no detecte cambios", async () => {
    const resultado = await revisarResumen({ db, feriaId: FERIA, recalcular: (id) => recalcularResumen(db, id), periodoMaximoMs: 0 });
    expect(resultado).toMatchObject({ omitido: false, motivo: "vencido" });
  });

  it("6. el refresco no resucita un resumen borrado entre la revisión y la escritura", async () => {
    let borrado = false;
    const dbBorra = {
      doc: (ruta) => db.doc(ruta),
      collection: (ruta) => db.collection(ruta),
      getAll: async (...refs) => {
        const snaps = await db.getAll(...refs);
        if (!borrado) { borrado = true; await db.doc(RESUMEN).delete(); }
        return snaps;
      },
      runTransaction: (fn) => db.runTransaction(fn),
    };
    const resultado = await revisarResumen({ db: dbBorra, feriaId: FERIA, recalcular: (id) => recalcularResumen(db, id) });
    expect(resultado.omitido).toBe(true);
    expect(await leer(RESUMEN)).toBeNull();
  });
});
```

**Rojo esperado:** unit → `PERIODO_COMPLETO_MS` `undefined` (expected undefined to be 3600000); integración → `revisarResumen is not a function`.

**Verificación:**
```bash
env -C app/functions npx vitest run tests/unit/resumenPeriodo.test.js tests/unit/resumenReclamo.test.js tests/unit/resumenDisparadores.test.js tests/unit/resumenRecalculo.test.js
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/resumenCostoProgramado.test.js tests/integracion/resumenCostoDisparadores.test.js tests/integracion/resumenPublico.test.js --no-file-parallelism"'
```
(Con la referencia: 4 archivos unit, 54/54; integración 3 archivos, 30/30; mediciones impresas con `--silent=false`.)

## Verificación final

Archivos afectados: `app/functions/src/publico/resumen.js`, `app/functions/src/index.js` y los 6 archivos de test/helper
nuevos. No se toca `src/lib` ni `functions/compartido` (no aplica `copiarCompartido --verificar`, se corre igual como
guardia barata).

```bash
env -C app/functions npm run test:unit
env -C app npm run test:unit
env -C app node functions/scripts/copiarCompartido.mjs --verificar
env -C app npm run build
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/resumenCostoDisparadores.test.js tests/integracion/resumenCostoProgramado.test.js tests/integracion/resumenPublico.test.js --no-file-parallelism"'
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/registrarVenta.test.js tests/integracion/registrarVentaConcurrencia.test.js tests/integracion/resumenPublico.test.js --no-file-parallelism"'
flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:reglas -- tests/reglas/resumenControl.rules.test.js tests/reglas/resumenPublico.rules.test.js
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```
El penúltimo bloque con `functions` en el emulador ejerce los disparadores reales (con reclamo) durante ventas reales;
el arquitecto NO lo corrió (solo `--only firestore`).

## Fuera de alcance

- (c) contadores incrementales en `registrarVenta`: no se toca la venta.
- Cambiar `retry:false`, `maxInstances`, la frecuencia (`every 10 minutes`) o la región del programado.
- Cambiar el contenido o el contrato de `ferias/{id}/publico/resumen` (`calcularResumen`, `VERSION_RESUMEN`, reglas).
- Limpiar `internos/resumen` al borrar una feria (queda huérfano como las demás subcolecciones; no se publica).
- Desplegar: requiere `DEPLOY_FUNCTIONS=true` y lo decide César.
- **Decisiones de César** (el plan usa los valores por defecto indicados): (1) `PERIODO_COMPLETO_MS` = 60 min — un
  disparador perdido de un cambio de giro/sector en un puesto ya vendido tarda hasta 60 min (hoy ≤10) en corregirse;
  (2) la pasada sin cambios refresca `actualizadoEn` para que la web siga mostrando «Actualizado hace ≤10 min»
  (significa «verificado», no «recalculado»); (3) si el disparador que reclamó falla, los demás eventos de esa venta
  quedan al programado (≤10 min, motivo `reclamo_pendiente`), igual que hoy un disparador perdido.

## Anexo — implementación de referencia (validada por el arquitecto y revertida)

Con este diff aplicado, todos los tests de las Tareas 1 y 2 y los preexistentes listados pasan (comprobado). Hunks de
Tarea 1: `rutaControl`, `marcaDelCambio`, `reclamarRecalculo`, `atenderCambio` y `recalcularPorCambio` en `index.js`.
Hunks de Tarea 2: import de `VERSION_RESUMEN`, `PERIODO_COMPLETO_MS`, la huella en `recalcularResumen`, `mismaMarca`,
`fuenteCambiada`, `resumenAlDia`, `NO_ENCONTRADO`, `revisarResumen` y el bucle de `resumenProgramado`. Es referencia: el
constructor puede mejorar comentarios, no la semántica.

```diff
diff --git a/app/functions/src/index.js b/app/functions/src/index.js
index 3949b86f..a515bea8 100644
--- a/app/functions/src/index.js
+++ b/app/functions/src/index.js
@@ -67,7 +67,7 @@ import { crearBitacoraConsultar } from "./bitacora/consultar.js";
 import { crearBitacoraExportar } from "./bitacora/exportar.js";
 import { crearReporteVentas, crearReporteExportar } from "./reportes/reportes.js";
 import { crearGrillaPorFeria, crearRecalcularGrillaSectores } from "./grilla/mantenerGrilla.js";
-import { recalcularResumen, debeRecalcular, datosLogResumen, CAMPOS_PUESTO, CAMPOS_FERIA, CAMPOS_ESPEJO, CAMPOS_CONTADOR } from "./publico/resumen.js";
+import { recalcularResumen, atenderCambio, revisarResumen, datosLogResumen, CAMPOS_PUESTO, CAMPOS_FERIA, CAMPOS_ESPEJO, CAMPOS_CONTADOR } from "./publico/resumen.js";
 
 // Cloud Scheduler no existe en southamerica-west1 (Santiago). El despliegue del 2026-11-11 falló con
 // "Failed to upsert schedule function resumenProgramado in region southamerica-west1", así que la
@@ -207,9 +207,6 @@ export const reporteExportar = onCall(
 // Los logs llevan solo el id de la feria, los conteos y la duración: nunca datos de personas.
 const OPCIONES_RESUMEN = { region: REGION, maxInstances: 10, retry: false };
 
-/** Los datos de un snapshot, o null si el documento no existe. */
-const datosDe = (snapshot) => (snapshot?.exists ? snapshot.data() : null);
-
 /** Deja rastro del recálculo: la feria, los conteos y cuánto tardó; nunca personas. */
 const registrarResumen = (feriaId, resumen, duracionMs) => {
   const datos = datosLogResumen({ feriaId, resumen, duracionMs });
@@ -227,13 +224,12 @@ const recalcularYRegistrar = async (feriaId) => {
   registrarResumen(feriaId, resumen, Date.now() - inicio);
 };
 
-/** Recalcula el resumen si el cambio toca alguno de los campos que refleja. */
+/**
+ * Recalcula el resumen si el cambio toca alguno de los campos que refleja y
+ * ningún otro recálculo lo cubre ya (una venta de N puestos: UN recálculo).
+ */
 const recalcularPorCambio = (campos) => async (evento) => {
-  const antes = datosDe(evento.data?.before);
-  const despues = datosDe(evento.data?.after);
-  if (!debeRecalcular(antes, despues, campos)) return;
-  const feriaId = evento.params.feriaId;
-  await recalcularYRegistrar(feriaId);
+  await atenderCambio({ db, evento, campos, recalcular: recalcularYRegistrar });
 };
 
 export const resumenPorPuesto = onDocumentWritten(
@@ -264,7 +260,8 @@ export const resumenProgramado = onSchedule(
   async () => {
     const snapshot = await db.collection("ferias").where("activa", "==", true).get();
     for (const doc of snapshot.docs) {
-      await recalcularYRegistrar(doc.id);
+      // Una feria sin cambios desde su último cálculo no se relee entera.
+      await revisarResumen({ db, feriaId: doc.id, recalcular: recalcularYRegistrar });
     }
   },
 );
diff --git a/app/functions/src/publico/resumen.js b/app/functions/src/publico/resumen.js
index c8d22443..a9f6a8fa 100644
--- a/app/functions/src/publico/resumen.js
+++ b/app/functions/src/publico/resumen.js
@@ -16,7 +16,7 @@
 // alimentan el cálculo. Una lectura hecha en T refleja todo lo escrito hasta
 // T, así que el orden por `readTime` es el orden real de los datos.
 import { FieldValue } from "firebase-admin/firestore";
-import { calcularResumen } from "../../compartido/resumenPublico.js";
+import { calcularResumen, VERSION_RESUMEN } from "../../compartido/resumenPublico.js";
 
 /** Campos de un puesto (normal o extra) que cambian el resumen. */
 export const CAMPOS_PUESTO = Object.freeze(["estado", "sector", "venta.giro"]);
@@ -35,6 +35,16 @@ export const CAMPOS_CONTADOR = Object.freeze(["total"]);
 
 const rutaResumen = (feriaId) => `ferias/${feriaId}/publico/resumen`;
 
+/**
+ * El control PRIVADO del resumen: el último reclamo de recálculo y la huella del
+ * último cálculo publicado. Fuera de `publico/` y sin regla propia: el cliente
+ * no lo lee ni lo escribe (lo cierra el `match /{document=**}` final).
+ */
+export const rutaControl = (feriaId) => `ferias/${feriaId}/internos/resumen`;
+
+/** Cada cuánto el programado recalcula entero aunque no detecte cambios (red de la red). */
+export const PERIODO_COMPLETO_MS = 60 * 60 * 1000;
+
 /** El valor de una ruta con puntos (`venta.giro`), o `undefined` si no está. */
 function valorEn(datos, ruta) {
   let valor = datos;
@@ -189,6 +199,17 @@ export async function recalcularResumen(db, feriaId) {
     contadorInscripciones: contadorSnap.exists ? { total: contadorSnap.data()?.total } : null,
   });
 
+  // La huella de lo leído: con ella el programado sabe, sin releer los puestos,
+  // si algo cambió desde este cálculo.
+  const huella = {
+    puestosVendidos: vendidosSnap.docs.length,
+    extras: extrasSnap.docs.length,
+    extrasVendidos: extrasSnap.docs.filter((doc) => doc.data().estado === "vendido").length,
+    espejo: espejoSnap.exists === true,
+    contador: contadorSnap.exists === true,
+  };
+  const refControl = db.doc(rutaControl(feriaId));
+
   let eliminada = false;
   await db.runTransaction(async (tx) => {
     eliminada = false;
@@ -204,6 +225,7 @@ export async function recalcularResumen(db, feriaId) {
     // Si el resumen publicado lo calculó un recálculo más nuevo, este no escribe.
     if (actual.exists && yaPublicado(actual.data()?.calculadoDesde, calculadoDesde)) return;
     tx.set(ref, { ...resumen, calculadoDesde, actualizadoEn: FieldValue.serverTimestamp() });
+    tx.set(refControl, { huella, calculadoDesde }, { merge: true });
   });
 
   return eliminada ? null : resumen;
@@ -228,3 +250,127 @@ export function datosLogResumen({ feriaId, resumen, duracionMs }) {
     duracionMs,
   };
 }
+
+/**
+ * La marca del cambio que trae un evento de Firestore: el `updateTime` del
+ * documento escrito (el instante de su commit). Un borrado no la trae: null.
+ */
+export function marcaDelCambio(evento) {
+  const despues = evento?.data?.after;
+  if (!despues?.exists) return null;
+  const marca = despues.updateTime;
+  return marca && typeof marca.toMillis === "function" ? marca : null;
+}
+
+/**
+ * ¿Este disparador tiene que recalcular, o el cambio ya está cubierto?
+ *
+ * Cubierto = el resumen publicado se calculó DESPUÉS del cambio, o hay un
+ * reclamo tomado DESPUÉS del cambio (quien lo tomó lee después de tomarlo, así
+ * que verá el cambio). Si no, toma el reclamo y recalcula. Si la transacción
+ * falla, recalcula igual: recalcular de más es seguro, de menos no.
+ */
+export async function reclamarRecalculo(db, feriaId, marcaCambio) {
+  try {
+    return await db.runTransaction(async (tx) => {
+      const refResumen = db.doc(rutaResumen(feriaId));
+      const refControl = db.doc(rutaControl(feriaId));
+      const [resumen, control] = await tx.getAll(refResumen, refControl);
+      const publicadoDesde = resumen.exists ? resumen.data()?.calculadoDesde : null;
+      if (publicadoDesde && compararMarcas(publicadoDesde, marcaCambio) > 0) return false;
+      const reclamadoEn = control.exists ? control.data()?.reclamadoEn : null;
+      if (reclamadoEn && compararMarcas(reclamadoEn, marcaCambio) > 0) return false;
+      tx.set(refControl, { reclamadoEn: FieldValue.serverTimestamp() }, { merge: true });
+      return true;
+    });
+  } catch {
+    return true;
+  }
+}
+
+/**
+ * Atiende un cambio de una fuente del resumen.
+ * @returns {Promise<{accion: "sin_cambio"|"cubierto"|"recalculado", resultado?: unknown}>}
+ */
+export async function atenderCambio({ db, evento, campos, recalcular }) {
+  const antes = evento?.data?.before?.exists ? evento.data.before.data() : null;
+  const despues = evento?.data?.after?.exists ? evento.data.after.data() : null;
+  if (!debeRecalcular(antes, despues, campos)) return { accion: "sin_cambio" };
+  const feriaId = evento.params.feriaId;
+  const marca = marcaDelCambio(evento);
+  if (marca && !(await reclamarRecalculo(db, feriaId, marca))) return { accion: "cubierto" };
+  return { accion: "recalculado", resultado: await recalcular(feriaId) };
+}
+
+/** ¿Dos marcas son la misma? */
+const mismaMarca = (a, b) => milisegundos(a) !== null && milisegundos(b) !== null && compararMarcas(a, b) === 0;
+
+/** ¿El documento cambió desde la marca (o apareció o desapareció)? */
+function fuenteCambiada(snapshot, existia, desde) {
+  if (snapshot.exists !== existia) return true;
+  if (!snapshot.exists) return false;
+  return !snapshot.updateTime || compararMarcas(snapshot.updateTime, desde) >= 0;
+}
+
+/**
+ * ¿El resumen publicado sigue al día? Sin releer los puestos: mira la huella del
+ * último cálculo, los reclamos pendientes, el `updateTime` de los documentos
+ * sueltos y tres conteos por agregación.
+ * @returns {Promise<{alDia: boolean, motivo: string}>}
+ */
+export async function resumenAlDia(db, feriaId, { periodoMaximoMs = PERIODO_COMPLETO_MS } = {}) {
+  const [resumen, control, feria, espejo, contador] = await db.getAll(
+    db.doc(rutaResumen(feriaId)),
+    db.doc(rutaControl(feriaId)),
+    db.doc(`ferias/${feriaId}`),
+    db.doc(`inscripciones_publicas/${feriaId}`),
+    db.doc(`ferias/${feriaId}/contadores/inscripciones`),
+  );
+  if (!resumen.exists) return { alDia: false, motivo: "sin_resumen" };
+  if (!feria.exists) return { alDia: false, motivo: "feria_borrada" };
+  const publicado = resumen.data();
+  if (publicado?.version !== VERSION_RESUMEN) return { alDia: false, motivo: "version" };
+  const datosControl = control.exists ? control.data() : null;
+  const huella = datosControl?.huella;
+  const desde = publicado?.calculadoDesde;
+  if (!huella || !desde) return { alDia: false, motivo: "sin_huella" };
+  if (!mismaMarca(datosControl.calculadoDesde, desde)) return { alDia: false, motivo: "huella_desfasada" };
+  if (datosControl.reclamadoEn && compararMarcas(datosControl.reclamadoEn, desde) > 0) {
+    return { alDia: false, motivo: "reclamo_pendiente" };
+  }
+  if (fuenteCambiada(feria, true, desde) || fuenteCambiada(espejo, huella.espejo, desde)
+    || fuenteCambiada(contador, huella.contador, desde)) {
+    return { alDia: false, motivo: "fuente_cambiada" };
+  }
+  const ahora = resumen.readTime;
+  if (!ahora || milisegundos(ahora) - milisegundos(desde) > periodoMaximoMs) return { alDia: false, motivo: "vencido" };
+  const [vendidos, extras, extrasVendidos] = await Promise.all([
+    db.collection(`ferias/${feriaId}/puestos`).where("estado", "==", "vendido").count().get(),
+    db.collection(`ferias/${feriaId}/puestos_extra`).count().get(),
+    db.collection(`ferias/${feriaId}/puestos_extra`).where("estado", "==", "vendido").count().get(),
+  ]);
+  if (vendidos.data().count !== huella.puestosVendidos || extras.data().count !== huella.extras
+    || extrasVendidos.data().count !== huella.extrasVendidos) {
+    return { alDia: false, motivo: "conteo_cambiado" };
+  }
+  return { alDia: true, motivo: "al_dia" };
+}
+
+/** El código gRPC de «el documento no existe». */
+const NO_ENCONTRADO = 5;
+
+/**
+ * La pasada del programado para una feria: si el resumen sigue al día, solo
+ * refresca `actualizadoEn` (la web muestra «Actualizado hace…»); si no, recalcula.
+ */
+export async function revisarResumen({ db, feriaId, recalcular, periodoMaximoMs = PERIODO_COMPLETO_MS }) {
+  const estado = await resumenAlDia(db, feriaId, { periodoMaximoMs });
+  if (!estado.alDia) return { omitido: false, motivo: estado.motivo, resultado: await recalcular(feriaId) };
+  try {
+    // `update` falla si el resumen ya no existe: el refresco nunca lo resucita.
+    await db.doc(rutaResumen(feriaId)).update({ actualizadoEn: FieldValue.serverTimestamp() });
+  } catch (error) {
+    if (error?.code !== NO_ENCONTRADO) throw error;
+  }
+  return { omitido: true, motivo: estado.motivo };
+}
```

PLAN_LISTO
