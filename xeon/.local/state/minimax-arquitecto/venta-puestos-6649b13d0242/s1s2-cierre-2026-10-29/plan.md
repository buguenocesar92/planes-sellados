# Plan: cierre de los bypass de Strix S1 y S2 (PROVISIONAL)

## Diagnóstico

**Aviso previo.** Las pruebas de la auditoría (`/tmp/.../venta-audit/tests/s1.test.js`, `s2.test.js` y `s2estado.test.js`) quedan fuera de los directorios que puedo leer, así que no las vi. Los tests nuevos de las Tareas 1 y 3 reproducen cada ataque tal como lo describe el objetivo. César tiene que volver a correr esas pruebas contra el HEAD final (ver Fuera de alcance).

### S2: el update se salta el ticket
- **La regla no protege el update.** En `app/firestore.rules:125-127`, `escrituraPuesto` acepta cualquier update que no sea una venta nueva (`!esVentaNueva()`). Las líneas `:161` y `:166` la usan para `allow create, update`. El ticket solo se exige en `delete` (`:162` y `:167`). Por eso, sin ticket, se puede:
  - anular una venta con `setDoc(ref,{estado:"disponible",venta:null},{merge:true})`;
  - vaciar el documento con `setDoc(ref,{})`;
  - reescribir el comprador o el monto con `updateDoc(ref,{"venta.montoVenta":1})`.
- **El ticket no está atado a una feria.** En `firestore.rules:61-65`, `ticketVigente()`/`operaConTicket()` solo miran `creado`. Un ticket obtenido en una feria sirve para cualquier otra, incluido `ferias/{id}` delete (`:157`). Esto es el punto 6 del objetivo.
- **Autoautorización.** En `firestore.rules:288-298`, la emisión del ticket no compara `autorizadorUid` con `request.auth.uid`. Un admin con `puedeAutorizar` consume su propio código. Esto es el punto 5.
- **Cliente que modifica ventas hechas:**
  - `useFirestore.js:697`: `liberarPuesto` de un puesto extra hace un update.
  - `useFirestore.js:683`: `updatePuesto` sobrescribe la venta con merge.
  - Los callers son `GestionPuestos.jsx:1476`, `:1610`, `:1803` y `:1846`. Para todo rol que no sea `devs`, todos pasan antes por `CodigoAutorizacionModal` (`GestionPuestos.jsx:1577-1605`, `:1647-1680`, `:1734`, `:1763`).
  - El modal llama `validarCodigoAutorizacion(codigoCompleto)` sin feria (`CodigoAutorizacionModal.jsx:99`). Ese ticket se escribe en `useFirestore.js:165-168`.
  - Conclusión: el flujo de código + ticket ya existe; solo le falta la feria.
- **Seguimiento de pagos sin código.** `Dashboard.jsx:880-1023` (VerificarPagosModal) hace `updateDoc` sobre ventas vendidas con estos campos: `venta.pagado`, `fechaPago`, `informeSocial`, `precioModificado`, `justificacion`, `ventaRetirada`, `justificacionRetiro` y `fechaRetiro`. No pide código. Si se exigiera ticket a todo update de una venta, esta pantalla dejaría de funcionar, así que esos 8 subcampos van en lista blanca.
- **Tests que fijan el comportamiento viejo:**
  - `tests/reglas/ticketVendedor.rules.test.js:74-77` dice "solo se gatea el delete".
  - Las semillas de ticket sin `feriaId` están en `ticketVendedor.rules.test.js:30,46,48,52,56,71` y en `ticketAutorizacion.rules.test.js:33,53,55,84`.

### S1: ficha pre-registrada y oráculo de RUT
- **Creación libre.** En `firestore.rules:231-236`, el vendedor crea `personas/{RUT}` para cualquier RUT con `feriasIds` ⊆ sus ferias, sin que exista ninguna venta. Admin y devs no tienen restricción (`:232` y `:238`).
- **Fuga cuando vende un admin.** El admin vende en otra feria y `GestionPuestos.jsx:1353-1371` hace `setDoc(merge)` con `arrayUnion(currentFeriaId)` (lo llama `:1528`, después de la venta). Esa escritura suma la feria y la PII real a la ficha que el atacante ya puede leer (`personaEnMisFerias`, `:216-220`).
- **Oráculo.** Create (`:231`) y update (`:237`, que exige `personaEnMisFerias`) tienen condiciones distintas. Por eso un `setDoc merge` responde OK o `permission-denied` según exista o no el RUT.
- **Tests que fijan el comportamiento viejo:**
  - `tests/reglas/personasFeria.rules.test.js:73-76`, `:83-85`, `:96-106`: crean o amplían fichas sin venta.
  - `tests/reglas/personas.rules.test.js:53`: el vendedor crea una ficha sin venta.
  - `tests/unit/gestionPuestosPersonasFeria.test.js:24`: exige el texto `currentFeriaId ? { feriasIds`.

### Diseño elegido para S1, y por qué
- **La invariante.** Una feria F puede estar en `personas/{rut}.feriasIds` solo si existe un puesto **vendido** en F cuyo `venta.rut` normalizado es `rut`. La escritura trae `origenFeria`, `origenPuesto` y `origenExtra`, que nombran ese puesto. La regla lo comprueba así:
  - lee el puesto con `existsAfter`/`getAfter`, así que funciona tanto en el mismo batch como en una escritura posterior;
  - exige `operaFeria(origenFeria)`;
  - solo permite sumar `origenFeria` a `feriasIds`.
  
  Esto aplica a admin y a vendedor; `devs` queda libre. El costo es de 1 o 2 accesos a documentos (`usuarios`, que ya está en caché, y el puesto). Queda muy por debajo del límite de 10 por operación y 20 por batch, así que no hace falta Admin SDK.
- **Sin oráculo.** Sin una venta respaldante, crear y actualizar fallan igual. Con ella, ambos pasan.
- **La ficha se escribe después de la venta, no en el mismo batch.** Aparto esto de la propuesta del objetivo, por tres razones:
  1. La propiedad de seguridad no depende del batch: la regla verifica el puesto vendido igual.
  2. La sobrescritura (`updatePuesto`) no es transaccional.
  3. Una ficha rechazada (por ejemplo, `feriasIds` con más de 20 ferias, o un campo legacy) abortaría una venta real.
  
  El test de reglas cubre también el caso del mismo batch, por si César prefiere moverla ahí.
- **Riesgo residual (documentado).** Un vendedor que registra una venta **real** a un RUT puede sumar su feria a esa ficha y leer los datos que dejó otra feria. Esa venta queda auditada: consume cupo, lleva `usuarioVenta` y no se anula sin ticket. Cerrar esto del todo exige fichas por feria o escritura en servidor, que es un rediseño.

---

## Tarea 1 (PROVISIONAL): S2 en reglas: update de venta hecha con ticket por feria, sin autoautorización

**Archivos:**
- Crear `app/tests/reglas/strixCierreS2.rules.test.js`.
- Modificar `app/tests/reglas/ticketVendedor.rules.test.js`.
- Modificar `app/tests/reglas/ticketAutorizacion.rules.test.js`.
- Modificar `app/firestore.rules`.

### 1a. Test nuevo (escribirlo primero, COMPLETO)

