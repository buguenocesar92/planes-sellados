# Plan: S1 por feria (fichas `ferias/{feriaId}/personas/{rutId}`) y mitigaciones H1, H2, H3 y H4

Repo `/home/cesar/Dev/muni/venta-puestos`, rama `bugfix/minimax-cve-2026-10-27`. El plan se sella **después** del commit del refuerzo S2, que hoy está sin commitear en `app/firestore.rules`, en los tests de ticket y en `docs/hardening-2026-10-27.md`. Las líneas citadas son las del árbol al 2026-10-29 ~15:00. Si el refuerzo S2 las movió, se ubica cada bloque **por nombre de función** y no por número. Ninguna tarea toca el bloque del ticket (`rutaTicket`, `ticketVigente`, `ticketDelPuesto`, `operaConTicketDelPuesto`, `match /autorizaciones`, `match /codigos_autorizacion`) ni `soloSeguimientoDePago`. Los comandos se corren desde la raíz del repo, salvo que hagan `cd` explícito.

Decisión de César (2026-10-29): "Fichas por feria + mitigaciones".

## Diagnóstico

**Modelo actual de la ficha (cierre S1, commits `5301d61` y `b903c30`).**
- `app/firestore.rules:265-305` define una sola ficha global `personas/{rutId}`, con `feriasIds` (máx. 20, `:276`) y `origenFeria/origenPuesto/origenExtra`. La respalda `ventaRespaldaFicha` (`:278-289`), que usa `existsAfter/getAfter`. Por eso acepta una venta creada **en el mismo commit**.
- El cliente:
  - escribe la ficha en `app/src/components/GestionPuestos.jsx:1353-1374` (`guardarFichaPersona`, `setDoc` merge con `arrayUnion(currentFeriaId)`);
  - la lee en `:201-237` (`buscarFichaPorRut`, `getDoc(doc(db, "personas", rutId))`);
  - la llama tras la venta en `:1541` (`await guardarFichaPersona(ventaData, puestosAVender[0])`).

**H1 (ALTA), confirmado por la auditoría (`s1bypass.test.js` B1).** Cadena:
1. `escrituraPuesto` (`firestore.rules:168-173`) deja **crear** cualquier id en `ferias/{f}/puestos` y `puestos_extra` (`:207`, `:212`), sin forma.
2. `cupoIncrementado` (`:114-120`) solo valida el formato de `cupoFecha`.
3. `ventaRespaldaFicha` usa `getAfter`.
4. Resultado: un batch "puesto inventado vendido al RUT víctima + cupo de 2099-12-31 + ficha con `origen*`" adopta la ficha global y lee o reescribe la PII que anotó otra feria.

**H2 (MEDIA).** `update` de `personas/{rut}` con `feriasIds:["f1"]` da `permission-denied` si el RUT existe y `not-found` si no. Es un oráculo sin rastro.

**H3 (MEDIA).** `cupoFecha` la elige el cliente:
- `useFirestore.js:1244` hace `const fecha = fechaCupo()`, que usa el reloj del equipo.
- La regla (`:114-120` y `:242-252`) acepta cualquier `AAAA-MM-DD`, incluso `2026-02-31`.
- Con cupo propio por fecha, el `limiteDiario` no limita nada.

**H4 (BAJA).** El tope de 20 en `feriasIds` (`:276`).

**HALLAZGO QUE CAMBIA LA MITIGACIÓN (a): los puestos del catálogo NO existen como documentos.**
- La grilla base se genera en el cliente desde `feria.sectores` (`app/src/hooks/useFirestore.js:133-142`, `generarPuestosDesdeSectores`, id `${slug(sector)}_${numero}`; por defecto `molino_N`/`tranque_N`, `:106-123`).
- `ferias/{f}/puestos/{id}` solo existe mientras el puesto está **vendido**:
  - `registrarVentasConCupo` lo **crea** con `tx.set(..., { merge: true })` (`:1280`);
  - `liberarPuesto` lo **borra** con `deleteDoc` (`:713-726`);
  - `usePuestos` solo escucha los vendidos (`:374-380`, `:560-680`).
- Consecuencia: "el vendedor no puede CREAR puestos" rompería **toda venta**, también las de admin y devs, que siguen el mismo flujo.
- **Decisión:** crear un doc de `puestos` solo se permite como **venta nueva de un puesto con id de grilla**:
  - el id es `<slug>_<numero>` y su sufijo coincide con `numero`;
  - las claves están acotadas;
  - el estado es `vendido`;
  - `cupoFecha` es el día del servidor (b);
  - `vendedorUid` es el uid del que vende (c).
- **Residual:** sin bucles, las reglas no pueden comprobar que `numero <= sector.totalPuestos`. Un vendedor puede vender `molino_9999` en su propia feria, pero esa venta consume cupo **real de hoy**, queda atribuida a su uid y aparece en los reportes. Ya no le da acceso a nada que no vea: ver "venta respaldante".

**Puestos extra (`puestos_extra`).**
- Los crea `agregarNuevoPuesto` (`useFirestore.js:732-757`) con `setDoc` sin merge: `{numero, sector, estado:"disponible", createdAt (ISO), esExtra:true}` e id `${slug}_${nuevoNumero}`.
- Lo usan el vendedor y el admin desde el mesón (`GestionPuestos.jsx:1683`, `:1737`, `:1843`). El admin pasa por un código.
- **Decisión:** el `create` de un extra solo acepta exactamente esa forma, nacido `disponible`.
- La venta del extra sigue siendo un `update` (`disponible` → `vendido`) que pasa por `escrituraPuesto` (cupo de hoy y `vendedorUid`). Se cierra la variante extra de H1 y el mesón no cambia.

**`config/dia`.**
- Solo aparece sembrado en `app/tests/helpers/cierre.js:59-64`.
- Ninguna regla (`match /config` no existe; cae en `/{document=**}` deny) ni el cliente lo leen o lo mantienen.
- **No se usa.** La fecha se deriva de `request.time` (ver la Tarea 2).

**API de reglas verificada en el emulador.**
- Corrió en `firebase-tools@15.34.0`, emulador `cloud-firestore-emulator-v1.22.0`, puerto 8392 propio y no el 8380. Sonda en `/tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/fecha-rules/`.
- Funciona `request.time - duration.value(3, 'h')`, igual que `t.year()`, `t.month()`, `t.day()` (en UTC), `string(int)`, `id.split('_')[n]` e `id.matches(...)`.
- Resultado: `fechaCupo()` de hoy pasa, mientras que `2099-12-31`, `2026-02-31`, el id `n1` y el sufijo distinto del número fallan.
- También en el emulador: con reglas que dependen solo de `operaFeria(f)`, `updateDoc` y `batch.update` sobre una ficha de otra feria dan `permission-denied` **igual** si existe o no. No hay oráculo.
- **NO VERIFICADO contra producción:** se asume que el motor de reglas de producción se comporta como el emulador.

**Venta respaldante dentro de la feria: SE CONSERVA, con `exists/get` (estado previo) y no con `existsAfter/getAfter`.**
- Para leer basta `operaFeria`. El vendedor de la feria ya lee todas sus ventas con nombre, RUT, teléfono y email (`ferias/{f}/puestos`, `allow read: if leeFeria`), así que la ficha de su feria no le muestra nada nuevo.
- Para escribir se exige la venta por la Ley 21.719: la base de licitud de la ficha es una venta. Sin la exigencia, un vendedor podría crear fichas de RUT a los que nunca vendió (recolectar PII sin base) o pisar la ficha que usa su compañero.
- `exists/get` del estado previo obliga a que la venta ya esté persistida, y por lo tanto a que haya pasado por el cupo de hoy, el id de grilla y `vendedorUid`. Con eso deja de existir el "batch venta falsa + ficha".
- El cliente ya escribe la ficha **después** de la transacción (`GestionPuestos.jsx:1540-1541`), así que no se rompe nada.
- `devs` queda exento, como hoy.

**Modelo viejo `personas/{rutId}`.**
- Queda **cerrado**: `get` solo `devs` (para verificar la migración a mano), `delete` solo `devs`, `create/update/list` para nadie.
- El vendedor y el admin ya no lo leen ni escriben. La migración usa el Admin SDK, que no pasa por reglas.

**Fichas legacy sin `feriasIds`.**
- **No se migran a ninguna feria.**
- Asignarlas por adivinación copiaría PII a ferias sin base de licitud.
- Las escribió `seed/poblar-personas.mjs` desde las ventas (`seed/poblar-personas.mjs:56-108`). Se recuperan igual con ese script actualizado (Tarea 6) a escribir por feria **desde las ventas vendidas de cada feria**, que sí son base de licitud.
- Mientras no se borre el modelo viejo, siguen en `personas/{rut}`, legibles solo por `devs`.

**Impacto en tests existentes.** Las ventas nuevas de los tests usan fechas fijas (`"2026-11-10"`, `FECHA` de `tests/helpers/cierre.js:5`), ids sin forma de grilla (`"2"`, `"3"`, `"n1"`, `"m1"`) y no traen `vendedorUid`. La Tarea 3 los adapta (solo fixtures).

## Tarea 1 (PROVISIONAL, reglas): test rojo del modelo por feria y de H1 a H4

**Archivo nuevo:** `app/tests/reglas/s1PorFeria.rules.test.js`. Se escribe primero y debe fallar contra las reglas actuales.

