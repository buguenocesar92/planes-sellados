# P2-4 — «Restaurar esta versión» de la tarifa de una feria

## Diagnóstico
- Manual v3 §4.1 (`/home/cesar/Dev/reports/muni/ferias-20261106/manual/v3/manual-v3.md:237`): «Para volver atrás se guardan los valores anteriores». No hay botón para volver a una versión.
- `app/src/components/MatrizPrecios.jsx:222` promete que «la anterior queda en el historial para volver a ella», pero ninguna pantalla lista `ferias/{id}/tarifas`. `git grep` sobre `tarifas` en `app/src` solo encuentra escrituras (`app/src/hooks/useFirestore.js:1181,1205`). El «historial» de la Figura 10 del manual es la bitácora: `app/src/components/Historial.jsx:82` (`tarifa_modificada`).
- La única forma que tiene el cliente de cambiar la tarifa es `actualizarFeriaConTarifa` (`app/src/hooks/useFirestore.js:1166-1190`). Dentro de una transacción calcula `version = tarifaVersion + 1`, actualiza la feria y crea `tarifas/{version}` con `{version, antes, despues, por, en}`.
- Reglas: para actualizar una feria cuya tarifa cambia hay que pasar `tarifaRegistrada` (`app/firestore.rules:1066-1073,1094-1097`): versión +1 y un registro cuyo `antes`/`despues` calce con el cambio. `tarifas/{id}`: leen `devs`, `admin` y `alcalde`; crean `devs` y `admin` con las 5 claves; `update` y `delete` están en `false` (`app/firestore.rules:1116-1126`). Una restauración que escribe en la feria el `despues` de la versión N como versión nueva **ya cumple estas reglas**, así que no se tocan. La historia no se reescribe: no hay `update` sobre `tarifas`.
- Bitácora: el guardado registra `tarifa_modificada` con `{feriaId, feriaNombre, tarifaVersion, ...detalleAutorizacion(autorizadorPendiente)}` (`app/src/components/GestionFerias.jsx:964-977`). `detalleHistorialValido` (`app/firestore.rules:1633-1640`) no permite claves nuevas, así que la versión restaurada se anota en la descripción.
- Permiso: `abrirModal` exige `editar_feria`, y el admin además pasa un código de autorización (`GestionFerias.jsx:777-782`, `autorizadorPendiente`). Los guardas son `sinPermiso`/`puede` (`GestionFerias.jsx:647-657`). La matriz se dibuja en `GestionFerias.jsx:2529-2544`.
- Confirmación accesible: ya existe `app/src/components/ConfirmModal.jsx` (alertdialog con `aria-modal`, foco inicial en Cancelar y Esc para cancelar).
- 14 pruebas unitarias reemplazan `useFirestore.js` con una fábrica cerrada (por ejemplo `app/tests/unit/gestionFeriasDialogo.test.js:33-37`). Si las versiones se leyeran al abrir el modal, todas fallarían por la exportación que falta. Por eso **se leen solo al pedirlas**, lo que además ahorra lecturas de Firestore.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: son dos funciones de datos y un componente presentacional que reutilizan la transacción y el registro que ya existen. No hay 3 variantes ni un acoplamiento demostrado que justifiquen Command o Memento.

## Tarea 1 — `listarVersionesTarifa` y `restaurarVersionTarifa` en `app/src/hooks/useFirestore.js`
Archivos: `app/src/hooks/useFirestore.js` (sección «Ferias con registro de tarifa», después de la línea 1190) y `app/tests/reglas/restaurarTarifa.rules.test.js` (nuevo).

