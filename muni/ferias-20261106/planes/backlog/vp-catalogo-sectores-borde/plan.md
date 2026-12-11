# Plan: renombrar sectores en cascada a la matriz y la agenda, y tope único de 9999 puestos (P2-9)

Instrucciones al constructor (obligatorias):
- Worktree nuevo desde `origin/main` (a950f1e):
  `git -C /home/cesar/Dev/muni/venta-puestos fetch origin && git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-catalogo-sectores-borde-20261108 /home/cesar/Dev/muni/.worktrees/vp-catalogo-sectores-borde-20261108 origin/main`.
  Corre `npm ci` en `app/` y en `app/functions/`, y `sesion tomar . "vp-catalogo-sectores-borde"`.
- Verificaciones desde la raíz del worktree con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores-borde <N|final> [--rojo] '<cmd>'`.
- `app/src/lib/catalogoSectores.js` y `app/src/lib/configuracionFeria.js` son la **fuente**. Después de editarlos,
  corre `cd app/functions && npm run copiar-compartido` (regenera `functions/compartido/`). Nunca edites `compartido/`
  a mano.
- Emulador: misma nota del 8385 (`node ../scripts/ci/puertosLibres.mjs` desde `app/`; después
  `git checkout -- firebase.test.json`; no se commitea).
- Tests aceptados que este plan te autoriza a cambiar, **solo** en las líneas indicadas:
  - `app/tests/unit/catalogoSectores.test.js:203-208` y `:212-213`.
  - `app/functions/tests/integracion/adminGuardarSectores.test.js:121-126`.
- Un commit por tarea, convencional y en español, sin atribución a IA. No toques `firestore.rules` ni `.github/**`.

## Diagnóstico
Rutas relativas a `app/` en `origin/main`.
1. `src/lib/catalogoSectores.js:254-275` (`evaluarImpacto`): renombrar un sector lo trata igual que quitarlo. Bloquea
   con `sector_en_matriz` (`:261-267`) y `sector_en_agenda` (`:268-273`).
   - Es lo que impidió renombrar «Tranque (G)» (`ops/matriz-final/aplicado-20261108.md:12-17`): se hizo con
     «agregar + quitar» en 2 versiones.
   - `sector_con_registros` (`:255-260`) **sí** debe seguir bloqueando, porque el id del puesto lleva el slug del
     nombre (`firestore.rules:366-370`, `idDeGrilla`).
2. Con el renombre, el resto de las advertencias usa la matriz **sin renombrar**:
   - `especial_sin_precio` y `ubicacion_fuera_de_catalogo` (`:327-351`) buscan `regla.sector === nuevo.nombre`.
   - La comprobación de rango de la agenda (`:289-298`) usa el nombre viejo, y para un sector renombrado no corre
     nunca (por el `continue` de `:274`).
3. `functions/src/sectores/guardarSectores.js:51-92`: la transacción solo escribe `sectores` y `sectoresVersion`. No
   toca `precios`, `preciosRubros`, `agendaPagos` ni `tarifaVersion`.
4. Versionado de tarifas:
   - El registro inmutable es `ferias/{id}/tarifas/{n}` con `{ version, antes, despues, por, en }`
     (`firestore.rules:1117-1125`) y `tarifaVersion = n` en la feria.
   - Ya hay un precedente con Admin SDK: `functions/src/plantillas/crearFeriaDesdePlantilla.js:86-95`.
   - El helper es `compartido/tarifas.js` (`cambioDeTarifa`, `tarifaDe`), dentro del cierre de `copiarCompartido.mjs:12`.
5. `functions/src/sectores/nucleo.js:121-140`: `documentoHistorialSectores` no registra cascada. Su test usa `toEqual`
   (`functions/tests/unit/sectores.test.js:117-124`), así que el campo nuevo tiene que ser **opcional**.
6. Topes distintos:
   - `src/lib/configuracionFeria.js:10` `numeroPuesto: 100000`, que usan `:64` (totalPuestos), `:70-71` (layout) y
     `:157-158` (rangos de la matriz). La agenda acepta 6 dígitos (`:113`, `^.{1,120}:[1-9]\d{0,5}$`).
   - En cambio, `idDeGrilla` solo admite `_[1-9][0-9]{0,3}$` (`firestore.rules:367`) y el catálogo topa en 9999
     (`src/lib/catalogoSectores.js:12`).
   - Consecuencia: por el formulario de feria (`GestionFerias.jsx:912`) se puede guardar un sector de 10000 o más
     puestos cuyos puestos sobre 9999 nunca se pueden vender.
7. El panel no necesita cambios:
   - `CatalogoSectores.jsx:133-142` ya muestra advertencias (`requiere_confirmacion`) y bloqueos.
   - `GestionFerias.jsx:2584-2589` recarga la feria después de guardar.
   - El espejo público no lleva sectores ni precios (`src/lib/inscritos.js:174-181`).

**Comportamiento seguro elegido:**
- Renombrar un sector **sin registros** reescribe `precios[].sector`, `preciosRubros[].sector` y los puestos `«A:n»`
  de `agendaPagos`, en la **misma transacción** de `adminGuardarSectores`. Si cambia la tarifa, crea una versión nueva.
- Exige confirmar una advertencia `renombre_en_cascada`.
- Quitar sigue bloqueado y renombrar con registros también.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es una función pura más en el módulo compartido y unas escrituras extra en la transacción existente; no hay tres variantes ni acoplamiento probado.

## Tarea 1 — Núcleo puro: `renombrarEnMatrizYAgenda` y `evaluarImpacto` sobre la matriz renombrada
Archivos:
- `app/src/lib/catalogoSectores.js`, y después `cd app/functions && npm run copiar-compartido`.
- Test nuevo: `app/tests/unit/catalogoSectoresCascada.test.js`.
- Cambios autorizados en `app/tests/unit/catalogoSectores.test.js`.

Contrato de `renombrarEnMatrizYAgenda`:
```js
/**
 * Lleva los renombres del catálogo a la matriz y a la agenda de pagos. Pura; no muta `feria`.
 * @param {object} feria  documento guardado
 * @param {{ de: string, a: string }[]} renombrados  los de `compararCatalogo`
 * @returns {{
 *   cambios: { precios?: object[], preciosRubros?: object[], agendaPagos?: object[] },
 *   reglas: number, puestosAgenda: number,
 *   porSector: { de: string, a: string, reglas: number, puestosAgenda: number }[],
 * }}
 */
