# plan-front.md — Citas de pago (venta-puestos)

Repo `muni-graneros/venta-puestos`, base `origin/main` (7b32432). Las rutas `app/...` son relativas a la raíz del worktree.
Contrato: `spec.md` §3–§4. Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh citas-pago-front <N|final> [--rojo] '<cmd>'`.
TDD por tarea: test en rojo, código mínimo, test en verde. Commits con `git commit --only -- <rutas>`, sin atribución a IA.

## Diagnóstico
- `app/firestore.rules:174-190` — `clavesFeriaAutorizadas()` usa `hasOnly`: una feria a la que la API le escriba `citasPago` ya no se podría editar desde el panel si la clave no se agrega.
- `app/firestore.rules:213-216` — patrón `equivalenciasIntactas()`: el campo que solo escribe el servidor se compara antes y después. Se copia para `citasPago`.
- `app/firestore.rules:1083,1090` — create/update de `ferias/{id}`: ahí se suma `citasPagoIntactas()`.
- `app/firestore.rules:1258-1262` — `soloCambia([...])` ya excluye `citaPago`. El navegador no puede escribirlo; se fija con un test.
- `app/src/lib/formulariosCliente.js:13-90` — cliente puro de la API con `ALCANCE.FORMULARIOS`, reintento ante 401/403 y mensajes. Se calca en `citasPagoCliente.js`.
- `app/src/lib/agendaPagos.js:8-13` — `fechaCalendarioValida`, que se reutiliza.
- `app/src/components/GestionFerias.jsx:2033-2050` — enlaces de la tarjeta de feria (ahí está «Inscritos»): ahí va el botón «Citas de pago».
- `app/src/components/Inscritos.jsx:593` (encabezado), `:846-865` (`DetalleInscrito` con `children`) — ahí se montan `PanelCitasPago` y `ReasignarCita`.
- `app/src/components/DetalleInscrito.jsx:127-142` — `<dl>` del detalle: se agrega «Cita de pago».
- `app/tests/helpers/axe.js` — `violaciones(container)` para los tests de accesibilidad.

## Patrones de diseño (Refactoring Guru)
- **Facade** — ¿Amerita patrón? **Sí**: `citasPagoCliente.js` esconde el token, el reintento y la traducción de errores detrás de 4 funciones, como `formulariosCliente.js`.
- **Strategy** (generar fechas) — ¿Amerita patrón? **No**: hay una sola regla (lunes a viernes); una función pura basta.
- **Observer/State** para el editor — ¿Amerita patrón? **No**: `useState` local alcanza; no hay estado compartido entre pantallas.

## Tarea 1 — Núcleo puro `app/src/lib/citasPago.js`
Exporta:
- `diasHabilesDesde(desde, n)`: n fechas lunes–viernes desde `desde` (inclusive).
- `alternarFecha(fechas, fecha, cupo)`: agrega o quita, deja la lista ordenada.
- `agregarFechas(fechas, nuevas, cupo)`: une sin duplicar.
- `validarCitasPago({fechas, horario, lugar}, {hoy, existentes})`: devuelve `{valido, errores}`.
- `textoFechaCita(fecha)`: «lunes 7 de diciembre de 2026».
- `mesCalendario(anio, mes)`: semanas de `YYYY-MM-DD|null`, con el lunes primero.

Límites: 60 fechas, cupo entre 1 y 1000, horario hasta 120, lugar hasta 160.

Test `app/tests/unit/citasPago.test.js`:
```js
import { describe, it, expect } from "vitest";
import { diasHabilesDesde, alternarFecha, agregarFechas, validarCitasPago, textoFechaCita, mesCalendario } from "../../src/lib/citasPago.js";