Contratos exactos:
```js
/** Versiones registradas de la tarifa, de la más nueva a la más vieja. */
export async function listarVersionesTarifa(feriaId)
// -> Array<{ version: number, despues: { precios: any[], preciosRubros: any[] }, en: Date | null }>
// query(collection(db, "ferias", feriaId, "tarifas"), orderBy("version", "desc")); despues = tarifaDe(d.despues); en = d.en?.toDate?.() ?? null

/** Copia el `despues` de la versión `version` como versión NUEVA. No toca las versiones anteriores. */
export async function restaurarVersionTarifa(feriaId, version)
// -> { version: number | null, restaurada: number }  (version null = ya era la vigente; no escribe)
// Error("La versión N de la tarifa no existe") si no está el registro.
```
Implementación:
- `runTransaction`: `tx.get(feria)` y `tx.get(tarifas/String(version))`; `objetivo = tarifaDe(registro.despues)`; `cambio = cambioDeTarifa(actual, { ...actual, ...objetivo })`.
- Si `cambio === null`, devuelve `{ version: null, restaurada: version }`.
- Si cambia: `tx.update(feriaRef, { precios: objetivo.precios, preciosRubros: objetivo.preciosRubros, tarifaVersion: nueva, updatedAt: Timestamp.now() })` y `tx.set(tarifas/String(nueva), { version: nueva, antes: cambio.antes, despues: cambio.despues, por: uidActual(), en: serverTimestamp() })`.
- Opcional: extraer a una función privada el `tx.set` del registro, que hoy se repite en `actualizarFeriaConTarifa`, sin cambiar lo que esta hace.

