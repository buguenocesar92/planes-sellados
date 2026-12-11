# Plan: refuerzo del cierre de S2 (H1, H3, H4 y H2)

Repo `/home/cesar/Dev/muni/venta-puestos`, rama `bugfix/minimax-cve-2026-10-27`, HEAD `b903c30`. Todos los comandos se corren desde la raíz del repo, salvo que el comando haga `cd app` explícito.

## Diagnóstico

**H1 (seguimiento de pagos sin código): confirmado leyendo el código.**
- `app/firestore.rules:129-135`: `soloSeguimientoDePago()` deja cambiar 8 subcampos de `venta` sin pedir tipo. `tocaVentaHecha()` (`:138-140`) los excluye del ticket.
- `app/src/components/Dashboard.jsx:709-710`: el precio efectivo usa `venta.precioModificado` antes que `montoVenta`.
- El modal "Verificar Pagos" (`Dashboard.jsx:2556-2573`) **no filtra por rol**: lo abren devs, admin, vendedor y alcalde (`:3191-3192`).
- Los escritores son estos:
  - `togglePagado` (`:874-898`): `venta.pagado` + `venta.fechaPago`, este último como **string ISO** de `new Date().toISOString()` o `null`, no como timestamp.
  - `toggleInformeSocial` (`:900-941`), `guardarPrecioModificado` (`:943-962`, `parseFloat`), `guardarJustificacion` (`:964-979`).
  - `retirarVenta` (`:981-1012`, con fecha ISO) y `restaurarVenta` (`:1014-1035`).
  - Todos tragan el error con `catch {}`.
- **Decisión: ticket, no restringir por rol.** El vendedor es quien atiende el mesón y hoy usa el modal. Restringirlo a devs/admin le quitaría la función. Con ticket la conserva, previa autorización.
- Flujo en el cliente:
  - Se intenta escribir. Si la regla responde `permission-denied`, se abre `CodigoAutorizacionModal` y se reintenta la misma acción.
  - devs nunca recibe el rechazo, así que nunca ve el modal.
  - Mientras el ticket siga vigente, no se vuelve a pedir el código.
- `fechaPago` y `fechaRetiro` se validan como ISO o `null`, que es lo que escribe el cliente real. No como timestamp, como sugería el objetivo.

**H3 (la feria del ticket la elige quien consume el código): confirmado.**
- El código (`firestore.rules:302-310`; lo crea `crearCodigoAutorizacion` en `app/src/hooks/useFirestore.js:207-228`) no lleva feria.
- El ticket (`firestore.rules:322-337`) toma `feriaId` de quien consume.
- Hay tres generadores de códigos:
  - `CodigoDinamicoDisplay` en `Dashboard.jsx:3213` (tiene `feriaIdActual`).
  - `CodigoDinamicoDisplay` en `GestionPuestos.jsx:2904` (tiene `currentFeriaId`).
  - `GestionFerias.jsx:375`: hook al nivel del componente, modal inline en `:2436-2525`, sin feria. La pantalla lista todas las ferias.
- **Diseño:**
  - `codigo.feriaId` es opcional al crear. Así no se rompen los tests 8.3 de `firestore.rules.test.js:207-208`. Si viene, debe tener forma de id y ser una feria que el autorizador opera.
  - La regla del ticket exige `ticket.get('feriaId', null) == codigo.get('feriaId', null)`. Un código sin feria solo da un ticket sin feria, y ese ticket no autoriza nada.
  - GestionFerias agrega un `<select>` de feria en su modal de código.

**H4 (el ticket vence antes de guardar): confirmado leyendo el flujo.**
- `handleSobrescribir` (`GestionPuestos.jsx:1581-1588`) abre el modal y `validarCodigoAutorizacion` emite el ticket al validar.
- `ejecutarSobrescribir` (`:1590-1600`) solo abre el formulario. La escritura ocurre después, en `handleSaveVenta` (`:1475-1495`).
- Si pasan más de 5 minutos, `updatePuesto` falla, `cerrarVenta()` borra el formulario y aparece "Error al guardar el puesto…".
- **Decisión: reintentar pidiendo un código nuevo ante `permission-denied`, sin cerrar el formulario.**
  - Mover el código al momento de guardar quitaría la barrera que hoy protege *abrir* el formulario precargado con datos personales del comprador. También cambiaría la experiencia del operador.
  - El reintento solo aparece cuando hace falta.

**H2 (un ticket permite N operaciones en toda la feria): se implementa.**
- Hoy `ticketVigente(feriaId)` (`firestore.rules:63-67`) no nombra puestos.
- El ticket llevará `puestos` (de 1 a 50 ids). Borrar un puesto y anular o modificar una venta exigen `puestoId in ticket.puestos`. Borrar una feria sigue con `ticketVigente(feriaId)`.
- **Tope 50 y no 10:** `eliminar_puestos_seleccionados` (`GestionPuestos.jsx:1763-1771`) y las ventas legacy pueden superar 10 puestos. 50 no rompe esos flujos.
- **Residual:** dentro de los 5 minutos, los puestos nombrados se pueden operar más de una vez. El ticket no se consume.

**Tests afectados:**
- Hay que ajustar estos tests existentes (se modifican, ninguno se borra): `strixCierreS2.rules.test.js`, `ticketAutorizacion.rules.test.js`, `ticketVendedor.rules.test.js` y `ticketPorFeria.test.js:15`.
- No pude leer las pruebas adversariales en `/tmp/.../s2bypass.test.js`: están fuera de los directorios permitidos. Las expectativas por id salen del objetivo.

---

## Tarea 1: Reglas (H1, H3 y H2) con su test completo

**Archivos**
- Crear `app/tests/reglas/strixRefuerzoS2.rules.test.js`.
- Modificar `app/firestore.rules`.
- Modificar `app/tests/reglas/strixCierreS2.rules.test.js`, `app/tests/reglas/ticketAutorizacion.rules.test.js` y `app/tests/reglas/ticketVendedor.rules.test.js`.
- No toques `app/tests/reglas/firestore.rules.test.js`.

### 1.1 Test nuevo (escríbelo primero, completo)

`app/tests/reglas/strixRefuerzoS2.rules.test.js`:

```js
// app/tests/reglas/strixRefuerzoS2.rules.test.js
// Refuerzo del cierre S2 (verificación adversarial 2026-10-29, PROVISIONAL):
//   H1: el seguimiento de pagos sin código solo marca el pago; informe social, precio modificado y retiro
//       exigen ticket, y los ocho subcampos validan tipo y tamaño.
//   H3: la feria del ticket la fija quien GENERA el código (codigo.feriaId), no quien lo consume.
//   H2: el ticket nombra los puestos (máx. 50) y solo vale para ellos.
// Los `it` marcados "(ataque)" pasaban contra b903c30.
import { beforeAll, beforeEach, afterAll, describe, it } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { deleteDoc, doc, setDoc, updateDoc, writeBatch, serverTimestamp, Timestamp } from "firebase/firestore";
import { crearEntorno, FECHA } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("refuerzo-s2"); });
afterAll(async () => { await e?.env.cleanup(); });

const ISO = "2026-11-10T12:00:00.000Z";
const codigo = (feriaId) => ({
  autorizadorUid: "autorizador", autorizadorEmail: "autorizador@prueba.invalid", autorizadorNombre: "Nombre autorizador",
  expira: Timestamp.fromMillis(Date.now() + 60000), usadoPor: null,
  ...(feriaId ? { feriaId } : {}),
});
const vendida = (extra = {}) => ({
  numero: 1, sector: "Sector Molino", estado: "vendido",
  venta: { nombrePersona: "Ana Sintética", rut: "7.654.321-6", montoVenta: 5000, cupoFecha: FECHA, pagado: false, ...extra },
});
const usuario = (uid, rol, feriasAsignadas, puedeAutorizar = false) => ({
  uid, rol, nombre: `Nombre ${uid}`, email: `${uid}@prueba.invalid`, activo: true, puedeAutorizar, feriasAsignadas,
});

beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "codigos_autorizacion/111111": codigo("f1"),
    "codigos_autorizacion/222222": codigo("f2"),
    "codigos_autorizacion/333333": codigo(null),
    "codigos_autorizacion/555555": codigo("f1"),
    "ferias/f1/puestos/v1": vendida(),
    "ferias/f1/puestos/v3": vendida(),
    "ferias/f1/puestos_extra/x1": { ...vendida(), esExtra: true },
    "ferias/f2/puestos/v2": vendida(),
  });
});

function consumir(uid, { codigo: c = "111111", feriaId = "f1", puestos = ["v1"] } = {}) {
  const d = e.db(uid);
  const lote = writeBatch(d);
  lote.update(doc(d, "codigos_autorizacion", c), { usadoPor: uid });
  const ticket = { codigo: c, creado: serverTimestamp() };
  if (feriaId !== null) ticket.feriaId = feriaId;
  if (puestos !== null) ticket.puestos = puestos;
  lote.set(doc(d, "autorizaciones", uid), ticket);
  return lote.commit();
}
const ref = (uid, ruta) => doc(e.db(uid), ruta);
const v1 = (uid) => ref(uid, "ferias/f1/puestos/v1");
const anular = (uid, ruta) => setDoc(ref(uid, ruta), { estado: "disponible", venta: null }, { merge: true });

describe("H1: sin código solo se marca el pago", () => {
  it("el vendedor marca y desmarca el pago sin ticket", async () => {
    await assertSucceeds(updateDoc(v1("vend"), { "venta.pagado": true, "venta.fechaPago": ISO }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.pagado": false, "venta.fechaPago": null }));
  });
  it("(ataque B2a) sin ticket no baja el precio con informe social", async () => {
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": 1, "venta.informeSocial": true, "venta.justificacion": "x" }));
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": 1 }));
    await assertFails(updateDoc(v1("vend"), { "venta.informeSocial": true }));
    await assertFails(updateDoc(v1("vend"), { "venta.justificacion": "x" }));
  });
  it("(ataque B2b) sin ticket no retira ni restaura la venta", async () => {
    await assertFails(updateDoc(v1("vend"), { "venta.ventaRetirada": true, "venta.justificacionRetiro": "x", "venta.fechaRetiro": ISO }));
    await assertFails(updateDoc(v1("admin"), { "venta.ventaRetirada": true }));
  });
  it("(ataque B2c) el pago valida tipos", async () => {
    await assertFails(updateDoc(v1("vend"), { "venta.pagado": "sí" }));
    await assertFails(updateDoc(v1("vend"), { "venta.pagado": { a: 1 } }));
    await assertFails(updateDoc(v1("vend"), { "venta.pagado": true, "venta.fechaPago": 123 }));
    await assertFails(updateDoc(v1("vend"), { "venta.pagado": true, "venta.fechaPago": "ayer" }));
  });
  it("un dato legacy mal formado que no se toca no bloquea marcar el pago", async () => {
    await e.sembrar({ "ferias/f1/puestos/v1": vendida({ precioModificado: "abc", informeSocial: "sí" }) });
    await assertSucceeds(updateDoc(v1("vend"), { "venta.pagado": true, "venta.fechaPago": ISO }));
  });
  it("devs cambia el informe social sin ticket", async () => {
    await assertSucceeds(updateDoc(v1("dev"), { "venta.informeSocial": true, "venta.precioModificado": 3000 }));
  });
});

describe("H1: con ticket de la feria y del puesto, el seguimiento completo pasa con tipos válidos", () => {
  it("informe social, precio, justificación, retiro y restauración", async () => {
    await assertSucceeds(consumir("vend"));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.informeSocial": true }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.precioModificado": 3000 }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.precioModificado": 2999.5 }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.justificacion": "informe.pdf" }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.informeSocial": false, "venta.precioModificado": null, "venta.justificacion": null }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.ventaRetirada": true, "venta.justificacionRetiro": "No se presentó", "venta.fechaRetiro": ISO }));
    await assertSucceeds(updateDoc(v1("vend"), { "venta.ventaRetirada": false, "venta.justificacionRetiro": null, "venta.fechaRetiro": null }));
  });
  it("con ticket los tipos y tamaños se validan igual", async () => {
    await assertSucceeds(consumir("vend"));
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": { monto: 1 } }));
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": "1" }));
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": -5 }));
    await assertFails(updateDoc(v1("vend"), { "venta.precioModificado": 100000001 }));
    await assertFails(updateDoc(v1("vend"), { "venta.informeSocial": "sí" }));
    await assertFails(updateDoc(v1("vend"), { "venta.justificacion": "x".repeat(201) }));
    await assertFails(updateDoc(v1("vend"), { "venta.ventaRetirada": 1 }));
    await assertFails(updateDoc(v1("vend"), { "venta.justificacionRetiro": ["x"] }));
    await assertFails(updateDoc(v1("vend"), { "venta.fechaRetiro": "mañana" }));
  });
  it("una venta nueva con pagado no booleano falla; con false pasa", async () => {
    const vender = (pagado) => {
      const d = e.db("vend");
      const lote = writeBatch(d);
      lote.set(doc(d, "ferias/f1/puestos", "n1"),
        { numero: 5, sector: "Sector Molino", estado: "vendido", venta: { nombrePersona: "X", cupoFecha: FECHA, pagado } }, { merge: true });
      lote.set(doc(d, "ferias/f1/cupos_diarios", FECHA), { vendidos: 1, actualizado: serverTimestamp(), puestoId: "n1" });
      return lote.commit();
    };
    await assertFails(vender("no"));
    await assertSucceeds(vender(false));
  });
});

describe("H3: la feria del ticket la fija el código", () => {
  it("(ataque B3b) un código generado para f1 no emite ticket para f2", async () => {
    await e.sembrar({ "usuarios/vend": usuario("vend", "vendedor", ["f1", "f2"]) });
    await assertFails(consumir("vend", { feriaId: "f2", puestos: ["v2"] }));
    await assertFails(anular("vend", "ferias/f2/puestos/v2"));
    await assertSucceeds(consumir("vend", { codigo: "222222", feriaId: "f2", puestos: ["v2"] }));
    await assertSucceeds(anular("vend", "ferias/f2/puestos/v2"));
  });
  it("un código sin feria solo emite un ticket sin feria, que no autoriza nada", async () => {
    await assertFails(consumir("vend", { codigo: "333333", feriaId: "f1" }));
    await assertSucceeds(consumir("vend", { codigo: "333333", feriaId: null }));
    await assertFails(anular("vend", "ferias/f1/puestos/v1"));
    await assertFails(deleteDoc(v1("vend")));
  });
  it("un ticket sin feriaId no se emite con un código de feria", async () => {
    await assertFails(consumir("vend", { feriaId: null }));
  });
  it("el autorizador crea códigos con una feria con forma de id", async () => {
    const d = e.db("autorizador");
    await assertSucceeds(setDoc(doc(d, "codigos_autorizacion", "444444"), codigo("f1")));
    await assertFails(setDoc(doc(d, "codigos_autorizacion", "444445"), codigo("f1/puestos/v1")));
    await assertFails(setDoc(doc(d, "codigos_autorizacion", "444446"), { ...codigo(null), feriaId: 5 }));
  });
  it("un vendedor autorizador no crea códigos de una feria que no tiene asignada", async () => {
    await e.sembrar({ "usuarios/vautor": usuario("vautor", "vendedor", ["f1"], true) });
    const datos = (feriaId) => ({
      ...codigo(feriaId), autorizadorUid: "vautor", autorizadorEmail: "vautor@prueba.invalid", autorizadorNombre: "Nombre vautor",
    });
    await assertFails(setDoc(doc(e.db("vautor"), "codigos_autorizacion", "444447"), datos("f2")));
    await assertSucceeds(setDoc(doc(e.db("vautor"), "codigos_autorizacion", "444448"), datos("f1")));
  });
  it("consumir el código no cambia su feria", async () => {
    await assertFails(updateDoc(doc(e.db("vend"), "codigos_autorizacion", "111111"), { usadoPor: "vend", feriaId: "f2" }));
  });
});

describe("H2: el ticket solo vale para los puestos que nombra", () => {
  it("(ataque B3c) con ticket de v1 no se anula ni borra otro puesto de la feria", async () => {
    await assertSucceeds(consumir("vend", { puestos: ["v1"] }));
    await assertFails(anular("vend", "ferias/f1/puestos/v3"));
    await assertFails(anular("vend", "ferias/f1/puestos_extra/x1"));
    await assertFails(deleteDoc(ref("vend", "ferias/f1/puestos/v3")));
    await assertSucceeds(anular("vend", "ferias/f1/puestos/v1"));
  });
  it("un ticket sin puestos no anula ni borra puestos", async () => {
    await assertSucceeds(consumir("vend", { puestos: null }));
    await assertFails(anular("vend", "ferias/f1/puestos/v1"));
    await assertFails(deleteDoc(v1("vend")));
  });
  it("admin con ticket de f1 sin puestos borra la feria f1", async () => {
    await assertSucceeds(consumir("admin", { puestos: null }));
    await assertSucceeds(deleteDoc(ref("admin", "ferias/f1")));
  });
  it("puestos es una lista de 1 a 50 elementos", async () => {
    await assertFails(consumir("vend", { puestos: "v1" }));
    await assertFails(consumir("vend", { puestos: [] }));
    await assertFails(consumir("vend", { puestos: Array.from({ length: 51 }, (_, i) => `p${i}`) }));
    await assertSucceeds(consumir("vend", { codigo: "555555", puestos: Array.from({ length: 50 }, (_, i) => `p${i}`) }));
  });
  it("un ticket de varios puestos vale para cada uno", async () => {
    await assertSucceeds(consumir("vend", { puestos: ["v1", "v3", "x1"] }));
    await assertSucceeds(anular("vend", "ferias/f1/puestos/v1"));
    await assertSucceeds(deleteDoc(ref("vend", "ferias/f1/puestos/v3")));
    await assertSucceeds(anular("vend", "ferias/f1/puestos_extra/x1"));
  });
});
```