```js
// app/tests/reglas/s1PorFeria.rules.test.js
// S1 por feria (decisión de César 2026-10-29, PROVISIONAL). La ficha por RUT vive en la feria que la anotó
// (`ferias/{feriaId}/personas/{rutId}`): el vendedor solo lee y escribe las de las ferias que opera, y solo
// escribe la de un RUT al que esa feria ya le vendió (venta persistida antes, no en el mismo commit).
// Mitigaciones: el puesto base solo nace como venta nueva con id de grilla; el extra solo nace "disponible";
// `cupoFecha` es el día de Chile del servidor; la venta nueva lleva `vendedorUid == request.auth.uid`.
// H1..H4: verificación adversarial 2026-10-29 (s1bypass, s1oraculo, s1legit).
import { beforeAll, beforeEach, afterAll, describe, it, expect } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { collection, deleteDoc, doc, getDoc, getDocs, setDoc, updateDoc, writeBatch, serverTimestamp } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";
import { fechaCupo } from "../../src/lib/cupoDiario.js";

let e;
beforeAll(async () => { e = await crearEntorno("s1-por-feria"); });
afterAll(async () => { await e?.env.cleanup(); });

const HOY = fechaCupo();
const HACE_DOS_DIAS = fechaCupo(new Date(Date.now() - 2 * 86400000));
const VICT = "11111111K"; // ficha que anotó f2 (solo forma de RUT: las reglas no validan el DV)
const vendedor = (uid, ferias) => ({
  uid, rol: "vendedor", nombre: `Nombre ${uid}`, email: `${uid}@prueba.invalid`,
  activo: true, puedeAutorizar: false, feriasAsignadas: ferias,
});
const piiF2 = {
  nombrePersona: "Vecina F2", rut: "11.111.111-K", telefono: "+56 9 1111 1111",
  email: "vecina@prueba.invalid", direccion: "Calle sintética 1", actualizado: new Date(),
};
const vendidoA = (rut, uid, numero = 1) => ({
  numero, sector: "Sector Molino", estado: "vendido",
  venta: { nombrePersona: "Persona Sintética", rut, cupoFecha: HOY, vendedorUid: uid },
});
const fp = (uid, feria, rut) => doc(e.db(uid), `ferias/${feria}/personas`, rut);
const ficha = (puesto, extra = false, mas = {}) => ({
  nombrePersona: "Sonda", origenPuesto: puesto, origenExtra: extra, actualizado: serverTimestamp(), ...mas,
});
const code = async (pr) => { try { await pr; return "OK"; } catch (x) { return x.code; } };

// Venta nueva como la arma registrarVentasConCupo (useFirestore.js): puesto + cupo del día en un batch.
function venta(uid, o = {}) {
  const { feria = "f1", puesto = "molino_7", numero = 7, fecha = HOY, rut = "11.111.111-K", extra = false,
    vendedorUid = uid, vendidosPrev = 0, conFicha = null } = o;
  const d = e.db(uid);
  const b = writeBatch(d);
  b.set(doc(d, `ferias/${feria}/${extra ? "puestos_extra" : "puestos"}`, puesto), {
    numero, sector: "Sector Molino", estado: "vendido", ...(extra ? { esExtra: true } : {}),
    venta: { nombrePersona: "Sonda", rut, cupoFecha: fecha, ...(vendedorUid === null ? {} : { vendedorUid }) },
  }, { merge: true });
  b.set(doc(d, `ferias/${feria}/cupos_diarios`, fecha), {
    vendidos: vendidosPrev + 1, actualizado: serverTimestamp(), puestoId: puesto, ...(extra ? { puestoExtra: true } : {}),
  });
  if (conFicha) b.set(doc(d, `ferias/${feria}/personas`, conFicha.rutId), conFicha.datos, { merge: true });
  return b.commit();
}

beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/multi": vendedor("multi", ["f1", "f2"]),
    "usuarios/vend2": vendedor("vend2", ["f2"]),
    [`ferias/f2/personas/${VICT}`]: piiF2,
    "ferias/f2/puestos/molino_1": vendidoA("11.111.111-K", "vend2"),
    [`personas/${VICT}`]: { ...piiF2, feriasIds: ["f2"], origenFeria: "f2", origenPuesto: "molino_1", origenExtra: false },
    "ferias/f1/puestos_extra/molino_1001": {
      numero: 1001, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z",
    },
  });
});

describe("H1: una venta fabricada en mi feria no alcanza la ficha de otra feria", () => {
  it("venta + ficha en el mismo batch: la ficha exige una venta YA persistida", async () => {
    await assertFails(venta("vend", { conFicha: { rutId: VICT, datos: ficha("molino_7") } }));
    expect(await e.leer("ferias/f1/puestos/molino_7")).toBeNull();
  });
  it("aun con una venta real de hoy al RUT víctima, solo escribe la ficha de SU feria; la de f2 sigue intacta e ilegible", async () => {
    await assertSucceeds(venta("vend"));
    await assertSucceeds(setDoc(fp("vend", "f1", VICT), ficha("molino_7", false, { telefono: "+56 9 0000 0000" }), { merge: true }));
    await assertFails(getDoc(fp("vend", "f2", VICT)));
    await assertFails(setDoc(fp("vend", "f2", VICT), ficha("molino_1"), { merge: true }));
    await assertFails(getDoc(doc(e.db("vend"), "personas", VICT)));
    expect((await e.leer(`ferias/f2/personas/${VICT}`)).telefono).toBe("+56 9 1111 1111");
    expect((await e.leer(`ferias/f1/personas/${VICT}`)).email).toBeUndefined();
  });
  it("el puesto base solo nace con id de grilla cuyo sufijo es su número", async () => {
    await assertFails(venta("vend", { puesto: "zz", numero: 7 }));
    await assertFails(venta("vend", { puesto: "molino_7", numero: 8 }));
    await assertFails(venta("vend", { puesto: "molino_07", numero: 7 }));
    await assertSucceeds(venta("vend", { puesto: "sector_norte_12", numero: 12 }));
  });
  it("el puesto base no nace con claves ajenas ni sin vender", async () => {
    const d = e.db("vend");
    await assertFails(setDoc(doc(d, "ferias/f1/puestos", "molino_8"), { numero: 8, sector: "Sector Molino", estado: "disponible" }));
    const b = writeBatch(d);
    b.set(doc(d, "ferias/f1/puestos", "molino_9"), {
      numero: 9, sector: "Sector Molino", estado: "vendido", otra: 1,
      venta: { nombrePersona: "X", rut: "1-9", cupoFecha: HOY, vendedorUid: "vend" },
    });
    b.set(doc(d, "ferias/f1/cupos_diarios", HOY), { vendidos: 1, actualizado: serverTimestamp(), puestoId: "molino_9" });
    await assertFails(b.commit());
  });
  it("variante extra: el vendedor no crea un extra ya vendido; sí uno disponible con la forma del mesón", async () => {
    await assertFails(venta("vend", { puesto: "molino_1002", numero: 1002, extra: true }));
    const d = e.db("vend");
    await assertFails(setDoc(doc(d, "ferias/f1/puestos_extra", "molino_1003"), {
      numero: 1003, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z", venta: { rut: "1-9" },
    }));
    await assertFails(setDoc(doc(d, "ferias/f1/puestos_extra", "zz"), {
      numero: 1003, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z",
    }));
    await assertFails(setDoc(doc(d, "ferias/f2/puestos_extra", "molino_1003"), {
      numero: 1003, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z",
    }));
    await assertSucceeds(setDoc(doc(d, "ferias/f1/puestos_extra", "molino_1003"), {
      numero: 1003, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z",
    }));
  });
  it("la venta nueva queda atribuida: sin vendedorUid o con el de otro, falla", async () => {
    await assertFails(venta("vend", { vendedorUid: null }));
    await assertFails(venta("vend", { vendedorUid: "otro" }));
    await assertSucceeds(venta("vend"));
    expect((await e.leer("ferias/f1/puestos/molino_7")).venta.vendedorUid).toBe("vend");
  });
});

describe("H2: sin oráculo de existencia de RUT", () => {
  it("sobre fichas de otra feria, existente o no, todas las operaciones dan el mismo código", async () => {
    const sondear = async (rut) => ({
      get: await code(getDoc(fp("vend", "f2", rut))),
      update: await code(updateDoc(fp("vend", "f2", rut), { telefono: "+56 9 0" })),
      setSinMerge: await code(setDoc(fp("vend", "f2", rut), ficha("molino_1"))),
      merge: await code(setDoc(fp("vend", "f2", rut), ficha("molino_1"), { merge: true })),
      batchUpdate: await code((() => {
        const d = e.db("vend"); const b = writeBatch(d);
        b.update(doc(d, "ferias/f2/personas", rut), { telefono: "+56 9 0" }); return b.commit();
      })()),
    });
    const existe = await sondear(VICT);
    const noExiste = await sondear("99999999K");
    expect(existe).toEqual(noExiste);
    for (const v of Object.values(existe)) expect(v).toBe("permission-denied");
  });
  it("en su propia feria, sin venta, crear y actualizar fallan igual (y el get ya lo permite su feria)", async () => {
    await e.sembrar({ [`ferias/f1/personas/${VICT}`]: piiF2 });
    expect(await code(setDoc(fp("vend", "f1", VICT), ficha("molino_7"), { merge: true })))
      .toBe(await code(setDoc(fp("vend", "f1", "99999999K"), ficha("molino_7"), { merge: true })));
  });
  it("el modelo viejo `personas/{rut}` no responde nada al vendedor ni al admin", async () => {
    for (const uid of ["vend", "admin"]) {
      for (const rut of [VICT, "99999999K"]) {
        await assertFails(getDoc(doc(e.db(uid), "personas", rut)));
        await assertFails(setDoc(doc(e.db(uid), "personas", rut), { nombrePersona: "x" }, { merge: true }));
        await assertFails(updateDoc(doc(e.db(uid), "personas", rut), { nombrePersona: "x" }));
      }
    }
  });
});

describe("H3: cupoFecha es el día de Chile del servidor", () => {
  it("fechas futuras, imposibles o pasadas fallan; la de hoy pasa", async () => {
    await assertFails(venta("vend", { fecha: "2099-12-31" }));
    await assertFails(venta("vend", { puesto: "molino_8", numero: 8, fecha: "2026-02-31" }));
    await assertFails(venta("vend", { puesto: "molino_9", numero: 9, fecha: HACE_DOS_DIAS }));
    await assertSucceeds(venta("vend", { puesto: "molino_10", numero: 10 }));
  });
  it("con el cupo de hoy agotado no hay otra fecha que lo esquive", async () => {
    await e.sembrar({ [`ferias/f1/cupos_diarios/${HOY}`]: { vendidos: 10, actualizado: new Date(), puestoId: "x" } });
    await assertFails(venta("vend", { vendidosPrev: 10 }));
    await assertFails(venta("vend", { puesto: "molino_8", numero: 8, fecha: "1999-01-01" }));
  });
  it("el contador de otro día no se puede subir directo", async () => {
    await assertFails(setDoc(doc(e.db("vend"), "ferias/f1/cupos_diarios", "2099-12-31"),
      { vendidos: 1, actualizado: serverTimestamp(), puestoId: "molino_7" }));
  });
});

describe("H4: sin tope de ferias por persona", () => {
  it("la ficha por feria no acepta feriasIds ni origenFeria", async () => {
    await assertSucceeds(venta("vend"));
    await assertFails(setDoc(fp("vend", "f1", VICT), ficha("molino_7", false, { feriasIds: ["f1"] }), { merge: true }));
    await assertFails(setDoc(fp("vend", "f1", VICT), ficha("molino_7", false, { origenFeria: "f1" }), { merge: true }));
  });
  it("una persona con 20 ferias en el modelo viejo igual recibe su ficha en la feria 21", async () => {
    await e.sembrar({ [`personas/${VICT}`]: { nombrePersona: "Llena", feriasIds: Array.from({ length: 20 }, (_, i) => `x${i}`) } });
    await assertSucceeds(venta("vend"));
    await assertSucceeds(setDoc(fp("vend", "f1", VICT), ficha("molino_7"), { merge: true }));
  });
});

describe("flujo legítimo", () => {
  it("venta → ficha de su feria → autocompletado del compañero de la misma feria; la otra feria no la ve", async () => {
    await assertSucceeds(venta("vend", { rut: "7.654.321-6" }));
    await assertSucceeds(setDoc(fp("vend", "f1", "76543216"), ficha("molino_7", false, { rut: "7.654.321-6" }), { merge: true }));
    const leida = await getDoc(fp("otro", "f1", "76543216"));
    expect(leida.data().nombrePersona).toBe("Sonda");
    expect((await getDoc(fp("vend2", "f2", "76543216"))).exists()).toBe(false); // en su propia feria el get se permite y no existe: sin oráculo (ver "ficha inexistente en su feria")
    await assertFails(getDoc(fp("vend2", "f1", "76543216")));
  });
  it("ficha inexistente en su feria: get permitido (el autocompletado no encuentra nada)", async () => {
    const s = await getDoc(fp("vend", "f1", "76543216"));
    expect(s.exists()).toBe(false);
  });
  it("puesto extra: se vende (update disponible → vendido) y la ficha apunta al extra; dígito k en minúscula", async () => {
    await assertSucceeds(venta("vend", { puesto: "molino_1001", numero: 1001, extra: true, rut: "10.000.000-k" }));
    await assertSucceeds(setDoc(fp("vend", "f1", "10000000K"), ficha("molino_1001", true), { merge: true }));
    await assertFails(setDoc(fp("vend", "f1", "10000000K"), ficha("molino_1001", false), { merge: true }));
  });
  it("vendedor con dos ferias lee y escribe en ambas, cada una con su venta", async () => {
    await assertSucceeds(getDoc(fp("multi", "f2", VICT)));
    await assertSucceeds(venta("multi", { feria: "f2", puesto: "molino_2", numero: 2 }));
    await assertSucceeds(setDoc(fp("multi", "f2", VICT), ficha("molino_2"), { merge: true }));
  });
  it("admin: lee cualquier feria; escribe con venta; sin venta, no", async () => {
    await assertSucceeds(getDoc(fp("admin", "f2", VICT)));
    await assertFails(setDoc(fp("admin", "f1", "76543216"), ficha("molino_7"), { merge: true }));
    await assertSucceeds(venta("admin", { rut: "7.654.321-6" }));
    await assertSucceeds(setDoc(fp("admin", "f1", "76543216"), ficha("molino_7"), { merge: true }));
  });
  it("devs escribe sin venta; solo devs borra; alcalde y anónimo no leen; nadie lista", async () => {
    await assertSucceeds(setDoc(fp("dev", "f1", "87654327"), ficha("molino_7")));
    await assertFails(deleteDoc(fp("vend", "f2", VICT)));
    await assertFails(deleteDoc(fp("admin", "f2", VICT)));
    await assertSucceeds(deleteDoc(fp("dev", "f2", VICT)));
    await assertFails(getDoc(fp("alcalde", "f1", "87654327")));
    await assertFails(getDoc(doc(e.env.unauthenticatedContext().firestore(), "ferias/f1/personas", "87654327")));
    await assertFails(getDocs(collection(e.db("vend"), "ferias/f1/personas")));
    await assertFails(getDocs(collection(e.db("admin"), "ferias/f1/personas")));
  });
  it("forma de la ficha: rutId con forma de RUT y `actualizado` del servidor", async () => {
    await assertSucceeds(venta("vend", { rut: "7.654.321-6" }));
    await assertFails(setDoc(fp("vend", "f1", "abc"), ficha("molino_7")));
    await assertFails(setDoc(fp("vend", "f1", "76543216"), { ...ficha("molino_7"), actualizado: new Date(0) }));
  });
  it("una ficha migrada (sin origen) se actualiza con la siguiente venta", async () => {
    await e.sembrar({ "ferias/f1/personas/76543216": { nombrePersona: "Migrada", rut: "7.654.321-6", actualizado: new Date(0) } });
    await assertSucceeds(venta("vend", { rut: "7.654.321-6" }));
    await assertSucceeds(setDoc(fp("vend", "f1", "76543216"), ficha("molino_7"), { merge: true }));
  });
});

describe("modelo viejo personas/{rut}: cerrado", () => {
  it("devs lee y borra; nadie crea ni actualiza; nadie lista", async () => {
    await assertSucceeds(getDoc(doc(e.db("dev"), "personas", VICT)));
    await assertFails(setDoc(doc(e.db("dev"), "personas", "87654327"), { nombrePersona: "x" }));
    await assertFails(getDocs(collection(e.db("dev"), "personas")));
    await assertSucceeds(deleteDoc(doc(e.db("dev"), "personas", VICT)));
  });
});
```