export function renombrarEnMatrizYAgenda(feria, renombrados) { ... }
```
- La tabla `de→a` se aplica en **una sola pasada**, así que un intercambio A↔B sale bien.
- Regla de precios (`precios` y `preciosRubros`; solo si el campo es lista): si es objeto y `mapa.has(regla.sector)`,
  queda `{ ...regla, sector: a }`. El orden y los demás campos no cambian.
- Puesto de agenda (`bloque.puestos`, solo si es lista):
  - Si es texto, se corta en `lastIndexOf(":")`; si el prefijo está en el mapa, queda `a + resto`.
  - Si es objeto `{ sector }`, queda `{ ...p, sector: a }`.
  - Los demás campos del bloque se conservan.
- `cambios` solo trae las claves que cambiaron: `precios: null` u otros valores heredados quedan sin tocar.
- `porSector` va en el orden de `renombrados`, con sus conteos (incluso si son 0).

Cambios en `evaluarImpacto`. El valor que devuelve sigue siendo `{ bloqueos, advertencias }`:
- Al comienzo: `const cascada = renombrarEnMatrizYAgenda(feria, comparacion.renombrados); const f = { ...feria, ...cascada.cambios };`.
  Desde ahí, `precios`, `reglas` y `agenda` salen de `f`.
- Bucle de anteriores:
  - Si `!nuevo || nuevo.nombre !== A`: `sector_con_registros` igual que hoy.
  - Solo si `!nuevo` (quitado): `sector_en_matriz` y `sector_en_agenda` con el texto nuevo
    «`«A» está en N regla(s) de la matriz de precios: cámbialas antes de quitar el sector.`» y
    «`La agenda de pagos usa puestos de «A»: cámbiala antes de quitar el sector.`», y `continue`.
  - En los demás casos sigue con las comprobaciones de total. El rango de la agenda usa `B = nuevo.nombre` como prefijo
    y en el mensaje («`La agenda de pagos usa el puesto B:n, que dejaría de existir con T puestos.`»). Cuando no hay
    renombre, B == A y el texto no cambia.
- Antes de las demás advertencias, por cada entrada de `cascada.porSector` con `reglas + puestosAgenda > 0`:
  `{ codigo: "renombre_en_cascada", mensaje: \`Renombrar «${de}» a «${a}» actualiza ${reglas} regla(s) de la matriz de precios y ${puestosAgenda} puesto(s) de la agenda de pagos.\` }`.

Cambios autorizados en `app/tests/unit/catalogoSectores.test.js`:
- `:203-208` se reemplaza por:
```js
  it("renombrar un sector de la matriz ya no se bloquea: pide confirmar la cascada", () => {
    expect(impacto([M(20), { ...T(5), nombre: "Tranque Norte" }])).toEqual({
      bloqueos: [],
      advertencias: [{ codigo: "renombre_en_cascada", mensaje: "Renombrar «Sector Tranque» a «Tranque Norte» actualiza 1 regla(s) de la matriz de precios y 0 puesto(s) de la agenda de pagos." }],
    });
  });
```
- En `:212-213`, solo los textos: `…cámbialas antes de quitar el sector.` y `…cámbiala antes de quitar el sector.`

Test nuevo (completo):
```js
// app/tests/unit/catalogoSectoresCascada.test.js — aceptación vp-catalogo-sectores-borde T1; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { compararCatalogo, evaluarImpacto, renombrarEnMatrizYAgenda } from "../../src/lib/catalogoSectores.js";
import { sectoresEfectivos } from "../../src/lib/grillaPuestos.js";

const S = (anterior, nombre, total, extra = {}) => ({ nombreAnterior: anterior, nombre, totalPuestos: total, color: "azul", etiqueta: "A", especiales: [], ...extra });
const FERIA = {
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Tranque (G)", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 20, precio: 5000 },
    { sector: "Tranque (G)", desde: 1, hasta: 3, precio: 3000 },
    { sector: "Tranque (G)", desde: 4, hasta: "final", precio: 3500 },
  ],
  preciosRubros: [{ sector: "Tranque (G)", rubro: "Bazar", precio: 4000 }],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 2, puestos: ["Tranque (G):2", "Sector Molino:3"] }],
};
const LIBRE = { maxRegistrado: 0, minExtra: null };
const OCUP = { "Sector Molino": LIBRE, "Tranque (G)": LIBRE };
const impacto = (nuevos, feria = FERIA, ocupacion = OCUP) => {
  const comparacion = compararCatalogo(sectoresEfectivos(feria.sectores), nuevos);
  return evaluarImpacto({ feria, nuevos, comparacion, ocupacion });
};
const MOLINO = S("Sector Molino", "Sector Molino", 20, { etiqueta: "M" });

describe("renombrarEnMatrizYAgenda", () => {
  it("renombra precios, preciosRubros y agenda, y cuenta por sector", () => {
    const r = renombrarEnMatrizYAgenda(FERIA, [{ de: "Tranque (G)", a: "Tranque" }]);
    expect(r.cambios.precios.map((x) => x.sector)).toEqual(["Sector Molino", "Tranque", "Tranque"]);
    expect(r.cambios.precios[2]).toEqual({ sector: "Tranque", desde: 4, hasta: "final", precio: 3500 });
    expect(r.cambios.preciosRubros).toEqual([{ sector: "Tranque", rubro: "Bazar", precio: 4000 }]);
    expect(r.cambios.agendaPagos).toEqual([{ id: "b1", fecha: "2026-12-08", cantidad: 2, puestos: ["Tranque:2", "Sector Molino:3"] }]);
    expect(r).toMatchObject({ reglas: 3, puestosAgenda: 1, porSector: [{ de: "Tranque (G)", a: "Tranque", reglas: 3, puestosAgenda: 1 }] });
    expect(FERIA.precios[1].sector).toBe("Tranque (G)"); // no muta
  });

  it("intercambio de nombres en una sola pasada", () => {
    const r = renombrarEnMatrizYAgenda(FERIA, [{ de: "Sector Molino", a: "Tranque (G)" }, { de: "Tranque (G)", a: "Sector Molino" }]);
    expect(r.cambios.precios.map((x) => x.sector)).toEqual(["Tranque (G)", "Sector Molino", "Sector Molino"]);
    expect(r.cambios.agendaPagos[0].puestos).toEqual(["Sector Molino:2", "Tranque (G):3"]);
    expect(r.porSector.map((p) => [p.reglas, p.puestosAgenda])).toEqual([[1, 1], [3, 1]]);
  });

  it("solo devuelve las claves que cambian; null y formas heredadas quedan intactas", () => {
    const legado = { precios: null, agendaPagos: [{ id: "b", puestos: ["sin-dos-puntos", 7, { sector: "Tranque (G)", numero: 1 }] }] };
    const r = renombrarEnMatrizYAgenda(legado, [{ de: "Tranque (G)", a: "Tranque" }]);
    expect(r.cambios).toEqual({ agendaPagos: [{ id: "b", puestos: ["sin-dos-puntos", 7, { sector: "Tranque", numero: 1 }] }] });
    expect(r.reglas).toBe(0);
    expect(renombrarEnMatrizYAgenda(FERIA, []).cambios).toEqual({});
  });
});

describe("evaluarImpacto con renombre en cascada", () => {
  it("renombrar un sector de la matriz y la agenda: sin bloqueos, una advertencia de cascada", () => {
    expect(impacto([MOLINO, S("Tranque (G)", "Tranque", 5, { etiqueta: "G" })])).toEqual({
      bloqueos: [],
      advertencias: [{ codigo: "renombre_en_cascada", mensaje: "Renombrar «Tranque (G)» a «Tranque» actualiza 3 regla(s) de la matriz de precios y 1 puesto(s) de la agenda de pagos." }],
    });
  });

  it("renombrar con registros sigue bloqueado (el id del puesto lleva el nombre)", () => {
    const r = impacto([MOLINO, S("Tranque (G)", "Tranque", 5, { etiqueta: "G" })], FERIA, { ...OCUP, "Tranque (G)": { maxRegistrado: 2, minExtra: null } });
    expect(r.bloqueos).toEqual([{ codigo: "sector_con_registros", mensaje: "«Tranque (G)» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar." }]);
  });

  it("renombrar y achicar bajo un puesto de la agenda: bloqueo con el nombre nuevo", () => {
    expect(impacto([MOLINO, S("Tranque (G)", "Tranque", 1, { etiqueta: "G" })]).bloqueos).toEqual([
      { codigo: "agenda_fuera_de_rango", mensaje: "La agenda de pagos usa el puesto Tranque:2, que dejaría de existir con 1 puestos." },
    ]);
  });

  it("quitar un sector en la matriz y la agenda sigue bloqueado", () => {
    expect(impacto([MOLINO]).bloqueos).toEqual([
      { codigo: "sector_en_matriz", mensaje: "«Tranque (G)» está en 3 regla(s) de la matriz de precios: cámbialas antes de quitar el sector." },
      { codigo: "sector_en_agenda", mensaje: "La agenda de pagos usa puestos de «Tranque (G)»: cámbiala antes de quitar el sector." },
    ]);
  });

  it("las advertencias de especiales se evalúan sobre la matriz ya renombrada", () => {
    const feria = {
      sectores: [{ nombre: "Tranque (G)", totalPuestos: 5, especiales: [{ nombre: "Ambulantes" }] }],
      precios: [{ sector: "Tranque (G)", desde: 1, hasta: "final", precio: 3000 }, { sector: "Tranque (G)", tipoPuesto: "Ambulantes", precio: 2000 }],
      agendaPagos: [],
    };
    const nuevos = [S("Tranque (G)", "Tranque", 5, { etiqueta: "G", especiales: [{ nombre: "Ambulantes" }] })];
    expect(impacto(nuevos, feria, { "Tranque (G)": LIBRE }).advertencias.map((a) => a.codigo)).toEqual(["renombre_en_cascada"]);
  });

  it("renombrar un sector sin referencias no pide confirmar nada", () => {
    const feria = { ...FERIA, precios: [FERIA.precios[0]], preciosRubros: [], agendaPagos: [] };
    expect(impacto([MOLINO, S("Tranque (G)", "Tranque", 5, { etiqueta: "G" })], feria).advertencias.map((a) => a.codigo)).not.toContain("renombre_en_cascada");
  });
});
```
Verificación:
- Rojo: `verificar.sh vp-catalogo-sectores-borde 1 --rojo 'cd app && npx vitest run tests/unit/catalogoSectoresCascada.test.js'`.
- Verde: `verificar.sh vp-catalogo-sectores-borde 1 'cd app/functions && npm run verificar-compartido && cd .. && npx vitest run tests/unit/catalogoSectoresCascada.test.js tests/unit/catalogoSectores.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/catalogoSectoresContrato.test.js'`.
  Salida esperada: «functions/compartido coincide con src/lib.» y todo en verde.

## Tarea 2 — `adminGuardarSectores`: cascada en la misma transacción, con versión nueva de tarifa
Archivos:
- `app/functions/src/sectores/guardarSectores.js` y `app/functions/src/sectores/nucleo.js`.
- Tests nuevos: `app/functions/tests/integracion/adminGuardarSectoresCascada.test.js` y
  `app/functions/tests/unit/sectoresCascada.test.js`.
- Cambio autorizado en `app/functions/tests/integracion/adminGuardarSectores.test.js:121-126`.

Contrato del handler (paso i, ya confirmado; las lecturas siguen antes que las escrituras y no se agrega ninguna):
```js
import { cambioDeTarifa } from "../../compartido/tarifas.js";
import { renombrarEnMatrizYAgenda } from "../../compartido/catalogoSectores.js";
// …dentro de la transacción, después de `const despues = persistirSectores(...)`:
const cascada = renombrarEnMatrizYAgenda(feria, comparacion.renombrados);
const hayCascada = cascada.reglas > 0 || cascada.puestosAgenda > 0;
const cambiosFeria = { sectores: despues, sectoresVersion: version, updatedAt: marca, ...cascada.cambios };
const tarifa = cambioDeTarifa(feria, { ...feria, ...cascada.cambios });
let tarifaVersion = null;
if (tarifa) {
  tarifaVersion = (Number.isInteger(feria.tarifaVersion) ? feria.tarifaVersion : 0) + 1;
  cambiosFeria.tarifaVersion = tarifaVersion;
  // create: si ese registro ya existiera, la transacción falla entera y no se pisa el historial inmutable.
  tx.create(db.doc(`ferias/${feriaId}/tarifas/${tarifaVersion}`), { version: tarifaVersion, antes: tarifa.antes, despues: tarifa.despues, por: uid, en: marca });
}
tx.update(feriaRef, cambiosFeria);
// historial: documentoHistorialSectores({ …, cascada: hayCascada ? { reglas, puestosAgenda, tarifaVersion } : undefined })
// respuesta: { estado: "guardado", version, advertencias, ...(hayCascada ? { cascada: { reglas: cascada.reglas, puestosAgenda: cascada.puestosAgenda, tarifaVersion } } : {}) }
```
En `nucleo.js`, `documentoHistorialSectores` recibe `cascada` opcional. Cuando viene, agrega
`detalles.cascada = { reglas, puestosAgenda, tarifaVersion }`. Sin él, la salida es idéntica a la de hoy.

Cambio autorizado en `adminGuardarSectores.test.js:121-126`:
```js
  it("renombrar un sector con extra y en la matriz: lo bloquea el extra (la matriz iría en cascada)", async () => {
    const e = await fallo(llamar("dev", sol([M(20), T(5, { nombre: "Tranque Norte" })])));
    expect(e.details.bloqueos).toEqual([
      "«Sector Tranque» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar.",
    ]);
  });
```
Test unitario nuevo:
```js
// app/functions/tests/unit/sectoresCascada.test.js — aceptación vp-catalogo-sectores-borde T2; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { documentoHistorialSectores } from "../../src/sectores/nucleo.js";

const base = {
  perfil: { nombre: "Ana Admin" }, uid: "u1", email: "ana@prueba.invalid", feriaId: "f1", feria: { nombre: "Feria X" }, version: 2,
  comparacion: { agregados: [], quitados: [], renombrados: [{ de: "Tranque (G)", a: "Tranque" }], cambiosTotal: [] }, marca: "M",
};

describe("documentoHistorialSectores con cascada", () => {
  it("con cascada, la registra en el detalle", () => {
    expect(documentoHistorialSectores({ ...base, cascada: { reglas: 3, puestosAgenda: 1, tarifaVersion: 3 } }).detalles)
      .toMatchObject({ renombrados: ["Tranque (G) → Tranque"], cascada: { reglas: 3, puestosAgenda: 1, tarifaVersion: 3 } });
  });
  it("sin cascada, el detalle no lleva la clave", () => {
    expect(documentoHistorialSectores(base).detalles).not.toHaveProperty("cascada");
  });
});
```
Test de integración nuevo (completo):
```js
// app/functions/tests/integracion/adminGuardarSectoresCascada.test.js — aceptación vp-catalogo-sectores-borde T2; no modificar sin el arquitecto.
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, sembrar, limpiarFirestore, leer, peticion } from "./entorno.js";
import { crearAdminGuardarSectores } from "../../src/sectores/guardarSectores.js";

const F = "fcasc";
const FERIA = {
  nombre: "Feria cascada", activa: true, tarifaVersion: 2,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Tranque (G)", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 20, precio: 5000 },
    { sector: "Tranque (G)", desde: 1, hasta: 3, precio: 3000 },
    { sector: "Tranque (G)", desde: 4, hasta: "final", precio: 3500 },
  ],
  preciosRubros: [{ sector: "Tranque (G)", rubro: "Bazar", precio: 4000 }],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 2, puestos: ["Tranque (G):2", "Sector Molino:3"] }],
};
const TARIFA_2 = { version: 2, antes: { precios: [], preciosRubros: [] }, despues: { precios: FERIA.precios, preciosRubros: FERIA.preciosRubros }, por: "seed", en: "seed" };
const M = (extra = {}) => ({ nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: 20, color: "azul", etiqueta: "M", especiales: [], ...extra });
const G = (extra = {}) => ({ nombreAnterior: "Tranque (G)", nombre: "Tranque", totalPuestos: 5, color: "verde", etiqueta: "G", especiales: [], ...extra });
const MSG_G = "Renombrar «Tranque (G)» a «Tranque» actualiza 3 regla(s) de la matriz de precios y 1 puesto(s) de la agenda de pagos.";
let n = 0;
const clave = () => `clave-cascada-${String(++n).padStart(8, "0")}`;
const sol = (sectores, extra = {}) => ({ feriaId: F, idempotencyKey: clave(), versionEsperada: 0, confirmarAdvertencias: false, sectores, ...extra });
const manejador = () => crearAdminGuardarSectores({
  db, FieldValue, HttpsError, log: { info() {}, warn() {}, error() {} }, opciones: () => ({ exigirMfa: true, exigirAppCheck: true }),
});
const llamar = (uid, data) => manejador()(peticion({ uid, data }));
const fallo = async (p) => { try { await p; return null; } catch (e) { return { code: e.code, codigo: e.details?.codigo, details: e.details }; } };
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());

beforeEach(async () => {
  await limpiarFirestore();
  await sembrar({
    [`ferias/${F}`]: FERIA,
    [`ferias/${F}/tarifas/2`]: TARIFA_2,
    "ferias/fag": { ...FERIA, precios: [FERIA.precios[0]], preciosRubros: [], agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Tranque (G):1"] }] },
    "ferias/flegado": { ...FERIA, tarifaVersion: undefined },
    "usuarios/dev": { uid: "dev", rol: "devs", activo: true, nombre: "Dev", email: "dev@prueba.invalid" },
  });
});

describe("adminGuardarSectores: renombre en cascada", () => {
  it("sin confirmar: pide confirmación y no escribe nada", async () => {
    expect(await llamar("dev", sol([M(), G()]))).toEqual({ estado: "requiere_confirmacion", version: 0, advertencias: [MSG_G], idempotentReplay: false });
    const feria = await leer(`ferias/${F}`);
    expect(feria.precios).toEqual(FERIA.precios);
    expect(feria.sectoresVersion).toBeUndefined();
    expect(await leer(`ferias/${F}/tarifas/3`)).toBeNull();
    expect(await historial()).toHaveLength(0);
  });

  it("confirmado: sectores, matriz, agenda y versión de tarifa nueva en una sola escritura", async () => {
    const r = await llamar("dev", sol([M(), G()], { confirmarAdvertencias: true }));
    expect(r).toEqual({ estado: "guardado", version: 1, advertencias: [MSG_G], cascada: { reglas: 3, puestosAgenda: 1, tarifaVersion: 3 }, idempotentReplay: false });
    const feria = await leer(`ferias/${F}`);
    const precios = [FERIA.precios[0], { ...FERIA.precios[1], sector: "Tranque" }, { ...FERIA.precios[2], sector: "Tranque" }];
    const preciosRubros = [{ ...FERIA.preciosRubros[0], sector: "Tranque" }];
    expect(feria.sectores.map((s) => s.nombre)).toEqual(["Sector Molino", "Tranque"]);
    expect(feria.precios).toEqual(precios);
    expect(feria.preciosRubros).toEqual(preciosRubros);
    expect(feria.agendaPagos).toEqual([{ ...FERIA.agendaPagos[0], puestos: ["Tranque:2", "Sector Molino:3"] }]);
    expect(feria.tarifaVersion).toBe(3);
    expect(feria.sectoresVersion).toBe(1);
    const t3 = await leer(`ferias/${F}/tarifas/3`);
    expect(t3).toMatchObject({ version: 3, antes: { precios: FERIA.precios, preciosRubros: FERIA.preciosRubros }, despues: { precios, preciosRubros }, por: "dev" });
    expect(t3.en).toBeTruthy();
    expect(await leer(`ferias/${F}/tarifas/2`)).toEqual(TARIFA_2);
    const h = await historial();
    expect(h).toHaveLength(1);
    expect(h[0].detalles).toMatchObject({ renombrados: ["Tranque (G) → Tranque"], cascada: { reglas: 3, puestosAgenda: 1, tarifaVersion: 3 } });
  });

  it("solo la agenda: renombra sin versión de tarifa nueva", async () => {
    const r = await llamar("dev", sol([M(), G()], { feriaId: "fag", confirmarAdvertencias: true }));
    expect(r.cascada).toEqual({ reglas: 0, puestosAgenda: 1, tarifaVersion: null });
    const feria = await leer("ferias/fag");
    expect(feria.tarifaVersion).toBe(2);
    expect(feria.precios).toEqual([FERIA.precios[0]]);
    expect(feria.agendaPagos[0].puestos).toEqual(["Tranque:1"]);
    expect(await leer("ferias/fag/tarifas/3")).toBeNull();
  });

  it("feria sin tarifaVersion: la cascada registra la versión 1", async () => {
    const r = await llamar("dev", sol([M(), G()], { feriaId: "flegado", confirmarAdvertencias: true }));
    expect(r.cascada.tarifaVersion).toBe(1);
    expect((await leer("ferias/flegado")).tarifaVersion).toBe(1);
    expect((await leer("ferias/flegado/tarifas/1")).version).toBe(1);
  });

  it("intercambiar dos nombres deja cada regla y puesto con el nombre que corresponde", async () => {
    const swap = [M({ nombre: "Tranque (G)" }), G({ nombre: "Sector Molino" })];
    const r = await llamar("dev", sol(swap, { confirmarAdvertencias: true }));
    expect(r.advertencias).toEqual([
      "Renombrar «Sector Molino» a «Tranque (G)» actualiza 1 regla(s) de la matriz de precios y 1 puesto(s) de la agenda de pagos.",
      "Renombrar «Tranque (G)» a «Sector Molino» actualiza 3 regla(s) de la matriz de precios y 1 puesto(s) de la agenda de pagos.",
    ]);
    const feria = await leer(`ferias/${F}`);
    expect(feria.precios.map((p) => p.sector)).toEqual(["Tranque (G)", "Sector Molino", "Sector Molino"]);
    expect(feria.agendaPagos[0].puestos).toEqual(["Sector Molino:2", "Tranque (G):3"]);
  });

  it("con un puesto vendido del sector, el renombre sigue bloqueado y no toca la matriz", async () => {
    await sembrar({ [`ferias/${F}/puestos/tranque-g_2`]: { numero: 2, sector: "Tranque (G)", estado: "vendido" } });
    const e = await fallo(llamar("dev", sol([M(), G()], { confirmarAdvertencias: true })));
    expect(e).toMatchObject({ code: "failed-precondition", codigo: "catalogo_bloqueado" });
    expect(e.details.bloqueos).toEqual(["«Tranque (G)» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar."]);
    expect((await leer(`ferias/${F}`)).precios).toEqual(FERIA.precios);
    expect(await leer(`ferias/${F}/tarifas/3`)).toBeNull();
  });

  it("quitar un sector de la matriz sigue bloqueado", async () => {
    const e = await fallo(llamar("dev", sol([M()], { confirmarAdvertencias: true })));
    expect(e.details.bloqueos).toEqual([
      "«Tranque (G)» está en 3 regla(s) de la matriz de precios: cámbialas antes de quitar el sector.",
      "La agenda de pagos usa puestos de «Tranque (G)»: cámbiala antes de quitar el sector.",
    ]);
  });

  it("idempotencia: repetir la confirmación no crea otra versión de tarifa", async () => {
    const data = sol([M(), G()], { confirmarAdvertencias: true });
    const r1 = await llamar("dev", data);
    expect(await llamar("dev", data)).toEqual({ ...r1, idempotentReplay: true });
    expect((await leer(`ferias/${F}`)).tarifaVersion).toBe(3);
    expect(await leer(`ferias/${F}/tarifas/4`)).toBeNull();
    expect(await historial()).toHaveLength(1);
  });
});
```
Verificación:
- Rojo: `verificar.sh vp-catalogo-sectores-borde 2 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "cd functions && npx vitest run tests/integracion/adminGuardarSectoresCascada.test.js --no-file-parallelism"'`.
- Verde: `verificar.sh vp-catalogo-sectores-borde 2 'cd app/functions && npx vitest run tests/unit/sectoresCascada.test.js tests/unit/sectores.test.js && cd .. && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "cd functions && npx vitest run tests/integracion/adminGuardarSectores --no-file-parallelism"'`.
  El filtro corre `adminGuardarSectores.test.js` y `adminGuardarSectoresCascada.test.js`; los dos deben quedar en verde.

## Tarea 3 — Un solo tope: 9999 puestos (el de `idDeGrilla`)
Archivo: `app/src/lib/configuracionFeria.js`, y después `npm run copiar-compartido`.
- `:10` → `numeroPuesto: 9999,` (cubre también layout y rangos de la matriz).
- `:65` → mensaje `sectores[${index}].totalPuestos debe ser un entero entre 0 y 9999.`
- `:113` → la expresión del puesto de agenda pasa a `/^.{1,120}:[1-9]\d{0,3}$/`.
- Agrega un comentario en `:10`: «= `idDeGrilla` de firestore.rules (`_[1-9][0-9]{0,3}`) y `LIMITES_SECTORES.totalPuestos`».

Test nuevo (completo):
```js
// app/tests/unit/limitePuestosGrilla.test.js — aceptación vp-catalogo-sectores-borde T3; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { LIMITES_CONFIGURACION_FERIA, validarConfiguracionFeria } from "../../src/lib/configuracionFeria.js";
import { LIMITES_SECTORES } from "../../src/lib/catalogoSectores.js";

const reglas = readFileSync(new URL("../../firestore.rules", import.meta.url), "utf8");
const feria = (extra = {}) => ({ sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }], ...extra });

describe("tope de puestos alineado con el id de la grilla", () => {
  it("un solo tope, 9999, igual al de las reglas", () => {
    expect(reglas).toContain("_[1-9][0-9]{0,3}$");
    expect(LIMITES_SECTORES.totalPuestos).toBe(9999);
    expect(LIMITES_CONFIGURACION_FERIA.numeroPuesto).toBe(LIMITES_SECTORES.totalPuestos);
  });
  it("un sector de más de 9999 puestos no valida", () => {
    expect(validarConfiguracionFeria(feria({ sectores: [{ nombre: "Sector Molino", totalPuestos: 9999 }] })).valido).toBe(true);
    expect(validarConfiguracionFeria(feria({ sectores: [{ nombre: "Sector Molino", totalPuestos: 10000 }] })).errores)
      .toContain("sectores[0].totalPuestos debe ser un entero entre 0 y 9999.");
  });
  it("la matriz no admite rangos sobre 9999", () => {
    const base = { sector: "Sector Molino", precio: 5000 };
    expect(validarConfiguracionFeria(feria({ precios: [{ ...base, desde: 1, hasta: 9999 }] })).valido).toBe(true);
    expect(validarConfiguracionFeria(feria({ precios: [{ ...base, desde: 1, hasta: 10000 }] })).errores).toContain("precios[0] tiene un rango inválido.");
    expect(validarConfiguracionFeria(feria({ precios: [{ ...base, desde: 10000, hasta: "final" }] })).errores).toContain("precios[0] tiene un rango inválido.");
  });
  it("la agenda no admite puestos sobre 9999", () => {
    const con = (p) => feria({ agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: [p] }] });
    expect(validarConfiguracionFeria(con("Sector Molino:9999")).valido).toBe(true);
    expect(validarConfiguracionFeria(con("Sector Molino:10000")).errores).toContain("agendaPagos[0] contiene un puesto inválido.");
  });
});
```
Si un caso «válido» falla por **otra** validación, detente y reporta. No ajustes el test.

Verificación:
- Rojo: `verificar.sh vp-catalogo-sectores-borde 3 --rojo 'cd app && npx vitest run tests/unit/limitePuestosGrilla.test.js'`.
- Verde: `verificar.sh vp-catalogo-sectores-borde 3 'cd app/functions && npm run verificar-compartido && cd .. && npx vitest run tests/unit/limitePuestosGrilla.test.js tests/unit/matrizOficialNov2026.test.js tests/unit/plantillaFeria.test.js'`.

## Tarea final
- `verificar.sh vp-catalogo-sectores-borde final 'cd app/functions && npm run verificar-compartido && npm run test:unit && cd .. && npm run test:unit'`
- `verificar.sh vp-catalogo-sectores-borde final 'cd app && npm run test:funciones'` (misma nota del 8385).
- `verificar.sh vp-catalogo-sectores-borde final 'cd app && npm run build'`

## Fuera de alcance
- Renombrar un sector **con** ventas, anulaciones o extras: eso exige migrar ids de puestos, cupos y reservas.
- Ubicaciones especiales vendibles (la otra parte de P2-9 en el backlog), que es otra decisión de producto.
- El formulario heredado de `GestionFerias` abierto con datos viejos (su `agendaPagos` no tiene guarda de versión).
  Las reglas ya rechazan su tarifa vieja porque `tarifaVersion` subió.
- Ver si producción tiene ferias con más de 9999 puestos. Antes de desplegar, conviene un conteo de solo lectura:
  `sectores[].totalPuestos > 9999`.
- `inscripciones_publicas.agendaPagos` (lo escribe el seed, no el panel) y el texto de la UI.

PLAN_LISTO