**Comando (rojo):**
```
cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/strixRefuerzoS2.rules.test.js --no-file-parallelism"
```
**Salida esperada antes de cambiar las reglas:** varios tests FAIL, al menos los cinco "(ataque …)" y todos los que emiten un ticket con `puestos`. Anota cuántos fallan.

**Puerto ocupado:** si el emulador no arranca porque el puerto 8380 está ocupado, espera 60 s y reintenta, hasta 5 veces. Nunca cambies el puerto y nunca uses 8181.

### 1.2 Cambios en `app/firestore.rules`

**a)** En las líneas 21-24, reemplaza el párrafo del código de autorización por:
```
// El código de autorización es de un solo uso: vive en
// `codigos_autorizacion/{codigo}` (el id ES el código de 6 dígitos), lo crea
// un autorizador a su propio nombre con vigencia ≤ 90 s y, desde el refuerzo S2
// (2026-10-29), con la feria que autoriza (`feriaId`, una que el autorizador opera);
// se consume marcando `usadoPor` con el uid del usuario que lo validó.
```

**b)** Reemplaza las líneas 58-68 (del comentario `// Ticket de autorización: lo emite…` hasta `function operaConTicket…` inclusive) por:
```
    // Ticket de autorización: lo emite validarCodigoAutorizacion al consumir un código AJENO.
    // Vale 5 minutos, SOLO en la feria que nombra (`feriaId`, la misma del código: la fija quien lo
    // genera) y, para puestos, SOLO en los puestos que nombra (`puestos`, máx. 50). Se exige a `admin`
    // para borrar ferias, y a `admin` y `vendedor` para borrar puestos y para anular o modificar una venta
    // ya hecha (S2, hardening 2026-10-27; cierre y refuerzo 2026-10-29, PROVISIONAL). `devs` no lo necesita.
    function rutaTicket() { return /databases/$(database)/documents/autorizaciones/$(request.auth.uid); }
    function ticketVigente(feriaId) {
      return exists(rutaTicket())
        && get(rutaTicket()).data.creado + duration.value(5, 'm') > request.time
        && get(rutaTicket()).data.get('feriaId', '') == feriaId;
    }
    function ticketDelPuesto(feriaId, puestoId) {
      return ticketVigente(feriaId) && puestoId in get(rutaTicket()).data.get('puestos', []);
    }
    function operaConTicketDelPuesto(feriaId, puestoId) { return esRol(['devs']) || ticketDelPuesto(feriaId, puestoId); }
```
Con esto desaparece la función `operaConTicket`. No debe quedar ninguna referencia a `operaConTicket(`.

**c)** Reemplaza las líneas 128-145 (desde `// Subcampos de \`venta\`…` hasta el cierre de `escrituraPuesto`) por:
```
    // Subcampos de `venta` que el seguimiento de pagos (Dashboard › Verificar pagos) cambia sin código:
    // solo marcar o desmarcar el pago. Informe social, precio modificado, justificación y retiro exigen
    // ticket de la feria y del puesto (S2 refuerzo 2026-10-29, H1, PROVISIONAL).
    function soloSeguimientoDePago() {
      return request.resource.data.diff(resource.data).affectedKeys().hasOnly(['venta'])
        && request.resource.data.venta is map
        && resource.data.venta is map
        && request.resource.data.venta.diff(resource.data.venta).affectedKeys().hasOnly(['pagado', 'fechaPago']);
    }
    // Forma de los ocho subcampos del seguimiento (H1). Solo se valida lo que cambia en esta escritura:
    // un dato legacy mal formado que nadie toca no bloquea la venta. Las fechas son las ISO de toISOString().
    function mapaVenta(d) { return d.get('venta', null) is map ? d.get('venta', null) : {}; }
    function fechaIsoONula(v) {
      return v == null || (v is string && v.matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}([.][0-9]{1,3})?Z$'));
    }
    function textoONulo(v, max) { return v == null || (v is string && v.size() <= max); }
    function montoONulo(v) { return v == null || ((v is int || v is float) && v >= 0 && v <= 100000000); }
    function seguimientoBienFormado() {
      let v = mapaVenta(request.resource.data);
      let c = v.diff(resource == null ? {} : mapaVenta(resource.data)).affectedKeys();
      return (!('pagado' in c) || !('pagado' in v) || v.pagado is bool)
        && (!('fechaPago' in c) || !('fechaPago' in v) || fechaIsoONula(v.fechaPago))
        && (!('informeSocial' in c) || !('informeSocial' in v) || v.informeSocial is bool)
        && (!('precioModificado' in c) || !('precioModificado' in v) || montoONulo(v.precioModificado))
        && (!('justificacion' in c) || !('justificacion' in v) || textoONulo(v.justificacion, 200))
        && (!('ventaRetirada' in c) || !('ventaRetirada' in v) || v.ventaRetirada is bool)
        && (!('justificacionRetiro' in c) || !('justificacionRetiro' in v) || textoONulo(v.justificacionRetiro, 200))
        && (!('fechaRetiro' in c) || !('fechaRetiro' in v) || fechaIsoONula(v.fechaRetiro));
    }
    // S2 (cierre 2026-10-29, PROVISIONAL): sobre un puesto ya vendido, todo update que no sea marcar el pago
    // (anular, vaciar el doc, cambiar comprador, monto, fecha de cupo, informe social o retiro) exige ticket
    // de la feria y del puesto.
    function tocaVentaHecha() {
      return request.method == 'update' && resource.data.get('estado', '') == 'vendido' && !soloSeguimientoDePago();
    }
    function escrituraPuesto(feriaId, puestoId) {
      return operaFeria(feriaId)
        && seguimientoBienFormado()
        && (!esVentaNueva() || (cupoIncrementado(feriaId) && reservaLibreOPropia(feriaId, puestoId)))
        && (!tocaVentaHecha() || operaConTicketDelPuesto(feriaId, puestoId));
    }
```