**Verificación (rojo esperado):**

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/s1PorFeria.rules.test.js" 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: el archivo se ejecuta y varios `it` fallan (H1, H3, el modelo viejo cerrado y el flujo por feria). Esta tarea no tiene commit propio: el test se commitea junto con la Tarea 2.

## Tarea 2 (PROVISIONAL, reglas): reglas del modelo por feria y mitigaciones

**Archivo:** `app/firestore.rules`. Cambios **aditivos** sobre los bloques nombrados; el resto queda intacto.

**2.1** Debajo de `esVentaNueva()` (`:110-113`) se agregan las funciones de fecha, id de grilla y atribución. `cupoIncrementado` (`:114-120`) se reemplaza por esta versión, que agrega el último conjunto:

```
    // H3 (S1 por feria, 2026-10-29, PROVISIONAL): el día del cupo lo fija el servidor, no el cliente. Las reglas no
    // tienen zona horaria: `request.time` es UTC y sus year()/month()/day() también. Chile continental es UTC-3
    // (horario de verano) o UTC-4 (invierno); sin saber el DST se aceptan los dos desplazamientos. Así, durante la
    // única hora del día en que difieren, valen dos fechas contiguas. Ninguna otra. El cliente calcula la misma
    // fecha con `fechaCupo()` (app/src/lib/cupoDiario.js, America/Santiago).
    function dosDigitos(n) { return n < 10 ? '0' + string(n) : string(n); }
    function fechaIso(t) { return string(t.year()) + '-' + dosDigitos(t.month()) + '-' + dosDigitos(t.day()); }
    function esHoyEnChile(fecha) {
      return fecha == fechaIso(request.time - duration.value(3, 'h'))
        || fecha == fechaIso(request.time - duration.value(4, 'h'));
    }
    // Id de un puesto de la grilla (useFirestore.js `generarPuestosDesdeSectores`/`agregarNuevoPuesto`):
    // `<slug del sector>_<numero>`, y el sufijo es el `numero` del doc. El slug puede traer tildes o ñ.
    function idDeGrilla(puestoId, numero) {
      return puestoId.matches('^[^/]{1,80}_[1-9][0-9]{0,3}$')
        && numero is int
        && puestoId.split('_')[puestoId.split('_').size() - 1] == string(numero);
    }
    // (a) El catálogo base no existe como documentos: `ferias/{f}/puestos/{id}` nace al vender y se borra al
    // liberar. Crear uno solo vale como venta nueva de un id de grilla, con claves acotadas.
    function puestoNuevoDeGrilla(puestoId) {
      let d = request.resource.data;
      return d.keys().hasOnly(['estado', 'venta', 'numero', 'sector', 'fila', 'columna'])
        && d.get('estado', '') == 'vendido'
        && d.get('sector', null) is string && d.sector.size() >= 1 && d.sector.size() <= 80
        && idDeGrilla(puestoId, d.get('numero', null));
    }
    // (a) Puesto extra del mesón: nace `disponible` con la forma exacta de `agregarNuevoPuesto`. Venderlo es un update.
    function extraNuevoDisponible(puestoId) {
      let d = request.resource.data;
      return d.keys().hasOnly(['numero', 'sector', 'estado', 'createdAt', 'esExtra'])
        && d.get('estado', '') == 'disponible'
        && d.get('esExtra', false) == true
        && d.get('sector', null) is string && d.sector.size() >= 1 && d.sector.size() <= 80
        && d.get('createdAt', null) is string && d.createdAt.size() <= 40
        && idDeGrilla(puestoId, d.get('numero', null));
    }
    // (c) La venta nueva queda atribuida a quien la registra; y nadie re-atribuye una venta a otro uid.
    function ventaAtribuida() {
      return mapaVenta(request.resource.data).get('vendedorUid', '') == request.auth.uid;
    }
    function vendedorUidPropio() {
      let v = mapaVenta(request.resource.data);
      let c = v.diff(resource == null ? {} : mapaVenta(resource.data)).affectedKeys();
      return !('vendedorUid' in c) || !('vendedorUid' in v) || v.vendedorUid == request.auth.uid;
    }
    function cupoIncrementado(feriaId) {
      let fecha = request.resource.data.venta.cupoFecha;
      return fecha is string && fecha.matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}$')
        && esHoyEnChile(fecha)
        && existsAfter(rutaCupo(feriaId, fecha))
        && getAfter(rutaCupo(feriaId, fecha)).data.vendidos
           > (exists(rutaCupo(feriaId, fecha)) ? get(rutaCupo(feriaId, fecha)).data.vendidos : 0);
    }
```