`app/tests/reglas/strixCierreS2.rules.test.js`:
```js
// app/tests/reglas/strixCierreS2.rules.test.js
// Cierre S2 (auditoría 2026-10-29, PROVISIONAL): el ticket solo protegía `delete`; con `update` un
// vendedor o un admin anulaba, vaciaba o reescribía una venta sin código. Ahora todo update sobre un
// puesto vendido que no sea seguimiento de pago exige ticket de ESA feria; el ticket nombra la feria
// y no se emite consumiendo un código propio. Los `it` de "ataques" pasaban contra 44748c5.
import { beforeAll, beforeEach, afterAll, describe, it } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { deleteDoc, doc, setDoc, updateDoc, writeBatch, serverTimestamp, Timestamp } from "firebase/firestore";
import { crearEntorno, FECHA } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("cierre-s2"); });
afterAll(async () => { await e?.env.cleanup(); });

const codigo = (autorizadorUid) => ({
  autorizadorUid, autorizadorEmail: `${autorizadorUid}@prueba.invalid`, autorizadorNombre: `Nombre ${autorizadorUid}`,
  expira: Timestamp.fromMillis(Date.now() + 60000), usadoPor: null,
});
const vendida = () => ({
  numero: 1, sector: "Sector Molino", estado: "vendido",
  venta: {
    nombrePersona: "Ana Sintética", rut: "7.654.321-6", montoVenta: 5000, cupoFecha: FECHA,
    pagado: false, usuarioVenta: "vend@prueba.invalid",
  },
});
const hace = (ms) => Timestamp.fromMillis(Date.now() - ms);

beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "codigos_autorizacion/123456": codigo("autorizador"),
    "codigos_autorizacion/777777": codigo("autorizador"),
    "ferias/f1/puestos/v1": vendida(),
    "ferias/f1/puestos_extra/x1": { ...vendida(), esExtra: true },
    "ferias/f1/puestos_extra/x2": { numero: 2, sector: "Sector Molino", estado: "disponible", esExtra: true },
    "ferias/f2/puestos/v2": vendida(),
  });
});

function consumir(uid, { codigo: c = "123456", feriaId = "f1" } = {}) {
  const d = e.db(uid);
  const lote = writeBatch(d);
  lote.update(doc(d, "codigos_autorizacion", c), { usadoPor: uid });
  const ticket = { codigo: c, creado: serverTimestamp() };
  if (feriaId !== null) ticket.feriaId = feriaId;
  lote.set(doc(d, "autorizaciones", uid), ticket);
  return lote.commit();
}
const ref = (uid, ruta) => doc(e.db(uid), ruta);
const anular = (uid, ruta) => setDoc(ref(uid, ruta), { estado: "disponible", venta: null }, { merge: true });

describe("S2 cierre: ataques por update sin ticket (pasaban contra 44748c5)", () => {
  for (const uid of ["vend", "admin"]) {
    it(`${uid} no anula una venta con merge {estado:"disponible", venta:null} (puesto y extra)`, async () => {
      await assertFails(anular(uid, "ferias/f1/puestos/v1"));
      await assertFails(anular(uid, "ferias/f1/puestos_extra/x1"));
    });
    it(`${uid} no vacía el doc de una venta con setDoc(ref, {})`, async () => {
      await assertFails(setDoc(ref(uid, "ferias/f1/puestos/v1"), {}));
    });
    it(`${uid} no reescribe comprador, monto ni fecha de cupo`, async () => {
      await assertFails(setDoc(ref(uid, "ferias/f1/puestos/v1"), { venta: { nombrePersona: "Otro", rut: "1-9" } }, { merge: true }));
      await assertFails(updateDoc(ref(uid, "ferias/f1/puestos/v1"), { "venta.montoVenta": 1 }));
      await assertFails(updateDoc(ref(uid, "ferias/f1/puestos/v1"), { "venta.cupoFecha": "2026-11-11" }));
    });
    it(`${uid} no cambia campos fuera de venta en un puesto vendido`, async () => {
      await assertFails(updateDoc(ref(uid, "ferias/f1/puestos/v1"), { numero: 99 }));
    });
  }
});

describe("S2 cierre: con ticket de la feria sí se anula y se modifica", () => {
  it("vendedor con ticket de f1 anula el extra y reescribe la venta de un puesto", async () => {
    await assertSucceeds(consumir("vend"));
    await assertSucceeds(anular("vend", "ferias/f1/puestos_extra/x1"));
    await assertSucceeds(setDoc(ref("vend", "ferias/f1/puestos/v1"),
      { estado: "vendido", venta: { nombrePersona: "Ana Corregida", montoVenta: 6000 } }, { merge: true }));
  });
  it("admin con ticket de f1 anula", async () => {
    await assertSucceeds(consumir("admin"));
    await assertSucceeds(anular("admin", "ferias/f1/puestos/v1"));
  });
  it("devs anula sin ticket", async () => {
    await assertSucceeds(anular("dev", "ferias/f1/puestos/v1"));
  });
  it("un ticket de 6 minutos ya no sirve", async () => {
    await e.sembrar({ "autorizaciones/vend": { codigo: "123456", creado: hace(6 * 60000), feriaId: "f1" } });
    await assertFails(anular("vend", "ferias/f1/puestos/v1"));
  });
});

describe("S2 cierre: el ticket está atado a una feria (punto 6)", () => {
  it("un ticket de f2 no sirve para anular ni borrar en f1", async () => {
    await e.sembrar({ "autorizaciones/vend": { codigo: "123456", creado: hace(1000), feriaId: "f2" } });
    await assertFails(anular("vend", "ferias/f1/puestos/v1"));
    await assertFails(deleteDoc(ref("vend", "ferias/f1/puestos/v1")));
  });
  it("un ticket sin feriaId (formato anterior) no sirve para nada", async () => {
    await e.sembrar({ "autorizaciones/vend": { codigo: "123456", creado: hace(1000) } });
    await assertFails(anular("vend", "ferias/f1/puestos/v1"));
    await assertFails(deleteDoc(ref("vend", "ferias/f1/puestos/v1")));
  });
  it("admin con ticket de f1 no borra la feria f2; con ticket de f2 sí", async () => {
    await e.sembrar({ "autorizaciones/admin": { codigo: "123456", creado: hace(1000), feriaId: "f1" } });
    await assertFails(deleteDoc(ref("admin", "ferias/f2")));
    await e.sembrar({ "autorizaciones/admin": { codigo: "123456", creado: hace(1000), feriaId: "f2" } });
    await assertSucceeds(deleteDoc(ref("admin", "ferias/f2")));
  });
  it("el ticket solo acepta un feriaId con forma de id", async () => {
    await assertFails(consumir("vend", { feriaId: "f1/puestos/v1" }));
    await assertFails(consumir("vend", { feriaId: "" }));
  });
  it("sin feriaId el ticket se emite igual (autorizaciones que no son de una feria)", async () => {
    await assertSucceeds(consumir("admin", { feriaId: null }));
  });
});

describe("S2 cierre: sin autoautorización (punto 5)", () => {
  it("el autorizador no emite un ticket consumiendo su propio código", async () => {
    await assertFails(consumir("autorizador", { codigo: "777777" }));
  });
  it("otro usuario sí consume ese código", async () => {
    await assertSucceeds(consumir("vend", { codigo: "777777" }));
  });
});

describe("S2 cierre: lo que no cambia", () => {
  it("el seguimiento de pago (Dashboard) sigue sin código", async () => {
    await assertSucceeds(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
      { "venta.pagado": true, "venta.fechaPago": "2026-11-10T12:00:00.000Z" }));
    await assertSucceeds(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
      { "venta.informeSocial": true, "venta.precioModificado": 3000, "venta.justificacion": "informe.pdf" }));
    await assertSucceeds(updateDoc(ref("vend", "ferias/f1/puestos/v1"),
      { "venta.ventaRetirada": true, "venta.justificacionRetiro": "x", "venta.fechaRetiro": "2026-11-10T12:00:00.000Z" }));
  });
  it("una venta nueva no pide ticket", async () => {
    const d = e.db("vend");
    const lote = writeBatch(d);
    lote.set(doc(d, "ferias/f1/puestos", "n1"),
      { numero: 5, sector: "Sector Molino", estado: "vendido", venta: { nombrePersona: "X", cupoFecha: FECHA } }, { merge: true });
    lote.set(doc(d, "ferias/f1/cupos_diarios", FECHA), { vendidos: 1, actualizado: serverTimestamp(), puestoId: "n1" });
    await assertSucceeds(lote.commit());
  });
  it("liberar un puesto extra disponible no pide ticket", async () => {
    await assertSucceeds(anular("vend", "ferias/f1/puestos_extra/x2"));
  });
  it("alcalde no anula ni con un ticket sembrado", async () => {
    await e.sembrar({ "autorizaciones/alcalde": { codigo: "123456", creado: hace(1000), feriaId: "f1" } });
    await assertFails(anular("alcalde", "ferias/f1/puestos/v1"));
  });
});
```

