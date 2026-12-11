# Plan: el generador de días hábiles de las citas de pago salta los feriados nacionales de Chile

Base: `origin/main` 91cef5b. Rama `feature/claude-citas-feriados-20261108` en worktree `/tmp/ai-worktrees/vp-citas-feriados`,
PR → `develop`. Commits en español, convencionales, sin atribución a IA. Verificaciones con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-citas-feriados <N|final> [--rojo] '<cmd>'`.
**Antes del merge**, contrastar la tabla con el calendario oficial (https://www.feriados.cl o
https://www.gob.cl/feriados). Si alguna fecha difiere, gana la fuente oficial y se corrige el test con el arquitecto.

## Diagnóstico

- `app/src/lib/citasPago.js:35-47` (`diasHabilesDesde`) solo salta sábado y domingo.
- `app/src/components/EditorCitasPago.jsx:132-141` (`generar`) agrega esas fechas; la nota `:250` dice «Se cuentan de
  lunes a viernes. Quita los feriados a mano.».
- El calendario usa `aria-label={textoFechaCita(fecha)}` (`:283`) sin marcar feriados; la fila de la lista (`:317-320`)
  solo tiene la marca «Pasada».
- Las fechas de citas de la feria del 8-dic-2026 caen justo alrededor del **martes 8 de diciembre (Inmaculada
  Concepción)**. Hoy «Generar desde el 4-dic, 3 días» propone el 8-dic (`tests/unit/citasPago.test.js:6-7`,
  `tests/unit/editorCitasPago.test.js:52`) y el 1-ene-2027 (`citasPago.test.js:8`).
- `planes/citas-pago/spec.md` §6 «Feriados» lo dejó como pendiente explícito.
- `citasPago.js` no está en el código copiado a funciones (`functions/scripts/copiarCompartido.mjs` `ENTRADAS` no
  llega a él): no hay copia que regenerar.
- La API no valida días hábiles (solo fechas válidas y cupos): no cambia.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: es una tabla de datos inmutable más una condición en un bucle existente; no hay variantes de
  calendario que intercambiar.

## Tarea 1: tabla de feriados nacionales 2026-2027

Archivos: nuevo `app/src/lib/feriadosChile.js`; nuevo `app/tests/unit/feriadosChile.test.js`.

Contrato (módulo puro, sin imports):
```js
/** Feriados nacionales de Chile por día calendario (Leyes 2.977, 19.668, 20.215, 20.299, 21.357). */
export const FERIADOS_CHILE = Object.freeze({ /* exactamente las 32 entradas del test */ });
export const ANIOS_CON_FERIADOS = Object.freeze([2026, 2027]);
/** Nombre del feriado o null (entrada inválida → null, nunca lanza). */
export function feriadoDe(fecha) {}
export function esFeriado(fecha) {}            // boolean
/** ¿El año de la fecha está en ANIOS_CON_FERIADOS? (inválida → false) */
export function anioCubierto(fecha) {}
```

Test completo, escrito primero (`app/tests/unit/feriadosChile.test.js`):
```js
import { describe, it, expect } from "vitest";
import { FERIADOS_CHILE, ANIOS_CON_FERIADOS, feriadoDe, esFeriado, anioCubierto } from "../../src/lib/feriadosChile.js";

const ESPERADOS = {
  "2026-01-01": "Año Nuevo",
  "2026-04-03": "Viernes Santo",
  "2026-04-04": "Sábado Santo",
  "2026-05-01": "Día Nacional del Trabajo",
  "2026-05-21": "Día de las Glorias Navales",
  "2026-06-21": "Día Nacional de los Pueblos Indígenas",
  "2026-06-29": "San Pedro y San Pablo",
  "2026-07-16": "Día de la Virgen del Carmen",
  "2026-08-15": "Asunción de la Virgen",
  "2026-09-18": "Independencia Nacional",
  "2026-09-19": "Día de las Glorias del Ejército",
  "2026-10-12": "Encuentro de Dos Mundos",
  "2026-10-31": "Día de las Iglesias Evangélicas y Protestantes",
  "2026-11-01": "Día de Todos los Santos",
  "2026-12-08": "Inmaculada Concepción",
  "2026-12-25": "Navidad",
  "2027-01-01": "Año Nuevo",
  "2027-03-26": "Viernes Santo",
  "2027-03-27": "Sábado Santo",
  "2027-05-01": "Día Nacional del Trabajo",
  "2027-05-21": "Día de las Glorias Navales",
  "2027-06-21": "Día Nacional de los Pueblos Indígenas",
  "2027-06-28": "San Pedro y San Pablo",
  "2027-07-16": "Día de la Virgen del Carmen",
  "2027-08-15": "Asunción de la Virgen",
  "2027-09-18": "Independencia Nacional",
  "2027-09-19": "Día de las Glorias del Ejército",
  "2027-10-11": "Encuentro de Dos Mundos",
  "2027-10-31": "Día de las Iglesias Evangélicas y Protestantes",
  "2027-11-01": "Día de Todos los Santos",
  "2027-12-08": "Inmaculada Concepción",
  "2027-12-25": "Navidad",
};