**Ojo con el orden.** Las reglas de Firestore permiten llamar funciones declaradas más abajo dentro del mismo `match`, pero `mapaVenta` se define en `:144`. Por claridad, las funciones nuevas que usan `mapaVenta` (`ventaAtribuida`, `vendedorUidPropio`) se ubican **después** de `seguimientoBienFormado` (`:150-161`) y antes de `tocaVentaHecha`. `dosDigitos`, `fechaIso`, `esHoyEnChile`, `idDeGrilla`, `puestoNuevoDeGrilla` y `extraNuevoDisponible` van junto a `cupoIncrementado`.

**2.2** `escrituraPuesto` (`:168-173`) suma dos conjuntos y deja el resto igual. Si el refuerzo S2 lo cambió, se conserva lo de S2 y solo se agregan `vendedorUidPropio()` y `ventaAtribuida()`:

```
    function escrituraPuesto(feriaId, puestoId) {
      return operaFeria(feriaId)
        && seguimientoBienFormado()
        && vendedorUidPropio()
        && (!esVentaNueva() || (cupoIncrementado(feriaId) && ventaAtribuida() && reservaLibreOPropia(feriaId, puestoId)))
        && (!tocaVentaHecha() || operaConTicketDelPuesto(feriaId, puestoId));
    }
```

**2.3** En `match /ferias/{feriaId}` (`:205-214`) se separan `create` y `update`:

```
      match /puestos/{puestoId} {
        allow read: if leeFeria(feriaId);
        allow create: if puestoNuevoDeGrilla(puestoId) && escrituraPuesto(feriaId, puestoId);
        allow update: if escrituraPuesto(feriaId, puestoId);
        allow delete: if operaFeria(feriaId) && operaConTicketDelPuesto(feriaId, puestoId);
      }
      match /puestos_extra/{puestoId} {
        allow read: if leeFeria(feriaId);
        allow create: if operaFeria(feriaId) && extraNuevoDisponible(puestoId);
        allow update: if escrituraPuesto(feriaId, puestoId);
        allow delete: if operaFeria(feriaId) && operaConTicketDelPuesto(feriaId, puestoId);
      }
```

(Las líneas `delete` quedan como estén tras el refuerzo S2.)

**2.4** `match /cupos_diarios/{fecha}` (`:242-254`): se agrega `&& esHoyEnChile(fecha)` justo después de `fecha.matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}$')` en `allow create, update`.

**2.5** Ficha por feria. Dentro de `match /ferias/{feriaId}`, después de `match /cupos_diarios`, va el nuevo bloque. Sus funciones se declaran junto a las del puesto, a nivel de `match /databases/...`:

```
    // --- Ficha por RUT, POR FERIA (S1 por feria, decisión de César 2026-10-29, PROVISIONAL) -----------------
    // `ferias/{feriaId}/personas/{rutId}`: datos de la persona que esta feria anotó al venderle, para autollenar
    // el formulario de venta de ESTA feria. No hay PII compartida entre ferias: quien opera la feria la lee
    // (ya ve las mismas ventas con su comprador). Para escribirla hace falta un puesto de esta feria YA vendido
    // (estado previo: `exists/get`, no `existsAfter`) a este RUT: la base de licitud (Ley 21.719) es la venta,
    // y la venta ya pasó por el cupo del día, el id de grilla y `vendedorUid`. `devs` queda exento.
    function fichaFeriaValida(rutId) {
      let d = request.resource.data;
      return rutId.matches('^[0-9]{7,8}[0-9K]$')
        && d.keys().hasOnly(['nombrePersona', 'rut', 'telefono', 'email', 'giro', 'tipoProcedencia',
             'direccion', 'comunaOrigen', 'edad', 'genero', 'actualizado', 'origenPuesto', 'origenExtra'])
        && d.get('actualizado', null) == request.time;
    }
    function ventaDeLaFeriaRespaldaFicha(feriaId, rutId) {
      let d = request.resource.data;
      let coleccion = d.get('origenExtra', false) == true ? 'puestos_extra' : 'puestos';
      let puesto = /databases/$(database)/documents/ferias/$(feriaId)/$(coleccion)/$(d.get('origenPuesto', '-'));
      return d.get('origenPuesto', null) is string && d.origenPuesto.matches('^[^/]{1,100}$')
        && d.get('origenExtra', false) is bool
        && exists(puesto)
        && get(puesto).data.get('estado', '') == 'vendido'
        && get(puesto).data.venta.get('rut', '').replace('[^0-9kK]', '').upper() == rutId;
    }
```

```
      match /personas/{rutId} {
        allow get: if operaFeria(feriaId);
        allow list: if false;
        allow create, update: if operaFeria(feriaId) && fichaFeriaValida(rutId)
          && (esRol(['devs']) || ventaDeLaFeriaRespaldaFicha(feriaId, rutId));
        allow delete: if esRol(['devs']);
      }
```

**2.6** Modelo viejo. Se reemplaza **todo** el bloque `:257-305`: el comentario S1, `personaEnMisFerias`, `personaValida`, `ventaRespaldaFicha`, `feriasSoloConOrigen` y `match /personas/{rutId}`. Queda así:

```
    // Modelo viejo de la ficha (`personas/{rutId}`, global): CERRADO desde S1 por feria (2026-10-29, PROVISIONAL).
    // Los datos se migran a `ferias/{feriaId}/personas/{rutId}` con seed/migrar-personas-por-feria.mjs (Admin SDK,
    // no pasa por reglas). Solo `devs` lo lee (verificar la migración) y lo borra; el borrado masivo es un paso aparte.
    match /personas/{rutId} {
      allow get: if esRol(['devs']);
      allow list, create, update: if false;
      allow delete: if esRol(['devs']);
    }
```

**2.7** Cabecera del archivo (`:1-33`): en el bloque de roles se agrega una línea, sin tocar el texto del ticket:

```
// Fichas por RUT: `ferias/{feriaId}/personas/{rutId}` (por feria, S1 2026-10-29); `personas/{rutId}` queda cerrado.
```

**Presupuesto de `get` (máx. 10 por request, 20 por batch):**
- Venta nueva: usuario, feria (`limiteDiario`), cupo antes y después, reserva y ticket (solo si hay venta hecha), todo ≤ 7 por documento.
- Ficha: usuario y puesto, 2.

**Verificación:**

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/s1PorFeria.rules.test.js" 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: `Test Files  1 passed (1)`, con todos los `it` en verde.

**Criterios de aceptación:**
- [ ] Todos los `it` de `s1PorFeria.rules.test.js` pasan.
- [ ] `git diff app/firestore.rules` solo toca los bloques nombrados en 2.1 a 2.7. Ninguna línea del ticket ni de `codigos_autorizacion` cambia.
- [ ] No queda ninguna referencia a `feriasIds`, `origenFeria`, `personaEnMisFerias` ni `ventaRespaldaFicha(` en `app/firestore.rules`. Se comprueba con `grep -n "feriasIds\|origenFeria\|personaEnMisFerias\|ventaRespaldaFicha(" app/firestore.rules`, que debe salir vacío.

**Commit** (después de la Tarea 3, cuando la suite completa esté verde; ver 3.4):
`git commit --only -- app/firestore.rules app/tests/reglas/s1PorFeria.rules.test.js <archivos de la Tarea 3>`, con el mensaje `fix(reglas): fichas por RUT por feria, puesto nace solo como venta de grilla, cupo del día del servidor y venta atribuida (S1 por feria, PROVISIONAL)`.

## Tarea 3 (PROVISIONAL, reglas): adaptar los tests de reglas existentes al modelo nuevo

Solo cambian **fixtures** (fecha, id de grilla, `vendedorUid`, forma del extra). Una aserción se invierte solo en los casos listados abajo, y siempre con un comentario `// S1 por feria (H3/H1): ...`.

**3.1 Helper `app/tests/helpers/cierre.js`.** `FECHA` pasa a ser el día de Chile de hoy:

```js
import { fechaCupo } from "../../src/lib/cupoDiario.js";

export const FECHA = fechaCupo();
```

Así, los tests que siembran ventas con `FECHA` y luego operan sobre ellas siguen siendo coherentes.

**3.2 Archivos del modelo viejo:**
- `app/tests/reglas/personasFeria.rules.test.js` y `app/tests/reglas/strixCierreS1.rules.test.js` se **borran** (`git rm`). Sus escenarios quedaron reescritos para el modelo por feria en `s1PorFeria.rules.test.js`.
- `app/tests/reglas/personas.rules.test.js` se reescribe completo. Conserva la cabecera de entorno del archivo actual (`:1-38`: puerto de `FIRESTORE_EMULATOR_HOST`, `U`, `db`, `anon`) y queda solo este `describe`. El `beforeEach` siembra `personas/123456785` como hoy.

```js
describe("personas/{rutId} (modelo viejo): cerrado tras S1 por feria", () => {
  it("solo devs lee; nadie lista", async () => {
    await assertSucceeds(getDoc(doc(db("dev"), "personas", "123456785")));
    for (const uid of ["admin", "alcalde", "vend"]) await assertFails(getDoc(doc(db(uid), "personas", "123456785")));
    await assertFails(getDoc(doc(anon(), "personas", "123456785")));
    await assertFails(getDocs(collection(db("dev"), "personas")));
  });
  it("nadie crea ni actualiza, ni devs", async () => {
    for (const uid of ["dev", "admin", "vend"]) {
      await assertFails(setDoc(doc(db(uid), "personas", "765432106"), ficha()));
      await assertFails(setDoc(doc(db(uid), "personas", "123456785"), { telefono: "+56 9 0000 0000" }, { merge: true }));
    }
  });
  it("solo devs borra", async () => {
    await assertFails(deleteDoc(doc(db("admin"), "personas", "123456785")));
    await assertFails(deleteDoc(doc(db("vend"), "personas", "123456785")));
    await assertSucceeds(deleteDoc(doc(db("dev"), "personas", "123456785")));
  });
});
```

**3.3 Fixtures de venta nueva.** Lista conocida, hecha con grep. Se corre la suite y se corrige todo lo que falle **por** fecha, id o `vendedorUid`.
- `app/tests/reglas/firestore.rules.test.js:144-150` y `:170-176`:
  - ids `"2"` y `"3"` pasan a `"molino_2"` y `"molino_3"`;
  - la fecha `"2026-11-10"` pasa a `fechaCupo()`, importado de `../../src/lib/cupoDiario.js`;
  - en `venta` se agrega `vendedorUid: "vend"` y `vendedorUid: "admin"`;
  - `puestoId` del cupo pasa al id nuevo.
  - En `:152` (extra), `"e1"` con `{ estado: "disponible" }` pasa a `"molino_1001"` con `{ numero: 1001, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-10-29T12:00:00.000Z" }`.