**d)** En `match /puestos/{puestoId}` (`:180`) y en `match /puestos_extra/{puestoId}` (`:185`), cambia la línea `allow delete` por:
```
        allow delete: if operaFeria(feriaId) && operaConTicketDelPuesto(feriaId, puestoId);
```

**e)** En `match /codigos_autorizacion/{codigo}`, `allow create` (`:302-310`):
- Cambia la línea `keys().hasOnly(...)` por:
  ```
          && request.resource.data.keys().hasOnly(['autorizadorUid', 'autorizadorEmail', 'autorizadorNombre', 'expira', 'usadoPor', 'feriaId'])
  ```
- Reemplaza la última línea `&& request.resource.data.expira <= request.time + duration.value(90, 's');` por:
  ```
          && request.resource.data.expira <= request.time + duration.value(90, 's')
          && (!('feriaId' in request.resource.data)
            || (request.resource.data.feriaId is string
              && request.resource.data.feriaId.matches('^[A-Za-z0-9_-]{1,100}$')
              && operaFeria(request.resource.data.feriaId)));
  ```

**f)** Reemplaza el comentario de las líneas 319-321 por:
```
    // Ticket de autorización (uno por usuario). Solo se emite consumiendo, en el mismo commit, un código
    // vivo que NO generó el propio usuario (sin autoautorización). Su `feriaId` es el del código (H3: la
    // feria la fija quien genera el código; un código sin feria solo da un ticket sin feria, que no autoriza
    // nada) y `puestos` (1 a 50 ids) limita los puestos en que vale (H2). Nadie lo lee desde el cliente.
```
Dentro de `allow create, update` de `autorizaciones`:
- Cambia `hasOnly(['codigo', 'creado', 'feriaId'])` por `hasOnly(['codigo', 'creado', 'feriaId', 'puestos'])`.
- Inserta, justo después del bloque `(!('feriaId' in …) || (…))`:
  ```
          && (!('puestos' in request.resource.data)
            || (request.resource.data.puestos is list && request.resource.data.puestos.size() >= 1 && request.resource.data.puestos.size() <= 50))
  ```
- Cambia el final `….autorizadorUid != request.auth.uid;` por:
  ```
          && get(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo)).data.autorizadorUid != request.auth.uid
          && get(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo)).data.get('feriaId', null) == request.resource.data.get('feriaId', null);
  ```

### 1.3 Ajustes a los tests existentes (solo estos cambios)

**`strixCierreS2.rules.test.js`**
1. En el helper `codigo` (líneas 15-18), agrega `feriaId: "f1"` al objeto, después de `usadoPor: null`.
2. Cambia la firma de `consumir` (línea 40) por:
   ```js
   function consumir(uid, { codigo: c = "123456", feriaId = "f1", puestos = ["v1", "x1"] } = {}) {
   ```
   Después de `if (feriaId !== null) ticket.feriaId = feriaId;`, agrega:
   ```js
     if (puestos !== null) ticket.puestos = puestos;
   ```
3. Reemplaza el `it` de las líneas 113-115 por:
   ```js
     it("un ticket sin feriaId no se emite con un código de feria (S2 refuerzo, H3)", async () => {
       await assertFails(consumir("admin", { feriaId: null }));
     });
   ```
4. Reemplaza el `it` de las líneas 128-135 por:
   ```js
     it("marcar el pago (Dashboard) sigue sin código; informe social y retiro ya no (S2 refuerzo, H1)", async () => {
       await assertSucceeds(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
         { "venta.pagado": true, "venta.fechaPago": "2026-11-10T12:00:00.000Z" }));
       await assertFails(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
         { "venta.informeSocial": true, "venta.precioModificado": 3000, "venta.justificacion": "informe.pdf" }));
       await assertFails(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
         { "venta.ventaRetirada": true, "venta.justificacionRetiro": "x", "venta.fechaRetiro": "2026-11-10T12:00:00.000Z" }));
     });
   ```

**`ticketAutorizacion.rules.test.js`**
1. Al doc sembrado `codigos_autorizacion/123456` agrégale `feriaId: "f1"`. El código 222222 no se toca.
2. En `consumir` (línea 33), el ticket pasa a ser:
   ```js
   { codigo, creado: serverTimestamp(), feriaId: "f1", puestos: ["p1", "e1"], ...extra }
   ```
3. En las líneas 53 y 55, agrega `puestos: ["p1"]` a los dos tickets sembrados.

**`ticketVendedor.rules.test.js`**
1. Al doc sembrado `codigos_autorizacion/123456` agrégale `feriaId: "f1"`.
2. En `consumir` (línea 30), el ticket pasa a ser:
   ```js
   { codigo, creado: serverTimestamp(), feriaId: "f1", puestos: ["p1", "e1"] }
   ```
3. En las líneas 46 y 48, agrega `puestos: ["p1"]` a los dos tickets sembrados.

### Verificación de la Tarea 1
```
cd app && npm run test:reglas
```
**Esperado:** todos los archivos en `passed`, `0 failed`, unos 168 tests (148 + 20). Si falla un test de un archivo que no aparece en esta tarea, **detente y reporta** el nombre del test y el error. No improvises cambios.

### Criterios de aceptación
- [ ] `strixRefuerzoS2.rules.test.js` falló antes del cambio de reglas y pasa después.
- [ ] Ya no hay `operaConTicket(` en `app/firestore.rules`.
- [ ] La suite de reglas pasa completa.
- [ ] Commit: `fix(reglas): solo el pago se marca sin código; el ticket hereda la feria del código y nombra sus puestos (Strix S2 refuerzo, PROVISIONAL)`

---

### 1-bis. Decisiones del arquitecto tras el bloqueo de la ronda 1 (2026-10-29)

**A. `app/tests/reglas/inscripciones.rules.test.js` (autorizado).** Los tests `"editar una venta ya vendida (pago, sobrescritura) no exige contador"` y `"liberar (borrar) un puesto sigue permitido"` siembran a mano el ticket `autorizaciones/admin` sin `puestos`. Su intención es el contador de cupo, no el ticket: agregar `puestos: ["molino_3"]` al ticket del primero (~línea 174) y `puestos: ["molino_4"]` al del segundo (~línea 183). Nada más en ese archivo.

**B. Validación de forma de los ids del ticket (agregar en la regla del ticket, `match /autorizaciones/{uid}`).** Además de "lista de 1 a 50", cada elemento de `puestos` tiene que ser un string con forma de id de documento. Como las reglas no tienen bucles, valida con la expresión que ya use el repo para ids de puesto si existe; si no, exige al menos `request.resource.data.puestos is list` y, sobre la lista unida, `request.resource.data.puestos.join(',').matches('^[A-Za-z0-9_-]{1,60}(,[A-Za-z0-9_-]{1,60}){0,49}$')`. Añade a `strixRefuerzoS2.rules.test.js` un `it` que pruebe que un ticket con un elemento `"a/b"` o con un número en `puestos` se rechaza.