Test (escrito primero, completo):
```js
// app/tests/reglas/restaurarTarifa.rules.test.js — aceptación P2-4 (plan vp-restaurar-tarifa); no modificar sin el arquitecto.
import { describe, it, expect, beforeAll, afterAll, beforeEach, vi } from "vitest";
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { initializeTestEnvironment, assertFails } from "@firebase/rules-unit-testing";
import { collection, deleteDoc, doc, getDoc, getDocs, setDoc, writeBatch, serverTimestamp, Timestamp } from "firebase/firestore";

const aqui = dirname(fileURLToPath(import.meta.url));
const FERIA = "frestaurar";
const V1 = [{ sector: "Sector Molino", desde: 1, hasta: 100, paridad: "todos", precio: 10000 }];
const RUBROS_V1 = [{ sector: "Sector Molino", rubro: "Bazar", precios: { Local: 3000 } }];
const V2 = [{ sector: "Sector Molino", desde: 1, hasta: 100, paridad: "todos", precio: 12000 }];
const VACIA = { precios: [], preciosRubros: [] };

const direccionEmulador = process.env.FIRESTORE_EMULATOR_HOST;
if (!direccionEmulador) throw new Error("Falta FIRESTORE_EMULATOR_HOST: correr con `npm run test:reglas`.");
const [hostEmulador, puertoEmulador] = direccionEmulador.split(":");

const puente = vi.hoisted(() => ({ db: null }));
vi.mock("../../src/lib/firebase.js", () => ({
  db: puente.db,
  auth: { currentUser: { uid: "admin1", email: "admin1@t.local" } },
}));

let env;
let db;
let listarVersionesTarifa;
let restaurarVersionTarifa;
const USUARIOS = {
  admin1: { rol: "admin", feriasAsignadas: [] },
  vend1: { rol: "vendedor", feriasAsignadas: [FERIA] },
  alc1: { rol: "alcalde", feriasAsignadas: [] },
};
const sinReglas = (fn) => env.withSecurityRulesDisabled((ctx) => fn(ctx.firestore()));
const dbDe = (uid) => env.authenticatedContext(uid, { email: `${uid}@t.local` }).firestore();
const versiones = async () => (await getDocs(collection(db, `ferias/${FERIA}/tarifas`))).size;

beforeAll(async () => {
  env = await initializeTestEnvironment({
    projectId: "demo-venta-puestos-restaurar",
    firestore: { rules: readFileSync(resolve(aqui, "../../firestore.rules"), "utf8"), host: hostEmulador, port: Number(puertoEmulador) },
  });
  db = dbDe("admin1");
  puente.db = db;
  ({ listarVersionesTarifa, restaurarVersionTarifa } = await import("../../src/hooks/useFirestore.js"));
});
afterAll(async () => { await env?.cleanup(); });

beforeEach(async () => {
  await sinReglas(async (s) => {
    for (const d of (await getDocs(collection(s, `ferias/${FERIA}/tarifas`))).docs) await deleteDoc(d.ref);
    for (const [uid, datos] of Object.entries(USUARIOS)) {
      await setDoc(doc(s, "usuarios", uid), { uid, email: `${uid}@t.local`, nombre: uid, activo: true, ...datos });
    }
    await setDoc(doc(s, "ferias", FERIA), { nombre: "Feria restaurar", precios: V2, preciosRubros: [], tarifaVersion: 2, activa: true });
    await setDoc(doc(s, "ferias", FERIA, "tarifas", "1"), {
      version: 1, antes: VACIA, despues: { precios: V1, preciosRubros: RUBROS_V1 }, por: "admin1", en: Timestamp.fromDate(new Date("2026-11-06T15:00:00Z")),
    });
    await setDoc(doc(s, "ferias", FERIA, "tarifas", "2"), {
      version: 2, antes: { precios: V1, preciosRubros: RUBROS_V1 }, despues: { precios: V2, preciosRubros: [] }, por: "admin1", en: Timestamp.fromDate(new Date("2026-11-07T15:00:00Z")),
    });
  });
});

describe("P2-4: restaurar una versión de la tarifa", () => {
  it("restaurar la versión 1 crea la versión 3 con su contenido y no reescribe la historia", async () => {
    const antes1 = (await getDoc(doc(db, "ferias", FERIA, "tarifas", "1"))).data();
    const antes2 = (await getDoc(doc(db, "ferias", FERIA, "tarifas", "2"))).data();
    expect(await restaurarVersionTarifa(FERIA, 1)).toEqual({ version: 3, restaurada: 1 });
    const feria = (await getDoc(doc(db, "ferias", FERIA))).data();
    expect(feria.precios).toEqual(V1);
    expect(feria.preciosRubros).toEqual(RUBROS_V1);
    expect(feria.tarifaVersion).toBe(3);
    const reg3 = (await getDoc(doc(db, "ferias", FERIA, "tarifas", "3"))).data();
    expect(reg3.version).toBe(3);
    expect(reg3.antes).toEqual({ precios: V2, preciosRubros: [] });
    expect(reg3.despues).toEqual({ precios: V1, preciosRubros: RUBROS_V1 });
    expect(reg3.por).toBe("admin1");
    expect(reg3.en).toBeInstanceOf(Timestamp);
    expect((await getDoc(doc(db, "ferias", FERIA, "tarifas", "1"))).data()).toEqual(antes1);
    expect((await getDoc(doc(db, "ferias", FERIA, "tarifas", "2"))).data()).toEqual(antes2);
    expect(await versiones()).toBe(3);
  });

  it("restaurar la versión vigente no escribe nada", async () => {
    expect(await restaurarVersionTarifa(FERIA, 2)).toEqual({ version: null, restaurada: 2 });
    expect((await getDoc(doc(db, "ferias", FERIA))).data().tarifaVersion).toBe(2);
    expect(await versiones()).toBe(2);
  });

  it("una versión que no existe se rechaza sin escribir", async () => {
    await expect(restaurarVersionTarifa(FERIA, 9)).rejects.toThrow("La versión 9 de la tarifa no existe");
    expect((await getDoc(doc(db, "ferias", FERIA))).data().tarifaVersion).toBe(2);
    expect(await versiones()).toBe(2);
  });

  it("lista las versiones de la más nueva a la más vieja, con su contenido y fecha", async () => {
    const v = await listarVersionesTarifa(FERIA);
    expect(v.map((x) => x.version)).toEqual([2, 1]);
    expect(v[1].despues).toEqual({ precios: V1, preciosRubros: RUBROS_V1 });
    expect(v[0].en).toBeInstanceOf(Date);
  });

  it("el alcalde ve las versiones, pero el servidor no le deja restaurarlas", async () => {
    const alc = dbDe("alc1");
    expect((await getDocs(collection(alc, `ferias/${FERIA}/tarifas`))).size).toBe(2);
    const lote = writeBatch(alc);
    lote.update(doc(alc, "ferias", FERIA), { precios: V1, preciosRubros: RUBROS_V1, tarifaVersion: 3 });
    lote.set(doc(alc, "ferias", FERIA, "tarifas", "3"), {
      version: 3, antes: { precios: V2, preciosRubros: [] }, despues: { precios: V1, preciosRubros: RUBROS_V1 }, por: "alc1", en: serverTimestamp(),
    });
    await assertFails(lote.commit());
  });

  it("el vendedor no lee las versiones", async () => {
    await assertFails(getDocs(collection(dbDe("vend1"), `ferias/${FERIA}/tarifas`)));
  });
});
```
Verificación (si el 8385 está ocupado: `cd app && node ../scripts/ci/puertosLibres.mjs`, **sin commitear** `app/firebase.test.json`; restaurarlo con `git checkout -- app/firebase.test.json` al terminar):
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa 1 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/restaurarTarifa.rules.test.js --no-file-parallelism"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa 1 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/restaurarTarifa.rules.test.js tests/reglas/rf04Tarifas.rules.test.js --no-file-parallelism"'`. Resultado esperado: 0 fallos.