### 1b. Ajustar los tests existentes (autorizado por el arquitecto)

En `app/tests/reglas/ticketVendedor.rules.test.js`:
- Línea 30: reemplazar por `lote.set(doc(d, "autorizaciones", uid), { codigo, creado: serverTimestamp(), feriaId: "f1" });`
- Líneas 46, 48, 52, 56 y 71: agregar `, feriaId: "f1"` dentro de cada objeto de ticket sembrado. Por ejemplo, la 46 queda `{ codigo: "123456", creado: hace(6 * 60000), feriaId: "f1" }`.
- Línea 74: cambiar solo el título a `"el vendedor sin ticket sigue creando y liberando puestos extra disponibles (la venta hecha se protege en strixCierreS2)"`.

En `app/tests/reglas/ticketAutorizacion.rules.test.js`:
- Línea 33: reemplazar por `lote.set(doc(d, "autorizaciones", uid), { codigo, creado: serverTimestamp(), feriaId: "f1", ...extra });`
- Líneas 53, 55 y 84: agregar `, feriaId: "f1"` al objeto sembrado.

### 1b-bis. Ajuste adicional en `app/tests/reglas/inscripciones.rules.test.js` (autorizado por el arquitecto, 2026-10-29)

Aparece porque la ronda 1 se detuvo con `bloqueo.md`: dos tests de este archivo fijaban el comportamiento que S2 cierra. Su intención es el **contador de cupo**, no el ticket, así que se conserva su intención y solo se les da el ticket que ahora exigen las reglas:

1. Test `"editar una venta ya vendida (pago, sobrescritura) no exige contador"` (~línea 169): **antes** del `setDoc(... venta("2026-11-09", { venta: { nombrePersona: "Y", cupoFecha: "2026-11-09" } }), { merge: true })` de la línea ~172, sembrar con `env.withSecurityRulesDisabled` un ticket vigente del `admin` atado a la feria, con la MISMA forma que usa `strixCierreS2.rules.test.js` para un ticket válido (al menos `codigo`, `creado: new Date(Date.now() - 60000)` y `feriaId: "f1"`, más cualquier otro campo obligatorio que exijan las reglas de 1d). La línea ~171 (`"venta.pagado": true`) queda igual y debe seguir pasando SIN ticket (lista blanca de seguimiento de pagos). Agregar un comentario de una línea: la sobrescritura de una venta hecha exige ticket de su feria (S2, cubierto sin ticket en `strixCierreS2.rules.test.js`).
2. Test `"liberar (borrar) un puesto sigue permitido"` (~línea 175): al ticket sembrado `{ codigo: "123456", creado: ... }` agregarle `feriaId: "f1"` (y los demás campos obligatorios de 1d, si los hay).

No se cambia ningún `assertSucceeds`/`assertFails` ni otro test de ese archivo. Criterio: `npm run test:reglas` completo en verde.

### 1c. Comprobar que el test falla ANTES del cambio de reglas

Desde `/home/cesar/Dev/muni/venta-puestos/app`:
```
npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/strixCierreS2.rules.test.js --no-file-parallelism"
```
Salida esperada: FAIL.
- Los 8 `it` de "ataques" fallan con `Expected request to fail, but it succeeded`.
- También falla "el autorizador no emite un ticket consumiendo su propio código".
- Los que consumen con `feriaId` también fallan, porque hoy `hasOnly(['codigo','creado'])` los rechaza.

### 1d. Cambios en `app/firestore.rules`

**(i)** Reemplazar las líneas 58-65 (comentario, `rutaTicket`, `ticketVigente`, `operaConTicket`) por:
```
    // Ticket de autorización: lo emite validarCodigoAutorizacion al consumir un código AJENO.
    // Vale 5 minutos y SOLO en la feria que nombra (`feriaId`). Se exige a `admin` para borrar ferias,
    // y a `admin` y `vendedor` para borrar puestos y para anular o modificar una venta ya hecha
    // (S2, hardening 2026-10-27; cierre 2026-10-29, PROVISIONAL). `devs` no lo necesita.
    function rutaTicket() { return /databases/$(database)/documents/autorizaciones/$(request.auth.uid); }
    function ticketVigente(feriaId) {
      return exists(rutaTicket())
        && get(rutaTicket()).data.creado + duration.value(5, 'm') > request.time
        && get(rutaTicket()).data.get('feriaId', '') == feriaId;
    }
    function operaConTicket(feriaId) { return esRol(['devs']) || ticketVigente(feriaId); }
```

**(ii)** Reemplazar las líneas 125-127 (`function escrituraPuesto ... }`) por:
```
    // Subcampos de `venta` que el seguimiento de pagos (Dashboard › Verificar pagos) cambia sin código.
    function soloSeguimientoDePago() {
      return request.resource.data.diff(resource.data).affectedKeys().hasOnly(['venta'])
        && request.resource.data.venta is map
        && resource.data.venta is map
        && request.resource.data.venta.diff(resource.data.venta).affectedKeys().hasOnly(['pagado', 'fechaPago',
             'informeSocial', 'precioModificado', 'justificacion', 'ventaRetirada', 'justificacionRetiro', 'fechaRetiro']);
    }
    // S2 (cierre 2026-10-29, PROVISIONAL): sobre un puesto ya vendido, todo update que no sea seguimiento
    // de pago (anular, vaciar el doc, cambiar comprador, monto o fecha de cupo) exige ticket de la feria.
    function tocaVentaHecha() {
      return request.method == 'update' && resource.data.get('estado', '') == 'vendido' && !soloSeguimientoDePago();
    }
    function escrituraPuesto(feriaId, puestoId) {
      return operaFeria(feriaId)
        && (!esVentaNueva() || (cupoIncrementado(feriaId) && reservaLibreOPropia(feriaId, puestoId)))
        && (!tocaVentaHecha() || operaConTicket(feriaId));
    }
```

**(iii)** Línea 157: `allow delete: if esRol(['devs']) || (esRol(['admin']) && ticketVigente(feriaId));`

**(iv)** Líneas 162 y 167: `allow delete: if operaFeria(feriaId) && operaConTicket(feriaId);`

