# Plan tramos-final: «Precios sin configurar» y la Lista de Precios entienden los tramos abiertos (`hasta: "final"`)

Repo: `venta-puestos` (municipal). Worktree: `/home/cesar/ai-worktrees/vp-tramos-final`, rama `bugfix/claude-tramos-final-20261127` (base `develop` 83a742a5).
Todos los comandos se corren desde la raíz del worktree. Un hook bloquea `cd … &&`: usa `env -C app …` y `git -C`.

**Reglas para el constructor**

- TDD: copia el test tal cual está en el plan, registra el ROJO con `verificar.sh … --rojo`, escribe el mínimo, registra el VERDE. No edites los tests del plan para hacerlos pasar; si un test del plan te parece equivocado, detente y repórtalo.
- Commit local por tarea con `git commit --only -- <rutas>` (mensaje en español, con el porqué, sin atribución a ninguna IA). **Nada de push, PR ni CI.**
- No toques nada fuera de «Archivos» de cada tarea. No toques `~/.claude/skills/**` ni el arnés de revisión.
- `app/functions/compartido/` NO se edita a mano: es la copia byte a byte de `app/src/lib` y se regenera con `env -C app node functions/scripts/copiarCompartido.mjs`.

## Diagnóstico

Reproducido el 27-nov-2026 con un test temporal (matriz recortada de la oficial: Molino 800 puestos, Ambulantes 40):