- `app/tests/reglas/inscripciones.rules.test.js`, `describe("cupo diario")`:
  - `venta(fecha)` agrega `vendedorUid` según el `db(uid)` que escribe. Se agrega un parámetro `uid` al helper.
  - Toda fecha `"2026-11-10"` usada en una venta nueva o en el contador que se incrementa (siembra incluida) pasa a `fechaCupo()`.
  - **Importante:** "el contador no supera limiteDiario" y "feria sin limiteDiario" deben sembrar y vender en la MISMA fecha `fechaCupo()`. Si no, `assertFails` pasaría por la fecha y no por el tope. Eso es un falso verde.
  - Las siembras de ventas ya hechas con `"2026-11-09"` (sobrescritura, liberar) pueden quedar como están: no son ventas nuevas.
- `app/tests/reglas/cuposCodigos.rules.test.js:12` y `:26-38`:
  - `const FECHA = fechaCupo();`;
  - en `vender()` el id por defecto `"m1"` pasa a `"molino_1"`, con `numero: 1` y `vendedorUid: uid` en `venta`;
  - con `extra: true`, el puesto extra se siembra antes como `disponible` con la forma de `extraNuevoDisponible`. La venta es un update.
  - El caso `cupoFecha: "2026-11-11"` ("venta.cupoFecha distinta de la fecha del cupo falla") sigue fallando, ahora además por H3. Se deja igual.
- `app/tests/reglas/reservas.rules.test.js:22-27`: la `venta` usa `cupoFecha: fechaCupo()` y `vendedorUid` del que escribe, y los ids siguen siendo `molino_N`. Se revisa que el número coincida con el sufijo: la constante usa `numero: 5`, así que para cada `puestoId` se usa `numero` igual a su sufijo.
- `app/tests/reglas/strixCierreS2.rules.test.js` y `app/tests/reglas/strixRefuerzoS2.rules.test.js`:
  - `FECHA` ya viene del helper (3.1);
  - las ventas nuevas en batch (`n1`) pasan a `molino_5` con `numero: 5` y `vendedorUid`;
  - las ventas sembradas con `sembrar` no cambian.
  - **No se toca ninguna aserción de ticket.**
- `app/tests/reglas/ticketVendedor.rules.test.js` y `ticketAutorizacion.rules.test.js`: solo si fallan por id o fecha de una venta nueva, y con el mismo criterio.
- `app/tests/reglas/panelVentas.rules.test.js`: usa el `registrarVentasConCupo` real. Pasa después de la Tarea 4, que estampa `vendedorUid`. En la Tarea 4 se agrega una aserción.

**3.4 Verificación de la suite completa de reglas:**

```bash
cd app && npm run test:reglas 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: todos los archivos pasan (`Test Files  N passed (N)`, sin `failed`), salvo `panelVentas.rules.test.js`, que puede fallar **solo** por `vendedorUid` hasta la Tarea 4. Si es así, se anota en `verificacion.txt` y el commit de reglas se hace igual, como "pendiente de Tarea 4". La Tarea 4 lo deja verde.

**Criterios:**
- [ ] Ninguna aserción `assertSucceeds` pasó a `assertFails` (ni al revés) fuera de los casos con comentario `S1 por feria`.
- [ ] `grep -rn "\"2026-11-10\"" app/tests/reglas` solo aparece en siembras de ventas ya hechas, nunca en una venta nueva.

**Commit:** el de la Tarea 2 (reglas + test nuevo + tests adaptados + helper + borrados).

## Tarea 4: cliente: ficha por feria, autocompletado por feria y venta atribuida

**Test primero.** El archivo `app/tests/unit/gestionPuestosPersonasFeria.test.js` se reemplaza completo:

```js
// app/tests/unit/gestionPuestosPersonasFeria.test.js
// S1 por feria (2026-10-29, PROVISIONAL): la ficha por RUT vive en `ferias/{feriaId}/personas/{rutId}`.
// El panel la escribe en la feria de la venta (con el puesto de origen) y el formulario la busca en esa feria.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { CAMPOS_FICHA, fichaDesdeVenta } from "../../src/lib/personas.js";

const src = readFileSync(new URL("../../src/components/GestionPuestos.jsx", import.meta.url), "utf8");
const hook = readFileSync(new URL("../../src/hooks/useFirestore.js", import.meta.url), "utf8");

function cuerpo(fuente, inicio, fin = "\n  const ") {
  const i = fuente.indexOf(inicio);
  expect(i, `falta ${inicio}`).toBeGreaterThan(-1);
  const j = fuente.indexOf(fin, i + inicio.length);
  return fuente.slice(i, j === -1 ? undefined : j);
}

describe("ficha por RUT por feria", () => {
  it("guardarFichaPersona escribe en la feria de la venta, con su puesto de origen y con merge", () => {
    const c = cuerpo(src, "const guardarFichaPersona = ");
    expect(c).toContain("if (!rutId || !currentFeriaId || !puestoOrigen?.id) return;");
    expect(c).toContain('doc(db, "ferias", currentFeriaId, "personas", rutId)');
    expect(c).toContain("origenPuesto: puestoOrigen.id");
    expect(c).toContain("origenExtra: puestoOrigen.esExtra === true");
    expect(c).toContain("actualizado: serverTimestamp()");
    expect(c).toContain("{ merge: true }");
    expect(c).not.toContain("feriasIds");
    expect(c).not.toContain("origenFeria");
    expect(c).not.toContain('doc(db, "personas"');
  });
  it("GestionPuestos ya no importa arrayUnion ni usa la ficha global", () => {
    expect(src).not.toMatch(/\barrayUnion\b/);
    expect(src).not.toContain('doc(db, "personas"');
  });
  it("el autocompletado busca la ficha en la feria del formulario", () => {
    const c = cuerpo(src, "const buscarFichaPorRut = ");
    expect(c).toContain("if (!rutId || !feriaId) return;");
    expect(c).toContain('getDoc(doc(db, "ferias", feriaId, "personas", rutId))');
  });
  it("VentaDrawer recibe la feria actual", () => {
    expect(src).toMatch(/const VentaDrawer = \(\{[^}]*\bferiaId\b[^}]*\}\) =>/);
    expect(src).toContain("feriaId={currentFeriaId}");
  });
  it("handleSaveVenta pasa el primer puesto vendido como origen de la ficha", () => {
    expect(src).toContain("await guardarFichaPersona(ventaData, puestosAVender[0]);");
  });
  it("registrarVentasConCupo atribuye la venta al uid de la sesión y no vende sin sesión", () => {
    const c = cuerpo(hook, "export async function registrarVentasConCupo", "\n}\n");
    expect(c).toContain("const uid = auth.currentUser?.uid;");
    expect(c).toContain("if (!uid) throw new Error(");
    expect(c).toContain("const venta = { ...ventaData, cupoFecha: fecha, vendedorUid: uid };");
  });
  it("feriasIds no es un campo de la ficha", () => {
    expect(CAMPOS_FICHA).not.toContain("feriasIds");
    expect(fichaDesdeVenta({ nombrePersona: "Ana", feriasIds: ["f9"] })).toEqual({ nombrePersona: "Ana" });
  });
});
```

En `app/tests/unit/ventaFormAutollenado.test.js:61`, `expect(fuente).toContain('doc(db, "personas"');` pasa a `expect(fuente).toContain('doc(db, "ferias", feriaId, "personas", rutId)');`.

En `app/tests/reglas/panelVentas.rules.test.js`, dentro de "el contador del cupo sube al vender" y después de `expect(vendido.data().venta.nombrePersona).toBe("Ana");`, se agrega:

```js
    expect(vendido.data().venta.vendedorUid).toBe(UID_OPERADOR);