**(v)** Reemplazar el bloque `match /autorizaciones/{uid} { ... }` (líneas 286-300) por:
```
    // Ticket de autorización (uno por usuario). Solo se emite consumiendo, en el mismo commit, un código
    // vivo que NO generó el propio usuario (sin autoautorización), y nombra opcionalmente la feria en la
    // que vale (`feriaId`; sin ella no autoriza nada en ninguna feria). Nadie lo lee desde el cliente.
    match /autorizaciones/{uid} {
      allow read: if false;
      allow create, update: if esRol(['devs', 'admin', 'vendedor'])
        && request.auth.uid == uid
        && request.resource.data.keys().hasOnly(['codigo', 'creado', 'feriaId'])
        && request.resource.data.codigo is string
        && request.resource.data.codigo.matches('^[0-9]{6}$')
        && request.resource.data.creado == request.time
        && (!('feriaId' in request.resource.data)
          || (request.resource.data.feriaId is string && request.resource.data.feriaId.matches('^[A-Za-z0-9_-]{1,100}$')))
        && existsAfter(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo))
        && getAfter(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo)).data.usadoPor == request.auth.uid
        && get(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo)).data.usadoPor == null
        && get(/databases/$(database)/documents/codigos_autorizacion/$(request.resource.data.codigo)).data.autorizadorUid != request.auth.uid;
      allow delete: if false;
    }
```

**Verificación.** Primero el mismo comando de 1c. Salida esperada: `Tests  23 passed (23)`. Después la suite completa:
```
npm run test:reglas
```
Salida esperada: todos los `Test Files` en passed y `0 failed`.

**Criterios de aceptación:**
- [ ] No queda ninguna llamada a `ticketVigente()` u `operaConTicket()` sin argumento.
- [ ] `strixCierreS2` tiene 23/23 en verde.
- [ ] Todo `tests/reglas` está en verde: `panelVentas`, `reservas`, `cuposCodigos`, `firestore.rules.test.js` sin tocar, y `ticket*` con los ajustes de 1b.
- [ ] Commit local: `fix(reglas): ticket por feria para anular o modificar ventas y sin autoautorización (Strix S2 cierre, PROVISIONAL)`.

---

## Tarea 2 (PROVISIONAL): el cliente emite el ticket con la feria y rechaza un código propio

**Archivos a modificar:**
- `app/src/hooks/useFirestore.js`
- `app/src/components/CodigoAutorizacionModal.jsx`
- `app/src/components/GestionPuestos.jsx`
- `app/src/components/GestionFerias.jsx`
- `app/tests/unit/validarCodigoTicket.test.js`

**Archivo a crear:** `app/tests/unit/ticketPorFeria.test.js`.

### 2a. Tests primero

En `app/tests/unit/validarCodigoTicket.test.js`, agregar dentro del `describe` existente, después del último `it` (línea 59):
```js
  it("con feria, el ticket la nombra", async () => {
    txMock.get.mockResolvedValue(vigente());
    txMock.set.mockClear();
    const r = await validarCodigoAutorizacion("123456", "f1");
    expect(r.valido).toBe(true);
    expect(txMock.set).toHaveBeenCalledWith(
      { path: "autorizaciones/u1" },
      { codigo: "123456", creado: "SERVER_TS", feriaId: "f1" },
    );
  });
  it("un código generado por el mismo usuario no se consume ni emite ticket", async () => {
    txMock.get.mockResolvedValue({ exists: () => true, data: () => ({ ...vigente().data(), autorizadorUid: "u1" }) });
    txMock.update.mockClear();
    txMock.set.mockClear();
    const r = await validarCodigoAutorizacion("123456", "f1");
    expect(r.valido).toBe(false);
    expect(r.mensaje).toBe("No puedes autorizarte con un código generado por ti.");
    expect(txMock.update).not.toHaveBeenCalled();
    expect(txMock.set).not.toHaveBeenCalled();
  });
```

Nuevo `app/tests/unit/ticketPorFeria.test.js`:
```js
// app/tests/unit/ticketPorFeria.test.js
// S2 (cierre 2026-10-29, PROVISIONAL): el ticket de autorización vale solo en la feria que nombra, así que
// el modal de código recibe la feria y se la pasa a validarCodigoAutorizacion.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");
const modal = leer("../../src/components/CodigoAutorizacionModal.jsx");
const puestos = leer("../../src/components/GestionPuestos.jsx");
const ferias = leer("../../src/components/GestionFerias.jsx");

describe("el ticket de autorización nombra la feria", () => {
  it("el modal recibe feriaId y lo pasa a validarCodigoAutorizacion", () => {
    expect(modal).toMatch(/const CodigoAutorizacionModal = \(\{[^}]*\bferiaId\b[^}]*\}\) =>/);
    expect(modal).toContain("validarCodigoAutorizacion(codigoCompleto, feriaId)");
  });
  it("GestionPuestos pasa la feria actual", () => {
    expect(puestos).toContain("feriaId={currentFeriaId}");
  });
  it("GestionFerias pasa la feria de la acción pendiente", () => {
    expect(ferias).toContain("feriaId={accionPendiente?.feriaId || accionPendiente?.feria?.id}");
  });
});
```

Comprobar que fallan: `npx vitest run tests/unit/validarCodigoTicket.test.js tests/unit/ticketPorFeria.test.js` desde `app/` debe dar FAIL (5 tests fallidos).

### 2b. Implementación

**`useFirestore.js`:**
1. Justo antes de la línea 145, agregar:
   ```js
   const CODIGO_PROPIO = "propio";
   export const MENSAJE_CODIGO_PROPIO = "No puedes autorizarte con un código generado por ti.";
   ```
2. Línea 145: cambiar la firma a `export async function validarCodigoAutorizacion(codigoIngresado, feriaId) {`.
3. Después de la línea 159 (`if (!expira || expira <= Date.now()) return null;`), insertar:
   ```js
      // Sin autoautorización (S2, cierre 2026-10-29): las reglas no emiten el ticket con un código propio.
      if (datos.autorizadorUid === auth.currentUser.uid) return CODIGO_PROPIO;
   ```
4. Líneas 165-168: el objeto del ticket pasa a ser:
   ```js
      transaccion.set(doc(db, "autorizaciones", auth.currentUser.uid), {
        codigo: codigoIngresado,
        creado: serverTimestamp(),
        // El ticket vale solo en esta feria (S2, cierre 2026-10-29).
        ...(typeof feriaId === "string" && feriaId !== "" ? { feriaId: feriaId } : {}),
      });
   ```
5. Antes de `if (!datosCodigo) {` (línea 171), insertar:
   ```js
    if (datosCodigo === CODIGO_PROPIO) {
      return { valido: false, mensaje: MENSAJE_CODIGO_PROPIO };
    }
   ```

**`CodigoAutorizacionModal.jsx`:**
- En el destructuring de las líneas 33-39, agregar `feriaId,` después de `onSuccess,`.
- Línea 99: `const resultado = await validarCodigoAutorizacion(codigoCompleto, feriaId);`
- En el bloque de notas del encabezado, agregar la línea: `// - (2026-10-29, S2 cierre) Recibe \`feriaId\`: el ticket que emite la validación vale solo en esa feria.`

**`GestionPuestos.jsx`:** en el `<CodigoAutorizacionModal` de la línea 2852, agregar la prop `feriaId={currentFeriaId}` después de `onSuccess={handleCodigoSuccess}`.

**`GestionFerias.jsx`:** en el `<CodigoAutorizacionModal` de la línea ~2528, agregar `feriaId={accionPendiente?.feriaId || accionPendiente?.feria?.id}` después de `onSuccess={handleAutorizacionExitosa}`. **No** agregar ni quitar ninguna aparición de `confirm(`, porque `tests/unit/gestionFeriasNormas.test.js:38` las cuenta.

**Verificación:** `npm run test:unit`. Salida esperada: `0 failed`. `validarCodigoTicket` debe tener 4 tests y `ticketPorFeria` 3.