**C. Residual aceptado (documentar en `docs/hardening-2026-10-27.md`, sección del refuerzo S2):** los `puestos` del ticket los elige quien consume el código, no el autorizador (el autorizador genera el código desde otro dispositivo, sin conocer la acción concreta). H2 acota el alcance a lo nombrado (máx. 50, de la feria del código), y el ticket queda atribuido al consumidor.

**Retomar:** las Tareas 2 a 6 ya están commiteadas (`81054a8`, `792c037`, `63da3ce`, `34d86b1`, `44e6a09`). Aplica 1-bis sobre la Tarea 1 que está en el árbol sin commit, deja la suite de reglas en verde, commitea la Tarea 1 y termina la Tarea 7 (suite de reglas, unitarios, build y `s2bypass.test.js` contra el HEAD). Si el texto de `44e6a09` describe reglas que cambian con 1-bis, corrígelo en un commit `docs:` aparte.

## Tarea 2: El código nace con su feria y el ticket nombra puestos (`useFirestore`, modal y display)

**Archivos**
- Modificar `app/src/hooks/useFirestore.js`, `app/src/components/CodigoAutorizacionModal.jsx` y `app/src/components/CodigoDinamicoDisplay.jsx`.
- Modificar los tests `app/tests/unit/validarCodigoTicket.test.js`, `app/tests/unit/hookCodigoAutorizacion.test.js`, `app/tests/unit/componentesCodigoAutorizacion.test.js` y `app/tests/unit/ticketPorFeria.test.js`.
- Crear `app/tests/unit/s2RefuerzoCliente.test.js`.

### 2.1 Tests primero

**a)** En `validarCodigoTicket.test.js`, agrega dentro del `describe` y al final:
```js
  it("con puestos, el ticket los nombra", async () => {
    txMock.get.mockResolvedValue(vigente());
    txMock.set.mockClear();
    const r = await validarCodigoAutorizacion("123456", "f1", ["p1", "p2"]);
    expect(r.valido).toBe(true);
    expect(txMock.set).toHaveBeenCalledWith(
      { path: "autorizaciones/u1" },
      { codigo: "123456", creado: "SERVER_TS", feriaId: "f1", puestos: ["p1", "p2"] },
    );
  });
  it("una lista de puestos vacía no se escribe", async () => {
    txMock.get.mockResolvedValue(vigente());
    txMock.set.mockClear();
    await validarCodigoAutorizacion("123456", "f1", []);
    expect(txMock.set).toHaveBeenCalledWith(
      { path: "autorizaciones/u1" },
      { codigo: "123456", creado: "SERVER_TS", feriaId: "f1" },
    );
  });
  it("más de 50 puestos no consume el código", async () => {
    txMock.get.mockClear();
    txMock.update.mockClear();
    txMock.set.mockClear();
    const muchos = Array.from({ length: 51 }, (_, i) => `p${i}`);
    const r = await validarCodigoAutorizacion("123456", "f1", muchos);
    expect(r).toEqual({ valido: false, mensaje: "Máximo 50 puestos por autorización." });
    expect(txMock.update).not.toHaveBeenCalled();
    expect(txMock.set).not.toHaveBeenCalled();
  });
```

**b)** En `hookCodigoAutorizacion.test.js`, agrega dentro del `describe` y al final:
```js
  it("con feriaId el código nombra la feria", async () => {
    await crearCodigoAutorizacion({ uid: "u1", email: "a@b.cl", nombre: "Ana", feriaId: "f1" });
    const [, datos] = setDocMock.mock.calls[0];
    expect(datos.feriaId).toBe("f1");
  });
  it("sin feriaId el código no lleva la clave", async () => {
    await crearCodigoAutorizacion({ uid: "u1", email: "a@b.cl", nombre: "Ana" });
    const [, datos] = setDocMock.mock.calls[0];
    expect("feriaId" in datos).toBe(false);
  });
```

**c)** En `componentesCodigoAutorizacion.test.js`, agrega dentro de `describe("CodigoDinamicoDisplay", …)` y al final:
```js
  it("pasa la feria al hook: el código vale solo en esa feria", () => {
    renderToStaticMarkup(React.createElement(CodigoDinamicoDisplay, { feriaId: "f1" }));
    expect(useCodigoAutorizacionMock).toHaveBeenCalledWith({ uid: "u1", email: "a@b.cl", nombre: "Ana" }, "f1");
  });
```

**d)** En `ticketPorFeria.test.js` línea 15, cambia el literal a `"validarCodigoAutorizacion(codigoCompleto, feriaId, puestos)"`.

**e)** Crea `app/tests/unit/s2RefuerzoCliente.test.js` con este contenido. Las Tareas 3, 4 y 5 le agregan bloques al final.
```js
// app/tests/unit/s2RefuerzoCliente.test.js
// Refuerzo S2 (2026-10-29, PROVISIONAL), lado cliente:
//   H1: Verificar pagos pide código (y reintenta) para informe social, precio y retiro; marcar el pago no.
//   H3: el código lo genera el autorizador para una feria (Dashboard, GestionPuestos y GestionFerias).
//   H2: el modal de código manda los puestos de la acción al ticket.
//   H4: si la sobrescritura falla porque el ticket venció, se pide un código nuevo y se reintenta.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");
const dashboard = leer("../../src/components/Dashboard.jsx");
const puestos = leer("../../src/components/GestionPuestos.jsx");
const ferias = leer("../../src/components/GestionFerias.jsx");
const modal = leer("../../src/components/CodigoAutorizacionModal.jsx");

function cuerpo(src, nombre) {
  const i = src.indexOf(`const ${nombre} = `);
  expect(i, `falta ${nombre}`).toBeGreaterThan(-1);
  const j = src.indexOf("\n  const ", i + 10);
  return src.slice(i, j);
}

describe("H2: el modal manda los puestos al ticket", () => {
  it("el modal recibe puestos y los pasa a validarCodigoAutorizacion", () => {
    expect(modal).toMatch(/const CodigoAutorizacionModal = \(\{[^}]*\bpuestos\b[^}]*\}\) =>/);
    expect(modal).toContain("validarCodigoAutorizacion(codigoCompleto, feriaId, puestos)");
  });
});
```

**Rojo:**
```
cd app && npx vitest run tests/unit/validarCodigoTicket.test.js tests/unit/hookCodigoAutorizacion.test.js tests/unit/componentesCodigoAutorizacion.test.js tests/unit/ticketPorFeria.test.js tests/unit/s2RefuerzoCliente.test.js
```
Deben fallar los tests nuevos y la línea 15 de `ticketPorFeria`.

**Ojo con las variables sin usar:** `dashboard`, `puestos` y `ferias` quedan sin usar hasta las Tareas 3 a 5. Es intencional; no las borres.

### 2.2 Implementación

**`useFirestore.js`**
- Justo antes de `export async function validarCodigoAutorizacion`, agrega:
  ```js
  // El ticket nombra como máximo 50 puestos (S2 refuerzo 2026-10-29, H2): lo mismo que acepta la regla.
  export const MAX_PUESTOS_TICKET = 50;
  ```
- Cambia la firma a `export async function validarCodigoAutorizacion(codigoIngresado, feriaId, puestos) {`.
- Después del `if (!/^[0-9]{6}$/…) { return …; }`, agrega:
  ```js
      if (Array.isArray(puestos) && puestos.length > MAX_PUESTOS_TICKET) {
        return { valido: false, mensaje: `Máximo ${MAX_PUESTOS_TICKET} puestos por autorización.` };
      }
  ```
- En el `transaccion.set(… "autorizaciones" …)`, después de la línea del spread de `feriaId`, agrega:
  ```js
          // El ticket vale solo para estos puestos (S2 refuerzo 2026-10-29, H2).
          ...(Array.isArray(puestos) && puestos.length > 0 ? { puestos: puestos } : {}),
  ```