```

**Implementación:**
1. `app/src/hooks/useFirestore.js`, en `registrarVentasConCupo` (`:1239-1300`):
   - justo después de `const cuantos = lista.length;` se agrega:
     ```js
       // S1 por feria (c): las reglas exigen `venta.vendedorUid == request.auth.uid` en toda venta nueva.
       const uid = auth.currentUser?.uid;
       if (!uid) throw new Error("La sesión no es válida: vuelve a iniciar sesión para vender.");
     ```
   - en el bucle, `const venta = { ...ventaData, cupoFecha: fecha };` pasa a ser `const venta = { ...ventaData, cupoFecha: fecha, vendedorUid: uid };`.
   - El JSDoc de la función suma una línea: "La venta queda atribuida a `auth.currentUser.uid` (`venta.vendedorUid`)".
2. `app/src/components/GestionPuestos.jsx`:
   - `:75`: se quita `arrayUnion` del import de `firebase/firestore`.
   - `VentaDrawer` (`:136-149`) suma la prop `feriaId` a la desestructuración.
   - `buscarFichaPorRut` (`:201-206`):
     ```js
       const buscarFichaPorRut = async () => {
         const rutId = normalizarRut(formData.rut || "");
         // S1 por feria: la ficha es la que anotó ESTA feria; sin feria no hay ficha que buscar.
         if (!rutId || !feriaId) return;
         try {
           const fichaDoc = await getDoc(doc(db, "ferias", feriaId, "personas", rutId));
     ```
     El resto de la función queda igual.
   - `guardarFichaPersona` (`:1353-1374`):
     ```js
       const guardarFichaPersona = async (ventaData, puestoOrigen) => {
         const rutId = normalizarRut(ventaData.rut);
         // S1 por feria (2026-10-29, PROVISIONAL): la ficha vive en la feria de la venta
         // (`ferias/{feriaId}/personas/{rutId}`) y las reglas exigen que `origenPuesto` nombre un puesto de esa feria
         // YA vendido a este RUT. Se escribe después de la venta y fuera de su transacción: si la ficha se rechaza,
         // la venta no se pierde.
         if (!rutId || !currentFeriaId || !puestoOrigen?.id) return;
         try {
           await setDoc(
             doc(db, "ferias", currentFeriaId, "personas", rutId),
             {
               ...fichaDesdeVenta(ventaData),
               origenPuesto: puestoOrigen.id,
               origenExtra: puestoOrigen.esExtra === true,
               actualizado: serverTimestamp(),
             },
             { merge: true },
           );
         } catch (error) {
           console.warn("[GestionPuestos] No se pudo guardar la ficha por RUT:", error);
         }
       };
     ```
   - En `<VentaDrawer` (`:2846-2865`) se agrega `feriaId={currentFeriaId}` después de `puestos={selectedPuestos}`.
3. `app/src/lib/personas.js:1-10`: el comentario de cabecera dice `ferias/{feriaId}/personas/{rutId}` en vez de `personas/{rutId}`. No hay cambios de código.

**Verificación:**

```bash
cd app && npm run test:unit 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
cd app && npm run test:reglas 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
cd app && npm run build 2>&1 | tail -5 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: `test:unit` y `test:reglas` con `failed` en 0, y build con `Complete!` y sin errores.

**Criterios:**
- [ ] `grep -rn '"personas"' app/src` solo muestra `doc(db, "ferias", ..., "personas", rutId)` (2 apariciones).
- [ ] `panelVentas.rules.test.js` está verde con la aserción de `vendedorUid`.

**Commit:** `git commit --only -- app/src/hooks/useFirestore.js app/src/components/GestionPuestos.jsx app/src/lib/personas.js app/tests/unit/gestionPuestosPersonasFeria.test.js app/tests/unit/ventaFormAutollenado.test.js app/tests/reglas/panelVentas.rules.test.js`, con el mensaje `fix(cliente): ficha por RUT por feria, autocompletado de la misma feria y venta atribuida al uid (S1 por feria, PROVISIONAL)`.

## Tarea 5: script de migración idempotente `personas/{rut}` → `ferias/{feriaId}/personas/{rut}`

**Ubicación.** Se sigue el patrón de `seed/poblar-personas.mjs` (Admin SDK, guarda contra el proyecto original, solo conteos, sin PII por consola) y de `seed/lib/` (lógica pura) y `seed/tests/` (vitest).

**Archivos nuevos:**
- `seed/lib/migracionPersonas.mjs`: lógica pura.
- `seed/migrar-personas-por-feria.mjs`: CLI.
- `seed/tests/migracionPersonas.test.mjs`: unitario puro.
- `seed/tests/emulador/migrarPersonasPorFeria.emu.test.mjs`: contra el emulador; se salta solo si no hay `FIRESTORE_EMULATOR_HOST`.
- En `seed/package.json` se agregan los scripts `"migrar-personas": "node migrar-personas-por-feria.mjs"` y `"migrar-personas:escribir": "node migrar-personas-por-feria.mjs --escribir"`.

**Decisiones del script:**
- **Por defecto simula** (`--dry-run` se acepta como alias explícito y no cambia nada). Solo escribe con `--escribir`.
- Las fuentes son `personas/*` y las ventas vendidas de cada feria (`collectionGroup('puestos')` y `('puestos_extra')` con `estado == 'vendido'`, cuya feria es `doc.ref.parent.parent?.id`; las raíz legacy se ignoran).
- Por cada ficha con `feriasIds` (lista), se hace una copia en cada `feriaId` de la lista que tenga forma de id (`^[A-Za-z0-9_-]{1,100}$`) y cuya feria **exista**.
- Con `--solo-con-venta`, además, solo donde esa feria tenga una venta a ese RUT. Esto mitiga `feriasIds` contaminados por H1 antes del cierre. César decide según el conteo `sinVentaEnFeria` de la simulación.
- **Datos copiados:** solo `CAMPOS_FICHA` (de `app/src/lib/personas.js`) más `actualizado`. Se conserva el original si es un Timestamp; si no, `Timestamp.now()`. **Nunca** se copian `feriasIds`, `origenFeria`, `origenPuesto` ni `origenExtra`.
- **Idempotente:** usa `docRef.create(datos)`. Si el destino ya existe (lo escribió el cliente nuevo, otra corrida o `poblar-personas`), **no lo pisa** y cuenta `yaExistia`. Una segunda corrida da `copiadas: 0`.
- **NO borra** `personas/{rut}`.
- Las fichas sin `feriasIds` (legacy) se cuentan en `sinFeriasIds` y no se copian.
- Los RUT con id inválido se cuentan en `rutInvalido` y tampoco se copian.
- Por consola salen solo conteos.

**`seed/lib/migracionPersonas.mjs` (literal):**

```js
// seed/lib/migracionPersonas.mjs
// Lógica pura de la migración S1 por feria: `personas/{rutId}` (global, con `feriasIds`) →
// `ferias/{feriaId}/personas/{rutId}`. Sin Firebase: recibe los datos ya leídos y devuelve qué copiar.
// Ley 21.719: solo se copian los campos de la persona (CAMPOS_FICHA) a las ferias que la anotaron; nunca
// `feriasIds` ni `origen*`. Las fichas legacy sin `feriasIds` no se asignan a ninguna feria.
import { CAMPOS_FICHA } from '../../app/src/lib/personas.js';

const ID_FERIA = /^[A-Za-z0-9_-]{1,100}$/;
const ID_RUT = /^[0-9]{7,8}[0-9K]$/;

/**
 * @param {object} p
 * @param {Array<{id: string, data: object}>} p.personas  docs de `personas`
 * @param {Set<string>} p.ferias                          ids de `ferias` que existen
 * @param {Set<string>} p.destinosExistentes              claves `${feriaId}/${rutId}` ya presentes
 * @param {Map<string, Set<string>>} p.ventasPorFeria     feriaId → rutIds con venta vendida en esa feria
 * @param {boolean} [p.soloConVenta]
 * @returns {{ copias: Array<{feriaId: string, rutId: string, datos: object}>, conteos: Record<string, number> }}
 */
export function planificarMigracion({ personas, ferias, destinosExistentes, ventasPorFeria, soloConVenta = false }) {
  const conteos = { fichas: 0, rutInvalido: 0, sinFeriasIds: 0, feriaInvalida: 0, feriaInexistente: 0,
    sinVentaEnFeria: 0, omitidasSinVenta: 0, yaExistia: 0, aCopiar: 0 };
  const copias = [];
  for (const { id: rutId, data } of personas || []) {
    conteos.fichas++;
    if (!ID_RUT.test(rutId)) { conteos.rutInvalido++; continue; }
    const lista = Array.isArray(data?.feriasIds) ? [...new Set(data.feriasIds)] : null;
    if (!lista || lista.length === 0) { conteos.sinFeriasIds++; continue; }
    const datos = {};
    for (const campo of CAMPOS_FICHA) if (data[campo] !== undefined) datos[campo] = data[campo];
    if (data.actualizado !== undefined) datos.actualizado = data.actualizado;
    for (const feriaId of lista) {
      if (typeof feriaId !== 'string' || !ID_FERIA.test(feriaId)) { conteos.feriaInvalida++; continue; }
      if (!ferias.has(feriaId)) { conteos.feriaInexistente++; continue; }
      const conVenta = ventasPorFeria.get(feriaId)?.has(rutId) === true;
      if (!conVenta) {
        conteos.sinVentaEnFeria++;
        if (soloConVenta) { conteos.omitidasSinVenta++; continue; }
      }
      if (destinosExistentes.has(`${feriaId}/${rutId}`)) { conteos.yaExistia++; continue; }
      copias.push({ feriaId, rutId, datos: { ...datos } });
      conteos.aCopiar++;
    }
  }
  return { copias, conteos };
}
```

**`seed/tests/migracionPersonas.test.mjs` (literal, se escribe primero):**

```js
// seed/tests/migracionPersonas.test.mjs — lógica pura de la migración S1 por feria.
import { describe, it, expect } from "vitest";
import { planificarMigracion } from "../lib/migracionPersonas.mjs";

const base = (o = {}) => ({
  personas: [], ferias: new Set(["f1", "f2"]), destinosExistentes: new Set(), ventasPorFeria: new Map(), ...o,
});
const ficha = (extra = {}) => ({ nombrePersona: "Ana", rut: "12.345.678-5", telefono: "+56 9 1", ...extra });

describe("planificarMigracion", () => {
  it("una copia por feria de feriasIds, solo con los campos de la persona", () => {
    const { copias, conteos } = planificarMigracion(base({
      personas: [{ id: "123456785", data: ficha({ feriasIds: ["f1", "f2", "f1"], origenFeria: "f1", origenPuesto: "p", origenExtra: false, actualizado: "T" }) }],
    }));
    expect(copias.map((c) => c.feriaId)).toEqual(["f1", "f2"]);
    expect(copias[0].datos).toEqual({ nombrePersona: "Ana", rut: "12.345.678-5", telefono: "+56 9 1", actualizado: "T" });
    expect(conteos.aCopiar).toBe(2);
  });
  it("legacy sin feriasIds, RUT inválido, feria inválida o inexistente: no se copian", () => {
    const { copias, conteos } = planificarMigracion(base({
      personas: [
        { id: "123456785", data: ficha() },
        { id: "abc", data: ficha({ feriasIds: ["f1"] }) },
        { id: "76543216", data: ficha({ feriasIds: ["../x", "f9", 3] }) },
      ],
    }));
    expect(copias).toEqual([]);
    expect(conteos).toMatchObject({ fichas: 3, sinFeriasIds: 1, rutInvalido: 1, feriaInvalida: 2, feriaInexistente: 1 });
  });
  it("idempotente: no pisa un destino que ya existe", () => {
    const { copias, conteos } = planificarMigracion(base({
      personas: [{ id: "123456785", data: ficha({ feriasIds: ["f1", "f2"] }) }],
      destinosExistentes: new Set(["f1/123456785"]),
    }));
    expect(copias.map((c) => c.feriaId)).toEqual(["f2"]);
    expect(conteos.yaExistia).toBe(1);
  });
  it("cuenta las ferias sin venta del RUT y, con soloConVenta, las omite", () => {
    const entrada = base({
      personas: [{ id: "123456785", data: ficha({ feriasIds: ["f1", "f2"] }) }],
      ventasPorFeria: new Map([["f1", new Set(["123456785"])]]),
    });
    expect(planificarMigracion(entrada).conteos.sinVentaEnFeria).toBe(1);
    const estricta = planificarMigracion({ ...entrada, soloConVenta: true });
    expect(estricta.copias.map((c) => c.feriaId)).toEqual(["f1"]);
    expect(estricta.conteos.omitidasSinVenta).toBe(1);
  });
});
```

**`seed/migrar-personas-por-feria.mjs` (estructura obligatoria):**
- Copia de `poblar-personas.mjs`:
  - `PROYECTO_ORIGINAL = 'venta-puestos'`, que aborta siempre;
  - `PROYECTO_EMULADOR = 'venta-puestos-rescate'`;
  - `--proyecto <id>` obligatorio fuera del emulador;
  - `abortar()`.
- `parsearArgs` acepta exactamente `--escribir`, `--dry-run`, `--solo-con-venta` y `--proyecto <id>`. Con `--escribir` y `--dry-run` juntos, aborta.
- Lecturas:
  - `db.collection('personas').get()`;
  - `db.collection('ferias').select().get()`, que da el set de ids;
  - `db.collectionGroup('personas').select().get()`: solo cuentan los docs cuyo `ref.parent.parent?.parent?.id === 'ferias'`, con clave `${feriaId}/${rutId}`;
  - ventas: `collectionGroup('puestos'|'puestos_extra').where('estado','==','vendido')`, con `feriaId = ref.parent.parent?.id` (se salta `null`) y `rutIdDeVenta(venta)` de `./lib/fichasPersonas.mjs`.
- Llama a `planificarMigracion` e imprime **solo** `conteos` (una línea por clave, prefijo `[migrar-personas]`).
- Sin `--escribir`, imprime `simulación: no se escribió nada (usá --escribir para aplicar).` y termina con 0.
- Con `--escribir`, por cada copia ejecuta `await db.doc(\`ferias/${feriaId}/personas/${rutId}\`).create({ ...datos, actualizado: esTimestamp(datos.actualizado) ? datos.actualizado : Timestamp.now() })`:
  - si el error es `code === 6` (ALREADY_EXISTS), suma `yaExistiaAlEscribir`;
  - cualquier otro error aborta e informa cuántas se escribieron.
- Al final imprime `copiadas: N`. **Nunca** borra ni actualiza `personas/*`.

**`seed/tests/emulador/migrarPersonasPorFeria.emu.test.mjs` (literal):**

```js
// Migración S1 por feria contra el emulador: idempotente, no borra el origen, sin PII por consola.
import { describe, it, expect, beforeAll } from "vitest";
import { execFileSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { initializeApp } from "firebase-admin/app";
import { getFirestore, Timestamp } from "firebase-admin/firestore";

const HOST = process.env.FIRESTORE_EMULATOR_HOST;
const PROYECTO = "demo-migrar-personas";
const SCRIPT = fileURLToPath(new URL("../../migrar-personas-por-feria.mjs", import.meta.url));
const correr = (...args) => execFileSync(process.execPath, [SCRIPT, "--proyecto", PROYECTO, ...args],
  { env: { ...process.env, FIRESTORE_EMULATOR_HOST: HOST }, encoding: "utf8" });

describe.skipIf(!HOST)("migrar-personas-por-feria (emulador)", () => {
  let db;
  beforeAll(async () => {
    db = getFirestore(initializeApp({ projectId: PROYECTO }, "migrar-test"));
    await fetch(`http://${HOST}/emulator/v1/projects/${PROYECTO}/databases/(default)/documents`, { method: "DELETE" });
    const t = Timestamp.fromMillis(1_700_000_000_000);
    await db.doc("ferias/f1").set({ nombre: "F1" });
    await db.doc("ferias/f2").set({ nombre: "F2" });
    await db.doc("personas/123456785").set({ nombrePersona: "Ana Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678",
      feriasIds: ["f1", "f2", "f9"], origenFeria: "f1", origenPuesto: "molino_1", origenExtra: false, actualizado: t });
    await db.doc("personas/76543216").set({ nombrePersona: "Legacy Sintética", rut: "7.654.321-6" });
    await db.doc("ferias/f2/personas/123456785").set({ nombrePersona: "Ya escrita por el cliente nuevo", actualizado: t });
    await db.doc("ferias/f1/puestos/molino_1").set({ estado: "vendido", venta: { rut: "12.345.678-5" } });
  });

  it("simulación por defecto: no escribe nada y no imprime PII", async () => {
    const salida = correr();
    expect(salida).toContain("simulación");
    expect(salida).not.toMatch(/Ana|Legacy|12\.345|\+56/);
    expect((await db.doc("ferias/f1/personas/123456785").get()).exists).toBe(false);
  });
  it("--escribir copia a f1, no pisa f2, ignora f9 y la legacy, y no borra el origen", async () => {
    const salida = correr("--escribir");
    expect(salida).toContain("copiadas: 1");
    const f1 = (await db.doc("ferias/f1/personas/123456785").get()).data();
    expect(f1).toMatchObject({ nombrePersona: "Ana Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678" });
    expect(f1.feriasIds).toBeUndefined();
    expect(f1.origenFeria).toBeUndefined();
    expect(f1.origenPuesto).toBeUndefined();
    expect(f1.actualizado.toMillis()).toBe(1_700_000_000_000);
    expect((await db.doc("ferias/f2/personas/123456785").get()).data().nombrePersona).toBe("Ya escrita por el cliente nuevo");
    expect((await db.doc("ferias/f9/personas/123456785").get()).exists).toBe(false);
    expect((await db.collectionGroup("personas").where("nombrePersona", "==", "Legacy Sintética").get()).size).toBe(1);
    expect((await db.doc("personas/123456785").get()).exists).toBe(true);
  });
  it("idempotente: la segunda corrida no copia nada", () => {
    expect(correr("--escribir")).toContain("copiadas: 0");
  });
  it("aborta contra el proyecto original", () => {
    expect(() => execFileSync(process.execPath, [SCRIPT, "--proyecto", "venta-puestos"],
      { env: { ...process.env, FIRESTORE_EMULATOR_HOST: HOST }, encoding: "utf8", stdio: "pipe" })).toThrow();
  });
});
```

**Verificación:**

```bash
cd seed && npx vitest run tests/migracionPersonas.test.mjs 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
cd seed && npx --yes firebase-tools@15.34.0 emulators:exec --config ../app/firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/emulador" 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
cd seed && npx vitest run 2>&1 | tail -5 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada:
- los dos primeros comandos dan `passed` y 0 `failed`;
- el tercero (sin emulador) pasa todo, con el archivo `.emu.test.mjs` como `skipped`.