Criterios: `firestore.rules` sin cambios (`git diff --stat origin/main -- app/firestore.rules` vacío); `rf04Tarifas` en verde.

## Tarea 2 — Componente `app/src/components/VersionesTarifa.jsx`
Props: `{ tarifaVersion: number|undefined, cargarVersiones: () => Promise<Array>, puedeRestaurar: boolean, onRestaurar: (version:number) => Promise<void> }`.
- Disclosure: `<button type="button" aria-expanded aria-controls>Versiones de la tarifa</button>` (no `<details>`). La primera vez que se abre llama a `cargarVersiones()`, y solo esa vez.
- Mientras carga: `role="status"` «Cargando versiones…». Si falla: `role="alert"` «No se pudieron cargar las versiones de la tarifa.». Si no hay versiones: «Esta feria todavía no tiene versiones de tarifa registradas.».
- `<ul aria-label="Versiones de la tarifa">`. Cada `<li>` muestra «Versión N», la fecha (`toLocaleString("es-CL", { dateStyle: "medium", timeStyle: "short" })`) y «R regla/reglas», con R = `precios.length + preciosRubros.length`.
- La versión igual a `tarifaVersion` lleva el texto «Vigente», no solo un color, y no tiene botón.
- Las demás llevan, si `puedeRestaurar`, el botón con texto visible «Restaurar esta versión» y `aria-label="Restaurar esta versión (versión N)"` (el nombre empieza con el texto visible: WCAG 2.5.3). Los botones se deshabilitan mientras se restaura.
- Al pulsar se abre `ConfirmModal` (`type="warning"`) con:
  - `title`: `¿Restaurar la versión ${n} de la tarifa?`
  - `message`: `Se creará la versión ${(tarifaVersion ?? 0) + 1} con los precios de la versión ${n}. Las versiones anteriores no cambian.\n\nLos cambios sin guardar de este formulario se descartan.`
  - `confirmText`: «Restaurar versión»; `cancelText`: «Cancelar».
- Confirmar: cierra el modal y hace `await onRestaurar(n)`.