- Cambia `crearCodigoAutorizacion({ uid, email, nombre })` por `crearCodigoAutorizacion({ uid, email, nombre, feriaId })`. En el objeto de `setDoc`, después de `usadoPor: null,`, agrega:
  ```js
          // El código nace con la feria que autoriza (S2 refuerzo 2026-10-29, H3): el ticket hereda esa feria.
          ...(typeof feriaId === "string" && feriaId !== "" ? { feriaId: feriaId } : {}),
  ```
- Cambia `export function useCodigoAutorizacion(usuario) {` por `export function useCodigoAutorizacion(usuario, feriaId) {`.
  - Dentro de `rotar`, agrega `feriaId: feriaId,` al objeto que se pasa a `crearCodigoAutorizacion`.
  - Cambia las deps del `useEffect` por `[usuario?.uid, usuario?.email, usuario?.nombre, feriaId]`.
- En el bloque de comentarios `CORREGIDO` de la cabecera (cerca de la línea 35), agrega:
  ```
  // CORREGIDO (S2 refuerzo 2026-10-29, PROVISIONAL): el código lleva la feria que autoriza (`feriaId`, lo
  // fija quien lo genera) y el ticket nombra los puestos de la acción (`puestos`, máx. 50).
  ```

**`CodigoAutorizacionModal.jsx`**
- Agrega el prop `puestos = [],` justo después de `feriaId,` en el destructuring.
- Cambia la llamada a `validarCodigoAutorizacion(codigoCompleto, feriaId, puestos)`.
- Agrega a las notas de cabecera, después de la línea 30:
  ```
  // - (2026-10-29, S2 refuerzo) Recibe `puestos` (ids): el ticket vale solo para esos puestos.
  ```

**`CodigoDinamicoDisplay.jsx`**
- Firma: `const CodigoDinamicoDisplay = ({ className = "", feriaId }) => {`
- Hook: `useCodigoAutorizacion({ uid: user?.uid, email: user?.email, nombre }, feriaId);`
- En el pie, después de `<p className="text-xs text-slate-400 text-center mt-1">{user?.email}</p>`, agrega:
  ```jsx
          {feriaId && <p className="text-xs text-slate-400 text-center mt-1">Vale solo para esta feria</p>}
  ```

### Verificación de la Tarea 2
- Corre el mismo comando del paso rojo. **Esperado:** `0 failed`.
- Después corre `cd app && npm run test:unit`. **Esperado:** `0 failed`.

### Criterios de aceptación
- [ ] Los 6 tests nuevos de `validarCodigoTicket`, `hookCodigoAutorizacion` y `componentesCodigoAutorizacion` pasan, y también el bloque H2 de `s2RefuerzoCliente`.
- [ ] Los tests anteriores de `validarCodigoTicket` siguen pasando: el ticket sin puestos sigue siendo `{ codigo, creado }`.
- [ ] Commit: `fix(cliente): el código nace con su feria y el ticket nombra los puestos (Strix S2 refuerzo, PROVISIONAL)`

---

## Tarea 3: GestionFerias genera el código para la feria elegida (H3)

**Archivo:** modificar `app/src/components/GestionFerias.jsx`.

**Test primero.** Agrega al final de `s2RefuerzoCliente.test.js`:
```js
describe("H3: GestionFerias hace elegir la feria del código", () => {
  it("estado, hook con la feria y selector", () => {
    expect(ferias).toContain('const [feriaCodigo, setFeriaCodigo] = useState("");');
    expect(ferias).toContain("useCodigoAutorizacion({ uid: user?.uid, email: user?.email, nombre }, feriaCodigo)");
    expect(ferias).toContain("onChange={(e) => setFeriaCodigo(e.target.value)}");
  });
});
```
Corre `cd app && npx vitest run tests/unit/s2RefuerzoCliente.test.js`. Debe fallar este bloque.

**Implementación**
1. Justo después de la línea 372 (`const [accionPendiente, setAccionPendiente] = useState(null);`), agrega:
   ```jsx
     // S2 refuerzo (2026-10-29, H3): el código se genera para una feria; el ticket que da vale solo en ella.
     const [feriaCodigo, setFeriaCodigo] = useState("");
   ```
2. En la línea 375, cambia la llamada por:
   ```jsx
     const { codigo, segundosRestantes, error } = useCodigoAutorizacion({ uid: user?.uid, email: user?.email, nombre }, feriaCodigo);
   ```
3. En el modal inline, dentro de `<div className="p-6">` (línea 2465) y **antes** de `<div className="flex justify-center gap-2 mb-4">`, inserta:
   ```jsx
                 <label htmlFor="feria-codigo" className="block text-xs font-medium text-slate-600 mb-1">
                   Feria que autorizas
                 </label>
                 <select
                   id="feria-codigo"
                   value={feriaCodigo}
                   onChange={(e) => setFeriaCodigo(e.target.value)}
                   className="w-full mb-2 px-3 py-2 text-sm border border-slate-300 rounded-lg focus:ring-2 focus:ring-rose-500"
                 >
                   <option value="">Elige una feria</option>
                   {ferias.map((feria) => (
                     <option key={feria.id} value={feria.id}>
                       {feria.nombre}
                     </option>
                   ))}
                 </select>
                 {feriaCodigo === "" && (
                   <p className="text-xs text-amber-700 text-center mb-4">Sin feria elegida el código no autoriza ninguna acción.</p>
                 )}
   ```
4. En la lista `CORREGIDO (clon Firebase):` de la cabecera (después de la línea 74), agrega:
   ```
   // - (S2 refuerzo 2026-10-29, H3) El modal "Tu Código de Autorización" pide elegir la feria: el código
   //   nace con ella y el ticket del que lo valida solo vale en esa feria.
   ```

**Verificación:** corre `cd app && npx vitest run tests/unit/s2RefuerzoCliente.test.js tests/unit/componentesCodigoAutorizacion.test.js`. Esperado: `0 failed`.

**Criterios de aceptación**
- [ ] Sigue presente el literal `const { codigo, segundosRestantes, error } = useCodigoAutorizacion(` (lo exige `componentesCodigoAutorizacion.test.js:57`).
- [ ] Commit: `fix(cliente): GestionFerias genera el código para la feria elegida (Strix S2 refuerzo, PROVISIONAL)`

---

## Tarea 4: Verificar pagos pide código para informe social, precio y retiro (H1 en el cliente) y el Dashboard genera códigos de su feria (H3)

**Archivo:** modificar `app/src/components/Dashboard.jsx`.

**Test primero.** Agrega al final de `s2RefuerzoCliente.test.js`:
```js
describe("H1: Verificar pagos pide código para lo que no es el pago", () => {
  it("importa el modal de código", () => {
    expect(dashboard).toContain('import CodigoAutorizacionModal from "./CodigoAutorizacionModal.jsx";');
  });
  it("define pedirAutorizacion, que solo actúa ante permission-denied", () => {
    const f = cuerpo(dashboard, "pedirAutorizacion");
    expect(f).toContain('if (error?.code !== "permission-denied") return;');
    expect(f).toContain("setAutorizacionPendiente({ puestoId: puesto.id, reintentar });");
  });
  it.each([
    ["toggleInformeSocial", "() => toggleInformeSocial(puesto)"],
    ["guardarPrecioModificado", "() => guardarPrecioModificado(puesto)"],
    ["guardarJustificacion", "() => guardarJustificacion(puesto)"],
    ["retirarVenta", "() => retirarVenta(puesto, justificacion)"],
    ["restaurarVenta", "() => restaurarVenta(puesto)"],
  ])("%s pide código y reintenta", (nombre, reintento) => {
    expect(cuerpo(dashboard, nombre)).toContain(`pedirAutorizacion(error, puesto, ${reintento});`);
  });
  it("marcar el pago no pide código", () => {
    expect(cuerpo(dashboard, "togglePagado")).not.toContain("pedirAutorizacion");
  });
  it("el modal nombra la feria y el puesto", () => {
    expect(dashboard).toContain("isOpen={autorizacionPendiente !== null}");
    expect(dashboard).toContain("puestos={autorizacionPendiente ? [autorizacionPendiente.puestoId] : []}");
  });
  it("el Dashboard genera el código para su feria", () => {
    expect(dashboard).toContain("<CodigoDinamicoDisplay feriaId={feriaIdActual} />");
  });
});
```
Rojo: `cd app && npx vitest run tests/unit/s2RefuerzoCliente.test.js`.