**Criterios de aceptación:**
- [ ] Llamar `validarCodigoAutorizacion("123456")` sin feria sigue escribiendo exactamente `{codigo, creado}`.
- [ ] Con feria, el ticket incluye `feriaId`.
- [ ] Con un código propio no hay update, no hay set, y se devuelve el mensaje exacto.
- [ ] Commit: `fix(cliente): el ticket de autorización nombra la feria y rechaza el código propio (Strix S2 cierre, PROVISIONAL)`.

---

## Tarea 3 (PROVISIONAL): S1 en reglas: la ficha solo la crea o amplía una venta real

**Archivos:**
- Crear `app/tests/reglas/strixCierreS1.rules.test.js`.
- Modificar `app/tests/reglas/personasFeria.rules.test.js`.
- Modificar `app/tests/reglas/personas.rules.test.js`.
- Modificar `app/firestore.rules`.

### 3a. Test nuevo, COMPLETO

`app/tests/reglas/strixCierreS1.rules.test.js`:
```js
// app/tests/reglas/strixCierreS1.rules.test.js
// Cierre S1 (auditoría 2026-10-29, PROVISIONAL). Antes (44748c5): un vendedor creaba `personas/{RUT}` de
// cualquier RUT con su feria y, cuando un admin vendía a esa persona en otra feria, el merge del panel le
// dejaba leer la PII real; además create-vs-update revelaba si el RUT existía. Ahora admin y vendedor solo
// crean o amplían una ficha respaldada por un puesto vendido a ese RUT en una feria que operan, y solo
// suman esa feria a `feriasIds`. Los `it` de "ataques" pasaban contra 44748c5.
import { beforeAll, beforeEach, afterAll, describe, it, expect } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { arrayUnion, doc, getDoc, setDoc, writeBatch, serverTimestamp } from "firebase/firestore";
import { crearEntorno, FECHA } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("cierre-s1"); });
afterAll(async () => { await e?.env.cleanup(); });

const RUT_NUEVO = "76543216"; // 7.654.321-6: sin ficha; vendido en f1 (v1) y en f2 (w1)
const RUT_F2 = "222222222"; // 22.222.222-2: ficha solo de f2; vendido solo en f2 (w2)
const RUT_SOLO_F2 = "88888888"; // 8.888.888-8: sin ficha; vendido solo en f2 (w3)

const vendedor = (uid, ferias) => ({
  uid, rol: "vendedor", nombre: `Nombre ${uid}`, email: `${uid}@prueba.invalid`,
  activo: true, puedeAutorizar: false, feriasAsignadas: ferias,
});
const vendido = (rut) => ({
  numero: 1, sector: "Sector Molino", estado: "vendido",
  venta: { nombrePersona: "Persona Sintética", rut, cupoFecha: FECHA },
});
const ficha = (extra = {}) => ({
  nombrePersona: "Persona Sintética", rut: "7.654.321-6", telefono: "+56 9 1234 5678", giro: "Bazar",
  actualizado: serverTimestamp(), ...extra,
});
const origen = (feria, puesto, extra = false) => ({ origenFeria: feria, origenPuesto: puesto, origenExtra: extra });
const p = (uid, id) => doc(e.db(uid), "personas", id);
const merge = (uid, id, datos) => setDoc(p(uid, id), { ...datos, actualizado: serverTimestamp() }, { merge: true });

beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/multi": vendedor("multi", ["f1", "f2"]),
    "personas/222222222": {
      nombrePersona: "Persona Real", rut: "22.222.222-2", telefono: "+56 9 2222 2222", giro: "Bazar",
      actualizado: new Date(), feriasIds: ["f2"],
    },
    "ferias/f1/puestos/v1": vendido("7.654.321-6"),
    "ferias/f1/puestos/v9": vendido("9.999.999-9"),
    "ferias/f1/puestos/d1": { numero: 3, sector: "Sector Molino", estado: "disponible" },
    "ferias/f2/puestos/w1": vendido("7.654.321-6"),
    "ferias/f2/puestos/w2": vendido("22.222.222-2"),
    "ferias/f2/puestos/w3": vendido("8.888.888-8"),
  });
});

describe("S1 cierre: ataques (pasaban contra 44748c5)", () => {
  it("el vendedor no pre-registra la ficha de un RUT al que no vendió", async () => {
    await assertFails(setDoc(p("vend", RUT_SOLO_F2), ficha({ rut: "8.888.888-8", feriasIds: ["f1"] })));
    await assertFails(merge("vend", RUT_SOLO_F2, { rut: "8.888.888-8", feriasIds: arrayUnion("f1") }));
  });
  it("ni apuntando a un puesto disponible, a la venta de otro RUT, a un extra inexistente o a otra feria", async () => {
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1"], ...origen("f1", "d1") })));
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1"], ...origen("f1", "v9") })));
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1"], ...origen("f1", "v1", true) })));
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f2"], ...origen("f2", "w1") })));
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1"], ...origen("f1", "v1/x/y") })));
  });
  it("con una venta real no suma otra feria que la de esa venta", async () => {
    await assertFails(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1", "f2"], ...origen("f1", "v1") })));
    await assertFails(setDoc(p("multi", RUT_NUEVO), ficha({ feriasIds: ["f2"], ...origen("f1", "v1") })));
  });
  it("el admin tampoco crea fichas sin venta ni suma otra feria que la de la venta", async () => {
    await assertFails(setDoc(p("admin", RUT_NUEVO), ficha()));
    await assertFails(setDoc(p("admin", RUT_NUEVO), ficha({ feriasIds: ["f1"] })));
    await assertFails(setDoc(p("admin", RUT_NUEVO), ficha({ feriasIds: ["f1", "f2"], ...origen("f2", "w1") })));
    await assertFails(merge("admin", RUT_F2, { feriasIds: arrayUnion("f1"), ...origen("f2", "w2") }));
  });
  it("el vendedor no amplía a su feria una ficha ajena usando una venta de otra feria", async () => {
    await assertFails(merge("vend", RUT_F2, { feriasIds: arrayUnion("f1"), ...origen("f2", "w2") }));
  });
  it("sin venta no hay oráculo: el merge falla igual si el RUT existe (update) o no (create)", async () => {
    const intento = { telefono: "+56 9 9999 9999", feriasIds: arrayUnion("f1") };
    await assertFails(merge("vend", RUT_SOLO_F2, intento));
    await assertFails(merge("vend", RUT_F2, intento));
  });
  it("escenario de la auditoría: el admin vende en f2 y el vendedor de f1 no queda leyendo la ficha", async () => {
    await assertFails(setDoc(p("vend", RUT_SOLO_F2), ficha({ rut: "8.888.888-8", feriasIds: ["f1"] })));
    await assertSucceeds(merge("admin", RUT_SOLO_F2,
      { ...ficha({ rut: "8.888.888-8" }), feriasIds: arrayUnion("f2"), ...origen("f2", "w3") }));
    await assertFails(getDoc(p("vend", RUT_SOLO_F2)));
    expect((await e.leer(`personas/${RUT_SOLO_F2}`)).feriasIds).toEqual(["f2"]);
  });
});

describe("S1 cierre: el flujo legítimo sigue", () => {
  it("venta y ficha en el mismo batch: la regla ve la venta con getAfter", async () => {
    const d = e.db("vend");
    const lote = writeBatch(d);
    lote.set(doc(d, "ferias/f1/puestos", "n1"), {
      numero: 7, sector: "Sector Molino", estado: "vendido",
      venta: { nombrePersona: "Persona Nueva", rut: "12.345.678-5", cupoFecha: FECHA },
    }, { merge: true });
    lote.set(doc(d, "ferias/f1/cupos_diarios", FECHA), { vendidos: 1, actualizado: serverTimestamp(), puestoId: "n1" });
    lote.set(doc(d, "personas", "123456785"),
      ficha({ rut: "12.345.678-5", feriasIds: arrayUnion("f1"), ...origen("f1", "n1") }), { merge: true });
    await assertSucceeds(lote.commit());
    await assertSucceeds(getDoc(p("vend", "123456785")));
  });
  it("ficha después de la venta (como hace el panel), con puesto extra y dígito k en minúscula", async () => {
    await e.sembrar({ "ferias/f1/puestos_extra/xk": { ...vendido("10.000.000-k"), esExtra: true } });
    await assertSucceeds(merge("vend", "10000000K",
      { ...ficha({ rut: "10.000.000-k" }), feriasIds: arrayUnion("f1"), ...origen("f1", "xk", true) }));
  });
  it("con venta propia, crear y ampliar pasan igual (tampoco hay oráculo) y el vendedor queda viendo la ficha", async () => {
    await e.sembrar({ "ferias/f1/puestos/k2": vendido("22.222.222-2") });
    await assertSucceeds(merge("vend", RUT_NUEVO, { telefono: "+56 9 9999 9999", feriasIds: arrayUnion("f1"), ...origen("f1", "v1") }));
    await assertSucceeds(merge("vend", RUT_F2, { telefono: "+56 9 9999 9999", feriasIds: arrayUnion("f1"), ...origen("f1", "k2") }));
    expect((await e.leer(`personas/${RUT_F2}`)).feriasIds).toEqual(["f2", "f1"]);
    await assertSucceeds(getDoc(p("vend", RUT_F2)));
  });
  it("el vendedor con dos ferias suma f2 cuando vende en f2", async () => {
    await assertSucceeds(setDoc(p("vend", RUT_NUEVO), ficha({ feriasIds: ["f1"], ...origen("f1", "v1") })));
    await assertSucceeds(merge("multi", RUT_NUEVO, { feriasIds: arrayUnion("f2"), ...origen("f2", "w1") }));
    expect((await e.leer(`personas/${RUT_NUEVO}`)).feriasIds).toEqual(["f1", "f2"]);
  });
  it("devs sigue escribiendo fichas sin venta", async () => {
    await assertSucceeds(setDoc(p("dev", "87654327"), ficha()));
  });
});
```