**Criterios:**
- [ ] `grep -n "delete\|\.update(\|\.set(" seed/migrar-personas-por-feria.mjs` no muestra escrituras sobre `personas/` (solo el `.create(` sobre `ferias/.../personas/`).
- [ ] Ningún `console.log` del script imprime datos de un documento, solo conteos.

**Commit:** `git commit --only -- seed/lib/migracionPersonas.mjs seed/migrar-personas-por-feria.mjs seed/tests/migracionPersonas.test.mjs seed/tests/emulador/migrarPersonasPorFeria.emu.test.mjs seed/package.json`, con el mensaje `feat(seed): migración idempotente de fichas personas/{rut} a ferias/{feriaId}/personas/{rut}, con simulación por defecto (S1 por feria)`.

## Tarea 6: `poblar-personas.mjs` escribe por feria (recupera las fichas legacy desde las ventas)

**Por qué.** Si se deja como está, el script repuebla el modelo viejo, que ya está cerrado. Además es la vía para recuperar las fichas legacy sin `feriasIds`: las reconstruye desde las ventas vendidas de cada feria, que son su base de licitud.

**Test primero**, en `seed/tests/fichasPersonas.test.mjs`. Se agrega un `describe` para la nueva función pura `agruparFichasPorFeriaYRut(ventas)` de `seed/lib/fichasPersonas.mjs`:

```js
describe("agruparFichasPorFeriaYRut", () => {
  it("agrupa por feria y RUT con la ficha más reciente; ignora ventas sin feria (raíz legacy)", () => {
    const ventas = [
      { feriaId: "f1", venta: { rut: "12.345.678-5", nombrePersona: "Vieja", fechaVenta: "2026-01-01" } },
      { feriaId: "f1", venta: { rut: "12.345.678-5", nombrePersona: "Nueva", fechaVenta: "2026-02-01" } },
      { feriaId: "f2", venta: { rut: "12.345.678-5", nombrePersona: "Otra feria", fechaVenta: "2026-01-15" } },
      { feriaId: null, venta: { rut: "7.654.321-6", nombrePersona: "Raíz", fechaVenta: "2026-01-01" } },
    ];
    const m = agruparFichasPorFeriaYRut(ventas);
    expect([...m.keys()].sort()).toEqual(["f1/123456785", "f2/123456785"]);
    expect(m.get("f1/123456785").ficha.nombrePersona).toBe("Nueva");
    expect(m.get("f1/123456785")).toMatchObject({ feriaId: "f1", rutId: "123456785" });
  });
});
```

Se agrega `agruparFichasPorFeriaYRut` al import del archivo de test.

**Implementación:**
- En `seed/lib/fichasPersonas.mjs` se agrega `agruparFichasPorFeriaYRut(ventas)`. Usa la misma lógica que `agruparFichasPorRut`, pero:
  - la clave es `${feriaId}/${rutId}`;
  - el valor es `{ feriaId, rutId, ficha, fechaVenta }`;
  - se salta todo `feriaId` falsy.
  - `agruparFichasPorRut` queda (la usan sus tests).
- En `seed/poblar-personas.mjs`:
  - `leerVentas` agrega `feriaId: doc.ref.parent.parent?.id ?? null` a cada item;
  - `main` usa `agruparFichasPorFeriaYRut`, imprime `ventas sin feria (raíz legacy, no se escriben)` y escribe en `db.doc(\`ferias/${feriaId}/personas/${rutId}\`).set({ ...ficha, actualizado: Timestamp.now() }, { merge: true })`.
  - La cabecera del archivo dice `ferias/{feriaId}/personas/{rutId}` y explica que ya no escribe `personas/{rutId}`.

**Verificación:**