**Implementación** (localiza cada punto por su texto; los números de línea son los de HEAD)
1. Después de la línea 77 (`import CodigoDinamicoDisplay …`), agrega:
   ```jsx
   import CodigoAutorizacionModal from "./CodigoAutorizacionModal.jsx";
   ```
2. En la línea 19, reemplaza `No se usan jspdf-autotable ni html2canvas directamente; tampoco ConfirmModal ni CodigoAutorizacionModal.` por:
   ```
   No se usan jspdf-autotable ni html2canvas directamente; tampoco ConfirmModal. CodigoAutorizacionModal sí (S2 refuerzo 2026-10-29).
   ```
3. Después de la línea 52 (el final de la nota "Precio modificado en VerificarPagosModal…"), agrega:
   ```
   // CORREGIDO (S2 refuerzo 2026-10-29, H1, PROVISIONAL): informe social, precio modificado, justificación y retiro o
   //   restauración exigen ticket de la feria y del puesto. Si la regla rechaza, VerificarPagosModal pide el código
   //   (CodigoAutorizacionModal) y reintenta la misma acción. Marcar o desmarcar el pago sigue sin código.
   ```
4. Después de la línea 560 (`const [justificacionRetiro, setJustificacionRetiro] = useState("No se presentó");`), agrega:
   ```jsx
     const [autorizacionPendiente, setAutorizacionPendiente] = useState(null);
   ```
5. Justo antes de `  const togglePagado = async (puesto) => {`, inserta:
   ```jsx
     // S2 refuerzo (2026-10-29, H1): informe social, precio y retiro exigen ticket de la feria y del puesto.
     // Si la regla rechaza, se pide el código y, validado, se reintenta la misma acción.
     const pedirAutorizacion = (error, puesto, reintentar) => {
       if (error?.code !== "permission-denied") return;
       setAutorizacionPendiente({ puestoId: puesto.id, reintentar });
     };

   ```
6. En cada una de estas funciones, reemplaza su `    } catch {` (y **solo** el de esa función) por `    } catch (error) {` seguido de la línea indicada:

   | Función | Línea que va dentro del `catch` |
   |---|---|
   | `toggleInformeSocial` | `      pedirAutorizacion(error, puesto, () => toggleInformeSocial(puesto));` |
   | `guardarPrecioModificado` | `      pedirAutorizacion(error, puesto, () => guardarPrecioModificado(puesto));` |
   | `guardarJustificacion` | `      pedirAutorizacion(error, puesto, () => guardarJustificacion(puesto));` |
   | `retirarVenta` | `      pedirAutorizacion(error, puesto, () => retirarVenta(puesto, justificacion));` |
   | `restaurarVenta` | `      pedirAutorizacion(error, puesto, () => restaurarVenta(puesto));` |

   `togglePagado` **no se toca**.
7. En el `return` de `VerificarPagosModal`, entre el `      </div>` que cierra `fixed inset-0 z-[51]…` (línea 1504) y el `    </>` (línea 1505), inserta:
   ```jsx
         {autorizacionPendiente !== null && (
           // El contenedor z-[60] deja el modal de código por encima de esta pantalla (z-[51]).
           <div className="relative z-[60]">
             <CodigoAutorizacionModal
               isOpen={autorizacionPendiente !== null}
               onClose={() => setAutorizacionPendiente(null)}
               onSuccess={() => autorizacionPendiente?.reintentar()}
               feriaId={feriaId}
               puestos={autorizacionPendiente ? [autorizacionPendiente.puestoId] : []}
               titulo="Autorizar Modificación"
               descripcion="Cambiar el informe social, el precio o el retiro de una venta requiere un código de autorización de un administrador."
             />
           </div>
         )}
   ```
8. En la línea 3213, cambia `<CodigoDinamicoDisplay />` por `<CodigoDinamicoDisplay feriaId={feriaIdActual} />`.

**Verificación:** corre `cd app && npx vitest run tests/unit/s2RefuerzoCliente.test.js` y luego `cd app && npm run test:unit`. Esperado: `0 failed`.

**Criterios de aceptación**
- [ ] Hay 5 `catch (error)` con `pedirAutorizacion` y `togglePagado` queda intacto.
- [ ] Commit: `fix(cliente): Verificar pagos pide código para informe social, precio y retiro (Strix S2 refuerzo, PROVISIONAL)`

---

## Tarea 5: GestionPuestos manda los puestos al ticket (H2), reintenta la sobrescritura con un código nuevo (H4) y genera códigos de su feria (H3)

**Archivo:** modificar `app/src/components/GestionPuestos.jsx`.

**Test primero.** Agrega al final de `s2RefuerzoCliente.test.js`:
```js
describe("GestionPuestos: puestos del ticket (H2), código de su feria (H3) y reintento (H4)", () => {
  it("manda los puestos de la acción pendiente al modal", () => {
    expect(puestos).toContain("puestos={puestosDeLaAccion}");
    expect(puestos).toContain("accionPendiente.puestos.map((puesto) => puesto.id)");
    expect(puestos).toContain("[accionPendiente.puestoExtra.id]");
  });
  it("genera el código para su feria", () => {
    expect(puestos).toContain("<CodigoDinamicoDisplay feriaId={currentFeriaId} />");
  });
  it("handleSaveVenta deja la acción pendiente en vez de cerrar el formulario", () => {
    const f = cuerpo(puestos, "handleSaveVenta");
    expect(f).toContain('if (resultado.error?.code === "permission-denied" && rol !== "devs") {');
    expect(f).toContain('setAccionPendiente({ tipo: "reintentar_sobrescritura", puestos: puestosAVender, ventaData: ventaData });');
  });
  it("handleCodigoSuccess reintenta el guardado con los mismos datos", () => {
    const f = cuerpo(puestos, "handleCodigoSuccess");
    expect(f).toContain('if (accionPendiente.tipo === "reintentar_sobrescritura" && accionPendiente.puestos) {');
    expect(f).toContain("await handleSaveVenta(puestosReintento, ventaReintento);");
  });
});
```
Rojo: `cd app && npx vitest run tests/unit/s2RefuerzoCliente.test.js`.

**Implementación**
1. **H4.** En `handleSaveVenta`, dentro de `if (!resultado.success) {` (línea 1486) y **antes** de `cerrarVenta();`, inserta:
   ```jsx
             // H4 (S2 refuerzo, 2026-10-29): el ticket vale 5 minutos desde que se validó el código. Si el
             // operador tardó más, la regla rechaza; en vez de perder el formulario se pide un código nuevo
             // y se reintenta el guardado con los mismos datos.
             if (resultado.error?.code === "permission-denied" && rol !== "devs") {
               setAccionPendiente({ tipo: "reintentar_sobrescritura", puestos: puestosAVender, ventaData: ventaData });
               setShowCodigoModal(true);
               setSnackbar({ message: "La autorización venció. Pide un código nuevo para guardar los cambios.", type: "warning" });
               return;
             }
   ```