### 3b. Ajustar los tests existentes (autorizado por el arquitecto)

**`app/tests/reglas/personasFeria.rules.test.js`:**
- Después de la línea 26, agregar:
  ```js
  const origen = (feria, puesto) => ({ origenFeria: feria, origenPuesto: puesto, origenExtra: false });
  ```
- Dentro del `e.sembrar({...})` del `beforeEach`, después de la línea 36, agregar:
  ```js
      "ferias/f1/puestos/v1": { estado: "vendido", venta: { nombrePersona: "Ana Sintética", rut: "7.654.321-6" } },
      "ferias/f1/puestos/v2": { estado: "vendido", venta: { nombrePersona: "Persona Sintética", rut: "11.111.111-1" } },
      "ferias/f1/puestos/v5": { estado: "vendido", venta: { nombrePersona: "Persona Sintética", rut: "55.555.555-5" } },
      "ferias/f2/puestos/w1": { estado: "vendido", venta: { nombrePersona: "Persona Sintética", rut: "11.111.111-1" } },
      "ferias/f2/puestos/w2": { estado: "vendido", venta: { nombrePersona: "Persona Sintética", rut: "22.222.222-2" } },
  ```
- Reemplazar el `describe("S1: escritura de fichas", ...)` completo (líneas 72-117) por:
  ```js
  describe("S1: escritura de fichas (respaldada por una venta; cierre 2026-10-29, PROVISIONAL)", () => {
    it("vendedor crea la ficha de una persona a la que vendió en su feria", async () => {
      await assertSucceeds(setDoc(p("vend", "76543216"), ficha({ feriasIds: ["f1"], ...origen("f1", "v1") })));
      await assertSucceeds(getDoc(p("vend", "76543216")));
    });
    it("vendedor no crea ficha sin feriasIds, vacía, con ferias ajenas o con más ferias que la de la venta", async () => {
      await assertFails(setDoc(p("vend", "76543216"), ficha({ ...origen("f1", "v1") })));
      await assertFails(setDoc(p("vend", "76543216"), ficha({ feriasIds: [], ...origen("f1", "v1") })));
      await assertFails(setDoc(p("vend", "76543216"), ficha({ feriasIds: ["f2"], ...origen("f1", "v1") })));
      await assertFails(setDoc(p("vend", "76543216"), ficha({ feriasIds: ["f1", "f2"], ...origen("f1", "v1") })));
    });
    it("vendedor actualiza la ficha de su feria solo si la respalda una venta", async () => {
      await assertSucceeds(setDoc(p("vend", "111111111"), { telefono: "+56 9 9999 9999", ...origen("f1", "v2"), actualizado: serverTimestamp() }, { merge: true }));
      await assertFails(setDoc(p("vend", "111111111"), { telefono: "+56 9 9999 9999", actualizado: serverTimestamp() }, { merge: true }));
    });
    it("vendedor no escribe la ficha de otra feria ni la legacy sin venta en su feria", async () => {
      await assertFails(setDoc(p("vend", "222222222"), { telefono: "+56 9 9999 9999", actualizado: serverTimestamp() }, { merge: true }));
      await assertFails(setDoc(p("vend", "333333333"), { telefono: "+56 9 9999 9999", actualizado: serverTimestamp() }, { merge: true }));
    });
    it("vendedor no se agrega a la ficha de una feria que no es suya", async () => {
      await assertFails(setDoc(p("vend", "222222222"), { feriasIds: arrayUnion("f1"), actualizado: serverTimestamp() }, { merge: true }));
      await assertFails(setDoc(p("vend", "222222222"), { feriasIds: arrayUnion("f1"), ...origen("f2", "w2"), actualizado: serverTimestamp() }, { merge: true }));
    });
    it("vendedor no quita ferias de una ficha compartida", async () => {
      await assertFails(setDoc(p("vend", "555555555"), { feriasIds: ["f1"], ...origen("f1", "v5"), actualizado: serverTimestamp() }, { merge: true }));
    });
    it("vendedor con dos ferias suma la otra a una ficha que ya ve, si vendió en esa otra", async () => {
      await assertSucceeds(setDoc(p("multi", "111111111"), { feriasIds: arrayUnion("f2"), ...origen("f2", "w1"), actualizado: serverTimestamp() }, { merge: true }));
    });
    it("devs crea fichas sin feriasIds ni venta; admin ya no", async () => {
      await assertFails(setDoc(p("admin", "76543216"), ficha()));
      await assertSucceeds(setDoc(p("dev", "87654327"), ficha()));
    });
    it("admin crea con la feria de la venta; un feriasIds que no es lista falla", async () => {
      await assertSucceeds(setDoc(p("admin", "76543216"), ficha({ feriasIds: ["f1"], ...origen("f1", "v1") })));
      await assertFails(setDoc(p("admin", "87654327"), ficha({ feriasIds: "f1", ...origen("f1", "v1") })));
    });
    it("campos no permitidos y formato de id siguen fallando", async () => {
      await assertFails(setDoc(p("vend", "76543216"), ficha({ feriasIds: ["f1"], ...origen("f1", "v1"), password: "x" })));
      await assertFails(setDoc(p("vend", "abc"), ficha({ feriasIds: ["f1"], ...origen("f1", "v1") })));
      await assertFails(setDoc(p("alcalde", "76543216"), ficha({ feriasIds: ["f1"], ...origen("f1", "v1") })));
    });
    it("solo devs borra", async () => {
      await assertFails(deleteDoc(p("admin", "111111111")));
      await assertFails(deleteDoc(p("vend", "111111111")));
      await assertSucceeds(deleteDoc(p("dev", "111111111")));
    });
  });
  ```