const diaSemana = (iso) => {
  const [a, m, d] = iso.split("-").map(Number);
  return new Date(Date.UTC(a, m - 1, d)).getUTCDay();
};

describe("feriadosChile", () => {
  it("trae exactamente los feriados nacionales de 2026 y 2027", () => {
    expect(FERIADOS_CHILE).toEqual(ESPERADOS);
    expect([...ANIOS_CON_FERIADOS]).toEqual([2026, 2027]);
  });
  it("es inmutable", () => {
    expect(Object.isFrozen(FERIADOS_CHILE)).toBe(true);
    expect(Object.isFrozen(ANIOS_CON_FERIADOS)).toBe(true);
  });
  it("los feriados trasladables (Ley 19.668) caen en lunes", () => {
    for (const [fecha, nombre] of Object.entries(FERIADOS_CHILE)) {
      if (nombre === "San Pedro y San Pablo" || nombre === "Encuentro de Dos Mundos") expect(diaSemana(fecha)).toBe(1);
    }
  });
  it("Viernes Santo es viernes y Sábado Santo es sábado", () => {
    expect(diaSemana("2026-04-03")).toBe(5);
    expect(diaSemana("2026-04-04")).toBe(6);
    expect(diaSemana("2027-03-26")).toBe(5);
    expect(diaSemana("2027-03-27")).toBe(6);
  });
  it("responde por fecha", () => {
    expect(feriadoDe("2026-12-08")).toBe("Inmaculada Concepción");
    expect(esFeriado("2026-12-08")).toBe(true);
    expect(esFeriado("2026-12-07")).toBe(false);
    expect(feriadoDe("2026-12-09")).toBeNull();
    expect(anioCubierto("2027-05-03")).toBe(true);
    expect(anioCubierto("2028-01-03")).toBe(false);
  });
  it("una entrada inválida no lanza", () => {
    expect(feriadoDe("2026-02-31")).toBeNull();
    expect(feriadoDe(null)).toBeNull();
    expect(esFeriado(undefined)).toBe(false);
    expect(anioCubierto("x")).toBe(false);
  });
});
```

Verificación:
- `verificar.sh vp-citas-feriados 1 --rojo 'cd app && npx vitest run tests/unit/feriadosChile.test.js'`
- `verificar.sh vp-citas-feriados 1 'cd app && npx vitest run tests/unit/feriadosChile.test.js'` → `6 passed`.

Criterios de aceptación: las 32 fechas exactas; el módulo es puro, congelado y no lanza.

## Tarea 2: núcleo de citas: saltar feriados, avisos y rótulo del día

Archivos: `app/src/lib/citasPago.js`, `app/tests/unit/citasPago.test.js`.

Contrato:
- `diasHabilesDesde(desde, n)`: además de sábado y domingo, salta `esFeriado(fecha)`. En un año no cubierto no salta
  nada extra (el aviso lo explica). Mismo tope de 60 fechas y mismas respuestas `[]` ante entrada inválida.
- Nuevo `export function avisosFeriados(fechas)`. Recibe `Array<{fecha}>` (o cualquier cosa; lo no-arreglo da `[]`).
  Devuelve, en orden de fecha:
  - `El <textoFechaCita> es feriado (<nombre>).` por cada fecha feriada;
  - después, por cada año no cubierto (ascendente, sin repetir):
    `No hay calendario de feriados cargado para <año>: revisa esas fechas a mano.`
- Nuevo `export function textoDiaCalendario(fecha)`: `textoFechaCita(fecha)`, más `, feriado: <nombre>` si es feriado.
- `agregarFechas`, `alternarFecha` y `validarCitasPago` **no cambian**: un feriado agregado a mano se permite.

Test (escrito primero). En `citasPago.test.js` reemplazar el primer `it` (`:5-9`) por:
```js
  it("genera días hábiles saltando sábado, domingo y feriados nacionales", () => {
    expect(diasHabilesDesde("2026-12-04", 3)).toEqual(["2026-12-04", "2026-12-07", "2026-12-09"]);
    expect(diasHabilesDesde("2026-12-05", 2)).toEqual(["2026-12-07", "2026-12-09"]);
    expect(diasHabilesDesde("2026-12-31", 2)).toEqual(["2026-12-31", "2027-01-04"]);
    expect(diasHabilesDesde("2026-12-08", 1)).toEqual(["2026-12-09"]);
    expect(diasHabilesDesde("2026-09-17", 2)).toEqual(["2026-09-17", "2026-09-21"]);
    expect(diasHabilesDesde("2026-12-24", 2)).toEqual(["2026-12-24", "2026-12-28"]);
  });
  it("en un año sin calendario de feriados solo salta fines de semana", () => {
    expect(diasHabilesDesde("2028-01-03", 1)).toEqual(["2028-01-03"]);
  });
