# Plan: Inscritos exporta la cita de pago y muestra las respuestas del formulario

Base: `origin/main` 91cef5b **más la rama de `vp-espejo-config-preservada`** (tocan `inscritos.js` e `Inscritos.jsx`:
se construye después o se rebasa sobre ella). Rama `feature/claude-inscritos-cita-respuestas-20261108` en
`/tmp/ai-worktrees/vp-inscritos-cita`, PR → `develop`. Commits en español, convencionales, sin atribución a IA.
Verificaciones con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-inscritos-cita-respuestas <N|final> [--rojo] '<cmd>'`.

## Diagnóstico

- La tabla de Inscritos muestra «Cita de pago» (`app/src/components/Inscritos.jsx:801`, `:816`), pero el CSV no:
  `app/src/lib/inscritos.js:122-130` (`CABECERA_INSCRITOS`) y `:140-158` (`filasCSVInscritos`). Fomento no puede sacar
  el listado por fecha de atención.
- `inscritos.js:111-120` (`textoFecha`) ya convierte `YYYY-MM-DD` a `dd/mm/aaaa`.
- La API guarda las respuestas a las preguntas configurables en el documento interno de la inscripción
  (`ferias-api-graneros: app/Ferias/NormalizadorInscripcion.php:232-236`, forma `{ idPregunta: valor }`; `sino` →
  boolean, `numero` → int, `texto`/`seleccion` → string, `ConfiguracionFormulario.php:238-305`). No son datos de contacto
  (`ContactoInscripcion.php:14`), así que el panel ya las recibe en el snapshot (`Inscritos.jsx:325-337`).
- Ninguna pantalla las muestra: `app/src/components/DetalleInscrito.jsx:127-152` solo tiene nombre, número, estado,
  puestos, cita y RUT parcial.
- Las etiquetas de las preguntas viven en el espejo (`inscripciones_publicas/{id}.preguntas`). Inscritos ya lo escucha
  (`Inscritos.jsx:248`, `:310-322`) y `app/src/lib/configFormulario.js:181-196` (`leerConfigFormulario`) lo normaliza.
  Tras vincular un formulario sin feria, el espejo de la feria destino no trae esas preguntas: hace falta un rótulo de
  respaldo.
- `inscritos.js` se copia a funciones (`reporteVentas.js:13`): hay que regenerar `functions/compartido/inscritos.js`.
- `tests/unit/inscritosAuditoria.test.js:4-25` simula `useState` por posición: **prohibido agregar `useState`** a
  `Inscritos.jsx` (sí se puede `useMemo`, que el mock ejecuta).
- `tests/unit/inscritos.test.js:38` fija la cabecera actual.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: es una columna más y una función pura de formato; un solo caso, sin variantes que abstraer.

## Tarea 1: columna «Cita de pago» en el CSV de inscritos

Archivos: `app/src/lib/inscritos.js`, `app/tests/unit/inscritos.test.js`, `app/functions/compartido/inscritos.js`
(regenerado con `npm --prefix app/functions run copiar-compartido`).

Contrato:
- `CABECERA_INSCRITOS` termina en `"Cita de pago"` (después de «Fecha inscripción»).
- Cada fila agrega `textoFecha(inscripcion.citaPago?.fecha)`: `dd/mm/aaaa`, o `""` sin cita.
- Nada más de `citaPago` (ni `asignadoPor`, ni `modo`).

Test, escrito primero. En `inscritos.test.js:38` la cabecera pasa a
`"RUT parcial,Nombre,Giro,Procedencia,Estado,Puestos asignados,Fecha inscripción,Cita de pago"`, y se agrega:
```js
  it("el CSV lleva la fecha de la cita de pago (dd/mm/aaaa) o vacío, sin quién la asignó", () => {
    const csv = filasCSVInscritos([
      { ...L[0], citaPago: { fecha: "2026-12-07", asignadoPor: "uid-funcionario-x", modo: "orden" } },
      L[1],
    ]);
    const lineas = csv.slice(1).split("\n");
    expect(lineas[0].split(",").at(-1)).toBe("Cita de pago");
    expect(lineas[1].split(",").at(-1)).toBe("07/12/2026");
    expect(lineas[2].split(",").at(-1)).toBe("");
    expect(csv).not.toContain("uid-funcionario-x");
    expect(csv).not.toContain("orden");
  });