**`app/tests/reglas/personas.rules.test.js`:**
- Después de la línea 37, agregar:
  ```js
      await setDoc(doc(s, "ferias/f1/puestos", "v1"), { estado: "vendido", venta: { nombrePersona: "Ana", rut: "7.654.321-6" } });
  ```
- Línea 52: cambiar el título a `"vendedor/admin escriben fichas respaldadas por una venta, con campos permitidos e id con formato"`.
- Línea 53: reemplazar por:
  ```js
      await assertSucceeds(setDoc(doc(db("vend"), "personas", "76543216"), ficha({ rut: "7.654.321-6", feriasIds: ["f1"], origenFeria: "f1", origenPuesto: "v1", origenExtra: false })));
  ```

### 3b-bis. Decisiones del arquitecto tras el bloqueo de la ronda 2 (2026-10-29)

**A. Arreglar el helper `leer()` de `app/tests/helpers/cierre.js` (autorizado).** `withSecurityRulesDisabled` devuelve `Promise<void>` y no reenvía lo que retorna el callback, así que `leer` siempre devolvía `undefined`. Reemplazar `leer` por exactamente esto (y no tocar nada más del helper):
```js
  const leer = async (ruta) => {
    let datos = null;
    await env.withSecurityRulesDisabled(async (contexto) => {
      const snapshot = await getDoc(doc(contexto.firestore(), ruta));
      datos = snapshot.exists() ? snapshot.data() : null;
    });
    return datos;
  };
```
Si `getDoc`/`doc` no están importados en el helper, importarlos de `firebase/firestore` como el resto de los tests.

**B. Los campos `origen*` persistidos y heredados por `merge` se ACEPTAN (opción c).** Razón: la propiedad de S1 se mantiene: toda escritura de un vendedor/admin sigue exigiendo que `origenFeria/origenPuesto` apunten a un puesto **vendido a ese RUT** en una feria que el usuario **opera**, y solo puede sumar `origenFeria` a `feriasIds`. Heredar el origen no da acceso nuevo: solo permite editar la ficha a quien opera la feria de una venta real a esa persona, **mientras esa venta siga vigente**. No se cambia la regla de 3d.

Cambio en `app/tests/reglas/personasFeria.rules.test.js`, test `"vendedor actualiza la ficha de su feria solo si la respalda una venta"` (~línea 91): reemplazar el `assertFails(setDoc(p("vend","111111111"), { telefono, actualizado }, { merge: true }))` que va justo después de la escritura respaldada por esta secuencia, que prueba la propiedad real:
1. `assertSucceeds(setDoc(p("vend","111111111"), { telefono: <otro valor>, actualizado: serverTimestamp() }, { merge: true }))` — sin mandar `origen*`, pasa porque la venta de origen sigue vendida (comentario de una línea: el origen guardado se hereda y la venta sigue vigente).
2. Con `env.withSecurityRulesDisabled`, anular el puesto de origen `ferias/f1/puestos/v2` (dejarlo `estado: "disponible", venta: null`).
3. `assertFails(setDoc(p("vend","111111111"), { telefono: <otro valor>, actualizado: serverTimestamp() }, { merge: true }))` — sin venta vigente que la respalde, se rechaza.
Usa los mismos nombres de helpers, datos y `serverTimestamp` que ya usa ese archivo. No cambiar ningún otro test.

Criterio de la Tarea 3: `strixCierreS1.rules.test.js` 12/12 y `npm run test:reglas` completo en verde.

### 3c. Comprobar que el test falla ANTES del cambio de reglas
```
npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/strixCierreS1.rules.test.js --no-file-parallelism"
```
Salida esperada: FAIL.
- Fallan al menos "el vendedor no pre-registra…", "el admin tampoco…" y "sin venta no hay oráculo…" (la creación pasa hoy).
- Los legítimos que llevan `origen*` también fallan, porque hoy `personaValida` rechaza esas claves.

### 3d. Cambios en `app/firestore.rules`

Reemplazar las líneas 211-244, desde el comentario `// Ficha interna por RUT…` hasta el cierre `}` de `match /personas/{rutId}`, por:
```
    // Ficha interna por RUT para autollenar el formulario de venta (solo funcionarios; nunca pública ni listable).
    // S1 (Strix, hardening 2026-10-27; cierre 2026-10-29, PROVISIONAL): `feriasIds` = ferias donde se vendió a la
    // persona. `devs` lee y escribe cualquier ficha y `admin` lee cualquiera; el `vendedor` lee solo las que
    // comparten feria con sus `feriasAsignadas`. `admin` y `vendedor` solo crean o amplían una ficha respaldada
    // por una venta real: `origenFeria`/`origenPuesto`/`origenExtra` nombran un puesto vendido (después de esta
    // escritura) de una feria que operan, cuyo `venta.rut` normalizado es el RUT de la ficha, y la única feria que
    // pueden sumar a `feriasIds` es esa. Sin venta, crear y actualizar fallan igual: no hay fichas pre-registradas
    // ni oráculo de existencia de RUT. Una ficha sin `feriasIds` (legacy) no es visible para el vendedor.
    function personaEnMisFerias() {
      return resource != null
        && resource.data.get('feriasIds', []) is list
        && resource.data.get('feriasIds', []).hasAny(usuario().get('feriasAsignadas', []));
    }
    function personaValida(rutId) {
      let d = request.resource.data;
      return rutId.matches('^[0-9]{7,8}[0-9K]$')
        && d.keys().hasOnly(['nombrePersona', 'rut', 'telefono', 'email', 'giro', 'tipoProcedencia',
             'direccion', 'comunaOrigen', 'edad', 'genero', 'actualizado', 'feriasIds',
             'origenFeria', 'origenPuesto', 'origenExtra'])
        && (!('feriasIds' in d) || (d.feriasIds is list && d.feriasIds.size() <= 20));
    }
    function ventaRespaldaFicha(rutId) {
      let d = request.resource.data;
      let coleccion = d.get('origenExtra', false) == true ? 'puestos_extra' : 'puestos';
      let puesto = /databases/$(database)/documents/ferias/$(d.origenFeria)/$(coleccion)/$(d.origenPuesto);
      return d.origenFeria is string && d.origenFeria.matches('^[A-Za-z0-9_-]{1,100}$')
        && d.origenPuesto is string && d.origenPuesto.matches('^[A-Za-z0-9_-]{1,100}$')
        && d.get('origenExtra', false) is bool
        && operaFeria(d.origenFeria)
        && existsAfter(puesto)
        && getAfter(puesto).data.get('estado', '') == 'vendido'
        && getAfter(puesto).data.venta.get('rut', '').replace('[^0-9kK]', '').upper() == rutId;
    }
    function feriasSoloConOrigen() {
      let d = request.resource.data;
      let antes = resource == null ? [] : resource.data.get('feriasIds', []);
      return d.get('feriasIds', null) is list
        && d.origenFeria in d.feriasIds
        && d.feriasIds.hasAll(antes)
        && d.feriasIds.hasOnly(antes.concat([d.origenFeria]));
    }
    match /personas/{rutId} {
      allow get: if esRol(['devs', 'admin']) || (esRol(['vendedor']) && personaEnMisFerias());
      allow list: if false;
      allow create, update: if personaValida(rutId)
        && (esRol(['devs'])
          || (esRol(['admin', 'vendedor']) && ventaRespaldaFicha(rutId) && feriasSoloConOrigen()));
      allow delete: if esRol(['devs']);
    }
```