```
y agregar, con `avisosFeriados` y `textoDiaCalendario` en el import:
```js
  it("avisa los feriados elegidos y los años sin calendario", () => {
    expect(avisosFeriados([{ fecha: "2026-12-07", cupo: 1 }, { fecha: "2026-12-08", cupo: 1 }]))
      .toEqual(["El martes 8 de diciembre de 2026 es feriado (Inmaculada Concepción)."]);
    expect(avisosFeriados([{ fecha: "2028-03-01", cupo: 1 }, { fecha: "2028-03-02", cupo: 1 }]))
      .toEqual(["No hay calendario de feriados cargado para 2028: revisa esas fechas a mano."]);
    expect(avisosFeriados([{ fecha: "2028-03-01" }, { fecha: "2026-12-25" }])).toEqual([
      "El viernes 25 de diciembre de 2026 es feriado (Navidad).",
      "No hay calendario de feriados cargado para 2028: revisa esas fechas a mano.",
    ]);
    expect(avisosFeriados([])).toEqual([]);
    expect(avisosFeriados(null)).toEqual([]);
  });
  it("el rótulo del día del calendario nombra el feriado", () => {
    expect(textoDiaCalendario("2026-12-08")).toBe("martes 8 de diciembre de 2026, feriado: Inmaculada Concepción");
    expect(textoDiaCalendario("2026-12-09")).toBe("miércoles 9 de diciembre de 2026");
  });