```bash
cd seed && npx vitest run 2>&1 | tail -5 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: todo `passed` (el `.emu` como `skipped`).

**Criterios:**
- [ ] `grep -n "collection('personas')" seed/poblar-personas.mjs` sale vacío.

**Commit:** `git commit --only -- seed/lib/fichasPersonas.mjs seed/poblar-personas.mjs seed/tests/fichasPersonas.test.mjs`, con el mensaje `fix(seed): poblar-personas escribe la ficha en la feria de cada venta (S1 por feria)`.

## Tarea 7: documentación en `docs/hardening-2026-10-27.md`

**Test primero.** En `app/tests/unit/hardeningDoc.test.js` se agrega al final (usa el helper `seccion` que ya existe en el archivo):

```js
describe("S1 por feria (2026-10-29)", () => {
  const sec = () => seccion("## S1 por feria: fichas por feria y mitigaciones (verificación adversarial 2026-10-29), PROVISIONAL");
  it("documenta modelo, mitigaciones, migración y residuales", () => {
    const s = sec();
    for (const x of [
      "PROVISIONAL", "ferias/{feriaId}/personas/{rutId}", "H1", "H2", "H3", "H4",
      "esHoyEnChile", "UTC-3", "UTC-4", "vendedorUid", "idDeGrilla", "extraNuevoDisponible",
      "seed/migrar-personas-por-feria.mjs", "--escribir", "--solo-con-venta", "no borra",
      "Procedimiento para César", "legacy", "Residuales", "numero <= totalPuestos",
      "desplegar reglas y cliente juntos", "prueba manual pendiente de César",
    ]) expect(s).toContain(x);
  });
});
```

**Contenido.** Sección nueva al final del documento, con ese título exacto. No se edita ninguna sección anterior, que es histórica. Debe incluir:
1. **Qué rompió la verificación adversarial:** H1 a H4, una línea cada uno, con la referencia a las pruebas copiadas en la Tarea 8.
2. **Decisión de César y modelo nuevo:** la ruta `ferias/{feriaId}/personas/{rutId}`, quién lee y quién escribe, la venta respaldante con `exists/get` y su porqué (Ley 21.719, base de licitud), y el modelo viejo cerrado.
3. **Mitigaciones:**
   - (a) el catálogo no son documentos: `idDeGrilla`, `puestoNuevoDeGrilla` y `extraNuevoDisponible`;
   - (b) `esHoyEnChile` con UTC-3/UTC-4: las dos fechas contiguas durante una hora al día, el reloj del equipo que debe estar bien (si no, la venta se rechaza con el mensaje "el servidor rechazó la venta…"), y por qué no `config/dia`;
   - (c) `vendedorUid`.
4. **Procedimiento para César (migración; no la corre la IA):**
   1. Desplegar reglas y cliente juntos, fuera del horario de feria, con el runner y no a mano. Un cliente viejo en caché no manda `vendedorUid` y su venta se rechaza, así que hay que pedir a los vendedores que recarguen.
   2. `cd seed && node migrar-personas-por-feria.mjs --proyecto <id>` (simulación): revisar los conteos, sobre todo `sinVentaEnFeria`.
   3. Si `sinVentaEnFeria` no es 0, decidir entre `--solo-con-venta` o no.
   4. `node migrar-personas-por-feria.mjs --proyecto <id> --escribir [--solo-con-venta]`.
   5. Repetir la simulación: `aCopiar: 0`.
   6. Opcional, para las fichas legacy: `node poblar-personas.mjs --proyecto <id>` y luego `--escribir`.
   7. El borrado de `personas/{rut}` es un paso posterior y separado.
   - Con credenciales de servicio (`applicationDefault`), nunca contra `venta-puestos`.
5. **Fichas legacy:** no se asignan; se recuperan desde las ventas con `poblar-personas`.
6. **Residuales:**
   - sin bucles no se valida `numero <= totalPuestos` (venta fuera de grilla en la feria propia: consume cupo real, queda atribuida y es visible en reportes);
   - el slug del sector no se ata al id;
   - la ventana de una hora con dos fechas válidas;
   - el `usuarioVenta` sigue siendo texto libre (la atribución fuerte es `vendedorUid`);
   - las ventas viejas no tienen `vendedorUid`;
   - la PII ya leída antes del cambio no se puede "des-leer";
   - el comportamiento del motor de reglas de producción se asume igual al del emulador (NO VERIFICADO contra producción).
7. "**prueba manual pendiente de César**": vender en una feria, verificar que el autocompletado funciona en la misma feria y no en otra, y agregar un puesto extra.
8. **Verificación:** comandos y conteo de tests, que se completa con la salida real de la Tarea 8.

**Verificación:**

```bash
cd app && npx vitest run tests/unit/hardeningDoc.test.js 2>&1 | tail -5 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

Salida esperada: `passed`.

**Commit:** `git commit --only -- docs/hardening-2026-10-27.md app/tests/unit/hardeningDoc.test.js`, con el mensaje `docs: S1 por feria (fichas por feria, cupo del día del servidor, venta atribuida y migración), PROVISIONAL`.

## Tarea 8: pruebas adversariales contra el HEAD final y verificación completa

1. Se copian las pruebas de `/tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/s1-verif/app/tests/audit/` (`entorno.js`, `s1.test.js`, `s1bypass.test.js`, `s1oraculo.test.js`, `s1legit.test.js`) a `.superpowers/minimax/s1-por-feria-2026-10-29/audit/`. Esa carpeta está en `.gitignore` y no se commitea.
2. Se adaptan al modelo nuevo. Se conserva cada ataque y solo cambian las rutas y las expectativas:
   - `entorno.js`: `REGLAS = "/home/cesar/Dev/muni/venta-puestos/app/firestore.rules"`.
   - Imports relativos `../../src/lib/...` pasan a `/home/cesar/Dev/muni/venta-puestos/app/src/lib/...`.
   - `s1bypass.test.js`: cada ataque B1 a B6 se repite contra `ferias/f2/personas/<VICT>`, la ficha de la otra feria, y contra `ferias/f1/personas/<VICT>`, la propia, en el mismo batch que la venta falsa. La expectativa es `permission-denied` o "la ficha de f2 queda intacta e ilegible".
     - B1 "cupo": `fecha: "1999-01-01"` y `"2026-02-31"` deben ser `permission-denied`.
     - B6 "tope 20": la venta legítima en f1 escribe la ficha de f1 (`OK`).
     - B6 "admin infla": ya no hay `feriasIds`; debe probar que el admin no escribe `ferias/gN/personas/VICT` sin venta persistida antes.
   - `s1oraculo.test.js`: el `update` sobre `ferias/f2/personas/<rut>` da el **mismo** código para el RUT existente y el inexistente, y no hay rastro (`ferias/f1/puestos/o1` y `o2` son `null`).
   - `s1legit.test.js` y `s1.test.js`: replican el flujo real nuevo. La venta lleva `cupoFecha: fechaCupo()`, ids `molino_N`/`numero N` y `vendedorUid`, y la ficha va a `ferias/{f}/personas/{rut}` después de la transacción. El autocompletado en la misma feria con `otro` debe dar `OK`, y desde `vend2` (f2) `permission-denied`.
3. Ejecución. vitest resuelve paquetes desde la ubicación del archivo, así que en la carpeta `audit/` se crean `node_modules/@firebase` y `node_modules/firebase` como enlaces simbólicos a `app/node_modules/...`, y se corre:

```bash
D=/home/cesar/Dev/muni/venta-puestos/.superpowers/minimax/s1-por-feria-2026-10-29/audit
mkdir -p $D/node_modules && ln -sfn /home/cesar/Dev/muni/venta-puestos/app/node_modules/@firebase $D/node_modules/@firebase && ln -sfn /home/cesar/Dev/muni/venta-puestos/app/node_modules/firebase $D/node_modules/firebase
cd /home/cesar/Dev/muni/venta-puestos/app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run --root $D --no-file-parallelism" 2>&1 | tee -a ../.superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt
```

4. Verificación completa sobre el HEAD final, todo con `tee -a .superpowers/minimax/s1-por-feria-2026-10-29/verificacion.txt`:

```bash
cd app && npm run test:unit
cd app && npm run test:reglas
cd app && npm run build
cd seed && npx vitest run
cd seed && npx --yes firebase-tools@15.34.0 emulators:exec --config ../app/firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/emulador"
git log --oneline -8
git status --short
```

**Criterios:**
- [ ] Todas las pruebas adaptadas de `audit/` pasan, con cada ataque H1 a H4 denegado y el flujo legítimo en `OK`.
- [ ] `test:unit`, `test:reglas`, `build`, seed y la prueba de emulador del seed están verdes.
- [ ] `git status --short` no muestra cambios propios sin commitear. Los ajenos no se tocan.
- [ ] La sección de la Tarea 7 tiene el conteo real de tests. Si cambió, va en un commit `docs:` adicional, con `--only`.


- **Ronda 2 (2026-10-29), decisión del arquitecto:** en el test "flujo legítimo > venta → ficha de su feria → autocompletado del compañero", la línea `await assertFails(getDoc(fp("vend2", "f2", "76543216")));` contradecía la regla 2.5 (`allow get: if operaFeria(feriaId)`) y el propio `it` "ficha inexistente en su feria: get permitido", del que depende la mitigación del oráculo. Se reemplaza por `expect((await getDoc(fp("vend2", "f2", "76543216"))).exists()).toBe(false);`. La intención (que `vend2` no lea la ficha de f1) la prueba la línea siguiente. La regla no cambia.

## Fuera de alcance

- **Ejecutar la migración contra producción:** la corre César con el procedimiento de la Tarea 7. No se corre `migrar-personas-por-feria.mjs` ni `poblar-personas.mjs` con `--proyecto` real.
- Borrar `personas/{rut}`, ni con script ni con reglas. Solo queda permitido el `delete` de `devs` en reglas.
- El runner de deploy, `.github/workflows/`, `firebase.json` de producción y `firebase.test.json`.
- Publicar: push, PR, merge o deploy.
- S3, `historial`, `user_sessions`, CSP y el bloque del ticket o de `codigos_autorizacion` (refuerzo S2).
- Validar `numero <= totalPuestos` o atar el slug del sector al id (residual documentado).
- Agregar `vendedorUid` a ventas viejas, migrar `usuarioVenta`, y `config/dia` (no se usa ni se crea).
- El rol `alcalde` en fichas: sigue sin acceso.
- No se usa el puerto 8380 mientras otro constructor lo use: las tareas corren en serie, después de que se commitee el refuerzo S2.
PLAN_LISTO