```

Verificación:
- `verificar.sh vp-inscritos-cita-respuestas 1 --rojo 'cd app && npx vitest run tests/unit/inscritos.test.js'`
- `verificar.sh vp-inscritos-cita-respuestas 1 'cd app && npx vitest run tests/unit/inscritos.test.js tests/unit/inscritosDescarga.test.js tests/unit/inscritosAuditoria.test.js tests/unit/compartidoFunciones.test.js && npm --prefix functions run verificar-compartido'`
  → todos `passed`, `verificar-compartido` sale 0.

Criterios de aceptación: el CSV exportado trae la cita por fila; el resto de las columnas y la neutralización de
fórmulas no cambian; la copia de funciones queda idéntica.

## Tarea 2: respuestas legibles (núcleo puro)

Archivos: nuevo `app/src/lib/respuestasInscrito.js` (puro, **no** importado por nada de `ENTRADAS` de funciones); nuevo
`app/tests/unit/respuestasInscrito.test.js`.

Contrato:
```js
export const MAX_RESPUESTAS_VISIBLES = 20;
/**
 * Respuestas de la inscripción listas para mostrar.
 * @param {unknown} respuestas  `inscripcion.respuestas` ({ id: valor })
 * @param {Array<{id: string, etiqueta: string}>} preguntas  de leerConfigFormulario(espejo).preguntas
 * @returns {Array<{ id: string, etiqueta: string, valor: string }>}
 */
export function respuestasLegibles(respuestas, preguntas = []) {}
```
Reglas:
- `respuestas` que no sea objeto plano → `[]`.
- Primero las preguntas conocidas, en el orden de `preguntas`. Después los ids sin pregunta, ordenados por id, con
  etiqueta `Pregunta «<id>»`, solo si el id cumple `/^[a-z][a-z0-9_]{1,31}$/` (si no, se omiten).
- Valor: `true` → «Sí», `false` → «No», número finito → `String(n)`, string → recortado. Se omiten `null`,
  `undefined`, string vacío y cualquier otro tipo (objeto, arreglo).
- Tope `MAX_RESPUESTAS_VISIBLES`.

Test completo, escrito primero:
```js
import { describe, it, expect } from "vitest";
import { respuestasLegibles, MAX_RESPUESTAS_VISIBLES } from "../../src/lib/respuestasInscrito.js";

const PREGUNTAS = [
  { id: "detalle", etiqueta: "¿Qué vende?", tipo: "texto" },
  { id: "toldo", etiqueta: "¿Trae toldo propio?", tipo: "sino" },
  { id: "metros", etiqueta: "Metros que necesita", tipo: "numero" },
];