describe("citasPago (núcleo puro)", () => {
  it("genera días hábiles correlativos saltando sábado y domingo", () => {
    expect(diasHabilesDesde("2026-12-04", 3)).toEqual(["2026-12-04", "2026-12-07", "2026-12-08"]);
    expect(diasHabilesDesde("2026-12-05", 2)).toEqual(["2026-12-07", "2026-12-08"]);
    expect(diasHabilesDesde("2026-12-31", 2)).toEqual(["2026-12-31", "2027-01-01"]);
  });
  it("rechaza entradas inválidas sin lanzar", () => {
    expect(diasHabilesDesde("2026-02-31", 3)).toEqual([]);
    expect(diasHabilesDesde("2026-12-04", 0)).toEqual([]);
    expect(diasHabilesDesde("2026-12-04", 61)).toHaveLength(60);
  });
  it("alterna una fecha suelta y mantiene el orden", () => {
    const a = alternarFecha([], "2026-12-09", 30);
    const b = alternarFecha(a, "2026-12-07", 30);
    expect(b).toEqual([{ fecha: "2026-12-07", cupo: 30 }, { fecha: "2026-12-09", cupo: 30 }]);
    expect(alternarFecha(b, "2026-12-07", 30)).toEqual([{ fecha: "2026-12-09", cupo: 30 }]);
  });
  it("agrega fechas generadas sin duplicar ni pisar el cupo existente", () => {
    const r = agregarFechas([{ fecha: "2026-12-07", cupo: 10 }], ["2026-12-07", "2026-12-08"], 40);
    expect(r).toEqual([{ fecha: "2026-12-07", cupo: 10 }, { fecha: "2026-12-08", cupo: 40 }]);
  });
  it("valida cupo, textos obligatorios y fechas nuevas pasadas", () => {
    const ok = validarCitasPago({ fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9:00 a 13:30", lugar: "Rentas" }, { hoy: "2026-11-08", existentes: [] });
    expect(ok).toEqual({ valido: true, errores: [] });
    const r = validarCitasPago({ fechas: [{ fecha: "2026-11-01", cupo: 0 }], horario: "", lugar: "x".repeat(161) }, { hoy: "2026-11-08", existentes: [] });
    expect(r.valido).toBe(false);
    expect(r.errores).toEqual([
      "La fecha 1 ya pasó.",
      "El cupo de la fecha 1 debe ser un entero entre 1 y 1000.",
      "Indica el horario de atención.",
      "El lugar de atención admite hasta 160 caracteres.",
    ]);
  });
  it("una fecha pasada que ya existía no es error", () => {
    const r = validarCitasPago({ fechas: [{ fecha: "2026-11-01", cupo: 5 }], horario: "9 a 13", lugar: "Rentas" }, { hoy: "2026-11-08", existentes: ["2026-11-01"] });
    expect(r.valido).toBe(true);
  });
  it("sin fechas, horario y lugar no son obligatorios", () => {
    expect(validarCitasPago({ fechas: [], horario: "", lugar: "" }, { hoy: "2026-11-08", existentes: [] }).valido).toBe(true);
  });
  it("escribe la fecha en español con día de la semana", () => {
    expect(textoFechaCita("2026-12-07")).toBe("lunes 7 de diciembre de 2026");
    expect(textoFechaCita("malo")).toBe("");
  });
  it("arma el mes con lunes primero", () => {
    const semanas = mesCalendario(2026, 12);
    expect(semanas[0]).toEqual([null, "2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]);
    expect(semanas.flat().filter(Boolean)).toHaveLength(31);
  });
});
```
Verificación: `cd app && npx vitest run tests/unit/citasPago.test.js`

## Tarea 2 — Reglas: `citasPago` admitido pero intocable desde el navegador
En `app/firestore.rules`:
- (a) agregar `'citasPago'` a `clavesFeriaAutorizadas()` con el comentario «la escribe solo la API (Admin SDK)»;
- (b) agregar
  `function citasPagoIntactas() { return request.resource.data.get('citasPago', null) == (resource == null ? null : resource.data.get('citasPago', null)); }`;
- (c) sumar `&& citasPagoIntactas()` en `allow create` y `allow update` de `ferias/{feriaId}`;
- (d) no tocar `inscripciones`.

Agregar `"citasPago"` a la lista de `app/scripts/preflightDatosReglas.mjs:54`. Si su test de coherencia (`preflightCoherencia.rules.test.js`) lo exige, actualizarlo también.

Test `app/tests/reglas/citasPago.rules.test.js`:
```js
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { initializeTestEnvironment, assertSucceeds, assertFails } from "@firebase/rules-unit-testing";
import { doc, setDoc, updateDoc } from "firebase/firestore";
import { beforeAll, afterAll, beforeEach, describe, it } from "vitest";

const [host, port] = (process.env.FIRESTORE_EMULATOR_HOST || "127.0.0.1:8385").split(":");
const aqui = dirname(fileURLToPath(import.meta.url));
let env;
const CITAS = { fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9:00 a 13:30", lugar: "Rentas", version: 1 };
const ID = "k7Xq2MvB9pL4nR8tY3wZ";
const db = (uid) => env.authenticatedContext(uid, { email: `${uid}@t.local` }).firestore();

beforeAll(async () => {
  env = await initializeTestEnvironment({ projectId: "demo-citas-pago",
    firestore: { rules: readFileSync(resolve(aqui, "../../firestore.rules"), "utf8"), host, port: Number(port) } });
});
afterAll(async () => { await env?.cleanup(); });
beforeEach(async () => {
  await env.clearFirestore();
  await env.withSecurityRulesDisabled(async (ctx) => {
    const s = ctx.firestore();
    await setDoc(doc(s, "usuarios", "dev"), { uid: "dev", email: "dev@t.local", nombre: "dev", rol: "devs", activo: true, feriasAsignadas: [] });
    await setDoc(doc(s, "ferias", "f1"), { nombre: "F1", activa: true, limiteDiario: 2, citasPago: CITAS });
    await setDoc(doc(s, "ferias/f1/inscripciones", ID), { nombrePersona: "Ana", rutId: "76543216", estado: "pendiente" });
  });
});

describe("citasPago en reglas", () => {
  it("una feria con citasPago se sigue pudiendo editar en lo demás", async () => {
    await assertSucceeds(updateDoc(doc(db("dev"), "ferias", "f1"), { nombre: "F1 editada" }));
  });
  it("el navegador no cambia ni borra citasPago (ni devs)", async () => {
    await assertFails(updateDoc(doc(db("dev"), "ferias", "f1"), { citasPago: { ...CITAS, horario: "otro" } }));
    await assertFails(updateDoc(doc(db("dev"), "ferias", "f1"), { citasPago: null }));
  });
  it("el navegador no crea una feria con citasPago", async () => {
    await assertFails(setDoc(doc(db("dev"), "ferias", "f9"), { nombre: "F9", activa: false, citasPago: CITAS }));
  });
  it("el navegador no escribe citaPago en una inscripción", async () => {
    await assertFails(updateDoc(doc(db("dev"), "ferias/f1/inscripciones", ID), { citaPago: { fecha: "2026-12-07" } }));
    await assertSucceeds(updateDoc(doc(db("dev"), "ferias/f1/inscripciones", ID), { notas: "ok" }));
  });
});
```
Verificación: `cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/citasPago.rules.test.js tests/reglas/inscripciones.rules.test.js tests/reglas/firestore.rules.test.js --no-file-parallelism"`

## Tarea 3 — Cliente de la API `app/src/lib/citasPagoCliente.js`
Calcar `formulariosCliente.js`: mismo `llamar()`, `ALCANCE.FORMULARIOS`, nunca lanza y devuelve `{ok:true, ...datos}` o
`{ok:false, status, codigo, mensaje}`. Para los 409 se respeta el `mensaje` de la API (textos de spec §4) y se conservan los
campos extra (`fechas`).

Exporta:
- `leerCitasPago({baseUrl, feriaId, obtenerEncabezado, fetchImpl})` → GET `/api/v1/ferias/{f}/citas-pago`;
- `guardarCitasPago({..., citas})` → POST con `{fechas, horario, lugar, version}`;
- `asignarCitas({...})` → POST `/asignar` con `{}`;
- `reasignarCita({..., inscripcionId, fecha})` → POST `/reasignar`. El id se valida con `/^[A-Za-z0-9]{20}$/` antes de salir.

`feriaId` se valida con `PATRON_ID_FORMULARIO`.

Test `app/tests/unit/citasPagoCliente.test.js`:
```js
import { describe, it, expect, vi } from "vitest";
import { leerCitasPago, guardarCitasPago, asignarCitas, reasignarCita } from "../../src/lib/citasPagoCliente.js";

const resp = (status, cuerpo) => ({ ok: status < 300, status, json: async () => cuerpo });
const base = { baseUrl: "https://api.test/", feriaId: "fA", obtenerEncabezado: vi.fn(async () => ({ Authorization: "Bearer t" })) };

describe("citasPagoCliente", () => {
  it("lee las citas con GET a la ruta exacta y sin query", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ok: true, citasPago: null, ocupacion: {}, sinCita: 0, sobrecupo: [], hoy: "2026-11-08" }));
    const r = await leerCitasPago({ ...base, fetchImpl });
    expect(fetchImpl.mock.calls[0][0]).toBe("https://api.test/api/v1/ferias/fA/citas-pago");
    expect(fetchImpl.mock.calls[0][1].method).toBe("GET");
    expect(r).toMatchObject({ ok: true, citasPago: null, hoy: "2026-11-08" });
  });
  it("guarda con POST y el cuerpo del contrato", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ok: true, citasPago: { version: 2 } }));
    const citas = { fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9 a 13", lugar: "Rentas", version: 1 };
    await guardarCitasPago({ ...base, fetchImpl, citas });
    const [url, op] = fetchImpl.mock.calls[0];
    expect(url).toBe("https://api.test/api/v1/ferias/fA/citas-pago");
    expect(JSON.parse(op.body)).toEqual(citas);
  });
  it("conserva el detalle de un 409 de fecha con citas", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(409, { ok: false, codigo: "fecha_con_citas", mensaje: "No puedes quitar una fecha con citas.", fechas: [{ fecha: "2026-12-07", asignadas: 3 }] }));
    const r = await guardarCitasPago({ ...base, fetchImpl, citas: { fechas: [], horario: "", lugar: "", version: 1 } });
    expect(r).toEqual({ ok: false, status: 409, codigo: "fecha_con_citas", mensaje: "No puedes quitar una fecha con citas.", fechas: [{ fecha: "2026-12-07", asignadas: 3 }] });
  });
  it("asigna con POST vacío", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ok: true, asignadas: 5, sinCupo: 2, avisosEncolados: 5, ocupacion: {} }));
    const r = await asignarCitas({ ...base, fetchImpl });
    expect(fetchImpl.mock.calls[0][0]).toBe("https://api.test/api/v1/ferias/fA/citas-pago/asignar");
    expect(JSON.parse(fetchImpl.mock.calls[0][1].body)).toEqual({});
    expect(r.asignadas).toBe(5);
  });
  it("no sale a la red con ids inválidos", async () => {
    const fetchImpl = vi.fn();
    expect((await reasignarCita({ ...base, fetchImpl, inscripcionId: "../x", fecha: "2026-12-07" })).ok).toBe(false);
    expect((await leerCitasPago({ ...base, feriaId: "a/b", fetchImpl })).ok).toBe(false);
    expect(fetchImpl).not.toHaveBeenCalled();
  });
  it("reasigna con el id en el cuerpo, nunca en la URL", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ok: true, citaPago: { fecha: "2026-12-09" } }));
    await reasignarCita({ ...base, fetchImpl, inscripcionId: "k7Xq2MvB9pL4nR8tY3wZ", fecha: "2026-12-09" });
    expect(fetchImpl.mock.calls[0][0]).toBe("https://api.test/api/v1/ferias/fA/citas-pago/reasignar");
    expect(JSON.parse(fetchImpl.mock.calls[0][1].body)).toEqual({ inscripcionId: "k7Xq2MvB9pL4nR8tY3wZ", fecha: "2026-12-09" });
  });
  it("sin baseUrl devuelve config sin lanzar", async () => {
    expect(await leerCitasPago({ ...base, baseUrl: "", fetchImpl: vi.fn() })).toMatchObject({ ok: false, codigo: "config" });
  });
});
```
Verificación: `cd app && npx vitest run tests/unit/citasPagoCliente.test.js`

## Tarea 4 — Editor `app/src/components/EditorCitasPago.jsx` y botón en GestionFerias
Props: `{feriaId, nombreFeria, baseUrl, obtenerEncabezado, fetchImpl, onCerrar}`. Al montar llama `leerCitasPago`. Contenido:

- `role="dialog" aria-modal="true" aria-labelledby` con el título «Citas de pago · {nombreFeria}», y foco en el título al abrir.
- **Generador**: «Desde» (`type=date`), «Cantidad de días hábiles» (`type=number` min 1 max 60), «Cupo por día» y el botón
  «Generar». Debajo, la nota «Se cuentan de lunes a viernes. Quita los feriados a mano.»
- **Calendario**: botones «Mes anterior» y «Mes siguiente», y `<table>` con `<caption>` «diciembre de 2026» y columnas lu–do.
  Cada día es un `<button type="button" aria-pressed>` con `aria-label` = `textoFechaCita(f)` y `min-h-6 min-w-6` (24 px).
  Arranca en el mes de la primera fecha o en el de `hoy`.
- **Alternativa al calendario**: «Agregar fecha» (`type=date`, con etiqueta) y el botón «Agregar fecha».
- **Lista** `<ul aria-label="Fechas de atención">`: cada `<li>` con el texto de la fecha, el input «Cupo de {texto}» y «{n} de
  {cupo} asignados». El botón «Quitar {texto}» queda `disabled` si la fecha tiene asignados, con `aria-describedby` al texto
  «Tiene citas asignadas: reasígnalas antes de quitar la fecha.». Una fecha pasada lleva la etiqueta «Pasada» y su cupo es `readOnly`.
- «Horario de atención» (input, maxLength 120) y «Lugar de atención» (input, maxLength 160). Nota: «Cambiar horario o lugar
  no reenvía los correos ya enviados.»
- **Guardar**: primero `validarCitasPago` (los errores van en `role="alert"`), después `guardarCitasPago`. Si es un 409, se
  muestra el `mensaje` de la API y, si hay `fechas`, se listan. Si sale bien, aparece en `role="status"` «Citas guardadas.»

En `GestionFerias.jsx`, en la tarjeta de feria junto a «Inscritos», agregar el botón «Citas de pago», visible solo si
`puede(perfil, "editar_feria")`, que monta el editor con `baseUrl={import.meta.env.PUBLIC_API_FERIAS_URL}`.

Test `app/tests/unit/editorCitasPago.test.js`:
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import { readFileSync } from "node:fs";

globalThis.React = React;
const { default: EditorCitasPago } = await import("../../src/components/EditorCitasPago.jsx");
const resp = (status, cuerpo) => ({ ok: status < 300, status, json: async () => cuerpo });
const LEIDO = { ok: true, hoy: "2026-11-08", sinCita: 0, sobrecupo: [],
  citasPago: { fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9:00 a 13:30", lugar: "Rentas", version: 1 },
  ocupacion: { "2026-12-07": 3 } };

function montar(respuestas = [resp(200, LEIDO)]) {
  const fetchImpl = vi.fn();
  respuestas.forEach((r) => fetchImpl.mockResolvedValueOnce(r));
  const utils = render(React.createElement(EditorCitasPago, { feriaId: "fA", nombreFeria: "Navidad", baseUrl: "https://api.test",
    obtenerEncabezado: async () => ({ Authorization: "Bearer t" }), fetchImpl, onCerrar: vi.fn() }));
  return { ...utils, fetchImpl };
}
afterEach(cleanup);

describe("EditorCitasPago", () => {
  it("es un diálogo accesible y sin violaciones de axe", async () => {
    const { container } = montar();
    await screen.findByText("3 de 40 asignados");
    expect(screen.getByRole("dialog", { name: "Citas de pago · Navidad" }).getAttribute("aria-modal")).toBe("true");
    expect(await violaciones(container)).toEqual([]);
  });
  it("no deja quitar una fecha con citas y explica por qué", async () => {
    montar();
    const quitar = await screen.findByRole("button", { name: "Quitar lunes 7 de diciembre de 2026" });
    expect(quitar.disabled).toBe(true);
    expect(document.getElementById(quitar.getAttribute("aria-describedby")).textContent).toMatch(/reasígnalas/);
  });
  it("genera días hábiles desde una fecha y los agrega a la lista", async () => {
    const u = userEvent.setup();
    montar();
    await screen.findByText("3 de 40 asignados");
    await u.type(screen.getByLabelText("Desde"), "2026-12-04");
    await u.clear(screen.getByLabelText("Cantidad de días hábiles"));
    await u.type(screen.getByLabelText("Cantidad de días hábiles"), "3");
    await u.clear(screen.getByLabelText("Cupo por día"));
    await u.type(screen.getByLabelText("Cupo por día"), "25");
    await u.click(screen.getByRole("button", { name: "Generar" }));
    const lista = screen.getByRole("list", { name: "Fechas de atención" });
    expect(within(lista).getAllByRole("listitem").map((li) => li.querySelector("[data-fecha]").dataset.fecha))
      .toEqual(["2026-12-04", "2026-12-07", "2026-12-08"]);
    expect(screen.getByLabelText("Cupo de lunes 7 de diciembre de 2026").value).toBe("40");
  });
  it("agrega y quita una fecha suelta con el calendario usando solo el teclado", async () => {
    const u = userEvent.setup();
    montar();
    await screen.findByText("3 de 40 asignados");
    const dia = screen.getByRole("button", { name: "miércoles 9 de diciembre de 2026" });
    expect(dia.getAttribute("aria-pressed")).toBe("false");
    dia.focus();
    await u.keyboard("{Enter}");
    expect(dia.getAttribute("aria-pressed")).toBe("true");
    await u.keyboard(" ");
    expect(dia.getAttribute("aria-pressed")).toBe("false");
  });
  it("agrega una fecha con la entrada alternativa", async () => {
    const u = userEvent.setup();
    montar();
    await screen.findByText("3 de 40 asignados");
    await u.type(screen.getByLabelText("Agregar fecha"), "2026-12-10");
    await u.click(screen.getByRole("button", { name: "Agregar fecha" }));
    expect(screen.getByLabelText("Cupo de jueves 10 de diciembre de 2026")).toBeTruthy();
  });
  it("guarda el contrato y muestra el 409 de la API en una alerta", async () => {
    const u = userEvent.setup();
    const { fetchImpl } = montar([resp(200, LEIDO), resp(409, { ok: false, codigo: "version", mensaje: "Alguien guardó las citas antes que tú. Recarga para ver los cambios." })]);
    await screen.findByText("3 de 40 asignados");
    await u.click(screen.getByRole("button", { name: "Guardar citas" }));
    await waitFor(() => expect(fetchImpl).toHaveBeenCalledTimes(2));
    expect(JSON.parse(fetchImpl.mock.calls[1][1].body)).toEqual({ fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9:00 a 13:30", lugar: "Rentas", version: 1 });
    expect((await screen.findByRole("alert")).textContent).toMatch(/Recarga para ver los cambios/);
  });
  it("no envía si la validación local falla", async () => {
    const u = userEvent.setup();
    const { fetchImpl } = montar();
    await screen.findByText("3 de 40 asignados");
    await u.clear(screen.getByLabelText("Horario de atención"));
    await u.click(screen.getByRole("button", { name: "Guardar citas" }));
    expect((await screen.findByRole("alert")).textContent).toMatch("Indica el horario de atención.");
    expect(fetchImpl).toHaveBeenCalledTimes(1);
  });
  it("GestionFerias ofrece «Citas de pago» solo con editar_feria", () => {
    const fuente = readFileSync(new URL("../../src/components/GestionFerias.jsx", import.meta.url), "utf8");
    expect(fuente).toMatch(/import EditorCitasPago from "\.\/EditorCitasPago\.jsx"/);
    expect(fuente).toMatch(/puede\([^)]*"editar_feria"[^)]*\)[\s\S]{0,400}Citas de pago/);
  });
});
```
Verificación: `cd app && npx vitest run tests/unit/editorCitasPago.test.js tests/unit/citasPago.test.js`

## Tarea 5 — Inscritos: «Asignar citas», columna y reasignación
- `app/src/components/PanelCitasPago.jsx` — props `{feriaId, baseUrl, obtenerEncabezado, fetchImpl}`. Lee con `leerCitasPago`.
  - Si `citasPago` es null o no tiene fechas futuras: muestra «Esta feria no tiene fechas de atención. Defínelas en «Citas de
    pago» de la feria.» y el botón «Asignar citas» queda `disabled`, con `aria-describedby` a ese texto.
  - Si hay fechas: muestra «{sinCita} inscritos sin cita» y el botón «Asignar citas».
  - Si sale bien: `role="status"` «Se asignaron {asignadas} citas.», más «{sinCupo} inscritos quedaron sin cita: agrega fechas
    o aumenta cupos y vuelve a asignar.» cuando `sinCupo > 0`.
  - Si `sobrecupo` no está vacío: `role="alert"` «Hay fechas con más citas que cupo: {lista}. Reasigna a mano.»
- `app/src/components/ReasignarCita.jsx` — props `{feriaId, inscripcion, baseUrl, obtenerEncabezado, fetchImpl, onCambio}`.
  - Muestra «Cita de pago: {textoFechaCita(inscripcion.citaPago?.fecha) || "Sin cita"}».
  - `<select>` «Nueva fecha de cita» con las fechas `≥ hoy` y su texto «(quedan N)». Las fechas sin cupo van `disabled`.
  - Botones «Cambiar cita» y «Quitar cita». El resultado se muestra en `role="status"` y el error en `role="alert"`.
  - Solo se monta si `inscripcion.estado` es `pendiente` o `asignado`.
- `Inscritos.jsx`: montar `PanelCitasPago` bajo el encabezado (`:593`), solo con `puede(perfil, "editar_feria")`. Agregar la
  columna «Cita de pago» con `textoFechaCita(i.citaPago?.fecha) || "—"`. Pasar `ReasignarCita` como child de `DetalleInscrito`
  (`:846-865`).

Test `app/tests/unit/panelCitasPago.test.js`:
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import { readFileSync } from "node:fs";

globalThis.React = React;
const { default: PanelCitasPago } = await import("../../src/components/PanelCitasPago.jsx");
const { default: ReasignarCita } = await import("../../src/components/ReasignarCita.jsx");
const resp = (status, cuerpo) => ({ ok: status < 300, status, json: async () => cuerpo });
const ENC = async () => ({ Authorization: "Bearer t" });
const CON = { ok: true, hoy: "2026-11-08", sinCita: 7, sobrecupo: [],
  citasPago: { fechas: [{ fecha: "2026-12-07", cupo: 2 }, { fecha: "2026-12-09", cupo: 3 }], horario: "9 a 13", lugar: "Rentas", version: 1 },
  ocupacion: { "2026-12-07": 2, "2026-12-09": 1 } };
afterEach(cleanup);

describe("PanelCitasPago", () => {
  it("deshabilita «Asignar citas» si la feria no tiene fechas y explica qué hacer", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ...CON, citasPago: null, ocupacion: {} }));
    const { container } = render(React.createElement(PanelCitasPago, { feriaId: "fA", baseUrl: "https://api.test", obtenerEncabezado: ENC, fetchImpl }));
    const boton = await screen.findByRole("button", { name: "Asignar citas" });
    expect(boton.disabled).toBe(true);
    expect(document.getElementById(boton.getAttribute("aria-describedby")).textContent).toMatch(/no tiene fechas de atención/);
    expect(await violaciones(container)).toEqual([]);
  });
  it("asigna y anuncia cuántos quedaron sin cupo", async () => {
    const u = userEvent.setup();
    const fetchImpl = vi.fn()
      .mockResolvedValueOnce(resp(200, CON))
      .mockResolvedValueOnce(resp(200, { ok: true, asignadas: 2, sinCupo: 5, avisosEncolados: 2, ocupacion: { "2026-12-07": 2, "2026-12-09": 3 } }))
      .mockResolvedValueOnce(resp(200, { ...CON, sinCita: 5 }));
    render(React.createElement(PanelCitasPago, { feriaId: "fA", baseUrl: "https://api.test", obtenerEncabezado: ENC, fetchImpl }));
    expect(await screen.findByText("7 inscritos sin cita")).toBeTruthy();
    await u.click(screen.getByRole("button", { name: "Asignar citas" }));
    const estado = await screen.findByRole("status");
    await waitFor(() => expect(estado.textContent).toMatch("Se asignaron 2 citas."));
    expect(estado.textContent).toMatch("5 inscritos quedaron sin cita");
    expect(fetchImpl.mock.calls[1][0]).toBe("https://api.test/api/v1/ferias/fA/citas-pago/asignar");
  });
  it("avisa del sobrecupo", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, { ...CON, sobrecupo: ["2026-12-07"] }));
    render(React.createElement(PanelCitasPago, { feriaId: "fA", baseUrl: "https://api.test", obtenerEncabezado: ENC, fetchImpl }));
    expect((await screen.findByRole("alert")).textContent).toMatch("lunes 7 de diciembre de 2026");
  });
});

describe("ReasignarCita", () => {
  const INSC = { id: "k7Xq2MvB9pL4nR8tY3wZ", estado: "pendiente", citaPago: { fecha: "2026-12-07" } };
  it("muestra la cita y deshabilita las fechas sin cupo", async () => {
    const fetchImpl = vi.fn().mockResolvedValue(resp(200, CON));
    const { container } = render(React.createElement(ReasignarCita, { feriaId: "fA", inscripcion: INSC, baseUrl: "https://api.test", obtenerEncabezado: ENC, fetchImpl, onCambio: vi.fn() }));
    expect(await screen.findByText(/Cita de pago: lunes 7 de diciembre de 2026/)).toBeTruthy();
    const select = screen.getByLabelText("Nueva fecha de cita");
    const lleno = [...select.options].find((o) => o.value === "2026-12-07");
    expect(lleno.disabled).toBe(true);
    expect(await violaciones(container)).toEqual([]);
  });
  it("reasigna a otra fecha con cupo", async () => {
    const u = userEvent.setup();
    const onCambio = vi.fn();
    const fetchImpl = vi.fn().mockResolvedValueOnce(resp(200, CON)).mockResolvedValueOnce(resp(200, { ok: true, citaPago: { fecha: "2026-12-09" } }));
    render(React.createElement(ReasignarCita, { feriaId: "fA", inscripcion: INSC, baseUrl: "https://api.test", obtenerEncabezado: ENC, fetchImpl, onCambio }));
    await u.selectOptions(await screen.findByLabelText("Nueva fecha de cita"), "2026-12-09");
    await u.click(screen.getByRole("button", { name: "Cambiar cita" }));
    await waitFor(() => expect(onCambio).toHaveBeenCalledWith({ fecha: "2026-12-09" }));
    expect(JSON.parse(fetchImpl.mock.calls[1][1].body)).toEqual({ inscripcionId: INSC.id, fecha: "2026-12-09" });
  });
  it("Inscritos monta el panel, la columna y la reasignación", () => {
    const f = readFileSync(new URL("../../src/components/Inscritos.jsx", import.meta.url), "utf8");
    expect(f).toMatch(/import PanelCitasPago from "\.\/PanelCitasPago\.jsx"/);
    expect(f).toMatch(/import ReasignarCita from "\.\/ReasignarCita\.jsx"/);
    expect(f).toMatch(/Cita de pago/);
  });
});
```
Verificación: `cd app && npx vitest run tests/unit/panelCitasPago.test.js tests/unit/detalleInscrito.test.js`

## Tarea 6 — Verificación final
`cd app && npm run test:unit && npm run test:reglas && npx astro check 2>/dev/null; npm run build`

## Fuera de alcance
- Calendario de feriados de Chile (días hábiles = lunes a viernes).
- Copiar `citasPago` al crear una feria desde plantilla (`plantillaFeria.js`): la feria nueva nace sin citas.
- Columna de cita en la exportación CSV de inscritos.
- Mostrar la cita en el formulario público o en el espejo `inscripciones_publicas`.
- Editor de `pagoFechaLimite`/`reasignaSinPago`.
- Modo de autenticación Firebase: estas rutas exigen `PUBLIC_API_AUTH_MODO=sanctum`.

PLAN_LISTO