```
`it("rechaza entradas inválidas sin lanzar")` (`:10-14`) y el de `agregarFechas` (`:22-23`) quedan igual.

Verificación:
- `verificar.sh vp-citas-feriados 2 --rojo 'cd app && npx vitest run tests/unit/citasPago.test.js'`
- `verificar.sh vp-citas-feriados 2 'cd app && npx vitest run tests/unit/citasPago.test.js tests/unit/feriadosChile.test.js'` → todos `passed`.

Criterios de aceptación: los casos de arriba exactos; `diasHabilesDesde("2026-12-04", 61)` sigue devolviendo 60 fechas.

## Tarea 3: el editor lo dice y lo muestra

Archivos: `app/src/components/EditorCitasPago.jsx`, `app/tests/unit/editorCitasPago.test.js` (solo `:52`), nuevo
`app/tests/unit/editorCitasPagoFeriados.test.js`.

Cambios exactos:
- Nota `:250`: «Se cuentan de lunes a viernes y se saltan los feriados nacionales. Si agregas un feriado a mano, se te avisa.»
- Botón del día (`:283`): `aria-label={textoDiaCalendario(fecha)}`. Marca visible no solo de color: después del número,
  `<span aria-hidden="true">*</span>` si `esFeriado(fecha)`; debajo de la tabla, «* Feriado nacional.»
- Fila de la lista (`:317-320`): junto a «Pasada», la marca `Feriado` (mismas clases) si `esFeriado(f.fecha)`.
- Antes de la lista «Fechas de atención», si `avisosFeriados(fechas)` no está vacío:
  `<ul aria-label="Avisos de feriados" className="list-disc space-y-1 pl-5 text-sm text-amber-900">` con un `<li>` por
  aviso. No es `role="alert"`: es informativo y no bloquea «Guardar».
- `editorCitasPago.test.js:52`: `["2026-12-04", "2026-12-07", "2026-12-09"]`.

Test completo, escrito primero (`app/tests/unit/editorCitasPagoFeriados.test.js`):
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const { default: EditorCitasPago } = await import("../../src/components/EditorCitasPago.jsx");
const resp = (status, cuerpo) => ({ ok: status < 300, status, json: async () => cuerpo });
const LEIDO = { ok: true, hoy: "2026-11-08", sinCita: 0, sobrecupo: [],
  citasPago: { fechas: [{ fecha: "2026-12-07", cupo: 40 }], horario: "9:00 a 13:30", lugar: "Rentas", version: 1 },
  ocupacion: { "2026-12-07": 3 } };

function montar() {
  const fetchImpl = vi.fn().mockResolvedValueOnce(resp(200, LEIDO));
  const utils = render(React.createElement(EditorCitasPago, {
    feriaId: "fA", nombreFeria: "8 de Diciembre 2026", baseUrl: "https://api.test",
    obtenerEncabezado: async () => ({ Authorization: "Bearer t" }), fetchImpl, onCerrar: vi.fn(),
  }));
  return { ...utils, fetchImpl };
}
const fechasDeLaLista = () => within(screen.getByRole("list", { name: "Fechas de atención" }))
  .getAllByRole("listitem").map((li) => li.querySelector("[data-fecha]").dataset.fecha);

afterEach(cleanup);

describe("EditorCitasPago con feriados", () => {
  it("el generador salta el 8 de diciembre y la nota lo explica", async () => {
    const u = userEvent.setup();
    montar();
    await screen.findByText("3 de 40 asignados");
    expect(screen.getByText(/se saltan los feriados nacionales/)).toBeTruthy();
    await u.type(screen.getByLabelText("Desde"), "2026-12-04");
    await u.clear(screen.getByLabelText("Cantidad de días hábiles"));
    await u.type(screen.getByLabelText("Cantidad de días hábiles"), "3");
    await u.click(screen.getByRole("button", { name: "Generar" }));
    expect(fechasDeLaLista()).toEqual(["2026-12-04", "2026-12-07", "2026-12-09"]);
    expect(screen.queryByRole("list", { name: "Avisos de feriados" })).toBeNull();
  });

  it("el día feriado del calendario se anuncia como feriado", async () => {
    montar();
    await screen.findByText("3 de 40 asignados");
    expect(screen.getByRole("button", { name: "martes 8 de diciembre de 2026, feriado: Inmaculada Concepción" })).toBeTruthy();
    expect(screen.getByRole("button", { name: "miércoles 9 de diciembre de 2026" })).toBeTruthy();
    expect(screen.getByText("* Feriado nacional.")).toBeTruthy();
  });

  it("agregar un feriado a mano se permite, avisa y marca la fila, sin violaciones de axe", async () => {
    const u = userEvent.setup();
    const { container } = montar();
    await screen.findByText("3 de 40 asignados");
    await u.click(screen.getByRole("button", { name: "martes 8 de diciembre de 2026, feriado: Inmaculada Concepción" }));
    expect(fechasDeLaLista()).toEqual(["2026-12-07", "2026-12-08"]);
    const avisos = screen.getByRole("list", { name: "Avisos de feriados" });
    expect(within(avisos).getByText("El martes 8 de diciembre de 2026 es feriado (Inmaculada Concepción).")).toBeTruthy();
    const fila = screen.getByRole("list", { name: "Fechas de atención" }).querySelector('[data-fecha="2026-12-08"]');
    expect(fila.textContent).toContain("Feriado");
    expect(await violaciones(container)).toEqual([]);
  });
});
```

Verificación:
- `verificar.sh vp-citas-feriados 3 --rojo 'cd app && npx vitest run tests/unit/editorCitasPagoFeriados.test.js'`
- `verificar.sh vp-citas-feriados 3 'cd app && npx vitest run tests/unit/editorCitasPagoFeriados.test.js tests/unit/editorCitasPago.test.js tests/unit/citasPago.test.js tests/unit/feriadosChile.test.js tests/unit/panelCitasPago.test.js'` → todos `passed`.
- `verificar.sh vp-citas-feriados final 'cd app && npm run test:unit && npm run build'` → sin fallos y build OK.

Criterios de aceptación: generar nunca propone feriados de 2026-2027; el operador ve y oye cuáles días son feriado;
un feriado agregado a mano se guarda igual (con aviso); 0 violaciones de axe.

## Fuera de alcance

- Feriados regionales, comunales, electorales o «interferiados» decretados (se agregan a la tabla cuando se publiquen).
- Bloquear el guardado de feriados o validar feriados en la API (`CitasPagoController`).
- Feriados en `agendaPagos` (bloques de puestos) u otros calendarios del panel.
- Años posteriores a 2027 (se avisa «No hay calendario de feriados cargado…»).
- Despliegue y push a `main`.

PLAN_LISTO