2. **H2.** Justo antes de `  const handleCodigoSuccess = async (autorizador) => {`, inserta:
   ```jsx
     // S2 refuerzo (2026-10-29, H2): el ticket nombra los puestos de la acción y solo vale para ellos.
     const puestosDeLaAccion = accionPendiente?.puestos
       ? accionPendiente.puestos.map((puesto) => puesto.id)
       : accionPendiente?.puestoExtra
         ? [accionPendiente.puestoExtra.id]
         : [];

   ```
3. **H4.** En `handleCodigoSuccess`, inmediatamente después de `    if (accionPendiente) {`, inserta:
   ```jsx
         if (accionPendiente.tipo === "reintentar_sobrescritura" && accionPendiente.puestos) {
           const { puestos: puestosReintento, ventaData: ventaReintento } = accionPendiente;
           setAutorizadoPor(autorizador);
           setAccionPendiente(null);
           await handleSaveVenta(puestosReintento, ventaReintento);
           return;
         }
   ```
4. En el render de `<CodigoAutorizacionModal` (línea 2863), después de `feriaId={currentFeriaId}`, agrega:
   ```jsx
           puestos={puestosDeLaAccion}
   ```
5. En la línea 2904, cambia `<CodigoDinamicoDisplay />` por `<CodigoDinamicoDisplay feriaId={currentFeriaId} />`.

**Verificación:** corre `cd app && npm run test:unit`. Esperado: `0 failed`, unos 346 tests (324 + 22).

**Criterios de aceptación**
- [ ] `gestionPuestosTicketVendedor`, `gestionPuestosRender`, `gestionPuestosPersonasFeria`, `ticketPorFeria` y `ventaFormAutollenado` siguen en verde.
- [ ] Commit: `fix(cliente): la sobrescritura pide un código nuevo si el ticket venció; el ticket nombra los puestos (Strix S2 refuerzo, PROVISIONAL)`

---

## Tarea 6: Documentación

**Archivo:** agrega al **final** de `docs/hardening-2026-10-27.md` exactamente este texto. No uses "pendiente de César", "TODO", "ratificación" ni marcadores entre `<` y `>`.

```markdown

## Refuerzo del cierre S2 (verificación adversarial 2026-10-29), PROVISIONAL

Una verificación adversarial sobre `b903c30` confirmó que S2 quedó cerrado en lo esencial y encontró cuatro huecos. César autorizó cerrarlos.

- **H1 (MEDIA):** el seguimiento de pagos dejaba cambiar sin código `precioModificado`, `informeSocial`, `justificacion` y el retiro de la venta. Ahora, sin ticket solo se marca o desmarca el pago (`venta.pagado` booleano y `venta.fechaPago` ISO o nulo). Lo demás exige ticket de la feria y del puesto. Los ocho subcampos validan tipo y tamaño cuando cambian (`seguimientoBienFormado`). En el cliente, Verificar pagos pide el código con `CodigoAutorizacionModal` cuando la regla rechaza y reintenta la misma acción.
- **H3 (BAJA-MEDIA):** la feria del ticket la elegía quien consumía el código. Ahora el código nace con `feriaId` (quien lo genera, en una feria que opera) y el ticket debe nombrar la misma feria. GestionFerias pide elegir la feria al mostrar el código.
- **H4 (BAJA):** si el operador tardaba más de 5 minutos en guardar una sobrescritura, el guardado fallaba. Ahora pide un código nuevo y reintenta con los mismos datos, sin perder el formulario. Se eligió reintentar y no pedir el código al guardar porque así no cambia la barrera que protege abrir el formulario precargado con datos personales del comprador.
- **H2 (MEDIA):** el ticket valía para toda la feria. Ahora nombra los puestos de la acción (`puestos`, de 1 a 50) y borrar o anular o modificar una venta exige `puestoId in ticket.puestos` (`operaConTicketDelPuesto`). El tope es 50 y no 10 porque eliminar puestos seleccionados y las ventas legacy pueden pasar de 10.

Justificación de no-bypass: el ticket solo se emite consumiendo un código ajeno en el mismo commit; su feria es la del código y sus puestos quedan fijados al validarlo; nadie lo lee ni lo escribe por otra vía.

Residuales: dentro de los 5 minutos, los puestos nombrados se pueden operar más de una vez (el ticket no se consume); un código generado sin feria se puede consumir, pero su ticket no autoriza nada.

Prueba manual pendiente de César: con un vendedor, marcar un pago (sin código), cambiar el informe social de una venta (pide código), sobrescribir una venta esperando más de 5 minutos antes de guardar (pide un código nuevo y guarda).
```

**Verificación:** corre `cd app && npx vitest run tests/unit/hardeningDoc.test.js`. Esperado: `0 failed`.

**Commit:** `docs: refuerzo del cierre S2 (H1, H2, H3, H4), PROVISIONAL`

---

## Tarea 7: Verificación final y pruebas adversariales

1. Corre `cd app && npm run test:unit`. Esperado: `0 failed`.
2. Corre `cd app && npm run test:reglas`. Esperado: `0 failed`. Si el puerto 8380 está tomado, aplica la regla de reintento de la Tarea 1.
3. Corre `cd app && npm run build`. Esperado: termina con código de salida 0.
4. Pruebas adversariales:
   ```
   mkdir -p .superpowers/minimax/s2-refuerzo-2026-10-29 app/tests/audit
   cp /tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/s2-verif/repo/app/tests/audit/s2bypass.test.js .superpowers/minimax/s2-refuerzo-2026-10-29/s2bypass.test.js
   cp .superpowers/minimax/s2-refuerzo-2026-10-29/s2bypass.test.js app/tests/audit/s2bypass.test.js
   cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/audit/s2bypass.test.js --no-file-parallelism" 2>&1 | tee ../.superpowers/minimax/s2-refuerzo-2026-10-29/s2bypass.salida.txt
   cd .. && rm -r app/tests/audit
   ```
   - Lee el archivo y reporta una tabla `id → PERMITIDO | DENEGADO` para B2a, B2b, B2c, B3a, B3b, B3c y B3i.
   - DENEGADO significa que la escritura del ataque fue rechazada. Eso pasa si su `assertFails` pasa, o si su `assertSucceeds` falla con `PERMISSION_DENIED`.
   - **Esperado:** B2a, B2b, B2c, B3b y B3c DENEGADOS. Para B3a y B3i reporta lo que salga, sin expectativa.
   - Si alguno de los cinco esperados sale PERMITIDO, **no toques las reglas**: reporta el id y el código de ese test, y detente.
5. Corre `git status`. `app/tests/audit/` no debe existir y `.superpowers/` no debe aparecer (está en `.gitignore`).

**Criterios de aceptación**
- [ ] Unitarios, reglas y build en verde.
- [ ] La tabla adversarial está escrita, con los cinco ids esperados en DENEGADO.
- [ ] No se hizo push.

## Fuera de alcance

- S3 (sondeo de códigos), historial falsificable, `user_sessions`, CSP, el runner de deploy y las dependencias (`package.json`, `package-lock.json`).
- La rama `fixup/tarea2-autorizacion-20261027`: no hagas checkout, merge ni cherry-pick.
- `.github/workflows/`, `app/firebase.json`, `app/firebase.test.json` y `emuladores/`.
- `app/tests/reglas/firestore.rules.test.js` y `app/tests/helpers/cierre.js`.
- `togglePagado` en `Dashboard.jsx`, el flujo de venta nueva (`registrarVentasConCupo`) y el rol `alcalde`. El alcalde verá el modal de código si intenta cambiar el seguimiento y la validación le responderá "Código inválido o expirado"; se acepta.
- Consumir el ticket por operación: se deja como residual documentado.
- No publicar, no hacer push y no desplegar.

PLAN_LISTO