Test (primero, completo):
```js
// @vitest-environment jsdom
// app/tests/unit/versionesTarifa.test.js — aceptación P2-4 (plan vp-restaurar-tarifa); no modificar sin el arquitecto.
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const { default: VersionesTarifa } = await import("../../src/components/VersionesTarifa.jsx");

const VERSIONES = [
  { version: 2, despues: { precios: [{ precio: 12000 }], preciosRubros: [] }, en: new Date("2026-11-07T15:00:00Z") },
  { version: 1, despues: { precios: [{ precio: 10000 }], preciosRubros: [{ precios: { Local: 1 } }] }, en: new Date("2026-11-06T15:00:00Z") },
];
afterEach(cleanup);

function montar(props = {}) {
  const user = userEvent.setup();
  const cargarVersiones = vi.fn(async () => VERSIONES);
  const onRestaurar = vi.fn(async () => {});
  render(React.createElement(VersionesTarifa, { tarifaVersion: 2, cargarVersiones, puedeRestaurar: true, onRestaurar, ...props }));
  return { user, cargarVersiones, onRestaurar };
}
const abrir = (user) => user.click(screen.getByRole("button", { name: "Versiones de la tarifa" }));

describe("Versiones de la tarifa (P2-4)", () => {
  it("no lee nada hasta que se abre, y el disclosure anuncia su estado", async () => {
    const { user, cargarVersiones } = montar();
    const boton = screen.getByRole("button", { name: "Versiones de la tarifa" });
    expect(boton.getAttribute("aria-expanded")).toBe("false");
    expect(cargarVersiones).not.toHaveBeenCalled();
    await abrir(user);
    expect(boton.getAttribute("aria-expanded")).toBe("true");
    expect(cargarVersiones).toHaveBeenCalledTimes(1);
  });

  it("la vigente lo dice en texto y no se restaura; las otras sí", async () => {
    const { user } = montar();
    await abrir(user);
    const items = within(await screen.findByRole("list", { name: "Versiones de la tarifa" })).getAllByRole("listitem");
    expect(items).toHaveLength(2);
    expect(items[0].textContent).toContain("Versión 2");
    expect(items[0].textContent).toContain("Vigente");
    expect(within(items[0]).queryByRole("button")).toBeNull();
    expect(items[1].textContent).toContain("Versión 1");
    expect(items[1].textContent).toContain("2 reglas");
    expect(within(items[1]).getByRole("button", { name: "Restaurar esta versión (versión 1)" })).toBeTruthy();
  });

  it("pide confirmación accesible: foco en Cancelar, y cancelar no restaura", async () => {
    const { user, onRestaurar } = montar();
    await abrir(user);
    await user.click(await screen.findByRole("button", { name: "Restaurar esta versión (versión 1)" }));
    const dialogo = screen.getByRole("alertdialog", { name: "¿Restaurar la versión 1 de la tarifa?" });
    expect(dialogo.textContent).toContain("Se creará la versión 3 con los precios de la versión 1");
    expect(document.activeElement).toBe(within(dialogo).getByRole("button", { name: "Cancelar" }));
    expect(await violaciones(dialogo)).toEqual([]);
    await user.click(within(dialogo).getByRole("button", { name: "Cancelar" }));
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(onRestaurar).not.toHaveBeenCalled();
  });

  it("confirmar restaura esa versión", async () => {
    const { user, onRestaurar } = montar();
    await abrir(user);
    await user.click(await screen.findByRole("button", { name: "Restaurar esta versión (versión 1)" }));
    await user.click(screen.getByRole("button", { name: "Restaurar versión" }));
    expect(onRestaurar).toHaveBeenCalledWith(1);
  });

  it("sin permiso de editar la feria no hay botón de restaurar", async () => {
    const { user } = montar({ puedeRestaurar: false });
    await abrir(user);
    await screen.findByRole("list", { name: "Versiones de la tarifa" });
    expect(screen.queryByRole("button", { name: /Restaurar esta versión/ })).toBeNull();
  });

  it("si la lectura falla lo avisa", async () => {
    const { user } = montar({ cargarVersiones: vi.fn(async () => { throw new Error("x"); }) });
    await abrir(user);
    expect((await screen.findByRole("alert")).textContent).toContain("No se pudieron cargar las versiones de la tarifa.");
  });

  it("sin violaciones de axe con la lista abierta", async () => {
    const { user } = montar();
    await abrir(user);
    await screen.findByRole("list", { name: "Versiones de la tarifa" });
    expect(await violaciones(document.body)).toEqual([]);
  });
});
```
Verificación: rojo con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa 2 --rojo 'cd app && npx vitest run tests/unit/versionesTarifa.test.js'`; verde con el mismo comando sin `--rojo`. Resultado esperado: 7 pruebas pasan.

## Tarea 3 — Conectarlo en `GestionFerias.jsx` y registrar en la bitácora
- Importar `listarVersionesTarifa` y `restaurarVersionTarifa` de `../hooks/useFirestore.js`, y `VersionesTarifa`.
- Debajo de `<MatrizPrecios …/>` (`GestionFerias.jsx:2544`), solo si `editingFeria?.id`:
  `<VersionesTarifa tarifaVersion={editingFeria.tarifaVersion} cargarVersiones={() => listarVersionesTarifa(editingFeria.id)} puedeRestaurar={puede(perfil, "editar_feria")} onRestaurar={restaurarTarifa} />`. La función flecha es obligatoria: así la importación se usa solo al abrir.
- Manejador `restaurarTarifa(version)`:
  1. `if (sinPermiso("editar_feria") || !editingFeria?.id) return;`
  2. `const r = await restaurarVersionTarifa(editingFeria.id, version)`.
  3. Si `r.version === null`: `mostrarToast(\`La versión ${version} ya es la tarifa vigente\`, "info")` y termina.
  4. Si no:
     ```
     registrarHistorial("tarifa_modificada", `Tarifa de la feria "${editingFeria.nombre}" restaurada desde la versión ${version} (versión ${r.version})`, user?.email || "", user?.email?.split("@")[0] || "Admin", { feriaId: editingFeria.id, feriaNombre: editingFeria.nombre, tarifaVersion: r.version, ...detalleAutorizacion(autorizadorPendiente) })
     ```
     Después, `mostrarToast(\`Versión ${version} restaurada como versión ${r.version}\`, "success")`, `cerrarModal()` y `cargarFerias()`.
  5. En el `catch`: `mostrarToast("No se pudo restaurar la versión de la tarifa", "error")`, sin escribir en la bitácora.
- No hay que llamar a `actualizarEspejoPublico`: el espejo no lleva precios (`app/src/lib/inscritos.js:213`).

Test (primero, completo):
```js
// @vitest-environment jsdom
// app/tests/unit/gestionFeriasRestaurarTarifa.test.js — aceptación P2-4 (plan vp-restaurar-tarifa); no modificar sin el arquitecto.
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;

const FERIA = {
  nombre: "Feria Sintética", activa: true, fechaInicio: "2026-12-07", fechaFin: "2026-12-08", limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 5, precio: 5000 }],
  rubros: ["Bazar"], tiposProcedencia: ["Local"], preciosRubros: [], tarifaVersion: 2,
};
const VERSIONES = [
  { version: 2, despues: { precios: FERIA.precios, preciosRubros: [] }, en: new Date("2026-11-07T15:00:00Z") },
  { version: 1, despues: { precios: [{ sector: "Sector Molino", desde: 1, hasta: 5, precio: 4000 }], preciosRubros: [] }, en: new Date("2026-11-06T15:00:00Z") },
];
const fs = vi.hoisted(() => ({ registrarHistorial: vi.fn(), listarVersionesTarifa: vi.fn(), restaurarVersionTarifa: vi.fn() }));

vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({ user: { uid: "u1", email: "a@b.cl" }, rol: "devs", nombre: "Ana", puedeAutorizar: true, municipioId: "", sessionState: "autenticada", signOut: vi.fn() }),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({ docs: [{ id: "f1", data: () => FERIA }], forEach(fn) { this.docs.forEach(fn); } })),
  getDoc: vi.fn(async () => ({ exists: () => false, data: () => ({}) })),
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "", segundosRestantes: 0, error: null }),
  validarCodigoAutorizacion: vi.fn(), registrarHistorial: fs.registrarHistorial,
  actualizarFeriaConTarifa: vi.fn(), crearFeriaConTarifa: vi.fn(),
  listarVersionesTarifa: fs.listarVersionesTarifa, restaurarVersionTarifa: fs.restaurarVersionTarifa,
}));

const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");

beforeEach(() => { vi.clearAllMocks(); fs.listarVersionesTarifa.mockResolvedValue(VERSIONES); });
afterEach(cleanup);

async function restaurarV1() {
  const user = userEvent.setup();
  render(React.createElement(GestionFerias));
  await user.click((await screen.findAllByRole("button", { name: /^Editar$/ }))[0]);
  const dialogo = screen.getByRole("dialog", { name: "Editar Feria" });
  await user.click(within(dialogo).getByRole("button", { name: "Versiones de la tarifa" }));
  await user.click(await within(dialogo).findByRole("button", { name: "Restaurar esta versión (versión 1)" }));
  await user.click(screen.getByRole("button", { name: "Restaurar versión" }));
}

describe("Gestión de Ferias: restaurar una versión de la tarifa (P2-4)", () => {
  it("crea la versión nueva y la registra como cambio de tarifa en la bitácora", async () => {
    fs.restaurarVersionTarifa.mockResolvedValue({ version: 3, restaurada: 1 });
    await restaurarV1();
    expect(fs.listarVersionesTarifa).toHaveBeenCalledWith("f1");
    expect(fs.restaurarVersionTarifa).toHaveBeenCalledWith("f1", 1);
    await vi.waitFor(() => expect(fs.registrarHistorial).toHaveBeenCalledWith(
      "tarifa_modificada",
      'Tarifa de la feria "Feria Sintética" restaurada desde la versión 1 (versión 3)',
      "a@b.cl", "a",
      expect.objectContaining({ feriaId: "f1", feriaNombre: "Feria Sintética", tarifaVersion: 3 }),
    ));
    expect(await screen.findByText("Versión 1 restaurada como versión 3")).toBeTruthy();
  });

  it("si ya es la vigente no escribe en la bitácora", async () => {
    fs.restaurarVersionTarifa.mockResolvedValue({ version: null, restaurada: 1 });
    await restaurarV1();
    expect(await screen.findByText("La versión 1 ya es la tarifa vigente")).toBeTruthy();
    expect(fs.registrarHistorial).not.toHaveBeenCalled();
  });

  it("si falla lo avisa y no escribe en la bitácora", async () => {
    fs.restaurarVersionTarifa.mockRejectedValue(new Error("permission-denied"));
    await restaurarV1();
    expect(await screen.findByText("No se pudo restaurar la versión de la tarifa")).toBeTruthy();
    expect(fs.registrarHistorial).not.toHaveBeenCalled();
  });
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa 3 --rojo 'cd app && npx vitest run tests/unit/gestionFeriasRestaurarTarifa.test.js'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa 3 'cd app && npx vitest run tests/unit/gestionFeriasRestaurarTarifa.test.js tests/unit/versionesTarifa.test.js'`
- Final (las 14 suites con la fábrica cerrada tienen que seguir en verde sin tocarlas): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-restaurar-tarifa final 'cd app && npm run test:unit && npm run build'`

Criterios: no se modifica ningún test existente; la restauración solo se ofrece en el modal de edición (que ya exige `editar_feria`, y al admin además un código); la bitácora usa `tarifa_modificada` sin claves nuevas.

## Fuera de alcance
- Mostrar quién hizo cada versión: `por` es un uid y el alcalde no puede listar `usuarios`.
- Comparar visualmente versiones (diff).
- Restaurar desde la pantalla Historial.
- Mover la escritura a una Cloud Function (P2-6).
- Cambios en `firestore.rules`.
- Restaurar sectores (`sectores_versiones`).

PLAN_LISTO