describe("respuestasLegibles", () => {
  it("usa las etiquetas y el orden de las preguntas, y formatea cada tipo", () => {
    expect(respuestasLegibles({ metros: 3, toldo: false, detalle: "  Ropa usada " }, PREGUNTAS)).toEqual([
      { id: "detalle", etiqueta: "¿Qué vende?", valor: "Ropa usada" },
      { id: "toldo", etiqueta: "¿Trae toldo propio?", valor: "No" },
      { id: "metros", etiqueta: "Metros que necesita", valor: "3" },
    ]);
    expect(respuestasLegibles({ toldo: true }, PREGUNTAS)).toEqual([{ id: "toldo", etiqueta: "¿Trae toldo propio?", valor: "Sí" }]);
  });
  it("una respuesta sin pregunta conocida (formulario vinculado) sale con rótulo de respaldo, al final y ordenada", () => {
    expect(respuestasLegibles({ zeta: "z", alfa: "a", detalle: "Pan" }, PREGUNTAS)).toEqual([
      { id: "detalle", etiqueta: "¿Qué vende?", valor: "Pan" },
      { id: "alfa", etiqueta: "Pregunta «alfa»", valor: "a" },
      { id: "zeta", etiqueta: "Pregunta «zeta»", valor: "z" },
    ]);
  });
  it("omite vacíos, tipos raros e ids con forma inválida", () => {
    expect(respuestasLegibles({ detalle: "   ", toldo: null, metros: { x: 1 }, "Mal Id": "x", otra: [1] }, PREGUNTAS)).toEqual([]);
  });
  it("entradas que no son objeto dan lista vacía", () => {
    expect(respuestasLegibles(undefined, PREGUNTAS)).toEqual([]);
    expect(respuestasLegibles(["a"], PREGUNTAS)).toEqual([]);
    expect(respuestasLegibles("x")).toEqual([]);
  });
  it("respeta el tope", () => {
    const muchas = Object.fromEntries(Array.from({ length: 30 }, (_, i) => [`p${String(i).padStart(2, "0")}`, "v"]));
    expect(respuestasLegibles(muchas, [])).toHaveLength(MAX_RESPUESTAS_VISIBLES);
  });
  it("el texto se devuelve tal cual (React lo escapa al mostrarlo)", () => {
    expect(respuestasLegibles({ detalle: "<script>x</script>" }, PREGUNTAS)[0].valor).toBe("<script>x</script>");
  });
});
```

Verificación:
- `verificar.sh vp-inscritos-cita-respuestas 2 --rojo 'cd app && npx vitest run tests/unit/respuestasInscrito.test.js'`
- `verificar.sh vp-inscritos-cita-respuestas 2 'cd app && npx vitest run tests/unit/respuestasInscrito.test.js tests/unit/compartidoFunciones.test.js'` → `passed`.

Criterios de aceptación: las salidas exactas de arriba; el módulo no importa Firebase ni React.

## Tarea 3: el detalle del inscrito muestra las respuestas

Archivos: `app/src/components/DetalleInscrito.jsx`, `app/src/components/Inscritos.jsx`; nuevo
`app/tests/unit/detalleInscritoRespuestas.test.js`.

Cambios exactos:
- `DetalleInscrito` recibe la prop nueva `preguntas = []`, calcula
  `const respuestas = respuestasLegibles(inscripcion?.respuestas, preguntas);` y, después del primer `<dl>` (`:127-152`),
  muestra lo siguiente solo si `respuestas.length > 0`:
  ```jsx
  <section aria-labelledby={idRespuestas} className="space-y-2">
    <h3 id={idRespuestas} className="font-semibold text-slate-900">Respuestas del formulario</h3>
    <dl className="grid grid-cols-1 sm:grid-cols-2 gap-x-6 gap-y-3">
      {respuestas.map((r) => (
        <div key={r.id}>
          <dt className="font-semibold text-slate-900">{r.etiqueta}</dt>
          <dd className="whitespace-pre-wrap break-words">{r.valor}</dd>
        </div>
      ))}
    </dl>
  </section>
  ```
  `idRespuestas` sale de un `useId()` nuevo.
- `Inscritos.jsx`: `import { leerConfigFormulario } from "../lib/configFormulario.js";`,
  `const preguntasFormulario = useMemo(() => leerConfigFormulario(espejo)?.preguntas ?? [], [espejo]);`
  (junto a `filtrados`; **sin `useState` nuevo**) y `preguntas={preguntasFormulario}` en `<DetalleInscrito …>` (`:859`).

Test completo, escrito primero:
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const { default: DetalleInscrito } = await import("../../src/components/DetalleInscrito.jsx");
const aqui = dirname(fileURLToPath(import.meta.url));
const resp = (status, cuerpo) => ({ ok: status < 300, status, headers: { get: () => null }, json: async () => cuerpo });
const BASE = { id: "aaaaaaaaaaaaaaaaaaa1", nombrePersona: "Ana Prueba Soto", rutId: "123456785", numero: "INS-ABC234", estado: "pendiente" };
const PREGUNTAS = [
  { id: "detalle", etiqueta: "¿Qué vende?", tipo: "texto" },
  { id: "toldo", etiqueta: "¿Trae toldo propio?", tipo: "sino" },
];

function montar(inscripcion, preguntas) {
  return render(React.createElement(DetalleInscrito, {
    feriaId: "fA", inscripcion, rol: "admin", baseUrl: "https://api.test", preguntas,
    obtenerToken: async () => "tok", fetchImpl: vi.fn().mockResolvedValue(resp(200, { ok: true, envios: [] })), onCerrar: vi.fn(),
  }));
}
afterEach(cleanup);

describe("DetalleInscrito: respuestas del formulario", () => {
  it("muestra cada respuesta con su pregunta, sin violaciones de axe", async () => {
    const { container } = montar({ ...BASE, respuestas: { toldo: true, detalle: "Ropa usada" } }, PREGUNTAS);
    const seccion = screen.getByRole("region", { name: "Respuestas del formulario" });
    const terminos = within(seccion).getAllByRole("term").map((dt) => dt.textContent);
    const valores = within(seccion).getAllByRole("definition").map((dd) => dd.textContent);
    expect(terminos).toEqual(["¿Qué vende?", "¿Trae toldo propio?"]);
    expect(valores).toEqual(["Ropa usada", "Sí"]);
    await screen.findByText("Todavía no hay envíos registrados para esta inscripción.");
    expect(await violaciones(container)).toEqual([]);
  });
  it("sin respuestas no aparece la sección", () => {
    montar(BASE, PREGUNTAS);
    expect(screen.queryByRole("region", { name: "Respuestas del formulario" })).toBeNull();
  });
  it("sin la definición de preguntas usa el rótulo de respaldo", () => {
    montar({ ...BASE, respuestas: { detalle: "Pan" } }, undefined);
    expect(screen.getByText("Pregunta «detalle»")).toBeTruthy();
  });
  it("el texto del vecino se muestra como texto, nunca como HTML", () => {
    const { container } = montar({ ...BASE, respuestas: { detalle: "<img src=x onerror=alert(1)>" } }, PREGUNTAS);
    expect(container.querySelector("img")).toBeNull();
    expect(screen.getByText("<img src=x onerror=alert(1)>")).toBeTruthy();
  });
  it("Inscritos le pasa al detalle las preguntas del espejo", () => {
    const fuente = readFileSync(resolve(aqui, "../../src/components/Inscritos.jsx"), "utf8");
    expect(fuente).toContain("leerConfigFormulario(espejo)");
    expect(fuente).toMatch(/<DetalleInscrito[\s\S]{0,400}preguntas=\{preguntasFormulario\}/);
    expect((fuente.match(/useState\(/g) || []).length)
      .toBe((readFileSync(resolve(aqui, "../../src/components/Inscritos.jsx"), "utf8").match(/useState\(/g) || []).length);
  });
});
```
(La última aserción de cantidad de `useState` es solo un recordatorio. La garantía real es que
`inscritosAuditoria.test.js` siga en verde sin modificarse.)