| Forma guardada del último tramo | `precioVenta` (#799 Molino / #40 Ambulantes) | `tramosSinPrecio` |
|---|---|---|
| `hasta: 800` / `40` (número) | 55000 / 12000 | `{ sectores: [] }` (correcto) |
| `hasta: "final"`, `" Final "`, `null`, sin clave, `hastaFinal: true` | 55000 / 12000 | **Molino 569–707 impares y 708–800; Ambulantes 1–40** (falso) |

La venta resuelve el precio y el aviso dice que falta. Causa:

- `app/src/lib/precioVenta.js:81-88` — `precioTarifa` compara `numero <= r.hasta` como número. Con `"final"` da `NaN` (falso); con `null` —lo que guarda el editor de la matriz cuando «hasta» queda vacío («Sin límite», `app/src/components/MatrizPrecios.jsx:133,145`, y el valor por defecto de una regla nueva en `app/src/components/GestionFerias.jsx:1350`)— compara contra 0 (falso). Además toma la PRIMERA regla que calza e ignora la procedencia: si esa primera regla tiene `precio: null` («no aplica», p. ej. Estacionamientos para Público General) declara el tramo sin precio aunque otra procedencia sí lo tenga.
- `app/src/lib/precioVenta.js:249-265` — `sectoresSinPrecio` recorre los puestos con `precioTarifa` (línea 259); es lo que alimenta `tramosSinPrecio` (`:277`).
- Consumidores de `tramosSinPrecio` (todos heredan el falso aviso):
  - `app/src/components/GestionFerias.jsx:469-502` — `AvisoPreciosFaltantes` («Precios sin configurar»), en la tarjeta de la feria y en el formulario.
  - `app/src/lib/catalogoSectores.js:421-430` — advertencia `puestos_sin_precio` de `evaluarImpacto` al ampliar un sector. Corre también en el servidor: `app/functions/compartido/catalogoSectores.js:421` vía `app/functions/src/sectores/guardarSectores.js`. Reproducido: Tranque `1..final` crece de 5 a 8 y avisa «queda sin precio … 6 a 8».
- La interpretación correcta de un tramo abierto YA existe y es la que usa la venta: `app/src/lib/precioDinamicoFeria.js:89-91` (`esFinal`), `:97-102` (`tieneRango`), `:104-115` (`rangoDeRegla`, devuelve `hasta: Infinity`), `:143` (`ubicacionCoincide`). No está exportada, por eso `precioVenta.js` y `listaPrecios.js` la reimplementan mal.
- Segundo consumidor con el mismo defecto (presentación): `app/src/lib/listaPrecios.js:57-58` arma la clave del tramo con `regla.hasta` crudo (el mismo tramo guardado como `"final"`, `null` y `hastaFinal` sale en TRES filas) y `:68` ordena con `a.hasta - b.hasta` (`NaN`). `app/src/components/GestionPuestos.jsx:1396` y `:1427` pintan `{tramo.hasta}` / `{rango.hasta}`: con `null` el operador lee «569 – » y «1 - » (reproducido: `Ambulantes1 - $12.000`).

Lugares revisados que NO tienen el defecto (no se tocan):

- Precio de la venta y del comprobante: `precioVenta`/`resultadoPrecioVenta` (`precioVenta.js:105-124`) y `precioPuesto.js` delegan en `resultadoPrecioDinamicoFeria`, que entiende los tramos abiertos (ver tabla). El servidor (`functions/src/venta/nucleo.js`) usa la copia del mismo resolver.
- `app/src/lib/matrizOficialNov2026.js:65` convierte `FINAL` en el total del sector al cargar la matriz oficial (guarda un número).
- `app/src/lib/configuracionFeria.js:26,159,211-212` valida y compara solapes con su propio `esFinal` (ver «Fuera de alcance»).
- `app/src/lib/catalogoSectores.js:407-415` (`regla_fuera_de_rango`) solo mira `desde`.
- `app/firestore.rules`: `hasta` solo aparece en `config/dia` (fechas de la jornada), no en la matriz de precios.
- `ListaPreciosModal` (`GestionPuestos.jsx:1475`, línea 1537) es UI muerta documentada en la cabecera del archivo (nota 6): no se toca.

Tests preexistentes que fijan el comportamiento actual (búsqueda con `grep` de `tramosSinPrecio`, `precioTarifa`, `queda sin precio`, `tramo.hasta`, `rango.hasta`, `agruparListaPrecios`): **ninguno contradice el cambio y ninguno se modifica.** Comprobado con un prototipo temporal del arreglo (ya revertido): los 20 archivos de las listas de verificación de las Tareas 1 y 2 quedaron en verde, más `functions/tests/unit/sectores.test.js`, `sectoresCascada.test.js` y `nucleo.test.js`. Los que más se acercan y deben seguir verdes SIN editarse:

- `app/tests/unit/preciosSinRespaldo.test.js:104-171` (tramos numéricos, precio 0, tope de 10000).
- `app/tests/unit/precioVenta.test.js:30-49` (`precioTarifa` no cambia: ver Tarea 1).
- `app/tests/unit/catalogoSectores.test.js:238-245` y `catalogoSectoresUi.test.js:28`, `app/functions/tests/integracion/adminGuardarSectores.test.js:142` («Sector Molino … 21 a 25», tramo cerrado: sigue avisando).
- `app/tests/unit/catalogoSectores.test.js:198` (Tranque `hasta: "final"` crece a 8: solo afirma `bloqueos`, no las advertencias).
- `app/tests/unit/listaPreciosProcedencia.test.js` y `listaPreciosPanel.test.js` (fixture `tests/fixtures/feria-diciembre-2026.json`: todos sus `hasta` son números).

## Patrones de diseño (Refactoring Guru)

**No se introduce ningún patrón.** El arreglo es quitar una duplicación de conocimiento: dos módulos reinterpretaban `hasta` por su cuenta. Se exponen dos funciones puras del módulo que ya es dueño de esa regla (`precioDinamicoFeria.js`) y los consumidores las usan. `precioVenta.js` ya se describe como adaptador (Adapter) de ese resolver; se mantiene. No hay tres variantes que justifiquen Strategy ni una jerarquía nueva.

## Tarea 1 — `tramosSinPrecio` usa el alcance del resolver (tramos abiertos y «alguna procedencia con precio»)

Constructor: sonnet

**Archivos**

- Crear: `app/tests/unit/tramosSinPrecioFinal.test.js`
- Modificar: `app/src/lib/precioDinamicoFeria.js`, `app/src/lib/precioVenta.js`
- Regenerar (no editar a mano): `app/functions/compartido/precioDinamicoFeria.js`, `app/functions/compartido/precioVenta.js`

**Paso 1 (test primero).** Crea `app/tests/unit/tramosSinPrecioFinal.test.js` con este contenido exacto:

```js
// app/tests/unit/tramosSinPrecioFinal.test.js — plan tramos-final, Tarea 1.
// Bug: «Precios sin configurar» (Gestión de Ferias) y la advertencia «queda sin precio» del catálogo de sectores
// leían `hasta` como número. Un tramo abierto («hasta el final del sector»: `hasta: "final"`, `hasta: null` —lo que
// guarda el editor con «Sin límite»—, `hasta` ausente u `hastaFinal: true`) se informaba como precio faltante aunque
// la venta SÍ resolvía su precio. El alcance de una regla se interpreta en un solo lugar: `precioDinamicoFeria.js`.
import { describe, expect, it } from "vitest";
import { precioVenta, tramosSinPrecio } from "../../src/lib/precioVenta.js";
import { rangoNumericoDeRegla, tramosConPrecio } from "../../src/lib/precioDinamicoFeria.js";
import { compararCatalogo, evaluarImpacto } from "../../src/lib/catalogoSectores.js";
import { sectoresEfectivos } from "../../src/lib/grillaPuestos.js";

const MOLINO = "Sector Molino";
const GRANEROS = "Residentes Graneros";
const PUBLICO = "Público General";

// Formas en que una feria guarda «hasta el final del sector».
const ABIERTOS = [
  ["hasta: \"final\"", { hasta: "final" }],
  ["hasta: \" Final \" (mayúsculas y espacios)", { hasta: " Final " }],
  ["hasta: null (editor, «Sin límite»)", { hasta: null }],
  ["hasta: \"\"", { hasta: "" }],
  ["sin la clave hasta", {}],
  ["hastaFinal: true", { hastaFinal: true }],
];

// Matriz realista (recorte de la oficial de nov-2026): los dos últimos tramos de Molino y Ambulantes son abiertos.
const feriaCon = (abierto) => ({
  sectores: [{ nombre: MOLINO, totalPuestos: 800 }, { nombre: "Ambulantes", totalPuestos: 40 }],
  tiposProcedencia: [GRANEROS, PUBLICO],
  precios: [GRANEROS, PUBLICO].flatMap((residencia) => [
    { sector: MOLINO, desde: 1, hasta: 567, paridad: "impar", residencia, prioridad: 0, precio: 62000 },
    { sector: MOLINO, desde: 2, hasta: 706, paridad: "par", residencia, prioridad: 0, precio: 62000 },
    { sector: MOLINO, desde: 569, paridad: "impar", residencia, prioridad: 0, precio: 55000, ...abierto },
    { sector: MOLINO, desde: 708, paridad: "par", residencia, prioridad: 0, precio: 55000, ...abierto },
    { sector: "Ambulantes", desde: 1, paridad: "todos", residencia, prioridad: 0, precio: 12000, ...abierto },
  ]),
});

describe("rangoNumericoDeRegla: el alcance numérico de una regla, igual que lo lee el resolver", () => {
  it.each(ABIERTOS)("%s es un tramo abierto: llega hasta Infinity", (_nombre, abierto) => {
    expect(rangoNumericoDeRegla({ sector: MOLINO, desde: 569, precio: 1, ...abierto })).toEqual({ desde: 569, hasta: Infinity });
  });

  it("un tramo cerrado conserva sus extremos y acepta números escritos como texto", () => {
    expect(rangoNumericoDeRegla({ desde: 3, hasta: 6 })).toEqual({ desde: 3, hasta: 6 });
    expect(rangoNumericoDeRegla({ desde: "3", hasta: "6" })).toEqual({ desde: 3, hasta: 6 });
    expect(rangoNumericoDeRegla({ desde: 7, hasta: 7 })).toEqual({ desde: 7, hasta: 7 });
  });

  it("sin `desde` (o vacío) parte en 1", () => {
    expect(rangoNumericoDeRegla({ hasta: 10 })).toEqual({ desde: 1, hasta: 10 });
    expect(rangoNumericoDeRegla({ desde: null, hasta: "final" })).toEqual({ desde: 1, hasta: Infinity });
  });

  it("devuelve null si la regla no tiene un rango numérico válido", () => {
    expect(rangoNumericoDeRegla({ desde: 1, hasta: "abc" })).toBeNull();
    expect(rangoNumericoDeRegla({ desde: 10, hasta: 5 })).toBeNull();
    expect(rangoNumericoDeRegla({ desde: 0, hasta: 5 })).toBeNull();
    expect(rangoNumericoDeRegla({ desde: 1, hasta: 5, hastaFinal: false })).toBeNull();
    // Ubicación especial: no cubre puestos numerados.
    expect(rangoNumericoDeRegla({ sector: MOLINO, tipoPuesto: "Ambulantes", precio: 2000 })).toBeNull();
    expect(rangoNumericoDeRegla(null)).toBeNull();
    expect(rangoNumericoDeRegla(undefined)).toBeNull();
    expect(rangoNumericoDeRegla("final")).toBeNull();
  });
});

describe("tramosConPrecio: los tramos de un sector que tienen algún precio cobrable", () => {
  it("lista desde, hasta (Infinity si es abierto) y paridad, en el orden de las reglas", () => {
    const precios = [
      { sector: MOLINO, desde: 1, hasta: 567, paridad: "impar", precio: 62000 },
      { sector: MOLINO, desde: 569, hasta: "final", paridad: "impar", precio: 55000 },
      { sector: MOLINO, desde: 2, hasta: null, paridad: "par", precio: 55000 },
      { sector: MOLINO, desde: 900, precio: 1000 },
    ];
    expect(tramosConPrecio(precios, MOLINO)).toEqual([
      { desde: 1, hasta: 567, paridad: "impar" },
      { desde: 569, hasta: Infinity, paridad: "impar" },
      { desde: 2, hasta: Infinity, paridad: "par" },
      { desde: 900, hasta: Infinity, paridad: "todos" },
    ]);
  });

  it("deja fuera lo que no da precio a un puesto numerado de ese sector", () => {
    const precios = [
      { sector: "Otro", desde: 1, hasta: "final", precio: 1000 },
      { sector: MOLINO, desde: 1, hasta: 10, precio: null },
      { sector: MOLINO, desde: 11, hasta: 20, precio: 0 },
      { sector: MOLINO, desde: 21, hasta: 30, precio: 1000, noAplica: true },
      { sector: MOLINO, desde: 31, hasta: 40, precio: 1000, aplica: false },
      { sector: MOLINO, desde: 41, hasta: 30, precio: 1000 },
      { sector: MOLINO, tipoPuesto: "Ambulantes", precio: 2000 },
      { sector: MOLINO, desde: 51, hasta: 60, precios: { [GRANEROS]: 0, [PUBLICO]: null } },
      null,
      "final",
    ];
    expect(tramosConPrecio(precios, MOLINO)).toEqual([]);
    expect(tramosConPrecio(undefined, MOLINO)).toEqual([]);
    expect(tramosConPrecio(precios, "")).toEqual([]);
  });

  it("acepta el mapa `precios` por procedencia y compara el sector como el resolver (sin mayúsculas ni espacios)", () => {
    const precios = [{ sector: " sector molino ", desde: 5, hasta: "final", precios: { [GRANEROS]: 0, [PUBLICO]: 9000 } }];
    expect(tramosConPrecio(precios, MOLINO)).toEqual([{ desde: 5, hasta: Infinity, paridad: "todos" }]);
  });
});

describe("tramosSinPrecio entiende los tramos abiertos («hasta el final del sector»)", () => {
  it.each(ABIERTOS)("%s: la venta tiene precio y el aviso no inventa precios faltantes", (_nombre, abierto) => {
    const feria = feriaCon(abierto);
    // La venta ya resolvía el precio de esos puestos: el aviso tiene que decir lo mismo.
    expect(precioVenta({ sector: MOLINO, numero: 799 }, { tipoProcedencia: GRANEROS }, feria)).toBe(55000);
    expect(precioVenta({ sector: MOLINO, numero: 800 }, { tipoProcedencia: PUBLICO }, feria)).toBe(55000);
    expect(precioVenta({ sector: "Ambulantes", numero: 40 }, { tipoProcedencia: PUBLICO }, feria)).toBe(12000);
    expect(tramosSinPrecio(feria)).toEqual({ sectores: [], rubros: [] });
  });

  it("un tramo abierto solo cubre desde su inicio y su paridad: el resto se sigue avisando", () => {
    const feria = {
      sectores: [{ nombre: MOLINO, totalPuestos: 800 }, { nombre: "Tranque", totalPuestos: 30 }],
      precios: [
        { sector: MOLINO, desde: 1, hasta: 706, paridad: "todos", precio: 62000 },
        { sector: MOLINO, desde: 707, hasta: "final", paridad: "impar", precio: 55000 },
        { sector: "Tranque", desde: 11, hasta: null, paridad: "todos", precio: 37000 },
      ],
    };
    expect(tramosSinPrecio(feria).sectores).toEqual([
      { sector: MOLINO, tramos: [{ desde: 708, hasta: 800, paridad: "par" }] },
      { sector: "Tranque", tramos: [{ desde: 1, hasta: 10, paridad: "todos" }] },
    ]);
  });

  it("un tramo abierto sin precio cobrable (null o 0) se sigue avisando", () => {
    const sectores = [{ nombre: "Estacionamientos", totalPuestos: 8 }];
    const todo = [{ sector: "Estacionamientos", tramos: [{ desde: 1, hasta: 8, paridad: "todos" }] }];
    const regla = { sector: "Estacionamientos", desde: 1, hasta: "final", paridad: "todos" };
    expect(tramosSinPrecio({ sectores, precios: [{ ...regla, precio: null }] }).sectores).toEqual(todo);
    expect(tramosSinPrecio({ sectores, precios: [{ ...regla, precio: 0 }] }).sectores).toEqual(todo);
  });

  it("basta que UNA procedencia tenga precio, aunque la primera regla del tramo diga «no aplica»", () => {
    const feria = {
      sectores: [{ nombre: "Estacionamientos", totalPuestos: 8 }],
      tiposProcedencia: [GRANEROS, PUBLICO],
      precios: [
        { sector: "Estacionamientos", desde: 1, hasta: "final", paridad: "todos", residencia: PUBLICO, precio: null },
        { sector: "Estacionamientos", desde: 1, hasta: "final", paridad: "todos", residencia: GRANEROS, precio: 150000 },
      ],
    };
    expect(precioVenta({ sector: "Estacionamientos", numero: 8 }, { tipoProcedencia: GRANEROS }, feria)).toBe(150000);
    expect(tramosSinPrecio(feria)).toEqual({ sectores: [], rubros: [] });
  });

  it("una regla de ubicación especial no cubre los puestos numerados", () => {
    const feria = {
      sectores: [{ nombre: MOLINO, totalPuestos: 4 }],
      precios: [{ sector: MOLINO, tipoPuesto: "Ambulantes", precio: 2000 }],
    };
    expect(tramosSinPrecio(feria).sectores).toEqual([{ sector: MOLINO, tramos: [{ desde: 1, hasta: 4, paridad: "todos" }] }]);
  });

  it("con un total absurdo y un tramo abierto no se congela ni avisa", () => {
    const inicio = Date.now();
    const feria = {
      sectores: [{ nombre: "A", totalPuestos: 999999999 }],
      precios: Array.from({ length: 60 }, (_, i) => ({ sector: "A", desde: i * 10 + 1, hasta: i === 59 ? "final" : (i + 1) * 10, precio: 1000 })),
    };
    expect(tramosSinPrecio(feria)).toEqual({ sectores: [], rubros: [] });
    expect(Date.now() - inicio).toBeLessThan(2000);
  });
});

describe("catálogo de sectores: ampliar un sector cubierto por un tramo abierto no avisa «queda sin precio»", () => {
  const S = (nombre, totalPuestos) => ({ nombreAnterior: nombre, nombre, totalPuestos, color: "azul", etiqueta: "A", especiales: [] });
  const LIBRE = { maxRegistrado: 0, minExtra: null };
  const impacto = (feria, nuevos) =>
    evaluarImpacto({
      feria,
      nuevos,
      comparacion: compararCatalogo(sectoresEfectivos(feria.sectores), nuevos),
      ocupacion: { [MOLINO]: LIBRE, "Sector Tranque": LIBRE },
    });

  it.each([["\"final\"", "final"], ["null", null]])("Tranque con hasta %s crece de 5 a 8 puestos sin advertencia", (_nombre, hasta) => {
    const feria = {
      sectores: [{ nombre: MOLINO, totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }],
      precios: [
        { sector: MOLINO, desde: 1, hasta: 20, precio: 5000 },
        { sector: "Sector Tranque", desde: 1, hasta, precio: 3000 },
      ],
      agendaPagos: [],
    };
    expect(impacto(feria, [S(MOLINO, 20), S("Sector Tranque", 8)])).toEqual({ bloqueos: [], advertencias: [] });
    // El sector con tramo cerrado sí avisa al crecer.
    expect(impacto(feria, [S(MOLINO, 25), S("Sector Tranque", 8)]).advertencias).toEqual([
      { codigo: "puestos_sin_precio", mensaje: "«Sector Molino» queda sin precio en la matriz para los puestos 21 a 25." },
    ]);
  });
});
```

**Paso 2 (rojo).**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final 1 --rojo 'env -C app npx vitest run tests/unit/tramosSinPrecioFinal.test.js'`

Esperado: 23 de 25 fallan — `rangoNumericoDeRegla is not a function`, `tramosConPrecio is not a function` y `expected { sectores: [ … ] } to deeply equal { sectores: [], rubros: [] }`. Los 2 que pasan en rojo («un tramo abierto sin precio cobrable…» y «una regla de ubicación especial…») son guardas de regresión.

**Paso 3 (código).**

En `app/src/lib/precioDinamicoFeria.js` agrega DOS exports, sin cambiar ninguna función existente (ni `rangoDeRegla`, ni `esFinal`, ni `FINALES`):

- `export function rangoNumericoDeRegla(regla)` → `{ desde, hasta }` o `null`. Envuelve a `rangoDeRegla`: `null` si `regla` no es un objeto (o es un arreglo), si no tiene rango (`rangoDeRegla` da `null`) o si el rango es inválido (`invalido: true`). `hasta` es `Infinity` en un tramo abierto. Devuelve un objeto nuevo con solo esas dos claves.
- `export function tramosConPrecio(precios, sector)` → `Array<{ desde, hasta, paridad }>`, en el orden de `precios`. Incluye una regla si y solo si: (a) `clave(regla.sector) === clave(sector)` y `clave(sector) !== ""`; (b) `rangoNumericoDeRegla(regla)` no es `null`; (c) `prioridadDeRegla(regla) !== null` (el resolver ignora las de prioridad inválida); (d) tiene precio cobrable: no es `noAplica === true` ni `aplica === false`, y su `precio` es un entero mayor que cero o, si no trae `precio` numérico, algún valor de su mapa `precios` es un entero mayor que cero. `paridad` sale de `paridadDeRegla(regla)`. Si `precios` no es un arreglo devuelve `[]`.

Ambas con JSDoc en español, como el resto del módulo.

En `app/src/lib/precioVenta.js`:

- Agrega `tramosConPrecio` al `import` de `./precioDinamicoFeria.js` (línea 26).
- En `sectoresSinPrecio` (líneas 249-265) calcula UNA vez por sector `const conPrecio = tramosConPrecio(precios, nombre);` y reemplaza la condición de la línea 259 por: el número va a `numeros` si NINGÚN tramo de `conPrecio` cumple `numero >= t.desde && numero <= t.hasta && cumpleParidad(numero, t.paridad)`. Conserva `TOPE_TRAMOS`, `comprimirTramos` y la forma del resultado.
- Actualiza el comentario de cabecera de `tramosSinPrecio` (línea 14-15) para decir que el alcance de cada regla lo interpreta el resolver.
- **No cambies `precioTarifa`** (sigue exportada y con sus tests en `precioVenta.test.js`) ni `describirTramo`.

Regenera la copia del servidor: `env -C app node functions/scripts/copiarCompartido.mjs` (debe decir «Copiados 32 archivos»).

**Paso 4 (verde).**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final 1 'env -C app npx vitest run tests/unit/tramosSinPrecioFinal.test.js tests/unit/preciosSinRespaldo.test.js tests/unit/precioVenta.test.js tests/unit/precioDinamicoFeria.test.js tests/unit/catalogoSectores.test.js tests/unit/catalogoSectoresCascada.test.js tests/unit/catalogoSectoresContrato.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/compartidoFunciones.test.js tests/unit/gestionPuestosMontos.test.js tests/unit/preciosSinRespaldoDrawer.test.js tests/unit/matrizOficialEditor.test.js tests/unit/precioVentaResultado.test.js tests/unit/precioIntegracionMatriz.test.js && env -C app node functions/scripts/copiarCompartido.mjs --verificar && env -C app/functions npx vitest run tests/unit/sectores.test.js tests/unit/sectoresCascada.test.js tests/unit/nucleo.test.js'`

Esperado: 14 archivos / 197 tests en verde, «functions/compartido coincide con src/lib.», y 3 archivos / 96 tests de functions en verde.

**Paso 5 (commit).** `git -C . commit --only -- app/tests/unit/tramosSinPrecioFinal.test.js app/src/lib/precioDinamicoFeria.js app/src/lib/precioVenta.js app/functions/compartido/precioDinamicoFeria.js app/functions/compartido/precioVenta.js` (antes `git -C . add` del test nuevo). Mensaje sugerido: `fix(precios): «Precios sin configurar» entiende los tramos hasta el final del sector`.

## Tarea 2 — La Lista de Precios muestra un tramo abierto como «569 – final», en una sola fila

Constructor: haiku

Depende de la Tarea 1 (`rangoNumericoDeRegla`).

**Archivos**

- Crear: `app/tests/unit/listaPreciosTramoFinal.test.js`
- Modificar: `app/src/lib/listaPrecios.js`, `app/src/components/GestionPuestos.jsx` (solo el `import` de la línea 121 y las líneas 1396 y 1427)

`listaPrecios.js` NO está en `functions/compartido` (no es entrada de `copiarCompartido.mjs`): no hay copia que regenerar; igual se verifica.

**Paso 1 (test primero).** Crea `app/tests/unit/listaPreciosTramoFinal.test.js` con este contenido exacto:

```js
// @vitest-environment jsdom
// app/tests/unit/listaPreciosTramoFinal.test.js — plan tramos-final, Tarea 2.
// La «Lista de Precios» del panel de venta mostraba un tramo abierto como «569 – » (hasta: null) y partía en
// filas distintas el mismo tramo según cómo estuviera guardado («final», null, `hastaFinal`). Ahora un tramo
// abierto es UNA fila y dice «final».
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import { agruparListaPrecios, textoHasta } from "../../src/lib/listaPrecios.js";

globalThis.React = React;
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: vi.fn() }));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCollaborativeSession: vi.fn(), usePuestos: vi.fn(), useCupoDiario: vi.fn(), useReservas: vi.fn(),
  agregarNuevoPuesto: vi.fn(), eliminarPuestoExtra: vi.fn(), updatePuesto: vi.fn(), registrarHistorial: vi.fn(),
  liberarPuesto: vi.fn(), registrarVentasConCupo: vi.fn(), reservarPuestos: vi.fn(), liberarReservas: vi.fn(),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
const { ListaPrecios } = await import("../../src/components/GestionPuestos.jsx");

const COMPANIA = "Residentes La Compañía";
const GRANEROS = "Residentes Graneros";
const PUBLICO = "Público General";
// El mismo tramo abierto guardado de tres formas distintas, una por procedencia.
const POR_PROCEDENCIA = [
  { sector: "Molino", desde: 569, hasta: "final", paridad: "impar", residencia: COMPANIA, precio: 37000 },
  { sector: "Molino", desde: 569, hasta: null, paridad: "impar", residencia: GRANEROS, precio: 55000 },
  { sector: "Molino", desde: 569, hastaFinal: true, paridad: "impar", residencia: PUBLICO, precio: 74000 },
  { sector: "Molino", desde: 1, hasta: 567, paridad: "impar", residencia: COMPANIA, precio: 41000 },
  { sector: "Molino", desde: 1, hasta: 567, paridad: "impar", residencia: GRANEROS, precio: 62000 },
  { sector: "Molino", desde: 1, hasta: 567, paridad: "impar", residencia: PUBLICO, precio: 82000 },
  { sector: "Molino", desde: 1, hasta: "final", paridad: "par", residencia: PUBLICO, precio: 90000 },
];

afterEach(cleanup);

describe("textoHasta: el extremo superior de un tramo, en palabras", () => {
  it("un tramo abierto dice «final», se guarde como se guarde", () => {
    expect(textoHasta({ desde: 569, hasta: "final" })).toBe("final");
    expect(textoHasta({ desde: 569, hasta: " Final " })).toBe("final");
    expect(textoHasta({ desde: 569, hasta: null })).toBe("final");
    expect(textoHasta({ desde: 569 })).toBe("final");
    expect(textoHasta({ desde: 569, hastaFinal: true })).toBe("final");
  });

  it("un tramo cerrado dice su número", () => {
    expect(textoHasta({ desde: 1, hasta: 157 })).toBe("157");
    expect(textoHasta({ desde: 1, hasta: "157" })).toBe("157");
    expect(textoHasta({ desde: 7, hasta: 7 })).toBe("7");
  });

  it("sin un rango numérico válido no inventa nada", () => {
    expect(textoHasta({ sector: "A", tipoPuesto: "Ambulantes", precio: 1 })).toBe("");
    expect(textoHasta({ desde: 10, hasta: 5 })).toBe("");
    expect(textoHasta(null)).toBe("");
    expect(textoHasta(undefined)).toBe("");
  });
});

describe("agruparListaPrecios con tramos abiertos", () => {
  it("el mismo tramo abierto guardado de tres formas es UN tramo, con `hasta: null` y sus tres precios", () => {
    const [molino] = agruparListaPrecios(POR_PROCEDENCIA);
    expect(molino.tramos.map(({ desde, hasta, paridad }) => ({ desde, hasta, paridad }))).toEqual([
      { desde: 1, hasta: 567, paridad: "impar" },
      { desde: 1, hasta: null, paridad: "par" },
      { desde: 569, hasta: null, paridad: "impar" },
    ]);
    expect(molino.tramos[2].precios).toEqual({ [COMPANIA]: 37000, [GRANEROS]: 55000, [PUBLICO]: 74000 });
  });

  it("con el mismo inicio y lado, el tramo cerrado va antes que el abierto (orden estable, sin NaN)", () => {
    const [grupo] = agruparListaPrecios([
      { sector: "A", desde: 1, hasta: "final", residencia: PUBLICO, precio: 3000 },
      { sector: "A", desde: 1, hasta: 10, residencia: PUBLICO, precio: 1000 },
      { sector: "A", desde: 1, hasta: null, residencia: GRANEROS, precio: 2000 },
      { sector: "A", desde: 1, hasta: 5, residencia: PUBLICO, precio: 500 },
    ]);
    expect(grupo.tramos.map((t) => t.hasta)).toEqual([5, 10, null]);
    expect(grupo.tramos[2].precios).toEqual({ [PUBLICO]: 3000, [GRANEROS]: 2000 });
  });

  it("los tramos cerrados no cambian", () => {
    const [grupo] = agruparListaPrecios([
      { sector: "A", desde: 1, hasta: 10, residencia: PUBLICO, precio: 1000 },
      { sector: "A", desde: 11, hasta: 20, paridad: "par", residencia: PUBLICO, precio: 2000 },
    ]);
    expect(grupo.tramos).toEqual([
      { desde: 1, hasta: 10, paridad: "todos", precios: { [PUBLICO]: 1000 } },
      { desde: 11, hasta: 20, paridad: "par", precios: { [PUBLICO]: 2000 } },
    ]);
  });
});

describe("Lista de Precios: un tramo abierto se lee «569 – final»", () => {
  it("matriz por procedencia: una fila por tramo abierto, con «final» y sus precios bajo cada encabezado", () => {
    const { container } = render(React.createElement(ListaPrecios, { precios: POR_PROCEDENCIA }));
    const tabla = screen.getByRole("table", { name: "Precios de Molino" });
    const filas = within(tabla).getAllByRole("rowheader");
    // El lado (IMPAR/PAR) es una etiqueta pegada al rango, sin espacio de texto entre ambos.
    expect(filas.map((th) => th.textContent.trim())).toEqual(["1 – 567IMPAR", "1 – finalPAR", "569 – finalIMPAR"]);
    const abierta = filas[2].closest("tr");
    expect(within(abierta).getAllByRole("cell").map((td) => td.textContent.trim())).toEqual(["$37.000", "$55.000", "$74.000"]);
    expect(container.textContent).not.toMatch(/null|undefined|NaN|Infinity/);
  });

  it.each([["\"final\"", { hasta: "final" }], ["null", { hasta: null }], ["hastaFinal", { hastaFinal: true }]])(
    "matriz simple con hasta %s: «1 - final», nunca un extremo vacío",
    (_nombre, abierto) => {
      const { container } = render(
        React.createElement(ListaPrecios, {
          precios: [
            { sector: "Ambulantes", desde: 1, paridad: "todos", precio: 12000, ...abierto },
            { sector: "Tranque", desde: 1, hasta: 196, precio: 99000 },
          ],
        }),
      );
      expect(screen.queryByRole("table")).toBeNull();
      expect(container.textContent).toContain("1 - final");
      expect(container.textContent).toContain("$12.000");
      expect(container.textContent).toContain("1 - 196");
      expect(container.textContent).not.toMatch(/null|undefined|NaN|Infinity/);
    },
  );
});
```

**Paso 2 (rojo).**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final 2 --rojo 'env -C app npx vitest run tests/unit/listaPreciosTramoFinal.test.js'`

Esperado: 8 de 10 fallan — `textoHasta is not a function`, tramos partidos en 5 filas en vez de 3, orden `['final', null, 5, 10]`, y `expected 'Ambulantes1 - $12.000…' to contain '1 - final'`.

**Paso 3 (código).**

En `app/src/lib/listaPrecios.js` (sigue siendo módulo puro):

- `import { rangoNumericoDeRegla } from "./precioDinamicoFeria.js";`
- `export function textoHasta(regla)` → `"final"` si `rangoNumericoDeRegla(regla)` da `hasta === Infinity`; `String(hasta)` si es un tramo cerrado; `""` si no hay rango numérico válido. Acepta tanto una regla cruda como un tramo de `agruparListaPrecios` (`{ desde, hasta: null }` es abierto).
- En `agruparListaPrecios` (líneas 53-69): el `hasta` del tramo se normaliza antes de armar la clave — `null` si el rango es abierto, el número del rango si es cerrado, y el `regla.hasta` crudo solo si `rangoNumericoDeRegla` da `null`. La clave usa ese valor normalizado. El orden final reemplaza `a.hasta - b.hasta` por una comparación que trate `null` como el mayor (cerrados antes que el abierto) y nunca devuelva `NaN`. `desde`, `paridad`, `precios`, `columnas` y `reglas` no cambian.
- Actualiza el JSDoc de `agruparListaPrecios`: `hasta` es `number | null` (`null` = hasta el final del sector).

En `app/src/components/GestionPuestos.jsx`, tres reemplazos exactos y nada más:

- línea 121: `import { agruparListaPrecios, notaEquivalencias } from "../lib/listaPrecios.js";` → `import { agruparListaPrecios, notaEquivalencias, textoHasta } from "../lib/listaPrecios.js";`
- línea 1396: `{tramo.desde} – {tramo.hasta}` → `{tramo.desde} – {textoHasta(tramo)}`
- línea 1427: `{rango.desde} - {rango.hasta}` → `{rango.desde} - {textoHasta(rango)}` (la de `FilasPreciosSector`; **no** la de la línea 1537, `Puesto {rango.desde} - {rango.hasta}`, que es `ListaPreciosModal`, UI muerta).

**Paso 4 (verde).**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final 2 'env -C app npx vitest run tests/unit/listaPreciosTramoFinal.test.js tests/unit/listaPreciosProcedencia.test.js tests/unit/listaPreciosPanel.test.js tests/unit/gestionPuestosRender.test.js tests/unit/gestionPuestosMontos.test.js tests/unit/gestionPuestosParidadRender.test.js tests/unit/coloresParidad.test.js && env -C app node functions/scripts/copiarCompartido.mjs --verificar'`

Esperado: 7 archivos / 59 tests en verde y «functions/compartido coincide con src/lib.».

**Paso 5 (commit).** `git -C . commit --only -- app/tests/unit/listaPreciosTramoFinal.test.js app/src/lib/listaPrecios.js app/src/components/GestionPuestos.jsx` (antes `git -C . add` del test nuevo). Mensaje sugerido: `fix(lista de precios): un tramo hasta el final se lee «final» y sale en una sola fila`.

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'env -C app npx vitest run tests/unit/tramosSinPrecioFinal.test.js tests/unit/listaPreciosTramoFinal.test.js tests/unit/preciosSinRespaldo.test.js tests/unit/precioVenta.test.js tests/unit/precioDinamicoFeria.test.js tests/unit/catalogoSectores.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/compartidoFunciones.test.js tests/unit/listaPreciosProcedencia.test.js tests/unit/listaPreciosPanel.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'env -C app npm run test:unit'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'env -C app node functions/scripts/copiarCompartido.mjs --verificar'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'env -C app/functions npx vitest run tests/unit'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'env -C app npm run build'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tramos-final final 'universal-pattern-detector --with-semgrep .'
git -C . status --short
```

- La suite completa (`npm run test:unit`) tarda ~12 min: una sola corrida pesada a la vez en la máquina; no la lances en paralelo con otro carril.
- `red-team-fuzzer` y `universal-pattern-detector`: salida 1 = hallazgo alto, se corrige antes de pedir revisión.
- `git status --short` debe quedar vacío tras los dos commits (el `build` no deja archivos versionados).
- UI: el cambio visible es texto dentro de componentes existentes (un aviso que deja de aparecer y «final» en la Lista de Precios), cubierto por los tests con jsdom. No hay pantallas ni estilos nuevos.

## Fuera de alcance

- **`precioTarifa`** (`precioVenta.js:81`) queda exportada y sin cambios; tras la Tarea 1 solo la usan sus tests. Retirarla (y sus tests en `precioVenta.test.js:30-49`) es decisión de César, no de este plan.
- **`FINALES` distinto en dos módulos**: `configuracionFeria.js:18` acepta `"*"` como «final» y el resolver (`precioDinamicoFeria.js:5`) no (lo trata como rango inválido: la regla nunca calza y el puesto queda sin precio); al revés, el resolver acepta «sin límite» / «hasta el final» y el validador los rechaza. Unificar las dos listas cambia qué acepta el servidor al guardar una feria: va en un plan propio.
- `reglasParaMatriz` (`precioDinamicoFeria.js:408`) le pone `desde: 1, hasta: null` a las reglas de ubicación especial; solo afecta a la proyección del editor. No se toca.
- `ListaPreciosModal` (UI muerta) y el texto `describirTramo`.
- Reglas de Firestore, Cloud Functions (`functions/src/**`), `matrizOficialNov2026.js`, datos de producción, e2e, push, PR, CI y despliegue.
- Migrar o normalizar los `hasta` ya guardados en Firestore: no hace falta, el arreglo lee todas las formas.

PLAN_LISTO