Notas sobre la API de reglas (no inventar nada más):
- `string.replace(re, sub)` reemplaza **todas** las coincidencias, y `string.upper()` existe en el lenguaje de reglas.
- `existsAfter`/`getAfter` sobre el mismo documento más `usuarios` suman 2 o 3 accesos, lejos del límite de 10 por operación y 20 por batch.

**Verificación:**
- `strixCierreS1` (comando de 3c): `Tests  12 passed (12)`.
- `npm run test:reglas`: todos los archivos en passed, `0 failed`.

**Criterios de aceptación:**
- [ ] Ninguna regla de `personas` le da a `admin` acceso de escritura sin `ventaRespaldaFicha`.
- [ ] `get` sigue igual que antes.
- [ ] Commit: `fix(reglas): la ficha por RUT solo la crea o amplía una venta real de la feria (Strix S1 cierre, PROVISIONAL)`.

---

## Tarea 4 (PROVISIONAL): el panel escribe la ficha con su venta de origen

**Archivos a modificar:**
- `app/src/components/GestionPuestos.jsx`
- `app/tests/unit/gestionPuestosPersonasFeria.test.js`

### 4a. Test primero

En `app/tests/unit/gestionPuestosPersonasFeria.test.js`, reemplazar el `it` de las líneas 21-26 por:
```js
  it("guardarFichaPersona suma solo la feria de la venta, con su puesto de origen y con merge", () => {
    const c = cuerpo("guardarFichaPersona");
    expect(c).toContain("if (!rutId || !currentFeriaId || !puestoOrigen?.id) return;");
    expect(c).toContain("feriasIds: arrayUnion(currentFeriaId)");
    expect(c).toContain("origenFeria: currentFeriaId");
    expect(c).toContain("origenPuesto: puestoOrigen.id");
    expect(c).toContain("origenExtra: puestoOrigen.esExtra === true");
    expect(c).toContain("{ merge: true }");
  });
  it("handleSaveVenta pasa el primer puesto vendido como origen de la ficha", () => {
    expect(src).toContain("await guardarFichaPersona(ventaData, puestosAVender[0]);");
  });
```
Comprobar que falla: `npx vitest run tests/unit/gestionPuestosPersonasFeria.test.js` debe dar FAIL (2 tests).

### 4b. Implementación

En `GestionPuestos.jsx`, reemplazar las líneas 1353-1371 (`const guardarFichaPersona = … };`) por:
```js
  const guardarFichaPersona = async (ventaData, puestoOrigen) => {
    const rutId = normalizarRut(ventaData.rut);
    // S1 (cierre 2026-10-29, PROVISIONAL): las reglas solo aceptan la ficha si la respalda una venta real de
    // esta feria (`origen*` nombra el puesto vendido) y solo suman a `feriasIds` la feria de esa venta. Se
    // escribe después de la venta y fuera de su transacción: si la ficha se rechaza, la venta no se pierde.
    if (!rutId || !currentFeriaId || !puestoOrigen?.id) return;
    try {
      await setDoc(
        doc(db, "personas", rutId),
        {
          ...fichaDesdeVenta(ventaData),
          feriasIds: arrayUnion(currentFeriaId),
          origenFeria: currentFeriaId,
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
Línea 1528: `await guardarFichaPersona(ventaData, puestosAVender[0]);`

No tocar `CAMPOS_FICHA` en `app/src/lib/personas.js`: los campos `origen*` no son datos de la venta.

**Verificación:** `npm run test:unit` debe dar `0 failed`.

**Criterios de aceptación:**
- [ ] La ficha se escribe solo con feria y puesto de origen.
- [ ] Nada más cambia en `handleSaveVenta`.
- [ ] Commit: `fix(cliente): la ficha por RUT nombra el puesto vendido que la respalda (Strix S1 cierre, PROVISIONAL)`.

---

## Tarea 5: verificación final (sin cambios de código)

Desde `/home/cesar/Dev/muni/venta-puestos/app`, en este orden:
1. `npm run test:unit`: `0 failed`.
2. `npm run test:reglas`: usa `firebase.test.json`, puerto **8380**. **Nunca** apuntar al 8181 ni usar `firebase.json`. Salida esperada: `0 failed`, con `strixCierreS1` 12/12 y `strixCierreS2` 23/23.
3. `npm run build`: termina con código 0.

Si algún paso falla, reportar la salida literal y no "arreglar" tests ajenos a este plan.

**Criterios de aceptación:**
- [ ] Los tres comandos en verde.
- [ ] `git status` muestra solo los archivos listados en las Tareas 1-4.
- [ ] No hay push.

---

## Cambios al plan

7. **Ronda 3 (2026-10-29), decisiones del arquitecto en 3b-bis:** se autoriza tocar `app/tests/helpers/cierre.js` (solo `leer`) y reescribir un `assertFails` de `personasFeria.rules.test.js` para que pruebe "sin venta vigente se rechaza" en lugar de "sin mandar origen se rechaza". La regla de 3d no cambia. La base de la revisión sigue en `44748c5` (no se re-selló con `sellar` para que la revisión vea también las Tareas 1 y 2 ya commiteadas).

## Fuera de alcance

- **No tocar:**
  - `.github/workflows/`, el runner de deploy, CSP, S3, dependencias, `historial` y `user_sessions`.
  - El directorio sin versionar `.worktrees/`.
  - La rama `fixup/tarea2-autorizacion-20261027`: no integrarla ni tocarla. El diseño solo agrega `feriaId` opcional al ticket y una condición sobre `codigos_autorizacion` leída con `get`, así que se porta encima sin conflicto de modelo.
- **No publicar:** sin push, PR, merge ni deploy.
- **No cambiar la UX del Dashboard.** Los 8 subcampos de seguimiento de pago (`pagado`, `fechaPago`, `informeSocial`, `precioModificado`, `justificacion`, `ventaRetirada`, `justificacionRetiro`, `fechaRetiro`) siguen sin código, a propósito. Riesgo residual a reportar a César: `precioModificado` y `ventaRetirada` alteran el efecto económico de una venta sin ticket. Exigirles código es una decisión de producto.
- **No convertir el ticket en un ticket de un solo uso por operación.** Sigue valiendo 5 minutos dentro de su feria. Consecuencia en la UI: una sobrescritura que tarda más de 5 minutos entre el código y "Guardar" se rechaza con el snackbar de error existente.
- **Riesgos residuales que hay que reportar a César (no corregirlos):**
  1. Un vendedor que registra una venta real (auditada, que consume cupo y no se anula sin ticket) a un RUT queda viendo la ficha compartida, incluidos los datos que dejó otra feria. Cerrarlo exige fichas por feria o escritura con Admin SDK.
  2. `feriasIds` sigue con un tope de 20.
  3. Un admin con `puedeAutorizar` ya no puede usar su propio código: necesita otro autorizador o un `devs`. Es el efecto buscado del punto 5.
- **Pruebas de la auditoría.** Están en `/tmp/.../venta-audit/tests/` y no se incorporan tal cual porque no se pudieron leer. Los tests `strixCierreS1/S2` reproducen sus ataques. César debe volver a correr `s1.test.js`, `s2.test.js` y `s2estado.test.js` contra el HEAD final y confirmar que cada `it` de ataque queda denegado.

PLAN_LISTO