Verificación:
- `verificar.sh vp-inscritos-cita-respuestas 3 --rojo 'cd app && npx vitest run tests/unit/detalleInscritoRespuestas.test.js'`
- `verificar.sh vp-inscritos-cita-respuestas 3 'cd app && npx vitest run tests/unit/detalleInscritoRespuestas.test.js tests/unit/detalleInscrito.test.js tests/unit/detalleInscritoFoco.test.js tests/unit/inscritosAuditoria.test.js tests/unit/inscritosDescarga.test.js tests/unit/apiAuthCableado.test.js'` → todos `passed`.
- `verificar.sh vp-inscritos-cita-respuestas final 'cd app && npm run test:unit && npm run build'` → sin fallos.

Criterios de aceptación: el operador ve las respuestas en el detalle con la pregunta como rótulo (o el de respaldo);
sin respuestas no hay sección vacía; 0 violaciones de axe; los tests existentes de Inscritos y DetalleInscrito siguen
en verde sin cambios.

## Fuera de alcance

- Respuestas en el CSV: requiere decisión de César (backlog P1-15).
- Mostrar o filtrar por respuestas en la tabla de Inscritos; reportes por respuesta.
- Resolver las etiquetas del formulario de origen tras vincular (no hay enlace inverso en el documento; queda el
  rótulo de respaldo).
- Horario y lugar de la cita en el CSV; cambios en la API, reglas o despliegue.

PLAN_LISTO
